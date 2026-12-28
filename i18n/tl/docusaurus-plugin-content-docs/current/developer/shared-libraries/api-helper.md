---
title: "ApiHelper"
description: "Sanggunian sa @churchapps/apihelper package na ginagamit ng mga ChurchApps Express API sa Packages workspace, na sumasaklaw sa lokal na build, pagsubok gamit ang Yarn portal, at changeset publishing."
---

# ApiHelper

<div class="article-intro">

Ang package na `@churchapps/apihelper` ay nagbibigay ng mga utility sa panig ng server para sa mga ChurchApps Express.js API. Kasama rito ang base controller class, JWT authentication, mga database utility, at mga integrasyon sa AWS.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- I-install ang **Node.js** at **Git** -- tingnan ang [Prerequisites](../setup/prerequisites.md)
- Pamilyarisin ang sarili mo sa setup ng [Packages workspace](./index.md) at sa release flow nito
- Nakadepende ang package na ito sa [`@churchapps/helpers`](./helpers.md) (bilang peer dependency) at ini-re-export ito

</div>

## Ano ang Nilalaman

- **CustomBaseController** -- base class para sa mga API controller, nakabatay sa `inversify-express-utils`
- **Auth** -- JWT authentication sa pamamagitan ng `CustomAuthProvider`, `AuthenticatedUser`, at `Principal`
- **Mga database utility** -- `DB.query` / `DB.queryOne` at ang klaseng `Pool` para sa pamamahala ng koneksyon sa MySQL, pati na ang `MySqlHelper` at `DBCreator` para sa setup ng schema. Gumagamit ng SQLite ang Api para sa datos nito at hindi ito ginagamit. Simula 2.0.0, opsyonal na peer dependency ang `mysql2`: ang app na gumagamit ng `Pool`, `DB`, o `DBCreator` ay dapat idagdag ang `mysql2` sa sarili nitong dependencies, kung hindi ay magkakaroon ng error ang `Pool.initPool()` na nagsasabi nito
- **Mga integrasyon sa AWS** -- `AwsHelper` para sa S3 file storage at pagbasa ng SSM Parameter Store
- **Email** -- `EmailHelper` na sumusuporta sa SES at SMTP transport
- **Pag-load ng config** -- binabasa ng `EnvironmentBase` ang mga connection string at secret mula sa mga environment variable o Parameter Store
- **Logging** -- Nagsusulat ang `LoggingHelper` ng isang linya ng JSON bawat mensahe sa stdout. Sa Lambda, napupunta ang mga linya sa sariling CloudWatch log group ng function; bago ang 2.0.0, napupunta ang mga ito sa hiwalay na `<appName>_<appEnv>` group
- **Iba pa** -- `EncryptionHelper`, `FileStorageHelper`, `BasePermissions`, `SlugHelper`

## Setup para sa Lokal na Development

Nasa [Packages](https://github.com/ChurchApps/Packages) workspace ang package na ito, kasama ng iba pang shared library:

1. I-clone ang workspace:

   ```bash
   git clone https://github.com/ChurchApps/Packages.git
   ```

2. I-install ang mga dependency sa root ng workspace:

   ```bash
   cd Packages && yarn install
   ```

3. Mag-build (kino-compile ang TypeScript sa `dist/`):

   ```bash
   yarn workspace @churchapps/apihelper build
   ```

   O patakbuhin ang `yarn build` sa root para i-build ang bawat package ayon sa pagkakasunod ng dependency.

Para subukan ang mga pagbabago sa loob ng isang API na gumagamit nito, gumamit ng pansamantalang Yarn portal -- tingnan ang [Local Development Against a Consuming App](./index.md#local-development-against-a-consuming-app).

## Pag-publish

Dumadaan ang mga release sa changesets: patakbuhin ang `yarn changeset` sa root ng workspace para sa bawat pagbabago, at pagkatapos ay `yarn publish-all` kapag handa na ang release. Tingnan ang [Shared Libraries Overview](./index.md#releasing-with-changesets) para sa buong flow.

:::info
Ang core Api at AskApi ay nakadepende sa package na ito (nasa mas lumang 0.x version pa ang AskApi). Hindi na ito ginagamit ng LessonsApi at nagpapanatili ito ng sarili nitong maliliit na helper sa `src/shared/` at `src/http/`. Kapag gumagawa ng pagbabago, subukan ito laban sa core Api nang lokal bago i-publish.
:::

## Mga Kaugnay na Artikulo

- **[Helpers](./helpers.md)** -- ang base utility package na kinadedependehan ng package na ito
- **[Module Structure](../api/module-structure.md)** -- kung paano ginagamit ang mga controller at auth middleware sa mga API module
- **[Local API Setup](../api/local-setup.md)** -- pag-set up ng API para sa lokal na development
