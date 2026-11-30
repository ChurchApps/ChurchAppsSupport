---
title: "Donazioni ricorrenti fallite"
description: "Trova in B1 Admin le donazioni ricorrenti che il gateway di pagamento non è riuscito a incassare, riprovale, segui le email di promemoria che ricevono i donatori e chiudi gli eventi falliti del gateway."
---

# Donazioni ricorrenti fallite

<div class="article-intro">

Quando non è possibile addebitare l'offerta programmata di un donatore -- una carta scaduta, un pagamento rifiutato, un conto senza fondi -- B1 la registra come donazione fallita invece di scartarla in silenzio. La pagina **Donazioni fallite** le raccoglie in un unico posto, così puoi riprovare l'addebito o seguire il donatore, e B1 invia al donatore un'email per tuo conto finché l'offerta non viene pagata.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Ti serve il permesso **Visualizza donazioni** per aprire **Donazioni fallite**, e **Modifica donazioni** per usare **Riprova**
- Gli addebiti falliti vengono segnalati dai webhook di Stripe. Se la tua chiesa ha collegato Stripe prima che esistesse questa funzione, apri **Impostazioni**, fai clic su modifica nella sezione **Donazioni** e clicca una volta su **Salva** per aggiornare il webhook (vedi [Configurazione delle donazioni online](online-giving-setup.md#failed-recurring-gifts))

</div>

## Come un'offerta finisce qui {#how-a-gift-ends-up-here}

Ogni volta che Stripe tenta di incassare un'offerta ricorrente e il pagamento fallisce, lo comunica a B1, che salva una donazione con stato **Fallita** per quel tentativo. Le offerte fallite restano escluse dai totali dei lotti, dalla dashboard di riepilogo, dai totali dei fondi, dall'avanzamento delle campagne e dalle ricevute di donazione, così i tuoi report contano solo il denaro arrivato. Solo Stripe segnala a B1 gli addebiti ricorrenti falliti; le offerte una tantum rifiutate al checkout non diventano mai un record.

## La pagina Donazioni fallite {#the-failed-gifts-page}

Apri il [menu Jump](../introduction.md#getting-around-with-the-jump-menu), espandi **Donazioni** e fai clic su **Donazioni fallite** (oppure vai su **/donations/failed**). La pagina si intitola **Donazioni ricorrenti fallite** e il suo sottotitolo riassume l'elenco: "3 fallite · 275 $ a rischio". L'importo viene convertito nella valuta della tua chiesa se le offerte sono state fatte in un'altra valuta.

Ogni riga mostra:

- **Persona** -- Il donatore, collegato alla sua scheda se puoi visualizzare le persone, oppure **Anonimo**
- **Importo** -- Nella valuta in cui era stata tentata l'offerta
- **Data** -- La data del tentativo fallito
- **Messaggio del gateway** -- Il motivo indicato dal gateway, come il messaggio di rifiuto dell'emittente della carta. I messaggi lunghi vengono accorciati; passa il mouse sopra per leggere il testo completo
- **Riprova** -- Un pulsante per chi ha **Modifica donazioni**, mostrato quando il tuo gateway può ritentare l'addebito (Stripe)

Quando non c'è nulla in sospeso la pagina dice "Nessuna donazione ricorrente fallita."

## Riprovare un addebito {#retrying-a-charge}

Una volta che il donatore ha risolto il problema -- ha aggiornato la carta in B1.church, oppure hai aggiunto per lui un nuovo metodo di pagamento (vedi [Gestire i metodi di pagamento di un donatore](person-giving.md#managing-a-donors-payment-methods)) -- fai clic su **Riprova** nella riga. B1 chiede a Stripe di incassare di nuovo la fattura aperta.

- Se l'addebito va a buon fine, lo stato dell'offerta diventa **Completata**, esce da questo elenco e viene conteggiata nei totali e nelle ricevute come qualsiasi altra offerta.
- Se l'addebito viene rifiutato di nuovo, la riga resta e in alto nella pagina compare un messaggio: "Il nuovo tentativo è stato rifiutato. Chiedi al donatore di aggiornare il suo metodo di pagamento." (oppure l'errore del gateway stesso).

Si possono riprovare solo le offerte il cui stato è ancora **Fallita**, e solo tramite un gateway che lo supporta. Da questa pagina non puoi cambiare importo o metodo di pagamento; l'offerta ricorrente del donatore si modifica dalla sua scheda persona, nella sezione **Ricorrenti**.

## Cosa riceve il donatore {#what-the-donor-receives}

B1 invia automaticamente un'email al donatore, usando l'indirizzo email della sua scheda persona, quindi di solito non devi inseguire tu il primo fallimento:

| Quando | Email |
|------|-------|
| Il giorno in cui l'addebito fallisce | "Non siamo riusciti a elaborare la tua offerta ricorrente" |
| 3 giorni dopo, se ancora non pagata | "La tua offerta ricorrente non è ancora andata a buon fine" |
| 7 giorni dopo, se ancora non pagata | "Ultimo promemoria sulla tua offerta ricorrente" |

Ogni email ha come oggetto "La tua donazione ricorrente richiede attenzione", indica l'importo e la data del tentativo, dice che la banca o l'emittente della carta ha rifiutato il pagamento e contiene un link **Aggiorna il tuo metodo di pagamento** che apre la pagina **Donazioni** del tuo sito B1.church. Ogni promemoria viene inviato una sola volta per ogni offerta fallita. I donatori senza un indirizzo email registrato non ricevono nulla, quindi controlla il **Messaggio del gateway** e contattali in un altro modo.

Se Stripe rinuncia dopo i propri tentativi e annulla l'offerta ricorrente, il donatore riceve un'ultima email, "La tua donazione ricorrente è stata annullata", che spiega che non verranno effettuati altri addebiti e lo invita a riattivare l'offerta. Un'offerta ricorrente annullata di proposito da te o dal donatore non invia alcuna email.

:::tip
Un [trigger di flusso di lavoro](../serving/workflows.md#triggers) **Offerta ricorrente · Creata** può aggiungere un donatore a una lavagna di follow-up quando imposta una nuova programmazione, ed è un buon modo per verificare che un'offerta annullata dopo ripetuti fallimenti sia stata sostituita.
:::

## Eventi di gateway falliti nella pagina dei lotti {#failed-gateway-events-on-the-batches-page}

Separatamente dalle offerte fallite, B1 conserva un registro degli eventi problematici segnalati dal gateway di pagamento. Quando ce ne sono, in cima a **Donazioni > Lotti** compare un pulsante **Eventi falliti (2)**; il numero conta gli eventi non ancora contrassegnati come risolti. Fai clic per mostrare o nascondere il pannello **Donazioni fallite** sotto l'elenco dei lotti.

Ogni evento mostra il tipo di evento e la data, la **Persona** a cui si riferisce (collegata se puoi visualizzare le persone), il nome dell'**Evento** (collegato all'evento nella dashboard del gateway quando il fornitore lo supporta) e il **Messaggio** del gateway. Una volta gestito un evento, fai clic su **Segna come risolto**; la voce passa dal rosso al testo normale ed esce dal conteggio. Fai clic su **Segna come non risolto** per riaprirlo. Per salvare questa modifica serve **Modifica donazioni**.

## Offerte in attesa {#pending-gifts}

Le offerte via addebito bancario (ACH) impiegano alcuni giorni per essere accreditate. Mentre Stripe è in attesa, l'offerta compare nel suo lotto con un distintivo **In attesa** e il suo importo in arancione; è già conteggiata nel totale del lotto. Quando il pagamento viene accreditato diventa **Completata** senza alcun intervento da parte tua. Se la banca lo rifiuta, diventa un'offerta fallita e compare in questa pagina.

## Articoli correlati {#related-articles}

- [Configurazione delle donazioni online](online-giving-setup.md) -- collegare Stripe e aggiornarne il webhook
- [Donazioni nella scheda di una persona](person-giving.md) -- modificare l'offerta ricorrente o i metodi di pagamento di un donatore
- [Lotti di donazioni](batches.md) -- dove si trova il pannello **Eventi falliti**
- [Registrare le donazioni](recording-donations.md#gift-statuses) -- cosa significano **In attesa**, **Rimborsata** e **Fallita** su un'offerta
