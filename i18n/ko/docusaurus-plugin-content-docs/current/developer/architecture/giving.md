---
title: "헌금 아키텍처"
description: "ChurchApps 헌금 개발자 가이드: B1 Admin과 B1.church가 Stripe, PayPal, Kingdom Funding, Paystack, 또는 PawaPay 게이트웨이를 통해 헌금을 처리하는 방식을 설명합니다."
---

# 헌금 아키텍처

<div class="article-intro">

ChurchApps는 게이트웨이 연동 모델로 헌금을 처리합니다. 교회가 자체 Stripe(또는 PayPal, Kingdom Funding, Paystack, 또는 PawaPay) 계정을 보유하며, B1은 플랫폼 결제 처리자로서 자금의 흐름에 개입하지 않습니다. 카드 정보는 브라우저에서 토큰화되며 ChurchApps 서버에 전달되지 않습니다. 이 페이지는 전체 스택을 설명합니다. `@churchapps/apphelper`의 클라이언트 측 결제 제공자 레지스트리, GivingApi 게이트웨이 추상화, 헌금 데이터 모델, 그리고 게이트웨이 웹훅이 데이터베이스에 어떻게 다시 반영되어 대조되는지를 다룹니다.

</div>

## 개요

```
┌─────────────────────────────┐                   ┌───────────────────────────────────────┐
│  B1App / B1Admin (브라우저)  │                   │  결제 게이트웨이                       │
│                             │                   │  (Stripe / PayPal / KF / Paystack)  │
│  @churchapps/apphelper      │                   │                                       │
│  ┌───────────────────────┐  │ 카드 입력          │  Stripe Elements · KF 토큰화기 ·       │
│  │ 결제 제공자            │──┼──────────────────▶│  PayPal Hosted Fields                 │
│  │ 레지스트리             │  │◀── 토큰 / nonce ──│  (카드는 B1 서버에 도달하지 않음)        │
│  │ getPaymentProvider()  │  │                   └──────────▲────────────────┬───────────┘
│  │ Stripe · PayPal · KF  │  │                              │                │
│  └──────────┬────────────┘  │                              │                │
└─────────────┼───────────────┘                              │                │
              │  POST /giving/donate/charge | /subscribe     │                │
              │  { token, amount, funds, person }            │                │
              ▼                            charge / subscribe│                │ 서명된 웹훅
┌─────────────────────────────────────────────┐ (비밀 키)      │                │ 이벤트
│  GivingApi — /giving 모듈                   │──────────────┘                │
│  DonateController → GatewayService          │                               │
│  → GatewayFactory → IGatewayProvider        │◀──────────────────────────────┘
│  donations · funds · subscriptions · …      │  POST /giving/donate/webhook/:provider
└─────────────────────┬───────────────────────┘
                      │  donations + fundDonations 저장 -- eventLogs / transactionId로 중복 제거
                      ▼
        SQLite (giving tables, church file)
```

스택 전체에 세 가지 원칙이 적용됩니다.

1. **카드는 게이트웨이가 보관합니다.** 모든 제공자의 입력 위젯은 브라우저에서 토큰화하며, API는 토큰, nonce, 주문 ID만 받습니다.
2. **하나의 추상화, 여러 제공자.** 브라우저는 레지스트리에서 `PaymentProvider`를 찾고, 서버는 팩토리에서 `IGatewayProvider`를 찾습니다. 두 곳 모두 게이트웨이 레코드에 저장된 같은 정규화된 제공자 이름을 기준으로 합니다.
3. **정산의 기준은 웹훅입니다.** 결제 응답은 낙관적으로 기록되지만, 완료된 헌금을 확정(또는 생성)하는 것은 게이트웨이의 서명된 웹훅이며, 양쪽 모두 멱등성 보호가 있습니다.

## 클라이언트 측: 결제 제공자 레지스트리 (`@churchapps/apphelper`)

레지스트리는 `Packages/apphelper/src/donations/providers/`에 있으며, 각 제공자의 위젯과 도우미는 자체 하위 폴더(`providers/stripe/`, `providers/paypal/`, `providers/kingdomfunding/`, `providers/paystack/`, `providers/pawapay/`)에 있습니다. `providers/` 바깥의 어떤 코드도 제공자 이름으로 분기하지 않습니다. `PaymentProvider`(`providers/types.ts` 참고)는 호스트 앱이 게이트웨이 하나에 필요한 모든 것을 묶은 것입니다. 관리자 레이블, 지원 통화, 수수료 필드, 기본 수수료율, 대시보드/가입 URL을 담은 `descriptor`, `capabilities` 플래그 집합(저장된 카드, ACH, 정기 결제, 인라인 새 카드 입력, 토큰화 시 암묵적 저장), 교인 입력용 React 위젯(`MemberWrapper`/`MemberEntry`), 손님 헌금(`GuestForm`), 저장된 결제 수단 편집(`MethodEditForm`), 양식 질문 결제(`FormPayment`), 그리고 `buildChargeRequest(ctx, token)`입니다. `buildChargeRequest`는 제공자마다 결제 요청 본문의 모양이 달라지는 유일한 지점입니다. 각 제공자의 `MemberWrapper`는 게이트웨이 레코드의 공개 키로 자체 SDK를 불러오므로, 호스트 앱은 게이트웨이 SDK를 직접 가져오지 않습니다(B1App과 B1Admin에는 `@stripe/*` 의존성이 없습니다). `pickDefaultGateway(gateways, capability?)`는 어떤 화면이 교회의 게이트웨이 중 무엇을 사용할지 한곳에서 정합니다.

`providers/registry.ts`에는 기본 제공 제공자가 들어 있습니다. 이 제공자들은 모듈의 부수 효과로 등록되지 않고 **값으로 직접 참조**되므로, 번들러의 트리 셰이킹으로 등록이 빠질 수 없습니다.

```typescript
for (const p of [StripeProvider, KingdomFundingProvider, PayPalProvider, PaystackProvider, PawaPayProvider]) builtins.set(p.key, p);
```

