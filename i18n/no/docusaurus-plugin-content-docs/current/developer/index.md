---
title: "Utviklerdokumentasjon"
description: "Finn frem i ChurchApps utviklerdokumentasjon: lokalt oppsett, veiledninger for API og webapper, delte biblioteker, mobilbygg og utrulling for de åpne kildekodeprosjektene."
---

# Utviklerdokumentasjon

<div class="article-intro">

ChurchApps er en samling på omtrent 20 åpne kildekodeprosjekter som sammen gir en komplett plattform for kirkeadministrasjon. Prosjektene spenner over backend-API-er, webapplikasjoner, mobilapper, et skrivebordsprogram og delte biblioteker -- alt skrevet i TypeScript. Denne delen inneholder alt du trenger for å sette opp et lokalt utviklingsmiljø og begynne å bidra.

</div>

## Arkitektur i korte trekk

Prosjektene er **uavhengige repoer** (ikke et monorepo). Delt kode publiseres til npm under `@churchapps/*`-omfanget og brukes som vanlige avhengigheter. Det betyr at du kan jobbe med ett enkelt prosjekt uten å klone hele økosystemet.

Viktige kjennetegn:

- **Språk:** TypeScript gjennomgående
- **Backend:** Node.js / Express-API-er rullet ut til AWS Lambda via CloudFormation
- **Web:** React 19 (Vite og Next.js), Material-UI 7
- **Mobil:** React Native med Expo
- **Database:** SQLite, én fil per menighet pluss en felles katalog

## Hva denne delen dekker

- **[Setup](./setup/index.md)** -- Lokalt utviklingsmiljø, forutsetninger og konfigurasjon
  - [Prerequisites](./setup/prerequisites.md) -- Nødvendige verktøy og programvare
  - [Project Overview](./setup/project-overview.md) -- Alle prosjektene i oversikt
  - [Environment Variables](./setup/environment-variables.md) -- Konfigurering av `.env`-filer
- **[API](./api/index.md)** -- Kjerne-API: lokalt oppsett, databaselagring og modulstruktur
- **[Web Apps](./web-apps/index.md)** -- Kjøre B1Admin, B1App og LessonsApp lokalt
- **[Mobile Apps](./mobile/index.md)** -- Bygge B1Checkin og andre Expo-apper
- **[Shared Libraries](./shared-libraries/index.md)** -- Arbeid med Helpers, ApiHelper og AppHelper
- **[Deployment](./deployment/index.md)** -- Rulle ut API-er, webapper og mobilapper
- **[FreePlay Content Provider](./freeplay-content-provider.md)** -- Integrere leksjonsbiblioteket ditt med FreePlay

## Fellesskap og ressurser

| Ressurs | Lenke |
|----------|------|
| GitHub-organisasjon | [github.com/ChurchApps](https://github.com/ChurchApps) |
| Saksliste | [ChurchAppsSupport Issues](https://github.com/ChurchApps/ChurchAppsSupport/issues) |
| Slack-fellesskap | [Join Slack](https://join.slack.com/t/livechurchsolutions/shared_invite/zt-i88etpo5-ZZhYsQwQLVclW12DKtVflg) |

:::tip
Den raskeste måten å begynne å bidra på er å velge en webapp (som B1Admin), peke den mot de delte **demo-API-ene**, og begynne å gjøre endringer i frontend. Ingen database- eller API-oppsett kreves.
:::
