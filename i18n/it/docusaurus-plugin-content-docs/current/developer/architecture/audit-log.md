---
title: "Audit Log e Batch Annullabili"
description: "Descrive il log di audit dell'Api, che registra ogni modifica effettuata dagli utenti in tutti i moduli, e come i batch di importazione possono essere annullati riga per riga in B1 Admin."
---

# Audit Log e Batch Annullabili

<div class="article-intro">

Ogni mutazione avviata dall'utente nell'Api viene registrata — chi, cosa, quando e da dove — in tutti i moduli, senza alcun collegamento specifico per ogni controller. Sopra questo registro si trova un livello di batch: un'importazione o un'azione di massa può essere contrassegnata come batch e successivamente **annullata** riga per riga, secondo il modello di Planning Center. Entrambi risiedono in un'unica tabella `auditLogs` nel database di membership e sono gestiti interamente da un unico punto di controllo, `BaseController.actionWrapper`. Questa pagina descrive cosa viene sottoposto ad audit, dove sono conservati i dati, i compromessi sulle prestazioni che ne determinano la struttura e come l'annullamento inverta in modo sicuro un batch senza transazioni tra database.

</div>

## Panoramica

```
every mutating request (POST/PUT/PATCH/DELETE)
        │
        ▼
BaseController.actionWrapper ──▶ derive {module, entityType, category, action}
        │                         from req.baseUrl + method  (AUDIT_REGISTRY = overrides/opt-outs only)
        │
        ├─ normal mode ─────────▶ run action ─▶ await AuditLogHelper.log(after-values)  ──┐
        │                                        (deletes also capture a before-image)     │
        │                                                                                  ▼
        └─ X-Batch-Id present ──▶ snapshot before-images (strict) ─▶ run action ─▶ audit rows tagged batchId
                                                                                           │
                                                                                           ▼
                                                             auditLogs  (membership DB, one table, all modules)
                                                                                           │
   POST /membership/batches/:id/undo ──▶ BatchUndoHelper ──▶ walk rows reverse, per entity ┘
                                          conflict guard → restore / delete / re-insert
```

Due fatti strutturali guidano tutto ciò che segue:

1. **Il livello dei controller è l'unico punto che conosce l'attore.** I repository non vedono mai `AuthenticatedUser`; solo i controller detengono `au`. Ogni controller di ogni modulo passa già attraverso `BaseController.actionWrapper`, quindi è lì che si inserisce l'audit — senza modificare le firme di alcun repository.
2. **Un'unica tabella serve tutti i moduli.** Le righe di audit per donazioni, presenze, contenuti e così via vengono tutte scritte nella tabella `auditLogs` del database di membership tramite `RepoManager.getRepos("membership")`, anche da un controller che non appartiene al modulo membership. La domanda "tutto ciò che Jane ha modificato oggi" resta una singola query.

## Cosa Viene Sottoposto ad Audit

L'audit è **attivo per impostazione predefinita per ogni verbo di modifica su ogni route**. `actionWrapper` deriva i campi di audit dalla richiesta senza alcuna configurazione per route:

| Campo | Derivato da |
|-------|-------------|
| `module` | `this.moduleName` (il modulo proprietario) |
| `entityType` | ultimo segmento di `req.baseUrl` reso al singolare (ad esempio `/membership/people` → `person`) |
| `category` | per impostazione predefinita uguale a `entityType` |
| `action` | `${entityType}_saved` per `POST /`, `${entityType}_deleted` per `DELETE /:id`, altrimenti `${entityType}_${method}:${routePath}`, così le sotto-route non CRUD (ad esempio `task_post:/:id/move`) vengono acquisite automaticamente |

`BaseController.AUDIT_REGISTRY` serve **solo per override ed esclusioni** — non è una lista di ammessi. Una route vi compare per rinominare la propria categoria o entityType, per dichiarare `{ dbModule, table }` (che la rende capace di batch e annullamento), per contrassegnarla come `sensitive` (per sottoporre ad audit le modifiche anonime) oppure per disattivarla con `optOut: true`.

