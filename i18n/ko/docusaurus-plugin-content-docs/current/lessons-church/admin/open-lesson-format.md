---
title: "Open Lesson Format"
description: "Lessons.church의 제3자 교육과정 제공자를 위한 형식 사양: 제공자 트리와 장소 피드의 JSON 필드, 동작, 미디어 파일."
---

# Open Lesson Format

<div class="article-intro">

Open Lesson Format은 제3자 콘텐츠 제공자가 Lessons.church용 교육 과정을 게시할 수 있도록 하는 표준화된 JSON 스키마입니다. 이 형식으로 피드를 호스팅하는 모든 조직은 교회가 외부 제공자로 추가할 수 있으며, 그러면 그 수업을 기본 제공 라이브러리와 함께 일정으로 잡고 재생할 수 있습니다.

</div>

## 작동 방식

제공자는 두 가지 유형의 엔드포인트를 호스팅합니다.

1. **제공자 트리** -- 프로그램, 스터디, 수업, 장소의 전체 카탈로그를 반환하는 하나의 URL입니다. 각 장소에는 자세한 수업 콘텐츠를 가리키는 피드 URL이 포함됩니다.
2. **장소 피드** -- 장소마다 하나의 URL이며, 전체 수업 콘텐츠(섹션, 작업, 미디어 파일)를 반환합니다.

교회가 Lessons.church에서 제공자 URL을 추가하면, 플랫폼은 트리를 가져와 사용 가능한 콘텐츠를 찾은 다음, 개별 장소 피드를 필요할 때 가져옵니다.

## 제공자 트리

제공자 URL은 다음 구조의 JSON 객체를 반환해야 합니다.

