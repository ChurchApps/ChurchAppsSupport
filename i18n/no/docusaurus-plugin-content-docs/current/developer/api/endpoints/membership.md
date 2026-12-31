---
title: "Medlemskapsendepunkter"
description: "Endepunktreferanse for ChurchApps Membership API: personer, husstander, grupper, lister, egendefinerte felt, roller, skjemaer, innstillinger, domener, webhooks og revisjonslogger, med autentisering og tillatelsesregler."
---

# Medlemskapsendepunkter

<div class="article-intro">

Medlemskapsmodulen administrerer personer, kirker, campuser, grupper, husstander, lagrede lister, egendefinerte personfelt, roller, tillatelser, skjemaer og innstillinger. Det er den største modulen, og den gir identitets- og autorisasjonslaget for alle andre moduler. Den har også kirkens administrasjonsverktøy: domener og nettsteder, webhooks, revisjonsloggen, batcher som kan angres, GDPR-eksport og -sletting, og serverens helsesjekker.

</div>

**Basissti:** `/membership`

## Personer {#people}

Basissti: `/membership/people`

Der en rad lister **Member**, slipper man inn en innringer uten People.View i henhold til kirkens innstilling `directoryVisibility`: `Members` (standard) slipper inn medlemsstatus Member eller Staff, `Regular Attendees` legger til Regular Attendee, `Everyone` legger til Visitor, og `Staff` slipper inn ingen.

