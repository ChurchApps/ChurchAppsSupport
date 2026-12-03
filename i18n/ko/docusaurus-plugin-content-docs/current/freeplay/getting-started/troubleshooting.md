---
title: "FreePlay 문제 해결"
description: "FreePlay TV 앱의 흔한 문제를 해결하세요. 오프라인 화면, 재생되지 않는 동영상, 만료된 페어링 또는 로그인 코드, 빈 폴더, 일정을 잃어버린 TV 문제를 다룹니다."
---

# FreePlay 문제 해결

<div class="article-intro">

FreePlay 문제 대부분은 인터넷 연결, 만료된 코드, 또는 내려받지 못한 파일 때문에 생깁니다. 이 페이지에서는 TV에 나타날 수 있는 메시지, 각 메시지의 의미, 그리고 해결 방법을 나열합니다.

</div>

## TV에 "Offline: Internet access is currently unavailable"(오프라인: 현재 인터넷에 접속할 수 없음)이 표시됨 {#the-tv-says-offline-internet-access-is-currently-unavailable}

이 화면은 [Plan Mode](../plan-mode/index.md)에서 FreePlay가 현재 계획을 불러오기 위해 인터넷에 접속할 수 없거나, 불러오는 데 몇 초 이상 걸릴 때 나타납니다.

- 계획을 전에 내려받았다면 화면에 **You can still play what was downloaded in advance.**(미리 내려받은 내용은 계속 재생할 수 있습니다.)가 표시됩니다. **Start**를 눌러 저장된 파일에서 재생하세요.
- 아무것도 내려받지 않았다면 **Nothing has been downloaded for offline play yet. Please check your connection and try again.**(오프라인 재생을 위해 아직 내려받은 것이 없습니다. 연결을 확인하고 다시 시도하세요.)가 표시됩니다. TV를 Wi-Fi에 다시 연결한 다음 **Back**을 눌러 **Content Providers** 화면으로 돌아가고 **Today's Plan**을 다시 여세요.

:::tip
건물의 연결 상태가 좋을 때 그 주의 콘텐츠를 내려받으세요. 내려받은 모든 내용은 일요일에 인터넷 없이 재생됩니다. [다운로드 및 저장 공간](./downloads-and-storage.md)을 참조하세요.
:::

## "Video failed to load" 또는 "Image failed to load"(동영상 또는 이미지를 불러오지 못함) {#video-failed-to-load-or-image-failed-to-load}

재생 중에 열리지 않는 파일은 이 메시지와 **Skipping to next item...**(다음 항목으로 건너뛰는 중...)을 몇 초 동안 보여 준 뒤, FreePlay가 스스로 다음 항목으로 넘어갑니다. 15초 안에 시작되지 않는 동영상도 같은 방식으로 처리됩니다.

- **내려받은 이미지가 실패하면** 저장 공간에서 삭제되므로, 다음 내려받기 때 새 사본을 받습니다. 제공자에서 수업을 다시 내려받으세요.
- **스트리밍 동영상이 실패하면** 보통 연결이 느리다는 뜻입니다. 스트리밍하지 말고 콘텐츠를 내려받으세요.
- **캘린더에 연결된 TV에서는** FreePlay가 문제가 된 파일을 순환 목록에서 빼고 스스로 다시 내려받습니다.

## "Playback failed - Press back to return"(재생 실패 - 뒤로 가려면 Back을 누르세요) {#playback-failed-press-back-to-return}

플레이어에서 복구할 수 없는 오류가 발생했습니다. **Back**을 눌러 플레이어를 나간 다음 콘텐츠를 다시 여세요. 같은 항목이 계속 실패하면 **Settings > Downloads**(설정 > 다운로드)에서 내려받은 파일을 삭제하고 다시 내려받으세요.

## "The plan could not be loaded"(계획을 불러올 수 없음) {#the-plan-could-not-be-loaded}

Plan Mode에서 이 메시지는 TV가 페어링되어 있지만 보여 줄 계획이 없다는 뜻입니다. 화면에 **Make sure a plan is scheduled for this plan type.**(이 계획 유형에 계획이 예약되어 있는지 확인하세요.)가 추가로 표시됩니다. B1 Admin에서 그 계획 유형의 계획을 만들거나 예약한 다음 **Try Again**을 누르세요.

## 페어링 코드 또는 로그인 코드가 만료됨 {#a-pairing-code-or-sign-in-code-expired}

- **이 화면 페어링** 코드는 15분 동안 유효합니다. 이전 코드가 만료되면 FreePlay가 새 코드를 스스로 표시하며, 언제든지 **Generate New Code**(새 코드 생성)를 선택할 수 있습니다. 항상 TV에 지금 표시된 코드를 입력하세요. [화면 페어링하기](../scheduled-mode/pairing-a-screen.md)를 참조하세요.
- **제공자 로그인 코드**도 만료됩니다. **Connect to**(연결 대상) 화면에는 **Code expires in N minutes**(코드가 N분 후 만료됨)가 표시됩니다. 시간이 다 되면 **Authentication code expired. Please try again.**(인증 코드가 만료되었습니다. 다시 시도하세요.)이 나타납니다. **Generate New Code** 또는 **Try Again**을 선택하세요. [제공자 연결하기](../content-providers/connecting-providers.md)를 참조하세요.
- **Failed to generate pairing code**(페어링 코드를 생성하지 못함)는 TV가 인터넷에 접속하지 못했다는 뜻입니다. 연결을 확인하고 **Try Again**을 선택하세요.

