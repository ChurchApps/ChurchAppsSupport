---
title: "행사 등록"
description: "B1 Admin과 B1App에서 행사 등록이 작동하는 방식: 참가자 유형, 보증금, 유료 추가 옵션, 할인 코드, 게이트웨이 및 오프라인 결제, 환불, 대기자 승격, 취소."
---

# 행사 등록

<div class="article-intro">

기본 행사 등록은 content 모듈에 있으며, 유료 등록 작업 이후로는 완전한 상거래 모델을 갖추고 있습니다. 가격이 매겨진 참가자 유형, 가격이 매겨진 추가 선택 항목, 할인 코드, 교회의 기존 헌금 게이트웨이를 통한 결제, 상태 기반 대기자 명단이 포함됩니다. 결제 경로는 의도적으로 헌금 스택을 재사용합니다. 등록 컨트롤러는 [헌금](./giving.md)에 문서화된 것과 같은 `GatewayService` / `IGatewayProvider` 추상화를 통해 결제하므로, 카드 데이터나 게이트웨이 SDK에 대한 지식은 content 모듈에 없습니다. 이 페이지는 데이터 모델, 가격 및 정원 규칙, 그리고 등록, 결제, 환불, 대기자 명단, 취소 흐름을 정리합니다.

</div>

## 개요

```
┌──────────────────────────────┐            ┌─────────────────────────────────────────────┐
│ B1App (교인 포털)             │            │ Api — content 모듈                           │
│  등록 마법사 ·                │   HTTPS    │  RegistrationController                     │
│  내 등록 내역                │ ─────────▶ │   /content/registrations                    │
├──────────────────────────────┤            │  RegistrationPricingHelper (서버 가격 계산)  │
│ B1Admin (직원)               │            │  RegistrationHelper (이메일)                 │
│  행사 등록 설정 ·            │            └───────────────┬─────────────────────────────┘
│  명단 · CSV 내보내기          │                            │ processCharge
└──────────────────────────────┘                            ▼
                                            ┌─────────────────────────────────────────────┐
                                            │ 공유 게이트웨이 추상화 (헌금)                 │
                                            │  GatewayService → IGatewayProvider          │
                                            │  Stripe · PayPal · Kingdom Funding          │
                                            └─────────────────────────────────────────────┘
```

스택 전체에 걸쳐 세 가지 규칙이 적용됩니다.

1. **가격은 서버가 결정합니다.** 클라이언트는 유형 ID, 선택 항목 ID, 수량을 제출합니다. `RegistrationPricingHelper.computeTotal()`이 서버에서 총액을 계산하고, 쿠폰은 결제 시점에 다시 검증됩니다. 클라이언트가 보낸 금액은 절대 신뢰하지 않습니다.
2. **정원은 삽입 시점에 원자적으로 강제됩니다.** 정원이 있는 모든 삽입은 정원 확인을 `INSERT … SELECT … FROM dual WHERE …` 문 자체에 넣으므로, 동시에 들어온 두 등록이 마지막 자리를 함께 차지할 수 없습니다. 행사 정원은 등록 건이 아니라 **사람**을 셉니다. 인원 수는 저장하지 않고 상태(`pending`/`confirmed`)에서 계산합니다.
3. **결제는 헌금 경로를 그대로 탑니다.** `RegistrationController`는 교회에 설정된 게이트웨이로 공유 `GatewayService.processCharge`를 호출합니다. 헌금과 같은 제공자 추상화, 토큰화 모델, SCA 처리를 사용합니다.


## 데이터 모델 (`Api/src/modules/content`)

모델은 `models/Registration.ts`에, 테이블 매핑은 `db/DatabaseTypes.ts`에 있으며, 테이블마다 하나의 리포지토리가 `repositories/` 아래에 있습니다.

