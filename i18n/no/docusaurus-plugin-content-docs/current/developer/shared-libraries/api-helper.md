---
title: "ApiHelper"
description: "Referanse for @churchapps/apihelper-pakken som brukes av ChurchApps Express-API-ene i Packages-arbeidsområdet, som dekker lokal bygging, testing med en Yarn-portal og publisering med changesets."
---

# ApiHelper

<div class="article-intro">

`@churchapps/apihelper`-pakken gir serverside-verktøy for ChurchApps Express.js-API-er. Den inneholder basiskontrollerklassen, JWT-autentisering, databaseverktøy og AWS-integrasjoner.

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
- **Databaseverktøy** -- `DB.query` / `DB.queryOne` og klassen `Pool` for MySQL-tilkoblingshåndtering, pluss `MySqlHelper` og `DBCreator` for oppsett av skjema. Api lagrer dataene sine i SQLite og bruker ikke disse. Fra 2.0.0 er `mysql2` en valgfri peer-avhengighet: en app som bruker `Pool`, `DB` eller `DBCreator` må legge `mysql2` til i sine egne avhengigheter, ellers kaster `Pool.initPool()` en feil som sier det
- **AWS-integrasjoner** -- `AwsHelper` for S3-fillagring og lesing fra SSM Parameter Store
- **E-post** -- `EmailHelper` som støtter SES- og SMTP-transporter
- **Innlasting av konfigurasjon** -- `EnvironmentBase` leser tilkoblingsstrenger og hemmeligheter fra miljøvariabler eller Parameter Store
- **Logging** -- `LoggingHelper` skriver én JSON-linje per melding til stdout. På Lambda går linjene til funksjonens egen CloudWatch-loggruppe; før 2.0.0 gikk de til en egen `<appName>_<appEnv>`-gruppe
- **Diverse** -- `EncryptionHelper`, `FileStorageHelper`, `BasePermissions`, `SlugHelper`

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
Kjerne-Api og AskApi er avhengige av denne pakken (AskApi er fortsatt på en eldre 0.x-versjon). LessonsApi bruker den ikke lenger og beholder sine egne små hjelpere i `src/shared/` og `src/http/`. Når du gjør endringer, test mot kjerne-Api lokalt før du publiserer.
:::

## Relaterte artikler

- **[Helpers](./helpers.md)** -- Grunnpakken med verktøy som denne pakken avhenger av
- **[Modulstruktur](../api/module-structure.md)** -- Hvordan kontrollere og autentiseringsmellomvare brukes i API-moduler
- **[Lokalt API-oppsett](../api/local-setup.md)** -- Oppsett av API-et for lokal utvikling
