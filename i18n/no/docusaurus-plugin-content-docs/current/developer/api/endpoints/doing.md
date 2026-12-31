---
title: "Doing-endepunkter"
description: "Endepunktreferanse for Doing-API-et: gudstjenesteplaner, frivillige oppdrag, oppgaver, arbeidsflyter og skjermer, med stier, autentisering og tillatelser."
---

# Doing-endepunkter

<div class="article-intro">

Doing-modulen administrerer gudstjenesteplanlegging, planlegging av frivillige, oppgaver, arbeidsflyter og skjermer for skilting. Den tilbyr verktøy for å lage gudstjenesteplaner med tider og posisjoner, tilordne frivillige, administrere blokkeringsdatoer og planleggingspreferanser, bygge elementer i gudstjenesteordenen og koble til eksterne innholdsleverandører. Arbeidsflyter flytter kort gjennom ordnede steg, med utløsere, betingelser og steghandlinger som automatiserer oppfølging. Skjerm-endepunktene planlegger spillelister, plantyper og leverandørmapper på grupper av skjermer for skilting.

</div>

**Basissti:** `/doing`

I kolonnen Tillatelse betyr **Ministry edit** at innringeren har Plans.Edit eller er leder for tjenesten (gruppen en plan eller plantype tilhører, merket `ministry`), og **Plan edit** betyr den samme sjekken mot tjenesten som eier planen. En innringer som ikke består en oppført sjekk, får 401.

## Planer

Basissti: `/doing/plans`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | List alle planer for kirken |
| GET | `/:id` | JWT | — | Hent en plan etter ID |
| GET | `/ids?ids=` | JWT | — | Hent flere planer etter kommaseparerte ID-er |
| GET | `/types/:planTypeId` | JWT | — | Hent planer etter plantype |
| GET | `/overview?startDate=&endDate=&ministryId=&planTypeId=` | JWT | — | Tjenesteoversikt for planer med en `serviceDate` i intervallet, eventuelt begrenset til en tjeneste eller plantype. Én rad per posisjon og tilordnet frivillig: `{ serviceDate, ministryId, planId, planName, positionId, categoryName, positionName, groupId, needed, assignmentId, personId, status }`, sortert etter kategori, posisjon og dato. Bare Accepted- og Unconfirmed-tildelinger tas med; en posisjon uten noen gir fortsatt én rad med tomme tildelingsfelt. `startDate` og `endDate` er påkrevd |
| GET | `/textRange?startDate=&endDate=&ministryId=&planTypeId=` | JWT | Texting.Send + Ministry edit | Forhåndsvis det tjenesteoversikten **Send SMS til frivillige** sender: `{ totalMembers, eligibleCount, optedOutCount, noPhoneCount, capped }` for de frivillige som er tilordnet i intervallet (én per person, avmeldte og manglende numre hoppes over, delte numre dedupliseres, begrenset til 200) |
| GET | `/presenter` | JWT | — | Hent planer for de neste 7 dagene (presentatørvisning) |
| GET | `/confirmationWorkflows?ministryId=` | JWT | Ministry edit | Aktive arbeidsflyter for bekreftelse av tjenesteoppdrag (`workflowType = "assignmentConfirmation"`) som en plan kan velge: `[{ id, name }]` |
| GET | `/public/current/:planTypeId` | Public | — | Hent gjeldende plan for en plantype |
| GET | `/public/signup/:churchId` | Public | — | Planer som er åpne for selvpåmelding, tidligste først, hver med sine selvpåmeldingsposisjoner (sortert etter `categoryName`, deretter `name`, pluss `filledCount` for Accepted- og Unconfirmed-tildelinger) og tider. Ingen frivilliges navn. Når kirkeinnstillingen `volunteerSignupNextOnly` er `"true"`, returneres bare den første planen for hver plantype. Hver `plan` inkluderer en beregnet `signupDeadline` (ISO-tidspunkt, eller `null`): `signupDeadlineHours` før planens tidligste tid av typen `service` (eventuelt en annen tidsbestemt oppføring hvis det ikke finnes noen gudstjenestetid; 9:00 i kirkens tidssone på `serviceDate` hvis planen ikke har noen tider) |
| GET | `/signup/:planId/volunteers` | JWT | — | `[{ positionId, names }]` for planens selvpåmeldingsposisjoner (visningsnavn for personer med Accepted- eller Unconfirmed-tildeling). Returnerer `[]` med mindre planens `showVolunteerNames` er på |
| POST | `/` | JWT | Ministry edit | Opprett eller oppdater planer (godtar ett objekt eller en matrise). Sett `confirmationWorkflowId` for å melde planen på en bekreftelsesarbeidsflyt for tjenesteoppdrag, eller `null` for å melde den av for fremtidige forespørsler. Send `signupDeadlineHours: null` for å fjerne en frist; hvis feltet utelates, beholdes den lagrede verdien |
| POST | `/copy/:id` | JWT | Ministry edit | Kopier en plan med posisjoner, tider, tildelinger og elementer i gudstjenesteordenen. Body inkluderer `ministryId`, `serviceDate`, `copyMode` (`"none"`, `"positions"`, `"all"`) og `copyServiceOrder` (boolsk). Uten `targetPlanId` opprettes en ny plan, og `notes`, `signupDeadlineHours`, `showVolunteerNames` og `autoReplaceOnDecline` overføres fra kildeplanen med mindre body angir dem. Med `targetPlanId` fylles den eksisterende planen i stedet (den som kaller må kunne redigere den). Alternativet **Gjenta ukentlig** i B1Admin kaller dette én gang per uke, og kopierer hver gang fra planen som ble opprettet uken før |
| POST | `/notifyRange` | JWT | Ministry edit | Send hver frivillig som er tilordnet i et datointervall ett varsel om tjenesteplanen på e-post, som et sammendrag av oppdragene deres (plan, dato og posisjoner). Body: `{ startDate, endDate, ministryId, planTypeId? }`; de tre første er påkrevd (400). Gjelder Accepted- og Unconfirmed-tildelinger, én melding per person, begrenset til 200 personer. Returnerer `{ sent, failed, capped }` |
| POST | `/textRange` | JWT | Texting.Send + Ministry edit | Send SMS til hver frivillig som er tilordnet i et datointervall, via kirkens SMS-leverandør. Body: `{ startDate, endDate, ministryId, planTypeId?, message }` (melding på opptil 1600 tegn; flettefelt løses per mottaker). Returnerer forhåndsvisningstallene pluss `recipientCount`, `successCount`, `failCount` og `error` (`no_provider` eller `insufficient_credits`) når sendingen stopper tidlig |
| POST | `/:id/issueRequests` | JWT | Plan edit | Send planens nye Unconfirmed-tildelinger som ennå ikke er varslet, gjennom bekreftelsesarbeidsflyten: merker hver som varslet og starter ett arbeidsflytkort per tildeling. Tom body; returnerer `{ issued }`. Mislykkes med mindre planen er publisert (ikke `prepared`), har en aktiv `confirmationWorkflowId` med minst ett steg, og svarfristen ikke har passert |
| POST | `/:id/sendRequests` | JWT | Plan-redigering | Varsle alle på en publisert plan som ikke er spurt ennå, ett varsel per person som lister alle vedkommendes posisjoner. Body ignoreres, og personer som har takket nei, hoppes over. Returnerer `{ sent, failed, unsaved }`. `400` når planen er merket som foreløpig eller bruker en bekreftelsesarbeidsflyt (bruk `/:id/issueRequests`); `404` når planen ikke finnes |
| POST | `/autofill/:id` | JWT | Plan edit | Fyll automatisk ut frivillige tildelinger for en plan. Body: `{ teams: [{ positionId, personIds }] }` |
| POST | `/autofill/:id/undo` | JWT | Plan edit | Angre den siste automatiske utfyllingen for planen: sletter tildelingene den kjøringen laget som fortsatt er Unconfirmed, og fjerner planens `lastAutofillRunId`. Returnerer `{ removed }` (0 når det ikke finnes noen kjøring å angre) |
| DELETE | `/:id` | JWT | Plan edit | Slett en plan og alle tilhørende tider, tildelinger, posisjoner og planelementer |

