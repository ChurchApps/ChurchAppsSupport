---
title: "Helpers"
description: "Sakop ng @churchapps/helpers package para sa mga developer: ang ibinibigay nito, aling mga app ang gumagamit nito, lokal na build setup sa Packages workspace, at ang publishing flow na nakabase sa changesets."
---

# Helpers

<div class="article-intro">

Nagbibigay ang package na `@churchapps/helpers` ng mga pangunahing utility na ginagamit ng lahat ng proyekto ng ChurchApps, frontend at backend. Hindi ito nakatali sa anumang framework at may kasamang karaniwang helper gaya ng `DateHelper`, `ApiHelper`, `CurrencyHelper`, pati na ang mga shared TypeScript interface na bumubuo sa data contract sa pagitan ng mga app at API.

</div>

<div class="prereqs">
<h4>Before You Begin</h4>

- I-install ang **Node.js** at **Git** -- tingnan ang [Prerequisites](../setup/prerequisites.md)
- Pamilyarisin ang sarili mo sa setup at release flow ng [Packages workspace](./index.md)

</div>

## Sino ang Gumagamit Nito {#who-consumes-this}

Direktang nakadepende sa package na ito ang core Api, AskApi, at bawat web frontend (B1Admin, B1App, B1Transfer, LessonsApp). Hindi nakadepende rito ang LessonsApi. Nakukuha rin ng mga frontend ang marami sa mga export nito (`ApiHelper`, `DateHelper`, `UserHelper`, at iba pang interface) na muling na-export sa pamamagitan ng [`@churchapps/apphelper`](./app-helper.md). Dineklara ng iba pang shared package ang package na ito bilang peer dependency para isang kopya lamang ang nire-resolve ng bawat app.

## Pag-set Up para sa Lokal na Development {#setup-for-local-development}

Nasa [Packages](https://github.com/ChurchApps/Packages) workspace ang package na ito, kasama ng iba pang shared library:

1. I-clone ang workspace:

   ```bash
   git clone https://github.com/ChurchApps/Packages.git
   ```

2. I-install ang mga dependency sa root ng workspace:

   ```bash
   cd Packages && yarn install
   ```

3. I-build (nagko-compile ng TypeScript sa `dist/`):

   ```bash
   yarn workspace @churchapps/helpers build
   ```

   O patakbuhin ang `yarn build` sa root para i-build ang bawat package ayon sa pagkakasunod-sunod ng dependency.

Para subukan ang mga pagbabago sa loob ng proyektong gumagamit nito, gumamit ng pansamantalang Yarn portal -- tingnan ang [Local Development Against a Consuming App](./index.md#local-development-against-a-consuming-app).

## Publishing {#publishing}

Dumadaan ang mga release sa changesets sa halip na manwal na pagtaas ng bersyon:

1. Patakbuhin ang `yarn changeset` sa root ng workspace at piliin ang `@churchapps/helpers` kasama ang angkop na uri ng bump; i-commit ang nabuong changeset file kasama ng pagbabago mo.
2. Kapag handa nang i-release, patakbuhin ang `yarn publish-all` sa root -- itinataas nito ang mga bersyon, sumusulat ng mga CHANGELOG, nagbi-build ayon sa pagkakasunod-sunod ng dependency, at nagpa-publish sa npm.

Ang mga bagong shared interface ay pumupunta sa `helpers/src/interfaces/` at muling na-export sa pamamagitan ng package barrel. Nasa package na ito rin ang element-type catalog ng website builder (`ElementTypes.ts` -- 35 uri na may kanilang answers schema), at ito ang kontratang shared ng mga renderer ng apphelper, ng mga form ng editor ng B1Admin, at ng mga prompt ng AI generation (tingnan ang [Website Builder Architecture](../architecture/website-builder.md)).

:::warning
Dahil ginagamit ang package na ito ng halos bawat proyekto ng ChurchApps, malawak ang epekto ng mga pagbabago rito. Awtomatikong itinataas ng release ng `helpers` ang `apihelper` at `apphelper` para manatiling kasalukuyan ang kanilang dependency range. Subukan gamit ang Yarn portal sa hindi bababa sa isang consuming API at isang consuming web app bago mag-publish.
:::

## Mga Kaugnay na Artikulo {#related-articles}

- **[ApiHelper](./api-helper.md)** -- Mga server-side utility na nakadepende sa package na ito
- **[AppHelper](./app-helper.md)** -- Mga React component na nakadepende sa package na ito
- **[Shared Libraries Overview](./index.md)** -- Setup ng workspace, release flow, at local-link workflow
