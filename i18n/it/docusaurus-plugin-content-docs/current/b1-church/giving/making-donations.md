---
title: "Fare donazioni nel portale membri di B1.church"
sidebar_label: "Fare una donazione"
description: "Fai un'offerta una tantum o ricorrente alla tua chiesa tramite B1.church, con o senza account, e consulta in seguito la cronologia delle tue donazioni."
---

# Fare una donazione

<div class="article-intro">

Esistono due modi per fare una donazione tramite il sito B1.church della tua chiesa: la pagina pubblica delle donazioni (non richiede l'accesso) e la pagina delle donazioni per i membri (richiede l'accesso). Entrambe usano un modulo sicuro fornito dal fornitore di pagamenti della tua chiesa (la maggior parte delle chiese usa Stripe).

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Per le donazioni pubbliche non serve un account -- basta visitare la pagina **Dona** della tua chiesa.
- Per le donazioni da membro con cronologia e metodi di pagamento salvati, [accedi](../getting-started/logging-in.md) prima al tuo account.

</div>

## Pagina pubblica delle donazioni (senza accesso) {#public-donation-page-no-login-required}

Chiunque può fare una donazione senza creare un account:

1. Vai alla pagina **Dona** della tua chiesa.
2. Il modulo di donazione è mostrato sul lato sinistro della pagina. Se la tua chiesa usa Stripe, scegli prima come vuoi pagare: **Carta di credito/debito** oppure **Conto bancario (ACH)** (**Conto bancario (PAD)** per le chiese canadesi). Poi scegli **Fai una donazione** per un'offerta una tantum, oppure **Fai una donazione ricorrente** per donare secondo una pianificazione, scegliendo la **Frequenza** (**Settimanale**, **Ogni due settimane**, **Mensile**, **Trimestrale** o **Annuale**) e la **Data di inizio**. Le donazioni da conto bancario sono solo una tantum, quindi quei pulsanti scompaiono quando scegli un conto bancario.
3. Inserisci **Nome**, **Cognome** ed **Email**, e completa la verifica **Non sono un robot**. Per una donazione con carta, inserisci i dati della carta; per un conto bancario, accederai alla tua banca tramite Stripe per collegarlo ("Accederai alla tua banca per autorizzare la connessione. Le tue credenziali non vengono mai condivise.").
4. In **Fondi**, inserisci un **Importo** e scegli il **Fondo**. Se la chiesa ha aggiunto una descrizione per il fondo, compare sotto di esso. Clicca su **Aggiungi altro** per dividere la donazione su più fondi, e sull'icona rossa di rimozione per togliere un fondo.
5. Facoltativamente, aggiungi una **Nota (facoltativa)**. Se la chiesa permette ai donatori di coprire i costi di elaborazione, spunta "Aggiungo generosamente" la commissione "per coprire le commissioni della transazione così posso dare il 100% della mia donazione." Il **Importo totale della donazione** si aggiorna sotto. Alcune chiese aggiungono invece la commissione automaticamente e mostrano "Le commissioni di transazione di" l'importo "vengono applicate."
6. Clicca su **Dona** per completare la donazione. Al suo posto compare il messaggio verde "Grazie per la tua donazione!".

Per una donazione una tantum con carta di almeno 0,50 $, sopra i campi della carta può comparire un pulsante **Apple Pay** o **Google Pay**, se il dispositivo lo supporta, seguito da **Oppure paga con** e dai campi normali.

Per donare senza che il tuo nome compaia sulla donazione, spunta **Dona in forma anonima (solo donazioni una tantum)**. I campi del nome e l'opzione ricorrente scompaiono.

Sul lato destro della pagina, sotto **Gestisci donazioni**, trovi un link a **Istruzioni per il pagamento ACH** se preferisci donare tramite bonifico bancario. C'è anche un pulsante **Accedi** (e un link **Accedi per gestire le donazioni esistenti** sotto il modulo) se vuoi accedere per usare funzioni aggiuntive come la cronologia delle donazioni.

La schermata **Donazioni** del portale membri (`/mobile/donate`) mostra lo stesso modulo quando non hai effettuato l'accesso, con l'intestazione "Sostieni" la tua chiesa e sotto "Hai già un account? **Accedi per gestire le donazioni ricorrenti e vedere la cronologia.**" Se la tua chiesa non ha ancora collegato alcun fornitore di pagamenti, i visitatori non registrati vedono invece "Le donazioni non sono ancora configurate per questa chiesa".

:::tip
Se hai già effettuato l'accesso quando visiti la pagina pubblica delle donazioni, verrai reindirizzato automaticamente alla pagina delle donazioni per i membri, dove hai accesso alla cronologia completa e ai metodi di pagamento salvati. Se hai seguito un link per donare, il modulo si apre subito, con **Ricorrente** preselezionato quando il link lo chiedeva.
:::

## Link di donazione e codici QR {#giving-links-and-qr-codes}

