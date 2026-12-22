---
title: "Database"
description: "Lær hvordan ChurchApps API lagrer data i SQLite: en felles katalogdatabase pluss én fil per menighet, hvordan filene oppgraderes, og hvordan repositories spør dem."
---

# Database

<div class="article-intro">

ChurchApps API lagrer alt i **SQLite**. En felles katalogdatabase holder kontoer og listen over menigheter, og hver menighet har sin egen databasefil. Lokal utvikling, egenhostede installasjoner, demosiden og produksjon fungerer alle slik. Det er ingen databasetjener å installere.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Installer **Node.js 24** -- se [Forutsetninger](../setup/prerequisites.md). SQLite er innebygd i Node, så ingenting annet trengs
- Sett opp API-et -- se [Lokalt API-oppsett](./local-setup.md)

</div>

:::info
Før desember 2026 brukte API-et én MySQL-database per modul. MySQL støttes ikke lenger, og innstillingene `*_CONNECTION_STRING`, `tools/migrations/` og kommandoene `yarn migrate` er fjernet.
:::

## Arkitekturoversikt

```
.storage/development/          (local development; /data in the Docker image)
├── shared.sqlite              ← accounts, church list, public routes, shared catalogs
├── churches/
│   ├── <churchId>.sqlite      ← all of one church's data
│   └── <churchId>.sqlite
└── keys/                      ← generated JWT and encryption keys
```

Inne i en menighets fil starter navnet på hver tabell med modulen:

```
<churchId>.sqlite
├── membership_people, membership_groups, …
├── attendance_visits, attendance_sessions, …
├── content_pages, content_events, …
├── giving_donations, giving_funds, …
├── messaging_messages, messaging_notifications, …
└── doing_tasks, doing_plans, …
```

### Sentrale designvalg

- **En fil per menighet** -- En menighets data ligger i en fil som er oppkalt etter menighetens ID. Hver tabell har også en `churchId`-kolonne, og filen avviser rader som tilhører en annen menighet.
- **En felles katalog** -- `shared.sqlite` holder det som må finnes før en menighet velges, eller som ikke tilhører en enkelt menighet: brukere og deres menighetskoblinger, menigheter, innlogging- og OAuth-poster, offentlige domene- og underdomeneruter, bibel- og sangkataloger, og [Content Commons](../architecture/commons.md).
- **Eksklusivt eierskap per modul** -- En moduls tabeller leses og skrives kun av modulens egen kode. Når en annen modul trenger dataene, kaller den den eiende modulens gateway i stedet for å spørre tabellene direkte -- se [Kommunikasjon på tvers av moduler](./module-structure.md#cross-module-communication).
- **Repository-mønster uten ORM** -- All datatilgang går gjennom repository-klasser som bygger typet SQL med Kysely-spørringsbyggeren.

### Slik finner en spørring filen sin {#how-a-query-reaches-its-file}

Repositories bruker det vanlige tabellnavnet (`people`, ikke `membership_people`). Modulens `getDb()` returnerer en Kysely-instans fra `KyselyPool`, som sender spørringen til enten den felles katalogen eller den gjeldende menighetens fil, og legger til modulprefikset underveis.

Repositories skriver fortsatt MySQL-lignende SQL, som API-et oversetter til SQLite før det kjøres. Kjør `yarn test:sqlite` og `yarn test` etter at du har endret en spørring, særlig en med rå SQL.

I produksjon og demo kjører API-et på AWS Lambda, og en privat arbeidertjener eier filene. Lokalt og på en egen server kjører én Node-prosess alt.

## Sett opp lokale data {#set-up-local-data}

`yarn dev` oppretter en tom database under `.storage/development` første gang den kjøres. Disse kommandoene administrerer den. Stopp utviklingsserveren først:

| Kommando | Hva den gjør |
|---------|--------------|
| `yarn initdb` | Oppretter de lokale filene, eller oppgraderer eksisterende, uten å starte serveren |
| `yarn populateDemo` | Legger til eksempeldata i en tom utviklingsmappe |
| `yarn reset-demo` | Legger de gjeldende dataene til side og starter på nytt med ferske eksempeldata |

`yarn reset-demo` sletter ingenting. Den gir den gamle mappen nytt navn til `.storage/development.previous-<timestamp>`.

:::warning
Hold hele mappen samlet, inkludert nøklene. Bare én API-prosess kan åpne den om gangen.
:::

## Skjemaendringer {#schema-changes}

Det finnes ingen migreringskommando å kjøre. API-et oppdaterer filene selv:

- Den felles katalogen oppgraderes når API-et starter.
- En menighets fil oppgraderes før API-et betjener den menigheten.

Hver oppgradering kjøres i en transaksjon og registreres i filen, og API-et lagrer en kopi av menighetens fil først. Hvis en oppgradering mislykkes, forblir de opprinnelige dataene på plass.

Hvor en endring skal gjøres, avhenger av tabellen:

| Endring | Fil i Api-repoet |
|--------|------|
| Tabeller i en menighets fil | Legg til en oppføring i `schemaMigrations` i `deploy/church-store/lifecycle.cjs` |
| Tabeller i den felles katalogen | Legg til et trinn i `tools/shared-trial/schema.mjs` |
| TypeScript-typer | Modulens `src/modules/<module>/db/DatabaseTypes.ts` |

Rediger aldri et trinn, eller et grunnoppsett, som allerede er utgitt. Les [Utgi en skjemaendring for menighet](https://github.com/ChurchApps/Api/blob/main/deploy/church-store/MIGRATIONS.md) før du skriver en. Den dekker oppføringsformatet, tester, og hvordan du trygt gir nytt navn til eller konverterer en kolonne.

## Datatilgangsmønster

Repositories bygger spørringer med Kysely-spørringsbyggeren mot modulens typede databaseskjema, hentet gjennom modulens `getDb()`-funksjon. En typisk repository-metode ser slik ut:

```typescript
public async loadAll(churchId: string) {
  return getDb().selectFrom("people").selectAll()
    .where("churchId", "=", churchId)
    .execute();
}
```

Repositories hentes via `RepoManager`:

```typescript
const repos = await RepoManager.getRepos<Repos>("membership");
const people = await repos.person.loadAll(churchId);
```

:::warning
Inkluder alltid `churchId` i spørringene dine for å opprettholde multi-tenant-isolasjon. Aldri spør på tvers av tenanter med mindre du har en spesifikk, autorisert grunn til å gjøre det.
:::

## Referanser på tvers av moduler

Det finnes ingen fremmednøkler eller SQL-joins på tvers av modulgrenser, selv om en menighets moduler deler en fil. En oppføring som relaterer seg til en annen moduls data, lagrer den oppføringens id -- for eksempel har en gave i giving-modulen `personId` til en person i membership-modulen -- og all sammensetning på tvers av moduler skjer i applikasjonskoden.

Denne begrensningen er det som gjør modulgrensene reelle: hvert moduls skjema kan endres uten å løse opp delte tabeller eller spørringer på tvers av moduler.

## Relaterte artikler

- **[Modulstruktur](./module-structure.md)** -- Hvordan kontrollere og repositories er organisert innenfor hver modul
- **[Lokalt API-oppsett](./local-setup.md)** -- Full trinnvis oppsettsveiledning
- **[Selvhosting med Docker](../deployment/docker.md#data-backups-and-file-storage)** -- Sikkerhetskopiering og gjenoppretting av filene på din egen server
