---
title: "Revisione del tuo nucleo familiare"
description: "Rivedi il tuo nucleo familiare in B1 Checkin dopo aver scelto una persona, poi assegna i gruppi per ogni orario del culto e segna ospiti o volontari prima di registrare il check-in."
---

# Revisione del tuo nucleo familiare

<div class="article-intro">

Dopo aver selezionato una persona dai risultati di ricerca, l'app carica l'intero nucleo familiare e lo mostra nella schermata di revisione del nucleo. È il centro del processo di check-in, dove puoi vedere tutti i membri della famiglia e gestire le loro assegnazioni ai gruppi prima di registrare il check-in.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- [Seleziona un culto](./selecting-service.md) dalla schermata dei culti
- [Cerca un membro](./looking-up-members.md) e selezionalo dai risultati di ricerca

</div>

## Annuncio del check-in {#check-in-announcement}

Se la tua chiesa ha impostato un annuncio per il check-in, prima della schermata del nucleo familiare compare una finestra **Annuncio**. Leggi il messaggio e tocca **OK** per continuare. Ogni famiglia lo vede una volta; non ricompare quando torni a questa schermata dopo aver aggiunto un ospite o cambiato stanza. Lo staff della chiesa imposta il messaggio in B1 Admin; vedi [Annuncio del check-in](../../b1-admin/attendance/check-in.md#check-in-announcement).

## Visualizzare i membri del nucleo familiare {#viewing-household-members}

La schermata è intitolata **Chi si registra?** con un indicatore dei passaggi **Trova / Seleziona / Fine** sopra di essa; tu sei nel passaggio **Seleziona**. Ogni membro del nucleo familiare compare come una scheda. I membri con stato di membership **Deceduto** non sono nell'elenco; i membri inattivi compaiono comunque, perché potrebbero tornare. Ogni scheda contiene:

- La sua **foto** (oppure un'icona segnaposto se non c'è una foto registrata)
- Il suo **nome visualizzato**
- Un **riepilogo delle assegnazioni ai gruppi attuali** (mostrato come piccole etichette sotto il nome quando la scheda è chiusa)
- Un badge **Già registrato** se si è già registrato per questo culto oggi
- Un **badge di avviso** giallo con le sue **note del cartellino** (allergie o altri avvisi), quando ce ne sono di registrate
- Un'**icona a matita** nelle [postazioni di check-in assistito](../getting-started/admin-settings.md#self-service-and-manned-stations) per [modificare la scheda della persona](#editing-a-profile-manned-stations)
- Una **freccia di espansione/chiusura** sul lato destro

Una scheda ottiene una barra colorata sul bordo sinistro una volta che alla persona è stato selezionato almeno un gruppo. Se il nucleo familiare viene caricato senza membri, la schermata mostra **Nessun membro del nucleo familiare trovato**.

## Espandere un membro {#expanding-a-member}

Tocca la scheda di un membro per espanderla. Se la persona ha note del cartellino, vengono ripetute in un avviso giallo in cima alla scheda espansa. Sotto compare una riga per ogni **orario del culto** all'interno del culto selezionato, dal più presto al più tardi. Gli orari del culto sono ordinati in base al giorno e all'ora di inizio programmati, quando ne è impostato uno; altrimenti in base all'ora presente nel loro nome (così "9:00 AM" viene prima di "10:30 AM"). Gli orari del culto senza un'ora nel nome compaiono per ultimi, in ordine alfabetico. Ogni riga mostra:

- Il **nome dell'orario del culto** (ad esempio "9:00 AM" o "11:00 AM")
- I **gruppi offerti** a quell'orario del culto, elencati sotto il nome (ad esempio "Nursery, Preschool, Classe biblica per adulti"), così puoi vedere quali classi sono disponibili prima di scegliere
- Un **pulsante** che mostra il gruppo attualmente assegnato, oppure "Seleziona gruppo" se non è stato ancora assegnato alcun gruppo

Se un orario del culto ha un [programma di check-in](../../b1-admin/attendance/setup.md#setting-a-check-in-schedule) e in questo momento la sua finestra è chiusa, la riga mostra **Chiuso** al posto del pulsante -- con l'orario della prossima apertura quando c'è, ad esempio **Chiuso · apre dom 9:30 AM**. Se la persona è già registrata a quell'orario del culto, la riga mostra invece il suo gruppo con un segno di spunta (ad esempio **Sala bambini 1 · Registrato**), così puoi vedere dove si trova anche se la finestra è già chiusa.

Tocca il pulsante del gruppo per andare alla [schermata di selezione del gruppo](./group-assignment.md), dove puoi scegliere o cambiare il gruppo di quella persona per quell'orario del culto.

La scheda espansa mostra anche le etichette **Membro**, **Ospite** e **Volontario**. Tocca una di esse per indicare come si sta registrando questa persona. Membro è l'impostazione predefinita, tranne che chi si è registrato come **Volontario** la volta precedente parte da **Volontario**, così i volontari abituali non devono cambiarla ogni settimana. Un ospite appena aggiunto parte da **Ospite**. Il tipo è importante per le sale dei bambini: i volontari contano nel rapporto volontari-bambini della sala, e gli ospiti contano rispetto all'eventuale capienza per ospiti impostata dalla tua chiesa.

Tocca di nuovo la scheda del membro per chiuderla.

## Modificare un profilo (postazioni di check-in assistito) {#editing-a-profile-manned-stations}

In una postazione in [modalità Check-in assistito](../getting-started/admin-settings.md#self-service-and-manned-stations), ogni scheda membro ha un'**icona a matita** (tranne su una [postazione registrata](../getting-started/admin-settings.md#registering-a-managed-station), che non può modificare i profili). Un volontario può toccarla per correggere una scheda sul momento senza aprire B1 Admin:

1. Tocca la **matita** sulla scheda del membro. La finestra **Modifica profilo** carica i dati attuali della persona.
2. Cambia uno qualsiasi tra **Nome**, **Cognome**, **Data di nascita** (inserita come `YYYY-MM-DD`), **Telefono cellulare**, **Email** o **Note del cartellino**. Una data di nascita che non è un giorno reale, o che è nel futuro, mostra **Enter a real date as YYYY-MM-DD.** e non viene salvata.
3. Tocca **Salva**. **Salva** resta disattivato finché entrambi i nomi non sono compilati. Tocca **Annulla** per chiudere senza salvare.

Vengono modificati solo questi campi; tutto il resto della scheda della persona resta invariato. Una data di nascita corretta influisce subito sulla [guida alle età](./group-assignment.md#age-and-grade-guidance) e sull'età stampata, e le note del cartellino vengono stampate sulle etichette. Se la scheda non può essere caricata o salvata, la finestra mostra **Impossibile caricare questa persona. Riprova.** oppure **Impossibile salvare. Riprova.**

:::tip
Le Note del cartellino sono il posto per allergie e avvisi medici. Compaiono come badge di avviso nella schermata del nucleo familiare e vengono stampate sul cartellino con il nome del bambino e sul tagliando di ritiro.
:::

:::tip
Non è necessario assegnare ogni membro della famiglia a un gruppo. Gli adulti che partecipano al culto principale possono restare senza assegnazione di gruppo. Assegna gruppi solo ai membri che devono registrarsi a una classe o a un programma specifico.
:::

## Navigare da questa schermata {#navigating-from-this-screen}

Dalla schermata di revisione del nucleo familiare hai tre opzioni:

- **Espandi un membro** e tocca il pulsante di un orario del culto per [assegnare o cambiare un gruppo](./group-assignment.md).
- **Tocca Aggiungi un ospite** sotto l'elenco dei membri per [aggiungere un ospite](./adding-guests.md) al tuo nucleo familiare.
- **Tocca Check-in** in fondo alla schermata per [completare il check-in](./completing-checkin.md) per tutti i membri del nucleo. Il pulsante mostra quante persone sono selezionate -- ad esempio **Check-in -- 3** -- e resta disattivato con il suggerimento **Scegli un gruppo per almeno una persona** finché qualcuno non ha un gruppo.

Tocca la **freccia indietro** accanto al titolo per tornare alla schermata di ricerca e ricominciare con un'altra famiglia.

:::info
Le assegnazioni ai gruppi di un check-in precedente per lo stesso culto vengono caricate automaticamente. Se i tuoi figli frequentano gli stessi gruppi ogni settimana, potresti non dover cambiare nulla -- basta rivedere e registrare il check-in.
:::

## Prossimi passi {#next-steps}

- [Assegna i gruppi](./group-assignment.md) ai membri della famiglia che devono registrarsi a una classe o a un programma specifico.
- [Aggiungi un ospite](./adding-guests.md) se qualcuno è in visita con la tua famiglia.
- [Completa il check-in](./completing-checkin.md) quando le assegnazioni di tutti sono corrette.
