---
title: "콘텐츠 Commons"
description: "여러 제품에서 사용자가 제출한 찬양, 레슨, 템플릿이 B1 Admin의 Server Admin에 있는 공유 검토 대기열을 거쳐 제출부터 게시까지 어떻게 이동하는지 설명합니다."
---

# Content Commons — 공유 자산 라이브러리 및 검토

여러 제품에서 공유되는 사용자 제출 콘텐츠(WorshipCommons 찬양, Lessons.church 레슨, FreeShow 템플릿, B1 웹사이트 템플릿)는 제품별 검토 절차 대신 하나의 검토 대기열을 거칩니다. 이 페이지에서는 제출과 승인의 전체 수명 주기, 공유 자산 데이터 모델, 그리고 검토 기능이 어디에 있는지를 다룹니다.

## 자산 핵심 구조

제품에 관계없이 모든 Commons 항목은 다음 두 테이블에 저장됩니다:

- **`assets`** — 공개 식별 행입니다. `status`: `pending` | `published` | `unpublished` | `removed`. 유형별 데이터(찬양 세부 정보, 작성자)는 `assetId`로 연결된 보조 테이블에 있습니다.
- **`assetFiles`** — 자산에 첨부된 모든 파일(오디오, 이미지, 문서)입니다. 개별 콘텐츠 테이블에 있던 예전 `path`와 쉼표로 구분된 `files` 열을 대체합니다.
- **`submissions`** — 검토의 단위입니다. 수명 주기: `draft → pending → approved | rejected | withdrawn`. 제출은 완전히 새로운 자산일 수도 있고, 이미 게시된 자산에 대한 수정일 수도 있습니다(원작자 또는 제3자가 수정).

제출을 승인하면 제품별 **게시 훅**(`Api/src/modules/commons/helpers/publishHooks/`, 예: `song.ts`)이 실행되어, 제출 내용을 해당 제품의 고유 레코드로 펼칩니다.

## 제출 흐름

`CommonsSubmissionController`(`Api/src/modules/commons/`)는 최종 사용자용 API입니다. 초안 만들기, 파일 사전 서명 및 첨부, 검토를 위한 제출, 철회를 할 수 있습니다. 실제 클라이언트는 외부 제작 사이트(WorshipCommons 사이트, Lessons.church, FreeShow, B1 웹사이트 템플릿 갤러리)이며, B1Admin은 아닙니다.

## 교회 쪽 활용

검토 외에도 B1Admin은 Commons 핵심 구조를 직접 읽습니다. Serving → Songs의 "Add Song" 검색은 기존 외부 찬양 데이터베이스와 함께 게시된 모든 WorshipCommons 찬양을 포함하며, 각 찬양에는 신뢰도 배지(주일 준비 완료 찬양은 아래의 청취 게이트를 통과한 찬양입니다)와 라이선스 배지가 표시됩니다. 하나를 선택하면 악보가 새 편곡으로 복사되고, 새 `SongDetail`은 `songDetailLinks`를 통해 원본과 연결됩니다. 이것은 개별 교회의 B1Admin이 직원 전용 Server Admin 도구를 거치지 않고 Commons 데이터에 직접 접근하는 유일한 경로입니다. 교회용 설명은 지원 문서의 [WorshipCommons의 무료 찬양](/docs/b1-admin/serving/songs#free-songs-from-worshipcommons) 섹션을 참고하세요.

## 검토 대기열

대기열은 **B1Admin → Server Admin → Commons**(`B1Admin/src/serverAdmin/components/CommonsTab.tsx`)에 있으며, `Permissions.server.admin` 권한으로 접근이 제한됩니다. 이 권한은 같은 페이지에서 Churches/Impersonate/Jobs를 제한하는 것과 동일합니다. 이것은 ChurchApps 직원 전용 내부 도구이며, 개별 교회는 볼 수 없습니다.

하위 탭은 세 가지입니다:

- **Queue** — 모든 제품의 대기 중인 제출을 모두 보여 주며, 제품/자산 유형별로 필터링할 수 있습니다. 각 행에는 새 자산, 작성자의 수정, 제3자의 수정을 나타내는 배지, 제출자의 승인 이력, 필드 및 파일 차이 요약, 경과 시간(72시간이 넘으면 표시)이 나타납니다. **Review**를 클릭하면 필드 단위 차이, 파일 미리 보기, 읽기 전용 제품 미리 보기가 포함된 서랍이 열립니다. **Approve**/**Reject**에는 키보드 단축키(j/k로 이동, a/r로 처리)를 쓸 수 있습니다.
- **Reports** — 게시된 자산에 대한 저작권 및 정책/품질 신고입니다. 두 개의 대기열과 처리 완료 기록으로 나뉩니다. 직원이 신고를 맡은 뒤, 처리 결과(upheld/dismissed/duplicate)와 조치(none/unpublish/remove)를 정해 처리합니다.
- **Assets** — 게시된 콘텐츠를 검색할 수 있는 브라우저이며, 자산별 작업을 제공합니다: feature, unpublish/republish, 또는 remove(사유: copyright/policy). 찬양의 경우 여기의 **청취 게이트**를 통해 찬양이 "주일 준비 완료" 상태가 됩니다. 직원이 게시된 모든 조성을 끝까지 들어 보고 악보, 코드, 슬라이드가 모두 있는지 확인하면 표시합니다.

`/commons/admin/*` 아래의 모든 엔드포인트(`CommonsAdminController.ts`)는 서버 관리자 권한을 각각 다시 확인합니다.

:::info
이 설계는 의도적으로 하나의 대기열만 둡니다. WorshipCommons 자체의 `/admin` 검토 UI는 폐지되었고, 모든 제품의 제출은 B1Admin의 Server Admin 도구를 통해 처리됩니다.
:::

## 범위

Api(commons 모듈), B1Admin(Server Admin), 그리고 외부 제작 사이트인 WorshipCommons, Lessons.church, FreeShow, B1 웹사이트 빌더 템플릿입니다.
