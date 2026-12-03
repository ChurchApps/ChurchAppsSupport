---
title: "Lessons API-endepunkter"
description: "Endepunktreferanse for Lessons API bak Lessons.church: programmer, studier, leksjoner, stedfeeder, spillelister, filer, klasserom og tidsplaner."
---

# Lessons API-endepunkter

<div class="article-intro">

Lessons API (LessonsApi) er backend for [Lessons.church](https://lessons.church). Den holder læreplanbiblioteket (programmer, studier, leksjoner og deres steder), filene og videoene knyttet til dem, samt hver menighets klasserom og tidsplaner. Det er en egen tjeneste fra hoved-ChurchApps API: den har sin egen basis-URL og sin egen database, og rutene har ingen modulprefiks (`/programs`, ikke `/lessons/programs`).

</div>

## Basis-URL

| Miljø | URL |
|-------|-----|
| Lokal utvikling | `http://localhost:8090` |
| Produksjon | `https://api.lessons.church` |

Stiene på denne siden legges rett til basis-URL-en, for eksempel `https://api.lessons.church/programs/public`. Det finnes ingen hostet demo- eller staging-instans av denne tjenesten.

Hoved-API-et serverer ikke disse rutene. Den ene broen er [MCP-serveren](../mcp.md): et `api_call` der stien starter med `/lessons/`, videresendes til denne tjenesten med prefikset fjernet (`/lessons/programs/public` når `/programs/public`), med et 15 minutter gammelt JWT signert for den innringende brukeren.

## Autentisering og tillatelser

Tjenesten godtar samme JWT som hoved-API-et utsteder. Den verifiserer `Authorization: Bearer`-tokenet med den delte JWT-hemmeligheten og leser brukeren, menigheten, gruppe-ID-ene og tillatelsene direkte fra tokenet. Den har ingen innloggingsendepunkt eget, så logg inn gjennom hoved-API-et (se [Autentisering og tillatelser](./authentication.md)) og send tokenet hit. API-nøkler (`cak_...`) godtas ikke direkte; bruk MCP-broen over til dem.

**Auth**-kolonnen betyr:

- **Public** — behandleren kjøres anonymt. Det kreves ingen token.
- **JWT** — send JWT-et som bearer-token. Behandleren leser innringeren fra tokenet og avgrenser arbeidet til tokenets menighet.

To tillatelser sjekkes. Begge er rene strengsammenligninger mot tokenets tillatelsesliste; det finnes ingen snarvei for domeneadministrator, så tokenet må bære selve tillatelsen.

| Tillatelse | Lagret som (API / innholdstype / handling) | Brukes til |
|------------|------------------------------------------|----------|
| `Lessons.Edit` | `LessonsApi` / `Lessons` / `Edit` | Redigering av læreplaner: programmer, studier, leksjoner, steder, seksjoner, roller, handlinger, pakker, ressurser, filer, videoer, tillegg, årsplaner, leverandører |
| `Schedules.Edit` | `LessonsApi` / `Schedules` / `Edit` | En menighets egne klasserom, tidsplaner, tilpasninger og eksterne leverandører. Vises i rolleredigeringsprogrammet som **Edit Schedules** i gruppen **Lessons** |

En mislykket tillatelsessjekk returnerer `401` med et tomt objekt. Tjenesten bruker ikke `403`.

## Konvensjoner for forespørsler

- **Content-Type:** forespørsels- og responslegemer er `application/json`
- **Menighetsavgrensning:** autentiserte ruter henter menigheten fra tokenet. `public`-ruter som trenger en menighet tar den i stien (`/classrooms/public/church/:churchId`)
- **Masselagring:** hver `POST` som lagrer en ressurs tar en **liste**. Elementer uten `id` opprettes og får en generert 11-tegns ID; elementer med `id` oppdateres. Oppdateringer berører bare rader som tilhører innringerens menighet
- **Bilder:** feltet `image` på programmer, studier, leksjoner og tillegg godtar en `data:image/...`-URL ved lagring. Serveren lagrer bildet (som en `.png`-fil) og erstatter feltet med URL-en
- **Feil:** ubehandlede feil og ukjente ruter returnerer `{ error: { message, status, timestamp, path } }`. En behandler som leser en påkrevd spørringsparameter (som `ids`) uten å finne den, feiler på denne måten med en `500`

## Innholdshierarki

Læreplanen er nøstet. En **leverandør** (organisasjonen som publiserer, eid av en menighet) har **programmer**; et program har **studier**; et studie har **leksjoner**. En leksjon har **steder**, navngitte varianter av leksjonen som hver har sitt eget innhold. Et sted er delt inn i **seksjoner**, en seksjon i navngitte **roller**, og en rolle i ordnede **handlinger**. En handling har en `actionType` (koden gir spesiell behandling til `Say`, `Do`, `Play`, `Download` og `Add-on`) og kan peke på en ressurs, en eiendel, en ekstern video eller et tillegg. Dette nøstede oppsettet er grunnen til at de fleste rutene nøkles på den overordnede ressursens ID: `/studies/program/:programId`, `/lessons/study/:studyId`, `/venues/lesson/:lessonId`, `/sections/venue/:venueId`, `/roles/section/:sectionId`, `/actions/role/:roleId`.

Medier henger på det samme treet. En **pakke** er knyttet til et innholdselement som et program, studie eller en leksjon (`contentType` pluss `contentId`) og zippes til én enkelt nedlasting. En pakke inneholder **ressurser**; en ressurs har **varianter** (alternative gjengivelser av hele ressursen, for eksempel `WEBM`-kopien som genereres for spillere) og **eiendeler** (ordnede enkeltfiler i den), der hver peker på en **fil**-post. **Eksterne videoer** er videoer som er vert hos en ekstern videoleverandør (koden integrerer med Vimeo), og **tillegg** er en felles katalog med ekstra elementer som en handling kan referere til.

På forbrukersiden har en menighet **klasserom**; hvert klasserom har daterte **tidsplaner** som peker på et sted, eller på en leksjon fra en **ekstern leverandør** (en tredjeparts katalog-URL menigheten har registrert). **Tilpasninger** lar en menighet skjule eller omorganisere et stedets seksjoner, roller og handlinger uten å endre utgiverens innhold. **Årsplaner** er en utgivers ordnede liste over uker, der hver peker på en leksjon.

## Hva «public» betyr

Ruter med `public` i stien kjøres anonymt og hopper over menighetsfilteret. Om de også filtrerer på et publisert-flagg, avhenger av nivået:

- **Programmer, studier, leksjoner og årsplaner** har et `live`-flagg, og deres `public`-ruter returnerer bare rader der `live` er sann (unntaket er nevnt på `GET /lessons/public/tree`). Ruter som starter fra hele programlisten (selve programlisten, bibliotek- og katalogtrærne og søkeeksporten) krever også at programmets leverandør er live.
- **Steder, seksjoner, roller, handlinger, tillegg, eksterne videoer, leverandører, klasserom, tidsplaner og tilpasninger** filtreres ikke på et publisert-flagg. Deres `public`-ruter returnerer rader etter ID eller overordnet ID slik de er. Feed- og spilleliste-rutene er unntaket: de sjekker at den overordnede leksjonen (og, for feeder, studiet) er live, som nevnt på hver rad.

Seksjonene nedenfor starter med rutene apper leser anonymt (programmer ned til handlinger, deretter tillegg, årsplaner, leverandører og søk), fortsetter med redigeringsressursene (pakker, ressurser, filer, videoer, nedlastinger), deretter ressursene på menighetssiden (klasserom, tidsplaner, tilpasninger, eksterne leverandører), og avslutter med interne ruter og vedlikeholdsruter.

## Programmer

Basisti: `/programs`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/public` | Public | — | List live programmer der leverandøren også er live, sortert etter `sort` |
| GET | `/public/:id` | Public | — | Hent et live program etter ID |
| GET | `/public/slug/:slug` | Public | — | Hent et live program etter slug. Returnerer `{}` når ingen live program har den slugen |
| GET | `/public/tree` | Public | — | Hele det live biblioteket som et tre for spillere: `{ treeLabels: ["Program", "Study", "Lesson", "Playlist"], playlists }`. Hver node er `{ id, name, description, image, children }`; stednodene nederst har `apiUrl` (`/venues/playlistNew/:venueId`) i stedet for barn |
| GET | `/` | JWT | Lessons.Edit | List menighetens programmer, live eller ikke |
| GET | `/:id` | JWT | — | Hent ett av menighetens programmer etter ID |
| GET | `/provider/:providerId` | JWT | Lessons.Edit | List menighetens programmer for én leverandør |
| POST | `/` | JWT | Lessons.Edit | Opprett eller oppdater programmer (batch). Hvert element: `{ id?, name, slug, image, shortDescription, description, videoEmbedUrl, live, aboutSection, age, sort }`. Et nytt program knyttes automatisk til menighetens leverandør; en `providerId` i body ignoreres. 404 hvis en eksisterende `id` sendt med et nytt bilde ikke tilhører menigheten |
| DELETE | `/:id` | JWT | Lessons.Edit | Slett et program. 404 hvis det ikke tilhører menigheten; 400 med `{ errors }` så lenge det fortsatt har studier eller filer. Returnerer `{ id }` |

### Eksempel: List offentlige programmer

```
GET https://api.lessons.church/programs/public
```

```json
[
  {
    "id": "aBcD3fGh1jK",
    "churchId": "L8fupS4MSOo",
    "providerId": "CMCkovCA00e",
    "name": "Example Program",
    "slug": "example-program",
    "image": "https://content.example.org/programs/aBcD3fGh1jK.png?dt=1700000000000",
    "shortDescription": "A one-line summary",
    "description": "A longer description",
    "videoEmbedUrl": "",
    "live": true,
    "aboutSection": "",
    "age": "Elementary",
    "sort": 1
  }
]
```

## Studier

Basisti: `/studies`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/public` | Public | — | List alle live studier |
| GET | `/public/:id` | Public | — | Hent et live studie etter ID |
| GET | `/public/ids?ids=` | Public | — | Live studier for kommaseparerte ID-er. `ids` er påkrevd |
| GET | `/public/program/:programId` | Public | — | Live studier i et program, sortert etter `sort`. Hver rad har en `lessonCount`, som teller hver leksjon i studiet, live eller ikke |
| GET | `/public/programs?ids=` | Public | — | Live studier for kommaseparerte program-ID-er, sortert etter `sort`. Returnerer `[]` når `ids` mangler |
| GET | `/public/slug/:programId/:slug` | Public | — | Hent et live studie etter program-ID og slug. Returnerer `{}` når ingenting samsvarer |
| GET | `/` | JWT | Lessons.Edit | List menighetens studier, sortert etter `sort` |
| GET | `/:id` | JWT | — | Hent ett av menighetens studier etter ID |
| GET | `/program/:programId` | JWT | Lessons.Edit | Menighetens studier i et program, live eller ikke, sortert etter `sort` |
| POST | `/` | JWT | Lessons.Edit | Opprett eller oppdater studier (batch). Hvert element: `{ id?, programId, name, slug, image, shortDescription, description, videoEmbedUrl, sort, live }`. 404 hvis `programId`, eller en eksisterende `id` sendt med et nytt bilde, ikke tilhører menigheten. `programId` lagres bare ved opprettelse; en oppdatering flytter ikke et studie |
| DELETE | `/:id` | JWT | Lessons.Edit | Slett et studie. 404 hvis det ikke tilhører menigheten; 400 med `{ errors }` så lenge det fortsatt har leksjoner eller filer. Returnerer `{ id }` |

## Studiekategorier

Basisti: `/studyCategories`

Kategorirader grupperer et programs studier under navngitte overskrifter. Hver rad er `{ id, programId, studyId, categoryName, sort }`.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/public/program/:programId` | Public | — | Alle kategorirader for et program, sortert etter `sort`. Ingen `live`-filter brukes |
| GET | `/categoryNames/:programId` | JWT | Lessons.Edit | De unike kategorinavnene som brukes i et program, som en sortert liste med strenger |
| GET | `/:programId?categoryName=` | JWT | Lessons.Edit | Radene i én kategori i et program, sortert etter `sort` |
| POST | `/` | JWT | Lessons.Edit | Opprett eller oppdater kategorirader (batch). Hver `programId` og `studyId` må tilhøre menigheten, ellers 404. Etter lagring nummereres kategorien som nevnes i første element på nytt fra 0 i sin nåværende rekkefølge |
| DELETE | `/:id` | JWT | Lessons.Edit | Slett en kategorirad. 404 hvis den ikke finnes eller programmet ikke tilhører menigheten |

## Leksjoner

Basisti: `/lessons`

«Utvidede leksjonsdata» nedenfor betyr `{ lesson, study, program, venues, bundles, resources, externalVideos, addOns }`, der hvert sted bærer sine `sections`, hver seksjon sine `roles`, og hver rolle sine `actions`; pakker og tillegg bærer sin `file`, og ressurser bærer sine `variants` og `assets` med filer.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/public/tree?providerId=` | Public | — | Katalogen som nøstet JSON: `{ programs: [{ id, name, description, image, studies: [{ ..., lessons: [{ ..., venues: [{ id, name, apiUrl }] }] }] }] }`. Leksjonsnavn er `name: title`, leksjoner bærer også `bottomLine`, `verse`, `parentQuestion` og `parentNote`, og hvert steds `apiUrl` er den absolutte URL-en til dets `/venues/public/feed/:id`. Studier og leksjoner er bare live. Uten `providerId` er programmene de som er live med en live leverandør; med `providerId` returneres hvert program for den leverandøren, og programmets `live`-flagg sjekkes ikke |
| GET | `/public/actionTree?providerId=` | Public | — | Det samme treet, ned til handlingene: programmer, studier, leksjoner, steder, seksjoner, deretter `actions` som `{ id, name, actionType, roleName }` (`name` er de første 50 tegnene i handlingens innhold). Grener uten handlinger utelates. `providerId` oppfører seg som på `/public/tree` |
| GET | `/public/:id` | Public | — | Utvidede leksjonsdata for en live leksjon. 404 hvis leksjonen eller dens studie ikke er live |
| GET | `/public/ids?ids=` | Public | — | Live leksjoner for kommaseparerte ID-er. `ids` er påkrevd |
| GET | `/public/slug/:programSlug/:studySlug/:slug` | Public | — | Utvidede leksjonsdata, funnet via de tre slug-ene. Returnerer `{}` når programmet, studiet eller leksjonen mangler eller ikke er live |
| GET | `/public/slugAlt/:programSlug/:studySlug/:slug` | Public | — | Det samme oppslaget, returnert som `{ venues }` med hvert sted i feedformat (se `/venues/public/feed/:id`). Utløpte videolenker fornyes først. Returnerer `{}` når ingenting live samsvarer |
| GET | `/public/studies?ids=` | Public | — | Live leksjoner for kommaseparerte studie-ID-er, sortert etter `sort`. Returnerer `[]` når `ids` mangler |
| GET | `/public/study/:studyId` | Public | — | Live leksjoner i et studie, sortert etter `sort` |
| GET | `/` | JWT | Lessons.Edit | List menighetens leksjoner, sortert etter `sort` |
| GET | `/:id` | JWT | — | Hent én av menighetens leksjoner etter ID |
| GET | `/study/:studyId` | JWT | Lessons.Edit | Menighetens leksjoner i et studie, live eller ikke, sortert etter `sort` |
| POST | `/` | JWT | Lessons.Edit | Opprett eller oppdater leksjoner (batch). Hvert element: `{ id?, studyId, name, slug, title, sort, image, live, description, videoEmbedUrl, bottomLine, verse, parentQuestion, parentNote }`. 404 hvis `studyId`, eller en eksisterende `id` sendt med et nytt bilde, ikke tilhører menigheten |
| DELETE | `/:id` | JWT | Lessons.Edit | Slett en leksjon. 404 hvis den ikke tilhører menigheten; 400 med `{ errors }` så lenge den fortsatt har filer. Returnerer `{ id }` |

### Eksempel: Last inn det offentlige katalogen

```
GET https://api.lessons.church/lessons/public/tree
```

```json
{
  "programs": [
    {
      "id": "aBcD3fGh1jK",
      "name": "Example Program",
      "description": "A one-line summary",
      "image": "https://content.example.org/programs/aBcD3fGh1jK.png",
      "studies": [
        {
          "id": "mNoP4qRs5tU",
          "name": "Example Study",
          "description": "",
          "image": "",
          "lessons": [
            {
              "id": "vWxY6zAb7cD",
              "name": "Week 1: Example Lesson",
              "description": "",
              "image": "",
              "bottomLine": "",
              "verse": "",
              "parentQuestion": "",
              "parentNote": "",
              "venues": [
                {
                  "id": "eFgH8iJk9lM",
                  "name": "Classroom",
                  "apiUrl": "https://api.lessons.church/venues/public/feed/eFgH8iJk9lM"
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

## Steder

Basisti: `/venues`

Steder bærer de to formatene spillere bruker. **Feeden** (`/public/feed/:id`) er hele undervisningsmanuset med filer. **Spillelistene** (`/playlist/:venueId`, `/playlistNew/:venueId`) inneholder bare det som spilles på skjermen: handlingene `Play` og `Add-on`, i rekkefølge.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/public/:id` | Public | — | Et sted med sine `sections`, hver med `roles`, hver med `actions`. 404 hvis stedet ikke finnes. Leksjonens `live`-flagg sjekkes ikke |
| GET | `/public/lesson/:lessonId` | Public | — | Alle steder i en leksjon, sortert etter `sort`, nøstet på samme måte. Leksjonens `live`-flagg sjekkes ikke |
| GET | `/public/feed/:id` | Public | — | Stedfeeden: `{ id, name, lessonId, lessonName, lessonDescription, lessonImage, bottomLine, verse, parentQuestion, parentNote, studyName, studySlug, programName, programSlug, programAbout, downloads, sections }`. Hver seksjon er `{ id, name, sort, materials, actions }` og hver handling `{ id, actionType, content, sort, roleId, role, files }`. Handlingstyper er små bokstaver, `Download`-handlinger utelates fra seksjoner, og `Add-on`-handlinger rapporteres som `play`. 404 hvis stedet ikke finnes eller dets leksjon eller studie ikke er live |
| GET | `/public/actions/:id` | Public | — | Et sammendrag for velgere: `{ venueName, sections: [{ id, name, actions: [{ id, name, actionType, roleName, seconds }] }] }`. `name` er de første 50 tegnene i handlingens innhold, `seconds` er en anslått varighet, og seksjoner uten handlinger utelates. 404 hvis stedet ikke finnes |
| GET | `/public/planItems/:id` | Public | — | Stedet som elementer i en tjenesteplan: `{ venueName, items }` med ett `header`-element der `children` er ett `lessonSection`-element per seksjon, hver med et anslått `seconds`. 404 hvis stedet ikke finnes |
| GET | `/public/images?ids=` | Public | — | `[{ venueId, lessonImage }]` for kommaseparerte sted-ID-er. Returnerer `[]` når `ids` mangler |
| GET | `/playlist/:venueId?resolution=&mode=` | Public | — | Spilleliste gruppert etter seksjon: `{ messages: [{ name, files: [{ name, url, seconds, loopVideo, thumbnail }] }], lessonName, lessonTitle, lessonImage, lessonDescription, venueName }`. `resolution=1080` velger 1080p-videolenker (ellers 720p); `mode=web` returnerer videoer som `provider:videoId`-referanser i stedet for fillenker. Looping-filer og filer med ukjent lengde får `seconds: 3600`. 404 hvis stedet ikke finnes eller leksjonen ikke er live. Registrerer en nedlasting av spillelisten for leksjonen, én gang per IP-adresse per dag |
| GET | `/playlistNew/:venueId?resolution=&mode=` | Public | — | Det samme innholdet i lysbildeformat: `{ id, name, prefetch, playOrder, messages: [{ name, thumbnail, slides }] }`, én melding per avspillbar handling. Samme parametere, 404-regler og nedlastingslogging som `/playlist/:venueId` |
| GET | `/` | JWT | Lessons.Edit | List menighetens steder, sortert etter `sort` |
| GET | `/:id` | JWT | — | Hent ett av menighetens steder etter ID |
| GET | `/lesson/:lessonId` | JWT | Lessons.Edit | Menighetens steder for en leksjon, sortert etter `sort` |
| GET | `/names/classroom/:classroomId` | JWT | — | De unike stednavnene for leksjonene som er planlagt i ett av menighetens klasserom, som en sortert liste med strenger |
| GET | `/timeline?venueIds=` | JWT | — | Tidslinjekort for kommaseparerte sted-ID-er: `[{ postType: "venue", postId, studyName, name, description, image, slug }]`, der `slug` er leksjonens sti `/program/study/lesson`. Ikke begrenset til innringerens menighet. Returnerer `[]` når `venueIds` mangler |
| POST | `/` | JWT | Lessons.Edit | Opprett eller oppdater steder (batch). Hvert element: `{ id?, lessonId, name, sort }`. 404 hvis `lessonId` ikke tilhører menigheten |
| DELETE | `/:id` | JWT | Lessons.Edit | Slett et sted sammen med dets seksjoner, roller og handlinger. Returnerer `{}` |

## Seksjoner

Basisti: `/sections`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/public/venue/:venueId` | Public | — | Seksjonene i et sted, sortert etter `sort` |
| GET | `/public/lesson/:lessonId` | Public | — | Seksjonene i alle steder i en leksjon, sortert etter `sort` |
| GET | `/public/feed/:id` | Public | — | Én seksjon i feedformat: `{ section, lessonId, lessonName, lessonDescription, lessonImage, venueName, studyName, programName }`, der `section` har sine handlinger og deres filer. Returnerer en tom body når seksjonen ikke finnes. Feiler med en `500` hvis seksjonens leksjon, studie eller program ikke er live |
| GET | `/venue/:venueId` | JWT | Lessons.Edit | Menighetens seksjoner for et sted, sortert etter `sort` |
| GET | `/copy/:sourceSectionId/:destVenueId` | JWT | Lessons.Edit | Kopier en seksjon, med dens roller og handlinger, til et annet sted. Dette er en `GET` som skriver. 401 med `{ errors }` med mindre både kildeseksjonen og målstedet tilhører menigheten. Returnerer `[]` |
| POST | `/` | JWT | Lessons.Edit | Opprett eller oppdater seksjoner (batch). Hvert element: `{ id?, lessonId, venueId, name, sort, materials }`. 404 hvis `venueId` eller `lessonId` ikke tilhører menigheten |
| DELETE | `/:id` | JWT | Lessons.Edit | Slett en seksjon sammen med dens roller og deres handlinger. Returnerer `{}` |

## Roller

Basisti: `/roles`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/public/lesson/:lessonId` | Public | — | Rollene i alle seksjoner i en leksjon, sortert etter `sort` |
| GET | `/:id` | Public | — | Hent en rolle etter ID. Denne ruten er anonym og ikke avgrenset til menighet, selv om stien ikke har et `public`-segment |
| GET | `/section/:sectionId` | JWT | Lessons.Edit | Menighetens roller for en seksjon, sortert etter `sort` |
| POST | `/` | JWT | Lessons.Edit | Opprett eller oppdater roller (batch). Hvert element: `{ id?, lessonId, sectionId, name, sort }`. 404 hvis `sectionId` eller `lessonId` ikke tilhører menigheten |
| DELETE | `/:id` | JWT | Lessons.Edit | Slett en rolle. Dens handlinger slettes ikke sammen med den. Returnerer `{}` |

## Handlinger

Basisti: `/actions`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/public/lesson/:lessonId` | Public | — | Alle handlinger i en leksjon, sortert etter `sort` |
| GET | `/public/feed/:id` | Public | — | Én handling i feedformat: `{ action, sectionId, sectionName, lessonId, lessonName, lessonDescription, lessonImage, venueName, studyName, programName, roleName }`, der `action` bærer sine avspillbare `files`. Returnerer en tom body når handlingen, dens rolle eller dens seksjon ikke finnes. Feiler med en `500` hvis leksjonen, studiet eller programmet ikke er live |
| GET | `/:id` | JWT | — | Hent en handling etter ID. 404 hvis den ikke finnes eller tilhører en annen menighet |
| GET | `/role/:roleId` | JWT | Lessons.Edit | Menighetens handlinger for en rolle, sortert etter `sort` |
| POST | `/` | JWT | Lessons.Edit | Opprett eller oppdater handlinger (batch). Hvert element: `{ id?, lessonId, roleId, actionType, content, sort, resourceId, assetId, externalVideoId, addOnId }`. 404 hvis `roleId`, `lessonId`, `resourceId`, `assetId` eller `externalVideoId` ikke tilhører menigheten. `addOnId` sjekkes ikke fordi tillegg er en felles katalog |
| DELETE | `/:id` | JWT | Lessons.Edit | Slett en handling. Returnerer `{}` |

## Tillegg

Basisti: `/addOns`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/public` | Public | — | Alle tillegg fra alle menigheter, sortert etter `category` og deretter `name`. Tillegg som har en video bærer også dens `seconds` |
| GET | `/public/:id` | Public | — | Ett tillegg med sin `video` (den eksterne videoposten), `seconds` og `file` når det har dem. Returnerer en tom body når tillegget ikke finnes |
| GET | `/` | JWT | Lessons.Edit | List menighetens tillegg, sortert etter `category` og deretter `name` |
| GET | `/:id` | JWT | — | Hent et tillegg etter ID. Ikke begrenset til innringerens menighet |
| POST | `/` | JWT | Lessons.Edit | Opprett eller oppdater tillegg (batch). Hvert element: `{ id?, providerId, category, name, image, addOnType, fileId }`. 404 hvis en eksisterende `id` sendt med et nytt bilde ikke tilhører menigheten |
| DELETE | `/:id` | JWT | Lessons.Edit | Slett et tillegg. Returnerer `{}` |

## Årsplaner

Basisti: `/yearPlans`

En årsplan er `{ id, name, slug, programId, venuePreference, startMonth, sort, live, weeks }`. Hver uke er `{ week, lessonId, externalProviderId, programId, studyId, venueId, studyName, lessonName, venueName, anchor }`. Ved lesing fylles tomme verdier for `programId`, `studyId`, `studyName`, `lessonName`, `venueId` og `venueName` inn fra leksjonen. Et tomt sted velges blant leksjonens steder: det første der navnet samsvarer med `venuePreference` (en kommaseparert liste med navn, prøvd som eksakte treff og deretter som delvise treff), ellers leksjonens første sted.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/public` | Public | — | Live årsplaner med sine uker, sortert etter `sort` og deretter `name`. Navn fylles inn fra live leksjoner og studier bare |
| GET | `/public/:id` | Public | — | Én live årsplan med sine uker. 404 hvis den ikke finnes eller ikke er live |
| GET | `/` | JWT | Lessons.Edit | Menighetens årsplaner med sine uker, live eller ikke |
| GET | `/:id` | JWT | Lessons.Edit | Én av menighetens årsplaner med sine uker. 404 hvis den ikke tilhører menigheten |
| POST | `/` | JWT | Lessons.Edit | Opprett eller oppdater årsplaner (batch). Når et element inkluderer `weeks`, slettes planens eksisterende uker og erstattes med den listen; utelat `weeks` for å beholde dem. 404 hvis en eksisterende `id` ikke tilhører menigheten |
| DELETE | `/:id` | JWT | Lessons.Edit | Slett en årsplan og dens uker. Returnerer `{}` |

## Leverandører

Basisti: `/providers`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/public` | Public | — | List alle leverandører. Leverandørens `live`-flagg brukes ikke her |
| GET | `/public/:id` | Public | — | Hent en leverandør etter ID. Leverandørens `live`-flagg brukes ikke her |
| GET | `/stats` | Public | — | Bibliotekstotaler: `{ providers, studies, lessons }`, som teller alle leverandører, live studier og live leksjoner |
| GET | `/` | JWT | — | List menighetens leverandører |
| GET | `/:id` | JWT | — | Hent én av menighetens leverandører etter ID |
| POST | `/` | JWT | Lessons.Edit | Opprett eller oppdater leverandører (batch). Bare `name` lagres; `live` kan ikke settes via denne ruten |
| DELETE | `/:id` | JWT | Lessons.Edit | Slett en leverandør. Returnerer `{}` |

## Søk

Basisti: `/search`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/export` | Public | — | En flat liste med ett søkedokument per live program (med en live leverandør), live studie og live leksjon, for å bygge en klientsidig søkeindeks. Hvert dokument: `{ id, type, name, description, slug, image, age, programName, programSlug, studyName, studySlug, lessonSlug, categories, lessonCount }`. `type` er `program`, `study` eller `lesson`, og `id` har den som prefiks (`lesson-...`). `categories` er studiets kategorinavn satt sammen med komma |

## Pakker

Basisti: `/bundles`

En pakke er knyttet til ett innholdselement (`contentType` pluss `contentId`, for eksempel et program, studie eller en leksjon) og leveres som én zip-fil. Ved lagring av en pakke, eller endring av noe i den, flagges den `pendingUpdate`; en planlagt jobb som kjører hvert femte minutt bygger zip-filen på nytt for flaggede pakker. Ruteene nedenfor lar en forfatter inspisere og dytte på den jobben for sin egen menighet.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Lessons.Edit | Hent én av menighetens pakker etter ID |
| GET | `/available?programId=&studyId=` | JWT | Lessons.Edit | Menighetens pakker knyttet til det gitte programmet eller studiet, for å velge hvor en ressurs skal ligge. Begge parametrene leses; send `studyId=` tom for å matche på programmet alene |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | Menighetens pakker knyttet til ett innholdselement, sortert etter `name` |
| GET | `/zip` | JWT | Lessons.Edit | Bygg zip-filen på nytt for opptil fem av menighetens flaggede pakker nå, i stedet for å vente på den planlagte jobben. Returnerer `[]` |
| GET | `/queue/health` | JWT | Lessons.Edit | Status for zip-køen for menigheten: `{ status, queueDepth, totalBundles, stuckBundles, stuckBundleIds, timestamp, metrics: { queueUtilization, recommendedAction } }`. `status` er `WARNING` når en flagget pakke regnes som fastlåst (`dateModified` mangler eller er mer enn en time gammel), `HIGH_LOAD` når mer enn 10 er flagget, ellers `HEALTHY`. Ser på opptil 50 flaggede pakker |
| POST | `/` | JWT | Lessons.Edit | Opprett eller oppdater pakker (batch). Hvert element: `{ id?, contentType, contentId, name }`. Hver lagret pakke flagges for zipping |
| POST | `/:id/rezip` | JWT | Lessons.Edit | Flagg én av menighetens pakker for zipping. Returnerer `{ id, pendingUpdate: true }` |
| POST | `/queue/clear-stuck` | JWT | Lessons.Edit | Fjern `pendingUpdate`-flagget fra menighetens fastlåste pakker (samme test som `/queue/health`, opptil 100 om gangen) uten å zippe dem. Returnerer `{ clearedCount, clearedBundleIds, timestamp }` |
| DELETE | `/:id` | JWT | Lessons.Edit | Slett en pakke sammen med dens ressurser, deres varianter og eiendeler, og de lagrede filene. Returnerer `{}` |

## Ressurser

Basisti: `/resources`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Lessons.Edit | Hent én av menighetens ressurser etter ID |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | Ressurser i menighetens pakker for ett innholdselement, sortert etter `name` |
| POST | `/` | JWT | Lessons.Edit | Opprett eller oppdater ressurser (batch). Hvert element: `{ id?, bundleId, name, category, loopVideo }`. 404 hvis `bundleId` ikke tilhører menigheten. Når en ressurs flyttes til en pakke på annet innhold, flyttes dens lagrede filer, og de berørte pakkene flagges for zipping |
| DELETE | `/:id` | JWT | Lessons.Edit | Slett en ressurs sammen med dens varianter, eiendeler og deres lagrede filer, og flagg dens pakke for zipping. Returnerer `{}` |

## Varianter

Basisti: `/variants`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Lessons.Edit | Hent én av menighetens varianter etter ID |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | Menighetens varianter for hver ressurs på ett innholdselement, sortert etter `name` |
| GET | `/resourceId/:resourceId` | JWT | Lessons.Edit | Menighetens varianter for en ressurs, sortert etter `name` |
| GET | `/createWebms` | JWT | Lessons.Edit | Vedlikehold. Starter en WEBM-transkoding for hver ressurs, i alle menigheter, som har en MP4-variant og ingen `WEBM`-variant ennå. Returnerer `{}` |
| POST | `/` | JWT | Lessons.Edit | Opprett eller oppdater varianter (batch). Hvert element: `{ id?, resourceId, fileId, name, downloadDefault, playerDefault, hidden }`. 404 hvis `resourceId` ikke tilhører menigheten. Flagger pakken for zipping og starter en WEBM-transkoding når ressursen har en MP4 og ingen `WEBM`-variant |
| DELETE | `/:id` | JWT | Lessons.Edit | Slett en variant og dens lagrede fil, og flagg pakken for zipping. Returnerer `{}` |

## Eiendeler

Basisti: `/assets`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Lessons.Edit | Hent én av menighetens eiendeler etter ID |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | Menighetens eiendeler for hver ressurs på ett innholdselement, sortert etter `sort` |
| GET | `/resourceId/:resourceId` | JWT | Lessons.Edit | Menighetens eiendeler for en ressurs, sortert etter `sort` |
| GET | `/resourceIds?resourceIds=` | JWT | Lessons.Edit | Menighetens eiendeler for kommaseparerte ressurs-ID-er, sortert etter `sort`. `resourceIds` er påkrevd |
| POST | `/` | JWT | Lessons.Edit | Opprett eller oppdater eiendeler (batch). Hvert element: `{ id?, resourceId, fileId, name, sort }`. 404 hvis `resourceId` ikke tilhører menigheten. Flagger pakken for zipping |
| DELETE | `/:id` | JWT | Lessons.Edit | Slett en eiendel og dens lagrede fil, og flagg pakken for zipping. Returnerer `{}` |

## Filer

Basisti: `/files`

En filpost er `{ id, fileName, contentPath, fileType, size, seconds, dateModified, thumbPath }`. `contentPath` er filens URL og settes av serveren. Det finnes to måter å legge til en fil på: send innholdet inline til `POST /`, eller be om et opplastingsmål med en av `postUrl`-rutene, last opp direkte til lagringen, og deretter `POST /` posten uten `fileContents`.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | List menighetens filposter |
| GET | `/:id` | JWT | — | Hent én av menighetens filposter etter ID |
| GET | `/cleanup` | JWT | Lessons.Edit | Vedlikehold. Sletter menighetens filposter som ingen pakke, eiendel eller variant peker på, og fjerner deretter lagrede objekter i menighetens filmapper som ingen gjenværende post peker på. Returnerer `{ paths }`, lagringsstiene som ble fjernet |
| POST | `/` | JWT | Lessons.Edit | Opprett eller oppdater filposter (batch). Hvert element: `{ id?, fileName, fileType, size, seconds, thumbPath, resourceId, contentType, contentId, fileContents }`. Med `resourceId` arkiveres filen under den ressursen; ellers under `contentType` og `contentId`, som må navngi innhold menigheten eier (`program`, `study`, `lesson` eller `addOn`), ellers returnerer kallet 401. `fileContents` er en valgfri base64-data-URL som skrives til lagringen |
| POST | `/postUrl` | JWT | Lessons.Edit | Hent et forhåndssignert opplastingsmål for en fil som tilhører en ressurs. Body: `{ resourceId, fileName }`. Returnerer `{ url, fields, key }`, gyldig i én time, eller `{}` når tjenesten lagrer filer på lokal disk |
| POST | `/postUrl/content/:contentType/:contentId` | JWT | Lessons.Edit | Det samme for en fil knyttet direkte til et innholdselement. Body: `{ fileName }`. 401 hvis innholdet ikke tilhører menigheten |
| DELETE | `/:id` | JWT | Lessons.Edit | Slett en filpost. Det lagrede objektet fjernes ikke av denne ruten. Returnerer `{}` |

## Eksterne videoer

Basisti: `/externalVideos`

En ekstern video er `{ id, contentType, contentId, name, videoProvider, videoId, seconds, loopVideo, play720, play1080, play4k, download720, download1080, download4k, thumbnail, downloadsExpire }`. Avspillings- og nedlastingslenkene kommer fra videoleverandøren og utløper, så de offentlige rutene fornyer dem når `downloadsExpire` har passert.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/public/:id` | Public | — | Hent en ekstern video etter ID, med fornyede lenker. 404 hvis den ikke finnes |
| GET | `/download/:id` | Public | — | Viderekoble til videoens 1080p-nedlastingslenke, eller 720p-lenken når det ikke finnes en 1080p. 404 hvis videoen ikke finnes eller ikke har noen av lenkene. Feeder bruker denne URL-en for videonedlastinger |
| GET | `/:id` | JWT | Lessons.Edit | Hent en av menighetens eksterne videoer etter ID |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | Menighetens eksterne videoer for ett innholdselement, sortert etter `name` |
| POST | `/` | JWT | Lessons.Edit | Opprett eller oppdater eksterne videoer (batch). `contentType` og `contentId` må navngi innhold menigheten eier (`program`, `study`, `lesson` eller `addOn`), ellers 404. Når `videoId` er satt, lastes varigheten, avspillings- og nedlastingslenkene og miniatyrbildet fra videoleverandøren, og overskriver verdiene som ble sendt |
| DELETE | `/:id` | JWT | Lessons.Edit | Slett en ekstern video. Returnerer `{}` |

## Tilleggsspillelister

Basisti: `/addOnPlaylists`

En navngitt liste med tillegg: `{ id, providerId, name }`. Kildekoden markerer disse rutene, og rutene for spillelisteelementene nedenfor, som ikke i bruk for øyeblikket.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Hent en tilleggsspilleliste etter ID. Ikke begrenset til innringerens menighet |
| POST | `/` | JWT | Lessons.Edit | Opprett eller oppdater tilleggsspillelister (batch) |
| DELETE | `/:id` | JWT | Lessons.Edit | Slett en tilleggsspilleliste. Returnerer `{}` |

## Elementer i tilleggsspillelister

Basisti: `/addOnPlaylistItems`

Et tillegg sin plass i en spilleliste: `{ id, playlistId, addOnId, sort }`.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Hent et element i en tilleggsspilleliste etter ID. Ikke begrenset til innringerens menighet |
| POST | `/` | JWT | Lessons.Edit | Opprett eller oppdater elementer i tilleggsspillelister (batch) |
| DELETE | `/:id` | JWT | Lessons.Edit | Slett et element i en tilleggsspilleliste. Returnerer `{}` |

## Nedlastinger

Basisti: `/downloads`

Nedlastingsloggen bak statistikken for utgivere. Spillelisterutene skriver også til den.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| POST | `/` | Public | — | Registrer nedlastinger (batch). Hvert element: `{ lessonId, fileId, fileName }`. Et token er valgfritt: når et sendes, hentes menigheten og brukeren fra det; ellers registreres nedlastingen uten menighet eller bruker. IP-adressen og datoen settes av serveren. Når det finnes en menighet, sendes også dens nedlastingstotaler til markedsføringssystemene tjenesten er konfigurert med |
| GET | `/:programId/churches?startDate=&endDate=` | JWT | Own program | De unike menighetene som lastet ned fra et program i datointervallet, som `[{ churchId }]`. 401 med `{ errors }` hvis programmet ikke tilhører innringerens menighet. Begge datoene er påkrevd, og `endDate` er inkludert |
| GET | `/:programId/geo?startDate=&endDate=` | JWT | Own program | Nedlastingstall etter sted for et program: `[{ lat, lon, city, state, country, totalDownloads }]`. Bare nedlastinger der IP-adressen er geolokalisert telles. Samme tilgangsregel og datoparametere |
| GET | `/:programId/studies?startDate=&endDate=` | JWT | Own program | Nedlastinger per studie for et program: `[{ id, studyName, downloadCount }]`, der `downloadCount` er antallet unike IP-adresser. Samme tilgangsregel og datoparametere |

## Klasserom

Basisti: `/classrooms`

Et klasserom er `{ id, name, recentGroupId, upcomingGroupId }`. De to gruppe-ID-ene er gruppe-ID-er fra hoved-API-et; `GET /person` matcher dem mot innringerens grupper.

«Gjeldende tidsplan» nedenfor betyr klasserommets tidligste tidsplan datert senere enn én dag før `date`, altså dagens leksjon eller den neste som kommer. `date` er som standard nåtidspunktet med en fast UTC-6-forskyvning.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:id` | Public | — | Hent et klasserom etter ID. Denne ruten er anonym og ikke avgrenset til menighet, selv om stien ikke har et `public`-segment |
| GET | `/public/church/:churchId` | Public | — | En menighets klasserom, sortert etter `name` |
| GET | `/public/tree/:churchId` | Public | — | En menighets klasserom som spillermeny: `{ treeLabels: ["Classroom"], playlists: [{ id, name, description, image, apiUrl }] }`. Hver `apiUrl` er produksjons-URL-en til klasserommets `/playlistNew/:classroomId` |
| GET | `/player/:churchId?classrooms=` | Public | — | Den samme menyen uten `description`, eventuelt begrenset til de kommaseparerte klasserom-ID-ene i `classrooms` |
| GET | `/playlist/:classroomId?date=&resolution=` | Public | — | Spillelisten for klasserommets gjeldende tidsplan, i seksjonsformatet til `/venues/playlist/:venueId` (filer har ingen `thumbnail`), med tilpasningene til menigheten som planlegger den brukt (fjernede elementer droppes, egendefinert rekkefølge brukes). En tidsplan som peker til en ekstern leverandør bygges i stedet fra den leverandørens feed. `resolution=1080` velger 1080p-videolenker. 404 med `{ error }` når ingenting er planlagt. Registrerer en nedlasting av spillelisten for menigheten, én gang per IP-adresse per dag |
| GET | `/playlistNew/:classroomId?date=&resolution=` | Public | — | Det samme i lysbildeformatet til `/venues/playlistNew/:venueId`. 404 med `{ error }` når ingenting er planlagt. Denne ruten håndterer ikke tidsplaner som peker til en ekstern leverandør: stedsoppslaget feiler med en `500` |
| GET | `/` | JWT | — | List menighetens klasserom, sortert etter `name` |
| GET | `/person` | JWT | — | Menighetens klasserom der `recentGroupId` eller `upcomingGroupId` er en av innringerens grupper (hentet fra tokenet). Returnerer `[]` når innringeren ikke er i noen grupper |
| POST | `/` | JWT | Schedules.Edit | Opprett eller oppdater klasserom (batch) |
| DELETE | `/:id` | JWT | Schedules.Edit | Slett et klasserom. Dets tidsplaner slettes ikke sammen med det. Returnerer `{}` |

## Tidsplaner

Basisti: `/schedules`

En tidsplan er `{ id, classroomId, scheduledDate, lessonId, venueId, displayName, externalProviderId, programId, studyId }`. `scheduledDate` lagres som en dato uten klokkeslett. For en leksjon fra en ekstern leverandør holder `externalProviderId`, `programId`, `studyId`, `lessonId` og `venueId` den leverandørens ID-er.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/public/classroom/:classroomId` | Public | — | Alle tidsplaner for et klasserom, sortert etter `scheduledDate` |
| GET | `/:id` | JWT | — | Hent en tidsplan etter ID. 404 hvis den ikke finnes eller tilhører en annen menighet |
| GET | `/classroom/:classroomId` | JWT | — | Menighetens tidsplaner for et klasserom, sortert etter `scheduledDate` |
| POST | `/` | JWT | Schedules.Edit | Opprett eller oppdater tidsplaner (batch). 404 hvis et `classroomId` ikke er ett av menighetens klasserom. `venueId` sjekkes ikke, fordi klasserom planlegger leksjoner publisert av andre menigheter |
| DELETE | `/:id` | JWT | Schedules.Edit | Slett en tidsplan. Returnerer `{}` |

## Tilpasninger

Basisti: `/customizations`

En tilpasning er `{ id, venueId, classroomId, contentType, contentId, action, actionContent }`. `contentId` er ID-en til en seksjon, rolle eller handling i stedet. Spilleliste-rutene leser to `action`-verdier: `remove` dropper elementet, og `sort` bruker `actionContent` som sorteringsnummer i stedet for utgiverens.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/public/venue/:venueId/:churchId?classroomId=` | Public | — | En menighets tilpasninger for et sted. Med `classroomId` returneres bare radene uten klasserom pluss radene for det klasserommet |
| GET | `/:id` | JWT | — | Hent én av menighetens tilpasninger etter ID |
| GET | `/venue/:venueId?classroomId=` | JWT | — | Menighetens tilpasninger for et sted, med det samme valgfrie `classroomId`-filteret |
| POST | `/` | JWT | Schedules.Edit | Opprett eller oppdater tilpasninger (batch) |
| DELETE | `/:id` | JWT | Schedules.Edit | Slett en tilpasning. Returnerer `{}` |

## Eksterne leverandører

Basisti: `/externalProviders`

En ekstern leverandør er `{ id, name, apiUrl }`: en tredjeparts leksjonskatalog som en menighet har registrert. `apiUrl` må returnere en katalog i formen til `GET /lessons/public/tree` (programmer, studier, leksjoner, steder), og hvert steds egen `apiUrl` må returnere en stedsfeed i formen til `GET /venues/public/feed/:id`. Rutene nedenfor henter disse URL-ene på innringerens vegne. Leverandør-URL-er må være `https` på et offentlig vertsnavn (ingen IP-adresser eller private verter), en stedsfeed må ligge på leverandørens egen vert (eller på `lessons.church`), omdirigeringer følges ikke, og hver henting tidsavbrytes etter 10 sekunder. En ukjent leverandør-ID, en mislykket henting eller et sted som ikke finnes i katalogen gir en `500`.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/:id/lessons` | Public | — | Leverandørens katalog, hentet fra dens `apiUrl` og returnert uendret |
| GET | `/:id/venue/:venueId` | Public | — | Feeden for ett sted, funnet via ID hvor som helst i katalogen. `bottomLine`, `verse`, `parentQuestion` og `parentNote` fylles inn fra katalogens leksjon når feeden lar dem stå tomme |
| GET | `/:id/venue/:venueId/actions` | Public | — | Det stedet som et handlingssammendrag, i formen til `/venues/public/actions/:id` |
| GET | `/:id/venue/:venueId/planItems` | Public | — | Det stedet som elementer i en tjenesteplan, i formen til `/venues/public/planItems/:id` |
| GET | `/playlist/:externalProviderId/:programId/:studyId/:lessonId/:venueId` | Public | — | Det stedet som spilleliste: `{ lessonName, lessonTitle, lessonImage, lessonDescription, bottomLine, verse, parentQuestion, parentNote, venueName, messages: [{ name, files: [{ name, url, seconds, loopVideo }] }] }`. Bare `play`-handlinger tas med. Stedet finnes ved å følge de fire ID-ene gjennom katalogen |
| GET | `/` | JWT | — | List menighetens eksterne leverandører |
| GET | `/:id` | JWT | — | Hent én av menighetens eksterne leverandører etter ID |
| POST | `/` | JWT | Schedules.Edit | Opprett eller oppdater eksterne leverandører (batch). Hvert element: `{ id?, name, apiUrl }` |
| DELETE | `/:id` | JWT | Schedules.Edit | Slett en ekstern leverandør. Returnerer `{}` |

## Interne ruter og vedlikehold

Disse rutene finnes for drift, ikke for klientapper. Ingen av dem er beskyttet av en delt hemmelighet, så kolonnene **Auth** og **Permission** er hele beskyttelsen deres. Vedlikeholdsruter som hører til en ressurs er listet sammen med den: `GET /bundles/zip`, `GET /bundles/queue/health`, `POST /bundles/queue/clear-stuck`, `GET /files/cleanup` og `GET /variants/createWebms`.

### Helsesjekk

Basisti: `/`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | Public | — | Tjenestebanner: `{ name, version, status, timestamp }`. Berører ikke databasen |
| GET | `/favicon.ico` | Public | — | Svarer alltid `204` uten body |
| GET | `/health` | Public | — | Helsesjekk. Kjører et enkelt databasespørring og returnerer `{ status, environment, modules: { loaded }, timestamp }`. HTTP-statusen er alltid `200`; `status` er `healthy` når spørringen fungerer og `degraded` når den ikke gjør det, så les body i stedet for statuskoden |

### Transkoding-pingback

Basisti: `/pingback`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| POST | `/` | Public | — | Gjør ingenting. Behandleren er tom: den tar imot en hvilken som helst body, utfører ikke noe arbeid og returnerer ingen data. Resultater fra videotranskoding når tjenesten som hendelsesvarsler som håndteres av en egen bakgrunnsfunksjon, ikke gjennom denne ruten |

### IP-detaljer

Basisti: `/ipDetails`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| POST | `/lookup` | JWT | Lessons.Edit | Kjører IP-geolokaliseringsutfyllingen på forespørsel. Slår opp opptil 10 nedlastings-IP-adresser som ennå ikke har et sted, med en ekstern geolokaliseringstjeneste, og lagrer by, region, land, koordinater og ISP som `GET /downloads/:programId/geo` rapporterer om. Virker på tvers av alle menigheter, tar ingen body, og gjør ingenting når ingen geolokaliseringsnøkkel er konfigurert. Returnerer `{}` |

### Midlertidig

Basisti: `/temp`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/venue/:venueId` | Public | — | En flatet stedeksport i en kontroller kildekoden kaller `TempController`: `{ name, lessonName, lessonDescription, studyName, programName, sections: [{ name, actions: [{ actionType, content, files }] }] }`. `Download`-handlinger utelates, og bare `Play`-handlinger bærer `files`. Den har ingen behandling for ikke-funnet: et ukjent sted, eller et sted der leksjonen, studiet eller programmet ikke er live, feiler med en `500`. `/venues/public/feed/:id` dekker det samme og svarer 404 i stedet |

## Relaterte sider

- [Endepunktreferanse](./index.md) — Konvensjoner for forespørsler og hoved-API-ets moduler
- [Autentisering og tillatelser](./authentication.md) — Innloggingsflyt og JWT-et denne tjenesten godtar
- [MCP-server](../mcp.md) — Hvordan `/lessons/...`-stier videresendes til denne tjenesten
- [LessonsApp](../../web-apps/lessons-app.md) — Lessons.church-webappen som kaller disse rutene
