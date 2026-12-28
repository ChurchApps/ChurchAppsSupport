---
title: "이벤트 알림"
description: "B1 Admin에서 푸시, 이메일, 문자 이벤트 알림을 설정하세요. 발송 시점, 수신자, 사용자 지정 메시지를 정해 사람들이 제때 알림을 받도록 합니다."
---

# 이벤트 알림

<div class="article-intro">

이벤트 알림은 이벤트가 열리기 전에 적절한 사람들에게 자동으로 알려 줍니다. 예를 들어 "놓치지 마세요! 건강 워크숍이 내일 오전 9시에 시작합니다."와 같은 메시지입니다. 이벤트에서 알림을 한 번 설정하면, B1이 정해진 시간에 푸시 알림, 이메일, 그리고 교회에 문자 발송이 설정되어 있다면 문자 메시지로 보내 줍니다. 구성원은 자신의 [알림 설정](../../b1-church/getting-started/notification-preferences.md)에서 받을 알림을 직접 고를 수 있습니다.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- 알림을 보낼 이벤트를 먼저 만드세요([캘린더 만들기](./creating-calendars.md) 참조).
- 등록한 참석자에게 알리려면 이벤트에서 [등록을 켜세요](./creating-calendars.md).
- 그룹 전체에 알리려면 이벤트가 구성원이 있는 [그룹](../groups/creating-groups.md)에 속해 있어야 합니다.

</div>

## 알림 설정하기 {#setting-up-a-reminder}

알림은 이벤트의 **Reminders** 섹션에서 설정합니다. 펼치면 설정이 보입니다.

- **새 이벤트를 만들 때**는 **New Event** 편집기 하단의 **Reminders** 섹션을 펼칩니다. 이벤트를 저장하면 알림도 함께 저장됩니다.
- **기존 이벤트**는 다음 위치 중 한 곳의 **Reminders** 섹션을 사용하고, 섹션 안의 **Save** 버튼을 클릭합니다. 캘린더에서 이벤트를 클릭할 때 열리는 대화상자, **Edit Event** 편집기, 또는 이벤트의 등록 페이지(**Calendars > Registrations**에서 이벤트 선택)입니다.

