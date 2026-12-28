---
title: "Iscrizioni agli eventi"
description: "Come funzionano le iscrizioni agli eventi in B1 Admin e B1App: tipi di partecipanti, acconti, extra a pagamento, codici sconto, pagamenti con gateway e offline, rimborsi, promozione dalla lista d'attesa e annullamento."
---

# Iscrizioni agli eventi

<div class="article-intro">

L'iscrizione nativa agli eventi risiede nel modulo content e, dalla release delle iscrizioni a pagamento, include un modello commerciale completo: tipi di partecipante con prezzo, selezioni extra con prezzo, codici sconto, pagamenti tramite il gateway di donazioni già in uso dalla chiesa e una lista d'attesa basata sullo stato. Il percorso del denaro riutilizza deliberatamente lo stack delle donazioni -- il controller delle iscrizioni addebita tramite la stessa astrazione `GatewayService` / `IGatewayProvider` documentata in [Donazioni](./giving.md), quindi nel modulo content non esiste alcuna conoscenza dei dati delle carte né degli SDK dei gateway. Questa pagina mappa il modello dei dati, le regole di prezzo e di capienza, e i flussi di iscrizione, pagamento, rimborso, lista d'attesa e annullamento.

</div>

## Panoramica

```
┌──────────────────────────────┐            ┌─────────────────────────────────────────────┐
│ B1App (portale dei membri)   │            │ Api — modulo content                        │
│  procedura di iscrizione ·   │   HTTPS    │  RegistrationController                     │
│  Le mie iscrizioni           │ ─────────▶ │   /content/registrations                    │
├──────────────────────────────┤            │  RegistrationPricingHelper (prezzo lato server) │
│ B1Admin (staff)              │            │  RegistrationHelper (email)                 │
│  impostazioni iscrizione ·   │            └───────────────┬─────────────────────────────┘
│  elenco · esportazione CSV   │                            │ processCharge
└──────────────────────────────┘                            ▼
                                            ┌─────────────────────────────────────────────┐
                                            │ astrazione gateway condivisa (donazioni)    │
                                            │  GatewayService → IGatewayProvider          │
                                            │  Stripe · PayPal · Kingdom Funding          │
                                            └─────────────────────────────────────────────┘
```

Tre regole valgono per l'intero stack:

1. **Il server stabilisce il prezzo.** I client inviano id dei tipi, id delle selezioni e quantità; `RegistrationPricingHelper.computeTotal()` calcola il totale lato server, e i coupon vengono riconvalidati al momento dell'addebito. Un importo inviato dal client non viene mai considerato attendibile.
2. **La capienza viene applicata in modo atomico al momento dell'inserimento.** Ogni inserimento con capienza limitata inserisce il conteggio nella stessa istruzione `INSERT … SELECT … FROM dual WHERE …`, così due iscrizioni simultanee non possono prendere entrambe l'ultimo posto. La capienza di un evento conta **persone**, non iscrizioni. I conteggi derivano dallo stato (`pending`/`confirmed`) e non vengono mai memorizzati.
3. **I pagamenti passano dai binari delle donazioni.** `RegistrationController` chiama il `GatewayService.processCharge` condiviso con il gateway configurato dalla chiesa -- lo stesso livello di astrazione dei provider, lo stesso modello di tokenizzazione e la stessa gestione della SCA delle donazioni.

## Modello dei dati (`Api/src/modules/content`)

I modelli si trovano in `models/Registration.ts`; le mappature delle tabelle in `db/DatabaseTypes.ts`; un repository per tabella sotto `repositories/`.

