---
title: "Giving-Architektur"
description: "Entwicklerleitfaden zu ChurchApps-Giving: wie B1 Admin und B1.church Spenden über die Gateways Stripe, PayPal, Kingdom Funding, Paystack oder PawaPay senden."
---

# Giving-Architektur

<div class="article-intro">

ChurchApps betreibt Spenden nach einem Gateway-Modell: Die Gemeinde unterhält ihr eigenes Stripe-Konto (oder PayPal, Kingdom Funding, Paystack bzw. PawaPay), und B1 steht nie als Plattform-Zahlungsabwickler im Geldfluss. Kartendaten werden im Browser tokenisiert und erreichen nie einen Server von ChurchApps. Diese Seite beschreibt den gesamten Stack: die clientseitige Anbieter-Registry in `@churchapps/apphelper`, die Gateway-Abstraktion der GivingApi, das Datenmodell der Spenden und wie Webhooks der Gateways wieder in die Datenbank übernommen werden.

</div>

## Überblick

```
┌─────────────────────────────┐                   ┌───────────────────────────────────────┐
│  B1App / B1Admin (browser)  │                   │  Payment gateway                      │
│                             │                   │  (Stripe / PayPal / KF / Paystack)  │
│  @churchapps/apphelper      │                   │                                       │
│  ┌───────────────────────┐  │ card entry in the │  Stripe Elements · KF tokenizer ·     │
│  │ Payment provider      │──┼──────────────────▶│  PayPal Hosted Fields                 │
│  │ registry              │  │◀── token / nonce ─│  (card never reaches a B1 server)     │
│  │ getPaymentProvider()  │  │                   └──────────▲────────────────┬───────────┘
│  │ Stripe · PayPal · KF  │  │                              │                │
│  └──────────┬────────────┘  │                              │                │
└─────────────┼───────────────┘                              │                │
              │  POST /giving/donate/charge | /subscribe     │                │
              │  { token, amount, funds, person }            │                │
              ▼                            charge / subscribe│                │ signed webhook
┌─────────────────────────────────────────────┐ (secret key) │                │ event
│  GivingApi — /giving module                 │──────────────┘                │
│  DonateController → GatewayService          │                               │
│  → GatewayFactory → IGatewayProvider        │◀──────────────────────────────┘
│  donations · funds · subscriptions · …      │  POST /giving/donate/webhook/:provider
└─────────────────────┬───────────────────────┘
                      │  save donations + fundDonations — dedup via eventLogs / transactionId
                      ▼
        SQLite (giving tables, church file)
```

Drei Grundsätze gelten im gesamten Stack:

1. **Das Gateway hält die Karte.** Das Eingabe-Widget jedes Anbieters tokenisiert im Browser; die API erhält nur ein Token, eine Nonce oder eine Bestell-ID.
2. **Eine Abstraktion, viele Anbieter.** Der Browser löst einen `PaymentProvider` aus einer Registry auf; der Server löst einen `IGatewayProvider` aus einer Factory auf. Beide arbeiten mit demselben normalisierten Anbieternamen, der im Gateway-Datensatz gespeichert ist.
3. **Webhooks sind die Quelle der Wahrheit für die Abwicklung.** Eine Antwort auf eine Belastung wird optimistisch erfasst, doch der signierte Webhook des Gateways bestätigt (oder legt an) die abgeschlossene Spende — mit Idempotenz-Schutz auf beiden Seiten.

## Clientseitig: die Registry der Zahlungsanbieter (`@churchapps/apphelper`)

Die Registry liegt in `Packages/apphelper/src/donations/providers/`; die Widgets und Hilfsfunktionen jedes Anbieters liegen in einem eigenen Unterordner (`providers/stripe/`, `providers/paypal/`, `providers/kingdomfunding/`, `providers/paystack/`, `providers/pawapay/`). Außerhalb von `providers/` verzweigt nichts anhand eines Anbieternamens. Ein `PaymentProvider` (siehe `providers/types.ts`) bündelt alles, was eine Host-App für ein Gateway benötigt: einen `descriptor` (Bezeichnungen für die Administration, unterstützte Währungen, Gebührenfelder, Standard-Gebührensätze, Links zu Dashboard und Anmeldung), eine Gruppe von `capabilities`-Flags (gespeicherte Karten, ACH, wiederkehrende Zahlungen, Eingabe neuer Karten direkt im Formular, implizites Speichern beim Tokenisieren), die React-Widgets für die Eingabe durch Mitglieder (`MemberWrapper`/`MemberEntry`), für Gastspenden (`GuestForm`), für die Bearbeitung gespeicherter Zahlungsmethoden (`MethodEditForm`) und für Zahlungen über Formularfragen (`FormPayment`) sowie `buildChargeRequest(ctx, token)` — die einzige Stelle, an der sich die Struktur der Belastungsanfrage je Anbieter unterscheidet. Der `MemberWrapper` jedes Anbieters lädt sein eigenes SDK anhand des öffentlichen Schlüssels aus dem Gateway-Datensatz, sodass Host-Apps nie ein Gateway-SDK importieren (B1App und B1Admin haben keine Abhängigkeit von `@stripe/*`). `pickDefaultGateway(gateways, capability?)` legt zentral fest, welches der Gateways einer Gemeinde eine Oberfläche verwenden soll.

`providers/registry.ts` enthält die integrierten Anbieter. Sie werden **per Wert referenziert** und nicht über einen Seiteneffekt beim Laden des Moduls registriert, sodass das Tree-Shaking des Bundlers die Registrierung nie entfernen kann:

```typescript
for (const p of [StripeProvider, KingdomFundingProvider, PayPalProvider, PaystackProvider, PawaPayProvider]) builtins.set(p.key, p);
```

| Funktion | Zweck |
|----------|---------|
| `getPaymentProvider(name)` | Auflösung über den normalisierten Namen; fällt auf Stripe zurück, damit ein falsch konfigurierter Anbieter das Spendenformular nicht hart abstürzen lässt |
| `registerPaymentProvider(p)` | Registriert zur Laufzeit einen zusätzlichen Anbieter (etwa ein eigenes Gateway einer Host-App) |
| `listPaymentProviders()` | Zählt integrierte und eigene Anbieter auf — dient dem Aufbau der Auswahlliste für Gateways in der Administration |
| `hasPaymentProvider(name)` | Prüft die Zugehörigkeit |

