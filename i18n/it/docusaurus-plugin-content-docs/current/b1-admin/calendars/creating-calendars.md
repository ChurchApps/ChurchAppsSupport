---
title: "Creare calendari"
description: "Crea un calendario in B1 Admin, collega gruppi o importa file .ics e gestisci eventi, iscrizioni e note da un unico punto."
---

# Creare calendari

<div class="article-intro">

Creare un calendario in B1 Admin ti permette di costruire una vista curata degli eventi collegando uno o più gruppi. Gli eventi sono gestiti dai leader dei gruppi all'interno dei rispettivi gruppi, e il tuo calendario mostra questi eventi in un unico posto. Gli amministratori con accesso alla modifica possono aggiungere o modificare eventi per qualsiasi gruppo. I leader di gruppo non amministratori possono gestire solo gli eventi dei gruppi che guidano.

</div>

## Video di formazione {#training-video}

<YouTube id="UM-Wpzfrr-A" title="Creare calendari, eventi e prenotazioni di sale in B1" next="Iscrizioni agli eventi ed eventi a pagamento in B1" nextUrl="/docs/b1-admin/calendars/paid-registrations" />

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Configura i [gruppi](../groups/creating-groups.md) i cui eventi vuoi includere nel calendario
- Ti serve il permesso **Modifica contenuti**

</div>

## Creare un nuovo calendario {#creating-a-new-calendar}

1. In B1 Admin, apri il [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra), espandi **Calendari** e fai clic su **Calendari**.
2. Fai clic su **Aggiungi calendario** in cima alla pagina. Il modulo del nuovo calendario si apre sotto l'elenco dei calendari.
3. Inserisci un **Nome del calendario** (ad esempio "Eventi del ministero giovanile" o "Calendario principale della chiesa").
4. Fai clic su **Crea** per salvare il nuovo calendario.

Per rinominare o eliminare un calendario in seguito, passa con il mouse sulla sua riga nella pagina Calendari e fai clic su **Modifica** (oppure fai clic su **Modifica** nella pagina di dettaglio del calendario).

## La pagina di dettaglio del calendario {#the-calendar-detail-page}

Dopo aver creato un calendario, fai clic sul suo nome (oppure passa con il mouse sulla sua riga e fai clic su **Gestisci eventi**) per aprire la pagina di dettaglio. Questa pagina ha due aree principali:

- **Colonna sinistra** -- Il nome del calendario con le sue azioni (**Nuovo evento**, **Modifica**, **Importa .ics**, **Stampa** e **Codice di incorporamento**), un collegamento alle eventuali approvazioni in attesa e l'elenco **Gruppi nel calendario** che mostra quali gruppi sono inclusi in questo calendario. Fai clic su **Rimuovi** accanto a un gruppo per toglierlo dal calendario.
- **Area principale** -- La vista **Eventi del calendario** con gli eventi provenienti dai gruppi collegati, con i pulsanti **Iscriviti** e **Aggiungi gruppo** sopra. Usa **Oggi**, **Indietro**, **Avanti** e le viste **Mese**, **Settimana**, **Giorno** e **Agenda** per spostarti. Ogni evento è disegnato con il colore del suo gruppo. I colori vengono assegnati automaticamente e un gruppo mantiene lo stesso colore in ogni calendario.

Fai clic su **Stampa** per ottenere un mese stampabile. La stampa inizia con il logo della chiesa su sfondo chiaro (da [Aspetto](../website/appearance.md), se ne hai impostato uno), il nome della chiesa e il nome del calendario. I nomi degli eventi vanno a capo su più righe invece di essere tagliati, e i colori dei gruppi vengono mantenuti.

## Collegare gruppi {#connecting-groups}

I gruppi che hanno eventi nel calendario compaiono automaticamente nell'elenco **Gruppi nel calendario** sul lato sinistro della pagina di dettaglio.

