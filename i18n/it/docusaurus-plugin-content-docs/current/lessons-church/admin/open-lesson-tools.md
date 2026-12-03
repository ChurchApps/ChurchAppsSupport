---
title: "Strumenti per il formato Open Lesson"
description: "Usa i costruttori OLF e OLL di Lessons.church per scrivere, caricare, visualizzare in anteprima, stampare e scaricare i feed delle sedi in formato Open Lesson e i cataloghi Open Lesson List."
---

# Strumenti per il formato Open Lesson

<div class="article-intro">

Lessons.church include due strumenti nel browser per lavorare con il formato Open Lesson senza scrivere a mano il JSON. Il **costruttore Open Lesson Format** modifica un singolo feed di una sede (le sezioni e le azioni di una lezione), mentre il **costruttore Open Lesson List** modifica il catalogo di un fornitore con programmi, studi, lezioni e collegamenti alle sedi. Le chiese raggiungono il costruttore OLF anche quando fanno clic su **Anteprima / Stampa** in un programma o su **Esporta in OLF** in una lezione.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Leggi la specifica [Open Lesson Format](./open-lesson-format.md) così da avere familiari i nomi dei campi
- Accedi a Lessons.church; gli strumenti si trovano su `lessons.church/tools/olf` e `lessons.church/tools/oll`

</div>

## Costruttore Open Lesson Format {#open-lesson-format-builder}

Apri `https://lessons.church/tools/olf`. La pagina ha tre riquadri.

### Dettagli della sede {#venue-details}

Inserisci i campi di intestazione del feed: **Nome del programma**, **Nome dello studio**, **Nome della lezione**, **Immagine della lezione** (un URL), **Descrizione della lezione** (markdown) e **Nome della sede**.

### Sezioni {#sections}

1. Fai clic su **+ Sezione**, inserisci un **Nome** e fai clic su **Salva**.
2. Nella riga della sezione, fai clic su **+ Azione**. Nel modulo dell'azione:
   - Scegli il **Tipo di azione**: **Dire**, **Fare**, **Riproduci** oppure **Nota**.
   - Facoltativamente inserisci un **Ruolo (facoltativo)**, come "Leader". Il feed registra il ruolo sulla prima azione in cui cambia.
   - Per Dire, Fare e Nota, scrivi il contenuto nell'editor markdown. Per Riproduci, inserisci un **Nome visualizzato** e aggiungi dei file.
   - Per le azioni Riproduci, fai clic su **Aggiungi file** e compila **Nome**, **URL** (il link diretto al file) e, in **Dettagli video**, le impostazioni facoltative **Miniatura**, **URL dello stream** (un link Vimeo o YouTube da riprodurre nel browser), **Ripeti video** e **Secondi** (la durata, nascosta quando il video si ripete). Salva il file e ripeti per una presentazione di diapositive.
3. Fai clic su **Salva** sull'azione. Compare sotto la sezione con il suo tipo, l'anteprima del contenuto e il numero di file.
4. Usa le frecce su e giù per riordinare sezioni e azioni. Fai clic sul nome di una sezione o di un'azione per modificarlo o eliminarlo.

### File OLF {#olf-file}

- **Carica** -- Carica nel costruttore un feed `.json` esistente dal tuo computer.
- **Scarica** -- Salva il feed attuale come `olf.json`.
- **Anteprima di stampa** -- Apre la stessa finestra di stampa usata dalle chiese, con i formati **Lessons.church**, **Codice colore** e **Script**.
- **Riproduci media** -- Esegue i file di ogni azione Riproduci in modalità Presentatore per verificare che gli URL funzionino.

Il JSON del feed attuale è mostrato sotto i pulsanti e si aggiorna mentre modifichi.

### Caricare un feed tramite URL {#loading-a-feed-by-url}

Aggiungi `?feedUrl=` seguito da un URL del feed codificato per aprire direttamente un feed ospitato, ad esempio `https://lessons.church/tools/olf?feedUrl=https%3A%2F%2Fapi.lessons.church%2Fvenues%2Fpublic%2Ffeed%2FVENUE_ID`. È ciò che fanno la voce **Esporta in OLF** nel menu **Condividi** di una lezione e il pulsante **Anteprima / Stampa** di un programma. Modificare il feed caricato non cambia la fonte; scaricalo per conservare le tue modifiche.

## Costruttore Open Lesson List {#open-lesson-list-builder}

Apri `https://lessons.church/tools/oll` per costruire il catalogo che un fornitore esterno pubblica al suo URL API.

1. Fai clic su **+ Programma** e inserisci **Id**, **Nome**, **Immagine** e **Descrizione** (markdown). Gli id devono essere unici all'interno del tuo catalogo e stabili nel tempo, perché le programmazioni delle chiese li memorizzano.
2. Nella riga del programma, fai clic su **+ Studio** e compila gli stessi quattro campi.
3. Nella riga dello studio, fai clic su **+ Lezione**. Oltre a **Id**, **Nome**, **Immagine** e **Descrizione**, una lezione ha i campi **Da portare a casa per i genitori**: **Messaggio principale**, **Versetto**, **Domanda** e **Nota facoltativa** (markdown). Lasciali vuoti se non hai nulla per i genitori.
4. Nella riga della lezione, fai clic su **+ Sede** e inserisci **Id**, **Nome** e **URL API** della sede, cioè l'indirizzo che restituisce il feed OLF di quella sede.
5. Riordina qualsiasi livello con le frecce; fai clic su un nome per modificarlo o eliminarlo.
6. Nella sezione **File OLL**, fai clic su **Scarica** per salvare `lessons.json`, oppure su **Carica** per continuare a modificare un catalogo salvato. Anche `?feedUrl=` funziona qui.

Ospita il file scaricato a un URL pubblico e fornisci alle chiese quell'URL come **URL API** del fornitore (vedi [Fornitori terzi](./third-party-providers.md)).

:::warning
Entrambi gli strumenti funzionano interamente nel tuo browser. Nulla viene salvato su Lessons.church; ricaricare la pagina elimina il lavoro non salvato, quindi scarica spesso.
:::

## Articoli correlati {#related-articles}

- [Open Lesson Format](./open-lesson-format.md) -- specifica campo per campo
- [Fornitori terzi](./third-party-providers.md) -- come una chiesa aggiunge il tuo catalogo
- [Guide per i volontari](../presenting/volunteer-guides.md) -- i formati di stampa dell'Anteprima di stampa
