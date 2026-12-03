---
title: "Gestire schermi e gruppi"
description: "Verificare quali TV FreePlay sono online e pronte per la domenica, modificare le impostazioni e creare gruppi con un calendario condiviso in FreePlay Admin."
---

# Gestire schermi e gruppi

<div class="article-intro">

La pagina **Schermi** di FreePlay Admin elenca ogni TV abbinata alla vostra chiesa, con ciò che sta riproducendo in questo momento e se è pronta per la domenica. Qui gestite anche i **gruppi di schermi**. Gli schermi dello stesso gruppo condividono un unico calendario e un'unica playlist predefinita.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Accedete a FreePlay Admin all'indirizzo [admin.freeplay.church](https://admin.freeplay.church)
- [Abbinate almeno uno schermo](./pairing-a-screen.md)

</div>

## La pagina Schermi

In alto, tre numeri vi danno un rapido quadro della situazione:

- **Online ora** -- Schermi che hanno effettuato l'accesso negli ultimi 15 minuti
- **Pronti per la domenica** -- Quanti schermi programmati hanno scaricato tutto fino alla prossima domenica
- **Richiede attenzione** -- Schermi offline o con file mancanti

Il sottotitolo sotto il titolo della pagina riassume il tutto, ad esempio **4 schermi in 2 gruppi · Chiesa Centrale**.

Più sotto, usate **Cerca schermi** per trovare uno schermo per etichetta, gruppo o contenuto in riproduzione. I filtri a chip restringono l'elenco a **Tutti**, **Programmati**, **Manuali**, **Richiede attenzione** oppure a un singolo gruppo. Passate dalla vista **Tabella** alla vista **Griglia** con il selettore a destra; FreePlay Admin ricorda la vostra scelta in questo browser.

Ogni schermo mostra:

- **Etichetta** -- Il nome che gli avete dato, con sotto il modello del dispositivo e la versione di FreePlay. Uno schermo abbinato senza etichetta mostra **Schermo senza nome**
- **Gruppo**
- **Modalità** -- **Programmato** oppure **Manuale**
- **In riproduzione ora** -- Ciò che è sullo schermo in questo momento. Gli schermi manuali mostrano **Aula · l'insegnante preme Avvia**
- **Pronto fino a** -- La data fino alla quale lo schermo ha scaricato i contenuti. Se alcuni file non sono stati scaricati, mostra invece **N file mancanti**. Un nuovo schermo mostra **In attesa della prima sincronizzazione**, e gli schermi manuali mostrano **n/d**
- **Ultimo accesso** -- Quando lo schermo ha effettuato l'accesso l'ultima volta, ad esempio **3 min fa**. Uno schermo che non si connette da 15 minuti mostra **Offline**, e uno che non si è mai connesso mostra **Mai visto**

Usate **Presenta** (solo per gli schermi programmati) per riprodurre il calendario dello schermo nel vostro browser, oppure **Modifica** per cambiarne le impostazioni. Fate clic sull'etichetta per aprire la pagina dello schermo.

## Visualizzare uno schermo

Fate clic sull'etichetta di uno schermo per aprire la sua pagina. Sulla sinistra:

- L'etichetta dello schermo, il modello del dispositivo e la versione di FreePlay, con delle pillole per il suo gruppo e la sua modalità
- Una riga di stato: **Online · ultimo accesso 2 min fa**, **Offline · ultimo accesso 3 ore fa**, oppure **N file mancanti · ultimo accesso ...**
- **Presenta nel browser** (solo per gli schermi programmati) -- Riproduce a schermo intero il calendario di questo schermo nel browser, come apparirebbe sulla TV. Vedere [Presentare da un browser](./scheduled-playback.md#presenting-from-a-browser)
- **Modifica** -- Cambia l'etichetta, il gruppo o la modalità
- **Altro** > **Rimuovi abbinamento** -- Disconnette la TV, che torna a mostrare un codice di abbinamento
- **Abbinato** -- La data in cui la TV è stata abbinata

Il resto della pagina contiene queste sezioni:

- **Ora e prossimi** (schermi programmati) -- Ciò che è in riproduzione ora e fino a quando, seguito da un massimo di sei elementi in programma nei prossimi 7 giorni. Se non è programmato nulla, mostra la playlist predefinita in loop e quando inizia la prossima programmazione, oppure **Nulla (schermo spento)**. Fate clic su **Apri calendario** per passare al calendario di questo gruppo
- **Modalità manuale** (schermi manuali) -- Un promemoria che il contenuto viene scelto da qualcuno con il telecomando, e che **Modifica** fa passare lo schermo a **Programmato**
- **Download** (schermi programmati) -- **Pronto fino a** una data in cui tutto è stato scaricato, oppure una tabella dei file mancanti. Uno schermo che non ha ancora effettuato l'accesso mostra **Questo schermo non ha ancora segnalato i suoi download**
- **Dispositivo** -- **ID dispositivo**, **Piattaforma**, **Modello**, **Versione app**, **Indirizzo IP**, **Controlli** (ogni quanto la TV effettua l'accesso), **Spazio di archiviazione** (usato e libero), **Ultimo accesso** e **Modalità**
- **Recenti** -- L'attività più recente segnalata dallo schermo, fino a dieci voci

:::tip
Se uno schermo mostra file mancanti, assicuratevi che sia online e che abbia spazio di archiviazione libero. La TV scarica i file mancanti da sola la prossima volta che effettua l'accesso.
:::

## Modificare uno schermo

1. Fate clic su **Modifica** accanto allo schermo, oppure nella sua pagina.
2. Cambiate l'**Etichetta**, il **Gruppo** o la **Modalità** (**Programmato** o **Manuale**).
3. Fate clic su **Salva**.

Spostare uno schermo in un altro gruppo lo fa passare al calendario di quel gruppo. Scegliere **Manuale** disattiva il campo **Gruppo**, perché uno schermo manuale non segue un calendario. Da qui potete anche creare un gruppo con **＋ Nuovo gruppo…**.

## Gruppi di schermi {#screen-groups}

Un gruppo di schermi è un insieme di schermi che riproducono la stessa cosa nello stesso momento, come "Atrio" o "Ala bambini". Ogni gruppo ha il proprio calendario e può avere una **playlist predefinita** che viene riprodotta quando non c'è nulla in programma.

Per gestire i gruppi, fate clic su **Gruppi** in cima alla pagina **Schermi**. L'elenco **Gruppi di schermi** mostra il **Nome** di ciascun gruppo, quanti **Schermi** contiene e la sua **Playlist predefinita** (oppure **Nessuna -- lo schermo resta spento**). Fate clic su **Schermi** per tornare indietro.

### Aggiungere un gruppo

1. Nella vista **Gruppi di schermi**, fate clic su **Aggiungi gruppo**.
2. Inserite un **Nome**, per esempio "Atrio".
3. Scegliete una playlist come **Playlist predefinita**, oppure lasciate **Nessuna -- lo schermo resta spento**.
4. Fate clic su **Salva**.

Potete anche creare un gruppo mentre abbinate uno schermo, scegliendo **＋ Nuovo gruppo…** nel campo **Gruppo**.

### Modificare o eliminare un gruppo

1. Fate clic su **Modifica** accanto al gruppo.
2. Cambiate il nome o la playlist predefinita, poi fate clic su **Salva**.
3. Per rimuovere il gruppo, fate clic su **Elimina** e confermate.

:::warning
Eliminare un gruppo elimina anche la sua programmazione. Gli schermi di quel gruppo restano spenti finché non li spostate in un altro gruppo.
:::

## Articoli correlati

- **[Abbinare uno schermo](./pairing-a-screen.md)** -- Aggiungere una nuova TV
- **[Programmare il calendario](./scheduling-the-calendar.md)** -- Stabilire cosa riproduce ogni gruppo e la sua playlist predefinita
- **[Riproduzione programmata sulla TV](./scheduled-playback.md)** -- Cosa significa la data "Pronto fino a" sulla TV stessa
