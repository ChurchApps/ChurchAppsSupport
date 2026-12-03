---
title: "캘린더 만들기"
description: "B1 Admin에서 캘린더를 만들고, 그룹을 연결하거나 .ics 파일을 가져오며, 한곳에서 이벤트, 등록, 메모를 관리하세요."
---

# 캘린더 만들기

<div class="article-intro">

B1 Admin에서 캘린더를 만들면 하나 이상의 그룹을 연결하여 이벤트를 모아 보는 화면을 구성할 수 있습니다. 이벤트는 각 그룹의 리더가 자기 그룹 안에서 관리하고, 캘린더는 그 이벤트를 한곳에 보여 줍니다. 편집 권한이 있는 관리자는 모든 그룹의 이벤트를 추가하거나 수정할 수 있습니다. 관리자가 아닌 그룹 리더는 자신이 이끄는 그룹의 이벤트만 관리할 수 있습니다.

</div>

## 교육 영상 {#training-video}

<YouTube id="UM-Wpzfrr-A" title="B1에서 캘린더, 이벤트, 공간 예약 만들기" next="B1에서 이벤트 등록 및 유료 이벤트" nextUrl="/docs/b1-admin/calendars/paid-registrations" />

<div class="prereqs">
<h4>시작하기 전에</h4>

- 캘린더에 포함하고 싶은 이벤트의 [그룹](../groups/creating-groups.md)을 먼저 설정하세요.
- **Edit Content** 권한이 필요합니다.

</div>

## 새 캘린더 만들기 {#creating-a-new-calendar}

