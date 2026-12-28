---
title: "Webhooks"
description: "B1 Admin에서 실시간 웹훅을 설정하세요. 엔드포인트를 등록하고, 이벤트를 선택하며, HMAC 서명을 검증하고, 재시도를 처리하며, 실패한 페이로드를 다시 전송합니다."
---

# Webhooks

<div class="article-intro">

Webhooks를 사용하면 교회가 실시간 알림을 제3자 도구로 보낼 수 있습니다. 자동화 플랫폼(Zapier, n8n), CRM, 회계 시스템, 또는 HTTP POST를 받을 수 있는 모든 도구가 해당합니다. B1에서 사람, 그룹, 가구가 바뀌면 B1은 그 이벤트를 구독한 모든 URL로 서명된 JSON 페이로드를 보냅니다.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- **Edit Church Settings** 권한이 있는 교회 관리자가 웹훅을 등록하고 관리합니다
- 받는 엔드포인트는 공개 주소에서 **HTTPS**로 접근할 수 있어야 합니다
- 서명 비밀 키를 안전하게 보관할 방법을 마련하세요. 비밀 키는 한 번만 표시됩니다

</div>

## 개요 {#overview}

웹훅은 **발신** 방식만 지원합니다. B1이 여러분의 엔드포인트를 호출하며, 여러분이 B1을 호출하지는 않습니다. 각 웹훅은 교회별 구독으로, 대상 URL, 서명 비밀 키, 구독한 이벤트 목록으로 구성됩니다.

전송에는 **내구성 있는 아웃박스**를 사용합니다. 구독한 이벤트가 발생하면 B1은 전송 행을 기록하고, 백그라운드 작업기가 약 1분 안에 POST합니다. 전송이 실패하면 지수 백오프로 재시도합니다. 전송이 느리거나 엔드포인트가 잠시 다운되어도 데이터는 유실되지 않습니다.

