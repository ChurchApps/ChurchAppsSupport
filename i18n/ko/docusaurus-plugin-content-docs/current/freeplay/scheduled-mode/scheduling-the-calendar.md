---
title: "캘린더 일정 잡기"
description: "FreePlay Admin에서 캘린더를 추가하고, 화면을 연결하고, 재생목록, 예배 계획, 제공자 폴더를 매주 또는 일회성 행사로 예약하세요. 행사 사이에는 기본 반복 재생이 실행됩니다."
---

# 캘린더 일정 잡기

<div class="article-intro">

FreePlay Admin의 **Calendars** 페이지는 화면이 무엇을 언제 재생할지 제어합니다. 각 캘린더는 주간 일정이며, 보통 로비나 어린이 공간처럼 한 장소를 위한 것입니다. 그 캘린더에 연결된 모든 화면은 캘린더에 있는 내용을 재생합니다. 재생목록, 예배 계획, 제공자 폴더에 대한 행사를 추가하고, 매주 반복하거나 한 번만 재생하도록 설정하세요. 행사 사이에는 캘린더의 기본 반복 재생이 실행됩니다.

</div>

## 교육 영상

<YouTube id="DwXM9T9q3OU" title="Scheduling the Calendar in FreePlay" next="Setting Up FreePlay on Your TV" nextUrl="/docs/freeplay/getting-started" />

<div class="prereqs">
<h4>시작하기 전에</h4>

