---
title: "오늘의 계획 재생하기"
description: "FreePlay TV의 Today's Plan 화면을 사용하세요. 현재 예배 계획을 다운로드하고, Start Plan을 누르고, 계획이 어떻게 새로 고쳐지는지 알아보고, 끝나면 계획 모드를 끄세요."
---

# 오늘의 계획 재생하기

<div class="article-intro">

TV가 B1 Admin의 계획 유형을 따르도록 설정되면, 사이드바 맨 위에 **Today's Plan**(오늘의 계획) 항목이 나타납니다. 이 항목을 열면 계획 다운로드 화면이 열리고, FreePlay가 현재 계획의 미디어를 가져옵니다. 수업이 시작되면 자원봉사자가 **Start Plan**(계획 시작)을 누릅니다. 이 페이지는 그 화면, 계획이 최신 상태를 유지하는 방식, 그리고 계획 따르기를 중지하는 방법을 다룹니다.

</div>

## 교육 영상

<YouTube id="bmcNuFINZNs" title="Playing Today's Plan with Plan Mode" next="Scheduled Playback on the TV" nextUrl="/docs/freeplay/scheduled-mode/scheduled-playback" />

<div class="prereqs">
<h4>시작하기 전에</h4>

- TV를 B1 Admin의 계획 유형에 페어링하세요. [기기 페어링하기](./device-pairing.md)를 참고하세요.
- B1 Admin에서 그 계획 유형의 계획이 예약되어 있는지 확인하세요.

</div>

## Today's Plan 화면

사이드바 맨 위의 **Today's Plan**을 선택하세요. FreePlay는 TV의 계획 유형에 대한 현재 계획을 불러와 다음을 보여 줍니다.

- 계획에 표지 이미지가 있다면 그 이미지
- 계획의 **title**(제목)(없으면 **Service Plan**(예배 계획))과 **service date**(예배 날짜)
- 계획의 파일이 TV에 저장되는 동안 표시되는 **Downloading item X of Y**(항목 Y개 중 X번째 다운로드 중)
- 모든 파일이 다운로드되면 나타나는 **Start Plan** 버튼
- 아래쪽에 작은 글씨로 표시되는 FreePlay 버전 번호

이 화면이 열려 있는 동안에는 계획이 TV 전체를 채울 수 있도록 사이드바가 숨겨집니다. 사이드바를 보려면 **Back**(뒤로)을 누르세요.

:::tip
FreePlay는 앱을 시작할 때마다 현재 계획을 백그라운드에서도 다운로드하므로, 보통 **Today's Plan**을 열기 전에 파일이 이미 준비되어 있습니다.
:::

## 재생 시작하기

1. **Start Plan**이 나타날 때까지 기다리세요.
2. 리모컨의 **Select**(선택)를 누르세요.
3. 플레이어가 계획의 항목을 순서대로 엽니다. [콘텐츠 재생](../content-providers/playing-content.md)에 설명된 대로 리모컨을 사용하세요. **Up**(위)을 누르면 원하는 항목으로 이동하고, **Back**을 누르면 계획 다운로드 화면으로 돌아갑니다.

## 계획이 최신 상태를 유지하는 방식

- **Today's Plan** 화면이 열려 있으면, FreePlay는 한 시간마다 계획을 다시 확인하고 바뀐 내용을 다운로드합니다.
- 매주 B1 Admin에 그 계획 유형의 새 현재 계획이 생기면, TV가 스스로 가져옵니다. TV를 다시 페어링할 필요가 없습니다.
- 다운로드한 계획은 **Settings > Downloads**(설정 > 다운로드)에도 나열되므로, 계획을 다시 재생하거나 삭제할 수 있습니다. [다운로드 및 저장 공간](../getting-started/downloads-and-storage.md)을 참고하세요.

## 계획을 불러올 수 없을 때

