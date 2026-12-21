---
title: "Gestire le predicazioni"
description: "Gestisci la tua libreria di predicazioni in B1 Admin: aggiungi predicazioni da YouTube, Vimeo o Facebook, recupera i loro dettagli, programma le date di pubblicazione, allega l'audio per il podcast, e sposta o elimina le predicazioni in blocco."
---

# Gestire le predicazioni

<div class="article-intro">

La pagina Predicazioni mostra l'intera libreria delle tue predicazioni. Da qui puoi aggiungere nuove predicazioni, modificare quelle esistenti, organizzare i contenuti per playlist e copiare l'indirizzo del tuo feed podcast. Ogni predicazione può collegarsi a un video ospitato su YouTube, Vimeo o Facebook (oppure a un URL di incorporamento personalizzato) e avere un file audio per il tuo podcast.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Ti serve il permesso **Modifica servizi** nella sezione **Contenuti** del tuo ruolo. Vedi [Ruoli e permessi](../settings/roles-permissions.md) se non hai accesso.
- Crea almeno una [playlist](./playlists.md) in cui organizzare le predicazioni
- Tieni pronti gli ID o gli URL dei video da YouTube, Vimeo o Facebook

</div>

## Visualizzare la libreria delle predicazioni

1. In B1 Admin, apri il [menu Vai a](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra), espandi **Predicazioni** e fai clic su **Predicazioni**. La pagina è disponibile anche all'indirizzo **/sermons**.
2. La pagina Predicazioni mostra le tue predicazioni in una tabella con la **Playlist** di ciascuna (o **Nessuna playlist**), il titolo (**Predicazione**) e la **Data di pubblicazione**, dalla più recente. Con un conteggio come "11 predicazioni su 11". Scrivi nella casella **Cerca predicazioni per titolo o playlist...** per filtrare l'elenco; il conteggio si aggiorna mostrando quante corrispondono, e compare "Nessuna predicazione trovata" se nessuna corrisponde. Le tue playlist sono elencate in un pannello **Playlist** accanto alla tabella (sopra di essa su telefono), con il pannello **Feed podcast** sotto di esso. Fai clic sul nome di una playlist per mostrare solo le sue predicazioni: la playlist viene evidenziata, accanto al conteggio compare un'etichetta con il suo nome, e la casella di ricerca cerca solo al suo interno. Fai clic di nuovo sulla playlist, oppure sulla **×** dell'etichetta, per mostrare tutte le predicazioni. Cambiare il filtro annulla le predicazioni selezionate.
3. Passa il mouse sulla riga di una predicazione e fai clic su **Modifica** per vederne o modificarne i dettagli.

Quando la libreria è vuota, la tabella mostra "Nessuna predicazione" con un pulsante **Aggiungi la prima predicazione** che apre lo stesso modulo di **Aggiungi predicazione**.

## Aggiungere una predicazione

1. Fai clic sul pulsante **Aggiungi predicazione** in alto a destra e seleziona **Aggiungi predicazione** dal menu a tendina. Si apre un modulo **Modifica predicazione** sopra l'elenco, con il titolo **Nuova predicazione**, **YouTube** come fornitore e una durata di 90 minuti già compilata.
2. Seleziona una **Playlist** a cui assegnare la predicazione (oppure lascia **Nessuna**).
3. Scegli il tuo **Fornitore video** -- **YouTube**, **Vimeo**, **Facebook** oppure **URL di incorporamento personalizzato**. Consigliamo YouTube perché funziona meglio con il sistema B1.
4. Inserisci l'**ID YouTube**, l'**ID Vimeo**, l'**ID predicazione** (Facebook) o l'**URL di incorporamento predicazione** del video. Per YouTube, Vimeo e Facebook puoi incollare l'intero link del video e B1 conserverà solo l'ID:
   - YouTube: i link `youtube.com/watch?v=...`, `youtu.be/...`, `youtube.com/live/...`, `youtube.com/shorts/...`, `youtube.com/embed/...`, i link mobili `m.youtube.com` e i link di YouTube Studio `studio.youtube.com/video/.../edit` funzionano tutti, anche i link di condivisione con testo extra come `?si=...` alla fine. L'ID è la stringa dopo `v=` (oppure dopo `/live/` o `/shorts/`).
   - Vimeo: `vimeo.com/123456789` oppure `player.vimeo.com/video/123456789`.
   - Facebook: `facebook.com/video.php?v=123456789`.
   - **URL di incorporamento personalizzato** accetta l'indirizzo completo di un lettore incorporabile e lo usa così com'è.
