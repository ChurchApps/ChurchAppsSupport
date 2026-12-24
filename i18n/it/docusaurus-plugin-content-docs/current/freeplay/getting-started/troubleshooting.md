---
title: "Risoluzione dei problemi di FreePlay"
description: "Risolvi i problemi comuni dell'app TV FreePlay: una schermata Offline, un video che non si riproduce, un codice di abbinamento o di accesso scaduto, una cartella vuota o una TV che ha perso la sua pianificazione."
---

# Risoluzione dei problemi di FreePlay

<div class="article-intro">

La maggior parte dei problemi di FreePlay dipende dalla connessione internet, da un codice scaduto o da un file che non è stato scaricato. Questa pagina elenca i messaggi che potresti vedere sulla TV, cosa significa ciascuno e cosa fare.

</div>

## La TV dice "Sei offline" {#the-tv-says-youre-offline}

Questa schermata compare in [Modalità piano](../plan-mode/index.md) quando FreePlay non riesce a raggiungere internet per caricare il piano attuale, oppure quando il caricamento richiede più di pochi secondi.

- Se il piano era stato scaricato in precedenza, la schermata dice **Puoi comunque riprodurre ciò che è stato scaricato in anticipo.** Premi **Riproduci contenuti scaricati** per riprodurlo dalla memoria.
- Se non è stato scaricato nulla, dice **Non è stato ancora scaricato nulla per la riproduzione offline. Controlla la connessione e riprova.** Riconnetti la TV al Wi-Fi, poi premi **Indietro** per tornare all'app e apri di nuovo **Piano di oggi** dalla barra laterale.

:::tip
Scarica i contenuti della settimana mentre l'edificio ha una buona connessione. Tutto ciò che scarichi viene riprodotto senza internet la domenica. Vedi [Download e archiviazione](./downloads-and-storage.md).
:::

## "Impossibile connettersi a ..." {#cant-connect}

Quando apri un fornitore e non risponde, la TV mostra **Impossibile connettersi a (fornitore)** e **Controlla la connessione internet di questa TV. Se le altre app funzionano, (fornitore) potrebbe essere non disponibile. Riprova tra qualche minuto.**

- Seleziona **Riprova** quando la connessione è tornata.
- Seleziona **Apri i download** per riprodurre qualcosa già salvato sulla TV. Questo pulsante compare solo quando la TV ha dei download.

Una lezione già scaricata si apre ancora dalla memoria della TV.

Su una [TV associata a un calendario](../scheduled-mode/scheduled-playback.md), il messaggio è **Impossibile connettersi per caricare ciò che è programmato in questo momento. Questa TV continuerà a riprovare.** Non devi premere nulla; riprende quando la connessione torna.

## "Impossibile verificare la presenza di un piano più recente" {#couldnt-check-for-a-newer-plan}

La TV non è riuscita a raggiungere il piano, quindi offre quello già salvato. Puoi riprodurre quel piano come al solito. Potrebbe mancare di modifiche fatte dall'ultima volta in cui la TV ha controllato.

## Alcuni file non sono stati scaricati {#some-files-didnt-download}

Quando alcuni file non riescono a essere scaricati, la schermata del piano o dei contenuti dice quanti sono. Seleziona **Riprova download** per riprovare, oppure **Riproduci comunque** per iniziare subito. I file mancanti vengono trasmessi in streaming, quindi richiedono una connessione.

## "Impossibile caricare il video" o "Impossibile caricare l'immagine" {#video-failed-to-load-or-image-failed-to-load}

Durante la riproduzione, un file che non si apre mostra questo messaggio con **Passaggio all'elemento successivo...** per qualche secondo, poi FreePlay passa da solo al successivo. Un video che non è partito entro 15 secondi viene trattato allo stesso modo.

- **Un'immagine scaricata che non si apre** viene eliminata dalla memoria, così il prossimo download ne recupera una copia nuova. Scarica di nuovo la lezione dal suo provider.
- **Un video in streaming che perde la connessione** mostra **Riconnessione in corso...** e riprende da dove si era fermato. FreePlay continua a riprovare per uno o due minuti prima di passare oltre.
- **Un video in streaming che non parte mai** di solito indica una connessione lenta. Scarica il contenuto invece di riprodurlo in streaming.
- **Su una TV abbinata a un calendario**, FreePlay toglie il file problematico dalla rotazione e lo scarica di nuovo da solo.

## "Riproduzione non riuscita - Premi indietro per tornare"

Il lettore ha riscontrato un errore da cui non può riprendersi. Premi **Indietro** per uscire dal lettore, poi apri di nuovo il contenuto. Se lo stesso elemento fallisce ogni volta, elimina il download da **Impostazioni > Download** e scaricalo di nuovo.

## "Impossibile caricare il piano"

In Modalità piano, questo significa che la TV è abbinata ma non c'è nessun piano da mostrare. La schermata aggiunge **Assicurati che un piano sia pianificato per questo tipo di piano.** Crea o pianifica un piano per quel tipo in B1 Admin, poi premi **Riprova**.

## Un codice di abbinamento o di accesso è scaduto

