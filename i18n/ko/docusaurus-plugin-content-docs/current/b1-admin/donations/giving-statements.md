---
title: "헌금 명세서"
description: "B1 Admin에서 모든 헌금자를 위한 연말 헌금 명세서를 만든 뒤, 세금 공제 합계가 포함된 CSV 파일로 내려받거나 우편 발송을 위해 인쇄하세요."
---

# 헌금 명세서

<div class="article-intro">

매년 말에 헌금자들은 기록을 위해 세금 공제 대상 헌금 요약이 필요합니다. B1 Admin에서는 모든 헌금자의 명세서를 한 번에 쉽게 만들 수 있어, 수작업에 드는 몇 시간을 아낄 수 있습니다.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- [기금](funds.md)이 **Tax Deductible**(세금 공제)로 올바르게 표시되어 있는지 확인하세요. 세금 공제 기금에 대한 헌금만 명세서에 나타납니다.
- 모든 헌금이 [기록되었고](recording-donations.md), 온라인 거래가 [Stripe에서 가져와졌는지](stripe-import.md) 확인하세요.
- 페이지를 열려면 **View Donation Summaries** 권한이, 해당 연도의 헌금을 불러오려면 **View Donations** 권한이 필요합니다. 명세서 설정을 바꾸려면 **Edit Settings** 권한이 필요합니다.

</div>

## 헌금 명세서 열기 {#accessing-giving-statements}

