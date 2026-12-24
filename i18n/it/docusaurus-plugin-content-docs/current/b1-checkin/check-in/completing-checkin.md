---
title: "Completare il check-in"
description: "Completa il check-in al chiosco di una famiglia in B1 Checkin, includendo i limiti delle stanze, la stampa delle etichette, i codici di sicurezza per il ritiro e le operazioni successive dell'app."
---

# Completare il check-in

<div class="article-intro">

Dopo aver verificato il tuo nucleo familiare e aver effettuato eventuali assegnazioni ai gruppi necessarie, sei pronto a finalizzare il check-in. Questo è l'ultimo passaggio del flusso di lavoro del chiosco: l'app invia le presenze, stampa le etichette e si reimposta per la famiglia successiva.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- [Verifica il tuo nucleo familiare](./household-review.md) nella schermata di verifica del nucleo familiare
- [Assegna i gruppi](./group-assignment.md) a tutti i membri della famiglia che devono registrarsi per una specifica classe o programma
- Facoltativamente, [aggiungi eventuali ospiti](./adding-guests.md) che accompagnano la tua famiglia

</div>

## Come effettuare il check-in

1. Dalla **schermata di verifica del nucleo familiare**, tocca **Check In** in fondo alla schermata. Il pulsante mostra quante persone sono selezionate, ad esempio **Check In -- 3**.
2. L'app invia i dati di presenza al server e mostra **Conferma del check-in…** finché il server non lo conferma. Poi mostra la schermata **Fatto**: un segno di spunta verde, **Sei a posto!**, **Buon servizio.** e le foto e i nomi di tutti i registrati.

Non c'è altro da fare. La presenza della tua famiglia è stata registrata.

Se una delle persone selezionate ha già effettuato il check-in per questo servizio oggi, appare prima una finestra **Già registrato** che le indica per nome. Tocca **Registra di nuovo** per salvare le nuove scelte di gruppo, oppure **Annulla** per tornare alla schermata del nucleo familiare. Registrarsi di nuovo aggiorna il check-in che hanno già invece di aggiungerne un secondo.

Un bambino che è già stato ritirato torna con nessuna stanza selezionata. Se sta tornando, scegli una stanza per registrarlo di nuovo. Il check-in e il ritiro precedenti restano registrati.

## Stanze piene e rapporti con i volontari {#full-rooms-and-volunteer-ratios}

Se la tua chiesa ha configurato [limiti di sicurezza](../../b1-admin/attendance/checkin-safety.md) per le sue stanze, il server li verifica prima di salvare:

- Se una stanza selezionata è **piena o chiusa**, il check-in non viene completato e l'app indica la stanza, così puoi sceglierne un'altra.
- Se l'orario di servizio ha una [pianificazione del check-in](../../b1-admin/attendance/setup.md#setting-a-check-in-schedule) e la sua finestra di check-in non è aperta in questo momento, anche il check-in nelle stanze di quell'orario di servizio viene rifiutato. La schermata **Impossibile effettuare il check-in ora** elenca la stanza con il motivo "il check-in non è aperto in questo momento"; tocca **Cambia stanze** per scegliere un altro orario di servizio o un altro gruppo. (Gli orari di servizio già chiusi sono indicati come **Chiuso** nella [schermata del nucleo familiare](./household-review.md) e non possono essere selezionati, quindi di solito vedrai questo messaggio solo se una finestra si chiude durante un check-in.)
- Un nucleo familiare che ha effettuato il check-in per un orario di servizio precedente può tornare più tardi e aggiungere un orario di servizio aperto, anche dopo la chiusura della finestra precedente. I check-in già esistenti vengono mantenuti e non causano il rifiuto del nuovo check-in. Lo stesso vale per una stanza che lo staff ha chiuso dopo che il nucleo familiare ha effettuato il check-in: le persone già presenti in quella stanza oggi restano registrate, e vengono rifiutati solo i nuovi check-in verso di essa.
- Quando una famiglia effettua il check-in, l'app precompila le stanze usate la volta precedente. Una stanza che lo staff ha nel frattempo chiuso per il check-in, o un orario di servizio la cui finestra di check-in non è aperta in questo momento, viene esclusa da quelle scelte precompilate, quindi scegli un'altra stanza per quella persona se necessario.
- Se una stanza per bambini ha **pochi volontari** rispetto al rapporto previsto, ciò che succede dipende da come la tua chiesa ha configurato l'[applicazione del rapporto](../../b1-admin/attendance/checkin-safety.md#choosing-warn-vs-block). Con **Avvisa**, una finestra **Avviso rapporto volontari** indica quale stanza è sotto il rapporto; tocca **Check-in comunque** per procedere oppure **Cambia stanze** per tornare indietro. Con **Blocca**, la stanza compare nella schermata **Impossibile effettuare il check-in ora** come "serve un altro volontario".

