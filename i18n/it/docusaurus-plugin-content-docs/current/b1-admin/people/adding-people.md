---
title: "Aggiungere persone"
description: "Aggiungi una persona al database della chiesa in B1 Admin, compila i suoi dati e collega i familiari in nuclei familiari per il check-in e i report."
---

# Aggiungere persone

<div class="article-intro">

La sezione Persone è la base di B1 Admin: è il database dei membri della tua chiesa. Ogni altra funzione (gruppi, presenze, donazioni, moduli) fa riferimento alle schede delle persone. Questa guida ti accompagna nell'aggiunta di una persona al database, nella modifica dei suoi dati e nel collegamento dei familiari in nuclei familiari.

</div>

## Video tutorial

<YouTube id="GtsczJ8JPio" title="Adding People and Households in B1" next="Importing Your People Database in B1" nextUrl="/docs/b1-admin/people/importing-data" />

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Ti serve un account B1 Admin attivo con il permesso di gestire le persone. Vedi [Ruoli e permessi](roles-permissions.md) se non sei sicuro del tuo livello di accesso.
- Se devi aggiungere più di qualche persona, valuta lo strumento di [importazione CSV](importing-data.md).

</div>

## Aggiungere una persona

1. Vai alla dashboard di B1.church Admin.
2. Apri il [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra), espandi **Persone** e clicca su **Persone**.
3. Clicca sul pulsante **Aggiungi persona** nell'intestazione della pagina. La pagina scorre fino al modulo **Aggiungi una nuova persona**, sotto l'elenco.
4. Inserisci **Nome** e **Cognome** della persona (entrambi obbligatori). Facoltativamente puoi aggiungere **Titolo**, **Email** e **Cellulare**, poi clicca su **Aggiungi** (oppure premi **Invio**).

B1 crea un nuovo nucleo familiare per la persona, con il nome del suo cognome.

Si apre la scheda profilo della persona, pronta per l'aggiunta di altri dettagli.

:::tip
Se stai passando da un altro sistema di gestione per chiese, la funzione [Importa dati](importing-data.md) ti permette di caricare l'intero elenco da un file CSV, molto più rapidamente che aggiungere le persone una alla volta.
:::

### Avvisi di duplicato {#duplicate-warnings}

Quando inserisci un indirizzo email nel modulo **Aggiungi una nuova persona**, B1 verifica la presenza di duplicati prima del salvataggio. Se l'indirizzo email (oppure, quando crei una persona dal modulo di modifica completo, il numero di telefono o la combinazione di nome, cognome e data di nascita) corrisponde a qualcuno già presente nel database, prima che il nuovo record venga salvato compare una finestra **Possibile duplicato**. Vengono elencate le persone corrispondenti con email, telefono e data di nascita, così puoi confrontarli.

- Clicca su **Usa esistente** accanto a una corrispondenza per usare la scheda di quella persona invece di crearne una nuova.
- Clicca su **Crea comunque** per aggiungere la nuova persona anche se è stata trovata una possibile corrispondenza.

