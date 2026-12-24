---
title: "Collegare i provider e creare playlist"
description: "Configura i provider di contenuti collegati in FreePlay Admin, poi crea, organizza e visualizza in anteprima le playlist per gli schermi TV pianificati."
---

# Collegare i provider e creare playlist

<div class="article-intro">

Una playlist è un loop di immagini e video che inserisci nel calendario. In FreePlay Admin colleghi i tuoi provider di contenuti una sola volta per tutta la chiesa. Poi crei le playlist scegliendo i file da quei provider.

</div>

## Video di formazione

<YouTube id="YPWR51ZOubc" title="Collegare i provider e creare playlist in FreePlay" next="Abbinare e gestire gli schermi in FreePlay" nextUrl="/docs/freeplay/scheduled-mode/pairing-a-screen" />

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Accedi a FreePlay Admin su [admin.freeplay.church](https://admin.freeplay.church)
- Abbi le credenziali di qualsiasi account del provider che vuoi collegare, come Dropbox o OneDrive

</div>

## Collegare i provider {#connecting-providers}

La pagina **Provider** elenca le tue fonti di contenuti in sezioni:

- **Collegati** - Provider che puoi usare subito. I provider pubblici che non richiedono accesso, come Lessons.church e Bible Project, sono sempre elencati qui come **Pubblico · nessun accesso richiesto**. Gli account collegati mostrano **Account collegato** e la data di scadenza del collegamento.
- **Disponibili** - Provider cloud che richiedono l'accesso prima di poter essere usati.
- **Rete locale** - Provider solo LAN come **FreeShow** (**Sulla rete della chiesa · ogni TV lo trova da sola**), che non richiedono l'accesso tramite FreePlay Admin.
- **Personalizzati** - I file `.json` dei provider personalizzati della tua chiesa.

Per collegare un provider:

1. Vai su **Provider**.
2. Trova il provider in **Disponibili** e fai clic su **Collega**.
3. Accedi al tuo account con quel provider:
   - **Dropbox**, **Google Drive**, **OneDrive** e **GO! Curriculum** aprono una finestra popup di accesso. La riga lo indica, per esempio **Accedi con Google · apre un popup**. Se non compare nulla, consenti i popup per admin.freeplay.church. Chiudere il popup annulla l'accesso.
   - **SignPresenter** e **B1.Church** mostrano un link e un codice. Visita il link, inserisci il codice (accanto c'è un pulsante di copia) e approva l'accesso. La finestra dice **In attesa che tu autorizzi...** e si aggiorna da sola quando hai finito.
4. Quando vedi **Account collegato con successo!**, il provider passa a **Collegati**.

I provider collegati hanno fino a tre azioni:

- **Sfoglia** - Esplora le cartelle del provider in una finestra, la stessa vista che ottieni quando aggiungi elementi a una playlist
- **Aggiorna** - Rinnova l'accesso del provider e conferma con un messaggio di stato. Mostrato solo per gli account collegati
- **Scollega** - Disconnetti l'account dopo la conferma. Le playlist che usano i suoi file restano invariate, ma gli schermi non possono scaricare quei file finché non lo ricolleghi

Se un fornitore mostra **Accesso scaduto · riconnetti in modo che gli schermi possano continuare ad aggiornarsi**, clicca su **Riconnetti** e accedi di nuovo. Nel frattempo gli schermi continuano a riprodurre ciò che hanno già scaricato.

I provider pubblici hanno solo **Sfoglia**, perché non c'è nessun accesso a cui collegarsi.

:::info
Le connessioni dei provider in FreePlay Admin appartengono a tutta la chiesa, non a una persona o a una singola TV. Gli schermi pianificati ricevono i file tramite queste connessioni, quindi non devi accedere a ogni provider su ogni TV.
:::

### Provider personalizzati {#custom-providers}

Se la tua chiesa pubblica la propria libreria multimediale come file di provider (un file `.json` a un indirizzo `https://`), aggiungilo nella sezione **Personalizzati** in fondo alla pagina **Provider**. Ti serve il permesso **Modifica impostazioni della chiesa** per aggiungere, aggiornare o rimuoverne uno.

1. Fai clic su **Aggiungi provider personalizzato**.
2. Incolla l'indirizzo del file in **URL JSON del provider** e fai clic su **Aggiungi provider**. FreePlay Admin carica e controlla prima il file e ti dice se non riesce. Il link **Come crearne uno** apre la [guida ai provider personalizzati](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md).
3. Il provider compare nelle liste dei provider con un'etichetta **Personalizzato**. Collegalo come qualsiasi altro provider. Uno che non richiede accesso è pronto per essere sfogliato subito.

Ogni provider personalizzato nella sezione **Personalizzati** mostra il suo nome e il suo indirizzo. **Aggiorna** recupera le modifiche dopo che hai modificato il file, e **Rimuovi** lo toglie dopo la conferma. Gli schermi pianificati su una delle sue cartelle smettono di caricarne i contenuti. **Impossibile raggiungere questo URL · in uso l'ultima copia salvata** significa che il file non è stato possibile caricare l'ultima volta che FreePlay Admin ha provato.

L'elenco è condiviso con B1 Admin: un provider personalizzato aggiunto qui compare anche nelle impostazioni dei Provider di contenuti di B1 Admin, e uno aggiunto là compare qui. Vedi [Aggiungere un provider personalizzato](../../b1-admin/serving/scheduling-lessons.md#adding-a-custom-provider).

## La pagina Playlist

La pagina **Playlist** elenca ogni playlist in una tabella con il suo **Nome**, il numero di **Elementi**, la **Durata** totale, **Usata da** (**Loop predefinito · Atrio** per un calendario, **2 eventi di calendario**, oppure **Non nel calendario**) e la data dell'ultimo **Aggiornamento**. Usa **Cerca playlist** per filtrare l'elenco. Ogni riga ha queste azioni:

- **Presenta** - Riproduci la playlist a schermo intero nel browser. Mostrato solo quando la playlist ha elementi
- **Modifica** - Apri l'editor della playlist. Anche fare clic sul nome ha lo stesso effetto
- **Duplica** - Crea una copia chiamata "(copia)" e aprila

## Creare una playlist

1. Vai su **Playlist** e fai clic su **Aggiungi playlist**.
2. Inserisci un **Nome**, per esempio "Loop di benvenuto".
3. Fai clic su **Aggiungi playlist**. Si apre l'editor della playlist.

## Aggiungere elementi

L'editor della playlist mostra gli **Elementi** della playlist a sinistra e **Aggiungi dal provider** a destra.

1. A destra, scegli una scheda del provider. Sono elencati solo i provider collegati. Per aggiungere un'altra fonte, fai clic su **Collega un altro**, che apre la pagina **Provider**.
2. Fai clic sulle cartelle per entrarci. Usa il percorso di navigazione per tornare indietro. Una cartella vuota riporta **Nessun contenuto in questa cartella.**
3. Fai clic su un file per aggiungerlo in fondo alla playlist. Ogni scheda del file riporta **Immagine**, **Video** o **Audio**, con la durata quando il provider la fornisce. I file già presenti nella playlist sono contrassegnati con un segno di spunta.
4. Per aggiungere in una volta sola tutto ciò che si trova nella cartella corrente, fai clic su **Aggiungi tutto**. Il pulsante mostra quanti file non sono ancora nella playlist, per esempio **Aggiungi tutto (6)**.
5. Fai clic su **Salva** in alto nell'editor. Il riepilogo riporta **Elementi · 8 · 2:30**.

:::warning
Le modifiche non vengono salvate finché non fai clic su **Salva**. Mentre hai modifiche non salvate, il riepilogo riporta **Modifiche non salvate**. Fai clic su **Annulla modifiche** per riportare la playlist allo stato dell'ultimo salvataggio.
:::

## Organizzare gli elementi

Nell'elenco **Elementi** a sinistra:

- **Riordina** - Trascina un elemento tramite la sua maniglia a sinistra
- **Tempi delle immagini** - Le immagini restano visibili per 10 secondi per impostazione predefinita. Cambia il numero di secondi accanto a un'immagine (1 secondo è il minimo)
- **Video** - I video mostrano **Riproduce fino alla fine** (oppure **In loop** per i video di sfondo in loop) con la durata dopo, quando il provider la fornisce
- **Rimuovi** - Togli un elemento dalla playlist

Ogni elemento mostra la sua miniatura, il titolo e la sua provenienza, per esempio **Dropbox · Atrio / welcome.jpg**. Il riepilogo in alto mostra il numero di elementi e la durata totale della playlist, contando la durata riportata da ogni video dove disponibile.

## Rinominare, duplicare ed eliminare

Il pannello a sinistra dell'editor mostra una pila delle prime tre miniature, il numero di elementi e la durata totale, e dove viene usata la playlist: una pillola **Loop predefinito · Atrio** per ogni calendario che la riproduce in loop, e **Usata da 2 eventi di calendario** oppure **Non ancora nel calendario**, più la data dell'ultimo salvataggio. Ha anche queste azioni:

- **Presenta** - Riproduci la playlist nel browser. Disattivato mentre la playlist è vuota
- **Rinomina** - Cambia il nome della playlist. Il nuovo nome viene salvato subito
- **Duplica** - Crea una copia da modificare separatamente
- **Elimina** - Rimuove la playlist dopo la conferma. Se è il loop predefinito di un calendario, la finestra di conferma ti avvisa che quegli schermi si spegneranno tra un evento e l'altro; gli eventi del calendario che la riproducono mostrano invece il loop predefinito

## Presentare una playlist nel browser

Fai clic su **Presenta** per riprodurre la playlist a schermo intero nel browser. È utile per visualizzare in anteprima una playlist, oppure per eseguirla da un portatile collegato a un proiettore. La playlist si ripete in loop. Muovi il mouse per mostrare la barra dei comandi, che riporta per esempio **Loop di benvenuto · 2 di 8 — Welcome.jpg** con **Successivo:**, una barra di avanzamento e pulsanti cliccabili per Precedente, Riproduci/Pausa, Successivo, Schermo intero ed Esci; si nasconde di nuovo dopo qualche secondo. Puoi anche usare questi tasti:

| Tasto | Azione |
|---|---|
| **Spazio** | Pausa o riprendi |
| **←** / **→** | Elemento precedente o successivo |
| **F** | Attiva/disattiva schermo intero |
| **Esc** | Esci |

## Articoli correlati

- **[Pianificare il calendario](./scheduling-the-calendar.md)** - Inserisci la tua playlist in un calendario
- **[Gestire gli schermi](./managing-screens.md)** - Verifica che i tuoi schermi abbiano scaricato le playlist
- **[Provider di contenuti](../content-providers/index.md)** - Provider che puoi collegare direttamente sulla TV
