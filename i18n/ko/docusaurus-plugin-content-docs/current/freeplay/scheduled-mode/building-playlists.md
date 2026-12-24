---
title: "제공자 연결 및 재생 목록 만들기"
description: "FreePlay Admin에서 콘텐츠 제공자를 연결한 다음, 예약된 TV 화면을 위해 재생 목록을 만들고 정렬하고 미리 보세요."
---

# 제공자 연결 및 재생 목록 만들기

<div class="article-intro">

재생 목록은 달력에 올리는 이미지와 동영상의 반복 재생 묶음입니다. FreePlay Admin에서는 콘텐츠 제공자를 교회 전체에 한 번만 연결합니다. 그다음 그 제공자에서 파일을 골라 재생 목록을 만듭니다.

</div>

## 교육 영상

<YouTube id="YPWR51ZOubc" title="Connecting Providers and Building Playlists in FreePlay" next="Pairing and Managing Screens in FreePlay" nextUrl="/docs/freeplay/scheduled-mode/pairing-a-screen" />

<div class="prereqs">
<h4>시작하기 전에</h4>

- [admin.freeplay.church](https://admin.freeplay.church)에서 FreePlay Admin에 로그인하세요
- Dropbox나 OneDrive처럼 연결하려는 제공자 계정의 로그인 정보를 준비하세요

</div>

## 제공자 연결하기 {#connecting-providers}

**Providers**(제공자) 페이지는 콘텐츠 출처를 섹션별로 나열합니다.

- **Connected**(연결됨) - 지금 바로 사용할 수 있는 제공자입니다. Lessons.church, Bible Project처럼 로그인이 필요 없는 공개 제공자는 항상 여기에 **Public · no sign-in needed**(공개 · 로그인 불필요)로 나열됩니다. 연결된 계정에는 **Account linked**(계정 연결됨)와 연결이 만료되는 시점이 표시됩니다.
- **Available**(사용 가능) - 사용하기 전에 로그인해야 하는 클라우드 제공자입니다.
- **Local network**(로컬 네트워크) - **FreeShow**(**On your church network · each TV finds it itself**(교회 네트워크에 있음 · 각 TV가 직접 찾음))처럼 LAN에서만 작동하는 제공자입니다. FreePlay Admin을 통해 로그인할 필요가 없습니다.
- **Custom**(사용자 지정) - 교회의 사용자 지정 제공자 `.json` 파일입니다.

제공자를 연결하려면 다음과 같이 하세요.

1. **Providers**로 갑니다.
2. **Available**에서 제공자를 찾아 **Connect**(연결)를 클릭합니다.
3. 해당 제공자 계정에 로그인합니다.
   - **Dropbox**, **Google Drive**, **OneDrive**, **GO! Curriculum**은 로그인 팝업을 엽니다. 행에 그 사실이 표시되며, 예를 들어 **Sign in with Google · opens a popup**(Google로 로그인 · 팝업이 열림)처럼 나타납니다. 아무것도 나타나지 않으면 admin.freeplay.church에 팝업을 허용하세요. 팝업을 닫으면 로그인이 취소됩니다.
   - **SignPresenter**와 **B1.Church**는 링크와 코드를 보여 줍니다. 링크를 방문해 코드를 입력하고(옆에 복사 버튼이 있습니다) 접근을 승인하세요. 대화 상자에는 **Waiting for you to authorize...**(승인을 기다리는 중...)가 표시되며, 완료되면 자동으로 업데이트됩니다.
4. **Account linked successfully!**(계정이 성공적으로 연결되었습니다!)가 나타나면, 제공자는 **Connected**로 이동합니다.

연결된 제공자에는 최대 세 가지 작업이 있습니다.

- **Browse**(찾아보기) - 재생 목록 항목을 추가할 때와 같은 대화 상자에서 제공자의 폴더를 살펴봅니다.
- **Refresh**(새로 고침) - 제공자의 로그인을 갱신하고 상태 메시지로 확인합니다. 연결된 계정에만 표시됩니다.
- **Unlink**(연결 해제) - 확인 후 계정 연결을 끊습니다. 이 계정의 파일을 쓰는 재생 목록은 그대로 남지만, 다시 연결하기 전까지 화면이 그 파일을 가져올 수 없습니다.

제공업체에 **Sign-in expired · reconnect so screens can keep updating**가 표시되면 **Reconnect**를 클릭하고 다시 로그인하세요. 그동안 화면은 이미 다운로드한 내용을 계속 재생합니다.

공개 제공자에는 **Browse**만 있습니다. 로그인할 계정이 없기 때문입니다.

:::info
FreePlay Admin의 제공자 연결은 한 사람이나 한 TV가 아니라 교회 전체에 속합니다. 예약된 화면은 이 연결을 통해 파일을 받으므로, TV마다 제공자에 로그인할 필요가 없습니다.
:::

### 사용자 지정 제공자 {#custom-providers}

교회가 자체 미디어 라이브러리를 제공자 파일(`https://` 주소의 `.json` 파일)로 게시한다면, 페이지 하단의 **Providers** 페이지 **Custom**(사용자 지정) 섹션에서 추가하세요. 사용자 지정 제공자를 추가, 새로 고침, 제거하려면 **Edit Church Settings**(교회 설정 편집) 권한이 필요합니다.

1. **Add custom provider**(사용자 지정 제공자 추가)를 클릭합니다.
2. **Provider JSON URL**(제공자 JSON URL)에 파일 주소를 붙여 넣고 **Add provider**(제공자 추가)를 클릭합니다. FreePlay Admin이 먼저 파일을 불러와 검사하며, 문제가 있으면 알려 줍니다. **How to make one**(만드는 방법) 링크는 [사용자 지정 제공자 가이드](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md)를 엽니다.
3. 제공자는 **Custom** 태그와 함께 제공자 목록에 나타납니다. 다른 제공자와 같은 방법으로 연결하세요. 로그인이 필요 없는 제공자는 바로 찾아볼 수 있습니다.

**Custom** 섹션의 각 사용자 지정 제공자에는 이름과 주소가 표시됩니다. 파일을 수정한 뒤에는 **Refresh**(새로 고침)로 변경 사항을 가져오고, **Remove**(제거)를 확인하면 목록에서 빠집니다. 이 제공자의 폴더에 예약된 화면은 콘텐츠 불러오기를 멈춥니다. **Couldn't reach this URL · the last saved copy is in use**(이 URL에 접속할 수 없음 · 마지막으로 저장된 사본을 사용 중)는 FreePlay Admin이 마지막으로 시도했을 때 파일을 불러올 수 없었다는 뜻입니다.

이 목록은 B1 Admin과 공유됩니다. 여기서 추가한 사용자 지정 제공자는 B1 Admin의 Content Providers(콘텐츠 제공자) 설정에도 나타나며, 거기서 추가한 제공자는 여기에 나타납니다. [B1 Admin의 사용자 지정 제공자 추가하기](../../b1-admin/serving/scheduling-lessons.md#adding-a-custom-provider)를 참고하세요.

## 재생 목록 페이지

**Playlists**(재생 목록) 페이지는 각 재생 목록을 표에 나열합니다. 표에는 **Name**(이름), 항목 수인 **Items**(항목), 총 길이인 **Duration**(길이), **Used by**(사용처)(달력에는 **Default loop · Lobby**(기본 반복 · 로비), 달력 이벤트에는 **2 calendar events**(달력 이벤트 2개), 달력에 없으면 **Not on a calendar**(달력에 없음)), 그리고 마지막으로 수정한 날짜인 **Updated**(수정됨)가 있습니다. **Search playlists**(재생 목록 검색)를 사용하여 목록을 필터링하세요. 각 행에는 다음 작업이 있습니다.

- **Present**(발표) - 재생 목록을 브라우저에서 전체 화면으로 재생합니다. 항목이 있는 재생 목록에만 표시됩니다.
- **Edit**(편집) - 재생 목록 편집기를 엽니다. 이름을 클릭해도 같습니다.
- **Duplicate**(복제) - "(copy)"라는 이름의 사본을 만들고 엽니다.

## 재생 목록 만들기

1. **Playlists**로 가서 **Add playlist**(재생 목록 추가)를 클릭합니다.
2. **Name**(이름)을 입력합니다. 예: "Welcome loop"(환영 반복).
3. **Add playlist**를 클릭합니다. 재생 목록 편집기가 열립니다.

## 항목 추가하기

재생 목록 편집기는 왼쪽에 재생 목록의 **Items**(항목)를, 오른쪽에 **Add from provider**(제공자에서 추가)를 보여 줍니다.

1. 오른쪽에서 제공자 탭을 고릅니다. 연결된 제공자만 나열됩니다. 다른 출처를 추가하려면 **Connect another**(다른 제공자 연결)를 클릭하세요. **Providers** 페이지가 열립니다.
2. 폴더를 클릭해 들어갑니다. 위로 올라가려면 상단의 경로(breadcrumb)를 사용하세요. 비어 있는 폴더에는 **Nothing in this folder.**(이 폴더에는 아무것도 없습니다.)라고 표시됩니다.
3. 파일을 클릭하면 재생 목록 끝에 추가됩니다. 각 파일 카드에는 **Image**(이미지), **Video**(동영상), **Audio**(오디오)가 표시되며, 제공자가 알려 주면 길이도 함께 나옵니다. 이미 재생 목록에 있는 파일에는 체크 표시가 붙습니다.
4. 현재 폴더의 모든 파일을 한꺼번에 추가하려면 **Add all**(모두 추가)을 클릭합니다. 버튼에는 아직 재생 목록에 없는 파일 수가 표시됩니다. 예: **Add all (6)**.
5. 편집기 상단의 **Save**(저장)를 클릭합니다. 상단 요약에는 **Items · 8 · 2:30**처럼 표시됩니다.

:::warning
**Save**를 클릭하기 전까지 변경 사항은 저장되지 않습니다. 저장하지 않은 변경 사항이 있으면 요약에 **Unsaved changes**(저장되지 않은 변경 사항)가 표시됩니다. **Discard changes**(변경 사항 취소)를 클릭하면 재생 목록이 마지막으로 저장된 상태로 돌아갑니다.
:::

## 항목 정렬하기

왼쪽의 **Items** 목록에서 다음을 할 수 있습니다.

- **순서 변경** - 왼쪽의 손잡이를 드래그하여 항목을 옮깁니다.
- **이미지 시간** - 이미지는 기본적으로 10초 동안 표시됩니다. 이미지 옆의 초 단위 숫자를 바꿀 수 있습니다(최소 1초).
- **동영상** - 동영상에는 **Plays to end**(끝까지 재생) 또는 배경 동영상을 반복하는 경우 **Loops**(반복)가 표시되며, 제공자가 길이를 알려 주면 그 길이도 뒤에 나타납니다.
- **Remove**(제거) - 재생 목록에서 항목을 뺍니다.

각 항목에는 썸네일, 제목, 출처가 표시됩니다. 예: **Dropbox · Lobby / welcome.jpg**. 상단 요약에는 항목 수와 재생 목록의 총 길이가 나타나며, 길이를 알려 주는 동영상은 그 길이가 포함됩니다.

## 이름 바꾸기, 복제, 삭제하기

편집기 왼쪽 패널에는 처음 세 개 썸네일이 겹쳐 보이고, 항목 수와 총 길이, 그리고 재생 목록이 사용되는 곳이 표시됩니다. 재생 목록을 반복 재생하는 달력마다 **Default loop · Lobby** 알약 모양 표시가 있고, **Used by 2 calendar events**(달력 이벤트 2개에서 사용) 또는 **Not on a calendar yet**(아직 달력에 없음)과 마지막 저장 시점도 나타납니다. 이 패널에는 다음 작업도 있습니다.

- **Present** - 브라우저에서 재생 목록을 재생합니다. 재생 목록이 비어 있으면 꺼져 있습니다.
- **Rename**(이름 바꾸기) - 재생 목록 이름을 변경합니다. 새 이름은 바로 저장됩니다.
- **Duplicate**(복제) - 따로 편집할 수 있는 사본을 만듭니다.
- **Delete**(삭제) - 확인 후 재생 목록을 삭제합니다. 달력의 기본 반복 재생 목록이라면, 확인 대화 상자가 이 재생 목록을 쓰는 화면이 이벤트 사이에 꺼진다고 경고합니다. 재생 목록을 재생하는 달력 이벤트는 대신 기본 반복 재생을 보여 줍니다.

## 브라우저에서 재생 목록 발표하기

**Present**를 클릭하면 재생 목록이 브라우저에서 전체 화면으로 재생됩니다. 재생 목록을 미리 보거나, 프로젝터에 연결된 노트북에서 실행할 때 편리합니다. 재생 목록은 반복됩니다. 마우스를 움직이면 컨트롤 바가 나타나며, 예를 들어 **Welcome loop · 2 of 8 — Welcome.jpg**와 **Next:**(다음:), 진행 막대, 이전, 재생/일시 정지, 다음, 전체 화면, 종료 버튼이 보입니다. 몇 초 뒤에는 다시 사라집니다. 다음 키도 사용할 수 있습니다.

| 키 | 동작 |
|---|---|
| **Space**(스페이스) | 일시 정지 또는 재개 |
| **←** / **→** | 이전 또는 다음 항목 |
| **F** | 전체 화면 전환 |
| **Esc** | 종료 |

## 관련 문서

- **[달력 예약하기](./scheduling-the-calendar.md)** - 재생 목록을 달력에 올리기
- **[화면 관리](./managing-screens.md)** - 화면이 재생 목록을 내려받았는지 확인하기
- **[콘텐츠 제공자](../content-providers/index.md)** - TV에서 직접 연결할 수 있는 제공자
