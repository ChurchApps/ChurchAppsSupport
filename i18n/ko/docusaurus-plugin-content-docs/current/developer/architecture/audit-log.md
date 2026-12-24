---
title: "감사 로그 및 실행 취소 가능한 배치"
description: "모든 모듈에 걸쳐 사용자 변경 내역을 기록하는 Api 감사 로그와, B1 Admin에서 가져오기 배치를 행 단위로 실행 취소하는 방법을 다룹니다."
---

# 감사 로그 및 실행 취소 가능한 배치

<div class="article-intro">

Api에서 사용자가 시작한 모든 변경 작업은 누가, 무엇을, 언제, 어디에서 했는지와 함께 모든 모듈에 걸쳐 기록됩니다. 컨트롤러마다 별도의 연결이 필요하지 않습니다. 그 위에는 배치 계층이 있습니다. 가져오기나 일괄 작업을 배치로 표시해 두면, 나중에 Planning Center 방식으로 행 단위로 **실행 취소**할 수 있습니다. 두 기능 모두 membership 데이터베이스의 단일 `auditLogs` 테이블에 저장되며, 하나의 지점인 `BaseController.actionWrapper`에서 전적으로 제어됩니다. 이 페이지에서는 감사 대상, 데이터가 저장되는 위치, 데이터 형태를 결정하는 성능상의 절충점, 그리고 교차 데이터베이스 트랜잭션 없이 실행 취소가 배치를 안전하게 되돌리는 방법을 설명합니다.

</div>

## 개요

```
every mutating request (POST/PUT/PATCH/DELETE)
        │
        ▼
BaseController.actionWrapper ──▶ derive {module, entityType, category, action}
        │                         from req.baseUrl + method  (AUDIT_REGISTRY = overrides/opt-outs only)
        │
        ├─ normal mode ─────────▶ run action ─▶ await AuditLogHelper.log(after-values)  ──┐
        │                                        (deletes also capture a before-image)     │
        │                                                                                  ▼
        └─ X-Batch-Id present ──▶ snapshot before-images (strict) ─▶ run action ─▶ audit rows tagged batchId
                                                                                           │
                                                                                           ▼
                                                             auditLogs  (membership DB, one table, all modules)
                                                                                           │
   POST /membership/batches/:id/undo ──▶ BatchUndoHelper ──▶ walk rows reverse, per entity ┘
                                          conflict guard → restore / delete / re-insert
```

이 기능의 모든 내용을 결정하는 구조적 사실은 두 가지입니다.

1. **컨트롤러 계층만 행위자를 알고 있습니다.** 리포지토리는 `AuthenticatedUser`를 전혀 받지 않으며, `au`는 컨트롤러만 보유합니다. 모든 모듈의 컨트롤러는 이미 `BaseController.actionWrapper`를 거치므로, 감사 기능은 바로 그곳에 연결됩니다. 어디에서도 리포지토리 시그니처를 바꿀 필요가 없습니다.
2. **테이블 하나가 모든 모듈을 담당합니다.** 헌금, 출석, 콘텐츠 등의 감사 행은 모두 `RepoManager.getRepos("membership")`을 통해 membership 데이터베이스의 `auditLogs`에 기록되며, membership이 아닌 컨트롤러에서 호출하더라도 마찬가지입니다. "Jane이 오늘 변경한 모든 내용"은 단일 쿼리로 조회할 수 있습니다.

## 감사 대상

감사는 **모든 라우트의 모든 변경 동작(mutating verb)에 대해 기본으로 켜져 있습니다**. `actionWrapper`는 라우트별 설정 없이도 요청으로부터 감사 필드를 유도합니다.

| 필드 | 유도 방식 |
|-------|--------------|
| `module` | `this.moduleName`(소유 모듈) |
| `entityType` | `req.baseUrl`의 마지막 세그먼트를 단수형으로 바꾼 값(예: `/membership/people` → `person`) |
| `category` | 기본값은 `entityType` |
| `action` | `POST /`는 `${entityType}_saved`, `DELETE /:id`는 `${entityType}_deleted`, 그 외에는 `${entityType}_${method}:${routePath}`입니다. 따라서 `task_post:/:id/move`처럼 CRUD가 아닌 하위 라우트도 자동으로 기록됩니다 |

`BaseController.AUDIT_REGISTRY`는 **재정의와 제외 설정에만** 사용됩니다. 허용 목록이 아닙니다. 이 레지스트리에 라우트를 등록하는 이유는 카테고리나 entityType의 이름을 바꾸기 위해서, `{ dbModule, table }`을 선언해 배치와 실행 취소를 지원하게 하기 위해서, 익명 변경을 감사하도록 `sensitive`로 표시하기 위해서, 또는 `optOut: true`로 감사를 끄기 위해서입니다.