## "Your ... connection has expired"(... 연결이 만료됨) {#connection-expired}

TV가 제공자를 열었을 때 제공자가 로그인 갱신을 거부하면 FreePlay에 **Your (provider) connection has expired**(제공자 연결이 만료됨)와 **Pair this TV again to keep showing its content.**(콘텐츠를 계속 표시하려면 이 TV를 다시 페어링하세요.)가 표시됩니다. **Pair Again**(다시 페어링)을 선택하면 해당 제공자의 로그인 화면으로 바로 이동하여 다시 연결할 수 있습니다. [제공자 연결하기](../content-providers/connecting-providers.md)를 참조하세요.

## FreePlay Admin에서 "That code didn't match a TV"(이 코드와 일치하는 TV가 없음) {#that-code-didnt-match-a-tv-in-freeplay-admin}

입력한 네 글자가 페어링을 기다리는 TV와 일치하지 않습니다. 화면의 코드를 다시 확인하고, 만료되지 않았는지 확인하세요. TV가 이미 새 코드로 넘어갔다면 그 코드를 사용하세요.

## 폴더에 "No content available"(사용 가능한 콘텐츠 없음) {#no-content-available-in-a-folder}

폴더가 비어 있거나 제공자가 아무것도 반환하지 않았습니다. 화면에 **Try Different Folder**(다른 폴더 시도)가 표시됩니다. **Back**을 눌러 한 단계 위로 가서 다른 폴더를 고르세요. 로그인이 필요한 제공자가 모든 폴더를 비워 보여 준다면, 연결을 끊은 다음 **Settings > Providers**(설정 > 제공자)에서 다시 로그인하세요.

:::info
**GO! Curriculum**은 Go 멤버십에 포함된 연령대와 동영상만 나열합니다. 멤버십이 없는 로그인은 빈 라이브러리를 봅니다. Small Group 가이드는 텍스트로만 되어 있어 TV에서는 제외됩니다.
:::

## 제공자 카드에 "Coming Soon"(곧 출시) 표시 {#a-provider-card-says-coming-soon}

그 제공자는 이 버전의 FreePlay에서 아직 사용할 수 없습니다. 선택하면 **Coming Soon** 메시지만 나타납니다.

## 페어링된 TV에 "Nothing is scheduled right now"(지금은 예약된 항목이 없음) 표시 {#a-paired-tv-shows-nothing-is-scheduled-right-now}

TV는 캘린더에 페어링되어 있지만, 지금 시간에 예약된 항목이 없고 화면 그룹에 기본 반복 재생도 없습니다. FreePlay Admin에서 일정을 추가하거나 기본 반복 재생을 설정하세요. [캘린더 예약하기](../scheduled-mode/scheduling-the-calendar.md)를 참조하세요. TV는 약 10분 안에 변경 사항을 반영하며, FreePlay를 다시 시작하면 바로 반영합니다.

## 페어링된 TV가 "Downloading X of Y files"(파일 Y개 중 X개 내려받는 중)에서 멈춤 {#a-paired-tv-is-stuck-on-downloading-x-of-y-files}

TV가 필요한 콘텐츠를 아직 다 내려받지 못했습니다. TV가 온라인 상태이며 저장 공간이 남아 있는지 확인하세요. FreePlay Admin에 화면의 **N files missing**(파일 N개 없음)이 표시되면, 저장 공간이 부족할 때 내려받기가 어떻게 멈추는지 [다운로드 및 저장 공간](./downloads-and-storage.md)을 참조하세요.

## 페어링된 TV가 다시 페어링 코드를 표시함 {#a-paired-tv-went-back-to-showing-a-pairing-code}

누군가 FreePlay Admin에서 화면의 페어링을 해제했거나, 페어링이 제거되었습니다. **Screens**(화면) 페이지에서 다시 페어링하세요. [화면 페어링하기](../scheduled-mode/pairing-a-screen.md)를 참조하세요.

## FreePlay가 잘못된 화면으로 열림 {#freeplay-opened-to-the-wrong-screen}

- 캘린더에 페어링된 TV는 항상 예약된 플레이어로 열리며, FreePlay가 다시 전면으로 올라올 때마다 그 플레이어로 돌아갑니다. 대신 콘텐츠를 둘러보려면 플레이어에서 **Select**를 누르고 **Browse Content**(콘텐츠 둘러보기)를 고르세요. [TV에서 예약 재생하기](../scheduled-mode/scheduled-playback.md)를 참조하세요.
- 페어링되지 않은 TV는 연결된 첫 번째 제공자의 라이브러리로 열리며, 연결된 제공자가 없으면 **Content Providers** 화면으로 열립니다.

## FreePlay 버전 확인하기 {#finding-your-freeplay-version}

지원팀이 TV에서 실행 중인 FreePlay 버전을 물어볼 수 있습니다. **Settings > Providers**(설정 > 제공자)를 여세요. 버전은 **Content Providers** 화면의 오른쪽 위에 표시되며, 예를 들어 **v1.5.1**입니다. Plan Mode에서는 계획 내려받기 화면에도 표시됩니다. 캘린더에 페어링된 TV는 FreePlay Admin의 화면 **Device**(기기) 섹션에서 **App version**(앱 버전)을 확인할 수 있습니다.

## 관련 문서 {#related-articles}

- **[시작하기](./index.md)** - 설치와 리모컨 조작
- **[다운로드 및 저장 공간](./downloads-and-storage.md)** - TV에 저장된 항목 관리
- **[제공자 연결하기](../content-providers/connecting-providers.md)** - 제공자에 다시 로그인하기
