---
title: "Check-out e Sicurezza dei Bambini"
description: "Registra l'uscita dei bambini a una postazione B1 Checkin presidiata con codici di sicurezza, ritiro verificato, chiamata ai genitori ed emergenze."
---

# Check-out e Sicurezza dei Bambini

<div class="article-intro">

Il check-out chiude il ciclo sul check-in dei bambini: un genitore presenta il codice di sicurezza dalla sua etichetta di ritiro (oppure il personale cerca la famiglia per nome o telefono), il chiosco verifica chi sta ritirando, e i bambini vengono sottoposti a check-out. Le stazioni gestite da persone ottengono anche strumenti di sicurezza -- verifica del ritiro affidabile, messaggi di avviso ai genitori, ristampe di etichette di sicurezza e un broadcast di emergenza.

</div>

<div class="prereqs">
<h4>Prima di Iniziare</h4>

- Il check-out è disponibile su stazioni impostate su modalità **manned** nelle impostazioni di amministrazione del chiosco
- I bambini devono essere stati [controllati](./completing-checkin.md) oggi. L'etichetta di ritiro stampata con il codice di sicurezza è il modo più comune, ma il personale può anche trovare la famiglia tramite nome o telefono
- L'avviso e i broadcast di emergenza richiedono che la tua chiesa abbia un fornitore di SMS collegato in B1 Admin

</div>

## Inizio di un Check-Out

1. Su una stazione gestita, tocca **Check Out** nella schermata di ricerca.
2. Inserisci il **codice di sicurezza** di 4 caratteri dall'etichetta di ritiro della famiglia. Puoi digitarlo, usare il tastierino sullo schermo o scansionare il codice a barre dell'etichetta con uno scanner USB o Bluetooth -- il codice viene inviato automaticamente una volta inseriti tutti e 4 i caratteri.
   - Nessuno scanner? Tocca **Scansiona** sotto il campo del codice per usare la fotocamera del tablet. Tieni il codice QR o il codice a barre dell'etichetta di ritiro davanti alla fotocamera nella finestra **Scansiona codice di ritiro** e il codice viene inserito per te. Per impostazione predefinita viene utilizzata la fotocamera posteriore; tocca il pulsante di capovolgimento per cambiare fotocamera, o tocca **Annulla** per tornare alla digitazione.
3. Il chiosco mostra i bambini controllati sotto quel codice.

### Trovare una famiglia senza il codice

Se il genitore ha perso l'etichetta di ritiro o ha fatto il check-in senza stamparne una, il personale può cercare la famiglia:

1. Nella schermata **Check Out**, tocca **Cerca per nome**.
2. Inserisci almeno 2 lettere del cognome della famiglia e tocca **Cerca**. Per usare invece un numero di telefono, tocca **Usa numero di telefono** e inserisci almeno 4 cifre.
3. Tocca una persona tra i risultati. Il chiosco trova tutti i membri del nucleo di quella persona che sono controllati oggi e non ancora sottoposti a check-out.

Se nessuno del nucleo è controllato, il chiosco mostra **Nessuno in questo nucleo è controllato al momento.** Tocca **Nuova ricerca** per riprovare, oppure **Inserisci codice** per tornare al tastierino dei codici.

Se un codice viene digitato male, il chiosco mostra **Nessun check-in attivo corrisponde a quel codice. Riprova.** e svuota il campo; un problema di connessione mostra **Impossibile cercare quel codice. Riprova.** Vedi lo stesso messaggio, per codice o per nome, quando il chiosco non riesce a caricare l'elenco dei ritiri del nucleo familiare o uno dei bambini. Si ferma lì, così che nessuno contrassegnato come **Non autorizzato** venga perso. Riprova e, se il problema continua, cerca la famiglia in B1 Admin e segui la procedura di sicurezza dei minori della tua chiesa. Il tastierino dei codici propone solo i caratteri che un codice può contenere (cifre da 2 a 9 e consonanti), quindi un codice non potrà mai includere una vocale, uno 0 o un 1.

:::warning
Cercare una famiglia per nome salta la corrispondenza del codice di sicurezza, quindi segui la procedura di sicurezza per i bambini della tua chiesa, ad esempio controllando un documento o confermando la persona con l'elenco dei ritiri affidabili del nucleo, prima di sottoporre i bambini a check-out in questo modo.
:::

## Scegliere quali bambini sottoporre a check-out

Sotto **Check-out in corso**, ogni bambino compare con una casella di spunta, e tutti partono selezionati. Deseleziona il bambino che resta, ad esempio quando un genitore ritira un bimbo piccolo mentre un fratello più grande resta per un servizio successivo. Vengono sottoposti a check-out solo i bambini selezionati; gli altri restano controllati e possono essere sottoposti a check-out più tardi con lo stesso codice.

Se deselezioni tutti, il chiosco mostra "Seleziona almeno un bambino da sottoporre a check-out." e i pulsanti di ritiro restano disabilitati finché non selezioni almeno un bambino.

## Verificare chi sta ritirando

La schermata di check-out chiede chi sta ritirando i bambini:

- Le **persone di ritiro affidabili** del nucleo compaiono come schede toccabili con la loro foto e relazione -- tocca la persona che ti sta davanti.
- Gli **adulti del nucleo** compaiono anche in una griglia di foto.
- **Altro** ti permette di digitare un nome (almeno 2 caratteri) per qualcuno che non è nell'elenco, poi tocca **Check Out**.

