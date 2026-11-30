---
title: "Orari delle trasmissioni in diretta e configurazione in B1 Admin"
sidebar_label: "Trasmissione in diretta"
description: "Programma servizi in diretta settimanali o una tantum, imposta i tempi di chat e video anticipato, scegli cosa viene riprodotto, collega un canale YouTube e risolvi i problemi di incorporamento in B1 Admin."
---

# Trasmissione in diretta

<div class="article-intro">

La pagina Orari trasmissioni in diretta ti permette di configurare il calendario delle dirette della chiesa e l'esperienza degli spettatori attorno a ciascun servizio. Imposta servizi settimanali ricorrenti o eventi una tantum, scegli quando si apre e si chiude la chat, avvia il video in anticipo per un conto alla rovescia e scegli quale predica o URL in diretta viene riprodotto. Le schede mostrate accanto alla diretta si impostano nella pagina [Impostazioni trasmissione](./stream-settings.md), separata.

</div>

## Video di formazione {#training-video}

<YouTube id="tpEY-sEYW6A" title="Configurare la trasmissione in diretta in B1" next="Personalizzare l'app per i membri della tua chiesa in B1" nextUrl="/docs/b1-admin/settings/mobile-app" />

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Ti serve l'autorizzazione **Modifica servizi** nella sezione **Contenuti** del tuo ruolo. Vedi [Ruoli e autorizzazioni](../settings/roles-permissions.md) se non hai accesso.
- Tieni pronto il tuo ID del canale YouTube se prevedi di usare la trasmissione in diretta automatica
- Aggiungi almeno una [predica](./managing-sermons.md) o un URL di diretta permanente da usare come sorgente della trasmissione

</div>

La trasmissione in diretta si gestisce da due pagine nella sezione **Prediche** del menu di salto: **Orari trasmissioni in diretta** (**/sermons/times**) per il calendario e **Impostazioni** (**/sermons/settings**) per le schede della pagina di trasmissione.

## Gestire i servizi {#managing-services}

### Visualizzare i tuoi servizi {#viewing-your-services}

