---
title: "Documentazione per sviluppatori"
description: "Orientati nella documentazione per sviluppatori di ChurchApps: configurazione locale, guide per API e app web, librerie condivise, build mobile e deployment dei progetti open source."
---

# Documentazione per sviluppatori

<div class="article-intro">

ChurchApps è una raccolta di circa 20 progetti open source che insieme forniscono una piattaforma completa per la gestione della chiesa. I progetti abbracciano API backend, applicazioni web, app mobili, un'applicazione desktop e librerie condivise, tutti scritti in TypeScript. Questa sezione contiene tutto ciò che ti serve per configurare un ambiente di sviluppo locale e iniziare a contribuire.

</div>

## Panoramica dell'architettura

I progetti sono **repository indipendenti** (non un monorepo). Il codice condiviso viene pubblicato su npm nello scope `@churchapps/*` e usato come normale dipendenza. Questo significa che puoi lavorare su un singolo progetto senza clonare l'intero ecosistema.

Caratteristiche principali:

- **Linguaggio:** TypeScript in tutto il progetto
- **Backend:** API Node.js / Express distribuite su AWS Lambda tramite CloudFormation
- **Web:** React 19 (Vite e Next.js), Material-UI 7
- **Mobile:** React Native con Expo
- **Database:** SQLite, un file per chiesa più una directory condivisa

## Cosa copre questa sezione

- **[Configurazione](./setup/index.md)** -- Ambiente di sviluppo locale, prerequisiti e configurazione
  - [Prerequisiti](./setup/prerequisites.md) -- Strumenti e software richiesti
  - [Panoramica del progetto](./setup/project-overview.md) -- Tutti i progetti in sintesi
  - [Variabili d'ambiente](./setup/environment-variables.md) -- Configurazione dei file `.env`
- **[API](./api/index.md)** -- Configurazione locale dell'API principale, archiviazione del database e struttura dei moduli
- **[App web](./web-apps/index.md)** -- Esecuzione in locale di B1Admin, B1App e LessonsApp
- **[App mobili](./mobile/index.md)** -- Build di B1Checkin e di altre app Expo
- **[Librerie condivise](./shared-libraries/index.md)** -- Lavorare con Helpers, ApiHelper e AppHelper
- **[Deployment](./deployment/index.md)** -- Distribuzione di API, app web e app mobili
- **[Provider di contenuti FreePlay](./freeplay-content-provider.md)** -- Integrare la tua libreria di lezioni con FreePlay

## Community e risorse

| Risorsa | Link |
|----------|------|
| Organizzazione GitHub | [github.com/ChurchApps](https://github.com/ChurchApps) |
| Tracker dei problemi | [Issue di ChurchAppsSupport](https://github.com/ChurchApps/ChurchAppsSupport/issues) |
| Community Slack | [Unisciti a Slack](https://join.slack.com/t/livechurchsolutions/shared_invite/zt-i88etpo5-ZZhYsQwQLVclW12DKtVflg) |

:::tip
Il modo più rapido per iniziare a contribuire è scegliere un'app web (come B1Admin), collegarla alle **API demo** condivise e iniziare a fare modifiche al frontend. Non serve alcuna configurazione di database o API.
:::
