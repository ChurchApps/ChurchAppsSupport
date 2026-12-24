---
title: "Gestire le lezioni"
description: "Crea una lezione in Lessons.church con nome, titolo, slug, descrizione, riepilogo per i genitori e trailer, poi aggiungi le sedi che contengono il suo contenuto."
---

# Gestire le lezioni

<div class="article-intro">

Le lezioni sono le singole sessioni di insegnamento di uno studio. Ogni lezione rappresenta ciò che accade durante un singolo incontro di classe. Questa guida riguarda i dettagli della lezione e le sue sedi; le sezioni, i ruoli e le azioni all'interno di una sede sono trattati in [Costruire il contenuto della sede](./sections-roles-actions.md).

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- [Crea un programma](./managing-programs.md) e [aggiungi uno studio](./managing-studies.md) al programma
- Disporre dei permessi di amministratore per Lessons.church (vedi la [panoramica dell'amministrazione](./index.md))

</div>

## Creare una lezione

1. Apri **Admin**, clicca sul programma e poi sulla scheda dello studio per espandere le sue lezioni.
2. Clicca su **Aggiungi lezione a questo studio**.
3. Compila il modulo **Aggiungi lezione**:
   - **Immagine della lezione** -- Clicca sul riquadro per caricare e ritagliare una miniatura 16:9.
   - **Pubblicata** -- **No** nasconde la lezione dal sito pubblico; **Sì** la pubblica.
   - **Ordine** -- Posizione all'interno dello studio.
   - **Nome della lezione** -- Obbligatorio. L'etichetta breve, di solito "Lezione 1", "Lezione 2" e così via.
   - **Titolo** -- Il titolo descrittivo, come "Gesù sazia 5.000". Le schede delle lezioni mostrano entrambi.
   - **Slug URL** -- Digita uno slug e clicca su **Verifica** prima di salvare. L'indirizzo completo della lezione viene mostrato dopo la verifica. Se un'altra lezione usa già lo slug, un avviso ne indica il nome; cambia lo slug, oppure premi di nuovo **Salva** per mantenerlo.
   - **Descrizione** -- Testo di catalogo per gli insegnanti che sfogliano lessons.church. Compare sulla scheda della lezione e sotto il titolo nella pagina della lezione.
   - **Riepilogo per i genitori** -- Vedi sotto.
   - **URL di incorporamento del video** -- Indirizzo facoltativo di incorporamento del trailer.
4. Clicca su **Salva**. La lezione compare nell'elenco dello studio; cliccala di nuovo per aggiungere le sedi.

## Riepilogo per i genitori

Ogni lezione ha un gruppo facoltativo di campi **Riepilogo per i genitori** nella parte Descrizione. Questi campi sono ciò che i genitori vedono nel loro gruppo B1 dopo la lezione e nella pagina pubblica della classe. Non sono una seconda descrizione della lezione.

| Campo | Scopo |
|---|---|
| **Messaggio principale** | Una frase. "Dio mantiene le sue promesse." |
| **Versetto** | Riferimento del versetto da memorizzare e breve testo. |
| **Domanda** | Una domanda da fare in macchina, senza bisogno di un PDF. |
| **Nota facoltativa** | Informazioni extra (spunto di preghiera, attività in famiglia). Markdown. Nascosta se vuota. |

Il messaggio principale e la domanda sono più importanti di una panoramica. Lascia vuoti tutti e quattro i campi se per quella settimana non hai nulla da dire ai genitori; in tal caso non viene mostrato nulla.

Non inserire testo destinato ai genitori nella **Descrizione**. La descrizione è testo di catalogo per gli insegnanti.

## Modificare o eliminare una lezione

Clicca sulla riga della lezione per aprire **Modifica lezione**, cambia il campo che ti serve e clicca su **Salva**. Per rimuovere una lezione, clicca sul pulsante **Elimina lezione** (il cestino) e conferma.

## Capire la struttura della lezione

Ogni lezione è organizzata in diversi livelli:

- **Sedi** -- Versioni diverse della lezione per fasce d'età o contesti differenti. Ad esempio, potresti avere una sede "Prescolare" e una sede "Elementari" per la stessa lezione. Le chiese scelgono una sede quando programmano.
- **Sezioni** -- I segmenti all'interno di una sede, come "Accoglienza", "Video", "Storia biblica" e "Attività". Le sezioni controllano il flusso del tempo di classe.
- **Ruoli e azioni** -- All'interno di ogni sezione, assegni dei ruoli (ad esempio "Conduttore" o "Responsabile del piccolo gruppo") e assegni a ciascun ruolo azioni specifiche.

## Aggiungere una sede

1. Apri la lezione e clicca sulla scheda **Sedi** nel suo pannello. (La scheda è disponibile una volta salvata la lezione.)
2. Clicca su **Aggiungi sede**.
3. Inserisci l'**Ordine** e un **Nome della sede** (ad esempio «Prescolare» o «Elementari»), poi clicca su **Salva**.
4. La sede compare nell'elenco **Sedi**. Clicca sull'icona **Modifica sede** (matita) per rinominarla, riordinarla o eliminarla, oppure clicca sul nome della sede per aprire la sua pagina di struttura e iniziare ad aggiungere sezioni. Vedi [Costruire il contenuto della sede](./sections-roles-actions.md).

## File a livello di lezione

Clicca sulla scheda **File** per allegare i materiali multimediali e stampabili della settimana -- il video di insegnamento, le diapositive, una scheda di attività o una pagina da colorare. I file allegati qui vengono proposti alle azioni Riproduci e Scarica di questa lezione nel gruppo **Lezione**. Vedi [Gestire file e contenuti multimediali](./managing-files.md).

:::tip
Costruisci la lezione dal punto di vista del volontario. Percorri le sezioni e le azioni in ordine e chiediti se un volontario alle prime armi riuscirebbe a seguire senza alcuna altra preparazione.
:::

## Articoli correlati

- [Costruire il contenuto della sede](./sections-roles-actions.md) -- Riempi una sede con sezioni, ruoli e azioni
- [Gestire file e contenuti multimediali](./managing-files.md) -- Carica i video e i materiali stampabili della lezione
- [Gestire gli studi](./managing-studies.md) -- Organizza le lezioni in gruppi di studio
- [Statistiche](./statistics.md) -- Monitora come vengono utilizzate le tue lezioni
