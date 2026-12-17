---
title: "Database"
description: "Scopri come l'API ChurchApps archivia i dati in SQLite: un database di directory condiviso più un file per chiesa, come vengono aggiornati i file e come i repository li interrogano."
---

# Database

<div class="article-intro">

L'API ChurchApps archivia tutto in **SQLite**. Un database di directory condiviso contiene gli account e l'elenco delle chiese, e ogni chiesa ha un proprio file di database. Lo sviluppo locale, le installazioni self-hosted, il sito demo e la produzione funzionano tutti in questo modo. Non c'è alcun server di database da installare.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Installa **Node.js 24** -- vedi [Prerequisiti](../setup/prerequisites.md). SQLite è integrato in Node, quindi non serve altro
- Configura l'API -- vedi [Configurazione locale dell'API](./local-setup.md)

</div>

:::info
Prima di dicembre 2026 l'API usava un database MySQL per modulo. MySQL non è più supportato, e le impostazioni `*_CONNECTION_STRING`, `tools/migrations/` e i comandi `yarn migrate` sono stati eliminati.
:::

## Panoramica dell'architettura

```
.storage/development/          (local development; /data in the Docker image)
├── shared.sqlite              ← accounts, church list, public routes, shared catalogs
├── churches/
│   ├── <churchId>.sqlite      ← all of one church's data
│   └── <churchId>.sqlite
└── keys/                      ← generated JWT and encryption keys
```

All'interno del file di una chiesa, il nome di ogni tabella inizia con il proprio modulo:

```
<churchId>.sqlite
├── membership_people, membership_groups, …
├── attendance_visits, attendance_sessions, …
├── content_pages, content_events, …
├── giving_donations, giving_funds, …
├── messaging_messages, messaging_notifications, …
└── doing_tasks, doing_plans, …
```

### Decisioni chiave di progettazione

- **Un file per chiesa** -- I dati di una chiesa si trovano in un file denominato con l'ID della chiesa. Ogni tabella ha anche una colonna `churchId`, e il file rifiuta le righe che appartengono a un'altra chiesa.
- **Una directory condivisa** -- `shared.sqlite` contiene ciò che deve essere trovato prima di scegliere una chiesa, o che non appartiene a una singola chiesa: utenti e relativi collegamenti alle chiese, chiese, record di accesso e OAuth, route di domini pubblici e sottodomini, cataloghi di Bibbia e canti, e i [Content Commons](../architecture/commons.md).
- **Proprietà esclusiva per modulo** -- Le tabelle di un modulo vengono lette e scritte solo dal codice di quel modulo. Quando un altro modulo ha bisogno di quei dati, chiama il gateway del modulo proprietario invece di interrogare direttamente le tabelle -- vedi [Comunicazione tra moduli](./module-structure.md#cross-module-communication).
- **Pattern repository senza ORM** -- Tutti gli accessi ai dati passano attraverso classi repository che costruiscono SQL tipizzato con il query builder Kysely.

### Come una query raggiunge il suo file {#how-a-query-reaches-its-file}

I repository usano il nome semplice della tabella (`people`, non `membership_people`). Il metodo `getDb()` del modulo restituisce un'istanza Kysely da `KyselyPool`, che invia la query alla directory condivisa o al file della chiesa corrente e aggiunge per strada il prefisso del modulo.

I repository scrivono ancora SQL in stile MySQL, che l'API traduce in SQLite prima di eseguirlo. Esegui `yarn test:sqlite` e `yarn test` dopo aver modificato una query, soprattutto una con SQL grezzo.

In produzione e nel demo, l'API gira su AWS Lambda e un server worker privato possiede i file. In locale e su un server self-hosted, un unico processo Node fa tutto.

## Configurare i dati locali {#set-up-local-data}

`yarn dev` crea un database vuoto in `.storage/development` la prima volta che viene eseguito. Questi comandi lo gestiscono. Prima arresta il server di sviluppo:

| Comando | Cosa fa |
|---------|--------------|
| `yarn initdb` | Crea i file locali, o li aggiorna, senza avviare il server |
| `yarn populateDemo` | Aggiunge dati di esempio a una directory di sviluppo vuota |
| `yarn reset-demo` | Mette da parte i dati attuali e ricomincia con dati di esempio nuovi |

`yarn reset-demo` non elimina nulla. Rinomina la vecchia cartella in `.storage/development.previous-<timestamp>`.

:::warning
Tieni insieme l'intera cartella, comprese le sue chiavi. Solo un processo API alla volta può aprirla.
:::

## Modifiche allo schema {#schema-changes}

Non esiste alcun comando di migrazione da eseguire. L'API aggiorna i file da sola:

- La directory condivisa viene aggiornata all'avvio dell'API.
- Il file di una chiesa viene aggiornato prima che l'API serva quella chiesa.

Ogni aggiornamento viene eseguito in una transazione e registrato nel file, e l'API salva prima una copia del file della chiesa. Se un aggiornamento fallisce, i dati originali restano al loro posto.

Dove va una modifica dipende dalla tabella:

| Modifica | File nel repository Api |
|--------|------|
| Tabelle nel file di una chiesa | Aggiungi una voce a `schemaMigrations` in `deploy/church-store/lifecycle.cjs` |
| Tabelle nella directory condivisa | Aggiungi un passo in `tools/shared-trial/schema.mjs` |
| Tipi TypeScript | Il file `src/modules/<module>/db/DatabaseTypes.ts` del modulo |

Non modificare mai un passo, né un layout di base, che sia già stato rilasciato. Leggi [Rilascio di una modifica di schema per una chiesa](https://github.com/ChurchApps/Api/blob/main/deploy/church-store/MIGRATIONS.md) prima di scriverne una. Il documento copre il formato delle voci, i test e come rinominare o convertire una colonna in sicurezza.

## Modello di accesso ai dati

I repository costruiscono query con il query builder Kysely a fronte dello schema tipizzato del database del modulo, ottenuto tramite la funzione `getDb()` del modulo. Un tipico metodo repository si presenta così:

```typescript
public async loadAll(churchId: string) {
  return getDb().selectFrom("people").selectAll()
    .where("churchId", "=", churchId)
    .execute();
}
```

I repository vengono ottenuti tramite `RepoManager`:

```typescript
const repos = await RepoManager.getRepos<Repos>("membership");
const people = await repos.person.loadAll(churchId);
```

:::warning
Includi sempre `churchId` nelle tue query per mantenere l'isolamento multi-tenant. Non interrogare mai tra tenant diversi a meno che tu non abbia una ragione specifica e autorizzata per farlo.
:::

## Riferimenti tra moduli

Non ci sono chiavi esterne né join SQL tra i confini dei moduli, anche se i moduli di una chiesa condividono lo stesso file. Un record che si riferisce ai dati di un altro modulo memorizza l'id di quel record -- ad esempio, una donazione nel modulo giving porta il `personId` di una persona nel modulo membership -- e qualsiasi composizione tra moduli avviene nel codice dell'applicazione.

Questo vincolo è ciò che rende reali i confini dei moduli: lo schema di ciascun modulo può cambiare senza dover districare tabelle condivise o query tra moduli.

## Articoli correlati

- **[Struttura dei moduli](./module-structure.md)** -- Come sono organizzati controller e repository all'interno di ogni modulo
- **[Configurazione API locale](./local-setup.md)** -- Guida completa passo passo alla configurazione
- **[Self-Hosting con Docker](../deployment/docker.md#data-backups-and-file-storage)** -- Backup e ripristino dei file sul tuo server