**Integrierte clientseitige Anbieter: Stripe, PayPal, Kingdom Funding, Paystack, PawaPay.** B1App und B1Admin *lesen* die Registry nur (`getPaymentProvider`, `listPaymentProviders`); keine von beiden ruft `registerPaymentProvider` auf — die Registrierung bleibt innerhalb von apphelper.

Jeder Anbieter tokenisiert auf eine andere Weise, doch alle halten die Karte aus B1 heraus:

| Anbieter | Eingabe-Widget | An die API zurückgegebenes Token |
|----------|--------------|-----------------------|
| Stripe | Stripe-`Elements`-`CardElement` → `stripe.createPaymentMethod(...)`; das Gastformular bindet außerdem ein `ExpressCheckoutElement` ein (Apple Pay / Google Pay, für einmalige Spenden), dessen `onConfirm` dieselbe `pm_…`-ID liefert | ID der Zahlungsmethode (`pm_…`); Bankkonto über `/paymentmethods/ach-setup-intent` — Financial Connections `us_bank_account` für USD-Gateways, kanadisches PAD `acss_debit` (gehostetes Mandat-Modal, Mandat `default_for` Rechnungen/Abonnements; Einmalbelastungen übergeben die Mandats-ID) für CAD-Gateways |
| Kingdom Funding | Gehosteter Tokenizer-Formular, gesteuert über den öffentlichen Gateway-Schlüssel | Einmal verwendbare Nonce |
| PayPal | PayPal Hosted Fields (Karte, wiederkehrend) sowie PayPal Smart Buttons mit Venmo-Finanzierung (einmalig); beide nutzen einen gemeinsamen SDK-Ladevorgang und die serverseitige Bestellung, die über `/donate/client-token` + `/donate/create-order` erstellt wird | Erfasste Bestell-ID |
| Paystack | Paystack-Inline-Popup (`js.paystack.co/v2/inline.js`) — das Popup selbst nimmt die Zahlung entgegen (Karte, Mobile Money, Banküberweisung, USSD) | Referenz der bezahlten Transaktion; gespeicherte Methoden sind Paystack-`AUTH_…`-Autorisierungscodes |
| PawaPay | `MobileMoneyEntry` (Netzwerk und Telefonnummer); `tokenize()` startet die Zahlung, fragt ab, bis der Spender sie auf dem Telefon bestätigt hat, und liefert erst dann ein Ergebnis | PawaPay-Deposit-ID, bereits bezahlt (`type: "mobile"`) |

Stripes `finalizeResult` führt die 3-D-Secure-/SCA-Prüfung im Browser aus (`providers/stripe/stripe3DS.ts` → `stripe.confirmCardPayment`), bevor die Spende als abgeschlossen gilt. Das gemeinsame Formular ruft lediglich `provider.finalizeResult(result)` auf und kennt die Details nicht.

## Serverseitig: die Gateway-Abstraktion (GivingApi)

Das Modul `/giving` (`Api/src/modules/giving`) stellt die REST-Schnittstelle bereit; die Gateway-Infrastruktur liegt in `Api/src/shared/helpers`. `DonateController` spricht nie direkt mit einem Gateway-SDK. Er geht über `GatewayService`, der den passenden `IGatewayProvider` aus `GatewayFactory` auflöst und ihm eine entschlüsselte `GatewayConfig` übergibt.

```
DonateController ─▶ GatewayService ─▶ GatewayFactory.getProvider(name) ─▶ IGatewayProvider
                        │ getGatewayConfig() decrypts privateKey / webhookKey
                        ▼
             StripeGatewayProvider · PayPalGatewayProvider · KingdomFundingGatewayProvider · PaystackGatewayProvider · …
```

`IGatewayProvider` (`shared/helpers/gateways/IGatewayProvider.ts`) ist der Vertrag, den jedes Gateway erfüllt — Lebenszyklus der Webhooks (`createWebhookEndpoint`, `verifyWebhookSignature`, `classifyWebhookEvent`), Zahlungen (`prepareCharge`, `processCharge`, `prepareSubscription`, `createSubscription`, `finalizeSubscription`, `cancelSubscription`), Gebühren (`calculateFees`), Verarbeitung gespeicherter Zahlungsmethoden (`listNormalizedPaymentMethods`, `buildAttachOptions`, `buildLocalMethodRecord`, `deletePaymentMethod`, `verifyMethodOwnership`, `ownsPaymentMethodId`) sowie optionale Erweiterungen (Kunden, Bestellungen, SetupIntents, Wiederholung von Ereignissen, `retryFailedPayment` für eine fehlgeschlagene Abonnementrechnung, `registerPaymentMethodDomain` für die Domänenprüfung bei Apple Pay). Ein Anbieter, der einen optionalen Hook nicht implementiert, wird für diese Aktion als nicht unterstützt gemeldet, und die Oberfläche blendet das zugehörige Steuerelement aus. Jede Anbieterklasse deklariert ihre eigene Matrix `capabilities` (unterstützte Währungen, ACH, Rückerstattungen, Anforderungen an Abonnements, Transaktionslimits) — `GatewayService.getProviderCapabilities(provider)` liest sie lediglich aus. Flags wie `logsDonationsImmediately` steuern das Verhalten der Controller, ohne dass die Controller Bedingungen anhand von Anbieternamen enthalten.

**Serverseitige Anbieter in `GatewayFactory`:**

