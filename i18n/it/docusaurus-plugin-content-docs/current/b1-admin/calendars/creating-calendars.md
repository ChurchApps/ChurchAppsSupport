---
title: "Creare calendari"
description: "Crea un calendario in B1 Admin, collega gruppi o importa file .ics, e gestisci eventi, iscrizioni e note da un unico punto."
---

# Creare calendari

<div class="article-intro">

Creare un calendario in B1 Admin ti permette di costruire una vista selezionata di eventi collegando uno o più gruppi. Gli eventi sono gestiti dai leader dei gruppi all'interno dei propri gruppi, e il tuo calendario mostra quegli eventi in un unico posto. Gli amministratori con accesso alla modifica possono aggiungere o modificare eventi di qualsiasi gruppo. I leader di gruppo che non sono amministratori possono gestire solo gli eventi dei gruppi che guidano.

</div>

## Video di formazione

<YouTube id="kJRCaFK2deU" title="Creating Calendars, Events, and Room Bookings in B1" next="Event Registration and Paid Events in B1" nextUrl="/docs/b1-admin/calendars/paid-registrations" />

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Configura i [gruppi](../groups/creating-groups.md) i cui eventi vuoi includere nel calendario
- Ti serve il permesso **Modifica contenuti**

</div>

## Creare un nuovo calendario

1. In B1 Admin, apri il [menu Vai a](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra), espandi **Calendari** e fai clic su **Calendari**.
2. Fai clic su **Aggiungi calendario** in cima alla pagina. Il modulo del nuovo calendario si apre sotto l'elenco dei calendari.
3. Inserisci un **Nome calendario** (ad esempio "Eventi del ministero giovanile" o "Calendario principale della chiesa").
4. Fai clic su **Crea** per salvare il nuovo calendario.

Per rinominare o eliminare un calendario in seguito, passa il mouse sulla sua riga nella pagina Calendari e fai clic su **Modifica** (oppure fai clic su **Modifica** nella pagina di dettaglio del calendario).

## La pagina di dettaglio del calendario {#the-calendar-detail-page}

Dopo aver creato un calendario, fai clic sul suo nome (oppure passa il mouse sulla sua riga e fai clic su **Gestisci eventi**) per aprire la pagina di dettaglio. Questa pagina ha due aree principali:

- **Colonna sinistra** -- Il nome del calendario con le sue azioni (**Nuovo evento**, **Modifica**, **Importa .ics**, **Stampa** e **Codice di incorporamento**), un link a eventuali approvazioni in sospeso e l'elenco **Gruppi nel calendario** che mostra quali gruppi sono inclusi in questo calendario. Fai clic su **Rimuovi** accanto a un gruppo per toglierlo dal calendario.
- **Area principale** -- La vista **Eventi del calendario** con gli eventi provenienti dai gruppi collegati, con i pulsanti **Iscriviti** e **Aggiungi gruppo** sopra di essa. Usa **Oggi**, **Indietro**, **Avanti** e le viste **Mese**, **Settimana**, **Giorno** e **Agenda** per muoverti. Ogni evento è disegnato con il colore del suo gruppo. I colori vengono scelti automaticamente, e un gruppo mantiene lo stesso colore in ogni calendario.

Fai clic su **Stampa** per ottenere un mese stampabile. La stampa inizia con il logo della chiesa per sfondo chiaro (da [Aspetto](../website/appearance.md), se ne hai impostato uno), il nome della chiesa e il nome del calendario. I nomi degli eventi vanno a capo su più righe invece di essere tagliati, e i colori dei gruppi vengono mantenuti.

## Collegare gruppi

I gruppi che hanno eventi nel calendario compaiono automaticamente nell'elenco **Gruppi nel calendario** sul lato sinistro della pagina di dettaglio.

