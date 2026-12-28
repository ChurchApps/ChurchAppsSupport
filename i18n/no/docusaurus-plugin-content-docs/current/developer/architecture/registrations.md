---
title: "Påmeldinger til arrangementer"
description: "Hvordan arrangementspåmeldinger fungerer i B1 Admin og B1App: deltakertyper, forskudd, betalte tillegg, rabattkoder, gateway- og manuelle betalinger, refusjoner, opprykk fra venteliste og avbestilling."
---

# Påmeldinger til arrangementer

<div class="article-intro">

Innebygd påmelding til arrangementer ligger i content-modulen og har siden bølgen med betalte påmeldinger en fullstendig handelsmodell: prissatte deltakertyper, prissatte tilleggsvalg, rabattkoder, betalinger gjennom kirkens eksisterende giveløsning, og en ventelisteløsning styrt av status. Pengestien gjenbruker bevisst giving-stacken — påmeldingskontrolleren belaster gjennom samme `GatewayService` / `IGatewayProvider`-abstraksjon som er dokumentert i [Giving](./giving.md), slik at ingen kortdata eller kunnskap om gateway-SDK-er ligger i content-modulen. Denne siden kartlegger datamodellen, pris- og kapasitetsreglene, og flytene for påmelding, betaling, refusjon, venteliste og avbestilling.

</div>

## Oversikt

```
┌──────────────────────────────┐            ┌─────────────────────────────────────────────┐
│ B1App (medlemsportal)        │            │ Api — content-modul                        │
│  påmeldingsveiviser ·        │   HTTPS    │  RegistrationController                     │
│  Mine påmeldinger            │ ─────────▶ │   /content/registrations                    │
├──────────────────────────────┤            │  RegistrationPricingHelper (serverpriser)   │
│ B1Admin (ansatte)            │            │  RegistrationHelper (e-poster)              │
│  innstillinger for påmelding │            └───────────────┬─────────────────────────────┘
│  · deltakerliste · CSV-eksp. │                            │ processCharge
└──────────────────────────────┘                            ▼
                                            ┌─────────────────────────────────────────────┐
                                            │ delt gateway-abstraksjon (giving)           │
                                            │  GatewayService → IGatewayProvider          │
                                            │  Stripe · PayPal · Kingdom Funding          │
                                            └─────────────────────────────────────────────┘
```

Tre regler gjelder på tvers av stacken:

1. **Serveren eier prisen.** Klienter sender inn type-ID-er, valg-ID-er og antall; `RegistrationPricingHelper.computeTotal()` beregner totalen på serveren, og kuponger valideres på nytt ved belastning. Et beløp fra klienten stoles aldri på.
2. **Kapasitet håndheves atomisk ved innsetting.** Hver innsetting med kapasitetsgrense legger telleren inn i selve `INSERT … SELECT … FROM dual WHERE …`-setningen, slik at to samtidige påmeldinger ikke kan ta den siste plassen. Arrangementskapasitet teller **personer**, ikke påmeldinger. Tellinger utledes fra status (`pending`/`confirmed`), og lagres aldri.
3. **Betalinger følger giving-skinnene.** `RegistrationController` kaller den delte `GatewayService.processCharge` med kirkens konfigurerte gateway — samme leverandørabstraksjon, tokeniseringsmodell og SCA-håndtering som for gaver.

## Datamodell (`Api/src/modules/content`)

Modellene ligger i `models/Registration.ts`; tabellkartleggingene i `db/DatabaseTypes.ts`; ett repo per tabell under `repositories/`.

