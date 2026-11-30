---
title: "Importazione in blocco"
description: "Importa in blocco video di predica da un canale YouTube o da un canale Vimeo, oppure episodi di podcast da un feed RSS, in B1 Admin, poi ordinali in una playlist."
---

# Importazione in blocco

<div class="article-intro">

La pagina Importazione in blocco ti permette di popolare rapidamente la tua libreria di prediche importando video da un canale YouTube o Vimeo, oppure episodi da un feed RSS di podcast. È il modo più veloce per portare i contenuti delle prediche già esistenti, invece di aggiungere una predica alla volta.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Ti serve l'autorizzazione **Modifica servizi** nella sezione **Contenuti** del tuo ruolo. Vedi [Ruoli e autorizzazioni](../settings/roles-permissions.md) se non hai accesso.
- Crea almeno una [playlist](./playlists.md) in cui importare le tue prediche; senza una playlist l'importazione non parte
- Tieni a portata di mano il tuo ID del canale YouTube, il nome del tuo canale Vimeo o l'indirizzo del feed del tuo podcast

</div>

## Scegliere la fonte {#choosing-your-source}

1. In B1 Admin, apri il [menu di salto](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra), espandi **Prediche** e fai clic su **Prediche**. Fai clic su **Aggiungi predica** e scegli **Importazione in blocco** dal menu. La pagina si apre su **/sermons/bulk**.
2. In **Scegli la fonte di importazione** vedrai tre opzioni:
   - **YouTube** -- "Importa video dai tuoi canali o playlist di YouTube"
   - **Vimeo** -- "Importa video dal tuo account Vimeo o dalle tue showcase"
   - **Feed RSS del podcast** -- Importa episodi da un feed di podcast come prediche audio
3. Fai clic sull'opzione della piattaforma in cui sono ospitate le tue prediche (oppure fai clic su **Importa da YouTube**, **Importa da Vimeo** o **Importa da feed podcast** sotto la relativa descrizione). Fai clic su **Indietro** in cima alla pagina per tornare alla scelta della fonte.

:::tip
Puoi tornare indietro e cambiare fonte in qualsiasi momento, se hai video su più di una piattaforma.
:::

## Prima di importare {#before-you-import}

Prima di importare i video ti serve almeno una playlist in cui organizzarli. Se non hai ancora creato alcuna playlist:

1. Torna alla pagina **Prediche** e individua il pannello **Playlist**.
2. Fai clic su **Crea la prima playlist** e compila titolo, descrizione, data di pubblicazione e miniatura.
3. Fai clic su **Salva**, quindi torna all'Importazione in blocco facendo clic su **Aggiungi predica** e scegliendo **Importazione in blocco**.

Vedi [Playlist](./playlists.md) per istruzioni dettagliate sulla creazione e la gestione delle playlist.

## Importare da YouTube {#importing-from-youtube}

1. Scegli **YouTube** e inserisci il tuo **ID canale YouTube** -- l'ID che inizia con `UC`, ad esempio `UCfiDl90gAfZMkgbeCqX1WiA`. Non è il nome del canale, il suo handle o il suo URL. In YouTube Studio apri **Impostazioni > Canale > Impostazioni avanzate** e copia l'**ID canale**.
2. Fai clic su **Recupera** (mentre lavora compare **Recupero in corso...**). B1 legge i video del canale, dal più recente, fino ai 250 più recenti. Se i video non possono essere caricati o il canale non ne contiene, compare "Impossibile caricare i video. Verifica l'ID del canale e riprova." oppure "Nessun video trovato per questo canale."
3. Una tabella elenca i video con una casella **Importa** e il **Titolo** di ciascuno. Seleziona la casella accanto a ogni video che vuoi importare.
4. Scegli una playlist dal menu a discesa **Importa nella playlist**.
5. Fai clic su **Importa**. Al termine torni alla scelta della fonte e le prediche compaiono nella tua libreria.

Ogni video importato diventa una predica con il suo titolo, la descrizione, la data di pubblicazione e la miniatura, collegata a YouTube tramite il suo ID video. I caratteri speciali presenti nei titoli e nelle descrizioni, come `&`, gli apostrofi e le virgolette, vengono importati così come sono scritti, e non come codici del tipo `&amp;`.

:::note
L'importazione da YouTube non porta con sé la durata di ogni video, quindi queste prediche non hanno una **Durata totale della predica** finché non le apri e non la imposti. Usa **Recupera** nel modulo **Modifica predica** della predica per compilarla, oppure digitala.
:::

## Importare da Vimeo {#importing-from-vimeo}

1. Scegli **Vimeo** e inserisci il tuo **ID canale Vimeo**. L'importazione legge un *canale* Vimeo: inserisci l'ultima parte dell'indirizzo del canale, quindi per `vimeo.com/channels/staffpicks` scrivi `staffpicks`. I video presenti solo nel tuo account o in una showcase, e non in un canale, non vengono trovati; aggiungili prima a un canale su Vimeo.
2. Fai clic su **Recupera**. B1 legge tutte le pagine del canale, dal più recente. Se il canale non può essere caricato o non ha video, compare un messaggio che lo indica.
3. Seleziona i video che vuoi sotto **Importa**, scegli una playlist da **Importa nella playlist** e fai clic su **Importa**.

