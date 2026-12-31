---
title: "Check-out e Sicurezza dei Bambini"
description: "Effettua il check-out dei bambini in una postazione Check-in assistito o Check-out di B1 Checkin con codici di sicurezza, persone che ritirano verificate, conferma del ritiro e ristampa delle etichette."
---

# Check-out e Sicurezza dei Bambini

<div class="article-intro">

Il check-out chiude il ciclo del check-in dei bambini: un genitore presenta il codice di sicurezza dalla sua etichetta di ritiro (oppure lo staff cerca la famiglia per nome o telefono), il chiosco verifica chi sta ritirando, e i bambini vengono sottoposti a check-out dopo una conferma finale. Le postazioni di check-out verificano anche le persone autorizzate al ritiro e ristampano le etichette di sicurezza. Gli avvisi ai genitori e il broadcast di emergenza vengono inviati da [Live Check-in](../../b1-admin/attendance/live-check-in.md) in B1 Admin.

</div>

<div class="prereqs">
<h4>Prima di Iniziare</h4>

- Il check-out è disponibile sulle postazioni impostate sulla modalità **Check-in assistito** o **Check-out** nelle [Impostazioni di amministrazione](../getting-started/admin-settings.md#self-service-and-manned-stations) del chiosco
- I bambini devono essere stati [controllati](./completing-checkin.md) oggi, oppure nelle ultime 12 ore per un evento che va oltre la mezzanotte. L'etichetta di ritiro stampata con il codice di sicurezza è il modo più comune, ma il personale può anche trovare la famiglia tramite nome o telefono

</div>

## Inizio di un Check-Out

1. Su una postazione Check-in assistito, tocca **Check Out** nella schermata di ricerca. Una postazione Check-out si apre già sulla tastiera **Check Out**.
2. Inserisci il **codice di sicurezza** di 4 caratteri dall'etichetta di ritiro della famiglia. Puoi digitarlo, usare il tastierino sullo schermo o scansionare il codice a barre dell'etichetta con uno scanner USB o Bluetooth -- il codice viene inviato automaticamente una volta inseriti tutti e 4 i caratteri.
   - Non hai uno scanner? Tocca **Scansiona** sotto il campo del codice per usare invece la fotocamera del tablet. Tieni il codice QR o il codice a barre dell'etichetta di ritiro davanti alla fotocamera nella finestra **Scansiona codice di ritiro** e il codice viene inserito per te. Viene usata la fotocamera scelta in **Fotocamera scanner** nelle Impostazioni di amministrazione (quella anteriore, a meno che tu non l'abbia cambiata); tocca il pulsante di capovolgimento per cambiare fotocamera, o tocca **Annulla** per tornare alla digitazione.
3. Il chiosco mostra i bambini controllati sotto quel codice.

### Trovare una famiglia senza il codice

Se il genitore ha perso l'etichetta di ritiro o ha fatto il check-in senza stamparne una, il personale può cercare la famiglia:

1. Nella schermata **Check Out**, tocca **Cerca per nome**.
2. Inserisci almeno 2 lettere del cognome della famiglia e tocca **Cerca**. Per usare invece un numero di telefono, tocca **Usa numero di telefono** e inserisci almeno 4 cifre.
3. Tocca una persona tra i risultati. Il chiosco trova tutti i membri del nucleo di quella persona che sono controllati e non ancora sottoposti a check-out.

Se nessuno del nucleo è controllato, il chiosco mostra **Nessuno in questo nucleo è controllato al momento.** Tocca **Nuova ricerca** per riprovare, oppure **Inserisci codice** per tornare al tastierino dei codici.