| Tabella | Significato | Campi chiave |
|-------|-----------|---------|
| `registrations` | Una singola iscrizione (un nucleo/gruppo per un evento) | eventId, personId, householdId, **status** (`pending` / `confirmed` / `waitlisted` / `cancelled`), totalAmount, amountPaid, couponId, waitlistNotifiedDate, registeredDate, cancelledDate |
| `registrationMembers` | Un singolo partecipante di un'iscrizione | registrationId, personId, firstName, lastName, **registrationTypeId** |
| `registrationTypes` | Tipi di partecipante per evento (ad es. Adulto / Bambino) | eventId, name, description, **price**, **depositAmount** (nullable; addebitato per partecipante al checkout al posto del prezzo), **capacity**, minAgeYears, maxAgeYears, formId, sort, active |
| `registrationSelections` | Opzioni extra con nome e prezzo (ad es. maglietta) | eventId, name, description, **price**, **capacity**, **maxQuantity** (limite per iscrizione), sort, active |
| `registrationSelectionChoices` | Quantità di una selezione scelta da un'iscrizione/membro | registrationId, registrationMemberId, selectionId, **quantity** |
| `registrationPayments` | Il registro dei pagamenti: una riga per ogni movimento di denaro su un'iscrizione | registrationId, gatewayId, provider, transactionId, method, amount, currency, **kind** (`charge` online / `payment` registrato dallo staff offline / `refund`), **status** (`succeeded`, oppure `pending` mentre un rimborso del gateway è in corso), personId |
| `registrationCoupons` | Codici sconto per evento | eventId, code, **discountType** (`percent` / `amount`), **value**, startDate, endDate, **minMembers**, **maxUses**, active |

Le impostazioni dell'iscrizione si trovano sulla riga `events`: `registrationEnabled`, `capacity`, `registrationOpenDate` / `registrationCloseDate`, `formId`, `waitlistEnabled`, **`allowSelfCancel`** (bit, predefinito 1), **`allowPayLater`** (bit, predefinito 0) e **`confirmationMessage`** (VARCHAR(2000) nullable, testo semplice). Gli ultimi tre sono arrivati a novembre 2026, insieme a `registrationTypes.depositAmount` (decimale nullable) e a un campo di testo libero `location` sugli eventi, non correlato.

Note:

- **Non esiste una tabella per la lista d'attesa.** I gruppi in lista d'attesa sono righe di `registrations` con `status = 'waitlisted'`; l'intero ciclo di vita della lista d'attesa consiste in transizioni di stato su quell'unica tabella.
- **Nessun contatore memorizzato.** I conteggi di "venduti" / "usati" (capienza dell'evento, capienza per tipo, capienza per selezione, utilizzi dei coupon) vengono calcolati con sottoquery correlate su righe con stato in `('pending','confirmed')` (`RegistrationTypeRepo.loadActiveWithUsage`, `RegistrationRepo.countActiveForEvent` / `countActiveForCoupon`). Annullare un'iscrizione libera quindi la capienza senza alcuna contabilità aggiuntiva.
- I prezzi sono colonne decimali convertite con `Number()` all'interno dell'helper dei prezzi.
- **`amountPaid` è il netto del registro.** Addebiti e pagamenti offline lo aumentano, i rimborsi lo diminuiscono, e il saldo dovuto è sempre `totalAmount − amountPaid` (`RegistrationPaymentHelper.balanceDue`). I rimborsi non modificano mai `status`.

## Superficie REST

Tutto si trova sotto `/content/registrations` (`controllers/RegistrationController.ts`), protetto da `Permissions.registrations` (`view` / `edit`):

| Rotta | Accesso | Scopo |
|-------|---------|-------|
| `POST /register` | anonimo | Invio completo: ospite, membro, oppure Aggiungi partecipante da parte dello staff; prezzo lato server, controlli di capienza, addebito facoltativo |
| `GET /types/event/:eventId`, `GET /selections/event/:eventId` | pubblico | Tipi/selezioni con `used` / `remainingCapacity` calcolati per la procedura guidata |
| `POST /types`, `DELETE /types/:id` (stesso per `/selections`, `/coupons`) | `registrations.edit` | CRUD delle impostazioni per lo staff |
| `POST /coupons/validate` | pubblico | Validazione in linea del codice sconto durante la procedura guidata |
| `GET /coupons/event/:eventId` | staff | Coupon con i conteggi di utilizzo |
| `GET /event/:eventId` · `GET /event/:eventId/count` | staff · pubblico | Elenco dei partecipanti; `{ count }`, il numero di persone nelle iscrizioni attive, per la visualizzazione della capienza |
| `GET /event/:eventId/household` | autenticato | `{ personIds }`: quali membri del proprio nucleo sono già in un'iscrizione attiva per l'evento (genera i contrassegni **Già iscritto** della procedura guidata) |
| `POST /event/:eventId/balance-reminders` | `registrations.edit` | Invia un'email a ogni iscritto attivo che deve dei soldi; restituisce `{ sent }` |
| `GET /person/:personId` · `GET /:id` · `GET /payments/:registrationId` | autenticato | Le mie iscrizioni, dettaglio, cronologia dei pagamenti |
| `PUT /:id` | titolare/staff | Modifica successiva all'invio — sostituisce membri e scelte delle selezioni con nuovi controlli atomici di capienza (409 `status: "full"` quando la modifica aggiunge persone oltre la capienza dell'evento), ricalcola `totalAmount`; non addebita né rimborsa mai automaticamente. Un corpo con solo `formSubmissionId` o `notes` non ricalcola il prezzo (usato da **Rispondi alle domande**) |
| `POST /:id/pay` | titolare/staff | "Completa il pagamento": addebita `totalAmount − amountPaid` (409 mentre è `waitlisted`), conferma un'iscrizione `pending` una volta pagata per intero |
| `POST /:id/payments` | `registrations.edit` | Registra un pagamento offline (`cash` / `check` / `other`) |
| `POST /:id/refunds` | `registrations.edit` | Registra un rimborso offline (nessuna chiamata al gateway) |
| `POST /payments/:paymentId/refund` | `registrations.edit` | Rimborso totale o parziale di un addebito online tramite il gateway |
| `POST /:id/promote` | staff | Promozione manuale dalla lista d'attesa |
| `POST /:id/cancel` | titolare/staff | Annulla; il titolare riceve 403 quando `allowSelfCancel` dell'evento è disattivato; attiva la promozione automatica dalla lista d'attesa |
| `POST /:id/restore` | `registrations.edit` | Ripristina un'iscrizione annullata con nuovi controlli di capienza, tipo, coupon e duplicati |
| `DELETE /:id` | `registrations.edit` | Eliminazione definitiva; 409 `registration-has-payments` se esiste una riga del registro; attiva la promozione automatica dalla lista d'attesa |

