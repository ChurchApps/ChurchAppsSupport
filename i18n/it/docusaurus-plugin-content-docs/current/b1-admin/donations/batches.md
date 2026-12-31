---
title: "Lotti di donazioni"
description: "Raggruppa le offerte in lotti di donazioni in B1 Admin, poi chiudi, stampa o esporta ogni lotto così i totali corrispondono ai depositi bancari."
---

# Lotti di donazioni

<div class="article-intro">

I lotti raggruppano le tue donazioni per semplificarne il monitoraggio e la riconciliazione. Un lotto tipico rappresenta una singola raccolta, come un'offerta domenicale o un evento speciale. Usare i lotti ti aiuta a restare organizzato e rende semplice verificare che i tuoi registri corrispondano ai depositi effettivi.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Assicurati di aver [configurato i tuoi fondi](funds.md) così sono disponibili quando registri le donazioni
- Ti serve il permesso **Visualizza riepiloghi donazioni**, **Modifica donazioni** oppure **Inserisci donazioni** per vedere la pagina Lotti (vedi [Chi può modificare un lotto](#who-can-change-a-batch))

</div>

## La pagina Lotti

Quando vai su **Donazioni > Lotti**, vedrai un elenco dei tuoi lotti. Ogni riga mostra:

- **Nome** -- l'etichetta che hai dato al lotto
- **Data** -- la data della raccolta
- **Donazioni** -- il numero di singole donazioni nel lotto
- **Totale** -- l'importo complessivo in dollari
- **Stato** -- **Aperto** o **Chiuso** (vedi [Chiudere e riaprire un lotto](#closing-and-reopening-a-batch))

Sopra l'elenco, i pulsanti degli anni ti permettono di mostrare solo i lotti di un anno, oppure **Tutti** i lotti. Accanto ad essi, i pulsanti di stato **Tutti**, **Aperti** e **Chiusi** restringono l'elenco per stato. La pagina si apre su **Aperti**, così vedi i lotti ancora in lavorazione, mentre quelli conclusi sono a un clic sotto **Chiusi** o **Tutti**. Se ogni lotto è chiuso, l'elenco lo segnala e ti indirizza su **Tutti**. Un riepilogo di una riga mostra il numero di lotti, il numero di offerte e l'importo totale per i lotti visualizzati.

Su un telefono, ogni lotto appare come una scheda impilata con i suoi campi etichettati (ad esempio **Donazioni** e **Totale**), e i controlli di ordinamento dell'elenco restano sopra le schede.

## Creare un nuovo lotto

1. Clicca su **Aggiungi lotto** in cima alla pagina.
2. Inserisci un nome descrittivo (ad es. "Offerta domenicale - 9 febbraio"). Il nome è facoltativo, ma un nome chiaro rende il lotto più facile da trovare in seguito.
3. Seleziona la data della raccolta. Parte dalla data di oggi.
4. Clicca su **Salva**.

Il tuo nuovo lotto compare nell'elenco, pronto per aggiungere le donazioni.

Per impostare più lotti settimanali di seguito, fai clic su **Salva e aggiungi un altro** invece di **Salva**. B1 salva il lotto e mantiene aperto il modulo con il successivo già compilato:

- La data si sposta di una settimana in avanti.
- Un nome che termina con un numero aumenta di uno, quindi *Settimana 1* diventa *Settimana 2*.
- Un nome che termina con la data del lotto si sposta insieme ad essa, quindi *Offerta della domenica - 3 gen* diventa *Offerta della domenica - 10 gen*. Qualsiasi altro nome resta come lo hai digitato.

Cambia una delle due caselle se necessario, poi salva di nuovo. Quando hai finito, fai clic su **Salva** per l'ultimo lotto, oppure su **Annulla** se non vuoi quello già compilato.

## Lavorare con i lotti

- **Visualizzare le donazioni** -- clicca sul nome di un lotto per aprirlo e vedere tutte le singole donazioni che contiene. Da lì puoi aggiungere, modificare o rimuovere donazioni, oppure cliccare su **Importa CSV** per aggiungere molte donazioni in una volta da un foglio di calcolo (vedi [Importare donazioni da un file CSV](recording-donations.md#importing-donations-from-a-csv-file)).
- **Modificare i dettagli del lotto** -- clicca sul pulsante **Modifica** su una riga del lotto (oppure su **Modifica lotto** in cima a un lotto aperto) per cambiarne nome o data. Solo chi ha **Modifica donazioni** vede **Elimina** lì; eliminare un lotto rimuove le donazioni che contiene, e se lo elimini dalla sua pagina tornerai all'elenco dei Lotti.
- **Ordinare** -- usa le intestazioni delle colonne per ordinare i lotti per nome o data.
- **Esportare** -- clicca su **Esporta** in cima alla pagina per scaricare i lotti visualizzati come foglio di calcolo (CSV).
- **Eventi non riusciti** -- se il tuo gateway di pagamento ha segnalato dei problemi, in cima alla pagina compare un pulsante **Eventi non riusciti** (con il numero di eventi non risolti). Cliccalo per mostrare o nascondere l'elenco degli eventi sotto i lotti, dove puoi contrassegnare ciascuno come risolto. Vedi [Eventi di gateway non riusciti nella pagina Lotti](failed-gifts.md#failed-gateway-events-on-the-batches-page).
- **Importare le donazioni mancanti** -- clicca su **Importa donazioni mancanti** in cima alla pagina per aprire lo strumento [Importa donazioni mancanti](stripe-import.md). Il link compare solo quando il gateway di donazioni della tua chiesa è Stripe o Kingdom Funding.

## Chi ha inserito ogni donazione

Ogni donazione inserita in un lotto mostra **Inserita da** e il nome della persona sotto il nome del donatore, così puoi capire chi l'ha inserita senza un foglio di firme. B1 registra questo automaticamente in base a chi ha effettuato l'accesso, e modificare la donazione in seguito non lo cambia. Le donazioni importate con **Importa CSV** mostrano la persona che ha eseguito l'importazione.

Le donazioni online, quelle aggiunte dallo strumento [Importa donazioni mancanti](stripe-import.md) e quelle inserite prima che questa funzione fosse aggiunta a novembre 2026 non mostrano alcun nome.

Sotto la data di ciascuna donazione, **Inserita** mostra la data e l'ora in cui la donazione è stata salvata in B1, ad esempio quando una donazione datata domenica è stata digitata il lunedì mattina. Il lotto stampato mostra la stessa riga.

## Chiudere e riaprire un lotto {#closing-and-reopening-a-batch}

Una volta che un lotto è stato contato e depositato, chiudilo così le sue donazioni restano esattamente come erano al momento della chiusura.

1. Apri il lotto.
2. Clicca su **Chiudi lotto** in cima alla pagina.

L'etichetta di stato accanto al nome del lotto passa da **Aperto** a **Chiuso**, il lotto mostra **Chiuso** nella colonna **Stato** della pagina Lotti, e un avviso in cima al lotto spiega che è chiuso. Mentre un lotto è chiuso, le persone che hanno solo **Inserisci donazioni** non lo vedono più: scompare dalla loro pagina Lotti, non possono aprirlo, aggiungere, modificare o eliminare le sue donazioni, né cambiare il nome o la data del lotto. Chiudere ogni lotto contato è il modo per limitare un team di conteggio all'offerta che hanno davanti.

Per apportare di nuovo modifiche, apri il lotto e clicca su **Riapri lotto**. I nuovi lotti partono sempre aperti.

:::info
Solo chi ha **Modifica donazioni** vede i pulsanti **Chiudi lotto** e **Riapri lotto**. Possono anche modificare le donazioni in un lotto chiuso se serve una correzione, senza riaprirlo.
:::

## Chi può modificare un lotto {#who-can-change-a-batch}

Due [permessi di ruolo](../settings/roles-permissions.md) permettono a qualcuno di lavorare con i lotti:

- **Modifica donazioni** -- accesso completo: aggiungere ed eliminare lotti, chiuderli e riaprirli, e aggiungere, modificare o eliminare qualsiasi donazione, che il lotto sia aperto o chiuso.
- **Inserisci donazioni** -- per i team di conteggio e i volontari che inseriscono le offerte. Possono aggiungere lotti e aggiungere, modificare o eliminare donazioni, ma solo mentre il lotto è aperto. Non possono eliminare lotti, chiuderli o riaprirli, né modificare le donazioni arrivate tramite donazioni online.

**Inserisci donazioni** funziona da solo. Chi ha solo quel permesso vede **Donazioni** nel menu di B1 Admin, che porta direttamente alla pagina Lotti. Lì vedono solo i lotti aperti -- nessun pulsante di stato **Aperti** / **Chiusi**, nessuna **Stampa** o **Esporta** -- e possono cliccare il nome di un lotto per aprirlo, vedere le donazioni che contiene, e inserirle, modificarle o eliminarle. I lotti chiusi, **Riepilogo**, **Fondi**, **Campagne**, **Estratti conto delle donazioni**, la stampa di tutti i lotti e la cronologia delle donazioni di ogni donatore restano nascosti. Aggiungi **Visualizza donazioni** solo per il personale che ha bisogno di quella cronologia, dei lotti chiusi e della **Stampa** e **Esporta** dalla pagina Lotti.

:::tip
Una configurazione comune è un ruolo "Team di conteggio" con solo **Inserisci donazioni**, e un tesoriere con **Modifica donazioni** che chiude ogni lotto dopo la riconciliazione del deposito. Una volta chiuso il lotto, il team di conteggio non lo vede più.
:::

## Stampare un lotto

Apri un lotto e clicca su **Stampa** sopra l'elenco delle donazioni per stampare una copia cartacea per il tuo team di conteggio o per i registri dei depositi. La stampa include:

- L'intestazione della tua chiesa -- il tuo logo (il **Logo per sfondo chiaro** di [Sito web > Aspetto](../website/appearance.md), se ne hai caricato uno) con il nome della chiesa sotto -- poi il nome del lotto e la sua data
- Ogni donazione del lotto, con il nome del donatore, chi l'ha inserita, il metodo, le note, la data (con il momento in cui è stata inserita), e l'importo (le donazioni rimborsate sono barrate e contrassegnate come rimborsate, e sono escluse dai subtotali)
- **Subtotali per fondo** -- il totale donato a ciascun fondo nel lotto
- **Totale del lotto** -- l'importo complessivo dell'intero lotto

Il pulsante **Stampa** compare solo quando il lotto ha almeno una donazione.

### Stampare più lotti in una volta

Per stampare tutti i lotti di un periodo in una volta -- ad esempio tutti i depositi del mese scorso -- clicca su **Stampa** in cima alla pagina **Lotti**, accanto a **Esporta**. Si apre la pagina **Stampa lotti** con una **Data di inizio** e una **Data di fine** che corrispondono ai lotti visualizzati: dal 1° gennaio al 31 dicembre dell'anno scelto, oppure dalla data del lotto più vecchio a quella del più recente quando è selezionato **Tutti**. Modifica una delle due date per scegliere un intervallo diverso.

Ogni lotto con data compresa nell'intervallo (incluse le date di inizio e fine) viene stampato in ordine di data, un lotto per pagina, con lo stesso layout di una stampa di un singolo lotto. I lotti senza donazioni vengono esclusi, e se nessuno dei lotti nell'intervallo ha donazioni vedrai "Nessun lotto con donazioni in questo intervallo di date." Clicca su **Stampa** per aprire la finestra di stampa del browser, oppure su **Chiudi** per tornare all'elenco dei lotti.

## Esportare un lotto verso QuickBooks Online

Apri un lotto e clicca su **Esporta per QuickBooks** per scaricare il lotto come voce di giornale che QuickBooks Online può importare (**Impostazioni > Importa dati > Voci di giornale**). Il file contiene un addebito su **Fondi non depositati** per il totale del lotto e un accredito per ogni fondo, usando il nome di ciascun fondo come nome del conto. QuickBooks ti chiede di associare questi nomi al tuo piano dei conti durante l'importazione, quindi dai ai fondi lo stesso nome con cui il tuo contabile chiama i conti di entrata, oppure associali una volta sola in fase di importazione.

:::tip
Dai ai lotti nomi coerenti così sono facili da trovare in seguito. Includere la data e il tipo di raccolta (ad es. "Culto del mattino - 2025-02-09") mantiene l'elenco ordinato man mano che cresce.
:::

## Passaggi successivi

Una volta creato un lotto, vedi [Registrare le donazioni](recording-donations.md) per imparare ad aggiungere le singole donazioni. Puoi anche [importare le donazioni mancanti](stripe-import.md) da Stripe o Kingdom Funding.

Stai cercando la pagina **Lotti** sotto **Impostazioni**? Quella tiene traccia delle modifiche massive di persone e gruppi e delle importazioni, in modo che possano essere annullate; vedi [Lotti (Impostazioni)](../settings/batches.md).
