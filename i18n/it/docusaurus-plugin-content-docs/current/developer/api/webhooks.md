---
title: "Webhook"
description: "Configura webhook in tempo reale da B1 Admin: registra endpoint, scegli eventi, verifica le firme HMAC, gestisci i tentativi e ritrasmetti i payload."
---

# Webhook

<div class="article-intro">

I webhook permettono a una chiesa di inviare notifiche in tempo reale a strumenti di terze parti — piattaforme di automazione (Zapier, n8n), CRM, sistemi contabili o qualsiasi cosa che accetti un POST HTTP. Quando una persona, un gruppo o una famiglia cambia in B1, B1 invia un payload JSON firmato a ogni URL sottoscritto a quell'evento.

</div>

<div class="prereqs">
<h4>Prima di Iniziare</h4>

- Un admin di chiesa con il permesso **Edit Church Settings** registra e gestisce i webhook
- L'endpoint di ricezione deve essere raggiungibile su **HTTPS** a un indirizzo pubblico
- Avere un modo per archiviare il segreto di firma in modo sicuro — viene mostrato solo una volta

</div>

## Panoramica

I webhook sono **solo in uscita**: B1 chiama il tuo endpoint, tu non chiami B1. Ogni webhook è una sottoscrizione per chiesa costituita da un URL di destinazione, un segreto di firma e un elenco di eventi sottoscritti.

La consegna utilizza una **posta in uscita durabile**: quando si verifica un evento sottoscritto, B1 registra una riga di consegna e un worker di background POST entro circa un minuto. Le consegne non riuscite vengono riprovate con backoff esponenziale. Niente viene perso se una consegna è lenta o il tuo endpoint è brevemente inattivo.

L'azione **Chiama webhook** di un passaggio di un flusso di lavoro è un meccanismo separato e più semplice: un singolo POST non firmato, senza tentativi ripetuti e senza registro delle consegne. Vedi [Chiamare un webhook](../../b1-admin/serving/workflows.md#calling-a-webhook).

## Registrazione di un Webhook

### In B1Admin

Vai a **Settings → Developer → Webhooks → New Webhook**. Immetti un nome, l'URL del payload e seleziona gli eventi a cui sottoscriverti. Al salvataggio, il **segreto di firma viene visualizzato una volta** — copialo immediatamente e archivialo con la tua integrazione. Non viene mai più mostrato (puoi ruotarlo in seguito, ma non puoi recuperare l'originale).

### Via l'API

Tutti gli endpoint si trovano sotto il percorso base del modulo Membership `/membership/webhooks` e richiedono un JWT da un admin di chiesa con il permesso `Settings / Edit`, **o una [chiave API](./api-keys.md) coniata con l'ambito `settings:write`**. Le stesse route accettano entrambi. È questo che permette a Zapier di registrare webhook per conto della chiesa quando uno Zap viene attivato.

```http
POST /membership/webhooks
Authorization: Bearer <jwt>
Content-Type: application/json

{
  "name": "Zapier — new members",
  "url": "https://hooks.zapier.com/hooks/catch/123/abc",
  "events": ["person.created", "person.updated", "group.member.added"]
}
```

La risposta alla creazione — e **solo** quella — include il `secret`:

```json
{
  "id": "a1b2c3d4e5f",
  "name": "Zapier — new members",
  "url": "https://hooks.zapier.com/hooks/catch/123/abc",
  "events": ["person.created", "person.updated", "group.member.added"],
  "active": true,
  "secret": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822c"
}
```

| Metodo e percorso | Scopo |
|---|---|
| `GET /membership/webhooks` | Elenca i webhook della chiesa (segreto omesso) |
| `GET /membership/webhooks/events` | Il catalogo dei nomi di evento validi, come `{ groups, all }` |
| `GET /membership/webhooks/:id` | Carica un webhook |
| `POST /membership/webhooks` | Crea (senza `id`) o aggiorna (con `id`) |
| `POST /membership/webhooks/:id/regenerate-secret` | Ruota il segreto di firma; restituisce il nuovo valore una sola volta |
| `DELETE /membership/webhooks/:id` | Elimina un webhook |
| `GET /membership/webhooks/:id/deliveries` | Tentativi di consegna recenti per un webhook |
| `GET /membership/webhooks/deliveries/:deliveryId` | Payload e risposta completi per una consegna |
| `POST /membership/webhooks/deliveries/:deliveryId/redeliver` | Rimette in coda una consegna |

## Catalogo degli Eventi {#event-catalog}

I nomi degli eventi seguono il modello `{entity}.{action}`. Ottieni l'elenco aggiornato da `GET /membership/webhooks/events`.