**I partecipanti duplicati vengono bloccati lato server.** `register` (per gli invii non da ospite), `PUT /:id` e `restore` chiamano `RegistrationRepo.loadRegisteredPersonIds` per il dichiarante e per ogni `personId` di membro collegato, e rifiutano con 409 `already-registered` (e i `personIds` coinvolti) se uno di loro è già in un'altra iscrizione attiva per l'evento. Questo vale anche per Aggiungi partecipante dello staff. Ogni iscrizione creata emette un webhook `registration.created` tramite `WebhookDispatcher`, e ogni annullamento effettivo emette `registration.cancelled` (vedi [Annullamento, ripristino ed eliminazione](#cancellation-restore-and-delete)).

## Prezzi e codici sconto

`helpers/RegistrationPricingHelper.ts` è l'unica autorità per i calcoli monetari:

- `computeTotal()` somma il prezzo del tipo di ciascun membro più il `prezzo × quantità` di ogni scelta di selezione.
- `validateCoupon()` verifica il flag di attività, la finestra di date (`startDate`/`endDate`), `minMembers` rispetto alla dimensione del gruppo inviato e `maxUses` rispetto al numero di riscatti derivato dallo stato.
- `applyDiscount()` -- `percent` sottrae `totale × valore/100`; `amount` sottrae `valore`; entrambi si fermano a zero.
- `computeDueNow()` -- ciò che il checkout addebita oggi: la stessa somma di `computeTotal()`, ma con il prezzo di ciascun tipo sostituito dal suo acconto (`depositFor()` restituisce l'acconto solo quando è maggiore di zero e minore del prezzo), selezioni a prezzo pieno, limitato al totale scontato. `isValidDeposit()` supporta `POST /types`, che rifiuta con 400 un acconto pari o inferiore a zero, oppure superiore al prezzo.

La procedura guidata chiama `POST /coupons/validate` per un riscontro in linea, ma `register` riconvalida e riapplica il coupon lato server -- il totale mostrato al client è solo indicativo.

## L'idioma atomico della capienza

Ogni inserimento con capienza limitata inserisce il controllo di capienza nell'`INSERT` stesso. La capienza dell'evento conta le persone: ogni riga di partecipante, più l'iscritto quando nessuna riga potrebbe essere lui (`helpers/registrationPeople.ts`, con la stessa regola in SQL in `RegistrationRepo`). Le righe dei partecipanti vengono salvate nella stessa `withChurchTransaction` dell'iscrizione, perché compongono il conteggio con cui viene verificata l'iscrizione successiva. A livello di evento (`RegistrationRepo.atomicInsertWithCapacityCheck`):

```sql
INSERT INTO registrations (id, churchId, eventId, ...)
  SELECT ?, ?, ?, ...
  FROM dual
  WHERE (…people on the event's pending and confirmed registrations…) + ? <= ?  -- party size, capacity
```

Zero righe modificate significa che l'intero gruppo non entra. Un evento già oltre la capienza mantiene tutti e non ammette nessuno di nuovo finché il conteggio non scende. Lo stesso schema protegge gli inserimenti per tipo (`RegistrationMemberRepo.atomicInsertWithTypeCapacity`, che conta i membri uniti alle iscrizioni attive) e le quantità per selezione (`RegistrationSelectionChoiceRepo.atomicInsertWithCapacityCheck`, con `COALESCE(SUM(quantity),0) + ? <= capacity`). Quando un inserimento di membro o di selezione fallisce a metà dell'iscrizione, il controller annulla la parte già inserita con `deleteCascade()` e riporta quale tipo o selezione è esaurito.

## Flusso di pagamento {#payment-flow}

`processRegistrationCharge` nel controller è l'unico punto in cui le iscrizioni toccano il denaro, ed è un client sottile dello stack delle donazioni:

```
RegistrationController ─▶ RepoManager.getRepos("giving").gateway
                       ─▶ GatewayService.getGatewayForChurch(churchId, …)
                       ─▶ GatewayService.processCharge(gateway, chargeData)
                             └▶ IGatewayProvider.processCharge  (Stripe / PayPal / Kingdom Funding)
```

La tokenizzazione avviene nel browser esattamente come per le donazioni (vedi [Donazioni](./giving.md)) -- la procedura guidata riutilizza il registro dei provider di pagamento di apphelper, quindi i membri connessi possono pagare con le carte salvate e gli ospiti tokenizzano una nuova carta. Il controller replica le particolarità dei provider di `DonateController` (id dei metodi di pagamento Kingdom Funding `pm-{id}`, risposte SCA `requires_action` di Stripe restituite al client senza registrare un pagamento). Un addebito riuscito scrive una riga in `registrationPayments` (kind `charge`), incrementa `amountPaid` e conferma l'iscrizione.

**Ogni pagamento viene accreditato una sola volta.** L'addebito viene contrassegnato con l'id dell'iscrizione e il suo tipo (`signup` o `balance`) e inviato con una chiave di idempotenza. `RegistrationCreditHelper.credit` poi rivendica una riga del registro tramite `transactionId`, quindi chiunque arrivi per primo, la risposta del checkout o il webhook del gateway, accredita l'iscrizione e l'altro non fa nulla. È anche così che un pagamento che richiedeva il 3-D Secure, o il cui browser si è chiuso troppo presto, completa comunque l'iscrizione. Una rivendicazione rimasta incompleta per 2 minuti può essere presa in carico da un altro.

`pay` riserva l'iscrizione mentre addebita: un secondo tentativo riceve un 409 ("Another payment on this registration is in progress"), e un pagamento già usato altrove viene rifiutato anch'esso con un 409. La valuta proviene sempre dal gateway della chiesa, mai dalla richiesta.

Entrambi i punti di ingresso passano dallo stesso percorso di codice: `register` (pagamento alla registrazione) e `pay` (pagamento del saldo / completamento della lista d'attesa). In fase di iscrizione `register` addebita `computeDueNow()`, non il totale completo, quindi un'iscrizione con tipi a acconto viene confermata con un saldo ancora dovuto; `pay` addebita in seguito il saldo rimasto.

`register` salta l'addebito in tre casi e salva l'iscrizione come `pending` con `amountPaid = 0`, lasciando l'intero totale come saldo dovuto:

- **Aggiungi partecipante da parte dello staff.** Il corpo contiene un `personId` diverso da quello del chiamante, nessun `guestInfo`, e il chiamante ha `registrations.edit` in quella chiesa. La persona deve esistere (altrimenti 404), il filtro sui membri del nucleo viene aggirato e non viene addebitato alcun importo.
- **Nessun gateway.** La chiesa non ha un gateway di donazioni (`hasGateway` controlla `gateway.loadAll`). Il passaggio di pagamento di B1App mostra **Iscriviti e paga più tardi** al posto del modulo della carta.
- **Paga più tardi.** Il corpo invia `payLater: true` e `allowPayLater` dell'evento è attivo. Con un gateway e `allowPayLater` disattivato, `payLater` viene rifiutato con 400. B1App mostra il pulsante **Iscriviti e paga più tardi** accanto al modulo della carta solo quando `allowPayLater` è attivo.

Gli addebiti non riusciti sono contati in `AnonymousRateLimiter` (15 all'ora, per accesso per i membri della chiesa e per indirizzo IP per gli ospiti). Oltre il limite, `register` annulla la nuova registrazione e restituisce 429, e `/:id/pay` restituisce 429 per chiunque non abbia `registrations.edit`. Un chiamante connesso a un'altra chiesa conta come ospite, e può essere addebitato solo un metodo di pagamento che il chiamante possiede o ha appena inserito.

Gli ospiti (senza `au.id`, oppure connessi a un'altra chiesa) con registrazioni a pagamento devono includere un `captchaPass` da `POST /giving/donate/captcha-verify`. `CaptchaPass.verify` (ora in `shared/helpers`) viene eseguito appena prima dell'addebito, quindi le iscrizioni in lista d'attesa e quelle gratuite non sono influenzate. Quando `CAPTCHA_ENFORCE=true` e il pass manca o non è valido, la nuova iscrizione viene annullata con `deleteCascade()` e la chiamata restituisce 403. `RegistrationPaymentForm` di B1App mostra la casella reCAPTCHA agli ospiti e invia il pass sia con il salvataggio della carta sia con l'iscrizione.

## Pagamenti offline e rimborsi {#offline-payments-and-refunds}

I movimenti di denaro dello staff al di fuori del checkout passano da tre rotte `registrations.edit`. `RegistrationPaymentHelper` contiene il calcolo, così il controller e `registrationCommerce.ts` di B1Admin concordano su ciò che è consentito.

- **Pagamento offline** (`POST /:id/payments`, corpo `{ amount, method, checkNumber? }`). `method` è `cash`, `check` oppure `other`; il numero dell'assegno viene salvato in `transactionId`. L'importo deve essere positivo, avere al massimo due decimali ed essere non superiore al saldo dovuto (un pagamento in eccesso non viene mai registrato). Rifiutato per iscrizioni `cancelled` e `waitlisted`. Scrive una riga `kind: "payment"` e applica `statusAfterPayment()`, quindi un'iscrizione `pending` diventa `confirmed` una volta pagata per intero.
- **Rimborso offline** (`POST /:id/refunds`). Stesso corpo; limitato ad `amountPaid`; scrive una riga `kind: "refund"` senza chiamata al gateway.
- **Rimborso dal gateway** (`POST /payments/:paymentId/refund`, corpo `{ amount }`). Solo per un addebito online (`isGatewayPayment`: non un rimborso, con `provider` e `transactionId`, riuscito). L'importo è limitato da `refundableForPayment()`: l'addebito meno i rimborsi precedenti con lo stesso `transactionId`, e mai più dell'`amountPaid` netto. Il controller trova il gateway della chiesa per quel provider per cui `GatewayService.supportsRefund()` è vero, riserva atomicamente una riga di rimborso `pending` (`reservePendingRefund`, che blocca anche un secondo rimborso in corso per 15 minuti), poi chiama lo stesso percorso `GatewayService.refundDonation` usato dalle donazioni, con un importo e una chiave di idempotenza `registration-refund-{rowId}`. In caso di errore la riga riservata viene eliminata e non viene registrato nulla; in caso di successo la riga viene marcata `succeeded` e `amountPaid` viene ridotto con un tentativo compare-and-set (`updatePaidIfUnchanged`).

Tutti e tre rifiutano con 409 una riga identica inserita di nuovo entro 60 secondi come doppio invio, aggiornano `amountPaid` con un compare-and-set e restituiscono l'iscrizione insieme ai pagamenti aggiornati. I rimborsi non modificano mai `status`. Il gestore `charge.refunded` del webhook delle donazioni non scrive mai in `registrationPayments`, quindi un rimborso di un'iscrizione non può essere registrato due volte.

## Email e promemoria del saldo {#emails-and-balance-reminders}

`RegistrationHelper` invia ogni email di iscrizione tramite `TransactionalEmailHelper`:

- **Conferma** (`sendConfirmationEmail`) alla registrazione, comprese le iscrizioni in lista d'attesa. Quando l'evento ha un `confirmationMessage`, `confirmationMessageHtml()` lo aggiunge con l'escape HTML e con a capo convertiti in `<br>`, tranne che per le iscrizioni `waitlisted`. Il messaggio viene omesso dalle risposte pubbliche anonime sugli eventi.
- **Promemoria del saldo** (`sendBalanceReminderEmail`) da `POST /event/:eventId/balance-reminders`. I destinatari sono le iscrizioni `pending` o `confirmed` con un `personId` e un saldo positivo; l'email della persona viene caricata tramite il gateway di membership e chi non ne ha una viene saltato. L'email elenca totale, pagato e saldo nella valuta della chiesa e rimanda a Le mie iscrizioni (`/mobile/registrations` sul sito B1 della chiesa). Nulla registra che un promemoria è stato inviato; la risposta è `{ sent }`.
- **Annullamento** (`sendCancellationEmail`) all'annullamento, e **disponibilità in lista d'attesa** alla promozione (vedi sotto).

## Annullamento, ripristino ed eliminazione {#cancellation-restore-and-delete}

- **Annulla** (`POST /:id/cancel`). Il dichiarante o lo staff con `registrations.edit`; un dichiarante riceve 403 quando `allowSelfCancel` dell'evento è `false`. Le righe già annullate restituiscono 400, così la transizione avviene una sola volta: lo stato diventa `cancelled`, viene impostato `cancelledDate`, viene emesso `registration.cancelled` tramite `WebhookDispatcher` con la stessa struttura di `registration.created` (esposto anche come trigger del flusso di lavoro "Evento · Iscrizione annullata" in `EventTriggerHelper`), parte l'email di annullamento e le iscrizioni in lista d'attesa vengono promosse nei posti liberati. Le righe dei pagamenti vengono conservate.
- **Ripristina** (`POST /:id/restore`, `registrations.edit`). Solo da `cancelled`. Controlla, in ordine: che nessuno dell'iscrizione sia in un'altra iscrizione attiva (409 `already-registered`); la capienza dell'evento tramite `RegistrationRepo.restoreWithCapacityCheck`, un aggiornamento atomico nello stesso stile dell'idioma di inserimento (409 `event-full`); poi la capienza per tipo e `maxUses` del coupon, annullando il ripristino con 409 `type-full` o `coupon-max-uses` se uno dei due è ora superato. Lo stato ripristinato è `pending` quando è dovuto un saldo e `confirmed` altrimenti, e `cancelledDate` viene azzerato. Il ripristino non promuove né invia email.
- **Elimina** (`DELETE /:id`, `registrations.edit`). Rifiutato con 409 `registration-has-payments` quando l'iscrizione ha righe in `registrationPayments`, così il registro non viene mai cancellato; lo staff annulla invece. Altrimenti `deleteCascade()` e promozione dalla lista d'attesa.

## Ciclo di vita della lista d'attesa

Quando l'evento non ha posto per l'intero gruppo e il flag `waitlistEnabled` dell'evento è attivo, `register` salva il gruppo come `waitlisted` (saltando i controlli di capienza) e invia la normale email di conferma contrassegnata come posto in lista d'attesa. La promozione avviene con `cancel`, `delete`, una modifica che rimuove persone e l'endpoint dello staff `promote`, confluendo tutti in `RegistrationRepo.promoteFromWaitlist`, che sceglie l'iscrizione in attesa da più tempo che entra e la cambia in modo atomico. Annullamenti, eliminazioni e modifiche che rimuovono persone continuano a promuovere finché non sono entrati tante persone quante ne sono uscite:

```sql
UPDATE registrations SET status='pending', waitlistNotifiedDate=NOW()
  WHERE id=? AND status='waitlisted'
    AND (…people on active registrations, plus this one…) <= ?
```

La guardia `status='waitlisted'` impedisce che promozioni concorrenti promuovano due volte la stessa riga, e la sottoquery di capienza impedisce che una promozione porti a superare la capienza. Le righe promosse finiscono in `pending` -- non `confirmed` -- perché potrebbe essere ancora dovuto un saldo; `RegistrationHelper.sendWaitlistAvailabilityEmail` comunica all'iscritto che il suo posto si è liberato e, quando `totalAmount − amountPaid > 0`, rimanda alla pagina `/mobile/registrations` di B1 della chiesa (Le mie iscrizioni), costruita a partire da `B1AppRoot` e dal sottodominio della chiesa. Il pagamento (oppure l'assenza di saldo) conferma l'iscrizione.

:::info
Un aumento di capienza non promuove automaticamente da solo -- lo staff usa l'azione Promuovi dall'elenco dopo aver aumentato la capienza. Annullamenti ed eliminazioni promuovono automaticamente.
:::

## Superfici lato client

- **Procedura guidata di B1App** — un unico hook condiviso, `B1App/src/components/registration/useEventRegistration.ts`, guida sia il componente per il sito web (`components/registration/EventRegister.tsx`) sia la schermata mobile del portale (`app/[sdSlug]/mobile/components/screens/EventRegisterPage.tsx`) attraverso i passaggi `info → members → selections → questions → payment → confirm` (i passaggi centrali compaiono solo quando l'evento ha selezioni, un modulo allegato o un totale diverso da zero). Per un utente connesso l'hook chiama `GET /event/:eventId/household` e contrassegna i membri del nucleo già iscritti (non possono essere selezionati, e il passaggio info non va avanti se l'utente lo è). Selezionare un membro del nucleo preseleziona il primo tipo il cui intervallo `minAgeYears`/`maxAgeYears` corrisponde alla sua data di nascita; i tipi senza intervallo non vengono mai scelti automaticamente. I passaggi info/membri mostrano i selettori per tipo di partecipante con capienza residua in tempo reale e stati di esaurito. L'hook calcola anche `dueNow` con la stessa regola dell'acconto usata dal server. Il pagamento (`RegistrationPaymentForm.tsx`) mostra il riepilogo dell'ordine, **Da pagare oggi** / **Saldo da pagare più tardi** quando `dueNow` è inferiore al totale, l'inserimento del codice sconto e -- per i membri connessi -- i metodi di pagamento salvati tramite il registro dei provider di apphelper, mentre gli ospiti tokenizzano una nuova carta; la carta viene addebitata per `dueNow`. Quando `allowPayLater` dell'evento è attivo, il pulsante **Iscriviti e paga più tardi** invia con `payLater: true`. La schermata **Iscrizioni** mobile (`screens/RegistrationsPage.tsx`) è Le mie iscrizioni: stato, saldo dovuto, Completa il pagamento (`POST /:id/pay`), Modifica (`PUT /:id` -- contatti, tipi di membro, quantità delle selezioni), **Rispondi alle domande** (mostrato quando l'evento ha un `formId` e l'iscrizione non ha un `formSubmissionId`; salva l'invio e poi lo collega con un `PUT` che contiene solo `formSubmissionId`) e Annulla (nascosto quando `allowSelfCancel` dell'evento è `false`).
- **Impostazioni in B1Admin** — `B1Admin/src/registrations/components/RegistrationSettingsEdit.tsx` contiene gli interruttori a livello di evento (Attiva lista d'attesa, `allowSelfCancel`, `allowPayLater`) e il Messaggio di conferma, più le sezioni a fisarmonica per Tipi di partecipante (con Acconto ed età minima/massima), Selezioni e Codici sconto (`RegistrationTypesEdit.tsx` / `RegistrationSelectionsEdit.tsx` / `RegistrationCouponsEdit.tsx`), tutte in CRUD sulle rotte `/types`, `/selections`, `/coupons`. `CopyRegistrationSetupDialog.tsx` copia su questo evento la capienza, il flag della lista d'attesa, i tag e il modulo di un altro evento con iscrizioni, inviando i suoi tipi, selezioni e coupon come nuove righe e saltando quelli il cui nome (o codice) esiste già qui; lavora interamente lato client sulle rotte esistenti.
- **Elenco in B1Admin** — `B1Admin/src/registrations/RegistrationDetailsPage.tsx`: colonna Tipo per partecipante, colonna Pagato/Totale con chip del saldo, chip di conteggio per tipo, chip di filtro lato client (stato, tipo, saldo dovuto, senza risposta), azioni di riga Annulla / Ripristina / Elimina / Promuovi, **Invia promemoria del saldo**, ed esportazione CSV delle righe filtrate con tipi di partecipante, selezioni, pagato/totale/saldo e risposte alle domande. `RegistrationDetailDialog.tsx` mostra il registro da `GET /:id`, modifica membri e quantità delle selezioni tramite `PUT /:id`, e apre `RegistrationPaymentDialog.tsx` per **Registra pagamento**, **Registra rimborso** e **Rimborso** (dal gateway) per ogni addebito, limitati lato client a `Iscrizioni Modifica` per corrispondere al server. `RegistrationsPage.tsx` divide l'elenco degli eventi in Prossimi e Passati lato client (un evento ricorrente resta tra i prossimi finché la sua RRULE ha una data successiva).

Le ricerche tra moduli (risoluzione o creazione della persona ospite, caricamento della chiesa per le email) passano da `getMembershipModuleGateway()` -- il modulo content non legge mai direttamente le tabelle di membership.

## Pagine correlate

- [Donazioni](./giving.md) — l'astrazione del gateway, il registro dei provider e il modello di tokenizzazione che questa funzione riutilizza
- [Endpoint Content](../api/endpoints/content.md) — la superficie REST del modulo content
- [Webhook](../api/webhooks.md) — gli eventi `registration.created` e `registration.cancelled`
- [Struttura del modulo](../api/module-structure.md) — come è organizzato lato server il modulo content
