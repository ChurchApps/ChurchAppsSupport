---
title: "누락된 헌금 가져오기"
description: "B1 Admin에 기록되지 않은 Stripe 또는 Kingdom Funding 헌금을 가져옵니다. 먼저 미리 보기로 확인한 뒤 가져오며, 각 항목은 신규, 이미 가져옴, 건너뜀으로 표시됩니다."
---

# 누락된 헌금 가져오기

<div class="article-intro">

온라인 헌금을 Stripe 또는 Kingdom Funding으로 받는다면, 누락된 헌금 가져오기 도구를 사용해 결제 게이트웨이에는 들어왔지만 B1 Admin에는 기록되지 않은 헌금을 가져올 수 있습니다. 그러면 모든 헌금 데이터를 한곳에 모을 수 있습니다. 자동으로 동기화되지 않은 거래를 찾아낼 때 특히 유용합니다.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- [온라인 헌금 설정](online-giving-setup.md)을 완료하여 Stripe 또는 Kingdom Funding을 B1 Admin에 연결하세요. **Import Missing Gifts** 메뉴 항목과 배치 페이지의 링크는 교회의 헌금 게이트웨이가 Stripe 또는 Kingdom Funding일 때만, 그리고 헌금을 편집할 수 있는 사람에게만 나타납니다.
- 가져오려는 기간의 헌금이 Stripe 또는 Kingdom Funding 대시보드에 있는지 확인하세요.

</div>

## 작동 방식

가져오기 과정은 두 단계로 이루어집니다. 먼저 무엇이 가져와질지 미리 보고, 그다음 가져오기를 확인합니다. 이 시험 실행 방식 덕분에 데이터가 생성되기 전에 모든 내용을 검토할 수 있습니다.

## 거래 가져오기

1. **B1 Admin**에서 **Donations > Import Missing Gifts**로 이동하세요. (배치 페이지 상단의 **Import missing gifts**를 클릭해도 됩니다.)
2. **Import Missing Gifts** 페이지가 열립니다.
3. **Select Date Range**(기간 선택)에서 가져올 거래의 **Start Date**(시작일)와 **End Date**(종료일)를 설정하세요. 기간은 올해 1월 1일부터 오늘까지가 기본입니다.
4. **Preview**를 클릭해 시험 실행 검사를 하세요. 미리 보기에서 새 거래가 발견되기 전까지 **Import Missing**은 비활성화되어 있습니다. 어느 날짜든 바꾸면 미리 보기가 지워지므로, 새 기간을 먼저 미리 봐야 합니다.

:::info Stripe 가져오기가 거슬러 올라가는 범위
Stripe의 경우, 목록은 일회성 헌금에 대해 2026년 2월 1일까지 거슬러 올라갑니다. 정기 헌금은 최근 30일 정도만 가져올 수 있는데, Stripe가 B1에 필요한 기록을 그 기간만 보관하기 때문입니다. 더 오래된 정기 결제는 B1이 기록하지 않았더라도 **Skipped**로 표시됩니다. 따라서 교인 기록을 확인하고, 누락되었다면 [헌금을 직접 추가](recording-donations.md)하세요.
:::

## 미리 보기 검토하기

미리 보기에는 각 거래가 **Event ID**(Stripe 이벤트 또는 Kingdom Funding 거래 ID), **Type**(유형), **Amount**(금액), **Date**(날짜), **Status**(상태)와 함께 나열됩니다.

