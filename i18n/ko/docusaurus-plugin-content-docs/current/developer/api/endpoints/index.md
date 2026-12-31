---
title: "엔드포인트 참고"
description: "모듈별로 모든 ChurchApps API 엔드포인트를 찾고, 각 경로의 HTTP 메서드, 경로, 인증, 권한을 확인하세요. API를 호출하기 전에 일괄 저장과 오류 규칙도 알아봅니다."
---

# 엔드포인트 참고

<div class="article-intro">

이 섹션은 ChurchApps API에서 노출한 모든 REST 엔드포인트를 문서화합니다. 각 모듈 페이지는 HTTP 메서드, 경로, 인증 요구사항, 필수 권한과 함께 모든 경로를 나열합니다.

</div>

## 기본 URL

| 환경 | URL |
|-------------|-----|
| 로컬 개발 | `http://localhost:8084` |
| 프로덕션 | `https://api.churchapps.org` |

[Lessons API](./lessons.md)는 자체 기본 URL(`https://api.lessons.church`)을 가진 별도 서비스입니다. 같은 JWT를 받습니다.

## 요청 규칙

- **Content-Type:** 모든 요청 및 응답 본문은 `application/json`을 사용합니다
- **다중 테넌트:** 모든 인증된 요청은 JWT 토큰에서 추출한 `churchId`로 범위가 지정됩니다 -- URL에 `churchId`를 전달하지 마세요
- **배치 저장:** 대부분의 `POST` 엔드포인트는 **객체 배열**을 허용합니다. API는 새 기록(필드 `id` 없음)을 삽입하고 기존 기록(필드 `id` 있음)을 단일 호출로 업데이트합니다
- **ID:** 엔터티 ID는 API가 생성하는 11자 문자열입니다(문자, 숫자, `-`, `_`). 레코드를 만들 때는 `id`를 빼고, 업데이트할 때는 `id`를 보내세요

### 예: 배치 저장

```json
POST /membership/people
Authorization: Bearer <token>

[
  { "firstName": "Jane", "lastName": "Doe" },
  { "id": "abc-123", "firstName": "John", "lastName": "Smith" }
]
```

첫 번째 객체는 생성됩니다(새로움); 두 번째는 업데이트됩니다(ID 있음).

## 응답 형식

성공적인 응답은 JSON을 반환합니다 -- 단일 객체 또는 배열. 오류 응답은 표준 HTTP 상태 코드를 사용합니다:

| 코드 | 의미 |
|------|---------|
| `200` | 성공 |
| `400` | 잘못된 요청 (검증 오류) |
| `401` | 허가되지 않음 (누락되었거나 유효하지 않은 토큰 또는 권한 부족) |
| `404` | 찾을 수 없음 |
| `500` | 서버 오류 |

검증 오류 반환:

```json
{
  "errors": [
    { "msg": "유효한 이메일 주소를 입력하세요", "param": "email", "location": "body" }
  ]
}
```

## 엔드포인트 테이블을 읽는 방법

각 모듈 페이지는 컨트롤러별로 엔드포인트를 구성합니다. 테이블은 다음 열을 사용합니다:

| 열 | 설명 |
|--------|-------------|
| **Method** | HTTP 메서드 (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) |
| **Path** | 컨트롤러의 기본 경로와 관련된 경로 |
| **Auth** | **JWT** = `Authorization` 헤더에 Bearer 토큰(로그인 JWT, OAuth 액세스 토큰, 또는 [API 키](../api-keys.md))이 필요함, **Public** = 인증 필요 없음, **Internal** = 사용자 토큰 대신 공유 키로 보호되는 서버 간 경로 |
| **Permission** | 필수 권한 (예: `People.Edit`). `—` = 인증된 모든 사용자 |
| **Description** | 엔드포인트가 하는 것 |

대부분의 리소스는 같은 네 가지 경로 구조를 따릅니다: `GET /` (전체 목록), `GET /:id` (ID로 가져오기), `POST /` (배치로 생성 또는 업데이트), `DELETE /:id` (삭제). 각 경로는 자체 컨트롤러에 선언되므로 권한은 리소스마다 다를 수 있습니다. 모듈 페이지마다 모든 경로와 적용되는 검사를 나열합니다.

