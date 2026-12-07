---
title: "Innsjekkinger"
description: "Hvordan innsjekking fungerer på tvers av B1Checkin, B1App og B1 Admin: datamodellen for oppmøte, grupper som rom, kapasitetsgrenser og regler for sikker henting."
---

# Innsjekkinger

<div class="article-intro">

Innsjekking er ett system med tre innganger: B1Checkin-kioskappen for bemannede og selvbetjente stasjoner, selvinnsjekking i B1App-medlemsportalen, og oppmøte på administratorsiden i B1Admin. Alle tre skriver til samme oppmøtemodul i kjerne-Api-et, og klasserombasert ruting styres helt av grupper -- det finnes ingen egen «lokasjons»- eller «rom»-entitet. Et barnesikkerhetslag ligger på toppen: innsjekkingstyper per besøk, kapasitets- og bemanningsforholdsporter på serversiden, alders- og klassetrinnskontroll på kiosken, verifisert henting ved utsjekking, og foreldrevarsling via kirkens SMS-leverandør. Denne siden beskriver datamodellen, innsjekkingsflytene, sikkerhetslaget og utskriftspipelinen for etiketter.

</div>

## Oversikt

```
┌──────────────────────────┐
│ B1Checkin (Expo kiosk)   │──┐         ┌──────────────────────────────────────────────┐
│  oppslag → husstand →    │  │         │ Api                                          │
│  grupper → fullfør/skriv │  │  HTTPS  │  ┌─ membership-modul ──────────────────────┐ │
├──────────────────────────┤  ├───────▶ │  │ personer · husstander · grupper         │ │
│ B1App (selvinnsjekking)  │──┤         │  └─────────────────────────────────────────┘ │
│  /mobile/checkin-skjerm  │  │         │  ┌─ attendance-modul ──────────────────────┐ │
├──────────────────────────┤  │         │  │ kirkesteder → gudstjenester → tider     │ │
│ B1Admin (ansatte)        │──┘         │  │ groupServiceTimes  (romruting)          │ │
│  oppsett · rapporter ·   │            │  │ sessions ← visitSessions → visits       │ │
│  etikettdesigner         │            │  │ labelTemplates                          │ │
└──────────────────────────┘            │  └─────────────────────────────────────────┘ │
                                        └──────────────────────────────────────────────┘

Utskriftsflyt for etiketter (kun kiosk):
POST /attendance/visits/checkin ──▶ { securityCode, streaks }
  └▶ LabelHelper (etikettmaler, eller innebygd HTML-reserve)
       └▶ LabelRenderer → HTML-dokument + innebygde SVG-strekkoder
            └▶ PrintUI: WebView-rendering → ViewShot JPG-opptak
                 └▶ printer-helper native modul → Brother QL / Zebra
```

| Flate | Repo | Stack | Rolle |
|---------|------|-------|------|
| Kiosk | `B1Checkin` | Expo / React Native, expo-router filruting; EAS-bygg for Android, Amazon Fire og iOS; OTA-oppdateringer via `expo-updates` | Bemannet eller selvbetjent stasjon med etikettutskrift og verifisert utsjekking |
| Selvinnsjekking | `B1App` | Next.js (b1.church medlemsportal) | Innloggede medlemmer sjekker inn husstanden sin fra en telefon; ingen utskrift |
| Admin | `B1Admin` | React SPA | Konfigurerer tjenestestrukturen, tilordner grupper til gudstjenestetider, designer etiketter, registrerer manuelt oppmøte, kjører rapporter |

Alle tre kaller de samme to API-modulene gjennom `ApiHelper`: **MembershipApi** (`/membership`) for personer, husstander og grupper; **AttendanceApi** (`/attendance`) for alt nedenfor.

## Datamodell (`Api/src/modules/attendance`)

