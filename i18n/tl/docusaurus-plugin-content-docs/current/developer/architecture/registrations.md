---
title: "Mga Event Registration"
description: "Paano gumagana ang event registration sa B1 Admin at B1App: uri ng dadalo, deposito, bayad na add-on, discount code, bayad sa gateway at offline, refund, promosyon sa waitlist, at pagkansela."
---

# Mga Event Registration

<div class="article-intro">

Nakatira ang native na event registration sa content module at, simula ng paid-registrations wave, nagdadala ng buong commerce model: mga uri ng dadalo na may presyo, mga opsyonal na add-on selection na may presyo, mga discount code, mga bayad sa pamamagitan ng umiiral na giving gateway ng simbahan, at isang waitlist na pinapatakbo ng status. Sadyang muling ginagamit ng daloy ng pera ang giving stack -- ang registration controller ay naniningil sa pamamagitan ng parehong abstraction na `GatewayService` / `IGatewayProvider` na nakadokumento sa [Giving](./giving.md), kaya walang datos ng card o kaalaman sa SDK ng gateway sa content module. Inilalarawan ng pahinang ito ang data model, mga panuntunan sa presyo at capacity, at ang mga daloy ng registration, bayad, refund, waitlist, at pagkansela.

</div>

## Pangkalahatang-tanaw

```
┌──────────────────────────────┐            ┌─────────────────────────────────────────────┐
│ B1App (member portal)        │            │ Api — content module                        │
│  registration wizard ·       │   HTTPS    │  RegistrationController                     │
│  My Registrations            │ ─────────▶ │   /content/registrations                    │
├──────────────────────────────┤            │  RegistrationPricingHelper (server pricing) │
│ B1Admin (staff)              │            │  RegistrationHelper (emails)                │
│  event registration settings │            └───────────────┬─────────────────────────────┘
│  · roster · CSV export       │                            │ processCharge
└──────────────────────────────┘                            ▼
                                            ┌─────────────────────────────────────────────┐
                                            │ shared gateway abstraction (giving)         │
                                            │  GatewayService → IGatewayProvider          │
                                            │  Stripe · PayPal · Kingdom Funding          │
                                            └─────────────────────────────────────────────┘
```

Tatlong panuntunan ang nananatili sa buong stack:

1. **Ang server ang may hawak ng presyo.** Ang mga client ay nagsusumite ng type id, selection id, at dami; kinukuwenta ng `RegistrationPricingHelper.computeTotal()` ang kabuuan sa panig ng server, at muling bine-validate ang mga coupon sa oras ng singil. Hindi kailanman pinagkakatiwalaan ang halagang ipinadala ng client.
2. **Tinitiyak ang capacity nang atomic sa oras ng insert.** Inilalagay ng bawat capacity-limited na insert ang bilang sa mismong `INSERT … SELECT … FROM dual WHERE …` na statement, kaya hindi maaaring kunin ng dalawang sabay na registration ang huling puwesto. Ang capacity ng event ay binibilang ang **tao**, hindi ang registration. Hinango mula sa status ang mga bilang (`pending`/`confirmed`), hindi nakatago.
3. **Dumadaan ang mga bayad sa giving rails.** Tinatawag ng `RegistrationController` ang shared na `GatewayService.processCharge` gamit ang naka-configure na gateway ng simbahan -- ang parehong provider abstraction, modelo ng tokenization, at SCA handling gaya ng mga donasyon.

## Data model (`Api/src/modules/content`)

Nasa `models/Registration.ts` ang mga model; nasa `db/DatabaseTypes.ts` ang mga table mapping; isang repo kada table sa ilalim ng `repositories/`.

