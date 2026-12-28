---
title: "콘텐츠 엔드포인트"
description: "ChurchApps Content API 엔드포인트 참조: 웹사이트 페이지, 블로그 게시물, 설교, 행사, 등록, 장소와 자원 예약, 파일, 저장소, 성경 조회, 찬양곡을 다룹니다."
---

# 콘텐츠 엔드포인트

<div class="article-intro">

콘텐츠(Content) 모듈은 웹사이트 페이지, 섹션, 요소, 블록, 블로그 게시물, 리디렉션, 설교, 재생목록, 스트리밍 서비스, 이벤트, RSVP, 이벤트 등록과 결제, 승인 절차가 있는 장소와 자원 예약, 큐레이션 캘린더, 파일, 자체 저장소 제공자, 갤러리, 성경 번역과 구절 조회, 찬양곡, 편곡, 전역 스타일, 스톡 사진, 설정을 관리합니다. API에서 가장 큰 모듈이며, 모든 ChurchApps 애플리케이션에서 CMS, 미디어와 스트리밍, 캘린더와 이벤트 등록, 예배 계획, 성경 기능을 지원합니다.

</div>

**기본 경로:** `/content`

## 페이지 {#pages}

기본 경로: `/content/pages`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:churchId/tree?url=&id=` | Public | — | URL이나 ID로 전체 페이지 트리(섹션, 요소, 블록)를 불러옴. URL로 가져올 때는 내부 ID를 제거함. URL 기반 조회는 `pages.visibility`를 적용하며, 제한된 페이지는 (선택 사항인) JWT가 제한 조건을 충족하지 않으면 `{ restricted: true, visibility }`를 반환 |
| GET | `/public/:churchId` | Public | — | 공개 페이지 목록(`url`, `title`, `metaDescription`). `visibility = everyone`인 페이지만 포함 |
| GET | `/:id` | JWT | — | ID로 페이지 가져오기 |
| GET | `/` | JWT | — | 교회의 모든 페이지 목록 |
| POST | `/duplicate/:id` | JWT | Content.Edit | 모든 섹션과 요소를 포함해 페이지 복제 |
| POST | `/temp/ai` | JWT | Content.Edit | AI가 만든 페이지 저장(한 번의 호출로 페이지, 섹션, 요소를 모두 저장) |
| POST | `/importTree` | JWT | Content.Edit | 중첩된 트리(`title`, `url`, `sections[].elements[]…`)로 페이지 생성. 항상 호출자의 교회 아래에 삽입하며, 본문의 ID는 무시함. 행에는 `column` 자식이 있어야 함. 최대 섹션 30개, 요소 500개 |
| POST | `/` | JWT | Content.Edit | 페이지 생성 또는 업데이트(일괄) |
| POST | `/:id/publish` | JWT | Content.Edit | 페이지 게시: 현재 섹션과 요소의 스냅숏을 저장함. 이후 공개 트리 요청은 그 스냅숏을 제공하고, 편집자는 계속 작업 중인 사본을 봄. `{ publishedAt }`을 반환. 페이지가 없으면 `404` |
| POST | `/:id/discard` | JWT | Content.Edit | 게시되지 않은 변경 사항을 버림: 페이지의 작업 중 섹션과 요소를 게시된 스냅숏으로 바꿈. `{ success: true }`를 반환. 페이지에 게시된 버전이 없으면 `400` |
| DELETE | `/:id` | JWT | Content.Edit | 페이지 삭제 |
| DELETE | `/:id/published` | JWT | Content.Edit | 페이지의 게시된 스냅숏을 삭제(`publishedAt`을 지움). 이후 공개 트리 요청은 다시 작업 중인 사본을 제공 |

### 예제: 페이지 트리 불러오기

```
GET /content/pages/abc-church-id/tree?url=/about
```

```json
{
  "name": "About",
  "url": "/about",
  "sections": [
    {
      "background": "#FFFFFF",
      "textColor": "dark",
      "elements": [
        { "elementType": "textWithPhoto", "answers": { "text": "Welcome" } }
      ]
    }
  ]
}
```

## 섹션 {#sections}

기본 경로: `/content/sections`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:id` | JWT | — | ID로 섹션 가져오기 |
| POST | `/duplicate/:id?convertToBlock=` | JWT | Content.Edit | 섹션을 복제하거나 재사용 가능한 블록으로 변환 |
| POST | `/` | JWT | Content.Edit | 섹션 생성 또는 업데이트(일괄). 정렬 순서를 자동으로 업데이트 |
| POST | `/tree` | JWT | Content.Edit | 한 번의 호출로 중첩된 요소 트리 전체를 포함한 섹션 하나를 생성. 본문: `{ section }`. `section`에는 `pageId` 또는 `blockId`와 중첩된 `elements[]`가 들어 있음. 항상 호출자의 교회 아래에 새 행을 삽입하며, 본문의 ID는 무시함. 저장된 섹션을 반환하고 정렬 순서를 자동으로 업데이트. `pageId`와 `blockId`가 모두 없거나, `answersJSON`, `stylesJSON`, `animationsJSON` 값이 올바른 JSON이 아니거나, 요소의 답변이 검증에 실패하면 `errors[]`와 함께 `400` |
| DELETE | `/:id` | JWT | Content.Edit | 섹션 삭제(정렬 순서를 자동으로 업데이트) |

## 요소 {#elements}

기본 경로: `/content/elements`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:id` | JWT | — | ID로 요소 가져오기 |
| POST | `/duplicate/:id` | JWT | Content.Edit | 모든 하위 항목을 포함해 요소 복제 |
| POST | `/` | JWT | Content.Edit | 요소 생성 또는 업데이트(일괄). 행의 열과 캐러셀 슬라이드를 자동으로 관리 |
| DELETE | `/:id` | JWT | Content.Edit | 요소 삭제 |

## 블록 {#blocks}

기본 경로: `/content/blocks`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:id` | JWT | — | ID로 블록 가져오기 |
| GET | `/` | JWT | — | 모든 블록 목록 |
| GET | `/:churchId/tree/:id` | Public | — | 섹션과 요소를 포함한 전체 블록 트리 불러오기 |
| GET | `/blockType/:blockType` | JWT | — | 블록 유형별로 블록 불러오기(예: footerBlock, elementBlock) |
| GET | `/public/footer/:churchId` | Public | — | 교회의 푸터 블록 트리 불러오기 |
| POST | `/` | JWT | Content.Edit | 블록 생성 또는 업데이트 |
| DELETE | `/:id` | JWT | Content.Edit | 블록 삭제 |

## 링크 {#links}

기본 경로: `/content/links`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:id` | JWT | — (People.View for person links) | ID로 링크 가져오기. `personLink` 카테고리의 링크(교인 기록에 있는 링크)는 People.View가 없으면 `401` 반환 |
| GET | `/` | JWT | — (People.View for person links) | 모든 링크 목록. 선택 사항인 `?category=`로 필터링. 교인 링크는 `?category=personLink&linkData=`(교인 ID)를 요청하지 않으면 제외되며, 이 요청에는 People.View가 필요 |
| GET | `/church/:churchId/filtered?category=` | JWT | — | 공개 범위(everyone, visitors, members, staff, groups)로 필터링된 링크 불러오기 |
| GET | `/church/:churchId?category=` | Public | — | 카테고리별로 교회의 링크 불러오기(공개) |
| POST | `/` | JWT | Content.Edit (People.Edit for person links) | 링크 생성 또는 업데이트(일괄). 카테고리별로 자동 정렬. `personLink` 링크의 일괄 작업에는 대신 People.Edit가 필요하며, 각 링크에 `linkData`(교인 ID)가 있어야 함. 교인 링크는 한 번의 일괄 작업에서 다른 링크와 섞을 수 없고, 기존 링크를 `personLink` 카테고리로 옮기거나 그 카테고리에서 빼낼 수 없음(`401`) |
| DELETE | `/:id` | JWT | Content.Edit (People.Edit for person links) | 링크 삭제 |

## 전역 스타일 {#global-styles}

기본 경로: `/content/globalStyles`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/church/:churchId` | Public | — | 교회의 전역 스타일 불러오기(설정된 것이 없으면 기본값을 반환) |
| GET | `/:id` | JWT | — | ID로 전역 스타일 기록 가져오기 |
| GET | `/` | JWT | — | 인증된 교회의 전역 스타일 불러오기 |
| POST | `/` | JWT | Content.Edit | 전역 스타일 생성 또는 업데이트 |
| DELETE | `/:id` | JWT | Content.Edit | 전역 스타일 삭제 |

## 페이지 기록 {#page-history}