1. B1 Admin에서 [점프 메뉴](../introduction.md#getting-around-with-the-jump-menu)(왼쪽 상단의 검색창)를 열고 **Calendars**를 펼친 뒤 **Calendars**를 클릭합니다.
2. 페이지 상단의 **Add Calendar**를 클릭합니다. 캘린더 목록 아래에 새 캘린더 양식이 열립니다.
3. **Calendar Name**을 입력합니다(예: "Youth Ministry Events" 또는 "Main Church Calendar").
4. **Create**를 클릭해 새 캘린더를 저장합니다.

나중에 캘린더 이름을 바꾸거나 삭제하려면 Calendars 페이지에서 해당 행에 마우스를 올리고 **Edit**를 클릭하세요(또는 캘린더의 상세 페이지에서 **Edit**를 클릭합니다).

## 캘린더 상세 페이지 {#the-calendar-detail-page}

캘린더를 만든 뒤 이름을 클릭하거나(또는 행에 마우스를 올리고 **Manage Events**를 클릭해) 상세 페이지를 엽니다. 이 페이지에는 두 가지 주요 영역이 있습니다.

- **왼쪽 열** -- 캘린더 이름과 작업(**New Event**, **Edit**, **Import .ics**, **Print**, **Embed code**), 대기 중인 승인으로 가는 링크, 그리고 이 캘린더에 포함된 그룹을 보여 주는 **Groups in Calendar** 목록입니다. 그룹 옆의 **Remove**를 클릭하면 캘린더에서 빠집니다.
- **주 영역** -- 연결된 그룹에서 가져온 이벤트를 보여 주는 **Calendar Events** 화면이며, 그 위에 **Subscribe**와 **Add Group** 버튼이 있습니다. **Today**, **Back**, **Next**와 **Month**, **Week**, **Day**, **Agenda** 보기로 이동할 수 있습니다. 각 이벤트는 그룹의 색으로 표시됩니다. 색은 자동으로 정해지며, 그룹은 모든 캘린더에서 같은 색을 유지합니다.

**Print**를 클릭하면 한 달 치를 인쇄할 수 있습니다. 인쇄물의 맨 위에는 교회의 밝은 배경 로고([외관](../website/appearance.md)에서 설정한 경우), 교회 이름, 캘린더 이름이 나옵니다. 이벤트 이름은 잘리지 않고 여러 줄로 줄바꿈되며, 그룹 색도 유지됩니다.

## 그룹 연결하기 {#connecting-groups}

캘린더에 이벤트가 있는 그룹은 상세 페이지 왼쪽의 **Groups in Calendar** 목록에 자동으로 나타납니다.

1. 캘린더 위의 **Add Group**을 클릭하여 그룹을 캘린더에 연결합니다.
2. **Select a Group**에서 그룹을 고릅니다. 목록에는 자신이 속한 그룹만이 아니라 교회의 모든 일반 그룹([그룹](../groups/creating-groups.md) 페이지에서 만든 그룹)이 나타납니다. 봉사팀은 나타나지 않습니다.
3. **Add all the events of the group**을 고르거나, **Add specific events**를 고른 뒤 나타나는 작은 캘린더에서 원하는 이벤트를 클릭합니다("Click to add"; 선택한 이벤트는 초록색으로 바뀌며, 다시 클릭하면 선택이 해제됩니다). 여기에서는 그룹의 **공개(public)** 이벤트만 제공됩니다. 그룹에 공개 이벤트가 없으면 대화상자에 "No events found"라고 표시됩니다.
4. **Save**를 클릭합니다.

각 이벤트는 캘린더에 한 번만 나타납니다. 그룹 전체를 추가하면, 이미 하나씩 추가해 둔 이벤트는 그룹 항목에 합쳐집니다. 캘린더에 이미 있는 그룹에서 특정 이벤트를 고르면 새로 추가되는 것은 없습니다. 그룹 전체를 추가한 경우에만 **Groups in Calendar**에 나열됩니다.

### .ics 파일 가져오기 {#importing-an-ics-file}

Google Calendar, Outlook, Apple Calendar, Planning Center 등 `.ics` 파일을 내보낼 수 있는 프로그램의 이벤트를 **Import .ics**로 가져올 수 있습니다.

1. 다른 프로그램에서 캘린더를 `.ics` 파일로 내보냅니다.
2. 캘린더 상세 페이지에서 **Import .ics**를 클릭합니다. **Import .ics Calendar** 대화상자가 열립니다.
3. 가져온 이벤트가 속할 **Group**을 고릅니다. 일반 그룹만 나열됩니다.
4. **Choose .ics file**을 클릭해 파일을 고르거나, **Or paste .ics contents here**에 파일의 내용을 붙여 넣습니다.
5. **Import**를 클릭합니다. "Imported 42 events."와 같은 메시지로 결과가 표시됩니다. 같은 파일을 두 번 가져오지 않도록 해당 파일에 대해 **Import** 버튼이 비활성화됩니다. 다시 가져오려면 다른 파일이나 그룹을 고르세요.
6. **Close**를 클릭합니다.

각 이벤트는 파일에 있는 제목, 설명, 위치, 시작과 종료, 종일 여부, 반복 규칙을 그대로 유지합니다. 제목이 없는 이벤트는 "(untitled)"로 표시되며, 한 파일에서 최대 500개의 이벤트를 가져올 수 있습니다. 가져온 이벤트는 선택한 그룹에 **Public**으로 만들어지고, 그룹은 이 캘린더에 (그룹 전체 항목으로) 추가되어 이벤트가 바로 나타납니다. 파일에 이벤트가 없으면 "No events found in the file."이, 파일을 읽을 수 없으면 "Import failed. Check the file contents."가 표시됩니다.

:::info
가져오기는 리더가 직접 입력한 것과 똑같이 그룹에 실제 이벤트를 만듭니다. 계속 바뀌는 캘린더를 가져오려면, 대신 사람들에게 [구독 링크](./curated-calendar.md#sharing-your-calendar)를 안내하고 한 번만 가져오세요.
:::

### 캘린더에서 이벤트 제거하기 {#removing-an-event-from-the-calendar}

캘린더에서 이벤트를 클릭한 뒤 **Remove from Calendar**를 클릭합니다. 이 작업은 이 캘린더에서만 이벤트를 빼며, 이벤트 자체는 그룹에 그대로 남습니다. 이벤트가 그룹 전체가 추가되어 들어온 것이라면, 제거하면 그 그룹의 이벤트가 모두 이 캘린더에서 빠집니다(이벤트는 그룹에 그대로 남습니다). 이벤트를 완전히 삭제하려면 [그룹 캘린더](../groups/group-calendar.md)에서 삭제하세요.

:::tip
그룹을 캘린더에 연결하면 이벤트를 자동으로 모을 수 있어 매우 유용합니다. 그룹 리더가 자기 [그룹](../groups/creating-groups.md)에 이벤트를 추가하면, 별도의 작업 없이 교회 전체 캘린더에 반영됩니다.
:::

:::info
교회의 여러 그룹에서 이벤트를 가져오는 하나의 캘린더를 만들고 싶다면, 간편한 방법은 [큐레이션 캘린더](./curated-calendar.md)를 참조하세요.
:::

## 이벤트 추가 및 수정하기 {#adding-and-editing-events}

이벤트를 추가하려면 캘린더 상세 페이지에서 **New Event**를 클릭하고, 수정하려면 캘린더에서 이벤트를 클릭한 뒤 **Edit**를 클릭합니다. **New Event** / **Edit Event** 양식에는 다음 항목이 있습니다.

- **Group** -- 이벤트가 속한 그룹입니다. 일반 그룹이 나열되며, 봉사팀은 나타나지 않습니다. 교회에 [이벤트 템플릿](./rooms-resources.md#event-templates)이 있다면 **Template** 상자도 나타납니다. 템플릿을 고르면 **Title**, **Description**, **Rooms**, **Resources**가 채워지고, 템플릿의 기간에 따라 **End**가 설정됩니다(먼저 **Start**를 설정하세요. 종일 이벤트에는 기간이 적용되지 않습니다). 양식을 그대로 두려면 **(no template)**을 고르세요.
- **Title**
- **Event photo** -- **Add Photo**(또는 빈 사진 상자)를 클릭하여 이미지를 고르거나 업로드합니다. 이미지는 넓은 16:9 비율로 잘립니다. **Change Photo**를 클릭하면 바꿀 수 있고, **Remove Photo**를 클릭하면 사진을 뺄 수 있습니다. 이 사진은 웹사이트의 이벤트 페이지 상단에 표시되며, 캘린더 요소가 **Upcoming events**를 보여 줄 때는 해당 타일로도 표시됩니다([웹사이트에 이벤트 표시하기](#showing-events-on-your-website) 참조).
- **Description** -- 웹사이트의 이벤트 페이지에 표시됩니다. 굵은 글씨, 목록, 링크를 지원합니다.
- **Location** -- 선택 사항입니다. 예약한 공간이 아닌 곳에서 열리는 이벤트라면 장소를 입력합니다(예: "City Park, shelter 3."). 캘린더의 이벤트 대화상자, 웹사이트 이벤트 페이지의 **Where** 항목, 캘린더 피드와 이벤트의 캘린더 파일에 표시됩니다.
- **Start**와 **End**, **Repeats**, **Visibility**(**Public** 또는 **Private**).
- **All day** -- 정해진 시간이 없는 이벤트라면 켭니다. **Start**와 **End**가 날짜 선택기로 바뀌며, 이벤트는 첫 날짜의 시작부터 마지막 날짜의 끝까지 이어집니다.
- **Tags** -- `youth, students`처럼 쉼표로 구분한 라벨입니다. 웹사이트의 캘린더 요소를 특정 태그가 있는 이벤트만 보이도록 설정할 수 있습니다. 이벤트의 등록 설정에 있는 것과 같은 **Tags** 필드입니다.
- **Who can view notes**와 **Who can post notes** -- 이벤트 메모를 읽고 추가할 수 있는 사람입니다([이벤트 메모](#event-notes) 참조). **Staff only**(기본값), **Group leaders**(이벤트 그룹의 리더), **Group members**(리더를 포함하여 이벤트 그룹의 모든 구성원) 중에서 고를 수 있습니다.
- **Rooms**와 **Resources** -- 이벤트에 공간과 장비를 예약합니다. 각 목록에는 사용 중인(active) 공간이나 자원만 분류 제목 아래에 표시되며, 공간은 이름 아래에 좌석 수와 설명이 함께 나옵니다(예: *Seats 120 · Projector and piano*). 필요한 만큼 체크합니다. 교회가 여러 개 보유한 자원은 목록 아래에 **Quantity** 상자가 나타나며, *3 available*과 같은 안내가 함께 표시됩니다. 이벤트에 필요한 수량을 입력하세요(보유 수량을 넘을 수 없습니다). 공간이나 자원을 고르면 **Setup (min before)**(사전 준비 시간)과 **Teardown (min after)**(정리 시간)을 추가하거나, **Custom reservation window**(사용자 지정 예약 기간)를 켤 수도 있습니다. [공간 또는 자원 예약하기](./availability.md#booking-a-room-or-resource)를 참조하세요. 저장하기 전에 다른 예약이나 차단 일정과 충돌하는 내용이 있으면 경고가 표시됩니다. 공간과 자원을 설정하려면 [공간, 자원 및 일정 관리](./rooms-resources.md)를 참조하세요.
- **Reminders** -- 이 섹션을 펼치면 이벤트 전에 알림을 보낼 수 있습니다. [이벤트 알림](./event-reminders.md)을 참조하세요.

새 이벤트에는 **Group**, **Title**, **Start**, **End**가 필수이며, End는 Start 이후여야 합니다. **Save**를 클릭합니다. 이벤트를 삭제하려면 편집기에서 열고 **Delete**를 클릭합니다(반복 이벤트를 삭제하면 전체 시리즈가 삭제되는지 확인을 요청합니다).

B1 앱의 **Request an Event**에서 구성원이 요청한 이벤트에는 그룹이 없습니다. 이런 이벤트를 수정하면(예: [승인](./approvals.md)에서) **Group**에 **(no group)**이 표시되며, 그룹 없이 저장하거나 속할 그룹을 고를 수 있습니다.

### 반복 이벤트 {#repeating-events}

**Repeats**를 체크하면 이벤트가 반복됩니다. 반복 옵션은 **Start**를 기준으로 하므로 먼저 **Start**를 설정하세요. 반복 설정 항목은 **Tags** 아래에 나타납니다.

- **Interval**과 **Frequency** -- 반복 주기입니다. *n*일, *n*주 또는 *n*개월마다 반복합니다. 예를 들어 2와 **Week**를 고르면 격주로 반복됩니다.
- Weekly -- 요일 버튼(**S M T W T F S**)입니다. 시작 날짜의 요일은 자동으로 선택되며, 다른 요일은 클릭해서 추가합니다.
- Monthly -- **On** 상자에서 **Monthly on day** *N*(매달 같은 날짜) 또는 **Monthly on the** *second Tuesday*(매달 같은 요일, 시작 날짜를 기준으로 계산)를 고를 수 있습니다.
- **Ends** -- **Never**(종료 없음), **On**과 **End Date**(종료 날짜), 또는 **After**와 **Occurrences**(횟수) 중에서 고릅니다.

캘린더에는 시리즈의 모든 날짜가 표시되며, 공간과 자원 예약은 모든 날짜에 대해 충돌 여부를 확인합니다. 나중에 특정 날짜 하나를 바꾸거나 삭제하려면 [반복 이벤트의 한 날짜만 바꾸기](#changing-one-date-of-a-recurring-event)를 참조하세요.

### 이벤트 복제하기 {#duplicating-an-event}

이벤트를 다시 입력하지 않고 비슷한 이벤트를 만들려면, 캘린더에서 이벤트를 클릭한 뒤 **Duplicate**를 클릭합니다. 원본 내용이 채워진 **New Event** 양식이 열립니다.

- 제목 끝에 "(Copy)"가 추가됩니다.
- 시작과 종료는 클릭한 날짜로 옮겨집니다. 반복 이벤트라면 시리즈의 첫 날짜가 아니라 클릭한 날짜가 기준이 됩니다.
- 설명, 사진, 위치, 그룹, **All day**, 공개 여부, 태그, 메모 설정이 복사됩니다.
- 같은 공간과 자원이 선택되며, 수량과 사전 준비 및 정리 시간, 사용자 지정 예약 기간도 함께 복사됩니다.

복사본은 반복되지 않으며 알림이나 등록 설정은 없습니다. 필요한 내용을 바꾼 뒤 **Save**를 클릭하세요. 복사본의 공간과 자원 예약은 새 요청이므로, 승인이 필요한 예약은 다른 예약과 마찬가지로 [승인](./approvals.md)으로 넘어갑니다. 저장하지 않고 양식을 닫으면 아무것도 저장되지 않습니다.

### 반복 이벤트의 한 날짜만 바꾸기 {#changing-one-date-of-a-recurring-event}

캘린더에서 반복되는 이벤트의 날짜를 클릭한 뒤 **Edit**를 클릭하면, 저장하거나 삭제할 때 어떤 날짜를 바꿀지 묻습니다.

- **Just this date** -- 클릭한 날짜만 대상입니다. 저장하면 그 날짜는 변경 사항이 적용된 단일 이벤트가 되고, 나머지 시리즈는 그대로 유지됩니다. 삭제하면 그 날짜만 제거되고, 시리즈가 그 날짜에 예약한 공간과 자원이 풀려 다른 이벤트가 예약할 수 있으며 [사용 가능 일정](./availability.md) 캘린더에도 사용 중으로 표시되지 않습니다.
- **This and all following dates** -- 시리즈는 클릭한 날짜의 전날에 끝납니다. 저장하면 변경 사항이 그 날짜부터 시작하는 새 시리즈가 되며, 삭제하면 남은 날짜가 모두 제거됩니다.
- **All dates** -- 이전과 같이 시리즈 전체입니다.

양식에는 시리즈의 첫 날짜가 표시되지만, **Just this date**와 **This and all following dates**를 선택하면 시간 변경 사항이 클릭한 날짜로 옮겨집니다. 분리된 날짜는 시리즈의 공간과 자원을 유지하고 자체 예약을 가지며, 시리즈의 알림은 복사되지 않습니다. 날짜를 고르지 않고 반복 이벤트를 열면(예: **Approvals**에서), 저장할 때 시리즈의 모든 날짜가 업데이트되므로 B1이 대신 확인을 요청합니다.

### 이벤트 메모 {#event-notes}

각 이벤트에는 계획과 후속 조치를 위한 메모 스레드가 있습니다. 캘린더 상세 페이지에서 이벤트를 클릭하면 대화상자에 이벤트 세부 정보(위치가 있다면 **Location** 포함), 알림, 그리고 아래의 **Notes**가 나타나며, **Edit**, **Duplicate**, **Share**, **Manage Registrations**, **Remove from Calendar** 버튼도 있습니다. 메모를 입력하고 게시하면 스레드에 추가됩니다.

콘텐츠 편집 권한이나 캘린더 관리 권한이 있는 직원은 언제나 이벤트 메모를 읽고 게시할 수 있습니다. 이벤트의 **Who can view notes**와 **Who can post notes** 설정은 이벤트 그룹의 리더나 구성원도 메모를 읽고 게시할 수 있는지를 결정합니다.

### 웹사이트에 이벤트 표시하기 {#showing-events-on-your-website}

웹사이트에 캘린더를 넣으려면 페이지에 **Calendar** 요소를 추가하고 이 캘린더를 선택합니다. 이 요소는 월간 캘린더나 다가오는 이벤트 타일 격자를 보여 줄 수 있으며, 태그 하나가 있는 이벤트로만 제한할 수도 있습니다. 방문자가 이벤트를 클릭하면 그 이벤트의 페이지가 열립니다. [Calendar 요소 사용하기](../website/page-editor.md#using-the-calendar-element)를 참조하세요.

## 이벤트 등록 켜기 {#enabling-event-registration}

모든 캘린더 이벤트에 등록을 켤 수 있으며, 그러면 구성원이 B1 웹사이트나 모바일 앱에서 신청할 수 있습니다.

1. 캘린더에서 기존 이벤트를 클릭하고(필요하면 먼저 만듭니다) **Manage Registrations**를 클릭합니다. 이벤트의 등록 페이지가 열립니다. (**Registrations** 페이지의 **Turn on registration** 버튼을 누르면 캘린더 목록으로 이동해 이벤트를 고를 수 있습니다.)
2. **Edit settings**를 클릭한 뒤 **Registration Settings** 카드에서 **Enable Registration**을 켭니다.
3. 등록 설정을 구성합니다.
   - **Capacity**(선택) -- 최대 등록 인원을 설정합니다. 무제한이면 비워 둡니다.
   - **Registration Opens** -- 등록을 시작할 날짜와 시각입니다.
   - **Registration Closes** -- 등록을 마감할 날짜와 시각입니다.
   - **Tags** -- 등록 가능한 이벤트를 분류하는 데 쓰는 쉼표 구분 라벨입니다(예: "youth, retreat, vbs").
   - **Registration Questions** -- 선택 사항으로 [양식](../forms/creating-forms.md)을 연결하면, 신청자가 등록의 일부로 추가 질문(식이 제한, 티셔츠 사이즈, 비상 연락처 등)에 답할 수 있습니다. 질문을 넣지 않으려면 **None**을 고릅니다.
   - **Enable Waitlist** -- 이벤트가 가득 차면 신청자를 돌려보내는 대신 대기자 명단에 추가할 수 있게 합니다. [유료 등록](./paid-registrations.md#waitlist)을 참조하세요.
   - **Members can cancel their own registration** -- 기본적으로 켜져 있습니다. 구성원이 교회에 연락해 취소하게 하려면 끕니다.
   - **Allow pay later (cash or check)** -- 구성원이 유료 이벤트에 지금 등록하고 현장에서 나중에 결제하도록 허용합니다. [결제 및 취소 옵션](./paid-registrations.md#payment-and-cancellation-options)을 참조하세요.
   - **Confirmation Message** -- 등록 확인 이메일에 추가되는 선택 사항의 일반 텍스트입니다. 오시는 길이나 준비물 등을 적을 수 있습니다.
4. **Save Settings**를 클릭합니다.

:::tip
같은 이벤트를 다시 설정하고 싶다면, 설정 카드 상단의 **Copy setup from another event**를 클릭하세요. 이전 이벤트의 정원, 대기자 명단, 태그, 질문, 참석자 유형, 선택 항목, 할인 코드를 복사할 수 있습니다. [다른 이벤트의 설정 복사하기](./paid-registrations.md#copying-setup-from-another-event)를 참조하세요.
:::

유료 이벤트의 경우, 같은 설정 페이지에서 가격이 있는 **Attendee Types**, 선택 사항인 **Selections**(추가 옵션), **Discount Codes**를 정의할 수 있으며, 결제는 교회의 헌금 결제 제공자를 통해 받습니다. 전체 과정은 [유료 등록](./paid-registrations.md)을 참조하세요.

등록을 켜면 구성원이 [B1.church나 B1 앱](../../b1-church/events/registering.md)에서 이벤트를 볼 때 **Register for this Event** 버튼이 표시됩니다. 양식을 연결했다면 신청자는 등록 중 **Questions** 단계를 거치며, 그 답변이 등록과 함께 저장됩니다.

:::info
Registration Questions는 Restricted로 표시되지 **않은** 양식에서만 작동합니다. Restricted 양식은 표시되지 않고 등록 중에 자동으로 건너뛰므로, 이벤트에 질문을 연결할 때는 제한이 없는 양식을 사용하세요.
:::

### 이벤트 링크 공유하기 {#sharing-an-event-link}

교회 데이터베이스에 없는 사람들을 초대하려면 이벤트 자체의 페이지를 공유하세요. 캘린더에서 이벤트를 클릭하고 **Share**를 클릭하거나, 이벤트의 등록 페이지에서 **Share**를 클릭합니다. 대화상자에 이벤트 링크와 QR 코드가 나타납니다. 복사 아이콘을 클릭하면 링크가 복사되고, **Download PNG**를 클릭하면 전단지나 슬라이드에 쓸 QR 코드를 저장할 수 있습니다. 링크를 가진 누구나 이벤트를 보고 자신의 캘린더에 추가할 수 있으며, 등록이 켜져 있으면 이름과 이메일만으로 손님으로 등록할 수 있습니다.

**Private** 이벤트는 사이트 캘린더에 표시되지 않지만, 등록을 켜면 공유할 수 있습니다. 등록이 없는 비공개 이벤트에는 공개 페이지가 없으므로 **Share** 버튼도 없습니다.

B1 앱에서는 그룹 캘린더의 이벤트에 **Share** 링크가 있으며, 이를 누르면 같은 링크가 담긴 휴대폰의 공유 시트가 열립니다.

### 등록 관리하기 {#managing-registrations}

점프 메뉴에서 **Calendars > Registrations**를 선택하면 등록이 켜진 모든 이벤트와 각 이벤트의 정원 현황이 나타납니다. 이벤트를 클릭하면 등록 명단을 관리할 수 있습니다. 참석자 추가, 상태나 유형으로 필터링, 답변 보기, CSV 내보내기, 등록 취소, 복구, 대기자 승격, 삭제를 할 수 있습니다. 명단을 보려면 **View Registrations** 권한이 필요하고, 명단을 변경하려면 **Edit Registrations** 권한이 필요합니다. 자세한 내용은 [등록 관리하기](./managing-registrations.md)를, 결제와 환불은 [유료 등록](./paid-registrations.md)을 참조하세요.

:::tip
등록 페이지의 정원 진행 막대를 보면 이벤트가 얼마나 빨리 차고 있는지 확인할 수 있습니다. 이벤트가 정원에 도달하거나 넘으면 막대가 빨간색으로 바뀝니다.
:::

## 다음 단계 {#next-steps}

- [큐레이션 캘린더](./curated-calendar.md) -- 여러 그룹에서 이벤트를 가져오는 캘린더 만들기
- [등록 관리하기](./managing-registrations.md) -- 명단 관리: 참석자 추가, 필터, 내보내기, 취소, 복구, 승격
- [유료 등록](./paid-registrations.md) -- 참석자 유형, 추가 옵션 선택, 할인 코드, 결제, 대기자 명단
- [이벤트 알림](./event-reminders.md) -- 이벤트 전에 그룹 구성원이나 등록자에게 알림 보내기
- [이벤트 등록 안내](../guides/event-registration.md) -- 이벤트 등록 설정을 단계별로 안내
- [캘린더 개요](./index.md) -- 캘린더 개요로 돌아가기
