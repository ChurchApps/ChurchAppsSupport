---
title: "Aspetto"
description: "Imposta colori, caratteri, spaziature, logo e navigazione per il sito web della tua chiesa in B1 Admin, oltre a widget, analisi GA4, reindirizzamenti e CSS personalizzato."
---

# Aspetto

<div class="article-intro">

La pagina Aspetto ti permette di personalizzare l'aspetto complessivo del sito web della tua chiesa. Dai colori e i caratteri alle spaziature e al CSS personalizzato, puoi controllare ogni aspetto visivo del sito da un unico punto.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Completa la [configurazione iniziale](./initial-setup.md) del tuo sito web
- Tieni pronto il logo della chiesa in formato PNG con sfondo trasparente e proporzioni 4:1
- Conosci i colori del brand della tua chiesa (valori esadecimali), se disponi di una guida di stile

</div>

## Accedere alle impostazioni di aspetto {#accessing-appearance-settings}

1. In B1 Admin, apri il [menu di salto](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra) ed espandi **Sito web**.
2. Fai clic su **Aspetto**.
3. Si apre la pagina **Stili del sito**. La scheda **Tema, caratteri e piè di pagina** mostra a sinistra l'elenco **Impostazioni di stile** e a destra un'anteprima di un sito di esempio. Come indica la pagina, si tratta di un sito di esempio con i tuoi colori, caratteri e loghi, non dei tuoi contenuti effettivi; applica anche il tuo CSS personalizzato così puoi verificarne l'effetto. Sotto ci sono le schede **Annuncio e widget** e **Reindirizzamenti e statistiche**.

Se la tua chiesa ha più di un sito web, usa il selettore dei siti nell'intestazione per scegliere di quale sito modificare gli stili. Vedi [Aspetto e più siti web](#appearance-and-multiple-websites).

## Tavolozza dei colori {#color-palette}

1. Fai clic su **Tavolozza dei colori** nel pannello Impostazioni di stile.
2. In **Valori dei colori** vedrai i cinque **Colori di base** -- **Chiaro** (la tonalità più chiara, per gli sfondi delle sezioni), **Accento chiaro** (accento morbido per sfondi discreti), **Accento** (accento principale per pulsanti ed evidenziazioni), **Accento scuro** (accento intenso per titoli e link) e **Scuro** (la tonalità più scura, per il testo) -- e i **Colori semantici**: **Primario** (pulsanti e link principali), **Secondario**, **Successo**, **Avviso** ed **Errore**. I colori di base sono i campioni offerti ovunque nell'editor delle pagine; i colori semantici determinano le scelte di **Colore** dell'elemento **Link pulsante** e i messaggi di stato. **Primario** colora anche i pulsanti integrati del tuo sito pubblico e delle pagine incorporate (ad esempio i pulsanti dei moduli di donazione, iscrizione e registrazione); se non è salvato alcun Primario, usano il tuo colore **Accento**.
3. Fai clic su un campione di colore qualsiasi per aprire il selettore dei colori. Trascina il cursore oppure inserisci un valore esadecimale per scegliere il colore.
4. L'**Anteprima delle combinazioni di colori** mostra ogni abbinamento dei tuoi colori di base come sfondo e testo, così puoi vedere quali si leggono bene insieme.
5. Usa le **Tavolozze suggerite** (sedici schemi già pronti, da **Tavolozza 1** a **Tavolozza 16**) per partire da uno schema di colori già pronto. Facendo clic su una tavolozza si caricano nell'editor solo i suoi cinque colori di base; i tuoi colori semantici restano invariati.
6. Fai clic su **Salva tavolozza** per applicare i colori al sito, oppure su **Annulla** per scartarli.

## Tipografia {#typography}