Nulla viene registrato mentre un check-in è rifiutato, quindi puoi cambiare stanza e riprovare senza creare duplicati.

## Stampa delle etichette {#label-printing}

Se è configurata una stampante di rete, l'app stampa automaticamente le etichette una volta che il server ha confermato il check-in. La schermata di conferma mostra **Stampa dei tuoi cartellini in corso...** mentre lavora e **Cartellini stampati** quando le etichette sono state inviate alla stampante.

- Le **etichette con il nome** vengono stampate per ogni persona assegnata a un gruppo con l'impostazione **Stampa cartellino** attiva. Le etichette contengono il nome della persona, l'assegnazione al gruppo e le informazioni su allergie o note, se presenti.
- I **tagliandi per il ritiro dei genitori** vengono stampati quando una persona registrata appartiene a un gruppo con l'impostazione **Ritiro dei genitori** attiva. Le persone registrate come **Volontario** vengono escluse, quindi un addetto all'infanzia che presta servizio in una stanza con Ritiro dei genitori non riceve un tagliando. Il tagliando elenca i bambini, le loro assegnazioni ai gruppi e un **codice di sicurezza univoco di 4 caratteri**.

:::info
Lo stesso codice di sicurezza compare sia sull'etichetta con il nome del bambino sia sul tagliando per il ritiro del genitore. Al momento del ritiro, i volontari confrontano i codici per verificare che l'adulto giusto stia ritirando ciascun bambino.
:::

Il codice di sicurezza viene generato ex novo per ogni check-in e utilizza solo consonanti e cifre (le vocali sono escluse per evitare la formazione di parole inappropriate).

Se la tua chiesa progetta le proprie etichette con il nome nel [Creatore di etichette](../../b1-admin/attendance/labels.md), queste possono stampare anche l'**età**, la **classe** e la **data di nascita** del bambino, il suo **tipo di check-in** (Membro, Ospite o Volontario) e il nome e il numero di telefono dell'adulto che lo ha registrato.

:::warning
Se le etichette non vengono stampate, apri le Impostazioni amministratore toccando il **logo della chiesa** sette volte, quindi tocca **Cambia stampante** per verificare la connessione alla stampante. Consulta [Configurazione della stampante](../getting-started/printer-setup.md) per i passaggi di risoluzione dei problemi.
:::

## Traguardi di presenza

Il server tiene il conto di quante settimane consecutive ha frequentato il servizio ciascuna persona. Quando qualcuno raggiunge un multiplo di cinque -- 5, 10, 15 settimane e così via -- la schermata di conferma festeggia con coriandoli e un banner **Settimane di fila!**, e resta visibile un po' più a lungo, così la famiglia lo vede. Non c'è nulla da configurare: avviene automaticamente.

## Se qualcosa va storto {#if-something-goes-wrong}

**Il check-in non può essere confermato.** Se il chiosco perde la connessione o il server non risponde, mostra **Check-in non confermato** -- *Tieni i bambini con te. Chiedi allo staff di verificare le presenze prima di riprovare.* -- e nessuna etichetta viene stampata. Tocca **Torna alla ricerca** (il chiosco torna lì anche da solo). Il check-in potrebbe essere stato salvato oppure no, quindi cerca di nuovo la famiglia: chi è stato salvato mostra **Già registrato** nella schermata del nucleo familiare. Registra solo le persone che mancano. Vedi [Risoluzione dei problemi e funzionamento offline](../getting-started/troubleshooting.md).

