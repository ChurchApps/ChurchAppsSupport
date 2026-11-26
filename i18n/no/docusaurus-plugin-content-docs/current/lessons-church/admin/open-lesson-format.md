---
title: "Åpent leksjonsformat"
description: "Formatspesifikasjon for tredjeparts læreplanleverandører på Lessons.church: leverandørtreet og JSON-feltene i stedsfeeden, handlinger og mediefiler."
---

# Åpent leksjonsformat

<div class="article-intro">

Det åpne leksjonsformatet (Open Lesson Format) er et standardisert JSON-skjema som lar tredjeparts innholdsleverandører publisere læreplaner for Lessons.church. Enhver organisasjon som er vert for en feed i dette formatet, kan legges til som ekstern leverandør av en menighet, slik at leksjonene deres kan planlegges og spilles av på linje med det innebygde biblioteket.

</div>

## Slik fungerer det

En leverandør er vert for to typer endepunkter:

1. **Leverandørtre (Provider Tree)** -- en enkelt URL som returnerer hele katalogen med programmer, studier, leksjoner og steder (venues). Hvert sted har en feed-URL som peker til det detaljerte leksjonsinnholdet.
2. **Stedsfeed (Venue Feed)** -- én URL per sted, som returnerer hele leksjonsinnholdet (seksjoner, handlinger og mediefiler).

Når en menighet legger til leverandør-URL-en din i Lessons.church, henter plattformen treet ditt for å finne tilgjengelig innhold, og henter deretter enkeltvise stedsfeeder på forespørsel.

## Leverandørtre

Leverandør-URL-en din må returnere et JSON-objekt med denne strukturen:

```json
{
  "programs": [
    {
      "id": "program-1",
      "name": "Gospel of Mark",
      "slug": "gospel-of-mark",
      "image": "https://example.com/images/mark.jpg",
      "about": "A 12-week study through the Gospel of Mark.",
      "studies": [
        {
          "id": "study-1",
          "name": "The Beginning",
          "slug": "the-beginning",
          "image": "https://example.com/images/study1.jpg",
          "lessons": [
            {
              "id": "lesson-1",
              "name": "The Baptism of Jesus",
              "slug": "baptism-of-jesus",
              "title": "The Baptism of Jesus",
              "image": "https://example.com/images/lesson1.jpg",
              "description": "An introduction to Jesus' ministry.",
              "bottomLine": "God keeps His promises.",
              "verse": "Genesis 9:13 — I have set my rainbow in the clouds…",
              "parentQuestion": "What is one promise God has kept in our family?",
              "parentNote": "Pray together thanking God for keeping His promises.",
              "venues": [
                {
                  "id": "venue-1",
                  "name": "Kids",
                  "apiUrl": "https://example.com/feed/venues/venue-1"
                },
                {
                  "id": "venue-2",
                  "name": "Adults",
                  "apiUrl": "https://example.com/feed/venues/venue-2"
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

### Felt i treet

| Felt | Type | Beskrivelse |
|-------|------|-------------|
| `programs[].id` | string | Unik identifikator for programmet |
| `programs[].name` | string | Visningsnavn |
| `programs[].slug` | string | URL-vennlig navn |
| `programs[].image` | string | URL til programbilde (valgfritt) |
| `programs[].about` | string | Beskrivelse (valgfritt) |
| `studies[].id` | string | Unik identifikator for studiet |
| `studies[].name` | string | Visningsnavn |
| `studies[].slug` | string | URL-vennlig navn |
| `studies[].image` | string | URL til studiebilde (valgfritt) |
| `lessons[].id` | string | Unik identifikator for leksjonen |
| `lessons[].name` | string | Visningsnavn |
| `lessons[].slug` | string | URL-vennlig navn |
| `lessons[].title` | string | Fullstendig tittel |
| `lessons[].image` | string | URL til leksjonsbilde (valgfritt) |
| `lessons[].description` | string | Kort oppsummering av leksjonen (valgfritt). Katalogtekst for lærere som blar i biblioteket – ikke det foreldrene tar med hjem. |
| `lessons[].bottomLine` | string | Én setning om hovedpoenget for foreldrene å ta med hjem (valgfritt) |
| `lessons[].verse` | string | Referanse til minnevers og kort tekst (valgfritt) |
| `lessons[].parentQuestion` | string | Ett spørsmål for foreldrene å stille hjemme (valgfritt) |
| `lessons[].parentNote` | string | Valgfri ekstra merknad til foreldrene (markdown) |
| `venues[].id` | string | Unik identifikator for stedet |
| `venues[].name` | string | Navn på stedet (f.eks. «Kids», «Adults», «Youth») |
| `venues[].apiUrl` | string | URL som returnerer stedsfeeden (se nedenfor) |

De fire feltene for foreldrenes hjemmeoppgaver (`bottomLine`, `verse`, `parentQuestion`, `parentNote`) er valgfrie både i treet og i stedsfeeden. Hvis de utelates, behandles de som tomme. Kopier ikke `description` inn i dem.

**Steder (venues)** representerer ulike versjoner av samme leksjon tilpasset ulike målgrupper (aldersgrupper, settinger osv.).

## Stedsfeed

Hver stedsfeeds `apiUrl` må returnere et JSON-objekt som samsvarer med dette skjemaet:

```json
{
  "id": "venue-1",
  "name": "Kids",
  "lessonId": "lesson-1",
  "lessonName": "The Baptism of Jesus",
  "lessonImage": "https://example.com/images/lesson1.jpg",
  "lessonDescription": "An introduction to Jesus' ministry.",
  "bottomLine": "God keeps His promises.",
  "verse": "Genesis 9:13 — I have set my rainbow in the clouds…",
  "parentQuestion": "What is one promise God has kept in our family?",
  "parentNote": "Pray together thanking God for keeping His promises.",
  "studyName": "The Beginning",
  "studySlug": "the-beginning",
  "programName": "Gospel of Mark",
  "programSlug": "gospel-of-mark",
  "programAbout": "A 12-week study through the Gospel of Mark.",
  "downloads": [],
  "sections": [
    {
      "id": "section-1",
      "name": "Opening Discussion",
      "sort": 1,
      "materials": "Whiteboard and markers",
      "actions": [
        {
          "id": "action-1",
          "actionType": "note",
          "content": "**Key Verse:** Mark 1:9-11",
          "sort": 1,
          "role": "Leader"
        },
        {
          "id": "action-2",
          "actionType": "say",
          "content": "What do you know about baptism?",
          "sort": 2
        },
        {
          "id": "action-3",
          "actionType": "play",
          "content": "Intro Video",
          "sort": 3,
          "files": [
            {
              "id": "file-1",
              "name": "intro-video.mp4",
              "url": "https://example.com/media/intro.mp4",
              "streamUrl": "https://vimeo.com/123456789",
              "fileType": "video/mp4",
              "seconds": 180,
              "bytes": 52428800,
              "thumbnail": "https://example.com/media/intro-thumb.jpg",
              "loop": false
            }
          ]
        }
      ]
    }
  ]
}
```

### Felt i stedsfeeden

#### Rotobjekt

| Felt | Type | Beskrivelse |
|-------|------|-------------|
| `id` | string | Identifikator for stedet |
| `name` | string | Navn på stedet |
| `lessonId` | string | Identifikator for leksjonen |
| `lessonName` | string | Visningsnavn for leksjonen (Lessons.church sender leksjonstittelen her) |
| `lessonImage` | string | URL til leksjonsbilde |
| `lessonDescription` | string | Kort oppsummering av leksjonen (katalogtekst) |
| `bottomLine` | string | Én setning om hovedpoenget for foreldrene å ta med hjem (valgfritt) |
| `verse` | string | Referanse til minnevers og kort tekst (valgfritt) |
| `parentQuestion` | string | Ett spørsmål for foreldrene å stille hjemme (valgfritt) |
| `parentNote` | string | Valgfri ekstra merknad til foreldrene, markdown (valgfritt) |
| `studyName` | string | Navn på foreldrestudiet |
| `studySlug` | string | URL-vennlig navn på foreldrestudiet |
| `programName` | string | Navn på foreldreprogrammet |
| `programSlug` | string | URL-vennlig navn på foreldreprogrammet |
| `programAbout` | string | Beskrivelse av programmet |
| `downloads` | array | Nedlastbare filpakker, vist under **Downloads** i leksjonsmenyen |
| `sections` | array | Ordnede leksjonsseksjoner |

#### Seksjon

| Felt | Type | Beskrivelse |
|-------|------|-------------|
| `id` | string | Identifikator for seksjonen |
| `name` | string | Seksjonens tittel |
| `sort` | number | Visningsrekkefølge |
| `materials` | string | Materiell eller forberedelsesmerknader (valgfritt) |
| `actions` | array | Ordnede handlinger i denne seksjonen |

#### Handling

| Felt | Type | Beskrivelse |
|-------|------|-------------|
| `id` | string | Identifikator for handlingen |
| `actionType` | string | Én av: `say`, `do`, `note`, `play` (se Handlingstyper nedenfor) |
| `content` | string | Tekstinnhold eller navn på mediet |
| `sort` | number | Visningsrekkefølge |
| `role` | string | Rollenavn, f.eks. «Leader» eller «Host» (valgfritt); sett det der rollen skifter |
| `roleId` | string | Identifikator for rollen (valgfritt) |
| `files` | array | Mediefiler for `play`-handlinger (valgfritt) |

#### Fil

| Felt | Type | Beskrivelse |
|-------|------|-------------|
| `id` | string | Identifikator for filen |
| `name` | string | Filnavn |
| `url` | string | Direkte nedlastings-URL |
| `streamUrl` | string | Strømmelenke, f.eks. en Vimeo-lenke (valgfritt) |
| `fileType` | string | MIME-type (f.eks. `video/mp4`, `image/jpeg`) |
| `seconds` | number | Lengde i sekunder for lyd og video (valgfritt) |
| `bytes` | number | Filstørrelse i byte (valgfritt) |
| `thumbnail` | string | URL til miniatyrbilde (valgfritt) |
| `loop` | boolean | Om mediet skal gjentas (valgfritt, standard false) |

#### Nedlasting

| Felt | Type | Beskrivelse |
|-------|------|-------------|
| `name` | string | Navn på nedlastingspakken (f.eks. «Printable Materials») |
| `files` | array | Filer i denne nedlastingspakken (samme felt som Fil over) |

## Handlingstyper

| Type | Formål |
|------|---------|
| `say` | Manus som lederen leser opp eller omformulerer. Vises som snakkebobler. Markdown. |
| `do` | En instruks eller aktivitet som skal gjennomføres. Vises som en sjekkliste. Markdown. |
| `note` | Bakgrunn eller en påminnelse til frivillige, ikke lest høyt. Markdown. |
| `play` | Avspilling av media – en video, et bilde eller et lysbildeshow. Må inkludere `files`. `content` er visningsnavnet. |

Dette er de fire typene som leksjonssiden på Lessons.church, B1-appen og FreePlay viser. Andre verdier ignoreres av visningsprogrammene, så hold deg til disse. Sett `role` på den første handlingen i hver ny rollegruppe innenfor en seksjon. Leksjonssiden skriver ikke ut rollenavn, så gjør selve innholdet tydelig på hvem som handler.

Når Lessons.church publiserer sitt eget innhold som en feed, blir `Say`-, `Do`-, `Note`- og `Play`-handlinger til disse små bokstavene, `Add-on`-handlinger blir `play`, og `Download`-handlinger utelates fra `sections` (pakkene deres vises i `downloads` i stedet).

## Bygge en feed uten å skrive JSON

[Verktøyet for åpent leksjonsformat](./open-lesson-tools.md) på `lessons.church/tools/olf` lager en stedsfeed fra et skjema, og verktøyet for åpen leksjonsliste på `lessons.church/tools/oll` lager leverandørtreet. Begge laster ned JSON-filen for deg å være vert for.

:::tip
For å se en fungerende eksempelfeed i praksis, kan du åpne det innebygde innholdstreet til Lessons.church på `https://api.lessons.church/lessons/public/tree` og hente en hvilken som helst stedsfeed-URL fra det.
:::

## Relaterte artikler

- [Verktøy for åpent leksjonsformat](./open-lesson-tools.md) -- Bygg og forhåndsvis feeder i nettleseren
- [Tredjepartsleverandører](./third-party-providers.md) -- Hvordan en menighet kobler til feeden din
- [Eksterne leverandører](../browsing/external-providers.md) -- Hva menigheter ser når de er koblet til