1. Fai clic su **Caratteri** nel pannello Impostazioni di stile.
2. Fai clic sul pulsante **Carattere dei titoli** o **Carattere del testo** per aprire il selettore **Seleziona un carattere**, che elenca i Google Fonts per popolarità, dieci per pagina, ciascuno con una riga **Esempio** in quel carattere. Digita in **Cerca** per trovare un carattere per nome, oppure usa il **Filtro categoria** (**Graziato**, **Senza grazie**, **Decorativo**, **Corsivo a mano** o **Monospazio**). Fai clic su un carattere per sceglierlo. Puoi anche fare clic su una delle **Combinazioni di caratteri popolari** -- abbinamenti di Open Sans, Montserrat, Oswald, Roboto, Poppins, Playfair Display, Lato, Raleway e Inter -- per impostare entrambi i caratteri insieme. L'**Anteprima tipografica** mostra titoli e testo con le tue scelte attuali.
3. Fai clic su **Salva caratteri** per applicare le tue scelte.
4. Per regolare la gerarchia delle dimensioni dal Titolo 1 al Titolo 4, fai clic su **Scala tipografica** nel pannello Impostazioni di stile. Imposta la **Dimensione base (px)** del testo (da 12 a 24, predefinita 16), il **Moltiplicatore scala** applicato a ogni livello di titolo (da 1,1 a 2, predefinito 1,25) e l'**Altezza di riga** del testo (da 1 a 2,5, predefinita 1,6). L'**Anteprima** mostra la dimensione in pixel risultante di ogni titolo e del testo piccolo. Fai clic su **Salva tipografia**.

## Spaziatura {#spacing}

1. Fai clic su **Scala delle spaziature** nel pannello Impostazioni di stile.
2. Regola i sei **Valori di spaziatura** in pixel: **Extra piccolo** (predefinito 4), **Piccolo** (8), **Medio** (16), **Grande** (24), **Extra grande** (32) e **2X grande** (48). Gli **Esempi pratici** sotto -- una riga di icone, una scheda, una sezione hero e un banner a tutta larghezza -- si ridisegnano mentre digiti, così puoi vedere come ogni valore influisce sul layout.
3. Fai clic su **Salva spaziatura** per applicare i valori a tutto il sito. Sono anche i passi a cui si agganciano le maniglie di spaziatura dell'editor delle pagine.

## Logo e identità visiva {#logo-and-branding}

1. Fai clic su **Logo** nel pannello Impostazioni di stile.
2. Sotto **Loghi principali**, fai clic su **Carica Logo per sfondo chiaro** e **Carica Logo per sfondo scuro** (oppure **Modifica ...** per sostituirne uno). Ciascuno apre uno strumento di ritaglio bloccato su proporzioni 4:1 e salvato a 1280 x 320 pixel, quindi usa un logo orizzontale con sfondo trasparente.
3. Sotto **SEO e risorse del browser**, carica un'**Immagine per i social** per le anteprime dei collegamenti (ritagliata a 1200 x 630) e una **Favicon** per l'icona della scheda del browser (quadrata, salvata a 400 x 400; viene creata automaticamente una copia 16 x 16). L'immagine per i social è quella che compare quando qualcuno condivide un collegamento al tuo sito su Facebook, in un messaggio o in un'altra app. La ritagli in una forma larga 1200 x 630 pixel, e viene salvata esattamente come ritagliata, riempiendo tutta l'anteprima senza bordi.
4. Se vuoi, inserisci un **Nome breve PWA** (fino a 12 caratteri) — il nome mostrato sotto l'icona dell'app della chiesa quando qualcuno la aggiunge alla schermata Home del telefono.
5. Fai clic su **Salva modifiche**. Le immagini caricate non vengono memorizzate finché non salvi, quindi se provi a chiudere o ricaricare la scheda del browser prima, il browser ti avvisa che hai modifiche non salvate.

I loghi sono condivisi da tutti i siti web della tua chiesa, dall'app e dai materiali stampati, come i fogli di presenza.

:::tip
Per risultati migliori, usa un logo in formato PNG con sfondo trasparente. Così appare bene sia su sfondi chiari sia su sfondi scuri, sul sito web e nell'[app mobile](../settings/mobile-app.md).
:::

## Stili di navigazione {#navigation-styles}

Personalizza i colori della barra di navigazione del sito, sia per la modalità piena sia per quella trasparente:

