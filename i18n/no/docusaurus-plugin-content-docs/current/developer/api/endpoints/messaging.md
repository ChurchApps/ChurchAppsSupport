---
title: "Endepunkter for meldinger"
description: "Referanse for ChurchApps' endepunkter for meldings-API: samtaler, regler for tilgang til notater, varsler, påminnelser, web push, tekst, e-postmaler og enheter."
---

# Endepunkter for meldinger

<div class="article-intro">

Meldingsmodulen håndterer sanntidssamtaler, chatmeldinger, push-varsler (mobil og web push i nettleser), planlagte påminnelser, levering av SMS og e-post, WebSocket-tilkoblinger, private meldinger, registrering av enheter og leverandører for tekstmeldinger. Den gir kommunikasjonslaget som brukes på tvers av alle ChurchApps-applikasjoner, både for direktesendingschat og for asynkrone varsler.

</div>

**Basisbane:** `/messaging`

## Samtaler {#conversations}

Basisbane: `/messaging/conversations`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|---------|------------|-------------|
| GET | `/timeline/ids?ids=` | JWT | — | Laster samtaler etter kommaseparerte id-er, med første og siste meldinger |
| GET | `/messages/:contentType/:contentId` | JWT | — | Laster samtaler for innhold med paginerte meldinger (`?page=&limit=`) |
| GET | `/posts` | JWT | — | Hent innleggssamtaler for den innloggede brukerens grupper. Private meldingstråder tas aldri med |
| GET | `/posts/group/:groupId` | JWT | — | Henter innleggsamtaler for en bestemt gruppe |
| GET | `/notes/feed?section=&limit=&before=` | JWT | — | Nyeste notater på tvers av alle poster, for siden Notater i B1 Admin. `section` er `people`, `groups`, `events` eller `workflows` (400 ellers). `limit` er 25 som standard (maks 100). `before` er markøren fra forrige side. Hvert notat må fortsatt oppfylle regelen for sin egen type (tillatelsen People Edit / konfidensielle notater, ledere av gruppen, arrangementsseere, seere av arbeidsflytkort), så kallere ser bare notater de ville kunne åpne. Notatteksten kuttes til 300 tegn |
| GET | `/eventRequests/counts?eventIds=` | JWT | — | Antall meldinger i diskusjonene om arrangementsforespørsler: én rad `{ eventId, postCount }` per forespørsel som har en tråd. Opptil 200 kommaseparerte arrangements-id-er. Kalenderansvarlige (Content Edit eller Calendars Admin) får alle id-er; andre får bare forespørslene de selv har sendt inn |
| GET | `/current/:churchId/:contentType/:contentId` | Public | — | Henter eller oppretter gjeldende samtale for innhold (dekrypterer contentId automatisk) |
| GET | `/:churchId/:contentType/:contentId` | Public | — | Laster samtaler etter innholdstype og id |
| GET | `/:churchId/:id` | Public | — | Laster én samtale etter id |
| POST | `/` | JWT | — | Opprett eller oppdater samtaler (batch). For å starte en med en `groupId`, må innringeren tilhøre den gruppen eller ha `content.edit` |
| POST | `/start` | JWT | — | Start en ny samtale med en innledende kommentarmelding. Samme regler som `POST /` |
| POST | `/ensure` | JWT | — | Henter eller oppretter det offentlige chatrommet for direktesending for den innloggede menighetens samtale. Body: `{ contentType, contentId }`, der `contentType` må være `streamingLive`. Returnerer gjeldende samtale for `contentId`, og oppretter den (offentlig, anonyme innlegg tillatt) hvis det ikke finnes noen. `401` uten innlogget bruker, for en annen `contentType`, eller når `contentId` mangler |
| DELETE | `/:churchId/:id` | JWT | `content.edit` | Sletter en samtale |

### Tilgangskontroll for private meldinger {#private-message-access-control}

Samtaler med `contentType: "privateMessage"` kan bare leses og skrives til av de to personene i dem. Ingen tillatelse gir tilgang, inkludert `content.edit`: ansatte kan ikke lese, redigere eller slette en privat melding eller tråden til den gjennom noen rute på denne siden. Slike kall får `401`, og ruter som returnerer lister, utelater private tråder. `GET /current/:churchId/privateMessage/:contentId` returnerer alltid `401`; åpne en tråd med samtale-ID-en i stedet.

### Tilgangskontroll for personnotater {#person-notes-access-control}

Samtaler med `contentType: "person"` (fanen Notater på en personpost) eller `contentType: "personConfidential"` (seksjonen Konfidensielle notater) er låst på alle lese- og skrivestier, også på de ellers offentlige rutene ovenfor, som returnerer `401` for disse innholdstypene. `person` krever tillatelsen **People / Edit** i MembershipApi. `personConfidential` krever **People / View Confidential Notes**. For API-nøkler med omfang gir `people:write` begge handlingene (brukeren bak nøkkelen må fortsatt ha den underliggende rolletillatelsen).

### Tilgangskontroll for gruppe- og arrangementsnotater {#group-and-event-notes-access-control}

To andre innholdstyper for notater er låst på samme måte, på alle lese- og skrivestier (også på de offentlige rutene ovenfor), og er aldri åpne for anonym posting:

- **`groupNote`** (`contentId` = gruppe-id) -- strømmen **Ledernotater** på en gruppe. Bare den gruppens ledere (`leaderGroupIds` i JWT-en) kan lese eller legge inn. Ingen ansatt-tillatelse gir tilgang, heller ikke `content.edit` og gruppemedlemstillatelsene.
- **`eventNote`** (`contentId` = arrangements-id) -- notatene på et kalenderarrangement. Ansatte med `content.edit` eller **Calendars / Admin** kan alltid lese og legge inn. Ellers følger tilgangen arrangementets `notesViewRole` (lesing) og `notesPostRole` (posting): `staff` (standard, brukes når feltet er `null`) gir ingen andre tilgang, `leaders` gir tilgang til lederne av arrangementets gruppe, og `members` gir tilgang til medlemmene og lederne i arrangementets gruppe. Et arrangement uten `groupId` er bare for ansatte.

### Tilgangskontroll for notater på arbeidsflytkort {#workflow-card-notes-access-control}

Samtaler med `contentType: "workflowCard"` (notatene på et arbeidsflytkort, der `contentId` er kortets oppgave-id) kan bare leses og skrives av noen som kan åpne kortet: en bruker med tillatelsen DoingApi **Tasks / View**, eller personen eller gruppen kortet er tildelt, opprettet av eller handler om. Alle andre får `401` på alle lesestier, også på de offentlige rutene ovenfor. En kortsamtale knyttes til kortet selv med `POST /doing/tasks/:id/conversation` (body `{ "conversationId": "..." }`; den første samtalen som knyttes, vinner). Det kan kortets redaktører og den tildelte personen kalle.

### Eksempel: starte en samtale {#example-start-a-conversation}

```
POST /messaging/conversations/start
Authorization: Bearer <token>

{
  "groupId": "group-123",
  "contentType": "group",
  "contentId": "group-123",
  "title": "Weekly Discussion",
  "comment": "Welcome to this week's discussion thread!"
}
```

```json
{
  "id": "conv-456",
  "churchId": "church-789",
  "contentType": "group",
  "contentId": "group-123",
  "title": "Weekly Discussion",
  "dateCreated": "2026-02-17T10:00:00.000Z",
  "visibility": "public",
  "allowAnonymousPosts": false,
  "groupId": "group-123"
}
```

## Meldinger {#messages}

