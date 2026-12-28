---
title: "사람 기록의 헌금"
description: "B1 Admin에서 헌금자의 전체 헌금 내역을 보고, 명세서를 인쇄하고 내보내며, 사람 기록에서 정기 헌금과 저장된 결제 방법을 관리하세요."
---

# 사람 기록의 헌금

<div class="article-intro">

B1 Admin의 모든 사람 기록에는 헌금 섹션이 있습니다. 그 사람(그리고 가구)이 올해 얼마를 헌금했는지 보여 주고, 펼치면 기록된 모든 헌금의 전체 장부가 나타납니다. 직원은 기록을 떠나지 않고도 명세서를 인쇄하고, 내역을 내보내고, 헌금자를 대신해 헌금하고, 헌금자의 정기 헌금과 저장된 결제 방법을 관리할 수 있습니다.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- 사람 기록에서 헌금을 보려면 **View Donations**(헌금 보기) 권한이 필요합니다. **Log a gift**(헌금 기록)에는 **Edit Donations**(헌금 편집) 권한도 필요합니다([누가 무엇을 볼 수 있는지](index.md#who-can-see-what) 참고)
- **Give**(헌금하기), **Recurring**(정기), **Payment methods**(결제 방법) 도구가 작동하려면 온라인 헌금이 [설정](online-giving-setup.md)되어 있어야 합니다. 내역, 명세서, CSV는 현금과 수표 헌금에도 사용할 수 있습니다

</div>

## 헌금 카드 {#the-donations-card}

**People**(사람)에서 사람을 엽니다. 그 사람의 기록에 있는 카드 중 **Donations**(헌금)가 있습니다. 여기에는 다음이 표시됩니다.

- 올해 총액과 "in 2026 · 12 gifts"(2026년 · 헌금 12건). 그 사람이 다른 가구원과 함께 산다면 총액은 모든 가구원을 포함하며, 줄에 "whole household"(가구 전체)가 추가됩니다.
- 올해 가장 최근 헌금 목록(최대 5건)을 **Date**(날짜), **Fund**(기금), **Amount**(금액)와 함께 보여 주는 짧은 표입니다. 가구원 여러 명이 헌금했다면 **Given by**(헌금한 사람) 열에 헌금자 이름이 나타납니다. 표 아래의 "showing latest 5"(최근 5건 표시 중)는 더 많은 항목이 있다는 뜻입니다.
- **Log a gift**(헌금 기록)(**Edit Donations** 권한이 있는 경우; [사람 기록에서 헌금 기록하기](recording-donations.md#logging-a-gift-from-a-persons-record) 참고), **All years**(모든 연도), **2026 statement**(2026 명세서) 링크. 마지막 링크는 올해 명세서를 인쇄 화면에서 엽니다.

가구 중 아무도 올해 헌금하지 않았다면 카드에는 "No gifts recorded in 2026."(2026년에 기록된 헌금이 없습니다.)(또는 "No household gifts recorded in 2026."(2026년에 기록된 가구 헌금이 없습니다.))이 표시됩니다. 이전 헌금이 있다면 "Last gift Mar 3, 2025."(마지막 헌금 2025년 3월 3일.)도 나타나므로, 헌금이 끊긴 헌금자와 한 번도 헌금하지 않은 사람을 구별할 수 있습니다.

:::info
교회가 [헌금 개인정보 보호](../settings/church-settings.md#giving-privacy)를 켜 두었다면, 카드에는 금액 대신 "Giving is hidden on person records."(헌금은 사람 기록에서 숨겨져 있습니다.)가 표시되고 **Show giving**(헌금 보기) 링크가 나타납니다. 이를 클릭하면 이 사람의 헌금이 로드되며, 다른 기록을 열면 다시 숨겨집니다.
:::

## 헌금 보기 {#the-giving-view}

**All years**(모든 연도)를 클릭하면 그 사람의 전체 헌금 화면이 열립니다. 맨 위의 **Back**(뒤로) 링크는 기록으로 돌아가며, **Edit Donations** 권한이 있는 사람에게는 그 옆에 **Log a gift**(헌금 기록)가 있습니다.

**Giving**(헌금) 장부에는 다음이 나타납니다.

- 선택한 연도의 주요 총액과, "14 gifts in 2026 · $8,450.00 since 2019"(2026년 헌금 14건 · 2019년 이후 $8,450.00)처럼 요약 줄이 있습니다. 두 번째 금액은 이 사람에 대해 기록된 모든 헌금의 합계입니다.
- 헌금한 적이 있는 모든 연도의 **Year**(연도) 버튼과, 현재 연도 및 **All years**. 화면은 현재 연도로 열리며, 올해 헌금이 없다면 헌금이 있었던 가장 최근 연도로 열립니다. 명세서 연도가 1월에 시작하지 않는다면, 버튼에는 **2025–2026**처럼 명세서 연도가 표시됩니다([명세서 연도 시작 월](giving-statements.md#statement-year-start-month) 참고).
- 그 연도의 헌금 목록입니다. 헌금이 들어간 기금마다 한 행이며, **Batch**(배치)(헌금이 기록된 배치를 여는 **View batch** 링크), **Date**(날짜), **Method**(방법)(수표 번호나 카드 끝자리 포함), **Fund**(기금), **Notes**(메모), **Amount**(금액)가 표시됩니다. 명세서에서는 빠지지만, 세금 공제 불가 기금에 대한 헌금도 여기에는 포함됩니다.

주요 총액 옆에는 작업 버튼이 있습니다.

- **Statement**(명세서) -- 선택한 연도의 헌금 명세서를 인쇄합니다(**All years**에서는 숨겨집니다). 명세서는 **Print**(인쇄)와 **Close**(닫기) 버튼이 있는 인쇄 화면에서 열리며, 인쇄한 뒤에는 기록으로 돌아갑니다. 레이아웃은 [헌금 명세서](giving-statements.md#whats-on-a-statement)와 같습니다.
- **CSV** -- 표시된 헌금을 `2026_donations.csv`(또는 `all_donations.csv`)로 내려받습니다. 열은 amount, donationDate, fundName, method, methodDetails, notes입니다.
- **Give**(헌금하기) -- 헌금자를 대신해 헌금합니다(헌금 제공업체가 연결된 경우에만 표시됩니다).
- **Recurring**(정기) -- 헌금자의 예약된 헌금입니다.
- **Payment methods**(결제 방법) -- 헌금자의 저장된 카드와 은행 계좌입니다.

뒤의 세 가지는 각각 장부 대신 화면에 열리며, **Giving**(헌금) 뒤로 가기 링크로 돌아갑니다.

## 헌금자를 대신해 헌금하기 {#giving-on-a-donors-behalf}

헌금자가 전화로 카드 헌금을 알리거나, 등록된 카드로 결제해 달라고 요청할 때 **Give**를 사용하세요.

1. **Give**를 클릭하세요. 일회성 헌금이라면 **Make a Donation**(헌금하기)을, 일정에 따른 헌금이라면 **Make a Recurring Donation**(정기 헌금하기)을 고르세요.
2. 저장된 결제 방법을 고르거나 새 카드 정보를 입력하세요. **Save this card for future donations**(이 카드를 다음 헌금에 저장) 상자를 체크하면, 새 카드는 다음번을 위해 헌금자의 기록에 보관됩니다.
3. 정기 헌금이라면 **Start Date**(시작일)와 **Frequency**(주기)(**Weekly**(매주), **Bi-Weekly**(격주), **Monthly**(매월), **Quarterly**(분기별), **Annually**(매년))를 설정하세요.
4. **Fund**(기금) 아래에서 각 기금의 금액을 입력하세요. **Add More**(더 추가)로 헌금을 나눌 수 있습니다. 여기에서는 헌금 페이지와 마찬가지로 **Visible to Donors**(헌금자에게 표시)로 표시된 기금만 나타납니다.
5. 헌금자가 처리 수수료를 부담하기를 원하면, "I'll generously add ... to cover the transaction fees so you can keep 100% of my donation."(헌금의 100%를 교회에 드릴 수 있도록 거래 수수료를 기꺼이 더 내겠습니다.)라고 적힌 상자를 체크하세요. (교회가 수수료를 강제로 부과한다면, 양식에는 대신 "Transaction fees of ... are applied."(거래 수수료 ...가 적용됩니다.)가 표시됩니다. [헌금 설정](giving-settings.md#transaction-fee-switch)을 참고하세요.) **Total Donation Amount**(총 헌금액)는 입력하면서 갱신됩니다.
6. **Notes**(메모)를 추가하고 **Preview Donation**(헌금 미리 보기)을 클릭하세요. 미리 보기에는 헌금자, **Donation Type**(헌금 유형), **Donation Date**(헌금 날짜) 또는 **Starting On**(시작일), **Funds**(기금), **Donation Method**(헌금 방법), 거래 수수료(있는 경우), **Total**(총액)이 나열됩니다. **Donate**(헌금)를 클릭하면 카드에 청구됩니다.

헌금은 제공업체를 통해 청구되고, 다른 온라인 헌금과 마찬가지로 헌금자의 기록에 기록됩니다. 헌금자의 이메일 주소로는 자동 감사 이메일이 발송됩니다([헌금자 이메일](online-giving-setup.md#donor-emails) 참고).

:::warning
다른 사람을 대신해 헌금하려면 **Edit Donations** 권한이 필요합니다. 이 권한이 없으면, 헌금자의 페이지에서 양식을 열었더라도 B1은 헌금을 헌금자의 기록이 아니라 *여러분 자신의* 사람 기록에 기록합니다. 금액은 여러분의 통화로 0.50 이상이어야 합니다.
:::

## 헌금자의 정기 헌금 관리하기 {#managing-a-donors-recurring-gifts}

**Recurring**(정기)을 클릭하면 **Recurring Donations**(정기 헌금)가 열립니다. 예약된 각 헌금에는 **Start Date**(시작일), **Amount**(금액)(기금별 금액과 **Total**(총액)), **Interval**(간격)("Every 1 month"(매월), "Every 2 weeks"(2주마다) 등), **Payment Method**(결제 방법)(카드 또는 은행 이름과 끝 네 자리, 청구 대상이었던 결제 방법이 제거되었다면 "Payment method not found."(결제 방법을 찾을 수 없습니다.))가 표시됩니다.

각 행의 아이콘은 제공업체에 따라 다릅니다.

- **Edit**(편집)(연필) -- 헌금자에게 저장된 결제 방법이 하나 이상 있을 때 Stripe에서 표시됩니다. **Edit Recurring Donation**(정기 헌금 편집) 양식에서 **Method**(방법)(청구할 저장된 카드나 은행 계좌)과 **Frequency**(주기)를 바꿀 수 있습니다. **Save**를 클릭하거나, 여기에서 헌금을 취소하려면 **Delete**를 클릭하세요. 금액과 기금은 바꿀 수 없습니다. 바꾸려면 헌금을 취소하고 **Give**로 새로 설정하세요.
- **Pause**(일시 정지) / **Resume**(재개) -- Stripe에서만 가능합니다. 일시 정지하면 재개할 때까지 청구가 멈추며, 일시 정지된 헌금에는 **Paused**(일시 정지됨) 표시가 붙습니다. 둘 다 확인을 요청합니다.
- **Cancel**(취소)(휴지통) -- 모든 제공업체에서 사용할 수 있습니다. "Are you sure you want to cancel this recurring donation?"(이 정기 헌금을 취소하시겠습니까?)에 확인하면, 제공업체에서 일정이 취소되고 목록에서 제거됩니다.

다른 사람의 정기 헌금을 바꾸거나, 일시 정지하거나, 취소하려면 **Edit Donations** 권한이 필요합니다. Kingdom Funding과 Paystack 일정은 취소할 수 있지만 편집하거나 일시 정지할 수 없습니다. 반복된 청구 실패 후 Stripe 자체가 취소한 Stripe 일정도 이 목록에서 사라집니다. [실패한 헌금](failed-gifts.md)을 참고하세요.

## 헌금자의 결제 방법 관리하기 {#managing-a-donors-payment-methods}

**Payment methods**(결제 방법)를 클릭하면 **Payment Methods**(결제 방법)가 열립니다. 이 목록에는 헌금자의 저장된 카드와 은행 계좌가 끝 네 자리와 함께 나타나며, 없다면 "No saved payment methods."(저장된 결제 방법이 없습니다.)가 표시됩니다. 목록은 제공업체가 결제 방법을 저장할 수 있을 때(Stripe, Kingdom Funding, 또는 Paystack)만 나타나며, PayPal과 PawaPay를 쓰면 화면이 비어 있습니다.

- **+** 버튼을 클릭하고 **Add Card**(카드 추가) 또는 **Add Bank Account**(은행 계좌 추가)를 고르세요(은행 계좌는 Stripe와 Kingdom Funding에서 제공됩니다). 열리는 양식에 세부 정보를 입력하고 저장하세요.
- 즉시 인증 없이 추가된 은행 계좌는 헌금자의 소액 입금 금액을 입력할 때까지 **Verify Account**(계정 인증) 링크가 표시됩니다.
- 결제 방법의 **Edit**(편집)(연필)을 클릭하면 수정할 수 있고(Stripe), **Delete**(삭제)할 수도 있습니다. 삭제하면 확인을 요청합니다.

추가 및 편집 컨트롤은 **Edit Settings**(설정 편집) 권한이 있는 사람(그리고 자신의 기록을 보는 사람)에게 나타납니다. 다른 사람을 대신해 결제 방법을 저장하거나 삭제하려면 **Edit Donations** 권한도 필요합니다.

:::info
헌금자의 활성 정기 헌금 중 하나가 청구되는 카드나 은행 계좌는 삭제할 수 없습니다. "This payment method is used by a recurring gift. Move the gift to another payment method, then delete this one."(이 결제 방법은 정기 헌금에서 사용 중입니다. 헌금을 다른 결제 방법으로 옮긴 뒤 이 결제 방법을 삭제하세요.)이라는 메시지가 나타납니다. 이 경우 먼저 정기 헌금의 **Method**(방법)를 바꾸거나 헌금을 취소하세요. PayPal의 경우 B1이 이를 확인할 수 없으므로 삭제가 그대로 진행됩니다.
:::

## 관련 문서

- [헌금 기록하기](recording-donations.md) -- 현금, 수표, 현물 헌금 기록하기(사람 기록의 **Log a gift** 포함)
- [헌금 명세서](giving-statements.md) -- 모든 헌금자의 연말 명세서와 명세서의 내용
- [실패한 헌금](failed-gifts.md) -- 게이트웨이가 청구하지 못한 정기 헌금
- [온라인 헌금 설정](online-giving-setup.md) -- 교인이 온라인으로 헌금할 수 있도록 제공업체 연결하기
- [B1.church의 헌금 내역](../../b1-church/giving/donation-history.md) -- 헌금자가 자신의 헌금 페이지에서 보는 내용