기본 경로: `/content/pageHistory`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/page/:pageId` | JWT | Content.Edit | 페이지의 기록 항목 목록 |
| GET | `/block/:blockId` | JWT | Content.Edit | 블록의 기록 항목 목록 |
| GET | `/:id` | JWT | Content.Edit | ID로 기록 항목 가져오기 |
| POST | `/` | JWT | Content.Edit | 페이지나 블록의 스냅숏 저장. 30일이 지난 항목은 주기적으로 정리 |
| POST | `/restore/:id` | JWT | Content.Edit | 기록 스냅숏으로 페이지나 블록을 복원(현재 콘텐츠를 삭제하고 스냅숏에서 다시 만듦) |
| POST | `/restoreSnapshot` | JWT | Content.Edit | 본문에 포함된 스냅숏 객체로 복원. 본문: `{ pageId, blockId, snapshot }` |

## 게시물(블로그) {#posts}

기본 경로: `/content/posts`

블로그 게시물은 독립된 행입니다. `title`, `slug`(교회마다 고유), `excerpt`, `content`(마크다운 본문), `authorId`, `photoUrl`, `publishDate`, `category`, `tags`로 구성됩니다. `category`는 게시물을 저장할 때 앞뒤 공백이 제거됩니다. `publishDate`가 설정되고 과거 시점이면 게시물이 공개됩니다. 조회 엔드포인트는 각 게시물에 `authorId`로부터 확인한 `authorName`을 추가합니다. [웹사이트 빌더 아키텍처](../../architecture/website-builder.md#blog)를 참고하세요.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/public/:churchId?category=&tag=&page=&pageSize=` | Public | — | 공개된 게시물을 페이지 단위로 나열(페이지당 최대 50개). `category`를 반복하면(`?category=A&category=B`, 최대 50개) 나열된 카테고리 중 하나에 속한 게시물을 반환합니다. 일치 검사는 앞뒤 공백을 무시합니다 |
| GET | `/public/:churchId/categories` | Public | — | 공개된 게시물 전체의 고유 카테고리로, 앞뒤 공백이 제거되고 알파벳순으로 정렬됩니다 |
| GET | `/public/:churchId/slug/:slug` | Public | — | slug로 공개된 게시물 가져오기 |
| GET | `/rss/:churchId?siteUrl=` | Public | — | 공개된 게시물의 RSS 2.0 피드(링크는 `{siteUrl}/blog/{slug}` 형식으로 만듦) |
| GET | `/:id` | JWT | — | ID로 게시물 가져오기. 호출자가 Content.Edit 권한이 없으면 초안 또는 예약 게시물에는 `null`을 반환 |
| GET | `/` | JWT | — | 교회의 모든 게시물 목록. Content.Edit 권한이 없는 호출자는 읽을 수 있는 게시된 게시물만 받음 |
| POST | `/` | JWT | Content.Edit | 게시물 생성 또는 업데이트(일괄) |
| DELETE | `/:id` | JWT | Content.Edit | 게시물 삭제 |

## 리디렉션 {#redirects}

기본 경로: `/content/redirects`

교회별 URL 리디렉션(`fromPath` → `toPath`)이며, 교회마다 최대 200개까지 만들 수 있습니다. 경로는 정규화되며(소문자, 앞에 슬래시, 뒤에 슬래시 없음), `fromPath`는 교회 안에서 고유해야 합니다. B1App은 404가 될 요청에서 이 리디렉션을 확인하고 HTTP 308로 응답합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/public/:churchId?path=` | Public | — | 경로를 확인(`path`를 생략하면 모든 리디렉션 목록 반환) |
| GET | `/:id` | JWT | — | ID로 리디렉션 가져오기 |
| GET | `/` | JWT | — | 교회의 모든 리디렉션 목록 |
| POST | `/` | JWT | Content.Edit | 리디렉션 생성 또는 업데이트. `fromPath = toPath`는 거부하며 200개 제한을 적용 |
| DELETE | `/:id` | JWT | Content.Edit | 리디렉션 삭제 |

## 설교 {#sermons}

기본 경로: `/content/sermons`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/public/freeshowSample` | JWT | — | FreeShow 재생목록 구조 예시 가져오기 |
| GET | `/public/tvWrapper/:churchId` | JWT | — | 설교, 수업, FreeShow 소스를 포함한 TV 앱 래퍼 가져오기 |
| GET | `/public/tvFeed/:churchId/:sermonId` | Public | — | 설교 하나를 TV 피드 재생목록으로 가져오기 |
| GET | `/public/tvFeed/:churchId` | Public | — | 모든 공개 재생목록과 설교를 TV 피드로 가져오기 |
| GET | `/public/:churchId` | Public | — | 교회의 모든 공개 설교 목록 |
| GET | `/public/download/:churchId/:sermonId` | Public | — | 공개된 설교의 미디어 파일로 `302` 리디렉션: `audioUrl`, 또는 `videoUrl`이 `.mp3`, `.m4a`, `.mp4` 파일을 직접 가리킬 때의 `videoUrl`. 플랫폼 S3 저장소에 있는 교회의 설교 파일은 설교 제목으로 다운로드되는 짧은 수명의 서명된 링크를 받음. 설교가 없거나, 아직 게시되지 않았거나, 직접 미디어 URL이 없으면 `404` |
| GET | `/rss/:churchId?siteUrl=` | Public | — | 직접 미디어 파일이 있는 교회의 공개 설교를 담은 팟캐스트 RSS 2.0 피드(`application/rss+xml`, iTunes 태그 포함. 다운로드 라우트와 같은 규칙). 항목 링크는 `{siteUrl}/sermons/{id}`로 만듦. 제목은 `podcastTitle` 설정(설정되지 않으면 교회 이름), 이미지는 `podcastImage`(설정되지 않으면 교회 로고)에서 가져옴 |
| GET | `/timeline?sermonIds=` | JWT | — | 설교의 타임라인 데이터 불러오기 |
| GET | `/lookup?videoType=&videoData=` | Public | — | YouTube 또는 Vimeo에서 설교 메타데이터 찾기 |
| GET | `/socialSuggestions?youtubeVideoId=` | JWT | StreamingServices.Edit | 설교 자막을 바탕으로 AI가 소셜 미디어 게시물을 제안 |
| GET | `/outline?url=&title=&author=` | JWT | StreamingServices.Edit | URL로 AI 수업 개요 만들기 |
| GET | `/youtubeImport/:channelId` | JWT | StreamingServices.Edit | YouTube 채널에서 동영상 가져오기. YouTube 검색 API가 제목과 설명에 넣는 HTML 엔티티(예: `&amp;`, `&#39;`)는 디코딩됨 |
| GET | `/vimeoImport/:channelId` | JWT | StreamingServices.Edit | Vimeo 채널에서 동영상 가져오기 |
| GET | `/:id` | JWT | — | ID로 설교 가져오기 |
| GET | `/` | JWT | — | 모든 설교 목록 |
| POST | `/` | JWT | StreamingServices.Edit | 설교 생성 또는 업데이트. 배열 또는 단일 설교 객체를 받으며(항상 배열을 반환), 빈 본문이면 400을 반환. base64 썸네일 업로드 지원 |
| DELETE | `/:id` | JWT | StreamingServices.Edit | 설교 삭제 |

### 예제: YouTube 설교 찾아보기

```
GET /content/sermons/lookup?videoType=youtube&videoData=dQw4w9WgXcQ
```

```json
{
  "title": "Sunday Service - Faith in Action",
  "description": "Pastor John speaks about faith...",
  "thumbnail": "https://img.youtube.com/vi/dQw4w9WgXcQ/default.jpg",
  "duration": 2400,
  "publishDate": "2025-01-15T10:00:00Z"
}
```

## 재생목록 {#playlists}

기본 경로: `/content/playlists`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:id` | JWT | — | ID로 재생목록 가져오기 |
| GET | `/` | JWT | — | 모든 재생목록 목록 |
| GET | `/public/:churchId` | Public | — | 교회의 모든 공개 재생목록 |
| POST | `/` | JWT | StreamingServices.Edit | 재생목록 생성 또는 업데이트(일괄, base64 썸네일 업로드 지원) |
| DELETE | `/:id` | JWT | StreamingServices.Edit | 재생목록 삭제 |

## 스트리밍 서비스 {#streaming-services}

기본 경로: `/content/streamingServices`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:id/hostChat` | JWT | Chat.Host | 서비스의 암호화된 호스트 채팅방 ID 가져오기 |
| GET | `/` | JWT | — | 모든 스트리밍 서비스 목록. 기간이 끝난 비반복 서비스는 자동으로 정리하고, 반복 서비스는 다음 회차로 넘김 |
| POST | `/` | JWT | StreamingServices.Edit | 스트리밍 서비스 생성 또는 업데이트(일괄) |
| DELETE | `/:id` | JWT | StreamingServices.Edit | 스트리밍 서비스 삭제(차단된 IP도 함께 지움) |

## 팟캐스트 피드 {#podcast-feeds}

기본 경로: `/content/podcast`

