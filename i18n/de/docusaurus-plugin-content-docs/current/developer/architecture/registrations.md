---
title: "Veranstaltungsanmeldungen"
description: "Wie Veranstaltungsanmeldungen in B1 Admin und der B1App funktionieren: Teilnehmertypen, Anzahlungen, kostenpflichtige Zusatzoptionen, Rabattcodes, Gateway- und Offline-Zahlungen, Rückerstattungen, Nachrücken von der Warteliste und Stornierung."
---

# Veranstaltungsanmeldungen

<div class="article-intro">

Die native Anmeldung zu Veranstaltungen liegt im Content-Modul und umfasst seit der Welle der kostenpflichtigen Anmeldungen ein vollständiges Handelsmodell: Preise nach Teilnehmertyp, kostenpflichtige Zusatzoptionen, Rabattcodes, Zahlungen über das bestehende Giving-Gateway der Gemeinde und eine statusgesteuerte Warteliste. Der Zahlungsweg nutzt bewusst den Giving-Stack — der Anmeldecontroller belastet über dieselbe Abstraktion `GatewayService` / `IGatewayProvider`, die in [Giving](./giving.md) beschrieben ist. Dadurch liegen im Content-Modul weder Kartendaten noch Wissen über SDKs von Gateways. Diese Seite beschreibt das Datenmodell, die Regeln zu Preisen und Kapazität sowie die Abläufe für Anmeldung, Zahlung, Rückerstattung, Warteliste und Stornierung.

</div>

## Überblick

```
┌──────────────────────────────┐            ┌─────────────────────────────────────────────┐
│ B1App (member portal)        │            │ Api — content module                        │
│  registration wizard ·       │   HTTPS    │  RegistrationController                     │
│  My Registrations            │ ─────────▶ │   /content/registrations                    │
├──────────────────────────────┤            │  RegistrationPricingHelper (server pricing) │
│ B1Admin (staff)              │            │  RegistrationHelper (emails)                │
│  event registration settings │            └───────────────┬─────────────────────────────┘
│  · roster · CSV export       │                            │ processCharge
└──────────────────────────────┘                            ▼
                                            ┌─────────────────────────────────────────────┐
                                            │ shared gateway abstraction (giving)         │
                                            │  GatewayService → IGatewayProvider          │
                                            │  Stripe · PayPal · Kingdom Funding          │
                                            └─────────────────────────────────────────────┘
```

Drei Grundregeln gelten im gesamten Stack:

1. **Der Server bestimmt den Preis.** Clients senden Typ-IDs, Auswahl-IDs und Mengen; `RegistrationPricingHelper.computeTotal()` berechnet die Summe serverseitig, und Gutscheine werden zum Zeitpunkt der Belastung erneut geprüft. Ein vom Client übermittelter Betrag wird nie übernommen.
2. **Die Kapazität wird beim Einfügen atomar durchgesetzt.** Jede kapazitätsbegrenzte Einfügung legt den Zählwert direkt in die Anweisung `INSERT … SELECT … FROM dual WHERE …`, sodass zwei gleichzeitige Anmeldungen nicht beide den letzten Platz belegen können. Die Kapazität einer Veranstaltung zählt **Personen**, nicht Anmeldungen. Die Anzahlen werden aus dem Status abgeleitet (`pending`/`confirmed`) und nie gespeichert.
3. **Zahlungen laufen über die Giving-Infrastruktur.** `RegistrationController` ruft das gemeinsame `GatewayService.processCharge` mit dem konfigurierten Gateway der Gemeinde auf — dieselbe Anbieter-Abstraktion, dieselbe Tokenisierung und dieselbe SCA-Behandlung wie bei Spenden.

## Datenmodell (`Api/src/modules/content`)

Die Modelle liegen in `models/Registration.ts`, die Tabellenzuordnungen in `db/DatabaseTypes.ts`; pro Tabelle gibt es ein Repository unter `repositories/`.

