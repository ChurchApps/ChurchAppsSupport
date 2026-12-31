---
title: "Autenticazione e permessi"
description: "Riferimento per il login JWT, i codici di accesso, SSO, l'accesso a due fattori, i flussi OAuth 2.0, le chiavi API e il modello dei permessi per gli sviluppatori."
---

# Autenticazione e permessi

<div class="article-intro">

L'API di ChurchApps usa l'autenticazione basata su JWT. Gli utenti effettuano l'accesso per ricevere un token che codifica la loro identità, l'appartenenza alla chiesa e i permessi. Questa pagina descrive i flussi di accesso (password, codice inviato via email, single sign-on, verifica in due fattori), il modello dei permessi, OAuth, il relay dei provider usato dalle app per TV e la gestione delle chiavi API.

</div>

## Flusso di accesso

### Accesso standard

```
POST /membership/users/login
```

**Autenticazione:** Pubblico

Accetta uno di tre tipi di credenziali:

| Campo | Descrizione |
|-------|-------------|
| `email` + `password` | Accesso standard con email e password |
| `jwt` | Nuova autenticazione con un JWT esistente |
| `authGuid` | GUID di autenticazione monouso, da `verifyCode`, dal link di un'email di invito o da `register` quando il server non ha un'email configurata |

**Risposta:**

```json
{
  "user": {
    "id": "abc-123",
    "email": "jane@example.com",
    "firstName": "Jane",
    "lastName": "Doe",
    "jwt": "<user-jwt>"
  },
  "userChurches": [
    {
      "church": { "id": "church-1", "name": "First Church", "subDomain": "firstchurch" },
      "person": { "id": "person-1", "membershipStatus": "Member" },
      "groups": [{ "id": "group-1", "name": "Choir", "leader": false }],
      "apis": [
        {
          "keyName": "MembershipApi",
          "permissions": [
            { "contentType": "People", "action": "View" },
            { "contentType": "People", "action": "Edit" }
          ],
          "jwt": "<api-jwt>"
        }
      ],
      "jwt": "<church-jwt>"
    }
  ]
}
```

Non esiste un token di primo livello. Ogni voce di `userChurches` contiene un `jwt` limitato a quella chiesa; invialo come `Authorization: Bearer <jwt>` nelle richieste successive. `user.jwt` identifica solo l'utente (senza chiesa né permessi), e ogni voce di `apis` ha un proprio `jwt` con le stesse rivendicazioni del token della chiesa più `apiName`. Tutti scadono dopo 2 giorni; `user.jwt` può comunque essere inviato di nuovo a questo endpoint come `jwt` per altri 30 giorni dopo la scadenza, per ottenere una nuova risposta.

Una voce può anche includere `actFor`, i figli per cui la persona può agire, come `[{ id, name }]`. Usalo solo per decidere cosa mostrare: l'API controlla ogni richiesta da sola (vedi [Agire per un figlio](./doing.md#acting-for-a-child)).

Se i dati di una chiesa non possono essere letti durante l'accesso, quella chiesa viene esclusa da `userChurches` e il suo ID viene elencato in `unavailableChurchIds`. Questo campo e `incompleteChurchRoleLookup` (`true` quando alcune ricerche di ruolo sono fallite) compaiono solo quando c'è un problema.

L'esempio è abbreviato. Ogni `church` contiene anche `archivedDate`, i campi dell'indirizzo e un array `settings` con le impostazioni del logo; ogni gruppo ha anche `tags`; ogni permesso ha anche `contentId`; e `apis` può includere una voce `ReportingApi` con un elenco `permissions` vuoto. Un accesso non riuscito riceve `401` con `{ "errors": ["Login failed"] }`, e troppi tentativi falliti ricevono `429`.

### Accesso a due fattori {#two-factor-sign-in}

Gli utenti possono attivare l'accesso a due fattori con app di autenticazione (TOTP). Per questi utenti, un accesso con `email` + `password`, `authGuid` o SSO non restituisce un token, ma una richiesta di verifica:

```json
{ "mfaRequired": true, "mfaToken": "<challenge-token>" }
```

Il token di verifica è valido per 5 minuti. Rinvialo allo stesso endpoint insieme al codice:

```json
{ "mfaToken": "<challenge-token>", "mfaCode": "123456" }
```

`mfaCode` può essere il codice attuale a 6 cifre dell'app di autenticazione oppure uno dei dieci codici di backup monouso dell'utente. Un codice errato restituisce `Invalid code`, e i tentativi ripetuti falliti sono limitati per account. Un nuovo accesso con `jwt` non viene mai sottoposto a verifica, quindi le sessioni esistenti continuano a rinnovarsi. La risposta di accesso non indica se l'accesso a due fattori è attivo; un utente connesso lo legge da `GET /status` più sotto.

