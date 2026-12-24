---
title: "Gestire gli schermi"
description: "Controlla quali TV FreePlay sono online e pronti per la domenica, poi rinomina gli schermi, spostali in un altro calendario o sincronizzali in FreePlay Admin."
---

# Gestire gli schermi

<div class="article-intro">

La pagina **Schermi** di FreePlay Admin elenca ogni TV collegato alla tua chiesa, con ciò che sta riproducendo in questo momento e se è pronto per la domenica. Ogni schermo programmato segue un calendario, e più schermi possono condividere lo stesso calendario. Aggiungi e modifichi i calendari nella [pagina Calendari](./scheduling-the-calendar.md).

</div>

## Video tutorial

<YouTube id="tCi6kxTF4DY" title="Pairing and Managing Screens in FreePlay" next="Scheduling the Calendar in FreePlay" nextUrl="/docs/freeplay/scheduled-mode/scheduling-the-calendar" />

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Accedi a FreePlay Admin su [admin.freeplay.church](https://admin.freeplay.church)
- [Collega almeno uno schermo](./pairing-a-screen.md)

</div>

## La pagina Schermi

In alto, tre numeri ti danno un controllo rapido dello stato:

- **Online ora** - Schermi che hanno effettuato l'accesso negli ultimi 15 minuti
- **Pronti per la domenica** - Quanti schermi programmati hanno tutto scaricato fino alla prossima domenica
- **Richiede attenzione** - Schermi offline, con file mancanti, oppure che riproducono contenuti più vecchi perché un fornitore non è raggiungibile. Questi ultimi mostrano quanti eventi **non sono stati aggiornati**

Il sottotitolo sotto il titolo della pagina riassume la situazione, ad esempio **4 schermi · 2 calendari · Chiesa Centrale**.

Più in basso, usa **Cerca schermi** per trovare uno schermo per etichetta, calendario o per ciò che sta riproducendo. I chip dei filtri restringono l'elenco a **Tutti**, **Programmati**, **Manuali**, **Richiede attenzione** oppure a un singolo calendario. Passa tra le viste **Tabella** e **Griglia** con il selettore a destra; FreePlay Admin ricorda la tua scelta in questo browser.

Ogni schermo mostra il suo:

- **Etichetta** - Il nome che gli hai dato, con il modello del dispositivo e la versione di FreePlay sotto. Uno schermo collegato senza etichetta mostra **Schermo senza nome**
- **Calendario** - Il calendario che segue uno schermo programmato. Gli schermi manuali mostrano **—**
- **Modalità** - **Programmato** o **Manuale**
- **In riproduzione** - Ciò che è sullo schermo in questo momento. Gli schermi manuali mostrano **Manuale · controllato con il telecomando del TV**
- **Pronto fino a** - La data fino alla quale lo schermo ha scaricato i contenuti. Se alcuni file non sono stati scaricati, mostra invece **N file mancanti**. Uno schermo nuovo mostra **In attesa della prima sincronizzazione**, e gli schermi manuali mostrano **—**
- **Ultimo accesso** - Quando lo schermo ha effettuato l'accesso l'ultima volta, ad esempio **3 min fa**. Uno schermo che non effettua l'accesso da 15 minuti mostra **Offline · 3 ore fa**, e uno che non si è mai connesso mostra **Mai visto**

Usa **Presenta** (solo per gli schermi programmati) per riprodurre il calendario dello schermo nel tuo browser, oppure **Modifica** per cambiarne le impostazioni. Clicca sull'etichetta per aprire la pagina dello schermo.

## L'email del sabato {#the-saturday-email}

FreePlay può inviarti un'email il sabato quando uno schermo collegato a un calendario non è pronto per la domenica. È disattivata finché non la attivi:

1. Nella pagina **Schermi**, clicca su **Email del sabato**.
2. Attiva **Invia l'email**.
3. In **Chi la riceve**, scegli le persone. Sono elencate solo le persone che possono gestire gli schermi.
4. Clicca su **Salva**.

Non viene inviato nulla quando tutti gli schermi sono pronti.

## Visualizzare uno schermo

Clicca sull'etichetta di uno schermo per aprire la sua pagina. A sinistra:

- L'etichetta dello schermo, il modello del dispositivo e la versione di FreePlay, con le pillole per il suo calendario (ad esempio **Calendario Hall**, che apre quel calendario) e per la sua modalità
- Una riga di stato: **Online · ultimo accesso 2 min fa**, **Offline · ultimo accesso 3 ore fa**, oppure **N file mancanti · ultimo accesso ...**
- **Presenta nel browser** (solo per gli schermi programmati) - Riproduce a schermo intero il calendario di questo schermo nel tuo browser, come apparirebbe sul TV. Vedi [Presentare da un browser](./scheduled-playback.md#presenting-from-a-browser)
- **Sincronizza ora** (solo per gli schermi programmati) - Chiede al TV di scaricare nuovi contenuti dai fornitori esterni collegati (come file appena caricati su Dropbox o Google Drive) al suo prossimo controllo di 5 minuti
- **Modifica** - Cambia l'etichetta, il calendario o la modalità
- **Altro** > **Scollega** - Disconnette il TV. Torna a mostrare un codice di collegamento
- **Collegato** - La data in cui il TV è stato collegato

Il resto della pagina contiene queste sezioni:

- **Ora e prossimi** (schermi programmati) - Ciò che è in riproduzione ora e fino a quando, seguito da fino a sei elementi in arrivo dei prossimi 7 giorni. Se non c'è nulla in programma, mostra il loop predefinito e quando inizia il prossimo programma, oppure **Niente (lo schermo è spento)**. Clicca su **Apri calendario Hall** (con il nome del calendario dello schermo) per andarci
- **Modalità manuale** (schermi manuali) - Un promemoria che qualcuno sceglie i contenuti con il telecomando, e che **Modifica** passa lo schermo a **Programmato**
- **Download** (schermi programmati) - **Pronto fino a** una data quando tutto è scaricato, oppure una tabella dei file mancanti. Uno schermo che non ha ancora effettuato l'accesso mostra **Questo schermo non ha ancora riportato i suoi download**
- **Dispositivo** - **ID dispositivo**, **Piattaforma**, **Modello**, **Versione app**, **Indirizzo IP**, **Sincronizzazione programma** (ogni quanto il TV controlla e la sua revisione del manifesto attuale), **Archiviazione** (usata e libera), **Ultimo accesso** e **Modalità**
- **Recenti** - L'attività più recente segnalata dallo schermo, fino a dieci voci

:::tip
Se uno schermo mostra file mancanti, assicurati che sia online e abbia spazio libero. Il TV scarica da solo i file mancanti alla sua prossima connessione.
:::

## Modificare uno schermo {#editing-a-screen}

1. Clicca su **Modifica** accanto allo schermo, oppure nella sua pagina.
2. Cambia l'**Etichetta**, il **Calendario** o la **Modalità** (**Programmato** o **Manuale**).
3. Clicca su **Salva**.

Scegliere un altro calendario sposta lo schermo in quel calendario. Scegliere **Manuale** disattiva il campo **Calendario**, perché uno schermo manuale non segue un calendario. Da qui puoi anche creare un calendario con **＋ Nuovo calendario…** e un **Nome del nuovo calendario**.

## Articoli correlati

- **[Collegare uno schermo](./pairing-a-screen.md)** - Aggiungi un nuovo TV
- **[Programmare il calendario](./scheduling-the-calendar.md)** - Aggiungi calendari, imposta cosa riproduce ciascuno e il suo loop predefinito
- **[Riproduzione programmata sul TV](./scheduled-playback.md)** - Cosa significa la data "Pronto fino a" sul TV stesso
