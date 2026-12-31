---
title: "Configurazione della stampante"
description: "Configura una stampante di etichette di rete Brother QL, Zebra o altra per i chioschi B1 Checkin: trovala sulla tua Wi-Fi o inserisci il suo indirizzo IP, esegui una stampa di prova, leggi il registro diagnostico e salva la selezione."
---

# Configurazione della stampante

<div class="article-intro">

B1 Church Checkin può stampare etichette con i nomi e tagliandi di ritiro per i genitori su una stampante di etichette di rete. La configurazione della stampante è facoltativa: puoi usare l'app solo per il monitoraggio delle presenze, senza stampante.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- [Accedi](./logging-in.md) all'app B1 Church Checkin e seleziona la tua chiesa
- Collega una stampante di etichette di rete compatibile alla stessa rete Wi-Fi del tablet

</div>

## Stampanti ed etichette supportate {#supported-printers-and-labels}

Il chiosco stampa attraverso la rete locale (Wi-Fi) su queste stampanti:

- Stampanti per etichette **Brother QL** con supporto di rete, come QL-1110NWB, QL-1115NWB, QL-820NWB, QL-810W, QL-720NW, QL-710W e QL-580N.
- Stampanti per etichette **Zebra** con supporto di rete.
- **Altre stampanti di etichette di rete** che comprendono il linguaggio di stampa ZPL o TSPL, a 203 o 300 dpi. La maggior parte delle altre marche usa uno dei due.
- **Stampanti di ricevute di rete** che comprendono ESC/POS e usano rotoli da 80 mm. Ogni etichetta viene stampata come una striscia lungo il rotolo.

