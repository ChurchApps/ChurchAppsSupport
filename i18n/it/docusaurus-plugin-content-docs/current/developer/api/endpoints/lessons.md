---
title: "Endpoint dell'API Lessons"
description: "Riferimento degli endpoint dell'API Lessons dietro Lessons.church: programmi, studi, lezioni, feed delle venue, playlist, file, aule e pianificazioni."
---

# Endpoint dell'API Lessons

<div class="article-intro">

L'API Lessons (LessonsApi) è il backend di [Lessons.church](https://lessons.church). Contiene la libreria dei curricula (programmi, studi, lezioni e le relative venue), i file e i video collegati, e le aule e le pianificazioni di ogni chiesa. È un servizio separato dall'API principale di ChurchApps: ha un proprio URL di base e un proprio database, e le sue route non hanno un prefisso di modulo (`/programs`, non `/lessons/programs`).

</div>

## URL di Base

| Ambiente | URL |
|----------|-----|
| Sviluppo locale | `http://localhost:8090` |
| Produzione | `https://api.lessons.church` |

I percorsi di questa pagina vengono aggiunti direttamente all'URL di base, per esempio `https://api.lessons.church/programs/public`. Non esiste un'istanza di demo o di staging ospitata di questo servizio.

L'API principale non serve queste route. L'unico ponte è il suo [server MCP](../mcp.md): una `api_call` il cui percorso inizia con `/lessons/` viene inoltrata a questo servizio con quel prefisso rimosso (`/lessons/programs/public` raggiunge `/programs/public`), usando un JWT di 15 minuti firmato per l'utente chiamante.

## Autenticazione e Permessi

Il servizio accetta lo stesso JWT emesso dall'API principale. Verifica il token `Authorization: Bearer` con il segreto JWT condiviso e legge utente, chiesa, ID dei gruppi e permessi direttamente dal token. Non ha un proprio endpoint di login, quindi l'accesso va fatto tramite l'API principale (vedi [Autenticazione e permessi](./authentication.md)) e il token va inviato qui. Le chiavi API (`cak_...`) non vengono accettate direttamente; per quelle usi il ponte MCP indicato sopra.

La colonna **Auth** significa:

- **Pubblico** — il gestore viene eseguito in modo anonimo. Non serve alcun token.
- **JWT** — invii il JWT come bearer token. Il gestore legge il chiamante dal token e limita il suo lavoro alla chiesa del token.

Vengono verificati due permessi. Entrambi sono semplici confronti di stringhe con la lista dei permessi del token; non esiste alcuna scorciatoia per gli amministratori di dominio, quindi il token deve contenere il permesso stesso.

| Permesso | Memorizzato come (API / tipo di contenuto / azione) | Usato per |
|----------|------------------------------------------------------|-----------|
| `Lessons.Edit` | `LessonsApi` / `Lessons` / `Edit` | Creazione dei curricula: programmi, studi, lezioni, venue, sezioni, ruoli, azioni, bundle, risorse, file, video, add-on, piani annuali, fornitori |
| `Schedules.Edit` | `LessonsApi` / `Schedules` / `Edit` | Le aule, le pianificazioni, le personalizzazioni e i fornitori esterni della chiesa. Nell'editor dei ruoli compare come **Modifica pianificazioni** nel gruppo **Lessons** |

Un controllo di permesso non superato restituisce `401` con un oggetto vuoto. Questo servizio non usa `403`.

## Convenzioni delle Richieste

- **Content-Type:** i body di richiesta e risposta sono `application/json`
- **Ambito della chiesa:** le route autenticate ricavano la chiesa dal token. Le route `public` che richiedono una chiesa la ricevono nel percorso (`/classrooms/public/church/:churchId`)
- **Salvataggi batch:** ogni `POST` che salva una risorsa accetta un **array**. Gli elementi senza `id` vengono creati e ricevono un ID generato di 11 caratteri; gli elementi con `id` vengono aggiornati. Gli aggiornamenti toccano solo le righe che appartengono alla chiesa del chiamante
- **Immagini:** il campo `image` di programmi, studi, lezioni e add-on accetta un URL `data:image/...` al salvataggio. Il server memorizza l'immagine (come file `.png`) e sostituisce il campo con il suo URL
- **Errori:** gli errori non gestiti e le route sconosciute restituiscono `{ error: { message, status, timestamp, path } }`. Un gestore che legge un parametro di query obbligatorio (come `ids`) senza trovarlo fallisce in questo modo con un `500`

## Gerarchia dei Contenuti