| Tabell | Betydning | Nøkkelfelt |
|-------|-----------|-----------|
| `registrations` | Én påmelding (én husstand/gruppe for ett arrangement) | eventId, personId, householdId, **status** (`pending` / `confirmed` / `waitlisted` / `cancelled`), totalAmount, amountPaid, couponId, waitlistNotifiedDate, registeredDate, cancelledDate |
| `registrationMembers` | Én deltaker på en påmelding | registrationId, personId, firstName, lastName, **registrationTypeId** |
| `registrationTypes` | Deltakertyper per arrangement (f.eks. Voksen / Barn) | eventId, name, description, **price**, **depositAmount** (kan være null; belastes per deltaker ved kassen i stedet for pris), **capacity**, minAgeYears, maxAgeYears, formId, sort, active |
| `registrationSelections` | Navngitte tilleggsvalg med pris (f.eks. t-skjorte) | eventId, name, description, **price**, **capacity**, **maxQuantity** (tak per påmelding), sort, active |
| `registrationSelectionChoices` | Antall av et valg som er gjort av en påmelding/deltaker | registrationId, registrationMemberId, selectionId, **quantity** |
| `registrationPayments` | Betalingsjournalen: én rad per pengebevegelse på en påmelding | registrationId, gatewayId, provider, transactionId, method, amount, currency, **kind** (`charge` online / `payment` registrert manuelt av ansatte / `refund`), **status** (`succeeded`, eller `pending` mens en gateway-refusjon er underveis), personId |
| `registrationCoupons` | Rabattkoder per arrangement | eventId, code, **discountType** (`percent` / `amount`), **value**, startDate, endDate, **minMembers**, **maxUses**, active |

Påmeldingsinnstillinger ligger på `events`-raden: `registrationEnabled`, `capacity`, `registrationOpenDate` / `registrationCloseDate`, `formId`, `waitlistEnabled`, **`allowSelfCancel`** (bit, standard 1), **`allowPayLater`** (bit, standard 0), og **`confirmationMessage`** (kan være null, VARCHAR(2000), ren tekst). De tre siste kom i november 2026, sammen med `registrationTypes.depositAmount` (desimaltall som kan være null) og et uavhengig fritekstfelt `location` for arrangementer.

Merknader:

- **Det finnes ingen ventelistetabell.** Påmeldinger på venteliste er `registrations`-rader med `status = 'waitlisted'`; hele ventelistens livssyklus er statusoverganger på den ene tabellen.
- **Ingen lagrede tellere.** «Solgt»- / «brukt»-tellinger (arrangementskapasitet, kapasitet per type, kapasitet per valg, kupongbruk) beregnes med korrelerte underspørringer over rader der status er i `('pending','confirmed')` (`RegistrationTypeRepo.loadActiveWithUsage`, `RegistrationRepo.countActiveForEvent` / `countActiveForCoupon`). Å avbestille en påmelding frigjør dermed kapasitet uten bokføring.
- Priser er desimalkolonner som gjøres om med `Number()` inne i prishjelperen.
- **`amountPaid` er nettoen av journalen.** Belastninger og manuelle betalinger legger til, refusjoner trekker fra, og restbeløpet er alltid `totalAmount − amountPaid` (`RegistrationPaymentHelper.balanceDue`). Refusjoner endrer aldri `status`.

## REST-flate

Alt ligger under `/content/registrations` (`controllers/RegistrationController.ts`), styrt av `Permissions.registrations` (`view` / `edit`):

| Rute | Tilgang | Formål |
|-------|---------|--------|
| `POST /register` | anonym | Full innsending: gjest, medlem eller ansatt «Add Attendee»; serverpriser, kapasitetskontroller, valgfri belastning |
| `GET /types/event/:eventId`, `GET /selections/event/:eventId` | offentlig | Typer/valg med avledet `used` / `remainingCapacity` for veiviseren |
| `POST /types`, `DELETE /types/:id` (samme for `/selections`, `/coupons`) | `registrations.edit` | CRUD for innstillinger for ansatte |
| `POST /coupons/validate` | offentlig | Validering av rabattkode innen veiviseren |
| `GET /coupons/event/:eventId` | ansatt | Kuponger med bruksantall |
| `GET /event/:eventId` · `GET /event/:eventId/count` | ansatt · offentlig | Deltakerliste; `{ count }`, antall personer på aktive påmeldinger, for kapasitetsvisning |
| `GET /event/:eventId/household` | innlogget | `{ personIds }`: hvilke av innringerens egne husstandsmedlemmer som allerede står på en aktiv påmelding til arrangementet (styrer merkene **Already registered** i veiviseren) |
| `POST /event/:eventId/balance-reminders` | `registrations.edit` | Sender e-post til hver aktiv påmeldt som skylder penger; returnerer `{ sent }` |
| `GET /person/:personId` · `GET /:id` · `GET /payments/:registrationId` | innlogget | Mine påmeldinger, detaljer, betalingshistorikk |
| `PUT /:id` | eier/ansatt | Redigering etter innsending — erstatter deltakere og valgvalg med nye atomiske kapasitetskontroller (409 `status: "full"` når redigeringen legger til personer utover arrangementets kapasitet), beregner `totalAmount` på nytt; belaster eller refunderer aldri automatisk. En body med bare `formSubmissionId` eller `notes` prisberegnes ikke på nytt (brukes av **Answer questions**) |
| `POST /:id/pay` | eier/ansatt | «Fullfør betaling»: belaster `totalAmount − amountPaid` (409 mens `waitlisted`), bekrefter en `pending`-påmelding når den er betalt i sin helhet |
| `POST /:id/payments` | `registrations.edit` | Registrer en manuell betaling (`cash` / `check` / `other`) |
| `POST /:id/refunds` | `registrations.edit` | Registrer en manuell refusjon (ingen gateway-kall) |
| `POST /payments/:paymentId/refund` | `registrations.edit` | Full eller delvis refusjon av en online belastning gjennom gatewayen |
| `POST /:id/promote` | ansatt | Manuell forfremmelse fra venteliste |
| `POST /:id/cancel` | eier/ansatt | Avbestill; eieren avvises med 403 når arrangementets `allowSelfCancel` er av; utløser automatisk forfremmelse fra venteliste |
| `POST /:id/restore` | `registrations.edit` | Gjenopprett en avbestilt påmelding med nye kontroller for kapasitet, type, kupong og duplikater |
| `DELETE /:id` | `registrations.edit` | Hard sletting; 409 `registration-has-payments` når det finnes en journalrad; utløser automatisk forfremmelse fra venteliste |

