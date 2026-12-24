---
title: "화면 관리하기"
description: "내일 예배에 준비된 FreePlay TV가 온라인 상태인지 확인하고, 화면 이름을 바꾸거나, 다른 캘린더로 옮기거나, FreePlay Admin에서 동기화하세요."
---

# 화면 관리하기

<div class="article-intro">

FreePlay Admin의 **Screens** 페이지는 교회에 연결된 모든 TV를 나열하며, 각 TV가 지금 무엇을 재생하고 있는지, 그리고 주일을 위해 준비되었는지를 보여 줍니다. 예약된 각 화면은 하나의 캘린더를 따르며, 여러 화면이 같은 캘린더를 공유할 수 있습니다. 캘린더는 [Calendars 페이지](./scheduling-the-calendar.md)에서 추가하고 편집합니다.

</div>

## 교육 영상

<YouTube id="tCi6kxTF4DY" title="Pairing and Managing Screens in FreePlay" next="Scheduling the Calendar in FreePlay" nextUrl="/docs/freeplay/scheduled-mode/scheduling-the-calendar" />

<div class="prereqs">
<h4>시작하기 전에</h4>

- [admin.freeplay.church](https://admin.freeplay.church)에서 FreePlay Admin에 로그인합니다.
- [화면을 하나 이상 연결하세요](./pairing-a-screen.md).

</div>

## Screens 페이지

페이지 상단에는 세 개의 숫자가 빠른 상태 점검을 보여 줍니다.

- **Online now** - 지난 15분 동안 체크인한 화면
- **Ready for Sunday** - 이번 주일까지 모든 콘텐츠를 내려받은 예약 화면의 수
- **Needs attention** - 오프라인이거나, 파일이 빠졌거나, 제공업체에 연결할 수 없어 이전 콘텐츠를 재생 중인 화면. 마지막 경우에는 몇 개의 행사가 **couldn't be updated**인지 표시됩니다

페이지 제목 아래 부제목에 요약이 나타나며, 예를 들어 **4 screens · 2 calendars · First Church**처럼 보입니다.

그 아래에서 **Search screens**를 사용하여 라벨, 캘린더, 재생 중인 내용으로 화면을 찾을 수 있습니다. 필터 칩으로 목록을 **All**, **Scheduled**, **Manual**, **Needs attention**, 또는 특정 캘린더 하나로 좁힐 수 있습니다. 오른쪽의 토글로 **Table**과 **Grid** 보기를 전환하며, FreePlay Admin은 이 브라우저에서 선택한 보기를 기억합니다.

각 화면에는 다음이 표시됩니다.

- **Label** - 붙인 이름이며, 그 아래에 기기 모델과 FreePlay 버전이 나옵니다. 라벨 없이 연결된 화면은 **Unnamed screen**으로 표시됩니다.
- **Calendar** - 예약된 화면이 따르는 캘린더입니다. 수동 화면은 **—**로 표시됩니다.
- **Mode** - **Scheduled** 또는 **Manual**
- **Now playing** - 지금 화면에 나오는 내용입니다. 수동 화면은 **Manual · controlled with TV remote**(수동 · TV 리모컨으로 조작)로 표시됩니다.
- **Ready through** - 화면이 내려받은 날짜입니다. 파일을 내려받지 못했다면 대신 **N files missing**(파일 N개 누락)이 표시됩니다. 새 화면은 **Waiting for first sync**(첫 동기화 대기 중), 수동 화면은 **—**로 표시됩니다.
- **Last seen** - 화면이 마지막으로 체크인한 시각입니다(예: **3 min ago**). 15분 동안 체크인하지 않은 화면은 **Offline · 3 hr ago**로, 한 번도 연결된 적이 없는 화면은 **Never seen**으로 표시됩니다.

**Present**(예약된 화면에만 해당)를 사용하면 브라우저에서 화면의 캘린더를 재생하고, **Edit**를 사용하면 설정을 바꿀 수 있습니다. 라벨을 클릭하면 그 화면의 페이지가 열립니다.

## 토요일 이메일 {#the-saturday-email}

캘린더에 연결된 화면이 일요일 준비가 안 되었을 때 FreePlay가 토요일에 이메일을 보낼 수 있습니다. 켜기 전까지는 꺼져 있습니다:

1. **Screens** 페이지에서 **Saturday email**을 클릭하세요.
2. **Send the email**을 켜세요.
3. **Who gets it**에서 사람을 고르세요. 화면을 관리할 수 있는 사람만 나열됩니다.
4. **Save**를 클릭하세요.

모든 화면이 준비되어 있으면 아무것도 보내지 않습니다.

## 화면 보기

화면의 라벨을 클릭하면 페이지가 열립니다. 왼쪽에는 다음이 있습니다.

- 화면의 라벨, 기기 모델, FreePlay 버전과, 캘린더(예: **Lobby calendar**, 클릭하면 그 캘린더가 열림) 및 모드를 나타내는 알약 모양 표시
- 상태 줄: **Online · last seen 2 min ago**, **Offline · last seen 3 hr ago**, 또는 **N files missing · last seen ...**
- **Present in browser**(예약된 화면에만 해당) - 이 화면의 캘린더를 브라우저에서 전체 화면으로 재생하며, TV에서 보이는 모습 그대로 보여 줍니다. [브라우저에서 발표하기](./scheduled-playback.md#presenting-from-a-browser)를 참고하세요.
- **Sync now**(예약된 화면에만 해당) - TV에 다음 5분마다의 체크인에서 연결된 타사 제공업체(예: 새로 넣은 Dropbox나 Google Drive 파일)의 새 콘텐츠를 가져오라고 지시합니다.
- **Edit** - 라벨, 캘린더 또는 모드를 바꿉니다.
- **More** > **Unpair** - TV의 연결을 끊습니다. TV는 다시 연결 코드를 표시합니다.
- **Paired** - TV가 연결된 날짜입니다.

페이지의 나머지 부분에는 다음 섹션이 있습니다.

- **Now and next**(지금과 다음)(예약된 화면) - 지금 재생 중인 내용과 종료 시각, 이어서 향후 7일 안의 예정 항목 최대 여섯 개입니다. 예약된 것이 없다면 기본 반복 재생과 다음 일정이 시작되는 시각을 보여 주거나, **Nothing (screen is dark)**(없음(화면 꺼짐))을 표시합니다. 화면의 캘린더 이름을 딴 **Open Lobby calendar**를 클릭하면 그 캘린더로 이동합니다.
- **Manual mode**(수동 모드)(수동 화면) - 누군가 리모컨으로 콘텐츠를 고른다는 안내이며, **Edit**를 누르면 화면이 **Scheduled**로 바뀐다는 점을 알려 줍니다.
- **Downloads**(다운로드)(예약된 화면) - 모든 것이 내려받아졌을 때의 **Ready through** 날짜, 또는 누락된 파일의 표입니다. 아직 체크인하지 않은 화면에는 **This screen hasn't reported its downloads yet**(이 화면은 아직 다운로드 상태를 보고하지 않았습니다)이 표시됩니다.
- **Device**(기기) - **Device ID**, **Platform**, **Model**, **App version**, **IP address**, **Schedule sync**(TV가 체크인하는 빈도와 현재 매니페스트 리비전), **Storage**(사용량과 여유 공간), **Last seen**, **Mode**
- **Recent**(최근) - 화면이 보고한 최근 활동으로, 최대 열 개 항목까지 표시됩니다.

:::tip
화면에 누락된 파일이 표시되면, 화면이 온라인이고 여유 저장 공간이 있는지 확인하세요. TV는 다음 체크인 때 누락된 파일을 스스로 내려받습니다.
:::

## 화면 편집하기 {#editing-a-screen}

1. 화면 옆 또는 화면의 페이지에서 **Edit**를 클릭합니다.
2. **Label**, **Calendar**, 또는 **Mode**(**Scheduled** 또는 **Manual**)를 바꿉니다.
3. **Save**를 클릭합니다.

다른 캘린더를 고르면 화면이 그 캘린더로 옮겨집니다. **Manual**을 고르면 수동 화면은 캘린더를 따르지 않으므로 **Calendar** 필드가 꺼집니다. 여기서 **＋ New calendar…**와 **New calendar name**을 사용하여 새 캘린더를 만들 수도 있습니다.

## 관련 문서

- **[화면 연결하기](./pairing-a-screen.md)** - 새 TV를 추가합니다.
- **[캘린더 일정 잡기](./scheduling-the-calendar.md)** - 캘린더를 추가하고, 각 캘린더가 재생할 내용과 기본 반복 재생을 설정합니다.
- **[TV에서 예약 재생](./scheduled-playback.md)** - "Ready through" 날짜가 TV에서 무엇을 뜻하는지 설명합니다.
