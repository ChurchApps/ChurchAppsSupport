---
title: "Check-in in tempo reale"
description: "Supervisioni il check-in durante un culto in B1 Admin: controlli il numero di persone nelle stanze e il personale, avvisi i genitori, sposti i bambini tra le stanze, verifichi i ritiri, stampi l'elenco di evacuazione e gestisca le postazioni di check-in registrate."
---

# Check-in in tempo reale

<div class="article-intro">

**Check-in in tempo reale** è la postazione di supervisione per un culto in corso. Mostra il numero di persone presenti in ogni stanza, la capienza e il personale di volontari per un singolo culto, aggiornandosi ogni 15 secondi, e permette al personale di avvisare un genitore, spostare un bambino in un'altra stanza, correggere il tipo di check-in, inviare un messaggio di emergenza a tutti, verificare i ritiri di oggi e stampare un elenco di evacuazione. La scheda **Postazioni** gestisce i tablet di check-in registrati per la sua chiesa.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Configuri i [servizi, gli orari dei culti e le stanze](setup.md) e le sue [postazioni di check-in](check-in.md)
- Per aprire Check-in in tempo reale servono il permesso **Visualizza persone** e **Visualizza presenze** oppure **Modifica presenze**. Avvisare un genitore, spostare le stanze, correggere i tipi e inviare il messaggio di emergenza richiedono **Modifica presenze**. La scheda **Postazioni** richiede **Modifica impostazioni chiesa**. Vedere [Ruoli e permessi](../settings/roles-permissions.md)
- Gli avvisi ai genitori e il messaggio di emergenza richiedono un fornitore di SMS collegato -- vedere [Avviso al genitore e messaggio di emergenza](checkin-safety.md#page-a-parent-and-emergency-broadcast)

</div>

## Apertura di Check-in in tempo reale {#opening-live-check-in}

1. Apra il [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra), espanda **Persone** e clicchi su **Presenze**.
2. Clicchi su **Check-in in tempo reale** nella colonna di sinistra.
3. Scelga il culto nel menu a tendina **Culto**. I culti con una sede mostrano la sede dopo il nome (ad esempio, "Domenica mattina · Sede Nord"). Il primo culto viene selezionato all'apertura della pagina.

La riga accanto al menu mostra quando i dati sono stati **Aggiornati** l'ultima volta. La pagina si aggiorna da sola ogni 15 secondi; clicchi su **Aggiorna** per aggiornarla subito. Clicchi sul link di ritorno **Presenze** per tornare al riepilogo settimanale.

Le schede in alto sono **Stanze**, **Famiglie recenti**, **Storico ritiri**, **Elenco di evacuazione** e **Postazioni**. Tutte le schede tranne **Postazioni** mostrano solo il culto selezionato, per la giornata odierna.

:::warning
Se la pagina non riesce a caricarsi, mostra **Presenze non disponibili. Aggiorni prima di usare questo elenco.** Non si affidi a un elenco vecchio durante un'emergenza -- clicchi su **Aggiorna** oppure usi la copia cartacea di backup.
:::

## Stanze {#rooms}

La scheda **Stanze** si apre con il numero di persone **presenti** (tutti quelli registrati al culto e non ancora ritirati, ciascuno conteggiato una sola volta) e un'etichetta con il numero di **volontari**. Sotto c'è una scheda per ogni stanza programmata per il culto:

- **N qui** -- persone in questa stanza per il culto selezionato che non sono ancora state ritirate.
- **Chiusa**, **Piena**, **N posti liberi** o **Nessun limite** -- lo stato della stanza rispetto alla sua [capienza](checkin-safety.md#room-capacity-and-closing-a-room). Una barra si riempie man mano che la stanza si avvicina alla capienza e diventa rossa quando è piena.
- Una riga sul personale, ad esempio "14 totali / 15 · 2 volontari · 1:5 · Ne servono altri 1". **Totali** conta tutti i registrati nella stanza oggi, su tutti i culti, ed è il dato usato per il limite di capienza. **1:5** è il [rapporto volontari](checkin-safety.md#volunteer-ratios) della stanza, e **Ne servono altri N** appare in rosso quando la stanza è sotto il rapporto o il numero minimo di volontari.

Clicchi su una scheda di stanza per vederne l'elenco. Digiti in **Trova una persona** per filtrare per nome, clicchi su **Impostazioni gruppo** per aprire il gruppo della stanza, oppure su **Tutte le stanze** per tornare indietro.

Ogni riga persona mostra il nome, la stanza e l'orario del culto, il tipo di check-in e l'ora del check-in. Chi ha **Modifica presenze** vede anche tre pulsanti su ogni riga: **Avvisa genitore**, **Sposta stanza** e **Correggi tipo**.

### Avvisare un genitore {#paging-a-parent}

1. Clicchi su **Avvisa genitore** nella riga del bambino.
2. Scriva un **Messaggio** (fino a 480 caratteri). Il messaggio va agli adulti idonei del nucleo familiare del bambino.
3. Clicchi su **Invia avviso**.

Una nota in alto alla pagina riporta l'esito, ad esempio "Inviato a 2 telefoni · 0 non riusciti · 1 saltato". Le persone che hanno rinunciato agli SMS o non hanno un numero di cellulare vengono saltate. Se la pagina mostra **Consegna non confermata. Verifichi lo stato dei messaggi prima di inviare di nuovo.**, controlli il suo fornitore di SMS prima di inviare di nuovo, così i genitori non ricevono messaggi duplicati.

### Spostare un bambino in un'altra stanza {#moving-a-child-to-another-room}

1. Clicchi su **Sposta stanza** nella riga della persona.
2. Se la persona è registrata a più orari di culto, scelga quale modificare sotto **Stanza attuale**.
3. Scelga la **Destinazione**. Sono elencate solo le stanze che si riuniscono allo stesso orario di culto; le stanze contrassegnate **Chiusa** o **Piena** non possono essere scelte.
4. Verifichi età e classe del bambino rispetto alla stanza di destinazione, poi clicchi su **Conferma spostamento**.

Lo spostamento mantiene il codice di check-in e di ritiro originali. La pagina conferma con **Stanza aggiornata. Stampi di nuovo l'etichetta corretta alla postazione.** -- ristampi le etichette del bambino da una postazione di Check-in assistito o di Ritiro (vedere [Ristampa delle etichette](../../b1-checkin/check-in/checking-out.md#reprinting-labels)).

Il server ricontrolla la capienza e il personale di volontari della destinazione prima di salvare. Se la stanza nel frattempo si è riempita o rischierebbe di avere troppo pochi volontari, la finestra mostra **Modifica non confermata. Aggiorni l'elenco e verifichi capienza e personale.** e non cambia nulla.

### Correggere il tipo di check-in {#correcting-a-check-in-type}

Se qualcuno si è registrato con il [tipo](checkin-safety.md#check-in-types) sbagliato -- ad esempio un volontario registrato come membro -- clicchi su **Correggi tipo**, scelga il tipo corretto (**membro**, **ospite** o **volontario**) sotto **Correggi tipo**, e clicchi su **Salva correzione**. Il tipo incide sul personale di volontari della stanza e sul conteggio degli ospiti.

Può modificare solo le persone ancora registrate. Se la persona è stata ritirata mentre la finestra era aperta, appare **Questa visita non è più attiva.**

## Messaggio di emergenza {#emergency-broadcast}

Il pulsante **Messaggio di emergenza** in alto alla pagina (rosso) invia un SMS a ogni adulto idoneo di ogni nucleo familiare con check-in attivi nel culto selezionato. Richiede **Modifica presenze** ed è disponibile solo nelle schede **Stanze**, **Famiglie recenti** ed **Elenco di evacuazione** mentre qualcuno è registrato.

1. Verifichi che il culto giusto sia selezionato nel menu **Culto**.
2. Clicchi su **Messaggio di emergenza**.
3. Scriva il **Messaggio** (fino a 480 caratteri).
4. Digiti SEND nel campo **Digiti SEND per confermare**. Il pulsante **Invia messaggio** resta disabilitato finché non lo fa.
5. Clicchi su **Invia messaggio**. La pagina riporta quanti telefoni sono stati raggiunti, quanti invii non sono riusciti e quanti sono stati saltati.

:::warning
Usi il messaggio solo per emergenze reali, come un'evacuazione, un blocco o un maltempo grave. Viene inviato a ogni nucleo familiare con qualcuno ancora registrato al culto.
:::

## Famiglie recenti {#recent-families}

La scheda **Famiglie recenti** elenca tutti quelli ancora registrati al culto, raggruppati per nucleo familiare, con i check-in più recenti per primi. Usi **Trova una persona** per filtrare per nome. Gli stessi pulsanti **Avvisa genitore**, **Sposta stanza** e **Correggi tipo** appaiono su ogni riga.

## Storico ritiri {#pickup-history}

La scheda **Storico ritiri** elenca tutti quelli ritirati dal culto selezionato, dal più recente. Ogni riga aggiunge **Ritirato da** con il nome dell'adulto che ha ritirato e l'ora dell'uscita. I ritiri registrati con un'autorizzazione del personale mostrano **OVERRIDE:** prima del nome (vedere [Verifica di chi ritira](../../b1-checkin/check-in/checking-out.md#verifying-who-is-picking-up)).

- Digiti in **Cerca bambino o adulto che ritira** per cercare per nome del bambino o dell'adulto.
- Scelga una **Data di ritiro** per vedere un giorno precedente. L'elenco smette di aggiornarsi automaticamente mentre visualizza una data scelta.

## Elenco di evacuazione {#evacuation-roster}

La scheda **Elenco di evacuazione** elenca tutti i registrati al culto selezionato che non sono stati ritirati, ordinati per stanza e poi per nome, con stanza, orario del culto e tipo di check-in di ciascuno. L'intestazione mostra il conteggio, ad esempio "42 persone · Domenica mattina".

- Clicchi su **Blocca elenco** per impedire che l'elenco cambi mentre lo scorre. La riga accanto al menu **Culto** cambia in **Bloccato**. Clicchi su **Riprendi in tempo reale** per tornare all'elenco attivo.
- Clicchi su **Stampa elenco** per stampare solo l'elenco, con una casella accanto a ogni nome e un'intestazione con culto, orario e numero di persone.

Verifichi ogni persona rispetto al conteggio fisico delle presenze. L'elenco riguarda solo il culto selezionato, quindi ne stampi uno per ogni culto in corso.

## Postazioni {#stations}

La scheda **Postazioni** appare per chi ha **Modifica impostazioni chiesa**. Elenca ogni tablet di check-in che è stato [registrato come postazione gestita](../../b1-checkin/getting-started/admin-settings.md#registering-a-managed-station) in B1 Checkin, con il nome, la modalità (**Self check-in**, **Check-in assistito** o **Ritiro**), l'ID e l'ora dell'**Ultimo contatto**. L'elenco si aggiorna ogni 30 secondi. Se nessun tablet è registrato, mostra **Nessuna postazione registrata.**

- **Configura** -- apre **Configura postazione**, dove può modificare il **Nome postazione** (fino a 60 caratteri) e la **Modalità postazione**. Clicchi su **Salva**. Il tablet riceve la modifica alla sua prossima comunicazione con il server, circa ogni 15 secondi, e torna alla schermata iniziale nella sua nuova modalità.
- **Revoca** -- chiede "Revocare *nome postazione*?" e avverte che **Questo dispositivo perderà l'accesso e dovrà essere registrato di nuovo.** Clicchi su **Revoca accesso**. Il tablet si disconnette alla sua prossima comunicazione con il server.

:::tip
Completi i check-in in corso e svuoti la lista d'attesa del tablet prima di cambiare la modalità di una postazione. Revochi una postazione quando dismette o sostituisce il tablet -- disconnettersi solo sul tablet non ne rimuove la registrazione.
:::

Se una modifica non può essere confermata, la finestra mostra **Impossibile verificare la modifica. Aggiorni l'elenco.**

## Articoli correlati {#related-articles}

- [Presenze](index.md) -- il riepilogo settimanale e gli elenchi **Oggi** delle stanze
- [Sicurezza del check-in](checkin-safety.md) -- capienze, rapporti volontari, tipi di check-in e persone autorizzate al ritiro
- [Impostazioni amministratore e PIN del chiosco](../../b1-checkin/getting-started/admin-settings.md) -- modalità delle postazioni e registrazione di una postazione sul tablet
- [Check-out e sicurezza dei bambini](../../b1-checkin/check-in/checking-out.md) -- il lato chiosco del ritiro
- [Guida al check-in dei bambini](../guides/childrens-checkin.md)