| Tabelle | Bedeutung | Wichtige Felder |
|-------|---------|-----------|
| `registrations` | Eine Anmeldung (ein Haushalt oder eine Gruppe für eine Veranstaltung) | eventId, personId, householdId, **status** (`pending` / `confirmed` / `waitlisted` / `cancelled`), totalAmount, amountPaid, couponId, waitlistNotifiedDate, registeredDate, cancelledDate |
| `registrationMembers` | Ein Teilnehmer einer Anmeldung | registrationId, personId, firstName, lastName, **registrationTypeId** |
| `registrationTypes` | Teilnehmertypen je Veranstaltung (z. B. Erwachsener / Kind) | eventId, name, description, **price**, **depositAmount** (nullable; wird je Teilnehmer beim Checkout statt des Preises berechnet), **capacity**, minAgeYears, maxAgeYears, formId, sort, active |
| `registrationSelections` | Benannte Zusatzoptionen mit Preis (z. B. T-Shirt) | eventId, name, description, **price**, **capacity**, **maxQuantity** (Obergrenze je Anmeldung), sort, active |
| `registrationSelectionChoices` | Gewählte Menge einer Option durch eine Anmeldung oder ein Mitglied | registrationId, registrationMemberId, selectionId, **quantity** |
| `registrationPayments` | Das Zahlungsbuch: eine Zeile pro Geldbewegung einer Anmeldung | registrationId, gatewayId, provider, transactionId, method, amount, currency, **kind** (`charge` online / `payment` vom Personal offline erfasst / `refund`), **status** (`succeeded`, oder `pending`, während eine Gateway-Rückerstattung läuft), personId |
| `registrationCoupons` | Rabattcodes je Veranstaltung | eventId, code, **discountType** (`percent` / `amount`), **value**, startDate, endDate, **minMembers**, **maxUses**, active |

Die Einstellungen der Anmeldung liegen in der Zeile `events`: `registrationEnabled`, `capacity`, `registrationOpenDate` / `registrationCloseDate`, `formId`, `waitlistEnabled`, **`allowSelfCancel`** (Bit, Standard 1), **`allowPayLater`** (Bit, Standard 0) und **`confirmationMessage`** (nullable VARCHAR(2000), reiner Text). Die letzten drei kamen im November 2026 hinzu, zusammen mit `registrationTypes.depositAmount` (nullable Dezimalzahl) und einem nicht zusammenhängenden Freitextfeld `location` bei Veranstaltungen.

Hinweise:

- **Es gibt keine Warteliste als eigene Tabelle.** Wartende Gruppen sind Zeilen in `registrations` mit `status = 'waitlisted'`; der gesamte Lebenszyklus der Warteliste besteht aus Statusübergängen in dieser einen Tabelle.
- **Keine gespeicherten Zähler.** Die Zahlen für „verkauft“ bzw. „genutzt“ (Kapazität der Veranstaltung, Kapazität je Typ, Kapazität je Option, Nutzungen eines Gutscheins) werden mit korrelierten Unterabfragen über Zeilen berechnet, deren Status in `('pending','confirmed')` liegt (`RegistrationTypeRepo.loadActiveWithUsage`, `RegistrationRepo.countActiveForEvent` / `countActiveForCoupon`). Eine Stornierung gibt die Kapazität daher ohne jede Buchführung frei.
- Preise sind Dezimalspalten, die im Preishelfer mit `Number()` umgewandelt werden.
- **`amountPaid` ist der Nettobetrag des Buchs.** Belastungen und Offline-Zahlungen erhöhen ihn, Rückerstattungen verringern ihn, und der offene Betrag ist immer `totalAmount − amountPaid` (`RegistrationPaymentHelper.balanceDue`). Rückerstattungen ändern nie `status`.

## REST-Schnittstelle

Alles liegt unter `/content/registrations` (`controllers/RegistrationController.ts`) und ist durch `Permissions.registrations` (`view` / `edit`) geschützt:

