---
title: "Endpoint di Presenze"
description: "Riferimento per l'API delle presenze in B1 Admin e B1 Checkin: servizi, orari, sessioni, visite, check-in e check-out, conteggi e modelli di etichette."
---

# Endpoint di Presenze

<div class="article-intro">

Il modulo Presenze gestisce i servizi, gli orari dei servizi, le sessioni di presenza, le visite e le sessioni di visita, insieme ai conteggi e ai modelli di etichette di check-in. Fornisce l'infrastruttura per tenere traccia di chi ha partecipato a quale servizio o riunione di gruppo, supporta i flussi di check-in e check-out (incluso l'invio di messaggi agli adulti del nucleo di una persona registrata) e offre report su andamento e riepiloghi delle presenze. I campus ora sono gestiti nel modulo Membership; le route dei campus qui sono in sola lettura.

</div>

**Percorso base:** `/attendance`

## Campus

Percorso base: `/attendance/campuses`

Obsoleto e in sola lettura. I campus ora sono gestiti nel modulo Membership: creali, aggiornali ed eliminali tramite `/membership/campuses` (Settings.Edit), documentato nella pagina [Endpoint di Membership](./membership.md). Le due route qui sotto leggono la copia congelata della lista dei campus del modulo presenze, che è destinata alla rimozione, quindi anche le nuove integrazioni dovrebbero leggere i campus da `/membership/campuses`. `POST /attendance/campuses` e `DELETE /attendance/campuses/:id` non esistono più.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Elenca tutti i campus della chiesa |
| GET | `/:id` | JWT | — | Ottiene un campus tramite ID |

## Servizi

Percorso base: `/attendance/services`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Elenca tutti i servizi (include le informazioni del campus) |
| GET | `/:id` | JWT | — | Ottiene un servizio tramite ID |
| GET | `/search?campusId=` | JWT | — | Cerca servizi tramite ID del campus |
| POST | `/` | JWT | Services.Edit | Crea o aggiorna servizi |
| DELETE | `/:id` | JWT | Services.Edit | Elimina un servizio |

### Esempio: cercare servizi per campus

```
GET /attendance/services/search?campusId=abc-123
Authorization: Bearer <token>
```

```json
[
  {
    "id": "svc-001",
    "churchId": "church-123",
    "campusId": "abc-123",
    "name": "Sunday Morning"
  }
]
```

## Orari dei servizi {#service-times}

