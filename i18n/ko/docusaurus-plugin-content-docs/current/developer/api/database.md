---
title: "데이터베이스"
description: "ChurchApps API가 데이터를 SQLite에 저장하는 방식을 알아보세요. 공유 디렉터리 데이터베이스 하나와 교회별 파일 하나, 파일 업그레이드 방식, 리포지토리의 쿼리 방식을 다룹니다."
---

# 데이터베이스

<div class="article-intro">

ChurchApps API는 모든 데이터를 **SQLite**에 저장합니다. 공유 디렉터리 데이터베이스에는 계정과 교회 목록이 들어 있고, 교회마다 자체 데이터베이스 파일이 있습니다. 로컬 개발, 자체 호스팅 설치, 데모 사이트, 프로덕션 모두 이 방식으로 동작합니다. 설치해야 하는 데이터베이스 서버는 없습니다.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- **Node.js 24**를 설치하세요 -- [사전 요구 사항](../setup/prerequisites.md) 참조. SQLite는 Node에 내장되어 있으므로 다른 것은 필요하지 않습니다
- API를 설정하세요 -- [로컬 API 설정](./local-setup.md) 참조

</div>

:::info
2026년 12월 이전에는 API가 모듈마다 하나씩 MySQL 데이터베이스를 사용했습니다. MySQL은 더 이상 지원되지 않으며, `*_CONNECTION_STRING` 설정, `tools/migrations/`, `yarn migrate` 명령은 제거되었습니다.
:::

## 아키텍처 개요

```
.storage/development/          (local development; /data in the Docker image)
├── shared.sqlite              ← accounts, church list, public routes, shared catalogs
├── churches/
│   ├── <churchId>.sqlite      ← all of one church's data
│   └── <churchId>.sqlite
└── keys/                      ← generated JWT and encryption keys
```

교회 파일 안에서 각 테이블의 이름은 모듈 이름으로 시작합니다:

```
<churchId>.sqlite
├── membership_people, membership_groups, …
├── attendance_visits, attendance_sessions, …
├── content_pages, content_events, …
├── giving_donations, giving_funds, …
├── messaging_messages, messaging_notifications, …
└── doing_tasks, doing_plans, …
```

### 주요 설계 결정

