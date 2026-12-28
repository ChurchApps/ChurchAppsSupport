---
title: "Webhooks"
description: "Sett opp sanntidswebhooks fra B1 Admin: registrer endepunkter, velg hendelser, verifiser HMAC-signaturer, håndter gjenforsøk og send feilede data på nytt."
---

# Webhooks

<div class="article-intro">

Webhooks lar en kirke sende sanntidsvarsler til tredjepartsverktøy – automatiseringsplattformer (Zapier, n8n), CRM-systemer, regnskapssystemer, eller hva som helst som tar imot en HTTP POST. Når en person, gruppe eller husstand endres i B1, sender B1 en signert JSON-nyttelast til hver URL som abonnerer på den hendelsen.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- En kirkeadministrator med tillatelsen **Edit Church Settings** registrerer og administrerer webhooks
- Mottaksendepunktet ditt må kunne nås over **HTTPS** på en offentlig adresse
- Du må ha en måte å lagre signeringshemmeligheten sikkert på – den vises bare én gang

</div>

## Oversikt {#overview}

Webhooks er bare **utgående**: B1 kaller endepunktet ditt, du kaller ikke B1. Hver webhook er et abonnement per kirke som består av en mål-URL, en signeringshemmelighet og en liste over abonnerte hendelser.

Levering bruker en **varig utboks**: når en abonnert hendelse inntreffer, lagrer B1 en leveringsrad, og en bakgrunnsprosess sender POST-forespørselen innen cirka ett minutt. Mislykkede leveringer prøves på nytt med eksponentiell backoff. Ingenting går tapt hvis en levering er treg, eller endepunktet ditt er nede en kort stund.

