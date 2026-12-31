---
title: "Endpoint Donazioni"
description: "Riferimento degli endpoint dell'API Giving di ChurchApps: donazioni, lotti, fondi, campagne e impegni, gateway, abbonamenti e metodi di pagamento, con le regole di autenticazione e dei permessi."
---

# Endpoint Donazioni

<div class="article-intro">

Il modulo Giving (donazioni) gestisce le donazioni, i fondi, le campagne di impegni, l'elaborazione dei pagamenti, gli abbonamenti e le relative operazioni finanziarie. Supporta più gateway di pagamento (Stripe, PayPal), gestisce donazioni una tantum e ricorrenti, tiene traccia dei lotti di donazioni, registra gli impegni collegati alle campagne e fornisce l'elaborazione dei webhook per gli eventi di pagamento asincroni.

</div>

**Percorso base:** `/giving`

## Donazioni

Percorso base: `/giving/donations`

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | Donations.View or own personId | Elenca tutte le donazioni. Filtra con `?batchId=` oppure `?personId=`. Donations.Enter senza Donations.View può usare `?batchId=` solo per un lotto aperto (`401` per uno chiuso o per qualsiasi altro filtro). Con `?personId=`, le offerte destinate a fondi non deducibili vengono escluse (come nelle ricevute di donazione) a meno che un chiamante con Donations.View non aggiunga `&includeNonDeductible=1`, cosa che fa la scheda persona di B1Admin. Con `?startDate=&endDate=` invece (solo Donations.View), restituisce le donazioni con data compresa nell'intervallo (estremi inclusi); entrambe le date sono obbligatorie nel formato `YYYY-MM-DD`, altrimenti `400`. Le pagine delle ricevute di donazione di B1Admin richiedono in questo modo un anno solare anziché l'intera storia della chiesa |
| GET | `/:id` | JWT | Donations.View or Donations.Enter | Ottiene una donazione per ID. Donations.Enter senza Donations.View riceve `401` a meno che il lotto della donazione non sia aperto |
| GET | `/my` | JWT | — | Ottiene le donazioni dell'utente corrente |
| GET | `/my/summary?year=` | JWT | — | Totale delle donazioni dell'utente corrente per un anno (per default l'anno in corso): `{ year, total, count, currency, isConverted }`, con i totali convertiti nella valuta della chiesa. Alimenta l'anteprima delle donazioni nella home page del membro |
| GET | `/summary` | JWT | Donations.ViewSummary | Ottiene il riepilogo delle donazioni. Filtra con `?startDate=&endDate=&type=`. Usa `type=person` per la suddivisione per persona |
| GET | `/kpis?startDate=&endDate=&fundId=` | JWT | Donations.ViewSummary | Totali del cruscotto per l'intervallo di date (dal 2000 fino ad oggi se omesse), facoltativamente per un solo fondo: `{ totalGiving, avgGift, donorCount, donationCount, currency, isConverted, amountsByCurrency }`. Conteggia solo le donazioni con stato `complete` o non impostato. Gli importi vengono convertiti nella valuta della chiesa con i tassi di cambio del server |
| GET | `/exchange-rates` | JWT | — | La valuta della chiesa e la tabella dei tassi di cambio del server per essa: `{ base, rates, asOf }`. `base` è la valuta del primo gateway, altrimenti l'impostazione `currency` della chiesa, altrimenti `usd`; `rates` è vuoto quando non sono disponibili tassi. I tassi non vengono mai accettati dal client |
| GET | `/failed` | JWT | Donations.View | Elenca le donazioni con stato `failed`, dalla più recente. Ogni riga aggiunge `gatewayMessage` (l'ultimo messaggio di errore registrato per il cliente del gateway del donatore) e `canRetry` (vero quando uno dei gateway della chiesa supporta il nuovo tentativo). Ritenta una donazione con `POST /giving/donate/retry/:donationId` |
| POST | `/` | JWT | Donations.Edit or Donations.Enter | Crea o aggiorna le donazioni (lotto). Con solo Donations.Enter, sia il lotto di destinazione sia (per un aggiornamento) il lotto attuale della donazione devono essere aperti, e le offerte dal gateway (quelle con un `transactionId`) non possono essere modificate; altrimenti `403 { "error": "This batch is closed." }` |
| DELETE | `/:id` | JWT | Donations.Edit or Donations.Enter | Elimina una donazione. Solo Donations.Enter: la donazione deve trovarsi in un lotto aperto e non essere un'offerta dal gateway, altrimenti `403` |

### Esempio: elencare le donazioni per lotto

```
GET /giving/donations?batchId=abc-123
Authorization: Bearer <token>
```

```json
[
  {
    "id": "don-456",
    "batchId": "abc-123",
    "personId": "per-789",
    "donationDate": "2025-03-15T00:00:00.000Z",
    "amount": 100.00,
    "method": "card"
  }
]
```

### Esempio: ottenere il riepilogo delle donazioni

```
GET /giving/donations/summary?startDate=2025-01-01&endDate=2025-12-31
Authorization: Bearer <token>
```

```json
[
  {
    "week": "2025-01-06",
    "fund": "General Fund",
    "totalAmount": 2500.00,
    "count": 15
  }
]
```

## Lotti di donazioni {#donation-batches}

Percorso base: `/giving/donationbatches`

Eliminare un lotto elimina anche tutte le donazioni contenute nel lotto.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/?startDate=` | JWT | Donations.ViewSummary or Donations.Enter | Elenca tutti i lotti di donazioni, oppure, con `startDate` (`YYYY-MM-DD`, altrimenti `400`), solo quelli datati da quella data in poi. Donations.Enter senza Donations.ViewSummary, Donations.View o Donations.Edit riceve solo i lotti aperti |
| GET | `/:id` | JWT | Donations.ViewSummary or Donations.Enter | Ottiene un lotto di donazioni per ID. Stessa regola: un lotto chiuso restituisce `404` per Donations.Enter da solo |
| POST | `/` | JWT | Donations.Edit or Donations.Enter | Crea o aggiorna i lotti di donazioni. Solo Donations.Enter: l'aggiornamento di un lotto esistente richiede che sia aperto, altrimenti `403 { "error": "This batch is closed." }`. `status` viene ignorato qui, quindi salvare un lotto non può riaprirlo |
| POST | `/:id/close` | JWT | Donations.Edit | Chiude un lotto: imposta `status` su `closed`, `closedDate` sull'ora attuale e `closedBy` sull'ID utente del chiamante. Restituisce il lotto |
| POST | `/:id/reopen` | JWT | Donations.Edit | Riapre un lotto: imposta `status` su `open` e azzera `closedDate` e `closedBy`. Restituisce il lotto |
| DELETE | `/:id` | JWT | Donations.Edit | Elimina un lotto e tutte le sue donazioni |

Ogni lotto include `status` (`open` oppure `closed`; i lotti nuovi ed esistenti sono `open`), `closedDate` e `closedBy`. Donations.Edit può modificare le donazioni in qualsiasi lotto; Donations.Enter (mostrato come **Inserisci donazioni** nell'editor dei ruoli) può solo leggere, aggiungere, modificare o eliminare donazioni e ripartizioni tra fondi mentre il loro lotto è aperto, e da solo non vede i lotti chiusi.

## Donazioni (pagamento)

Percorso base: `/giving/donate`

Gestisce il flusso di donazione rivolto al pubblico, inclusi addebiti, abbonamenti, webhook e calcolo delle commissioni, oltre alle azioni del personale su una donazione a posteriori: ritentare un pagamento non riuscito e rimborsare una donazione completata. [Architettura Giving](../../architecture/giving.md) descrive il flusso da un capo all'altro.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/gateways/:churchId` | Public | — | Ottiene i gateway di pagamento disponibili per una chiesa (solo chiavi pubbliche) |
| POST | `/client-token` | JWT | — | Genera un token client per l'inizializzazione del gateway |
| POST | `/create-order` | JWT | — | Crea un ordine di pagamento (checkout in stile PayPal) |
| POST | `/charge` | JWT | — | Elabora un addebito di donazione una tantum |
| POST | `/subscribe` | JWT | — | Crea un abbonamento di donazione ricorrente |
| POST | `/log` | Public | — | Registra una donazione. Corpo: `{ donation, fundData }` |
| POST | `/webhook/:provider` | Public | — | Riceve gli eventi webhook di pagamento (Stripe, PayPal). Richiede `?churchId=` |
| POST | `/retry/:donationId` | JWT | Donations.Edit | Ritenta un pagamento non riuscito tramite il gateway. La donazione deve avere stato `failed` e un `transactionId`, e la chiesa deve avere un gateway che supporta i nuovi tentativi (Stripe, e solo per le fatture di abbonamento non riuscite, i cui ID transazione iniziano con `in_`). Chiede al gateway di pagare di nuovo la fattura, il che addebita il donatore; una volta pagata, lo stato della donazione diventa `complete` e la risposta è `{ success: true }`. `404` quando la donazione non viene trovata; `400` con `{ error }` per ogni altro rifiuto o per un nuovo tentativo che non va a buon fine |
| POST | `/refund/:donationId` | JWT | Donations.Edit | Rimborsa ciò che resta di una donazione tramite gateway. Un rimborso parziale viene effettuato nel gateway stesso e arriva all'offerta tramite il webhook (vedi [Rimborsi](../../architecture/giving.md#refunds)). La donazione deve avere stato `complete` (o nessuno) e un `transactionId`, e la chiesa deve avere un gateway che supporta i rimborsi (Stripe, per gli ID transazione che iniziano con `ch_` o `pi_`). Crea il rimborso presso il gateway, che restituisce il denaro al donatore, poi imposta lo stato della donazione su `refunded` e restituisce `{ success: true, refundId }`. `404` quando la donazione non viene trovata; `400` con `{ error }` per ogni altro rifiuto o per un rimborso che fallisce |
| POST | `/replay-stripe-events` | JWT | Donations.Edit | Riproduce gli eventi Stripe per un intervallo di date. Corpo: `{ startDate, endDate, dryRun }`. Le date oltre la cronologia di eventi di 30 giorni di Stripe vengono compilate dai suoi addebiti, fino al 1° febbraio 2026; i pagamenti rimborsati e contestati tornano come `skipped` |
| POST | `/fee` | Pubblico | — | Calcola le commissioni di transazione. Corpo: `{ type, provider, gatewayId, amount, currency }`. Richiede `?churchId=`. Con `provider` o `gatewayId`, `type: "ach"` restituisce la commissione del conto bancario (ACH), e qualsiasi altro `type` o assente restituisce la commissione della carta; senza nessuno dei due, `type` deve essere `creditCard` o `ach` |
| POST | `/captcha-verify` | Public | — | Verifica il token reCAPTCHA. Corpo: `{ token, churchId? }`. Una risposta umana restituisce `{ response: "human", pass }`, dove `pass` è un lasciapassare firmato per le donazioni degli ospiti valido per 10 minuti (e solo per `churchId` quando ne viene inviato uno) |
| POST | `/register-domain` | Public | — | Registra un dominio del sito web presso il gateway Stripe della chiesa come dominio per i metodi di pagamento, cosa che i pagamenti con portafoglio digitale come Apple Pay richiedono su quell'host. Corpo: `{ churchId, domain }`. Il dominio deve essere il sottodominio `b1.church` della chiesa o un dominio personalizzato che appartiene alla chiesa, altrimenti `400`. Restituisce `{ registered: true, created }`, oppure `{ registered: false, reason }` con `reason` `local` (localhost) o `unsupported`. Una chiamata ripetuta per la stessa chiesa e lo stesso dominio entro un'ora restituisce `{ registered: true, created: false }` senza contattare il gateway. `404` quando la chiesa non ha un gateway Stripe; `502` quando la chiamata al gateway fallisce |

Un chiamante che non ha effettuato l'accesso, o il cui accesso non appartiene ancora a una chiesa, è un **ospite** sulle route dei pagamenti.

Quando l'API viene eseguita con `CAPTCHA_ENFORCE=true`, le chiamate degli ospiti a `/giving/donate/create-order`, `/charge`, `/subscribe`, `/giving/paymentmethods/addcard` e `/giving/paymentmethods/ach-setup-intent-anon` (e alle chiamate `POST /content/registrations/register` a pagamento fatte da ospiti) devono includere quel `captchaPass` nel corpo, altrimenti restituiscono 403 `Captcha verification required`. Il lasciapassare può essere riutilizzato finché non scade, perché il flusso Stripe per gli ospiti effettua due chiamate (aggiunta della carta, poi addebito). Le chiamate di membri della chiesa connessi non sono interessate. `CAPTCHA_ENFORCE` è impostato di default su `false`; i moduli di donazione per gli ospiti di `@churchapps/apphelper` inviano automaticamente il lasciapassare.

Queste route `/giving` restituiscono anche `429` dopo troppi tentativi in un'ora. I chiamanti con Donations.Edit sono esentati, tranne che su `create-order`. `ach-setup-intent-anon` conta sempre come tentativo di ospite.

| Chiamante | Tentativi all'ora | Pagamenti rifiutati all'ora |
|---|---|---|
| Ospite | 60 per indirizzo IP, e 600 tentativi di ospiti per l'intera chiesa | 15 per indirizzo IP |
| Membro connesso | 200 per accesso | 15 per accesso |

### Esempio: elaborare un addebito di donazione

```
POST /giving/donate/charge
Authorization: Bearer <token>

{
  "provider": "stripe",
  "amount": 50.00,
  "currency": "usd",
  "person": { "id": "per-123", "email": "donor@example.com" },
  "funds": [{ "id": "fund-001", "name": "General Fund", "amount": 50.00 }],
  "church": { "name": "First Church", "subDomain": "firstchurch" }
}
```

```json
{
  "id": "ch_abc123",
  "status": "succeeded",
  "provider": "stripe"
}
```

### Esempio: creare un abbonamento ricorrente

```
POST /giving/donate/subscribe
Authorization: Bearer <token>

{
  "provider": "stripe",
  "amount": 100.00,
  "customerId": "cus_abc123",
  "interval": { "interval_count": 1, "interval": "month" },
  "billing_cycle_anchor": 1710460800,
  "person": { "id": "per-123", "email": "donor@example.com" },
  "funds": [{ "id": "fund-001", "name": "General Fund", "amount": 100.00 }],
  "church": { "name": "First Church", "subDomain": "firstchurch" }
}
```

```json
{
  "id": "sub_xyz789",
  "status": "active",
  "provider": "stripe"
}
```

## Fondi

Percorso base: `/giving/funds`

Visualizzare i fondi non richiede alcun permesso, ma `GET /` include i fondi nascosti (con `visible` impostato su `false`) solo per i chiamanti con Donations.View o Donations.Edit.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | — | Elenca tutti i fondi |
| GET | `/:id` | JWT | — | Ottiene un fondo per ID |
| GET | `/churchId/:churchId` | Public | — | Ottiene tutti i fondi di una specifica chiesa (pubblico) |
| GET | `/public/:churchId/:fundId/total?startDate=&endDate=` | Public | — | Ottiene il totale delle donazioni di un fondo: `{ fundId, totalAmount, donationCount }`. Alimenta l'elemento `campaignProgress` del costruttore di siti web |
| POST | `/` | JWT | Donations.Edit | Crea o aggiorna i fondi |
| DELETE | `/:id` | JWT | Donations.Edit | Elimina un fondo |

## Donazioni per fondo

Percorso base: `/giving/funddonations`

Tiene traccia di come le singole donazioni vengono ripartite tra i fondi.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | Donations.View | Elenca le donazioni per fondo. Filtra con `?batchId=`, `?donationId=`, `?personId=`, `?fundId=` oppure `?fundName=`. Facoltativamente aggiungi `?startDate=&endDate=` per filtrare per data. Donations.Enter senza Donations.View può usare `?batchId=` o `?donationId=` solo per un'offerta in un lotto aperto |
| GET | `/:id` | JWT | Donations.View | Ottiene una donazione per fondo per ID |
| GET | `/my` | JWT | — | Ottiene le donazioni per fondo dell'utente corrente |
| GET | `/totals?fundId=&startDate=&endDate=` | JWT | Donations.View | Totale donato a un fondo, nella valuta della chiesa: `{ totalAmount, currency, isConverted, amountsByCurrency }`. `fundId` è obbligatorio (altrimenti `400`); l'intervallo di date si applica solo quando vengono inviate entrambe le date. Conteggia solo le donazioni con stato `complete` o non impostato |
| POST | `/` | JWT | Donations.Edit or Donations.Enter | Crea o aggiorna le donazioni per fondo (lotto). Solo Donations.Enter: la donazione padre deve trovarsi in un lotto aperto e non essere un'offerta dal gateway, altrimenti `403` |
| DELETE | `/:id` | JWT | Donations.Edit or Donations.Enter | Elimina una donazione per fondo. Stessa regola del lotto aperto per Donations.Enter |

## Campagne

Percorso base: `/giving/campaigns`

Una campagna è una raccolta di impegni collegata a un solo fondo. Campi: `fundId`, `name`, `description`, `goalAmount`, `startDate`, `endDate` (facoltativo), `showPublic` e `allowSelfPledge`. Il progresso confronta gli impegni con le donazioni: l'importo donato è la somma delle donazioni per fondo al fondo della campagna, relative a donazioni con data da `startDate` fino a `endDate` (senza scadenza quando non c'è `endDate`) con stato `complete` o non impostato, raggruppate per persona.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | — | Elenca le campagne della chiesa, ordinate per data di inizio, poi per nome |
| GET | `/:id` | JWT | — | Ottiene una campagna per ID |
| GET | `/churchId/:churchId` | Public | — | Progresso delle campagne pubbliche di una chiesa: quelle con `showPublic` attivo la cui `endDate` non è ancora passata. Restituisce `[{ campaign, totalPledged, totalGiven, pledgeCount, donorCount }]`, senza dati per persona |
| GET | `/progress` | JWT | Donations.ViewSummary | Totali di progresso per ogni campagna: `[{ campaign, totalPledged, totalGiven, pledgeCount, donorCount }]` |
| GET | `/progress/people` | JWT | Donations.ViewSummary | Una riga per persona per campagna, su tutte le campagne: `[{ campaignId, campaignName, personId, pledgeId, pledgedAmount, givenAmount, status }]`. `status` è `notStarted`, `inProgress`, `fulfilled`, `beyondPledged` oppure `nonPledged` (ha donato senza impegnarsi). Le offerte senza persona sono raggruppate sotto `personId: null` |
| GET | `/:id/progress` | JWT | Donations.ViewSummary | Totali di progresso di una campagna, più `rows` con la stessa suddivisione per persona (senza `campaignName`). `404` quando la campagna non viene trovata |
| POST | `/` | JWT | Donations.Edit | Crea o aggiorna le campagne (batch) |
| DELETE | `/:id` | JWT | Donations.Edit | Elimina una campagna (cancellazione logica) ed elimina in modo permanente i suoi impegni |

