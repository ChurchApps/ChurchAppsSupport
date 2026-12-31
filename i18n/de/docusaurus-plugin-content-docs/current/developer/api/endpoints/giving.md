---
title: "Giving-Endpunkte"
description: "Referenz der Giving-API: Spenden, Stapel, Fonds, Kampagnen und Zusagen, Gateways, Abos und Zahlungsmethoden mit Auth- und Rechteregeln."
---

# Giving-Endpunkte

<div class="article-intro">

Das Giving-Modul verwaltet Spenden, Fonds, Kampagnen für Zusagen, Zahlungsabwicklung, Daueraufträge und verwandte Finanzvorgänge. Es unterstützt mehrere Zahlungsgateways (Stripe, PayPal), verarbeitet einmalige und wiederkehrende Spenden, verfolgt Spendenstapel, erfasst Zusagen zu Kampagnen und bietet Webhook-Verarbeitung für asynchrone Zahlungsereignisse.

</div>

**Basispfad:** `/giving`

## Spenden

Basispfad: `/giving/donations`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.View or own personId | Alle Spenden auflisten. Filtern mit `?batchId=` oder `?personId=`. Donations.Enter ohne Donations.View darf `?batchId=` nur für einen geöffneten Stapel verwenden (`401` für einen geschlossenen oder einen anderen Filter). Bei `?personId=` werden Zuwendungen an nicht absetzbare Fonds ausgelassen (wie auf Spendenbescheinigungen), sofern der Aufrufer mit Donations.View nicht `&includeNonDeductible=1` anhängt. Das tut der Personendatensatz von B1Admin. Mit `?startDate=&endDate=` stattdessen (nur Donations.View) werden die Spenden innerhalb des Zeitraums zurückgegeben (einschließlich); beide Daten sind als `YYYY-MM-DD` erforderlich, andernfalls `400`. Die Spendenbescheinigungsseiten von B1Admin fragen auf diese Weise ein Kalenderjahr ab, statt der gesamten Historie der Gemeinde |
| GET | `/:id` | JWT | Donations.View or Donations.Enter | Eine Spende anhand der ID abrufen. Donations.Enter ohne Donations.View erhält `401`, sofern der Stapel der Spende nicht geöffnet ist |
| GET | `/my` | JWT | — | Spenden des aktuellen Benutzers abrufen |
| GET | `/my/summary?year=` | JWT | — | Spendensumme des aktuellen Benutzers für ein Jahr (standardmäßig dieses Jahr): `{ year, total, count, currency, isConverted }`; die Summen werden in die Gemeindewährung umgerechnet. Liefert die Daten für die Spendenvorschau auf der Startseite der Mitglieder |
| GET | `/summary` | JWT | Donations.ViewSummary | Spendenzusammenfassung abrufen. Filtern mit `?startDate=&endDate=&type=`. Verwenden Sie `type=person` für eine Aufschlüsselung pro Person |
| GET | `/kpis?startDate=&endDate=&fundId=` | JWT | Donations.ViewSummary | Dashboard-Summen für den Zeitraum (ohne Angabe: alles seit 2000 bis jetzt), optional für einen Fonds: `{ totalGiving, avgGift, donorCount, donationCount, currency, isConverted, amountsByCurrency }`. Gezählt werden nur Spenden mit Status `complete` oder ohne Status. Beträge werden mit den Wechselkursen des Servers in die Gemeindewährung umgerechnet |
| GET | `/exchange-rates` | JWT | — | Die Gemeindewährung und die Wechselkurstabelle des Servers für sie: `{ base, rates, asOf }`. `base` ist die Währung des ersten Gateways, sonst die Einstellung `currency` der Gemeinde, sonst `usd`; `rates` ist leer, wenn keine Kurse verfügbar sind. Kurse werden niemals vom Client angenommen |
| GET | `/failed` | JWT | Donations.View | Spenden mit Status `failed` auflisten, neueste zuerst. Jede Zeile enthält zusätzlich `gatewayMessage` (die letzte Fehlermeldung, die für den Gateway-Kunden des Spenders protokolliert wurde) und `canRetry` (true, wenn eines der Gateways der Gemeinde Wiederholungen unterstützt). Eine Zahlung wiederholen Sie mit `POST /giving/donate/retry/:donationId` |
| POST | `/` | JWT | Donations.Edit or Donations.Enter | Spenden (als Stapel) erstellen oder aktualisieren. Bei alleiniger Berechtigung Donations.Enter müssen sowohl der Zielstapel als auch (bei einer Aktualisierung) der aktuelle Stapel der Spende geöffnet sein; Gateway-Zahlungen (mit `transactionId`) können nicht geändert werden. Andernfalls `403 { "error": "This batch is closed." }` |
| DELETE | `/:id` | JWT | Donations.Edit or Donations.Enter | Eine Spende löschen. Nur Donations.Enter: Die Spende muss in einem geöffneten Stapel liegen und darf keine Gateway-Zahlung sein, andernfalls `403` |