## 보고 모듈

보고 모듈은 다른 모듈과 다르게 작동합니다. 데이터베이스 기반 리소스 대신, API와 함께 제공되는 JSON 파일에서 보고서 정의를 로드하고 매개변수화된 SQL 쿼리를 실행합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/reporting/reports/:keyName` | JWT | — | 키 이름으로 보고서 정의(표시 이름, 매개변수, 쿼리, 출력)를 로드. `keyName`에는 문자, 숫자, `_`, `-`만 사용할 수 있음(그 밖에는 400). 해당 키의 보고서가 없으면 404 |
| GET | `/reporting/reports/:keyName/run` | JWT | Set by the report | 보고서를 실행하고 `{ displayName, description, outputs, table }`을 반환. `table`은 결과 행. 호출자에게 보고서의 권한이 없으면 401, 해당 키의 보고서가 없으면 404 |
| GET | `/reporting/reports/groupAttendanceDownload/run` | JWT | Attendance.View | 그룹 출석 다운로드를 실행. 응답 형태는 같지만, `table`은 그룹 구성원 또는 그룹에 체크인한 참석자 한 명당 한 행(`displayName`, `groupName`, `personId`, `groupId`)이며, 날짜가 있는 세션마다 `present` / `absent` 열이 하나씩 있음(같은 세션 이름이 반복되면 ` #2` 접미사가 붙음) |

보고서 매개변수는 쿼리 문자열 값으로 전달됩니다(예: `?startDate=2024-01-01&endDate=2024-12-31`). 빠진 매개변수는 빈 문자열로 쿼리에 전달됩니다. `churchId` 매개변수는 JWT 토큰에서 자동으로 삽입됩니다.

### 사용 가능한 보고서

| 키 이름 | 보고서 | 권한 | 쿼리 매개변수 |
|----------|--------|------------|------------------|
| `activeChurches` | 활성 교회 | Server.Admin | `startDate`, `appName` |
| `anniversaries` | 월별 기념일 | People.View | `month`, `groupId` |
| `attendanceTrend` | 출석 추이 | Attendance.View | `campusId`, `serviceId`, `serviceTimeId`, `groupId`, `groupIds`, `startDate`, `endDate` |
| `birthdays` | 월별 생일 | People.View | `month`, `groupId` |
| `dailyGroupAttendance` | 일별 그룹 출석 | Attendance.View | `campusId`, `serviceId`, `serviceTime`, `groupId` |
| `donationDashboardWeekly` | 헌금 대시보드, 주간 | Donations.ViewSummary | `startDate`, `endDate`, `fundId` |
| `donationDashboardMonthly` | 헌금 대시보드, 월간 | Donations.ViewSummary | `startDate`, `endDate`, `fundId` |
| `donationDashboardQuarterly` | 헌금 대시보드, 분기 | Donations.ViewSummary | `startDate`, `endDate`, `fundId` |
| `donationSummary` | 헌금 요약 | Donations.ViewSummary | `startDate`, `endDate` |
| `groupAttendance` | 그룹 출석 | Attendance.View | `campusId`, `serviceId`, `startDate`, `endDate`, `peopleIds` |
| `groupAttendanceDownload` | 그룹 출석 다운로드 | Attendance.View | `campusId`, `serviceId`, `startDate`, `endDate`, `groupIds`, `peopleIds` |
| `headcountTrend` | 인원수 추이 | Attendance.View | `campusId`, `serviceId`, `serviceTimeId`, `groupId` |
| `lapsedGivers` | 이탈 헌금자 | Donations.View | `prevStart`, `prevEnd`, `currStart`, `currEnd` |
| `scorecard` | 스코어카드 | Server.Admin | — |
| `usageTrends` | 사용량 추이(더 이상 B1 Admin에서 사용되지 않음) | Server.Admin | — |

## 플랫폼 엔드포인트