## Impegni

Percorso base: `/giving/pledges`

Un impegno è l'importo che una persona si impegna a donare a una campagna: `{ campaignId, personId, amount }`. Una persona ha un solo impegno per campagna. Le route `/my` permettono a un membro connesso di gestire i propri impegni.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | Donations.View or own personId | Elenca gli impegni. Filtra con `?campaignId=` (solo Donations.View) oppure `?personId=`. Senza Donations.View, il chiamante deve passare il proprio `personId` |
| GET | `/:id` | JWT | Donations.View | Ottiene un impegno per ID |
| GET | `/my` | JWT | — | Gli impegni dell'utente corrente con il progresso: `[{ pledge, campaign, givenAmount, status }]`. `givenAmount` è quanto ha donato verso quella campagna e `status` usa gli stessi valori del progresso della campagna |
| POST | `/` | JWT | Donations.Edit | Crea o aggiorna gli impegni (batch). Un nuovo impegno per una persona che ne ha già uno in quella campagna aggiorna l'impegno esistente invece di aggiungerne un secondo |
| POST | `/my` | JWT | — | Crea o modifica l'impegno dell'utente corrente per una campagna. Corpo: `{ campaignId, amount }`. `amount` deve essere maggiore di zero e la campagna deve avere `allowSelfPledge` attivo, altrimenti `400`. Un impegno esistente per quella campagna viene aggiornato |
| DELETE | `/:id` | JWT | Donations.Edit | Elimina un impegno |
| DELETE | `/my/:id` | JWT | — | Elimina uno degli impegni personali dell'utente corrente. `401` quando l'impegno non è suo o non esiste |

