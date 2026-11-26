---
title: "스트림 설정"
description: "B1 Admin에서 실시간 스트림 옆에 표시되는 콘텐츠 탭을 고르세요. 기본 제공되는 Chat 및 Prayer 탭과 External URL 탭을 아이콘, 순서, 삭제와 함께 설정합니다."
---

# 스트림 설정

<div class="article-intro">

스트림 설정 페이지에서는 교회 실시간 스트림 페이지의 영상 옆에 나타나는 **Content Tabs**(콘텐츠 탭)를 관리합니다. 기본 제공되는 **Chat**(채팅)과 **Prayer**(기도) 탭을 켜고, 주보, 설교 노트, 헌금 페이지 또는 다른 링크로 시청자를 안내하는 **External URL**(외부 URL) 탭을 추가하는 데 사용합니다. 탭은 여기에서 정한 순서대로 시청자에게 나타납니다.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- 역할의 **Content**(콘텐츠) 섹션에서 **Edit Services**(예배 편집) 권한이 필요합니다. 접근 권한이 없다면 [역할 및 권한](../settings/roles-permissions.md)을 참고하세요.
- 스트림 옆에 보이고 싶은 링크의 웹 주소를 준비하세요.

</div>

## 스트림 설정 열기 {#opening-stream-settings}

