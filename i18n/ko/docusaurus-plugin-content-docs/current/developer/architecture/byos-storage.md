---
title: "직접 가져오는 저장소(BYOS)"
description: "B1 Admin에서 자신의 Google Drive, Dropbox, OneDrive 또는 S3 호환 버킷을 연결하면 교회 파일 업로드가 플랫폼의 100MB 제한을 건너뜁니다."
---

# 직접 가져오는 저장소 (BYOS)

교회는 약 100MB의 무료 호스팅 파일 저장 공간을 받습니다(`/content/files` 화면: 웹사이트 파일, 그룹 자료). BYOS를 사용하면 교회가 자체 클라우드 저장소를 연결할 수 있습니다. **Google Drive, Dropbox, OneDrive, 또는 S3 호환 버킷(AWS S3, Cloudflare R2, Backblaze B2)** 중 무엇이든 가능하며, 새 업로드는 플랫폼 상한 없이 교회 자신의 계정에 저장됩니다. ChurchApps는 무료로 유지되며, 한도는 교회 자신의 계정이 정합니다.

## 제공업체 연결 지점 {#the-provider-seam}

BYOS는 [MinistryStuff](./ministrystuff.md)를 위해 만든 저장소 연결 지점을 재사용합니다. `content.storageProviders` 테이블을 바탕으로 `StorageResolver`가 교회별로 찾아 주는 `IStorageProvider`(`Packages/apihelper`)입니다. 교회 전체가 공유하는 싱글턴인 `churchapps`/`ministrystuff` 제공자와 달리, BYOS 제공자는 교회마다 자격 증명을 가지므로 `StorageResolver.forChurch`는 요청마다 교회의 행을 바탕으로 인스턴스를 만듭니다. 구현체는 리졸버 옆 `Api/src/modules/content/helpers/`에 있습니다: `GoogleDriveStorageProvider`, `DropboxStorageProvider`, `OneDriveStorageProvider`, `S3CompatibleStorageProvider`, 그리고 `ByosAuth`(OAuth 토큰 교환과 단일 진행(single-flight) 갱신 — Dropbox는 갱신 토큰을 교체하므로, `ProviderProxyController`와 같은 방식으로 갱신 요청을 중복 제거합니다).

`storageProviders`에는 자격 증명이 들어 있습니다: `accessToken`/`refreshToken`/`tokenExpiresAt`(암호화됨, OAuth 세 가지 값) 또는 `apiKey`/`apiSecret` + `settings` JSON(`{endpoint, region, bucket, publicBase}`, S3). 토큰은 클라이언트에 전달되지 않습니다. `GET /content/storage/providers`는 비밀 값을 가리고 `connected` 불리언을 반환합니다.

## 업로드 흐름 {#upload-flow}

이전과 같은 3단계 계약이며, 사전 서명(presign) 형식이 확장되었습니다. `POST /content/files/postUrl`은 `PresignedPostData`를 반환하며, 이제 선택적으로 `method`, `rawBody`, `headers`, `chunkSize`, `externalIdField`를 포함합니다:

| 제공자 | 사전 서명 | 클라이언트가 바이트를 보내는 방식 |
|---|---|---|
| churchapps(기본값) | S3 사전 서명 POST | multipart form(레거시) |
| Google Drive | 재개 가능한 업로드 세션(`drive.file` 범위) | 세션 URI로 단일 PUT |
| Dropbox | `files/get_temporary_upload_link`(4시간) | 원시(raw) POST |
| OneDrive | `createUploadSession`(approot) | 청크 단위 PUT(20MiB, Graph 320KiB 배수) |
| S3 호환 | 사전 서명 PUT(B2에는 POST 정책이 없음) | 원시(raw) PUT |