## Gateway

Percorso base: `/giving/gateways`

Gestisce le configurazioni dei gateway di pagamento (Stripe, PayPal, ecc.). I segreti dei gateway sono cifrati a riposo.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | — | Elenca tutti i gateway della chiesa |
| GET | `/:id` | JWT | Settings.Edit | Ottiene un gateway per ID |
| GET | `/churchId/:churchId` | Public | — | Ottiene i gateway di una chiesa (solo chiavi pubbliche) |
| GET | `/configured/:churchId` | Public | — | Verifica se una chiesa ha un gateway di pagamento configurato |
| POST | `/` | JWT | Settings.Edit | Crea o aggiorna i gateway (cifra le chiavi, configura i webhook e i prodotti) |
| PATCH | `/:id` | JWT | Settings.Edit | Aggiorna parzialmente un gateway |
| DELETE | `/:id` | JWT | Settings.Edit | Elimina un gateway (rimuove anche i suoi webhook) |

### Esempio: verificare la configurazione del gateway

```
GET /giving/gateways/configured/church-123
```

```json
{
  "configured": true
}
```

## Clienti

Percorso base: `/giving/customers`

Collega le persone ai record cliente del gateway di pagamento.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | Donations.ViewSummary | Elenca tutti i clienti |
| GET | `/:id` | JWT | Donations.ViewSummary or own record | Ottiene un cliente per ID |
| GET | `/:id/subscriptions` | JWT | Donations.ViewSummary or own record | Ottiene gli abbonamenti del gateway per un cliente |
| DELETE | `/:id` | JWT | Donations.Edit | Elimina un cliente |