**Le etichette non vengono stampate.** Se il check-in è stato salvato ma le etichette non possono essere inviate alla stampante, compare una finestra **Le etichette richiedono attenzione**: *Controlla la stampante prima di riprovare. Alcune etichette potrebbero essere state stampate. Riprovando viene inviato di nuovo l'intero set.* Tocca **Riprova la stampa** dopo aver sistemato la stampante, oppure **Continua senza stampare** per concludere senza etichette -- il check-in resta registrato in entrambi i casi. Segui la procedura della tua chiesa per etichette mancanti o duplicate; un volontario può [ristamparle](./checking-out.md#reprinting-labels) in seguito da una postazione Check-in assistito o Check-out. Quando il chiosco gira in un browser web, che non può stampare, la finestra dice che la stampa richiede una postazione nativa.

## Cosa succede dopo il check-in

- Se è configurata una stampante, l'app stampa tutte le etichette e poi torna automaticamente alla **schermata di ricerca**, pronta per la famiglia successiva.
- Se non è configurata alcuna stampante, l'app torna automaticamente anche in questo caso alla **schermata di ricerca**.

In entrambi i casi, la schermata di conferma resta visibile per almeno 6 secondi dal momento in cui appare (8 secondi quando celebra il traguardo di presenza di una persona), così le famiglie possono vedere che il check-in è riuscito. Se la stampa richiede più tempo, l'app torna circa un secondo e mezzo dopo la fine della stampa.

Una barra di avanzamento **Ritorno all'inizio...** in basso indica quando il chiosco si reimposterà. Non devi toccare nulla per tornare alla schermata di ricerca: l'app gestisce la transizione automaticamente. Una volta che la schermata è rimasta visibile per un momento, puoi toccarla per tornare subito indietro; un tocco nel primo secondo e mezzo viene ignorato, quindi un doppio tocco rapido su **Check-in** non salta la schermata.

:::tip
L'app si reimposta completamente dopo ogni check-in, quindi non c'è alcun rischio che una famiglia veda le informazioni di un'altra famiglia.
:::

## Cosa viene registrato

Quando tocchi **Check-in**, l'app invia al server le seguenti informazioni per ogni membro del nucleo familiare che ha un'assegnazione a un gruppo:

- La **persona** che effettua il check-in
- Il **servizio** a cui partecipa
- L'**orario di servizio** e il **gruppo** a cui è assegnata
- Il suo **tipo di check-in** (Membro, Ospite o Volontario) dalla schermata del nucleo familiare
- **Chi ha registrato la famiglia** -- la persona il cui nome o numero di telefono è stato cercato, quando quella persona è chiaramente un adulto (non contrassegnata come bambino nel nucleo e di 18 anni o più in base alla data di nascita, oppure il capofamiglia o il coniuge quando non è registrata una data di nascita). Se è stato cercato il nome di un bambino, non viene registrato nessuno.

Viene registrato anche l'orario del check-in. Il personale vede questi dettagli, insieme all'orario di check-out e a chi ha ritirato il bambino, nell'elenco delle presenze della sessione in B1 Admin. Vedi [Dettagli del check-in](../../b1-admin/attendance/recording-attendance.md#check-in-details).

Questi dati compaiono in B1 Admin, nella sezione Presenze, dove gli amministratori della chiesa possono visualizzare e gestire i registri di presenza. Consulta la [guida all'amministrazione del check-in](../../b1-admin/attendance/check-in.md) per maggiori dettagli.

## Articoli correlati

- [Revisione del tuo nucleo familiare](./household-review.md)
- [Check-out e sicurezza dei bambini](./checking-out.md) -- usare il codice di sicurezza al ritiro
- [Scansionare un codice di check-in dal telefono](./scanning-codes.md) -- stampare le etichette per un check-in dal telefono
- [Sicurezza Check-In](../../b1-admin/attendance/checkin-safety.md) -- capacità, rapporti e tipi di check-in in B1 Admin
- [Creatore di etichette](../../b1-admin/attendance/labels.md)
