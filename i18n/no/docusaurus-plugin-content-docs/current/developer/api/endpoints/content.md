---
title: "Innhold-endepunkter"
description: "Endepunktreferanse for ChurchApps Content API: nettsidesider, blogginnlegg, omdirigeringer, preken, spillelister, arrangementer og påmeldinger, rom- og ressursbestilling, filer, lagring, bibelsøk og sanger."
---

# Innhold-endepunkter

<div class="article-intro">

Innhold-modulen administrerer nettsidesider, seksjoner, elementer, blokker, blogginnlegg, omdirigeringer, prekener, spillelister, strømmetjenester, arrangementer og RSVP-er, arrangementspåmeldinger og tilhørende betalinger, bestilling av rom og ressurser med godkjenningsflyt, kuraterte kalendere, filer, lagringsleverandører for egen lagring, gallerier, bibeloversettelser og versoppslag, sanger, arrangementer, globale stiler, stockfoto og innstillinger. Det er den største modulen i API-et, og den driver CMS, medie og strømming, kalender og arrangementspåmelding, gudstjenesteplanlegging og bibelfunksjoner på tvers av alle ChurchApps-applikasjonene.

</div>

**Basissti:** `/content`

## Sider

Basissti: `/content/pages`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:churchId/tree?url=&id=` | Public | — | Last inn hele sidetreet (seksjoner, elementer, blokker) etter URL eller ID. Fjerner interne ID-er når det hentes etter URL. URL-baserte hentinger håndhever `pages.visibility`: en låst side returnerer `{ restricted: true, visibility }`, med mindre den (valgfrie) JWT-en oppfyller kravet |
| GET | `/public/:churchId` | Public | — | List offentlige sider (`url`, `title`, `metaDescription`); bare `visibility = everyone` |
| GET | `/:id` | JWT | — | Hent en side etter ID |
| GET | `/` | JWT | — | List alle sider for kirken |
| POST | `/duplicate/:id` | JWT | Content.Edit | Dupliser en side med alle seksjoner og elementer |
| POST | `/temp/ai` | JWT | Content.Edit | Lagre en AI-generert side (side, seksjoner og elementer i ett kall) |
| POST | `/importTree` | JWT | Content.Edit | Opprett en side fra et nestet tre (`title`, `url`, `sections[].elements[]…`). Settes alltid inn under innringerens kirke; ID-er i body-en ignoreres. Rader må inkludere sine `column`-barn. Maks 30 seksjoner og 500 elementer |
| POST | `/` | JWT | Content.Edit | Opprett eller oppdater sider (batch) |
| POST | `/:id/publish` | JWT | Content.Edit | Publiser en side: lagrer et øyeblikksbilde av gjeldende seksjoner og elementer. Offentlige treforespørsler serverer deretter øyeblikksbildet, mens redaktører fortsatt ser arbeidskopien. Returnerer `{ publishedAt }`. `404` hvis siden ikke finnes |
| POST | `/:id/discard` | JWT | Content.Edit | Forkast upubliserte endringer: erstatter sidens arbeidsseksjoner og -elementer med det publiserte øyeblikksbildet. Returnerer `{ success: true }`. `400` hvis siden ikke har en publisert versjon |
| DELETE | `/:id` | JWT | Content.Edit | Slett en side |
| DELETE | `/:id/published` | JWT | Content.Edit | Fjern en sides publiserte øyeblikksbilde (fjerner `publishedAt`), slik at offentlige treforespørsler igjen serverer arbeidskopien |

### Eksempel: Last inn sidetre

```
GET /content/pages/abc-church-id/tree?url=/about
```

```json
{
  "name": "About",
  "url": "/about",
  "sections": [
    {
      "background": "#FFFFFF",
      "textColor": "dark",
      "elements": [
        { "elementType": "textWithPhoto", "answers": { "text": "Welcome" } }
      ]
    }
  ]
}
```

## Seksjoner

Basissti: `/content/sections`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Hent en seksjon etter ID |
| POST | `/duplicate/:id?convertToBlock=` | JWT | Content.Edit | Dupliser en seksjon, eller konverter den til en gjenbrukbar blokk |
| POST | `/` | JWT | Content.Edit | Opprett eller oppdater seksjoner (batch). Oppdaterer sorteringsrekkefølgen automatisk |
| POST | `/tree` | JWT | Content.Edit | Opprett én seksjon med hele det nestede elementtreet i ett kall. Body: `{ section }`, der `section` har en `pageId` eller `blockId` og nestede `elements[]`. Settes alltid inn som nye rader under innringerens kirke; ID-er i body-en ignoreres. Returnerer den lagrede seksjonen og oppdaterer sorteringsrekkefølgen automatisk. `400` med `errors[]` når både `pageId` og `blockId` mangler, en verdi i `answersJSON`, `stylesJSON` eller `animationsJSON` ikke er gyldig JSON, eller et elements svar ikke består valideringen |
| DELETE | `/:id` | JWT | Content.Edit | Slett en seksjon (oppdaterer sorteringsrekkefølgen automatisk) |

## Elementer

Basissti: `/content/elements`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Hent et element etter ID |
| POST | `/duplicate/:id` | JWT | Content.Edit | Dupliser et element med alle underelementer |
| POST | `/` | JWT | Content.Edit | Opprett eller oppdater elementer (batch). Administrerer radkolonner og karuselllysbilder automatisk |
| DELETE | `/:id` | JWT | Content.Edit | Slett et element |

## Blokker

Basissti: `/content/blocks`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Hent en blokk etter ID |
| GET | `/` | JWT | — | List alle blokker |
| GET | `/:churchId/tree/:id` | Public | — | Last inn hele blokktreet med seksjoner og elementer |
| GET | `/blockType/:blockType` | JWT | — | Last inn blokker etter type (f.eks. footerBlock, elementBlock) |
| GET | `/public/footer/:churchId` | Public | — | Last inn bunntekstblokkens tre for en kirke |
| POST | `/` | JWT | Content.Edit | Opprett eller oppdater blokker |
| DELETE | `/:id` | JWT | Content.Edit | Slett en blokk |

## Lenker

Basissti: `/content/links`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — (People.View for person links) | Hent en lenke etter ID. En lenke i kategorien `personLink` (en lenke på en persons post) returnerer `401` uten People.View |
| GET | `/` | JWT | — (People.View for person links) | List alle lenker. Valgfritt filter `?category=`. Personlenker utelates med mindre `?category=personLink&linkData=` (person-ID-en) etterspørres, noe som krever People.View |
| GET | `/church/:churchId/filtered?category=` | JWT | — | Last inn lenker filtrert etter synlighet (everyone, visitors, members, staff, groups) |
| GET | `/church/:churchId?category=` | Public | — | Last inn lenker for en kirke etter kategori (offentlig) |
| POST | `/` | JWT | Content.Edit (People.Edit for person links) | Opprett eller oppdater lenker (batch). Sorterer automatisk etter kategori. En batch med `personLink`-lenker krever People.Edit i stedet, og hver må ha `linkData` (person-ID-en). Personlenker kan ikke blandes med andre lenker i én batch, og en eksisterende lenke kan ikke flyttes inn i eller ut av kategorien `personLink` (`401`) |
| DELETE | `/:id` | JWT | Content.Edit (People.Edit for person links) | Slett en lenke |

## Globale stiler

Basissti: `/content/globalStyles`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/church/:churchId` | Public | — | Last inn globale stiler for en kirke (returnerer standardverdier hvis ingen er satt) |
| GET | `/:id` | JWT | — | Hent en post for globale stiler etter ID |
| GET | `/` | JWT | — | Last inn globale stiler for den innloggede kirken |
| POST | `/` | JWT | Content.Edit | Opprett eller oppdater globale stiler |
| DELETE | `/:id` | JWT | Content.Edit | Slett globale stiler |

## Sidehistorikk