Gli endpoint seguenti gestiscono l'accesso a due fattori. I primi quattro agiscono sul proprio account dell'utente connesso; il ripristino è riservato agli amministratori del server.

Percorso base: `/membership/users/mfa`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/status` | JWT | — | Lo stato dell'utente stesso: `{ enabled, backupCodesLeft }` |
| POST | `/setup` | JWT | — | Avvia (o riavvia) la configurazione; restituisce `{ secret, otpauthUrl }` per il codice QR. Non viene applicato nulla finché `/enable` non riesce. 400 se l'accesso a due fattori è già attivo |
| POST | `/enable` | JWT | — | Corpo: `{ code }`, il codice attuale dell'app di autenticazione per il segreto ottenuto da `/setup`. Lo attiva e restituisce `{ backupCodes }` una sola volta. 400 per un codice errato (`Invalid code`) o quando non c'è una configurazione in sospeso (`Start setup again`); 429 dopo 10 codici errati in 15 minuti |
| POST | `/disable` | JWT | — | Corpo: `{ code }` (codice dell'app o di backup). Lo disattiva e restituisce `{ enabled: false }`. 400 `Invalid code`; 429 dopo 10 codici errati in 15 minuti, con un limite condiviso con la verifica in fase di accesso |
| POST | `/reset/:userId` | JWT | Server.Admin | Lo disattiva per un altro utente eliminando il suo record di verifica in due fattori. Non serve il codice di quell'utente. Restituisce `{ enabled: false }` |

I segreti sono memorizzati cifrati e i codici di backup sono memorizzati come hash. Attivazione, disattivazione e ripristino vengono registrati nel registro di controllo.

### Codici di accesso via email

Un utente può anche accedere con un codice a 6 cifre inviato al proprio indirizzo email, invece della password. Il codice è valido per 10 minuti e funziona una sola volta. Il server deve avere configurata la posta in uscita.

Percorso base: `/membership/users`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| POST | `/requestLoginCode` | Public | — | Invia via email un codice di accesso. Corpo: `{ email }`. Risponde sempre `{ emailed: true }`, quindi la risposta non rivela se l'indirizzo ha un account. Un nuovo codice sostituisce qualsiasi codice di accesso o di reimpostazione della password emesso in precedenza. 400 per un indirizzo non valido o se il server non ha l'email configurata; 429 dopo 10 richieste per un indirizzo in 15 minuti (limite condiviso con `/forgot`) |
| POST | `/loginWithCode` | Public | — | Accede con il codice. Corpo: `{ email, code, appName? }`. Restituisce la stessa risposta di `POST /login`, oppure la richiesta `{ mfaRequired, mfaToken }` quando l'utente ha l'accesso a due fattori attivo. Un codice errato, scaduto o già usato restituisce 400 `Invalid or expired code`. Ogni codice consente 5 tentativi, poi viene scartato; 429 dopo 10 tentativi falliti per un indirizzo in 15 minuti (limite condiviso con `/verifyCode`) |

Si applica anche un limite per IP di 50 tentativi conteggiati in 15 minuti, condiviso con gli altri endpoint di accesso.

### Single Sign-On

L'accesso con Google e Microsoft avviene con un flusso di reindirizzamento nel browser. Un provider viene proposto solo se il server ha configurati per esso un ID client e un segreto.

Percorso base: `/membership/users/sso`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/providers` | Public | — | Elenca i provider configurati, per esempio `["google", "microsoft"]` |
| GET | `/authorize/:provider?returnUrl=` | Pubblico | — | Avvia l'accesso: imposta un cookie `sso_state` di 10 minuti e reindirizza (302) alla schermata di scelta dell'account del provider. `returnUrl` è la pagina in cui il browser finisce dopo. Deve essere un URL `https` su `b1.church` o uno dei suoi sottodomini, un URL esattamente su `https://admin.freeplay.church` o `https://lessons.church` (FreePlay Admin e Lessons.church; i sottodomini di questi non sono accettati), oppure un'origine o un host elencato dal server in `SSO_ALLOWED_ORIGINS`; `localhost` è accettato solo sui server di sviluppo. 400 per un provider sconosciuto o non configurato, o per un `returnUrl` non consentito |
| GET | `/callback/:provider?code=&state=` | Public | — | Dove il provider rimanda il browser; i client non lo chiamano direttamente. Verifica il `state` firmato (valido per 10 minuti) rispetto al cookie, controlla il token ID del provider e richiede un indirizzo email verificato dal provider, poi trova l'utente con quell'email o ne crea uno. Reindirizza (302) a `returnUrl` con il risultato nel frammento dell'URL: `#jwt=` (un token utente valido per 10 minuti; inviarlo a `/membership/users/login` come `jwt`), `#mfaToken=` (la richiesta di verifica in due fattori, se l'utente la ha attiva), oppure `#loginError=` (un messaggio). 400 quando `state` non è valido o è scaduto |

