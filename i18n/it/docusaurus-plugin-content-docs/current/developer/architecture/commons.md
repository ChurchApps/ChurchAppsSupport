---
title: "Content Commons"
description: "Come canzoni, lezioni e modelli inviati dagli utenti passano dalla coda di moderazione condivisa nel Server Admin di B1 Admin, dall'invio alla pubblicazione."
---

# Content Commons — Libreria condivisa di risorse e moderazione

I contenuti inviati dagli utenti e condivisi tra i prodotti (canti di WorshipCommons, lezioni di Lessons.church, modelli di FreeShow, modelli di siti web B1) passano da un'unica coda di moderazione invece che da un flusso di revisione per ogni prodotto. Questa pagina descrive il ciclo di invio e approvazione, il modello dati condiviso delle risorse e dove si trova la moderazione.

## La struttura portante delle risorse

Due tabelle contengono ogni elemento di Commons, indipendentemente dal prodotto:

- **`assets`** — la riga di identità pubblica. `status`: `pending` | `published` | `unpublished` | `removed`. I dati specifici del tipo (dettagli dei canti, autori) si trovano in tabelle collegate tramite `assetId`.
- **`assetFiles`** — ogni file allegato a una risorsa (audio, immagini, documenti), che sostituisce le vecchie colonne `path` e `files` (separate da virgole) delle singole tabelle dei contenuti.
- **`submissions`** — l'unità di moderazione. Ciclo di vita: `draft → pending → approved | rejected | withdrawn`. Un invio può essere una risorsa completamente nuova oppure una modifica a una risorsa già pubblicata (da parte dell'autore originale o di terzi).

L'approvazione di un invio esegue un **hook di pubblicazione** specifico del prodotto (`Api/src/modules/commons/helpers/publishHooks/`, ad es. `song.ts`) che trasforma l'invio nei record propri del prodotto.

## Flusso di invio

`CommonsSubmissionController` (`Api/src/modules/commons/`) è l'API rivolta agli utenti finali: crea una bozza, prepara gli URL firmati e allega i file, invia per la revisione oppure ritira l'invio. I suoi veri client sono siti produttori esterni (il sito di WorshipCommons, Lessons.church, FreeShow, la galleria dei modelli di siti web B1) — non B1Admin.

## Utilizzo rivolto alle chiese

Oltre alla moderazione, B1Admin legge anche direttamente la struttura portante di Commons: la ricerca "Aggiungi canto" in Servizio → Canti include ogni canto pubblicato di WorshipCommons insieme all'esistente database esterno dei canti, mostrando per ciascuno un badge di affidabilità (i canti pronti per la domenica hanno superato il controllo di ascolto descritto sotto) e un badge di licenza. Selezionandone uno, lo spartito viene copiato nel nuovo arrangiamento e il nuovo `SongDetail` viene collegato alla sua origine tramite `songDetailLinks`. Questo è l'unico percorso in cui il B1Admin di una singola chiesa tocca direttamente i dati di Commons, anziché passare dagli strumenti di Server Admin riservati allo staff. Per la descrizione rivolta alle chiese, vedi la sezione [Canti gratuiti da WorshipCommons](/docs/b1-admin/serving/songs#free-songs-from-worshipcommons) della documentazione di supporto.

## Coda di moderazione

La coda si trova in **B1Admin → Server Admin → Commons** (`B1Admin/src/serverAdmin/components/CommonsTab.tsx`), protetta dal permesso `Permissions.server.admin` — lo stesso che protegge Churches/Impersonate/Jobs in quella pagina. È uno strumento interno riservato allo staff di ChurchApps, che le singole chiese non vedono.

Tre sotto-schede:

- **Coda** — ogni invio in attesa di tutti i prodotti, filtrabile per prodotto o tipo di risorsa. Ogni riga mostra un badge che indica se si tratta di una nuova risorsa, di una modifica dell'autore o di una modifica di terzi, lo storico di approvazioni di chi ha inviato, un riepilogo delle differenze di campi e file, e l'età (segnalata oltre le 72 ore). **Revisione** apre un pannello con differenze campo per campo, anteprime dei file e un'anteprima in sola lettura del prodotto; Approva/Rifiuta supportano scorciatoie da tastiera (j/k per navigare, a/r per agire).
- **Segnalazioni** — segnalazioni di copyright e di policy/qualità su risorse pubblicate, divise in due code più lo storico di quelle risolte. Un membro dello staff prende in carico una segnalazione, poi la risolve con un esito (confermata/respinta/duplicata) e un'azione (nessuna/ritira dalla pubblicazione/rimuovi).
- **Risorse** — un elenco ricercabile dei contenuti pubblicati, con azioni per ciascuna risorsa: mettere in evidenza, ritirare dalla pubblicazione o ripubblicare, oppure rimuovere (motivo: copyright/policy). Per i canti, è qui che un canto diventa "pronto per la domenica" tramite il **controllo di ascolto**: lo staff lo contrassegna dopo aver ascoltato ogni tonalità pubblicata e aver confermato che spartito, accordi e diapositive sono presenti.

Ogni endpoint sotto `/commons/admin/*` (`CommonsAdminController.ts`) ricontrolla in modo indipendente il permesso di server admin.

:::info
Questa progettazione ha intenzionalmente una sola coda: l'interfaccia di moderazione `/admin` di WorshipCommons è stata ritirata a favore dell'instradamento di tutti gli invii di ogni prodotto verso gli strumenti di Server Admin di B1Admin.
:::

## Ambiti

Api (modulo commons), B1Admin (Server Admin) e i siti produttori esterni: WorshipCommons, Lessons.church, FreeShow, modelli del costruttore di siti web B1.