Basissti: `/content/pageHistory`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/page/:pageId` | JWT | Content.Edit | List historikkoppføringer for en side |
| GET | `/block/:blockId` | JWT | Content.Edit | List historikkoppføringer for en blokk |
| GET | `/:id` | JWT | Content.Edit | Hent en historikkoppføring etter ID |
| POST | `/` | JWT | Content.Edit | Lagre et øyeblikksbilde av en side/blokk. Rydder periodisk bort oppføringer eldre enn 30 dager |
| POST | `/restore/:id` | JWT | Content.Edit | Gjenopprett en side/blokk fra et historikkøyeblikksbilde (sletter gjeldende innhold og oppretter det på nytt fra øyeblikksbildet) |
| POST | `/restoreSnapshot` | JWT | Content.Edit | Gjenopprett fra et innebygd øyeblikksbildeobjekt. Body: `{ pageId, blockId, snapshot }` |

## Innlegg (blogg)

Basissti: `/content/posts`

Blogginnlegg er frittstående rader: `title`, `slug` (unik per kirke), `excerpt`, `content` (markdown-innhold), `authorId`, `photoUrl`, `publishDate`, `category` og `tags`. `category` trimmes når et innlegg lagres. Et innlegg er publisert når `publishDate` er satt og ligger i fortiden. Leseendepunktene beriker hvert innlegg med `authorName`, hentet fra `authorId`. Se [Arkitektur for nettstedsbyggeren](../../architecture/website-builder.md#blog).

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/public/:churchId?category=&tag=&page=&pageSize=` | Public | — | List publiserte innlegg, med paginering (maks 50 per side). Gjenta `category` (`?category=A&category=B`, opptil 50) for å returnere innlegg i en av de oppgitte kategoriene; samsvar ignorerer innledende og avsluttende mellomrom |
| GET | `/public/:churchId/categories` | Public | — | Ulike kategorier på tvers av publiserte innlegg, trimmet og sortert alfabetisk |
| GET | `/public/:churchId/slug/:slug` | Public | — | Hent et publisert innlegg etter slug |
| GET | `/rss/:churchId?siteUrl=` | Public | — | RSS 2.0-strøm med publiserte innlegg (lenker bygges som `{siteUrl}/blog/{slug}`) |
| GET | `/:id` | JWT | — | Hent et innlegg etter ID. Returnerer `null` for et utkast eller planlagt innlegg med mindre kalleren har Content.Edit |
| GET | `/` | JWT | — | List alle innlegg for kirken. Kallere uten Content.Edit får bare publiserte innlegg de har lov til å lese |
| POST | `/` | JWT | Content.Edit | Opprett eller oppdater innlegg (batch) |
| DELETE | `/:id` | JWT | Content.Edit | Slett et innlegg |

## Omdirigeringer

Basissti: `/content/redirects`

URL-omdirigeringer per kirke (`fromPath` → `toPath`), begrenset til 200 per kirke. Stier normaliseres (små bokstaver, innledende skråstrek, ingen avsluttende skråstrek), og `fromPath` er unik per kirke. B1App slår disse opp når en forespørsel ellers ville gitt 404, og svarer med HTTP 308.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/public/:churchId?path=` | Public | — | Slå opp en sti (eller list alle omdirigeringer når `path` utelates) |
| GET | `/:id` | JWT | — | Hent en omdirigering etter ID |
| GET | `/` | JWT | — | List alle omdirigeringer for kirken |
| POST | `/` | JWT | Content.Edit | Opprett eller oppdater omdirigeringer. Avviser `fromPath = toPath` og håndhever grensen på 200 rader |
| DELETE | `/:id` | JWT | Content.Edit | Slett en omdirigering |

## Prekener

Basissti: `/content/sermons`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/public/freeshowSample` | JWT | — | Hent et eksempel på en FreeShow-spilleliststruktur |
| GET | `/public/tvWrapper/:churchId` | JWT | — | Hent TV-appens innpakning med preken-, leksjons- og FreeShow-kilder |
| GET | `/public/tvFeed/:churchId/:sermonId` | Public | — | Hent én preken som en TV-strømspilleliste |
| GET | `/public/tvFeed/:churchId` | Public | — | Hent alle offentlige spillelister/prekener som en TV-strøm |
| GET | `/public/:churchId` | Public | — | List alle offentlige prekener for en kirke |
| GET | `/public/download/:churchId/:sermonId` | Public | — | `302`-omdirigering til en publisert prekens mediefil: dens `audioUrl`, eller `videoUrl` når den peker direkte på en `.mp3`-, `.m4a`- eller `.mp4`-fil. En fil lastet opp til kirkens prekenfiler på plattformens S3-lagring får en kortlivet signert lenke som laster ned under prekentittelen. `404` når preken mangler, ikke er publisert ennå, eller ikke har en direkte medie-URL |
| GET | `/rss/:churchId?siteUrl=` | Public | — | Podcast-RSS 2.0-strøm (`application/rss+xml`, med iTunes-tagger) med kirkens publiserte prekener som har en direkte mediefil (samme regel som nedlastingsruten). Lenker til elementer bygges som `{siteUrl}/sermons/{id}`. Tittelen hentes fra innstillingen `podcastTitle` (kirkens navn når den ikke er satt), og bildet fra `podcastImage` (kirkens logo når den ikke er satt) |
| GET | `/timeline?sermonIds=` | JWT | — | Last inn tidslinjedata for prekener |
| GET | `/lookup?videoType=&videoData=` | Public | — | Slå opp prekenmetadata fra YouTube eller Vimeo |
| GET | `/socialSuggestions?youtubeVideoId=` | JWT | StreamingServices.Edit | Generer AI-forslag til innlegg på sosiale medier fra prekenens undertekster |
| GET | `/outline?url=&title=&author=` | JWT | StreamingServices.Edit | Generer en AI-leksjonsoversikt fra en URL |
| GET | `/youtubeImport/:channelId` | JWT | StreamingServices.Edit | Importer videoer fra en YouTube-kanal. HTML-entiteter som YouTubes søke-API legger i titler og beskrivelser (for eksempel `&amp;` og `&#39;`) dekodes |
| GET | `/vimeoImport/:channelId` | JWT | StreamingServices.Edit | Importer videoer fra en Vimeo-kanal |
| GET | `/:id` | JWT | — | Hent en preken etter ID |
| GET | `/` | JWT | — | List alle prekener |
| POST | `/` | JWT | StreamingServices.Edit | Opprett eller oppdater prekener. Godtar en matrise eller ett preken-objekt (returnerer alltid en matrise); en tom body gir 400. Støtter opplasting av miniatyrbilde som base64 |
| DELETE | `/:id` | JWT | StreamingServices.Edit | Slett en preken |

### Eksempel: Slå opp en YouTube-preken

```
GET /content/sermons/lookup?videoType=youtube&videoData=dQw4w9WgXcQ
```

```json
{
  "title": "Sunday Service - Faith in Action",
  "description": "Pastor John speaks about faith...",
  "thumbnail": "https://img.youtube.com/vi/dQw4w9WgXcQ/default.jpg",
  "duration": 2400,
  "publishDate": "2025-01-15T10:00:00Z"
}
```

## Spillelister

Basissti: `/content/playlists`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Hent en spilleliste etter ID |
| GET | `/` | JWT | — | List alle spillelister |
| GET | `/public/:churchId` | Public | — | List alle offentlige spillelister for en kirke |
| POST | `/` | JWT | StreamingServices.Edit | Opprett eller oppdater spillelister (batch, støtter opplasting av miniatyrbilde som base64) |
| DELETE | `/:id` | JWT | StreamingServices.Edit | Slett en spilleliste |

## Strømmetjenester

Basissti: `/content/streamingServices`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:id/hostChat` | JWT | Chat.Host | Hent kryptert vertschat-rom-ID for en tjeneste |
| GET | `/` | JWT | — | List alle strømmetjenester. Rydder automatisk bort utløpte tjenester som ikke gjentas, og flytter gjentakende tjenester videre |
| POST | `/` | JWT | StreamingServices.Edit | Opprett eller oppdater strømmetjenester (batch) |
| DELETE | `/:id` | JWT | StreamingServices.Edit | Slett en strømmetjeneste (fjerner også blokkerte IP-adresser) |

## Podcastfeeder

Basissti: `/content/podcast`

Leser en tredjeparts podcastfeed for podcast-elementet på nettsiden. Kirkens egen prekenpodcast-feed er `GET /content/sermons/rss/:churchId`.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/feed?url=` | Public | — | Hent en podcast-RSS-feed og returner den som JSON: `{ title, description, image, link, author, episodes }`, med hver episode som `{ guid, title, pubDate, description, audioUrl, audioType, duration, image, episodeNumber, link }` (`duration` i sekunder; de første 200 episodene). Resultatene caches i 15 minutter. `400` når `url` mangler, ikke er `http`/`https`, eller peker på en blokkert eller privat vert; `422` når svaret ikke er en RSS-feed; `502` når feeden ikke kan lastes inn |

## Hendelser {#events}

