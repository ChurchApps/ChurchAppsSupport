---
title: "Endpoint Doing"
description: "Riferimento degli endpoint dell'API Doing: piani di servizio, assegnazioni dei volontari, attività, flussi di lavoro e schermi per la segnaletica, con percorsi, autenticazione e permessi."
---

# Endpoint Doing

<div class="article-intro">

Il modulo Doing gestisce la pianificazione dei servizi, la programmazione dei volontari, le attività, i flussi di lavoro e gli schermi per la segnaletica. Offre strumenti per creare piani di servizio con orari e posizioni, assegnare volontari, gestire le date di indisponibilità e le preferenze di pianificazione, costruire gli elementi dell'ordine del culto e collegarsi a provider di contenuti esterni. I flussi di lavoro fanno avanzare le schede attraverso passaggi ordinati, con trigger, condizioni e azioni sui passaggi che automatizzano i follow-up. Gli endpoint degli schermi pianificano playlist, tipi di piano e cartelle dei provider su gruppi di schermi per la segnaletica.

</div>

**Percorso base:** `/doing`

Nella colonna Permesso, **Modifica del ministero** indica che il chiamante ha Plans.Edit oppure è responsabile del ministero (il gruppo a cui appartiene un piano o un tipo di piano, con tag `ministry`), e **Modifica del piano** indica la stessa verifica sul ministero che possiede il piano. Un chiamante che non supera un controllo elencato riceve un 401.

## Piani

Percorso base: `/doing/plans`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | — | Elenca tutti i piani della chiesa |
| GET | `/:id` | JWT | — | Ottiene un piano per ID |
| GET | `/ids?ids=` | JWT | — | Ottiene più piani tramite ID separati da virgole |
| GET | `/types/:planTypeId` | JWT | — | Ottiene i piani per tipo di piano |
| GET | `/overview?startDate=&endDate=&ministryId=&planTypeId=` | JWT | — | Panoramica dei servizi per i piani con un `serviceDate` nell'intervallo, facoltativamente limitata a un ministero o a un tipo di piano. Una riga per posizione e per volontario assegnato: `{ serviceDate, ministryId, planId, planName, positionId, categoryName, positionName, groupId, needed, assignmentId, personId, status }`, ordinate per categoria, posizione e poi data. Sono incluse solo le assegnazioni Accepted e Unconfirmed; una posizione senza nessuna restituisce comunque una riga con i campi di assegnazione vuoti. `startDate` e `endDate` sono obbligatori |
| GET | `/textRange?startDate=&endDate=&ministryId=&planTypeId=` | JWT | Texting.Send + Ministry edit | Anteprima della panoramica dei servizi che **Invia SMS ai volontari** invierebbe: `{ totalMembers, eligibleCount, optedOutCount, noPhoneCount, capped }` per i volontari assegnati nell'intervallo (uno per persona, saltando chi ha rifiutato e i numeri mancanti, deduplicando i numeri condivisi, con un limite di 200) |
| GET | `/presenter` | JWT | — | Ottiene i piani dei prossimi 7 giorni (vista presentatore) |
| GET | `/confirmationWorkflows?ministryId=` | JWT | Ministry edit | Flussi di lavoro attivi per la conferma delle assegnazioni di servizio (`workflowType = "assignmentConfirmation"`) che un piano può selezionare: `[{ id, name }]` |
| GET | `/public/current/:planTypeId` | Public | — | Ottiene il piano attuale per un tipo di piano |
| GET | `/public/signup/:churchId` | Public | — | Piani aperti all'iscrizione autonoma, dal più vicino, ciascuno con le sue posizioni di iscrizione autonoma (ordinate per `categoryName`, poi per `name`, più `filledCount` delle assegnazioni Accepted e Unconfirmed) e i suoi orari. Nessun nome di volontario. Quando l'impostazione della chiesa `volunteerSignupNextOnly` è `"true"`, viene restituito solo il primo piano di ogni tipo. Ogni `plan` include un `signupDeadline` calcolato (un istante ISO, oppure `null`): `signupDeadlineHours` prima dell'orario di tipo `service` più precoce del piano (qualsiasi orario con data se il piano non ha un orario di culto; alle 9:00 nel fuso orario della chiesa, nel giorno `serviceDate`, se il piano non ha orari) |
| GET | `/signup/:planId/volunteers` | JWT | — | `[{ positionId, names }]` per le posizioni di iscrizione autonoma del piano (nomi visualizzati degli assegnatari Accepted e Unconfirmed). Restituisce `[]` a meno che `showVolunteerNames` del piano non sia attivo |
| POST | `/` | JWT | Ministry edit | Crea o aggiorna i piani (accetta un singolo oggetto oppure un array). Imposta `confirmationWorkflowId` per far aderire il piano a un flusso di lavoro di conferma del servizio, oppure `null` per non aderire alle richieste future. Invia `signupDeadlineHours: null` per cancellare una scadenza; omettere il campo mantiene il valore salvato |
| POST | `/copy/:id` | JWT | Ministry edit | Copia un piano, comprese posizioni, orari, assegnazioni ed elementi dell'ordine del culto. Il corpo include `ministryId`, `serviceDate`, `copyMode` ("none", "positions", "all") e `copyServiceOrder` (booleano). Senza `targetPlanId` viene creato un nuovo piano, e `notes`, `signupDeadlineHours`, `showVolunteerNames` e `autoReplaceOnDecline` vengono ereditati dal piano di origine, a meno che il corpo non li fornisca. Con `targetPlanId`, la copia riempie invece quel piano esistente (il chiamante deve poterlo modificare). L'opzione **Ripeti settimanalmente** di B1Admin chiama questo endpoint una volta a settimana, copiando ogni volta dal piano creato la settimana precedente |
| POST | `/notifyRange` | JWT | Ministry edit | Invia a ogni volontario assegnato in un intervallo di date una notifica del calendario dei servizi, inviata via email come riepilogo delle sue assegnazioni (piano, data e posizioni). Corpo: `{ startDate, endDate, ministryId, planTypeId? }`; i primi tre sono obbligatori (400). Copre le assegnazioni Accepted e Unconfirmed, un messaggio per persona, con un limite di 200 persone. Restituisce `{ sent, failed, capped }` |
| POST | `/textRange` | JWT | Texting.Send + Ministry edit | Invia un SMS a ogni volontario assegnato in un intervallo di date tramite il fornitore di SMS della chiesa. Corpo: `{ startDate, endDate, ministryId, planTypeId?, message }` (messaggio fino a 1600 caratteri; i campi di unione vengono risolti per ogni destinatario). Restituisce i conteggi dell'anteprima più `recipientCount`, `successCount`, `failCount` e `error` (`no_provider` oppure `insufficient_credits`) quando l'invio si interrompe prima del previsto |
| POST | `/:id/issueRequests` | JWT | Plan edit | Emette le nuove assegnazioni Unconfirmed, non ancora notificate, del piano tramite il suo flusso di lavoro di conferma: segna ciascuna come notificata e avvia una scheda del flusso per ogni assegnazione. Corpo vuoto; restituisce `{ issued }`. Fallisce a meno che il piano non sia pubblicato (non `prepared`), abbia un `confirmationWorkflowId` attivo con almeno un passaggio, e la scadenza per la risposta non sia già passata |
| POST | `/:id/sendRequests` | JWT | Plan edit | Notifica tutti quelli di un piano pubblicato che non sono ancora stati contattati, una notifica per persona con l'elenco di tutte le loro posizioni. Il corpo viene ignorato, e le persone che hanno rifiutato vengono saltate. Restituisce `{ sent, failed, unsaved }`. `400` quando il piano è provvisorio oppure usa un flusso di conferma (usa `/:id/issueRequests`); `404` quando il piano non esiste |
| POST | `/autofill/:id` | JWT | Plan edit | Compila automaticamente le assegnazioni dei volontari per un piano. Corpo: `{ teams: [{ positionId, personIds }] }` |
| POST | `/autofill/:id/undo` | JWT | Plan edit | Annulla l'ultimo riempimento automatico del piano: elimina le assegnazioni create da quell'esecuzione che sono ancora Unconfirmed e cancella `lastAutofillRunId` del piano. Restituisce `{ removed }` (0 quando non c'è un'esecuzione da annullare) |
| DELETE | `/:id` | JWT | Plan edit | Elimina un piano e tutti gli orari, le assegnazioni, le posizioni ed elementi correlati |