| Evento | Si attiva quando |
|---|---|
| `person.created` | Una persona viene aggiunta |
| `person.updated` | Un record di persona viene modificato |
| `person.destroyed` | Una persona viene eliminata (il payload contiene anche la sua `email`, se era registrata) |
| `household.created` | Un nucleo familiare viene aggiunto |
| `household.updated` | Un nucleo familiare viene modificato |
| `household.destroyed` | Un nucleo familiare viene eliminato |
| `group.created` | Un gruppo viene aggiunto |
| `group.updated` | Un gruppo viene modificato |
| `group.destroyed` | Un gruppo viene eliminato |
| `group.member.added` | Una persona viene aggiunta a un gruppo |
| `group.member.removed` | Una persona viene rimossa da un gruppo |
| `group.member.requested` | Un membro chiede di unirsi a un gruppo che richiede approvazione (il payload contiene `groupName` e `personName`) |
| `donation.created` | Un'offerta viene registrata, per inserimento manuale o online. Un'offerta che nasce in attesa si attiva una volta, quando viene registrata per la prima volta con `status` `pending`; `donation.completed` segue se viene saldata |
| `donation.updated` | Un record di donazione viene modificato e salvato. Un cambio di stato segnalato dal gateway di pagamento non attiva questo evento |
| `donation.completed` | Un'offerta in attesa viene saldata, oppure un'offerta fallita viene pagata con un nuovo tentativo. Si attiva una volta per offerta. Un'offerta già completata al momento della registrazione attiva solo `donation.created` |
| `donation.refunded` | Tutta o parte di un'offerta viene rimborsata, in B1 oppure presso un gateway che lo segnala (Stripe, PayPal, Paystack; Kingdom Funding segnala solo gli annullamenti, PawaPay solo i rimborsi avviati in B1). Si attiva una volta per rimborso. `refundAmount` è ciò che questo rimborso ha restituito. Dopo un rimborso parziale `status` resta `complete` e `amount` è ciò che rimane; dopo un rimborso totale `status` è `refunded` e `amount` è ciò che è stato dato |
| `subscription.created` | Un donatore avvia un'offerta ricorrente (il payload contiene `amount`, `interval` e `subscriptionFunds`) |
| `subscription.cancelled` | Un'offerta ricorrente si interrompe: annullata dal donatore o dal personale in B1, oppure terminata presso un gateway che lo segnala (Stripe, PayPal, Paystack). Il payload contiene `subscriptionFunds`. La sospensione non lo attiva |
| `attendance.recorded` | Una visita viene registrata (inserimento manuale o check-in) |
| `attendance.checkout` | Una persona registrata viene fatta uscire a un chiosco (il payload contiene `checkoutTime` e `checkedOutBy`) |
| `session.created` | Viene creata una nuova sessione di presenze (manualmente o automaticamente al primo check-in) |
| `form.submission.created` | Un modulo viene inviato |
| `event.created` | Un evento di calendario viene aggiunto |
| `event.updated` | Un evento di calendario viene modificato |
| `event.destroyed` | Un evento di calendario viene eliminato |
| `registration.created` | Qualcuno si iscrive a un evento (il payload include i `members` dell'iscrizione) |
| `registration.cancelled` | Un'iscrizione viene annullata dal membro o dallo staff; si attiva una volta per iscrizione, non di nuovo quando un'iscrizione annullata viene ripristinata |
| `list.member.added` | Una persona entra in un elenco di persone salvato (il payload contiene `listName` e `personName`) |
| `list.member.removed` | Una persona esce da un elenco di persone salvato |

## Formato del Payload

Ogni consegna è un `POST` HTTP con un corpo JSON e questi header:

| Header | Descrizione |
|---|---|
| `Content-Type` | Sempre `application/json` |
| `X-B1-Event` | Il nome dell'evento, ad esempio `person.created` |
| `X-B1-Delivery-Id` | Id unico di questo tentativo di consegna — usalo per eliminare i duplicati |
| `X-B1-Signature` | Firma HMAC-SHA256 del corpo grezzo (vedi sotto) |
| `X-B1-Timestamp` | Secondi Unix epoch in cui la richiesta è stata inviata |
| `User-Agent` | `B1-Webhooks/1.0` |

Il corpo racchiude la risorsa modificata in un piccolo involucro:

```json
{
  "event": "person.created",
  "churchId": "AbC123XyZ90",
  "occurredAt": "2026-05-17T14:32:08.114Z",
  "data": {
    "id": "Pq7Rs2Tu4Vw",
    "churchId": "AbC123XyZ90",
    "name": { "display": "Jordan Rivera", "first": "Jordan", "last": "Rivera" },
    "contactInfo": { "email": "jordan@example.com" }
  }
}
```

Per gli eventi `*.destroyed`, `data` contiene solo `id` e `churchId` del record eliminato. `person.destroyed` contiene anche la `email` della persona eliminata, se ne aveva una.

Gli eventi i cui payload fanno riferimento ad altri record tramite id contengono anche nomi leggibili, calcolati al momento in cui l'evento si attiva: `personName` e `groupName` sugli eventi di appartenenza ai gruppi, `personName` sugli eventi di presenza, donazione, offerta ricorrente e appartenenza alle liste, `groupName` su `session.created`, e `formName` (più `personName` quando l'invio è legato a una persona) su `form.submission.created`. Ovunque venga aggiunto `personName`, viene aggiunto anche `personEmail` quando la persona ha un indirizzo email registrato. `form.submission.created` contiene anche `submitterName`, il nome (o, in mancanza, l'email) inserito nel modulo.

## Tipi di Connettore

Il formato di consegna predefinito è l'involucro JSON qui sopra — `connectorType: "standard"`. Per [Slack e Discord](/docs/b1-admin/integrations/slack-discord) lo stesso motore di webhook invia invece un messaggio in formato chat che questi servizi accettano direttamente:

| `connectorType` | Corpo inviato | Usalo quando |
|---|---|---|
| `"standard"` (predefinito) | Involucro `{event, churchId, occurredAt, data}`, firmato | Stai scrivendo una tua integrazione, oppure punti a Zapier o a un server personalizzato |
| `"slack"` | `{ "text": "💝 New donation: $50.00 from Jordan Rivera" }` | Stai inviando direttamente a un URL Slack Incoming Webhook |
| `"discord"` | `{ "content": "💝 New donation: $50.00 from Jordan Rivera" }` | Stai inviando direttamente a un URL webhook di un canale Discord |
| `"mailchimp"` | non applicabile — il connettore chiama direttamente l'API di Mailchimp | Vuoi la [sincronizzazione del pubblico](/docs/b1-admin/integrations/services/mailchimp) senza un URL da ospitare |

Il tipo di connettore si imposta nel menu **Connector Type** dell'editor del webhook, oppure tramite `connectorType` nel corpo di `POST /membership/webhooks`. L'header firmato `X-B1-Signature` viene comunque inviato per le consegne a Slack/Discord (lo ignorano senza problemi), quindi passare in seguito un webhook a `standard` non richiede di firmarlo di nuovo.

Slack e Discord sono semplici riadattamenti del corpo — il motore invia comunque il POST all'URL fornito dalla chiesa. `mailchimp` è il primo connettore che gestisce invece lo scambio HTTP in autonomia: per ogni evento invia richieste autenticate di upsert/archiviazione/etichettatura all'API di Mailchimp (`MailchimpConnector.deliver`), e le sue credenziali (`{apiKey, audienceId}`) sono archiviate cifrate con AES in `webhooks.connectorConfig`, accessibili solo in scrittura tramite l'API. I webhook Mailchimp accettano solo eventi di persona, di appartenenza ai gruppi e di appartenenza alle liste; la route di salvataggio verifica la chiave e il pubblico con Mailchimp prima di accettarli. Le righe di consegna memorizzano l'involucro standard, così il registro delle consegne mostra ciò che B1 ha visto insieme alla risposta di Mailchimp. Le situazioni non mappate (persona senza email, evento senza mappatura) si completano con successo con un corpo di risposta `Skipped:` invece di consumare i tentativi.

## Consegne di Prova

Ogni editor di webhook ha un pulsante **Send Test Event** — la chiamata API corrispondente è `POST /membership/webhooks/:id/test`. La route di test costruisce un payload sintetico per il primo evento sottoscritto (oppure per l'evento sottoscritto indicato nel campo facoltativo `event` del corpo della richiesta), lo invia in modo sincrono attraverso il vero percorso di consegna firmata (e attraverso `formatForConnector` per Slack/Discord), e restituisce la riga di consegna risultante, inclusi `responseStatus` e `responseBody`. Usalo per verificare la connettività e la gestione della firma prima di attivare davvero l'integrazione. Per i webhook `mailchimp` il test verifica invece le credenziali salvate con l'API di Mailchimp (un evento sintetico scriverebbe un iscritto fittizio nel vero pubblico della chiesa) e restituisce un risultato in forma di consegna senza creare una riga.

## Verificare le Firme {#verifying-signatures}

Verifica sempre `X-B1-Signature` prima di fidarti di un payload. La firma è `sha256=` seguito dall'HMAC-SHA256 esadecimale del **corpo grezzo della richiesta**, con chiave il tuo segreto di firma. Calcolala sui byte che hai ricevuto — non rifare la serializzazione del JSON già analizzato.

**Node.js**

```js
const crypto = require("crypto");

function isValid(rawBody, signatureHeader, secret) {
  const expected = "sha256=" + crypto.createHmac("sha256", secret).update(rawBody, "utf8").digest("hex");
  const a = Buffer.from(expected);
  const b = Buffer.from(signatureHeader || "");
  return a.length === b.length && crypto.timingSafeEqual(a, b);
}
```

**Python**

```python
import hashlib, hmac

def is_valid(raw_body: bytes, signature_header: str, secret: str) -> bool:
    expected = "sha256=" + hmac.new(secret.encode(), raw_body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, signature_header or "")
```

**PHP**

```php
function isValid(string $rawBody, string $signatureHeader, string $secret): bool {
    $expected = "sha256=" . hash_hmac("sha256", $rawBody, $secret);
    return hash_equals($expected, $signatureHeader ?? "");
}
```

Rifiuta ogni richiesta la cui firma non corrisponde. Facoltativamente, rifiuta anche le richieste il cui `X-B1-Timestamp` è più vecchio di pochi minuti, per limitare le finestre di replay.

## Supporto SDK {#sdk-support}

Per Node.js, `@churchapps/integration-sdk` include un verificatore tipizzato e un middleware per Express che gestisce per te la cattura del corpo grezzo, il controllo della firma e l'analisi dell'involucro:

```ts
import express from "express";
import { b1WebhookMiddleware } from "@churchapps/integration-sdk";

const app = express();
// Capture the raw body before JSON parsing — required so the signature still verifies.
app.use(express.json({ verify: (req, _res, buf) => { (req as any).rawBody = buf; } }));

app.post("/webhooks/b1", b1WebhookMiddleware({ secret: process.env.B1_WEBHOOK_SECRET! }), (req, res) => {
  const env = req.b1Webhook!;
  switch (env.event) {
    case "donation.created": console.log("new gift", env.data.amount); break;
  }
  res.sendStatus(200);
});
```

L'SDK espone anche `WebhookVerifier.verify(secret, rawBody, signatureHeader)` per runtime diversi da Express (funzioni serverless, Fastify, ecc.). Vedi il pacchetto su npm.

## Consegna e Tentativi

Il tuo endpoint dovrebbe rispondere con uno stato `2xx` il più rapidamente possibile — idealmente dopo aver solo accodato il lavoro, non dopo averlo elaborato. Qualsiasi risposta diversa da `2xx`, un errore di connessione o una risposta più lenta di **10 secondi** conta come consegna non riuscita.

Le consegne non riuscite vengono ritentate con backoff esponenziale — **16 tentativi in circa 11 giorni**. L'intervallo cresce da 1 minuto, passando per ore, fino a una cadenza giornaliera, poi intervalli di 2 giorni e infine di 3 giorni prima dell'ultimo tentativo (la pianificazione in `WebhookRetryPolicy.ts` somma circa 11 giorni). Dopo il sedicesimo tentativo fallito la consegna viene contrassegnata come `exhausted` e abbandonata.

La consegna è **almeno una volta**: una consegna può arrivare più di una volta (ad esempio, se il tuo endpoint ha successo ma la risposta va persa). Usa l'header `X-B1-Delivery-Id` per eliminare i duplicati — elabora ogni id una sola volta e tratta le ripetizioni come operazioni nulle.

### Disattivazione automatica

Se un webhook produce **tre consegne esaurite consecutive**, B1 lo disattiva automaticamente. Correggi il tuo endpoint, poi riattiva il webhook in B1Admin (oppure tramite `POST /membership/webhooks` con `"active": true`).

## Ispezionare e Ritrasmettere

L'editor dei webhook in B1Admin mostra una tabella **Recent Deliveries** — evento, stato, numero di tentativi, codice di risposta e data/ora. Selezionando una riga compaiono il payload completo inviato e la risposta ricevuta.

Usa **Redeliver** per rimettere in coda una consegna passata con il suo payload originale — utile dopo aver corretto un bug nel tuo endpoint, oppure per recuperare eventi che il tuo endpoint ha mancato mentre era inattivo.

## Requisiti dell'URL

Poiché gli URL dei webhook sono forniti dalla chiesa, B1 applica delle protezioni contro la server-side request forgery. Un URL di webhook viene rifiutato — alla registrazione e di nuovo prima di ogni consegna — se:

- non usa **`https`**
- punta a `localhost`, a un hostname `.local` / `.internal`, oppure
- si risolve in un indirizzo IP **privato, di loopback, link-local o di metadati cloud**

Il tuo endpoint deve essere un servizio HTTPS raggiungibile pubblicamente.
