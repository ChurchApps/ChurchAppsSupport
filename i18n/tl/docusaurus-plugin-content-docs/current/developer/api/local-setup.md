---
title: "Lokal na Setup ng API"
description: "I-set up ang ChurchApps API nang lokal: i-clone ang repo, i-install ang mga dependency, simulan ang hot-reload dev server na may built-in na SQLite storage, at mag-load ng sample data."
---

# Lokal na Setup ng API

<div class="article-intro">

Gagabayan ka ng gabay na ito sa pag-set up ng ChurchApps API para sa lokal na development. I-clone mo ang repository, i-install ang mga dependency nito, at simulan ang dev server na may hot reload. Gumagawa ang API ng sarili nitong SQLite database, kaya walang database server na kailangang i-install.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- I-install ang **Node.js 24+** at **Git** -- tingnan ang [Prerequisites](../setup/prerequisites.md)
- Suriin ang sanggunian ng [Environment Variables](../setup/environment-variables.md) para sa configuration ng API

</div>

## Hakbang-Hakbang na Setup

### 1. I-clone ang repository

```bash
git clone https://github.com/ChurchApps/Api.git
```

### 2. I-install ang mga dependency

Gumagamit ang proyekto ng Yarn (hinaharangan ng isang guard ang `npm install`):

```bash
cd Api
corepack enable
yarn install
```

### 3. Simulan ang dev server {#3-start-the-dev-server}

```bash
yarn dev
```

Nagsisimula ang API na may hot reload sa [http://localhost:8084](http://localhost:8084). Sa unang pagtakbo, gumagawa ito ng walang lamang SQLite file at sarili nitong key sa ilalim ng `.storage/development`. Hindi kailangan ang `.env` file o AWS credentials.

### 4. Mag-load ng sample data (opsyonal) {#4-load-sample-data-optional}

Ihinto ang dev server, saka patakbuhin:

```bash
yarn reset-demo
yarn dev
```

Gumagawa ito ng tatlong sample na simbahan. Mag-sign in gamit ang `demo@b1.church` at password na `password`. Nakatabi ang dati mong lokal na datos sa folder na may timestamp sa tabi ng bago.

:::warning
Para sa lokal na paggamit lamang ang mga account na ito. Huwag kailanman ilantad ang development server sa internet.
:::

### 5. Magdagdag ng opsyonal na setting {#5-add-optional-settings}

Hindi nagbabasa ng `.env` file ang `yarn dev`. Para subukan ang feature na nangangailangan ng key (halimbawa `YOUTUBE_API_KEY`), i-export ang variable sa shell mo bago simulan ang server. Nakalista sa `.env.sample` ang mga available na setting. Ang mga database setting na natira mula sa mas lumang setup, gaya ng `MEMBERSHIP_CONNECTION_STRING`, `DATABASE_URL`, o anumang nagsisimula sa `MYSQL_`, ay pumipigil sa pagsisimula ng API, kaya alisin ang mga ito sa shell mo.

## Mga Pangunahing Command

| Command | Paglalarawan |
|---------|-------------|
| `yarn dev` | Simulan ang dev server na may hot reload (tsx watch) |
| `yarn initdb` | Gumawa o mag-upgrade ng mga lokal na database file nang hindi sinisimulan ang server |
| `yarn populateDemo` | Magdagdag ng sample data sa walang lamang development directory |
| `yarn reset-demo` | Itabi ang kasalukuyang datos at magsimulang muli gamit ang sample data |
| `yarn build` | Linisin, i-compile ang TypeScript, at kopyahin ang mga asset |
| `yarn test` | Patakbuhin ang mga test gamit ang built-in na Node test runner (`node:test`) |
| `yarn test:sqlite` | Suriin ang mga API route laban sa pansamantalang server at sample data |
| `yarn test:watch` | Patakbuhin ang mga test sa watch mode |
| `yarn test:coverage` | Patakbuhin ang mga test kasama ang coverage |
| `yarn lint` | Patakbuhin ang ESLint na may auto-fix (ang ESLint ang tanging formatter) |

Ihinto ang dev server bago patakbuhin ang command na magbubukas ng parehong datos. Isang process lamang ang maaaring gumamit nito sa isang pagkakataon.

## Pagkuha ng Token para sa mga Command-Line Tool {#cli-token}

Para tawagin ang hosted API mula sa script o terminal, may standalone helper ang Api repo na nagsa-sign in sa pamamagitan ng browser at naglalabas ng access token. Kailangan nito ang Node 20 o mas bago at walang kailangang package.

```bash
JWT="$(node tools/churchapps-jwt.mjs groups:read)" || exit 1
printf 'Authorization: Bearer %s\n' "$JWT" | curl -fsS -H @- https://api.churchapps.org/membership/groups/my
unset JWT
```

Pangalanan ang [mga scope](./api-keys.md#scopes) na kailangan ng tool mo, o ipasa ang `--full-access` para sa lahat ng magagawa mo sa simbahang iyon. Idagdag ang `--no-browser` para i-print ang sign-in link sa halip na buksan ito. Sikreto ang token, kaya huwag itong isulat sa log o file. Para sa tumatakbong walang nagbabantay, gumamit ng [API key](./api-keys.md) sa halip.

## Deployment

Itinigil na ang staging environment. Dine-deploy ang Api sa demo environment sa bawat push sa `main`, at sa production sa pamamagitan ng manual na **Deploy Prod** workflow. Parehong ina-update muna ng dalawa ang database worker kapag may release na nagbago ng schema. Tingnan ang [API Deployment](../deployment/apis.md) para sa mga detalye.

## Lokal na Development ng Library

Kung kailangan mong i-develop ang isang shared library (`@churchapps/helpers` o `@churchapps/apihelper`) kasabay ng API, i-build ito sa [Packages](https://github.com/ChurchApps/Packages) workspace at magdagdag ng pansamantalang Yarn portal sa API:

```bash
# Sa Packages workspace
yarn build

# Sa API directory
yarn link ../Packages/helpers
# ... test ...
yarn unlink ../Packages/helpers && yarn install
```

Hinahayaan ka nitong subukan ang mga pagbabago sa library laban sa API nang hindi nila kailangang i-publish sa npm. Tingnan ang [Shared Libraries](../shared-libraries/index.md#local-development-against-a-consuming-app) para sa mga detalye — at huwag kailanman i-commit ang portal resolution na isinusulat ng link sa `package.json`.

## Mga Kaugnay na Artikulo

- **[Database](./database.md)** -- Ang shared directory, mga file ng simbahan, at mga pagbabago sa schema
- **[Module Structure](./module-structure.md)** -- Paano nakaayos ang mga controller, repository, at model
- **[Shared Libraries](../shared-libraries/index.md)** -- Pagtatrabaho sa `@churchapps/helpers` at `@churchapps/apihelper`