### Beispiel: Spenden nach Stapel auflisten

```
GET /giving/donations?batchId=abc-123
Authorization: Bearer <token>
```

```json
[
  {
    "id": "don-456",
    "batchId": "abc-123",
    "personId": "per-789",
    "donationDate": "2025-03-15T00:00:00.000Z",
    "amount": 100.00,
    "method": "card"
  }
]
```

### Beispiel: Spendenzusammenfassung abrufen

```
GET /giving/donations/summary?startDate=2025-01-01&endDate=2025-12-31
Authorization: Bearer <token>
```

```json
[
  {
    "week": "2025-01-06",
    "fund": "General Fund",
    "totalAmount": 2500.00,
    "count": 15
  }
]
```

## Spendenstapel {#donation-batches}

Basispfad: `/giving/donationbatches`

Beim Löschen eines Stapels werden auch alle Spenden innerhalb des Stapels gelöscht.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/?startDate=` | JWT | Donations.ViewSummary or Donations.Enter | Alle Spendenstapel auflisten oder mit `startDate` (`YYYY-MM-DD`, sonst `400`) nur jene, die an oder nach diesem Datum liegen. Donations.Enter ohne Donations.ViewSummary, Donations.View oder Donations.Edit erhält nur geöffnete Stapel |
| GET | `/:id` | JWT | Donations.ViewSummary or Donations.Enter | Einen Spendenstapel anhand der ID abrufen. Gleiche Regel: Ein geschlossener Stapel ist für Donations.Enter allein `404` |
| POST | `/` | JWT | Donations.Edit or Donations.Enter | Spendenstapel erstellen oder aktualisieren. Nur Donations.Enter: Das Aktualisieren eines bestehenden Stapels setzt voraus, dass er geöffnet ist, andernfalls `403 { "error": "This batch is closed." }`. `status` wird hier ignoriert, sodass das Speichern eines Stapels ihn nicht wieder öffnen kann |
| POST | `/:id/close` | JWT | Donations.Edit | Einen Stapel schließen: setzt `status` auf `closed`, `closedDate` auf den aktuellen Zeitpunkt und `closedBy` auf die Benutzer-ID des Aufrufers. Gibt den Stapel zurück |
| POST | `/:id/reopen` | JWT | Donations.Edit | Einen Stapel wieder öffnen: setzt `status` auf `open` und leert `closedDate` und `closedBy`. Gibt den Stapel zurück |
| DELETE | `/:id` | JWT | Donations.Edit | Einen Stapel und alle seine Spenden löschen |

Jeder Stapel enthält `status` (`open` oder `closed`; neue und bereits vorhandene Stapel sind `open`), `closedDate` und `closedBy`. Donations.Edit kann Spenden in jedem Stapel ändern. Donations.Enter (im Rollen-Editor als **Spenden erfassen** angezeigt) kann Spenden und Fondsaufteilungen nur lesen, hinzufügen, ändern oder löschen, solange deren Stapel geöffnet ist, und sieht allein keine geschlossenen Stapel.

## Spenden (Donate)

Basispfad: `/giving/donate`

Verarbeitet den öffentlichen Spendenablauf einschließlich Belastungen, Daueraufträgen, Webhooks und Gebührenberechnungen sowie die Aktionen des Personals nach der Spende: das Wiederholen einer fehlgeschlagenen Zahlung und die Erstattung einer abgeschlossenen. [Giving-Architektur](../../architecture/giving.md) beschreibt den Ablauf von Anfang bis Ende.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/gateways/:churchId` | Public | — | Verfügbare Zahlungsgateways einer Gemeinde abrufen (nur öffentliche Schlüssel) |
| POST | `/client-token` | JWT | — | Client-Token für die Initialisierung des Gateways erzeugen |
| POST | `/create-order` | JWT | — | Eine Zahlungsbestellung erstellen (Checkout im PayPal-Stil) |
| POST | `/charge` | JWT | — | Eine einmalige Spendenbelastung verarbeiten |
| POST | `/subscribe` | JWT | — | Ein wiederkehrendes Spenden-Abonnement erstellen |
| POST | `/log` | Public | — | Eine Spende protokollieren. Body: `{ donation, fundData }` |
| POST | `/webhook/:provider` | Public | — | Zahlungs-Webhook-Ereignisse empfangen (Stripe, PayPal). Erfordert `?churchId=` |
| POST | `/retry/:donationId` | JWT | Donations.Edit | Eine fehlgeschlagene Gateway-Zahlung wiederholen. Die Spende muss den Status `failed` und eine `transactionId` haben, und die Gemeinde braucht ein Gateway, das Wiederholungen unterstützt (Stripe, und nur für fehlgeschlagene Abo-Rechnungen, deren Transaktions-IDs mit `in_` beginnen). Bittet das Gateway, die Rechnung erneut zu bezahlen, was den Spender belastet; sobald sie bezahlt ist, wird der Status der Spende auf `complete` gesetzt und die Antwort ist `{ success: true }`. `404`, wenn die Spende nicht gefunden wird; `400` mit `{ error }` für jede andere Ablehnung oder eine Wiederholung, die nicht gelingt |
| POST | `/refund/:donationId` | JWT | Donations.Edit | Den Restbetrag einer Gateway-Spende erstatten. Eine Teilerstattung erfolgt im Gateway selbst und erreicht die Gabe über den Webhook (siehe [Erstattungen](../../architecture/giving.md#refunds)). Die Spende muss den Status `complete` (oder keinen) und eine `transactionId` haben, und die Gemeinde braucht ein Gateway, das Erstattungen unterstützt (Stripe, für Transaktions-IDs, die mit `ch_` oder `pi_` beginnen). Legt die Erstattung beim Gateway an, das das Geld an den Spender zurückgibt, setzt dann den Status der Spende auf `refunded` und gibt `{ success: true, refundId }` zurück. `404`, wenn die Spende nicht gefunden wird; `400` mit `{ error }` für jede andere Ablehnung oder eine fehlgeschlagene Erstattung |
| POST | `/replay-stripe-events` | JWT | Donations.Edit | Stripe-Ereignisse für einen Zeitraum erneut abspielen. Body: `{ startDate, endDate, dryRun }`. Daten, die vor dem 30-Tage-Ereignisverlauf von Stripe liegen, werden aus den Abbuchungen von Stripe ergänzt, zurück bis zum 1. Februar 2026; erstattete und beanstandete Zahlungen werden als `skipped` gemeldet |
| POST | `/fee` | Public | — | Transaktionsgebühren berechnen. Body: `{ type, provider, gatewayId, amount, currency }`. Erfordert `?churchId=`. Mit `provider` oder `gatewayId` liefert `type: "ach"` die Gebühr für Banküberweisungen (ACH), jeder andere oder fehlende `type` die Kartengebühr; ohne eines von beiden muss `type` `creditCard` oder `ach` sein |
| POST | `/captcha-verify` | Public | — | reCAPTCHA-Token prüfen. Body: `{ token, churchId? }`. Eine menschliche Antwort liefert `{ response: "human", pass }`, wobei `pass` ein signierter Gast-Spendenpass ist, der 10 Minuten gültig ist (und nur für `churchId` gilt, falls eine übermittelt wurde) |
| POST | `/register-domain` | Public | — | Eine Website-Domain beim Stripe-Gateway der Gemeinde als Zahlungsmethoden-Domain registrieren, was Wallet-Zahlungen wie Apple Pay für diesen Host benötigen. Body: `{ churchId, domain }`. Die Domain muss die eigene `b1.church`-Subdomain der Gemeinde oder eine zur Gemeinde gehörende Custom-Domain sein, andernfalls `400`. Gibt `{ registered: true, created }` oder `{ registered: false, reason }` zurück, wobei `reason` `local` (localhost) oder `unsupported` ist. Ein wiederholter Aufruf für dieselbe Gemeinde und Domain innerhalb einer Stunde gibt `{ registered: true, created: false }` zurück, ohne das Gateway zu kontaktieren. `404`, wenn die Gemeinde kein Stripe-Gateway hat; `502`, wenn der Gateway-Aufruf fehlschlägt |

Ein Aufrufer, der nicht angemeldet ist oder dessen Anmeldung noch keiner Gemeinde zugeordnet ist, ist bei den Geldrouten ein **Gast**.

Wenn die API mit `CAPTCHA_ENFORCE=true` läuft, müssen Gastaufrufe (ohne Anmeldung) an `/giving/donate/create-order`, `/charge`, `/subscribe`, `/giving/paymentmethods/addcard` und `/giving/paymentmethods/ach-setup-intent-anon` (sowie an bepreiste Gast-Aufrufe von `POST /content/registrations/register`) das `captchaPass` im Body enthalten. Andernfalls antworten sie mit 403 `Captcha verification required`. Der Pass kann bis zu seinem Ablauf wiederverwendet werden, da der Stripe-Gastablauf zwei Aufrufe ausführt (Karte hinterlegen, dann belasten). Aufrufe von angemeldeten Gemeindemitgliedern sind nicht betroffen. `CAPTCHA_ENFORCE` ist standardmäßig `false`; die Gastspendenformulare von `@churchapps/apphelper` senden den Pass automatisch.

Diese `/giving`-Routen geben außerdem `429` zurück, wenn in einer Stunde zu viele Versuche erfolgen. Aufrufer mit Donations.Edit sind ausgenommen, außer bei `create-order`. `ach-setup-intent-anon` zählt immer als Gastversuch.

| Aufrufer | Versuche pro Stunde | Abgelehnte Zahlungen pro Stunde |
|---|---|---|
| Gast | 60 pro IP-Adresse und 600 Gastversuche für die gesamte Gemeinde | 15 pro IP-Adresse |
| Angemeldetes Mitglied | 200 pro Anmeldung | 15 pro Anmeldung |

### Beispiel: Spendenbelastung verarbeiten

```
POST /giving/donate/charge
Authorization: Bearer <token>

{
  "provider": "stripe",
  "amount": 50.00,
  "currency": "usd",
  "person": { "id": "per-123", "email": "donor@example.com" },
  "funds": [{ "id": "fund-001", "name": "General Fund", "amount": 50.00 }],
  "church": { "name": "First Church", "subDomain": "firstchurch" }
}
```

```json
{
  "id": "ch_abc123",
  "status": "succeeded",
  "provider": "stripe"
}
```

### Beispiel: Wiederkehrendes Abonnement erstellen

```
POST /giving/donate/subscribe
Authorization: Bearer <token>

{
  "provider": "stripe",
  "amount": 100.00,
  "customerId": "cus_abc123",
  "interval": { "interval_count": 1, "interval": "month" },
  "billing_cycle_anchor": 1710460800,
  "person": { "id": "per-123", "email": "donor@example.com" },
  "funds": [{ "id": "fund-001", "name": "General Fund", "amount": 100.00 }],
  "church": { "name": "First Church", "subDomain": "firstchurch" }
}
```

```json
{
  "id": "sub_xyz789",
  "status": "active",
  "provider": "stripe"
}
```

## Fonds

Basispfad: `/giving/funds`

Das Anzeigen von Fonds erfordert keine Berechtigung, `GET /` enthält jedoch ausgeblendete Fonds (`visible` auf `false`) nur für Aufrufer mit Donations.View oder Donations.Edit.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Alle Fonds auflisten |
| GET | `/:id` | JWT | — | Einen Fonds anhand der ID abrufen |
| GET | `/churchId/:churchId` | Public | — | Alle Fonds einer bestimmten Gemeinde abrufen (öffentlich) |
| GET | `/public/:churchId/:fundId/total?startDate=&endDate=` | Public | — | Die Spendensumme eines Fonds abrufen: `{ fundId, totalAmount, donationCount }`. Versorgt das Element `campaignProgress` des Website-Builders |
| POST | `/` | JWT | Donations.Edit | Fonds erstellen oder aktualisieren |
| DELETE | `/:id` | JWT | Donations.Edit | Einen Fonds löschen |

## Fondsspenden

Basispfad: `/giving/funddonations`

Erfasst, wie einzelne Spenden auf Fonds verteilt werden.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.View | Fondsspenden auflisten. Filtern mit `?batchId=`, `?donationId=`, `?personId=`, `?fundId=` oder `?fundName=`. Optional mit `?startDate=&endDate=` nach Datum eingrenzen. Donations.Enter ohne Donations.View darf `?batchId=` oder `?donationId=` nur für eine Gabe in einem geöffneten Stapel verwenden |
| GET | `/:id` | JWT | Donations.View | Eine Fondsspende anhand der ID abrufen |
| GET | `/my` | JWT | — | Fondsspenden des aktuellen Benutzers abrufen |
| GET | `/totals?fundId=&startDate=&endDate=` | JWT | Donations.View | Gesamtbetrag, der an einen Fonds gegeben wurde, in der Gemeindewährung: `{ totalAmount, currency, isConverted, amountsByCurrency }`. `fundId` ist erforderlich (sonst `400`); der Datumsbereich gilt nur, wenn beide Daten gesendet werden. Gezählt werden nur Spenden mit Status `complete` oder ohne Status |
| POST | `/` | JWT | Donations.Edit or Donations.Enter | Fondsspenden (als Stapel) erstellen oder aktualisieren. Nur Donations.Enter: Die übergeordnete Spende muss in einem geöffneten Stapel liegen und darf keine Gateway-Zahlung sein, andernfalls `403` |
| DELETE | `/:id` | JWT | Donations.Edit or Donations.Enter | Eine Fondsspende löschen. Für Donations.Enter gilt dieselbe Regel zum geöffneten Stapel |

## Kampagnen

Basispfad: `/giving/campaigns`

Eine Kampagne ist eine Zusagenaktion, die an einen Fonds gebunden ist. Felder: `fundId`, `name`, `description`, `goalAmount`, `startDate`, `endDate` (optional), `showPublic` und `allowSelfPledge`. Der Fortschritt vergleicht Zusagen mit Spenden: Der gegebene Betrag ist die Summe der Fondsspenden an den Fonds der Kampagne aus Spenden, die vom `startDate` bis zum `endDate` datiert sind (ohne `endDate` offen), mit Status `complete` oder ohne Status, gruppiert nach Person.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Die Kampagnen der Gemeinde auflisten, sortiert nach Startdatum, dann Name |
| GET | `/:id` | JWT | — | Eine Kampagne anhand der ID abrufen |
| GET | `/churchId/:churchId` | Public | — | Fortschritt für die öffentlichen Kampagnen einer Gemeinde: jene mit gesetztem `showPublic`, deren `endDate` nicht verstrichen ist. Gibt `[{ campaign, totalPledged, totalGiven, pledgeCount, donorCount }]` zurück, ohne Daten pro Person |
| GET | `/progress` | JWT | Donations.ViewSummary | Fortschrittssummen für jede Kampagne: `[{ campaign, totalPledged, totalGiven, pledgeCount, donorCount }]` |
| GET | `/progress/people` | JWT | Donations.ViewSummary | Eine Zeile pro Person und Kampagne, über alle Kampagnen: `[{ campaignId, campaignName, personId, pledgeId, pledgedAmount, givenAmount, status }]`. `status` ist `notStarted`, `inProgress`, `fulfilled`, `beyondPledged` oder `nonPledged` (hat gegeben, ohne zuzusagen). Gaben ohne Person werden unter `personId: null` gruppiert |
| GET | `/:id/progress` | JWT | Donations.ViewSummary | Fortschrittssummen für eine Kampagne, plus `rows` mit derselben Aufschlüsselung pro Person (ohne `campaignName`). `404`, wenn die Kampagne nicht gefunden wird |
| POST | `/` | JWT | Donations.Edit | Kampagnen erstellen oder aktualisieren (Stapel) |
| DELETE | `/:id` | JWT | Donations.Edit | Eine Kampagne löschen (weiches Löschen) und ihre Zusagen dauerhaft löschen |

## Zusagen

Basispfad: `/giving/pledges`

Eine Zusage ist der Betrag, den eine Person für eine Kampagne verbindlich zusagt: `{ campaignId, personId, amount }`. Eine Person hat pro Kampagne eine Zusage. Die `/my`-Routen erlauben einem angemeldeten Mitglied, die eigenen Zusagen zu verwalten.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.View or own personId | Zusagen auflisten. Filtern mit `?campaignId=` (nur Donations.View) oder `?personId=`. Ohne Donations.View muss der Aufrufer seine eigene `personId` übergeben |
| GET | `/:id` | JWT | Donations.View | Eine Zusage anhand der ID abrufen |
| GET | `/my` | JWT | — | Die Zusagen des aktuellen Benutzers mit Fortschritt: `[{ pledge, campaign, givenAmount, status }]`. `givenAmount` ist, was er für diese Kampagne gegeben hat, und `status` verwendet dieselben Werte wie der Kampagnenfortschritt |
| POST | `/` | JWT | Donations.Edit | Zusagen erstellen oder aktualisieren (Stapel). Eine neue Zusage für eine Person, die in dieser Kampagne bereits eine hat, aktualisiert die bestehende Zusage, statt eine zweite hinzuzufügen |
| POST | `/my` | JWT | — | Die Zusage des aktuellen Benutzers für eine Kampagne erstellen oder ändern. Body: `{ campaignId, amount }`. `amount` muss größer als null sein, und für die Kampagne muss `allowSelfPledge` gesetzt sein, andernfalls `400`. Eine bestehende Zusage für diese Kampagne wird aktualisiert |
| DELETE | `/:id` | JWT | Donations.Edit | Eine Zusage löschen |
| DELETE | `/my/:id` | JWT | — | Eine eigene Zusage des aktuellen Benutzers löschen. `401`, wenn die Zusage nicht ihm gehört oder nicht existiert |

## Gateways

Basispfad: `/giving/gateways`

Verwaltet die Konfiguration der Zahlungsgateways (Stripe, PayPal usw.). Gateway-Geheimnisse werden im Ruhezustand verschlüsselt.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Alle Gateways der Gemeinde auflisten |
| GET | `/:id` | JWT | Settings.Edit | Ein Gateway anhand der ID abrufen |
| GET | `/churchId/:churchId` | Public | — | Gateways einer Gemeinde abrufen (nur öffentliche Schlüssel) |
| GET | `/configured/:churchId` | Public | — | Prüfen, ob für eine Gemeinde ein Zahlungsgateway konfiguriert ist |
| POST | `/` | JWT | Settings.Edit | Gateways erstellen oder aktualisieren (verschlüsselt Schlüssel, richtet Webhooks und Produkte ein) |
| PATCH | `/:id` | JWT | Settings.Edit | Ein Gateway teilweise aktualisieren |
| DELETE | `/:id` | JWT | Settings.Edit | Ein Gateway löschen (entfernt auch dessen Webhooks) |

### Beispiel: Gateway-Konfiguration prüfen

```
GET /giving/gateways/configured/church-123
```

```json
{
  "configured": true
}
```

## Kunden

Basispfad: `/giving/customers`

Verknüpft Personen mit ihren Kundendatensätzen beim Zahlungsgateway.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.ViewSummary | Alle Kunden auflisten |
| GET | `/:id` | JWT | Donations.ViewSummary or own record | Einen Kunden anhand der ID abrufen |
| GET | `/:id/subscriptions` | JWT | Donations.ViewSummary or own record | Gateway-Abonnements eines Kunden abrufen |
| DELETE | `/:id` | JWT | Donations.Edit | Einen Kunden löschen |

## Abonnements

Basispfad: `/giving/subscriptions`

Verwaltet wiederkehrende Spendenabonnements.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.ViewSummary | Alle Abonnements auflisten |
| GET | `/:id` | JWT | Donations.ViewSummary | Ein Abonnement anhand der ID abrufen |
| POST | `/` | JWT | Donations.Edit or own subscription | Abonnements beim Zahlungsgateway aktualisieren |
| POST | `/:id/pause` | JWT | Donations.Edit or own subscription | Eine wiederkehrende Spende beim Zahlungsgateway pausieren. Ein optionaler `provider` (Query oder Body) wählt das Gateway; andernfalls wird der Anbieter des Kunden des Abonnements verwendet, dann ein beliebiges Gateway, das Abos unterstützt. Bei Stripe setzt dies `pause_collection` mit dem Verhalten `void`, sodass während der Pause erstellte Rechnungen annulliert werden und der Spender nicht belastet wird. Der gespeicherte Abo-Datensatz wird nicht verändert. Gibt `{ success: true }` zurück. `400`, wenn kein Gateway konfiguriert ist; `500` mit `{ error: "Subscription pause failed" }`, wenn das Gateway den Aufruf ablehnt, was jedes Gateway außer Stripe tut |
| POST | `/:id/resume` | JWT | Donations.Edit or own subscription | Eine pausierte wiederkehrende Spende fortsetzen (bei Stripe wird `pause_collection` entfernt, sodass die Belastungen weiterlaufen). Gleiche Gateway-Auswahl, Berechtigung und Antworten wie bei `/pause`, mit `500` `{ error: "Subscription resume failed" }` bei einem Fehler |
| DELETE | `/:id` | JWT | Donations.Edit or own subscription | Ein Abonnement kündigen und aus der Datenbank entfernen. Body: `{ provider, reason }` |

## Abonnement-Fonds

Basispfad: `/giving/subscriptionfunds`

Erfasst die Fondszuordnungen für wiederkehrende Abonnements.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.View or own subscription | Abonnement-Fonds auflisten. Filtern mit `?subscriptionId=` |
| GET | `/:id` | JWT | Donations.ViewSummary | Einen Abonnement-Fonds anhand der ID abrufen |
| DELETE | `/:id` | JWT | Donations.Edit | Einen Abonnement-Fonds löschen |
| DELETE | `/subscription/:id` | JWT | Donations.Edit or own subscription | Alle Fonds eines Abonnements löschen |

## Zahlungsmethoden

Basispfad: `/giving/paymentmethods`

Verwaltet gespeicherte Zahlungsmethoden (Karten, Bankkonten) über die APIs der Zahlungsgateways.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/personid/:id` | JWT | Donations.View or own personId | Alle gespeicherten Zahlungsmethoden einer Person abrufen (Karten, Bankkonten) |
| POST | `/addcard` | JWT | — | Eine Kartenzahlungsmethode hinzufügen. Body: `{ id, personId, customerId, email, name, churchId, provider }` |
| POST | `/updatecard` | JWT | Donations.Edit or own personId | Kartendaten aktualisieren. Body: `{ personId, paymentMethodId, cardData, provider }` |
| POST | `/ach-setup-intent` | JWT | Donations.Edit or own personId | Einen Stripe-ACH-SetupIntent für die Verknüpfung eines Bankkontos erstellen. Body: `{ personId, customerId, email, name, churchId }` |
| POST | `/ach-setup-intent-anon` | Public | — | Einen anonymen ACH-SetupIntent für Gastspenden erstellen. Body: `{ email, name, churchId, gatewayId }` |
| POST | `/addbankaccount` | JWT | Donations.Edit or own personId | Ein Bankkonto über ein Token hinzufügen (veraltet; verwenden Sie `ach-setup-intent`). Body: `{ id, personId, customerId, email, name }` |
| POST | `/updatebank` | JWT | Donations.Edit or own personId | Bankkontodaten aktualisieren. Body: `{ paymentMethodId, personId, bankData, customerId }` |
| POST | `/verifybank` | JWT | Donations.Edit or own customer | Ein Bankkonto mit Kleinstbeträgen (Micro-Deposits) verifizieren. Body: `{ paymentMethodId, customerId, amountData }` |
| DELETE | `/:id/:customerid` | JWT | Donations.Edit or own customer | Eine Zahlungsmethode (Karte oder Bankkonto) löschen. Gibt `409` mit `code: "payment_method_in_use"` zurück, wenn noch ein aktives wiederkehrendes Geschenk sie verwendet; kündigen oder verweisen Sie das Abonnement zuerst auf eine andere Methode |

## Ereignisprotokoll

Basispfad: `/giving/eventLog`

Protokolliert Webhook-Ereignisse der Zahlungsgateways zur Prüfung und Duplikatserkennung.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.ViewSummary | Alle Ereignisprotokolle auflisten |
| GET | `/:id` | JWT | Donations.ViewSummary | Ein Ereignisprotokoll anhand der ID abrufen |
| GET | `/type/:type` | JWT | Donations.ViewSummary | Ereignisprotokolle nach Ereignistyp gefiltert abrufen |
| POST | `/` | JWT | Donations.Edit | Ereignisprotokolle erstellen oder aktualisieren |
| DELETE | `/:id` | JWT | Donations.Edit | Ein Ereignisprotokoll löschen |

## Verwandte Seiten

- [Giving-Architektur](../../architecture/giving.md) — Systemübersicht über die Gateways, den Spendenablauf, Webhooks und die Wiederherstellung fehlgeschlagener Zahlungen
- [Membership-Endpunkte](./membership.md) — Personen, Gemeinden, Gruppen, Rollen und Berechtigungen
- [Authentifizierung und Berechtigungen](./authentication.md) — Anmeldeablauf, JWT, OAuth, Berechtigungsmodell
- [Modulstruktur](../module-structure.md) — Muster der Code-Organisation
