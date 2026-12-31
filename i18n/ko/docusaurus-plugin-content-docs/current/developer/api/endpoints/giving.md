---
title: "헌금 엔드포인트"
description: "ChurchApps의 Giving API 엔드포인트 참조: 헌금, 묶음, 펀드, 캠페인 및 약정, 게이트웨이, 구독, 결제 수단을 다루며, 권한과 인증 규칙을 포함합니다."
---

# 헌금 엔드포인트

<div class="article-intro">

헌금 모듈은 헌금, 펀드, 약정 캠페인, 결제 처리, 구독, 그리고 관련 재무 작업을 관리합니다. 여러 결제 게이트웨이(Stripe, PayPal)를 지원하고, 일회성 및 정기 헌금을 처리하며, 헌금 묶음을 추적하고, 캠페인에 약정을 기록하며, 비동기 결제 이벤트를 위한 웹훅 처리를 제공합니다.

</div>

**기본 경로:** `/giving`

## 헌금

기본 경로: `/giving/donations`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | Donations.View or own personId | 모든 헌금 목록. `?batchId=` 또는 `?personId=`로 필터링. Donations.Enter만 있고 Donations.View가 없는 경우 `?batchId=`는 열린 묶음에만 쓸 수 있음(닫힌 묶음이나 다른 필터는 `401`). `?personId=`를 쓰면 비공제 펀드로 간 헌금은 (헌금 명세서와 마찬가지로) 제외됨. 다만 Donations.View 권한이 있는 호출자가 `&includeNonDeductible=1`을 추가하면 포함됨. B1Admin의 교인 기록이 이 방식을 씀. 대신 `?startDate=&endDate=`를 쓰면(Donations.View만 해당) 범위(양 끝 포함) 안의 날짜에 해당하는 헌금을 반환하며, 두 날짜 모두 `YYYY-MM-DD` 형식으로 필수이고 없으면 `400`. B1Admin의 헌금 명세서 페이지는 교회의 전체 이력 대신 이 방식으로 한 해의 기간을 요청함 |
| GET | `/:id` | JWT | Donations.View or Donations.Enter | ID로 헌금 가져오기. Donations.Enter만 있는 경우 헌금의 묶음이 열려 있어야 하며, 그렇지 않으면 `401` |
| GET | `/my` | JWT | — | 현재 사용자의 헌금 가져오기 |
| GET | `/my/summary?year=` | JWT | — | 현재 사용자의 연간 헌금 총액(기본값은 올해): `{ year, total, count, currency, isConverted }`. 합계는 교회 통화로 변환됨. 교인 홈 페이지의 헌금 미리 보기를 뒷받침 |
| GET | `/summary` | JWT | Donations.ViewSummary | 헌금 요약 가져오기. `?startDate=&endDate=&type=`로 필터링. 교인별 집계는 `type=person` 사용 |
| GET | `/kpis?startDate=&endDate=&fundId=` | JWT | Donations.ViewSummary | 날짜 범위의 대시보드 합계(생략하면 2000년부터 지금까지 전부), 선택적으로 한 펀드에 대해: `{ totalGiving, avgGift, donorCount, donationCount, currency, isConverted, amountsByCurrency }`. 상태가 `complete`이거나 설정되지 않은 헌금만 셈. 금액은 서버의 환율로 교회 통화로 변환됨 |
| GET | `/exchange-rates` | JWT | — | 교회 통화와 서버의 환율표: `{ base, rates, asOf }`. `base`는 첫 번째 게이트웨이의 통화이며, 없으면 교회의 `currency` 설정, 그것도 없으면 `usd`. 사용할 수 있는 환율이 없으면 `rates`는 비어 있음. 환율은 클라이언트에서 받지 않음 |
| GET | `/failed` | JWT | Donations.View | 상태가 `failed`인 헌금을 최신순으로 나열. 각 행에 `gatewayMessage`(그 헌금자의 게이트웨이 고객에 기록된 가장 최근 실패 메시지)와 `canRetry`(교회의 게이트웨이 중 하나가 재시도를 지원하면 true)가 추가됨. 하나를 다시 시도하려면 `POST /giving/donate/retry/:donationId` 사용 |
| POST | `/` | JWT | Donations.Edit or Donations.Enter | 헌금(묶음) 생성 또는 업데이트. Donations.Enter만 있는 경우 대상 묶음과(업데이트라면) 헌금의 현재 묶음이 모두 열려 있어야 하며, 게이트웨이 헌금(`transactionId`가 있는 헌금)은 변경할 수 없음. 그렇지 않으면 `403 { "error": "This batch is closed." }` |
| DELETE | `/:id` | JWT | Donations.Edit or Donations.Enter | 헌금 삭제. Donations.Enter만 있는 경우 헌금이 열린 묶음에 있어야 하며 게이트웨이 헌금이 아니어야 함. 그렇지 않으면 `403` |

