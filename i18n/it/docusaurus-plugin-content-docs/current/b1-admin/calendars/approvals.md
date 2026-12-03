---
title: "Approvazioni del calendario"
description: "Esamina le richieste di prenotazione di sale e risorse in attesa in B1 Admin, controlla i conflitti, approva o rifiuta le richieste e consulta le decisioni passate nella Cronologia."
---

# Approvazioni del calendario

<div class="article-intro">

La pagina Approvazioni è dove gli amministratori esaminano e gestiscono le richieste di prenotazione di sale e risorse in attesa, oltre agli eventi del calendario che richiedono un'approvazione prima di essere pubblicati.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Configura sale o risorse con un **Gruppo di approvazione** in [Sale e risorse](./rooms-resources.md)
- Ti serve il permesso **Modifica contenuti**, oppure **Risolvi conflitti e approvazioni del calendario** (entrambi nella sezione **Contenuti** di [Ruoli e permessi](../settings/roles-permissions.md)). Senza **Modifica contenuti**, il menu **Calendari** non viene mostrato: apri invece Approvazioni dal collegamento alle approvazioni in attesa nella **Dashboard** o dall'email di approvazione.

</div>

## Aprire le Approvazioni {#opening-approvals}

In B1 Admin, apri il [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra), espandi **Calendari** e fai clic su **Approvazioni**. Qui sono elencate le richieste di prenotazione e gli eventi in attesa di revisione. Usa i pulsanti **In attesa** e **Cronologia** in alto per passare dalle richieste che necessitano ancora di una decisione a quelle già decise.

## Richieste di prenotazione {#booking-requests}

Quando qualcuno prenota una sala o una risorsa che ha un **Gruppo di approvazione** e non ne fa parte, la richiesta compare nella sezione **Richieste di sale e risorse**. (Le prenotazioni fatte dai membri del Gruppo di approvazione vengono approvate automaticamente.) I membri del Gruppo di approvazione ricevono anche un'email di riepilogo con le nuove richieste in attesa per il loro gruppo e un collegamento a questa pagina; i riepiloghi partono circa ogni mezz'ora, quindi una sola email può riguardare più richieste. Ogni riga mostra:

- Il nome e la data/ora dell'evento
- La sala o la risorsa richiesta (con la quantità per le risorse con più unità)
- **Richiesto da**, la persona che l'ha chiesta, con collegamento alla sua scheda
- Un badge di stato che indica se la richiesta ha dei conflitti

### Indicatori di conflitto {#conflict-indicators}

Se una richiesta si sovrappone a un'altra prenotazione o a un blocco per la stessa sala o risorsa, il suo stato mostra un badge **Conflitti**; passaci sopra con il mouse per vedere i dettagli. Le richieste senza sovrapposizioni mostrano **Nessun conflitto**. Esamina con attenzione le richieste in conflitto prima di approvarne una.

### Approvare o rifiutare {#approving-or-rejecting}