| Route | Zugriff | Zweck |
|-------|---------|--------|
| `POST /register` | anonym | Vollständige Übermittlung: Gast oder Mitglied, Serverpreise, Kapazitätsprüfungen, optionale Belastung |
| `GET /types/event/:eventId`, `GET /selections/event/:eventId` | öffentlich | Typen/Optionen mit abgeleiteten Werten `used` / `remainingCapacity` für den Assistenten |
| `POST /types`, `DELETE /types/:id` (ebenso für `/selections`, `/coupons`) | `registrations.edit` | CRUD der Einstellungen für Mitarbeitende |
| `POST /coupons/validate` | öffentlich | Prüfung des Rabattcodes direkt während des Assistenten |
| `GET /coupons/event/:eventId` | Mitarbeitende | Gutscheine mit Nutzungszahlen |
| `GET /event/:eventId` · `GET /event/:eventId/count` | Mitarbeitende · öffentlich | Teilnehmerliste; `{ count }`, die Anzahl der Personen auf aktiven Anmeldungen, zur Anzeige der Kapazität |
| `GET /event/:eventId/household` | angemeldet | `{ personIds }`: welche Haushaltsmitglieder des Aufrufers bereits in einer aktiven Anmeldung der Veranstaltung stehen (steuert die Markierungen **Bereits angemeldet** im Assistenten) |
| `POST /event/:eventId/balance-reminders` | `registrations.edit` | Sendet eine E-Mail an jede aktive angemeldete Person, die noch Geld schuldet; liefert `{ sent }` |
| `GET /person/:personId` · `GET /:id` · `GET /payments/:registrationId` | angemeldet | Meine Anmeldungen, Details, Zahlungsverlauf |
| `PUT /:id` | Inhaber/Mitarbeitende | Bearbeitung nach der Übermittlung — ersetzt Teilnehmer und Optionsauswahl durch neue atomare Kapazitätsprüfungen (409 mit `status: "full"`, wenn die Bearbeitung Personen über die Kapazität der Veranstaltung hinaus hinzufügt), berechnet `totalAmount` neu; belastet oder erstattet nie automatisch. Ein Body mit nur `formSubmissionId` oder `notes` ändert den Preis nicht (genutzt von **Fragen beantworten**) |
| `POST /:id/pay` | Inhaber/Mitarbeitende | „Zahlung abschließen“: belastet `totalAmount − amountPaid` (409, solange `waitlisted`), bestätigt eine `pending`-Anmeldung, sobald sie vollständig bezahlt ist |
| `POST /:id/payments` | `registrations.edit` | Eine Offline-Zahlung erfassen (`cash` / `check` / `other`) |
| `POST /:id/refunds` | `registrations.edit` | Eine Offline-Rückerstattung erfassen (ohne Gateway-Aufruf) |
| `POST /payments/:paymentId/refund` | `registrations.edit` | Vollständige oder teilweise Rückerstattung einer Online-Belastung über das Gateway |
| `POST /:id/promote` | Mitarbeitende | Manuelles Nachrücken von der Warteliste |
| `POST /:id/cancel` | Inhaber/Mitarbeitende | Stornieren; der Inhaber erhält 403, wenn `allowSelfCancel` der Veranstaltung deaktiviert ist; löst das automatische Nachrücken von der Warteliste aus |
| `POST /:id/restore` | `registrations.edit` | Eine stornierte Anmeldung mit erneuter Prüfung von Kapazität, Typ, Gutschein und Dubletten wiederherstellen |
| `DELETE /:id` | `registrations.edit` | Endgültiges Löschen; 409 `registration-has-payments`, sobald eine Buchungszeile existiert; löst das automatische Nachrücken von der Warteliste aus |