### Esempio: copiare un piano

```
POST /doing/plans/copy/abc-123
Authorization: Bearer <token>

{
  "serviceDate": "2026-03-01T10:00:00.000Z",
  "copyMode": "all",
  "copyServiceOrder": true
}
```

```json
{
  "id": "def-456",
  "churchId": "church-1",
  "serviceDate": "2026-03-01T10:00:00.000Z"
}
```

## Tipi di piano

Percorso base: `/doing/planTypes`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | — | Elenca tutti i tipi di piano |
| GET | `/:id` | JWT | — | Ottiene un tipo di piano per ID |
| GET | `/ids?ids=` | JWT | — | Ottiene più tipi di piano tramite ID separati da virgole |
| GET | `/ministryId/:ministryId` | JWT | — | Ottiene i tipi di piano di un ministero |
| POST | `/` | JWT | Ministry edit | Crea o aggiorna i tipi di piano. Spostare un tipo di piano in un altro ministero richiede Ministry edit in entrambi |
| POST | `/:id/lessonTrim` | JWT | Ministry edit | Salva il taglio delle lezioni del tipo di piano: le parti di una lezione che un piano personalizzato ha mantenuto nel suo ordine del culto, riapplicate alle lezioni programmate in questo tipo di piano. Corpo: `{ fromPlanId, applyUpcoming?, preview? }`. `fromPlanId` deve essere un piano collegato a una lezione di questo tipo di piano il cui ordine del culto contiene ancora elementi di lezione (altrimenti 400). Con `preview: true` non viene salvato nulla e il risultato è `{ keep, upcoming: [{ planId, name, serviceDate }] }`, cioè le lezioni future a cui il taglio verrebbe applicato. Altrimenti restituisce `{ keep, applied }`; `applyUpcoming: true` ritaglia di nuovo quelle lezioni future, sostituendo il loro ordine del culto, ed elenca in `applied` ciascuna come `{ planId, name, serviceDate, warning }` |
| DELETE | `/:id/lessonTrim` | JWT | Ministry edit | Cancella il taglio delle lezioni salvato per il tipo di piano |
| DELETE | `/:id` | JWT | Ministry edit | Elimina un tipo di piano |

## Modelli di piano

Percorso base: `/doing/plantemplates`

Snapshot riutilizzabili di un piano, memorizzati per ministero. `data` è una stringa JSON che contiene `{ notes, items, positions }`: le note del piano, gli elementi dell'ordine del culto e le posizioni.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/ministry/:ministryId` | JWT | Ministry edit | Elenca i modelli di piano di un ministero, ordinati per nome |
| GET | `/:id` | JWT | Ministry edit | Ottiene un modello di piano per ID (404 se non trovato) |
| POST | `/` | JWT | Ministry edit | Crea o aggiorna modelli di piano (in batch). Campi: `ministryId`, `name`, `data` |
| POST | `/fromPlan/:planId` | JWT | Plan edit | Salva un piano come modello: acquisisce le note, gli elementi dell'ordine del culto e le posizioni del piano in `data`. Corpo: `{ name, ministryId }` per creare un modello, oppure `{ id }` per aggiornare lo snapshot di un modello esistente (il suo nome e il suo ministero vengono mantenuti, a meno che non vengano forniti; il chiamante deve avere la Modifica del ministero su quel modello; 404 se non trovato) |
| POST | `/apply/:id` | JWT | Plan edit on each target plan | Applica un modello ai piani. Corpo: `{ planIds, serviceOrder?, positions? }`. Le note del modello, se presenti, sostituiscono le note di ogni piano. `serviceOrder` (predefinito true) sostituisce gli elementi dell'ordine del culto del piano; `positions` (predefinito false) sostituisce le sue posizioni ed elimina le sue assegnazioni esistenti. Restituisce `{ applied }`, il numero di piani; 404 se il modello non è trovato |
| DELETE | `/:id` | JWT | Ministry edit | Elimina un modello di piano (404 se non trovato) |

## Elementi del piano

Percorso base: `/doing/planItems`

Gestisce gli elementi dell'ordine del culto (intestazioni, sezioni, canti, ecc.) organizzati in una struttura ad albero padre-figlio.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/:id` | JWT | — | Ottiene un elemento del piano per ID |
| GET | `/ids?ids=` | JWT | — | Ottiene più elementi del piano tramite ID separati da virgole |
| GET | `/songs?startDate=&endDate=` | JWT | Plans.Edit or Content.Edit | Elementi canto (`itemType` `song` o `arrangementKey`, con un `relatedId`) nei piani la cui `serviceDate` cade nell'intervallo, dal più vecchio: `{ id, planId, itemType, relatedId, label, serviceDate, planName }`. Entrambe le date sono obbligatorie, nel formato `YYYY-MM-DD` (400) |
| GET | `/plan/:planId` | JWT | — | Ottiene tutti gli elementi del piano (restituisce la struttura ad albero) |
| GET | `/presenter/:churchId/:planId` | Public | — | Ottiene gli elementi del piano per la vista presentatore (restituisce la struttura ad albero) |
| POST | `/` | JWT | Plan edit | Crea o aggiorna gli elementi del piano |
| POST | `/sort` | JWT | Plan edit | Aggiorna l'ordinamento di un elemento del piano (riordina i fratelli) |
| DELETE | `/:id` | JWT | Plan edit | Elimina un elemento del piano |

## Orari degli elementi del piano

Percorso base: `/doing/planItemTimes`

Record per orario di culto degli elementi dell'ordine del culto. Ognuno collega un elemento del piano (`planItemId`) a uno degli orari del piano (`timeId`), con un flag `excluded` (l'elemento viene escluso da quell'orario di culto) e un `positionId` facoltativo.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/plan/:planId` | JWT | — | Ottiene i record di ogni elemento di un piano |
| GET | `/planItem/:planItemId` | JWT | — | Ottiene i record di un elemento del piano |
| POST | `/` | JWT | Plan edit | Crea o aggiorna gli orari degli elementi del piano (in batch). Campi: `planItemId`, `timeId`, `excluded`, `positionId`. Restituisce 401 quando un `planItemId` non esiste |
| DELETE | `/:id` | JWT | Plan edit | Elimina un orario di elemento del piano |

## Feed del piano

Percorso base: `/doing/planFeed`

Fornisce i feed degli elementi del piano per il presentatore. Se non esistono elementi del piano, li popola automaticamente dal feed della venue di Lessons.church usando il `contentId` del piano.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/presenter/:churchId/:planId` | Public | — | Ottiene il feed del piano per il presentatore (si popola automaticamente dal feed della venue se vuoto) |
| GET | `/signage/:planTypeId` | Public | — | Feed per la segnaletica del piano attuale di un tipo di piano (il piano più vicino datato da ieri in poi): `{ messages: [{ name, files: [{ name, url, seconds, loopVideo, mediaType }] }], planName, lessonName, venueName }`. I messaggi provengono dagli elementi dell'ordine del culto del piano, oppure dal feed della venue di Lessons.church collegato quando il piano non ne ha. Restituisce `{ messages: [] }` quando il tipo di piano non ha un piano attuale |

## Posizioni

Percorso base: `/doing/positions`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/:id` | JWT | — | Ottiene una posizione per ID |
| GET | `/ids?ids=` | JWT | — | Ottiene più posizioni tramite ID separati da virgole |
| GET | `/plan/ids?planIds=` | JWT | — | Ottiene le posizioni di più piani tramite ID di piano separati da virgole |
| GET | `/plan/:planId` | JWT | — | Ottiene tutte le posizioni di un piano |
| POST | `/` | JWT | Plan edit | Crea o aggiorna le posizioni |
| DELETE | `/:id` | JWT | Plan edit | Elimina una posizione |