Passa con il mouse su una richiesta di prenotazione e fai clic su **Approva** o **Rifiuta**. Chi ha fatto la richiesta viene informato della decisione (vedi [Rifiutare con un motivo](#rejecting-with-a-reason)), e un messaggio "Prenotazione approvata." o "Prenotazione rifiutata." lo conferma. Le prenotazioni approvate bloccano quella sala o risorsa per l'evento; quelle rifiutate liberano lo spazio per altri.

Ogni richiesta di prenotazione ha anche **Modifica**, che apre l'evento a cui appartiene la prenotazione, e **Elimina**, che rimuove solo quella richiesta di sala o risorsa dopo conferma (l'evento resta). Elimina richiede il permesso **Modifica contenuti**. Entrambi sono disponibili anche in **Cronologia**.

Quando fai clic su **Approva**, si apre la finestra **Approva prenotazione**, così puoi pubblicare l'evento nello stesso passaggio:

1. Seleziona **Pubblica nel calendario pubblico** per rendere pubblico l'evento nel calendario del suo gruppo. Lascialo deselezionato per approvare la prenotazione senza modificare la visibilità dell'evento.
2. Una volta selezionato **Pubblica nel calendario pubblico**, puoi facoltativamente scegliere un calendario curato da **Aggiungi anche al calendario** per aggiungere l'evento anche a uno dei tuoi [calendari curati](./curated-calendar.md). Lascialo su **Nessuno** per saltare questo passaggio. (Questa casella compare solo se hai il permesso **Modifica contenuti**; **Risolvi conflitti e approvazioni del calendario** da solo può pubblicare ma non aggiungere a un calendario curato.)
3. Fai clic su **Approva**.

## Rifiutare con un motivo {#rejecting-with-a-reason}

Fare clic su **Rifiuta** su una richiesta di prenotazione o di evento apre la finestra **Rifiuta richiesta**, che chiede "Sei sicuro di voler rifiutare questa richiesta?" e offre una casella **Motivo (facoltativo)** (fino a 500 caratteri).

1. Scrivi il motivo se vuoi che chi ha fatto la richiesta sappia perché, ad esempio "La sala viene ripavimentata quella settimana; prova la cappella." Lascialo vuoto per inviare solo la decisione.
2. Fai clic su **Rifiuta**.

Chi ha fatto la richiesta riceve una notifica nell'app B1. Senza motivo il testo è, ad esempio, *La tua richiesta per Sala del ritrovo per "Youth Lock-In" è stata rifiutata.*; con un motivo, il testo che hai scritto segue la decisione dopo i due punti. Le approvazioni inviano la stessa notifica con *approvata*. La notifica rimanda alla pagina **Le mie richieste** del membro.

## Eventi in attesa {#pending-events}

Gli eventi richiesti dai membri (ad esempio da **Richiedi un evento** nell'app B1) compaiono nella sezione **Richieste di eventi** con la loro data, la **Descrizione** e **Richiesto da**. Fai clic su **Approva** per pubblicare l'evento: la sua **Visibilità** viene impostata su **Pubblico** così compare nel calendario del suo gruppo. Fai clic su **Rifiuta** per respingerlo; l'evento viene conservato ma impostato su **Privato**, e il membro viene avvisato, con il tuo motivo se lo indichi (vedi [Rifiutare con un motivo](#rejecting-with-a-reason)). Fai clic su **Modifica** per correggere i dettagli della richiesta prima di decidere, oppure su **Elimina** per rimuoverla del tutto (dopo conferma).

Quando un membro invia una richiesta, le persone che possono approvarla ricevono in B1 una notifica, ad esempio *Donald Clark ha richiesto un evento: "Youth Retreat"*, che apre questa pagina. Sono le persone con il permesso **Modifica contenuti** o **Risolvi conflitti e approvazioni del calendario** (o gli Amministratori di dominio, se nessun altro ha questi permessi), escluso il membro che ha fatto la richiesta.

Le richieste dei membri non appartengono a un gruppo, quindi l'editor mostra **(nessun gruppo)** in **Gruppo**. Puoi salvare le modifiche senza scegliere un gruppo, oppure sceglierne uno se l'evento appartiene a un ministero. I membri possono anche inserire una **Posizione** facoltativa per gli eventi fuori dall'edificio della chiesa, che compare nel campo **Posizione** dell'editor.

:::tip
Imposta un Gruppo di approvazione su una sala in [Sale e risorse](./rooms-resources.md) per richiedere un'approvazione per quella sala. I gruppi che vi hanno accesso potranno quindi richiedere la sala quando creano eventi, e tali richieste confluiranno in questa pagina.
:::

## Discutere una richiesta con chi l'ha fatta {#discussing-a-request}

Per fare una domanda o discutere i dettagli prima di decidere, fai clic su **Discuti** su una richiesta di evento (in **In attesa** o **Cronologia**). La finestra **Discuti richiesta** mostra il titolo dell'evento e chi l'ha richiesto, e contiene una conversazione di messaggi tra lo staff del calendario e quel membro. Scrivi il messaggio e invialo. Il membro vede la conversazione in **Le mie richieste** nell'app B1 e riceve una notifica quando rispondi. Quando una richiesta ha dei messaggi, il suo link mostra quanti sono, ad esempio **Discuti (3)**.

- Solo chi ha fatto la richiesta e lo staff con il permesso **Modifica contenuti** o **Risolvi conflitti e approvazioni del calendario** possono leggere o scrivere nella conversazione. È separata dalle note dello staff sull'evento, quindi al membro non vengono mai mostrate.
- Quando il membro risponde, vengono avvisati lo staff che ha scritto nella conversazione e chi ha approvato o rifiutato la richiesta. La notifica apre questa pagina con la conversazione di quella richiesta già aperta.
- Discutere una richiesta non la approva né la rifiuta. Usa **Approva** e **Rifiuta** quando sei pronto.

## Scrivere le proprie istruzioni per le richieste {#request-instructions}

In cima alla pagina **Richiedi un evento** dell'app B1 compare, per impostazione predefinita, la frase "Lo staff approva ogni sala e ogni elemento." Puoi sostituire quella riga con le tue linee guida per le prenotazioni, i tempi di preavviso o le condizioni.

1. Nel [menu Jump](../introduction.md#getting-around-with-the-jump-menu), espandi **Mobile** e fai clic su **Portale membri** (la pagina **Impostazioni portale**). Ti serve il permesso **Modifica impostazioni della chiesa**.
2. Sotto **Pagina di richiesta evento**, scrivi il testo nella casella **Istruzioni per la richiesta di evento** (fino a 1.000 caratteri). Gli a capo vengono mantenuti.
3. Fai clic su **Salva** in fondo alla pagina.

I membri vedono il tuo testo in cima alla pagina la prossima volta che la aprono. Svuota la casella e salva per tornare alla riga predefinita. Consulta [Richiedere eventi e sale](../../b1-church/events/requesting-events.md) per vedere cosa vedono i membri.

## Cambiare la persona a cui è intestata una richiesta {#changing-who-a-request-is-for}

Se hai inserito una richiesta per conto di un membro, ad esempio quando ha chiamato l'ufficio, la richiesta è elencata a tuo nome. Fai clic sull'icona di scambio accanto al nome sotto **Richiesto da** (in entrambe le sezioni, in **In attesa** o **Cronologia**), cerca il membro e fai clic su **Sposta a questa persona**. Viene spostata l'intera richiesta: la richiesta di evento e ogni prenotazione di sale e risorse associata. Il membro riceve quindi la notifica di approvazione o rifiuto, vede la richiesta in **Le mie richieste** nell'app B1 e compare nella sezione delle richieste della sua scheda persona. Spostare una richiesta non modifica se è approvata o meno.

## Cronologia {#history}

Le richieste approvate e rifiutate restano nella pagina. Fai clic su **Cronologia** in cima alle Approvazioni per vederle; fai clic su **In attesa** per tornare alle richieste aperte.

- **Richieste di sale e risorse** elenca ogni prenotazione decisa con l'evento, la sala o la risorsa, **Richiesto da**, un badge **Approvata** o **Rifiutata** e **Deciso**, che indica chi ha preso la decisione e in quale data. Le richieste decise più di recente sono elencate per prime.
- **Richieste di eventi** elenca ogni evento deciso con la sua descrizione, **Richiesto da**, un badge **Approvata** o **Rifiutata** e **Deciso**, che indica chi ha preso la decisione e in quale data. Le richieste di evento più vecchie, decise prima che B1 iniziasse a registrarlo, mostrano invece un trattino.

Puoi cambiare idea dalla Cronologia: una richiesta approvata ha l'azione **Rifiuta**, mentre una rifiutata ha l'azione **Approva**. Rifiutare una richiesta di evento che avevi approvato la toglie dal calendario pubblico. Le richieste di evento possono anche essere modificate o eliminate da qui.

Fai clic su un nome sotto **Richiesto da** per aprire la scheda di quella persona.

## Articoli correlati {#related-articles}

- [Sale, risorse e programmazione](./rooms-resources.md) — configura sale e risorse prenotabili
- [Creare calendari](./creating-calendars.md) — gestisci calendari ed eventi
- [Richiedere eventi e sale](../../b1-church/events/requesting-events.md) — come i membri inviano le richieste
