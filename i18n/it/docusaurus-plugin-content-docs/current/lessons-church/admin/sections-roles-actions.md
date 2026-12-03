---
title: "Costruire il contenuto delle sedi"
description: "Aggiungi sezioni, ruoli e azioni Dire, Fare, Riproduci, Scarica, Nota o Componente aggiuntivo a una sede di Lessons.church, copia le sezioni tra le sedi e allega contenuti multimediali alle azioni Riproduci."
---

# Costruire il contenuto delle sedi

<div class="article-intro">

Una sede è una versione per fascia d'età di una lezione, e il suo contenuto è un albero di sezioni, ruoli e azioni. Questa pagina è dove scrivi la lezione vera e propria: cosa dice il conduttore, cosa fanno i bambini, quale video viene riprodotto. Si apre dalla scheda **Sedi** di una lezione in **Gestione programmi**.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- [Crea la lezione](./managing-lessons.md) e aggiungi almeno una sede
- Carica prima, nella scheda **File**, eventuali video, diapositive o materiali stampabili che la lezione userà, così saranno disponibili da selezionare quando aggiungi le azioni Riproduci (vedi [Gestione di file e contenuti multimediali](./managing-files.md))

</div>

## Aprire la pagina della sede

1. In **Amministrazione**, seleziona il programma, fai clic sullo studio e fai clic sulla lezione per aprirne il pannello.
2. Fai clic sulla scheda **Sedi** e fai clic sul nome della sede.
3. Il titolo della pagina mostra la lezione e la sede (ad esempio, "Lezione 1: Elementari"). Il riquadro **Struttura della lezione** elenca le sezioni, con sotto rientrati i loro ruoli e, sotto ciascun ruolo, le sue azioni.

Fai clic su una sezione, un ruolo o un'azione per aprire il suo modulo di modifica sopra l'albero.

## Come si incastrano i pezzi

- **Sezione** -- Un blocco di tempo di classe come "Benvenuto", "Lode", "Racconto biblico" o "Gruppo piccolo". Le sezioni compaiono come schede nella pagina della lezione e come schede nell'app B1.
- **Ruolo** -- Chi agisce all'interno di una sezione, come "Conduttore", "Accoglienza" o "Conduttore del gruppo piccolo". I ruoli raggruppano le azioni sotto di sé e ne stabiliscono l'ordine. I nomi dei ruoli non vengono stampati nella pagina pubblica della lezione né nell'app B1; le chiese li vedono nella pagina **Personalizza lezione**, dove possono rimuovere in una volta sola tutte le azioni di un ruolo. Quando conta, rendi chiare le prime parole di un'azione Dire o Fare, così si capisce chi agisce.
- **Azione** -- Una singola istruzione. Il suo **Tipo di azione** controlla come viene mostrata e se ha un contenuto multimediale allegato.

Ogni livello ha un numero **Ordine**. I numeri più bassi vengono prima. I nuovi elementi ricevono automaticamente il numero successivo.

## Aggiungere una sezione

1. Fai clic sul pulsante **+** nell'intestazione della pagina e scegli **Crea nuova sezione**.
2. Compila il modulo **Crea sezione**:
   - **Ordine** -- Posizione tra le sezioni della sede.
   - **Nome sezione** -- Obbligatorio. Tienilo breve: diventa l'etichetta di una scheda sui telefoni.
   - **Materiali necessari** -- Facoltativo. Mostrato come **Materiali:** sotto il nome della sezione, così i volontari possono raccogliere il necessario.
3. Fai clic su **Salva**. Un modulo **Crea ruolo** si apre subito per la nuova sezione.

Per modificare una sezione in seguito, fai clic sul suo nome nell'albero. Il modulo di modifica ha gli stessi campi più un pulsante di eliminazione (cestino).

## Copiare una sezione da un'altra sede

Se la sede per la scuola materna ha bisogno dello stesso blocco "Lode" della sede per le elementari, copialo invece di riscriverlo.

