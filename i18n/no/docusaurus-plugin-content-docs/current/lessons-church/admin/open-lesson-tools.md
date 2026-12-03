---
title: "Verktøy for Open Lesson Format"
description: "Bruk Lessons.church sine OLF- og OLL-verktøy til å skrive, laste opp, forhåndsvise, skrive ut og laste ned venue-feeder i Open Lesson Format og katalogene i Open Lesson List."
---

# Verktøy for Open Lesson Format

<div class="article-intro">

Lessons.church inneholder to nettleserverktøy for å arbeide med Open Lesson Format uten å skrive JSON for hånd. **Open Lesson Format Builder** redigerer én venue-feed (en leksjons seksjoner og handlinger), og **Open Lesson List Builder** redigerer en leverandørkatalog med programmer, studier, leksjoner og venue-lenker. Menigheter kommer også til OLF-verktøyet når de klikker **Preview / Print** på en plan eller **Export to OLF** på en leksjon.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Les [Open Lesson Format](./open-lesson-format.md)-spesifikasjonen, slik at feltnavnene er kjent
- Logg inn på Lessons.church; verktøyene ligger på `lessons.church/tools/olf` og `lessons.church/tools/oll`

</div>

## Open Lesson Format Builder

Åpne `https://lessons.church/tools/olf`. Siden har tre bokser.

### Venue-detaljer

Skriv inn feedens toppfelt: **Program Name**, **Study Name**, **Lesson Name**, **Lesson Image** (en URL), **Lesson Description** (markdown) og **Venue Name**.

### Seksjoner

1. Klikk **+ Section**, skriv inn et **Name**, og klikk **Save**.
2. På seksjonsraden klikker du **+ Action**. I handlingsskjemaet:
   - Velg **Action Type**: **Say**, **Do**, **Play** eller **Note**.
   - Valgfritt kan du skrive inn en **Role (Optional)**, for eksempel «Leader». Feeden registrerer rollen på den første handlingen der den endres.
   - For Say, Do og Note skriver du innholdet i markdown-editoren. For Play skriver du inn et **Display Name** og legger til filer.
   - For Play-handlinger klikker du **Add File** og fyller inn **Name**, **URL** (den direkte filadressen) og under **Video Details** de valgfrie feltene **Thumbnail**, **Stream URL** (en Vimeo- eller YouTube-lenke som spilles av i nettleseren), **Loop Video** og **Seconds** (varigheten, skjult når den gjentas). Lagre filen og gjenta for et lysbildeshow.
3. Klikk **Save** på handlingen. Den vises under seksjonen med type, forhåndsvisning av innhold og antall filer.
4. Bruk pilene opp og ned for å endre rekkefølgen på seksjoner og handlinger. Klikk på en seksjons eller handlings navn for å redigere eller slette den.

### OLF-fil

- **Upload** -- Last en eksisterende `.json`-feed fra datamaskinen din inn i verktøyet.
- **Download** -- Lagre gjeldende feed som `olf.json`.
- **Print Preview** -- Åpne samme utskriftsdialog som menighetene bruker, med formatene **Lessons.church**, **Color Coded** og **Script**.
- **Play Media** -- Kjør alle Play-handlingenes filer gjennom Presenter Mode for å sjekke at URL-ene fungerer.

JSON-en for gjeldende feed vises under knappene og oppdateres mens du redigerer.

### Laste en feed med URL

Legg til `?feedUrl=` etterfulgt av en kodet feed-URL for å åpne en hostet feed direkte, for eksempel `https://lessons.church/tools/olf?feedUrl=https%3A%2F%2Fapi.lessons.church%2Fvenues%2Fpublic%2Ffeed%2FVENUE_ID`. Dette er det elementet **Export to OLF** i en leksjons **Share**-meny og knappen **Preview / Print** på en plan gjør. Redigering av den innlastede feeden endrer ikke kilden; last den ned for å beholde endringene dine.

## Open Lesson List Builder

Åpne `https://lessons.church/tools/oll` for å bygge katalogen som en ekstern leverandør publiserer på sin API-URL.

1. Klikk **+ Program** og skriv inn **Id**, **Name**, **Image** og **Description** (markdown). Id-er må være unike i katalogen din og stabile over tid, fordi menighetenes planer lagrer dem.
2. På programraden klikker du **+ Study** og fyller ut de samme fire feltene.
3. På studieraden klikker du **+ Lesson**. I tillegg til **Id**, **Name**, **Image** og **Description** har en leksjon feltene **Parent take-home**: **Bottom line**, **Verse**, **Question** og **Optional note** (markdown). La dem stå tomme hvis du ikke har noe til foreldrene.
4. På leksjonsraden klikker du **+ Venue** og skriver inn venue-ens **Id**, **Name** og **API Url**, adressen som returnerer den venue-ens OLF-feed.
5. Endre rekkefølgen på hvert nivå med pilene; klikk på et navn for å redigere eller slette det.
6. Under **OLL File** klikker du **Download** for å lagre `lessons.json`, eller **Upload** for å fortsette å redigere en lagret katalog. `?feedUrl=` fungerer også her.

Legg den nedlastede filen på en offentlig URL, og gi den URL-en til menighetene som leverandørens **API URL** (se [Tredjeparts leverandører](./third-party-providers.md)).

:::warning
Begge verktøyene fungerer helt i nettleseren din. Ingenting lagres på Lessons.church; hvis du laster siden på nytt, forkastes ulagret arbeid, så last ned ofte.
:::

## Relaterte artikler

- [Open Lesson Format](./open-lesson-format.md) -- Spesifikasjon felt for felt
- [Tredjeparts leverandører](./third-party-providers.md) -- Hvordan en menighet legger til katalogen din
- [Frivillige guider](../presenting/volunteer-guides.md) -- Utskriftsformatene i Print Preview