1. **Enable reminders**를 켭니다.
2. 보낼 시점인 **When (up to 3)**을 고릅니다. **7 days before**(7일 전), **3 days before**(3일 전), **1 day before**(1일 전), **Day of**(당일) 중에서 고를 수 있습니다. **1 day before**는 처음부터 선택되어 있습니다. 세 개를 고르면 나머지는 비활성화되고 섹션에 "Maximum of 3 times selected"가 표시되며, 하나를 해제하기 전까지 유지됩니다. 시점을 하나도 고르지 않으면 **Save**는 비활성화됩니다.
3. 알림을 보낼 **Time of day**(시각)를 설정합니다(기본값은 **9:00 AM**이며, 교회의 [시간대](../settings/church-settings.md#time-zone) 기준입니다).
4. **Who**에서 알림을 받을 사람을 고릅니다(아래 [누가 알림을 받나요](#who-gets-reminded) 참조).
5. 선택 사항으로 **Message (optional**)를 추가합니다. 비워 두면 기본 문구를 사용하고, 직접 작성할 수도 있습니다. `{{eventTitle}}`을 넣으면 이벤트 이름으로 바뀝니다.
6. **Channels**를 고릅니다. **Push** 알림과 **Email**은 기본으로 켜져 있으며, 교회에 [문자 제공업체](../settings/church-settings.md#texting)가 연결되어 있다면 **Text**도 선택할 수 있습니다.
7. **Save**를 클릭합니다(또는 새 이벤트를 저장합니다).

이벤트의 알림을 멈추려면 **Enable reminders**를 끄고 저장하세요.

이미 저장된 이벤트에서는 설정을 바꿀 때마다 **live preview**가 대략 몇 명에게 알림이 가는지(*~24 people will be reminded*), 연락할 수 없는 참석자가 몇 명인지(*2 unlinked attendees*), 다음 발송 예정 시각이 언제인지(*Next: Mar 3, 9:00 AM, Mar 9, 9:00 AM*) 보여 줍니다. 저장하기 전에 알림이 올바른지 확인할 수 있습니다. 새로 만든 이벤트는 저장하기 전까지 미리 보기가 없습니다.

### 알림 바로 보내기 {#send-now}

저장된 이벤트에서는 **Save** 옆에 **Send now** 버튼이 있습니다. 이 버튼을 누르면 **Who** 설정에 해당하는 모든 사람에게 선택한 채널로 알림이 즉시 발송됩니다. 막판에 바뀐 일정이나 예약을 깜빡한 알림을 보낼 때 편리합니다. **Send now**는 **Enable reminders**를 켠 상태로 알림을 저장한 뒤에만 사용할 수 있습니다. 메시지와 수신자가 최신인지 확인할 수 있도록 먼저 변경 사항을 저장하세요. 발송 후에는 결과가 한 줄로 표시됩니다. 예를 들면 *Sent to 24 people*, 또는 **Text** 채널을 켠 경우 *Sent to 24 people · 20 texted, 4 skipped*처럼 표시되고, 문자가 제외된 이유가 뒤따릅니다. 바로 보내기는 예약된 알림을 바꾸지 않으므로, 예약된 알림은 설정한 시각에 그대로 발송됩니다.

## 누가 알림을 받나요 {#who-gets-reminded}

**Who** 설정은 알림을 받을 사람을 정합니다.

- **Registrants only**(등록자만) -- 이벤트에 등록하고 사람 기록에 연결된 모든 사람입니다. 등록이 켜진 이벤트의 기본값이므로, 소규모 등록 행사의 알림이 실수로 그룹 전체에 가는 일이 없습니다.
- **Heads / registrants only**(대표 등록자만) -- 등록 명단의 가족 구성원 모두가 아니라, 등록 한 건마다(등록한 사람에게) 알림 하나를 보냅니다.
- **Group members**(그룹 구성원) -- 이벤트의 그룹에 속한 모든 사람입니다. 이벤트가 등록을 사용하지 않을 때의 기본값입니다.
- **Auto**(자동) -- 등록이 켜져 있으면 등록자에게, 그렇지 않으면 그룹에게 보냅니다.

:::info
이름만 입력하고 사람 기록에 연결되지 않은 게스트는 알림을 받을 수 없습니다. 발송할 계정, 기기, 이메일이 없기 때문입니다. 미리 보기에서 이 그룹에 해당하는 참석자 수를 알려 주므로 예상치 못한 일이 없습니다. 커뮤니케이션 수신을 거부한 구성원도 건너뜁니다.
:::

## 알림이 발송되는 시점 {#when-reminders-are-sent}

- 알림은 교회 현지 시간대에서 **설정한 시각**에, 선택한 각 시점에 발송됩니다.
- 이벤트의 **날짜나 시간을 바꾸면** 보류 중인 알림이 자동으로 다시 예약됩니다. 알림을 따로 수정할 필요가 없습니다.
- 이벤트를 **삭제하면**(또는 반복 이벤트의 한 회차를 취소하면) 보류 중인 알림이 자동으로 취소됩니다.
- 반복 이벤트는 자동으로 처리됩니다. 다가오는 회차마다 각자 알림을 받습니다.

:::tip
**Push**와 **Email**을 모두 선택하면, 각 알림은 구성원의 로그인된 기기에 푸시 알림으로, 동시에 이메일로 전달됩니다. 푸시가 실패했다고 이메일을 보류하지 않습니다. 실제로 어떤 채널로 알림을 받을지는 구성원이 [알림 설정](../../b1-church/getting-started/notification-preferences.md)에서 알림 유형별로 정합니다. 따라서 이벤트 알림의 이메일을 꺼 둔 구성원은 푸시만 받습니다.
:::

## 문자 알림 {#text-reminders}

**Text** 채널은 교회에 문자 제공업체가 연결되어 있을 때만 나타납니다. 문자는 교회의 문자 제공업체를 통해 발송되며, 문자 한 통마다 교회에 비용이 들 수 있습니다. 문자는 푸시나 이메일 알림에 **추가로** 발송되며, 다음 조건을 모두 충족하는 사람에게만 보냅니다.

- [알림 설정](../../b1-church/getting-started/notification-preferences.md)에서 **Text messages**를 켜 두었고,
- 프로필에 휴대폰 번호가 있는 사람.

문자 메시지를 보낼 권한이 있는 직원은 사람의 [기록](../people/adding-people.md#text-reminders)에서, 휴대폰 번호 아래 줄의 **Text reminders**를 켤 수 있습니다. **Text**가 포함된 알림에서 **Send now**를 클릭하면 B1이 몇 명에게 문자를 보냈고 몇 명을 건너뛰었는지 보여 줍니다(예: *Sent to 2 people · 1 texted, 1 skipped*).

각 문자는 교회 이름으로 시작하며, 한 통의 문자 메시지로 제한되고, "Reply STOP to opt out."(수신 거부는 STOP으로 답장하세요.)로 끝납니다. STOP으로 답장한 사람은 교회의 문자를 더 받지 않습니다. STOP 답장이 B1에 전달되도록 [문자 설정](../settings/church-settings.md#texting)에 있는 **Inbound (STOP) webhook URL**을 문자 제공업체의 수신 메시지 webhook에 붙여 넣으세요.

교회가 [WhatsApp](../settings/whatsapp.md)으로 문자를 보내는 경우, B1 앱에서 채널은 **WhatsApp**으로 표시되며, 알림은 승인된 **Reminder** 템플릿으로 발송됩니다.

## 구성원이 직접 정할 수 있는 것 {#what-members-can-control}

알림은 항상 구성원의 [알림 설정](../../b1-church/getting-started/notification-preferences.md)을 따릅니다. 구성원은 다음을 할 수 있습니다.

- 다른 알림은 켜 둔 채 푸시, 이메일, 또는 문자에 대해 **Event Reminders**를 끄기
- **Text messages**로 문자 알림을 켜거나 끄기
- **quiet hours**(조용한 시간)를 설정하여 급하지 않은 알림이 적절한 시간까지 기다리게 하기

구성원이 이벤트 알림을 거부한 선택은 재정의할 수 없습니다. 이렇게 해야 B1이 스팸 방지 규칙을 지키고, 구성원이 자기 받은편지함을 직접 관리할 수 있습니다.

## 봉사 알림 {#serving-reminders}

계획에 배정된 봉사자는 계획의 세부 정보가 담긴 별도의 **serving reminder**(봉사 알림)를 받습니다. 아직 응답하지 않은 경우 이메일 안에 바로 **Accept / Decline**(수락 / 거절) 버튼이 표시됩니다. 이 알림은 캘린더 이벤트가 아니라 계획 유형에서 설정하며, 문자로도 보낼 수 있습니다. 봉사자 배정과 알림의 작동 방식은 [봉사자 알림](../serving/plans.md#volunteer-reminders)과 [주일 봉사자](../guides/sunday-volunteers.md)를 참조하세요.

## 다음 단계 {#next-steps}

- [알림 설정](../../b1-church/getting-started/notification-preferences.md) -- 구성원이 직접 정할 수 있는 항목
- [등록 관리](./managing-registrations.md) -- 알림을 설정할 수 있는 등록 페이지
- [이벤트 등록 안내](../guides/event-registration.md) -- 알림이 참석자에게 도달하도록 등록 설정하기
- [캘린더 만들기](./creating-calendars.md) -- 캘린더 설정으로 돌아가기
