---
title: "화면 페어링하기"
description: "TV에 표시된 네 글자 코드를 사용해 FreePlay TV를 FreePlay Admin의 캘린더와 페어링하면, TV가 예약된 콘텐츠를 스스로 재생합니다."
---

# 화면 페어링하기

<div class="article-intro">

TV를 캘린더에 연결하려면 **FreePlay Admin**과 페어링하세요. TV에는 네 글자 코드가 표시됩니다. [admin.freeplay.church](https://admin.freeplay.church)에서 이 코드를 입력하고 TV가 따라 재생할 캘린더를 고르세요. 이 작업은 TV마다 한 번만 하면 됩니다.

</div>

## 교육 영상

<YouTube id="tCi6kxTF4DY" title="Pairing and Managing Screens in FreePlay" next="Scheduling the Calendar in FreePlay" nextUrl="/docs/freeplay/scheduled-mode/scheduling-the-calendar" />

<div class="prereqs">
<h4>시작하기 전에</h4>

- TV에 FreePlay를 설치하고 실행하세요. [시작하기](../getting-started/index.md)를 참고하세요.
- FreePlay Admin에 로그인할 수 있도록 교회의 ChurchApps 계정이 필요합니다.
- 선택 사항이지만, TV가 바로 재생할 콘텐츠가 있도록 먼저 [재생 목록을 만들고](./building-playlists.md) [일정에 넣어](./scheduling-the-calendar.md) 두세요.

</div>

## TV에 코드 표시하기

1. TV에서 사이드바 하단의 **Settings**를 여세요.
2. **Pair to a calendar**(캘린더에 페어링)를 선택하세요. TV가 아직 페어링되지 않았다면 이 행에 **Not paired**(페어링 안 됨)가 표시됩니다.
3. **Pair this screen to a calendar**(이 화면을 캘린더에 페어링) 화면에 QR 코드와 네 글자 페어링 코드가 표시됩니다. 메시지는 **Scan with your phone, or go to freeplay.church/pair and enter this code**(휴대폰으로 스캔하거나 freeplay.church/pair에 접속해 이 코드를 입력하세요)입니다.
4. 코드 아래에는 FreePlay가 페어링 완료를 기다리는 동안 **Waiting for confirmation**(확인 대기 중)이 깜박입니다.

코드는 15분 동안 유효하며, 코드 아래의 카운트다운이 남은 시간을 보여 줍니다. 시간이 다 되면 FreePlay가 새 코드를 자동으로 표시합니다. 새 코드를 바로 받으려면 **Generate New Code**(새 코드 생성)를 선택할 수 있고, 설정으로 돌아가려면 **Cancel**을 선택하세요.

## FreePlay Admin에서 페어링하기

1. QR 코드를 휴대폰으로 스캔하거나, 컴퓨터나 휴대폰에서 **freeplay.church/pair**로 이동하세요. 로그인을 요청하면 로그인하세요. FreePlay Admin이 페어링 코드가 이미 입력된 **Pair screen**(화면 페어링) 양식을 엽니다.
   - 직접 양식을 열 수도 있습니다. FreePlay Admin에서 **Screens**로 이동한 다음 **Pair screen**을 클릭하세요.
2. **Pairing code**(페어링 코드)를 확인하세요. TV에 표시된 네 글자입니다.
3. 여러 TV를 구분할 수 있도록 **Label**(라벨)을 입력하세요(예: "로비 왼쪽"). 선택 사항입니다.
4. **Calendar**(캘린더)에서 이 TV가 따를 캘린더를 고르세요. 여러 화면이 한 캘린더를 함께 쓸 수 있습니다. 새 캘린더를 만들려면 **＋ New calendar…**(새 캘린더…)를 선택한 다음 **New calendar name**(새 캘린더 이름)을 입력하세요. 캘린더의 **Pair a screen**에서 이 양식을 열었다면, 그 캘린더가 이미 선택되어 있습니다.
5. **Mode**(모드)에서는 **Scheduled**(예약)를 그대로 선택해 두세요. TV가 캘린더를 스스로 재생합니다.
6. **Pair**(페어링)를 클릭하세요.

TV에 **Connected!**(연결됨!)가 표시되고, 이어서 **Loading your schedule...**(일정을 불러오는 중...)이 표시됩니다. TV는 예약된 콘텐츠를 내려받아 재생을 시작합니다. [TV의 예약 재생](./scheduled-playback.md)을 참고하세요.

:::info
FreePlay Admin에 **That code didn't match a TV**(이 코드와 일치하는 TV가 없습니다)가 표시되면, TV 화면의 코드를 다시 확인하세요. 코드가 만료되었다면 TV가 지금 표시하고 있는 새 코드를 사용하세요.
:::

### 예약 모드와 수동 모드

**Mode**(모드) 설정에는 두 가지 옵션이 있습니다.

- **Scheduled**(예약) - 캘린더를 스스로 재생합니다. 아무도 시작 버튼을 누를 필요가 없습니다.
- **Manual**(수동) - 캘린더를 따르는 대신, 누군가 TV 리모컨으로 콘텐츠를 찾아 재생합니다. 수동 화면은 여전히 **Screens** 목록에 나타나며(**Calendar** 필드는 꺼진 상태입니다), TV에서는 예약 재생기 대신 연결된 제공업체 라이브러리(또는 **Providers** 화면)가 열립니다. 예약 화면을 **Edit**에서 **Manual**로 바꾸면 캘린더에서는 빠지지만, 교회와의 페어링은 유지됩니다.

나중에 [화면 페이지](./managing-screens.md)의 **Edit**에서 화면의 모드를 바꿀 수 있습니다.

## 서비스 계획에 페어링하기

**Pair this screen to a calendar** 화면의 코드는 B1 Admin에서도 사용할 수 있습니다. 거기에 코드를 입력하고 **Show Plans For**(다음 계획 보기)에서 계획 유형을 선택하면, TV는 캘린더 대신 해당 계획 유형을 [계획 모드](../plan-mode/index.md)에서 따릅니다. [기기 페어링하기](../plan-mode/device-pairing.md)를 참고하세요.

## TV에서 페어링 변경 또는 해제하기 {#changing-or-unpairing-from-the-tv}

TV가 페어링되면 **Settings**의 **Pair to a calendar** 행에 이 TV가 따르는 캘린더 이름이 표시됩니다. 이 행을 선택하면 **This screen follows**(이 화면은 다음을 따릅니다) 대화상자가 열리며(예: **This screen follows Lobby**), 세 가지 옵션이 있습니다.

- **Back to schedule**(일정으로 돌아가기) - 대화상자를 닫고 예약 재생기로 돌아갑니다. 페어링은 바뀌지 않습니다.
- **Unpair**(페어링 해제) - 일정 따르기를 중단합니다. FreePlay가 **Providers** 화면을 엽니다.
- **Pair to a different calendar**(다른 캘린더에 페어링) - 페어링을 해제한 다음 새 페어링 코드를 표시하여 TV를 다시 페어링할 수 있게 합니다.

:::warning
페어링을 해제하면 그 캘린더를 위해 FreePlay가 내려받은 파일이 삭제됩니다.
:::

## FreePlay Admin에서 페어링 해제하기

1. **Screens**로 이동한 다음 화면의 라벨을 클릭하세요.
2. **More**를 클릭한 다음 **Unpair**를 클릭하세요.
3. 확인하려면 **Unpair**를 다시 클릭하세요.

TV는 다시 페어링 코드를 표시합니다. 다시 사용하고 싶을 때 페어링하세요.

## 관련 문서

- **[화면 관리하기](./managing-screens.md)** - 화면 이름 바꾸기, 다른 캘린더로 옮기기, 다운로드 확인하기
- **[캘린더 예약하기](./scheduling-the-calendar.md)** - 캘린더의 화면에서 재생할 콘텐츠 정하기
- **[페어링 모드 선택하기](../getting-started/pairing-modes.md)** - 예약 모드, 계획 모드, 직접 제공업체를 찾아보는 방식 비교하기
