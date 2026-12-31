---
title: "인증 및 권한"
description: "ChurchApps API의 JWT 로그인, 로그인 코드, SSO, 2단계 로그인, OAuth 2.0 흐름, API 키, 권한 모델을 개발자를 위해 설명하는 참조 문서입니다."
---

# 인증 및 권한

<div class="article-intro">

ChurchApps API는 JWT 기반 인증을 사용합니다. 사용자는 로그인해서 자신의 신원, 교회 소속, 권한을 담은 토큰을 받습니다. 이 페이지에서는 로그인 흐름(비밀번호, 이메일로 받는 코드, 단일 로그인, 2단계 인증), 권한 모델, OAuth, TV 앱이 사용하는 제공자 중계, API 키 관리를 다룹니다.

</div>

## 로그인 흐름 {#login-flow}

### 일반 로그인

```
POST /membership/users/login
```

**인증:** Public

세 가지 자격 증명 유형 중 하나를 받습니다.

| 필드 | 설명 |
|-------|-------------|
| `email` + `password` | 일반 이메일/비밀번호 로그인 |
| `jwt` | 기존 JWT로 다시 인증 |
| `authGuid` | 일회성 인증 GUID. `verifyCode`, 초대 이메일 링크, 또는 서버에 이메일이 설정되지 않은 경우의 `register`에서 받음 |

**응답:**

```json
{
  "user": {
    "id": "abc-123",
    "email": "jane@example.com",
    "firstName": "Jane",
    "lastName": "Doe",
    "jwt": "<user-jwt>"
  },
  "userChurches": [
    {
      "church": { "id": "church-1", "name": "First Church", "subDomain": "firstchurch" },
      "person": { "id": "person-1", "membershipStatus": "Member" },
      "groups": [{ "id": "group-1", "name": "Choir", "leader": false }],
      "apis": [
        {
          "keyName": "MembershipApi",
          "permissions": [
            { "contentType": "People", "action": "View" },
            { "contentType": "People", "action": "Edit" }
          ],
          "jwt": "<api-jwt>"
        }
      ],
      "jwt": "<church-jwt>"
    }
  ]
}
```

최상위 토큰은 없습니다. `userChurches`의 각 항목에는 그 교회 범위의 `jwt`가 들어 있으며, 이후 요청에 `Authorization: Bearer <jwt>`로 보냅니다. `user.jwt`는 사용자만 식별하며(교회와 권한 없음), `apis`의 각 항목은 교회 토큰과 같은 클레임에 `apiName`을 더한 자체 `jwt`를 가집니다. 모든 토큰은 2일 뒤에 만료됩니다. `user.jwt`는 만료 후에도 30일 동안 이 엔드포인트에 `jwt`로 다시 보내 새 응답을 받을 수 있습니다.