1. **B1 Admin**에서 [점프 메뉴](../introduction.md#getting-around-with-the-jump-menu)(왼쪽 상단의 검색창)를 열고 **Donations**를 펼칩니다.
2. **Giving Statements**를 클릭합니다. **Batch Giving Statements** 페이지가 열립니다.

## 명세서 만들기 {#generating-statements}

1. **Select Year** 패널에서 드롭다운으로 **Year**를 고릅니다. 올해 또는 지난 다섯 해 중 하나를 고를 수 있습니다. 명세서 연도가 1월에 시작하지 않는다면([명세서 연도 시작 월](#statement-year-start-month) 참조) 각 항목에 "July 2025 – June 2026"처럼 전체 기간이 표시됩니다.
2. 페이지는 그 명세서 연도(1월 1일부터 12월 31일까지, 시작 월을 바꾸지 않았다면)에 날짜가 있는 헌금만 불러오므로, 교회의 헌금 이력이 여러 해라도 빠르게 열립니다. 다른 해를 고르면 요약이 그 해의 헌금으로 갱신됩니다. 연도 아래의 **Summary** 패널에는 그 해의 통계가 나오며, 명세서에 포함되는 것과 같은 헌금을 셉니다(세금 비공제 기금에만 한 헌금은 제외합니다).
   - **Total Donors** -- 헌금한 사람의 수입니다.
   - **Total Donations** -- 개별 헌금 기록의 수입니다.
   - **Total Amount** -- 그들의 헌금 합계입니다.

## 명세서 내려받기 {#downloading-statements}

**Download Options** 패널은 헌금자에게 명세서를 전달하는 두 가지 방법을 제공합니다.

### CSV 파일로 내려받기 {#download-as-csv-files}

**Individual CSV Files** 아래의 **Download ZIP**(버튼에 파일 수가 표시됩니다)을 클릭하면 헌금자마다 개별 CSV 파일이 들어 있는 ZIP 파일을 내려받습니다. 명세서를 개별적으로 이메일로 보내거나 다른 시스템으로 가져오려 할 때 유용합니다.

ZIP 파일 이름은 `giving_statements_2026.zip`입니다. 안에 있는 각 파일은 `LastName_FirstName_<person id>_2026_donations.csv`라는 이름이며, 헌금마다 헌금자가 기부한 기금별로 한 줄씩 들어 있습니다. 열은 `amount`, `donationDate`, `fundName`, `method`, `methodDetails`, `memo`입니다. 내부 메모는 포함되지 않습니다. 익명 헌금은 헌금자가 없으므로 ZIP에 들어 있지 않습니다.

### 명세서 전체 인쇄하기 {#print-all-statements}

**Printable Statements** 아래의 **Print All**(버튼에 명세서 수가 표시됩니다)을 클릭하면 선택한 해의 모든 헌금자 명세서를 인쇄용 화면으로 브라우저에서 엽니다. 불러오는 동안 "Loading statements..."가 표시됩니다. 그다음 오른쪽 위의 **Print**를 클릭하거나(또는 브라우저의 인쇄 기능을 사용하여) 프린터로 보내고, **Close**를 클릭하면 돌아갑니다. 각 명세서는 새 페이지에서 시작하므로 접어서 바로 우편으로 보낼 수 있으며, 명세서는 헌금자의 성, 이름 순으로 정렬됩니다. 인쇄 대화상자가 닫히면 페이지는 자동으로 Giving Statements로 돌아갑니다.

[웹사이트 > 외관](../website/appearance.md)에서 **Light Background Logo**를 올렸다면, 로고가 각 명세서 제목 위 가운데에 인쇄됩니다. 이는 **Print All**, 헌금자 기록에서 한 명의 명세서를 인쇄할 때, 그리고 성도가 B1.church의 **Giving** 페이지에서 직접 인쇄하는 명세서에도 적용됩니다.

:::tip
기록이 생생할 때 1월 초에 명세서를 실행하세요. 명세서를 만들기 전에 기금이 세금 공제 대상으로 올바르게 표시되었는지 다시 확인하세요. 세금 공제 기금에 대한 헌금만 포함됩니다.
:::

:::info
헌금 명세서에는 **Tax Deductible** 설정이 켜진 기금에 배정된 헌금만 포함됩니다. 기금이 세금 공제 대상으로 표시되지 않았다면 그 기금의 헌금은 명세서에 나타나지 않습니다. 이 설정은 [기금](funds.md) 페이지에서 관리할 수 있습니다.
:::

## 명세서에 담기는 내용 {#whats-on-a-statement}

**Print All**, 헌금자의 [사람 기록](person-giving.md#the-giving-view)에 있는 **Statement**, 또는 성도가 B1.church에서 인쇄하는 명세서는 모두 같은 양식을 사용합니다.

1. 교회 로고(업로드한 경우)와 **2026 Annual Giving Statement** 제목, 기간 줄("Period: Jan 1 - Dec 31, 2026", 또는 1월이 아닌 명세서 연도의 정확한 날짜), 발행 날짜와 시각입니다.
2. **Donor Information** -- 헌금자의 이름, 주소, 휴대폰, 이메일, 그리고 **Donor Number**(있는 경우)입니다. 이 정보는 교회 이름과 주소(또는 명세서 설정의 **Organization Address**와 **Tax ID**)가 나오는 **Organization** 옆에 표시됩니다.
3. 캐나다, 호주, 뉴질랜드 형식의 경우 공식 영수증 블록입니다.
4. **Statement Summary** -- **Total Contributions** 금액과, 기금별 총 헌금액을 보여 주는 **Fund Breakdown** 표입니다.
5. **Contribution Details** -- 모든 헌금의 **Date**, **Method**, **Fund**, **Memo**(한 건 이상에 메모가 있을 때만), **Amount**가 나오며, 마지막은 **Total Contributions** 행입니다.
6. **Pledge Progress** -- [캠페인](campaigns.md) 약정이 있거나 캠페인 기금에 헌금한 헌금자에게만 나옵니다. 각 **Campaign**에 대해 약정한 금액(**Pledged**), 낸 금액(**Given**), 약정 **Status**가 표시됩니다.
7. **Note** -- 명세서가 해당 연도에 받은 헌금을 요약한다는 내용, 세금 고지 문구, 설정한 경우 **Giving Note**입니다.

비공제 기금에만 간 헌금은 명세서에서 완전히 빠집니다. 공제 기금과 비공제 기금에 나뉘어 간 헌금은 두 줄 모두 나열되며, 국가별 형식에서는 비공제 부분이 "Gifts not eligible for a tax receipt"(세금 영수증 대상이 아닌 헌금)으로 따로 보고됩니다.

## 명세서 설정 {#statement-settings}

Giving Statements 페이지 상단의 **Statement format**을 클릭하거나, **Settings**로 가서 **Giving** 섹션의 편집을 클릭하세요. 명세서 항목은 **Fees & statements** 아래에 있습니다. 마치면 **Save**를 클릭하세요. 이 설정은 **Print All**, 헌금자 기록에서 인쇄하는 한 명의 명세서, 한 건짜리 영수증, 성도가 B1.church에서 인쇄하는 명세서에 적용됩니다.

### 세금 ID와 기관 주소 {#tax-id-and-organization-address}

**Standard** 형식에서는 **Tax ID**(EIN 또는 기타 세금 번호)와 **Organization Address**를 입력하면 모든 명세서와 영수증에 인쇄됩니다.

- **Organization Address**는 명세서 상단의 Organization 상자에 있는 교회 프로필 주소를 대신합니다. 비워 두면 교회 프로필 주소를 계속 사용합니다.
- **Tax ID**는 주소 아래에 "Tax ID: ..."로 인쇄됩니다. 비워 두면 Tax ID 줄이 인쇄되지 않습니다.

캐나다, 호주, 뉴질랜드 형식에서는 같은 상자의 이름이 국가별 등록 번호로 바뀌며, 두 값은 대신 공식 영수증 블록에 인쇄됩니다(아래 참조).

### 세금 고지 {#tax-disclaimer}

모든 명세서는 교회가 등록된 비영리 단체이며, 헌금에 대해 무형의 종교적 혜택 외에는 어떤 상품이나 서비스도 제공되지 않았다는 표준 문장으로 끝납니다. 자신의 문구를 쓰려면 **Tax Disclaimer**에 입력하세요. 입력한 문구는 명세서와 영수증의 표준 문장을 대신합니다. 교회 이름을 넣고 싶은 곳에 `{churchName}`을 입력하세요. 표준 문구를 그대로 쓰려면 상자를 비워 두세요.

고지 문구는 일반 텍스트로 인쇄되며 줄바꿈은 그대로 유지됩니다. 한 건짜리 영수증에서는 표준 문장과 같은 규칙을 따릅니다. 헌금의 일부라도 세금 공제 대상이 아닌 기금에 들어갔다면 고지 문구가 빠집니다.

### 명세서 연도 시작 월 {#statement-year-start-month}

세금 연도나 회계 연도가 달력과 맞지 않는다면 **Statement Year Starts In**을 첫 달로 설정하세요. 예를 들어 7월부터 6월까지의 해라면 **July**를 고릅니다. 기본값은 **January**이며, 그대로 두는 교회는 아무런 변화가 없습니다.

다른 달을 고른 경우:

- 명세서 연도는 시작하는 해로 이름이 붙습니다. 7월 시작이라면 "2025"는 2025년 7월 1일부터 2026년 6월 30일까지를 가리키며, "2025–2026"으로 표시됩니다.
- 명세서 제목은 "2025–2026 Annual Giving Statement"이고, 기간 줄에는 "Period: Jul 1, 2025 - Jun 30, 2026"처럼 정확한 날짜가 나옵니다.
- 이 페이지의 **Year** 목록, **People**에 있는 사람의 헌금 화면의 연도 버튼, **Member Giving History** 목록, B1.church의 성도 이력과 명세서는 모두 이 명세서 연도를 사용합니다.

한 건짜리 영수증은 헌금 한 건만 다루므로 영향을 받지 않습니다.

## 명세서의 헌금자 번호 {#donor-numbers-on-statements}

[사람 기록](../people/adding-people.md)에 **Donor Number**가 있으면, 명세서에서 이름과 주소 아래에 "Donor Number: ..."로 인쇄됩니다. 이는 **Print All**과 한 건짜리 영수증에도 해당합니다. 성도가 B1.church에서 인쇄하는 명세서에서도 볼 수 있습니다. 헌금자 번호가 없는 사람은 이전과 같이 인쇄됩니다.

## 명세서의 헌금 메모 {#gift-memos-on-statements}

각 명세서에는 모든 헌금의 날짜, 방법, 기금, 금액이 나열됩니다. 명세서의 헌금 중 하나 이상에 **Memo**가 있으면, 헌금자가 각 헌금의 용도를 볼 수 있도록 기금 뒤에 **Memo** 열이 추가됩니다. 메모가 없는 명세서는 네 개 열 레이아웃을 그대로 유지합니다. 헌금의 **Notes**는 내부용이므로 명세서에 나타나지 않습니다. ZIP 안의 CSV 파일에는 메모가 마지막 열로 포함됩니다.

명세서에 용도를 표시하려면, [헌금을 기록할](recording-donations.md) 때 헌금의 **Memo**로 입력하세요. 용도별로 따로 합계를 내고 싶다면 별도의 [기금](funds.md)을 만드세요.

## 명세서의 현물 헌금 {#in-kind-gifts}

금액 없이 기록된 [현물 헌금](recording-donations.md#in-kind-gifts)은 **Method** 열에 항목명과 함께 표시되며("In-Kind - Upright piano"), **Amount** 칸은 비어 있습니다. 이 헌금은 **Total Contributions**(총 헌금)에 아무것도 더하지 않으며, 이런 헌금만 받은 기금은 **Fund Breakdown**(기금별 내역)에서 빠집니다. 헌금 한 건만 있는 영수증과, 구성원이 B1.church에서 출력하는 명세서도 같은 방식으로 작동합니다. ZIP 안의 CSV 파일에서는 금액이 0이고 항목은 `methodDetails` 열에 들어 있습니다. 금액을 함께 기록한 현물 헌금은 그 금액을 출력하며 합계에 포함됩니다.

## 캐나다, 호주, 뉴질랜드의 영수증 형식 {#receipt-formats-for-canada-australia-and-new-zealand}

미국 밖의 교회는 명세서를 해당 국가의 공식 영수증 양식으로 바꿀 수 있습니다. [명세서 설정](#statement-settings)을 열고 **Statement Format**(기본값은 **Standard**)을 **Canada - CRA official receipt**, **Australia**, 또는 **New Zealand**로 설정한 뒤, 그 형식에 맞는 항목을 입력합니다. 등록 번호(**CRA Registration Number**, **ABN**, 또는 **NZ Charity Registration Number**), **Organization Address**, **Authorized Signatory Name**, 캐나다의 경우 **City of Issue**입니다. **Save**를 클릭하세요.

그러면 명세서에는 세무 당국이 요구하는 문구가 담깁니다(캐나다의 경우 CRA 참조 번호와 함께 "Official Receipt for Income Tax Purposes"). 또한 `YEAR-DONORID` 형식의 영수증 번호, 세금 공제 기금에서만 집계된 공제 가능 금액, 세금 비공제 기금 헌금을 위한 별도 줄이 포함됩니다. 헌금자가 B1.church에서 직접 명세서를 인쇄하면 같은 영수증 블록이 표시됩니다.

## 성도가 B1.church에서 보는 내용 {#what-members-see-in-b1church}

같은 **Giving** 설정 섹션이 B1.church에서 성도가 자기 헌금 페이지에서 보는 내용도 제어합니다.

- **Member Giving History**는 성도가 볼 수 있는 연도를 정합니다. 기본값은 **All years**입니다. **Through 2025**(또는 다른 연도로, [명세서 연도](#statement-year-start-month)가 1월에 시작하지 않으면 **Through 2025–2026**처럼 표시됩니다)를 고르면 그 연도까지만 볼 수 있으므로, 여러분이 허용하기 전까지 성도는 이후 연도를 보거나 인쇄할 수 없습니다. 정정과 환불을 마무리하는 동안 올해 내역을 보류하고 싶을 때 이 설정을 사용하세요. **Hidden**을 고르면 헌금 이력, 연간 합계, 명세서 인쇄 기능이 모두 제거됩니다. 성도는 여전히 헌금할 수 있습니다.
- **Giving Note**는 성도의 헌금 페이지와 헌금 이력에 표시되는 짧은 메시지이며, 여기에서 인쇄하는 명세서를 포함한 모든 헌금 명세서 하단에 인쇄됩니다. 환불 정책 같은 내용을 넣는 데 사용하세요.

이 설정은 성도가 보는 내용만 바꿉니다. 여러분은 이 페이지에서 여전히 어느 연도든 인쇄할 수 있습니다.

## 다음 단계 {#next-steps}

명세서를 만들기 전에 헌금 세부 정보를 검토해야 한다면 [헌금 보고서](donation-reports.md) 페이지를 확인하거나 개별 [배치](batches.md)를 살펴보세요. 한 헌금자의 명세서를 인쇄하거나 다시 인쇄하려면 그 사람의 기록을 열고 헌금 화면의 **Statement**를 사용하세요. 자세한 내용은 [사람 기록의 헌금](person-giving.md)을 참조하세요. 명세서의 모든 설정 항목은 [헌금 설정 참조](giving-settings.md#statement-fields)에도 나와 있습니다.