Se un nome digitato corrisponde a qualcuno contrassegnato come **Non Autorizzato** per quel nucleo -- la corrispondenza tollera maiuscole, ordine delle parole e piccoli errori di battitura -- il chiosco blocca il check-out con un avviso **Non autorizzato al ritiro**: *Rick Sanders è segnalato come non autorizzato al ritiro. Segui la procedura di sicurezza per i bambini.* Un membro dello staff può scegliere **Ignora** per procedere comunque; il record di presenza mostra poi la persona che ritira come "OVERRIDE: " seguito dal nome digitato, così l'eccezione resta visibile in seguito.

Toccando una persona che ritira (oppure inserendo un nome in **Altro** e toccando **Check Out**) vengono sottoposti a check-out i bambini selezionati. L'orario di check-out e il nome della persona che ritira vengono memorizzati nel record di presenza di ogni bambino, e il personale li vede in B1 Admin come **Check-out** e **Ritirato da**. Vedi [Dettagli del check-in](../../b1-admin/attendance/recording-attendance.md#check-in-details).

:::info
Le persone di ritiro affidabili e non autorizzate vengono gestite dal personale della chiesa nella pagina di ogni persona in B1 Admin -- vedi [Sicurezza Check-In](../../b1-admin/attendance/checkin-safety.md#trusted-and-not-authorized-pickup-people).
:::

## Avviso di un Genitore

Hai bisogno di un genitore durante il servizio -- un cambio di pannolino, un bambino che piange? Dalla schermata di check-out su una stazione gestita, il personale può inviare un **avviso**: un messaggio di testo ai genitori o ai tutori del bambino attraverso il fornitore di SMS della chiesa.

1. Inserisci il codice di sicurezza del bambino (oppure cerca la famiglia per nome) così il suo check-in è visibile sullo schermo.
2. Tocca **Avvisa genitore**.
3. Tocca il messaggio predefinito -- **Per favore venite in Nursery.** (usando la stanza di ritiro del bambino) oppure **Per favore venite al check-in.** quando nessuna stanza è applicabile -- oppure digita un **Messaggio personalizzato** e tocca **Invia messaggio personalizzato**.
4. Il chiosco segnala **Inviato a 2 telefono/i. 0 saltati.** I genitori che hanno rinunciato ai messaggi di testo o non hanno un numero mobile vengono saltati. Tocca **OK** per chiudere.

Se la chiesa non ha un fornitore di SMS, il chiosco mostra **Nessun fornitore SMS configurato -- configuralo nelle impostazioni SMS di B1Admin.**

## Ristampa di Etichette {#reprinting-labels}

Se un cartellino dei nomi o un'etichetta di ritiro è perso o danneggiato, il personale su una stazione gestita può ristampare le etichette della famiglia dalla schermata di check-out: inserisci il codice di sicurezza (oppure cerca la famiglia per nome), poi tocca **Ristampa etichette**. La ristampa utilizza la stessa stampante, gli stessi modelli di etichetta e lo stesso codice di sicurezza del check-in originale, e il chiosco conferma con **Etichette inviate alla stampante**. Se i gruppi della famiglia non stampano etichette, mostra **Nessuna etichetta da stampare.**

Quando trovi una famiglia per nome e i bambini sono stati registrati in orari diversi, ogni etichetta mantiene il codice del proprio check-in. **Ristampa etichette** è disattivato se uno dei check-in visualizzati non ha un codice di sicurezza a 4 caratteri.

## Broadcast di Emergenza {#emergency-broadcast}

In un'emergenza, il personale può inviare un messaggio ai tutori di **ogni bambino controllato** per il servizio attuale in una volta:

1. Apri le [Impostazioni di amministrazione](../getting-started/admin-settings.md) del chiosco (7 tocchi rapidi sul logo dell'intestazione, più il PIN se ne è stato impostato).
2. Tocca **Broadcast di emergenza**. Questa opzione funziona su qualsiasi stazione, non solo su quelle gestite.
3. Tocca il **servizio** a cui inviare il broadcast. Il servizio attuale del chiosco è preselezionato; il messaggio va ai tutori di tutti i controllati per quel servizio oggi.
4. Scrivi il **Messaggio** (almeno 2 caratteri), poi digita **EMERGENZA** nel campo **Digita EMERGENZA per confermare** -- il pulsante **Invia broadcast** rimane disabilitato finché non lo fai.
5. Il chiosco segnala **Inviato a 42 telefono/i. 3 saltati.** -- "saltati" significa che hanno rinunciato ai messaggi di testo oppure che non c'è un numero mobile registrato. Tocca **OK** per chiudere.

:::warning
Il broadcast va a ogni famiglia controllata per il servizio selezionato. Usalo per vere emergenze -- evacuazioni, blocchi, tempo severo.
:::

## Articoli Correlati

- [Completamento del Check-In](./completing-checkin.md) -- da dove provengono i codici di sicurezza e le etichette di ritiro
- [Sicurezza Check-In](../../b1-admin/attendance/checkin-safety.md) -- configurazione di capacità, rapporti, persone di ritiro e il requisito del fornitore di SMS
- [Configurazione Stampante](../getting-started/printer-setup.md) -- configurazione della stampante di etichette
- [Impostazioni di amministrazione e PIN del chiosco](../getting-started/admin-settings.md) -- attivare la modalità stazione gestita