Basissti: `/content/events`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/timeline/group/:groupId?eventIds=` | JWT | — | Last inn tidslinjehendelser for en gruppe (inkluderer unntaksdatoer, slik at slettede forekomster kan hoppes over) |
| GET | `/timeline?eventIds=` | JWT | — | Last inn tidslinjehendelser for den innloggede brukerens grupper (inkluderer unntaksdatoer) |
| GET | `/registerable` | JWT | — | List kirkens hendelser der `registrationEnabled` er satt, sortert etter start |
| GET | `/requests/mine` | JWT | — | List arrangementsforespørslene innringeren har sendt inn (hendelser der `requestedBy` er innringerens person), nyeste start først. Hver hendelse har en `bookings`-matrise med sine rom- og ressursbestillinger (`roomName` / `resourceName`, `status`) |
| GET | `/requests/person/:personId` | JWT | Content.Edit or Calendars.Admin | Samme som `/requests/mine`, for en annen person |
| GET | `/pending` | JWT | Content.Edit or Calendars.Admin | List arrangementsforespørsler som venter på godkjenning (`approvalStatus` = `pending`), sortert etter start |
| GET | `/resolved` | JWT | Content.Edit or Calendars.Admin | List godkjente og avviste arrangementsforespørsler, nyeste start først |
| GET | `/subscribe/mine` | JWT | — | Hent den innloggede brukerens personlige kalenderlegitimasjon: `{ churchId, personId, token }`. Når alle tre sendes til `GET /subscribe` (`?churchId=&personId=&token=`), returneres den personens ICS-strøm; feil token gir `401`. Tokenet er en signatur knyttet til kirken og personen, og har ingen utløpsdato. `400` når brukeren ikke har en personpost |
| GET | `/subscribe?churchId=&groupId=&roomId=&curatedCalendarId=&personId=&token=` | Public | — | Abonner på hendelser som en ICS-kalenderstrøm (`text/calendar`). `churchId` er påkrevd (`400` uten den), sammen med en av: `groupId` (gruppens offentlige hendelser); `roomId` (hendelser med en godkjent bestilling av det rommet, der hendelser som ikke er offentlige listes som «Reserved» uten beskrivelse eller sted); `curatedCalendarId` (de offentlige hendelsene i den kuraterte kalenderen); eller `personId` med `token` fra `/subscribe/mine` (kommende og gjentakende hendelser i personens grupper, pluss offentlige hendelser fra kirkens kuraterte kalendere; `401` når tokenet mangler eller er feil). Når flere sendes, brukes den første i den rekkefølgen |
| GET | `/group/:groupId` | JWT | — | Hent hendelser for en gruppe (inkluderer unntaksdatoer) |
| GET | `/public/tag/:churchId/:tag` | Public | — | List offentlige hendelser der `tags` inneholder den oppgitte taggen, sortert etter start. `confirmationMessage` utelates |
| GET | `/public/registerable/:churchId` | Public | — | List kirkens hendelser der `registrationEnabled` er satt, sortert etter start. `confirmationMessage` utelates |
| GET | `/public/group/:churchId/:groupId` | Public | — | Hent offentlige hendelser for en gruppe |
| GET | `/public/:churchId/:id` | Public | — | Hent én hendelse til dens offentlige side, med `roomNames` (rom fra bestillinger som ikke er avvist). Returnerer `null` for hendelser som venter eller er avvist, og for private hendelser som ikke tar imot påmeldinger |
| GET | `/public/:churchId/:id/ical` | Public | — | Last ned den enkelte hendelsen som en `.ics`-fil (`text/calendar`, med unntaksdatoer tatt hensyn til). `404` når hendelsen er skjult etter de samme reglene |
| GET | `/holidays?start=&end=` | JWT | — | List helligdager i et datointervall som `[{ date, name }]` (`date` er `YYYY-MM-DD`), fra et fast sett med amerikanske helligdager. `start` er standard i dag, og `end` er standard ett år etter `start` |
| GET | `/:id` | JWT | — | Hent en hendelse etter ID |
| POST | `/` | JWT | Content.Edit, Calendars.Admin, or group leader | Opprett eller oppdater hendelser (batch). Uten Content.Edit eller Calendars.Admin må hver hendelse i batchen ha `groupId` for en gruppe innringeren leder, og en hendelse som oppdateres må allerede tilhøre en gruppe innringeren leder (ellers `401`) |
| POST | `/conflicts` | JWT | — | Sjekk en foreslått hendelse og dens rom- og ressursbestillinger for konflikter før lagring. Body: `{ eventId?, start, end, recurrenceRule?, setupMinutes?, teardownMinutes?, startTime?, endTime?, roomIds, resources: [{ resourceId, quantity }], timeZone? }`. Returnerer en matrise med `{ type, roomId, resourceId, blockoutId, conflictingEventId, conflictingEventTitle, date, message }`, der `type` er `room` (allerede booket), `resource` (for lite igjen av antallet) eller `blockout`; en tom matrise betyr ingen konflikter. Avviste bestillinger og bestillingene til `eventId` selv ignoreres, og gjentakende hendelser sjekkes et år frem i tid |
| POST | `/request` | JWT | — | Send inn en arrangementsforespørsel. Body: `{ title, description?, location?, start, end, allDay?, recurrenceRule?, groupId?, roomIds?, resources?: [{ resourceId, quantity }] }`. Oppretter en privat hendelse med `approvalStatus` = `pending` og `requestedBy` satt til innringeren, pluss én bestilling per rom og ressurs (opptil 50 av hver; ukjente id-er hoppes over). `groupId` beholdes bare når innringeren tilhører den gruppen eller har Content.Edit. Returnerer `{ event, bookings }`. `401` når brukeren ikke har en personpost |
| POST | `/ical` | JWT | Content.Edit | Opprett hendelser i bulk fra en iCalendar-fil. Body: `{ ics, groupId, visibility? }`, der `ics` er filens tekst og `visibility` er standard `public`. Oppretter én hendelse i gruppen per `VEVENT` (opptil 500) med tittel, beskrivelse, sted, start, slutt, heldagsflagg og gjentakelsesregel; tider uten en brukbar `TZID` leses i kirkens tidssone. Returnerer de opprettede hendelsene. `400` når `ics` eller `groupId` mangler |
| POST | `/:id/approve` | JWT | Content.Edit or Calendars.Admin | Godkjenn en arrangementsforespørsel: setter `approvalStatus` til `approved`, lagrer `resolvedBy` og `resolvedDate`, gjør hendelsen offentlig, og varsler den som sendte forespørselen. `404` hvis hendelsen ikke finnes |
| POST | `/:id/reject` | JWT | Content.Edit or Calendars.Admin | Avslå en arrangementsforespørsel: setter `approvalStatus` til `rejected`, gjør hendelsen privat, og varsler den som sendte forespørselen. Body: `{ reason? }` (valgfritt; de første 500 tegnene legges til i varselet). `404` hvis hendelsen ikke finnes |
| POST | `/:id/requester` | JWT | Content.Edit or Calendars.Admin | Tildel en forespørsel til en annen person. Body: `{ personId }`. Setter `requestedBy` på hver bestilling av hendelsen og, når hendelsen selv er en forespørsel (har en `approvalStatus`), på hendelsen. Returnerer `{ event, bookings }`. `404` hvis hendelsen ikke finnes; `400` når `personId` mangler eller ikke er en person i kirken |
| DELETE | `/:id` | JWT | Content.Edit, Calendars.Admin, or group leader | Slett en hendelse og dens bestillinger. Ledere av hendelsens gruppe kan slette den, og en som har sendt inn en forespørsel kan trekke tilbake sin egen ventende forespørsel |

Hendelsesposter inkluderer `photoUrl` (hendelsesbildet i 16:9 som vises på den offentlige hendelsessiden og i kommende hendelsesfliser), `tags` (kommaseparert, brukt av kalenderelementets taggfilter på nettsiden), og `notesViewRole` / `notesPostRole` (`staff` når `null`, `leaders` eller `members`), som styrer hendelsens `eventNote`-samtale. Se [Tilgangskontroll for gruppe- og arrangementsnotater](./messaging.md#group-and-event-notes-access-control). Offentlige svar for kuraterte hendelser inneholder også hver hendelses `photoUrl` og `tags`.

En arrangementsforespørsel (`POST /request`) er en hendelse med `approvalStatus` = `pending` og en `requestedBy`-person. Den blir stående i `GET /pending` til noen med Content.Edit eller Calendars.Admin godkjenner eller avslår den. Å godkjenne eller avslå hendelsen endrer ikke dens rom- og ressursbestillinger, som har sin egen status. Se [Hendelsesbestillinger](#event-bookings).

## RSVP-er for hendelser

Basissti: `/content/events`

RSVP-er hører til gruppehendelser og lagres per forekomst: ett svar (`yes`, `no` eller `maybe`) per person for hver `occurrenceStart`. «Gruppemedlem» nedenfor betyr et medlem av hendelsens gruppe.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/rsvps/group/:groupId?from=&to=` | JWT | Group member | RSVP-antall for gruppens hendelser i et datovindu (standard: nå til 90 dager frem). Returnerer én oppføring per forekomst med svar: `{ eventId, occurrenceStart, yes, no, maybe, mine }`, der `mine` er innringerens eget svar eller `null` |
| GET | `/:eventId/rsvps?occurrenceStart=` | JWT | Groups.Edit or group leader | List svarene for én forekomst: `[{ id, personId, response, occurrenceStart }]`. `400` uten `occurrenceStart`; `404` hvis hendelsen ikke finnes |
| POST | `/:eventId/rsvp` | JWT | Group member | Sett innringerens eget svar for én forekomst. Body: `{ occurrenceStart, response }`. Lagring på nytt erstatter det tidligere svaret. `400` når hendelsen har `rsvpDisabled` satt, `occurrenceStart` mangler, eller `response` ikke er `yes`, `no` eller `maybe`; `404` hvis hendelsen ikke finnes |
| DELETE | `/:eventId/rsvp?occurrenceStart=` | JWT | Group member | Fjern innringerens eget svar for én forekomst. `400` uten `occurrenceStart`; `404` hvis hendelsen ikke finnes |

