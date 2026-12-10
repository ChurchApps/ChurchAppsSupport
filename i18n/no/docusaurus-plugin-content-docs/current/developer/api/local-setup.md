---
title: "Lokalt oppsett av API"
description: "Sett opp ChurchApps API lokalt: klon repoet, konfigurer seks MySQL-moduldatabaser, initialiser skjemaet, og start utviklingsserveren med hot reload."
---

# Lokalt oppsett av API

<div class="article-intro">

Denne veiledningen viser deg hvordan du setter opp ChurchApps API for lokal utvikling. Du kloner repoet, konfigurerer databasetilkoblingene, initialiserer skjemaet og starter utviklingsserveren med hot reload.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Installer **Node.js 24+**, **Git** og **MySQL 8.0+** -- se [Prerequisites](../setup/prerequisites.md)
- Opprett en MySQL-bruker med rettigheter til å lage databaser
- Gå gjennom referansen [Environment Variables](../setup/environment-variables.md) for konfigurasjon av API

</div>

## Trinn for trinn

### 1. Klon repoet

```bash
git clone https://github.com/ChurchApps/Api.git
```

### 2. Installer avhengigheter

Prosjektet bruker Yarn (en vakt blokkerer `npm install`):

```bash
cd Api
yarn install
```

### 3. Konfigurer miljøvariabler

```bash
cp .env.sample .env
```

Åpne `.env` og konfigurer MySQL-tilkoblingsstrengene dine. Hver modul trenger sin egen databasetilkobling i følgende format:

```
mysql://root:password@localhost:3306/dbname
```

Du trenger tilkoblingsstrenger for alle seks moduldatabasene (membership, attendance, content, giving, messaging, doing).

### 4. Initialiser databasene

```bash
npm run initdb
```

Dette oppretter alle seks databasene og tabellene deres automatisk.

:::tip
Du kan initialisere databasen for én enkelt modul med `npm run initdb -- --module=membership` (eller `attendance`, `content`, `giving`, `messaging`, `doing`).
:::

### 5. Start utviklingsserveren

```bash
npm run dev
```

API-et starter med hot reload på [http://localhost:8084](http://localhost:8084).

## Viktige kommandoer

| Kommando | Beskrivelse |
|---------|-------------|
| `npm run dev` | Start utviklingsserveren med hot reload (tsx watch) |
| `npm run build` | Rydd opp, kompiler TypeScript og kopier ressurser |
| `npm run test` | Kjør tester med Node.js' innebygde testkjører (`node:test`) |
| `npm run test:watch` | Kjør tester i watch-modus |
| `npm run test:coverage` | Kjør tester med dekningsrapport |
| `npm run lint` | Kjør ESLint med automatisk retting (ESLint er den eneste formateringsverktøyet) |

## Utrulling

Staging-miljøet er faset ut. API-et rulles ut til demomiljøet ved hver push til `main`, og til produksjon via den manuelle arbeidsflyten **Deploy Prod**, som også kjører ventende databasemigreringer. Se [API Deployment](../deployment/apis.md) for detaljer.

## Lokal utvikling av biblioteker

Hvis du må utvikle et delt bibliotek (`@churchapps/helpers` eller `@churchapps/apihelper`) sammen med API-et, bygg det i [Packages](https://github.com/ChurchApps/Packages)-arbeidsområdet og legg til en midlertidig Yarn-portal i API-et:

```bash
# I Packages-arbeidsområdet
yarn build

# I API-katalogen
yarn link ../Packages/helpers
# ... test ...
yarn unlink ../Packages/helpers && yarn install
```

Dette lar deg teste endringer i biblioteket mot API-et uten å publisere til npm. Se [Shared Libraries](../shared-libraries/index.md#local-development-against-a-consuming-app) for detaljer -- og commit aldri portalløsningen som lenken skriver inn i `package.json`.

## Relaterte artikler

- **[Database](./database.md)** -- Forståelse av arkitekturen med én database per modul
- **[Module Structure](./module-structure.md)** -- Hvordan kontrollere, repositorier og modeller er organisert
- **[Shared Libraries](../shared-libraries/index.md)** -- Arbeid med `@churchapps/helpers` og `@churchapps/apihelper`
