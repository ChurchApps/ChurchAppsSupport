---
title: "Sale, risorse e programmazione"
description: "Configura in B1 Admin sale, attrezzature, blocchi e modelli di evento così i gruppi possono richiedere prenotazioni e tu puoi approvarle per evitare doppie prenotazioni."
---

# Sale, risorse e programmazione

<div class="article-intro">

Sale e risorse ti permettono di tenere traccia degli spazi e delle attrezzature prenotabili della tua chiesa. Quando un gruppo o un team vuole usare una sala o prendere in prestito una risorsa per un evento, può richiederla tramite B1 -- e tu puoi approvare o rifiutare queste richieste per evitare doppie prenotazioni.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Ti serve il permesso **Modifica contenuti**
- Configura i [gruppi](../groups/creating-groups.md) i cui membri invieranno richieste di prenotazione

</div>

## Aprire Sale e risorse {#opening-rooms--resources}

In B1 Admin, apri il [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra), espandi **Calendari** e fai clic su **Sale e risorse** (oppure vai su **/calendars/rooms**). La pagina ha quattro schede: **Sale**, **Risorse**, **Blocchi** e **Modelli**. Il pulsante di aggiunta in cima alla pagina cambia in base alla scheda selezionata (**Aggiungi sala**, **Aggiungi risorsa**, **Aggiungi blocco** o **Aggiungi modello**), e un campo **Trova** filtra l'elenco corrente: sale e risorse per nome o categoria, blocchi per ciò a cui si applicano o per motivo, e modelli per nome del modello o titolo dell'evento. Una riga come *3 di 12 sale* indica quanti corrispondono, con un pulsante **Cancella** per reimpostare la ricerca e qualsiasi filtro di categoria.

Facendo clic su **Aggiungi** si apre il modulo sotto l'elenco; facendo clic su **Modifica** su una riga si apre sopra l'elenco. Ogni modulo ha i pulsanti **Salva** e **Annulla**, e gli elementi salvati hanno anche **Elimina**, che chiede conferma.

## Sale {#rooms}

Le sale sono spazi fisici che possono essere riservati insieme agli eventi del calendario -- un santuario, una sala di ritrovo, un'aula, ecc.

### Aggiungere una sala {#adding-a-room}

1. Nella scheda **Sale**, fai clic su **Aggiungi sala** in cima alla pagina.
2. Inserisci un **Nome sala**.
3. Facoltativamente imposta una **Capienza** (numero massimo di persone) e una **Descrizione**. Entrambe compaiono accanto alla sala quando le persone scelgono le sale per un evento. Puoi anche scegliere o digitare una **Categoria** (ad esempio Santuario, Cucina o Audio/video). Le sale con la stessa categoria sono raggruppate sotto un'intestazione quando le persone scelgono le sale per un evento, e la categoria diventa un filtro in questa pagina.
4. Imposta un **Gruppo di approvazione** se le prenotazioni richiedono un via libera. Le prenotazioni fatte dai membri di quel gruppo vengono approvate automaticamente; quelle di chiunque altro restano **In attesa** finché non vengono approvate nella pagina [Approvazioni](./approvals.md), e i membri del gruppo ricevono un'email sulle nuove richieste. Lascia su **Nessuna approvazione necessaria** per approvare automaticamente ogni prenotazione.
5. Fai clic su **Salva**.

L'elenco delle sale mostra per ciascuna il **Nome sala**, la **Categoria**, la **Capienza** e il **Gruppo di approvazione**. Quando una sala ha una categoria, sotto le schede compare un'etichetta filtro per ogni categoria con il relativo conteggio, ad esempio *Aula (6)*, dalla più usata alla meno usata; fai clic su una per mostrare solo le sale di quella categoria, e fai di nuovo clic per mostrarle tutte. Cambiare scheda cancella il filtro di categoria. Le sale disattivate mostrano un badge **Inattivo** accanto al nome.

### Modificare o eliminare una sala {#editing-or-deleting-a-room}

Passa con il mouse su una sala e fai clic su **Modifica**, apporta le modifiche e fai clic su **Salva**. Usa **Elimina** per rimuovere definitivamente una sala. Eliminare una sala elimina anche le sue richieste di prenotazione, che quindi non compaiono più nella pagina [Approvazioni](./approvals.md).

Se una sala è chiusa per un certo periodo -- una ristrutturazione, una stagione o senza una data di ritorno prestabilita -- disattiva l'interruttore **Attivo** e fai clic su **Salva** invece di eliminarla. Una sala inattiva mantiene i suoi dettagli e tutte le prenotazioni passate, ma non compare più negli elenchi delle sale quando qualcuno programma un evento o richiede una sala. Riattiva l'interruttore per renderla di nuovo prenotabile. Un blocco è più adatto quando la sala è chiusa in date specifiche, perché la sala resta nell'elenco e segnala le prenotazioni in quelle date.

