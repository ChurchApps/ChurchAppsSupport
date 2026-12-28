---
title: "Endpoint dei contenuti"
description: "Riferimento degli endpoint dell'API Content di ChurchApps: pagine del sito web, articoli del blog, predicazioni, eventi, registrazioni, prenotazione di sale e risorse, file, archiviazione, ricerche bibliche e canti."
---

# Endpoint dei contenuti

<div class="article-intro">

Il modulo Contenuti gestisce pagine del sito web, sezioni, elementi, blocchi, articoli del blog, reindirizzamenti, predicazioni, playlist, servizi di streaming, eventi, RSVP, registrazioni agli eventi e relativi pagamenti, prenotazioni di sale e risorse con il relativo flusso di approvazione, calendari curati, file, provider di archiviazione propria, gallerie, traduzioni bibliche e ricerche di versetti, canti, arrangiamenti, stili globali, foto stock e impostazioni. È il modulo più grande dell'API e alimenta il CMS, le funzioni multimediali e di streaming, il calendario e le registrazioni agli eventi, la pianificazione del culto e le funzioni bibliche in tutte le applicazioni di ChurchApps.

</div>

**Percorso base:** `/content`

## Pagine

Percorso base: `/content/pages`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/:churchId/tree?url=&id=` | Public | — | Carica l'albero completo della pagina (sezioni, elementi, blocchi) tramite URL o ID. Rimuove gli ID interni quando viene richiesta tramite URL. Le richieste basate su URL applicano `pages.visibility`: una pagina con restrizioni restituisce `{ restricted: true, visibility }` a meno che il JWT (facoltativo) soddisfi la restrizione |
| GET | `/public/:churchId` | Public | — | Elenca le pagine pubbliche (`url`, `title`, `metaDescription`); solo quelle con `visibility = everyone` |
| GET | `/:id` | JWT | — | Ottiene una pagina tramite ID |
| GET | `/` | JWT | — | Elenca tutte le pagine della chiesa |
| POST | `/duplicate/:id` | JWT | Content.Edit | Duplica una pagina con tutte le sezioni e gli elementi |
| POST | `/temp/ai` | JWT | Content.Edit | Salva una pagina generata dall'IA (pagina, sezioni ed elementi in un'unica chiamata) |
| POST | `/importTree` | JWT | Content.Edit | Crea una pagina da un albero annidato (`title`, `url`, `sections[].elements[]…`). Inserisce sempre sotto la chiesa del chiamante; gli ID nel corpo vengono ignorati. Le righe devono includere i figli `column`. Massimo 30 sezioni / 500 elementi |
| POST | `/` | JWT | Content.Edit | Crea o aggiorna pagine (in batch) |
| POST | `/:id/publish` | JWT | Content.Edit | Pubblica una pagina: salva uno snapshot delle sue sezioni ed elementi attuali. Le richieste pubbliche dell'albero restituiscono poi quello snapshot, mentre gli editor continuano a vedere la copia di lavoro. Restituisce `{ publishedAt }`. `404` se la pagina non esiste |
| POST | `/:id/discard` | JWT | Content.Edit | Scarta le modifiche non pubblicate: sostituisce le sezioni e gli elementi di lavoro della pagina con lo snapshot pubblicato. Restituisce `{ success: true }`. `400` se la pagina non ha una versione pubblicata |
| DELETE | `/:id` | JWT | Content.Edit | Elimina una pagina |
| DELETE | `/:id/published` | JWT | Content.Edit | Rimuove lo snapshot pubblicato di una pagina (cancella `publishedAt`), così le richieste pubbliche dell'albero restituiscono di nuovo la copia di lavoro |

### Esempio: caricare l'albero della pagina

```
GET /content/pages/abc-church-id/tree?url=/about
```

```json
{
  "name": "About",
  "url": "/about",
  "sections": [
    {
      "background": "#FFFFFF",
      "textColor": "dark",
      "elements": [
        { "elementType": "textWithPhoto", "answers": { "text": "Welcome" } }
      ]
    }
  ]
}
```

## Sezioni

Percorso base: `/content/sections`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/:id` | JWT | — | Ottiene una sezione tramite ID |
| POST | `/duplicate/:id?convertToBlock=` | JWT | Content.Edit | Duplica una sezione o la converte in un blocco riutilizzabile |
| POST | `/` | JWT | Content.Edit | Crea o aggiorna sezioni (in batch). Aggiorna automaticamente l'ordine di visualizzazione |
| POST | `/tree` | JWT | Content.Edit | Crea una sezione con il suo intero albero annidato di elementi in un'unica chiamata. Corpo: `{ section }`, dove `section` contiene un `pageId` o un `blockId` e gli `elements[]` annidati. Inserisce sempre nuove righe sotto la chiesa del chiamante; gli ID nel corpo vengono ignorati. Restituisce la sezione salvata e aggiorna automaticamente l'ordine di visualizzazione. `400` con `errors[]` quando mancano sia `pageId` sia `blockId`, quando un valore `answersJSON`, `stylesJSON` o `animationsJSON` non è JSON valido, oppure quando le risposte di un elemento non superano la validazione |
| DELETE | `/:id` | JWT | Content.Edit | Elimina una sezione (aggiorna automaticamente l'ordine di visualizzazione) |

## Elementi

Percorso base: `/content/elements`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/:id` | JWT | — | Ottiene un elemento tramite ID |
| POST | `/duplicate/:id` | JWT | Content.Edit | Duplica un elemento con tutti i figli |
| POST | `/` | JWT | Content.Edit | Crea o aggiorna elementi (in batch). Gestisce automaticamente le colonne delle righe e le diapositive dei carousel |
| DELETE | `/:id` | JWT | Content.Edit | Elimina un elemento |

## Blocchi

Percorso base: `/content/blocks`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/:id` | JWT | — | Ottiene un blocco tramite ID |
| GET | `/` | JWT | — | Elenca tutti i blocchi |
| GET | `/:churchId/tree/:id` | Public | — | Carica l'albero completo del blocco con sezioni ed elementi |
| GET | `/blockType/:blockType` | JWT | — | Carica i blocchi per tipo (ad es. footerBlock, elementBlock) |
| GET | `/public/footer/:churchId` | Public | — | Carica l'albero del blocco footer di una chiesa |
| POST | `/` | JWT | Content.Edit | Crea o aggiorna blocchi |
| DELETE | `/:id` | JWT | Content.Edit | Elimina un blocco |

## Link

Percorso base: `/content/links`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/:id` | JWT | — (People.View for person links) | Ottiene un link tramite ID. Un link della categoria `personLink` (un link sul record di una persona) restituisce `401` senza People.View |
| GET | `/` | JWT | — (People.View for person links) | Elenca tutti i link. Filtro facoltativo `?category=`. I link alle persone sono esclusi a meno che non venga richiesto `?category=personLink&linkData=` (l'id della persona), che richiede People.View |
| GET | `/church/:churchId/filtered?category=` | JWT | — | Carica i link filtrati per visibilità (everyone, visitors, members, staff, groups) |
| GET | `/church/:churchId?category=` | Public | — | Carica i link di una chiesa per categoria (pubblico) |
| POST | `/` | JWT | Content.Edit (People.Edit for person links) | Crea o aggiorna link (in batch). Ordina automaticamente per categoria. Un batch di link `personLink` richiede invece People.Edit, e ogni link deve includere `linkData` (l'id della persona). I link alle persone non possono essere mescolati con altri link nello stesso batch, e un link esistente non può essere spostato dentro o fuori dalla categoria `personLink` (`401`) |
| DELETE | `/:id` | JWT | Content.Edit (People.Edit for person links) | Elimina un link |

## Stili globali

Percorso base: `/content/globalStyles`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/church/:churchId` | Public | — | Carica gli stili globali di una chiesa (restituisce i valori predefiniti se non ne sono impostati) |
| GET | `/:id` | JWT | — | Ottiene un record di stili globali tramite ID |
| GET | `/` | JWT | — | Carica gli stili globali della chiesa autenticata |
| POST | `/` | JWT | Content.Edit | Crea o aggiorna stili globali |
| DELETE | `/:id` | JWT | Content.Edit | Elimina stili globali |

## Cronologia delle pagine

Percorso base: `/content/pageHistory`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/page/:pageId` | JWT | Content.Edit | Elenca le voci di cronologia di una pagina |
| GET | `/block/:blockId` | JWT | Content.Edit | Elenca le voci di cronologia di un blocco |
| GET | `/:id` | JWT | Content.Edit | Ottiene una voce di cronologia tramite ID |
| POST | `/` | JWT | Content.Edit | Salva uno snapshot di pagina/blocco. Periodicamente elimina le voci più vecchie di 30 giorni |
| POST | `/restore/:id` | JWT | Content.Edit | Ripristina una pagina/blocco da uno snapshot della cronologia (elimina il contenuto attuale e lo ricrea dallo snapshot) |
| POST | `/restoreSnapshot` | JWT | Content.Edit | Ripristina da un oggetto snapshot incluso. Corpo: `{ pageId, blockId, snapshot }` |

## Articoli (Blog)

Percorso base: `/content/posts`

Gli articoli del blog sono righe autonome: `title`, `slug` (univoco per chiesa), `excerpt`, `content` (corpo in markdown), `authorId`, `photoUrl`, `publishDate`, `category` e `tags`. `category` viene ripulito dagli spazi quando un articolo viene salvato. Un articolo è pubblicato una volta impostato `publishDate` con una data passata. Gli endpoint di lettura arricchiscono ogni articolo con `authorName`, ricavato da `authorId`. Vedi [Architettura del website builder](../../architecture/website-builder.md#blog).

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/public/:churchId?category=&tag=&page=&pageSize=` | Pubblico | — | Elenca gli articoli pubblicati, con paginazione (massimo 50 per pagina). Ripeti `category` (`?category=A&category=B`, fino a 50) per restituire gli articoli in una qualsiasi delle categorie elencate; la corrispondenza ignora gli spazi iniziali e finali |
| GET | `/public/:churchId/categories` | Pubblico | — | Categorie distinte tra gli articoli pubblicati, ripulite dagli spazi e in ordine alfabetico |
| GET | `/public/:churchId/slug/:slug` | Public | — | Ottiene un articolo pubblicato tramite slug |
| GET | `/rss/:churchId?siteUrl=` | Public | — | Feed RSS 2.0 degli articoli pubblicati (i link sono costruiti come `{siteUrl}/blog/{slug}`) |
| GET | `/:id` | JWT | — | Ottiene un articolo tramite ID. Restituisce `null` per un articolo in bozza o programmato, a meno che il chiamante non abbia Content.Edit |
| GET | `/` | JWT | — | Elenca tutti gli articoli della chiesa. I chiamanti senza Content.Edit ottengono solo gli articoli pubblicati che possono leggere |
| POST | `/` | JWT | Content.Edit | Crea o aggiorna articoli (in batch) |
| DELETE | `/:id` | JWT | Content.Edit | Elimina un articolo |

## Reindirizzamenti

Percorso base: `/content/redirects`

Reindirizzamenti di URL per chiesa (`fromPath` → `toPath`), limitati a 200 per chiesa. I percorsi sono normalizzati (in minuscolo, con barra iniziale, senza barra finale) e `fromPath` è univoco per chiesa. B1App li risolve quando si verificherebbe un 404 e restituisce un HTTP 308.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/public/:churchId?path=` | Public | — | Risolve un percorso (oppure elenca tutti i reindirizzamenti se `path` è omesso) |
| GET | `/:id` | JWT | — | Ottiene un reindirizzamento tramite ID |
| GET | `/` | JWT | — | Elenca tutti i reindirizzamenti della chiesa |
| POST | `/` | JWT | Content.Edit | Crea o aggiorna reindirizzamenti. Rifiuta `fromPath = toPath` e applica il limite di 200 righe |
| DELETE | `/:id` | JWT | Content.Edit | Elimina un reindirizzamento |

## Predicazioni

Percorso base: `/content/sermons`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/public/freeshowSample` | JWT | — | Ottiene un esempio di struttura di playlist FreeShow |
| GET | `/public/tvWrapper/:churchId` | JWT | — | Ottiene il wrapper dell'app TV con le sorgenti predicazione, lezione e FreeShow |
| GET | `/public/tvFeed/:churchId/:sermonId` | Public | — | Ottiene una singola predicazione come playlist per il feed TV |
| GET | `/public/tvFeed/:churchId` | Public | — | Ottiene tutte le playlist/predicazioni pubbliche come feed TV |
| GET | `/public/:churchId` | Public | — | Elenca tutte le predicazioni pubbliche di una chiesa |
| GET | `/public/download/:churchId/:sermonId` | Public | — | Reindirizzamento `302` al file multimediale di una predicazione pubblicata: il suo `audioUrl`, oppure il suo `videoUrl` quando punta direttamente a un file `.mp3`, `.m4a` o `.mp4`. Un file caricato nei file delle predicazioni della chiesa sull'archiviazione S3 della piattaforma riceve un link firmato di breve durata che scarica il file con il titolo della predicazione. `404` quando la predicazione manca, non è ancora pubblicata o non ha un URL multimediale diretto |
| GET | `/rss/:churchId?siteUrl=` | Public | — | Feed podcast RSS 2.0 (`application/rss+xml`, con tag iTunes) delle predicazioni pubblicate della chiesa che hanno un file multimediale diretto (stessa regola della rotta di download). I link degli elementi sono costruiti come `{siteUrl}/sermons/{id}`. Il titolo deriva dall'impostazione `podcastTitle` (nome della chiesa se non impostata) e l'immagine da `podcastImage` (logo della chiesa se non impostato) |
| GET | `/timeline?sermonIds=` | JWT | — | Carica i dati della timeline per le predicazioni |
| GET | `/lookup?videoType=&videoData=` | Public | — | Cerca i metadati della predicazione su YouTube o Vimeo |
| GET | `/socialSuggestions?youtubeVideoId=` | JWT | StreamingServices.Edit | Genera suggerimenti di post per i social media con IA a partire dai sottotitoli della predicazione |
| GET | `/outline?url=&title=&author=` | JWT | StreamingServices.Edit | Genera uno schema di lezione con IA a partire da un URL |
| GET | `/youtubeImport/:channelId` | JWT | StreamingServices.Edit | Importa video da un canale YouTube. Le entità HTML che l'API di ricerca di YouTube inserisce nei titoli e nelle descrizioni (come `&amp;` e `&#39;`) vengono decodificate |
| GET | `/vimeoImport/:channelId` | JWT | StreamingServices.Edit | Importa video da un canale Vimeo |
| GET | `/:id` | JWT | — | Ottiene una predicazione tramite ID |
| GET | `/` | JWT | — | Elenca tutte le predicazioni |
| POST | `/` | JWT | StreamingServices.Edit | Crea o aggiorna predicazioni. Accetta un array o un singolo oggetto predicazione (restituisce sempre un array); un corpo vuoto restituisce 400. Supporta il caricamento di miniature in base64 |
| DELETE | `/:id` | JWT | StreamingServices.Edit | Elimina una predicazione |

### Esempio: cercare una predicazione su YouTube

```
GET /content/sermons/lookup?videoType=youtube&videoData=dQw4w9WgXcQ
```

```json
{
  "title": "Sunday Service - Faith in Action",
  "description": "Pastor John speaks about faith...",
  "thumbnail": "https://img.youtube.com/vi/dQw4w9WgXcQ/default.jpg",
  "duration": 2400,
  "publishDate": "2025-01-15T10:00:00Z"
}
```

## Playlist

Percorso base: `/content/playlists`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/:id` | JWT | — | Ottiene una playlist tramite ID |
| GET | `/` | JWT | — | Elenca tutte le playlist |
| GET | `/public/:churchId` | Public | — | Elenca tutte le playlist pubbliche di una chiesa |
| POST | `/` | JWT | StreamingServices.Edit | Crea o aggiorna playlist (in batch, supporta il caricamento di miniature in base64) |
| DELETE | `/:id` | JWT | StreamingServices.Edit | Elimina una playlist |

## Servizi di streaming

Percorso base: `/content/streamingServices`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/:id/hostChat` | JWT | Chat.Host | Ottiene l'ID della stanza di chat dell'host cifrato per un servizio |
| GET | `/` | JWT | — | Elenca tutti i servizi di streaming. Elimina automaticamente i servizi scaduti non ricorrenti e fa avanzare quelli ricorrenti |
| POST | `/` | JWT | StreamingServices.Edit | Crea o aggiorna servizi di streaming (in batch) |
| DELETE | `/:id` | JWT | StreamingServices.Edit | Elimina un servizio di streaming (cancella anche gli IP bloccati) |

## Feed podcast

Percorso base: `/content/podcast`

Legge il feed podcast di terze parti per l'elemento podcast del sito web. Il feed podcast delle predicazioni della chiesa è `GET /content/sermons/rss/:churchId`.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/feed?url=` | Public | — | Recupera un feed podcast RSS e lo restituisce come JSON: `{ title, description, image, link, author, episodes }`, con ogni episodio come `{ guid, title, pubDate, description, audioUrl, audioType, duration, image, episodeNumber, link }` (`duration` in secondi; primi 200 episodi). I risultati sono memorizzati nella cache per 15 minuti. `400` quando `url` manca, non è `http`/`https`, o punta a un host bloccato o privato; `422` quando la risposta non è un feed RSS; `502` quando il feed non può essere caricato |

## Eventi {#events}

Percorso base: `/content/events`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/timeline/group/:groupId?eventIds=` | JWT | — | Carica gli eventi della timeline per un gruppo (include le date di eccezione, così le occorrenze eliminate possono essere saltate) |
| GET | `/timeline?eventIds=` | JWT | — | Carica gli eventi della timeline per i gruppi dell'utente corrente (include le date di eccezione) |
| GET | `/registerable` | JWT | — | Elenca gli eventi della chiesa con `registrationEnabled` impostato, in ordine di inizio |
| GET | `/requests/mine` | JWT | — | Elenca le richieste di evento inviate dal chiamante (eventi il cui `requestedBy` è la persona del chiamante), dal più recente. Ogni evento contiene un array `bookings` con le sue prenotazioni di sale e risorse (`roomName` / `resourceName`, `status`) |
| GET | `/requests/person/:personId` | JWT | Content.Edit or Calendars.Admin | Come `/requests/mine`, per un'altra persona |
| GET | `/pending` | JWT | Content.Edit or Calendars.Admin | Elenca le richieste di evento in attesa di approvazione (`approvalStatus` = `pending`), in ordine di inizio |
| GET | `/resolved` | JWT | Content.Edit or Calendars.Admin | Elenca le richieste di evento approvate e rifiutate, dalla più recente per inizio |
| GET | `/subscribe/mine` | JWT | — | Ottiene le credenziali del feed calendario personale del chiamante: `{ churchId, personId, token }`. Passandole tutte e tre a `GET /subscribe` (`?churchId=&personId=&token=`) si ottiene il feed ICS di quella persona; un token errato riceve `401`. Il token è una firma legata alla chiesa e alla persona e non ha scadenza. `400` quando l'utente non ha un record persona |
| GET | `/subscribe?churchId=&groupId=&roomId=&curatedCalendarId=&personId=&token=` | Public | — | Iscriviti agli eventi come feed di calendario ICS (`text/calendar`). `churchId` è obbligatorio (`400` senza), insieme a uno tra: `groupId` (gli eventi pubblici del gruppo); `roomId` (gli eventi con una prenotazione approvata di quella sala, dove gli eventi non pubblici sono elencati come "Reserved" senza descrizione né luogo); `curatedCalendarId` (gli eventi pubblici di quel calendario curato); oppure `personId` con il `token` ottenuto da `/subscribe/mine` (eventi imminenti e ricorrenti dei gruppi della persona, più gli eventi pubblici dei calendari curati della chiesa; `401` quando il token manca o è errato). Quando ne vengono inviati più d'uno, viene usato il primo in quell'ordine |
| GET | `/group/:groupId` | JWT | — | Ottiene gli eventi di un gruppo (include le date di eccezione) |
| GET | `/public/tag/:churchId/:tag` | Public | — | Elenca gli eventi pubblici i cui `tags` contengono il tag indicato, in ordine di inizio. `confirmationMessage` è escluso |
| GET | `/public/registerable/:churchId` | Public | — | Elenca gli eventi della chiesa con `registrationEnabled` impostato, in ordine di inizio. `confirmationMessage` è escluso |
| GET | `/public/group/:churchId/:groupId` | Public | — | Ottiene gli eventi pubblici di un gruppo |
| GET | `/public/:churchId/:id` | Public | — | Ottiene un evento per la sua pagina pubblica, con `roomNames` (sale delle prenotazioni non rifiutate). Restituisce `null` per eventi in attesa o rifiutati e per eventi privati che non accettano iscrizioni |
| GET | `/public/:churchId/:id/ical` | Public | — | Scarica il singolo evento come file `.ics` (`text/calendar`, con le date di eccezione applicate). `404` quando l'evento è nascosto secondo le stesse regole |
| GET | `/holidays?start=&end=` | JWT | — | Elenca le festività in un intervallo di date come `[{ date, name }]` (`date` è `YYYY-MM-DD`), da un insieme fisso di festività statunitensi. `start` ha come predefinito oggi e `end` un anno dopo `start` |
| GET | `/:id` | JWT | — | Ottiene un evento tramite ID |
| POST | `/` | JWT | Content.Edit, Calendars.Admin, or group leader | Crea o aggiorna eventi (in batch). Senza Content.Edit o Calendars.Admin, ogni evento del batch deve includere il `groupId` di un gruppo guidato dal chiamante, e un evento da aggiornare deve già appartenere a un gruppo guidato dal chiamante (altrimenti `401`) |
| POST | `/conflicts` | JWT | — | Verifica un evento proposto e le sue prenotazioni di sale/risorse per eventuali conflitti prima del salvataggio. Corpo: `{ eventId?, start, end, recurrenceRule?, setupMinutes?, teardownMinutes?, startTime?, endTime?, roomIds, resources: [{ resourceId, quantity }], timeZone? }`. Restituisce un array di `{ type, roomId, resourceId, blockoutId, conflictingEventId, conflictingEventTitle, date, message }`, dove `type` è `room` (già prenotata), `resource` (quantità insufficiente) oppure `blockout`; un array vuoto significa nessun conflitto. Le prenotazioni rifiutate e quelle dello stesso `eventId` vengono ignorate, e gli eventi ricorrenti sono verificati per circa un anno in avanti |
| POST | `/request` | JWT | — | Invia una richiesta di evento. Corpo: `{ title, description?, location?, start, end, allDay?, recurrenceRule?, groupId?, roomIds?, resources?: [{ resourceId, quantity }] }`. Crea un evento privato con `approvalStatus` = `pending` e `requestedBy` impostato sul chiamante, più una prenotazione per ogni sala e risorsa (fino a 50 per tipo; gli ID sconosciuti vengono saltati). Il `groupId` viene mantenuto solo quando il chiamante appartiene a quel gruppo o ha Content.Edit. Restituisce `{ event, bookings }`. `401` quando l'utente non ha un record persona |
| POST | `/ical` | JWT | Content.Edit | Crea in blocco eventi da un file iCalendar. Corpo: `{ ics, groupId, visibility? }`, dove `ics` è il testo del file e `visibility` ha come predefinito `public`. Crea un evento nel gruppo per ogni `VEVENT` (fino a 500) con titolo, descrizione, luogo, inizio, fine, flag per tutto il giorno e regola di ricorrenza; gli orari senza un `TZID` utilizzabile vengono letti nel fuso orario della chiesa. Restituisce gli eventi creati. `400` quando manca `ics` o `groupId` |
| POST | `/:id/approve` | JWT | Content.Edit or Calendars.Admin | Approva una richiesta di evento: imposta `approvalStatus` su `approved`, registra `resolvedBy` e `resolvedDate`, rende pubblico l'evento e notifica il richiedente. `404` se l'evento non esiste |
| POST | `/:id/reject` | JWT | Content.Edit or Calendars.Admin | Rifiuta una richiesta di evento: imposta `approvalStatus` su `rejected`, rende privato l'evento e notifica il richiedente. Corpo: `{ reason? }` (facoltativo; i primi 500 caratteri vengono aggiunti alla notifica). `404` se l'evento non esiste |
| POST | `/:id/requester` | JWT | Content.Edit or Calendars.Admin | Riassegna una richiesta a un'altra persona. Corpo: `{ personId }`. Imposta `requestedBy` su ogni prenotazione dell'evento e, quando l'evento è esso stesso una richiesta (ha un `approvalStatus`), anche sull'evento. Restituisce `{ event, bookings }`. `404` se l'evento non esiste; `400` quando `personId` manca o non è una persona della chiesa |
| DELETE | `/:id` | JWT | Content.Edit, Calendars.Admin, or group leader | Elimina un evento e le sue prenotazioni. I leader del gruppo dell'evento possono eliminarlo, e chi ha inviato una richiesta può ritirare la propria richiesta in attesa |

I record degli eventi includono `photoUrl` (la foto dell'evento 16:9 mostrata nella pagina pubblica dell'evento e nei riquadri degli eventi imminenti), `tags` (separati da virgole, usati dal filtro per tag dell'elemento Calendar del sito web) e `notesViewRole` / `notesPostRole` (`staff` quando è `null`, `leaders` oppure `members`), che regolano la conversazione `eventNote` dell'evento — vedi [Controllo di accesso alle note di gruppo ed evento](./messaging.md#group-and-event-notes-access-control). Anche le risposte degli eventi curati pubblici includono `photoUrl` e `tags` di ciascun evento.

Una richiesta di evento (`POST /request`) è un evento con `approvalStatus` = `pending` e una persona in `requestedBy`. Resta in `GET /pending` finché qualcuno con Content.Edit o Calendars.Admin non la approva o la rifiuta. Approvare o rifiutare l'evento non modifica le sue prenotazioni di sale e risorse, che hanno un proprio stato — vedi [Prenotazioni degli eventi](#event-bookings).

## RSVP agli eventi

Percorso base: `/content/events`

Gli RSVP riguardano gli eventi di gruppo e sono memorizzati per occorrenza: una risposta (`yes`, `no` o `maybe`) per persona per ogni `occurrenceStart`. Con "membro del gruppo" si intende di seguito un membro del gruppo dell'evento.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/rsvps/group/:groupId?from=&to=` | JWT | Group member | Conteggi degli RSVP per gli eventi del gruppo in un intervallo di date (predefinito: da ora a 90 giorni in avanti). Restituisce una voce per ogni occorrenza con risposte: `{ eventId, occurrenceStart, yes, no, maybe, mine }`, dove `mine` è la risposta del chiamante o `null` |
| GET | `/:eventId/rsvps?occurrenceStart=` | JWT | Groups.Edit or group leader | Elenca le risposte per un'occorrenza: `[{ id, personId, response, occurrenceStart }]`. `400` senza `occurrenceStart`; `404` se l'evento non esiste |
| POST | `/:eventId/rsvp` | JWT | Group member | Imposta la propria risposta per un'occorrenza. Corpo: `{ occurrenceStart, response }`. Salvando di nuovo, la risposta precedente viene sostituita. `400` quando l'evento ha `rsvpDisabled` impostato, `occurrenceStart` manca, oppure `response` non è `yes`, `no` o `maybe`; `404` se l'evento non esiste |
| DELETE | `/:eventId/rsvp?occurrenceStart=` | JWT | Group member | Rimuove la propria risposta per un'occorrenza. `400` senza `occurrenceStart`; `404` se l'evento non esiste |

## Eccezioni agli eventi

Percorso base: `/content/eventExceptions`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/:id` | JWT | — | Ottiene un'eccezione di evento tramite ID |
| POST | `/` | JWT | Content.Edit, Calendars.Admin, or group leader | Crea o aggiorna eccezioni di eventi (in batch). I leader possono aggiungere eccezioni solo per gli eventi dei gruppi che guidano |
| DELETE | `/:id` | JWT | Content.Edit, Calendars.Admin, or group leader | Elimina un'eccezione di evento |

## Prenotazioni degli eventi {#event-bookings}

Percorso base: `/content/eventBookings`

Una prenotazione riserva una sala, oppure una quantità di una risorsa, per un evento, e ha uno `status` di `pending`, `approved` o `rejected`. Le prenotazioni collegano le rotte delle richieste di evento della sezione [Eventi](#events) alle sezioni [Sale](#rooms), [Risorse](#resources), [Blocchi di indisponibilità](#calendar-blockouts) e [Modelli di evento](#event-templates) qui sotto. Una nuova prenotazione viene approvata subito quando la sua sala o risorsa non ha un `approvalGroupId`, oppure quando chi la effettua appartiene a quel gruppo; altrimenti resta `pending` finché un membro del gruppo di approvazione, oppure qualcuno con Content.Edit o Calendars.Admin, non la approva o la rifiuta. Un processo pianificato invia via email le nuove prenotazioni in attesa ai membri del gruppo di approvazione come riepilogo. I blocchi di indisponibilità segnano gli orari in cui una sala, una risorsa o l'intera struttura non è disponibile, e la verifica dei conflitti (`POST /content/events/conflicts`) li segnala insieme alle prenotazioni sovrapposte. I modelli sono preset salvati per i nuovi eventi (titolo, descrizione, durata, visibilità, sale e risorse); l'API si limita a memorizzarli.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/event/:eventId` | JWT | — | Elenca le prenotazioni di un evento, ciascuna con `roomName` o `resourceName` |
| GET | `/calendar?startTime=&endTime=&roomId=&resourceId=` | JWT | — | Elenca le prenotazioni non rifiutate, per un calendario di disponibilità. Ogni riga aggiunge `eventTitle`, `eventStart`, `eventEnd`, `eventRecurrenceRule`, `roomName` e `resourceName`. Gli eventi una tantum vengono restituiti quando si sovrappongono all'intervallo (predefinito: da ora a un anno in avanti); gli eventi ricorrenti vengono sempre restituiti e il client li espande. `roomId` e `resourceId` sono filtri facoltativi |
| GET | `/pending` | JWT | — | Casella delle approvazioni: prenotazioni in attesa, dalla richiesta più vecchia, con i dettagli di evento, sala e risorsa e un array `conflicts` (stessa forma di `POST /content/events/conflicts`). I chiamanti con Content.Edit o Calendars.Admin vedono ogni prenotazione in attesa; gli altri vedono solo quelle la cui sala o risorsa ha un gruppo di approvazione di cui fanno parte |
| GET | `/resolved` | JWT | — | Cronologia delle approvazioni: prenotazioni approvate e rifiutate, prima quelle decise più di recente, limitate alle stesse prenotazioni di `/pending` |
| POST | `/` | JWT | Content.Edit, Calendars.Admin, or group leader | Crea o aggiorna prenotazioni (in batch). Ogni elemento ha un `eventId`, un `roomId` o un `resourceId` (`400` quando vengono inviati entrambi), una `quantity` (predefinita 1), e facoltativamente `setupMinutes` / `teardownMinutes` (margine attorno a ogni occorrenza) oppure `startTime` / `endTime` (una finestra assoluta usata al posto degli orari dell'evento). I leader possono prenotare solo per eventi dei gruppi che guidano. Una nuova prenotazione registra il chiamante come `requestedBy` e ottiene il suo stato dalla regola del gruppo di approvazione qui sopra. Un aggiornamento salva solo `quantity`, `status`, i minuti di preparazione/smontaggio e `startTime` / `endTime`: l'evento, la sala e la risorsa di una prenotazione sono fissi una volta creata, e solo i chiamanti con Content.Edit o Calendars.Admin possono impostare `status` (per un leader resta invariato, oppure viene ricalcolato quando cambiano la quantità, i minuti di preparazione/smontaggio o `startTime` / `endTime`, quindi una prenotazione approvata può tornare `pending`). `404` quando un `id` non esiste |
| POST | `/:id/approve` | JWT | Content.Edit, Calendars.Admin, or approval group member | Approva una prenotazione: imposta `status` su `approved`, registra `resolvedBy` e `resolvedDate`, e notifica il richiedente. Corpo facoltativo: `{ publish?, curatedCalendarId? }`. `publish: true` rende pubblico anche l'evento della prenotazione e richiede Content.Edit o Calendars.Admin; con `curatedCalendarId` l'evento viene aggiunto anche a quel calendario curato, il che richiede Content.Edit (`400` se il calendario non esiste). `404` se la prenotazione non esiste |
| POST | `/:id/reject` | JWT | Content.Edit, Calendars.Admin, or approval group member | Rifiuta una prenotazione: imposta `status` su `rejected`, registra `resolvedBy` e `resolvedDate`, e notifica il richiedente. Corpo: `{ reason? }` (facoltativo; i primi 500 caratteri vengono aggiunti alla notifica). `404` se la prenotazione non esiste |
| DELETE | `/:id` | JWT | Content.Edit or own request | Elimina una prenotazione. I chiamanti senza Content.Edit possono eliminare solo le prenotazioni che hanno richiesto. `404` se la prenotazione non esiste |

## Sale {#rooms}

Percorso base: `/content/rooms`

Sale che gli eventi possono prenotare. Campi: `name`, `description`, `capacity`, `categoryName`, `active` e `approvalGroupId` (il gruppo i cui membri approvano le prenotazioni della sala; vuoto significa che le prenotazioni non richiedono approvazione).

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/:id` | JWT | — | Ottiene una sala tramite ID |
| GET | `/` | JWT | — | Elenca tutte le sale, in ordine di nome |
| POST | `/` | JWT | Content.Edit | Crea o aggiorna sale (in batch) |
| DELETE | `/:id` | JWT | Content.Edit | Elimina una sala. Le prenotazioni e i blocchi di indisponibilità che la citano restano al loro posto |

## Risorse {#resources}

Percorso base: `/content/resources`

Oggetti che gli eventi possono prenotare per quantità. Campi: `name`, `description`, `quantity` (quante unità ha la chiesa; la verifica dei conflitti segnala un conflitto quando le prenotazioni sovrapposte ne richiederebbero di più), `categoryName`, `active` e `approvalGroupId` (stesso significato che per le sale).

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/:id` | JWT | — | Ottiene una risorsa tramite ID |
| GET | `/` | JWT | — | Elenca tutte le risorse, in ordine di nome |
| POST | `/` | JWT | Content.Edit | Crea o aggiorna risorse (in batch) |
| DELETE | `/:id` | JWT | Content.Edit | Elimina una risorsa. Le prenotazioni e i blocchi di indisponibilità che la citano restano al loro posto |

## Blocchi di indisponibilità {#calendar-blockouts}

Percorso base: `/content/calendarBlockouts`

Un blocco di indisponibilità segna un intervallo di tempo (`startTime` - `endTime`, con un `reason` facoltativo) come non disponibile per una sala (`roomId`), una risorsa (`resourceId`), oppure per ogni sala e risorsa quando nessuno dei due è impostato. I blocchi non impediscono di salvare una prenotazione; vengono segnalati dalla verifica dei conflitti.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/:id` | JWT | — | Ottiene un blocco di indisponibilità tramite ID |
| GET | `/` | JWT | — | Elenca tutti i blocchi di indisponibilità, in ordine di orario di inizio |
| POST | `/` | JWT | Content.Edit | Crea o aggiorna blocchi di indisponibilità (in batch) |
| DELETE | `/:id` | JWT | Content.Edit | Elimina un blocco di indisponibilità |

## Modelli di evento {#event-templates}

Percorso base: `/content/eventTemplates`

Preset salvati per creare eventi. Campi: `name`, `title`, `description`, `durationMinutes`, `visibility`, `roomIds` e `resourcesJson` (entrambi memorizzati come stringhe esattamente come inviati).

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/:id` | JWT | — | Ottiene un modello di evento tramite ID |
| GET | `/` | JWT | — | Elenca tutti i modelli di evento, in ordine di nome |
| POST | `/` | JWT | Content.Edit | Crea o aggiorna modelli di evento (in batch) |
| DELETE | `/:id` | JWT | Content.Edit | Elimina un modello di evento |

## Calendari curati

Percorso base: `/content/curatedCalendars`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/:id` | JWT | — | Ottiene un calendario curato tramite ID |
| GET | `/` | JWT | — | Elenca tutti i calendari curati |
| POST | `/` | JWT | Content.Edit | Crea o aggiorna calendari curati (in batch) |
| DELETE | `/:id` | JWT | Content.Edit | Elimina un calendario curato |

## Eventi curati

Percorso base: `/content/curatedEvents`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/calendar/:curatedCalendarId?withoutEvents` | JWT | — | Ottiene gli eventi curati di un calendario (include i dettagli degli eventi e le date di eccezione, a meno che non sia impostato `?withoutEvents`) |
| GET | `/public/calendar/:churchId/:curatedCalendarId` | Public | — | Ottiene gli eventi curati pubblici di un calendario |
| GET | `/:id` | JWT | — | Ottiene un evento curato tramite ID |
| GET | `/` | JWT | — | Elenca tutti gli eventi curati |
| POST | `/` | JWT | Content.Edit | Crea o aggiorna eventi curati. Supporta un array `eventIds` per aggiungere eventi specifici di gruppo |
| DELETE | `/:id` | JWT | Content.Edit | Elimina un evento curato |
| DELETE | `/calendar/:curatedCalendarId/event/:eventId` | JWT | Content.Edit | Rimuove un evento specifico da un calendario curato |
| DELETE | `/calendar/:curatedCalendarId/group/:groupId` | JWT | Content.Edit | Rimuove da un calendario curato tutti gli eventi di un gruppo |

## Registrazioni

Percorso base: `/content/registrations`

Registrazione agli eventi con tipi di partecipante a pagamento, selezioni aggiuntive, codici sconto, pagamenti e lista d'attesa. [Registrazioni agli eventi](../../architecture/registrations.md) descrive nel dettaglio il modello dei dati e i flussi. Regole valide per tutte le sezioni sulle registrazioni:

- Una registrazione ha uno `status` di `pending` (in attesa di pagamento), `confirmed`, `waitlisted` o `cancelled`. Solo le registrazioni `pending` e `confirmed` contano nella `capacity` dell'evento, nella `capacity` di un tipo di partecipante o di una selezione e in `maxUses` di un codice sconto.
- I prezzi vengono calcolati sul server a partire dagli ID dei tipi, degli ID delle selezioni e delle quantità presenti nella richiesta. `totalAmount` è il prezzo dopo eventuali sconti, `amountPaid` è i pagamenti meno i rimborsi, e il saldo dovuto è la differenza.
- Il modulo di registrazione viene usato senza aver effettuato l'accesso, quindi le rotte pubbliche ricevono `churchId` nella query string o nel corpo.
- Il registrante (la persona a cui appartiene una registrazione) può leggere, modificare, pagare e annullare la propria registrazione. Chiunque altro ha bisogno di Registrations.View per leggere e di Registrations.Edit per modificare.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/event/:eventId` | JWT | Registrations.View or group leader | Elenca ogni registrazione di un evento (tutti gli stati), dalla più vecchia, ciascuna con i suoi `members`. Anche i leader del gruppo dell'evento possono chiamarla |
| GET | `/event/:eventId/count?churchId=` | Public | — | Restituisce `{ count }`: il numero di registrazioni `pending` e `confirmed` dell'evento (registrazioni, non partecipanti). `400` senza `churchId` |
| GET | `/event/:eventId/household` | JWT | — | Restituisce `{ personIds }`: il chiamante e i membri del suo nucleo familiare che sono già in una registrazione all'evento non annullata, come registrante o partecipanti. Vuoto quando l'utente non ha un record persona |
| GET | `/person/:personId` | JWT | Registrations.View or own record | Elenca le registrazioni fatte da una persona (come registrante), dalla più recente, ciascuna con il suo `event` e i suoi `members` |
| GET | `/:id` | JWT | Registrations.View or own registration | Ottiene una registrazione con i suoi `members`, `selectionChoices`, `payments` ed `event`. Restituisce un oggetto vuoto quando non esiste |
| POST | `/register` | Public | — | Invia una registrazione come ospite, come membro connesso, oppure come personale che aggiunge qualcun altro. Corpo: `{ churchId, eventId, guestInfo?: { firstName, lastName, email, phone? }, personId?, members: [{ firstName, lastName, registrationTypeId?, personId? }], selections?: [{ selectionId, quantity? }], couponCode?, formSubmissionId?, payLater?, captchaPass? }`, più i campi di pagamento quando è dovuto un addebito. Restituisce la registrazione con i suoi `members` (`personId` e `householdId` sono esclusi per i chiamanti senza record persona). Le regole e i codici di stato sono descritti in [Registrazione](#registering) |
| PUT | `/:id` | JWT | Registrations.Edit or own registration | Modifica una registrazione. Corpo: `{ notes?, formSubmissionId?, members?, selections? }`. `members` e `selections`, quando inviati, sostituiscono quelli memorizzati con gli stessi controlli di `POST /register` (`400` per tipo, selezione o quantità non validi; `409` `type-full` o `selection-full`, che lascia la registrazione invariata; `409` `already-registered`), e un registrante può collegare come partecipanti solo i membri del proprio nucleo familiare. `totalAmount` viene poi ricalcolato, mantenendo il codice sconto della registrazione finché è soddisfatto il suo `minMembers`. Non viene addebitato né rimborsato nulla, quindi un totale modificato compare come saldo. `404` se la registrazione non esiste |
| POST | `/:id/promote` | JWT | Registrations.Edit | Sposta una registrazione in lista d'attesa fuori dalla lista, se l'evento ha posto. Diventa `pending` quando c'è un saldo dovuto e `confirmed` altrimenti, e al registrante viene inviata un'email. `409` quando non c'è posto oppure la registrazione non è in lista d'attesa; `404` se non esiste |
| POST | `/:id/cancel` | JWT | Registrations.Edit or own registration | Annulla una registrazione: imposta `status` su `cancelled` e `cancelledDate`, emette il webhook `registration.cancelled`, invia un'email al registrante e poi promuove la registrazione in lista d'attesa più vecchia, se l'evento ha posto. I pagamenti vengono conservati e non viene rimborsato nulla. `403` quando un registrante annulla e l'evento ha `allowSelfCancel` disattivato; `400` se è già annullata; `404` se non esiste |
| POST | `/:id/restore` | JWT | Registrations.Edit | Ripristina una registrazione annullata a `pending` (c'è un saldo dovuto) oppure `confirmed`. `400` se non è annullata. `409` con un `code` quando non entra più: `already-registered` (qualcuno al suo interno è in un'altra registrazione; `personIds` li elenca), `event-full`, `type-full` (con `registrationTypeId`) oppure `coupon-max-uses`. `404` se non esiste |
| DELETE | `/:id` | JWT | Registrations.Edit | Elimina in modo permanente una registrazione con i suoi partecipanti e le scelte di selezione, poi promuove la registrazione in lista d'attesa più vecchia, se l'evento ha posto. `409` con `code: "registration-has-payments"` quando risulta registrato almeno un pagamento o rimborso; in tal caso annullala invece |

### Registrazione {#registering}

`POST /register` applica queste regole. Salvo diversa indicazione, un errore non salva nulla.

- **Evento.** `404` se l'evento non esiste. `400` se la registrazione non è attiva, non è ancora aperta (`registrationOpenDate`) o è chiusa (`registrationCloseDate`).
- **Ospiti.** Un chiamante che non ha effettuato l'accesso, o che ha effettuato l'accesso a una chiesa diversa, viene trattato come ospite nelle regole seguenti.
- **Limite di frequenza.** Gli ospiti ricevono `429` dopo 30 registrazioni all'ora da un indirizzo IP, oppure 5 all'ora per una stessa email di ospite. Anche gli addebiti non riusciti sono limitati: `429` dopo 15 all'ora, contati per accesso per un membro connesso e per indirizzo IP per un ospite.
- **Registrante.** Con `guestInfo`, il registrante è la persona della chiesa che ha quell'email, oppure una nuova persona creata con stato di appartenenza `Guest`. Senza, un membro connesso si registra inviando il proprio `personId`. Un chiamante con Registrations.Edit in quella chiesa che invia il `personId` di un'altra persona aggiunge quella persona come personale (`404` se la persona non esiste), e tale registrazione non viene mai addebitata. `409` se il registrante ha già una registrazione all'evento non annullata.
- **Partecipanti e selezioni.** `400` per un tipo di partecipante o una selezione che non sia attiva per questo evento, per una quantità che non sia un numero intero pari o superiore a 1, e, quando l'evento ha un tipo di partecipante a pagamento, per una richiesta senza partecipanti o con un partecipante senza tipo. Il `personId` di un partecipante viene mantenuto solo per le persone del nucleo familiare del registrante; le aggiunte fatte dal personale non sono limitate, e un invio da ospite da parte di un chiamante senza record persona non può collegare nessuno. A meno che non sia stato inviato `guestInfo`, la chiamata restituisce `409` con `status: "already-registered"` e `personIds` quando il registrante o un partecipante collegato è già in un'altra registrazione non annullata.
- **Prezzo.** Il totale è il `price` del tipo di ogni partecipante più il `price` di ogni selezione moltiplicato per la sua quantità. Un `couponCode` viene riconvalidato qui e il suo sconto applicato; un codice non valido restituisce `400` con un `reason` (elencato in [Coupon di registrazione](#registration-coupons)).
- **Capienza.** Quando l'evento è al completo, la registrazione viene salvata come `waitlisted` se l'evento ha `waitlistEnabled` (non viene preso alcun pagamento e la risposta ha `status: "waitlisted"`); altrimenti la chiamata restituisce `409` con `status: "full"`. Un tipo di partecipante al completo restituisce `409` con `status: "type-full"` e `registrationTypeId`, e una selezione al completo restituisce `409` con `status: "selection-full"` e `selectionId`.
- **Pagamento.** Un totale pari a zero diventa subito `confirmed`. Ogni altra registrazione parte come `pending` e viene addebitata nella stessa chiamata, tranne quando è stata aggiunta dal personale, quando la chiesa non ha un gateway di pagamento, oppure quando è stato inviato `payLater: true` e l'evento ha `allowPayLater` (`400` se l'evento non lo consente). L'addebito è l'importo dovuto ora: il `depositAmount` dei tipi di partecipante che ne hanno uno, il prezzo pieno di tutto il resto, e mai più del totale scontato. I campi di pagamento sono `provider` o `gatewayId` (uno dei due è obbligatorio), `type` (predefinito `card`), `token` o `id`, `customerId`, `paymentMethodId` e `currency`. Un addebito riuscito viene registrato come pagamento e conferma la registrazione, lasciando un eventuale residuo come saldo. Un addebito non riuscito restituisce `400`. Quando l'applicazione del captcha è attiva, un ospite deve inviare anche un `captchaPass` ottenuto da `POST /giving/donate/captcha-verify`, altrimenti la chiamata restituisce `403`.
- **Dopo.** Una registrazione salvata emette il webhook `registration.created` e invia al registrante un'email di conferma. Un'iscrizione in lista d'attesa riceve l'email ma nessun webhook. Se il gateway chiede un'ulteriore autenticazione del cliente, la chiamata restituisce la registrazione ancora `pending` con un oggetto `payment`; non viene registrato alcun pagamento e non vengono inviati webhook né email.

## Pagamenti delle registrazioni

Percorso base: `/content/registrations`

Ogni movimento di denaro su una registrazione è una riga nel suo registro dei pagamenti, con un `kind`: `charge` (un pagamento online tramite il gateway di pagamento della chiesa), `payment` (registrato dal personale) o `refund`. Addebiti e pagamenti aumentano `amountPaid`. I rimborsi lo riducono e non cambiano mai lo `status` della registrazione.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/payments/:registrationId` | JWT | Registrations.View or own registration | Elenca le righe del registro di una registrazione, dalla più vecchia: `{ id, registrationId, kind, method, amount, currency, provider, transactionId, status, personId, createdDate }`. `404` se la registrazione non esiste |
| POST | `/:id/pay` | JWT | Registrations.Edit or own registration | Addebita l'intero saldo dovuto tramite il gateway di pagamento della chiesa. Corpo: i campi di pagamento di `POST /register` (`provider` o `gatewayId`, `type`, `token` o `id`, `customerId`, `paymentMethodId`, `currency`). Registra una riga `charge` e conferma una registrazione `pending` una volta pagata per intero; restituisce la registrazione. `429` dopo 15 addebiti non riusciti all'ora (condiviso con `POST /register`), tranne per i chiamanti con Registrations.Edit. Se il gateway chiede un'ulteriore autenticazione del cliente, la registrazione viene restituita con un oggetto `payment` e non viene registrato nulla. `409` mentre è `waitlisted`; `400` quando non c'è alcun saldo o l'addebito non riesce; `404` se la registrazione non esiste |
| POST | `/:id/payments` | JWT | Registrations.Edit | Registra un pagamento offline. Corpo: `{ amount, method, checkNumber? }`, con `method` uno tra `cash`, `check` o `other` (`checkNumber` è mantenuto solo per gli assegni). `400` a meno che `amount` non sia maggiore di zero, abbia al massimo due decimali e non superi il saldo dovuto. Conferma una registrazione `pending` una volta pagata per intero. `409` per una registrazione annullata o in lista d'attesa, per lo stesso pagamento inserito di nuovo entro 60 secondi, o quando la registrazione è cambiata durante il salvataggio. Restituisce `{ registration, payments }` |
| POST | `/:id/refunds` | JWT | Registrations.Edit | Registra un rimborso offline; non viene chiamato alcun gateway. Stesso corpo di `/:id/payments`. `400` quando `amount` non è valido o supera `amountPaid`; `409` per lo stesso rimborso inserito di nuovo entro 60 secondi o quando la registrazione è cambiata durante il salvataggio. Restituisce `{ registration, payments }` |
| POST | `/payments/:paymentId/refund` | JWT | Registrations.Edit | Rimborsa un addebito online, in tutto o in parte, tramite il gateway di pagamento. Corpo: `{ amount }`. `400` quando il pagamento non è un addebito online, `amount` supera quanto resta di quell'addebito dopo i rimborsi precedenti o supera l'`amountPaid` della registrazione, il gateway non supporta i rimborsi oppure il gateway rifiuta. `409` quando è in corso un altro rimborso sulla registrazione. `404` se il pagamento non esiste. Restituisce `{ registration, payments }` |
| POST | `/event/:eventId/balance-reminders` | JWT | Registrations.Edit | Invia un'email a ogni registrante `pending` o `confirmed` dell'evento che deve ancora un saldo e ha un indirizzo email: il loro totale, l'importo pagato e il saldo, con un link per pagare. Restituisce `{ sent }`. `404` se l'evento non esiste |

## Tipi di registrazione

Percorso base: `/content/registrations/types`

I tipi di partecipante (per esempio Adulto e Bambino) stabiliscono il prezzo per partecipante. Campi: `eventId`, `name`, `description`, `price`, `depositAmount` (facoltativo; addebitato per partecipante al momento della registrazione al posto del prezzo pieno), `capacity`, `minAgeYears`, `maxAgeYears`, `formId`, `sort` e `active`. I limiti di età sono memorizzati perché i client li applichino; l'API non li impone.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/event/:eventId?churchId=` | Public | — | Elenca i tipi di partecipante attivi di un evento, ordinati per `sort`, ciascuno con `used` (partecipanti di quel tipo nelle registrazioni `pending` o `confirmed`) e `remainingCapacity` (`null` quando il tipo non ha una `capacity`). `400` senza `churchId` |
| POST | `/` | JWT | Registrations.Edit | Crea o aggiorna tipi di partecipante (in batch). `400` quando un `depositAmount` è zero o inferiore, oppure superiore al `price` |
| DELETE | `/:id` | JWT | Registrations.Edit | Elimina un tipo di partecipante |

## Selezioni di registrazione

Percorso base: `/content/registrations/selections`

Le selezioni sono componenti aggiuntive a pagamento scelte per quantità. Campi: `eventId`, `name`, `description`, `price`, `capacity` (quantità totale disponibile su tutte le registrazioni), `maxQuantity`, `sort` e `active`. `maxQuantity` è memorizzato perché i client lo applichino; l'API non lo impone.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/event/:eventId?churchId=` | Public | — | Elenca le selezioni attive di un evento, ordinate per `sort`, ciascuna con `used` (quantità totale scelta nelle registrazioni `pending` o `confirmed`) e `remainingCapacity` (`null` quando la selezione non ha una `capacity`). `400` senza `churchId` |
| POST | `/` | JWT | Registrations.Edit | Crea o aggiorna selezioni (in batch) |
| DELETE | `/:id` | JWT | Registrations.Edit | Elimina una selezione |

## Coupon di registrazione {#registration-coupons}

Percorso base: `/content/registrations/coupons`

Codici sconto per un evento. Campi: `eventId`, `code` (confrontato senza distinzione tra maiuscole e minuscole), `discountType` (`percent` oppure `amount`), `value`, `startDate`, `endDate`, `minMembers` (il numero minimo di partecipanti), `maxUses` e `active`. Uno sconto percentuale toglie `value` percento dal totale, e uno sconto in importo ne sottrae `value`; il totale non scende mai sotto zero. Un codice viene rifiutato per uno di questi motivi: `not-found`, `inactive`, `not-started`, `expired`, `min-members` oppure `max-uses`.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/event/:eventId` | JWT | Registrations.Edit | Elenca i codici sconto di un evento, ciascuno con `uses` (le registrazioni `pending` e `confirmed` che lo hanno usato) |
| POST | `/validate` | Public | — | Verifica un codice sconto prima del pagamento. Corpo: `{ churchId, eventId, code, memberCount? }` (`memberCount` ha come predefinito 1). Restituisce `{ valid: true, discountType, value }` oppure `{ valid: false, reason }`. `400` senza `churchId`; `429` dopo 30 verifiche all'ora da un indirizzo IP |
| POST | `/` | JWT | Registrations.Edit | Crea o aggiorna codici sconto (in batch) |
| DELETE | `/:id` | JWT | Registrations.Edit | Elimina un codice sconto |

## File

Percorso base: `/content/files`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/:contentType/:contentId` | JWT | — (People.View for person files) | Ottiene i file per tipo di contenuto e ID del contenuto. Il tipo di contenuto `person` (file nel record di una persona, con l'id della persona come `contentId`) richiede People.View (`401`) |
| GET | `/` | JWT | — | Elenca tutti i file del sito web della chiesa |
| GET | `/:id` | JWT | — (People.View for person files) | Ottiene un file tramite ID. Un file di persona (tipo di contenuto `person`) richiede People.View (`401`) |
| GET | `/download/:id` | Public | — | Scarica un file tramite ID. La risposta è normalmente un reindirizzamento `302` al punto in cui sono memorizzati i byte; per un file di un account Google Drive, Dropbox o OneDrive collegato è un link del provider di breve durata, riutilizzato per un massimo di 30 minuti. I file con tipo di contenuto `website` o `arrangement` sono aperti a chiunque. Gli altri file richiedono un JWT della chiesa del file (`401`). I file delle persone (tipo di contenuto `person`) richiedono i valori di query `exp` e `sig` firmati emessi da `/download/:id/link` (`401` se mancano, sono errati o scaduti). `404` se il file non esiste |
| GET | `/download/:id/link` | JWT | — (People.View for person files) | Ottiene un URL per scaricare un file: `{ url }`. Per la maggior parte dei file è il `contentPath` del file. Per un file di persona è un link `/download/:id` firmato, valido per 5 minuti, e il chiamante ha bisogno di People.View (`401`). `404` se il file non esiste |
| GET | `/sync/:teamId/:fileName` | JWT | Content.Edit or group member | Trova dove è memorizzato l'archivio di sincronizzazione FreeShow di una squadra. `teamId` è l'id del gruppo e `fileName` deve essere `current.zip` oppure `previous.zip` (altrimenti `400`). Restituisce `{ external: false }` quando l'archivio si trova sull'host di contenuti della piattaforma nel suo percorso abituale, oppure `{ external: true, url, md5, modified, size }` quando lo conserva il Google Drive collegato della chiesa (fino al primo caricamento viene restituito solo `external`) |
| POST | `/` | JWT | Content.Edit* (People.Edit for person files) | Carica file (base64). *Consentito anche se l'utente è membro del gruppo corrispondente a `contentId` (solo tipo di contenuto `group`). Il contenuto base64 non può decodificarsi in più di 25 MB (`400` `file_too_large`). Un batch che contiene un file di persona (tipo di contenuto `person`) richiede invece People.Edit: ogni file del batch deve essere un file di persona con l'id della persona come `contentId` e un `fileName` (`400` `invalid_file`), ciascuno viene sempre salvato come nuovo file, e i file di una persona possono complessivamente arrivare al massimo a 100 MB (`400` `storage_quota_exceeded`) |
| POST | `/postUrl` | JWT | Content.Edit* (People.Edit for person files) | Ottiene un URL di caricamento S3 pre-firmato. *Consentito anche ai membri del gruppo. Massimo 100 MB per elemento di contenuto. Per un file di persona (tipo di contenuto `person`) il chiamante ha invece bisogno di People.Edit, `contentId` deve essere l'id della persona e `fileName` è obbligatorio (`400` `invalid_file`), e i file di una persona possono complessivamente arrivare al massimo a 100 MB (`400` `storage_quota_exceeded`) |
| DELETE | `/:id` | JWT | Content.Edit* (People.Edit for person files) | Elimina un file e lo rimuove dall'archiviazione. *Consentito anche ai membri del gruppo. Eliminare un file di persona (tipo di contenuto `person`) richiede invece People.Edit. `404` se il file non esiste |

## Provider di archiviazione

Percorso base: `/content/storage`

Una chiesa può collegare una propria archiviazione per i file caricati tramite `/content/files`: `googledrive`, `dropbox`, `onedrive` oppure un bucket compatibile con S3 (`s3`). Un solo provider è attivo alla volta, e quando nessuno è attivo i file vanno nell'archiviazione predefinita della piattaforma. Vedi [Archiviazione propria](../../architecture/byos-storage.md) per i flussi di caricamento e download.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/providers` | JWT | Content.Edit or Settings.Edit | Elenca i record dei provider di archiviazione della chiesa come `{ id, churchId, provider, enabled, settings, apiKey, apiSecret, connected }`. I segreti non vengono mai restituiti: `apiKey` e `apiSecret` risultano `********` quando sono impostati, e `connected` indica se sono memorizzati token OAuth |
| GET | `/status` | JWT | — | Ottiene l'archiviazione che usano attualmente i caricamenti della chiesa: `{ provider }` (`churchapps` è quella predefinita della piattaforma), più `usedBytes` e `quotaBytes` quando il provider riporta una quota, oppure `error: "unavailable"` quando la verifica della quota non riesce |
| POST | `/providers` | JWT | Content.Edit | Crea o aggiorna i record dei provider (in batch). Campi: `provider`, `enabled`, `apiKey`, `apiSecret` e `settings` (una stringa JSON; per `s3` contiene `endpoint`, `region`, `bucket` e `publicBase`). Un elemento senza `id` aggiorna il record esistente della chiesa per lo stesso `provider`. Inviare `********` mantiene la chiave o il segreto memorizzati, e i token OAuth non possono essere impostati tramite questa rotta. Attivare un record disattiva gli altri record della chiesa. `400` quando `settings` non è un JSON valido, oppure il suo `endpoint` non è un URL `https` o punta a un host bloccato o privato |
| POST | `/exchange` | JWT | Content.Edit | Completa una connessione OAuth. Corpo: `{ provider, code, codeVerifier, redirectUri }`, con `provider` uno tra `googledrive`, `dropbox` o `onedrive`. Scambia il codice di autorizzazione con dei token, li memorizza cifrati nel record della chiesa per quel provider, lo attiva e disattiva gli altri. Restituisce il record con i valori mascherati. `400` per un provider sconosciuto o uno scambio non riuscito |
| DELETE | `/providers/:id` | JWT | Content.Edit | Disconnette un provider. Quando ci sono ancora file memorizzati con esso, il record viene conservato ma disattivato, così download ed eliminazioni continuano a funzionare, e la risposta è `{ disabled: true, fileCount }`. Altrimenti il record viene eliminato |

## Galleria

Percorso base: `/content/gallery`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/stock/:folder` | Public | — | Elenca le foto stock di una cartella |
| GET | `/:folder` | JWT | Content.Edit or group leader | Elenca le immagini della galleria in una cartella. I leader di qualsiasi gruppo possono chiamarla senza Content.Edit |
| POST | `/requestUpload` | JWT | Content.Edit or group leader | Ottiene un URL di caricamento S3 pre-firmato per un'immagine della galleria. Corpo: `{ folder, fileName, contentType?, size? }`. I leader di qualsiasi gruppo possono chiamarla senza Content.Edit, ma solo per file `.jpg`, `.jpeg`, `.png`, `.webp` o `.gif` il cui `contentType`, quando inviato, è `image/jpeg`, `image/png`, `image/webp` o `image/gif` (altrimenti `400`); la loro immagine viene memorizzata con un nome file casuale. Restituisce un oggetto vuoto quando l'API non memorizza i file su S3 |
| POST | `/upload` | JWT | Content.Edit or group leader | Carica un'immagine della galleria nel corpo della richiesta, per le installazioni self-hosted che tengono i file su disco; quando l'API memorizza i file su S3 restituisce `400` e bisogna usare `/requestUpload`. Corpo: `{ folder, fileName, contentType, fileContents }`, con `fileContents` in base64 (al massimo 25 MB, altrimenti `400`). Restituisce `{ key }`. I leader di qualsiasi gruppo possono caricare senza Content.Edit, ma solo immagini `.jpg`, `.jpeg`, `.png`, `.webp` o `.gif` (altrimenti `400`), che vengono salvate con un nome file casuale |
| DELETE | `/:folder/:image` | JWT | Content.Edit | Elimina un'immagine della galleria |

## Bibbie

Percorso base: `/content/bibles`

Tutti gli endpoint della Bibbia sono pubblici (non richiedono autenticazione). I dati vengono recuperati da fonti esterne e memorizzati nella cache locale. Le richieste ad api.bible scadono dopo 15 secondi; un timeout restituisce **504**.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | Public | — | Elenca tutte le traduzioni della Bibbia (le recupera dalla fonte se la cache è vuota) |
| GET | `/stats?startDate=&endDate=` | Public | — | Ottiene le statistiche delle ricerche bibliche per un intervallo di date |
| GET | `/availableTranslations/:source` | Public | — | Elenca le traduzioni disponibili da una fonte (ad es. api.bible) |
| GET | `/updateTranslations` | Public | — | Sincronizza tutte le traduzioni da tutte le fonti |
| GET | `/updateTranslations/:source` | Public | — | Sincronizza le traduzioni da una fonte specifica |
| GET | `/updateCopyrights` | Public | — | Aggiorna le informazioni sul copyright per le traduzioni che ne sono prive |
| GET | `/:translationKey/updateCopyright` | Public | — | Aggiorna il copyright di una specifica traduzione |
| GET | `/:translationKey/search?query=&limit=` | Public | — | Cerca versetti in una traduzione |
| GET | `/:translationKey/books` | Public | — | Ottiene i libri di una traduzione (con cache locale) |
| GET | `/:translationKey/:bookKey/chapters` | Public | — | Ottiene i capitoli di un libro (con cache locale) |
| GET | `/:translationKey/chapters/:chapterKey/verses` | Public | — | Ottiene i versetti di un capitolo (con cache locale) |
| GET | `/:translationKey/verses/:startVerseKey-:endVerseKey` | Public | — | Ottiene il testo dei versetti di un intervallo. Registra le ricerche. Alcune traduzioni escludono la cache per motivi di licenza |

### Esempio: ottenere il testo dei versetti

```
GET /content/bibles/de4e12af7f28f599-02/verses/GEN.1.1-GEN.1.3
```

```json
[
  { "verseKey": "GEN.1.1", "content": "In the beginning God created the heavens and the earth.", "bookKey": "GEN", "chapterNumber": 1, "verseNumber": 1 },
  { "verseKey": "GEN.1.2", "content": "Now the earth was formless and empty...", "bookKey": "GEN", "chapterNumber": 1, "verseNumber": 2 },
  { "verseKey": "GEN.1.3", "content": "And God said, \"Let there be light,\" and there was light.", "bookKey": "GEN", "chapterNumber": 1, "verseNumber": 3 }
]
```

## Canti

Percorso base: `/content/songs`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/search?q=` | JWT | — | Cerca canti per query |
| GET | `/categories` | JWT | — | I nomi delle categorie di canti della chiesa, dal più usato |
| GET | `/:id` | JWT | — | Ottiene un canto tramite ID |
| GET | `/` | JWT | Content.Edit | Elenca tutti i canti |
| POST | `/` | JWT | Content.Edit | Crea o aggiorna canti (in batch). `categoryName` viene ripulito dagli spazi e troncato a 50 caratteri; un valore vuoto lo cancella |
| POST | `/import` | JWT | — | Importa canti da FreeShow (in batch) |
| DELETE | `/:id` | JWT | Content.Edit | Elimina un canto |

## Dettagli dei canti

Percorso base: `/content/songDetails`

I dettagli dei canti sono globali (non limitati alla chiesa). Rappresentano i metadati canonici dei canti condivisi tra le chiese.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/:id` | JWT | — | Ottiene i dettagli di un canto tramite ID (globale) |
| GET | `/` | JWT | — | Elenca i dettagli dei canti della chiesa. Con `?limit=&offset=&search=&category=` (anche solo uno di questi) restituisce `{ songDetails, count }`, una pagina di righe con il `songId` e il `categoryName` di ciascun canto; `category` mantiene solo i canti di quella categoria |
| POST | `/create` | JWT | — | Crea i dettagli di un canto a partire dall'ID PraiseCharts (restituisce quelli esistenti se già creati). Recupera automaticamente i metadati da PraiseCharts e MusicBrainz |
| POST | `/` | JWT | — | Crea o aggiorna i dettagli dei canti (in batch) |

## Link dei dettagli dei canti

Percorso base: `/content/songDetailLinks`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/:id` | JWT | — | Ottiene un link di dettaglio canto tramite ID |
| GET | `/songDetail/:songDetailId` | JWT | — | Ottiene tutti i link di un dettaglio canto |
| GET | `/church/:service` | JWT | Content.Edit | Elenca i link di un servizio (il valore `service` del link, come `CCLI` o `Spotify`) per ogni canto della libreria della chiesa |
| POST | `/` | JWT | Content.Edit | Crea o aggiorna link di dettagli dei canti (in batch). Recupera automaticamente i dati di MusicBrainz se collegato. `400` quando il `serviceKey` di un link `MusicBrainz` non è un ID di registrazione (un UUID). I dettagli dei canti sono condivisi tra le chiese, quindi per i chiamanti senza Server.Admin: un link esistente può essere modificato solo finché nessun canto di un'altra chiesa usa il suo dettaglio del canto (`403` altrimenti, e anche quando l'`id` è sconosciuto o il `songDetailId` non corrisponde al link memorizzato); `url` viene ricostruito sul server a partire da `service` e `serviceKey` per i servizi che l'API conosce (come `CCLI`, `Spotify` e `YouTube`); e un link per qualsiasi altro servizio, oppure con un `serviceKey` vuoto o contenente spazi, viene accettato solo su un dettaglio del canto che nessun'altra chiesa usa (altrimenti `400`) |
| DELETE | `/:id` | JWT | Content.Edit | Elimina un link di dettaglio canto. Senza Server.Admin, `403` quando il link non esiste o il suo dettaglio del canto è usato dai canti di un'altra chiesa |

## Arrangiamenti

Percorso base: `/content/arrangements`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/:id` | JWT | — | Ottiene un arrangiamento tramite ID |
| GET | `/song/:songId` | JWT | Content.Edit | Ottiene gli arrangiamenti di un canto |
| GET | `/songDetail/:songDetailId` | JWT | Content.Edit | Ottiene gli arrangiamenti di un dettaglio canto |
| GET | `/` | JWT | Content.Edit | Elenca tutti gli arrangiamenti. Aggiungi `?summary=1` per escludere i testi (usato dalle esportazioni della pagina Canti, perché l'elenco completo di una libreria grande può superare il limite di risposta di 6 MB) |
| POST | `/` | JWT | Content.Edit | Crea o aggiorna arrangiamenti (in batch) |
| POST | `/freeShow/missing` | JWT | — | Trova gli ID FreeShow che non esistono nella chiesa. Corpo: `{ freeShowIds: string[] }` |
| DELETE | `/:id` | JWT | Content.Edit | Elimina un arrangiamento (elimina anche le tonalità; elimina il canto se non restano arrangiamenti) |

## Tonalità degli arrangiamenti

Percorso base: `/content/arrangementKeys`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/presenter/:churchId/:id` | Public | — | Ottiene la tonalità di un arrangiamento con i dati completi del canto per la vista presentatore |
| GET | `/:id` | JWT | — | Ottiene una tonalità di arrangiamento tramite ID |
| GET | `/arrangement/:arrangementId` | JWT | Content.Edit | Ottiene le tonalità di un arrangiamento |
| GET | `/` | JWT | Content.Edit | Elenca tutte le tonalità degli arrangiamenti |
| POST | `/` | JWT | Content.Edit | Crea o aggiorna tonalità di arrangiamenti (in batch) |
| DELETE | `/:id` | JWT | Content.Edit | Elimina una tonalità di arrangiamento |

## Impostazioni

Percorso base: `/content/settings`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/my` | JWT | — | Ottiene le impostazioni dell'utente corrente |
| GET | `/` | JWT | Settings.Edit | Ottiene tutte le impostazioni della chiesa |
| GET | `/public/:churchId` | Public | — | Ottiene le impostazioni pubbliche di una chiesa (restituite come coppie chiave-valore) |
| GET | `/imports?type=&playlistId=&channelId=` | JWT | Settings.Edit | Elenca le impostazioni di importazione automatica delle predicazioni della chiesa. Ogni impostazione `autoImportSermons` viene restituita come `{ id, churchId, keyName, playlistId }` più il suo canale come `youtubeChannelId` o `vimeoChannelId`. Con sia `playlistId` sia `channelId`, viene restituita solo l'importazione di quella playlist e di quel canale (un array vuoto quando non ce n'è); `type` indica poi se `channelId` è un canale `youtube`, altrimenti viene trattato come canale Vimeo |
| POST | `/my` | JWT | — | Salva le impostazioni a livello utente (supporta il caricamento di immagini in base64) |
| POST | `/` | JWT | Settings.Edit | Salva le impostazioni a livello chiesa (supporta il caricamento di immagini in base64). Un batch che include l'impostazione `blogFooterHtml` richiede anche Content.Edit (`401`) |
| DELETE | `/my/:id` | JWT | — | Elimina un'impostazione utente |

## Anteprima

Percorso base: `/content/preview`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/data/:key` | Public | — | Carica i dati di anteprima dello streaming per una chiesa tramite la chiave del sottodominio (schede, link, servizi, predicazioni) |

## Galleria (foto stock)

Percorso base: `/content/stock`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| POST | `/search` | Public | — | Cerca foto stock su Pexels. Corpo: `{ term: "church" }` |

## PraiseCharts

Percorso base: `/content/praiseCharts`

Integrazione con PraiseCharts per la scoperta di canti di lode e il download degli spartiti.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/raw/:id` | JWT | — | Ottiene i dati grezzi di PraiseCharts per un canto. Restituisce `{}` quando PraiseCharts non ha corrispondenze |
| GET | `/hasAccount` | JWT | — | Verifica se l'utente ha un account PraiseCharts collegato |
| GET | `/search?q=` | JWT | — | Cerca nel catalogo PraiseCharts |
| GET | `/products/:id?keys=` | JWT | — | Ottiene i prodotti di un canto (dalla libreria se autenticato, altrimenti dal catalogo). Restituisce `[]` quando non ci sono corrispondenze |
| GET | `/arrangement/raw/:id?keys=` | JWT | — | Ottiene i dati grezzi dell'arrangiamento dalla libreria |
| GET | `/download?skus=&keys=&file_name=` | JWT | — | Scarica un file da PraiseCharts (PDF o ZIP). Restituisce `{ redirectUrl }` |
| GET | `/authUrl?returnUrl=` | Public | — | Ottiene l'URL di autorizzazione OAuth per PraiseCharts |
| GET | `/access?verifier=&token=&secret=` | JWT | — | Scambia il verificatore OAuth con un token di accesso e lo salva nelle impostazioni utente |
| GET | `/library` | JWT | — | Sfoglia la libreria PraiseCharts dell'utente |

## Supporto

Percorso base: `/content/support`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| POST | `/createAudio` | Public | — | Converte SSML in audio MP3 con AWS Polly. Corpo: `{ ssml: "<speak>...</speak>" }` |

## Pagine correlate

- [Architettura del website builder](../../architecture/website-builder.md) -- Come pagine, sezioni, elementi, articoli e reindirizzamenti si integrano tra le applicazioni
- [Registrazioni agli eventi](../../architecture/registrations.md) -- Modello dei dati, prezzi, capienza, pagamenti, rimborsi e flussi della lista d'attesa dietro gli endpoint delle registrazioni
- [Archiviazione propria](../../architecture/byos-storage.md) -- I provider di archiviazione dietro `/content/storage` e i flussi di caricamento e download dei file
- [Endpoint di Membership](./membership.md) -- Persone, chiese, gruppi, ruoli, permessi
- [Endpoint di Presenze](./attendance.md) -- Monitoraggio dei servizi e delle visite
- [Autenticazione e permessi](./authentication.md) -- Flusso di accesso, JWT, modello dei permessi
- [Struttura del modulo](../module-structure.md) -- Schemi di organizzazione del codice