웹사이트의 팟캐스트 요소를 위해 제3자 팟캐스트 피드를 읽습니다. 교회 자체의 설교 팟캐스트 피드는 `GET /content/sermons/rss/:churchId`입니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/feed?url=` | Public | — | 팟캐스트 RSS 피드를 가져와 JSON으로 반환: `{ title, description, image, link, author, episodes }`. 각 에피소드는 `{ guid, title, pubDate, description, audioUrl, audioType, duration, image, episodeNumber, link }`(`duration`은 초 단위, 처음 200개 에피소드). 결과는 15분 동안 캐시됨. `url`이 없거나, `http`/`https`가 아니거나, 차단된 호스트나 비공개 호스트를 가리키면 `400`. 응답이 RSS 피드가 아니면 `422`. 피드를 불러올 수 없으면 `502` |

## 이벤트 {#events}

기본 경로: `/content/events`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/timeline/group/:groupId?eventIds=` | JWT | — | 그룹의 타임라인 이벤트 불러오기(예외 날짜 포함. 삭제된 발생 건은 건너뛸 수 있음) |
| GET | `/timeline?eventIds=` | JWT | — | 현재 사용자의 그룹에 대한 타임라인 이벤트 불러오기(예외 날짜 포함) |
| GET | `/registerable` | JWT | — | 교회의 이벤트 중 `registrationEnabled`가 설정된 것을 시작 시각순으로 나열 |
| GET | `/requests/mine` | JWT | — | 호출자가 제출한 이벤트 요청(`requestedBy`가 호출자의 교인인 이벤트)을 가장 늦게 시작하는 순서로 나열. 각 이벤트에는 장소와 자원 예약(`roomName` / `resourceName`, `status`)이 담긴 `bookings` 배열이 있음 |
| GET | `/requests/person/:personId` | JWT | Content.Edit or Calendars.Admin | 다른 교인의 경우를 제외하면 `/requests/mine`과 같음 |
| GET | `/pending` | JWT | Content.Edit or Calendars.Admin | 승인을 기다리는 이벤트 요청(`approvalStatus` = `pending`)을 시작 시각순으로 나열 |
| GET | `/resolved` | JWT | Content.Edit or Calendars.Admin | 승인되거나 거절된 이벤트 요청을 가장 늦게 시작하는 순서로 나열 |
| GET | `/subscribe/mine` | JWT | — | 호출자의 개인 캘린더 피드 인증 정보 `{ churchId, personId, token }`을 가져오기. 세 값을 모두 `GET /subscribe`(`?churchId=&personId=&token=`)에 보내면 그 교인의 ICS 피드를 반환하며, 잘못된 토큰이면 `401`. 토큰은 교회와 교인에 묶인 서명이며 만료되지 않음. 사용자에게 교인 기록이 없으면 `400` |
| GET | `/subscribe?churchId=&groupId=&roomId=&curatedCalendarId=&personId=&token=` | Public | — | 이벤트를 ICS 캘린더 피드(`text/calendar`)로 구독. `churchId`는 필수(없으면 `400`)이며, 다음 중 하나와 함께 사용: `groupId`(그룹의 공개 이벤트), `roomId`(그 장소에 승인된 예약이 있는 이벤트. 공개되지 않은 이벤트는 설명과 위치 없이 "Reserved"로 표시됨), `curatedCalendarId`(그 큐레이션 캘린더의 공개 이벤트), 또는 `/subscribe/mine`의 `token`과 함께 쓰는 `personId`(교인이 속한 그룹의 다가오는 이벤트와 반복 이벤트, 그리고 교회의 큐레이션 캘린더에 있는 공개 이벤트). 토큰이 없거나 잘못되면 `401`. 여러 값을 보내면 이 순서에서 첫 번째 값을 사용 |
| GET | `/group/:groupId` | JWT | — | 그룹의 이벤트 가져오기(예외 날짜 포함) |
| GET | `/public/tag/:churchId/:tag` | Public | — | `tags`에 주어진 태그가 포함된 공개 이벤트를 시작 시각순으로 나열. `confirmationMessage`는 제외됨 |
| GET | `/public/registerable/:churchId` | Public | — | 교회의 이벤트 중 `registrationEnabled`가 설정된 것을 시작 시각순으로 나열. `confirmationMessage`는 제외됨 |
| GET | `/public/group/:churchId/:groupId` | Public | — | 그룹의 공개 이벤트 가져오기 |
| GET | `/public/:churchId/:id` | Public | — | 공개 페이지용 이벤트 하나를 가져오며, `roomNames`(거절되지 않은 예약의 장소)를 포함. 대기 중이거나 거절된 이벤트, 그리고 등록을 받지 않는 비공개 이벤트이면 `null` 반환 |
| GET | `/public/:churchId/:id/ical` | Public | — | 그 이벤트 하나를 `.ics` 파일로 내려받기(`text/calendar`, 예외 날짜 적용). 같은 규칙으로 이벤트가 숨겨져 있으면 `404` |
| GET | `/holidays?start=&end=` | JWT | — | 날짜 범위의 공휴일을 `[{ date, name }]`으로 나열(`date`는 `YYYY-MM-DD`). 고정된 미국 공휴일 목록에서 가져옴. `start`의 기본값은 오늘, `end`의 기본값은 `start`로부터 1년 뒤 |
| GET | `/:id` | JWT | — | ID로 이벤트 가져오기 |
| POST | `/` | JWT | Content.Edit, Calendars.Admin, or group leader | 이벤트 생성 또는 업데이트(일괄). Content.Edit나 Calendars.Admin이 없으면 일괄 작업의 모든 이벤트에 호출자가 이끄는 그룹의 `groupId`가 있어야 하며, 업데이트하는 이벤트는 이미 호출자가 이끄는 그룹에 속해 있어야 함(그 밖에는 `401`) |
| POST | `/conflicts` | JWT | — | 저장하기 전에, 제안된 이벤트와 장소 및 자원 예약에 충돌이 있는지 확인. 본문: `{ eventId?, start, end, recurrenceRule?, setupMinutes?, teardownMinutes?, startTime?, endTime?, roomIds, resources: [{ resourceId, quantity }], timeZone? }`. `{ type, roomId, resourceId, blockoutId, conflictingEventId, conflictingEventTitle, date, message }` 배열을 반환하며, `type`은 `room`(이미 예약됨), `resource`(남은 수량이 부족함), `blockout` 중 하나. 빈 배열이면 충돌 없음. 거절된 예약과 `eventId` 자체의 예약은 무시하며, 반복 이벤트는 약 1년 앞까지 확인 |
| POST | `/request` | JWT | — | 이벤트 요청 제출. 본문: `{ title, description?, location?, start, end, allDay?, recurrenceRule?, groupId?, roomIds?, resources?: [{ resourceId, quantity }] }`. `approvalStatus`가 `pending`이고 `requestedBy`가 호출자로 설정된 비공개 이벤트를 만들며, 장소와 자원마다 예약 하나를 추가함(각각 최대 50개. 알 수 없는 ID는 건너뜀). `groupId`는 호출자가 그 그룹에 속해 있거나 Content.Edit가 있을 때만 유지됨. `{ event, bookings }`를 반환. 사용자에게 교인 기록이 없으면 `401` |
| POST | `/ical` | JWT | Content.Edit | iCalendar 파일에서 이벤트를 일괄 생성. 본문: `{ ics, groupId, visibility? }`. `ics`는 파일의 텍스트이며, `visibility`의 기본값은 `public`. `VEVENT`마다(최대 500개) 제목, 설명, 위치, 시작, 종료, 종일 여부, 반복 규칙을 담은 이벤트를 그룹에 만듦. 쓸 수 있는 `TZID`가 없는 시각은 교회의 시간대로 읽음. 만든 이벤트를 반환. `ics`나 `groupId`가 없으면 `400` |
| POST | `/:id/approve` | JWT | Content.Edit or Calendars.Admin | 이벤트 요청 승인: `approvalStatus`를 `approved`로 설정하고, `resolvedBy`와 `resolvedDate`를 기록하며, 이벤트를 공개로 만들고, 요청자에게 알림. 이벤트가 없으면 `404` |
| POST | `/:id/reject` | JWT | Content.Edit or Calendars.Admin | 이벤트 요청 거절: `approvalStatus`를 `rejected`로 설정하고, 이벤트를 비공개로 만들며, 요청자에게 알림. 본문: `{ reason? }`(선택 사항이며, 처음 500자가 알림에 추가됨). 이벤트가 없으면 `404` |
| POST | `/:id/requester` | JWT | Content.Edit or Calendars.Admin | 요청을 다른 교인에게 다시 배정. 본문: `{ personId }`. 이벤트의 모든 예약에 `requestedBy`를 설정하고, 이벤트 자체가 요청이면(`approvalStatus`가 있으면) 이벤트에도 설정함. `{ event, bookings }`를 반환. 이벤트가 없으면 `404`. `personId`가 없거나 교회의 교인이 아니면 `400` |
| DELETE | `/:id` | JWT | Content.Edit, Calendars.Admin, or group leader | 이벤트와 그 예약 삭제. 이벤트 그룹의 리더는 삭제할 수 있으며, 요청자는 본인이 보낸 대기 중인 요청을 철회할 수 있음 |

