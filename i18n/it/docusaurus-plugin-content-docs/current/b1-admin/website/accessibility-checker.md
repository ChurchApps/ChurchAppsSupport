---
title: "Controllo di accessibilità"
description: "Esegui il controllo di accessibilità dell'editor di pagina di B1 Admin per trovare testo alternativo mancante, contrasto basso, ordine dei titoli errato e link vuoti prima di pubblicare."
---

# Controllo di accessibilità

<div class="article-intro">

L'editor di pagina include un controllo di accessibilità integrato che analizza la pagina alla ricerca dei problemi più comuni che impediscono ai visitatori con lettori di schermo o con ipovisione di usarla. Lavora sul contenuto dell'editor, ti indica la sezione che richiede attenzione e ti dice cosa modificare.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Apri una pagina o un blocco nell'[editor di pagina](./page-editor.md)
- Ti serve l'autorizzazione **Modifica contenuti** (content.edit)

</div>

## Eseguire il controllo

1. Nella barra degli strumenti dell'editor, fai clic sull'icona **Controlla accessibilità** (la figura con le braccia tese, a destra di **Aggiungi contenuto**). Quando la pagina presenta problemi, l'icona porta un badge arancione con il conteggio e il suo suggerimento dice *N problemi di accessibilità da controllare*.
2. Il pannello **Accessibilità** si apre a destra con il sottotitolo **Correggi questi punti prima di pubblicare la pagina**. La barra in alto mostra i totali come *N errori* e *N avvisi*.
3. I problemi sono raggruppati sotto **Intera pagina** (problemi che riguardano la pagina nel suo insieme, come un H1 mancante), poi **Sezione 1**, **Sezione 2** e così via, nell'ordine della pagina. Ogni problema mostra un'etichetta della regola -- **Testo alternativo mancante**, **Contrasto basso**, **Ordine dei titoli** oppure **Testo del link vuoto** -- e una frase che spiega esattamente cosa correggere.
4. Fai clic sull'icona **Mostra nella pagina** (il mirino) accanto a un titolo di sezione per far scorrere l'editor fino a quella sezione e evidenziarla.
5. Correggi il problema nelle impostazioni della sezione o dell'elemento e clicca su **Salva**. Il pannello ricontrolla la pagina mentre lavori; quando non resta nulla mostra **Nessun problema di accessibilità trovato** con la nota *Le immagini hanno un testo alternativo, i colori rispettano i minimi di contrasto e i titoli sono in ordine.*

Clicca sulla **X** nell'intestazione del pannello per chiuderlo. Il badge sull'icona della barra continua a mostrare il conteggio attuale mentre modifichi.

## Cosa viene controllato

### Testo alternativo mancante (errore)

Il testo alternativo è ciò che un lettore di schermo legge al posto di un'immagine. Il controllo segnala:

- Un elemento **Immagine**, **Testo con foto** o **Scheda** che ha una foto ma un **Etichetta foto** vuota. Messaggio: *All'immagine manca il testo alternativo. Aggiungi una descrizione perché gli screen reader possano trasmetterla.*
- Una foto di una **Galleria** senza **Testo alternativo**. Messaggio: *All'immagine 2 della galleria manca il testo alternativo.* (con la posizione della foto nella galleria)

Per correggere, apri l'elemento e descrivi l'immagine in una frase breve -- cosa mostra e perché è lì. Le foto delle testimonianze sono considerate decorative e non vengono controllate.

### Contrasto basso (avviso)

Il testo deve avere un contrasto sufficiente rispetto allo sfondo per essere leggibile. Per ogni sezione il cui **Sfondo** è un colore specifico (un valore esadecimale come `#336699`, non un campione della tavolozza), il controllo confronta il **Colore del testo** e il **Colore dei titoli** della sezione con esso. Tutto ciò che è sotto un rapporto di 4,5:1 viene segnalato, ad esempio *Testo #EEEEEE sullo sfondo #FFFFFF ha un rapporto di contrasto di 1,17:1, sotto il minimo di 4,5:1.*

Per correggere, apri i **Colori** della sezione, scegli una combinazione dalla scheda **Suggeriti** (quegli abbinamenti sono scelti per il contrasto), oppure scegli un colore personalizzato più scuro o più chiaro. Le sezioni che usano campioni della tavolozza o uno sfondo con immagine non vengono controllate, quindi assicurati tu che restino leggibili -- un **Colore di sovrapposizione** scuro con una **Opacità dello sfondo** più alta aiuta il testo a stare sulle foto.

### Ordine dei titoli (avviso)

I titoli danno agli utenti di lettori di schermo una struttura della pagina. Il controllo legge i titoli all'interno del testo di **Testo**, **Testo con foto** e **Scheda**, e le descrizioni **Espandibile**, nell'ordine della pagina, e segnala:

- *Questa pagina non ha un titolo H1. Aggiungi un titolo di primo livello come titolo della pagina.* (elencato sotto **Intera pagina**)
- *Questa pagina ha più di un titolo H1. Usa un solo H1 come titolo della pagina.*
- *Il livello del titolo passa da H2 a H4. Aumenta i livelli dei titoli uno alla volta.*

Per correggere, apri l'elemento di testo e cambia lo stile del titolo nella barra degli strumenti del testo ricco: un **Titolo 1** per il titolo della pagina, **Titolo 2** per ogni parte principale, **Titolo 3** sotto quelle, e così via. Le pagine senza alcun titolo non vengono segnalate.

### Testo del link vuoto (avviso)

Un link che non ha nulla da leggere viene annunciato solo come "link". Il controllo segnala:

- Un link nel testo ricco senza testo, titolo o testo alternativo dell'immagine al suo interno. Messaggio: *Un link non ha testo leggibile. Aggiungi del testo perché lo scopo sia chiaro.*
- Un **Link pulsante** che ha un **URL** ma nessun **Testo**. Messaggio: *Questo pulsante porta a /visit ma non ha un'etichetta di testo.* (con l'URL del pulsante)
- Una **Scheda** che ha un **URL del link** ma nessun **Titolo** e nessun testo. Messaggio: *Questa scheda porta a /groups ma non ha un titolo o un testo.* (con l'URL della scheda)

Per correggere, dai al pulsante o alla scheda un'etichetta che dica dove porta ("Pianifica la tua visita" invece di "Clicca qui"), oppure rimuovi il link di troppo dal testo.

:::info
Il controllo riguarda solo il contenuto della pagina. La barra di navigazione, il piè di pagina e gli elementi che importano dati della chiesa (prediche, gruppi, calendari) sono già progettati per essere accessibili. Per i blocchi, apri il blocco nell'editor ed esegui lì il controllo.
:::

## Articoli correlati

- [Usare l'editor di pagina](./page-editor.md) -- Dove si trova il controllo e come modificare sezioni ed elementi
- [Riferimento degli elementi](./element-reference.md) -- Dove si trovano i campi di testo alternativo, titolo e link di ciascun elemento
- [Aspetto](./appearance.md) -- Scegli una tavolozza per tutto il sito con abbinamenti leggibili