### Eksempel: Kopier en plan

```
POST /doing/plans/copy/abc-123
Authorization: Bearer <token>

{
  "serviceDate": "2026-03-01T10:00:00.000Z",
  "copyMode": "all",
  "copyServiceOrder": true
}
```

```json
{
  "id": "def-456",
  "churchId": "church-1",
  "serviceDate": "2026-03-01T10:00:00.000Z"
}
```

## Plantyper

Basissti: `/doing/planTypes`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | List alle plantyper |
| GET | `/:id` | JWT | — | Hent en plantype etter ID |
| GET | `/ids?ids=` | JWT | — | Hent flere plantyper etter kommaseparerte ID-er |
| GET | `/ministryId/:ministryId` | JWT | — | Hent plantyper for en tjeneste |
| POST | `/` | JWT | Ministry edit | Opprett eller oppdater plantyper. Å flytte en plantype til en annen tjeneste krever Ministry edit i begge |
| POST | `/:id/lessonTrim` | JWT | Ministry edit | Lagre plantypens leksjonsbeskjæring: de delene av en leksjon som én tilpasset plan beholdt i gudstjenesteordenen sin, og som brukes på leksjoner planlagt inn i denne plantypen. Body: `{ fromPlanId, applyUpcoming?, preview? }`. `fromPlanId` må være en leksjonskoblet plan av denne plantypen som fortsatt har leksjonselementer i gudstjenesteordenen (ellers 400). Med `preview: true` lagres ingenting, og resultatet er `{ keep, upcoming: [{ planId, name, serviceDate }] }`, altså de kommende leksjonene beskjæringen ville gjelde for. Ellers returneres `{ keep, applied }`; `applyUpcoming: true` beskjærer de kommende leksjonene på nytt, og erstatter gudstjenesteordenen deres, og listes i `applied` som `{ planId, name, serviceDate, warning }` |
| DELETE | `/:id/lessonTrim` | JWT | Ministry edit | Fjern den lagrede leksjonsbeskjæringen for plantypen |
| DELETE | `/:id` | JWT | Ministry edit | Slett en plantype |

## Planmaler

Basissti: `/doing/plantemplates`

Gjenbrukbare øyeblikksbilder av en plan, lagret per tjeneste. `data` er en JSON-streng som inneholder `{ notes, items, positions }`: planens notater, elementer i gudstjenesteordenen og posisjoner.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/ministry/:ministryId` | JWT | Ministry edit | List en tjenestes planmaler, sortert etter navn |
| GET | `/:id` | JWT | Ministry edit | Hent en planmal etter ID (404 hvis den ikke finnes) |
| POST | `/` | JWT | Ministry edit | Opprett eller oppdater planmaler (batch). Felt: `ministryId`, `name`, `data` |
| POST | `/fromPlan/:planId` | JWT | Plan edit | Lagre en plan som mal: fanger planens notater, elementer i gudstjenesteordenen og posisjoner i `data`. Body: `{ name, ministryId }` for å opprette en mal, eller `{ id }` for å oppdatere øyeblikksbildet i en eksisterende mal (navnet og tjenesten beholdes med mindre de oppgis; innringeren trenger Ministry edit på malen; 404 hvis den ikke finnes) |
| POST | `/apply/:id` | JWT | Plan edit on each target plan | Bruk en mal på planer. Body: `{ planIds, serviceOrder?, positions? }`. Malens notater, hvis de finnes, erstatter notatene i hver plan. `serviceOrder` (standard true) erstatter planens elementer i gudstjenesteordenen; `positions` (standard false) erstatter posisjonene og sletter eksisterende tildelinger. Returnerer `{ applied }`, antall planer; 404 hvis malen ikke finnes |
| DELETE | `/:id` | JWT | Ministry edit | Slett en planmal (404 hvis den ikke finnes) |

## Planelementer

Basissti: `/doing/planItems`

Administrerer elementer i gudstjenesteordenen (overskrifter, seksjoner, sanger osv.) organisert i et tre med foreldre- og barneelementer.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Hent et planelement etter ID |
| GET | `/ids?ids=` | JWT | — | Hent flere planelementer etter kommaseparerte ID-er |
| GET | `/songs?startDate=&endDate=` | JWT | Plans.Edit or Content.Edit | Sangelementer (`itemType` `song` eller `arrangementKey`, med en `relatedId`) på planer hvis `serviceDate` faller i intervallet, eldste først: `{ id, planId, itemType, relatedId, label, serviceDate, planName }`. Begge datoene er påkrevd, som `YYYY-MM-DD` (400) |
| GET | `/plan/:planId` | JWT | — | Hent alle planelementer for en plan (returnerer trestruktur) |
| GET | `/presenter/:churchId/:planId` | Public | — | Hent planelementer for presentatørvisningen (returnerer trestruktur) |
| POST | `/` | JWT | Plan edit | Opprett eller oppdater planelementer |
| POST | `/sort` | JWT | Plan edit | Oppdater sorteringsrekkefølgen for et planelement (sorterer søsken på nytt) |
| DELETE | `/:id` | JWT | Plan edit | Slett et planelement |

## Planelementtider

Basissti: `/doing/planItemTimes`

Poster per gudstjenestetid for elementer i gudstjenesteordenen. Hver kobler et planelement (`planItemId`) til en av planens tider (`timeId`), med et `excluded`-flagg (elementet utelates fra den gudstjenestetiden) og en valgfri `positionId`.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/plan/:planId` | JWT | — | Hent postene for alle elementer i en plan |
| GET | `/planItem/:planItemId` | JWT | — | Hent postene for ett planelement |
| POST | `/` | JWT | Plan edit | Opprett eller oppdater planelementtider (batch). Felt: `planItemId`, `timeId`, `excluded`, `positionId`. Returnerer 401 når en `planItemId` ikke finnes |
| DELETE | `/:id` | JWT | Plan edit | Slett en planelementtid |

## Planstrøm

Basissti: `/doing/planFeed`