- **교회마다 파일 하나** -- 교회의 데이터는 교회 ID의 이름을 가진 파일에 저장됩니다. 모든 테이블에는 `churchId` 열도 있으며, 파일은 다른 교회에 속한 행을 거부합니다.
- **공유 디렉터리** -- `shared.sqlite`에는 교회를 선택하기 전에 찾아야 하거나 특정 교회에 속하지 않는 정보가 들어 있습니다. 사용자와 교회 연결 정보, 교회, 로그인 및 OAuth 레코드, 공개 도메인 및 서브도메인 경로, 성경과 찬송 목록, [Content Commons](../architecture/commons.md)가 여기에 포함됩니다.
- **모듈별 배타적 소유권** -- 모듈의 테이블은 그 모듈 자체의 코드만 읽고 씁니다. 다른 모듈이 데이터를 필요로 하면, 테이블을 직접 조회하지 않고 소유 모듈의 게이트웨이를 호출합니다 -- [모듈 간 통신](./module-structure.md#cross-module-communication) 참조.
- **ORM 없는 리포지토리 패턴** -- 모든 데이터 접근은 Kysely 쿼리 빌더로 타입이 지정된 SQL을 만드는 리포지토리 클래스를 통해 이루어집니다.

### 쿼리가 파일에 도달하는 방식 {#how-a-query-reaches-its-file}

리포지토리는 `membership_people`이 아니라 일반 테이블 이름(`people`)을 사용합니다. 모듈의 `getDb()`는 `KyselyPool`에서 Kysely 인스턴스를 반환하며, 이 인스턴스는 쿼리를 공유 디렉터리 또는 현재 교회의 파일 중 하나로 보내고 그 과정에서 모듈 접두사를 붙입니다.

리포지토리는 여전히 MySQL 방식의 SQL을 작성하며, API는 실행하기 전에 이를 SQLite로 변환합니다. 쿼리를 변경한 후, 특히 원시 SQL이 포함된 경우에는 `yarn test:sqlite`와 `yarn test`를 실행하세요.

프로덕션과 데모에서는 API가 AWS Lambda에서 실행되고, 비공개 워커 서버가 파일을 소유합니다. 로컬 및 자체 호스팅 서버에서는 하나의 Node 프로세스가 모든 작업을 처리합니다.

## 로컬 데이터 설정 {#set-up-local-data}

`yarn dev`는 처음 실행할 때 `.storage/development` 아래에 빈 데이터베이스를 만듭니다. 다음 명령으로 관리합니다. 먼저 개발 서버를 중지하세요:

| 명령 | 기능 |
|---------|--------------|
| `yarn initdb` | 서버를 시작하지 않고 로컬 파일을 만들거나 기존 파일을 업그레이드합니다 |
| `yarn populateDemo` | 빈 개발 디렉터리에 샘플 데이터를 추가합니다 |
| `yarn reset-demo` | 현재 데이터를 따로 치워 두고 새 샘플 데이터로 다시 시작합니다 |

`yarn reset-demo`는 아무것도 삭제하지 않습니다. 기존 폴더 이름을 `.storage/development.previous-<timestamp>`로 바꿉니다.

:::warning
키를 포함하여 폴더 전체를 함께 보관하세요. 한 번에 하나의 API 프로세스만 이 폴더를 열 수 있습니다.
:::

## 스키마 변경 {#schema-changes}

실행할 마이그레이션 명령은 없습니다. API가 파일을 직접 최신 상태로 업데이트합니다:

- 공유 디렉터리는 API가 시작될 때 업그레이드됩니다.
- 교회의 파일은 API가 해당 교회에 응답하기 전에 업그레이드됩니다.

각 업그레이드는 트랜잭션에서 실행되고 파일에 기록됩니다. 또한 API는 업그레이드 전에 교회 파일의 사본을 저장합니다. 업그레이드가 실패하면 원래 데이터는 그대로 남습니다.

변경 사항을 넣을 위치는 테이블에 따라 다릅니다:

| 변경 | Api 저장소의 파일 |
|--------|------|
| 교회 파일의 테이블 | `deploy/church-store/lifecycle.cjs`의 `schemaMigrations`에 항목 추가 |
| 공유 디렉터리의 테이블 | `tools/shared-trial/schema.mjs`에 단계 추가 |
| TypeScript 타입 | 해당 모듈의 `src/modules/<module>/db/DatabaseTypes.ts` |

이미 릴리스된 단계나 기준(baseline) 레이아웃은 절대 수정하지 마세요. 작성하기 전에 [교회 스키마 변경 배포](https://github.com/ChurchApps/Api/blob/main/deploy/church-store/MIGRATIONS.md)를 읽으세요. 항목 형식, 테스트, 열 이름을 안전하게 바꾸거나 변환하는 방법을 다룹니다.

## 데이터 접근 패턴

리포지토리는 모듈의 `getDb()` 함수로 얻은, 타입이 지정된 모듈의 데이터베이스 스키마를 대상으로 Kysely 쿼리 빌더를 사용해 쿼리를 생성합니다. 일반적인 리포지토리 메서드는 다음과 같습니다.

```typescript
public async loadAll(churchId: string) {
  return getDb().selectFrom("people").selectAll()
    .where("churchId", "=", churchId)
    .execute();
}
```

리포지토리는 `RepoManager`를 통해 얻습니다.

```typescript
const repos = await RepoManager.getRepos<Repos>("membership");
const people = await repos.person.loadAll(churchId);
```

:::warning
멀티테넌트 격리를 유지하려면 항상 쿼리에 `churchId`를 포함하세요. 특정하고 승인된 이유가 없는 한 테넌트 간 쿼리는 절대 하지 마세요.
:::

## 모듈 간 참조

교회의 모듈들이 파일을 공유하더라도, 모듈 경계를 넘는 외래 키나 SQL 조인은 없습니다. 다른 모듈의 데이터와 관련된 레코드는 그 레코드의 id를 저장합니다 -- 예를 들어 giving 모듈의 헌금 레코드는 membership 모듈에 있는 사람의 `personId`를 가지며, 모듈 간 구성은 애플리케이션 코드에서 이루어집니다.

이 제약이 모듈 경계를 실질적으로 만듭니다. 각 모듈의 스키마는 공유 테이블이나 모듈 간 쿼리를 정리하지 않고도 변경할 수 있습니다.

## 관련 문서

- **[모듈 구조](./module-structure.md)** -- 각 모듈 내에서 컨트롤러와 리포지토리가 어떻게 구성되는지
- **[로컬 API 설정](./local-setup.md)** -- 전체 단계별 설정 가이드
- **[Docker로 자체 호스팅하기](../deployment/docker.md#data-backups-and-file-storage)** -- 자체 서버에서 파일을 백업하고 복원하는 방법
