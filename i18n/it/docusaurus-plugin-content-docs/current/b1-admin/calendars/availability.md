---
title: "Calendario della disponibilità"
description: "Configura sale e attrezzature prenotabili in B1 Admin, poi prenotale nel calendario, aggiungi i margini di allestimento e smontaggio e gestisci prenotazioni ricorrenti o che richiedono approvazione."
---

# Calendario della disponibilità

<div class="article-intro">

Il Calendario della disponibilità ti offre una visione d'insieme di tutte le prenotazioni di sale e risorse della tua chiesa. Da qui puoi vedere cosa è programmato, individuare i conflitti prima che si verifichino e prenotare direttamente una sala o una risorsa per qualsiasi evento.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Configura almeno una [sala o risorsa](./rooms-resources.md) nella sezione Sale e risorse
- Ti serve il permesso **Modifica contenuti**

</div>

## Aprire il Calendario della disponibilità {#opening-the-availability-calendar}

In B1 Admin, apri il [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra), espandi **Calendari** e fai clic su **Disponibilità**.

## Leggere il calendario {#reading-the-calendar}

Per impostazione predefinita il calendario mostra il mese corrente. Usa **Oggi**, **Indietro** e **Avanti** in alto per spostarti, e **Mese**, **Settimana**, **Giorno** o **Agenda** per cambiare la vista.

Ogni prenotazione è colorata in base al suo stato:

| Colore | Significato |
|-------|---------|
| Verde | Approvata |
| Arancione | In attesa di approvazione |
| Grigio | Bloccata (non disponibile), mostrata come *Bloccato: motivo* |

Ogni prenotazione riporta il titolo dell'evento seguito dalle sale e dalle risorse che utilizza, ad esempio *Serata giovani — Sala comunitaria — Proiettore*. Il blocco disegnato nel calendario include eventuali minuti di allestimento e smontaggio oppure una finestra di prenotazione personalizzata, quindi può essere più lungo dell'evento stesso. Passa con il mouse su una prenotazione per vedere il testo completo. Fai clic su una prenotazione per aprire il suo evento nell'editor (i blocchi non sono cliccabili; modificali nella sezione [Blocchi](./rooms-resources.md#blockouts)). Il calendario mostra le prenotazioni da un mese fa fino a un anno in avanti.

## Filtrare per sala o risorsa {#filtering-by-room-or-resource}

Usa il menu a tendina **Sala / Risorsa** in alto a sinistra per restringere il calendario a una singola sala o risorsa. Anche i blocchi relativi ad altre sale e risorse vengono nascosti, mentre restano quelli che si applicano a **Tutte le sale e risorse**. Seleziona **Tutte le sale e risorse** per tornare alla vista completa.

Il filtro influisce anche sul pulsante **Prenota**: con una sala o una risorsa selezionata, **Prenota** apre la finestra **Nuovo evento** con quella sala o risorsa già spuntata.

## Esportare le prenotazioni in un foglio di calcolo {#exporting-bookings}

Fai clic su **Esporta** in cima alla pagina per scaricare un file CSV delle prenotazioni nella vista corrente, ad esempio per il team delle strutture o il calendario del personale addetto alle pulizie.

1. Scegli la vista e le date che ti interessano con **Mese**, **Settimana**, **Giorno** o **Agenda** e **Indietro** / **Avanti**.
2. Facoltativamente, scegli una sala o una risorsa in **Sala / Risorsa**.
3. Fai clic su **Esporta**.

