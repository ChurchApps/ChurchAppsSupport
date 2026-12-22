---
title: "요소 참조"
description: "B1 Admin 페이지 편집기의 모든 요소와 각 설정: 레이아웃, 텍스트, 미디어, 교회 데이터, 헌금, 양식, 달력, 고급 임베드."
---

# 요소 참조

<div class="article-intro">

요소는 [페이지 편집기](./page-editor.md)의 섹션에 놓는 구성 요소입니다. 이 페이지는 **Add Elements**(요소 추가) 패널의 모든 요소와 각 요소의 **Content**(내용) 그룹 설정을 나열하므로, 항목을 채우기 전에 각 항목이 무엇을 하는지 알 수 있습니다. **Style**(스타일)과 **Animation**(애니메이션) 그룹은 대부분의 요소에서 같으며, 마지막에 한 번 설명합니다.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- 편집기를 열려면 **Edit Content**(콘텐츠 편집)(content.edit) 권한이 필요합니다
- 요소를 추가, 선택, 이동, 스타일 지정하는 방법은 먼저 [페이지 편집기 사용하기](./page-editor.md)를 읽으세요
- 사용할 사진과 문서는 [파일](./files.md)에서 업로드하세요. 아래의 **Select Photo**(사진 선택) 버튼이 같은 갤러리를 엽니다. **Stock Photos** 탭에서는 무료 Pexels 사진을 검색할 수 있고, **Website templates · AI-generated images** 아래에서는 [사이트 템플릿](./site-templates.md)이 사용하는 AI 생성 사진 12장을 볼 수 있습니다(검색어를 입력하면 이 목록도 좁혀집니다). 검색한 사진이나 템플릿 사진을 고르면 먼저 자를 수 있도록 자르기 도구가 열립니다.

</div>

## 요소 설정 작동 방식 {#how-element-settings-work}

요소를 클릭하면 선택됩니다. 요소 위에 떠 있는 도구 모음이 나타나고, 설정이 오른쪽 패널에 열립니다(더블클릭해도 설정이 열립니다). 패널에는 다음이 있습니다.

