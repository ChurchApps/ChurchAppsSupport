---
title: "Endpoint Commons"
description: "Consulta ogni route dell'API Commons dietro WorshipCommons: sfoglia canti e asset, invia lavori per la revisione, presenta segnalazioni e modera la coda."
---

# Endpoint Commons

<div class="article-intro">

Il modulo Commons è il backend di [WorshipCommons](https://worshipcommons.org), una libreria condivisa di canti e altri materiali per il culto. Serve il catalogo pubblico, la libreria salvata e la pagina dell'autore di ogni utente, il flusso di invio e revisione, le segnalazioni sui contenuti pubblicati e gli strumenti di moderazione.

</div>

**Percorso base:** `/commons`

## Autenticazione e accesso {#authentication-and-access}

Commons funziona in modo diverso dagli altri moduli in tre aspetti.

**La libreria non è limitata a una chiesa.** Tutti vedono lo stesso catalogo. I record appartengono all'utente che li ha pubblicati o inviati (l'`id` utente nel token), non al `churchId` del token, quindi qualsiasi token ChurchApps valido identifica il chiamante. Gli ID di Commons sono stringhe di 11 caratteri, non UUID.

**L'accesso anonimo viene deciso per ogni route.** Nelle tabelle di questa pagina:

- **Pubblico** significa che non serve alcun token. Dove una descrizione dice che il token è facoltativo, inviarne uno aggiunge dati per quel chiamante.
- **JWT** significa che è richiesto un utente connesso. Un token mancante o non valido riceve un `401`.

**La moderazione non è un permesso di chiesa.** La colonna Permesso usa questi valori:

| Permesso | Chi lo supera |
|----------|---------------|
| — | Chiunque su una route Pubblico, qualsiasi utente connesso su una route JWT |
| Editore dell'asset | L'editore principale dell'asset o uno dei suoi co-editori. Chiunque altro riceve `404` |
| Mittente o revisore | L'utente che ha creato l'invio, oppure un revisore. Chiunque altro riceve `404` |
| Revisore | Un amministratore del server o un editor musicale. Chiunque altro riceve `401` |
| Server.Admin | Solo un amministratore del server. Un editor musicale riceve `403` con `{ errors: ["Server admin required"] }`, chiunque altro `401` |