En innringer som er sluppet inn som **Member** og som også mangler People.Edit, får bare katalogfelt fra rutene som lister eller søker etter personer: `id`, `name`, `contactInfo`, `photo`, `photoUpdated`, `membershipStatus`, `householdId`, `householdRole` og `allowDirectMessages`. `contactInfo` utelater alt personen skjuler, og et søk på e-post eller telefon samsvarer ikke med en verdi innringeren ikke kan se.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | People.View or Member | List alle personer for kirken. Innringere uten People.View eller People.Edit får bare katalogfelt. Hver person som har en husstand, har også `householdOrder`, plassen sin i den, talt fra 0: hovedperson, ektefelle, barn, og deretter alle andre, hver eldst først og deretter etter navn. Den beregnes fra personene som returneres og lagres aldri, så klienter kan sortere en familie uten fødselsdatoer |
| GET | `/list?pageSize=` | JWT | People.View or Member | Personer i alfabetisk rekkefølge (etternavn, deretter fornavn). `pageSize` begrenser hvor mange som returneres; utelat den eller send `0` for alle. Innringere uten People.View trenger katalogtilgang og får katalogvisningen: personer som har reservert seg, og alle utenfor kirkens nivå i `directoryVisibility`, utelates, og kontaktfelt innringeren ikke har lov til å se, fjernes |
| GET | `/:id` | JWT | People.View or own record | Hent en person etter ID (inkluderer skjemainnsendinger) |
| GET | `/:id/household` | JWT | People.View eller Member | Personens husstand slik katalogen viser den: `[{ id, name: { display }, photo, photoUpdated, membershipStatus, householdRole }]`. `[]` når personen ikke har en husstand eller ikke står i katalogen |
| GET | `/ids?ids=` | JWT | People.View, Member, or People.ViewNames | Hent flere personer etter kommaseparerte ID-er. Innringere med People.ViewNames uten People.View får den grunnleggende modellen, med personer som har reservert seg utelatt (unntatt innringeren) |
| GET | `/basic?ids=` | JWT | — | Hent grunnleggende info (bare navn) for flere personer |
| GET | `/names?ids=` | JWT | Any church permission | `[{ id, name: { display, first, last }, photo }]`, sortert etter etternavn og deretter fornavn, for kommaseparerte ID-er innringeren allerede har tilgang til, slik at roller uten People.View (gaver, oppmøte) kan merke personer. Ingen søk, ingen katalogfilter |
| POST | `/names` | JWT | Any church permission | Samme som `GET /names`. Body: `{ peopleIds }` (eller `{ ids }`) |
| GET | `/recent` | JWT | People.View, Member, or People.ViewNames | Nylig lagte personer. Innringere med People.ViewNames uten People.View (selv medlemmer med katalogtilgang) får den grunnleggende modellen (`id`, `name.display`, `photo`, `membershipStatus`), med personer som har reservert seg utelatt |
| GET | `/guest-register/options?churchId=` | Public | — | Sjekkliste for QR-gjesteregistrering: returnerer `{ email, phone, address, birthDate, gender, maritalStatus, grade, comments }`, hver med `"off"`, `"optional"` eller `"required"` (tolket fra den offentlige innstillingen `guestRegistrationFields`; manglende eller ugyldige verdier faller tilbake til e-post og telefon som valgfrie, resten av). Krever `enableQRGuestRegistration`, med mindre forespørselen bærer et samsvarende nettsted- eller kirketoken; hastighetsbegrenset (429) |
| GET | `/search?term=&email=` | JWT | People.View, Member, or People.ViewNames | Søk etter personer på navn eller e-post (opptil 100, sortert etter etternavn og deretter fornavn). Innringere med People.ViewNames uten People.View (selv medlemmer med katalogtilgang) får et navnesøk som returnerer den grunnleggende modellen; et `email`-søk returnerer `[]` |
| GET | `/search/phone?number=` | JWT | People.View or Member | Søk etter telefonnummer |
| GET | `/search/group?groupId=` | JWT | People.View or Member | Hent personer i en bestemt gruppe. `401` med mindre innringeren har GroupMembers.View eller tilhører gruppen |
| GET | `/household/:householdId` | JWT | People.View, People.Edit, Attendance.Checkin, or own household | Hent alle personer i en husstand. En innringer med Attendance.Checkin, men uten noen av personrettighetene, får innsjekkingsmodellen (navn, bilde, `membershipStatus`, `householdId`, `householdRole`, `birthDate`, `grade`, `nametagNotes`). Andre uten People.View eller People.Edit kan bare lese sin egen husstand (ellers 401) |
| GET | `/attendance` | JWT | People.Edit | Last deltakere med filtre (campusId, serviceId, serviceTimeId, groupId, categoryName, startDate, endDate) |
| GET | `/demographics` | JWT | People.View | Antall for kirkens personer: `{ total, ageGroups, membershipStatus, gender, maritalStatus, campus }`. `ageGroups` har én oppføring `{ group, female, male, unassigned }` per aldersgruppe (`0-3` til `65+`, og teller bare personer med fødselsdato). De andre er lister `{ name, count }` (`campus` har også campusets `id`), og tomme verdier telles som `Unassigned` |
| GET | `/possibleDuplicates` | JWT | People.Edit | Skanning av hele kirken etter sannsynlige dubletter. Returnerer opptil 100 par som `{ person1, person2, matchedOn }`, der `matchedOn` lister `email`, `phone` og/eller `nameBirthDate` (samme fornavn, etternavn og fødselsdato). E-post- og telefonsamsvar krever også samme fornavn, og en verdi som deles av mer enn seks personer hoppes over |
| GET | `/timeline?personIds=&groupIds=` | JWT | — | Last inn tidslinjedata for personer og grupper. Uten People.View kommer personer tilbake som grunnmodellen, uten dem som har valgt bort det. Uten GroupMembers.View utelates konfidensielle grupper som innringeren ikke tilhører |
| GET | `/directory/:id` | JWT | People.View, Member, or own record | Hent person for katalogvisningen (respekterer synlighetsinnstillinger). Send `all` som id for hele katalogen. Med People.View får innringeren hele posten med skjemainnsendinger, eller alle personer for `all`. En innringer som ber om sin egen post, får også hele posten. Andre innringere trenger katalogtilgang (ellers 401) og får navn, bilde, `membershipStatus` og de kontaktfeltene synlighetsreglene tillater; for `all` får de den grunnleggende modellen for personene på kirkens nivå i `directoryVisibility`, uten dem som har reservert seg |
| GET | `/claim/:churchId` | JWT | — | Knytt en personpost til den innloggede brukeren i en kirke |
| POST | `/` | JWT | People.Edit or EditSelf | Opprett eller oppdater personer (batch) |
| POST | `/search` | JWT | People.View, Member, or People.ViewNames | Søk etter personer (POST-variant). Body: `{ term }` eller `{ email }`; samme regler for kun navn som `GET /search` |
| POST | `/advancedSearch` | JWT | People.View or People.Edit | Søk med flere betingelser (alder, birthMonth, membershipStatus osv.). En `hasLogin`-betingelse (`"true"` eller `"false"`) krever People.View og returnerer 403 uten den. Body er en matrise med betingelser; en tom body betyr ingen betingelser, og enhver annen body som ikke er en matrise returnerer 400 |
| POST | `/loadOrCreate` | Public | — | Finn eller opprett en person etter e-post. Body: `{ churchId, email, firstName, lastName }` |
| POST | `/guest-register` | Public | — | QR-gjesteregistrering. Body: `{ churchId, members: [{ firstName, lastName, email?, phone?, birthDate?, gender?, grade? }], address?, maritalStatus?, comments? }` (1–10 medlemmer; email, phone og maritalStatus gjelder bare for det første medlemmet). Felt kirken har slått av, fjernes; manglende påkrevde eller ugyldige verdier gir 400. Først gjenbrukes eksisterende personer: et medlem samsvarer når nøyaktig én ikke-fjernet person har samme fornavn (uten hensyn til store og små bokstaver) og samme e-post eller telefonsiffer (hjem, jobb eller mobil); et medlem uten e-post eller telefon samsvarer på fornavn innenfor den samsvarende husstanden. Samsvarende personer redigeres aldri. Ikke-samsvarende medlemmer blir med i den samsvarende husstanden, eller ellers i en ny husstand (oppkalt etter det første medlemmets etternavn), som `membershipStatus: "Visitor"` med den delte `address`. Lagrer `comments` som et notat på det første medlemmet, legger alle til i den private gruppen `guestRegistrationGroupId` hvis den er satt, og, når `guestRegistrationRecordAttendance` er `"true"`, registrerer oppmøte for gruppens planlagte gudstjenestetider som har et åpent innsjekkingsvindu akkurat nå. Returnerer `{ householdId, people: [{ id, name }] }`, og gjentar de innsendte navnene i stedet for de lagrede. Samme samtykke- og tokenregler og hastighetsbegrensning som for alternativkallet |
| POST | `/household/:householdId` | JWT | People.Edit | Oppdater tilordninger av husstandsmedlemmer |
| POST | `/public/email` | Public | — | Send en e-post til en person. Body: `{ churchId, personId, subject, body, appName }` |
| POST | `/duplicates` | JWT | People.View or People.Edit | Sjekk ett sett med opplysninger mot eksisterende personer, for eksempel før du oppretter en post. Body: `{ email, phone, firstName, lastName, birthDate }` (alle valgfrie). Returnerer opptil 25 personer der e-posten samsvarer, der hjemme-, jobb- eller mobilnummeret har samme siffer, eller som deler fornavn, etternavn og fødselsdato. Returnerer `[]` når body ikke har e-post, telefon, eller et komplett navn og fødselsdato. Innringere uten People.View får bare personene katalogen lister |
| POST | `/merge` | JWT | People.Edit, pluss tilgang til det som flyttes | Slå sammen to poster. Body: `{ winnerId, loserId, person? }`, der `person` inneholder feltverdiene som skal beholdes. Gruppemedlemskap, oppmøte, gaver, skjema, notater og resten flyttes til `winnerId`, og `loserId` fjernes, alt eller ingenting. Innringeren trenger også visningstilgang til gruppemedlemmer, oppmøte og gaver, tilgang til skjema, og redigeringstilgang overalt der den fjernede personen har poster; ellers `401` med årsaken i `error`. `400` når en id mangler, begge er like, eller `loserId` er innringerens egen post; `404` når en av personene ikke finnes. Returnerer `{ id, removedId, sharedLogin }` |
| POST | `/stationGuest` | Stasjonsnøkkel | Attendance.Checkin | Legg til en gjest i en eksisterende husstand fra en innsjekkingsstasjon. Body: `{ first, last, email, householdId }`. Returnerer `{ id }`. `403` for enhver annen type legitimasjon; `400` når et felt mangler eller husstanden ikke finnes |
| POST | `/familyMember` | JWT | People.EditSelf | Legg en person til innringerens egen husstand. Body: `{ first, last, prefix, mobilePhone, email, photo, householdRole }`; bare `first` er påkrevd (400 uten den). `last` er standard innringerens etternavn, og `householdRole` (`Head`, `Spouse`, `Child` eller `Other`) er standard `Other`. En innringer som ikke er husstandens Hovedperson eller Ektefelle (eller er kjent for å være under 18), kan ikke legge til en `Head` eller `Spouse`; rollen lagres som `Other`. `photo` er en PNG-data-URL på opptil 5 MB; alt annet ignoreres. Returnerer 403 når kirken har en godkjenningsgruppe for katalogen (innstillingen `directoryApprovalGroupId`), og 401 når innringeren ikke har en personpost eller husstand. Sender `person.created` |
| POST | `/bulk-update` | JWT | People.Edit | Sett de samme verdiene på flere personer. Body: `{ personIds, updates }`, der `updates` kan inneholde `membershipStatus`, `maritalStatus`, `gender`, `optedOut`, `campusId`, `grade` og `school`; andre nøkler ignoreres. Returnerer 400 når `personIds` er tom eller `updates` ikke har noen av de nøklene, og 404 (med `missingIds`) når en id ikke finnes i kirken, og da endres ingenting. Returnerer `{ success, updatedIds, count, batchId }` og sender `person.updated` for hver person. `batchId` kan angres gjennom [Batcher](#batches) |
| POST | `/bulk-delete` | JWT | People.Edit | Slett flere personer samtidig. Body: `{ personIds }`. Returnerer 400 når listen er tom, og 404 (med `missingIds`) når en id ikke finnes i kirken, og da slettes ingenting. Returnerer `{ success, deletedIds, count, batchId }` og sender `person.destroyed` for hver person. `batchId` kan angres gjennom [Batcher](#batches) |
| DELETE | `/:id` | JWT | People.Edit | Slett en person |

### Eksempel: Søk etter personer

```
GET /membership/people/search?term=John
Authorization: Bearer <token>
```

```json
[
  {
    "id": "abc-123",
    "name": { "first": "John", "last": "Smith" },
    "contactInfo": { "email": "john@example.com" },
    "membershipStatus": "Member"
  }
]
```

### Eksempel: Opprett en person

```
POST /membership/people
Authorization: Bearer <token>

[{ "firstName": "Jane", "lastName": "Doe", "contactInfo": { "email": "jane@example.com" } }]
```

## Brukere {#users}

Basissti: `/membership/users`

Se [Autentisering og tillatelser](./authentication.md) for endepunktene for innlogging, registrering og passordhåndtering.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| POST | `/login` | Public | — | Logg inn (e-post og passord, fornying med JWT, eller authGuid) |
| POST | `/register` | Public | — | Registrer en ny bruker |
| POST | `/forgot` | Public | — | Send e-post for tilbakestilling av passord |
| POST | `/setPasswordGuid` | Public | — | Sett passord med auth-GUID fra e-postlenken |
| POST | `/verifyCredentials` | Public | — | Verifiser e-post og passord, og returner tilknyttede kirker |
| POST | `/loadOrCreate` | JWT | — | Finn eller opprett en bruker etter e-post/userId |
| POST | `/setDisplayName` | JWT | — | Oppdater brukerens fornavn og etternavn |
| POST | `/updateEmail` | JWT | — | Endre en brukers e-postadresse. Body: `{ email, userId?, code? }`. Når innringeren endrer sin egen adresse og serveren kan sende e-post, sender en forespørsel uten `code` en 6-sifret kode til den nye adressen og returnerer den uendrede brukeren med `codeSent: true`; gjentas den med `code` innen 15 minutter, gjennomføres endringen. 400 ved feil eller utløpt kode, 429 etter for mange koder eller forsøk |
| POST | `/updatePassword` | JWT | — | Endre brukerens passord (minst 6 tegn) |
| POST | `/updateOptedOut` | JWT | — | Sett en persons reservasjonsstatus |
| POST | `/sendInviteEmail` | JWT | People.Edit | Send en invitasjon til en person i denne kirken (`email`, `personName`, `contextName`). Knappen viser **Sign Up** for en person uten konto, og **Log In** for en eksisterende bruker. En bruker som aldri har logget inn, får i stedet en lenke **Set Your Password** som utløper etter 7 dager. Fast mal, så den teller ikke mot kirkens daglige grense for e-post. Den har egne grenser i stedet: 5 invitasjoner per dag til én adresse og 300 per dag for kirken (`429` etter det) |
| GET | `/search?term=` | JWT | Server.Admin | Søk i alle brukere etter navn/e-post |
| DELETE | `/` | JWT | — | Slett den innloggede brukerkontoen |

## Kirker

Basissti: `/membership/churches`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Last inn alle kirker for den innloggede brukeren |
| GET | `/current` | JWT | — | Innringerens egen kirke som `{ id, name, subDomain }`, for klienter som bare har et token. 404 hvis kirken ikke lenger finnes |
| GET | `/:id` | JWT | — | Hent kirke etter ID |
| GET | `/:id/getDomainAdmin` | JWT | — | Hent domeneadministratoren for en kirke |
| GET | `/:id/impersonate` | JWT | Server.Admin | Utgi deg for kirken (bare serveradministrator) |
| GET | `/all?term=` | JWT | Server.Admin | Søk i alle kirker (admin) |
| GET | `/search/?name=` | Public | — | Søk etter kirker på navn |
| GET | `/lookup/?subDomain=&id=` | Public | — | Slå opp en kirke etter underdomene eller ID |
| POST | `/` | JWT | Settings.Edit | Oppdater kirkeopplysninger |
| POST | `/add` | JWT | — | Registrer en ny kirke. Påkrevde felt: name, address1, city, state, zip, country |
| POST | `/search` | Public | — | Søk etter kirker på navn (POST-variant) |
| POST | `/select` | JWT | — | Velg/bytt til en kirke. Body: `{ churchId }` eller `{ subDomain }` |
| POST | `/:id/archive` | JWT | Server.Admin | Arkiver eller gjenopprett en kirke |
| POST | `/:id/emailApproval` | JWT | Server.Admin | Godkjenn at en kirke sender egen e-post (e-postmaler, oppfølging av skjemaer, e-post fra arbeidsflyter), eller trekk tilbake godkjenningen. Body: `{ approved }`. Setter eller fjerner kirkens `emailApprovedDate` og returnerer kirken. 404 hvis kirken ikke finnes |
| POST | `/byIds` | Public | — | Last inn flere kirker etter ID |
| DELETE | `/deleteAbandoned` | JWT | Server.Admin | Slett kirker som har vært forlatt i 7 dager eller mer |

## Campuser

Basissti: `/membership/campuses`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | List kirkens campuser, sortert etter navn |
| GET | `/:id` | JWT | — | Hent en campus etter ID |
| GET | `/public/:churchId` | Public | — | En kirkes campuser som bare `{ id, name }`, for offentlige campusfiltre, for eksempel gruppenettleseren |
| POST | `/` | JWT | Settings.Edit | Opprett eller oppdater campuser (batch). Felt: `name`, `address1`, `address2`, `city`, `state`, `zip`, `timezone`, `website` |
| DELETE | `/:id` | JWT | Settings.Edit | Slett en campus. Raden merkes som fjernet, og vises ikke lenger i noen av leseoperasjonene over |

## Grupper

Basissti: `/membership/groups`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | List alle grupper |
| GET | `/:id` | JWT | — | Hent gruppe etter ID |
| GET | `/search?campusId=&serviceId=&serviceTimeId=` | JWT | — | Søk etter grupper med gudstjenestefiltre |
| GET | `/my` | JWT | — | Hent grupper for den innloggede brukeren |
| GET | `/my/:tag` | JWT | — | Hent den innloggede brukerens grupper filtrert etter tagg |
| GET | `/tag/:tag` | JWT | — | Hent alle grupper med en bestemt tagg |
| GET | `/public/:churchId/:id` | Public | — | Hent en offentlig gruppe etter kirke og ID |
| GET | `/public/:churchId/tag/:tag` | Public | — | Hent offentlige grupper etter tagg |
| GET | `/public/:churchId/label?label=` | Public | — | Hent offentlige grupper etter etikett |
| GET | `/public/:churchId/slug/:slug` | Public | — | Hent en offentlig gruppe etter slug |
| GET | `/public/:churchId/list` | Public | — | List en kirkes grupper med taggen `standard`, uten arkiverte og konfidensielle. Sortert etter kategori og deretter navn, hver med sitt `memberCount` |
| GET | `/health/summary` | JWT | GroupMembers.View | En rad per `standard`-gruppe: `{ groupId, name, categoryName, memberCount, leaderCount, averageAge, femaleCount, maleCount, joins90, leaves90, churnRate90 }`. `joins90` og `leaves90` teller de siste 90 dagene, og `churnRate90` er avgangene som en prosentandel av gruppens størrelse ved starten av perioden |
| GET | `/:id/health` | JWT | GroupMembers.View or group leader | Helsedetaljer for én gruppe: `{ memberCount, leaderCount, averageAge, joins90, leaves90, churnRate90, monthly, demographics }`. `monthly` holder `{ month, joins, leaves }` for hver av de siste 12 kalendermånedene, og `demographics` holder fordelinger av `gender` og `ageGroups` for medlemmene |
| GET | `/:id/plans` | JWT | Group member, Groups.Edit, or Plans.Edit | Gudstjenesteplaner gruppen er koblet til gjennom [Tilknyttede grupper](#associated-groups) av innholdstypen `planType`, nyeste gudstjenestedato først. En kobling der `settings` er `past` eller `future`, begrenser planene til den siden av i dag. Returnerer 403 for en innringer som ikke er medlem og heller ikke har noen av rettighetene, og `[]` når ingen plantype er koblet |
| POST | `/` | JWT | Groups.Edit | Opprett eller oppdater grupper (genererer slug automatisk). Body er en matrise; `400` når den ikke er det, eller når en gruppe mangler både `name` og `slug` |
| DELETE | `/:id` | JWT | Groups.Edit | Slett en gruppe (sletter også underordnede team for tjenestegrupper) |

## Gruppemedlemmer

Basissti: `/membership/groupmembers`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | GroupMembers.View | Hent gruppemedlem etter ID |
| GET | `/` | JWT | GroupMembers.View* | List gruppemedlemmer. Filtrer med `?groupId=`, `?groupIds=` eller `?personId=`. *Også tillatt hvis brukeren er i gruppen eller spør etter sin egen personId, og for `?groupId=` i enhver ikke-konfidensiell gruppe når brukeren har Attendance.View eller Attendance.Edit (medlemmer under 13 år tas med for dem) |
| GET | `/my` | JWT | — | Hent den innloggede brukerens gruppemedlemskap |
| GET | `/basic/:groupId` | JWT | — (confidential groups: group member or GroupMembers.View) | Hent en grunnleggende medlemsliste for en gruppe (`id`, `groupId`, `personId`, `displayName`). For en konfidensiell gruppe må innringeren tilhøre den eller ha GroupMembers.View (ellers 401). Medlemmer som er kjent for å være under 13 år, utelates med mindre innringeren har GroupMembers.View, Attendance.View eller Attendance.Edit, eller leder gruppen |
| GET | `/public/leaders/:churchId/:groupId` | Public | — | Hent gruppeledere (offentlig) |
| GET | `/public/:churchId/:groupId` | Public | — | Hent en gruppes offentlige liste (minimale felt: `personId`, `displayName`, `leader`, bilde). Bare når gruppen velger det via `publicRoster` og ikke er arkivert eller konfidensiell; driver nettsidebyggerens `staffGrid`-element |
| POST | `/` | JWT | GroupMembers.Edit | Legg til eller oppdater gruppemedlemmer |
| POST | `/bulk-add` | JWT | GroupMembers.Edit | Legg flere personer til én gruppe. Body: `{ groupId, personIds }`. Personer som allerede er i gruppen, hoppes over, og resten blir med som ikke-ledere. Returnerer `{ success, addedIds, count, batchId }` (`addedIds` er person-ID-er) og sender `group.member.added` for hver. 400 når `groupId` eller `personIds` mangler. `batchId` kan angres gjennom [Batcher](#batches) |
| POST | `/bulk-remove` | JWT | GroupMembers.Edit | Fjern flere personer fra én gruppe. Body: `{ groupId, personIds }`. ID-er som ikke er i gruppen, ignoreres. Returnerer `{ success, removedIds, count, batchId }` (`removedIds` er person-ID-er) og sender `group.member.removed` for hver. 400 når `groupId` eller `personIds` mangler. `batchId` kan angres gjennom [Batcher](#batches) |
| POST | `/self` | JWT | — | Bli med i en gruppe som den innloggede personen. Body: `{ groupId }` (400 uten den). Fungerer bare når gruppens `joinPolicy` er `open`, som er standard. Returnerer 409 med `{ redirect: "request" }` når gruppen tar imot forespørsler om å bli med (bruk [Forespørsler om å bli med i gruppe](#group-join-requests)), 403 når gruppen er `closed`, er et tjenesteområde (merket `ministry`, uansett `joinPolicy`), eller er en konfidensiell gruppe som ikke tar imot forespørsler, 404 når den mangler eller er arkivert, og 401 når innringeren ikke har en personpost. En innringer som allerede er medlem, får det eksisterende medlemskapet tilbake. Sender `group.member.added` |
| DELETE | `/:id` | JWT | GroupMembers.Edit | Fjern et gruppemedlem |

## Forespørsler om å bli med i gruppe {#group-join-requests}

Basissti: `/membership/groupjoinrequests`

Forespørsler om å bli med i en gruppe der `joinPolicy` er `request`. En forespørsels `status` er `pending`, `approved`, `declined` eller `cancelled`.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/my` | JWT | — | Den innloggede personens forespørsler, nyeste først, hver med gruppens `id` og `name` i `group` |
| GET | `/group/:groupId` | JWT | GroupMembers.Edit or group leader | Ventende forespørsler for én gruppe, eldste først, hver med forespørerens navn, bilde og e-post i `person` |
| GET | `/pending` | JWT | GroupMembers.Edit | Alle ventende forespørsler i kirken, eldste først, med `person` og `group` |
| POST | `/` | JWT | — | Be om å bli med i en gruppe som den innloggede personen. Body: `{ groupId, message }` (ett enkelt objekt; `message` er valgfri og kuttes til 1 000 tegn). Returnerer 400 uten `groupId` eller når gruppen ikke tar imot forespørsler, 404 når gruppen mangler eller er arkivert, og 409 når innringeren allerede er medlem. En ny forespørsel mens en er ventende, returnerer den eksisterende. Varsler gruppens ledere og sender `group.member.requested` |
| POST | `/:id/approve` | JWT | GroupMembers.Edit or group leader | Godkjenn en ventende forespørsel: legger personen til i gruppen som ikke-leder, markerer forespørselen `approved`, varsler forespørseren, og sender `group.member.added`. 404 hvis den ikke finnes, 400 hvis den ikke lenger er ventende |
| POST | `/:id/decline` | JWT | GroupMembers.Edit or group leader | Avslå en ventende forespørsel og varsle forespørseren. Body: `{ declineReason }` (valgfri, kuttes til 500 tegn, og tas med i varselet). 404 hvis den ikke finnes, 400 hvis den ikke lenger er ventende |
| DELETE | `/:id` | JWT | Requester or GroupMembers.Edit | Avbryt en forespørsel. En ventende forespørsel markeres `cancelled` i stedet for å slettes, og en som allerede er avgjort, blir stående som den er. 404 hvis den ikke finnes |

## Tilknyttede grupper {#associated-groups}

Basissti: `/membership/associatedGroups`

Kobler en gruppe til en annen post via `contentType` og `contentId`. Plantyper for gudstjenester bruker det (`contentType` `planType`) for å avgjøre hvilke grupper som ser planene deres; se `GET /membership/groups/:id/plans`.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/content/:contentType/:contentId` | JWT | — | Gruppene koblet til én post, som `{ id, churchId, contentType, contentId, groupId, settings }`-rader |
| GET | `/group/:groupId?contentType=` | JWT | — | Postene koblet til én gruppe. `contentType` er valgfri og begrenser resultatet til én type |
| POST | `/` | JWT | Plans.Edit | Opprett eller oppdater koblinger (batch). Hvert element: `{ contentType, contentId, groupId, settings }`. På en `planType`-kobling begrenser `settings` med `past` eller `future` hvilke planer gruppen ser |
| DELETE | `/:id` | JWT | Plans.Edit | Slett en kobling |

## Husstander

Basissti: `/membership/households`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | People.View or People.Edit | List alle husstander |
| GET | `/:id` | JWT | People.View, People.Edit, or own household | Hent husstand etter ID |
| POST | `/` | JWT | People.Edit | Opprett eller oppdater husstander |
| DELETE | `/:id` | JWT | People.Edit | Slett en husstand |

## Henting fra husstand

Basissti: `/membership/householdpickup`

Personene på en husstands hentelist, hver med en `status` på `trusted` eller `notAuthorized`. Innsjekking leser listen, slik at en kiosk kan vise hvem som kan hente barn ved utsjekking.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:householdId` | JWT | People.View, People.Edit, Attendance.Checkin, or own household | List en husstands hentepersoner, sortert etter `status` og deretter `name` |
| POST | `/` | JWT | People.Edit | Opprett eller oppdater hentepersoner (batch). Hvert element: `{ householdId, name, status, personId, relationship, photoUrl, notes }`; `personId`, `relationship`, `photoUrl` og `notes` er valgfrie |
| DELETE | `/:id` | JWT | People.Edit | Slett en hentperson |

## Lister

Basissti: `/membership/lists`

Lagrede personlister. En liste lagrer et `rules`-tre, `{ match, conditions, groups }`, som serveren evaluerer for å finne personene: `match` er `all`, `any` eller `none`, og hver betingelse angir en `provider` (`person`, `group`, `form`, `field`, `giving`, `attendance` eller `list`). Se [Egendefinerte personfelt](../custom-fields.md#filtering-people-and-saved-lists) for betingelsene for egendefinerte felt. En liste der `scope` er `private`, tilhører personen som laget den; alle andre får 404 for den.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | People.View | List lagrede lister, sortert etter kategori og deretter navn, hver med `createdByPersonName`. Andres private lister utelates |
| GET | `/:id` | JWT | People.View | Hent en liste etter ID. 404 hvis den ikke finnes, eller er en annens private liste |
| GET | `/:id/people` | JWT | People.View | Evaluer listens regler og returner de samsvarende personene. 400 hvis listen ikke har noen `rules`. En liste der reglene filtrerer på gaver, krever også Donations.View (401 uten den) |
| POST | `/preview` | JWT | People.View | Evaluer regler uten å lagre en liste, og returner de samsvarende personene. Body: `{ rules, householdInclusion }`; `rules` er påkrevd (400). Regler som filtrerer på gaver, krever også Donations.View (401 uten den) |
| POST | `/` | JWT | People.Edit | Opprett eller oppdater lister (batch). Felt: `name`, `category`, `rules`, `conditions`, `scope` (`org` som standard, eller `private`), `householdInclusion` (`none` som standard, `children` eller `household`), `autoRefresh`, `notifyOnChange` og `actions`. Oppretteren settes når listen opprettes og endres ikke. Regler som filtrerer på gaver, krever også Donations.View (401 uten den), og oppdatering av en liste innringeren ikke kan se, gir 404 |
| DELETE | `/:id` | JWT | People.Edit | Slett en liste og dens lagrede medlemmer. 404 for andres private liste |

## Personfelt

Basissti: `/membership/personfields`

Definisjonene av en kirkes egendefinerte personfelt. Se [Egendefinerte personfelt](../custom-fields.md) for feltypene, verdiformatene og hvordan du filtrerer personer etter dem.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | People.View | List kirkens egendefinerte personfelt, sortert etter `sort` og deretter `name`. Felt der innringeren ikke oppfyller sin egen `permissions.view`, utelates |
| POST | `/` | JWT | People.Edit | Opprett eller oppdater felt (batch). Hvert element: `{ name, fieldType, choices, sort }`. En oppdatering erstatter alle egenskaper, så hvis du utelater `choices`, fjernes de. Endring av et felt som en tilpasningspakke eier, eller et felt med egne tillatelser, krever Settings.Edit (403 ellers) |
| DELETE | `/:id` | JWT | People.Edit | Slett et felt og alle verdier lagret for det. Et felt som en tilpasningspakke eier, arkiveres i stedet (verdiene beholdes), og krever Settings.Edit |

Siden november 2026 lagres disse personfeltene som [egendefinerte felt](#custom-fields) med `entityType` `person`, så denne ressursen og `/personfieldvalues` fungerer fortsatt sammen med de nye.

## Verdier for personfelt

Basissti: `/membership/personfieldvalues`

Hva hver person har lagret for hvert egendefinerte felt, alltid som en streng. Se [Egendefinerte personfelt](../custom-fields.md#field-values).

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/person/:personId` | JWT | People.View | Alle egendefinerte feltverdier lagret for én person |
| GET | `/field/:fieldId` | JWT | People.View | Ett felts verdi for alle personer som har en |
| POST | `/` | JWT | People.Edit | Sett eller fjern verdier (batch). Hvert element: `{ personId, fieldId, value }`. Verdier matches på person og felt, så en verdi som allerede finnes, erstattes, og en tom `value` sletter den. Returnerer alle verdier som nå er lagret for hver person i forespørselen |

## Tilpasninger

Basissti: `/membership/customizations`

En kirkes tilpasningspakker: JSON-manifester som erklærer egendefinerte felt og plasserer dem på B1 Admin-skjermer. Se [Tilpasninger](../../../b1-admin/settings/customizations.md) for manifestformatet.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/active` | JWT | — | Kirkens aktiverte pakker i rekkefølge, for gjengivelse. Sender en svak ETag, så et uendret sett kommer tilbake som 304 |
| GET | `/` | JWT | Settings.Edit | Alle pakker med siste versjon, aktiveringsstatus og rekkefølge |
| GET | `/:packId/history` | JWT | Settings.Edit | Alle lagrede versjoner av én pakke |
| POST | `/validate` | JWT | Settings.Edit | Sjekk et manifest uten å lagre det. Body: `{ manifest }` (et objekt) eller `{ manifestJson }` (en streng), pluss en valgfri `packId`. Returnerer `{ valid, errors, warnings, impact }`, der `impact` oppsummerer hva publisering ville endre sammenlignet med pakkens siste versjon |
| POST | `/publish` | JWT | Settings.Edit | Valider og lagre en ny versjon. Body som for `/validate`, pluss valgfri `name` og `sort`. 400 med feilene når den er ugyldig. Publisering oppretter eller oppdaterer pakkens felt, og arkiverer felt den ikke lenger erklærer (verdiene beholdes). Returnerer `{ customization, impact, warnings, fieldSync }` |
| POST | `/reorder` | JWT | Settings.Edit | Sett rekkefølgen på pakkene. Body: `{ packIds }`. Senere pakker vinner når to pakker definerer det samme |
| POST | `/:packId/toggle` | JWT | Settings.Edit | Aktiver eller deaktiver en pakke. Body: `{ enabled }` |
| POST | `/:packId/rollback/:version` | JWT | Settings.Edit | Lagre en tidligere versjon som pakkens nyeste versjon |
| POST | `/trigger-webhook` | JWT | Object view, plus the action's `permissions` | Utløs en pakkes webhook-handling for én post. Body: `{ webhookKey, entityType, entityId, packId? }`. Leverer en `customization.action`-hendelse til kirkens aktive [webhook](#webhooks) med den nøkkelen. 403 når ingen aktivert pakke har handlingen på skjermene for det objektet, 404 når ingen passende webhook er satt opp |
| DELETE | `/:packId` | JWT | Settings.Edit | Slett en pakke og dens historikk. Felt som bare den pakken definerte, arkiveres; verdiene beholdes |

## Egendefinerte felt {#custom-fields}

Basissti: `/membership/customfields`

Definisjoner av egendefinerte felt på alle objekttyper (`person`, `group`, `fund`, `donation`, `campaign` og de andre som er oppført i [Tilpasninger](../../../b1-admin/settings/customizations.md#objects-and-native-fields)). Tilgangen følger objektets egne visnings- og redigeringstillatelser, og et felts `config.permissions` kan snevre den ytterligere inn.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/?entityType=&includeArchived=` | JWT | Object view | Kirkens felt, for én objekttype eller for alle typer innringeren kan se. Arkiverte felt utelates med mindre `includeArchived=true`. 400 for en ukjent `entityType` |
| POST | `/` | JWT | Object edit | Opprett eller oppdater ett felt eller en matrise av dem. Et element uten `id` samsvarer med et eksisterende felt etter `entityType` og nøkkel. Felt en pakke eier, og et felts `config.permissions` eller `config.memberApp`, krever Settings.Edit |
| DELETE | `/:id?purge=` | JWT | Object edit | Arkiver et felt (verdiene beholdes). `purge=true` (Settings.Edit) sletter feltet og alle verdiene |

## Egendefinerte feltverdier

Basissti: `/membership/customfieldvalues`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/self` | JWT | — | Den innloggede personens egne verdier for personfeltene merket `memberApp`: `{ fields, values }`. Hvert felt har `key`, `label`, `type`, `mode` (`view` eller `edit`) og innstillingene for inndata; `values` kobler en feltnøkkel til den lagrede teksten. 401 når innloggingen ikke har en tilknyttet person |
| POST | `/self` | JWT | People.EditSelf | Angi den innloggede personens egne verdier. Body: `[{ fieldKey, value }]`, kun for felt merket `edit`. Hvert element kontrolleres før noe skrives (400 på det første problemet). 403 når kirken har en godkjenningsgruppe for katalogen; send en `directoryUpdate`-oppgave med `custom.<key>`-rader i stedet. Returnerer samme form som `GET /self` |
| GET | `/:entityType/:entityId` | JWT | Object view | Alle verdier innringeren kan se for én post |
| POST | `/query` | JWT | Object view | Verdier for mange poster samtidig. Body: `{ entityType, entityIds, fieldKeys? }` |
| POST | `/` | JWT | Object edit | Sett eller fjern verdier (ett element eller en matrise). Hvert element sjekkes mot objektets og feltets redigeringstillatelse før noe skrives |

## Roller

Basissti: `/membership/roles`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Roles.View | Hent rolle etter ID |
| GET | `/church/:churchId` | JWT | Roles.View | Hent alle roller for en kirke. Hver rolle inkluderer `memberCount`, antallet ulike brukere i den |
| POST | `/` | JWT | Roles.Edit | Opprett eller oppdater roller |
| DELETE | `/:id` | JWT | Roles.Edit | Slett en rolle (fjerner også dens tillatelser og medlemmer) |

## Rollemedlemmer

Basissti: `/membership/rolemembers`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/roles/:id` | JWT | Roles.View | Hent medlemmer for en rolle. Legg til `?include=users` for å ta med brukerdetaljer |
| POST | `/` | JWT | Roles.Edit | Legg medlemmer til en rolle (oppretter brukeren hvis e-posten ikke finnes) |
| DELETE | `/:id` | JWT | Roles.View | Fjern et rollemedlem |
| DELETE | `/self/:churchId/:userId` | JWT | — | Fjern deg selv fra en kirke |

## Rolletillatelser

Basissti: `/membership/rolepermissions`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/roles/:id` | JWT | Roles.View | Hent tillatelser for en rolle (bruk `null` som ID for rollen «Everyone») |
| POST | `/` | JWT | Roles.Edit | Opprett eller oppdater rolletillatelser. `400` for en `Lessons`-tillatelse (redigering av Lessons.church-katalogen) med mindre innringeren er serveradministrator; en menighets egen `Schedules`-tillatelse er tillatt |
| DELETE | `/:id` | JWT | Roles.Edit | Slett en rolletillatelse |

## Tillatelser

Basissti: `/membership/permissions`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Hent hele listen over tilgjengelige tillatelser |

Hvert element har `apiName`, `section` (innholdstype), `action`, og etikettene `displaySection` / `displayAction` som B1Admins rolleredigerer viser. Nylige tillegg: `MembershipApi` / `People` / `View Names` (**View People Names Only**, under People and Groups) og `GivingApi` / `Donations` / `Enter` (**Enter Donations**, under Donations; se [Gavebatcher](./giving.md#donation-batches)).

## Skjemaer

Basissti: `/membership/forms`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Forms.Admin or Forms.Edit | List alle skjemaer (administratorer ser alle; redaktører ser tildelte og ikke-medlemsskjemaer) |
| GET | `/:id` | JWT | Form access | Hent et skjema etter ID |
| GET | `/archived` | JWT | Forms.Admin or Forms.Edit | List arkiverte skjemaer |
| GET | `/group/:groupId` | JWT | Group member, group leader, or Forms.Admin | Frittstående skjemaer koblet til gruppen (`forms.groupId`), uten arkiverte, sortert etter navn. Returnerer `id`, `name`, `description` og `open` (innenfor tilgjengelighetsvinduet). Medlemmer får bare åpne skjemaer; ledere og skjemaadministratorer får også lukkede. Driver gruppesidens koblede skjemaer |
| GET | `/standalone/:id?churchId=` | JWT | — | Hent et frittstående skjema (begrensede skjemaer krever autentisering) |
| POST | `/` | JWT | Forms.Admin or Forms.Edit | Opprett eller oppdater skjemaer. Frittstående skjemaer godtar en valgfri `photoUrl` (toppbilde vist over skjemaet) og `groupId` (koblet gruppe) |
| POST | `/duplicate/:id` | JWT | Form access | Kopier et skjema og dets spørsmål, og returner det nye skjemaet. Kopien får originalens navn med ` (Copy)` lagt til og er ikke arkivert, og hvert kopiert spørsmåls `showIf`-betingelse peker på det kopierte spørsmålet det avhenger av |
| DELETE | `/:id` | JWT | Form access | Slett et skjema |

## Skjemainnsendinger

Basissti: `/membership/formsubmissions`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Forms.Admin or Forms.Edit | List innsendinger. Filtrer med `?personId=` eller `?formId=` |
| GET | `/my?include=questions,answers` | JWT | — | Selvbegrenset: opptil 50 frittstående skjemainnsendinger (ikke personskjemaer) som den innloggede medlemmet sendte inn, eller som er koblet til personen deres (`contentType` `person`, `contentId` = deres person-ID, for eksempel etter en endring gjort av en administrator), nyeste først, hver med `form.name`. `include` legger til hvert skjemas spørsmål og innsendingens svar. Returnerer `401` hvis brukeren ikke er koblet til en person. Driver seksjonen **My Forms** på B1 Me-siden |
| GET | `/group/:groupId` | JWT | Leader of the group | Svar for gruppens ledere: én oppføring per koblet skjema og per gruppehendelse med et påmeldingsskjema, hver med `form`, `event` (`id`, `title`, `start`; bare for hendelsesoppføringer), `questions` og `submissions` (med `answers` og `personName`, `null` når de er anonyme) |
| GET | `/:id` | JWT | Forms.Admin, Forms.Edit, or view access | Hent innsending etter ID. Legg til `?include=form,questions,answers`. Ledere av skjemaets koblede gruppe, og ledere av gruppen en arrangementspåmelding tilhører, kan også lese den |
| GET | `/formId/:formId` | JWT | Skjematilgang (visning) | Hent alle innsendinger for et skjema (inkluderer skjema, spørsmål, svar og `personName`: personen innsendingen gjelder eller kommer fra, null når den ikke er kjent). Ledere av skjemaets koblede gruppe har visningstilgang |
| POST | `/` | JWT | — | Send inn skjemasvar (håndterer begrensede og ubegrensede skjemaer, og sender e-postvarsler). Når skjemaet har `autoCreatePerson`, finner eller oppretter den en Guest-person etter e-post og kobler innsendingen; når skjemaet også har en `groupId`, legges den personen til i gruppen; når `followUpSubject`/`followUpBody` er satt, sendes en malbasert oppfølgings-e-post til den som sendte inn. Med mindre innringeren kan administrere skjemaet, settes `submittedBy` alltid til den innloggede medlemmets person (eller tomt for anonyme innsendinger) |
| POST | `/:id/person` | JWT | Form access | Koble en innsending til en person, eller frakoble den. Body: `{ personId }`. Med en person-ID (400 hvis personen ikke er i kirken) blir innsendingens `contentType` `person` og `contentId` personens ID. Med `null` går innsendingen tilbake til `contentType` `form` med skjemaets ID som `contentId`, og `submittedBy` fjernes. I begge tilfeller registreres innringeren som `revisedBy`. Returnerer den oppdaterte innsendingen; 404 hvis den ikke finnes |
| DELETE | `/:id` | JWT | Forms.Admin or Forms.Edit | Slett en innsending og dens svar |

## Spørsmål

Basissti: `/membership/questions`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Form access | List spørsmål for et skjema. Krever `?formId=` |
| GET | `/:id` | JWT | Form access | Hent et spørsmål etter ID |
| GET | `/unrestricted?formId=` | JWT | — | Hent spørsmål for et ubegrenset skjema |
| GET | `/sort/:id/up` | JWT | — | Flytt et spørsmål opp i sorteringsrekkefølgen |
| GET | `/sort/:id/down` | JWT | — | Flytt et spørsmål ned i sorteringsrekkefølgen |
| POST | `/` | JWT | Form access | Opprett eller oppdater spørsmål (tildeler sorteringsrekkefølge automatisk) |
| DELETE | `/:id?formId=` | JWT | Form access | Slett et spørsmål |

## Svar

Basissti: `/membership/answers`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Forms.Admin or Forms.Edit | List svar. Filtrer med `?formSubmissionId=` |
| POST | `/` | JWT | Forms.Admin or Forms.Edit | Opprett eller oppdater svar |

## Medlemstillatelser

Basissti: `/membership/memberpermissions`

Styrer hvert medlems tilgang til bestemte skjemaer.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Form access | Hent en medlemstillatelse etter ID |
| GET | `/member/:id` | JWT | Form access | Hent alle skjematillatelser for et medlem |
| GET | `/form/:id` | JWT | Form access | Hent alle medlemstillatelser for et skjema |
| GET | `/form/:id/my` | JWT | Form access | Hent den innloggede brukerens tillatelse for et skjema |
| POST | `/` | JWT | Form access | Opprett eller oppdater medlemstillatelser |
| DELETE | `/:id?formId=` | JWT | Form access | Slett en medlemstillatelse |
| DELETE | `/member/:id?formId=` | JWT | Form access | Slett alle tillatelser for et medlem på et skjema |

## Innstillinger

Basissti: `/membership/settings`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Settings.Edit | Hent alle innstillinger for kirken |
| GET | `/public/:churchId` | Public | — | Hent offentlige innstillinger for en kirke |
| GET | `/public/:churchId/app-theme` | Public | — | Kirkens app-tema: verdien av dens offentlige `appTheme`-innstilling, tolket som JSON. Returnerer `{}` når innstillingen mangler, ikke er offentlig, eller ikke er gyldig JSON |
| GET | `/public/:churchId/checkin-theme` | Public | — | Kirkens innsjekkingstema: verdien av dens offentlige `checkinTheme`-innstilling, tolket som JSON. Returnerer `{}` når innstillingen mangler, ikke er offentlig, eller ikke er gyldig JSON |
| POST | `/` | JWT | Settings.Edit | Lagre innstillinger (støtter opplasting av bilde som base64) |
| DELETE | `/:id` | JWT | Settings.Edit | Slett en innstilling etter ID |

## Domener

Basissti: `/membership/domains`

Rutene `authorize`, `hostmap`, `caddy` og `caddy/init` finnes for det egendefinerte domene-proxyet og for dem som driver den, ikke for klientappene. Se [Caddy-proxy for egendefinerte domener](../../deployment/caddy-proxy.md) for hvordan proxyen bruker dem.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | List alle domener |
| GET | `/:id` | JWT | — | Hent domene etter ID |
| GET | `/lookup/:domainName` | JWT | Own church's domain, or Server.Admin | Slå opp et domene etter navn. Returnerer `{}` når domenet ikke er registrert, og også når det tilhører en annen kirke, med mindre innringeren har Server.Admin |
| GET | `/public/lookup/:domainName` | Public | — | Offentlig domeneoppslag etter navn |
| GET | `/public/owner/:domainName?churchId=` | Public | — | Ja/nei-sjekk på at et domene tilhører en kirke: `{ owned: true }` når domenet er registrert på `churchId`, ellers `{ owned: false }`. Den returnerer aldri den eiende kirken |
| GET | `/health/check` | Internal or JWT | Server.Admin (JWT callers) | Kjør helsesjekk på domener som ikke er sjekket. Trenger en `x-internal-key`-header som samsvarer med serverens interne API-nøkkel, eller et JWT med Server.Admin (ellers 401) |
| GET | `/authorize?domain=` | Public | — | Kalles av Caddy-proxyen for å spørre om et vertsnavn er et registrert egendefinert domene. Returnerer 200 `{ authorized: true }` når verten (eller, for en `www.`-vert, dens rene domene) finnes i domenetabellen, og 404 ellers. Caddy leser bare statuskoden |
| GET | `/hostmap` | Internal or JWT | Server.Admin (JWT callers) | Kalles av proxyens synkroniseringsoppgave, som ikke har et JWT. Returnerer `text/plain`: én sortert, de-duplisert linje per registrert domene, med domenet og verten det serveres fra. Trenger en `x-internal-key`-header som samsvarer med serverens interne API-nøkkel, eller et JWT med Server.Admin. |
| GET | `/caddy` | Internal or JWT | Server.Admin (JWT callers) | For driftsansvarlige. Bygger proxyens rutliste på nytt fra de registrerte domenene, sender den til Caddys admin-API når serveren har et konfigurert, og returnerer den genererte konfigurasjonen som JSON. Trenger en samsvarende `x-internal-key`-header eller et JWT med Server.Admin (ellers 401) |
| GET | `/caddy/init` | Internal or JWT | Server.Admin (JWT callers) | For driftsansvarlige. Skriver Caddys grunnkonfigurasjon (sertifikatlagring, TLS-policy, HTTPS-proxyserveren og HTTP-omdirigeringsserveren) gjennom admin-API-et og returnerer `{ success, results }`, med `error` og `step` lagt til ved feil. Gjør ingenting når serveren ikke har et Caddy admin-API konfigurert. Samme vakt som `/caddy` |
| POST | `/` | JWT | Settings.Edit | Opprett eller oppdater domener (utløser oppdatering av Caddy) |
| DELETE | `/:id` | JWT | Settings.Edit | Slett et domene |

## Nettsteder

Basissti: `/membership/sites`

Ekstra nettsteder for en kirke, hver med sitt eget underdomene. Et domene peker til et nettsted gjennom sin `siteId`.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | List kirkens nettsteder, sortert etter navn |
| POST | `/` | JWT | Settings.Edit | Opprett eller oppdater nettsteder (batch). Hvert element trenger et `name` og et `subDomain` med bare små bokstaver og tall (det gjøres om til små bokstaver og trimmes først). Underdomener for kirker og nettsteder deler ett navnerom, så et underdomene som allerede er i bruk av en kirke eller et annet nettsted, avvises. Hvis ett element feiler, lagres ingenting, og svaret er 400 med en `errors`-matrise |
| DELETE | `/:id` | JWT | Settings.Edit | Slett et nettsted sammen med nettstedsinnholdet som hører til det (sider, blokker, lenker og globale stiler), og fjern `siteId` fra domenene som pekte til det |

## Brukerkirke

Basissti: `/membership/userchurch`

Håndterer koblingen mellom brukere og kirker.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/userid/:userId` | JWT | — | Hent bruker-kirke-post etter bruker-ID |
| GET | `/personid/:personId` | JWT | — | Hent e-post for en persons koblede bruker |
| GET | `/logins` | JWT | People.View | Hver innlogging knyttet til en person i menigheten, eldste konto først: `[{ personId, email, registrationDate }]` |
| GET | `/user/:userId` | JWT | Server.Admin | Last inn alle kirker for en bruker |
| POST | `/` | JWT | — | Opprett en bruker-kirke-kobling |
| PATCH | `/:userId` | JWT | — | Oppdater sist brukt-tidspunkt og logg tilgangen |
| DELETE | `/record/:userId/:churchId/:personId` | JWT | — | Slett en bruker-kirke-post |

## Synlighetsinnstillinger

Basissti: `/membership/visibilityPreferences`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/my` | JWT | — | Hent den innloggede brukerens synlighetsinnstillinger |
| POST | `/` | JWT | — | Lagre synlighetsinnstillinger (synlighet for adresse, telefon og e-post) |

## Spørring

Basissti: `/membership/query`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| POST | `/members` | JWT | — | Søk etter medlemmer med naturlig språk ved hjelp av AI. Body: `{ text, subDomain, siteUrl }` |

## Palett

Basissti: `/membership/palette`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Søkeindeksen bak B1Admins kommandopalett: `{ items }`, der hvert element er `{ n, a, t, u }` (navn, valgfrie aliaser, type og målsti). `t` er `do` (en handling), `jump` (en side), `person`, `group`, `plan` eller `fund`. Bare det innringeren kan åpne, er med: personer krever People.View, planer krever Plans.Edit eller medlemskap i en tjenestegruppe, fond krever Donations.ViewSummary, og handlings- og sideoppføringene følger innringerens øvrige tillatelser. Grupper er alltid med |

## Klientfeil

Basissti: `/membership/clientErrors`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| POST | `/` | JWT | — | Logg en feil på klientsiden |

## Webhooks {#webhooks}

Basissti: `/membership/webhooks`

Administrer en kirkes utgående webhook-abonnementer og se på leveringene deres. Se [Webhooks](../webhooks.md) for hendelseskatalogen, payload-formatet, signaturer, konnektortyper og reglene for nye forsøk.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Settings.Edit | List kirkens webhooks, nyeste først. Signeringshemmeligheten `secret` utelates |
| GET | `/events` | JWT | Settings.Edit | De gyldige hendelsesnavnene, som `{ groups, all }`: `groups` kobler hver entitet til sine hendelser, og `all` er den flate listen |
| GET | `/:id` | JWT | Settings.Edit | Hent én webhook, uten dens `secret`. 404 hvis den ikke finnes |
| GET | `/:id/deliveries` | JWT | Settings.Edit | Webhookens 50 siste leveringer, nyeste først |
| GET | `/deliveries/:deliveryId` | JWT | Settings.Edit | Én levering, med payloaden som ble sendt og svaret som ble mottatt. 404 hvis den ikke finnes |
| POST | `/` | JWT | Settings.Edit | Opprett (uten `id`) eller oppdater (med `id`) én webhook. Body er ett enkelt objekt, ikke en matrise: `{ name, url, events, active, connectorType, connectorConfig }`. `events` trenger minst ett gyldig hendelsesnavn, og `url` må være en offentlig `https`-adresse (ellers 400). `connectorType` er `standard` (standard), `slack`, `discord` eller `mailchimp`. Signeringshemmeligheten `secret` finnes i svaret bare når webhooken opprettes, og ikke for en `mailchimp`-webhook. 404 ved oppdatering av en webhook som ikke finnes |
| POST | `/:id/test` | JWT | Settings.Edit | Send en prøvehendelse nå, og returner leveringen med dens `responseStatus` og `responseBody`. Body: `{ event }` (valgfri; når den ikke er en av webhookens hendelser, brukes den første abonnerte hendelsen). For en `mailchimp`-webhook sjekkes de lagrede legitimasjonene i stedet. 404 hvis den ikke finnes |
| POST | `/:id/regenerate-secret` | JWT | Settings.Edit | Erstatt signeringshemmeligheten og returner `{ id, secret }`. Dette er den eneste gangen den nye verdien returneres. 404 hvis den ikke finnes |
| POST | `/deliveries/:deliveryId/redeliver` | JWT | Settings.Edit | Legg en ny levering i kø med samme hendelse og payload som en tidligere, og returner den. 404 hvis den ikke finnes |
| DELETE | `/:id` | JWT | Settings.Edit | Slett en webhook |

## Revisjonslogger

Basissti: `/membership/auditlogs`

Revisjonsloggen registrerer hvem som endret hva. Hver oppføring har `userId`, `category`, `action`, `entityType`, `entityId`, `details` (en JSON-streng), `ipAddress`, `module`, `batchId` og `created`.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/?category=&module=&userId=&entityType=&entityId=&startDate=&endDate=&limit=&offset=` | JWT | Settings.Edit | Søk i kirkens revisjonslogg, nyeste først. Alle filtrene er valgfrie. Returnerer `{ logs, count, limit, offset }`, der `count` er totalt antall oppføringer som samsvarer. `limit` er standard 100 og begrenses til 1 000 |
| GET | `/person/:personId?limit=&offset=` | JWT | Settings.Edit | Oppføringer for én ID, nyeste først: de der `entityType` er `person` og `entityId` er ID-en, pluss de der `userId` er ID-en. `limit` er standard 100 og begrenses til 1 000 |

## Batcher {#batches}

Basissti: `/membership/batches`

En batch samler en serie endringer slik at de kan gjennomgås og angres samlet. Åpne en med `POST /`, send id-en i en `X-Batch-Id`-header på hver lagring eller sletting, og fullfør den deretter. Så lenge headeren er med, lagrer API-et et bilde av før og etter for hver post forespørselen berører. Bare ruter som kan angres, godtar headeren (andre returnerer 400 `Route is not batch-capable`), og en batch som er ukjent, lukket eller tilhører en annen kirke, returnerer 403. Batchrutene for personer og gruppemedlemmer åpner og fullfører sin egen batch, og returnerer dens `batchId`.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Settings.Edit | List kirkens batcher, nyeste først (opptil 500) |
| GET | `/:id/results` | JWT | Batch owner or Settings.Edit | `{ batch, rows }`: batchen og revisjonsloggoppføringene som ble registrert under den, eldste først. 404 hvis den ikke finnes |
| POST | `/` | JWT | — | Åpne en batch som eies av innringeren. Body: `{ label, source }` (begge valgfrie). Returnerer batchen med dens `id` og en `status` på `open` |
| POST | `/:id/complete` | JWT | Batch owner or Settings.Edit | Lukk en åpen batch og lagre hvor mange oppføringer den registrerte. 400 hvis batchen ikke er åpen, 404 hvis den ikke finnes |
| POST | `/:id/undo` | JWT | Batch owner or Settings.Edit | Reverser en fullført batch. Hver post går tilbake til slik den var før batchen, og en post som er endret igjen siden da, hoppes over. Returnerer `{ restored, skippedConflicts, failed, status }`, der `status` er `undone` eller `partial`. 400 hvis batchen ikke er fullført eller ble opprettet for mer enn 30 dager siden, 404 hvis den ikke finnes |

## GDPR

Basissti: `/membership/gdpr`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/people/:personId/export` | JWT | Domain.Admin | Alt som er lagret om én person, på tvers av alle moduler, som ett enkelt JSON-objekt: personen og husstanden, grupper og forespørsler om å bli med, synlighetsinnstillinger, egendefinerte feltverdier, skjematillatelser og -innsendinger (med svar), gaver og betalingsposter, besøk, enheter, varsler, notater, tjenesteoppdrag, blokkeringsdatoer og oppgaver, påmeldinger, RSVP-er og bestillinger for hendelser, og dokumenter. Private meldinger er ikke med. Konfidensielle notater tas bare med når innringeren også har People.ViewConfidentialNotes; `confidentialNotesIncluded` sier om de ble tatt med |
| DELETE | `/people/:personId/anonymize` | JWT | Domain.Admin | Slett en persons personopplysninger. Personposten består, men gis nytt navn (fornavn `Anonymized`, etternavn `User`), mister kontakt- og personlige felt, og merkes som fjernet og reservert. Gruppemedlemskap, betalingsmetoder og abonnementer, enheter, varsler, private meldinger, tjenesteoppdrag, blokkeringsdatoer, påmeldinger, dokumenter og bildet slettes. Gaver og besøk beholdes uten personen, og teksten i meldinger personen har skrevet, tømmes. Personens innlogging fjernes fra denne kirken, og slettes når ingen andre kirker bruker den. Returnerer 400 når personen er kirkens eneste domeneadministrator. Sender `person.destroyed`. Dette kan ikke reverseres |

## Serverhelse {#server-health}

Basissti: `/membership/serverHealth`

Diagnostikk for den som driver serveren, brukt av serveradministratorsiden. Alle ruter krever tillatelsen Server.Admin, som ingen kirkerolle eller API-nøkkelomfang gir.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Server.Admin | Konfigurasjonssjekkliste: `{ environment, groups }`, der hver gruppe lister elementer som `{ key, label, configured, detail }`. Den sier om hver innstilling er til stede (hemmeligheter, e-post, lagring, nøkler til tredjeparter, modul-URL-er, databaseforbindelser), og returnerer aldri verdien til en hemmelighet. `detail` inneholder bare ikke-hemmelige navn, som miljø, e-postsystem og fillager |
| GET | `/jobs` | JWT | Server.Admin | Status for planlagte jobber: `{ latest, recentFailures }`, siste kjøring av hver jobb og de 25 siste mislykkede kjøringene |
| GET | `/today` | JWT | Server.Admin | Problemer som må håndteres av en person nå: `{ jobs: { problems, recorded, githubUnknown } }`. `problems` lister planlagte jobber som har stoppet eller fortsetter å feile, som `{ job, runsOn, lastSuccess? }` (`runsOn` er `AWS` eller `GitHub`), `recorded` er `false` når ingen jobb har kjørt ennå, og `githubUnknown` er `true` når GitHub ikke kunne spørres |
| GET | `/migrations` | JWT | Server.Admin | Beholdt for eksisterende klienter. Returnerer `{ environment, storage: "sqlite", modules: [] }`. API-et oppgraderer sine egne databasefiler, så det er ingenting å liste eller kjøre |

## Relaterte sider

- [Autentisering og tillatelser](./authentication.md) — Innloggingsflyt, JWT, OAuth og tillatelsesmodell
- [Oppmøteendepunkter](./attendance.md) — Sporing av gudstjenester og besøk
- [Modulstruktur](../module-structure.md) — Mønstre for kodeorganisering