- **Visibility**(표시 여부) -- 위쪽의 스위치, **Hide on desktop**(데스크톱에서 숨기기)과 **Hide on mobile**(모바일에서 숨기기)입니다. 해당 화면 크기에서만 요소를 숨깁니다.
- **Content**(내용) -- 요소 고유의 항목입니다. 각 요소마다 아래에 나열되어 있습니다.
- **Style**(스타일) -- 요소별 간격, 크기, 테두리, 색, 글꼴 재정의입니다([Style 그룹](#style-group) 참조).
- **Animation**(애니메이션) -- 요소가 화면에 스크롤되어 들어올 때 재생되는 효과입니다([Animation 그룹](#animation-group) 참조).
- **Advanced**(고급) -- **CSS class**(CSS 클래스) 입력란([Advanced 그룹](#advanced-group) 참조).

변경 사항을 유지하려면 패널 아래쪽의 **Save**(저장)를, 버리려면 **Cancel**(취소)을 클릭하세요. **Delete**(삭제)는 요소를 제거하며, 패널 머리글의 **Duplicate**(복제) 링크는 바로 뒤에 사본을 만듭니다. 저장하지 않은 변경 사항이 있는 상태에서 다른 요소를 클릭하면 편집기가 **Discard changes?**(변경 사항을 버릴까요?)를 묻습니다. **Keep editing**(계속 편집)이나 **Discard**(버리기)를 고르세요.

"rich text"(리치 텍스트)로 표시된 항목은 제목, 굵은 글씨와 기울임꼴, 목록, 링크, 정렬을 위한 서식 도구 모음을 엽니다. 여기에 입력한 모든 내용은 HTML로 저장됩니다.

:::info
**Add Elements** 패널은 요소를 탭으로 나눕니다. **Common**(일반)(레이아웃과 콘텐츠 요소), **Media**(미디어), **Church**(교회)(B1의 다른 부분에서 데이터를 가져오는 요소), **Advanced**(고급)입니다. **All**(전체)은 모든 요소를 보여 주며, [재사용 블록](./blocks.md)이 하나 이상 생기면 **Blocks**(블록) 탭이 나타납니다. 아래의 제목은 이 탭을 따릅니다.
:::

## Common: 레이아웃 요소 {#common-layout-elements}

### Row(행) {#row}

섹션을 나란히 놓인 열로 나눕니다. 각 열에 다른 요소를 놓으세요.

- **Common Options**(공통 옵션) -- **Halves**(절반, 두 개의 같은 너비 열), **Thirds**(삼등분), **Quarters**(사등분), **Fifths**(오등분, 다섯 개의 같은 너비 열), **Custom**(사용자 지정)
- **Custom** -- 열마다 한 행씩 있는 표입니다. 각 열의 **Width**(너비)는 페이지의 12분의 1 단위입니다(**1 - 1/12th**부터 **12 - Full**까지). **Add Column**(열 추가)이나 **Remove**(제거)를 클릭하면 열 수를 바꿀 수 있습니다. 너비의 합은 12가 되어야 합니다. 합이 12이면 표에 초록색으로 **Total: 12/12**가 표시되며, 합이 맞을 때까지 행을 저장할 수 없습니다.
- **Make all columns the same width**(모든 열을 같은 너비로) -- **Custom**일 때 표시됩니다. 선택하면 고른 너비와 관계없이 데스크톱에서 모든 열을 같은 너비로 그립니다. 12분의 1로 똑같이 나눌 수 없는 다섯 개나 일곱 개의 열에 편리합니다.
- **Preview**(미리 보기) -- 결과 열 너비를 보여 주는 색상 막대입니다.
- **Show Mobile Sizes**(모바일 크기 표시) -- **Customize Mobile Layout**(모바일 레이아웃 사용자 지정) 표를 엽니다. 열마다 **Mobile Width**(모바일 너비)가 있으며, 기본값은 **12 - whole**(전체)이므로 휴대폰에서는 열이 세로로 쌓입니다. 모바일 너비의 합이 12일 필요는 없습니다. 예를 들어 6으로 설정한 두 열은 휴대폰에서도 나란히 놓입니다.
- **Show Mobile Order**(모바일 순서 표시) -- **Customize Mobile Order**(모바일 순서 사용자 지정) 표를 엽니다. 각 열에 **Mobile Order**(모바일 순서) 위치를 정할 수 있습니다. 예를 들어 데스크톱에서는 오른쪽에 있는 사진 열을 휴대폰에서는 텍스트 위에 보여 줄 수 있습니다.

열 수를 바꾸면 페이지의 열이 추가되거나 제거되며, 제거된 열의 내용은 삭제됩니다.

### Box(상자) {#box}

다른 요소를 묶는 스타일이 적용된 컨테이너입니다. 상자 안에 요소를 놓으세요.

- **Rounded Corners**(둥근 모서리) -- 상자의 모서리를 둥글게 만듭니다.
- **Translucent**(반투명) -- 상자 배경을 일부 투명하게 만들어 뒤의 섹션이 비쳐 보이게 합니다.
- **Style** 그룹에서 상자에도 섹션과 같은 **Current Colors**(현재 색상) 선택기가 있습니다. 팔레트 조합이 있는 **Suggested**(추천) 탭과, **Background Type**(배경 유형)(**Color**(색), **Image**(이미지), **Youtube Video**(YouTube 영상)), **Heading Color**(제목 색), **Text Color**(텍스트 색), **Link Color**(링크 색)가 있는 **Custom**(사용자 지정) 탭입니다. 이미지 배경에서는 사진을 클릭해 **Focal Point**(초점)를 설정하고, **Background Opacity**(배경 불투명도)와 **Overlay Color**(오버레이 색)를 정할 수도 있습니다. 각 항목의 역할은 [섹션 스타일](./page-editor.md#section-styles)을 참조하세요.

### Carousel(캐러셀) {#carousel}

전체 너비 슬라이드를 차례로 보여 줍니다. 각 슬라이드는 컨테이너입니다. 편집기에서 캐러셀 아래의 점을 사용해 슬라이드로 이동한 다음, 그 안에 요소를 놓으세요.

- **Height (px)**(높이(px)) -- 캐러셀 높이(기본값 250)
- **Slides**(슬라이드) -- 슬라이드 수입니다. 숫자를 늘리면 빈 슬라이드가 추가되고, 줄이면 마지막 슬라이드와 그 내용이 삭제됩니다.
- **Animation**(애니메이션) -- 슬라이드 사이의 **Fade**(페이드)나 **Slide**(슬라이드)입니다.
- **Autoplay**(자동 재생) -- 자동으로 넘깁니다. 켜면 **Slide Interval (seconds)**(슬라이드 간격(초))을 설정합니다(기본값 4).

### White Space(여백) {#white-space}

빈 간격을 만드는 요소입니다.

- **Height (px)**(높이(px)) -- 간격의 높이(기본값 25)

## Common: 콘텐츠 요소 {#common-content-elements}

### Text(텍스트) {#text}

서식이 있는 텍스트 블록입니다.

- **Text Alignment**(텍스트 정렬) -- **Left**(왼쪽), **Center**(가운데), **Right**(오른쪽)
- 내용을 위한 리치 텍스트 편집기입니다. 페이지 제목에는 여기의 제목 스타일을 사용하세요. [접근성 검사기](./accessibility-checker.md)는 제목 순서를 검사할 때 이 제목들을 확인합니다.

### Text with Photo(사진이 있는 텍스트) {#text-with-photo}

이미지 옆(또는 위나 아래)에 놓인 텍스트입니다.

- **Select Photo**(사진 선택) -- 갤러리에서 사진을 고르거나 업로드합니다.
- **Photo Label**(사진 라벨) -- 이미지의 대체 텍스트입니다. 화면 낭독기가 읽으며, 사진을 불러오지 못하면 표시됩니다. 사진이 설정되어 있으면 접근성 검사기가 항상 요구합니다.
- **Photo Position**(사진 위치) -- 텍스트의 **Left**(왼쪽), **Right**(오른쪽), **Top**(위), **Bottom**(아래)
- **Text Alignment**(텍스트 정렬) -- **Left**(왼쪽), **Center**(가운데), **Right**(오른쪽)
- 텍스트를 위한 리치 텍스트 편집기입니다.

### Card(카드) {#card}

이미지, 텍스트, 선택 사항인 링크가 있는 제목 카드입니다.

- **Select Photo**(사진 선택)와 **Photo Label**(사진 라벨) -- 카드의 사진과 대체 텍스트입니다.
- **Link URL (optional)**(링크 URL(선택 사항)) -- 사진과 제목이 연결되는 곳입니다. 카드에 링크가 있는데 제목이나 텍스트가 없으면 접근성 검사기가 경고합니다.
- **Title Alignment**(제목 정렬) -- 제목의 정렬(기본값은 가운데)
- **Title**(제목) -- 카드 제목입니다.
- **Text Alignment**(텍스트 정렬)과 카드 본문을 위한 리치 텍스트 편집기입니다.

### Expandable(펼치기) {#expandable}

답을 펼쳐서 보여 주는 질문으로, FAQ 형식의 내용에 씁니다. 질문마다 Expandable 하나를 추가하세요.

- **Heading Type**(제목 유형) -- **Heading**(제목)은 화살표가 있는 작은 제목으로, **Link**(링크)는 가운데 정렬된 링크로 보여 줍니다.
- **Title**(제목) -- 방문자가 클릭하는 질문이나 라벨입니다.
- 답을 위한 리치 텍스트 편집기입니다.
- **Icon Color**(아이콘 색) -- 펼치기 화살표의 색입니다.

### Icon Feature(아이콘 강조) {#icon-feature}

사역이나 기능을 강조하기 위한 아이콘, 짧은 제목, 설명입니다.

- **Choose Icon**(아이콘 선택) -- 아이콘 선택기를 엽니다.
- **Title**(제목) -- 강조 제목입니다.
- 설명을 위한 리치 텍스트 편집기입니다.
- **Icon Color**(아이콘 색)
- **Icon Size**(아이콘 크기) -- **Small**(작게), **Medium**(보통), **Large**(크게)
- **Text Alignment**(텍스트 정렬)

### Testimonial(간증) {#testimonial}

출처가 붙은 하나 이상의 인용문입니다.

- **Display Mode**(표시 모드) -- **Show All**(모두 표시)은 모든 인용문을 나열하고, **Rotate**(회전)는 한 번에 하나씩 보여 주며 몇 초마다 다음 인용문으로 페이드됩니다(기기에서 동작 줄이기를 요청한 방문자에게는 움직이지 않습니다).
- **Quotes**(인용문) -- 각 인용문마다 **Add Quote**(인용문 추가)를 클릭하고, **Select Photo**(사진 선택)(선택 사항), **Quote**(인용문), **Author**(작성자), **Role**(역할)(예: "Member since 2015"(2015년부터 교인))을 채웁니다. 휴지통 아이콘으로 인용문을 제거합니다.

### Social Icons(소셜 아이콘) {#social-icons}

교회의 소셜 미디어 프로필로 연결되는 아이콘입니다. 입력한 네트워크만 표시됩니다.

- **Facebook**, **Instagram**, **WhatsApp**, **YouTube**, **X**, **TikTok**, **Vimeo**, **Podcast** -- 각각 링크를 입력합니다. **WhatsApp**에는 전화번호가 담긴 `https://wa.me/` 링크나 그룹 초대 링크를 사용하세요.
- **Icon Style**(아이콘 스타일) -- **Filled**(채움)(색 원에 흰 아이콘) 또는 **Outlined**(테두리)(테두리가 있는 원)
- **Size**(크기) -- **Small**(작게), **Medium**(보통), **Large**(크게)
- **Alignment**(정렬) -- **Left**(왼쪽), **Center**(가운데), **Right**(오른쪽)
- **Color**(색) -- 채움일 때는 원의 색, 테두리일 때는 아이콘과 테두리의 색입니다.

### Countdown(카운트다운) {#countdown}

날짜나 다음 주간 예배까지 줄어드는 타이머입니다.

- **Mode**(모드) -- **Weekly Service**(주간 예배)는 방문자의 현지 시간 기준으로 다음 **Day of Week**(요일)와 **Time**(시간)(기본값 일요일 오전 10:00)까지 카운트다운하며, 예배가 시작되고 약 한 시간 뒤에 다음 주를 위해 다시 시작합니다. **Specific Date**(특정 날짜)는 **Target Date**(목표 날짜)와 시간까지 카운트다운합니다.
- **Title**(제목) -- 타이머 위의 선택 사항인 제목입니다.
- **Completed Text**(완료 문구) -- 시간이 되었을 때 표시됩니다(기본값 "Starting now!"(지금 시작합니다!)).
- **Show Days**(일 표시)와 **Show Hours**(시간 표시) -- 체크를 해제하면 해당 칸을 숨기고 더 작은 단위로만 셉니다.

### Stats(통계) {#stats}

라벨이 있는 큰 숫자의 줄입니다.

- **Columns**(열) -- 한 줄에 2, 3, 4개
- **Stats**(통계) -- 각 숫자마다 **Add Stat**(통계 추가)을 클릭하고 **Prefix**(접두사)(예: `$`), **Value**(값), **Suffix**(접미사)(예: `+` 또는 `%`), **Label**(라벨)(예: "Members"(구성원))을 입력합니다.

### Table(표) {#table}

간단한 데이터의 행과 열입니다.

- **Rows**(행)와 **Columns**(열) -- 격자 크기입니다. 숫자를 입력하고 Enter를 누르거나 다른 곳을 클릭하면 크기가 바뀝니다. 새 칸은 비어서 시작하고, 제거된 칸은 삭제됩니다.
- **First Row is Header**(첫 행이 머리글) -- **Yes**는 첫 행을 열 제목으로 표시합니다.
- **Text formatting**(텍스트 서식) -- **Yes**는 칸의 서식(굵게, 링크, 목록)을 지정할 수 있게 합니다. 칸을 클릭하면 편집기가 열리며, **Done**(완료)으로 닫습니다. **No**는 일반 텍스트 상자를 만듭니다.
- **Size**(크기) -- 행 높이 **Medium**(보통) 또는 **Small**(작게)
- 설정 아래의 칸 격자에 내용을 입력합니다.

### Button Link(버튼 링크) {#button-link}

행동을 유도하는 버튼입니다.

- **Text**(텍스트) -- 버튼의 라벨입니다. 버튼에 URL은 있는데 텍스트가 없으면 접근성 검사기가 경고합니다.
- **URL** -- 이동할 곳입니다(`/visit` 같은 페이지 경로나 전체 주소).
- **Variant**(변형) -- **Contained**(채움), **Outlined**(테두리), 또는 **Text only**(텍스트만, 배경과 테두리 없음)
- **Color**(색) -- **Primary**(기본), **Secondary**(보조), **Error**(오류), **Warning**(경고), **Info**(정보), **Success**(성공) 중 하나이며, [팔레트의 의미 색상](./appearance.md#color-palette)에서 가져옵니다.
- **Shape**(모양) -- **Theme default**(테마 기본값), **Square**(사각형), **Rounded**(둥근 모서리), 또는 **Pill**(알약형)
- **Alignment**(정렬) -- **Default**(기본값), **Left**(왼쪽), **Center**(가운데), 또는 **Right**(오른쪽), 열 안에서의 정렬입니다.
- **Choose icon**(아이콘 선택) -- 아이콘 선택기에서 라벨 옆에 아이콘을 추가합니다. **No icon**(아이콘 없음)을 누르면 제거됩니다.
- **Open in new tab**(새 탭에서 열기)
- **Full Width**(전체 너비) -- 버튼을 열 전체로 늘립니다.
- **Second button (optional)**(두 번째 버튼, 선택 사항) -- 첫 번째 버튼 옆에 표시되는 두 번째 버튼의 **Text**(텍스트)와 **URL**입니다. 색과 모양은 첫 번째 버튼과 같습니다. 둘 중 하나를 입력하면 자체 **Variant**(기본값은 **Outlined**), **Choose icon**, **Open in new tab**도 고를 수 있습니다. 단일 버튼으로 쓰려면 둘 다 비워 두세요.

## Media(미디어) {#media}

### Image(이미지) {#image}

선택 사항으로 링크를 걸 수 있는 사진 한 장입니다.

- **Select Photo**(사진 선택) -- 갤러리에서 고르거나 업로드합니다.
- **Photo Label**(사진 라벨) -- 대체 텍스트입니다. 접근성 검사기가 요구합니다.
- **Link URL (optional)**(링크 URL(선택 사항)) -- 사진을 링크로 만듭니다.
- **Open link in new tab**(새 탭에서 링크 열기)
- **Do not resize image**(이미지 크기 조절 안 함) -- 열에 맞게 축소하지 않고 원래 크기로 보여 줍니다.
- **Enable Lightbox**(라이트박스 켜기) -- 사진을 클릭하면 전체 화면으로 엽니다. **Link URL**이 설정되어 있는 동안에는 자동으로 꺼집니다.
- **Image Alignment**(이미지 정렬) -- **Left**(왼쪽), **Center**(가운데), **Right**(오른쪽)

### Video(영상) {#video}

삽입된 영상 플레이어입니다.

- **Type**(유형) -- **YouTube** 또는 **Vimeo**
- **ID** -- 전체 주소가 아니라 영상 ID만 입력합니다. YouTube는 `watch?v=` 뒤의 부분(예: `dQw4w9WgXcQ`)이고, Vimeo는 `vimeo.com/` 뒤의 숫자입니다.

### Gallery(갤러리) {#gallery}

사진의 격자입니다.

- **Layout**(레이아웃) -- **Grid**(격자)(사진이 원래 모양을 유지), **Masonry**(메이슨리)(엇갈린 열 배치), **Square**(정사각형)(모든 사진을 정사각형으로 자름), **Wide**(와이드)(모든 사진을 넓은 직사각형으로 자름)
- **Columns**(열) -- 2, 3, 4
- **Spacing**(간격) -- **Small**(작게), **Medium**(보통), **Large**(크게)
- **Photos**(사진) -- **Add Photo**(사진 추가)를 클릭한 다음 **Select Image**(이미지 선택)(또는 **Image URL**(이미지 URL)을 붙여 넣기)를 고르고, **Alt Text**(대체 텍스트)와 선택 사항인 **Caption**(캡션)을 입력합니다. 접근성 검사기는 대체 텍스트가 없는 갤러리 사진을 표시합니다. 휴지통 아이콘으로 사진을 제거합니다.

### Location(위치) {#location}

주소를 중심으로 한 지도입니다.

- **Address**(주소) -- 위치를 찾아 중심에 둘 장소입니다(예: `City Hall, New York, NY`).
- **Label**(라벨) -- 교회 이름 같은 마커 라벨입니다. 이 항목을 설정해야 마커가 표시됩니다.
- **Zoom Level**(확대 수준) -- 8(도시)부터 20(건물)까지의 슬라이더이며, 시작값은 15입니다.

## Church(교회) {#church}

### Logo(로고) {#logo}

[외관](./appearance.md#logo-and-branding)에서 설정한 교회 로고입니다. 여기서 업로드할 것은 없습니다.

- **Link URL (optional)**(링크 URL(선택 사항)) -- 로고가 연결되는 곳(예: `/`)

### Sermons(설교) {#sermons}

설교 라이브러리입니다.

- **Layout**(레이아웃) -- **Browse (playlists)**(찾아보기(재생 목록))는 전체 대화형 탐색기입니다(재생 목록, 설교, 영상 순). **Grid**(격자)와 **List**(목록)는 설교를 평평하게 보여 주며, **Featured Latest**(최신 추천)는 가장 최근 설교를 하나의 큰 카드로 보여 줍니다.
- **Grid**, **List**, **Featured Latest**의 경우: **Playlist**(재생 목록)는 설교를 [재생 목록](../sermons/playlists.md) 하나로 제한합니다(기본값은 **All Playlists**(모든 재생 목록)). **Number of Sermons**(설교 수)(격자와 목록에서만, 기본값 6), **Show Titles**(제목 표시), **Show Dates**(날짜 표시)가 있습니다.

### Podcast(팟캐스트) {#podcast}

팟캐스트 피드의 에피소드입니다. 각 에피소드에는 오디오 플레이어, **Download**(다운로드) 링크, 그리고 에피소드 페이지(피드에 페이지 링크가 없으면 오디오 파일)를 보내는 **Share**(공유) 버튼이 있습니다.

- **Podcast RSS Feed URL**(팟캐스트 RSS 피드 URL) -- Apple Podcasts, Spotify for Creators, Buzzsprout 등의 피드 주소입니다. 이 항목을 설정하기 전에는 아무것도 표시되지 않습니다.
- **Episodes to show**(표시할 에피소드) -- 기본값 10
- **Show Dates**(날짜 표시)와 **Show Descriptions**(설명 표시)

이 요소는 사이트에서 어떤 팟캐스트든 소개하기 위한 것입니다. 자신의 설교를 팟캐스트로 게시하려면 [설교 관리](../sermons/managing-sermons.md#your-podcast-feed)를 참조하세요.

### Stream(스트림) {#stream}

[라이브 스트림](../sermons/live-streaming.md) 플레이어입니다.

- **Mode**(모드) -- **Video Only**(영상만), 또는 영상 옆에 채팅을 포함하는 **Video and Interaction**(영상과 상호작용)
- **Offline Content**(오프라인 콘텐츠) -- 라이브가 아닐 때 보여 줄 내용입니다. **Next Service Time**(다음 예배 시간)(다음 예배까지의 카운트다운), **Hide**(숨기기)(아무것도 없음), **Block**(블록)([재사용 블록](./blocks.md) 중 나타나는 **Block** 목록에서 고른 블록)입니다.

### Donation(헌금) {#donation}

페이지에 놓는 전체 헌금 양식입니다. [온라인 헌금](../donations/online-giving-setup.md)이 설정되어 있어야 합니다.

- **Gift Options**(헌금 옵션) -- **Allow single (one-time) gifts**(일회성 헌금 허용)와 **Allow recurring gifts**(정기 헌금 허용). 하나를 체크 해제하면 다른 것만 제공합니다.
- **Fund Options**(기금 옵션) -- **Show fund selector to donors**(헌금자에게 기금 선택기 표시). **Limit to specific funds**(특정 기금으로 제한)는 헌금자가 고를 수 있는 [기금](../donations/funds.md)을 고릅니다(비워 두면 모든 기금을 허용합니다). **Default fund**(기본 기금)는 페이지가 열릴 때 미리 선택됩니다. 기금 선택기를 숨기고 기본 기금을 설정하면 이 페이지의 모든 헌금이 한 기금으로 갑니다.

### Donate Link(헌금 링크) {#donate-link}

금액과 기금이 미리 선택된 상태로 헌금 페이지를 여는 버튼입니다.

- **Url** -- **Donation** 요소가 있는 페이지로, 보통 `/donate`입니다.
- **Text**(텍스트) -- 버튼 위의 제목(기본값 "DONATE NOW"(지금 헌금하기))
- **Funds**(기금) -- 각 버튼이 헌금하는 기금입니다.
- **Donation Amounts**(헌금 금액) -- **Amount**(금액)를 입력하고 **Add**(추가)를 클릭하면 제안 금액이 추가됩니다. 최대 다섯 개까지 가능합니다. 칩의 x를 클릭하면 제거됩니다.

### Form(양식) {#form}

[양식](../forms/creating-forms.md) 중 하나를 삽입합니다.

- **Select**(선택) -- 보여 줄 양식입니다. 독립형 양식만 나타나며(사람이나 그룹에 연결된 양식은 제외됩니다), 아직 양식이 없으면 패널에 **Create a new form**(새 양식 만들기) 링크가 나타납니다. 양식에 [머리글 사진](../forms/creating-forms.md#adding-a-header-photo)이 있으면 질문 위에 표시됩니다.

### Calendar(달력) {#calendar}

그룹 달력이나 큐레이션 달력의 행사입니다. 전체 안내는 [달력 요소 사용하기](./page-editor.md#using-the-calendar-element)를 참조하세요.

- **Select**(선택) -- **Group Calendar**(그룹 달력) 또는 **Curated Calendar**(큐레이션 달력), 그다음 **Select Calendar**(달력 선택)
- **Display**(표시) -- **Month calendar**(월간 달력) 또는 **Upcoming events**(다가오는 행사)
- **Upcoming events**의 경우: **Layout**(레이아웃)(**Grid**(격자) 또는 **Scrolling (automatic)**(자동 스크롤)), **Number of Events**(행사 수)(기본값 12), 그리고 큐레이션 달력의 경우 **Group badge**(그룹 배지)(**Hidden**(숨김) 또는 **Show the group on each event**(각 행사에 그룹 표시))
- **Only events tagged**(다음 태그가 있는 행사만) -- 이 태그가 있는 행사만 보여 줍니다. 비워 두면 모든 행사를 보여 줍니다.

### Group List(그룹 목록) {#group-list}

공개 그룹의 타일입니다.

- **Label**(라벨) -- 이 라벨이 있는 그룹만 보여 줍니다(예: `Small Groups`). 비워 두면 모든 공개 그룹을 보여 줍니다.
- **Layout**(레이아웃) -- **Grid**(격자) 또는 **Scrolling (automatic)**(자동 스크롤)([스크롤 레이아웃](./page-editor.md#scrolling-layouts) 참조)

### Groups Browser(그룹 탐색기) {#groups-browser}

그룹을 검색하고 걸러 볼 수 있는 디렉터리입니다.

- **Heading (optional)**(제목(선택 사항)) -- 필터 행 위에 표시됩니다(예: "Find a Group"(그룹 찾기)).
- **Pre-filter category (optional)**(사전 필터 카테고리(선택 사항)) -- 디렉터리를 한 카테고리로 제한합니다. 카테고리 드롭다운도 함께 숨겨집니다.
- **Pre-filter label (optional)**(사전 필터 라벨(선택 사항)) -- 한 라벨이 있는 그룹으로 제한합니다(기본값 **Any label**(모든 라벨)).
- **Show search box**(검색 상자 표시)와 **Show category dropdown**(카테고리 드롭다운 표시) -- **Yes**(예) 또는 **No**(아니요)
- **Layout**(레이아웃) -- **Grid**(격자) 또는 **Scrolling (automatic)**(자동 스크롤)

### Campaign Progress(캠페인 진행 상황) {#campaign-progress}

헌금 목표를 위한 실시간 진행 막대입니다.

- **Fund**(기금) -- 목표에 포함되는 헌금의 기금입니다.
- **Goal Amount**(목표 금액) -- 목표치입니다. 백분율은 목표가 설정되어 있을 때만 표시됩니다.
- **Title**(제목) -- 선택 사항인 제목입니다.
- **Start Date**(시작 날짜)와 **End Date**(종료 날짜) -- 이 기간 안의 헌금만 셉니다. 비워 두면 모든 헌금을 셉니다.
- **Show Amounts**(금액 표시) -- 체크를 해제하면 모금액과 목표액 없이 백분율만 보여 줍니다.
- **Donate URL**(헌금 URL) -- 막대 아래에 이 주소를 여는 **Give**(헌금) 버튼을 추가합니다.

### Staff Grid(직원 격자) {#staff-grid}

그룹 구성원의 사진 카드입니다.

- **Group**(그룹) -- 보여 줄 그룹입니다. 그룹의 **Show roster on website**(웹사이트에 명단 표시) 설정이 **Yes**여야 합니다([그룹 설정 구성하기](../groups/creating-groups.md#configuring-group-settings) 참조). 그렇지 않으면 아무것도 표시되지 않습니다.
- **Columns**(열) -- 2, 3, 4
- **Show Roles**(역할 표시) -- 각 리더의 역할 칩을 보여 줍니다.

### Service Times(예배 시간) {#service-times}

출석 설정에서 가져온 캠퍼스별 예배 일정입니다.

- **Title**(제목) -- 제목(기본값 "Service Times"(예배 시간))
- **Show Campus**(캠퍼스 표시) -- 체크를 해제하면 캠퍼스 이름을 숨깁니다. 예를 들어 캠퍼스가 하나뿐인 교회에 유용합니다.

## Advanced(고급) {#advanced}

### HTML {#html}

서드파티 위젯과 임베드를 위한 직접 작성한 마크업입니다.

- **HTML Content**(HTML 내용) -- 렌더링할 마크업입니다. 여기에 있는 `<script>` 태그는 실제 사이트에서 실행됩니다.
- **JavaScript (exclude script tag)**(JavaScript(script 태그 제외)) -- 페이지가 로드될 때 실행되는 스크립트 코드입니다. 여기에 웹 주소만 붙여 넣으면 나타나는 경고는 [HTML 요소 사용하기](./page-editor.md#using-the-html-element)를 참조하세요.

### Embedded Page(삽입된 페이지) {#embedded-page}

프레임에 표시되는 다른 웹 페이지입니다.

- **Source**(출처) -- 페이지의 전체 주소입니다.
- **Height (px)**(높이(px)) -- 프레임 높이(기본값 1000)

## Blocks(블록) {#blocks}

**Block** 요소는 페이지에 놓은 [재사용 블록](./blocks.md)입니다. 설정은 **Block**(블록) 하나뿐이며, 표시할 블록을 고릅니다. 블록이 사용되는 모든 곳의 내용을 바꾸려면 **Website > Blocks**(웹사이트 > 블록)에서 블록 자체를 편집하세요.

## Style 그룹 {#style-group}

**Style**(스타일) 그룹을 사용하면 사이트의 나머지 부분을 건드리지 않고 요소 하나의 모양을 재정의할 수 있습니다. 스타일은 세 가지 플랫폼 **All**(전체), **Desktop Only**(데스크톱 전용), **Mobile Only**(모바일 전용) 아래에 나열되며, 원하는 플랫폼 아래의 **Add a style**(스타일 추가)을 클릭합니다. 각 스타일은 하나의 **Property**(속성)와 값으로 이루어집니다. 기존 스타일을 클릭하면 바꿀 수 있고, 스타일 양식의 **Delete**(삭제)로 제거합니다.

제공되는 속성은 요소에 따라 다릅니다. 전체 목록은 다음과 같습니다.

| 속성 | 값 |
|---|---|
| **Border Color**(테두리 색), **Background Color**(배경 색), **Color**(색) | 선택기의 색 |
| **Border Radius**(테두리 반지름), **Border Width**(테두리 두께) | 픽셀 |
| **Border Style**(테두리 스타일) | none(없음), solid(실선), dotted(점선), dashed(파선), double(이중선), groove(홈), ridge(돌출선), inset(안쪽), outset(바깥쪽) |
| **Font Family**(글꼴) | `Roboto`와 같은 글꼴 이름 |
| **Font Size**(글꼴 크기), **Line Height**(줄 높이) | 픽셀 |
| **Font Style**(글꼴 스타일) | normal(보통) 또는 italic(기울임꼴) |
| **Height**(높이), **Width**(너비), **Min Width**(최소 너비), **Min Height**(최소 높이), **Max Width**(최대 너비), **Max Height**(최대 높이) | 픽셀 |
| **Margin**(여백), **Margin Top**(위쪽 여백), **Margin Right**(오른쪽 여백), **Margin Bottom**(아래쪽 여백), **Margin Left**(왼쪽 여백) | 요소 바깥의 간격(픽셀) |
| **Padding**(안쪽 여백), **Padding Top**(위쪽 안쪽 여백), **Padding Right**(오른쪽 안쪽 여백), **Padding Bottom**(아래쪽 안쪽 여백), **Padding Left**(왼쪽 안쪽 여백) | 요소 안쪽의 간격(픽셀) |
| **Text Shadow**(글자 그림자) | **Offset X - px**(X 오프셋 - px), **Offset Y - px**(Y 오프셋 - px), **Blur Radius - px**(흐림 반지름 - px), 그리고 색(그림자를 없애려면 흐림을 0으로 설정) |

텍스트 유형 요소(Text, Icon Feature, Social Icons)는 글꼴, 색, 간격, 글자 그림자만 제공합니다. 레이아웃과 미디어 요소는 크기와 테두리 옵션도 제공합니다. **Donate Link**는 테두리 스타일만 제공합니다.

:::tip
요소의 여백과 안쪽 여백은 페이지에서 직접 드래그할 수도 있습니다. 요소를 선택한 다음 가장자리의 파란색(여백) 또는 주황색(안쪽 여백) 핸들을 드래그하세요. 값은 간격 단계(xs, sm, md, lg, xl, xxl)에 맞춰지고, 말풍선에 단계와 픽셀이 표시됩니다. 사이트 전체를 바꾸려면 요소를 하나씩 꾸미지 말고 [외관](./appearance.md)을 사용하세요.
:::

## Animation 그룹 {#animation-group}

- **On Show Animation**(표시 시 애니메이션) -- **None**(없음), **Slide Left**(왼쪽으로 슬라이드), **Slide Right**(오른쪽으로 슬라이드), **Slide Up**(위로 슬라이드), **Slide Down**(아래로 슬라이드), **Fade In**(페이드 인), **Grow**(커지기), **Shrink**(작아지기), **Pulse**(맥박), **Colorize**(색 입히기), **Focus**(초점) 중 하나입니다. 요소가 화면에 스크롤되어 들어올 때 효과가 재생됩니다.
- **On Show Speed**(표시 시 속도) -- **Slow**(느리게), **Normal**(보통), **Fast**(빠르게)

애니메이션 양식의 **Update**(업데이트)를 클릭해 적용한 다음, 요소를 **Save**(저장)하세요.

## Advanced 그룹 {#advanced-group}

모든 요소에는 **CSS class**(CSS 클래스) 입력란 하나가 있는 **Advanced**(고급) 그룹이 있습니다. 공백으로 구분한 클래스 이름이 사이트의 요소에 추가됩니다. 요소 하나, 또는 같은 클래스를 공유하는 여러 요소를 **Style** 그룹이 제공하지 않는 방식으로 꾸미려면 [모양](./appearance.md#custom-css-and-javascript)의 **Custom CSS**에 해당 규칙을 작성하세요. 섹션에도 같은 **CSS class** 입력란이 있습니다([섹션 스타일](./page-editor.md#section-styles) 참조).

## 관련 문서

- [페이지 편집기 사용하기](./page-editor.md) -- 섹션과 요소 추가, 이동, 스타일 지정
- [재사용 블록](./blocks.md) -- 콘텐츠를 한 번 만들어 여러 페이지에 배치하기
- [접근성 검사기](./accessibility-checker.md) -- 게시하기 전에 편집기가 검사하는 항목
- [파일](./files.md) -- 요소가 사용하는 사진과 문서 업로드