- [admin.freeplay.church](https://admin.freeplay.church)에서 FreePlay Admin에 로그인합니다.
- [재생목록을 만들거나](./building-playlists.md), B1 Admin에서 계획 유형을 설정해 둡니다.

</div>

## 캘린더 추가하기

1. **Calendars**로 이동합니다.
2. 아직 캘린더가 없다면 **Add calendar**를 클릭합니다. 이미 있다면 캘린더 탭 끝의 **Add calendar** 탭을 클릭합니다.
3. **Name**을 입력합니다. 보통 "Lobby"나 "Kids Wing"처럼 장소 이름을 씁니다.
4. **Default loop** 재생목록을 고르거나, **None — screens go dark**(없음 — 화면 꺼짐)로 둡니다. 기본 반복 재생은 예약된 내용이 없을 때 항상 재생됩니다.
5. **Add calendar**를 클릭합니다.

화면을 연결하거나 편집하는 중에 **Calendar** 필드에서 **＋ New calendar…**(새 캘린더…)를 선택하거나, 명령 팔레트(**Ctrl+K** 또는 **⌘K**)에서 **Add calendar**를 선택해도 캘린더를 추가할 수 있습니다.

:::info
캘린더는 예전에 **screen groups**(화면 그룹)라고 불렸으며, **Screens** 페이지의 **Groups** 보기에서 관리되었습니다. 이제 각 그룹은 **Calendars** 페이지의 캘린더가 되었으며, 같은 화면, 일정, 기본 반복 재생을 그대로 가집니다. 캘린더나 그룹 보기로 가는 이전 링크는 **Calendars** 페이지를 엽니다.
:::

## 캘린더 읽기

1. **Calendars**로 이동합니다.
2. 상단의 탭에서 캘린더를 고릅니다.
3. 탭 아래 요약에는 다음이 표시됩니다.
   - **Screens on this calendar** - 이 캘린더에 연결된 각 화면입니다. 클릭하면 열립니다. 연결된 화면이 없다면 **Pair a screen**을 클릭하여 이 캘린더가 이미 선택된 상태의 연결 양식을 엽니다.
   - **Between events** - **Plays** 뒤에 기본 반복 재생의 이름이 나오거나, **Screens go dark**(화면 꺼짐)가 표시됩니다. 하나를 고르려면 **Change** 또는 **Set a default loop**를 클릭합니다.
   - **Sync screens** - 캘린더에 화면이 있을 때 표시됩니다. [화면이 변경 사항을 가져오는 방식](#how-screens-pick-up-changes)을 참고하세요.
   - **Settings** - 캘린더 이름을 바꾸거나, 기본 반복 재생을 바꾸거나, 삭제합니다.
4. 주간 보기는 월요일부터 일요일까지이며, 30분 단위 행으로 오전 6시부터 오후 10시까지 표시됩니다. 행사가 더 일찍 시작하거나 더 늦게 끝나면 격자가 늘어나 그 행사를 보여 줍니다. 빨간 선은 현재 시각을, 오늘 열은 강조 표시를 나타냅니다.
5. 화살표로 이전 주나 다음 주로 이동하거나, **Today**를 클릭하여 이번 주로 돌아옵니다.

페이지 부제목에는 캘린더에 사용되는 시간대가 표시됩니다. 행사는 교회의 시간대를 따르며, 이는 B1 Admin의 [교회 정보](../../b1-admin/settings/church-settings.md#time-zone)에서 설정합니다. 교회에 시간대가 설정되어 있지 않다면 FreePlay는 캠퍼스의 시간대를 사용합니다. 캘린더와 TV는 같은 시간대를 사용하므로, 캘린더에서 오전 9시에 놓인 블록은 컴퓨터가 다른 시간대로 설정되어 있더라도 화면에서 오전 9시에 재생됩니다.

행사는 유형별로 색상이 구분됩니다. 범례에서 색상을 설명합니다.

- **Default loop** - 빗금 배경이며, 캘린더에 기본 반복 재생이 있으면 모든 것 뒤에 표시됩니다.
- **Playlist**(재생목록)
- **Service plan**(예배 계획)
- **Provider folder**(제공자 폴더)

각 블록은 이름을 표시하며, 더 높은 블록은 시간, 반복 여부(**weekly**(매주) 또는 **once**(한 번)), 그리고 일찍 끝났을 때 일어날 일도 함께 표시합니다. 제공자 폴더는 폴더 이름을 표시합니다.

## 행사 추가하기

새 행사를 시작하는 방법은 세 가지입니다.

- 캘린더의 빈 곳을 클릭합니다. 양식이 그 날짜와 30분 단위 시각을 **Start**로 열고, **End**는 한 시간 뒤로 설정됩니다.
- 머리글의 **Add event**를 클릭합니다. 양식이 오늘 날짜, 오전 9시부터 오전 10시로 열립니다.
- 명령 팔레트(**Ctrl+K** 또는 **⌘K**)에서 **Add calendar event**를 선택합니다.

양식 제목에는 캘린더 이름이 표시되며, 예를 들어 **Add event · Lobby**처럼 나타납니다. 처음에는 첫 번째 재생목록이 선택되어 있고, 클릭한 날짜의 요일이 켜져 있으며, **Loop until the end time**(종료 시간까지 반복)이 설정되어 있습니다.

그다음 양식을 작성합니다.

1. **Play** - 재생할 내용을 고릅니다.
   - **Playlists** - 만들어 둔 재생목록
   - **Service plans** - B1 Admin의 계획 유형으로, **(current plan)**(현재 계획)으로 표시됩니다. 화면은 그 주의 계획 유형 계획을 재생하며, 여기에는 GO! Curriculum 수업(맞춤 수업 포함)도 포함됩니다. 이 수업은 계획 유형의 사역에 연결된 Go 로그인을 사용합니다.
   - **Provider folder…** - **Choose a provider folder**(제공자 폴더 선택)를 엽니다. 폴더를 찾아보고 **Use this folder**를 클릭합니다. 나중에 다른 폴더를 고르려면 **Change**를 클릭합니다.
2. **Repeats every week on** - 행사가 재생될 요일을 선택합니다. 대신 특정 날짜 하나만 원하면 **One time only**를 켜고(제목이 **Happens once**(한 번 발생)로 바뀝니다) **Date**를 고릅니다.
3. **Start**와 **End** - 행사가 시작하고 멈추는 시각입니다. 5분 단위로 설정합니다. 종료 시간이 시작 시간보다 이르면, 행사는 자정을 넘어 다음 날까지 계속되며, 양식에는 **Runs past midnight into the next day.**(자정을 넘어 다음 날까지 실행됨)이 표시됩니다.
4. **How it plays** - 슬라이드가 넘어가는 방식과 콘텐츠가 끝났을 때 할 일입니다.
   - **Loop until the end time** - 처음부터 다시 시작합니다. 사이니지 반복, 공지, 카운트다운에 좋습니다.
   - **Teacher paced**(교사 속도) - 슬라이드는 교사의 리모컨을 기다립니다. 마지막 슬라이드가 끝날 때까지 수업 화면은 종료 시간을 넘어서도 계속 표시됩니다.
   - **Play once, then go back to the default loop** - 한 번 재생한 뒤 기본 반복 재생으로 돌아갑니다.
5. 반복 행사라면 **Starts**에 첫 날짜를 설정합니다. **Ends**에서 **Never**(없음)를 고르거나, **On date**를 고르고 **End date**를 입력합니다.
6. **Save**를 클릭합니다.

:::info
**Teacher paced**는 예전의 "마지막 슬라이드 유지" 옵션을 대체했습니다. 그 옵션으로 저장된 행사는 이제 teacher paced로 재생됩니다.
:::

무엇인가 빠졌다면 양식이 고칠 내용을 알려 줍니다. 예를 들어 **Pick at least one day, or turn on One time only.**(요일을 하나 이상 고르거나 **One time only**를 켜세요.) 또는 **End time can't be the same as start time.**(종료 시간은 시작 시간과 같을 수 없습니다.)

## 행사 편집하거나 삭제하기

1. 캘린더에서 행사의 블록을 클릭합니다. **Edit event** 양식이 열립니다.
2. 필드를 바꾸고 **Save**를 클릭하거나, **Delete**를 클릭하여 행사를 제거하세요.
3. 반복되는 행사의 경우, FreePlay Admin이 삭제할지, 아니면 재생 항목, 시간, 재생 방식을 바꿀지 묻습니다. 이 선택은 **This week only**(이번 주만) 또는 **Every week**(매주)에 적용됩니다. 요일이나 날짜를 바꾸는 것은 항상 행사 전체에 적용됩니다.

## 겹치는 행사

두 행사가 겹치면 양식에 경고가 표시됩니다. **Overlaps another event. The one that starts later wins.**(다른 행사와 겹칩니다. 나중에 시작하는 행사가 우선합니다.) 나중에 시작한 행사가 진행되는 동안 화면은 그 행사를 재생합니다. 그 행사가 끝나면, 이전 행사가 아직 진행 중이라면 화면은 이전 행사로 돌아갑니다.

## 캘린더 이름 바꾸거나 삭제하기

1. 캘린더의 탭을 고르고 **Settings**를 클릭합니다. **Calendar settings** 대화상자가 열립니다.
2. **Name** 또는 **Default loop**를 바꾸고 **Save**를 클릭합니다.
3. 캘린더를 제거하려면 **Delete**를 클릭하고 확인합니다.

:::warning
캘린더를 삭제하면 그 행사도 함께 삭제됩니다. 이 캘린더에 연결된 화면은 다른 캘린더로 옮기기 전까지 꺼진 상태가 됩니다. 확인 창에는 몇 개의 화면이 이 캘린더를 따르는지 표시됩니다.
:::

화면을 다른 캘린더로 옮기려면 화면을 편집하세요. [화면 편집하기](./managing-screens.md#editing-a-screen)를 참고하세요.

## 화면이 변경 사항을 가져오는 방식 {#how-screens-pick-up-changes}

연결된 화면은 향후 7일 동안 예약된 모든 내용을 내려받습니다. 캘린더, 재생목록, 계획의 변경 사항은 약 5분마다 FreePlay Admin에서 확인합니다. 연결된 타사 제공업체의 콘텐츠는 FreePlay가 시작되거나 깨어날 때, 예약된 제공자 폴더(예: Dropbox 또는 Google Drive 사이니지 폴더)를 적극적으로 재생하는 동안에는 15분마다, 유휴 상태이거나 재생목록이나 계획을 재생하는 동안에는 4시간마다 새로 고쳐집니다.

새 제공자 콘텐츠를 더 빨리 가져오려면 캘린더에서 **Sync screens**를 클릭하세요. 그 캘린더의 모든 화면은 5분 안에 새 콘텐츠를 확인합니다. 화면 하나만 동기화하려면 그 화면의 페이지에서 **Sync now**를 클릭합니다. 캘린더를 편집한 뒤에 TV를 만질 필요는 없습니다. 화면이 필요한 모든 것을 갖췄는지 확인하려면 [Screens 페이지](./managing-screens.md)의 **Ready through**를 확인하세요.

## 관련 문서

- **[재생목록 만들기](./building-playlists.md)** - 예약할 재생목록을 만듭니다.
- **[화면 연결하기](./pairing-a-screen.md)** - TV를 캘린더에 연결합니다.
- **[TV에서 예약 재생](./scheduled-playback.md)** - 교사 속도 수업과 리모컨이 TV에서 어떻게 작동하는지 설명합니다.
- **[화면 관리하기](./managing-screens.md)** - 화면을 다른 캘린더로 옮기고 다운로드를 확인합니다.
- **[모든 수업의 일부만 남기기](/docs/b1-admin/serving/scheduling-lessons#keeping-only-part-of-every-lesson)** - 계획 유형에 예약된 모든 수업을 교실에서 재생할 부분으로 줄입니다.