| 테이블 | 의미 | 주요 필드 |
|-------|---------|-----------|
| `registrations` | 등록 1건(한 행사에 대한 한 가구 또는 한 일행) | eventId, personId, householdId, **status**(`pending` / `confirmed` / `waitlisted` / `cancelled`), totalAmount, amountPaid, couponId, waitlistNotifiedDate, registeredDate, cancelledDate |
| `registrationMembers` | 등록 1건에 포함된 참가자 1명 | registrationId, personId, firstName, lastName, **registrationTypeId** |
| `registrationTypes` | 행사별 참가자 유형(예: 성인 / 어린이) | eventId, name, description, **price**, **depositAmount**(NULL 가능, 결제 시 가격 대신 참가자마다 청구되는 금액), **capacity**, minAgeYears, maxAgeYears, formId, sort, active |
| `registrationSelections` | 가격이 있는 추가 선택 옵션(예: 티셔츠) | eventId, name, description, **price**, **capacity**, **maxQuantity**(등록당 상한), sort, active |
| `registrationSelectionChoices` | 등록 또는 참가자가 고른 선택 항목의 수량 | registrationId, registrationMemberId, selectionId, **quantity** |
| `registrationPayments` | 결제 원장: 등록에서 금전이 움직일 때마다 한 행 | registrationId, gatewayId, provider, transactionId, method, amount, currency, **kind**(`charge` 온라인 / `payment` 직원이 기록한 오프라인 / `refund`), **status**(`succeeded`, 또는 게이트웨이 환불이 진행 중일 때 `pending`), personId |
| `registrationCoupons` | 행사별 할인 코드 | eventId, code, **discountType**(`percent` / `amount`), **value**, startDate, endDate, **minMembers**, **maxUses**, active |

등록 설정은 `events` 행에 있습니다: `registrationEnabled`, `capacity`, `registrationOpenDate` / `registrationCloseDate`, `formId`, `waitlistEnabled`, **`allowSelfCancel`**(비트, 기본값 1), **`allowPayLater`**(비트, 기본값 0), **`confirmationMessage`**(NULL 가능 VARCHAR(2000), 일반 텍스트). 마지막 세 항목은 2026년 11월에 `registrationTypes.depositAmount`(NULL 가능 decimal)와 함께 추가되었습니다. 행사에는 이와 별개로 자유 텍스트 `location`도 추가되었습니다.

참고 사항:

- **대기자 명단 테이블은 없습니다.** 대기 중인 일행은 `status = 'waitlisted'`인 `registrations` 행입니다. 대기자 명단의 전체 수명 주기는 이 한 테이블의 상태 전환입니다.
- **저장된 카운터는 없습니다.** "판매된" 수, "사용된" 수(행사 정원, 유형별 정원, 선택 항목별 정원, 쿠폰 사용 횟수)는 상태가 `('pending','confirmed')`인 행에 대한 상관 서브쿼리로 계산합니다(`RegistrationTypeRepo.loadActiveWithUsage`, `RegistrationRepo.countActiveForEvent` / `countActiveForCoupon`). 따라서 등록을 취소하면 별도의 장부 작업 없이 정원이 복구됩니다.
- 가격은 decimal 열이며, 가격 계산 헬퍼 안에서 `Number()`로 변환합니다.
- **`amountPaid`는 원장의 순액입니다.** 결제와 오프라인 결제는 이 값을 늘리고, 환불은 줄이며, 미납 잔액은 항상 `totalAmount − amountPaid`입니다(`RegistrationPaymentHelper.balanceDue`). 환불은 `status`를 바꾸지 않습니다.

## REST 인터페이스

모든 기능은 `/content/registrations`(`controllers/RegistrationController.ts`) 아래에 있으며, `Permissions.registrations`(`view` / `edit`)로 접근을 제한합니다.