1. Fai clic su **Navigazione** nel pannello Impostazioni di stile
2. Configura i colori per **Intestazione (piena)** e **Intestazione sopra l'hero (trasparente)**
3. Fai clic su **Salva navigazione** per applicare i colori di navigazione

Per istruzioni dettagliate, vedi [Stili di navigazione](./navigation-styles.md).

## Piè di pagina del sito {#site-footer}

Fai clic su **Piè di pagina del sito** nel pannello Impostazioni di stile per aprire il piè di pagina nell'editor dei blocchi. Costruiscilo come una qualsiasi sezione di pagina — ad esempio, l'indirizzo, gli orari dei servizi e i link ai social — e fai clic su **Esci** quando hai finito. Il piè di pagina compare in fondo a ogni pagina che usa il layout **Intestazione e piè di pagina**; finché non vi aggiungi contenuti, i visitatori vedono un piè di pagina predefinito con il tuo logo per sfondo scuro, il nome della chiesa e l'indirizzo. Ciascuno dei tuoi siti web ha il proprio piè di pagina. Puoi anche raggiungere il piè di pagina da qualsiasi pagina dell'editor tramite **Altro** (⋮) > **Modifica piè di pagina del sito**. Vedi [Il piè di pagina del sito è un blocco](./blocks.md#your-site-footer-is-a-block).

## Annuncio e widget {#announcement--widgets}

I widget del sito compaiono su ogni pagina del sito, sovrapposti al contenuto della pagina:

- **Banner di annuncio** -- Una barra chiudibile in cima al sito per messaggi urgenti, come un evento imminente o una modifica di orario del servizio.
- **Lanciatore** -- Un pulsante flottante che apre un menu di accesso rapido, ad esempio collegamenti per le donazioni, il check-in o il bollettino.

1. Trova la scheda **Annuncio e widget** sotto le Impostazioni di stile.
2. Per la **Barra degli annunci**, seleziona **Attivato** e compila il **Testo**, un **URL del collegamento** e un **Testo del collegamento** facoltativi, oltre al **Colore di sfondo** e al **Colore del testo**. Imposta una **Data di inizio** e una **Data di fine** per mostrare la barra solo in quel periodo. Seleziona **Fai scorrere il testo lungo la barra** per tenere la barra su una sola riga e far scorrere il messaggio (e il suo link) da destra a sinistra. Lo scorrimento si ferma quando un visitatore passa sopra la barra, la preme o vi si sposta con Tab fino al suo link, e i visitatori il cui dispositivo è impostato per ridurre il movimento vedono invece la barra normale a capo.
3. Per il **Lanciatore**, seleziona **Attivato**, poi fai clic su **Aggiungi azione** per ogni collegamento (fino a cinque) e assegnagli un'**Etichetta**, un **URL** e un'**Icona**. Scegli la sua **Posizione** (in basso a destra o in basso a sinistra) e il suo **Colore**.
4. Fai clic su **Salva**.

Deseleziona **Attivato** e fai clic su **Salva** per disattivare un widget. Questi widget si applicano a tutti i siti web della tua chiesa.

## Reindirizzamenti e statistiche {#redirects--analytics}

La scheda **Reindirizzamenti e statistiche** (sotto le Impostazioni di stile) contiene due impostazioni non correlate ma spesso necessarie:

- **Statistiche** -- Aggiungi il tuo **ID di misurazione GA4** (formato `G-XXXXXXXXXX`) e fai clic su **Salva** per monitorare il traffico dei visitatori sul sito. Lo stesso ID registra anche le visualizzazioni di pagina nell'app B1 della tua chiesa (il portale membri su `/mobile`, inclusa l'app installata), con un `display_mode` pari a `installed` oppure `browser`, così in Google Analytics puoi distinguere le visite dall'app installata da quelle dal browser.
- **Reindirizzamenti** -- Associa un vecchio percorso URL a uno nuovo, così i collegamenti a una pagina spostata o rinominata continuano a funzionare invece di restituire un errore 404. Inserisci il **Percorso di origine** precedente e il nuovo **Percorso di destinazione**, poi fai clic su **Aggiungi**. Il reindirizzamento viene salvato subito ed elencato sopra i campi; fai clic sulla sua icona di eliminazione per rimuoverlo. I percorsi vengono salvati in minuscolo, con una barra iniziale e senza barra finale. Entrambi i percorsi sono obbligatori, non possono essere uguali, e una chiesa può avere fino a 200 reindirizzamenti. Un reindirizzamento ha anche la precedenza sulle pagine integrate di B1 (`/sermons`, `/stream`, `/donate`, `/bible` e `/votd`), così puoi inviare quell'indirizzo altrove (ad esempio, alla pagina delle tue prediche o a un canale YouTube). Non sostituisce una pagina che hai costruito tu allo stesso indirizzo: elimina prima quella pagina se vuoi che il reindirizzamento venga applicato.

