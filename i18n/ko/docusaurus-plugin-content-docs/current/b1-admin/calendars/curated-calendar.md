---
title: "큐레이션 캘린더"
description: "B1 Admin에서 여러 그룹의 이벤트를 모으는 교회 전체 큐레이션 캘린더를 설정하고, 웹사이트, ICS 구독, 다운로드로 공유하세요."
---

# 큐레이션 캘린더

<div class="article-intro">

큐레이션 캘린더는 여러 그룹의 이벤트를 하나의 통합 캘린더 화면으로 모읍니다. 모든 사역과 그룹에서 진행되는 일을 한곳에서 보여 주는 교회 전체 캘린더를 만들기에 이상적입니다.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- 포함하려는 이벤트의 [그룹](../groups/creating-groups.md)을 설정하세요.
- 그룹 리더들이 각자 그룹에 이벤트를 추가했는지 확인하세요.
- [캘린더 만들기](./creating-calendars.md)의 기본 사항을 익혀 두세요.

</div>

## 큐레이션 캘린더 만들기 {#creating-a-curated-calendar}

1. B1 Admin에서 [점프 메뉴](../introduction.md#getting-around-with-the-jump-menu)(왼쪽 상단의 검색창)를 열고 **Calendars**를 펼친 뒤 **Calendars**를 클릭합니다.
2. **Add Calendar**를 클릭하여 새 큐레이션 캘린더를 만듭니다.
3. **Calendar Name**을 입력합니다(예: "Church Events" 또는 "This Week at Our Church").
4. **Create**를 클릭해 저장합니다.

## 캘린더에 그룹 추가하기 {#adding-groups-to-your-calendar}

1. 새 캘린더의 이름을 클릭하거나(행의 **Manage Events**를 클릭해) 캘린더를 엽니다.
2. 캘린더 위의 **Add Group**을 클릭합니다. 추가한 그룹은 페이지 왼쪽의 **Groups in Calendar** 목록에 나타납니다.
3. **Select a Group**에서 그룹을 고릅니다. 자신이 속하지 않은 그룹도 포함하여 교회의 모든 일반 그룹이 나열되며, 사역팀(serving teams)은 제외됩니다.
4. **Add all the events of the group**을 고르거나, **Add specific events**를 고른 뒤 원하는 이벤트를 클릭합니다. 그룹의 공개 이벤트만 하나씩 고를 수 있습니다.
5. **Save**를 클릭합니다.
6. 포함할 그룹을 모두 추가할 때까지 이 과정을 반복합니다.

이벤트를 따로 추가했더라도 그룹 전체를 추가했다면 이벤트는 한 번만 나열됩니다. **Groups in Calendar** 목록에는 모든 이벤트와 함께 추가된 그룹만 나타납니다.

캘린더에서 무언가를 빼려면 이벤트를 클릭한 뒤 **Remove from Calendar**를 선택합니다. 이벤트는 그룹에 그대로 남습니다. 이벤트가 그룹 전체에서 온 것이라면, 제거하면 그 그룹의 모든 이벤트가 이 캘린더에서 빠집니다.

:::tip
활성 상태인 모든 사역 그룹을 추가하면, 교회에서 매주 무슨 일이 일어나는지 회중이 전체를 파악할 수 있는 포괄적인 캘린더를 만들 수 있습니다.
:::

## 캘린더 공유하기 {#sharing-your-calendar}

큐레이션 캘린더를 설정하면 여러 방법으로 공유할 수 있습니다.

- **웹사이트에 넣기** -- 페이지에 **Calendar** 요소를 추가하면 캘린더를 월간 격자나 다가오는 이벤트 타일로 보여 줄 수 있으며, 선택 사항으로 태그 하나가 있는 이벤트로만 제한할 수 있습니다. 각 이벤트는 사이트의 자기 페이지로 연결됩니다. [Calendar 요소 사용하기](../website/page-editor.md#using-the-calendar-element)를 참조하세요.
- **B1 밖의 웹사이트에 넣기** -- 캘린더 페이지의 **Embed code**를 클릭하면, 직접 호스팅하는 다른 웹사이트에 붙여 넣을 코드를 얻을 수 있습니다([자체 웹사이트에 B1 넣기](../website/embedding.md) 참조).
- **ICS로 구독하기** -- 캘린더 위의 **Subscribe**를 클릭하고 **Copy ICS Link**("Copied to clipboard"라고 표시되면 복사 완료)를 고릅니다. 회중은 이 링크를 Google 캘린더, Apple 캘린더, Outlook 또는 다른 캘린더 앱에 붙여 넣어 동기화 상태를 유지할 수 있습니다. 이 링크는 로그인이 필요 없으므로 웹사이트나 소식지에 올려도 됩니다. 캘린더 앱은 보통 몇 시간 간격으로 자체 일정에 따라 새로 고칩니다. 피드에는 캘린더의 모든 공개 이벤트가 포함되며, 그룹의 이벤트는 개별로 고른 것뿐 아니라 그룹 전체도 포함됩니다. 반복 이벤트는 반복 규칙과 건너뛴 날짜를 그대로 유지합니다.
- **ICS 파일 내려받기** -- **Subscribe**를 클릭하고 **Download ICS File**을 골라 캘린더 앱으로 가져올 수 있는 `calendar.ics` 스냅샷을 한 번 저장합니다. 링크와 달리 내려받은 파일은 업데이트되지 않습니다.
- **인쇄** -- 캘린더 페이지의 **Print**를 클릭하면 상단에 교회 로고와 이름이 있는 인쇄용 월간 화면이 나옵니다. [캘린더 상세 페이지](./creating-calendars.md#the-calendar-detail-page)를 참고하세요.
- **이벤트 하나 공유하기** -- 이벤트를 클릭하고 **Share**를 고르면 그 이벤트만의 링크와 QR 코드가 나옵니다. [이벤트 링크 공유하기](./creating-calendars.md#sharing-an-event-link)를 참고하세요. 각 공개 이벤트 페이지에는 그 이벤트만 내려받는 *Add to my calendar*(내 캘린더에 추가) 기능도 있습니다.

[그룹의 캘린더](../groups/group-calendar.md#subscribing-to-the-calendar)에는 자체 구독 링크가 있으므로, 작은 그룹도 자기 이벤트만 구독할 수 있습니다.

:::info
그룹 리더가 자기 [그룹](../groups/creating-groups.md)에 새 이벤트를 추가하면, 그 이벤트는 큐레이션 캘린더에 자동으로 나타납니다. 새 이벤트가 추가될 때마다 큐레이션 캘린더를 직접 업데이트할 필요는 없습니다.
:::

:::note 비공개 이벤트
**공개** 이벤트만 웹사이트의 큐레이션 캘린더와 ICS 구독에 나타납니다. B1 Admin에서는 콘텐츠를 편집할 수 있는 직원이 큐레이션 캘린더에서 그룹의 **비공개** 이벤트도 볼 수 있으므로, 캘린더를 구성하는 동안 전체 일정을 확인할 수 있습니다.
:::

## 다음 단계 {#next-steps}

- [캘린더 만들기](./creating-calendars.md) -- 캘린더 만들기의 기본 익히기
- [캘린더 개요](./index.md) -- 캘린더 개요로 돌아가기
