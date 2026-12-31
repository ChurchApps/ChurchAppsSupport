---
title: "Giving-endepunkter"
description: "Referanse for Giving-API-endepunktene i ChurchApps: gaver, batcher, fond, kampanjer og løfter, gatewayer, abonnementer og betalingsmetoder, med autentisering og tillatelsesregler."
---

# Giving-endepunkter

<div class="article-intro">

Giving-modulen administrerer gaver, fond, løftekampanjer, betalingsbehandling, abonnementer og relaterte økonomiske operasjoner. Den støtter flere betalingsløsninger (Stripe, PayPal), håndterer engangs- og gjentakende gaver, følger gavebunter, registrerer løfter mot kampanjer, og tilbyr webhook-behandling for asynkrone betalingshendelser.

</div>

**Basisti:** `/giving`

## Gaver

Basisti: `/giving/donations`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.View or own personId | List alle gaver. Filtrer med `?batchId=` eller `?personId=`. Donations.Enter uten Donations.View kan bruke `?batchId=` for en åpen bunt bare (`401` for en lukket eller et annet filter). Med `?personId=` utelates gaver til ikke-fradragsberettigede fond (som på giveroppgaver) med mindre en innringer med Donations.View legger til `&includeNonDeductible=1`, som B1Admins personpost gjør. Med `?startDate=&endDate=` i stedet (bare Donations.View) returneres gaver datert innenfor intervallet (inkludert); begge datoene kreves som `YYYY-MM-DD`, ellers `400`. B1Admins giveroppgavesider ber om ett kalenderår på denne måten i stedet for kirkens fulle historikk |
| GET | `/:id` | JWT | Donations.View or Donations.Enter | Hent en gave etter ID. Donations.Enter uten Donations.View får `401` med mindre gavens bunt er åpen |
| GET | `/my` | JWT | — | Hent gjeldende brukers gaver |
| GET | `/my/summary?year=` | JWT | — | Gjeldende brukers givertotal for et år (standard er inneværende år): `{ year, total, count, currency, isConverted }`, med totaler konvertert til kirkens valuta. Brukes av giveforhåndsvisningen på hjemmesiden for medlemmer |
| GET | `/summary` | JWT | Donations.ViewSummary | Hent gaveoppsummering. Filtrer med `?startDate=&endDate=&type=`. Bruk `type=person` for oppdeling per person |
| GET | `/kpis?startDate=&endDate=&fundId=` | JWT | Donations.ViewSummary | Dashbordtotaler for datointervallet (alt siden 2000 og frem til nå når det utelates), eventuelt for ett fond: `{ totalGiving, avgGift, donorCount, donationCount, currency, isConverted, amountsByCurrency }`. Teller bare gaver med status `complete` eller uten status. Beløp konverteres til kirkens valuta med serverens valutakurser |
| GET | `/exchange-rates` | JWT | — | Kirkens valuta og serverens valutakurstabell for den: `{ base, rates, asOf }`. `base` er første gateways valuta, ellers kirkens `currency`-innstilling, ellers `usd`; `rates` er tom når ingen kurser er tilgjengelige. Kurser aksepteres aldri fra en klient |
| GET | `/failed` | JWT | Donations.View | List gaver med status `failed`, nyeste først. Hver rad har i tillegg `gatewayMessage` (den siste feilmeldingen som er logget for giverens kunde hos gatewayen) og `canRetry` (sann når en av kirkens gatewayer støtter nye forsøk). Prøv en av dem på nytt med `POST /giving/donate/retry/:donationId` |
| POST | `/` | JWT | Donations.Edit or Donations.Enter | Opprett eller oppdater gaver (bunt). Med bare Donations.Enter må både målbunten og (ved oppdatering) gavens nåværende bunt være åpne, og gatewaygaver (de med en `transactionId`) kan ikke endres; ellers `403 { "error": "This batch is closed." }` |
| DELETE | `/:id` | JWT | Donations.Edit or Donations.Enter | Slett en gave. Bare Donations.Enter: gaven må ligge i en åpen bunt og ikke være en gatewaygave, ellers `403` |

### Eksempel: List gaver etter bunt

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