## Risorse {#resources}

Le risorse sono oggetti che possono essere prenotati insieme a un evento -- attrezzatura audio/video, proiettori, sedie, un furgone, ecc.

### Aggiungere una risorsa {#adding-a-resource}

1. Fai clic sulla scheda **Risorse**, poi su **Aggiungi risorsa**.
2. Inserisci un **Nome risorsa** e, facoltativamente, una **Descrizione** e una **Categoria**. Una categoria raggruppa la risorsa sotto un'intestazione quando le persone scelgono le risorse per un evento, allo stesso modo che per le sale.
3. Imposta la **Quantità** che possiedi (ad esempio 3 proiettori). Di default un evento ne prenota una; quando una risorsa ha più di un'unità, l'editor dell'evento mostra un campo **Quantità** così un evento può prenotarne più d'una, e B1 ti avvisa quando più eventi contemporanei ne prenotano più di quante ne hai.
4. Imposta un **Gruppo di approvazione** se qualcuno deve approvare i prestiti delle risorse. Funziona come per le sale.
5. Fai clic su **Salva**.

L'elenco delle risorse mostra **Nome risorsa**, **Categoria**, **Quantità** e **Gruppo di approvazione**, con le stesse etichette di categoria delle sale. Modifica o elimina una risorsa allo stesso modo di una sala. Una risorsa ha anche un interruttore **Attivo**: disattivalo per toglierla dagli elenchi delle risorse senza perdere i suoi dettagli o le prenotazioni passate.

## Blocchi {#blockouts}

I blocchi impediscono che sale o risorse vengano prenotate in determinati momenti -- per ristrutturazioni, periodi riservati o manutenzione.

### Aggiungere un blocco {#adding-a-blockout}

1. Fai clic sulla scheda **Blocchi**, poi su **Aggiungi blocco**.
2. In **Si applica a**, scegli una sala, una risorsa oppure **Tutte le sale e risorse**.
3. Imposta la data/ora di **Inizio** e **Fine** del blocco. **Salva** resta disattivato finché la fine non è successiva all'inizio.
4. Facoltativamente aggiungi un **Motivo**. Compare nel calendario [Disponibilità](./availability.md) come *Bloccato: motivo* (senza motivo viene mostrato invece il nome della sala o della risorsa).
5. Fai clic su **Salva**.

L'elenco dei blocchi mostra **Si applica a**, **Inizio**, **Fine** e **Motivo**. Gli eventi che prenotano una sala o una risorsa bloccata mostrano un avviso di conflitto nell'editor dell'evento, e le richieste in attesa per quell'orario mostrano un badge **Conflitti** nella pagina [Approvazioni](./approvals.md). Un blocco avvisa ma non impedisce il salvataggio.

## Modelli di evento {#event-templates}

I modelli ti permettono di salvare una configurazione di evento riutilizzabile -- titolo, descrizione, durata, sale e risorse -- così gli eventi che crei spesso vengono impostati sempre allo stesso modo.

### Aggiungere un modello {#adding-a-template}

1. Fai clic sulla scheda **Modelli**, poi su **Aggiungi modello**.
2. Inserisci un **Nome modello** (mostrato quando si sceglie un modello).
3. Compila il **Titolo evento**, la **Descrizione evento** e la **Durata (minuti)** da usare per i nuovi eventi.
4. Facoltativamente spunta le **Sale** e le **Risorse** da prenotare. Entrambe le liste sono raggruppate per categoria e mostrano solo sale e risorse attive. Le risorse vengono prenotate una unità alla volta.
5. Fai clic su **Salva**.

L'elenco dei modelli mostra **Nome modello**, **Titolo evento** e **Durata (minuti)**.

Quando crei un nuovo evento, scegli il modello nel campo **Modello** dell'editor dell'evento per compilare titolo, descrizione, sale e risorse, e per impostare l'orario di fine in base alla durata del modello (imposta prima l'**Inizio**; la durata viene ignorata per un evento di tutto il giorno). Devi ancora scegliere il **Gruppo** dell'evento, e puoi modificare qualsiasi cosa il modello abbia compilato prima di salvare. Il campo **Modello** compare solo quando esiste almeno un modello.

## Articoli correlati {#related-articles}

- [Calendario della disponibilità](./availability.md) — visualizza tutte le prenotazioni a colpo d'occhio e prenota sale o risorse direttamente
- [Approvazioni del calendario](./approvals.md) — approva o rifiuta le richieste di prenotazione di sale e risorse
- [Creare calendari](./creating-calendars.md) — configura i calendari degli eventi
- [Creare gruppi](../groups/creating-groups.md) — configura i gruppi che possono prenotare sale e risorse
