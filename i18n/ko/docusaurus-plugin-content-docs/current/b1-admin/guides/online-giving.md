---
title: "가이드: 온라인 헌금 설정하기"
description: "B1 Admin에서 헌금 기금을 만들고, Stripe를 연결하고, 회원용 B1.church 웹사이트에 헌금 페이지를 추가하여 온라인 헌금을 설정하는 방법을 안내합니다."
---

# 온라인 헌금 설정하기

<div class="article-intro">

교회에서 온라인 헌금을 받는 데 필요한 모든 과정을 안내합니다. 헌금 기금 만들기, 결제 처리를 위한 Stripe 연결, 교인들과 헌금 페이지 공유하기까지 다룹니다. 이 과정을 마치면 회원들은 교회 웹사이트와 모바일 앱을 통해 온라인으로 헌금할 수 있게 됩니다.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- 관리자 권한이 있는 B1 Admin 계정 -- [역할 및 권한](../people/roles-permissions.md)을 참고하세요.
- Stripe 계정(필요하다면 [stripe.com](https://stripe.com)에서 무료로 만드세요).

</div>

## 1단계: 헌금 기금 만들기

기금은 헌금하는 사람이 선택할 수 있는 헌금 분류입니다. 헌금을 받으려면 최소 하나의 기금이 있어야 합니다.

헌금 분류를 설정하려면 [기금](../donations/funds.md) 가이드를 따르세요.

1. [이동 메뉴](../introduction.md#getting-around-with-the-jump-menu)에서 **Donations > Funds**를 선택하고 **Add Fund**를 클릭하세요.
2. 가장 자주 쓰는 기금을 만드세요(예: "일반 기금", "건축 기금", "선교").
3. 헌금이 연말 헌금 명세서에 포함되어야 하는 기금에는 **Tax Deductible**(세액 공제 대상)을 체크하세요. 온라인에서 헌금자가 선택할 수 있어야 하는 기금에는 **Visible to Donors**(헌금자에게 표시)를 체크된 상태로 두세요.
4. 원하면 각 기금에 **Description**(설명)을 추가하세요. 헌금자는 헌금 양식에서 기금 아래에 이 설명을 보게 됩니다.

:::tip
기금은 언제든지 더 추가할 수 있습니다. 가장 흔한 헌금 분류부터 시작하세요.
:::

## 2단계: Stripe 연결하기

Stripe가 모든 결제 처리를 담당합니다. Stripe 계정을 B1 Admin에 연결하면 헌금이 교회 은행 계좌로 입금됩니다.

Stripe를 연결하려면 [온라인 헌금 설정](../donations/online-giving-setup.md) 가이드를 따르세요.

1. Stripe 대시보드에 로그인하고 **Developers > API Keys**로 이동해 Publishable Key(공개 키)와 Secret Key(비밀 키)를 확인하세요.
2. B1 Admin에서 **Settings**로 이동하고, **Giving** 섹션의 **Edit**를 클릭한 다음 **Provider**를 **Stripe**로 설정하세요.
3. Publishable Key를 **Public Key**에, Secret Key를 **Secret Key**에 붙여넣고, **Currency**를 확인한 다음 **Save**를 클릭하세요.

B1은 헌금 제공업체로 **Kingdom Funding**, **Paystack**(아프리카의 교회용), 그리고 **PawaPay**(아프리카의 모바일 머니)도 지원합니다. 자세한 내용은 [온라인 헌금 설정](../donations/online-giving-setup.md)을 참고하세요.

:::warning
Stripe는 Secret Key를 한 번만 보여 줍니다. Stripe 대시보드를 떠나기 전에 복사해서 안전한 곳에 저장하세요. 잃어버리면 새 키를 생성해야 합니다.
:::

## 3단계: 웹사이트에 헌금 페이지 추가하기

헌금 페이지를 B1 웹사이트에 추가해 헌금을 쉽게 할 수 있도록 하세요.

[온라인 헌금 설정](../donations/online-giving-setup.md)과 [페이지 관리](../website/managing-pages.md) 가이드를 따라 다음을 진행하세요.

1. B1.church 사이트에 **Donation** 탭을 추가하거나(웹사이트 편집기에서 페이지에 **Donation** 요소를 추가하거나) 하세요.
2. 헌금 주소는 `https://yoursubdomain.b1.church/donate`가 됩니다.
3. 회원은 로그인하지 않고도 헌금할 수 있습니다(공개 페이지). 또는 로그인해서 저장된 결제 수단을 쓰거나 헌금 내역을 볼 수도 있습니다.
4. 특정 기금으로 헌금자를 바로 보내려면 **Donations > Funds**에서 해당 기금의 **Giving Link**를 클릭해 링크를 복사하세요(또는 QR 코드를 내려받으세요). 이 링크에는 기금과 금액이 미리 설정되어 있습니다. 헌금 페이지 자체로 연결되는 링크가 필요하면 Funds 페이지 상단의 **Giving Page Link**를 클릭하세요.
5. 두 대화상자 중 어느 곳에서든 **Start as a recurring gift**(정기 헌금으로 시작)를 체크하면, 양식이 **Recurring**(정기)으로 열립니다. 예를 들어 "매달 헌금하세요" 같은 호소에 사용할 수 있습니다([정기 헌금으로 시작하는 링크](../donations/online-giving-setup.md#links-that-start-on-a-recurring-gift) 참고).

## 4단계: 테스트 헌금하기

교인들에게 알리기 전에 모든 것이 제대로 작동하는지 확인하세요.

1. 작은 금액으로 테스트 헌금을 하여 처음부터 끝까지 흐름이 작동하는지 확인하세요.
2. B1 Admin에서 **Donations > Batches**로 이동해 헌금이 나타나는지 확인하세요.

:::tip
실제 결제 없이 확인하려면, 먼저 Stripe 테스트 키를 저장하고 교인들에게 알리기 전에 **Settings > Giving**에서 실제 키로 바꾸면 됩니다.
:::

## 5단계: 교인에게 알리기

교인들이 온라인으로 헌금할 수 있다는 사실을 알리세요.

1. 교회 웹사이트, 이메일 뉴스레터, 주보, 소셜 미디어에서 헌금 주소를 공유하세요.
2. 회원은 [B1 앱](../../b1-church/giving/index.md)을 통해서도 헌금할 수 있습니다. 헌금 기능이 앱에 내장되어 있습니다.

:::info
로그인한 회원은 결제 수단을 저장하고, 정기 헌금을 설정하고, 헌금 내역을 볼 수 있습니다. 로그인하지 않고 익명으로 헌금하는 것도 가능합니다.
:::

## 6단계: 지속적인 관리

헌금 기록을 최신으로 유지하고, 한 해 동안 보고서를 생성하세요.

1. 온라인 헌금은 자동으로 기록됩니다. 헌금이 동기화되지 않았을 때는 [누락된 헌금 가져오기](../donations/stripe-import.md)를 사용하여 Stripe 또는 Kingdom Funding 거래를 가져오세요. **Preview**를 클릭하여 누락된 항목을 확인한 다음 **Import Missing**을 클릭하세요.
2. [헌금 보고서](../donations/donation-reports.md)는 **Donations > Summary**에서 볼 수 있으며, 헌금 추세와 기금별 합계를 확인할 수 있습니다.
3. **Donations > Failed Gifts**에서 카드가 거절된 정기 헌금을 확인하세요. 헌금자가 결제 수단을 업데이트하면 **Retry**를 클릭하세요.
4. 헌금자의 세금 신고를 위해 [연말 헌금 명세서를 생성](../donations/giving-statements.md)하세요.

:::tip
매달 마감하기 전에 누락된 헌금 가져오기를 미리 보기로 실행하여 기록이 결제 게이트웨이와 맞는지 확인하세요. 전체 연말 절차는 [연말 보고서 가이드](./year-end-reports.md)를 참고하세요.
:::

## 완료되었습니다!

이제 교회에서 온라인 헌금을 받을 수 있습니다. 회원은 교회 웹사이트, B1 앱, 또는 웹 브라우저가 있는 모든 기기에서 헌금할 수 있습니다. 모든 헌금은 B1 Admin에 자동으로 기록됩니다.

## 관련 문서

- [기금](../donations/funds.md) — 헌금 분류 만들기 및 관리
- [헌금 설정 참조](../donations/giving-settings.md) — 모든 제공업체, 수수료, 명세서 항목(헌금자가 수수료를 부담하도록 하는 **Transaction Fee** 스위치 포함)
- [실패한 헌금](../donations/failed-gifts.md) — 정기 결제 카드가 거절되었을 때 일어나는 일
- [배치](../donations/batches.md) — 헌금을 그룹으로 정리하기
- [헌금 기록하기](../donations/recording-donations.md) — 현금과 수표 헌금을 직접 입력하기
- [누락된 헌금 가져오기](../donations/stripe-import.md) — 온라인 거래를 B1 Admin으로 가져오기
- [헌금 보고서](../donations/donation-reports.md) — 헌금 추세와 합계 보기
- [헌금 명세서](../donations/giving-statements.md) — 연말 세금 명세서 생성하기
- [헌금하기](../../b1-church/giving/making-donations.md) — B1.church와 B1 앱에서 회원이 헌금하는 방법