## Abbonamenti

Percorso base: `/giving/subscriptions`

Gestisce gli abbonamenti di donazione ricorrenti.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | Donations.ViewSummary | Elenca tutti gli abbonamenti |
| GET | `/:id` | JWT | Donations.ViewSummary | Ottiene un abbonamento per ID |
| POST | `/` | JWT | Donations.Edit or own subscription | Aggiorna gli abbonamenti con il gateway di pagamento |
| POST | `/:id/pause` | JWT | Donations.Edit or own subscription | Sospende un dono ricorrente presso il gateway di pagamento. Un `provider` facoltativo (query o body) sceglie il gateway; altrimenti si usa il provider del cliente dell'abbonamento, poi un gateway qualsiasi che supporti gli abbonamenti. Su Stripe imposta `pause_collection` con comportamento `void`, quindi le fatture emesse durante la sospensione vengono annullate e il donatore non viene addebitato. Il record dell'abbonamento salvato non viene modificato. Restituisce `{ success: true }`. `400` quando non è configurato alcun gateway; `500` `{ error: "Subscription pause failed" }` quando il gateway rifiuta la chiamata, cosa che fanno tutti i gateway diversi da Stripe |
| POST | `/:id/resume` | JWT | Donations.Edit or own subscription | Riprende un dono ricorrente sospeso (su Stripe rimuove `pause_collection`, così gli addebiti riprendono). Stessa scelta del gateway, stesso permesso e stesse risposte di `/pause`, con `500` `{ error: "Subscription resume failed" }` in caso di errore |
| DELETE | `/:id` | JWT | Donations.Edit or own subscription | Annulla un abbonamento e lo rimuove dal database. Corpo: `{ provider, reason }` |

