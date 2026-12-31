---
title: "Riferimento Endpoint"
description: "Trova ogni endpoint dell'API ChurchApps per modulo, con metodo, percorso, autenticazione e permessi, e le convenzioni per batch ed errori."
---

# Riferimento Endpoint

<div class="article-intro">

Questa sezione documenta tutti gli endpoint REST esposti dall'API di ChurchApps. Ogni pagina del modulo elenca ogni route con il metodo HTTP, il percorso, i requisiti di autenticazione e i permessi necessari.

</div>

## URL di Base

| Ambiente | URL |
|----------|-----|
| Sviluppo locale | `http://localhost:8084` |
| Produzione | `https://api.churchapps.org` |

L'[API Lessons](./lessons.md) è un servizio separato con un proprio URL di base (`https://api.lessons.church`); accetta lo stesso JWT.

## Convenzioni delle Richieste

- **Content-Type:** Tutti i body di richiesta e risposta usano `application/json`
- **Multi-tenant:** Ogni richiesta autenticata è delimitata a un `churchId` estratto dal token JWT -- non passi `churchId` nell'URL
- **Salvataggi batch:** La maggior parte degli endpoint `POST` accetta un **array di oggetti**. L'API inserirà nuovi record (senza campo `id`) e aggiornerà quelli esistenti (con campo `id`) in una singola chiamata
- **ID:** Gli ID delle entità sono stringhe di 11 caratteri generate dall'API (lettere, cifre, `-` e `_`). Ometta `id` per creare un record; lo invii per aggiornarne uno

### Esempio: Salvataggio Batch

```json
POST /membership/people
Authorization: Bearer <token>

[
  { "firstName": "Jane", "lastName": "Doe" },
  { "id": "abc-123", "firstName": "John", "lastName": "Smith" }
]
```

Il primo oggetto viene creato (nuovo); il secondo viene aggiornato (ha `id`).

## Formato della Risposta

Le risposte di successo restituiscono JSON -- un singolo oggetto o un array. Le risposte di errore usano codici di stato HTTP standard:

| Codice | Significato |
|--------|-------------|
| `200` | Successo |
| `400` | Richiesta non valida (errori di validazione) |
| `401` | Non autorizzato (token mancante/non valido o permessi insufficienti) |
| `404` | Non trovato |
| `500` | Errore del server |

Gli errori di validazione restituiscono:

```json
{
  "errors": [
    { "msg": "enter a valid email address", "param": "email", "location": "body" }
  ]
}
```

## Come Leggere le Tabelle degli Endpoint

Ogni pagina del modulo organizza gli endpoint per controller. Le tabelle usano queste colonne:

| Colonna | Descrizione |
|---------|-------------|
| **Metodo** | Metodo HTTP (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) |
| **Percorso** | Percorso della route relativo al percorso base del controller |
| **Auth** | **JWT** = richiede un bearer token nell'header `Authorization` (un JWT di accesso, un access token OAuth o una [chiave API](../api-keys.md)), **Pubblico** = nessuna autenticazione richiesta, **Internal** = route tra server protetta da una chiave condivisa invece che da un token utente |
| **Permesso** | Permesso richiesto (es. `People.Edit`). `—` significa qualsiasi utente autenticato |
| **Descrizione** | Cosa fa l'endpoint |

La maggior parte delle risorse segue la stessa struttura a quattro route: `GET /` (elenca tutti), `GET /:id` (ottiene per ID), `POST /` (crea o aggiorna, in batch) e `DELETE /:id` (elimina). Ogni route è dichiarata nel proprio controller, quindi il permesso può variare da una risorsa all'altra; le pagine dei moduli elencano ogni route con il controllo che applica.

## Modulo Reporting

Il modulo Reporting funziona diversamente dagli altri moduli. Invece di risorse supportate da database, carica le definizioni dei report dai file JSON distribuiti con l'API ed esegue le loro query SQL parametrizzate.

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| GET | `/reporting/reports/:keyName` | JWT | — | Carica una definizione di report (nome visualizzato, parametri, query, output) in base al nome chiave. `keyName` può contenere solo lettere, cifre, `_` e `-` (altrimenti 400). 404 quando nessun report ha quella chiave |
| GET | `/reporting/reports/:keyName/run` | JWT | Set by the report | Esegue un report e restituisce `{ displayName, description, outputs, table }`, dove `table` contiene le righe del risultato. 401 quando il chiamante non ha il permesso del report, 404 quando nessun report ha quella chiave |
| GET | `/reporting/reports/groupAttendanceDownload/run` | JWT | Attendance.View | Esegue il download delle presenze ai gruppi. Stessa forma di risposta, ma `table` contiene una riga per membro del gruppo o partecipante registrato al gruppo (`displayName`, `groupName`, `personId`, `groupId`) con una colonna `present` / `absent` per ogni sessione datata (un nome di sessione ripetuto riceve il suffisso ` #2`) |

I parametri del report vengono passati come valori nella query string (es. `?startDate=2024-01-01&endDate=2024-12-31`); un parametro omesso viene inviato alla query come stringa vuota. Il parametro `churchId` viene iniettato automaticamente dal token JWT.

### Report disponibili