Basisbane: `/messaging/messages`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|---------|------------|-------------|
| GET | `/conversation/:conversationId` | JWT | — | Laster alle meldinger i en samtale |
| GET | `/catchup/:churchId/:conversationId` | Public | — | Laster alle meldinger i en samtale (offentlig innhenting for direktechat) |
| GET | `/:churchId/:id` | Public | — | Laster én melding etter id |
| POST | `/` | JWT | — | Lagre meldinger (batch). Sender sanntidsoppdateringer og utløser varsler. En ny melding lagres alltid som den innloggede personen, uansett hvilken `personId` som sendes. Å oppdatere en eksisterende melding krever at du er forfatteren eller har `content.edit` (bare forfatteren i en privat melding); forfatteren og samtalen kan ikke endres. `404` når meldingen ikke finnes |
| POST | `/send` | Public | — | Sender meldinger (batch, offentlig). Sender sanntidsoppdateringer via WebSocket og utløser varsler |
| POST | `/setCallout` | JWT | — | (utgått) Kringkaster en fremhevet melding i sanntid. Ingen aktiv klient; chatten i direktesendingen viser ikke lenger fremhevinger |
| POST | `/attachments/uploadUrl` | JWT | Can post to the conversation | Start et chatvedlegg. Body: `{ conversationId, fileName, mimeType, size }`. En PDF, JPG eller PNG på opptil 10 MB, bare i `group`-, `groupAnnouncement`- og `privateMessage`-samtaler, og bare når menigheten har koblet til Google Drive, Dropbox eller OneDrive. Returnerer `{ upload, uploadToken, fileName }`; nettleseren sender filen til `upload`. `400` med `unsupported_file_type`, `file_too_large`, `storage_not_connected` eller `storage_provider_error`; `401` når den som kaller ikke kan skrive der; `429` etter 60 opplastinger på en time |
| POST | `/attachments` | JWT | Can post to the conversation | Registrer den opplastede filen. Body: `{ conversationId, uploadToken, fileName }`. Størrelsen og de første bytene kontrolleres, og en ugyldig fil fjernes (`400` `invalid_file`). Returnerer `{ id, fileName, fileType, size }`. Legg en lenke til `/mobile/attachment/{id}` på menighetens B1-nettsted i meldingens `content` |
| GET | `/attachments/:fileId/link` | JWT | Can read the conversation | Hent `{ url, fileName, fileType }` for å åpne et vedlegg. Dropbox- og OneDrive-lenker er kortlivede. `401` når den som kaller ikke kan lese samtalen; `404` når filen er borte |
| POST | `/:messageId/reactions` | JWT | Conversation participant | Veksler en emoji-reaksjon for den innloggede brukeren. Body: `{ emoji }`. Legger til reaksjonen, eller fjerner den når den som kaller allerede har reagert med den emojien, og kringkaster en `reaction`-hendelse til samtalen. Returnerer `{ messageId, emoji, added }`. Tillatt for gruppemedlemmer i gruppens strømmer (også strømmer de ikke kan skrive til), de to personene i en privat melding, verter med `chat.host` i vertschat, alle som kan skrive til notatet eller åpne arbeidsflytkortet eller oppgaven, alle innloggede menighetsbrukere i et offentlig direktesendingsrom, og `content.edit`-ansatte overalt unntatt i private meldinger; ellers `401`. `400` uten `emoji`; `404` når meldingen eller samtalen ikke finnes |
| DELETE | `/:id` | JWT | Author or moderator | Sletter en melding og kringkaster slettingen i sanntid. `404` når meldingen ikke finnes; `401` når den som kaller verken er forfatteren eller har lov til å moderere den. Se [Moderering av meldinger](#message-moderation) |

### Moderering av meldinger {#message-moderation}

Å slette en melding er tillatt for:

- forfatteren av meldingen;
- ansatte med `content.edit` (hvor som helst i menigheten unntatt private meldinger);
- **gruppeledere**, for samtaler med `contentType` `group` eller `groupAnnouncement` der `contentId` er en gruppe de leder (`leaderGroupIds` i JWT-en).

Diskusjoner om arrangementsforespørsler (`contentType` `eventRequest`, `contentId` er arrangements-id-en) leses og skrives bare av kalenderansvarlige (Content Edit eller Calendars Admin) og personen som ba om arrangementet. De holdes atskilt fra arrangementets interne notater (`eventNote`). Den som ba om forespørselen, kan bare slette sine egne meldinger; kalenderansvarlige kan slette alle i tråden.

Personnotatsamtaler (`person` / `personConfidential`) modereres aldri av ledere. De bruker i stedet tillatelsene for notater (`people.edit`, `people.viewConfidentialNotes`).

Ledere får bare slette, ikke redigere. Å skrive om et annet medlems melding er fortsatt begrenset til forfatteren og ansatte med `content.edit`.

### Eksempel: sende en melding {#example-send-a-message}

```
POST /messaging/messages/send

[
  {
    "churchId": "church-789",
    "conversationId": "conv-456",
    "personId": "person-123",
    "displayName": "John Smith",
    "content": "Hello everyone!",
    "messageType": "comment"
  }
]
```

```json
[
  {
    "id": "msg-001",
    "churchId": "church-789",
    "conversationId": "conv-456",
    "personId": "person-123",
    "displayName": "John Smith",
    "timeSent": "2026-02-17T10:05:00.000Z",
    "content": "Hello everyone!",
    "messageType": "comment"
  }
]
```

## Private meldinger {#private-messages}

Basisbane: `/messaging/privatemessages`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|---------|------------|-------------|
| GET | `/` | JWT | — | Laster alle private meldinger for den innloggede brukeren (inkluderer siste melding per samtale, og markerer alle som lest) |
| GET | `/existing/:personId` | JWT | — | Finner en eksisterende privat samtale med en bestemt person |
| GET | `/:id` | JWT | — | Laster en privat melding etter id (fjerner varselet hvis meldingen er adressert til den innloggede brukeren) |
| POST | `/` | JWT | — | Sender private meldinger (batch). Utløser push-varsel til mottakeren |
| DELETE | `/:id` | JWT | Sender or recipient | Sletter en privat meldingspost (raden som kobler de to personene til samtalen deres). Bare de to deltakerne kan kalle dette. Returnerer `{ success: true }`. `404` når den ikke finnes; `401` for alle andre |

## Varsler {#notifications}

Basisbane: `/messaging/notifications`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|---------|------------|-------------|
| GET | `/unreadCount` | JWT | — | Henter antall uleste varsler for den innloggede brukeren |
| GET | `/my` | JWT | — | Laster alle varsler for den innloggede brukeren (markerer alle som lest) |
| GET | `/:churchId/person/:personId` | JWT | — | Laster varsler for en bestemt person |
| GET | `/:churchId/:id` | JWT | — | Laster et varsel etter id |
| POST | `/` | JWT | — | Oppretter eller oppdaterer varsler (batch) |
| POST | `/create` | JWT | `messaging.admin` | Oppretter varsler for flere personer. Body: `{ peopleIds, contentType, contentId, message, link }` |
| POST | `/markRead/:churchId/:personId` | JWT | — | Markerer alle varsler for en person som lest |
| POST | `/sendTest` | JWT | — | Sender et testvarsel. Body: `{ personId, title }` |
| POST | `/ping` | JWT | `messaging.admin` | Opprett et varsel for én person i menighetens egen menighet. Body: `{ personId, contentType, contentId, message }`. Den som kaller registreres som personen som utløste det. En `churchId` eller `triggeredByPersonId` i body leses ikke |
| DELETE | `/my` | JWT | — | Sletter alle den innloggede brukerens varsler. Skjulte oppføringer som sporer uleste private meldinger, beholdes |
| DELETE | `/:churchId/:id` | JWT | Own notification or `messaging.admin` | Sletter et varsel |
| GET | `/groupPreview/:groupId` | JWT | `groupMembers.edit` | Teller hvor mange av gruppens medlemmer et push-varsel ville nå |
| GET | `/churchPreview` | JWT | `content.edit` | Teller hvor mange personer et push til alle med appen ville nå |
| POST | `/group/send` | JWT | `groupMembers.edit` | Sender et push til gruppens medlemmer nå |

### Eksempel: opprette varsler {#example-create-notifications}

```
POST /messaging/notifications/create
Authorization: Bearer <token>

{
  "peopleIds": ["person-123", "person-456"],
  "contentType": "group",
  "contentId": "group-789",
  "message": "New event posted in your group",
  "link": "/groups/group-789"
}
```

## Planlagte varsler {#scheduled-notifications}

Basisbane: `/messaging/scheduledNotifications`

Push-varsler som planlegges på forhånd. `audience` er `church` (alle med appen; krever `content.edit`) eller `group` (krever `groupMembers.edit` og en `groupId`). Tittelen er begrenset til 80 tegn og meldingen til 240. En rad som er forfalt, sendes av 1-minuttstimeren.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|---------|------------|-------------|
| GET | `/` | JWT | `groupMembers.edit` or `content.edit` | Lister planlagte og nylige varsler for menigheten |
| POST | `/` | JWT | per audience | Oppretter et planlagt varsel, eller oppdaterer et når `id` er satt. Body: `{ id?, audience, groupId?, title, message, link?, imageUrl?, sendAt }`. Å oppdatere et varsel som ikke lenger venter, gir 409 |
| POST | `/:id/sendNow` | JWT | per audience | Sender et ventende varsel nå. Gir 409 hvis det allerede er sendt, kansellert eller er under sending |
| DELETE | `/:id` | JWT | per audience | Kansellerer et ventende varsel, eller fjerner et sendt, mislykket eller kansellert varsel fra listen. Gir 409 mens det sendes |
| DELETE | `/` | JWT | `groupMembers.edit` or `content.edit` | Fjerner alle sendte, mislykkede og kansellerte varsler for målgruppene brukeren kan sende til. Returnerer `{ deleted }` |

## Påminnelser {#reminders}

Basisbane: `/messaging/reminders`

Påminnelsesdefinisjoner forteller påminnelsesmotoren når den skal varsle personene knyttet til en enhet. `entityType` er `event`, `plan` eller `task`; andre verdier gir `400`. En definisjon hører enten til én enhet (`/:entityType/:entityId`) eller til et omfang der alle enhetene arver den (`/scope/:entityType/:scopeId`, brukt til tjenestepåminnelser per plantype). Å lagre en definisjon avbryter de ventende utsendelsene som fortsatt ligger frem i tid, og planlegger nye med en gang. Se [Arkitektur for varsler og påminnelser](../../architecture/notifications.md) for motoren, leveringskanalene og reglene for innstillinger.

Definisjonens body: `{ offsets, sendLocalTime, timeZone, message, channels, recipientMode, enabled }`. `offsets` er antall minutter før (en matrise eller en kommaseparert streng som `1440,60`; standard `1440`), og hvert sendetidspunkt er forekomstens dato klokken `sendLocalTime` (`HH:MM` eller `HH:MM:SS`, standard 9:00) minus forskyvningen. `timeZone` er en IANA-sone og faller tilbake til menighetens. `channels` er en matrise eller kommaseparert liste med `push`, `email`, `in_app` og `sms`. `enabled` er som standard `true`.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|---------|------------|-------------|
| GET | `/:entityType/:entityId` | JWT | `content.edit` | Lister påminnelsesdefinisjonene som er lagret for én enhet |
| GET | `/scope/:entityType/:scopeId` | JWT | `content.edit` | Lister definisjonene som er lagret for et omfang |
| GET | `/event/:eventId/preview?recipientMode=&offsets=&sendLocalTime=&timeZone=` | JWT | `content.edit` | Forhåndsvis en arrangementspåminnelse før du lagrer den: `{ recipientMode, recipientCount, scope, unlinkedAttendeeCount, nextFires }`. `scope` er `registrants` eller `group`, `unlinkedAttendeeCount` teller påmeldte deltakere uten personregistrering (bare for påmeldingsomfang), og `nextFires` lister opptil fem sendetidspunkter (ISO) for forekomster de neste 14 dagene. Standardverdier: `recipientMode=auto`, `offsets=1440`, `sendLocalTime=09:00:00`, menighetens tidssone. Et ukjent arrangement gir null antall med `scope: "none"` |
| GET | `/log` | JWT | `messaging.admin` or `content.edit` | Menighetens 50 nyeste påminnelsesforekomster (ventende, sendte, kansellerte eller mislykkede), nyeste sendetidspunkt først |
| GET | `/mute?entityType=` | JWT | — | Den innloggede brukerens egne dempinger per enhet, eventuelt begrenset til én `entityType` (for eksempel `group`). `[]` når brukeren ikke er koblet til en person |
| POST | `/:entityType/:entityId` | JWT | `content.edit` | Oppretter eller oppdaterer enhetens påminnelsesdefinisjon (en eksisterende definisjon for enheten overskrives). Å legge til kanalen `sms` i en definisjon som ikke allerede sender tekst, krever også `texting.send`, ellers `401`. Returnerer den lagrede definisjonen |
| POST | `/scope/:entityType/:scopeId` | JWT | `content.edit` | Oppretter eller oppdaterer en definisjon på omfangsnivå. Et omfang har én påminnelse og, ved siden av den, høyst én varsling om manglende ledere (`recipientMode: "leaderGaps"`); `recipientMode` i body avgjør hvilken av de to som lagres. Samme `texting.send`-regel gjelder for å legge til `sms` |
| POST | `/:entityType/:entityId/sendNow` | JWT | `content.edit` | Sender enhetens lagrede påminnelse til mottakerne med en gang, gjennom definisjonens kanaler. Definisjonen må være lagret og aktivert (ellers `400`), og når kanalene inkluderer `sms`, trenger den som kaller også `texting.send` (`401`). De planlagte utsendelsene blir liggende og sendes fortsatt. E-poster som sendes på denne måten, teller mot menighetens grense for e-postutsending. Returnerer `{ sent, textsSent, textsSkipped }`: `sent` er antall mottakere som ble varslet, og `textsSkipped` teller mottakere som ikke fikk tekst, for eksempel fordi de ikke har slått på tekstpåminnelser, har meldt seg av, mangler mobiltelefon, eller menigheten ikke har en leverandør for tekstmeldinger. Definisjoner på omfangsnivå kan ikke sendes på denne måten |
| POST | `/mute` | JWT | — | Setter den innloggede brukerens varselnivå for én enhet. Body: `{ entityType, entityId, level? }`, der `level` er `all` (standard), `mentions` eller `muted`. Å lagre på nytt for samme enhet oppdaterer nivået. `400` når `entityType` eller `entityId` mangler |
| DELETE | `/:defId` | JWT | `content.edit` | Sletter en definisjon og avbryter de ventende forekomstene. `404` når den ikke finnes |

## Varselinnstillinger {#notification-preferences}

Basisbane: `/messaging/notificationpreferences`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|---------|------------|-------------|
| GET | `/categories` | JWT | — | Lister varselkategorier med standard- og tillatte kanaler |
| GET | `/my` | JWT | — | Laster varselinnstillingene for den innloggede brukeren (oppretter standardverdier automatisk hvis ingen finnes) |
| POST | `/` | JWT | — | Lagrer den innloggede brukerens innstillinger. Body: én eller flere av `allowPush`, `allowSms`, `emailFrequency`, `masterMute`, `quietHoursStart`, `quietHoursEnd`, `timeZone`, `maxPushPerDay`, pluss valgfri `overrides: [{ categoryKey, channel, optedIn }]` (channel kan være `push`, `email`, `in_app` eller `sms`. Låste kategorier ignoreres). `allowSms` er medlemmets samtykke til påminnelser som tekst. Et eldre body med en liste av rader godtas fortsatt |
| GET | `/person/:personId/sms` | JWT | `texting.send` | Leser en persons opt-in for tekstpåminnelser: `{ allowSms }` (`false` når personen ikke har lagrede innstillinger) |
| POST | `/person/:personId/sms` | JWT | `texting.send` | Setter en persons opt-in for tekstpåminnelser på vedkommendes vegne. Body: `{ allowSms }`. Bare `allowSms` endres; en innstillingsrad opprettes hvis personen ikke har noen. Returnerer `{ allowSms }` |

## Tilkoblinger {#connections}

Basisbane: `/messaging/connections`

Administrerer WebSocket-/sanntidstilkoblinger for chat, gruppesamtaler, private meldinger og direktesending. Se [Sanntidsarkitektur](../../realtime.md) for hele protokollen fra start til slutt.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|---------|------------|-------------|
| GET | `/:churchId/:conversationId` | Public | — | Laster alle tilkoblinger for en samtale |
| POST | `/` | Public | — | Registrerer tilkoblinger (batch). Utløser en oppmøtekringkasting i samtalen. Elementer i body: `{ churchId, conversationId, socketId, displayName?, personId? }` |
| POST | `/setName` | Public | — | Oppdaterer visningsnavnet for en tilkobling etter socket-id. Body: `{ socketId, name }` |
| DELETE | `/:churchId/:conversationId/:socketId` | Public | — | Fjerner en tilkobling fra en samtale. Utløser en oppmøtekringkasting |

## Enheter {#devices}

Basisbane: `/messaging/devices`

Administrerer registrering av enheter for push-varsler og innholdskobling (f.eks. appen Lessons på TV-skjermer).

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|---------|------------|-------------|
| POST | `/enroll` | JWT | — | Registrerer eller oppdaterer en enhet (registrering for mobil push). Matcher på FCM-token eller enhets-id |
| POST | `/enrollAnon` | Public | — | Registrerer en anonym enhet og genererer en paringskode på 4 tegn |
| POST | `/` | Public | — | Lagrer enheter (batch) |
| GET | `/pair/:pairingCode` | JWT | — | Parer en enhet med paringskoden. Valgfritt `?contentType=&contentId=` for å tildele innhold |
| GET | `/status/:deviceId` | Public | — | Sjekker paringsstatus for en enhet |
| GET | `/:churchId` | JWT | — | Laster alle enheter for en menighet |
| GET | `/:churchId/person/:personId` | JWT | — | Laster alle enheter for en person |
| GET | `/:churchId/:id` | JWT | — | Laster en enhet etter id |
| DELETE | `/:churchId/:id` | JWT | — | Sletter en enhet |

### Eksempel: registrere en enhet {#example-enroll-a-device}

```
POST /messaging/devices/enroll
Authorization: Bearer <token>

{
  "fcmToken": "firebase-token-abc123",
  "appName": "B1App",
  "label": "John's iPhone",
  "deviceInfo": "iOS 17, iPhone 15"
}
```

```json
{
  "id": "device-001",
  "churchId": "church-789",
  "fcmToken": "firebase-token-abc123",
  "appName": "B1App",
  "label": "John's iPhone",
  "registrationDate": "2026-02-17T10:00:00.000Z",
  "lastActiveDate": "2026-02-17T10:00:00.000Z"
}
```

## Innhold på enheter {#device-contents}

Basisbane: `/messaging/devicecontents`

Administrerer innholdstildelinger for parede enheter (f.eks. hvilken leksjon som vises på en TV).

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|---------|------------|-------------|
| GET | `/deviceId/:deviceId` | JWT | — | Laster innholdstildelinger for en enhet |
| POST | `/` | JWT | — | Lagrer innholdstildelinger for enheter (batch) |
| DELETE | `/:id` | JWT | — | Sletter en innholdstildeling for en enhet |

## Web Push {#web-push}

Basisbane: `/messaging/webpush`

Nettleserens push-abonnementer (W3C Web Push med VAPID-nøkler). Et abonnement lagres som en enhetspost, sammen med registreringer for mobil push. Se [Web Push-varsler](../../web-push.md) for nøklene, klienthjelperen og håndteringen av service worker.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|---------|------------|-------------|
| GET | `/publicKey` | Public | — | `{ publicKey, enabled }`: serverens VAPID-offentlige nøkkel (`""` når ingen er satt) og om web push er konfigurert, det vil si at begge VAPID-nøklene finnes |
| POST | `/subscribe` | JWT | — | Lagre den innloggede brukerens nettleserabonnement. Body: `{ subscription: { endpoint, keys: { p256dh, auth } }, appName?, deviceInfo?, label? }`; `endpoint` må være en `https`-URL på en offentlig vert, og `appName` er som standard `B1AppPwa`. Oppdaterer menighetens enhet som allerede har det abonnementet eller endepunktet (ellers opprettes en), kobler den til den som kaller, og fjerner menighetens andre enhetsrader for samme endepunkt. Returnerer `{ success: true, id }`; en ugyldig body gir `200` med `{ success: false, error: "invalid subscription" }` |
| POST | `/unsubscribe` | Public | — | Sletter alle enhetsrader som har et abonnementsendepunkt, i alle menigheter. Body: `{ endpoint }`, en `https`-URL på minst 40 tegn (ellers `{ success: false }`). Ingen innlogging er nødvendig; kunnskap om endepunkt-URL-en er den eneste kontrollen. Returnerer `{ success: true }` |
| DELETE | `/subscription/:id` | JWT | Own device or `content.edit` | Sletter et abonnement etter enhets-ID-en. Returnerer `{ success: true }`. `401` når enheten ikke tilhører den som kaller, eller ikke finnes |

## Tekstmeldinger {#texting}

Basisbane: `/messaging/texting`

Administrerer leverandører for SMS og WhatsApp-tekstmeldinger, gruppetekstmeldinger og sporing av levering.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|---------|------------|-------------|
| GET | `/providers` | JWT | `texting.send` or `settings.edit` | Laster leverandører for tekstmeldinger for menigheten (påloggingsdetaljer er maskert) |
| GET | `/status` | JWT | — | `{ enabled, channel }` -- om menigheten har en aktivert leverandør for tekstmeldinger, og om tekstmeldingene går ut som `sms` eller `whatsapp`. Alle innloggede brukere i menigheten; brukes til å vise alternativene **Tekst** bare når tekstmeldinger kan sendes |
| GET | `/inboundUrl` | JWT | `texting.send` or `settings.edit` | `{ url, verifyToken }` -- menighetens webhook-URL for innkommende meldinger (STOP), som limes inn hos leverandøren, og verifiseringstokenet Meta ber om med WhatsApp |
| GET | `/inbound/:churchId/:token` | Public | — | Metas webhook-sjekk for WhatsApp. Returnerer `hub.challenge` som ren tekst når tokenet i stien og `hub.verify_token` begge stemmer med menigheten, ellers `403` |
| POST | `/inbound/:churchId/:token` | Public | — | Webhook for innkommende meldinger fra leverandøren. `token` er en HMAC av menighets-id-en (`401` når den ikke stemmer). Et svar som er nøyaktig et stoppord (`STOP`, `STOPALL`, `UNSUBSCRIBE`, `CANCEL`, `END`, `QUIT`, `OPTOUT`, `REVOKE`) markerer alle personer med det mobilnummeret som `smsOptedOut` og slår av deres `allowSms`, og returnerer `{ optedOut: <count> }`. Et svar på `START` eller `UNSTOP` fjerner `smsOptedOut` for disse personene og returnerer `{ optedIn: <count> }`; det slår ikke `allowSms` tilbake på. Andre svar returnerer `{ optedOut: 0 }`. En WhatsApp-webhook (`object: "whatsapp_business_account"`) kan inneholde flere svar og leveringsfeil samtidig og returnerer `{ optedOut, optedIn, failed }` |
| GET | `/whatsapp/number` | JWT | `texting.send` | Menighetens WhatsApp-nummer slik Meta rapporterer det: `{ displayNumber, verifiedName, status }`, der `status` er `CONNECTED` når det er registrert. `{ error: "number_unavailable" }` når Meta ikke kan nås. `400` når menighetens leverandør ikke er WhatsApp |
| POST | `/whatsapp/number/register` | JWT | `texting.send` | Registrer nummeret hos Meta slik at det kan sende. Body: `{ pin }` (6 siffer; lagres ikke). Returnerer `{ success: true }`, eller `400` med Metas melding. Ikke prøv på nytt automatisk: Meta tillater 10 forsøk på 72 timer |
| GET | `/whatsapp/templates` | JWT | `texting.send` | Menighetens WhatsApp-maler: `{ templates, starters, languages }`. `starters` er de generelle malene B1 kan sende inn. Når Meta ikke kan nås, er `templates` tom og `error` er `templates_unavailable`. `400` når menighetens leverandør ikke er WhatsApp |
| POST | `/whatsapp/templates` | JWT | `texting.send` | Send en generell mal til Meta for godkjenning, og abonner appen på kontoens webhooks. Body: `{ starter, language }`, der `starter` er `notice` eller `announcement` og `language` er `en`, `fr`, `pt_PT` eller `sw`. Returnerer `{ status }`, pluss `webhookError` når malen ble godkjent men abonnementet mislyktes. `400` med Metas melding når malen avvises |
| GET | `/credits` | JWT | — | Status for tekstmeldingskreditter for menigheten. Ingen aktivert leverandør: `{ configured: false, supported: false }`. En leverandør annen enn MinistryStuff: `{ configured: true, supported: false }`. MinistryStuff: `{ configured: true, supported: true }` pluss kreditfeltene den tjenesten rapporterer, eller `hasCredits: false, error: "unavailable"` når saldoen ikke kan hentes. Skrivebeskyttet; ingen kreditter brukes |
| GET | `/preview/:groupId` | JWT | `texting.send` | Forhåndsviser mottakere for en gruppetekst (antall berettigede, avmeldte og uten telefon) |
| POST | `/preview` | JWT | `texting.send` | Forhåndsviser mottakere for en tekst til bestemte personer. Body: `{ personIds }`. Returnerer bare antall: `{ totalMembers, eligibleCount, optedOutCount, noPhoneCount }`. Personer som deler et mobilnummer teller én gang i `eligibleCount`. Ingenting sendes |
| GET | `/sent` | JWT | `texting.send` | Laster alle sendte tekstmeldinger for menigheten |
| GET | `/sent/:id/details` | JWT | `texting.send` | Laster en sendt tekstmelding med leveringslogg per mottaker |
| POST | `/providers` | JWT | `texting.send` | Lagrer leverandører for tekstmeldinger (batch). Krypterer API-påloggingsdetaljer |
| POST | `/send` | JWT | `texting.send` | Send en SMS til de berettigede medlemmene i en gruppe, eller til bestemte personer. Body: `{ groupId, message }` eller `{ personIds, message }` (`groupId` brukes når begge sendes). Flettefelt (`{{firstName}}`, `{{lastName}}`, `{{displayName}}`, `{{churchName}}`) løses for hver mottaker. Sendingen fortsetter i bakgrunnen når den tar mer enn omtrent 10 sekunder (se [Sendinger som tar lengre tid](#sends-that-take-longer)). `400` når body er ufullstendig, menigheten ikke har en aktivert leverandør for tekst, det ikke finnes noen berettigede mottakere, eller alle sendinger feiler på grunn av manglende kreditter (`{ error: "insufficient_credits" }`) |
| GET | `/send/:jobId` | JWT | `texting.send` | Fremdrift for en gruppetekst, i samme form som `/send`-responsen. `404` for en ukjent jobb |
| POST | `/sendPerson` | JWT | `texting.send` | Sender en SMS til én person. Body: `{ personId, message, personName? }`. Teksten går til mobilnummeret på personens registrering; et `phoneNumber` i body ignoreres. Flettefelt løses, og den løste teksten er det som logges. Returnerer `{ recipientCount, successCount, failCount }`, pluss `error` (fortsatt `200`) når leverandøren ikke klarer å sende. `404` når personen ikke finnes; `400` når `personId` eller `message` mangler, personen ikke har mobilnummer eller har meldt seg av tekstmeldinger, menigheten ikke har en aktivert leverandør, eller den er tom for kreditter (`{ error: "insufficient_credits" }`) |
| DELETE | `/providers/:id` | JWT | `texting.send` | Sletter en leverandør for tekstmeldinger |

### Eksempel: sende gruppetekst {#example-send-group-text}

```
POST /messaging/texting/send
Authorization: Bearer <token>

{
  "groupId": "group-123",
  "message": "Reminder: Service starts at 10 AM this Sunday!",
  "sendKey": "9b2f6c1e-4d0a-4a57-8f3e-1c7d5b2a6e90"
}
```

```json
{
  "jobId": "aB3dE5fG7hJ",
  "finished": true,
  "totalMembers": 50,
  "recipientCount": 42,
  "successCount": 40,
  "failCount": 2,
  "pendingCount": 0,
  "optedOutCount": 5,
  "noPhoneCount": 3
}
```

### Sendinger som tar lengre tid {#sends-that-take-longer}

Dette gjelder `POST /messaging/texting/send` og `POST /messaging/emailTemplates/send`. Forespørselen sender i omtrent 10 sekunder og svarer deretter. Hvis `finished` er `false`, venter `pendingCount` personer fortsatt, og en tidtaker på ett minutt sender resten; hent fremdriften med `GET /send/:jobId` under samme basisbane. Kall ikke `/send` igjen.

Oppgi en `sendKey` (16 til 64 bokstaver, siffer, `-` eller `_`), som er ny for hver melding, slik at gjentatte forsøk er trygge. En ny forespørsel med samme nøkkel returnerer den første jobbens fremdrift i stedet for å sende på nytt.

## E-postmaler {#email-templates}

Basisbane: `/messaging/emailTemplates`

Administrerer gjenbrukbare e-postmaler og sending av malbaserte e-poster til grupper.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|---------|------------|-------------|
| GET | `/` | JWT | — | Laster alle e-postmaler for menigheten |
| GET | `/:id` | JWT | — | Laster én e-postmal etter id |
| GET | `/mergeFields` | JWT | — | Lister flettefeltene en mal kan bruke: `[{ key, label }]`, for eksempel `{ key: "{{firstName}}", label: "First Name" }` |
| GET | `/sendStatus` | JWT | `groupMembers.edit` or `tasks.admin` | Menighetens status for gruppe-e-post: `{ approved, paused, remaining, requested }`. Dialogen Send e-post i B1Admin og handlingen **Send e-post** i arbeidsflyter bruker den for å varsle når e-post ikke kommer til å gå ut |
| POST | `/requestApproval` | JWT | `groupMembers.edit` | Ber støtte om å godkjenne menigheten for gruppe-e-post (høyst én gang per menighet per uke) |
| GET | `/preview/:groupId` | JWT | `groupMembers.edit` | Forhåndsvis e-postlevering for en gruppe (antall berettigede mottakere, medlemmer uten e-post, og `optedOutCount`, medlemmer som har meldt seg av gruppe-e-post) |
| POST | `/preview` | JWT | `groupMembers.edit` | Forhåndsvis e-postlevering til bestemte personer. Body: `{ personIds }`. Returnerer `{ totalMembers, eligibleCount, optedOutCount, noEmailCount }`. Ingenting sendes |
| POST | `/` | JWT | `groupMembers.edit` | Oppretter eller oppdaterer e-postmaler (batch) |
| POST | `/send` | JWT | `groupMembers.edit` | Send en malbasert e-post til medlemmene i en gruppe, eller til bestemte personer. Body: `{ subject, htmlContent, groupId }` eller `{ subject, htmlContent, personIds }` (`groupId` brukes når begge sendes), pluss valgfri `sendCopy` for å sende avsenderen en kopi; svaret inneholder da `copySent` (true eller false) når minst én e-post er sendt. `400` når `subject` eller `htmlContent` mangler, verken `groupId` eller `personIds` sendes, ingen mottaker har en e-postadresse, eller alle med en e-postadresse har meldt seg av gruppe-e-post. Sendingen fortsetter i bakgrunnen når den tar mer enn omtrent 10 sekunder (se [Sendinger som tar lengre tid](#sends-that-take-longer)). `403` med `code: "emailNotApproved"` når menigheten ikke er godkjent for gruppe-e-post. `429` med `code: "emailPaused"` når gruppe-e-post er satt på pause for menigheten, og `429` når sendingen ville overskride menighetens gjeldende sendegrense |
| GET | `/send/:jobId` | JWT | `groupMembers.edit` | Fremdrift for en gruppe-e-post, i samme form som `/send`-responsen. `404` for en ukjent jobb |
| DELETE | `/:churchId/:id` | JWT | `groupMembers.edit` | Sletter en e-postmal. `churchId`-segmentet er påkrevd i stien, men brukes ikke: malen slettes fra avsenderens egen menighet |

### Eksempel: sende e-post til en gruppe {#example-send-email-to-group}

```
POST /messaging/emailTemplates/send
Authorization: Bearer <token>

{
  "groupId": "group-123",
  "subject": "This Week's Update - {{churchName}}",
  "htmlContent": "<p>Hello {{firstName}},</p><p>Here's what's happening this week...</p>"
}
```

```json
{
  "jobId": "kL9mN2pQ4rS",
  "finished": true,
  "totalMembers": 50,
  "recipientCount": 43,
  "successCount": 42,
  "failCount": 1,
  "pendingCount": 0,
  "optedOutCount": 2,
  "noEmailCount": 5
}
```

**Støttede flettefelt:** `{{firstName}}`, `{{lastName}}`, `{{displayName}}`, `{{email}}`, `{{churchName}}`

## Avmelding {#unsubscribe}

Basisbane: `/messaging/unsubscribe`

Sidene bak **Unsubscribe**-lenken i gruppe-e-post. Det signerte tokenet i stien er autorisasjonen og utløper ikke. Bare mottakerens innstilling for **Group Email** endres, sammen med innstillingen til alle i menigheten som deler e-postadressen deres.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------------|-------------|-------------|
| GET | `/:churchId/:personId/:token` | Offentlig | — | En HTML-side som ber personen bekrefte. Endrer ingenting, fordi e-postskannere åpner alle lenker. `400` for et ugyldig token |
| POST | `/:churchId/:personId/:token` | Offentlig | — | Meld av, eller meld på igjen med `?action=subscribe`. Returnerer en HTML-side. E-postapper kaller dette for sin egen knapp for avmelding med ett klikk (RFC 8058) |

## Blokkerte IP-adresser {#blocked-ips}

Basisbane: `/messaging/blockedips`

(utgått) IP-blokkering for chat i direktesending. B1App-klienten kaller ikke lenger `POST /` -- IP-blokkering ble fjernet i migreringen til samlet levering. Ruten `/clear` kalles fortsatt server-til-server av `StreamingServiceController` når direktesendingstjenester lagres.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|---------|------------|-------------|
| POST | `/` | JWT | — | (utgått) Lagrer blokkerte IP-adresser (batch). Ingen aktiv klient |
| POST | `/clear` | JWT | — | Fjerner alle blokkerte IP-adresser for bestemte tjenester. Body: `[{ serviceId, churchId }]` |

## Leveringslogger {#delivery-logs}

Basisbane: `/messaging/deliverylogs`

Sporer leveringsstatus for sendte meldinger (SMS, push-varsler, e-post).

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|---------|------------|-------------|
| GET | `/content/:contentType/:contentId` | JWT | `messaging.admin` | Laster leveringslogger etter innholdstype og id |
| GET | `/person/:personId` | JWT | Own record or `messaging.admin` | Laster leveringslogger for en person. Valgfrie `?startDate=&endDate=`-filtre |
| GET | `/person/:personId/emailStatus` | JWT | Own record, `people.view`, `people.edit`, or `messaging.admin` | Om personens siste e-postaktivitet var en retur: `{ bounced: false }`, eller `{ bounced: true, address, date }`. Gir returadvarselen på en profil uten å vise hele leveringsloggen |
| GET | `/person/:personId/failures` | JWT | `people.edit` | Personens 25 nyeste mislykkede leveringer, nyeste først: `[{ attemptTime, deliveryMethod, deliveryAddress, errorMessage }]`. Meldingsinnhold returneres aldri |
| GET | `/recent` | JWT | `messaging.admin` | Laster nylige leveringslogger for menigheten. Valgfri `?limit=` (standard 100, maksimum 500) |
| GET | `/:id` | JWT | Own record or `messaging.admin` | Laster en leveringslogg etter id |

## Relaterte sider {#related-pages}

- [Sanntidsarkitektur](../../realtime.md) -- WebSocket-protokollen, romabonnementer og det samlede leveringsrammeverket
- [Web Push-varsler](../../web-push.md) -- Registrering og levering av push i nettleser
- [Arkitektur for varsler og påminnelser](../../architecture/notifications.md) -- Leveringstrakten, påminnelsesmotoren og varselinnstillinger
- [Endepunkter for medlemskap](./membership.md) -- Personer, grupper, roller og kjernen i identitet
- [Endepunkter for oppmøte](./attendance.md) -- Sporing av tjenester og besøk
- [Autentisering og tillatelser](./authentication.md) -- Innloggingsflyt, JWT, OAuth og tillatelsesmodellen
- [Modulstruktur](../module-structure.md) -- Mønstre for kodeorganisering
