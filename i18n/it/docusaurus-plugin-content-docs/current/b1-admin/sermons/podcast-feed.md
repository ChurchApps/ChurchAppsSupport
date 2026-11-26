---
title: "Feed podcast"
description: "Pubblica le tue prediche come podcast da B1 Admin: trova l'URL del tuo feed, aggiungi file audio alle prediche, scopri cosa include il feed e invialo ad Apple Podcasts o Spotify."
---

# Feed podcast

<div class="article-intro">

B1 Admin genera automaticamente un feed RSS di podcast per la tua chiesa. Ogni predica a cui è allegato un file audio o video diretto diventa un episodio, così i membri possono seguire le tue prediche su Apple Podcasts, Spotify o qualsiasi altra app per podcast. Non c'è nulla da attivare: devi solo allegare l'audio alle tue prediche e comunicare l'indirizzo del feed alle directory in cui vuoi essere elencato.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Ti serve l'autorizzazione **Modifica servizi** nella sezione **Contenuti** del tuo ruolo. Vedi [Ruoli e autorizzazioni](../settings/roles-permissions.md) se non hai accesso.
- Almeno una predica con un **URL del file audio** (oppure un link diretto a un file `.mp3`, `.m4a` o `.mp4`). Un feed senza episodi viene rifiutato dalla maggior parte delle directory.
- Carica il tuo **Logo per sfondo chiaro** in [Aspetto](../website/appearance.md#logo-and-branding); viene usato come immagine del podcast.

</div>

## Trovare l'URL del tuo feed

1. In B1 Admin, apri il [menu di salto](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra), espandi **Prediche** e fai clic su **Prediche**.
2. Nella colonna di destra, sotto il pannello **Playlist**, trova il pannello **Feed podcast**. Mostra l'indirizzo del tuo feed, che termina con `/sermons/rss/` seguito dall'ID della tua chiesa, e il suggerimento "Invia questo URL ad Apple Podcasts / Spotify. Sono incluse solo le prediche con un file audio o video."
3. Fai clic sull'icona di copia accanto all'indirizzo. "URL del feed podcast copiato" conferma che è negli appunti.

Il feed è pubblico e non richiede l'accesso, quindi puoi incollarlo in qualsiasi app per podcast per vederne l'anteprima prima di inviarlo altrove.

## Quali prediche sono incluse

Il feed viene costruito dalla tua libreria pubblica di prediche ogni volta che un'app per podcast lo richiede, quindi è sempre aggiornato. Una predica diventa un episodio quando:

- Ha un **URL del file audio**, oppure il suo link video è un file multimediale diretto che termina con `.mp3`, `.m4a` o `.mp4`. Le prediche che incorporano solo un lettore di YouTube, Vimeo o Facebook sono escluse, perché le app per podcast richiedono un file scaricabile.
- La sua **Data di pubblicazione** è oggi o precedente, oppure non ha una data di pubblicazione. Una predica programmata per una data futura entra nel feed in quella data.

Ogni episodio riporta il **Titolo**, la **Descrizione**, la **Data di pubblicazione**, la **Durata totale della predica** (mostrata come durata dell'episodio) e la **Miniatura** (come immagine dell'episodio). Gli episodi sono elencati dal più recente.

:::info
I link live permanenti puntano a un lettore live e non a un file, quindi sono esclusi dal feed.
:::

## Titolo del feed e immagine

Il titolo e l'autore del podcast sono il nome della tua chiesa così come impostato in [Impostazioni della chiesa](../settings/church-settings.md). L'immagine dello show è il tuo **Logo per sfondo chiaro** da **Sito web > Aspetto**; le directory dei podcast si aspettano un'immagine quadrata di almeno 1400x1400 pixel, quindi un logo largo può essere rifiutato o ritagliato da alcune directory. Il feed è pubblicato in inglese e nella categoria **Religion & Spirituality > Christianity**.

## Aggiungere audio a una predica

Ci sono tre modi per portare un file riproducibile in una predica:

- **Incolla un link.** Apri la predica con **Modifica** e incolla un link diretto a un singolo file MP3 o M4A in **URL del file audio (per il podcast)**, poi clicca su **Salva**. Il link deve puntare al file stesso (di solito termina con `.mp3` o `.m4a`), non a una pagina di podcast o a un indirizzo di feed. Vedi [Dettagli della predica](./managing-sermons.md#sermon-details).
- **Carica un file.** Apri una predica già salvata, clicca su **Carica audio** sotto la casella **URL del file audio**, scegli un file MP3 o M4A (fino a 25 MB) e l'URL viene compilato per te. Clicca su **Salva**.
- **Importa un podcast esistente.** Se le tue prediche sono già pubblicate come podcast altrove, scegli **Aggiungi predica > Importazione in blocco > Feed RSS del podcast** per portare gli episodi come prediche audio in un'unica operazione. Vedi [Importare episodi di podcast](./bulk-import.md#importing-podcast-episodes).

Una predica può avere sia un video (per il tuo sito web e la tua app) sia un file audio (per il feed); il feed usa il file audio.

## Inviare il tuo feed

Ogni directory ti chiede l'indirizzo del feed una volta, poi controlla da sola i nuovi episodi secondo la propria pianificazione.

1. **Apple Podcasts** -- Accedi ad Apple Podcasts Connect, aggiungi un nuovo show con un feed RSS e incolla l'URL del feed. Apple esamina i nuovi show prima di elencarli.
2. **Spotify** -- In Spotify for Podcasters, scegli di aggiungere un podcast che già ospiti e incolla l'URL del feed; confermi la proprietà via email.
3. **Altre app e directory** (Amazon Music, Pocket Casts, Overcast e così via) -- Ognuna ha un'opzione "aggiungi un podcast tramite RSS" che accetta lo stesso URL.

Una volta elencato, le nuove prediche compaiono in ciascuna app quando questa legge di nuovo il feed, di solito entro poche ore dalla data di pubblicazione della predica.

:::tip
Compila la **Durata totale della predica** e una **Miniatura** quasi quadrata in ogni predica prima di pubblicarla. Le app per podcast mostrano la durata negli elenchi degli episodi e usano la miniatura come immagine dell'episodio.
:::

## Feed podcast, importazione di podcast e l'elemento Podcast

B1 ha tre funzioni legate ai podcast che è facile confondere:

- **Feed podcast** (questa pagina) pubblica *le tue* prediche *verso* le app per podcast.
- **Importazione del feed RSS del podcast** nell'[Importazione in blocco](./bulk-import.md#importing-podcast-episodes) copia gli episodi di un podcast che già gestisci *dentro* la tua libreria di prediche come prediche audio.
- L'elemento **Podcast** nell'[editor di pagina del sito](../website/page-editor.md) mostra gli episodi di qualsiasi feed esterno su una pagina del tuo sito web, senza aggiungerli alla tua libreria.

## Articoli correlati

- [Gestire le prediche](./managing-sermons.md) -- Aggiungi prediche e allega file audio
- [Importazione in blocco](./bulk-import.md) -- Importa gli episodi di un podcast esistente
- [Aspetto](../website/appearance.md) -- Carica il logo usato come immagine del podcast
- [Prediche (membri)](../../b1-church/content/sermons.md) -- Come i membri ascoltano le prediche audio nell'app