**Elenco delle esclusioni** (percorsi di scrittura ad alto volume che sommergerebbero il registro): `visits` / `visitsessions` / `sessions` / `checkin` in attendance (la valanga di check-in della domenica) e `messages` / `connections` / `devices` in messaging (chat e presenza). Tutto il resto viene registrato.

**Endpoint di massa** (`people/bulk-delete`, `people/bulk-update`, `groupmembers/bulk-add`, `groupmembers/bulk-remove`) sono registrati in `BULK_ROUTES` e producono **una riga di audit per ogni id toccato**, quindi un'importazione di 10.000 persone genera 10.000 righe: questa granularità per entità è esattamente ciò che rende il batch annullabile.

**Modifiche anonime** (`actionWrapperAnon` — donazioni da ospiti, registrazioni di ospiti, invii di moduli) vengono sottoposte ad audit solo per le route del registro contrassegnate come `sensitive`, scritte con `userId="anonymous"` insieme all'IP del client. Le donazioni sono in testa all'elenco; quel percorso ha una storia reale di regressioni.

### Redazione dei segreti e limiti di dimensione

Prima che qualsiasi payload `details` venga memorizzato, `AuditLogHelper.capDetails()` esegue `sanitizeAuditValue()` (`membership/helpers/AuditRedaction.ts`) su di esso:

- **Le chiavi segrete vengono oscurate.** `isSensitiveName()` confronta i nomi dei campi senza distinguere maiuscole e separatori, quindi `api_key`, `apiKey` e `API-KEY` sono lo stesso campo. Qualsiasi nome che contiene una parte sensibile (`password`, `secret`, `token`, `credential`, `privatekey`, `accountnumber`, `cvv`, …), che termina con un codice come `authCode` o `securityCode`, oppure che è esattamente `pin`, `otp` o `auth` viene sostituito con `"[redacted]"`. Se aggiungi un campo che contiene un segreto, dagli un nome che corrisponda a questo controllo, oppure estendi il pattern.
- **Le impostazioni segrete vengono oscurate in base alla chiave.** Una riga delle impostazioni indica il segreto in `keyName` e lo conserva in `value`, quindi `value` viene oscurato quando `keyName` è sensibile.
- **Le rotte dell'account registrano solo gli id.** Le rotte di password, email e MFA escludono la riga automatica e scrivono le proprie righe di sicurezza, così le credenziali non passano mai dal percorso generico.
- **Le righe più vecchie vengono ripulite.** Il job notturno `scrubCredentials()` applica le stesse regole alle righe scritte prima di esse. L'annullamento salta qualsiasi valore `[redacted]` invece di riscriverlo.
- **I valori scalari troppo grandi vengono rimossi.** Qualsiasi URI `data:` o stringa superiore a 4 KB (foto in base64, blob) diventa `"[stripped]"`.
- **Le righe sovradimensionate vengono limitate.** Se il JSON serializzato supera circa 64 KB, l'intero payload viene sostituito con `{ truncated: true }`. Le righe troncate restano visualizzabili, ma **non sono annullabili** (non esiste un'immagine prima/dopo da cui ripristinare).

## Dove Risiedono i Dati

Un'unica tabella `auditLogs`, di proprietà del modulo **membership**, supporta tutti i moduli. Colonne: `id, churchId, userId, category, action, entityType, entityId, details (JSON string), ipAddress, module, batchId, created`. È indicizzata per batch e per entità, e accanto ad essa si trova la tabella `batches`. Come ogni tabella della chiesa, entrambe si trovano nel file SQLite della chiesa stessa (vedi [Database](../api/database.md)). La colonna `module` esiste proprio perché le collisioni di `entityType` tra moduli (`note`, `setting` esistono in più moduli) restino filtrabili, e l'indice per entità è ciò che alimenta sia la cronologia per entità sia la guardia dei conflitti dell'annullamento.