| Table | Kahulugan | Mga pangunahing field |
|-------|-----------|-----------|
| `registrations` | Isang registration (isang household/party para sa isang event) | eventId, personId, householdId, **status** (`pending` / `confirmed` / `waitlisted` / `cancelled`), totalAmount, amountPaid, couponId, waitlistNotifiedDate, registeredDate, cancelledDate |
| `registrationMembers` | Isang dadalo sa isang registration | registrationId, personId, firstName, lastName, **registrationTypeId** |
| `registrationTypes` | Mga uri ng dadalo kada event (hal. Adult / Child) | eventId, name, description, **price**, **depositAmount** (nullable; sinisingil kada dadalo sa checkout sa halip na presyo), **capacity**, minAgeYears, maxAgeYears, formId, sort, active |
| `registrationSelections` | Mga pinangalanang add-on na opsyon na may presyo (hal. T-shirt) | eventId, name, description, **price**, **capacity**, **maxQuantity** (pinakamataas bawat registration), sort, active |
| `registrationSelectionChoices` | Dami ng selection na pinili ng isang registration/miyembro | registrationId, registrationMemberId, selectionId, **quantity** |
| `registrationPayments` | Ang payment ledger: isang row kada galaw ng pera sa isang registration | registrationId, gatewayId, provider, transactionId, method, amount, currency, **kind** (`charge` online / `payment` na inilagay ng staff offline / `refund`), **status** (`succeeded`, o `pending` habang may gateway refund na ginagawa), personId |
| `registrationCoupons` | Mga discount code kada event | eventId, code, **discountType** (`percent` / `amount`), **value**, startDate, endDate, **minMembers**, **maxUses**, active |

Nasa row ng `events` ang mga setting ng registration: `registrationEnabled`, `capacity`, `registrationOpenDate` / `registrationCloseDate`, `formId`, `waitlistEnabled`, **`allowSelfCancel`** (bit, default 1), **`allowPayLater`** (bit, default 0), at **`confirmationMessage`** (nullable VARCHAR(2000), plain text). Dumating ang huling tatlo noong Nobyembre 2026, kasama ng `registrationTypes.depositAmount` (nullable na decimal) at ng hindi kaugnay na free-text na `location` sa mga event.

Mga tala:

- **Walang table para sa waitlist.** Ang mga waitlisted na party ay mga row ng `registrations` na may `status = 'waitlisted'`; ang buong lifecycle ng waitlist ay mga transisyon ng status sa iisang table na iyon.
- **Walang nakaimbak na counter.** Ang mga bilang na "sold" / "used" (capacity ng event, capacity kada uri, capacity kada selection, paggamit ng coupon) ay kinukuwenta gamit ang correlated subquery sa mga row na ang status ay nasa `('pending','confirmed')` (`RegistrationTypeRepo.loadActiveWithUsage`, `RegistrationRepo.countActiveForEvent` / `countActiveForCoupon`). Kaya ang pagkansela ng registration ay nagpapalaya ng capacity nang walang anumang bookkeeping.
- Ang mga presyo ay decimal na column na kinokonberte gamit ang `Number()` sa loob ng pricing helper.
- **Ang `amountPaid` ay net ng ledger.** Dinadagdagan ito ng mga singil at offline na bayad, binabawasan ito ng mga refund, at ang balanseng dapat bayaran ay palaging `totalAmount − amountPaid` (`RegistrationPaymentHelper.balanceDue`). Hindi kailanman binabago ng mga refund ang `status`.

## REST surface

Lahat ay nasa ilalim ng `/content/registrations` (`controllers/RegistrationController.ts`), binabantayan ng `Permissions.registrations` (`view` / `edit`):

