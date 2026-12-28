---
title: "Prosjektoversikt"
description: "Kartlegg alle ChurchApps-repoer etter kategori, med rammeverk, utviklingsporter, databaser og hvordan de delte @churchapps-pakkene kobler dem sammen, i utviklerdokumentasjonen for oppsett."
---

# Prosjektoversikt

<div class="article-intro">

ChurchApps består av omtrent 20 uavhengige repoer, hver publisert under [ChurchApps GitHub-organisasjonen](https://github.com/ChurchApps). Denne siden gir en fullstendig oversikt over alle prosjekter, organisert etter kategori, med deres rammeverk, porter og relasjoner.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Installer [forutsetningene](./prerequisites.md) for prosjektkategorien du vil jobbe med

</div>

## Backend-API-er

Alle API-er er bygget med Node.js, Express og TypeScript, og distribueres til AWS Lambda med en CloudFormation-mal og et distribusjonsskript.

| Prosjekt | Formål | Utviklingsport | Database |
|---------|---------|----------|----------|
| **[Api](https://github.com/ChurchApps/Api)** | Kjerne-modulær monolitt som dekker medlemskap, oppmøte, innhold, giving, meldinger og gjøremål | 8084 | SQLite: én fil per menighet, pluss en felles katalog |
| **[LessonsApi](https://github.com/ChurchApps/LessonsApi)** | Backend for Lessons.church | 8090 | Én enkelt SQLite-database |
| **[AskApi](https://github.com/ChurchApps/AskApi)** | KI-spørringsverktøy drevet av OpenAI | -- | -- |

:::info
Kjerneprosjektet **Api** er en modulær monolitt. Hver modul (medlemskap, oppmøte, innhold, giving, meldinger, gjøremål) eier sine egne tabeller og er tilgjengelig på en underbane som `/membership` eller `/giving`. I produksjon betjener én Lambda-funksjon bak API Gateway dem alle.
:::

## Web-apper

| Prosjekt | Rammeverk | Utviklingsport | Formål |
|---------|-----------|----------|---------|
| **[B1Admin](https://github.com/ChurchApps/B1Admin)** | React 19 + Vite + MUI 7 | 3101 | Administrasjonsdashbord for menigheten |
| **[B1App](https://github.com/ChurchApps/B1App)** | Next.js 16 + React 19 + MUI 7 | 3301 | Offentlig app for kirkemedlemmer |
| **[LessonsApp](https://github.com/ChurchApps/LessonsApp)** | Next.js 16 | 3501 | Frontend for Lessons.church |
| **[B1Transfer](https://github.com/ChurchApps/B1Transfer)** | React + Vite | -- | Verktøy for import og eksport av data |
| **[BrochureSites](https://github.com/ChurchApps/BrochureSites)** | Statisk | -- | Statiske brosjyrenettsteder for menigheter |

## Mobilapper

Alle mobilapper bruker React Native med Expo.

| Prosjekt | Formål | Viktige versjoner |
|---------|--------------|--------------|
| **[B1Checkin](https://github.com/ChurchApps/B1Checkin)** | Innsjekkingskiosk-app | Expo |
| **[LessonsScreen](https://github.com/ChurchApps/LessonsScreen)** | Lekseskjerm for Android TV | Expo |
| **[FreePlay](https://github.com/ChurchApps/FreePlay)** | Avspilling av innhold (inkludert TV-OS) | Expo |
| **[FreeShowRemote](https://github.com/ChurchApps/FreeShowRemote)** | Mobil fjernkontroll for FreeShow | Expo |

## Desktop

| Prosjekt | Stack | Formål |
|---------|-------|---------|
| **[FreeShow](https://github.com/ChurchApps/FreeShow)** | Electron 37 + Svelte 3 + Vite | Presentasjons- og gudstjenestesoftware |

## Delte biblioteker

Delt kode publiseres til npm under `@churchapps`-omfanget og brukes som vanlige npm-avhengigheter av prosjektene over. Alle delte pakker ligger i ett enkelt repo -- [Packages](https://github.com/ChurchApps/Packages) -- som administreres som en Yarn-arbeidsområde og gis ut med changesets.

| Pakke | Formål | Brukes av |
|---------|---------|-----------|
| `@churchapps/helpers` | Grunnleggende verktøy og delte TypeScript-grensesnitt (DateHelper, ApiHelper, CurrencyHelper osv.) | Alle prosjekter unntatt LessonsApi |
| `@churchapps/apihelper` | Verktøy for Express-server (autentisering, grunnkontrollere, databasetilgang, AWS-integrasjoner) | Api, AskApi |
| `@churchapps/apphelper` | React-komponentbibliotek med undermoduler for innlogging, donasjoner, skjemaer, markdown og nettstedbygging | Alle web-apper |
| `@churchapps/content-providers` | Abstraksjon for tredjeparts innholdsleverandører (Lessons.church, Planning Center, Dropbox og flere) | Api, B1Admin, B1App, FreePlay |
| `@churchapps/integration-sdk` | Verktøysett for B1.church-integrasjoner: webhooks, REST-klient, OAuth | Eksterne integrasjonsutviklere |
| `@churchapps/texting` | Abstraksjon for SMS-leverandører | Api |

Se [Delte biblioteker](../shared-libraries/index.md) for oppsett av arbeidsområdet og utgivelsesarbeidsflyten.

## Prosjektrelasjoner

```
Frontend-apper             Delte biblioteker          Backend-API-er
--------------             ----------------           ------------
B1Admin      ──────┐
B1App        ──────┤       @churchapps/helpers ◄───── Api
LessonsApp   ──────┼──►    @churchapps/apphelper      AskApi
FreeShow     ──────┘
                           @churchapps/apihelper ◄────┘
```

Alle frontend-apper er avhengige av `@churchapps/helpers`. Web-apper er i tillegg avhengige av pakkene i `@churchapps/apphelper`. Api og AskApi er avhengige av både `@churchapps/helpers` og `@churchapps/apihelper`. LessonsApi bruker ingen delte pakker.

## Neste steg

- **[Miljøvariabler](./environment-variables.md)** -- Konfigurer `.env`-filene dine for å koble til API-er
- **[Lokalt oppsett av API](../api/local-setup.md)** -- Sett opp backend-API-et lokalt