## Orari

Percorso base: `/doing/times`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/all?startDate=&endDate=` | JWT | — | Elenca gli orari della chiesa. Con `startDate` e `endDate` (timestamp ISO, entrambi o nessuno), solo gli orari che si sovrappongono a quell'intervallo; `400` quando uno dei due manca o non è una data |
| GET | `/:id` | JWT | — | Ottiene un orario per ID |
| GET | `/plans?planIds=` | JWT | — | Ottiene gli orari di più piani tramite ID di piano separati da virgole |
| GET | `/plan/:planId` | JWT | — | Ottiene tutti gli orari di un piano |
| POST | `/` | JWT | Plan edit | Crea o aggiorna gli orari |
| DELETE | `/:id` | JWT | Plan edit | Elimina un orario |

## Agire per un figlio {#acting-for-a-child}

Il Capofamiglia o il Coniuge di un nucleo familiare può lavorare con i registri di servizio dei figli del nucleo familiare, accedendo come se stesso. Un figlio è una persona con il ruolo di Figlio che non è noto avere 18 anni o più; un Capofamiglia o un Coniuge noto per avere meno di 18 anni non si qualifica. La regola è `HouseholdRole` in `Api/src/shared/helpers/`, applicata tramite `HouseholdAccess`.

- **Elenchi**: aggiungi `?personId=` con l'id del figlio a `GET /doing/assignments/my`, `/doing/blockoutDates/my`, `/doing/schedulingPreferences/my`, `/doing/tasks` (solo le attività assegnate al figlio), o `/doing/tasks/cards/my`. `401` quando il chiamante non può agire per quella persona.
- **Modifiche**: accettare o rifiutare un incarico, salvare o eliminare date di indisponibilità e preferenze di pianificazione (invia il `personId` del figlio), e `POST /doing/tasks/:id/complete` su una scheda assegnata al figlio.

Le app collegate e le chiavi API agiscono solo per il loro proprietario, quindi vengono rifiutate per un figlio.

## Assegnazioni

Percorso base: `/doing/assignments`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/my` | JWT | — | Ottiene le assegnazioni dell'utente corrente |
| GET | `/my/upcoming` | JWT | — | Fino a 20 assegnazioni dell'utente corrente su piani con data da ieri in poi (si saltano i piani provvisori o `prepared`), dalla più vicina: `{ assignmentId, status, positionName, planId, planName, serviceDate }`. Alimenta l'anteprima del servizio nella home page del membro |
| GET | `/my/calendar` | JWT | — | Credenziali del feed del calendario di servizio personale dell'utente corrente: `{ churchId, personId, token }`. Passa tutti e tre come query string di `GET /public/calendar` per creare un link di iscrizione. 400 quando il login non ha una persona collegata |
| GET | `/monthCounts?date=` | JWT | — | Numero di assegnazioni non rifiutate che ogni persona ha sui piani nel mese di calendario di `date` (predefinito: il mese corrente): `[{ personId, count }]` |
| GET | `/picker/:positionId` | JWT | Plan edit | Contesto per scegliere un volontario per una posizione, che copre i membri del gruppo della posizione: `{ lastServed: [{ personId, serviceDate }], sameDay: [{ personId, planId, planName, positionName }] }`. `lastServed` indica quando ciascuno ha prestato servizio l'ultima volta prima della data di questo piano; `sameDay` indica che cos'altro servono quel giorno. Entrambi sono vuoti quando la posizione non ha un gruppo o il piano non ha una data |
| GET | `/public/calendar?churchId=&personId=&token=` | Public | — | Feed iCalendar (`text/calendar`) delle assegnazioni Accepted di una persona su piani pubblicati con data da 60 giorni fa in poi (fino a 500). Un evento per ogni orario di culto che si applica al team della posizione, oppure altrimenti per ogni orario di tipo `service`; un piano senza orari utilizzabili diventa un evento di tutto il giorno. Il `token` di `GET /my/calendar` è la credenziale e deve corrispondere alla chiesa e alla persona (altrimenti 401) |
| GET | `/public/respond?token=` | Public | — | Pagina HTML di conferma dietro i link Accetta e Rifiuta nelle email di richiesta di servizio. Mostra un pulsante di conferma (e, per un rifiuto, un campo facoltativo per il motivo); nulla cambia finché il modulo non viene inviato. Il `token` firmato e con scadenza è la credenziale: 400 quando non è valido o è scaduto, oppure quando la richiesta è cambiata nel frattempo (persona, posizione, piano o data diversi, oppure il piano è tornato in bozza); 404 quando l'assegnazione non esiste più |
| GET | `/:id` | JWT | — | Ottiene un'assegnazione per ID |
| GET | `/plan/ids?planIds=` | JWT | — | Ottiene le assegnazioni di più piani tramite ID di piano separati da virgole |
| GET | `/plan/:planId` | JWT | — | Ottiene tutte le assegnazioni di un piano |
| POST | `/` | JWT | Plan edit | Crea o aggiorna le assegnazioni (imposta lo stato su "Unconfirmed" per impostazione predefinita) |
| POST | `/accept/:id` | JWT | — | Accetta un'assegnazione (deve essere la persona assegnata o [il suo genitore](#acting-for-a-child)) |
| POST | `/decline/:id` | JWT | — | Rifiuta un'assegnazione (deve essere la persona assegnata o [il suo genitore](#acting-for-a-child)) |
| POST | `/my/calendar/reset` | JWT | — | Emette un nuovo token di calendario per l'utente corrente, che interrompe il funzionamento di tutti i link emessi in precedenza. Restituisce `{ churchId, personId, token }` |
| POST | `/public/respond?token=` | Public | — | Applica la risposta contenuta nel token: imposta l'assegnazione su Accepted o Declined, notifica i leader del ministero e, in caso di rifiuto, salva il campo facoltativo `reason` (fino a 255 caratteri) e riempie la posizione con una sostituzione quando il piano ha `autoReplaceOnDecline`. Restituisce una pagina HTML; stesse regole e errori del token del GET |
| POST | `/signup` | JWT | — | Iscrizione autonoma a una posizione. Corpo: `{ positionId }`. La posizione deve consentire l'iscrizione autonoma e avere posto; crea un'assegnazione Accepted. Respinta con "Signup deadline has passed" una volta superata la scadenza di iscrizione del piano (calcolata a ritroso dal suo primo orario di culto, come sopra) |
| DELETE | `/signup/:id` | JWT | — | Rimuove la propria iscrizione autonoma. Respinta con "Removal deadline has passed" dopo la scadenza di iscrizione del piano |
| DELETE | `/:id` | JWT | Plan edit | Elimina un'assegnazione |

### Esempio: accettare un'assegnazione

```
POST /doing/assignments/accept/assign-123
Authorization: Bearer <token>
```

```json
{
  "id": "assign-123",
  "personId": "person-456",
  "positionId": "pos-789",
  "planId": "plan-abc",
  "status": "Accepted"
}
```

## Date di indisponibilità

