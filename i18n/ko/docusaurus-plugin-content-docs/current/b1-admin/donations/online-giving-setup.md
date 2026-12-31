---
title: "온라인 헌금 설정"
description: "Stripe, Kingdom Funding, Paystack, 또는 PawaPay를 B1 Admin에 연결하면 회원이 B1.church 사이트에서 온라인으로 헌금할 수 있고, 헌금 기록이 자동으로 동기화됩니다."
---

# 온라인 헌금 설정

<div class="article-intro">

B1 Admin은 **Stripe**, **Kingdom Funding**, **Paystack**(아프리카의 교회용), 그리고 **PawaPay**(아프리카의 모바일 머니)와 연동되어, 회원이 B1.church 사이트를 통해 온라인으로 헌금할 수 있게 합니다. 설정이 끝나면 온라인 헌금이 수기로 입력한 헌금과 함께 헌금 기록에 자동으로 나타나므로, 모든 내용을 한 시스템에서 관리할 수 있습니다.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- 헌금자가 헌금의 용도를 지정할 수 있도록 [헌금 기금](funds.md)을 설정하세요.
- [stripe.com](https://stripe.com)에서 Stripe 계정을 만들고 활성화하세요(테스트 모드를 해제하세요).
- B1 Admin 로그인 정보를 준비하세요.

</div>

## Stripe 설정하기

1. 아직 계정이 없다면 [stripe.com](https://stripe.com)에서 계정을 만드세요. **계정을 활성화**하고 테스트 모드를 해제해야 합니다.
2. Stripe에서 **Developers > API Keys**로 이동하세요.
3. **Publishable Key**를 복사하세요.
4. [B1 Admin](https://admin.b1.church/)에 로그인하세요.
5. **Settings**로 이동해 **Giving** 섹션을 여세요.
6. **Giving** 섹션에서 **Edit**를 클릭하세요.
7. **Provider**를 **Stripe**로 설정하세요.
8. Publishable Key를 **Public Key** 항목에 붙여 넣으세요.
9. Stripe로 돌아가 **Secret Key**를 표시하세요(한 번만 볼 수 있으므로 백업해 두세요).
10. Secret Key를 **Secret Key** 항목에 붙여 넣고 **Save**를 클릭하세요.

:::warning
Stripe Secret Key는 한 번만 표시됩니다. Stripe 대시보드를 벗어나기 전에 안전한 곳에 복사해 두세요. 잃어버리면 새 키를 생성해야 합니다.
:::

:::info
교회 설정을 편집할 수 있는 모든 사람은 온라인 헌금이 설정되거나 계정이 바뀔 때 이메일을 받습니다. [헌금 설정 변경 시 이메일](giving-settings.md#change-alerts)을 참고하세요.
:::

## 통화 선택하기 {#choosing-your-currency}

Stripe를 제공자로 선택하면, API 키 옆에 **Currency** 드롭다운이 나타납니다. Stripe 계정의 정산 통화와 같은 통화를 고르면 헌금이 올바르게 청구됩니다.

아직 통화를 저장하지 않았다면, 드롭다운은 미국 달러가 아니라 가입 시 입력한 교회 소재 국가의 통화로 시작합니다. 저장하기 전에 Stripe 계정과 맞는지 확인하세요.

교회가 온라인 헌금을 받지 않는다면 **Provider**를 **None**으로 두고 그래도 **Currency**는 고르세요. 이 경우 목록에는 모든 통화가 나오며, "The currency your church records gifts in."(교회가 헌금을 기록하는 통화)이라는 안내가 표시됩니다. 일괄 처리(batch)에서 직접 입력한 헌금은 이 통화로 기록되며, 헌금 합계도 이 통화로 표시됩니다.

지원되는 통화에는 USD, EUR, GBP, CAD, AUD, INR, JPY, SGD, HKD, SEK, NOK, DKK, CHF, MXN, BRL, PHP가 있습니다. 계정의 기본 통화는 [Stripe 대시보드](https://dashboard.stripe.com/settings/currencies)에서 확인하거나 변경할 수 있습니다.

:::info
여기서 선택한 통화는 일회성 헌금, 정기 구독, 수수료 계산, 헌금 보고서에 사용됩니다. 나중에 통화를 바꾸면, 새 헌금과 구독에만 새 통화가 적용됩니다. 기존 정기 헌금은 만들어졌을 때의 통화로 계속 진행됩니다.
:::

:::warning
Stripe 계정이 선택한 통화를 받을 수 있도록 설정되어 있는지 확인하세요. Stripe 계정이 선택한 통화를 지원하지 않으면 결제 단계에서 헌금이 실패합니다.
:::

## Apple Pay와 Google Pay

Stripe를 사용하는 교회는 공개 헌금 페이지에 Apple Pay와 Google Pay 버튼이 자동으로 표시됩니다. 일회성 헌금에서 헌금자가 기금과 금액을 고르면, 카드 입력란 위에 버튼이 나타납니다. 헌금자의 브라우저나 기기에 지갑이 설정되어 있을 때만 나타납니다. 정기 헌금은 여전히 카드나 은행 입력란을 사용합니다.

Google Pay는 따로 설정할 필요가 없습니다. Apple Pay는 헌금 페이지의 도메인을 Stripe에 등록해야 합니다. B1은 도메인에서 헌금 페이지가 처음 열릴 때 이를 자동으로 등록합니다. iPhone에서 Apple Pay 버튼이 보이지 않는다면, Stripe 대시보드의 **Settings > Payment method domains**를 확인하고 `yoursubdomain.b1.church`(또는 사용자 지정 도메인)이 목록에 있고 인증되었는지 확인하세요.

## 익명 헌금

공개 헌금 페이지의 헌금자는 **Give anonymously**를 체크할 수 있습니다. 익명 헌금은 헌금자와 연결되지 않은 채로 기록되며, 헌금자가 선택한 기금으로 들어가고, 일괄 처리와 보고서에는 **Anonymous**로 표시됩니다. 영수증을 보내려면 헌금자의 이메일이 여전히 필요하지만, 사람 기록은 만들어지지 않습니다. 익명 헌금은 일회성으로만 가능하며, 어떤 헌금 명세서에도 나타나지 않습니다.

## 실패한 정기 헌금 {#failed-recurring-gifts}

Stripe나 Kingdom Funding에서 정기 헌금 청구가 실패하면(예: 만료되었거나 거절된 카드), 실패한 청구가 **Donations > Failed Gifts** 아래에 헌금자, 금액, 날짜, 결제 게이트웨이가 알려 준 사유와 함께 나타납니다. 헌금자가 결제 수단을 업데이트한 뒤 **Retry**를 클릭하면 다시 청구를 시도합니다.

청구가 실패하면 B1은 헌금자에게도 이메일을 보냅니다. 여전히 결제되지 않았다면 3일과 7일 뒤에도 다시 보내며, B1.church에서 결제 수단을 업데이트할 수 있는 링크가 포함됩니다. 페이지, 이메일, 일괄 처리 페이지의 **Failed events** 패널에 대해서는 [실패한 헌금](failed-gifts.md)을 참고하세요.

:::info
Stripe를 이 기능이 생기기 전에 설정했다면, **Settings** > **Giving**을 열고 edit를 클릭한 뒤 **Save**를 한 번 클릭하세요. 그러면 Stripe 웹훅이 새로 고쳐져 실패한 청구가 B1에 보고됩니다. Kingdom Funding의 경우, Kingdom Funding 관리 패널의 웹훅이 성공한 거래뿐 아니라 실패한 거래도 보내는지 확인하세요.
:::

## 카드 분쟁 패소(Stripe)

헌금자가 은행을 통해 카드 헌금에 이의를 제기했고, Stripe가 교회가 분쟁에서 **졌다**고 보고하면, B1은 헌금을 환불과 같이 **Refunded**로 표시합니다. 이 헌금은 헌금 명세서, 합계, 보고서에서 빠집니다. 교회가 이기거나 다른 방식으로 끝난 분쟁은 헌금을 원래 상태로 둡니다.

:::info
교회가 2026년 11월 이전에 Stripe를 설정했다면, **Settings** > **Giving**을 열고 edit를 클릭한 뒤 **Save**를 한 번 클릭하세요. 그러면 Stripe 웹훅이 새로 고쳐져 분쟁이 끝났을 때 B1에 알려집니다.
:::

## 정기 헌금이 사용하는 결제 수단

헌금자의 활성 정기 헌금이 어떤 저장된 카드나 은행 계좌로 청구되고 있는 동안에는, 그 결제 수단을 삭제할 수 없습니다. 삭제하려고 하면 "This payment method is used by a recurring gift. Move the gift to another payment method, then delete this one."(이 결제 수단은 정기 헌금에 사용 중입니다. 헌금을 다른 결제 수단으로 옮긴 뒤 이 결제 수단을 삭제하세요.)이라는 메시지가 표시됩니다. 이 제한은 회원뿐 아니라 헌금자의 결제 수단을 관리하는 직원에게도 적용됩니다. 먼저 정기 헌금을 편집해 다른 결제 수단을 사용하도록 하거나 헌금을 취소한 뒤, 이전 결제 수단을 삭제하세요.

이 확인은 Stripe, Kingdom Funding, Paystack에서 작동합니다. PayPal의 경우 B1은 어떤 결제 수단을 정기 헌금이 사용하는지 확인할 수 없으므로, 삭제는 이전과 같이 진행됩니다.

## B1.church 사이트에 헌금 페이지 추가하기

1. [b1.church](https://b1.church/)로 가서 로그인하세요.
2. **Settings** 아이콘을 클릭하세요.
3. **Add Tab**을 클릭하세요.
4. 유형으로 **Donation**을 고르세요.
5. 탭 이름(예: "Give")을 입력하고 **Save**를 클릭하세요.
6. 필요하면 탭 아이콘을 바꾸세요. 아이콘 검색에 "Giv"를 입력하면 헌금과 관련된 아이콘을 찾을 수 있습니다.

이제 헌금 페이지가 공개되었습니다. 회원은 `yoursubdomain.b1.church/donate`에서 헌금 페이지를 방문할 수 있습니다.

## 헌금 링크 공유하기 {#sharing-your-giving-link}

헌금 URL을 찾으려면 **B1 Admin**으로 가서 **Settings** 아이콘을 클릭하여 서브도메인을 확인하세요. 헌금 링크는 다음 형식입니다.

`https://yoursubdomain.b1.church/donate`

이 링크를 웹사이트, 이메일, 주보에 공유해서 회원들이 온라인으로 어디서 헌금하는지 알 수 있게 하세요. 헌금 양식 자체를 B1 밖에서 운영하는 웹사이트에 넣으려면 [B1을 자체 웹사이트에 삽입하기](../website/embedding.md)를 참고하세요.

**Donations > Funds** 상단의 **Giving Page Link**를 클릭하면 이 링크를 복사하거나 QR 코드(**Download PNG**)로 내려받을 수 있습니다.

### 기금과 금액이 미리 설정된 링크 {#links-with-a-preset-fund-and-amount}

특정 기금으로 헌금자를 바로 보내려면 **Donations > Funds**로 가서 기금의 **Giving Link**를 클릭하세요. 선택 사항으로 금액을 입력한 뒤 링크를 복사하세요. 대화상자에는 같은 링크의 QR 코드도 표시됩니다. 주보, 슬라이드, 포스터에 쓰려면 **Download PNG**를 클릭해 저장하세요. 헌금자가 링크를 열거나 코드를 스캔하면, 헌금 페이지에서 기금과 금액이 이미 선택되어 있습니다. 링크는 다음 형식입니다.

`https://yoursubdomain.b1.church/donate?fundId=FUND_ID&amount=25`

같은 매개변수가 웹사이트 빌더의 **Donate Link** 요소에서도 작동합니다.

### 정기 헌금으로 시작하는 링크 {#links-that-start-on-a-recurring-gift}

**Giving Link**와 **Giving Page Link** 대화상자에는 모두 **Start as a recurring gift** 확인란이 있습니다. 이를 체크하면 링크(와 QR 코드)에 `recurring=1`이 추가됩니다. 예를 들면 다음과 같습니다.

`https://yoursubdomain.b1.church/donate?fundId=FUND_ID&amount=25&recurring=1`

이 링크로 열린 헌금 양식은 일회성 대신 **Recurring**이 선택된 상태로 열립니다. 헌금자는 여전히 두 옵션을 모두 볼 수 있으며, 헌금하기 전에 일회성 헌금으로 바꿀 수 있습니다. "매월 헌금" 버튼이나 헌금 약정 카드의 QR 코드에 이 기능을 사용하세요.

:::info
이미 로그인한 회원은 `/donate`에서 자신의 **Giving** 페이지로 이동합니다. 링크에 담긴 기금, 금액, 정기 헌금 선택은 그대로 넘어가며, 헌금 양식은 바로 입력할 수 있는 상태로 열립니다.
:::

기금에 **Description**(설명)이 설정되어 있다면([Funds](funds.md#fund-descriptions-on-the-giving-form) 페이지에서 설정), 헌금자가 그 기금의 링크를 열 때 기금 아래에 표시됩니다.

## 헌금 알림

Stripe는 헌금이 들어올 때마다 이메일 알림을 보냅니다. 알림 이메일 주소를 바꾸려면 Stripe 대시보드에서 오른쪽 위의 프로필을 클릭하고 **Profile**을 고른 뒤 이메일 주소를 수정하세요.

## 헌금자 이메일 {#donor-emails}

B1은 교회 이름으로, 상단에 **Light Background Logo**를 넣어 헌금자에게 직접 이메일을 보냅니다. 그래서 온라인 헌금에 대해 별도의 영수증 처리 절차가 필요하지 않습니다.

- **Thank You For Donating** -- 일회성 헌금이 성공하거나 정기 헌금이 설정되면, 헌금 기록의 이메일 주소로 즉시 발송됩니다. 각 **Fund**와 **Amount**를 나열하며, 헌금자가 처리 수수료를 부담한 경우 **Transaction Fee** 줄과 **Total**을 추가로 표시합니다. 정기 헌금의 경우 **Interval**과 시작 날짜도 표시되며, B1.church의 헌금자 Giving 페이지로 연결되는 "Modify your subscription here!"(구독을 여기서 변경하세요!) 링크가 있습니다. 익명 헌금자도 이메일을 입력하므로 이 이메일을 받습니다.
- **Your Recurring Donation Needs Attention**와 **Your Recurring Donation Was Canceled** -- 정기 청구가 실패했을 때, 그리고 Stripe가 결국 일정을 취소했을 때 발송됩니다. [실패한 헌금](failed-gifts.md#what-the-donor-receives)을 참고하세요.

일괄 처리에서 직접 기록한 헌금은 이메일을 보내지 않습니다. 헌금자가 영수증을 원한다면 [영수증](recording-donations.md#printing-a-receipt-for-one-gift)을 출력하세요. 헌금자에게 직접 감사 인사를 전하고 싶다면, 이메일 템플릿이 있는 **Donation · Created** [워크플로](../serving/workflows.md#triggers)를 사용하세요.

## 처리 수수료 옵션

헌금 양식에는 처리 수수료를 부담하겠느냐는 확인란이 항상 표시됩니다. 이는 교회가 헌금 전액을 받을 수 있도록 하는 옵션입니다: "I'll generously add ... to cover the transaction fees so you can keep 100% of my donation."(헌금의 100%를 교회가 받으실 수 있도록 거래 수수료 ...를 기꺼이 더하겠습니다.) 수수료 부담을 *필수*로 만들려면 **Settings > Giving**으로 가서 edit를 클릭하고, 키 옆의 **Transaction Fee** 스위치를 켜세요(도움말 문구는 "Automatically forces users to cover the transaction fees"(사용자가 거래 수수료를 부담하도록 자동으로 강제함)입니다). 그러면 양식에 "Transaction fees of ... are applied."(...의 거래 수수료가 적용됩니다.)라고 표시되며, 수수료는 항상 합계에 더해집니다.

수수료 계산에 쓰이는 요율은 **Fees & statements**에 있습니다. 카드의 경우 **Flat Rate [ Credit Card ]**와 **Transaction Fee [ Credit Card ]**가 있고, 미국 달러로 받는 Stripe 은행(ACH) 헌금의 경우 **Flat Rate [ ACH ]**(백분율)와 **Hard limit [ ACH ]**가 있으며, Kingdom Funding 은행 헌금의 경우 **Flat Rate [ Kingdom Funding ACH ]**와 **Transaction Fee [ Kingdom Funding ACH ]**가 있습니다(비워 두면 은행 헌금은 카드 요율을 사용합니다). 기본값은 제공자의 표준 요율로 설정되어 있습니다. 협상된 요율이 다르다면 바꾼 뒤 **Save**를 클릭하세요. 각 항목은 [Giving 설정 참고 자료](giving-settings.md#processing-fee-rates)에 설명되어 있습니다.

:::tip
설정이 끝나면, 온라인 헌금을 교인들에게 알리기 전에 소액으로 테스트 헌금을 해서 모든 것이 작동하는지 확인하세요.
:::

## Kingdom Funding 설정하기

Kingdom Funding은 신용/체크카드와 ACH 은행 이체를 지원하는 기독교 결제 처리업체입니다. 교회가 Kingdom Funding에 가입되어 있다면, 이를 헌금 게이트웨이로 연결할 수 있습니다.

:::info
Kingdom Funding 연동은 현재 베타 버전입니다. 교회에서 이를 사용하려면 B1 담당자에게 문의하세요.
:::

1. [kingdomfundinginternational.com](https://kingdomfundinginternational.com/churches/apply)에서 가입하거나 로그인하세요.
2. Kingdom Funding 대시보드에서 **Tokenization Key**와 **Source Key**를 확인하세요.
3. B1 Admin에서 **Settings**로 가서 **Giving** 섹션을 열고 edit를 클릭하세요.
4. **Provider**를 **Kingdom Funding**으로 설정하세요.
5. 키를 **Tokenization Key**와 **Source Key** 항목에 붙여 넣으세요.
6. **Webhook Key**(Kingdom Funding 관리 패널의 웹훅 서명 비밀)를 입력하고, 제공자 아래에 표시된 웹훅 URL을 복사해 Kingdom Funding 설정에 넣으세요. 그래야 Kingdom Funding이 완료된 거래를 B1에 알릴 수 있습니다. 성공한 거래와 실패한 거래 이벤트를 모두 켜세요. 그래야 거절된 정기 헌금이 [실패한 헌금](failed-gifts.md)에 표시됩니다.
7. **Save**를 클릭하세요.

연결이 끝나면 회원은 헌금 페이지에서 카드/은행 전환 옵션을 보게 되며, 신용카드나 ACH 이체로 헌금할 수 있습니다. 은행 헌금은 카드 헌금과 다른 처리 수수료가 적용될 수 있습니다. [Kingdom Funding 은행(ACH) 수수료](giving-settings.md#kingdom-funding-ach-fees)를 참조하세요. Kingdom Funding에는 헌금이 보이는데 B1에는 없다면, [누락된 헌금 가져오기](stripe-import.md)를 사용해 가져오세요.

## PayPal 및 Venmo 버튼

새로 설정하는 경우에는 **Provider** 목록에서 PayPal을 더 이상 제공하지 않습니다. 이미 **PayPal**에 연결된 교회는 헌금 페이지에서 일회성 헌금에 대해 카드 입력란 위에 **PayPal**과 **Venmo** 버튼이 표시됩니다. 이 버튼을 누른 헌금자는 PayPal 창에서 결제를 마치며, 헌금은 다른 온라인 헌금과 같이 기록됩니다. Venmo는 미국의 헌금자이면서 PayPal이 적격으로 판단한 기기에서만 나타납니다. 정기 헌금은 여전히 카드 입력란을 사용합니다.

## Paystack 설정하기(아프리카)

Stripe는 가나, 나이지리아, 케냐, 남아프리카공화국, 코트디부아르의 교회에 계정을 개설해 주지 않습니다. [Paystack](https://paystack.com)은 개설해 줍니다. Paystack은 현지 카드, **모바일 머니**(MTN MoMo, Vodafone Cash, AirtelTigo, M-PESA), 은행 이체, USSD를 지원하며, 헌금자는 현지 통화(GHS, NGN, KES, ZAR, XOF)로 결제합니다.

1. 교회의 사업자 등록증과 현지 은행 계좌로 [paystack.com](https://paystack.com)에 등록하고, Paystack의 활성화(실시간 전환) 심사를 마치세요.
2. Paystack 대시보드에서 **Settings → API Keys & Webhooks**를 열고 **Public Key**와 **Secret Key**를 복사하세요(테스트 키가 아니라 실제 운영 키를 사용하세요).
3. B1 Admin에서 **Settings**로 가서 **Giving** 섹션을 열고 edit를 클릭하세요.
4. **Provider**를 **Paystack**으로 설정하고, Public Key와 Secret Key를 붙여 넣은 다음 **Currency**를 고르세요.
5. 제공자 아래에 표시된 **웹훅 URL**을 복사한 뒤 Paystack 대시보드(**Settings → API Keys & Webhooks**)로 돌아가 **Webhook URL** 항목에 붙여 넣으세요. 이렇게 해야 정기 헌금과 모바일 머니 결제가 기록됩니다.
6. 저장하세요.

헌금자는 안전한 Paystack 창에서 결제를 마치며, 그 창에서 카드, 모바일 머니, 은행 이체 중 하나를 고를 수 있습니다. 참고 사항은 다음과 같습니다.

- **정기 헌금**은 카드가 필요합니다. 모바일 머니는 자동으로 다시 청구할 수 없으므로, Paystack은 모바일 머니 헌금을 일회성으로만 허용합니다.
- Paystack 정기 헌금은 B1에서 취소할 수 있지만 일시 정지하거나 편집할 수는 없습니다. 금액을 바꾸려면 취소한 뒤 새로 만드세요.
- **Processing Fee** 기본값은 해당 통화의 Paystack 현지 카드 요율을 반영합니다. 협상된 요율이 다르면 수정하세요.

## PawaPay(모바일 머니) 설정하기 {#pawapay}

[PawaPay](https://pawapay.io)는 하나의 계정으로 아프리카 약 20개국에서 **모바일 머니**를 받습니다. 여기에는 M-Pesa, MTN MoMo, Airtel Money, Orange Money, Wave가 포함됩니다. 헌금자는 헌금 페이지에 휴대폰 번호를 입력하고, 모바일 머니 PIN으로 헌금을 승인합니다. 카드나 은행 계좌는 필요하지 않습니다. 사용할 수 있는 네트워크는 PawaPay가 계정에 대해 켜 둔 항목에 따라 달라집니다.

1. [PawaPay](https://dashboard.sandbox.pawapay.io/#/merchant-signup)에서 계정을 만드세요. 처음에는 테스트 대시보드(샌드박스)에서 시작하며, PawaPay가 교회를 승인한 뒤에 라이브 대시보드가 열립니다.
2. B1 Admin에서 **Settings**(설정)로 가서 **Giving**(헌금) 섹션을 열고 편집을 클릭하세요. **Provider**(제공업체)를 **PawaPay**로 설정하고, 그 아래에 표시된 **webhook URL**을 복사하세요.
3. PawaPay 대시보드에서 **System Configuration → Callback URLs**를 열고, 그 주소를 **deposits**와 **refunds** 모두에 붙여 넣으세요. PawaPay는 토큰을 만들기 전에 이 설정을 요구합니다.
4. 여전히 **System Configuration**에서 **API Tokens**를 열고, 토큰을 생성한 뒤 복사하세요. PawaPay는 이 토큰을 한 번만 보여 줍니다.
5. B1 Admin으로 돌아와 **API Token**에 붙여 넣고, **Mode**를 토큰을 가져온 대시보드와 맞추세요(**Test (sandbox)** 또는 **Live**). 그리고 **Currency**(통화)를 고르세요.
6. 헌금자가 수수료를 부담할 수 있게 하려면 **Fees & Statements**(수수료 및 명세서)에서 PawaPay 요율을 입력하세요.
7. 저장하세요. B1은 PawaPay에 토큰을 확인하고, 토큰이 승인되지 않았거나 계정이 선택한 통화를 받을 수 없으면 알려 줍니다.

참고:

- **라이브 전환**에는 라이브 대시보드에서 새 토큰이 필요하며, 콜백 URL도 그곳에 설정해야 합니다. **Mode**를 **Live**로 바꾸고 새 토큰을 붙여 넣으세요.
- 모든 모바일 머니 결제는 헌금자의 휴대폰에서 승인되어야 하므로 **정기 헌금**은 사용할 수 없습니다.
- **한 번에 한 통화.** 헌금자에게는 선택한 통화를 받는 네트워크만 표시됩니다.
- 일부 네트워크는 정수 금액만 받으며, 네트워크마다 최소 및 최대 결제 금액이 다릅니다. 헌금 양식이 헌금자에게 이를 알려 줍니다.
- PawaPay에서 **only accept signed requests** 옵션은 끈 상태로 두세요. B1은 요청에 서명하지 않으며, 이 옵션이 켜져 있으면 저장을 거부합니다.
- B1에서 시작한 **환불**은 시간이 걸릴 수 있습니다. PawaPay가 아직 돈을 돌려주는 중이면, PawaPay가 확인한 뒤 헌금이 **Refunded**(환불됨)로 바뀝니다.

## 다음 단계

- **Settings > Giving**의 각 항목은 [Giving 설정 참고 자료](giving-settings.md)에서 찾을 수 있습니다.
- Stripe나 Kingdom Funding 거래가 자동으로 동기화되지 않는다면 [누락된 헌금 가져오기](stripe-import.md)를 사용해 B1 Admin으로 가져오세요.
- 온라인 헌금이 제대로 나타나는지 [헌금 보고서](donation-reports.md)에서 확인하세요.
- 온라인 헌금과 오프라인 헌금을 모두 포함하는 [헌금 명세서](giving-statements.md)를 만드세요.