La tua chiesa può condividere un link o un codice QR che apre la pagina delle donazioni con un fondo e un importo già scelti, oppure con **Ricorrente** già selezionato per un appello "dona ogni mese". Quando il link imposta il fondo, gli altri fondi sono bloccati e **Aggiungi altro** è nascosto; quando imposta l'importo, anche il campo **Importo** è bloccato, così doni esattamente ciò che l'appello chiedeva. Puoi comunque passare da una donazione una tantum a una ricorrente. I membri che hanno effettuato l'accesso arrivano al modulo Dona con la scelta ricorrente riportata; il fondo e l'importo del link si applicano solo al modulo per gli ospiti.

## Pagina delle donazioni per i membri (con accesso) {#member-donation-page-logged-in}

Quando hai effettuato l'accesso, la schermata **Donazioni** del portale membri mostra in alto un pulsante **Dona** e un pulsante **Stampa estratto conto**, seguiti da queste sezioni:

- **Quest'anno** (con l'anno in corso nel titolo) -- Il totale delle tue donazioni da inizio anno e il numero di offerte, con un link **Tutta la cronologia**. Vedi [Cronologia delle donazioni](./donation-history.md) per i dettagli.
- **Ricorrenti** -- Le tue donazioni programmate, con un link **Gestisci**.
- **Attività recenti** -- Le tue ultime tre donazioni, con un link **Ripeti l'ultima offerta** che apre il modulo di donazione.
- **Metodi di pagamento** -- Le tue carte e i conti bancari salvati (ognuno con la sua scadenza, oppure l'email per un conto PayPal), con un link **Gestisci** per aggiungere una carta o un conto bancario e modificare o rimuovere quelli salvati. "Nessun metodo di pagamento salvato." finché non ne aggiungi uno.
- Una scheda con l'avanzamento di una campagna, se la tua chiesa ha una campagna attiva -- vedi [Impegni per una campagna](#campaign-pledges) più sotto.

**Ripeti l'ultima offerta** compare solo dopo che hai donato almeno una volta, e il pulsante **Dona** solo quando la tua chiesa accetta donazioni online.

Per donare:

1. Apri la pagina delle donazioni dalla scheda **Dona** della tua chiesa, dal pulsante **Dona** nella sezione **Donazioni** della tua [Dashboard Home](../getting-started/navigating.md#home), oppure da **Cronologia** nella sezione **Donazioni** della tua [pagina Me](../getting-started/me-page.md). Nella pagina Donazioni, tocca **Dona** per aprire il modulo di donazione.
2. **Fai una donazione** (una tantum) è selezionato quando si apre il modulo; tocca **Fai una donazione ricorrente** per donare invece secondo una pianificazione, poi scegli la **Data di inizio** e la **Frequenza**. Toccare di nuovo la scelta già selezionata chiude il modulo.
3. Scegli il metodo di pagamento. Il menu **Metodo** elenca le tue carte e i conti bancari salvati (ad esempio "Visa ****4242"). Se non ne hai ancora, compaiono invece i campi della carta sotto **Inserisci i dati della carta** -- su Stripe la carta viene salvata automaticamente nel tuo account, quindi la trovi nel menu la volta successiva; per pagare da un conto bancario su Stripe, aggiungilo prima in **Metodi di pagamento** (vedi [Gestire i metodi di pagamento](./donation-history.md#managing-payment-methods)). Le chiese che usano Paystack o Kingdom Funding offrono anche **Inserisci nuova carta** nel menu, una casella **Salva questa carta per le prossime donazioni** e un pulsante **Usa invece un metodo di pagamento salvato**.
4. Sotto **Fondo**, scegli il fondo a cui vuoi donare e inserisci l'**Importo** (almeno 0,50 $); clicca su **Aggiungi altro** per donare a più di un fondo. Sotto il fondo compare una breve descrizione quando la chiesa ne ha aggiunta una. L'elenco mostra solo i fondi che la chiesa mette a disposizione dei donatori, anche se sei un membro dello staff che può vedere altri fondi in B1 Admin. Aggiungi una **Nota (facoltativa)** se vuoi, e spunta la casella per coprire la commissione della transazione quando la chiesa la offre.
5. Clicca su **Anteprima donazione**. L'**Anteprima donazione** elenca il tuo nome, il metodo di pagamento, il tipo di donazione, la data (oppure la data di inizio e la frequenza per una donazione ricorrente), la tua nota, ogni fondo con il suo importo, la commissione della transazione se la copri e il totale. Clicca su **Dona** per completarla, oppure su **Annulla** per tornare indietro e modificare qualcosa. Per uscire dal modulo del tutto, tocca **Torna alle donazioni**.

Dopo l'elaborazione della donazione, "Grazie per la tua donazione." (oppure "Donazione ricorrente creata. Grazie per la tua donazione.") compare per qualche secondo e la donazione è visibile nella tua [cronologia delle donazioni](./donation-history.md). Le chiese che usano PayPal mostrano qui anche i pulsanti **PayPal** per le donazioni una tantum; dopo aver approvato su PayPal, scegli **Dona** per completare.

Se la chiesa non ha ancora creato alcun fondo, il modulo dice "Non sono stati configurati fondi per le donazioni per questa chiesa. Contatta il tuo amministratore."

:::info
Se le donazioni effettuate sono state registrate in più di una valuta, il totale da inizio anno e il totale della cronologia vengono convertiti nella valuta della tua chiesa, con una nota **Convertito ai tassi di cambio correnti** sotto. Le singole donazioni nella tua cronologia continuano a mostrare la valuta originale.
:::

## Metodi di pagamento {#payment-methods}

Le donazioni vengono elaborate in modo sicuro dal fornitore di pagamenti collegato dalla tua chiesa. Con cosa puoi pagare dipende da quel fornitore:

- **Stripe** -- carta di credito o di debito (inclusi Apple Pay e Google Pay per le donazioni una tantum), oppure conto bancario (ACH negli Stati Uniti, addebito diretto pre-autorizzato in Canada).
- **Kingdom Funding** -- carta di credito o di debito, oppure conto bancario (ACH), scelto con l'interruttore **Carta** / **Conto bancario (ACH)**. La tua chiesa può applicare una commissione di elaborazione diversa per le donazioni da conto bancario, quindi la commissione proposta per coprire le spese si aggiorna quando passi da **Carta** a **Conto bancario (ACH)**.
- **Paystack** (chiese in Africa) -- carte locali, denaro mobile e bonifico bancario, nella tua valuta locale; il pagamento si completa in una finestra Paystack sicura.
- **PawaPay** (denaro mobile in Africa) -- scegli la tua **Rete di denaro mobile**, inserisci il tuo **Numero di telefono per denaro mobile**, e approva l'offerta con il tuo PIN su quel telefono. Vedi [Donare con il denaro mobile](#mobile-money).
- **PayPal e Venmo** -- le chiese che hanno già attivato PayPal mostrano i pulsanti **PayPal** e **Venmo** sopra i campi della carta per le offerte una tantum. Le donazioni ricorrenti usano i campi della carta.

Quando hai effettuato l'accesso, i tuoi metodi di pagamento possono essere salvati per usi futuri, così la prossima volta doni più velocemente.

### Donare con il denaro mobile {#mobile-money}

Quando la tua chiesa usa PawaPay, il modulo delle offerte chiede una **Rete di denaro mobile** e un **Numero di telefono per denaro mobile** invece di una carta:

1. Scegli la tua rete e inserisci il numero nel modo in cui lo diresti di solito, con o senza prefisso internazionale.
2. Alcune reti richiedono prima un codice una tantum. Il modulo ti dice cosa comporre, e inserisci il codice in **Codice dalla tua rete**.
3. Fai clic su **Dona**. Compare **Approva il pagamento**, e il telefono chiede il tuo PIN del denaro mobile. Con Wave, fai clic su **Apri Wave** e approva lì.
4. Tieni aperta la pagina finché non compare "Grazie per la tua donazione."

Se fai clic su **Smetti di attendere** e approvi il pagamento in seguito, premi di nuovo il pulsante di donazione con gli stessi dati. Viene usato il pagamento che hai già effettuato, e non ti viene chiesto di pagare due volte. Le offerte con denaro mobile sono solo una tantum.

:::info Donare con conto bancario senza accedere
Se doni come ospite (senza aver effettuato l'accesso) tramite conto bancario, il conto deve essere verificato istantaneamente accedendo al proprio istituto bancario. Se non è possibile, vedrai il messaggio: "Impossibile verificare istantaneamente questo conto bancario. Dona con carta oppure accedi e aggiungi il conto bancario nel tuo profilo delle donazioni." I conti bancari che richiedono alcuni giorni di verifica possono essere aggiunti solo dopo aver effettuato l'accesso.
:::

:::warning
Se la tua donazione non va a buon fine, controlla attentamente i dati di pagamento e riprova. Se il problema persiste, contatta la segreteria della tua chiesa per assistenza.
:::

## Impegni per una campagna {#campaign-pledges}

Quando la tua chiesa avvia una campagna di donazioni, sulla pagina Donazioni (e sulla pagina pubblica delle donazioni) compare una scheda della campagna. Mostra il nome, le date e la descrizione della campagna, una barra di avanzamento con la percentuale raggiunta e "*importo* donato su *obiettivo* obiettivo • *importo* impegnato".

Se la tua chiesa permette di fare impegni, anche i membri che hanno effettuato l'accesso vedono il pulsante **Fai un impegno**:

1. Tocca **Fai un impegno**. La finestra spiega "Impegna un importo che intendi donare per questa campagna."
2. Inserisci il tuo **Importo dell'impegno** e tocca **Salva** (oppure **Annulla**).

La scheda mostra poi "Hai impegnato" il tuo importo, quanto ne hai già donato, e uno stato -- **Non iniziato**, **In corso**, **Completato** oppure **Oltre l'impegno**. Tocca **Aggiorna impegno** per cambiare l'importo. Gli impegni sono una dichiarazione di intenti; le donazioni al fondo della campagna vengono conteggiate man mano che doni.

## Prossimi passi {#next-steps}

- [Cronologia delle donazioni](./donation-history.md) -- Consulta le tue donazioni passate e stampa gli estratti conto
