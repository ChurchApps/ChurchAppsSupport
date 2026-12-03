---
title: "팟캐스트 피드"
description: "B1 Admin에서 설교를 팟캐스트로 게시하세요. 피드 주소를 찾고, 설교에 오디오 파일을 추가하고, 피드에 포함되는 내용을 알아보고, Apple Podcasts나 Spotify에 제출하는 방법을 안내합니다."
---

# 팟캐스트 피드

<div class="article-intro">

B1 Admin은 교회를 위한 팟캐스트 RSS 피드를 자동으로 만듭니다. 직접 연결된 오디오 또는 영상 파일이 있는 설교는 모두 에피소드가 되므로, 성도들은 Apple Podcasts, Spotify 또는 다른 팟캐스트 앱에서 설교를 따라 들을 수 있습니다. 따로 켤 것은 없습니다. 설교에 오디오를 첨부하고, 등록하고 싶은 디렉터리에 피드 주소를 전달하기만 하면 됩니다.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- 역할의 **Content**(콘텐츠) 섹션에서 **Edit Services**(예배 편집) 권한이 필요합니다. 접근 권한이 없다면 [역할 및 권한](../settings/roles-permissions.md)을 참고하세요.
- **Audio File URL**(오디오 파일 URL)(또는 직접 연결된 `.mp3`, `.m4a`, `.mp4` 파일 링크)이 있는 설교가 최소 한 개 필요합니다. 에피소드가 없는 피드는 대부분의 디렉터리에서 거부됩니다.
- [외관](../website/appearance.md#logo-and-branding)에서 **Light Background Logo**(밝은 배경 로고)를 올리세요. 이 로고가 팟캐스트 아트워크로 사용됩니다.

</div>

## 피드 주소 찾기 {#finding-your-feed-url}

1. B1 Admin에서 [점프 메뉴](../introduction.md#getting-around-with-the-jump-menu)(왼쪽 상단의 검색창)를 열고 **Sermons**(설교)를 펼친 다음 **Sermons**를 클릭하세요.
2. 오른쪽 열의 **Playlists**(재생 목록) 패널 아래에서 **Podcast Feed**(팟캐스트 피드) 패널을 찾으세요. 이 패널에는 피드 주소가 표시되며, 주소는 `/sermons/rss/`로 끝나고 그 뒤에 교회 ID가 붙습니다. 안내 문구는 "Submit this URL to Apple Podcasts / Spotify. Only sermons with an audio or video file are included."(이 URL을 Apple Podcasts / Spotify에 제출하세요. 오디오 또는 영상 파일이 있는 설교만 포함됩니다.)입니다.
3. 주소 옆의 복사 아이콘을 클릭하세요. "Podcast feed URL copied"(팟캐스트 피드 URL이 복사되었습니다)가 표시되면 클립보드에 들어간 것입니다.

피드는 공개되어 있으며 로그인이 필요 없으므로, 어디에든 제출하기 전에 아무 팟캐스트 앱에 붙여 넣어 미리 볼 수 있습니다.

## 포함되는 설교 {#which-sermons-are-included}

팟캐스트 앱이 피드를 요청할 때마다 공개 설교 라이브러리로부터 피드가 만들어지므로, 항상 최신 상태입니다. 설교는 다음 조건을 만족하면 에피소드가 됩니다.

- **Audio File URL**이 있거나, 영상 링크가 `.mp3`, `.m4a`, `.mp4`로 끝나는 직접 미디어 파일입니다. YouTube, Vimeo, Facebook 플레이어만 삽입된 설교는 팟캐스트 앱이 내려받을 수 있는 파일이 필요하므로 빠집니다.
- **Publish Date**(게시일)가 오늘이거나 그 이전이거나, 게시일이 없습니다. 미래 날짜로 예약된 설교는 그날부터 피드에 포함됩니다.

각 에피소드에는 설교의 **Title**(제목), **Description**(설명), **Publish Date**(게시일), **Total Sermon Duration**(설교 총 길이)(에피소드 길이로 표시됨), **Thumbnail**(썸네일)(에피소드 아트워크로 사용됨)이 담깁니다. 에피소드는 최신순으로 나열됩니다.

:::info
영구 실시간 URL은 파일이 아니라 실시간 플레이어를 가리키므로 피드에서 빠집니다.
:::

## 피드 제목과 아트워크 {#feed-title-and-artwork}

팟캐스트의 제목과 작성자는 [교회 설정](../settings/church-settings.md)에 입력한 교회 이름입니다. 프로그램 아트워크는 **Website > Appearance**(웹사이트 > 외관)의 **Light Background Logo**입니다. 팟캐스트 디렉터리는 최소 1400x1400픽셀의 정사각형 아트워크를 요구하므로, 가로가 긴 로고는 일부 디렉터리에서 거부되거나 잘릴 수 있습니다. 피드는 영어로 게시되며 **Religion & Spirituality > Christianity**(종교 및 영성 > 기독교) 분류에 속합니다.

## 설교에 오디오 추가하기 {#adding-audio-to-a-sermon}

재생 가능한 파일을 설교에 넣는 방법은 세 가지입니다.

- **링크 붙여 넣기.** 설교를 **Edit**(편집)로 열고, MP3 또는 M4A 파일 하나에 대한 직접 링크를 **Audio File URL (for podcast)**(오디오 파일 URL(팟캐스트용))에 붙여 넣은 다음 **Save**를 클릭하세요. 링크는 파일 자체를 가리켜야 합니다(보통 `.mp3` 또는 `.m4a`로 끝납니다). 팟캐스트 페이지나 피드 주소를 가리키면 안 됩니다. [설교 세부 정보](./managing-sermons.md#sermon-details)를 참고하세요.
- **파일 업로드하기.** 이미 저장된 설교를 열고, **Audio File URL** 상자 아래의 **Upload Audio**(오디오 업로드)를 클릭한 다음, MP3 또는 M4A 파일(최대 25MB)을 고르세요. URL은 자동으로 채워집니다. **Save**를 클릭하세요.
- **기존 팟캐스트 가져오기.** 설교가 이미 다른 곳에서 팟캐스트로 게시되고 있다면, **Add Sermon > Bulk Import > Podcast RSS Feed**(설교 추가 > 일괄 가져오기 > 팟캐스트 RSS 피드)를 선택하여 에피소드를 한 번에 오디오 설교로 가져오세요. [팟캐스트 에피소드 가져오기](./bulk-import.md#importing-podcast-episodes)를 참고하세요.

설교에는 영상(웹사이트와 앱용)과 오디오 파일(피드용)을 모두 둘 수 있으며, 피드는 오디오 파일을 사용합니다.

## 피드 제출하기 {#submitting-your-feed}

각 디렉터리는 피드 주소를 한 번 입력받은 뒤, 자체 일정에 따라 새 에피소드가 있는지 확인합니다.

1. **Apple Podcasts** -- Apple Podcasts Connect에 로그인하여 RSS 피드가 있는 새 쇼를 추가하고, 피드 URL을 붙여 넣으세요. Apple은 새 쇼를 목록에 올리기 전에 검토합니다.
2. **Spotify** -- Spotify for Podcasters에서 이미 호스팅 중인 팟캐스트를 추가하도록 선택하고 피드 URL을 붙여 넣으세요. 이메일로 소유권을 확인합니다.
3. **기타 앱과 디렉터리**(Amazon Music, Pocket Casts, Overcast 등) -- 각각 같은 URL을 받는 "add a podcast by RSS"(RSS로 팟캐스트 추가) 옵션이 있습니다.

등록된 뒤에는 각 앱이 다음번에 피드를 읽을 때 새 설교가 나타납니다. 보통 설교의 게시일로부터 몇 시간 안에 나타납니다.

:::tip
게시하기 전에 각 설교에 **Total Sermon Duration**(설교 총 길이)과 정사각형에 가까운 **Thumbnail**(썸네일)을 채우세요. 팟캐스트 앱은 에피소드 목록에 길이를 표시하고, 썸네일을 에피소드 아트로 사용합니다.
:::

## 팟캐스트 피드, 팟캐스트 가져오기, 팟캐스트 요소 {#podcast-feed-podcast-import-and-the-podcast-element}

B1에는 혼동하기 쉬운 팟캐스트 기능이 세 가지 있습니다.

- **팟캐스트 피드**(이 페이지)는 *여러분의* 설교를 팟캐스트 앱으로 *내보냅니다*.
- [일괄 가져오기](./bulk-import.md#importing-podcast-episodes)의 **Podcast RSS Feed** 가져오기는 이미 운영 중인 팟캐스트의 에피소드를 오디오 설교로 설교 라이브러리에 *복사해 들여옵니다*.
- [웹사이트 페이지 편집기](../website/page-editor.md)의 **Podcast** 요소는 라이브러리에 추가하지 않고도 웹사이트 페이지에 외부 피드의 에피소드를 표시합니다.

## 관련 문서

- [설교 관리](./managing-sermons.md) -- 설교 추가 및 오디오 파일 첨부
- [일괄 가져오기](./bulk-import.md) -- 기존 팟캐스트의 에피소드 가져오기
- [외관](../website/appearance.md) -- 팟캐스트 아트워크로 쓰이는 로고 올리기
- [설교(구성원)](../../b1-church/content/sermons.md) -- 구성원이 앱에서 오디오 설교를 듣는 방법