## Fondi degli abbonamenti

Percorso base: `/giving/subscriptionfunds`

Tiene traccia delle ripartizioni dei fondi per gli abbonamenti ricorrenti.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | Donations.View or own subscription | Elenca i fondi degli abbonamenti. Filtra con `?subscriptionId=` |
| GET | `/:id` | JWT | Donations.ViewSummary | Ottiene il fondo di un abbonamento per ID |
| DELETE | `/:id` | JWT | Donations.Edit | Elimina il fondo di un abbonamento |
| DELETE | `/subscription/:id` | JWT | Donations.Edit or own subscription | Elimina tutti i fondi di un abbonamento |

## Metodi di pagamento

Percorso base: `/giving/paymentmethods`

Gestisce i metodi di pagamento memorizzati (carte, conti bancari) tramite le API dei gateway di pagamento.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/personid/:id` | JWT | Donations.View or own personId | Ottiene tutti i metodi di pagamento memorizzati di una persona (carte, conti bancari) |
| POST | `/addcard` | JWT | — | Collega un metodo di pagamento con carta. Corpo: `{ id, personId, customerId, email, name, churchId, provider }` |
| POST | `/updatecard` | JWT | Donations.Edit or own personId | Aggiorna i dettagli della carta. Corpo: `{ personId, paymentMethodId, cardData, provider }` |
| POST | `/ach-setup-intent` | JWT | Donations.Edit or own personId | Crea un SetupIntent ACH di Stripe per il collegamento di un conto bancario. Corpo: `{ personId, customerId, email, name, churchId }` |
| POST | `/ach-setup-intent-anon` | Public | — | Crea un SetupIntent ACH anonimo per le donazioni degli ospiti. Corpo: `{ email, name, churchId, gatewayId }` |
| POST | `/addbankaccount` | JWT | Donations.Edit or own personId | Aggiunge un conto bancario tramite token (obsoleto; usa `ach-setup-intent`). Corpo: `{ id, personId, customerId, email, name }` |
| POST | `/updatebank` | JWT | Donations.Edit or own personId | Aggiorna i dettagli del conto bancario. Corpo: `{ paymentMethodId, personId, bankData, customerId }` |
| POST | `/verifybank` | JWT | Donations.Edit or own customer | Verifica un conto bancario con micro-depositi. Corpo: `{ paymentMethodId, customerId, amountData }` |
| DELETE | `/:id/:customerid` | JWT | Donations.Edit or own customer | Elimina un metodo di pagamento (carta o conto bancario). Restituisce `409` con `code: "payment_method_in_use"` quando un dono ricorrente attivo lo usa ancora; annulla o reindirizza prima l'abbonamento |

## Registro eventi

Percorso base: `/giving/eventLog`

Tiene traccia degli eventi webhook del gateway di pagamento per audit e deduplicazione.

| Metodo | Percorso | Autenticazione | Permesso | Descrizione |
|--------|----------|----------------|----------|-------------|
| GET | `/` | JWT | Donations.ViewSummary | Elenca tutti i registri eventi |
| GET | `/:id` | JWT | Donations.ViewSummary | Ottiene un registro evento per ID |
| GET | `/type/:type` | JWT | Donations.ViewSummary | Ottiene i registri eventi filtrati per tipo di evento |
| POST | `/` | JWT | Donations.Edit | Crea o aggiorna i registri eventi |
| DELETE | `/:id` | JWT | Donations.Edit | Elimina un registro evento |

## Pagine correlate

- [Architettura Giving](../../architecture/giving.md) — Mappa del sistema dei gateway, del flusso delle donazioni, dei webhook e del recupero dei pagamenti non riusciti
- [Endpoint Membership](./membership.md) — Persone, chiese, gruppi, ruoli e permessi
- [Autenticazione e permessi](./authentication.md) — Flusso di accesso, JWT, OAuth, modello dei permessi
- [Struttura del modulo](../module-structure.md) — Schemi di organizzazione del codice