| 함수 | 목적 |
|----------|---------|
| `getPaymentProvider(name)` | 정규화된 이름으로 찾기. 잘못 설정된 제공자 때문에 헌금 양식이 완전히 중단되지 않도록 Stripe로 대체 |
| `registerPaymentProvider(p)` | 실행 중에 추가 제공자 등록(호스트 앱의 사용자 지정 게이트웨이용) |
| `listPaymentProviders()` | 기본 제공 + 사용자 지정 제공자 열거. 관리자 게이트웨이 드롭다운을 만드는 데 사용 |
| `hasPaymentProvider(name)` | 포함 여부 확인 |

**기본 제공 클라이언트 제공자: Stripe, PayPal, Kingdom Funding, Paystack, PawaPay.** B1App과 B1Admin은 레지스트리를 *읽기만* 합니다(`getPaymentProvider`, `listPaymentProviders`). 어느 쪽도 `registerPaymentProvider`를 호출하지 않으며, 등록은 apphelper 안에 머무릅니다.

각 제공자는 토큰화 방식이 다르지만, 모두 카드를 B1 밖에 둡니다.

| 제공자 | 입력 위젯 | API에 반환되는 토큰 |
|----------|--------------|-----------------------|
| Stripe | Stripe `Elements` `CardElement` → `stripe.createPaymentMethod(...)`. 손님 양식에는 `ExpressCheckoutElement`(Apple Pay / Google Pay, 일회성 헌금)도 마운트되며, 그 `onConfirm`은 같은 `pm_…` ID로 해석됨 | 결제 수단 ID(`pm_…`). 은행 계좌는 `/paymentmethods/ach-setup-intent`를 통해 설정 -- USD 게이트웨이는 Financial Connections `us_bank_account`, CAD 게이트웨이는 캐나다 PAD `acss_debit`(호스팅된 위임 모달, 위임장 `default_for`는 인보이스/구독, 일회성 결제는 위임장 ID를 전달) |
| Kingdom Funding | 게이트웨이 공개 키로 식별되는 호스팅 토큰화 양식 | 일회용 nonce |
| PayPal | PayPal Hosted Fields(카드, 정기 결제)와 Venmo 결제를 포함한 PayPal Smart Buttons(일회성). 둘은 하나의 SDK 로드를 공유하며, 서버 주문은 `/donate/client-token` + `/donate/create-order`로 만들어짐 | 캡처된 주문 ID |
| Paystack | Paystack Inline 팝업(`js.paystack.co/v2/inline.js`). 팝업 자체가 결제를 처리함(카드, 모바일 머니, 계좌 이체, USSD) | 결제 완료된 거래 참조. 저장된 수단은 Paystack `AUTH_…` 승인 코드 |
| PawaPay | `MobileMoneyEntry`(네트워크 + 휴대폰 번호). `tokenize()`는 결제를 시작하고, 헌금자가 휴대폰에서 승인할 때까지 폴링한 뒤에만 완료됩니다 | PawaPay 입금 ID, 이미 결제됨(`type: "mobile"`) |

Stripe의 `finalizeResult`는 헌금이 완료된 것으로 간주되기 전에 브라우저에서 3-D Secure / SCA를 실행합니다(`providers/stripe/stripe3DS.ts` → `stripe.confirmCardPayment`). 공유 양식은 그 내용을 알지 못한 채 `provider.finalizeResult(result)`만 호출합니다.

## 서버 측: 게이트웨이 추상화 (GivingApi)

`/giving` 모듈(`Api/src/modules/giving`)이 REST 인터페이스를 제공하며, 게이트웨이 연결 코드는 `Api/src/shared/helpers`에 있습니다. `DonateController`는 게이트웨이 SDK와 직접 통신하지 않습니다. `GatewayService`를 거치며, `GatewayService`는 `GatewayFactory`에서 알맞은 `IGatewayProvider`를 찾고 복호화된 `GatewayConfig`를 넘겨줍니다.

```
DonateController ─▶ GatewayService ─▶ GatewayFactory.getProvider(name) ─▶ IGatewayProvider
                        │ getGatewayConfig()가 privateKey / webhookKey를 복호화
                        ▼
             StripeGatewayProvider · PayPalGatewayProvider · KingdomFundingGatewayProvider · PaystackGatewayProvider · …
```

`IGatewayProvider`(`shared/helpers/gateways/IGatewayProvider.ts`)는 모든 게이트웨이가 구현하는 계약입니다. 웹훅 수명 주기(`createWebhookEndpoint`, `verifyWebhookSignature`, `classifyWebhookEvent`), 결제(`prepareCharge`, `processCharge`, `prepareSubscription`, `createSubscription`, `finalizeSubscription`, `cancelSubscription`), 수수료(`calculateFees`), 저장된 결제 수단 처리(`listNormalizedPaymentMethods`, `buildAttachOptions`, `buildLocalMethodRecord`, `deletePaymentMethod`, `verifyMethodOwnership`, `ownsPaymentMethodId`), 그리고 선택 기능(고객, 주문, SetupIntent, 이벤트 재생, 실패한 구독 인보이스를 위한 `retryFailedPayment`, Apple Pay 도메인 인증을 위한 `registerPaymentMethodDomain`)을 정의합니다. 선택적 훅을 구현하지 않은 제공자는 해당 작업이 지원되지 않는 것으로 보고되며, UI는 해당 컨트롤을 숨깁니다. 각 제공자 클래스는 자체 `capabilities` 매트릭스(지원 통화, ACH, 환불, 구독 요건, 거래 한도)를 선언하고, `GatewayService.getProviderCapabilities(provider)`는 이를 읽기만 합니다. 또 `logsDonationsImmediately` 같은 플래그가 컨트롤러 동작을 결정하므로, 컨트롤러 안에 제공자 이름 조건문이 필요 없습니다.

**`GatewayFactory`에 등록된 서버 제공자:**

| 제공자 | 사용 가능 여부 |
|----------|-------------|
| Stripe | 항상 사용 |
| PayPal | 항상 사용 |
| Kingdom Funding | 항상 사용 |
| Paystack | 항상 사용(나이지리아, 가나, 남아프리카, 케냐, 코트디부아르 가맹점. 통화 NGN/GHS/ZAR/KES/XOF/USD) |
| PawaPay | 항상 켜져 있음(모바일 머니; 통화는 ZMW/UGX/TZS/RWF/KES/GHS/NGN/MWK/MZN/XOF/XAF/CDF/ETB/LSL/SLE/USD이며, 교회의 PawaPay 계정에서 활성화된 통화로 제한됨) |
| Square | `ENABLE_SQUARE` 환경 플래그로 선택 활성화 |
| ePayMints | `ENABLE_EPAYMINTS` 환경 플래그로 선택 활성화 |

