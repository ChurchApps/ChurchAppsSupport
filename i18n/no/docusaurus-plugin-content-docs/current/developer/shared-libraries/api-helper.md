---
title: "ApiHelper"
description: "Referanse for @churchapps/apihelper-pakken som brukes av alle ChurchApps Express-API-er i Packages-arbeidsområdet, som dekker lokal bygging, testing med en Yarn-portal og publisering med changesets."
---

# ApiHelper

<div class="article-intro">

`@churchapps/apihelper`-pakken gir serverside-verktøy for alle ChurchApps Express.js-API-er. Den inneholder basiskontrollerklassen, JWT-autentisering, databaseverktøy og AWS-integrasjoner som hvert API-prosjekt er avhengig av.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Installer **Node.js** og **Git** -- se [Forutsetninger](../setup/prerequisites.md)
- Gjør deg kjent med [Packages-arbeidsområdet](./index.md) og utgivelsesflyten
- Denne pakken avhenger av [`@churchapps/helpers`](./helpers.md) (som peer-avhengighet) og re-eksporterer den

</div>

## Hva som er inkludert

- **CustomBaseController** -- basisklasse for API-kontrollere, bygget på `inversify-express-utils`
- **Autentisering** -- JWT-autentisering via `CustomAuthProvider`, `AuthenticatedUser` og `Principal`
- **Databaseverktøy** -- `DB.query` / `DB.queryOne` og klassen `Pool` for MySQL-tilkoblingshåndtering, pluss `MySqlHelper` og `DBCreator` for oppsett av skjema. Api og LessonsApi lagrer dataene sine i SQLite og bruker ikke disse lenger
- **AWS-integrasjoner** -- `AwsHelper` for S3-fillagring og lesing fra SSM Parameter Store
- **E-post** -- `EmailHelper` som støtter SES- og SMTP-transporter
- **Innlasting av konfigurasjon** -- `EnvironmentBase` leser tilkoblingsstrenger og hemmeligheter fra miljøvariabler eller Parameter Store
- **Diverse** -- `EncryptionHelper`, `FileStorageHelper`, `LoggingHelper`, `BasePermissions`, `SlugHelper`

## Oppsett for lokal utvikling

Denne pakken ligger i [Packages](https://github.com/ChurchApps/Packages)-arbeidsområdet sammen med de andre delte bibliotekene:

1. Klon arbeidsområdet:

   ```bash
   git clone https://github.com/ChurchApps/Packages.git
   ```

2. Installer avhengigheter i rotmappen for arbeidsområdet:

   ```bash
   cd Packages && yarn install
   ```

3. Bygg (kompilerer TypeScript til `dist/`):

   ```bash
   yarn workspace @churchapps/apihelper build
   ```

   Eller kjør `yarn build` i roten for å bygge alle pakker i avhengighetsrekkefølge.

For å teste endringer i et API som bruker pakken, bruk en midlertidig Yarn-portal -- se [Lokal utvikling mot en konsumerende app](./index.md#local-development-against-a-consuming-app).

## Publisering

Utgivelser går gjennom changesets: kjør `yarn changeset` i roten av arbeidsområdet med hver endring, og kjør deretter `yarn publish-all` når du er klar til å publisere. Se [Oversikt over delte biblioteker](./index.md#releasing-with-changesets) for hele flyten.

:::info
Denne pakken er en avhengighet for alle ChurchApps-API-er -- kjerne-Api, AskApi og LessonsApi. Når du gjør endringer, test mot et API lokalt før du publiserer.
:::

## Relaterte artikler

- **[Helpers](./helpers.md)** -- Grunnpakken med verktøy som denne pakken avhenger av
- **[Modulstruktur](../api/module-structure.md)** -- Hvordan kontrollere og autentiseringsmellomvare brukes i API-moduler
- **[Lokalt API-oppsett](../api/local-setup.md)** -- Oppsett av API-et for lokal utvikling