**Doppelte Teilnehmer werden serverseitig blockiert.** `register` (für Übermittlungen ohne Gast), `PUT /:id` und `restore` rufen `RegistrationRepo.loadRegisteredPersonIds` für die anmeldende Person und jede verknüpfte Mitglieds-`personId` auf und lehnen mit 409 `already-registered` (und den betreffenden `personIds`) ab, wenn eine davon bereits in einer anderen aktiven Anmeldung der Veranstaltung steht. Das gilt auch für das Hinzufügen von Teilnehmern durch Mitarbeitende. Jede neu angelegte Anmeldung sendet über `WebhookDispatcher` einen Webhook `registration.created`, und jede echte Stornierung sendet `registration.cancelled` (siehe [Stornierung, Wiederherstellung und Löschen](#cancellation-restore-and-delete)).

## Preise und Rabattcodes

`helpers/RegistrationPricingHelper.ts` ist die einzige maßgebliche Stelle für die Preisberechnung:

- `computeTotal()` addiert den Typpreis jedes Teilnehmers und für jede Optionswahl `Preis × Menge`.
- `validateCoupon()` prüft das Aktiv-Kennzeichen, den Gültigkeitszeitraum (`startDate`/`endDate`), `minMembers` gegenüber der übermittelten Gruppengröße und `maxUses` gegenüber der aus dem Status abgeleiteten Anzahl an Einlösungen.
- `applyDiscount()` — `percent` zieht `total × value/100` ab; `amount` zieht `value` ab; beide begrenzen das Ergebnis auf mindestens null.
- `computeDueNow()` — was der Checkout heute belastet: dieselbe Summe wie `computeTotal()`, jedoch mit dem Anzahlungsbetrag statt des Preises je Typ (`depositFor()` liefert die Anzahlung nur, wenn sie über null und unter dem Preis liegt), Optionen zum vollen Preis, begrenzt auf die rabattierte Summe. `isValidDeposit()` stützt `POST /types`, das eine Anzahlung von null oder weniger bzw. über dem Preis mit 400 ablehnt.

Der Assistent ruft `POST /coupons/validate` für eine direkte Rückmeldung auf, doch `register` prüft und wendet den Gutschein serverseitig erneut an — die im Client angezeigte Summe ist nur informativ.

## Das atomare Kapazitätsmuster

Jede kapazitätsbegrenzte Einfügung macht die Kapazitätsprüfung zum Teil des `INSERT` selbst. Die Kapazität einer Veranstaltung zählt Personen: jede Teilnehmerzeile sowie die anmeldende Person, wenn keine Zeile sie sein könnte (`helpers/registrationPeople.ts`, mit derselben Regel in SQL in `RegistrationRepo`). Die Teilnehmerzeilen werden in derselben `withChurchTransaction` wie die Anmeldung gespeichert, da sie die Anzahl bilden, mit der die nächste Anmeldung verglichen wird. Auf Veranstaltungsebene (`RegistrationRepo.atomicInsertWithCapacityCheck`):

```sql
INSERT INTO registrations (id, churchId, eventId, ...)
  SELECT ?, ?, ?, ...
  FROM dual
  WHERE (…people on the event's pending and confirmed registrations…) + ? <= ?  -- party size, capacity
```

Null betroffene Zeilen bedeuten, dass für die gesamte Gruppe kein Platz ist. Eine Veranstaltung, die bereits über der Kapazität liegt, behält alle Personen und lässt niemanden Neues zu, bis die Anzahl sinkt. Dasselbe Muster schützt Einfügungen je Typ (`RegistrationMemberRepo.atomicInsertWithTypeCapacity`, das Teilnehmer zählt, die mit aktiven Anmeldungen verbunden sind) und Mengen je Option (`RegistrationSelectionChoiceRepo.atomicInsertWithCapacityCheck`, mit `COALESCE(SUM(quantity),0) + ? <= capacity`). Schlägt eine Einfügung eines Teilnehmers oder einer Option während der Anmeldung fehl, macht der Controller die teilweise Anmeldung mit `deleteCascade()` rückgängig und meldet, welcher Typ oder welche Option ausverkauft ist.

## Zahlungsablauf {#payment-flow}

`processRegistrationCharge` im Controller ist die einzige Stelle, an der Anmeldungen mit Geld in Berührung kommen, und er ist ein schlanker Client des Giving-Stacks:

```
RegistrationController ─▶ RepoManager.getRepos("giving").gateway
                       ─▶ GatewayService.getGatewayForChurch(churchId, …)
                       ─▶ GatewayService.processCharge(gateway, chargeData)
                             └▶ IGatewayProvider.processCharge  (Stripe / PayPal / Kingdom Funding)
```

Die Tokenisierung erfolgt im Browser genau wie bei Spenden (siehe [Giving](./giving.md)) — der Assistent nutzt die Registry der Zahlungsanbieter aus apphelper, sodass angemeldete Mitglieder gespeicherte Karten verwenden können und Gäste eine neue Karte tokenisieren. Der Controller übernimmt die Eigenheiten der Anbieter aus `DonateController` (Kennungen für Zahlungsmethoden bei Kingdom Funding `pm-{id}`, Antworten `requires_action` nach SCA bei Stripe, die an den Client zurückgegeben werden, ohne eine Zahlung zu erfassen). Eine erfolgreiche Belastung schreibt eine Zeile `registrationPayments` (Art `charge`), erhöht `amountPaid` und bestätigt die Anmeldung.

**Jede Zahlung wird einmal gutgeschrieben.** Die Belastung wird mit der Anmeldungs-ID und ihrer Art (`signup` oder `balance`) markiert und mit einem Idempotenzschlüssel gesendet. `RegistrationCreditHelper.credit` beansprucht dann eine Hauptbuchzeile über `transactionId`; ob die Antwort des Checkouts oder der Webhook des Gateways zuerst eintrifft, die Anmeldung wird gutgeschrieben und der andere tut nichts. So wird auch eine Zahlung, die eine 3-D-Secure-Prüfung brauchte oder deren Browser zu früh geschlossen wurde, trotzdem abgeschlossen. Ein Anspruch, der 2 Minuten lang unfertig bleibt, kann übernommen werden.

`pay` hält während der Belastung eine Reservierung: Ein zweiter Versuch erhält ein 409 („Eine andere Zahlung für diese Anmeldung läuft gerade“), und eine Zahlung, die anderswo bereits verwendet wurde, wird ebenfalls mit 409 abgelehnt. Die Währung kommt immer vom Gateway der Gemeinde, nie aus der Anfrage.

Beide Einstiegspunkte laufen über denselben Codepfad: `register` (Zahlung bei der Anmeldung) und `pay` (Zahlung des Restbetrags bzw. Abschluss der Warteliste). Bei der Anmeldung belastet `register` `computeDueNow()` statt der vollen Summe, sodass eine Anmeldung mit Anzahlungstypen bestätigt wird, während noch ein Restbetrag offen ist; `pay` belastet später den verbleibenden Betrag.

`register` überspringt die Belastung in drei Fällen und speichert die Anmeldung als `pending` mit `amountPaid = 0`, wobei die volle Summe als offener Betrag bleibt:

- **Hinzufügen durch Mitarbeitende.** Der Body enthält eine `personId`, die nicht die des Aufrufers ist, kein `guestInfo`, und der Aufrufer hat `registrations.edit` in dieser Gemeinde. Die Person muss existieren (sonst 404), der Haushaltsmitgliederfilter wird umgangen, und es wird keine Karte belastet.
- **Kein Gateway.** Die Gemeinde hat kein Giving-Gateway (`hasGateway` prüft `gateway.loadAll`). Die Zahlungsstufe der B1App zeigt **Anmelden und später bezahlen** statt eines Kartenformulars.
- **Später bezahlen.** Der Body sendet `payLater: true`, und `allowPayLater` der Veranstaltung ist aktiv. Mit Gateway und deaktiviertem `allowPayLater` wird `payLater` mit 400 abgelehnt. Die B1App zeigt die Schaltfläche **Anmelden und später bezahlen** neben dem Kartenformular nur, wenn `allowPayLater` aktiv ist.

Fehlgeschlagene Belastungen werden in `AnonymousRateLimiter` gezählt (15 pro Stunde, pro Anmeldung bei Mitgliedern der Gemeinde und pro IP-Adresse bei Gästen). Über dem Limit macht `register` die neue Anmeldung rückgängig und liefert 429, und `/:id/pay` liefert 429 für jeden ohne `registrations.edit`. Ein Aufrufer, der bei einer anderen Gemeinde angemeldet ist, zählt als Gast, und es kann nur eine Zahlungsmethode belastet werden, die der Aufrufer besitzt oder gerade eingegeben hat.

Gäste (ohne `au.id` oder bei einer anderen Gemeinde angemeldet) mit kostenpflichtigen Anmeldungen müssen einen `captchaPass` aus `POST /giving/donate/captcha-verify` mitsenden. `CaptchaPass.verify` (jetzt in `shared/helpers`) läuft unmittelbar vor der Belastung, sodass Warteliste und kostenlose Anmeldungen unberührt bleiben. Ist `CAPTCHA_ENFORCE=true` und der Pass fehlt oder ist ungültig, wird die neue Anmeldung mit `deleteCascade()` zurückgerollt, und der Aufruf liefert 403. Die `RegistrationPaymentForm` der B1App zeigt Gästen das reCAPTCHA-Kästchen und sendet den Pass sowohl beim Speichern der Karte als auch bei der Anmeldung.

## Offline-Zahlungen und Rückerstattungen

Geldbewegungen des Personals außerhalb des Checkouts laufen über drei Routen mit `registrations.edit`. `RegistrationPaymentHelper` enthält die Rechenlogik, damit der Controller und `registrationCommerce.ts` in B1Admin übereinstimmen, was erlaubt ist.

- **Offline-Zahlung** (`POST /:id/payments`, Body `{ amount, method, checkNumber? }`). `method` ist `cash`, `check` oder `other`; eine Scheck-Nummer wird in `transactionId` gespeichert. Der Betrag muss positiv sein, höchstens zwei Nachkommastellen haben und darf den offenen Betrag nicht übersteigen (eine Überzahlung wird nie erfasst). Abgelehnt für `cancelled` und `waitlisted` Anmeldungen. Schreibt eine Zeile `kind: "payment"` und wendet `statusAfterPayment()` an, sodass `pending` nach vollständiger Zahlung zu `confirmed` wird.
- **Offline-Rückerstattung** (`POST /:id/refunds`). Gleicher Body; begrenzt auf `amountPaid`; schreibt eine Zeile `kind: "refund"` ohne Gateway-Aufruf.
- **Gateway-Rückerstattung** (`POST /payments/:paymentId/refund`, Body `{ amount }`). Nur für eine Online-Belastung (`isGatewayPayment`: keine Rückerstattung, hat `provider` und `transactionId`, erfolgreich). Der Betrag wird durch `refundableForPayment()` begrenzt: die Belastung abzüglich früherer Rückerstattungen mit derselben `transactionId` und niemals mehr als der Netto-`amountPaid`. Der Controller sucht das Gateway der Gemeinde für diesen Anbieter, für das `GatewayService.supportsRefund()` gilt, reserviert atomar eine Zeile `pending` für die Rückerstattung (`reservePendingRefund`, das außerdem eine zweite laufende Rückerstattung für 15 Minuten blockiert) und ruft dann denselben Pfad `GatewayService.refundDonation` auf, den auch Spenden nutzen, mit Betrag und Idempotenzschlüssel `registration-refund-{rowId}`. Bei einem Fehler wird die reservierte Zeile gelöscht und nichts erfasst; bei Erfolg wird die Zeile als `succeeded` markiert und `amountPaid` mit einem Compare-and-Set-Versuch (`updatePaidIfUnchanged`) verringert.

Alle drei lehnen eine identische Zeile, die innerhalb von 60 Sekunden erneut eingegeben wird, als doppelte Übermittlung mit 409 ab, aktualisieren `amountPaid` mit einem Compare-and-Set und liefern die Anmeldung samt aktualisierter Zahlungen zurück. Rückerstattungen ändern nie `status`. Der Webhook-Handler `charge.refunded` der Giving-Schnittstelle schreibt nie in `registrationPayments`, sodass eine Rückerstattung einer Anmeldung nicht doppelt erfasst werden kann.

## E-Mails und Erinnerungen zu offenen Beträgen

`RegistrationHelper` sendet alle Anmelde-E-Mails über `TransactionalEmailHelper`:

- **Bestätigung** (`sendConfirmationEmail`) bei der Anmeldung, auch bei Anmeldungen auf die Warteliste. Hat die Veranstaltung eine `confirmationMessage`, hängt `confirmationMessageHtml()` sie HTML-maskiert an, mit Zeilenumbrüchen als `<br>`, außer bei Anmeldungen mit Status `waitlisted`. Die Nachricht fehlt in anonymen öffentlichen Antworten zur Veranstaltung.
- **Erinnerung an offene Beträge** (`sendBalanceReminderEmail`) über `POST /event/:eventId/balance-reminders`. Empfänger sind Anmeldungen mit Status `pending` oder `confirmed`, mit `personId` und positivem offenem Betrag; die E-Mail-Adresse der Person wird über das Membership-Gateway geladen, Personen ohne Adresse werden übersprungen. Die E-Mail nennt Gesamtbetrag, Bezahlt und offenen Betrag in der Währung der Gemeinde und verlinkt auf Meine Anmeldungen (`/mobile/registrations` auf der B1-Seite der Gemeinde). Es wird nicht gespeichert, dass eine Erinnerung gesendet wurde; die Antwort lautet `{ sent }`.
- **Stornierung** (`sendCancellationEmail`) bei einer Stornierung und **Verfügbarkeit auf der Warteliste** beim Nachrücken (siehe unten).

## Stornierung, Wiederherstellung und Löschen {#cancellation-restore-and-delete}

- **Stornieren** (`POST /:id/cancel`). Die anmeldende Person oder Mitarbeitende mit `registrations.edit`; eine anmeldende Person erhält 403, wenn `allowSelfCancel` der Veranstaltung `false` ist. Bereits stornierte Zeilen liefern 400, sodass der Übergang genau einmal erfolgt: Der Status wird `cancelled`, `cancelledDate` wird gesetzt, `registration.cancelled` wird über `WebhookDispatcher` ausgelöst, mit derselben Struktur wie `registration.created` (außerdem als Workflow-Auslöser „Event · Registration Cancelled“ in `EventTriggerHelper` verfügbar), die Stornierungs-E-Mail wird versendet, und Anmeldungen auf der Warteliste rücken in die frei gewordenen Plätze nach. Zahlungszeilen bleiben erhalten.
- **Wiederherstellen** (`POST /:id/restore`, `registrations.edit`). Nur aus `cancelled`. Geprüft wird in dieser Reihenfolge: Keine Person der Anmeldung steht in einer anderen aktiven Anmeldung (409 `already-registered`); Kapazität der Veranstaltung über `RegistrationRepo.restoreWithCapacityCheck`, ein atomares Update im selben Stil wie das Einfügemuster (409 `event-full`); dann Kapazität je Typ und `maxUses` des Gutscheins, wobei die Wiederherstellung mit 409 `type-full` oder `coupon-max-uses` rückgängig gemacht wird, falls eines davon nun überschritten ist. Der wiederhergestellte Status ist `pending`, wenn ein Betrag offen ist, sonst `confirmed`, und `cancelledDate` wird gelöscht. Die Wiederherstellung rückt nicht nach und versendet keine E-Mail.
- **Löschen** (`DELETE /:id`, `registrations.edit`). Abgelehnt mit 409 `registration-has-payments`, wenn die Anmeldung Zeilen in `registrationPayments` hat, damit das Zahlungsbuch nie gelöscht wird; Mitarbeitende stornieren stattdessen. Andernfalls `deleteCascade()` und Nachrücken von der Warteliste.

## Ablauf der Warteliste

Hat die Veranstaltung nicht genug Platz für die ganze Gruppe und ist ihr Flag `waitlistEnabled` aktiv, speichert `register` die Gruppe als `waitlisted` (unter Auslassung der Kapazitätsprüfungen) und sendet die übliche Bestätigungs-E-Mail, die als Platz auf der Warteliste gekennzeichnet ist. Das Nachrücken erfolgt bei `cancel`, bei `delete`, bei einer Bearbeitung, die Personen entfernt, und über den Endpunkt `promote` für Mitarbeitende. Alle münden in `RegistrationRepo.promoteFromWaitlist`, das die längste wartende Anmeldung wählt, die hineinpasst, und sie atomar umstellt. Stornierungen, Löschungen und Bearbeitungen, die Personen entfernen, rücken so lange nach, bis ebenso viele Personen nachgerückt sind, wie ausgeschieden sind:

```sql
UPDATE registrations SET status='pending', waitlistNotifiedDate=NOW()
  WHERE id=? AND status='waitlisted'
    AND (…people on active registrations, plus this one…) <= ?
```

Die Bedingung `status='waitlisted'` verhindert, dass gleichzeitige Nachrückvorgänge dieselbe Zeile doppelt befördern, und die Unterabfrage der Kapazität verhindert, dass durch ein Nachrücken überbucht wird. Nachgerückte Zeilen landen im Status `pending` — nicht `confirmed` —, weil möglicherweise noch ein Betrag offen ist. `RegistrationHelper.sendWaitlistAvailabilityEmail` teilt dem Anmeldenden mit, dass sein Platz frei geworden ist, und verlinkt bei `totalAmount − amountPaid > 0` auf die Seite zum Abschluss der Zahlung. Mit der Zahlung (oder wenn kein Restbetrag offen ist) wird die Anmeldung bestätigt.

:::info
Eine Erhöhung der Kapazität löst nicht automatisch ein Nachrücken aus — Mitarbeitende verwenden nach der Erhöhung die Aktion Promote in der Teilnehmerliste. Stornierungen und Löschungen rücken automatisch nach.
:::

## Client-Oberflächen

- **Assistent in B1App** — ein gemeinsamer Hook, `B1App/src/components/registration/useEventRegistration.ts`, steuert sowohl die Website-Komponente (`components/registration/EventRegister.tsx`) als auch den Bildschirm im Mitgliederportal für Mobilgeräte (`app/[sdSlug]/mobile/components/screens/EventRegisterPage.tsx`) durch die Schritte `info → members → selections → questions → payment → confirm` (die mittleren Schritte werden nur angezeigt, wenn die Veranstaltung Optionen, ein angehängtes Formular oder eine Summe ungleich null hat). Für angemeldete Nutzer ruft der Hook `GET /event/:eventId/household` auf und markiert Haushaltsmitglieder, die bereits angemeldet sind (sie können nicht ausgewählt werden, und der Schritt Info lässt sich nicht fortsetzen, wenn es die angemeldete Person selbst ist). Wird ein Haushaltsmitglied ausgewählt, wird automatisch der erste Typ vorausgewählt, dessen Altersbereich `minAgeYears`/`maxAgeYears` zum Geburtsdatum passt; Typen ohne Altersbereich werden nie automatisch gewählt. Die Schritte Info und Teilnehmer zeigen Auswahlfelder je Teilnehmertyp mit der verbleibenden Kapazität in Echtzeit und den Zuständen „ausverkauft“. Der Hook berechnet außerdem `dueNow` mit derselben Anzahlungsregel wie der Server. Der Zahlungsschritt (`RegistrationPaymentForm.tsx`) zeigt die Bestellübersicht, **Heute fällig** / **Restbetrag später fällig**, wenn `dueNow` unter der Gesamtsumme liegt, die Eingabe des Rabattcodes und — für angemeldete Mitglieder — gespeicherte Zahlungsmethoden über die Registry der Zahlungsanbieter aus apphelper; Gäste tokenisieren eine neue Karte. Die Karte wird mit `dueNow` belastet. Ist `allowPayLater` der Veranstaltung aktiv, sendet die Schaltfläche **Anmelden und später bezahlen** mit `payLater: true`. Der Bildschirm **Registrations** für Mobilgeräte (`screens/RegistrationsPage.tsx`) ist „Meine Anmeldungen“: Status, offener Betrag, Zahlung abschließen (`POST /:id/pay`), Bearbeiten (`PUT /:id` — Kontakt, Teilnehmertypen, Mengen der Optionen), **Fragen beantworten** (erscheint, wenn die Veranstaltung ein `formId` hat und die Anmeldung keine `formSubmissionId`; speichert die Einsendung und verknüpft sie dann mit einem `PUT`, das nur `formSubmissionId` enthält) und Stornieren (ausgeblendet, wenn `allowSelfCancel` der Veranstaltung `false` ist).
- **Einstellungen in B1Admin** — `B1Admin/src/registrations/components/RegistrationSettingsEdit.tsx` enthält die Schalter auf Veranstaltungsebene (Enable Waitlist, `allowSelfCancel`, `allowPayLater`) und die Bestätigungsnachricht sowie Akkordeons für Attendee Types (mit Deposit und Min/Max age), Selections und Discount Codes (`RegistrationTypesEdit.tsx` / `RegistrationSelectionsEdit.tsx` / `RegistrationCouponsEdit.tsx`), die alle über CRUD-Routen unter `/types`, `/selections`, `/coupons` arbeiten. `CopyRegistrationSetupDialog.tsx` kopiert Kapazität, Warteliste-Flag, Schlagwörter und Formular einer anderen anmeldbaren Veranstaltung auf diese Veranstaltung und legt deren Typen, Optionen und Gutscheine als neue Zeilen an; Einträge, deren Name (oder Code) hier schon existiert, werden übersprungen. Das läuft vollständig im Client über die vorhandenen Routen.
- **Teilnehmerliste in B1Admin** — `B1Admin/src/registrations/RegistrationDetailsPage.tsx`: Spalte Typ je Teilnehmer, Spalte Bezahlt/Gesamt mit Chip für den offenen Betrag, Anzahl-Chips je Typ, clientseitige Filter-Chips (Status, Typ, offener Betrag, unbeantwortet), Zeilenaktionen Cancel / Restore / Delete / Promote, **Send Balance Reminder** und CSV-Export der gefilterten Zeilen mit Teilnehmertypen, Optionen, Bezahlt/Gesamt/Offen und den Antworten auf Fragen. `RegistrationDetailDialog.tsx` zeigt das Zahlungsbuch aus `GET /:id`, bearbeitet Teilnehmer und Optionsmengen über `PUT /:id` und öffnet `RegistrationPaymentDialog.tsx` für **Record Payment**, **Record Refund** und die Rückerstattung je Belastung (Gateway); clientseitig ist dies an `Registrations Edit` gebunden, wie auf dem Server. `RegistrationsPage.tsx` teilt die Liste der Veranstaltungen clientseitig in Kommende und Vergangene auf (eine wiederkehrende Veranstaltung bleibt kommend, solange ihre RRULE ein späteres Datum hat).

Abfragen über Modulgrenzen hinweg (Auflösen oder Anlegen der Gastperson, Laden der Gemeinde für E-Mails) laufen über `getMembershipModuleGateway()` — das Content-Modul liest nie direkt Tabellen des Membership-Moduls.

## Verwandte Seiten

- [Giving](./giving.md) — die Gateway-Abstraktion, die Registry der Anbieter und das Tokenisierungsmodell, die diese Funktion wiederverwendet
- [Content-Endpunkte](../api/endpoints/content.md) — die REST-Schnittstelle des Content-Moduls
- [Webhooks](../api/webhooks.md) — die Ereignisse `registration.created` und `registration.cancelled`
- [Modulstruktur](../api/module-structure.md) — wie das Content-Modul serverseitig organisiert ist