Paystack은 GivingApi가 관여하기 전에 돈이 먼저 움직인다는 점에서 다른 제공자와 다릅니다. 팝업이 헌금자에게 결제하고, `processCharge`는 `GET /transaction/verify/:reference`이며, 결제된 금액과 통화가 기록할 헌금과 일치해야 합니다(이미 등록된 참조는 절대 두 번 기록되지 않습니다). 정기 헌금 일정의 첫 헌금은 `finalizeSubscription`에서 기록됩니다(verify → `POST /plan` → `start_date`를 한 주기 뒤로 설정한 `POST /subscription`). 웹훅은 비밀 키 자체로 서명되며(`x-paystack-signature`, 원본 본문에 대한 HMAC-SHA512), Paystack에는 웹훅 관리 API가 없으므로, 관리자 화면은 교회가 자체 대시보드에 붙여 넣을 URL을 보여 줍니다. 갱신 `charge.success` 이벤트에는 펀드 분할 정보가 없으므로, 제공자가 헌금자의 로컬 `subscriptions`/`subscriptionFunds` 행에서 이를 복원합니다. 카드 승인만 `reusable`이며, 모바일 머니 헌금은 일회성이므로 `createSubscription`이 이를 거부합니다. 데모 데이터는 Paystack 테스트 모드 GHS 게이트웨이를 가진 두 번째 교회(Accra Community Church, `CHU00000002`)를 시드하므로, Paystack Playwright 테스트 모음이 Grace의 Stripe 테스트 옆에서 실행됩니다.

PawaPay는 팝업 없이 결제 전에도 돈을 받습니다:

1. `GET /giving/donate/mobile-money/networks/:churchId`는 교회 계정에서 해당 통화에 대해 활성화된 네트워크를 한도, 소수점 자릿수, 승인 유형(PIN 입력, 일회용 코드 또는 리디렉션)과 함께 나열합니다.
2. `POST /giving/donate/mobile-money/start`는 PawaPay에 돈을 요청하기 **전에** 헌금(자금, 사람, 메모, 목적)을 `eventLogs`에 `mobile:<depositId>`로 저장하므로, 헌금자가 페이지를 닫더라도 콜백이 자금 분배와 함께 헌금을 기록할 수 있습니다. 입금 ID는 브라우저가 고르므로, 재시도가 두 번째 결제를 시작할 수는 없습니다.
3. `GET /giving/donate/mobile-money/status/:churchId/:id`는 `pending`, `complete` 또는 `failed`를 반환합니다. 승인이 첫 번째 통과 값보다 오래 걸릴 수 있으므로, 완료 시 새 captcha 통과 값을 반환합니다.
4. 입금 ID와 함께 `POST /giving/donate/charge`는 PawaPay에서 결제를 조회하고, 금액, 통화, 목적을 확인하며, 콜백이 이미 기록하지 않았다면 헌금을 기록합니다.

PawaPay 콜백의 본문은 힌트일 뿐입니다. `verifyWebhookSignature`는 교회 고유 토큰으로 결제를 조회하며, 메타데이터가 그 교회를 가리키지 않으면 무시합니다. 토큰은 게이트웨이를 저장할 때(`validateCredentials`) 확인되며, `gateways.environment`(`sandbox` 또는 라이브의 경우 그 밖의 값)가 PawaPay 호스트를 선택합니다. 로컬 테스트에서는 `PAWAPAY_API_URL`이 Api를 대역(스탠드인) 서버로 향하게 합니다. 정기 결제는 지원되지 않습니다.

`ENABLE_CUSTOM_GATEWAY_PROVIDERS`가 설정되면 사용자 지정 제공자를 실행 중에 등록할 수 있으며, `AbstractExperimentalGatewayProvider`가 그 기본 클래스입니다. 제공자 이름은 대소문자를 구분하지 않고 일치합니다.

### 게이트웨이 설정과 비밀 값

관리자는 `POST /giving/gateways`(`GatewayController`)로 게이트웨이 자격 증명을 저장합니다. 저장할 때 컨트롤러는 개인 키와 웹훅 키를 `EncryptionHelper`로 암호화한 뒤 저장합니다. 그리고 localhost가 아닌 호스트에서는 교회의 기존 웹훅을 삭제하고, `/giving/donate/webhook/{provider}?churchId=…`를 가리키는 새 웹훅을 만듭니다. 교회는 제공자마다 한 행만 가지며, 게이트웨이를 저장하면 같은 제공자의 기존 행만 교체됩니다. 공개 읽기(`GET /giving/gateways/churchId/:churchId`, `/configured/:churchId`)는 공개 키만 반환합니다.

## 데이터 모델

giving 스키마(`Api/src/modules/giving/db/DatabaseTypes.ts`, 모델은 `models/`에 있음)는 각 교회의 SQLite 파일에 저장되며 Kysely로 접근합니다([데이터베이스](../api/database.md) 참조):