## Unntak for hendelser

Basissti: `/content/eventExceptions`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Hent et hendelsesunntak etter ID |
| POST | `/` | JWT | Content.Edit, Calendars.Admin, or group leader | Opprett eller oppdater hendelsesunntak (batch). Ledere kan bare legge til unntak for hendelser i grupper de leder |
| DELETE | `/:id` | JWT | Content.Edit, Calendars.Admin, or group leader | Slett et hendelsesunntak |

## Hendelsesbestillinger {#event-bookings}

Basissti: `/content/eventBookings`

En bestilling reserverer et rom, eller et antall av en ressurs, for en hendelse, og har en `status` på `pending`, `approved` eller `rejected`. Bestillinger kobler hendelsesforespørslene under [Hendelser](#events) til [Rom](#rooms), [Ressurser](#resources), [Kalenderblokkeringer](#calendar-blockouts) og [Hendelsesmaler](#event-templates) i avsnittene nedenfor. En ny bestilling godkjennes med en gang når rommet eller ressursen ikke har en `approvalGroupId`, eller når personen som bestiller tilhører den gruppen; ellers forblir den `pending` til et medlem av godkjenningsgruppen, eller noen med Content.Edit eller Calendars.Admin, godkjenner eller avslår den. En planlagt jobb sender nye ventende bestillinger til medlemmene i godkjenningsgruppen som en samlet oppsummering. Blokkeringer markerer tidspunkter når et rom, en ressurs eller hele anlegget er utilgjengelig, og konfliktsjekken (`POST /content/events/conflicts`) rapporterer dem sammen med overlappende bestillinger. Maler er lagrede forhåndsinnstillinger for nye hendelser (tittel, beskrivelse, varighet, synlighet, rom og ressurser); API-et lagrer dem bare.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/event/:eventId` | JWT | — | List en hendelses bestillinger, hver med `roomName` eller `resourceName` |
| GET | `/calendar?startTime=&endTime=&roomId=&resourceId=` | JWT | — | List bestillinger som ikke er avvist, for en tilgjengelighetskalender. Hver rad legger til `eventTitle`, `eventStart`, `eventEnd`, `eventRecurrenceRule`, `roomName` og `resourceName`. Engangshendelser returneres når de overlapper vinduet (standard: nå til ett år frem); gjentakende hendelser returneres alltid, og klienten utvider dem. `roomId` og `resourceId` er valgfrie filtre |
| GET | `/pending` | JWT | — | Innboks for godkjenninger: ventende bestillinger, eldste forespørsel først, med detaljer om hendelse, rom og ressurs og en `conflicts`-matrise (samme form som `POST /content/events/conflicts`). Innringere med Content.Edit eller Calendars.Admin ser alle ventende bestillinger; andre innringere ser bare de der rommet eller ressursen har en godkjenningsgruppe de tilhører |
| GET | `/resolved` | JWT | — | Godkjenningshistorikk: godkjente og avviste bestillinger, sist avgjort først, begrenset til de samme bestillingene som `/pending` |
| POST | `/` | JWT | Content.Edit, Calendars.Admin, or group leader | Opprett eller oppdater bestillinger (batch). Hvert element har en `eventId`, en `roomId` eller en `resourceId` (`400` når begge sendes), en `quantity` (standard 1), og valgfritt `setupMinutes` / `teardownMinutes` (polstring rundt hver forekomst) eller `startTime` / `endTime` (et absolutt vindu som brukes i stedet for hendelsens tider). Ledere kan bare bestille for hendelser i grupper de leder. En ny bestilling registrerer innringeren som `requestedBy` og får sin status fra godkjenningsgruppe-regelen over. En oppdatering lagrer bare `quantity`, `status`, oppsett-/nedrivingsminuttene og `startTime` / `endTime`: hendelsen, rommet og ressursen til en bestilling er faste når den er opprettet, og bare innringere med Content.Edit eller Calendars.Admin kan sette `status` (for en leder beholdes den, eller beregnes på nytt når antallet, oppsett-/nedrivingsminuttene eller `startTime` / `endTime` endres, slik at en godkjent bestilling kan gå tilbake til `pending`). `404` når en `id` ikke finnes |
| POST | `/:id/approve` | JWT | Content.Edit, Calendars.Admin, or approval group member | Godkjenn en bestilling: setter `status` til `approved`, lagrer `resolvedBy` og `resolvedDate`, og varsler den som sendte forespørselen. Valgfri body: `{ publish?, curatedCalendarId? }`. `publish: true` gjør også bestillingens hendelse offentlig og krever Content.Edit eller Calendars.Admin; med `curatedCalendarId` legges hendelsen også til i den kuraterte kalenderen, noe som krever Content.Edit (`400` hvis kalenderen ikke finnes). `404` hvis bestillingen ikke finnes |
| POST | `/:id/reject` | JWT | Content.Edit, Calendars.Admin, or approval group member | Avslå en bestilling: setter `status` til `rejected`, lagrer `resolvedBy` og `resolvedDate`, og varsler den som sendte forespørselen. Body: `{ reason? }` (valgfritt; de første 500 tegnene legges til i varselet). `404` hvis bestillingen ikke finnes |
| DELETE | `/:id` | JWT | Content.Edit or own request | Slett en bestilling. Innringere uten Content.Edit kan bare slette bestillinger de har sendt inn. `404` hvis bestillingen ikke finnes |

## Rom {#rooms}

Basissti: `/content/rooms`

Rom som hendelser kan bestille. Felt: `name`, `description`, `capacity`, `categoryName`, `active` og `approvalGroupId` (gruppen hvis medlemmer godkjenner bestillinger av rommet; tom betyr at bestillinger ikke trenger godkjenning).

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Hent et rom etter ID |
| GET | `/` | JWT | — | List alle rom, sortert etter navn |
| POST | `/` | JWT | Content.Edit | Opprett eller oppdater rom (batch) |
| DELETE | `/:id` | JWT | Content.Edit | Slett et rom. Bestillinger og blokkeringer som refererer til det, blir stående |

## Ressurser {#resources}

Basissti: `/content/resources`

Gjenstander som hendelser kan bestille etter antall. Felt: `name`, `description`, `quantity` (hvor mange kirken har; konfliktsjekken rapporterer en konflikt når overlappende bestillinger ville trenge flere), `categoryName`, `active` og `approvalGroupId` (samme betydning som for rom).

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Hent en ressurs etter ID |
| GET | `/` | JWT | — | List alle ressurser, sortert etter navn |
| POST | `/` | JWT | Content.Edit | Opprett eller oppdater ressurser (batch) |
| DELETE | `/:id` | JWT | Content.Edit | Slett en ressurs. Bestillinger og blokkeringer som refererer til den, blir stående |

## Kalenderblokkeringer {#calendar-blockouts}

Basissti: `/content/calendarBlockouts`

En blokkering markerer et tidsrom (`startTime` til `endTime`, med en valgfri `reason`) som utilgjengelig for ett rom (`roomId`), én ressurs (`resourceId`), eller alle rom og ressurser når ingen av dem er satt. Blokkeringer hindrer ikke at en bestilling lagres; de rapporteres av konfliktsjekken.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Hent en blokkering etter ID |
| GET | `/` | JWT | — | List alle blokkeringer, sortert etter starttid |
| POST | `/` | JWT | Content.Edit | Opprett eller oppdater blokkeringer (batch) |
| DELETE | `/:id` | JWT | Content.Edit | Slett en blokkering |

## Hendelsesmaler {#event-templates}

Basissti: `/content/eventTemplates`

Lagrede forhåndsinnstillinger for å opprette hendelser. Felt: `name`, `title`, `description`, `durationMinutes`, `visibility`, `roomIds` og `resourcesJson` (begge lagres som strenger, nøyaktig slik de ble sendt).

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Hent en hendelsesmal etter ID |
| GET | `/` | JWT | — | List alle hendelsesmaler, sortert etter navn |
| POST | `/` | JWT | Content.Edit | Opprett eller oppdater hendelsesmaler (batch) |
| DELETE | `/:id` | JWT | Content.Edit | Slett en hendelsesmal |

## Kuraterte kalendere

Basissti: `/content/curatedCalendars`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Hent en kuratert kalender etter ID |
| GET | `/` | JWT | — | List alle kuraterte kalendere |
| POST | `/` | JWT | Content.Edit | Opprett eller oppdater kuraterte kalendere (batch) |
| DELETE | `/:id` | JWT | Content.Edit | Slett en kuratert kalender |

## Kuraterte hendelser

Basissti: `/content/curatedEvents`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/calendar/:curatedCalendarId?withoutEvents` | JWT | — | Hent kuraterte hendelser for en kalender (inkluderer hendelsesdetaljer og unntaksdatoer med mindre `?withoutEvents` er satt) |
| GET | `/public/calendar/:churchId/:curatedCalendarId` | Public | — | Hent offentlige kuraterte hendelser for en kalender |
| GET | `/:id` | JWT | — | Hent en kuratert hendelse etter ID |
| GET | `/` | JWT | — | List alle kuraterte hendelser |
| POST | `/` | JWT | Content.Edit | Opprett eller oppdater kuraterte hendelser. Støtter en `eventIds`-matrise for å legge til bestemte gruppehendelser |
| DELETE | `/:id` | JWT | Content.Edit | Slett en kuratert hendelse |
| DELETE | `/calendar/:curatedCalendarId/event/:eventId` | JWT | Content.Edit | Fjern en bestemt hendelse fra en kuratert kalender |
| DELETE | `/calendar/:curatedCalendarId/group/:groupId` | JWT | Content.Edit | Fjern alle hendelser for en gruppe fra en kuratert kalender |

## Påmeldinger

Basissti: `/content/registrations`

Arrangementspåmelding med prisede deltakertyper, tilleggsvalg, rabattkoder, betalinger og venteliste. [Arrangementspåmeldinger](../../architecture/registrations.md) beskriver datamodellen og flytene i sin helhet. Regler som gjelder på tvers av påmeldingsavsnittene:

- En påmelding har en `status` på `pending` (venter på betaling), `confirmed`, `waitlisted` eller `cancelled`. Bare `pending`- og `confirmed`-påmeldinger teller mot hendelsens `capacity`, en deltakertypes eller et valgs `capacity`, og en rabattkodes `maxUses`.
- Priser beregnes på serveren ut fra type-id-ene, valg-id-ene og antallene i forespørselen. `totalAmount` er prisen etter eventuell rabatt, `amountPaid` er betalinger minus refusjoner, og det som gjenstår å betale er differansen.
- Påmeldingsskjemaet kjøres uten innlogging, så de offentlige rutene tar `churchId` i query-strengen eller i body-en.
- Påmeldingseieren (personen en påmelding tilhører) kan lese, redigere, betale for og avbestille sin egen påmelding. Andre trenger Registrations.View for å lese og Registrations.Edit for å endre.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/event/:eventId` | JWT | Registrations.View or group leader | List alle påmeldinger for en hendelse (alle statuser), eldste først, hver med sine `members`. Ledere av hendelsens gruppe kan også kalle den |
| GET | `/event/:eventId/count?churchId=` | Public | — | Returnerer `{ count }`: antall `pending`- og `confirmed`-påmeldinger for hendelsen (påmeldinger, ikke deltakere). `400` uten `churchId` |
| GET | `/event/:eventId/household` | JWT | — | Returnerer `{ personIds }`: innringeren og medlemmene i innringerens husstand som allerede står på en påmelding til hendelsen som ikke er avbestilt, enten som eier eller deltaker. Tom når brukeren ikke har en personpost |
| GET | `/person/:personId` | JWT | Registrations.View or own record | List påmeldingene en person har gjort (som eier), nyeste først, hver med sin `event` og `members` |
| GET | `/:id` | JWT | Registrations.View or own registration | Hent en påmelding med dens `members`, `selectionChoices`, `payments` og `event`. Returnerer et tomt objekt når den ikke finnes |
| POST | `/register` | Public | — | Send inn en påmelding som gjest, som innlogget medlem, eller som staff som legger til noen andre. Body: `{ churchId, eventId, guestInfo?: { firstName, lastName, email, phone? }, personId?, members: [{ firstName, lastName, registrationTypeId?, personId? }], selections?: [{ selectionId, quantity? }], couponCode?, formSubmissionId?, payLater?, captchaPass? }`, pluss betalingsfelt når en belastning forfaller. Returnerer påmeldingen med dens `members` (`personId` og `householdId` utelates for innringere uten personpost). Reglene og statuskodene står under [Påmelding](#registering) |
| PUT | `/:id` | JWT | Registrations.Edit or own registration | Rediger en påmelding. Body: `{ notes?, formSubmissionId?, members?, selections? }`. `members` og `selections` erstatter de lagrede når de sendes, med de samme kontrollene som `POST /register` (`400` ugyldig type, valg eller antall; `409` `type-full` eller `selection-full`, som lar påmeldingen være uendret; `409` `already-registered`), og en eier kan bare koble deltakere fra sin egen husstand. `totalAmount` beregnes da på nytt, og påmeldingens rabattkode beholdes så lenge `minMembers` fortsatt er oppfylt. Det belastes eller refunderes ingenting, så en endret total vises som et utestående beløp. `404` hvis påmeldingen ikke finnes |
| POST | `/:id/promote` | JWT | Registrations.Edit | Flytt en påmelding fra ventelisten når hendelsen har plass. Den blir `pending` når et beløp skyldes, og ellers `confirmed`, og eieren får en e-post. `409` når det ikke er plass, eller påmeldingen ikke står på ventelisten; `404` hvis den ikke finnes |
| POST | `/:id/cancel` | JWT | Registrations.Edit or own registration | Avbestill en påmelding: setter `status` til `cancelled` og `cancelledDate`, sender webhooken `registration.cancelled`, sender en e-post til eieren, og flytter deretter den eldste påmeldingen på ventelisten opp hvis hendelsen har plass. Betalinger beholdes, og ingenting refunderes. `403` når en eier avbestiller og hendelsen har `allowSelfCancel` slått av; `400` hvis den allerede er avbestilt; `404` hvis den ikke finnes |
| POST | `/:id/restore` | JWT | Registrations.Edit | Gjenopprett en avbestilt påmelding til `pending` (et beløp skyldes) eller `confirmed`. `400` hvis den ikke er avbestilt. `409` med en `code` når den ikke lenger får plass: `already-registered` (noen på den står på en annen påmelding; `personIds` lister dem), `event-full`, `type-full` (med `registrationTypeId`) eller `coupon-max-uses`. `404` hvis den ikke finnes |
| DELETE | `/:id` | JWT | Registrations.Edit | Slett en påmelding permanent sammen med deltakerne og valgene, og flytt deretter den eldste påmeldingen på ventelisten opp hvis hendelsen har plass. `409` med `code: "registration-has-payments"` når det finnes en betaling eller refusjon registrert; avbestill den i stedet |

### Påmelding {#registering}

`POST /register` bruker disse reglene. Hvis ikke noe annet er nevnt, lagres ingenting når en regel brytes.

- **Hendelse.** `404` hvis hendelsen ikke finnes. `400` hvis påmelding ikke er aktivert, ikke har åpnet ennå (`registrationOpenDate`) eller er stengt (`registrationCloseDate`).
- **Gjester.** En innringer som ikke er logget inn, eller som er logget inn i en annen menighet, behandles som en gjest i reglene nedenfor.
- **Hastighetsbegrensning.** Gjester får `429` etter 30 registreringer i timen fra én IP-adresse, eller 5 i timen for én gjest-e-post. Mislykkede belastninger begrenses også: `429` etter 15 i timen, talt per innlogging for et innlogget medlem og per IP-adresse for en gjest.
- **Eier.** Med `guestInfo` er eieren personen i kirken som har den e-posten, eller en ny person opprettet med medlemsstatus `Guest`. Uten den registrerer et innlogget medlem seg selv ved å sende sin egen `personId`. En innringer med Registrations.Edit i den kirken som sender en annen persons `personId`, legger til den personen som staff (`404` hvis personen ikke finnes), og den påmeldingen belastes aldri. `409` hvis eieren allerede har en påmelding til hendelsen som ikke er avbestilt.
- **Deltakere og valg.** `400` for en deltakertype eller et valg som ikke er et aktivt valg for denne hendelsen, for et antall som ikke er et heltall på 1 eller mer, og, når hendelsen har en prisad deltakertype, for en forespørsel uten deltakere eller med en deltaker uten type. En deltakers `personId` beholdes bare for personer i eierens husstand; staff-tillegg er ikke begrenset, og en gjestinnsending fra en innringer uten personpost kan ikke koble til noen. Med mindre `guestInfo` ble sendt, returnerer kallet `409` med `status: "already-registered"` og `personIds` når eieren eller en koblet deltaker allerede står på en annen påmelding som ikke er avbestilt.
- **Pris.** Totalen er hver deltakers typepris `price` pluss hvert valgs `price` ganger antallet. En `couponCode` valideres på nytt her og rabatten brukes; en ugyldig kode gir `400` med en `reason` (listet under [Påmeldingskuponger](#registration-coupons)).
- **Kapasitet.** Når hendelsen er full, lagres påmeldingen som `waitlisted` hvis hendelsen har `waitlistEnabled` (ingen betaling tas, og svaret har `status: "waitlisted"`); ellers returnerer kallet `409` med `status: "full"`. En full deltakertype gir `409` med `status: "type-full"` og `registrationTypeId`, og et fullt valg gir `409` med `status: "selection-full"` og `selectionId`.
- **Betaling.** En total på null blir `confirmed` med en gang. Enhver annen påmelding starter som `pending` og belastes i samme kall, unntatt når den er lagt til av staff, kirken ikke har en betalingsløsning, eller `payLater: true` er sendt og hendelsen har `allowPayLater` (`400` når hendelsen ikke tillater det). Belastningen er beløpet som forfaller nå: `depositAmount` for deltakertyper som har et, full pris for alt annet, og aldri mer enn den rabatterte totalen. Betalingsfeltene er `provider` eller `gatewayId` (ett av dem er påkrevd), `type` (standard `card`), `token` eller `id`, `customerId`, `paymentMethodId` og `currency`. En vellykket belastning registreres som en betaling og bekrefter påmeldingen, og det som gjenstår blir et utestående beløp. En mislykket belastning returnerer `400`. Når captcha-håndhevelse er på, må en gjest også sende en `captchaPass` fra `POST /giving/donate/captcha-verify`, ellers returnerer kallet `403`.
- **Etterpå.** En lagret påmelding sender webhooken `registration.created` og en bekreftelse på e-post til eieren. En venteliste-påmelding får e-posten, men ingen webhook. Hvis betalingsløsningen ber om ytterligere kundeautentisering, returnerer kallet den fortsatt `pending`-påmeldingen med et `payment`-objekt; ingen betaling registreres, og ingen webhook eller e-post sendes.

## Betalinger for påmeldinger

Basissti: `/content/registrations`

Hver pengebevegelse på en påmelding er en rad i dens betalingsregnskap, med en `kind`: `charge` (en nettbetaling via kirkens betalingsløsning), `payment` (registrert av staff) eller `refund`. Belastninger og betalinger øker `amountPaid`. Refusjoner senker den, og endrer aldri påmeldingens `status`.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/payments/:registrationId` | JWT | Registrations.View or own registration | List regnskapsradene for en påmelding, eldste først: `{ id, registrationId, kind, method, amount, currency, provider, transactionId, status, personId, createdDate }`. `404` hvis påmeldingen ikke finnes |
| POST | `/:id/pay` | JWT | Registrations.Edit or own registration | Belast hele det utestående beløpet via kirkens betalingsløsning. Body: betalingsfeltene i `POST /register` (`provider` eller `gatewayId`, `type`, `token` eller `id`, `customerId`, `paymentMethodId`, `currency`). Registrerer en `charge`-rad og bekrefter en `pending`-påmelding når den er betalt i sin helhet; returnerer påmeldingen. `429` etter 15 mislykkede belastninger i timen (delt med `POST /register`), unntatt for innringere med Registrations.Edit. Hvis betalingsløsningen ber om ytterligere kundeautentisering, returneres påmeldingen med et `payment`-objekt, og ingenting registreres. `409` mens den er `waitlisted`; `400` når det ikke er noe utestående beløp eller belastningen mislykkes; `404` hvis påmeldingen ikke finnes |
| POST | `/:id/payments` | JWT | Registrations.Edit | Registrer en betaling utenfor nettet. Body: `{ amount, method, checkNumber? }`, med `method` som en av `cash`, `check` eller `other` (`checkNumber` beholdes bare for sjekker). `400` med mindre `amount` er over null, har høyst to desimaler og ikke er mer enn det utestående beløpet. Bekrefter en `pending`-påmelding når den er betalt i sin helhet. `409` for en avbestilt eller ventelistet påmelding, for samme betaling registrert igjen innen 60 sekunder, eller når påmeldingen endret seg under lagringen. Returnerer `{ registration, payments }` |
| POST | `/:id/refunds` | JWT | Registrations.Edit | Registrer en refusjon utenfor nettet; ingen betalingsløsning kalles. Samme body som `/:id/payments`. `400` når `amount` er ugyldig eller mer enn `amountPaid`; `409` for samme refusjon registrert igjen innen 60 sekunder, eller når påmeldingen endret seg under lagringen. Returnerer `{ registration, payments }` |
| POST | `/payments/:paymentId/refund` | JWT | Registrations.Edit | Refunder en nettbelastning, helt eller delvis, via betalingsløsningen. Body: `{ amount }`. `400` når betalingen ikke er en nettbelastning, `amount` er mer enn det som er igjen av belastningen etter tidligere refusjoner eller mer enn påmeldingens `amountPaid`, betalingsløsningen ikke støtter refusjoner, eller betalingsløsningen avslår. `409` når en annen refusjon på påmeldingen pågår. `404` hvis betalingen ikke finnes. Returnerer `{ registration, payments }` |
| POST | `/event/:eventId/balance-reminders` | JWT | Registrations.Edit | Send en e-post til hver eier av `pending`- eller `confirmed`-påmelding på hendelsen som fortsatt skylder et beløp og har en e-postadresse: totalen, betalt beløp og utestående beløp, med en lenke til å betale. Returnerer `{ sent }`. `404` hvis hendelsen ikke finnes |

## Påmeldingstyper

Basissti: `/content/registrations/types`

Deltakertyper (for eksempel Voksen og Barn) setter prisen per deltaker. Felt: `eventId`, `name`, `description`, `price`, `depositAmount` (valgfritt; belastes per deltaker ved påmelding i stedet for full pris), `capacity`, `minAgeYears`, `maxAgeYears`, `formId`, `sort` og `active`. Aldersgrensene lagres for at klientene skal bruke dem; API-et håndhever dem ikke.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/event/:eventId?churchId=` | Public | — | List en hendelses aktive deltakertyper, sortert etter `sort`, hver med `used` (deltakere av den typen på `pending`- eller `confirmed`-påmeldinger) og `remainingCapacity` (`null` når typen ikke har en `capacity`). `400` uten `churchId` |
| POST | `/` | JWT | Registrations.Edit | Opprett eller oppdater deltakertyper (batch). `400` når en `depositAmount` er null eller mindre, eller mer enn `price` |
| DELETE | `/:id` | JWT | Registrations.Edit | Slett en deltakertype |

## Påmeldingsvalg

Basissti: `/content/registrations/selections`

Valg er prisede tilleggsvalg som velges etter antall. Felt: `eventId`, `name`, `description`, `price`, `capacity` (totalt antall tilgjengelig på tvers av alle påmeldinger), `maxQuantity`, `sort` og `active`. `maxQuantity` lagres for at klientene skal bruke den; API-et håndhever den ikke.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/event/:eventId?churchId=` | Public | — | List en hendelses aktive valg, sortert etter `sort`, hver med `used` (totalt antall valgt på `pending`- eller `confirmed`-påmeldinger) og `remainingCapacity` (`null` når valget ikke har en `capacity`). `400` uten `churchId` |
| POST | `/` | JWT | Registrations.Edit | Opprett eller oppdater valg (batch) |
| DELETE | `/:id` | JWT | Registrations.Edit | Slett et valg |

## Påmeldingskuponger {#registration-coupons}

Basissti: `/content/registrations/coupons`

Rabattkoder for én hendelse. Felt: `eventId`, `code` (matches uten hensyn til store og små bokstaver), `discountType` (`percent` eller `amount`), `value`, `startDate`, `endDate`, `minMembers` (minste antall deltakere), `maxUses` og `active`. En prosentrabatt trekker `value` prosent fra totalen, og en beløpsrabatt trekker fra `value`; totalen går aldri under null. En kode avvises med en av disse grunnene: `not-found`, `inactive`, `not-started`, `expired`, `min-members` eller `max-uses`.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/event/:eventId` | JWT | Registrations.Edit | List en hendelses rabattkoder, hver med `uses` (`pending`- og `confirmed`-påmeldingene som har brukt den) |
| POST | `/validate` | Public | — | Sjekk en rabattkode før betaling. Body: `{ churchId, eventId, code, memberCount? }` (`memberCount` er standard 1). Returnerer `{ valid: true, discountType, value }` eller `{ valid: false, reason }`. `400` uten `churchId`; `429` etter 30 sjekker i timen fra én IP-adresse |
| POST | `/` | JWT | Registrations.Edit | Opprett eller oppdater rabattkoder (batch) |
| DELETE | `/:id` | JWT | Registrations.Edit | Slett en rabattkode |

## Filer

Basissti: `/content/files`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:contentType/:contentId` | JWT | — (People.View for person files) | Hent filer etter innholdstype og innholds-ID. Innholdstypen `person` (filer på en persons post, med person-ID-en som `contentId`) krever People.View (`401`) |
| GET | `/` | JWT | — | List alle filer for kirkens nettside |
| GET | `/:id` | JWT | — (People.View for person files) | Hent en fil etter ID. En personfil (innholdstype `person`) krever People.View (`401`) |
| GET | `/download/:id` | Public | — | Last ned en fil etter ID. Svaret er normalt en `302`-omdirigering til der bytene er lagret; for en fil på en tilkoblet Google Drive-, Dropbox- eller OneDrive-konto er det en kortlivet lenke fra leverandøren, som gjenbrukes i opptil 30 minutter. Filer med innholdstype `website` eller `arrangement` er åpne for alle. Andre filer krever en JWT for filens kirke (`401`). Personfiler (innholdstype `person`) krever de signerte query-verdiene `exp` og `sig` som utstedes av `/download/:id/link` (`401` når de mangler, er feil eller er utløpt). `404` hvis filen ikke finnes |
| GET | `/download/:id/link` | JWT | — (People.View for person files) | Hent en URL for nedlasting av en fil: `{ url }`. For de fleste filer er det filens `contentPath`. For en personfil er det en signert `/download/:id`-lenke som er gyldig i 5 minutter, og innringeren trenger People.View (`401`). `404` hvis filen ikke finnes |
| GET | `/sync/:teamId/:fileName` | JWT | Content.Edit or group member | Finn hvor et teams FreeShow-synkarkiv er lagret. `teamId` er gruppe-id-en, og `fileName` må være `current.zip` eller `previous.zip` (ellers `400`). Returnerer `{ external: false }` når arkivet ligger på plattformens innholdsvert på den vanlige stien, eller `{ external: true, url, md5, modified, size }` når kirkens tilkoblede Google Drive holder det (bare `external` returneres til den første opplastingen) |
| POST | `/` | JWT | Content.Edit* (People.Edit for person files) | Last opp filer (base64). *Også tillatt hvis brukeren er medlem av gruppen som matcher `contentId` (bare innholdstype `group`). Det base64-innholdet kan ikke dekodes til mer enn 25 MB (`400` `file_too_large`). En batch som inneholder en personfil (innholdstype `person`) krever People.Edit i stedet: hver fil i den må være en personfil med person-ID-en som `contentId` og et `fileName` (`400` `invalid_file`), hver lagres alltid som en ny fil, og en persons filer kan til sammen være på høyst 100 MB (`400` `storage_quota_exceeded`) |
| POST | `/postUrl` | JWT | Content.Edit* (People.Edit for person files) | Hent en forhåndssignert S3-opplastings-URL. *Også tillatt for gruppemedlemmer. Maks 100 MB per innholdselement. For en personfil (innholdstype `person`) trenger innringeren People.Edit i stedet, `contentId` må være person-ID-en, og `fileName` er påkrevd (`400` `invalid_file`), og en persons filer kan til sammen være på høyst 100 MB (`400` `storage_quota_exceeded`) |
| DELETE | `/:id` | JWT | Content.Edit* (People.Edit for person files) | Slett en fil og fjern den fra lagringen. *Også tillatt for gruppemedlemmer. Sletting av en personfil (innholdstype `person`) krever People.Edit i stedet. `404` hvis filen ikke finnes |

## Lagringsleverandører

Basissti: `/content/storage`

En kirke kan koble til sin egen lagring for filer som lastes opp gjennom `/content/files`: `googledrive`, `dropbox`, `onedrive`, eller en S3-kompatibel bøtte (`s3`). Én leverandør er aktivert om gangen, og uten noen aktivert går filene til plattformens standardlagring. Se [Lagring med egen leverandør](../../architecture/byos-storage.md) for opplastings- og nedlastingsflytene.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/providers` | JWT | Content.Edit or Settings.Edit | List kirkens poster for lagringsleverandører som `{ id, churchId, provider, enabled, settings, apiKey, apiSecret, connected }`. Hemmeligheter returneres aldri: `apiKey` og `apiSecret` viser `********` når de er satt, og `connected` forteller om OAuth-tokener er lagret |
| GET | `/status` | JWT | — | Hent lagringen kirkens opplastinger bruker nå: `{ provider }` (`churchapps` er plattformens standard), pluss `usedBytes` og `quotaBytes` når leverandøren rapporterer en kvote, eller `error: "unavailable"` når kvoteoppslaget mislykkes |
| POST | `/providers` | JWT | Content.Edit | Opprett eller oppdater leverandørposter (batch). Felt: `provider`, `enabled`, `apiKey`, `apiSecret` og `settings` (en JSON-streng; for `s3` inneholder den `endpoint`, `region`, `bucket` og `publicBase`). Et element uten `id` oppdaterer kirkens eksisterende post for samme `provider`. Å sende `********` beholder den lagrede nøkkelen eller hemmeligheten, og OAuth-tokener kan ikke settes gjennom denne ruten. Å aktivere en post deaktiverer kirkens andre poster. `400` når `settings` ikke er gyldig JSON, eller dens `endpoint` ikke er en `https`-URL eller peker på en blokkert eller privat vert |
| POST | `/exchange` | JWT | Content.Edit | Fullfør en OAuth-tilkobling. Body: `{ provider, code, codeVerifier, redirectUri }`, der `provider` er en av `googledrive`, `dropbox` eller `onedrive`. Bytter autorisasjonskoden mot tokener, lagrer dem kryptert på kirkens post for den leverandøren, aktiverer den og deaktiverer de andre. Returnerer den maskerte posten. `400` for en ukjent leverandør eller en mislykket utveksling |
| DELETE | `/providers/:id` | JWT | Content.Edit | Koble fra en leverandør. Når filer fortsatt er lagret hos den, beholdes posten, men deaktiveres, slik at nedlastinger og slettinger fortsatt fungerer, og svaret er `{ disabled: true, fileCount }`. Ellers slettes posten |

## Galleri

Basissti: `/content/gallery`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/stock/:folder` | Public | — | List stockfoto i en mappe |
| GET | `/:folder` | JWT | Content.Edit or group leader | List galleribilder i en mappe. Ledere av hvilken som helst gruppe kan kalle den uten Content.Edit |
| POST | `/requestUpload` | JWT | Content.Edit or group leader | Hent en forhåndssignert S3-opplastings-URL for et galleribilde. Body: `{ folder, fileName, contentType?, size? }`. Ledere av hvilken som helst gruppe kan kalle den uten Content.Edit, men bare for filer med endelsen `.jpg`, `.jpeg`, `.png`, `.webp` eller `.gif`, og der `contentType`, når den er sendt, er `image/jpeg`, `image/png`, `image/webp` eller `image/gif` (ellers `400`); bildet deres lagres under et tilfeldig filnavn. Returnerer et tomt objekt når API-et ikke lagrer filer i S3 |
| POST | `/upload` | JWT | Content.Edit or group leader | Last opp et galleribilde i forespørselens body, for selvdrevne installasjoner som lagrer filer på disk; når API-et lagrer filer i S3, returnerer det `400`, og `/requestUpload` må brukes. Body: `{ folder, fileName, contentType, fileContents }`, med `fileContents` som base64 (maks 25 MB, ellers `400`). Returnerer `{ key }`. Ledere av hvilken som helst gruppe kan laste opp uten Content.Edit, men bare `.jpg`-, `.jpeg`-, `.png`-, `.webp`- eller `.gif`-bilder (ellers `400`), som lagres under et tilfeldig filnavn |
| DELETE | `/:folder/:image` | JWT | Content.Edit | Slett et galleribilde |

## Bibler

Basissti: `/content/bibles`

Alle bibelendepunktene er offentlige (ingen autentisering kreves). Data hentes fra eksterne kilder og caches lokalt. Forespørsler til api.bible tidsavbrytes etter 15 sekunder; en tidsavbrytelse returnerer **504**.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | Public | — | List alle bibeloversettelser (henter fra kilden når cachen er tom) |
| GET | `/stats?startDate=&endDate=` | Public | — | Hent statistikk over bibelsøk for et datointervall |
| GET | `/availableTranslations/:source` | Public | — | List tilgjengelige oversettelser fra en kilde (f.eks. api.bible) |
| GET | `/updateTranslations` | Public | — | Synkroniser alle oversettelser fra alle kilder |
| GET | `/updateTranslations/:source` | Public | — | Synkroniser oversettelser fra en bestemt kilde |
| GET | `/updateCopyrights` | Public | — | Oppdater opphavsrettsinfo for oversettelser som mangler den |
| GET | `/:translationKey/updateCopyright` | Public | — | Oppdater opphavsrett for en bestemt oversettelse |
| GET | `/:translationKey/search?query=&limit=` | Public | — | Søk etter vers i en oversettelse |
| GET | `/:translationKey/books` | Public | — | Hent bøker for en oversettelse (caches lokalt) |
| GET | `/:translationKey/:bookKey/chapters` | Public | — | Hent kapitler for en bok (caches lokalt) |
| GET | `/:translationKey/chapters/:chapterKey/verses` | Public | — | Hent vers for et kapittel (caches lokalt) |
| GET | `/:translationKey/verses/:startVerseKey-:endVerseKey` | Public | — | Hent versteksten for et intervall. Logger oppslag. Noen oversettelser hopper over caching av lisenshensyn |

### Eksempel: Hent versetekst

```
GET /content/bibles/de4e12af7f28f599-02/verses/GEN.1.1-GEN.1.3
```

```json
[
  { "verseKey": "GEN.1.1", "content": "In the beginning God created the heavens and the earth.", "bookKey": "GEN", "chapterNumber": 1, "verseNumber": 1 },
  { "verseKey": "GEN.1.2", "content": "Now the earth was formless and empty...", "bookKey": "GEN", "chapterNumber": 1, "verseNumber": 2 },
  { "verseKey": "GEN.1.3", "content": "And God said, \"Let there be light,\" and there was light.", "bookKey": "GEN", "chapterNumber": 1, "verseNumber": 3 }
]
```

## Sanger

Basissti: `/content/songs`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/search?q=` | JWT | — | Søk etter sanger |
| GET | `/categories` | JWT | — | Kirkens sangkategorinavn, mest brukte først |
| GET | `/:id` | JWT | — | Hent en sang etter ID |
| GET | `/` | JWT | Content.Edit | List alle sanger |
| POST | `/` | JWT | Content.Edit | Opprett eller oppdater sanger (batch). `categoryName` trimmes og kuttes til 50 tegn; en tom verdi fjerner den |
| POST | `/import` | JWT | — | Importer sanger fra FreeShow (batch) |
| DELETE | `/:id` | JWT | Content.Edit | Slett en sang |

## Sangdetaljer

Basissti: `/content/songDetails`

Sangdetaljer er globale (ikke knyttet til en kirke). De representerer kanoniske sangmetadata som deles mellom kirker.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Hent en sangdetalj etter ID (global) |
| GET | `/` | JWT | — | List sangdetaljer for kirken. Med `?limit=&offset=&search=&category=` (en eller flere av dem) returnerer den `{ songDetails, count }`, én side med rader der hver sang har `songId` og `categoryName`; `category` beholder bare sanger i den kategorien |
| POST | `/create` | JWT | — | Opprett en sangdetalj fra en PraiseCharts-ID (returnerer den eksisterende hvis den allerede er opprettet). Henter metadata automatisk fra PraiseCharts og MusicBrainz |
| POST | `/` | JWT | — | Opprett eller oppdater sangdetaljer (batch) |

## Sangdetaljlenker

Basissti: `/content/songDetailLinks`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Hent en sangdetaljlenke etter ID |
| GET | `/songDetail/:songDetailId` | JWT | — | Hent alle lenker for en sangdetalj |
| GET | `/church/:service` | JWT | Content.Edit | List lenkene for én tjeneste (lenkens `service`-verdi, for eksempel `CCLI` eller `Spotify`) for hver sang i kirkens bibliotek |
| POST | `/` | JWT | Content.Edit | Opprett eller oppdater sangdetaljlenker (batch). Henter MusicBrainz-data automatisk når den er koblet. `400` når en `MusicBrainz`-lenkes `serviceKey` ikke er en innspillings-id (en UUID). Sangdetaljer deles mellom kirker, så for innringere uten Server.Admin: en eksisterende lenke kan bare endres mens ingen andre kirkes sanger bruker dens sangdetalj (`403` ellers, og også når `id` er ukjent eller `songDetailId` ikke samsvarer med den lagrede lenken); `url` bygges på nytt på serveren fra `service` og `serviceKey` for tjenestene API-et kjenner (som `CCLI`, `Spotify` og `YouTube`); og en lenke for en annen tjeneste, eller med en `serviceKey` som er tom eller inneholder mellomrom, godtas bare på en sangdetalj som ingen andre kirke bruker (`400` ellers) |
| DELETE | `/:id` | JWT | Content.Edit | Slett en sangdetaljlenke. Uten Server.Admin: `403` når lenken ikke finnes, eller dens sangdetalj brukes av en annen kirkes sanger |

## Arrangementer

Basissti: `/content/arrangements`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Hent et arrangement etter ID |
| GET | `/song/:songId` | JWT | Content.Edit | Hent arrangementer for en sang |
| GET | `/songDetail/:songDetailId` | JWT | Content.Edit | Hent arrangementer for en sangdetalj |
| GET | `/` | JWT | Content.Edit | List alle arrangementer. Legg til `?summary=1` for å utelate tekster (brukes av eksportene på sangsiden, siden full liste over et stort bibliotek kan overskride svargrensen på 6 MB) |
| POST | `/` | JWT | Content.Edit | Opprett eller oppdater arrangementer (batch) |
| POST | `/freeShow/missing` | JWT | — | Finn FreeShow-id-er som ikke finnes i kirken. Body: `{ freeShowIds: string[] }` |
| DELETE | `/:id` | JWT | Content.Edit | Slett et arrangement (sletter også toneartene; sletter sangen hvis ingen arrangementer er igjen) |

## Arrangementtonearter

Basissti: `/content/arrangementKeys`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/presenter/:churchId/:id` | Public | — | Hent arrangementtonearten med full sangdata for presentatørvisningen |
| GET | `/:id` | JWT | — | Hent en arrangementtoneart etter ID |
| GET | `/arrangement/:arrangementId` | JWT | Content.Edit | Hent tonearter for et arrangement |
| GET | `/` | JWT | Content.Edit | List alle arrangementtonearter |
| POST | `/` | JWT | Content.Edit | Opprett eller oppdater arrangementtonearter (batch) |
| DELETE | `/:id` | JWT | Content.Edit | Slett en arrangementtoneart |

## Innstillinger

Basissti: `/content/settings`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/my` | JWT | — | Hent gjeldende brukers innstillinger |
| GET | `/` | JWT | Settings.Edit | Hent alle innstillinger for kirken |
| GET | `/public/:churchId` | Public | — | Hent offentlige innstillinger for en kirke (returnert som nøkkel-verdi-par) |
| GET | `/imports?type=&playlistId=&channelId=` | JWT | Settings.Edit | List kirkens automatiske importinnstillinger for prekener. Hver `autoImportSermons`-innstilling returneres som `{ id, churchId, keyName, playlistId }`, pluss kanalen som `youtubeChannelId` eller `vimeoChannelId`. Med både `playlistId` og `channelId` returneres bare importen for den spillelisten og kanalen (en tom matrise når det ikke finnes noen); `type` sier da om `channelId` er en `youtube`-kanal, ellers behandles den som en Vimeo-kanal |
| POST | `/my` | JWT | — | Lagre innstillinger på brukernivå (støtter opplasting av bilde som base64) |
| POST | `/` | JWT | Settings.Edit | Lagre innstillinger på kirkenivå (støtter opplasting av bilde som base64). En batch som inkluderer innstillingen `blogFooterHtml` krever også Content.Edit (`401`) |
| DELETE | `/my/:id` | JWT | — | Slett en brukerinnstilling |

## Forhåndsvisning

Basissti: `/content/preview`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/data/:key` | Public | — | Last inn forhåndsvisningsdata for strømming for en kirke etter underdomenenøkkel (faner, lenker, tjenester, prekener) |

## Galleri (stockfoto)

Basissti: `/content/stock`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| POST | `/search` | Public | — | Søk etter stockfoto på Pexels. Body: `{ term: "church" }` |

## PraiseCharts

Basissti: `/content/praiseCharts`

Integrasjon med PraiseCharts for oppdagelse av lovsangssanger og nedlasting av noter.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/raw/:id` | JWT | — | Hent rådata fra PraiseCharts for en sang. Returnerer `{}` når PraiseCharts ikke har noen treff |
| GET | `/hasAccount` | JWT | — | Sjekk om brukeren har en tilknyttet PraiseCharts-konto |
| GET | `/search?q=` | JWT | — | Søk i PraiseCharts-katalogen |
| GET | `/products/:id?keys=` | JWT | — | Hent produkter for en sang (fra biblioteket hvis innlogget, ellers fra katalogen). Returnerer `[]` når det ikke finnes noen treff |
| GET | `/arrangement/raw/:id?keys=` | JWT | — | Hent rå arrangementdata fra biblioteket |
| GET | `/download?skus=&keys=&file_name=` | JWT | — | Last ned en fil fra PraiseCharts (PDF eller ZIP). Returnerer `{ redirectUrl }` |
| GET | `/authUrl?returnUrl=` | Public | — | Hent OAuth-autorisasjons-URL for PraiseCharts |
| GET | `/access?verifier=&token=&secret=` | JWT | — | Veksle OAuth-verifikatoren mot et tilgangstoken og lagre det i brukerinnstillingene |
| GET | `/library` | JWT | — | Bla i brukerens PraiseCharts-bibliotek |

## Støtte

Basissti: `/content/support`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| POST | `/createAudio` | Public | — | Konverter SSML til MP3-lyd med AWS Polly. Body: `{ ssml: "<speak>...</speak>" }` |

## Relaterte sider

- [Arkitektur for nettstedsbyggeren](../../architecture/website-builder.md) -- Hvordan sider, seksjoner, elementer, innlegg og omdirigeringer henger sammen på tvers av appene
- [Arrangementspåmeldinger](../../architecture/registrations.md) -- Datamodell, prising, kapasitet, betaling, refusjon og ventelisteflyter bak påmeldingsendepunktene
- [Lagring med egen leverandør](../../architecture/byos-storage.md) -- Lagringsleverandørene bak `/content/storage` og flytene for opplasting og nedlasting av filer
- [Medlemskapsendepunkter](./membership.md) -- Personer, kirker, grupper, roller og tillatelser
- [Oppmøteendepunkter](./attendance.md) -- Sporing av gudstjenester og besøk
- [Autentisering og tillatelser](./authentication.md) -- Innloggingsflyt, JWT og tillatelsesmodell
- [Modulstruktur](../module-structure.md) -- Mønstre for kodeorganisering
