---
title: "Administrere programmer"
description: "Opprett og rediger læreplanprogrammer i Lessons.church-administrasjonen: bilde, direktestatus, slug, beskrivelser, om-seksjon, trailer, kategorier, filer, statistikk og hurtigbuffer."
---

# Administrere programmer

<div class="article-intro">

Programmer er toppnivå-beholderne for læreplan i Lessons.church. Et program representerer en hel læreplansserie -- for eksempel «Ark Kids» eller «Youth Foundations». Denne guiden dekker oppretting, redigering og organisering av programmer i administrasjonsområdet.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Ha administratortillatelser for Lessons.church (se [Administrasjonsoversikten](./index.md))
- Forbered et programnavn, beskrivelser og et miniatyrbilde i 16:9-format

</div>

## Opprette et program

1. Åpne **Admin**. Siden **Program Management** åpnes på **Programs**.
2. Klikk **Add Program** i sidehodet (eller **+**-ikonet øverst i kolonnen **Programs**).
3. Fyll inn skjemaet **Add Program** i høyre panel:
   - **Program Image** -- Klikk på bildeboksen, klikk **Upload**, velg et bilde, juster 16:9-utsnittet, og klikk **Update**. Det beskårne bildet lagres i 1280x720 når du lagrer programmet.
   - **Live** -- **No** holder programmet skjult for det offentlige nettstedet mens du bygger det; bytt til **Yes** for å publisere.
   - **Program Name** -- Påkrevd. Visningsnavnet (f.eks. «Ark Kids»).
   - **URL Slug** -- En URL-vennlig identifikator (f.eks. «ark-kids»). Forhåndsvisningen **Program URL** under viser den resulterende adressen. Hvis et annet program allerede bruker slugen, nevner en advarsel det; endre slugen, eller trykk **Save** igjen for å beholde den.
   - **One-Line Description** -- Den korte oppsummeringen som vises i oppføringer og på startsidens bånd.
   - **Description** -- Den fullstendige beskrivelsen som vises over studiene på programsiden. Markdown støttes.
   - **About Section** -- Informasjon om leverandøren. Den vises under **About** i sidepanelet for hver leksjon i programmet.
   - **Video Embed URL** -- En innbyggingsadresse som `https://www.youtube.com/embed/...` eller `https://player.vimeo.com/video/...`. Når den er satt, viser programsiden en knapp **Watch Trailer**.
4. Klikk **Save**.

Det nye programmet vises i kolonnen **Programs**, og når det er live og har live studier og leksjoner, på det offentlige nettstedet.

## Redigere et program

1. Klikk på programmet i kolonnen **Programs**. Skjemaet **Edit Program** åpnes i panelet.
2. Oppdater feltene du vil, og klikk **Save**, eller **Cancel** for å forkaste endringene.
3. For å fjerne programmet klikker du knappen **Delete program** (søppelbøtte) og bekrefter. Et program som fortsatt har studier eller filer, kan ikke fjernes; slett dem først.

## Organisere studier innenfor et program

Med et program valgt viser den midterste kolonnen studiene som kort med antall leksjoner. Klikk **Add Study** for å opprette et, eller klikk på et kort for å utvide leksjonene og redigere det. Se [Administrere studier](./managing-studies.md) for detaljer.

## Studiekategorier

Hvis programmet ditt har mange studier, grupper dem i **kategorier** som vises som faner på den offentlige programsiden. Klikk **Edit Categories** i toppteksten **Edit Program** for å åpne kategorisiden. Se [Studiekategorier](./study-categories.md).

## Filer på programnivå

Klikk på fanen **Files** i programmets panel for å legge ved pakker, ressurser og eksterne videoer som gjelder hele programmet -- et omfangs- og sekvensdokument, en frivillighåndbok eller en nedtellingsvideo som hver leksjon spiller av. Alle steder i programmet kan bruke dem. Se [Administrere filer og medier](./managing-files.md).

## Statistikk

Klikk ikonet **View Stats** ved siden av **Add Study** for å åpne programmets nedlastingsstatistikk. Se [Statistikk](./statistics.md).

## Tømme hurtigbufferen

Offentlige sider lagres i hurtigbufferen i opptil én time. Lagring av et program tømmer hurtigbufferen automatisk; hvis en endring fortsatt ikke vises, klikker du **Clear Cache** i sidehodet. En melding bekrefter **Cache cleared**.

:::tip
Velg et beskrivende programnavn og skriv en tydelig kort beskrivelse. Dette er det første menigheter ser når de blar gjennom læreplansbiblioteket, så en god oppsummering hjelper dem å avgjøre om programmet passer for deres behov.
:::

## Relaterte artikler

- [Studiekategorier](./study-categories.md) -- Grupper studier i faner
- [Administrere studier](./managing-studies.md) -- Legg til studier i programmet
- [Administrere filer og medier](./managing-files.md) -- Filer på programnivå
