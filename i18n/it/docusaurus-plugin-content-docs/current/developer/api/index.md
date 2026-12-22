---
title: "API"
description: "Spiega il design a monolite modulare dell'API di ChurchApps, i suoi sei moduli dati, lo stack tecnologico, le porte e le funzioni Lambda, con link alle guide su configurazione, database, autenticazione e endpoint per gli sviluppatori."
---

# API

<div class="article-intro">

L'API ChurchApps è un **monolite modulare** -- una singola base di codice che serve sei moduli dati, ciascuno con le proprie tabelle. Questa architettura offre i vantaggi organizzativi dei microservizi (confini chiari, proprietà separata dei dati) con la semplicità operativa di un'unica distribuzione.

</div>

## Moduli

| Modulo | Scopo |
|--------|---------|
| **Membership** | Persone, gruppi, famiglie, permessi |
| **Attendance** | Servizi, sessioni, registrazioni di check-in |
| **Content** | Pagine, sezioni, elementi, streaming |
| **Giving** | Donazioni, fondi, elaborazione dei pagamenti |
| **Messaging** | Conversazioni, notifiche, email |
| **Doing** | Attività, piani, assegnazioni |

## Stack tecnologico

- **Runtime:** Node.js 24.x con TypeScript (moduli ES)
- **Framework:** Express
- **Dependency Injection:** Inversify (routing basato su decoratori)
- **Database:** SQLite -- un file per chiesa, più un database di directory condiviso (vedi [Database](./database.md))
- **Autenticazione:** autenticazione basata su JWT tramite `CustomAuthProvider`
- **Distribuzione:** AWS Lambda tramite un template CloudFormation (`deploy/template.json`)

## Porte

| Protocollo | Porta | Descrizione |
|----------|------|-------------|
| HTTP | `8084` | API REST principale |
| WebSocket | `8084` | Connessioni socket in tempo reale, sulla stessa porta di HTTP |

## Funzioni Lambda

Quando viene distribuita su AWS, l'API viene eseguita come nove funzioni Lambda:

- **`web`** -- Gestisce tutte le richieste HTTP
- **`mcpAuthorizer`** -- Verifica il token sulle richieste a `/mcp`
- **`socket`** -- Gestisce le connessioni WebSocket
- **`timer15Min`** -- Viene eseguita ogni 30 minuti per le email di notifica (il nome è storico)
- **`timerMidnight`** -- Viene eseguita ogni giorno per le email di riepilogo e le attività di manutenzione
- **`timerScheduledTasks`** -- Viene eseguita ogni giorno per le automazioni in scadenza e l'elaborazione dei flussi di lavoro in ritardo
- **`timerWebhooks`** -- Viene eseguita ogni minuto per consegnare i webhook in uscita in coda
- **`migrate`** -- Conferma che la directory SQLite è configurata
- **`sesFeedback`** -- Gestisce le notifiche di rimbalzo e di reclamo delle email

## Librerie condivise

L'API dipende da due pacchetti condivisi di ChurchApps:

- **[`@churchapps/helpers`](../shared-libraries/helpers.md)** -- Utility di base (DateHelper, ApiHelper, ecc.)
- **[`@churchapps/apihelper`](../shared-libraries/api-helper.md)** -- Utility del server Express, incluse autenticazione, helper per il database e integrazioni AWS

:::info
L'API usa i moduli ES (`"type": "module"` in `package.json`). Assicurati che le tue importazioni usino la sintassi dei moduli ES.
:::

## In questa sezione

- **[Configurazione locale](./local-setup.md)** -- Clona, configura ed esegui l'API in locale
- **[Database](./database.md)** -- La directory condivisa, un file per chiesa, modifiche allo schema e pattern di accesso ai dati
- **[Struttura dei moduli](./module-structure.md)** -- Controller, repository, modelli e autenticazione
- **[Chiavi API](./api-keys.md)** -- Token di accesso personali per script e connettori
- **[App collegate (OAuth)](./connected-apps.md)** -- Flusso OAuth multi-tenant per app di terze parti
- **[Webhook](./webhooks.md)** -- Invia notifiche di eventi a sistemi esterni
- **[Server MCP](./mcp.md)** -- Endpoint Model Context Protocol che espone l'API agli assistenti IA
- **[Campi personalizzati delle persone](./custom-fields.md)** -- Definizioni dei campi, valori di ciascuna persona, e filtraggio di persone ed elenchi in base a essi
- **[Riferimento degli endpoint](./endpoints/index.md)** -- Documentazione completa dell'API REST per tutti i moduli
