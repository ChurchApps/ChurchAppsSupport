---
title: "Riferimento degli elementi"
description: "Ogni elemento dell'editor di pagina di B1 Admin con tutte le sue impostazioni: layout, testo, multimedia, dati della chiesa, donazioni, moduli, calendari e incorporamenti avanzati."
---

# Riferimento degli elementi

<div class="article-intro">

Gli elementi sono i blocchi da costruzione che inserisci in una sezione nell'[editor di pagina](./page-editor.md). Questa pagina elenca ogni elemento del pannello **Aggiungi elementi** e ogni impostazione del suo gruppo **Contenuto**, così sai cosa fa ogni campo prima di compilarlo. I gruppi **Stile** e **Animazione** sono uguali per la maggior parte degli elementi e vengono descritti una sola volta alla fine.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Ti serve il permesso **Modifica contenuti** (content.edit) per aprire l'editor
- Leggi prima [Usare l'editor di pagina](./page-editor.md) per sapere come aggiungere, selezionare, spostare e formattare gli elementi
- Carica le foto e i documenti che pensi di usare in [File](./files.md); i pulsanti **Seleziona foto** qui sotto aprono la stessa galleria. La sua scheda **Foto stock** ti permette anche di cercare foto gratuite di Pexels e, sotto **Modelli del sito web · Immagini generate con IA**, le dodici immagini generate con IA usate dai [modelli del sito](./site-templates.md) (digitando un termine di ricerca le restringi anche). Scegliendo una foto cercata o di un modello si apre lo strumento di ritaglio, così puoi inquadrarla prima.

</div>

## Come funzionano le impostazioni degli elementi {#how-element-settings-work}

Fai clic su un elemento per selezionarlo: sopra di esso compare una barra degli strumenti mobile e le sue impostazioni si aprono nel pannello a destra (anche il doppio clic apre le impostazioni). Il pannello contiene:

- **Visibilità:** gli interruttori in alto -- **Nascondi su desktop** e **Nascondi su mobile** -- che nascondono l'elemento solo su quella dimensione dello schermo.
- **Contenuto** -- i campi propri dell'elemento, elencati qui sotto per ciascuno.
- **Stile** -- sostituzioni per l'elemento di spaziatura, dimensione, bordo, colore e carattere (vedi [Gruppo Stile](#style-group)).
- **Animazione** -- un effetto che si attiva quando l'elemento scorre nella vista (vedi [Gruppo Animazione](#animation-group)).
- **Avanzate** -- una casella **Classe CSS** (vedi [Gruppo Avanzate](#advanced-group)).

Fai clic su **Salva** in fondo al pannello per mantenere le modifiche, oppure su **Annulla** per scartarle. **Elimina** rimuove l'elemento; il collegamento **Duplica** nell'intestazione del pannello ne crea una copia subito dopo. Se fai clic su un altro elemento mentre il pannello ha modifiche non salvate, l'editor chiede **Scartare le modifiche?** -- scegli **Continua a modificare** oppure **Scarta**.

I campi indicati come "testo ricco" aprono una barra di formattazione per titoli, testo in grassetto e corsivo, elenchi, collegamenti e allineamento. Tutto ciò che scrivi lì viene salvato come HTML.

:::info
Il pannello **Aggiungi elementi** raggruppa gli elementi in schede: **Comuni** (elementi di layout e di contenuto), **Multimedia**, **Chiesa** (elementi che prendono dati dal resto di B1) e **Avanzati**. **Tutti** mostra ogni cosa, e una scheda **Blocchi** compare quando hai almeno un [blocco riutilizzabile](./blocks.md). I titoli che seguono seguono queste schede.
:::

## Comuni: elementi di layout {#common-layout-elements}

### Riga {#row}

Divide una sezione in colonne affiancate. Inserisci altri elementi in ciascuna colonna.

- **Opzioni comuni** -- **Metà** (due colonne uguali), **Terzi**, **Quarti**, **Quinti** (cinque colonne uguali) oppure **Personalizzato**.
- **Personalizzato** -- una tabella con una riga per colonna. La **Larghezza** di ogni colonna è in dodicesimi della pagina (da **1 - 1/12** a **12 - Intera**). Fai clic su **Aggiungi colonna** o **Rimuovi** per cambiare il numero di colonne. Le larghezze devono sommare 12; la tabella mostra **Totale: 12/12** in verde quando è così, e la riga non può essere salvata finché non lo è.
- **Rendi uguali tutte le colonne** -- visibile con **Personalizzato**. Spuntala per disegnare ogni colonna alla stessa larghezza su desktop, qualunque larghezza tu abbia scelto; è utile per cinque o sette colonne che i dodicesimi non riescono a dividere in parti uguali.
- **Anteprima** -- una barra colorata che mostra le larghezze risultanti delle colonne.
- **Mostra dimensioni mobile** -- apre la tabella **Personalizza layout mobile**, con una **Larghezza mobile** per ogni colonna (**12 - Intera** per impostazione predefinita, così le colonne si impilano sui telefoni). Le larghezze mobile non devono sommare 12; ad esempio due colonne impostate a 6 stanno affiancate anche su un telefono.
- **Mostra ordine mobile** -- apre la tabella **Personalizza ordine mobile**, dove assegni a ogni colonna la posizione **Ordine mobile**, così ad esempio una colonna con una foto compare sopra il suo testo sui telefoni anche se a destra su desktop.

Cambiare il numero di colonne aggiunge o rimuove colonne nella pagina; il contenuto di una colonna rimossa viene eliminato.

### Riquadro {#box}

Un contenitore con stile che raggruppa altri elementi. Inserisci gli elementi nel riquadro.

- **Angoli arrotondati** -- arrotonda gli angoli del riquadro.
- **Traslucido** -- rende in parte trasparente lo sfondo del riquadro, così lascia intravedere la sezione dietro.
- Nel gruppo **Stile**, un riquadro ha anche lo stesso selettore **Colori attuali** di una sezione: una scheda **Suggeriti** con gli abbinamenti della tavolozza, e una scheda **Personalizzati** con **Tipo di sfondo** (**Colore**, **Immagine** oppure **Video Youtube**), **Colore titolo**, **Colore testo** e **Colore collegamento**. Con uno sfondo immagine puoi anche fare clic sull'immagine per impostarne il **Punto focale**, e impostare **Opacità sfondo** e **Colore di sovrapposizione**. Vedi [Stili delle sezioni](./page-editor.md#section-styles) per ciò che fa ciascuno di questi.

### Carosello {#carousel}

Scorre una serie di diapositive a larghezza piena. Ogni diapositiva è un contenitore: usa i puntini sotto il carosello nell'editor per passare a una diapositiva, poi inserisci gli elementi al suo interno.

- **Altezza (px)** -- l'altezza del carosello (predefinita 250).
- **Diapositive** -- quante diapositive avere. Aumentando il numero si aggiungono diapositive vuote; diminuendolo si eliminano le ultime diapositive e il loro contenuto.
- **Animazione** -- **Dissolvenza** oppure **Scorrimento** tra le diapositive.
- **Riproduzione automatica** -- avanza automaticamente. Quando è attiva, imposta **Intervallo diapositive (secondi)** (predefinito 4).

### Spazio vuoto {#white-space}

Un distanziatore vuoto.

- **Altezza (px)** -- quanto è alto lo spazio (predefinito 25).

## Comuni: elementi di contenuto {#common-content-elements}

### Testo {#text}

Un blocco di testo formattato.

- **Allineamento testo** -- **Sinistra**, **Centro** oppure **Destra**.
- L'editor di testo ricco per il contenuto stesso. Usa qui gli stili di titolo per i titoli della pagina; il [controllo di accessibilità](./accessibility-checker.md) controlla questi titoli quando verifica l'ordine dei titoli.

### Testo con foto {#text-with-photo}

Testo accanto (oppure sopra o sotto) a un'immagine.

- **Seleziona foto** -- scegli un'immagine dalla tua galleria oppure caricane una.
- **Etichetta foto** -- il testo alternativo dell'immagine, letto dagli screen reader e mostrato se l'immagine non si carica. È obbligatorio per il controllo di accessibilità ogni volta che è impostata una foto.
- **Posizione foto** -- **Sinistra**, **Destra**, **Sopra** oppure **Sotto** il testo.
- **Allineamento testo** -- **Sinistra**, **Centro** oppure **Destra**.
- L'editor di testo ricco per il testo.

### Scheda {#card}

Una scheda con titolo, con un'immagine, un testo e un collegamento facoltativo.

- **Seleziona foto** e **Etichetta foto** -- l'immagine della scheda e il suo testo alternativo.
- **URL collegamento (facoltativo)** -- dove puntano la foto e il titolo. Il controllo di accessibilità avvisa se una scheda ha un collegamento ma nessun titolo o testo.
- **Allineamento titolo** -- allineamento del titolo (predefinito al centro).
- **Titolo** -- il titolo della scheda.
- **Allineamento testo** e l'editor di testo ricco per il corpo della scheda.

### Espandibile {#expandable}

Una domanda che si espande per mostrare la sua risposta, per contenuti in stile FAQ. Aggiungi un Espandibile per ogni domanda.

- **Tipo di intestazione** -- **Titolo** mostra il titolo come un piccolo titolo con una freccia; **Collegamento** lo mostra come un collegamento centrato.
- **Titolo** -- la domanda o l'etichetta su cui fanno clic i visitatori.
- L'editor di testo ricco per la risposta.
- **Colore icona** -- il colore della freccia di espansione.

### Caratteristica con icona {#icon-feature}

Un'icona con un breve titolo e una descrizione, per evidenziare ministeri o caratteristiche.

- **Scegli icona** -- apre il selettore di icone.
- **Titolo** -- il titolo principale.
- L'editor di testo ricco per la descrizione.
- **Colore icona**.
- **Dimensione icona** -- **Piccola**, **Media** oppure **Grande**.
- **Allineamento testo**.

### Testimonianza {#testimonial}

Una o più citazioni con attribuzione.

- **Modalità di visualizzazione** -- **Mostra tutte** elenca ogni citazione; **Ruota** ne mostra una alla volta e passa alla successiva con una dissolvenza ogni pochi secondi (resta ferma per i visitatori che hanno chiesto al proprio dispositivo di ridurre le animazioni).
- **Citazioni** -- fai clic su **Aggiungi citazione** per ciascuna e compila **Seleziona foto** (facoltativo), **Citazione**, **Autore** e **Ruolo** (ad esempio "Membro dal 2015"). Usa l'icona del cestino per rimuovere una citazione.

### Icone social {#social-icons}

Icone con collegamento ai profili social della chiesa. Vengono mostrati solo i social che compili.

- **Facebook**, **Instagram**, **WhatsApp**, **YouTube**, **X**, **TikTok**, **Vimeo**, **Podcast** -- un collegamento per ciascuno. Per **WhatsApp**, usa un collegamento `https://wa.me/` con il tuo numero oppure un link di invito a un gruppo.
- **Stile icona** -- **Piena** (cerchio colorato con un'icona bianca) oppure **Contorno** (cerchio con bordo).
- **Dimensione** -- **Piccola**, **Media** oppure **Grande**.
- **Allineamento** -- **Sinistra**, **Centro** oppure **Destra**.
- **Colore** -- il colore del cerchio (piena) oppure dell'icona e del bordo (contorno).

### Conto alla rovescia {#countdown}

Un timer che conta alla rovescia fino a una data oppure al tuo prossimo culto settimanale.

- **Modalità** -- **Culto settimanale** conta alla rovescia fino alla prossima occorrenza di un **Giorno della settimana** e **Ora** (predefinito domenica alle 10:00) nell'ora locale del visitatore, poi ricomincia per la settimana successiva circa un'ora dopo l'inizio del culto. **Data specifica** conta alla rovescia fino a una **Data di destinazione** e a un orario.
- **Titolo** -- un titolo facoltativo sopra il timer.
- **Testo al termine** -- mostrato quando arriva l'ora (predefinito "Inizia adesso!").
- **Mostra giorni** e **Mostra ore** -- deseleziona per nascondere quei riquadri e contare solo nelle unità più piccole.

### Statistiche {#stats}

Una riga di numeri grandi con etichette.

- **Colonne** -- 2, 3 oppure 4 per riga.
- **Statistiche** -- fai clic su **Aggiungi statistica** per ogni numero e compila **Prefisso** (ad esempio `$`), **Valore**, **Suffisso** (ad esempio `+` oppure `%`) ed **Etichetta** (ad esempio "Membri").

### Tabella {#table}

Righe e colonne di dati semplici.

- **Righe** e **Colonne** -- le dimensioni della griglia. Digita un numero e premi Invio o clicca altrove per ridimensionare; le nuove celle iniziano vuote e quelle rimosse vengono eliminate.
- **La prima riga è intestazione** -- **Sì** formatta la prima riga come intestazioni di colonna.
- **Formattazione del testo** -- **Sì** ti permette di formattare le celle (grassetto, collegamenti, elenchi). Fai clic su una cella per aprire il suo editor e su **Fatto** per chiuderlo. **No** dà caselle di testo semplice.
- **Dimensione** -- altezza di riga **Media** oppure **Piccola**.
- La griglia di celle sotto le impostazioni è dove digiti il contenuto.

### Pulsante collegamento {#button-link}

Un pulsante di invito all'azione.

- **Testo** -- l'etichetta del pulsante. Il controllo di accessibilità avvisa se il pulsante ha un URL ma nessun testo.
- **URL** -- dove porta (un percorso della pagina come `/visit` oppure un indirizzo completo).
- **Variante** -- **Pieno** (a tinta unita), **Contorno** oppure **Solo testo** (senza sfondo né bordo).
- **Colore** -- **Primario**, **Secondario**, **Errore**, **Avviso**, **Info** oppure **Successo**, scelti dai [colori semantici della tua tavolozza](./appearance.md#color-palette).
- **Forma** -- **Predefinita del tema**, **Quadrata**, **Arrotondata** oppure **Pillola**.
- **Allineamento** -- **Predefinito**, **Sinistra**, **Centro** oppure **Destra** all'interno della colonna.
- **Scegli icona** -- aggiungi un'icona accanto all'etichetta dal selettore icone; **Nessuna icona** la rimuove.
- **Apri in una nuova scheda**.
- **Larghezza piena** -- estende il pulsante su tutta la sua colonna.
- **Secondo pulsante (facoltativo)** -- un **Testo** e un **URL** per un secondo pulsante mostrato accanto al primo, con lo stesso colore e la stessa forma. Appena compili uno dei due, puoi scegliere anche la sua **Variante** (**Contorno** per impostazione predefinita), **Scegli icona** e **Apri in una nuova scheda**. Lascia entrambi vuoti per un pulsante singolo.

## Multimediale {#media}

### Immagine {#image}

Una singola foto, facoltativamente collegata.

- **Seleziona foto** -- scegli dalla tua galleria oppure carica.
- **Etichetta foto** -- il testo alternativo. È obbligatorio per il controllo di accessibilità.
- **URL collegamento (facoltativo)** -- rende la foto un collegamento.
- **Apri collegamento in una nuova scheda**.
- **Non ridimensionare l'immagine** -- mostra la foto alla sua dimensione naturale invece di adattarla alla colonna.
- **Abilita visualizzatore** -- facendo clic sulla foto si apre a schermo intero. Viene disattivato automaticamente mentre è impostato un **URL collegamento**.
- **Allineamento immagine** -- **Sinistra**, **Centro** oppure **Destra**.

### Video {#video}

Un lettore video incorporato.

- **Tipo** -- **YouTube** oppure **Vimeo**.
- **ID** -- solo l'ID del video, non l'intero indirizzo. Per YouTube è la parte che segue `watch?v=` (ad esempio `dQw4w9WgXcQ`); per Vimeo è il numero che segue `vimeo.com/`.

### Galleria {#gallery}

Una griglia di foto.

- **Layout** -- **Griglia** (le foto mantengono la loro forma), **Mosaico** (un layout a colonne sfalsate), **Quadrato** (ogni foto ritagliata a quadrato) oppure **Largo** (ogni foto ritagliata a rettangolo largo).
- **Colonne** -- 2, 3 oppure 4.
- **Spaziatura** -- spazi **Piccola**, **Media** oppure **Grande**.
- **Foto** -- fai clic su **Aggiungi foto**, poi su **Seleziona immagine** (oppure incolla un **URL immagine**), e compila **Testo alternativo** e una **Didascalia** facoltativa. Il controllo di accessibilità segnala le foto della galleria senza testo alternativo. Usa l'icona del cestino per rimuovere una foto.

### Posizione {#location}

Una mappa centrata su un indirizzo.

- **Indirizzo** -- il luogo da geolocalizzare e su cui centrare (ad esempio `Municipio, Milano`).
- **Etichetta** -- un'etichetta del segnaposto, come il nome della chiesa; il segnaposto compare solo quando questa è impostata.
- **Livello di zoom** -- un cursore da 8 (città) a 20 (edificio); il cursore parte da 15.

## Chiesa {#church}

### Logo {#logo}

Il logo della chiesa, preso da [Aspetto](./appearance.md#logo-and-branding). Qui non c'è nulla da caricare.

- **URL collegamento (facoltativo)** -- dove punta il logo, come `/`.

### Prediche {#sermons}

La tua libreria di prediche.

- **Layout** -- **Sfoglia (playlist)** è il browser interattivo completo (playlist, poi predica, poi video). **Griglia** ed **Elenco** mostrano un insieme piatto di prediche, e **In evidenza (ultima)** mostra una grande scheda per la tua predica più recente.
- Per **Griglia**, **Elenco** e **In evidenza (ultima)**: **Playlist** limita le prediche a una [playlist](../sermons/playlists.md) (**Tutte le playlist** per impostazione predefinita); **Numero di prediche** (solo griglia ed elenco, predefinito 6); **Mostra titoli** e **Mostra date**.

### Podcast {#podcast}

Episodi di un feed podcast, ciascuno con un lettore audio, un link **Scarica** e un pulsante **Condividi** che invia la pagina dell'episodio (oppure il suo file audio quando il feed non ha un link alla pagina).

- **URL del feed RSS del podcast** -- l'indirizzo del feed da Apple Podcasts, Spotify for Creators, Buzzsprout o simili. Non compare nulla finché questo campo non è impostato.
- **Episodi da mostrare** -- predefinito 10.
- **Mostra date** e **Mostra descrizioni**.

Questo elemento serve a presentare sul tuo sito un podcast qualsiasi. Per pubblicare le tue prediche come podcast, vedi [Gestire le prediche](../sermons/managing-sermons.md#your-podcast-feed).

### Diretta {#stream}

Il lettore della tua [diretta streaming](../sermons/live-streaming.md).

- **Modalità** -- **Solo video**, oppure **Video e interazione** per includere la chat accanto al video.
- **Contenuto fuori diretta** -- cosa mostrare quando non sei in diretta: **Orario del prossimo culto** (un conto alla rovescia fino al prossimo culto), **Nascondi** (niente) oppure **Blocco** (un [blocco riutilizzabile](./blocks.md) che scegli dall'elenco **Blocco** che compare).

### Donazione {#donation}

Un modulo completo per le donazioni nella pagina. Richiede che le [donazioni online](../donations/online-giving-setup.md) siano configurate.

- **Opzioni offerta** -- **Consenti offerte singole (una tantum)** e **Consenti offerte ricorrenti**. Deseleziona una delle due per proporre solo l'altra.
- **Opzioni fondo** -- **Mostra selettore dei fondi ai donatori**; **Limita a fondi specifici** (scegli i [fondi](../donations/funds.md) tra cui i donatori possono scegliere; lascia vuoto per consentirli tutti); **Fondo predefinito** (preselezionato quando la pagina si carica). Nascondi il selettore dei fondi e imposta un fondo predefinito per inviare ogni offerta da questa pagina a un solo fondo.

### Collegamento donazioni {#donate-link}

Pulsanti che aprono la tua pagina delle donazioni con un importo e un fondo già scelti.

- **Url** -- la pagina che contiene il tuo elemento **Donazione**, di solito `/donate`.
- **Testo** -- il titolo sopra i pulsanti (predefinito "DONA ORA").
- **Fondi** -- il fondo a cui dona ciascun pulsante.
- **Importi per le donazioni** -- digita un **Importo** e fai clic su **Aggiungi** per ogni importo suggerito, fino a cinque. Fai clic sulla x di un'etichetta per rimuoverla.

### Modulo {#form}

Incorpora uno dei tuoi [moduli](../forms/creating-forms.md).

- **Seleziona** -- il modulo da mostrare. Compaiono solo i moduli autonomi (sono esclusi quelli collegati a persone o gruppi). Se non ne hai ancora, il pannello rimanda a **Crea un nuovo modulo**. Se il modulo ha una [foto di intestazione](../forms/creating-forms.md#adding-a-header-photo), questa compare sopra le domande.

### Calendario {#calendar}

Eventi da un calendario di gruppo o da un calendario curato. Vedi [Usare l'elemento Calendario](./page-editor.md#using-the-calendar-element) per la guida completa.

- **Seleziona** -- **Calendario di gruppo** oppure **Calendario curato**, poi **Seleziona calendario**.
- **Visualizzazione** -- **Calendario mensile** oppure **Prossimi eventi**.
- Per **Prossimi eventi**: **Layout** (**Griglia** oppure **A scorrimento (automatico)**), **Numero di eventi** (predefinito 12) e, per un calendario curato, **Distintivo gruppo** (**Nascosto** oppure **Mostra il gruppo su ogni evento**).
- **Solo eventi con tag** -- mostra solo gli eventi con questo tag; lascia vuoto per mostrare ogni evento.

### Elenco gruppi {#group-list}

Riquadri per i tuoi gruppi pubblici.

- **Etichetta** -- mostra solo i gruppi con questa etichetta (ad esempio `Piccoli gruppi`); lascia vuoto per tutti i gruppi pubblici.
- **Layout** -- **Griglia** oppure **A scorrimento (automatico)** (vedi [Layout a scorrimento](./page-editor.md#scrolling-layouts)).

### Sfogliatore gruppi {#groups-browser}

Un elenco ricercabile e filtrabile dei tuoi gruppi.

- **Intestazione (facoltativa)** -- mostrata sopra la riga dei filtri, ad esempio "Trova un gruppo".
- **Categoria predefinita del filtro (facoltativa)** -- limita l'elenco a una sola categoria; questo nasconde anche il menu a tendina delle categorie.
- **Etichetta predefinita del filtro (facoltativa)** -- lo limita ai gruppi con una sola etichetta (**Qualsiasi etichetta** per impostazione predefinita).
- **Mostra casella di ricerca** e **Mostra menu delle categorie** -- **Sì** oppure **No**.
- **Layout** -- **Griglia** oppure **A scorrimento (automatico)**.

### Avanzamento campagna {#campaign-progress}

Una barra di avanzamento in tempo reale per un obiettivo di donazioni.

- **Fondo** -- il fondo le cui offerte contano verso l'obiettivo.
- **Importo obiettivo** -- la meta. La percentuale compare solo quando è impostato un obiettivo.
- **Titolo** -- intestazione facoltativa.
- **Data di inizio** e **Data di fine** -- contano solo le offerte in questo intervallo; lascia vuoto per contare tutto.
- **Mostra importi** -- deseleziona per mostrare solo la percentuale, senza gli importi raccolti e l'obiettivo.
- **URL donazioni** -- aggiunge un pulsante **Dona** sotto la barra che apre questo indirizzo.

### Griglia dello staff {#staff-grid}

Schede con foto dei membri di un gruppo.

- **Gruppo** -- il gruppo da mostrare. La sua impostazione **Mostra elenco sul sito web** deve essere **Sì** (vedi [Configurare le impostazioni del gruppo](../groups/creating-groups.md#configuring-group-settings)); altrimenti non viene mostrato nulla.
- **Colonne** -- 2, 3 oppure 4.
- **Mostra ruoli** -- mostra il chip del ruolo di ciascun leader.

### Orari dei servizi {#service-times}

Il calendario dei servizi dei tuoi campus, dalla configurazione delle presenze.

- **Titolo** -- l'intestazione (predefinita "Orari dei servizi").
- **Mostra campus** -- deseleziona per nascondere i nomi dei campus, ad esempio per una chiesa con un solo campus.

## Avanzati {#advanced}

### HTML {#html}

Il tuo markup, per widget ed incorporamenti di terze parti.

- **Contenuto HTML** -- il markup da visualizzare. Eventuali tag `<script>` qui vengono eseguiti sul sito online.
- **JavaScript (escludi il tag script)** -- codice di script eseguito al caricamento della pagina. Vedi [Usare l'elemento HTML](./page-editor.md#using-the-html-element) per l'avviso che compare se incolli qui un indirizzo web nudo.

### Pagina incorporata {#embedded-page}

Un'altra pagina web mostrata in un riquadro.

- **Sorgente** -- l'indirizzo completo della pagina.
- **Altezza (px)** -- l'altezza del riquadro (predefinita 1000).

## Blocchi {#blocks}

Un elemento **Blocco** è un [blocco riutilizzabile](./blocks.md) inserito in una pagina. La sua unica impostazione è **Blocco**, il blocco da mostrare. Modifica il blocco stesso da **Sito web > Blocchi** per cambiare ciò che compare ovunque venga usato.

## Gruppo Stile {#style-group}

Il gruppo **Stile** ti permette di sostituire l'aspetto di un singolo elemento senza toccare il resto del sito. Gli stili sono elencati sotto tre piattaforme -- **Tutti**, **Solo desktop** e **Solo mobile** -- e fai clic su **Aggiungi uno stile** sotto la piattaforma che ti interessa. Ogni stile è una **Proprietà** e un valore; fai clic su uno stile esistente per modificarlo, e usa **Elimina** nel modulo dello stile per rimuoverlo.

Le proprietà offerte dipendono dall'elemento. L'elenco completo è:

| Proprietà | Valore |
|---|---|
| **Colore bordo**, **Colore di sfondo**, **Colore** | Un colore dal selettore |
| **Raggio del bordo**, **Spessore del bordo** | Pixel |
| **Stile del bordo** | nessuno, continuo, puntinato, tratteggiato, doppio, scanalato, a rilievo, incassato, esterno |
| **Famiglia di caratteri** | Un nome di carattere, come `Roboto` |
| **Dimensione carattere**, **Altezza di riga** | Pixel |
| **Stile del carattere** | normale oppure corsivo |
| **Altezza**, **Larghezza**, **Larghezza minima**, **Altezza minima**, **Larghezza massima**, **Altezza massima** | Pixel |
| **Margine**, **Margine superiore**, **Margine destro**, **Margine inferiore**, **Margine sinistro** | Pixel di spazio esterno all'elemento |
| **Padding**, **Padding superiore**, **Padding destro**, **Padding inferiore**, **Padding sinistro** | Pixel di spazio interno all'elemento |
| **Ombra del testo** | **Spostamento X - px**, **Spostamento Y - px**, **Raggio di sfocatura - px** e un colore (imposta la sfocatura a 0 per rimuovere l'ombra) |

Gli elementi di testo (Testo, Caratteristica con icona, Icone social) offrono solo carattere, colore, spaziatura e ombra del testo; gli elementi di layout e multimediali offrono anche le opzioni di dimensione e bordo. **Collegamento donazioni** offre solo gli stili di bordo.

:::tip
Puoi anche trascinare direttamente nella pagina i margini e i padding di un elemento. Seleziona l'elemento e trascina le maniglie blu (margine) o arancioni (padding) sui suoi bordi; il valore si aggancia ai passi di spaziatura (xs, sm, md, lg, xl, xxl) e un suggerimento mostra il passo e i suoi pixel. Per modifiche valide per tutto il sito, usa [Aspetto](./appearance.md) invece di formattare un elemento alla volta.
:::

## Gruppo Animazione {#animation-group}

- **Animazione alla comparsa** -- **Nessuna**, **Scorri a sinistra**, **Scorri a destra**, **Scorri in alto**, **Scorri in basso**, **Dissolvenza in entrata**, **Ingrandisci**, **Rimpicciolisci**, **Pulsazione**, **Colorazione** oppure **Messa a fuoco**. L'effetto si attiva quando l'elemento scorre nella vista.
- **Velocità alla comparsa** -- **Lenta**, **Normale** oppure **Veloce**.

Fai clic su **Aggiorna** nel modulo dell'animazione per applicarla, poi su **Salva** l'elemento.

## Gruppo Avanzate {#advanced-group}

Ogni elemento ha un gruppo **Avanzate** con un solo campo, **Classe CSS**: nomi di classe separati da spazi aggiunti all'elemento sul tuo sito. Scrivi le regole corrispondenti in **CSS personalizzato** nella sezione [Aspetto](./appearance.md#custom-css-and-javascript) per dare uno stile a quell'elemento, o a più elementi che condividono una classe, in modi che il gruppo **Stile** non offre. Anche le sezioni hanno il campo **Classe CSS** (vedi [Stili delle sezioni](./page-editor.md#section-styles)).

## Articoli correlati {#related-articles}

- [Usare l'editor di pagina](./page-editor.md) -- aggiungere, spostare e formattare sezioni ed elementi
- [Blocchi riutilizzabili](./blocks.md) -- crea il contenuto una volta e inseriscilo in molte pagine
- [Controllo di accessibilità](./accessibility-checker.md) -- cosa controlla l'editor prima di pubblicare
- [File](./files.md) -- carica le foto e i documenti usati dagli elementi
