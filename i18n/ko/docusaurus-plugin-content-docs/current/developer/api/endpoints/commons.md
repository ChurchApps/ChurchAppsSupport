---
title: "Commons 엔드포인트"
description: "WorshipCommons 뒤의 모든 Commons API 경로를 확인하세요. 곡과 자료를 둘러보고, 검토를 위해 작업을 제출하고, 보고를 접수하고, 검토 대기열을 관리하는 방법을 알아봅니다."
---

# Commons 엔드포인트

<div class="article-intro">

Commons 모듈은 [WorshipCommons](https://worshipcommons.org)의 백엔드이며, 곡과 기타 예배 자료를 담은 공유 자료실입니다. 공개 목록, 사용자마다 저장한 자료실과 작가 페이지, 제출 및 검토 흐름, 게시된 콘텐츠에 대한 보고, 관리 도구를 제공합니다.

</div>

**기본 경로:** `/commons`

## 인증과 접근 {#authentication-and-access}

Commons는 다른 모듈과 세 가지 점에서 다르게 작동합니다.

**자료실은 교회에 묶이지 않습니다.** 모든 사용자가 같은 목록을 봅니다. 기록은 토큰의 `churchId`가 아니라 게시하거나 제출한 사용자(토큰의 사용자 `id`)에 속하므로, 유효한 ChurchApps 토큰이면 누구인지 식별할 수 있습니다. Commons ID는 UUID가 아니라 11자 문자열입니다.

**익명 접근은 경로마다 따로 정해집니다.** 이 페이지의 표에서:

- **Public**은 토큰이 필요 없다는 뜻입니다. 설명에 토큰이 선택 사항이라고 적혀 있다면, 토큰을 보내면 그 호출자에 맞는 데이터가 추가됩니다.
- **JWT**는 로그인한 사용자가 필요하다는 뜻입니다. 토큰이 없거나 유효하지 않으면 `401`을 받습니다.

**관리(검토) 권한은 교회 권한이 아닙니다.** 권한(Permission) 열은 다음 값을 사용합니다:

| 권한 | 통과하는 사람 |
|------------|------------|
| — | 공개 경로에서는 누구나, JWT 경로에서는 로그인한 모든 사용자 |
| Asset publisher | 자료의 기본 게시자 또는 공동 게시자 중 한 명. 그 밖의 사람은 `404` |
| Submitter or reviewer | 제출을 만든 사용자 또는 검토자. 그 밖의 사람은 `404` |
| Reviewer | 서버 관리자 또는 음악 편집자. 그 밖의 사람은 `401` |
| Server.Admin | 서버 관리자만. 음악 편집자는 `{ errors: ["Server admin required"] }`와 함께 `403`을 받고, 그 밖의 사람은 `401` |

- **서버 관리자**는 `Server.Admin` 권한을 가진 사람입니다([인증 및 권한](./authentication.md#server-admin) 참고). 서버를 운영하는 사람, 즉 호스팅 API를 운영하는 ChurchApps 직원이 이 권한을 가집니다. 교회 자체의 관리자 역할이 아니며, 교회가 부여할 수 있는 Commons 권한도 없습니다. 이 검사는 JWT 안의 권한 목록을 읽으므로, 토큰은 B1Admin이 쓰는 것처럼 `Server.Admin`을 담은 교회 범위 토큰이어야 합니다. WorshipCommons 사이트는 사용자 수준으로 로그인하며, 그 토큰에는 교회 권한이 없습니다. 이 토큰으로는 서버 관리자도 일반 사용자로 취급되며, 두 가지 예외만 있습니다. 이때는 멤버십에서 권한을 찾습니다. `GET /commons/admin/status`는 `admin: true`를 보고하고, `POST /commons/songs/:id/abc`와 `POST /commons/submissions/:id/submit`은 공동 편집이 막힌 곡에 대해 검토자 예외를 적용합니다.
- **음악 편집자**는 사용자 ID 또는 이메일이 서버의 `COMMONS_MUSIC_EDITORS` 설정에 나열된 사용자입니다. 음악 편집자는 검토 대기열을 처리하고 청취 게이트 기록을 남길 수 있습니다. 다만 권리를 바꾸는 승인에는 서버 관리자가 필요합니다. 즉 새 자료의 첫 게시, `license`, `licenseVersion`, `detail.recordingOwned`, `detail.proAnswer`, `detail.masterLicense`의 변경, 또는 데모, 스템, 마스터, 반주 녹음을 추가하는 경우입니다.
- **검토자**는 이 둘 중 하나입니다.

검증 오류는 평범한 문자열로 이루어진 `{ errors: ["message"] }` 형태로 반환됩니다. 찾을 수 없음 또는 허용되지 않음 응답 대부분은 상태 코드와 함께 빈 객체입니다.

## 곡

기본 경로: `/commons/songs`

자료 테이블 위에 놓인 곡 형태의 뷰이며, WorshipCommons 사이트와 B1Admin의 곡 검색에서 사용됩니다. `GET /library`, 두 개의 `/:id/library` 경로, `POST /:id/abc`, `POST /`는 더 새로운 [자료](#assets) 및 [제출](#submissions) 경로 위의 호환 계층(shim)이며, 그보다 이전 버전의 클라이언트를 위해 남겨져 있습니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/?sundayReady=&confidence=&language=&q=` | Public | — | 게시된 곡을 인기순으로 나열. `sundayReady=true`는 주일 준비가 된 곡만 남기며 `confidence`보다 우선함. `language`는 `English`처럼 정확한 언어 이름이고, `q`는 제목, 첫 가사 줄, 작사가에 대한 대소문자 구분 없는 일치 검색. 행은 간략하게 구성되며, 빈 필드는 빠지고 파일은 URL 대신 플래그(`hasScore`, `hasSlides`, `hasChords`, `hasCover`, `hasMidi`, `hasDemo`, `hasStems`)와 `packageDir`로 표시됨 |
| GET | `/lyric-index` | Public | — | 클라이언트 측 검색을 위한 모든 게시된 찬양의 가사: `[{ id, lyrics }]`, 코드, 지시어, 구절 레이블은 제거됨. 5분 동안 캐시됨 |
| GET | `/similar?title=&writer=&firstLine=` | Public | — | 제출 전 중복 확인: 제목 또는 첫 노래 줄이 맞는 게시된 곡을 최대 5개까지 `[{ id, title, writer }]`로 반환. 일치하는 `writer`는 결과의 순위만 올림. `title`과 `firstLine`이 모두 비어 있으면 `[]`를 반환 |
| GET | `/mine` | JWT | — | 호출자가 (기본 게시자 또는 공동 게시자로) 게시한 곡을 모든 상태로 최신순 나열하며, 각각 `status`와 `fileUrls` 포함 |
| GET | `/library` | JWT | — | 호출자가 저장한 곡(게시된 곡만)을 최근 저장순으로 나열. `GET /commons/assets/saved`를 곡 형태로 본 뷰 |
| GET | `/:id` | Public | — | 게시된 곡: 필드와 ChordPro 텍스트, `fileUrls`(파일 역할별 공개 URL), 권리(`rights`, `rightsMatrix`, `ccliReport`, `attribution`), `form`, `publishedKeys`, `contributors`, 청취 게이트 필드. 곡이 없거나 게시되지 않았으면 404 |
| GET | `/:id/page` | Public | — | 곡 페이지에 필요한 모든 것을 한 번의 호출로: `{ song, history, family, similar }`. `song`은 `GET /:id`의 페이로드, `history`는 승인된 제출의 타임라인, `family`는 `parentSongId`로 연결된 상위 곡, 형제 곡, 하위 곡이며, `similar`는 같은 언어의 곡 최대 6개로 각각 한 문장짜리 `reason`을 가짐. 게시되지 않았으면 404 |
| GET | `/:id/chordpro` | Public | — | 게시된 곡을 ChordPro 텍스트 파일(제목을 따서 이름 지은 `.cho` 첨부)로 내려받기. 다운로드로 집계되며 IP 주소당 하루에 최대 한 번. 게시되지 않았으면 404 |
| GET | `/:id/lyrics` | Public | — | 게시된 곡의 코드 없는 가사를 `.txt` 첨부로 내려받기. 같은 방식으로 다운로드로 집계됨. 게시되지 않았으면 404 |
| POST | `/` | JWT | — | 한 번의 호출로 곡 제출(호환 계층). 본문: `{ title, chordPro, certified, writer, year, songKey, bpm, timeSignature, themes, language, scripture, license, proAnswer, recordingOwned, files }`이며, `files`에는 `demoAudio`, `sheetPdf`, `stemsZip`이 각각 `{ name, contentType, base64 }` 형태로 들어갈 수 있음. `language`의 기본값은 `English`, `license`의 기본값은 `WC`. 임시 제출을 만들고, 파일을 저장한 뒤 검토에 제출하며, 실패하면 임시본을 버림. `{ id, submissionId, title, status: "pending" }`를 반환. `title`, `chordPro`, `certified`가 없거나 검증에 실패하면 400; 409와 429는 `POST /commons/submissions/:id/submit`과 같음 |
| POST | `/:id/library` | JWT | — | 게시된 곡을 호출자의 자료실에 저장(`PUT /commons/assets/:id/saved`의 호환 계층). `{ inLibrary: true }`를 반환. ID가 게시된 곡이 아니면 404 |
| POST | `/:id/abc` | JWT | — | 게시된 곡 선율의 ABC 채보 제안. 본문: `{ abc }`(텍스트, 필수, 최대 100,000자. 그 밖에는 400). `tune.abc`를 담은 `additionalFile` 제출을 만들어 제출하고, 제출 ID와 함께 `{ id, status: "pending" }`를 반환. 곡의 라이선스가 모든 변경을 작사가에게 남겨 두고 호출자가 그 게시자도 검토자도 아니면 403; ID가 게시된 곡이 아니면 404; 409와 429는 `POST /commons/submissions/:id/submit`과 같음 |
| DELETE | `/:id/library` | JWT | — | 호출자의 자료실에서 곡을 제거. `{ inLibrary: false }`를 반환. ID가 게시된 곡이 아니면 404 |

## 자료 {#assets}

기본 경로: `/commons/assets`

자료는 어떤 유형이든 자료실 항목 하나의 공개 기록이며, 곡은 곡 전용 필드를 추가로 가진 자료입니다. 자료의 `status`는 `pending`(아직 게시된 적 없음), `published`, `unpublished`, `removed` 중 하나입니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/?assetType=&tags=&language=&license=&featured=&q=&sort=&page=&pageSize=` | Public | — | 게시된 자료 검색. `tags`는 쉼표로 구분하며 모든 태그가 일치해야 함. `q`는 이름 또는 설명과 일치. `featured=true`는 추천 자료만 남김. `sort`는 `downloads`, `saves`, `featured` 중 하나(기본값: 게시일이 최신인 순). `pageSize`의 기본값은 50(최대 200). `{ assets, total, page, pageSize }`를 반환. 각 자료에는 `publisherName`, `files`(각각 `role` 포함), `fileUrls`(파일 역할별 공개 URL)가 붙음 |
| GET | `/saved` | JWT | — | 호출자가 저장한 자료(게시된 것만)를 최근 저장순으로, 검색 결과와 같은 형태로 나열 |
| GET | `/mine` | JWT | — | 호출자가 (기본 게시자 또는 공동 게시자로) 게시한 자료를 모든 상태로 최신순 나열하며, 각각 `hasPendingSubmission` 포함 |
| GET | `/:id` | Public | — | 자료 하나를 `version`(승인된 제출 수), `hasPendingSubmission`, 그리고 곡이면 `detail`의 곡 필드와 함께 가져옴. 토큰은 선택 사항: 토큰이 있으면 응답에 `mySaved`가 더해지며, 자료의 게시자와 Server.Admin은 `pending` 또는 `unpublished` 상태에서도 읽을 수 있음(그 밖의 사람은 404). `removed` 자료는 `{ removedReason }`과 함께 410을 반환 |
| GET | `/:id/history` | Public | — | 자료의 승인된 제출 타임라인을 오래된 순으로: `[{ submissionId, submittedBy, submittedByName, submittedAt, approvedAt, note, filesChanged, fieldsChanged }]`. 자료가 없거나 아직 `pending`이면 404 |
| GET | `/:id/editable` | JWT | — | 편집을 시작할 스냅샷으로, 제출의 `payload` 형태: `{ name, description, tags, language, license, detail }`. `pending` 또는 `removed` 자료는 404. `unpublished` 자료는 게시자와 검토자에게만 반환 |
| POST | `/:id/download` | Public | — | 다운로드를 집계(IP 주소당 하루에 최대 한 번)하고 `{ url, downloadCount }`를 반환. 여기서 `url`은 자료의 `content` 파일 공개 URL. `content` 파일이 없는 자료는 `{ downloadCount }`만 반환. 게시되지 않았으면 404 |
| POST | `/:id/files/:name/download` | Public | — | 같은 방식으로 다운로드를 집계하고, 살아 있는 파일 하나에 대해 `{ url, downloadCount }`를 반환. `:name`은 저장된 파일 이름(슬래시는 URL 인코딩) 또는 기본 이름만 가능. 자료가 게시되지 않았거나 그런 파일이 없으면 404 |
| POST | `/:id/unpublish` | JWT | Asset publisher | 호출자 본인의 자료를 숨김: `published`가 `unpublished`로 바뀌며, 파일과 이력은 유지됨. `{ status: "unpublished" }`를 반환. 자료가 없거나 호출자가 게시자가 아니면 404; 자료가 `published` 상태가 아니면 400 |
| POST | `/:id/republish` | JWT | Asset publisher | 호출자 본인의 자료를 되돌림: `unpublished`가 `published`로 바뀜. `{ status: "published" }`를 반환. 404와 400은 unpublish와 같음 |
| PUT | `/:id/saved` | JWT | — | 게시된 자료를 호출자를 위해 저장하거나 저장 취소. 본문: `{ saved }`(불리언). `{ saved }`를 반환. 게시되지 않았으면 404 |

## 작가 {#authors}

기본 경로: `/commons/authors`

작가는 작사가의 공개 페이지입니다. 사용자는 자기 계정에 연결된 작가 페이지를 편집할 수 있습니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/mine` | JWT | — | 호출자에게 연결된 작가 페이지: `{ id, name, bio, portraitUrl, links, supportLinks }`. 호출자에게 없으면 `{}`를 반환 |
| GET | `/by-name?name=` | Public | — | 정확히 같은 이름을 가진 작성자 페이지로, `/mine`과 같은 형태. 없으면 `{}` 반환 |
| GET | `/:id` | Public | — | 작가 페이지와 `songs`(작가의 게시된 곡을 `[{ id, title, year, language, license }]`로). 작가가 없으면 404 |
| PUT | `/mine` | JWT | — | 호출자의 `bio`와 `links`를 교체. 본문: `{ bio, links, supportLinks }`. `bio`는 최대 2,000자이며, `links`와 `supportLinks`는 `http` 또는 `https` URL을 가진 `{ label, url }` 항목을 최대 5개까지 담은 목록. 저장된 항목을 유지하려면 `supportLinks`를 빼세요. 저장된 페이지를 반환. 검증 오류는 400; 호출자에게 연결된 작가 페이지가 없으면 404 |

## 제출 {#submissions}

기본 경로: `/commons/submissions`

제출은 자료 하나에 대한 제안 하나입니다. 새 자료이거나, 게시자 또는 다른 누군가가 만든 게시된 자료의 변경입니다. 제출의 `type`은 `new`, `translation`, `arrangement`, `correction`, `additionalFile`, `recording`, `removal` 중 하나이며, `payload.type`에서 가져오거나 추론합니다. 코드가 구현하는 수명 주기는 다음과 같습니다.

1. **임시본(Draft).** `POST /`는 제출을 `draft`로 만듭니다. 새 자료라면 호출자를 게시자로 하여 자료도 `pending`으로 만듭니다. `PUT /:id`는 임시본을 편집합니다.
2. **파일 업로드.** 각 파일은 자료 유형에서 그 역할에 맞는 관례적 이름을 가져야 합니다. 예를 들어 `demoAudio.mp3` 또는 `tune.abc`. 이름과 함께 `POST /:id/postUrl`을 호출하세요. 서버가 S3 저장소를 쓰면 응답은 사전 서명된 양식 게시(presigned form post)이므로, `fields`와 파일을 `url`로 보낸 뒤 `POST /:id/files`(`name`, `sizeBytes`, `contentHash`)로 파일을 기록합니다. 서버가 디스크에 파일을 저장하면 응답은 `authRequired: true`인 `POST /:id/upload/:name`을 가리킵니다. 같은 multipart 양식을 베어러 토큰과 함께 그곳으로 보내면, API가 한 단계로 저장하고 기록합니다. 1MB 이하의 파일은 둘 다 건너뛰고 `POST /:id/files`에 `base64`로 인라인하여 보낼 수 있습니다. 업로드된 파일은 승인 전까지 비공개로 남습니다.
3. **제출.** `POST /:id/submit`은 자료 유형에 맞춰 페이로드와 파일을 검증하고 제출을 `pending`으로 옮깁니다. 자료마다 대기 중인 제출은 하나만 허용되며, 사용자는 동시에 5개까지 대기시킬 수 있고, 새 자료를 만드는 제출(`new`, `translation`, `arrangement`)은 사용자당 총 20건까지 보낼 수 있습니다. 서버가 그 사용자에게 다른 한도를 정한 경우는 예외입니다.
4. **검토.** 검토자는 승인, 변경 요청 또는 거부를 할 수 있습니다([관리 (검토)](#admin-moderation) 참고). 승인하면 `approved`로 설정되고, 제안된 필드와 파일이 실제 반영되며 자료가 게시됩니다. 승인된 `removal`은 대신 자료를 게시 취소하며, 게시 취소된 자료에 대한 편집은 게시 취소 상태를 유지합니다. 변경 요청은 제출을 `draft`로 되돌리고, 검토자의 메모는 `reviewNote`에 남으며, 파일은 그대로 유지되어 다시 편집하고 제출할 수 있습니다. 거부하면 `rejected`로 설정되고 제안된 파일을 삭제하며, 한 번도 게시된 적이 없었다면 자료도 함께 삭제합니다.
5. **철회.** `POST /:id/withdraw`는 대기 중인 제출을 다시 `draft`로 되돌리고, `DELETE /:id`는 임시본을 버립니다. `withdrawn` 상태는 내려간 자료의 열린 제출에 대해 시스템만 설정합니다.

제출자는 제출이 접수되거나, 승인되거나, 변경을 위해 되돌아오거나, 거부될 때 이메일을 받습니다. 야간 작업은 14일보다 오래 전에 만들어진 임시본을 삭제합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/mine?status=` | JWT | — | 호출자의 제출을 최신순으로 나열하며, `status`로 필터링할 수 있음. 각 행에는 자료의 `assetType`, `assetName`, `assetStatus`와, `isNewAsset`, `isThirdParty`(호출자가 자료의 게시자 중 한 명이 아님)가 추가됨 |
| GET | `/licenses` | JWT | — | 자료 유형의 표준 목록 위에 호출자에게 부여된 라이선스 ID를 문자열 배열로 반환(호출자에게 부여된 것이 없으면 `[]`) |
| GET | `/:id` | JWT | Submitter or reviewer | 모든 상태의 제출을 가져오며, `submittedByName`, 자료의 `assetType`, `assetName`, `assetStatus`, `isNewAsset`, `isThirdParty`, `files`(제안된 파일, 각각 2시간 동안 유효한 서명된 `url` 포함, 단 삭제를 제안한 경우는 제외), `live`(현재 자료, `files`, `fileUrls`, 편집 가능한 `payload` 포함)를 함께 반환. 존재하지 않거나 다른 사람의 것이면 404 |
| GET | `/:id/preview?token=` | Public | — | `GET /:id`와 같은 페이로드이며, 검토 화면에 내장된 제품 미리 보기용으로 세션을 보내지 않음. `GET /commons/admin/submissions/:id`가 반환하는 `previewUrl`의 서명된 `token`이 필요함(2시간 동안 유효). 유효한 토큰이 없으면 404 |
| POST | `/` | JWT | — | 임시본 시작. 새 자료라면 본문: `{ assetType, payload, note }`, 기존 자료의 변경을 제안한다면 `{ assetId, payload, note }`. `payload`는 `{ name, description, tags, language, license, type, detail }`이며, `detail`에는 자료 유형의 고유 필드가 들어감. `{ submissionId, assetId, status: "draft" }`를 반환. `assetId`도 알려진 `assetType`도 보내지 않으면 400; 자료가 없거나 삭제되었으면 404 |
| PUT | `/:id` | JWT | Submitter or reviewer | 임시본을 업데이트. 본문: `{ payload, note }`. 보내진 `payload`는 저장된 페이로드를 통째로 대체함. 204를 반환. 제출이 `draft`가 아니면 400 |
| POST | `/:id/postUrl` | JWT | Submitter or reviewer | 임시본의 파일 하나에 대한 업로드 안내를 가져옴. 본문: `{ name, contentType }`. `name`은 자료 유형이 받는 파일 이름이어야 함(그 밖에는 400). `{ url, fields, method: "POST" }`를 반환. S3 저장소에서는 1시간 뒤 만료되며 그 파일의 크기 한도를 적용하는 사전 서명된 양식 게시이고, 디스크 저장소에서는 `upload/:name` URL과 `authRequired: true`. 제출이 `draft`가 아니면 400 |
| POST | `/:id/upload/:name` | JWT | Submitter or reviewer | 임시본의 파일 하나를 API로 업로드. 단일 `file` 필드가 있는 multipart 양식 데이터이며, 최대 50MB(그 이상이면 413). 파일을 대기 상태로 저장하고 기록한 뒤 파일 기록을 반환. `file`이 없거나 비어 있거나, `:name`을 자료 유형이 받지 않거나, 제출이 `draft`가 아니면 400 |
| POST | `/:id/files` | JWT | Submitter or reviewer | 임시본에 제안된 파일을 기록. 본문: 사전 서명된 업로드 후에는 `{ name, sizeBytes, contentHash }`, 살아 있는 파일의 삭제를 제안하려면 `{ name, action: "remove" }`, 인라인으로 업로드하려면 `{ name, contentType, base64 }`(1MB 한도). 같은 이름의 살아 있는 파일이 있으면 저장되는 `action`은 `replace`, 그 밖에는 `add`. `{ id, assetId, submissionId, name, action, sizeBytes, contentHash, uploadedBy }` 형태의 파일 기록을 반환. 자료 유형이 받지 않는 이름, 살아 있지 않은 파일의 삭제, 또는 `draft`가 아닌 제출에는 400 |
| POST | `/:id/submit` | JWT | Submitter or reviewer | 임시본을 검토에 보냄: `draft`가 `pending`이 됨. `{ status: "pending" }`을 반환. `errors`에 모든 검증 문제를 나열하며 400(필수 필드, 라이선스, 확인 진술, 파일 규칙, 업로드되지 않은 기록된 파일); 같은 파일이 다른 자료에 이미 게시되었거나 같은 자료의 다른 제출이 대기 중이면 409; 제출자가 이미 대기 중인 제출을 5개 가졌거나 새 자료 한도에 도달하면 429 |
| POST | `/:id/withdraw` | JWT | Submitter or reviewer | 대기 중인 제출을 편집하거나 삭제할 수 있도록 `draft`로 되돌림. `{ status: "draft" }`를 반환. `pending`이 아니면 400 |
| DELETE | `/:id/files/:name` | JWT | Submitter or reviewer | 임시본에서 제안된 파일을 뺌. 기록과 대기 중인 업로드 모두를 제거. 204를 반환. 제출이 `draft`가 아니면 400 |
| DELETE | `/:id` | JWT | Submitter or reviewer | 임시본과 그 제안된 파일을 삭제. 자료가 한 번도 게시된 적이 없고 열린 다른 제출도 없다면 자료도 삭제됨. 204를 반환. 제출이 `draft`가 아니면 400 |

## 보고 {#reports}

기본 경로: `/commons/reports`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| POST | `/` | Public | — | 자료실 콘텐츠에 대한 보고를 접수. 토큰은 선택 사항. 본문: `{ contentText, details, reason, assetId, name, email, signature, reporterRole }`. `contentText`(신고 대상)와 `details`는 필수. `reason`은 `copyright`(기본값), `ai`, `policy`, `quality`, `other` 중 하나이며, 저작권 보고는 `name`, `email`, `signature`, `reporterRole`도 필요함. 로그인한 호출자가 `reporterRole: "writer"`를 보내면 작가 요청을 접수하는 것이며, 이때는 `assetId`와 `details`만 필요하고, `other`를 보내지 않는 한 `reason`은 `copyright`. `{ id }`를 반환하며 보고자의 주소로 확인 이메일을 보냄. 필수 필드가 없으면 400; 한 IP 주소 또는 한 이메일에서 한 시간에 3건을 넘으면 429(API가 `dev` 환경에서 실행될 때는 적용되지 않음) |

서버 관리자는 아래의 관리 경로를 통해 보고를 조회하고, 맡고, 해결합니다.

## 관리 (검토) {#admin-moderation}

기본 경로: `/commons/admin`

B1Admin의 서버 관리 페이지에 있는 Commons 탭 뒤의 검토 API입니다. 행은 그 화면의 구성을 따라 묶여 있습니다. 검토 대기열, 보고, 자료, 유지 관리 순입니다. Reviewer와 Server.Admin의 의미와 이 경로 중 일부가 Public인 이유는 [인증과 접근](#authentication-and-access)을 참고하세요.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/status` | Public | — | 401을 유발하지 않고 클라이언트가 어떤 관리 도구를 보여 줄지 알려 줌. 익명 호출자와 일반 사용자에게는 `{ admin: false, musicEditor: false }`를, 서버 관리자나 음악 편집자에게는 `{ admin, musicEditor, pendingCount }`를 반환 |
| GET | `/types` | Public | — | 자료 유형 레지스트리: `[{ key, label, product, productLabel, hasPreview }]` |
| GET | `/submissions?status=&product=&assetType=&page=` | JWT | Reviewer | 모든 자료 유형에 걸친 검토 대기열: `status`(기본값 `pending`)의 제출을 검토 우선순위 점수가 가장 높은 순, 그다음 가장 오래된 순으로, 페이지당 100건. `product` 또는 `assetType`으로 필터링. 행에서는 `payload`를 빼고 `typeLabel`, `productLabel`, `submittedByName`, `publisherName`, `submitterStats`(`{ total, approved }`), `isNewAsset`, `isThirdParty`, `filesChanged`, `qualityDetail`, `rightsFlag`, `possibleDuplicate`를 추가하며, 곡이면 `song` 요약도 포함 |
| GET | `/submissions/:id` | JWT | Reviewer | 제출 하나의 검토 상세: 제안된 `files`(서명된 URL)가 있는 제출, `live` 자료(`files`, `fileUrls`, `payload`, `contributors`), 현재 버전과 비교한 `diff`(`{ fields, files }`), `qualityDetail`, `submitterStats`, 자료 유형의 `detailFields`와 `attestations`, 그리고 유형에 제품 미리 보기가 있으면 `previewUrl`. 제출이나 그 자료가 없으면 404 |
| POST | `/submissions/:id/approve` | JWT | Reviewer | 대기 중인 제출을 승인하고 게시. 선택적 본문: `{ note, declineFiles }`, 여기서 `declineFiles`는 제외할 제안된 파일을 지정하는 `[{ name, reason }]`. `{ status: "approved", assetId, declined }`를 반환. 제출이 `pending`이 아니거나, 자료가 삭제되었거나, `declineFiles`가 잘못되면 400; 음악 편집자가 권리 변경을 승인하면 403 |
| POST | `/submissions/:id/request-changes` | JWT | Reviewer | 대기 중인 제출을 제출자에게 메모와 함께 `draft`로 되돌림. 본문: `{ note }`(필수; 앞의 500자만 보관). 아무것도 게시하거나 버리지 않음. `{ status: "draft" }`를 반환. 메모가 없으면 400; 알 수 없는 제출이면 404; 제출이 `pending`이 아니면 409 |
| POST | `/submissions/:id/reject` | JWT | Reviewer | 대기 중인 제출을 거부. 본문: `{ reason, note }`, 둘 다 필수; `reason`은 `quality`, `duplicate`, `licensing`, `ccli`, `ai`, `offtopic`, `incomplete`, `other` 중 하나. 제안된 파일을 삭제하고, 한 번도 게시된 적이 없다면 자료도 삭제. `{ status: "rejected" }`를 반환. 필드가 빠졌거나 제출이 `pending`이 아니면 400 |
| GET | `/pending-files/:submissionId/:name?exp=&sig=` | Public | — | 토큰을 보내지 않는 검토 플레이어와 이미지 태그에 대기 중인 업로드 파일 하나를 제공. 서명된 파일 `url`(서버가 디스크에 파일을 저장할 때 발급되며 2시간 동안 유효)의 `exp`와 `sig` 값으로만 작동하며, 제출이 `draft` 또는 `pending`인 동안에만 작동. 그 밖에는 404 |
| GET | `/reports?status=&reason=` | JWT | Server.Admin | 보고를 가장 오래된 순으로 나열. `status`(`open`, `reviewing`, `resolved`)와 `reason`으로 필터링할 수 있음. 각 행에 연결된 자료의 `assetName`과 `assetStatus`가 추가됨 |
| POST | `/reports/:id/claim` | JWT | Server.Admin | 열린 보고를 맡음: `open`이 `reviewing`이 되고 호출자가 `reviewedBy`로 설정됨. `{ status: "reviewing" }`을 반환. 보고가 `open`이 아니면 400 |
| POST | `/reports/:id/resolve` | JWT | Server.Admin | 보고를 해결. 본문: `{ resolution, action, note }`. `resolution`은 `upheld`, `dismissed`, `duplicate` 중 하나이고, `action`은 `none`(기본값), `unpublish`, `remove` 중 하나이며 연결된 자료에 적용됨. 보고자에게 이메일을 보내며, 자료가 내려간 경우 자료의 게시자에게도 보냄. `{ status: "resolved" }`를 반환. 알 수 없는 값, 이미 해결된 보고, 또는 연결된 자료가 없는 보고에 대한 조치는 400 |
| GET | `/assets?q=&status=&assetType=&page=` | JWT | Server.Admin | 모든 상태의 자료를 최근 수정순으로 둘러보기, 페이지당 100건. `q`는 이름의 일부 또는 정확한 자료 ID와 일치. 각 행에 `publishers`(`[{ id, name }]`), `publisherName`, `typeLabel`이 추가됨 |
| POST | `/assets/:id/publishers` | JWT | Server.Admin | 자료의 게시자를 교체. 본문: `{ userIds }`, 사용자 ID를 최대 20개까지 담은 목록. 첫 번째가 기본 게시자가 되고 나머지는 공동 게시자가 됨. `{ publishers: [{ id, name }] }`를 반환. 목록 형식이 잘못되면 400 |
| POST | `/assets/:id/unpublish` | JWT | Server.Admin | 게시된 자료를 숨김: `published`가 이유 `policy`와 함께 `unpublished`가 되며, 파일과 이력은 유지됨. `{ status: "unpublished" }`를 반환. `published`가 아니면 400 |
| POST | `/assets/:id/republish` | JWT | Server.Admin | 게시 취소된 자료를 되돌림: `unpublished`가 `published`가 됨. `{ status: "published" }`를 반환. `unpublished`가 아니면 400 |
| POST | `/assets/:id/remove` | JWT | Server.Admin | 자료를 영구히 내림. 본문: `{ reason }`, `copyright` 또는 `policy`. 파일을 삭제하고, 열린 제출을 `withdrawn`으로 표시하며, 상태를 `removed`로 설정. ID는 유지되므로 `GET /commons/assets/:id`는 이유와 함께 410을 반환. `{ status: "removed" }`를 반환. 다른 이유이거나 이미 삭제된 자료이면 400 |
| POST | `/assets/:id/feature` | JWT | Server.Admin | 자료의 `featured` 플래그를 전환. 새 값을 담은 `{ featured }`를 반환 |
| GET | `/authors?q=` | JWT | Server.Admin | 이름으로 작성자 검색: `[{ id, name, userId, userName }]`, 여기서 `userId`는 연결된 계정 또는 null. `q`는 최소 2자 필요, 아니면 `[]` |
| POST | `/authors/link` | JWT | Server.Admin | 작성자에 계정을 연결하여 해당 사람이 작성자 페이지를 편집할 수 있게 하거나, 연결을 해제. 본문: `{ name, userId }`, 연결 해제 시 `userId: null`. `{ id, name, userId, userName }`을 반환. 이름이 없거나 id 형식이 잘못되면 `400`, 작성자나 계정을 찾을 수 없으면 `404`, 연결이 기존 연결과 충돌하면 `409` |
| POST | `/songs/:id/listen` | JWT | Reviewer | 곡의 청취 게이트 기록. 본문: `{ keys }`, `G`, `Bb`, `F#m` 같은 키 이름을 최대 12개까지 담은 목록. 키가 게시된 모든 키를 포함하고 곡이 악보, 코드, 슬라이드를 제공하면 곡은 `sunday-ready`가 됨. 빈 목록이면 기록을 지우고 계산된 등급을 복원. 곡의 상세 정보를 반환. 목록이 잘못되면 400; 곡이 없거나 삭제되었으면 404 |
| POST | `/sync-audio` | JWT | Server.Admin | 유지 보수용이며 본문이 없음. 이미 등록된 오디오 출력이 있는 게시된 곡마다, 저장소의 곡 `output/audio` 폴더를 나열하고, 기록이 없는 `.zip` 또는 `.m4a` 파일을 등록함. `{ scanned, added }`를 반환 |
| POST | `/sync-output` | JWT | Server.Admin | 콘텐츠 파이프라인의 게시 작업이 곡의 생성된 파일을 업로드한 뒤 사용하는 용도. 본문: `{ ids }`, 곡 ID 1~20개(그 밖에는 400). 각 곡에 대해 패키지의 `output/` 폴더에서 찾은 생성 파일을 등록하고, 사라진 생성 파일의 기록은 제거하며, 그 파일에서 `scoreSource`, `confidence`, `singTimeSeconds`와 비어 있는 `bpm` 또는 `songKey`를 채움. 곡 ID에서 `{ added, removed }`로 가는 맵을 반환하며, 읽을 패키지가 없는 곡은 `null`. 곡의 생성 파일이 처음 등록되면 제출자는 승인 때 보류되었던 승인 이메일을 받음 |
| POST | `/score-missing` | JWT | Server.Admin | 유지 보수용이며 본문이 없음. 품질 점수가 없거나 완성도 휴리스틱 점수만 있는 곡 최대 8개에 LLM 품질 채점기를 실행하고, 결과를 검토자만 보는 검토 우선순위 점수로 저장. `{ scored, remaining }`을 반환. `remaining`이 1이면 기다리는 곡이 더 있으므로 0이 될 때까지 호출을 반복. 서버에 LLM API 키가 설정되지 않았으면 503 |

세 가지 유지 보수 경로는 데이터를 고치거나 채우는 용도이며 일반 검토 업무에는 포함되지 않습니다. 서버 관리자만 실행할 수 있으며, 음악 편집자는 `403`을 받습니다. API 안의 어떤 것도 `sync-audio`나 `score-missing`을 정기적으로 호출하지 않으며, 둘 다 반복해도 안전합니다. `sync-output`도 호출 없이 실행됩니다. 타이머가 지난 7일 안에 승인된 게시된 곡에 대해 30분마다 같은 동기화를 적용합니다.

## 관련 문서

- [Content Commons](../../architecture/commons.md) — 자료 데이터 모델, 제출 수명 주기, 검토가 있는 곳
- [엔드포인트 참고](./index.md) — 기본 URL, 요청 규칙, 모듈 인덱스
- [인증 및 권한](./authentication.md) — 로그인 흐름, JWT, 권한 모델
- [WorshipCommons 개요](../../../worship-commons/index.md) — 교회와 작가에게 자료실이 어떻게 보이는지
