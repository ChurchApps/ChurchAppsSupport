---
title: "서버 관리"
description: "Server.Admin 사용자 전용: B1 Admin에서 2단계 인증 재설정, 계정 대리 로그인, Commons 검토, 교회 이메일 승인."
---

# 서버 관리

<div class="article-intro">

ChurchApps의 서버 관리 기능은 **Server.Admin** 권한이 있는 사용자만 사용할 수 있습니다. 이 도구들은 시스템 안의 모든 교회를 대상으로 플랫폼 운영, 지원, 문제 해결에 사용됩니다.

</div>

:::warning 접근 제한
이 페이지에서 설명하는 기능은 **Server.Admin** 권한이 필요하며, 일반 교회 관리자는 사용할 수 없습니다. 플랫폼 운영자와 지원 담당자만을 위한 기능입니다.
:::

## 서버 관리 열기

Server.Admin 권한이 있는 사용자는 B1 Admin에서 서버 관리 패널에 접근할 수 있습니다.

1. [admin.b1.church](https://admin.b1.church)에 로그인하세요.
2. [점프 메뉴](../b1-admin/introduction.md#getting-around-with-the-jump-menu)를 열고 **Settings**를 펼친 뒤 **Server Admin**을 클릭하세요. (`admin.b1.church/admin`으로 바로 이동할 수도 있습니다.)
3. 서버 관리 패널은 왼쪽에 세 그룹으로 섹션을 나열합니다. **Directory**(Churches, Users, Impersonate User), **Operations**(Today, Background Jobs, Commons, Scorecard), **System**(Translation Lookups, Server Health, Database Migrations)

## 오늘 {#today}

**Today** 섹션에는 지금 사람이 확인해야 할 내용이 표시됩니다. 현재 여섯 개의 상자 중 하나만 사용 중입니다: **Scheduled jobs**. 나머지는 **Not watched yet**이라고 표시합니다.

**Scheduled jobs**에는 **All ran on time** 또는 주의가 필요한 작업 수가 표시됩니다. 중단되었거나 계속 실패하는 작업은 상자 아래에 나열되며, 각각 실행 위치(**AWS** 또는 **GitHub**)와 마지막 성공 시각이 함께 표시됩니다. 확인 자체가 실패하면 상자에 **Couldn't check** 또는 **Couldn't check GitHub**라고 표시되므로, 실패한 확인이 좋은 소식처럼 보이지 않습니다. 페이지는 5분마다 새로 고쳐집니다.

GitHub 작업은 ChurchApps 프로덕션 서버에서만 확인되며, 이 서버는 작업 중 하나가 계속 성공하지 못하면 지원 팀에 한 번 이메일을 보냅니다. 데이터는 [`GET /membership/serverHealth/today`](./api/endpoints/membership.md#server-health)에서 가져옵니다.

## 2단계 로그인 초기화

사용자가 [2단계 로그인](../b1-admin/profile/managing-profile.md#two-factor-sign-in)을 켜 두었고 휴대폰과 백업 코드를 모두 잃어버렸다면, 서버 관리자가 이를 끌 수 있습니다.

1. 서버 관리 패널의 **Users** 섹션을 열고 사용자를 찾으세요.
2. 2단계 로그인이 켜진 사용자에게는 **Two-factor on** 배지가 표시됩니다. 옆의 **Reset 2FA**를 클릭하세요.
3. 확인 창에서 확인하세요. 상대방이 누구인지 확실히 확인한 뒤에만 진행하세요.

그러면 사용자는 비밀번호만으로 로그인하고, 프로필에서 2단계 로그인을 다시 설정할 수 있습니다. 초기화는 감사 로그에 `mfa_reset`으로 기록됩니다. 엔드포인트는 `POST /membership/users/mfa/reset/:userId`이며 Server.Admin 권한이 필요합니다.

## 사용자 대리 로그인

대리 로그인(impersonation) 기능을 사용하면 서버 관리자가 지원과 문제 해결을 위해 다른 사용자로 로그인할 수 있습니다. 사용자가 보고한 문제를 조사하거나, 교회의 시스템 설정을 돕는 데 유용합니다.

### 사용자로 대리 로그인하는 방법

1. 서버 관리 패널의 **Impersonate User** 섹션을 여세요.
2. 검색창에 사용자의 이름이나 이메일 주소를 입력하세요.
3. **Search**를 클릭하거나 Enter 키를 누르세요.
4. 검색 결과에서 대리 로그인할 사용자를 클릭하세요.
5. 나타나는 대화상자에서 대리 로그인을 확인하세요.
6. 해당 사용자로 로그인되며 그 사용자의 계정으로 이동합니다.

### 중요 참고 사항

- 대리 로그인을 하면 대상 사용자의 권한과 교회 접근 권한을 가진 새 세션이 만들어집니다.
- 다른 사용자로 대리 로그인하면 원래 관리자 세션은 종료됩니다.
- 대리 로그인 중에 한 모든 작업은 감사 추적에 기록됩니다.
- 관리자 계정으로 돌아가려면 로그아웃한 뒤 자신의 자격 증명으로 다시 로그인하세요.
- 대리 로그인은 지원에 꼭 필요할 때만 사용하고, 지원을 위해 사용자 계정에 접근할 때는 항상 사용자에게 알리세요.

### API 엔드포인트

대리 로그인 기능은 Membership API의 `/users/:userId/impersonate` 엔드포인트를 사용합니다. 기술적인 세부 사항은 [Membership 엔드포인트](/docs/developer/api/endpoints/membership#users)를 참고하세요.

### 보안 고려 사항

- 대리 로그인에는 Server.Admin 권한이 필요합니다. 이 권한은 아껴서 부여하고, 신뢰할 수 있는 플랫폼 운영자에게만 주세요.
- 모든 대리 로그인 이벤트는 관리자 사용자 ID와 대상 사용자 ID와 함께 기록됩니다.
- 대리 로그인이 일어나도 교회에는 알림이 가지 않으므로, 이 기능을 언제 어떻게 사용할지에 대한 명확한 정책을 세우세요.
- 책임 추적을 위해 대리 로그인 이벤트를 지원 티켓 시스템에 기록해 두는 것을 고려하세요.

## Commons 검토

Commons는 여러 제품에서 사용자가 제출한 콘텐츠를 위한 공유 검토 대기열입니다. WorshipCommons 찬양, Lessons.church 공과, FreeShow 템플릿, B1 웹사이트 빌더 템플릿이 제품마다 따로 있는 검토 도구를 쓰지 않고 모두 같은 대기열을 거칩니다.

### Commons 열기

1. 서버 관리 패널의 왼쪽 목록에서 **Commons**를 선택하세요.
2. 세 개의 하위 탭이 보입니다. **Queue**, **Reports**, **Assets**입니다.

제한된 **음악 편집자** 역할도 Queue 탭을 볼 수 있지만, 찬양의 권리나 라이선스를 바꾸는 제출물은 승인할 수 없습니다.

### Queue

Queue에는 모든 제품의 대기 중인 제출물이 나열되며, 제품과 자산 유형으로 필터링할 수 있습니다. 각 행은 제출물이 새 자산인지, 원작자의 수정인지, 제3자의 수정인지 보여 주며, 제출자의 승인 이력과 제출물이 기다린 시간도 함께 표시됩니다(72시간이 지나면 표시됨).

**Review**를 클릭하면 필드별 차이, 파일 미리보기, 항목의 읽기 전용 미리보기가 있는 서랍이 열립니다. **a**/**r** 단축키로 승인하거나 거절하고, **j**/**k**로 서랍을 벗어나지 않고 다음 또는 이전 제출물로 이동할 수 있습니다. 거절하려면 이유(예: quality, duplicate, licensing, ccli, ai, off-topic)를 선택하고 메모를 남겨야 합니다.

### Reports

Reports 탭은 이미 공개된 자산에 접수된 저작권 및 정책/품질 신고를 처리합니다. 저작권과 정책 및 기타 대기열로 나뉘며, 처리 완료 기록도 있습니다. 신고를 **Claim**하면 작업을 시작할 수 있고, 처리 결과(upheld, dismissed, duplicate)와 조치(none, unpublish, remove)를 정해 해결합니다.

### Assets

Assets 탭은 공개된 콘텐츠를 검색하며 찾아볼 수 있는 목록입니다. 자산을 **Feature**(제품의 홈 페이지에 강조 표시), **Unpublish**/**Republish**, 또는 **Remove**(저작권 또는 정책 사유 입력)할 수 있습니다.

찬양의 경우 이곳에서 **주일 준비 완료(Sunday-ready)** 상태가 되며, 이는 교회가 B1 Admin의 찬양 검색에서 보게 되는 배지입니다. 검토자는 자산을 열고, 각 공개된 조성(key)을 들어 보고 악보, 코드, 슬라이드가 모두 있는지 확인한 뒤 **Listened**로 표시합니다. 모든 조성이 체크되어야 비로소 주일 준비 완료 상태가 됩니다.

:::info
Commons 검토는 직원만 사용할 수 있습니다. 개별 교회는 이 대기열을 전혀 볼 수 없습니다. 개별 교회의 B1 Admin이 Commons 데이터와 접점을 갖는 곳은 [찬양 검색](/docs/b1-admin/serving/songs#free-songs-from-worshipcommons)의 "WorshipCommons — free" 섹션뿐이며, 이 섹션에는 게시된 찬양만 나타납니다.
:::

### 작성자 {#writers}

작성자 탭은 찬양 작곡자의 ChurchApps 계정을 WorshipCommons 작성자 페이지와 연결합니다. 작성자를 검색한 뒤 **Link account**를 클릭하고 계정을 고르거나, 연결을 제거하려면 **Unlink**를 클릭하세요. 연결된 계정은 작성자 페이지의 소개, 링크, 지원 링크를 편집할 수 있습니다. 공동 작곡자에게 사용하세요. 아직 작성자 기록이 없는 사람은 전체 크레딧 이름으로 연결할 수 있습니다.

기반 데이터 모델과 제출 수명 주기는 [Content Commons 아키텍처](/docs/developer/architecture/commons) 페이지를 참고하세요.

## 그룹 이메일 승인

서버 관리자가 승인하기 전까지 교회는 교회가 작성한 이메일(그룹 이메일, 양식 후속 메일, 워크플로 이메일, 계정 초대)을 보낼 수 없습니다. 이는 봇으로 등록된 교회가 공유 ChurchApps 발신 주소를 스팸에 쓰는 것을 막기 위함입니다.

1. 서버 관리 패널의 왼쪽 목록에서 **Churches**를 선택하세요.
2. 각 교회에는 **Group Email** 칩이 표시됩니다. **Approved**(초록색) 또는 **Not approved**(윤곽선만 있음)입니다.
3. 칩을 클릭하고 확인하면 교회를 승인하거나 승인을 취소할 수 있습니다.

교회 직원은 B1 Admin의 이메일 보내기 대화상자에 있는 **Request review** 버튼으로 승인을 요청합니다. 요청은 지원 주소로 이메일이 발송되며, 교회 이름, ID, 등록일, 위치, 요청자가 담깁니다. 교회는 일주일에 한 번만 요청할 수 있습니다. 일일 발송 한도와 반송 및 불만에 따른 자동 일시 중지는 [교회 작성 이메일 제한](/docs/developer/architecture/notifications#church-authored-email-limits)을 참고하세요.

## 스코어카드 {#scorecard}

**Scorecard** 섹션은 Usage Trends를 대체했습니다. 지난 12개월 완전한 달마다 한 행이 있습니다:

- **Signed In** -- 누군가 B1 Admin, B1, Lessons.church 또는 FreePlay에 로그인한 교회로, 제품별 횟수가 표시됩니다. FreePlay TV도 포함됩니다.
- **FreeShow** -- 추정치입니다. FreeShow에는 로그인이 없기 때문입니다. Google Analytics에서 그 달에 이를 연 컴퓨터 수를 3으로 나눈 값입니다.
- **Active Churches** -- 로그인한 교회와 FreeShow 추정치를 더한 값입니다.
- **Countries** -- 로그인한 교회가 있는 국가입니다.
- **New That Stayed** -- 그 달에 가입한 교회 중, 처음 90일 안에 다섯 날 이상 로그인한 교회 수입니다. 모든 교회가 90일을 채울 때까지는 비어 있습니다.
- **Cost Per Church** 및 **Equivalent Per Church** -- 활동 중인 각 교회에 서비스를 제공하는 비용과, 비슷한 도구에 대해 평균적인 교회가 지불하는 금액을 나란히 보여 줍니다.

밑줄 그은 숫자를 가리키면 계산 방법을 볼 수 있습니다. 표 아래의 **What the numbers mean**에서 각 열을 설명합니다. FreeShow에 의존하는 열은 서버에 Google Analytics가 연결될 때까지 비어 있습니다.

## 신규 교회 보고서 {#new-churches-report}

B1을 계속 사용하는 신규 교회 수를 보려면 B1 Admin에서 `/admin/report/newChurches`를 여세요. 이 보고서로 가는 메뉴 항목은 없습니다. **Start Date**와 **Application**을 고르면, 보고서가 월별로 다음을 보여 줍니다:

- 가입한 교회 수
- 다른 날 다시 돌아온 교회 수
- 5일 이상 로그인한 교회 수
- 나중 달에 로그인한 교회 수

가장 최근 달은 항상 낮게 보입니다. 그 교회들은 돌아올 시간이 거의 없었기 때문입니다.

## 데이터베이스 마이그레이션 {#database-migrations}

**Database Migrations** 탭에는 이제 관리할 것이 없습니다. Api는 데이터를 SQLite 파일에 저장하고 스스로 업그레이드합니다([스키마 변경](/docs/developer/api/database#schema-changes) 참고). 이 탭에는 "SQLite databases are upgraded automatically when the server opens them. No manual migration is required." 메모만 표시됩니다.

`GET /membership/serverHealth/migrations`는 여전히 응답하며, `storage: "sqlite"`와 빈 `modules` 목록을 반환합니다. 마이그레이션을 실행, 감지, 기록하던 라우트는 제거되었습니다.

## 연결된 앱에 서버 관리자 권한 위임하기 {#oauth-delegation}

OAuth로 연결된 앱([Claude 커넥터](/docs/b1-admin/integrations/claude) 등)은 기본적으로 **Server.Admin** 권한을 절대 받지 않습니다. 서버 관리자가 직접 등록한 앱을 연결하면, B1 Admin 동의 페이지에 **Grant full server admin access** 체크박스가 나타납니다. 이를 선택하면 앱은 교회 내 모든 권한과 함께, 다른 교회에 영향을 주는 변경을 포함한 서버 전체 관리자 권한을 얻습니다. 액세스 토큰은 최대 15분 동안 유효하며, **Server.Admin**을 잃는 즉시 갱신이 실패합니다. 신뢰하는 앱에만 활성화하세요. 전체 규칙은 [서버 관리자 위임](/docs/developer/api/connected-apps#server-admin-delegation)을 참고하세요.

## 관련 문서

- [인증 및 권한](/docs/developer/api/endpoints/authentication) -- 권한 모델과 JWT 인증
- [Membership 엔드포인트](/docs/developer/api/endpoints/membership) -- 사용자 및 교회 관리 API
- [감사 로그](/docs/b1-admin/reports/audit-log) -- 교회의 활동 로그 보기
- [Content Commons 아키텍처](/docs/developer/architecture/commons) -- 공유 자산 모델과 검토 수명 주기
