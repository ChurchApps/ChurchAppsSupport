---
title: "Ricevute di donazione"
description: "Crea le ricevute di donazione di fine anno per ogni donatore in B1 Admin, poi scaricale come file CSV o stampale per la spedizione con i totali fiscalmente deducibili."
---

# Ricevute di donazione

<div class="article-intro">

Alla fine di ogni anno, i tuoi donatori hanno bisogno di un riepilogo delle loro donazioni deducibili per i propri registri. B1 Admin rende facile generare queste ricevute per tutti i donatori in una sola volta, risparmiandoti ore di lavoro manuale.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Verifica che i tuoi [fondi](funds.md) siano correttamente contrassegnati come **Fiscalmente deducibile** -- solo le donazioni a fondi deducibili compaiono nelle ricevute
- Assicurati che tutte le donazioni siano state [registrate](recording-donations.md) e che le transazioni online siano state [importate da Stripe](stripe-import.md)
- Ti servono il permesso **Visualizza riepiloghi donazioni** per aprire la pagina e **Visualizza donazioni** per caricare le offerte dell'anno; per modificare le impostazioni delle ricevute serve **Modifica impostazioni**

</div>

## Accedere alle ricevute di donazione {#accessing-giving-statements}

1. In **B1 Admin**, apri il [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra) ed espandi **Donazioni**.
2. Fai clic su **Ricevute di donazione**. Si apre la pagina **Ricevute di donazione dei lotti**.

## Generare le ricevute {#generating-statements}

