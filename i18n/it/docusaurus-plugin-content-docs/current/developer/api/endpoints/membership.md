---
title: "Endpoint Membership"
description: "Riferimento degli endpoint dell'API Membership di ChurchApps: persone, nuclei familiari, gruppi, liste, campi personalizzati, ruoli, moduli, impostazioni, domini, webhook e registri di controllo, con regole di autenticazione e permessi."
---

# Endpoint Membership

<div class="article-intro">

Il modulo Membership gestisce persone, chiese, campus, gruppi, nuclei familiari, liste salvate, campi personalizzati delle persone, ruoli, permessi, moduli e impostazioni. È il modulo più grande e fornisce il livello di identità e autorizzazione di base per tutti gli altri moduli. Include anche gli strumenti di amministrazione a livello di chiesa: domini e siti, webhook, registro di controllo, lotti annullabili, esportazione e cancellazione GDPR e i controlli di stato del server.

</div>

**Percorso base:** `/membership`

## Persone {#people}

Percorso base: `/membership/people`

Nelle righe che indicano **Member**, un chiamante senza People.View viene ammesso in base all'impostazione `directoryVisibility` della chiesa: `Members` (predefinita) ammette lo stato di appartenenza Member o Staff, `Regular Attendees` aggiunge Regular Attendee, `Everyone` aggiunge Visitor, e `Staff` non ammette nessuno.

