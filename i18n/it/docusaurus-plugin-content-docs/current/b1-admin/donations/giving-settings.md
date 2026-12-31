---
title: "Riferimento impostazioni donazioni"
description: "Ogni campo della sezione Impostazioni > Donazioni di B1 Admin spiegato: fornitore di pagamento e chiavi, interruttore della commissione di transazione, valuta, tariffe di elaborazione, opzioni delle ricevute e privacy delle donazioni."
---

# Riferimento impostazioni donazioni

<div class="article-intro">

Tutta la configurazione delle donazioni della tua chiesa si trova in una sezione delle **Impostazioni**. Questa pagina illustra ogni campo di **Impostazioni > Donazioni** e della sezione correlata **Privacy donazioni**, spiega cosa fa ciascuno e ti indirizza all'articolo che lo tratta in profondità. Usala quando non sei sicuro di cosa cambi un'impostazione prima di modificarla.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Ti serve il permesso **Modifica impostazioni** nella sezione **Donazioni**. Senza di esso, la sezione **Donazioni** non compare nella pagina Impostazioni
- Tieni a portata di mano le chiavi API del tuo fornitore se stai collegando un gateway (vedi [Configurazione delle donazioni online](online-giving-setup.md))

</div>

## Aprire la sezione

Apri il [menu Jump](../introduction.md#getting-around-with-the-jump-menu), fai clic su **Impostazioni**, poi su **Donazioni** nell'elenco a sinistra (anche il pulsante **Formato ricevuta** della pagina Ricevute di donazione ti porta qui). La vista di sola lettura mostra il tuo fornitore e la valuta, ad esempio "Stripe · USD". Fai clic su **Modifica** per cambiare qualcosa. Ogni campo qui sotto viene salvato insieme quando fai clic su **Salva**, e **Annulla** scarta le modifiche.

## Email quando cambiano le impostazioni delle offerte {#change-alerts}

Quando una modifica potrebbe influire su dove finiscono le tue offerte, B1 invia un'email a tutti coloro che possono modificare le impostazioni della chiesa. L'email, «Le impostazioni delle tue offerte online sono cambiate», indica chi ha fatto la modifica e di cosa si tratta: offerte attivate o rimosse, un nuovo fornitore, nuove chiavi dell'account, una modalità diversa o altre impostazioni del fornitore. Non include mai le chiavi. Modificare solo le commissioni o la valuta, oppure salvare senza modifiche, non invia nulla.

Se ricevi questa email e non te la aspettavi, controlla la sezione **Offerte** e chiedi alla persona indicata al suo interno.

## Gateway di pagamento

### Fornitore

Quale società elabora le tue donazioni online: **Nessuno**, **Stripe**, **Kingdom Funding**, **Paystack** o **PawaPay** (denaro mobile). **PayPal** compare solo se la tua chiesa era già collegata; non viene offerto per le nuove configurazioni. Scegliendo un fornitore compare la frase di configurazione di quel fornitore, con un link alla sua dashboard e i campi chiave qui sotto.

Scegli **Nessuno** per disattivare le donazioni online. B1 rimuove il gateway salvato (chiavi incluse), e la pagina pubblica delle donazioni smette di accettare offerte. Le donazioni registrate non vengono modificate, e puoi comunque scegliere una **Valuta** per le offerte che inserisci a mano.

### Campi delle chiavi

I campi dipendono dal fornitore:

| Fornitore | Campi |
|----------|--------|
| Stripe | **Chiave pubblica**, **Chiave segreta** |
| Kingdom Funding | **Chiave di tokenizzazione**, **Chiave sorgente**, **Chiave webhook** |
| Paystack | **Chiave pubblica**, **Chiave segreta** |
| PawaPay | **Modalità** (**Live** o **Test (sandbox)**), **API Token** |
| PayPal (chiese esistenti) | **Client ID**, **Client Secret** |

I campi segreti non vengono più mostrati dopo il salvataggio; appaiono come `********`. Lascia vuoto un campo segreto per mantenere il valore salvato, oppure incolla una nuova chiave per sostituirlo. La prima volta che scegli un fornitore, e ogni volta che passi da un fornitore a un altro, la chiave segreta è obbligatoria, e B1 rifiuta il salvataggio con "Inserisci la chiave segreta/privata per questo fornitore prima di salvare."

Per Kingdom Funding, Paystack e PawaPay, sotto la frase del fornitore viene mostrato un **URL del webhook** con un pulsante di copia; incollalo nella dashboard del tuo fornitore così B1 viene informato dei pagamenti completati e ricorrenti. Se manca la **Chiave webhook** di Kingdom Funding, un avviso segnala che gli aggiornamenti dei pagamenti vengono rifiutati: inserisci la chiave e salva, poi usa **Importa donazioni mancanti** per importare quelle di cui B1 non è stato informato. Stripe non richiede un passaggio manuale per il webhook: B1 registra il proprio webhook presso Stripe al salvataggio, ed è anche il motivo per cui salvare di nuovo aggiorna gli eventi che Stripe invia (vedi [Donazioni non riuscite](failed-gifts.md)).

### Interruttore della commissione di transazione {#transaction-fee-switch}

L'interruttore **Commissione di transazione** (la sua icona di aiuto dice "Obbliga automaticamente gli utenti a coprire le commissioni di transazione") stabilisce se coprire la commissione di elaborazione è una scelta del donatore oppure è obbligatorio:

- **Disattivato** (predefinito) -- il modulo delle donazioni mostra una casella di spunta, "Aggiungo volentieri ... per coprire le commissioni di transazione così potete trattenere il 100% della mia donazione." La decisione spetta al donatore.
- **Attivato** -- la commissione viene sempre aggiunta. Il modulo mostra "Si applicano commissioni di transazione pari a ..." senza casella di spunta, e il **Totale donazione** include la commissione.

In entrambi i casi, la commissione viene calcolata dalle tariffe indicate in [Commissioni e ricevute](#fees-and-statements), l'offerta viene registrata con l'importo del fondo scelto dal donatore, e l'extra compare come **Commissione di transazione** nell'email di ringraziamento del donatore. B1 non trattiene nulla.

### Valuta

La valuta in cui la tua chiesa riceve e registra le donazioni. Con un fornitore scelto, l'elenco contiene le valute supportate da quel fornitore e una nota ti ricorda di attivare la stessa valuta nella dashboard del fornitore. Con **Nessuno**, sono elencate tutte le valute, con la nota "La valuta in cui la tua chiesa registra le donazioni." Vedi [Scegliere la valuta](online-giving-setup.md#choosing-your-currency) e [Supporto multi-valuta](multi-currency.md).

## Commissioni e ricevute {#fees-and-statements}

### Tariffe di elaborazione {#processing-fee-rates}

Queste tariffe servono a calcolare la commissione mostrata ai donatori (e alle iscrizioni agli eventi a pagamento). I campi mostrati dipendono dal fornitore:

| Fornitore | Campi | Valori iniziali |
|----------|--------|-----------------|
| Stripe | **Tariffa fissa [ Carta di credito ]**, **Commissione di transazione [ Carta di credito ]** (percentuale) | La tariffa standard di Stripe per la tua valuta, ad esempio 0,30 e 2,9 in USD |
| Stripe, solo USD | **Tariffa fissa [ ACH ]** (percentuale), **Limite massimo [ ACH ]** (importo) | 0,8 e 5 |
| PayPal | **Tariffa fissa [ PayPal ]**, **Commissione di transazione [ PayPal ]** | 0,30 e 2,9 |
| Kingdom Funding | **Tariffa fissa [ Kingdom Funding ]**, **Commissione di transazione [ Kingdom Funding ]** | 0,30 e 2,9 |
| PawaPay | **Commissione fissa [ Denaro mobile ]**, **Commissione per transazione [ Denaro mobile ]** | Vuoto (nessuna commissione è offerta finché non inserisci le tue tariffe) |
| Kingdom Funding, offerte bancarie | **Tariffa fissa [ Kingdom Funding ACH ]**, **Commissione di transazione [ Kingdom Funding ACH ]** | Vuoti (le offerte bancarie usano le tariffe delle carte Kingdom Funding) |

La commissione sulla carta è calcolata in modo che la tua chiesa riceva l'intera donazione dopo la quota trattenuta dal processore: `(gift + flat rate) / (1 − percent) − gift`. Per una donazione con carta di 100,00 con 0,30 e 2,9%, al donatore vengono chiesti 3,30. La commissione ACH di Stripe si calcola allo stesso modo dalla percentuale ACH (senza importo fisso), poi viene limitata dal **Limite massimo**: per un'offerta bancaria di 100,00 con lo 0,8% vengono chiesti 0,81. Se hai concordato tariffe particolari con il tuo fornitore, inseriscile qui così l'importo chiesto ai donatori corrisponde a quanto ti viene addebitato. Svuotare un campo ripristina il valore predefinito.

### Commissioni bancarie (ACH) di Kingdom Funding {#kingdom-funding-ach-fees}

Con Kingdom Funding, le donazioni con carta usano **Tariffa fissa [ Kingdom Funding ]** e **Commissione di transazione [ Kingdom Funding ]**, e le donazioni da conto bancario (ACH) usano **Tariffa fissa [ Kingdom Funding ACH ]** e **Commissione di transazione [ Kingdom Funding ACH ]**. Il testo di aiuto sotto i campi lo riassume così: "Lascia vuoti i campi ACH per applicare la commissione della carta, oppure inserisci 0 per nessuna commissione."

- **Vuoto** (il valore predefinito) -- quella parte della commissione bancaria usa il valore della carta, mostrato in grigio nel campo vuoto. Ciascun campo ACH usa il proprio valore di ripiego, quindi puoi impostare solo la percentuale e mantenere la tariffa fissa della carta.
- **0** -- nessuna commissione per quella parte. Inserisci 0 in entrambi i campi ACH per non applicare alcuna commissione alle donazioni bancarie.
- **Qualsiasi altro valore** -- usato per le donazioni bancarie al posto del valore della carta.

La commissione bancaria usa la stessa formula della commissione sulla carta, così la chiesa riceve l'intera donazione. Ad esempio, con **Commissione di transazione [ Kingdom Funding ACH ]** a 3 e **Tariffa fissa [ Kingdom Funding ACH ]** a 0, a un'offerta bancaria di 100,00 vengono chiesti 3,09. Nel modulo di donazione, la commissione segue la scelta del donatore **Carta** / **Conto bancario (ACH)** e viene ricalcolata quando la cambia.

:::info
Cambiare la **Valuta** riempie di nuovo i campi delle commissioni sulla carta con le tariffe standard del fornitore per quella valuta, ma solo se non hai mai salvato valori tuoi. Le tariffe che hai salvato restano invariate.
:::

### Campi delle ricevute {#statement-fields}

Il resto della sezione controlla le ricevute di donazione stampate e ciò che i membri vedono della propria cronologia:

- **Formato ricevuta** -- **Standard**, **Canada - ricevuta ufficiale CRA**, **Australia** o **Nuova Zelanda**. Vedi [Formati di ricevuta per Canada, Australia e Nuova Zelanda](giving-statements.md#receipt-formats-for-canada-australia-and-new-zealand).
- **Codice fiscale** (etichettato **Numero di registrazione CRA**, **ABN** o **Numero di registrazione di ente benefico NZ** per quei formati) e **Indirizzo dell'organizzazione** -- vedi [Codice fiscale e indirizzo dell'organizzazione](giving-statements.md#tax-id-and-organization-address).
- **Nome del firmatario autorizzato** e, per il Canada, **Città di emissione** -- mostrati solo per i formati dei paesi.
- **Cronologia donazioni per i membri** -- **Tutti gli anni**, **Fino al 2025** (o un altro anno) oppure **Nascosta**. Vedi [Cosa vedono i membri in B1.church](giving-statements.md#what-members-see-in-b1church).
- **Inizio anno di riferimento** -- il primo mese del tuo anno di riferimento; **Gennaio**, a meno che il tuo anno fiscale sia diverso. Vedi [Mese di inizio dell'anno di riferimento](giving-statements.md#statement-year-start-month).
- **Dichiarazione fiscale** -- il tuo testo al posto della frase "nessun bene o servizio". Vedi [Dichiarazione fiscale](giving-statements.md#tax-disclaimer).
- **Nota sulle donazioni** -- stampata in fondo alle ricevute e mostrata nelle pagine delle donazioni dei membri, ad esempio la tua politica sui rimborsi.

## Privacy delle donazioni

**Privacy donazioni** è una sezione a sé nell'elenco delle Impostazioni, subito sotto **Donazioni**. Il suo unico interruttore, **Nascondi le donazioni nelle schede persona finché non si fa clic**, tiene gli importi fuori dalla scheda persona finché qualcuno con accesso alle donazioni non fa clic su **Mostra donazioni**. La riga di riepilogo della sezione indica **Mostrate** oppure **Nascoste finché non si fa clic**. Vedi [Privacy delle donazioni](../settings/church-settings.md#giving-privacy) per la procedura e [Donazioni nella scheda di una persona](person-giving.md) per come appare la scheda in entrambi i casi.

## Articoli correlati

- [Configurazione delle donazioni online](online-giving-setup.md) -- collegamento del fornitore passo passo
- [Ricevute di donazione](giving-statements.md) -- le impostazioni delle ricevute in dettaglio
- [Supporto multi-valuta](multi-currency.md) -- come l'impostazione della valuta influisce sui totali
- [Impostazioni della chiesa](../settings/church-settings.md) -- il resto della pagina Impostazioni