Et arbeidsflyttrinns **Call Webhook**-handling er en egen, enklere mekanisme: en enkelt usignert POST uten gjenforsøk og uten leveringslogg. Se [Kalle en webhook](../../b1-admin/serving/workflows.md#calling-a-webhook).

## Registrere en webhook {#registering-a-webhook}

### I B1Admin

Gå til **Settings → Developer → Webhooks → New Webhook**. Skriv inn et navn, mottaker-URL-en og velg hendelsene du vil abonnere på. Ved lagring **vises signeringshemmeligheten én gang** – kopier den med en gang og lagre den sammen med integrasjonen din. Den vises aldri igjen (du kan rotere den senere, men du kan ikke hente den opprinnelige).

### Via API-et

Alle endepunkter ligger under basisstien for Membership-modulen `/membership/webhooks`, og krever enten en JWT fra en kirkeadministrator med `Settings / Edit`-tillatelsen, **eller en [API-nøkkel](./api-keys.md) laget med omfanget `settings:write`**. De samme rutene tar imot begge. Det er dette som gjør at Zapier kan registrere webhooks på kirkens vegne når en Zap slås på.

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

Opprettelsessvaret – og **bare** opprettelsessvaret – inneholder `secret`:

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

| Metode og sti | Formål |
|---|---|
| `GET /membership/webhooks` | Lister kirkens webhooks (hemmeligheten utelates) |
| `GET /membership/webhooks/events` | Katalogen over gyldige hendelsesnavn, som `{ groups, all }` |
| `GET /membership/webhooks/:id` | Laster én webhook |
| `POST /membership/webhooks` | Oppretter (uten `id`) eller oppdaterer (med `id`) |
| `POST /membership/webhooks/:id/regenerate-secret` | Roterer signeringshemmeligheten; returnerer den nye verdien én gang |
| `DELETE /membership/webhooks/:id` | Sletter en webhook |
| `GET /membership/webhooks/:id/deliveries` | Nylige leveringsforsøk for en webhook |
| `GET /membership/webhooks/deliveries/:deliveryId` | Full nyttelast og svar for én levering |
| `POST /membership/webhooks/deliveries/:deliveryId/redeliver` | Legger en levering i kø på nytt |

## Hendelseskatalog {#event-catalog}

Hendelsesnavn følger mønsteret `{entity}.{action}`. Hent den aktuelle listen fra `GET /membership/webhooks/events`.

| Hendelse | Utløses når |
|---|---|
| `person.created` | En person legges til |
| `person.updated` | En personpost endres |
| `person.destroyed` | En person slettes (nyttelasten inneholder også personens `email` når en var registrert) |
| `household.created` | En husstand legges til |
| `household.updated` | En husstand endres |
| `household.destroyed` | En husstand slettes |
| `group.created` | En gruppe legges til |
| `group.updated` | En gruppe endres |
| `group.destroyed` | En gruppe slettes |
| `group.member.added` | En person legges til i en gruppe |
| `group.member.removed` | En person fjernes fra en gruppe |
| `group.member.requested` | Et medlem ber om å bli med i en gruppe som krever godkjenning (nyttelasten inneholder `groupName` og `personName`) |
| `donation.created` | En gave registreres, enten manuelt eller på nett. En gave som starter som ventende, utløser én gang, når den først registreres med `status` `pending`; `donation.completed` følger hvis den går gjennom |
| `donation.updated` | En gaveregistrering redigeres og lagres. En statusendring rapportert av betalingsgatewayen utløser ikke denne hendelsen |
| `donation.completed` | En ventende gave går gjennom, eller en mislykket gave betales ved et nytt forsøk. Utløses én gang per gave. En gave som allerede er fullført når den registreres, utløser bare `donation.created` |
| `donation.refunded` | Hele eller deler av en gave refunderes, i B1 eller hos en gateway som rapporterer det (Stripe, PayPal, Paystack; Kingdom Funding rapporterer bare annulleringer, PawaPay bare refusjoner startet i B1). Utløses én gang per refusjon. `refundAmount` er det denne refusjonen sendte tilbake. Etter en delvis refusjon forblir `status` `complete`, og `amount` er det som er igjen; etter en full refusjon er `status` `refunded`, og `amount` er det som ble gitt |
| `subscription.created` | En giver starter en gjentakende gave (nyttelasten inneholder `amount`, `interval` og `subscriptionFunds`) |
| `subscription.cancelled` | En gjentakende gave stopper: kansellert av giveren eller ansatte i B1, eller avsluttet hos en gateway som rapporterer det (Stripe, PayPal, Paystack). Nyttelasten inneholder `subscriptionFunds`. Pauser utløser ikke denne hendelsen |
| `attendance.recorded` | Et besøk logges (manuell oppføring eller innsjekking) |
| `attendance.checkout` | En innsjekket person sjekkes ut på en kiosk (nyttelasten inneholder `checkoutTime` og `checkedOutBy`) |
| `session.created` | En ny oppmøteøkt opprettes (manuelt eller automatisk ved første innsjekking) |
| `form.submission.created` | Et skjema sendes inn |
| `event.created` | En kalenderhendelse legges til |
| `event.updated` | En kalenderhendelse redigeres |
| `event.destroyed` | En kalenderhendelse slettes |
| `registration.created` | Noen melder seg på en hendelse (nyttelasten inkluderer påmeldingens `members`) |
| `registration.cancelled` | En påmelding avbestilles av medlemmet eller av ansatte; utløses én gang per påmelding, ikke igjen når en avbestilt påmelding gjenopprettes |
| `list.member.added` | En person blir med i en lagret personliste (nyttelasten inneholder `listName` og `personName`) |
| `list.member.removed` | En person forlater en lagret personliste |

## Nyttelastformat {#payload-format}

Hver levering er en HTTP `POST` med en JSON-kropp og disse headerne:

| Header | Beskrivelse |
|---|---|
| `Content-Type` | Alltid `application/json` |
| `X-B1-Event` | Hendelsesnavnet, f.eks. `person.created` |
| `X-B1-Delivery-Id` | Unik id for dette leveringsforsøket – bruk den til å fjerne duplikater |
| `X-B1-Signature` | HMAC-SHA256-signatur av den rå kroppen (se nedenfor) |
| `X-B1-Timestamp` | Unix-epoketid i sekunder da forespørselen ble sendt |
| `User-Agent` | `B1-Webhooks/1.0` |

Kroppen pakker den endrede ressursen inn i en liten konvolutt:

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

For `*.destroyed`-hendelser inneholder `data` bare `id` og `churchId` for den slettede posten. `person.destroyed` inneholder også den slettede personens `email` når de hadde en.

Hendelser der nyttelasten refererer til andre poster med id, inneholder også lesbare navn, slått opp når hendelsen utløses: `personName` og `groupName` på gruppemedlemskapshendelsene, `personName` på oppmøte-, gave-, gjentakende gave- og listemedlemskapshendelsene, `groupName` på `session.created`, og `formName` (pluss `personName` når innsendingen er knyttet til en person) på `form.submission.created`. Der `personName` legges til, legges `personEmail` til også når personen har en e-postadresse på fil. `form.submission.created` inneholder også `submitterName`, navnet (eller, hvis det ikke finnes, e-posten) som er oppgitt i skjemaet.

## Tilkoblingstyper {#connector-types}

Standard leveringsformat er JSON-konvolutten ovenfor – `connectorType: "standard"`. For [Slack og Discord](/docs/b1-admin/integrations/slack-discord) sender den samme webhook-motoren i stedet en chatmelding i riktig format, som disse tjenestene tar imot direkte:

| `connectorType` | Sendt kropp | Bruk når |
|---|---|---|
| `"standard"` (standard) | `{event, churchId, occurredAt, data}`-konvolutt, signert | Du skriver din egen integrasjon, eller peker mot Zapier eller en egen server |
| `"slack"` | `{ "text": "💝 New donation: $50.00 from Jordan Rivera" }` | Du poster direkte til en Slack Incoming Webhook-URL |
| `"discord"` | `{ "content": "💝 New donation: $50.00 from Jordan Rivera" }` | Du poster direkte til en Discord-kanals webhook-URL |
| `"mailchimp"` | ikke relevant – tilkoblingen kaller Mailchimps API selv | Du vil ha [målgruppesynkronisering](/docs/b1-admin/integrations/services/mailchimp) uten en URL å hoste |

Tilkoblingstypen settes i rullegardinlisten **Connector Type** i webhook-redigeringen, eller med `connectorType` i `POST /membership/webhooks`-kroppen. Den signerte `X-B1-Signature`-headeren sendes fortsatt for Slack-/Discord-leveranser (de ignorerer den uten problemer), så å bytte en webhook tilbake til `standard` senere krever ingen ny signering.

Slack og Discord er rene omforminger av kroppen – motoren sender fortsatt til kirkens oppgitte URL. `mailchimp` er den første tilkoblingen som i stedet eier sin egen HTTP-utveksling: per hendelse sender den autentiserte upsert-, arkiverings- og tagg-forespørsler til Mailchimps API (`MailchimpConnector.deliver`), og legitimasjonen (`{apiKey, audienceId}`) lagres AES-kryptert i `webhooks.connectorConfig`, bare-skriv gjennom API-et. Mailchimp-webhooks godtar bare person-, gruppemedlem- og listemedlemshendelser; lagringsruten bekrefter nøkkelen og målgruppen mot Mailchimp før den aksepterer dem. Leveringsrader lagrer standardkonvolutten, slik at leveringsloggen viser hva B1 så sammen med Mailchimps svar. Umappede situasjoner (person uten e-post, hendelse uten mapping) fullføres som vellykket med en `Skipped:`-svarkropp i stedet for å bruke opp gjenforsøk.

## Testleveringer {#test-deliveries}

Hver webhook-redigering har en knapp **Send Test Event** – det tilsvarende API-kallet er `POST /membership/webhooks/:id/test`. Testruten bygger en syntetisk nyttelast for den første abonnerte hendelsen (eller for hendelsen som er angitt i et valgfritt `event`-felt i forespørselens kropp), sender den synkront gjennom den ekte signerte leveringsveien (og gjennom `formatForConnector` for Slack/Discord), og returnerer den resulterende leveringsraden med `responseStatus` og `responseBody`. Bruk den til å bekrefte tilkobling og signaturhåndtering før du slår på integrasjonen for alvor. For `mailchimp`-webhooks verifiserer testen i stedet de lagrede legitimasjonene mot Mailchimps API (en syntetisk hendelse ville skrevet en falsk abonnent inn i kirkens ekte målgruppe), og returnerer et resultat i leveringsformat uten å opprette en rad.

## Verifisere signaturer {#verifying-signatures}

Verifiser alltid `X-B1-Signature` før du stoler på en nyttelast. Signaturen er `sha256=` etterfulgt av den heksadesimale HMAC-SHA256 av den **rå forespørselskroppen**, nøklet med signeringshemmeligheten din. Beregn den over bytene du mottok – ikke serialiser den parsede JSON-en på nytt.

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

Avvis alle forespørsler der signaturen ikke stemmer. Du kan også valgfritt avvise forespørsler der `X-B1-Timestamp` er mer enn noen få minutter gammel, for å begrense replay-vinduer.

## SDK-støtte {#sdk-support}

For Node.js leveres `@churchapps/integration-sdk` med en typet verifiserer og en Express-middleware som håndterer opptak av rå kropp, signatursjekk og parsing av konvolutten for deg:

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

SDK-en tilbyr også `WebhookVerifier.verify(secret, rawBody, signatureHeader)` for kjøremiljøer som ikke er Express (serverløse funksjoner, Fastify osv.). Se pakken på npm.

## Levering og gjenforsøk {#delivery-and-retries}

Endepunktet ditt bør svare med en `2xx`-status så raskt som mulig – helst etter bare å ha satt arbeidet i kø, ikke etter å ha behandlet det. Ethvert svar som ikke er `2xx`, en tilkoblingsfeil, eller et svar som er tregere enn **10 sekunder**, teller som en mislykket levering.

Mislykkede leveringer prøves på nytt med eksponentiell backoff – **16 forsøk over cirka 11 dager**. Intervallet vokser fra 1 minutt, gjennom timer, til daglig, deretter et gap på 2 dager og til slutt 3 dager før siste forsøk (tidsplanen i `WebhookRetryPolicy.ts` summerer til omtrent 11 dager). Etter det 16. mislykkede forsøket markeres leveringen som `exhausted` og oppgis.

Levering er **minst én gang**: en levering kan komme mer enn én gang (for eksempel hvis endepunktet ditt lykkes, men svaret går tapt). Bruk headeren `X-B1-Delivery-Id` til å fjerne duplikater – behandle hver id bare én gang, og behandle gjentakelser som no-op.

### Automatisk deaktivering {#auto-disabling}

Hvis en webhook gir **tre etterfølgende utmattede leveringer**, deaktiverer B1 den automatisk. Rett endepunktet ditt, og aktiver webhooken igjen i B1Admin (eller via `POST /membership/webhooks` med `"active": true`).

## Inspisere og levere på nytt {#inspecting-and-redelivering}

Webhook-redigeringen i B1Admin viser en tabell **Recent Deliveries** – hendelse, status, antall forsøk, svarkode og tidspunkt. Når du velger en rad, vises hele nyttelasten som ble sendt, og svaret som kom tilbake.

Bruk **Redeliver** for å legge en tidligere levering i kø på nytt med den opprinnelige nyttelasten – nyttig etter at du har rettet en feil i endepunktet ditt, eller for å fylle inn hendelser endepunktet gikk glipp av mens det var nede.

## URL-krav {#url-requirements}

Fordi webhook-URL-er oppgis av kirken, håndhever B1 vern mot server-side request forgery. En webhook-URL avvises – ved registrering og på nytt før hver levering – hvis den:

- ikke bruker **`https`**
- peker mot `localhost`, et `.local`- / `.internal`-vertsnavn, eller
- løser seg til en **privat, loopback-, link-local- eller skymetadata**-IP-adresse

Endepunktet ditt må være en offentlig tilgjengelig HTTPS-tjeneste.
