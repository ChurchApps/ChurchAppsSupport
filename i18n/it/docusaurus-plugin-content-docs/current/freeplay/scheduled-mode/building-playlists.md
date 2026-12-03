---
title: "Collegare i fornitori e creare le playlist"
description: "Configurare i content provider collegati in FreePlay Admin, poi creare, ordinare e visualizzare in anteprima le playlist per gli schermi programmati."
---

# Collegare i fornitori e creare le playlist

<div class="article-intro">

Una playlist è un loop di immagini e video che inserisci nel calendario. In FreePlay Admin colleghi i tuoi fornitori di contenuti una sola volta per tutta la chiesa. Poi crei le playlist scegliendo i file da quei fornitori.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Accedi a FreePlay Admin su [admin.freeplay.church](https://admin.freeplay.church)
- Hai le credenziali di qualsiasi account di un fornitore che vuoi collegare, come Dropbox o OneDrive

</div>

## Collegare i fornitori {#connecting-providers}

La pagina **Providers** elenca le tue fonti di contenuti in due sezioni:

- **Connected** - Fornitori che puoi usare subito. I fornitori pubblici che non richiedono l'accesso, come Lessons.church e Bible Project, sono sempre elencati qui come **Pubblico · non richiede accesso**. Gli account collegati mostrano **Account collegato** e la data di scadenza del collegamento.
- **Available** - Fornitori che richiedono l'accesso prima di poterli usare.

Per collegare un fornitore:

1. Vai su **Providers**.
2. Trova il fornitore in **Available** e clicca su **Connect**.
3. Accedi al tuo account presso quel fornitore:
   - **Dropbox**, **Google Drive**, **OneDrive** e **GO! Curriculum** aprono una finestra popup di accesso. La riga lo indica, ad esempio **Accedi con Google · apre un popup**. Se non appare nulla, consenti i popup per admin.freeplay.church. Chiudere il popup annulla l'accesso.
   - **SignPresenter** e **B1.Church** mostrano un link e un codice. Visita il link, inserisci il codice (accanto c'è un pulsante di copia) e approva l'accesso. La finestra dice **In attesa che tu autorizzi...** e si aggiorna da sola quando hai finito.
4. Quando vedi **Account collegato con successo!**, il fornitore passa in **Connected**.

I fornitori collegati hanno al massimo tre azioni:

- **Browse** - Sfoglia le cartelle del fornitore in una finestra, la stessa vista che si ottiene quando si aggiungono elementi alla playlist
- **Refresh** - Rinnova l'accesso del fornitore. Compare solo per gli account collegati
- **Unlink** - Scollega subito l'account, senza conferma. Le playlist che usano i suoi file restano invariate, ma gli schermi non possono recuperare quei file finché non lo ricollegate

I fornitori pubblici hanno solo **Browse**, perché non c'è nulla a cui accedere.

:::info
Le connessioni dei fornitori in FreePlay Admin appartengono a tutta la chiesa, non a una singola persona o a una sola TV. Gli schermi programmati ricevono i file tramite queste connessioni, quindi non devi accedere a ciascun fornitore su ogni TV.
:::

**FreeShow** è elencato come **Sulla rete della chiesa · ogni TV lo trova da sola**. In FreePlay Admin non c'è nulla da collegare per questo.

### Fornitori personalizzati {#custom-providers}

Se la tua chiesa pubblica una propria libreria multimediale come file di fornitore (un file `.json` a un indirizzo `https://`), aggiungilo nella sezione **Personalizzati** in fondo alla pagina **Providers**. Ti serve il permesso **Modifica impostazioni della chiesa** per aggiungere, ricaricare o rimuovere un fornitore personalizzato.

1. Fai clic su **Aggiungi fornitore personalizzato**.
2. Incolla l'indirizzo del file in **URL JSON del fornitore** e fai clic su **Aggiungi fornitore**. FreePlay Admin carica e verifica prima il file, e ti dice se non riesce. Il link **Come crearne uno** apre la [guida ai fornitori personalizzati](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md).
3. Il fornitore compare negli elenchi dei fornitori con l'etichetta **Personalizzato**. Collegalo come qualsiasi altro fornitore. Uno che non richiede accesso è subito pronto per la navigazione.

Ogni fornitore personalizzato nella sezione **Personalizzati** mostra il suo nome e il suo indirizzo. **Ricarica** recupera le modifiche dopo che hai modificato il file, e **Rimuovi** lo toglie dopo conferma. Gli schermi programmati su una delle sue cartelle smettono di caricarne i file. **Impossibile raggiungere questo URL · in uso l'ultima copia salvata** indica che il file non è stato caricato l'ultima volta che FreePlay Admin ha provato.

L'elenco è condiviso con B1 Admin: un fornitore personalizzato aggiunto qui compare anche nelle impostazioni Fornitori di contenuti di B1 Admin, e uno aggiunto lì compare qui. Vedi [Aggiungere un fornitore personalizzato](../../b1-admin/serving/scheduling-lessons.md#adding-a-custom-provider).

## La pagina Playlist

La pagina **Playlists** elenca ogni playlist in una tabella con il **Nome**, il numero di **Elementi**, la **Durata** totale, **Usata da** (**Default loop · Lobby** per un gruppo, **2 programmazioni**, oppure **Non programmata**) e la data dell'ultimo **Aggiornamento**. Usa **Cerca playlist** per filtrare l'elenco. Ogni riga ha queste azioni:

- **Present** - Riproduci la playlist a schermo intero nel browser. Compare solo quando la playlist ha elementi
- **Edit** - Apri l'editor della playlist. Anche cliccare sul nome fa lo stesso
- **Duplicate** - Crea una copia chiamata "(copia)" e aprila

## Creare una playlist

1. Vai su **Playlists** e clicca su **Add playlist**.
2. Inserisci un **Name**, ad esempio "Loop di benvenuto".
3. Clicca su **Add playlist**. Si apre l'editor della playlist.

## Aggiungere elementi

L'editor della playlist mostra gli **Items** della playlist a sinistra e **Add from provider** a destra.

1. A destra, scegli una scheda del fornitore. Vengono elencati solo i fornitori collegati. Per aggiungere un'altra fonte, clicca su **Connect another**, che apre la pagina **Providers**.
2. Clicca sulle cartelle per entrarci. Usa il percorso di navigazione per tornare indietro. Una cartella vuota dice **Niente in questa cartella.**
3. Clicca su un file per aggiungerlo in fondo alla playlist. Ogni scheda di file indica **Immagine**, **Video** o **Audio**, con la durata quando il fornitore la comunica. I file già presenti nella playlist sono contrassegnati con un segno di spunta.
4. Per aggiungere tutto il contenuto della cartella corrente in una volta, clicca su **Add all**. Il pulsante mostra quanti file non sono ancora nella playlist, ad esempio **Add all (6)**.
5. Clicca su **Save** in alto nell'editor. Il riepilogo lì riporta **Elementi · 8 · 2:30**.

:::warning
Le modifiche non vengono salvate finché non clicchi su **Save**. Clicca su **Cancel** per uscire senza salvare.
:::

## Organizzare gli elementi

Nell'elenco **Items** a sinistra:

- **Reorder** - Trascina un elemento tramite la sua maniglia a sinistra
- **Image timing** - Le immagini restano visibili per 10 secondi per impostazione predefinita. Cambia il numero di secondi accanto a un'immagine (1 secondo è il minimo)
- **Videos** - I video mostrano **Riproduce fino alla fine** e vengono riprodotti per tutta la loro durata, con la durata indicata dopo quando il fornitore la comunica
- **Remove** - Rimuovi un elemento dalla playlist

Ogni elemento mostra la sua miniatura, il titolo e la provenienza, ad esempio **Dropbox · Lobby / welcome.jpg**. Il riepilogo in alto mostra il numero di elementi e la lunghezza totale della playlist, contando la durata comunicata da ciascun video dove disponibile.

## Rinominare, duplicare ed eliminare

Il pannello sul lato sinistro dell'editor mostra una pila delle prime tre miniature, il numero di elementi e la durata totale, e dove viene usata la playlist: una pillola **Default loop · Lobby** per ogni gruppo che la ripete in loop, e **Usata da 2 programmazioni** oppure **Non ancora in programmazione**, oltre a quando è stata salvata l'ultima volta. Ha anche queste azioni:

- **Present** - Riproduci la playlist nel browser. Disattivato finché la playlist è vuota
- **Rename** - Cambia il nome della playlist. Il nuovo nome viene salvato subito
- **Duplicate** - Crea una copia da modificare separatamente
- **Delete** - Rimuovi la playlist dopo la conferma. Le programmazioni che la riproducono tornano al loop predefinito del gruppo

## Presentare una playlist nel browser

Clicca su **Present** per riprodurre la playlist a schermo intero nel browser. È utile per visualizzarla in anteprima, o per eseguirla da un portatile collegato a un proiettore. La playlist si ripete in loop. Muovi il mouse per mostrare la barra dei comandi, che riporta ad esempio **Loop di benvenuto · 2 di 8 — Welcome.jpg** con **Successivo:** e una barra di avanzamento, e si nasconde di nuovo dopo alcuni secondi. Usa questi tasti:

| Tasto | Azione |
|---|---|
| **Spazio** | Pausa o riprendi |
| **←** / **→** | Elemento precedente o successivo |
| **F** | Attiva/disattiva schermo intero |
| **Esc** | Esci |

## Articoli correlati

- **[Programmare il calendario](./scheduling-the-calendar.md)** - Inserisci la tua playlist nel calendario di un gruppo di schermi
- **[Gestire schermi e gruppi](./managing-screens.md)** - Imposta una playlist come loop predefinito di un gruppo
- **[Fornitori di contenuti](../content-providers/index.md)** - Fornitori che puoi collegare direttamente sulla TV