Gir planelementstrømmer til presentatøren. Hvis det ikke finnes noen planelementer, fylles den automatisk fra Lessons.church-stedsstrømmen ved hjelp av planens `contentId`.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/presenter/:churchId/:planId` | Public | — | Hent planstrøm for presentatøren (fylles automatisk fra stedsstrømmen hvis den er tom) |
| GET | `/signage/:planTypeId` | Public | — | Skiltstrøm for en plantypes gjeldende plan (den tidligste planen datert i går eller senere): `{ messages: [{ name, files: [{ name, url, seconds, loopVideo, mediaType }] }], planName, lessonName, venueName }`. Meldingene kommer fra planens elementer i gudstjenesteordenen, eller fra den koblede Lessons.church-stedsstrømmen når planen ikke har noen. Returnerer `{ messages: [] }` når plantypen ikke har en gjeldende plan |

## Posisjoner

Basissti: `/doing/positions`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Hent en posisjon etter ID |
| GET | `/ids?ids=` | JWT | — | Hent flere posisjoner etter kommaseparerte ID-er |
| GET | `/plan/ids?planIds=` | JWT | — | Hent posisjoner for flere planer etter kommaseparerte plan-ID-er |
| GET | `/plan/:planId` | JWT | — | Hent alle posisjoner for en plan |
| POST | `/` | JWT | Plan edit | Opprett eller oppdater posisjoner |
| DELETE | `/:id` | JWT | Plan edit | Slett en posisjon |

## Tider

Basissti: `/doing/times`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/all?startDate=&endDate=` | JWT | — | List kirkens tider. Med `startDate` og `endDate` (ISO-tidsstempler, begge eller ingen), bare tidene som overlapper det området; `400` når en av dem mangler eller ikke er en dato |
| GET | `/:id` | JWT | — | Hent en tid etter ID |
| GET | `/plans?planIds=` | JWT | — | Hent tider for flere planer etter kommaseparerte plan-ID-er |
| GET | `/plan/:planId` | JWT | — | Hent alle tider for en plan |
| POST | `/` | JWT | Plan edit | Opprett eller oppdater tider |
| DELETE | `/:id` | JWT | Plan edit | Slett en tid |

## Handle på vegne av et barn {#acting-for-a-child}

En husstands Hovedperson eller Ektefelle kan arbeide med husstandens barns tjenesteposter mens de er logget inn som seg selv. Et barn er noen med rollen Barn som ikke er kjent for å være 18 eller eldre; en Hovedperson eller Ektefelle som er kjent for å være under 18, kvalifiserer ikke. Regelen er `HouseholdRole` i `Api/src/shared/helpers/`, brukt gjennom `HouseholdAccess`.

- **Lister**: legg til `?personId=` med barnets id på `GET /doing/assignments/my`, `/doing/blockoutDates/my`, `/doing/schedulingPreferences/my`, `/doing/tasks` (bare oppgaver tildelt barnet), eller `/doing/tasks/cards/my`. `401` når den som kaller ikke kan handle for den personen.
- **Endringer**: godta eller avslå et oppdrag, lagre eller slette blokkeringsdatoer og planleggingspreferanser (send barnets `personId`), og `POST /doing/tasks/:id/complete` på et kort tildelt barnet.

Tilkoblede apper og API-nøkler handler bare for sin eier, så de avvises for et barn.

## Tildelinger