**제외 목록**(원장을 가득 채울 수 있는 대량 쓰기 경로): attendance의 `visits` / `visitsessions` / `sessions` / `checkin`(주일 체크인 폭주)과 messaging의 `messages` / `connections` / `devices`(채팅과 접속 상태). 그 밖의 모든 항목은 기록됩니다.

**일괄 엔드포인트**(`people/bulk-delete`, `people/bulk-update`, `groupmembers/bulk-add`, `groupmembers/bulk-remove`)는 `BULK_ROUTES`에 등록되며, 변경된 id마다 **감사 행 하나**를 기록합니다. 따라서 10,000명을 가져오면 10,000개의 행이 생깁니다. 이처럼 엔티티 단위로 기록하기 때문에 배치를 실행 취소할 수 있습니다.

**익명 변경**(`actionWrapperAnon`: 익명 헌금, 익명 등록, 양식 제출)은 레지스트리에서 `sensitive`로 표시된 라우트에 대해서만 감사하며, 이때 `userId="anonymous"`와 클라이언트 IP가 함께 기록됩니다. 헌금 경로가 가장 먼저 나열되며, 이 경로는 실제로 회귀가 발생한 이력이 있습니다.

### 비밀 값 가리기와 크기 제한

`details` 페이로드를 저장하기 전에 `AuditLogHelper.capDetails()`가 그것에 `sanitizeAuditValue()`(`membership/helpers/AuditRedaction.ts`)를 실행합니다:

- **비밀 키는 가려집니다.** `isSensitiveName()`은 대소문자와 구분자를 무시하고 필드 이름을 비교하므로, `api_key`, `apiKey`, `API-KEY`는 같은 필드로 취급됩니다. 민감한 부분(`password`, `secret`, `token`, `credential`, `privatekey`, `accountnumber`, `cvv` 등)을 포함하거나, `authCode`나 `securityCode` 같은 코드로 끝나거나, 정확히 `pin`, `otp`, `auth`인 이름은 모두 `"[redacted]"`로 대체됩니다. 비밀을 담는 필드를 추가한다면 이 규칙에 맞게 이름을 짓거나 패턴을 확장하세요.
- **비밀 설정은 키로 가려집니다.** 설정 행은 `keyName`에 비밀의 이름을 적고 `value`에 그 값을 담으므로, `keyName`이 민감하면 `value`가 가려집니다.
- **계정 경로는 id만 기록합니다.** 비밀번호, 이메일, MFA 경로는 자동 행에서 빠지고 자체 보안 행을 기록하므로, 자격 증명이 일반 경로에 도달하지 않습니다.
- **이전 행도 정리됩니다.** 밤마다 실행되는 `scrubCredentials()` 작업이 그 규칙을 이전에 기록된 행에도 적용합니다. 실행 취소는 `[redacted]` 값을 다시 기록하지 않고 건너뜁니다.
- **큰 스칼라 값은 제거됩니다.** `data:` URI나 4KB를 넘는 문자열(base64 사진, 블롭)은 `"[stripped]"`가 됩니다.
- **너무 큰 행은 잘립니다.** 직렬화된 JSON이 약 64KB를 넘으면 전체 페이로드가 `{ truncated: true }`로 바뀝니다. 잘린 행도 볼 수는 있지만 **실행 취소는 할 수 없습니다**(복원할 변경 전후 이미지가 없기 때문입니다).

## 데이터가 저장되는 위치

**membership** 모듈이 소유하는 `auditLogs` 테이블 하나가 모든 모듈을 뒷받침합니다. 열은 `id, churchId, userId, category, action, entityType, entityId, details (JSON string), ipAddress, module, batchId, created`이며, 배치와 엔티티 기준으로 인덱스가 걸려 있습니다. `batches` 테이블도 이 옆에 있습니다. 다른 모든 교회 테이블과 마찬가지로 두 테이블 모두 교회 고유의 SQLite 파일에 있습니다([데이터베이스](../api/database.md) 참조). `module` 열은 여러 모듈에 존재하는 `entityType` 이름(`note`, `setting` 등)이 충돌하더라도 필터링할 수 있도록 존재합니다. 엔티티 인덱스는 엔티티별 이력과 실행 취소 충돌 검사를 모두 지원합니다.

