---
title: "Endpoint di messaggistica"
description: "Riferimento per gli endpoint API di messaggistica di ChurchApps: conversazioni, regole di accesso alle note, notifiche, promemoria, web push, SMS, modelli email e dispositivi."
---

# Endpoint di messaggistica

<div class="article-intro">

Il modulo Messaging gestisce conversazioni in tempo reale, messaggi di chat, notifiche push (mobile e web push nel browser), promemoria programmati, invio di SMS/email, connessioni WebSocket, messaggi privati, registrazione dei dispositivi e provider di messaggistica. Fornisce il livello di comunicazione usato da tutte le applicazioni ChurchApps, sia per la chat delle dirette streaming sia per le notifiche asincrone.

</div>

**Percorso base:** `/messaging`

## Conversazioni {#conversations}

Percorso base: `/messaging/conversations`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|------|------|------------|-------------|
| GET | `/timeline/ids?ids=` | JWT | — | Carica le conversazioni per ID separati da virgola, con primo e ultimo messaggio |
| GET | `/messages/:contentType/:contentId` | JWT | — | Carica le conversazioni di un contenuto con messaggi paginati (`?page=&limit=`) |
| GET | `/posts` | JWT | — | Ottiene le conversazioni di tipo post dei gruppi dell'utente corrente. Le discussioni di messaggi privati non sono mai incluse |
| GET | `/posts/group/:groupId` | JWT | — | Ottiene le conversazioni di tipo post di un gruppo specifico |
| GET | `/notes/feed?section=&limit=&before=` | JWT | — | Le note più recenti di tutti i record per la pagina Note di B1 Admin. `section` è `people`, `groups`, `events` o `workflows` (altrimenti 400); `limit` vale 25 di default (massimo 100); `before` è il cursore della pagina precedente. Ogni nota passa comunque la regola del proprio tipo (permesso People Edit / note riservate, leader del gruppo, visualizzatori dell'evento, visualizzatori della scheda del flusso di lavoro), quindi i chiamanti vedono solo le note che potrebbero aprire. Il testo della nota è troncato a 300 caratteri |
| GET | `/eventRequests/counts?eventIds=` | JWT | — | Numero di messaggi nelle discussioni sulle richieste di evento: una riga `{ eventId, postCount }` per ogni richiesta che ha una conversazione. Fino a 200 ID di evento separati da virgola. Lo staff del calendario (Content Edit o Calendars Admin) riceve ogni ID; chiunque altro solo le richieste che ha fatto |
| GET | `/current/:churchId/:contentType/:contentId` | Public | — | Ottiene o crea la conversazione corrente per il contenuto (decifra automaticamente contentId) |
| GET | `/:churchId/:contentType/:contentId` | Public | — | Carica le conversazioni per tipo di contenuto e ID |
| GET | `/:churchId/:id` | Public | — | Carica una singola conversazione tramite ID |
| POST | `/` | JWT | — | Crea o aggiorna conversazioni (batch). Per avviarne una con un `groupId`, il chiamante deve appartenere a quel gruppo o avere `content.edit` |
| POST | `/start` | JWT | — | Avvia una nuova conversazione con un messaggio di commento iniziale. Stesse regole di `POST /` |
| POST | `/ensure` | JWT | — | Ottiene o crea la chat pubblica della diretta streaming per la chiesa del chiamante. Corpo: `{ contentType, contentId }`, dove `contentType` deve essere `streamingLive`. Restituisce la conversazione corrente per quel `contentId`, creandola (pubblica, con post anonimi consentiti) se non esiste. `401` senza un utente collegato, per qualsiasi altro `contentType`, o quando manca `contentId` |
| DELETE | `/:churchId/:id` | JWT | `content.edit` | Elimina una conversazione |

### Controllo di accesso ai messaggi privati {#private-message-access-control}

Le conversazioni con `contentType: "privateMessage"` possono essere lette e ricevere messaggi solo dalle due persone che ne fanno parte. Nessun permesso concede l'accesso, incluso `content.edit`: lo staff non può leggere, modificare o eliminare un messaggio privato o la sua discussione tramite alcuna route di questa pagina. Tali chiamate ricevono `401`, e le route che restituiscono elenchi escludono le discussioni private. `GET /current/:churchId/privateMessage/:contentId` restituisce sempre `401`; apri una discussione tramite il suo ID di conversazione.

### Controllo degli accessi alle note delle persone {#person-notes-access-control}

Le conversazioni con `contentType: "person"` (la scheda Note di una scheda persona) o `contentType: "personConfidential"` (la sezione Note riservate) sono protette in ogni percorso di lettura e scrittura, incluse le rotte pubbliche sopra elencate, che restituiscono `401` per questi tipi di contenuto. `person` richiede il permesso **People / Edit** di MembershipApi; `personConfidential` richiede **People / View Confidential Notes**. Per le chiavi API con ambito, `people:write` copre entrambe le azioni (l'utente della chiave deve comunque avere il permesso del ruolo sottostante).

### Controllo degli accessi alle note di gruppo e di evento {#group-and-event-notes-access-control}

Altri due tipi di contenuto nota sono protetti allo stesso modo, in ogni percorso di lettura e scrittura (incluse le rotte pubbliche sopra), e non sono mai aperti a pubblicazioni anonime:

- **`groupNote`** (`contentId` = ID del gruppo) -- il flusso **Note dei leader** di un gruppo. Solo i leader di quel gruppo (`leaderGroupIds` nel JWT) possono leggere o pubblicare. Nessun permesso dello staff concede l'accesso, inclusi `content.edit` e i permessi di appartenenza ai gruppi.
- **`eventNote`** (`contentId` = ID dell'evento) -- le note di un evento di calendario. Lo staff con `content.edit` o **Calendars / Admin** può sempre leggere e pubblicare. Altrimenti l'accesso segue il `notesViewRole` (lettura) e il `notesPostRole` (pubblicazione) dell'evento: `staff` (predefinito, usato quando il campo è `null`) non consente a nessun altro, `leaders` consente i leader del gruppo dell'evento, e `members` consente i membri e i leader del gruppo dell'evento. Un evento senza `groupId` è riservato allo staff.

### Controllo degli accessi alle note delle schede del flusso di lavoro {#workflow-card-notes-access-control}

Le conversazioni con `contentType: "workflowCard"` (le note su una scheda del flusso di lavoro, dove `contentId` è l'ID dell'attività della scheda) possono essere lette e scritte solo da chi può aprire quella scheda: un utente con il permesso DoingApi **Tasks / View**, oppure la persona o il gruppo a cui la scheda è assegnata, creata da o relativa. Tutti gli altri ricevono `401` in ogni percorso di lettura, incluse le rotte pubbliche sopra. La conversazione di una scheda viene collegata tramite la scheda stessa con `POST /doing/tasks/:id/conversation` (corpo `{ "conversationId": "..." }`; vince la prima conversazione collegata), che possono chiamare gli editor della scheda e il suo assegnatario.

### Esempio: avviare una conversazione {#example-start-a-conversation}

```
POST /messaging/conversations/start
Authorization: Bearer <token>

{
  "groupId": "group-123",
  "contentType": "group",
  "contentId": "group-123",
  "title": "Weekly Discussion",
  "comment": "Welcome to this week's discussion thread!"
}
```

```json
{
  "id": "conv-456",
  "churchId": "church-789",
  "contentType": "group",
  "contentId": "group-123",
  "title": "Weekly Discussion",
  "dateCreated": "2026-02-17T10:00:00.000Z",
  "visibility": "public",
  "allowAnonymousPosts": false,
  "groupId": "group-123"
}
```

## Messaggi {#messages}

Percorso base: `/messaging/messages`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|------|------|------------|-------------|
| GET | `/conversation/:conversationId` | JWT | — | Carica tutti i messaggi di una conversazione |
| GET | `/catchup/:churchId/:conversationId` | Public | — | Carica tutti i messaggi di una conversazione (recupero pubblico per la chat in diretta) |
| GET | `/:churchId/:id` | Public | — | Carica un singolo messaggio tramite ID |
| POST | `/` | JWT | — | Salva messaggi (batch). Invia aggiornamenti in tempo reale e attiva le notifiche. Un nuovo messaggio viene sempre salvato come la persona connessa, qualunque `personId` sia inviato. Modificare un messaggio esistente richiede di esserne l'autore oppure avere `content.edit` (solo l'autore per un messaggio privato); il suo autore e la sua conversazione non possono essere cambiati. `404` quando il messaggio non viene trovato |
| POST | `/send` | Public | — | Invia messaggi (batch, pubblico). Invia aggiornamenti in tempo reale tramite WebSocket e attiva le notifiche |
| POST | `/setCallout` | JWT | — | (legacy) Trasmette in tempo reale un messaggio di evidenza. Nessun client attivo; la chat delle dirette non mostra più gli evidenziati |
| POST | `/attachments/uploadUrl` | JWT | Can post to the conversation | Avvia un allegato di chat. Corpo: `{ conversationId, fileName, mimeType, size }`. Un PDF, JPG o PNG fino a 10 MB, solo nelle conversazioni `group`, `groupAnnouncement` e `privateMessage`, e solo quando la chiesa ha collegato Google Drive, Dropbox o OneDrive. Restituisce `{ upload, uploadToken, fileName }`; il browser invia il file a `upload`. `400` con `unsupported_file_type`, `file_too_large`, `storage_not_connected` o `storage_provider_error`; `401` quando il chiamante non può inviare lì; `429` dopo 60 caricamenti in un'ora |
| POST | `/attachments` | JWT | Can post to the conversation | Registra il file caricato. Corpo: `{ conversationId, uploadToken, fileName }`. Vengono controllati dimensione e primi byte, e un file non valido viene rimosso (`400` `invalid_file`). Restituisce `{ id, fileName, fileType, size }`. Inserisci un link a `/mobile/attachment/{id}` sul sito B1 della chiesa nel `content` del messaggio |
| GET | `/attachments/:fileId/link` | JWT | Can read the conversation | Ottieni `{ url, fileName, fileType }` per aprire un allegato. I link di Dropbox e OneDrive sono di breve durata. `401` quando il chiamante non può leggere la conversazione; `404` quando il file non esiste più |
| POST | `/:messageId/reactions` | JWT | Conversation participant | Attiva o disattiva una reazione emoji per l'utente corrente. Corpo: `{ emoji }`. Aggiunge la reazione, oppure la rimuove se il chiamante ha già reagito con quell'emoji, e trasmette un evento `reaction` alla conversazione. Restituisce `{ messageId, emoji, added }`. Consentito ai membri del gruppo nei feed del loro gruppo (inclusi i feed su cui non possono pubblicare), alle due persone di un messaggio privato, agli host con `chat.host` nella chat degli host, a chiunque possa pubblicare in quella nota o aprire quella scheda del flusso di lavoro o quel compito, a qualsiasi utente collegato della chiesa in una stanza di diretta pubblica, e allo staff con `content.edit` ovunque tranne che nei messaggi privati; altrimenti `401`. `400` senza `emoji`; `404` quando il messaggio o la sua conversazione non vengono trovati |
| DELETE | `/:id` | JWT | Author or moderator | Elimina un messaggio e trasmette in tempo reale l'eliminazione. `404` quando il messaggio non viene trovato; `401` quando il chiamante non è né l'autore né autorizzato a moderarlo. Vedi [Moderazione dei messaggi](#message-moderation) |

### Moderazione dei messaggi {#message-moderation}

L'eliminazione di un messaggio è consentita a:

- l'autore del messaggio;
- lo staff con `content.edit` (in tutta la chiesa, tranne i messaggi privati);
- i **leader di gruppo**, per le conversazioni con `contentType` `group` o `groupAnnouncement` il cui `contentId` è un gruppo che guidano (`leaderGroupIds` nel JWT).

Le discussioni sulle richieste di evento (`contentType` `eventRequest`, `contentId` l'ID dell'evento) sono lette e scritte solo dallo staff del calendario (Content Edit o Calendars Admin) e dalla persona che ha richiesto l'evento. Sono separate dalle note dello staff dell'evento (`eventNote`). Chi ha fatto la richiesta può eliminare solo i propri messaggi; lo staff del calendario può eliminare qualsiasi messaggio della conversazione.

Le conversazioni di note su persone (`person` / `personConfidential`) non sono mai moderate dai leader: usano invece i permessi delle note (`people.edit`, `people.viewConfidentialNotes`).

I leader possono solo eliminare, non modificare: riscrivere il messaggio di un altro membro resta limitato all'autore e allo staff con `content.edit`.

### Esempio: inviare un messaggio {#example-send-a-message}

```
POST /messaging/messages/send

[
  {
    "churchId": "church-789",
    "conversationId": "conv-456",
    "personId": "person-123",
    "displayName": "John Smith",
    "content": "Hello everyone!",
    "messageType": "comment"
  }
]
```

```json
[
  {
    "id": "msg-001",
    "churchId": "church-789",
    "conversationId": "conv-456",
    "personId": "person-123",
    "displayName": "John Smith",
    "timeSent": "2026-02-17T10:05:00.000Z",
    "content": "Hello everyone!",
    "messageType": "comment"
  }
]
```

## Messaggi privati {#private-messages}

Percorso base: `/messaging/privatemessages`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Carica tutti i messaggi privati dell'utente corrente (include l'ultimo messaggio per conversazione e segna tutto come letto) |
| GET | `/existing/:personId` | JWT | — | Trova una conversazione privata esistente con una specifica persona |
| GET | `/:id` | JWT | — | Carica un messaggio privato tramite ID (cancella la notifica se destinato all'utente corrente) |
| POST | `/` | JWT | — | Invia messaggi privati (batch). Attiva una notifica push al destinatario |
| DELETE | `/:id` | JWT | Sender or recipient | Elimina il record del messaggio privato (la riga che collega le due persone alla loro conversazione). Possono chiamarlo solo i suoi due partecipanti. Restituisce `{ success: true }`. `404` quando non viene trovato; `401` per chiunque altro |

## Notifiche {#notifications}

Percorso base: `/messaging/notifications`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|------|------|------------|-------------|
| GET | `/unreadCount` | JWT | — | Ottiene il numero di notifiche non lette dell'utente corrente |
| GET | `/my` | JWT | — | Carica tutte le notifiche dell'utente corrente (le segna tutte come lette) |
| GET | `/:churchId/person/:personId` | JWT | — | Carica le notifiche di una specifica persona |
| GET | `/:churchId/:id` | JWT | — | Carica una notifica tramite ID |
| POST | `/` | JWT | — | Crea o aggiorna notifiche (batch) |
| POST | `/create` | JWT | `messaging.admin` | Crea notifiche per più persone. Corpo: `{ peopleIds, contentType, contentId, message, link }` |
| POST | `/markRead/:churchId/:personId` | JWT | — | Segna come lette tutte le notifiche di una persona |
| POST | `/sendTest` | JWT | — | Invia una notifica push di prova. Corpo: `{ personId, title }` |
| POST | `/ping` | JWT | `messaging.admin` | Crea una notifica per una persona nella chiesa del chiamante. Corpo: `{ personId, contentType, contentId, message }`. Il chiamante viene registrato come la persona che ha attivato la notifica. Un `churchId` o un `triggeredByPersonId` nel corpo non vengono letti |
| DELETE | `/my` | JWT | — | Elimina tutte le notifiche dell'utente corrente. Le voci nascoste che tengono traccia dei messaggi privati non letti vengono conservate |
| DELETE | `/:churchId/:id` | JWT | Own notification or `messaging.admin` | Elimina una notifica |
| GET | `/groupPreview/:groupId` | JWT | `groupMembers.edit` | Conta quanti membri di un gruppo raggiungerebbe una push |
| GET | `/churchPreview` | JWT | `content.edit` | Conta quante persone raggiungerebbe una push a tutti quelli con l'app |
| POST | `/group/send` | JWT | `groupMembers.edit` | Invia subito una push ai membri di un gruppo |

### Esempio: creare notifiche {#example-create-notifications}

```
POST /messaging/notifications/create
Authorization: Bearer <token>

{
  "peopleIds": ["person-123", "person-456"],
  "contentType": "group",
  "contentId": "group-789",
  "message": "New event posted in your group",
  "link": "/groups/group-789"
}
```

## Notifiche programmate {#scheduled-notifications}

Percorso base: `/messaging/scheduledNotifications`

Push programmate in anticipo. `audience` è `church` (tutti quelli con l'app; richiede `content.edit`) oppure `group` (richiede `groupMembers.edit` e un `groupId`). Il titolo è limitato a 80 caratteri e il messaggio a 240. Una riga scaduta viene inviata dal timer che gira ogni minuto.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | `groupMembers.edit` or `content.edit` | Elenca le notifiche programmate e quelle recenti della chiesa |
| POST | `/` | JWT | per audience | Crea una notifica programmata, oppure ne aggiorna una quando è impostato `id`. Corpo: `{ id?, audience, groupId?, title, message, link?, imageUrl?, sendAt }`. Aggiornarne una che non è più in attesa restituisce 409 |
| POST | `/:id/sendNow` | JWT | per audience | Invia subito una notifica in attesa. Restituisce 409 se è già stata inviata, annullata o è in invio |
| DELETE | `/:id` | JWT | per audience | Annulla una notifica in attesa, oppure rimuove dall'elenco una notifica inviata, fallita o annullata. Restituisce 409 mentre è in invio |
| DELETE | `/` | JWT | `groupMembers.edit` or `content.edit` | Rimuove tutte le notifiche inviate, fallite e annullate per i destinatari a cui l'utente può inviare. Restituisce `{ deleted }` |

## Promemoria {#reminders}

Percorso base: `/messaging/reminders`

Le definizioni dei promemoria indicano al motore dei promemoria quando notificare le persone collegate a un'entità. `entityType` è `event`, `plan` o `task`; qualsiasi altro valore restituisce `400`. Una definizione appartiene a una sola entità (`/:entityType/:entityId`) oppure a un ambito le cui entità ereditano tutte la definizione (`/scope/:entityType/:scopeId`, usato per i promemoria dei servizi per tipo di piano). Salvare una definizione annulla gli invii in attesa che devono ancora avvenire e ne pianifica subito di nuovi. Vedi [Architettura di notifiche e promemoria](../../architecture/notifications.md) per il motore, i canali di consegna e le regole delle preferenze.

Corpo della definizione: `{ offsets, sendLocalTime, timeZone, message, channels, recipientMode, enabled }`. `offsets` sono minuti prima (un array oppure una stringa separata da virgole come `1440,60`; predefinito `1440`), e ogni orario di invio è la data dell'occorrenza alle `sendLocalTime` (`HH:MM` oppure `HH:MM:SS`, predefinito 9:00) meno lo scostamento. `timeZone` è un fuso orario IANA e, se assente, si usa quello della chiesa. `channels` è un array o un elenco separato da virgole di `push`, `email`, `in_app` e `sms`. `enabled` è `true` per impostazione predefinita.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|------|------|------------|-------------|
| GET | `/:entityType/:entityId` | JWT | `content.edit` | Elenca le definizioni dei promemoria salvate per una entità |
| GET | `/scope/:entityType/:scopeId` | JWT | `content.edit` | Elenca le definizioni salvate per un ambito |
| GET | `/event/:eventId/preview?recipientMode=&offsets=&sendLocalTime=&timeZone=` | JWT | `content.edit` | Anteprima di un promemoria di evento prima di salvarlo: `{ recipientMode, recipientCount, scope, unlinkedAttendeeCount, nextFires }`. `scope` è `registrants` oppure `group`; `unlinkedAttendeeCount` conta i partecipanti iscritti senza una scheda persona (solo per l'ambito iscritti); `nextFires` elenca fino a cinque orari di invio (ISO) per le occorrenze dei prossimi 14 giorni. Valori predefiniti: `recipientMode=auto`, `offsets=1440`, `sendLocalTime=09:00:00`, il fuso orario della chiesa. Un evento sconosciuto restituisce conteggi a zero con `scope: "none"` |
| GET | `/log` | JWT | `messaging.admin` or `content.edit` | Le 50 occorrenze di promemoria più recenti della chiesa (in attesa, inviate, annullate o fallite), con l'orario di invio più recente per primo |
| GET | `/mute?entityType=` | JWT | — | Le silenziazioni per entità dell'utente corrente, facoltativamente limitate a un `entityType` (ad esempio `group`). `[]` quando l'utente non è collegato a una persona |
| POST | `/:entityType/:entityId` | JWT | `content.edit` | Crea o aggiorna la definizione di promemoria dell'entità (quella esistente viene sovrascritta). Aggiungere il canale `sms` a una definizione che non invia già SMS richiede anche `texting.send`, altrimenti `401`. Restituisce la definizione salvata |
| POST | `/scope/:entityType/:scopeId` | JWT | `content.edit` | Crea o aggiorna una definizione a livello di ambito. Un ambito contiene un promemoria e, accanto ad esso, al massimo un avviso di lacune nei leader (`recipientMode: "leaderGaps"`); il `recipientMode` del corpo decide quale dei due viene salvato. Stessa regola `texting.send` per aggiungere `sms` |
| POST | `/:entityType/:entityId/sendNow` | JWT | `content.edit` | Invia subito ai destinatari il promemoria salvato dell'entità, tramite i canali della definizione. La definizione deve essere salvata e attiva (altrimenti `400`), e quando i suoi canali includono `sms` il chiamante ha bisogno anche di `texting.send` (`401`). Gli invii pianificati restano al loro posto e partono comunque. Le email inviate in questo modo contano nel limite di invio email della chiesa. Restituisce `{ sent, textsSent, textsSkipped }`: `sent` è il numero di destinatari notificati, e `textsSkipped` conta i destinatari a cui non è stato inviato un SMS, per esempio perché non hanno attivato i promemoria via SMS, si sono disiscritti, non hanno un cellulare, oppure la chiesa non ha un fornitore di SMS. Le definizioni a livello di ambito non possono essere inviate in questo modo |
| POST | `/mute` | JWT | — | Imposta il livello di notifica dell'utente corrente per una entità. Corpo: `{ entityType, entityId, level? }`, dove `level` è `all` (predefinito), `mentions` oppure `muted`. Salvare di nuovo per la stessa entità aggiorna il livello. `400` quando mancano `entityType` o `entityId` |
| DELETE | `/:defId` | JWT | `content.edit` | Elimina una definizione e annulla le sue occorrenze in attesa. `404` quando non viene trovata |

## Preferenze di notifica {#notification-preferences}

Percorso base: `/messaging/notificationpreferences`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|------|------|------------|-------------|
| GET | `/categories` | JWT | — | Elenca le categorie di notifica con i canali predefiniti e quelli consentiti |
| GET | `/my` | JWT | — | Carica le preferenze di notifica dell'utente corrente (crea i valori predefiniti se non esistono) |
| POST | `/` | JWT | — | Salva le preferenze dell'utente corrente. Corpo: uno o più tra `allowPush`, `allowSms`, `emailFrequency`, `masterMute`, `quietHoursStart`, `quietHoursEnd`, `timeZone`, `maxPushPerDay`, più `overrides: [{ categoryKey, channel, optedIn }]` facoltativo (il canale può essere `push`, `email`, `in_app` o `sms`; le categorie bloccate vengono ignorate). `allowSms` è il consenso del membro ai promemoria via SMS. È ancora accettato il vecchio formato con array di righe |
| GET | `/person/:personId/sms` | JWT | `texting.send` | Legge il consenso di una persona ai promemoria via SMS: `{ allowSms }` (`false` quando la persona non ha preferenze salvate) |
| POST | `/person/:personId/sms` | JWT | `texting.send` | Imposta il consenso ai promemoria via SMS di una persona per conto suo. Corpo: `{ allowSms }`. Cambia solo `allowSms`; se la persona non ha una riga di preferenze ne viene creata una. Restituisce `{ allowSms }` |

## Connessioni {#connections}

Percorso base: `/messaging/connections`

Gestisce le connessioni WebSocket/in tempo reale per la chat, le conversazioni di gruppo, i messaggi privati e le dirette streaming. Vedi [Architettura in tempo reale](../../realtime.md) per il protocollo completo.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|------|------|------------|-------------|
| GET | `/:churchId/:conversationId` | Public | — | Carica tutte le connessioni di una conversazione |
| POST | `/` | Public | — | Registra connessioni (batch). Attiva una trasmissione della presenza sulla conversazione. Elementi del corpo: `{ churchId, conversationId, socketId, displayName?, personId? }` |
| POST | `/setName` | Public | — | Aggiorna il nome visualizzato di una connessione tramite socket ID. Corpo: `{ socketId, name }` |
| DELETE | `/:churchId/:conversationId/:socketId` | Public | — | Rimuove una connessione da una conversazione. Attiva una trasmissione della presenza |

## Dispositivi {#devices}

Percorso base: `/messaging/devices`

Gestisce la registrazione dei dispositivi per le notifiche push e l'abbinamento dei contenuti (ad esempio l'app Lessons sugli schermi TV).

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|------|------|------------|-------------|
| POST | `/enroll` | JWT | — | Registra o aggiorna un dispositivo (registrazione push mobile). Corrisponde tramite token FCM o ID dispositivo |
| POST | `/enrollAnon` | Public | — | Registra un dispositivo anonimo e genera un codice di abbinamento di 4 caratteri |
| POST | `/` | Public | — | Salva dispositivi (batch) |
| GET | `/pair/:pairingCode` | JWT | — | Abbina un dispositivo usando il suo codice di abbinamento. `?contentType=&contentId=` facoltativi per assegnare un contenuto |
| GET | `/status/:deviceId` | Public | — | Verifica lo stato di abbinamento di un dispositivo |
| GET | `/:churchId` | JWT | — | Carica tutti i dispositivi di una chiesa |
| GET | `/:churchId/person/:personId` | JWT | — | Carica tutti i dispositivi di una persona |
| GET | `/:churchId/:id` | JWT | — | Carica un dispositivo tramite ID |
| DELETE | `/:churchId/:id` | JWT | — | Elimina un dispositivo |

### Esempio: registrare un dispositivo {#example-enroll-a-device}

```
POST /messaging/devices/enroll
Authorization: Bearer <token>

{
  "fcmToken": "firebase-token-abc123",
  "appName": "B1App",
  "label": "John's iPhone",
  "deviceInfo": "iOS 17, iPhone 15"
}
```

```json
{
  "id": "device-001",
  "churchId": "church-789",
  "fcmToken": "firebase-token-abc123",
  "appName": "B1App",
  "label": "John's iPhone",
  "registrationDate": "2026-02-17T10:00:00.000Z",
  "lastActiveDate": "2026-02-17T10:00:00.000Z"
}
```

## Contenuti dei dispositivi {#device-contents}

Percorso base: `/messaging/devicecontents`

Gestisce le assegnazioni di contenuti per i dispositivi abbinati (ad esempio quale lezione viene mostrata su una TV).

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|------|------|------------|-------------|
| GET | `/deviceId/:deviceId` | JWT | — | Carica le assegnazioni di contenuto di un dispositivo |
| POST | `/` | JWT | — | Salva le assegnazioni di contenuto dei dispositivi (batch) |
| DELETE | `/:id` | JWT | — | Elimina un'assegnazione di contenuto di un dispositivo |

## Web Push

Percorso base: `/messaging/webpush`

Iscrizioni push del browser (Web Push W3C con chiavi VAPID). Un'iscrizione viene salvata come record di dispositivo, insieme alle registrazioni push mobili. Vedi [Notifiche push web](../../web-push.md) per le chiavi, l'helper lato client e la gestione del service worker.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|------|------|------------|-------------|
| GET | `/publicKey` | Public | — | `{ publicKey, enabled }`: la chiave pubblica VAPID del server (`""` quando non è impostata) e se il web push è configurato, cioè se sono presenti entrambe le chiavi VAPID |
| POST | `/subscribe` | JWT | — | Salva l'iscrizione del browser dell'utente corrente. Corpo: `{ subscription: { endpoint, keys: { p256dh, auth } }, appName?, deviceInfo?, label? }`; `endpoint` deve essere un URL `https` su un host pubblico e `appName` vale `B1AppPwa` per impostazione predefinita. Aggiorna il dispositivo della chiesa che possiede già quell'iscrizione o endpoint (altrimenti ne crea uno), lo collega al chiamante e rimuove le altre righe di dispositivo della chiesa per lo stesso endpoint. Restituisce `{ success: true, id }`; un corpo non valido restituisce `200` con `{ success: false, error: "invalid subscription" }` |
| POST | `/unsubscribe` | Public | — | Elimina ogni riga di dispositivo che contiene un endpoint di iscrizione, in qualsiasi chiesa. Corpo: `{ endpoint }`, un URL `https` di almeno 40 caratteri (altrimenti `{ success: false }`). Non serve l'accesso; conoscere l'URL dell'endpoint è l'unico controllo. Restituisce `{ success: true }` |
| DELETE | `/subscription/:id` | JWT | Own device or `content.edit` | Elimina un'iscrizione tramite il suo ID di dispositivo. Restituisce `{ success: true }`. `401` quando il dispositivo non è del chiamante o non esiste |

## SMS {#texting}

Percorso base: `/messaging/texting`

Gestisce i provider di SMS e WhatsApp, l'invio di messaggi di testo ai gruppi e il monitoraggio delle consegne.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|------|------|------------|-------------|
| GET | `/providers` | JWT | `texting.send` or `settings.edit` | Carica i provider di SMS della chiesa (le credenziali sono mascherate) |
| GET | `/status` | JWT | — | `{ enabled, channel }` -- indica se la chiesa ha un provider di SMS attivo, e se i suoi messaggi vengono inviati come `sms` o `whatsapp`. Qualsiasi utente autenticato della chiesa; serve a mostrare le opzioni **Testo** solo quando è possibile inviare messaggi |
| GET | `/inboundUrl` | JWT | `texting.send` or `settings.edit` | `{ url, verifyToken }` -- l'URL webhook di risposta (STOP) della chiesa da incollare nel provider, e il verify token che Meta richiede con WhatsApp |
| GET | `/inbound/:churchId/:token` | Public | — | Verifica del webhook di Meta per WhatsApp. Restituisce `hub.challenge` come testo semplice quando il token del percorso e `hub.verify_token` corrispondono alla chiesa, altrimenti `403` |
| POST | `/inbound/:churchId/:token` | Public | — | Webhook dei messaggi in entrata del provider. `token` è un HMAC dell'ID della chiesa (`401` quando non corrisponde). Una risposta che è esattamente una parola di interruzione (`STOP`, `STOPALL`, `UNSUBSCRIBE`, `CANCEL`, `END`, `QUIT`, `OPTOUT`, `REVOKE`) imposta `smsOptedOut` per ogni persona con quel numero di cellulare e disattiva il suo `allowSms`, restituendo `{ optedOut: <count> }`. Una risposta `START` o `UNSTOP` cancella `smsOptedOut` per quelle persone e restituisce `{ optedIn: <count> }`; non riattiva `allowSms`. Ogni altra risposta restituisce `{ optedOut: 0 }`. Un webhook WhatsApp (`object: "whatsapp_business_account"`) può contenere più risposte e mancate consegne insieme, e restituisce `{ optedOut, optedIn, failed }` |
| GET | `/whatsapp/number` | JWT | `texting.send` | Il numero WhatsApp della chiesa come lo riporta Meta: `{ displayNumber, verifiedName, status }`, dove `status` è `CONNECTED` una volta registrato. `{ error: "number_unavailable" }` quando Meta non è raggiungibile. `400` quando il provider della chiesa non è WhatsApp |
| POST | `/whatsapp/number/register` | JWT | `texting.send` | Registra il numero presso Meta così può inviare messaggi. Corpo: `{ pin }` (6 cifre; non viene memorizzato). Restituisce `{ success: true }`, oppure `400` con il messaggio di Meta. Non riprovare automaticamente: Meta consente 10 tentativi in 72 ore |
| GET | `/whatsapp/templates` | JWT | `texting.send` | I modelli WhatsApp della chiesa: `{ templates, starters, languages }`. `starters` sono i modelli generali che B1 può inviare. Quando Meta non è raggiungibile, `templates` è vuoto e `error` è `templates_unavailable`. `400` quando il provider della chiesa non è WhatsApp |
| POST | `/whatsapp/templates` | JWT | `texting.send` | Invia un modello generale a Meta per la revisione e iscrive l'app ai webhook dell'account. Corpo: `{ starter, language }`, dove `starter` è `notice` o `announcement` e `language` è `en`, `fr`, `pt_PT` o `sw`. Restituisce `{ status }`, più `webhookError` quando il modello è stato accettato ma l'iscrizione non è riuscita. `400` con il messaggio di Meta quando il modello viene rifiutato |
| GET | `/credits` | JWT | — | Stato dei crediti SMS della chiesa. Nessun provider di SMS attivo: `{ configured: false, supported: false }`. Un provider diverso da MinistryStuff: `{ configured: true, supported: false }`. MinistryStuff: `{ configured: true, supported: true }` più i campi dei crediti che quel servizio riporta, oppure `hasCredits: false, error: "unavailable"` quando il saldo non può essere letto. Sola lettura; non vengono usati crediti |
| GET | `/preview/:groupId` | JWT | `texting.send` | Anteprima dei destinatari di un SMS per un gruppo (conteggi di idonei, disiscritti, senza telefono) |
| POST | `/preview` | JWT | `texting.send` | Anteprima dei destinatari di un SMS a persone specifiche. Corpo: `{ personIds }`. Restituisce solo conteggi: `{ totalMembers, eligibleCount, optedOutCount, noPhoneCount }`. Le persone che condividono un numero di cellulare vengono contate una sola volta in `eligibleCount`. Non viene inviato nulla |
| GET | `/sent` | JWT | `texting.send` | Carica tutti i record degli SMS inviati dalla chiesa |
| GET | `/sent/:id/details` | JWT | `texting.send` | Carica un SMS inviato con i log di consegna per destinatario |
| POST | `/providers` | JWT | `texting.send` | Salva i provider di SMS (batch). Cifra le credenziali API |
| POST | `/send` | JWT | `texting.send` | Invia un SMS ai membri idonei di un gruppo, oppure a persone specifiche. Corpo: `{ groupId, message }` oppure `{ personIds, message }` (`groupId` viene usato quando sono inviati entrambi). I campi di unione (`{{firstName}}`, `{{lastName}}`, `{{displayName}}`, `{{churchName}}`) vengono risolti per ciascun destinatario. L'invio continua in background quando richiede più di circa 10 secondi (vedi [Invii che richiedono più tempo](#sends-that-take-longer)). `400` quando il corpo è incompleto, la chiesa non ha un provider di SMS attivo, non ci sono destinatari idonei, oppure tutti gli invii falliscono per mancanza di crediti (`{ error: "insufficient_credits" }`) |
| GET | `/send/:jobId` | JWT | `texting.send` | Avanzamento di un messaggio di testo di gruppo, nella stessa forma della risposta di `/send`. `404` per un job sconosciuto |
| POST | `/sendPerson` | JWT | `texting.send` | Invia un SMS a una singola persona. Corpo: `{ personId, message, personName? }`. Il testo va al cellulare presente nella scheda della persona; un `phoneNumber` nel corpo viene ignorato. I campi di unione vengono risolti, e viene registrato il testo risolto. Restituisce `{ recipientCount, successCount, failCount }`, più `error` (con `200`) quando il provider non riesce a inviare. `404` quando la persona non viene trovata; `400` quando mancano `personId` o `message`, la persona non ha un cellulare o si è disiscritta dagli SMS, la chiesa non ha un provider di SMS attivo, oppure i crediti sono esauriti (`{ error: "insufficient_credits" }`) |
| DELETE | `/providers/:id` | JWT | `texting.send` | Elimina un provider di SMS |

### Esempio: inviare un SMS a un gruppo {#example-send-group-text}

```
POST /messaging/texting/send
Authorization: Bearer <token>

{
  "groupId": "group-123",
  "message": "Reminder: Service starts at 10 AM this Sunday!",
  "sendKey": "9b2f6c1e-4d0a-4a57-8f3e-1c7d5b2a6e90"
}
```

```json
{
  "jobId": "aB3dE5fG7hJ",
  "finished": true,
  "totalMembers": 50,
  "recipientCount": 42,
  "successCount": 40,
  "failCount": 2,
  "pendingCount": 0,
  "optedOutCount": 5,
  "noPhoneCount": 3
}
```

### Invii che richiedono più tempo {#sends-that-take-longer}

Questo vale per `POST /messaging/texting/send` e `POST /messaging/emailTemplates/send`. La richiesta invia per circa 10 secondi, poi risponde. Se `finished` è `false`, `pendingCount` persone stanno ancora aspettando e un timer da un minuto invia il resto; interroga `GET /send/:jobId` sotto lo stesso percorso di base per l'avanzamento. Non chiamare di nuovo `/send`.

Passa una `sendKey` (da 16 a 64 lettere, cifre, `-` o `_`), nuova per ogni messaggio, per rendere sicuri i nuovi tentativi. Una seconda richiesta con la stessa chiave restituisce l'avanzamento del primo job invece di inviare di nuovo.

## Modelli email {#email-templates}

Percorso base: `/messaging/emailTemplates`

Gestisce i modelli email riutilizzabili e l'invio di email basate su modelli ai gruppi.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Carica tutti i modelli email della chiesa |
| GET | `/:id` | JWT | — | Carica un singolo modello email tramite ID |
| GET | `/mergeFields` | JWT | — | Elenca i campi di unione che un modello può usare: `[{ key, label }]`, ad esempio `{ key: "{{firstName}}", label: "First Name" }` |
| GET | `/sendStatus` | JWT | `groupMembers.edit` or `tasks.admin` | Lo stato delle email di gruppo della chiesa: `{ approved, paused, remaining, requested }`. La finestra Invia email di B1Admin e l'azione **Invia Email** del flusso di lavoro lo usano per avvisare quando le email non partiranno |
| POST | `/requestApproval` | JWT | `groupMembers.edit` | Chiede al supporto di approvare la chiesa per le email di gruppo (al massimo una volta a settimana per chiesa) |
| GET | `/preview/:groupId` | JWT | `groupMembers.edit` | Anteprima della consegna email per un gruppo (conteggio dei destinatari idonei, membri senza email e `optedOutCount`, i membri che hanno annullato l'iscrizione dalle email di gruppo) |
| POST | `/preview` | JWT | `groupMembers.edit` | Anteprima della consegna email verso persone specifiche. Corpo: `{ personIds }`. Restituisce `{ totalMembers, eligibleCount, optedOutCount, noEmailCount }`. Non viene inviato nulla |
| POST | `/` | JWT | `groupMembers.edit` | Crea o aggiorna modelli email (batch) |
| POST | `/send` | JWT | `groupMembers.edit` | Invia un'email basata su modello ai membri di un gruppo o a persone specifiche. Corpo: `{ subject, htmlContent, groupId }` oppure `{ subject, htmlContent, personIds }` (`groupId` viene usato quando sono inviati entrambi), più `sendCopy` facoltativo per inviare al mittente una copia; la risposta include poi `copySent` (true o false) una volta che è partita almeno un'email. `400` quando manca `subject` o `htmlContent`, non viene inviato né `groupId` né `personIds`, nessun destinatario ha un indirizzo email, oppure tutti quelli che ne hanno uno hanno annullato l'iscrizione dalle email di gruppo. L'invio continua in background quando richiede più di circa 10 secondi (vedi [Invii che richiedono più tempo](#sends-that-take-longer)). `403` con `code: "emailNotApproved"` quando la chiesa non è stata approvata per le email di gruppo. `429` con `code: "emailPaused"` quando le email di gruppo sono in pausa per la chiesa, e `429` quando l'invio supererebbe il limite di invio attuale della chiesa |
| GET | `/send/:jobId` | JWT | `groupMembers.edit` | Avanzamento di un'email di gruppo, nella stessa forma della risposta di `/send`. `404` per un job sconosciuto |
| DELETE | `/:churchId/:id` | JWT | `groupMembers.edit` | Elimina un modello email. Il segmento `churchId` è obbligatorio nel percorso ma non viene usato: il modello viene eliminato dalla chiesa del chiamante |

### Esempio: inviare un'email a un gruppo {#example-send-email-to-group}

```
POST /messaging/emailTemplates/send
Authorization: Bearer <token>

{
  "groupId": "group-123",
  "subject": "This Week's Update - {{churchName}}",
  "htmlContent": "<p>Hello {{firstName}},</p><p>Here's what's happening this week...</p>"
}
```

```json
{
  "jobId": "kL9mN2pQ4rS",
  "finished": true,
  "totalMembers": 50,
  "recipientCount": 43,
  "successCount": 42,
  "failCount": 1,
  "pendingCount": 0,
  "optedOutCount": 2,
  "noEmailCount": 5
}
```

**Campi di unione supportati:** `{{firstName}}`, `{{lastName}}`, `{{displayName}}`, `{{email}}`, `{{churchName}}`

## Annulla iscrizione {#unsubscribe}

Percorso di base: `/messaging/unsubscribe`

Le pagine dietro il link **Annulla iscrizione** nelle email di gruppo. Il token firmato nel percorso è l'autorizzazione e non scade. Cambia solo la preferenza **Email di gruppo** del destinatario, insieme a quella di chiunque nella chiesa che condivida il suo indirizzo email.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|------|------|------------|-------------|
| GET | `/:churchId/:personId/:token` | Pubblico | — | Una pagina HTML che chiede alla persona di confermare. Non cambia nulla, perché i filtri delle email aprono ogni link. `400` per un token non valido |
| POST | `/:churchId/:personId/:token` | Pubblico | — | Annulla l'iscrizione, oppure iscrivi di nuovo con `?action=subscribe`. Restituisce una pagina HTML. Le app di posta la chiamano per il loro pulsante Annulla iscrizione con un solo clic (RFC 8058) |

## IP bloccati {#blocked-ips}

Percorso base: `/messaging/blockedips`

(legacy) Blocco degli IP per la chat delle dirette streaming. Il client di B1App non chiama più `POST /` -- il blocco degli IP è stato rimosso con la migrazione alla consegna unificata. La rotta `/clear` viene ancora invocata da server a server da `StreamingServiceController` quando i servizi di streaming vengono salvati.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|------|------|------------|-------------|
| POST | `/` | JWT | — | (legacy) Salva gli IP bloccati (batch). Nessun client attivo |
| POST | `/clear` | JWT | — | Rimuove tutti gli IP bloccati per specifici servizi. Corpo: `[{ serviceId, churchId }]` |

## Log di consegna {#delivery-logs}

Percorso base: `/messaging/deliverylogs`

Traccia lo stato di consegna dei messaggi inviati (SMS, notifiche push, email).

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|------|------|------------|-------------|
| GET | `/content/:contentType/:contentId` | JWT | `messaging.admin` | Carica i log di consegna per tipo di contenuto e ID |
| GET | `/person/:personId` | JWT | Own record or `messaging.admin` | Carica i log di consegna di una persona. `?startDate=&endDate=` facoltativi per filtrare |
| GET | `/person/:personId/emailStatus` | JWT | Own record, `people.view`, `people.edit`, or `messaging.admin` | Indica se l'ultimo evento email della persona è stato un rimbalzo: `{ bounced: false }`, oppure `{ bounced: true, address, date }`. Mostra l'avviso di rimbalzo su una scheda senza esporre il log completo delle consegne |
| GET | `/person/:personId/failures` | JWT | `people.edit` | Gli ultimi 25 invii non riusciti della persona, dal più recente: `[{ attemptTime, deliveryMethod, deliveryAddress, errorMessage }]`. Il contenuto dei messaggi non viene mai restituito |
| GET | `/recent` | JWT | `messaging.admin` | Carica i log di consegna recenti della chiesa. `?limit=` facoltativo (predefinito 100, massimo 500) |
| GET | `/:id` | JWT | Own record or `messaging.admin` | Carica un log di consegna tramite ID |

## Pagine correlate {#related-pages}

- [Architettura in tempo reale](../../realtime.md) -- Protocollo WebSocket, sottoscrizioni alle stanze e framework di consegna unificato
- [Notifiche push web](../../web-push.md) -- Registrazione e consegna delle push nel browser
- [Architettura di notifiche e promemoria](../../architecture/notifications.md) -- Il percorso di consegna, il motore dei promemoria e le preferenze di notifica
- [Endpoint di Membership](./membership.md) -- Persone, gruppi, ruoli e identità di base
- [Endpoint di Attendance](./attendance.md) -- Tracciamento di servizi e visite
- [Autenticazione e permessi](./authentication.md) -- Flusso di accesso, JWT, OAuth, modello dei permessi
- [Struttura dei moduli](../module-structure.md) -- Schema di organizzazione del codice
