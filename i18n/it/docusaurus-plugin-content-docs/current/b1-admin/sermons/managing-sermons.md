---
title: "Gestire le prediche"
description: "Gestisci la libreria delle predicazioni in B1 Admin: aggiungi prediche da YouTube, Vimeo o Facebook, recupera i loro dettagli, programma le date di pubblicazione, allega l'audio del podcast e sposta o elimina le prediche in blocco."
---

# Gestire le prediche

<div class="article-intro">

La pagina Prediche mostra l'intera libreria delle predicazioni. Da qui puoi aggiungere nuove predicazioni, modificare le voci esistenti, organizzare i contenuti per playlist e copiare l'indirizzo del tuo feed podcast. Ogni predica può collegarsi a un video ospitato su YouTube, Vimeo o Facebook (oppure a un URL di incorporamento personalizzato) e avere un file audio per il tuo podcast.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Ti serve l'autorizzazione **Modifica servizi** nella sezione **Contenuti** del tuo ruolo. Vedi [Ruoli e permessi](../settings/roles-permissions.md) se non hai accesso.
- Crea almeno una [playlist](./playlists.md) in cui organizzare le tue predicazioni
- Tieni pronti gli ID o gli URL dei video da YouTube, Vimeo o Facebook

</div>

## Visualizzare la libreria delle predicazioni {#viewing-your-sermon-library}

1. In B1 Admin, apri il [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra), espandi **Prediche** e fai clic su **Prediche**. La pagina è disponibile anche su **/sermons**.
2. La pagina Prediche mostra le tue voci in una tabella con la **Playlist** (oppure **Nessuna playlist**), il titolo (**Predica**) e la **Data di pubblicazione** di ogni predica, dalla più recente alla più vecchia, con un conteggio come "11 di 11 prediche". Digita nella casella **Cerca prediche per titolo o playlist...** per filtrare l'elenco; il conteggio si aggiorna per mostrare quante corrispondono, e compare "Nessuna predica trovata" quando non ne corrisponde nessuna. Le tue playlist sono elencate in un pannello **Playlist** accanto alla tabella (sopra di essa su telefono), con il pannello **Feed podcast** sotto di esso. Fai clic sul nome di una playlist per mostrare solo le sue prediche: la playlist viene evidenziata, accanto al conteggio compare un'etichetta con il suo nome e la casella di ricerca cerca solo all'interno di quella playlist. Fai di nuovo clic sulla playlist, o sulla **×** dell'etichetta, per mostrare tutte le prediche. Cambiare il filtro deseleziona le prediche che avevi selezionato.
3. Passa sopra una riga della predica e fai clic su **Modifica** per visualizzare o modificare i suoi dettagli.

Quando la libreria è vuota, la tabella mostra "Nessuna predica ancora" con un pulsante **Aggiungi la prima predica**, che apre lo stesso modulo di **Aggiungi predica**.

## Aggiungere una predica {#adding-a-sermon}

1. Fai clic sul pulsante **Aggiungi predica** nell'angolo in alto a destra e seleziona **Aggiungi predica** dal menu a discesa. Sopra l'elenco si apre un modulo **Modifica predica**, con il titolo **Nuova predica**, **YouTube** come fornitore e una durata di 90 minuti già compilati per te.
2. Seleziona una **Playlist** a cui assegnare la predica (oppure lasciala su **Nessuna**).
3. Scegli il tuo **Fornitore video** -- **YouTube**, **Vimeo**, **Facebook** o **URL di incorporamento personalizzato**. Consigliamo YouTube, perché funziona meglio con il sistema B1.
4. Inserisci l'**ID YouTube**, l'**ID Vimeo**, l'**ID predica** (Facebook) o l'**URL di incorporamento della predica**. Per YouTube, Vimeo e Facebook puoi incollare l'intero link del video e B1 mantiene solo l'ID:
   - YouTube: i link `youtube.com/watch?v=...`, `youtu.be/...`, `youtube.com/embed/...` e i link di YouTube Studio `studio.youtube.com/video/.../edit` funzionano tutti. L'ID è la sequenza di caratteri che segue `v=`.
   - Vimeo: `vimeo.com/123456789` oppure `player.vimeo.com/video/123456789`.
   - Facebook: `facebook.com/video.php?v=123456789`.
   - **URL di incorporamento personalizzato** accetta l'indirizzo completo di un lettore incorporabile e lo usa così com'è.