항목에는 `actFor`도 포함될 수 있으며, 이는 `[{ id, name }]` 형태로 그 사람이 대신할 수 있는 자녀 목록입니다. 이것은 표시할 내용을 결정하는 데만 사용하세요. API는 각 요청을 직접 확인합니다([자녀를 대신하기](./doing.md#acting-for-a-child) 참고).

로그인 중에 교회의 데이터를 읽을 수 없으면, 그 교회는 `userChurches`에서 제외되고 해당 ID는 `unavailableChurchIds`에 표시됩니다. 이 필드와 `incompleteChurchRoleLookup`(일부 역할 조회가 실패한 경우 `true`)은 문제가 있을 때만 나타납니다.

이 예시는 간략화된 것입니다. 각 `church`에는 `archivedDate`, 주소 필드, 로고 설정을 담은 `settings` 배열도 있으며, 각 그룹에는 `tags`가, 각 권한에는 `contentId`가 있고, `apis`에는 빈 `permissions` 목록을 가진 `ReportingApi` 항목이 포함될 수 있습니다. 로그인에 실패하면 `401`과 `{ "errors": ["Login failed"] }`를 반환하며, 실패 시도가 너무 많으면 `429`를 반환합니다.

### 2단계 로그인 {#two-factor-sign-in}

사용자는 인증 앱(TOTP) 기반 2단계 로그인을 켤 수 있습니다. 이런 사용자의 경우 `email` + `password`, `authGuid`, 또는 SSO 로그인은 토큰을 반환하지 않습니다. 대신 다음과 같은 질문(challenge)으로 응답합니다.

```json
{ "mfaRequired": true, "mfaToken": "<challenge-token>" }
```

질문 토큰은 5분 동안 유효합니다. 같은 엔드포인트에 코드와 함께 이 토큰을 다시 보내세요.

```json
{ "mfaToken": "<challenge-token>", "mfaCode": "123456" }
```

`mfaCode`에는 현재의 6자리 인증 코드 또는 사용자가 가진 10개의 일회용 백업 코드 중 하나를 쓸 수 있습니다. 잘못된 코드는 `Invalid code`를 반환하며, 반복된 실패는 계정별로 요청 빈도가 제한됩니다. `jwt` 재로그인은 질문을 받지 않으므로, 기존 세션은 계속 갱신됩니다. 로그인 응답에는 2단계 로그인이 켜져 있는지 나타나지 않으며, 로그인한 사용자는 아래의 `GET /status`로 이를 확인합니다.

아래 엔드포인트는 2단계 로그인을 관리합니다. 앞의 네 개는 로그인한 사용자 본인의 계정에 작용하며, 초기화는 서버 관리자용입니다.

기본 경로: `/membership/users/mfa`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/status` | JWT | — | 호출자 본인의 상태: `{ enabled, backupCodesLeft }` |
| POST | `/setup` | JWT | — | 설정을 시작(또는 다시 시작)하며, QR 코드를 위해 `{ secret, otpauthUrl }`을 반환. `/enable`이 성공할 때까지는 아무것도 강제되지 않음. 2단계 로그인이 이미 켜져 있으면 400 |
| POST | `/enable` | JWT | — | 본문: `{ code }`. `/setup`의 비밀 값에 대한 현재 인증 코드. 켜고 `{ backupCodes }`를 한 번만 반환. 잘못된 코드(`Invalid code`)이거나 대기 중인 설정이 없으면(`Start setup again`) 400. 15분 안에 잘못된 코드를 10번 입력하면 429 |
| POST | `/disable` | JWT | — | 본문: `{ code }`(인증 코드 또는 백업 코드). 끄고 `{ enabled: false }`를 반환. `Invalid code`이면 400. 15분 안에 잘못된 코드를 10번 입력하면 429. 이 예산은 로그인 질문과 공유됨 |
| POST | `/reset/:userId` | JWT | Server.Admin | 다른 사용자의 2단계 기록을 삭제해 그 사용자의 2단계 로그인을 끔. 그 사용자의 코드는 필요 없음. `{ enabled: false }`를 반환 |

비밀 값은 암호화되어 저장되며, 백업 코드는 해시로 저장됩니다. 켜기, 끄기, 초기화는 모두 감사 로그에 기록됩니다.

### 이메일 로그인 코드 {#email-sign-in-codes}

사용자는 비밀번호 대신 이메일 주소로 받은 6자리 코드로도 로그인할 수 있습니다. 코드는 10분 동안 유효하며 한 번만 쓸 수 있습니다. 서버에 발신 이메일이 설정되어 있어야 합니다.

기본 경로: `/membership/users`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| POST | `/requestLoginCode` | Public | — | 로그인 코드를 이메일로 보냄. 본문: `{ email }`. 항상 `{ emailed: true }`로 응답하므로, 응답으로는 그 주소에 계정이 있는지 알 수 없음. 새 코드는 이전에 발급된 로그인 또는 비밀번호 재설정 코드를 대체함. 주소가 잘못되었거나 서버에 이메일이 설정되지 않았으면 400. 15분 안에 한 주소로 10번 요청하면 429(`/forgot`과 공유되는 예산) |
| POST | `/loginWithCode` | Public | — | 코드로 로그인. 본문: `{ email, code, appName? }`. `POST /login`과 같은 응답을 반환하며, 사용자가 2단계 로그인을 켜 두었다면 `{ mfaRequired, mfaToken }` 질문을 반환. 잘못되었거나, 만료되었거나, 이미 쓴 코드면 400 `Invalid or expired code`. 각 코드는 5번까지 시도할 수 있으며, 그 뒤에는 버려짐. 15분 안에 한 주소에서 실패가 10번이면 429(`/verifyCode`와 공유되는 예산) |

로그인 시도(성공한 것)가 15분 동안 IP당 50회를 넘지 않도록 하는 제한도 적용되며, 다른 로그인 엔드포인트와 공유됩니다.

### 단일 로그인(SSO) {#single-sign-on}

Google과 Microsoft 로그인은 브라우저 리디렉션 흐름으로 동작합니다. 서버에 해당 제공자의 클라이언트 ID와 비밀 값이 설정되어 있을 때만 그 제공자를 제공합니다.

기본 경로: `/membership/users/sso`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/providers` | Public | — | 설정된 제공자 목록(예: `["google", "microsoft"]`) |
| GET | `/authorize/:provider?returnUrl=` | Public | — | 로그인을 시작합니다. 10분짜리 `sso_state` 쿠키를 설정하고, 제공자의 계정 선택 화면으로 리디렉션(302)합니다. `returnUrl`은 이후 브라우저가 도착할 곳입니다. `b1.church` 또는 그 서브도메인의 `https` URL이거나, 정확히 `https://admin.freeplay.church` 또는 `https://lessons.church`인 URL(FreePlay Admin과 Lessons.church, 이들의 서브도메인은 허용되지 않음), 또는 서버가 `SSO_ALLOWED_ORIGINS`에 나열한 출처 또는 호스트여야 합니다. `localhost`는 개발 서버에서만 허용됩니다. 알 수 없거나 설정되지 않은 제공자이거나, 허용되지 않은 `returnUrl`이면 400 |
| GET | `/callback/:provider?code=&state=` | Public | — | 제공자가 브라우저를 되돌려 보내는 곳이며, 클라이언트가 직접 호출하지는 않음. 서명된 `state`(10분 동안 유효)를 쿠키와 대조하고, 제공자의 ID 토큰을 검증하며, 제공자가 확인한 이메일 주소가 있어야 함. 그 이메일의 사용자를 찾거나 새로 만듦. 결과를 URL 프래그먼트에 담아 `returnUrl`로 리디렉션(302): `#jwt=`(10분 동안 유효한 사용자 토큰. `jwt`로서 `/membership/users/login`에 보냄), `#mfaToken=`(사용자가 2단계 로그인을 켰을 때의 질문), 또는 `#loginError=`(메시지). `state`가 잘못되었거나 만료되었으면 400 |

### 토큰 내용

교회 `jwt`에는 다음 정보가 담깁니다.
- `id` — 사용자 ID(`email`, `firstName`, `lastName`과 함께)
- `churchId` — 토큰이 범위를 가지는 교회
- `personId` — 그 교회의 교인 기록
- `permissions` — 그 교회에서 사용자가 가진 권한을 하나의 평평한 목록으로
- `groupIds`, `leaderGroupIds`, `membershipStatus` — 교인이 속한 그룹, 이끄는 그룹, 교인 상태

### 교회 선택

사용자는 여러 교회에 속할 수 있습니다. 로그인 응답에는 교회마다 `userChurches` 항목이 하나씩 있으며, 각 항목에는 그 교회의 권한과 자체 `jwt`가 있습니다. 교회를 바꾸려면 클라이언트가 그 교회 항목의 `jwt`를 보냅니다. 클라이언트가 직접 토큰을 만들지는 않습니다.

교회가 많은 사용자는 클라이언트가 교회를 한 번에 하나씩 요청하면 로그인이 더 빨라집니다. `POST /membership/users/login` 또는 `POST /membership/users/loginWithCode`의 본문에 다음 선택 필드를 추가하세요:

| 필드 | 설명 |
|-------|-------------|
| `churchMode` | `"selected"`이면 `churchId`에 대해서만 권한과 토큰을 불러옵니다 |
| `churchId` | 로그인할 교회입니다. 교회 선택 목록만 받으려면 생략하세요 |

사용자의 다른 교회는 `deferred: true`와 함께 돌아오며, 교회의 `id`, `name`, `subDomain`만 포함되고, `apis` 목록은 비어 있으며, `jwt`는 없습니다. 항목을 사용하기 전에 항상 `deferred`를 확인하세요. 사용자가 그런 교회 중 하나를 선택하면, `user.jwt`를 `jwt`로, `churchMode: "selected"`와 해당 교회의 `churchId`와 함께 다시 보내세요. 사용자가 속하지 않은 교회를 요청해도 사용자가 그 교회에 추가되지는 않습니다.

`churchMode`를 보내지 않으면 모든 교회가 이전과 같이 불러와집니다.

## 사용자 등록 {#user-registration}

### 새 사용자 등록

```
POST /membership/users/register
```

**인증:** Public

```json
{
  "email": "jane@example.com",
  "firstName": "Jane",
  "lastName": "Doe",
  "appName": "B1 Admin",
  "appUrl": "https://app.b1.church"
}
```

무작위 임시 비밀번호로 사용자를 만들고, 15분 동안 유효한 6자리 인증 코드를 이메일로 보냅니다. 클라이언트는 그 코드를 `POST /membership/users/verifyCode`에 전달해 `authGuid`를 받고, `setPasswordGuid`로 비밀번호를 설정합니다([비밀번호 관리](#password-management) 참고). 응답은 새 사용자와 `mailConfigured`입니다. 서버에 이메일이 설정되지 않았으면 코드가 보내지지 않으며, 응답에는 `mailConfigured: false`가 담기고 바로 쓸 수 있는 15분짜리 `authGuid`가 포함됩니다. 이미 계정이 있는 주소는 400 `user already exists`를 반환합니다. 등록은 서버 관리자 권한을 부여하지 않습니다. 자체 호스팅 서버라면 소유자가 [호스트에서 직접 부여](../../deployment/docker.md#grant-server-admin-access)합니다.

선택 사항인 봇 차단 필드 하나를 받습니다. `fillMs`는 양식이 열려 있었던 시간(밀리초)입니다. `fillMs`가 숫자이고 2,000 미만이면 계정은 만들어지지 않지만, 엔드포인트는 봇이 거부되었음을 알 수 없도록 평소와 같은 `200`을 여전히 반환합니다. 이 필드를 보내지 않는 클라이언트는 평소처럼 등록됩니다. 허니팟 필드는 없으며, `website` 값은 무시됩니다.

등록은 IP 주소당 시간당 20개 요청으로 제한됩니다. 그 이상의 요청은 `429`로 응답합니다.

### 새 교회 등록

```
POST /membership/churches/add
```

**인증:** JWT

사용자를 등록한 뒤 이 엔드포인트를 호출하면 교회를 만들고 사용자를 그 교회와 연결합니다.

### 이메일에 계정이 있는지 확인

로그인과 등록 양식은 어떤 단계를 보여 줄지 정하기 전에, 주소가 이미 사용자에게 속해 있는지 물을 수 있습니다.

기본 경로: `/membership/users`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| POST | `/checkEmail` | Public | — | 본문: `{ email }`. `{ exists, peopleMatches }`를 반환. `exists`는 사용자 계정이 그 주소를 가지고 있는지 나타내고, `peopleMatches`는 항상 빈 배열. 주소가 잘못되었으면 400. 10분 안에 한 IP에서 60번 호출하면 429 |

## 비밀번호 관리 {#password-management}

| 메서드 | 경로 | 인증 | 설명 |
|--------|------|------|------|
| POST | `/membership/users/forgot` | Public | 비밀번호 재설정 이메일 보내기. 본문: `{ "userEmail": "...", "appName": "...", "appUrl": "..." }` |
| POST | `/membership/users/verifyCode` | Public | 비밀번호 재설정 또는 등록 이메일의 6자리 코드 확인(15분 동안 유효). 본문: `{ "email": "...", "code": "..." }`. `setPasswordGuid`에 넘길 `{ "authGuid": "..." }`을 반환하며, 15분 동안 유효. 로그인 코드는 여기서 받지 않음. `invalid code` 또는 `code expired`이면 400. 한 코드에 여섯 번째 시도를 하면 `too many attempts`와 함께 429이며, 그 코드는 버려짐. 15분 안에 한 주소에서 잘못된 코드가 10번이면 429(`loginWithCode`와 공유되는 예산) |
| POST | `/membership/users/setPasswordGuid` | Public | 인증 GUID로 새 비밀번호 설정. GUID는 `verifyCode`(재설정 또는 등록 코드 뒤)에서 오거나, 서버에 이메일이 설정되지 않은 경우 `register` 응답에서 오거나, 초대 이메일의 링크에서 옴. 본문: `{ "authGuid": "...", "newPassword": "..." }`. `newPassword`는 최소 6자여야 함(그 밖에는 400). `{ "success": true, "email": "..." }`를 반환하고 GUID를 지우며, GUID가 알 수 없거나 만료되었으면 `{ "success": false }`(여전히 200)를 반환 |
| POST | `/membership/users/updatePassword` | JWT | 현재 사용자의 비밀번호 변경. 본문: `{ "currentPassword": "...", "newPassword": "..." }`. 둘 다 필수이며, `newPassword`는 최소 6자여야 함(그 밖에는 400). 잘못된 `currentPassword`이면 401 `Incorrect password` |

## 권한 모델 {#permission-model}

권한은 모듈별로 구성되며 역할을 통해 사용자에게 할당됩니다. 각 권한에는 **콘텐츠 유형**과 **동작**이 있습니다.

### 권한 참조

| 표시 섹션 | 콘텐츠 유형 | 동작 | 설명 |
|----------------|--------------|--------|-------------|
| **Attendance** | Attendance | Checkin | 예배에서 교인을 체크인 |
| | Attendance | Edit | 출석 기록 편집 |
| | Services | Edit | 예배 및 예배 시간 관리 |
| | Attendance | View | 출석 기록 보기 |
| | Attendance | View Summary | 출석 요약 및 보고서 보기 |
| **Donations** | Donations | Edit | 헌금 기록 생성 및 편집 |
| | Donations | Enter | 아직 열려 있는 묶음에 헌금을 추가하거나 변경. 게이트웨이 결제는 Edit만 가능 |
| | Settings | Edit | 헌금/결제 설정 편집 |
| | Donations | View Summary | 헌금 요약 보고서 보기 |
| | Donations | View | 개별 헌금 기록 보기 |
| **People and Groups** | Forms | Admin | 양식 전체 관리 |
| | Forms | Edit | 양식 정의 편집 |
| | Plans | Edit | 예배 계획 편집 |
| | Group Members | Edit | 그룹 구성원 추가/제거 |
| | Groups | Edit | 그룹 생성 및 편집 |
| | Households | Edit | 가구 배정 편집 |
| | People | Edit | 모든 교인 기록 편집 |
| | People | Edit Self | 자신의 교인 기록만 편집 |
| | Roles | Edit | 역할 및 사용자 배정 관리 |
| | Group Members | View | 그룹 구성원 명단 보기 |
| | People | View Members | 교인만 보기(방문자 제외) |
| | People | View Names | 이름만 보기. 교인 검색은 기본 기록을 반환 |
| | People | View | 모든 교인 보기 |
| | People | View Confidential Notes | 교인의 기밀 메모 보기 |
| | Roles | View | 역할 및 배정 보기 |
| | Settings | Edit | 교회 설정 편집 |
| **Content** | Content | Edit | 페이지, 섹션, 요소 편집 |
| | Settings | Edit | 콘텐츠 설정 편집 |
| | StreamingServices | Edit | 스트리밍 서비스 구성 관리 |
| | Chat | Host | 채팅 세션 진행/관리 |
| | Registrations | View | 이벤트 등록과 그 결제 보기 |
| | Registrations | Edit | 이벤트 등록 관리: 유형, 선택 항목, 쿠폰, 결제, 환불 |
| | Calendars | Admin | 캘린더 충돌과 승인을 처리. 이벤트 엔드포인트에서는 Content Edit 대신 허용됨 |
| **Messaging** | Texting | Send | 문자 메시지 보내기 |
| | Messaging | Admin | 메시지 관리: 전송 기록, 그리고 다른 사람의 기기와 알림 |
| **Tasks** | Tasks | View | 워크플로와 카드 보기 |
| | Tasks | Edit | 모든 카드와 할 일 편집 |
| | Tasks | Admin | 워크플로와 자동화 관리 |
| **Lessons** | Schedules | Edit | 수업 일정 편집(Lessons API) |
| | Content | Edit | 콘텐츠 편집(Lessons API) |

### 권한 확인 방법

모든 핸들러는 자신의 권한을 직접 확인합니다. `actionWrapper`는 호출자를 `au`로 핸들러에 전달하고, 핸들러는 필요한 권한으로 `au.checkAccess()`를 호출합니다.

```typescript
@httpPost("/")
public async save(req: express.Request<{}, {}, Campus[]>, res: express.Response): Promise<unknown> {
  return this.actionWrapper(req, res, async (au) => {
    // Require a specific permission
    if (!au.checkAccess(Permissions.settings.edit)) return this.json({}, 401);

    // ...save the campuses, scoped to au.churchId
  });
}
```

일반적인 CRUD 계층은 없습니다. 각 핸들러가 필요한 권한으로 `checkAccess`를 호출하며, 엔드포인트 표의 권한 열에 그 권한이 표시됩니다(특정 권한이 필요 없는 라우트는 `—`). `checkAccess`는 호출자의 토큰이 해당 콘텐츠 유형과 동작을 가지고 있을 때만 `true`를 반환하며, 확인에 실패하면 보통 빈 JSON 본문과 함께 `401`을 반환합니다.

### 서버 관리자 {#server-admin}

`Server.Admin` 권한은 모든 교회에 대한 전체 접근 권한을 부여합니다. 이 권한은 서버 관리자 역할의 구성원 자격에서 나옵니다. 자체 호스팅 서버에서는 소유자가 [호스트에서 직접 부여](../../deployment/docker.md#grant-server-admin-access)합니다.

## 서버 관리자 사용자 도구 {#server-admin-user-tools}

사용자 계정을 살펴보고 그 사용자로 로그인하기 위한 지원 엔드포인트입니다. 둘 다 호출자가 `Server.Admin`이 아니면 401로 응답합니다. 사용자 검색(`GET /membership/users/search`)은 [Membership: 사용자](./membership.md#users)에 나열되어 있으며, 2단계 로그인 초기화는 [2단계 로그인](#two-factor-sign-in)에 나와 있습니다.

기본 경로: `/membership/users`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:id/details` | JWT | Server.Admin | 모든 사용자의 계정 요약: `{ id, email, firstName, lastName, registrationDate, lastLogin, mfaEnabled, churches }`. 각 교회는 `{ id, name, subDomain, viaMembership, viaRoles }`이며, 두 플래그는 사용자가 교회 사용자 기록으로, 역할로, 또는 둘 다로 연결되어 있는지 나타냄. 사용자가 없으면 404 |
| GET | `/:id/impersonate` | JWT | Server.Admin | 대상 사용자의 사용자 토큰인 `{ jwt }`를 반환. 2시간 동안 유효하며, 만료되면 새로 고칠 수 없음. 이를 `jwt`로 `/login`에 보내면 그 사용자의 로그인 응답을 받음. 호출할 때마다 관리자의 사용자 ID와 IP 주소와 함께 감사 로그에 기록됨. 사용자가 없으면 404 |

## OAuth 2.0 {#oauth-20}

API는 제3자 연동을 위해 OAuth 2.0을 지원합니다. 두 가지 승인 유형을 사용할 수 있습니다.

### 인가 코드 흐름 {#authorization-code-flow}

1. **인가:** `POST /membership/oauth/authorize` (JWT 필요)
   - 본문: `{ "client_id": "...", "redirect_uri": "...", "response_type": "code", "scope": "...", "state": "...", "code_challenge": "...", "code_challenge_method": "S256" }`
   - 비밀 값이 없는 공개 클라이언트에는 `code_challenge` / `code_challenge_method`(PKCE, `S256`만 지원)가 필수입니다.
   - 반환: `{ "code": "...", "state": "..." }`

2. **코드를 토큰으로 교환:** `POST /membership/oauth/token` (Public)
   - 본문: `{ "grant_type": "authorization_code", "code": "...", "client_id": "...", "client_secret": "...", "redirect_uri": "...", "code_verifier": "..." }`
   - 인가 단계에서 `code_challenge`를 사용했다면 `code_verifier`를 보냅니다. 공개 클라이언트는 `client_secret`을 생략합니다. JSON 또는 폼 인코딩 본문을 모두 받습니다.
   - 반환: `{ "access_token": "...", "token_type": "Bearer", "expires_in": 604800, "refresh_token": "...", "scope": "..." }`

3. **리프레시 토큰:** `POST /membership/oauth/token` (Public)
   - 본문: `{ "grant_type": "refresh_token", "refresh_token": "...", "client_id": "...", "client_secret": "..." }`

기본적으로 액세스 토큰은 **7일** 후에 만료됩니다(`expires_in`은 `604800`초). 직접 호스팅하는 API에서는 `OAUTH_ACCESS_TOKEN_SECONDS` 환경 변수로 이 값을 바꿀 수 있습니다. 리프레시 토큰은 **90일** 후에 만료됩니다. 리프레시 토큰이 교체되는 방식은 [연결된 앱](../connected-apps.md#refresh-token)을 참고하세요.

### 기기 코드 흐름 (RFC 8628) {#device-code-flow-rfc-8628}

브라우저가 없는 기기(TV 앱, 키오스크)용입니다.

1. **기기 코드 요청:** `POST /membership/oauth/device/authorize` (Public)
   - 본문: `{ "client_id": "...", "scope": "..." }`
   - 반환: `{ "device_code": "...", "user_code": "ABCD23", "verification_uri": "https://admin.b1.church/device", "verification_uri_complete": "https://admin.b1.church/device?code=ABCD23", "expires_in": 900, "interval": 5 }`
   - `user_code`는 하이픈 없이 6자리 문자와 숫자입니다. `verification_uri`는 서버의 B1Admin 주소에 `/device`를 붙인 것이며, `verification_uri_complete`는 같은 주소에 코드가 이미 채워진 것입니다.

2. **사용자가 확인 주소에 코드를 입력**하고 승인하거나 거부합니다.

3. **토큰 폴링:** `POST /membership/oauth/token` (Public)
   - 본문: `{ "grant_type": "urn:ietf:params:oauth:grant-type:device_code", "device_code": "...", "client_id": "..." }`
   - 승인되기 전까지 `authorization_pending`을 반환하고, 승인되면 액세스 토큰을 반환합니다.

### 인가 및 토큰 엔드포인트 {#authorization-and-token-endpoints}

위의 두 흐름이 사용하는 엔드포인트입니다. 오류는 상태 400과 `{ "error": "invalid_grant" }` 같은 OAuth 형식의 본문으로 응답합니다.

기본 경로: `/membership/oauth`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| POST | `/authorize` | JWT | — | 로그인한 사용자와 JWT의 교회에 대한 인가 코드를 발급. 본문: `{ client_id, redirect_uri, response_type, scope, state?, code_challenge?, code_challenge_method? }`. `redirect_uri`는 클라이언트에 등록된 값 중 하나와 정확히 일치해야 하며, `response_type`은 `code`여야 하고, 비밀 값이 없는 클라이언트는 `S256` `code_challenge`를 보내야 함. `{ code, state }`를 반환. 코드는 한 번만 쓸 수 있고 10분 뒤에 만료됨. `invalid_client`, `invalid_redirect_uri`, `unsupported_response_type`, `invalid_request`, 또는 `access_denied`(호출자에게 그 교회의 사용자-교회 기록이 없음)와 함께 400 |
| POST | `/token` | Public | — | 승인을 토큰으로 교환. 본문(JSON 또는 폼 인코딩)에는 `client_id`와 `grant_type`이 들어 있으며, `grant_type`은 `authorization_code`(`code`와 함께, 코드가 챌린지와 함께 발급되었으면 `code_verifier`도), `refresh_token`(`refresh_token`과 함께), 또는 `urn:ietf:params:oauth:grant-type:device_code`(`device_code`와 함께) 중 하나. 비밀 값이 있는 클라이언트는 `client_secret`도 보내야 하며, 기기 승인 흐름은 예외. `{ access_token, token_type, expires_in, created_at, refresh_token, scope }`를 반환하며, 기기 승인 때 계획 유형을 골랐다면 `plan_type_id`도 포함. `invalid_client`, `invalid_request`, `invalid_grant`, `unsupported_grant_type`과 함께 400. 기기 승인 흐름에서 `authorization_pending`은 계속 폴링하라는 뜻이고, `expired_token`이나 `access_denied`는 흐름을 끝냄 |
| POST | `/device/authorize` | Public | — | 기기 흐름 시작. 본문: `{ client_id, scope? }`. `scope`의 기본값은 `content offline_access`. `{ device_code, user_code, verification_uri, verification_uri_complete, expires_in, interval }`을 반환하며, 6자리 `user_code`, 900초의 `expires_in`, 5초의 폴링 `interval`을 포함. `client_id`가 없으면 `invalid_request`와 함께 400. 알 수 없거나 스스로 등록한 클라이언트이면 `invalid_client`와 함께 400 |

### OAuth 클라이언트 관리 {#oauth-client-management}

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/membership/oauth/clients` | JWT | Server.Admin | 모든 OAuth 클라이언트 목록 |
| GET | `/membership/oauth/clients/:id` | JWT | Server.Admin | ID로 클라이언트 가져오기 |
| GET | `/membership/oauth/clients/clientId/:clientId` | JWT | — | 클라이언트 ID로 클라이언트 가져오기(비밀 값은 가려짐) |
| POST | `/membership/oauth/clients` | JWT | Server.Admin | 클라이언트 생성 또는 업데이트 |
| DELETE | `/membership/oauth/clients/:id` | JWT | Server.Admin | 클라이언트 삭제 |
| POST | `/membership/oauth/register` | Public | — | MCP 커넥터 같은 공개 클라이언트를 위한 동적 클라이언트 등록(RFC 7591). [연결된 앱](../connected-apps.md#dynamic-client-registration)을 참고하세요 |

### 기기 승인 엔드포인트 {#device-approval-endpoints}

| 메서드 | 경로 | 인증 | 설명 |
|--------|------|------|------|
| GET | `/membership/oauth/device/pending/:userCode` | JWT | 승인 화면을 위해 대기 중인 기기 코드 정보 가져오기 |
| POST | `/membership/oauth/device/approve` | JWT | 기기 인가 승인. 본문: `{ "user_code": "...", "church_id": "..." }` |
| POST | `/membership/oauth/device/deny` | JWT | 기기 인가 거부. 본문: `{ "user_code": "..." }` |

### 연결된 앱 {#connected-apps}

사용자가 승인한 앱 목록이며, B1Admin의 **Settings → Developer → Connected Apps**에 나타납니다. 개념은 [연결된 앱 및 OAuth](../connected-apps.md#connected-apps-user-facing)를 참고하세요.

기본 경로: `/membership/oauth`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/connections` | JWT | Settings.Edit | 현재 교회에서 호출자 본인의 활성 연결을 `[{ id, clientId, clientName, scopes, createdAt, expiresAt }]`로 나열. 만료된 토큰은 제외되며, 리프레시 유예 기간에만 남아 있는 교체된 토큰도 제외 |
| DELETE | `/connections/:id` | JWT | Settings.Edit | 토큰 ID로 호출자 본인의 연결 하나를 취소. 저장된 토큰과 아직 리프레시 유예 기간에 있는 이전 교체 토큰을 삭제하므로, 그 리프레시 토큰은 더 이상 쓸 수 없음. ID를 모르면 404. 현재 교회에서 그 토큰이 호출자 본인의 것이 아니면 403 |

## 제공자 중계 {#provider-relay}

TV 앱은 OAuth 리디렉션을 받을 수 없으므로, API가 대신 외부 콘텐츠 제공자(클라우드 드라이브, 교육 자료 라이브러리)에 대한 로그인을 중계합니다. 기기는 중계 세션을 만들고, 세션의 `redirectUri`를 리디렉션 URI로, 세션 코드를 `state`로 하여 사용자를 제공자의 로그인 페이지로 보낸 다음, 제공자가 콜백할 때까지 폴링합니다. 이 라우트 중 어느 것도 B1 로그인을 받지 않습니다. 인증 정보는 세션 코드, PKCE 검증기, 또는 제공자 자체의 토큰입니다. 세션은 15분 동안 유효합니다.

기본 경로: `/membership/oauth/relay`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| POST | `/sessions` | Public | — | 중계 세션 생성. 본문: `{ provider, codeChallenge? }`. `provider`는 콘텐츠 제공자의 ID이고, 기기가 `/exchange`를 호출할 예정이면 `codeChallenge`가 필요한 PKCE S256 챌린지임. `{ sessionCode, redirectUri, expiresIn, interval }`을 반환하며, 8자리 코드, 제공자에게 알려 줄 콜백 URL, 900초, 5초의 폴링 간격. `provider`가 없거나 챌린지 형식이 잘못되었으면 `invalid_request`와 함께 400 |
| GET | `/sessions/:sessionCode` | Public | — | 세션 폴링. 대기 중이면 `{ status, expiresIn }`을 반환. 제공자가 콜백한 뒤에는 `{ status: "completed", authCode }`를 한 번 반환하고 세션을 삭제하며, 이후 기기가 제공자와 직접 그 코드를 교환함. 코드를 알 수 없거나 만료되었으면 404 |
| GET | `/callback?code=&state=` | Public | — | 제공자가 사용자의 브라우저를 보내는 리디렉션 대상이며, `state`는 세션 코드로 설정됨. 대기 중인 세션에 인증 코드를 저장하고 HTML 확인 페이지를 보여 줌. 제공자의 `error`, 누락된 매개 변수, 또는 만료되었거나 이미 완료된 세션이면 대신 HTML 오류 페이지를 보여 줌 |
| POST | `/sessions/:sessionCode/exchange` | Public | — | 서버가 클라이언트 비밀 값을 가지고 있는 제공자(`onedrive`, `googledrive`)를 위해 한 번의 호출로 폴링과 교환을 함께 수행. 본문: `{ codeVerifier }`이며, 세션을 만들 때 사용한 `codeChallenge`와 일치해야 함. 대기 중이면 `{ status, expiresIn }`을 반환. 제공자가 콜백하면 세션을 삭제하고, 제공자와 코드를 교환한 뒤 `{ status: "completed", access_token, refresh_token, token_type, expires_in, scope, created_at }`을 반환. 알 수 없거나 만료된 세션이면 404. `unsupported_provider`, `invalid_request`(검증기 형식이 잘못되었거나 챌린지 없이 만든 세션), 또는 `invalid_grant`(검증기가 일치하지 않거나 제공자가 코드를 거부)와 함께 400. 제공자의 비밀 값이 설정되지 않았으면 500 |
| POST | `/refresh` | Public | — | `onedrive` 또는 `googledrive`의 제공자 토큰을 갱신. 본문: `{ provider, refreshToken }`. `{ access_token, refresh_token, token_type, expires_in, scope, created_at }`을 반환. 제공자가 새 리프레시 토큰을 발급하지 않으면, 보낸 토큰을 그대로 반환. `unsupported_provider`, `invalid_request`, 또는 `invalid_grant`와 함께 400. 제공자의 비밀 값이 설정되지 않았으면 500 |
| POST | `/gocurriculum/catalog` | Public | — | Go Curriculum 그룹의 비공개 카탈로그를 불러옴. 본문: `{ groupId, accessToken }`이며, `accessToken`은 사용자의 Go Curriculum 토큰으로, 아무것도 반환하기 전에 제공자가 검증함. 두 필드 중 하나라도 없으면 `invalid_request`와 함께 400. 잘못된 로그인이거나 알 수 없는 그룹이면 `not_found`와 함께 404. 한 IP에서 한 시간에 300번 호출하면 `too_many_requests`와 함께 429 |

## API 키 {#api-keys}

교회의 API 키(`cak_` 베어러 토큰)를 관리하는 엔드포인트입니다. 키 형식, 범위 목록, 키 사용법은 [API 키](../api-keys.md)를 참고하세요.

기본 경로: `/membership/apiKeys`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | Settings.Edit | 교회의 키를 최신순으로 나열. 체크인 스테이션 키는 제외됨. 저장된 해시는 절대 반환하지 않음. 각 항목에는 `id`, `name`, `prefix`, `scopes`, `lastUsedAt`, `expiresAt`, `createdAt`이 있고, 키가 묶인 `churchId`, `personId`, `userId`도 포함 |
| GET | `/scopes` | JWT | Settings.Edit | `{ scopes }`: 키에 줄 수 있는 모든 범위 이름 |
| POST | `/` | JWT | Settings.Edit | 호출자의 사용자, 교인, 교회에 묶인 키를 생성. 본문: `{ name, scopes, expiresAt? }`(배열이 아닌 객체 하나). `scopes`는 배열이거나 공백 또는 쉼표로 구분된 문자열. 비워 두면 키는 호출자의 모든 권한을 가짐. 응답은 키 기록에 더해 원시 값 `cak_<prefix>.<secret>`인 `key`를 포함하며, 이 값은 이때 한 번만 반환됨. 알 수 없는 범위 이름이면 400; 요청을 보내는 자격 증명 자체가 제한되어 있고 새 키가 그보다 많은 권한을 가지게 되면 403 |
| GET | `/stations` | JWT | Settings.Edit | 교회의 체크인 스테이션: `[{ id, name, mode, lastUsedAt }]` |
| POST | `/stations` | JWT | Settings.Edit | 체크인 스테이션을 등록하거나, `id`를 보내 이름을 바꾸거나 변경. 본문: `{ id?, name, mode }`. 새 스테이션의 응답에는 `key`(`b1s_<prefix>.<secret>`)가 포함되며, 이 값은 한 번만 반환됨. 이름이 없거나 60자를 넘거나 알 수 없는 모드이면 400; 호출자의 자격 증명이 범위로 제한되어 있으면 403 |
| GET | `/station` | Station key | — | 키가 속한 스테이션: `{ id, name, mode, churchId }`. 다른 자격 증명이면 403 |
| DELETE | `/:id` | JWT | Settings.Edit | 교회의 키 하나를 삭제. ID가 키와 일치하든 말든 `{}`를 반환 |

### 실제 로그인이 필요한 경로 {#session-only-routes}

일부 계정 경로는 일반 B1 로그인에서 발급된 토큰만 허용합니다. API 키나 OAuth 액세스 토큰은 범위와 관계없이 `403`과 `{ "errors": ["Sign in to your account to do this. Connected apps and API keys are not allowed."] }`를 받습니다. 해당 경로는 다음과 같습니다: 표시 이름, 이메일, 비밀번호 변경, 계정 삭제 또는 가장, 2단계 인증 설정, 해제, 재설정, 교회 선택 또는 가장, OAuth 앱이나 기기 승인. OAuth 토큰은 로그인 토큰으로 교환할 수도 없습니다.

## 공개 엔드포인트와 인증된 엔드포인트 {#public-vs-authenticated-endpoints}

API의 래퍼 함수가 인증 요건을 결정합니다.

- **`actionWrapper`**(그리고 그 변형인 `actionWrapperAuth`) — JWT를 기대하는 라우트에 사용합니다. 인증된 사용자 객체(`au`)를 쓸 수 있으며, `churchId`, `id`, 권한 확인이 포함됩니다.
- **`actionWrapperAnon`** — 인증이 필요 없습니다. 로그인, 등록, 공개 콘텐츠 조회, 웹훅 수신에 사용합니다.

이 문서 전체의 엔드포인트 표에서는 인증 열에 각각 **JWT**와 **Public**으로 표시합니다.

## 관련 문서

- [API 키](../api-keys.md) — 키 형식, 범위, 키 사용법
- [연결된 앱 및 OAuth](../connected-apps.md) — OAuth 클라이언트, 승인 흐름, 리프레시 토큰, 접근 취소
- [MCP 서버](../mcp.md) — MCP 클라이언트의 OAuth 탐색과 로그인
- [모듈 구조](../module-structure.md) — 컨트롤러, 리포지토리, 모델의 구성 방식
- [로컬 설정](../local-setup.md) — 개발을 위해 로컬에서 API 실행하기
