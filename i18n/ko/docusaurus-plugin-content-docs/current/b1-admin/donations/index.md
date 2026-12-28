---
title: "헌금"
description: "B1 Admin에서 교회의 헌금을 기록, 정리, 보고하세요. 배치, 기금, 캠페인부터 연말 명세서와 온라인 헌금까지 다룹니다."
---

# 헌금

<div class="article-intro">

B1 Admin의 헌금(Donations) 섹션은 교회 헌금을 관리하는 데 필요한 모든 것을 제공합니다. 주간 헌금 기록부터 연말 세금 명세서 생성까지, 모든 헌금 도구가 한곳에 정리되어 있어 교회 재정을 쉽게 파악할 수 있습니다.

</div>

## 하위 섹션

헌금 섹션에는 다음 페이지가 있습니다.

### 요약

**Summary** 페이지는 모든 헌금 활동을 시각적으로 보여 줍니다. 차트와 필터링된 보고서를 표시하여 교회 전체의 헌금 추세를 빠르게 볼 수 있습니다. 요약과 보고 도구에 대한 자세한 내용은 [헌금 보고서](donation-reports.md)를 참고하세요.

### 배치

**[배치(Batches)](batches.md)**는 헌금을 묶어 줍니다. 예를 들어 주일 헌금 시간에 모은 모든 수표와 현금을 하나로 묶을 수 있습니다. 각 배치는 헌금 건수와 총액을 추적하여 대조하기 쉽게 해 줍니다. 배치 집계가 끝나면 **Edit Donations** 권한이 있는 사람이 배치를 마감할 수 있으며, 그러면 집계 봉사자는 더 이상 그 배치를 바꿀 수 없습니다. **Enter Donations** 권한만 있는 봉사자는 열려 있는 배치를 보고, 열고, 그 안에 헌금을 입력할 수 있지만, 마감된 배치나 헌금 섹션의 나머지 부분은 볼 수 없습니다.

### 기금

**[기금(Funds)](funds.md)**은 헌금을 목적별로 분류합니다. 일반 기금, 건축 기금, 선교 기금 등이 흔한 예입니다. 각 기금을 세금 공제 대상으로 표시하거나, 그렇지 않게 표시할 수 있습니다.

### 캠페인

**[캠페인(Campaigns)](campaigns.md)**은 목표를 향한 모금 활동을 추적하며, 교인의 약정(pledge)과 캠페인 기금에 대한 실제 헌금을 함께 보여 줍니다.

### 헌금 명세서

**[헌금 명세서(Giving Statements)](giving-statements.md)** 페이지는 헌금자를 위한 연말 헌금 명세서를 생성합니다. 개별 CSV 파일을 내려받거나, 모든 명세서를 한꺼번에 인쇄할 수 있습니다.

### 실패한 헌금

**[실패한 헌금(Failed Gifts)](failed-gifts.md)**은 결제 게이트웨이가 수금하지 못한 정기 온라인 헌금을 나열합니다. 헌금자, 금액, 날짜, 게이트웨이의 메시지와 **Retry**(재시도) 버튼이 함께 표시됩니다. 헌금이 미납 상태인 동안 B1은 헌금자에게 이메일로 알려 줍니다.

### 누락된 헌금 가져오기

Stripe나 Kingdom Funding으로 온라인 헌금을 받는다면, **[누락된 헌금 가져오기(Import Missing Gifts)](stripe-import.md)** 도구로 게이트웨이는 받았지만 B1 Admin에는 기록되지 않은 헌금을 가져올 수 있으므로, 모든 정보가 한 시스템에 모입니다.

## 사람의 기록에서 헌금 보기

헌금 섹션 밖의 **People**에 있는 모든 사람 기록에는 **Donations** 카드가 있으며, 이 카드에는 올해의 헌금과 그 뒤에 있는 전체 헌금 보기가 포함됩니다. 전체 헌금 보기에서는 등록된 모든 헌금, 원하는 연도의 인쇄 가능한 **Statement**(명세서), **CSV** 내보내기, 헌금자를 대신하여 헌금하고 정기 헌금과 저장된 결제 수단을 관리하는 도구를 볼 수 있습니다. 자세한 내용은 [사람의 기록에서 헌금 보기](person-giving.md)를 참고하세요.