- **New**(신규) -- 이 거래는 아직 가져오지 않았으며, 진행하면 포함됩니다.
- **Already Imported**(이미 가져옴) -- 이 거래는 B1 Admin에 이미 있으며, 건너뜁니다. B1은 세 가지 방식으로 일치 여부를 확인합니다. 이벤트 또는 거래가 이미 처리되었거나, 거래 ID가 헌금 기록에 있거나(며칠 뒤에 정산되는 은행 헌금을 이렇게 인식합니다. **Notes**(비고) 열에 "Matched existing donation by transaction id"라고 표시됩니다), 또는 금액, 날짜, 헌금자가 같은 헌금 기록이 이미 있는 경우입니다("Matched existing donation by amount/date/person").
- **Skipped** -- 이 거래는 가져오지 않습니다. **Notes** 열에 이유가 나옵니다:
  - "Subscription event - handled by invoice.paid" (Stripe만 해당): 이 결제는 정기 헌금에 속합니다. Stripe는 이런 결제를 두 번 보고합니다. 한 번은 charge로, 한 번은 결제 완료된 invoice로 보고하며, B1은 invoice를 기록합니다.
  - "Refunded in Stripe - not imported" 또는 "Disputed in Stripe - not imported": 금액의 일부 또는 전부가 환불되었거나, 헌금자의 은행이 이의를 제기한 경우입니다. 헌금의 일부가 집계되어야 한다면 [직접 추가](recording-donations.md)하세요.
  - "Event registration payment": 이 결제는 헌금이 아니라 행사 등록비입니다.

실패한 결제는 목록에 전혀 나타나지 않습니다.

맨 위의 요약에는 이벤트의 **Total**(전체) 개수와 **New**(신규), **Already Imported**(이미 가져옴), **Skipped**(건너뜀) 개수가 표시됩니다. 이벤트를 읽을 수 없는 경우 **Errors**(오류) 개수가 나타나고, 해당 이벤트 행의 **Notes** 열에 메시지가 표시됩니다.

:::info
미리 보기 단계에서는 어떤 기록도 만들지 않습니다. 확정하기 전에 무엇이 일어날지 확인할 수 있도록 하는 읽기 전용 검사입니다.
:::

## 가져오기 완료하기

1. 미리 보기 결과와 요약 합계를 검토하세요.
2. **Import Missing**을 클릭하면 **New**로 표시된 모든 거래를 가져옵니다.
3. 가져오기가 끝나면 목록이 **Import Results**(가져오기 결과)로 바뀝니다. 추가된 각 거래에는 **Imported**(가져옴)가 표시되며, 요약에는 **Imported** 개수가 추가됩니다. 저장할 수 없었던 거래에는 **Error**(오류)와 함께 **Notes**에 이유가 표시되며, 나머지 거래는 계속 가져옵니다.

가져온 헌금은 Stripe 고객 또는 Kingdom Funding 저장 결제 수단에 연결된 사람에게 기록됩니다(연결된 사람이 없으면 익명으로 기록되며, 나중에 헌금자를 지정할 수 있습니다). 현재 배치에 들어가며, **Entered by**(입력자) 이름은 없습니다. Kingdom Funding 헌금은 헌금자에게 정기 헌금이 있으면 그 정기 헌금의 기금으로 가고, 없으면 일반 기금으로 갑니다.

## 누락된 헌금 가져오기 사용 팁

- 가져오기를 정기적으로(매주 또는 매월) 실행해 기록을 최신으로 유지하세요.
- 거래가 **Already Imported**로 표시되면, B1 Admin에 이미 일치하는 기록이 있다는 뜻이므로 별도로 조치할 필요가 없습니다.
- 특정 거래를 찾고 있다면 날짜 범위 필터를 사용해 특정 기간에 집중하세요.

:::tip
가져온 뒤에는 [배치](batches.md) 페이지에서 가져온 헌금이 올바르게 나타나는지, 그리고 합계가 Stripe나 Kingdom Funding 대시보드의 금액과 맞는지 확인하세요.
:::

## 다음 단계

- [헌금 보고서](donation-reports.md)에서 가져온 거래를 다른 헌금 데이터와 함께 검토하세요.
- 정확한 [헌금 명세서](giving-statements.md)를 위해 가져온 헌금이 올바른 [기금](funds.md)에 배정되었는지 확인하세요.
