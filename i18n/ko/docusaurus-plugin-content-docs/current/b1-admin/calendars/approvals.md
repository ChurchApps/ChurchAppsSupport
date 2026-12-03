---
title: "캘린더 승인"
description: "B1 Admin에서 대기 중인 공간 및 자원 예약 요청을 검토하고, 충돌을 확인하고, 승인하거나 거절하며, 기록에서 과거 결정을 확인하세요."
---

# 캘린더 승인

<div class="article-intro">

승인 페이지는 관리자가 대기 중인 공간 및 자원 예약 요청과, 게시 전에 승인이 필요한 캘린더 이벤트를 검토하고 처리하는 곳입니다.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- [공간 및 자원](./rooms-resources.md)에서 공간이나 자원에 **Approval Group**을 설정하세요.
- **Edit Content** 권한이나 **Resolve Calendar Conflicts & Approvals** 권한이 필요합니다(둘 다 [역할 및 권한](../settings/roles-permissions.md)의 **Content** 섹션에 있습니다). **Edit Content**가 없으면 **Calendars** 메뉴가 표시되지 않습니다. 이 경우 **Dashboard**의 대기 중인 승인 링크나 승인 이메일에서 Approvals를 여세요.

</div>

## 승인 페이지 열기 {#opening-approvals}