Percorso base: `/doing/blockoutDates`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/:id` | JWT | — | Ottiene una data di indisponibilità per ID |
| GET | `/ids?ids=` | JWT | — | Ottiene più date di indisponibilità tramite ID separati da virgole |
| GET | `/my` | JWT | — | Ottiene le date di indisponibilità dell'utente corrente |
| GET | `/upcoming` | JWT | — | Ottiene tutte le prossime date di indisponibilità della chiesa |
| POST | `/` | JWT | Plans.Edit, own record, or [own child's](#acting-for-a-child) | Crea o aggiorna le date di indisponibilità (imposta personId sull'utente corrente se non fornito) |
| DELETE | `/:id` | JWT | Plans.Edit, own record, or [own child's](#acting-for-a-child) | Elimina una data di indisponibilità |

## Preferenze di pianificazione

Percorso base: `/doing/schedulingPreferences`

Un record per persona, letto dal riempimento automatico dei piani: `maxPerMonth` (le persone al loro limite per il mese di calendario del piano vengono saltate), `preferredTimes` (nomi degli orari di culto separati da virgole oppure orari come `9:00`; una persona le cui preferenze non corrispondono a nessuno degli orari del piano viene scelta dopo le altre) e `householdScheduling` (`none`, `together` oppure `apart`: se il riempimento automatico pianifica la persona nello stesso giorno degli altri membri del suo nucleo familiare).

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/my` | JWT | — | Ottiene la preferenza di pianificazione dell'utente corrente |
| GET | `/people?ids=` | JWT | — | Ottiene le preferenze di più persone tramite ID persona separati da virgole (`[]` senza `ids`) |
| GET | `/:id` | JWT | — | Ottiene una preferenza di pianificazione per ID |
| POST | `/` | JWT | Plans.Edit, own record, or [own child's](#acting-for-a-child) | Crea o aggiorna le preferenze di pianificazione (in batch). `personId` ha come predefinito l'utente corrente. Una persona ha un solo record, quindi il salvataggio aggiorna quello esistente |
| DELETE | `/:id` | JWT | Plans.Edit or own record | Elimina una preferenza di pianificazione |

## Attività {#tasks}

Percorso base: `/doing/tasks`

Un'attività con un `workflowId` è una scheda di flusso di lavoro (vedi [Flussi di lavoro](#workflows)). Le schede vengono aggiunte a mano con `/addToWorkflow` e modificate con le azioni `/bulk/...` e `/:id/...` qui sotto. Le azioni sulla scheda da `/:id/moveStep` a `/:id/snooze` restituiscono la scheda aggiornata, 404 quando la scheda non esiste, e 401 quando il chiamante non può modificarla.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | — | Ottiene le attività aperte per l'utente corrente |
| GET | `/:id` | JWT | Can view the task: Tasks.View, or its subject, creator, or assignee (creator and assignee can be one of the caller's groups) | Ottiene un'attività per ID |
| GET | `/:id/contact` | JWT | Can view the card | Informazioni di contatto della persona a cui si riferisce una scheda di flusso di lavoro: `{ personId, displayName, mobilePhone, email }`. Permette a un chiamante assegnato senza accesso a Persone di raggiungere la persona |
| GET | `/open` | JWT | Tasks.View | Ogni attività aperta della chiesa che non è una scheda di flusso di lavoro, per `taskNumber` |
| GET | `/closed` | JWT | — | Ottiene le attività chiuse per l'utente corrente |
| GET | `/timeline?taskIds=` | JWT | — | Ottiene i dati della timeline per le attività tramite ID separati da virgole |
| GET | `/directoryUpdate/:personId` | JWT | Tasks.View or own record | Ottiene l'attività di aggiornamento della rubrica per una persona |
| GET | `/person/:personId` | JWT | Tasks.View | Ogni attività e scheda di flusso di lavoro riguardante una persona, aperte e chiuse, dalla più recente |
| GET | `/cards/my` | JWT | — | Schede di flusso di lavoro aperte assegnate all'utente corrente, ordinate per `dueDate` |
| GET | `/board/:workflowId` | JWT | Tasks.View | Tutto ciò che serve a una bacheca di flusso di lavoro in una sola chiamata: `{ workflow, steps, cards, routes, actions }`. `steps` sono in ordine `sort`, `cards` sono le schede aperte del flusso (per `sort`, poi per `taskNumber`), e `routes` e `actions` sono tutte le route dei passaggi e tutte le azioni dei passaggi del flusso |
| POST | `/` | JWT | Tasks.Edit, or any caller linked to a person for `?type=directoryUpdate` and `?type=accountDeletion` | Crea o aggiorna attività. Aggiungi `?type=directoryUpdate` per gestire le attività di aggiornamento della rubrica (carica automaticamente le foto). Senza Tasks.Edit, una richiesta `directoryUpdate` può solo creare un'attività (un `id` restituisce 401), riguardante il chiamante o un membro del nucleo familiare con ruolo Child quando il chiamante è Head o Spouse di quel nucleo familiare (altrimenti 401; una data di nascita registrata non deve mostrare il figlio di 18 anni o più, né il chiamante come minorenne). Una richiesta `accountDeletion` riguarda sempre il chiamante. Un'attività con un `workflowId` o `stepId` viene rifiutata (400) |
| POST | `/:id/conversation` | JWT | Tasks.Edit or card assignee | Allega la conversazione di note a una scheda. Corpo: `{ conversationId }`. Vince la prima conversazione allegata; le chiamate successive restituiscono la scheda invariata |
| POST | `/loadForGroups` | JWT | Tasks.View | Carica le attività per gruppi specifici. Corpo: `{ groupIds: [], status: "Open" }` |
| POST | `/:id/accountDeletionDecision` | JWT | People.Edit | Decide la richiesta di eliminazione dell'account di un membro (un'attività con `taskType` `accountDeletion`). Corpo: `{ outcome, reason? }`, dove `outcome` è `approved` o `rejected`. Approvare rende anonima la persona e rimuove il suo accesso; rifiutare richiede un `reason` di almeno 10 caratteri. In ogni caso l'attività viene chiusa e il richiedente viene informato. 404 quando l'attività non è una richiesta di eliminazione; 400 quando è già chiusa o il corpo non è valido |
| POST | `/addToWorkflow` | JWT | Tasks.Edit | Aggiunge un soggetto a un flusso di lavoro come scheda. Corpo: `{ workflowId, stepId?, associatedWith: { type, id, label } }` (`type` ha come predefinito `person`). La scheda inizia da `stepId`, oppure dal primo passaggio del flusso, ed esegue le azioni e le route `onEnter` di quel passaggio. Un soggetto che ha già una scheda aperta nel flusso riceve quella scheda invece di una seconda. Restituisce la scheda (`{}` quando il flusso non ha passaggi); 400 per un flusso di conferma del servizio, le cui schede vengono emesse da un piano |
| POST | `/bulkAddToWorkflow` | JWT | Tasks.Edit | Aggiunge più persone a un flusso di lavoro. Corpo: `{ workflowId, stepId?, people: [{ id, label }] }`. Le persone che hanno già una scheda aperta nel flusso vengono saltate. Restituisce le schede create; 400 per un flusso di conferma del servizio |
| POST | `/bulk/moveStep` | JWT | Tasks.Edit or card assignee | Sposta più schede su un passaggio, come fa `/:id/moveStep`. Corpo: `{ ids, stepId }`. Restituisce `{ updated, skipped }` (array di id); una scheda viene saltata quando manca, il chiamante non può modificarla, o `stepId` non è nel suo flusso |
| POST | `/bulk/complete` | JWT | Tasks.Edit or card assignee | Completa più schede senza una route di esito, come fa `/:id/complete`. Corpo: `{ ids }`. Restituisce `{ updated, skipped }` |
| POST | `/bulk/reassign` | JWT | Tasks.Edit or card assignee | Riassegna più schede. Corpo: `{ ids, assignedToType, assignedToId, assignedToLabel }`. Restituisce `{ updated, skipped }` |
| POST | `/bulk/snooze` | JWT | Tasks.Edit or card assignee | Posticipa più schede. Corpo: `{ ids, days }` oppure `{ ids, until }`, come per `/:id/snooze`. Restituisce `{ updated, skipped }`; con una data di posticipo non valida, ogni id torna in `skipped` |
| POST | `/:id/moveStep` | JWT | Tasks.Edit or card assignee | Sposta una scheda su un altro passaggio del suo flusso. Corpo: `{ stepId }` (400 quando il passaggio non è nel flusso della scheda). È uno spostamento manuale: le azioni e le route `onEnter` del passaggio non vengono eseguite, ma si applicano comunque la sua data di scadenza e, per una scheda senza assegnatario, il suo assegnatario predefinito |
| POST | `/:id/skip` | JWT | Tasks.Edit or card assignee | Sposta manualmente una scheda sul passaggio successivo in ordine `sort`. La scheda viene restituita invariata quando non c'è un passaggio successivo |
| POST | `/:id/sendBack` | JWT | Tasks.Edit or card assignee | Sposta manualmente una scheda sul passaggio precedente. La scheda viene restituita invariata quando non c'è un passaggio precedente |
| POST | `/:id/complete` | JWT | Tasks.Edit, card assignee, or [their parent](#acting-for-a-child) | Completa il passaggio corrente di una scheda. Corpo: `{ routeId? }`. Con l'id di una route del passaggio corrente della scheda, la scheda la segue: verso il `targetStepId` della route (eseguendo le azioni e le route `onEnter` di quel passaggio), oppure, per un `targetWorkflowId`, la scheda viene chiusa e una nuova scheda per lo stesso soggetto inizia in quel flusso. Senza route, o con una route senza destinazione, la scheda viene chiusa. Una scheda di conferma del servizio non viene chiusa in questo modo: resta aperta, posticipata fino alla scadenza della risposta, finché il volontario non risponde |
| POST | `/:id/remove` | JWT | Tasks.Edit or card assignee | Chiude una scheda senza eseguire route o azioni, e registra `Removed` nella sua cronologia. Usalo per togliere una scheda da una bacheca; `DELETE /:id` rifiuta le schede di flusso di lavoro |
| POST | `/:id/reassign` | JWT | Tasks.Edit or card assignee | Riassegna una scheda. Corpo: `{ assignedToType, assignedToId, assignedToLabel }`. La modifica viene registrata nella cronologia della scheda, e una persona appena assegnata riceve una notifica, a meno che non si sia assegnata la scheda da sola |
| POST | `/:id/pin` | JWT | Tasks.Edit or card assignee | Fissa o sblocca l'assegnazione di una scheda. Corpo: `{ pinned }` (predefinito true). Finché è fissata, l'assegnatario predefinito di un passaggio non viene applicato quando la scheda vi entra |
| POST | `/:id/snooze` | JWT | Tasks.Edit or card assignee | Posticipa una scheda. Corpo: `{ days }` (un numero positivo) oppure `{ until }` (una data-ora futura, usata quando vengono inviati entrambi); 400 `Invalid snooze date` altrimenti. Imposta `snoozedUntil`, e la persona assegnata riceve una notifica quando il posticipo termina |
| DELETE | `/:id` | JWT | Tasks.Edit | Elimina in modo permanente un'attività semplice (404 se non trovata). Le schede di flusso di lavoro e le richieste di eliminazione dell'account vengono rifiutate con 400: chiudi una scheda con `POST /:id/remove`, e risolvi una richiesta di eliminazione con `POST /:id/accountDeletionDecision` |

## Flussi di lavoro {#workflows}

Percorso base: `/doing/workflows`

I flussi di lavoro hanno sostituito le automazioni precedenti: gli endpoint `/doing/automations` e `/doing/actions` non esistono più, e un'automazione pianificata è ora un trigger di flusso di lavoro di tipo `schedule`. I pezzi si incastrano così:

- Un **flusso di lavoro** è una bacheca composta da **passaggi** ordinati (le sue colonne). I flussi di lavoro possono essere raggruppati in una **categoria di flusso di lavoro**.
- Una **scheda** è un'attività con un `workflowId` e uno `stepId`, relativa a un soggetto (di solito una persona, in `associatedWithType` e `associatedWithId`). Le schede si aggiungono e si spostano con le azioni sulle schede descritte in [Attività](#tasks); `POST /doing/tasks` le rifiuta.
- Un passaggio ha **azioni del passaggio**, eseguite in ordine `sort` quando una scheda entra nel passaggio (inviare un'email o un SMS, attendere alcuni giorni, aggiungere la persona a un gruppo, creare un'attività, richiamare un webhook e così via), e **route del passaggio**, che decidono dove va la scheda dopo. Le route `onEnter` la fanno avanzare automaticamente, sempre oppure quando la persona corrisponde alle condizioni della route. Le route `onComplete` sono gli esiti che un chiamante sceglie quando completa la scheda; una porta a un altro passaggio, a un altro flusso, oppure chiude la scheda.
- I **trigger di flusso di lavoro** aggiungono schede automaticamente. Un trigger `event` si attiva su un'attività altrove nell'API (una persona creata, una donazione, l'invio di un modulo, l'adesione a un gruppo e altri) e la filtra con un albero di condizioni memorizzato nel trigger. Un trigger `schedule` viene valutato poco dopo la mezzanotte nel fuso orario della chiesa e aggiunge ogni persona che corrisponde alle sue **condizioni**, raggruppate con AND/OR tramite **congiunzioni**. Le route dei passaggi `personMatch` usano le stesse condizioni e congiunzioni.
- Ogni volta che un trigger aggiunge una scheda registra un'**esecuzione** (`pending`, `success`, `failed` oppure `paused`). Un tentativo fallito viene ripetuto automaticamente, fino a 6 tentativi in tutto, e le esecuzioni possono essere ritentate, messe in pausa e riprese a mano.

Un flusso di lavoro il cui `workflowType` è `assignmentConfirmation` è un flusso di conferma del servizio. Le sue schede vengono emesse da un piano, una per assegnazione (`POST /doing/plans/:id/issueRequests`), e si chiudono quando il volontario accetta o rifiuta, quando la richiesta viene modificata o ritirata, o quando scade la sua scadenza per la risposta.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | Tasks.View | Elenca tutti i flussi di lavoro della chiesa, per `sort` e poi per nome |
| GET | `/:id` | JWT | Tasks.View | Ottiene un flusso di lavoro per ID |
| GET | `/:id/report` | JWT | Tasks.View | Report della bacheca: `{ stepCounts, overdue, throughput }`. `stepCounts` sono le schede aperte per passaggio (`[{ stepId, count }]`), `overdue` sono le schede aperte oltre la loro `dueDate` e non posticipate (la scadenza più vicina per prima), e `throughput` sono le schede chiuse per giorno negli ultimi 30 giorni (`[{ day, count }]`) |
| GET | `/templates` | JWT | Tasks.Admin | Modelli iniziali per nuovi flussi di lavoro: `[{ key, name, description, workflowType?, steps }]` |
| POST | `/` | JWT | Tasks.Admin | Crea o aggiorna flussi di lavoro (in batch). Campi: `name`, `categoryId`, `active`, `sort`, `workflowType`. `workflowType` deve essere vuoto oppure `assignmentConfirmation`, e non può essere cambiato una volta che il flusso esiste (400) |
| POST | `/fromTemplate` | JWT | Tasks.Admin | Crea un flusso di lavoro da un modello iniziale, con i passaggi, le azioni dei passaggi e le route del modello. Corpo: `{ templateKey, name? }`. 404 per una chiave sconosciuta. Il modello `assignmentConfirmation` invia SMS, quindi richiede anche Texting.Send (401) |
| POST | `/:id/duplicate` | JWT | Tasks.Admin | Copia un flusso di lavoro, con nome dell'originale più `(copy)`, con i suoi passaggi e le azioni dei passaggi. Le route dei passaggi e le loro condizioni vengono copiate solo per un flusso di conferma del servizio; trigger e schede non vengono mai copiati. Restituisce il nuovo flusso; 404 se l'origine non è trovata, e 401 se il chiamante non ha l'autorizzazione per una delle sue [azioni dei passaggi](#workflow-step-actions) |
| DELETE | `/:id` | JWT | Tasks.Admin | Elimina un flusso di lavoro con i suoi trigger, passaggi, azioni dei passaggi e route dei passaggi. Le sue schede aperte vengono chiuse, non eliminate |

## Categorie di flusso di lavoro

Percorso base: `/doing/workflowCategories`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | Tasks.View | Elenca le categorie di flusso di lavoro, per `sort` e poi per nome |
| GET | `/:id` | JWT | Tasks.View | Ottiene una categoria di flusso di lavoro per ID |
| POST | `/` | JWT | Tasks.Admin | Crea o aggiorna categorie di flusso di lavoro (in batch). Campi: `name`, `sort` |
| DELETE | `/:id` | JWT | Tasks.Admin | Elimina una categoria di flusso di lavoro. I flussi di lavoro che la citano restano come sono |

## Passaggi del flusso di lavoro

Percorso base: `/doing/workflowSteps`

Un passaggio appartiene a un flusso di lavoro (`workflowId`) e ha un `name`, un `sort`, `instructions` facoltativi, un assegnatario predefinito (`defaultAssignToType`, `defaultAssignToId`, `defaultAssignToLabel`) assegnato a una scheda senza assegnatario che entra nel passaggio, e `expectedResponseDays`, che imposta la data di scadenza della scheda all'ingresso.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/workflow/:workflowId` | JWT | Tasks.View | Elenca i passaggi di un flusso di lavoro in ordine `sort` |
| GET | `/:id` | JWT | Tasks.View | Ottiene un passaggio per ID |
| POST | `/` | JWT | Tasks.Admin | Crea o aggiorna passaggi (in batch) |
| DELETE | `/:id` | JWT | Tasks.Admin | Elimina un passaggio e le sue azioni. Le schede aperte nel passaggio passano al primo passaggio rimasto del flusso, oppure vengono chiuse quando non ne resta alcuno; le schede di conferma del servizio nel passaggio vengono chiuse |

## Route dei passaggi del flusso di lavoro

Percorso base: `/doing/workflowStepRoutes`

Una route appartiene a un passaggio (`stepId`, con il suo `workflowId`) e ha un `trigger` (`onEnter` o `onComplete`), un `kind` (`always`, `personMatch` oppure `outcome`), una `label` e un `sort`. Il suo obiettivo è `targetStepId` per spostarsi all'interno del flusso, `targetWorkflowId` (solo `onComplete`) per passare il soggetto a un altro flusso, oppure nessuno dei due per chiudere la scheda. Quando una scheda entra in un passaggio, le sue route `onEnter` vengono verificate in ordine `sort` e si segue la prima che corrisponde.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/step/:stepId` | JWT | Tasks.View | Elenca le route di un passaggio in ordine `sort` |
| GET | `/workflow/:workflowId` | JWT | Tasks.View | Elenca ogni route di un flusso di lavoro |
| POST | `/` | JWT | Tasks.Admin | Crea o aggiorna route (in batch). Salvare una route `personMatch` crea anche la sua congiunzione radice (`groupType` `and`) quando non ne ha una, pronta per le condizioni |
| DELETE | `/:id` | JWT | Tasks.Admin | Elimina una route con le sue condizioni e congiunzioni |

## Azioni dei passaggi del flusso di lavoro {#workflow-step-actions}

Percorso base: `/doing/workflowStepActions`

Un'azione appartiene a un passaggio (`stepId`) e ha un `sort`, un `actionType` e `config`, una stringa JSON le cui chiavi dipendono dal tipo:

- `delay`: `days`. Mette in pausa la scheda; le restanti azioni del passaggio vengono eseguite quando l'attesa termina.
- `addNote`: `note`.
- `sendEmail`: `templateId`, `subject`. `sendText`: `message`. Entrambe vanno alla persona della scheda.
- `addToGroup`, `removeFromGroup`, `recordAttendance`: `groupId`, `groupLabel`.
- `addToWorkflow`: `workflowId`, `stepId`, `workflowLabel`.
- `setField`: `field`, `value`, `fieldLabel`.
- `createTask`: `title`, `description`, `dueDays`, `assignedToType`, `assignedToId`, `assignedToLabel`.
- `notifyPerson`: `personId`, `personLabel`, `message`.
- `webhook`: `url`. Invia `{ cardId, workflowId, stepId, personId, personName }` come JSON.
- `sendAssignmentRequest` (solo flussi di conferma del servizio): `channel` (`email` oppure `sms`), `message`.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/step/:stepId` | JWT | Tasks.View | Elenca le azioni di un passaggio in ordine `sort` |
| GET | `/workflow/:workflowId` | JWT | Tasks.View | Elenca le azioni di ogni passaggio di un flusso di lavoro |
| POST | `/` | JWT | Tasks.Admin | Crea o aggiorna azioni dei passaggi (in batch). 404 quando lo `stepId` di un'azione non viene trovato; 400 quando `config` non è un JSON valido. `sendAssignmentRequest` è accettata solo in un flusso di conferma del servizio, richiede un `channel` di `email` o `sms` (400), e con `sms` richiede anche Texting.Send (401). Questi flussi rifiutano `sendEmail`, `sendText` e `addToWorkflow` (400) |
| DELETE | `/:id` | JWT | Tasks.Admin | Elimina un'azione di passaggio |

## Trigger dei flussi di lavoro

Percorso base: `/doing/workflowTriggers`

Un trigger ha un `name`, un `triggerKind` (`event`, predefinito, oppure `schedule`), il `workflowId` a cui aggiunge schede e un `stepId` facoltativo da cui iniziare (altrimenti il primo passaggio del flusso). Un trigger `event` ha anche un `eventType` e `conditions`, una stringa JSON che contiene un albero di filtro: nodi di gruppo, `{ type: "group", conjunction, children }` con una `conjunction` di `AND` o `OR`, e nodi di condizione, `{ type: "condition", field, operator, value }`, il cui `operator` è uno tra `=`, `!=`, `contains`, `>`, `<`, `>=`, `<=`, `in` o `notIn`. `GET /fields` elenca i tipi di evento e i campi che ciascuno offre. Un trigger `schedule` ha `recurs` (`daily`, `weekly`, `monthly` oppure `yearly`), che limita ogni persona a una scheda dal trigger per periodo, oppure a una sola scheda in assoluto quando è vuoto; le sue condizioni sono le [Condizioni](#conditions) raggruppate per [Congiunzioni](#conjunctions). Con `oncePerSubject` (predefinito true) un soggetto che ha mai avuto una scheda nel flusso non viene aggiunto di nuovo; `allowRepeatAfterClose` (predefinito false) lo limita ai soggetti con una scheda aperta. `active` ha come predefinito true.

Un'esecuzione è `{ id, triggerId, workflowId, subjectType, subjectId, subjectLabel, eventType, status, attemptCount, nextAttemptAt, lastError, dateCreated, dateCompleted }`, dove `eventType` è l'evento di origine, `schedule` oppure `runNow`.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | Tasks.View | Elenca tutti i trigger della chiesa, per nome |
| GET | `/workflow/:workflowId` | JWT | Tasks.View | Elenca i trigger che aggiungono schede a un flusso di lavoro |
| GET | `/fields` | JWT | Tasks.View | I tipi di evento che un trigger `event` può usare e i campi che le sue condizioni possono verificare: `[{ eventType, label, recordType, fields: [{ key, label, type, options?, optionsSource? }] }]` |
| GET | `/:id/executions` | JWT | Tasks.View | Le 100 esecuzioni più recenti di un trigger, dalla più recente |
| GET | `/executions/workflow/:workflowId` | JWT | Tasks.View | Le 200 esecuzioni più recenti di un flusso di lavoro, dalla più recente |
| GET | `/check` | Internal | — | Esegue ora ogni trigger `schedule` attivo, per tutte le chiese. Un ripiego server-to-server per il timer pianificato, protetto dall'header della chiave API interna (401 senza). Restituisce `{ success: true }` |
| POST | `/` | JWT | Tasks.Admin | Crea o aggiorna trigger (in batch). Aggiungere un trigger per un evento `donation.` o `subscription.`, o farne puntare uno a un altro flusso di lavoro, richiede anche Donations.View (401 senza di essa). Salvare un trigger `schedule` crea anche la sua congiunzione radice (`groupType` `and`) quando non ne ha una |
| POST | `/:id/runNow` | JWT | Tasks.Admin | Applica un trigger a tutti quelli che corrispondono in questo momento. Un trigger `schedule` esegue le sue condizioni con le sue solite regole di una volta per periodo e una volta per persona. Un trigger `event` è supportato per `person.created` e `person.updated` (tutti quelli che corrispondono alle sue condizioni) e per `group.member.added` e `list.member.added` (membri attuali del gruppo o della lista indicati nelle sue condizioni), saltando chiunque abbia mai avuto una scheda nel flusso. Restituisce `{ created, skipped }`; 400 con `{ error }` per qualsiasi altro tipo di evento o per una condizione di gruppo o lista mancante; 404 se non trovato |
| POST | `/:id/pauseAll` | JWT | Tasks.Admin | Disattiva un trigger e mette in pausa le sue esecuzioni in attesa. Restituisce il trigger; 404 se non trovato |
| POST | `/:id/resumeAll` | JWT | Tasks.Admin | Riattiva un trigger e riporta le sue esecuzioni in pausa in attesa, scadute subito. Restituisce il trigger; 404 se non trovato |
| POST | `/executions/:id/retry` | JWT | Tasks.Admin | Riprova ora un'esecuzione e la restituisce con il suo nuovo stato. 404 se non trovata; 400 quando è già riuscita o il suo trigger è stato eliminato |
| POST | `/executions/:id/pause` | JWT | Tasks.Admin | Mette in pausa un'esecuzione in attesa perché non venga ritentata. 404 se non trovata; 400 quando non è in attesa |
| POST | `/executions/:id/resume` | JWT | Tasks.Admin | Riporta un'esecuzione in pausa in attesa, scaduta subito. 404 se non trovata; 400 quando non è in pausa |
| DELETE | `/:id` | JWT | Tasks.Admin | Elimina un trigger con le sue condizioni e congiunzioni |

## Condizioni {#conditions}

Percorso base: `/doing/conditions`

Una condizione è un singolo test nell'albero delle condizioni di un trigger di flusso di lavoro `schedule` o di una route di passaggio `personMatch`. Appartiene a una congiunzione (`conjunctionId`) e ha un `field`, `fieldData`, `operator`, `value` e `label`. `field` è `today` (un test sulla data corrente della chiesa; `fieldData`, una stringa JSON, può impostare `datePart` su `dayOfMonth`, `dayOfWeek` o `month`), `giving` (donatori regolari che hanno smesso di donare; `fieldData` imposta `regularWeeks`, `minWeeks` e `lapsedWeeks`), oppure un campo della persona verificato dal modulo membership, dove `value` può essere un token relativo come `{currentMonth}`. Salvare o eliminare una condizione il cui `field` è `giving` richiede Donations.View oltre a Tasks.Admin.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/:id` | JWT | Tasks.View | Ottiene una condizione per ID |
| GET | `/trigger/:id` | JWT | Tasks.View | Ottiene tutte le condizioni di un trigger di flusso di lavoro |
| GET | `/stepRoute/:id` | JWT | Tasks.View | Ottiene tutte le condizioni di una route di passaggio |
| POST | `/` | JWT | Tasks.Admin, plus Donations.View for a `giving` condition | Crea o aggiorna condizioni |
| DELETE | `/:id` | JWT | Tasks.Admin, plus Donations.View for a `giving` condition | Elimina una condizione |

## Congiunzioni {#conjunctions}

Percorso base: `/doing/conjunctions`

Le congiunzioni raggruppano le condizioni in un albero. Ognuna appartiene a esattamente un proprietario, un trigger di flusso di lavoro (`triggerId`) oppure una route di passaggio (`stepRouteId`), e può annidarsi sotto un'altra congiunzione (`parentId`; la radice non ne ha). Un `groupType` di `OR` corrisponde alle persone che soddisfano una qualsiasi delle sue condizioni e dei suoi gruppi figli; qualsiasi altro valore richiede tutte.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/:id` | JWT | Tasks.View | Ottiene una congiunzione per ID |
| GET | `/trigger/:id` | JWT | Tasks.View | Ottiene tutte le congiunzioni di un trigger di flusso di lavoro |
| GET | `/stepRoute/:id` | JWT | Tasks.View | Ottiene tutte le congiunzioni di una route di passaggio |
| POST | `/` | JWT | Tasks.Admin | Crea o aggiorna congiunzioni |
| DELETE | `/:id` | JWT | Tasks.Admin | Elimina una congiunzione |

## Autorizzazioni dei provider di contenuti

Percorso base: `/doing/contentProviderAuths`

Gestisce i record di autenticazione OAuth per i provider di contenuti esterni (ad esempio le integrazioni con software di presentazione).

`accessToken` e `refreshToken` sono cifrati a riposo con `EncryptionHelper` e decifrati alla lettura. L'API restituisce `accessToken` come token in chiaro e lascia `refreshToken` fuori da ogni risposta; i client lo rinnovano tramite `POST /refresh`. I record salvati prima della cifratura contengono testo in chiaro (che non contiene mai `|`); vengono letti così come sono e cifrati la volta successiva in cui vengono salvati.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | Plans.Edit | Elenca tutte le autorizzazioni dei provider di contenuti |
| GET | `/:id` | JWT | Plans.Edit | Ottiene un'autorizzazione del provider di contenuti per ID |
| GET | `/ids?ids=` | JWT | Plans.Edit | Ottiene più autorizzazioni dei provider di contenuti tramite ID separati da virgole |
| GET | `/ministry/:ministryId` | JWT | Plans.Edit | Ottiene tutte le autorizzazioni dei provider di contenuti di un ministero |
| GET | `/ministry/:ministryId/:providerId` | JWT | Plans.Edit | Ottiene il record di autorizzazione per un ministero e un provider specifici |
| GET | `/church` | JWT | Plans.Edit | Elenca le connessioni a livello di chiesa, i record senza `ministryId` |
| GET | `/church/:providerId` | JWT | Plans.Edit | Ottiene la connessione a livello di chiesa per un provider |
| POST | `/` | JWT | Plans.Edit | Crea o aggiorna autorizzazioni dei provider di contenuti |
| POST | `/church/:providerId` | JWT | Plans.Edit | Crea o sostituisce la connessione a livello di chiesa per un provider. Corpo: `{ accessToken, refreshToken?, tokenType?, expiresAt?, scope? }`. `accessToken` è obbligatorio (400); un `refreshToken` omesso mantiene quello memorizzato, e `tokenType` ha come predefinito `Bearer` |
| POST | `/exchange` | JWT | Plans.Edit | Completa l'accesso OAuth (PKCE) del provider sul server e memorizza i token. Corpo: `{ providerId, code, codeVerifier, redirectUri, ministryId? }`. Salva nella connessione di quel ministero quando viene inviato `ministryId`, altrimenti in quella a livello di chiesa, sostituendo ciò che era memorizzato. 400 quando manca un parametro, il provider non supporta lo scambio del codice, oppure lo scambio non riesce |
| POST | `/refresh` | JWT | Plans.Edit | Restituisce una connessione con un token di accesso utilizzabile, rinnovandolo prima se è scaduto. Corpo: `{ providerId, ministryId? }`. I client la usano per rinnovare i token perché le risposte di questo controller escludono `refreshToken`. 404 `Not linked` quando non c'è una connessione; 400 quando non può essere rinnovata |
| DELETE | `/:id` | JWT | Plans.Edit | Elimina un'autorizzazione del provider di contenuti |

## Proxy del provider

Percorso base: `/doing/providerProxy`

Inoltra le richieste ai provider di contenuti esterni (ad esempio ProPresenter, EasyWorship). Gestisce automaticamente il rinnovo dei token quando scadono.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| POST | `/browse` | JWT | Plans.Edit | Sfoglia i file del provider di contenuti. Corpo: `{ ministryId, providerId, path }` |
| POST | `/getPresentations` | JWT | Plans.Edit | Ottiene le presentazioni da un provider di contenuti. Corpo: `{ ministryId, providerId, path }` |
| POST | `/getPlaylist` | JWT | Plans.Edit | Ottiene una playlist da un provider di contenuti. Corpo: `{ ministryId, providerId, path, resolution }` |
| POST | `/getInstructions` | JWT | Plans.Edit | Ottiene le istruzioni per un elemento di contenuto. Corpo: `{ ministryId, providerId, path }` |
| POST | `/getExpandedInstructions` | JWT | Plans.Edit | Ottiene le istruzioni espanse per un elemento di contenuto. Corpo: `{ ministryId, providerId, path }` |

## Schermi

Percorso base: `/doing/screens`

Gli schermi per la segnaletica sono i dispositivi della chiesa registrati con l'app FreePlay. Uno schermo riproduce il programma del gruppo di schermi a cui è assegnato (il `contentType` del dispositivo è `freeplayScreen` e il suo `contentId` è l'ID del gruppo di schermi). Le due rotte del dispositivo vengono chiamate dallo schermo stesso e si autenticano con il segreto del dispositivo nell'header `x-device-secret`.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | Plans.Edit | Elenca i dispositivi FreePlay della chiesa: `{ id, deviceId, label, deviceInfo, registrationDate, lastActiveDate, contentType, contentId, screenGroupId, screenGroupName, status }`. `screenGroupId` e `screenGroupName` sono impostati per un dispositivo assegnato a un gruppo di schermi; `status` è il suo ultimo rapporto inviato a `POST /status/:deviceId` |
| GET | `/timeZone` | JWT | Plans.Edit | `{ timeZone }`: il fuso orario in cui vengono lette le ore del programma (quello della chiesa, altrimenti quello del suo campus, altrimenti `America/New_York`) |
| GET | `/manifest/:deviceId` | Public | — | Il manifesto di riproduzione che uno schermo scarica: `{ timeZone, screenGroupName, generatedAt, rev, validUntil, fallbackTitle, fallback, occurrences }`. `occurrences` è il programma del gruppo di schermi per i prossimi 7 giorni con le sovrapposizioni risolte (`[{ id, title, start, end, endBehavior, items }]`), `fallback` sono gli elementi della playlist predefinita del gruppo, e `rev` è un hash del contenuto per rilevare le modifiche. Ogni elemento ha `cacheKey`, `title`, `mediaType`, `seconds`, `loopVideo`, `url`, `headers` di richiesta facoltativi, e `resolve` (`url`, oppure `lan` per i contenuti che lo schermo trova sulla sua rete locale). Richiede l'header `x-device-secret` (401); 404 quando il dispositivo non è assegnato a un gruppo di schermi o il gruppo non esiste più |
| POST | `/status/:deviceId` | Public | — | Segnala lo stato di uno schermo. Il corpo JSON viene memorizzato come `status` del dispositivo e il suo `lastActiveDate` viene aggiornato. Richiede l'header `x-device-secret` (401) |

## Prontezza degli schermi {#screen-readiness}

Percorso di base: `/doing/screenReadiness`

Impostazioni per l'email facoltativa del sabato che elenca gli schermi non pronti per la domenica.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | `{ enabled, personIds, people }`. `people` elenca chi può essere scelto, come `[{ id, displayName }]`: tutti quelli con Plans.Edit, gli amministratori della chiesa e il chiamante |
| POST | `/` | JWT | Plans.Edit | Salva le impostazioni. Corpo: `{ enabled, personIds }`. Gli id che non sono in `people` vengono scartati. Restituisce `{ enabled, personIds }` salvati; `400` quando `enabled` è true e non rimane nessuno |

## Gruppi di schermi

Percorso base: `/doing/screenGroups`

Un gruppo di schermi è un insieme di schermi che condividono un unico programma. `defaultPlaylistId` indica la playlist di ripiego del gruppo, restituita come `fallback` nel manifesto dello schermo.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | Plans.Edit | Elenca i gruppi di schermi, per nome |
| GET | `/:id` | JWT | Plans.Edit | Ottiene un gruppo di schermi per ID |
| POST | `/` | JWT | Plans.Edit | Crea o aggiorna gruppi di schermi (in batch). Campi: `name`, `defaultPlaylistId` |
| DELETE | `/:id` | JWT | Plans.Edit | Elimina un gruppo di schermi e le sue voci di programma |

## Playlist

Percorso base: `/doing/playlists`

Una playlist è un elenco ordinato e con nome di `items` multimediali, ciascuno `{ id, title, mediaType, thumbnail, url, seconds, loopVideo, providerId, providerPath, fileId }` con un `mediaType` di `video`, `image` oppure `audio`.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | Plans.Edit | Elenca le playlist, per nome |
| GET | `/:id` | JWT | Plans.Edit | Ottiene una playlist per ID |
| POST | `/` | JWT | Plans.Edit | Crea o aggiorna playlist (in batch). Campi: `name`, `items`; il server imposta `updatedAt` |
| DELETE | `/:id` | JWT | Plans.Edit | Elimina una playlist |

## Voci del programma

Percorso base: `/doing/scheduleEntries`

Una voce del programma inserisce contenuti nel calendario di un gruppo di schermi (`screenGroupId`). `targetType` è `playlist` (`targetId` è l'ID di una playlist), `planType` (`targetId` è l'ID di un tipo di piano, e lo schermo riproduce il piano attuale di quel tipo di piano), oppure `providerFolder` (`providerId` e `providerPath`). `start` e `end` sono orari dell'orologio nel fuso orario della chiesa, scritti come `YYYY-MM-DDTHH:mm:ss` senza offset. `recurrenceRule` è una stringa RRULE iCalendar (una regola che si ripete più spesso che giornalmente viene riprodotta una sola volta), e `exceptionDates` elenca le date da saltare. `endBehavior` è `loop` (predefinito), `fallback` oppure `teacherPaced`; il vecchio `holdLast` viene riprodotto come `teacherPaced`. `enabled` ha come predefinito true. Dove le voci si sovrappongono, viene riprodotta quella iniziata più tardi.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | Plans.Edit | Elenca tutte le voci del programma della chiesa, per `start` |
| GET | `/group/:screenGroupId` | JWT | Plans.Edit | Elenca le voci del programma di un gruppo di schermi, per `start` |
| GET | `/:id` | JWT | Plans.Edit | Ottiene una voce del programma per ID |
| POST | `/` | JWT | Plans.Edit | Crea o aggiorna voci del programma (in batch) |
| DELETE | `/:id` | JWT | Plans.Edit | Elimina una voce del programma |

## Pagine correlate

- [Endpoint Membership](./membership.md) — Persone, gruppi, ruoli e permessi
- [Endpoint Presenze](./attendance.md) — Tracciamento di culti e visite
- [Struttura del modulo](../module-structure.md) — Schemi di organizzazione del codice
