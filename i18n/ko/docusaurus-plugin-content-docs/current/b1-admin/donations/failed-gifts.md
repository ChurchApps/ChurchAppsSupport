---
title: "실패한 헌금"
description: "B1 Admin에서 결제 게이트웨이가 수금하지 못한 정기 및 일회성 은행 헌금을 찾고, 재시도하며, 헌금자가 받는 알림 이메일을 확인하고, 실패한 게이트웨이 이벤트를 정리하세요."
---

# 실패한 헌금

<div class="article-intro">

헌금자의 예약된 헌금이 청구되지 못하거나 일회성 은행 헌금이 반환되면(만료된 카드, 거절된 결제, 잔액 부족 등) B1은 이를 조용히 버리지 않고 실패한 헌금으로 기록합니다. **Failed Gifts** 페이지에 이 헌금들이 한곳에 모이므로, 청구를 다시 시도하거나 헌금자에게 후속 연락을 할 수 있습니다. 헌금이 미납된 동안에는 B1이 교회를 대신해 헌금자에게 이메일을 보냅니다.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- **Failed Gifts**를 열려면 **View Donations** 권한이 필요하고, **Retry**를 사용하려면 **Edit Donations** 권한이 필요합니다.
- 실패한 청구는 게이트웨이의 웹훅(Stripe 또는 Kingdom Funding)을 통해 보고됩니다. 교회가 이 기능이 생기기 전에 Stripe를 연결했다면, **Settings**를 열고 **Giving**에서 edit를 클릭한 뒤 **Save**를 한 번 눌러 웹훅을 새로 고치세요. Kingdom Funding의 경우, Kingdom Funding 관리 패널의 웹훅이 성공한 거래뿐 아니라 실패한 거래도 보내는지 확인하세요([온라인 헌금 설정](online-giving-setup.md#failed-recurring-gifts) 참고).

</div>

## 헌금이 여기에 나타나는 과정

Stripe나 Kingdom Funding이 정기 헌금을 수금하려다 실패할 때마다 그 사실을 B1에 알리고, B1은 그 시도에 대해 **Failed** 상태의 헌금을 저장합니다. 실패한 헌금은 일괄 처리 합계, Summary 대시보드, 기금 합계, 캠페인 진행률, 헌금 명세서에서 제외되므로, 보고서에는 실제로 들어온 돈만 집계됩니다. Stripe와 Kingdom Funding만 정기 청구 실패를 B1에 보고합니다. 은행 계좌에서 나온 일회성 헌금도 결제 후 은행이 거절하면 여기에 나타나며, 결제 단계에서 거절된 일회성 헌금은 기록으로 남지 않습니다. Kingdom Funding의 경우, B1이 실패한 청구가 어느 헌금자의 저장된 결제 수단인지 알 수 있을 때만 실패한 청구를 기록합니다. 헌금자가 없으면 이메일을 보낼 사람도, 다시 시도할 대상도 없기 때문입니다.

## 실패한 정기 헌금 페이지

[점프 메뉴](../introduction.md#getting-around-with-the-jump-menu)를 열고 **Donations**를 펼친 뒤 **Failed Gifts**를 클릭하세요(또는 **/donations/failed**로 이동하세요). 페이지 제목 아래의 부제목에는 목록 요약이 나타납니다. 예: "3 failed · $275 at risk"(실패 3건 · 위험 금액 $275). 헌금이 교회 통화가 아닌 다른 통화로 이루어졌다면, 금액은 교회 통화로 환산되어 표시됩니다.

각 행에는 다음이 표시됩니다.

- **Person** -- 헌금자입니다. 사람을 볼 수 있는 권한이 있다면 그 사람의 기록에 연결되며, 아니면 **Anonymous**로 표시됩니다.
- **Amount** -- 헌금을 시도한 통화로 표시된 금액입니다.
- **Date** -- 실패한 시도의 날짜입니다.
- **Gateway Message** -- 게이트웨이가 알려 준 사유입니다. 예를 들어 카드 발급사의 거절 메시지가 있습니다. 긴 메시지는 줄여서 표시되며, 마우스를 올리면 전체 내용을 읽을 수 있습니다.
- **Retry** -- **Edit Donations** 권한이 있는 사람에게 보이는 버튼이며, 게이트웨이가 재시도를 지원하는 경우(Stripe 또는 Kingdom Funding) 나타납니다.

처리할 항목이 없으면 페이지에 "No failed gifts."(실패한 헌금이 없습니다.)라고 표시됩니다.

## 청구 다시 시도하기

헌금자가 문제를 해결하면(B1.church에서 카드를 업데이트했거나, 여러분이 새 결제 수단을 추가했을 때 [헌금자의 결제 수단 관리](person-giving.md#managing-a-donors-payment-methods)를 참고하세요), 해당 행의 **Retry**를 클릭하세요. Stripe에서는 B1이 Stripe에 미결 인보이스를 다시 수금하도록 요청합니다. Kingdom Funding에서는 B1이 헌금자의 저장된 카드나 은행 계좌에서 헌금 금액을 한 번 청구합니다.

- 청구가 성공하면, 헌금의 상태가 **Complete**로 바뀌고 이 목록에서 사라지며, 다른 헌금과 같이 합계와 명세서에 포함됩니다.
- 청구가 다시 거절되면 행은 그대로 남고, 페이지 상단에 메시지가 나타납니다. "The retry was declined.  Ask the donor to update their payment method."(재시도가 거절되었습니다. 헌금자에게 결제 수단을 업데이트해 달라고 요청하세요.) 또는 게이트웨이 자체 오류 메시지가 표시됩니다.

상태가 여전히 **Failed**인 헌금만 재시도할 수 있으며, 그 재시도를 지원하는 게이트웨이를 통해서만 가능합니다. 이 페이지에서는 금액이나 결제 수단을 바꿀 수 없습니다. 헌금자의 정기 헌금 자체는 사람 기록의 **Recurring** 아래에서 편집합니다.

## 헌금자가 받는 알림 {#what-the-donor-receives}

B1은 헌금자의 사람 기록에 있는 이메일 주소로 자동으로 이메일을 보내므로, 보통 첫 실패에 대해서는 직접 연락할 필요가 없습니다.

| 시점 | 이메일 |
|------|-------|
| 청구가 실패한 날 | "We couldn't process your recurring gift" (정기 헌금을 처리할 수 없었습니다) |
| 3일 뒤, 여전히 미납인 경우 | "Your recurring gift still hasn't gone through" (정기 헌금이 아직 처리되지 않았습니다) |
| 7일 뒤, 여전히 미납인 경우 | "Last reminder about your recurring gift" (정기 헌금에 대한 마지막 안내) |

각 이메일의 제목은 "Your Recurring Donation Needs Attention"(정기 헌금에 확인이 필요합니다)이며, 금액과 시도한 날짜를 알려 주고, 은행이나 카드 발급사가 결제를 거절했다고 설명합니다. 그리고 헌금자의 **Giving** 페이지를 여는 **Update your payment method**(결제 수단 업데이트) 링크가 있으며, 이 페이지는 교회의 B1.church 사이트에 있습니다. 각 알림은 실패한 헌금 하나당 한 번만 발송됩니다. 이메일 주소가 없는 헌금자는 아무 알림도 받지 못하므로, **Gateway Message**를 확인하고 다른 방법으로 연락하세요.

Stripe가 자체 재시도를 모두 마치고 정기 헌금을 취소하면, 헌금자는 "Your Recurring Donation Was Canceled"(정기 헌금이 취소되었습니다)라는 이메일을 한 번 더 받습니다. 이 이메일은 더 이상 청구가 이루어지지 않으며, 다시 설정할 수 있다고 안내합니다. 여러분이나 헌금자가 의도적으로 정기 헌금을 취소한 경우에는 이메일이 발송되지 않습니다.

:::tip
**Recurring gift · Created** [워크플로 트리거](../serving/workflows.md#triggers)를 사용하면, 헌금자가 새 일정을 설정했을 때 후속 관리 보드에 추가할 수 있습니다. 반복된 실패 후 취소된 헌금이 새 헌금으로 대체되었는지 확인하기에 좋은 방법입니다.
:::

## 일괄 처리 페이지의 실패한 게이트웨이 이벤트 {#failed-gateway-events-on-the-batches-page}

실패한 헌금과는 별도로, B1은 결제 게이트웨이가 보고한 문제 이벤트의 기록을 보관합니다. 이벤트가 있으면 **Donations > Batches**의 상단에 **Failed events (2)** 버튼이 나타납니다. 숫자는 아직 해결됨으로 표시되지 않은 이벤트 수입니다. 버튼을 클릭하면 일괄 처리 목록 아래의 **Failed Donations** 패널을 보이거나 숨길 수 있습니다.

각 이벤트에는 이벤트 유형과 날짜, 관련된 **Person**(사람을 볼 수 있는 권한이 있으면 연결됨), **Event** 이름(제공자가 지원하는 경우 게이트웨이 대시보드의 이벤트로 연결됨), 그리고 게이트웨이의 **Message**가 표시됩니다. 이벤트를 처리했으면 **Mark as Resolved**(해결됨으로 표시)를 클릭하세요. 항목이 빨간색에서 일반 텍스트로 바뀌고 미해결 개수에서 빠집니다. 다시 열려면 **Mark as Unresolved**(미해결로 표시)를 클릭하세요. 이 변경을 저장하려면 **Edit Donations** 권한이 필요합니다.

## 보류 중인 헌금

은행(ACH) 헌금은 정산되는 데 며칠이 걸립니다. Stripe가 기다리는 동안 헌금은 일괄 처리에 **Pending**(보류 중) 배지와 주황색 금액으로 표시되며, 이미 일괄 처리 합계에 포함됩니다. 결제가 정산되면 여러분이 따로 조치하지 않아도 **Complete**로 바뀝니다. 은행이 거부하면 실패한 헌금이 되며, 이 페이지에 나타납니다.

## 관련 문서

- [온라인 헌금 설정](online-giving-setup.md) -- Stripe 또는 Kingdom Funding을 연결하고 웹훅을 설정합니다.
- [사람 기록의 헌금](person-giving.md) -- 헌금자의 정기 헌금이나 결제 수단을 변경합니다.
- [헌금 일괄 처리](batches.md) -- **Failed events** 패널이 있는 곳입니다.
- [헌금 기록하기](recording-donations.md#gift-statuses) -- 헌금의 **Pending**, **Refunded**, **Failed** 상태가 무엇을 뜻하는지 설명합니다.
