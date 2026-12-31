---
title: "헌금 설정 참조"
description: "B1 Admin의 Settings > Giving 섹션에 있는 모든 항목 설명: 결제 제공업체와 키, 거래 수수료 스위치, 통화, 처리 수수료율, 명세서 옵션, 헌금 개인정보 보호."
---

# 헌금 설정 참조

<div class="article-intro">

교회의 모든 헌금 설정은 **Settings**의 한 섹션에 모여 있습니다. 이 페이지는 **Settings > Giving**과 관련된 **Giving privacy**(헌금 개인정보 보호) 섹션의 모든 항목을 살펴보고, 각 항목이 무엇을 바꾸는지 설명하며, 자세히 다루는 문서를 안내합니다. 설정을 건드리기 전에 그 설정이 무엇을 바꾸는지 확실하지 않을 때 사용하세요.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- **Donations** 아래의 **Edit Settings** 권한이 필요합니다. 이 권한이 없으면 Settings 페이지에 **Giving** 섹션이 나타나지 않습니다
- 결제 게이트웨이를 연결하려면 제공업체의 API 키를 준비하세요([온라인 헌금 설정](online-giving-setup.md) 참조)

</div>

## 섹션 열기

[점프 메뉴](../introduction.md#getting-around-with-the-jump-menu)를 열고 **Settings**를 클릭한 다음, 왼쪽 목록에서 **Giving**을 클릭하세요(헌금 명세서 페이지의 **Statement format** 버튼으로도 이곳에 올 수 있습니다). 읽기 전용 보기에는 제공업체와 통화가 표시됩니다(예: "Stripe · USD"). 무엇이든 바꾸려면 **Edit**를 클릭하세요. 아래의 모든 항목은 **Save**를 클릭하면 함께 저장되며, **Cancel**을 클릭하면 변경 사항이 버려집니다.

## 헌금 설정 변경 시 이메일 {#change-alerts}

헌금이 어디로 가는지에 영향을 줄 수 있는 변경이 있으면, B1은 교회 설정을 편집할 수 있는 모든 사람에게 이메일을 보냅니다. "Your online giving settings changed"라는 제목의 이메일에는 누가 무엇을 바꿨는지가 나옵니다. 헌금 설정이 추가되거나 제거된 경우, 새 제공자, 새 계정 키, 다른 모드, 또는 그 밖의 제공자 설정 변경이 여기에 해당합니다. 이메일에는 키가 절대 포함되지 않습니다. 수수료나 통화만 바꾸거나 변경 없이 저장하면 이메일이 보내지지 않습니다.

이 이메일을 받았는데 예상하지 못했다면, **Giving** 섹션을 확인하고 그 안에 언급된 사람에게 물어보세요.

## 결제 게이트웨이

### 제공업체

온라인 헌금을 처리하는 회사입니다. **None**(없음), **Stripe**, **Kingdom Funding**, **Paystack**, 또는 **PawaPay**(모바일 머니) 중에서 고를 수 있습니다. **PayPal**은 교회가 이미 연결해 두었을 때만 나타나며, 새로운 설정에는 제공되지 않습니다. 제공업체를 고르면 그 제공업체의 설정 문장, 대시보드 링크, 아래의 주요 항목이 표시됩니다.

온라인 헌금을 끄려면 **None**을 고르세요. B1은 저장된 게이트웨이(키 포함)를 제거하며, 공개 헌금 페이지는 더 이상 헌금을 받지 않습니다. 기록된 헌금은 영향을 받지 않으며, 직접 입력하는 헌금을 위해 **Currency**(통화)는 계속 고를 수 있습니다.

### 주요 항목

항목은 제공업체에 따라 다릅니다.

| 제공업체 | 항목 |
|----------|--------|
| Stripe | **Public Key**(공개 키), **Secret Key**(비밀 키) |
| Kingdom Funding | **Tokenization Key**(토큰화 키), **Source Key**(소스 키), **Webhook Key**(웹훅 키) |
| Paystack | **Public Key**(공개 키), **Secret Key**(비밀 키) |
| PawaPay | **Mode** (**Live** 또는 **Test (sandbox)**), **API Token** |
| PayPal(기존 교회) | **Client ID**(클라이언트 ID), **Client Secret**(클라이언트 비밀 값) |

비밀 항목은 저장한 뒤에는 다시 표시되지 않으며 `********`로 나타납니다. 저장된 값을 유지하려면 비밀 항목을 비워 두고, 바꾸려면 새 키를 붙여 넣으세요. 제공업체를 처음 고를 때와, 한 제공업체에서 다른 제공업체로 바꿀 때는 비밀 키가 필요하며, 비밀 키가 없으면 B1은 "Please enter the secret/private key for this provider before saving."(저장하기 전에 이 제공업체의 비밀/개인 키를 입력하세요.)라고 표시하며 저장을 거부합니다.

Kingdom Funding, Paystack, PawaPay의 경우 제공업체 문장 아래에 **webhook URL**(웹훅 URL)이 복사 버튼과 함께 표시됩니다. 이를 제공업체의 대시보드에 붙여 넣어야 B1이 완료된 결제와 정기 결제를 알 수 있습니다. Kingdom Funding의 **Webhook Key**가 없으면 결제 업데이트가 거부되고 있다는 경고가 표시됩니다. 키를 입력하고 저장한 다음, **Import Missing Gifts**(누락된 헌금 가져오기)를 사용해 B1이 알지 못했던 헌금을 가져오세요. Stripe는 수동 웹훅 단계가 필요 없습니다. 저장할 때 B1이 Stripe에 자체 웹훅을 등록하며, 그래서 다시 저장하면 Stripe가 보내는 이벤트가 새로 고쳐집니다([실패한 헌금](failed-gifts.md) 참조).

### 거래 수수료 스위치 {#transaction-fee-switch}

**Transaction Fee**(거래 수수료) 스위치(도움말 아이콘에는 "Automatically forces users to cover the transaction fees"(사용자가 거래 수수료를 부담하도록 자동으로 강제합니다)라고 적혀 있습니다)는 처리 수수료를 부담하는 것이 헌금자의 선택인지 필수인지를 정합니다.

- **끔**(기본값) -- 헌금 양식에 체크박스가 표시되며, 문구는 "I'll generously add ... to cover the transaction fees so you can keep 100% of my donation."(헌금 전액이 교회에 돌아갈 수 있도록 거래 수수료 ...를 기꺼이 더하겠습니다.)입니다. 헌금자가 결정합니다.
- **켬** -- 수수료가 항상 더해집니다. 양식에는 체크박스 없이 "Transaction fees of ... are applied."(거래 수수료 ...가 적용됩니다.)가 표시되며, **Total Donation Amount**(총 헌금액)에 수수료가 포함됩니다.

어느 쪽이든 수수료는 [수수료 및 명세서](#fees-and-statements)의 요율로 계산되고, 헌금은 헌금자가 고른 기금 금액으로 기록되며, 추가 금액은 헌금자의 감사 이메일에 **Transaction Fee**(거래 수수료)로 나타납니다. B1 자체는 수수료를 가져가지 않습니다.

### 통화

교회가 헌금을 받고 기록하는 통화입니다. 제공업체를 고르면 목록에는 그 제공업체가 지원하는 통화가 나타나며, 같은 통화를 제공업체 대시보드에서도 활성화해야 한다는 안내가 함께 표시됩니다. **None**일 때는 모든 통화가 나열되며, "The currency your church records gifts in."(교회가 헌금을 기록하는 통화입니다.)이라는 안내가 표시됩니다. [결제 통화 선택하기](online-giving-setup.md#choosing-your-currency)와 [다중 통화 지원](multi-currency.md)을 참조하세요.

## 수수료 및 명세서 {#fees-and-statements}

### 처리 수수료율 {#processing-fee-rates}

이 요율은 헌금자에게 보여 주는 수수료(그리고 유료 행사 등록의 수수료)를 계산하는 데 사용됩니다. 표시되는 항목은 제공업체에 따라 다릅니다.

| 제공업체 | 항목 | 시작 값 |
|----------|--------|-----------------|
| Stripe | **Flat Rate [ Credit Card ]**(정액 요율[ 신용카드 ]), **Transaction Fee [ Credit Card ]**(거래 수수료[ 신용카드 ], 퍼센트) | 통화에 맞는 Stripe 표준 요율, 예를 들어 USD에서는 0.30과 2.9 |
| Stripe, USD 전용 | **Flat Rate [ ACH ]**(정액 요율[ ACH ], 퍼센트), **Hard limit [ ACH ]**(상한[ ACH ], 금액) | 0.8과 5 |
| PayPal | **Flat Rate [ PayPal ]**, **Transaction Fee [ PayPal ]** | 0.30과 2.9 |
| Kingdom Funding | **Flat Rate [ Kingdom Funding ]**, **Transaction Fee [ Kingdom Funding ]** | 0.30과 2.9 |
| PawaPay | **Flat Rate [ Mobile Money ]**, **Transaction Fee [ Mobile Money ]** | 비어 있음 (요율을 입력할 때까지 수수료가 제공되지 않습니다) |
| Kingdom Funding, 은행 헌금 | **Flat Rate [ Kingdom Funding ACH ]**, **Transaction Fee [ Kingdom Funding ACH ]** | 비어 있음(은행 헌금은 Kingdom Funding 카드 요율을 사용) |

카드 수수료는 처리업체가 수수료를 떼고 나서도 교회가 헌금 전액을 받도록 `(gift + flat rate) / (1 − percent) − gift`로 계산됩니다. 요율이 0.30과 2.9%인 100.00 카드 헌금의 경우, 헌금자에게 3.30을 요청합니다. Stripe ACH 수수료도 같은 방식으로 ACH 퍼센트에서 계산되며(정액은 없음), 그다음 **Hard limit**(상한)을 넘지 않도록 제한됩니다. 요율이 0.8%인 100.00 은행 헌금의 경우 0.81을 요청합니다. 제공업체와 요율을 협상했다면 여기에 입력해, 헌금자에게 요청하는 금액이 실제로 교회가 부담하는 금액과 맞도록 하세요. 항목을 비우면 기본값이 다시 적용됩니다.

### Kingdom Funding 은행(ACH) 수수료 {#kingdom-funding-ach-fees}

Kingdom Funding을 사용하면 카드 헌금에는 **Flat Rate [ Kingdom Funding ]**와 **Transaction Fee [ Kingdom Funding ]**가, 은행 계좌(ACH) 헌금에는 **Flat Rate [ Kingdom Funding ACH ]**와 **Transaction Fee [ Kingdom Funding ACH ]**가 적용됩니다. 필드 아래의 도움말 문구가 이를 요약합니다: "Leave the ACH fields empty to charge the card fee, or enter 0 for no fee."

- **비움** (기본값) -- 은행 수수료의 해당 부분은 카드 값을 사용하며, 빈 필드에 회색으로 표시됩니다. 각 ACH 필드는 개별적으로 대체되므로, 퍼센트만 설정하고 카드 정액 요율은 그대로 둘 수 있습니다.
- **0** -- 해당 부분에 수수료가 없습니다. 은행 헌금에 수수료를 전혀 부과하지 않으려면 두 ACH 필드에 모두 0을 입력하세요.
- **그 밖의 값** -- 카드 값 대신 은행 헌금에 사용됩니다.

은행 수수료는 카드 수수료와 같은 공식을 사용하므로 교회가 헌금 전액을 받습니다. 예를 들어 **Transaction Fee [ Kingdom Funding ACH ]**가 3, **Flat Rate [ Kingdom Funding ACH ]**가 0이면, 100.00 은행 헌금에 3.09를 요청합니다. 헌금 양식에서는 수수료가 헌금자가 선택한 **Card** / **Bank (ACH)**에 따라 달라지며, 전환하면 다시 계산됩니다.

:::info
**Currency**(통화)를 바꾸면 카드 수수료 항목이 그 통화의 제공업체 표준 요율로 다시 채워지지만, 교회가 직접 입력한 값을 한 번도 저장한 적이 없을 때만 그렇습니다. 저장해 둔 요율은 유지됩니다.
:::

### 명세서 항목 {#statement-fields}

섹션의 나머지 항목은 인쇄된 헌금 명세서와 구성원이 자신의 헌금 내역에서 볼 수 있는 내용을 조절합니다.

- **Statement Format**(명세서 형식) -- **Standard**(표준), **Canada - CRA official receipt**(캐나다 - CRA 공식 영수증), **Australia**(호주), **New Zealand**(뉴질랜드) 중 하나입니다. [캐나다, 호주, 뉴질랜드의 영수증 형식](giving-statements.md#receipt-formats-for-canada-australia-and-new-zealand)을 참조하세요.
- **Tax ID**(세금 ID)(이 형식에서는 **CRA Registration Number**(CRA 등록 번호), **ABN**, 또는 **NZ Charity Registration Number**(NZ 자선단체 등록 번호)로 표시됨)와 **Organization Address**(기관 주소) -- [세금 ID 및 기관 주소](giving-statements.md#tax-id-and-organization-address)를 참조하세요.
- **Authorized Signatory Name**(승인된 서명자 이름)과, 캐나다의 경우 **City of Issue**(발행 도시) -- 국가별 형식에서만 표시됩니다.
- **Member Giving History**(구성원 헌금 내역) -- **All years**(모든 연도), **Through 2025**(2025년까지, 또는 다른 연도), **Hidden**(숨김) 중 하나입니다. [B1.church에서 구성원이 보는 내용](giving-statements.md#what-members-see-in-b1church)을 참조하세요.
- **Statement Year Starts In**(명세서 연도 시작 월) -- 명세서 연도의 첫 달입니다. 세무 연도가 다르지 않다면 **January**(1월)입니다. [명세서 연도 시작 월](giving-statements.md#statement-year-start-month)을 참조하세요.
- **Tax Disclaimer**(세금 면책 문구) -- "상품이나 서비스가 제공되지 않음" 문장 대신 직접 작성한 문구입니다. [세금 면책 문구](giving-statements.md#tax-disclaimer)를 참조하세요.
- **Giving Note**(헌금 안내) -- 명세서 하단에 인쇄되고 구성원의 헌금 페이지에 표시됩니다(예: 환불 정책).

## 헌금 개인정보 보호

**Giving privacy**(헌금 개인정보 보호)는 설정 목록에서 **Giving** 바로 아래에 있는 별도의 섹션입니다. 이 섹션의 단일 스위치 **Hide giving on person records until clicked**(클릭할 때까지 사람 기록의 헌금 숨기기)는 헌금 접근 권한이 있는 사람이 **Show giving**(헌금 보기)을 클릭하기 전까지 사람 기록에서 금액을 가립니다. 섹션의 요약 줄에는 **Shown**(표시됨) 또는 **Hidden until clicked**(클릭 전까지 숨김)이 표시됩니다. 자세한 안내는 [헌금 개인정보 보호](../settings/church-settings.md#giving-privacy)를, 두 경우에 카드가 어떻게 보이는지는 [사람 기록의 헌금 보기](person-giving.md)를 참조하세요.

## 관련 문서

- [온라인 헌금 설정](online-giving-setup.md) -- 단계별 제공업체 연결
- [헌금 명세서](giving-statements.md) -- 명세서 설정 자세히 보기
- [다중 통화 지원](multi-currency.md) -- 통화 설정이 합계에 미치는 영향
- [교회 설정](../settings/church-settings.md) -- 설정 페이지의 나머지 항목
