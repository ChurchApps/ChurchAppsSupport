---
title: "Canti"
description: "Gestisci la libreria dei canti di lode in B1 Admin: cerca e aggiungi canti, allega testi ChordPro e arrangiamenti, carica audio per le prove e PDF degli spartiti, ed esporta l'uso dei canti per CCLI."
---

# Canti

<div class="article-intro">

La pagina Canti gestisce la libreria dei canti di lode. Conserva tutti i dettagli dei canti, i testi e gli arrangiamenti in un unico posto, così il tuo team di lode può prepararsi facilmente ai prossimi servizi e mantenere un repertorio coerente.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Nel [menu di salto](../introduction.md#getting-around-with-the-jump-menu) di B1 Admin, scegli **Servizio > Canti** per accedere alla pagina Canti
- Facoltativamente, configura i tuoi [piani di servizio](./plans.md) così potrai collegare direttamente i canti nell'[ordine del servizio](./service-order.md)
- Aggiungere, modificare, esportare ed eliminare canti richiede l'autorizzazione **Modifica contenuti** nella sezione **Contenuti** di un ruolo (vedi [Ruoli e autorizzazioni](../settings/roles-permissions.md)); chiunque altro può sfogliare la libreria e aprire i canti in sola lettura

</div>

## Sfogliare la libreria dei canti {#browsing-your-song-library}

Quando apri la pagina **Canti**, i tuoi canti sono elencati in una tabella. Ogni riga mostra l'immagine di copertina del canto, il titolo, l'artista, la durata e la categoria (se ne ha una). Usa i controlli di pagina sotto l'elenco per scorrere una libreria ampia (10, 25 o 50 canti per pagina), oppure cerca ciò che ti serve.

## Cercare canti {#searching-for-songs}

1. Fai clic nella casella **Cerca canti** in cima alla pagina Canti.
2. Digita il **titolo** del canto o il nome dell'**artista**.
3. L'elenco si filtra mentre scrivi, mostrando i canti corrispondenti presenti nella tua libreria e quanti ne sono stati trovati. Fai clic su **Cancella** per mostrare di nuovo tutti i canti.

### Filtrare per categoria {#filtering-by-category}

Appena un canto ha una [categoria](#song-categories), sotto la casella di ricerca compare una fila di chip con le categorie. Fai clic su una categoria per elencare solo i suoi canti, oppure su **Tutti** per mostrarli di nuovo tutti. Le cinque categorie più usate hanno ciascuna un proprio chip; le altre sono sotto **Altre categorie**. Il filtro per categoria funziona insieme alla casella di ricerca, e **Cancella** azzera entrambi.

## Aggiungere un canto {#adding-a-song}

1. Fai clic su **Aggiungi canto** in cima alla pagina Canti.
2. In **Cerca un canto**, digita un **Titolo o Artista** e premi **Invio** (oppure fai clic sull'icona di ricerca). I risultati provengono dal catalogo PraiseCharts (la finestra riporta **Powered by: PraiseCharts**) e possono essere affiancati da una sezione **WorshipCommons -- gratuito** (vedi sotto).
3. Fai clic sul canto che vuoi. B1 lo aggiunge alla tua libreria con titolo, artista, tonalità e durata già compilati, crea un primo arrangiamento chiamato **(Default)** con una tonalità **Default** nella tonalità del canto, e apre la pagina del canto.
4. Se il canto non compare nell'elenco, fai clic su **Crea manualmente**, inserisci **Titolo del canto** e **Artista** nel modulo **Crea canto** e fai clic su **Salva**. Puoi completare gli altri dettagli nella pagina del canto.

:::info
Aggiungere un canto già presente nella tua libreria apre quello esistente invece di crearne un duplicato.
:::

:::tip
Dopo aver aggiunto un canto, fai clic su di esso per controllare e aggiornare i suoi dettagli, aggiungere arrangiamenti o allegare collegamenti esterni, come video di YouTube o schemi degli accordi.
:::

### Canti gratuiti di WorshipCommons {#free-songs-from-worshipcommons}

Anche i risultati della ricerca possono includere una sezione **WorshipCommons — gratuito** accanto ai risultati normali. Si tratta di canti pubblicati da [WorshipCommons](https://worshipcommons.org), concessi in licenza per l'uso nel culto. Ne vengono elencati fino a 20, prima quelli con il titolo corrispondente. Ogni risultato mostra un'etichetta di revisione come **Pronto per la domenica** e un'etichetta di licenza -- **Gratuito per il culto** oppure **Pubblico dominio** -- così conosci le condizioni prima di aggiungerlo.

- Fai clic su un risultato di WorshipCommons per aggiungerlo alla tua libreria, esattamente come per un risultato di ricerca normale. Testo, accordi e crediti vengono copiati nell'arrangiamento, e il canto riceve un collegamento esterno **WorshipCommons** che rimanda alla sua scheda. Se lo spartito non può essere letto, non viene aggiunto nulla e compare "Questo canto non può essere aggiunto. Riprova."
- Fai clic su **Visualizza su WorshipCommons** per aprire la scheda originale in una nuova scheda.
- Se segui un link da WorshipCommons in B1 Admin per aggiungere un canto, la pagina **Canti** apre la finestra di ricerca con solo quel canto. Quando il link indica una tonalità, il risultato la mostra, così puoi verificarla prima di fare clic sul canto per aggiungerlo, e l'arrangiamento viene aggiunto in quella tonalità. Non viene aggiunto nulla finché non fai clic sul canto.

L'etichetta indica quanto sono complete le risorse di un canto. Non tutti i canti sono **Pronti per la domenica**, quindi controlla testo e accordi degli altri prima di usarli.

Per sfogliare l'intera libreria di WorshipCommons, stampare gli spartiti o esportare le diapositive, vedi la [documentazione di WorshipCommons](../../worship-commons/index.md).

## Eliminare canti {#deleting-songs}

Seleziona la casella accanto a uno o più canti (oppure la casella nell'intestazione per selezionare tutti i canti della pagina corrente), quindi fai clic su **Elimina selezionati** nella barra che compare e conferma. Fai clic su **Cancella** per deselezionare. Eliminare un canto rimuove i suoi arrangiamenti, le tonalità e i file caricati; i piani che lo usavano conservano il nome del canto nel loro ordine del servizio, ma perdono il collegamento al suo spartito.

## Esportare i tuoi canti {#exporting-your-songs}

Due esportazioni in cima alla pagina Canti scaricano fogli di calcolo (file CSV). Ti serve il permesso di modificare i canti per vederle.

- **Esporta** scarica l'intera libreria dei canti, con per ogni canto **Titolo**, **Artista**, **Numero CCLI**, **Collegamento CCLI** e **Tonalità**.
- **Esporta uso dei canti** elenca i canti usati nei tuoi piani in un intervallo di date, per il tuo report CCLI:
  1. Fai clic su **Esporta uso dei canti**.
  2. Imposta la **Data di inizio** e la **Data di fine**. L'intervallo parte dagli ultimi sei mesi.
  3. Fai clic su **Esporta CSV**.

  Il file elenca per ogni canto **Titolo**, **Artista**, **Numero CCLI**, **Volte usato** e **Date dei piani**. Se in quell'intervallo non è stato usato alcun canto nei piani, la finestra lo segnala invece di scaricare un file vuoto.

:::tip
Il numero CCLI deriva dal collegamento **CCLI** del canto. Aggiungi un collegamento CCLI a ogni canto (vedi [Collegamenti esterni](#external-links) più sotto) così il tuo report sull'uso è pronto da copiare in CCLI. Un canto conta una volta per ogni piano in cui compare, anche se è stato cantato in più orari del servizio, e i canti la cui tonalità è stata eliminata nel frattempo compaiono comunque con il nome che avevano nel piano.
:::

## Visualizzare e modificare un canto {#viewing-and-editing-a-song}

Fai clic sul titolo di un canto per aprire la sua pagina di dettaglio. Il titolo, l'artista e i dettagli come album, tonalità, durata, BPM, metrica e lingua compaiono a sinistra, insieme agli arrangiamenti e ai collegamenti esterni. L'arrangiamento selezionato, con il suo testo e le sue tonalità, occupa il resto della pagina. Da qui puoi:

- **Modificare i dettagli del canto** -- Fai clic su **Modifica** per cambiare **Album**, **Lingua**, **Data di uscita**, **BPM**, **Tonalità** e la durata in **Secondi**, poi fai clic su **Salva**. Titolo e artista provengono dalla voce del catalogo da cui il canto è stato aggiunto e non si possono cambiare qui; per correggere un titolo sbagliato, aggiungi di nuovo il canto dalla voce di catalogo giusta (oppure con **Crea manualmente**) ed elimina questo. Fai clic su **Fatto** per uscire dalla vista di modifica. Per rimuovere il canto dalla tua libreria, fai clic su **Modifica** e poi su **Elimina canto**.
- **Impostare una categoria** -- Fai clic su **Modifica**, e nella scheda **Categoria** digita o scegli una categoria, come "Domenica", "Natale" o "Giovani" (fino a 50 caratteri), poi fai clic su **Salva**. L'elenco suggerisce le categorie già usate dalla tua chiesa. Svuota la casella e salva per rimuovere la categoria. Vedi [Categorie dei canti](#song-categories).
- **Gestire gli arrangiamenti** -- Ogni canto può avere più arrangiamenti (ad esempio, tonalità o versioni diverse). Fai clic su **Aggiungi arrangiamento** per crearne uno chiamato "Nuovo arrangiamento" con una tonalità **Default** nella tonalità del canto, e fai clic sul nome di un arrangiamento sotto **Arrangiamenti** per aprirlo. Per partire da un arrangiamento esistente, fai clic su **Duplica** accanto al nome dell'arrangiamento (vedi [Duplicare un arrangiamento](#duplicating-an-arrangement)).
- **Aggiungere il testo** -- Fai clic su **Modifica** accanto al nome dell'arrangiamento per cambiarne **Nome dell'arrangiamento**, BPM, metrica, durata in secondi, sequenza e testo. Inserisci il testo usando la notazione ChordPro (ad esempio, `[G]Amazing grace`, con intestazioni di sezione come `[Strofa 1]`). Un'anteprima dal vivo accanto all'editor mostra la scheda degli accordi formattata mentre scrivi, così puoi vedere esattamente ciò che vedrà il tuo team. Lo stesso modulo ha un pulsante **Elimina** che rimuove l'arrangiamento.
- **Imposta la tonalità** -- Specifica la tonalità musicale di ogni arrangiamento con il selettore **Tonalità** sopra il testo. Il selettore elenca le tonalità nel modo in cui di solito le scrivono i musicisti (Do, Reb, Re, Mib, Mi, Fa, Fa#, Sol, Lab, La, Sib, Si). Quando la tonalità del canto è minore (ad esempio **Lam** o **Fa#m**), il selettore elenca invece le tonalità minori (Dom, Do#m, Rem, Mibm, Mim, Fam, Fa#m, Solm, Sol#m, Lam, Sibm, Sim), così un canto minore resta minore quando ne cambi la tonalità. Cambiare la tonalità trasporta subito gli accordi visualizzati, sia nella pagina dell'arrangiamento sia quando apri il canto da un piano di servizio, così il tuo team vede sempre gli accordi nella tonalità in cui suona davvero. Gli accordi sono scritti in modo coerente con la tonalità: nelle tonalità con bemolle, come Sib o Mib, e nelle tonalità minori come Rem, Solm o Dom, vengono mostrati nomi di accordi con bemolle (Sib, Mib, Lab) invece dei diesis. Gli accordi estesi come **C6/9** si spostano con il resto dello spartito. Il selettore compare solo quando il canto ha una tonalità salvata nei suoi dettagli.
- **Aggiungere collegamenti esterni** -- Vedi [Collegamenti esterni](#external-links) più sotto. I collegamenti a schemi di accordi o spartiti ospitati altrove vanno invece su una tonalità (vedi **Gestisci tonalità**).
- **Gestire le tonalità** -- Sotto **Tonalità**, fai clic su **Aggiungi tonalità** per aggiungere una tonalità in cui viene eseguito l'arrangiamento (una **Armatura di chiave** e un'**Etichetta (facoltativa)**, come "Tonalità di Giovanni"), poi fai clic su **Salva**. Le tonalità compaiono come schede con l'etichetta e la tonalità (ad esempio, "Default · G"). Seleziona una tonalità e fai clic su **Modifica** accanto al titolo **Tonalità** per cambiarla o eliminarla, oppure fai clic su **Aggiungi file** per **Importa file da PraiseCharts**, **Aggiungi collegamento esterno** per quella tonalità (ad esempio uno schema di accordi in quella tonalità), oppure **Carica audio o PDF dello spartito**.

### Categorie dei canti {#song-categories}

Le categorie ti permettono di ordinare la libreria in gruppi come "Domenica", "Natale", "Inni" o "Giovani". Ogni canto può avere una categoria. Compare nei dettagli del canto nella sua pagina e accanto all'artista e alla durata nell'elenco dei Canti, e puoi [filtrare l'elenco per categoria](#filtering-by-category). Le categorie appartengono alla copia del canto della tua chiesa, quindi non cambiano i dettagli del catalogo del canto. Non c'è un elenco separato da impostare: una categoria esiste finché almeno un canto la usa.

### Collegamenti esterni {#external-links}

I collegamenti esterni indirizzano il tuo team al canto sui servizi di streaming e di licenza. Appartengono al canto (non a un singolo arrangiamento) e compaiono come riquadri con il logo sotto **Collegamenti esterni** nella pagina del canto.

1. Fai clic su **Modifica** accanto a **Collegamenti esterni** (oppure su **Aggiungi primo collegamento** se il canto non ne ha).
2. Fai clic sull'icona **+**, scegli il **Servizio** -- **Apple**, **CCLI**, **Genius**, **Hymnary**, **MusicBrainz**, **Spotify** o **YouTube** -- e incolla l'**ID** di quel servizio per il canto. Il segnaposto mostra com'è fatto l'ID: un numero di canto CCLI come `6016351`, un ID video di YouTube come `XtwIT8JjddM`, un ID di traccia Spotify, la parte finale di un URL di album Apple Music, e così via. B1 costruisce il link completo a partire dal servizio e dall'ID.
3. Fai clic su **Salva**. Fai clic sul nome del servizio di un collegamento esistente per modificarlo o su **Elimina**.
4. Fai clic sul segno di spunta (**Fatto**) per tornare al canto.

Un canto aggiunto da PraiseCharts riceve automaticamente anche un riquadro **PraiseCharts**. Il collegamento **CCLI** è speciale: il suo ID è il numero CCLI del canto, che le [esportazioni](#exporting-your-songs) usano per il tuo report CCLI.

### Importare da PraiseCharts {#importing-from-praisecharts}

I canti aggiunti dal catalogo PraiseCharts possono portare con sé spartiti, testi e audio di PraiseCharts:

- **Testi** -- quando un arrangiamento non ha ancora un testo e il canto proviene da PraiseCharts, un banner sopra il testo chiede *"Vuoi importare il testo del canto da PraiseCharts?"*. Fai clic su **Importa** per riempire il testo dell'arrangiamento con le sezioni del canto (puoi poi aggiungere gli accordi in notazione ChordPro).
- **Spartiti e audio** -- seleziona una tonalità e scegli **Aggiungi file > Importa file da PraiseCharts**. La finestra **Aggiungi prodotti da PraiseCharts** elenca i prodotti disponibili per quella tonalità -- spartiti con accordi, lead sheet, spartiti vocali, tracce per le prove e così via -- con accanto il tipo di file e il prezzo. Espandi un pacchetto per vedere cosa contiene. Fai clic su **Scarica** per i prodotti che possiedi già, su **Gratis** per quelli gratuiti, oppure sul pulsante del prezzo per acquistarne uno; gli acquisti aprono PraiseCharts in una finestra popup e l'elenco si aggiorna quando torni. Fai clic su **Chiudi** quando hai finito.
- Tutto ciò che hai scaricato per una tonalità compare poi sotto **Download disponibili** nella scheda di quella tonalità, nella finestra del canto nei piani e sotto **File** quando il tuo team apre il canto da un piano nell'app per i membri.

:::info
I prodotti PraiseCharts sono legati al tuo account PraiseCharts. Se la finestra dice *"Non hai un account PraiseCharts collegato"*, segui il suo link al **profilo** e collega prima il tuo accesso PraiseCharts nel tuo [profilo](../profile/managing-profile.md).
:::

## Arrangiamenti {#arrangements}

Un arrangiamento rappresenta una versione distinta di un canto -- ad esempio una versione moderna più veloce rispetto a una versione acustica più lenta, oppure lo stesso canto in una tonalità diversa per un team diverso. Ogni arrangiamento dello stesso canto condivide il titolo e l'artista del canto, ma ha impostazioni indipendenti:

- **Tonalità** -- la tonalità musicale in cui viene eseguito l'arrangiamento
- **BPM** -- tempo in battiti al minuto
- **Durata** -- durata in secondi
- **Metrica** -- indicazione di tempo (ad esempio, 4/4, 3/4, 6/8)
- **Sequenza** -- la struttura di accordi e sezioni (ad esempio, Intro → Strofa → Ritornello → Ponte)
- **Testo** -- per la visualizzazione o la proiezione
- **Collegamenti esterni** -- schemi di accordi, registrazioni su YouTube, spartiti o altre risorse

Quando aggiungi un canto a un [Ordine del servizio](./service-order.md), puoi scegliere quale arrangiamento usare per quello specifico servizio, così il tuo team prova e suona sempre la versione giusta.

### Duplicare un arrangiamento {#duplicating-an-arrangement}

Per creare una nuova versione di un arrangiamento senza riscriverlo, apri l'arrangiamento e fai clic su **Duplica** accanto al suo nome. B1 crea un nuovo arrangiamento dello stesso canto, con il nome dell'originale seguito da "(copia)" (oppure "(copia 2)" e così via se quel nome è già preso), e lo apre. La copia riceve BPM, metrica, durata, sequenza, testo, tonalità e i collegamenti esterni di ciascuna tonalità dell'originale. Le tracce audio e i PDF degli spartiti caricati restano con l'arrangiamento originale. Fai clic su **Modifica** sulla copia per rinominarla e apportare le modifiche.

### Audio per le prove e PDF degli spartiti {#rehearsal-audio-and-chart-pdfs}

Gli amministratori del culto possono allegare a un arrangiamento una traccia audio di prova o un PDF dello spartito con gli accordi, così il team può ascoltarla e leggerla in anticipo rispetto alle prove:

1. Apri il canto e seleziona l'arrangiamento.
2. Sotto **Tonalità**, seleziona una tonalità (fai prima clic su **Aggiungi tonalità** se l'arrangiamento non ne ha), fai clic su **Aggiungi file** e scegli **Carica audio o PDF dello spartito**.
3. Scegli un file audio MP3, M4A o AAC (fino a 25 MB -- il formato WAV non è accettato, per contenere l'uso dello spazio di archiviazione), oppure un PDF dello spartito (fino a 4 MB).
4. Fai clic su **Salva**.

Le tracce audio vengono riprodotte direttamente ovunque compaia quell'arrangiamento -- nella pagina dell'arrangiamento in B1 Admin e nel piano di servizio quando un membro del team apre il canto nel portale membri di B1.church. Gli elementi del piano con audio mostrano un'icona di nota musicale al posto della miniatura.

I PDF degli spartiti sono elencati sotto **PDF degli spartiti** nel pannello **Tonalità**. Fai clic su uno di essi per aprirlo in una nuova scheda, oppure fai clic sulla sua icona del cestino per eliminarlo. I membri del team vedono lo spartito sotto **File** quando aprono il canto da un piano nel portale membri (vedi [Visualizzare testi e accordi del canto](../../b1-church/plans/service-order.md#viewing-song-lyrics-and-chords)).

I file caricati appartengono all'arrangiamento, non a una singola tonalità, quindi compaiono su ogni scheda di tonalità. Eliminare l'arrangiamento rimuove anche i suoi file caricati.

:::info
Se il caricamento viene rifiutato, il messaggio ti dice il motivo: il file non è di un tipo supportato, **Questo file non è un PDF valido.**, oppure **Il PDF è troppo grande. La dimensione massima è 4 MB.**
:::

Per stampare lo spartito con gli accordi di ogni canto insieme al piano, seleziona **Includi spartiti con accordi** quando stampi (vedi [Stampare i piani](./plans.md#printing-plans)).

:::info
I canti della tua libreria possono essere aggiunti direttamente a un [Ordine del servizio](./service-order.md) all'interno di un piano, collegando i dettagli del canto e l'arrangiamento scelto a quello specifico servizio.
:::

## Passaggi successivi {#next-steps}

- Aggiungi i canti al tuo [Ordine del servizio](./service-order.md) quando componi un [piano di servizio](./plans.md)
- Stampa gli spartiti con gli accordi di tutti i canti di un piano con [Stampare i piani](./plans.md#printing-plans)
- Coordina il tuo team di lode con le [Attività](./tasks.md) per la preparazione e la pratica dei canti