워크플로 단계의 **Call Webhook**(웹훅 호출) 동작은 별개의 더 간단한 방식입니다. 서명되지 않은 POST 한 번을 보내며, 재시도도 전송 기록도 없습니다. [웹훅 호출하기](../../b1-admin/serving/workflows.md#calling-a-webhook)를 참조하세요.

## 웹훅 등록하기 {#registering-a-webhook}

### B1Admin에서 {#in-b1admin}

**Settings → Developer → Webhooks → New Webhook**(설정 → 개발자 → 웹훅 → 새 웹훅)으로 이동합니다. 이름, 페이로드 URL을 입력하고 구독할 이벤트를 고릅니다. 저장하면 **서명 비밀 키가 한 번만 표시됩니다**. 바로 복사해서 연동 프로그램에 보관하세요. 다시는 표시되지 않습니다(나중에 교체할 수는 있지만, 원래 값을 다시 조회할 수는 없습니다).

### API로 {#via-the-api}

모든 엔드포인트는 Membership 모듈의 기본 경로 `/membership/webhooks` 아래에 있으며, `Settings / Edit` 권한이 있는 교회 관리자의 JWT 또는 **`settings:write` 범위로 발급한 [API 키](./api-keys.md)** 중 하나가 필요합니다. 같은 경로가 둘 다 받습니다. 덕분에 Zap을 켤 때 Zapier가 교회를 대신해 웹훅을 등록할 수 있습니다.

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

생성 응답에만 `secret`이 포함됩니다. 다른 응답에는 포함되지 않습니다.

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

| 메서드와 경로 | 용도 |
|---|---|
| `GET /membership/webhooks` | 교회의 웹훅 목록을 조회합니다(비밀 키는 제외) |
| `GET /membership/webhooks/events` | 유효한 이벤트 이름의 목록을 `{ groups, all }` 형식으로 조회합니다 |
| `GET /membership/webhooks/:id` | 웹훅 하나를 조회합니다 |
| `POST /membership/webhooks` | 생성(`id` 없음) 또는 수정(`id` 있음) |
| `POST /membership/webhooks/:id/regenerate-secret` | 서명 비밀 키를 교체합니다. 새 값은 한 번만 반환됩니다 |
| `DELETE /membership/webhooks/:id` | 웹훅을 삭제합니다 |
| `GET /membership/webhooks/:id/deliveries` | 웹훅의 최근 전송 시도 목록을 조회합니다 |
| `GET /membership/webhooks/deliveries/:deliveryId` | 전송 하나의 전체 페이로드와 응답을 조회합니다 |
| `POST /membership/webhooks/deliveries/:deliveryId/redeliver` | 전송을 다시 대기열에 넣습니다 |

## 이벤트 목록 {#event-catalog}

이벤트 이름은 `{entity}.{action}` 형식을 따릅니다. 최신 목록은 `GET /membership/webhooks/events`로 조회하세요.

| 이벤트 | 발생 시점 |
|---|---|
| `person.created` | 사람이 추가될 때 |
| `person.updated` | 사람 기록이 변경될 때 |
| `person.destroyed` | 사람이 삭제될 때(등록된 이메일이 있었다면 페이로드에 `email`도 포함됩니다) |
| `household.created` | 가구가 추가될 때 |
| `household.updated` | 가구가 변경될 때 |
| `household.destroyed` | 가구가 삭제될 때 |
| `group.created` | 그룹이 추가될 때 |
| `group.updated` | 그룹이 변경될 때 |
| `group.destroyed` | 그룹이 삭제될 때 |
| `group.member.added` | 사람이 그룹에 추가될 때 |
| `group.member.removed` | 사람이 그룹에서 제거될 때 |
| `group.member.requested` | 승인이 필요한 그룹에 가입을 요청할 때(페이로드에 `groupName`과 `personName`이 포함됩니다) |
| `donation.created` | 헌금이 수동 입력 또는 온라인으로 기록될 때. 처음부터 `pending` 상태인 헌금은 `pending` 상태로 처음 기록될 때 한 번 발생하며, 정산되면 `donation.completed`가 뒤따릅니다 |
| `donation.updated` | 헌금 기록을 수정하고 저장할 때. 결제 게이트웨이가 보고한 상태 변경은 이 이벤트를 발생시키지 않습니다 |
| `donation.completed` | 대기 중이던 헌금이 정산되거나, 실패한 헌금이 재시도로 결제될 때. 헌금당 한 번 발생. 기록 시점에 이미 완료된 헌금은 `donation.created`만 발생 |
| `donation.refunded` | 헌금의 전부 또는 일부가 B1에서 또는 이를 보고하는 게이트웨이(Stripe, PayPal, Paystack; Kingdom Funding은 취소만 보고, PawaPay는 B1에서 시작한 환불만 보고)에서 환불됨. 환불마다 한 번 발생. `refundAmount`는 이번 환불로 돌려준 금액. 부분 환불 후에도 `status`는 `complete`로 남고 `amount`는 남은 금액. 전액 환불 후 `status`는 `refunded`이고 `amount`는 지급되었던 금액 |
| `subscription.created` | 헌금자가 정기 헌금을 시작함(페이로드에 `amount`, `interval`, `subscriptionFunds` 포함) |
| `subscription.cancelled` | 정기 헌금이 중단됨: 헌금자 또는 직원이 B1에서 취소했거나, 이를 보고하는 게이트웨이(Stripe, PayPal, Paystack)에서 종료됨. 페이로드에는 `subscriptionFunds`가 포함됨. 일시 중지는 이 이벤트를 발생시키지 않음 |
| `attendance.recorded` | 방문이 기록될 때(수동 입력 또는 체크인) |
| `attendance.checkout` | 체크인한 사람이 키오스크에서 체크아웃될 때(페이로드에 `checkoutTime`과 `checkedOutBy`가 포함됩니다) |
| `session.created` | 새 출석 세션이 만들어질 때(수동 또는 첫 체크인 때 자동) |
| `form.submission.created` | 양식이 제출될 때 |
| `event.created` | 캘린더 행사가 추가될 때 |
| `event.updated` | 캘린더 행사가 수정될 때 |
| `event.destroyed` | 캘린더 행사가 삭제될 때 |
| `registration.created` | 누군가 행사에 등록할 때(페이로드에 등록의 `members`가 포함됩니다) |
| `registration.cancelled` | 회원 또는 스태프가 등록을 취소할 때. 등록마다 한 번만 발생하며, 취소된 등록을 복구할 때는 다시 발생하지 않습니다 |
| `list.member.added` | 사람이 저장된 사람 목록에 들어갈 때(페이로드에 `listName`과 `personName`이 포함됩니다) |
| `list.member.removed` | 사람이 저장된 사람 목록에서 나갈 때 |

## 페이로드 형식 {#payload-format}

모든 전송은 JSON 본문과 다음 헤더를 가진 HTTP `POST`입니다.

| 헤더 | 설명 |
|---|---|
| `Content-Type` | 항상 `application/json` |
| `X-B1-Event` | 이벤트 이름(예: `person.created`) |
| `X-B1-Delivery-Id` | 이 전송 시도의 고유 ID이며, 중복 제거에 사용합니다 |
| `X-B1-Signature` | 원시 본문의 HMAC-SHA256 서명(아래 참조) |
| `X-B1-Timestamp` | 요청을 보낸 시각의 Unix 에포크 초 |
| `User-Agent` | `B1-Webhooks/1.0` |

본문은 변경된 리소스를 작은 봉투(envelope)로 감쌉니다.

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

`*.destroyed` 이벤트의 `data`에는 삭제된 레코드의 `id`와 `churchId`만 들어 있습니다. `person.destroyed`는 삭제된 사람에게 이메일이 있었다면 `email`도 함께 담습니다.

다른 레코드를 ID로 참조하는 이벤트의 페이로드에는 이벤트가 발생할 때 조회한 사람이 읽을 수 있는 이름도 들어 있습니다: 그룹 구성원 이벤트의 `personName`과 `groupName`, 출석, 헌금, 정기 헌금, 목록 구성원 이벤트의 `personName`, `session.created`의 `groupName`, `form.submission.created`의 `formName`(제출이 사람과 연결되어 있으면 `personName`도 포함). `personName`이 추가되는 곳에는 사람의 이메일 주소가 등록되어 있다면 `personEmail`도 함께 추가됩니다. `form.submission.created`에는 양식에 입력된 이름(없으면 이메일)인 `submitterName`도 포함됩니다.

## 연결 도구 유형 {#connector-types}

기본 전송 형식은 위의 JSON 봉투입니다. `connectorType: "standard"`입니다. [Slack과 Discord](/docs/b1-admin/integrations/slack-discord)의 경우 같은 웹훅 엔진이 대신 채팅 형식의 메시지를 보내며, 이 서비스들은 그 형식을 그대로 받습니다.

| `connectorType` | 보내는 본문 | 사용할 때 |
|---|---|---|
| `"standard"`(기본값) | `{event, churchId, occurredAt, data}` 봉투, 서명됨 | 직접 연동을 작성하거나, Zapier 또는 자체 서버를 가리킬 때 |
| `"slack"` | `{ "text": "💝 New donation: $50.00 from Jordan Rivera" }` | Slack Incoming Webhook URL로 바로 보낼 때 |
| `"discord"` | `{ "content": "💝 New donation: $50.00 from Jordan Rivera" }` | Discord 채널 웹훅 URL로 바로 보낼 때 |
| `"mailchimp"` | 해당 없음. 연결 도구가 Mailchimp API를 직접 호출합니다 | 호스팅할 URL 없이 [대상자 동기화](/docs/b1-admin/integrations/services/mailchimp)를 원할 때 |

연결 도구 유형은 웹훅 편집기의 **Connector Type** 드롭다운에서 설정하거나, `POST /membership/webhooks` 본문의 `connectorType`으로 설정합니다. Slack과 Discord 전송에도 서명 헤더 `X-B1-Signature`는 여전히 보내지며, 두 서비스는 이를 무시하므로 문제가 없습니다. 그래서 나중에 웹훅을 `standard`로 되돌릴 때 다시 서명할 필요가 없습니다.

Slack과 Discord는 본문 형태만 바꾸는 방식입니다. 엔진은 여전히 교회가 제공한 URL로 POST합니다. `mailchimp`는 처음으로 HTTP 교환을 직접 담당하는 연결 도구입니다. 이벤트마다 Mailchimp API에 인증된 upsert, 보관, 태그 요청을 보내며(`MailchimpConnector.deliver`), 인증 정보(`{apiKey, audienceId}`)는 `webhooks.connectorConfig`에 AES로 암호화되어 저장되고 API를 통해서는 쓰기만 가능합니다. Mailchimp 웹훅은 사람, 그룹 구성원, 목록 구성원 이벤트만 받을 수 있으며, 저장 경로는 받기 전에 Mailchimp에서 키와 대상자를 확인합니다. 전송 행에는 표준 봉투가 저장되므로, 전송 기록에서 B1이 본 내용과 Mailchimp의 응답을 함께 볼 수 있습니다. 매핑되지 않은 상황(이메일이 없는 사람, 매핑이 없는 이벤트)은 재시도를 소모하지 않고 `Skipped:` 응답 본문과 함께 성공으로 완료됩니다.

## 테스트 전송 {#test-deliveries}

모든 웹훅 편집기에는 **Send Test Event**(테스트 이벤트 보내기) 버튼이 있으며, 해당 API 호출은 `POST /membership/webhooks/:id/test`입니다. 테스트 경로는 구독한 첫 번째 이벤트(또는 요청 본문의 선택 항목 `event`에 지정한 구독 이벤트)에 대한 합성 페이로드를 만듭니다. 이 페이로드를 실제 서명 전송 경로(Slack과 Discord의 경우 `formatForConnector`도 거쳐서)로 동기적으로 보내고, `responseStatus`와 `responseBody`를 포함한 전송 행을 반환합니다. 실제로 연동을 켜기 전에 연결과 서명 처리를 확인하는 데 사용하세요. `mailchimp` 웹훅의 테스트는 합성 이벤트를 보내는 대신 저장된 인증 정보를 Mailchimp API로 확인합니다(합성 이벤트는 교회의 실제 대상자에 가짜 구독자를 남기게 되므로). 그리고 행을 만들지 않고 전송 형태의 결과를 반환합니다.

## 서명 검증 {#verifying-signatures}

페이로드를 신뢰하기 전에 항상 `X-B1-Signature`를 검증하세요. 서명은 `sha256=`에 이어, 서명 비밀 키로 **원시 요청 본문**에 대해 계산한 HMAC-SHA256의 16진수 값입니다. 파싱된 JSON을 다시 직렬화하지 말고, 받은 바이트 그대로 계산하세요.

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

서명이 맞지 않는 요청은 모두 거부하세요. 재생 공격의 범위를 줄이려면 `X-B1-Timestamp`가 몇 분 이상 지난 요청도 거부할 수 있습니다.

## SDK 지원 {#sdk-support}

Node.js에서는 `@churchapps/integration-sdk`가 타입이 있는 검증기와 Express 미들웨어를 제공합니다. 이 미들웨어는 원시 본문 캡처, 서명 확인, 봉투 파싱을 대신 처리합니다.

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

SDK는 Express가 아닌 런타임(서버리스 함수, Fastify 등)을 위해 `WebhookVerifier.verify(secret, rawBody, signatureHeader)`도 제공합니다. 자세한 내용은 npm의 패키지를 참조하세요.

## 전송과 재시도 {#delivery--retries}

엔드포인트는 가능한 한 빨리 `2xx` 상태를 반환해야 합니다. 이상적으로는 작업을 처리한 뒤가 아니라 작업을 대기열에 넣은 뒤에 응답하세요. `2xx`가 아닌 응답, 연결 실패, **10초**를 넘는 응답은 모두 실패한 전송으로 간주합니다.

실패한 전송은 지수 백오프로 재시도합니다. **약 11일 동안 16번 시도**합니다. 간격은 1분에서 시작해 몇 시간, 하루, 2일로 늘어나며, 마지막 시도 전에는 3일 간격이 됩니다(`WebhookRetryPolicy.ts`의 일정을 모두 더하면 약 11일입니다). 16번째 시도가 실패하면 전송은 `exhausted`로 표시되며 포기됩니다.

전송은 **최소 한 번(at-least-once)** 보장입니다. 엔드포인트가 성공했지만 응답이 유실되는 경우처럼, 같은 전송이 두 번 도착할 수 있습니다. `X-B1-Delivery-Id` 헤더로 중복을 제거하세요. 각 ID를 한 번만 처리하고, 같은 ID의 반복 요청은 아무 작업도 하지 않게 하세요.

### 자동 비활성화 {#auto-disabling}

웹훅이 **연속으로 세 번 `exhausted`** 전송을 만들면 B1이 자동으로 비활성화합니다. 엔드포인트를 고친 뒤, B1Admin에서 웹훅을 다시 켜거나(또는 `"active": true`를 넣어 `POST /membership/webhooks`를 호출하세요).

## 점검과 재전송 {#inspecting--redelivering}

B1Admin의 웹훅 편집기에는 **Recent Deliveries**(최근 전송) 표가 있습니다. 이벤트, 상태, 시도 횟수, 응답 코드, 시각이 표시됩니다. 행을 선택하면 보낸 전체 페이로드와 돌아온 응답을 볼 수 있습니다.

**Redeliver**(재전송)를 사용하면 과거 전송을 원래 페이로드 그대로 다시 대기열에 넣을 수 있습니다. 엔드포인트의 버그를 고친 뒤나, 엔드포인트가 다운되어 놓친 이벤트를 다시 채울 때 유용합니다.

## URL 요구 사항 {#url-requirements}

웹훅 URL은 교회가 제공하므로, B1은 서버 측 요청 위조(SSRF)를 막는 장치를 적용합니다. 웹훅 URL은 등록할 때 거부되며, 모든 전송 전에도 다시 확인됩니다. 다음 중 하나에 해당하면 거부됩니다.

- **`https`**를 사용하지 않는 경우
- `localhost`, `.local` / `.internal` 호스트 이름을 가리키는 경우
- **사설, 루프백, 링크 로컬, 클라우드 메타데이터** IP 주소로 해석되는 경우

엔드포인트는 공개적으로 접근 가능한 HTTPS 서비스여야 합니다.