Un chiamante ammesso come **Member** che non ha anche People.Edit ottiene i campi della rubrica solo dalle route che elencano o cercano persone: `id`, `name`, `contactInfo`, `photo`, `photoUpdated`, `membershipStatus`, `householdId`, `householdRole` e `allowDirectMessages`. `contactInfo` esclude tutto ciò che la persona nasconde, e una ricerca per email o telefono non corrisponde a un valore che il chiamante non può vedere.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | People.View or Member | Elenca tutte le persone della chiesa. I chiamanti senza People.View o People.Edit ricevono solo i campi della rubrica. Ogni persona che ha un nucleo familiare riporta anche `householdOrder`, la sua posizione al suo interno contando da 0: capofamiglia, coniuge, figli, poi tutti gli altri, ciascuno dal più anziano e poi per nome. Viene calcolato dalle persone restituite e non viene mai salvato, così i client possono ordinare una famiglia senza le date di nascita |
| GET | `/list?pageSize=` | JWT | People.View or Member | Persone in ordine alfabetico (cognome, poi nome). `pageSize` limita il numero di risultati; ometterlo o inviare `0` per tutti. I chiamanti senza People.View hanno bisogno dell'accesso alla rubrica e ricevono la vista della rubrica: le persone che hanno rifiutato e chiunque sia fuori dal livello `directoryVisibility` della chiesa vengono esclusi, e i campi di contatto che il chiamante non può vedere vengono rimossi |
| GET | `/:id` | JWT | People.View or own record | Ottiene una persona per ID (include le risposte ai moduli) |
| GET | `/:id/household` | JWT | People.View or Member | Il nucleo della persona così come lo elenca la rubrica: `[{ id, name: { display }, photo, photoUpdated, membershipStatus, householdRole }]`. `[]` quando la persona non ha un nucleo o non è elencata nella rubrica |
| GET | `/ids?ids=` | JWT | People.View, Member, or People.ViewNames | Ottiene più persone tramite ID separati da virgole. I chiamanti con People.ViewNames senza People.View ricevono il modello base, con le persone che hanno rifiutato escluse (tranne il chiamante) |
| GET | `/basic?ids=` | JWT | — | Ottiene le informazioni di base (solo nome) per più persone |
| GET | `/names?ids=` | JWT | Any church permission | `[{ id, name: { display, first, last }, photo }]`, ordinato per cognome e poi per nome, per gli ID separati da virgole che il chiamante già possiede, così i ruoli senza People.View (donazioni, presenze) possono etichettare le persone. Nessuna ricerca, nessun filtro della rubrica |
| POST | `/names` | JWT | Any church permission | Uguale a `GET /names`. Corpo: `{ peopleIds }` (oppure `{ ids }`) |
| GET | `/recent` | JWT | People.View, Member, or People.ViewNames | Persone aggiunte di recente. I chiamanti con People.ViewNames senza People.View (anche i membri con accesso alla rubrica) ricevono il modello base (`id`, `name.display`, `photo`, `membershipStatus`) con le persone che hanno rifiutato escluse |
| GET | `/guest-register/options?churchId=` | Public | — | Elenco di controllo per la registrazione ospiti tramite QR: restituisce `{ email, phone, address, birthDate, gender, maritalStatus, grade, comments }`, ciascuno `"off"`, `"optional"` o `"required"` (letto dall'impostazione pubblica `guestRegistrationFields`; valori mancanti o malformati ricadono su email/telefono facoltativi, gli altri disattivati). Richiede `enableQRGuestRegistration` a meno che la richiesta non porti un token di sito/chiesa corrispondente; limitato per frequenza (429) |
| GET | `/search?term=&email=` | JWT | People.View, Member, or People.ViewNames | Cerca persone per nome o email (fino a 100, ordinate per cognome e poi per nome). I chiamanti con People.ViewNames senza People.View (anche i membri con accesso alla rubrica) ricevono una ricerca per nome che restituisce il modello base; una ricerca per `email` restituisce `[]` |
| GET | `/search/phone?number=` | JWT | People.View or Member | Cerca per numero di telefono |
| GET | `/search/group?groupId=` | JWT | People.View or Member | Ottiene le persone di un gruppo specifico. `401` a meno che il chiamante non abbia GroupMembers.View o non appartenga al gruppo |
| GET | `/household/:householdId` | JWT | People.View, People.Edit, Attendance.Checkin, or own household | Ottiene tutte le persone di un nucleo familiare. Un chiamante con Attendance.Checkin ma senza nessuno dei due permessi sulle persone riceve il modello del check-in (nome, foto, `membershipStatus`, `householdId`, `householdRole`, `birthDate`, `grade`, `nametagNotes`). Chiunque altro senza People.View o People.Edit può leggere solo il proprio nucleo familiare (altrimenti 401) |
| GET | `/attendance` | JWT | People.Edit | Carica i partecipanti con filtri (campusId, serviceId, serviceTimeId, groupId, categoryName, startDate, endDate) |
| GET | `/demographics` | JWT | People.View | Conteggi delle persone della chiesa: `{ total, ageGroups, membershipStatus, gender, maritalStatus, campus }`. `ageGroups` ha una voce `{ group, female, male, unassigned }` per ogni fascia d'età (da `0-3` a `65+`, conteggiando solo le persone con una data di nascita). Le altre sono elenchi `{ name, count }` (`campus` include anche l'`id` del campus), con i valori vuoti conteggiati come `Unassigned` |
| GET | `/possibleDuplicates` | JWT | People.Edit | Ricerca a livello di chiesa di record probabilmente duplicati. Restituisce fino a 100 coppie come `{ person1, person2, matchedOn }`, dove `matchedOn` elenca `email`, `phone` e/o `nameBirthDate` (stesso nome, cognome e data di nascita). Le corrispondenze per email e telefono richiedono anche lo stesso nome, e un valore condiviso da più di sei persone viene saltato |
| GET | `/timeline?personIds=&groupIds=` | JWT | — | Carica i dati della timeline per persone e gruppi. Senza People.View, le persone tornano come modello di base, senza quelle che hanno scelto di non comparire. Senza GroupMembers.View, vengono esclusi i gruppi riservati di cui il chiamante non fa parte |
| GET | `/directory/:id` | JWT | People.View, Member, or own record | Ottiene la persona per la vista della rubrica (rispetta le preferenze di visibilità). Invia `all` come id per l'intera rubrica. Con People.View il chiamante riceve il record completo con le risposte ai moduli, oppure tutte le persone per `all`. Un chiamante che chiede il proprio record riceve anche il record completo. Ogni altro chiamante ha bisogno dell'accesso alla rubrica (altrimenti 401) e riceve nome, foto, `membershipStatus` e i campi di contatto che le regole di visibilità gli consentono di vedere; per `all` riceve il modello base delle persone del livello `directoryVisibility` della chiesa, senza quelle che hanno rifiutato |
| GET | `/claim/:churchId` | JWT | — | Rivendica un record persona per l'utente corrente presso una chiesa |
| POST | `/` | JWT | People.Edit or EditSelf | Crea o aggiorna le persone (batch) |
| POST | `/search` | JWT | People.View, Member, or People.ViewNames | Ricerca persone (variante POST). Corpo: `{ term }` oppure `{ email }`; stesse regole solo-nomi di `GET /search` |
| POST | `/advancedSearch` | JWT | People.View or People.Edit | Ricerca con più condizioni (age, birthMonth, membershipStatus, ecc.). Una condizione `hasLogin` (`"true"` o `"false"`) richiede People.View e restituisce 403 senza di esso. Il corpo è un array di condizioni; un corpo vuoto significa nessuna condizione, e qualsiasi altro corpo non array restituisce 400 |
| POST | `/loadOrCreate` | Public | — | Trova o crea una persona tramite email. Corpo: `{ churchId, email, firstName, lastName }` |
| POST | `/guest-register` | Public | — | Registrazione ospiti tramite QR. Corpo: `{ churchId, members: [{ firstName, lastName, email?, phone?, birthDate?, gender?, grade? }], address?, maritalStatus?, comments? }` (da 1 a 10 membri; email/phone/maritalStatus si applicano solo al primo membro). I campi disattivati dalla chiesa vengono scartati; valori obbligatori mancanti o non validi restituiscono 400. Prima riutilizza le persone esistenti: un membro corrisponde quando esattamente una persona non rimossa ha lo stesso nome (senza distinzione tra maiuscole e minuscole) e la stessa email o le stesse cifre del telefono (casa, lavoro o cellulare); un membro senza email o telefono corrisponde per nome all'interno del nucleo familiare abbinato. Le persone abbinate non vengono mai modificate. I membri non abbinati entrano nel nucleo familiare abbinato, oppure in un nuovo nucleo familiare (con il nome del cognome del primo membro), come `membershipStatus: "Visitor"` con l'`address` condiviso. Salva `comments` come nota sul primo membro, aggiunge tutti al gruppo privato `guestRegistrationGroupId` se impostato e, quando `guestRegistrationRecordAttendance` è `"true"`, registra la presenza per gli orari di culto programmati di quel gruppo la cui finestra di check-in è aperta in questo momento. Restituisce `{ householdId, people: [{ id, name }] }`, ripetendo i nomi inviati anziché quelli memorizzati. Stesse regole di opt-in/token e di limite di frequenza della chiamata delle opzioni |
| POST | `/household/:householdId` | JWT | People.Edit | Aggiorna le assegnazioni dei membri del nucleo familiare |
| POST | `/public/email` | Public | — | Invia un'email a una persona. Corpo: `{ churchId, personId, subject, body, appName }` |
| POST | `/duplicates` | JWT | People.View or People.Edit | Confronta un insieme di dati con le persone esistenti, per esempio prima di creare un record. Corpo: `{ email, phone, firstName, lastName, birthDate }` (tutti facoltativi). Restituisce fino a 25 persone il cui email corrisponde, il cui numero di casa, lavoro o cellulare ha le stesse cifre, o che condividono nome, cognome e data di nascita. Restituisce `[]` quando il corpo non ha email, telefono, né un nome completo con la data di nascita. I chiamanti senza People.View ricevono solo le persone che la rubrica elenca |
| POST | `/merge` | JWT | People.Edit, plus access to what moves | Unisce due record. Corpo: `{ winnerId, loserId, person? }`, dove `person` contiene i valori dei campi da conservare. Le appartenenze ai gruppi, le presenze, le donazioni, i moduli, le note e il resto passano a `winnerId`, e `loserId` viene rimosso, tutto o niente. Il chiamante deve anche avere accesso in visualizzazione ai membri dei gruppi, alle presenze e alle donazioni, accesso ai moduli e accesso in modifica ovunque la persona rimossa abbia dei record; altrimenti `401` con il motivo in `error`. `400` quando manca un id, quando sono uguali oppure quando `loserId` è il record del chiamante; `404` quando una delle due persone non viene trovata. Restituisce `{ id, removedId, sharedLogin }` |
| POST | `/stationGuest` | Chiave postazione | Attendance.Checkin | Aggiunge un ospite a un nucleo esistente da una postazione di check-in. Corpo: `{ first, last, email, householdId }`. Restituisce `{ id }`. `403` per qualsiasi altro tipo di credenziale; `400` quando un campo manca o il nucleo non esiste |
| POST | `/familyMember` | JWT | People.EditSelf | Aggiunge una persona al proprio nucleo familiare. Corpo: `{ first, last, prefix, mobilePhone, email, photo, householdRole }`; solo `first` è obbligatorio (400 senza di esso). `last` ha come predefinito il cognome del chiamante e `householdRole` (`Head`, `Spouse`, `Child` o `Other`) ha come predefinito `Other`. Un chiamante che non è il Capofamiglia o il Coniuge del nucleo (o che si sa avere meno di 18 anni) non può aggiungere un `Head` o uno `Spouse`; il ruolo viene salvato come `Other`. `photo` è un data URL PNG fino a 5 MB; qualsiasi altro valore viene ignorato. Restituisce 403 quando la chiesa ha un gruppo di approvazione della rubrica (l'impostazione `directoryApprovalGroupId`), e 401 quando il chiamante non ha un record persona o un nucleo familiare. Invia `person.created` |
| POST | `/bulk-update` | JWT | People.Edit | Imposta gli stessi valori su più persone. Corpo: `{ personIds, updates }`, dove `updates` può contenere `membershipStatus`, `maritalStatus`, `gender`, `optedOut`, `campusId`, `grade` e `school`; le altre chiavi vengono ignorate. Restituisce 400 quando `personIds` è vuoto o `updates` non contiene nessuna di queste chiavi, e 404 (con `missingIds`) quando un id non appartiene alla chiesa, nel qual caso non viene modificato nulla. Restituisce `{ success, updatedIds, count, batchId }` e invia `person.updated` per ogni persona. Il `batchId` può essere annullato tramite [Lotti](#batches) |
| POST | `/bulk-delete` | JWT | People.Edit | Elimina più persone contemporaneamente. Corpo: `{ personIds }`. Restituisce 400 quando l'elenco è vuoto e 404 (con `missingIds`) quando un id non appartiene alla chiesa, nel qual caso non viene eliminato nulla. Restituisce `{ success, deletedIds, count, batchId }` e invia `person.destroyed` per ogni persona. Il `batchId` può essere annullato tramite [Lotti](#batches) |
| DELETE | `/:id` | JWT | People.Edit | Elimina una persona |

### Esempio: cercare persone

```
GET /membership/people/search?term=John
Authorization: Bearer <token>
```

```json
[
  {
    "id": "abc-123",
    "name": { "first": "John", "last": "Smith" },
    "contactInfo": { "email": "john@example.com" },
    "membershipStatus": "Member"
  }
]
```

### Esempio: creare una persona

```
POST /membership/people
Authorization: Bearer <token>

[{ "firstName": "Jane", "lastName": "Doe", "contactInfo": { "email": "jane@example.com" } }]
```

## Utenti {#users}

Percorso base: `/membership/users`

Vedi [Autenticazione e permessi](./authentication.md) per gli endpoint di accesso, registrazione e gestione delle password.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| POST | `/login` | Public | — | Accesso (email/password, rinnovo JWT o authGuid) |
| POST | `/register` | Public | — | Registra un nuovo utente |
| POST | `/forgot` | Public | — | Invia un'email di reimpostazione della password |
| POST | `/setPasswordGuid` | Public | — | Imposta la password usando il GUID di autenticazione dal link dell'email |
| POST | `/verifyCredentials` | Public | — | Verifica email/password e restituisce le chiese associate |
| POST | `/loadOrCreate` | JWT | — | Trova o crea un utente tramite email/userId |
| POST | `/setDisplayName` | JWT | — | Aggiorna nome e cognome dell'utente |
| POST | `/updateEmail` | JWT | — | Cambia l'indirizzo email di un utente. Corpo: `{ email, userId?, code? }`. Quando i chiamanti cambiano il proprio indirizzo e il server può inviare posta, una richiesta senza `code` invia un codice a 6 cifre al nuovo indirizzo e restituisce l'utente invariato con `codeSent: true`; ripeterla con `code` entro 15 minuti effettua il cambio. 400 per un codice errato o scaduto, 429 dopo troppi codici o tentativi |
| POST | `/updatePassword` | JWT | — | Cambia la password dell'utente (minimo 6 caratteri) |
| POST | `/updateOptedOut` | JWT | — | Imposta lo stato di esclusione di una persona |
| POST | `/sendInviteEmail` | JWT | People.Edit | Invia via email un invito a una persona di questa chiesa (`email`, `personName`, `contextName`). Il pulsante riporta **Sign Up** per chi non ha un account e **Log In** per un utente esistente. Un utente che non ha mai effettuato l'accesso riceve invece un link **Set Your Password** che scade dopo 7 giorni. È un modello fisso, quindi non conta nel limite giornaliero di email della chiesa. Ha invece limiti propri: 5 inviti al giorno a un indirizzo e 300 al giorno per la chiesa (`429` oltre questo limite) |
| GET | `/search?term=` | JWT | Server.Admin | Cerca tutti gli utenti per nome/email |
| DELETE | `/` | JWT | — | Elimina l'account utente corrente |

## Chiese

Percorso base: `/membership/churches`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | — | Carica tutte le chiese dell'utente corrente |
| GET | `/current` | JWT | — | La chiesa del chiamante come `{ id, name, subDomain }`, per i client che possiedono solo un token. 404 se la chiesa non esiste più |
| GET | `/:id` | JWT | — | Ottiene una chiesa per ID |
| GET | `/:id/getDomainAdmin` | JWT | — | Ottiene l'utente amministratore di dominio di una chiesa |
| GET | `/:id/impersonate` | JWT | Server.Admin | Impersona una chiesa (solo amministratore del server) |
| GET | `/all?term=` | JWT | Server.Admin | Cerca in tutte le chiese (amministratore) |
| GET | `/search/?name=` | Public | — | Cerca chiese per nome |
| GET | `/lookup/?subDomain=&id=` | Public | — | Cerca una chiesa per sottodominio o ID |
| POST | `/` | JWT | Settings.Edit | Aggiorna i dettagli della chiesa |
| POST | `/add` | JWT | — | Registra una nuova chiesa. Campi obbligatori: name, address1, city, state, zip, country |
| POST | `/search` | Public | — | Cerca chiese per nome (variante POST) |
| POST | `/select` | JWT | — | Seleziona/passa a una chiesa. Corpo: `{ churchId }` oppure `{ subDomain }` |
| POST | `/:id/archive` | JWT | Server.Admin | Archivia o ripristina una chiesa |
| POST | `/:id/emailApproval` | JWT | Server.Admin | Approva una chiesa perché invii le proprie email (modelli email, follow-up dei moduli, email dei flussi di lavoro), oppure revoca l'approvazione. Corpo: `{ approved }`. Imposta o cancella `emailApprovedDate` della chiesa e restituisce la chiesa. 404 se la chiesa non esiste |
| POST | `/byIds` | Public | — | Carica più chiese tramite ID |
| DELETE | `/deleteAbandoned` | JWT | Server.Admin | Elimina le chiese abbandonate da 7+ giorni |

## Campus

Percorso base: `/membership/campuses`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | — | Elenca i campus della chiesa, ordinati per nome |
| GET | `/:id` | JWT | — | Ottiene un campus per ID |
| GET | `/public/:churchId` | Public | — | I campus di una chiesa come solo `{ id, name }`, per i filtri pubblici dei campus come il browser dei gruppi |
| POST | `/` | JWT | Settings.Edit | Crea o aggiorna i campus (batch). Campi: `name`, `address1`, `address2`, `city`, `state`, `zip`, `timezone`, `website` |
| DELETE | `/:id` | JWT | Settings.Edit | Elimina un campus. La riga viene contrassegnata come rimossa e non compare più in nessuna delle letture sopra |

## Gruppi

Percorso base: `/membership/groups`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | — | Elenca tutti i gruppi |
| GET | `/:id` | JWT | — | Ottiene un gruppo per ID |
| GET | `/search?campusId=&serviceId=&serviceTimeId=` | JWT | — | Cerca gruppi tramite filtri sui culti |
| GET | `/my` | JWT | — | Ottiene i gruppi dell'utente corrente |
| GET | `/my/:tag` | JWT | — | Ottiene i gruppi dell'utente corrente filtrati per tag |
| GET | `/tag/:tag` | JWT | — | Ottiene tutti i gruppi con un tag specifico |
| GET | `/public/:churchId/:id` | Public | — | Ottiene un gruppo pubblico per chiesa e ID |
| GET | `/public/:churchId/tag/:tag` | Public | — | Ottiene i gruppi pubblici per tag |
| GET | `/public/:churchId/label?label=` | Public | — | Ottiene i gruppi pubblici per etichetta |
| GET | `/public/:churchId/slug/:slug` | Public | — | Ottiene un gruppo pubblico tramite slug |
| GET | `/public/:churchId/list` | Public | — | Elenca i gruppi di una chiesa con tag `standard`, escludendo quelli archiviati e riservati. Ordinati per categoria e poi per nome, ciascuno con il suo `memberCount` |
| GET | `/health/summary` | JWT | GroupMembers.View | Una riga per gruppo `standard`: `{ groupId, name, categoryName, memberCount, leaderCount, averageAge, femaleCount, maleCount, joins90, leaves90, churnRate90 }`. `joins90` e `leaves90` contano gli ultimi 90 giorni, e `churnRate90` è il numero di uscite in percentuale della dimensione del gruppo all'inizio di quel periodo |
| GET | `/:id/health` | JWT | GroupMembers.View or group leader | Dettaglio dello stato di salute di un gruppo: `{ memberCount, leaderCount, averageAge, joins90, leaves90, churnRate90, monthly, demographics }`. `monthly` contiene `{ month, joins, leaves }` per ciascuno degli ultimi 12 mesi di calendario, e `demographics` contiene le suddivisioni `gender` e `ageGroups` dei membri |
| GET | `/:id/plans` | JWT | Group member, Groups.Edit, or Plans.Edit | Piani di servizio collegati al gruppo tramite [Gruppi associati](#associated-groups) di tipo `planType`, dal più recente. Un collegamento il cui `settings` è `past` o `future` limita i suoi piani a quella parte rispetto a oggi. Restituisce 403 per un chiamante che non è membro e non ha nessuno dei due permessi, e `[]` quando non è collegato alcun tipo di piano |
| POST | `/` | JWT | Groups.Edit | Crea o aggiorna i gruppi (genera automaticamente lo slug). Il corpo è un array; `400` quando non lo è, o quando un gruppo non ha né un `name` né uno `slug` |
| DELETE | `/:id` | JWT | Groups.Edit | Elimina un gruppo (elimina anche le squadre figlie per i gruppi di ministero) |

## Membri del gruppo

Percorso base: `/membership/groupmembers`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/:id` | JWT | GroupMembers.View | Ottiene un membro del gruppo per ID |
| GET | `/` | JWT | GroupMembers.View* | Elenca i membri del gruppo. Filtra con `?groupId=`, `?groupIds=` oppure `?personId=`. *Consentito anche se l'utente è nel gruppo o chiede il proprio personId, e per `?groupId=` di qualsiasi gruppo non riservato quando l'utente ha Attendance.View oppure Attendance.Edit (per loro sono inclusi i membri sotto i 13 anni) |
| GET | `/my` | JWT | — | Ottiene le appartenenze ai gruppi dell'utente corrente |
| GET | `/basic/:groupId` | JWT | — (confidential groups: group member or GroupMembers.View) | Ottiene l'elenco base dei membri di un gruppo (`id`, `groupId`, `personId`, `displayName`). Per un gruppo riservato il chiamante deve farne parte oppure avere GroupMembers.View (altrimenti 401). I membri noti per avere meno di 13 anni vengono esclusi, a meno che il chiamante non abbia GroupMembers.View, Attendance.View o Attendance.Edit, oppure guidi il gruppo |
| GET | `/public/leaders/:churchId/:groupId` | Public | — | Ottiene i leader di un gruppo (pubblico) |
| GET | `/public/:churchId/:groupId` | Public | — | Ottiene l'elenco pubblico di un gruppo (campi minimi: `personId`, `displayName`, `leader`, foto). Solo quando il gruppo aderisce tramite `publicRoster` e non è archiviato o riservato; alimenta l'elemento `staffGrid` del costruttore di siti web |
| POST | `/` | JWT | GroupMembers.Edit | Aggiunge o aggiorna i membri del gruppo |
| POST | `/bulk-add` | JWT | GroupMembers.Edit | Aggiunge più persone a un gruppo. Corpo: `{ groupId, personIds }`. Le persone già nel gruppo vengono saltate e le altre entrano come non leader. Restituisce `{ success, addedIds, count, batchId }` (`addedIds` sono ID di persona) e invia `group.member.added` per ciascuna. 400 quando manca `groupId` o `personIds`. Il `batchId` può essere annullato tramite [Lotti](#batches) |
| POST | `/bulk-remove` | JWT | GroupMembers.Edit | Rimuove più persone da un gruppo. Corpo: `{ groupId, personIds }`. Gli ID non presenti nel gruppo vengono ignorati. Restituisce `{ success, removedIds, count, batchId }` (`removedIds` sono ID di persona) e invia `group.member.removed` per ciascuna. 400 quando manca `groupId` o `personIds`. Il `batchId` può essere annullato tramite [Lotti](#batches) |
| POST | `/self` | JWT | — | Entra in un gruppo come persona connessa. Corpo: `{ groupId }` (400 senza). Funziona solo quando il `joinPolicy` del gruppo è `open`, che è il valore predefinito. Restituisce 409 con `{ redirect: "request" }` quando il gruppo accetta richieste di adesione (usa [Richieste di adesione al gruppo](#group-join-requests)), 403 quando il gruppo è `closed`, è un ministero (con tag `ministry`, qualunque sia il suo `joinPolicy`), o è un gruppo riservato che non accetta richieste, 404 quando manca o è archiviato, e 401 quando il chiamante non ha un record persona. Un chiamante che è già membro riceve l'appartenenza esistente. Invia `group.member.added` |
| DELETE | `/:id` | JWT | GroupMembers.Edit | Rimuove un membro del gruppo |

## Richieste di adesione al gruppo {#group-join-requests}

Percorso base: `/membership/groupjoinrequests`

Richieste di adesione a un gruppo il cui `joinPolicy` è `request`. Lo `status` di una richiesta è `pending`, `approved`, `declined` o `cancelled`.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/my` | JWT | — | Le richieste della persona connessa, dalla più recente, ciascuna con `id` e `name` del gruppo in `group` |
| GET | `/group/:groupId` | JWT | GroupMembers.Edit or group leader | Richieste in attesa per un gruppo, dalla più vecchia, ciascuna con nome, foto ed email del richiedente in `person` |
| GET | `/pending` | JWT | GroupMembers.Edit | Ogni richiesta in attesa nella chiesa, dalla più vecchia, con `person` e `group` |
| POST | `/` | JWT | — | Chiede di entrare in un gruppo come persona connessa. Corpo: `{ groupId, message }` (un singolo oggetto; `message` è facoltativo e viene troncato a 1.000 caratteri). Restituisce 400 senza `groupId` o quando il gruppo non accetta richieste, 404 quando il gruppo manca o è archiviato, e 409 quando il chiamante è già membro. Una seconda richiesta mentre una è in attesa restituisce quella esistente. Notifica i leader del gruppo e invia `group.member.requested` |
| POST | `/:id/approve` | JWT | GroupMembers.Edit or group leader | Approva una richiesta in attesa: aggiunge la persona al gruppo come non leader, contrassegna la richiesta come `approved`, notifica il richiedente e invia `group.member.added`. 404 se non trovata, 400 se non è più in attesa |
| POST | `/:id/decline` | JWT | GroupMembers.Edit or group leader | Rifiuta una richiesta in attesa e notifica il richiedente. Corpo: `{ declineReason }` (facoltativo, troncato a 500 caratteri, e incluso nella notifica). 404 se non trovata, 400 se non è più in attesa |
| DELETE | `/:id` | JWT | Requester or GroupMembers.Edit | Annulla una richiesta. Una richiesta in attesa viene contrassegnata come `cancelled` invece di essere eliminata, e una già decisa resta com'è. 404 se non trovata |

## Gruppi associati {#associated-groups}

Percorso base: `/membership/associatedGroups`

Collega un gruppo a un altro record tramite `contentType` e `contentId`. I tipi di piano di servizio lo usano (`contentType` `planType`) per decidere quali gruppi vedono i loro piani; vedi `GET /membership/groups/:id/plans`.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/content/:contentType/:contentId` | JWT | — | I gruppi collegati a un record, come righe `{ id, churchId, contentType, contentId, groupId, settings }` |
| GET | `/group/:groupId?contentType=` | JWT | — | I record collegati a un gruppo. `contentType` è facoltativo e restringe il risultato a un tipo |
| POST | `/` | JWT | Plans.Edit | Crea o aggiorna i collegamenti (batch). Ogni elemento: `{ contentType, contentId, groupId, settings }`. Su un collegamento `planType`, un `settings` di `past` o `future` limita i piani che il gruppo vede |
| DELETE | `/:id` | JWT | Plans.Edit | Elimina un collegamento |

## Nuclei familiari

Percorso base: `/membership/households`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | People.View or People.Edit | Elenca tutti i nuclei familiari |
| GET | `/:id` | JWT | People.View, People.Edit, or own household | Ottiene un nucleo familiare per ID |
| POST | `/` | JWT | People.Edit | Crea o aggiorna i nuclei familiari |
| DELETE | `/:id` | JWT | People.Edit | Elimina un nucleo familiare |

## Persone autorizzate al ritiro

Percorso base: `/membership/householdpickup`

Le persone nell'elenco di ritiro di un nucleo familiare, ciascuna con uno `status` di `trusted` o `notAuthorized`. Il check-in legge l'elenco, così un chiosco può mostrare chi può ritirare al check-out.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/:householdId` | JWT | People.View, People.Edit, Attendance.Checkin, or own household | Elenca le persone autorizzate al ritiro di un nucleo familiare, ordinate per `status` e poi per `name` |
| POST | `/` | JWT | People.Edit | Crea o aggiorna le persone autorizzate al ritiro (batch). Ogni elemento: `{ householdId, name, status, personId, relationship, photoUrl, notes }`; `personId`, `relationship`, `photoUrl` e `notes` sono facoltativi |
| DELETE | `/:id` | JWT | People.Edit | Elimina una persona autorizzata al ritiro |

## Liste

Percorso base: `/membership/lists`

Liste di persone salvate. Una lista memorizza un albero di `rules`, `{ match, conditions, groups }`, che il server valuta per trovarne le persone: `match` è `all`, `any` o `none`, e ogni condizione indica un `provider` (`person`, `group`, `form`, `field`, `giving`, `attendance` o `list`). Vedi [Campi personalizzati delle persone](../custom-fields.md#filtering-people-and-saved-lists) per le condizioni sui campi personalizzati. Una lista il cui `scope` è `private` appartiene alla persona che l'ha creata; per tutti gli altri restituisce 404.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | People.View | Elenca le liste salvate, ordinate per categoria e poi per nome, ciascuna con `createdByPersonName`. Le liste private di altre persone sono escluse |
| GET | `/:id` | JWT | People.View | Ottiene una lista per ID. 404 se non esiste o è una lista privata di un'altra persona |
| GET | `/:id/people` | JWT | People.View | Valuta le regole della lista e restituisce le persone corrispondenti. 400 se la lista non ha `rules`. Una lista le cui regole filtrano per donazioni richiede anche Donations.View (altrimenti 401) |
| POST | `/preview` | JWT | People.View | Valuta le regole senza salvare una lista e restituisce le persone corrispondenti. Corpo: `{ rules, householdInclusion }`; `rules` è obbligatorio (400). Le regole che filtrano per donazioni richiedono anche Donations.View (altrimenti 401) |
| POST | `/` | JWT | People.Edit | Crea o aggiorna le liste (batch). Campi: `name`, `category`, `rules`, `conditions`, `scope` (`org` per impostazione predefinita, oppure `private`), `householdInclusion` (`none` per impostazione predefinita, `children` oppure `household`), `autoRefresh`, `notifyOnChange` e `actions`. Il creatore viene impostato alla creazione della lista e non cambia. Le regole che filtrano per donazioni richiedono anche Donations.View (altrimenti 401), e aggiornare una lista che il chiamante non vede restituisce 404 |
| DELETE | `/:id` | JWT | People.Edit | Elimina una lista e i suoi membri memorizzati. 404 per la lista privata di un'altra persona |

## Campi della persona

Percorso base: `/membership/personfields`

Le definizioni dei campi personalizzati delle persone di una chiesa. Vedi [Campi personalizzati delle persone](../custom-fields.md) per i tipi di campo, i formati dei valori e come filtrare le persone in base ad essi.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | People.View | Elenca i campi personalizzati della chiesa, ordinati per `sort` e poi per `name`. Sono esclusi i campi il cui `permissions.view` non è soddisfatto dal chiamante |
| POST | `/` | JWT | People.Edit | Crea o aggiorna i campi (batch). Ogni elemento: `{ name, fieldType, choices, sort }`. Un aggiornamento sostituisce ogni proprietà, quindi omettere `choices` lo cancella. Modificare un campo che appartiene a un pacchetto di personalizzazione, o che ha permessi propri, richiede Settings.Edit (altrimenti 403) |
| DELETE | `/:id` | JWT | People.Edit | Elimina un campo e ogni valore memorizzato per esso. Un campo che appartiene a un pacchetto di personalizzazione viene invece archiviato (valori conservati), e richiede Settings.Edit |

Da novembre 2026 questi campi delle persone sono memorizzati come [campi personalizzati](#custom-fields) con `entityType` `person`, quindi questa risorsa e `/personfieldvalues` continuano a funzionare insieme a quelli nuovi.

## Valori dei campi della persona

Percorso base: `/membership/personfieldvalues`

Ciò che ogni persona ha memorizzato per ciascun campo personalizzato, sempre come stringa. Vedi [Campi personalizzati delle persone](../custom-fields.md#field-values).

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/person/:personId` | JWT | People.View | Ogni valore di campo personalizzato memorizzato per una persona |
| GET | `/field/:fieldId` | JWT | People.View | Il valore di un campo per ogni persona che ne ha uno |
| POST | `/` | JWT | People.Edit | Imposta o cancella valori (batch). Ogni elemento: `{ personId, fieldId, value }`. I valori vengono abbinati per persona e campo, quindi un valore già esistente viene sostituito, e un `value` vuoto lo elimina. Restituisce ogni valore ora memorizzato per ciascuna persona indicata nella richiesta |

## Personalizzazioni

Percorso base: `/membership/customizations`

I pacchetti di personalizzazione di una chiesa: manifesti JSON che dichiarano campi personalizzati e li collocano nelle schermate di B1 Admin. Vedi [Personalizzazioni](../../../b1-admin/settings/customizations.md) per il formato del manifesto.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/active` | JWT | — | I pacchetti attivi della chiesa in ordine, per il rendering. Invia un ETag debole, quindi un insieme invariato torna come 304 |
| GET | `/` | JWT | Settings.Edit | Ogni pacchetto con la sua ultima versione, lo stato di attivazione e l'ordine |
| GET | `/:packId/history` | JWT | Settings.Edit | Ogni versione salvata di un pacchetto |
| POST | `/validate` | JWT | Settings.Edit | Verifica un manifesto senza salvarlo. Corpo: `{ manifest }` (un oggetto) oppure `{ manifestJson }` (una stringa), più un `packId` facoltativo. Restituisce `{ valid, errors, warnings, impact }`, dove `impact` riassume cosa cambierebbe la pubblicazione rispetto all'ultima versione del pacchetto |
| POST | `/publish` | JWT | Settings.Edit | Verifica e salva una nuova versione. Corpo come per `/validate`, più `name` e `sort` facoltativi. 400 con gli errori se non è valido. La pubblicazione crea o aggiorna i campi del pacchetto e archivia i campi che non dichiara più (i valori vengono conservati). Restituisce `{ customization, impact, warnings, fieldSync }` |
| POST | `/reorder` | JWT | Settings.Edit | Imposta l'ordine dei pacchetti. Corpo: `{ packIds }`. I pacchetti successivi prevalgono quando due pacchetti definiscono la stessa cosa |
| POST | `/:packId/toggle` | JWT | Settings.Edit | Attiva o disattiva un pacchetto. Corpo: `{ enabled }` |
| POST | `/:packId/rollback/:version` | JWT | Settings.Edit | Salva una versione precedente come versione più recente del pacchetto |
| POST | `/trigger-webhook` | JWT | Object view, plus the action's `permissions` | Attiva il webhook di un'azione di un pacchetto per un record. Corpo: `{ webhookKey, entityType, entityId, packId? }`. Invia un evento `customization.action` al [webhook](#webhooks) attivo della chiesa con quella chiave. 403 quando nessun pacchetto attivo ha l'azione nelle schermate di quell'oggetto, 404 quando non è configurato alcun webhook corrispondente |
| DELETE | `/:packId` | JWT | Settings.Edit | Elimina un pacchetto e la sua cronologia. I campi definiti solo da quel pacchetto vengono archiviati; i loro valori vengono conservati |

## Campi personalizzati {#custom-fields}

Percorso base: `/membership/customfields`

Definizioni di campi personalizzati su qualsiasi tipo di oggetto (`person`, `group`, `fund`, `donation`, `campaign` e gli altri elencati in [Personalizzazioni](../../../b1-admin/settings/customizations.md#objects-and-native-fields)). L'accesso segue i permessi di visualizzazione e modifica dell'oggetto stesso, e `config.permissions` di un campo può restringerlo ulteriormente.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/?entityType=&includeArchived=` | JWT | Object view | I campi della chiesa, per un tipo di oggetto o per ogni tipo che il chiamante può visualizzare. I campi archiviati sono esclusi a meno che `includeArchived=true`. 400 per un `entityType` sconosciuto |
| POST | `/` | JWT | Object edit | Crea o aggiorna un campo o un array di campi. Un elemento senza `id` corrisponde a un campo esistente tramite `entityType` e chiave. I campi che appartengono a un pacchetto, e `config.permissions` o `config.memberApp` di un campo, richiedono Settings.Edit |
| DELETE | `/:id?purge=` | JWT | Object edit | Archivia un campo (valori conservati). `purge=true` (Settings.Edit) elimina il campo e ogni valore |

## Valori dei campi personalizzati

Percorso base: `/membership/customfieldvalues`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/self` | JWT | — | I valori propri della persona connessa per i campi persona contrassegnati `memberApp`: `{ fields, values }`. Ogni campo ha `key`, `label`, `type`, `mode` (`view` o `edit`) e le sue impostazioni di input; `values` associa una chiave di campo al testo memorizzato. 401 quando l'accesso non ha una persona collegata |
| POST | `/self` | JWT | People.EditSelf | Imposta i valori propri della persona connessa. Corpo: `[{ fieldKey, value }]`, solo per i campi contrassegnati `edit`. Ogni elemento viene controllato prima che venga scritto qualcosa (400 al primo problema). 403 quando la chiesa ha un gruppo di approvazione della rubrica; invia invece un'attività `directoryUpdate` con righe `custom.<key>`. Restituisce la stessa forma di `GET /self` |
| GET | `/:entityType/:entityId` | JWT | Object view | Ogni valore che il chiamante può vedere per un record |
| POST | `/query` | JWT | Object view | Valori per molti record in una sola volta. Corpo: `{ entityType, entityIds, fieldKeys? }` |
| POST | `/` | JWT | Object edit | Imposta o cancella valori (un elemento o un array). Ogni elemento viene verificato rispetto al permesso di modifica dell'oggetto e del campo prima che venga scritto qualcosa |

## Ruoli

Percorso base: `/membership/roles`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/:id` | JWT | Roles.View | Ottiene un ruolo per ID |
| GET | `/church/:churchId` | JWT | Roles.View | Ottiene tutti i ruoli di una chiesa. Ogni ruolo include `memberCount`, il numero di utenti distinti che vi appartengono |
| POST | `/` | JWT | Roles.Edit | Crea o aggiorna i ruoli |
| DELETE | `/:id` | JWT | Roles.Edit | Elimina un ruolo (rimuove anche i suoi permessi e i suoi membri) |

## Membri dei ruoli

Percorso base: `/membership/rolemembers`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/roles/:id` | JWT | Roles.View | Ottiene i membri di un ruolo. Aggiungi `?include=users` per includere i dettagli degli utenti |
| POST | `/` | JWT | Roles.Edit | Aggiunge membri a un ruolo (crea l'utente se l'email non esiste) |
| DELETE | `/:id` | JWT | Roles.View | Rimuove un membro di un ruolo |
| DELETE | `/self/:churchId/:userId` | JWT | — | Rimuove se stessi da una chiesa |

## Permessi dei ruoli

Percorso base: `/membership/rolepermissions`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/roles/:id` | JWT | Roles.View | Ottiene i permessi di un ruolo (usa `null` come ID per il ruolo "Everyone") |
| POST | `/` | JWT | Roles.Edit | Crea o aggiorna i permessi di un ruolo. `400` per un permesso `Lessons` (modifica del catalogo di Lessons.church) a meno che il chiamante non sia un amministratore del server; il permesso `Schedules` di una chiesa è consentito |
| DELETE | `/:id` | JWT | Roles.Edit | Elimina un permesso di ruolo |

## Permessi

Percorso base: `/membership/permissions`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | — | Ottiene l'elenco completo dei permessi disponibili |

Ogni voce ha `apiName`, `section` (tipo di contenuto), `action` e le etichette `displaySection` / `displayAction` che mostra l'editor dei ruoli di B1Admin. Aggiunte recenti: `MembershipApi` / `People` / `View Names` (**Visualizza solo i nomi delle persone**, in Persone e gruppi) e `GivingApi` / `Donations` / `Enter` (**Inserisci donazioni**, in Donazioni; vedi [Lotti di donazioni](./giving.md#donation-batches)).

## Moduli

Percorso base: `/membership/forms`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | Forms.Admin or Forms.Edit | Elenca tutti i moduli (l'amministratore vede tutto; gli editor vedono quelli assegnati + i moduli non di membri) |
| GET | `/:id` | JWT | Form access | Ottiene un modulo per ID |
| GET | `/archived` | JWT | Forms.Admin or Forms.Edit | Elenca i moduli archiviati |
| GET | `/group/:groupId` | JWT | Group member, group leader, or Forms.Admin | Moduli indipendenti collegati al gruppo (`forms.groupId`), esclusi quelli archiviati, ordinati per nome. Restituisce `id`, `name`, `description` e `open` (entro la finestra di disponibilità). I membri ottengono solo i moduli aperti; i leader e gli amministratori dei moduli ottengono anche quelli chiusi. Alimenta i moduli collegati della pagina del gruppo |
| GET | `/standalone/:id?churchId=` | JWT | — | Ottiene un modulo indipendente (i moduli riservati richiedono l'autenticazione) |
| POST | `/` | JWT | Forms.Admin or Forms.Edit | Crea o aggiorna i moduli. I moduli indipendenti accettano un `photoUrl` facoltativo (foto di intestazione mostrata sopra il modulo) e un `groupId` (gruppo collegato) |
| POST | `/duplicate/:id` | JWT | Form access | Copia un modulo e le sue domande, e restituisce il nuovo modulo. La copia prende il nome dell'originale con ` (Copy)` aggiunto e non è archiviata, e la condizione `showIf` di ogni domanda copiata punta alla domanda copiata da cui dipende |
| DELETE | `/:id` | JWT | Form access | Elimina un modulo |

## Risposte ai moduli

Percorso base: `/membership/formsubmissions`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | Forms.Admin or Forms.Edit | Elenca le risposte. Filtra con `?personId=` oppure `?formId=` |
| GET | `/my?include=questions,answers` | JWT | — | Limitato a sé stessi: fino a 50 risposte a moduli indipendenti (non moduli per persone) inviate dal membro connesso o collegate alla sua persona (`contentType` `person`, `contentId` = il suo id persona -- per esempio, dopo una modifica della persona da parte di un amministratore), dalla più recente, ciascuna con `form.name`. `include` allega le domande di ciascun modulo e le risposte della risposta. Restituisce `401` se l'utente non è collegato a una persona. Alimenta la sezione **I miei moduli** della pagina Io di B1 |
| GET | `/group/:groupId` | JWT | Leader of the group | Risposte per i leader del gruppo: una voce per ogni modulo collegato e per ogni evento del gruppo con un modulo di iscrizione, ciascuna con `form`, `event` (`id`, `title`, `start`; solo per le voci evento), `questions` e `submissions` (con `answers` e `personName`, `null` se anonima) |
| GET | `/:id` | JWT | Forms.Admin, Forms.Edit, or view access | Ottiene una risposta per ID. Aggiungi `?include=form,questions,answers`. Anche i leader del gruppo collegato al modulo e i leader del gruppo a cui appartiene un'iscrizione a un evento possono leggerla |
| GET | `/formId/:formId` | JWT | Form access (view) | Ottiene tutte le risposte di un modulo (include modulo, domande, risposte e `personName`: la persona a cui si riferisce la risposta o da cui proviene, null se sconosciuta). I leader del gruppo collegato al modulo hanno accesso in visualizzazione |
| POST | `/` | JWT | — | Invia le risposte del modulo (gestisce moduli riservati/non riservati, invia notifiche email). Quando il modulo ha `autoCreatePerson`, trova o crea una persona Ospite tramite email e collega la risposta; quando il modulo ha anche un `groupId`, aggiunge quella persona al gruppo; quando `followUpSubject`/`followUpBody` sono impostati, invia all'autore una email di follow-up da modello. A meno che il chiamante non possa gestire il modulo, `submittedBy` è sempre impostato sulla persona del membro connesso (oppure lasciato vuoto per le risposte anonime) |
| POST | `/:id/person` | JWT | Form access | Collega una risposta a una persona, oppure la scollega. Corpo: `{ personId }`. Con un id persona (400 se quella persona non è nella chiesa) il `contentType` della risposta diventa `person` e il suo `contentId` l'id della persona. Con `null` la risposta torna a `contentType` `form` con l'id del modulo come `contentId`, e `submittedBy` viene cancellato. In entrambi i casi il chiamante viene registrato come `revisedBy`. Restituisce la risposta aggiornata; 404 se non esiste |
| DELETE | `/:id` | JWT | Forms.Admin or Forms.Edit | Elimina una risposta e le sue risposte alle domande |

## Domande

Percorso base: `/membership/questions`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | Form access | Elenca le domande di un modulo. Richiede `?formId=` |
| GET | `/:id` | JWT | Form access | Ottiene una domanda per ID |
| GET | `/unrestricted?formId=` | JWT | — | Ottiene le domande di un modulo non riservato |
| GET | `/sort/:id/up` | JWT | — | Sposta una domanda in su nell'ordinamento |
| GET | `/sort/:id/down` | JWT | — | Sposta una domanda in giù nell'ordinamento |
| POST | `/` | JWT | Form access | Crea o aggiorna le domande (assegna automaticamente l'ordine) |
| DELETE | `/:id?formId=` | JWT | Form access | Elimina una domanda |

## Risposte alle domande

Percorso base: `/membership/answers`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | Forms.Admin or Forms.Edit | Elenca le risposte. Filtra con `?formSubmissionId=` |
| POST | `/` | JWT | Forms.Admin or Forms.Edit | Crea o aggiorna le risposte |

## Permessi dei membri

Percorso base: `/membership/memberpermissions`

Controlla l'accesso di ciascun membro a moduli specifici.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/:id` | JWT | Form access | Ottiene un permesso di membro per ID |
| GET | `/member/:id` | JWT | Form access | Ottiene tutti i permessi sui moduli di un membro |
| GET | `/form/:id` | JWT | Form access | Ottiene tutti i permessi dei membri su un modulo |
| GET | `/form/:id/my` | JWT | Form access | Ottiene il permesso dell'utente corrente su un modulo |
| POST | `/` | JWT | Form access | Crea o aggiorna i permessi dei membri |
| DELETE | `/:id?formId=` | JWT | Form access | Elimina un permesso di membro |
| DELETE | `/member/:id?formId=` | JWT | Form access | Elimina tutti i permessi di un membro su un modulo |

## Impostazioni

Percorso base: `/membership/settings`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | Settings.Edit | Ottiene tutte le impostazioni della chiesa |
| GET | `/public/:churchId` | Public | — | Ottiene le impostazioni pubbliche di una chiesa |
| GET | `/public/:churchId/app-theme` | Public | — | Il tema dell'app della chiesa: il valore della sua impostazione pubblica `appTheme`, letto come JSON. Restituisce `{}` quando l'impostazione manca, non è pubblica o non è un JSON valido |
| GET | `/public/:churchId/checkin-theme` | Public | — | Il tema del check-in della chiesa: il valore della sua impostazione pubblica `checkinTheme`, letto come JSON. Restituisce `{}` quando l'impostazione manca, non è pubblica o non è un JSON valido |
| POST | `/` | JWT | Settings.Edit | Salva le impostazioni (supporta il caricamento di immagini in base64) |
| DELETE | `/:id` | JWT | Settings.Edit | Elimina un'impostazione tramite ID |

## Domini

Percorso base: `/membership/domains`

Le rotte `authorize`, `hostmap`, `caddy` e `caddy/init` esistono per il proxy dei domini personalizzati e per chi lo gestisce, non per le app client. Vedi [Proxy Caddy per domini personalizzati](../../deployment/caddy-proxy.md) per come il proxy le usa.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | — | Elenca tutti i domini |
| GET | `/:id` | JWT | — | Ottiene un dominio per ID |
| GET | `/lookup/:domainName` | JWT | Own church's domain, or Server.Admin | Cerca un dominio per nome. Restituisce `{}` quando il dominio non è registrato, e anche quando appartiene a un'altra chiesa a meno che il chiamante non abbia Server.Admin |
| GET | `/public/lookup/:domainName` | Public | — | Ricerca pubblica di un dominio per nome |
| GET | `/public/owner/:domainName?churchId=` | Public | — | Verifica sì/no che un dominio appartenga a una chiesa: `{ owned: true }` quando il dominio è registrato per `churchId`, altrimenti `{ owned: false }`. Non restituisce mai la chiesa proprietaria |
| GET | `/health/check` | Internal or JWT | Server.Admin (JWT callers) | Esegue il controllo di stato sui domini non verificati. Richiede un header `x-internal-key` che corrisponda alla chiave API interna del server, oppure un JWT con Server.Admin (altrimenti 401) |
| GET | `/authorize?domain=` | Public | — | Chiamato dal proxy Caddy per chiedere se un hostname è un dominio personalizzato registrato. Restituisce 200 `{ authorized: true }` quando l'host (oppure, per un host `www.`, il suo dominio base) è nella tabella dei domini, e 404 altrimenti. Caddy legge solo il codice di stato |
| GET | `/hostmap` | Internal or JWT | Server.Admin (JWT callers) | Chiamato dall'attività di sincronizzazione del proxy, che non ha un JWT. Restituisce `text/plain`: una riga ordinata e senza duplicati per ogni dominio registrato, con il dominio e l'host da cui è servito. Richiede un header `x-internal-key` che corrisponda alla chiave API interna del server, oppure un JWT con Server.Admin. |
| GET | `/caddy` | Internal or JWT | Server.Admin (JWT callers) | Per gli operatori. Ricostruisce l'elenco delle rotte del proxy dai domini registrati, lo invia all'API admin di Caddy quando il server ne ha una configurata, e restituisce la configurazione generata come JSON. Richiede un header `x-internal-key` corrispondente o un JWT con Server.Admin (altrimenti 401) |
| GET | `/caddy/init` | Internal or JWT | Server.Admin (JWT callers) | Per gli operatori. Scrive la configurazione base di Caddy (archiviazione dei certificati, policy TLS, il server proxy HTTPS e il server di reindirizzamento HTTP) tramite la sua API admin e restituisce `{ success, results }`, con `error` e `step` aggiunti in caso di errore. Non fa nulla quando il server non ha un'API admin di Caddy configurata. Stessa protezione di `/caddy` |
| POST | `/` | JWT | Settings.Edit | Crea o aggiorna i domini (attiva l'aggiornamento di Caddy) |
| DELETE | `/:id` | JWT | Settings.Edit | Elimina un dominio |

## Siti

Percorso base: `/membership/sites`

Siti web aggiuntivi di una chiesa, ciascuno con il proprio sottodominio. Un dominio punta a un sito tramite il suo `siteId`.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | — | Elenca i siti della chiesa, ordinati per nome |
| POST | `/` | JWT | Settings.Edit | Crea o aggiorna i siti (batch). Ogni elemento richiede un `name` e un `subDomain` composto solo da lettere minuscole e numeri (viene prima convertito in minuscolo e ripulito dagli spazi). I sottodomini di chiese e siti condividono un unico spazio dei nomi, quindi un sottodominio già usato da una chiesa o da un altro sito viene rifiutato. Se un elemento fallisce, non viene salvato nulla e la risposta è 400 con un array `errors` |
| DELETE | `/:id` | JWT | Settings.Edit | Elimina un sito insieme ai contenuti del sito web che gli appartengono (pagine, blocchi, link e stili globali), e cancella `siteId` dai domini che vi puntavano |

## Utente-chiesa

Percorso base: `/membership/userchurch`

Gestisce l'associazione tra utenti e chiese.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/userid/:userId` | JWT | — | Ottiene il record utente-chiesa tramite ID utente |
| GET | `/personid/:personId` | JWT | — | Ottiene l'email dell'utente collegato a una persona |
| GET | `/logins` | JWT | People.View | Ogni accesso collegato a una persona della chiesa, dall'account più vecchio: `[{ personId, email, registrationDate }]` |
| GET | `/user/:userId` | JWT | Server.Admin | Carica tutte le chiese di un utente |
| POST | `/` | JWT | — | Crea un'associazione utente-chiesa |
| PATCH | `/:userId` | JWT | — | Aggiorna l'ultimo accesso e registra l'accesso |
| DELETE | `/record/:userId/:churchId/:personId` | JWT | — | Elimina un record utente-chiesa |

## Preferenze di visibilità

Percorso base: `/membership/visibilityPreferences`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/my` | JWT | — | Ottiene le preferenze di visibilità dell'utente corrente |
| POST | `/` | JWT | — | Salva le preferenze di visibilità (visibilità di indirizzo, telefono, email) |

## Query

Percorso base: `/membership/query`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| POST | `/members` | JWT | — | Ricerca di membri in linguaggio naturale tramite IA. Corpo: `{ text, subDomain, siteUrl }` |

## Palette

Percorso base: `/membership/palette`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | — | L'indice di ricerca dietro la palette dei comandi di B1Admin: `{ items }`, dove ogni elemento è `{ n, a, t, u }` (nome, alias facoltativi, tipo e percorso di destinazione). `t` è `do` (un'azione), `jump` (una pagina), `person`, `group`, `plan` oppure `fund`. Include solo ciò che il chiamante può aprire: le persone richiedono People.View, i piani richiedono Plans.Edit o l'appartenenza a un gruppo di ministero, i fondi richiedono Donations.ViewSummary, e le voci di azione e pagina seguono gli altri permessi del chiamante. I gruppi sono sempre inclusi |

## Errori del client

Percorso base: `/membership/clientErrors`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| POST | `/` | JWT | — | Registra un errore lato client |

## Webhook {#webhooks}

Percorso base: `/membership/webhooks`

Gestisce le sottoscrizioni webhook in uscita di una chiesa e ne ispeziona le consegne. Vedi [Webhook](../webhooks.md) per il catalogo degli eventi, il formato del payload, le firme, i tipi di connettore e le regole di ripetizione.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | Settings.Edit | Elenca i webhook della chiesa, dal più recente. Il `secret` di firma è escluso |
| GET | `/events` | JWT | Settings.Edit | I nomi di evento validi, come `{ groups, all }`: `groups` associa ogni entità ai suoi eventi e `all` è l'elenco piatto |
| GET | `/:id` | JWT | Settings.Edit | Ottiene un webhook, senza il suo `secret`. 404 se non trovato |
| GET | `/:id/deliveries` | JWT | Settings.Edit | Le 50 consegne più recenti del webhook, dalla più recente |
| GET | `/deliveries/:deliveryId` | JWT | Settings.Edit | Una consegna, con il payload inviato e la risposta ricevuta. 404 se non trovata |
| POST | `/` | JWT | Settings.Edit | Crea (senza `id`) o aggiorna (con `id`) un webhook. Il corpo è un singolo oggetto, non un array: `{ name, url, events, active, connectorType, connectorConfig }`. `events` richiede almeno un nome di evento valido e `url` deve essere un indirizzo `https` pubblico (altrimenti 400). `connectorType` è `standard` (predefinito), `slack`, `discord` oppure `mailchimp`. Il `secret` di firma è nella risposta solo quando il webhook viene creato, e non per un webhook `mailchimp`. 404 quando si aggiorna un webhook che non esiste |
| POST | `/:id/test` | JWT | Settings.Edit | Invia subito un evento di esempio e restituisce la consegna con il suo `responseStatus` e `responseBody`. Corpo: `{ event }` (facoltativo; se non è uno degli eventi del webhook, viene usato il primo evento sottoscritto). Un webhook `mailchimp` ha invece verificate le credenziali memorizzate. 404 se non trovato |
| POST | `/:id/regenerate-secret` | JWT | Settings.Edit | Sostituisce il secret di firma e restituisce `{ id, secret }`. È l'unica volta in cui viene restituito il nuovo valore. 404 se non trovato |
| POST | `/deliveries/:deliveryId/redeliver` | JWT | Settings.Edit | Mette in coda una nuova consegna con lo stesso evento e payload di una precedente, e la restituisce. 404 se non trovata |
| DELETE | `/:id` | JWT | Settings.Edit | Elimina un webhook |

## Registri di controllo

Percorso base: `/membership/auditlogs`

Il registro di controllo registra chi ha cambiato cosa. Ogni voce ha `userId`, `category`, `action`, `entityType`, `entityId`, `details` (una stringa JSON), `ipAddress`, `module`, `batchId` e `created`.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/?category=&module=&userId=&entityType=&entityId=&startDate=&endDate=&limit=&offset=` | JWT | Settings.Edit | Cerca nel registro di controllo della chiesa, dal più recente. Ogni filtro è facoltativo. Restituisce `{ logs, count, limit, offset }`, dove `count` è il numero totale di voci corrispondenti. `limit` ha come predefinito 100 e non può superare 1.000 |
| GET | `/person/:personId?limit=&offset=` | JWT | Settings.Edit | Voci per un id, dalla più recente: quelle il cui `entityType` è `person` e il cui `entityId` è l'id, più quelle il cui `userId` è l'id. `limit` ha come predefinito 100 e non può superare 1.000 |

## Lotti {#batches}

Percorso base: `/membership/batches`

Un lotto raggruppa una serie di modifiche in modo che possano essere esaminate e annullate insieme. Aprilo con `POST /`, invia il suo id in un header `X-Batch-Id` a ogni salvataggio o eliminazione, poi completalo. Finché l'header è presente, l'API registra un'immagine prima e dopo di ogni record toccato dalla richiesta. Solo le rotte che possono essere annullate accettano l'header (le altre restituiscono 400 `Route is not batch-capable`), e un lotto sconosciuto, chiuso o di un'altra chiesa restituisce 403. Le rotte di modifica in blocco per persone e membri dei gruppi aprono e completano il proprio lotto e restituiscono il loro `batchId`.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | Settings.Edit | Elenca i lotti della chiesa, dal più recente (fino a 500) |
| GET | `/:id/results` | JWT | Batch owner or Settings.Edit | `{ batch, rows }`: il lotto e le voci del registro di controllo registrate al suo interno, dalla più vecchia. 404 se non trovato |
| POST | `/` | JWT | — | Apre un lotto di proprietà del chiamante. Corpo: `{ label, source }` (entrambi facoltativi). Restituisce il lotto con il suo `id` e uno `status` di `open` |
| POST | `/:id/complete` | JWT | Batch owner or Settings.Edit | Chiude un lotto aperto e memorizza quante voci ha registrato. 400 se il lotto non è aperto, 404 se non trovato |
| POST | `/:id/undo` | JWT | Batch owner or Settings.Edit | Annulla un lotto completato. Ogni record torna com'era prima del lotto, e un record che è stato modificato di nuovo nel frattempo viene saltato. Restituisce `{ restored, skippedConflicts, failed, status }`, dove `status` è `undone` o `partial`. 400 se il lotto non è completato o è stato creato più di 30 giorni fa, 404 se non trovato |

## GDPR

Percorso base: `/membership/gdpr`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/people/:personId/export` | JWT | Domain.Admin | Ciò che è memorizzato su una persona, in tutti i moduli, come un unico oggetto JSON: la persona e il nucleo familiare, gruppi e richieste di adesione, preferenze di visibilità, valori dei campi personalizzati, permessi sui moduli e risposte (con le risposte alle domande), donazioni e registri di pagamento, visite, dispositivi, notifiche, note, incarichi di servizio, date di indisponibilità e attività, iscrizioni, RSVP e prenotazioni agli eventi, e documenti. I messaggi privati sono esclusi. Le note riservate sono incluse solo quando il chiamante ha anche People.ViewConfidentialNotes; `confidentialNotesIncluded` indica se lo sono state |
| DELETE | `/people/:personId/anonymize` | JWT | Domain.Admin | Cancella i dati personali di una persona. Il record della persona resta ma viene rinominato (nome `Anonymized`, cognome `User`), perde i suoi campi di contatto e personali, e viene contrassegnato come rimosso ed escluso. Appartenenze ai gruppi, metodi e abbonamenti di pagamento, dispositivi, notifiche, messaggi privati, incarichi di servizio, date di indisponibilità, iscrizioni, documenti e la foto vengono eliminati. Donazioni e visite vengono conservate senza la persona, e il testo dei messaggi pubblicati dalla persona viene cancellato. L'accesso della persona viene rimosso da questa chiesa, ed eliminato quando nessun'altra chiesa lo usa. Restituisce 400 quando la persona è l'unico amministratore di dominio della chiesa. Invia `person.destroyed`. Non è reversibile |

## Stato del server {#server-health}

Percorso base: `/membership/serverHealth`

Diagnostica per chi gestisce il server, usata dalla pagina di amministrazione del server. Ogni rotta richiede il permesso Server.Admin, che nessun ruolo di chiesa o ambito di chiave API concede.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | Server.Admin | Lista di controllo della configurazione: `{ environment, groups }`, dove ogni gruppo elenca le voci come `{ key, label, configured, detail }`. Indica se ogni impostazione è presente (segreti, posta, archiviazione, chiavi di terze parti, URL dei moduli, connessioni al database) e non restituisce mai il valore di un segreto. `detail` contiene solo nomi non segreti come l'ambiente, il sistema di posta e il file store |
| GET | `/jobs` | JWT | Server.Admin | Stato dei processi pianificati: `{ latest, recentFailures }`, l'esecuzione più recente di ogni processo e le 25 esecuzioni fallite più recenti |
| GET | `/today` | JWT | Server.Admin | Problemi che richiedono subito una persona: `{ jobs: { problems, recorded, githubUnknown } }`. `problems` elenca i processi pianificati che si sono fermati o continuano a fallire come `{ job, runsOn, lastSuccess? }` (`runsOn` è `AWS` o `GitHub`), `recorded` è `false` quando nessun processo è ancora stato eseguito, e `githubUnknown` è `true` quando non è stato possibile chiedere a GitHub |
| GET | `/migrations` | JWT | Server.Admin | Mantenuto per i client esistenti. Restituisce `{ environment, storage: "sqlite", modules: [] }`. L'Api aggiorna i propri file di database, quindi non c'è nulla da elencare o eseguire |

## Pagine correlate

- [Autenticazione e permessi](./authentication.md) — Flusso di accesso, JWT, OAuth, modello dei permessi
- [Endpoint Presenze](./attendance.md) — Tracciamento di culti e visite
- [Struttura del modulo](../module-structure.md) — Schemi di organizzazione del codice