| 경로 | 접근 | 목적 |
|-------|--------|---------|
| `POST /register` | 익명 | 전체 제출: 손님, 교인, 또는 직원의 참가자 추가. 서버 가격 계산, 정원 확인, 선택적 결제 |
| `GET /types/event/:eventId`, `GET /selections/event/:eventId` | 공개 | 마법사에서 사용하는 유형/선택 항목과 계산된 `used` / `remainingCapacity` |
| `POST /types`, `DELETE /types/:id` (`/selections`, `/coupons`도 동일) | `registrations.edit` | 직원용 설정 CRUD |
| `POST /coupons/validate` | 공개 | 마법사 중 할인 코드 즉시 검증 |
| `GET /coupons/event/:eventId` | 직원 | 사용 횟수가 포함된 쿠폰 |
| `GET /event/:eventId` · `GET /event/:eventId/count` | 직원 · 공개 | 명단. 정원 표시를 위한 `{ count }`(활성 등록에 속한 사람 수) |
| `GET /event/:eventId/household` | 인증 사용자 | `{ personIds }`: 호출자의 가구 구성원 중 이미 이 행사의 활성 등록에 들어 있는 사람(마법사의 **Already registered** 표시에 사용) |
| `POST /event/:eventId/balance-reminders` | `registrations.edit` | 잔액이 남은 활성 등록자 모두에게 이메일을 보내고 `{ sent }`를 반환 |
| `GET /person/:personId` · `GET /:id` · `GET /payments/:registrationId` | 인증 사용자 | 내 등록 내역, 상세 정보, 결제 내역 |
| `PUT /:id` | 소유자/직원 | 제출 후 수정 — 참가자와 선택 항목을 새로운 원자적 정원 확인과 함께 교체함(수정으로 행사 정원을 넘어 사람이 추가되면 409 `status: "full"`), `totalAmount`를 다시 계산함. 자동으로 결제하거나 환불하지 않음. `formSubmissionId` 또는 `notes`만 담긴 본문은 가격을 다시 계산하지 않음(**Answer questions**에서 사용) |
| `POST /:id/pay` | 소유자/직원 | "결제 완료": `totalAmount − amountPaid`를 결제(`waitlisted` 상태이면 409), 전액 결제되면 `pending` 등록을 확정 |
| `POST /:id/payments` | `registrations.edit` | 오프라인 결제 기록(`cash` / `check` / `other`) |
| `POST /:id/refunds` | `registrations.edit` | 오프라인 환불 기록(게이트웨이 호출 없음) |
| `POST /payments/:paymentId/refund` | `registrations.edit` | 온라인 결제를 게이트웨이를 통해 전액 또는 부분 환불 |
| `POST /:id/promote` | 직원 | 대기자 명단 수동 승격 |
| `POST /:id/cancel` | 소유자/직원 | 취소. 행사의 `allowSelfCancel`이 꺼져 있으면 소유자는 403으로 거부됨. 대기자 명단 자동 승격 실행 |
| `POST /:id/restore` | `registrations.edit` | 취소된 등록을 정원, 유형, 쿠폰, 중복 재확인과 함께 복구 |
| `DELETE /:id` | `registrations.edit` | 완전 삭제. 원장 행이 하나라도 있으면 409 `registration-has-payments`; 대기자 명단 자동 승격 실행 |