Basissti: `/doing/assignments`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/my` | JWT | — | Hent tildelinger for den innloggede brukeren |
| GET | `/my/upcoming` | JWT | — | Opptil 20 av den innloggede brukerens tildelinger på planer fra og med i går (planer som er foreløpig planlagt, eller `prepared`, hoppes over), tidligste først: `{ assignmentId, status, positionName, planId, planName, serviceDate }`. Brukes av tjenesteforhåndsvisningen på hjemmesiden for medlemmer |
| GET | `/my/calendar` | JWT | — | Innloggingsdata for den innloggede brukerens personlige tjenestekalender: `{ churchId, personId, token }`. Send alle tre som querystring til `GET /public/calendar` for å lage en abonnementslenke. 400 når innloggingen ikke har en koblet person |
| GET | `/monthCounts?date=` | JWT | — | Antall ikke-avslåtte tildelinger hver person har på planer i kalendermåneden for `date` (standard er inneværende måned): `[{ personId, count }]` |
| GET | `/picker/:positionId` | JWT | Plan edit | Kontekst for å velge en frivillig til en posisjon, som dekker medlemmene i posisjonens gruppe: `{ lastServed: [{ personId, serviceDate }], sameDay: [{ personId, planId, planName, positionName }] }`. `lastServed` er når hver sist tjente før denne planens dato; `sameDay` er hva de ellers tjener den dagen. Begge er tomme når posisjonen ikke har en gruppe, eller planen ikke har en dato |
| GET | `/public/calendar?churchId=&personId=&token=` | Public | — | iCalendar-strøm (`text/calendar`) med en persons Accepted-tildelinger på publiserte planer datert fra 60 dager tilbake (opptil 500). Én hendelse per gudstjenestetid som gjelder for posisjonens team, ellers per tid av typen `service`; en plan uten brukbare tider blir en heldagshendelse. `token` fra `GET /my/calendar` er legitimasjonen og må samsvare med kirken og personen (ellers 401) |
| GET | `/public/respond?token=` | Public | — | HTML-bekreftelsesside bak lenkene Godta og Avslå i e-poster om tjenesteforespørsler. Viser en bekreftelsesknapp (og, ved avslag, et valgfritt begrunnelsesfelt); ingenting endres før skjemaet sendes. Det signerte, utløpende `token`et er legitimasjonen: 400 når det er ugyldig eller utløpt, eller når forespørselen har endret seg siden (annen person, posisjon, plan eller dato, eller planen er tilbake i utkast); 404 når tildelingen ikke lenger finnes |
| GET | `/:id` | JWT | — | Hent en tildeling etter ID |
| GET | `/plan/ids?planIds=` | JWT | — | Hent tildelinger for flere planer etter kommaseparerte plan-ID-er |
| GET | `/plan/:planId` | JWT | — | Hent alle tildelinger for en plan |
| POST | `/` | JWT | Plan edit | Opprett eller oppdater tildelinger (setter status til "Unconfirmed" som standard) |
| POST | `/accept/:id` | JWT | — | Godta et oppdrag (må være den tildelte personen eller [deres forelder](#acting-for-a-child)) |
| POST | `/decline/:id` | JWT | — | Avslå et oppdrag (må være den tildelte personen eller [deres forelder](#acting-for-a-child)) |
| POST | `/my/calendar/reset` | JWT | — | Utsted en ny kalendertoken for den innloggede brukeren, som gjør at alle lenker utstedt tidligere slutter å fungere. Returnerer `{ churchId, personId, token }` |
| POST | `/public/respond?token=` | Public | — | Bruk svaret tokenet bærer: setter tildelingen til Accepted eller Declined, varsler tjenestens ledere, og ved avslag lagres det valgfrie skjemafeltet `reason` (opptil 255 tegn), og posisjonen fylles med en erstatter når planen har `autoReplaceOnDecline`. Returnerer en HTML-side; samme tokenregler og feil som for GET |
| POST | `/signup` | JWT | — | Selvpåmelding til en posisjon. Body: `{ positionId }`. Posisjonen må tillate selvpåmelding og ha plass; oppretter en Accepted-tildeling. Avvises med "Signup deadline has passed" når planens påmeldingsfrist (telt tilbake fra første gudstjenestetid, som ovenfor) har passert |
| DELETE | `/signup/:id` | JWT | — | Fjern din egen selvpåmelding. Avvises med "Removal deadline has passed" etter planens påmeldingsfrist |
| DELETE | `/:id` | JWT | Plan edit | Slett en tildeling |

### Eksempel: Godta en tildeling

```
POST /doing/assignments/accept/assign-123
Authorization: Bearer <token>
```

```json
{
  "id": "assign-123",
  "personId": "person-456",
  "positionId": "pos-789",
  "planId": "plan-abc",
  "status": "Accepted"
}
```

## Blokkeringsdatoer

Basissti: `/doing/blockoutDates`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Hent en blokkeringsdato etter ID |
| GET | `/ids?ids=` | JWT | — | Hent flere blokkeringsdatoer etter kommaseparerte ID-er |
| GET | `/my` | JWT | — | Hent blokkeringsdatoer for den innloggede brukeren |
| GET | `/upcoming` | JWT | — | Hent alle kommende blokkeringsdatoer for kirken |
| POST | `/` | JWT | Plans.Edit, own record, or [own child's](#acting-for-a-child) | Opprett eller oppdater blokkeringsdatoer (setter personId til innlogget bruker hvis den ikke er oppgitt) |
| DELETE | `/:id` | JWT | Plans.Edit, own record, or [own child's](#acting-for-a-child) | Slett en blokkeringsdato |

## Planleggingspreferanser

Basissti: `/doing/schedulingPreferences`

Én post per person, som leses av automatisk utfylling av planer: `maxPerMonth` (personer som har nådd grensen sin for planens kalendermåned hoppes over), `preferredTimes` (kommaseparerte navn på gudstjenestetider eller klokkeslett, for eksempel `9:00`; en person hvis preferanser ikke samsvarer med noen av planens tider, velges etter de andre), og `householdScheduling` (`none`, `together` eller `apart`: om automatisk utfylling skal planlegge personen på samme dag som andre i husstanden).

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/my` | JWT | — | Hent den innloggede brukerens planleggingspreferanse |
| GET | `/people?ids=` | JWT | — | Hent preferansene til flere personer etter kommaseparerte person-ID-er (`[]` uten `ids`) |
| GET | `/:id` | JWT | — | Hent en planleggingspreferanse etter ID |
| POST | `/` | JWT | Plans.Edit, own record, or [own child's](#acting-for-a-child) | Opprett eller oppdater planleggingspreferanser (batch). `personId` settes til den innloggede brukeren som standard. En person har én post, så lagring oppdaterer den eksisterende |
| DELETE | `/:id` | JWT | Plans.Edit or own record | Slett en planleggingspreferanse |

## Oppgaver {#tasks}

Basissti: `/doing/tasks`

En oppgave med en `workflowId` er et arbeidsflytkort (se [Arbeidsflyter](#workflows)). Kort legges til manuelt med `/addToWorkflow` og endres med korthandlingene `/bulk/...` og `/:id/...` nedenfor. Korthandlingene fra `/:id/moveStep` til `/:id/snooze` returnerer det oppdaterte kortet, 404 når kortet ikke finnes, og 401 når innringeren ikke har lov til å redigere det.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Hent åpne oppgaver for den innloggede brukeren |
| GET | `/:id` | JWT | Can view the task: Tasks.View, or its subject, creator, or assignee (creator and assignee can be one of the caller's groups) | Hent en oppgave etter ID |
| GET | `/:id/contact` | JWT | Can view the card | Kontaktinfo for personen et arbeidsflytkort gjelder: `{ personId, displayName, mobilePhone, email }`. Lar en tilordnet innringer uten tilgang til personer nå personen |
| GET | `/open` | JWT | Tasks.View | Alle åpne oppgaver i kirken som ikke er et arbeidsflytkort, etter `taskNumber` |
| GET | `/closed` | JWT | — | Hent lukkede oppgaver for den innloggede brukeren |
| GET | `/timeline?taskIds=` | JWT | — | Hent tidslinjedata for oppgaver etter kommaseparerte oppgave-ID-er |
| GET | `/directoryUpdate/:personId` | JWT | Tasks.View or own record | Hent oppgave for katalogoppdatering for en person |
| GET | `/person/:personId` | JWT | Tasks.View | Alle oppgaver og arbeidsflytkort om en person, åpne og lukkede, nyeste først |
| GET | `/cards/my` | JWT | — | Åpne arbeidsflytkort tilordnet den innloggede brukeren, sortert etter `dueDate` |
| GET | `/board/:workflowId` | JWT | Tasks.View | Alt en arbeidsflyttavle trenger i ett kall: `{ workflow, steps, cards, routes, actions }`. `steps` er i `sort`-rekkefølge, `cards` er arbeidsflytens åpne kort (etter `sort`, deretter `taskNumber`), og `routes` og `actions` er alle steg-ruter og steghandlinger i arbeidsflyten |
| POST | `/` | JWT | Tasks.Edit, or any caller linked to a person for `?type=directoryUpdate` and `?type=accountDeletion` | Opprett eller oppdater oppgaver. Legg til `?type=directoryUpdate` for å håndtere oppgaver for katalogoppdatering (laster automatisk opp bilder). Uten Tasks.Edit kan en `directoryUpdate`-forespørsel bare opprette en oppgave (en `id` gir 401), om innringeren selv eller et husstandsmedlem med rollen Child når innringeren er den husstandens Head eller Spouse (ellers 401; en registrert fødselsdato må ikke vise at barnet er 18 år eller eldre, eller at innringeren er under 18). En `accountDeletion`-forespørsel gjelder alltid innringeren selv. En oppgave med `workflowId` eller `stepId` avvises (400) |
| POST | `/:id/conversation` | JWT | Tasks.Edit or card assignee | Knytt notatsamtalen til et kort. Body: `{ conversationId }`. Den første samtalen som knyttes, vinner; senere kall returnerer kortet uendret |
| POST | `/loadForGroups` | JWT | Tasks.View | Last oppgaver for bestemte grupper. Body: `{ groupIds: [], status: "Open" }` |
| POST | `/:id/accountDeletionDecision` | JWT | People.Edit | Avgjør et medlems forespørsel om sletting av konto (en oppgave med `taskType` `accountDeletion`). Body: `{ outcome, reason? }`, der `outcome` er `approved` eller `rejected`. Godkjenning anonymiserer personen og fjerner innloggingen; avslag krever en `reason` på minst 10 tegn. Uansett lukkes oppgaven og den som ba om sletting får beskjed. 404 når oppgaven ikke er en slettingsforespørsel; 400 når den allerede er lukket eller body er ugyldig |
| POST | `/addToWorkflow` | JWT | Tasks.Edit | Legg ett emne til en arbeidsflyt som et kort. Body: `{ workflowId, stepId?, associatedWith: { type, id, label } }` (`type` er standard `person`). Kortet starter på `stepId`, eller arbeidsflytens første steg, og stegets handlinger og `onEnter`-ruter kjøres. Et emne som allerede har et åpent kort i arbeidsflyten, får det kortet tilbake i stedet for et nytt. Returnerer kortet (`{}` når arbeidsflyten ikke har noen steg); 400 for en bekreftelsesarbeidsflyt for tjenesteoppdrag, hvis kort utstedes fra en plan |
| POST | `/bulkAddToWorkflow` | JWT | Tasks.Edit | Legg flere personer til en arbeidsflyt. Body: `{ workflowId, stepId?, people: [{ id, label }] }`. Personer som allerede har et åpent kort i arbeidsflyten, hoppes over. Returnerer kortene som ble opprettet; 400 for en bekreftelsesarbeidsflyt for tjenesteoppdrag |
| POST | `/bulk/moveStep` | JWT | Tasks.Edit or card assignee | Flytt flere kort til et steg, slik `/:id/moveStep` gjør. Body: `{ ids, stepId }`. Returnerer `{ updated, skipped }` (lister med id-er); et kort hoppes over når det mangler, innringeren ikke kan redigere det, eller `stepId` ikke finnes i arbeidsflyten |
| POST | `/bulk/complete` | JWT | Tasks.Edit or card assignee | Fullfør flere kort uten utfallsrute, slik `/:id/complete` gjør. Body: `{ ids }`. Returnerer `{ updated, skipped }` |
| POST | `/bulk/reassign` | JWT | Tasks.Edit or card assignee | Tildel flere kort på nytt. Body: `{ ids, assignedToType, assignedToId, assignedToLabel }`. Returnerer `{ updated, skipped }` |
| POST | `/bulk/snooze` | JWT | Tasks.Edit or card assignee | Utsett flere kort. Body: `{ ids, days }` eller `{ ids, until }`, som for `/:id/snooze`. Returnerer `{ updated, skipped }`; ved en ugyldig utsettelse kommer alle id-er tilbake i `skipped` |
| POST | `/:id/moveStep` | JWT | Tasks.Edit or card assignee | Flytt et kort til et annet steg i arbeidsflyten. Body: `{ stepId }` (400 når steget ikke finnes i kortets arbeidsflyt). Dette er en manuell flytting: stegets handlinger og `onEnter`-ruter kjøres ikke, men stegets frist og, for et ikke-tildelt kort, dets standard ansvarlige gjelder fortsatt |
| POST | `/:id/skip` | JWT | Tasks.Edit or card assignee | Flytt et kort manuelt til neste steg i `sort`-rekkefølge. Kortet returneres uendret når det ikke finnes et neste steg |
| POST | `/:id/sendBack` | JWT | Tasks.Edit or card assignee | Flytt et kort manuelt til forrige steg. Kortet returneres uendret når det ikke finnes et forrige steg |
| POST | `/:id/complete` | JWT | Tasks.Edit, card assignee, or [their parent](#acting-for-a-child) | Fullfør kortets nåværende steg. Body: `{ routeId? }`. Med id-en til en rute på kortets nåværende steg, følger kortet den: til rutens `targetStepId` (og kjører det stegets handlinger og `onEnter`-ruter), eller, for en `targetWorkflowId`, lukkes kortet og et nytt kort for samme emne starter i den arbeidsflyten. Uten rute, eller med en rute uten mål, lukkes kortet. Et kort for bekreftelse av tjenesteoppdrag lukkes ikke på denne måten: det forblir åpent, utsatt til svarfristen, til frivillige svarer |
| POST | `/:id/remove` | JWT | Tasks.Edit or card assignee | Lukk et kort uten å kjøre ruter eller handlinger, og før `Removed` i historikken. Bruk dette for å fjerne et kort fra en tavle; `DELETE /:id` avviser arbeidsflytkort |
| POST | `/:id/reassign` | JWT | Tasks.Edit or card assignee | Tildel kortet på nytt. Body: `{ assignedToType, assignedToId, assignedToLabel }`. Endringen føres i kortets historikk, og en nytildelt person får beskjed med mindre de tildelte kortet til seg selv |
| POST | `/:id/pin` | JWT | Tasks.Edit or card assignee | Fest eller løsne et korts tildeling. Body: `{ pinned }` (standard true). Mens den er festet, brukes ikke stegets standard ansvarlige når kortet går inn i steget |
| POST | `/:id/snooze` | JWT | Tasks.Edit or card assignee | Utsett et kort. Body: `{ days }` (et positivt tall) eller `{ until }` (et fremtidig dato-tid, brukes når begge er sendt); ellers 400 `Invalid snooze date`. Setter `snoozedUntil`, og den tildelte personen får beskjed når utsettelsen er over |
| DELETE | `/:id` | JWT | Tasks.Edit | Slett en vanlig oppgave permanent (404 hvis den ikke finnes). Arbeidsflytkort og forespørsler om sletting av konto avvises med 400: lukk et kort med `POST /:id/remove`, og avgjør en slettingsforespørsel med `POST /:id/accountDeletionDecision` |

## Arbeidsflyter {#workflows}

Basissti: `/doing/workflows`

Arbeidsflyter erstattet de tidligere automatiseringene: endepunktene `/doing/automations` og `/doing/actions` finnes ikke lenger, og en planlagt automatisering er nå en `schedule`-arbeidsflytutløser. Delene henger sammen slik:

- En **arbeidsflyt** er en tavle med ordnede **steg** (kolonnene sine). Arbeidsflyter kan legges under en **arbeidsflytkategori**.
- Et **kort** er en oppgave med en `workflowId` og en `stepId`, om ett emne (vanligvis en person, i `associatedWithType` og `associatedWithId`). Kort legges til og flyttes med kortHandlingene under [Oppgaver](#tasks); `POST /doing/tasks` avviser dem.
- Et steg har **steghandlinger**, som kjøres i `sort`-rekkefølge når et kort går inn i steget (sende en e-post eller SMS, vente noen dager, legge personen til i en gruppe, opprette en oppgave, kalle en webhook, og så videre), og **steg-ruter**, som avgjør hvor kortet går videre. `onEnter`-ruter flytter det automatisk, alltid eller når personen samsvarer med rutens betingelser. `onComplete`-ruter er utfallene en innringer velger når kortet fullføres; én fører til et annet steg, til en annen arbeidsflyt, eller lukker kortet.
- **Arbeidsflytutløsere** legger til kort automatisk. En `event`-utløser utløses av aktivitet andre steder i API-et (en person opprettes, en gave, en skjemainnsending, et gruppemedlemskap, og andre) og filtrerer den med et betingelsestre lagret på utløseren. En `schedule`-utløser evalueres kort etter midnatt i kirkens tidssone og legger til hver person som samsvarer med sine **betingelser**, som er gruppert med OG/ELLER etter **konjunksjoner**. `personMatch`-steg-ruter bruker de samme betingelsene og konjunksjonene.
- Hver gang en utløser legger til et kort, registreres en **kjøring** (`pending`, `success`, `failed` eller `paused`). Et mislykket forsøk gjentas automatisk, opptil 6 forsøk til sammen, og kjøringer kan gjentas, settes på pause og gjenopptas manuelt.

En arbeidsflyt der `workflowType` er `assignmentConfirmation`, er en bekreftelsesarbeidsflyt for tjenesteoppdrag. Kortene utstedes fra en plan, ett per tildeling (`POST /doing/plans/:id/issueRequests`), og de lukkes når frivillige godtar eller avslår, forespørselen endres eller trekkes tilbake, eller svarfristen passerer.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Tasks.View | List alle arbeidsflyter for kirken, etter `sort` og deretter navn |
| GET | `/:id` | JWT | Tasks.View | Hent en arbeidsflyt etter ID |
| GET | `/:id/report` | JWT | Tasks.View | Tavlerapport: `{ stepCounts, overdue, throughput }`. `stepCounts` er åpne kort per steg (`[{ stepId, count }]`), `overdue` er de åpne kortene som er forbi `dueDate` og ikke utsatt (tidligste frist først), og `throughput` er kort lukket per dag de siste 30 dagene (`[{ day, count }]`) |
| GET | `/templates` | JWT | Tasks.Admin | Startmaler for nye arbeidsflyter: `[{ key, name, description, workflowType?, steps }]` |
| POST | `/` | JWT | Tasks.Admin | Opprett eller oppdater arbeidsflyter (batch). Felt: `name`, `categoryId`, `active`, `sort`, `workflowType`. `workflowType` må være tom eller `assignmentConfirmation`, og kan ikke endres når arbeidsflyten først finnes (400) |
| POST | `/fromTemplate` | JWT | Tasks.Admin | Opprett en arbeidsflyt fra en startmal, med malens steg, steghandlinger og ruter. Body: `{ templateKey, name? }`. 404 for en ukjent nøkkel. Malen `assignmentConfirmation` sender SMS, så den krever også Texting.Send (401) |
| POST | `/:id/duplicate` | JWT | Tasks.Admin | Kopier en arbeidsflyt, med navnet på originalen pluss `(copy)`, med dens steg og steghandlinger. Steg-ruter og deres betingelser kopieres bare for en bekreftelsesarbeidsflyt for tjenesteoppdrag; utløsere og kort kopieres aldri. Returnerer den nye arbeidsflyten; 404 hvis kilden ikke finnes, og 401 når kalleren mangler tillatelsen for en av dens [steghandlinger](#workflow-step-actions) |
| DELETE | `/:id` | JWT | Tasks.Admin | Slett en arbeidsflyt med dens utløsere, steg, steghandlinger og steg-ruter. Dens åpne kort lukkes, de slettes ikke |

## Arbeidsflytkategorier

Basissti: `/doing/workflowCategories`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Tasks.View | List arbeidsflytkategorier, etter `sort` og deretter navn |
| GET | `/:id` | JWT | Tasks.View | Hent en arbeidsflytkategori etter ID |
| POST | `/` | JWT | Tasks.Admin | Opprett eller oppdater arbeidsflytkategorier (batch). Felt: `name`, `sort` |
| DELETE | `/:id` | JWT | Tasks.Admin | Slett en arbeidsflytkategori. Arbeidsflyter som refererer til den, blir stående som de er |

## Arbeidsflytsteg

Basissti: `/doing/workflowSteps`

Et steg tilhører en arbeidsflyt (`workflowId`) og har et `name`, en `sort`, valgfrie `instructions`, en standard ansvarlig (`defaultAssignToType`, `defaultAssignToId`, `defaultAssignToLabel`) som gis til et ikke-tildelt kort som går inn i steget, og `expectedResponseDays`, som setter kortets frist når det kommer inn.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/workflow/:workflowId` | JWT | Tasks.View | List en arbeidsflyts steg i `sort`-rekkefølge |
| GET | `/:id` | JWT | Tasks.View | Hent et steg etter ID |
| POST | `/` | JWT | Tasks.Admin | Opprett eller oppdater steg (batch) |
| DELETE | `/:id` | JWT | Tasks.Admin | Slett et steg og dets steghandlinger. Åpne kort på steget flyttes til arbeidsflytens første gjenværende steg, eller lukkes når det ikke finnes noe steg igjen; bekreftelseskort for tjenesteoppdrag på steget lukkes |

## Arbeidsflytsteg-ruter

Basissti: `/doing/workflowStepRoutes`

En rute tilhører et steg (`stepId`, med sin `workflowId`) og har en `trigger` (`onEnter` eller `onComplete`), en `kind` (`always`, `personMatch` eller `outcome`), en `label` og en `sort`. Målet er `targetStepId` for å flytte innenfor arbeidsflyten, `targetWorkflowId` (bare `onComplete`) for å overlevere emnet til en annen arbeidsflyt, eller ingen av dem for å lukke kortet. Når et kort går inn i et steg, sjekkes stegets `onEnter`-ruter i `sort`-rekkefølge, og den første som samsvarer, følges.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/step/:stepId` | JWT | Tasks.View | List et steg sine ruter i `sort`-rekkefølge |
| GET | `/workflow/:workflowId` | JWT | Tasks.View | List alle ruter i en arbeidsflyt |
| POST | `/` | JWT | Tasks.Admin | Opprett eller oppdater ruter (batch). Når en `personMatch`-rute lagres, opprettes også dens rotkonjunksjon (`groupType` `and`) hvis den ikke har en, klar for betingelser |
| DELETE | `/:id` | JWT | Tasks.Admin | Slett en rute med dens betingelser og konjunksjoner |

## Arbeidsflytsteghandlinger {#workflow-step-actions}

Basissti: `/doing/workflowStepActions`

En handling tilhører et steg (`stepId`) og har en `sort`, en `actionType` og `config`, en JSON-streng med nøkler som avhenger av typen:

- `delay`: `days`. Parkerer kortet; stegets gjenværende handlinger kjøres når ventetiden er over.
- `addNote`: `note`.
- `sendEmail`: `templateId`, `subject`. `sendText`: `message`. Begge går til kortets person.
- `addToGroup`, `removeFromGroup`, `recordAttendance`: `groupId`, `groupLabel`.
- `addToWorkflow`: `workflowId`, `stepId`, `workflowLabel`.
- `setField`: `field`, `value`, `fieldLabel`.
- `createTask`: `title`, `description`, `dueDays`, `assignedToType`, `assignedToId`, `assignedToLabel`.
- `notifyPerson`: `personId`, `personLabel`, `message`.
- `webhook`: `url`. Sender `{ cardId, workflowId, stepId, personId, personName }` som JSON.
- `sendAssignmentRequest` (bare bekreftelsesarbeidsflyter for tjenesteoppdrag): `channel` (`email` eller `sms`), `message`.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/step/:stepId` | JWT | Tasks.View | List et steg sine handlinger i `sort`-rekkefølge |
| GET | `/workflow/:workflowId` | JWT | Tasks.View | List handlingene for hvert steg i en arbeidsflyt |
| POST | `/` | JWT | Tasks.Admin | Opprett eller oppdater steghandlinger (batch). 404 når en handlings `stepId` ikke finnes; 400 når `config` ikke er gyldig JSON. `sendAssignmentRequest` godtas bare i en bekreftelsesarbeidsflyt for tjenesteoppdrag, krever en `channel` på `email` eller `sms` (400), og med `sms` krever den også Texting.Send (401). Disse arbeidsflytene avviser `sendEmail`, `sendText` og `addToWorkflow` (400) |
| DELETE | `/:id` | JWT | Tasks.Admin | Slett en steghandling |

## Arbeidsflytutløsere

Basissti: `/doing/workflowTriggers`

En utløser har et `name`, en `triggerKind` (`event`, standard, eller `schedule`), `workflowId` den legger kort til i, og et valgfritt `stepId` å starte på (ellers arbeidsflytens første steg). En `event`-utløser har også en `eventType` og `conditions`, en JSON-streng som holder et filtertre: gruppenoder, `{ type: "group", conjunction, children }` med en `conjunction` på `AND` eller `OR`, og betingelsesnoder, `{ type: "condition", field, operator, value }`, der `operator` er en av `=`, `!=`, `contains`, `>`, `<`, `>=`, `<=`, `in` eller `notIn`. `GET /fields` lister hendelsestypene og feltene hver av dem tilbyr. En `schedule`-utløser har `recurs` (`daily`, `weekly`, `monthly` eller `yearly`), som begrenser hver person til ett kort fra utløseren per periode, eller bare ett kort noensinne når feltet er tomt; betingelsene er [Betingelser](#conditions) gruppert etter [Konjunksjoner](#conjunctions). Med `oncePerSubject` (standard true) legges et emne som noensinne har hatt et kort i arbeidsflyten, ikke til igjen; `allowRepeatAfterClose` (standard false) begrenser det til emner med et åpent kort. `active` er standard true.

En kjøring er `{ id, triggerId, workflowId, subjectType, subjectId, subjectLabel, eventType, status, attemptCount, nextAttemptAt, lastError, dateCreated, dateCompleted }`, der `eventType` er hendelsen som startet den, `schedule` eller `runNow`.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Tasks.View | List alle utløsere for kirken, etter navn |
| GET | `/workflow/:workflowId` | JWT | Tasks.View | List utløserne som legger kort til en arbeidsflyt |
| GET | `/fields` | JWT | Tasks.View | Hendelsestypene en `event`-utløser kan bruke, og feltene betingelsene kan teste: `[{ eventType, label, recordType, fields: [{ key, label, type, options?, optionsSource? }] }]` |
| GET | `/:id/executions` | JWT | Tasks.View | En utløsers 100 nyeste kjøringer, nyeste først |
| GET | `/executions/workflow/:workflowId` | JWT | Tasks.View | En arbeidsflyts 200 nyeste kjøringer, nyeste først |
| GET | `/check` | Internal | — | Kjør alle aktive `schedule`-utløsere nå, for alle kirker. En server-til-server-reserve for den planlagte timeren, beskyttet av headeren for den interne API-nøkkelen (401 uten den). Returnerer `{ success: true }` |
| POST | `/` | JWT | Tasks.Admin | Opprett eller oppdater utløsere (batch). Å legge til en utløser for en `donation.`- eller `subscription.`-hendelse, eller å peke en av dem mot en annen arbeidsflyt, krever også Donations.View (401 uten den). Når en `schedule`-utløser lagres, opprettes også dens rotkonjunksjon (`groupType` `and`) hvis den ikke har en |
| POST | `/:id/runNow` | JWT | Tasks.Admin | Bruk en utløser på alle som samsvarer med den akkurat nå. En `schedule`-utløser kjører sine betingelser med de vanlige reglene for én gang per periode og én gang per person. En `event`-utløser støttes for `person.created` og `person.updated` (alle som samsvarer med betingelsene) og for `group.member.added` og `list.member.added` (nåværende medlemmer av gruppen eller listen som er nevnt i betingelsene), og hopper over alle som noensinne har hatt et kort i arbeidsflyten. Returnerer `{ created, skipped }`; 400 med `{ error }` for andre hendelsestyper eller en manglende gruppe- eller listebetingelse; 404 hvis den ikke finnes |
| POST | `/:id/pauseAll` | JWT | Tasks.Admin | Deaktiver en utløser og sett dens ventende kjøringer på pause. Returnerer utløseren; 404 hvis den ikke finnes |
| POST | `/:id/resumeAll` | JWT | Tasks.Admin | Aktiver en utløser igjen og sett dens pausede kjøringer tilbake til ventende, forfalt med en gang. Returnerer utløseren; 404 hvis den ikke finnes |
| POST | `/executions/:id/retry` | JWT | Tasks.Admin | Prøv en kjøring på nytt nå, og returner den med sin nye status. 404 hvis den ikke finnes; 400 når den allerede er vellykket, eller utløseren er slettet |
| POST | `/executions/:id/pause` | JWT | Tasks.Admin | Sett en ventende kjøring på pause, slik at den ikke prøves på nytt. 404 hvis den ikke finnes; 400 når den ikke er ventende |
| POST | `/executions/:id/resume` | JWT | Tasks.Admin | Sett en pauset kjøring tilbake til ventende, forfalt med en gang. 404 hvis den ikke finnes; 400 når den ikke er pauset |
| DELETE | `/:id` | JWT | Tasks.Admin | Slett en utløser med dens betingelser og konjunksjoner |

## Betingelser {#conditions}

Basissti: `/doing/conditions`

En betingelse er én test i betingelsestreet til en `schedule`-arbeidsflytutløser eller en `personMatch`-steg-rute. Den tilhører en konjunksjon (`conjunctionId`) og har et `field`, `fieldData`, `operator`, `value` og `label`. `field` er `today` (en test på kirkens gjeldende dato; `fieldData`, en JSON-streng, kan sette `datePart` til `dayOfMonth`, `dayOfWeek` eller `month`), `giving` (regelmessige givere som har sluttet; `fieldData` setter `regularWeeks`, `minWeeks` og `lapsedWeeks`), eller et personfelt som membership-modulen matcher, der `value` kan være et relativt token, for eksempel `{currentMonth}`. Å lagre eller slette en betingelse der `field` er `giving`, krever Donations.View i tillegg til Tasks.Admin.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Tasks.View | Hent en betingelse etter ID |
| GET | `/trigger/:id` | JWT | Tasks.View | Hent alle betingelser for en arbeidsflytutløser |
| GET | `/stepRoute/:id` | JWT | Tasks.View | Hent alle betingelser for en steg-rute |
| POST | `/` | JWT | Tasks.Admin, plus Donations.View for a `giving` condition | Opprett eller oppdater betingelser |
| DELETE | `/:id` | JWT | Tasks.Admin, plus Donations.View for a `giving` condition | Slett en betingelse |

## Konjunksjoner {#conjunctions}

Basissti: `/doing/conjunctions`

Konjunksjoner grupperer betingelser i et tre. Hver tilhører nøyaktig én eier, en arbeidsflytutløser (`triggerId`) eller en steg-rute (`stepRouteId`), og kan ligge under en annen konjunksjon (`parentId`; roten har ingen). En `groupType` på `OR` samsvarer med personer som oppfyller noen av dens betingelser eller undergrupper; alle andre verdier krever at alle oppfylles.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Tasks.View | Hent en konjunksjon etter ID |
| GET | `/trigger/:id` | JWT | Tasks.View | Hent alle konjunksjoner for en arbeidsflytutløser |
| GET | `/stepRoute/:id` | JWT | Tasks.View | Hent alle konjunksjoner for en steg-rute |
| POST | `/` | JWT | Tasks.Admin | Opprett eller oppdater konjunksjoner |
| DELETE | `/:id` | JWT | Tasks.Admin | Slett en konjunksjon |

## Autentiseringer for innholdsleverandører

Basissti: `/doing/contentProviderAuths`

Administrerer OAuth-autentiseringsposter for eksterne innholdsleverandører (f.eks. integrasjoner med presentasjonsprogramvare).

`accessToken` og `refreshToken` krypteres i hvile med `EncryptionHelper` og dekrypteres ved lesing. API-et returnerer `accessToken` som et vanlig token og utelater `refreshToken` fra alle svar; klienter fornyer gjennom `POST /refresh`. Poster som er lagret før kryptering, inneholder klartekst (som aldri inneholder `|`); de leses som de er, og krypteres neste gang de lagres.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | List alle autentiseringer for innholdsleverandører |
| GET | `/:id` | JWT | Plans.Edit | Hent en autentisering for innholdsleverandør etter ID |
| GET | `/ids?ids=` | JWT | Plans.Edit | Hent flere autentiseringer for innholdsleverandører etter kommaseparerte ID-er |
| GET | `/ministry/:ministryId` | JWT | Plans.Edit | Hent alle autentiseringer for innholdsleverandører for en tjeneste |
| GET | `/ministry/:ministryId/:providerId` | JWT | Plans.Edit | Hent autentiseringspost for en bestemt tjeneste og leverandør |
| GET | `/church` | JWT | Plans.Edit | List tilkoblingene på kirkenivå, postene uten `ministryId` |
| GET | `/church/:providerId` | JWT | Plans.Edit | Hent tilkoblingen på kirkenivå for en leverandør |
| POST | `/` | JWT | Plans.Edit | Opprett eller oppdater autentiseringer for innholdsleverandører |
| POST | `/church/:providerId` | JWT | Plans.Edit | Opprett eller erstatt tilkoblingen på kirkenivå for en leverandør. Body: `{ accessToken, refreshToken?, tokenType?, expiresAt?, scope? }`. `accessToken` er påkrevd (400); et utelatt `refreshToken` beholder det lagrede, og `tokenType` er standard `Bearer` |
| POST | `/exchange` | JWT | Plans.Edit | Fullfør en leverandørs OAuth-innlogging (PKCE) på serveren og lagre tokenene. Body: `{ providerId, code, codeVerifier, redirectUri, ministryId? }`. Lagrer i tjenestens tilkobling når `ministryId` sendes, ellers i tilkoblingen på kirkenivå, og erstatter det som var lagret. 400 når en parameter mangler, leverandøren ikke støtter kodeutveksling, eller utvekslingen mislykkes |
| POST | `/refresh` | JWT | Plans.Edit | Returner en tilkobling med et brukbart tilgangstoken, og forny det først hvis det er utløpt. Body: `{ providerId, ministryId? }`. Klienter fornyer gjennom denne ruten fordi svar fra denne kontrolleren utelater `refreshToken`. 404 `Not linked` når det ikke finnes noen tilkobling; 400 når den ikke kan fornyes |
| DELETE | `/:id` | JWT | Plans.Edit | Slett en autentisering for innholdsleverandør |

## Leverandørproxy

Basissti: `/doing/providerProxy`

Videresender forespørsler til eksterne innholdsleverandører (f.eks. ProPresenter, EasyWorship). Håndterer fornying av tokener automatisk når de utløper.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| POST | `/browse` | JWT | Plans.Edit | Bla i filer hos innholdsleverandøren. Body: `{ ministryId, providerId, path }` |
| POST | `/getPresentations` | JWT | Plans.Edit | Hent presentasjoner fra en innholdsleverandør. Body: `{ ministryId, providerId, path }` |
| POST | `/getPlaylist` | JWT | Plans.Edit | Hent en spilleliste fra en innholdsleverandør. Body: `{ ministryId, providerId, path, resolution }` |
| POST | `/getInstructions` | JWT | Plans.Edit | Hent instruksjoner for et innholdselement. Body: `{ ministryId, providerId, path }` |
| POST | `/getExpandedInstructions` | JWT | Plans.Edit | Hent utvidede instruksjoner for et innholdselement. Body: `{ ministryId, providerId, path }` |

## Skjermer

Basissti: `/doing/screens`

Skjermer for skilting er kirkens enheter registrert i FreePlay-appen. En skjerm spiller planen til skjermgruppen den er tilordnet (enhetens `contentType` er `freeplayScreen`, og `contentId` er skjermgruppe-ID-en). De to enhetsrutene kalles av skjermen selv, og autentiserer med enhetens hemmelighet i headeren `x-device-secret`.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | List kirkens FreePlay-enheter: `{ id, deviceId, label, deviceInfo, registrationDate, lastActiveDate, contentType, contentId, screenGroupId, screenGroupName, status }`. `screenGroupId` og `screenGroupName` settes for en enhet tilordnet en skjermgruppe; `status` er dens siste rapport til `POST /status/:deviceId` |
| GET | `/timeZone` | JWT | Plans.Edit | `{ timeZone }`: sonen tidsplanoppføringer leses i (kirkens, ellers campusens, ellers `America/New_York`) |
| GET | `/manifest/:deviceId` | Public | — | Avspillingsmanifestet en skjerm laster ned: `{ timeZone, screenGroupName, generatedAt, rev, validUntil, fallbackTitle, fallback, occurrences }`. `occurrences` er skjermgruppens plan for de neste 7 dagene med overlapp løst (`[{ id, title, start, end, endBehavior, items }]`), `fallback` er elementene i gruppens standardspilleliste, og `rev` er en hash av innholdet for endringsdeteksjon. Hvert element har `cacheKey`, `title`, `mediaType`, `seconds`, `loopVideo`, `url`, valgfrie forespørselsheadere `headers`, og `resolve` (`url`, eller `lan` for medier skjermen finner på sitt lokale nettverk). Krever headeren `x-device-secret` (401); 404 når enheten ikke er tilordnet en skjermgruppe, eller gruppen er borte |
| POST | `/status/:deviceId` | Public | — | Rapporter en skjermstatus. JSON-body lagres som enhetens `status`, og `lastActiveDate` oppdateres. Krever headeren `x-device-secret` (401) |

## Skjermklarhet {#screen-readiness}

Basisbane: `/doing/screenReadiness`

Innstillinger for den valgfrie lørdagse e-posten som lister skjermer som ikke er klare til søndag.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------------|-------------|-------------|
| GET | `/` | JWT | Plans.Edit | `{ enabled, personIds, people }`. `people` lister hvem som kan velges, som `[{ id, displayName }]`: alle med Plans.Edit, kirkeadministratorer og innringeren |
| POST | `/` | JWT | Plans.Edit | Lagre innstillingene. Body: `{ enabled, personIds }`. Id-er som ikke finnes i `people`, fjernes. Returnerer de lagrede `{ enabled, personIds }`; `400` når `enabled` er true og ingen er igjen |

## Skjermgrupper

Basissti: `/doing/screenGroups`

En skjermgruppe er et sett skjermer som deler én plan. `defaultPlaylistId` peker på gruppens reserveliste, som returneres som `fallback` i skjermmanifestet.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | List skjermgrupper, etter navn |
| GET | `/:id` | JWT | Plans.Edit | Hent en skjermgruppe etter ID |
| POST | `/` | JWT | Plans.Edit | Opprett eller oppdater skjermgrupper (batch). Felt: `name`, `defaultPlaylistId` |
| DELETE | `/:id` | JWT | Plans.Edit | Slett en skjermgruppe og dens tidsplanoppføringer |

## Spillelister

Basissti: `/doing/playlists`

En spilleliste er en navngitt, ordnet liste med medieelementer `items`, hver `{ id, title, mediaType, thumbnail, url, seconds, loopVideo, providerId, providerPath, fileId }` med en `mediaType` på `video`, `image` eller `audio`.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | List spillelister, etter navn |
| GET | `/:id` | JWT | Plans.Edit | Hent en spilleliste etter ID |
| POST | `/` | JWT | Plans.Edit | Opprett eller oppdater spillelister (batch). Felt: `name`, `items`; serveren setter `updatedAt` |
| DELETE | `/:id` | JWT | Plans.Edit | Slett en spilleliste |

## Tidsplanoppføringer

Basissti: `/doing/scheduleEntries`

En tidsplanoppføring legger innhold i kalenderen til en skjermgruppe (`screenGroupId`). `targetType` er `playlist` (`targetId` er en spilleliste-ID), `planType` (`targetId` er en plantype-ID, og skjermen spiller den plantypens gjeldende plan), eller `providerFolder` (`providerId` og `providerPath`). `start` og `end` er klokkeslett i kirkens tidssone, skrevet som `YYYY-MM-DDTHH:mm:ss` uten forskyvning. `recurrenceRule` er en iCalendar-RRULE-streng (en regel som gjentas oftere enn daglig, spilles én gang), og `exceptionDates` lister datoer som skal hoppes over. `endBehavior` er `loop` (standard), `fallback` eller `teacherPaced`; den utgåtte `holdLast` spilles som `teacherPaced`. `enabled` er standard true. Der oppføringer overlapper, spilles den som startet sist.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | List alle tidsplanoppføringer for kirken, etter `start` |
| GET | `/group/:screenGroupId` | JWT | Plans.Edit | List en skjermgruppes tidsplanoppføringer, etter `start` |
| GET | `/:id` | JWT | Plans.Edit | Hent en tidsplanoppføring etter ID |
| POST | `/` | JWT | Plans.Edit | Opprett eller oppdater tidsplanoppføringer (batch) |
| DELETE | `/:id` | JWT | Plans.Edit | Slett en tidsplanoppføring |

## Relaterte sider

- [Medlemskapsendepunkter](./membership.md) — Personer, grupper, roller og tillatelser
- [Oppmøteendepunkter](./attendance.md) — Sporing av gudstjenester og besøk
- [Modulstruktur](../module-structure.md) — Mønstre for kodeorganisering