### Contenuto del token

Un `jwt` della chiesa codifica:
- `id` — ID utente (con `email`, `firstName` e `lastName`)
- `churchId` — La chiesa a cui è limitato il token
- `personId` — Scheda persona per quella chiesa
- `permissions` — I permessi dell'utente in quella chiesa, come un unico elenco piatto
- `groupIds`, `leaderGroupIds` e `membershipStatus` — I gruppi della persona, i gruppi che guida e il suo stato di appartenenza

### Selezione della chiesa

Gli utenti possono appartenere a più chiese. La risposta di accesso contiene una voce `userChurches` per ogni chiesa, ciascuna con i propri permessi e il proprio `jwt`. Per cambiare chiesa, il client invia il `jwt` della voce di quella chiesa; non genera da solo i token.

Un utente con molte chiese ottiene un accesso più rapido se il client ne richiede una alla volta. Aggiungi questi campi facoltativi al corpo di `POST /membership/users/login` o `POST /membership/users/loginWithCode`:

| Campo | Descrizione |
|-------|-------------|
| `churchMode` | `"selected"` carica permessi e token solo per `churchId` |
| `churchId` | La chiesa a cui accedere. Omettilo per ottenere solo l'elenco, per un selettore di chiesa |

Le altre chiese dell'utente tornano con `deferred: true`, solo `id`, `name` e `subDomain` della chiesa, un elenco `apis` vuoto e nessun `jwt`. Controlla sempre `deferred` prima di usare una voce. Quando l'utente sceglie una di queste chiese, invia di nuovo `user.jwt` come `jwt` con `churchMode: "selected"` e il `churchId` di quella chiesa. Richiedere una chiesa a cui l'utente non appartiene non lo aggiunge mai a quella chiesa.

Senza `churchMode`, ogni chiesa viene caricata come prima.

## Registrazione utenti

### Registrare un nuovo utente

```
POST /membership/users/register
```

**Autenticazione:** Pubblico

```json
{
  "email": "jane@example.com",
  "firstName": "Jane",
  "lastName": "Doe",
  "appName": "B1 Admin",
  "appUrl": "https://app.b1.church"
}
```

