---
title: "Configurazione locale dell'API"
description: "Configura l'API ChurchApps in locale: clona il repository, installa le dipendenze, avvia il server di sviluppo con hot reload usando l'archiviazione SQLite integrata e carica dati di esempio."
---

# Configurazione locale dell'API

<div class="article-intro">

Questa guida ti accompagna nella configurazione dell'API ChurchApps per lo sviluppo locale. Clonerai il repository, installerai le sue dipendenze e avvierai il server di sviluppo con hot reload. L'API crea il proprio database SQLite, quindi non c'è alcun server di database da installare.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Installa **Node.js 24+** e **Git** -- vedi [Prerequisiti](../setup/prerequisites.md)
- Consulta il riferimento [Variabili d'ambiente](../setup/environment-variables.md) per la configurazione dell'API

</div>

## Configurazione passo passo

### 1. Clona il repository

```bash
git clone https://github.com/ChurchApps/Api.git
```

### 2. Installa le dipendenze

Il progetto usa Yarn (una protezione blocca `npm install`):

```bash
cd Api
corepack enable
yarn install
```

### 3. Avvia il server di sviluppo {#3-start-the-dev-server}

```bash
yarn dev
```

L'API si avvia con hot reload su [http://localhost:8084](http://localhost:8084). Al primo avvio crea file SQLite vuoti e le proprie chiavi in `.storage/development`. Non sono necessari un file `.env` né credenziali AWS.

### 4. Carica dati di esempio (facoltativo) {#4-load-sample-data-optional}

Arresta il server di sviluppo, quindi esegui:

```bash
yarn reset-demo
yarn dev
```

Questo crea tre chiese di esempio. Accedi come `demo@b1.church` con la password `password`. I tuoi dati locali precedenti vengono conservati in una cartella con timestamp accanto a quella nuova.

:::warning
Questi account sono solo per uso locale. Non esporre mai il server di sviluppo a internet.
:::

### 5. Aggiungi impostazioni facoltative {#5-add-optional-settings}

`yarn dev` non legge un file `.env`. Per provare una funzione che richiede una chiave (ad esempio `YOUTUBE_API_KEY`), esportala nella tua shell prima di avviare il server. `.env.sample` elenca le impostazioni disponibili. Le impostazioni del database rimaste da una configurazione precedente, come `MEMBERSHIP_CONNECTION_STRING`, `DATABASE_URL` o qualsiasi cosa che inizi con `MYSQL_`, impediscono all'API di avviarsi, quindi rimuovile dalla shell.

## Comandi principali

| Comando | Descrizione |
|---------|-------------|
| `yarn dev` | Avvia il server di sviluppo con hot reload (tsx watch) |
| `yarn initdb` | Crea o aggiorna i file del database locale senza avviare il server |
| `yarn populateDemo` | Aggiunge dati di esempio a una directory di sviluppo vuota |
| `yarn reset-demo` | Mette da parte i dati attuali e ricomincia con dati di esempio |
| `yarn build` | Pulisce, compila TypeScript e copia le risorse |
| `yarn test` | Esegue i test con il test runner integrato di Node (`node:test`) |
| `yarn test:sqlite` | Verifica le route dell'API rispetto a un server temporaneo e dati di esempio |
| `yarn test:watch` | Esegue i test in modalità watch |
| `yarn test:coverage` | Esegue i test con la copertura |
| `yarn lint` | Esegue ESLint con correzione automatica (ESLint è l'unico formattatore) |

Arresta il server di sviluppo prima di eseguire un comando che apre gli stessi dati. Un solo processo alla volta può usarli.

## Ottenere un token per gli strumenti da riga di comando {#cli-token}

Per chiamare l'API ospitata da uno script o dal terminale, il repository Api include un programma di supporto autonomo che ti fa accedere tramite il browser e stampa un token di accesso. Richiede Node 20 o successivo e nessun pacchetto.

```bash
JWT="$(node tools/churchapps-jwt.mjs groups:read)" || exit 1
printf 'Authorization: Bearer %s\n' "$JWT" | curl -fsS -H @- https://api.churchapps.org/membership/groups/my
unset JWT
```

Indica gli [ambiti](./api-keys.md#scopes) di cui il tuo strumento ha bisogno, oppure passa `--full-access` per tutto ciò che puoi fare in quella chiesa. Aggiungi `--no-browser` per stampare il link di accesso invece di aprirlo. Il token è un segreto, quindi non scriverlo in un log o in un file. Per qualcosa che viene eseguito senza supervisione, usa invece una [chiave API](./api-keys.md).

## Deployment

L'ambiente di staging è stato dismesso. L'API viene distribuita all'ambiente demo a ogni push su `main` e in produzione tramite il workflow manuale **Deploy Prod**. Entrambi aggiornano prima i worker del database quando una release modifica lo schema. Vedi [Deployment delle API](../deployment/apis.md) per i dettagli.

## Sviluppo di librerie locali

Se devi sviluppare una libreria condivisa (`@churchapps/helpers` o `@churchapps/apihelper`) insieme all'API, compilala nel workspace [Packages](https://github.com/ChurchApps/Packages) e aggiungi un portale Yarn temporaneo nell'API:

```bash
# Nel workspace Packages
yarn build

# Nella directory dell'API
yarn link ../Packages/helpers
# ... test ...
yarn unlink ../Packages/helpers && yarn install
```

Così puoi testare le modifiche alle librerie con l'API senza pubblicarle su npm. Vedi [Librerie condivise](../shared-libraries/index.md#local-development-against-a-consuming-app) per i dettagli -- e non committare mai la risoluzione del portale che il link scrive in `package.json`.

## Articoli correlati

- **[Database](./database.md)** -- La directory condivisa, i file delle chiese e le modifiche allo schema
- **[Struttura dei moduli](./module-structure.md)** -- Come sono organizzati controller, repository e modelli
- **[Librerie condivise](../shared-libraries/index.md)** -- Lavorare con `@churchapps/helpers` e `@churchapps/apihelper`