- **Amministratore del server** è il permesso `Server.Admin` (vedi [Autenticazione e permessi](./authentication.md#server-admin)), detenuto dalle persone che gestiscono il server: il personale di ChurchApps sull'API ospitata. Non è il ruolo di amministratore di una chiesa, e non esiste un permesso Commons che una chiesa possa concedere. Il controllo legge la lista dei permessi dentro il JWT, quindi il token deve essere un token limitato a una chiesa che contenga `Server.Admin`, come il token usato da B1Admin. Il sito WorshipCommons accede gli utenti a livello utente, e quel token non contiene permessi di chiesa. Con esso un amministratore del server viene trattato come un utente normale, con due eccezioni che cercano il permesso nell'appartenenza: `GET /commons/admin/status` riporta `admin: true`, e `POST /commons/songs/:id/abc` e `POST /commons/submissions/:id/submit` applicano l'esenzione del revisore per i canti chiusi alle modifiche della comunità.
- **Editor musicale** è un utente il cui id o la cui email sono elencati nell'impostazione `COMMONS_MUSIC_EDITORS` del server. Gli editor musicali possono lavorare sulla coda di revisione e registrare il filtro di ascolto, ma un'approvazione che modifica i diritti richiede un amministratore del server: la prima pubblicazione di un nuovo asset, una modifica di `license`, `licenseVersion`, `detail.recordingOwned`, `detail.proAnswer` o `detail.masterLicense`, oppure l'aggiunta di una registrazione demo, di stem, master o di accompagnamento.
- **Revisore** è uno dei due.

Gli errori di validazione tornano come `{ errors: ["message"] }` con stringhe semplici. Molte risposte di "non trovato" e "non consentito" sono un oggetto vuoto con il codice di stato.

## Brani

Percorso base: `/commons/songs`

Viste nel formato dei canti sulle tabelle degli asset, usate dal sito WorshipCommons e dalla ricerca dei canti in B1Admin. `GET /library`, le due route `/:id/library`, `POST /:id/abc` e `POST /` sono adattatori sulle route più recenti di [Asset](#assets) e [Invii](#submissions), mantenuti per i client che le precedono.

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| GET | `/?sundayReady=&confidence=&language=&q=` | Public | — | Elenca i canti pubblicati, dal più popolare. `sundayReady=true` tiene solo i canti pronti per la domenica e prevale su `confidence` (un livello esatto di affidabilità); `language` è un nome esatto di lingua come `English`; `q` è una corrispondenza senza distinzione tra maiuscole e minuscole su titolo, prima riga o autore. Le righe sono compatte: i campi vuoti vengono esclusi, e i file compaiono come indicatori (`hasScore`, `hasSlides`, `hasChords`, `hasCover`, `hasMidi`, `hasDemo`, `hasStems`) e un `packageDir` invece di URL |
| GET | `/lyric-index` | Pubblico | — | I testi di ogni canzone pubblicata per la ricerca lato client: `[{ id, lyrics }]`, senza accordi, direttive ed etichette di sezione. Memorizzato in cache per 5 minuti |
| GET | `/similar?title=&writer=&firstLine=` | Public | — | Controllo dei duplicati prima dell'invio: fino a 5 canti pubblicati il cui titolo o la cui prima riga cantata corrispondono, come `[{ id, title, writer }]`. Un `writer` corrispondente fa salire solo di posizione un risultato. Restituisce `[]` quando `title` e `firstLine` sono entrambi vuoti |
| GET | `/mine` | JWT | — | I canti che il chiamante pubblica (come editore principale o co-editore) in qualsiasi stato, dal più recente, ciascuno con `status` e `fileUrls` |
| GET | `/library` | JWT | — | I canti salvati dal chiamante (solo pubblicati), dal salvato più di recente. Vista in formato canto di `GET /commons/assets/saved` |
| GET | `/:id` | Public | — | Un canto pubblicato: i suoi campi e il testo ChordPro, `fileUrls` (ruolo del file verso URL pubblico), diritti (`rights`, `rightsMatrix`, `ccliReport`, `attribution`), `form`, `publishedKeys`, `contributors` e i campi del filtro di ascolto. 404 quando il canto manca o non è pubblicato |
| GET | `/:id/page` | Public | — | Tutto ciò di cui la pagina del canto ha bisogno in una sola chiamata: `{ song, history, family, similar }`. `song` è il payload di `GET /:id`, `history` la cronologia degli invii approvati, `family` il genitore, i fratelli e i figli collegati tramite `parentSongId`, e `similar` fino a 6 canti nella stessa lingua, ciascuno con una `reason` di una frase. 404 quando non è pubblicato |
| GET | `/:id/chordpro` | Public | — | Scarica un canto pubblicato come file di testo ChordPro (un allegato `.cho` con il nome del titolo). Conta come download, al massimo uno per indirizzo IP al giorno. 404 quando non è pubblicato |
| GET | `/:id/lyrics` | Public | — | Scarica il testo di un canto pubblicato senza accordi come allegato `.txt`. Conta come download allo stesso modo. 404 quando non è pubblicato |
| POST | `/` | JWT | — | Invio di un canto in una sola chiamata (adattatore). Corpo: `{ title, chordPro, certified, writer, year, songKey, bpm, timeSignature, themes, language, scripture, license, proAnswer, recordingOwned, files }`, dove `files` può contenere `demoAudio`, `sheetPdf` e `stemsZip`, ciascuno come `{ name, contentType, base64 }`. `language` ha come default `English` e `license` `WC`. Crea un invio in bozza, memorizza i file e lo invia alla revisione; se questo fallisce la bozza viene scartata. Restituisce `{ id, submissionId, title, status: "pending" }`. 400 quando mancano `title`, `chordPro` o `certified`, oppure la validazione fallisce; 409 e 429 come per `POST /commons/submissions/:id/submit` |
| POST | `/:id/library` | JWT | — | Salva un canto pubblicato nella libreria del chiamante (adattatore per `PUT /commons/assets/:id/saved`). Restituisce `{ inLibrary: true }`. 404 quando l'ID non è un canto pubblicato |
| POST | `/:id/abc` | JWT | — | Propone una trascrizione ABC della melodia di un canto pubblicato. Corpo: `{ abc }` (testo, obbligatorio, al massimo 100.000 caratteri; altrimenti 400). Crea un invio di tipo `additionalFile` che contiene `tune.abc` e lo invia, restituendo `{ id, status: "pending" }` con l'ID dell'invio. 403 quando la licenza del canto lascia tutte le modifiche al suo autore e il chiamante non è né uno dei suoi editori né un revisore; 404 quando l'ID non è un canto pubblicato; 409 e 429 come per `POST /commons/submissions/:id/submit` |
| DELETE | `/:id/library` | JWT | — | Rimuove un canto dalla libreria del chiamante. Restituisce `{ inLibrary: false }`. 404 quando l'ID non è un canto pubblicato |

## Asset {#assets}

Percorso base: `/commons/assets`

Un asset è il record pubblico di un elemento della libreria di qualsiasi tipo; un canto è un asset con campi aggiuntivi. Lo `status` di un asset è `pending` (mai pubblicato), `published`, `unpublished` oppure `removed`.

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| GET | `/?assetType=&tags=&language=&license=&featured=&q=&sort=&page=&pageSize=` | Public | — | Cerca tra gli asset pubblicati. `tags` è separato da virgole e ogni tag deve corrispondere; `q` corrisponde al nome o alla descrizione; `featured=true` tiene gli asset in evidenza; `sort` è `downloads`, `saves` oppure `featured` (predefinito: i più recenti pubblicati per primi); `pageSize` ha come default 50 (massimo 200). Restituisce `{ assets, total, page, pageSize }`. Ogni asset porta `publisherName`, `files` (ciascuno con un `role`) e `fileUrls` (ruolo del file verso URL pubblico) |
| GET | `/saved` | JWT | — | Gli asset salvati dal chiamante (solo pubblicati), dal salvato più di recente, nello stesso formato dei risultati di ricerca |
| GET | `/mine` | JWT | — | Gli asset che il chiamante pubblica (come editore principale o co-editore) in qualsiasi stato, dal più recente, ciascuno con `hasPendingSubmission` |
| GET | `/:id` | Public | — | Ottiene un asset con `version` (il numero di invii approvati), `hasPendingSubmission` e, per un canto, i campi del canto in `detail`. Un token è facoltativo: con un token la risposta aggiunge `mySaved`, e gli editori dell'asset e gli amministratori del server possono leggerlo anche quando è `pending` o `unpublished` (tutti gli altri ricevono 404). Un asset `removed` restituisce 410 con `{ removedReason }` |
| GET | `/:id/history` | Public | — | La cronologia degli invii approvati dell'asset, dal più vecchio: `[{ submissionId, submittedBy, submittedByName, submittedAt, approvedAt, note, filesChanged, fieldsChanged }]`. 404 quando l'asset non esiste o è ancora `pending` |
| GET | `/:id/editable` | JWT | — | Lo stato da cui iniziare una modifica, nella forma del `payload` di un invio: `{ name, description, tags, language, license, detail }`. 404 per un asset `pending` o `removed`; un asset `unpublished` viene restituito solo ai suoi editori e ai revisori |
| POST | `/:id/download` | Public | — | Conta un download (al massimo uno per indirizzo IP al giorno) e restituisce `{ url, downloadCount }`, dove `url` è l'URL pubblico del file `content` dell'asset. Un asset senza file `content` restituisce solo `{ downloadCount }`. 404 quando non è pubblicato |
| POST | `/:id/files/:name/download` | Public | — | Conta un download nello stesso modo e restituisce `{ url, downloadCount }` per un file attivo. `:name` è il nome del file memorizzato (codifica in URL eventuali barre) oppure solo il suo nome base. 404 quando l'asset non è pubblicato o non ha quel file |
| POST | `/:id/unpublish` | JWT | Asset publisher | Nasconde un asset del chiamante: `published` diventa `unpublished`, con file e cronologia conservati. Restituisce `{ status: "unpublished" }`. 404 quando l'asset manca o il chiamante non è uno dei suoi editori; 400 quando non è `published` |
| POST | `/:id/republish` | JWT | Asset publisher | Rimette online un asset del chiamante: `unpublished` diventa `published`. Restituisce `{ status: "published" }`. 404 e 400 come per unpublish |
| PUT | `/:id/saved` | JWT | — | Salva o rimuove dal salvato un asset pubblicato per il chiamante. Corpo: `{ saved }` (booleano). Restituisce `{ saved }`. 404 quando non è pubblicato |

## Autori

Percorso base: `/commons/authors`

Un autore è la pagina pubblica di un autore di testi e musica. Un utente può modificare quella collegata al proprio account.

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| GET | `/mine` | JWT | — | La pagina dell'autore collegata al chiamante: `{ id, name, bio, portraitUrl, links, supportLinks }`. Restituisce `{}` quando il chiamante non ne ha una |
| GET | `/by-name?name=` | Pubblico | — | La pagina dell'autore con quel nome esatto, nella stessa forma di `/mine`. Restituisce `{}` se non esiste |
| GET | `/:id` | Public | — | Una pagina di autore più `songs`, i canti pubblicati dell'autore come `[{ id, title, year, language, license }]`. 404 quando l'autore non esiste |
| PUT | `/mine` | JWT | — | Sostituisce `bio` e `links` del chiamante. Corpo: `{ bio, links, supportLinks }`; `bio` è al massimo di 2.000 caratteri, e `links` e `supportLinks` sono elenchi di fino a 5 voci `{ label, url }` con URL `http` o `https`. Ometta `supportLinks` per conservare quelli salvati. Restituisce la pagina salvata. 400 per un errore di validazione; 404 quando al chiamante non è collegata alcuna pagina di autore |

## Invii {#submissions}

Percorso base: `/commons/submissions`

Un invio è una proposta riferita a un asset: un nuovo asset, oppure una modifica a uno pubblicato, fatta dal suo editore o da chiunque altro. Il suo `type` è `new`, `translation`, `arrangement`, `correction`, `additionalFile`, `recording` oppure `removal`, preso da `payload.type` o dedotto. Il ciclo di vita implementato dal codice:

1. **Bozza.** `POST /` crea l'invio come `draft`. Per un nuovo asset crea anche l'asset come `pending`, con il chiamante come editore. `PUT /:id` modifica la bozza.
2. **Carica i file.** Ogni file deve avere il nome convenzionale per il suo ruolo nel tipo di asset, come `demoAudio.mp3` o `tune.abc`. Chiami `POST /:id/postUrl` con il nome. Quando il server usa lo storage S3, la risposta è un form post firmato: invii i suoi `fields` e il file al suo `url`, poi registri il file con `POST /:id/files` (`name`, `sizeBytes`, `contentHash`). Quando il server memorizza i file su disco, la risposta punta a `POST /:id/upload/:name` con `authRequired: true`: invii lì lo stesso form multipart con il bearer token, e l'API memorizza e registra il file in un solo passaggio. Un file fino a 1 MB può saltare entrambi i passaggi e andare in linea come `base64` in `POST /:id/files`. I caricamenti restano privati fino all'approvazione.
3. **Invio.** `POST /:id/submit` valida il payload e i file rispetto al tipo di asset e porta l'invio in `pending`. Solo un invio per asset può essere in attesa, un utente può averne 5 in attesa contemporaneamente, e un utente può inviare 20 invii che creano un nuovo asset (`new`, `translation`, `arrangement`) in totale, salvo che il server imposti un limite diverso per quell'utente.
4. **Revisione.** Un revisore approva, chiede modifiche o rifiuta (vedi [Amministrazione (moderazione)](#admin-moderation)). L'approvazione imposta `approved`, rende live i campi e i file proposti e pubblica l'asset; un `removal` approvato invece lo nasconde, e una modifica a un asset non pubblicato lo lascia non pubblicato. Chiedere modifiche riporta l'invio in `draft` con la nota del revisore in `reviewNote`, con i file conservati, da modificare e inviare di nuovo. Il rifiuto imposta `rejected` ed elimina i file proposti, insieme all'asset se non era mai stato pubblicato.
5. **Ritiro.** `POST /:id/withdraw` riporta un invio in attesa a `draft`, e `DELETE /:id` scarta una bozza. Lo stato `withdrawn` è impostato solo dal sistema, sugli invii aperti di un asset rimosso.

Il mittente riceve un'email quando un invio viene ricevuto, approvato, rispedito per modifiche o rifiutato. Un'attività notturna elimina le bozze create più di 14 giorni fa.

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| GET | `/mine?status=` | JWT | — | Gli invii del chiamante, dal più recente, filtrati facoltativamente per `status`. Ogni riga aggiunge `assetType`, `assetName` e `assetStatus` dell'asset, oltre a `isNewAsset` e `isThirdParty` (il chiamante non è uno degli editori dell'asset) |
| GET | `/licenses` | JWT | — | Gli ID di licenza concessi al chiamante oltre all'elenco standard del tipo di asset, come array di stringhe (`[]` quando il chiamante non ha concessioni) |
| GET | `/:id` | JWT | Submitter or reviewer | Ottiene un invio in qualsiasi stato, con `submittedByName`, `assetType`, `assetName` e `assetStatus` dell'asset, `isNewAsset`, `isThirdParty`, `files` (i file proposti, ciascuno con un `url` firmato valido per 2 ore a meno che proponga una rimozione) e `live` (l'asset attuale con i suoi `files`, `fileUrls` e `payload` modificabile). 404 quando non esiste o appartiene a qualcun altro |
| GET | `/:id/preview?token=` | Public | — | Lo stesso payload di `GET /:id`, per l'anteprima del prodotto incorporata nella schermata di revisione, che non invia alcuna sessione. Richiede il `token` firmato dal `previewUrl` restituito da `GET /commons/admin/submissions/:id` (valido per 2 ore); 404 senza un token valido |
| POST | `/` | JWT | — | Avvia una bozza. Corpo: `{ assetType, payload, note }` per un nuovo asset, oppure `{ assetId, payload, note }` per proporre una modifica a uno esistente. `payload` è `{ name, description, tags, language, license, type, detail }`, dove `detail` contiene i campi propri del tipo di asset. Restituisce `{ submissionId, assetId, status: "draft" }`. 400 quando non viene inviato né un `assetId` né un `assetType` noto; 404 quando l'asset manca o è stato rimosso |
| PUT | `/:id` | JWT | Submitter or reviewer | Aggiorna una bozza. Corpo: `{ payload, note }`; un `payload` inviato sostituisce per intero quello memorizzato. Restituisce 204. 400 quando l'invio non è una `draft` |
| POST | `/:id/postUrl` | JWT | Submitter or reviewer | Ottiene le istruzioni di caricamento per un file di una bozza. Corpo: `{ name, contentType }`; `name` deve essere un nome di file accettato dal tipo di asset (altrimenti 400). Restituisce `{ url, fields, method: "POST" }`: con lo storage S3 un form post firmato che scade dopo 1 ora e ha come limite la dimensione massima di quel file; con lo storage su disco l'URL `upload/:name` e `authRequired: true`. 400 quando l'invio non è una `draft` |
| POST | `/:id/upload/:name` | JWT | Submitter or reviewer | Carica un file di una bozza tramite l'API: dati di form multipart con un solo campo `file`, fino a 50 MB (413 oltre). Memorizza il file come in attesa e lo registra, restituendo il record del file. 400 quando `file` manca o è vuoto, `:name` non è accettato per il tipo di asset, o l'invio non è una `draft` |
| POST | `/:id/files` | JWT | Submitter or reviewer | Registra un file proposto su una bozza. Corpo: `{ name, sizeBytes, contentHash }` dopo un caricamento firmato, `{ name, action: "remove" }` per proporre la rimozione di un file attivo, oppure `{ name, contentType, base64 }` per caricare in linea (limite di 1 MB). L'`action` memorizzata è `replace` quando esiste un file attivo con quel nome, altrimenti `add`. Restituisce il record del file `{ id, assetId, submissionId, name, action, sizeBytes, contentHash, uploadedBy }`. 400 per un nome che il tipo di asset non accetta, per la rimozione di un file non attivo, o per un invio che non è una `draft` |
| POST | `/:id/submit` | JWT | Submitter or reviewer | Invia una bozza alla revisione: `draft` diventa `pending`. Restituisce `{ status: "pending" }`. 400 con ogni problema di validazione elencato in `errors` (campi obbligatori, licenza, attestazioni, regole sui file, un file registrato che non è mai stato caricato); 409 quando un file identico è già pubblicato sotto un altro asset, oppure quando un altro invio per lo stesso asset è in attesa; 429 quando il mittente ha già 5 invii in attesa o ha raggiunto il limite di nuovi asset |
| POST | `/:id/withdraw` | JWT | Submitter or reviewer | Riporta un invio in attesa a `draft` così da poterlo modificare o eliminare. Restituisce `{ status: "draft" }`. 400 quando non è `pending` |
| DELETE | `/:id/files/:name` | JWT | Submitter or reviewer | Rimuove un file proposto da una bozza, sia il record sia il caricamento in attesa. Restituisce 204. 400 quando l'invio non è una `draft` |
| DELETE | `/:id` | JWT | Submitter or reviewer | Elimina una bozza e i suoi file proposti. Se l'asset non è mai stato pubblicato e non ha altri invii aperti, viene eliminato anche l'asset. Restituisce 204. 400 quando l'invio non è una `draft` |

## Segnalazioni

Percorso base: `/commons/reports`

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| POST | `/` | Public | — | Invia una segnalazione su un contenuto della libreria. Un token è facoltativo. Corpo: `{ contentText, details, reason, assetId, name, email, signature, reporterRole }`. `contentText` (ciò che viene segnalato) e `details` sono obbligatori; `reason` è `copyright` (il valore predefinito), `ai`, `policy`, `quality` oppure `other`; una segnalazione per violazione del copyright richiede anche `name`, `email`, `signature` e `reporterRole`. Un chiamante connesso che invia `reporterRole: "writer"` presenta invece una richiesta di autore: sono obbligatori solo `assetId` e `details`, e `reason` è `copyright` a meno che venga inviato `other`. Restituisce `{ id }` e invia una email di conferma all'indirizzo della segnalazione. 400 quando manca un campo obbligatorio; 429 dopo 3 segnalazioni in un'ora da un indirizzo IP o da un'email (non applicato quando l'API gira nel suo ambiente `dev`) |

Gli amministratori del server elencano, prendono in carico e risolvono le segnalazioni con le route di amministrazione qui sotto.

## Amministrazione (moderazione) {#admin-moderation}

Percorso base: `/commons/admin`

L'API di moderazione dietro la scheda Commons della pagina Amministrazione del server di B1Admin. Le righe sono raggruppate come quella schermata: la coda di revisione, le segnalazioni, gli asset, poi la manutenzione. Vedi [Autenticazione e accesso](#authentication-and-access) per il significato di Reviewer e Server.Admin e per il motivo per cui alcune route qui sono Pubblico.

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| GET | `/status` | Public | — | Indica a un client quali strumenti di moderazione mostrare senza provocare un 401. Restituisce `{ admin: false, musicEditor: false }` ai chiamanti anonimi e agli utenti normali, e `{ admin, musicEditor, pendingCount }` a un amministratore del server o a un editor musicale |
| GET | `/types` | Public | — | Il registro dei tipi di asset: `[{ key, label, product, productLabel, hasPreview }]` |
| GET | `/submissions?status=&product=&assetType=&page=` | JWT | Reviewer | La coda di revisione di tutti i tipi di asset: gli invii in `status` (predefinito `pending`), con il punteggio di selezione più alto per primo e poi i più vecchi, 100 per pagina. Filtra per `product` o `assetType`. Le righe omettono `payload` e aggiungono `typeLabel`, `productLabel`, `submittedByName`, `publisherName`, `submitterStats` (`{ total, approved }`), `isNewAsset`, `isThirdParty`, `filesChanged`, `qualityDetail`, `rightsFlag`, `possibleDuplicate` e, per i canti, un riepilogo `song` |
| GET | `/submissions/:id` | JWT | Reviewer | Dettaglio di revisione di un invio: l'invio con i suoi `files` proposti (URL firmati), l'asset `live` (`files`, `fileUrls`, `payload`, `contributors`), `diff` (`{ fields, files }` rispetto alla versione attiva), `qualityDetail`, `submitterStats`, i `detailFields` e le `attestations` del tipo di asset, e un `previewUrl` quando il tipo ha un'anteprima del prodotto. 404 quando l'invio o il suo asset mancano |
| POST | `/submissions/:id/approve` | JWT | Reviewer | Approva un invio in attesa e lo pubblica. Corpo facoltativo: `{ note, declineFiles }`, dove `declineFiles` è `[{ name, reason }]` e indica i file proposti da escludere. Restituisce `{ status: "approved", assetId, declined }`. 400 quando l'invio non è `pending`, l'asset è stato rimosso o `declineFiles` non è valido; 403 quando un editor musicale approva una modifica dei diritti |
| POST | `/submissions/:id/request-changes` | JWT | Reviewer | Riporta un invio in attesa a `draft` con una nota per il mittente. Corpo: `{ note }` (obbligatoria; vengono conservati i primi 500 caratteri). Non viene pubblicato né scartato nulla. Restituisce `{ status: "draft" }`. 400 senza nota; 404 per un invio sconosciuto; 409 quando non è `pending` |
| POST | `/submissions/:id/reject` | JWT | Reviewer | Rifiuta un invio in attesa. Corpo: `{ reason, note }`, entrambi obbligatori; `reason` è `quality`, `duplicate`, `licensing`, `ccli`, `ai`, `offtopic`, `incomplete` oppure `other`. Elimina i file proposti e, quando non è mai stato pubblicato nulla, anche l'asset. Restituisce `{ status: "rejected" }`. 400 quando un campo manca o l'invio non è `pending` |
| GET | `/pending-files/:submissionId/:name?exp=&sig=` | Public | — | Serve un caricamento in attesa ai player di revisione e ai tag immagine, che non inviano alcun token. Funziona solo con i valori `exp` e `sig` di un URL firmato del file (emesso quando il server memorizza i file su disco, valido per 2 ore) e mentre l'invio è `draft` o `pending`; altrimenti 404 |
| GET | `/reports?status=&reason=` | JWT | Server.Admin | Elenca le segnalazioni, dalla più vecchia, filtrate facoltativamente per `status` (`open`, `reviewing`, `resolved`) e `reason`. Ogni riga aggiunge `assetName` e `assetStatus` dell'asset collegato |
| POST | `/reports/:id/claim` | JWT | Server.Admin | Prende in carico una segnalazione aperta: `open` diventa `reviewing`, con il chiamante come `reviewedBy`. Restituisce `{ status: "reviewing" }`. 400 quando la segnalazione non è `open` |
| POST | `/reports/:id/resolve` | JWT | Server.Admin | Risolve una segnalazione. Corpo: `{ resolution, action, note }`; `resolution` è `upheld`, `dismissed` oppure `duplicate`, e `action` è `none` (predefinito), `unpublish` o `remove`, applicato all'asset collegato. Invia un'email al segnalante e agli editori dell'asset quando l'asset viene ritirato. Restituisce `{ status: "resolved" }`. 400 per un valore sconosciuto, una segnalazione già risolta o un'azione su una segnalazione senza asset collegato |
| GET | `/assets?q=&status=&assetType=&page=` | JWT | Server.Admin | Sfoglia gli asset in qualsiasi stato, dal più recentemente modificato, 100 per pagina. `q` corrisponde a parte del nome o a un ID asset esatto. Ogni riga aggiunge `publishers` (`[{ id, name }]`), `publisherName` e `typeLabel` |
| POST | `/assets/:id/publishers` | JWT | Server.Admin | Sostituisce gli editori di un asset. Corpo: `{ userIds }`, un elenco di fino a 20 ID utente; il primo diventa l'editore principale e gli altri co-editori. Restituisce `{ publishers: [{ id, name }] }`. 400 per un elenco non valido |
| POST | `/assets/:id/unpublish` | JWT | Server.Admin | Nasconde un asset pubblicato: `published` diventa `unpublished` con il motivo `policy`, con file e cronologia conservati. Restituisce `{ status: "unpublished" }`. 400 quando non è `published` |
| POST | `/assets/:id/republish` | JWT | Server.Admin | Rimette online un asset non pubblicato: `unpublished` diventa `published`. Restituisce `{ status: "published" }`. 400 quando non è `unpublished` |
| POST | `/assets/:id/remove` | JWT | Server.Admin | Ritira in modo definitivo un asset. Corpo: `{ reason }`, `copyright` oppure `policy`. Elimina i suoi file, contrassegna i suoi invii aperti come `withdrawn` e imposta lo stato su `removed`; l'ID viene conservato, quindi `GET /commons/assets/:id` risponde 410 con il motivo. Restituisce `{ status: "removed" }`. 400 per qualsiasi altro motivo o per un asset già rimosso |
| POST | `/assets/:id/feature` | JWT | Server.Admin | Attiva o disattiva il flag `featured` dell'asset. Restituisce `{ featured }` con il nuovo valore |
| GET | `/authors?q=` | JWT | Server.Admin | Cerca autori per nome: `[{ id, name, userId, userName }]`, dove `userId` è l'account collegato oppure null. `q` richiede almeno 2 caratteri, altrimenti `[]` |
| POST | `/authors/link` | JWT | Server.Admin | Collega un account a un autore perché quella persona possa modificare la pagina dell'autore, oppure scollegalo. Corpo: `{ name, userId }`, con `userId: null` per scollegare. Restituisce `{ id, name, userId, userName }`. `400` per un nome mancante o un id non valido, `404` quando l'autore o l'account non viene trovato, `409` quando il collegamento è in conflitto con uno esistente |
| POST | `/songs/:id/listen` | JWT | Reviewer | Registra il filtro di ascolto per un canto. Corpo: `{ keys }`, un elenco di fino a 12 nomi di tonalità come `G`, `Bb` o `F#m`. Il canto diventa `sunday-ready` quando le tonalità coprono ogni tonalità pubblicata e il canto offre spartito, accordi e diapositive; un elenco vuoto cancella il record e ripristina il livello calcolato. Restituisce il dettaglio del canto. 400 per un elenco non valido; 404 quando il canto manca o è stato rimosso |
| POST | `/sync-audio` | JWT | Server.Admin | Manutenzione, senza corpo. Per ogni canto pubblicato che ha già un'uscita audio registrata, elenca la cartella `output/audio` del canto nello storage e registra ogni file `.zip` o `.m4a` che vi trova e che non ha ancora un record. Restituisce `{ scanned, added }` |
| POST | `/sync-output` | JWT | Server.Admin | Per il job di pubblicazione della pipeline dei contenuti, dopo che ha caricato i file generati di un canto. Corpo: `{ ids }`, da 1 a 20 ID di canto (altrimenti 400). Per ogni canto registra i file generati trovati nella cartella `output/` del pacchetto, elimina i record dei file generati che non esistono più, e riempie `scoreSource`, `confidence`, `singTimeSeconds` e un `bpm` o `songKey` vuoti a partire da essi. Restituisce una mappa da ID canto a `{ added, removed }`, oppure `null` per un canto senza pacchetto da leggere. La prima volta che vengono registrati i file generati di un canto, il mittente riceve l'email di approvazione che l'approvazione aveva trattenuto |
| POST | `/score-missing` | JWT | Server.Admin | Manutenzione, senza corpo. Esegue il valutatore di qualità basato su LLM su fino a 8 canti che non hanno un punteggio di qualità, o che hanno solo un punteggio euristico di completezza, e salva il risultato come punteggio di selezione riservato ai revisori. Restituisce `{ scored, remaining }`; `remaining` è 1 finché altri canti sono in attesa, quindi ripeta la chiamata finché non è 0. 503 quando il server non ha una chiave API LLM configurata |

Le tre route di manutenzione riparano o completano dati e non fanno parte della normale moderazione. Le può eseguire solo un amministratore del server, e un editor musicale riceve `403`. Nell'API nulla chiama `sync-audio` o `score-missing` secondo una pianificazione; entrambe sono sicure da ripetere. `sync-output` viene eseguito anche senza una chiamata: un timer applica la stessa sincronizzazione ogni 30 minuti ai canti pubblicati approvati negli ultimi 7 giorni.

## Pagine Correlate

- [Contenuti Commons](../../architecture/commons.md) — Il modello dei dati degli asset, il ciclo di vita degli invii e dove vive la moderazione
- [Endpoint Reference](./index.md) — URL di base, convenzioni delle richieste e indice dei moduli
- [Autenticazione e permessi](./authentication.md) — Flusso di accesso, JWT e modello dei permessi
- [Panoramica di WorshipCommons](../../../worship-commons/index.md) — Come appare la libreria alle chiese e agli autori
