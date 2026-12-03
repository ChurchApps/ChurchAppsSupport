---
title: "일괄 가져오기"
description: "YouTube 채널이나 Vimeo 채널의 설교 영상, 또는 RSS 피드의 팟캐스트 에피소드를 B1 Admin에 일괄 가져온 다음 재생 목록으로 정리하세요."
---

# 일괄 가져오기

<div class="article-intro">

일괄 가져오기 페이지를 사용하면 YouTube 또는 Vimeo 채널의 영상이나 팟캐스트 RSS 피드의 에피소드를 가져와 설교 라이브러리를 빠르게 채울 수 있습니다. 설교를 하나씩 추가하는 대신 기존 설교 콘텐츠를 가져오는 가장 빠른 방법입니다.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- 역할의 **Content**(콘텐츠) 섹션에서 **Edit Services**(예배 편집) 권한이 필요합니다. 접근 권한이 없다면 [역할 및 권한](../settings/roles-permissions.md)을 참고하세요.
- 설교를 가져올 [재생 목록](./playlists.md)을 최소 하나 만드세요. 재생 목록이 없으면 가져오기가 실행되지 않습니다.
- YouTube 채널 ID, Vimeo 채널 이름 또는 팟캐스트 피드 주소를 준비하세요

</div>

## 가져올 소스 선택하기 {#choosing-your-source}