1. Fai clic su **Aggiungi gruppo** sopra il calendario per associare un gruppo al tuo calendario.
2. Scegli il gruppo in **Seleziona un gruppo**. L'elenco include ogni gruppo normale della tua chiesa (i gruppi creati nella pagina [Gruppi](../groups/creating-groups.md)), non solo quelli di cui fai parte. I team di servizio non sono elencati.
3. Scegli **Aggiungi tutti gli eventi del gruppo**, oppure **Aggiungi eventi specifici** e fai clic su ciascun evento che vuoi nel piccolo calendario che compare ("Clicca per aggiungere"; un evento scelto diventa verde, e facendo clic di nuovo lo deselezioni). Qui vengono proposti solo gli eventi **pubblici** del gruppo. Se il gruppo non ha eventi pubblici, la finestra dice "Nessun evento trovato".
4. Fai clic su **Salva**.

Ogni evento compare nel calendario una sola volta. Se aggiungi un intero gruppo, eventuali suoi eventi che avevi già aggiunto singolarmente vengono inglobati nella voce del gruppo, e scegliere eventi specifici di un gruppo già presente nel calendario non aggiunge nulla di nuovo. Solo i gruppi aggiunti per intero sono elencati in **Gruppi nel calendario**.

### Importare un file .ics {#importing-an-ics-file}

Usa **Importa .ics** per portare eventi da Google Calendar, Outlook, Apple Calendar, Planning Center o qualsiasi altro programma che può esportare un file `.ics`.

1. Esporta il calendario dall'altro programma come file `.ics`.
2. Nella pagina di dettaglio del calendario, fai clic su **Importa .ics**. Si apre la finestra **Importa calendario .ics**.
3. Scegli il **Gruppo** a cui devono appartenere gli eventi importati. Vengono elencati solo i gruppi normali.
4. Fai clic su **Scegli file .ics** e seleziona il file, oppure incolla il testo del file in **Oppure incolla qui il contenuto .ics**.
5. Fai clic su **Importa**. Un messaggio come "Importati 42 eventi." conferma il risultato. **Importa** viene poi disattivato per quel file, così non lo importi due volte; per importare di nuovo, scegli un altro file o un altro gruppo.
6. Fai clic su **Chiudi**.