1. Nel riquadro **Seleziona anno**, scegli l'**Anno** dal menu a tendina. Puoi scegliere l'anno in corso o uno dei cinque anni precedenti. Se l'anno delle tue ricevute non inizia a gennaio (vedi [Mese di inizio dell'anno delle ricevute](#statement-year-start-month)), ogni opzione mostra il periodo completo, ad esempio "luglio 2025 – giugno 2026".
2. La pagina carica solo le donazioni con data in quell'anno delle ricevute (dal 1° gennaio al 31 dicembre, a meno che tu non abbia cambiato il mese di inizio), quindi si apre rapidamente anche se la tua chiesa ha molti anni di storico delle donazioni. Quando scegli un altro anno, il riepilogo si aggiorna con le donazioni di quell'anno. Il riquadro **Riepilogo** sotto l'anno mostra le statistiche per quell'anno, contando le stesse offerte incluse nelle ricevute (le offerte fatte solo a fondi non deducibili sono escluse):
   - **Donatori totali** -- il numero di persone che hanno donato
   - **Donazioni totali** -- il numero di singoli record di donazione
   - **Importo totale** -- l'importo complessivo delle loro donazioni

## Scaricare le ricevute {#downloading-statements}

Il riquadro **Opzioni di download** ti offre due modi per consegnare le ricevute ai tuoi donatori:

### Scaricare come file CSV {#download-as-csv-files}

In **File CSV individuali**, fai clic su **Scarica ZIP** (il pulsante mostra il numero di file) per scaricare un file ZIP che contiene un file CSV individuale per ogni donatore. È utile se vuoi inviare le ricevute singolarmente via email o importarle in un altro sistema.

Il file ZIP si chiama `giving_statements_2026.zip`. Al suo interno, ogni file si chiama `Cognome_Nome_<id persona>_2026_donations.csv` e contiene una riga per ogni fondo a cui il donatore ha dato per ciascuna offerta, con le colonne `amount`, `donationDate`, `fundName`, `method`, `methodDetails` e `memo`. Le note interne non sono incluse. Le offerte anonime non hanno un donatore e non sono nello ZIP.

### Stampare tutte le ricevute {#print-all-statements}

In **Ricevute stampabili**, fai clic su **Stampa tutte** (il pulsante mostra il numero di ricevute) per aprire nel browser una vista stampabile di tutte le ricevute dei donatori per l'anno selezionato. Mentre si carica vedi "Caricamento ricevute..."; poi fai clic su **Stampa** in alto a destra (oppure usa la funzione di stampa del browser) per inviarle alla stampante, oppure su **Chiudi** per tornare indietro. Ogni ricevuta inizia su una nuova pagina così sono pronte per essere piegate e spedite, e sono ordinate per cognome del donatore, poi per nome. Una volta chiusa la finestra di stampa, la pagina torna automaticamente alle Ricevute di donazione.

Se hai caricato un **Logo per sfondo chiaro** in [Sito web > Aspetto](../website/appearance.md), viene stampato centrato in cima a ogni ricevuta, sopra il titolo della ricevuta. Questo vale per **Stampa tutte**, per la ricevuta di un singolo donatore stampata dalla sua scheda, e per le ricevute che i membri stampano da sé dalla pagina **Donazioni** di B1.church.

:::tip
Genera le ricevute all'inizio di gennaio, quando i registri sono ancora freschi. Ricontrolla che i tuoi fondi siano contrassegnati correttamente come fiscalmente deducibili prima di generare le ricevute -- sono incluse solo le donazioni a fondi deducibili.
:::

:::info
Le ricevute di donazione includono solo le donazioni assegnate a fondi con l'impostazione **Fiscalmente deducibile** attiva. Se un fondo non è contrassegnato come fiscalmente deducibile, le sue donazioni non compariranno nella ricevuta. Puoi gestire questa impostazione nella pagina [Fondi](funds.md).
:::

## Cosa contiene una ricevuta {#whats-on-a-statement}

Ogni ricevuta -- da **Stampa tutte**, dalla **Ricevuta** di un singolo donatore nella sua [scheda persona](person-giving.md#the-giving-view), oppure da quella che un membro stampa in B1.church -- usa lo stesso layout:

1. Il logo della tua chiesa (se caricato) e il titolo **Ricevuta annuale delle donazioni 2026**, la riga del periodo ("Periodo: 1 gen - 31 dic 2026", oppure le date esatte per un anno delle ricevute che non inizia a gennaio) e la data e l'ora di emissione.
2. **Informazioni sul donatore** -- nome, indirizzo, telefono cellulare, email e **Numero donatore** del donatore, quando ce l'ha -- accanto a **Organizzazione**, il nome e l'indirizzo della tua chiesa (oppure l'**Indirizzo dell'organizzazione** e il **Codice fiscale** delle impostazioni della ricevuta).
3. Per i formati di Canada, Australia e Nuova Zelanda, il blocco della ricevuta ufficiale.
4. **Riepilogo della ricevuta** -- il totale **Contributi totali** e una tabella **Ripartizione per fondo** con il totale donato a ciascun fondo.
5. **Dettaglio dei contributi** -- ogni donazione con **Data**, **Metodo**, **Fondo**, **Memo** (solo quando almeno una donazione ne ha uno) e **Importo**, con una riga finale **Contributi totali**.
6. **Avanzamento delle promesse** -- solo per i donatori con una promessa a una [campagna](campaigns.md) o con donazioni a un fondo di campagna: per ogni **Campagna** l'importo **Promesso**, l'importo **Donato** e lo **Stato** della promessa.
7. Una **Nota** che indica che la ricevuta riassume i contributi ricevuti durante l'anno, la dichiarazione fiscale e la tua **Nota sulle donazioni**, se ne hai impostata una.

Una donazione andata solo a fondi non deducibili viene esclusa del tutto. Una donazione divisa tra un fondo deducibile e uno non deducibile compare con entrambe le righe e, nei formati per paese, la parte non deducibile viene riportata separatamente come "Donazioni non ammissibili a una ricevuta fiscale".

## Impostazioni della ricevuta {#statement-settings}

Fai clic su **Formato ricevuta** in cima alla pagina Ricevute di donazione, oppure vai su **Impostazioni** e fai clic su modifica nella sezione **Donazioni**. I campi della ricevuta si trovano sotto **Commissioni e ricevute**. Fai clic su **Salva** al termine. Queste impostazioni si applicano a **Stampa tutte**, alla ricevuta di un singolo donatore stampata dalla sua scheda, alle ricevute di una sola donazione e alle ricevute che i membri stampano da B1.church.

### Codice fiscale e indirizzo dell'organizzazione {#tax-id-and-organization-address}

Nel formato **Standard**, compila **Codice fiscale** (il tuo numero di partita IVA o altro numero fiscale) e **Indirizzo dell'organizzazione** per stamparli su ogni ricevuta e ogni ricevuta di donazione:

- L'**Indirizzo dell'organizzazione** sostituisce l'indirizzo della chiesa dal profilo della chiesa nel riquadro Organizzazione in cima alla ricevuta. Lascialo vuoto per continuare a usare l'indirizzo del profilo della chiesa.
- Il **Codice fiscale** viene stampato sotto l'indirizzo come "Codice fiscale: ..." Se lo lasci vuoto, non viene stampata alcuna riga del codice fiscale.

Per i formati di Canada, Australia e Nuova Zelanda, lo stesso riquadro è etichettato con il numero di registrazione del tuo paese e entrambi i valori vengono invece stampati nel blocco della ricevuta ufficiale (vedi sotto).

### Dichiarazione fiscale {#tax-disclaimer}

Ogni ricevuta termina con una frase standard che indica che la tua chiesa è un ente no-profit registrato e che in cambio delle donazioni non sono stati forniti beni o servizi, se non benefici religiosi immateriali. Per usare una formulazione tua, scrivila in **Dichiarazione fiscale**. Il tuo testo sostituisce la frase standard su ricevute e ricevute di donazione. Scrivi `{churchName}` nel punto in cui vuoi che venga inserito il nome della tua chiesa. Lascia vuota la casella per mantenere la formulazione standard.

La dichiarazione viene stampata come testo semplice e le interruzioni di riga vengono mantenute. Su una ricevuta di una sola donazione segue la stessa regola della frase standard: viene omessa se una parte della donazione è andata a un fondo non deducibile.

### Mese di inizio dell'anno delle ricevute {#statement-year-start-month}

Se il tuo anno fiscale o di bilancio non coincide con l'anno solare, imposta **L'anno delle ricevute inizia a** sul suo primo mese, ad esempio **luglio** per un anno da luglio a giugno. Il valore predefinito è **gennaio**, e le chiese che lo lasciano così non vedono alcun cambiamento.

Con un altro mese scelto:

- Un anno delle ricevute prende il nome dall'anno in cui inizia. Con inizio a luglio, "2025" copre dal 1° luglio 2025 al 30 giugno 2026, e viene mostrato come "2025–2026".
- Il titolo della ricevuta diventa "Ricevuta annuale delle donazioni 2025–2026" e la riga del periodo mostra le date esatte, ad esempio "Periodo: 1 lug 2025 - 30 giu 2026".
- L'elenco **Anno** di questa pagina, i pulsanti degli anni nella vista delle donazioni di una persona in **Persone**, l'elenco **Storico donazioni dei membri** e lo storico e le ricevute dei membri in B1.church usano tutti questi anni delle ricevute.

Le ricevute di una sola donazione non sono influenzate, perché riguardano una singola donazione.

## Numeri donatore sulle ricevute {#donor-numbers-on-statements}

Se una persona ha un **Numero donatore** nella sua [scheda persona](../people/adding-people.md), viene stampato sotto nome e indirizzo come "Numero donatore: ..." sulla sua ricevuta, in **Stampa tutte** e sulle ricevute di una sola donazione. Anche i membri lo vedono sulle ricevute che stampano da B1.church. Le persone senza numero donatore vengono stampate come prima.

## Memo delle donazioni sulle ricevute {#gift-memos-on-statements}

Ogni ricevuta elenca ogni donazione con data, metodo, fondo e importo. Quando almeno una donazione di una ricevuta ha un **Memo**, dopo il fondo viene aggiunta una colonna **Memo**, così il donatore può vedere a cosa serviva ciascuna donazione. Le ricevute senza memo mantengono la disposizione a quattro colonne. Le **Note** di una donazione sono interne e non compaiono mai su una ricevuta. I file CSV nello ZIP includono il memo come ultima colonna.

Per indicare una finalità sulla ricevuta, inseriscila come **Memo** della donazione quando [registri la donazione](recording-donations.md), oppure assegnala a un proprio [fondo](funds.md) se vuoi che venga totalizzata separatamente.

## Donazioni in natura sugli estratti conto {#in-kind-gifts}

Una donazione in natura [registrata senza importo](recording-donations.md#in-kind-gifts) compare con il suo oggetto nella colonna **Metodo** ("In natura - Pianoforte verticale") e con un **Importo** vuoto. Non aggiunge nulla al **Totale contributi**, e un fondo che ha ricevuto solo donazioni di questo tipo viene escluso dalla **Ripartizione per fondo**. Le ricevute per una sola donazione e l'estratto conto che un membro stampa in B1.church funzionano allo stesso modo. Nei file CSV dello ZIP, l'importo è 0 e l'oggetto si trova nella colonna `methodDetails`. Una donazione in natura registrata con un importo stampa quell'importo e conta nei totali.

## Formati di ricevuta per Canada, Australia e Nuova Zelanda {#receipt-formats-for-canada-australia-and-new-zealand}

Le chiese al di fuori degli Stati Uniti possono passare alla disposizione ufficiale di ricevuta del proprio paese. Apri le [impostazioni della ricevuta](#statement-settings) e imposta **Formato ricevuta** (che parte da **Standard**) su **Canada - ricevuta ufficiale CRA**, **Australia** oppure **Nuova Zelanda**, poi compila i campi di quel formato: il tuo numero di registrazione (**Numero di registrazione CRA**, **ABN** oppure **Numero di registrazione di beneficenza NZ**), l'**Indirizzo dell'organizzazione**, il **Nome del firmatario autorizzato** e, per il Canada, la **Città di emissione**. Fai clic su **Salva**.

Le ricevute riportano poi la formulazione che l'autorità fiscale si aspetta (per il Canada, "Ricevuta ufficiale ai fini dell'imposta sul reddito" con il riferimento CRA), un numero di ricevuta nel formato `YEAR-DONORID`, l'importo ammissibile calcolato solo sui fondi deducibili e una riga separata per eventuali offerte a fondi non deducibili. I donatori vedono lo stesso blocco di ricevuta quando stampano la propria ricevuta da B1.church.

## Cosa vedono i membri in B1.church {#what-members-see-in-b1church}

La stessa sezione **Donazioni** delle impostazioni controlla ciò che i membri vedono nella propria pagina delle donazioni in B1.church:

- **Storico donazioni dei membri** stabilisce quali anni possono vedere i membri. **Tutti gli anni** è l'impostazione predefinita. **Fino al 2025** (o qualsiasi altro anno, mostrato come **Fino al 2025–2026** quando l'[anno delle ricevute](#statement-year-start-month) non inizia a gennaio) si ferma a quell'anno, quindi i membri non possono visualizzare né stampare un anno successivo finché non lo consenti. Usalo per trattenere l'anno in corso mentre completi correzioni e rimborsi. **Nascosto** rimuove completamente lo storico delle donazioni, i totali annuali e la stampa delle ricevute. I membri possono comunque donare.
- **Nota sulle donazioni** è un breve messaggio mostrato nella pagina delle donazioni del membro e nello storico, e stampato in fondo a ogni ricevuta di donazione, comprese quelle che stampi da qui. Usala per informazioni come la tua politica sui rimborsi.

Queste impostazioni modificano solo ciò che vedono i membri. Da questa pagina puoi comunque stampare qualsiasi anno.

## Prossimi passi {#next-steps}

Se devi rivedere i dettagli delle donazioni prima di generare le ricevute, visita la pagina [Report sulle donazioni](donation-reports.md) oppure controlla i singoli [lotti](batches.md). Per stampare o ristampare la ricevuta di un solo donatore, apri la sua scheda e usa **Ricevuta** nella vista delle donazioni -- vedi [Donazioni nella scheda di una persona](person-giving.md). Tutte le impostazioni della ricevuta sono elencate anche nel [Riferimento delle impostazioni donazioni](giving-settings.md#statement-fields).