Il controllo dei duplicati avviene solo quando crei una persona nuova: la modifica di una scheda esistente non lo attiva mai. Serve a impedire nuovi duplicati, non unisce due record già esistenti. Per trovare e unire record già duplicati, usa [Possibili duplicati](./searching-people.md#possible-duplicates) nella pagina Persone.

## Modificare i dettagli {#editing-details}

1. Nella scheda profilo della persona, clicca sul pulsante **Modifica** a sinistra, sotto la sezione **Nucleo familiare**.
2. Nel modulo **Dati personali**, inserisci altre informazioni come il **Titolo** (scegli tra Sig., Sig.ra, Sig.na, Ms, Dott., Prof., Rev. o Pastore dall'elenco, oppure digita il tuo, fino a 10 caratteri), il secondo nome, il soprannome, le **Note per il cartellino** (stampate sui cartellini del check-in e mostrate come etichetta di avviso nella scheda profilo), il **Numero donatore**, lo stato di membro (**Visitatore**, **Ospite**, **Frequentatore abituale**, **Membro**, **Personale**, **Inattivo** o **Deceduto**), il genere, lo stato civile, la data di nascita e di anniversario, il campus, l'indirizzo, i numeri di telefono con interni e, per bambini e studenti, la classe e la scuola. Seleziona **Nascondi me dall'elenco dei membri** per escludere la persona dall'[elenco stampato](./print-directory.md) e dall'elenco dei membri dell'app. Seleziona **Disattiva i messaggi privati** per impedire alla persona di avviare o ricevere nuove conversazioni private uno a uno nell'app B1; può comunque partecipare alle conversazioni di gruppo, le conversazioni private già esistenti non vengono toccate, e solo il personale può modificare questa impostazione. Funziona insieme all'impostazione della chiesa [Età minima per i messaggi privati](../settings/mobile-app.md). I [campi personalizzati](../settings/custom-fields.md) compaiono dove il pacchetto di personalizzazione della tua chiesa li colloca (i campi migrati dalla vecchia schermata Campi personalizzati si trovano in fondo al modulo).
3. Clicca su **Salva** per memorizzare i dati personali, oppure su **Annulla** per chiudere il modulo senza salvare.

Se modifichi l'indirizzo o il telefono di casa di una persona che condivide il nucleo familiare con altri, B1 chiede se usare il nuovo valore per l'intero nucleo. La finestra si intitola **Aggiorna indirizzo**, **Aggiorna telefono di casa** oppure **Aggiorna indirizzo e telefono di casa**, a seconda di cosa è cambiato; clicca su **Sì** per copiarlo a tutti i membri del nucleo o su **No** per modificarlo solo per questa persona. I numeri di telefono che non tocchi vengono salvati esattamente come erano, quindi modificare un altro campo non ne cambia mai il formato. La scheda mostra ogni numero in un unico stile: i numeri statunitensi come (555) 123-4567, gli altri con il prefisso internazionale seguito da uno spazio. Se la tua chiesa usa il formato telefonico **Locale (come digitato)** nelle [impostazioni regionali](../settings/church-settings.md#region-date-and-phone-format), i numeri vengono mostrati esattamente come memorizzati.

Il modulo ha anche un pulsante **Elimina** (per eliminare la persona) e una sezione **Gestione dati**, visibile solo ai **Domain Admins**, per esportare o anonimizzare i dati della persona (vedi [Sicurezza dei dati](../settings/data-security.md#using-the-data-management-tools)).

Il lato sinistro della scheda mostra la foto della persona, nome, età, genere, stato civile, campus, stato di membro, recapiti, eventuali valori dei [campi personalizzati](../settings/custom-fields.md) e il suo nucleo familiare. Sotto il nome compaiono etichette che indicano se la persona **Ha accesso** (un account B1), è **Nascosta dall'elenco**, ha **Rifiutato i messaggi di testo**, ha i **Messaggi privati disattivati** oppure ha note per il cartellino. **Rifiutato i messaggi di testo** significa che la persona ha risposto STOP a uno dei messaggi di testo della chiesa; è diverso dal nasconderla dall'elenco, e solo la persona, rispondendo START, può annullarlo. Se l'ultima email inviata all'indirizzo attuale della persona è stata respinta, accanto alla sua email compare una piccola icona di avviso; passaci sopra con il mouse per leggere "L'ultima email inviata a questo indirizzo è stata respinta". (Lo vede solo il personale che può visualizzare o modificare le persone.) Nel nucleo familiare, i membri con stato **Inattivo** o **Deceduto** mostrano tale stato sotto la foto. Sopra il nucleo familiare, **Aggiunto** mostra la data di creazione della scheda (solo per le persone aggiunte dalla fine di ottobre 2026). Clicca sulla foto per cambiarla. Sotto il nucleo familiare trovi i pulsanti **Modifica**, **Email** e **Testo** (vedi sotto) e alcune altre azioni: **Flusso di lavoro** (aggiunge la persona a un [flusso di lavoro](../serving/workflows.md)), **Unisci** (vedi [Unire record duplicati](#merging-duplicate-records)), **Esporta** (un CSV con i dati della persona e le risposte ai moduli) e **Esporta dati** (una copia JSON di tutto ciò che B1 conserva su di lei). Vedi [Esportare la scheda di una persona](./exporting-data.md#exporting-one-persons-record) per entrambe le esportazioni. Se la persona appartiene a un nucleo familiare, una sezione **Ritiro** elenca le persone autorizzate a ritirare i bambini al [check-in](../attendance/checkin-safety.md#trusted-and-not-authorized-pickup-people).

Il resto della scheda mostra una sezione di riepilogo per ciascun tipo di informazione collegata:

- **Presenze** — Mostra in quali delle ultime settimane la persona è stata presente e le sue visite più recenti. Clicca su **Tutti gli anni** per l'intero storico delle visite, con campus, servizio, orario del servizio, gruppo e una colonna **Registrato** con l'orario del check-in al chiosco (indicato con un trattino per le visite registrate senza check-in al chiosco). Le visite da chiosco o da auto-check-in possono mostrare anche **Registrato da**, **Uscito** e **Ritirato da** (vedi [Dettagli del check-in](../attendance/recording-attendance.md#check-in-details)). Clicca su **Stampa** per stamparlo (la stampa riporta in alto al centro il logo e il nome della tua chiesa, sopra il nome della persona). Per le tendenze dell'intera chiesa anziché la storia di una sola persona, vedi [Monitorare le presenze](../attendance/tracking-attendance.md)
- **Donazioni** — Mostra le offerte di quest'anno, comprese quelle destinate a fondi non deducibili. Clicca su **Tutti gli anni** per lo [storico completo delle donazioni](../donations/person-giving.md), oppure su **Registra un'offerta** per registrarne una nuova. Il personale può anche donare per conto della persona e gestirne le donazioni ricorrenti e i metodi di pagamento da questa vista; vedi [Donazioni nella scheda di una persona](../donations/person-giving.md). Se la tua chiesa ha attivato la [Privacy delle donazioni](../settings/church-settings.md#giving-privacy), gli importi restano nascosti finché non clicchi su **Mostra donazioni**
- **Gruppi** — Elenca le [appartenenze ai gruppi](../groups/group-members.md) della persona (ogni nome apre [la pagina del gruppo](../groups/group-page.md)), con **Iscritto** e la data di iscrizione a ciascun gruppo, quando è registrata
- **Note** — Mostra le note recenti sulla persona (cura pastorale, follow-up, ecc.). Clicca su **Tutte le note** per leggerle e aggiungerne. Ogni nota mostra chi l'ha scritta e la data e l'ora della pubblicazione. Per formattare una nota, seleziona il testo nella casella e scegli **Grassetto**, **Corsivo**, **Elenco puntato** o **Elenco numerato** dal piccolo menu a comparsa (oppure premi **Ctrl+B** / **Ctrl+I**, **Cmd** su Mac); la nota mostra la formattazione una volta pubblicata. Eliminare una nota richiede prima una conferma, perché l'azione non può essere annullata. Per vedere le note recenti di tutte le persone insieme, usa la pagina [Note](./notes.md)
- **Problemi di consegna** — Elenca le email, i messaggi di testo e le notifiche dell'app non riusciti più recenti della persona, con la **Data**, il **Canale** (**Email**, **Email respinta**, **Segnalata come spam**, **Testo** oppure **Notifica dell'app**), l'**Indirizzo** a cui era destinato il messaggio e l'**Errore**. Il contenuto del messaggio non viene mai mostrato. La sezione compare solo al personale che può modificare le persone, e solo quando qualcosa non è riuscito. Vedi [Problemi di consegna](#delivery-problems) più sotto
- **Documenti** — File privati e link conservati nella scheda della persona, ad esempio un certificato di battesimo. Vedi [Documenti](#documents) più sotto
- **Moduli** — Elenca i moduli della persona e indica se ciascuno è stato inviato (vedi [Lavorare con i moduli](#working-with-forms) più sotto)
- **Richieste e iscrizioni** — Elenca le [richieste di eventi](../calendars/approvals.md) per sale e risorse della persona (con le sale o le risorse richieste e **In attesa**, **Approvata** o **Respinta**; se sei amministratore di Messaggistica, una richiesta respinta mostra anche il motivo indicato dal personale al momento del rifiuto, ad esempio *Respinta: la Sala del Banchetto è in fase di tinteggiatura*) e le sue [iscrizioni agli eventi](../calendars/paid-registrations.md) (con il numero di persone iscritte e **Iscritto**, **In attesa**, **In lista d'attesa** o **Annullato**), dalla più recente. Vengono mostrate le ultime cinque; clicca su **Tutte le richieste** per l'elenco completo. Vedi le richieste di eventi se puoi usare la pagina [Approvazioni](../calendars/approvals.md), e le iscrizioni se puoi visualizzarle; senza nessuna delle due la sezione è nascosta
- **Attività** — Le tre [attività](../serving/tasks.md) più recenti sulla persona, aperte e chiuse, incluse le schede del [flusso di lavoro](../serving/workflows.md). Ogni riga mostra la data di apertura, il titolo dell'attività (clicca per aprirla), a chi è assegnata, l'etichetta **Flusso di lavoro** per le schede di flusso di lavoro e **Aperta** o **Chiusa**. Quando ce ne sono di più, compare "mostra le ultime 3"; clicca su **Tutte le attività** per vedere ogni attività sulla persona. La sezione appare solo al personale con il permesso di visualizzazione delle Attività

Quando apri una di queste viste complete, clicca sul link **Torna a** con il nome della persona in alto per tornare alla scheda profilo.

## Aggiungere una persona a un flusso di lavoro

Il personale che può modificare le persone vede un link **Flusso di lavoro** sotto il nucleo familiare nella scheda di una persona. Cliccalo per aprire la finestra **Aggiungi al flusso di lavoro**, scegli un flusso dall'elenco **Flussi di lavoro** (vengono proposti solo i flussi attivi; quello integrato per la conferma degli incarichi è escluso) e clicca su **Aggiungi**. Viene creata una scheda per la persona nella bacheca di quel flusso, e la finestra lo conferma. Per aggiungere più persone in una volta, selezionale nella pagina Persone e usa **Azioni > Aggiungi al flusso di lavoro**; vedi [Modifica in blocco](./bulk-editing.md#add-to-workflow). I flussi di lavoro si configurano in **Servizio**; vedi [Flussi di lavoro](../serving/workflows.md).

## Unire record duplicati {#merging-duplicate-records}

Se la stessa persona ha due record, uniscili a partire da quello che vuoi conservare. (Per trovare i duplicati in tutto l'elenco, usa invece [Possibili duplicati](./searching-people.md#possible-duplicates) nella pagina Persone.)

1. Apri il record che vuoi **conservare** e clicca su **Unisci** sotto il nucleo familiare (serve il permesso di modificare le persone). Si apre un pannello **Trova persona da unire** sopra la scheda.
2. Scrivi il nome dell'altra persona e cerca, poi clicca su **unisci** accanto al record da rimuovere.
3. La finestra di unione chiede *Unire `<questa persona>` con `<l'altra persona>`?* Quando i due record non coincidono (email, telefono, indirizzo, data di nascita, foto, nucleo familiare e così via diversi), la finestra elenca il campo sotto *Risolvi i conflitti nei campi:* con entrambi i valori. Scegli il valore da conservare per ciascun conflitto; non puoi proseguire finché ogni conflitto non ha una scelta.
4. Clicca su **Conferma**. Il pulsante mostra **Unione in corso...** mentre lavora, poi B1 ti riporta alla pagina Persone.

Tutto ciò che appartiene al record rimosso passa su quello che conservi: i membri dell'altro nucleo entrano in questo nucleo, le appartenenze ai gruppi vengono aggiunte (un gruppo a cui erano iscritti entrambi i record viene mantenuto una sola volta), mentre presenze, donazioni, risposte ai moduli, note, documenti e valori dei [campi personalizzati](../settings/custom-fields.md) vengono tutti trasferiti, e il record rimosso viene eliminato. Non puoi unire via il tuo stesso record. Clicca su **Chiudi** nel pannello per annullare senza unire.

## Inviare un'email a una persona {#emailing-a-person}

Se la persona ha un indirizzo email registrato, compare un pulsante **Email** accanto a **Modifica**, sotto il nucleo familiare sulla sinistra della scheda.

1. Nella scheda della persona, clicca su **Email**.
2. Si apre una finestra **Email** intitolata con il nome della persona, che mostra **Destinatario** con il suo indirizzo.
3. Facoltativamente, scegli un modello salvato da **Carica modello (facoltativo)**.
4. Inserisci un **Oggetto** e scrivi il messaggio.
5. Clicca su **Invia email**.

Per scrivere il messaggio nel tuo programma di posta, clicca invece su **Apri nella mia app email**.

:::info
L'invio da B1 segue le stesse approvazioni e gli stessi limiti giornalieri dell'email di gruppo. Se la tua chiesa non è ancora stata approvata, la finestra ti chiede di richiedere una verifica; nel frattempo puoi comunque cliccare su **Apri nella mia app email**. Vedi [Attivare l'email di gruppo per la tua chiesa](../groups/group-members.md#turning-on-group-email-for-your-church). Gli utenti senza il permesso di modificare i membri dei gruppi passano direttamente alla propria app email quando cliccano su **Email**.
:::

## Inviare un messaggio di testo a una persona

Se la tua chiesa ha collegato un [fornitore di messaggi di testo](../settings/church-settings.md#texting), hai il permesso di inviare messaggi e la persona ha un numero di cellulare, accanto a **Email** compare un pulsante **Testo**. Clicca su di esso, scrivi il tuo **Messaggio** e clicca su **Invia**. La finestra mostra il numero a cui arriverà il messaggio. Vedi [Inviare messaggi di testo ai membri dei gruppi](../groups/group-members.md#texting-group-members) per il funzionamento dei messaggi di testo.

### Promemoria via messaggio di testo {#text-reminders}

I promemoria per attività, eventi e servizi vengono inviati via messaggio di testo solo alle persone che hanno attivato i messaggi di testo. Con lo stesso fornitore di messaggi, lo stesso permesso e lo stesso numero di cellulare, la scheda della persona mostra **Promemoria via testo** sotto il suo numero di cellulare, con **Attivo** o **Disattivo**. Clicca su **Attiva** per iniziare a inviare i promemoria via messaggio di testo, oppure su **Disattiva** per interromperli. È lo stesso interruttore di **Messaggi di testo** nelle [Preferenze di notifica](../../b1-church/getting-started/notification-preferences.md) della persona, quindi possono modificarlo sia tu sia lei. Chi ha risposto STOP ai messaggi della tua chiesa non riceve comunque promemoria via messaggio di testo, anche con **Promemoria via testo** attivo; nella sua scheda compare **Rifiutato i messaggi di testo** finché non risponde START.

## Problemi di consegna {#delivery-problems}

Quando un'email, un messaggio di testo o una notifica dell'app verso una persona non riesce, B1 lo registra. Il personale autorizzato a modificare le persone vede nella scheda della persona una sezione **Problemi di consegna** che elenca i 25 errori più recenti, dal più recente. Usala per individuare un indirizzo email scritto male, un numero che non può ricevere messaggi di testo o un indirizzo respinto, poi correggi i recapiti con **Modifica**. Le notifiche dell'app non mostrano un indirizzo, perché è solo un codice del dispositivo.

La sezione è nascosta quando nulla è fallito.

## Documenti {#documents}

La sezione **Documenti** nella scheda di una persona contiene file privati e link riservati a quella persona, come un certificato di battesimo, un attestato del corso di appartenenza o un link a una verifica dei precedenti penali. Il personale autorizzato a visualizzare le persone può vedere l'elenco e scaricare i file. Caricare, aggiungere link ed eliminare richiedono il permesso di modificare le persone.

**Per caricare un file:**

1. Nella scheda della persona, trova **Documenti** e clicca su **Carica**.
2. Scegli il file e clicca su **Carica**.

**Per aggiungere un link:**

1. Clicca su **Aggiungi link**.
2. Inserisci un **Nome** e l'**Indirizzo web** (deve iniziare con `http://` o `https://`).
3. Clicca su **Aggiungi link**.

Ogni file mostra il suo **Nome**, la **Dimensione** e la data di **Aggiunto**, con un'azione **Scarica**; i link mostrano **Apri**. Clicca su **Elimina** per rimuovere un file o un link (ti verrà chiesta una conferma, e l'azione non può essere annullata). Una riga sotto l'elenco indica quanto del limite di 100 MB per persona è stato utilizzato.

:::info
I documenti delle persone sono privati. Vengono sempre salvati nello spazio di archiviazione di ChurchApps, anche se la tua chiesa usa un proprio fornitore di [archiviazione file](../settings/church-settings.md), e ogni download usa un link che scade dopo pochi minuti. I documenti e i link di una persona sono inclusi quando esporti i suoi dati da **Gestione dati**.
:::

## Lavorare con i moduli {#working-with-forms}

Puoi compilare moduli personalizzati direttamente dalla scheda di una persona. Sono moduli definiti dall'utente, che puoi creare seguendo la guida [Creare moduli](../forms/creating-forms.md).

1. Nella scheda della persona, trova la sezione **Moduli**. Elenca ogni modulo con l'indicazione se è stato **Inviato** o **Non inviato**.
2. Clicca sul nome di un modulo per aprirlo (oppure clicca su **Tutti i moduli** per vedere l'elenco completo).
3. Clicca sull'**icona di modifica** (matita) del modulo, compila i dettagli e clicca su **Salva**.

Una volta inviato un modulo, clicca sull'**icona di stampa** accanto ad esso per stampare le risposte compilate da quella persona. Quando la persona ha un unico invio di un modulo, il modulo mostra **Inviato** con la data sopra le risposte.

Se un invio è finito alla persona sbagliata, clicca sull'icona **Cambia persona** (due frecce) accanto ad esso per spostarlo a un'altra persona o scollegarlo. Vedi [Cambiare la persona di un invio](../forms/managing-submissions.md#changing-the-person-on-a-submission).

:::info
I moduli collegati alla scheda di una persona usano il tipo di modulo **Persone**. Se ti serve un modulo autonomo (come un'iscrizione a un evento), vedi l'opzione [Modulo autonomo](../forms/creating-forms.md) nella guida ai moduli.
:::

:::tip
Se ti servono solo una o due informazioni aggiuntive sulle persone, come una data, un numero o una risposta sì/no, usa invece i [Campi personalizzati](../settings/custom-fields.md) anziché un modulo. Sono più veloci da compilare e sono ricercabili direttamente nella Ricerca avanzata.
:::

## Gestire i nuclei familiari {#managing-households}

I nuclei familiari ti permettono di collegare tra loro i membri di una famiglia. Questo è particolarmente utile per il [check-in](../attendance/check-in.md), dove un genitore può registrare tutti i figli in una sola volta.

1. Nella scheda di una persona, clicca su **Modifica** accanto all'intestazione **Nucleo familiare** sulla sinistra.
2. Si apre l'editor del nucleo familiare. Seleziona il **ruolo nel nucleo** della persona attuale (ad esempio Capofamiglia, Coniuge, Figlio, Altro).
3. Clicca sull'icona **Aggiungi** per aggiungere un altro membro del nucleo.
4. In **Aggiungi membro del nucleo**, scrivi il nome della persona nella casella di ricerca e premi **Invio** oppure clicca sull'icona di ricerca. (Prima di scrivere, viene mostrato un breve elenco di **Persone recenti**: le persone che hai scelto più di recente in qualsiasi ricerca, seguite dalle persone più recenti in B1.)
5. Quando la persona compare nei risultati, clicca sul suo nome o sull'icona di aggiunta accanto ad essa. La ricerca resta aperta con gli stessi risultati, così puoi aggiungere più familiari da un'unica ricerca sul cognome. Le persone già presenti nel nucleo non compaiono tra i risultati.
6. Scegli il ruolo nel nucleo di ogni nuovo membro e clicca su **Salva** per completare la configurazione del nucleo. Non si salva nulla finché non clicchi su **Salva**.

Se la persona non è ancora in B1, clicca invece su **Aggiungi nuova persona** sotto la ricerca. Oltre a nome, titolo, email e cellulare, la finestra chiede il loro **Ruolo nel nucleo** (Capofamiglia, Coniuge, Figlio o Altro). La nuova persona viene creata e inserita in questo nucleo con quel ruolo; clicca su **Salva** per terminare.

:::info Cosa controllano i ruoli familiari
Chi ha il ruolo **Capofamiglia** o **Coniuge** può agire per i membri della famiglia con il ruolo **Figlio** nell'app B1: rispondere alle loro [richieste di servizio](../../b1-church/plans/viewing-plans.md#your-childs-schedule), impostare le loro date di indisponibilità e vedere le loro attività. Ricevono anche le richieste di servizio e i promemoria del figlio. Questo termina quando la data di nascita del figlio indica che ha 18 anni e non si applica mai a un capofamiglia o a un coniuge la cui data di nascita indica che ha meno di 18 anni. Controlla i ruoli se un genitore non riesce a vedere il proprio figlio, o se qualcuno non dovrebbe avere questo accesso.
:::