5. Per YouTube e Vimeo, fai clic su **Recupera** accanto alla casella dell'ID per importare automaticamente i dettagli della predica: titolo, descrizione, data di pubblicazione, durata e miniatura. Se i dettagli non possono essere caricati, compare "Impossibile recuperare i dettagli di questo video. Controlla l'ID oppure compilali tu." Per Facebook e per gli URL personalizzati non c'è il pulsante Recupera; compila tu i dettagli.
6. Apporta le modifiche che desideri (vedi [Dettagli della predica](#sermon-details)) e fai clic su **Salva**. Il modulo si chiude e la predica compare nell'elenco.

:::tip
Puoi anche aggiungere un URL di diretta permanente selezionando **Aggiungi URL di diretta permanente** dal menu a discesa **Aggiungi predica**. Questo crea un collegamento persistente con la diretta del tuo canale YouTube usando il tuo ID canale. Vedi [Configurare la tua diretta YouTube](./live-streaming.md#setting-up-your-youtube-live-stream).
:::

## Modificare una predica {#editing-a-sermon}

1. Fai clic su **Modifica** in una qualsiasi riga della predica nella tua libreria per aprirne i dettagli sopra l'elenco. Gli URL di diretta permanente aprono invece un modulo **Modifica URL di diretta permanente**, che non ha playlist né data di pubblicazione.
2. Aggiorna titolo, data, descrizione, miniatura, durata, collegamenti multimediali o file audio, se necessario.
3. Fai clic su **Salva** per applicare le modifiche, oppure su **Annulla** per chiudere il modulo.

Per rimuovere una predica, aprila, fai clic su **Elimina** e conferma "Sei sicuro di voler eliminare questa predica?".

### Aggiungere una predica a un'altra playlist {#adding-a-sermon-to-another-playlist}

Per inserire la stessa predica in una seconda playlist (ad esempio, una predica che appartiene sia a una serie sia a una raccolta "I migliori"), apri la predica, fai clic su **Aggiungi a un'altra playlist**, scegli la playlist dal menu a discesa che compare (la playlist attuale della predica non viene proposta) e fai clic su **Aggiungi**. Questo salva una copia della predica in quella playlist, quindi le modifiche successive a una copia non cambiano l'altra.

## Eliminare più prediche insieme {#deleting-several-sermons-at-once}

Per ripulire la libreria in un solo passaggio -- ad esempio dopo un'importazione in blocco che ha portato video che non ti servono -- seleziona le prediche ed eliminale insieme:

1. Spunta la casella all'inizio di ogni riga di predica che vuoi rimuovere. Per selezionare ogni predica dell'elenco, spunta la casella nella riga di intestazione. Se hai prima digitato nella casella di ricerca, seleziona solo le prediche che la ricerca mostra.
2. Fai clic su **Elimina selezionate** sopra la tabella. Il pulsante indica quante prediche sono selezionate, ad esempio **Elimina selezionate (3)**.
3. Nella finestra **Elimina le prediche selezionate**, controlla il conteggio e fai clic su **Elimina** per confermare, oppure su **Annulla** per conservarle.

Una selezione può mescolare prediche di playlist diverse e prediche con **Nessuna playlist**. Cambiare il testo di ricerca cancella la selezione. Mentre hai aperta una predica o una playlist per la modifica, le caselle sono disattivate.

Se alcune prediche non possono essere eliminate, compare "Alcune prediche non sono state eliminate. Riprova." e quelle prediche restano selezionate, così puoi fare di nuovo clic su **Elimina selezionate** per riprovare.

:::warning
L'eliminazione delle prediche non può essere annullata. Gli URL di diretta permanente non hanno casella di selezione e non possono essere eliminati in blocco; aprine uno con **Modifica** per rimuoverlo.
:::

## Spostare più prediche in una playlist {#moving-several-sermons-to-a-playlist}

Per riorganizzare la libreria in un solo passaggio -- ad esempio dopo un'importazione in blocco o quando dividi in due una serie lunga -- seleziona le prediche e spostale insieme:

1. Spunta la casella all'inizio di ogni riga di predica che vuoi spostare, oppure spunta la casella nella riga di intestazione per selezionare ogni predica dell'elenco. Per lavorare con le prediche di una sola playlist, digita prima il nome della playlist nella casella di ricerca; l'elenco mostra allora solo le prediche di quella playlist.
2. Fai clic su **Sposta in playlist** sopra la tabella. Il pulsante indica quante prediche sono selezionate, ad esempio **Sposta in playlist (3)**.
3. Scegli una playlist dal menu. Per togliere le prediche dalla loro playlist, scegli **Nessuna playlist**.

Un messaggio come "3 prediche spostate in Servizi di Pasqua" conferma lo spostamento, la colonna **Playlist** si aggiorna e la selezione si azzera. Se lo spostamento non riesce, compare "Alcune prediche non sono state spostate. Riprova." e le prediche restano selezionate, così puoi riprovare. Gli URL di diretta permanente non hanno casella di selezione e non possono essere spostati in questo modo.

## Dettagli della predica {#sermon-details}

Ogni voce di predica può includere:

- **Playlist** -- La serie a cui appartiene la predica, oppure **Nessuna**. Una predica mantiene il suo posto nella libreria se in seguito elimini la sua playlist; in quel caso mostra **Nessuna playlist**.
- **Fornitore video** e ID video -- Dove è ospitato il video della predica: YouTube, Vimeo, Facebook o un URL di incorporamento personalizzato.
- **Data di pubblicazione** -- Controlla quando la predica è visibile. Una predica con data di pubblicazione odierna o precedente (oppure senza data) compare subito sul tuo sito web, nell'app dei membri e nel feed podcast; una predica con data futura resta nascosta ovunque tranne che in B1 Admin fino a quella data, ed è così che programmi una predica in anticipo. Le predicazioni senza data mostrano **Non programmata** nell'elenco e finiscono in fondo.
- **Durata totale della predica** -- La lunghezza della predica, inserita in **Minuti** e **Secondi**. **Recupera** la compila per i video YouTube e Vimeo; le prediche importate con un'importazione in blocco da YouTube non hanno una durata finché non ne imposti una. L'app dei membri mostra la durata accanto alla predica, e le app dei podcast la usano come durata dell'episodio.
- **Miniatura** -- Un'immagine di anteprima mostrata nella tua libreria delle predicazioni, sul tuo sito web e nell'app. Fai clic sull'immagine per ritagliarla o sostituirla; l'editor mantiene la forma 16:9 e salva un'immagine di 640x360. Una predica senza miniatura usa la miniatura della sua playlist.
- **Titolo** -- Il nome della predica mostrato ai visitatori.
- **Descrizione** -- Un riepilogo del contenuto della predica.
- **URL del file audio (per il podcast)** -- Un collegamento diretto a **un** file MP3 o M4A per questa predica. Non è il posto per l'indirizzo del feed di un podcast: un feed incollato qui non viene riprodotto. Per importare un intero podcast, usa [Importazione in blocco](./bulk-import.md#importing-podcast-episodes). Puoi incollare un URL oppure, una volta salvata la predica, fare clic su **Carica audio** per caricare un file MP3 o M4A (fino a 25 MB) e compilare automaticamente la casella, poi fare clic su **Salva**. Le predicazioni con questo campo (o con un collegamento diretto a un file video) compilato sono incluse nel tuo [feed podcast](./podcast-feed.md), e i membri vedono **Ascolta** e **Scarica audio** nell'app.

## Collegarsi all'ultima predica {#linking-to-the-latest-sermon}

Il tuo sito web della chiesa ha un collegamento che apre sempre la tua predica più recente: `/sermons/latest` (ad esempio, `https://yourchurch.b1.church/sermons/latest`). Porta alla predica pubblica con la **Data di pubblicazione** più recente, così puoi inserirlo una volta in un menu di navigazione, in una newsletter o in una firma email e non aggiornarlo mai più. Se non ci sono prediche, apre la pagina Prediche. Vedi [Prediche](../../b1-church/content/sermons.md#browsing-sermons-on-the-website) per ciò che vedono i visitatori.

## Il tuo feed podcast {#your-podcast-feed}

Non appena almeno una predica ha un file audio o video allegato, B1 Admin genera automaticamente un feed RSS podcast per la tua chiesa -- non c'è nulla da attivare. Lo trovi nel pannello **Feed podcast** accanto all'elenco delle prediche (sotto il pannello **Playlist**): fai clic sull'icona di copia per copiare l'URL del feed, quindi invia quell'URL ad Apple Podcasts, Spotify o a qualsiasi altra directory di podcast. Per sapere cosa contiene il feed, da dove provengono titolo e copertina e come inviarlo, vedi [Feed podcast](./podcast-feed.md).

:::info
Le predicazioni che rimandano soltanto a un lettore incorporato (come un ID video di YouTube o Vimeo) non compaiono nel feed podcast: le app dei podcast richiedono un file multimediale diretto e scaricabile. Aggiungi un **URL del file audio** per includere una predica.
:::

## Programmare una predica per la trasmissione in diretta {#scheduling-a-sermon-for-live-stream}

Dopo aver aggiunto una predica, puoi farla riprodurre nella pagina della diretta in un orario di culto:

1. Nel menu Jump, scegli **Prediche > Orari trasmissioni in diretta**.
2. Aggiungi o modifica un servizio e, sotto **Impostazioni video**, seleziona la tua predica dal menu a discesa **Predica**. Lascialo su **Ultima predica** per riprodurre sempre la predica con la **Data di pubblicazione** più recente.
3. La predica viene riprodotta all'orario del servizio programmato (o prima, se è impostato **Avvia video in anticipo**). Vedi [Trasmissione in diretta](./live-streaming.md).

:::info
Per importare più prediche in una volta sola invece di aggiungerle una alla volta, usa lo strumento [Importazione in blocco](./bulk-import.md) per prelevare i video direttamente dal tuo canale YouTube o Vimeo, oppure gli episodi da un feed podcast.
:::

## Articoli correlati {#related-articles}

- [Playlist](./playlists.md) -- Organizza le predicazioni in serie
- [Feed podcast](./podcast-feed.md) -- Pubblica le tue prediche come podcast
- [Trasmissione in diretta](./live-streaming.md) -- Configura il calendario delle dirette
- [Importazione in blocco](./bulk-import.md) -- Importa più predicazioni in una volta sola
- [Prediche (membri)](../../b1-church/content/sermons.md) -- Come i membri guardano e ascoltano