1. Fai clic su **Aggiungi gruppo** sopra il calendario per associare un gruppo al tuo calendario.
2. Scegli il gruppo in **Seleziona un gruppo**. L'elenco include ogni gruppo regolare della tua chiesa (i gruppi creati nella pagina [Gruppi](../groups/creating-groups.md)), non solo quelli di cui fai parte. I team di servizio non sono elencati.
3. Scegli **Aggiungi tutti gli eventi del gruppo**, oppure **Aggiungi eventi specifici** e fai clic su ciascun evento che ti interessa nel piccolo calendario che compare ("Clicca per aggiungere"; un evento selezionato diventa verde, e fare clic di nuovo lo deseleziona). Qui vengono proposti solo gli eventi **pubblici** del gruppo. Se il gruppo non ha eventi pubblici, la finestra dice "Nessun evento trovato".
4. Fai clic su **Salva**.

Ogni evento compare nel calendario una sola volta. Se aggiungi un intero gruppo, eventuali suoi eventi che avevi già aggiunto uno alla volta vengono inglobati nella voce del gruppo, e selezionare eventi specifici di un gruppo già presente nel calendario non aggiunge nulla di nuovo. Solo i gruppi aggiunti per intero sono elencati in **Gruppi nel calendario**.

### Importare un file .ics

Usa **Importa .ics** per portare eventi da Google Calendar, Outlook, Calendario Apple, Planning Center o qualsiasi altro programma che possa esportare un file `.ics`.

1. Esporta il calendario dall'altro programma come file `.ics`.
2. Nella pagina di dettaglio del calendario, fai clic su **Importa .ics**. Si apre la finestra **Importa calendario .ics**.
3. Scegli il **Gruppo** a cui devono appartenere gli eventi importati. Sono elencati solo i gruppi regolari.
4. Fai clic su **Scegli file .ics** e seleziona il file, oppure incolla il testo del file in **Oppure incolla qui il contenuto .ics**.
5. Fai clic su **Importa**. Un messaggio come "Importati 42 eventi." conferma il risultato. **Importa** viene poi disattivato per quel file così da non importarlo due volte; scegli un altro file o gruppo per importare di nuovo.
6. Fai clic su **Chiudi**.

Ogni evento mantiene titolo, descrizione, luogo, inizio e fine, il flag per tutto il giorno e la regola di ripetizione presenti nel file. Gli eventi senza titolo vengono chiamati "(senza titolo)", e da un file possono essere importati fino a 500 eventi. Gli eventi importati vengono creati come **Pubblici** nel gruppo scelto, e il gruppo viene aggiunto a questo calendario (come voce di gruppo intero) così che gli eventi compaiano subito. Se il file non contiene eventi vedi "Nessun evento trovato nel file."; se non può essere letto, "Importazione non riuscita. Controlla il contenuto del file."