| Anbieter | Verfügbarkeit |
|----------|-------------|
| Stripe | Immer aktiv |
| PayPal | Immer aktiv |
| Kingdom Funding | Immer aktiv |
| Paystack | Immer aktiv (Händler in Nigeria, Ghana, Südafrika, Kenia, Côte d'Ivoire; Währungen NGN/GHS/ZAR/KES/XOF/USD) |
| PawaPay | Immer aktiv (Mobile Money; Währungen ZMW/UGX/TZS/RWF/KES/GHS/NGN/MWK/MZN/XOF/XAF/CDF/ETB/LSL/SLE/USD, beschränkt auf das, was das PawaPay-Konto der Gemeinde freigeschaltet hat) |
| Square | Optional über die Umgebungsvariable `ENABLE_SQUARE` |
| ePayMints | Optional über die Umgebungsvariable `ENABLE_EPAYMINTS` |

Paystack unterscheidet sich von den übrigen darin, dass das Geld fließt, bevor GivingApi beteiligt ist: Das Popup belastet den Spender, `processCharge` ist ein `GET /transaction/verify/:reference`, dessen bezahlter Betrag und dessen Währung mit der zu erfassenden Spende übereinstimmen müssen (eine bereits vorhandene Referenz wird nie doppelt erfasst), und die erste Zahlung eines wiederkehrenden Plans wird aus `finalizeSubscription` erfasst (verify → `POST /plan` → `POST /subscription` mit `start_date` um ein Intervall in der Zukunft). Webhooks werden mit dem geheimen Schlüssel selbst signiert (`x-paystack-signature`, HMAC-SHA512 über den Rohtext), und Paystack bietet keine API zur Verwaltung von Webhooks, daher zeigt die Administrationsseite die URL, die die Gemeinde in ihr Dashboard einfügen muss. `charge.success`-Ereignisse bei Verlängerungen enthalten keine Fondsaufteilung; der Anbieter ermittelt sie aus den lokalen Zeilen `subscriptions`/`subscriptionFunds` des Spenders. Nur Kartenautorisierungen sind `reusable` — Mobile-Money-Zahlungen sind nur einmalig, daher lehnt `createSubscription` sie ab. Die Demodaten enthalten eine zweite Gemeinde (Accra Community Church, `CHU00000002`) auf einem Paystack-Testmodus-Gateway in GHS, damit die Paystack-Playwright-Suite neben derjenigen von Stripe läuft.

PawaPay nimmt das Geld ebenfalls vor der Belastung entgegen, aber ohne Popup:

1. `GET /giving/donate/mobile-money/networks/:churchId` listet die für die Währung der Gemeinde auf dem Konto aktiven Netzwerke mit Limits, Dezimalstellen und Genehmigungsart (PIN-Abfrage, Einmalcode oder Weiterleitung).
2. `POST /giving/donate/mobile-money/start` speichert die Gabe (Fonds, Person, Notizen, Zweck) in `eventLogs` als `mobile:<depositId>`, **bevor** PawaPay um das Geld gebeten wird, damit der Callback die Gabe mit ihrer Fondsaufteilung erfassen kann, selbst wenn der Spender die Seite geschlossen hat. Der Browser wählt die Deposit-ID, sodass ein erneuter Versuch nie eine zweite Zahlung starten kann.
3. `GET /giving/donate/mobile-money/status/:churchId/:id` meldet `pending`, `complete` oder `failed`. Bei Abschluss liefert er einen neuen Captcha-Pass zurück, da eine Genehmigung länger dauern kann als der erste.
4. `POST /giving/donate/charge` mit der Deposit-ID sucht die Zahlung bei PawaPay nach, prüft Betrag, Währung und Zweck und erfasst die Gabe, sofern der Callback sie nicht bereits erfasst hat.

Der Body eines PawaPay-Callbacks ist nur ein Hinweis: `verifyWebhookSignature` sucht die Zahlung mit dem eigenen Token der Gemeinde nach und ignoriert sie, sofern ihre Metadaten nicht diese Gemeinde nennen. Das Token wird beim Speichern eines Gateways geprüft (`validateCredentials`), und `gateways.environment` (`sandbox` oder alles andere für Live) wählt den PawaPay-Host. Für lokale Tests verweist `PAWAPAY_API_URL` die API auf einen Ersatzserver. Wiederkehrende Zahlungen werden nicht unterstützt.

Eigene Anbieter können zur Laufzeit registriert werden, wenn `ENABLE_CUSTOM_GATEWAY_PROVIDERS` gesetzt ist; `AbstractExperimentalGatewayProvider` ist die Basisklasse dafür. Anbieternamen werden ohne Berücksichtigung der Groß-/Kleinschreibung abgeglichen.

### Gateway-Konfiguration und Geheimnisse

Ein Administrator speichert die Zugangsdaten eines Gateways über `POST /giving/gateways` (`GatewayController`). Beim Speichern verschlüsselt der Controller den privaten und den Webhook-Schlüssel mit `EncryptionHelper`, bevor er sie speichert. Danach — auf jedem Host, der nicht localhost ist — löscht er den bestehenden Webhook der Gemeinde und richtet einen neuen ein, der auf `/giving/donate/webhook/{provider}?churchId=…` zeigt. Eine Gemeinde hat pro Anbieter genau eine Zeile; das Speichern eines Gateways ersetzt nur die bestehende Zeile desselben Anbieters. Öffentliche Lesezugriffe (`GET /giving/gateways/churchId/:churchId`, `/configured/:churchId`) liefern nur öffentliche Schlüssel.

## Datenmodell

Das Giving-Schema (`Api/src/modules/giving/db/DatabaseTypes.ts`, Modelle in `models/`) wird in der SQLite-Datei jeder Gemeinde gespeichert und über Kysely angesprochen (siehe [Datenbank](../api/database.md)):

| Tabelle | Funktion |
|-------|------|
| `gateways` | Konfiguration des Anbieters je Gemeinde: `provider`, `publicKey`, verschlüsselter `privateKey`/`webhookKey`, `productId`, `payFees`, `currency`, `settings`, `environment` |
| `funds` | Spendenzweckbestimmungen (`name`, `description`, `taxDeductible`, `productId`). `description` ist optionaler Klartext (nullable `VARCHAR(500)`, getrimmt gespeichert, leer wird als NULL gespeichert). Er wird von jedem Fonds-Endpunkt zurückgegeben, auch von der anonymen Liste `/giving/funds/churchId/:churchId`, und von `FundDonation` aus apphelper unter dem gewählten Fonds auf Gast- und Mitgliederformularen angezeigt |
| `donationBatches` | Gruppierung für Erfassung und Berichte (`name`, `batchDate`, `status` `open`/`closed`, `closedDate`, `closedBy`) |
| `donations` | Eine Gabe: `batchId`, `personId`, `donationDate`, `amount`, `currency`, `method`, `status` (`pending`/`complete`/`failed`/`refunded`; Bescheinigungen, Summen, Dashboards und Spendenberichte zählen nur `complete` oder null), `transactionId` |
| `fundDonations` | Aufteilung einer Spende auf einen oder mehrere Fonds (`donationId`, `fundId`, `amount`) |
| `subscriptions` | Wiederkehrende Gabe; `id` ist die Abonnement-ID des Gateways, verknüpft mit `personId`, `customerId`, `gatewayId` |
| `subscriptionFunds` | Fondsaufteilung für eine wiederkehrende Gabe |
| `customers` | Verknüpft eine `personId` mit ihrer Kunden-ID beim Gateway, je `provider` |
| `gatewayPaymentMethods` | Gespeicherte Karten/Bankkonten: `customerId`, `externalId`, `methodType`, `displayName`, `metadata` |
| `eventLogs` | Prüfpfad der Webhook-Ereignisse und Schlüssel zur Duplikatserkennung (`provider`, `providerId`, `eventType`, `status`, `resolved`) |
| `campaigns` / `pledges` | Zusagenkampagnen, die an einen Fonds gebunden sind, sowie der zugesagte Betrag jeder Person |

Eine Spende wird über `fundDonations` auf Fonds verteilt — die Spende trägt die Gesamtsumme, jede `fundDonation` trägt einen Anteil. `donations.currency` und `gateways.currency` tragen die ISO-Währung; jeder Anbieter gibt seine `supportedCurrencies` an, und Beträge werden mit `CurrencyHelper.formatCurrencyWithLocale` formatiert.

## Vollständige Abläufe

### Mitglied: einmalige und wiederkehrende Spende (B1App)

Die Spendenseite für angemeldete Benutzer (`B1App/src/app/[sdSlug]/mobile/components/screens/DonatePage.tsx`) setzt drei Komponenten von apphelper zusammen: `MultiGatewayDonationForm`, `PaymentMethods` und `RecurringDonations`. B1App übernimmt das umgebende Laden der Daten — `GET /donations/my`, `/gateways`, `/paymentmethods/personid/:id`, `/customers/:id/subscriptions` — und reicht die Liste der Gateways durch; der aufgelöste Anbieter lädt sein eigenes SDK anhand des öffentlichen Schlüssels des Gateways. Die eigentliche Belastung erfolgt innerhalb von apphelper: Der aufgelöste Anbieter tokenisiert die (neue oder gespeicherte) Methode und sendet dann an `/giving/donate/charge` für eine einmalige Gabe bzw. an `/giving/donate/subscribe` für eine wiederkehrende. Beide Endpunkte ordnen eine angemeldete spendende Person ihrer eigenen `personId` zu (nur Inhaber von `donations.edit` dürfen einer anderen Person zuordnen) und lehnen Fondsaufteilungen ab, deren Summe den belasteten Betrag übersteigt. Wiederkehrende Gaben legen eine Zeile `subscriptions` samt `subscriptionFunds` an und übergeben den Zeitplan an das Gateway (Stripe Subscriptions, PayPal Billing Plans oder ein wiederkehrender Zeitplan bei KF).

Ein angemeldetes Mitglied, das einen öffentlichen Spendenlink öffnet, wird von `/donate` nach `/mobile/donate` weitergeleitet. `B1App/src/app/[sdSlug]/mobile/helpers/memberDonateUrl.ts` behält die Parameter `fundId`, `amount` und `recurring` des Links bei dieser Weiterleitung bei und fügt `view=give` hinzu, sodass `MultiGatewayDonationForm` mit den Auswahlen des Links geöffnet wird.

Das Löschen einer gespeicherten Zahlungsmethode (`DELETE /giving/paymentmethods/:id/:customerid`) wird mit **409** `{ error, code: "payment_method_in_use" }` abgelehnt, wenn eine der aktiven wiederkehrenden Gaben dieses Kunden darüber belastet wird; die Regel gilt auch für Administratoren. `GatewayService.activeSubscriptionIdsUsingMethod` verwendet den eigenen Hook `activeSubscriptionIdsUsingMethod` des Anbieters, sofern vorhanden (Stripe prüft `default_payment_method` / `default_source` des Abonnements und greift auf den Standardbeleg des Kunden zurück, über aktive, testende, überfällige, unbezahlte und pausierte Abonnements hinweg), andernfalls filtert er `listNormalizedSubscriptions` (Kingdom Funding, Paystack). Anbieter, die Gaben nicht nach Kunde auflisten können (PayPal, Square), oder eine Abfrage, die einen Fehler wirft, liefern `null`, und das Löschen wird wie bisher ausgeführt. Auf dem Client liest `PaymentMethods` aus apphelper den Fehler mit `DonationHelper.parseApiError` und zeigt die Bezeichnung `donation.paymentMethods.inUse`.


### Gastspenden und anonyme Spenden

Die öffentliche Spendenseite (`B1App/src/app/[sdSlug]/(public)/[pageSlug]/components/DonatePage.tsx`) und das Panel „Jetzt geben“ rendern `NonAuthDonationWrapper` aus `@churchapps/apphelper/website`. Dieser bindet reCAPTCHA und den Elements-Kontext des Gateways um das `GuestForm` des Anbieters. Gäste erhalten keine Anmeldung, keine gespeicherten Methoden und keinen Verlauf. Auf dem Server erkennt `DonationRequestGuard.isGuest` außerdem eine Anmeldung, die zu keiner Gemeinde gehört, als Gast. Der Ablauf lädt `GET /giving/funds/churchId/:id` und `GET /giving/donate/gateways/:churchId` (nur öffentliche Schlüssel), prüft den Besucher mit `POST /giving/donate/captcha-verify`, tokenisiert im Browser und sendet an `/giving/donate/charge` (oder `/subscribe`). Der Prüfaufruf liefert ein 10 Minuten gültiges, mit HMAC signiertes `captchaPass` (`Api/src/modules/giving/helpers/CaptchaPass.ts`), das das Formular bei jedem Geldvorgang eines Gastes mitsendet. Gast-Zahlungen für Veranstaltungsanmeldungen (`POST /content/registrations/register`) prüfen denselben Nachweis unmittelbar vor ihrer Belastung; siehe [Veranstaltungsanmeldungen](./registrations.md#payment-flow). Ist `CAPTCHA_ENFORCE=true` gesetzt, lehnt die API Gastaufrufe von `create-order`, `charge`, `subscribe`, `addcard` und `ach-setup-intent-anon` ohne gültigen Pass für diese Gemeinde ab. Gast-ACH nutzt den anonymen Endpunkt `POST /giving/paymentmethods/ach-setup-intent-anon`, der nur die sofortige Verifizierung (Financial Connections) erlaubt: Eine Prüfung über Kleinstbeträge dauert Tage und läuft erst, nachdem die Gastseite nicht mehr besteht, sodass die Spende nie abgeschlossen werden könnte. Das Formular belastet kein unverifiziertes SetupIntent und verweist den Spender auf Karte oder die Einrichtung eines Bankkontos nach Anmeldung.

Mehrere Optionen des Gastformulars nutzen denselben Belastungsaufruf. `?fundId=` und `?amount=` in der Spenden-URL wählen die Fondsaufteilung vor (von jedem Gastformular des Anbieters beim Laden gelesen und über den üblichen Handler für Fondsänderungen geleitet, damit Summen und Gebühren aktualisiert werden). `?recurring=1` (ausgewertet von `DonationHelper.isRecurringLink` / `isRecurringLinkValue`) startet die Gastformulare für Stripe, PayPal, Paystack und Kingdom Funding sowie das Mitglieds-Formular `MultiGatewayDonationForm` auf „Wiederkehrend“; dies gilt nur dort, wo die Wahl zwischen einmalig und wiederkehrend angeboten wird, und der Spendende kann weiterhin wechseln. Die Funktion `buildGivingLink` des `GivingLinkDialog` in B1Admin erstellt diese URLs für einen Fonds (**Gebe-Link**) oder die reine Seite (**Link zur Gebeseite**). `anonymous: true` bewirkt, dass `DonateController.charge` jede vom Client gesendete Person verwirft und die Gabe mit `personId = null` erfasst; das Gastformular überspringt `/people/loadOrCreate` und den Schritt Kunde/Tresor, und die drei Anbieter mit sofortiger Erfassung lösen keine Person mehr aus dem Gateway-Kunden auf. Apple Pay benötigt, dass die Domain der Seite bei Stripe registriert ist; daher sendet ein Stripe-Gastformular einmal pro Sitzung an den öffentlichen, ratenbegrenzten Endpunkt `POST /giving/donate/register-domain`, der nur eine Domain akzeptiert, die zur Gemeinde gehört (`<subDomain>.b1.church`, eine Zeile in der Domain-Tabelle des Content-Moduls oder ein lokaler Host), bevor die Payment-Method-Domains-API von Stripe aufgerufen wird.

### Administrative Erfassung und Stripe-Import (B1Admin)

Der Bereich Spenden in B1Admin (`B1Admin/src/donations/`) ist der Arbeitsplatz der Finanzteams. Die Stapelerfassung (`components/BulkDonationEntry.tsx`) erfasst Bar-, Scheck- und Sachspenden, indem sie `/giving/donations` und danach `/giving/funddonations` sendet — ohne Beteiligung eines Gateways. Das Dialogfeld **Log a gift** im Personendatensatz (`components/LogGiftDialog.tsx`) tut dasselbe für eine einzelne Gabe: Es sucht zuerst den Stapel, dessen `batchDate` mit dem Datum der Gabe übereinstimmt, oder legt einen nach diesem Datum benannten an (`POST /giving/donationbatches`), und löscht die Spende bzw. den neuen Stapel wieder, falls ein späterer Schritt fehlschlägt. Fonds, Stapel, Kampagnen und Bescheinigungen sind jeweils ihren CRUD-Routen unter `/giving/*` zugeordnet. Die Seiten für Spendenbescheinigungen (`BatchGivingStatementsPage`, `PrintAllStatementsPage`) fragen mit `GET /donations?startDate=&endDate=` und `GET /fundDonations?startDate=&endDate=` ein Kalenderjahr statt der gesamten Historie der Gemeinde ab, da diese die Antwortgrenze von Lambda überschreiten könnte. Das Spenden-Panel im Stil eines Mitglieds (`B1Admin/src/donationComponents/`) verwendet dieselben apphelper-Komponenten wie B1App.

Berichte und Übergaben an die Buchhaltung sind clientseitige Arbeit oder Arbeit des Berichtsläufers, nicht Arbeit des Gateways: Die Exportfunktion für QuickBooks auf der Stapelseite erstellt aus `donations` + `fundDonations` des Stapels eine CSV-Journalbuchung (Soll Nicht eingezahlte Mittel, eine Haben-Buchung je Fonds), die Ansicht „Lapsed Givers“ auf der Übersichtsseite führt `Api/reports/lapsedGivers.json` über den allgemeinen Berichtsläufer aus, wobei Personennamen von `ReportOutput` aufgelöst werden, und länderspezifische Quittungsformate (Kanada / Australien / Neuseeland) sind Gemeindeeinstellungen im Schlüssel-Wert-Speicher der Mitgliedschaft, die von `GivingStatementDocument` gerendert und auf der Druckseite in B1App (`B1App/src/app/[sdSlug]/mobile/donate/print/page.tsx`) doppelt geführt werden.

Die Bescheinigungseinstellungen, die `StatementFormatSettingsEdit` speichert (Einstellungen > Spenden), sind öffentliche Zeilen, die über `/settings/public/:churchId` gelesen werden; das Gebeschema ist nicht beteiligt:

| Einstellungsschlüssel | Wirkung |
|-------------|--------|
| `statementFormat` | Leer = Standard, oder `canada` / `australia` / `newZealand` für den gesetzlichen Quittungsblock |
| `statementRegistrationNumber`, `statementOrgAddress` | Länderformate drucken sie im gesetzlichen Block. Im Standardformat wird ein nicht leerer Wert im Kasten Organisation gedruckt („Tax ID: …“, und die Organisationsadresse ersetzt die Profiladresse der Gemeinde) |
| `statementDisclaimer` | Ersetzt den Standardsatz „keine Waren oder Dienstleistungen“, wenn er nicht leer ist; `{churchName}` wird ersetzt, und der Text wird als reiner Text dargestellt (`white-space: pre-line`). Quittungen lassen ihn trotzdem weg, wenn `receiptShowsDisclaimer` falsch ist |
| `statementYearStartMonth` | 1–12, leer = Januar. Bescheinigungsjahre werden nach dem Kalenderjahr benannt, in dem sie beginnen |
| `memberGivingYears`, `givingNote` | Sichtbarkeitsgrenze für Mitglieder und der Hinweis, der auf Bescheinigungen gedruckt wird |

Die Berechnung des Bescheinigungsjahrs steht in `B1Admin/src/donations/statementPeriod.ts` und wird in `B1App/src/app/[sdSlug]/mobile/helpers/statementPeriod.ts` gespiegelt (`statementYearOf`, `statementRange`, `statementYearLabel`, `statementPeriodLabel`). Die Bescheinigungsseite der Verwaltung, Alle drucken, die Bescheinigung einer einzelnen spendenden Person, die Jahresschaltflächen der Spendenansicht einer Person sowie der Spendenverlauf und die Druckseite in B1App ordnen Gaben alle über `statementYearOf` ein und fragen `statementRange(year, startMonth)` als Zeitfenster `startDate`/`endDate` ab; die API akzeptiert ohnehin jeden Bereich. Die `person.donorNumber` einer spendenden Person wird, sofern gesetzt, in beiden Apps im Spenderblock auf Bescheinigungen und Quittungen gedruckt. Die Druckseiten für Bescheinigungen in B1Admin (`PrintDonationPage`, `PrintAllStatementsPage`) übergeben die Einstellung `logoLight` der Gemeinde (über `usePrintLogo` in `B1Admin/src/components/PrintChurchHeader.tsx`), damit das Logo oben auf jeder Bescheinigung gedruckt wird, und warten auf das Bild, bevor der automatische Druck startet.

### Stapelstatus und die Berechtigung „Spenden erfassen“

Stapel können geschlossen werden, damit ein gezählter Einzahlungsbetrag unverändert bleibt. `POST /giving/donationbatches/:id/close` und `/:id/reopen` (nur Donations.Edit) sind die einzigen Schreiber von `status`, `closedDate` und `closedBy` (`DonationBatchRepo.setStatus`). Ein normales Speichern eines Stapels fasst sie nie an, sodass das Buchen eines Stapels ihn nicht wieder öffnen kann. Der Schreibzugriff ist zentral in `Api/src/modules/giving/helpers/BatchAccessHelper.ts` geregelt: Donations.Edit darf alles ändern, während die engere Berechtigung Donations.Enter (`GivingApi` / `Donations` / `Enter`, „Enter Donations“ im Rollen-Editor) Stapel anlegen und Spenden sowie Fondsaufteilungen nur speichern oder löschen darf, solange sowohl der aktuelle Stapel der Spende als auch ihr Zielstapel geöffnet sind, und niemals bei einer Gateway-Zahlung (mit `transactionId`). Ein abgelehnter Schreibvorgang liefert `403 { error: "This batch is closed." }`. Das Lesen von Stapeln akzeptiert Donations.ViewSummary oder Donations.Enter, damit eine Zählkraft den Stapel auswählen kann, in den sie erfasst. Donations.Enter kann auch lesen, aber nur, solange ein Stapel geöffnet ist: Ohne Donations.ViewSummary, Donations.View oder Donations.Edit (`BatchAccessHelper.canSeeClosedBatches`) lässt die Stapelliste geschlossene Stapel aus, und `GET /donationbatches/:id` liefert für einen geschlossenen `404`. Ohne Donations.View (`canSeeBatchDonations`, `canSeeDonation`) darf eine Zählkraft `GET /donations?batchId=`, `GET /donations/:id` sowie `GET /funddonations?batchId=` / `?donationId=` nur für geöffnete Stapel laden. Ein Zählteam braucht daher allein Enter Donations. Auf der Clientseite spiegelt `B1Admin/src/donations/batchAccess.ts` diese Regeln (`canSeeBatches`, `canEnterDonations`, `canChangeBatch`, `canSeeClosedBatches`, `canOpenBatch`), und `Header` / `SecondaryMenuHelper` zeigen **Donations > Batches** allen, die Stapel sehen dürfen, auch ohne Berechtigung View Summary.

### Summen mit gemischten Währungen umrechnen

Jeder Endpunkt, der eine einzige kombinierte Summe über möglicherweise verschieden lautende Gaben zurückgibt — die Kennzahlen der Spendenübersicht (`GivingKpiCards`), die Summe eines Spendenstapels, die Summe eines Fonds sowie die Jahres- und Zeitraumsummen der Spendenseite von B1App —, rechnet serverseitig in die Standardwährung der Gemeinde um, statt ungleiche Währungen zu addieren. `Api/src/shared/helpers/ExchangeRateHelper.ts` lädt die Kurse von `api.frankfurter.dev` mit der Gemeindewährung als Schlüssel, speichert sie 12 Stunden lang im Prozessspeicher zwischen und stellt `convertTotals(rows, churchCurrency, rates)` bereit: Die Zeilen werden in SQL bereits nach Währung gruppiert (wenige Gruppen, niemals eine Umrechnung je Gabe), jede Gruppe wird umgerechnet und summiert, und das Ergebnis trägt ein Flag `isConverted`, mit dem der Client den Hinweis „Converted at current exchange rates“ anzeigt. `GET /donations/exchange-rates` stellt die Kurstabelle für Clients bereit, die sie benötigen (die Spendenseite von B1App). Die Kurse werden nie aus einer Anfrage übernommen, sondern ausschließlich serverseitig geladen, sodass ein Client eine gemeldete Summe nicht beeinflussen kann. Einzelne Spendendatensätze sowie historische Berichte in der Originalwährung werden nie umgerechnet — nur kombinierte Summen.

Der Stripe-Import (`B1Admin/src/donations/StripeImportPage.tsx`) übernimmt Gaben, die außerhalb von B1 getätigt wurden: Er ruft `POST /giving/donate/replay-stripe-events` mit `dryRun: true` für eine Vorschau auf und danach mit `dryRun: false` für den Import. Der Server listet die Stripe-Ereignisse für den Zeitraum auf, fügt erfolgreiche Einmal-Abbuchungen von vor dem 30-Tage-Ereignisverlauf von Stripe hinzu (zurück bis zum 1. Februar 2026, da ältere Gaben ohne Transaktions-ID gespeichert wurden) und überspringt alles, was bereits erfasst ist — zuerst über die Provider-ID in `eventLogs`, danach über die Transaktions-ID, dann über `DonationRepo.findMatchingDonation` (Betrag + Datum + Person), sodass ein erneuter Lauf nichts doppelt importiert. Ereignisse `charge.succeeded` / `payment_intent.succeeded` für Abonnements werden übersprungen, weil `invoice.paid` diese Gaben erfasst. Neuere Versionen der Stripe-API entfernen `PaymentIntent.invoice`; daher erkennt die Überspringlogik zusätzlich die Beschreibung „Subscription …“. Erstattete und beanstandete Zahlungen werden ebenfalls übersprungen, da ihr Import den vollen Betrag erfassen würde.

## Webhooks und Abgleich

Abgeschlossene Zahlungen und Änderungen am Status von Abonnements gehen unter `POST /giving/donate/webhook/:provider?churchId=…` ein (`DonateController.webhook`). Die Verarbeitung ist bewusst idempotent:

1. **Prüfen** — `GatewayService.verifyWebhook` delegiert an die Signaturprüfung des Anbieters; eine fehlgeschlagene Signatur liefert 401. Ereignisse, die keine Verarbeitung benötigen, werden mit 200 abgekürzt.
2. **Ereignis auf Duplikate prüfen** — `EventLogRepo.loadByProviderId` überspringt einen Webhook, der bereits in `eventLogs` erfasst ist. Das Ereignis wird zuletzt erfasst, nachdem seine Arbeit erledigt ist, damit eine Zustellung, die auf halbem Weg scheitert, vom Anbieter erneut versucht statt übersprungen wird. Zeilen, die unterwegs geschrieben werden, verwenden deterministische IDs, sodass der erneute Versuch die Gabe nicht zweimal speichern kann.
3. **Spende auf Duplikate prüfen** — bevor etwas angelegt wird, prüft `DonationRepo.loadByTransactionId` jede mögliche ID, die die Nutzlast enthalten könnte. Dies fängt doppelte Zustellungen, mehrstufige ACH-Ereignisse (ausstehend → abgewickelt) sowie den Fall ab, dass `/donate/charge` die Gabe bereits optimistisch erfasst hat.
4. **Anwenden** — `classifyWebhookEvent(eventType)` des Anbieters legt fest, was das Ereignis bedeutet (`donation` ausstehend/abgeschlossen/erstattet, `cancel-subscription` oder `ignore`); abgeschlossene Zahlungen erzeugen eine `complete`-Spende (oder stufen eine vorhandene `pending`- oder `failed`-Spende hoch), ACH-artige Ereignisse landen als `pending`, bis sie verbucht sind, eine fehlgeschlagene Abonnementrechnung (Stripe `invoice.payment_failed`) erzeugt eine `failed`-Spende mit dem Schlüssel der Rechnungs-ID, Kündigungsereignisse löschen die lokale Zeile `subscriptions`, und Erstattungsereignisse aktualisieren die passende Gabe (siehe [Erstattungen](#refunds)). Bei Stripe werden sowohl `charge.refunded` als auch `charge.dispute.closed` als erstattet eingeordnet; `verifyWebhookSignature` verwirft einen geschlossenen Streitfall, außer sein Status ist `lost`, und die Gabe wird über die Zahlungsabsicht oder die `charge`-ID der Streitigkeit innerhalb der Gemeinde des Webhooks zugeordnet (eine unbekannte Belastung bleibt ohne Wirkung und erzeugt nie eine neue Zeile). `charge.dispute.closed` steht in `StripeHelper.webhookEvents`, daher benötigen Endpunkte, die davor angelegt wurden, ein erneutes Speichern des Gateways oder `tools/manual/stripe-webhook-events.ts --apply`. Der Controller prüft nie anbieterspezifische Ereignisnamen.

Eine einmalige Kartengabe bei Stripe wird aus `charge.succeeded` oder `payment_intent.succeeded` erfasst, je nachdem, welches eintrifft, da Webhook-Endpunkte, die vor 2026 angelegt wurden, nur das erste erhalten. Beide speichern sie unter der PaymentIntent-ID, daher behält `DonationRepo.saveOnce` eine Gabe. Nicht eingezogene Abbuchungen und Abonnement-Abbuchungen werden ignoriert.

**Zahlungen ohne Gabe.** `MissingGiftHelper` überwacht Zahlungen, die erfolgreich waren, aber nie erfasst wurden. `/donate/charge` fügt eine Zeile zum gemeinsamen Verzeichnis hinzu, wenn die Gabe einer Einmalzahlung noch kommt, und das Speichern der Gabe entfernt sie. Der nächtliche Timer sendet dem Support eine E-Mail mit einer Liste der Zeilen, die nach 2 Stunden (8 Tage bei Banküberweisungen) noch offen sind, mit Gemeindenamen und Summen, aber ohne Namen der Spender. Wiederkehrende Gaben und Zahlungen, die einen weiteren Schritt bei der Bank des Spenders erfordern, sind nicht abgedeckt. Ein selbst gehosteter Server tut dies nur, wenn `SUPPORT_EMAIL` gesetzt ist.

**Einstellungswarnungen.** `GatewayAlertHelper` sendet eine E-Mail an alle, die die Einstellungen der Gemeinde bearbeiten dürfen, wenn ihr Gateway hinzugefügt oder entfernt wird oder sich dessen Anbieter, Schlüssel, Modus oder Einstellungen ändern. Änderungen an Gebühren und Währung zählen nicht, und die Schlüssel stehen nie in der E-Mail.

### Erstattungen {#refunds}

Erstattungen können in B1 Admin oder im eigenen Dashboard des Anbieters gestartet werden. In beiden Fällen bringt `DonationRepo.applyRefund` die Gabe in Einklang mit dem, was der Anbieter meldet: Eine vollständige Erstattung setzt `status` auf `refunded`; eine Teilerstattung senkt `amount` auf den verbleibenden Betrag und fügt negative `fundDonations`-Zeilen hinzu, sodass jeder Fonds seinen Anteil trägt.

| Anbieter | Ereignis |
|----------|-------|
| Stripe | `charge.refunded`, und `charge.dispute.closed`, wenn der Streitfall verloren ist |
| PayPal | `PAYMENT.CAPTURE.REFUNDED`, `PAYMENT.CAPTURE.REVERSED` (Gateways, die vor deren Hinzufügung gespeichert wurden, müssen erneut gespeichert werden, um sie zu abonnieren) |
| Paystack | `refund.processed` |
| PawaPay | Der Erstattungs-Callback (`refund.completed`). `refundCharge` wartet etwa 12 Sekunden; danach antwortet `/donate/refund/:id` mit `{ success: true, pending: true, refundId }`, und die Gabe bleibt `complete`, bis der Callback eingeht |
| Kingdom Funding | Nur eine Stornierung vor der Verbuchung (`transaction.void.success`, im Händlerportal aktiviert). Erstattungen nach der Verbuchung kommen nicht an und werden von Hand eingetragen |

Registrierungsgebühren sind als solche gekennzeichnet und der Registrierung gutgeschrieben (siehe [Registrierungen](./registrations.md)); der Webhook verbucht sie nie als Spenden.

### Datum der Gabe {#gift-dates}

`donationDate` für eine Online-Gabe ist der Kalendertag bei der Gemeinde, ermittelt über `ChurchDateHelper.toChurchDate`: zuerst die eigene Zeitzone der Gemeinde, dann die ihres ersten Campus, dann New York. Eine Gemeinde außerhalb Amerikas ohne gesetzte Zeitzone (oder nur mit dem Standard New York) wird in UTC datiert, da New York eine Gabe vom Morgen auf den Vortag legen würde.

### Fehlgeschlagene wiederkehrende Gaben und Mahnwesen

Eine Spende mit dem Status `failed` ist die Arbeitseinheit für die Wiederherstellung. `GET /giving/donations/failed` listet sie mit der neuesten Fehlermeldung des Gateways aus `eventLogs` und einem Flag `canRetry` aus den Fähigkeiten des Gateways auf; `POST /giving/donate/retry/:donationId` ruft `retryFailedPayment` des Anbieters auf (Stripe begleicht die offene Rechnung), und der daraus entstehende Webhook hebt die Zeile über den normalen Duplikatpfad auf `complete`. Mahn-E-Mails gehen am Tag 0 aus dem Webhook-Handler an den Spender, danach am 3. und 7. Tag aus `DunningHelper.run` im Mitternachts-Timer (verdrahtet in `lambda/timer-handler.ts` und `RailwayCron.ts`). Jeder Versand wird in `eventLogs` als `provider: "dunning"`, `providerId: "<donationId>:<day>"` protokolliert, damit ein erneuter Lauf nie doppelt mailt. Gibt Stripe auf und kündigt das Abonnement (`customer.subscription.deleted` mit `cancellation_details.reason: "payment_failed"`), schickt `DunningHelper.notifyCanceled` dem Spender genau eine E-Mail (`providerId: "<subscriptionId>:canceled"`); Kündigungen durch Spender oder Administration bleiben still. Stripe fügt einem bestehenden Endpunkt nie neue Ereignisse hinzu: Nach einer Änderung an `StripeHelper.webhookEvents` muss man das Gateway erneut speichern oder `tools/manual/stripe-webhook-events.ts` ausführen (standardmäßig Probelauf, mit `--apply` schreibend) gegen die Produktionsumgebung.

Anbieter mit `logsDonationsImmediately` (PayPal, Kingdom Funding, Paystack, PawaPay) werden über die Antwort auf `/charge` erfasst (kein Webhook-Umweg für den Normalfall nötig), während Stripe auf `payment_intent.succeeded` oder `charge.succeeded` / `invoice.paid` und ACH-`payment_intent.processing` setzt. Die Gebührenbehandlung (`POST /giving/donate/fee`, das Gateway-Flag `payFees` und `calculateFees` jedes Anbieters) berechnet die Aufrechnung „Gebühren übernehmen“ auf Seiten des Spenders — B1 erhebt keinen eigenen Anteil, daher wird nie eine Anwendungsgebühr hinzugefügt. Der `type` der Gebührenanfrage bestimmt den Satz: `type: "ach"` bewirkt, dass `DonateController.calculateFee` `paymentType: "bank"` an `GatewayService.calculateFees` übergibt, jeder andere Wert übergibt `"card"`. Stripes Bankpfad verwendet `flatRateACH` (ein Prozentsatz), begrenzt durch `hardLimitACH`; Kingdom Fundings Pfad verwendet `flatRateKFACH` / `transFeeKFACH`, wobei jeweils auf `flatRateKF` / `transFeeKF` zurückgegriffen wird, wenn der Wert nicht gesetzt oder leer ist (`0` ist ein gültiger Wert). Die Formulare von Stripe, Kingdom Funding und Mitgliedern (`MultiGatewayDonationForm`) senden `type: "ach"` bei Banküberweisungen, und das Gastformular von Kingdom Funding fordert die Gebühr erneut an, wenn der Spender zwischen Karte und Bank umschaltet.

:::info
Der Belastungs- und der Webhook-Pfad schreiben dieselben Zeilen `donations` / `fundDonations`. Die `transactionId` ist der Verbindungsschlüssel, der verhindert, dass eine optimistische Erfassung der Belastung und der spätere Webhook zwei Spenden für eine einzige Gabe erzeugen.
:::

## Verwandte Seiten

- [Giving-Endpunkte](../api/endpoints/giving.md) — vollständige REST-Schnittstelle für Spenden, Fonds, Stapel, Gateways, Abonnements, Zahlungsmethoden und Webhooks
- [AppHelper](../shared-libraries/app-helper.md) — das npm-Paket, das die Registry der Zahlungsanbieter und die Spendenkomponenten enthält
- [Modulstruktur](../api/module-structure.md) — wie das GivingApi-Modul serverseitig organisiert ist