교차 모듈 쓰기는 래퍼 내부에서 `RepoManager.getRepos("membership")`을 통해 이루어집니다. 순서는 의도적으로 정해져 있습니다. **본 쓰기가 먼저 커밋되고, 감사 삽입이 그다음**입니다. 일반 모드에서는 감사 삽입 실패가 무시됩니다(`console.error`, Sentry가 이를 수집합니다). 감사는 권고 기능이며 사용자의 요청을 절대 실패시켜서는 안 되기 때문입니다. **배치 모드에서는** 아래에서 설명하듯이 엄격하게 적용됩니다.

:::info 트리거, CDC, 모듈별 테이블을 쓰지 않는 이유
- **데이터베이스 트리거**는 행위자를 알지 못합니다(연결에 `au`가 없습니다). 또한 모든 교회 파일에 트리거 집합을 유지해야 합니다.
- **변경 데이터 캡처(CDC)**는 같은 행위자 식별 문제가 있는 대규모 인프라 프로젝트입니다.
- **모든 리포지토리에 `userId`를 전달하는 방식**은 컨트롤러 계층이 이미 가진 정보를 옮기기 위해 수백 개 파일을 수정하게 만듭니다.
- **모듈별 감사 테이블**은 배관 작업이 7배로 늘고, 교차 모듈 질문마다 여러 테이블을 조회해야 합니다. 컨트롤러 지점의 테이블 하나가 행위자를 기록하면서도 가장 적은 코드로 해결할 수 있는 설계입니다.
:::

## 성능 기준

일반 경로는 의도적으로 가볍게 유지되며, 비용은 그만한 가치가 있는 곳에서만 지불합니다.

- **일반 업데이트에는 쓰기 전 읽기가 없습니다.** 일반 저장은 이전 레코드를 **읽지 않습니다**. **제출된 변경 후 값**이 `details.after`에 저장되며, 이전 값에서 새 값으로의 차이는 *조회 시점*에 엔티티의 이전 감사 행과 비교해 UI가 재구성합니다. 조회할 때 쿼리가 한 번 실행되지만, 쓰기 시점의 비용은 없습니다. 출시 이후 한 번도 변경되지 않은 필드는 단순히 이전 값이 표시되지 않으며, 이는 허용 가능한 수준입니다.
- **삭제에는 변경 전 이미지가 남습니다.** `{ dbModule, table }`이 있는 레지스트리 라우트의 `DELETE /:id`는 먼저 행을 범용적으로 읽고 `details.before`에 저장합니다. 삭제는 드물게 일어나며, 변경 전 이미지가 포렌식 측면의 가치 전부입니다.
- **배치 모드는 체계적으로 쓰기 전 읽기를 하는 유일한 경우**이며, 옵트인 방식입니다. 일괄 작업이나 가져오기는 이미 비용이 크므로, N번의 스냅샷 읽기는 실행 취소의 대가입니다.
- **감사 삽입은 기다립니다(await).** `actionWrapper`는 로그 프로미스를 모은 뒤 반환하기 전에 `await Promise.allSettled(...)`를 호출합니다. 이것이 가장 중요한 불변 조건입니다. Lambda에서는 응답이 반환되는 순간 컨테이너가 **동결**되므로, 기다리지 않은 삽입은 소리 없이 사라집니다. 여기서 "fire and forget"은 *오류가 요청을 실패시키지 않는다*는 뜻이지, *기다리지 않는다*는 뜻이 아닙니다. 이미 준비된 membership 풀에서 삽입 한 번은 약 1~3ms입니다.

## 배치와 실행 취소

**배치**는 함께 검토하고 함께 되돌릴 수 있도록 여러 변경을 묶어 둔 것입니다. 배치를 여는 방법은 두 가지입니다.

- **명시적:** `POST /membership/batches { label, source }`가 `batchId`를 반환합니다. 클라이언트(B1Transfer, B1Admin 가져오기 UI)는 이후의 모든 저장/삭제 요청에 `X-Batch-Id: <id>`를 보냅니다. `POST /membership/batches/:id/complete`는 배치를 닫고 `itemCount`를 기록합니다.
- **암시적:** 네 개의 일괄 엔드포인트는 단일 요청 안에서 배치를 열고, 채우고, 완료합니다. 응답에 `batchId`를 돌려줍니다.

`batches` 테이블(membership DB): `id, churchId, userId, label, source, status (open|completed|undone|partial|failed), itemCount, created, completedAt, undoneAt`.

### 배치 모드는 엄격합니다

`X-Batch-Id`가 있으면 `actionWrapper`는 모든 보호 조건을 강화합니다(`writeBatchAuditRows`).

