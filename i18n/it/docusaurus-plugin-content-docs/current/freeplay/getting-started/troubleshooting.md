---
title: "Risoluzione dei problemi di FreePlay"
description: "Risolvi i problemi comuni dell'app FreePlay TV: una schermata Offline, un video che non si riproduce, un codice di associazione o di accesso scaduto, una cartella vuota o una TV che ha perso il suo programma."
---

# Risoluzione dei problemi di FreePlay

<div class="article-intro">

La maggior parte dei problemi di FreePlay dipende dalla connessione internet, da un codice scaduto o da un file che non è stato scaricato. Questa pagina elenca i messaggi che potresti vedere sulla TV, cosa significa ciascuno e cosa fare.

</div>

## La TV dice "Offline: l'accesso a internet non è al momento disponibile" {#the-tv-says-offline-internet-access-is-currently-unavailable}

Questa schermata compare in [Modalità piano](../plan-mode/index.md) quando FreePlay non riesce a raggiungere internet per caricare il piano attuale, oppure quando il caricamento richiede più di qualche secondo.

- Se il piano era stato scaricato in precedenza, la schermata dice **Puoi comunque riprodurre ciò che è stato scaricato in anticipo.** Premi **Avvia** per riprodurlo dalla memoria.
- Se non è stato scaricato nulla, dice **Non è ancora stato scaricato nulla per la riproduzione offline. Controlla la connessione e riprova.** Ricollega la TV al Wi-Fi, poi premi **Indietro** per tornare alla schermata **Fornitori di contenuti** e apri di nuovo **Piano di oggi**.

:::tip
Scarica i contenuti della settimana mentre l'edificio ha una buona connessione. Tutto ciò che scarichi si riproduce senza internet la domenica. Vedi [Download e archiviazione](./downloads-and-storage.md).
:::

## "Caricamento del video non riuscito" o "Caricamento dell'immagine non riuscito" {#video-failed-to-load-or-image-failed-to-load}

Durante la riproduzione, un file che non si apre mostra questo messaggio con **Passaggio al prossimo elemento...** per qualche secondo, poi FreePlay passa oltre da solo. Un video che non è partito entro 15 secondi viene trattato allo stesso modo.

- **Un'immagine scaricata che non funziona** viene eliminata dalla memoria, così il download successivo recupera una copia nuova. Scarica di nuovo la lezione dal suo fornitore.
- **Un video in streaming che non funziona** di solito indica una connessione lenta. Scarica il contenuto invece di riprodurlo in streaming.
- **Su una TV associata a un calendario**, FreePlay toglie il file difettoso dalla rotazione e lo scarica di nuovo da solo.

## "Riproduzione non riuscita - Premi indietro per tornare" {#playback-failed-press-back-to-return}

Il lettore ha riscontrato un errore da cui non può riprendersi. Premi **Indietro** per uscire dal lettore, poi apri di nuovo il contenuto. Se lo stesso elemento fallisce ogni volta, elimina il download da **Impostazioni > Download** e scaricalo di nuovo.

## "Impossibile caricare il piano" {#the-plan-could-not-be-loaded}

In Modalità piano, questo significa che la TV è associata ma non c'è alcun piano da mostrare. La schermata aggiunge **Assicurati che un piano sia programmato per questo tipo di piano.** Crea o programma un piano per quel tipo di piano in B1 Admin, poi premi **Riprova**.

## Un codice di associazione o di accesso è scaduto {#a-pairing-code-or-sign-in-code-expired}

- I codici **Associa questo schermo** durano 15 minuti. FreePlay mostra da solo un nuovo codice quando quello vecchio scade, e puoi selezionare **Genera nuovo codice** in qualsiasi momento. Inserisci sempre il codice che la TV sta mostrando in quel momento. Vedi [Associare uno schermo](../scheduled-mode/pairing-a-screen.md).
- Anche i codici di accesso dei fornitori scadono. La schermata **Collegati a** mostra **Il codice scade tra N minuti**. Se scade, compare **Codice di autenticazione scaduto. Riprova.** Seleziona **Genera nuovo codice** oppure **Riprova**. Vedi [Collegarsi ai fornitori](../content-providers/connecting-providers.md).
- **Impossibile generare il codice di associazione** significa che la TV non è riuscita a raggiungere internet. Controlla la connessione e seleziona **Riprova**.

## "La connessione di (fornitore) è scaduta" {#connection-expired}

