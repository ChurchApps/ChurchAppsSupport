---
title: "File"
description: "Carica, sfoglia e gestisci immagini e documenti per il sito web della tua chiesa in B1 Admin, incluso il collegamento di un archivio esterno per avere più spazio."
---

# File

<div class="article-intro">

La pagina File è il deposito centrale di tutti i contenuti multimediali e i documenti usati sul sito web della tua chiesa. Da qui puoi caricare, sfogliare e gestire ogni immagine, documento e file multimediale di cui il sito ha bisogno.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Completa la [configurazione iniziale](./initial-setup.md) del tuo sito
- Ottimizza le immagini prima di caricarle, per tempi di caricamento più rapidi delle pagine
- Prepara i tuoi file in formati web comuni (PNG, JPG, PDF, ecc.)

</div>

## Caricare file {#uploading-files}

1. In B1 Admin, apri il [menu di salto](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra), espandi **Sito web** e fai clic su **File**.
2. Fai clic su **Carica file** in cima alla pagina, oppure su **Scegli file** nel pannello **Carica file** a destra, e seleziona uno o più file dal tuo computer.
3. I file vengono caricati non appena li selezioni, uno dopo l'altro (una barra di avanzamento mostra il file in invio), e compaiono nella tabella dei file. Se un caricamento fallisce, per esempio perché lo spazio di archiviazione è pieno, il caricamento si interrompe lì con il nome del file e il motivo; i file già inviati restano nella tabella e quelli rimanenti restano in elenco, così puoi riprovare. Un singolo file può arrivare fino a 25 MB; uno più grande viene rifiutato con un errore di caricamento.

Il pannello Carica file mostra anche quanto spazio di archiviazione stai usando. Sono forniti gratuitamente 100 MB; quando sono esauriti, i pulsanti di caricamento vengono nascosti finché non elimini dei file o non aggiungi spazio. Per ottenerne di più, collega il tuo Google Drive, Dropbox o bucket compatibile con S3 nelle **Impostazioni**, nella sezione **Archiviazione file**. I file vanno allora sul tuo account collegato, e il pannello mostra **Archiviato nel tuo account collegato**.

:::tip
Per i risultati migliori, ottimizza le immagini prima di caricarle. Dimensioni dei file più piccole fanno caricare più rapidamente il sito ai visitatori. Strumenti come TinyPNG o Squoosh possono comprimere le immagini senza una perdita di qualità evidente.
:::

## Sfogliare i file {#browsing-files}

La tabella dei file elenca ogni file caricato con il suo **Nome** e la sua **Dimensione**. Fai clic sul nome di un file per aprirlo in una nuova scheda. Dai ai file nomi chiari e descrittivi prima di caricarli, così il team può trovarli rapidamente.

## Usare i file nel sito {#using-files-on-your-website}

1. Trova il file nella tabella dei file.
2. Fai clic su **Copia collegamento** per copiare l'URL del file (il pulsante cambia in **Link copiato**). Puoi incollare questo URL negli elementi immagine, nei collegamenti di download o in qualsiasi altro punto che accetti l'URL di un file.
3. I file caricati qui sono disponibili per tutte le pagine del sito e per tutti i blocchi di contenuto.

:::info
Quando costruisci le pagine in [Gestire le pagine](./managing-pages.md), puoi fare riferimento a qualsiasi file caricato qui tramite il suo URL. Così tutti i tuoi contenuti multimediali restano organizzati in un unico punto centrale.
:::

## Eliminare file {#deleting-files}

1. Trova il file che vuoi rimuovere nella tabella dei file.
2. Fai clic su **Elimina** accanto ad esso e conferma per rimuoverlo in modo permanente dalla tua libreria.
3. Assicurati che il file non sia attualmente usato in nessuna pagina prima di eliminarlo, perché così si romperebbero i collegamenti o le immagini che lo richiamano.

:::warning
I file eliminati non possono essere recuperati. Verifica due volte che un file non sia più usato in nessuna pagina prima di rimuoverlo.
:::

## Passaggi successivi {#next-steps}

- [Gestire le pagine](./managing-pages.md) -- Aggiungi i file caricati alle pagine del sito
- [Aspetto](./appearance.md) -- Personalizza il tema visivo del sito