:::info
Importare crea eventi reali nel gruppo, esattamente come se un leader li avesse inseriti a mano. Per portare dentro un calendario che cambia continuamente, indica alle persone un [link di iscrizione](./curated-calendar.md#sharing-your-calendar) e importa una sola volta.
:::

### Rimuovere un evento dal calendario

Fai clic su un evento nel calendario, poi fai clic su **Rimuovi dal calendario**. Questo toglie l'evento solo da questo calendario -- l'evento resta nel suo gruppo. Se l'evento è nel calendario perché è stato aggiunto l'intero gruppo, rimuoverlo toglie da questo calendario tutti gli eventi di quel gruppo (che restano comunque nel gruppo). Per eliminare un evento in modo definitivo, eliminalo dal [calendario del gruppo](../groups/group-calendar.md).

:::tip
Collegare gruppi al tuo calendario è un modo efficace per aggregare automaticamente gli eventi. Quando un leader di gruppo aggiunge un evento al proprio [gruppo](../groups/creating-groups.md), questo può confluire nel calendario dell'intera chiesa senza alcun lavoro extra da parte tua.
:::

:::info
Se vuoi creare un unico calendario che raccoglie eventi da molti gruppi della chiesa, vedi [Calendario curato](./curated-calendar.md) per un approccio più semplice.
:::

## Aggiungere e modificare eventi {#adding-and-editing-events}

Fai clic su **Nuovo evento** nella pagina di dettaglio del calendario per aggiungere un evento, oppure fai clic su un evento nel calendario e poi su **Modifica** per cambiarlo. Il modulo **Nuovo evento** / **Modifica evento** ha questi campi:

- **Gruppo** -- Il gruppo a cui appartiene l'evento. Sono elencati i gruppi regolari; i team di servizio no. Se la tua chiesa ha [modelli di evento](./rooms-resources.md#event-templates), compare anche una casella **Modello**: sceglierne uno compila **Titolo**, **Descrizione**, **Stanze** e **Risorse**, e imposta **Fine** in base alla durata del modello (imposta prima **Inizio**; la durata viene ignorata per un evento di tutto il giorno). Scegli **(nessun modello)** per lasciare il modulo com'è.
- **Titolo**
- **Foto dell'evento** -- Fai clic su **Aggiungi foto** (oppure sulla casella vuota della foto) per scegliere o caricare un'immagine, ritagliata in un formato ampio 16:9. Fai clic su **Cambia foto** per sostituirla, oppure su **Rimuovi foto** per eliminarla. La foto viene mostrata in cima alla pagina dell'evento sul tuo sito web e come sua anteprima quando un elemento Calendario mostra i **Prossimi eventi** (vedi [Mostrare gli eventi sul tuo sito web](#showing-events-on-your-website)).
- **Descrizione** -- Mostrata nella pagina dell'evento sul tuo sito web. Sono supportati grassetti, elenchi e link.
- **Luogo** -- Facoltativo. Dove si svolge l'evento quando non si tiene in una delle stanze prenotate, ad esempio "Parco cittadino, tettoia 3." Viene mostrato nella finestra dell'evento sul calendario, sotto **Dove** nella pagina dell'evento sul tuo sito web, e nei feed del calendario e nel file calendario dell'evento.
- **Inizio** e **Fine**, **Ripeti** e **Visibilità** (**Pubblico** o **Privato**).
- **Tutto il giorno** -- Attivalo per un evento senza orario preciso. **Inizio** e **Fine** diventano selettori di data, e l'evento va dall'inizio della sua prima data alla fine dell'ultima.
- **Etichette** -- Etichette separate da virgole, come `giovani, studenti`. Un elemento Calendario sul tuo sito web può essere impostato per mostrare solo gli eventi con una certa etichetta. Questo è lo stesso campo **Etichette** mostrato nelle impostazioni di iscrizione dell'evento.
- **Chi può vedere le note** e **Chi può pubblicare note** -- Chi può leggere e aggiungere alla discussione delle note dell'evento (vedi [Note dell'evento](#event-notes)). Scegli **Solo personale** (predefinito), **Leader di gruppo** (leader del gruppo dell'evento) oppure **Membri del gruppo** (tutti nel gruppo dell'evento, inclusi i suoi leader).
- **Stanze** e **Risorse** -- Riserva spazi e attrezzature per l'evento. Ogni elenco mostra solo stanze o risorse attive, raggruppate sotto i titoli delle rispettive categorie; una stanza mostra i suoi posti e la sua descrizione sotto il nome (ad esempio *120 posti · Proiettore e pianoforte*). Spunta quante ne servono. Per una risorsa di cui la chiesa possiede più unità, sotto l'elenco compare una casella **Quantità** con una nota come *3 disponibili*; inserisci quante ne servono all'evento (mai più di quelle che possiedi). Una volta scelta una stanza o una risorsa, puoi anche aggiungere **Allestimento (min prima)** e **Smontaggio (min dopo)**, oppure attivare **Finestra di prenotazione personalizzata** -- vedi [Prenotare una stanza o una risorsa](./availability.md#booking-a-room-or-resource). Un avviso elenca eventuali conflitti con altre prenotazioni o blocchi prima di salvare. Vedi [Stanze, risorse e pianificazione](./rooms-resources.md) per configurare stanze e risorse.
- **Promemoria** -- Espandi questa sezione per inviare promemoria prima dell'evento. Vedi [Promemoria degli eventi](./event-reminders.md).

**Gruppo**, **Titolo**, **Inizio** e **Fine** sono obbligatori per un nuovo evento, e la fine deve essere successiva all'inizio. Fai clic su **Salva**. Per eliminare un evento, aprilo nell'editor e fai clic su **Elimina** (eliminare un evento ricorrente chiede di confermare che l'intera serie verrà eliminata).

Un evento richiesto da un membro tramite **Richiedi un evento** nell'app B1 non ha un gruppo. Quando lo modifichi (ad esempio dalle [Approvazioni](./approvals.md)), **Gruppo** mostra **(nessun gruppo)** e puoi salvare senza sceglierne uno, oppure sceglierne uno se appartiene a un gruppo.

### Eventi ricorrenti {#repeating-events}

Spunta **Ripeti** per far ripetere l'evento. Imposta prima **Inizio**, perché le opzioni di ripetizione si basano su di esso. I campi di ricorrenza compaiono sotto **Etichette**:

- **Intervallo** e **Frequenza** -- Con quale cadenza si ripete: ogni *n* **Giorni**, **Settimane** o **Mesi**. Ad esempio, 2 e **Settimana** significa ogni due settimane.
- Settimanale -- Pulsanti per i giorni della settimana (**D L M M G V S**). Il giorno della settimana della data di inizio viene scelto per te; fai clic su altri per aggiungerli.
- Mensile -- La casella **Il** offre **Mensile il giorno** *N* (la stessa data ogni mese) oppure **Mensile il** *secondo martedì* (lo stesso giorno della settimana ogni mese, calcolato a partire dalla data di inizio).
- **Termina** -- **Mai**, **Il** una **Data di fine**, oppure **Dopo** un numero di **Occorrenze**.

Il calendario disegna ogni data della serie, e le prenotazioni di stanze e risorse vengono verificate per conflitti su ogni data. Per cambiare o rimuovere una singola data in seguito, vedi [Cambiare una data di un evento ricorrente](#changing-one-date-of-a-recurring-event).

### Duplicare un evento {#duplicating-an-event}

Per creare un evento simile senza riscrivere tutto, fai clic sull'evento nel calendario e fai clic su **Duplica**. Si apre un modulo **Nuovo evento** compilato a partire dall'originale:

- Al titolo viene aggiunto "(Copia)" alla fine.
- Inizio e fine vengono spostati alla data su cui hai fatto clic. Per un evento ricorrente, è l'occorrenza su cui hai cliccato e non la prima data della serie.
- Vengono copiati descrizione, foto, luogo, gruppo, **Tutto il giorno**, visibilità, etichette e impostazioni delle note.
- Vengono scelte le stesse stanze e risorse, con le loro quantità e gli eventuali minuti di allestimento e smontaggio o la finestra di prenotazione personalizzata.

La copia non si ripete e non ha promemoria né impostazioni di iscrizione. Modifica ciò che ti serve e fai clic su **Salva**. Le sue prenotazioni di stanze e risorse sono nuove richieste, quindi quelle che richiedono approvazione vanno nelle [Approvazioni](./approvals.md) come qualsiasi altra prenotazione. Non viene salvato nulla se chiudi il modulo senza salvare.



### Cambiare una data di un evento ricorrente {#changing-one-date-of-a-recurring-event}

Quando fai clic su una data di un evento ricorrente nel calendario e poi su **Modifica**, salvare o eliminare chiede quali date cambiare:

- **Solo questa data** -- Solo la data su cui hai fatto clic. Al salvataggio, quella data diventa un evento singolo con le tue modifiche, e il resto della serie resta com'era. All'eliminazione, viene rimossa solo quella data, e le stanze e le risorse che la serie prenota per quella data vengono liberate, così altri eventi possono prenotarle e il calendario [Disponibilità](./availability.md) non le mostra più come occupate.
- **Questa e tutte le date successive** -- La serie termina il giorno prima della data su cui hai fatto clic. Al salvataggio, le tue modifiche avviano una nuova serie da quella data; all'eliminazione, vengono rimosse le date rimanenti.
- **Tutte le date** -- L'intera serie, come prima.

Il modulo mostra la prima data della serie, ma **Solo questa data** e **Questa e tutte le date successive** spostano le tue modifiche di orario sulla data su cui hai fatto clic. Una data separata mantiene le stanze e le risorse della serie, ottiene prenotazioni proprie e non copia i promemoria della serie. Se apri un evento ricorrente senza scegliere una data (ad esempio da **Approvazioni**), B1 ti chiede invece di confermare, perché salvare aggiorna ogni data della serie.

### Note dell'evento {#event-notes}

Ogni evento ha una propria discussione di note per pianificazione e follow-up. Fai clic su un evento nella pagina di dettaglio del calendario; la finestra mostra i dettagli dell'evento (incluso il suo **Luogo**, se presente), i suoi promemoria e le sue **Note** sotto, con i pulsanti **Modifica**, **Duplica**, **Condividi**, **Gestisci iscrizioni** e **Rimuovi dal calendario**. Scrivi una nota e pubblicala per aggiungerla alla discussione.

Il personale con il permesso di modificare contenuti o amministrare i calendari può sempre leggere e pubblicare note dell'evento. Le impostazioni **Chi può vedere le note** e **Chi può pubblicare note** dell'evento decidono se anche i leader o i membri del gruppo dell'evento possono farlo.

### Mostrare gli eventi sul tuo sito web {#showing-events-on-your-website}

Per inserire un calendario nel tuo sito web, aggiungi un elemento **Calendario** a una pagina e scegli questo calendario. L'elemento può mostrare un calendario mensile oppure una griglia di riquadri dei prossimi eventi, e può essere limitato agli eventi con una sola etichetta. I visitatori che fanno clic su un evento aprono la sua pagina dedicata. Vedi [Usare l'elemento Calendario](../website/page-editor.md#using-the-calendar-element).

## Abilitare l'iscrizione agli eventi {#enabling-event-registration}

Puoi attivare le iscrizioni per qualsiasi evento del calendario così che i membri possano iscriversi tramite il sito B1 o l'app mobile.

1. Fai clic su un evento esistente nel calendario (crealo prima se necessario) e fai clic su **Gestisci iscrizioni**. Si apre la pagina di iscrizione dell'evento. (Il pulsante **Attiva iscrizioni** nella pagina **Iscrizioni** ti porta ai calendari per scegliere un evento.)
2. Fai clic su **Modifica impostazioni**, poi attiva **Abilita iscrizioni** nella scheda **Impostazioni di iscrizione**.
3. Configura le impostazioni di iscrizione:
   - **Capienza** (facoltativo) -- Imposta il numero massimo di persone. Ogni persona di un'iscrizione conta, quindi una famiglia di quattro persone occupa quattro posti. Lascia vuoto per nessun limite.
   - **Apertura iscrizioni** -- La data e l'ora in cui le iscrizioni diventano disponibili.
   - **Chiusura iscrizioni** -- La data e l'ora in cui le iscrizioni si chiudono.
   - **Etichette** -- Etichette separate da virgole (ad esempio "giovani, ritiro, vbs") per aiutare a classificare gli eventi a cui ci si può iscrivere.
   - **Domande di iscrizione** -- Facoltativamente allega un [modulo](../forms/creating-forms.md) così chi si iscrive risponde a domande extra (restrizioni alimentari, taglia della maglietta, contatto di emergenza, ecc.) durante l'iscrizione. Scegli **Nessuno** per saltare le domande.
   - **Abilita lista d'attesa** -- Quando l'evento è al completo, permetti ad altri iscritti di entrare in una lista d'attesa invece di essere respinti. Vedi [Iscrizioni a pagamento](./paid-registrations.md#waitlist).
   - **I membri possono annullare la propria iscrizione** -- Attivo per impostazione predefinita. Disattivalo se i membri devono contattare la chiesa per annullare.
   - **Consenti pagamento successivo (contanti o assegno)** -- Permetti di iscriversi subito a un evento a pagamento e pagare di persona. Vedi [Opzioni di pagamento e annullamento](./paid-registrations.md#payment-and-cancellation-options).
   - **Messaggio di conferma** -- Testo semplice facoltativo aggiunto all'email di conferma dell'iscrizione, come indicazioni o cosa portare.
4. Fai clic su **Salva impostazioni**.

:::tip
Stai per impostare di nuovo lo stesso evento? Fai clic su **Copia impostazioni da un altro evento** in cima alla scheda delle impostazioni per copiare capienza, lista d'attesa, etichette, domande, tipi di partecipante, selezioni e codici sconto da un evento precedente. Vedi [Copiare la configurazione da un altro evento](./paid-registrations.md#copying-setup-from-another-event).
:::

Per gli eventi a pagamento, la stessa pagina delle impostazioni ti permette di definire **Tipi di partecipante** con prezzo, **Selezioni** facoltative (extra) e **Codici sconto**, con i pagamenti raccolti tramite il fornitore di donazioni della tua chiesa. Vedi [Iscrizioni a pagamento](./paid-registrations.md) per la guida completa.

Una volta attivate le iscrizioni, i membri vedranno un pulsante **Iscriviti a questo evento** quando visualizzano l'evento su [B1.church o nell'app B1](../../b1-church/events/registering.md). Se hai allegato un modulo, chi si iscrive vede un passaggio **Domande** durante l'iscrizione e le sue risposte vengono salvate con l'iscrizione.

:::info
Le Domande di iscrizione funzionano solo con moduli che **non** sono contrassegnati come Riservati. Un modulo riservato viene saltato automaticamente durante l'iscrizione invece di essere mostrato, quindi usa un modulo non riservato quando alleghi domande a un evento.
:::

### Condividere il link di un evento {#sharing-an-event-link}

Per invitare persone che non sono nel database della tua chiesa, condividi la pagina dell'evento. Fai clic sull'evento nel calendario e poi su **Condividi**, oppure fai clic su **Condividi** nella pagina di iscrizione dell'evento. Una finestra mostra il link dell'evento e un codice QR: fai clic sull'icona di copia per copiare il link, oppure su **Scarica PNG** per salvare il codice QR per un volantino o una diapositiva. Chiunque abbia il link può vedere l'evento, aggiungerlo al proprio calendario e, con le iscrizioni attive, iscriversi come ospite con solo nome ed email.

Un evento **Privato** resta fuori dal calendario del tuo sito ma può comunque essere condiviso una volta attivate le iscrizioni. Un evento privato senza iscrizioni non ha una pagina pubblica, quindi non ha il pulsante **Condividi**.

Nell'app B1, gli eventi nel calendario di un gruppo hanno un link **Condividi** che apre il foglio di condivisione del telefono con lo stesso link.

### Gestire le iscrizioni

Nel menu Vai a, scegli **Calendari > Iscrizioni** per vedere ogni evento con le iscrizioni attive e quanto è pieno, poi fai clic su un evento per gestirne l'elenco: aggiungi partecipanti, filtra per stato o tipo, visualizza le risposte, esporta un CSV e annulla, ripristina, promuovi o elimina iscrizioni. Per visualizzare l'elenco serve il permesso **Visualizza iscrizioni**, mentre per modificarlo serve **Modifica iscrizioni**. Vedi [Gestire le iscrizioni](./managing-registrations.md) per la guida completa e [Iscrizioni a pagamento](./paid-registrations.md) per pagamenti e rimborsi.

:::tip
Usa la barra di avanzamento della capienza nella pagina Iscrizioni per monitorare quanto velocemente si riempiono gli eventi. La barra diventa rossa quando un evento raggiunge o supera la capienza.
:::

## Passi successivi

- [Calendario curato](./curated-calendar.md) -- Crea un calendario che attinge da più gruppi
- [Gestire le iscrizioni](./managing-registrations.md) -- Gestisci l'elenco: aggiungi partecipanti, filtra, esporta, annulla, ripristina e promuovi
- [Iscrizioni a pagamento](./paid-registrations.md) -- Tipi di partecipante, selezioni extra, codici sconto, pagamenti e liste d'attesa
- [Promemoria degli eventi](./event-reminders.md) -- Ricorda ai membri del gruppo o agli iscritti l'evento prima che inizi
- [Guida alle iscrizioni agli eventi](../guides/event-registration.md) -- Guida passo passo per configurare le iscrizioni agli eventi
- [Panoramica dei calendari](./index.md) -- Torna alla panoramica dei calendari