Il file contiene una riga per ogni prenotazione in ciascuna data della vista, ordinate per orario di inizio, con queste colonne: **Evento**, **Sala / Risorsa**, **Quantità** (per le risorse), **Inizio** e **Fine** (gli orari dell'evento), **Allestimento (min)** e **Smontaggio (min)**, **Stato** (**Approvata** o **In attesa**) e **Richiesta da**. Una prenotazione con una finestra di prenotazione personalizzata lascia vuote le colonne di allestimento e smontaggio. Le prenotazioni ricorrenti ricevono una riga per ogni data. I blocchi non sono inclusi. Il pulsante **Esporta** compare solo quando nella vista è presente almeno una prenotazione.

## Prenotare una sala o una risorsa {#booking-a-room-or-resource}

1. Fai clic sul pulsante **Prenota** in cima alla pagina.
2. Si apre la finestra **Nuovo evento** -- lo stesso editor usato nel calendario (vedi [Aggiungere e modificare eventi](./creating-calendars.md#adding-and-editing-events)). Compila i dettagli dell'evento:
   - **Gruppo** *(obbligatorio)* — il gruppo a cui appartiene l'evento. Se hai dei [modelli](./rooms-resources.md#event-templates), puoi anche scegliere un **Modello** per compilare il resto.
   - **Titolo** *(obbligatorio)*
   - **Inizio** e **Fine** con data e ora *(obbligatori; la Fine deve essere successiva all'Inizio)*
   - **Visibilità** — Pubblico o Privato
   - **Sale** — seleziona una o più sale da riservare; ciascuna mostra i suoi posti e la sua descrizione
   - **Risorse** — seleziona una o più risorse da riservare. Per una risorsa di cui possiedi più unità compare una casella **Quantità** (ad esempio *3 disponibili*) per prenotarne più di una
3. Una volta selezionata una sala o una risorsa, puoi impostare **Allestimento (min prima)** e **Smontaggio (min dopo)**. Questi margini estendono la prenotazione in entrambe le direzioni, così lo spazio è riservato per l'allestimento e la pulizia, anche se gli orari di inizio e fine dell'evento restano gli stessi.
4. Per ripetere la prenotazione, imposta prima l'**Inizio**, poi seleziona **Si ripete** e configura la ricorrenza:
   - **Intervallo** -- ogni quanto si ripete (ad esempio 2 con **Settimana** per ogni 2 settimane).
   - **Frequenza** -- **Giorno**, **Settimana** o **Mese**. La settimanale ti permette di scegliere uno o più giorni specifici della settimana; la mensile ti permette di scegliere **Mensile il giorno** *N* oppure uno schema relativo come **Mensile il** *secondo martedì*.
   - **Termina** -- **Mai**, **Il** una specifica **Data di fine**, oppure **Dopo** un numero definito di **Occorrenze**.

   Consulta [Eventi ricorrenti](./creating-calendars.md#repeating-events) per i dettagli. Ogni data della serie viene controllata per eventuali conflitti.
5. Per specificare una finestra di prenotazione personalizzata (diversa dall'inizio/fine dell'evento), attiva **Finestra di prenotazione personalizzata** e inserisci **Riserva dal** e **Riserva fino al**. Questo sostituisce i minuti di allestimento e smontaggio. Usala quando una sala deve essere accessibile al di fuori dell'orario indicato per l'evento.
6. Fai clic su **Salva** per inviare la prenotazione.

:::info
Se la sala o la risorsa ha un **Gruppo di approvazione** configurato, la prenotazione comparirà come **In attesa** finché non viene approvata nella pagina Approvazioni -- a meno che tu non faccia parte di quel gruppo, nel qual caso viene approvata subito. Consulta [Approvazioni del calendario](./approvals.md) per il flusso di approvazione.
:::

:::tip
L'editor mostra un avviso prima del salvataggio se una sala o una risorsa è già prenotata o bloccata a quell'ora. Se vedi un avviso di conflitto, modifica gli orari o scegli un'altra sala.
:::

## Articoli correlati {#related-articles}

- [Sale, risorse e programmazione](./rooms-resources.md) — configura spazi e attrezzature prenotabili
- [Approvazioni del calendario](./approvals.md) — approva o rifiuta le richieste di prenotazione
- [Creare calendari](./creating-calendars.md) — gestisci i calendari degli eventi
