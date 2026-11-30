---
title: "Campagne e impegni"
description: "Crea campagne di raccolta fondi in B1 Admin, registra gli impegni dei membri e monitora i progressi verso un obiettivo confrontandoli con le donazioni effettive a ciascun fondo."
---

# Campagne e impegni

<div class="article-intro">

Le campagne ti permettono di avviare una raccolta fondi verso un obiettivo specifico -- un fondo per l'edificio, un viaggio missionario, un progetto speciale -- e di monitorare gli impegni dei membri insieme alle donazioni effettive, così puoi vedere i tuoi progressi in tempo reale.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Configura i tuoi [fondi per le donazioni](./funds.md) -- ogni campagna è collegata a un fondo
- Ti serve il permesso **Visualizza riepiloghi donazioni** per vedere le campagne, e **Modifica donazioni** per aggiungere o modificare campagne e impegni

</div>

## Aprire le campagne {#opening-campaigns}

In B1 Admin, apri il [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra), espandi **Donazioni** e fai clic su **Campagne**. Vedrai una tabella con tutte le campagne, il loro fondo, le date, l'obiettivo, il totale degli impegni e il totale donato finora. Una riga di riepilogo sopra la tabella mostra il numero di campagne e gli importi complessivi di impegni e donazioni.

## Creare una campagna {#creating-a-campaign}

1. Fai clic su **Aggiungi campagna** in cima alla pagina.
2. Compila i dettagli della campagna:
   - **Nome** *(obbligatorio)* — il nome visualizzato per questa campagna (ad esempio "Fondo edificio 2026").
   - **Fondo** *(obbligatorio)* — il fondo per le donazioni a cui è associata questa campagna.
   - **Importo obiettivo** *(facoltativo)* — l'importo da raggiungere per la campagna. Senza un obiettivo, la campagna non mostra alcuna barra di avanzamento.
   - **Data di inizio** *(obbligatoria, parte da oggi)* e **Data di fine** *(facoltativa)* — il periodo della raccolta. Senza data di fine, la campagna compare come **In corso**.
   - **Descrizione** — una breve descrizione della campagna.
   - **Mostra l'avanzamento sulla pagina delle donazioni** — mostra la campagna sulla tua pagina delle donazioni di B1.church, con quanto è stato donato (e l'obiettivo, se previsto) e quanto è stato impegnato.
   - **Consenti ai donatori di impegnarsi** — aggiunge un pulsante **Fai un impegno** a quella campagna sulla pagina delle donazioni, per i membri che hanno effettuato l'accesso. Il membro inserisce un **Importo dell'impegno** e può tornare in seguito per **Aggiorna impegno**; il suo impegno compare poi qui come quelli che hai inserito tu, e la pagina delle donazioni gli mostra "Hai impegnato ... · ... donati" con il suo stato.
3. Fai clic su **Salva**. Se mancano il nome, il fondo o la data di inizio, il modulo indica quale campo compilare.

## Monitorare i progressi {#tracking-progress}

Ogni riga della campagna mostra:

- **Obiettivo** — l'importo da raggiungere
- **Impegnato** — il totale che i membri si sono impegnati a donare
- **Donato** — il totale effettivamente donato al fondo di questa campagna durante il periodo della campagna: le offerte completate (non rimborsate, non riuscite o in sospeso) con data compresa tra la **Data di inizio** e la **Data di fine** inclusa, oppure dalla data di inizio in poi per una campagna in corso. Le offerte al fondo ricevute prima dell'inizio della campagna non vengono conteggiate, quindi puoi avviare una nuova campagna su un fondo già esistente
- **Avanzamento** — una barra e una percentuale (fino al massimo del 100%) che indicano quanto ti sei avvicinato all'obiettivo

Fai clic sul nome di una campagna per aprire la vista di dettaglio. Mostra la percentuale dell'obiettivo raggiunta ed elenca i singoli impegni, con l'importo impegnato e donato da ciascun donatore e uno stato:

- **Non iniziato** — impegnato, nulla ancora donato
- **In corso** — donato qualcosa, ma meno dell'impegno
- **Adempiuto** — donato esattamente l'importo impegnato
- **Oltre l'impegno** — donato più dell'impegno
- **Senza impegno** — ha donato al fondo durante la campagna senza fare un impegno (un'offerta anonima compare come **Anonimo**)

Se una persona ha più impegni verso la stessa campagna, compare una sola volta con gli impegni sommati. I donatori sono elencati per cognome, poi per nome; fai clic su un'intestazione di colonna per ordinare invece per quella colonna. Fai clic su **Esporta** in cima alla vista di dettaglio per scaricare l'elenco degli impegni come CSV con le colonne donatore, impegnato, donato e stato.

## Aggiungere impegni {#adding-pledges}

Gli impegni sono promesse dei membri di donare a una campagna. Per registrare un impegno:

1. Apri una campagna.
2. Fai clic su **Aggiungi impegno** in cima alla pagina.
3. Cerca la **persona** che fa l'impegno e aggiungila.
4. Inserisci l'**Importo dell'impegno**. Deve essere maggiore di zero.
5. Fai clic su **Salva**.

Gli impegni compaiono nel dettaglio della campagna e contribuiscono al totale **Impegnato** nell'elenco delle campagne. Per cambiare l'importo di un impegno, fai clic su **Modifica** sulla sua riga; per rimuoverlo, fai clic su **Modifica** e poi su **Elimina**.

:::tip
Gli impegni sono separati dalle donazioni effettive. Un impegno registra una promessa; una donazione registra l'offerta effettiva. Entrambi vengono mostrati nella campagna, così puoi vedere quanto bene vengono rispettati gli impegni.
:::

## Impegni sulle ricevute di donazione

L'attività di un donatore legata alle campagne viene stampata sulla sua [ricevuta di donazione](giving-statements.md#whats-on-a-statement). Quando un donatore ha un impegno, oppure ha donato al fondo di una campagna durante la campagna, la ricevuta include una tabella **Avanzamento impegni** che elenca ogni **Campagna** con l'importo **Impegnato**, l'importo **Donato** e lo **Stato** indicato nell'elenco sopra. Questa tabella compare in **Stampa tutte**, sulla singola ricevuta dalla scheda di una persona e sulle ricevute che i membri stampano da soli. I donatori senza attività legata alle campagne non vedono alcuna tabella.

## Modificare o eliminare una campagna {#editing-or-deleting-a-campaign}

Fai clic su **Modifica** su una riga della campagna (oppure su **Modifica campagna** in cima alla vista di dettaglio della campagna) per aggiornarne i dettagli. Nel modulo di modifica, fai clic su **Elimina** per rimuovere definitivamente la campagna e i suoi impegni; torni all'elenco delle campagne. Eliminare una campagna non elimina le donazioni registrate sul suo fondo.

## Articoli correlati {#related-articles}

- [Registrare le donazioni](./recording-donations.md) — registra le offerte effettive che rispettano gli impegni
- [Fondi](./funds.md) — configura il fondo da associare a una campagna
- [Report sulle donazioni](./donation-reports.md) — report sulle donazioni per fondo
- [Ricevute di donazione](./giving-statements.md) — dove viene stampato l'avanzamento degli impegni per ciascun donatore
