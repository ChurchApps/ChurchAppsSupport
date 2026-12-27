---
title: "Webhooks"
description: "Set up real-time webhooks from B1 Admin: register endpoints, choose events, verify HMAC signatures, handle retries, and redeliver failed payloads."
---

# Webhooks

<div class="article-intro">

Webhooks let a church push real-time notifications to third-party tools — automation platforms (Zapier, n8n), CRMs, accounting systems, or anything that accepts an HTTP POST. When a person, group, or household changes in B1, B1 sends a signed JSON payload to every URL subscribed to that event.

</div>

<div class="prereqs">
<h4>Before You Begin</h4>

- A church admin with the **Edit Church Settings** permission registers and manages webhooks
- Your receiving endpoint must be reachable over **HTTPS** at a public address
- Have a way to store the signing secret securely — it is shown only once

</div>

## Overview

Webhooks are **outbound** only: B1 calls your endpoint, you do not call B1. Each webhook is a per-church subscription consisting of a destination URL, a signing secret, and a list of subscribed events.

Delivery uses a **durable outbox**: when a subscribed event occurs, B1 records a delivery row and a background worker POSTs it within about a minute. Failed deliveries are retried with exponential backoff. Nothing is lost if a delivery is slow or your endpoint is briefly down.

A workflow step's **Call Webhook** action is a separate, simpler mechanism: a single unsigned POST with no retries and no delivery log. See [Calling a webhook](../../b1-admin/serving/workflows.md#calling-a-webhook).

## Registering a Webhook

### In B1Admin

Go to **Settings → Developer → Webhooks → New Webhook**. Enter a name, the payload URL, and select the events to subscribe to. On save, the **signing secret is displayed once** — copy it immediately and store it with your integration. It is never shown again (you can rotate it later, but you cannot retrieve the original).

### Via the API

All endpoints are under the Membership module base path `/membership/webhooks` and require either a JWT from a church admin with the `Settings / Edit` permission, **or an [API key](./api-keys.md) minted with the `settings:write` scope**. The same routes accept both. This is what lets Zapier register webhooks on the church's behalf when a Zap is turned on.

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

The create response — and **only** the create response — includes the `secret`:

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

| Method & Path | Purpose |
|---|---|
| `GET /membership/webhooks` | List the church's webhooks (secret omitted) |
| `GET /membership/webhooks/events` | The catalog of valid event names, as `{ groups, all }` |
| `GET /membership/webhooks/:id` | Load one webhook |
| `POST /membership/webhooks` | Create (no `id`) or update (with `id`) |
| `POST /membership/webhooks/:id/regenerate-secret` | Rotate the signing secret; returns the new value once |
| `DELETE /membership/webhooks/:id` | Delete a webhook |
| `GET /membership/webhooks/:id/deliveries` | Recent delivery attempts for a webhook |
| `GET /membership/webhooks/deliveries/:deliveryId` | Full payload and response for one delivery |
| `POST /membership/webhooks/deliveries/:deliveryId/redeliver` | Re-queue a delivery |

## Event Catalog

Event names follow the pattern `{entity}.{action}`. Fetch the live list from `GET /membership/webhooks/events`.