Percorso base: `/attendance/servicetimes`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Elenca tutti gli orari dei servizi. Filtra con `?serviceId=`. Aggiungi `?include=groups` per includere i dati dei gruppi. Ogni riga include un booleano calcolato `checkinOpen` (falso solo quando l'orario del servizio ha una pianificazione di check-in la cui finestra è chiusa in questo momento). La finestra è misurata nel fuso orario del campus del servizio, poi nel fuso orario della chiesa, poi nel primo campus che ne ha uno, infine `America/New_York` |
| GET | `/:id` | JWT | — | Ottiene un orario di servizio tramite ID |
| GET | `/search?campusId=&serviceId=` | JWT | — | Cerca orari di servizio per campus e servizio |
| GET | `/public/:churchId` | Public | — | Ottiene l'albero campus → servizio → orario per una chiesa. Alimenta l'elemento `serviceTimes` del website builder |
| POST | `/` | JWT | Services.Edit | Crea o aggiorna orari di servizio. Campi di pianificazione facoltativi: `dayOfWeek` (0 = domenica … 6), `startTime` / `endTime` (`HH:mm`), `checkinOpenMinutes` (prima dell'inizio), `checkinCloseMinutes` (dopo la fine). Il check-in è limitato da orario solo quando sono impostati sia `dayOfWeek` sia `startTime` |
| DELETE | `/:id` | JWT | Services.Edit | Elimina un orario di servizio |

## Orari di servizio dei gruppi

Percorso base: `/attendance/groupservicetimes`

Collega i gruppi a specifici orari di servizio.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Elenca tutte le associazioni gruppo-orario di servizio. Filtra con `?groupId=` per ottenere le associazioni con i nomi dei servizi |
| GET | `/:id` | JWT | — | Ottiene un'associazione gruppo-orario di servizio tramite ID |
| POST | `/` | JWT | Services.Edit | Crea o aggiorna associazioni gruppo-orario di servizio |
| DELETE | `/:id` | JWT | Services.Edit | Elimina un'associazione gruppo-orario di servizio |

## Record di presenza

Percorso base: `/attendance/attendancerecords`

Fornisce viste aggregate di sola lettura dei dati di presenza per report e visualizzazione.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View | Carica i record di presenza di una persona. Richiede `?personId=` |
| GET | `/my` | JWT | — | Limitato all'utente: i record di presenza del membro autenticato degli ultimi 12 mesi, dal più recente. Restituisce `401` se l'utente non è collegato a una persona. Alimenta la sezione **My Attendance** della pagina B1 Me |
| GET | `/tree` | JWT | — | Carica l'albero completo delle presenze (campus, servizi, orari di servizio, gruppi) |
| GET | `/trend?campusId=&serviceId=&serviceTimeId=&groupId=` | JWT | Attendance.View Summary | Carica i dati di andamento delle presenze con filtri facoltativi |
| GET | `/groups?serviceId=&week=` | JWT | Attendance.View | Carica le presenze dei gruppi per un servizio in una data settimana |
| GET | `/groupsummary?weeks=` | JWT | Attendance.View Summary | Riepilogo per gruppo delle presenze sulle sessioni con data negli ultimi `weeks` settimane (predefinito 13, minimo 1): `[{ groupId, sessionCount, totalVisits, averageAttendance, lastSessionDate }]`. `averageAttendance` è il numero di visite per sessione, arrotondato a una cifra decimale. I gruppi senza sessioni nel periodo sono esclusi |
| GET | `/sessionStatus?serviceTimeId=&date=` | JWT | Attendance.View | Per ogni gruppo assegnato all'orario di servizio, restituisce `{ groupId, sessionId, attendanceCount }` per quella data (`date` è `YYYY-MM-DD`; `sessionId` è null quando il gruppo non ha una sessione). Alimenta la finestra **Who Still Needs Attendance** di B1Admin |
| GET | `/engagement?start=&end=` | JWT | Attendance.View e People.View | Riepilogo del coinvolgimento per un intervallo di date (`start`/`end` sono `YYYY-MM-DD`, entrambi inclusi), confrontato con il periodo di pari durata immediatamente precedente. Restituisce `{ dates, people, groups, ministries, hasServing, households: { first, returned }, weeks }`. I dati sui volontari (`ministries`, il flag `volunteer` di ogni persona) vengono compilati solo se il chiamante ha anche Plans.Edit; altrimenti `hasServing` è `false` e `volunteer` è `null`. Una data mancante o non valida, o un intervallo fuori da 1–366 giorni, restituisce `400`; i permessi mancanti restituiscono `403`. Alimenta la scheda **Engagement** di B1Admin |
| GET | `/search?campusId=&serviceId=&serviceTimeId=&groupId=&startDate=&endDate=` | JWT | Attendance.View | Cerca record di presenza con filtri (campus, servizio, orario di servizio, gruppo, intervallo di date) |

### Esempio: andamento delle presenze

```
GET /attendance/attendancerecords/trend?serviceId=svc-001
Authorization: Bearer <token>
```

```json
[
  { "week": "2025-01-05", "count": 142 },
  { "week": "2025-01-12", "count": 156 },
  { "week": "2025-01-19", "count": 138 }
]
```

## Sessioni

Percorso base: `/attendance/sessions`

I leader di gruppo possono creare e aggiornare sessioni per i gruppi che guidano, e i membri e i leader di un gruppo possono elencarne le sessioni, senza avere alcun permesso di presenze.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View or group member | Elenca tutte le sessioni. Filtra con `?groupId=` (include i nomi), oppure con `?serviceTimeId=&date=` per un orario di servizio in un giorno (`date` è `YYYY-MM-DD`, altrimenti `400`; ignorato quando è inviato `groupId`). Senza Attendance.View, il chiamante deve passare il `groupId` di un gruppo cui appartiene o che guida |
| GET | `/:id` | JWT | Attendance.View | Ottiene una sessione tramite ID |
| POST | `/` | JWT | Attendance.Edit or Group Leader | Crea o aggiorna sessioni. I leader di gruppo possono salvare le sessioni dei propri gruppi |
| DELETE | `/:id` | JWT | Attendance.Edit | Elimina una sessione |

## Visite

Percorso base: `/attendance/visits`

Gestisce i singoli record di visita (una persona che partecipa in una data specifica) e fornisce il flusso di check-in.

Un tablet B1Checkin registrato come postazione gestita si autentica con una chiave di postazione `b1s_` invece che con un JWT utente (vedi [Postazioni di check-in gestite](../../architecture/check-ins.md#managed-check-in-stations)). Una chiave di postazione è accettata solo sulle route del chiosco consentite dalla sua modalità: `GET /checkin`, `/active`, `/code/:code` e `/availability`, e `POST /checkin` e `/checkout`. `/station`, `/move`, `/correct` e le route `/attendance/checkin/page` e `/broadcast` la rifiutano sempre.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View | Elenca tutte le visite. Filtra con `?personId=` |
| GET | `/:id` | JWT | Attendance.View | Ottiene una visita tramite ID. `404` quando non esiste |
| GET | `/checkin?serviceId=&peopleIds=` | JWT | Attendance.View or Attendance.Checkin | Carica i dati di check-in delle persone per un servizio. Restituisce le visite con le sessioni di visita dell'ultima data registrata |
| GET | `/active?peopleIds=` | JWT | Attendance.View or Attendance.Checkin | Visite correnti (vedi [sotto](#current-visits)) non ancora registrate in uscita, per un elenco di ID persona separati da virgole. Ogni visita include le sue `visitSessions`, ciascuna con la propria `session`. `400` quando `peopleIds` è vuoto |
| GET | `/code/:code` | JWT | Attendance.View or Attendance.Checkin | Visite correnti (vedi [sotto](#current-visits)) non ancora registrate in uscita con il codice di sicurezza `code` (non distingue maiuscole e minuscole), con `visitSessions` e la relativa `session`. Usato al check-out per trovare tutti i registrati con un unico codice |
| GET | `/:id/guardians` | JWT | Attendance.Checkin or Attendance.Edit | Gli adulti del nucleo della persona della visita (membri del nucleo il cui ruolo non è `Child`): `[{ personId, name, mobilePhone }]`. Restituisce `[]` quando la visita non viene trovata |
| POST | `/` | JWT | Attendance.Edit | Crea o aggiorna visite |
| POST | `/checkin?serviceId=&peopleIds=` | JWT | Attendance.Edit or Attendance.Checkin | Invia i dati di check-in. Aggiorna sul posto le visite della giornata del nucleo, aggiungendo, modificando e rimuovendo le sessioni di visita in modo che corrispondano a quanto inviato. Le visite già registrate in uscita non vengono mai toccate. `attendance.recorded` viene emesso solo per le nuove presenze. Restituisce `{ streaks, securityCode }`: `streaks` associa ogni ID persona in `peopleIds` al numero di settimane consecutive di presenza, fino a questa settimana inclusa, e `securityCode` è il codice di 4 caratteri per questo lotto (un nuovo check-in mantiene il codice che quelle persone hanno già oggi, quando la richiesta lo rimanda) |
| GET | `/availability?serviceId=` | JWT o chiave di postazione | Attendance.Checkin o Attendance.Edit | Stato delle aule per ogni gruppo programmato agli orari del culto: `[{ id, closed, full }]`. `full` è true quando il gruppo ha una capacità e i check-in attivi di oggi in tutti i culti la raggiungono. Il selettore delle aule del chiosco lo interroga ogni 30 secondi. `400` senza `serviceId` |
| GET | `/station?serviceId=&date=` | JWT | Attendance.View o Attendance.Edit | Dati di supervisione in tempo reale per un culto in un giorno (`date` è `YYYY-MM-DD`, predefinito oggi): `{ rooms, times, visits, date, today }`. Ogni aula è `{ id, name, times, closed, capacity, total, volunteers, minVolunteers, volunteerRatio }`, dove `total` e `volunteers` contano i check-in attivi di oggi in quel gruppo in tutti i culti. `visits` contiene ogni visita del culto di quel giorno, uscite o meno, dalla più recente, con `id, personId, checkinTime, checkoutTime, checkedOutBy, checkinType` e i relativi `visitSessions`; i codici di sicurezza non sono mai inclusi. Alimenta **Check-in in tempo reale** di B1Admin. `400` senza `serviceId` o con una data malformata |
| POST | `/correct` | JWT | Attendance.Edit | Cambia il tipo di check-in di una visita attiva da oggi. Corpo: `{ visitId, personId, from, to }`, dove `from` e `to` sono valori diversi tra `member`, `guest` o `volunteer` (una visita senza tipo conta come `member`). Restituisce `{ corrected: true }`. `409` quando la visita non è più attiva o il suo tipo non è `from` |
| POST | `/move` | JWT | Attendance.Edit | Sposta la sessione di una visita attiva in un altro gruppo allo stesso orario di culto. Corpo: `{ personId, visitId, linkId, sessionId, groupId }` (`linkId` è l'id della visitSession). Esegue il controllo di capacità e di rapporto solo per la destinazione (gli avvisi di rapporto in modalità warn non vengono confermati, quindi bloccano lo spostamento), poi ricollega la visitSession alla sessione di oggi del gruppo di destinazione, creandola se necessario. La visita e il suo codice di sicurezza restano invariati. Restituisce `{ moved: true }`. `400` quando il gruppo di destinazione non è programmato a quell'orario di culto; `409` quando la visita non esiste più, la persona è già in quel gruppo o il controllo blocca lo spostamento |
| POST | `/checkout` | JWT | Attendance.Edit or Attendance.Checkin | Registra il check-out delle visite. Corpo: `{ visitIds, checkedOutBy?, checkedOutById? }`. Imposta `checkoutTime` all'ora attuale su ogni visita e salva chi le ha ritirate (un `checkedOutBy` che inizia con `OVERRIDE: ` viene troncato ai primi 210 caratteri e seguito da ` [station <apiKeyId>]` oppure ` [staff <userId>]`), emette un webhook `attendance.checkout` per visita e restituisce le visite aggiornate. Un `visitIds` vuoto restituisce `[]`. `409` con `{ error, notAuthorized: true }` quando `checkedOutBy` o `checkedOutById` corrisponde a qualcuno che il nucleo ha contrassegnato come non autorizzato al ritiro e `checkedOutBy` non inizia con `OVERRIDE: `; nessuno viene sottoposto a check-out |
| DELETE | `/:id` | JWT | Attendance.Edit | Elimina una visita |

### Esempio: flusso di check-in

**Passaggio 1 -- Carica i dati di check-in esistenti:**

```
GET /attendance/visits/checkin?serviceId=svc-001&peopleIds=person-1,person-2
Authorization: Bearer <token>
```

```json
[
  {
    "id": "visit-001",
    "personId": "person-1",
    "visitDate": "2025-01-19T00:00:00.000Z",
    "visitSessions": [
      {
        "id": "vs-001",
        "sessionId": "sess-001",
        "visitId": "visit-001",
        "session": {
          "id": "sess-001",
          "groupId": "group-001",
          "serviceTimeId": "st-001",
          "sessionDate": "2025-01-19T00:00:00.000Z"
        }
      }
    ]
  }
]
```

**Passaggio 2 -- Invia il check-in:**

```
POST /attendance/visits/checkin?serviceId=svc-001&peopleIds=person-1,person-2
Authorization: Bearer <token>

[
  {
    "personId": "person-1",
    "visitSessions": [
      {
        "session": { "serviceTimeId": "st-001", "groupId": "group-001" }
      }
    ]
  }
]
```

Se un orario di servizio di destinazione ha una pianificazione di check-in e la sua finestra è chiusa (misurata nello stesso ordine di fusi orari che privilegia il campus usato per `checkinOpen`), non viene salvato nulla e la risposta è `409 { "error": "notOpen", "groups": [{ "groupId", "groupName", "reason": "notOpen" }] }`. Anche le violazioni di capienza e di rapporto volontari restituiscono 409 (`error: "capacity"` o `"ratio"`). Le sessioni che una persona ha già oggi (reinviate con ogni check-in) saltano il controllo della finestra, così un nucleo familiare può aggiungere un orario di servizio aperto dopo che la finestra di uno precedente si è chiusa.

### Quali visite contano come correnti {#current-visits}

"Oggi" nelle rotte di check-in è la data del calendario in cui si tiene il servizio (il fuso orario del campus, poi quello della chiesa), non la data del server. Una visita ancora aperta conta come corrente anche per 12 ore dopo il check-in, così i bambini possono essere ritirati da un evento che va oltre la mezzanotte.

## Sessioni di visita

Percorso base: `/attendance/visitsessions`

Gestisce l'associazione tra visite e sessioni (a quale sessione specifica una persona ha partecipato durante una visita). Fornisce inoltre un endpoint di registrazione rapida e un endpoint di download/esportazione.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View or Group Leader | Elenca le sessioni di visita. Filtra con `?sessionId=`. I leader di gruppo possono visualizzare le sessioni di visita dei propri gruppi |
| GET | `/:id` | JWT | Attendance.View | Ottiene una sessione di visita tramite ID |
| GET | `/download/:sessionId` | JWT | Attendance.View | Scarica le presenze di una sessione (restituisce i nomi delle persone con lo stato presente/assente) |
| POST | `/` | JWT | Attendance.Edit | Crea o aggiorna sessioni di visita |
| POST | `/log` | JWT | Attendance.Edit o Group Leader | Registra rapidamente la presenza di una persona in una sessione. Non aggiunge nulla se la persona ha già un record per quella sessione in una delle sue visite di quel giorno; altrimenti crea la visita se necessario. I leader di gruppo possono registrare le presenze dei propri gruppi |
| DELETE | `/:id` | JWT | Attendance.Edit | Elimina una sessione di visita tramite ID |
| DELETE | `/?personId=&sessionId=` | JWT | Attendance.Edit o Group Leader | Rimuove una persona da una sessione. Elimina ogni sessione di visita che la persona ha per quella sessione (compresi i duplicati) e qualsiasi sua visita rimasta senza sessioni. I leader di gruppo possono rimuovere le presenze dei propri gruppi |

### Esempio: registrazione rapida della presenza

```
POST /attendance/visitsessions/log
Authorization: Bearer <token>

{
  "personId": "person-001",
  "visitSessions": [
    { "sessionId": "sess-001" }
  ]
}
```

```json
{}
```

### Esempio: scaricare le presenze di una sessione

```
GET /attendance/visitsessions/download/sess-001
Authorization: Bearer <token>
```

```json
[
  {
    "id": "vs-001",
    "personId": "person-001",
    "visitId": "visit-001",
    "sessionDate": "2025-01-19T00:00:00.000Z",
    "personName": "John Smith",
    "status": "present"
  },
  {
    "id": "",
    "personId": "person-002",
    "visitId": "",
    "sessionDate": "2025-01-19T00:00:00.000Z",
    "personName": "Jane Doe",
    "status": "absent"
  }
]
```

## Check-in

Percorso base: `/attendance/checkin`

Route di supporto per il check-in: le impostazioni della chiesa che un chiosco richiede, e i messaggi di testo agli adulti delle persone registrate. Le route dei messaggi sono chiamate dalla schermata **Check-in in tempo reale** di B1Admin (chiamata ai genitori, avviso di emergenza); il chiosco B1Checkin non invia più messaggi, e le chiavi di postazione possono chiamare solo `GET /settings`. I messaggi vengono inviati tramite il fornitore di SMS della chiesa al cellulare di ogni adulto del nucleo della persona (membri del nucleo il cui ruolo non è `Child`). Gli adulti senza cellulare o che hanno rinunciato ai messaggi vengono saltati, un numero condiviso da più adulti riceve un solo messaggio, e una singola richiesta raggiunge al massimo 500 numeri. Ogni invio viene salvato come messaggio inviato, con i registri di consegna per ciascun destinatario. Vedi [Check-in](../../architecture/check-ins.md) per capire come si integra il check-in.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|------|------|------------|-------------|
| GET | `/settings` | JWT | Attendance.Checkin or Attendance.View | Le impostazioni della chiesa necessarie a un chiosco: `{ gradePromotionDate, checkinAnnouncement }`. `gradePromotionDate` è `null` e `checkinAnnouncement` è `""` quando non sono impostati |
| POST | `/page` | JWT | Attendance.Checkin or Attendance.Edit | Invia un messaggio agli adulti del nucleo di una persona registrata. Corpo: `{ visitId, message }` (`message` fino a 480 caratteri). Restituisce `{ sent, failed, skippedOptedOut, skippedNoPhone }`. `400` quando manca un campo, il messaggio è troppo lungo o la chiesa non ha un fornitore di SMS; `404` quando la visita non viene trovata |
| POST | `/broadcast` | JWT | Attendance.Checkin or Attendance.Edit | Invia un messaggio agli adulti di tutte le persone ancora registrate a un servizio (le visite di oggi per `serviceId` senza un orario di check-out). Corpo: `{ serviceId, message }` (`message` fino a 480 caratteri). Restituisce `{ sent, failed, skippedOptedOut, skippedNoPhone }`, con `sent: 0` quando non c'è nessuno registrato. Limitato a 10 invii per chiesa all'ora (`429`); `400` per gli stessi motivi di `/page` |

## Conteggi

Percorso base: `/attendance/headcounts`

Conteggi inseriti manualmente: un numero di persone per un servizio, un orario di servizio o un gruppo in una data.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View | Elenca i conteggi, dalla data più recente. Filtra con `?serviceTimeId=` o `?groupId=`. L'elenco senza filtri include anche `serviceName` e `serviceTimeName` |
| GET | `/:id` | JWT | Attendance.View | Ottiene un conteggio tramite ID |
| POST | `/` | JWT | Attendance.Edit | Crea o aggiorna conteggi (in blocco). Ogni elemento richiede `headcountDate`, un `value` intero pari o superiore a zero, e almeno uno tra `serviceId`, `serviceTimeId` o `groupId` (`campusId` è facoltativo); altrimenti `400`. Le nuove righe registrano il chiamante come `enteredBy` |
| DELETE | `/:id` | JWT | Attendance.Edit | Elimina un conteggio |

## Modelli di etichette

Percorso base: `/attendance/labeltemplates`

Layout di etichette di check-in progettabili. Ogni modello ha un `name`, un `labelType`, `width`, `height`, `content` e un flag `isDefault`; una chiesa ha al massimo un modello predefinito per ogni `labelType`.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View or Attendance.Checkin | Elenca i modelli di etichette della chiesa, ordinati per nome |
| GET | `/:id` | JWT | Attendance.View or Attendance.Checkin | Ottiene un modello di etichetta tramite ID |
| POST | `/` | JWT | Attendance.Edit | Crea o aggiorna modelli di etichette (in blocco). Salvare un modello con `isDefault` impostato rimuove `isDefault` dagli altri modelli della chiesa dello stesso `labelType` |
| DELETE | `/:id` | JWT | Attendance.Edit | Elimina un modello di etichetta |

## Pagine correlate

- [Check-in](../../architecture/check-ins.md) — Come funziona il check-in tra il chiosco, l'app per i membri e l'app di amministrazione
- [Endpoint di Membership](./membership.md) — Persone, gruppi, ruoli e gestione della chiesa
- [Autenticazione e permessi](./authentication.md) — Flusso di accesso, JWT, modello dei permessi
- [Struttura del modulo](../module-structure.md) — Schemi di organizzazione del codice