Se un codice viene digitato male, il chiosco mostra **Nessun check-in attivo corrisponde a quel codice. Riprova.** e svuota il campo; un problema di connessione mostra **Impossibile cercare quel codice. Riprova.** Vedi lo stesso messaggio, per codice o per nome, quando il chiosco non riesce a caricare l'elenco dei ritiri del nucleo familiare o uno dei bambini. Si ferma lì, così che nessuno contrassegnato come **Non autorizzato** venga perso. Riprova e, se il problema continua, cerca la famiglia in B1 Admin e segui la procedura di sicurezza dei minori della tua chiesa. Il tastierino dei codici propone solo i caratteri che un codice può contenere (cifre da 2 a 9 e consonanti), quindi un codice non potrà mai includere una vocale, uno 0 o un 1.

:::warning
Cercare una famiglia per nome salta la corrispondenza del codice di sicurezza, quindi segui la procedura di sicurezza per i bambini della tua chiesa, ad esempio controllando un documento o confermando la persona con l'elenco dei ritiri affidabili del nucleo, prima di sottoporre i bambini a check-out in questo modo.
:::

## Scegliere quali bambini sottoporre a check-out

Sotto **Check-out in corso**, ogni bambino compare con una casella di spunta, e tutti partono selezionati. Deseleziona il bambino che resta, ad esempio quando un genitore ritira un bimbo piccolo mentre un fratello più grande resta per un servizio successivo. Vengono sottoposti a check-out solo i bambini selezionati; gli altri restano controllati e possono essere sottoposti a check-out più tardi con lo stesso codice.

Se deselezioni tutti, il chiosco mostra "Seleziona almeno un bambino da sottoporre a check-out." e i pulsanti di ritiro e **Ristampa etichette** restano disabilitati finché non selezioni almeno un bambino.

## Verificare chi sta ritirando {#verifying-who-is-picking-up}

La schermata di check-out chiede chi sta ritirando i bambini:

- Le **persone di ritiro affidabili** del nucleo compaiono come schede toccabili con la loro foto e relazione -- tocca la persona che ti sta davanti.
- Gli **adulti del nucleo** compaiono anche in una griglia di foto.
- Le persone contrassegnate come **Non autorizzato** non vengono mai proposte in nessuna delle due liste.
- **Altro** ti permette di digitare un nome (almeno 2 caratteri) per qualcuno che non è nell'elenco, poi tocca **Check Out**.

Se un nome digitato corrisponde a qualcuno contrassegnato come **Non Autorizzato** per quel nucleo -- la corrispondenza tollera maiuscole, ordine delle parole e piccoli errori di battitura, e funziona con qualsiasi alfabeto purché entrambi i nomi siano scritti nello stesso alfabeto -- il chiosco blocca il check-out con un avviso **Non autorizzato al ritiro**: *Rick Sanders è segnalato come non autorizzato al ritiro. Segui la procedura di sicurezza per i bambini.* Un membro dello staff può scegliere **Ignora** per procedere comunque. Lo stesso avviso può comparire dopo che tocchi **Conferma check-out**, perché B1 ricontrolla in quel momento l'elenco attuale dei ritiri del nucleo. Questo intercetta qualcuno che lo staff ha contrassegnato come **Non Autorizzato** dopo che il chiosco ha caricato la famiglia. La registrazione di presenza di un'eccezione mostra la persona che ritira come "OVERRIDE: " seguito dal nome digitato e dall'ID della postazione o dell'account dello staff che l'ha registrato, così l'eccezione resta visibile in seguito. Una postazione condivisa non può dire quale volontario la stava usando, quindi segui la procedura della tua chiesa per annotare chi ha approvato un'eccezione.

