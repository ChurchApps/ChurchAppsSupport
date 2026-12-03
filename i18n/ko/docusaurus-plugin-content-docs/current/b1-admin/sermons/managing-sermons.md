---
title: "설교 관리"
description: "B1 Admin에서 설교 라이브러리를 관리하세요. YouTube, Vimeo 또는 Facebook에서 설교를 추가하고, 세부 정보를 불러오고, 게시일을 예약하고, 팟캐스트 오디오를 첨부하며, 설교를 한꺼번에 이동하거나 삭제하세요."
---

# 설교 관리

<div class="article-intro">

설교 페이지에는 전체 설교 라이브러리가 표시됩니다. 여기에서 새 설교를 추가하고, 기존 항목을 편집하고, 재생 목록별로 콘텐츠를 정리하고, 팟캐스트 피드 주소를 복사할 수 있습니다. 각 설교는 YouTube, Vimeo 또는 Facebook에 호스팅된 영상(또는 사용자 지정 임베드 URL)에 연결할 수 있으며, 팟캐스트용 오디오 파일을 가질 수도 있습니다.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- 역할의 **Content**(콘텐츠) 섹션에서 **Edit Services**(예배 편집) 권한이 필요합니다. 접근 권한이 없다면 [역할 및 권한](../settings/roles-permissions.md)을 참고하세요.
- 설교를 정리할 [재생 목록](./playlists.md)을 최소 하나 만드세요
- YouTube, Vimeo 또는 Facebook의 영상 ID나 URL을 준비하세요

</div>

## 설교 라이브러리 보기 {#viewing-your-sermon-library}