1. B1 Admin에서 [점프 메뉴](../introduction.md#getting-around-with-the-jump-menu)(왼쪽 상단의 검색창)를 열고 **Sermons**(설교)를 펼친 다음 **Sermons**를 클릭하세요. **Add Sermon**(설교 추가)을 클릭하고 메뉴에서 **Bulk Import**(일괄 가져오기)를 선택하세요. 페이지는 **/sermons/bulk**에서 열립니다.
2. **Choose Import Source**(가져올 소스 선택) 아래에 세 가지 옵션이 표시됩니다.
   - **YouTube** -- YouTube 채널 또는 재생 목록에서 영상을 가져옵니다
   - **Vimeo** -- Vimeo 계정 또는 쇼케이스에서 영상을 가져옵니다
   - **Podcast RSS Feed**(팟캐스트 RSS 피드) -- 팟캐스트 피드에서 에피소드를 오디오 설교로 가져옵니다
3. 설교가 호스팅된 플랫폼의 옵션을 클릭하세요(또는 설명 아래의 **Import from YouTube**(YouTube에서 가져오기), **Import from Vimeo**(Vimeo에서 가져오기), **Import from Podcast Feed**(팟캐스트 피드에서 가져오기)를 클릭하세요). 소스 선택 화면으로 돌아가려면 페이지 상단의 **Back**(뒤로)을 클릭하세요.

:::tip
두 개 이상의 플랫폼에 영상이 있다면 언제든지 뒤로 가서 소스를 바꿀 수 있습니다.
:::

## 가져오기 전에 {#before-you-import}

영상을 가져오기 전에, 영상을 정리할 재생 목록이 최소 하나 필요합니다. 아직 재생 목록을 만들지 않았다면:

1. **Sermons** 페이지로 돌아가 **Playlists**(재생 목록) 패널을 찾으세요.
2. **Create First Playlist**(첫 재생 목록 만들기)를 클릭하고 제목, 설명, 게시일, 썸네일을 입력하세요.
3. **Save**(저장)를 클릭한 다음, **Add Sermon**을 클릭하고 **Bulk Import**를 선택하여 일괄 가져오기로 돌아가세요.

재생 목록 만들기와 관리에 대한 자세한 내용은 [재생 목록](./playlists.md)을 참고하세요.

## YouTube에서 가져오기 {#importing-from-youtube}

1. **YouTube**를 선택하고 **YouTube Channel ID**(YouTube 채널 ID)를 입력하세요. `UC`로 시작하는 ID(예: `UCfiDl90gAfZMkgbeCqX1WiA`)입니다. 채널 이름, 핸들, URL이 아닙니다. YouTube Studio에서 **Settings > Channel > Advanced settings**(설정 > 채널 > 고급 설정)를 열고 **Channel ID**(채널 ID)를 복사하세요.
2. **Fetch**(불러오기)를 클릭하세요(작업 중에는 **Fetching...**(불러오는 중...)이 표시됩니다). B1은 채널의 영상을 최신순으로 읽으며, 최근 250개까지 가져옵니다. 영상을 불러올 수 없거나 채널에 영상이 없으면 "Couldn't load videos. Check the channel ID and try again."(영상을 불러올 수 없습니다. 채널 ID를 확인하고 다시 시도하세요.) 또는 "No videos were found for this channel."(이 채널에서 영상을 찾을 수 없습니다.)이 표시됩니다.
3. 영상 목록 표에는 각 영상의 **Import**(가져오기) 체크박스와 **Title**(제목)이 나타납니다. 가져오려는 영상 옆의 체크박스를 선택하세요.
4. **Import Into Playlist**(재생 목록에 가져오기) 드롭다운에서 재생 목록을 고르세요.
5. **Import**(가져오기)를 클릭하세요. 완료되면 소스 선택 화면으로 돌아가며, 설교가 라이브러리에 나타납니다.

가져온 각 영상은 제목, 설명, 게시일, 썸네일이 있는 설교가 되며, 영상 ID로 YouTube에 연결됩니다. 제목과 설명의 `&`, 아포스트로피, 따옴표 같은 특수 문자는 `&amp;` 같은 코드가 아니라 입력된 그대로 표시됩니다.

:::note
YouTube 가져오기는 각 영상의 길이를 가져오지 않으므로, 이 설교들은 열어서 설정하기 전까지 **Total Sermon Duration**(설교 총 길이)이 없습니다. 설교의 **Edit Sermon**(설교 편집) 양식에서 **Fetch**를 사용하여 채우거나 직접 입력하세요.
:::

## Vimeo에서 가져오기 {#importing-from-vimeo}

1. **Vimeo**를 선택하고 **Vimeo Channel ID**(Vimeo 채널 ID)를 입력하세요. 이 가져오기는 Vimeo *채널*을 읽습니다. 채널 주소의 마지막 부분을 입력하세요. 예를 들어 `vimeo.com/channels/staffpicks`라면 `staffpicks`를 입력합니다. 채널이 아닌 계정이나 쇼케이스에만 있는 영상은 찾을 수 없으므로, 먼저 Vimeo에서 채널에 추가하세요.
2. **Fetch**를 클릭하세요. B1은 채널의 모든 페이지를 최신순으로 읽습니다. 채널을 불러올 수 없거나 영상이 없으면 그 내용을 알려주는 메시지가 표시됩니다.
3. **Import** 아래에서 가져올 영상을 체크하고, **Import Into Playlist**에서 재생 목록을 고른 다음 **Import**를 클릭하세요.

가져온 각 영상은 제목, 설명, 게시일, 썸네일, 길이가 있는 설교가 되며, 영상 ID로 Vimeo에 연결됩니다.

## 영상 가져온 후 알아 둘 점 {#what-to-expect-after-a-video-import}

재생 목록을 고르지 않고 **Import**를 클릭하면 "Please select a playlist"(재생 목록을 선택하세요)가, 영상을 하나도 체크하지 않았다면 "Check at least one video to import."(가져올 영상을 하나 이상 체크하세요.)가 표시됩니다. 가져오지 않고 나가려면 **Cancel**(취소)을 클릭하세요.

YouTube와 Vimeo 가져오기는 영상이 이미 라이브러리에 있는지 확인하지 않습니다. 같은 가져오기를 두 번 실행하면 체크한 각 영상의 복사본이 하나 더 생깁니다. 따라서 다시 실행할 때는 새 영상만 체크하거나, 나중에 [선택 항목 삭제](./managing-sermons.md#deleting-several-sermons-at-once)로 복사본을 지우세요.

:::info
일괄 가져오기는 다른 플랫폼에서 옮겨 올 때 시작하기에 가장 적합합니다. 앞으로 설교를 개별적으로 추가하려면 대신 [설교 관리](./managing-sermons.md) 페이지를 사용하세요.
:::

## 팟캐스트 에피소드 가져오기 {#importing-podcast-episodes}

설교가 팟캐스트로 게시되어 있다면(Spotify for Podcasters / Anchor, Buzzsprout, Podbean 등), 에피소드를 오디오 설교로 가져올 수 있습니다.

1. **Podcast RSS Feed**를 선택하고 피드 주소를 **Podcast Feed URL**에 붙여 넣으세요. 주소를 찾는 곳은 다음과 같습니다.
   - **Spotify for Podcasters (Anchor)** -- **Settings** > **Availability** > **RSS distribution**. 주소는 `https://anchor.fm/s/…/podcast/rss` 형식입니다.
   - **Buzzsprout** -- 팟캐스트 대시보드의 **RSS Feed** 링크.
   - 대부분의 다른 호스팅 서비스는 팟캐스트의 설정이나 배포 페이지에 RSS 피드 주소를 표시합니다.
2. **Fetch**(불러오기)를 클릭하세요. 팟캐스트의 이름과 아트워크가 에피소드 표 위에 나타납니다(표 열은 **Import**(가져오기), **Title**(제목), **Publish Date**(게시일)입니다). 최근 200개까지 표시됩니다. 피드를 불러올 수 없거나, RSS 팟캐스트 피드가 아니거나, 5MB를 넘으면 "Couldn't load the feed. Check the address and try again."(피드를 불러올 수 없습니다. 주소를 확인하고 다시 시도하세요.)이 표시됩니다. 에피소드에 미디어 파일이 없는 피드라면 "No episodes were found in this feed."(이 피드에서 에피소드를 찾을 수 없습니다.)가 표시됩니다.
3. 새 에피소드는 자동으로 선택됩니다. 에피소드의 오디오 파일이 이미 라이브러리의 설교에 있다면 **Already imported**(이미 가져옴)로 표시되어 선택할 수 없으므로, 같은 에피소드가 두 번 추가되지 않습니다.
4. 원하지 않는 에피소드의 선택을 해제하고, **Import Into Playlist**(재생 목록에 가져오기)에서 재생 목록을 고른 다음 **Import**(가져오기)를 클릭하세요. 재생 목록을 고르지 않으면 "Please select a playlist"(재생 목록을 선택하세요)가, 아무것도 체크하지 않았다면 "Check at least one episode to import."(가져올 에피소드를 하나 이상 체크하세요.)가 표시됩니다.

각 에피소드는 오디오 설교가 됩니다. 제목, 설명, 게시일, 아트워크(에피소드 자체의 이미지, 또는 없으면 프로그램의 이미지), 길이가 복사되며, 에피소드의 미디어 파일이 설교의 **Audio File URL**(오디오 파일 URL)이 됩니다. 이 설교에는 영상 제공자가 없습니다. 구성원은 B1 앱에서 이 설교에 **Listen**(듣기)과 **Download audio**(오디오 다운로드)가 표시되는 것을 볼 수 있으며, 이 설교들은 여러분의 [팟캐스트 피드](./podcast-feed.md)에도 포함됩니다.

가져오기는 피드에 대한 실시간 연결이 아니라 한 번 복사하는 작업입니다. 새 에피소드를 게시하면 같은 피드 주소로 가져오기를 다시 실행하세요. 새 에피소드만 확인됩니다.

:::note
가져오기는 각 에피소드에 첨부된 미디어 파일을 설교의 오디오로 사용하며, 변환하지 않습니다. 팟캐스트 에피소드가 영상 파일이라면, 영상 플레이어에서 재생되도록 YouTube, Vimeo 또는 [설교 관리](./managing-sermons.md)를 통해 추가하는 편이 좋습니다.
:::

:::tip
다시 가져오지 않고도 웹사이트나 앱에 팟캐스트를 항상 그대로 반영하는 목록을 원하시나요? [웹사이트 페이지 편집기](../website/page-editor.md)에서 페이지에 **Podcast** 요소를 추가한 다음, 그 페이지를 [모바일 앱](../settings/mobile-app.md)에 **Page** 탭으로 추가하세요.
:::

## 관련 문서 {#related-articles}

- [설교 관리](./managing-sermons.md) -- 가져온 설교 세부 정보 편집
- [재생 목록](./playlists.md) -- 설교 시리즈 만들기 및 관리
- [팟캐스트 피드](./podcast-feed.md) -- 설교를 팟캐스트로 게시하기
- [실시간 스트리밍](./live-streaming.md) -- 예배 실시간 스트리밍 설정
