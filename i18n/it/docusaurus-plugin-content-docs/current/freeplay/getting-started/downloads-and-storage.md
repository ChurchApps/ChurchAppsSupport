---
title: "Scaricamenti e memoria"
description: "Vedere cosa ha salvato FreePlay su una TV, riprodurre o eliminare i download dalle Impostazioni, e capire come FreePlay libera spazio da solo quando la memoria scarseggia."
---

# Scaricamenti e memoria

<div class="article-intro">

Tutto ciò che FreePlay riproduce offline si trova nella memoria della TV. La schermata **Download** nelle **Impostazioni** elenca le lezioni e le cartelle che avete salvato, vi permette di riprodurle di nuovo senza connessione e di eliminarle per liberare spazio. FreePlay elimina anche da sola i download vecchi quando il dispositivo si riempie.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Installate FreePlay e avviatelo. Vedere [Per iniziare](./index.md)
- Scaricate prima qualcosa, ad esempio una lezione da un provider. Vedere [Sfogliare e scaricare i contenuti](../content-providers/browsing-content.md)

</div>

## Aprire la schermata Download

1. Aprite **Impostazioni** in fondo alla barra laterale.
2. Selezionate **Download** (la riga dice **Riproduci o elimina i contenuti salvati su questo dispositivo**).

La schermata **Download** mostra una griglia di schede, tre per riga. Ogni scheda ha un'immagine di copertina (oppure un'icona di download quando non c'è un'immagine), un titolo e una descrizione quando presente. Il download più recente compare per primo.

Se su questa TV non è stato salvato nulla, la schermata dice **Nessun download ancora**.

## Cosa è elencato qui

La schermata Download elenca i contenuti che avete salvato di proposito:

- **Download dai provider** -- Una lezione o una cartella scaricata con il pulsante **Download** da un content provider
- **Piani** -- Il piano di servizio corrente scaricato in [Modalità Piano](../plan-mode/index.md)

Due tipi di file salvati vengono gestiti altrove e non compaiono in questo elenco:

- **Contenuti programmati** -- File che una TV in [Modalità programmata](../scheduled-mode/index.md) scarica per il suo calendario. FreePlay li aggiunge e li rimuove da solo quando il calendario cambia
- **Diapositive degli annunci** -- Gestite dalle **Impostazioni provider** del provider. Vedere [Annunci](../content-providers/announcements.md)

:::info
FreePlay controlla ogni download quando si apre la schermata. Se alcuni dei file di un download mancano dalla memoria, quel download viene tolto dall'elenco. Scaricatelo di nuovo dal provider per recuperarlo.
:::

## Riprodurre un download

1. Evidenziate una scheda con il telecomando e premete **Seleziona**.
2. Il lettore si apre e riproduce il contenuto dalla memoria, quindi funziona anche senza connessione a internet.
3. Premete **Indietro** per tornare alla schermata **Download**.

Vedere [Riprodurre i contenuti](../content-providers/playing-content.md) per i comandi del telecomando durante la riproduzione.

## Eliminare un download

1. Evidenziate la scheda che volete rimuovere. Nell'angolo in alto a destra compare un'icona del cestino.
2. Spostatevi sull'icona del cestino e premete **Seleziona**. Potete anche tenere premuto **Seleziona** sulla scheda.
3. I file del download vengono rimossi subito e la scheda scompare. Non c'è alcun passaggio di conferma.

Una lezione eliminata può essere scaricata di nuovo dal suo provider in qualsiasi momento.

## Come FreePlay libera spazio da solo

Quando lo spazio libero scende sotto circa 500 MB, FreePlay rimuove i download che non riproducete da più tempo, finché non tornano liberi circa 1 GB. Rimuove lezioni intere, mai metà di una lezione, e non rimuove mai la lezione che sta scaricando in quel momento.

Questo controllo viene eseguito ogni volta che FreePlay avvia un nuovo download, anche quando una TV in Modalità programmata recupera i contenuti del suo calendario. Una TV abbinata a un calendario può quindi eliminare i vecchi download dei provider per fare spazio a ciò che è programmato.

:::warning
Una TV in Modalità programmata smette di scaricare i contenuti del calendario quando sono liberi meno di circa 300 MB e non si può rimuovere nient'altro. In FreePlay Admin, una schermata del genere mostra **N file mancanti**. Eliminate i download che non vi servono più, oppure passate a un dispositivo con più memoria. Vedere [Scegliere un dispositivo](./choosing-a-device.md).
:::

## Controllare lo spazio libero

FreePlay non mostra i dati della memoria sulla TV. Li mostrano le impostazioni del dispositivo, ad esempio in **Impostazioni > My Fire TV > Info** su una Fire TV.

Per una TV abbinata a un calendario, anche FreePlay Admin mostra la memoria. Aprite la schermata dalla pagina **Schermi** e guardate **Memoria** nella sezione **Dispositivo**, che riporta **N GB liberi**. Vedere [Gestire schermi e gruppi](../scheduled-mode/managing-screens.md).

## Articoli correlati

- **[Sfogliare e scaricare i contenuti](../content-providers/browsing-content.md)** -- Scaricate le lezioni prima di domenica
- **[Scegliere un dispositivo](./choosing-a-device.md)** -- Perché la dimensione della memoria conta quando acquistate un dispositivo
- **[Riproduzione programmata sulla TV](../scheduled-mode/scheduled-playback.md)** -- Come una TV abbinata scarica la settimana successiva