| Nome chiave | Report | Permesso | Parametri query |
|-------------|--------|----------|-----------------|
| `activeChurches` | Chiese attive | Server.Admin | `startDate`, `appName` |
| `anniversaries` | Anniversari per mese | People.View | `month`, `groupId` |
| `attendanceTrend` | Andamento delle presenze | Attendance.View | `campusId`, `serviceId`, `serviceTimeId`, `groupId`, `groupIds`, `startDate`, `endDate` |
| `birthdays` | Compleanni per mese | People.View | `month`, `groupId` |
| `dailyGroupAttendance` | Presenze ai gruppi per giorno | Attendance.View | `campusId`, `serviceId`, `serviceTime`, `groupId` |
| `donationDashboardWeekly` | Cruscotto donazioni, settimanale | Donations.ViewSummary | `startDate`, `endDate`, `fundId` |
| `donationDashboardMonthly` | Cruscotto donazioni, mensile | Donations.ViewSummary | `startDate`, `endDate`, `fundId` |
| `donationDashboardQuarterly` | Cruscotto donazioni, trimestrale | Donations.ViewSummary | `startDate`, `endDate`, `fundId` |
| `donationSummary` | Riepilogo donazioni | Donations.ViewSummary | `startDate`, `endDate` |
| `groupAttendance` | Presenze ai gruppi | Attendance.View | `campusId`, `serviceId`, `startDate`, `endDate`, `peopleIds` |
| `groupAttendanceDownload` | Download presenze ai gruppi | Attendance.View | `campusId`, `serviceId`, `startDate`, `endDate`, `groupIds`, `peopleIds` |
| `headcountTrend` | Andamento dei conteggi presenze | Attendance.View | `campusId`, `serviceId`, `serviceTimeId`, `groupId` |
| `lapsedGivers` | Donatori inattivi | Donations.View | `prevStart`, `prevEnd`, `currStart`, `currEnd` |
| `scorecard` | Scheda di valutazione | Server.Admin | — |
| `usageTrends` | Tendenze di utilizzo (non più usata da B1 Admin) | Server.Admin | — |

## Endpoint della Piattaforma

Queste route non fanno parte dei prefissi dei moduli. Descrivono il servizio stesso e supportano il server MCP.

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| GET | `/` | Public | — | Descrittore del servizio: `{ name, version, description, modules }` |
| GET | `/modules` | Public | — | Elenco dei moduli: `{ modules: [{ name, prefix, status }], total, timestamp }` |
| GET | `/health` | Public | — | Controllo di funzionamento: `{ status, timestamp, environment, node, modules }` |
| GET | `/health/environment` | Public | — | `{ environment, stage, timestamp }` |
| GET | `/health/database-connections` | Public | — | Indica se la configurazione del database di ogni modulo è caricata: `{ status, timestamp, environment, summary: { total, loaded, missing }, modules: { loaded, missing }, connections }`. `status` è `healthy` con un 200, oppure `degraded` con un 503 quando un modulo non ha la propria configurazione |
| POST | `/mcp` | JWT | Caller's own permissions and scopes | Endpoint del [server MCP](../mcp.md) (risposte JSON, senza stato di sessione). Il bearer token può essere un JWT o una chiave API `cak_`. Senza un token valido restituisce 401 con un header `WWW-Authenticate` che punta ai metadati della risorsa protetta indicati qui sotto |
| GET | `/.well-known/oauth-protected-resource` | Public | — | Metadati OAuth della risorsa protetta per il server MCP: `{ resource, authorization_servers, scopes_supported, bearer_methods_supported, resource_name }` |
| GET | `/.well-known/oauth-protected-resource/mcp` | Public | — | Lo stesso documento di sopra, all'URL con il suffisso del percorso che i client MCP provano per primo |
| GET | `/.well-known/oauth-authorization-server` | Public | — | Metadati del server di autorizzazione OAuth: issuer, endpoint di autorizzazione, token e registrazione, ambiti supportati, tipi di grant e metodo PKCE. Vedi [Scoperta OAuth](../mcp.md#oauth-discovery) |
| GET | `/favicon.ico` | Public | — | L'icona di ChurchApps, memorizzata nella cache per un giorno. Le schermate di connessione MCP mostrano accanto ai suoi strumenti la favicon dell'host |

## Indice dei Moduli

| Modulo | Percorso Base | Descrizione |
|--------|---------------|-------------|
| [Autenticazione](./authentication.md) | `/membership/users`, `/membership/oauth`, `/membership/apiKeys` | Login, codici di accesso, single sign-on, accesso a due fattori, OAuth, chiavi API, permessi |
| [Membership](./membership.md) | `/membership/*` | Persone, nuclei familiari, gruppi, liste, campi personalizzati, ruoli, moduli, impostazioni, domini, webhook, registri di audit |
| [Attendance](./attendance.md) | `/attendance/*` | Servizi, orari di servizio, sessioni, visite, check-in e check-out, conteggi presenze, modelli di etichette |
| [Content](./content.md) | `/content/*` | Pagine, sermoni, eventi, iscrizioni, prenotazione di sale e risorse, file, gallerie, archiviazione, Bibbia, streaming |
| [Giving](./giving.md) | `/giving/*` | Donazioni, fondi, campagne e impegni, gateway di pagamento, abbonamenti |
| [Messaging](./messaging.md) | `/messaging/*` | Conversazioni, notifiche, promemoria, web push, SMS, modelli email, dispositivi |
| [Doing](./doing.md) | `/doing/*` | Piani, assegnazioni, attività, flussi di lavoro, schermi di segnaletica |
| [Commons](./commons.md) | `/commons/*` | Brani e asset di WorshipCommons, invii, segnalazioni, moderazione |
| [Lessons API](./lessons.md) | Servizio separato | Programmi, studi, lezioni, feed delle venue, playlist, aule, pianificazioni |

Le route di reporting e della piattaforma sono elencate in questa pagina, sopra.
