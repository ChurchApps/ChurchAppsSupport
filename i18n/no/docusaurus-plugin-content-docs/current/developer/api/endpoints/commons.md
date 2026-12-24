---
title: "Commons-endepunkter"
description: "Slå opp alle Commons API-rutene bak WorshipCommons: bla i sanger og eiendeler, send inn arbeid til gjennomgang, lever rapporter og moderer køen."
---

# Commons-endepunkter

<div class="article-intro">

Commons-modulen er backend for [WorshipCommons](https://worshipcommons.org), et delt bibliotek med sanger og andre lovsangsressurser. Den leverer den offentlige katalogen, hver brukers lagrede bibliotek og forfattersider, innsendings- og gjennomgangsflyten, rapporter om publisert innhold og moderasjonsverktøyene.

</div>

**Basisti:** `/commons`

## Autentisering og tilgang {#authentication-and-access}

Commons fungerer på tre måter som skiller seg fra de andre modulene.

**Biblioteket er ikke knyttet til en menighet.** Alle ser den samme katalogen. Postene tilhører brukeren som publiserte eller sendte dem inn (bruker-`id` i tokenet), ikke tokenets `churchId`, så ethvert gyldig ChurchApps-token identifiserer innringeren. Commons-ID-er er 11 tegn lange strenger, ikke UUID-er.

**Anonym tilgang avgjøres per rute.** I tabellene på denne siden gjelder følgende:

- **Public** betyr at det ikke kreves et token. Der beskrivelsen sier at et token er valgfritt, gir et sendt token ekstra data for den innringeren.
- **JWT** betyr at en innlogget bruker kreves. Et manglende eller ugyldig token gir `401`.

**Moderering er ikke en tillatelse i menigheten.** Tillatelseskolonnen bruker disse verdiene:

| Tillatelse | Hvem som slipper gjennom |
|------------|------------|
| — | Alle på en Public-rute, enhver innlogget bruker på en JWT-rute |
| Asset publisher | Eiendelens primære utgiver eller en av medutgiverne. Andre får `404` |
| Submitter or reviewer | Brukeren som opprettet innsendingen, eller en gjennomgåer. Andre får `404` |
| Reviewer | En serveradministrator eller en musikkredaktør. Andre får `401` |
| Server.Admin | Bare en serveradministrator. En musikkredaktør får `403` med `{ errors: ["Server admin required"] }`, andre `401` |

- **Serveradministrator** er tillatelsen `Server.Admin` (se [Autentisering og tillatelser](./authentication.md#server-admin)), som holdes av personene som driver serveren: ChurchApps-ansatte på det hostede API-et. Det er ikke en menighets egen administratorrolle, og det finnes ingen Commons-tillatelse en menighet kan gi. Sjekken leser tillatelseslisten i JWT-tokenet, så tokenet må være et menighetsavgrenset token som bærer `Server.Admin`, slik tokenet B1Admin bruker gjør. WorshipCommons-siden logger brukere inn på brukernivå, og det tokenet bærer ingen menighetstillatelser. Med det behandles en serveradministrator som en vanlig bruker, med to unntak som slår opp tillatelsen i medlemskap i stedet: `GET /commons/admin/status` rapporterer `admin: true`, og `POST /commons/songs/:id/abc` og `POST /commons/submissions/:id/submit` bruker gjennomgåerunntaket for sanger som er stengt for endringer fra fellesskapet.
- **Musikkredaktør** er en bruker hvis id eller e-post står oppført i serverens innstilling `COMMONS_MUSIC_EDITORS`. Musikkredaktører kan jobbe med gjennomgangskøen og registrere lyttegrensen, men en godkjenning som endrer rettigheter krever en serveradministrator: den første publiseringen av en ny eiendel, en endring av `license`, `licenseVersion`, `detail.recordingOwned`, `detail.proAnswer` eller `detail.masterLicense`, eller et lagt til demo-, stemme-, master- eller akkompagnementsopptak.
- **Gjennomgåer** er en av de to.

Valideringsfeil kommer tilbake som `{ errors: ["message"] }` med vanlige strenger. Mange svar for «ikke funnet» og «ikke tillatt» er et tomt objekt med statuskoden.

## Sanger

Basisti: `/commons/songs`

Sangformede visninger over eiendelstabellene, brukt av WorshipCommons-siden og av sangsøket i B1Admin. `GET /library`, de to `/:id/library`-rutene, `POST /:id/abc` og `POST /` er bindelag over de nyere [Eiendeler](#assets)- og [Innsendinger](#submissions)-rutene, beholdt for klienter som er eldre enn dem.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/?sundayReady=&confidence=&language=&q=` | Public | — | List publiserte sanger, mest populære først. `sundayReady=true` beholder bare søndagsklare sanger og overstyrer `confidence` (et eksakt sikkerhetsnivå); `language` er et eksakt språknavn som `English`; `q` er et samsvar uten hensyn til store og små bokstaver i tittel, første linje eller forfatter. Radene er kompakte: tomme felt utelates, og filer vises som flagg (`hasScore`, `hasSlides`, `hasChords`, `hasCover`, `hasMidi`, `hasDemo`, `hasStems`) og en `packageDir` i stedet for URL-er |
| GET | `/lyric-index` | Offentlig | — | Sangteksten til hver publisert sang for søk på klientsiden: `[{ id, lyrics }]`, med akkorder, direktiver og seksjonsetiketter fjernet. Bufret i 5 minutter |
| GET | `/similar?title=&writer=&firstLine=` | Public | — | Dublettsjekk før innsending: opptil 5 publiserte sanger der tittelen eller den første sungne linjen samsvarer, som `[{ id, title, writer }]`. En samsvarende `writer` rangerer bare treffet høyere. Returnerer `[]` når både `title` og `firstLine` er tomme |
| GET | `/mine` | JWT | — | Sanger innringeren publiserer (som primær eller medutgiver) i alle statuser, nyeste først, hver med `status` og `fileUrls` |
| GET | `/library` | JWT | — | Innringerens lagrede sanger (bare publiserte), sist lagret først. Sangformet visning av `GET /commons/assets/saved` |
| GET | `/:id` | Public | — | En publisert sang: feltene og ChordPro-teksten, `fileUrls` (filrolle til offentlig URL), rettigheter (`rights`, `rightsMatrix`, `ccliReport`, `attribution`), `form`, `publishedKeys`, `contributors` og lyttegrensefeltene. 404 når sangen mangler eller ikke er publisert |
| GET | `/:id/page` | Public | — | Alt sangsiden trenger i ett kall: `{ song, history, family, similar }`. `song` er nyttelasten fra `GET /:id`, `history` er tidslinjen over godkjente innsendinger, `family` er foreldre-, søsken- og barnesanger koblet via `parentSongId`, og `similar` opptil 6 sanger på samme språk, hver med en setning som `reason`. 404 når den ikke er publisert |
| GET | `/:id/chordpro` | Public | — | Last ned en publisert sang som en ChordPro-tekstfil (et `.cho`-vedlegg oppkalt etter tittelen). Teller som en nedlasting, høyst én per IP-adresse per dag. 404 når den ikke er publisert |
| GET | `/:id/lyrics` | Public | — | Last ned en publisert sangs tekst uten akkorder som et `.txt`-vedlegg. Teller som en nedlasting på samme måte. 404 når den ikke er publisert |
| POST | `/` | JWT | — | Innsending av sang i ett kall (bindelag). Body: `{ title, chordPro, certified, writer, year, songKey, bpm, timeSignature, themes, language, scripture, license, proAnswer, recordingOwned, files }`, der `files` kan inneholde `demoAudio`, `sheetPdf` og `stemsZip`, hver som `{ name, contentType, base64 }`. `language` er som standard `English` og `license` `WC`. Oppretter et utkast til innsending, lagrer filene og sender det til gjennomgang; hvis det mislykkes, forkastes utkastet. Returnerer `{ id, submissionId, title, status: "pending" }`. 400 når `title`, `chordPro` eller `certified` mangler eller valideringen mislykkes; 409 og 429 som for `POST /commons/submissions/:id/submit` |
| POST | `/:id/library` | JWT | — | Lagre en publisert sang i innringerens bibliotek (bindelag for `PUT /commons/assets/:id/saved`). Returnerer `{ inLibrary: true }`. 404 når ID-en ikke er en publisert sang |
| POST | `/:id/abc` | JWT | — | Foreslå en ABC-transkripsjon av en publisert sangs melodi. Body: `{ abc }` (tekst, påkrevd, høyst 100 000 tegn; ellers 400). Oppretter en `additionalFile`-innsending med `tune.abc` og sender den, og returnerer `{ id, status: "pending" }` med innsendings-ID-en. 403 når sangens lisens beholder alle endringer hos forfatteren og innringeren verken er en av utgiverne eller en gjennomgåer; 404 når ID-en ikke er en publisert sang; 409 og 429 som for `POST /commons/submissions/:id/submit` |
| DELETE | `/:id/library` | JWT | — | Fjern en sang fra innringerens bibliotek. Returnerer `{ inLibrary: false }`. 404 når ID-en ikke er en publisert sang |

## Eiendeler {#assets}

Basisti: `/commons/assets`

En eiendel er den offentlige posten for ett bibliotekselement av hvilken som helst type; en sang er en eiendel med ekstra sangfelt. En eiendels `status` er `pending` (aldri publisert), `published`, `unpublished` eller `removed`.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/?assetType=&tags=&language=&license=&featured=&q=&sort=&page=&pageSize=` | Public | — | Søk i publiserte eiendeler. `tags` er kommaseparert, og hver tagg må samsvare; `q` samsvarer med navnet eller beskrivelsen; `featured=true` beholder fremhevede eiendeler; `sort` er `downloads`, `saves` eller `featured` (standard: nyest publisert først); `pageSize` er som standard 50 (maksimum 200). Returnerer `{ assets, total, page, pageSize }`. Hver eiendel har `publisherName`, `files` (hver med en `role`) og `fileUrls` (filrolle til offentlig URL) |
| GET | `/saved` | JWT | — | Innringerens lagrede eiendeler (bare publiserte), sist lagret først, i samme form som søkeresultatene |
| GET | `/mine` | JWT | — | Eiendeler innringeren publiserer (som primær eller medutgiver) i alle statuser, nyeste først, hver med `hasPendingSubmission` |
| GET | `/:id` | Public | — | Hent én eiendel med `version` (antall godkjente innsendinger), `hasPendingSubmission` og, for en sang, sangfeltene i `detail`. Et token er valgfritt: med et token legger svaret til `mySaved`, og eiendelens utgivere og Server.Admin kan også lese den mens den er `pending` eller `unpublished` (alle andre får 404). En `removed`-eiendel returnerer 410 med `{ removedReason }` |
| GET | `/:id/history` | Public | — | Tidslinjen over eiendelens godkjente innsendinger, eldste først: `[{ submissionId, submittedBy, submittedByName, submittedAt, approvedAt, note, filesChanged, fieldsChanged }]`. 404 når eiendelen ikke finnes eller fortsatt er `pending` |
| GET | `/:id/editable` | JWT | — | Øyeblikksbildet å starte en redigering fra, i formen til en innsendings `payload`: `{ name, description, tags, language, license, detail }`. 404 for en `pending`- eller `removed`-eiendel; en `unpublished`-eiendel returneres bare til dens utgivere og gjennomgåere |
| POST | `/:id/download` | Public | — | Tell en nedlasting (høyst én per IP-adresse per dag) og returner `{ url, downloadCount }`, der `url` er den offentlige URL-en til eiendelens `content`-fil. En eiendel uten `content`-fil returnerer bare `{ downloadCount }`. 404 når den ikke er publisert |
| POST | `/:id/files/:name/download` | Public | — | Tell en nedlasting på samme måte og returner `{ url, downloadCount }` for én levende fil. `:name` er det lagrede filnavnet (URL-kod eventuelle skråstreker) eller bare grunnnavnet. 404 når eiendelen ikke er publisert eller ikke har en slik fil |
| POST | `/:id/unpublish` | JWT | Asset publisher | Skjul innringerens egen eiendel: `published` blir `unpublished`, med filer og historikk beholdt. Returnerer `{ status: "unpublished" }`. 404 når eiendelen mangler eller innringeren ikke er en av utgiverne; 400 når den ikke er `published` |
| POST | `/:id/republish` | JWT | Asset publisher | Legg innringerens egen eiendel tilbake: `unpublished` blir `published`. Returnerer `{ status: "published" }`. 404 og 400 som for unpublish |
| PUT | `/:id/saved` | JWT | — | Lagre eller fjern lagringen av en publisert eiendel for innringeren. Body: `{ saved }` (boolsk). Returnerer `{ saved }`. 404 når den ikke er publisert |

## Forfattere

Basisti: `/commons/authors`

En forfatter er en skribents offentlige side. En bruker kan redigere den som er koblet til kontoen deres.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/mine` | JWT | — | Forfattersiden koblet til innringeren: `{ id, name, bio, portraitUrl, links, supportLinks }`. Returnerer `{}` når innringeren ikke har en |
| GET | `/by-name?name=` | Offentlig | — | Forfattersiden med det nøyaktige navnet, i samme form som `/mine`. Returnerer `{}` når det ikke finnes noen |
| GET | `/:id` | Public | — | En forfattersiden pluss `songs`, forfatterens publiserte sanger som `[{ id, title, year, language, license }]`. 404 når forfatteren ikke finnes |
| PUT | `/mine` | JWT | — | Erstatt innringerens `bio` og `links`. Body: `{ bio, links, supportLinks }`; `bio` er høyst 2 000 tegn, og `links` og `supportLinks` er lister med opptil 5 `{ label, url }`-oppføringer med `http`- eller `https`-URL-er. Utelat `supportLinks` for å beholde de lagrede. Returnerer den lagrede siden. 400 ved valideringsfeil; 404 når ingen forfattersiden er koblet til innringeren |

## Innsendinger {#submissions}

Basisti: `/commons/submissions`

En innsending er ett forslag mot én eiendel: en ny eiendel, eller en endring av en publisert en gjort av dens utgiver eller av noen andre. Dens `type` er `new`, `translation`, `arrangement`, `correction`, `additionalFile`, `recording` eller `removal`, hentet fra `payload.type` eller utledet. Livssyklusen koden implementerer:

1. **Utkast.** `POST /` oppretter innsendingen som `draft`. For en ny eiendel oppretter den også eiendelen som `pending`, med innringeren som utgiver. `PUT /:id` redigerer utkastet.
2. **Last opp filer.** Hver fil må ha det vanlige navnet for sin rolle i eiendelstypen, for eksempel `demoAudio.mp3` eller `tune.abc`. Kall `POST /:id/postUrl` med navnet. Når serveren bruker S3-lagring, er svaret et forhåndssignert skjemainnlegg: send dets `fields` og filen til dets `url`, og registrer deretter filen med `POST /:id/files` (`name`, `sizeBytes`, `contentHash`). Når serveren lagrer filer på disk, peker svaret til `POST /:id/upload/:name` med `authRequired: true`: send det samme multipart-skjemaet dit med bærertokenet, og API-et lagrer og registrerer filen i ett trinn. En fil på opptil 1 MB kan hoppe over begge og gå inline som `base64` i `POST /:id/files`. Opplastinger er private til godkjenning.
3. **Send inn.** `POST /:id/submit` validerer nyttelasten og filene mot eiendelstypen og flytter innsendingen til `pending`. Bare én innsending per eiendel kan være `pending`, en bruker kan ha 5 `pending` samtidig, og en bruker kan sende totalt 20 innsendinger som oppretter en ny eiendel (`new`, `translation`, `arrangement`), med mindre serveren setter en annen grense for den brukeren.
4. **Gjennomgang.** En gjennomgåer godkjenner, ber om endringer eller avviser (se [Admin (moderering)](#admin-moderation)). Godkjenning setter `approved`, gjør de foreslåtte feltene og filene levende, og publiserer eiendelen; en godkjent `removal` avpubliserer den i stedet, og en endring av en avpublisert eiendel lar den være avpublisert. Be om endringer setter innsendingen tilbake til `draft` med gjennomgåerens merknad i `reviewNote`, filene beholdes, og den skal redigeres og sendes inn på nytt. Avvis setter `rejected` og sletter de foreslåtte filene, sammen med eiendelen hvis den aldri ble publisert.
5. **Trekk tilbake.** `POST /:id/withdraw` tar en `pending`-innsending tilbake til `draft`, og `DELETE /:id` forkaster et utkast. Statusen `withdrawn` settes bare av systemet, på de åpne innsendingene til en eiendel som blir fjernet.

Innsenderen får en e-post når en innsending mottas, godkjennes, sendes tilbake for endringer eller avvises. En nattlig jobb sletter utkast som ble opprettet for mer enn 14 dager siden.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/mine?status=` | JWT | — | Innringerens innsendinger, nyeste først, eventuelt filtrert på `status`. Hver rad legger til eiendelens `assetType`, `assetName` og `assetStatus`, pluss `isNewAsset` og `isThirdParty` (innringeren er ikke en av eiendelens utgivere) |
| GET | `/licenses` | JWT | — | Lisens-ID-er gitt til innringeren i tillegg til eiendelstypens standardliste, som en liste med strenger (`[]` når innringeren ikke har noen tildelinger) |
| GET | `/:id` | JWT | Submitter or reviewer | Hent en innsending i alle statuser, med `submittedByName`, eiendelens `assetType`, `assetName` og `assetStatus`, `isNewAsset`, `isThirdParty`, `files` (de foreslåtte filene, hver med en signert `url` som gjelder i 2 timer med mindre den foreslår en fjerning), og `live` (den gjeldende eiendelen med sine `files`, `fileUrls` og redigerbare `payload`). 404 når den ikke finnes eller tilhører noen andre |
| GET | `/:id/preview?token=` | Public | — | Samme nyttelast som `GET /:id`, for produktforhåndsvisningen som er innebygd i gjennomgangsskjermen, som ikke sender noen økt. Krever det signerte `token` fra `previewUrl` som returneres av `GET /commons/admin/submissions/:id` (gyldig i 2 timer); 404 uten et gyldig ett |
| POST | `/` | JWT | — | Start et utkast. Body: `{ assetType, payload, note }` for en ny eiendel, eller `{ assetId, payload, note }` for å foreslå en endring av en eksisterende. `payload` er `{ name, description, tags, language, license, type, detail }`, der `detail` inneholder eiendelstypens egne felt. Returnerer `{ submissionId, assetId, status: "draft" }`. 400 når verken en `assetId` eller en kjent `assetType` sendes; 404 når eiendelen mangler eller er fjernet |
| PUT | `/:id` | JWT | Submitter or reviewer | Oppdater et utkast. Body: `{ payload, note }`; en `payload` som sendes, erstatter den lagrede hele. Returnerer 204. 400 når innsendingen ikke er et `draft` |
| POST | `/:id/postUrl` | JWT | Submitter or reviewer | Hent opplastingsinstruksjoner for én fil i et utkast. Body: `{ name, contentType }`; `name` må være et filnavn eiendelstypen godtar (ellers 400). Returnerer `{ url, fields, method: "POST" }`: med S3-lagring et forhåndssignert skjemainnlegg som utløper etter 1 time og er begrenset til filens størrelsesgrense, med diskbasert lagring URL-en `upload/:name` og `authRequired: true`. 400 når innsendingen ikke er et `draft` |
| POST | `/:id/upload/:name` | JWT | Submitter or reviewer | Last opp én fil i et utkast gjennom API-et: multipart-skjemadata med ett enkelt `file`-felt, opptil 50 MB (413 over det). Lagrer filen som pending og registrerer den, og returnerer filposten. 400 når `file` mangler eller er tom, `:name` ikke godtas for eiendelstypen, eller innsendingen ikke er et `draft` |
| POST | `/:id/files` | JWT | Submitter or reviewer | Registrer en foreslått fil på et utkast. Body: `{ name, sizeBytes, contentHash }` etter en forhåndssignert opplasting, `{ name, action: "remove" }` for å foreslå fjerning av en levende fil, eller `{ name, contentType, base64 }` for å laste opp inline (1 MB-grense). Den lagrede `action` er `replace` når en levende fil med det navnet finnes, ellers `add`. Returnerer filposten `{ id, assetId, submissionId, name, action, sizeBytes, contentHash, uploadedBy }`. 400 for et navn eiendelstypen ikke godtar, en fjerning av en fil som ikke er levende, eller en innsending som ikke er et `draft` |
| POST | `/:id/submit` | JWT | Submitter or reviewer | Send et utkast til gjennomgang: `draft` blir `pending`. Returnerer `{ status: "pending" }`. 400 med alle valideringsproblemer listet i `errors` (påkrevde felt, lisens, bekreftelser, filregler, en registrert fil som aldri ble lastet opp); 409 når en identisk fil allerede er publisert under en annen eiendel, eller en annen innsending for samme eiendel er `pending`; 429 når innsenderen allerede har 5 `pending`-innsendinger eller har nådd grensen for nye eiendeler |
| POST | `/:id/withdraw` | JWT | Submitter or reviewer | Ta en `pending`-innsending tilbake til `draft` slik at den kan redigeres eller slettes. Returnerer `{ status: "draft" }`. 400 når den ikke er `pending` |
| DELETE | `/:id/files/:name` | JWT | Submitter or reviewer | Fjern en foreslått fil fra et utkast, både posten og den ventende opplastingen. Returnerer 204. 400 når innsendingen ikke er et `draft` |
| DELETE | `/:id` | JWT | Submitter or reviewer | Slett et utkast og dets foreslåtte filer. Hvis eiendelen aldri ble publisert og ikke har noen annen åpen innsending, slettes eiendelen også. Returnerer 204. 400 når innsendingen ikke er et `draft` |

## Rapporter

Basisti: `/commons/reports`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| POST | `/` | Public | — | Send inn en rapport om bibliotekets innhold. Et token er valgfritt. Body: `{ contentText, details, reason, assetId, name, email, signature, reporterRole }`. `contentText` (hva som rapporteres) og `details` er påkrevd; `reason` er `copyright` (standard), `ai`, `policy`, `quality` eller `other`; en opphavsrettsrapport krever også `name`, `email`, `signature` og `reporterRole`. En innlogget innringer som sender `reporterRole: "writer"`, sender i stedet en forespørsel fra forfatteren: bare `assetId` og `details` er påkrevd, og `reason` er `copyright` med mindre `other` sendes. Returnerer `{ id }` og sender en bekreftelse til rapportens adresse på e-post. 400 når et påkrevd felt mangler; 429 etter 3 rapporter i løpet av en time fra én IP-adresse eller én e-postadresse (håndheves ikke når API-et kjører i miljøet `dev`) |

Serveradministratorer lister, tar ansvar for og avslutter rapporter gjennom admin-rutene nedenfor.

## Admin (moderering) {#admin-moderation}

Basisti: `/commons/admin`

Moderasjons-API-et bak Commons-fanen på B1Admins side for serveradministrasjon. Radene er gruppert slik skjermen er: gjennomgangskøen, rapporter, eiendeler, deretter vedlikehold. Se [Autentisering og tilgang](#authentication-and-access) for hva Reviewer og Server.Admin betyr, og hvorfor noen få ruter her er Public.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/status` | Public | — | Forteller en klient hvilke moderasjonsverktøy den skal vise uten å utløse en 401. Returnerer `{ admin: false, musicEditor: false }` til anonyme innringere og vanlige brukere, og `{ admin, musicEditor, pendingCount }` til en serveradministrator eller musikkredaktør |
| GET | `/types` | Public | — | Registeret over eiendelstyper: `[{ key, label, product, productLabel, hasPreview }]` |
| GET | `/submissions?status=&product=&assetType=&page=` | JWT | Reviewer | Gjennomgangskøen på tvers av alle eiendelstyper: innsendinger med `status` (standard `pending`), høyest triagepoengsum først og deretter eldst, 100 per side. Filtrer på `product` eller `assetType`. Radene utelater `payload` og legger til `typeLabel`, `productLabel`, `submittedByName`, `publisherName`, `submitterStats` (`{ total, approved }`), `isNewAsset`, `isThirdParty`, `filesChanged`, `qualityDetail`, `rightsFlag`, `possibleDuplicate`, og for sanger et `song`-sammendrag |
| GET | `/submissions/:id` | JWT | Reviewer | Gjennomgangsdetaljer for én innsending: innsendingen med dens foreslåtte `files` (signerte URL-er), den `live` eiendelen (`files`, `fileUrls`, `payload`, `contributors`), `diff` (`{ fields, files }` mot den levende versjonen), `qualityDetail`, `submitterStats`, eiendelstypens `detailFields` og `attestations`, og en `previewUrl` når typen har en produktforhåndsvisning. 404 når innsendingen eller dens eiendel mangler |
| POST | `/submissions/:id/approve` | JWT | Reviewer | Godkjenn en `pending`-innsending og publiser den. Valgfri body: `{ note, declineFiles }`, der `declineFiles` er `[{ name, reason }]` som navngir foreslåtte filer som skal utelates. Returnerer `{ status: "approved", assetId, declined }`. 400 når innsendingen ikke er `pending`, eiendelen er fjernet, eller `declineFiles` er ugyldig; 403 når en musikkredaktør godkjenner en endring av rettigheter |
| POST | `/submissions/:id/request-changes` | JWT | Reviewer | Send en `pending`-innsending tilbake til `draft` med en merknad til innsenderen. Body: `{ note }` (påkrevd; de første 500 tegnene beholdes). Ingenting publiseres eller forkastes. Returnerer `{ status: "draft" }`. 400 uten merknad; 404 for en ukjent innsending; 409 når den ikke er `pending` |
| POST | `/submissions/:id/reject` | JWT | Reviewer | Avvis en `pending`-innsending. Body: `{ reason, note }`, begge påkrevd; `reason` er `quality`, `duplicate`, `licensing`, `ccli`, `ai`, `offtopic`, `incomplete` eller `other`. Sletter de foreslåtte filene og, når ingenting noen gang ble publisert, eiendelen. Returnerer `{ status: "rejected" }`. 400 når et felt mangler eller innsendingen ikke er `pending` |
| GET | `/pending-files/:submissionId/:name?exp=&sig=` | Public | — | Serverer én ventende opplasting til gjennomgangsavspillere og bildetagger, som ikke sender noe token. Fungerer bare med `exp`- og `sig`-verdiene i en signert fil-`url` (utstedt når serveren lagrer filer på disk, gyldig i 2 timer) og mens innsendingen er `draft` eller `pending`; ellers 404 |
| GET | `/reports?status=&reason=` | JWT | Server.Admin | List rapporter, eldst først, eventuelt filtrert på `status` (`open`, `reviewing`, `resolved`) og `reason`. Hver rad legger til den koblede eiendelens `assetName` og `assetStatus` |
| POST | `/reports/:id/claim` | JWT | Server.Admin | Ta ansvar for en åpen rapport: `open` blir `reviewing`, med innringeren som `reviewedBy`. Returnerer `{ status: "reviewing" }`. 400 når rapporten ikke er `open` |
| POST | `/reports/:id/resolve` | JWT | Server.Admin | Avslutt en rapport. Body: `{ resolution, action, note }`; `resolution` er `upheld`, `dismissed` eller `duplicate`, og `action` er `none` (standard), `unpublish` eller `remove`, og gjelder den koblede eiendelen. Sender e-post til rapportøren, og til eiendelens utgivere når eiendelen fjernes. Returnerer `{ status: "resolved" }`. 400 for en ukjent verdi, en rapport som allerede er avsluttet, eller en handling på en rapport uten koblet eiendel |
| GET | `/assets?q=&status=&assetType=&page=` | JWT | Server.Admin | Bla i eiendeler i alle statuser, sist endret først, 100 per side. `q` samsvarer med en del av navnet eller en eksakt eiendels-ID. Hver rad legger til `publishers` (`[{ id, name }]`), `publisherName` og `typeLabel` |
| POST | `/assets/:id/publishers` | JWT | Server.Admin | Erstatt en eiendels utgivere. Body: `{ userIds }`, en liste med opptil 20 bruker-ID-er; den første blir primær utgiver og resten medutgivere. Returnerer `{ publishers: [{ id, name }] }`. 400 for en ugyldig liste |
| POST | `/assets/:id/unpublish` | JWT | Server.Admin | Skjul en publisert eiendel: `published` blir `unpublished` med årsaken `policy`, filer og historikk beholdes. Returnerer `{ status: "unpublished" }`. 400 når den ikke er `published` |
| POST | `/assets/:id/republish` | JWT | Server.Admin | Legg en avpublisert eiendel tilbake: `unpublished` blir `published`. Returnerer `{ status: "published" }`. 400 når den ikke er `unpublished` |
| POST | `/assets/:id/remove` | JWT | Server.Admin | Ta en eiendel ned for godt. Body: `{ reason }`, `copyright` eller `policy`. Sletter filene, markerer dens åpne innsendinger som `withdrawn`, og setter statusen til `removed`; ID-en beholdes, slik at `GET /commons/assets/:id` svarer 410 med årsaken. Returnerer `{ status: "removed" }`. 400 for en annen årsak eller en eiendel som allerede er fjernet |
| POST | `/assets/:id/feature` | JWT | Server.Admin | Veksle eiendelens `featured`-flagg. Returnerer `{ featured }` med den nye verdien |
| GET | `/authors?q=` | JWT | Server.Admin | Søk etter forfattere på navn: `[{ id, name, userId, userName }]`, der `userId` er den koblede kontoen eller null. `q` må ha minst 2 tegn, ellers `[]` |
| POST | `/authors/link` | JWT | Server.Admin | Koble en konto til en forfatter slik at personen kan redigere forfatterens side, eller koble den fra. Body: `{ name, userId }`, med `userId: null` for å koble fra. Returnerer `{ id, name, userId, userName }`. `400` for manglende navn eller ugyldig id, `404` når forfatteren eller kontoen ikke finnes, `409` når koblingen er i konflikt med en eksisterende kobling |
| POST | `/songs/:id/listen` | JWT | Reviewer | Registrer lyttegrensen for en sang. Body: `{ keys }`, en liste med opptil 12 tonenavn som `G`, `Bb` eller `F#m`. Sangen blir `sunday-ready` når tonene dekker alle publiserte toneart og sangen har noter, akkorder og lysbilder; en tom liste fjerner registreringen og gjenoppretter den beregnede nivået. Returnerer sangdetaljene. 400 for en ugyldig liste; 404 når sangen mangler eller er fjernet |
| POST | `/sync-audio` | JWT | Server.Admin | Vedlikehold, ingen body. For hver publisert sang som allerede har en registrert lydutdata, lister den sangens `output/audio`-mappe i lagringen og registrerer alle `.zip`- eller `.m4a`-filer der som ikke har en filpost ennå. Returnerer `{ scanned, added }` |
| POST | `/sync-output` | JWT | Server.Admin | Vedlikehold, for innholdspipelinens publiseringsjobb etter at den har lastet opp en sangs genererte filer. Body: `{ ids }`, 1 til 20 sang-ID-er (ellers 400). For hver sang registrerer den de genererte filene som finnes i pakkens `output/`-mappe, fjerner postene til genererte filer som er borte, og fyller ut `scoreSource`, `confidence`, `singTimeSeconds` og en tom `bpm` eller `songKey` fra dem. Returnerer et kart fra sang-ID til `{ added, removed }`, eller `null` for en sang uten pakke å lese. Første gang en sangs genererte filer registreres, får innsenderen godkjenningse-posten som godkjenningen holdt tilbake |
| POST | `/score-missing` | JWT | Server.Admin | Vedlikehold, ingen body. Kjører LLM-kvalitetsvurderingen på opptil 8 sanger som mangler en kvalitetsscore, eller bare har en heuristisk fullstendighetsscore, og lagrer resultatet som triagescoren som bare gjennomgåere ser. Returnerer `{ scored, remaining }`; `remaining` er 1 så lenge flere sanger venter, så gjenta kallet til den er 0. 503 når serveren ikke har en konfigurert LLM-API-nøkkel |

De tre vedlikeholdsrutene reparerer eller fyller ut data og er ikke en del av vanlig moderering. Bare en serveradministrator kan kjøre dem, og en musikkredaktør får `403`. Ingenting i API-et kaller `sync-audio` eller `score-missing` etter en plan; begge er trygge å gjenta. `sync-output` kjører også uten et kall: en timer bruker den samme synkroniseringen hvert 30. minutt på publiserte sanger som er godkjent de siste 7 dagene.

## Relaterte sider

- [Commons-arkitektur](../../architecture/commons.md) — Datamodellen for eiendeler, livssyklusen til innsendinger, og hvor moderering ligger
- [Endepunktreferanse](./index.md) — Basis-URL, forespørselskonvensjoner og moduloversikten
- [Autentisering og tillatelser](./authentication.md) — Innloggingsflyt, JWT og tillatelsesmodellen
- [WorshipCommons-oversikt](../../../worship-commons/index.md) — Hvordan biblioteket ser ut for menigheter og forfattere