1. Fai clic sul pulsante **+** nell'intestazione e scegli **Copia sezione esistente**.
2. In **Copia sezione da**, scegli la **Sede** di origine (un'altra sede di questa lezione) e la **Sezione** da copiare.
3. Fai clic su **Copia sezione**. La sezione, i suoi ruoli e le sue azioni vengono duplicati in questa sede.

## Aggiungere un ruolo

1. Fai clic sull'icona **Aggiungi ruolo** (+) su una riga di sezione, oppure salva una nuova sezione.
2. Inserisci l'**Ordine** e il **Nome ruolo** (ad esempio, "Conduttore").
3. Fai clic su **Salva**. Un modulo **Crea azione** si apre per il nuovo ruolo.

I ruoli sono per sezione. Una lezione che ha un "Conduttore" in ogni sezione ha un ruolo Conduttore in ciascuna.

## Aggiungere azioni

1. Fai clic sull'icona **Aggiungi azione** (+) su una riga di ruolo.
2. Scegli il **Tipo di azione**:

   | Tipo | Cosa vedono i volontari | Contenuto |
   |---|---|---|
   | **Dire** | Un copione in stile fumetto da leggere o parafrasare | Testo Markdown |
   | **Fare** | Un'istruzione o un'attività | Testo Markdown |
   | **Nota** | Contesto o un promemoria, non letto ad alta voce | Testo Markdown |
   | **Riproduci** | Un elemento multimediale cliccabile che apre un video o una diapositiva, e una diapositiva in Modalità presentazione | Un file scelto da **Risorsa** |
   | **Scarica** | Niente all'interno della sezione; il pacchetto che contiene il file viene offerto nell'elenco **Download** della sede | Un file scelto da **Risorsa** |
   | **Componente aggiuntivo** | Si riproduce come un'azione Riproduci | Un elemento della libreria condivisa dei [componenti aggiuntivi](./managing-add-ons.md) |

3. Per **Dire**, **Fare** e **Nota**, scrivi il contenuto nell'editor Markdown. Il contenuto è obbligatorio.
4. Per **Riproduci** e **Scarica**, scegli una **Risorsa**. L'elenco è raggruppato in **Lezione**, **Studio** e **Programma** e include sia le risorse caricate sia i video esterni (Vimeo). Se la risorsa ha degli asset (singole diapositive), compare un menu **Asset**; scegline uno oppure lascialo su **Tutti** per riprodurli tutti in ordine. Il testo visualizzato dell'azione viene compilato con il nome della risorsa; puoi cambiarlo.
5. Per **Componente aggiuntivo**, scegli il **Componente aggiuntivo**. Il suo nome diventa il testo visualizzato.
6. Fai clic su **Salva**. Si apre un altro modulo **Crea azione** così puoi continuare ad aggiungere allo stesso ruolo; fai clic su **Annulla** quando hai finito.

:::tip
Lessons.church converte le azioni in tipi minuscoli (`say`, `do`, `note`, `play`) nel feed pubblico, e le azioni Componente aggiuntivo diventano `play`. Le azioni Scarica non compaiono affatto nella sezione; alimentano soltanto l'elenco Download.
:::

## Riordinare ed eliminare

- Cambia il campo **Ordine** di un elemento qualsiasi e salva per spostarlo. I numeri non devono essere consecutivi.
- Apri un elemento e fai clic sul pulsante di eliminazione (cestino) per rimuoverlo. Eliminare una sezione rimuove i suoi ruoli e le sue azioni.

## Pubblicare le modifiche

Le pagine pubbliche delle lezioni sono memorizzate nella cache. Dopo una modifica, fai clic su **Svuota cache** nell'intestazione della pagina perché la modifica compaia subito su lessons.church. Salvare un elemento svuota anche la cache per te.

## Articoli correlati

- [Gestione delle lezioni](./managing-lessons.md) -- Dettagli della lezione e sedi
- [Gestione di file e contenuti multimediali](./managing-files.md) -- Carica i file che usano le azioni Riproduci e Scarica
- [Gestione dei componenti aggiuntivi](./managing-add-ons.md) -- Canti di lode e giochi condivisi per le azioni Componente aggiuntivo
- [Visualizzazione delle lezioni](../browsing/viewing-lessons.md) -- Come si presenta la sede completata a una chiesa