1. In B1 Admin, apri il [menu di salto](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra), espandi **Prediche** e fai clic su **Orari trasmissioni in diretta**.
2. I tuoi servizi sono elencati in una tabella con le colonne **Servizio** (il nome, con un'etichetta **Settimanale** per i servizi ricorrenti), **Orario**, **Fornitore** e **Durata**. Le colonne fornitore e durata sono solo informative: ogni servizio mostra **YouTube Live** e **60 min**, e nel modulo nessuna delle due può essere cambiata; ciò che viene effettivamente riprodotto è stabilito dal menu a discesa **Predica** descritto più sotto.
3. Passa sopra una riga e fai clic sull'icona di modifica per cambiare un servizio. Se non ne hai ancora, la pagina dice "Nessun servizio ancora. Aggiungine uno per programmare la tua diretta."

### Aggiungere un servizio {#adding-a-service}

1. Fai clic sul pulsante **Aggiungi servizio** in cima alla pagina. Il modulo **Aggiungi nuovo servizio** sostituisce la tabella.
2. In **Informazioni di base**, inserisci un **Nome servizio** (ad esempio, "Domenica mattina"). I nuovi servizi partono con il nome "Domenica mattina". Il nome è obbligatorio.
3. Imposta l'**Orario servizio** -- scegli la data e l'ora di inizio del servizio. I nuovi servizi partono alle 9:00 della prossima domenica, nel fuso orario del tuo computer. L'orario è obbligatorio.
4. Imposta **Si ripete ogni settimana** su **Sì** (**Settimanale**) per i servizi settimanali regolari, oppure su **No** (**Una tantum**) per un evento una tantum.

### Configurare le impostazioni di chat e video {#configuring-chat-and-video-settings}

5. Sotto **Impostazioni chat**, imposta **Abilita chat - Minuti prima** e **Abilita chat - Minuti dopo** -- quanti minuti prima e dopo il servizio la chat deve essere abilitata (10 per ciascuno nei nuovi servizi). Così gli spettatori possono iniziare a chattare prima dell'inizio del servizio e continuare dopo. L'orario accanto a ogni casella mostra quando la chat si apre e si chiude.
6. Sotto **Impostazioni video**, imposta **Avvia video in anticipo** ("Facoltativo: per video di conto alla rovescia o contenuti pre-servizio") -- quanti minuti prima avviare il flusso video (10 nei nuovi servizi). L'orario accanto indica quando partirà il video. La chat si apre quel numero di minuti *prima* dell'avvio anticipato del video, quindi l'orario mostrato accanto all'impostazione dei minuti prima della chat tiene conto di entrambi i valori. Ad esempio, con un servizio alle 10:00, 15 minuti di chat prima e un avvio anticipato di 5 minuti, la chat si apre alle 9:40.
7. Seleziona cosa riprodurre dal menu a discesa **Predica**:
   - **Ultima predica** (**Automatico**) -- Riproduce automaticamente la predica della tua libreria con la **Data di pubblicazione** più recente, così un servizio settimanale mostra sempre il messaggio più nuovo senza che tu debba modificarlo.
   - I tuoi [URL di diretta permanenti](#setting-up-your-youtube-live-stream), elencati subito dopo -- ognuno riproduce l'attuale diretta del tuo canale da YouTube usando il tuo ID canale. Uno nuovo si chiama **Servizio in diretta attuale** finché non lo rinomini.
   - Sotto una linea di separazione, qualsiasi predica specifica che hai già salvato.
8. Fai clic su **Salva** per programmare il servizio, oppure su **Annulla** per chiudere il modulo. Se il nome o l'orario mancano, una casella "Correggi i seguenti errori:" elenca cosa sistemare.

Per rimuovere un servizio, modificalo, fai clic su **Elimina** e conferma "Sei sicuro di voler eliminare questo servizio?".

:::info
Un servizio ricorrente avanza di una settimana alla volta una volta passato, restando alla stessa ora locale quando inizia o finisce l'ora legale. Un servizio una tantum viene rimosso automaticamente dall'elenco circa sei ore dopo l'orario di inizio, quindi non c'è nulla da ripulire dopo un evento speciale. Puoi aggiungere tutti i servizi che ti servono; i visitatori vedono il prossimo orario di servizio programmato quando accedono alla tua pagina di trasmissione.
:::

:::tip
Se la predica specifica a cui punta un servizio viene eliminata in seguito, il servizio torna a riprodurre l'ultima predica invece di non mostrare nulla.
:::

## Impostazioni della pagina di trasmissione {#streaming-page-settings}

Le schede mostrate accanto alla tua diretta -- le schede integrate **Chat** e **Preghiera** e i tuoi collegamenti personalizzati **URL esterno** -- si gestiscono nella pagina **Impostazioni** sotto **Prediche**. Vedi [Impostazioni trasmissione](./stream-settings.md) per aggiungere, riordinare ed eliminare le schede.

### Visualizzare in anteprima la diretta {#previewing-your-stream}

Nella pagina **Orari trasmissioni in diretta**, fai clic su **Visualizza la tua diretta** in cima alla pagina per aprire la tua pagina pubblica di trasmissione (`https://yourchurch.b1.church/stream`) in una nuova scheda del browser e vedere esattamente come appare agli spettatori, incluso il logo, gli orari dei servizi e le schede configurate. Vedi [Trasmissione in diretta (membri)](../../b1-church/content/live-streaming.md) per il lato dello spettatore.

## Configurare la diretta YouTube {#setting-up-your-youtube-live-stream}

Per collegare il tuo canale YouTube per la trasmissione in diretta automatica:

1. Vai su **Prediche** e fai clic su **Aggiungi predica**, quindi seleziona **Aggiungi URL di diretta permanente**. Si apre il modulo **Modifica URL di diretta permanente**.
2. Il **Fornitore video** è impostato di default su **Diretta YouTube attuale**. Inserisci il tuo **ID canale YouTube** (non l'URL del tuo canale; fai clic su **Ottieni l'ID del tuo canale** per ricevere aiuto).
3. Il titolo parte come **Servizio in diretta attuale**. Modificalo se vuoi, aggiungi una descrizione, quindi fai clic su **Salva**. Gli URL di diretta permanenti non hanno una playlist né una data di pubblicazione, e sono esclusi dal tuo feed podcast perché puntano a un lettore in diretta e non a un file multimediale.
4. In **Orari trasmissioni in diretta**, crea un servizio e seleziona il tuo URL di diretta permanente dal menu a discesa **Predica**.

:::tip
Per trovare l'ID del tuo canale YouTube, vai su YouTube Studio, apri **Impostazioni > Canale > Impostazioni avanzate** e copia il valore **ID canale** (inizia con `UC`).
:::

## Personalizzare colori e logo {#customizing-colors-and-logo}

La tua pagina di trasmissione in diretta usa le impostazioni [Aspetto](../website/appearance.md) del tuo sito web:

- Il **colore d'accento chiaro** con testo scuro viene usato per l'intestazione.
- Il **colore d'accento scuro** con testo chiaro viene usato per la barra laterale.
- Il tuo **Logo per sfondo chiaro** compare sulla pagina di trasmissione. Usa un'immagine con sfondo trasparente e proporzioni 4:1.

Per modificare questi elementi, vai su **Sito web** e poi su **Aspetto**, e aggiorna le impostazioni della tua [Tavolozza dei colori](../website/appearance.md#color-palette) e del [Logo](../website/appearance.md#logo-and-branding).

## Aggiungere conduttori della diretta {#adding-streaming-hosts}

Per dare ai membri del team l'accesso alla chat riservata agli host, oltre alla chat pubblica:

1. Nel menu di salto, scegli **Impostazioni > Ruoli**.
2. Fai clic su **Aggiungi ruolo** e seleziona **Aggiungi ruolo personalizzato**.
3. Assegna al ruolo il nome "Conduttore della diretta" e fai clic su **Salva**.
4. Fai clic sul nuovo ruolo, cerca le persone nel suo elenco membri e aggiungile (vedi [Aggiungere utenti a un ruolo](../settings/roles-permissions.md#adding-users-to-a-role)).
5. Scorri fino a **Modifica autorizzazioni**, espandi la sezione **Contenuti** e seleziona **Chat degli host**.

Quando gli host accedono alla pagina della diretta, compare una scheda privata **Chat degli host** accanto alla chat pubblica, per conversazioni riservate allo staff durante la trasmissione. Il ruolo **Amministratore contenuti** predefinito include già la **Chat degli host** insieme a **Modifica servizi** e **Modifica contenuti**.

:::info
Per maggiori dettagli sulla creazione dei ruoli e sulla gestione delle autorizzazioni, vedi [Ruoli e autorizzazioni](../settings/roles-permissions.md).
:::

## Risoluzione dei problemi {#troubleshooting}

Se la tua diretta automatica da YouTube non viene visualizzata correttamente usando l'opzione "Diretta YouTube attuale" con il tuo ID canale, prova quanto segue:

**Sintomi:**
- L'incorporamento della diretta mostra "Video non disponibile"
- La pagina si carica ma non compare alcun video
- Gli incorporamenti diretti di YouTube funzionano, ma la diretta automatica del canale no

**Soluzione:**
Controlla il tuo canale YouTube alla ricerca di dirette vecchie o programmate in futuro, ed eliminale:

1. Vai su YouTube Studio.
2. Passa a **Contenuti** e poi a **Dirette**.
3. Cerca eventuali dirette vecchie programmate o dirette future programmate.
4. Elimina queste voci di diretta vecchie o programmate.
5. Verifica di nuovo la tua pagina di trasmissione in diretta.

:::warning
L'incorporamento automatico della diretta del canale di YouTube può essere bloccato quando nel tuo canale ci sono più voci di diretta programmate o passate. Rimuovendole, YouTube può identificare correttamente e mostrare la tua diretta attuale.
:::

**Requisiti aggiuntivi:**
- La tua diretta deve essere impostata come **Pubblica** (non Non in elenco o Privata).
- Nelle impostazioni della tua diretta su YouTube deve essere consentito l'incorporamento.
- Assicurati di usare il fornitore **Diretta YouTube attuale** (con ID canale), e non il fornitore **YouTube** (con ID video).

## Articoli correlati {#related-articles}

- [Impostazioni trasmissione](./stream-settings.md) -- Scegli le schede mostrate accanto alla tua diretta
- [Gestire le prediche](./managing-sermons.md) -- Aggiungi predicazioni alla tua libreria
- [Playlist](./playlists.md) -- Organizza le predicazioni in serie
- [Trasmissione in diretta (membri)](../../b1-church/content/live-streaming.md) -- Cosa vedono gli spettatori