La ricerca trova le stampanti Brother QL e Zebra. Aggiungi qualsiasi altra stampante [inserendo il suo indirizzo IP](#entering-a-printer-by-ip-address). Il manuale della stampante indica quale linguaggio comprende e la sua risoluzione (dpi).

Le stampanti solo USB e solo Bluetooth non sono supportate; la stampante deve avere un indirizzo IP sulla stessa rete del tablet.

Il modello di etichetta predefinito di B1 Checkin è dimensionato per etichette da **1,1" x 3,5"**. Se stai usando una **stampante Brother QL**, devi usare etichette **Brother DK-1201** (1,1" x 3,5"). Le stampanti Brother rilevano le dimensioni dell'etichetta dal rotolo fisico caricato nella stampante: se il rotolo non corrisponde alle dimensioni del modello, la stampante non stamperà. Non sostituirle con un formato diverso.

Per una Zebra o un'altra stampante di etichette, carica etichette da 1.1" x 3.5" ed esegui la calibrazione delle etichette della stampante prima della prima stampa, in modo che sappia dove inizia ogni etichetta.

[Etichette compatibili Brother DK-1201 — 12 rotoli (Amazon)](https://www.amazon.com/dp/B0716XB6JG?tag=signpresenter-20)

Le raccomandazioni sull'hardware si trovano in [Check-In: hardware consigliato](../../b1-admin/attendance/check-in.md#recommended-hardware).

## Accesso alle impostazioni della stampante {#accessing-printer-settings}

Puoi aprire la schermata **Seleziona una stampante** in qualsiasi momento tramite il menu **Impostazioni amministratore**:

1. Tocca il **logo della chiesa** nell'intestazione **sette volte** in rapida successione (entro due secondi).
2. Se è stato impostato un PIN del chiosco, inseriscilo quando richiesto.
3. Nella schermata Impostazioni amministratore, tocca **Cambia stampante**.

Una volta selezionato un culto, puoi anche toccare il piccolo **indicatore di stato della stampante** sul bordo destro dell'intestazione (se è impostato un PIN, va inserito) per andare direttamente a questa schermata.

:::info
Su un iPad, la prima ricerca chiede il permesso di trovare dispositivi sulla **rete locale**. Tocca **Consenti**; senza questo permesso la ricerca non può vedere alcuna stampante.
:::

## Ricerca delle stampanti {#scanning-for-printers}

Quando si apre la schermata delle impostazioni della stampante, l'app analizza automaticamente la rete locale alla ricerca di stampanti compatibili. Mentre la ricerca è in corso, vedrai un indicatore di caricamento con il messaggio **Ricerca stampanti in corso...**.

Al termine della ricerca, vedrai un elenco delle stampanti trovate. Ogni riga mostra:

- Il nome del **modello di stampante**, ad esempio *Brother QL-820NWB*
- L'**indirizzo IP** della stampante nella tua rete

In fondo all'elenco è sempre presente l'opzione **Nessuna stampante**. Tocca **Cerca di nuovo** in alto a destra per cercare di nuovo, ad esempio dopo aver acceso una stampante.

Se non viene trovato nulla, sopra l'elenco compare un avviso **Nessuna stampante trovata su questa rete** e la riga **Inserisci indirizzo IP** spiega che puoi digitare invece l'indirizzo della stampante.

:::warning
Il tablet e la stampante devono essere connessi alla stessa rete locale perché la ricerca possa trovare la stampante. Se la stampante non compare, verifica che entrambi i dispositivi siano sulla stessa rete Wi-Fi e che la stampante sia accesa, oppure [inseriscila tramite indirizzo IP](#entering-a-printer-by-ip-address).
:::

## Inserire una stampante tramite indirizzo IP {#entering-a-printer-by-ip-address}

Se la ricerca non trova la stampante (alcune reti bloccano il rilevamento delle stampanti, e la ricerca guarda solo i modelli Brother QL e Zebra), puoi aggiungerla tramite il suo indirizzo IP. Puoi trovare l'indirizzo nella stampa delle impostazioni di rete della stampante o sul suo display.

1. Sotto l'elenco delle stampanti, tocca **Inserisci indirizzo IP**.
2. Digita l'**indirizzo IP** della stampante, ad esempio `192.168.1.50`.
3. Sotto **Modello di stampante**, tocca il tuo modello:
   - **Brother** QL-1110NWB, QL-1115NWB, QL-820NWB, QL-810W, QL-720NW, QL-710W o QL-580N
   - **Zebra Printer**
   - Per un'altra stampante di etichette, il suo linguaggio e la sua risoluzione: **ZPL 203 dpi**, **ZPL 300 dpi**, **TSPL 203 dpi** o **TSPL 300 dpi**
   - Per una stampante di ricevute, **ESC/POS 80 mm**
4. Tocca **Usa questa stampante**. Il pulsante resta disattivato finché l'indirizzo non è un indirizzo IP valido.

La stampante viene aggiunta all'elenco e selezionata. Esegui una [stampa di prova](#test-printing), poi tocca **Salva e riavvia**. Una stampante inserita in questo modo resta nell'elenco la prossima volta che apri le impostazioni della stampante, anche se la ricerca non la trova.

Le stampanti aggiunte con una scelta ZPL, TSPL o ESC/POS devono accettare la stampa di rete grezza sulla porta 9100, che è il valore predefinito più comune. Se l'etichetta di prova esce della dimensione sbagliata, prova l'altra risoluzione. Se stampa righe di codice o nulla, prova l'altro linguaggio.

:::info
Le scelte ZPL, TSPL ed ESC/POS richiedono un'installazione recente di B1 Church Checkin. Un'installazione più vecchia potrebbe non elencarle, oppure potrebbe elencarle ma non riuscire a stampare. In entrambi i casi, aggiorna l'app dallo store delle app.
:::

:::tip
Assegna alla stampante un indirizzo IP riservato (statico) nel tuo router, così l'indirizzo non cambia e il chiosco continua a stampare.
:::

## Selezione di una stampante {#selecting-a-printer}

1. Tocca la stampante che vuoi usare. La riga selezionata viene evidenziata con un segno di spunta.
2. Per stampare senza una stampante fisica (per test o in modalità solo presenze), seleziona **Nessuna stampante**.

## Stampa di prova {#test-printing}

Prima di salvare la selezione, verifica che la connessione funzioni:

1. Seleziona una stampante dall'elenco.
2. Tocca **Stampa di prova** in fondo alla schermata.
3. L'app salva la selezione e invia un'etichetta di prova con la scritta **B1 Check-in · Etichetta di prova**. Se la stampante è collegata correttamente, stampa entro pochi secondi. Controlla che il testo sia allineato e leggibile sull'etichetta.

Se l'etichetta non può essere inviata, compare una finestra **Etichette da controllare**. Controlla la stampante, poi tocca **Riprova stampa**, oppure tocca **Continua senza stampare** per chiuderla.

**Stampa di prova** non è disponibile finché è selezionato **Nessuna stampante**.

:::tip
Esegui sempre una stampa di prova dopo aver selezionato una stampante, per confermare la connessione prima del tuo prossimo culto.
:::

## Leggere il registro diagnostico {#reading-the-diagnostics-log}

Sotto l'elenco delle stampanti, tocca **Diagnostica** per espandere il registro della stampante. Mostra, dalla più recente, ogni processo di stampa tentato da questo tablet -- stampe di prova, check-in delle famiglie, stampe da scansione del codice QR e ristampe al check-out -- con il numero di etichette prodotte e qualsiasi stato o errore segnalato dal driver della stampante. Tocca **Condividi** per inviare il registro via email o messaggio quando lavori con l'assistenza, oppure **Cancella** per svuotarlo.

## Salvataggio della selezione {#saving-your-selection}

Quando sei soddisfatto della stampante scelta:

1. Tocca **Salva e riavvia** in fondo alla schermata.
2. L'app salva la selezione della stampante e si riavvia per applicare le impostazioni. Accede di nuovo automaticamente e torna alla schermata dei culti.

La selezione della stampante viene ricordata anche dopo i riavvii dell'app e resta anche dopo il logout. Non devi configurarla di nuovo, a meno che tu non voglia cambiare stampante.

## Stato della stampante nell'intestazione {#the-printer-status-dot}

Una volta selezionato un culto, un piccolo punto con uno stato breve compare sul bordo destro dell'intestazione delle schermate del chiosco:

| Stato | Punto | Significato |
|---|---|---|
| **Ultima stampa OK** | Verde | L'ultima stampa di etichette è riuscita. |
| **Rilevata** | Verde | Il chiosco ha trovato la stampante selezionata sulla rete. Mentre è visualizzata la schermata di ricerca (o il tastierino di check-out su una postazione Check-out), il chiosco cerca la stampante circa una volta al minuto. Le stampanti inserite tramite indirizzo IP non vengono verificate in questo modo. |
| **Non rilevata** | Ambra | L'ultima verifica di rete non ha trovato la stampante al suo indirizzo IP. |
| **Errore di stampa** / **Scansione non riuscita** | Rosso | La stampante ha segnalato un errore, oppure la verifica di rete non è riuscita. |
| **Configurata** | Ambra | È selezionata una stampante ma non è ancora stata verificata o usata. Una stampante inserita tramite indirizzo IP mostra questo stato finché non stampa la sua prima etichetta. |
| **Nessuna stampante** | Ambra | **Nessuna stampante** è selezionata su questo tablet. |
| **Web · nessuna stampa** | Ambra | Il chiosco è in esecuzione in un browser web, che non può stampare etichette. |

Tocca l'indicatore per aprire le impostazioni della stampante. Puoi anche provare la stampante dalla [Diagnostica della postazione](./admin-settings.md#station-diagnostics). Se le etichette smettono di essere stampate, inizia da lì; vedi [Le etichette non vengono stampate](./troubleshooting.md#labels-are-not-printing).

:::info
Se sposti il chiosco in un'altra posizione o modifichi la configurazione della rete, torna alle impostazioni della stampante per cercare di nuovo le stampanti e aggiornare la selezione.
:::

## Passaggi successivi {#next-steps}

Con la stampante configurata, sei pronto a iniziare con i check-in. Consulta il [flusso di lavoro del check-in](../check-in/index.md) per capire come funziona l'intero processo, a partire da [selezione di un culto](../check-in/selecting-service.md). Per progettare i tuoi cartellini con il nome e i tagliandi di ritiro, vedi l'[Editor delle etichette](../../b1-admin/attendance/labels.md).

## Articoli correlati {#related-articles}

- [Completare il check-in](../check-in/completing-checkin.md#label-printing) -- quali etichette vengono stampate e cosa contengono
- [Risoluzione dei problemi e funzionamento offline](./troubleshooting.md)
- [Impostazioni amministratore e PIN del chiosco](./admin-settings.md)