1. 배치가 존재하고, `open` 상태이며, `au.churchId`에 속해야 합니다. 그렇지 않으면 **403**입니다.
2. 라우트가 배치를 지원해야 합니다(레지스트리에 `{ dbModule, table }`이 있어야 함). 그렇지 않으면 **400**입니다.
3. 동작을 실행하기 전에, 영향을 받는 모든 id의 변경 전 이미지를 **한 번의** `WHERE id IN (...) AND churchId = ?` 쿼리로 읽습니다. 이 스냅샷 읽기가 실패하면 요청은 **500**으로 실패하고 동작은 실행되지 않습니다. 배치 모드는 실행 취소할 수 없는 원장을 소리 없이 만들어서는 안 되기 때문입니다. (반면 일반 모드는 최선을 다하는 방식이며 스냅샷 실패를 무시합니다.)
4. 동작이 성공하면, 엔티티마다 `batchId`, `details.before`, `details.after`와 함께 감사 행 하나를 기록합니다. 배치가 생성한 행에는 명시적인 **생성 표시**도 추가로 남깁니다.

### 실행 취소

`POST /membership/batches/:id/undo`(권한: 배치 생성자 또는 `Permissions.server.admin`). 배치가 `completed` 상태가 아니거나 **30일 실행 취소 기간**보다 오래되었으면 거부합니다. 그다음 `BatchUndoHelper.undo()`가 다음을 수행합니다.

1. 배치의 감사 행을 불러와 **`(module, entityType, entityId)`로 묶습니다.** 한 배치 안에서 여러 번 변경된 엔티티는 **한 번만** 실행 취소되며, 배치 이전의 실제 상태로 되돌아갑니다. 가장 이른 변경 전 이미지로 복원하거나, 배치가 생성한 엔티티라면 삭제합니다. 그래서 실행 취소는 각 행을 단순히 재현하지 않습니다. 배치 중간의 스냅샷을 복원하면 잘못된 결과가 되기 때문입니다.
2. 엔티티마다 **충돌 검사를 먼저** 실행합니다. `auditLog.hasLaterModification()`은 이 배치 밖에서 같은 `(module, entityType, entityId)`에 대한 *이후* 감사 항목이 있는지 확인합니다. 있다면 가져오기 이후에 편집된 엔티티이므로 **건너뛰고 보고합니다**. 덮어쓰지는 않습니다. 이 검사는 감사 로그 자체를 변경 감지기로 사용하므로, 어떤 테이블에도 `modifiedAt` 열이 필요하지 않습니다.
3. 기록된 작업에 따라 되돌립니다. `{ dbModule, table }`은 레지스트리에서 확인하고 범용 Kysely 쓰기를 사용합니다.
   - **생성됨** → 행을 완전히 삭제합니다.
   - **수정됨** → `details.before`를 다시 기록합니다.
   - **삭제됨** → `details.before`를 다시 삽입합니다(같은 id의 행이 다시 나타났다면 업데이트 후 삽입).
4. 각 되돌리기 작업도 그 자체로 감사됩니다(`action: "<entityType>_undone"`, `batchId` 없음. 실행 취소의 실행 취소는 범위 밖입니다).

작업 종류는 변경 전 이미지가 없는지로 추론하지 않고, 명시적인 **생성 표시**로 선택합니다. 정당하게 비어 있는 변경 전 이미지나 잘린 행을 생성으로 잘못 판단하면 안 되기 때문입니다.

결과 페이로드는 `{ restored, skippedConflicts: [...], failed: [...], status }`이며, 배치는 깔끔하게 끝나면 `undone`, 일부만 되돌려지면 `partial` 상태가 됩니다. **실행 취소 전체를 감싸는 트랜잭션은 없습니다.** 실행 취소는 행 단위로 최선을 다하는 방식입니다. Planning Center가 병합된 프로필에 대해 문서화한 것과 같은 제약입니다.

:::warning 부수 효과가 있는 엔티티에는 `onUndo` 훅이 필요합니다
`groupMember` 생성을 되돌릴 때는 `groupMemberHistory`("left")도 기록해야 합니다. 그렇지 않으면 이탈 분석이 소리 없이 깨지며, 이는 작업 공간 전반의 불변 조건입니다. 이런 엔티티는 `AUDIT_REGISTRY`에 `onUndo` 콜백을 등록합니다. 이 콜백은 되돌리기를 완전히 처리했을 때 `true`를 반환하며, 그러면 범용 경로를 건너뜁니다. `groupMembers`가 대표적인 예입니다. 명시적 경로에서는 행 id로, 일괄 엔드포인트에서는 `personId`로 키가 지정되며, 추가와 제거가 있을 때마다 이력도 함께 추적됩니다.
:::

