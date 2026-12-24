---
title: "Riproduzione programmata sulla TV"
description: "Una TV FreePlay abbinata scarica la settimana successiva e riproduce secondo l'orologio, anche offline. Copre il pannello informativo, i pulsanti del telecomando e il fissaggio di una playlist."
---

# Riproduzione programmata sulla TV

<div class="article-intro">

Una volta che una TV è abbinata a un calendario, FreePlay la gestisce per te. Scarica la settimana successiva, cambia i contenuti agli orari programmati e continua a riprodurre dalla propria memoria se la connessione internet cade. Un insegnante o un volontario può comunque mettere in pausa, saltare e spostarsi con il telecomando della TV.

</div>

## Video di formazione

<YouTube id="HZNTH9RD40I" title="Scheduled Playback on the TV" />

<div class="prereqs">
<h4>Prima di iniziare</h4>

- [Abbina la TV a un calendario](./pairing-a-screen.md)
- [Inserisci qualcosa nel calendario](./scheduling-the-calendar.md), oppure imposta un ciclo predefinito per il calendario dello schermo

</div>

## Cosa fa la TV da sola

- **Si apre direttamente sul programma** - Quando una TV abbinata avvia FreePlay, va direttamente al lettore programmato
- **Scarica in anticipo** - FreePlay scarica ogni file programmato per i prossimi 7 giorni, più il ciclo predefinito, e riproduce da quei download. Il ciclo predefinito e i tre giorni successivi vengono per primi
- **Riproduce secondo l'orologio** - All'orario di inizio programmato di ciascun contenuto, lo schermo passa a quel contenuto. Quando non c'è nulla in programma, riproduce il ciclo predefinito del calendario
- **Controlla le modifiche** - FreePlay controlla in FreePlay Admin le modifiche a calendari, playlist e piani circa ogni 5 minuti. I contenuti dei provider di terze parti collegati si aggiornano all'avvio dell'app, al risveglio, ogni 15 minuti mentre riproduce attivamente una cartella di provider programmata (come una cartella di segnaletica di Dropbox), ogni 4 ore quando è inattiva o riproduce playlist/piani, oppure su richiesta tramite **Sincronizza ora** in FreePlay Admin. Scarica ciò che è nuovo ed elimina i file che non sono più nel calendario
- **Continua quando un fornitore è offline** - Se un fornitore di contenuti non è raggiungibile, la TV continua a riprodurre i file che ha già per quell'evento. Quando un file viene sostituito su Lessons.church o ChurchApps, la copia vecchia viene riprodotta finché quella nuova non è stata scaricata
- **Salta ciò che non c'è ancora** - Un elemento il cui file non ha finito di scaricarsi viene saltato finché non arriva
- **Sistema i file difettosi** - Se un file scaricato non riesce a riprodursi, FreePlay lo toglie dalla rotazione e lo scarica di nuovo
- **Riferisce** - Dopo ogni controllo la TV comunica a FreePlay Admin cosa sta riproducendo, quanto è stato scaricato e quanto spazio di archiviazione è libero, che è ciò che mostra la pagina **Schermi**

Una TV smette di scaricare quando sono liberi meno di circa 300 MB di spazio di archiviazione. Vedi [Download e archiviazione](../getting-started/downloads-and-storage.md).

Prima che arrivino i primi file, lo schermo mostra **Caricamento del programma...** oppure **Download di X file su Y**. Se non c'è nulla in programma e il calendario non ha un ciclo predefinito, mostra **Non c'è nulla in programma ora. Aggiungi un evento o un ciclo predefinito a questo calendario su freeplay.church.**

## Il pannello informativo

Premi **Indietro** sul telecomando per aprire il pannello informativo. Si chiude da solo dopo circa 8 secondi, oppure premi di nuovo **Indietro** per chiuderlo prima. Il pannello mostra:

- **In alto a destra** - **Pronto fino a** seguito da una data quando tutto fino a quella data è scaricato, oppure **Download in corso** mentre i file stanno ancora arrivando. Sotto, **N di M file scaricati** e una barra di avanzamento
- **In basso a sinistra** - Il nome di ciò che sta riproducendo (oppure **Ciclo predefinito**), **elemento X di Y**, e **prossimo:** il titolo e l'orario di ciò che sta per arrivare
- **Ultimo controllo** - Una riga come **Programma controllato 3 min fa**, che indica quando FreePlay ha controllato l'ultima volta le modifiche al programma

Il pannello ha anche tre pulsanti:

- **Continua a riprodurre questo** - Mantiene in riproduzione in ciclo il contenuto attuale e ignora il calendario. Seleziona **Riprendi programma** per tornare al programma. Una TV che è rimasta su un elemento smette anche di controllare l'orologio, quindi riprendi il programma quando hai finito
- **Sfoglia i contenuti** - Esce dal lettore programmato e apre la libreria del primo provider collegato, oppure la schermata **Provider** se non ne è collegato nessuno
- **Impostazioni** - Apre le impostazioni di FreePlay, dove puoi [disabbinare o abbinare a un calendario diverso](./pairing-a-screen.md#changing-or-unpairing-from-the-tv)

La riproduzione continua dietro al pannello.

:::tip
Per tornare al programma dopo aver sfogliato, premi **Indietro** sul telecomando dalla schermata **Provider**, oppure apri **Impostazioni**, seleziona **Abbina a un calendario** e scegli **Torna al programma**. Una TV abbinata torna anche al lettore programmato ogni volta che FreePlay torna in primo piano, e si apre sempre sul lettore programmato.
:::

## Comandi del telecomando

| Pulsante del telecomando | Azione |
|---|---|
| **Seleziona** (centro/OK) | Mette in pausa o riprende, come **Riproduci/Pausa** |
| **Riproduci/Pausa** (oppure **Pausa** / **Riproduci**) | Mette in pausa o riprende (funziona sia con i pulsanti Riproduci/Pausa combinati sia con quelli separati su Google TV e telecomandi HDMI-CEC). Un'icona di riproduzione compare durante la pausa |
| **Freccia destra** | Diapositiva o video successivo |
| **Freccia sinistra** | Diapositiva o video precedente |
| **Freccia su** | Apre la panoramica delle diapositive per saltare a qualsiasi diapositiva |
| **Avanti veloce** | Salta avanti di 10 secondi in un video |
| **Riavvolgi** | Torna indietro di 10 secondi in un video |
| **Indietro** | Chiude la panoramica delle diapositive o il pannello informativo, oppure apre il pannello informativo |

Successivo e precedente restano all'interno del contenuto che sta riproducendo in quel momento. Passano dall'ultimo elemento al primo solo quando il programma è impostato in ciclo. Avanti veloce e Riavvolgi funzionano solo durante un video. Non fanno nulla su una diapositiva.

### Saltare a una diapositiva

Premi **Su** per aprire la panoramica delle diapositive. Mostra ogni elemento della playlist o della lezione attuale, con quello in onda contrassegnato **IN RIPRODUZIONE**. Spostati su quello che vuoi e premi **Seleziona** per saltarci direttamente, oppure premi **Indietro** per chiudere. Gli elementi i cui file non sono ancora stati scaricati non possono essere raggiunti con un salto. L'elemento in onda ricomincia dall'inizio quando la panoramica si chiude.

Se in **Impostazioni** è attivo **Mostra titoli delle diapositive**, compare un breve avviso con il titolo nell'angolo in alto a sinistra ogni volta che si carica una nuova diapositiva o un nuovo video. La prima volta che apri il lettore programmato, compare brevemente anche una scheda di suggerimento per il telecomando **Riproduzione programmata** in basso sullo schermo.

## Lezioni a ritmo dell'insegnante

Quando un programma è impostato su **Ritmo dell'insegnante**, le diapositive con immagini non avanzano da sole. L'insegnante passa avanti con la **Freccia destra**. Un video viene riprodotto fino alla fine e poi passa al successivo elemento.

Una lezione a ritmo dell'insegnante resta sullo schermo oltre l'orario di fine programmato finché non termina l'ultimo video -- oppure, se l'ultimo elemento è una diapositiva con immagine, finché l'insegnante non preme **Freccia destra** per concluderla. Solo allora lo schermo passa a ciò che è programmato dopo. Questo evita che una classe che si prolunga venga interrotta a metà lezione.

## Presentare da un browser {#presenting-from-a-browser}

Puoi anche riprodurre il calendario di uno schermo in un browser web. In FreePlay Admin, apri lo schermo dalla pagina **Schermi** e clicca su **Presenta nel browser**, oppure clicca su **Presenta** nella riga dello schermo. Il browser segue il calendario di quello schermo nello stesso modo della TV: cambia i contenuti agli orari programmati, esegue in ciclo oppure una volta sola come indicato dal programma, e ricorre al ciclo predefinito del calendario. Le lezioni a ritmo dell'insegnante attendono il tasto **→** (o il pulsante Avanti), e la barra mostra **In pausa sull'ultima diapositiva** quando si raggiunge l'ultima.

Muovi il mouse per mostrare la barra dei comandi. Riporta **Segue il calendario di Lobby left · prossimo:** con il nome e l'orario del prossimo programma, e indica l'elemento in onda come **2 di 8 — titolo**. Include pulsanti cliccabili per Precedente, Riproduci/Pausa, Successivo, Schermo intero ed Esci, e si nasconde di nuovo dopo qualche secondo. Puoi anche usare **Spazio** per mettere in pausa, **←** / **→** per saltare, **F** per lo schermo intero ed **Esc** per uscire. In streaming via internet, il browser non scarica in anticipo come fa la TV, quindi richiede una connessione per tutto il tempo. Se non riesce a caricare un evento, mostra **Impossibile connettersi per caricare questo evento. Nuovo tentativo in corso…** e riprova ogni 30 secondi. Il computer resta attivo durante la presentazione. I contenuti di FreeShow vengono riprodotti solo su una TV.

## Articoli correlati

- **[Programmare il calendario](./scheduling-the-calendar.md)** - Stabilisci cosa viene riprodotto e cosa succede quando finisce in anticipo
- **[Gestire gli schermi](./managing-screens.md)** - Controlla i download di ogni schermo da FreePlay Admin
- **[Download e archiviazione](../getting-started/downloads-and-storage.md)** - Come FreePlay libera spazio quando una TV si riempie
- **[Riproduzione dei contenuti](../content-providers/playing-content.md)** - Controlli del lettore quando riproduci tu stesso i contenuti
