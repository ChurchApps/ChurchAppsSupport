---
title: "Distribuzione delle API"
description: "Distribuisci l'API ChurchApps su AWS Lambda con CloudFormation, coprendo i flussi di lavoro demo e prod, l'anteprima dei change set, i rollback, gli aggiornamenti dello schema del database e la configurazione SSM."
---

# Distribuzione delle API

<div class="article-intro">

Le API di ChurchApps vengono distribuite come funzioni AWS Lambda da un template CloudFormation e uno script di distribuzione nel repository Api (`deploy/template.json` e `deploy/deploy.mjs`). Questa pagina copre i flussi di distribuzione, le anteprime e i rollback, le modifiche all'infrastruttura e la configurazione per gli ambienti demo e produzione.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Configura l'API in locale -- vedi [Configurazione locale dell'API](../api/local-setup.md)
- Ti serve il permesso di eseguire i flussi di lavoro **Deploy Demo**, **Deploy Prod** e **Rollback Prod** nel repository Api. Le credenziali di distribuzione si trovano nei segreti di GitHub Actions del repository

</div>

## Come viene eseguita una distribuzione

L'Api viene distribuita solo da GitHub Actions: **Deploy Demo** viene eseguito a ogni push su `main`, e **Deploy Prod** viene avviato manualmente (workflow dispatch). Non esiste un ambiente di staging, e non c'è più uno script `deploy-demo` o `deploy-prod` da eseguire dalla tua macchina.

Ogni flusso di lavoro:

1. Verifica se la release modifica lo schema del database o il codice di archiviazione, e se lo fa aggiorna prima i worker SQLite (vedi [Aggiornamenti dello schema del database](#database-migrations)).
2. Compila il codice (`yarn build`) e il layer Lambda delle dipendenze di runtime (`yarn build-layer`).
3. Esegue `node deploy/deploy.mjs deploy --stage <demo|Prod>`. Questo aggiorna lo stack CloudFormation `api-<Stage>` da `deploy/template.json` tramite un change set. Il Serverless Framework e `serverless.yml` non vengono più usati.
4. Verifica che ogni funzione sia in esecuzione e che l'API risulti in salute.

Il change set viene stampato e controllato prima di essere eseguito. Qualsiasi cosa diversa dagli aggiornamenti del codice e della configurazione Lambda (e dalla consueta rotazione della versione Lambda, della versione del layer e della distribuzione di API Gateway) interrompe il job prima che cambi qualcosa. Dopo l'aggiornamento, lo script confronta la configurazione in esecuzione di ogni funzione con il template.

- **Anteprima** - Esegui il flusso di lavoro manualmente con `plan` selezionato, da qualsiasi branch. Crea, stampa ed elimina il change set e mostra in che cosa le funzioni in esecuzione differiscono dalla build. Non cambia nulla.
- **Rollback** - Ogni distribuzione registra `recorded release <id>`, e le ultime 10 release per ambiente vengono conservate. Per la produzione, esegui **Rollback Prod** (`releases_back`, predefinito 1, oppure un `release_id` esatto; seleziona `plan` per l'anteprima). Per la demo, esegui **Deploy Demo** con `rollback_release` impostato. Un rollback ridistribuisce il template, il codice e il layer di quella release.
- **Pacchetto senza AWS** - `yarn deploy-package` compila e scrive gli zip, il template e `.deploy/resolved-template.json` (ogni valore dell'ambiente compilato, i valori SSM mostrati come `<ssm:/path>`) senza toccare AWS.

## Modificare l'infrastruttura

Per aggiungere una funzione, un timer, una rotta REST o un'impostazione SSM, modifica direttamente `deploy/template.json`, copiando un blocco esistente. Il `README.md` dell'Api elenca le risorse che ogni tipo di modifica richiede.

Poiché il controllo del change set blocca tutto ciò che è nuovo, prova la modifica eseguendo il flusso di lavoro dell'ambiente con `plan` selezionato dal tuo branch. Il piano elenca le nuove risorse. Dopo il merge, distribuisci con `allow_changes` impostato esattamente su quelle voci, separate da virgole, nel formato `[Add|Modify|Remove:]<ResourceType>:<LogicalId>` (per esempio `Add:AWS::Lambda::Function:FooLambdaFunction,Add:AWS::Logs::LogGroup:FooLogGroup`). Passano solo le modifiche elencate, e una voce che non corrisponde a nulla fa fallire l'esecuzione. Demo si distribuisce al merge, quindi la prima distribuzione demo di una modifica del genere si ferma al controllo senza cambiare nulla: riesegui **Deploy Demo** manualmente da `main` con `allow_changes`, poi **Deploy Prod** nello stesso modo.

## Aggiornamenti dello schema del database {#database-migrations}

Gli ambienti di produzione e demo conservano i propri dati in file SQLite su server worker privati (vedi [Database](../api/database.md)). I worker aggiornano i file da soli, quindi un deploy non ha un passaggio di migrazione separato da eseguire:

- Il workflow di deploy confronta il codice di archiviazione con l'ultima release verificata. Se è cambiato, il workflow aggiorna e verifica i worker prima di distribuire l'API. Le altre release lasciano i worker invariati.
- **Deploy Prod** distribuisce una modifica dell'archiviazione solo dopo che lo stesso commit è stato distribuito con successo sul demo.
- Il file di una chiesa riceve qualsiasi aggiornamento richiesto prima che l'API serva quella chiesa.

**Rollback Prod** ripristina solo il codice Lambda. I file aggiornati restano aggiornati, quindi scrivi modifiche allo schema con cui la versione precedente dell'API può ancora funzionare. Eseguire un workflow con `plan` selezionato non tocca mai l'archiviazione.

Per le operazioni gestite come backup, controlli e ripristino, vedi [Operazioni SQLite gestite](https://github.com/ChurchApps/Api/blob/main/deploy/sqlite/README.md) nel repository Api.

## Cosa viene creato

Ogni distribuzione dell'API crea o aggiorna le seguenti funzioni AWS Lambda:

| Funzione | Scopo |
|----------|---------|
| `web` | Gestore delle richieste HTTP tramite API Gateway |
| `mcpAuthorizer` | Verifica preliminare del token per le richieste `/mcp` |
| `socket` | Gestore delle connessioni WebSocket |
| `timer15Min` | Notifiche email individuali, ogni 30 minuti (il nome è storico) |
| `timerMidnight` | Riepiloghi giornalieri via email |
| `timerScheduledTasks` | Attività pianificate giornaliere |
| `timerWebhooks` | Consegne dei webhook e invii pianificati, ogni minuto |
| `migrate` | Conferma che la directory SQLite è configurata. Non modifica più lo schema |
| `sesFeedback` | Notifiche di rimbalzo e reclamo di SES tramite SNS |

## Configurazione dell'ambiente

Negli ambienti distribuiti, la configurazione proviene da **AWS SSM Parameter Store** invece che dai file `.env`. Lo script di distribuzione legge i valori SSM elencati in `Metadata.SsmParameters` in `deploy/template.json` (percorsi come `/demo/...` e `/prod/...`) e li passa alle funzioni come variabili d'ambiente tramite parametri dello stack NoEcho, quindi non vengono mai stampati. Poiché i valori vengono letti al momento della distribuzione, ridistribuisci (oppure fai un rollback, che li rilegge da capo) dopo aver modificato uno di essi.

:::warning
Non committare mai credenziali di produzione nel repository. Tutta la configurazione sensibile deve essere conservata in AWS SSM Parameter Store e letta a runtime.
:::

:::tip
Ogni merge su `main` distribuisce prima nell'ambiente demo. Verifica la tua modifica lì (per esempio su [demo.b1.church](https://demo.b1.church)) prima di eseguire Deploy Prod.
:::

## Articoli correlati

- **[Configurazione locale dell'API](../api/local-setup.md)** -- Configurazione dell'API per lo sviluppo
- **[Struttura dei moduli](../api/module-structure.md)** -- Comprendere l'architettura delle funzioni Lambda
- **[Distribuzione dell'app web](./web-apps.md)** -- Distribuzione delle applicazioni frontend