## CSS personalizzato e JavaScript {#custom-css-and-javascript}

1. Fai clic su **CSS e Javascript** nel pannello Impostazioni di stile.
2. Aggiungi **CSS personalizzato** per sovrascrivere gli stili predefiniti per personalizzazioni avanzate. Per scegliere come target una sezione o un elemento, assegnagli una **classe CSS** nell'[editor di pagina](./page-editor.md#section-styles) e scrivi qui una regola per quella classe.
3. Aggiungi **HTML personalizzato** per codici di tracciamento o altri script. Questi script vengono caricati anche nell'app dei membri della tua chiesa, a meno che tu non abbia salvato script separati per l'app in [JavaScript dell'app](../settings/mobile-app.md#app-theme). Ad esempio, se aggiungi qui Logos RefTagger, anche i riferimenti biblici negli articoli di [Notizie](/docs/b1-church/content/news) aperti nell'app vengono taggati.
4. Usa le sezioni **Esempi comuni di CSS** ed **Esempi comuni di JavaScript** per frammenti già pronti, poi fai clic su **Salva modifiche**.

:::warning
Il CSS personalizzato è potente, ma se usato in modo errato può rompere il layout del sito. La maggior parte delle chiese riesce a ottenere l'aspetto desiderato con i controlli integrati di colore, carattere e spaziatura. Usa il CSS personalizzato solo se hai familiarità con lo sviluppo web.
:::

:::info
Il tuo sito applica una Content Security Policy che blocca gli script inline provenienti da qualsiasi altra fonte. Il campo **HTML personalizzato** qui, e l'[elemento HTML](./page-editor.md#using-the-html-element) delle singole pagine, sono le eccezioni affidabili: il codice salvato lì viene eseguito così com'è, quindi incolla script solo da fonti di cui ti fidi (tag di analisi, widget di chat e incorporamenti simili).
:::

## Temi di stile {#style-themes}

Se vuoi un punto di partenza rapido, le **Tavolozze suggerite** nella sezione Tavolozza dei colori offrono temi già pronti con colori coordinati. Facendo clic su uno lo carichi, puoi modificare a piacere qualsiasi colore, poi fai clic su **Salva tavolozza**. Un [modello di sito](./site-templates.md) imposta anche una coppia di tavolozza e caratteri, ma solo su un sito che non ha mai salvato una tavolozza.

## Aspetto e più siti web {#appearance-and-multiple-websites}

Se la tua chiesa gestisce [più di un sito web](./managing-pages.md#multiple-websites), le impostazioni **Tavolozza dei colori**, **Caratteri**, **Scala tipografica**, **Scala delle spaziature**, **Navigazione**, **CSS e Javascript** e **Piè di pagina del sito** appartengono al sito selezionato nel selettore dei siti. Un nuovo sito parte mostrando gli stili del sito principale; la prima volta che salvi una di queste impostazioni per esso, ottiene una propria copia e da quel momento i due siti possono divergere.

Le impostazioni **Logo**, **Annuncio e widget** e **Reindirizzamenti e statistiche** sono condivise da tutti i siti web della tua chiesa.

## Passaggi successivi {#next-steps}

- [Gestire le pagine](./managing-pages.md) -- Costruisci e organizza le pagine del sito
- [File](./files.md) -- Carica i contenuti multimediali per il tuo sito