| Event | Fires when |
|---|---|
| `person.created` | A person is added |
| `person.updated` | A person record is changed |
| `person.destroyed` | A person is deleted (payload also carries the person's `email` when one was on file) |
| `household.created` | A household is added |
| `household.updated` | A household is changed |
| `household.destroyed` | A household is deleted |
| `group.created` | A group is added |
| `group.updated` | A group is changed |
| `group.destroyed` | A group is deleted |
| `group.member.added` | A person is added to a group |
| `group.member.removed` | A person is removed from a group |
| `group.member.requested` | A member asks to join a group that requires approval (payload carries `groupName` and `personName`) |
| `donation.created` | A gift is recorded, by manual entry or online. A gift that starts out pending fires once, when it is first recorded with `status` `pending`; `donation.completed` follows if it clears |
| `donation.updated` | A donation record is edited and saved. A status change reported by the payment gateway does not fire this event |
| `donation.completed` | A pending gift clears, or a failed gift is paid by a retry. Fires once per gift. A gift that is already complete when it is recorded only fires `donation.created` |
| `donation.refunded` | All or part of a gift is refunded, in B1 or at a gateway that reports it (Stripe, PayPal, Paystack; Kingdom Funding reports voids only, PawaPay only refunds started in B1). Fires once per refund. `refundAmount` is what this refund sent back. After a partial refund `status` stays `complete` and `amount` is what is left; after a full refund `status` is `refunded` and `amount` is what was given |
| `subscription.created` | A donor starts a recurring gift (payload carries `amount`, `interval`, and `subscriptionFunds`) |
| `subscription.cancelled` | A recurring gift stops: canceled by the donor or staff in B1, or ended at a gateway that reports it (Stripe, PayPal, Paystack). The payload carries `subscriptionFunds`. Pausing does not fire it |
| `attendance.recorded` | A visit is logged (manual entry or check-in) |
| `attendance.checkout` | A checked-in person is checked out at a kiosk (payload carries `checkoutTime` and `checkedOutBy`) |
| `session.created` | A new attendance session is created (manually or auto on first check-in) |
| `form.submission.created` | A form is submitted |
| `event.created` | A calendar event is added |
| `event.updated` | A calendar event is edited |
| `event.destroyed` | A calendar event is deleted |
| `registration.created` | Someone registers for an event (the payload includes the registration's `members`) |
| `registration.cancelled` | A registration is cancelled by the member or by staff; fires once per registration, not again when a cancelled registration is restored |
| `list.member.added` | A person joins a saved people list (payload carries `listName` and `personName`) |
| `list.member.removed` | A person leaves a saved people list |

## Payload Format

Every delivery is an HTTP `POST` with a JSON body and these headers:

| Header | Description |
|---|---|
| `Content-Type` | Always `application/json` |
| `X-B1-Event` | The event name, e.g. `person.created` |
| `X-B1-Delivery-Id` | Unique id for this delivery attempt — use it to deduplicate |
| `X-B1-Signature` | HMAC-SHA256 signature of the raw body (see below) |
| `X-B1-Timestamp` | Unix epoch seconds when the request was sent |
| `User-Agent` | `B1-Webhooks/1.0` |

The body wraps the changed resource in a small envelope:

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

For `*.destroyed` events, `data` contains only the `id` and `churchId` of the deleted record. `person.destroyed` also carries the deleted person's `email` when they had one.

Events whose payloads reference other records by id also carry human-readable names, looked up when the event fires: `personName` and `groupName` on the group membership events, `personName` on attendance, donation, recurring gift, and list membership events, `groupName` on `session.created`, and `formName` (plus `personName` when the submission is tied to a person) on `form.submission.created`. Wherever `personName` is added, `personEmail` is added as well when the person has an email address on file. `form.submission.created` also carries `submitterName`, the name (or, failing that, the email) entered on the form.

## Connector Types

The default delivery format is the JSON envelope above — `connectorType: "standard"`. For [Slack and Discord](/docs/b1-admin/integrations/slack-discord) the same webhook engine instead posts a chat-shaped message that those services accept directly:

| `connectorType` | Body sent | Use when |
|---|---|---|
| `"standard"` (default) | `{event, churchId, occurredAt, data}` envelope, signed | You're writing your own integration, or pointing at Zapier or a custom server |
| `"slack"` | `{ "text": "💝 New donation: $50.00 from Jordan Rivera" }` | You're posting straight to a Slack Incoming Webhook URL |
| `"discord"` | `{ "content": "💝 New donation: $50.00 from Jordan Rivera" }` | You're posting straight to a Discord channel webhook URL |
| `"mailchimp"` | n/a — the connector calls Mailchimp's API itself | You want [audience sync](/docs/b1-admin/integrations/services/mailchimp) with no URL to host |

The connector type is set in the **Connector Type** dropdown on the webhook editor, or via `connectorType` in the `POST /membership/webhooks` body. The signed `X-B1-Signature` header is still sent for Slack/Discord deliveries (they ignore it harmlessly), so switching a webhook back to `standard` later requires no resigning.

Slack and Discord are pure body reshapes — the engine still POSTs to the church-supplied URL. `mailchimp` is the first connector that instead owns its HTTP exchange: per event it issues authenticated upsert/archive/tag requests against Mailchimp's API (`MailchimpConnector.deliver`), and its credentials (`{apiKey, audienceId}`) are stored AES-encrypted in `webhooks.connectorConfig`, write-only through the API. Mailchimp webhooks accept only person, group-member, and list-member events; the save route verifies the key and audience against Mailchimp before accepting. Delivery rows store the standard envelope, so the delivery log shows what B1 saw alongside Mailchimp's response. Unmapped situations (person with no email, event with no mapping) complete as succeeded with a `Skipped:` response body rather than burning retries.

## Test Deliveries

Every webhook editor has a **Send Test Event** button — the corresponding API call is `POST /membership/webhooks/:id/test`. The test route builds a synthetic payload for the first subscribed event (or for the subscribed event named in an optional `event` field of the request body), dispatches it synchronously through the real signed-delivery path (and through `formatForConnector` for Slack/Discord), and returns the resulting delivery row including `responseStatus` and `responseBody`. Use it to confirm connectivity and signature handling before flipping the integration on for real. For `mailchimp` webhooks the test instead verifies the stored credentials against the Mailchimp API (a synthetic event would write a fake subscriber into the church's real audience) and returns a delivery-shaped result without creating a row.

## Verifying Signatures

Always verify `X-B1-Signature` before trusting a payload. The signature is `sha256=` followed by the hex HMAC-SHA256 of the **raw request body** keyed with your signing secret. Compute it over the bytes you received — do not re-serialize the parsed JSON.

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

Reject any request whose signature does not match. Optionally also reject requests whose `X-B1-Timestamp` is more than a few minutes old to limit replay windows.

## SDK Support

For Node.js, `@churchapps/integration-sdk` ships a typed verifier and an Express middleware that handles the raw-body capture, signature check, and envelope parsing for you:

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

The SDK also exposes `WebhookVerifier.verify(secret, rawBody, signatureHeader)` for non-Express runtimes (serverless functions, Fastify, etc.). See the package on npm.

## Delivery & Retries

Your endpoint should respond with a `2xx` status as quickly as possible — ideally after only queuing the work, not after processing it. Any non-`2xx` response, a connection failure, or a response slower than **10 seconds** counts as a failed delivery.

Failed deliveries are retried with exponential backoff — **16 attempts over roughly 11 days**. The interval grows from 1 minute, through hours, to daily, then 2-day and finally a 3-day gap before the last attempt (the schedule in `WebhookRetryPolicy.ts` adds up to about 11 days). After the 16th failed attempt the delivery is marked `exhausted` and abandoned.

Delivery is **at-least-once**: a delivery may arrive more than once (for example, if your endpoint succeeds but the response is lost). Use the `X-B1-Delivery-Id` header to deduplicate — process each id only once and treat repeats as no-ops.

### Auto-disabling

If a webhook produces **three consecutive exhausted deliveries**, B1 disables it automatically. Fix your endpoint, then re-enable the webhook in B1Admin (or via `POST /membership/webhooks` with `"active": true`).

## Inspecting & Redelivering

The webhook editor in B1Admin shows a **Recent Deliveries** table — event, status, attempt count, response code, and timestamp. Selecting a row reveals the full payload that was sent and the response that came back.

Use **Redeliver** to re-queue any past delivery with its original payload — useful after fixing a bug in your endpoint, or to backfill events your endpoint missed while it was down.

## URL Requirements

Because webhook URLs are church-supplied, B1 enforces guards against server-side request forgery. A webhook URL is rejected — at registration and re-checked before every delivery — if it:

- does not use **`https`**
- points at `localhost`, a `.local` / `.internal` hostname, or
- resolves to a **private, loopback, link-local, or cloud-metadata** IP address

Your endpoint must be a publicly reachable HTTPS service.