I curricula sono annidati. Un **fornitore** (l'organizzazione editrice, di proprietà di una chiesa) possiede **programmi**; un programma ha **studi**; uno studio ha **lezioni**. Una lezione ha **venue**, varianti con nome della lezione, ciascuna con i propri contenuti. Una venue è divisa in **sezioni**, una sezione in **ruoli** con nome, e un ruolo in **azioni** ordinate. Un'azione ha un `actionType` (il codice gestisce in modo speciale `Say`, `Do`, `Play`, `Download` e `Add-on`) e può puntare a una risorsa, a un asset, a un video esterno o a un add-on. Per questo la maggior parte delle route è indicizzata dall'ID del genitore: `/studies/program/:programId`, `/lessons/study/:studyId`, `/venues/lesson/:lessonId`, `/sections/venue/:venueId`, `/roles/section/:sectionId`, `/actions/role/:roleId`.

I media dipendono dallo stesso albero. Un **bundle** è collegato a un elemento di contenuto come un programma, uno studio o una lezione (`contentType` più `contentId`) e viene compresso in un unico download. Un bundle contiene **risorse**; una risorsa ha **varianti** (versioni alternative dell'intera risorsa, come la copia `WEBM` generata per i player) e **asset** (singoli file ordinati all'interno della risorsa), ciascuno con rimando a un record **file**. I **video esterni** sono video ospitati da un fornitore video esterno (il codice si integra con Vimeo), e gli **add-on** sono un catalogo condiviso di elementi extra a cui un'azione può fare riferimento.

Dal lato di chi li usa, una chiesa ha delle **aule**; ogni aula ha **pianificazioni** datate che puntano a una venue, oppure a una lezione di un **fornitore esterno** (un catalogo di terze parti registrato dalla chiesa). Le **personalizzazioni** permettono a una chiesa di nascondere o riordinare sezioni, ruoli e azioni di una venue senza modificare i contenuti dell'editore. I **piani annuali** sono l'elenco ordinato di settimane di un editore, ognuna collegata a una lezione.

## Che Cosa Significa "Pubblico"

Le route con `public` nel percorso vengono eseguite in modo anonimo e saltano il filtro sulla chiesa. Se filtrino anche in base a un flag di pubblicazione dipende dal livello:

- **Programmi, studi, lezioni e piani annuali** hanno un flag `live`, e le loro route `public` restituiscono solo le righe in cui `live` è vero (l'unica eccezione è indicata in `GET /lessons/public/tree`). Le route che partono dall'elenco completo dei programmi (l'elenco stesso dei programmi, gli alberi della libreria e del catalogo, e l'esportazione per la ricerca) richiedono anche che il fornitore del programma sia `live`.
- **Venue, sezioni, ruoli, azioni, add-on, video esterni, fornitori, aule, pianificazioni e personalizzazioni** non vengono filtrati in base a un flag di pubblicazione. Le loro route `public` restituiscono le righe per ID o per ID del genitore così come sono. Le route dei feed e delle playlist fanno eccezione: verificano che la lezione genitore (e, per i feed, lo studio) sia `live`, come indicato in ogni riga.

Le sezioni che seguono iniziano con le route che le app leggono in modo anonimo (dai programmi fino alle azioni, poi add-on, piani annuali, fornitori e ricerca), proseguono con le risorse di creazione (bundle, risorse, file, video, download), poi con le risorse lato chiesa (aule, pianificazioni, personalizzazioni, fornitori esterni) e terminano con le route interne e di manutenzione.

## Programmi

Percorso base: `/programs`

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| GET | `/public` | Public | — | Elenca i programmi live il cui fornitore è anch'esso live, ordinati per `sort` |
| GET | `/public/:id` | Public | — | Ottiene un programma live per ID |
| GET | `/public/slug/:slug` | Public | — | Ottiene un programma live per slug. Restituisce `{}` quando nessun programma live ha quello slug |
| GET | `/public/tree` | Public | — | L'intera libreria live come albero per i player: `{ treeLabels: ["Program", "Study", "Lesson", "Playlist"], playlists }`. Ogni nodo è `{ id, name, description, image, children }`; i nodi venue in fondo contengono `apiUrl` (`/venues/playlistNew/:venueId`) invece dei figli |
| GET | `/` | JWT | Lessons.Edit | Elenca i programmi della chiesa, live o no |
| GET | `/:id` | JWT | — | Ottiene uno dei programmi della chiesa per ID |
| GET | `/provider/:providerId` | JWT | Lessons.Edit | Elenca i programmi della chiesa per un fornitore |
| POST | `/` | JWT | Lessons.Edit | Crea o aggiorna i programmi (batch). Ogni elemento: `{ id?, name, slug, image, shortDescription, description, videoEmbedUrl, live, aboutSection, age, sort }`. Un nuovo programma viene collegato automaticamente al fornitore della chiesa; un `providerId` nel body viene ignorato. 404 se un `id` esistente inviato con una nuova immagine non appartiene alla chiesa |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina un programma. 404 se non appartiene alla chiesa; 400 con `{ errors }` finché ha ancora studi o file. Restituisce `{ id }` |

### Esempio: elencare i programmi pubblici

```
GET https://api.lessons.church/programs/public
```

```json
[
  {
    "id": "aBcD3fGh1jK",
    "churchId": "L8fupS4MSOo",
    "providerId": "CMCkovCA00e",
    "name": "Example Program",
    "slug": "example-program",
    "image": "https://content.example.org/programs/aBcD3fGh1jK.png?dt=1700000000000",
    "shortDescription": "A one-line summary",
    "description": "A longer description",
    "videoEmbedUrl": "",
    "live": true,
    "aboutSection": "",
    "age": "Elementary",
    "sort": 1
  }
]
```

## Studi

Percorso base: `/studies`

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| GET | `/public` | Public | — | Elenca tutti gli studi live |
| GET | `/public/:id` | Public | — | Ottiene uno studio live per ID |
| GET | `/public/ids?ids=` | Public | — | Studi live per gli ID separati da virgola. `ids` è obbligatorio |
| GET | `/public/program/:programId` | Public | — | Studi live di un programma, ordinati per `sort`. Ogni riga ha un `lessonCount`, che conta ogni lezione dello studio, live o no |
| GET | `/public/programs?ids=` | Public | — | Studi live per gli ID di programma separati da virgola, ordinati per `sort`. Restituisce `[]` quando manca `ids` |
| GET | `/public/slug/:programId/:slug` | Public | — | Ottiene uno studio live per ID di programma e slug. Restituisce `{}` quando nessuno corrisponde |
| GET | `/` | JWT | Lessons.Edit | Elenca gli studi della chiesa, ordinati per `sort` |
| GET | `/:id` | JWT | — | Ottiene uno degli studi della chiesa per ID |
| GET | `/program/:programId` | JWT | Lessons.Edit | Gli studi della chiesa in un programma, live o no, ordinati per `sort` |
| POST | `/` | JWT | Lessons.Edit | Crea o aggiorna gli studi (batch). Ogni elemento: `{ id?, programId, name, slug, image, shortDescription, description, videoEmbedUrl, sort, live }`. 404 se `programId`, oppure un `id` esistente inviato con una nuova immagine, non appartiene alla chiesa. `programId` viene memorizzato solo alla creazione; un aggiornamento non sposta uno studio |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina uno studio. 404 se non appartiene alla chiesa; 400 con `{ errors }` finché ha ancora lezioni o file. Restituisce `{ id }` |

## Categorie di Studi

Percorso base: `/studyCategories`

Le righe di categoria raggruppano gli studi di un programma sotto intestazioni con nome. Ogni riga è `{ id, programId, studyId, categoryName, sort }`.

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| GET | `/public/program/:programId` | Public | — | Tutte le righe di categoria di un programma, ordinate per `sort`. Non viene applicato alcun filtro `live` |
| GET | `/categoryNames/:programId` | JWT | Lessons.Edit | I nomi di categoria distinti usati in un programma, come array ordinato di stringhe |
| GET | `/:programId?categoryName=` | JWT | Lessons.Edit | Le righe di una categoria in un programma, ordinate per `sort` |
| POST | `/` | JWT | Lessons.Edit | Crea o aggiorna le righe di categoria (batch). Ogni `programId` e `studyId` deve appartenere alla chiesa, altrimenti 404. Dopo il salvataggio, la categoria indicata nel primo elemento viene rinumerata da 0 nell'ordine attuale |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina una riga di categoria. 404 se non esiste o se il suo programma non appartiene alla chiesa |

## Lezioni

Percorso base: `/lessons`

I "dati espansi della lezione" indicati di seguito sono `{ lesson, study, program, venues, bundles, resources, externalVideos, addOns }`, dove ogni venue porta le proprie `sections`, ogni sezione i propri `roles` e ogni ruolo le proprie `actions`; bundle e add-on portano il loro `file`, e le risorse portano le proprie `variants` e `assets` con i file.

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| GET | `/public/tree?providerId=` | Public | — | Il catalogo come JSON annidato: `{ programs: [{ id, name, description, image, studies: [{ ..., lessons: [{ ..., venues: [{ id, name, apiUrl }] }] }] }] }`. I nomi delle lezioni sono `name: title`; le lezioni portano anche `bottomLine`, `verse`, `parentQuestion` e `parentNote`, e l'`apiUrl` di ogni venue è l'URL assoluto del suo `/venues/public/feed/:id`. Sono restituiti solo studi e lezioni live. Senza `providerId` i programmi sono quelli live con un fornitore live; con `providerId` viene restituito ogni programma di quel fornitore e il flag `live` del programma non viene verificato |
| GET | `/public/actionTree?providerId=` | Public | — | Lo stesso albero, fino alle azioni: programmi, studi, lezioni, venue, sezioni, poi `actions` come `{ id, name, actionType, roleName }` (`name` sono i primi 50 caratteri del contenuto dell'azione). I rami senza azioni vengono esclusi. `providerId` si comporta come in `/public/tree` |
| GET | `/public/:id` | Public | — | Dati espansi della lezione per una lezione live. 404 se la lezione o il suo studio non sono live |
| GET | `/public/ids?ids=` | Public | — | Lezioni live per gli ID separati da virgola. `ids` è obbligatorio |
| GET | `/public/slug/:programSlug/:studySlug/:slug` | Public | — | Dati espansi della lezione, trovata tramite i tre slug. Restituisce `{}` quando programma, studio o lezione mancano o non sono live |
| GET | `/public/slugAlt/:programSlug/:studySlug/:slug` | Public | — | La stessa ricerca, restituita come `{ venues }` con ogni venue nel formato del feed (vedi `/venues/public/feed/:id`). I link video scaduti vengono prima aggiornati. Restituisce `{}` quando nulla di live corrisponde |
| GET | `/public/studies?ids=` | Public | — | Lezioni live per gli ID di studio separati da virgola, ordinate per `sort`. Restituisce `[]` quando manca `ids` |
| GET | `/public/study/:studyId` | Public | — | Lezioni live di uno studio, ordinate per `sort` |
| GET | `/` | JWT | Lessons.Edit | Elenca le lezioni della chiesa, ordinate per `sort` |
| GET | `/:id` | JWT | — | Ottiene una delle lezioni della chiesa per ID |
| GET | `/study/:studyId` | JWT | Lessons.Edit | Le lezioni della chiesa in uno studio, live o no, ordinate per `sort` |
| POST | `/` | JWT | Lessons.Edit | Crea o aggiorna le lezioni (batch). Ogni elemento: `{ id?, studyId, name, slug, title, sort, image, live, description, videoEmbedUrl, bottomLine, verse, parentQuestion, parentNote }`. 404 se `studyId`, oppure un `id` esistente inviato con una nuova immagine, non appartiene alla chiesa |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina una lezione. 404 se non appartiene alla chiesa; 400 con `{ errors }` finché ha ancora file. Restituisce `{ id }` |

### Esempio: caricare il catalogo pubblico

```
GET https://api.lessons.church/lessons/public/tree
```

```json
{
  "programs": [
    {
      "id": "aBcD3fGh1jK",
      "name": "Example Program",
      "description": "A one-line summary",
      "image": "https://content.example.org/programs/aBcD3fGh1jK.png",
      "studies": [
        {
          "id": "mNoP4qRs5tU",
          "name": "Example Study",
          "description": "",
          "image": "",
          "lessons": [
            {
              "id": "vWxY6zAb7cD",
              "name": "Week 1: Example Lesson",
              "description": "",
              "image": "",
              "bottomLine": "",
              "verse": "",
              "parentQuestion": "",
              "parentNote": "",
              "venues": [
                {
                  "id": "eFgH8iJk9lM",
                  "name": "Classroom",
                  "apiUrl": "https://api.lessons.church/venues/public/feed/eFgH8iJk9lM"
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

## Venue

Percorso base: `/venues`

Le venue portano i due formati usati dai player. Il **feed** (`/public/feed/:id`) è il copione completo dell'insegnamento con i file. Le **playlist** (`/playlist/:venueId`, `/playlistNew/:venueId`) contengono solo ciò che viene riprodotto sullo schermo: le azioni `Play` e `Add-on`, in ordine.

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| GET | `/public/:id` | Public | — | Una venue con le sue `sections`, ciascuna con `roles`, ciascuno con `actions`. 404 se la venue non esiste. Il flag `live` della lezione non viene verificato |
| GET | `/public/lesson/:lessonId` | Public | — | Ogni venue di una lezione, ordinata per `sort`, annidata allo stesso modo. Il flag `live` della lezione non viene verificato |
| GET | `/public/feed/:id` | Public | — | Il feed della venue: `{ id, name, lessonId, lessonName, lessonDescription, lessonImage, bottomLine, verse, parentQuestion, parentNote, studyName, studySlug, programName, programSlug, programAbout, downloads, sections }`. Ogni sezione è `{ id, name, sort, materials, actions }` e ogni azione `{ id, actionType, content, sort, roleId, role, files }`. I tipi di azione sono in minuscolo, le azioni `Download` vengono escluse dalle sezioni e le azioni `Add-on` sono riportate come `play`. 404 se la venue non esiste o se la sua lezione o il suo studio non sono live |
| GET | `/public/actions/:id` | Public | — | Un riepilogo per i selettori: `{ venueName, sections: [{ id, name, actions: [{ id, name, actionType, roleName, seconds }] }] }`. `name` sono i primi 50 caratteri del contenuto dell'azione, `seconds` è una durata stimata, e le sezioni senza azioni vengono escluse. 404 se la venue non esiste |
| GET | `/public/planItems/:id` | Public | — | La venue come elementi di un piano di culto: `{ venueName, items }` con un elemento `header` i cui `children` sono un elemento `lessonSection` per sezione, ciascuno con `seconds` stimati. 404 se la venue non esiste |
| GET | `/public/images?ids=` | Public | — | `[{ venueId, lessonImage }]` per gli ID di venue separati da virgola. Restituisce `[]` quando manca `ids` |
| GET | `/playlist/:venueId?resolution=&mode=` | Public | — | Playlist raggruppata per sezione: `{ messages: [{ name, files: [{ name, url, seconds, loopVideo, thumbnail }] }], lessonName, lessonTitle, lessonImage, lessonDescription, venueName }`. `resolution=1080` seleziona i link video a 1080p (altrimenti 720p); `mode=web` restituisce i video come riferimenti `provider:videoId` invece dei link ai file. I file in loop e i file di durata sconosciuta ricevono `seconds: 3600`. 404 se la venue non esiste o se la sua lezione non è live. Registra un download della playlist per la lezione, una volta per indirizzo IP al giorno |
| GET | `/playlistNew/:venueId?resolution=&mode=` | Public | — | Lo stesso contenuto nel formato a diapositive: `{ id, name, prefetch, playOrder, messages: [{ name, thumbnail, slides }] }`, un messaggio per ogni azione riproducibile. Stessi parametri, regole 404 e registrazione dei download di `/playlist/:venueId` |
| GET | `/` | JWT | Lessons.Edit | Elenca le venue della chiesa, ordinate per `sort` |
| GET | `/:id` | JWT | — | Ottiene una delle venue della chiesa per ID |
| GET | `/lesson/:lessonId` | JWT | Lessons.Edit | Le venue della chiesa per una lezione, ordinate per `sort` |
| GET | `/names/classroom/:classroomId` | JWT | — | I nomi distinti delle venue delle lezioni pianificate in una delle aule della chiesa, come array ordinato di stringhe |
| GET | `/timeline?venueIds=` | JWT | — | Schede della timeline per gli ID di venue separati da virgola: `[{ postType: "venue", postId, studyName, name, description, image, slug }]`, dove `slug` è il percorso `/program/study/lesson` della lezione. Non limitato alla chiesa del chiamante. Restituisce `[]` quando manca `venueIds` |
| POST | `/` | JWT | Lessons.Edit | Crea o aggiorna le venue (batch). Ogni elemento: `{ id?, lessonId, name, sort }`. 404 se `lessonId` non appartiene alla chiesa |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina una venue insieme alle sue sezioni, ai relativi ruoli e alle loro azioni. Restituisce `{}` |

## Sezioni

Percorso base: `/sections`

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| GET | `/public/venue/:venueId` | Public | — | Le sezioni di una venue, ordinate per `sort` |
| GET | `/public/lesson/:lessonId` | Public | — | Le sezioni di ogni venue di una lezione, ordinate per `sort` |
| GET | `/public/feed/:id` | Public | — | Una sezione in formato feed: `{ section, lessonId, lessonName, lessonDescription, lessonImage, venueName, studyName, programName }`, dove `section` contiene le sue azioni e i relativi file. Restituisce un corpo vuoto quando la sezione non esiste. Fallisce con un `500` se la lezione, lo studio o il programma della sezione non sono live |
| GET | `/venue/:venueId` | JWT | Lessons.Edit | Le sezioni della chiesa per una venue, ordinate per `sort` |
| GET | `/copy/:sourceSectionId/:destVenueId` | JWT | Lessons.Edit | Copia una sezione, con i suoi ruoli e le sue azioni, in un'altra venue. È una `GET` che scrive. 401 con `{ errors }` a meno che sia la sezione di origine sia la venue di destinazione non appartengano alla chiesa. Restituisce `[]` |
| POST | `/` | JWT | Lessons.Edit | Crea o aggiorna le sezioni (batch). Ogni elemento: `{ id?, lessonId, venueId, name, sort, materials }`. 404 se `venueId` o `lessonId` non appartengono alla chiesa |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina una sezione insieme ai suoi ruoli e alle loro azioni. Restituisce `{}` |

## Ruoli

Percorso base: `/roles`

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| GET | `/public/lesson/:lessonId` | Public | — | I ruoli di ogni sezione di una lezione, ordinati per `sort` |
| GET | `/:id` | Public | — | Ottiene un ruolo per ID. Questa route è anonima e non limitata alla chiesa, anche se il suo percorso non contiene il segmento `public` |
| GET | `/section/:sectionId` | JWT | Lessons.Edit | I ruoli della chiesa per una sezione, ordinati per `sort` |
| POST | `/` | JWT | Lessons.Edit | Crea o aggiorna i ruoli (batch). Ogni elemento: `{ id?, lessonId, sectionId, name, sort }`. 404 se `sectionId` o `lessonId` non appartengono alla chiesa |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina un ruolo. Le sue azioni non vengono eliminate insieme ad esso. Restituisce `{}` |

## Azioni

Percorso base: `/actions`

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| GET | `/public/lesson/:lessonId` | Public | — | Ogni azione di una lezione, ordinata per `sort` |
| GET | `/public/feed/:id` | Public | — | Un'azione in formato feed: `{ action, sectionId, sectionName, lessonId, lessonName, lessonDescription, lessonImage, venueName, studyName, programName, roleName }`, dove `action` contiene i suoi `files` riproducibili. Restituisce un corpo vuoto quando l'azione, il suo ruolo o la sua sezione non esistono. Fallisce con un `500` se la lezione, lo studio o il programma non sono live |
| GET | `/:id` | JWT | — | Ottiene un'azione per ID. 404 se non esiste o appartiene a un'altra chiesa |
| GET | `/role/:roleId` | JWT | Lessons.Edit | Le azioni della chiesa per un ruolo, ordinate per `sort` |
| POST | `/` | JWT | Lessons.Edit | Crea o aggiorna le azioni (batch). Ogni elemento: `{ id?, lessonId, roleId, actionType, content, sort, resourceId, assetId, externalVideoId, addOnId }`. 404 se `roleId`, `lessonId`, `resourceId`, `assetId` o `externalVideoId` non appartengono alla chiesa. `addOnId` non viene verificato perché gli add-on sono un catalogo condiviso |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina un'azione. Restituisce `{}` |

## Add-on

Percorso base: `/addOns`

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| GET | `/public` | Public | — | Ogni add-on di ogni chiesa, ordinato per `category` e poi per `name`. Gli add-on con un video riportano anche la sua `seconds` |
| GET | `/public/:id` | Public | — | Un add-on con il suo `video` (il record del video esterno), `seconds` e `file`, quando ne ha. Restituisce un corpo vuoto quando l'add-on non esiste |
| GET | `/` | JWT | Lessons.Edit | Elenca gli add-on della chiesa, ordinati per `category` e poi per `name` |
| GET | `/:id` | JWT | — | Ottiene un add-on per ID. Non limitato alla chiesa del chiamante |
| POST | `/` | JWT | Lessons.Edit | Crea o aggiorna gli add-on (batch). Ogni elemento: `{ id?, providerId, category, name, image, addOnType, fileId }`. 404 se un `id` esistente inviato con una nuova immagine non appartiene alla chiesa |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina un add-on. Restituisce `{}` |

## Piani Annuali

Percorso base: `/yearPlans`

Un piano annuale è `{ id, name, slug, programId, venuePreference, startMonth, sort, live, weeks }`. Ogni settimana è `{ week, lessonId, externalProviderId, programId, studyId, venueId, studyName, lessonName, venueName, anchor }`. In lettura, i valori vuoti di `programId`, `studyId`, `studyName`, `lessonName`, `venueId` e `venueName` vengono riempiti a partire dalla lezione. Una venue vuota viene scelta tra quelle della lezione: la prima il cui nome corrisponde a `venuePreference` (un elenco di nomi separati da virgola, provato prima con corrispondenze esatte e poi parziali), oppure la prima venue della lezione.

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| GET | `/public` | Public | — | I piani annuali live con le loro settimane, ordinati per `sort` e poi per `name`. I nomi vengono riempiti solo a partire da lezioni e studi live |
| GET | `/public/:id` | Public | — | Un piano annuale live con le sue settimane. 404 se non esiste o non è live |
| GET | `/` | JWT | Lessons.Edit | I piani annuali della chiesa con le loro settimane, live o no |
| GET | `/:id` | JWT | Lessons.Edit | Uno dei piani annuali della chiesa con le sue settimane. 404 se non appartiene alla chiesa |
| POST | `/` | JWT | Lessons.Edit | Crea o aggiorna i piani annuali (batch). Quando un elemento include `weeks`, le settimane esistenti del piano vengono eliminate e sostituite con quell'elenco; ometta `weeks` per conservarle. 404 se un `id` esistente non appartiene alla chiesa |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina un piano annuale e le sue settimane. Restituisce `{}` |

## Fornitori

Percorso base: `/providers`

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| GET | `/public` | Public | — | Elenca ogni fornitore. Il flag `live` del fornitore non viene applicato qui |
| GET | `/public/:id` | Public | — | Ottiene un fornitore per ID. Il flag `live` del fornitore non viene applicato qui |
| GET | `/stats` | Public | — | Totali della libreria: `{ providers, studies, lessons }`, che conteggiano tutti i fornitori, gli studi live e le lezioni live |
| GET | `/` | JWT | — | Elenca i fornitori della chiesa |
| GET | `/:id` | JWT | — | Ottiene uno dei fornitori della chiesa per ID |
| POST | `/` | JWT | Lessons.Edit | Crea o aggiorna i fornitori (batch). Viene memorizzato solo `name`; `live` non può essere impostato da questa route |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina un fornitore. Restituisce `{}` |

## Ricerca

Percorso base: `/search`

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| GET | `/export` | Public | — | Un array piatto con un documento di ricerca per ogni programma live (con un fornitore live), studio live e lezione live, per costruire un indice di ricerca lato client. Ogni documento: `{ id, type, name, description, slug, image, age, programName, programSlug, studyName, studySlug, lessonSlug, categories, lessonCount }`. `type` è `program`, `study` oppure `lesson`, e `id` ne è prefissato (`lesson-...`). `categories` sono i nomi di categoria dello studio uniti da virgole |

## Bundle

Percorso base: `/bundles`

Un bundle è collegato a un solo elemento di contenuto (`contentType` più `contentId`, come un programma, uno studio o una lezione) e viene consegnato come un unico file zip. Salvare un bundle, o modificare qualcosa al suo interno, lo contrassegna come `pendingUpdate`; un'attività pianificata, eseguita ogni cinque minuti, ricostruisce lo zip dei bundle contrassegnati. Le route della coda qui sotto permettono a un autore di ispezionare e sollecitare quell'attività per la propria chiesa.

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| GET | `/:id` | JWT | Lessons.Edit | Ottiene uno dei bundle della chiesa per ID |
| GET | `/available?programId=&studyId=` | JWT | Lessons.Edit | I bundle della chiesa collegati al programma o allo studio indicati, per scegliere dove va una risorsa. Vengono letti entrambi i parametri; invii `studyId=` vuoto per confrontare solo il programma |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | I bundle della chiesa collegati a un elemento di contenuto, ordinati per `name` |
| GET | `/zip` | JWT | Lessons.Edit | Ricostruisce subito lo zip di fino a cinque bundle contrassegnati della chiesa, invece di attendere l'attività pianificata. Restituisce `[]` |
| GET | `/queue/health` | JWT | Lessons.Edit | Stato della coda degli zip per la chiesa: `{ status, queueDepth, totalBundles, stuckBundles, stuckBundleIds, timestamp, metrics: { queueUtilization, recommendedAction } }`. `status` è `WARNING` quando un bundle contrassegnato risulta bloccato (il suo `dateModified` manca o ha più di un'ora), `HIGH_LOAD` quando sono contrassegnati più di 10 bundle, altrimenti `HEALTHY`. Esamina fino a 50 bundle contrassegnati |
| POST | `/` | JWT | Lessons.Edit | Crea o aggiorna i bundle (batch). Ogni elemento: `{ id?, contentType, contentId, name }`. Ogni bundle salvato viene contrassegnato per la creazione dello zip |
| POST | `/:id/rezip` | JWT | Lessons.Edit | Contrassegna uno dei bundle della chiesa per la creazione dello zip. Restituisce `{ id, pendingUpdate: true }` |
| POST | `/queue/clear-stuck` | JWT | Lessons.Edit | Rimuove il flag `pendingUpdate` dai bundle bloccati della chiesa (stesso test di `/queue/health`, fino a 100 alla volta) senza creare lo zip. Restituisce `{ clearedCount, clearedBundleIds, timestamp }` |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina un bundle insieme alle sue risorse, alle loro varianti e asset, e ai file memorizzati. Restituisce `{}` |

## Risorse

Percorso base: `/resources`

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| GET | `/:id` | JWT | Lessons.Edit | Ottiene una delle risorse della chiesa per ID |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | Le risorse nei bundle della chiesa per un elemento di contenuto, ordinate per `name` |
| POST | `/` | JWT | Lessons.Edit | Crea o aggiorna le risorse (batch). Ogni elemento: `{ id?, bundleId, name, category, loopVideo }`. 404 se `bundleId` non appartiene alla chiesa. Spostare una risorsa in un bundle di un contenuto diverso sposta anche i suoi file memorizzati, e i bundle coinvolti vengono contrassegnati per la creazione dello zip |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina una risorsa insieme alle sue varianti, agli asset e ai relativi file memorizzati, e contrassegna il suo bundle per la creazione dello zip. Restituisce `{}` |

## Varianti

Percorso base: `/variants`

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| GET | `/:id` | JWT | Lessons.Edit | Ottiene una delle varianti della chiesa per ID |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | Le varianti della chiesa per ogni risorsa di un elemento di contenuto, ordinate per `name` |
| GET | `/resourceId/:resourceId` | JWT | Lessons.Edit | Le varianti della chiesa per una risorsa, ordinate per `name` |
| GET | `/createWebms` | JWT | Lessons.Edit | Manutenzione. Avvia una transcodifica WEBM per ogni risorsa, in qualsiasi chiesa, che ha una variante MP4 e non ha ancora una variante `WEBM`. Restituisce `{}` |
| POST | `/` | JWT | Lessons.Edit | Crea o aggiorna le varianti (batch). Ogni elemento: `{ id?, resourceId, fileId, name, downloadDefault, playerDefault, hidden }`. 404 se `resourceId` non appartiene alla chiesa. Contrassegna il bundle per la creazione dello zip e avvia una transcodifica WEBM quando la risorsa ha un MP4 e nessuna variante `WEBM` |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina una variante e il suo file memorizzato, e contrassegna il bundle per la creazione dello zip. Restituisce `{}` |

## Asset

Percorso base: `/assets`

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| GET | `/:id` | JWT | Lessons.Edit | Ottiene uno degli asset della chiesa per ID |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | Gli asset della chiesa per ogni risorsa di un elemento di contenuto, ordinati per `sort` |
| GET | `/resourceId/:resourceId` | JWT | Lessons.Edit | Gli asset della chiesa per una risorsa, ordinati per `sort` |
| GET | `/resourceIds?resourceIds=` | JWT | Lessons.Edit | Gli asset della chiesa per gli ID di risorsa separati da virgola, ordinati per `sort`. `resourceIds` è obbligatorio |
| POST | `/` | JWT | Lessons.Edit | Crea o aggiorna gli asset (batch). Ogni elemento: `{ id?, resourceId, fileId, name, sort }`. 404 se `resourceId` non appartiene alla chiesa. Contrassegna il bundle per la creazione dello zip |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina un asset e il suo file memorizzato, e contrassegna il bundle per la creazione dello zip. Restituisce `{}` |

## File

Percorso base: `/files`

Un record di file è `{ id, fileName, contentPath, fileType, size, seconds, dateModified, thumbPath }`. `contentPath` è l'URL del file ed è impostato dal server. Ci sono due modi per aggiungere un file: inviare il suo contenuto in linea a `POST /`, oppure chiedere una destinazione di caricamento con una delle route `postUrl`, caricare direttamente nello storage, e poi inviare con `POST /` il record senza `fileContents`.

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| GET | `/` | JWT | — | Elenca i record dei file della chiesa |
| GET | `/:id` | JWT | — | Ottiene uno dei record dei file della chiesa per ID |
| GET | `/cleanup` | JWT | Lessons.Edit | Manutenzione. Elimina i record dei file della chiesa a cui nessun bundle, asset o variante fa riferimento, poi rimuove gli oggetti memorizzati nelle cartelle dei file della chiesa a cui nessun record rimasto fa riferimento. Restituisce `{ paths }`, i percorsi di storage rimossi |
| POST | `/` | JWT | Lessons.Edit | Crea o aggiorna i record dei file (batch). Ogni elemento: `{ id?, fileName, fileType, size, seconds, thumbPath, resourceId, contentType, contentId, fileContents }`. Con `resourceId` il file viene archiviato sotto quella risorsa; altrimenti sotto `contentType` e `contentId`, che devono indicare contenuti di proprietà della chiesa (`program`, `study`, `lesson` oppure `addOn`), altrimenti la chiamata restituisce 401. `fileContents` è un data URL base64 facoltativo che viene scritto nello storage |
| POST | `/postUrl` | JWT | Lessons.Edit | Ottiene una destinazione di caricamento firmata per un file che appartiene a una risorsa. Corpo: `{ resourceId, fileName }`. Restituisce `{ url, fields, key }`, valido per un'ora, oppure `{}` quando il servizio memorizza i file su disco locale |
| POST | `/postUrl/content/:contentType/:contentId` | JWT | Lessons.Edit | Lo stesso per un file collegato direttamente a un elemento di contenuto. Corpo: `{ fileName }`. 401 se il contenuto non appartiene alla chiesa |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina un record di file. Questa route non rimuove l'oggetto memorizzato. Restituisce `{}` |

## Video Esterni

Percorso base: `/externalVideos`

Un video esterno è `{ id, contentType, contentId, name, videoProvider, videoId, seconds, loopVideo, play720, play1080, play4k, download720, download1080, download4k, thumbnail, downloadsExpire }`. I link di riproduzione e di download provengono dal fornitore video e scadono, quindi le route pubbliche li aggiornano quando `downloadsExpire` è passato.

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| GET | `/public/:id` | Public | — | Ottiene un video esterno per ID, con i link aggiornati. 404 se non esiste |
| GET | `/download/:id` | Public | — | Reindirizza al link di download a 1080p del video, oppure al suo link a 720p quando non ne esiste uno a 1080p. 404 se il video non esiste o non ha nessuno dei due link. I feed usano questo URL per il download dei video |
| GET | `/:id` | JWT | Lessons.Edit | Ottiene un video esterno della chiesa per ID |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | I video esterni della chiesa per un elemento di contenuto, ordinati per `name` |
| POST | `/` | JWT | Lessons.Edit | Crea o aggiorna i video esterni (batch). `contentType` e `contentId` devono indicare contenuti di proprietà della chiesa (`program`, `study`, `lesson` oppure `addOn`), altrimenti 404. Quando `videoId` è impostato, la durata, i link di riproduzione e download e la miniatura vengono caricati dal fornitore video e sovrascrivono i valori inviati |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina un video esterno. Restituisce `{}` |

## Playlist di Add-on

Percorso base: `/addOnPlaylists`

Un elenco con nome di add-on: `{ id, providerId, name }`. Il codice sorgente indica che queste route, e le route degli elementi di playlist qui sotto, non sono attualmente in uso.

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| GET | `/:id` | JWT | — | Ottiene una playlist di add-on per ID. Non limitata alla chiesa del chiamante |
| POST | `/` | JWT | Lessons.Edit | Crea o aggiorna le playlist di add-on (batch) |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina una playlist di add-on. Restituisce `{}` |

## Elementi delle Playlist di Add-on

Percorso base: `/addOnPlaylistItems`

Il posto di un add-on in una playlist: `{ id, playlistId, addOnId, sort }`.

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| GET | `/:id` | JWT | — | Ottiene un elemento di playlist di add-on per ID. Non limitato alla chiesa del chiamante |
| POST | `/` | JWT | Lessons.Edit | Crea o aggiorna gli elementi di playlist di add-on (batch) |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina un elemento di playlist di add-on. Restituisce `{}` |

## Download

Percorso base: `/downloads`

Il registro dei download alla base delle statistiche per l'editore. Anche le route delle playlist vi scrivono.

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| POST | `/` | Public | — | Registra i download (batch). Ogni elemento: `{ lessonId, fileId, fileName }`. Il token è facoltativo: quando ne viene inviato uno, chiesa e utente vengono ricavati da esso; altrimenti il download viene registrato senza chiesa né utente. Indirizzo IP e data vengono impostati dal server. Quando c'è una chiesa, i suoi totali di download vengono inviati anche ai sistemi di marketing con cui il servizio è configurato |
| GET | `/:programId/churches?startDate=&endDate=` | JWT | Own program | Le chiese distinte che hanno scaricato da un programma nell'intervallo di date, come `[{ churchId }]`. 401 con `{ errors }` se il programma non appartiene alla chiesa del chiamante. Entrambe le date sono obbligatorie e `endDate` è incluso |
| GET | `/:programId/geo?startDate=&endDate=` | JWT | Own program | Conteggi dei download per località di un programma: `[{ lat, lon, city, state, country, totalDownloads }]`. Vengono conteggiati solo i download il cui indirizzo IP è stato geolocalizzato. Stessa regola di accesso e stessi parametri di data |
| GET | `/:programId/studies?startDate=&endDate=` | JWT | Own program | Download per studio di un programma: `[{ id, studyName, downloadCount }]`, dove `downloadCount` è il numero di indirizzi IP distinti. Stessa regola di accesso e stessi parametri di data |

## Aule

Percorso base: `/classrooms`

Un'aula è `{ id, name, recentGroupId, upcomingGroupId }`. I due ID di gruppo sono ID dei gruppi dell'API principale; `GET /person` li confronta con i gruppi del chiamante.

La "pianificazione corrente" indicata di seguito è la prima pianificazione dell'aula datata dopo un giorno prima di `date`, quindi la lezione di oggi o la prossima in arrivo. `date` ha come default l'ora corrente con un fuso fisso UTC-6.

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| GET | `/:id` | Public | — | Ottiene un'aula per ID. Questa route è anonima e non limitata alla chiesa, anche se il suo percorso non contiene il segmento `public` |
| GET | `/public/church/:churchId` | Public | — | Le aule di una chiesa, ordinate per `name` |
| GET | `/public/tree/:churchId` | Public | — | Le aule di una chiesa come menu del player: `{ treeLabels: ["Classroom"], playlists: [{ id, name, description, image, apiUrl }] }`. Ogni `apiUrl` è l'URL di produzione del `/playlistNew/:classroomId` di quell'aula |
| GET | `/player/:churchId?classrooms=` | Public | — | Lo stesso menu senza `description`, facoltativamente limitato agli ID di aula separati da virgola indicati in `classrooms` |
| GET | `/playlist/:classroomId?date=&resolution=` | Public | — | La playlist per la pianificazione corrente dell'aula, nel formato per sezioni di `/venues/playlist/:venueId` (i file non hanno `thumbnail`), con applicate le personalizzazioni della chiesa che pianifica (elementi rimossi esclusi, ordine personalizzato usato). Una pianificazione che punta a un fornitore esterno viene costruita a partire dal feed di quel fornitore. `resolution=1080` seleziona i link video a 1080p. 404 con `{ error }` quando non c'è nulla in programma. Registra un download della playlist per la chiesa, una volta per indirizzo IP al giorno |
| GET | `/playlistNew/:classroomId?date=&resolution=` | Public | — | Lo stesso nel formato a diapositive di `/venues/playlistNew/:venueId`. 404 con `{ error }` quando non c'è nulla in programma. Questa route non gestisce le pianificazioni che puntano a un fornitore esterno: la ricerca della venue fallisce con un `500` |
| GET | `/` | JWT | — | Elenca le aule della chiesa, ordinate per `name` |
| GET | `/person` | JWT | — | Le aule della chiesa il cui `recentGroupId` o `upcomingGroupId` è uno dei gruppi del chiamante (ricavati dal token). Restituisce `[]` quando il chiamante non è in alcun gruppo |
| POST | `/` | JWT | Schedules.Edit | Crea o aggiorna le aule (batch) |
| DELETE | `/:id` | JWT | Schedules.Edit | Elimina un'aula. Le sue pianificazioni non vengono eliminate insieme ad essa. Restituisce `{}` |

## Pianificazioni

Percorso base: `/schedules`

Una pianificazione è `{ id, classroomId, scheduledDate, lessonId, venueId, displayName, externalProviderId, programId, studyId }`. `scheduledDate` è memorizzata come data senza ora. Per una lezione di un fornitore esterno, `externalProviderId`, `programId`, `studyId`, `lessonId` e `venueId` contengono gli ID di quel fornitore.

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| GET | `/public/classroom/:classroomId` | Public | — | Ogni pianificazione di un'aula, ordinata per `scheduledDate` |
| GET | `/:id` | JWT | — | Ottiene una pianificazione per ID. 404 se non esiste o appartiene a un'altra chiesa |
| GET | `/classroom/:classroomId` | JWT | — | Le pianificazioni della chiesa per un'aula, ordinate per `scheduledDate` |
| POST | `/` | JWT | Schedules.Edit | Crea o aggiorna le pianificazioni (batch). 404 se un `classroomId` non è una delle aule della chiesa. `venueId` non viene verificato, perché le aule pianificano lezioni pubblicate da altre chiese |
| DELETE | `/:id` | JWT | Schedules.Edit | Elimina una pianificazione. Restituisce `{}` |

## Personalizzazioni

Percorso base: `/customizations`

Una personalizzazione è `{ id, venueId, classroomId, contentType, contentId, action, actionContent }`. `contentId` è l'ID di una sezione, di un ruolo o di un'azione della venue. Le route delle playlist leggono due valori di `action`: `remove` esclude quell'elemento, e `sort` usa `actionContent` come proprio numero di ordinamento al posto di quello dell'editore.

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| GET | `/public/venue/:venueId/:churchId?classroomId=` | Public | — | Le personalizzazioni di una chiesa per una venue. Con `classroomId`, solo le righe senza aula più le righe di quell'aula |
| GET | `/:id` | JWT | — | Ottiene una delle personalizzazioni della chiesa per ID |
| GET | `/venue/:venueId?classroomId=` | JWT | — | Le personalizzazioni della chiesa per una venue, con lo stesso filtro facoltativo `classroomId` |
| POST | `/` | JWT | Schedules.Edit | Crea o aggiorna le personalizzazioni (batch) |
| DELETE | `/:id` | JWT | Schedules.Edit | Elimina una personalizzazione. Restituisce `{}` |

## Fornitori Esterni

Percorso base: `/externalProviders`

Un fornitore esterno è `{ id, name, apiUrl }`: un catalogo di lezioni di terze parti registrato da una chiesa. `apiUrl` deve restituire un catalogo nella forma di `GET /lessons/public/tree` (programmi, studi, lezioni, venue), e l'`apiUrl` di ogni venue deve restituire un feed della venue nella forma di `GET /venues/public/feed/:id`. Le route pubbliche qui sotto recuperano questi URL per conto del chiamante. Gli URL dei fornitori devono essere `https` su un nome host pubblico (niente indirizzi IP o host privati), un feed di venue deve trovarsi sull'host del fornitore (o su `lessons.church`), i reindirizzamenti non vengono seguiti e ogni recupero scade dopo 10 secondi. Un ID di fornitore sconosciuto, un recupero non riuscito o una venue che non compare nel catalogo producono un `500`.

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| GET | `/:id/lessons` | Public | — | Il catalogo del fornitore, recuperato dal suo `apiUrl` e restituito così com'è |
| GET | `/:id/venue/:venueId` | Public | — | Il feed di una venue, trovata per ID in tutto il catalogo. `bottomLine`, `verse`, `parentQuestion` e `parentNote` vengono riempiti a partire dalla lezione del catalogo quando il feed li lascia vuoti |
| GET | `/:id/venue/:venueId/actions` | Public | — | Quella venue come riepilogo delle azioni, nella forma di `/venues/public/actions/:id` |
| GET | `/:id/venue/:venueId/planItems` | Public | — | Quella venue come elementi di un piano di culto, nella forma di `/venues/public/planItems/:id` |
| GET | `/playlist/:externalProviderId/:programId/:studyId/:lessonId/:venueId` | Public | — | Quella venue come playlist: `{ lessonName, lessonTitle, lessonImage, lessonDescription, bottomLine, verse, parentQuestion, parentNote, venueName, messages: [{ name, files: [{ name, url, seconds, loopVideo }] }] }`. Sono incluse solo le azioni `play`. La venue viene trovata seguendo i quattro ID nel catalogo |
| GET | `/` | JWT | — | Elenca i fornitori esterni della chiesa |
| GET | `/:id` | JWT | — | Ottiene uno dei fornitori esterni della chiesa per ID |
| POST | `/` | JWT | Schedules.Edit | Crea o aggiorna i fornitori esterni (batch). Ogni elemento: `{ id?, name, apiUrl }` |
| DELETE | `/:id` | JWT | Schedules.Edit | Elimina un fornitore esterno. Restituisce `{}` |

## Interni e Manutenzione

Queste route esistono per le operazioni, non per le app dei clienti. Nessuna è protetta da un segreto condiviso, quindi le colonne **Auth** e **Permesso** sono l'intera protezione. Le route di manutenzione legate a una risorsa sono elencate insieme ad essa: `GET /bundles/zip`, `GET /bundles/queue/health`, `POST /bundles/queue/clear-stuck`, `GET /files/cleanup` e `GET /variants/createWebms`.

### Stato

Percorso base: `/`

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| GET | `/` | Public | — | Banner del servizio: `{ name, version, status, timestamp }`. Non accede al database |
| GET | `/favicon.ico` | Public | — | Risponde sempre `204` senza corpo |
| GET | `/health` | Public | — | Controllo di funzionamento. Esegue una query banale sul database e restituisce `{ status, environment, modules: { loaded }, timestamp }`. Lo stato HTTP è sempre `200`; `status` è `healthy` quando la query funziona e `degraded` quando no, quindi legga il corpo invece del codice di stato |

### Pingback di Transcodifica

Percorso base: `/pingback`

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| POST | `/` | Public | — | Non fa nulla. Il gestore è vuoto: accetta qualsiasi corpo, non esegue alcun lavoro e non restituisce dati. I risultati della transcodifica dei video arrivano al servizio come eventi di notifica gestiti da una funzione in background separata, non tramite questa route |

### Dettagli IP

Percorso base: `/ipDetails`

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| POST | `/lookup` | JWT | Lessons.Edit | Esegue su richiesta il completamento della geolocalizzazione degli IP. Cerca fino a 10 indirizzi IP di download che non hanno ancora una posizione, tramite un servizio esterno di geolocalizzazione, e memorizza città, regione, paese, coordinate e ISP che `GET /downloads/:programId/geo` riporta. Opera su tutte le chiese, non richiede corpo e non fa nulla quando non è configurata alcuna chiave di geolocalizzazione. Restituisce `{}` |

### Temp

Percorso base: `/temp`

| Metodo | Percorso | Auth | Permesso | Descrizione |
|--------|----------|------|----------|-------------|
| GET | `/venue/:venueId` | Public | — | Un'esportazione appiattita della venue, mantenuta in un controller che il sorgente chiama `TempController`: `{ name, lessonName, lessonDescription, studyName, programName, sections: [{ name, actions: [{ actionType, content, files }] }] }`. Le azioni `Download` vengono escluse e solo le azioni `Play` portano `files`. Non ha una gestione dei casi non trovati: una venue sconosciuta, o una la cui lezione, studio o programma non sono live, fallisce con un `500`. `/venues/public/feed/:id` copre lo stesso ambito e risponde invece con 404 |

## Pagine Correlate

- [Endpoint Reference](./index.md) — Convenzioni delle richieste e moduli dell'API principale
- [Autenticazione e permessi](./authentication.md) — Flusso di accesso e il JWT che questo servizio accetta
- [Server MCP](../mcp.md) — Come i percorsi `/lessons/...` vengono inoltrati a questo servizio
- [LessonsApp](../../web-apps/lessons-app.md) — L'app web Lessons.church che chiama queste route