- I codici per **Abbina questo schermo a un calendario** durano 15 minuti. FreePlay mostra da sola un nuovo codice quando quello vecchio scade, e puoi selezionare **Genera nuovo codice** in qualsiasi momento. Inserisci sempre il codice che la TV mostra in quel momento. Vedi [Abbinare uno schermo](../scheduled-mode/pairing-a-screen.md).
- Anche i **codici di accesso dei provider** scadono. La schermata **Collega a** mostra **Il codice scade tra N minuti**. Se scade, vedi **Codice di autenticazione scaduto. Riprova.** Seleziona **Genera nuovo codice** o **Riprova**. Vedi [Connettersi ai provider](../content-providers/connecting-providers.md).
- **Impossibile generare il codice di abbinamento** significa che la TV non è riuscita a raggiungere internet. Controlla la connessione e seleziona **Riprova**.

## "La tua connessione a ... è scaduta" {#connection-expired}

Quando la TV apre un provider e il provider rifiuta di rinnovare l'accesso, FreePlay mostra **La tua connessione a (provider) è scaduta** e **Abbina di nuovo questa TV per continuare a mostrare i suoi contenuti.** Seleziona **Abbina di nuovo** per andare direttamente alla schermata di accesso di quel provider e ricollegarlo. Vedi [Connettersi ai provider](../content-providers/connecting-providers.md).

## "Quel codice non corrisponde a una TV" in FreePlay Admin

Le quattro lettere che hai digitato non corrispondono a nessuna TV in attesa di abbinamento. Controlla il codice sullo schermo e assicurati che non sia scaduto. Se la TV è già passata a un nuovo codice, usa quello.

## "Nessun contenuto disponibile" in una cartella

La cartella è vuota, oppure il provider non ha restituito nulla. La schermata dice **Questa cartella è vuota. Premi Indietro per sceglierne un'altra.** Premi **Indietro** per salire di un livello e scegliere un'altra cartella. Se un provider che richiede un accesso mostra cartelle vuote ovunque, disconnettilo e accedi di nuovo da **Impostazioni > Provider**.

:::info
**GO! Curriculum** elenca solo le fasce d'età e i video inclusi nel tuo abbonamento Go. Un accesso senza abbonamento vede una libreria vuota. Le guide per i piccoli gruppi sono solo testo e vengono escluse dalla TV.
:::

## Una scheda provider dice "Prossimamente"

Quel provider non è ancora disponibile in questa versione di FreePlay. Selezionarlo mostra solo un messaggio **Prossimamente**.

## Una TV abbinata mostra "Non è pianificato nulla in questo momento"

La TV è abbinata a un calendario, ma non c'è nulla in programma per questo momento e il calendario non ha un loop predefinito. Aggiungi un evento o imposta un loop predefinito in FreePlay Admin. Vedi [Pianificare il calendario](../scheduled-mode/scheduling-the-calendar.md). La TV recepisce la modifica entro circa 5 minuti, oppure subito se riavvii FreePlay.

## Una TV abbinata è bloccata su "Download di X di Y file"

La TV non ha ancora finito di scaricare i contenuti di cui ha bisogno. Assicurati che sia online e abbia spazio libero. Se FreePlay Admin mostra **N file mancanti** per lo schermo, vedi [Download e archiviazione](./downloads-and-storage.md) per capire come lo spazio insufficiente blocca i download.

## Una TV abbinata è tornata a mostrare un codice di abbinamento

Qualcuno ha disabbinato lo schermo in FreePlay Admin, oppure il suo abbinamento è stato rimosso. Abbinalo di nuovo dalla pagina **Schermi**. Vedi [Abbinare uno schermo](../scheduled-mode/pairing-a-screen.md).

## FreePlay si è aperto sulla schermata sbagliata

- Una TV abbinata a un calendario si apre sempre sul lettore pianificato, e vi torna ogni volta che FreePlay ritorna in primo piano. Per sfogliare invece i contenuti, premi **Seleziona** nel lettore e scegli **Sfoglia contenuti**. Vedi [Riproduzione pianificata sulla TV](../scheduled-mode/scheduled-playback.md)
- Una TV non abbinata si apre sulla libreria del primo provider collegato, oppure sulla schermata **Provider** se non è collegato nulla

## Trovare la versione di FreePlay {#finding-your-freeplay-version}

Il supporto potrebbe chiederti quale versione di FreePlay sta usando una TV. Apri **Impostazioni > Provider**. La versione è mostrata in alto a destra della schermata **Provider**, per esempio **v1.5.1**. In Modalità piano, anche la schermata di download del piano la mostra. Per una TV abbinata a un calendario, FreePlay Admin elenca **Versione app** nella sezione **Dispositivo** dello schermo.

## Quando FreePlay si aggiorna da solo {#when-freeplay-updates-itself}

La maggior parte dei miglioramenti a FreePlay arriva da sola. La TV controlla un aggiornamento ogni giorno, lo scarica in background e lo installa solo mentre la TV è inattiva: nessuno l'ha usata per qualche minuto, non è in riproduzione né in download, nulla è programmato nei successivi 30 minuti, e non è il giorno del piano a cui è associata. FreePlay si riavvia per un momento e torna alla sua schermata abituale. Una TV che non è mai inattiva riceve l'aggiornamento la volta successiva in cui FreePlay si avvia.

Gli aggiornamenti più grandi arrivano tramite lo store delle app della TV, quindi lascia attivi gli aggiornamenti automatici delle app.

## Articoli correlati

- **[Per iniziare](./index.md)** - Installazione e telecomandi
- **[Download e archiviazione](./downloads-and-storage.md)** - Gestisci ciò che è salvato sulla TV
- **[Connettersi ai provider](../content-providers/connecting-providers.md)** - Accedi di nuovo a un provider