```json
{
  "programs": [
    {
      "id": "program-1",
      "name": "Gospel of Mark",
      "slug": "gospel-of-mark",
      "image": "https://example.com/images/mark.jpg",
      "about": "A 12-week study through the Gospel of Mark.",
      "studies": [
        {
          "id": "study-1",
          "name": "The Beginning",
          "slug": "the-beginning",
          "image": "https://example.com/images/study1.jpg",
          "lessons": [
            {
              "id": "lesson-1",
              "name": "The Baptism of Jesus",
              "slug": "baptism-of-jesus",
              "title": "The Baptism of Jesus",
              "image": "https://example.com/images/lesson1.jpg",
              "description": "An introduction to Jesus' ministry.",
              "bottomLine": "God keeps His promises.",
              "verse": "Genesis 9:13 — I have set my rainbow in the clouds…",
              "parentQuestion": "What is one promise God has kept in our family?",
              "parentNote": "Pray together thanking God for keeping His promises.",
              "venues": [
                {
                  "id": "venue-1",
                  "name": "Kids",
                  "apiUrl": "https://example.com/feed/venues/venue-1"
                },
                {
                  "id": "venue-2",
                  "name": "Adults",
                  "apiUrl": "https://example.com/feed/venues/venue-2"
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

### 트리 필드

| 필드 | 유형 | 설명 |
|-------|------|-------------|
| `programs[].id` | string | 고유한 프로그램 식별자 |
| `programs[].name` | string | 표시 이름 |
| `programs[].slug` | string | URL에 적합한 이름 |
| `programs[].image` | string | 프로그램 이미지 URL(선택 사항) |
| `programs[].about` | string | 설명(선택 사항) |
| `studies[].id` | string | 고유한 스터디 식별자 |
| `studies[].name` | string | 표시 이름 |
| `studies[].slug` | string | URL에 적합한 이름 |
| `studies[].image` | string | 스터디 이미지 URL(선택 사항) |
| `lessons[].id` | string | 고유한 수업 식별자 |
| `lessons[].name` | string | 표시 이름 |
| `lessons[].slug` | string | URL에 적합한 이름 |
| `lessons[].title` | string | 전체 제목 |
| `lessons[].image` | string | 수업 이미지 URL(선택 사항) |
| `lessons[].description` | string | 수업 요약(선택 사항). 라이브러리를 둘러보는 교사를 위한 카탈로그 문구이며, 학부모에게 주는 가정용 내용이 아닙니다. |
| `lessons[].bottomLine` | string | 학부모가 집에 가져갈 한 문장 요약(선택 사항) |
| `lessons[].verse` | string | 암송 구절 참조와 짧은 본문(선택 사항) |
| `lessons[].parentQuestion` | string | 학부모가 집에서 물어볼 질문 하나(선택 사항) |
| `lessons[].parentNote` | string | 학부모를 위한 추가 메모(선택 사항, 마크다운) |
| `venues[].id` | string | 고유한 장소 식별자 |
| `venues[].name` | string | 장소 이름(예: "Kids", "Adults", "Youth") |
| `venues[].apiUrl` | string | 장소 피드를 반환하는 URL(아래 참조) |

네 가지 학부모용 가정 내용 필드(`bottomLine`, `verse`, `parentQuestion`, `parentNote`)는 트리와 장소 피드 모두에서 선택 사항입니다. 생략하면 비어 있는 것으로 취급합니다. 이 필드에 `description`을 복사하지 마세요.

**장소**는 서로 다른 대상(연령대, 환경 등)에 맞게 조정된 같은 수업의 여러 버전을 나타냅니다.

## 장소 피드

각 장소의 `apiUrl`은 다음 스키마와 일치하는 JSON 객체를 반환해야 합니다.

```json
{
  "id": "venue-1",
  "name": "Kids",
  "lessonId": "lesson-1",
  "lessonName": "The Baptism of Jesus",
  "lessonImage": "https://example.com/images/lesson1.jpg",
  "lessonDescription": "An introduction to Jesus' ministry.",
  "bottomLine": "God keeps His promises.",
  "verse": "Genesis 9:13 — I have set my rainbow in the clouds…",
  "parentQuestion": "What is one promise God has kept in our family?",
  "parentNote": "Pray together thanking God for keeping His promises.",
  "studyName": "The Beginning",
  "studySlug": "the-beginning",
  "programName": "Gospel of Mark",
  "programSlug": "gospel-of-mark",
  "programAbout": "A 12-week study through the Gospel of Mark.",
  "downloads": [],
  "sections": [
    {
      "id": "section-1",
      "name": "Opening Discussion",
      "sort": 1,
      "materials": "Whiteboard and markers",
      "actions": [
        {
          "id": "action-1",
          "actionType": "note",
          "content": "**Key Verse:** Mark 1:9-11",
          "sort": 1,
          "role": "Leader"
        },
        {
          "id": "action-2",
          "actionType": "say",
          "content": "What do you know about baptism?",
          "sort": 2
        },
        {
          "id": "action-3",
          "actionType": "play",
          "content": "Intro Video",
          "sort": 3,
          "files": [
            {
              "id": "file-1",
              "name": "intro-video.mp4",
              "url": "https://example.com/media/intro.mp4",
              "streamUrl": "https://vimeo.com/123456789",
              "fileType": "video/mp4",
              "seconds": 180,
              "bytes": 52428800,
              "thumbnail": "https://example.com/media/intro-thumb.jpg",
              "loop": false
            }
          ]
        }
      ]
    }
  ]
}
```

### 장소 피드 필드

#### 루트 객체

| 필드 | 유형 | 설명 |
|-------|------|-------------|
| `id` | string | 장소 식별자 |
| `name` | string | 장소 이름 |
| `lessonId` | string | 수업 식별자 |
| `lessonName` | string | 수업 표시 이름(Lessons.church는 여기에 수업 제목을 보냅니다) |
| `lessonImage` | string | 수업 이미지 URL |
| `lessonDescription` | string | 수업 요약(카탈로그 문구) |
| `bottomLine` | string | 학부모가 집에 가져갈 한 문장 요약(선택 사항) |
| `verse` | string | 암송 구절 참조와 짧은 본문(선택 사항) |
| `parentQuestion` | string | 학부모가 집에서 물어볼 질문 하나(선택 사항) |
| `parentNote` | string | 학부모를 위한 추가 메모, 마크다운(선택 사항) |
| `studyName` | string | 상위 스터디 이름 |
| `studySlug` | string | 상위 스터디 slug |
| `programName` | string | 상위 프로그램 이름 |
| `programSlug` | string | 상위 프로그램 slug |
| `programAbout` | string | 프로그램 설명 |
| `downloads` | array | 다운로드 가능한 파일 묶음. 수업 사이드바의 **Downloads** 아래에 표시됩니다 |
| `sections` | array | 순서가 있는 수업 섹션 |

#### 섹션

| 필드 | 유형 | 설명 |
|-------|------|-------------|
| `id` | string | 섹션 식별자 |
| `name` | string | 섹션 제목 |
| `sort` | number | 표시 순서 |
| `materials` | string | 준비물 또는 준비 메모(선택 사항) |
| `actions` | array | 이 섹션 안의 순서가 있는 작업 |

#### 작업

| 필드 | 유형 | 설명 |
|-------|------|-------------|
| `id` | string | 작업 식별자 |
| `actionType` | string | 다음 중 하나: `say`, `do`, `note`, `play`(아래 작업 유형 참조) |
| `content` | string | 텍스트 내용 또는 미디어 라벨 |
| `sort` | number | 표시 순서 |
| `role` | string | 역할 이름(예: "Leader", "Host")(선택 사항). 역할이 바뀌는 곳에 설정합니다 |
| `roleId` | string | 역할 식별자(선택 사항) |
| `files` | array | `play` 작업의 미디어 파일(선택 사항) |

#### 파일

| 필드 | 유형 | 설명 |
|-------|------|-------------|
| `id` | string | 파일 식별자 |
| `name` | string | 파일 이름 |
| `url` | string | 직접 다운로드 URL |
| `streamUrl` | string | 스트리밍 URL(예: Vimeo 링크)(선택 사항) |
| `fileType` | string | MIME 유형(예: `video/mp4`, `image/jpeg`) |
| `seconds` | number | 오디오/동영상의 길이(초)(선택 사항) |
| `bytes` | number | 바이트 단위 파일 크기(선택 사항) |
| `thumbnail` | string | 미리 보기 이미지 URL(선택 사항) |
| `loop` | boolean | 미디어를 반복할지 여부(선택 사항, 기본값 false) |

#### 다운로드

| 필드 | 유형 | 설명 |
|-------|------|-------------|
| `name` | string | 다운로드 묶음 이름(예: "Printable Materials") |
| `files` | array | 이 다운로드 묶음의 파일(위의 File과 같은 필드) |

## 작업 유형

| 유형 | 용도 |
|------|---------|
| `say` | 리더가 읽거나 바꿔 말할 대본. 말풍선으로 표시됩니다. 마크다운. |
| `do` | 수행할 지시 또는 활동. 체크리스트로 표시됩니다. 마크다운. |
| `note` | 봉사자를 위한 배경 정보나 상기 사항. 소리 내어 읽지 않습니다. 마크다운. |
| `play` | 미디어 재생 -- 동영상, 이미지, 또는 슬라이드쇼. `files`를 포함해야 합니다. `content`는 표시 이름입니다. |

이 네 가지가 Lessons.church 수업 페이지, B1 앱, FreePlay가 표시하는 유형입니다. 다른 값은 뷰어가 무시하므로 이 유형만 사용하세요. 섹션 안에서 새 역할 그룹의 첫 작업에 `role`을 설정하세요. 수업 페이지는 역할 이름을 출력하지 않으므로, 내용 자체에서 누가 행동하는지 분명하게 적으세요.

Lessons.church가 자체 콘텐츠를 피드로 발행할 때는 `Say`, `Do`, `Note`, `Play` 작업이 이 소문자 유형이 되고, `Add-on` 작업은 `play`가 되며, `Download` 작업은 `sections`에서 빠집니다(대신 그 묶음이 `downloads`에 나타납니다).

## JSON을 작성하지 않고 피드 만들기

`lessons.church/tools/olf`의 [Open Lesson Format 빌더](./open-lesson-tools.md)는 양식으로 장소 피드를 만들고, `lessons.church/tools/oll`의 Open Lesson List 빌더는 제공자 트리를 만듭니다. 두 도구 모두 호스팅할 수 있도록 JSON을 내려받게 해 줍니다.

:::tip
작동하는 피드 예시를 보려면 `https://api.lessons.church/lessons/public/tree`에서 Lessons.church 기본 콘텐츠 트리를 열고, 거기서 장소 피드 URL을 하나 가져와 보세요.
:::

## 관련 문서

- [Open Lesson Format 도구](./open-lesson-tools.md) -- 브라우저에서 피드 만들고 미리 보기
- [제3자 제공자](./third-party-providers.md) -- 교회가 제공자 피드를 연결하는 방법
- [외부 제공자](../browsing/external-providers.md) -- 연결된 후 교회가 보는 화면
