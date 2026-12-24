---
title: "등록 관리하기"
description: "B1 Admin의 등록 페이지에서 신청을 받는 행사를 찾고, 명단을 읽고, 걸러 보고, 참석자를 추가하고, 답변을 보고, CSV를 내보내고, 행사 링크를 공유하고, 등록을 취소, 복원, 승격 또는 삭제하세요."
---

# 등록 관리하기

<div class="article-intro">

행사에 등록을 켜면, B1 Admin의 **Registrations**(등록) 페이지에서 신청이 들어오는 것을 확인하고 명단을 관리할 수 있습니다. 목록 페이지에는 등록을 받는 모든 행사와 그 정원이 찬 정도가 표시됩니다. 행사의 페이지에는 각 등록과 그 사람들, 참석자 유형, 결제, 상태가 나오며, 행사 당일과 그 전 몇 주 동안 필요한 작업도 함께 있습니다.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- 행사 하나 이상에 등록을 켜 두세요 -- [행사 등록 활성화](./creating-calendars.md#enabling-event-registration)를 참고하세요
- 등록 페이지를 열고 명단을 보려면 **View Registrations**(등록 보기) 권한이 필요합니다. 명단의 내용을 바꾸려면(참석자 추가, 취소, 복원, 승격, 삭제, 결제 기록, 잔액 알림 보내기, 참석자 유형, 선택 항목, 할인 코드 편집) **Edit Registrations**(등록 편집) 권한도 필요합니다. **Edit Content**(콘텐츠 편집)로도 등록 페이지를 열 수 있으며, 행사의 등록 설정을 바꾸는 데 필요하지만 그것만으로는 명단이 보이지 않습니다. 세 권한 모두 [역할 및 권한](../settings/roles-permissions.md)의 **Content**(콘텐츠) 섹션에 있습니다. 행사 그룹의 리더는 **View Registrations** 없이도 명단을 읽을 수 있습니다.

</div>

## 등록 목록

1. B1 Admin에서 [점프 메뉴](../introduction.md#getting-around-with-the-jump-menu)(왼쪽 상단의 검색창)를 열고 **Calendars**(달력)를 펼친 다음 **Registrations**(등록)를 클릭하세요(또는 **/registrations**로 이동하세요).
2. **Event Registrations**(행사 등록) 페이지에는 등록이 켜진 모든 행사가 **Event**(행사), **Date**(날짜), **Registrations**(등록), **Tags**(태그) 열이 있는 표로 나열됩니다. **Registrations** 열에는 등록된 사람 수가 표시되며, 행사에 **Capacity**(정원)가 있으면 `people / capacity` 막대가 표시됩니다. 정원에 도달하거나 넘으면 막대가 빨간색으로 바뀝니다.
3. **Upcoming**(예정, 기본값이며 가장 가까운 순) 또는 **Past**(지난, 최신순)를 클릭하여 목록을 바꾸세요. 행사는 끝나면 **Past**로 옮겨갑니다. 반복 행사는 앞으로 남은 날짜가 있는 동안 예정 목록에 남습니다. 표 위의 줄에는 표시되는 행사 수가 나옵니다.
4. **Search events**(행사 검색)에 입력하여 제목이나 태그로 걸러 보고, **Clear**(지우기)를 클릭하여 초기화하세요.
5. 행사 이름을 클릭하면 그 행사의 등록 페이지가 열립니다.

위쪽의 **Turn on registration**(등록 켜기) 버튼(그 옆의 **Calendars** 링크 포함)은 달력으로 이동합니다. 등록은 행사 자체에서 켜기 때문입니다. 달력에서 행사를 클릭하고 **Manage Registrations**(등록 관리)를 선택하세요. 아직 등록이 있는 행사가 없다면 페이지에 같은 바로 가기와 함께 "No events have registration enabled yet."(아직 등록이 켜진 행사가 없습니다.)이 표시됩니다.

## 행사의 등록 페이지

행사 페이지(**/registrations/** 뒤에 행사 id가 붙습니다)에는 두 영역이 있습니다.

**왼쪽 열**에는 행사의 제목과 날짜, 다음 컨트롤이 있습니다.

- **Edit settings**(설정 편집) -- 명단 대신 **Registration Settings**(등록 설정) 카드를 엽니다. 여기에서 등록을 켜거나 끄고, 정원, 날짜, 질문, 가격을 설정합니다. [행사 등록 활성화](./creating-calendars.md#enabling-event-registration)와 [유료 등록](./paid-registrations.md)을 참고하세요. 명단으로 돌아가려면 **Registrations**(등록)(또는 뒤로 가기 링크)을 클릭하세요.
- **Event Registrations**(행사 등록) -- 목록 페이지로 돌아갑니다.
- **people registered**(등록된 사람 수) 집계: 등록자와 대기 중이거나 확정된 각 등록의 모든 사람을 포함하므로, 네 가족은 네 명으로 집계됩니다. **Capacity**가 있으면 `people / capacity`로 표시되며, 가득 차면 빨간색으로 바뀌는 진행 막대가 함께 나타납니다. 대기자가 있으면 *3 waitlisted*(대기 3명)처럼 그 수를 보여 주는 줄이 나타납니다.
- 태그가 있다면 행사의 **Tags**(태그)입니다.
- 행사의 **Reminders**(알림) 섹션입니다. 행사 편집기를 열지 않고도 [행사 알림](./event-reminders.md)을 설정하고 보낼 수 있습니다.

**main 영역**은 **Registrations**(등록) 카드입니다. 카드 제목에는 등록 수가 표시되며, 예를 들어 *Registrations (18)*처럼 나타납니다. 한 번의 등록에 여러 사람이 포함될 수 있으므로, 정원과 비교할 때는 **people registered**(등록된 사람 수) 집계를 보세요. 대기 중이거나 확정된 등록만 계산되며, 등록이 대기 중이면 제목에 *· 3 waitlisted*가 덧붙습니다.

## 명단 읽기

각 행은 등록 하나입니다.

| 열 | 의미 |
|--------|---------|
| **Name**(이름) | 등록에 포함된 모든 사람으로, 쉼표로 구분됩니다. 그 사람들을 불러올 수 없는 등록은 **Unknown**(알 수 없음)으로 표시됩니다. |
| **Members**(인원) | 등록에 포함된 사람 수입니다. |
| **Type**(유형) | 행사가 사용한다면, 그 등록에 포함된 사람들의 [참석자 유형](./paid-registrations.md#attendee-types)입니다. |
| **Paid / Total**(결제 / 총액) | 유료 행사의 경우 총액 대비 결제된 금액입니다. 아직 돈이 남아 있으면 미결제 잔액이 경고 배지로 표시됩니다. |
| **Status**(상태) | **Confirmed**(확정), **Pending**(보류, 자리는 잡았지만 아직 돈이 남아 있음), **Waitlisted**(대기 중), **Cancelled**(취소됨) 중 하나입니다. 대기 중인 등록에는 대기 순서도 함께 표시되며, 예를 들어 *#2*처럼 나타납니다. |
| **Date**(날짜) | 등록이 이루어진 날짜입니다. |

"You do not have permission to see who has registered."(등록한 사람을 볼 권한이 없습니다.) 메시지가 보이면, 관리자에게 등록 보기 권한을 요청하세요. 자세한 내용은 [역할 및 권한](../settings/roles-permissions.md)을 참고하세요.

행사가 참석자 유형을 사용한다면, 표 위의 알약 버튼에 각 유형의 활성 참석자 수가 표시됩니다. 예를 들어 *Adult: 14*, *Child: 9*처럼 나타납니다.

### 걸러 보기

명단에서 사람을 찾으려면 **Search names**(이름 검색)에 입력하세요. 표 위의 필터 알약 버튼으로 목록을 좁힐 수 있습니다. 알약을 클릭하면 켜지고, 다시 클릭하면 꺼집니다. 여러 개를 함께 쓸 수 있습니다.

- **Confirmed**(확정), **Pending**(보류), **Waitlisted**(대기 중), **Cancelled**(취소됨) -- 한 가지 상태만 보여 줍니다. 그 상태의 등록이 하나 이상 있을 때만 알약 버튼이 나타납니다.
- 참석자 유형마다 하나 -- 행사에 유형이 둘 이상 있을 때 나타납니다. 그 유형의 참석자가 한 명 이상 있는 등록을 보여 줍니다.
- **Balance due**(미결제 잔액) -- 아직 돈이 남아 있는 등록을 보여 줍니다. 누군가 돈을 내야 할 때만 나타납니다.
- **Unanswered questions only**(답하지 않은 질문만) -- 행사에 **Registration Questions**(등록 질문)가 있을 때 나타납니다. 아직 답하지 않은 등록을 보여 줍니다.

일치하는 항목이 없으면 명단에 "No registrations match these filters."(이 필터와 일치하는 등록이 없습니다.)가 표시됩니다.

## 명단 작업

**Registrations** 카드 상단의 버튼입니다.

- **Send Balance Reminder**(잔액 알림 보내기) -- 누군가 돈을 내야 할 때 나타납니다. 잔액이 있는 보류 또는 확정 등록자 모두에게 이메일을 보냅니다. [잔액 알림 보내기](./paid-registrations.md#sending-balance-reminders)를 참고하세요.
- **Add Attendee**(참석자 추가) -- 오프라인이나 전화로 신청한 사람을 등록합니다. 참석자 유형이 있는 행사에서는 먼저 **Type**(유형)을 고르세요. 고르기 전까지 페이지에 "Select an attendee type to continue."(계속하려면 참석자 유형을 고르세요.)가 표시됩니다. 그다음 사람을 검색하여 클릭하세요. 등록은 즉시 저장됩니다. 무료 행사는 **Confirmed**(확정)로, 유료 행사는 전체 금액이 미결제 잔액으로 남은 **Pending**(보류)으로 저장됩니다(요금은 청구되지 않습니다). 행사가 가득 찼다면, 대기자 명단이 있는 행사에서는 그 사람이 **Waitlisted**(대기 중)가 되고 이메일로 알림을 받습니다. 그렇지 않으면 "This event is at capacity. There is no room for everyone on this registration."(이 행사는 정원이 찼습니다. 이 등록에 속한 모든 사람을 수용할 자리가 없습니다.)가 표시됩니다. 같은 행사의 다른 활성 등록에 이미 있는 사람은 다시 추가할 수 없습니다.
- **Share**(공유) -- 데이터베이스 밖의 사람들이 등록할 수 있도록 행사의 공개 링크와 QR 코드를 엽니다. [행사 링크 공유하기](./creating-calendars.md#sharing-an-event-link)를 참고하세요.
- **Export CSV**(CSV 내보내기) -- `registrations-` 뒤에 행사 제목을 붙인 파일을 내려받습니다. 각 행에는 **Name**(이름), **Members**(인원), **Attendee Types**(참석자 유형), **Selections**(선택 항목)(수량 포함), **Paid**(결제), **Total**(총액), **Balance**(잔액), **Status**(상태), **Date**(날짜), 그리고 등록 질문마다 한 열이 있습니다. 현재 표시된 등록만 내보내므로, 먼저 필터를 설정하세요. 사람 기록 없이 등록한 손님은 **Guest**(손님)로 나열됩니다.

각 행의 끝에 있는 아이콘입니다(마우스를 올리면 이름이 보입니다).

- **Registration Details**(등록 세부 정보) -- 등록에 포함된 사람과 그 유형, 수량과 가격이 있는 선택 항목, **Paid**(결제)와 **Balance**(잔액), **Payments**(결제) 표, 그리고 행사에 질문이 있다면 등록자의 답변이 나오는 대화 상자를 엽니다. 여기에서 등록을 **Edit**(편집)하거나, **Record Payment**(결제 기록), **Record Refund**(환불 기록), 또는 온라인 결제에 대해 **Refund**(환불)를 할 수 있습니다. [등록 편집](./paid-registrations.md#editing-a-registration)과 [결제 및 환불 기록하기](./paid-registrations.md#recording-payments-and-refunds)를 참고하세요.
- **View Answers**(답변 보기) -- 행사에 **Registration Questions**가 있고 이 등록이 답했을 때 나타납니다. 제출된 양식을 엽니다.
- **Promote**(승격) -- 대기 중인 행의 아이콘입니다. "Promote this waitlisted registrant to confirmed?"(이 대기자를 확정으로 승격할까요?)를 확인하면 자리가 주어집니다. 그 사람에게는 자리가 생겼다는 이메일이 가고, 돈이 남아 있다면 결제될 때까지 **Pending**으로 남습니다. 등록에 속한 모든 사람을 수용할 자리가 없으면 "No spot available to promote"(승격할 자리가 없습니다)가 표시됩니다. 먼저 **Capacity**를 올리세요.
- **Cancel Registration**(등록 취소) -- "Cancel this registration?"(이 등록을 취소하시겠습니까?)라고 묻고 **Cancelled**(취소됨)로 표시합니다. 등록자는 취소 이메일을 받고, 자리는 풀리며, 행사에 대기자 명단이 있다면 자리에 들어갈 수 있는 다음 등록들이 자동으로 승격됩니다. 결제 내역은 그대로 남습니다.
- **Restore**(복원) -- 취소된 행에서는 Cancel 대신 나타납니다. 아직 돈이 남아 있으면 등록은 **Pending**이 되고, 남아 있지 않으면 **Confirmed**가 됩니다. 행사에 이제 모든 사람을 수용할 자리가 없거나, 그 행사의 참석자 유형이 가득 찼거나, 할인 코드의 사용 횟수가 남지 않았거나, 그 뒤 같은 사람이 다른 등록으로 다시 등록했다면 B1은 메시지와 함께 거부합니다.
- **Delete**(삭제) -- "Permanently delete this registration?"(이 등록을 영구적으로 삭제하시겠습니까?)라고 묻고 완전히 제거합니다. 결제가 하나라도 있는 등록은 삭제할 수 없습니다. B1은 "This registration has payments, so it can't be deleted. Cancel it instead to keep the payment records."(이 등록에는 결제가 있으므로 삭제할 수 없습니다. 결제 기록을 유지하려면 대신 취소하세요.)라고 표시합니다. 삭제하면 대기자에게 자리가 생깁니다.

:::tip
행사 당일에는 **Confirmed**와 **Pending**으로 걸러 보고, 체크인 시트를 위해 **Export CSV**를 사용하세요. 또는 이 페이지를 열어 두고 현장 등록을 위해 **Add Attendee**를 사용하세요.
:::

## 관련 문서

- [행사 등록 활성화](./creating-calendars.md#enabling-event-registration) -- 등록을 켜고 정원, 날짜, 질문, 확인 메시지를 설정하기
- [유료 등록](./paid-registrations.md) -- 참석자 유형, 선택 항목, 할인 코드, 결제, 환불, 잔액 알림
- [행사 알림](./event-reminders.md) -- 행사 전에 등록자에게 알림 보내기
- [행사 등록하기](../../b1-church/events/registering.md) -- 구성원이 신청할 때 보는 내용
- [내 등록 내역](../../b1-church/events/my-registrations.md) -- 구성원이 잔액을 결제하고 취소하는 방법