### Eksempel: Hent gaveoppsummering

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

## Gavebunter {#donation-batches}

Basisti: `/giving/donationbatches`

Å slette en bunt sletter også alle gavene i bunten.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/?startDate=` | JWT | Donations.ViewSummary eller Donations.Enter | List alle gavebunter, eller med `startDate` (`YYYY-MM-DD`, ellers `400`) bare de datert på eller etter den. Donations.Enter uten Donations.ViewSummary, Donations.View eller Donations.Edit får bare åpne bunter |
| GET | `/:id` | JWT | Donations.ViewSummary or Donations.Enter | Hent en gavebunt etter ID. Samme regel: en lukket bunt gir `404` for Donations.Enter alene |
| POST | `/` | JWT | Donations.Edit or Donations.Enter | Opprett eller oppdater gavebunter. Bare Donations.Enter: å oppdatere en eksisterende bunt krever at den er åpen, ellers `403 { "error": "This batch is closed." }`. `status` ignoreres her, så lagring av en bunt kan ikke gjenåpne den |
| POST | `/:id/close` | JWT | Donations.Edit | Lukk en bunt: setter `status` til `closed`, `closedDate` til nå, og `closedBy` til den innringendes bruker-ID. Returnerer bunten |
| POST | `/:id/reopen` | JWT | Donations.Edit | Gjenåpne en bunt: setter `status` til `open` og fjerner `closedDate` og `closedBy`. Returnerer bunten |
| DELETE | `/:id` | JWT | Donations.Edit | Slett en bunt og alle dens gaver |

Hver bunt inkluderer `status` (`open` eller `closed`; nye og eksisterende bunter er `open`), `closedDate` og `closedBy`. Donations.Edit kan endre gaver i alle bunter; Donations.Enter (vist som **Registrer gaver** i rolleredigeringsprogrammet) kan bare lese, legge til, endre eller slette gaver og fondsfordelinger mens bunten er åpen, og alene ser den ikke lukkede bunter.

## Donasjon

Basisti: `/giving/donate`

Håndterer den offentlige giveflyten, inkludert belastninger, abonnementer, webhooks og gebyrberegninger, samt etterfølgende handlinger på en gave for ansatte: å prøve en mislykket betaling på nytt og å refundere en fullført betaling. [Giving-arkitekturen](../../architecture/giving.md) beskriver flyten fra start til slutt.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/gateways/:churchId` | Public | — | Hent tilgjengelige betalingsløsninger for en kirke (kun offentlige nøkler) |
| POST | `/client-token` | JWT | — | Generer et klienttoken for initialisering av betalingsløsningen |
| POST | `/create-order` | JWT | — | Opprett en betalingsordre (PayPal-stil kassen) |
| POST | `/charge` | JWT | — | Behandle en engangs gavebelastning |
| POST | `/subscribe` | JWT | — | Opprett et gjentakende gaveabonnement |
| POST | `/log` | Public | — | Logg en gave. Body: `{ donation, fundData }` |
| POST | `/webhook/:provider` | Public | — | Motta webhook-hendelser for betaling (Stripe, PayPal). Krever `?churchId=` |
| POST | `/retry/:donationId` | JWT | Donations.Edit | Prøv en mislykket gatewaybetaling på nytt. Gaven må ha status `failed` og en `transactionId`, og kirken trenger en gateway som støtter nye forsøk (Stripe, og bare for mislykkede abonnementsfakturaer, hvis transaksjons-ID-er starter med `in_`). Ber gatewayen betale fakturaen på nytt, noe som belaster giveren; når den er betalt settes gavens status til `complete`, og svaret er `{ success: true }`. `404` når gaven ikke finnes; `400` med `{ error }` for enhver annen avvisning eller et forsøk som ikke lykkes |
| POST | `/refund/:donationId` | JWT | Donations.Edit | Refunder det som er igjen av en gateway-gave. En delvis refusjon gjøres i selve gatewayen og når gaven via webhooken (se [Refusjoner](../../architecture/giving.md#refunds)). Gaven må ha status `complete` (eller ingen) og en `transactionId`, og kirken trenger en gateway som støtter refusjoner (Stripe, for transaksjons-ID-er som starter med `ch_` eller `pi_`). Oppretter refusjonen hos gatewayen, som returnerer pengene til giveren, og setter deretter gavens status til `refunded` og returnerer `{ success: true, refundId }`. `404` når gaven ikke finnes; `400` med `{ error }` for enhver annen avvisning eller en refusjon som mislykkes |
| POST | `/replay-stripe-events` | JWT | Donations.Edit | Spill av Stripe-hendelser for et datointervall. Body: `{ startDate, endDate, dryRun }`. Datoer som er eldre enn Stripes 30-dagers hendelseshistorikk, fylles inn fra dens belastninger, tilbake til 1. februar 2026; refunderte og omstridte betalinger kommer tilbake som `skipped` |
| POST | `/fee` | Public | — | Beregn transaksjonsgebyrer. Body: `{ type, provider, gatewayId, amount, currency }`. Krever `?churchId=`. Med `provider` eller `gatewayId` returnerer `type: "ach"` gebyret for bankkonto (ACH), og enhver annen eller manglende `type` kortgebyret; uten noen av dem må `type` være `creditCard` eller `ach` |
| POST | `/captcha-verify` | Public | — | Verifiser reCAPTCHA-token. Body: `{ token, churchId? }`. Et menneskelig svar returnerer `{ response: "human", pass }`, der `pass` er et signert gjestegivepass som gjelder i 10 minutter (og bare for `churchId` når en sendes) |
| POST | `/register-domain` | Public | — | Registrer et nettstedsdomene hos kirkens Stripe-gateway som betalingsmetodedomene, noe betalinger med lommebok, som Apple Pay, krever på den vertsmaskinen. Body: `{ churchId, domain }`. Domenet må være kirkens eget `b1.church`-underdomene eller et egendefinert domene som tilhører kirken, ellers `400`. Returnerer `{ registered: true, created }`, eller `{ registered: false, reason }` med `reason` `local` (localhost) eller `unsupported`. Et nytt kall for samme kirke og domene innen en time returnerer `{ registered: true, created: false }` uten å kontakte gatewayen. `404` når kirken ikke har en Stripe-gateway; `502` når gateway-kallet mislykkes |

En innringer som ikke er logget inn, eller hvis innlogging ennå ikke hører til en menighet, er en **gjest** på pengeruter.

Når API-et kjøres med `CAPTCHA_ENFORCE=true`, må kall fra gjester til `/giving/donate/create-order`, `/charge`, `/subscribe`, `/giving/paymentmethods/addcard` og `/giving/paymentmethods/ach-setup-intent-anon` (og gjester med priset `POST /content/registrations/register`-kall) inkludere `captchaPass` i body, ellers returneres 403 `Captcha verification required`. Passet kan gjenbrukes til det utløper, fordi gjestflyten for Stripe gjør to kall (legg til kort, deretter belastning). Kall fra innloggede menighetsmedlemmer påvirkes ikke. `CAPTCHA_ENFORCE` er som standard `false`; skjemaene for gjestegivning i `@churchapps/apphelper` sender passet automatisk.

Disse `/giving`-rutene returnerer også `429` etter for mange forsøk i løpet av en time. Innringere med Donations.Edit er unntatt, unntatt på `create-order`. `ach-setup-intent-anon` teller alltid som et gjesteforsøk.

| Innringer | Forsøk per time | Avviste betalinger per time |
|---|---|---|
| Gjest | 60 per IP-adresse, og 600 gjesteforsøk for hele menigheten | 15 per IP-adresse |
| Innlogget medlem | 200 per innlogging | 15 per innlogging |

### Eksempel: Behandle en gavebelastning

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

### Eksempel: Opprett et gjentakende abonnement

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

## Fond

Basisti: `/giving/funds`

Å se fond krever ingen tillatelse, men `GET /` inkluderer skjulte fond (med `visible` satt til `false`) bare for innringere med Donations.View eller Donations.Edit.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | List alle fond |
| GET | `/:id` | JWT | — | Hent et fond etter ID |
| GET | `/churchId/:churchId` | Public | — | Hent alle fond for en bestemt kirke (offentlig) |
| GET | `/public/:churchId/:fundId/total?startDate=&endDate=` | Public | — | Hent et fonds gavetotal: `{ fundId, totalAmount, donationCount }`. Driver elementet `campaignProgress` i nettstedsbyggeren |
| POST | `/` | JWT | Donations.Edit | Opprett eller oppdater fond |
| DELETE | `/:id` | JWT | Donations.Edit | Slett et fond |

## Fondgaver

Basisti: `/giving/funddonations`

Sporer hvordan enkeltgaver fordeles på fond.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.View | List fondgaver. Filtrer med `?batchId=`, `?donationId=`, `?personId=`, `?fundId=` eller `?fundName=`. Du kan valgfritt legge til `?startDate=&endDate=` for datofiltrering. Donations.Enter uten Donations.View kan bruke `?batchId=` eller `?donationId=` for en gave i en åpen bunt bare |
| GET | `/:id` | JWT | Donations.View | Hent en fondgave etter ID |
| GET | `/my` | JWT | — | Hent gjeldende brukers fondgaver |
| GET | `/totals?fundId=&startDate=&endDate=` | JWT | Donations.View | Totalt gitt til ett fond, i kirkens valuta: `{ totalAmount, currency, isConverted, amountsByCurrency }`. `fundId` kreves (`400` ellers); datointervallet gjelder bare når begge datoene sendes. Teller bare gaver med status `complete` eller uten status |
| POST | `/` | JWT | Donations.Edit or Donations.Enter | Opprett eller oppdater fondgaver (bunt). Bare Donations.Enter: den overordnede gaven må ligge i en åpen bunt og ikke være en gatewaygave, ellers `403` |
| DELETE | `/:id` | JWT | Donations.Edit or Donations.Enter | Slett en fondgave. Samme regel for åpen bunt for Donations.Enter |

## Kampanjer

Basisti: `/giving/campaigns`

En kampanje er en løfteinnsamling knyttet til ett fond. Feltene er `fundId`, `name`, `description`, `goalAmount`, `startDate`, `endDate` (valgfri), `showPublic` og `allowSelfPledge`. Fremdriften sammenligner løfter med gaver: det gitte beløpet er summen av fondgaver til kampanjens fond på gaver datert fra `startDate` til og med `endDate` (åpen ende når det ikke finnes noen `endDate`), med status `complete` eller uten status, gruppert etter person.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | List kirkens kampanjer, sortert etter startdato, deretter navn |
| GET | `/:id` | JWT | — | Hent en kampanje etter ID |
| GET | `/churchId/:churchId` | Public | — | Fremdrift for en kirkes offentlige kampanjer: de med `showPublic` satt og der `endDate` ikke har passert. Returnerer `[{ campaign, totalPledged, totalGiven, pledgeCount, donorCount }]`, uten data per person |
| GET | `/progress` | JWT | Donations.ViewSummary | Fremdriftstotaler for alle kampanjer: `[{ campaign, totalPledged, totalGiven, pledgeCount, donorCount }]` |
| GET | `/progress/people` | JWT | Donations.ViewSummary | En rad per person per kampanje, på tvers av alle kampanjer: `[{ campaignId, campaignName, personId, pledgeId, pledgedAmount, givenAmount, status }]`. `status` er `notStarted`, `inProgress`, `fulfilled`, `beyondPledged` eller `nonPledged` (ga uten å ha lovet). Gaver uten person grupperes under `personId: null` |
| GET | `/:id/progress` | JWT | Donations.ViewSummary | Fremdriftstotaler for én kampanje, pluss `rows` med samme oppdeling per person (uten `campaignName`). `404` når kampanjen ikke finnes |
| POST | `/` | JWT | Donations.Edit | Opprett eller oppdater kampanjer (bunt) |
| DELETE | `/:id` | JWT | Donations.Edit | Slett en kampanje (mykt slett) og slett dens løfter permanent |

## Løfter

Basisti: `/giving/pledges`

Et løfte er beløpet én person forplikter seg til i en kampanje: `{ campaignId, personId, amount }`. En person har ett løfte per kampanje. `/my`-rutene lar en innlogget medlem administrere sine egne løfter.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.View or own personId | List løfter. Filtrer med `?campaignId=` (bare Donations.View) eller `?personId=`. Uten Donations.View må innringeren sende sin egen `personId` |
| GET | `/:id` | JWT | Donations.View | Hent et løfte etter ID |
| GET | `/my` | JWT | — | Gjeldende brukers løfter med fremdrift: `[{ pledge, campaign, givenAmount, status }]`. `givenAmount` er det de har gitt mot kampanjen, og `status` bruker de samme verdiene som kampanjefremdriften |
| POST | `/` | JWT | Donations.Edit | Opprett eller oppdater løfter (bunt). Et nytt løfte for en person som allerede har et i kampanjen, oppdaterer det eksisterende løftet i stedet for å legge til et nytt |
| POST | `/my` | JWT | — | Opprett eller endre gjeldende brukers løfte for en kampanje. Body: `{ campaignId, amount }`. `amount` må være større enn null, og kampanjen må ha `allowSelfPledge` satt, ellers `400`. Et eksisterende løfte for kampanjen oppdateres |
| DELETE | `/:id` | JWT | Donations.Edit | Slett et løfte |
| DELETE | `/my/:id` | JWT | — | Slett ett av gjeldende brukers egne løfter. `401` når løftet ikke tilhører dem eller ikke finnes |

## Gatewayer

Basisti: `/giving/gateways`

Administrerer konfigurasjoner for betalingsløsninger (Stripe, PayPal osv.). Gatewayhemmeligheter er kryptert i hvile.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | List alle gatewayer for kirken |
| GET | `/:id` | JWT | Settings.Edit | Hent en gateway etter ID |
| GET | `/churchId/:churchId` | Public | — | Hent gatewayer for en kirke (kun offentlige nøkler) |
| GET | `/configured/:churchId` | Public | — | Sjekk om en kirke har en konfigurert betalingsgateway |
| POST | `/` | JWT | Settings.Edit | Opprett eller oppdater gatewayer (krypterer nøkler, oppretter webhooks og produkter) |
| PATCH | `/:id` | JWT | Settings.Edit | Oppdater en gateway delvis |
| DELETE | `/:id` | JWT | Settings.Edit | Slett en gateway (fjerner også dens webhooks) |

### Eksempel: Sjekk gatewaykonfigurasjon

```
GET /giving/gateways/configured/church-123
```

```json
{
  "configured": true
}
```

## Kunder

Basisti: `/giving/customers`

Kobler personer til deres kunderegistreringer hos betalingsgatewayen.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.ViewSummary | List alle kunder |
| GET | `/:id` | JWT | Donations.ViewSummary or own record | Hent en kunde etter ID |
| GET | `/:id/subscriptions` | JWT | Donations.ViewSummary or own record | Hent abonnementer hos gatewayen for en kunde |
| DELETE | `/:id` | JWT | Donations.Edit | Slett en kunde |

## Abonnementer

Basisti: `/giving/subscriptions`

Administrerer gjentakende gaveabonnementer.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.ViewSummary | List alle abonnementer |
| GET | `/:id` | JWT | Donations.ViewSummary | Hent et abonnement etter ID |
| POST | `/` | JWT | Donations.Edit or own subscription | Oppdater abonnementer hos betalingsgatewayen |
| POST | `/:id/pause` | JWT | Donations.Edit or own subscription | Sett en gjentakende gave på pause hos betalingsgatewayen. En valgfri `provider` (spørring eller body) velger gatewayen; ellers brukes leverandøren for abonnementets kunde, deretter en hvilken som helst gateway som støtter abonnementer. På Stripe settes `pause_collection` med atferden `void`, slik at fakturaer som opprettes mens den er på pause, annulleres, og giveren ikke belastes. Den lagrede abonnementsposten endres ikke. Returnerer `{ success: true }`. `400` når ingen gateway er konfigurert; `500` `{ error: "Subscription pause failed" }` når gatewayen avviser kallet, noe alle gatewayer unntatt Stripe gjør |
| POST | `/:id/resume` | JWT | Donations.Edit or own subscription | Gjenoppta en gjentakende gave som er på pause (på Stripe fjernes `pause_collection`, slik at belastningene fortsetter). Samme gatewayvalg, tillatelse og svar som `/pause`, med `500` `{ error: "Subscription resume failed" }` ved feil |
| DELETE | `/:id` | JWT | Donations.Edit or own subscription | Avslutt et abonnement og fjern det fra databasen. Body: `{ provider, reason }` |

## Fond for abonnementer

Basisti: `/giving/subscriptionfunds`

Sporer fondfordelinger for gjentakende abonnementer.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.View or own subscription | List fond for abonnementer. Filtrer med `?subscriptionId=` |
| GET | `/:id` | JWT | Donations.ViewSummary | Hent et fond for abonnement etter ID |
| DELETE | `/:id` | JWT | Donations.Edit | Slett et fond for abonnement |
| DELETE | `/subscription/:id` | JWT | Donations.Edit or own subscription | Slett alle fond for et abonnement |

## Betalingsmetoder

Basisti: `/giving/paymentmethods`

Administrerer lagrede betalingsmetoder (kort, bankkontoer) via betalingsgatewayenes API-er.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/personid/:id` | JWT | Donations.View or own personId | Hent alle lagrede betalingsmetoder for en person (kort, bankkontoer) |
| POST | `/addcard` | JWT | — | Legg til en kortbetalingsmetode. Body: `{ id, personId, customerId, email, name, churchId, provider }` |
| POST | `/updatecard` | JWT | Donations.Edit or own personId | Oppdater kortdetaljer. Body: `{ personId, paymentMethodId, cardData, provider }` |
| POST | `/ach-setup-intent` | JWT | Donations.Edit or own personId | Opprett en Stripe ACH SetupIntent for kobling av bankkonto. Body: `{ personId, customerId, email, name, churchId }` |
| POST | `/ach-setup-intent-anon` | Public | — | Opprett en anonym ACH SetupIntent for gjestegaver. Body: `{ email, name, churchId, gatewayId }` |
| POST | `/addbankaccount` | JWT | Donations.Edit or own personId | Legg til en bankkonto via token (utdatert; bruk `ach-setup-intent`). Body: `{ id, personId, customerId, email, name }` |
| POST | `/updatebank` | JWT | Donations.Edit or own personId | Oppdater bankkontodetaljer. Body: `{ paymentMethodId, personId, bankData, customerId }` |
| POST | `/verifybank` | JWT | Donations.Edit or own customer | Verifiser en bankkonto med småbeløp. Body: `{ paymentMethodId, customerId, amountData }` |
| DELETE | `/:id/:customerid` | JWT | Donations.Edit or own customer | Slett en betalingsmetode (kort eller bankkonto). Returnerer `409` med `code: "payment_method_in_use"` når en aktiv gjentakende gave fortsatt bruker den; kanseller eller pek abonnementet om først |

## Hendelseslogg

Basisti: `/giving/eventLog`

Sporer betalingsgatewayenes webhook-hendelser for revisjon og deduplisering.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.ViewSummary | List alle hendelseslogger |
| GET | `/:id` | JWT | Donations.ViewSummary | Hent en hendelseslogg etter ID |
| GET | `/type/:type` | JWT | Donations.ViewSummary | Hent hendelseslogger filtrert etter hendelsestype |
| POST | `/` | JWT | Donations.Edit | Opprett eller oppdater hendelseslogger |
| DELETE | `/:id` | JWT | Donations.Edit | Slett en hendelseslogg |

## Relaterte sider

- [Giving-arkitekturen](../../architecture/giving.md) — Systemkart over gatewayene, gaveflyten, webhooks og gjenoppretting etter mislykkede betalinger
- [Medlemskapsendepunkter](./membership.md) — Personer, kirker, grupper, roller og tillatelser
- [Autentisering og tillatelser](./authentication.md) — Innloggingsflyt, JWT, OAuth, tillatelsesmodell
- [Modulstruktur](../module-structure.md) — Mønstre for kodeorganisering