Crea un utente con una password temporanea casuale e invia via email un codice di verifica a 6 cifre valido per 15 minuti. Il client passa quel codice a `POST /membership/users/verifyCode` per ottenere un `authGuid`, poi imposta una password con `setPasswordGuid` (vedi [Gestione delle password](#password-management)). La risposta contiene il nuovo utente e `mailConfigured`. Quando il server non ha l'email configurata, non viene inviato alcun codice: la risposta contiene `mailConfigured: false` e un `authGuid`, valido per 15 minuti, da usare direttamente. Un indirizzo che ha già un account restituisce 400 `user already exists`. La registrazione non concede mai l'accesso di amministratore del server; su un server self-hosted il proprietario lo [concede dall'host](../../deployment/docker.md#grant-server-admin-access).

È accettato un campo facoltativo anti-bot: `fillMs`, per quanto tempo è rimasto aperto il modulo, in millisecondi. Se `fillMs` è un numero inferiore a 2000, non viene creato alcun account, ma l'endpoint restituisce comunque un normale `200`, così i bot non possono capire di essere stati respinti. I client che lo omettono si registrano normalmente. Non esiste un campo honeypot; un valore `website` viene ignorato.

La registrazione è limitata a 20 richieste per indirizzo IP all'ora. Le richieste successive ricevono `429`.

### Registrare una nuova chiesa

```
POST /membership/churches/add
```

**Autenticazione:** JWT

Dopo aver registrato un utente, chiama questo endpoint per creare una chiesa e associarvi l'utente.

### Verificare se un'email ha un account

I moduli di accesso e registrazione possono verificare se un indirizzo appartiene già a un utente prima di scegliere quale passaggio mostrare.

Percorso base: `/membership/users`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| POST | `/checkEmail` | Public | — | Corpo: `{ email }`. Restituisce `{ exists, peopleMatches }`: `exists` indica se un account utente ha quell'indirizzo, e `peopleMatches` è sempre un array vuoto. 400 per un indirizzo non valido; 429 dopo 60 chiamate da un IP in 10 minuti |

## Gestione delle password {#password-management}

| Metodo | Percorso | Autenticazione | Descrizione |
|--------|----------|----------------|-------------|
| POST | `/membership/users/forgot` | Public | Invia un'email di reimpostazione della password. Corpo: `{ "userEmail": "...", "appName": "...", "appUrl": "..." }` |
| POST | `/membership/users/verifyCode` | Public | Verifica il codice a 6 cifre di un'email di reimpostazione della password o di registrazione (valido per 15 minuti). Corpo: `{ "email": "...", "code": "..." }`. Restituisce `{ "authGuid": "..." }`, valido per 15 minuti, da passare a `setPasswordGuid`. I codici di accesso non sono accettati qui. 400 `invalid code` o `code expired`; 429 `too many attempts` al sesto tentativo sullo stesso codice, che viene scartato; 429 dopo 10 codici errati per un indirizzo in 15 minuti (limite condiviso con `loginWithCode`) |
| POST | `/membership/users/setPasswordGuid` | Public | Imposta una nuova password usando un GUID di autenticazione. Il GUID proviene da `verifyCode` (dopo un codice di reimpostazione o registrazione), dalla risposta di `register` quando il server non ha un'email configurata, oppure dal link di un'email di invito. Corpo: `{ "authGuid": "...", "newPassword": "..." }`; `newPassword` deve avere almeno 6 caratteri (altrimenti 400). Restituisce `{ "success": true, "email": "..." }` e cancella il GUID, oppure `{ "success": false }` (sempre con 200) quando il GUID è sconosciuto o scaduto |
| POST | `/membership/users/updatePassword` | JWT | Cambia la password dell'utente corrente. Corpo: `{ "currentPassword": "...", "newPassword": "..." }`. Entrambi sono obbligatori, e `newPassword` deve avere almeno 6 caratteri (altrimenti 400). Una `currentPassword` errata restituisce 401 `Incorrect password` |

## Modello dei permessi

I permessi sono organizzati per modulo e assegnati agli utenti tramite i ruoli. Ogni permesso ha un **tipo di contenuto** e un'**azione**.

### Riferimento dei permessi

| Sezione visualizzata | Tipo di contenuto | Azione | Descrizione |
|----------------------|-------------------|--------|-------------|
| **Presenze** | Attendance | Checkin | Registra i membri al check-in ai culti |
| | Attendance | Edit | Modifica i record di presenza |
| | Services | Edit | Gestisce i culti e gli orari dei culti |
| | Attendance | View | Visualizza i record di presenza |
| | Attendance | View Summary | Visualizza i riepiloghi e i report delle presenze |
| **Donazioni** | Donations | Edit | Crea e modifica i record delle donazioni |
| | Donations | Enter | Aggiunge o modifica donazioni nei lotti ancora aperti; i pagamenti tramite gateway restano solo Edit |
| | Settings | Edit | Modifica le impostazioni di offerte/pagamenti |
| | Donations | View Summary | Visualizza i report riepilogativi delle donazioni |
| | Donations | View | Visualizza i singoli record delle donazioni |
| **Persone e gruppi** | Forms | Admin | Piena amministrazione dei moduli |
| | Forms | Edit | Modifica le definizioni dei moduli |
| | Plans | Edit | Modifica i piani di servizio |
| | Group Members | Edit | Aggiunge/rimuove membri del gruppo |
| | Groups | Edit | Crea e modifica i gruppi |
| | Households | Edit | Modifica le assegnazioni ai nuclei familiari |
| | People | Edit | Modifica qualsiasi scheda persona |
| | People | Edit Self | Modifica solo la propria scheda persona |
| | Roles | Edit | Gestisce i ruoli e le assegnazioni degli utenti |
| | Group Members | View | Visualizza gli elenchi dei membri dei gruppi |
| | People | View Members | Visualizza solo i membri (non i visitatori) |
| | People | View Names | Visualizza solo i nomi; le ricerche di persone restituiscono il record di base |
| | People | View | Visualizza tutte le persone |
| | People | View Confidential Notes | Visualizza le note riservate su una persona |
| | Roles | View | Visualizza i ruoli e le assegnazioni |
| | Settings | Edit | Modifica le impostazioni della chiesa |
| **Contenuti** | Content | Edit | Modifica pagine, sezioni, elementi |
| | Settings | Edit | Modifica le impostazioni dei contenuti |
| | StreamingServices | Edit | Gestisce la configurazione dei servizi di streaming |
| | Chat | Host | Ospita/modera le sessioni di chat |
| | Registrations | View | Visualizza le iscrizioni agli eventi e i relativi pagamenti |
| | Registrations | Edit | Gestisce le iscrizioni agli eventi: tipi, selezioni, coupon, pagamenti e rimborsi |
| | Calendars | Admin | Risolve i conflitti e le approvazioni dei calendari; accettato al posto di Content Edit sugli endpoint degli eventi |
| **Messaggistica** | Texting | Send | Invia messaggi SMS |
| | Messaging | Admin | Amministrazione della messaggistica: registri di consegna e dispositivi e notifiche di altri utenti |
| **Attività** | Tasks | View | Visualizza flussi di lavoro e schede |
| | Tasks | Edit | Modifica tutte le schede e le attività |
| | Tasks | Admin | Gestisce i flussi di lavoro e le automazioni |
| **Lezioni** | Schedules | Edit | Modifica i programmi delle lezioni (API Lessons) |
| | Content | Edit | Modifica i contenuti (API Lessons) |

### Come vengono verificati i permessi

Ogni handler verifica i propri permessi. `actionWrapper` passa all'handler il chiamante come `au`, e l'handler chiama `au.checkAccess()` con il permesso necessario:

```typescript
@httpPost("/")
public async save(req: express.Request<{}, {}, Campus[]>, res: express.Response): Promise<unknown> {
  return this.actionWrapper(req, res, async (au) => {
    // Require a specific permission
    if (!au.checkAccess(Permissions.settings.edit)) return this.json({}, 401);

    // ...save the campuses, scoped to au.churchId
  });
}
```

Non esiste un livello CRUD generico: ogni handler chiama `checkAccess` per il permesso di cui ha bisogno, e le tabelle degli endpoint mostrano quel permesso nella colonna Permesso (`—` quando una rotta non richiede un permesso particolare). `checkAccess` restituisce `true` solo quando il token del chiamante contiene quel tipo di contenuto e quell'azione; una verifica non riuscita di solito risponde `401` con un corpo JSON vuoto.

### Amministratore del server {#server-admin}

Il permesso `Server.Admin` concede pieno accesso a tutte le chiese. Deriva dall'appartenenza al ruolo di amministratore del server. Su un server self-hosted, il proprietario lo [concede dall'host](../../deployment/docker.md#grant-server-admin-access).

## Strumenti utente per l'amministratore del server

Endpoint di supporto per consultare un account utente e accedere come quell'utente. Entrambi rispondono 401 a meno che il chiamante non abbia `Server.Admin`. La ricerca utenti (`GET /membership/users/search`) è elencata in [Membership: Utenti](./membership.md#users), e il ripristino della verifica in due fattori in [Accesso a due fattori](#two-factor-sign-in).

Percorso base: `/membership/users`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/:id/details` | JWT | Server.Admin | Riepilogo dell'account per qualsiasi utente: `{ id, email, firstName, lastName, registrationDate, lastLogin, mfaEnabled, churches }`. Ogni chiesa è `{ id, name, subDomain, viaMembership, viaRoles }`, dove i due flag indicano se l'utente è collegato a quella chiesa tramite un record di appartenenza, tramite un ruolo, o entrambi. 404 se l'utente non esiste |
| GET | `/:id/impersonate` | JWT | Server.Admin | Restituisce `{ jwt }`, un token utente per l'utente di destinazione. È valido per 2 ore e non può essere rinnovato una volta scaduto. Invialo a `/login` come `jwt` per ottenere la risposta di accesso di quell'utente. Ogni chiamata viene registrata nel registro di controllo con l'ID utente e l'indirizzo IP dell'amministratore. 404 se l'utente non esiste |

## OAuth 2.0

L'API supporta OAuth 2.0 per le integrazioni di terze parti. Sono disponibili due tipi di concessione.

### Flusso con codice di autorizzazione

1. **Autorizzazione:** `POST /membership/oauth/authorize` (richiede JWT)
   - Corpo: `{ "client_id": "...", "redirect_uri": "...", "response_type": "code", "scope": "...", "state": "...", "code_challenge": "...", "code_challenge_method": "S256" }`
   - `code_challenge` / `code_challenge_method` (PKCE, solo `S256`) sono obbligatori per i client pubblici senza segreto
   - Restituisce: `{ "code": "...", "state": "..." }`

2. **Scambio del codice con un token:** `POST /membership/oauth/token` (Pubblico)
   - Corpo: `{ "grant_type": "authorization_code", "code": "...", "client_id": "...", "client_secret": "...", "redirect_uri": "...", "code_verifier": "..." }`
   - Invia `code_verifier` quando il passaggio di autorizzazione ha usato un `code_challenge`; i client pubblici omettono `client_secret`. Sono accettati corpi JSON o codificati come form
   - Restituisce: `{ "access_token": "...", "token_type": "Bearer", "expires_in": 604800, "refresh_token": "...", "scope": "..." }`

3. **Rinnovo del token:** `POST /membership/oauth/token` (Pubblico)
   - Corpo: `{ "grant_type": "refresh_token", "refresh_token": "...", "client_id": "...", "client_secret": "..." }`

I token di accesso scadono per impostazione predefinita dopo **7 giorni** (`expires_in` vale `604800` secondi). Un'API self-hosted può cambiare questo valore con la variabile d'ambiente `OAUTH_ACCESS_TOKEN_SECONDS`. I refresh token scadono dopo **90 giorni**. Vedi [App collegate](../connected-apps.md#refresh-token) per sapere come ruotano i refresh token.

### Flusso con codice dispositivo (RFC 8628)

Per i dispositivi senza browser (app per TV, chioschi):

1. **Richiesta del codice dispositivo:** `POST /membership/oauth/device/authorize` (Pubblico)
   - Corpo: `{ "client_id": "...", "scope": "..." }`
   - Restituisce: `{ "device_code": "...", "user_code": "ABCD23", "verification_uri": "https://admin.b1.church/device", "verification_uri_complete": "https://admin.b1.church/device?code=ABCD23", "expires_in": 900, "interval": 5 }`
   - `user_code` è composto da 6 lettere e cifre, senza trattino. `verification_uri` è l'indirizzo di B1Admin del server seguito da `/device`, e `verification_uri_complete` è lo stesso indirizzo con il codice già inserito

2. **L'utente inserisce il codice** nell'URI di verifica e approva o nega

3. **Interrogazione per il token:** `POST /membership/oauth/token` (Pubblico)
   - Corpo: `{ "grant_type": "urn:ietf:params:oauth:grant-type:device_code", "device_code": "...", "client_id": "..." }`
   - Restituisce `authorization_pending` finché non viene approvato, poi restituisce il token di accesso

### Endpoint di autorizzazione e token

Gli endpoint usati dai due flussi sopra. Gli errori ricevono lo stato 400 e un corpo in stile OAuth, per esempio `{ "error": "invalid_grant" }`.

Percorso base: `/membership/oauth`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| POST | `/authorize` | JWT | — | Emette un codice di autorizzazione per l'utente connesso e la chiesa nel suo JWT. Corpo: `{ client_id, redirect_uri, response_type, scope, state?, code_challenge?, code_challenge_method? }`. `redirect_uri` deve corrispondere esattamente a uno registrato per il client, `response_type` deve essere `code`, e un client senza segreto deve inviare un `code_challenge` `S256`. Restituisce `{ code, state }`; il codice funziona una sola volta e scade dopo 10 minuti. 400 con `invalid_client`, `invalid_redirect_uri`, `unsupported_response_type`, `invalid_request` oppure `access_denied` (il chiamante non ha un record di appartenenza a quella chiesa) |
| POST | `/token` | Public | — | Scambia una concessione con token. Il corpo (JSON o codificato come form) contiene `client_id` e un `grant_type` di `authorization_code` (con `code`, più `code_verifier` quando il codice è stato emesso con una challenge), `refresh_token` (con `refresh_token`), oppure `urn:ietf:params:oauth:grant-type:device_code` (con `device_code`). Un client che ha un segreto deve inviare anche `client_secret`, tranne che nella concessione del dispositivo. Restituisce `{ access_token, token_type, expires_in, created_at, refresh_token, scope }`, più `plan_type_id` quando è stato scelto all'approvazione del dispositivo. 400 con `invalid_client`, `invalid_request`, `invalid_grant` oppure `unsupported_grant_type`; nella concessione del dispositivo, `authorization_pending` significa continuare a interrogare, mentre `expired_token` o `access_denied` terminano il flusso |
| POST | `/device/authorize` | Public | — | Avvia il flusso del dispositivo. Corpo: `{ client_id, scope? }`; `scope` ha come valore predefinito `content offline_access`. Restituisce `{ device_code, user_code, verification_uri, verification_uri_complete, expires_in, interval }`: un `user_code` di 6 caratteri, `expires_in` di 900 secondi e un `interval` di interrogazione di 5 secondi. 400 `invalid_request` senza `client_id`; 400 `invalid_client` per un client sconosciuto o registrato da sé |

### Gestione dei client OAuth

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/membership/oauth/clients` | JWT | Server.Admin | Elenca tutti i client OAuth |
| GET | `/membership/oauth/clients/:id` | JWT | Server.Admin | Ottiene un client per ID |
| GET | `/membership/oauth/clients/clientId/:clientId` | JWT | — | Ottiene un client per client ID (segreto oscurato) |
| POST | `/membership/oauth/clients` | JWT | Server.Admin | Crea o aggiorna un client |
| DELETE | `/membership/oauth/clients/:id` | JWT | Server.Admin | Elimina un client |
| POST | `/membership/oauth/register` | Public | — | Registrazione dinamica del client (RFC 7591) per client pubblici come i connettori MCP. Vedi [App collegate](../connected-apps.md#dynamic-client-registration) |

### Endpoint di approvazione dei dispositivi

| Metodo | Percorso | Autenticazione | Descrizione |
|--------|----------|----------------|-------------|
| GET | `/membership/oauth/device/pending/:userCode` | JWT | Ottiene le informazioni sul codice dispositivo in attesa per l'interfaccia di approvazione |
| POST | `/membership/oauth/device/approve` | JWT | Approva un'autorizzazione del dispositivo. Corpo: `{ "user_code": "...", "church_id": "..." }` |
| POST | `/membership/oauth/device/deny` | JWT | Nega un'autorizzazione del dispositivo. Corpo: `{ "user_code": "..." }` |

### App collegate

Le app che un utente ha autorizzato, elencate in B1Admin in **Impostazioni → Sviluppatori → App collegate**. Vedi [OAuth + App collegate](../connected-apps.md#connected-apps-user-facing) per i concetti.

Percorso base: `/membership/oauth`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/connections` | JWT | Settings.Edit | Elenca le connessioni attive dell'utente stesso nella chiesa corrente: `[{ id, clientId, clientName, scopes, createdAt, expiresAt }]`. I token scaduti sono esclusi, così come i token ruotati conservati solo per la finestra di tolleranza del refresh |
| DELETE | `/connections/:id` | JWT | Settings.Edit | Revoca una delle proprie connessioni tramite il suo ID token. Elimina il token memorizzato e gli eventuali predecessori ruotati ancora nella finestra di tolleranza del refresh, quindi il suo refresh token non può più essere usato. 404 se l'ID è sconosciuto; 403 se il token non appartiene al chiamante nella chiesa corrente |

## Relay dei provider

Un'app per TV non può ricevere un reindirizzamento OAuth, quindi l'API inoltra l'accesso per conto suo ai provider di contenuti esterni (unità cloud, librerie di programmi di studio). Il dispositivo crea una sessione di relay, invia l'utente alla pagina di accesso del provider con il `redirectUri` della sessione come URI di reindirizzamento e il codice della sessione come `state`, poi interroga finché il provider non ha richiamato l'app. Nessuna di queste rotte accetta un accesso B1: la credenziale è il codice di sessione, il verificatore PKCE o il token del provider stesso. Una sessione dura 15 minuti.

Percorso base: `/membership/oauth/relay`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| POST | `/sessions` | Public | — | Crea una sessione di relay. Corpo: `{ provider, codeChallenge? }`: `provider` è l'ID del provider di contenuti, e `codeChallenge` è una challenge PKCE S256, necessaria se il dispositivo chiamerà `/exchange`. Restituisce `{ sessionCode, redirectUri, expiresIn, interval }`: un codice di 8 caratteri, l'URL di callback da fornire al provider, 900 secondi e un intervallo di interrogazione di 5 secondi. 400 `invalid_request` se manca `provider` o la challenge è malformata |
| GET | `/sessions/:sessionCode` | Public | — | Interroga una sessione. Restituisce `{ status, expiresIn }` finché è in attesa. Dopo che il provider ha richiamato l'app, restituisce `{ status: "completed", authCode }` una sola volta ed elimina la sessione; il dispositivo scambia poi il codice direttamente con il provider. 404 se il codice è sconosciuto o scaduto |
| GET | `/callback?code=&state=` | Public | — | La destinazione di reindirizzamento verso cui il provider manda il browser dell'utente, con `state` impostato al codice di sessione. Memorizza il codice di autorizzazione nella sessione in attesa e mostra una pagina HTML di conferma. Un `error` del provider, un parametro mancante, oppure una sessione scaduta o già completata mostra invece una pagina HTML di errore |
| POST | `/sessions/:sessionCode/exchange` | Public | — | Interroga e scambia in una sola chiamata, per i provider il cui segreto client è detenuto dal server (`onedrive`, `googledrive`). Corpo: `{ codeVerifier }`, che deve corrispondere al `codeChallenge` con cui è stata creata la sessione. Restituisce `{ status, expiresIn }` finché è in attesa. Una volta che il provider ha richiamato l'app, elimina la sessione, scambia il codice con il provider e restituisce `{ status: "completed", access_token, refresh_token, token_type, expires_in, scope, created_at }`. 404 per una sessione sconosciuta o scaduta; 400 `unsupported_provider`, `invalid_request` (verificatore malformato, oppure sessione creata senza challenge) o `invalid_grant` (il verificatore non corrisponde, oppure il provider ha rifiutato il codice); 500 se il segreto del provider non è configurato |
| POST | `/refresh` | Public | — | Rinnova i token del provider per `onedrive` o `googledrive`. Corpo: `{ provider, refreshToken }`. Restituisce `{ access_token, refresh_token, token_type, expires_in, scope, created_at }`; se il provider non emette un nuovo refresh token, viene restituito quello inviato. 400 `unsupported_provider`, `invalid_request` o `invalid_grant`; 500 se il segreto del provider non è configurato |
| POST | `/gocurriculum/catalog` | Public | — | Carica il catalogo privato di un gruppo Go Curriculum. Corpo: `{ groupId, accessToken }`, dove `accessToken` è il token Go Curriculum dell'utente; viene verificato con il provider prima che venga restituito qualcosa. 400 `invalid_request` se manca uno dei due campi; 404 `not_found` per un accesso non valido o un gruppo sconosciuto; 429 `too_many_requests` dopo 300 chiamate da un IP in un'ora |

## Chiavi API

Endpoint per gestire le chiavi API di una chiesa (token bearer `cak_`). Vedi [Chiavi API](../api-keys.md) per il formato della chiave, il catalogo degli ambiti e come usarla.

Percorso base: `/membership/apiKeys`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | Settings.Edit | Elenca le chiavi della chiesa, dalla più recente. Le chiavi delle postazioni di check-in sono escluse. L'hash memorizzato non viene mai restituito; ogni voce ha `id`, `name`, `prefix`, `scopes`, `lastUsedAt`, `expiresAt` e `createdAt`, oltre ai `churchId`, `personId` e `userId` a cui la chiave è associata |
| GET | `/scopes` | JWT | Settings.Edit | `{ scopes }`: ogni nome di ambito che può essere assegnato a una chiave |
| POST | `/` | JWT | Settings.Edit | Crea una chiave associata all'utente, alla persona e alla chiesa del chiamante. Corpo: `{ name, scopes, expiresAt? }` (un oggetto, non un array). `scopes` è un array oppure una stringa separata da spazi o virgole; lasciarlo vuoto dà alla chiave tutti i permessi del chiamante. La risposta è il record della chiave più `key`, il valore grezzo `cak_<prefix>.<secret>`, restituito una sola volta. 400 per un nome di ambito sconosciuto; 403 quando la credenziale che fa la richiesta è a sua volta limitata e la nuova chiave avrebbe più accesso della sua |
| GET | `/stations` | JWT | Settings.Edit | Le postazioni di check-in della chiesa: `[{ id, name, mode, lastUsedAt }]` |
| POST | `/stations` | JWT | Settings.Edit | Registra una postazione di check-in, oppure rinominala o modificala inviandone l'`id`. Corpo: `{ id?, name, mode }`. La risposta di una nuova postazione include `key` (`b1s_<prefix>.<secret>`), restituita una sola volta. 400 per un nome mancante o troppo lungo (60 caratteri) o per una modalità sconosciuta; 403 quando la credenziale del chiamante è limitata dagli ambiti |
| GET | `/station` | Chiave postazione | — | La postazione a cui appartiene la chiave: `{ id, name, mode, churchId }`. 403 per qualsiasi altra credenziale |
| DELETE | `/:id` | JWT | Settings.Edit | Elimina una chiave della chiesa. Restituisce `{}` sia che l'ID corrisponda a una chiave sia che non corrisponda |

### Rotte che richiedono un accesso reale {#session-only-routes}

Alcune rotte dell'account accettano solo un token proveniente da un normale accesso a B1. Una chiave API o un token di accesso OAuth ottiene `403` con `{ "errors": ["Sign in to your account to do this. Connected apps and API keys are not allowed."] }`, qualunque siano i suoi ambiti. Sono: cambiare il nome visualizzato, l'email o la password; eliminare o impersonare un account; configurare, disattivare o reimpostare la verifica in due passaggi; scegliere o impersonare una chiesa; e approvare un'app o un dispositivo OAuth. Un token OAuth non può nemmeno essere scambiato per un token di accesso.

## Endpoint pubblici e autenticati

Le funzioni wrapper dell'API determinano i requisiti di autenticazione:

- **`actionWrapper`** (e la sua variante `actionWrapperAuth`) — Per le rotte che si aspettano un JWT. L'oggetto utente autenticato (`au`) è disponibile con `churchId`, `id` e i controlli dei permessi.
- **`actionWrapperAnon`** — Nessuna autenticazione richiesta. Usato per l'accesso, la registrazione, le consultazioni di contenuti pubblici e i ricevitori di webhook.

Nelle tabelle degli endpoint di questa documentazione, questi sono indicati rispettivamente come **JWT** e **Pubblico** nella colonna Autenticazione.

## Pagine correlate

- [Chiavi API](../api-keys.md) — Formato della chiave, ambiti e utilizzo di una chiave
- [OAuth + App collegate](../connected-apps.md) — Client OAuth, flussi di concessione, refresh token e revoca dell'accesso
- [Server MCP](../mcp.md) — Discovery OAuth e accesso per i client MCP
- [Struttura del modulo](../module-structure.md) — Come sono organizzati controller, repository e modelli
- [Setup locale](../local-setup.md) — Eseguire l'API in locale per lo sviluppo
