---
title: "Gestire file e contenuti multimediali"
description: "Carica video, diapositive e materiali stampabili in un programma, uno studio o una lezione di Lessons.church usando pacchetti, risorse, varianti, asset e video Vimeo esterni."
---

# Gestire file e contenuti multimediali

<div class="article-intro">

Ogni video, presentazione e materiale stampabile usato da una lezione si trova nella scheda **File** di un programma, di uno studio o di una lezione. I file sono organizzati in pacchetti (lo zip che una chiesa scarica), risorse (un elemento logico come "Video della lezione 1") e le varianti e gli asset che contengono i file veri e propri. Questa guida spiega la struttura e come caricare a ogni livello.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Disporre dei permessi di amministratore per Lessons.church (vedi la [panoramica dell'amministrazione](./index.md))
- Avere i file pronti: MP4 o WebM per i video, JPEG o PNG per le diapositive, PDF per i materiali stampabili

</div>

## Aprire la scheda File

1. In **Admin**, seleziona un programma nella colonna di sinistra. Per lavorare a livello di studio o di lezione, clicca sulla scheda dello studio o sulla riga della lezione.
2. Nel pannello di destra, clicca sulla scheda **File**. L'intestazione riporta il nome dell'elemento seguito da **File** (ad esempio, "File della lezione 1").

I file allegati a livello di programma sono disponibili per ogni lezione del programma; i file a livello di studio per ogni lezione dello studio. Allega un file al livello più basso che abbia senso.

## Come sono organizzati i file

- **Pacchetto** -- Un gruppo con nome di risorse, ad esempio "Multimediali della lezione 1" o "Materiali stampabili". Lessons.church crea un file zip per ogni pacchetto, ed è quello zip che compare nell'elenco **Download** della sede nella pagina della lezione.
- **Risorsa** -- Un elemento all'interno di un pacchetto, come "Video del conto alla rovescia" o "Diapositive del versetto da memorizzare". Le azioni Riproduci e Scarica puntano alle risorse.
- **Variante** -- Una versione scaricabile di una risorsa, come l'MP4 a piena risoluzione o il PDF. Le varianti vengono offerte per il download e usate dal lettore quando non ci sono asset.
- **Asset** -- Una singola diapositiva o un singolo clip usato solo dal lettore. Una risorsa con più asset immagine viene riprodotta come presentazione nella [Modalità presentatore](../presenting/presenter-mode.md); un'azione Riproduci può puntare a un asset o a **Tutti** di essi.
- **Video esterno** -- Un video Vimeo referenziato tramite ID invece che caricato. Lessons.church lo trasmette in streaming e mantiene aggiornati i link di download.

## Aggiungere un pacchetto

1. Clicca sull'icona **+** nell'intestazione dei File (**Aggiungi pacchetto o video esterno**) e scegli **Aggiungi pacchetto**.
2. Inserisci un **Nome del pacchetto** e clicca su **Salva**.

Il pacchetto compare sotto **Pacchetti** con una riga di stato: **Nessuno zip ancora** finché non contiene file, **Ricostruzione in coda** mentre lo zip viene generato, e **Zip pronto** con la data di creazione, la dimensione e un link **Scarica** a operazione completata.

## Aggiungere una risorsa

1. Espandi un pacchetto e clicca sull'icona **Aggiungi risorsa** (+).
2. Scegli il **Pacchetto** (puoi spostare una risorsa in un altro pacchetto a questo livello o superiore), inserisci un **Nome della risorsa** e imposta **Video in loop** su **Sì** solo per i loop di sfondo che devono ripetersi finché il conduttore non passa oltre.
3. Clicca su **Salva**. La risorsa compare dentro il pacchetto.

## Aggiungere varianti e asset

Espandi una risorsa e clicca sull'icona **Aggiungi variante o asset** (+). Il menu offre:

- **Aggiungi variante (per download/lettore)** -- Apre **Modifica variante**. Inserisci un **Nome della variante** (ad esempio "PDF" o "1080p"), imposta **Nascosta** su **Sì** se il file deve essere usato dal lettore ma non elencato per il download, clicca su **Scegli file**, seleziona il file e clicca su **Salva**. Scorre la barra di avanzamento del caricamento, poi la variante viene salvata.
- **Aggiungi asset (solo per il lettore)** -- Apre **Modifica asset**. Inserisci l'**Ordine** e il **Nome dell'asset**, scegli il file e salva. Il modulo si riapre così puoi aggiungere la diapositiva successiva; clicca su **Annulla** quando hai finito.
- **Aggiungi asset in blocco** -- Apre **Aggiungi asset in blocco**. Clicca su **Scegli file**, seleziona molte immagini in una volta e clicca su **Salva**. Ogni file diventa un asset con il nome del proprio file, numerato dopo gli eventuali asset esistenti.

Clicca sul nome di una variante o di un asset per rinominarlo, sostituirne il file o eliminarlo.

:::tip
Per una presentazione, esporta le diapositive come JPEG numerati e usa **Aggiungi asset in blocco**. Lessons.church le ordina secondo l'ordine che hai scelto, quindi dai loro nomi 01, 02, 03 prima di caricarle.
:::

## Aggiungere un video esterno

1. Clicca sull'icona **+** nell'intestazione dei File e scegli **Aggiungi video esterno (Beta)**.
2. Inserisci un **Nome del video**, lascia **Fornitore** su **Vimeo**, incolla l'**ID video** Vimeo (il numero nell'URL del video) e imposta **Video in loop** se deve ripetersi.
3. Clicca su **Salva**. Il video compare sotto **Video esterni** e può essere scelto come **Risorsa** per le azioni Riproduci, dove viene trasmesso in streaming da Vimeo.

## Ricostruire uno zip

Lo zip di un pacchetto viene ricostruito in background quando cambiano i suoi file. Se una chiesa segnala un download non aggiornato, clicca sull'icona **Ricostruisci zip** (aggiorna) del pacchetto. Un messaggio conferma che la ricostruzione è in coda; di solito termina in pochi minuti.

## Eliminare

Apri un pacchetto, una risorsa, una variante o un asset e usa il relativo pulsante di eliminazione. Eliminare un pacchetto o una risorsa rimuove tutto ciò che contiene, quindi la conferma ti avvisa prima di procedere.

## Articoli correlati

- [Costruire il contenuto della sede](./sections-roles-actions.md) -- Indirizza le azioni Riproduci e Scarica verso queste risorse
- [Download e materiali](../presenting/downloads.md) -- Come le chiese vedono i pacchetti che pubblichi
- [Gestire gli add-on](./managing-add-ons.md) -- Contenuti multimediali condivisi tra tutti i programmi
