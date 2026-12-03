---
title: "Riprodurre il piano di oggi"
description: "Usa la schermata Piano di oggi su una TV FreePlay: scarica il piano di servizio attuale, premi Avvia piano, scopri come si aggiorna e disattiva la Modalità piano quando hai finito."
---

# Riprodurre il piano di oggi

<div class="article-intro">

Quando una TV segue un tipo di piano di B1 Admin, in cima alla barra laterale compare la voce **Piano di oggi**. Apre la schermata di download del piano, dove FreePlay scarica i contenuti multimediali del piano attuale e un volontario preme **Avvia piano** quando inizia la classe. Questa pagina descrive quella schermata, come il piano resta aggiornato e come smettere di seguire un piano.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Abbina la TV a un tipo di piano in B1 Admin. Vedi [Associare il dispositivo](./device-pairing.md)
- Assicurati che in B1 Admin sia programmato un piano per quel tipo di piano

</div>

## La schermata Piano di oggi

Seleziona **Piano di oggi** in cima alla barra laterale. FreePlay carica il piano attuale per il tipo di piano della TV e mostra:

- L'immagine di copertina del piano, quando ne ha una
- Il **titolo** del piano (oppure **Piano di servizio** se non ne ha uno) e la sua **data del servizio**
- **Download elemento X di Y** mentre i file del piano vengono salvati sulla TV
- Il pulsante **Avvia piano** non appena tutti i file sono scaricati
- Il numero di versione di FreePlay in piccolo sotto

La barra laterale resta nascosta mentre questa schermata è aperta, così il piano occupa tutta la TV. Premi **Indietro** per aprirla.

:::tip
FreePlay scarica anche il piano attuale in background ogni volta che l'app si avvia, quindi di solito i file sono già pronti quando apri **Piano di oggi**.
:::

## Avviare la riproduzione

1. Attendi che compaia **Avvia piano**.
2. Premi **Seleziona** sul telecomando.
3. Il lettore si apre con gli elementi del piano in ordine. Usa il telecomando come descritto in [Riprodurre i contenuti](../content-providers/playing-content.md). Premi **Su** per saltare a un elemento qualsiasi, e **Indietro** per tornare alla schermata di download del piano.

## Come il piano resta aggiornato

- Mentre la schermata **Piano di oggi** è aperta, FreePlay controlla di nuovo il piano ogni ora e scarica ciò che è cambiato.
- Ogni settimana, quando B1 Admin ha un nuovo piano attuale per il tipo di piano, la TV lo recupera da sola. Non serve riabbinare la TV.
- I piani scaricati sono elencati anche in **Impostazioni > Download**, così puoi riprodurne di nuovo uno o eliminarlo. Vedi [Download e memoria](../getting-started/downloads-and-storage.md).

## Se il piano non si carica

- **Impossibile caricare il piano** con **Assicurati che sia programmato un piano per questo tipo di piano** significa che B1 Admin non ha un piano attuale per quel tipo di piano. Programmane uno, poi seleziona **Riprova**.
- **Offline: l'accesso a internet non è al momento disponibile** significa che la TV non riesce a raggiungere internet. Se il piano era stato scaricato in precedenza, premi **Avvia** per riprodurlo comunque. Vedi [Risoluzione dei problemi di FreePlay](../getting-started/troubleshooting.md#the-tv-says-offline-internet-access-is-currently-unavailable).

## Collegare B1.Church come provider {#connecting-b1church-as-a-provider}

Il provider di contenuti B1.Church offre lo stesso piano attuale senza il flusso con codice di abbinamento:

1. Apri **Impostazioni > Provider** e seleziona **B1.Church**.
2. Segui i passaggi **Collega a B1.Church** sullo schermo (scansiona il codice QR oppure visita l'indirizzo mostrato, e inserisci il codice). Vedi [Collegarsi ai provider](../content-providers/connecting-providers.md#device-flow-authentication-qr-code).
3. Se l'approvazione in B1 Admin assegna anche un tipo di piano a questa TV, FreePlay mostra **Collegato!** e apre la schermata di download del piano. Da quel momento **Piano di oggi** compare nella barra laterale.

Una volta collegato B1.Church, la sua schermata **Impostazioni provider** ha un interruttore **Scarica automaticamente la lezione di oggi** (*Usa questo provider come fonte della lezione di oggi e scarica in anticipo i file*). Attivandolo, B1.Church diventa la fonte di **Piano di oggi** e scarica subito il piano attuale. Questo interruttore compare solo per B1.Church, perché è l'unico provider della TV in grado di fornire un piano.

## Disattivare la Modalità piano

Sulla TV non c'è un pulsante per annullare l'abbinamento della Modalità piano; la riga **Abbina a un calendario** in **Impostazioni** continua a mostrare **Non abbinato** mentre la TV segue un piano. Per smettere di seguire un piano:

- **In B1 Admin**, rimuovi lo schermo da **Profilo > Dispositivi**. La TV smette di ricevere i piani per quel tipo di piano.
- **Sulla TV**, se B1.Church è collegato come provider, apri **Impostazioni > Provider > B1.Church** e disattiva **Scarica automaticamente la lezione di oggi**. FreePlay dimentica il piano attuale e **Piano di oggi** scompare dalla barra laterale.
- **Abbina la TV a un calendario**. Una TV abbinata a un calendario si apre sempre sul lettore programmato. Vedi [Abbinare uno schermo](../scheduled-mode/pairing-a-screen.md).

## Articoli correlati

- **[Associare il dispositivo](./device-pairing.md)** - Abbina la TV a un tipo di piano con il codice di quattro lettere
- **[Riprodurre i contenuti](../content-providers/playing-content.md)** - Comandi del telecomando durante la riproduzione
- **[Programmare il calendario](../scheduled-mode/scheduling-the-calendar.md)** - Riproduci il piano attuale a un orario stabilito senza che nessuno prema Avvia