B1 Admin에서 [점프 메뉴](../introduction.md#getting-around-with-the-jump-menu)(왼쪽 상단의 검색창)를 열고 **Calendars**를 펼친 뒤 **Approvals**를 클릭합니다. 검토를 기다리는 예약 요청과 이벤트가 여기에 나열됩니다. 상단의 **Pending**과 **History** 버튼으로 아직 결정이 필요한 요청과 이미 결정된 요청을 전환할 수 있습니다.

## 예약 요청 {#booking-requests}

**Approval Group**이 설정된 공간이나 자원을 누군가 예약하는데, 그 사람이 해당 그룹의 구성원이 아니라면 요청이 **Room & Resource Requests** 섹션에 나타납니다. (Approval Group 구성원의 예약은 자동으로 승인됩니다.) Approval Group 구성원에게는 그룹의 새로 대기 중인 요청을 나열한 요약 이메일이 발송되며, 이 페이지로 가는 링크가 포함됩니다. 요약 이메일은 약 30분마다 발송되므로, 이메일 한 통에 여러 요청이 들어갈 수 있습니다. 각 행에는 다음이 표시됩니다.

- 이벤트 이름과 날짜/시간
- 요청된 공간이나 자원(여러 단위인 자원은 수량 포함)
- **Requested by**: 요청한 사람이며, 그 사람의 기록으로 연결됩니다.
- 요청에 충돌이 있는지 보여 주는 상태 배지

### 충돌 표시 {#conflict-indicators}

요청이 같은 공간이나 자원의 다른 예약 또는 사용 불가 시간과 겹치면 상태에 **Conflicts** 배지가 표시됩니다. 배지에 마우스를 올리면 세부 내용을 볼 수 있습니다. 겹치지 않는 요청에는 **No conflicts**가 표시됩니다. 충돌이 있는 요청은 어느 쪽이든 승인하기 전에 신중히 검토하세요.

### 승인 또는 거절 {#approving-or-rejecting}

예약 요청 위에 마우스를 올린 뒤 **Approve** 또는 **Reject**를 클릭합니다. 요청자에게 결정이 알림으로 전달되며([사유와 함께 거절하기](#rejecting-with-a-reason) 참고), "Booking approved."(예약이 승인되었습니다.) 또는 "Booking rejected."(예약이 거절되었습니다.) 메시지가 이를 확인해 줍니다. 승인된 예약은 해당 이벤트 동안 그 공간이나 자원에 고정되며, 거절된 예약은 그 시간대를 다른 사람이 쓸 수 있게 풀어 줍니다.

각 예약 요청에는 **Edit**도 있는데, 이는 예약이 속한 이벤트를 엽니다. **Delete**는 확인 후 해당 공간이나 자원 요청만 제거합니다(이벤트 자체는 남습니다). **Delete**에는 **Edit Content** 권한이 필요합니다. 두 버튼은 **History**에도 있습니다.

**Approve**를 클릭하면 **Approve booking** 대화상자가 열리며, 같은 단계에서 이벤트를 게시할 수도 있습니다.

1. **Publish to public calendar**를 체크하면 그룹 캘린더에서 이벤트가 공개됩니다. 체크하지 않으면 이벤트의 공개 상태를 바꾸지 않고 예약만 승인합니다.
2. **Publish to public calendar**를 체크하면 **Also add to calendar**에서 선택 사항으로 큐레이션 캘린더를 고를 수 있으며, 이벤트를 [큐레이션 캘린더](./curated-calendar.md)에도 추가할 수 있습니다. 추가하지 않으려면 **None**으로 두세요. (이 상자는 **Edit Content** 권한이 있을 때만 나타납니다. **Resolve Calendar Conflicts & Approvals**(캘린더 충돌 및 승인 해결) 권한만으로는 게시할 수 있지만 큐레이션 캘린더에 추가할 수는 없습니다.)
3. **Approve**를 클릭합니다.

## 사유와 함께 거절하기 {#rejecting-with-a-reason}

예약 또는 이벤트 요청의 **Reject**를 클릭하면 "Are you sure you wish to reject this request?"(이 요청을 정말 거절하시겠습니까?)라고 묻는 **Reject Request** 대화상자가 열리며, 최대 500자의 **Reason (optional)**(사유, 선택 사항) 상자가 있습니다.

1. 요청자가 이유를 알기를 원하면 사유를 입력합니다. 예: "그 주에는 홀 바닥을 다시 까는 공사를 합니다. 예배당을 이용해 보세요." 결정만 보내려면 비워 둡니다.
2. **Reject**를 클릭합니다.

요청자는 B1 앱에서 알림을 받습니다. 사유가 없으면 예를 들어 *Your request for Fellowship Hall for "Youth Lock-In" was rejected.*("Youth Lock-In"을 위한 Fellowship Hall 요청이 거절되었습니다.)라고 나오며, 사유가 있으면 입력한 내용이 콜론 뒤에 결정 내용과 함께 나옵니다. 승인도 *approved*라는 표현으로 같은 알림을 보냅니다. 알림은 구성원의 **My Requests**(내 요청) 페이지로 연결됩니다.

## 대기 중인 이벤트 {#pending-events}

구성원이 요청한 이벤트(예: B1 앱의 **Request an Event**(이벤트 요청하기)에서 요청한 것)는 날짜, **Description**, **Requested by**와 함께 **Event Requests** 섹션에 나타납니다. **Approve**를 클릭하면 **Visibility**(공개 범위)가 **Public**으로 설정되어 이벤트가 그룹 캘린더에 나타납니다. **Reject**를 클릭하면 거절되며, 이벤트는 남지만 **Private**(비공개)으로 설정되고 구성원에게 알림이 갑니다(사유를 입력했다면 그 사유와 함께, [사유와 함께 거절하기](#rejecting-with-a-reason) 참고). 결정하기 전에 요청 내용을 고치려면 **Edit**를, 확인 후 완전히 삭제하려면 **Delete**를 클릭합니다.

구성원이 요청을 제출하면, 이를 승인할 수 있는 사람들에게 B1 알림이 전송됩니다. 예를 들어 *Donald Clark requested an event: "Youth Retreat"*(Donald Clark 님이 이벤트를 요청했습니다: "Youth Retreat")와 같은 내용이며, 이 알림을 누르면 이 페이지가 열립니다. 알림을 받는 사람은 **Edit Content** 또는 **Resolve Calendar Conflicts & Approvals** 권한이 있는 사람들(이들이 없다면 도메인 관리자)이며, 요청한 구성원 본인은 제외됩니다.

구성원의 요청은 그룹에 속하지 않으므로, 편집기의 **Group**에는 **(no group)**(그룹 없음)이 표시됩니다. 그룹을 고르지 않고 저장해도 되고, 이벤트가 사역에 속한다면 그룹을 고를 수 있습니다. 구성원은 교회 건물 밖에서 열리는 이벤트를 위해 선택 사항으로 **Location**(장소)을 입력할 수 있으며, 이는 편집기의 **Location** 필드에 나타납니다.

:::tip
공간에 승인을 요구하려면 [공간 및 자원](./rooms-resources.md)에서 그 공간에 Approval Group을 설정하세요. 접근 권한이 있는 그룹은 이벤트를 만들 때 공간을 요청할 수 있고, 그 요청은 이 페이지로 들어옵니다.
:::

## 요청자와 논의하기 {#discussing-a-request}

질문하거나 세부 내용을 상의한 뒤 결정하려면, 이벤트 요청(**Pending** 또는 **History**)에서 **Discuss**(논의)를 클릭하세요. **Discuss request**(요청 논의) 창에는 이벤트 제목과 요청자가 표시되며, 교회 캘린더 직원과 해당 구성원 사이의 메시지 스레드가 있습니다. 메시지를 입력하고 보내세요. 구성원은 B1 앱의 **My Requests** 아래에서 이 스레드를 보며, 답장이 오면 알림을 받습니다. 요청에 메시지가 있으면 링크에 개수가 표시됩니다(예: **Discuss (3)**).

- 요청자와 **Edit Content** 또는 **Resolve Calendar Conflicts & Approvals** 권한이 있는 직원만 이 스레드를 읽거나 글을 올릴 수 있습니다. 스레드는 이벤트의 직원 메모와 별도이므로, 직원 메모는 구성원에게 절대 표시되지 않습니다.
- 구성원이 답장하면, 스레드에 글을 올린 직원과 요청을 승인하거나 거절한 사람에게 알림이 갑니다. 알림을 누르면 해당 요청의 스레드가 열린 상태로 이 페이지가 열립니다.
- 요청을 논의한다고 승인되거나 거절되지는 않습니다. 준비가 되면 **Approve**나 **Reject**를 사용하세요.

## 요청 안내문 작성하기 {#request-instructions}

B1 앱의 **Request an Event**(이벤트 요청하기) 페이지 맨 위에는 기본으로 "Staff will approve each room and item."(직원이 각 공간과 항목을 승인합니다.)이라고 표시됩니다. 이 줄을 여러분만의 예약 지침, 사전 통지 기간, 또는 이용 조건으로 바꿀 수 있습니다.

1. [점프 메뉴](../introduction.md#getting-around-with-the-jump-menu)에서 **Mobile**을 펼치고 **Member portal**(교인 포털)(**Portal settings** 페이지)을 클릭합니다. **Edit Church Settings**(교회 설정 편집) 권한이 필요합니다.
2. **Event request page**(이벤트 요청 페이지) 아래 **Event request instructions**(이벤트 요청 안내)에 내용을 입력합니다(최대 1,000자). 줄바꿈은 그대로 유지됩니다.
3. 페이지 하단의 **Save**를 클릭합니다.

구성원은 다음번에 페이지를 열 때 맨 위에서 여러분의 내용을 봅니다. 상자를 비우고 저장하면 기본 문구로 돌아갑니다. 구성원이 보는 내용은 [이벤트 및 공간 요청하기](../../b1-church/events/requesting-events.md)를 참고하세요.

## 요청한 사람 바꾸기 {#changing-who-a-request-is-for}

구성원을 대신해 요청을 입력한 경우(예: 사무실로 전화가 왔을 때), 그 요청은 귀하의 이름으로 나열됩니다. **Requested by** 아래 이름 옆의 교체 아이콘을 클릭하고(**Pending** 또는 **History**의 어느 섹션에서든), 구성원을 검색한 뒤 **Move to this person**을 클릭합니다. 요청 전체가 옮겨갑니다. 이벤트 요청과 그 요청에 포함된 모든 공간 및 자원 예약이 함께 이동합니다. 그러면 구성원은 승인 또는 거절 알림을 받고, B1 앱의 **My Requests**에서 요청을 보며, 요청은 그 사람의 인물 기록 중 요청 섹션에도 나타납니다. 요청을 옮긴다고 승인 여부가 바뀌지는 않습니다.

## 기록 {#history}

승인되거나 거절된 요청은 페이지에 계속 남습니다. 승인 페이지 상단의 **History**를 클릭하면 볼 수 있으며, **Pending**을 클릭하면 열린 요청으로 돌아갑니다.

- **Room & Resource Requests**에는 결정된 예약마다 이벤트, 공간이나 자원, **Requested by**, **Approved** 또는 **Rejected** 배지, 그리고 **Decided**가 나열됩니다. **Decided**에는 누가 언제 결정했는지 표시됩니다. 가장 최근에 결정된 요청이 먼저 나옵니다.
- **Event Requests**에는 결정된 이벤트마다 설명, **Requested by**, **Approved** 또는 **Rejected** 배지, 그리고 **Decided**가 나열됩니다. B1이 이 정보를 기록하기 시작하기 전에 결정된 이벤트 요청은 대신 대시(-)로 표시됩니다.

History에서도 결정을 바꿀 수 있습니다. 승인된 요청에는 **Reject** 작업이, 거절된 요청에는 **Approve** 작업이 있습니다. 승인했던 이벤트 요청을 거절하면 공개 캘린더에서도 빠집니다. 이 페이지에서 이벤트 요청을 수정하거나 삭제할 수도 있습니다.

**Requested by** 아래의 이름을 클릭하면 그 사람의 기록이 열립니다.

## 관련 문서 {#related-articles}

- [공간, 자원 및 일정 관리](./rooms-resources.md) — 예약 가능한 공간과 자원 설정
- [캘린더 만들기](./creating-calendars.md) — 캘린더와 이벤트 관리
- [이벤트 및 공간 요청하기](../../b1-church/events/requesting-events.md) — 구성원이 요청을 제출하는 방법