`FileHelper.uploadPresignedFile`(`@churchapps/helpers`)이 모든 형식을 처리하며, 응답에 제공자 파일 ID가 있으면(Drive) 그 ID를 반환합니다. 클라이언트는 이를 `POST /content/files` 등록에 `externalId`로 전달하며, `files.provider`와 `files.externalId`는 바이트가 저장된 위치를 기록합니다(Drive 파일 ID, 그 밖의 제공자는 경로). 100MB 할당량 검사는 확인된 제공자가 `churchapps`일 때만 적용됩니다.

## 공개 다운로드 {#public-downloads}

일반 클라우드 저장소는 직접 링크로 연결할 수 없으므로(Drive 링크는 할당량을 초과하면 차단되고, Dropbox/OneDrive 링크는 만료됨), OAuth 세 가지 값을 쓰는 경우 `contentPath`는 안정적인 Api 경로를 가리킵니다. `GET /content/files/download/:id`(익명)는 파일 행을 불러온 다음, 제공자의 `getDownloadUrl`(`webContentLink` / `get_temporary_link` / `@microsoft.graph.downloadUrl`)을 통해 수명이 짧은 직접 링크를 발급하고, 이를 30분 동안 메모리에 캐시한 뒤 `Cache-Control: max-age=300`과 함께 302 리디렉션합니다. 대역폭은 브라우저와 제공자 사이에서만 오가며, Api를 거치지 않습니다. S3 호환 저장소는 리디렉션을 완전히 건너뜁니다. `contentPath`가 안정적인 `publicBase + key` URL입니다(버킷이 공개 읽기와 CORS PUT을 허용해야 합니다).

삭제와 다운로드는 `files.provider`(`StorageResolver.forFile`)로 라우팅됩니다. 이 값이 없는 기존 행은 URL 접두사 라우팅으로 대체됩니다. BYOS 파일의 이름 변경은 DB에서만 처리됩니다(바이트는 이름이 아니라 `externalId`로 주소가 정해짐). 파일이 남아 있는 제공자를 연결 해제하면 행을 삭제하지 않고 비활성화하며, 토큰은 유지하여 다운로드와 삭제가 계속 작동하도록 합니다.

## 연결하기 (B1Admin → Settings → File Storage) {#connecting-b1admin--settings--file-storage}

OAuth 세 가지 값은 콘텐츠 제공자와 같은 릴레이 흐름을 사용합니다: 팝업 → 제공자 동의 → `{membershipApi}/oauth/relay/callback` → B1Admin이 릴레이 세션을 폴링 → `POST /content/storage/exchange`가 서버 쪽에서 코드를 토큰으로 교환합니다(클라이언트 비밀 값은 서버를 떠나지 않으며, Google은 `GOOGLE_DRIVE_CLIENT_SECRET`, OneDrive는 `ONEDRIVE_CLIENT_SECRET`을 사용하고, Dropbox는 PKCE 공개 클라이언트입니다). 클라이언트 ID는 `B1Admin/src/settings/components/byosProviders.ts`와 `Api .../ByosAuth.ts`에 있습니다. 범위(scope)는 의도적으로 최소한으로 둡니다. Google은 `drive.file`(앱이 만든 파일만 — 제한된 범위 검증 없음), OneDrive는 `Files.ReadWrite.AppFolder`, Dropbox는 앱 폴더 접근입니다. S3는 단순한 자격 증명 양식입니다.

범위 참고: BYOS는 `/content/files` 화면에만 적용됩니다. 갤러리 이미지, 썸네일, 로고, 사람 사진은 기본 제공자에 그대로 남습니다(작고, CDN으로 제공되며, 이미지 최적화가 되어 있기 때문입니다). 클라이언트는 교회의 BYOS 설정과 관계없이 업로드를 기본 churchapps 제공자에 고정하도록 `postUrl` 본문에 `platformStorage: true`를 보낼 수도 있습니다. FreeShow는 이 설정을 `files/group/{teamId}/current.zip` 동기화 상태에 사용합니다. 이 파일은 공개 콘텐츠 호스트에서 직접 읽히며, 파일 행으로 등록되지 않습니다.