이벤트 레코드에는 `photoUrl`(공개 이벤트 페이지와 다가오는 이벤트 타일에 표시되는 16:9 이벤트 사진), `tags`(쉼표로 구분되며 웹사이트 캘린더 요소의 태그 필터에 사용), `notesViewRole` / `notesPostRole`(`null`이면 `staff`, 또는 `leaders`, `members`)이 포함됩니다. 이 값들은 이벤트의 `eventNote` 대화 접근을 제어합니다. [그룹 및 이벤트 메모 접근 제어](./messaging.md#group-and-event-notes-access-control)를 참고하세요. 공개 큐레이션 이벤트 응답에도 각 이벤트의 `photoUrl`과 `tags`가 포함됩니다.

이벤트 요청(`POST /request`)은 `approvalStatus`가 `pending`이고 `requestedBy` 교인이 있는 이벤트입니다. 누군가 Content.Edit 또는 Calendars.Admin으로 승인하거나 거절하기 전까지 `GET /pending`에 남아 있습니다. 이벤트를 승인하거나 거절해도 장소와 자원 예약은 바뀌지 않으며, 예약은 자체 상태를 가집니다. [이벤트 예약](#event-bookings)을 참고하세요.

## 이벤트 RSVP {#event-rsvps}

기본 경로: `/content/events`

RSVP는 그룹 이벤트에 속하며, 발생 회차마다 저장됩니다. 즉 각 `occurrenceStart`마다 사람당 하나의 응답(`yes`, `no`, `maybe`)이 있습니다. 아래의 "그룹 구성원"은 이벤트 그룹의 구성원을 뜻합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/rsvps/group/:groupId?from=&to=` | JWT | Group member | 날짜 범위 안의 그룹 이벤트에 대한 RSVP 수(기본값: 지금부터 90일 뒤까지). 응답이 있는 발생 회차마다 하나씩 `{ eventId, occurrenceStart, yes, no, maybe, mine }`을 반환하며, `mine`은 호출자 본인의 응답 또는 `null` |
| GET | `/:eventId/rsvps?occurrenceStart=` | JWT | Groups.Edit or group leader | 발생 회차 하나의 응답을 `[{ id, personId, response, occurrenceStart }]`로 나열. `occurrenceStart`가 없으면 `400`. 이벤트가 없으면 `404` |
| POST | `/:eventId/rsvp` | JWT | Group member | 발생 회차 하나에 대한 호출자 본인의 응답 설정. 본문: `{ occurrenceStart, response }`. 다시 저장하면 이전 응답을 바꿈. 이벤트에 `rsvpDisabled`가 설정되어 있거나, `occurrenceStart`가 없거나, `response`가 `yes`, `no`, `maybe`가 아니면 `400`. 이벤트가 없으면 `404` |
| DELETE | `/:eventId/rsvp?occurrenceStart=` | JWT | Group member | 발생 회차 하나에 대한 호출자 본인의 응답 삭제. `occurrenceStart`가 없으면 `400`. 이벤트가 없으면 `404` |

## 이벤트 예외 {#event-exceptions}

기본 경로: `/content/eventExceptions`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:id` | JWT | — | ID로 이벤트 예외 가져오기 |
| POST | `/` | JWT | Content.Edit, Calendars.Admin, or group leader | 이벤트 예외 생성 또는 업데이트(일괄). 리더는 자신이 이끄는 그룹의 이벤트에 대해서만 예외를 추가할 수 있음 |
| DELETE | `/:id` | JWT | Content.Edit, Calendars.Admin, or group leader | 이벤트 예외 삭제 |

## 이벤트 예약 {#event-bookings}

기본 경로: `/content/eventBookings`

예약은 이벤트를 위해 장소 하나나 자원의 수량을 확보하며, `status`는 `pending`, `approved`, `rejected` 중 하나입니다. 예약은 [이벤트](#events) 아래의 이벤트 요청 라우트를 아래의 [장소](#rooms), [자원](#resources), [캘린더 차단](#calendar-blockouts), [이벤트 템플릿](#event-templates) 섹션과 연결합니다. 새 예약은 장소나 자원에 `approvalGroupId`가 없거나 예약한 사람이 그 그룹에 속해 있으면 바로 승인됩니다. 그 밖의 경우에는 승인 그룹의 구성원이나 Content.Edit 또는 Calendars.Admin이 있는 사람이 승인하거나 거절할 때까지 `pending`으로 남습니다. 예약 스케줄 작업은 새 대기 예약을 승인 그룹 구성원에게 요약 이메일로 보냅니다. 차단은 장소, 자원, 또는 시설 전체를 쓸 수 없는 시간을 표시하며, 충돌 검사(`POST /content/events/conflicts`)는 겹치는 예약과 함께 이를 보고합니다. 템플릿은 새 이벤트를 위해 저장된 설정 값(제목, 설명, 기간, 공개 범위, 장소와 자원)이며, API는 이를 저장만 합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/event/:eventId` | JWT | — | 이벤트의 예약을 나열하며, 각 예약에는 `roomName` 또는 `resourceName`이 포함됨 |
| GET | `/calendar?startTime=&endTime=&roomId=&resourceId=` | JWT | — | 거절되지 않은 예약을 가용성 캘린더용으로 나열. 각 행에는 `eventTitle`, `eventStart`, `eventEnd`, `eventRecurrenceRule`, `roomName`, `resourceName`이 추가됨. 일회성 이벤트는 기간(기본값: 지금부터 1년 뒤까지)과 겹칠 때 반환되며, 반복 이벤트는 항상 반환되고 클라이언트가 펼침. `roomId`와 `resourceId`는 선택 사항인 필터 |
| GET | `/pending` | JWT | — | 승인 수신함: 대기 중인 예약을 가장 오래된 요청부터 나열하며, 이벤트, 장소, 자원 세부 정보와 `conflicts` 배열(`POST /content/events/conflicts`와 같은 형태)을 포함. Content.Edit나 Calendars.Admin이 있는 호출자는 대기 중인 모든 예약을 보고, 그 밖의 호출자는 자신이 속한 승인 그룹이 장소나 자원에 있는 예약만 봄 |
| GET | `/resolved` | JWT | — | 승인 기록: 승인되거나 거절된 예약을 가장 최근에 결정된 순서로 나열하며, `/pending`과 같은 예약으로 제한됨 |
| POST | `/` | JWT | Content.Edit, Calendars.Admin, or group leader | 예약 생성 또는 업데이트(일괄). 각 항목에는 `eventId`, `roomId` 또는 `resourceId`(둘 다 보내면 `400`), `quantity`(기본값 1), 그리고 선택 사항인 `setupMinutes` / `teardownMinutes`(각 발생 회차 전후의 여유 시간) 또는 `startTime` / `endTime`(이벤트 시간 대신 쓰는 절대 기간)이 있음. 리더는 자신이 이끄는 그룹의 이벤트에 대해서만 예약할 수 있음. 새 예약은 호출자를 `requestedBy`로 기록하며, 상태는 위의 승인 그룹 규칙으로 정해짐. 업데이트는 `quantity`, `status`, 설정과 정리 시간, `startTime` / `endTime`만 저장함. 예약의 이벤트, 장소, 자원은 만든 뒤 고정되며, `status`는 Content.Edit 또는 Calendars.Admin이 있는 호출자만 설정할 수 있음(리더의 경우 유지되거나, 수량, 설정과 정리 시간, `startTime` / `endTime`이 바뀌면 다시 계산되므로 승인된 예약이 `pending`으로 돌아갈 수 있음). `id`가 없으면 `404` |
| POST | `/:id/approve` | JWT | Content.Edit, Calendars.Admin, or approval group member | 예약 승인: `status`를 `approved`로 설정하고, `resolvedBy`와 `resolvedDate`를 기록하며, 요청자에게 알림. 선택 사항인 본문: `{ publish?, curatedCalendarId? }`. `publish: true`는 예약의 이벤트도 공개로 만들며 Content.Edit 또는 Calendars.Admin이 필요함. `curatedCalendarId`를 보내면 이벤트를 그 큐레이션 캘린더에도 추가하며, Content.Edit가 필요함(캘린더가 없으면 `400`). 예약이 없으면 `404` |
| POST | `/:id/reject` | JWT | Content.Edit, Calendars.Admin, or approval group member | 예약 거절: `status`를 `rejected`로 설정하고, `resolvedBy`와 `resolvedDate`를 기록하며, 요청자에게 알림. 본문: `{ reason? }`(선택 사항이며, 처음 500자가 알림에 추가됨). 예약이 없으면 `404` |
| DELETE | `/:id` | JWT | Content.Edit or own request | 예약 삭제. Content.Edit가 없는 호출자는 본인이 요청한 예약만 삭제할 수 있음. 예약이 없으면 `404` |

## 장소 {#rooms}

기본 경로: `/content/rooms`

이벤트가 예약할 수 있는 장소입니다. 필드: `name`, `description`, `capacity`, `categoryName`, `active`, `approvalGroupId`(장소의 예약을 승인하는 그룹. 비워 두면 예약에 승인이 필요 없음).

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:id` | JWT | — | ID로 장소 가져오기 |
| GET | `/` | JWT | — | 모든 장소를 이름순으로 나열 |
| POST | `/` | JWT | Content.Edit | 장소 생성 또는 업데이트(일괄) |
| DELETE | `/:id` | JWT | Content.Edit | 장소 삭제. 그 장소를 참조하는 예약과 차단은 그대로 남음 |

## 자원 {#resources}

기본 경로: `/content/resources`

이벤트가 수량으로 예약할 수 있는 항목입니다. 필드: `name`, `description`, `quantity`(교회가 보유한 수량. 겹치는 예약이 이보다 많이 필요하면 충돌 검사가 충돌을 보고함), `categoryName`, `active`, `approvalGroupId`(장소와 같은 의미).

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:id` | JWT | — | ID로 자원 가져오기 |
| GET | `/` | JWT | — | 모든 자원을 이름순으로 나열 |
| POST | `/` | JWT | Content.Edit | 자원 생성 또는 업데이트(일괄) |
| DELETE | `/:id` | JWT | Content.Edit | 자원 삭제. 그 자원을 참조하는 예약과 차단은 그대로 남음 |

## 캘린더 차단 {#calendar-blockouts}

기본 경로: `/content/calendarBlockouts`

차단은 시간 범위(`startTime`부터 `endTime`까지, 선택 사항인 `reason` 포함)를 장소 하나(`roomId`), 자원 하나(`resourceId`)에 대해 쓸 수 없는 시간으로 표시하며, 둘 다 설정되지 않으면 모든 장소와 자원에 적용됩니다. 차단은 예약 저장을 막지 않으며, 충돌 검사가 이를 보고합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:id` | JWT | — | ID로 차단 가져오기 |
| GET | `/` | JWT | — | 모든 차단을 시작 시각순으로 나열 |
| POST | `/` | JWT | Content.Edit | 차단 생성 또는 업데이트(일괄) |
| DELETE | `/:id` | JWT | Content.Edit | 차단 삭제 |

## 이벤트 템플릿 {#event-templates}

기본 경로: `/content/eventTemplates`

새 이벤트를 만들 때 쓰는 저장된 설정입니다. 필드: `name`, `title`, `description`, `durationMinutes`, `visibility`, `roomIds`, `resourcesJson`(둘 다 보낸 그대로 문자열로 저장됨).

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:id` | JWT | — | ID로 이벤트 템플릿 가져오기 |
| GET | `/` | JWT | — | 모든 이벤트 템플릿을 이름순으로 나열 |
| POST | `/` | JWT | Content.Edit | 이벤트 템플릿 생성 또는 업데이트(일괄) |
| DELETE | `/:id` | JWT | Content.Edit | 이벤트 템플릿 삭제 |

## 큐레이션 캘린더 {#curated-calendars}

기본 경로: `/content/curatedCalendars`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:id` | JWT | — | ID로 큐레이션 캘린더 가져오기 |
| GET | `/` | JWT | — | 모든 큐레이션 캘린더 목록 |
| POST | `/` | JWT | Content.Edit | 큐레이션 캘린더 생성 또는 업데이트(일괄) |
| DELETE | `/:id` | JWT | Content.Edit | 큐레이션 캘린더 삭제 |

## 큐레이션 이벤트 {#curated-events}

기본 경로: `/content/curatedEvents`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/calendar/:curatedCalendarId?withoutEvents` | JWT | — | 캘린더의 큐레이션 이벤트 가져오기(`?withoutEvents`를 설정하지 않으면 이벤트 세부 정보와 예외 날짜 포함) |
| GET | `/public/calendar/:churchId/:curatedCalendarId` | Public | — | 캘린더의 공개 큐레이션 이벤트 가져오기 |
| GET | `/:id` | JWT | — | ID로 큐레이션 이벤트 가져오기 |
| GET | `/` | JWT | — | 모든 큐레이션 이벤트 목록 |
| POST | `/` | JWT | Content.Edit | 큐레이션 이벤트 생성 또는 업데이트. `eventIds` 배열을 지원하여 특정 그룹 이벤트를 추가 |
| DELETE | `/:id` | JWT | Content.Edit | 큐레이션 이벤트 삭제 |
| DELETE | `/calendar/:curatedCalendarId/event/:eventId` | JWT | Content.Edit | 큐레이션 캘린더에서 특정 이벤트 제거 |
| DELETE | `/calendar/:curatedCalendarId/group/:groupId` | JWT | Content.Edit | 큐레이션 캘린더에서 그룹의 모든 이벤트 제거 |

## 등록 {#registrations}

기본 경로: `/content/registrations`

가격이 정해진 참가자 유형, 추가 선택 항목, 할인 코드, 결제, 대기자 명단이 있는 이벤트 등록입니다. [이벤트 등록](../../architecture/registrations.md)에서 데이터 모델과 전체 흐름을 설명합니다. 등록 섹션 전체에 적용되는 규칙은 다음과 같습니다.

- 등록의 `status`는 `pending`(결제 대기), `confirmed`, `waitlisted`, `cancelled` 중 하나입니다. `pending`과 `confirmed` 등록만 이벤트의 `capacity`, 참가자 유형이나 선택 항목의 `capacity`, 할인 코드의 `maxUses`에 포함됩니다.
- 가격은 요청의 유형 ID, 선택 항목 ID, 수량을 바탕으로 서버에서 계산합니다. `totalAmount`는 할인 후 가격이고, `amountPaid`는 결제에서 환불을 뺀 금액이며, 남은 잔액은 그 차이입니다.
- 등록 양식은 로그아웃된 상태에서 실행되므로, 공개 라우트는 `churchId`를 쿼리 문자열이나 본문으로 받습니다.
- 등록자(등록이 속한 교인)는 본인의 등록을 읽고, 수정하고, 결제하고, 취소할 수 있습니다. 그 밖의 사람은 읽으려면 Registrations.View, 바꾸려면 Registrations.Edit가 필요합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/event/:eventId` | JWT | Registrations.View or group leader | 이벤트의 모든 등록(모든 상태)을 오래된 순서로 나열하며, 각 항목에 `members`가 포함됨. 이벤트 그룹의 리더도 호출할 수 있음 |
| GET | `/event/:eventId/count?churchId=` | Public | — | `{ count }`를 반환: 이벤트의 `pending`과 `confirmed` 등록 수(등록 건수이며 참가자 수가 아님). `churchId`가 없으면 `400` |
| GET | `/event/:eventId/household` | JWT | — | `{ personIds }`를 반환: 호출자와, 취소되지 않은 등록에 등록자 또는 참가자로 이미 올라 있는 호출자 가구 구성원. 사용자에게 교인 기록이 없으면 비어 있음 |
| GET | `/person/:personId` | JWT | Registrations.View or own record | 교인이 (등록자로서) 한 등록을 최신순으로 나열하며, 각각 `event`와 `members`를 포함 |
| GET | `/:id` | JWT | Registrations.View or own registration | `members`, `selectionChoices`, `payments`, `event`를 포함한 등록을 가져옴. 등록이 없으면 빈 객체를 반환 |
| POST | `/register` | Public | — | 손님, 로그인한 구성원, 또는 다른 사람을 추가하는 직원으로서 등록을 제출. 본문: `{ churchId, eventId, guestInfo?: { firstName, lastName, email, phone? }, personId?, members: [{ firstName, lastName, registrationTypeId?, personId? }], selections?: [{ selectionId, quantity? }], couponCode?, formSubmissionId?, payLater?, captchaPass? }`이며, 청구할 금액이 있으면 결제 필드도 포함. `members`가 포함된 등록을 반환(등록 기록이 없는 호출자에게는 `personId`와 `householdId`가 빠짐). 규칙과 상태 코드는 [등록 절차](#registering)에 있음 |
| PUT | `/:id` | JWT | Registrations.Edit or own registration | 등록 수정. 본문: `{ notes?, formSubmissionId?, members?, selections? }`. `members`와 `selections`를 보내면 `POST /register`와 같은 검사로 저장된 것을 대체함(`400`: 잘못된 유형, 선택 항목, 수량. `409` `type-full` 또는 `selection-full`: 등록은 바뀌지 않음. `409` `already-registered`). 등록자는 본인 가구의 참가자만 연결할 수 있음. `totalAmount`는 다시 계산하며, 최소 인원(`minMembers`)을 여전히 충족하면 등록의 할인 코드를 유지함. 아무것도 청구하거나 환불하지 않으므로, 바뀐 총액은 잔액으로 나타남. 등록이 없으면 `404` |
| POST | `/:id/promote` | JWT | Registrations.Edit | 이벤트에 자리가 있으면 대기자 명단에서 등록을 올림. 잔액이 남아 있으면 `pending`, 그렇지 않으면 `confirmed`가 되며, 등록자에게 이메일이 발송됨. 자리가 없거나 등록이 대기자 명단에 없으면 `409`. 등록이 없으면 `404` |
| POST | `/:id/cancel` | JWT | Registrations.Edit or own registration | 등록 취소: `status`를 `cancelled`로, `cancelledDate`를 설정하고, `registration.cancelled` 웹훅을 보내며, 등록자에게 이메일을 보낸 뒤, 이벤트에 자리가 있으면 가장 오래된 대기자 등록을 올림. 결제는 유지되며 환불되지 않음. 등록자가 취소하는데 이벤트의 `allowSelfCancel`이 꺼져 있으면 `403`. 이미 취소되었으면 `400`. 등록이 없으면 `404` |
| POST | `/:id/restore` | JWT | Registrations.Edit | 취소된 등록을 `pending`(잔액이 남음) 또는 `confirmed`로 복원. 취소되지 않은 등록이면 `400`. 더 이상 들어갈 수 없으면 `code`와 함께 `409`: `already-registered`(등록에 있는 누군가가 다른 등록에도 있음. `personIds`가 그들을 나열함), `event-full`, `type-full`(`registrationTypeId`와 함께), `coupon-max-uses`. 등록이 없으면 `404` |
| DELETE | `/:id` | JWT | Registrations.Edit | 참가자와 선택 항목을 포함해 등록을 영구 삭제한 뒤, 이벤트에 자리가 있으면 가장 오래된 대기자 등록을 올림. 기록된 결제나 환불이 하나라도 있으면 `code: "registration-has-payments"`와 함께 `409`를 반환하며, 대신 취소하라는 뜻 |

### 등록 절차 {#registering}

`POST /register`는 다음 규칙을 적용합니다. 달리 명시하지 않는 한, 실패하면 아무것도 저장하지 않습니다.

- **이벤트.** 이벤트가 없으면 `404`. 등록이 사용 설정되어 있지 않거나, 아직 열리지 않았거나(`registrationOpenDate`), 이미 닫혔으면(`registrationCloseDate`) `400`.
- **Guests.** 로그인하지 않았거나 다른 교회에 로그인한 호출자는 아래 규칙에서 손님으로 취급됩니다.
- **요청 빈도 제한.** 손님은 한 IP 주소에서 시간당 등록 30건을 넘기거나, 손님 이메일 하나에서 시간당 5건을 넘기면 `429`를 받습니다. 실패한 청구도 제한됩니다. 시간당 15건을 넘기면 `429`이며, 로그인한 회원은 로그인별로, 손님은 IP 주소별로 집계됩니다.
- **등록자.** `guestInfo`가 있으면 등록자는 그 이메일을 가진 교회의 교인이거나, 교인 상태 `Guest`로 만든 새 교인. `guestInfo`가 없으면 로그인한 구성원이 본인의 `personId`를 보내 본인을 등록함. 그 교회에서 Registrations.Edit가 있는 호출자가 다른 사람의 `personId`를 보내면 그 교인을 직원 추가로 등록하며(교인이 없으면 `404`), 그 등록에는 절대 청구하지 않음. 등록자가 이미 같은 이벤트에 취소되지 않은 등록을 가지고 있으면 `409`.
- **참가자와 선택 항목.** 이 이벤트의 활성 참가자 유형이나 선택 항목이 아니면 `400`. 수량이 1 이상의 정수가 아니어도 `400`. 이벤트에 가격이 정해진 참가자 유형이 있을 때 참가자가 없는 요청이나 유형이 없는 참가자가 있는 요청도 `400`. 참가자의 `personId`는 등록자 가구의 교인에 대해서만 유지됨. 직원 추가는 제한되지 않으며, `guestInfo`가 있는 손님 제출에서 교인 기록이 없는 호출자는 누구도 연결할 수 없음. `guestInfo`를 보내지 않았다면, 등록자나 연결된 참가자가 이미 취소되지 않은 다른 등록에 있으면 `status: "already-registered"`와 `personIds`를 담아 `409`를 반환.
- **가격.** 총액은 각 참가자의 유형 `price`에 각 선택 항목의 `price`에 수량을 곱한 값을 더한 것. `couponCode`는 여기서 다시 검증하며 할인을 적용함. 잘못된 코드는 `reason`과 함께 `400`을 반환(목록은 [등록 쿠폰](#registration-coupons) 참고).
- **정원.** 이벤트가 가득 차면 이벤트에 `waitlistEnabled`가 있을 때 등록은 `waitlisted`로 저장됨(결제를 받지 않으며, 응답에 `status: "waitlisted"`가 포함됨). 그렇지 않으면 `status: "full"`과 함께 `409`를 반환. 참가자 유형이 가득 차면 `status: "type-full"`과 `registrationTypeId`, 선택 항목이 가득 차면 `status: "selection-full"`과 `selectionId`와 함께 `409`를 반환.
- **결제.** 총액이 0이면 바로 `confirmed`가 됩니다. 그 밖의 등록은 `pending`으로 시작하며 같은 호출에서 청구됩니다. 다만 직원이 추가했거나, 교회에 결제 게이트웨이가 없거나, 이벤트가 `allowPayLater`를 허용하면서 `payLater: true`를 보낸 경우에는 청구하지 않습니다(이벤트가 허용하지 않으면 `400`). 청구액은 지금 내야 하는 금액으로, 선금(`depositAmount`)이 있는 참가자 유형은 그 선금, 그 밖의 모든 항목은 전액이며, 할인된 총액을 넘지 않습니다. 결제 필드는 `provider` 또는 `gatewayId`(둘 중 하나 필수), `type`(기본값 `card`), `token` 또는 `id`, `customerId`, `paymentMethodId`, `currency`입니다. 청구가 성공하면 결제로 기록하고 등록을 확정하며, 남은 금액은 잔액으로 둡니다. 청구가 실패하면 `400`을 반환합니다. 캡차 적용이 켜져 있을 때 손님은 `POST /giving/donate/captcha-verify`에서 받은 `captchaPass`도 보내야 하며, 그렇지 않으면 `403`을 반환합니다.
- **이후.** 저장된 등록은 `registration.created` 웹훅을 보내고 등록자에게 확인 이메일을 보냄. 대기자 명단 등록은 이메일은 받지만 웹훅은 받지 않음. 게이트웨이가 추가 고객 인증을 요구하면, 호출은 아직 `pending`인 등록을 `payment` 객체와 함께 반환하며, 결제를 기록하거나 웹훅이나 이메일을 보내지 않음.

## 등록 결제 {#registration-payments}

기본 경로: `/content/registrations`

등록에서 일어나는 모든 금전 이동은 `kind`를 가진 결제 원장의 한 행입니다. `kind`는 `charge`(교회의 결제 게이트웨이를 통한 온라인 결제), `payment`(직원이 기록), `refund` 중 하나입니다. 청구와 결제는 `amountPaid`를 올리고, 환불은 낮추며 등록의 `status`는 절대 바꾸지 않습니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/payments/:registrationId` | JWT | Registrations.View or own registration | 등록의 원장 행을 오래된 순서로 나열: `{ id, registrationId, kind, method, amount, currency, provider, transactionId, status, personId, createdDate }`. 등록이 없으면 `404` |
| POST | `/:id/pay` | JWT | Registrations.Edit or own registration | 교회의 결제 게이트웨이로 남은 잔액 전체를 청구. 본문: `POST /register`의 결제 필드(`provider` 또는 `gatewayId`, `type`, `token` 또는 `id`, `customerId`, `paymentMethodId`, `currency`). `charge` 행을 기록하고, 전액이 결제되면 `pending` 등록을 확정하며, 등록을 반환. 한 시간에 실패한 청구가 15건을 넘으면 `429`(`POST /register`와 공유하며, Registrations.Edit가 있는 호출자는 제외). 게이트웨이가 추가 고객 인증을 요구하면 등록을 `payment` 객체와 함께 반환하고 아무것도 기록하지 않음. `waitlisted` 상태이면 `409`. 잔액이 없거나 청구가 실패하면 `400`. 등록이 없으면 `404` |
| POST | `/:id/payments` | JWT | Registrations.Edit | 오프라인 결제 기록. 본문: `{ amount, method, checkNumber? }`. `method`는 `cash`, `check`, `other` 중 하나(`checkNumber`는 수표에만 유지됨). `amount`가 0보다 크고, 소수점 둘째 자리까지이며, 남은 잔액 이하가 아니면 `400`. 전액이 결제되면 `pending` 등록을 확정. 취소되었거나 대기자 명단에 있는 등록이면 `409`. 같은 결제를 60초 안에 다시 입력하거나, 저장 중 등록이 바뀌었으면 `409`. `{ registration, payments }`를 반환 |
| POST | `/:id/refunds` | JWT | Registrations.Edit | 오프라인 환불 기록. 게이트웨이를 호출하지 않음. 본문은 `/:id/payments`와 같음. `amount`가 올바르지 않거나 `amountPaid`보다 크면 `400`. 같은 환불을 60초 안에 다시 입력하거나, 저장 중 등록이 바뀌었으면 `409`. `{ registration, payments }`를 반환 |
| POST | `/payments/:paymentId/refund` | JWT | Registrations.Edit | 온라인 청구를 전액 또는 일부 환불하며 결제 게이트웨이를 통함. 본문: `{ amount }`. 결제가 온라인 청구가 아니거나, `amount`가 이전 환불 후 그 청구에 남은 금액보다 크거나 등록의 `amountPaid`보다 크거나, 게이트웨이가 환불을 지원하지 않거나, 게이트웨이가 거절하면 `400`. 같은 등록에서 다른 환불이 진행 중이면 `409`. 결제가 없으면 `404`. `{ registration, payments }`를 반환 |
| POST | `/event/:eventId/balance-reminders` | JWT | Registrations.Edit | 이벤트의 `pending` 또는 `confirmed` 등록자 중 아직 잔액이 남았고 이메일 주소가 있는 사람 모두에게 이메일을 보냄. 총액, 결제 금액, 잔액과 결제 링크를 포함. `{ sent }`를 반환. 이벤트가 없으면 `404` |

## 등록 유형 {#registration-types}

기본 경로: `/content/registrations/types`

참가자 유형(예: Adult, Child)은 참가자 한 명당 가격을 정합니다. 필드: `eventId`, `name`, `description`, `price`, `depositAmount`(선택 사항. 등록 때 전체 가격 대신 참가자마다 청구), `capacity`, `minAgeYears`, `maxAgeYears`, `formId`, `sort`, `active`. 연령 제한은 클라이언트가 적용하도록 저장되며, API는 이를 강제하지 않습니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/event/:eventId?churchId=` | Public | — | 이벤트의 활성 참가자 유형을 `sort` 순서로 나열하며, 각각 `used`(`pending` 또는 `confirmed` 등록에서 그 유형의 참가자 수)와 `remainingCapacity`(유형에 `capacity`가 없으면 `null`)를 포함. `churchId`가 없으면 `400` |
| POST | `/` | JWT | Registrations.Edit | 참가자 유형 생성 또는 업데이트(일괄). `depositAmount`가 0 이하이거나 `price`보다 크면 `400` |
| DELETE | `/:id` | JWT | Registrations.Edit | 참가자 유형 삭제 |

## 등록 선택 항목 {#registration-selections}

기본 경로: `/content/registrations/selections`

선택 항목은 수량으로 고르는 가격이 정해진 추가 항목입니다. 필드: `eventId`, `name`, `description`, `price`, `capacity`(모든 등록에서 쓸 수 있는 총 수량), `maxQuantity`, `sort`, `active`. `maxQuantity`는 클라이언트가 적용하도록 저장되며, API는 이를 강제하지 않습니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/event/:eventId?churchId=` | Public | — | 이벤트의 활성 선택 항목을 `sort` 순서로 나열하며, 각각 `used`(`pending` 또는 `confirmed` 등록에서 선택한 총 수량)와 `remainingCapacity`(선택 항목에 `capacity`가 없으면 `null`)를 포함. `churchId`가 없으면 `400` |
| POST | `/` | JWT | Registrations.Edit | 선택 항목 생성 또는 업데이트(일괄) |
| DELETE | `/:id` | JWT | Registrations.Edit | 선택 항목 삭제 |

## 등록 쿠폰 {#registration-coupons}

기본 경로: `/content/registrations/coupons`

이벤트 하나를 위한 할인 코드입니다. 필드: `eventId`, `code`(대소문자를 구분하지 않고 일치), `discountType`(`percent` 또는 `amount`), `value`, `startDate`, `endDate`, `minMembers`(최소 참가자 수), `maxUses`, `active`. 백분율 할인은 총액에서 `value` 퍼센트를 빼고, 금액 할인은 `value`를 뺍니다. 총액은 절대 0 아래로 내려가지 않습니다. 코드는 다음 사유 중 하나로 거부됩니다: `not-found`, `inactive`, `not-started`, `expired`, `min-members`, `max-uses`.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/event/:eventId` | JWT | Registrations.Edit | 이벤트의 할인 코드를 나열하며, 각각 `uses`(그 코드를 사용한 `pending`과 `confirmed` 등록)를 포함 |
| POST | `/validate` | Public | — | 결제 전에 할인 코드를 확인. 본문: `{ churchId, eventId, code, memberCount? }`(`memberCount`의 기본값은 1). `{ valid: true, discountType, value }` 또는 `{ valid: false, reason }`을 반환. `churchId`가 없으면 `400`. 한 IP 주소에서 시간당 30번을 넘게 확인하면 `429` |
| POST | `/` | JWT | Registrations.Edit | 할인 코드 생성 또는 업데이트(일괄) |
| DELETE | `/:id` | JWT | Registrations.Edit | 할인 코드 삭제 |

## 파일 {#files}

기본 경로: `/content/files`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:contentType/:contentId` | JWT | — (People.View for person files) | 콘텐츠 유형과 콘텐츠 ID로 파일 가져오기. 콘텐츠 유형 `person`(교인 기록의 파일, `contentId`는 교인 ID)은 People.View가 필요(`401`) |
| GET | `/` | JWT | — | 교회 웹사이트의 모든 파일 목록 |
| GET | `/:id` | JWT | — (People.View for person files) | ID로 파일 가져오기. 교인 파일(콘텐츠 유형 `person`)은 People.View가 필요(`401`) |
| GET | `/download/:id` | Public | — | ID로 파일 내려받기. 응답은 보통 바이트가 저장된 위치로 가는 `302` 리디렉션이며, 연결된 Google Drive, Dropbox, OneDrive 계정의 파일은 제공자의 짧은 수명 링크이고 최대 30분 동안 재사용됨. 콘텐츠 유형이 `website` 또는 `arrangement`인 파일은 누구나 볼 수 있음. 그 밖의 파일은 파일 교회의 JWT가 필요(`401`). 교인 파일(콘텐츠 유형 `person`)은 `/download/:id/link`가 발급한 서명된 `exp`와 `sig` 쿼리 값이 필요(없거나, 잘못되었거나, 만료되면 `401`). 파일이 없으면 `404` |
| GET | `/download/:id/link` | JWT | — (People.View for person files) | 파일을 내려받을 URL `{ url }`을 가져오기. 대부분의 파일은 파일의 `contentPath`. 교인 파일은 5분 동안 유효한 서명된 `/download/:id` 링크이며, 호출자에게 People.View가 필요(`401`). 파일이 없으면 `404` |
| GET | `/sync/:teamId/:fileName` | JWT | Content.Edit or group member | 팀의 FreeShow 동기화 아카이브가 저장된 위치를 찾기. `teamId`는 그룹 ID이고 `fileName`은 `current.zip` 또는 `previous.zip`이어야 함(그 밖에는 `400`). 아카이브가 플랫폼의 콘텐츠 호스트에 일반 경로로 있으면 `{ external: false }`를, 교회의 연결된 Google Drive에 있으면 `{ external: true, url, md5, modified, size }`를 반환(첫 업로드 전까지는 `external`만 반환) |
| POST | `/` | JWT | Content.Edit* (People.Edit for person files) | 파일 업로드(base64). *`contentId`에 해당하는 그룹(콘텐츠 유형 `group`에만 해당)의 구성원이면 허용. base64 내용을 디코딩한 크기가 25MB를 넘을 수 없음(`400` `file_too_large`). 교인 파일(콘텐츠 유형 `person`)이 포함된 일괄 작업에는 대신 People.Edit가 필요하며, 그 안의 모든 파일은 교인 파일이어야 하고 `contentId`가 교인 ID이며 `fileName`이 있어야 함(`400` `invalid_file`). 각 파일은 항상 새 파일로 저장되며, 한 교인의 파일 합계는 최대 100MB(`400` `storage_quota_exceeded`) |
| POST | `/postUrl` | JWT | Content.Edit* (People.Edit for person files) | 사전 서명된 S3 업로드 URL 가져오기. *그룹 구성원도 허용. 콘텐츠 항목당 최대 100MB. 교인 파일(콘텐츠 유형 `person`)의 경우 호출자에게 People.Edit가 필요하며, `contentId`는 교인 ID여야 하고 `fileName`이 필수(`400` `invalid_file`). 한 교인의 파일 합계는 최대 100MB(`400` `storage_quota_exceeded`) |
| DELETE | `/:id` | JWT | Content.Edit* (People.Edit for person files) | 파일을 삭제하고 저장소에서도 제거. *그룹 구성원도 허용. 교인 파일(콘텐츠 유형 `person`)을 삭제하려면 대신 People.Edit가 필요. 파일이 없으면 `404` |

## 저장소 제공자 {#storage-providers}

기본 경로: `/content/storage`

교회는 `/content/files`를 통해 업로드하는 파일에 자체 저장소를 연결할 수 있습니다. 제공자는 `googledrive`, `dropbox`, `onedrive`, 또는 S3 호환 버킷(`s3`)입니다. 한 번에 하나의 제공자만 사용 설정할 수 있으며, 하나도 사용 설정되어 있지 않으면 파일은 플랫폼의 기본 저장소로 갑니다. 업로드와 다운로드 흐름은 [자체 저장소(BYOS)](../../architecture/byos-storage.md)를 참고하세요.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/providers` | JWT | Content.Edit or Settings.Edit | 교회의 저장소 제공자 기록을 `{ id, churchId, provider, enabled, settings, apiKey, apiSecret, connected }`로 나열. 비밀 값은 절대 반환하지 않음. 설정되어 있으면 `apiKey`와 `apiSecret`은 `********`로 보이며, `connected`는 OAuth 토큰이 저장되어 있는지 알려 줌 |
| GET | `/status` | JWT | — | 교회의 업로드가 지금 사용하는 저장소를 가져오기: `{ provider }`(`churchapps`가 플랫폼 기본값). 제공자가 할당량을 알려 주면 `usedBytes`와 `quotaBytes`를 추가하며, 할당량 조회가 실패하면 `error: "unavailable"` |
| POST | `/providers` | JWT | Content.Edit | 제공자 기록 생성 또는 업데이트(일괄). 필드: `provider`, `enabled`, `apiKey`, `apiSecret`, `settings`(JSON 문자열. `s3`의 경우 `endpoint`, `region`, `bucket`, `publicBase`를 담음). `id`가 없는 항목은 같은 `provider`에 대한 교회의 기존 기록을 업데이트함. `********`를 보내면 저장된 키나 비밀 값을 유지하며, OAuth 토큰은 이 라우트로 설정할 수 없음. 기록을 사용 설정하면 교회의 다른 기록은 사용 해제됨. `settings`가 올바른 JSON이 아니거나, `endpoint`가 `https` URL이 아니거나 차단된 호스트나 비공개 호스트를 가리키면 `400` |
| POST | `/exchange` | JWT | Content.Edit | OAuth 연결을 완료. 본문: `{ provider, code, codeVerifier, redirectUri }`이며, `provider`는 `googledrive`, `dropbox`, `onedrive` 중 하나. 인증 코드를 토큰으로 교환하고, 그 제공자의 교회 기록에 암호화해 저장하며, 그것을 사용 설정하고 다른 기록은 해제함. 마스킹된 기록을 반환. 알 수 없는 제공자나 교환 실패면 `400` |
| DELETE | `/providers/:id` | JWT | Content.Edit | 제공자 연결 해제. 아직 그 제공자에 저장된 파일이 있으면 기록은 남기되 사용 해제하여 다운로드와 삭제가 계속 동작하게 하며, 응답은 `{ disabled: true, fileCount }`. 그 밖의 경우에는 기록을 삭제 |

## 갤러리 {#gallery}

기본 경로: `/content/gallery`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/stock/:folder` | Public | — | 폴더의 스톡 사진 목록 |
| GET | `/:folder` | JWT | Content.Edit or group leader | 폴더의 갤러리 이미지 목록. 어떤 그룹의 리더든 Content.Edit 없이 호출할 수 있음 |
| POST | `/requestUpload` | JWT | Content.Edit or group leader | 갤러리 이미지용 사전 서명된 S3 업로드 URL 가져오기. 본문: `{ folder, fileName, contentType?, size? }`. 어떤 그룹의 리더든 Content.Edit 없이 호출할 수 있지만, `.jpg`, `.jpeg`, `.png`, `.webp`, `.gif` 파일이고 `contentType`을 보낸 경우 `image/jpeg`, `image/png`, `image/webp`, `image/gif` 중 하나일 때만 가능(그 밖에는 `400`). 이미지는 무작위로 만든 파일 이름으로 저장됨. API가 파일을 S3에 저장하지 않으면 빈 객체를 반환 |
| POST | `/upload` | JWT | Content.Edit or group leader | 요청 본문으로 갤러리 이미지를 업로드. 파일을 디스크에 보관하는 자체 호스팅 설치용. API가 파일을 S3에 저장하면 `400`을 반환하며 `/requestUpload`를 써야 함. 본문: `{ folder, fileName, contentType, fileContents }`이며, `fileContents`는 base64(최대 25MB, 넘으면 `400`). `{ key }`를 반환. 어떤 그룹의 리더든 Content.Edit 없이 업로드할 수 있지만, `.jpg`, `.jpeg`, `.png`, `.webp`, `.gif` 이미지만 가능(그 밖에는 `400`). 이미지는 무작위로 만든 파일 이름으로 저장됨 |
| DELETE | `/:folder/:image` | JWT | Content.Edit | 갤러리 이미지 삭제 |

## 성경 {#bibles}

기본 경로: `/content/bibles`

모든 성경 엔드포인트는 공개입니다(인증 필요 없음). 데이터는 외부 소스에서 가져와 로컬에 캐시합니다. api.bible 요청은 15초 후 시간 초과되며, 시간 초과가 되면 **504**를 반환합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | Public | — | 모든 성경 번역 목록(캐시가 비어 있으면 소스에서 가져옴) |
| GET | `/stats?startDate=&endDate=` | Public | — | 날짜 범위의 성경 조회 통계 |
| GET | `/availableTranslations/:source` | Public | — | 소스(예: api.bible)에서 사용할 수 있는 번역 목록 |
| GET | `/updateTranslations` | Public | — | 모든 소스의 번역을 동기화 |
| GET | `/updateTranslations/:source` | Public | — | 특정 소스의 번역을 동기화 |
| GET | `/updateCopyrights` | Public | — | 저작권 정보가 없는 번역의 저작권 정보를 업데이트 |
| GET | `/:translationKey/updateCopyright` | Public | — | 특정 번역의 저작권을 업데이트 |
| GET | `/:translationKey/search?query=&limit=` | Public | — | 번역본에서 구절 검색 |
| GET | `/:translationKey/books` | Public | — | 번역본의 책 목록(로컬에 캐시) |
| GET | `/:translationKey/:bookKey/chapters` | Public | — | 책의 장 목록(로컬에 캐시) |
| GET | `/:translationKey/chapters/:chapterKey/verses` | Public | — | 장의 절 목록(로컬에 캐시) |
| GET | `/:translationKey/verses/:startVerseKey-:endVerseKey` | Public | — | 범위의 구절 본문. 조회를 기록함. 일부 번역은 라이선스 때문에 캐시를 우회 |

### 예제: 구절 본문 가져오기

```
GET /content/bibles/de4e12af7f28f599-02/verses/GEN.1.1-GEN.1.3
```

```json
[
  { "verseKey": "GEN.1.1", "content": "In the beginning God created the heavens and the earth.", "bookKey": "GEN", "chapterNumber": 1, "verseNumber": 1 },
  { "verseKey": "GEN.1.2", "content": "Now the earth was formless and empty...", "bookKey": "GEN", "chapterNumber": 1, "verseNumber": 2 },
  { "verseKey": "GEN.1.3", "content": "And God said, \"Let there be light,\" and there was light.", "bookKey": "GEN", "chapterNumber": 1, "verseNumber": 3 }
]
```

## 찬양곡 {#songs}

기본 경로: `/content/songs`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/search?q=` | JWT | — | 검색어로 찬양곡 검색 |
| GET | `/categories` | JWT | — | 교회의 찬양곡 카테고리 이름을 많이 쓰는 순으로 나열 |
| GET | `/:id` | JWT | — | ID로 찬양곡 가져오기 |
| GET | `/` | JWT | Content.Edit | 모든 찬양곡 목록 |
| POST | `/` | JWT | Content.Edit | 찬양곡 생성 또는 업데이트(일괄). `categoryName`은 앞뒤 공백이 제거되고 50자로 잘리며, 빈 값이면 카테고리가 지워짐 |
| POST | `/import` | JWT | — | FreeShow에서 찬양곡 가져오기(일괄) |
| DELETE | `/:id` | JWT | Content.Edit | 찬양곡 삭제 |

## 찬양곡 상세 정보 {#song-details}

기본 경로: `/content/songDetails`

찬양곡 상세 정보는 전역입니다(교회 범위가 아님). 교회들이 공유하는 표준 찬양곡 메타데이터를 나타냅니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:id` | JWT | — | ID로 찬양곡 상세 정보 가져오기(전역) |
| GET | `/` | JWT | — | 교회의 찬양곡 상세 정보 목록. `?limit=&offset=&search=&category=`(그중 하나라도) 를 붙이면 `{ songDetails, count }`를 반환하며, 각 행에 `songId`와 `categoryName`이 포함된 한 페이지의 행이 담김. `category`는 그 카테고리의 찬양곡만 남김 |
| POST | `/create` | JWT | — | PraiseCharts ID로 찬양곡 상세 정보 만들기(이미 만들어져 있으면 기존 것을 반환). PraiseCharts와 MusicBrainz에서 메타데이터를 자동으로 가져옴 |
| POST | `/` | JWT | — | 찬양곡 상세 정보 생성 또는 업데이트(일괄) |

## 찬양곡 상세 링크 {#song-detail-links}

기본 경로: `/content/songDetailLinks`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:id` | JWT | — | ID로 찬양곡 상세 링크 가져오기 |
| GET | `/songDetail/:songDetailId` | JWT | — | 찬양곡 상세 정보의 모든 링크 가져오기 |
| GET | `/church/:service` | JWT | Content.Edit | 교회 라이브러리의 모든 찬양곡에 대해 한 서비스(링크의 `service` 값, 예: `CCLI` 또는 `Spotify`)의 링크를 나열 |
| POST | `/` | JWT | Content.Edit | 찬양곡 상세 링크 생성 또는 업데이트(일괄). 연결되어 있으면 MusicBrainz 데이터를 자동으로 가져옴. `MusicBrainz` 링크의 `serviceKey`가 녹음 ID(UUID)가 아니면 `400`. 찬양곡 상세 정보는 교회 간에 공유되므로, Server.Admin이 없는 호출자의 경우 기존 링크는 그 찬양곡 상세 정보를 다른 교회의 찬양곡이 쓰지 않을 때만 바꿀 수 있음(그 밖에는 `403`이며, `id`를 알 수 없거나 `songDetailId`가 저장된 링크와 일치하지 않을 때도 `403`). API가 아는 서비스(예: `CCLI`, `Spotify`, `YouTube`)에 대해 `url`은 서버가 `service`와 `serviceKey`로 다시 만듦. 그 밖의 서비스에 대한 링크나 `serviceKey`가 비어 있거나 공백을 포함하는 링크는, 다른 교회가 쓰지 않는 찬양곡 상세 정보에서만 받아들여짐(그 밖에는 `400`) |
| DELETE | `/:id` | JWT | Content.Edit | 찬양곡 상세 링크 삭제. Server.Admin이 없으면 링크가 없거나 그 찬양곡 상세 정보를 다른 교회의 찬양곡이 쓰고 있을 때 `403` |

## 편곡 {#arrangements}

기본 경로: `/content/arrangements`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:id` | JWT | — | ID로 편곡 가져오기 |
| GET | `/song/:songId` | JWT | Content.Edit | 찬양곡의 편곡 가져오기 |
| GET | `/songDetail/:songDetailId` | JWT | Content.Edit | 찬양곡 상세 정보의 편곡 가져오기 |
| GET | `/` | JWT | Content.Edit | 모든 편곡 목록. 가사를 제외하려면 `?summary=1`을 추가하세요(찬양 페이지 내보내기에서 사용됩니다. 큰 라이브러리의 전체 목록은 6 MB 응답 제한을 넘을 수 있기 때문입니다) |
| POST | `/` | JWT | Content.Edit | 편곡 생성 또는 업데이트(일괄) |
| POST | `/freeShow/missing` | JWT | — | 교회에 없는 FreeShow ID 찾기. 본문: `{ freeShowIds: string[] }` |
| DELETE | `/:id` | JWT | Content.Edit | 편곡 삭제(키도 삭제. 남은 편곡이 없으면 찬양곡도 삭제) |

## 편곡 키 {#arrangement-keys}

기본 경로: `/content/arrangementKeys`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/presenter/:churchId/:id` | Public | — | 프레젠터 보기를 위해 전체 찬양곡 데이터가 포함된 편곡 키 가져오기 |
| GET | `/:id` | JWT | — | ID로 편곡 키 가져오기 |
| GET | `/arrangement/:arrangementId` | JWT | Content.Edit | 편곡의 키 가져오기 |
| GET | `/` | JWT | Content.Edit | 모든 편곡 키 목록 |
| POST | `/` | JWT | Content.Edit | 편곡 키 생성 또는 업데이트(일괄) |
| DELETE | `/:id` | JWT | Content.Edit | 편곡 키 삭제 |

## 설정 {#settings}

기본 경로: `/content/settings`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/my` | JWT | — | 현재 사용자의 설정 가져오기 |
| GET | `/` | JWT | Settings.Edit | 교회의 모든 설정 가져오기 |
| GET | `/public/:churchId` | Public | — | 교회의 공개 설정 가져오기(키-값 쌍으로 반환) |
| GET | `/imports?type=&playlistId=&channelId=` | JWT | Settings.Edit | 교회의 설교 자동 가져오기 설정을 나열. 각 `autoImportSermons` 설정은 `{ id, churchId, keyName, playlistId }`와 함께 채널을 `youtubeChannelId` 또는 `vimeoChannelId`로 담아 반환. `playlistId`와 `channelId`를 모두 주면 그 재생목록과 채널의 가져오기만 반환(없으면 빈 배열). 그때 `type`은 `channelId`가 `youtube` 채널인지 알려 주며, 아니면 Vimeo 채널로 취급 |
| POST | `/my` | JWT | — | 사용자 수준 설정 저장(base64 이미지 업로드 지원) |
| POST | `/` | JWT | Settings.Edit | 교회 수준 설정 저장(base64 이미지 업로드 지원). `blogFooterHtml` 설정이 포함된 일괄 작업에는 Content.Edit도 필요(`401`) |
| DELETE | `/my/:id` | JWT | — | 사용자 설정 삭제 |

## 미리보기 {#preview}

기본 경로: `/content/preview`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/data/:key` | Public | — | 서브도메인 키로 교회의 스트리밍 미리보기 데이터(탭, 링크, 서비스, 설교) 가져오기 |

## 갤러리(스톡 사진) {#gallery-stock-photos}

기본 경로: `/content/stock`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| POST | `/search` | Public | — | Pexels 스톡 사진 검색. 본문: `{ term: "church" }` |

## PraiseCharts {#praisecharts}

기본 경로: `/content/praiseCharts`

예배 찬양곡 찾기와 악보 다운로드를 위한 PraiseCharts 연동입니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/raw/:id` | JWT | — | 찬양곡의 PraiseCharts 원본 데이터 가져오기. PraiseCharts에 일치하는 항목이 없으면 `{}`를 반환 |
| GET | `/hasAccount` | JWT | — | 사용자가 PraiseCharts 계정을 연결했는지 확인 |
| GET | `/search?q=` | JWT | — | PraiseCharts 카탈로그 검색 |
| GET | `/products/:id?keys=` | JWT | — | 찬양곡의 제품 가져오기(인증되어 있으면 라이브러리에서, 아니면 카탈로그에서). 일치하는 항목이 없으면 `[]`를 반환 |
| GET | `/arrangement/raw/:id?keys=` | JWT | — | 라이브러리에서 편곡 원본 데이터 가져오기 |
| GET | `/download?skus=&keys=&file_name=` | JWT | — | PraiseCharts에서 파일(PDF 또는 ZIP) 내려받기. `{ redirectUrl }`을 반환 |
| GET | `/authUrl?returnUrl=` | Public | — | PraiseCharts용 OAuth 인가 URL 가져오기 |
| GET | `/access?verifier=&token=&secret=` | JWT | — | OAuth 검증기를 액세스 토큰으로 교환하고 사용자 설정에 저장 |
| GET | `/library` | JWT | — | 사용자의 PraiseCharts 라이브러리 둘러보기 |

## 지원 {#support}

기본 경로: `/content/support`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| POST | `/createAudio` | Public | — | AWS Polly를 사용해 SSML을 MP3 오디오로 변환. 본문: `{ ssml: "<speak>...</speak>" }` |

## 관련 페이지

- [웹사이트 빌더 아키텍처](../../architecture/website-builder.md) -- 페이지, 섹션, 요소, 게시물, 리디렉션이 여러 앱에서 어떻게 연결되는지
- [이벤트 등록](../../architecture/registrations.md) -- 등록 엔드포인트 뒤의 데이터 모델, 가격, 정원, 결제, 환불, 대기자 명단 흐름
- [자체 저장소(BYOS)](../../architecture/byos-storage.md) -- `/content/storage` 뒤의 저장소 제공자와 파일 업로드 및 다운로드 흐름
- [Membership 엔드포인트](./membership.md) -- 교인, 교회, 그룹, 역할, 권한
- [출석 엔드포인트](./attendance.md) -- 예배 및 방문 추적
- [인증 및 권한](./authentication.md) -- 로그인 흐름, JWT, 권한 모델
- [모듈 구조](../module-structure.md) -- 코드 구성 패턴
