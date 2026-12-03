---
title: "Sfogliare le predicazioni sul tuo sito B1.church"
sidebar_label: "Predicazioni"
description: "Sfoglia e guarda le predicazioni registrate della biblioteca della tua chiesa sul sito B1.church, raggruppate in serie o playlist. Non serve effettuare l'accesso."
---

# Predicazioni

<div class="article-intro">

La pagina Predicazioni ti permette di sfogliare e guardare le predicazioni registrate della tua chiesa. La biblioteca delle predicazioni viene mostrata con l'aspetto e il layout che la tua chiesa ha configurato, quindi avrà lo stile del marchio della chiesa.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Non serve effettuare l'accesso per vedere le predicazioni. La pagina Predicazioni è accessibile a tutti.
- La tua chiesa deve aver aggiunto i contenuti delle predicazioni tramite il proprio portale di amministrazione.

</div>

## Sfogliare le predicazioni sul sito {#browsing-sermons-on-the-website}

1. Vai alla pagina **Predicazioni** dalla navigazione del sito della tua chiesa.
2. La pagina si apre su **Playlist**: una scheda per ogni serie di predicazioni della tua chiesa, con la sua immagine e il titolo.
3. Clicca su una playlist per vedere le predicazioni che contiene, ciascuna con la sua immagine e il titolo.
4. Clicca su una predicazione per riprodurla nella pagina (una predicazione senza link video apre i suoi dettagli senza lettore).

I pulsanti sopra l'elenco (**Playlist**, poi il nome della playlist, poi il titolo della predicazione) ti riportano indietro di un passo. La tua chiesa può scegliere altri layout per la sua pagina delle predicazioni -- una griglia o un elenco di predicazioni, oppure l'ultima predicazione in evidenza in cima -- con un pulsante **Indietro** dopo che ne hai riprodotta una. Le predicazioni possono essere video ospitati su piattaforme come YouTube, Vimeo o Facebook.

Ogni predicazione ha anche una sua pagina all'indirizzo `/sermons/` seguito dall'ID della predicazione, che puoi condividere o aggiungere ai segnalibri. Mostra il video (o un lettore audio per una predicazione solo audio), il nome della serie, il titolo, la data e la descrizione. Sotto il lettore, **Condividi** invia l'indirizzo della pagina ("Link copiato negli appunti" se il dispositivo non può condividere), e una predicazione con un **URL del file audio** mostra anche **Scarica audio**, che salva il file audio con il titolo della predicazione in un solo clic, anche quando l'audio è ospitato dal tuo servizio podcast anziché caricato su B1.

Per raggiungere sempre la predicazione più recente, usa `/sermons/latest` sul sito della tua chiesa (ad esempio, `https://yourchurch.b1.church/sermons/latest`). Apre la pagina della predicazione con la data di pubblicazione più recente, così lo stesso link resta aggiornato ogni settimana. Se la tua chiesa non ha ancora predicazioni, apre invece la pagina Predicazioni.

Una predicazione senza una propria immagine mostra invece l'immagine della sua serie (playlist), nella sua pagina, nelle anteprime dei link quando la pagina viene condivisa e nel portale membri.

:::info Feed podcast
Le predicazioni della tua chiesa sono pubblicate anche come feed podcast (RSS). Le app per podcast e i lettori di feed possono trovarlo da una qualsiasi pagina di predicazione. Il personale lo configura in [Feed podcast](../../b1-admin/sermons/podcast-feed.md).
:::

## Predicazioni nel portale membri {#sermons-in-the-member-portal}

La schermata **Predicazioni** del portale membri (`/mobile/sermons`) è organizzata come un'unica pagina divisa in sezioni:

- **Guarda l'ultima** in cima apre la predicazione più recente. Quando la tua chiesa è in diretta, diventa **Guarda in diretta** e apre la [diretta streaming](./live-streaming.md).
- **Ultima** -- la predicazione più recente, con la sua immagine, la serie, la data e la durata.
- **In diretta** -- mostrata quando una diretta è in corso o inizia entro le prossime 24 ore, con l'orario del prossimo culto. Toccala per aprire la diretta.
- **Righe In diretta** -- mostrano la descrizione della predicazione del culto con un badge rosso **In diretta** mentre è in onda, oppure "Prossimo culto ·" e l'orario altrimenti.
- **Recenti** -- le tre predicazioni successive. Tocca **Tutte le predicazioni** per vederle tutte, filtrarle per anno con le pillole degli anni (mostrate quando ci sono più anni; **Tutti** rimuove il filtro) o cercare nei titoli e nelle descrizioni di tutti gli anni ("Nessuna predicazione corrisponde alla tua ricerca." quando non ce n'è nessuna).
- **Serie** -- le tre serie più recenti della tua chiesa, con il numero di predicazioni di ciascuna. Tocca **Tutte le serie** per l'elenco completo, oppure tocca una serie per aprirla: la pagina della serie mostra quante predicazioni contiene ed elenca le predicazioni dalla più recente, così l'ultima è in cima. **Riproduci dall'inizio** apre la prima predicazione (la più vecchia) della serie, così puoi seguire un ciclo di insegnamenti in ordine.

Tocca una predicazione per aprirla. Il nome della serie sotto il titolo è un link alla serie. Tocca l'immagine o **Guarda la predicazione** per riprodurla, **Condividi** per inviare il link del video (oppure l'indirizzo della pagina per una predicazione solo audio -- "Link copiato negli appunti" se il dispositivo non può condividere), oppure **Apri link** per aprire il video sul sito di origine (disattivato quando non c'è un link video). Una predicazione con un **URL del file audio** mostra anche **Ascolta**, che riproduce l'audio direttamente nell'app, e **Scarica audio**, che salva l'episodio sul telefono; le predicazioni solo audio sono contrassegnate **Audio** negli elenchi. Se la tua chiesa pubblica le prediche come podcast, un amministratore può importare gli episodi come predicazioni audio con l'[Importazione in blocco](../../b1-admin/sermons/bulk-import.md#importing-podcast-episodes), così il podcast viene riprodotto direttamente nella scheda Predicazioni. Riprodurre il video interrompe l'audio e viceversa. Più in basso trovi una sezione **Info** con la descrizione e un elenco **In questa serie** con fino a tre altre predicazioni della serie, con un link **Tutte della serie**.

:::tip
Se cerchi una trasmissione in diretta anziché una predicazione registrata, consulta la pagina [Dirette streaming](./live-streaming.md).
:::

## Disponibilità {#availability}

La pagina Predicazioni è disponibile quando la tua chiesa ha aggiunto i contenuti delle predicazioni tramite il proprio portale di amministrazione. Se non vedi un collegamento **Predicazioni** nella navigazione della tua chiesa, potrebbe non essere ancora stata configurata questa funzionalità. Contatta l'amministratore della tua chiesa per maggiori informazioni.
