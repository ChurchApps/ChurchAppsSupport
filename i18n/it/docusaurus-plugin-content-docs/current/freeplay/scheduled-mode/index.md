---
title: "Modalità pianificata"
description: "Configurare le TV FreePlay per riprodurre playlist su calendario da FreePlay Admin: avvio e arresto automatici, anche con cali del Wi-Fi."
---

# Modalità pianificata

<div class="article-intro">

La Modalità pianificata permette a una TV FreePlay di funzionare da sola. Crei playlist e le inserisci in un calendario in **FreePlay Admin** all'indirizzo [admin.freeplay.church](https://admin.freeplay.church). Ogni TV abbinata a quel calendario scarica la settimana successiva e riproduce ciò che è in programma, secondo l'orologio, senza che nessuno prema Avvia. Poiché i file sono già scaricati, la riproduzione prosegue anche se il Wi-Fi cade.

</div>

:::tip
FreePlay Admin usa il tuo accesso ChurchApps, lo stesso che usi per B1 Admin. Non c'è nessun account separato da creare. Vedi [Orientarsi in FreePlay Admin](./getting-around-freeplay-admin.md) per l'accesso e per orientarsi tra le pagine.
:::

## Come funziona nel complesso

FreePlay Admin ha quattro pagine principali, elencate in alto nel sito:

- **[Schermi](./managing-screens.md)** - Le TV che hai abbinato, il loro stato e i **gruppi di schermi** a cui appartengono. Gli schermi di un gruppo condividono un unico calendario e un unico loop predefinito
- **[Playlist](./building-playlists.md)** - Loop di immagini e video che scegli dai tuoi provider di contenuti
- **[Calendario](./scheduling-the-calendar.md)** - Cosa riproduce ciascun gruppo di schermi, e quando
- **[Provider](./building-playlists.md#connecting-providers)** - Le fonti di contenuti da cui le tue playlist attingono. Ne colleghi ciascuna una sola volta per l'intera chiesa

Quando non è programmato nulla, gli schermi di un gruppo riproducono il suo **loop predefinito**. Se il gruppo non ha un loop predefinito, gli schermi restano spenti.

## In cosa differisce dalla modalità piano

- **[Modalità piano](../plan-mode/index.md)** segue un tipo di piano di servizio da B1 Admin. Qualcuno preme **Avvia piano** sulla TV, e la lezione parte in quel momento
- **La modalità pianificata** segue un calendario. I contenuti iniziano e finiscono agli orari che imposti, quindi funziona bene per la segnaletica nell'atrio, i loop di annunci e le aule in cui la lezione deve essere già visibile prima che qualcuno entri

Una voce del calendario può comunque riprodurre un piano di servizio. Scegli il tipo di piano sotto **Piani di servizio** quando aggiungi una programmazione, e lo schermo riproduce il piano attualmente attivo in B1 Admin in quella settimana. Questo include le lezioni di GO! Curriculum, anche quelle che hai personalizzato nel piano. Lo schermo usa l'accesso a GO! Curriculum collegato al ministero del tipo di piano in B1 Admin, oppure la connessione a GO! Curriculum della chiesa se il ministero non ne ha una.

## Per iniziare {#getting-started}

Finché non avrai completato ciascuno di questi passaggi, la pagina **Schermi** mostra una lista di controllo **Per iniziare** con un collegamento per ogni passo:

1. **Collega un provider** - Collega Dropbox, OneDrive, Lessons.church o un'altra fonte nella pagina **Provider**
2. **Crea una playlist** - Scegli immagini e video da un provider
3. **Inseriscila nel calendario** - Decidi cosa riprodurre e quando, oppure imposta un loop predefinito per il gruppo
4. **Abbina uno schermo** - Inserisci il codice di quattro lettere mostrato sulla TV

Clicca su **Nascondi** per chiudere la lista di controllo.

:::tip
Premi **Ctrl+K** (**⌘K** su un Mac), premi **/**, oppure clicca sulla casella di ricerca nell'intestazione, per aprire la barra dei comandi. Da lì puoi andare su qualsiasi pagina o avviare un'azione come **Abbina schermo**, **Aggiungi playlist** o **Aggiungi programmazione**. Vedi [Orientarsi in FreePlay Admin](./getting-around-freeplay-admin.md#the-command-palette).
:::

## In questa sezione

- **[Orientarsi in FreePlay Admin](./getting-around-freeplay-admin.md)** - Accedi, trova le quattro pagine e usa la barra dei comandi
- **[Abbinare uno schermo](./pairing-a-screen.md)** - Mostra il codice sulla TV e abbinalo in FreePlay Admin
- **[Gestire schermi e gruppi](./managing-screens.md)** - Controlla stato e download, e organizza gli schermi in gruppi
- **[Collegare i provider e creare playlist](./building-playlists.md)** - Collega le fonti di contenuti e crea loop di immagini e video
- **[Programmare il calendario](./scheduling-the-calendar.md)** - Decidi cosa riprodurre e quando, e cosa succede quando termina in anticipo
- **[Riproduzione pianificata sulla TV](./scheduled-playback.md)** - Cosa fa la TV da sola, e come usare il telecomando durante la riproduzione
