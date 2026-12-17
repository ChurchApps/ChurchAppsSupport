---
title: "예약 모드"
description: "FreePlay Admin의 달력에서 재생 목록을 재생하도록 FreePlay TV를 설정하세요. 화면은 스스로 시작하고 멈추며, Wi-Fi가 끊겨도 계속 재생합니다."
---

# 예약 모드

<div class="article-intro">

예약 모드를 사용하면 FreePlay TV가 스스로 운영됩니다. **FreePlay Admin**([admin.freeplay.church](https://admin.freeplay.church))에서 재생 목록을 만들고 달력에 올립니다. 그 달력에 페어링된 각 TV는 앞으로 한 주의 콘텐츠를 미리 다운로드하고, 시계에 맞춰 예약된 내용을 재생합니다. 아무도 Start를 누를 필요가 없습니다. 파일이 이미 다운로드되어 있으므로, Wi-Fi가 끊겨도 재생이 계속됩니다.

</div>

:::tip
FreePlay Admin은 B1 Admin과 같은 ChurchApps 로그인을 사용합니다. 별도의 계정을 만들 필요가 없습니다. 로그인하고 화면을 찾아보는 방법은 [FreePlay Admin 둘러보기](./getting-around-freeplay-admin.md)를 참고하세요.
:::

## 전체 구성

FreePlay Admin에는 사이트 상단에 나열된 네 개의 주요 페이지가 있습니다.

- **[화면](./managing-screens.md)** - 페어링한 TV와 그 상태
- **[달력](./scheduling-the-calendar.md)** - 무엇을 언제 재생할지 정합니다. 각 달력은 주간 일정이며, 보통 로비처럼 한 장소를 위한 것입니다. 이 달력에 페어링된 모든 화면은 그 일정을 재생합니다.
- **[재생 목록](./building-playlists.md)** - 콘텐츠 제공자에서 고른 이미지와 동영상의 반복 묶음
- **[제공자](./building-playlists.md#connecting-providers)** - 재생 목록이 가져오는 콘텐츠 출처. 교회 전체에 대해 한 번씩 연결합니다.

예약된 항목이 없으면, 달력의 화면은 그 달력의 **default loop**(기본 반복 재생)를 재생합니다. 달력에 기본 반복 재생이 없으면 화면은 꺼집니다.

## 계획 모드와의 차이점

- **[계획 모드](../plan-mode/index.md)**는 B1 Admin의 한 예배 계획 유형을 따릅니다. 누군가 TV에서 **Start Plan**을 누르면 수업이 재생됩니다.
- **예약 모드**는 달력을 따릅니다. 콘텐츠는 설정한 시간에 시작하고 멈추므로, 로비 사인, 공지 반복, 사람들이 들어오기 전에 수업이 떠 있어야 하는 교실에 잘 맞습니다.

달력 항목도 예배 계획을 재생할 수 있습니다. 행사를 추가할 때 **Service plans**(예배 계획) 아래에서 계획 유형을 고르면, 화면은 B1 Admin의 그 주 계획을 재생합니다. 여기에는 계획에서 맞춤 설정한 GO! Curriculum 수업도 포함됩니다. 화면은 B1 Admin에서 계획 유형의 사역에 연결된 GO! Curriculum 로그인을 사용하며, 사역에 로그인이 없다면 교회의 GO! Curriculum 연결을 사용합니다.

## 시작하기 {#getting-started}

다음 단계를 모두 끝낼 때까지 **Screens**(화면) 페이지에는 각 단계로 가는 링크가 있는 **Get started**(시작하기) 체크리스트가 표시됩니다.

1. **제공자 연결** - **Providers** 페이지에서 Dropbox, OneDrive, Lessons.church 또는 다른 출처를 연결하세요.
2. **재생 목록 만들기** - 제공자에서 이미지와 동영상을 고르세요.
3. **달력에 올리기** - 달력을 추가한 다음 언제 무엇을 재생할지 정하거나 기본 반복 재생을 설정하세요.
4. **화면 페어링** - TV에 표시된 네 글자 코드를 입력하고 달력을 고르세요.

체크리스트를 숨기려면 **Hide**(숨기기)를 클릭하세요.

:::tip
**Ctrl+K**(Mac에서는 **⌘K**)를 누르거나, **/**를 누르거나, 헤더의 검색 상자를 클릭하면 명령 팔레트가 열립니다. 여기에서 어느 페이지로든 이동하거나 **Pair screen**(화면 페어링), **Add playlist**(재생 목록 추가), **Add calendar event**(달력 이벤트 추가), **Add calendar**(달력 추가) 같은 작업을 시작할 수 있습니다. [FreePlay Admin 둘러보기](./getting-around-freeplay-admin.md#the-command-palette)를 참고하세요.
:::

## 이 섹션의 내용

- **[FreePlay Admin 둘러보기](./getting-around-freeplay-admin.md)** - 로그인하고, 네 개의 페이지를 찾고, 명령 팔레트를 사용하기
- **[화면 페어링하기](./pairing-a-screen.md)** - TV에 코드를 표시하고 FreePlay Admin에서 페어링하기
- **[화면 관리](./managing-screens.md)** - 상태와 다운로드를 확인하고, 화면을 달력 사이로 옮기기
- **[제공자 연결 및 재생 목록 만들기](./building-playlists.md)** - 콘텐츠 출처를 연결하고 이미지와 동영상 반복 묶음 만들기
- **[달력 예약하기](./scheduling-the-calendar.md)** - 달력을 추가하고, 언제 무엇을 재생할지 정하고, 일찍 끝나면 어떻게 되는지 정하기
- **[TV에서 예약 재생하기](./scheduled-playback.md)** - TV가 스스로 하는 일과 재생 중 리모컨 사용법