- TV에 이미 저장된 계획이 있으면, 메모 **Couldn't check for a newer plan. This is the one saved on this TV.**와 함께 그 계획을 제공합니다.
- **Make sure a plan is scheduled for this plan type**(이 계획 유형에 계획이 예약되어 있는지 확인하세요)과 함께 나타나는 **The plan could not be loaded**(계획을 불러올 수 없음)는 B1 Admin에 그 계획 유형의 현재 계획이 없다는 뜻입니다. 계획을 예약한 다음 **Try Again**(다시 시도)을 선택하세요.
- **You're offline**(**Internet access is currently unavailable**(인터넷에 현재 접속할 수 없음))은 TV가 인터넷에 접속할 수 없다는 뜻입니다. 계획을 이전에 다운로드했다면 **Play Downloaded Content**를 눌러 그대로 재생할 수 있습니다. [FreePlay 문제 해결](../getting-started/troubleshooting.md#the-tv-says-youre-offline)을 참고하세요.

## 제공자로서 B1.Church 연결하기 {#connecting-b1church-as-a-provider}

B1.Church 콘텐츠 제공자는 페어링 코드 방식 없이도 같은 현재 계획을 제공합니다.

1. **Settings > Providers**(설정 > 제공자)를 열고 **B1.Church**를 선택하세요.
2. 화면의 **Connect to B1.Church**(B1.Church에 연결) 단계를 따르세요. 표시된 QR 코드를 스캔하거나 주소를 방문하고 코드를 입력하세요. [제공자 연결하기](../content-providers/connecting-providers.md#device-flow-authentication-qr-code)를 참고하세요.
3. B1 Admin에서 승인할 때 이 TV에 계획 유형도 함께 지정되면, FreePlay는 **Connected!**를 표시하고 계획 다운로드 화면을 엽니다. 그 뒤로 사이드바에 **Today's Plan**이 나타납니다.

B1.Church가 연결되면 해당 **Provider Settings**(제공자 설정) 화면에 **Auto-Download Today's Lesson**(오늘의 수업 자동 다운로드) 스위치(*이 제공자를 오늘 수업의 출처로 사용하고 현재 파일을 미리 다운로드합니다*)가 생깁니다. 이 스위치를 켜면 B1.Church가 **Today's Plan**의 출처가 되고, 현재 계획을 즉시 다운로드합니다. 이 스위치는 TV에서 계획을 제공할 수 있는 유일한 제공자가 B1.Church이므로 B1.Church에만 표시됩니다.

## 계획 모드 끄기

TV에는 계획 모드를 해제하는 버튼이 없습니다. TV가 계획을 따르는 동안에도 **Settings**의 **Pair to a calendar**(달력에 페어링) 행은 계속 **Not paired**(페어링되지 않음)로 표시됩니다. 계획 따르기를 멈추려면 다음 방법을 사용하세요.

- **B1 Admin에서** **Profile > Devices**(프로필 > 기기)에서 화면을 제거하세요. TV는 그 계획 유형의 계획을 더 이상 받지 않습니다.
- **TV에서** B1.Church가 제공자로 연결되어 있다면 **Settings > Providers > B1.Church**를 열고 **Auto-Download Today's Lesson**을 끄세요. FreePlay는 현재 계획을 잊고 **Today's Plan**이 사이드바에서 사라집니다.
- **대신 TV를 달력에 페어링하세요.** 달력에 페어링된 TV는 항상 예약 플레이어로 열립니다. [화면 페어링하기](../scheduled-mode/pairing-a-screen.md)를 참고하세요.

## 관련 문서

- **[기기 페어링하기](./device-pairing.md)** - 네 글자 코드로 TV를 계획 유형에 페어링하기
- **[콘텐츠 재생](../content-providers/playing-content.md)** - 재생 중 리모컨 조작
- **[달력 예약하기](../scheduled-mode/scheduling-the-calendar.md)** - 아무도 Start를 누르지 않아도 정해진 시간에 현재 계획 재생하기
