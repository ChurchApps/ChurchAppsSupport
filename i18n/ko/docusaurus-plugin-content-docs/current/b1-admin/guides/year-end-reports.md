---
title: "가이드: 연말 헌금 보고서 생성하기"
description: "B1 Admin에서 한 해의 헌금 기록을 마무리하고, 기금의 세금 설정을 확인한 뒤, 모든 헌금자에게 세금 공제용 헌금 명세서를 생성하세요."
---

# 연말 헌금 보고서 생성하기

<div class="article-intro">

헌금 기록을 마무리하고, 기금 설정을 확인하며, 모든 헌금자에게 세금 공제가 가능한 헌금 명세서를 만드는 연말 절차를 안내합니다. 보통 전년도 기록을 1월 초에 진행합니다. 교회의 회계연도가 다른 달에 시작한다면, (4단계의) **Statement Year Starts In**을 설정하고 그 회계연도가 끝난 뒤에 이 절차를 진행하세요.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- 재무 권한이 있는 B1 Admin 계정
- 한 해 동안 기록된 헌금(온라인으로 Stripe를 통해 받은 것 및/또는 수기로 입력한 것)
- 온라인 헌금을 받는다면 Stripe 계정에 접근할 수 있을 것

</div>

## 1단계: 마지막 온라인 거래 가져오기

연말의 모든 온라인 헌금이 시스템에 들어와 있는지 확인하세요.

[누락된 헌금 가져오기](../donations/stripe-import.md) 가이드를 따라 다음을 진행하세요.

1. [점프 메뉴](../introduction.md#getting-around-with-the-jump-menu)에서 **Donations > Import Missing Gifts**를 선택합니다(헌금 제공자가 Stripe 또는 Kingdom Funding인 경우에만 나타납니다).
2. **Start Date**와 **End Date**를 연말을 포함하도록 설정합니다(예: 12월 1일 ~ 12월 31일).
3. 먼저 **Preview**를 클릭해 검토한 다음, **Import Missing**을 클릭해 마무리합니다.

:::warning
명세서를 생성하기 전에 이 가져오기를 실행하세요. 가져오지 않은 거래는 헌금자 명세서에 나타나지 않습니다.
:::

## 2단계: 헌금 보고서 검토하기

명세서를 생성하기 전에 기록이 정확한지 확인하세요.

[헌금 보고서](../donations/donation-reports.md) 가이드를 따라 다음을 진행하세요.

1. 점프 메뉴에서 **Donations > Summary**를 선택하고, **Filter Report**의 **Start Date**와 **End Date**를 한 해 전체로 설정한 뒤 **Run Report**를 클릭합니다.
2. 기금별 합계를 검토하고 은행 명세서와 비교해 불일치가 있는지 확인합니다. **Download Options**를 클릭한 뒤 CSV로 **Summary**를 선택합니다.
3. 필요하면 **Donations > Batches**에서 개별 일괄 처리를 열어 헌금자별 세부 정보를 확인합니다.

## 3단계: 기금의 세금 상태 확인하기

명세서가 정확하도록 각 기금의 세금 공제 설정이 올바른지 확인하세요.

[기금](../donations/funds.md) 가이드를 따라 다음을 진행하세요.

1. 점프 메뉴에서 **Donations > Funds**를 선택하고 각 기금의 **Tax Status**를 확인합니다.
2. 기금의 **Tax Deductible** 설정을 바꾸려면 기금의 **Edit**를 클릭합니다.

:::info
세금 공제 대상으로 표시된 기금에 대한 헌금만 헌금 명세서에 나타납니다. 세금 공제 대상이어야 하는 기금이 그렇게 표시되어 있지 않다면, 명세서를 생성하기 전에 수정하세요.
:::

## 4단계: 헌금 명세서 생성하기

헌금자에게 발급할 공식 헌금 명세서를 만드세요.

[헌금 명세서](../donations/giving-statements.md) 가이드를 따라 다음을 진행하세요.

1. 점프 메뉴에서 **Donations > Giving Statements**를 선택합니다.
2. **Statement format**을 클릭하고, 인쇄하기 전에 [명세서 설정](../donations/giving-statements.md#statement-settings)을 확인합니다. 여기에는 **Tax ID**와 **Organization Address**(입력된 경우 표준 명세서에 인쇄됨), **Tax Disclaimer**(표준 "상품이나 서비스 없음" 문장을 대신하는 자체 문구), **Statement Year Starts In**(세금 회계연도가 다른 달에 시작하지 않는다면 1월)이 있습니다. 캐나다, 호주, 뉴질랜드의 교회는 **Statement Format**을 해당 국가의 공식 영수증 양식으로 바꿀 수도 있습니다.
3. Giving Statements 페이지로 돌아와 **Year**를 선택하고 요약 통계를 검토합니다.
4. 다운로드 방법을 고릅니다.
   - **Download ZIP** — 헌금자마다 하나씩 있는 개별 CSV 파일
   - **Print All** — 명세서마다 새 페이지에 출력되는 인쇄용 보기이며, 상단에 교회 로고가 표시됩니다(로고를 업로드한 경우)

:::tip
기록이 생생할 때 1월 초에 명세서를 생성하세요. 발송 전에 문제를 찾아 고칠 시간이 생깁니다.
:::

## 5단계: 헌금자에게 전달하기

명세서가 헌금자의 손에 전달되도록 하세요.

1. 명세서를 인쇄해 우편으로 보내거나, 헌금자별 CSV를 이메일로 보냅니다.
2. 회원은 [B1.church 또는 B1 App](../../b1-church/giving/donation-history.md)에서 자신의 헌금 내역을 보고 명세서를 인쇄할 수도 있습니다.

## 완료되었습니다!

연말 헌금 보고서가 완성되었습니다. 헌금자들은 세금 공제용 명세서를 받았고, 교회의 재무 기록은 한 해에 대해 마무리되었습니다.

## 관련 문서

- [누락된 헌금 가져오기](../donations/stripe-import.md) — 온라인 거래 가져오기
- [헌금 보고서](../donations/donation-reports.md) — 헌금 추이와 합계 보기
- [기금](../donations/funds.md) — 기금과 세금 공제 설정 관리
- [헌금 명세서](../donations/giving-statements.md) — 연말 명세서 생성, 그리고 [명세서에 무엇이 들어가는지](../donations/giving-statements.md#whats-on-a-statement) 확인
- [헌금 기록하기](../donations/recording-donations.md) — 현금/수표 헌금을 수기로 입력
- [헌금 내역(웹)](../../b1-church/giving/donation-history.md) — 회원이 직접 보는 화면
- [온라인 헌금 설정 가이드](./online-giving.md) — 초기 Stripe 및 헌금 설정
