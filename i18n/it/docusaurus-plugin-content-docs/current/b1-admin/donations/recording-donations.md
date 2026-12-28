---
title: "Registrare le donazioni"
description: "Registra le donazioni della chiesa in B1 Admin creando un lotto, inserendo le offerte una alla volta, importando un CSV oppure registrando una singola offerta dal profilo di un donatore."
---

# Registrare le donazioni

<div class="article-intro">

In B1 Admin la registrazione delle donazioni avviene tramite il sistema dei Lotti. Crei un lotto che rappresenta una colletta (come l'offerta di una domenica), poi aggiungi a quel lotto le singole donazioni. Così i tuoi registri restano organizzati e facili da riconciliare.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Configura i tuoi [fondi](funds.md) così puoi assegnare le donazioni alle categorie corrette
- Crea un [lotto](batches.md) che conterrà le donazioni che stai per inserire
- Assicurati che i donatori siano nella tua [rubrica persone](../people/adding-people.md) così puoi cercarli quando inserisci le offerte
- Ti serve **Modifica donazioni**, oppure **Inserisci donazioni** per un lotto ancora aperto, per inserire offerte in un lotto (vedi [Chi può modificare un lotto](batches.md#who-can-change-a-batch))

</div>

## Creare un lotto e aggiungere donazioni {#creating-a-batch-and-adding-donations}

1. In **B1 Admin**, apri il [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra), espandi **Donazioni** e fai clic su **Lotti**.
2. Fai clic su **Aggiungi lotto** in cima alla pagina.
3. Inserisci un nome per il lotto (ad esempio "Offerta domenicale - 5 gen") e seleziona la data. Fai clic su **Salva**.
4. Il tuo nuovo lotto compare nell'elenco con zero donazioni e 0,00 $.
5. Fai clic sul **nome del lotto** per aprirlo.

## Inserire le singole donazioni {#entering-individual-donations}

1. Nella pagina di dettaglio del lotto, il pannello di inserimento delle donazioni compare accanto all'elenco delle donazioni. Sotto **Seleziona persona o anonimo**, digita il nome del donatore nel campo di ricerca per trovarlo, oppure fai clic su **Anonimo**. (Facendo clic su **Aggiungi donazione** in cima alla pagina si scorre fino a questo pannello.)
2. Dopo aver selezionato una persona, il modulo di inserimento mostra i campi **Data** (che parte dalla data del lotto), **Metodo** (Assegno, Contanti, Carta, Denaro mobile o In natura), **Fondo** (mostrato quando la tua chiesa ha più di un fondo), **Memo (stampato sulla ricevuta)**, **Note (interne)**, **Importo** e **Assegno n.** (oppure **Ultime 4 cifre** per le offerte con carta, oppure **Oggetto** per descrivere un'offerta in natura; le offerte in contanti non hanno un campo di dettaglio). Fai clic su **Cambia** accanto al nome del donatore per sceglierne un altro.
3. Compila i dettagli e fai clic su **Aggiungi donazione** (oppure premi Invio). Se l'importo è vuoto o pari a zero, il modulo ti chiede di inserire un importo maggiore di zero invece di salvare. L'unica eccezione è una [donazione in natura](#in-kind-gifts), che può essere salvata senza importo.
4. La donazione viene aggiunta all'elenco e il modulo si azzera così puoi inserire la successiva. Data, metodo, fondo, memo e note restano come li hai impostati, quindi una pila di assegni simili richiede solo il donatore, l'importo e il numero dell'assegno.

La prima offerta che inserisci parte dalla data del lotto. Se cambi la data, l'offerta successiva parte dalla data che hai usato, sia che la inserisca nel pannello di inserimento rapido sia nell'editor completo delle donazioni, finché non esci dal lotto.

### Donazioni in natura senza importo {#in-kind-gifts}

Quando qualcuno dona un oggetto invece di denaro, come un pianoforte o un'auto, non devi dargli un valore. Imposta il **Metodo** su **In natura**, descrivi la donazione nella casella **Oggetto** e lascia vuoto l'importo. Funziona nel pannello di inserimento, nell'editor completo delle donazioni e in **Registra una donazione**. Se sia l'oggetto sia l'importo sono vuoti, il modulo ti chiede di "Descrivi l'oggetto, oppure inserisci un importo."

Nel [rendiconto del donatore](giving-statements.md#in-kind-gifts) la donazione viene stampata come "In natura - Pianoforte verticale" con un importo vuoto, e non aggiunge nulla ai suoi totali. Nelle tue liste di lotto e di donazioni compare come $0.00. Se inserisci un importo, la donazione viene registrata e totalizzata come qualsiasi altra.

Per togliere una stima da una donazione già inserita, fai clic su **Modifica** sulla donazione, assicurati che la casella **Oggetto** sia compilata, svuota l'importo e fai clic su **Salva**.

### Aggiungere un donatore che non è ancora nel database

Se la ricerca del donatore non trova nessuno, il pannello mostra **Nessun record trovato** con un link **Aggiungi nuova persona**.

1. Fai clic su **Aggiungi nuova persona**.
2. Inserisci il **Nome** e il **Cognome** del donatore e, facoltativamente, la sua **Email**, poi fai clic su **Aggiungi**. Se B1 trova persone che potrebbero essere già quel donatore, le elenca così puoi scegliere **Usa esistente** o **Crea comunque**.
3. La nuova persona viene subito selezionata come donatore, così puoi completare l'offerta senza uscire dal lotto.

Lo stesso link compare nella ricerca del donatore dell'editor completo delle donazioni. Viene offerto solo a chi può modificare le schede persone; gli altri possono comunque cercare i donatori esistenti.

:::tip Memo o Note?
Il **Memo** viene stampato sulla ricevuta del donatore, accanto all'offerta. Usalo per ciò che il donatore deve vedere, come lo scopo di un'offerta destinata a un fine preciso ("Viaggio dei giovani"). Le **Note** sono solo per il tuo staff e non vengono mai stampate. Quando qualcuno dona online, qualsiasi cosa scriva nella casella memo del modulo di donazione viene salvata come memo dell'offerta.
:::

:::info
Se il lotto è stato [chiuso](batches.md#closing-and-reopening-a-batch), il pannello di inserimento e i link **Modifica** sono nascosti per chi non ha **Modifica donazioni**, e un avviso in cima al lotto indica che è chiuso. Chiedi a chi ha **Modifica donazioni** di riaprirlo.
:::

:::tip
Puoi inserire rapidamente più donazioni di seguito senza uscire dalla pagina del lotto. Il modulo si azzera dopo ogni inserimento, così puoi scorrere una pila di assegni o di buste in modo efficiente.
:::

## Importare le donazioni da un file CSV {#importing-donations-from-a-csv-file}

Se le tue donazioni sono già in un foglio di calcolo -- ad esempio un'esportazione da un altro sistema di donazioni o il foglio di conteggio di un team -- puoi importarle in un lotto invece di digitarle una per una.

1. Apri il lotto e fai clic su **Importa CSV** in cima alla pagina. (Il pulsante compare quando puoi modificare il lotto e la tua chiesa ha almeno un [fondo](funds.md).)
2. Fai clic su **Scegli file CSV** e seleziona il tuo file. Il file deve avere una riga di intestazione, e le colonne possono essere in qualsiasi ordine:
   - **Importo** (obbligatorio; funziona anche `Total`) -- I simboli di valuta e le virgole vengono ignorati, quindi `$1,250.00` va bene. L'importo deve essere maggiore di zero, comprese le donazioni in natura.
   - **Data** -- Usa un formato come `2026-10-25` oppure `10/25/2026`. Se è vuota, viene usata la data del lotto.
   - **Fondo** -- Il nome del fondo, abbinato senza distinguere maiuscole e minuscole. Se è vuoto, viene usato il tuo primo fondo.
   - Metodo -- **Assegno**, **Contanti**, **Carta**, **Denaro mobile** o **In natura**. Se è vuoto, viene usato **Assegno**.
   - **Numero assegno** -- Il numero dell'assegno (o altro dettaglio del pagamento).
   - **Note**
   - **Email**, **Nome**, oppure **Nome** e **Cognome** -- Usati per abbinare il donatore a qualcuno nel tuo database. Un nome scritto come "Rossi, Mario" viene letto come "Mario Rossi".
3. Controlla l'anteprima. Ogni riga mostra il suo numero di riga, il donatore indicato nel file, la **Corrispondenza**, il fondo e l'importo:
   - Un nome di persona significa che il donatore è stato abbinato. B1 abbina prima per email, poi per nome esatto, e solo quando corrisponde esattamente una persona.
   - **Non trovato — anonimo** significa che non è stata trovata una corrispondenza univoca. L'offerta viene importata come anonima e alle sue note viene aggiunto "Importato come:" con il nome del donatore, così puoi assegnarla in seguito.
   - Un messaggio in rosso come **Importo non valido**, **Fondo sconosciuto**, **Metodo sconosciuto** oppure **Data non valida** significa che quella riga verrà saltata. Correggi il file e selezionalo di nuovo per includerla.
4. Fai clic su **Importa** (il pulsante mostra quante righe verranno importate). Le donazioni vengono aggiunte al lotto.

:::tip
Dopo l'importazione, usa **Modifica** su qualsiasi donazione anonima per scegliere la persona giusta. La nota "Importato come:" ti indica chi il file diceva fosse il donatore. Scegliere la persona avvia anche l'[attivatore del flusso di lavoro](../serving/workflows.md#triggers) **Donazione · Creata** per quella donazione, cosa che una donazione anonima non può fare.
:::

## Registrare un'offerta dalla scheda di una persona {#logging-a-gift-from-a-persons-record}

Per registrare una singola offerta senza aprire un lotto, apri la scheda del donatore in **Persone** e fai clic su **Registra un'offerta** (nel riepilogo delle donazioni, oppure nella vista delle donazioni della persona).

1. Imposta la **Data** e l'**Importo**. (Una [donazione in natura](#in-kind-gifts) può essere salvata senza importo.)
2. Scegli il **Fondo** e il **Metodo** (Assegno, Contanti, Carta, Denaro mobile o In natura), e inserisci il **Numero assegno**, le **Ultime 4 cifre** o l'**Oggetto** (per le offerte in natura) se necessario.
3. Facoltativamente aggiungi **Note**, poi fai clic su **Salva**.

L'offerta viene salvata nel lotto di quella data. Se non esiste ancora un lotto per quella data, ne viene creato uno automaticamente, con il nome della data.

## Dividere una donazione tra più fondi {#splitting-a-donation-across-multiple-funds}

A volte un singolo donatore dona a più di un fondo in un'unica transazione. Per gestire questo caso:

1. Sotto il pannello di inserimento, fai clic sul link **editor completo delle donazioni** (oppure fai clic su **Modifica** sulla riga di una donazione esistente). Il donatore che hai scelto e tutto ciò che hai già scritto nel pannello di inserimento (importo, fondo, metodo, numero dell'assegno, memo e note) passano all'editor. Una nuova offerta parte dalla data del lotto, oppure dalla data dell'ultima offerta inserita se l'hai cambiata.
2. Nell'editor completo, inserisci un importo e un fondo, poi fai clic su **Aggiungi altro** per aggiungere un altro fondo e un altro importo. Il totale viene calcolato dagli importi dei singoli fondi.
3. Fai clic su **Salva**. Un'offerta senza importo in nessun fondo non viene salvata, a meno che non sia una [donazione in natura](#in-kind-gifts); l'editor chiede un importo maggiore di zero.

:::info
Dividere le donazioni tra più fondi è comune quando un donatore scrive un unico assegno destinato a più scopi, come il Fondo generale e le Missioni.
:::

## Modificare o rimuovere donazioni {#editing-or-removing-donations}

Per modificare una donazione, fai clic sul pulsante **Modifica** sulla sua riga nel lotto. Puoi cambiare la data, l'importo, il fondo, il metodo di pagamento (Assegno, Contanti, Carta, Denaro mobile o In natura) o qualsiasi altro dettaglio, compresi il **Memo** e le **Note**. Per un'offerta in natura, l'editor etichetta il campo di dettaglio come **Oggetto** così puoi descrivere cosa è stato donato. Fai clic su **Salva** quando hai finito.

:::tip
La riga sotto il nome del lotto in cima alla pagina si aggiorna automaticamente e mostra la data del lotto, il numero di offerte e l'importo complessivo in dollari man mano che aggiungi o modifichi le voci. Usala per riconciliare con la distinta di versamento.
:::

### Spostare un'offerta in un altro lotto

Se un'offerta è stata inserita nel lotto sbagliato, non serve eliminarla e inserirla di nuovo. Fai clic su **Modifica** sull'offerta e usa il menu a tendina **Lotto** nell'editor. Elenca ogni lotto aperto, dal più recente, come "1 nov 2025 – Offerta domenicale" (oppure solo la data per un lotto senza nome), più il lotto attuale dell'offerta anche se è chiuso. Scegli il lotto giusto e fai clic su **Salva**. Entrambi i totali dei lotti si aggiornano e, poiché si tratta di una modifica e non di una nuova offerta, non avvia di nuovo alcun [flusso di lavoro](../serving/workflows.md#triggers) **Donazione · Creata**.

Chi ha **Inserisci donazioni** può spostare un'offerta solo tra due lotti aperti; **Modifica donazioni** può spostarla ovunque.

## Stati delle offerte {#gift-statuses}

La maggior parte delle offerte non ha alcun badge: sono complete e vengono conteggiate ovunque. Le offerte online possono avere uno di questi badge nell'elenco del lotto e nella stampa del lotto:

- **In sospeso** -- un'offerta bancaria (ACH) che Stripe sta ancora regolando. L'importo compare in arancione ed è già incluso nel totale del lotto. Diventa completa da sola quando il pagamento viene accreditato.
- **Rimborsata** -- l'offerta è stata rimborsata tramite il gateway (vedi sotto) oppure il donatore ha vinto una contestazione su carta. L'importo è barrato e non viene conteggiato nel totale del lotto, nei totali dei fondi, nei report e nelle ricevute.
- **Parzialmente rimborsata** -- una parte della donazione è stata rimborsata online. L'importo mostrato è quello che resta, ed è quello che contano totali ed estratti conto.
- **Non riuscita** -- il gateway non è riuscito a incassare la donazione. Viene esclusa dai totali del lotto, dai subtotali dei fondi, dall'esportazione per QuickBooks e dal lotto stampato.

Le donazioni non riuscite sono elencate anche in [Donazioni non riuscite](failed-gifts.md), dove puoi riprovarle.

## Rimborsare una donazione {#refunding-a-donation}

Se un donatore è stato addebitato per errore o chiede la restituzione del denaro, puoi rimborsare una donazione completata direttamente dalla sua schermata di modifica, senza andare nella dashboard del tuo gateway di pagamento. I rimborsi tramite B1 Admin sono disponibili per **Stripe**; per gli altri fornitori, rimborsa il pagamento dalla dashboard del fornitore (vedi [Rimborsi effettuati nella dashboard del fornitore](#refunds-in-provider-dashboard)).

1. Apri la donazione e fai clic su **Modifica**.
2. Fai clic sul pulsante **Rimborsa** accanto a Elimina in fondo al modulo.
3. Conferma la finestra: "Rimborsare questa donazione per intero tramite il gateway di pagamento? Questa operazione non può essere annullata."

La donazione viene rimborsata integralmente tramite il gateway di pagamento originale e contrassegnata come **Rimborsata** negli elenchi delle donazioni. Se Stripe rifiuta il rimborso (ad esempio perché l'addebito era già stato rimborsato nella dashboard di Stripe), il messaggio del gateway compare in rosso in cima al modulo e l'offerta resta com'era.

:::warning
Il pulsante **Rimborsa** restituisce sempre tutto ciò che resta della donazione -- non c'è modo di rimborsare un importo parziale da B1 Admin. Per restituire solo una parte di una donazione, effettua il rimborso dalla dashboard del tuo fornitore. Un rimborso non può essere annullato una volta confermato.
:::

:::info
Il pulsante **Rimborsa** compare solo alle persone con il permesso **Modifica donazioni**, e solo per le donazioni pagate online (che hanno una transazione sul gateway) e che sono ancora in stato **Completata**. Le donazioni inserite manualmente (contanti, assegno) non hanno una transazione sul gateway da rimborsare -- modificale o eliminale.
:::

I rimborsi di denaro mobile tramite **PawaPay** possono richiedere più tempo di un rimborso con carta. Se il denaro è ancora in viaggio, B1 lo segnala e la donazione passa a **Rimborsata** quando PawaPay lo conferma.

### Rimborsi effettuati nella dashboard del fornitore {#refunds-in-provider-dashboard}

Quando rimborsi una donazione dalla dashboard di **Stripe**, **PayPal** o **Paystack**, B1 aggiorna la donazione per te:

- Un rimborso **totale** segna la donazione come **Rimborsata**.
- Un rimborso **parziale** la segna come **Parzialmente rimborsata** e riduce l'importo a quello che resta. Se la donazione era ripartita tra più fondi, ciascun fondo viene ridotto della sua quota.

:::info
**PayPal:** se la tua chiesa ha collegato PayPal prima di dicembre 2026, apri le tue [impostazioni delle donazioni online](online-giving-setup.md) e fai clic su **Salva** una volta, così PayPal inizia a comunicare a B1 i rimborsi.

**Kingdom Funding:** B1 viene informato solo quando un pagamento viene annullato prima del regolamento, e solo se l'evento `transaction.void.success` è attivato nel tuo portale commerciante. Inserisci a mano un rimborso effettuato dopo il regolamento modificando la donazione.

**PawaPay:** B1 conosce solo i rimborsi avviati in B1 Admin. Se rimborsi un'offerta nella dashboard di PawaPay, modifica a mano l'offerta in B1.
:::

## Stampare una ricevuta per una singola offerta {#printing-a-receipt-for-one-gift}

Quando qualcuno consegna un assegno, paga un evento o una maglietta, oppure un'organizzazione in visita porta una donazione, puoi stampare una ricevuta solo per quell'offerta invece di un intero lotto o di una ricevuta di fine anno.

1. Apri il lotto che contiene la donazione.
2. Fai clic su **Ricevuta** accanto a **Modifica** sulla riga della donazione. Chiunque possa aprire il lotto vede **Ricevuta**, anche se non può modificare le offerte. Puoi anche fare clic su **Ricevuta** in fondo al modulo Modifica donazione.
3. Fai clic su **Stampa**, oppure su **Chiudi** per tornare indietro.

La ricevuta usa lo stesso layout della ricevuta di donazione: la tua chiesa e il donatore (oppure "Anonimo"), la data e il metodo dell'offerta, ogni fondo e importo, il memo dell'offerta (se ne ha uno), il **Numero donatore** del donatore (se ne ha uno), la tua Nota sulle donazioni e il blocco della ricevuta ufficiale se hai impostato un **Formato ricevuta** (vedi [Ricevute di donazione](giving-statements.md)). Il numero di ricevuta in quel blocco è l'ID della donazione. Nel formato **Standard**, il tuo **Codice fiscale** e il tuo **Indirizzo dell'organizzazione** vengono stampati nel riquadro Organizzazione quando li hai compilati (vedi [Impostazioni della ricevuta](giving-statements.md#statement-settings)).

:::info
La dicitura "nessun bene o servizio" (oppure la tua **Dichiarazione fiscale**, se ne hai impostata una) viene stampata solo quando ogni fondo dell'offerta è contrassegnato come fiscalmente deducibile. Se una parte dell'offerta è andata a un fondo non deducibile, come una quota di partecipazione a un evento o un acquisto, la ricevuta non riporta quella dicitura, così appare come un pagamento anziché come un'offerta benefica.
:::

:::tip
Le offerte online ricevono già un'email di ringraziamento automatica, quindi la ricevuta è utile soprattutto per le offerte inserite a mano.
:::

## Prossimi passi {#next-steps}

- Verifica le tue registrazioni usando i [Report sulle donazioni](donation-reports.md) per controllarne l'accuratezza
- Apri la scheda di un donatore per vedere tutto ciò che ha donato e stampare un'unica ricevuta -- vedi [Donazioni nella scheda di una persona](person-giving.md)
- A fine anno, genera le [Ricevute di donazione](giving-statements.md) per i tuoi donatori