| Entitet / tabell | Nøkkelfelt | Betydning |
|----------------|-----------|---------|
| `campuses` | name, address | Foreldet her — kirkesteder styres i membership-modulen (`/membership/campuses`); attendance-kopien er frosset som skrivebeskyttet for eldre lesere (`models/Campus.ts`) |
| `services` | campusId, name | En gjentakende samling, f.eks. «Søndag morgen» (`models/Service.ts`) |
| `serviceTimes` | serviceId, name, dayOfWeek, startTime, endTime, checkinOpenMinutes, checkinCloseMinutes | Et tidsrom innenfor en gudstjeneste, f.eks. «09.00» (`models/ServiceTime.ts`). Tidsplankolonnene er valgfrie (migrering `tools/migrations/attendance/2026-10-10_service_time_schedule.ts`) og styrer [innsjekkingsvinduet](#scheduled-check-in-windows) |
| `groupServiceTimes` | groupId, serviceTimeId | Koblingstabell: hvilke grupper (klasserom) som samles på hvilke gudstjenestetider (`models/GroupServiceTime.ts`) |
| `sessions` | groupId, serviceTimeId, sessionDate | Ett møte for én gruppe på én dato — opprettes lazy ved innsjekking (`models/Session.ts`) |
| `visits` | personId, serviceId, visitDate, checkinTime, securityCode, checkinType, checkedInById, checkoutTime, checkedOutBy, checkedOutById | Ett menneske som deltar på én dato (`models/Visit.ts`). `checkinType` er `member` / `guest` / `volunteer` (NULL = eldre medlem), satt av kiosken og brukt av kapasitets-/forholdsportene. `checkedInById` er medlemspersonen som sjekket inn husstanden (se [Hvem sjekket inn](#who-checked-in)); et midlertidig visningsnavn `checkedInBy` fylles ved lesing og lagres aldri. `checkoutTime` / `checkedOutBy` / `checkedOutById` settes ved utsjekking |
| `visitSessions` | visitId, sessionId | Hvilke økter et besøk dekker — et barn som sjekkes inn til to gudstjenestetider får to rader (`models/VisitSession.ts`) |
| `labelTemplates` | name, labelType (`nametag`/`pickup`), width, height, isDefault, content (JSON-blokker) | Designbare etikettoppsett (`models/LabelTemplate.ts`) |

### Slik lagres en fullført innsjekking

`VisitController.postCheckin` (`Api/src/modules/attendance/controllers/VisitController.ts`) håndterer `POST /attendance/visits/checkin?serviceId=&peopleIds=`. Body er en matrise av `Visit`-objekter, der hvert har `visitSessions` med en innbygd `session` som kun angir et `(serviceTimeId, groupId)`-par. Serveren gjør deretter følgende:

1. **Begrenser innsenderen.** Ikke-ansatte (medlemmers selvinnsjekking) begrenses til egen husstand, får fjernet eventuell `checkinType` som ikke er `member`, og får `checkedInById` tvunget til sin egen `au.personId`. Ansatte og kioskkall beholder den innsendte `checkedInById` bare når `CheckedInByHelper.keepChurchPeopleOnly()` (`helpers/CheckedInByHelper.ts`) finner at den er en gjeldende person i kirken; alt annet fjernes, slik at en klient ikke kan knytte en innsjekking til en utenforstående.
2. **Kontrollerer kapasitet og forhold før noen skriving.** `evaluateGates()` → `CheckinGateHelper.evaluate()` sjekker hvert berørt rom for kapasitet, gjestekapasitet, stengt-flagg og bemanningsforhold mot nåværende belegg. postCheckin er **ikke transaksjonell**, så porten må kjøre før den første lagringen — en hard overtredelse returnerer 409 med navnet på rommet(ene), og ingenting lagres. Se [Kapasitets- og bemanningsforholdsporter](#capacity-and-volunteer-ratio-gates).
3. **Løser økter lazy.** `getSessionId()` finner eller oppretter `sessions`-raden for `(groupId, serviceTimeId, i dag)` — økt-ID-er caches i prosessen per dato. Nye økter sender en `session.created`-webhook. Løkken er en ventende `for..of` — en tidligere fire-and-forget `forEach(async …)` kappløp med lagringen og skrev NULL sessionIds ved opprettelse av første økt (rettet; notert i en kodekommentar ved løkken).
4. **Erstatter dagens poster.** Eksisterende besøk for disse personene på den gudstjenesten i dag slettes sammen med visitSessions, og deretter lagres det innsendte settet. Å sjekke inn en familie på nytt er derfor en idempotent «dette er nåværende tilstand»-operasjon, ikke et tillegg. Med `?checkDuplicates=true` returneres `{ duplicates: [personId…] }` uten å skrive, og det er slik kiosken varsler før den overskriver.
5. **Genererer én sikkerhetskode per batch.** `SecurityCodeHelper.generate()` lager en kode på 4 tegn fra alfabetet `23456789BCDFGHJKLMNPQRSTVWXYZ` (ingen vokaler eller tvetydige tegn, slik at koder ikke kan stave ord eller leses feil). Serveren prøver på nytt ved kollisjon mot samme kirkes åpne besøk samme dag, og stempler koden på hvert besøk i batchen.
6. **Returnerer `{ streaks, securityCode }`.** `streaks` mapper personId til antall sammenhengende uker med oppmøte; kiosken feirer milepæler (hver 5. uke) med konfetti.

Hvert lagret besøk sender også en `attendance.recorded`-webhook. Lesesiden, `GET /attendance/visits/checkin`, returnerer personenes besøk fra deres **sist registrerte dato** — hvis det var en tidligere uke, fjernes ID-ene, og klienten får en forhåndsutfylt kopi av forrige ukes romvalg som lagres som nye poster. `VisitController.dropClosedTemplateSessions()` fjerner først økter fra de tidligere datoenes maler der gruppen har `checkinClosed`, eller der gudstjenestetidspunktets innsjekkingsvindu er stengt akkurat nå, slik at et husket valg ikke kan føre til at hele batchen avvises. Dagens besøk beholdes uendret.

### Hvem sjekket inn {#who-checked-in}

`visits.checkedInById` (eksisterende kolonne, ingen migrering) registrerer den voksne som sjekket inn husstanden. B1Checkin setter den i `app/lookup.tsx`: etter at husstanden er lastet, kaller den `VisitHelper.getCheckedInById()` på den oppslåtte personen (lest på nytt fra husstandslisten, som har `householdRole` og `birthDate`). Regelen er bevisst konservativ: ikke `householdRole: "Child"`; hvis fødselsdato er kjent, 18 år eller eldre (`EligibilityHelper.ageInMonths >= 216`); uten fødselsdato teller bare `Head` eller `Spouse` (`Other` kan være et barnebarn eller fosterbarn). Alt annet registrerer ingen (`""` → `undefined`). `CachedData.checkedInById` nullstilles ved hvert personvalg og etter fullføring, og `VisitHelper.stampCheckedInBy()` skriver den på hvert ventende besøk ved innsending, slik at et besøk som er overført fra forrige uke aldri beholder en utdatert verdi. Selvinnsjekking i B1App sender den ikke; serveren setter den for den som kaller.

Navn slås opp ved lesing av `CheckedInByHelper` i ett samlet `MembershipModuleGateway.loadPeople`-kall (`""` for fjernede eller ukjente personer).

### Lesedelen for innsjekkingsdetaljer {#read-side-for-check-in-details}

- `GET /attendance/visitsessions?sessionId=` returnerer `checkinTime`, `checkedInBy`, `checkoutTime` og `checkedOutBy` på hvert innebygde `visit` (ved siden av `personId` og `checkinType`; `VisitSessionRepo` joiner `visits`).
- `GET /attendance/attendancerecords?personId=`-postene har de samme fire feltene (`AttendanceRepo`).
- `GET /attendance/visitsessions/download/:sessionId`-radene bygges av `toSessionDownloadRow()` (`VisitSessionController.ts`) og legger til `checkinTime`, `checkedInBy`, `checkoutTime`, `checkedOutBy` og `checkinType`.

B1Admin viser disse gjennom én kolonnedefinisjon, `B1Admin/src/attendance/checkinDetails.ts` (`checkinDetailColumns`: Checked In, Checked In By, Checked Out, Picked Up By). `visibleCheckinColumns()` viser alltid Checked In og legger til de andre bare når en rad har en verdi. Den deles av sesjonslisten (`groups/components/SessionAttendance.tsx`, som også legger kolonnene til i CSV-filen med klokkeslett i klokkeformat og gir `checkedOutBy` nytt navn `pickedUpBy`), personhistorikken (`people/components/PersonAttendance.tsx`) og rombelastningen **Today** på oppmøtesiden (`attendance/components/RoomRosterDialog.tsx`). Listen laster `GET /attendance/sessions?groupId=`, beholder økter datert i dag (nettleserens lokale dato), henter hver økts visitSessions, slår opp navn via `GET /membership/people/ids`, sorterer på `checkinTime`, og oppsummerer `"{checkedIn} checked in, {stillHere} not picked up yet"` fra rader uten `checkoutTime`; en kolonne Service Time vises bare når dagens økter spenner over mer enn ett gudstjenestetidspunkt.

- `GET /attendance/visits/active?peopleIds=a,b,c`: dagens ikke-utsjekkede besøk (id-er og økter) for de oppførte personene (`VisitRepo.loadActiveTodayByPeople`, spørringen `loadByCodeToday` med `personId IN (...)`). Samme tillatelseskontroll som `code/:code` (`attendance.view` eller `attendance.checkin`). Støtter utsjekking etter navn eller telefon når det ikke finnes en utskrevet kode.
- `POST /attendance/visits/checkout` — body `{ visitIds, checkedOutBy?, checkedOutById? }`; setter `checkoutTime` og hvem som hentet, og sender en `attendance.checkout`-webhook per besøk. Bare de oppførte besøkene berøres, og det er dette som gjør utsjekking per barn mulig: kiosken sender et utvalg, og resten forblir åpne under samme kode.

### Utsjekking

To endepunkter fullfører løkken (`VisitController`):

- `GET /attendance/visits/code/:code` — dagens ikke-utsjekkede besøk med den sikkerhetskoden, med økter fylt ut.

Tillatelser: kiosker autentiserer med `attendance.checkin`, som gir nøyaktig innsjekkings-, utsjekkings- og etikettmal-flaten, pluss husstandsoppslagene en kiosk trenger uten `people.view` (søk på telefon/navn, husstandsmedlemmer i innsjekkingsmodellen, og husstandens hentelliste). B1Checkins `SessionHelper.filterChurches` tilbyr bare kirker der kontoen har `Attendance/Checkin` eller `Attendance/Edit`. `Checkin` er ikke lenger en del av Everyone-tillatelsene (null-rolle) (`RoleHelper` og migrering `2026-11-01_remove_everyone_checkin`), så den må gis gjennom en ekte rolle; `attendance.view`/`attendance.edit` dekker rapportering og manuell registrering; strukturen (gudstjenester, gudstjenestetider, gruppetilordninger) krever `services.edit`. Medlemmers selvinnsjekking (B1App) krever ingen tillatelse i det hele tatt: enhver autentisert bruker med en koblet person i kirken kan kalle `GET`/`POST /attendance/visits/checkin`, og serveren begrenser de innsendte `personId`-ene til innringerens egen husstand (403 ellers — denne grensen er det som gjør at andre familiers `securityCode`-er ikke kan leses). Medlemskap er tillatelsen; om medlemmer *ser* funksjonen styres av kirkens navigasjonsfaner i B1App. De andre innsjekkingsendepunktene (`code/:code`, `checkout`, `guardians`, `CheckinController`) er fortsatt kun for kiosk/ansatte.

## Grupper styrer romruting

Det finnes ingen rom- eller klasserom-entitet noe sted i systemet. Et «rom» er en medlemsgruppe med `trackAttendance` aktivert, koblet til en eller flere gudstjenestetider via `groupServiceTimes`. Gruppefeltene (i `Api/src/modules/membership/models/Group.ts`) som former kioskens oppførsel:

| Felt | Effekt |
|------|--------|
| `trackAttendance` | Gruppen deltar i oppmøte i det hele tatt; B1Admins oppsettstre markerer `trackAttendance`-grupper uten `groupServiceTimes`-rad som ikke tilordnet |
| `parentPickup` | Markerer et barnerom: innsjekking der gjør besøket til et «barn»-besøk, som skriver ut en familiehentetikett og legger sikkerhetskoden på navneskiltet |
| `printNametag` | Om innsjekkinger til denne gruppen skriver ut et navneskilt i det hele tatt |
| `capacity` / `guestCapacity` / `checkinClosed` | Romkapasitetsgrenser og en hard «stengt»-bryter, håndhevet på serveren av innsjekkingsporten (redigeres i B1Admins gruppeinnstillinger under «Check-In Capacity») |
| `volunteerRatio` / `minVolunteers` | Forhold barn per frivillig og minimum antall frivillige, håndhevet i henhold til kirkens `ratioEnforcement`-innstilling |
| `minAgeMonths` / `maxAgeMonths` / `minGrade` / `maxGrade` | Alders- og klassetrinnsgrenser som evalueres på kiosken for å fremheve eller dempe rom |

Alle klienter denormaliserer på samme måte (f.eks. `B1Checkin/app/services.tsx`, `B1App/src/app/[sdSlug]/mobile/components/screens/CheckinPage.tsx`): last `GET /attendance/servicetimes?serviceId=`, `GET /attendance/groupservicetimes` og `GET /membership/groups` parallelt, og samle deretter for hver gudstjenestetid gruppene der `groupServiceTimes`-raden peker på den inn i `serviceTime.groups`. Den matrisen er det romvelgeren viser, organisert etter gruppens `categoryName`.

Tilordninger redigeres fra gruppesiden i B1Admin (`B1Admin/src/groups/components/ServiceTimesEdit.tsx` — `POST`/`DELETE /attendance/groupservicetimes`), og hele treet Kirkested → Gudstjeneste → Gudstjenestetid → Gruppe visualiseres i `B1Admin/src/attendance/components/AttendanceSetup.tsx` via `GET /attendance/attendancerecords/tree`.

:::info
Fordi grupper er den enkelte sannhetskilden, driver det samme gruppemedlemskapet kioskrutingen, klasselistelignende oppmøte på B1Admins gruppesider og oppmøterapportering — å tilordne en gruppe til en gudstjenestetid er det eneste steget som trengs for å gjøre den til et innsjekkingsmål.
:::

## Barnesikkerhet

### Innsjekkingstyper {#check-in-types}

Hvert besøk har en `checkinType` — `member`, `guest` eller `volunteer` (NULL betyr eldre/medlem; migrering `tools/migrations/attendance/2026-07-03_checkin_type.ts`). Typen velges **på kiosksiden**: Medlem / Gjest / Frivillig-brikker på den utvidede medlemsraden (`B1Checkin/src/components/MemberServiceTimes.tsx`), og settes på hvert ventende besøk ved fullføring (`app/checkinComplete.tsx`, standard `member`). Serveren bruker den i porten — frivillige teller mot bemanningsdekning i stedet for mot kapasitet, og gjester teller mot `guestCapacity`.

### Kapasitets- og bemanningsforholdsporter {#capacity-and-volunteer-ratio-gates}

`CheckinGateHelper.evaluate()` (`Api/src/modules/attendance/helpers/CheckinGateHelper.ts`) kjører inne i `postCheckin` før noen lagring (endepunktet er ikke transaksjonelt, så port-før-lagring er korrekthetsmekanismen). Den laster nåværende belegg per berørt gruppe (`VisitRepo.countActiveByGroupToday`) og gruppekonfigurasjonen gjennom membership-modulens gateway, og klassifiserer deretter overtredelser:

- **Hard (blokkerer alltid):** `checkinClosed` (bare for ankomster: økter personen allerede har i dag utløser ikke denne, så en husstand som sender inn sine eksisterende besøk på nytt, ikke avvises etter at staben har stengt rommet), `current + incoming > capacity`, gjesteantall over `guestCapacity`. Batchen avvises med `409 { error: "capacity", groups: [{ groupId, groupName, reason }] }` — kiosken viser det navngitte rommet.
- **Forhold (advarsel eller blokkering):** innkommende ikke-frivillige til et rom der `volunteers < minVolunteers`, ingen frivillige i det hele tatt, eller `children > volunteers × volunteerRatio`. Alvorlighetsgraden følger den kirkevise innstillingen `ratioEnforcement` (`"warn"` standard / `"block"`, redigeres i B1Admin Manage Church → Check-In, `CheckinSettingsEdit.tsx`). I advarselsmodus returneres `409 { warning: true, error: "ratio", … }` med mindre klienten sender inn på nytt med `acknowledgeWarnings=true` — den nye innsendingen er kioskens overstyring for bekreftelse av ansatt.

### Planlagte innsjekkingsvinduer {#scheduled-check-in-windows}

En gudstjenestetid kan ha en valgfri ukeplan (`dayOfWeek` 0–6 der 0 = søndag, `startTime`/`endTime` som `HH:mm`, `checkinOpenMinutes`, `checkinCloseMinutes`), redigert i B1Admins skjema for gudstjenestetid under **Attendance → Setup** (`B1Admin/src/attendance/components/ServiceTimeEdit.tsx`, «Check-in Schedule»). `CheckinGateHelper.hasSchedule()` behandler en gudstjenestetid som planlagt bare når både `dayOfWeek` og `startTime` er satt; ikke-planlagte tider styres aldri av tid. `isServiceTimeOpen()` beregner vinduet i lokal veggklokketid (`DateHelper.toChurchTime`). Sonen løses per gudstjenestetid av `CheckinTimeZoneHelper.load()` (`Api/src/modules/attendance/helpers/CheckinTimeZoneHelper.ts`): `timezone` for gudstjenestens kirkested (`service.campusId`, via `MembershipModuleGateway.loadCampusTimeZones`) kommer først, deretter kirkens `timeZone` (satt i B1Admins kirkeinformasjon), deretter det første ikke-fjernede kirkestedet som har en `timezone` (`loadCampusTimeZone`), og først da `America/New_York`. Kirkestedet kommer først fordi de fleste kirker hadde `America/New_York` fylt inn som kirkens sone i etterkant. Både listings- og postingbanene nedenfor løser den på samme måte. Vinduet går fra `checkinOpenMinutes` før start til `checkinCloseMinutes` etter slutt (eller etter start når det ikke finnes sluttid), og håndterer vinduer som går over midnatt eller ukeskiftet.

Vinduet håndheves på to steder:

- **Listing:** `GET /attendance/servicetimes` stempler hver rad med en beregnet `checkinOpen`-boolsk verdi. B1Apps selvinnsjekking (`CheckinPage.tsx`) og B1Checkins gudstjenestevelger (`app/services.tsx`) beholder alle tider. Når alle en gudstjenestes tider er stengt, viser de neste åpning («Check-in opens Sun 9:30 AM.» i B1App, «Check-in for this service opens Sun 9:30 AM.» i B1Checkin, fra `CheckinHelper.opensLabel` / `ServiceTimeHelper.getOpensLabel`), og faller tilbake til «Check-in isn't open for this service right now.» når ingen åpning kan beregnes (kiosken tilbyr en Tilbake-knapp for å velge en annen gudstjeneste). Ellers vises stengte tider som en ikke-valgbar rad «Closed» / «Closed · opens 9:30 AM». B1Checkins husstandsskjerm (`MemberServiceTimes.tsx`) evaluerer åpenhet på nytt live med enhetens klokke via `ServiceTimeHelper.isCheckinOpen()` (enhetens tidssone, ikke kirkens), slik at en kiosk som står og går åpner og stenger i rett tid, og viser «Kids Room 1 · Checked in» (gruppenavn) på en stengt tid personen allerede har.
- **Posting:** inne i `evaluateGates()`, før kapasitets-/forholdsvurderingen, avviser `findClosedServiceTimeGroups()` batchen med `409 { error: "notOpen", groups: [{ groupId, groupName, reason: "notOpen" }] }` hvis en berørt økts gudstjenestetid er utenfor vinduet sitt. Fordi en husstands eksisterende besøk for i dag sendes på nytt med hver innsjekking, hopper økter personen allerede har (`personId|sessionId` i de eksisterende besøkene) over denne porten, slik at det å legge til en senere åpen gudstjenestetid ikke avvises fordi et tidligere vindu er stengt. B1Checkin viser dette gjennom sin harde-port-skjerm med årsaken «check-in isn't open right now» (kapasitetsbrudd viser fortsatt «room is full or closed»).

### Alders- og klassetrinnskontroll (på kiosksiden) {#agegrade-eligibility-kiosk-side}

Romkvalifisering er rådgivende UI, evaluert på kiosken, ikke håndhevet av serveren. `B1Checkin/src/helpers/EligibilityHelper.ts` sammenligner en persons fødselsdato/klassetrinn med gruppens `minAgeMonths`/`maxAgeMonths`/`minGrade`/`maxGrade` (rekkefølge for klassetrinn: PreK, K, 1–12, Graduated) og returnerer `eligible` / `ineligible` / `unknown` — manglende data gir `unknown` og skjuler aldri et rom. Alder og klassetrinn beregnes per menighetens **dato for klasseopprykk** (innstillingen `gradePromotionDate`, `"MM-DD"`, redigeres i `B1Admin/src/settings/components/GradePromotionSettingsEdit.tsx`); kiosken henter den fra `GET /attendance/checkin/settings` (som returnerer `{ gradePromotionDate, checkinAnnouncement }`), og `resolveAsOfDate` velger den siste forekomsten på eller før i dag. Romvelgeren fremhever kvalifiserte rom og nedtoner ukvalifiserte; å velge et nedtonet rom krever en bekreftelse fra ansatte.

### Betrodd og ikke-autorisert henting {#trusted-and-not-authorized-pickup}

Hentepersoner er en medlemskapsentitet, per husstand: `householdPickupPeople` (`Api/src/modules/membership/models/HouseholdPickupPerson.ts` — householdId, valgfri personId, name, photoUrl, relationship, `status` `trusted` / `notAuthorized`, notes). CRUD er `GET /membership/householdpickup/:householdId` (alle innloggede kirkebrukere, slik at kioskene kan lese det) pluss `POST` / `DELETE` som krever `people.edit`. Ansatte administrerer listen på personsidens kort **Pickup** (`B1Admin/src/people/components/PickupPeople.tsx`) — bilde, relasjon og en statusbrikke for Trusted/Not Authorized. Rader med en `personId` viser også den personens telefon som en `tel:`-lenke (mobil, deretter hjem, deretter jobb, via `GET /membership/people/ids`).

Ved utsjekking (`B1Checkin/app/checkout.tsx`) laster kiosken husstandens hentelliste: `trusted`-oppføringer vises som trykkbare hentekort sammen med rutenettet med voksne fra husstanden, og et fritt skrevet «Other»-navn sammenlignes tilnærmet (Levenshtein, `src/helpers/PickupMatchHelper.ts`) mot `notAuthorized`-oppføringer — en treff blokkerer utsjekking med et advarselsark og en ansatt-knapp **Override**. Overstyringen logges på selve besøket: den sender `checkedOutBy` som `"OVERRIDE: {name}"` gjennom den vanlige `POST /attendance/visits/checkout`, slik at den havner i oppmøteregistreringen og `attendance.checkout`-webhooken i stedet for en egen revisjonstabell.

### Varsling av foreldre og nødkringkasting

`CheckinController` (`Api/src/modules/attendance/controllers/CheckinController.ts`, `/attendance/checkin`) tilbyr to SMS-endepunkter:

- `POST /page` — `{ visitId, message }`: varsler foresattene til ett innsjekket barn (kioskens utsjekkingsskjerm, bemannet modus).
- `POST /broadcast` — `{ serviceId, message }`: sender SMS til voksne i hver innsjekket husstand for en gudstjeneste (kioskens administratorinnstillinger, bak et ark for bekreftelse av typen `EMERGENCY` i `B1Checkin/app/adminSettings.tsx`).

Begge slår opp voksne i husstander gjennom membership-gatewayen, og overlater deretter leveransen til **`MessagingModuleGateway.sendBulkText`** (`Api/src/shared/modules/MessagingModuleGateway.ts`) — døren på tvers av moduler inn til kirkens konfigurerte SMS-leverandør (`@churchapps/texting`: TextInChurch, Clearstream eller MutualMinistry; det finnes ingen innebygd SMS-sender). Gatewayen logger en `sentText`-rad pluss `deliveryLog`-oppføringer per mottaker og begrenser en batch til 500 mottakere; uten konfigurert leverandør returnerer den `no_provider`, som kiosken viser som «No SMS provider configured». Kontrollerens `dispatch()` fjerner duplikate telefonnumre og hopper over personer uten mobil eller med `optedOut` satt, og returnerer `{ sent, failed, skippedOptedOut, skippedNoPhone }`, slik at kiosken kan vise hva som ble hoppet over.

## Kiosken (B1Checkin)

Skjermene er expo-router-filer under `B1Checkin/app/`; tilstand på tvers av skjermer ligger i en statisk klasse `CachedData` (`src/helpers/CachedData.ts`), ikke i React-state.

```
index (oppstart/automatisk innlogging) → selectChurch → services ──▶ lookup ──▶ household ──▶ checkinComplete
                                          │             │  ▲         │ │            │
             laster serviceTimes, groups, │             │  └─────────┘ └▶ addGuest  └▶ skriv etiketter,
             groupServiceTimes,           │             └▶ checkout (bemannet)         auto-retur
             labelTemplates               │                                            til lookup
```

1. **Oppslag** (`app/lookup.tsx`) — søk på telefon (`GET /membership/people/search/phone?number=`, siste 4 eller hele) eller navn (`GET /membership/people/search?term=`). Det samme søket kjøres også live, 400 ms etter siste tastetrykk når minimum for søkeknappen (4 sifre / 2 bokstaver) er oppfylt, med en sekvensteller som forkaster utdaterte svar. Når et treff velges, lastes husstanden (`GET /membership/people/household/{householdId}`), medlemmer med `membershipStatus` `Deceased` fjernes (inaktive medlemmer blir), `checkedInById` beregnes (se [Hvem sjekket inn](#who-checked-in)), og eksisterende besøk lastes (`GET /attendance/visits/checkin`), og `pendingVisits` fylles med forrige ukes valg. B1Apps selvinnsjekking bruker det samme `Deceased`-filteret i `CheckinPage.tsx`.
2. **Gjennomgang av husstand** (`app/household.tsx`, `src/components/MemberList.tsx`) — først viser `src/components/CheckinAnnouncement.tsx` menighetens innsjekkingsmelding i et ikke-lukkbart ark med en OK-knapp, når teksten ikke er tom. Teksten er den private innstillingen `checkinAnnouncement` (maks 500 tegn, redigeres på B1Admins side Mobile > B1 CheckIn av `src/mobile/CheckinAnnouncementEdit.tsx`, lagres via `POST /membership/settings`), leses av kiosken fra `GET /attendance/checkin/settings` når en gudstjeneste velges (`app/services.tsx`) og hurtigbufres i `CachedData.checkinAnnouncement`. `AnnouncementHelper` husker husstandsarrayen den ble bekreftet for; siden oppslag laster en ny array per familie, vises den ikke på nytt når man kommer tilbake fra legg-til-gjest eller bytt rom, men neste familie får den. Den vises som vanlig `<Text>`, og ingenting registreres. Under den viser hver medlemsrad en merkelapp for allerede innsjekket, en merkelapp for allergi/`nametagNotes`, og gjeldende romvalg. Når et medlem utvides, listes hvert gudstjenestetidspunkt med en romknapp og brikkene Member / Guest / Volunteer for innsjekkingstype (`MemberServiceTimes.tsx`). Brikkens standardverdi kommer fra `VisitHelper.getDefaultCheckinType()`: `guest` for en nylig lagt til gjest, `volunteer` når personens forrige besøk til denne gudstjenesten (fra `GET /visits/checkin`) var et frivillig besøk, ellers `member`; Guest overføres aldri. `checkinComplete.tsx` bruker samme standard når besøkene stemples. Under hvert gudstjenestetidspunkt viser `ServiceTimeHelper.getGroupSummary()` gruppene som tilbys der (navnene i `serviceTime.groups`, trimmet, duplikater fjernet uten hensyn til store og små bokstaver, komma-separert); ingenting vises når tidspunktet ikke har grupper.
3. **Gruppetilordning** (`app/selectGroup.tsx`) — et kategoritre bygget fra `serviceTime.groups`, med alders-/klassetrinnskvalifiserte rom fremhevet og ikke-kvalifiserte dempet bak en bekreftelse fra ansatt (se [Alders-/klassetrinnskontroll](#agegrade-eligibility-kiosk-side)); å velge et rom skriver en `{ session: { serviceTimeId, groupId } }`-visitSession inn i personens ventende besøk (`src/helpers/VisitSessionHelper.ts`). «None» fjerner det.
4. **Fullfør** (`app/checkinComplete.tsx`) — `POST /attendance/visits/checkin` med `pendingVisits` (hver stemplet med sin `checkinType` og `checkedInById`), deretter skrives etiketter ut hvis en skriver er konfigurert, og siden går automatisk tilbake til oppslag. Et `409`-svar for kapasitet eller `notOpen` viser det navngitte rommet med årsaken (fullt/stengt, eller innsjekking ikke åpen); en forholdsadvarsel tilbyr en bekreftelse fra ansatte som sender inn på nytt med `acknowledgeWarnings=true`.

**Utsjekkingsskjermen** (`app/checkout.tsx`) godtar den 4-tegns sikkerhetskoden gjennom et automatisk fokusert felt — slik at USB-/Bluetooth-strekkodeskannere som later som de er tastatur fungerer uten kamera — eller et skjermtastatur med samme alfabet, som sender automatisk ved 4 tegn. Knappen **Scan** åpner et ark med det delte kameraet `src/components/CodeScanner.tsx` (bakkamera som standard, og godtar QR, Code 128 og Code 39), slik at stasjoner uten en tastaturskanner kan lese hentingsetiketten; en skannet kode går gjennom samme `handleCode()`-vei som skrevet inn. Knappen **Search by name** bytter ut tastaturet med `src/components/HouseholdSearch.tsx` (etternavn som standard, telefon via **Use phone number**); når en person velges, lastes husstanden og `GET /attendance/visits/active?peopleIds=` kalles med alle medlemsid-er, og man havner i samme hentevisning. Uansett vises barna som hentes, som avkrysningsbokser (alle valgt som standard; `selectedPersonIds` filtrerer de sendte `visitIds`, og hentknappene deaktiveres når ingen er valgt), og husstandens **trusted pickup people** vises som trykkbare kort sammen med et fotorutenett for voksne i husstanden (pluss et fritekstvalg «Other» som sjekkes mot ikke-autoriserte navn — se [Betrodd og ikke-autorisert henting](#trusted-and-not-authorized-pickup)), og deretter sendes `POST /attendance/visits/checkout` med velgerens navn/id. På bemannede stasjoner tilbyr skjermen også **Page a parent** (`POST /attendance/checkin/page`) og en **reutskrift av sikkerhetsetiketten** — `reprint()` bygger familiens etiketter på nytt med `LabelHelper.getAllLabelsFor(...)` og sender dem gjennom samme `PrintUI`-rørledning som innsjekking.

Stasjonens personlighet er et AsyncStorage-flagg `@StationMode` (`"self"` | `"manned"`, byttes i `app/adminSettings.tsx`). Et annet flagg per nettbrett, `@StartOnScanner` (`CachedData.startOnScanner`), får oppslagsskjermen til å navigere til `/scan` ved montering, og `scan.tsx` blir da stående på kameraet etter hver utskrift i stedet for å gå tilbake til oppslag. Bemannet modus legger til inngangen for utsjekking på oppslagsskjermen og redigering av profil per medlem (`POST /membership/people`) fra husstandsskjermen. Kioskherdingen er innebygd: en valgfri PIN (`app/setPin.tsx`, `src/components/PinEntryModal.tsx`) beskytter admin- og skriverskjermene, admin-skjermen åpnes bare med 7 raske trykk på logoen i toppteksten, og en inaktiv attraksjonsskjerm (`src/hooks/useInactivityTimer.ts`) tar over mellom familiene.

## Selvinnsjekking (B1App)

Medlemmer sjekker inn fra b1.church-portalen på skjermen `/mobile/checkin` (rutet av `B1App/src/app/[sdSlug]/mobile/components/ScreenRouter.tsx` til `screens/CheckinPage.tsx`). Den krever en innlogget bruker og går gjennom de samme fire stegene som kiosken — gudstjenester → husstand → grupper → fullfør — mot de identiske endepunktene, med tilstand i `B1App/src/helpers/CheckinHelper.ts`. Forskjellene fra kiosken: husstanden kommer fra den innloggede brukerens egen `householdId` (ikke noe søkesteg), og det finnes ingen etikettutskrift — i stedet viser fullføringsskjermen batchens sikkerhetskode som en QR (`qrcode.react`) med hintet «vis dette på en innsjekkingsstasjon». Hvis husstanden allerede er innsjekket når siden lastes, viser en knapp **Show check-in code** QR-koden på nytt fra det første eksisterende besøket (fra `GET /attendance/visits/checkin`) som har en `securityCode`. Innsjekkingen registreres umiddelbart ved innsending (det finnes ingen ventende tilstand); QR-koden styrer bare etterutskrift av etiketter på kiosken.

**Telefon-til-kiosk-etikettutskrift** (`B1Checkin/app/scan.tsx`, nådd fra QR-knappen **Scan code** på oppslagsskjermen): kiosken viser `CodeScanner` (en `expo-camera` `CameraView`, som standard vender mot brukeren og kan snus) og skanner etter QR-koder. `ScanCodeHelper.parse()` godtar en nyttelast bare når den er en nakt 4-tegns kode i sikkerhetskodealfabetet, og `ScanCodeHelper.isRepeat()` ignorerer samme kode i 4 sekunder, slik at både B1App-QR-en og QR-blokken på en utskrevet etikett fungerer. Skjermen følger deretter gjenutskriftsstien for utsjekking — `GET /attendance/visits/code/{code}` → `GET /membership/people/ids` → `LabelHelper.getAllLabelsFor(visits, people, code)` → `PrintUI` — og returnerer til oppslag. Det skjer ingen oppmøteskriving ved skanning; bare etiketter. Koder uten aktive besøk, stasjoner uten skriver og grupper uten etiketter viser hver sin toast og går tilbake til oppslag.

Typer og `ApiHelper`/`ArrayHelper` kommer fra `@churchapps/helpers` og `@churchapps/apphelper`; ingen React-komponenter deles med B1Admin.

## Oppmøte på administratorsiden (B1Admin)

- **Oppsett** — `/attendance` (`B1Admin/src/attendance/AttendancePage.tsx`) viser strukturtreet og oppretter tjenester (`ServiceEdit.tsx`) og gudstjenestetider (`ServiceTimeEdit.tsx`). Kirkestedsdata kommer fra membership via hooken `useCampuses()`.
- **Manuelt oppmøte** finnes på gruppesiden, ikke i oppmøteseksjonen: `B1Admin/src/groups/components/GroupSessionsTab.tsx` oppretter økter (`POST /attendance/sessions`; ved tillegg kan `SessionEdit.tsx` inkludere én økt per annen gruppe som deler valgt gudstjenestetid, og hopper over grupper som allerede har en økt den datoen) og markerer personer som til stede via `POST /attendance/visitsessions/log`, som finner eller oppretter besøket for den personen og økten. Gruppeledere kan registrere oppmøte for sine egne grupper uten tillatelsen `attendance.edit` — kontrollerne sjekker `au.leaderGroupIds`.
- **Rapportering** — oppmøtetrend og gruppeoppmøte er serverdefinerte rapporter (`B1Admin/src/components/reporting/ReportWithFilter.tsx` mot ReportingApi; definisjoner i `Api/reports/*.json`). Begge tar `startDate`/`endDate` (sluttdato inkludert); trendrapporten har som standard ett år siden til i dag og legger til en `sessionDates`-kolonne per uke, og gruppeoppmøtets tre på skjermen inkluderer hvert besøks `checkinTime` og personens `membershipStatus`. CSV-filen for gruppeoppmøte kommer fra den tilhørende rapporten `groupAttendanceDownload`, pivotert av `GroupAttendanceDownloadHelper` til én rad per gruppemedlem eller innsjekket deltaker (foreningen av `groupMembers` og besøkenes `personId`-er, hver én gang per gruppe) med en til stede-/fraværende-kolonne per datert økt, og nummererer gjentatte øktnavn (` #2`) slik at én kolonne ikke kan overskrive en annen; historikk per person er `GET /attendance/attendancerecords?personId=` (`B1Admin/src/people/components/PersonAttendance.tsx`).

## Etikettutskrift

### Maler og designeren

Kirker designer sine egne etiketter i B1Admin på `/mobile/checkin/labels` (`B1Admin/src/mobile/LabelsPage.tsx` + `src/mobile/components/LabelEditor.tsx`, nås fra innstillingssiden for Check-In). En mal er en `labelTemplates`-rad der `content` er en JSON-array med blokker — `text`, `field`, `barcode`, `qrcode` eller `box` — hver plassert i prosentkoordinater med skrift, justering, symbologi (`code39`/`code128`/`qr`) og valgfrie synlighetsbetingelser (f.eks. vis allergiboksen bare når `person.nametagNotes` ikke er tom). Det finnes to `labelType`s: `nametag` (én per innsjekket person; felt som `person.displayName`, `sessions`, `securityCode` og `person.isBirthdayWeek` — `"true"` når personens fødselsdag (måned/dag) er innen 3 dager fra i dag, også over årsskiftet, beregnet av `LabelHelper.isBirthdayWithin()`; i tillegg `person.age` (hele år, eller `"{n} mo"` under 24 måneder, via `LabelHelper.formatAge`), `person.grade`, `person.birthDate` (YYYY-MM-DD tolket som lokal dato, skrevet ut med nettbrettets språk), `checkinType`, og `checkedInBy.name` / `checkedInBy.phone` (den voksne `checkedInById` fra den innlastede husstanden; telefon er mobil, deretter hjem, deretter jobb)) og `pickup` (én per familie; felt som `children`, `childrenAllergies`). Serveren håndhever én standard per type per menighet (`LabelTemplateController.save`). Designeren leverer startmaler som speiler kioskens innebygde etiketter, og forhåndsviser mot eksempeldata. Felter deklareres én gang i `FIELD_DEFS` i `LabelEditor.tsx` (nøkkel, etikettnøkkel, eksempel, etikettyper); et nytt felt trenger en rad der, sin `attendance.labels.*`-etikett i `en.json`, og verdien i kioskens `LabelHelper.getNametagContext()`. `checkinType` er spesiell: konteksten holder den stabile engelske verdien (`Member` / `Guest` / `Volunteer`), slik at betingelser og strekkoder samsvarer på alle kioskspråk, mens `LabelRenderer.render()` tar en egen `printed`-kontekst med den oversatte teksten for feltblokker; designeren tilbyr en nedtrekksliste med disse tre verdiene for en betingelse Equals / Does not equal. De innebygde HTML-reservetekstene for etiketter fyller bare `[Name]`, `[Sessions]`, `[Allergies]` og `[PickupCode]`.

### Rendering og utskrift på kiosken

Ved fullføring av innsjekking bestemmer `B1Checkin/src/helpers/LabelHelper.ts` hva som skal skrives ut ut fra gruppeflaggene på hvert ventende besøk: navneskilt for `printNametag`-grupper, pluss én familiehentetikett hvis et besøk traff en `parentPickup`-gruppe. Besøk med `checkinType` `volunteer` hoppes over av `LabelHelper.selectChildVisits()`, slik at en barnepasser i et Parent Pickup-rom aldri utløser en hentetikett. Sikkerhetskoden fra innsjekkingsresponsen settes på barnenavneskilt og hentetiketten; voksnes navneskilt skrives ut uten kode. Hvis kirken har maler, gjør `LabelRenderer` (`src/helpers/LabelRenderer.ts`) blokker + en feltkontekst om til et frittstående HTML-dokument; ellers brukes innebygde HTML-etiketter i `B1Checkin/assets/labels/` med plassholdererstatning.

Strekkoder genereres som innebygd SVG av rene TypeScript-kodere i `B1Checkin/src/helpers/barcode.ts` — Code 39-mønstertabeller og Code 128 (kodesett B med mod-103-kontrollsum) breddetabeller, pluss QR via pakken `qrcode`. **Disse koderne er med vilje duplisert i B1Admin** (`LabelEditor.tsx` inliner de samme tabellene, notert i en kodekommentar), slik at designerens forhåndsvisninger er pikselnøyaktige med kioskutdata; en endring i den ene må speiles i den andre.

Utskriftspipelinen (`src/components/PrintUI.tsx`) rendrer hver HTML-etikett i en `WebView`, fanger den til JPG via `react-native-view-shot`, og sender bilde-URI-ene til den native Expo-modulen **printer-helper** (`B1Checkin/modules/printer-helper/`). Modulen eksponerer `scan()`, `checkInit()`, `printUris()` og statushendelser, med en leverandør per merke på begge plattformer:

| Merke | Android | iOS | Merknader |
|-------|---------|-----|-----------|
| Brother | `BrotherProvider.kt` (Brother print SDK) | `BrotherProvider.swift` (`BRLMPrinterKit.xcframework`) | QL-serien nettverksskrivere (QL-800/810W/820NWB/1100/1110NWB…), 29×90 mm stansede etiketter, anbefalt standard |
| Zebra | `ZebraProvider.kt` (Link-OS SDK) | `ZebraProvider.swift` + `ZebraBridge` | Nettverksoppdagelse + TCP/ZPL-bildeutskrift |

Valg av skriver ligger i `app/printers.tsx` (nettverksskanning returnerer `brand~model~ip`-oppføringer; et ark **Enter IP address** legger til én manuelt fra en fast liste `MANUAL_MODELS` med IPv4-validering, og en lagret manuell skriver legges til i listen igjen etter hver skanning; valget lagres i AsyncStorage), og `src/helpers/PrinterLog.ts` holder en diagnostikklogg på enheten, som vises gjennom en levende statusprikk i toppteksten på kiosken.

## Gjesteregistrering

To veier oppretter en person midt under innsjekking:

- **På kiosken** — «Add guest» på husstandsskjermen åpner `B1Checkin/app/addGuest.tsx`, som først søker `GET /membership/people/search?term=` etter et eksisterende treff som ikke er medlem, og ellers oppretter en med `POST /membership/people`, knyttet til gjeldende husstand (med `contactInfo.email` når det valgfrie e-postfeltet er fylt ut; et samsvarende oppført navn oppdateres ikke). Gjesten går deretter gjennom gruppetilordning som et hvilket som helst medlem.
- **Selvbetjent via QR** — når kirkeinnstillingen `enableQRGuestRegistration` er på (konfigurert i B1Admins innsjekkingsinnstillinger, lest fra `GET /membership/settings/public/{churchId}`), viser oppslagsskjermen på kiosken en QR-kode som lenker til `https://{subdomain}.b1.church/guest-register?serviceId=`. Den B1App-siden (`src/app/[sdSlug]/(public)/guest-register/page.tsx`) lar en besøkende familie registrere seg selv på egen telefon gjennom det anonyme endepunktet `POST /membership/people/guest-register`, slik at kioskkøen går raskt. QR-arket har også en knapp **Register here** som åpner den samme siden på kiosken (`app/guestRegister.tsx`) i en inkognito-`WebView` uten cache; `src/helpers/GuestRegisterHelper.ts` bygger URL-en for både QR-en og `WebView`-en og blokkerer navigering bort fra `https://{subdomain}.b1.church/guest-register`. Skjermen går tilbake til oppslag ved **Done**, tilbake, eller etter 120 sekunders inaktivitet (skriving i skjemaet videreformidles fra `WebView`-en som aktivitet), og avmonterer `WebView`-en slik at én familie sine oppføringer aldri når neste.

Registrering via QR styres av kirkeinnstillinger lagret fra kortet **QR Guest Registration** i B1Admin (`src/mobile/CheckInPage.tsx`):

| Innstilling | Synlighet | Formål |
|---|---|---|
| `enableQRGuestRegistration` | offentlig | Opt-in-bryter for kiosk-QR-en og de anonyme endepunktene |
| `guestRegistrationFields` | offentlig | JSON-kart over `title`, `email`, `phone`, `householdRole`, `address`, `birthDate`, `gender`, `maritalStatus`, `grade`, `comments`, `photo` → `"off"` / `"optional"` / `"required"`. Standard: e-post, telefon og husstandsrolle er valgfrie, resten av. For- og etternavn er alltid påkrevd |
| `guestRegistrationImage` | offentlig | URL for overskriftsbilde; B1App rendrer det 16:9 i stedet for ikonet på skjemaet og bekreftelsesskjermen |
| `guestRegistrationGroupId` | privat | Gruppen hver påmelding legges til i (gjester ser eller velger den aldri) |
| `guestRegistrationRecordAttendance` | privat | `"true"` for også å registrere oppmøte for den gruppen |

B1Apps `src/components/checkin/GuestRegister.tsx` henter sjekklisten fra det anonyme `GET /membership/people/guest-register/options?churchId=` og viser bare de inkluderte feltene (ekteskapelig status og adresse på hovedkontakten; e-post, telefon, fødselsdato, kjønn, klassetrinn og bilde per medlem, der e-post, telefon og bilde bare er påkrevd på hovedkontakten; én kommentarboks), og sender bare dem. Bilder beskjæres 4:3 i nettleseren med apphelperens `ImageEditor` og sendes som PNG-data-URL-er; `sanitize()` sjekker dem med `PhotoDataUrl.isAcceptable`, og de blir den nye personens profilbilde. Serveren bruker sjekklisten på nytt i `GuestRegistrationHelper.sanitize()` — felt som er av fjernes, manglende påkrevde eller verdier utenfor listen gir en 400 — før `PersonHelper.registerGuestHousehold()` kjøres. Den kaller først `PersonRepo.findGuestMatch()` for hvert medlem med en e-post eller telefon: nøyaktig én levende person med samme fornavn og samme e-post eller telefonsiffer gjenbrukes (null eller flere treff oppretter en ny person, så den gjetter aldri). Et medlem uten kontaktopplysninger matches på fornavn innenfor den matchede husstanden. Gjenbrukte personer redigeres aldri, slik at et anonymt skjema ikke kan overskrive lagrede opplysninger, og svaret gjentar de innsendte navnene. Ikke-matchede medlemmer blir med i den matchede husstanden eller en ny, som `membershipStatus: "Visitor"`, og sender `person.created` for hver nye person. Etterpå logges feil i stedet for å returneres: medlemmene legges til i den konfigurerte gruppen (`group.member.added`); hvis oppmøteregistrering er på, merker `AttendanceModuleGateway.recordAttendance()` hvert medlem som til stede for hvert av gruppens gudstjenestetidspunkter som har en plan og hvis innsjekkingsvindu (`CheckinGateHelper.isServiceTimeOpen`) er åpent akkurat nå, og oppretter økten for menighetens lokale dato i dag om nødvendig — planløse gudstjenestetidspunkter og påmeldinger utenfor vinduet registrerer ingenting; og kommentarer blir en skjult personnotatsamtale på husstandens overhode (meldingsforfatter «Guest sign-up»), koblet via `person.conversationId`.

## Relaterte sider

- [Attendance-endepunkter](../api/endpoints/attendance.md) -- Full REST-flate for kirkesteder, gudstjenester, økter, besøk og besøksøkter
- [Membership-endepunkter](../api/endpoints/membership.md) -- Personer, husstander og grupper
- [Webhooks](../api/webhooks.md) -- Hendelsene `session.created`, `attendance.recorded` og `attendance.checkout`
- [Modulstruktur](../api/module-structure.md) -- Hvordan attendance-modulen er organisert på serversiden