| Route | Access | Layunin |
|-------|--------|---------|
| `POST /register` | anonymous | Kumpletong pagsusumite: guest, miyembro, o Add Attendee ng staff; server pricing, pagsusuri ng capacity, opsyonal na singil |
| `GET /types/event/:eventId`, `GET /selections/event/:eventId` | public | Mga type/selection na may nakuhang `used` / `remainingCapacity` para sa wizard |
| `POST /types`, `DELETE /types/:id` (kaparehong sa `/selections`, `/coupons`) | `registrations.edit` | CRUD ng settings ng staff |
| `POST /coupons/validate` | public | Inline na validation ng discount code habang nasa wizard |
| `GET /coupons/event/:eventId` | staff | Mga coupon na may bilang ng paggamit |
| `GET /event/:eventId` · `GET /event/:eventId/count` | staff · public | Roster; `{ count }`, ang bilang ng tao sa mga aktibong registration, para sa display ng capacity |
| `GET /event/:eventId/household` | authed | `{ personIds }`: alin sa sarili mong mga miyembro ng household ang nasa aktibong registration na para sa event (nagpapagana ng markang **Already registered** sa wizard) |
| `POST /event/:eventId/balance-reminders` | `registrations.edit` | Nag-e-email sa bawat aktibong registrant na may utang; nagbabalik ng `{ sent }` |
| `GET /person/:personId` · `GET /:id` · `GET /payments/:registrationId` | authed | My Registrations, detalye, kasaysayan ng bayad |
| `PUT /:id` | may-ari/staff | Pag-edit pagkatapos ng pagsusumite — pinapalitan ang mga miyembro at pagpili ng selection ng sariwang atomic na pagsusuri ng capacity (409 `status: "full"` kapag ang edit ay nagdaragdag ng tao lampas sa capacity ng event), muling kinukuwenta ang `totalAmount`; hindi kailanman awtomatikong nagsisingil o nagre-refund. Ang body na may `formSubmissionId` o `notes` lamang ay hindi nire-reprice (ginagamit ng **Answer questions**) |
| `POST /:id/pay` | may-ari/staff | "Complete payment": sinisingil ang `totalAmount − amountPaid` (409 habang `waitlisted`), kinukumpirma ang `pending` na registration kapag bayad na nang buo |
| `POST /:id/payments` | `registrations.edit` | Mag-record ng offline na bayad (`cash` / `check` / `other`) |
| `POST /:id/refunds` | `registrations.edit` | Mag-record ng offline na refund (walang tawag sa gateway) |
| `POST /payments/:paymentId/refund` | `registrations.edit` | Buo o bahagyang refund ng online na singil sa pamamagitan ng gateway |
| `POST /:id/promote` | staff | Manual na pag-promote mula sa waitlist |
| `POST /:id/cancel` | may-ari/staff | Kanselahin; tinatanggihan ng 403 ang may-ari kapag naka-off ang `allowSelfCancel` ng event; nagti-trigger ng awtomatikong pag-promote mula sa waitlist |
| `POST /:id/restore` | `registrations.edit` | Ibalik ang nakanselang registration na may muling pagsusuri ng capacity, uri, coupon, at duplicate |
| `DELETE /:id` | `registrations.edit` | Hard delete; 409 `registration-has-payments` kapag may kahit isang row sa ledger; nagti-trigger ng awtomatikong pag-promote mula sa waitlist |