5. Per YouTube e Vimeo, fai clic su **Recupera** accanto alla casella dell'ID per importare automaticamente i dettagli della predicazione: titolo, descrizione, data di pubblicazione, durata e miniatura. Se i dettagli non si possono caricare, compare "Impossibile recuperare i dettagli di quel video. Controlla l'ID oppure compilali tu." Per Facebook e per gli URL personalizzati non c'è il pulsante Recupera; compila tu i dettagli.
6. Apporta le modifiche che desideri (vedi [Dettagli della predicazione](#sermon-details)) e fai clic su **Salva**. Il modulo si chiude e la predicazione compare nell'elenco.

:::tip
Puoi anche aggiungere un URL permanente di diretta streaming selezionando **Aggiungi URL diretta permanente** dal menu a tendina **Aggiungi predicazione**. Questo crea un collegamento persistente alla diretta del tuo canale YouTube usando il tuo ID canale. Vedi [Configurare la diretta YouTube](./live-streaming.md#setting-up-your-youtube-live-stream).
:::

## Modificare una predicazione

1. Fai clic su **Modifica** in qualsiasi riga della tua libreria per aprire i suoi dettagli sopra l'elenco. Gli URL di diretta permanenti aprono invece un modulo **Modifica URL diretta permanente**, che non ha playlist né data di pubblicazione.
2. Aggiorna titolo, data, descrizione, miniatura, durata, link multimediali o file audio secondo necessità.
3. Fai clic su **Salva** per applicare le modifiche, oppure su **Annulla** per chiudere il modulo.

Per rimuovere una predicazione, aprila, fai clic su **Elimina** e conferma "Sei sicuro di voler eliminare questa predicazione?".

### Aggiungere una predicazione a un'altra playlist

Per inserire la stessa predicazione in una seconda playlist (ad esempio una predicazione che appartiene sia a una serie sia a una raccolta "I migliori"), apri la predicazione, fai clic su **Aggiungi a un'altra playlist**, scegli la playlist dal menu a tendina che compare (la playlist attuale della predicazione non è proposta) e fai clic su **Aggiungi**. Questo salva una copia della predicazione in quella playlist, quindi le modifiche future a una copia non cambiano l'altra.

## Eliminare più predicazioni insieme {#deleting-several-sermons-at-once}

Per ripulire la libreria in un solo passaggio -- ad esempio dopo un'importazione in blocco che ha portato video che non vuoi -- seleziona le predicazioni ed eliminale insieme:

1. Spunta la casella all'inizio di ogni riga di predicazione che vuoi rimuovere. Per selezionare tutte le predicazioni dell'elenco, spunta la casella nella riga di intestazione. Se prima hai scritto nella casella di ricerca, seleziona solo le predicazioni che la ricerca mostra.
2. Fai clic su **Elimina selezionate** sopra la tabella. Il pulsante indica quante predicazioni sono selezionate, ad esempio **Elimina selezionate (3)**.
3. Nella finestra **Elimina predicazioni selezionate**, controlla il numero e fai clic su **Elimina** per confermare, oppure su **Annulla** per mantenerle.

Una selezione può mescolare predicazioni di playlist diverse e predicazioni **Nessuna playlist**. Cambiare il testo di ricerca annulla la selezione. Mentre hai una predicazione o una playlist aperta per la modifica, le caselle di controllo sono disattivate.

Se alcune predicazioni non possono essere eliminate, compare "Alcune predicazioni non è stato possibile eliminarle. Riprova." e quelle predicazioni restano selezionate, così puoi fare clic di nuovo su **Elimina selezionate** per riprovare.

:::warning
L'eliminazione delle predicazioni non può essere annullata. Gli URL di diretta permanenti non hanno casella di controllo e non possono essere eliminati in blocco; aprine uno con **Modifica** per rimuoverlo.
:::

## Spostare più predicazioni in una playlist {#moving-several-sermons-to-a-playlist}

Per riorganizzare la libreria in un solo passaggio -- ad esempio dopo un'importazione in blocco o quando dividi in due una serie lunga -- seleziona le predicazioni e spostale insieme:

1. Spunta la casella all'inizio di ogni riga di predicazione che vuoi spostare, oppure spunta la casella nella riga di intestazione per selezionare tutte le predicazioni dell'elenco. Per lavorare con le predicazioni di una playlist, scrivi prima il nome della playlist nella casella di ricerca; l'elenco mostrerà solo le predicazioni di quella playlist.
2. Fai clic su **Sposta in playlist** sopra la tabella. Il pulsante indica quante predicazioni sono selezionate, ad esempio **Sposta in playlist (3)**.
3. Scegli una playlist dal menu. Per togliere le predicazioni dalla loro playlist, scegli **Nessuna playlist**.

Un messaggio come "Spostate 3 predicazioni in Servizi di Pasqua" conferma lo spostamento, la colonna **Playlist** si aggiorna e la selezione si azzera. Se lo spostamento non riesce, compare "Alcune predicazioni non è stato possibile spostarle. Riprova." e le predicazioni restano selezionate così puoi riprovare. Gli URL di diretta permanenti non hanno casella di controllo e non possono essere spostati in questo modo.

## Dettagli della predicazione {#sermon-details}

Ogni predicazione può includere:

- **Playlist** -- La serie a cui appartiene la predicazione, oppure **Nessuna**. Una predicazione mantiene il suo posto nella libreria anche se in seguito elimini la sua playlist; in quel caso mostra **Nessuna playlist**.
- **Fornitore video** e ID video -- Dove è ospitato il video della predicazione: YouTube, Vimeo, Facebook oppure un URL di incorporamento personalizzato.
- **Data di pubblicazione** -- Controlla quando la predicazione è visibile. Una predicazione con data di pubblicazione odierna o precedente (o senza data) compare subito sul tuo sito web, nell'app per i membri e nel feed podcast; una predicazione con data futura resta nascosta ovunque tranne che in B1 Admin fino a quella data, ed è così che si programma una predicazione in anticipo. Le predicazioni senza data mostrano **Non programmata** nell'elenco e vanno in fondo.
- **Durata totale della predicazione** -- La lunghezza della predicazione, inserita in **Minuti** e **Secondi**. **Recupera** la compila per i video YouTube e Vimeo; le predicazioni importate in blocco da YouTube non hanno durata finché non ne imposti una. L'app per i membri mostra la durata accanto alla predicazione, e le app per podcast la usano come durata dell'episodio.
- **Miniatura** -- Un'immagine di anteprima mostrata nella tua libreria delle predicazioni, sul tuo sito web e nell'app. Fai clic sull'immagine per ritagliarla o sostituirla; l'editor mantiene un formato 16:9 e salva un'immagine 640x360. Una predicazione senza miniatura usa la miniatura della sua playlist.
- **Titolo** -- Il nome della predicazione mostrato ai visitatori.
- **Descrizione** -- Un riepilogo del contenuto della predicazione.
- **URL del file audio (per il podcast)** -- Un link diretto a **un** file MP3 o M4A per questa predicazione. Questo non è il posto per l'indirizzo di un feed podcast; un feed incollato qui non verrà riprodotto. Per importare un intero podcast, usa [Importazione in blocco](./bulk-import.md#importing-podcast-episodes). Puoi incollare un URL oppure caricare un file MP3 o M4A (fino a 25 MB). Per una nuova predicazione, scegli il file e fai clic su **Salva**: B1 salva prima la predicazione, poi carica il file e compila la casella. Per una predicazione già salvata, scegli il file, fai clic su **Carica audio** per compilare la casella, poi fai clic su **Salva**. Le predicazioni con questo campo (o con un link diretto a un file video) impostato sono incluse nel tuo [feed podcast](./podcast-feed.md), e i membri vedono **Ascolta** e **Scarica audio** nell'app.

## Collegarsi all'ultima predicazione {#linking-to-the-latest-sermon}

Il tuo sito web della chiesa ha un link che apre sempre la tua predicazione più recente: `/sermons/latest` (ad esempio `https://tuachiesa.b1.church/sermons/latest`). Porta alla predicazione pubblica con la **Data di pubblicazione** più recente, così puoi inserirlo una volta in un menu di navigazione, in una newsletter o in una firma email e non aggiornarlo mai. Se non ci sono predicazioni, apre la pagina Predicazioni. Vedi [Predicazioni](../../b1-church/content/sermons.md#browsing-sermons-on-the-website) per ciò che vedono i visitatori.

## Il tuo feed podcast {#your-podcast-feed}

Non appena almeno una predicazione ha un file audio o video allegato, B1 Admin genera automaticamente un feed podcast RSS per la tua chiesa -- non c'è nulla da attivare. Lo trovi nel pannello **Feed podcast** accanto all'elenco delle predicazioni (sotto il pannello **Playlist**): fai clic sull'icona di copia per copiare l'URL del feed, poi invia quell'URL ad Apple Podcasts, Spotify o a qualsiasi altra directory di podcast. Per sapere cosa contiene il feed, da dove provengono titolo e copertina, e come inviarlo, vedi [Feed podcast](./podcast-feed.md).

:::info
Le predicazioni che hanno solo un collegamento a un lettore incorporato (come un ID di video YouTube o Vimeo) non compaiono nel feed podcast -- le app per podcast hanno bisogno di un file multimediale diretto e scaricabile. Aggiungi un **URL del file audio** per includere una predicazione.
:::

## Programmare una predicazione per la diretta

Dopo aver aggiunto una predicazione, puoi farla riprodurre nella pagina della diretta in un orario di culto:

1. Nel menu Vai a, scegli **Predicazioni > Orari della diretta**.
2. Aggiungi o modifica un servizio e, sotto **Impostazioni video**, seleziona la tua predicazione dal menu a tendina **Predicazione**. Lascia **Ultima predicazione** per riprodurre sempre la predicazione con la **Data di pubblicazione** più recente.
3. La predicazione viene riprodotta all'orario programmato del culto (oppure prima, se è impostato **Avvia il video in anticipo**). Vedi [Diretta streaming](./live-streaming.md).

:::info
Per importare più predicazioni in una volta invece di aggiungerle una per una, usa lo strumento [Importazione in blocco](./bulk-import.md) per prelevare video direttamente dal tuo canale YouTube o Vimeo, oppure episodi da un feed podcast.
:::

## Articoli correlati

- [Playlist](./playlists.md) -- Organizza le predicazioni in serie
- [Feed podcast](./podcast-feed.md) -- Pubblica le tue predicazioni come podcast
- [Diretta streaming](./live-streaming.md) -- Configura la programmazione delle dirette
- [Importazione in blocco](./bulk-import.md) -- Importa più predicazioni in una volta
- [Predicazioni (per i membri)](../../b1-church/content/sermons.md) -- Come i membri guardano e ascoltano
