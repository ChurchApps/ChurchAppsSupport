---
title: "Giving Architecture"
description: "Developer guide to ChurchApps giving: how B1 Admin and B1.church send donations through Stripe, PayPal, Kingdom Funding, Paystack, or PawaPay gateways."
---

# Giving Architecture

<div class="article-intro">

ChurchApps runs donations on a gateway-rail model: the church keeps its own Stripe (or PayPal, Kingdom Funding, Paystack, or PawaPay) account, and B1 never sits in the money path as a platform processor. Card data is tokenized in the browser and never reaches a ChurchApps server. This page maps the whole stack — the client-side provider registry in `@churchapps/apphelper`, the GivingApi gateway abstraction, the donation data model, and how gateway webhooks reconcile back into the database.

</div>

## Overview

```
┌─────────────────────────────┐                   ┌───────────────────────────────────────┐
│  B1App / B1Admin (browser)  │                   │  Payment gateway                      │
│                             │                   │  (Stripe / PayPal / KF / Paystack)  │
│  @churchapps/apphelper      │                   │                                       │
│  ┌───────────────────────┐  │ card entry in the │  Stripe Elements · KF tokenizer ·     │
│  │ Payment provider      │──┼──────────────────▶│  PayPal Hosted Fields                 │
│  │ registry              │  │◀── token / nonce ─│  (card never reaches a B1 server)     │
│  │ getPaymentProvider()  │  │                   └──────────▲────────────────┬───────────┘
│  │ Stripe · PayPal · KF  │  │                              │                │
│  └──────────┬────────────┘  │                              │                │
└─────────────┼───────────────┘                              │                │
              │  POST /giving/donate/charge | /subscribe     │                │
              │  { token, amount, funds, person }            │                │
              ▼                            charge / subscribe│                │ signed webhook
┌─────────────────────────────────────────────┐ (secret key) │                │ event
│  GivingApi — /giving module                 │──────────────┘                │
│  DonateController → GatewayService          │                               │
│  → GatewayFactory → IGatewayProvider        │◀──────────────────────────────┘
│  donations · funds · subscriptions · …      │  POST /giving/donate/webhook/:provider
└─────────────────────┬───────────────────────┘
                      │  save donations + fundDonations — dedup via eventLogs / transactionId
                      ▼
        SQLite (giving tables, church file)
```

Three principles hold across the stack:

1. **The gateway holds the card.** Every provider's entry widget tokenizes in the browser; the API only ever receives a token, nonce, or order id.
2. **One abstraction, many providers.** The browser resolves a `PaymentProvider` from a registry; the server resolves an `IGatewayProvider` from a factory. Both key off the same normalized provider name stored on the gateway record.
3. **Webhooks are the source of truth for settlement.** A charge response is recorded optimistically, but the gateway's signed webhook is what confirms (or creates) the completed donation, with idempotency guards on both sides.

## Client-side: the payment provider registry (`@churchapps/apphelper`)

The registry lives in `Packages/apphelper/src/donations/providers/`, with each provider's widgets and helpers under its own subfolder (`providers/stripe/`, `providers/paypal/`, `providers/kingdomfunding/`, `providers/paystack/`, `providers/pawapay/`) — nothing outside `providers/` branches on a provider name. A `PaymentProvider` (see `providers/types.ts`) bundles everything a host app needs for one gateway: a `descriptor` (admin labels, supported currencies, fee fields, default fee rates, dashboard/signup URLs), a `capabilities` flag set (saved cards, ACH, recurring, inline new-card entry, implicit save-on-tokenize), the React widgets for member entry (`MemberWrapper`/`MemberEntry`), guest giving (`GuestForm`), saved-method editing (`MethodEditForm`), and form-question payments (`FormPayment`), plus `buildChargeRequest(ctx, token)` — the one place the charge payload shape differs per provider. Each provider's `MemberWrapper` loads its own SDK from the gateway record's public key, so host apps never import a gateway SDK (B1App and B1Admin have no `@stripe/*` dependency). `pickDefaultGateway(gateways, capability?)` centralizes which of a church's gateways a surface should use.

`providers/registry.ts` holds the built-ins. They are **referenced by value**, not registered through a module side-effect, so a bundler's tree-shaking can never drop the registration:

```typescript
for (const p of [StripeProvider, KingdomFundingProvider, PayPalProvider, PaystackProvider, PawaPayProvider]) builtins.set(p.key, p);
```

| Function | Purpose |
|----------|---------|
| `getPaymentProvider(name)` | Resolve by normalized name; falls back to Stripe so a misconfigured provider never hard-crashes the donor form |
| `registerPaymentProvider(p)` | Register an extra provider at runtime (for a host app's custom gateway) |
| `listPaymentProviders()` | Enumerate built-ins + custom — used to build the admin gateway dropdown |
| `hasPaymentProvider(name)` | Membership check |

**Built-in client providers: Stripe, PayPal, Kingdom Funding, Paystack, PawaPay.** B1App and B1Admin only *read* the registry (`getPaymentProvider`, `listPaymentProviders`); neither calls `registerPaymentProvider` — registration stays inside apphelper.

Each provider tokenizes differently, but all keep the card out of B1:

| Provider | Entry widget | Token returned to API |
|----------|--------------|-----------------------|
| Stripe | Stripe `Elements` `CardElement` → `stripe.createPaymentMethod(...)`; the guest form also mounts an `ExpressCheckoutElement` (Apple Pay / Google Pay, one-time gifts) whose `onConfirm` resolves to the same `pm_…` id | payment-method id (`pm_…`); bank via `/paymentmethods/ach-setup-intent` — Financial Connections `us_bank_account` for USD gateways, Canadian PAD `acss_debit` (hosted mandate modal, mandate `default_for` invoices/subscriptions, one-off charges pass the mandate id) for CAD gateways |
| Kingdom Funding | Hosted tokenizer form keyed by the gateway public key | single-use nonce |
| PayPal | PayPal Hosted Fields (card, recurring) plus PayPal Smart Buttons with Venmo funding (one-time); both share one SDK load and the server order built via `/donate/client-token` + `/donate/create-order` | captured order id |
| Paystack | Paystack Inline popup (`js.paystack.co/v2/inline.js`) — the popup itself takes the payment (card, mobile money, bank transfer, USSD) | paid transaction reference; saved methods are Paystack `AUTH_…` authorization codes |
| PawaPay | `MobileMoneyEntry` (network + phone number); `tokenize()` starts the payment, polls until the donor has approved it on the phone, and only then resolves | PawaPay deposit id, already paid (`type: "mobile"`) |

Stripe's `finalizeResult` runs 3-D Secure / SCA in the browser (`providers/stripe/stripe3DS.ts` → `stripe.confirmCardPayment`) before the donation is considered complete; the shared form just calls `provider.finalizeResult(result)` with no knowledge of what it does.

## Server-side: the gateway abstraction (GivingApi)

The `/giving` module (`Api/src/modules/giving`) exposes the REST surface; the gateway plumbing lives in `Api/src/shared/helpers`. `DonateController` never talks to a gateway SDK directly — it goes through `GatewayService`, which resolves the right `IGatewayProvider` from `GatewayFactory` and hands it a decrypted `GatewayConfig`.

```
DonateController ─▶ GatewayService ─▶ GatewayFactory.getProvider(name) ─▶ IGatewayProvider
                        │ getGatewayConfig() decrypts privateKey / webhookKey
                        ▼
             StripeGatewayProvider · PayPalGatewayProvider · KingdomFundingGatewayProvider · PaystackGatewayProvider · …
```

`IGatewayProvider` (`shared/helpers/gateways/IGatewayProvider.ts`) is the contract every gateway implements — webhook lifecycle (`createWebhookEndpoint`, `verifyWebhookSignature`, `classifyWebhookEvent`), payment (`prepareCharge`, `processCharge`, `prepareSubscription`, `createSubscription`, `finalizeSubscription`, `cancelSubscription`), fees (`calculateFees`), saved-method handling (`listNormalizedPaymentMethods`, `buildAttachOptions`, `buildLocalMethodRecord`, `deletePaymentMethod`, `verifyMethodOwnership`, `ownsPaymentMethodId`), and optional extras (customers, orders, SetupIntents, event replay, `retryFailedPayment` for a failed subscription invoice, `registerPaymentMethodDomain` for Apple Pay domain verification). A provider that omits an optional hook is reported as unsupported for that action and the UI hides the control. Each provider class declares its own `capabilities` matrix (supported currencies, ACH, refunds, subscription requirements, transaction limits) — `GatewayService.getProviderCapabilities(provider)` just reads it — and flags like `logsDonationsImmediately` drive controller behavior without any provider-name conditionals in the controllers.

**Server providers registered in `GatewayFactory`:**

| Provider | Availability |
|----------|-------------|
| Stripe | Always on |
| PayPal | Always on |
| Kingdom Funding | Always on |
| Paystack | Always on (Nigeria, Ghana, South Africa, Kenya, Côte d'Ivoire merchants; currencies NGN/GHS/ZAR/KES/XOF/USD) |
| PawaPay | Always on (mobile money; currencies ZMW/UGX/TZS/RWF/KES/GHS/NGN/MWK/MZN/XOF/XAF/CDF/ETB/LSL/SLE/USD, limited to what the church's PawaPay account has active) |
| Square | Opt-in via the `ENABLE_SQUARE` environment flag |
| ePayMints | Opt-in via the `ENABLE_EPAYMINTS` environment flag |

Paystack differs from the others in that money moves before GivingApi is involved: the popup charges the donor, `processCharge` is a `GET /transaction/verify/:reference` whose paid amount and currency must match the donation being recorded (a reference already on file is never logged twice), and the first gift of a recurring schedule is logged from `finalizeSubscription` (verify → `POST /plan` → `POST /subscription` with `start_date` one interval out). Webhooks are signed with the secret key itself (`x-paystack-signature`, HMAC-SHA512 over the raw body) and Paystack has no webhook-management API, so the admin screen shows the URL for the church to paste into its dashboard. Renewal `charge.success` events carry no fund split; the provider recovers it from the donor's local `subscriptions`/`subscriptionFunds` rows. Only card authorizations are `reusable` — mobile money gifts are one-time only, so `createSubscription` refuses them. The demo data seeds a second church (Accra Community Church, `CHU00000002`) on a Paystack test-mode GHS gateway so the Paystack Playwright suite runs beside Grace's Stripe one.

PawaPay also takes the money before the charge, but without a popup:

1. `GET /giving/donate/mobile-money/networks/:churchId` lists the networks active on the church's account for its currency, with limits, decimals and approval type (PIN prompt, one-time code, or redirect).
2. `POST /giving/donate/mobile-money/start` stores the gift (funds, person, notes, purpose) in `eventLogs` as `mobile:<depositId>` **before** asking PawaPay for the money, so the callback can record the gift with its fund split even when the donor has closed the page. The browser picks the deposit id, so a retry can never start a second payment.
3. `GET /giving/donate/mobile-money/status/:churchId/:id` reports `pending`, `complete` or `failed`. It returns a fresh captcha pass on completion, since an approval can outlast the first one.
4. `POST /giving/donate/charge` with the deposit id looks the payment up at PawaPay, checks amount, currency and purpose, and logs the gift unless the callback already did.

The body of a PawaPay callback is only a hint: `verifyWebhookSignature` looks the payment up with the church's own token and ignores it unless its metadata names that church. The token is checked when a gateway is saved (`validateCredentials`), and `gateways.environment` (`sandbox` or anything else for live) picks the PawaPay host. For local testing, `PAWAPAY_API_URL` points the Api at a stand-in server. There is no recurring support.

Custom providers can be registered at runtime when `ENABLE_CUSTOM_GATEWAY_PROVIDERS` is set; `AbstractExperimentalGatewayProvider` is the base class for those. Provider names are matched case-insensitively.

### Gateway configuration & secrets

An admin saves gateway credentials via `POST /giving/gateways` (`GatewayController`). On save the controller encrypts the private and webhook keys with `EncryptionHelper` before persisting, then — on any non-localhost host — deletes the church's existing webhook and provisions a fresh one pointed at `/giving/donate/webhook/{provider}?churchId=…`. A church keeps one row per provider: saving a gateway replaces only the existing row for that same provider. Public reads (`GET /giving/gateways/churchId/:churchId`, `/configured/:churchId`) return public keys only.

## Data model

The giving schema (`Api/src/modules/giving/db/DatabaseTypes.ts`, models in `models/`) is stored in each church's SQLite file and accessed through Kysely (see [Database](../api/database.md)):

| Table | Role |
|-------|------|
| `gateways` | Per-church provider config: `provider`, `publicKey`, encrypted `privateKey`/`webhookKey`, `productId`, `payFees`, `currency`, `settings`, `environment` |
| `funds` | Giving designations (`name`, `description`, `taxDeductible`, `productId`). `description` is optional plain text (nullable `VARCHAR(500)`, saved trimmed, blank stored as NULL), returned by every fund endpoint including the anonymous `/giving/funds/churchId/:churchId` list, and rendered by apphelper's `FundDonation` under the selected fund on guest and member forms |
| `donationBatches` | Grouping for entry/reporting (`name`, `batchDate`, `status` `open`/`closed`, `closedDate`, `closedBy`) |
| `donations` | One gift: `batchId`, `personId`, `donationDate`, `amount`, `currency`, `method`, `status` (`pending`/`complete`/`failed`/`refunded`; statements, totals, dashboards and donation reports count only `complete` or null), `transactionId` |
| `fundDonations` | Allocation of a donation across one or more funds (`donationId`, `fundId`, `amount`) |
| `subscriptions` | Recurring gift; `id` is the gateway's subscription id, linked to `personId`, `customerId`, `gatewayId` |
| `subscriptionFunds` | Fund split for a recurring gift |
| `customers` | Links a `personId` to its gateway customer id, per `provider` |
| `gatewayPaymentMethods` | Saved cards/banks: `customerId`, `externalId`, `methodType`, `displayName`, `metadata` |
| `eventLogs` | Webhook/event audit trail and dedup key (`provider`, `providerId`, `eventType`, `status`, `resolved`) |
| `campaigns` / `pledges` | Pledge campaigns tied to a fund, and each person's pledged amount |

A donation is split across funds through `fundDonations` — the donation carries the total, each `fundDonation` carries a slice. `donations.currency` and `gateways.currency` carry the ISO currency; each provider advertises its `supportedCurrencies`, and amounts are formatted with `CurrencyHelper.formatCurrencyWithLocale`.

## End-to-end flows

### Member one-time and recurring (B1App)

The authenticated donate screen (`B1App/src/app/[sdSlug]/mobile/components/screens/DonatePage.tsx`) composes three apphelper components: `MultiGatewayDonationForm`, `PaymentMethods`, and `RecurringDonations`. B1App does the surrounding data-loading — `GET /donations/my`, `/gateways`, `/paymentmethods/personid/:id`, `/customers/:id/subscriptions` — and passes the gateway list through; the resolved provider loads its own SDK from the gateway's public key. The charge itself happens inside apphelper: the resolved provider tokenizes the (new or saved) method, then posts to `/giving/donate/charge` for a one-time gift or `/giving/donate/subscribe` for a recurring one. Both endpoints attribute a signed-in donor to their own `personId` (only `donations.edit` holders may attribute to someone else) and reject fund splits that add up to more than the charged amount. Recurring gifts create a `subscriptions` row plus `subscriptionFunds` and hand the schedule to the gateway (Stripe Subscriptions, PayPal Billing Plans, or a KF recurring schedule).

A signed-in member who opens a public giving link is redirected from `/donate` to `/mobile/donate`. `B1App/src/app/[sdSlug]/mobile/helpers/memberDonateUrl.ts` keeps the link's `fundId`, `amount`, and `recurring` params on that redirect and adds `view=give`, so `MultiGatewayDonationForm` opens with the link's choices applied.

Deleting a saved method (`DELETE /giving/paymentmethods/:id/:customerid`) is refused with **409** `{ error, code: "payment_method_in_use" }` when one of that customer's live recurring gifts is charged to it; the rule applies to admins too. `GatewayService.activeSubscriptionIdsUsingMethod` uses the provider's own `activeSubscriptionIdsUsingMethod` hook when it has one (Stripe matches the subscription's `default_payment_method` / `default_source`, falling back to the customer's invoice default, across active, trialing, past_due, unpaid and paused subscriptions), otherwise filters `listNormalizedSubscriptions` (Kingdom Funding, Paystack). Providers that can't list gifts by customer (PayPal, Square), or a lookup that throws, return `null` and the delete proceeds as before. On the client, apphelper's `PaymentMethods` reads the error with `DonationHelper.parseApiError` and shows the `donation.paymentMethods.inUse` label.

### Guest / anonymous giving

The public donate page (`B1App/src/app/[sdSlug]/(public)/[pageSlug]/components/DonatePage.tsx`) and the "give now" panel render `NonAuthDonationWrapper` from `@churchapps/apphelper/website`, which injects reCAPTCHA and the gateway's Elements context around the provider's `GuestForm`. Guests get no login, no saved methods, and no history. On the server, `DonationRequestGuard.isGuest` also treats a login that belongs to no church as a guest. The flow fetches `GET /giving/funds/churchId/:id` and `GET /giving/donate/gateways/:churchId` (public keys only), verifies the visitor with `POST /giving/donate/captcha-verify`, tokenizes in the browser, and posts to `/giving/donate/charge` (or `/subscribe`). The verify call returns a 10-minute HMAC-signed `captchaPass` (`Api/src/modules/giving/helpers/CaptchaPass.ts`) that the form sends with every guest money call; with `CAPTCHA_ENFORCE=true` the Api refuses guest `create-order`, `charge`, `subscribe`, `addcard`, and `ach-setup-intent-anon` calls without a valid pass for that church. Guest paid event registrations (`POST /content/registrations/register`) check the same pass just before their charge; see [Event Registrations](./registrations.md#payment-flow). Guest ACH uses the anonymous `POST /giving/paymentmethods/ach-setup-intent-anon`, which allows instant (Financial Connections) verification only: a microdeposit check finishes days later, after the guest page is gone, so it could never complete the gift. The form refuses to charge an unverified SetupIntent and points the donor to card or a signed-in bank setup.

Several guest-form options ride on the same charge call. `?fundId=` and `?amount=` on the donate URL preselect the fund split (read by each provider's guest form on mount, routed through the normal fund-change handler so totals and fees update). `?recurring=1` (parsed by `DonationHelper.isRecurringLink` / `isRecurringLinkValue`) starts the Stripe, PayPal, Paystack and Kingdom Funding guest forms, and the member `MultiGatewayDonationForm`, on Recurring; it is only applied where the one-time/recurring choice is offered, and the donor can still switch. B1Admin's `GivingLinkDialog` (`buildGivingLink`) builds these URLs for a fund (**Giving Link**) or the bare page (**Giving Page Link**). `anonymous: true` makes `DonateController.charge` discard any person the client sent and log the gift with `personId = null`; the guest form skips `/people/loadOrCreate` and the customer/vault step, and the three immediate-log providers stop resolving a person from the gateway customer. Apple Pay needs the page's domain registered with Stripe, so a Stripe guest form posts once per session to the public, rate-limited `POST /giving/donate/register-domain`, which only accepts a domain that belongs to the church (`<subDomain>.b1.church`, a row in the content module's domains table, or a local host) before calling Stripe's payment-method-domains API.

### Admin recording and Stripe import (B1Admin)

The B1Admin donations section (`B1Admin/src/donations/`) is where finance teams work. Batch entry (`components/BulkDonationEntry.tsx`) records cash/check/in-kind gifts by posting `/giving/donations` then `/giving/funddonations` — no gateway involved. The person record's **Log a gift** sheet (`components/LogGiftDialog.tsx`) does the same for a single gift, first finding the batch whose `batchDate` matches the gift date or creating one named for that date (`POST /giving/donationbatches`), and deleting the donation/new batch again if a later step fails. Funds, batches, campaigns, and statements each map to their `/giving/*` CRUD routes; the giving statements pages (`BatchGivingStatementsPage`, `PrintAllStatementsPage`) request one calendar year with `GET /donations?startDate=&endDate=` and `GET /fundDonations?startDate=&endDate=` rather than the church's full history, which could exceed Lambda's response size limit. The member-style donate panel (`B1Admin/src/donationComponents/`) reuses the same apphelper components as B1App.

Reporting and accounting hand-offs are client-side or report-runner work, not gateway work: the batch page's QuickBooks export builds a journal-entry CSV from the batch's `donations` + `fundDonations` (debit Undeposited Funds, one credit per fund), the Summary page's Lapsed Givers view runs `Api/reports/lapsedGivers.json` through the generic report runner with person names resolved by `ReportOutput`, and country receipt formats (Canada / Australia / New Zealand) are church settings in the membership key/value store rendered by `GivingStatementDocument` and duplicated in the B1App print page (`B1App/src/app/[sdSlug]/mobile/donate/print/page.tsx`).

The statement settings saved by `StatementFormatSettingsEdit` (Settings > Giving) are public rows read through `/settings/public/:churchId`, with no giving schema involved:

| Setting key | Effect |
|-------------|--------|
| `statementFormat` | Blank = Standard, or `canada` / `australia` / `newZealand` for the legal receipt block |
| `statementRegistrationNumber`, `statementOrgAddress` | Country formats print them in the legal block. On Standard, a non-blank value prints in the Organization card ("Tax ID: …", and the org address replaces the church profile address) |
| `statementDisclaimer` | Replaces the default "no goods or services" sentence when non-blank; `{churchName}` is substituted and the text is rendered as plain text (`white-space: pre-line`). Receipts still drop it when `receiptShowsDisclaimer` is false |
| `statementYearStartMonth` | 1–12, blank = January. Statement years are named by the calendar year they start in |
| `memberGivingYears`, `givingNote` | Member visibility limit and the note printed on statements |

Statement-year math lives in `B1Admin/src/donations/statementPeriod.ts`, mirrored in `B1App/src/app/[sdSlug]/mobile/helpers/statementPeriod.ts` (`statementYearOf`, `statementRange`, `statementYearLabel`, `statementPeriodLabel`). The admin Giving Statements page, Print All, the one-donor statement, the person giving view's year pills, and B1App's giving history and print page all bucket gifts by `statementYearOf` and request `statementRange(year, startMonth)` as the `startDate`/`endDate` window; the Api already accepts any range. A donor's `person.donorNumber`, when set, prints with the donor block on statements and receipts in both apps. B1Admin's statement print pages (`PrintDonationPage`, `PrintAllStatementsPage`) pass the church's `logoLight` setting (via `usePrintLogo` in `B1Admin/src/components/PrintChurchHeader.tsx`) so the logo prints at the top of each statement, and wait for the image before auto-printing.

### Batch status and the Enter Donations permission

Batches can be closed so a counted deposit stays as it was. `POST /giving/donationbatches/:id/close` and `/:id/reopen` (Donations.Edit only) are the only writers of `status`, `closedDate` and `closedBy` (`DonationBatchRepo.setStatus`); a normal batch save never touches them, so posting a batch can't reopen it. Write access is centralized in `Api/src/modules/giving/helpers/BatchAccessHelper.ts`: Donations.Edit may change anything, while the narrower Donations.Enter permission (`GivingApi` / `Donations` / `Enter`, "Enter Donations" in the role editor) may create batches and save or delete donations and fund splits only while both the donation's current batch and its target batch are open, and never for a gateway gift (one with a `transactionId`). A blocked write returns `403 { error: "This batch is closed." }`. Reading batches accepts Donations.ViewSummary or Donations.Enter so a counter can pick the batch they are entering into. Donations.Enter also reads, but only while a batch is open: without Donations.ViewSummary, Donations.View or Donations.Edit (`BatchAccessHelper.canSeeClosedBatches`) the batch list leaves closed batches out and `GET /donationbatches/:id` is `404` for a closed one, and without Donations.View (`canSeeBatchDonations`, `canSeeDonation`) a counter may load `GET /donations?batchId=`, `GET /donations/:id`, and `GET /funddonations?batchId=` / `?donationId=` for open batches only. So a counting-team role needs Enter Donations alone. On the client, `B1Admin/src/donations/batchAccess.ts` mirrors these rules (`canSeeBatches`, `canEnterDonations`, `canChangeBatch`, `canSeeClosedBatches`, `canOpenBatch`), and `Header` / `SecondaryMenuHelper` show **Donations > Batches** to anyone who can see batches even without View Summary.

### Converting mixed-currency totals

Any endpoint that returns a single combined total across possibly-mixed-currency gifts — the giving summary KPIs (`GivingKpiCards`), a donation batch total, a fund total, and the B1App donate screen's year-to-date/period totals — converts to the church's default currency server-side rather than summing unlike currencies. `Api/src/shared/helpers/ExchangeRateHelper.ts` fetches rates from `api.frankfurter.dev` keyed by the church currency, caches them in-process for 12 hours, and exposes `convertTotals(rows, churchCurrency, rates)`: rows are pre-grouped by currency in SQL (a handful of groups, never a per-gift conversion), each group is converted and summed, and the result carries an `isConverted` flag the client uses to show a "Converted at current exchange rates" note. `GET /donations/exchange-rates` exposes the rate table to clients that need it (B1App's donate screen); the rates themselves are never accepted from a request, only ever fetched server-side, so a client can't influence a reported total. Individual donation records and historical/original-currency reports are never converted — only combined totals are.

Stripe import (`B1Admin/src/donations/StripeImportPage.tsx`) backfills gifts made outside B1: it calls `POST /giving/donate/replay-stripe-events` with `dryRun: true` for a preview, then `dryRun: false` to import. The server lists Stripe events for the date range, adds succeeded one-time charges from before Stripe's 30-day event history (back to February 1, 2026, because older gifts were saved without a transaction id), and skips anything already recorded — matched first by `eventLogs` provider id, then by transaction id, then by `DonationRepo.findMatchingDonation` (amount + date + person) so a re-run never double-imports. Subscription `charge.succeeded` / `payment_intent.succeeded` events are skipped because `invoice.paid` records those gifts; newer Stripe API versions drop `PaymentIntent.invoice`, so the skip also keys off the "Subscription …" description. Refunded and disputed payments are skipped too, since importing them would record the full amount.

## Webhooks and reconciliation

Settled payments and subscription state changes arrive at `POST /giving/donate/webhook/:provider?churchId=…` (`DonateController.webhook`). Processing is deliberately idempotent:

1. **Verify** — `GatewayService.verifyWebhook` delegates to the provider's signature check; a failed signature returns 401. Events that don't need processing short-circuit with 200.
2. **Dedup the event** — `EventLogRepo.loadByProviderId` skips a webhook already recorded in `eventLogs`. The event is recorded last, after its work is done, so a delivery that fails partway is retried by the provider instead of being skipped. Rows written along the way use deterministic ids, so the retry can't save the gift twice.
3. **Dedup the donation** — before creating anything, `DonationRepo.loadByTransactionId` is checked against every candidate id the payload might carry. This absorbs duplicate deliveries, multi-stage ACH events (pending → settled), and the case where `/donate/charge` already logged the gift optimistically.
4. **Apply** — the provider's `classifyWebhookEvent(eventType)` says what the event means (`donation` pending/complete/refunded, `cancel-subscription`, or `ignore`); completed payments create a `complete` donation (or promote an existing `pending` or `failed` one), ACH-style events land as `pending` until settlement, a failed subscription invoice (Stripe `invoice.payment_failed`) creates a `failed` donation keyed on the invoice id, cancellation events delete the local `subscriptions` row, and refund events update the matching gift (see [Refunds](#refunds)). For Stripe, both `charge.refunded` and `charge.dispute.closed` classify as refunded; `verifyWebhookSignature` drops a dispute close unless its status is `lost`, and the gift is matched by payment intent or the dispute's `charge` id within the webhook's church (an unknown charge is a no-op, never a new row). `charge.dispute.closed` is in `StripeHelper.webhookEvents`, so endpoints created before it need a gateway re-save or `tools/manual/stripe-webhook-events.ts --apply`. The controller never inspects provider-specific event names.

A one-time Stripe card gift is recorded from `charge.succeeded` or `payment_intent.succeeded`, whichever arrives, because webhook endpoints created before 2026 only receive the first. Both save it under the PaymentIntent id, so `DonationRepo.saveOnce` keeps one gift. Uncaptured charges and subscription charges are ignored.

**Payments with no gift.** `MissingGiftHelper` watches for a payment that succeeded but was never recorded. `/donate/charge` adds a row to the shared directory when a one-time payment's gift is still to come, and saving the gift removes it. The nightly timer emails support one list of the rows left after 2 hours (8 days for bank gifts), with church names and totals but no donor names. Recurring gifts, and payments that need another step from the donor's bank, are not covered. A self-hosted server does this only when `SUPPORT_EMAIL` is set.

**Settings alerts.** `GatewayAlertHelper` emails everyone who can edit the church's settings when its gateway is added or removed, or its provider, keys, mode, or settings change. Fee and currency changes don't count, and the keys are never in the email.

### Refunds {#refunds}

Refunds can start in B1 Admin or in the provider's own dashboard. Either way `DonationRepo.applyRefund` brings the gift in line with what the provider reports: a full refund sets `status` to `refunded`; a partial one lowers `amount` to what remains and adds negative `fundDonations` rows, so each fund carries its share.

| Provider | Event |
|----------|-------|
| Stripe | `charge.refunded`, and `charge.dispute.closed` when the dispute is lost |
| PayPal | `PAYMENT.CAPTURE.REFUNDED`, `PAYMENT.CAPTURE.REVERSED` (gateways saved before these were added must be re-saved to subscribe) |
| Paystack | `refund.processed` |
| PawaPay | The refund callback (`refund.completed`). `refundCharge` waits about 12 seconds; after that `/donate/refund/:id` answers `{ success: true, pending: true, refundId }` and the gift stays `complete` until the callback |
| Kingdom Funding | A void before settlement only (`transaction.void.success`, turned on in the merchant portal). Refunds after settlement don't arrive and are entered by hand |

Registration charges are tagged as such and credited to the registration (see [Registrations](./registrations.md)); the webhook never logs them as gifts.

### Gift dates

`donationDate` for an online gift is the calendar day at the church, from `ChurchDateHelper.toChurchDate`: the church's own zone, then its first campus's, then New York. A church outside the Americas with no zone set (or only the New York default) is dated in UTC, since New York would put a morning gift on the day before.

### Failed recurring gifts and dunning

A `failed` donation is the unit of work for recovery. `GET /giving/donations/failed` lists them with the newest gateway failure message from `eventLogs` and a `canRetry` flag from the gateway's capabilities; `POST /giving/donate/retry/:donationId` calls the provider's `retryFailedPayment` (Stripe pays the open invoice), and the resulting webhook promotes the row to `complete` through the normal dedup path. Dunning emails go to the donor from the webhook handler on day 0, then from `DunningHelper.run` in the midnight timer (wired in both `lambda/timer-handler.ts` and `RailwayCron.ts`) at 3 and 7 days; each send is recorded in `eventLogs` as `provider: "dunning"`, `providerId: "<donationId>:<day>"`, so a rerun never emails twice. When Stripe gives up and cancels the subscription (`customer.subscription.deleted` with `cancellation_details.reason: "payment_failed"`), `DunningHelper.notifyCanceled` emails the donor once (`providerId: "<subscriptionId>:canceled"`); donor- or admin-initiated cancels stay silent. Stripe never adds events to an existing endpoint: after changing `StripeHelper.webhookEvents`, either re-save the gateway or run `tools/manual/stripe-webhook-events.ts` (dry run by default, `--apply` to write) against prod.

Providers with `logsDonationsImmediately` (PayPal, Kingdom Funding, Paystack, PawaPay) have their charges logged from the `/charge` response (no webhook round-trip required for the happy path), while Stripe relies on `payment_intent.succeeded` or `charge.succeeded` / `invoice.paid` and ACH `payment_intent.processing`. Fee handling (`POST /giving/donate/fee`, the `payFees` gateway flag, and each provider's `calculateFees`) computes the "cover the fees" gross-up on the donor side — B1 takes no platform cut, so no application fee is ever added. The fee request's `type` picks the rate set: `type: "ach"` makes `DonateController.calculateFee` pass `paymentType: "bank"` to `GatewayService.calculateFees`, anything else passes `"card"`. Stripe's bank path uses `flatRateACH` (a percent) capped at `hardLimitACH`; Kingdom Funding's uses `flatRateKFACH` / `transFeeKFACH`, each falling back to `flatRateKF` / `transFeeKF` when unset or empty (`0` is a real value). The Stripe, Kingdom Funding and member (`MultiGatewayDonationForm`) forms send `type: "ach"` for bank gifts, and the Kingdom Funding guest form re-requests the fee when the donor toggles Card / Bank.

:::info
The charge and webhook paths write the same `donations` / `fundDonations` rows. The `transactionId` is the join key that keeps an optimistic charge log and its later webhook from producing two donations for one gift.
:::

## Related Pages

- [Giving Endpoints](../api/endpoints/giving.md) — full REST surface for donations, funds, batches, gateways, subscriptions, payment methods, and webhooks
- [AppHelper](../shared-libraries/app-helper.md) — the npm package that ships the payment provider registry and donation components
- [Module Structure](../api/module-structure.md) — how the GivingApi module is organized server-side
