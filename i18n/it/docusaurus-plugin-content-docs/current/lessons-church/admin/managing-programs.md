---
title: "Gestione dei programmi"
description: "Creare e modificare programmi nell'amministrazione di Lessons.church: immagine, stato pubblicato, slug, descrizioni, sezione informazioni, trailer, categorie, file, statistiche e cache."
---

# Gestione dei programmi

<div class="article-intro">

I programmi sono i contenitori di primo livello per il materiale didattico su Lessons.church. Un programma rappresenta un'intera serie didattica -- ad esempio, "Ark Kids" o "Youth Foundations". Questa guida illustra come creare, modificare e organizzare i programmi nell'area di amministrazione.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Disponi dei permessi di amministratore per Lessons.church (vedi la [Panoramica dell'amministrazione](./index.md))
- Prepara un nome per il programma, le descrizioni e un'immagine di anteprima 16:9

</div>

## Creazione di un programma

1. Apri **Amministrazione**. La pagina **Gestione programmi** si apre su **Programmi**.
2. Clicca su **Aggiungi programma** nell'intestazione della pagina (oppure sull'icona **+** in cima alla colonna **Programmi**).
3. Compila il modulo **Aggiungi programma** nel pannello di destra:
   - **Immagine del programma** -- Clicca sul riquadro dell'immagine, clicca su **Carica**, scegli un'immagine, regola il ritaglio 16:9 e clicca su **Aggiorna**. L'immagine ritagliata viene salvata a 1280x720 quando salvi il programma.
   - **Pubblicato** -- **No** tiene il programma nascosto dal sito pubblico mentre lo costruisci; passa a **Sì** per pubblicarlo.
   - **Nome del programma** -- Obbligatorio. Il nome visualizzato (ad es. "Ark Kids").
   - **Slug URL** -- Un identificatore compatibile con gli URL (ad es. "ark-kids"). L'anteprima **URL del programma** qui sotto mostra l'indirizzo risultante. Se un altro programma usa già lo slug, un avviso ne indica il nome; cambia lo slug, oppure premi di nuovo **Salva** per mantenerlo.
   - **Descrizione in una riga** -- Il breve riassunto mostrato negli elenchi e nella fascia della pagina iniziale.
   - **Descrizione** -- La descrizione completa mostrata sopra gli studi nella pagina del programma. È supportato il Markdown.
   - **Sezione informazioni** -- Informazioni sul fornitore. Compare sotto **Informazioni** nella barra laterale di ogni lezione del programma.
   - **URL video incorporato** -- Un indirizzo di incorporamento come `https://www.youtube.com/embed/...` o `https://player.vimeo.com/video/...`. Quando è impostato, la pagina del programma mostra un pulsante **Guarda il trailer**.
4. Clicca su **Salva**.

Il tuo nuovo programma compare nella colonna **Programmi** e, una volta pubblicato e con studi e lezioni pubblicati, sul sito pubblico.

## Modifica di un programma

1. Clicca sul programma nella colonna **Programmi**. Il suo modulo **Modifica programma** si apre nel pannello.
2. Aggiorna uno qualsiasi dei campi e clicca su **Salva**, oppure su **Annulla** per scartare le modifiche.
3. Per rimuovere il programma, clicca sul pulsante **Elimina programma** (icona del cestino) e conferma. Un programma che ha ancora studi o file non può essere rimosso; elimina prima quelli.

## Organizzazione degli studi all'interno di un programma

Con un programma selezionato, la colonna centrale elenca i suoi studi come schede con il numero di lezioni. Clicca su **Aggiungi studio** per crearne uno, oppure clicca su una scheda per espandere le sue lezioni e modificarla. Vedi [Gestione degli studi](./managing-studies.md) per i dettagli.

## Categorie di studio

Se il tuo programma ha molti studi, raggruppali in **categorie** che compaiono come schede nella pagina pubblica del programma. Clicca su **Modifica categorie** nell'intestazione di **Modifica programma** per aprire la pagina delle categorie. Vedi [Categorie di studio](./study-categories.md).

## File a livello di programma

Clicca sulla scheda **File** nel pannello del programma per allegare pacchetti, risorse e video esterni che riguardano l'intero programma -- un documento di programmazione generale, un manuale per i volontari o un video di conto alla rovescia che ogni lezione riproduce. Qualsiasi sede del programma può usarli. Vedi [Gestione di file e contenuti multimediali](./managing-files.md).

## Statistiche

Clicca sull'icona **Visualizza statistiche** accanto a **Aggiungi studio** per aprire le statistiche di download del programma. Vedi [Statistiche](./statistics.md).

## Svuotamento della cache

Le pagine pubbliche vengono memorizzate nella cache per un massimo di un'ora. Salvare un programma svuota automaticamente la cache; se una modifica non compare ancora, clicca su **Svuota cache** nell'intestazione della pagina. Un messaggio conferma **Cache svuotata**.

:::tip
Scegli un nome descrittivo per il programma e scrivi una descrizione in una riga chiara. Questa è la prima cosa che le chiese vedono quando sfogliano la libreria didattica, quindi un buon riassunto le aiuta a decidere se il programma è adatto alle loro esigenze.
:::

## Articoli correlati

- [Categorie di studio](./study-categories.md) -- Raggruppa gli studi in schede
- [Gestione degli studi](./managing-studies.md) -- Aggiungi studi al programma
- [Gestione di file e contenuti multimediali](./managing-files.md) -- File a livello di programma