| 테이블 | 역할 |
|-------|------|
| `gateways` | 교회별 제공자 설정: `provider`, `publicKey`, 암호화된 `privateKey`/`webhookKey`, `productId`, `payFees`, `currency`, `settings`, `environment` |
| `funds` | 헌금 지정 항목(`name`, `description`, `taxDeductible`, `productId`). `description`은 선택 사항인 일반 텍스트입니다(NULL 허용 `VARCHAR(500)`, 저장 시 공백을 제거하고 빈 값은 NULL로 저장). 익명 `/giving/funds/churchId/:churchId` 목록을 포함한 모든 기금 엔드포인트가 반환하며, apphelper의 `FundDonation`이 손님 및 회원 양식에서 선택된 기금 아래에 표시합니다 |
| `donationBatches` | 입력 및 보고를 위한 묶음(`name`, `batchDate`, `status` `open`/`closed`, `closedDate`, `closedBy`) |
| `donations` | 헌금 1건: `batchId`, `personId`, `donationDate`, `amount`, `currency`, `method`, `status`(`pending`/`complete`/`failed`/`refunded`. 명세서, 합계, 대시보드, 헌금 보고서는 `complete` 또는 null만 집계), `transactionId` |
| `fundDonations` | 헌금을 하나 이상의 펀드에 배분(`donationId`, `fundId`, `amount`) |
| `subscriptions` | 정기 헌금. `id`는 게이트웨이의 구독 ID이며 `personId`, `customerId`, `gatewayId`와 연결됨 |
| `subscriptionFunds` | 정기 헌금의 펀드 분할 |
| `customers` | `provider`별로 `personId`를 게이트웨이 고객 ID와 연결 |
| `gatewayPaymentMethods` | 저장된 카드/은행 계좌: `customerId`, `externalId`, `methodType`, `displayName`, `metadata` |
| `eventLogs` | 웹훅/이벤트 감사 기록과 중복 제거 키(`provider`, `providerId`, `eventType`, `status`, `resolved`) |
| `campaigns` / `pledges` | 펀드에 연결된 약정 캠페인과 각 사람의 약정 금액 |

헌금은 `fundDonations`를 통해 여러 펀드에 나뉩니다. 헌금 행에는 총액이 있고, 각 `fundDonation`에는 그중 일부가 담깁니다. `donations.currency`와 `gateways.currency`는 ISO 통화 코드를 담습니다. 각 제공자는 `supportedCurrencies`를 광고하며, 금액은 `CurrencyHelper.formatCurrencyWithLocale`로 형식화됩니다.

## 전체 흐름

### 교인의 일회성 및 정기 헌금 (B1App)

로그인한 교인의 헌금 화면(`B1App/src/app/[sdSlug]/mobile/components/screens/DonatePage.tsx`)은 apphelper 컴포넌트 세 개를 조합합니다. `MultiGatewayDonationForm`, `PaymentMethods`, `RecurringDonations`입니다. B1App은 주변 데이터를 불러옵니다. `GET /donations/my`, `/gateways`, `/paymentmethods/personid/:id`, `/customers/:id/subscriptions`가 그것이며, 게이트웨이 목록을 그대로 넘겨 줍니다. 결정된 제공자는 게이트웨이의 공개 키로 자체 SDK를 불러옵니다. 실제 결제는 apphelper 안에서 일어납니다. 결정된 제공자가 (새 또는 저장된) 결제 수단을 토큰화한 뒤, 일회성 헌금이면 `/giving/donate/charge`로, 정기 헌금이면 `/giving/donate/subscribe`로 보냅니다. 두 엔드포인트 모두 로그인한 헌금자를 자신의 `personId`로 귀속시키며(다른 사람으로 귀속하려면 `donations.edit` 권한이 있어야 함), 합계가 결제 금액을 넘는 펀드 분할은 거부합니다. 정기 헌금은 `subscriptions` 행과 `subscriptionFunds`를 만들고, 일정을 게이트웨이(Stripe Subscriptions, PayPal Billing Plans, 또는 KF 정기 일정)에 넘깁니다.

로그인한 교인이 공개 헌금 링크를 열면 `/donate`에서 `/mobile/donate`로 리디렉션됩니다. `B1App/src/app/[sdSlug]/mobile/helpers/memberDonateUrl.ts`는 그 리디렉션에서 링크의 `fundId`, `amount`, `recurring` 매개변수를 유지하고 `view=give`를 추가하므로, `MultiGatewayDonationForm`이 링크의 선택 사항을 적용한 상태로 열립니다.

저장된 결제 수단을 삭제하는 요청(`DELETE /giving/paymentmethods/:id/:customerid`)은, 그 고객의 활성 정기 헌금 중 하나가 그 결제 수단으로 청구되고 있으면 **409** `{ error, code: "payment_method_in_use" }`로 거절됩니다. 이 규칙은 관리자에게도 적용됩니다. `GatewayService.activeSubscriptionIdsUsingMethod`는 제공자 자체의 `activeSubscriptionIdsUsingMethod` 훅이 있으면 그것을 사용합니다(Stripe는 구독의 `default_payment_method` / `default_source`를, 없으면 고객의 인보이스 기본값을 맞추며, active, trialing, past_due, unpaid, paused 구독을 모두 확인합니다). 훅이 없으면 `listNormalizedSubscriptions`를 걸러냅니다(Kingdom Funding, Paystack). 고객별로 헌금을 조회할 수 없는 제공자(PayPal, Square)나 조회 중 예외가 발생하면 `null`을 반환하며, 삭제는 이전처럼 진행됩니다. 클라이언트에서는 apphelper의 `PaymentMethods`가 `DonationHelper.parseApiError`로 오류를 읽고 `donation.paymentMethods.inUse` 레이블을 표시합니다.

### 손님 / 익명 헌금

