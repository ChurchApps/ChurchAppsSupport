---
title: "Hjelpere"
description: "Dekker @churchapps/helpers-pakken for utviklere: hva den tilbyr, hvilke apper som bruker den, lokalt bygg-oppsett i Packages-arbeidsområdet, og publiseringsflyten basert på changesets."
---

# Hjelpere

<div class="article-intro">

Pakken `@churchapps/helpers` gir grunnleggende verktøy som brukes av alle ChurchApps-prosjekter, både frontend og backend. Den er rammeuavhengig og inneholder vanlige hjelpere som `DateHelper`, `ApiHelper`, `CurrencyHelper`, samt de delte TypeScript-grensesnittene som utgjør datakontrakten mellom apper og API-er.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Installer **Node.js** og **Git** -- se [Forutsetninger](../setup/prerequisites.md)
- Gjør deg kjent med [Packages-arbeidsområdet](./index.md) og utgivelsesflyten

</div>

## Hvem som bruker den {#who-consumes-this}

Kjerne-Api, AskApi og alle web-frontendene (B1Admin, B1App, B1Transfer, LessonsApp) er avhengige av denne pakken direkte. LessonsApi er ikke det. Frontendene får også mange av eksportene (`ApiHelper`, `DateHelper`, `UserHelper` og andre grensesnitt) videreeksportert gjennom [`@churchapps/apphelper`](./app-helper.md). De andre delte pakkene deklarerer den som en peer-avhengighet, slik at hver app løser nøyaktig én kopi.

## Oppsett for lokal utvikling {#setup-for-local-development}

Denne pakken ligger i [Packages](https://github.com/ChurchApps/Packages)-arbeidsområdet sammen med de andre delte bibliotekene:

1. Klon arbeidsområdet:

   ```bash
   git clone https://github.com/ChurchApps/Packages.git
   ```

2. Installer avhengigheter i arbeidsområdets rot:

   ```bash
   cd Packages && yarn install
   ```

3. Bygg (kompilerer TypeScript til `dist/`):

   ```bash
   yarn workspace @churchapps/helpers build
   ```

   Eller kjør `yarn build` i roten for å bygge alle pakker i avhengighetsrekkefølge.

For å teste endringer i et forbrukende prosjekt, bruk en midlertidig Yarn-portal -- se [Lokal utvikling mot en forbrukende app](./index.md#local-development-against-a-consuming-app).

## Publisering {#publishing}

Utgivelser går gjennom changesets i stedet for manuelle versjonsøkninger:

1. Kjør `yarn changeset` i arbeidsområdets rot, velg `@churchapps/helpers` med riktig type økning, og commit den genererte changeset-filen sammen med endringen din.
2. Når du er klar til å publisere, kjør `yarn publish-all` i roten -- den øker versjoner, skriver CHANGELOG-er, bygger i avhengighetsrekkefølge og publiserer til npm.

Nye delte grensesnitt legges i `helpers/src/interfaces/` og re-eksporteres gjennom pakkens barrel. Nettsidebyggerens katalog over elementtyper (`ElementTypes.ts` — 35 typer med sine svarskjemaer) ligger også her; den er kontrakten som deles av apphelper-rendererne, B1Admin-redigeringsskjemaene og AI-genereringsprompter (se [Nettsidebyggerens arkitektur](../architecture/website-builder.md)).

:::warning
Siden denne pakken brukes av nesten alle ChurchApps-prosjekter, får endringer her bred effekt. En utgivelse av `helpers` øker automatisk `apihelper` og `apphelper`, slik at deres avhengighetsintervaller holder seg oppdatert. Test med en Yarn-portal i minst ett forbrukende API og én forbrukende web-app før du publiserer.
:::

## Relaterte artikler {#related-articles}

- **[ApiHelper](./api-helper.md)** -- Serverside-verktøy som avhenger av denne pakken
- **[AppHelper](./app-helper.md)** -- React-komponenter som avhenger av denne pakken
- **[Oversikt over delte biblioteker](./index.md)** -- Oppsett av arbeidsområdet, utgivelsesflyt og arbeidsflyt for lokale lenker
