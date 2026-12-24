---
title: "Donazioni non riuscite"
description: "Trova le donazioni ricorrenti e le donazioni una tantum da conto bancario che il gateway di pagamento non ha potuto incassare in B1 Admin, riprova l'addebito, segui le email di promemoria che ricevono i donatori e cancella gli eventi di gateway non riusciti."
---

# Donazioni non riuscite

<div class="article-intro">

Quando l'offerta programmata di un donatore non può essere addebitata, oppure un'offerta bancaria una tantum viene restituita -- una carta scaduta, un pagamento rifiutato, un conto vuoto -- B1 la registra come donazione non riuscita invece di scartarla in silenzio. La pagina **Donazioni non riuscite** le raccoglie tutte in un unico posto, così puoi riprovare l'addebito o fare un follow-up con il donatore, e B1 invia email al donatore per tuo conto finché la donazione non è pagata.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Ti serve il permesso **Visualizza donazioni** per aprire **Donazioni non riuscite**, e **Modifica donazioni** per usare **Riprova**
- Gli addebiti non riusciti vengono segnalati dal webhook del tuo gateway (Stripe o Kingdom Funding). Se la tua chiesa ha collegato Stripe prima che questa funzione esistesse, apri **Impostazioni**, clicca su modifica in **Donazioni** e clicca una volta su **Salva** per aggiornare il webhook. Su Kingdom Funding, assicurati che il webhook nel pannello di controllo di Kingdom Funding invii le transazioni non riuscite oltre a quelle riuscite (vedi [Configurazione delle donazioni online](online-giving-setup.md#failed-recurring-gifts))

</div>

## Come una donazione finisce qui

Ogni volta che Stripe o Kingdom Funding tenta di incassare una donazione ricorrente e il pagamento fallisce, lo comunica a B1, e B1 salva una donazione con lo stato **Non riuscita** per quel tentativo. Le donazioni non riuscite sono escluse dai totali dei lotti, dalla dashboard Riepilogo, dai totali dei fondi, dai progressi delle campagne e dagli estratti conto delle donazioni, così i tuoi report contano solo il denaro effettivamente arrivato. Solo Stripe e Kingdom Funding segnalano a B1 gli addebiti ricorrenti falliti. Un'offerta una tantum da conto bancario compare qui anche se la banca la rifiuta dopo il checkout; le donazioni una tantum rifiutate al checkout non diventano mai un record. Su Kingdom Funding, un addebito fallito viene registrato solo quando B1 può capire di quale metodo di pagamento salvato del donatore si tratta, perché senza un donatore non c'è nessuno a cui inviare un'email e nulla da riprovare.

## La pagina Donazioni non riuscite

Apri il [menu Jump](../introduction.md#getting-around-with-the-jump-menu), espandi **Donazioni** e clicca su **Donazioni non riuscite** (oppure vai su **/donations/failed**). Il sottotitolo sotto il titolo della pagina riassume l'elenco: "3 non riuscite · $275 a rischio". L'importo viene convertito nella valuta della tua chiesa se le donazioni erano in un'altra valuta.

Ogni riga mostra:

- **Persona** -- il donatore, collegato al suo profilo se puoi visualizzare le persone, oppure **Anonimo**
- **Importo** -- nella valuta in cui è stato tentato l'addebito
- **Data** -- la data del tentativo non riuscito
- **Messaggio del gateway** -- il motivo fornito dal gateway, come il messaggio di rifiuto dell'emittente della carta. I messaggi lunghi vengono abbreviati; passa sopra per leggere il testo completo
- **Riprova** -- un pulsante per chi ha **Modifica donazioni**, mostrato quando il tuo gateway può ritentare l'addebito (Stripe o Kingdom Funding)

Quando non c'è nulla in sospeso la pagina dice "Nessuna donazione non riuscita."

## Riprovare un addebito

Una volta che il donatore ha risolto il problema -- ha aggiornato la carta in B1.church, oppure hai aggiunto un nuovo metodo di pagamento per lui (vedi [Gestire i metodi di pagamento di un donatore](person-giving.md#managing-a-donors-payment-methods)) -- clicca su **Riprova** nella riga. Su Stripe, B1 chiede a Stripe di incassare di nuovo la fattura aperta. Su Kingdom Funding, B1 addebita una volta la carta o il conto bancario salvato del donatore per l'importo della donazione.

- Se l'addebito va a buon fine, lo stato della donazione cambia in **Completata**, esce da questo elenco e conta nei totali e negli estratti conto come qualsiasi altra donazione.
- Se l'addebito viene rifiutato di nuovo, la riga resta e in cima alla pagina compare un messaggio: "Il tentativo è stato rifiutato. Chiedi al donatore di aggiornare il suo metodo di pagamento." (oppure l'errore del gateway).

Solo le donazioni il cui stato è ancora **Non riuscita** possono essere ritentate, e solo tramite un gateway che lo supporta. Da questa pagina non puoi cambiare l'importo o il metodo di pagamento; la donazione ricorrente del donatore si modifica dal suo profilo persona alla voce **Ricorrenti**.

## Cosa riceve il donatore {#what-the-donor-receives}

B1 invia automaticamente un'email al donatore, usando l'indirizzo email del suo profilo, così di solito non devi inseguire tu il primo fallimento:

| Quando | Email |
|------|-------|
| Il giorno in cui l'addebito fallisce | "Non siamo riusciti a elaborare la tua donazione ricorrente" |
| 3 giorni dopo, se ancora non pagata | "La tua donazione ricorrente non è ancora andata a buon fine" |
| 7 giorni dopo, se ancora non pagata | "Ultimo promemoria sulla tua donazione ricorrente" |

Ogni email ha come oggetto "La tua donazione ricorrente richiede attenzione", indica l'importo e la data del tentativo, dice che la banca o l'emittente della carta ha rifiutato il pagamento, e contiene un link **Aggiorna il tuo metodo di pagamento** che apre la pagina **Donazioni** del donatore sul tuo sito B1.church. Ogni promemoria viene inviato una sola volta per ogni donazione non riuscita. I donatori senza un indirizzo email nel profilo non ricevono nulla, quindi controlla il **Messaggio del gateway** e contattali in un altro modo.

Se Stripe rinuncia dopo i propri tentativi e annulla la donazione ricorrente, il donatore riceve un'ultima email, "La tua donazione ricorrente è stata annullata", che spiega che non verranno effettuati ulteriori addebiti e lo invita a riattivare la donazione. Una donazione ricorrente che tu o il donatore annullate di proposito non invia alcuna email.

:::tip
Un **trigger del flusso di lavoro** [Donazione ricorrente · Creata](../serving/workflows.md#triggers) può aggiungere un donatore a una lavagna di follow-up quando imposta una nuova pianificazione, ed è un buon modo per verificare che una donazione annullata dopo ripetuti fallimenti sia stata sostituita.
:::

## Eventi di gateway non riusciti nella pagina Lotti {#failed-gateway-events-on-the-batches-page}

Separatamente dalle donazioni non riuscite, B1 tiene un registro degli eventi problematici segnalati dal tuo gateway di pagamento. Quando ce ne sono, in cima a **Donazioni > Lotti** compare un pulsante **Eventi non riusciti (2)**; il numero conta gli eventi non ancora contrassegnati come risolti. Cliccalo per mostrare o nascondere il pannello **Donazioni non riuscite** sotto l'elenco dei lotti.

Ogni evento mostra il tipo di evento e la data, la **Persona** a cui si riferisce (collegata se puoi visualizzare le persone), il nome dell'**Evento** (collegato all'evento nella dashboard del gateway quando il provider lo supporta) e il **Messaggio** del gateway. Una volta gestito un evento, clicca su **Segna come risolto**; la voce passa da rosso a testo normale ed esce dal conteggio. Clicca su **Segna come non risolto** per riaprirla. Per salvare questa modifica serve **Modifica donazioni**.

## Donazioni in sospeso

I bonifici bancari (ACH) richiedono alcuni giorni per essere regolati. Mentre Stripe attende, la donazione compare nel suo lotto con un badge **In sospeso** e il suo importo in arancione; è già conteggiata nel totale del lotto. Quando il pagamento viene regolato diventa **Completata** senza alcuna azione da parte tua. Se la banca lo rifiuta, diventa una donazione non riuscita e compare in questa pagina.

## Articoli correlati

- [Configurazione delle donazioni online](online-giving-setup.md) -- collegare Stripe o Kingdom Funding e configurare il webhook
- [Donazioni sul profilo di una persona](person-giving.md) -- modificare la donazione ricorrente o i metodi di pagamento di un donatore
- [Lotti di donazioni](batches.md) -- dove si trova il pannello **Eventi non riusciti**
- [Registrare le donazioni](recording-donations.md#gift-statuses) -- cosa significano **In sospeso**, **Rimborsata** e **Non riuscita** su una donazione
