---
title: "ApiHelper"
description: "Riferimento per il pacchetto @churchapps/apihelper usato dalle API Express di ChurchApps nel workspace Packages, che copre build locale, test con un Yarn portal e pubblicazione con changeset."
---

# ApiHelper

<div class="article-intro">

Il pacchetto `@churchapps/apihelper` fornisce utilità lato server per le API Express.js di ChurchApps. Include la classe base dei controller, l'autenticazione JWT, le utilità per il database e le integrazioni AWS.

</div>

<div class="prereqs">
<h4>Prima di Iniziare</h4>

- Installa **Node.js** e **Git** -- vedi [Prerequisiti](../setup/prerequisites.md)
- Familiarizza con la configurazione e il flusso di rilascio del [workspace Packages](./index.md)
- Questo pacchetto dipende da [`@churchapps/helpers`](./helpers.md) (come dipendenza peer) e lo ri-esporta

</div>

## Cosa Include

- **CustomBaseController** -- classe base per i controller delle API, costruita su `inversify-express-utils`
- **Auth** -- autenticazione JWT tramite `CustomAuthProvider`, `AuthenticatedUser` e `Principal`
- **Utilità per il database** -- `DB.query` / `DB.queryOne` e la classe `Pool` per la gestione delle connessioni MySQL, più `MySqlHelper` e `DBCreator` per la configurazione dello schema. Api memorizza i dati in SQLite e non usa questi strumenti. Dalla versione 2.0.0, `mysql2` è una dipendenza peer opzionale: un'app che usa `Pool`, `DB` o `DBCreator` deve aggiungere `mysql2` alle proprie dipendenze, altrimenti `Pool.initPool()` genera un errore che lo indica
- **Integrazioni AWS** -- `AwsHelper` per l'archiviazione di file su S3 e la lettura da SSM Parameter Store
- **Email** -- `EmailHelper` che supporta i trasporti SES e SMTP
- **Caricamento della configurazione** -- `EnvironmentBase` legge le stringhe di connessione e i segreti dalle variabili d'ambiente o da Parameter Store
- **Logging** -- `LoggingHelper` scrive una riga JSON per messaggio su stdout. Su Lambda le righe vanno nel gruppo di log CloudWatch della funzione; prima della 2.0.0 andavano in un gruppo separato `<appName>_<appEnv>`
- **Varie** -- `EncryptionHelper`, `FileStorageHelper`, `BasePermissions`, `SlugHelper`

## Configurazione per lo Sviluppo Locale

Questo pacchetto si trova nel workspace [Packages](https://github.com/ChurchApps/Packages), insieme alle altre librerie condivise:

1. Clona il workspace:

   ```bash
   git clone https://github.com/ChurchApps/Packages.git
   ```

2. Installa le dipendenze alla radice del workspace:

   ```bash
   cd Packages && yarn install
   ```

3. Compila (traduce il TypeScript in `dist/`):

   ```bash
   yarn workspace @churchapps/apihelper build
   ```

   Oppure esegui `yarn build` alla radice per compilare ogni pacchetto nell'ordine delle dipendenze.

Per testare le modifiche all'interno di un'API che le utilizza, usa uno Yarn portal temporaneo -- vedi [Sviluppo Locale con un'App Consumer](./index.md#local-development-against-a-consuming-app).

## Pubblicazione

I rilasci passano attraverso i changeset: esegui `yarn changeset` alla radice del workspace per ogni modifica, poi `yarn publish-all` quando sei pronto a rilasciare. Per il flusso completo vedi la [Panoramica delle Librerie Condivise](./index.md#releasing-with-changesets).

:::info
L'Api principale e AskApi dipendono da questo pacchetto (AskApi è ancora su una versione 0.x più vecchia). LessonsApi non lo usa più e mantiene i propri piccoli helper in `src/shared/` e `src/http/`. Quando apporti modifiche, testale con l'Api principale in locale prima di pubblicare.
:::

## Articoli Correlati

- **[Helpers](./helpers.md)** -- Il pacchetto di utilità di base da cui dipende questo pacchetto
- **[Struttura del Modulo](../api/module-structure.md)** -- Come vengono usati controller e middleware di autenticazione nei moduli API
- **[Configurazione Locale dell'API](../api/local-setup.md)** -- Configurazione dell'API per lo sviluppo locale