공개 헌금 페이지(`B1App/src/app/[sdSlug]/(public)/[pageSlug]/components/DonatePage.tsx`)와 "지금 헌금하기" 패널은 `@churchapps/apphelper/website`의 `NonAuthDonationWrapper`를 렌더링합니다. 이 래퍼는 reCAPTCHA와 게이트웨이 Elements 컨텍스트를 제공자의 `GuestForm` 주변에 주입합니다. 손님은 로그인, 저장된 결제 수단, 이력이 없습니다. 서버에서는 `DonationRequestGuard.isGuest`도 어떤 교회에도 속하지 않는 로그인을 손님으로 취급합니다. 흐름은 `GET /giving/funds/churchId/:id`와 `GET /giving/donate/gateways/:churchId`(공개 키만)를 가져오고, `POST /giving/donate/captcha-verify`로 방문자를 확인하고, 브라우저에서 토큰화한 뒤 `/giving/donate/charge`(또는 `/subscribe`)로 보냅니다. 확인 호출은 10분짜리 HMAC 서명 `captchaPass`(`Api/src/modules/giving/helpers/CaptchaPass.ts`)를 반환하며, 양식은 손님의 모든 금전 호출에 이것을 함께 보냅니다. `CAPTCHA_ENFORCE=true`이면 Api는 해당 교회에 대해 유효한 통과 값이 없는 손님의 `create-order`, `charge`, `subscribe`, `addcard`, `ach-setup-intent-anon` 호출을 거부합니다. 손님의 유료 행사 등록(`POST /content/registrations/register`)도 결제 직전에 같은 통과 값을 확인합니다([행사 등록](./registrations.md#payment-flow) 참고). 손님의 ACH는 익명 `POST /giving/paymentmethods/ach-setup-intent-anon`을 사용하며, 이는 즉시 확인(Financial Connections)만 허용합니다. 소액 입금 확인은 며칠 뒤에 끝나는데, 그때는 손님이 이미 페이지를 떠났으므로 헌금을 완료할 수 없기 때문입니다. 양식은 확인되지 않은 SetupIntent로 결제하기를 거부하고, 헌금자에게 카드 또는 로그인한 상태의 은행 설정을 사용하도록 안내합니다.

같은 결제 호출에 여러 손님 양식 옵션이 함께 쓰입니다. 헌금 URL의 `?fundId=`와 `?amount=`는 펀드 분할을 미리 선택합니다(각 제공자의 손님 양식이 마운트될 때 읽으며, 일반 펀드 변경 처리기를 거쳐 합계와 수수료가 갱신됨). `?recurring=1`(`DonationHelper.isRecurringLink` / `isRecurringLinkValue`로 파싱)은 Stripe, PayPal, Paystack, Kingdom Funding 손님 양식과 회원용 `MultiGatewayDonationForm`을 정기 헌금으로 시작하게 합니다. 일회성/정기 선택이 제공되는 곳에서만 적용되며, 헌금자는 여전히 바꿀 수 있습니다. B1Admin의 `GivingLinkDialog`(`buildGivingLink`)는 기금의 링크(**Giving Link**) 또는 페이지 링크(**Giving Page Link**)용 URL을 만듭니다. `anonymous: true`이면 `DonateController.charge`가 클라이언트가 보낸 사람을 모두 버리고 `personId = null`로 헌금을 기록합니다. 손님 양식은 `/people/loadOrCreate`와 고객/보관소 단계를 건너뛰며, 즉시 기록하는 세 제공자는 게이트웨이 고객에서 사람을 찾지 않습니다. Apple Pay는 페이지의 도메인이 Stripe에 등록되어 있어야 하므로, Stripe 손님 양식은 세션당 한 번 공개되고 속도 제한이 있는 `POST /giving/donate/register-domain`에 요청합니다. 이 엔드포인트는 교회 소유의 도메인(`<subDomain>.b1.church`, 콘텐츠 모듈의 domains 테이블에 있는 행, 또는 로컬 호스트)만 받아들인 뒤 Stripe의 payment-method-domains API를 호출합니다.

### 관리자의 기록 입력과 Stripe 가져오기 (B1Admin)

B1Admin의 헌금 영역(`B1Admin/src/donations/`)은 재무 팀이 작업하는 곳입니다. 묶음 입력(`components/BulkDonationEntry.tsx`)은 `/giving/donations`와 `/giving/funddonations`에 전송하여 현금/수표/현물 헌금을 기록합니다. 이때 게이트웨이는 관여하지 않습니다. 교인 기록의 **Log a gift** 시트(`components/LogGiftDialog.tsx`)는 한 건의 헌금에 대해 같은 작업을 합니다. 먼저 `batchDate`가 헌금 날짜와 같은 묶음을 찾고, 없으면 그 날짜의 이름을 붙인 묶음을 만듭니다(`POST /giving/donationbatches`). 이후 단계가 실패하면 헌금이나 새로 만든 묶음을 다시 삭제합니다. 펀드, 묶음, 캠페인, 명세서는 각각 `/giving/*` CRUD 경로에 대응합니다. 헌금 명세서 페이지(`BatchGivingStatementsPage`, `PrintAllStatementsPage`)는 교회의 전체 이력이 Lambda 응답 크기 제한을 넘을 수 있으므로, `GET /donations?startDate=&endDate=`와 `GET /fundDonations?startDate=&endDate=`로 한 해의 기간만 요청합니다. 교인용 헌금 패널(`B1Admin/src/donationComponents/`)은 B1App과 같은 apphelper 컴포넌트를 재사용합니다.

보고 및 회계 전달은 게이트웨이 작업이 아니라 클라이언트 측 또는 보고서 실행기의 작업입니다. 묶음 페이지의 QuickBooks 내보내기는 묶음의 `donations` + `fundDonations`로 분개 CSV를 만듭니다(Undeposited Funds 차변, 펀드마다 대변 한 줄). 요약 페이지의 Lapsed Givers 보기는 `Api/reports/lapsedGivers.json`을 일반 보고서 실행기로 실행하며, `ReportOutput`이 사람 이름을 채웁니다. 국가별 영수증 형식(캐나다 / 호주 / 뉴질랜드)은 membership의 키/값 저장소에 있는 교회 설정이며, `GivingStatementDocument`가 렌더링하고 B1App 인쇄 페이지(`B1App/src/app/[sdSlug]/mobile/donate/print/page.tsx`)에도 복제되어 있습니다. B1Admin의 명세서 인쇄 페이지(`PrintDonationPage`, `PrintAllStatementsPage`)는 교회의 `logoLight` 설정을 전달합니다(`B1Admin/src/components/PrintChurchHeader.tsx`의 `usePrintLogo` 사용). 그래서 각 명세서 상단에 로고가 인쇄되며, 자동 인쇄 전에 이미지를 기다립니다.

교회 정보 설정(Settings > Giving)의 `StatementFormatSettingsEdit`가 저장하는 명세서 설정은 `/settings/public/:churchId`로 읽는 공개 행이며, 헌금 스키마와는 무관합니다.

| 설정 키 | 효과 |
|-------------|--------|
| `statementFormat` | 비워 두면 Standard, 법적 영수증 블록용으로는 `canada` / `australia` / `newZealand` |
| `statementRegistrationNumber`, `statementOrgAddress` | 국가별 형식은 법적 블록에 이를 인쇄합니다. Standard에서는 값이 있으면 조직 카드에 인쇄됩니다("Tax ID: …"이며, 조직 주소는 교회 프로필 주소를 대체합니다) |
| `statementDisclaimer` | 값이 있으면 기본 "재화나 용역 없음" 문장을 대체합니다. `{churchName}`은 교회 이름으로 바뀌고, 텍스트는 일반 텍스트로 렌더링됩니다(`white-space: pre-line`). `receiptShowsDisclaimer`가 false이면 영수증에서는 여전히 빠집니다 |
| `statementYearStartMonth` | 1–12, 비워 두면 1월. 명세서 연도는 시작하는 달력 연도로 이름이 붙습니다 |
| `memberGivingYears`, `givingNote` | 교인 열람 기간 제한과 명세서에 인쇄되는 메모 |

명세서 연도 계산은 `B1Admin/src/donations/statementPeriod.ts`에 있으며, `B1App/src/app/[sdSlug]/mobile/helpers/statementPeriod.ts`(`statementYearOf`, `statementRange`, `statementYearLabel`, `statementPeriodLabel`)에 같은 내용이 있습니다. 관리자 헌금 명세서 페이지, Print All, 한 명의 명세서, 사람 헌금 보기의 연도 알약, 그리고 B1App의 헌금 이력과 인쇄 페이지는 모두 `statementYearOf`로 헌금을 묶고, `statementRange(year, startMonth)`를 `startDate`/`endDate` 범위로 요청합니다. API는 이미 임의의 범위를 받습니다. `person.donorNumber`가 설정되어 있으면 두 앱의 명세서와 영수증에서 헌금자 블록과 함께 인쇄됩니다.

### 묶음 상태와 헌금 입력 권한

집계된 입금이 그대로 유지되도록 묶음을 닫을 수 있습니다. `POST /giving/donationbatches/:id/close`와 `/:id/reopen`(Donations.Edit 전용)만 `status`, `closedDate`, `closedBy`를 바꿀 수 있습니다(`DonationBatchRepo.setStatus`). 일반 묶음 저장은 이 값을 건드리지 않으므로, 묶음을 게시한다고 다시 열리지 않습니다. 쓰기 권한은 `Api/src/modules/giving/helpers/BatchAccessHelper.ts`에 모여 있습니다. Donations.Edit는 모든 것을 바꿀 수 있습니다. 범위가 더 좁은 Donations.Enter 권한(`GivingApi` / `Donations` / `Enter`, 역할 편집기에서는 "Enter Donations")은 묶음을 만들고, 헌금과 펀드 분할을 저장하거나 삭제할 수 있습니다. 단, 헌금의 현재 묶음과 대상 묶음이 모두 열려 있을 때만 가능하며, 게이트웨이 헌금(`transactionId`가 있는 헌금)에 대해서는 절대 불가능합니다. 차단된 쓰기는 `403 { error: "This batch is closed." }`를 반환합니다. 묶음 읽기는 Donations.ViewSummary 또는 Donations.Enter를 허용하므로, 집계하는 사람이 입력할 묶음을 고를 수 있습니다. Donations.Enter는 묶음이 열려 있을 때에만 읽을 수도 있습니다. Donations.ViewSummary, Donations.View, Donations.Edit가 없으면 묶음 목록에서 닫힌 묶음이 빠지고, 닫힌 묶음에 대한 `GET /donationbatches/:id`는 `404`입니다(`BatchAccessHelper.canSeeClosedBatches`). Donations.View가 없으면 집계하는 사람은 열린 묶음에 대해서만 `GET /donations?batchId=`, `GET /donations/:id`, `GET /funddonations?batchId=` / `?donationId=`를 불러올 수 있습니다(`canSeeBatchDonations`, `canSeeDonation`). 따라서 집계 팀 역할에는 Enter Donations 권한만 있으면 됩니다. 클라이언트에서는 `B1Admin/src/donations/batchAccess.ts`가 이 규칙(`canSeeBatches`, `canEnterDonations`, `canChangeBatch`, `canSeeClosedBatches`, `canOpenBatch`)을 그대로 반영하며, `Header` / `SecondaryMenuHelper`는 View Summary가 없어도 묶음을 볼 수 있는 사람에게 **Donations > Batches**를 보여 줍니다.

### 여러 통화가 섞인 합계 변환

여러 통화가 섞였을 수 있는 헌금을 하나의 합계로 돌려주는 모든 엔드포인트, 즉 헌금 요약 KPI(`GivingKpiCards`), 헌금 묶음 합계, 펀드 합계, B1App 헌금 화면의 연간/기간 합계는, 서로 다른 통화를 더하는 대신 서버에서 교회의 기본 통화로 변환합니다. `Api/src/shared/helpers/ExchangeRateHelper.ts`는 교회 통화를 기준으로 `api.frankfurter.dev`에서 환율을 가져오고, 프로세스 안에서 12시간 동안 캐시하며, `convertTotals(rows, churchCurrency, rates)`를 제공합니다. 행은 SQL에서 통화별로 미리 묶이므로(헌금마다 변환하는 것이 아니라 소수의 그룹만 생김), 각 그룹이 변환되어 합산됩니다. 결과에는 `isConverted` 플래그가 포함되며, 클라이언트는 이 플래그로 "현재 환율로 변환됨" 안내를 표시합니다. `GET /donations/exchange-rates`는 환율 표가 필요한 클라이언트(B1App 헌금 화면)에 이것을 노출합니다. 환율 자체는 요청에서 받지 않고 서버에서만 가져오므로, 클라이언트가 보고되는 합계에 영향을 줄 수 없습니다. 개별 헌금 기록과 과거/원래 통화 보고서는 절대 변환하지 않으며, 합계에만 변환을 적용합니다.

Stripe 가져오기(`B1Admin/src/donations/StripeImportPage.tsx`)는 B1 밖에서 이루어진 헌금을 뒤늦게 채워 넣습니다. `dryRun: true`로 미리 보기 위해 `POST /giving/donate/replay-stripe-events`를 호출한 다음, `dryRun: false`로 가져옵니다. 서버는 날짜 범위의 Stripe 이벤트를 나열하고, Stripe의 30일 이벤트 기록보다 오래되었으며 이미 성공한 일회성 charge를 추가합니다(2026년 2월 1일까지 거슬러 올라감. 더 오래된 헌금은 거래 ID 없이 저장되었기 때문). 이미 기록된 것은 건너뜁니다. 먼저 `eventLogs` 제공자 ID로, 그다음 거래 ID로, 마지막으로 `DonationRepo.findMatchingDonation`(금액 + 날짜 + 사람)으로 일치시키므로 다시 실행해도 이중으로 가져오지 않습니다. 구독의 `charge.succeeded` / `payment_intent.succeeded` 이벤트는 `invoice.paid`가 해당 헌금을 기록하므로 건너뜁니다. 최신 Stripe API 버전은 `PaymentIntent.invoice`를 제거하므로, 건너뛰기는 "Subscription …" 설명도 기준으로 삼습니다. 환불되거나 이의 제기된 결제도 가져오면 전체 금액이 기록되므로 건너뜁니다.

## 웹훅과 대조

정산된 결제와 구독 상태 변경은 `POST /giving/donate/webhook/:provider?churchId=…`(`DonateController.webhook`)로 도착합니다. 처리는 의도적으로 멱등성을 갖습니다.

1. **검증** -- `GatewayService.verifyWebhook`이 제공자의 서명 검사에 위임합니다. 서명이 실패하면 401을 반환합니다. 처리할 필요가 없는 이벤트는 200으로 바로 끝납니다.
2. **이벤트 중복 제거** — `EventLogRepo.loadByProviderId`는 `eventLogs`에 이미 기록된 웹훅을 건너뜁니다. 이벤트는 작업이 끝난 뒤 맨 마지막에 기록되므로, 중간에 실패한 전송은 건너뛰어지지 않고 제공업체가 재시도합니다. 그 사이에 기록되는 행은 결정적 ID를 사용하므로, 재시도로 헌금이 두 번 저장되지 않습니다.
3. **헌금 중복 제거** -- 무엇이든 만들기 전에, 페이로드가 담을 수 있는 모든 후보 ID에 대해 `DonationRepo.loadByTransactionId`를 확인합니다. 이것은 중복 전송, 여러 단계의 ACH 이벤트(대기 → 정산), 그리고 `/donate/charge`가 이미 낙관적으로 헌금을 기록한 경우를 모두 흡수합니다.
4. **적용** — 제공자의 `classifyWebhookEvent(eventType)`이 이벤트의 의미를 알려 줍니다(`donation` 대기/완료/환불, `cancel-subscription`, 또는 `ignore`). 완료된 결제는 `complete` 헌금을 만들며(또는 기존 `pending` 또는 `failed` 헌금을 승격함), ACH 계열 이벤트는 정산 전까지 `pending`이 됩니다. 실패한 구독 인보이스(Stripe `invoice.payment_failed`)는 인보이스 ID를 키로 하는 `failed` 헌금을 만들며, 취소 이벤트는 로컬 `subscriptions` 행을 삭제하고, 환불 이벤트는 일치하는 헌금을 업데이트합니다([환불](#refunds) 참고). Stripe의 경우 `charge.refunded`와 `charge.dispute.closed`는 모두 환불로 분류됩니다. `verifyWebhookSignature`는 분쟁 종료의 상태가 `lost`가 아니면 이를 버리며, 헌금은 웹훅의 교회 내에서 결제 의도(payment intent) 또는 분쟁의 `charge` id로 찾습니다(알 수 없는 charge는 아무 작업도 하지 않으며, 새 행은 절대 만들지 않음). `charge.dispute.closed`는 `StripeHelper.webhookEvents`에 있으므로, 그 이전에 만든 엔드포인트는 게이트웨이를 다시 저장하거나 `tools/manual/stripe-webhook-events.ts --apply`를 실행해야 합니다. 컨트롤러는 제공업체별 이벤트 이름을 직접 살펴보지 않습니다.

일회성 Stripe 카드 헌금은 먼저 도착하는 `charge.succeeded` 또는 `payment_intent.succeeded`에서 기록됩니다. 2026년 이전에 만든 웹훅 엔드포인트는 첫 번째 것만 받기 때문입니다. 둘 다 PaymentIntent ID로 저장하므로 `DonationRepo.saveOnce`는 헌금 하나만 유지합니다. 캡처되지 않은 charge와 구독 charge는 무시됩니다.

**헌금 없는 결제.** `MissingGiftHelper`는 성공했지만 기록되지 않은 결제를 감시합니다. `/donate/charge`는 일회성 결제의 헌금이 아직 들어오지 않았을 때 공유 디렉터리에 행을 추가하고, 헌금을 저장하면 그 행을 제거합니다. 야간 타이머는 2시간이 지나고도 남은 행의 목록(은행 헌금은 8일)을 교회 이름과 합계와 함께 지원 팀에 이메일로 보내며, 헌금자 이름은 포함하지 않습니다. 정기 헌금과 헌금자 은행 쪽의 다른 단계가 필요한 결제는 다루지 않습니다. 자체 호스팅 서버는 `SUPPORT_EMAIL`이 설정된 경우에만 이 작업을 수행합니다.

**설정 알림.** `GatewayAlertHelper`는 교회의 설정을 편집할 수 있는 모든 사람에게, 게이트웨이가 추가 또는 제거되거나 제공자, 키, 모드 또는 설정이 바뀔 때 이메일을 보냅니다. 수수료와 통화 변경은 해당되지 않으며, 키는 이메일에 절대 포함되지 않습니다.

### 환불 {#refunds}

환불은 B1 Admin에서 시작하거나 제공업체의 자체 대시보드에서 시작할 수 있습니다. 어느 쪽이든 `DonationRepo.applyRefund`가 제공업체가 보고한 내용에 맞춰 헌금을 조정합니다. 전액 환불은 `status`를 `refunded`로 설정하고, 부분 환불은 `amount`를 남은 금액으로 낮추고 음수 `fundDonations` 행을 추가하여, 각 기금이 자기 몫을 가지도록 합니다.

| 제공업체 | 이벤트 |
|----------|-------|
| Stripe | `charge.refunded`, 그리고 분쟁이 패소로 끝난 경우 `charge.dispute.closed` |
| PayPal | `PAYMENT.CAPTURE.REFUNDED`, `PAYMENT.CAPTURE.REVERSED` (이 이벤트가 추가되기 전에 저장된 게이트웨이는 구독하려면 다시 저장해야 함) |
| Paystack | `refund.processed` |
| PawaPay | 환불 콜백(`refund.completed`). `refundCharge`는 약 12초를 기다리며, 그 이후 `/donate/refund/:id`는 `{ success: true, pending: true, refundId }`로 응답하고, 콜백이 올 때까지 헌금은 `complete` 상태로 남습니다 |
| Kingdom Funding | 정산 전 취소(`transaction.void.success`, 판매자 포털에서 켜야 함)만 해당. 정산 후의 환불은 도착하지 않으며 직접 입력해야 함 |

등록 요금은 그렇게 태그되어 등록에 적립되며([등록](./registrations.md) 참고), 웹훅은 이를 헌금으로 기록하지 않습니다.

### 헌금 날짜 {#gift-dates}

온라인 헌금의 `donationDate`는 `ChurchDateHelper.toChurchDate`에 따라 교회 현지의 달력 날짜입니다. 우선순위는 교회 자체의 시간대, 그다음 첫 번째 캠퍼스의 시간대, 그다음 뉴욕입니다. 시간대가 설정되지 않은(또는 뉴욕 기본값만 있는) 아메리카 대륙 밖의 교회는 UTC 기준으로 날짜가 매겨지는데, 뉴욕 기준이면 오전 헌금이 전날로 기록되기 때문입니다.

Stripe의 경우 `charge.refunded`와 `charge.dispute.closed`는 모두 환불로 분류됩니다. `verifyWebhookSignature`는 상태가 `lost`가 아니면 분쟁 종료 이벤트를 버리며, 헌금은 결제 인텐트 또는 분쟁의 `charge` ID로 웹훅의 교회 안에서 맞춥니다. 알 수 없는 charge는 아무 작업도 하지 않으며 새 행을 만들지 않습니다. `charge.dispute.closed`는 `StripeHelper.webhookEvents`에 있으므로, 그 이전에 만든 엔드포인트는 게이트웨이를 다시 저장하거나 `tools/manual/stripe-webhook-events.ts --apply`를 실행해야 합니다.

### 실패한 정기 헌금과 재청구 독촉

`failed` 헌금은 복구 작업의 단위입니다. `GET /giving/donations/failed`는 이들을 `eventLogs`의 가장 최근 게이트웨이 실패 메시지와, 게이트웨이 기능에서 얻은 `canRetry` 플래그와 함께 나열합니다. `POST /giving/donate/retry/:donationId`는 제공자의 `retryFailedPayment`를 호출하고(Stripe는 미결 인보이스를 결제), 그 결과 웹훅이 일반 중복 제거 경로를 통해 행을 `complete`로 승격합니다. 재청구 독촉 이메일은 웹훅 핸들러가 0일째에 헌금자에게 보내고, 이후 3일과 7일째에는 자정 타이머(`lambda/timer-handler.ts`와 `RailwayCron.ts` 모두에 연결됨)의 `DunningHelper.run`이 보냅니다. 각 발송은 `eventLogs`에 `provider: "dunning"`, `providerId: "<donationId>:<day>"`로 기록되므로, 다시 실행해도 두 번 보내지 않습니다. Stripe가 포기하고 구독을 취소하면(`customer.subscription.deleted`와 `cancellation_details.reason: "payment_failed"`), `DunningHelper.notifyCanceled`가 헌금자에게 한 번 이메일을 보냅니다(`providerId: "<subscriptionId>:canceled"`). 헌금자나 관리자가 시작한 취소는 조용히 넘어갑니다. Stripe는 기존 엔드포인트에 이벤트를 추가하지 않습니다. `StripeHelper.webhookEvents`를 바꾼 뒤에는 게이트웨이를 다시 저장하거나, 운영 환경에 대해 `tools/manual/stripe-webhook-events.ts`를 실행하세요(기본은 드라이 런이며, `--apply`를 붙이면 기록합니다).

`logsDonationsImmediately`를 가진 제공자(PayPal, Kingdom Funding, Paystack, PawaPay)는 `/charge` 응답에서 결제를 기록합니다(정상 경로에서는 웹훅 왕복이 필요 없음). 반면 Stripe는 `payment_intent.succeeded` 또는 `charge.succeeded` / `invoice.paid`와 ACH `payment_intent.processing`에 의존합니다. 수수료 처리(`POST /giving/donate/fee`, `payFees` 게이트웨이 플래그, 각 제공자의 `calculateFees`)는 "수수료 부담" 총액 인상을 헌금자 쪽에서 계산합니다. B1은 플랫폼 수수료를 떼지 않으므로 애플리케이션 수수료는 절대 추가되지 않습니다. 요금 요청의 `type`이 요율 세트를 결정합니다. `type: "ach"`이면 `DonateController.calculateFee`가 `GatewayService.calculateFees`에 `paymentType: "bank"`를 전달하고, 그 외에는 `"card"`를 전달합니다. Stripe의 은행 경로는 `hardLimitACH`로 상한이 정해진 `flatRateACH`(백분율)를 사용하고, Kingdom Funding은 `flatRateKFACH` / `transFeeKFACH`를 사용합니다. 이 값이 설정되지 않았거나 비어 있으면 각각 `flatRateKF` / `transFeeKF`로 대체됩니다(`0`은 실제 값입니다). Stripe, Kingdom Funding, 회원용(`MultiGatewayDonationForm`) 양식은 은행 헌금에 `type: "ach"`를 보내며, Kingdom Funding 손님 양식은 헌금자가 Card / Bank를 전환할 때 수수료를 다시 요청합니다.

:::info
결제 경로와 웹훅 경로는 같은 `donations` / `fundDonations` 행을 씁니다. `transactionId`가 결합 키로서, 낙관적 결제 기록과 나중에 도착하는 웹훅이 하나의 헌금에 대해 두 개의 헌금을 만들지 않도록 막습니다.
:::

## 관련 문서

- [헌금 엔드포인트](../api/endpoints/giving.md) -- 헌금, 펀드, 묶음, 게이트웨이, 구독, 결제 수단, 웹훅의 전체 REST 인터페이스
- [AppHelper](../shared-libraries/app-helper.md) -- 결제 제공자 레지스트리와 헌금 컴포넌트를 제공하는 npm 패키지
- [모듈 구조](../api/module-structure.md) -- GivingApi 모듈이 서버 측에서 구성되는 방식