**중복 참가자는 서버에서 차단됩니다.** `register`(손님 제출이 아닌 경우), `PUT /:id`, `restore`는 등록자와 연결된 모든 구성원의 `personId`에 대해 `RegistrationRepo.loadRegisteredPersonIds`를 호출하며, 그중 한 명이라도 이 행사의 다른 활성 등록에 있으면 409 `already-registered`(문제가 된 `personIds` 포함)로 거부합니다. 이는 직원의 참가자 추가에도 적용됩니다. 생성된 등록마다 `WebhookDispatcher`를 통해 `registration.created` 웹훅이 발송되며, 실제 취소마다 `registration.cancelled`가 발송됩니다([취소, 복구 및 삭제](#cancellation-restore-and-delete) 참고).

## 가격 및 할인 코드

`helpers/RegistrationPricingHelper.ts`가 금액 계산의 유일한 기준입니다.

- `computeTotal()`은 각 참가자의 유형 가격과 각 선택 항목의 `가격 × 수량`을 더합니다.
- `validateCoupon()`은 활성 여부, 날짜 범위(`startDate`/`endDate`), 제출된 일행 인원에 대한 `minMembers`, 상태에서 계산된 사용 횟수에 대한 `maxUses`를 확인합니다.
- `applyDiscount()` -- `percent`는 `total × value/100`을 빼고, `amount`는 `value`를 뺍니다. 두 경우 모두 결과는 0 미만으로 내려가지 않습니다.
- `computeDueNow()` -- 체크아웃에서 오늘 청구되는 금액입니다. `computeTotal()`과 같은 합계이되, 각 유형의 가격 대신 보증금을 사용합니다(`depositFor()`는 보증금이 0보다 크고 가격보다 작을 때만 보증금을 반환). 선택 항목은 전체 가격으로 계산하며, 할인된 총액을 상한으로 둡니다. `isValidDeposit()`은 `POST /types`를 뒷받침하며, 보증금이 0 이하이거나 가격보다 크면 400으로 거부합니다.

마법사는 즉시 피드백을 주기 위해 `POST /coupons/validate`를 호출하지만, `register`는 서버에서 쿠폰을 다시 검증하고 다시 적용합니다. 클라이언트에 표시된 총액은 참고용일 뿐입니다.

## 원자적 정원 처리 방식

정원이 있는 모든 삽입은 정원 확인을 `INSERT` 자체의 일부로 만듭니다. 행사 정원은 사람을 셉니다. 모든 참석자 행과, 그 행 중 누구도 본인이 아닐 때의 등록자입니다(`helpers/registrationPeople.ts`, 같은 규칙이 `RegistrationRepo`의 SQL에도 있음). 참석자 행은 등록과 같은 `withChurchTransaction`에서 저장되는데, 다음 가입이 확인하는 인원 수를 이 행들이 구성하기 때문입니다. 행사 수준(`RegistrationRepo.atomicInsertWithCapacityCheck`)은 다음과 같습니다:

```sql
INSERT INTO registrations (id, churchId, eventId, ...)
  SELECT ?, ?, ?, ...
  FROM dual
  WHERE (…people on the event's pending and confirmed registrations…) + ? <= ?  -- party size, capacity
```

영향받은 행이 0개이면 일행 전체가 들어갈 수 없다는 뜻입니다. 이미 정원을 넘은 행사는 그 안의 모든 사람을 유지하며, 인원이 줄 때까지 새 사람을 받지 않습니다. 같은 방식으로 유형별 삽입(`RegistrationMemberRepo.atomicInsertWithTypeCapacity`, 활성 등록과 조인된 참가자 수를 셈)과 선택 항목별 수량(`RegistrationSelectionChoiceRepo.atomicInsertWithCapacityCheck`, `COALESCE(SUM(quantity),0) + ? <= capacity` 사용)도 보호합니다. 등록 도중 참가자나 선택 항목 삽입 중 하나라도 실패하면, 컨트롤러는 `deleteCascade()`로 부분 등록을 되돌리고 어떤 유형이나 선택 항목이 매진되었는지 알려 줍니다.

## 결제 흐름 {#payment-flow}

컨트롤러의 `processRegistrationCharge`는 등록이 금전을 다루는 유일한 지점이며, 헌금 스택의 얇은 클라이언트입니다.

```
RegistrationController ─▶ RepoManager.getRepos("giving").gateway
                       ─▶ GatewayService.getGatewayForChurch(churchId, …)
                       ─▶ GatewayService.processCharge(gateway, chargeData)
                             └▶ IGatewayProvider.processCharge  (Stripe / PayPal / Kingdom Funding)
```

토큰화는 헌금과 정확히 같이 브라우저에서 일어납니다([헌금](./giving.md) 참고). 마법사는 apphelper 결제 제공자 레지스트리를 재사용하므로, 로그인한 교인은 저장된 카드로 결제할 수 있고 손님은 새 카드를 토큰화합니다. 컨트롤러는 `DonateController`의 제공자별 특이 사항(Kingdom Funding의 `pm-{id}` 결제 수단 ID, Stripe SCA의 `requires_action` 응답을 결제 기록 없이 클라이언트에 반환하는 처리)을 그대로 따릅니다. 성공한 결제는 `registrationPayments` 행(kind `charge`)을 기록하고, `amountPaid`를 늘리며, 등록을 확정합니다.

**각 결제는 한 번만 적립됩니다.** 요금에는 등록 id와 종류(`signup` 또는 `balance`)가 태그되어 멱등성 키와 함께 전송됩니다. `RegistrationCreditHelper.credit`은 `transactionId`로 원장 행을 점유하므로, 결제 확인 응답이든 게이트웨이 웹훅이든 먼저 도착한 쪽이 등록에 적립하고 나머지는 아무 일도 하지 않습니다. 3-D Secure가 필요했거나 브라우저가 너무 일찍 닫힌 결제도 이 방식으로 가입을 완료합니다. 2분 동안 끝나지 않은 점유는 다른 쪽이 넘겨받을 수 있습니다.

`pay`는 요금을 청구하는 동안 예약을 잡아 둡니다. 두 번째 시도는 409("Another payment on this registration is in progress")를 받으며, 다른 곳에서 이미 사용된 결제도 409로 거부됩니다. 통화는 항상 교회의 게이트웨이에서 가져오며, 요청에서 받지 않습니다.

두 진입점 모두 같은 코드 경로를 사용합니다. `register`(가입 시 결제)와 `pay`(잔액 결제 또는 대기자 명단 완료)입니다. 가입 시 `register`는 전체 총액이 아니라 `computeDueNow()`를 청구하므로, 보증금 유형이 포함된 등록은 잔액이 남은 상태로 확정됩니다. 이후 `pay`는 남은 잔액을 청구합니다.

`register`는 세 경우에 결제를 건너뛰고, 등록을 `pending` 상태에 `amountPaid = 0`으로 저장해 전체 금액을 미납 잔액으로 남깁니다.

- **직원의 참가자 추가.** 요청 본문에 호출자의 것이 아닌 `personId`가 있고, `guestInfo`가 없으며, 호출자가 해당 교회에서 `registrations.edit` 권한을 가진 경우입니다. 해당 교인이 존재해야 합니다(없으면 404). 가구 구성원 필터는 우회되며, 아무 것도 결제되지 않습니다.
- **게이트웨이 없음.** 교회에 헌금 게이트웨이가 없는 경우입니다(`hasGateway`가 `gateway.loadAll`을 확인). B1App 결제 단계는 카드 양식 대신 **Register and Pay Later**를 표시합니다.
- **나중에 결제.** 요청 본문에 `payLater: true`가 있고 행사의 `allowPayLater`가 켜져 있는 경우입니다. 게이트웨이가 있는데 `allowPayLater`가 꺼져 있으면 `payLater`는 400으로 거부됩니다. B1App은 `allowPayLater`가 켜져 있을 때에만 카드 양식 옆에 **Register and Pay Later** 버튼을 표시합니다.

실패한 청구는 `AnonymousRateLimiter`에 집계됩니다(시간당 15건, 교회 구성원은 로그인별, 손님은 IP 주소별). 한도를 넘으면 `register`는 새 등록을 되돌리고 429를 반환하며, `/:id/pay`는 `registrations.edit`가 없는 누구에게든 429를 반환합니다. 다른 교회에 로그인한 호출자는 손님으로 집계되며, 호출자가 소유했거나 방금 입력한 결제 수단만 청구할 수 있습니다.

손님(`au.id`가 없거나 다른 교회에 로그인한 경우)의 유료 등록은 `POST /giving/donate/captcha-verify`에서 받은 `captchaPass`를 포함해야 합니다. `CaptchaPass.verify`(현재 `shared/helpers`에 있음)는 결제 직전에 실행되므로, 대기자 명단 등록과 무료 등록에는 영향이 없습니다. `CAPTCHA_ENFORCE=true`이고 통과 값이 없거나 유효하지 않으면, 새 등록은 `deleteCascade()`로 되돌려지고 호출은 403을 반환합니다. B1App의 `RegistrationPaymentForm`은 손님에게 reCAPTCHA 체크박스를 보여 주고, 카드 저장과 등록 요청 모두에 통과 값을 함께 보냅니다.

## 오프라인 결제와 환불 {#offline-payments-and-refunds}

결제 단계 밖에서 직원이 하는 금전 처리는 `registrations.edit` 권한의 세 경로를 거칩니다. `RegistrationPaymentHelper`가 계산을 담당하므로, 컨트롤러와 B1Admin의 `registrationCommerce.ts`가 허용 여부에 대해 같은 결론을 냅니다.

- **오프라인 결제**(`POST /:id/payments`, 본문 `{ amount, method, checkNumber? }`). `method`는 `cash`, `check`, `other` 중 하나이며, 수표 번호는 `transactionId`에 저장됩니다. 금액은 양수이고, 소수점 이하 두 자리를 넘지 않으며, 미납 잔액을 넘을 수 없습니다(초과 결제는 기록되지 않음). `cancelled` 및 `waitlisted` 등록에는 거부됩니다. `kind: "payment"` 행을 쓰고 `statusAfterPayment()`를 적용하므로, `pending` 등록은 전액 결제되면 `confirmed`가 됩니다.
- **오프라인 환불**(`POST /:id/refunds`). 본문은 같고, `amountPaid`를 넘을 수 없습니다. 게이트웨이를 호출하지 않고 `kind: "refund"` 행을 씁니다.
- **게이트웨이 환불**(`POST /payments/:paymentId/refund`, 본문 `{ amount }`). 온라인 결제(`isGatewayPayment`: 환불이 아니고, `provider`와 `transactionId`가 있으며, 성공한 결제)에만 적용됩니다. 금액은 `refundableForPayment()`로 제한됩니다. 같은 `transactionId`에 대한 이전 환불을 뺀 결제액이며, 순 `amountPaid`를 넘을 수 없습니다. 컨트롤러는 해당 제공자에 대해 `GatewayService.supportsRefund()`를 만족하는 교회의 게이트웨이를 찾고, `pending` 환불 행을 원자적으로 예약한 뒤(`reservePendingRefund`, 15분 동안 진행 중인 두 번째 환불도 차단), 금액과 멱등성 키 `registration-refund-{rowId}`와 함께 헌금이 사용하는 것과 같은 `GatewayService.refundDonation` 경로를 호출합니다. 실패하면 예약된 행을 삭제하고 아무것도 기록하지 않습니다. 성공하면 행을 `succeeded`로 표시하고, 비교 후 교체(`updatePaidIfUnchanged`) 재시도로 `amountPaid`를 낮춥니다.

세 경로 모두 60초 안에 같은 행이 다시 입력되면 중복 제출로 보아 409로 거부하고, 비교 후 교체로 `amountPaid`를 갱신하며, 등록과 새로 고쳐진 결제 내역을 반환합니다. 환불은 `status`를 바꾸지 않습니다. 헌금 웹훅의 `charge.refunded` 핸들러는 `registrationPayments`를 쓰지 않으므로, 등록 환불이 두 번 기록되지 않습니다.

## 이메일과 잔액 알림 {#emails-and-balance-reminders}

`RegistrationHelper`는 모든 등록 이메일을 `TransactionalEmailHelper`를 통해 보냅니다.

- **확인 이메일**(`sendConfirmationEmail`)은 등록 시 발송되며, 대기자 명단 등록도 포함합니다. 행사에 `confirmationMessage`가 있으면 `confirmationMessageHtml()`이 HTML 이스케이프된 메시지를 덧붙이고 줄바꿈은 `<br>`로 바꿉니다. 단, `waitlisted` 등록에는 덧붙이지 않습니다. 익명 공개 행사 응답에는 이 메시지가 포함되지 않습니다.
- **잔액 알림**(`sendBalanceReminderEmail`)은 `POST /event/:eventId/balance-reminders`에서 발송됩니다. 수신자는 `personId`가 있고 잔액이 양수인 `pending` 또는 `confirmed` 등록입니다. 사람의 이메일은 membership 게이트웨이로 불러오며, 이메일이 없는 사람은 건너뜁니다. 이메일에는 교회 통화로 된 총액, 결제액, 잔액이 나오고, 교회 B1 사이트의 내 등록 내역(`/mobile/registrations`)으로 연결되는 링크가 있습니다. 알림을 보냈다는 기록은 남지 않으며, 응답은 `{ sent }`입니다.
- **취소 이메일**(`sendCancellationEmail`)은 취소 시, **대기자 자리 안내**는 승격 시 발송됩니다(아래 참고).

## 취소, 복구 및 삭제 {#cancellation-restore-and-delete}

- **취소** (`POST /:id/cancel`). 등록자 본인 또는 `registrations.edit` 권한의 직원이 할 수 있습니다. 행사의 `allowSelfCancel`이 `false`이면 등록자는 403으로 거부됩니다. 이미 취소된 행은 400을 반환하므로, 전환은 한 번만 일어납니다. 상태가 `cancelled`가 되고, `cancelledDate`가 설정되며, `registration.created`와 같은 형태로 `WebhookDispatcher`를 통해 `registration.cancelled`가 발송되고(`EventTriggerHelper`의 워크플로 트리거 "Event · Registration Cancelled"로도 노출), 취소 이메일이 나가며, 비어 난 자리에 대기 중인 등록이 승격됩니다. 결제 행은 그대로 남습니다.
- **복구**(`POST /:id/restore`, `registrations.edit`). `cancelled` 상태에서만 가능합니다. 순서대로 확인합니다. 등록에 포함된 누구도 다른 활성 등록에 없어야 하고(409 `already-registered`), 행사 정원은 `RegistrationRepo.restoreWithCapacityCheck`로 확인합니다. 삽입과 같은 방식의 원자적 업데이트입니다(409 `event-full`). 그 다음 유형별 정원과 쿠폰의 `maxUses`를 확인하며, 어느 하나라도 초과되면 복구를 되돌리고 409 `type-full` 또는 `coupon-max-uses`를 반환합니다. 잔액이 남아 있으면 복구된 상태는 `pending`이고, 그렇지 않으면 `confirmed`입니다. `cancelledDate`는 지워집니다. 복구는 승격이나 이메일 발송을 하지 않습니다.
- **삭제**(`DELETE /:id`, `registrations.edit`). 등록에 `registrationPayments` 행이 하나라도 있으면 409 `registration-has-payments`로 거부되므로 원장은 절대 지워지지 않습니다. 직원은 대신 취소합니다. 그 외에는 `deleteCascade()`를 실행하고 대기자 명단을 승격합니다.

## 대기자 명단 수명 주기

행사에 일행 전체를 수용할 자리가 없고 행사의 `waitlistEnabled` 플래그가 켜져 있으면, `register`는 일행을 `waitlisted`로 저장합니다(정원 확인은 건너뜀). 그리고 대기자 명단 자리임을 표시한 일반 확인 이메일을 보냅니다. 승격은 `cancel`, `delete`, 사람을 제거하는 수정, 직원용 `promote` 엔드포인트에서 일어나며, 모두 `RegistrationRepo.promoteFromWaitlist`로 모이고, 이 함수는 들어갈 수 있는 가장 오래 기다린 등록을 골라 원자적으로 상태를 바꿉니다. 취소, 삭제, 사람을 제거하는 수정은 떠난 사람 수만큼 들어온 사람이 생길 때까지 계속 승격합니다:

```sql
UPDATE registrations SET status='pending', waitlistNotifiedDate=NOW()
  WHERE id=? AND status='waitlisted'
    AND (…people on active registrations, plus this one…) <= ?
```

`status='waitlisted'` 조건 때문에 동시에 일어나는 승격이 같은 행을 두 번 승격할 수 없고, 정원 서브쿼리 때문에 승격으로 정원이 초과되지 않습니다. 승격된 행은 `confirmed`가 아니라 `pending` 상태가 됩니다. 아직 잔액이 남아 있을 수 있기 때문입니다. `RegistrationHelper.sendWaitlistAvailabilityEmail`은 등록자에게 자리가 났다고 알리며, `totalAmount − amountPaid > 0`이면 교회의 B1 `/mobile/registrations` 페이지(내 등록 내역)로 연결되는 링크를 포함합니다. 이 링크는 `B1AppRoot`와 교회 서브도메인으로 만들어집니다. 결제하거나 잔액이 없으면 등록이 확정됩니다.

:::info
정원을 늘린다고 자동으로 승격되지는 않습니다. 직원이 정원을 늘린 뒤 명단의 Promote 작업을 사용해야 합니다. 취소와 삭제는 자동으로 승격합니다.
:::

## 클라이언트 화면

- **B1App 마법사** -- 하나의 공유 훅 `B1App/src/components/registration/useEventRegistration.ts`가 웹사이트 컴포넌트(`components/registration/EventRegister.tsx`)와 모바일 포털 화면(`app/[sdSlug]/mobile/components/screens/EventRegisterPage.tsx`)을 모두 구동하며, `info → members → selections → questions → payment → confirm` 단계를 거칩니다. 가운데 단계는 행사에 선택 항목, 연결된 양식, 0이 아닌 총액 중 하나라도 있을 때만 나타납니다. 로그인한 사용자의 경우 훅은 `GET /event/:eventId/household`를 호출하여 이미 등록된 가구 구성원을 표시하며, 이들은 선택할 수 없고 그 사람이 있으면 정보 단계는 진행을 거부합니다. 가구 구성원을 체크하면 생년월일이 `minAgeYears`/`maxAgeYears` 범위에 맞는 첫 번째 유형이 자동으로 선택됩니다. 범위가 없는 유형은 자동으로 선택되지 않습니다. 정보 및 참가자 단계는 참가자 유형별 선택기를 보여 주며, 남은 정원과 매진 상태를 실시간으로 표시합니다. 훅은 서버와 같은 보증금 규칙으로 `dueNow`도 계산합니다. 결제(`RegistrationPaymentForm.tsx`)는 주문 요약, 총액보다 `dueNow`가 작을 때의 **Due today**(오늘 결제) / **Balance due later**(나중에 결제할 잔액), 할인 코드 입력, 로그인한 교인에게는 apphelper 결제 제공자 레지스트리를 통한 저장된 결제 수단을 보여 줍니다. 손님은 새 카드를 토큰화하며, 카드에는 `dueNow`가 청구됩니다. 행사의 `allowPayLater`가 켜져 있으면 **Register and Pay Later** 버튼이 `payLater: true`와 함께 제출합니다. **Registrations** 모바일 화면(`screens/RegistrationsPage.tsx`)은 내 등록 내역으로, 상태, 미납 잔액, **Complete payment**(`POST /:id/pay`), **Edit**(`PUT /:id`, 연락처, 참가자 유형, 선택 항목 수량), **Answer questions**(행사에 `formId`가 있고 등록에 `formSubmissionId`가 없을 때 표시. 제출을 저장한 뒤 `formSubmissionId`만 담은 `PUT`으로 연결), 그리고 Cancel(행사의 `allowSelfCancel`이 `false`이면 숨김)을 보여 줍니다.
- **B1Admin 설정** -- `B1Admin/src/registrations/components/RegistrationSettingsEdit.tsx`에는 행사 수준 스위치(Enable Waitlist, `allowSelfCancel`, `allowPayLater`)와 확인 메시지, 그리고 참가자 유형(보증금 및 최소/최대 나이 포함), 선택 항목, 할인 코드(`RegistrationTypesEdit.tsx` / `RegistrationSelectionsEdit.tsx` / `RegistrationCouponsEdit.tsx`)의 아코디언이 있습니다. 모두 `/types`, `/selections`, `/coupons` 경로에 대한 CRUD입니다. `CopyRegistrationSetupDialog.tsx`는 등록 가능한 다른 행사의 정원, 대기자 명단 플래그, 태그, 양식을 이 행사로 복사하고, 그 행사의 유형, 선택 항목, 쿠폰을 새 행으로 보냅니다. 이 행사에 이미 같은 이름(또는 코드)이 있으면 건너뜁니다. 모든 작업은 기존 경로 위에서 클라이언트 쪽으로 실행됩니다.
- **B1Admin 명단** -- `B1Admin/src/registrations/RegistrationDetailsPage.tsx`: 참가자별 유형 열, 잔액 칩이 있는 결제 완료/전체 금액 열, 유형별 인원 칩, 클라이언트 쪽 필터 칩(상태, 유형, 미납 잔액, 미답변), 취소 / 복구 / 삭제 / 승격 행 작업, **Send Balance Reminder**(잔액 알림 보내기), 필터된 행의 CSV 내보내기(참가자 유형, 선택 항목, 결제 완료/전체/잔액, 질문 답변 포함). `RegistrationDetailDialog.tsx`는 `GET /:id`의 원장을 보여 주고, `PUT /:id`로 구성원과 선택 항목 수량을 편집하며, **Record Payment**(결제 기록), **Record Refund**(환불 기록), 그리고 결제별 **Refund**(게이트웨이)를 위해 `RegistrationPaymentDialog.tsx`를 엽니다. 이 기능은 서버와 맞추어 클라이언트 쪽에서 `Registrations Edit` 권한으로 제한됩니다. `RegistrationsPage.tsx`는 행사 목록을 클라이언트 쪽에서 예정과 지난 행사로 나눕니다(반복 행사는 RRULE에 더 늦은 날짜가 있으면 예정으로 유지됩니다).

모듈 간 조회(손님 교인 찾기 또는 생성, 이메일용 교회 정보 불러오기)는 모두 `getMembershipModuleGateway()`를 거칩니다. content 모듈은 membership 테이블을 직접 읽지 않습니다.

## 관련 문서

- [헌금](./giving.md) -- 이 기능이 재사용하는 게이트웨이 추상화, 제공자 레지스트리, 토큰화 모델
- [Content 엔드포인트](../api/endpoints/content.md) -- content 모듈의 REST 인터페이스
- [웹훅](../api/webhooks.md) -- `registration.created` 및 `registration.cancelled` 이벤트
- [모듈 구조](../api/module-structure.md) -- content 모듈이 서버 측에서 구성되는 방식