Quando la TV apre un fornitore e il fornitore rifiuta di rinnovare l'accesso, FreePlay mostra **La connessione di (fornitore) è scaduta** e **Associa di nuovo questa TV per continuare a mostrare i suoi contenuti.** Seleziona **Associa di nuovo** per andare direttamente alla schermata di accesso di quel fornitore e collegarlo di nuovo. Vedi [Collegarsi ai fornitori](../content-providers/connecting-providers.md).

## "Quel codice non corrisponde a una TV" in FreePlay Admin {#that-code-didnt-match-a-tv-in-freeplay-admin}

Le quattro lettere che hai digitato non corrispondono a nessuna TV in attesa di associazione. Controlla il codice sullo schermo e assicurati che non sia scaduto. Se la TV è già passata a un nuovo codice, usa quello.

## "Nessun contenuto disponibile" in una cartella {#no-content-available-in-a-folder}

La cartella è vuota, oppure il fornitore non ha restituito nulla. La schermata suggerisce **Prova un'altra cartella**. Premi **Indietro** per salire di un livello e scegliere un'altra cartella. Se un fornitore che richiede l'accesso mostra cartelle vuote ovunque, disconnettilo e accedi di nuovo da **Impostazioni > Fornitori**.

:::info
**GO! Curriculum** elenca solo le fasce d'età e i video inclusi nel tuo abbonamento Go. Un accesso senza abbonamento vede una libreria vuota. Le guide per piccoli gruppi sono solo testo e vengono escluse dalla TV.
:::

## Una scheda fornitore dice "Prossimamente" {#a-provider-card-says-coming-soon}

Quel fornitore non è ancora disponibile in questa versione di FreePlay. Selezionarlo mostra solo un messaggio **Prossimamente**.

## Una TV associata mostra "Nessun contenuto programmato in questo momento" {#a-paired-tv-shows-nothing-is-scheduled-right-now}

La TV è associata a un calendario, ma non c'è nulla programmato per questo momento e il gruppo di schermi non ha un ciclo predefinito. Aggiungi una programmazione o imposta un ciclo predefinito in FreePlay Admin. Vedi [Programmare il calendario](../scheduled-mode/scheduling-the-calendar.md). La TV recepisce la modifica entro circa 10 minuti, oppure subito se riavvii FreePlay.

## Una TV associata è bloccata su "Download di X file su Y" {#a-paired-tv-is-stuck-on-downloading-x-of-y-files}

La TV non ha ancora finito di scaricare i contenuti di cui ha bisogno. Assicurati che sia online e che abbia spazio libero. Se FreePlay Admin mostra **N file mancanti** per lo schermo, vedi [Download e archiviazione](./downloads-and-storage.md) per capire come lo spazio insufficiente blocca i download.

## Una TV associata è tornata a mostrare un codice di associazione {#a-paired-tv-went-back-to-showing-a-pairing-code}

Qualcuno ha dissociato lo schermo in FreePlay Admin, oppure la sua associazione è stata rimossa. Associalo di nuovo dalla pagina **Schermi**. Vedi [Associare uno schermo](../scheduled-mode/pairing-a-screen.md).

## FreePlay si è aperto sulla schermata sbagliata {#freeplay-opened-to-the-wrong-screen}

- Una TV associata a un calendario si apre sempre sul lettore programmato, e vi torna ogni volta che FreePlay torna in primo piano. Per sfogliare i contenuti, premi **Seleziona** nel lettore e scegli **Sfoglia contenuti**. Vedi [Riproduzione programmata sulla TV](../scheduled-mode/scheduled-playback.md)
- Una TV non associata si apre sulla libreria del primo fornitore collegato, oppure sulla schermata **Fornitori di contenuti** quando non è collegato nulla

## Trovare la versione di FreePlay {#finding-your-freeplay-version}

Il supporto potrebbe chiederti quale versione di FreePlay sta usando una TV. Apri **Impostazioni > Fornitori**. La versione è mostrata in alto a destra nella schermata **Fornitori di contenuti**, ad esempio **v1.5.1**. In Modalità piano, anche la schermata di download del piano la mostra. Per una TV associata a un calendario, FreePlay Admin elenca la **Versione app** nella sezione **Dispositivo** dello schermo.

## Articoli correlati {#related-articles}

- **[Per iniziare](./index.md)** - Installazione e comandi del telecomando
- **[Download e archiviazione](./downloads-and-storage.md)** - Gestisci ciò che è salvato sulla TV
- **[Collegarsi ai fornitori](../content-providers/connecting-providers.md)** - Accedi di nuovo a un fornitore