1. B1 Admin에서 [점프 메뉴](../introduction.md#getting-around-with-the-jump-menu)(왼쪽 상단의 검색창)를 열고 **Sermons**를 펼친 다음 **Settings**를 클릭하세요. **/sermons/settings** 주소로 바로 이동할 수도 있습니다.
2. 페이지 제목은 **Stream Settings**(스트림 설정)("Choose the tabs shown beside your live stream"(실시간 스트림 옆에 표시할 탭을 고르세요))이며, 상자 하나가 있습니다. **Content Tabs**(콘텐츠 탭) 상자에는 시청자가 보는 순서대로 탭이 나열됩니다. 각 행에는 탭의 아이콘과 **Tab Text**(탭 텍스트)가 표시되며, 외부 URL 탭의 이름은 링크로 되어 있어 클릭하면 새 브라우저 탭에서 주소가 열리므로 확인할 수 있습니다.
3. 행 위에 마우스를 올리면 **Move up**(위로 이동), **Move down**(아래로 이동), **Edit**(편집) 버튼이 나타납니다.

아직 탭을 추가하지 않았다면 목록은 비어 있고, 스트림 페이지에는 영상과 예배 시간만 표시됩니다.

## 탭 유형 {#tab-types}

모든 탭에는 **Link Type**(링크 유형)이 있습니다.

- **External URL**(외부 URL) -- 입력한 웹 주소를 엽니다. 대화 상자에 "External URL will open in a new tab"(외부 URL은 새 탭에서 열립니다)이라고 안내되므로, 시청자는 링크를 보는 동안에도 스트림을 계속 볼 수 있습니다. 새 탭의 기본값입니다.
- **Chat**(채팅) -- 기본 제공되는 실시간 채팅입니다. 채팅은 [실시간 스트리밍 시간](./live-streaming.md#configuring-chat-and-video-settings)에서 예배별로 설정한 **Enable Chat - Minutes Before**(채팅 활성화 - 시작 전 분)와 **Enable Chat - Minutes After**(채팅 활성화 - 시작 후 분)에 따라 예배 전후로 열리고 닫힙니다. **Host Chat**(호스트 채팅) 권한이 있는 호스트에게는 비공개 **Host Chat** 탭도 표시됩니다. [스트리밍 호스트 추가하기](./live-streaming.md#adding-streaming-hosts)를 참조하세요.
- **Prayer**(기도) -- 기본 제공되는 기도 요청 기능입니다.

Chat과 Prayer 탭에는 URL이 필요하지 않으며, 입력된 주소가 있다면 저장할 때 지워집니다.

## 탭 추가하기 {#adding-a-tab}

1. **Content Tabs** 상자에서 **Add**를 클릭하세요. **Create New Tab**(새 탭 만들기) 대화 상자가 열립니다("Configure streaming sidebar tab settings"(스트리밍 사이드바 탭 설정)).
2. **Tab Display**(탭 표시)에서 시청자에게 보일 이름을 **Tab Text**에 입력하세요(예: "Bulletin"(주보) 또는 "Chat"(채팅)). **Icon**(아이콘) 상자를 클릭하여 아이콘 선택기를 열고 아이콘을 고르세요. 새 탭은 링크 아이콘으로 시작합니다.
3. **Link Configuration**(링크 설정)에서 **Link Type**을 고르세요: **External URL**, **Chat**, 또는 **Prayer**.
4. 외부 URL 탭이라면 나타나는 **External URL** 상자에 전체 주소(예: `https://example.com`)를 입력하세요.
5. **Save Tab**(탭 저장)을 클릭하세요. 탭을 저장하는 동안 버튼에 **Saving...**(저장 중...)이 표시되고, 이후 대화 상자가 닫히며 새 탭이 목록 끝에 나타납니다.

**Tab Text**를 비워 두면 대화 상자에 "Please enter valid text"(올바른 텍스트를 입력하세요)가 표시되고, 주소가 없는 외부 URL 탭에는 "Enter a valid URL"(올바른 URL을 입력하세요)이 표시됩니다. 저장하지 않고 나가려면 **Cancel**(취소)(또는 모서리의 닫기 버튼)을 클릭하세요.

:::tip
탭마다 짧고 분명한 이름을 붙이세요. 좁은 화면에서는 스트림 사이드바 공간이 제한적이므로, "Notes"(노트), "Give"(헌금), "Chat"(채팅)처럼 한두 단어가 가장 잘 맞습니다.
:::

## 탭 편집하기 {#editing-a-tab}

1. 탭 위에 마우스를 올리고 **Edit**(연필 아이콘)를 클릭하세요. 현재 설정이 담긴 **Edit Tab**(탭 편집) 대화 상자가 열립니다.
2. 필요에 따라 **Tab Text**, **Icon**, **Link Type**, 또는 **External URL**을 바꾸세요.
3. **Save Tab**을 클릭하세요.

## 탭 순서 바꾸기 {#reordering-tabs}

시청자에게는 목록에 적힌 순서대로 탭이 표시됩니다. 탭 위에 마우스를 올리고 **Move up**(위로 이동) 또는 **Move down**(아래로 이동)을 클릭하여 위치를 바꾸세요. 새 순서는 바로 저장되며, 별도의 저장 버튼은 없습니다. 첫 번째 탭에는 **Move up** 화살표가, 마지막 탭에는 **Move down** 화살표가 없습니다.

## 탭 삭제하기 {#deleting-a-tab}

1. 탭 위에 마우스를 올리고 **Edit**를 클릭하세요.
2. 대화 상자 왼쪽 아래의 **Delete**를 클릭하세요. **Delete Tab**(탭 삭제) 창에 "Are you sure you want to delete this tab? This action cannot be undone."(이 탭을 삭제하시겠습니까? 이 작업은 되돌릴 수 없습니다.)이라고 묻습니다.
3. 확인하려면 **Delete**를 클릭하세요(처리 중에는 버튼에 **Deleting...**(삭제 중...)이 표시됨). 탭을 유지하려면 **Cancel**을 클릭하세요.

:::info
Chat 또는 Prayer 탭을 삭제하면 사이드바에서만 제거됩니다. 채팅 기록이 삭제되거나 어떤 예배의 채팅 설정이 바뀌지 않습니다. 탭은 언제든지 다시 추가할 수 있습니다.
:::

## 결과 확인하기 {#checking-the-result}

**Live Stream Times**를 열고 **View Your Stream**(내 스트림 보기)을 클릭하면 공개 스트림 페이지(`https://yourchurch.b1.church/stream`)가 새 브라우저 탭에서 열립니다. 설정한 순서대로 탭이 플레이어 옆에 나타납니다. 구성원 앱의 **Stream**(스트림) 화면에도 플레이어 아래에 같은 탭이 나열됩니다. 시청자가 보는 화면은 [실시간 스트리밍(구성원)](../../b1-church/content/live-streaming.md)을 참조하세요.

## 관련 문서 {#related-articles}

- [실시간 스트리밍](./live-streaming.md) -- 예배 예약과 채팅 및 조기 시작 시간 설정
- [설교 관리](./managing-sermons.md) -- 예배가 재생하는 설교와 영구 실시간 URL 추가
- [모양](../website/appearance.md) -- 스트림 페이지가 사용하는 색상과 로고
- [역할 및 권한](../settings/roles-permissions.md) -- **Edit Services**와 **Host Chat** 부여