## 온라인 헌금

B1 Admin은 온라인 헌금을 받기 위해 **Stripe**, **Kingdom Funding**, **Paystack**, 그리고 **PawaPay**(모바일 머니)와 연동됩니다. 설정이 끝나면 교인은 B1.church 사이트를 통해 헌금할 수 있으며, 그 헌금은 자동으로 기록에 나타납니다. 시작하려면 [온라인 헌금 설정](online-giving-setup.md)을, **Settings > Giving** 아래 모든 항목에 대해서는 [헌금 설정 참조](giving-settings.md)를 참고하세요.

## 누가 무엇을 볼 수 있는지 {#who-can-see-what}

헌금 섹션에 대한 접근은 [역할 및 권한](../settings/roles-permissions.md)의 **Donations** 권한으로 제어됩니다.

| 페이지 또는 작업 | 필요한 권한 |
|----------------|-------------------|
| **Summary** 대시보드, **Funds** 목록, **Campaigns**, **Giving Statements** | **View Donation Summaries** |
| **Lapsed Givers** 보기, Giving Statements 페이지의 헌금 내역 | **View Donations** |
| **Batches** 목록 | **View Donation Summaries**. **Enter Donations**만 있으면 열려 있는 배치만 보이며, **Print** 또는 **Export**는 불가능 |
| 배치를 열고 그 헌금 보기 | **View Donations**, 또는 배치가 열려 있는 동안에는 **Enter Donations** |
| 기금의 상세 페이지, 기금의 **Giving Link**, 영수증 인쇄, 모든 배치 **Print** | **View Donations** |
| 배치 추가 및 열린 배치에 헌금 입력 | **Enter Donations**(또는 **Edit Donations**) |
| 배치 마감 또는 다시 열기, 배치 삭제, 기금 및 캠페인 편집, 약정 추가, 환불, **Log a gift**(헌금 기록), 헌금자를 대신하여 헌금 | **Edit Donations** |
| **Failed Gifts** 페이지 | **View Donations**. **Retry**에는 **Edit Donations** 필요 |
| **Import Missing Gifts** | **Edit Donations**. 교회의 제공업체가 Stripe 또는 Kingdom Funding이어야 함 |
| 사람 기록의 헌금 | **View Donations**. **Log a gift**에는 **Edit Donations** 필요 |
| **Settings > Giving** 및 **Giving privacy**(헌금 개인정보 보호) | **Edit Settings** |

**Enter Donations**는 있지만 **View Donation Summaries**가 없는 사람은 메뉴의 **Donations** 아래 **Batches**만 보고, 그중에서도 열려 있는 배치만 봅니다.

:::tip
B1 Admin의 헌금이 처음이라면, 먼저 [기금을 설정](funds.md)하고, [첫 배치를 만든](batches.md) 다음, 그 배치에 [헌금을 기록](recording-donations.md)하세요.
:::

## 다음 단계

- [헌금 기록하기](recording-donations.md) -- 배치에 헌금을 입력합니다.
- [사람의 기록에서 헌금 보기](person-giving.md) -- 한 헌금자의 내역, 명세서, 정기 헌금, 결제 수단
- [헌금 배치](batches.md) -- 헌금을 그룹으로 정리합니다.
- [기금 관리하기](funds.md) -- 헌금 분류를 설정하고 관리합니다.
- [캠페인 및 약정](campaigns.md) -- 모금 목표와 교인 약정을 추적합니다.
- [헌금 명세서](giving-statements.md) -- 헌금자를 위한 세금 명세서를 생성합니다.
- [온라인 헌금 설정](online-giving-setup.md) -- Stripe, Kingdom Funding, Paystack 또는 PawaPay를 연결합니다
- [헌금 설정 참조](giving-settings.md) -- Settings > Giving 아래 모든 항목
- [실패한 헌금](failed-gifts.md) -- 거절된 정기 결제를 재시도하고 헌금자에게 후속 연락을 합니다.
- [다중 통화 지원](multi-currency.md) -- 둘 이상의 통화로 된 헌금과 합계
- [누락된 헌금 가져오기](stripe-import.md) -- 온라인 거래를 가져옵니다.
- [헌금 보고서](donation-reports.md) -- 헌금 요약을 보고 필터링합니다.
