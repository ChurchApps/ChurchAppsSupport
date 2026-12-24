---
title: "Content Commons — delt ressursbibliotek og moderering"
description: "Hvordan brukerinnsendte sanger, leksjoner og maler går gjennom den felles modereringskøen i B1 Admins Server Admin, fra innsending til publisering."
---

# Content Commons — delt ressursbibliotek og moderering

Brukerinnsendt innhold som deles på tvers av produkter (WorshipCommons-sanger, Lessons.church-leksjoner, FreeShow-maler, B1-nettstedsmaler), går gjennom én felles modereringskø i stedet for en egen gjennomgangsprosess per produkt. Denne siden dekker livssyklusen for innsending og godkjenning, den delte datamodellen for ressurser, og hvor moderering ligger.

## Ressursstammen

To tabeller bærer alle commons-elementer, uavhengig av produkt:

- **`assets`** — den offentlige identitetsraden. `status`: `pending` | `published` | `unpublished` | `removed`. Typespesifikke data (sangdetaljer, forfattere) ligger i satellitttabeller som er koblet via `assetId`.
- **`assetFiles`** — hver fil som er knyttet til en ressurs (lyd, bilder, dokumenter). Den erstatter de eldre `path`- og kommaseparerte `files`-kolonnene i de enkelte innholdstabellene.
- **`submissions`** — modereringsenheten. Livssyklus: `draft → pending → approved | rejected | withdrawn`. En innsending kan være en helt ny ressurs, eller en redigering av en eksisterende publisert ressurs (av den opprinnelige forfatteren eller en tredjepart).

Når en innsending godkjennes, kjører en produktspesifikk **publiseringskrok** (`Api/src/modules/commons/helpers/publishHooks/`, f.eks. `song.ts`) som utvider innsendingen til produktets egne poster.

## Innsendingsflyt

`CommonsSubmissionController` (`Api/src/modules/commons/`) er sluttbrukerens API: opprett et utkast, forhåndssign og legg ved filer, send inn til vurdering, eller trekk tilbake. De faktiske klientene er eksterne produsentsider (WorshipCommons-nettstedet, Lessons.church, FreeShow, B1-nettstedets malgalleri) — ikke B1Admin.

## Kirkevendt bruk

Utover moderering leser B1Admin også direkte fra commons-stammen. Søket «Add Song» under Serving → Songs dekker alle publiserte WorshipCommons-sanger sammen med den eksisterende eksterne sangdatabasen, og viser hver med et tillitsmerke (Sunday-ready-sanger har bestått lyttesjekken nedenfor) og et lisensmerke. Når man velger en sang, kopieres akkordarket inn i den nye arrangementen, og den nye `SongDetail` kobles tilbake til kilden via `songDetailLinks`. Dette er den ene veien der en enkelt kirkes B1Admin berører commons-data direkte, i stedet for gjennom de interne Server Admin-verktøyene for ansatte. Se støttedokumentasjonens seksjon [Gratis sanger fra WorshipCommons](/docs/b1-admin/serving/songs#free-songs-from-worshipcommons) for den kirkevendte beskrivelsen.

## Modereringskø

Køen ligger i **B1Admin → Server Admin → Commons** (`B1Admin/src/serverAdmin/components/CommonsTab.tsx`), og er låst bak tillatelsen `Permissions.server.admin` — den samme som også låser Churches/Impersonate/Jobs på den siden. Dette er et internt verktøy for ChurchApps-ansatte, ikke noe enkeltkirker ser.

Tre undervinduer:

- **Queue** — hver ventende innsending på tvers av alle produkter, som kan filtreres etter produkt og ressurstype. Hver rad viser et merke for ny ressurs, redigering av forfatter eller redigering av tredjepart, innsenderens godkjenningshistorikk, en oppsummering av felt- og filforskjeller, og alder (flagget etter 72 timer). **Review** åpner en skuff med feltvise forskjeller, filforhåndsvisninger og en innebygd skrivebeskyttet produktforhåndsvisning. Approve/Reject støtter tastatursnarveier (j/k for å navigere, a/r for å handle).
- **Reports** — opphavsrett- og policy-/kvalitetsrapporter på publiserte ressurser, delt i to køer pluss en historikk over løste saker. En ansatt tar en rapport, og løser den deretter med en resolusjon (upheld/dismissed/duplicate) og en handling (none/unpublish/remove).
- **Assets** — en søkbar oversikt over publisert innhold med handlinger per ressurs: fremhev, avpubliser eller publiser igjen, eller fjern (årsak: copyright/policy). For sanger er en **listen gate** (lyttesjekk) her hvordan en sang blir Sunday-ready: ansatte merker den én gang etter at de har lyttet gjennom hver publisert toneart og bekreftet at notene, akkordene og lysbildene er til stede.

Hvert endepunkt under `/commons/admin/*` (`CommonsAdminController.ts`) sjekker server-admin-tillatelsen på nytt, uavhengig av de andre.

:::info
Denne utformingen har bevisst én enkelt kø: WorshipCommons' egne `/admin`-modereringsgrensesnitt ble avviklet til fordel for å sende alle produkters innsendinger gjennom B1Admins Server Admin-verktøy.
:::

## Omfang

Api (commons-modulen), B1Admin (Server Admin), og de eksterne produsentsidene: WorshipCommons, Lessons.church, FreeShow og B1-nettstedsbyggerens maler.
