---
title: "그룹 페이지"
description: "B1 Admin에서 그룹 페이지 둘러보기: 세부 정보와 상태 표시, Edit, Email, Text, Notify, Share, Duplicate 작업, 그리고 Members, Sessions, Calendar, Linked forms, Leader notes, Health 섹션."
---

# 그룹 페이지

<div class="article-intro">

B1 Admin의 모든 그룹에는 자체 페이지가 있습니다. 왼쪽에는 그룹이 무엇인지와 어떤 기능을 켜 두었는지가 표시되고, 오른쪽에는 구성원, 출석 세션, 캘린더, 연결된 양식, 리더 메모, 건강도의 요약이 있으며, 각각 전체 보기로 가는 링크가 있습니다. 이 페이지는 무엇이 어디에 있는지, 어떤 권한에 어떤 버튼이 나타나는지, 봉사 팀과 비공개 그룹이 어떻게 다른지 설명합니다.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- 그룹이 하나 이상 있어야 합니다. [그룹 만들기](./creating-groups.md)를 참조하세요.
- 전체 그룹 목록을 열려면 **Edit Groups**, **View Group Members**, 또는 **View People**이 필요합니다(또는 **View People Names Only**와 함께 **View Attendance** 또는 **Edit Attendance**). 이런 권한이 없는 그룹 리더는 [대시보드](../dashboard.md#my-tasks-and-my-groups)의 **My Groups**(내 그룹)에서 자기 그룹을 엽니다. [역할 및 권한](../people/roles-permissions.md)을 참조하세요.

</div>

## 그룹 열기

[점프 메뉴](../introduction.md#getting-around-with-the-jump-menu)(B1 Admin 왼쪽 상단의 검색창)를 열고 **People**을 펼친 다음 **Groups**를 클릭하고, 그룹 이름을 클릭하세요. 그룹은 대시보드의 **My Groups**, 사람 프로필의 **Groups** 섹션, [출석](../attendance/index.md) 페이지의 **Rooms** 목록, [그룹 건강도](./groups-health.md) 표에서도 열 수 있습니다. 각 그룹에는 **/groups/**에 ID를 붙인 형식의 웹 주소가 있으므로 즐겨찾기에 추가할 수 있습니다.

## 그룹의 세부 정보

왼쪽 열은 그룹의 정체성을 보여 줍니다.

- 그룹 **사진**(설정하지 않았다면 일반 그룹 아이콘), 그룹 **이름**, **분류**. 봉사 팀은 분류 대신 여기에 **Team**(팀)이 표시됩니다.
- 입력되어 있다면 큰 글씨의 **Meeting Time**(모임 시간)과 그 아래의 **Meeting Location**(모임 장소).
- 일반 텍스트로 표시되는 그룹 **설명**.
- 상태 칩 줄. 설정이 켜져 있으면 초록색 체크, 꺼져 있으면 회색 X가 표시됩니다. 항목은 **Track Attendance**(출석 추적), **Print Nametag**(이름표 인쇄), **Parent Pickup**(부모 픽업), **Discussions**(토론), **Announcements**(공지)입니다. 꺼진 상태도 계속 보이므로, 채팅 피드나 체크인 옵션이 꺼져 있는지 한눈에 알 수 있습니다.
- 그룹의 **labels**(라벨)와, 그 뒤에 배정된 **service times**(예배 시간).

이 모든 항목은 그룹 설정에서 가져옵니다. 각 항목의 의미와 바꾸는 방법은 [그룹 설정 구성하기](./creating-groups.md#configuring-group-settings)를 참조하세요.

## 작업

세부 정보 아래에는 그룹의 작업이 있습니다. B1 Admin은 내 권한이 허용하는 작업만 보여 줍니다.

| 작업 | 하는 일 | 보는 사람 |
|--------|--------------|-------------|
| **Edit**(편집) | **Group Details**(그룹 세부 정보) 양식을 엽니다. 여기서 그룹을 **Archive**(보관)하거나 **Delete**(삭제)할 수도 있습니다. [그룹 설정 구성하기](./creating-groups.md#configuring-group-settings)를 참조하세요. | **Edit Groups** |
| **Email**(이메일) | 이메일 주소가 있는 모든 구성원에게 이메일을 보냅니다. [그룹 구성원에게 이메일 보내기](./group-members.md#emailing-group-members)를 참조하세요. | **Edit Group Members** |
| **Text**(문자) | 휴대폰 번호가 있고 수신을 거부하지 않은 모든 구성원에게 문자를 보냅니다. [그룹 구성원에게 문자 보내기](./group-members.md#texting-group-members)를 참조하세요. | **Send Text Messages**, 그리고 [문자 제공업체](../settings/church-settings.md#texting)가 연결된 경우에만 |
| **Notify**(알림) | B1.church 앱을 사용하는 구성원에게 푸시 알림을 보냅니다. [그룹 구성원에게 푸시 알림 보내기](./group-members.md#sending-push-notifications-to-group-members)를 참조하세요. | **Edit Group Members** |
| **Share**(공유) | 교회 B1.church 사이트에 있는 그룹 페이지의 링크와 QR 코드를 보여 줍니다. [그룹 링크 공유하기](./creating-groups.md#sharing-a-group-link)를 참조하세요. | 비공개도 보관도 아닌 일반 그룹이라면 모두 |
| **Duplicate**(복제) | 그룹의 설정을 새 그룹으로 복사합니다. [그룹 복제하기](./creating-groups.md#duplicating-a-group)를 참조하세요. | **Edit Groups** |

그룹을 편집하는 동안에는 저장하거나 취소할 때까지 작업 버튼이 숨겨집니다.

## 섹션

페이지 오른쪽에는 영역마다 짧은 요약이 있습니다. 각 요약은 같은 자리에서 전체 보기를 여는 **All members**(모든 구성원) 같은 링크로 끝나며, 요약으로 돌아가려면 상단의 그룹 이름과 함께 있는 **Back to**(돌아가기) 링크를 클릭하세요. (보기를 옮길 때마다 주소창이 바뀌므로, 그룹의 구성원 목록이나 세션으로 바로 가는 링크를 즐겨찾기에 추가하거나 공유할 수 있습니다.)

### 구성원

최대 여섯 명의 구성원 이름을 칩으로 보여 주며, 리더의 이름 뒤에는 **Leader**가 붙습니다. 그다음 구성원과 리더의 수를 보여 주고, 가입을 기다리는 사람이 있으면 대기 중인 요청 수(예: "2 pending")를 표시합니다. 사람을 볼 수 있다면 이름은 사람 기록으로 연결되는 링크입니다. **All members**를 클릭하면 구성원 목록이 열리며, 여기서 구성원을 추가하고 제거하고, 리더를 지정하고, 가입 요청을 승인하고, 구성원에게 메시지를 보내고, 인쇄하고, 내보낼 수 있습니다. [그룹 구성원](./group-members.md)과 [그룹 가입 요청](./group-join-requests.md)을 참조하세요.

이름을 보려면 **View Group Members**, **View Attendance**, 또는 **Edit Attendance**가 필요합니다. 그렇지 않으면 **All members** 링크만 나타납니다.

### 세션 {#sessions}

출석을 추적하는 그룹에는 가장 최근 세션의 날짜("Latest Mar 3, 2026"(최근 2026년 3월 3일))와 그룹의 세션 수가 표시됩니다. **All sessions**(모든 세션)를 클릭하면 세션 목록이 열리며, 여기서 출석을 기록합니다. [출석 기록하기](../attendance/recording-attendance.md)를 참조하세요.

**Track Attendance**가 꺼져 있으면 이 섹션에는 "Turn on attendance tracking to record sessions and check-ins for this group."(이 그룹의 세션과 체크인을 기록하려면 출석 추적을 켜세요.)이 표시됩니다. **Edit Groups** 권한이 있는 사람은 그룹 설정을 열지 않고도 여기에서 바로 **Enable Attendance**(출석 켜기)를 클릭해 켤 수 있습니다. [그룹 페이지에서 출석 추적 켜기](../attendance/recording-attendance.md#turning-on-attendance-tracking-from-the-group-page)를 참조하세요.

### 캘린더

그룹의 다음 이벤트(**Next**로 표시) 또는 예정된 것이 없을 때는 가장 최근 이벤트(**Last**)의 제목과 날짜를 보여 줍니다. **All events**(모든 이벤트)를 클릭하면 그룹의 이벤트를 보고, 한 시즌의 모임을 한꺼번에 추가할 수 있습니다. [그룹 캘린더](./group-calendar.md)를 참조하세요.

### 연결된 양식 {#linked-forms}

독립형 양식이 하나 이상 [그룹에 연결된](../forms/creating-forms.md#linking-a-form-to-a-group) 경우에만 나타나며, 그룹의 리더와 **Form Admin**(양식 관리자) 권한이 있는 사람에게만 보입니다. 각 양식에는 **Open**(열림) 또는 **Closed**(닫힘)가 표시됩니다. 양식 관리자는 양식을 클릭해 열거나, **All forms**(모든 양식)를 클릭해 양식 페이지로 이동할 수 있습니다. [연결된 양식](./group-members.md#linked-forms)을 참조하세요.

### 리더 메모

이 그룹의 리더인 경우에만 나타납니다. 가장 최신 메모와 메모의 개수를 보여 주며, **All notes**(모든 메모)를 클릭하면 그룹 리더만 볼 수 있는 메모를 읽고 쓸 수 있습니다. [리더 메모](./group-members.md#leader-notes)를 참조하세요.

### 건강도 {#health}

"12 members · 3 joined · 1 left in 90 days"(구성원 12명 · 최근 90일간 3명 가입 · 1명 탈퇴)를 보여 줍니다. **See health**(건강도 보기)를 클릭하면 그룹의 구성원, 출석, 연령, 성별 차트가 나타납니다. [한 그룹의 건강도](./groups-health.md#one-groups-health)를 참조하세요. 이 섹션에는 **View Group Members** 권한이 필요합니다.

## 봉사 팀과 사역

[봉사](../serving/index.md) 영역의 봉사 팀과 사역은 그룹으로 저장되며 같은 페이지에서 열리지만, 요약은 생략됩니다.

- **팀**은 바로 구성원 목록으로 열리며, 그 아래에 **Block-out dates**(차단 날짜) 카드가 있습니다. **Edit Plans** 권한이 있는 직원은 여기에 자원봉사자가 봉사할 수 없는 날짜를 기록합니다. [차단 날짜](../serving/plans.md#block-out-dates)를 참조하세요. 정체성 열에는 분류 대신 **Team**이 표시되며, **Meeting Location**(모임 장소)만 나타납니다(모임 시간, 설명, 상태 칩은 없습니다). 팀을 편집하면 **Group Name**(그룹 이름)과 **Meeting Location**만 제공됩니다.
- **사역**은 바로 구성원 목록으로 열립니다.

팀과 사역에는 Sessions, Calendar, Health 섹션이 없으며 주 그룹 페이지에도 나타나지 않습니다. **Serving**에서 관리하세요.

## 비공개 그룹

**Confidential group**(비공개 그룹)으로 표시된 그룹은 그룹 목록에서 빠지며, 구성원이 아닌 사람이 **View Group Members**, **Edit Groups**, **View People** 권한이 없는 경우 페이지를 열면 대시보드로 이동합니다. 그룹의 구성원은 언제나 그룹을 열 수 있습니다. [그룹 설정 구성하기](./creating-groups.md#configuring-group-settings)를 참조하세요.

## 누가 무엇을 할 수 있나요 {#who-can-do-what}

| 하려는 일 | 필요한 권한 |
|------------|----------|
| 그룹 목록과 그룹 페이지 열기 | **Edit Groups**, **View Group Members**, 또는 **View People**. 또는 **View People Names Only**와 **View Attendance** 또는 **Edit Attendance**. 또는 구성원(내 그룹의 경우) |
| 그룹 추가, 편집, 복제, 보관, 복원, 삭제, 보관된 그룹 보기, 그룹 목록 내보내기, **Enable Attendance** 켜기 | **Edit Groups** |
| 구성원 이름, 그룹 건강도, 그룹의 대기 요청 수 보기, 명단 인쇄 | **View Group Members**(출석을 기록할 수 있는 사람에게도 구성원 이름이 보입니다. 리더는 자기 그룹의 명단을 인쇄할 수 있습니다) |
| 구성원 추가와 제거, 리더 지정과 해제, 가입 요청 승인 또는 거절, 그룹에 이메일이나 알림 보내기, 구성원에게 앱 내 메시지 보내기, 그룹 페이지의 **pending requests** 버튼 보기 | **Edit Group Members** |
| 그룹에 문자 보내기 | **Send Text Messages**와 연결된 문자 제공업체 |
| 그룹에서 구성원의 프로필 열기 | **View People** |
| 세션 추가 및 출석 저장 | **Edit Attendance** |
| 각 세션에 누가 참석했는지와 출석 수 보기 | **View Attendance**, 또는 그룹을 이끄는 리더 |
| B1 Admin에서 그룹의 이벤트 추가 | **Edit Content**, 또는 그룹을 이끄는 리더 |
| B1 Admin에서 그룹 이벤트 삭제 | **Edit Content** |
| 리더 메모 읽고 쓰기, 연결된 양식 보기 | 그룹을 이끄는 리더(연결된 양식은 **Form Admin**에게도 보입니다) |

권한 이름은 **Edit Permissions** 패널에 표시된 그대로입니다. [권한 구성하기](../settings/roles-permissions.md#configuring-permissions)를 참조하세요.

## 관련 문서

- [그룹 만들기](./creating-groups.md) -- 그룹과 그 설정 구성하기
- [그룹 구성원](./group-members.md) -- 구성원과 리더를 추가하고 그룹과 소통하기
- [그룹 캘린더](./group-calendar.md) -- 그룹 모임 일정 잡기
- [출석 기록하기](../attendance/recording-attendance.md) -- 그룹 페이지에서 세션과 출석 관리하기
- [그룹 건강도](./groups-health.md) -- 구성원과 출석 추세