## 소비자 화면

두 관리자 화면 모두 **진행 중**이며, 의도는 다음과 같습니다.

| 화면 | 저장소 | 목적 |
|---------|------|---------|
| **감사 로그 페이지** | B1Admin (ManageChurch → Audit Log) | 모듈/카테고리/사용자/엔티티로 필터링하고 변경 전후 차이를 표시합니다. 편집은 엔티티의 이전 항목과 비교해 차이를 계산하고, 삭제는 `details.before`에서 가져옵니다. `GET /membership/auditlogs`를 기반으로 하며, `Permissions.server.admin`으로 접근이 제한됩니다. |
| **배치 페이지** | B1Admin(같은 Settings 허브) | 상태와 개수가 있는 배치 목록, **View Results**(배치의 감사 행을 `GET /membership/batches/:id/results`로 표시), 건너뛴 충돌이나 실패 보고를 보여 주는 **Undo** 버튼. |
| **가져오기 배치** | B1Transfer | 배치를 열고, 일반 저장 호출에 `X-Batch-Id`를 보내며, 마지막에 완료합니다. 새 가져오기 엔드포인트 없이도 가져오기를 실행 취소할 수 있게 됩니다. 기존 `importKey`는 생성 전용 계보 표시로 남으며, 실행 취소에는 더 이상 사용되지 않습니다. |

## 회귀를 막아야 하는 주의사항

- **감사 삽입은 반드시 기다려야 합니다.** 기다리지 않은 `AuditLogHelper.log(...)`는 Lambda 동결 때문에 사라집니다. 프로미스를 모으고 반환하기 전에 `await Promise.allSettled`를 호출하세요.
- **Kysely는 `.set()`/`.values()`에서 `undefined`를 제거합니다.** 복원할 때 지워진 열이 손대지 않은 채 남을 수 있습니다. `BatchUndoHelper`는 값이 없는 모든 필드를 명시적인 `null`로 바꿉니다(`nullify`). "더 빠른" 직접 쓰기를 위해 이를 우회하지 마세요.
- **보관 기간은 실행 취소 기간보다 훨씬 길게 유지해야 합니다.** `AuditLogRepo.deleteOld()`는 매일 밤 타이머에서 실행되며, 기본 보관 기간은 365일입니다. 실행 취소 기간은 30일입니다. 보관 기간이 실행 취소 기간에 가까워지면, 열린 배치의 실행 취소 원장이 그 배치의 밑에서 삭제됩니다.
- **잘린 행은 실행 취소할 수 없습니다.** `{ truncated: true }` 페이로드에는 변경 전후 이미지가 없으며, 실행 취소는 이를 `failed`로 보고하고 추측하지 않습니다.
- **순서는 모듈 쓰기 후 감사입니다.** 감사 삽입을 실제 쓰기보다 앞으로 옮기지 마세요. 배치 모드에서는 엄격하게, 일반 모드에서는 권고 방식으로 유지하세요.

## 파일 목록

| 영역 | 파일 |
|------|------|
| 래퍼 / 레지스트리 | `Api/src/shared/infrastructure/BaseController.ts` (`AUDIT_REGISTRY`, `BULK_ROUTES`, `actionWrapper`, `actionWrapperAnon`, 스냅샷 + 행 쓰기) |
| 실행 취소 엔진 | `Api/src/shared/infrastructure/BatchUndoHelper.ts` |
| 감사 헬퍼 | `Api/src/modules/membership/helpers/AuditLogHelper.ts` (`log`, `capDetails`/`sanitizeValue`, `diffFields`, `getClientIp`) |
| 컨트롤러 | `Api/src/modules/membership/controllers/AuditLogController.ts`, `BatchController.ts` |
| 모델 / 리포지토리 | `Api/src/modules/membership/models/AuditLog.ts`, `Batch.ts`; `repositories/AuditLogRepo.ts` (`loadFiltered`, `loadForBatch`, `hasLaterModification`, `deleteOld`), `BatchRepo.ts` |
| 관리자 UI(진행 중) | B1Admin Audit Log + Batches 페이지; B1Transfer 가져오기 배치 헤더 |

## 관련 문서

- [모듈 구조](../api/module-structure.md) — membership이 아닌 컨트롤러가 `RepoManager`를 통해 membership 리포지토리에 접근하는 방법
- [헌금](./giving.md) — 익명이더라도 `sensitive`로 감사되는 헌금 쓰기 경로
- [Membership 엔드포인트](../api/endpoints/membership.md) — `X-Batch-Id`를 받고 `/auditlogs`와 `/batches`를 노출하는 REST 인터페이스
