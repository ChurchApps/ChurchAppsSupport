---
title: "Lokalt oppsett av API"
description: "Sett opp ChurchApps API lokalt: klon repoet, installer avhengigheter, start utviklingsserveren med hot reload og innebygd SQLite-lagring, og last inn eksempeldata."
---

# Lokalt oppsett av API

<div class="article-intro">

Denne veiledningen viser deg hvordan du setter opp ChurchApps API for lokal utvikling. Du kloner repoet, installerer avhengighetene og starter utviklingsserveren med hot reload. API-et oppretter sin egen SQLite-database, så det er ingen databasetjener å installere.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Installer **Node.js 24+** og **Git** -- se [Forutsetninger](../setup/prerequisites.md)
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
corepack enable
yarn install
```

### 3. Start utviklingsserveren {#3-start-the-dev-server}

```bash
yarn dev
```

API-et starter med hot reload på [http://localhost:8084](http://localhost:8084). Ved første kjøring oppretter det tomme SQLite-filer og sine egne nøkler under `.storage/development`. Ingen `.env`-fil eller AWS-legitimasjon trengs.

### 4. Last inn eksempeldata (valgfritt) {#4-load-sample-data-optional}

Stopp utviklingsserveren, og kjør deretter:

```bash
yarn reset-demo
yarn dev
```

Dette oppretter tre eksempelmenigheter. Logg inn som `demo@b1.church` med passordet `password`. Dine tidligere lokale data beholdes i en mappe med tidsstempel ved siden av den nye.

:::warning
Disse kontoene er bare for lokal bruk. Eksponer aldri utviklingsserveren mot internett.
:::

### 5. Legg til valgfrie innstillinger {#5-add-optional-settings}

`yarn dev` leser ikke en `.env`-fil. For å prøve en funksjon som trenger en nøkkel (for eksempel `YOUTUBE_API_KEY`), eksporter variabelen i skallet ditt før du starter serveren. `.env.sample` lister de tilgjengelige innstillingene. Databaseinnstillinger fra et eldre oppsett, som `MEMBERSHIP_CONNECTION_STRING`, `DATABASE_URL`, eller alt som starter med `MYSQL_`, hindrer API-et i å starte, så fjern dem fra skallet ditt.

## Viktige kommandoer

| Kommando | Beskrivelse |
|---------|-------------|
| `yarn dev` | Start utviklingsserveren med hot reload (tsx watch) |
| `yarn initdb` | Opprett eller oppgrader de lokale databasefilene uten å starte serveren |
| `yarn populateDemo` | Legg til eksempeldata i en tom utviklingsmappe |
| `yarn reset-demo` | Legg de gjeldende dataene til side og start på nytt med eksempeldata |
| `yarn build` | Rydd opp, kompiler TypeScript og kopier ressurser |
| `yarn test` | Kjør tester med Node.js' innebygde testkjører (`node:test`) |
| `yarn test:sqlite` | Sjekk API-rutene mot en midlertidig server og eksempeldata |
| `yarn test:watch` | Kjør tester i watch-modus |
| `yarn test:coverage` | Kjør tester med dekningsrapport |
| `yarn lint` | Kjør ESLint med automatisk retting (ESLint er den eneste formateringsverktøyet) |

Stopp utviklingsserveren før du kjører en kommando som åpner de samme dataene. Bare én prosess kan bruke dem om gangen.

## Hente et token for kommandolinjeverktøy {#cli-token}

For å kalle det hostede API-et fra et skript eller en terminal, har Api-repoet en frittstående hjelper som logger deg inn via nettleseren og skriver ut et tilgangstoken. Den krever Node 20 eller nyere og ingen pakker.

```bash
JWT="$(node tools/churchapps-jwt.mjs groups:read)" || exit 1
printf 'Authorization: Bearer %s\n' "$JWT" | curl -fsS -H @- https://api.churchapps.org/membership/groups/my
unset JWT
```

Oppgi [omfangene](./api-keys.md#scopes) verktøyet ditt trenger, eller bruk `--full-access` for alt du kan gjøre i den kirken. Legg til `--no-browser` for å skrive ut innloggingslenken i stedet for å åpne den. Tokenet er en hemmelighet, så ikke skriv det til en logg eller en fil. For noe som kjører uten tilsyn, bruk en [API-nøkkel](./api-keys.md) i stedet.

## Utrulling

Staging-miljøet er faset ut. API-et rulles ut til demomiljøet ved hver push til `main`, og til produksjon via den manuelle arbeidsflyten **Deploy Prod**. Begge oppdaterer databasearbeiderne først når en utgivelse endrer skjemaet. Se [API Deployment](../deployment/apis.md) for detaljer.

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

- **[Database](./database.md)** -- Den felles katalogen, menighetsfiler og skjemaendringer
- **[Module Structure](./module-structure.md)** -- Hvordan kontrollere, repositorier og modeller er organisert
- **[Shared Libraries](../shared-libraries/index.md)** -- Arbeid med `@churchapps/helpers` og `@churchapps/apihelper`