Toccando una persona che ritira (oppure inserendo un nome in **Altro** e toccando **Check Out**) si apre **Conferma ritiro**, che elenca i bambini selezionati e *Ritira — Nome* (*Ignora • Ritira — Nome* dopo un'eccezione). Controlla i nomi rispetto alla persona davanti a te, poi tocca **Conferma check-out**, oppure **Annulla** per tornare indietro. Il chiosco mostra **Check-out effettuato con successo** e torna alla sua schermata iniziale: la schermata di ricerca su una postazione Check-in assistito, oppure la tastiera dei codici su una postazione Check-out. L'orario di check-out e il nome della persona che ritira vengono memorizzati nel record di presenza di ogni bambino, e il personale li vede in B1 Admin come **Check-out** e **Ritirato da**. Vedi [Dettagli del check-in](../../b1-admin/attendance/recording-attendance.md#check-in-details).

:::info
Le persone di ritiro affidabili e non autorizzate vengono gestite dal personale della chiesa nella pagina di ogni persona in B1 Admin -- vedi [Sicurezza Check-In](../../b1-admin/attendance/checkin-safety.md#trusted-and-not-authorized-pickup-people).
:::

## Avviso di un genitore {#paging-a-parent}

Hai bisogno di un genitore durante il servizio -- un cambio di pannolino, un bambino che piange? Gli avvisi non sono più sul chiosco. Lo staff con **Modifica presenze** invia gli avvisi da [Live Check-in](../../b1-admin/attendance/live-check-in.md#paging-a-parent) in B1 Admin: trova il bambino in una sala o sotto **Famiglie recenti**, fai clic su **Avvisa genitore**, digita il messaggio e fai clic su **Invia avviso**.

## Ristampa di Etichette {#reprinting-labels}

Se un cartellino dei nomi o un'etichetta di ritiro è perso o danneggiato, il personale su una postazione Check-in assistito o Check-out può ristampare le etichette della famiglia dalla schermata di check-out: inserisci il codice di sicurezza (oppure cerca la famiglia per nome), assicurati che i bambini di cui ti servono le etichette siano registrati, poi tocca **Ristampa etichette**. Vengono ristampate solo le etichette dei bambini registrati. La ristampa utilizza la stessa stampante, gli stessi modelli di etichetta e lo stesso codice di sicurezza del check-in originale, e il chiosco conferma con **Etichette inviate alla stampante**. La ristampa non registra l'uscita di nessuno.

Dopo che lo staff [ha spostato un bambino in un'altra sala](../../b1-admin/attendance/live-check-in.md#moving-a-child-to-another-room) in Live Check-in, ristampa così le etichette del bambino, in modo che il cartellino mostri la nuova sala. Se i gruppi della famiglia non stampano etichette, il chiosco dice **Nessuna etichetta da stampare.**

Quando trovi una famiglia per nome e i bambini sono stati registrati in orari diversi, ogni etichetta mantiene il codice del proprio check-in. **Ristampa etichette** è disattivato se uno dei check-in selezionati non ha un codice di sicurezza a 4 caratteri.

Se le etichette non possono essere inviate, la finestra **Le etichette richiedono attenzione** offre **Riprova la stampa** oppure **Continua senza stampare**.

## Broadcast di emergenza {#emergency-broadcast}

Il broadcast di emergenza, che invia un SMS agli adulti di ogni nucleo familiare registrato per un servizio, è stato spostato dalle Impostazioni di amministrazione del chiosco a [Live Check-in](../../b1-admin/attendance/live-check-in.md#emergency-broadcast) in B1 Admin. Tieni B1 Admin aperto su un telefono o un computer alla postazione di check-in così lo staff può raggiungerlo rapidamente. La stessa pagina ha un [elenco di evacuazione](../../b1-admin/attendance/live-check-in.md#evacuation-roster) che puoi bloccare e stampare.

## Articoli Correlati

- [Completamento del Check-In](./completing-checkin.md) -- da dove provengono i codici di sicurezza e le etichette di ritiro
- [Sicurezza Check-In](../../b1-admin/attendance/checkin-safety.md) -- configurazione di capacità, rapporti, persone di ritiro e il requisito del fornitore di SMS
- [Live Check-in](../../b1-admin/attendance/live-check-in.md) — avvisi ai genitori, broadcast di emergenza e storico dei ritiri in B1 Admin
- [Configurazione Stampante](../getting-started/printer-setup.md) -- configurazione della stampante di etichette
- [Impostazioni di amministrazione e PIN del chiosco](../getting-started/admin-settings.md) — scegliere la modalità di postazione Check-in assistito o Check-out