**Dupliserte deltakere blokkeres på serveren.** `register` (for ikke-gjesteinnsendinger), `PUT /:id` og `restore` kaller `RegistrationRepo.loadRegisteredPersonIds` for innsenderen pluss hver koblede medlems `personId`, og avviser med 409 `already-registered` (og de aktuelle `personIds`) hvis noen av dem allerede står på en annen aktiv påmelding til arrangementet. Dette gjelder også ansattes Add Attendee. Hver opprettet påmelding sender en `registration.created`-webhook via `WebhookDispatcher`, og hver faktisk avbestilling sender `registration.cancelled` (se [Avbestilling, gjenoppretting og sletting](#cancellation-restore-and-delete)).

## Priser og rabattkoder

`helpers/RegistrationPricingHelper.ts` er den ene autoriteten for pengeberegning:

- `computeTotal()` summerer hver deltakers typepris pluss hvert valgvalgs `pris × antall`.
- `validateCoupon()` håndhever aktiv flagg, datovindu (`startDate`/`endDate`), `minMembers` mot størrelsen på selskapet som sendes inn, og `maxUses` mot antall innløsninger utledet fra status.
- `applyDiscount()` — `percent` trekker fra `total × value/100`; `amount` trekker fra `value`; begge gulver på null.
- `computeDueNow()` — det kassen belaster i dag: den samme summen som `computeTotal()`, men med hver typepris erstattet av forskuddet (`depositFor()` returnerer bare forskuddet når det er over null og under prisen), valg til full pris, begrenset til den rabatterte totalen. `isValidDeposit()` ligger bak `POST /types`, som avviser et forskudd på null eller mindre, eller over prisen, med 400.

Veiviseren kaller `POST /coupons/validate` for umiddelbar tilbakemelding, men `register` validerer og bruker kupongen på nytt på serveren — totalen klienten viser er bare veiledende.

## Det atomiske kapasitetsmønsteret

Hver innsetting med kapasitetsgrense gjør kapasitetskontrollen til en del av selve `INSERT`-en. Arrangementskapasitet teller personer: hver deltakerrad, pluss den som registrerer seg når ingen rad kan være dem (`helpers/registrationPeople.ts`, med samme regel i SQL i `RegistrationRepo`). Deltakerradene lagres i samme `withChurchTransaction` som påmeldingen, fordi de utgjør tellingen den neste påmeldingen sjekkes mot. På arrangementsnivå (`RegistrationRepo.atomicInsertWithCapacityCheck`):

```sql
INSERT INTO registrations (id, churchId, eventId, ...)
  SELECT ?, ?, ?, ...
  FROM dual
  WHERE (…people on the event's pending and confirmed registrations…) + ? <= ?  -- party size, capacity
```

Null berørte rader betyr at hele gruppen ikke får plass. Et arrangement som allerede er over kapasitet, beholder alle på det og slipper ingen nye inn før tellingen synker. Det samme mønsteret beskytter innsettinger per type (`RegistrationMemberRepo.atomicInsertWithTypeCapacity`, teller medlemmer koblet til aktive påmeldinger) og antall per valg (`RegistrationSelectionChoiceRepo.atomicInsertWithCapacityCheck`, med `COALESCE(SUM(quantity),0) + ? <= capacity`). Når en innsetting av deltaker eller valg mislykkes midt i en påmelding, ruller kontrolleren tilbake den delvise påmeldingen med `deleteCascade()` og rapporterer hvilken type eller hvilket valg som ble utsolgt.

## Betalingsflyt {#payment-flow}

`processRegistrationCharge` i kontrolleren er det eneste stedet påmeldinger berører penger, og det er en tynn klient av giving-stacken:

```
RegistrationController ─▶ RepoManager.getRepos("giving").gateway
                       ─▶ GatewayService.getGatewayForChurch(churchId, …)
                       ─▶ GatewayService.processCharge(gateway, chargeData)
                             └▶ IGatewayProvider.processCharge  (Stripe / PayPal / Kingdom Funding)
```

Tokenisering skjer i nettleseren nøyaktig som for gaver (se [Giving](./giving.md)) — veiviseren gjenbruker apphelpers leverandørregister for betalinger, så innloggede medlemmer kan betale med lagrede kort, og gjester tokeniserer et nytt kort. Kontrolleren speiler `DonateController`s leverandørspesialiteter (Kingdom Funding `pm-{id}`-betalingsmetode-ID-er, Stripe SCA-svar `requires_action` returnert til klienten uten å registrere en betaling). En vellykket belastning skriver en `registrationPayments`-rad (kind `charge`), øker `amountPaid`, og bekrefter påmeldingen.

**Hver betaling krediteres én gang.** Belastningen merkes med påmeldings-id-en og typen (`signup` eller `balance`) og sendes med en idempotensnøkkel. `RegistrationCreditHelper.credit` reserverer så en hovedboksrad etter `transactionId`, slik at det som kommer først, enten svaret fra betalingen eller gatewayens webhook, krediterer påmeldingen, og den andre gjør ingenting. Slik fullfører også en betaling som krevde 3-D Secure, eller der nettleseren ble lukket for tidlig, påmeldingen. En reservasjon som ikke er fullført på 2 minutter, kan overtas.

`pay` holder en reservasjon mens den belaster: et nytt forsøk får en 409 («Another payment on this registration is in progress»), og en betaling som allerede er brukt et annet sted, avvises også med en 409. Valutaen kommer alltid fra kirkens gateway, aldri fra forespørselen.

Begge inngangspunktene går gjennom samme kodesti: `register` (betaling ved påmelding) og `pay` (restbetaling / fullføring av venteliste). Ved påmelding belaster `register` `computeDueNow()`, ikke hele totalen, så en påmelding med forskuddstyper bekreftes med et restbeløp som fortsatt skyldes; `pay` belaster senere det som er igjen.

`register` hopper over belastningen i tre tilfeller og lagrer påmeldingen som `pending` med `amountPaid = 0`, med hele totalen som restbeløp:

- **Ansatt Add Attendee.** Body har en `personId` som ikke er innringerens, ingen `guestInfo`, og innringeren har `registrations.edit` i den kirken. Personen må finnes (404 ellers), husstandsmedlemsfilteret omgås, og ingen kort belastes.
- **Ingen gateway.** Kirken har ingen giving-gateway (`hasGateway` sjekker `gateway.loadAll`). B1Apps betalingssteg viser **Register and Pay Later** i stedet for et kortskjema.
- **Betal senere.** Body sender `payLater: true`, og arrangementets `allowPayLater` er på. Med gateway og `allowPayLater` av avvises `payLater` med 400. B1App viser knappen **Register and Pay Later** ved siden av kortskjemaet bare når `allowPayLater` er på.

Mislykkede belastninger telles i `AnonymousRateLimiter` (15 i timen, per innlogging for medlemmer av menigheten og per IP-adresse for gjester). Over grensen returnerer `register` 429 etter å ha rullet tilbake den nye påmeldingen, og `/:id/pay` returnerer 429 for alle uten `registrations.edit`. En innringer innlogget i en annen menighet teller som gjest, og bare en betalingsmetode innringeren eier eller nettopp har lagt inn, kan belastes.

Gjester (uten `au.id`, eller innlogget i en annen menighet) med prisede påmeldinger må ha en `captchaPass` fra `POST /giving/donate/captcha-verify`. `CaptchaPass.verify` (nå i `shared/helpers`) kjører rett før belastningen, slik at venteliste- og gratis påmeldinger ikke berøres. Når `CAPTCHA_ENFORCE=true` og passet mangler eller er ugyldig, rulles den nye påmeldingen tilbake med `deleteCascade()`, og kallet returnerer 403. B1Apps `RegistrationPaymentForm` viser reCAPTCHA-avkrysningsboksen til gjester og sender passet med både kortlagringen og påmeldingen.

## Manuelle betalinger og refusjoner

Ansattes pengebevegelser utenfor kassen går gjennom tre ruter med `registrations.edit`. `RegistrationPaymentHelper` holder regnestykket, slik at kontrolleren og B1Admins `registrationCommerce.ts` er enige om hva som er tillatt.

- **Manuell betaling** (`POST /:id/payments`, body `{ amount, method, checkNumber? }`). `method` er `cash`, `check` eller `other`; et sjekknummer lagres i `transactionId`. Beløpet må være positivt, ha høyst to desimaler, og være høyst lik restbeløpet (overbetaling registreres aldri). Avvises for `cancelled`- og `waitlisted`-påmeldinger. Skriver en rad med `kind: "payment"` og bruker `statusAfterPayment()`, slik at `pending` blir `confirmed` når den er betalt i sin helhet.
- **Manuell refusjon** (`POST /:id/refunds`). Samme body; begrenset til `amountPaid`; skriver en rad med `kind: "refund"` uten gateway-kall.
- **Gateway-refusjon** (`POST /payments/:paymentId/refund`, body `{ amount }`). Bare for en online belastning (`isGatewayPayment`: ikke en refusjon, har `provider` og `transactionId`, vellykket). Beløpet begrenses av `refundableForPayment()`: belastningen minus tidligere refusjoner mot samme `transactionId`, og aldri mer enn netto `amountPaid`. Kontrolleren finner kirkens gateway for den leverandøren som `GatewayService.supportsRefund()`, reserverer en `pending`-refusjonsrad atomisk (`reservePendingRefund`, som også blokkerer en ny refusjon i gang i 15 minutter), og kaller deretter samme `GatewayService.refundDonation`-sti som gavene bruker, med beløp og idempotensnøkkelen `registration-refund-{rowId}`. Ved feil slettes den reserverte raden og ingenting registreres; ved suksess merkes raden `succeeded`, og `amountPaid` senkes med et compare-and-set-forsøk (`updatePaidIfUnchanged`).

Alle tre avviser en identisk rad som sendes inn på nytt innen 60 sekunder som dobbeltsending (409), oppdaterer `amountPaid` med compare-and-set, og returnerer påmeldingen pluss de oppdaterte betalingene. Refusjoner endrer aldri `status`. Webhook-handleren for giving, `charge.refunded`, skriver aldri til `registrationPayments`, så en påmeldingsrefusjon kan ikke registreres to ganger.

## E-poster og påminnelser om restbeløp

`RegistrationHelper` sender hver påmeldings-e-post gjennom `TransactionalEmailHelper`:

- **Bekreftelse** (`sendConfirmationEmail`) ved påmelding, også for påmeldinger på venteliste. Når arrangementet har en `confirmationMessage`, legger `confirmationMessageHtml()` den til HTML-escapet med linjeskift gjort om til `<br>`, unntatt for `waitlisted`-påmeldinger. Meldingen utelates fra anonyme offentlige arrangementssvar.
- **Påminnelse om restbeløp** (`sendBalanceReminderEmail`) fra `POST /event/:eventId/balance-reminders`. Mottakere er `pending`- eller `confirmed`-påmeldinger med en `personId` og et positivt restbeløp; personens e-post hentes gjennom membership-gatewayen, og personer uten e-post hoppes over. E-posten viser totalt, betalt og restbeløp i kirkens valuta og lenker til Mine påmeldinger (`/mobile/registrations` på kirkens B1-side). Ingenting registrerer at en påminnelse ble sendt; svaret er `{ sent }`.
- **Avbestilling** (`sendCancellationEmail`) ved avbestilling, og **tilgjengelig plass på venteliste** ved forfremmelse (se nedenfor).

## Avbestilling, gjenoppretting og sletting {#cancellation-restore-and-delete}

- **Avbestill** (`POST /:id/cancel`). Innsenderen eller ansatte med `registrations.edit`; en innsender avvises med 403 når arrangementets `allowSelfCancel` er `false`. Rader som allerede er avbestilt, gir 400, så overgangen skjer én gang: status blir `cancelled`, `cancelledDate` settes, `registration.cancelled` sendes via `WebhookDispatcher` med samme form som `registration.created` (også eksponert som arbeidsflyttrigger «Event · Registration Cancelled» i `EventTriggerHelper`), avbestillings-e-posten sendes, og venteliste-påmeldinger forfremmes til de frigjorte plassene. Betalingsrader beholdes.
- **Gjenopprett** (`POST /:id/restore`, `registrations.edit`). Bare fra `cancelled`. Sjekker i rekkefølge: ingen på påmeldingen står på en annen aktiv påmelding (409 `already-registered`); arrangementskapasitet via `RegistrationRepo.restoreWithCapacityCheck`, en atomisk oppdatering i samme stil som innsettingsmønsteret (409 `event-full`); deretter kapasitet per type og kupongens `maxUses`, og angrer gjenopprettingen med 409 `type-full` eller `coupon-max-uses` hvis en av dem nå er overskredet. Gjenopprettet status er `pending` når et restbeløp skyldes, ellers `confirmed`, og `cancelledDate` nullstilles. Gjenoppretting forfremmer eller sender ingen e-post.
- **Slett** (`DELETE /:id`, `registrations.edit`). Avvises med 409 `registration-has-payments` når påmeldingen har noen `registrationPayments`-rader, slik at journalen aldri slettes; ansatte avbestiller i stedet. Ellers `deleteCascade()` og forfremmelse fra venteliste.

## Ventelisteløpet

Når arrangementet ikke har plass til hele gruppen, og arrangementets `waitlistEnabled`-flagg er på, lagrer `register` gruppen som `waitlisted` (hopper over kapasitetskontroller) og sender den vanlige bekreftelses-e-posten merket som en plass på venteliste. Forfremmelse skjer ved `cancel`, `delete`, en redigering som fjerner personer, og det ansatte `promote`-endepunktet, og alle samles i `RegistrationRepo.promoteFromWaitlist`, som tar den lengst ventende påmeldingen som får plass, og snur den atomisk. Avbestillinger, slettinger og redigeringer som fjerner personer, fortsetter å forfremme til like mange har kommet inn som har gått ut.

```sql
UPDATE registrations SET status='pending', waitlistNotifiedDate=NOW()
  WHERE id=? AND status='waitlisted'
    AND (…people on active registrations, plus this one…) <= ?
```

Vaktposten `status='waitlisted'` gjør at samtidige forfremmelser ikke kan forfremme samme rad to ganger, og kapasitetsunderspørringen gjør at en forfremmelse ikke kan overselge. Forfremmede rader havner på `pending` — ikke `confirmed` — fordi et restbeløp fortsatt kan skyldes; `RegistrationHelper.sendWaitlistAvailabilityEmail` forteller den påmeldte at plassen deres ble ledig, og når `totalAmount − amountPaid > 0`, lenker den til kirkens B1-side `/mobile/registrations` (Mine påmeldinger), bygget fra `B1AppRoot` og kirkens underdomene. Betaling (eller ingen restbeløp) bekrefter dem.

:::info
En økning av kapasiteten forfremmer ikke automatisk av seg selv — ansatte bruker Promote-handlingen på deltakerlisten etter å ha økt kapasiteten. Avbestillinger og slettinger forfremmer automatisk.
:::

## Klientflater

- **B1Apps veiviser** — én delt hook, `B1App/src/components/registration/useEventRegistration.ts`, driver både nettsidekomponenten (`components/registration/EventRegister.tsx`) og mobilportalskjermen (`app/[sdSlug]/mobile/components/screens/EventRegisterPage.tsx`) gjennom stegene `info → members → selections → questions → payment → confirm` (de midterste stegene vises bare når arrangementet har valg, et vedlagt skjema, eller en totalsum som ikke er null). For en innlogget bruker kaller hooken `GET /event/:eventId/household` og merker husstandsmedlemmer som allerede er påmeldt (de kan ikke krysses av, og info-steget nekter å gå videre hvis brukeren er det). Når et husstandsmedlem krysses av, velges automatisk den første typen som passer deres `minAgeYears`/`maxAgeYears`-intervall for fødselsdatoen; typer uten intervall velges aldri automatisk. Info- og medlemsstegene viser velgere per deltakertype med kapasitet som gjenstår og utsolgt-tilstander i sanntid. Hooken beregner også `dueNow` med samme forskuddsregel som serveren. Betaling (`RegistrationPaymentForm.tsx`) viser ordreoversikten, **Due today** / **Balance due later** når `dueNow` er lavere enn totalen, inntasting av rabattkode, og — for innloggede medlemmer — lagrede betalingsmetoder via apphelpers leverandørregister, mens gjester tokeniserer et nytt kort; kortet belastes med `dueNow`. Når arrangementets `allowPayLater` er på, sendes en knapp **Register and Pay Later** med `payLater: true`. Skjermen **Registrations** på mobil (`screens/RegistrationsPage.tsx`) er Mine påmeldinger: status, restbeløp, Fullfør betaling (`POST /:id/pay`), Rediger (`PUT /:id` — kontakt, medlemstyper, antall valg), **Answer questions** (vises når arrangementet har en `formId` og påmeldingen ikke har en `formSubmissionId`; lagrer innsendingen og kobler den deretter til med en `PUT` som bare inneholder `formSubmissionId`), og Avbestill (skjult når arrangementets `allowSelfCancel` er `false`).
- **B1Admin-innstillinger** — `B1Admin/src/registrations/components/RegistrationSettingsEdit.tsx` har bryterne på arrangementsnivå (Enable Waitlist, `allowSelfCancel`, `allowPayLater`) og Confirmation Message, pluss trekkspill for Attendee Types (med Deposit og Min/Max age), Selections og Discount Codes (`RegistrationTypesEdit.tsx` / `RegistrationSelectionsEdit.tsx` / `RegistrationCouponsEdit.tsx`), alt CRUD mot rutene `/types`, `/selections` og `/coupons`. `CopyRegistrationSetupDialog.tsx` kopierer et annet påmeldbart arrangements kapasitet, venteliste-flagg, etiketter og skjema til dette arrangementet, og poster dets typer, valg og kuponger som nye rader, og hopper over alle som allerede finnes her med samme navn (eller kode); den kjører helt på klientsiden over de eksisterende rutene.
- **B1Admin-deltakerliste** — `B1Admin/src/registrations/RegistrationDetailsPage.tsx`: kolonnen Type per deltaker, kolonnen Paid/Total med restbeløpsbrikke, antallsbrikker per type, filterbrikker på klientsiden (status, type, restbeløp, ubesvarte), handlingene Cancel / Restore / Delete / Promote per rad, **Send Balance Reminder**, og CSV-eksport av de filtrerte radene med deltakertyper, valg, betalt/totalt/restbeløp og svar på spørsmål. `RegistrationDetailDialog.tsx` viser journalen fra `GET /:id`, redigerer deltakere og antall valg via `PUT /:id`, og åpner `RegistrationPaymentDialog.tsx` for **Record Payment**, **Record Refund** og per-belastning **Refund** (gateway), begrenset på klientsiden til `Registrations Edit` for å matche serveren. `RegistrationsPage.tsx` deler arrangementslisten i Upcoming og Past på klientsiden (et gjentakende arrangement forblir kommende så lenge RRULE-en har en senere dato).

Kryssmodulsøk (å finne eller opprette gjestepersonen, laste kirken for e-poster) går gjennom `getMembershipModuleGateway()` — content-modulen leser aldri membership-tabeller direkte.

## Relaterte sider

- [Giving](./giving.md) — gateway-abstraksjonen, leverandørregisteret og tokeniseringsmodellen denne funksjonen gjenbruker
- [Content-endepunkter](../api/endpoints/content.md) — REST-flaten til content-modulen
- [Webhooks](../api/webhooks.md) — hendelsene `registration.created` og `registration.cancelled`
- [Modulstruktur](../api/module-structure.md) — hvordan content-modulen er organisert på serversiden