**Naha-harang sa server ang mga duplicate na dadalo.** Tinatawag ng `register` (para sa mga hindi guest na pagsusumite), `PUT /:id`, at `restore` ang `RegistrationRepo.loadRegisteredPersonIds` para sa registrant at sa bawat naka-link na miyembrong `personId`, at tinatanggihan ng 409 `already-registered` (kasama ang mga `personIds` na may problema) kapag may sinuman sa kanila ang nasa ibang aktibong registration para sa event. Nalalapat ito pati sa Add Attendee ng staff. Bawat nalikhang registration ay naglalabas ng webhook na `registration.created` sa pamamagitan ng `WebhookDispatcher`, at bawat totoong pagkansela ay naglalabas ng `registration.cancelled` (tingnan ang [Pagkansela, restore, at delete](#cancellation-restore-and-delete)).

## Presyo at mga discount code

Ang `helpers/RegistrationPricingHelper.ts` ang iisang awtoridad ng matematika ng pera:

- `computeTotal()` ay nagsusuma ng presyo ng type ng bawat miyembro kasama ang `presyo × dami` ng bawat choice ng selection.
- `validateCoupon()` ay nagpapatupad ng aktibong flag, saklaw ng petsa (`startDate`/`endDate`), `minMembers` laban sa laki ng party na isinumite, at `maxUses` laban sa bilang ng redemption na hinango mula sa status.
- `applyDiscount()` -- ang `percent` ay nagbabawas ng `total × value/100`; ang `amount` ay nagbabawas ng `value`; kapwa ay bumabagsak sa zero.
- `computeDueNow()` -- kung ano ang sinisingil ngayon sa checkout: kapareho ng kabuuan ng `computeTotal()` pero ang presyo ng bawat type ay pinapalitan ng deposito nito (ibinabalik ng `depositFor()` ang deposito lamang kapag higit sa zero at mas mababa sa presyo), buo ang presyo ng mga selection, at nililimitahan sa diskwentadong kabuuan. Sinusuportahan ng `isValidDeposit()` ang `POST /types`, na tumatanggi sa deposito na zero o mas mababa, o higit sa presyo, na may 400.

Tinatawag ng wizard ang `POST /coupons/validate` para sa inline na feedback, pero muling vina-validate at muling ina-apply ng `register` ang coupon sa panig ng server -- ang kabuuang ipinapakita ng client ay advisory lang.

## Ang atomic na idiom ng capacity

Bawat capacity-limited na insert ay may kasamang capacity check sa mismong `INSERT`. Binibilang ng capacity ng event ang tao: bawat attendee row, at ang registrant kapag walang row na maaaring siya (`helpers/registrationPeople.ts`, na may parehong panuntunan sa SQL sa `RegistrationRepo`). Sine-save ang mga attendee row sa loob ng parehong `withChurchTransaction` ng registration, dahil bumubuo sila ng bilang na sinusuri laban sa susunod na sign-up. Sa antas ng event (`RegistrationRepo.atomicInsertWithCapacityCheck`):

```sql
INSERT INTO registrations (id, churchId, eventId, ...)
  SELECT ?, ?, ?, ...
  FROM dual
  WHERE (…people on the event's pending and confirmed registrations…) + ? <= ?  -- party size, capacity
```

Ang zero na apektadong row ay nangangahulugang hindi kasya ang buong party. Ang event na lampas na sa capacity ay pinapanatili ang lahat ng nasa loob nito at wala nang tinatanggap na bago hanggang bumaba ang bilang. Ang parehong idiom ang nagbabantay sa insert kada uri (`RegistrationMemberRepo.atomicInsertWithTypeCapacity`, na nagbibilang ng mga miyembrong naka-join sa mga aktibong registration) at sa dami kada selection (`RegistrationSelectionChoiceRepo.atomicInsertWithCapacityCheck`, gamit ang `COALESCE(SUM(quantity),0) + ? <= capacity`). Kapag may pumalyang insert ng miyembro o selection sa kalagitnaan ng registration, binabawi ng controller ang bahagyang registration gamit ang `deleteCascade()` at iniuulat kung aling uri o selection ang naubos.

## Daloy ng bayad {#payment-flow}

Ang `processRegistrationCharge` sa controller ang tanging lugar kung saan nakakaapekto ang mga registration sa pera, at ito ay manipis na client ng giving stack:

```
RegistrationController ─▶ RepoManager.getRepos("giving").gateway
                       ─▶ GatewayService.getGatewayForChurch(churchId, …)
                       ─▶ GatewayService.processCharge(gateway, chargeData)
                             └▶ IGatewayProvider.processCharge  (Stripe / PayPal / Kingdom Funding)
```

Nangyayari ang tokenization sa browser gaya ng sa mga donasyon (tingnan ang [Giving](./giving.md)) -- muling ginagamit ng wizard ang apphelper payment provider registry, kaya maaaring magbayad ang mga naka-log in na miyembro gamit ang mga naka-save na card at nagto-tokenize ng bagong card ang mga guest. Sinasalamin ng controller ang mga kakaibang ugali ng provider ng `DonateController` (mga payment-method id ng Kingdom Funding na `pm-{id}`, mga tugon ng Stripe SCA na `requires_action` na ibinabalik sa client nang hindi nagtatala ng bayad). Ang matagumpay na singil ay nagsusulat ng row ng `registrationPayments` (kind na `charge`), dinadagdagan ang `amountPaid`, at kinukumpirma ang registration.

**Isang beses lamang nai-credit ang bawat bayad.** Minamarkahan ang charge ng registration id at uri nito (`signup` o `balance`) at ipinapadala kasama ng idempotency key. Kinukuha ng `RegistrationCreditHelper.credit` ang isang ledger row sa pamamagitan ng `transactionId`, kaya alinman ang unang dumating, ang checkout response o ang gateway webhook, iyon ang nagku-credit sa registration at walang ginagawa ang isa pa. Ito rin ang paraan kung paano pa rin natatapos ang signup ng bayad na kinailangan ng 3-D Secure, o na isinara nang maaga ang browser. Ang claim na naiwang hindi tapos nang 2 minuto ay maaaring kunin ng iba.

Ang `pay` ay naglalagay ng reservation habang nagcha-charge: ang ikalawang pagtatangka ay nakakakuha ng 409 ("Another payment on this registration is in progress"), at ang bayad na nagamit na sa ibang lugar ay tinatanggihan din sa 409. Ang currency ay laging nagmumula sa gateway ng simbahan, hindi sa request.

Pareho ang landas ng code ng dalawang entry point: `register` (magbayad sa pag-sign up) at `pay` (bayad ng balanse / pagkumpleto ng waitlist). Sa pag-sign up, sinisingil ng `register` ang `computeDueNow()`, hindi ang buong kabuuan, kaya ang registration na may deposit type ay kinukumpirma na may balanse pang dapat bayaran; sinisingil ng `pay` mamaya ang natitirang balanse.

Nilalaktawan ng `register` ang singil sa tatlong kaso at sine-save ang registration bilang `pending` na may `amountPaid = 0`, na iniiwan ang buong kabuuan bilang balanseng dapat bayaran:

- **Add Attendee ng staff.** Ang body ay may dalang `personId` na hindi sa caller, walang `guestInfo`, at may `registrations.edit` ang caller sa simbahang iyon. Dapat umiiral ang tao (404 kung hindi), nilalampasan ang filter ng miyembro ng household, at walang singil.
- **Walang gateway.** Walang giving gateway ang simbahan (sinusuri ng `hasGateway` ang `gateway.loadAll`). Ang payment step ng B1App ay nagpapakita ng **Register and Pay Later** sa halip na form ng card.
- **Pay later.** Ang body ay nagpapadala ng `payLater: true` at naka-on ang `allowPayLater` ng event. Kapag may gateway at naka-off ang `allowPayLater`, tinatanggihan ng 400 ang `payLater`. Ipinapakita lamang ng B1App ang button na **Register and Pay Later** sa tabi ng form ng card kapag naka-on ang `allowPayLater`.

Ang mga bayad na pumalya ay binibilang sa `AnonymousRateLimiter` (15 kada oras, bawat login para sa mga miyembro ng simbahan at bawat IP address para sa mga guest). Lampas sa limitasyon, ibinabalik ng `register` ang bagong registration at nagbabalik ng 429, at nagbabalik ng 429 ang `/:id/pay` para sa sinumang walang `registrations.edit`. Ang tumatawag na naka-sign in sa ibang simbahan ay binibilang bilang guest, at tanging payment method na pagmamay-ari ng tumatawag o kakapasok lamang niya ang maaaring singilin.

Ang mga guest (walang `au.id`, o naka-sign in sa ibang simbahan) na may presyong registration ay dapat magdala ng `captchaPass` mula sa `POST /giving/donate/captcha-verify`. Tumatakbo ang `CaptchaPass.verify` (ngayon ay nasa `shared/helpers`) ilang sandali bago ang singil, kaya hindi naaapektuhan ang mga waitlist at libreng pag-sign up. Kapag `CAPTCHA_ENFORCE=true` at kulang o hindi valid ang pass, ibinabalik ang bagong registration gamit ang `deleteCascade()` at nagbabalik ang tawag ng 403. Ipinapakita ng `RegistrationPaymentForm` ng B1App ang checkbox ng reCAPTCHA sa mga guest at ipinapadala ang pass kasama ng pag-save ng card at ng registration.

## Mga bayad sa offline at refund

Ang mga galaw ng pera ng staff sa labas ng checkout ay dumadaan sa tatlong route ng `registrations.edit`. Hawak ng `RegistrationPaymentHelper` ang matematika para magkasundo ang controller at ang `registrationCommerce.ts` ng B1Admin sa kung ano ang pinapayagan.

- **Offline na bayad** (`POST /:id/payments`, body na `{ amount, method, checkNumber? }`). Ang `method` ay `cash`, `check`, o `other`; ang check number ay itinatabi sa `transactionId`. Dapat positibo ang amount, may hanggang dalawang decimal, at hindi lalampas sa balanseng dapat bayaran (hindi kailanman naitatala ang sobrang bayad). Tinatanggihan para sa `cancelled` at `waitlisted` na registration. Nagsusulat ng row na `kind: "payment"` at ina-apply ang `statusAfterPayment()`, kaya nagiging `confirmed` ang `pending` kapag bayad na nang buo.
- **Offline na refund** (`POST /:id/refunds`). Kaparehong body; nililimitahan sa `amountPaid`; nagsusulat ng row na `kind: "refund"` nang walang tawag sa gateway.
- **Gateway refund** (`POST /payments/:paymentId/refund`, body na `{ amount }`). Para lamang sa online na singil (`isGatewayPayment`: hindi refund, may `provider` at `transactionId`, succeeded). Nililimitahan ang amount ng `refundableForPayment()`: ang singil na minus ang mga naunang refund laban sa parehong `transactionId`, at hindi kailanman higit sa net na `amountPaid`. Hinahanap ng controller ang gateway ng simbahan para sa provider na iyon na `GatewayService.supportsRefund()`, nagre-reserve ng row na `pending` na refund nang atomic (`reservePendingRefund`, na humaharang din sa pangalawang refund na nasa proseso sa loob ng 15 minuto), pagkatapos ay tinatawag ang parehong `GatewayService.refundDonation` path na ginagamit ng mga donasyon, may amount at idempotency key na `registration-refund-{rowId}`. Kapag pumalya, binubura ang na-reserve na row at walang naitala; kapag nagtagumpay, minamarkahang `succeeded` ang row at ibinababa ang `amountPaid` gamit ang compare-and-set retry (`updatePaidIfUnchanged`).

Tinatanggihan ng tatlo ang magkaparehong row na muling inilagay sa loob ng 60 segundo bilang double submit (409), ina-update ang `amountPaid` gamit ang compare-and-set, at ibinabalik ang registration kasama ang mga na-refresh nitong bayad. Hindi kailanman binabago ng mga refund ang `status`. Ang handler ng giving webhook na `charge.refunded` ay hindi kailanman nagsusulat sa `registrationPayments`, kaya hindi maitatala nang dalawang beses ang refund ng registration.

## Mga email at paalala sa balanse

Ipinapadala ng `RegistrationHelper` ang bawat email ng registration sa pamamagitan ng `TransactionalEmailHelper`:

- **Kumpirmasyon** (`sendConfirmationEmail`) sa register, kasama ang mga waitlisted na pag-sign up. Kapag may `confirmationMessage` ang event, idinadagdag ito ng `confirmationMessageHtml()` na naka-HTML-escape at may mga line break na ginawang `<br>`, maliban para sa mga `waitlisted` na registration. Wala ito sa mga anonymous na public na response ng event.
- **Paalala sa balanse** (`sendBalanceReminderEmail`) mula sa `POST /event/:eventId/balance-reminders`. Ang mga tatanggap ay `pending` o `confirmed` na registration na may `personId` at positibong balanse; kinukuha ang email ng tao sa pamamagitan ng membership gateway, at nilalaktawan ang mga walang email. Nakalista sa email ang total, bayad, at balanse sa currency ng simbahan, at naka-link ito sa My Registrations (`/mobile/registrations` sa B1 site ng simbahan). Walang itinatala na naipadala ang paalala; ang response ay `{ sent }`.
- **Pagkansela** (`sendCancellationEmail`) sa pagkansela, at **availability ng waitlist** sa promosyon (sa ibaba).

## Pagkansela, restore, at delete {#cancellation-restore-and-delete}

- **Cancel** (`POST /:id/cancel`). Ang registrant o staff na may `registrations.edit`; tinatanggihan ng 403 ang registrant kapag `false` ang `allowSelfCancel` ng event. Ang mga row na nakansela na ay nagbabalik ng 400, kaya minsan lang nangyayari ang transisyon: nagiging `cancelled` ang status, itinatakda ang `cancelledDate`, inilalabas ang `registration.cancelled` sa pamamagitan ng `WebhookDispatcher` na may parehong hugis ng `registration.created` (inilalantad din bilang workflow trigger na "Event · Registration Cancelled" sa `EventTriggerHelper`), ipinapadala ang email ng pagkansela, at ang mga waitlisted na registration ay ina-promote sa mga bakanteng puwesto. Nananatili ang mga row ng bayad.
- **Restore** (`POST /:id/restore`, `registrations.edit`). Mula lamang sa `cancelled`. Sinusuri, sa pagkakasunod: walang sinuman sa registration ang nasa ibang aktibong registration (409 `already-registered`); capacity ng event sa pamamagitan ng `RegistrationRepo.restoreWithCapacityCheck`, isang atomic na update sa estilo ng insert idiom (409 `event-full`); pagkatapos ang capacity kada uri at `maxUses` ng coupon, binabawi ang restore na may 409 `type-full` o `coupon-max-uses` kung lumampas na ang alinman. Ang ibinalik na status ay `pending` kapag may utang na balanse at `confirmed` kung wala, at nililinis ang `cancelledDate`. Hindi nagpo-promote o nagpapadala ng email ang restore.
- **Delete** (`DELETE /:id`, `registrations.edit`). Tinatanggihan ng 409 `registration-has-payments` kapag may kahit anong row ng `registrationPayments` ang registration, para hindi kailanman mabura ang ledger; sa halip, kinakansela ito ng staff. Kung hindi, `deleteCascade()` at promosyon sa waitlist.

## Lifecycle ng waitlist

Kapag walang puwang para sa buong party at naka-on ang flag na `waitlistEnabled` ng event, sine-save ng `register` ang party bilang `waitlisted` (nilalampasan ang capacity checks) at nagpapadala ng normal na email ng kumpirmasyon na minarkahang waitlist spot. Nangyayari ang pag-promote sa `cancel`, `delete`, sa edit na nag-aalis ng tao, at sa staff na `promote` endpoint; lahat ay dumadaloy sa `RegistrationRepo.promoteFromWaitlist`, na pumipili ng registration na pinakamatagal naghintay at kasya, at binabago ito nang atomic. Nagpapatuloy ang pag-promote sa mga cancel, delete, at edit na nag-aalis ng tao hanggang sa kasing dami ng pumasok ang kasing dami ng umalis.

```sql
UPDATE registrations SET status='pending', waitlistNotifiedDate=NOW()
  WHERE id=? AND status='waitlisted'
    AND (…people on active registrations, plus this one…) <= ?
```

Pinipigilan ng guard na `status='waitlisted'` ang sabay-sabay na pag-promote na mag-doble-promote ng isang row, at pinipigilan ng subquery ng capacity na lumampas sa dapat ibenta ang pag-promote. Napupunta sa `pending` -- hindi `confirmed` -- ang mga na-promote na row dahil maaaring may utang pa na balanse; sinasabi ng `RegistrationHelper.sendWaitlistAvailabilityEmail` sa registrant na nagbukas ang puwesto nila at, kapag `totalAmount − amountPaid > 0`, nagli-link sa pahina ng B1 ng simbahan na `/mobile/registrations` (My Registrations), na binuo mula sa `B1AppRoot` at sa subdomain ng simbahan. Kapag nagbayad sila (o walang babayaran), kinukumpirma sila.

:::info
Hindi kusang nag-a-auto-promote ang pagtaas ng capacity -- ginagamit ng staff ang aksyong Promote ng roster pagkatapos itaas ang capacity. Awtomatikong nagpo-promote ang mga pagkansela at pagbura.
:::

## Mga client surface

- **Wizard ng B1App** -- iisang hook, `B1App/src/components/registration/useEventRegistration.ts`, ang nagpapatakbo sa website component (`components/registration/EventRegister.tsx`) at sa mobile portal screen (`app/[sdSlug]/mobile/components/screens/EventRegisterPage.tsx`) sa pamamagitan ng mga hakbang na `info → members → selections → questions → payment → confirm` (ang mga gitnang hakbang ay lumilitaw lang kapag may selection ang event, nakakabit na form, o nonzero na kabuuan). Para sa naka-log in na user, tinatawag ng hook ang `GET /event/:eventId/household` at minamarkahan ang mga miyembro ng household na nakarehistro na (hindi sila mapipili, at hihinto ang info step kapag ang user mismo ay nakarehistro na). Ang pagpili ng miyembro ng household ay awtomatikong pumipili ng unang type na tumutugma sa saklaw ng `minAgeYears`/`maxAgeYears` ayon sa kanyang birthdate; ang mga type na walang saklaw ay hindi kailanman awtomatikong napipili. Ang mga hakbang ng info/members ay nagpapakita ng mga picker kada uri ng dadalo na may live na natitirang capacity at mga estadong sold-out. Kinukuwenta rin ng hook ang `dueNow` gamit ang parehong patakaran ng deposito gaya ng server. Ang payment (`RegistrationPaymentForm.tsx`) ay nagpapakita ng order summary, **Due today** / **Balance due later** kapag mas mababa ang `dueNow` sa kabuuan, pagpasok ng discount code, at -- para sa mga naka-log in na miyembro -- mga naka-save na paraan ng pagbabayad sa pamamagitan ng apphelper provider registry, habang nagto-tokenize ng bagong card ang mga guest; sinisingil ang card ng `dueNow`. Kapag naka-on ang `allowPayLater` ng event, nagsusumite ang button na **Register and Pay Later** na may `payLater: true`. Ang screen ng **Registrations** sa mobile (`screens/RegistrationsPage.tsx`) ay ang My Registrations: status, balanseng dapat bayaran, Complete payment (`POST /:id/pay`), Edit (`PUT /:id` -- contact, mga uri ng miyembro, dami ng selection), **Answer questions** (lumalabas kapag may `formId` ang event at walang `formSubmissionId` ang registration; sine-save ang submission at pagkatapos ay ili-link ito sa pamamagitan ng `PUT` na may dalang `formSubmissionId` lamang), at Cancel (nakatago kapag naka-off ang `allowSelfCancel` ng event).
- **Settings ng B1Admin** -- `B1Admin/src/registrations/components/RegistrationSettingsEdit.tsx` ang may hawak ng mga switch sa antas ng event (Enable Waitlist, `allowSelfCancel`, `allowPayLater`) at ng Confirmation Message, kasama ang mga accordion para sa Attendee Types (may Deposit at Min/Max age), Selections, at Discount Codes (`RegistrationTypesEdit.tsx` / `RegistrationSelectionsEdit.tsx` / `RegistrationCouponsEdit.tsx`), lahat ay CRUD laban sa mga route na `/types`, `/selections`, `/coupons`. Kinokopya ng `CopyRegistrationSetupDialog.tsx` ang capacity, flag ng waitlist, tag, at form ng ibang event na maaaring i-register sa event na ito, at nagpo-post ng mga type, selection, at coupon nito bilang mga bagong row, nilalaktawan ang anumang pangalan (o code) na umiiral na rito; buong nasa client side ito at tumatakbo sa ibabaw ng mga umiiral na route.
- **Roster ng B1Admin** -- `B1Admin/src/registrations/RegistrationDetailsPage.tsx`: column ng Type kada dadalo, column na Paid/Total na may chip ng balanse, mga chip ng bilang kada uri, client-side na filter chip (status, type, balance due, unanswered), mga row action na Cancel / Restore / Delete / Promote, **Send Balance Reminder**, at CSV export ng mga na-filter na row na kasama ang mga uri ng dadalo, selection, paid/total/balance, at mga sagot sa tanong. Ipinapakita ng `RegistrationDetailDialog.tsx` ang ledger mula sa `GET /:id`, nag-e-edit ng mga miyembro at dami ng selection sa pamamagitan ng `PUT /:id`, at nagbubukas ng `RegistrationPaymentDialog.tsx` para sa **Record Payment**, **Record Refund**, at per-charge na **Refund** (gateway), na nakabantay sa client side sa `Registrations Edit` para tumugma sa server. Hinahati ng `RegistrationsPage.tsx` ang listahan ng event sa Upcoming at Past sa client side (nananatiling upcoming ang recurring na event habang may mas huling petsa ang RRULE nito).

Ang mga cross-module na lookup (pag-resolve o paggawa ng guest na tao, pag-load ng simbahan para sa mga email) ay dumadaan sa `getMembershipModuleGateway()` -- hindi kailanman direktang binabasa ng content module ang mga table ng membership.

## Mga Kaugnay na Pahina

- [Giving](./giving.md) -- ang gateway abstraction, provider registry, at modelo ng tokenization na muling ginagamit ng feature na ito
- [Content Endpoints](../api/endpoints/content.md) -- ang REST surface ng content module
- [Webhooks](../api/webhooks.md) -- ang mga event na `registration.created` at `registration.cancelled`
- [Module Structure](../api/module-structure.md) -- kung paano inaayos ang content module sa panig ng server