### 예시: 묶음별 헌금 목록 가져오기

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

### 예시: 헌금 요약 가져오기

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

## 헌금 묶음 {#donation-batches}

기본 경로: `/giving/donationbatches`

묶음을 삭제하면 그 안의 모든 헌금도 함께 삭제됩니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/?startDate=` | JWT | Donations.ViewSummary or Donations.Enter | 모든 헌금 묶음 목록, 또는 `startDate`(`YYYY-MM-DD`, 아니면 `400`)를 주면 그 날짜 이후의 묶음만 나열. Donations.Enter만 있고 Donations.ViewSummary, Donations.View, Donations.Edit가 없으면 열린 묶음만 나열됨 |
| GET | `/:id` | JWT | Donations.ViewSummary or Donations.Enter | ID로 헌금 묶음 가져오기. 같은 규칙: Donations.Enter만 있으면 닫힌 묶음은 `404` |
| POST | `/` | JWT | Donations.Edit or Donations.Enter | 헌금 묶음 생성 또는 업데이트. Donations.Enter만 있는 경우 기존 묶음을 업데이트하려면 묶음이 열려 있어야 하며, 그렇지 않으면 `403 { "error": "This batch is closed." }`. 여기서 `status`는 무시되므로, 묶음을 저장해도 다시 열리지 않음 |
| POST | `/:id/close` | JWT | Donations.Edit | 묶음 닫기: `status`를 `closed`로, `closedDate`를 현재 시각으로, `closedBy`를 호출자의 사용자 ID로 설정. 묶음을 반환 |
| POST | `/:id/reopen` | JWT | Donations.Edit | 묶음 다시 열기: `status`를 `open`으로 설정하고 `closedDate`와 `closedBy`를 지움. 묶음을 반환 |
| DELETE | `/:id` | JWT | Donations.Edit | 묶음과 그 안의 모든 헌금 삭제 |

각 묶음에는 `status`(`open` 또는 `closed`. 새 묶음과 기존 묶음은 모두 `open`), `closedDate`, `closedBy`가 포함됩니다. Donations.Edit는 어느 묶음의 헌금이든 바꿀 수 있습니다. Donations.Enter(역할 편집기에서는 **Enter Donations**로 표시됨)는 묶음이 열려 있을 때에만 헌금과 펀드 분할을 읽고, 추가, 변경, 삭제할 수 있으며, 단독으로는 닫힌 묶음을 보지 못합니다.

## 헌금 처리(Donate)

기본 경로: `/giving/donate`

청구, 구독, 웹훅, 수수료 계산을 포함한 공개 헌금 흐름과, 실패한 결제를 다시 시도하거나 완료된 헌금을 환불하는 직원 작업을 처리합니다. [Giving Architecture](../../architecture/giving.md)에 전체 흐름이 설명되어 있습니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/gateways/:churchId` | Public | — | 교회에서 사용할 수 있는 결제 게이트웨이 가져오기(공개 키만) |
| POST | `/client-token` | JWT | — | 게이트웨이 초기화를 위한 클라이언트 토큰 생성 |
| POST | `/create-order` | JWT | — | 결제 주문 생성(PayPal 방식 결제) |
| POST | `/charge` | JWT | — | 일회성 헌금 청구 처리 |
| POST | `/subscribe` | JWT | — | 정기 헌금 구독 생성 |
| POST | `/log` | Public | — | 헌금 기록. 본문: `{ donation, fundData }` |
| POST | `/webhook/:provider` | Public | — | 결제 웹훅 이벤트 수신(Stripe, PayPal). `?churchId=` 필요 |
| POST | `/retry/:donationId` | JWT | Donations.Edit | 실패한 게이트웨이 결제 다시 시도. 헌금의 상태가 `failed`이고 `transactionId`가 있어야 하며, 교회에는 재시도를 지원하는 게이트웨이(Stripe이며, 트랜잭션 ID가 `in_`으로 시작하는 실패한 구독 청구서에 한함)가 필요함. 게이트웨이에 청구서를 다시 결제하도록 요청하며, 이는 헌금자에게 청구함. 결제가 완료되면 헌금의 상태가 `complete`로 설정되고 응답은 `{ success: true }`. 헌금을 찾을 수 없으면 `404`; 그 밖의 거절이나 재시도 실패는 `{ error }`와 함께 `400` |
| POST | `/refund/:donationId` | JWT | Donations.Edit | 게이트웨이 헌금의 남은 금액을 모두 환불. 부분 환불은 게이트웨이 자체에서 이루어지며 웹훅을 통해 헌금에 반영됨([환불](../../architecture/giving.md#refunds) 참고). 헌금의 상태가 `complete`(또는 없음)이고 `transactionId`가 있어야 하며, 교회에는 환불을 지원하는 게이트웨이(트랜잭션 ID가 `ch_` 또는 `pi_`로 시작하는 경우 Stripe)가 필요함. 게이트웨이에 환불을 만들며, 이는 돈을 헌금자에게 돌려줌. 그다음 헌금의 상태를 `refunded`로 설정하고 `{ success: true, refundId }`를 반환. 헌금을 찾을 수 없으면 `404`; 그 밖의 거절이나 환불 실패는 `{ error }`와 함께 `400` |
| POST | `/replay-stripe-events` | JWT | Donations.Edit | 날짜 범위의 Stripe 이벤트 다시 실행. 본문: `{ startDate, endDate, dryRun }`. Stripe의 30일 이벤트 기록보다 오래된 날짜는 Stripe 결제 내역으로 채우며, 2026년 2월 1일까지 거슬러 올라갑니다. 환불되고 이의 제기된 결제는 `skipped`로 반환됩니다 |
| POST | `/fee` | Public | — | 거래 수수료 계산. 본문: `{ type, provider, gatewayId, amount, currency }`. `?churchId=` 필요. `provider` 또는 `gatewayId`가 있으면 `type: "ach"`는 은행(ACH) 수수료를, 그 밖의 `type` 또는 `type` 누락은 카드 수수료를 반환합니다. 둘 중 어느 것도 없으면 `type`은 `creditCard` 또는 `ach`여야 합니다 |
| POST | `/captcha-verify` | Public | — | reCAPTCHA 토큰 확인. 본문: `{ token, churchId? }`. 사람으로 확인되면 `{ response: "human", pass }`를 반환하며, `pass`는 10분 동안 유효한 서명된 손님 헌금 통과 값임(`churchId`를 보내면 그 교회에만 유효) |
| POST | `/register-domain` | Public | — | 웹사이트 도메인을 교회의 Stripe 게이트웨이에 결제 수단 도메인으로 등록. Apple Pay 같은 월렛 결제에 해당 호스트에서 필요함. 본문: `{ churchId, domain }`. 도메인은 교회 자신의 `b1.church` 하위 도메인이거나 교회에 속한 사용자 지정 도메인이어야 하며, 그렇지 않으면 `400`. `{ registered: true, created }`를 반환하거나, `reason`이 `local`(localhost) 또는 `unsupported`인 `{ registered: false, reason }`을 반환. 같은 교회와 도메인에 대해 한 시간 안에 다시 호출하면 게이트웨이에 연락하지 않고 `{ registered: true, created: false }`를 반환. 교회에 Stripe 게이트웨이가 없으면 `404`; 게이트웨이 호출이 실패하면 `502` |

로그인하지 않았거나 아직 교회에 속하지 않은 로그인 계정으로 호출하는 사용자는 헌금 경로에서 **guest**(손님)입니다.

Api가 `CAPTCHA_ENFORCE=true`로 실행되면, 손님의 `/giving/donate/create-order`, `/charge`, `/subscribe`, `/giving/paymentmethods/addcard`, `/giving/paymentmethods/ach-setup-intent-anon` 호출(그리고 금액이 있는 손님의 `POST /content/registrations/register` 호출)은 본문에 해당 `captchaPass`를 포함해야 합니다. 그렇지 않으면 403 `Captcha verification required`를 반환합니다. Stripe 손님 흐름은 두 번(카드 추가, 그다음 청구) 호출하므로, 통과 값은 만료되기 전까지 다시 사용할 수 있습니다. 로그인한 교회 구성원의 호출은 영향을 받지 않습니다. `CAPTCHA_ENFORCE`의 기본값은 `false`이며, `@churchapps/apphelper`의 손님 헌금 양식은 통과 값을 자동으로 보냅니다.

이 `/giving` 경로들은 한 시간에 너무 많은 시도가 있으면 `429`도 반환합니다. Donations.Edit가 있는 호출자는 `create-order`를 제외하고 면제됩니다. `ach-setup-intent-anon`은 항상 손님의 시도로 집계됩니다.

| 호출자 | 시간당 시도 | 시간당 거절된 결제 |
|---|---|---|
| 손님 | IP 주소당 60회, 교회 전체의 손님 시도 600회 | IP 주소당 15회 |
| 로그인한 구성원 | 로그인별 200회 | 로그인별 15회 |

### 예시: 헌금 청구 처리하기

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

### 예시: 정기 구독 만들기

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

## 펀드

기본 경로: `/giving/funds`

펀드를 보는 데는 권한이 필요하지 않지만, `GET /`은 Donations.View 또는 Donations.Edit 권한이 있는 호출자에게만 숨겨진 펀드(`visible`이 `false`인 펀드)를 포함합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | — | 모든 펀드 목록 |
| GET | `/:id` | JWT | — | ID로 펀드 가져오기 |
| GET | `/churchId/:churchId` | Public | — | 특정 교회의 모든 펀드 가져오기(공개) |
| GET | `/public/:churchId/:fundId/total?startDate=&endDate=` | Public | — | 펀드의 헌금 합계 가져오기: `{ fundId, totalAmount, donationCount }`. 웹사이트 빌더의 `campaignProgress` 요소를 뒷받침 |
| POST | `/` | JWT | Donations.Edit | 펀드 생성 또는 업데이트 |
| DELETE | `/:id` | JWT | Donations.Edit | 펀드 삭제 |

## 펀드별 헌금

기본 경로: `/giving/funddonations`

개별 헌금이 펀드에 어떻게 배분되었는지 추적합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | Donations.View | 펀드별 헌금 목록. `?batchId=`, `?donationId=`, `?personId=`, `?fundId=`, `?fundName=`로 필터링. 선택적으로 `?startDate=&endDate=`를 추가해 날짜로 필터링. Donations.Enter만 있고 Donations.View가 없는 경우 `?batchId=` 또는 `?donationId=`는 열린 묶음의 헌금에 대해서만 쓸 수 있음 |
| GET | `/:id` | JWT | Donations.View | ID로 펀드별 헌금 가져오기 |
| GET | `/my` | JWT | — | 현재 사용자의 펀드별 헌금 가져오기 |
| GET | `/totals?fundId=&startDate=&endDate=` | JWT | Donations.View | 한 펀드에 대한 총 헌금액(교회 통화): `{ totalAmount, currency, isConverted, amountsByCurrency }`. `fundId`는 필수이며(없으면 `400`), 날짜 범위는 두 날짜가 모두 보내진 경우에만 적용됨. 상태가 `complete`이거나 설정되지 않은 헌금만 셈 |
| POST | `/` | JWT | Donations.Edit or Donations.Enter | 펀드별 헌금(묶음) 생성 또는 업데이트. Donations.Enter만 있는 경우 상위 헌금이 열린 묶음에 있어야 하며 게이트웨이 헌금이 아니어야 함. 그렇지 않으면 `403` |
| DELETE | `/:id` | JWT | Donations.Edit or Donations.Enter | 펀드별 헌금 삭제. Donations.Enter에 대해서도 같은 열린 묶음 규칙이 적용됨 |

## 캠페인

기본 경로: `/giving/campaigns`

캠페인은 한 펀드에 연결된 약정 모금 활동입니다. 필드는 `fundId`, `name`, `description`, `goalAmount`, `startDate`, `endDate`(선택 사항), `showPublic`, `allowSelfPledge`입니다. 진행 상황은 약정과 헌금을 비교합니다. 헌금액은 캠페인 펀드에 대한 펀드별 헌금 중, `startDate`부터 `endDate`까지(`endDate`가 없으면 끝이 열린 기간) 날짜가 찍힌 헌금의 합계이며, 상태가 `complete`이거나 설정되지 않은 것을 사람별로 묶어 계산합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | — | 교회의 캠페인 목록. 시작일, 그다음 이름 순으로 정렬 |
| GET | `/:id` | JWT | — | ID로 캠페인 가져오기 |
| GET | `/churchId/:churchId` | Public | — | 교회의 공개 캠페인 진행 상황. `showPublic`이 설정되어 있고 `endDate`가 지나지 않은 캠페인. `[{ campaign, totalPledged, totalGiven, pledgeCount, donorCount }]`을 반환하며, 사람별 데이터는 없음 |
| GET | `/progress` | JWT | Donations.ViewSummary | 모든 캠페인의 진행 합계: `[{ campaign, totalPledged, totalGiven, pledgeCount, donorCount }]` |
| GET | `/progress/people` | JWT | Donations.ViewSummary | 모든 캠페인에 걸쳐 캠페인별 사람당 한 행: `[{ campaignId, campaignName, personId, pledgeId, pledgedAmount, givenAmount, status }]`. `status`는 `notStarted`, `inProgress`, `fulfilled`, `beyondPledged`, `nonPledged`(약정 없이 헌금함) 중 하나. 사람이 없는 헌금은 `personId: null`로 묶임 |
| GET | `/:id/progress` | JWT | Donations.ViewSummary | 한 캠페인의 진행 합계와, 같은 사람별 내역이 담긴 `rows`(`campaignName` 제외). 캠페인을 찾을 수 없으면 `404` |
| POST | `/` | JWT | Donations.Edit | 캠페인 생성 또는 업데이트(묶음) |
| DELETE | `/:id` | JWT | Donations.Edit | 캠페인 삭제(소프트 삭제)하고 그 약정을 영구 삭제 |

## 약정

기본 경로: `/giving/pledges`

약정은 한 사람이 캠페인에 약속하는 금액입니다: `{ campaignId, personId, amount }`. 한 사람은 캠페인마다 약정을 하나만 가집니다. `/my` 경로는 로그인한 교인이 자신의 약정을 관리할 수 있게 합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | Donations.View or own personId | 약정 목록. `?campaignId=`(Donations.View만 해당) 또는 `?personId=`로 필터링. Donations.View가 없으면 호출자는 자신의 `personId`를 전달해야 함 |
| GET | `/:id` | JWT | Donations.View | ID로 약정 가져오기 |
| GET | `/my` | JWT | — | 현재 사용자의 약정과 진행 상황: `[{ pledge, campaign, givenAmount, status }]`. `givenAmount`는 그 캠페인에 낸 금액이며 `status`는 캠페인 진행 상황과 같은 값을 사용함 |
| POST | `/` | JWT | Donations.Edit | 약정 생성 또는 업데이트(묶음). 그 캠페인에 이미 약정이 있는 사람에 대한 새 약정은 두 번째 약정을 추가하지 않고 기존 약정을 업데이트함 |
| POST | `/my` | JWT | — | 현재 사용자의 캠페인 약정을 만들거나 변경. 본문: `{ campaignId, amount }`. `amount`는 0보다 커야 하며 캠페인에 `allowSelfPledge`가 설정되어 있어야 하고, 그렇지 않으면 `400`. 그 캠페인의 기존 약정은 업데이트됨 |
| DELETE | `/:id` | JWT | Donations.Edit | 약정 삭제 |
| DELETE | `/my/:id` | JWT | — | 현재 사용자 본인의 약정 하나 삭제. 약정이 본인의 것이 아니거나 없으면 `401` |

## 게이트웨이

기본 경로: `/giving/gateways`

결제 게이트웨이 설정(Stripe, PayPal 등)을 관리합니다. 게이트웨이 비밀 값은 저장될 때 암호화됩니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | — | 교회의 모든 게이트웨이 목록 |
| GET | `/:id` | JWT | Settings.Edit | ID로 게이트웨이 가져오기 |
| GET | `/churchId/:churchId` | Public | — | 교회의 게이트웨이 가져오기(공개 키만) |
| GET | `/configured/:churchId` | Public | — | 교회에 결제 게이트웨이가 설정되어 있는지 확인 |
| POST | `/` | JWT | Settings.Edit | 게이트웨이 생성 또는 업데이트(키를 암호화하고 웹훅과 제품을 준비) |
| PATCH | `/:id` | JWT | Settings.Edit | 게이트웨이 일부 업데이트 |
| DELETE | `/:id` | JWT | Settings.Edit | 게이트웨이 삭제(웹훅도 함께 삭제) |

### 예시: 게이트웨이 설정 확인하기

```
GET /giving/gateways/configured/church-123
```

```json
{
  "configured": true
}
```

## 고객

기본 경로: `/giving/customers`

교인을 결제 게이트웨이의 고객 기록에 연결합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | Donations.ViewSummary | 모든 고객 목록 |
| GET | `/:id` | JWT | Donations.ViewSummary or own record | ID로 고객 가져오기 |
| GET | `/:id/subscriptions` | JWT | Donations.ViewSummary or own record | 고객의 게이트웨이 구독 가져오기 |
| DELETE | `/:id` | JWT | Donations.Edit | 고객 삭제 |

## 구독

기본 경로: `/giving/subscriptions`

정기 헌금 구독을 관리합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | Donations.ViewSummary | 모든 구독 목록 |
| GET | `/:id` | JWT | Donations.ViewSummary | ID로 구독 가져오기 |
| POST | `/` | JWT | Donations.Edit or own subscription | 결제 게이트웨이의 구독 업데이트 |
| POST | `/:id/pause` | JWT | Donations.Edit or own subscription | 결제 게이트웨이에서 정기 헌금을 일시 중지. 선택적인 `provider`(쿼리 또는 본문)로 게이트웨이를 고르며, 없으면 구독 고객의 제공자를 쓰고, 그것도 없으면 구독을 지원하는 아무 게이트웨이를 사용. Stripe에서는 behavior가 `void`인 `pause_collection`을 설정하므로, 일시 중지 중에 만들어진 청구서는 무효화되고 헌금자에게 청구되지 않음. 저장된 구독 기록은 변경되지 않음. `{ success: true }`를 반환. 게이트웨이가 설정되지 않았으면 `400`; 게이트웨이가 호출을 거절하면 `500` `{ error: "Subscription pause failed" }`(Stripe 외의 모든 게이트웨이가 이렇게 함) |
| POST | `/:id/resume` | JWT | Donations.Edit or own subscription | 일시 중지된 정기 헌금을 재개(Stripe에서는 `pause_collection`을 지워 청구를 계속함). 게이트웨이 선택, 권한, 응답은 `/pause`와 같으며, 실패 시 `500` `{ error: "Subscription resume failed" }` |
| DELETE | `/:id` | JWT | Donations.Edit or own subscription | 구독 취소 및 데이터베이스에서 삭제. 본문: `{ provider, reason }` |

## 구독 펀드

기본 경로: `/giving/subscriptionfunds`

정기 구독의 펀드 배분을 추적합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | Donations.View or own subscription | 구독 펀드 목록. `?subscriptionId=`로 필터링 |
| GET | `/:id` | JWT | Donations.ViewSummary | ID로 구독 펀드 가져오기 |
| DELETE | `/:id` | JWT | Donations.Edit | 구독 펀드 삭제 |
| DELETE | `/subscription/:id` | JWT | Donations.Edit or own subscription | 구독의 모든 펀드 삭제 |

## 결제 수단

기본 경로: `/giving/paymentmethods`

결제 게이트웨이 API를 통해 저장된 결제 수단(카드, 은행 계좌)을 관리합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/personid/:id` | JWT | Donations.View or own personId | 교인의 저장된 모든 결제 수단(카드, 은행 계좌) 가져오기 |
| POST | `/addcard` | JWT | — | 카드 결제 수단 연결. 본문: `{ id, personId, customerId, email, name, churchId, provider }` |
| POST | `/updatecard` | JWT | Donations.Edit or own personId | 카드 정보 업데이트. 본문: `{ personId, paymentMethodId, cardData, provider }` |
| POST | `/ach-setup-intent` | JWT | Donations.Edit or own personId | 은행 계좌 연결을 위한 Stripe ACH SetupIntent 생성. 본문: `{ personId, customerId, email, name, churchId }` |
| POST | `/ach-setup-intent-anon` | Public | — | 손님 헌금을 위한 익명 ACH SetupIntent 생성. 본문: `{ email, name, churchId, gatewayId }` |
| POST | `/addbankaccount` | JWT | Donations.Edit or own personId | 토큰으로 은행 계좌 추가(지원 중단됨. `ach-setup-intent` 사용). 본문: `{ id, personId, customerId, email, name }` |
| POST | `/updatebank` | JWT | Donations.Edit or own personId | 은행 계좌 정보 업데이트. 본문: `{ paymentMethodId, personId, bankData, customerId }` |
| POST | `/verifybank` | JWT | Donations.Edit or own customer | 소액 입금으로 은행 계좌 확인. 본문: `{ paymentMethodId, customerId, amountData }` |
| DELETE | `/:id/:customerid` | JWT | Donations.Edit or own customer | 결제 수단(카드 또는 은행 계좌) 삭제. 활성 정기 헌금이 아직 사용 중이면 `code: "payment_method_in_use"`와 함께 `409`를 반환합니다. 먼저 구독을 취소하거나 다른 결제 수단으로 변경하세요 |

## 이벤트 로그

기본 경로: `/giving/eventLog`

감사와 중복 제거를 위해 결제 게이트웨이 웹훅 이벤트를 추적합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | Donations.ViewSummary | 모든 이벤트 로그 목록 |
| GET | `/:id` | JWT | Donations.ViewSummary | ID로 이벤트 로그 가져오기 |
| GET | `/type/:type` | JWT | Donations.ViewSummary | 이벤트 유형별로 필터링한 이벤트 로그 가져오기 |
| POST | `/` | JWT | Donations.Edit | 이벤트 로그 생성 또는 업데이트 |
| DELETE | `/:id` | JWT | Donations.Edit | 이벤트 로그 삭제 |

## 관련 문서

- [Giving Architecture](../../architecture/giving.md) — 게이트웨이, 헌금 흐름, 웹훅, 결제 실패 복구의 시스템 개요
- [Membership 엔드포인트](./membership.md) — 교인, 교회, 그룹, 역할, 권한
- [인증 및 권한](./authentication.md) — 로그인 흐름, JWT, OAuth, 권한 모델
- [모듈 구조](../module-structure.md) — 코드 구성 패턴
