---
title: "Lessons API 엔드포인트"
description: "Lessons.church를 뒷받침하는 Lessons API의 엔드포인트 참조: 프로그램, 스터디, 레슨, 장소 피드, 재생 목록, 파일, 교실, 일정."
---

# Lessons API 엔드포인트

<div class="article-intro">

Lessons API(LessonsApi)는 [Lessons.church](https://lessons.church)의 백엔드입니다. 커리큘럼 라이브러리(프로그램, 스터디, 레슨과 그 장소), 거기에 첨부된 파일과 동영상, 그리고 각 교회의 교실과 일정을 보관합니다. 메인 ChurchApps API와는 별도의 서비스이며, 자체 기본 URL과 자체 데이터베이스를 가지고, 경로에 모듈 접두사가 없습니다(`/lessons/programs`가 아니라 `/programs`).

</div>

## 기본 URL

| 환경 | URL |
|-------------|-----|
| 로컬 개발 | `http://localhost:8090` |
| 프로덕션 | `https://api.lessons.church` |

이 페이지의 경로는 기본 URL 뒤에 그대로 붙습니다. 예를 들어 `https://api.lessons.church/programs/public`입니다. 이 서비스에는 호스팅된 데모나 스테이징 인스턴스가 없습니다.

메인 API는 이 경로들을 제공하지 않습니다. 유일한 연결 고리는 메인 API의 [MCP 서버](../mcp.md)입니다. `/lessons/`로 시작하는 `api_call`은 그 접두사를 뗀 채 이 서비스로 전달되며(`/lessons/programs/public`은 `/programs/public`에 도달함), 호출하는 사용자를 위해 서명된 15분짜리 JWT를 사용합니다.

## 인증과 권한

이 서비스는 메인 API가 발급하는 것과 같은 JWT를 받습니다. `Authorization: Bearer` 토큰을 공유 JWT 비밀 값으로 검증하며, 사용자, 교회, 그룹 ID, 권한을 토큰에서 직접 읽습니다. 자체 로그인 엔드포인트가 없으므로, 메인 API로 로그인한 뒤([인증 및 권한](./authentication.md) 참고) 그 토큰을 여기로 보내세요. API 키(`cak_...`)는 직접 받지 않으며, 이 경우에는 위의 MCP 연결을 사용하세요.

**Auth** 열의 의미는 다음과 같습니다.

- **Public** — 핸들러가 익명으로 실행됩니다. 토큰이 필요 없습니다.
- **JWT** — JWT를 베어러 토큰으로 보내세요. 핸들러는 토큰에서 호출자를 읽고, 작업 범위를 토큰의 교회로 한정합니다.

두 가지 권한이 검사됩니다. 둘 다 토큰의 권한 목록과 단순 문자열로 비교하며, 도메인 관리자 우회 경로는 없으므로 토큰에 그 권한이 직접 들어 있어야 합니다.

| 권한 | 저장 형식 (API / 콘텐츠 유형 / 작업) | 사용처 |
|------------|------------------------------------------|----------|
| `Lessons.Edit` | `LessonsApi` / `Lessons` / `Edit` | 커리큘럼 작성: 프로그램, 스터디, 레슨, 장소, 섹션, 역할, 액션, 번들, 리소스, 파일, 동영상, 추가 항목, 연간 계획, 제공자 |
| `Schedules.Edit` | `LessonsApi` / `Schedules` / `Edit` | 교회 자신의 교실, 일정, 맞춤 설정, 외부 제공자. 역할 편집기에서는 **Lessons** 그룹의 **Edit Schedules**로 표시됨 |

권한 검사에 실패하면 빈 객체와 함께 `401`을 반환합니다. 이 서비스는 `403`을 사용하지 않습니다.

## 요청 규칙

- **Content-Type:** 요청과 응답 본문은 `application/json`
- **교회 범위:** 인증된 경로는 교회를 토큰에서 가져옵니다. 교회가 필요한 `public` 경로는 경로에서 받습니다(`/classrooms/public/church/:churchId`)
- **배치 저장:** 리소스를 저장하는 모든 `POST`는 **배열**을 받습니다. `id`가 없는 항목은 만들어지며 11자 생성 ID를 받고, `id`가 있는 항목은 업데이트됩니다. 업데이트는 호출자의 교회에 속한 행에만 적용됩니다
- **이미지:** 프로그램, 스터디, 레슨, 추가 항목의 `image` 필드는 저장할 때 `data:image/...` URL을 받습니다. 서버가 이미지를 (`.png` 파일로) 저장하고 필드를 그 URL로 바꿉니다
- **오류:** 처리되지 않은 오류와 알 수 없는 경로는 `{ error: { message, status, timestamp, path } }`를 반환합니다. 필수 쿼리 매개변수(예: `ids`)를 읽는 핸들러가 그것을 찾지 못하면 이 형태로 `500`에 실패합니다

## 콘텐츠 계층

커리큘럼은 중첩 구조입니다. **제공자**(교회가 소유한 발행 기관)는 **프로그램**을 가지고, 프로그램은 **스터디**를, 스터디는 **레슨**을 가집니다. 레슨은 **장소**를 가지는데, 장소는 각자 콘텐츠를 가지는 레슨의 이름 붙은 변형입니다. 장소는 **섹션**으로 나뉘고, 섹션은 이름 붙은 **역할**로, 역할은 순서가 있는 **액션**으로 나뉩니다. 액션은 `actionType`(코드는 `Say`, `Do`, `Play`, `Download`, `Add-on`을 특별히 처리함)을 가지며, 리소스, 자산, 외부 동영상, 추가 항목을 가리킬 수 있습니다. 그래서 대부분의 경로는 상위 항목의 ID로 키가 지정됩니다. `/studies/program/:programId`, `/lessons/study/:studyId`, `/venues/lesson/:lessonId`, `/sections/venue/:venueId`, `/roles/section/:sectionId`, `/actions/role/:roleId`가 그렇습니다.

미디어도 같은 트리에 달려 있습니다. **번들**은 프로그램, 스터디, 레슨 같은 콘텐츠 항목에 첨부되며(`contentType`과 `contentId`), 하나의 다운로드 파일로 압축됩니다. 번들에는 **리소스**가 들어 있고, 리소스는 **변형**(플레이어용으로 생성된 `WEBM` 사본처럼, 리소스 전체의 대체 버전)과 **자산**(리소스 안의 순서가 있는 개별 파일)을 가지며, 각각 **파일** 기록을 가리킵니다. **외부 동영상**은 외부 동영상 제공자(코드는 Vimeo와 연동함)가 호스팅하는 동영상이며, **추가 항목**은 액션이 참조할 수 있는 공유 카탈로그 항목입니다.

소비 측에서는 교회가 **교실**을 가집니다. 각 교실은 장소를 가리키거나, 교회가 등록한 **외부 제공자**(제3자 카탈로그 URL)의 레슨을 가리키는 날짜가 있는 **일정**을 가집니다. **맞춤 설정**을 이용하면 교회는 발행자의 콘텐츠를 건드리지 않고 장소의 섹션, 역할, 액션을 숨기거나 순서를 바꿀 수 있습니다. **연간 계획**은 발행자가 만든 주 단위 순서 목록이며, 각 주는 레슨을 가리킵니다.

## '공개(public)'의 의미

경로에 `public`이 들어 있는 경로는 익명으로 실행되며 교회 필터를 건너뜁니다. 게시 플래그로도 걸러지는지는 수준에 따라 다릅니다.

- **프로그램, 스터디, 레슨, 연간 계획**에는 `live` 플래그가 있으며, 이들의 `public` 경로는 `live`가 참인 행만 반환합니다(예외는 `GET /lessons/public/tree`에 적혀 있습니다). 전체 프로그램 목록에서 시작하는 경로(프로그램 목록 자체, 라이브러리와 카탈로그 트리, 검색 내보내기)는 프로그램의 제공자도 `live`여야 합니다.
- **장소, 섹션, 역할, 액션, 추가 항목, 외부 동영상, 제공자, 교실, 일정, 맞춤 설정**은 게시 플래그로 걸러지지 않습니다. 이들의 `public` 경로는 ID나 상위 ID로 찾은 행을 그대로 반환합니다. 피드와 재생 목록 경로는 예외로, 상위 레슨(피드라면 스터디도)이 `live`인지 확인하며, 각 행에 적혀 있습니다.

아래 섹션은 앱이 익명으로 읽는 경로(프로그램부터 액션까지, 그다음 추가 항목, 연간 계획, 제공자, 검색)로 시작하고, 이어서 저작 리소스(번들, 리소스, 파일, 동영상, 다운로드), 교회 쪽 리소스(교실, 일정, 맞춤 설정, 외부 제공자), 마지막으로 내부 및 유지 관리 경로를 다룹니다.

## 프로그램

기본 경로: `/programs`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/public` | Public | — | 제공자도 `live`인 프로그램을 `sort` 순으로 나열 |
| GET | `/public/:id` | Public | — | ID로 `live` 프로그램 가져오기 |
| GET | `/public/slug/:slug` | Public | — | 슬러그로 `live` 프로그램 가져오기. 그 슬러그를 가진 `live` 프로그램이 없으면 `{}`를 반환 |
| GET | `/public/tree` | Public | — | 플레이어를 위해 `live` 라이브러리 전체를 트리로: `{ treeLabels: ["Program", "Study", "Lesson", "Playlist"], playlists }`. 각 노드는 `{ id, name, description, image, children }`이며, 맨 아래 장소 노드는 children 대신 `apiUrl`(`/venues/playlistNew/:venueId`)을 가짐 |
| GET | `/` | JWT | Lessons.Edit | 교회의 프로그램을 `live` 여부와 관계없이 나열 |
| GET | `/:id` | JWT | — | ID로 교회의 프로그램 하나 가져오기 |
| GET | `/provider/:providerId` | JWT | Lessons.Edit | 제공자 하나의 교회 프로그램 나열 |
| POST | `/` | JWT | Lessons.Edit | 프로그램 생성 또는 업데이트(배치). 각 항목: `{ id?, name, slug, image, shortDescription, description, videoEmbedUrl, live, aboutSection, age, sort }`. 새 프로그램은 교회의 제공자에 자동으로 연결되며, 본문의 `providerId`는 무시됨. 새 이미지와 함께 보낸 기존 `id`가 교회의 것이 아니면 404 |
| DELETE | `/:id` | JWT | Lessons.Edit | 프로그램 삭제. 교회의 것이 아니면 404; 아직 스터디나 파일이 남아 있으면 `{ errors }`와 함께 400. `{ id }`를 반환 |

### 예시: 공개 프로그램 목록 가져오기

```
GET https://api.lessons.church/programs/public
```

```json
[
  {
    "id": "aBcD3fGh1jK",
    "churchId": "L8fupS4MSOo",
    "providerId": "CMCkovCA00e",
    "name": "Example Program",
    "slug": "example-program",
    "image": "https://content.example.org/programs/aBcD3fGh1jK.png?dt=1700000000000",
    "shortDescription": "A one-line summary",
    "description": "A longer description",
    "videoEmbedUrl": "",
    "live": true,
    "aboutSection": "",
    "age": "Elementary",
    "sort": 1
  }
]
```

## 스터디

기본 경로: `/studies`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/public` | Public | — | `live` 스터디 전부 나열 |
| GET | `/public/:id` | Public | — | ID로 `live` 스터디 가져오기 |
| GET | `/public/ids?ids=` | Public | — | 쉼표로 구분된 ID에 해당하는 `live` 스터디. `ids`는 필수 |
| GET | `/public/program/:programId` | Public | — | 프로그램의 `live` 스터디를 `sort` 순으로. 각 행에는 `lessonCount`가 있으며, 이는 스터디의 모든 레슨(`live` 여부와 관계없이)을 셈 |
| GET | `/public/programs?ids=` | Public | — | 쉼표로 구분된 프로그램 ID에 해당하는 `live` 스터디를 `sort` 순으로. `ids`가 없으면 `[]`를 반환 |
| GET | `/public/slug/:programId/:slug` | Public | — | 프로그램 ID와 슬러그로 `live` 스터디 가져오기. 일치하는 것이 없으면 `{}`를 반환 |
| GET | `/` | JWT | Lessons.Edit | 교회의 스터디를 `sort` 순으로 나열 |
| GET | `/:id` | JWT | — | ID로 교회의 스터디 하나 가져오기 |
| GET | `/program/:programId` | JWT | Lessons.Edit | 프로그램에 속한 교회의 스터디를 `live` 여부와 관계없이 `sort` 순으로 |
| POST | `/` | JWT | Lessons.Edit | 스터디 생성 또는 업데이트(배치). 각 항목: `{ id?, programId, name, slug, image, shortDescription, description, videoEmbedUrl, sort, live }`. `programId`, 또는 새 이미지와 함께 보낸 기존 `id`가 교회의 것이 아니면 404. `programId`는 생성할 때만 저장되며, 업데이트로는 스터디를 옮기지 않음 |
| DELETE | `/:id` | JWT | Lessons.Edit | 스터디 삭제. 교회의 것이 아니면 404; 아직 레슨이나 파일이 남아 있으면 `{ errors }`와 함께 400. `{ id }`를 반환 |

## 스터디 카테고리

기본 경로: `/studyCategories`

카테고리 행은 프로그램의 스터디를 이름 붙은 제목 아래에 묶습니다. 각 행은 `{ id, programId, studyId, categoryName, sort }`입니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/public/program/:programId` | Public | — | 프로그램의 모든 카테고리 행을 `sort` 순으로. `live` 필터는 적용되지 않음 |
| GET | `/categoryNames/:programId` | JWT | Lessons.Edit | 프로그램에서 쓰이는 고유한 카테고리 이름을 정렬된 문자열 배열로 |
| GET | `/:programId?categoryName=` | JWT | Lessons.Edit | 프로그램의 한 카테고리에 속한 행을 `sort` 순으로 |
| POST | `/` | JWT | Lessons.Edit | 카테고리 행 생성 또는 업데이트(배치). 모든 `programId`와 `studyId`는 교회의 것이어야 하며, 그렇지 않으면 404. 저장 후 첫 번째 항목의 카테고리는 현재 순서대로 0부터 다시 번호가 매겨짐 |
| DELETE | `/:id` | JWT | Lessons.Edit | 카테고리 행 삭제. 존재하지 않거나 프로그램이 교회의 것이 아니면 404 |

## 레슨

기본 경로: `/lessons`

아래의 "확장된 레슨 데이터"는 `{ lesson, study, program, venues, bundles, resources, externalVideos, addOns }`를 뜻합니다. 각 장소는 `sections`를, 각 섹션은 `roles`를, 각 역할은 `actions`를 가지며, 번들과 추가 항목은 `file`을, 리소스는 파일이 달린 `variants`와 `assets`를 가집니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/public/tree?providerId=` | Public | — | 카탈로그를 중첩된 JSON으로: `{ programs: [{ id, name, description, image, studies: [{ ..., lessons: [{ ..., venues: [{ id, name, apiUrl }] }] }] }] }`. 레슨 이름은 `name: title`이며, 레슨은 `bottomLine`, `verse`, `parentQuestion`, `parentNote`도 가지고, 각 장소의 `apiUrl`은 그 `/venues/public/feed/:id`의 절대 URL. 스터디와 레슨은 `live`만 포함. `providerId`가 없으면 `live` 제공자의 `live` 프로그램만 반환하며, `providerId`가 있으면 그 제공자의 모든 프로그램을 반환하고 프로그램의 `live` 플래그는 확인하지 않음 |
| GET | `/public/actionTree?providerId=` | Public | — | 같은 트리를 액션까지 내려간 형태로: 프로그램, 스터디, 레슨, 장소, 섹션, 그다음 `{ id, name, actionType, roleName }` 형태의 `actions`(`name`은 액션 내용의 앞 50자). 액션이 없는 가지는 빠짐. `providerId`는 `/public/tree`에서와 같이 작동 |
| GET | `/public/:id` | Public | — | `live` 레슨의 확장된 레슨 데이터. 레슨이나 그 스터디가 `live`가 아니면 404 |
| GET | `/public/ids?ids=` | Public | — | 쉼표로 구분된 ID에 해당하는 `live` 레슨. `ids`는 필수 |
| GET | `/public/slug/:programSlug/:studySlug/:slug` | Public | — | 세 슬러그로 찾은 확장된 레슨 데이터. 프로그램, 스터디, 레슨이 없거나 `live`가 아니면 `{}`를 반환 |
| GET | `/public/slugAlt/:programSlug/:studySlug/:slug` | Public | — | 같은 조회를 하되, 모든 장소를 피드 형식(`/venues/public/feed/:id` 참고)으로 담은 `{ venues }`를 반환. 만료된 동영상 링크는 먼저 새로 고침됨. 일치하는 `live` 항목이 없으면 `{}`를 반환 |
| GET | `/public/studies?ids=` | Public | — | 쉼표로 구분된 스터디 ID에 해당하는 `live` 레슨을 `sort` 순으로. `ids`가 없으면 `[]`를 반환 |
| GET | `/public/study/:studyId` | Public | — | 스터디의 `live` 레슨을 `sort` 순으로 |
| GET | `/` | JWT | Lessons.Edit | 교회의 레슨을 `sort` 순으로 나열 |
| GET | `/:id` | JWT | — | ID로 교회의 레슨 하나 가져오기 |
| GET | `/study/:studyId` | JWT | Lessons.Edit | 스터디에 속한 교회의 레슨을 `live` 여부와 관계없이 `sort` 순으로 |
| POST | `/` | JWT | Lessons.Edit | 레슨 생성 또는 업데이트(배치). 각 항목: `{ id?, studyId, name, slug, title, sort, image, live, description, videoEmbedUrl, bottomLine, verse, parentQuestion, parentNote }`. `studyId`, 또는 새 이미지와 함께 보낸 기존 `id`가 교회의 것이 아니면 404 |
| DELETE | `/:id` | JWT | Lessons.Edit | 레슨 삭제. 교회의 것이 아니면 404; 아직 파일이 남아 있으면 `{ errors }`와 함께 400. `{ id }`를 반환 |

### 예시: 공개 카탈로그 불러오기

```
GET https://api.lessons.church/lessons/public/tree
```

```json
{
  "programs": [
    {
      "id": "aBcD3fGh1jK",
      "name": "Example Program",
      "description": "A one-line summary",
      "image": "https://content.example.org/programs/aBcD3fGh1jK.png",
      "studies": [
        {
          "id": "mNoP4qRs5tU",
          "name": "Example Study",
          "description": "",
          "image": "",
          "lessons": [
            {
              "id": "vWxY6zAb7cD",
              "name": "Week 1: Example Lesson",
              "description": "",
              "image": "",
              "bottomLine": "",
              "verse": "",
              "parentQuestion": "",
              "parentNote": "",
              "venues": [
                {
                  "id": "eFgH8iJk9lM",
                  "name": "Classroom",
                  "apiUrl": "https://api.lessons.church/venues/public/feed/eFgH8iJk9lM"
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

## 장소

기본 경로: `/venues`

장소는 플레이어가 사용하는 두 가지 형식을 담습니다. **피드**(`/public/feed/:id`)는 파일이 포함된 전체 수업 스크립트입니다. **재생 목록**(`/playlist/:venueId`, `/playlistNew/:venueId`)에는 화면에서 재생되는 것만, 즉 순서대로 된 `Play`와 `Add-on` 액션만 들어 있습니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/public/:id` | Public | — | `sections`를 포함한 장소, 각 섹션은 `roles`를, 각 역할은 `actions`를 포함. 장소가 없으면 404. 레슨의 `live` 플래그는 확인하지 않음 |
| GET | `/public/lesson/:lessonId` | Public | — | 레슨의 모든 장소를 `sort` 순으로, 같은 방식으로 중첩하여. 레슨의 `live` 플래그는 확인하지 않음 |
| GET | `/public/feed/:id` | Public | — | 장소 피드: `{ id, name, lessonId, lessonName, lessonDescription, lessonImage, bottomLine, verse, parentQuestion, parentNote, studyName, studySlug, programName, programSlug, programAbout, downloads, sections }`. 각 섹션은 `{ id, name, sort, materials, actions }`이고 각 액션은 `{ id, actionType, content, sort, roleId, role, files }`. 액션 유형은 소문자로 바뀌며, `Download` 액션은 섹션에서 빠지고, `Add-on` 액션은 `play`로 보고됨. 장소가 없거나 그 레슨이나 스터디가 `live`가 아니면 404 |
| GET | `/public/actions/:id` | Public | — | 선택 도구용 요약: `{ venueName, sections: [{ id, name, actions: [{ id, name, actionType, roleName, seconds }] }] }`. `name`은 액션 내용의 앞 50자, `seconds`는 추정 길이이며, 액션이 없는 섹션은 빠짐. 장소가 없으면 404 |
| GET | `/public/planItems/:id` | Public | — | 예배 계획 항목으로 된 장소: `{ venueName, items }`이며, 하나의 `header` 항목의 `children`이 섹션마다 하나씩 있는 `lessonSection` 항목이고, 각각 추정 `seconds`를 가짐. 장소가 없으면 404 |
| GET | `/public/images?ids=` | Public | — | 쉼표로 구분된 장소 ID에 대한 `[{ venueId, lessonImage }]`. `ids`가 없으면 `[]`를 반환 |
| GET | `/playlist/:venueId?resolution=&mode=` | Public | — | 섹션별로 묶인 재생 목록: `{ messages: [{ name, files: [{ name, url, seconds, loopVideo, thumbnail }] }], lessonName, lessonTitle, lessonImage, lessonDescription, venueName }`. `resolution=1080`은 1080p 동영상 링크를 선택(그 밖에는 720p). `mode=web`은 동영상을 파일 링크 대신 `provider:videoId` 참조로 반환. 반복 재생 파일과 길이를 모르는 파일은 `seconds: 3600`을 받음. 장소가 없거나 그 레슨이 `live`가 아니면 404. 레슨의 재생 목록 다운로드를 IP 주소당 하루에 한 번 기록 |
| GET | `/playlistNew/:venueId?resolution=&mode=` | Public | — | 같은 내용을 슬라이드 형식으로: `{ id, name, prefetch, playOrder, messages: [{ name, thumbnail, slides }] }`이며, 재생 가능한 액션마다 메시지 하나. 매개변수, 404 규칙, 다운로드 기록은 `/playlist/:venueId`와 같음 |
| GET | `/` | JWT | Lessons.Edit | 교회의 장소를 `sort` 순으로 나열 |
| GET | `/:id` | JWT | — | ID로 교회의 장소 하나 가져오기 |
| GET | `/lesson/:lessonId` | JWT | Lessons.Edit | 레슨의 교회 장소를 `sort` 순으로 |
| GET | `/names/classroom/:classroomId` | JWT | — | 교회의 교실 하나에 일정이 잡힌 레슨들의 고유한 장소 이름을 정렬된 문자열 배열로 |
| GET | `/timeline?venueIds=` | JWT | — | 쉼표로 구분된 장소 ID에 대한 타임라인 카드: `[{ postType: "venue", postId, studyName, name, description, image, slug }]`이며, `slug`는 레슨의 `/program/study/lesson` 경로. 호출자의 교회로 한정되지 않음. `venueIds`가 없으면 `[]`를 반환 |
| POST | `/` | JWT | Lessons.Edit | 장소 생성 또는 업데이트(배치). 각 항목: `{ id?, lessonId, name, sort }`. `lessonId`가 교회의 것이 아니면 404 |
| DELETE | `/:id` | JWT | Lessons.Edit | 장소를 그 섹션, 역할, 액션과 함께 삭제. `{}`를 반환 |

## 섹션

기본 경로: `/sections`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/public/venue/:venueId` | Public | — | 장소의 섹션을 `sort` 순으로 |
| GET | `/public/lesson/:lessonId` | Public | — | 레슨의 모든 장소에 속한 섹션을 `sort` 순으로 |
| GET | `/public/feed/:id` | Public | — | 피드 형식의 섹션 하나: `{ section, lessonId, lessonName, lessonDescription, lessonImage, venueName, studyName, programName }`이며, `section`에는 그 액션과 파일이 들어 있음. 섹션이 없으면 빈 본문을 반환. 섹션의 레슨, 스터디, 또는 프로그램이 `live`가 아니면 `500`으로 실패 |
| GET | `/venue/:venueId` | JWT | Lessons.Edit | 장소에 속한 교회의 섹션을 `sort` 순으로 |
| GET | `/copy/:sourceSectionId/:destVenueId` | JWT | Lessons.Edit | 섹션을 역할과 액션과 함께 다른 장소로 복사. 이는 쓰기 작업을 하는 `GET`임. 원본 섹션과 대상 장소가 모두 교회의 것이 아니면 `{ errors }`와 함께 401. `[]`를 반환 |
| POST | `/` | JWT | Lessons.Edit | 섹션 생성 또는 업데이트(배치). 각 항목: `{ id?, lessonId, venueId, name, sort, materials }`. `venueId` 또는 `lessonId`가 교회의 것이 아니면 404 |
| DELETE | `/:id` | JWT | Lessons.Edit | 섹션을 그 역할과 액션과 함께 삭제. `{}`를 반환 |

## 역할

기본 경로: `/roles`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/public/lesson/:lessonId` | Public | — | 레슨의 모든 섹션에 속한 역할을 `sort` 순으로 |
| GET | `/:id` | Public | — | ID로 역할 가져오기. 이 경로는 익명이며 교회로 범위가 한정되지 않음. 경로에 `public` 부분이 없어도 그러함 |
| GET | `/section/:sectionId` | JWT | Lessons.Edit | 섹션의 교회 역할을 `sort` 순으로 |
| POST | `/` | JWT | Lessons.Edit | 역할 생성 또는 업데이트(배치). 각 항목: `{ id?, lessonId, sectionId, name, sort }`. `sectionId` 또는 `lessonId`가 교회의 것이 아니면 404 |
| DELETE | `/:id` | JWT | Lessons.Edit | 역할 삭제. 그 액션은 함께 삭제되지 않음. `{}`를 반환 |

## 액션

기본 경로: `/actions`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/public/lesson/:lessonId` | Public | — | 레슨의 모든 액션을 `sort` 순으로 |
| GET | `/public/feed/:id` | Public | — | 피드 형식의 액션 하나: `{ action, sectionId, sectionName, lessonId, lessonName, lessonDescription, lessonImage, venueName, studyName, programName, roleName }`이며, `action`에는 재생 가능한 `files`가 들어 있음. 액션, 그 역할, 또는 그 섹션이 없으면 빈 본문을 반환. 레슨, 스터디, 또는 프로그램이 `live`가 아니면 `500`으로 실패 |
| GET | `/:id` | JWT | — | ID로 액션 가져오기. 존재하지 않거나 다른 교회에 속하면 404 |
| GET | `/role/:roleId` | JWT | Lessons.Edit | 역할의 교회 액션을 `sort` 순으로 |
| POST | `/` | JWT | Lessons.Edit | 액션 생성 또는 업데이트(배치). 각 항목: `{ id?, lessonId, roleId, actionType, content, sort, resourceId, assetId, externalVideoId, addOnId }`. `roleId`, `lessonId`, `resourceId`, `assetId`, `externalVideoId` 중 하나라도 교회의 것이 아니면 404. 추가 항목은 공유 카탈로그이므로 `addOnId`는 확인하지 않음 |
| DELETE | `/:id` | JWT | Lessons.Edit | 액션 삭제. `{}`를 반환 |

## 추가 항목

기본 경로: `/addOns`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/public` | Public | — | 모든 교회의 모든 추가 항목을 `category`, 그다음 `name` 순으로. 동영상이 있는 추가 항목은 `seconds`도 함께 가짐 |
| GET | `/public/:id` | Public | — | 추가 항목 하나와 그 `video`(외부 동영상 기록), `seconds`, 그리고 가지고 있다면 `file`. 추가 항목이 없으면 빈 본문을 반환 |
| GET | `/` | JWT | Lessons.Edit | 교회의 추가 항목을 `category`, 그다음 `name` 순으로 나열 |
| GET | `/:id` | JWT | — | ID로 추가 항목 가져오기. 호출자의 교회로 한정되지 않음 |
| POST | `/` | JWT | Lessons.Edit | 추가 항목 생성 또는 업데이트(배치). 각 항목: `{ id?, providerId, category, name, image, addOnType, fileId }`. 새 이미지와 함께 보낸 기존 `id`가 교회의 것이 아니면 404 |
| DELETE | `/:id` | JWT | Lessons.Edit | 추가 항목 삭제. `{}`를 반환 |

## 연간 계획

기본 경로: `/yearPlans`

연간 계획은 `{ id, name, slug, programId, venuePreference, startMonth, sort, live, weeks }`입니다. 각 주는 `{ week, lessonId, externalProviderId, programId, studyId, venueId, studyName, lessonName, venueName, anchor }`입니다. 읽을 때, 비어 있는 `programId`, `studyId`, `studyName`, `lessonName`, `venueId`, `venueName` 값은 레슨에서 채워집니다. 비어 있는 장소는 레슨의 장소 중에서 고르는데, 그 이름이 `venuePreference`(쉼표로 구분된 이름 목록, 먼저 정확히 일치하는지, 그다음 부분 일치하는지 시도)와 맞는 첫 장소를 쓰며, 맞는 것이 없으면 레슨의 첫 장소를 씁니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/public` | Public | — | `live` 연간 계획과 그 주들을 `sort`, 그다음 `name` 순으로. 이름은 `live` 레슨과 스터디에서만 채워짐 |
| GET | `/public/:id` | Public | — | `live` 연간 계획 하나와 그 주들. 없거나 `live`가 아니면 404 |
| GET | `/` | JWT | Lessons.Edit | `live` 여부와 관계없이 교회의 연간 계획과 그 주들 |
| GET | `/:id` | JWT | Lessons.Edit | 교회의 연간 계획 하나와 그 주들. 교회의 것이 아니면 404 |
| POST | `/` | JWT | Lessons.Edit | 연간 계획 생성 또는 업데이트(배치). 항목에 `weeks`가 있으면 계획의 기존 주는 삭제되고 그 목록으로 교체됨. 기존 주를 유지하려면 `weeks`를 빼세요. 기존 `id`가 교회의 것이 아니면 404 |
| DELETE | `/:id` | JWT | Lessons.Edit | 연간 계획과 그 주들을 삭제. `{}`를 반환 |

## 제공자

기본 경로: `/providers`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/public` | Public | — | 모든 제공자를 나열. 제공자의 `live` 플래그는 여기서 적용되지 않음 |
| GET | `/public/:id` | Public | — | ID로 제공자 가져오기. 제공자의 `live` 플래그는 여기서 적용되지 않음 |
| GET | `/stats` | Public | — | 라이브러리 합계: `{ providers, studies, lessons }`이며, 모든 제공자, `live` 스터디, `live` 레슨을 셈 |
| GET | `/` | JWT | — | 교회의 제공자를 나열 |
| GET | `/:id` | JWT | — | ID로 교회의 제공자 하나 가져오기 |
| POST | `/` | JWT | Lessons.Edit | 제공자 생성 또는 업데이트(배치). `name`만 저장되며, `live`는 이 경로로 설정할 수 없음 |
| DELETE | `/:id` | JWT | Lessons.Edit | 제공자 삭제. `{}`를 반환 |

## 검색

기본 경로: `/search`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/export` | Public | — | `live` 프로그램(`live` 제공자의 것), `live` 스터디, `live` 레슨마다 검색 문서 하나를 담은 평평한 배열. 클라이언트 쪽 검색 색인을 만들 때 씀. 각 문서: `{ id, type, name, description, slug, image, age, programName, programSlug, studyName, studySlug, lessonSlug, categories, lessonCount }`. `type`은 `program`, `study`, `lesson` 중 하나이며, `id`는 그 접두사가 붙음(`lesson-...`). `categories`는 스터디의 카테고리 이름을 쉼표로 이은 값 |

## 번들

기본 경로: `/bundles`

번들은 콘텐츠 항목 하나(`contentType`과 `contentId`, 예: 프로그램, 스터디, 레슨)에 첨부되며 하나의 zip 파일로 전달됩니다. 번들을 저장하거나 그 안의 무엇이든 바꾸면 `pendingUpdate`가 표시되며, 5분마다 실행되는 예약 작업이 표시된 번들의 zip을 다시 만듭니다. 아래 큐 경로로 작성자가 자기 교회의 그 작업을 살펴보고 재촉할 수 있습니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:id` | JWT | Lessons.Edit | ID로 교회의 번들 하나 가져오기 |
| GET | `/available?programId=&studyId=` | JWT | Lessons.Edit | 리소스를 둘 위치를 고르기 위해, 주어진 프로그램 또는 스터디에 첨부된 교회의 번들. 두 매개변수 모두 읽으며, 프로그램만으로 맞추려면 `studyId=`를 비워서 보내세요 |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | 콘텐츠 항목 하나에 첨부된 교회의 번들을 `name` 순으로 |
| GET | `/zip` | JWT | Lessons.Edit | 예약 작업을 기다리지 않고, 교회의 표시된 번들 최대 5개의 zip을 지금 다시 만듦. `[]`를 반환 |
| GET | `/queue/health` | JWT | Lessons.Edit | 교회의 zip 큐 상태: `{ status, queueDepth, totalBundles, stuckBundles, stuckBundleIds, timestamp, metrics: { queueUtilization, recommendedAction } }`. 표시된 번들이 정체된 것으로 셀 때(`dateModified`가 없거나 한 시간보다 오래됨) `status`는 `WARNING`, 10개를 넘게 표시되면 `HIGH_LOAD`, 그 밖에는 `HEALTHY`. 표시된 번들 최대 50개를 확인 |
| POST | `/` | JWT | Lessons.Edit | 번들 생성 또는 업데이트(배치). 각 항목: `{ id?, contentType, contentId, name }`. 저장된 모든 번들은 zip 대상으로 표시됨 |
| POST | `/:id/rezip` | JWT | Lessons.Edit | 교회의 번들 하나를 zip 대상으로 표시. `{ id, pendingUpdate: true }`를 반환 |
| POST | `/queue/clear-stuck` | JWT | Lessons.Edit | 교회의 정체된 번들에서 `pendingUpdate` 표시를 지움(`/queue/health`와 같은 검사, 한 번에 최대 100개). zip을 만들지는 않음. `{ clearedCount, clearedBundleIds, timestamp }`를 반환 |
| DELETE | `/:id` | JWT | Lessons.Edit | 번들을 그 리소스, 리소스의 변형과 자산, 저장된 파일과 함께 삭제. `{}`를 반환 |

## 리소스

기본 경로: `/resources`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:id` | JWT | Lessons.Edit | ID로 교회의 리소스 하나 가져오기 |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | 콘텐츠 항목 하나에 대해 교회의 번들에 있는 리소스를 `name` 순으로 |
| POST | `/` | JWT | Lessons.Edit | 리소스 생성 또는 업데이트(배치). 각 항목: `{ id?, bundleId, name, category, loopVideo }`. `bundleId`가 교회의 것이 아니면 404. 리소스를 다른 콘텐츠의 번들로 옮기면 그 저장된 파일도 함께 옮겨지며, 관련된 번들은 zip 대상으로 표시됨 |
| DELETE | `/:id` | JWT | Lessons.Edit | 리소스를 그 변형, 자산, 저장된 파일과 함께 삭제하고, 그 번들을 zip 대상으로 표시. `{}`를 반환 |

## 변형

기본 경로: `/variants`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:id` | JWT | Lessons.Edit | ID로 교회의 변형 하나 가져오기 |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | 콘텐츠 항목 하나의 모든 리소스에 대한 교회의 변형을 `name` 순으로 |
| GET | `/resourceId/:resourceId` | JWT | Lessons.Edit | 리소스의 교회 변형을 `name` 순으로 |
| GET | `/createWebms` | JWT | Lessons.Edit | 유지 관리. MP4 변형이 있고 아직 `WEBM` 변형이 없는, 모든 교회의 모든 리소스에 대해 WEBM 트랜스코드를 시작. `{}`를 반환 |
| POST | `/` | JWT | Lessons.Edit | 변형 생성 또는 업데이트(배치). 각 항목: `{ id?, resourceId, fileId, name, downloadDefault, playerDefault, hidden }`. `resourceId`가 교회의 것이 아니면 404. 번들을 zip 대상으로 표시하며, 리소스에 MP4가 있고 `WEBM` 변형이 없으면 WEBM 트랜스코드를 시작 |
| DELETE | `/:id` | JWT | Lessons.Edit | 변형과 그 저장된 파일을 삭제하고, 번들을 zip 대상으로 표시. `{}`를 반환 |

## 자산

기본 경로: `/assets`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:id` | JWT | Lessons.Edit | ID로 교회의 자산 하나 가져오기 |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | 콘텐츠 항목 하나의 모든 리소스에 대한 교회의 자산을 `sort` 순으로 |
| GET | `/resourceId/:resourceId` | JWT | Lessons.Edit | 리소스의 교회 자산을 `sort` 순으로 |
| GET | `/resourceIds?resourceIds=` | JWT | Lessons.Edit | 쉼표로 구분된 리소스 ID에 대한 교회의 자산을 `sort` 순으로. `resourceIds`는 필수 |
| POST | `/` | JWT | Lessons.Edit | 자산 생성 또는 업데이트(배치). 각 항목: `{ id?, resourceId, fileId, name, sort }`. `resourceId`가 교회의 것이 아니면 404. 번들을 zip 대상으로 표시 |
| DELETE | `/:id` | JWT | Lessons.Edit | 자산과 그 저장된 파일을 삭제하고, 번들을 zip 대상으로 표시. `{}`를 반환 |

## 파일

기본 경로: `/files`

파일 기록은 `{ id, fileName, contentPath, fileType, size, seconds, dateModified, thumbPath }`입니다. `contentPath`는 파일의 URL이며 서버가 설정합니다. 파일을 추가하는 방법은 두 가지입니다. 내용을 `POST /`에 인라인으로 보내거나, `postUrl` 경로 중 하나로 업로드 대상을 요청해 저장소에 직접 업로드한 뒤, `fileContents` 없이 기록을 `POST /`하는 것입니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | — | 교회의 파일 기록을 나열 |
| GET | `/:id` | JWT | — | ID로 교회의 파일 기록 하나 가져오기 |
| GET | `/cleanup` | JWT | Lessons.Edit | 유지 관리. 어떤 번들, 자산, 변형도 가리키지 않는 교회의 파일 기록을 삭제한 뒤, 교회의 파일 폴더에서 남은 기록이 가리키지 않는 저장된 객체를 제거. 제거된 저장 경로인 `{ paths }`를 반환 |
| POST | `/` | JWT | Lessons.Edit | 파일 기록 생성 또는 업데이트(배치). 각 항목: `{ id?, fileName, fileType, size, seconds, thumbPath, resourceId, contentType, contentId, fileContents }`. `resourceId`가 있으면 그 리소스 아래에 파일이 정리되며, 그렇지 않으면 `contentType`과 `contentId` 아래에 정리되는데, 이 둘은 교회가 소유한 콘텐츠(`program`, `study`, `lesson`, `addOn`)를 가리켜야 하며, 그렇지 않으면 호출이 401을 반환. `fileContents`는 선택 사항인 base64 데이터 URL이며 저장소에 기록됨 |
| POST | `/postUrl` | JWT | Lessons.Edit | 리소스에 속한 파일을 위한 사전 서명된 업로드 대상을 가져옴. 본문: `{ resourceId, fileName }`. 1시간 동안 유효한 `{ url, fields, key }`를 반환하며, 서비스가 로컬 디스크에 파일을 저장하면 `{}`를 반환 |
| POST | `/postUrl/content/:contentType/:contentId` | JWT | Lessons.Edit | 콘텐츠 항목에 직접 첨부된 파일에 대해 같은 방식. 본문: `{ fileName }`. 콘텐츠가 교회의 것이 아니면 401 |
| DELETE | `/:id` | JWT | Lessons.Edit | 파일 기록 삭제. 저장된 객체는 이 경로로 제거되지 않음. `{}`를 반환 |

## 외부 동영상

기본 경로: `/externalVideos`

외부 동영상은 `{ id, contentType, contentId, name, videoProvider, videoId, seconds, loopVideo, play720, play1080, play4k, download720, download1080, download4k, thumbnail, downloadsExpire }`입니다. 재생과 다운로드 링크는 동영상 제공자에게서 오며 만료되므로, `downloadsExpire`가 지났으면 공개 경로가 이를 새로 고칩니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/public/:id` | Public | — | ID로 외부 동영상을 새로 고친 링크와 함께 가져오기. 없으면 404 |
| GET | `/download/:id` | Public | — | 동영상의 1080p 다운로드 링크로 리디렉션하며, 1080p 링크가 없으면 720p 링크로. 동영상이 없거나 두 링크가 모두 없으면 404. 피드는 동영상 다운로드에 이 URL을 사용 |
| GET | `/:id` | JWT | Lessons.Edit | ID로 교회의 외부 동영상 하나 가져오기 |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | 콘텐츠 항목 하나에 대한 교회의 외부 동영상을 `name` 순으로 |
| POST | `/` | JWT | Lessons.Edit | 외부 동영상 생성 또는 업데이트(배치). `contentType`과 `contentId`는 교회가 소유한 콘텐츠(`program`, `study`, `lesson`, `addOn`)를 가리켜야 하며, 그렇지 않으면 404. `videoId`를 설정하면 길이, 재생과 다운로드 링크, 썸네일을 동영상 제공자에게서 불러와 보낸 값을 덮어씀 |
| DELETE | `/:id` | JWT | Lessons.Edit | 외부 동영상 삭제. `{}`를 반환 |

## 추가 항목 재생 목록

기본 경로: `/addOnPlaylists`

추가 항목의 이름 붙은 목록으로, `{ id, providerId, name }`입니다. 소스는 이 경로와 아래의 재생 목록 항목 경로를 현재 사용하지 않는 것으로 표시합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:id` | JWT | — | ID로 추가 항목 재생 목록 가져오기. 호출자의 교회로 한정되지 않음 |
| POST | `/` | JWT | Lessons.Edit | 추가 항목 재생 목록 생성 또는 업데이트(배치) |
| DELETE | `/:id` | JWT | Lessons.Edit | 추가 항목 재생 목록 삭제. `{}`를 반환 |

## 추가 항목 재생 목록 항목

기본 경로: `/addOnPlaylistItems`

재생 목록에서 추가 항목 하나가 차지하는 자리: `{ id, playlistId, addOnId, sort }`.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:id` | JWT | — | ID로 추가 항목 재생 목록 항목 가져오기. 호출자의 교회로 한정되지 않음 |
| POST | `/` | JWT | Lessons.Edit | 추가 항목 재생 목록 항목 생성 또는 업데이트(배치) |
| DELETE | `/:id` | JWT | Lessons.Edit | 추가 항목 재생 목록 항목 삭제. `{}`를 반환 |

## 다운로드

기본 경로: `/downloads`

게시자 통계의 바탕이 되는 다운로드 기록입니다. 재생 목록 경로도 여기에 기록합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| POST | `/` | Public | — | 다운로드 기록(배치). 각 항목: `{ lessonId, fileId, fileName }`. 토큰은 선택 사항: 보내면 교회와 사용자가 거기서 오며, 그렇지 않으면 교회나 사용자 없이 기록됨. IP 주소와 날짜는 서버가 설정. 교회가 있으면 그 다운로드 합계도 서비스가 설정된 마케팅 시스템으로 전송됨 |
| GET | `/:programId/churches?startDate=&endDate=` | JWT | Own program | 날짜 범위 안에 프로그램에서 다운로드한 고유한 교회를 `[{ churchId }]`로. 프로그램이 호출자의 교회의 것이 아니면 `{ errors }`와 함께 401. 두 날짜는 모두 필수이며 `endDate`는 포함됨 |
| GET | `/:programId/geo?startDate=&endDate=` | JWT | Own program | 프로그램의 위치별 다운로드 수: `[{ lat, lon, city, state, country, totalDownloads }]`. 위치가 확인된 IP 주소의 다운로드만 셈. 접근 규칙과 날짜 매개변수는 같음 |
| GET | `/:programId/studies?startDate=&endDate=` | JWT | Own program | 프로그램의 스터디별 다운로드: `[{ id, studyName, downloadCount }]`이며, `downloadCount`는 고유한 IP 주소의 수. 접근 규칙과 날짜 매개변수는 같음 |

## 교실

기본 경로: `/classrooms`

교실은 `{ id, name, recentGroupId, upcomingGroupId }`입니다. 두 그룹 ID는 메인 API의 그룹 ID이며, `GET /person`은 이를 호출자의 그룹과 맞춰 봅니다.

아래의 "현재 일정"은 교실의 일정 중 `date` 하루 전보다 나중인 가장 이른 일정을 뜻하며, 즉 오늘의 레슨 또는 다가오는 다음 레슨입니다. `date`의 기본값은 고정된 UTC-6 오프셋의 현재 시각입니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:id` | Public | — | ID로 교실 가져오기. 이 경로는 익명이며 교회로 범위가 한정되지 않음. 경로에 `public` 부분이 없어도 그러함 |
| GET | `/public/church/:churchId` | Public | — | 교회의 교실을 `name` 순으로 |
| GET | `/public/tree/:churchId` | Public | — | 교회의 교실을 플레이어 메뉴로: `{ treeLabels: ["Classroom"], playlists: [{ id, name, description, image, apiUrl }] }`. 각 `apiUrl`은 그 교실의 `/playlistNew/:classroomId`의 운영 URL |
| GET | `/player/:churchId?classrooms=` | Public | — | `description`이 없는 같은 메뉴이며, 선택적으로 `classrooms`에 쉼표로 구분된 교실 ID로 제한 |
| GET | `/playlist/:classroomId?date=&resolution=` | Public | — | 교실의 현재 일정에 대한 재생 목록으로, `/venues/playlist/:venueId`의 섹션 형식(파일에는 `thumbnail`이 없음)이며, 일정을 잡은 교회의 맞춤 설정이 적용됨(제거된 항목은 빠지고 사용자 지정 순서를 사용). 외부 제공자를 가리키는 일정은 대신 그 제공자의 피드로 만들어짐. `resolution=1080`은 1080p 동영상 링크를 선택. 예정된 것이 없으면 `{ error }`와 함께 404. 교회의 재생 목록 다운로드를 IP 주소당 하루에 한 번 기록 |
| GET | `/playlistNew/:classroomId?date=&resolution=` | Public | — | `/venues/playlistNew/:venueId`의 슬라이드 형식으로 같은 내용. 예정된 것이 없으면 `{ error }`와 함께 404. 이 경로는 외부 제공자를 가리키는 일정을 처리하지 않으며, 장소 조회가 `500`으로 실패함 |
| GET | `/` | JWT | — | 교회의 교실을 `name` 순으로 나열 |
| GET | `/person` | JWT | — | `recentGroupId` 또는 `upcomingGroupId`가 호출자의 그룹(토큰에서 가져옴) 중 하나인 교회의 교실. 호출자가 어떤 그룹에도 없으면 `[]`를 반환 |
| POST | `/` | JWT | Schedules.Edit | 교실 생성 또는 업데이트(배치) |
| DELETE | `/:id` | JWT | Schedules.Edit | 교실 삭제. 그 일정은 함께 삭제되지 않음. `{}`를 반환 |

## 일정

기본 경로: `/schedules`

일정은 `{ id, classroomId, scheduledDate, lessonId, venueId, displayName, externalProviderId, programId, studyId }`입니다. `scheduledDate`는 시간 없이 날짜로 저장됩니다. 외부 제공자의 레슨인 경우 `externalProviderId`, `programId`, `studyId`, `lessonId`, `venueId`는 그 제공자의 ID를 담습니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/public/classroom/:classroomId` | Public | — | 교실의 모든 일정을 `scheduledDate` 순으로 |
| GET | `/:id` | JWT | — | ID로 일정 가져오기. 존재하지 않거나 다른 교회에 속하면 404 |
| GET | `/classroom/:classroomId` | JWT | — | 교실에 대한 교회의 일정을 `scheduledDate` 순으로 |
| POST | `/` | JWT | Schedules.Edit | 일정 생성 또는 업데이트(배치). `classroomId`가 교회의 교실 중 하나가 아니면 404. 교실은 다른 교회가 게시한 레슨을 예약하므로 `venueId`는 확인하지 않음 |
| DELETE | `/:id` | JWT | Schedules.Edit | 일정 삭제. `{}`를 반환 |

## 맞춤 설정

기본 경로: `/customizations`

맞춤 설정은 `{ id, venueId, classroomId, contentType, contentId, action, actionContent }`입니다. `contentId`는 장소 안의 섹션, 역할, 또는 액션의 ID입니다. 재생 목록 경로는 두 `action` 값을 읽습니다. `remove`는 그 항목을 빼고, `sort`는 발행자의 정렬 번호 대신 `actionContent`를 정렬 번호로 씁니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/public/venue/:venueId/:churchId?classroomId=` | Public | — | 장소에 대한 교회의 맞춤 설정. `classroomId`가 있으면 교실이 없는 행과 그 교실의 행만 |
| GET | `/:id` | JWT | — | ID로 교회의 맞춤 설정 하나 가져오기 |
| GET | `/venue/:venueId?classroomId=` | JWT | — | 장소에 대한 교회의 맞춤 설정. 선택적인 `classroomId` 필터도 같음 |
| POST | `/` | JWT | Schedules.Edit | 맞춤 설정 생성 또는 업데이트(배치) |
| DELETE | `/:id` | JWT | Schedules.Edit | 맞춤 설정 삭제. `{}`를 반환 |

## 외부 제공자

기본 경로: `/externalProviders`

외부 제공자는 `{ id, name, apiUrl }`입니다. 교회가 등록한 제3자 레슨 카탈로그입니다. `apiUrl`은 `GET /lessons/public/tree`의 형태(프로그램, 스터디, 레슨, 장소)로 카탈로그를 반환해야 하며, 각 장소의 자체 `apiUrl`은 `GET /venues/public/feed/:id`의 형태로 장소 피드를 반환해야 합니다. 아래의 공개 경로는 호출자를 대신하여 그 URL을 가져옵니다. 제공자 URL은 공개 호스트 이름의 `https`여야 하며(IP 주소나 사설 호스트는 안 됨), 장소 피드는 제공자 자신의 호스트(또는 `lessons.church`)에 있어야 하고, 리디렉션은 따라가지 않으며, 각 가져오기는 10초 뒤 시간 초과됩니다. 알 수 없는 제공자 ID, 실패한 가져오기, 카탈로그에 없는 장소는 `500`이 됩니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:id/lessons` | Public | — | 제공자의 카탈로그. `apiUrl`에서 가져와 그대로 반환 |
| GET | `/:id/venue/:venueId` | Public | — | 장소 하나의 피드로, 카탈로그 어디에서든 ID로 찾음. 피드가 비워 두면 `bottomLine`, `verse`, `parentQuestion`, `parentNote`는 카탈로그의 레슨에서 채워짐 |
| GET | `/:id/venue/:venueId/actions` | Public | — | 그 장소를 `/venues/public/actions/:id`의 형태로 된 액션 요약으로 |
| GET | `/:id/venue/:venueId/planItems` | Public | — | 그 장소를 `/venues/public/planItems/:id`의 형태로 된 예배 계획 항목으로 |
| GET | `/playlist/:externalProviderId/:programId/:studyId/:lessonId/:venueId` | Public | — | 그 장소를 재생 목록으로: `{ lessonName, lessonTitle, lessonImage, lessonDescription, bottomLine, verse, parentQuestion, parentNote, venueName, messages: [{ name, files: [{ name, url, seconds, loopVideo }] }] }`. `play` 액션만 포함됨. 장소는 카탈로그를 따라 네 ID를 거쳐 찾음 |
| GET | `/` | JWT | — | 교회의 외부 제공자를 나열 |
| GET | `/:id` | JWT | — | ID로 교회의 외부 제공자 하나 가져오기 |
| POST | `/` | JWT | Schedules.Edit | 외부 제공자 생성 또는 업데이트(배치). 각 항목: `{ id?, name, apiUrl }` |
| DELETE | `/:id` | JWT | Schedules.Edit | 외부 제공자 삭제. `{}`를 반환 |

## 내부 및 유지 관리

이 경로들은 클라이언트 앱이 아니라 운영을 위해 존재합니다. 이들 중 어떤 것도 공유 비밀 값으로 보호되지 않으므로, **Auth**와 **Permission** 열이 보호의 전부입니다. 리소스에 속한 유지 관리 경로는 그 리소스와 함께 나열되어 있습니다. `GET /bundles/zip`, `GET /bundles/queue/health`, `POST /bundles/queue/clear-stuck`, `GET /files/cleanup`, `GET /variants/createWebms`가 그렇습니다.

### 상태 확인

기본 경로: `/`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | Public | — | 서비스 배너: `{ name, version, status, timestamp }`. 데이터베이스를 건드리지 않음 |
| GET | `/favicon.ico` | Public | — | 항상 본문 없이 `204`로 응답 |
| GET | `/health` | Public | — | 상태 확인. 간단한 데이터베이스 쿼리를 실행하고 `{ status, environment, modules: { loaded }, timestamp }`를 반환. HTTP 상태는 항상 `200`이며, 쿼리가 작동하면 `status`는 `healthy`, 작동하지 않으면 `degraded`이므로 HTTP 상태 코드가 아니라 본문을 확인하세요 |

### 트랜스코드 되돌림

기본 경로: `/pingback`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| POST | `/` | Public | — | 아무 일도 하지 않음. 핸들러는 비어 있음: 어떤 본문이든 받고, 아무 작업도 하지 않으며, 데이터를 반환하지 않음. 동영상 트랜스코드 결과는 이 경로가 아니라, 별도의 백그라운드 함수가 처리하는 알림 이벤트로 서비스에 도달함 |

### IP 세부 정보

기본 경로: `/ipDetails`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| POST | `/lookup` | JWT | Lessons.Edit | IP 위치 확인 백필을 요청 시 실행. 아직 위치가 없는 다운로드 IP 주소를 최대 10개까지 외부 위치 서비스로 조회하고, `GET /downloads/:programId/geo`가 보고하는 도시, 지역, 국가, 좌표, ISP를 저장. 모든 교회에 걸쳐 작동하며, 본문을 받지 않고, 위치 확인 키가 설정되지 않았으면 아무 일도 하지 않음. `{}`를 반환 |

### 임시

기본 경로: `/temp`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/venue/:venueId` | Public | — | 소스가 `TempController`라고 부르는 컨트롤러에 있는 평평해진 장소 내보내기: `{ name, lessonName, lessonDescription, studyName, programName, sections: [{ name, actions: [{ actionType, content, files }] }] }`. `Download` 액션은 빠지고, `Play` 액션만 `files`를 가짐. 찾을 수 없는 경우 처리가 없음. 알 수 없는 장소이거나 그 레슨, 스터디, 또는 프로그램이 `live`가 아니면 `500`으로 실패. `/venues/public/feed/:id`가 같은 범위를 다루지만 대신 404를 반환 |

## 관련 문서

- [엔드포인트 참고](./index.md) — 요청 규칙과 메인 API의 모듈
- [인증 및 권한](./authentication.md) — 로그인 흐름과 이 서비스가 받는 JWT
- [MCP 서버](../mcp.md) — `/lessons/...` 경로가 이 서비스로 전달되는 방식
- [LessonsApp](../../web-apps/lessons-app.md) — 이 경로를 호출하는 Lessons.church 웹 앱