Ogni evento mantiene dal file il titolo, la descrizione, il luogo, inizio e fine, il flag di tutto il giorno e la regola di ripetizione. Gli eventi senza titolo vengono chiamati "(senza titolo)", e da un file vengono importati fino a 500 eventi. Gli eventi importati vengono creati come **Pubblici** nel gruppo scelto, e il gruppo viene aggiunto a questo calendario (come voce dell'intero gruppo) così gli eventi compaiono subito. Se il file non contiene eventi vedi "Nessun evento trovato nel file."; se non può essere letto, "Importazione non riuscita. Controlla il contenuto del file."

:::info
Importare crea eventi veri nel gruppo, esattamente come se un leader li avesse inseriti a mano. Per portare un calendario che continua a cambiare, indica alle persone un [link di iscrizione](./curated-calendar.md#sharing-your-calendar) e importa solo una volta.
:::

### Rimuovere un evento dal calendario {#removing-an-event-from-the-calendar}

Fai clic su un evento nel calendario, poi fai clic su **Rimuovi dal calendario**. Questo lo toglie solo da questo calendario -- l'evento resta nel suo gruppo. Se l'evento è nel calendario perché è stato aggiunto l'intero gruppo, rimuoverlo toglie da questo calendario tutti gli eventi di quel gruppo (che restano comunque nel gruppo). Per eliminare definitivamente un evento, eliminalo dal [calendario del gruppo](../groups/group-calendar.md).

:::tip
Collegare i gruppi al tuo calendario è un modo efficace per aggregare automaticamente gli eventi. Quando un leader di gruppo aggiunge un evento al proprio [gruppo](../groups/creating-groups.md), questo può confluire nel calendario dell'intera chiesa senza alcun lavoro extra da parte tua.
:::

:::info
Se vuoi creare un unico calendario che raccoglie eventi da molti gruppi della chiesa, consulta [Calendario curato](./curated-calendar.md) per un approccio più snello.
:::

## Aggiungere e modificare eventi {#adding-and-editing-events}

Fai clic su **Nuovo evento** nella pagina di dettaglio del calendario per aggiungere un evento, oppure fai clic su un evento nel calendario e poi su **Modifica** per cambiarlo. Il modulo **Nuovo evento** / **Modifica evento** ha questi campi:

- **Gruppo** -- Il gruppo a cui appartiene l'evento. I gruppi normali sono elencati; i team di servizio no. Se la tua chiesa ha [modelli di evento](./rooms-resources.md#event-templates), compare anche una casella **Modello**: scegline uno per compilare **Titolo**, **Descrizione**, **Sale** e **Risorse**, e per impostare **Fine** in base alla durata del modello (imposta prima **Inizio**; la durata viene ignorata per un evento di tutto il giorno). Scegli **(nessun modello)** per lasciare il modulo com'è.
- **Titolo**
- **Foto dell'evento** -- Fai clic su **Aggiungi foto** (o sul riquadro vuoto della foto) per scegliere o caricare un'immagine, ritagliata in un formato ampio 16:9. Fai clic su **Cambia foto** per sostituirla, oppure su **Rimuovi foto** per toglierla. La foto viene mostrata in cima alla pagina dell'evento sul tuo sito web e come sua anteprima quando un elemento Calendario mostra i **Prossimi eventi** (vedi [Mostrare gli eventi sul tuo sito web](#showing-events-on-your-website)).
- **Descrizione** -- Mostrata nella pagina dell'evento sul tuo sito web. Sono supportati testo in grassetto, elenchi e link.
- **Luogo** -- Facoltativo. Dove si svolge l'evento quando non è in una delle sale prenotate, ad esempio "Parco cittadino, gazebo 3". Viene mostrato nella finestra dell'evento nel calendario, sotto **Dove** nella pagina dell'evento sul tuo sito web, e nei feed del calendario e nel file calendario dell'evento.
- **Inizio** e **Fine**, **Si ripete** e **Visibilità** (**Pubblico** o **Privato**).
- **Tutto il giorno** -- Attivalo per un evento senza un orario preciso. **Inizio** e **Fine** diventano selettori di data, e l'evento va dall'inizio della sua prima data alla fine dell'ultima.
- **Tag** -- Etichette separate da virgole, ad esempio `youth, students`. Un elemento Calendario sul tuo sito web può essere impostato per mostrare solo gli eventi con un certo tag. Questo è lo stesso campo **Tag** presente nelle impostazioni di iscrizione dell'evento.
- **Chi può vedere le note** e **Chi può scrivere note** -- Chi può leggere e aggiungere alle note dell'evento (vedi [Note dell'evento](#event-notes)). Scegli **Solo staff** (predefinito), **Leader di gruppo** (i leader del gruppo dell'evento) oppure **Membri del gruppo** (tutti nel gruppo dell'evento, inclusi i suoi leader).
- **Sale** e **Risorse** -- Riserva spazi e attrezzature per l'evento. Ogni elenco mostra solo sale o risorse attive, raggruppate sotto le intestazioni delle loro categorie; una sala mostra posti e descrizione sotto il nome (ad esempio *120 posti · Proiettore e pianoforte*). Seleziona tutte quelle che ti servono. Per una risorsa di cui la chiesa possiede più unità compare una casella **Quantità** sotto l'elenco con una nota come *3 disponibili*; inserisci quante ne servono all'evento (mai più di quante ne possiedi). Una volta scelta una sala o una risorsa, puoi anche aggiungere **Allestimento (min prima)** e **Smontaggio (min dopo)**, oppure attivare **Finestra di prenotazione personalizzata** -- vedi [Prenotare una sala o una risorsa](./availability.md#booking-a-room-or-resource). Un avviso elenca eventuali conflitti con altre prenotazioni o blocchi prima del salvataggio. Vedi [Sale, risorse e programmazione](./rooms-resources.md) per configurare sale e risorse.
- **Promemoria** -- Espandi questa sezione per inviare promemoria prima dell'evento. Vedi [Promemoria degli eventi](./event-reminders.md).

**Gruppo**, **Titolo**, **Inizio** e **Fine** sono obbligatori per un nuovo evento, e la fine deve essere successiva all'inizio. Fai clic su **Salva**. Per eliminare un evento, aprilo nell'editor e fai clic su **Elimina** (eliminare un evento ricorrente chiede conferma che l'intera serie venga eliminata).

Un evento richiesto da un membro tramite **Richiedi un evento** nell'app B1 non ha un gruppo. Quando lo modifichi (ad esempio da [Approvazioni](./approvals.md)), **Gruppo** mostra **(nessun gruppo)** e puoi salvare senza sceglierne uno, oppure sceglierne uno se appartiene a un gruppo.

### Eventi ricorrenti {#repeating-events}

Seleziona **Si ripete** per rendere l'evento ricorrente. Imposta prima **Inizio**, perché le opzioni di ripetizione si basano su di esso. I campi della ricorrenza compaiono sotto **Tag**:

- **Intervallo** e **Frequenza** -- Con quale frequenza si ripete: ogni *n* **Giorni**, **Settimane** o **Mesi**. Ad esempio, 2 e **Settimana** significa una settimana sì e una no.
- Settimanale -- Pulsanti per i giorni della settimana (**D L M M G V S**). Il giorno della settimana della data di inizio è già selezionato; fai clic su altri per aggiungerli.
- Mensile -- La casella **Il** offre **Mensile nel giorno** *N* (la stessa data ogni mese) oppure **Mensile nel** *secondo martedì* (lo stesso giorno della settimana ogni mese, calcolato a partire dalla data di inizio).
- **Termina** -- **Mai**, **Il** una **Data di fine**, oppure **Dopo** un numero di **Occorrenze**.

Il calendario mostra ogni data della serie e le prenotazioni di sale e risorse vengono verificate per conflitti su ogni data. Per modificare o rimuovere in seguito una singola data, vedi [Modificare una sola data di un evento ricorrente](#changing-one-date-of-a-recurring-event).

### Duplicare un evento {#duplicating-an-event}

Per creare un evento simile senza riscriverlo, fai clic sull'evento nel calendario e poi su **Duplica**. Si apre un modulo **Nuovo evento** compilato a partire dall'originale:

- Al titolo viene aggiunto "(Copia)" alla fine.
- Inizio e fine vengono spostati alla data su cui hai fatto clic. Per un evento ricorrente, si tratta dell'occorrenza su cui hai fatto clic e non della prima data della serie.
- Vengono copiati descrizione, foto, luogo, gruppo, **Tutto il giorno**, visibilità, tag e le impostazioni delle note.
- Vengono selezionate le stesse sale e risorse, con le rispettive quantità e gli eventuali minuti di allestimento e smontaggio o la finestra di prenotazione personalizzata.

La copia non si ripete e non ha promemoria né impostazioni di iscrizione. Cambia ciò che ti serve e fai clic su **Salva**. Le sue prenotazioni di sale e risorse sono nuove richieste, quindi quelle che richiedono approvazione vanno in [Approvazioni](./approvals.md) come qualsiasi altra prenotazione. Se chiudi il modulo senza salvare, non viene salvato nulla.

### Modificare una sola data di un evento ricorrente {#changing-one-date-of-a-recurring-event}

Quando fai clic su una data di un evento ricorrente nel calendario e poi su **Modifica**, al salvataggio o all'eliminazione viene chiesto quali date modificare:

- **Solo questa data** -- Solo la data su cui hai fatto clic. Al salvataggio, quella data diventa un evento singolo con le tue modifiche, e il resto della serie resta invariato. All'eliminazione, viene rimossa solo quella data, e le sale e le risorse prenotate dalla serie vengono liberate per quella data, così altri eventi possono prenotarle e il [Calendario della disponibilità](./availability.md) non le mostra più come occupate.
- **Questa e tutte le date successive** -- La serie termina il giorno prima della data su cui hai fatto clic. Al salvataggio, le tue modifiche avviano una nuova serie da quella data; all'eliminazione, vengono rimosse le date rimanenti.
- **Tutte le date** -- L'intera serie, come prima.

Il modulo mostra la prima data della serie, ma **Solo questa data** e **Questa e tutte le date successive** spostano le modifiche di orario sulla data su cui hai fatto clic. Una data separata dalla serie mantiene le sale e le risorse della serie, ottiene le proprie prenotazioni e non copia i promemoria della serie. Se apri un evento ricorrente senza scegliere una data (ad esempio da **Approvazioni**), B1 ti chiede invece una conferma, perché il salvataggio aggiorna ogni data della serie.

### Note dell'evento {#event-notes}

Ogni evento ha una propria discussione di note per la pianificazione e il follow-up. Fai clic su un evento nella pagina di dettaglio del calendario; la finestra mostra i dettagli dell'evento (incluso il suo **Luogo**, se ne ha uno), i suoi promemoria e le sue **Note** sotto, con i pulsanti **Modifica**, **Duplica**, **Condividi**, **Gestisci iscrizioni** e **Rimuovi dal calendario**. Scrivi una nota e pubblicala per aggiungerla alla discussione.

Lo staff con il permesso di modificare contenuti o amministrare i calendari può sempre leggere e scrivere le note degli eventi. Le impostazioni **Chi può vedere le note** e **Chi può scrivere note** dell'evento decidono se anche i leader o i membri del gruppo dell'evento possono farlo.

### Mostrare gli eventi sul tuo sito web {#showing-events-on-your-website}

Per inserire un calendario nel tuo sito web, aggiungi un elemento **Calendario** a una pagina e scegli questo calendario. L'elemento può mostrare un calendario mensile oppure una griglia di riquadri dei prossimi eventi, e può essere limitato agli eventi con un determinato tag. I visitatori che fanno clic su un evento aprono la sua pagina dedicata. Vedi [Usare l'elemento Calendario](../website/page-editor.md#using-the-calendar-element).

## Attivare le iscrizioni agli eventi {#enabling-event-registration}

Puoi attivare le iscrizioni per qualsiasi evento del calendario, così i membri possono registrarsi tramite il sito web B1 o l'app mobile.

1. Fai clic su un evento esistente nel calendario (crealo prima, se necessario) e fai clic su **Gestisci iscrizioni**. Si apre la pagina delle iscrizioni dell'evento. (Il pulsante **Attiva le iscrizioni** nella pagina **Iscrizioni** ti porta ai tuoi calendari per scegliere un evento.)
2. Fai clic su **Modifica impostazioni**, poi attiva **Abilita iscrizioni** nella scheda **Impostazioni iscrizione**.
3. Configura le impostazioni di iscrizione:
   - **Capienza** (facoltativa) -- Imposta un numero massimo di iscrizioni. Lascia vuoto per un numero illimitato.
   - **Apertura iscrizioni** -- La data e l'ora in cui le iscrizioni diventano disponibili.
   - **Chiusura iscrizioni** -- La data e l'ora in cui le iscrizioni si chiudono.
   - **Tag** -- Etichette separate da virgole (ad esempio "giovani, ritiro, VBS") per aiutare a categorizzare gli eventi con iscrizione.
   - **Domande di iscrizione** -- Facoltativamente, allega un [modulo](../forms/creating-forms.md) così chi si iscrive risponde a domande aggiuntive (restrizioni alimentari, taglia della maglietta, contatto di emergenza, ecc.) durante la registrazione. Scegli **Nessuno** per non inserire domande.
   - **Attiva lista d'attesa** -- Quando l'evento è al completo, permetti ad altri iscritti di unirsi a una lista d'attesa invece di essere respinti. Vedi [Iscrizioni a pagamento](./paid-registrations.md#waitlist).
   - **I membri possono annullare la propria iscrizione** -- Attivo per impostazione predefinita. Disattivalo se i membri devono contattare la chiesa per annullare.
   - **Consenti il pagamento differito (contanti o assegno)** -- Permetti ai membri di iscriversi subito a un evento a pagamento e pagare di persona. Vedi [Opzioni di pagamento e annullamento](./paid-registrations.md#payment-and-cancellation-options).
   - **Messaggio di conferma** -- Testo semplice facoltativo aggiunto all'email di conferma dell'iscrizione, ad esempio indicazioni stradali o cosa portare.
4. Fai clic su **Salva impostazioni**.

:::tip
Stai configurando di nuovo lo stesso tipo di evento? Fai clic su **Copia impostazioni da un altro evento** in cima alla scheda delle impostazioni per copiare capienza, lista d'attesa, tag, domande, tipi di partecipante, selezioni e codici sconto da un evento precedente. Vedi [Copiare le impostazioni da un altro evento](./paid-registrations.md#copying-setup-from-another-event).
:::

Per gli eventi a pagamento, la stessa pagina delle impostazioni ti permette di definire **Tipi di partecipante** con prezzo, **Selezioni** facoltative (extra) e **Codici sconto**, con i pagamenti raccolti tramite il fornitore di donazioni della tua chiesa. Vedi [Iscrizioni a pagamento](./paid-registrations.md) per la guida completa.

Una volta attivate le iscrizioni, i membri vedranno un pulsante **Iscriviti a questo evento** quando visualizzano l'evento su [B1.church o nell'app B1](../../b1-church/events/registering.md). Se hai allegato un modulo, chi si iscrive vedrà un passaggio **Domande** durante la registrazione e le sue risposte verranno salvate insieme all'iscrizione.

:::info
Le Domande di iscrizione funzionano solo con moduli che **non** sono contrassegnati come Riservati. Un modulo riservato viene saltato automaticamente durante la registrazione invece di essere mostrato, quindi usa un modulo non riservato quando alleghi domande a un evento.
:::

### Condividere il link di un evento {#sharing-an-event-link}

Per invitare persone che non sono nel database della tua chiesa, condividi la pagina dell'evento stessa. Fai clic sull'evento nel calendario e poi su **Condividi**, oppure fai clic su **Condividi** nella pagina di iscrizione dell'evento. Una finestra mostra il link dell'evento e un codice QR: fai clic sull'icona di copia per copiare il link, oppure su **Scarica PNG** per salvare il codice QR per un volantino o una diapositiva. Chiunque abbia il link può vedere l'evento, aggiungerlo al proprio calendario e, con le iscrizioni attive, iscriversi come ospite inserendo solo nome ed email.

Un evento **Privato** resta fuori dal calendario del sito, ma può comunque essere condiviso una volta attivate le iscrizioni. Un evento privato senza iscrizioni non ha una pagina pubblica, quindi non ha il pulsante **Condividi**.

Nell'app B1, gli eventi nel calendario di un gruppo hanno un link **Condividi** che apre il foglio di condivisione del telefono con lo stesso link.

### Gestire le iscrizioni {#managing-registrations}

Nel menu Jump, scegli **Calendari > Iscrizioni** per vedere ogni evento con le iscrizioni attive e quanto è pieno, poi fai clic su un evento per gestirne l'elenco: aggiungi partecipanti, filtra per stato o tipo, visualizza le risposte, esporta un CSV e annulla, ripristina, promuovi o elimina le iscrizioni. Per l'elenco serve il permesso **Visualizza iscrizioni**, mentre per modificarlo serve **Modifica iscrizioni**. Vedi [Gestire le iscrizioni](./managing-registrations.md) per la guida completa e [Iscrizioni a pagamento](./paid-registrations.md) per pagamenti e rimborsi.

:::tip
Usa la barra di avanzamento della capienza nella pagina Iscrizioni per monitorare quanto velocemente si stanno riempiendo gli eventi. La barra diventa rossa quando un evento raggiunge o supera la capienza.
:::

## Prossimi passi {#next-steps}

- [Calendario curato](./curated-calendar.md) -- Crea un calendario che attinge da più gruppi
- [Gestire le iscrizioni](./managing-registrations.md) -- Lavora sull'elenco: aggiungi partecipanti, filtra, esporta, annulla, ripristina e promuovi
- [Iscrizioni a pagamento](./paid-registrations.md) -- Tipi di partecipante, selezioni extra, codici sconto, pagamenti e liste d'attesa
- [Promemoria degli eventi](./event-reminders.md) -- Ricorda ai membri del gruppo o agli iscritti prima dell'evento
- [Guida alle iscrizioni agli eventi](../guides/event-registration.md) -- Guida passo passo per configurare le iscrizioni agli eventi
- [Panoramica dei calendari](./index.md) -- Torna alla panoramica dei calendari