이 경로들은 모듈 접두사 밖에 있습니다. 서비스 자체에 대한 정보를 보고하며 MCP 서버를 지원합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | Public | — | 서비스 설명: `{ name, version, description, modules }` |
| GET | `/modules` | Public | — | 모듈 목록: `{ modules: [{ name, prefix, status }], total, timestamp }` |
| GET | `/health` | Public | — | 생존 확인: `{ status, timestamp, environment, node, modules }` |
| GET | `/health/environment` | Public | — | `{ environment, stage, timestamp }` |
| GET | `/health/database-connections` | Public | — | 각 모듈의 데이터베이스 설정이 로드되었는지 보고: `{ status, timestamp, environment, summary: { total, loaded, missing }, modules: { loaded, missing }, connections }`. `status`는 200과 함께 `healthy`이며, 모듈 중 하나라도 설정이 없으면 503과 함께 `degraded` |
| POST | `/mcp` | JWT | Caller's own permissions and scopes | [MCP 서버](../mcp.md) 엔드포인트(JSON 응답, 세션 상태 없음). 베어러 토큰은 JWT 또는 `cak_` API 키일 수 있음. 유효한 토큰이 없으면 아래의 보호된 리소스 메타데이터를 가리키는 `WWW-Authenticate` 헤더와 함께 401을 반환 |
| GET | `/.well-known/oauth-protected-resource` | Public | — | MCP 서버의 OAuth 보호된 리소스 메타데이터: `{ resource, authorization_servers, scopes_supported, bearer_methods_supported, resource_name }` |
| GET | `/.well-known/oauth-protected-resource/mcp` | Public | — | 위와 같은 문서이며, MCP 클라이언트가 가장 먼저 시도하는 경로 접미사 URL에 있음 |
| GET | `/.well-known/oauth-authorization-server` | Public | — | OAuth 인증 서버 메타데이터: 발급자, 인증, 토큰, 등록 엔드포인트, 지원되는 범위, 부여 유형, PKCE 방식. [OAuth 탐색](../mcp.md#oauth-discovery) 참고 |
| GET | `/favicon.ico` | Public | — | ChurchApps 아이콘이며 하루 동안 캐시됨. MCP 커넥터 화면은 도구 옆에 호스트의 파비콘을 표시함 |

## 모듈 인덱스

| 모듈 | 기본 경로 | 설명 |
|--------|-----------|-------------|
| [인증](./authentication.md) | `/membership/users`, `/membership/oauth`, `/membership/apiKeys` | 로그인, 로그인 코드, 싱글 사인온, 2단계 로그인, OAuth, API 키, 권한 |
| [회원](./membership.md) | `/membership/*` | 교인, 가구, 그룹, 목록, 사용자 정의 필드, 역할, 양식, 설정, 도메인, 웹훅, 감사 로그 |
| [참석](./attendance.md) | `/attendance/*` | 서비스, 서비스 시간, 세션, 방문, 체크인 및 체크아웃, 인원수, 라벨 템플릿 |
| [컨텐츠](./content.md) | `/content/*` | 페이지, 설교, 이벤트, 등록, 객실 및 자원 예약, 파일, 갤러리, 저장소, 성경, 스트리밍 |
| [헌금](./giving.md) | `/giving/*` | 헌금, 펀드, 캠페인 및 약정, 결제 게이트웨이, 구독 |
| [메시징](./messaging.md) | `/messaging/*` | 대화, 알림, 리마인더, 웹 푸시, 문자 메시지, 이메일 템플릿, 장치 |
| [할 일](./doing.md) | `/doing/*` | 계획, 할당, 작업, 워크플로, 사이니지 화면 |
| [Commons](./commons.md) | `/commons/*` | WorshipCommons 곡과 자료, 제출, 보고, 검토 |
| [Lessons API](./lessons.md) | 별도 서비스 | 프로그램, 연구, 레슨, 장소 피드, 재생 목록, 교실, 일정 |

보고 및 플랫폼 경로는 이 페이지 위에 나열되어 있습니다.