Ogni video importato diventa una predica con il suo titolo, la descrizione, la data di pubblicazione, la miniatura e la durata, collegata a Vimeo tramite il suo ID video.

## Cosa aspettarsi dopo un'importazione di video {#what-to-expect-after-a-video-import}

Se fai clic su **Importa** senza aver scelto una playlist, compare "Seleziona una playlist"; senza alcun video selezionato, compare "Seleziona almeno un video da importare." Fai clic su **Annulla** per uscire senza importare.

Le importazioni da YouTube e da Vimeo non verificano se un video è già nella tua libreria. Eseguire due volte la stessa importazione crea una seconda copia di ogni video selezionato, quindi nelle esecuzioni ripetute seleziona solo i video nuovi, oppure rimuovi in seguito le copie in più con [Elimina selezionate](./managing-sermons.md#deleting-several-sermons-at-once).

:::info
L'importazione in blocco è ideale per iniziare quando stai migrando da un'altra piattaforma. Per aggiungere le singole prediche in seguito, usa invece la pagina [Gestire le prediche](./managing-sermons.md).
:::

## Importare episodi di podcast {#importing-podcast-episodes}

Se le tue prediche sono pubblicate come podcast (Spotify for Podcasters / Anchor, Buzzsprout, Podbean e simili), puoi importare gli episodi come prediche audio.

1. Scegli **Feed RSS del podcast** e incolla l'indirizzo del tuo feed in **URL del feed podcast**. Dove trovarlo:
   - **Spotify for Podcasters (Anchor)** -- **Impostazioni** > **Disponibilità** > **Distribuzione RSS**. L'indirizzo ha questo aspetto: `https://anchor.fm/s/…/podcast/rss`.
   - **Buzzsprout** -- il link **RSS Feed** nella dashboard del tuo podcast.
   - La maggior parte degli altri servizi mostra l'indirizzo del feed RSS nelle impostazioni o nella pagina di distribuzione del podcast.
2. Fai clic su **Recupera**. Il nome e l'immagine del podcast compaiono sopra una tabella dei suoi episodi (**Importa**, **Titolo**, **Data di pubblicazione**), fino ai 200 più recenti. Se il feed non può essere caricato, non è un feed RSS di podcast o supera i 5 MB, compare "Impossibile caricare il feed. Verifica l'indirizzo e riprova."; un feed i cui episodi non hanno file multimediali mostra "Nessun episodio trovato in questo feed."
3. I nuovi episodi vengono selezionati per te. Gli episodi il cui file audio è già associato a una predica della tua libreria sono contrassegnati **Già importato** e non possono essere selezionati, così nulla viene aggiunto due volte.
4. Deseleziona gli episodi che non vuoi, scegli una playlist in **Importa nella playlist** e fai clic su **Importa**. Senza una playlist compare "Seleziona una playlist"; senza nulla di selezionato, "Seleziona almeno un episodio da importare."

Ogni episodio diventa una predica audio: il suo titolo, la descrizione, la data di pubblicazione, l'immagine di copertina (quella dell'episodio o, se manca, quella del programma) e la durata vengono copiati, e il file multimediale dell'episodio diventa l'**URL del file audio** della predica. La predica non ha un fornitore video. Nell'app B1, i membri vedono **Ascolta** e **Scarica audio** su queste prediche, che sono incluse anche nel tuo [feed podcast](./podcast-feed.md).

L'importazione è una copia una tantum, non un collegamento in tempo reale al feed. Quando pubblichi nuovi episodi, torna qui ed esegui di nuovo l'importazione con lo stesso indirizzo del feed; vengono selezionati solo i nuovi episodi.

:::note
L'importazione prende il file multimediale allegato a ciascun episodio come audio della predica e non lo converte. Se gli episodi del tuo podcast sono file video, è meglio aggiungerli tramite YouTube, Vimeo o [Gestire le prediche](./managing-sermons.md), così vengono riprodotti nel lettore video.
:::

:::tip
Vuoi un elenco sul tuo sito web o nella tua app che rispecchi sempre il tuo podcast senza reimportarlo? Aggiungi l'elemento **Podcast** a una pagina nell'[editor di pagina del sito](../website/page-editor.md), poi aggiungi quella pagina come scheda **Pagina** nella tua [app mobile](../settings/mobile-app.md).
:::

## Articoli correlati {#related-articles}

- [Gestire le prediche](./managing-sermons.md) -- Modifica i dettagli delle prediche importate
- [Playlist](./playlists.md) -- Crea e gestisci le serie di predicazioni
- [Feed podcast](./podcast-feed.md) -- Pubblica le tue prediche come podcast
- [Trasmissione in diretta](./live-streaming.md) -- Configura la trasmissione in diretta dei tuoi servizi