1. B1 Admin에서 [점프 메뉴](../introduction.md#getting-around-with-the-jump-menu)(왼쪽 상단의 검색창)를 열고 **Sermons**를 펼친 다음 **Sermons**를 클릭하세요. 이 페이지는 **/sermons**에서도 열 수 있습니다.
2. 설교 페이지에는 설교 항목이 표로 표시됩니다. 각 설교의 **Playlist**(재생 목록, 없으면 **No Playlist**(재생 목록 없음)), 제목(**Sermon**(설교)), **Publish Date**(게시일)가 최신순으로 나열되며, "11 of 11 sermons"(11개 중 11개 설교)와 같은 개수도 표시됩니다. **Search sermons by title or playlist...**(제목 또는 재생 목록으로 설교 검색...) 상자에 입력하여 목록을 필터링할 수 있으며, 개수는 일치하는 수를 보여 주도록 바뀌고, 일치하는 설교가 없으면 "No sermons found"(설교를 찾을 수 없음)가 나타납니다. 재생 목록은 표 옆의 **Playlists**(재생 목록) 패널에 나열되며(휴대폰에서는 표 위에 나타납니다), 그 아래에는 **Podcast Feed**(팟캐스트 피드) 패널이 있습니다. 재생 목록 이름을 클릭하면 그 재생 목록의 설교만 표시됩니다. 재생 목록이 강조 표시되고, 개수 옆에 이름이 적힌 칩이 나타나며, 검색 상자는 그 재생 목록 안에서만 검색합니다. 재생 목록을 다시 클릭하거나 칩의 **×**를 클릭하면 모든 설교가 표시됩니다. 필터를 바꾸면 체크해 둔 설교 선택은 지워집니다.
3. 설교 행 위에 마우스를 올리고 **Edit**(편집)를 클릭하면 세부 정보를 보거나 편집할 수 있습니다.

라이브러리가 비어 있으면 표에 "No sermons yet"(아직 설교가 없습니다)과 함께 **Add First Sermon**(첫 설교 추가) 버튼이 나타나며, 이 버튼은 **Add Sermon**과 같은 양식을 엽니다.

## 설교 추가하기 {#adding-a-sermon}

1. 오른쪽 상단의 **Add Sermon**(설교 추가) 버튼을 클릭하고 드롭다운에서 **Add Sermon**을 선택하세요. 목록 위에 **Edit Sermon**(설교 편집) 양식이 열리며, 제목은 **New Sermon**(새 설교), 영상 제공자는 **YouTube**, 길이는 90분으로 미리 채워져 있습니다.
2. 설교를 배정할 **Playlist**(재생 목록)를 선택하거나(**None**(없음)으로 두어도 됩니다).
3. **Video Provider**(영상 제공자)를 선택하세요. **YouTube**, **Vimeo**, **Facebook**, **Custom Embed Url**(사용자 지정 임베드 URL) 중 하나입니다. B1 시스템과 가장 잘 작동하므로 YouTube를 권장합니다.
4. 영상의 **YouTube ID**, **Vimeo ID**, **Sermon ID**(Facebook), 또는 **Sermon Embed Url**(설교 임베드 URL)을 입력하세요. YouTube, Vimeo, Facebook은 영상 링크 전체를 붙여 넣어도 되며, B1은 ID만 남깁니다.
   - YouTube: `youtube.com/watch?v=...`, `youtu.be/...`, `youtube.com/embed/...`, 그리고 YouTube Studio의 `studio.youtube.com/video/.../edit` 링크가 모두 작동합니다. ID는 `v=` 뒤의 문자열입니다.
   - Vimeo: `vimeo.com/123456789` 또는 `player.vimeo.com/video/123456789`.
   - Facebook: `facebook.com/video.php?v=123456789`.
   - **Custom Embed Url**에는 임베드 가능한 플레이어의 전체 주소를 넣으며, 그대로 사용합니다.
5. YouTube와 Vimeo는 ID 상자 옆의 **Fetch**(불러오기)를 클릭하면 제목, 설명, 게시일, 길이, 썸네일 같은 설교 세부 정보를 자동으로 가져옵니다. 세부 정보를 불러올 수 없으면 "Couldn't fetch that video's details. Check the ID, or fill them in yourself."(이 영상의 세부 정보를 가져올 수 없습니다. ID를 확인하거나 직접 입력하세요.)가 나타납니다. Facebook과 사용자 지정 URL에는 Fetch 버튼이 없으므로 세부 정보를 직접 입력하세요.
6. 필요한 내용을 변경([설교 세부 정보](#sermon-details) 참고)한 다음 **Save**(저장)를 클릭하세요. 양식이 닫히고 설교가 목록에 나타납니다.

:::tip
**Add Sermon** 드롭다운에서 **Add Permanent Live URL**(영구 실시간 URL 추가)을 선택하여 영구 실시간 스트림 URL을 추가할 수도 있습니다. 이렇게 하면 Channel ID를 사용해 YouTube 채널의 실시간 스트림에 지속적으로 연결됩니다. [YouTube 실시간 스트림 설정하기](./live-streaming.md#setting-up-your-youtube-live-stream)를 참고하세요.
:::

## 설교 편집하기 {#editing-a-sermon}

1. 라이브러리에서 설교 행의 **Edit**을 클릭하면 목록 위에 세부 정보가 열립니다. 영구 실시간 URL은 대신 **Edit Permanent Live Url**(영구 실시간 URL 편집) 양식을 열며, 이 양식에는 재생 목록과 게시일이 없습니다.
2. 필요에 따라 제목, 날짜, 설명, 썸네일, 길이, 미디어 링크 또는 오디오 파일을 업데이트하세요.
3. 변경 사항을 적용하려면 **Save**를, 양식을 닫으려면 **Cancel**(취소)을 클릭하세요.

설교를 삭제하려면 설교를 열고 **Delete**(삭제)를 클릭한 다음 "Are you sure you wish to delete this sermon?"(정말 이 설교를 삭제하시겠습니까?)에서 확인하세요.

### 다른 재생 목록에 설교 추가하기 {#adding-a-sermon-to-another-playlist}

같은 설교를 두 번째 재생 목록에도 표시하려면(예: 시리즈와 "Best Of"(베스트) 모음에 모두 속한 설교), 설교를 열고 **Add to another playlist**(다른 재생 목록에 추가)를 클릭한 다음, 나타나는 드롭다운에서 재생 목록을 선택하고(설교의 현재 재생 목록은 나타나지 않습니다) **Add**(추가)를 클릭하세요. 그러면 해당 재생 목록에 설교 사본이 저장되므로, 한쪽 사본을 나중에 편집해도 다른 쪽은 바뀌지 않습니다.

## 여러 설교 한꺼번에 삭제하기 {#deleting-several-sermons-at-once}

라이브러리를 한 번에 정리하려면(예: 원하지 않는 영상이 대량 가져오기로 들어온 뒤), 설교를 선택하여 함께 삭제하세요.

1. 제거하려는 설교 행마다 맨 앞의 상자를 체크하세요. 목록의 모든 설교를 선택하려면 머리글 행의 상자를 체크하세요. 먼저 검색 상자에 입력했다면, 검색 결과에 보이는 설교만 선택됩니다.
2. 표 위의 **Delete Selected**(선택 항목 삭제)를 클릭하세요. 버튼에는 선택된 설교 수가 표시되며, 예를 들면 **Delete Selected (3)**(선택 항목 삭제 (3))처럼 나타납니다.
3. **Delete selected sermons**(선택한 설교 삭제) 창에서 개수를 확인하고, **Delete**(삭제)를 클릭하여 확인하거나 **Cancel**(취소)을 클릭하여 그대로 둡니다.

선택 항목에는 여러 재생 목록의 설교와 **No Playlist**(재생 목록 없음) 설교가 섞여 있을 수 있습니다. 검색어를 바꾸면 선택이 지워집니다. 설교나 재생 목록을 편집하기 위해 열어 둔 동안에는 체크 상자가 꺼집니다.

일부 설교를 삭제할 수 없으면 "Some sermons could not be deleted. Please try again."(일부 설교를 삭제할 수 없습니다. 다시 시도하세요.)이 나타나고, 그 설교들은 선택된 상태로 남으므로 **Delete Selected**를 다시 클릭하여 재시도할 수 있습니다.

:::warning
설교 삭제는 되돌릴 수 없습니다. 영구 실시간 URL에는 체크 상자가 없으며 한꺼번에 삭제할 수 없습니다. 제거하려면 **Edit**으로 열어 주십시오.
:::

## 여러 설교를 재생 목록으로 한꺼번에 옮기기 {#moving-several-sermons-to-a-playlist}

라이브러리를 한 번에 재정리하려면(예: 대량 가져오기 뒤, 또는 긴 시리즈를 둘로 나눌 때), 설교를 선택하여 함께 옮기세요.

1. 옮기려는 설교 행마다 맨 앞의 상자를 체크하거나, 목록의 모든 설교를 선택하려면 머리글 행의 상자를 체크하세요. 한 재생 목록의 설교만 다루려면 먼저 검색 상자에 재생 목록 이름을 입력하세요. 그러면 목록에 그 재생 목록의 설교만 나타납니다.
2. 표 위의 **Move to Playlist**(재생 목록으로 이동)를 클릭하세요. 버튼에는 선택된 설교 수가 표시되며, 예를 들면 **Move to Playlist (3)**(재생 목록으로 이동 (3))처럼 나타납니다.
3. 메뉴에서 재생 목록을 고르세요. 설교를 현재 재생 목록에서 빼려면 **No Playlist**(재생 목록 없음)를 고르세요.

"Moved 3 sermons to Easter Services"(설교 3개를 Easter Services로 옮겼습니다)와 같은 메시지가 이동을 확인하고, **Playlist** 열이 업데이트되며, 선택이 지워집니다. 이동에 실패하면 "Some sermons could not be moved. Please try again."(일부 설교를 옮길 수 없습니다. 다시 시도하세요.)이 나타나고 설교는 선택된 상태로 남아 다시 시도할 수 있습니다. 영구 실시간 URL에는 체크 상자가 없으므로 이 방법으로 옮길 수 없습니다.

## 설교 세부 정보 {#sermon-details}

각 설교 항목에는 다음 내용을 포함할 수 있습니다.

- **Playlist**(재생 목록) -- 설교가 속한 시리즈이거나 **None**(없음)입니다. 나중에 재생 목록을 삭제해도 설교는 라이브러리에 남으며, 그때부터 **No Playlist**로 표시됩니다.
- **Video Provider**(영상 제공자)와 영상 ID -- 설교 영상이 호스팅된 곳입니다. YouTube, Vimeo, Facebook 또는 사용자 지정 임베드 URL입니다.
- **Publish Date**(게시일) -- 설교가 보이는 시점을 조절합니다. 게시일이 오늘 이전이거나 날짜가 없는 설교는 즉시 교회 웹사이트, 교인 앱, 팟캐스트 피드에 나타납니다. 미래 게시일이 있는 설교는 그 날짜가 올 때까지 B1 Admin을 제외한 모든 곳에서 숨겨지며, 이것으로 설교를 미리 예약할 수 있습니다. 날짜가 없는 설교는 목록에 **Not scheduled**(예약되지 않음)로 표시되며 맨 아래로 정렬됩니다.
- **Total Sermon Duration**(설교 전체 길이) -- 설교의 길이이며, **Minutes**(분)와 **Seconds**(초)로 입력합니다. YouTube와 Vimeo 영상은 **Fetch**가 채워 줍니다. YouTube 일괄 가져오기로 들어온 설교는 길이를 직접 설정할 때까지 길이가 없습니다. 교인 앱은 설교 옆에 길이를 표시하고, 팟캐스트 앱은 이를 에피소드 길이로 사용합니다.
- **Thumbnail**(썸네일) -- 설교 라이브러리, 웹사이트, 앱에 표시되는 미리 보기 이미지입니다. 이미지를 클릭하면 자르거나 교체할 수 있습니다. 편집기는 16:9 모양을 유지하고 640x360 이미지로 저장합니다. 썸네일이 없는 설교는 대신 재생 목록의 썸네일을 사용합니다.
- **Title**(제목) -- 방문자에게 표시되는 설교 이름입니다.
- **Description**(설명) -- 설교 내용의 요약입니다.
- **Audio File URL (for podcast)**(오디오 파일 URL(팟캐스트용)) -- 이 설교의 **하나의** MP3 또는 M4A 파일에 대한 직접 링크입니다. 팟캐스트 피드 주소를 넣는 곳이 아니며, 여기에 붙여 넣은 피드는 재생되지 않습니다. 팟캐스트 전체를 가져오려면 [일괄 가져오기](./bulk-import.md#importing-podcast-episodes)를 사용하세요. URL을 붙여 넣거나, 설교를 저장한 후 **Upload Audio**(오디오 업로드)를 클릭하여 MP3 또는 M4A 파일(최대 25MB)을 업로드하면 상자가 자동으로 채워진 다음 **Save**를 클릭하세요. 이 필드(또는 직접 영상 파일 링크)가 설정된 설교는 [팟캐스트 피드](./podcast-feed.md)에 포함되며, 교인은 앱에서 해당 설교에 **Listen**(듣기)과 **Download audio**(오디오 다운로드)를 봅니다.

## 최신 설교로 연결하기 {#linking-to-the-latest-sermon}

교회 웹사이트에는 항상 가장 최근 설교를 여는 링크가 있습니다: `/sermons/latest`(예: `https://yourchurch.b1.church/sermons/latest`). 이 링크는 **Publish Date**가 가장 최근인 공개 설교로 이동합니다. 따라서 탐색 메뉴, 소식지, 이메일 서명에 한 번 넣어 두면 다시 업데이트할 필요가 없습니다. 설교가 없으면 설교 페이지가 열립니다. 방문자가 보는 내용은 [설교](../../b1-church/content/sermons.md#browsing-sermons-on-the-website)를 참고하세요.

## 팟캐스트 피드 {#your-podcast-feed}

설교 하나 이상에 오디오 또는 영상 파일이 첨부되면, B1 Admin이 교회의 팟캐스트 RSS 피드를 자동으로 생성합니다. 별도로 켤 필요는 없습니다. 설교 목록 옆(**Playlists** 패널 아래)의 **Podcast Feed** 패널에서 찾을 수 있습니다. 복사 아이콘을 클릭하여 피드 URL을 복사한 다음, 해당 URL을 Apple Podcasts, Spotify 또는 다른 팟캐스트 디렉터리에 제출하세요. 피드에 무엇이 들어 있는지, 제목과 아트워크가 어디서 오는지, 제출하는 방법은 [팟캐스트 피드](./podcast-feed.md)를 참고하세요.

:::info
YouTube나 Vimeo 영상 ID처럼 임베디드 플레이어에 대한 링크만 있는 설교는 팟캐스트 피드에 나타나지 않습니다. 팟캐스트 앱에는 직접 다운로드할 수 있는 미디어 파일이 필요합니다. 설교를 포함하려면 **Audio File URL**을 추가하세요.
:::

## 실시간 스트림용 설교 예약하기 {#scheduling-a-sermon-for-live-stream}

설교를 추가한 후에는 예배 시간에 실시간 스트리밍 페이지에서 재생되도록 할 수 있습니다.

1. 점프 메뉴에서 **Sermons > Live Stream Times**(설교 > 실시간 스트리밍 시간)를 선택하세요.
2. 예배를 추가하거나 편집하고 **Video Settings**(영상 설정) 아래의 **Sermon**(설교) 드롭다운에서 설교를 선택하세요. 항상 게시일이 가장 최근인 설교를 재생하려면 **Latest Sermon**(최신 설교)으로 두세요.
3. 설교는 예약된 예배 시간에 재생됩니다(**Start Video Early**(영상 일찍 시작)가 설정되어 있다면 그보다 일찍 재생됩니다). [실시간 스트리밍](./live-streaming.md)을 참고하세요.

:::info
설교를 하나씩 추가하는 대신 여러 설교를 한 번에 가져오려면 [일괄 가져오기](./bulk-import.md) 도구를 사용하여 YouTube 또는 Vimeo 채널의 영상을 직접 가져오거나, 팟캐스트 피드의 에피소드를 가져오세요.
:::

## 관련 문서

- [재생 목록](./playlists.md) -- 설교를 시리즈로 정리
- [팟캐스트 피드](./podcast-feed.md) -- 설교를 팟캐스트로 게시하기
- [실시간 스트리밍](./live-streaming.md) -- 스트리밍 일정 구성
- [일괄 가져오기](./bulk-import.md) -- 여러 설교를 한 번에 가져오기
- [설교 (교인용)](../../b1-church/content/sermons.md) -- 교인이 설교를 시청하고 듣는 방법