Le scritture tra moduli passano attraverso `RepoManager.getRepos("membership")` dall'interno del wrapper. L'ordine è deliberato: **la scrittura principale viene confermata per prima, l'inserimento di audit per secondo.** In modalità normale un errore nell'inserimento di audit viene ignorato (`console.error`, Sentry lo rileva): l'audit è informativo e non deve mai far fallire la richiesta di un utente. In **modalità batch** invece è rigoroso (vedi sotto).

:::info Perché non trigger, CDC o tabelle per modulo?
- **I trigger del database** non conoscono l'utente che agisce (la connessione non ha `au`) e richiederebbero la manutenzione di set di trigger nel file di ogni chiesa.
- **La change data capture** è un progetto infrastrutturale completo con lo stesso problema di identità dell'attore.
- **Passare `userId` attraverso ogni repository** toccherebbe centinaia di file per trasportare un'informazione che il livello dei controller possiede già.
- **Tabelle di audit per modulo** significherebbero 7 volte il lavoro di collegamento e query di fan-out per qualsiasi domanda trasversale. Una sola tabella nel punto di controllo dei controller è il progetto con meno codice che cattura comunque l'attore.
:::

## Strategia sulle Prestazioni

Il percorso critico è volutamente economico; il costo viene sostenuto solo dove porta un vantaggio.

- **Nessuna lettura prima della scrittura negli aggiornamenti normali.** Un salvataggio normale **non** carica il record precedente. I **valori inviati dopo la modifica** vengono memorizzati in `details.after`; l'interfaccia ricostruisce il passaggio da vecchio a nuovo al momento della *visualizzazione*, confrontandolo con la riga di audit precedente dell'entità. Una query al momento della visualizzazione, costo zero al momento della scrittura. I campi mai modificati dal lancio semplicemente non mostrano un valore "vecchio" — un compromesso accettabile.
- **Le eliminazioni ottengono un'immagine prima.** `DELETE /:id` su una route del registro con `{ dbModule, table }` carica prima la riga in modo generico e la memorizza in `details.before`. Le eliminazioni sono rare e l'immagine precedente ha tutto il valore forense.
- **La modalità batch è l'unica lettura sistematica prima della scrittura**, ed è opzionale — un'operazione di massa o di importazione è già costosa, quindi le N letture dell'istantanea sono il prezzo dell'annullamento.
- **Gli inserimenti di audit sono attesi (await).** `actionWrapper` raccoglie le promise di log e attende con `await Promise.allSettled(...)` prima di restituire la risposta. Questo è l'invariante più importante: su Lambda il container **viene congelato nell'istante in cui la risposta torna**, quindi un inserimento non atteso viene perso in silenzio. "Fire and forget" qui significa *gli errori non fanno fallire la richiesta*, non *non attendere* — un singolo inserimento nel pool membership già attivo richiede circa 1–3 ms.

## Batch e Annullamento

Un **batch** raggruppa un insieme di modifiche in modo che possano essere esaminate e invertite insieme. Esistono due modi per aprirne uno:

- **Esplicito:** `POST /membership/batches { label, source }` restituisce un `batchId`. Il client (B1Transfer, un'interfaccia di importazione di B1Admin) invia poi `X-Batch-Id: <id>` con ogni successivo salvataggio o eliminazione. `POST /membership/batches/:id/complete` chiude il batch e registra `itemCount`.
- **Implicito:** i quattro endpoint di massa aprono, popolano e completano un proprio batch all'interno della stessa richiesta, restituendo il `batchId` nella risposta.

La tabella `batches` (database membership): `id, churchId, userId, label, source, status (open|completed|undone|partial|failed), itemCount, created, completedAt, undoneAt`.

### La modalità batch è rigorosa

Quando è presente `X-Batch-Id`, `actionWrapper` rafforza ogni controllo (`writeBatchAuditRows`):

1. Il batch deve esistere, essere `open` e appartenere a `au.churchId` — altrimenti **403**.
2. La route deve supportare i batch (`{ dbModule, table }` nel registro) — altrimenti **400**.
3. Prima che l'azione venga eseguita, le immagini precedenti di tutti gli id coinvolti vengono caricate con **una sola** query `WHERE id IN (...) AND churchId = ?`. Se la lettura dell'istantanea fallisce, la richiesta fallisce con **500 e l'azione non viene eseguita** — la modalità batch non deve mai produrre in silenzio un registro non annullabile. (In modalità normale, invece, l'operazione è best-effort e gli errori dell'istantanea vengono ignorati.)
4. Dopo che l'azione è riuscita, viene scritta una riga di audit per entità con `batchId`, `details.before` e `details.after`, più un **marcatore di creazione** esplicito per le righe create dal batch.

### Annullamento

`POST /membership/batches/:id/undo` (permesso: il creatore del batch o `Permissions.server.admin`). Rifiuta se il batch non è `completed` o se è più vecchio della **finestra di annullamento di 30 giorni**. `BatchUndoHelper.undo()` poi:

1. Carica le righe di audit del batch e le **raggruppa per `(module, entityType, entityId)`**. Un'entità toccata più volte all'interno dello stesso batch viene invertita **una sola volta**, riportata al suo vero stato precedente al batch — la prima immagine precedente, oppure un'eliminazione se il batch l'ha creata. Per questo l'annullamento non riproduce semplicemente ogni riga: ripristinare uno snapshot intermedio a metà batch sarebbe sbagliato.
2. Per ogni entità, esegue per prima cosa la **guardia dei conflitti**: `auditLog.hasLaterModification()` verifica se esiste una voce di audit *successiva* per la stessa `(module, entityType, entityId)` al di fuori di questo batch. In tal caso l'entità è stata modificata dopo l'importazione: viene **saltata e segnalata**, mai sovrascritta. Questo riutilizza lo stesso registro di audit come rilevatore di modifiche; non servono colonne `modifiedAt` su nessuna tabella.
3. Inverte secondo l'operazione registrata, risolvendo `{ dbModule, table }` dal registro e usando scritture Kysely generiche:
   - **created** → hard-delete della riga.
   - **updated** → riscrive `details.before`.
   - **deleted** → re-inserisce `details.before` (aggiornamento o inserimento se nel frattempo è ricomparsa una riga con quell'id).
4. Ogni inversione viene a sua volta sottoposta ad audit (`action: "<entityType>_undone"`, senza `batchId` — l'annullamento dell'annullamento è fuori ambito).

L'operazione viene scelta dal **marcatore di creazione** esplicito, non deducendola dall'assenza di un'immagine precedente — un'immagine precedente legittimamente vuota o una riga troncata non deve essere confusa con una creazione.

Il payload del risultato è `{ restored, skippedConflicts: [...], failed: [...], status }`; il batch passa a `undone` (esito pulito) o `partial`. **Non esiste una transazione che avvolge l'intero annullamento** — l'annullamento è best-effort riga per riga, la stessa limitazione che Planning Center documenta per i profili uniti.

:::warning Le entità con effetti collaterali richiedono un hook `onUndo`
Invertire la creazione di un `groupMember` deve anche scrivere `groupMemberHistory` ("left"), altrimenti le analisi di abbandono si rompono silenziosamente — un invariante permanente dello spazio di lavoro. Tali entità registrano un callback `onUndo` in `AUDIT_REGISTRY` che restituisce `true` quando ha gestito completamente l'inversione, bypassando il percorso generico. `groupMembers` è il caso canonico (identificato per id di riga nel percorso esplicito ma per `personId` negli endpoint di massa, e tracciato nella cronologia in ogni aggiunta e rimozione).
:::

## Superfici per gli Utenti

Entrambe le interfacce di amministrazione sono **in corso di sviluppo**; ecco l'intento:

| Superficie | Repository | Scopo |
|------------|------------|-------|
| **Pagina Audit Log** | B1Admin (ManageChurch → Audit Log) | Filtra per modulo/categoria/utente/entità e mostra le differenze vecchio→nuovo — per le modifiche confrontando con la voce precedente dell'entità, per le eliminazioni da `details.before`. Alimentata da `GET /membership/auditlogs`, protetta da `Permissions.server.admin`. |
| **Pagina Batch** | B1Admin (stessa area Settings) | Elenca i batch con stato e conteggi, **View Results** (le righe di audit del batch tramite `GET /membership/batches/:id/results`) e un pulsante **Undo** che mostra il rapporto dei conflitti saltati / dei fallimenti. |
| **Batch di importazione** | B1Transfer | Apre un batch, invia `X-Batch-Id` nelle normali chiamate di salvataggio, lo completa alla fine — le importazioni diventano annullabili senza nuovi endpoint di importazione. Il `importKey` legacy resta come marcatore di discendenza solo per le creazioni, ormai superato per l'annullamento. |

## Insidie da Non Regredire in una Modifica Futura

- **Gli inserimenti di audit devono restare attesi.** Un `AuditLogHelper.log(...)` non atteso viene perso con il congelamento di Lambda. Raccogli le promise e usa `await Promise.allSettled` prima di restituire la risposta.
- **Kysely scarta gli `undefined` in `.set()`/`.values()`.** Durante il ripristino, una colonna svuotata sopravviverebbe intatta. `BatchUndoHelper` converte ogni campo assente in un `null` esplicito (`nullify`) — non aggirarlo mai con una scrittura diretta "più veloce".
- **La conservazione deve restare ben oltre la finestra di annullamento.** `AuditLogRepo.deleteOld()` viene eseguito dal timer notturno (conservazione predefinita di 365 giorni); la finestra di annullamento è di 30 giorni. Se la conservazione dovesse avvicinarsi alla finestra, i registri di annullamento verrebbero eliminati sotto i batch ancora aperti.
- **Le righe troncate non sono annullabili.** Un payload `{ truncated: true }` non ha un'immagine prima/dopo; l'annullamento lo segnala come `failed` e non tenta alcuna supposizione.
- **L'ordine è scrittura del modulo, poi audit.** Non spostare mai l'inserimento di audit prima della scrittura reale, e mantieni la modalità rigorosa nei batch e quella informativa in modalità normale.

## Inventario dei File

| Area | File |
|------|------|
| Wrapper / registro | `Api/src/shared/infrastructure/BaseController.ts` (`AUDIT_REGISTRY`, `BULK_ROUTES`, `actionWrapper`, `actionWrapperAnon`, scrittura di snapshot e righe) |
| Motore di annullamento | `Api/src/shared/infrastructure/BatchUndoHelper.ts` |
| Helper di audit | `Api/src/modules/membership/helpers/AuditLogHelper.ts` (`log`, `capDetails`/`sanitizeValue`, `diffFields`, `getClientIp`) |
| Controller | `Api/src/modules/membership/controllers/AuditLogController.ts`, `BatchController.ts` |
| Modelli / repository | `Api/src/modules/membership/models/AuditLog.ts`, `Batch.ts`; `repositories/AuditLogRepo.ts` (`loadFiltered`, `loadForBatch`, `hasLaterModification`, `deleteOld`), `BatchRepo.ts` |
| Interfaccia di amministrazione (in corso) | Pagine Audit Log e Batch di B1Admin; intestazione del batch di importazione in B1Transfer |

## Pagine Correlate

- [Struttura del Modulo](../api/module-structure.md) — come un controller non appartenente al modulo membership raggiunge i repository membership tramite `RepoManager`
- [Giving](./giving.md) — i percorsi di scrittura delle donazioni sottoposti ad audit come `sensitive` anche quando anonimi
- [Endpoint Membership](../api/endpoints/membership.md) — l'interfaccia REST che trasporta `X-Batch-Id` ed espone `/auditlogs` e `/batches`
