---
title: "체크인"
description: "B1Checkin, B1App, B1 Admin에서 체크인이 작동하는 방식: 출석 데이터 모델, 방으로서의 그룹, 정원 제한, 픽업 안전 규칙을 설명합니다."
---

# 체크인

<div class="article-intro">

체크인은 하나의 시스템이며 세 개의 진입점을 가집니다. 직원이 응대하거나 셀프 서비스로 사용하는 스테이션을 위한 B1Checkin 키오스크 앱, B1App 교인 포털의 셀프 체크인, 그리고 B1Admin의 관리자 측 출석 기능입니다. 세 곳 모두 핵심 Api의 같은 출석 모듈에 기록하며, 교실 배정은 전적으로 그룹이 담당합니다. 별도의 "장소"나 "방" 엔티티는 없습니다. 그 위에 아동 안전 계층이 있습니다. 방문마다의 체크인 유형, 서버 측 정원 및 봉사자 비율 게이트, 키오스크 측 연령/학년 적격성, 체크아웃 시 신뢰 픽업인 확인, 그리고 교회의 문자 메시지 제공자를 통한 부모 호출이 포함됩니다. 이 페이지는 데이터 모델, 체크인 흐름, 안전 계층, 라벨 인쇄 파이프라인을 정리합니다.

</div>

## 개요

```
┌──────────────────────────┐
│ B1Checkin (Expo 키오스크) │──┐         ┌──────────────────────────────────────────────┐
│  조회 → 가구 →            │  │         │ Api                                          │
│  그룹 → 완료/인쇄          │  │  HTTPS  │  ┌─ membership 모듈 ───────────────────────┐ │
├──────────────────────────┤  ├───────▶ │  │ 교인 · 가구 · 그룹                       │ │
│ B1App (셀프 체크인)       │──┤         │  └─────────────────────────────────────────┘ │
│  /mobile/checkin 화면     │  │         │  ┌─ attendance 모듈 ───────────────────────┐ │
├──────────────────────────┤  │         │  │ campuses → services → serviceTimes      │ │
│ B1Admin (직원)            │──┘         │  │ groupServiceTimes  (방 배정)             │ │
│  설정 · 보고서 ·           │            │  │ sessions ← visitSessions → visits       │ │
│  라벨 디자이너            │            │  │ labelTemplates                          │ │
└──────────────────────────┘            │  └─────────────────────────────────────────┘ │
                                        └──────────────────────────────────────────────┘

라벨 인쇄 경로(키오스크 전용):
POST /attendance/visits/checkin ──▶ { securityCode, streaks }
  └▶ LabelHelper (라벨 템플릿, 또는 기본 제공 HTML 대체본)
       └▶ LabelRenderer → HTML 문서 + 인라인 SVG 바코드
            └▶ PrintUI: WebView 렌더링 → ViewShot JPG 캡처
                 └▶ printer-helper native module → Brother QL / Zebra / ZPL, TSPL, ESC/POS
```

| 화면 | 저장소 | 스택 | 역할 |
|---------|-------|-------|------|
| 키오스크 | `B1Checkin` | Expo / React Native, expo-router 파일 라우팅. Android, Amazon Fire, iOS용 EAS 빌드. `expo-updates`로 OTA 업데이트 | 라벨 인쇄와 확인된 체크아웃이 가능한, 직원이 응대하거나 셀프 서비스로 쓰는 스테이션 |
| 셀프 체크인 | `B1App` | Next.js(b1.church 교인 포털) | 로그인한 교인이 휴대폰으로 가구를 체크인함. 인쇄 없음 |
| 관리자 | `B1Admin` | React SPA | 예배 구조 설정, 그룹을 예배 시간에 배정, 라벨 디자인, 수동 출석 기록, 보고서 실행 |

세 곳 모두 `ApiHelper`를 통해 같은 두 API 모듈을 호출합니다. 교인, 가구, 그룹을 담당하는 **MembershipApi**(`/membership`)와, 아래의 모든 기능을 담당하는 **AttendanceApi**(`/attendance`)입니다.

## 데이터 모델 (`Api/src/modules/attendance`)

| 엔티티 / 테이블 | 주요 필드 | 의미 |
|----------------|-----------|---------|
| `campuses` | name, address | 여기서는 더 이상 사용하지 않음. 캠퍼스는 membership 모듈(`/membership/campuses`)에서 관리되며, attendance 쪽 복사본은 레거시 읽기 전용으로 고정됨(`models/Campus.ts`) |
| `services` | campusId, name | 반복되는 모임. 예: "Sunday Morning"(`models/Service.ts`) |
| `serviceTimes` | serviceId, name, dayOfWeek, startTime, endTime, checkinOpenMinutes, checkinCloseMinutes | 예배 안의 시간대. 예: "9:00 AM"(`models/ServiceTime.ts`). 일정 열은 선택 사항이며, [체크인 시간대](#scheduled-check-in-windows)를 결정합니다 |
| `groupServiceTimes` | groupId, serviceTimeId | 조인 테이블. 어떤 그룹(교실)이 어떤 예배 시간에 모이는지 정함(`models/GroupServiceTime.ts`) |
| `sessions` | groupId, serviceTimeId, sessionDate | 하루에 한 그룹이 가지는 모임 1회. 체크인 시점에 지연 생성됨(`models/Session.ts`) |
| `visits` | personId, serviceId, visitDate, checkinTime, securityCode, checkinType, checkedInById, checkoutTime, checkedOutBy, checkedOutById | 하루에 한 사람이 출석한 기록(`models/Visit.ts`). `checkinType`은 `member` / `guest` / `volunteer`(NULL = 레거시 교인). 키오스크가 설정하며 정원/비율 게이트가 사용함. `checkedInById`는 가구를 체크인한 교인 본인입니다([누가 체크인했는지](#who-checked-in) 참조). 읽을 때 임시 `checkedInBy` 표시 이름이 채워지며 저장되지는 않습니다. `checkoutTime` / `checkedOutBy` / `checkedOutById`는 체크아웃할 때 기록됩니다. |
| `visitSessions` | visitId, sessionId | 방문이 포함하는 세션. 두 예배 시간에 체크인한 아이는 두 행을 가짐(`models/VisitSession.ts`) |
| `labelTemplates` | name, labelType(`nametag`/`pickup`), width, height, isDefault, content(JSON 블록) | 디자인 가능한 라벨 레이아웃(`models/LabelTemplate.ts`) |

### 완료된 체크인의 저장 방식

`VisitController.postCheckin`(`Api/src/modules/attendance/controllers/VisitController.ts`)이 `POST /attendance/visits/checkin?serviceId=&peopleIds=`를 처리합니다. 요청 본문은 `Visit` 객체의 배열이며, 각 객체는 `visitSessions`를 가지고, 그 안의 `session`은 `(serviceTimeId, groupId)` 쌍만 지정합니다. 그다음 서버는 다음을 수행합니다.

1. **요청자를 제한합니다.** 직원이 아닌 호출자(교인의 셀프 체크인)는 자신의 가구로만 제한되며, `checkinType`이 `member`가 아닌 값은 지워지고, `checkedInById`는 자신의 `au.personId`로 강제됩니다. 직원이나 키오스크 호출자는 제출된 `checkedInById`를 `CheckedInByHelper.keepChurchPeopleOnly()`(`helpers/CheckedInByHelper.ts`)가 교회의 현재 교인으로 확인한 경우에만 유지합니다. 그 밖의 값은 지워지므로, 클라이언트가 외부인에게 체크인을 돌릴 수 없습니다.
2. **쓰기 전에 정원과 비율을 확인합니다.** `evaluateGates()` → `CheckinGateHelper.evaluate()`가 대상 방마다 정원, 손님 정원, 닫힘 여부, 현재 인원 대비 봉사자 비율을 확인합니다. postCheckin은 **트랜잭션이 아니므로**, 게이트는 첫 저장 전에 실행되어야 합니다. 심각한 위반이 있으면 문제가 된 방을 명시한 409가 반환되며 아무것도 저장되지 않습니다. [정원 및 봉사자 비율 게이트](#capacity-and-volunteer-ratio-gates)를 참고하세요.
3. **세션을 지연 방식으로 확인합니다.** `getSessionId()`가 `(groupId, serviceTimeId, today)`에 대한 `sessions` 행을 찾거나 만듭니다. 세션 ID는 날짜별로 프로세스 안에서 캐시됩니다. "오늘"은 항상 예배가 열리는 달력 날짜이며 서버의 날짜가 아닙니다: `CheckinDays`(`helpers/CheckinDays.ts`)가 `CheckinTimeZoneHelper`가 불러온 시간대(캠퍼스, 그다음 교회 순; 아메리카 대륙 밖이고 시간대를 설정한 적 없는 교회는 UTC를 유지)로부터 이를 결정합니다. 새 세션은 `session.created` 웹훅을 발송합니다. 반복문은 `await`를 쓰는 `for..of`입니다. 예전의 fire-and-forget `forEach(async …)`는 저장과 경합하여 첫 세션 생성 시 sessionId를 NULL로 기록했습니다(수정됨. 반복문 옆 코드 주석에 기록됨).
4. **그날의 기록을 제자리에서 갱신합니다.** `CheckinPlanHelper.plan`이 제출된 집합을 그 사람들이 그 예배에 오늘 이미 가진 방문과 비교하여, 추가, 변경, 제거할 항목을 계산합니다. 변경 사항은 `withAttendanceTransaction` 안에서 함께 기록됩니다. 가족을 다시 체크인하는 것은 추가가 아니라 "이것이 현재 상태다"라는 멱등성 있는 작업이며, 방문 ID는 그대로 유지됩니다. 이미 `checkoutTime`이 있는 방문은 절대 건드리지 않습니다. 데려간 자녀를 다시 체크인하면 새 방문이 만들어집니다. 대신 `?checkDuplicates=true`를 전달하면 쓰지 않고 `{ duplicates: [personId…] }`를 반환합니다. 키오스크가 덮어쓰기 전에 경고할 때 이 방식을 씁니다.
5. **배치당 보안 코드 하나를 만듭니다.** `SecurityCodeHelper.generate()`는 `23456789BCDFGHJKLMNPQRSTVWXYZ` 알파벳에서 4자리 코드를 만듭니다(모음과 헷갈리기 쉬운 문자가 없으므로 코드가 단어를 이루거나 잘못 읽히지 않습니다). 서버는 같은 교회의 같은 날 열린 방문과 충돌하면 다시 시도하며, 배치의 모든 방문에 이 코드를 찍습니다.
6. **`{ streaks, securityCode }`를 반환합니다.** `streaks`는 personId를 연속 출석 주 수에 대응시키며, 키오스크는 이정표(5주마다)에 색종이 효과로 축하합니다.

### 누가 체크인했는지 {#who-checked-in}

`visits.checkedInById`(기존 컬럼이며 마이그레이션 없음)는 가구를 체크인한 성인을 기록합니다. B1Checkin은 `app/lookup.tsx`에서 이를 설정합니다. 가구를 불러온 뒤 조회된 사람에 대해 `VisitHelper.getCheckedInById()`를 호출합니다(`householdRole`과 `birthDate`를 담은 가구 목록에서 다시 읽음). 규칙은 의도적으로 보수적입니다. `householdRole: "Child"`가 아니어야 하며, 생년월일을 알고 있으면 18세 이상(`EligibilityHelper.ageInMonths >= 216`)이어야 합니다. 생년월일이 없으면 `Head` 또는 `Spouse`만 해당합니다(`Other`는 손자녀나 위탁 자녀일 수 있습니다). 그 밖의 경우에는 아무도 기록하지 않습니다(`""` → `undefined`). `CachedData.checkedInById`는 사람을 선택할 때마다, 그리고 완료 후에 초기화되며, `VisitHelper.stampCheckedInBy()`가 제출 시점에 대기 중인 모든 방문에 이를 기록하므로 지난주에서 넘어온 방문이 오래된 값을 갖지 않습니다. B1App 셀프 체크인은 이 값을 보내지 않으며, 서버가 호출자를 기록합니다.

이름은 읽을 때 `CheckedInByHelper`가 한 번의 일괄 `MembershipModuleGateway.loadPeople` 호출로 확인합니다(삭제되었거나 알 수 없는 사람은 `""`).

### 체크인 세부 정보 읽기

- `GET /attendance/visitsessions?sessionId=`는 각 포함된 `visit`에 `checkinTime`, `checkedInBy`, `checkoutTime`, `checkedOutBy`를 반환합니다(`personId`, `checkinType`과 함께. `VisitSessionRepo`가 `visits`와 조인합니다).
- `GET /attendance/attendancerecords?personId=` 기록도 같은 네 필드를 담습니다(`AttendanceRepo`).
- `GET /attendance/visitsessions/download/:sessionId` 행은 `toSessionDownloadRow()`(`VisitSessionController.ts`)로 만들어지며, `checkinTime`, `checkedInBy`, `checkoutTime`, `checkedOutBy`, `checkinType`을 추가합니다.

B1Admin은 이 값을 `B1Admin/src/attendance/checkinDetails.ts`(`checkinDetailColumns`: Checked In, Checked In By, Checked Out, Picked Up By)의 한 열 정의로 렌더링합니다. `visibleCheckinColumns()`는 항상 Checked In을 보여 주고, 어떤 행에라도 값이 있을 때만 나머지 열을 추가합니다. 이 열은 세션 명단(`groups/components/SessionAttendance.tsx`. CSV에도 열을 추가하며, 시각은 시계 형식으로 바꾸고 `checkedOutBy`는 `pickedUpBy`로 이름을 바꿈), 교인별 이력(`people/components/PersonAttendance.tsx`), 출석 페이지의 **Today** 방 명단(`attendance/components/RoomRosterDialog.tsx`)이 함께 사용합니다. 명단은 `GET /attendance/sessions?groupId=`를 불러와 오늘 날짜(브라우저의 현지 날짜)인 세션만 남기고, 각 세션의 visitSessions를 가져오며, `GET /membership/people/ids`로 이름을 확인하고, `checkinTime`으로 정렬합니다. 그리고 `checkoutTime`이 없는 행에서 `"{checkedIn} checked in, {stillHere} not picked up yet"`(체크인 N명, 아직 픽업 전 M명)을 요약합니다. 오늘 세션이 둘 이상의 예배 시간에 걸쳐 있을 때만 예배 시간 열이 나타납니다.

새 출석이 있는 각 방문은 `attendance.recorded` 웹훅도 발송합니다. 같은 방을 다시 제출해도 다시 발송되지 않습니다. 읽기 쪽인 `GET /attendance/visits/checkin`은 사람들의 방문을 **마지막으로 기록된 날짜**부터 반환합니다. 그날이 지난주라면 id를 제거하므로, 클라이언트는 지난주 방 선택을 미리 채운 복사본을 받으며, 이것은 새 기록으로 저장됩니다. `VisitController.dropClosedTemplateSessions()`는 먼저 그 이전 날짜 템플릿에서 그룹이 `checkinClosed`이거나 예배 시간의 체크인 기간이 지금 닫혀 있는 세션을 제외하므로, 기억된 선택 때문에 배치 전체가 거부되지 않습니다. 오늘의 방문은 그대로 유지되며, 다만 이미 데려간 방문은 id와 방 정보 없이 돌아오므로 다시 체크인하려면 사람이 방을 골라야 합니다.

### 체크아웃

두 엔드포인트가 흐름을 완성합니다(`VisitController`).

- `GET /attendance/visits/code/:code` — 그 보안 코드를 가진 현재의 체크아웃되지 않은 방문, 세션이 채워진 상태. "현재"(`CheckinDays.isCurrent`)는 예배가 열리는 날짜가 오늘이거나, 지난 12시간 안에 체크인되었다는 뜻이므로, 자정을 넘기는 행사에서도 자녀를 여전히 데려갈 수 있습니다.
- `GET /attendance/visits/active?peopleIds=a,b,c`: 나열된 사람들의 현재의 체크아웃되지 않은 방문(같은 규칙)(id와 세션)(`VisitRepo.loadActiveTodayByPeople`, `personId IN (...)`을 가진 `loadByCodeToday` 쿼리). `code/:code`와 같은 권한 확인(`attendance.view` 또는 `attendance.checkin`)을 씁니다. 인쇄된 코드가 없을 때 이름이나 전화번호로 체크아웃하는 기능을 뒷받침합니다.
- `POST /attendance/visits/checkout` — 본문 `{ visitIds, checkedOutBy?, checkedOutById? }`. `checkoutTime`과 픽업한 사람을 기록하고, 방문마다 `attendance.checkout` 웹훅을 보냅니다. 나열된 방문만 변경되므로 아이별 체크아웃이 가능합니다. 키오스크가 일부만 보내면 나머지는 같은 코드 아래 열린 상태로 남습니다.

권한: 키오스크는 `attendance.checkin`으로 인증합니다. 이 권한은 체크인/체크아웃/라벨 템플릿 기능만 정확히 부여하며, `people.view`가 없어도 키오스크에 필요한 가구 조회(전화번호/이름 검색, 체크인 모델의 가구 구성원, 가구 픽업 목록)를 함께 허용합니다. B1Checkin의 `SessionHelper.filterChurches`는 계정이 `Attendance/Checkin` 또는 `Attendance/Edit`를 가진 교회만 보여 줍니다. `Checkin`은 더 이상 Everyone(역할 없음) 권한에 포함되지 않으므로(`RoleHelper`와 마이그레이션 `2026-11-01_remove_everyone_checkin`), 실제 역할을 통해 부여해야 합니다. `attendance.view`/`attendance.edit`는 보고와 수동 입력을 담당하며, 구조(예배, 예배 시간, 그룹 배정)는 `services.edit`가 필요합니다. 교인 셀프 체크인(B1App)에는 어떤 권한도 필요하지 않습니다. 교회에 연결된 교인이 있는 인증 사용자라면 누구나 `GET`/`POST /attendance/visits/checkin`을 호출할 수 있으며, 서버는 제출된 `personId`를 호출자 자신의 가구로 제한합니다(그 밖에는 403). 이 울타리 덕분에 다른 가족의 `securityCode`를 읽을 수 없습니다. 교인 자격이 곧 권한이며, 교인이 기능을 *볼 수 있는지*는 교회의 B1App 탐색 탭으로 제어합니다. 나머지 체크인 엔드포인트(`code/:code`, `checkout`, `guardians`, `CheckinController`)는 여전히 키오스크와 직원 전용입니다.

### 관리되는 체크인 스테이션 {#managed-check-in-stations}

키오스크는 보통 로그인한 직원 사용자의 JWT로 실행됩니다. 등록하면 **스테이션**이 됩니다. 스테이션은 `scopes`가 정확히 `station:self`, `station:manned`, `station:checkout` 중 하나인 `apiKeys` 행이며(`Api/src/shared/auth/station.ts`), `b1s_<prefix>.<secret>` 형식의 베어러 토큰으로 제시됩니다.

- `POST /membership/apiKeys/stations`(`settings.edit`) — `{ name, mode }`(이름 1~60자)는 키를 만들고 `{ id, name, mode, key }`를 `Cache-Control: no-store`와 함께 한 번만 반환합니다. `id`를 넣으면 기존 스테이션 키의 이름을 바꾸거나 모드를 변경합니다. `GET /membership/apiKeys/stations`(`settings.edit`)는 `{ id, name, mode, lastUsedAt }`를 나열합니다. 취소는 일반 `DELETE /membership/apiKeys/:id`를 사용합니다. 스테이션 키는 `GET /membership/apiKeys`에서 걸러지므로, 통합 키 사이에 나타나지 않습니다.
- `GET /membership/apiKeys/station` — 스테이션 주체만 호출할 수 있으며, `{ id, name, mode, churchId }`를 반환합니다.
- `CustomAuthProvider`는 `b1s_` 토큰을 처리합니다(`station:` 스코프는 `b1s_` 접두사와 함께일 때만 인정되며, 그 반대도 마찬가지). 그 결과 `apiName: "B1Station"`, 키 ID를 `id`로 하고 `personId`가 없으며 `Attendance__Checkin`만 가진 `Principal`이 되고, `lastUsedAt`을 갱신합니다. 등록한 사용자의 역할은 절대 상속되지 않습니다. 그다음 `stationAccess(mode, method, path)`가 정확한 경로만 허용 목록에 두며, 그 밖의 요청은 아무 주체도 아닌 것으로 인증됩니다. 모든 모드에서 GET `membership/{apiKeys/station, campuses, groups, people/search, people/search/phone, people/ids, people/household/:id}`와 `attendance/{services, servicetimes, groupservicetimes, labeltemplates, checkin/settings, visits/availability, visits/code/:code}`가 허용됩니다. `GET`/`POST attendance/visits/checkin`과 `POST membership/people/stationGuest`는 체크아웃 모드를 제외하고 허용됩니다. `GET attendance/visits/active`, `GET membership/householdPickup/:id`, `POST attendance/visits/checkout`은 셀프 모드를 제외하고 허용됩니다. 실시간 데스크, 방 이동, 유형 수정, 문자, 그 밖의 사람 라우트는 항상 거부됩니다.

키오스크에서 `SessionHelper.enroll()`(관리 설정 → **Register station**(스테이션 등록))은 현재 모드를 전송하고, 직원 JWT를 삭제하며, `{ api, church, key, id }`를 `stationCredentials` 아래 SecureStore에 저장합니다(AsyncStorage에는 저장하지 않음. 웹 빌드는 메모리에 보관하므로 새로고침하면 사라짐). `restore()`는 부팅 시 스테이션 자격 증명을 우선 사용하며, 401/403이면 버립니다. 등록된 스테이션이 어떤 화면에 있는 동안 `usePrivacyTimer`는 15초마다 `SessionHelper.refreshDevice()`를 호출합니다. 모드가 바뀌면 가족 정보를 지우고 새 `home`으로 재설정합니다. 401/403(취소됨)이면 세션을 지우고 로그인 화면으로 돌아갑니다. 직원 로그인(`SessionHelper.save`)은 저장된 스테이션 자격 증명을 삭제합니다. B1Admin은 실시간 체크인의 **Stations** 탭에서 스테이션을 관리합니다.

## 그룹이 방 배정을 담당합니다

시스템 어디에도 방이나 교실 엔티티가 없습니다. "방"은 `trackAttendance`가 켜져 있고 `groupServiceTimes`를 통해 하나 이상의 예배 시간에 연결된 교인 **그룹**입니다. 키오스크 동작을 결정하는 그룹 필드(`Api/src/modules/membership/models/Group.ts`)는 다음과 같습니다.

| 필드 | 효과 |
|------|--------|
| `trackAttendance` | 그룹이 출석에 참여함. B1Admin의 설정 트리는 `groupServiceTimes` 행이 없는 `trackAttendance` 그룹을 미배정으로 표시함 |
| `parentPickup` | 아이 방을 표시함. 이 방에 체크인하면 방문이 "자녀" 방문이 되어 가족 픽업 라벨이 인쇄되고, 이름표에 보안 코드가 찍힘 |
| `printNametag` | 이 그룹에 체크인할 때 이름표를 인쇄할지 여부 |
| `capacity` / `guestCapacity` / `checkinClosed` | 방 정원 제한과 강제 "닫힘" 스위치. 체크인 게이트가 서버 측에서 강제함(B1Admin의 그룹 설정 "Check-In Capacity"에서 편집) |
| `volunteerRatio` / `minVolunteers` | 아이 대 봉사자 비율과 최소 봉사자 인원. 교회 전체의 `ratioEnforcement` 설정에 따라 강제됨 |
| `minAgeMonths` / `maxAgeMonths` / `minGrade` / `maxGrade` | 키오스크 쪽에서 방을 강조하거나 흐리게 하는 데 쓰는 연령/학년 적격성 범위 |

모든 클라이언트가 같은 방식으로 데이터를 정규화합니다(예: `B1Checkin/app/services.tsx`, `B1App/src/app/[sdSlug]/mobile/components/screens/CheckinPage.tsx`). `GET /attendance/servicetimes?serviceId=`, `GET /attendance/groupservicetimes`, `GET /membership/groups`를 병렬로 불러온 뒤, 각 예배 시간에 대해 `groupServiceTimes` 행이 그 예배 시간을 가리키는 그룹들을 모아 `serviceTime.groups`에 넣습니다. 이 배열이 방 선택기에 표시되며, 그룹의 `categoryName`으로 정리됩니다.

배정은 B1Admin의 그룹 페이지에서 편집합니다(`B1Admin/src/groups/components/ServiceTimesEdit.tsx`, `POST`/`DELETE /attendance/groupservicetimes`). 캠퍼스 → 예배 → 예배 시간 → 그룹의 전체 트리는 `GET /attendance/attendancerecords/tree`를 통해 `B1Admin/src/attendance/components/AttendanceSetup.tsx`에서 시각화됩니다.

:::info
그룹이 유일한 진실 원천이므로, 같은 그룹 소속 정보가 키오스크 라우팅, B1Admin 그룹 페이지의 명단형 출석, 출석 보고를 모두 뒷받침합니다. 그룹을 예배 시간에 배정하는 것만으로 체크인 목적지가 되는 데 충분합니다.
:::

## 아동 안전

### 체크인 유형 {#check-in-types}

모든 방문에는 `checkinType`이 있습니다. `member`, `guest`, `volunteer` 중 하나이며, NULL이면 레거시/교인입니다. 유형은 **키오스크 쪽에서** 선택합니다. 펼쳐진 교인 행의 Member / Guest / Volunteer 칩(`B1Checkin/src/components/MemberServiceTimes.tsx`)으로 고르며, 완료 시 대기 중인 각 방문에 찍힙니다(`app/checkinComplete.tsx`, 기본값 `member`). 서버는 게이트에서 이 값을 사용합니다. 봉사자는 정원에 더하지 않고 비율 충족에 포함되며, 손님은 `guestCapacity`에 포함됩니다.

### 정원 및 봉사자 비율 게이트 {#capacity-and-volunteer-ratio-gates}

`CheckinGateHelper.evaluate()`(`Api/src/modules/attendance/helpers/CheckinGateHelper.ts`)는 저장 전에 `postCheckin` 안에서 실행됩니다(이 엔드포인트는 트랜잭션이 아니므로, 저장 전 게이트가 정확성의 메커니즘입니다). 대상 그룹마다 현재 인원(`VisitRepo.countActiveByGroupToday`)을 불러오고, membership 모듈 게이트웨이를 통해 그룹 설정을 가져온 뒤 위반을 분류합니다.

- **심각(항상 차단):** `checkinClosed`(도착하는 사람에 대해서만 적용됩니다. 그 사람이 오늘 이미 가지고 있는 세션은 이 규칙에 걸리지 않으므로, 직원이 방을 닫은 뒤에도 가구가 기존 방문을 다시 보내면 거부되지 않습니다), `현재 + 들어오는 인원 > capacity`, 손님 수가 `guestCapacity` 초과. 배치는 `409 { error: "capacity", groups: [{ groupId, groupName, reason }] }`로 거부되며, 키오스크는 문제가 된 방의 이름을 보여 줍니다.
- **비율(경고 또는 차단):** 봉사자가 `minVolunteers`보다 적은 방, 봉사자가 전혀 없는 방, 또는 `아이 수 > 봉사자 수 × volunteerRatio`인 방에 들어오는 봉사자가 아닌 인원. 심각도는 교회별 `ratioEnforcement` 설정을 따릅니다(`"warn"`이 기본값, `"block"`도 가능. B1Admin의 Manage Church → Check-In, `CheckinSettingsEdit.tsx`에서 편집). 경고 모드에서는 클라이언트가 `acknowledgeWarnings=true`를 붙여 다시 제출하지 않으면 `409 { warning: true, error: "ratio", … }`를 반환합니다. 이 재제출이 키오스크의 직원 확인 우회 절차입니다.

### 예약된 체크인 시간대 {#scheduled-check-in-windows}

예배 시간에는 선택적으로 주간 일정을 둘 수 있습니다. `dayOfWeek`는 0~6(0 = 일요일), `startTime`/`endTime`은 `HH:mm`, `checkinOpenMinutes`, `checkinCloseMinutes`입니다. 이는 B1Admin의 **Attendance → Setup** 예배 시간 양식(`B1Admin/src/attendance/components/ServiceTimeEdit.tsx`, "Check-in Schedule")에서 편집합니다. `CheckinGateHelper.hasSchedule()`은 `dayOfWeek`와 `startTime`이 모두 설정된 경우에만 예배 시간을 예약된 것으로 봅니다. 일정이 없는 시간은 시간 기준으로 제한하지 않습니다. `isServiceTimeOpen()`은 현지 벽시계 시간(`DateHelper.toChurchTime`)으로 시간대를 계산합니다. 시간대는 `CheckinTimeZoneHelper.load()`(`Api/src/modules/attendance/helpers/CheckinTimeZoneHelper.ts`)가 예배 시간마다 결정합니다. 우선순위는 예배 캠퍼스(`service.campusId`, `MembershipModuleGateway.loadCampusTimeZones` 경유)의 `timezone`이 먼저이고, 다음은 교회의 `timeZone`(B1Admin 교회 정보에서 설정), 그다음은 `timezone`이 있는 제거되지 않은 첫 캠퍼스(`loadCampusTimeZone`)이며, 마지막이 `America/New_York`입니다. 캠퍼스를 먼저 보는 이유는 대부분의 교회가 교회 시간대로 `America/New_York`이 소급 입력되어 있었기 때문입니다. 아래의 목록 조회 및 게시 경로는 모두 같은 방식으로 시간대를 결정합니다. 시간대 창은 시작 전 `checkinOpenMinutes`부터 종료 후 `checkinCloseMinutes`까지이며(종료 시간이 없으면 시작 후), 자정이나 주 경계를 넘는 창도 처리합니다.

이 창은 두 곳에서 강제됩니다.

- **목록 조회:** `GET /attendance/servicetimes`는 각 행에 계산된 `checkinOpen` 불리언을 붙입니다. B1App 셀프 체크인(`CheckinPage.tsx`)과 B1Checkin의 예배 선택 화면(`app/services.tsx`)은 모든 시간을 유지합니다. 어떤 예배의 모든 시간이 닫혀 있으면, 가장 빨리 열리는 시간을 보여 줍니다(B1App에서는 "Check-in opens Sun 9:30 AM.", B1Checkin에서는 "Check-in for this service opens Sun 9:30 AM.". `CheckinHelper.opensLabel` / `ServiceTimeHelper.getOpensLabel`에서 가져옴). 열리는 시간을 계산할 수 없으면 "Check-in isn't open for this service right now."로 대체합니다(키오스크에는 다른 예배를 고를 수 있도록 뒤로 가기 버튼이 있습니다). 그 밖의 닫힌 시간은 선택할 수 없는 "Closed" / "Closed · opens 9:30 AM" 행으로 표시됩니다. B1Checkin의 가구 화면(`MemberServiceTimes.tsx`)은 기기 시계로(교회의 시간대가 아니라 기기의 시간대로) `ServiceTimeHelper.isCheckinOpen()`을 사용해 열림 여부를 실시간으로 다시 계산합니다. 그래서 계속 켜져 있는 키오스크도 정확한 시간에 열리고 닫힙니다. 또 그 사람이 이미 체크인한 닫힌 시간에는 "Kids Room 1 · Checked in"(그룹 이름)을 표시합니다.
- **게시:** `evaluateGates()` 안에서 정원/비율 평가 전에 `findClosedServiceTimeGroups()`가 실행됩니다. 대상 세션의 예배 시간이 창 밖이면 배치를 `409 { error: "notOpen", groups: [{ groupId, groupName, reason: "notOpen" }] }`로 거부합니다. 가구의 기존 방문은 체크인할 때마다 다시 게시되므로, 그 사람이 이미 가진 세션(기존 방문의 `personId|sessionId`)은 이 게이트를 건너뜁니다. 그래서 이른 창이 닫혔다는 이유로 나중에 열리는 예배 시간이 거부되지 않습니다. B1Checkin은 이를 하드 게이트 화면에 "check-in isn't open right now"(정원 위반은 여전히 "room is full or closed")라는 사유로 표시합니다.

### 연령/학년 적격성(키오스크 쪽) {#agegrade-eligibility-kiosk-side}

방 적격성은 권고용 UI이며, 키오스크에서 평가하고 서버는 강제하지 않습니다. `B1Checkin/src/helpers/EligibilityHelper.ts`는 교인의 생년월일/학년을 그룹의 `minAgeMonths`/`maxAgeMonths`/`minGrade`/`maxGrade`와 비교하며(학년 순서: PreK, K, 1–12, Graduated), `eligible` / `ineligible` / `unknown`을 반환합니다. 데이터가 없으면 `unknown`이 되며, 방을 절대 숨기지 않습니다. 나이와 학년은 교회의 **학년 진급일**(`gradePromotionDate` 설정, `"MM-DD"`, `B1Admin/src/settings/components/GradePromotionSettingsEdit.tsx`에서 편집)을 기준으로 계산합니다. 키오스크는 `GET /attendance/checkin/settings`(`{ gradePromotionDate, checkinAnnouncement }`를 반환)에서 이 값을 가져오며, `resolveAsOfDate`가 오늘 이전 또는 오늘인 가장 최근 발생일을 고릅니다. 방 선택기는 적격한 방을 강조하고 부적격한 방은 흐리게 표시합니다. 흐려진 방을 고르려면 직원 확인이 필요합니다.

### 신뢰 픽업과 미승인 픽업 {#trusted-and-not-authorized-pickup}

픽업 인원은 가구마다 두는 membership 엔티티입니다. `householdPickupPeople`(`Api/src/modules/membership/models/HouseholdPickupPerson.ts`. householdId, 선택적 personId, name, photoUrl, relationship, `status`인 `trusted` / `notAuthorized`, notes)입니다. CRUD는 `GET /membership/householdpickup/:householdId`(키오스크가 읽을 수 있도록 인증된 교회 사용자 누구나 가능)와 `people.edit`로 제한된 `POST` / `DELETE`입니다. 직원은 교인 페이지의 **Pickup** 카드(`B1Admin/src/people/components/PickupPeople.tsx`)에서 목록을 관리합니다. 사진, 관계, Trusted/Not Authorized 상태 칩을 다룹니다. `personId`가 있는 항목은 그 사람의 전화번호도 `tel:` 링크로 표시합니다(휴대폰, 집, 직장 순으로, `GET /membership/people/ids`를 통해).

체크아웃(`B1Checkin/app/checkout.tsx`)에서 키오스크는 가구의 픽업 목록을 불러옵니다. `trusted` 항목은 가구 성인 사진 격자와 함께 누를 수 있는 픽업 카드로 표시됩니다. 직접 입력한 "Other" 이름은 `notAuthorized` 항목과 퍼지 매칭됩니다(레벤슈타인 거리, `src/helpers/PickupMatchHelper.ts`). 일치하면 경고 시트와 직원용 **Override**(우회) 버튼으로 체크아웃이 차단됩니다. 우회 기록은 방문 자체에 남습니다. 일반 `POST /attendance/visits/checkout`을 통해 `checkedOutBy`를 `"OVERRIDE: {name}"`으로 보내며, 서버는 그 값을 210자로 자르고 ` [station <apiKeyId>]`(스테이션 키 주체) 또는 ` [staff <userId>]`를 덧붙이므로, 별도의 감사 테이블이 아니라 출석 기록과 `attendance.checkout` 웹훅에 남습니다. 공용 스테이션은 자원봉사자가 아니라 스테이션을 기록합니다.

서버는 키오스크의 사본이 오래되었을 수 있으므로 목록을 다시 확인합니다. `checkedOutBy`가 `OVERRIDE: `로 시작하지 않는 한, `VisitController`는 체크아웃되는 모든 가구의 픽업 불가 인원(`MembershipModuleGateway.loadNotAuthorizedPickups`)을 불러와 같은 매칭을 실행합니다(`Api/src/modules/attendance/helpers/PickupMatchHelper.ts`, 이는 키오스크의 사본과 같은 상태를 유지해야 함). 일치하면 `409`와 `notAuthorized: true`를 반환하고 아무도 체크아웃하지 않으며, 그러면 키오스크(`src/hooks/usePickupReview.ts`)는 **Override**와 함께 일반 경고를 표시합니다.

### 부모 호출과 긴급 방송 {#page-a-parent-and-emergency-broadcast}

`CheckinController`(`Api/src/modules/attendance/controllers/CheckinController.ts`, `/attendance/checkin`)는 두 개의 SMS 엔드포인트를 노출합니다.

- `POST /page` — `{ visitId, message }`: 체크인한 아이 한 명의 가구 성인에게 호출을 보냅니다. B1Admin의 **Live Check-in**(실시간 체크인)에서 호출됩니다(`B1Admin/src/attendance/components/LiveAction.tsx`의 명단 행에 있는 **Page parent**(보호자 호출)).
- `POST /broadcast` — `{ serviceId, message }`: 예배의 활성 체크인에 대해 모든 가구 성인에게 문자를 보냅니다. B1Admin 실시간 체크인의 **Emergency broadcast**(긴급 알림) 대화상자에서 호출되며, 이 대화상자는 확인을 위해 `SEND`를 입력해야 합니다. 두 B1Admin 버튼 모두 클라이언트 측에서 `attendance.edit` 권한이 필요합니다. 엔드포인트 자체는 여전히 `attendance.checkin` 사용자 JWT를 수락하지만, 스테이션 키는 거부됩니다. B1Checkin에는 더 이상 호출과 긴급 알림이 없습니다.

두 기능 모두 membership 게이트웨이로 가구 성인을 찾은 뒤, 발송을 **`MessagingModuleGateway.sendBulkText`**(`Api/src/shared/modules/MessagingModuleGateway.ts`)에 넘깁니다. 이것은 교회가 설정한 문자 제공자(`@churchapps/texting`: TextInChurch, Clearstream, MutualMinistry. 내장 SMS 발송기는 없음)로 들어가는 모듈 간 통로입니다. 게이트웨이는 `sentText` 행과 수신자별 `deliveryLog` 항목을 기록하며, 한 배치당 수신자를 500명으로 제한합니다. 제공자가 설정되지 않으면 `no_provider`를 반환하고, 키오스크는 이를 "No SMS provider configured"로 표시합니다. 컨트롤러의 `dispatch()`는 전화번호 중복을 제거하고, 휴대폰이 없거나 `optedOut`이 설정된 사람은 건너뜁니다. 그리고 키오스크가 무엇을 건너뛰었는지 보여 줄 수 있도록 `{ sent, failed, skippedOptedOut, skippedNoPhone }`을 반환합니다.

## 키오스크(B1Checkin)

화면은 `B1Checkin/app/` 아래의 expo-router 파일이며, 화면 간 상태는 React state가 아니라 정적 `CachedData` 클래스(`src/helpers/CachedData.ts`)에 있습니다. 네이티브 태블릿 빌드 외에도 키오스크를 자체 호스팅 API용 정적 웹 키오스크로 내보낼 수 있습니다(`B1Checkin/SELFHOST.md`, `scripts/selfhost.sh` + `scripts/serve-selfhost.mjs`, 엔드포인트는 `EXPO_PUBLIC_API_ROOT` 등에서 빌드 시 포함됨). 웹 빌드는 라벨 프린터를 제어할 수 없고, 손님 등록을 내장 페이지 대신 QR 코드로 보여 주며, 등록된 스테이션의 키를 메모리에만 보관합니다.

스토어 빌드는 실행 중에도 자체 호스팅 API를 가리킬 수 있습니다. 로그인 화면의 `ServerLink`나 관리 설정에서 열리는 `app/server.tsx`는 입력한 주소를 `ServerHelper.find()`에 전달합니다. 이 함수는 HTTPS를 요구하며(평문 HTTP는 localhost에서만 허용), `membership`과 `attendance` 모듈을 나열하는 응답이 올 때까지 `GET {base}/health`, 그다음 `{base}/api/health`를 확인합니다. 주소는 AsyncStorage `@ServerAddress`에 저장되며, `EnvironmentHelper.connect()`가 이를 바탕으로 API 설정을 다시 만들고, 파일은 `{api}/content`에서 읽습니다. 서버를 바꾸면 먼저 `SessionHelper.signOut()`을 호출하므로, 로그인 정보가 다른 서버로 전송되는 일은 없습니다. 주소가 설정되어 있는 동안 `GuestRegisterHelper.isAvailable`은 false가 되며(B1App 주소를 알 수 없으므로 손님 QR이 없음), Firebase 분석은 꺼집니다.

```
index (부팅/자동 로그인) → selectChurch → services ──▶ lookup ──▶ household ──▶ checkinComplete
                                          │             │  ▲         │ │            │
             serviceTimes, groups,        │             │  └─────────┘ └▶ addGuest  └▶ 라벨 인쇄,
             groupServiceTimes,           │             └▶ checkout (manned/checkout) auto-return
             labelTemplates 불러오기       │                                            lookup으로 복귀
```

1. **조회** (`app/lookup.tsx`) -- 전화번호(`GET /membership/people/search/phone?number=`, 끝 4자리 또는 전체) 또는 이름(`GET /membership/people/search?term=`)으로 검색합니다. 검색 버튼의 최소 입력(숫자 4자리 / 글자 2개)을 채우면 마지막 입력 후 400ms 뒤에 같은 검색이 실시간으로도 실행되며, 오래된 응답은 순번 카운터로 버립니다. 일치하는 사람을 선택하면 가구(`GET /membership/people/household/{householdId}`)를 불러오고, `membershipStatus`가 `Deceased`인 구성원은 제외합니다(비활성 교인은 남김). [누가 체크인했는지](#who-checked-in)를 계산하고, 기존 방문(`GET /attendance/visits/checkin`)을 불러와 지난주 선택으로 `pendingVisits`를 채웁니다. B1App 셀프 체크인도 `CheckinPage.tsx`에서 같은 `Deceased` 필터를 적용합니다.
2. **가구 확인** (`app/household.tsx`, `src/components/MemberList.tsx`) -- 먼저 `src/components/CheckinAnnouncement.tsx`가 교회의 체크인 공지가 비어 있지 않을 때 닫을 수 없는 창과 확인 버튼으로 공지를 보여 줍니다. 이 텍스트는 비공개 `checkinAnnouncement` 설정(최대 500자이며, B1Admin의 Mobile > B1 CheckIn 페이지에서 `src/mobile/CheckinAnnouncementEdit.tsx`로 편집하고 `POST /membership/settings`로 저장)이고, 예배를 선택할 때(`app/services.tsx`) `GET /attendance/checkin/settings`에서 키오스크가 읽어 `CachedData.checkinAnnouncement`에 캐시합니다. `AnnouncementHelper`는 확인한 가구 배열을 기억합니다. 조회는 가족마다 새 배열을 불러오므로, 손님 추가나 방 변경에서 돌아와도 다시 뜨지 않지만 다음 가족에게는 뜹니다. 일반 `<Text>`로 렌더링되며 아무것도 기록하지 않습니다. 그 아래에서 각 구성원 행에는 이미 체크인했다는 배지, 알레르기/`nametagNotes` 배지, 현재 방 칩이 표시됩니다. 구성원을 펼치면 모든 예배 시간이 방 버튼과 Member / Guest / Volunteer 체크인 유형 칩과 함께 나열됩니다(`MemberServiceTimes.tsx`). 칩의 기본값은 `VisitHelper.getDefaultCheckinType()`에서 옵니다. 방금 추가한 손님은 `guest`, 이 예배에 대한 사람의 지난 방문(`GET /visits/checkin`)이 자원봉사 방문이었다면 `volunteer`, 그 밖에는 `member`입니다. Guest는 이어지지 않습니다. `checkinComplete.tsx`도 방문에 기록할 때 같은 기본값을 씁니다. 각 예배 시간 이름 아래에는 `ServiceTimeHelper.getGroupSummary()`가 그곳에서 제공되는 그룹을 보여 줍니다(`serviceTime.groups` 이름을 다듬고, 대소문자 구분 없이 중복을 제거하여 쉼표로 이음). 그룹이 없는 시간에는 아무것도 표시되지 않습니다.
3. **Group assignment**(그룹 배정) (`app/selectGroup.tsx`) -- `serviceTime.groups`로 만든 카테고리 트리입니다. 각 방에는 `GET /attendance/visits/availability?serviceId=`에서 가져온 **Open**(열림)/**Full**(마감)(또는 **Closed**(닫힘)) 표시가 붙으며, 이 값은 30초마다 조회되고 캐시된 `checkinClosed`보다 우선합니다. 연령/학년이 맞는 방은 강조되고, 맞지 않는 방은 직원 확인 뒤에서 흐리게 표시됩니다([연령/학년 적격성](#agegrade-eligibility-kiosk-side) 참고). 방을 고르면 그 사람의 대기 중인 방문에 `{ session: { serviceTimeId, groupId } }` visitSession이 기록됩니다(`src/helpers/VisitSessionHelper.ts`). "None"을 고르면 지워집니다.
4. **완료** (`app/checkinComplete.tsx`) -- `pendingVisits`(각각 `checkinType`과 `checkedInById`가 찍힘)와 함께 `POST /attendance/visits/checkin`을 호출한 다음, 프린터가 설정되어 있으면 라벨을 인쇄하고 조회 화면으로 자동 복귀합니다. `409` 정원 또는 `notOpen` 응답은 이유(가득 참/닫힘, 또는 체크인이 열리지 않음)와 함께 해당 방을 보여 주고, 비율 경고는 직원 확인을 제안하며 `acknowledgeWarnings=true`로 다시 제출합니다.

**체크아웃** 화면(`app/checkout.tsx`)은 자동으로 포커스되는 입력란에서 4자리 보안 코드를 받습니다. 그래서 USB/블루투스 키보드 방식의 바코드 스캐너를 카메라 없이 사용할 수 있습니다. 화면 키패드도 같은 알파벳을 사용하며, 4자리가 되면 자동으로 제출합니다. **Scan** 버튼은 `CachedData.camera`를 따르는(QR, Code 128, Code 39 인식) 공유 `src/components/CodeScanner.tsx` 카메라를 여는 시트를 띄워, 키보드 방식 스캐너가 없는 스테이션도 픽업 라벨을 읽을 수 있게 합니다. 스캔된 코드는 입력된 코드와 같은 `handleCode()` 경로로 들어갑니다. **Search by name** 버튼은 키패드를 `src/components/HouseholdSearch.tsx`로 바꿉니다(기본은 성 검색, **Use phone number**로 전화번호 검색). 사람을 고르면 가구를 불러오고 모든 구성원 ID와 함께 `GET /attendance/visits/active?peopleIds=`를 호출하여 같은 픽업 화면으로 이동합니다. 어느 방식이든 픽업될 아이들을 체크박스로 보여 줍니다(기본은 모두 선택되며, `selectedPersonIds`가 제출되는 `visitIds`를 걸러내고, 선택된 사람이 없으면 픽업 버튼이 비활성화됩니다). 그리고 가구의 **신뢰 픽업 인원**을 누를 수 있는 카드로 제시하며, 가구 성인 사진 격자도 함께 보여 줍니다("Other" 자유 입력 옵션도 있으며, 이는 미승인 이름과 퍼지 확인됩니다. [신뢰 픽업과 미승인 픽업](#trusted-and-not-authorized-pickup) 참고). 픽업 사람을 탭하면 선택된 아이들과 픽업하는 사람을 나열하는 **Confirm pickup**(픽업 확인) 시트(`src/hooks/usePickupReview.ts`)가 열리며, **Confirm checkout**(체크아웃 확인)을 눌러야만 `POST /attendance/visits/checkout`이 잠금 참조와 함께 전송되고, 성공하면 탐색이 `CachedData.home`으로 재설정됩니다. 이 화면은 또한 *선택된* 아이들의 **보안 라벨 재인쇄**도 제공합니다. `src/hooks/useReprint.ts`가 `LabelHelper.getAllLabelsFor(...)`로 라벨을 다시 만들고, 체크인과 같은 `PrintUI` 파이프라인으로 보냅니다. 셀프 체크인 스테이션은 `/checkout`에서 아무것도 표시하지 않습니다. 호출 기능은 B1Admin으로 옮겨졌습니다([페이지 호출 및 긴급 알림](#page-a-parent-and-emergency-broadcast) 참고).

스테이션 성격은 `CachedData.stationMode`로 정해집니다. 값은 `"self"`(**Self Check-in**(셀프 체크인)), `"manned"`(**Assisted Check-in**(직원 응대 체크인)), 또는 `"checkout"`(**Checkout**(체크아웃))이며, `app/adminSettings.tsx`의 라디오 행으로 고르고 AsyncStorage `@StationMode`에 저장합니다(등록된 스테이션에서는 `GET /membership/apiKeys/station`에서 가져옵니다. [관리되는 체크인 스테이션](#managed-check-in-stations) 참고). 체크아웃 모드에서 `CachedData.home`은 `/checkout`이고, 그 밖에는 `/lookup`입니다. `app/services.tsx`, 체크아웃 후, **Back to Kiosk**(키오스크로 돌아가기), 그리고 개인정보 타이머는 모두 탐색을 그곳으로 재설정합니다. 체크아웃 모드는 예배 화면의 모든 예배 시간이 닫힌 차단 화면을 건너뛰며, 스캐너를 자동으로 열지 않습니다. 직원 응대 모드에서는 조회 화면에 체크아웃 진입점이, 가구 화면에 프로필 편집(`POST /membership/people`, 등록된 스테이션에서는 숨김)이, 그리고 오프라인 **Arrival list**(도착 목록, 아래 참고)가 추가됩니다. 공유 `Screen` 컴포넌트가 마운트하는 `src/hooks/usePrivacyTimer.ts`는 현재 모드에 속하지 않는 경로를 `home`으로 되돌리고, 가족 화면(`/lookup`, `/household`, `/checkout`, `/selectGroup`, `/addGuest`, `/guestRegister`, `/scan`, `/checkinComplete`)에서는 터치 없이 120초가 지나면 `CachedData.clearFamily()`를 호출하고 `home`으로 재설정합니다. 마지막 15초 동안에는 "Still here?" 카운트다운을 표시합니다. `clearFamily()`는 `CachedData.familyVersion`도 올리며, 조회와 체크아웃은 각 await 후에 이를 비교하므로 늦게 온 응답이 지워진 가족을 다시 채우지 못합니다. 두 번째 기기별 플래그 `@StartOnScanner`(`CachedData.startOnScanner`)는 조회 화면이 마운트될 때 `/scan`으로 이동하게 하며, `scan.tsx`는 인쇄 후 조회 화면으로 돌아가지 않고 카메라에 머뭅니다. `@Camera`(`CachedData.camera`, 기본값 `front`)는 모든 `CodeScanner`의 초기 방향을 정합니다. 키오스크 보안은 내장되어 있습니다. 저장된 PIN이 없으면 예배 화면 전에 PIN(`app/setPin.tsx`, `src/components/PinEntryModal.tsx`)을 요구하며(교회 선택과 부팅 모두 `/setPin`으로 보냅니다), 관리자 화면과 프린터 화면을 보호합니다. 관리자 화면은 교회를 선택한 뒤에만 헤더 로고를 빠르게 7번 눌러 열립니다. 유휴 대기 화면(`src/hooks/useInactivityTimer.ts`)은 가족과 가족 사이에 조회 화면을 넘겨받습니다. `app/diagnostics.tsx`(**Station diagnostics**(스테이션 진단))는 `GET /membership/settings/public/:churchId`와 `GET /attendance/services`를 확인하고, 카메라를 미리 보며, 테스트 라벨을 인쇄합니다.

**서버 확인과 인쇄 복구.** `app/checkinComplete.tsx`는 `POST /attendance/visits/checkin`이 비어 있지 않은 `securityCode`를 반환할 때까지 "Confirming check-in…"(체크인 확인 중…)을 표시합니다. 그때에야 성공을 표시하고 인쇄합니다. 게이트 실패가 아닌 실패는 "Check-in unconfirmed"(체크인 확인되지 않음)를 표시하고 인쇄 없이 조회 화면으로 돌아가며, 재진입 참조가 중복 제출을 막습니다. 라벨 묶음이 실패하면(`PrintUI`가 오류와 15초 렌더링 시간 초과를 보고) `PrintRecovery`("Labels need attention"(라벨 확인 필요))를 열어 **Retry printing**(다시 인쇄, 묶음 전체를 다시 보냄) 또는 **Continue without printing**(인쇄 없이 계속)을 제공합니다. 웹 빌드는 인쇄할 수 없으므로 바로 그 시트로 이동합니다. 헤더에는 상태 필(`src/components/Header.tsx`)이 표시됩니다. 마지막 인쇄 결과, 또는 홈 화면에서는 `PrinterHelper.scan()`이 60초마다 저장된 IP를 아직 찾을 수 있는지 확인한 결과를 보여 줍니다. 수동으로 입력한 프린터(`manual`)는 응답하지 않을 수 있으므로 이 스캔을 건너뜁니다.

**오프라인 도착.** 직원 응대 모드에서 조회 화면은 `src/components/WaitingList.tsx`(**Arrival list**(도착 목록))를 표시하며, 이는 `GET /membership/settings/public/:churchId`를 30초마다 조회하여 Offline/Connected를 보여 줍니다. 직원은 도착하는 가족의 전화번호 끝 4자리를 저장합니다. `src/helpers/Arrivals.ts`는 `[api url, staff/station id, church, service]`로 범위가 정해진 항목을 최대 50개, 2시간 동안 보관합니다(`SessionHelper.arrivalScope`, 스테이션이 직원 응대 모드이고 만료되지 않은 JWT가 있을 때만 값이 있음). 항목은 웹에서 promise 체인과 `navigator.locks`로 직렬화되며, 네이티브에서는 `ArrivalStore`가 SecureStore에, 브라우저(`ArrivalStore.web.ts`)에서는 내보낼 수 없는 키로 AES 암호화하여 IndexedDB에 저장합니다. **Look up**(조회)은 일반 전화번호 검색을 다시 실행하며, 어떤 것도 서버에 재생되지 않습니다. `app/services.tsx`는 `arrivalCounts`로 예배마다 "Resume waiting list (n)"(대기 목록 이어서 (n))을 표시하고, `SessionHelper.clear()`는 로그아웃 시 그 계정의 `forgetArrivals`를 호출합니다.

## 셀프 체크인(B1App)

교인은 b1.church 포털의 `/mobile/checkin` 화면에서 체크인합니다(`B1App/src/app/[sdSlug]/mobile/components/ScreenRouter.tsx`가 `screens/CheckinPage.tsx`로 라우팅함). 로그인한 사용자가 필요하며, 키오스크와 같은 네 단계(예배 → 가구 → 그룹 → 완료)를 같은 엔드포인트에 대해 진행합니다. 상태는 `B1App/src/helpers/CheckinHelper.ts`에 있습니다. 키오스크와의 차이는 다음과 같습니다. 가구는 로그인한 사용자 본인의 `householdId`에서 가져오므로 검색 단계가 없습니다. 인쇄도 없습니다. 대신 완료 화면에 배치의 보안 코드가 QR(`qrcode.react`)로 표시되며, "체크인 스테이션에서 이 코드를 보여 주세요"라는 안내가 붙습니다. 페이지를 열었을 때 가구가 이미 체크인되어 있으면, "Show check-in code" 버튼이 첫 번째 기존 방문(`GET /attendance/visits/checkin`에서 `securityCode`가 있는 것)의 QR을 다시 보여 줍니다. 체크인은 제출 시점에 바로 기록되며, 대기 상태는 없습니다. QR은 키오스크에서 라벨을 인쇄하는 용도로만 쓰입니다.

**휴대폰에서 키오스크로 라벨 인쇄** (`B1Checkin/app/scan.tsx`. 조회 화면의 QR "Scan code" 버튼에서 진입): 키오스크는 `CodeScanner`(`expo-camera`의 `CameraView`, 기본은 전면이며 전환 가능)를 띄워 QR 코드를 스캔합니다. `ScanCodeHelper.parse()`는 보안 코드 알파벳의 4자리 코드만 받아들이며, `ScanCodeHelper.isRepeat()`는 같은 코드를 4초 동안 무시합니다. 그래서 B1App QR과 인쇄된 라벨의 QR 블록 모두 작동합니다. 그다음 화면은 체크아웃 재인쇄 경로를 따릅니다. `GET /attendance/visits/code/{code}` → `GET /membership/people/ids` → `LabelHelper.getAllLabelsFor(visits, people, code)` → `PrintUI`이며, 조회 화면으로 돌아갑니다. 스캔 시점에는 출석 쓰기가 일어나지 않습니다. 라벨만 인쇄합니다. 활성 방문이 없는 코드, 프린터가 없는 스테이션, 라벨이 없는 그룹은 각각 토스트 알림을 띄우고 조회 화면으로 돌아갑니다.

타입과 `ApiHelper`/`ArrayHelper`는 `@churchapps/helpers`와 `@churchapps/apphelper`에서 가져옵니다. B1Admin과 공유하는 React 컴포넌트는 없습니다.

## 관리자 측 출석(B1Admin)

- **실시간 체크인**(Live Check-in) — `AttendancePage.tsx`의 `live` 뷰(`src/attendance/components/LiveCheckin.tsx`, 데이터는 `src/attendance/live.ts`)는 15초마다 `GET /attendance/visits/station?serviceId=`를 조회하고, 이름은 100개 단위의 `GET /membership/people/ids`로 확인합니다. 탭은 **Rooms**(방)(방별 `total`/`capacity`, 자원봉사자, 그리고 `minVolunteers`/`volunteerRatio`에서 계산된 `staffNeeded()` 부족분), **Recent families**(최근 가족)(`householdId`로 묶인 활성 방문), **Pickup history**(픽업 기록)(체크아웃된 방문, 모든 `date`), **Evacuation roster**(대피 명단)(활성 인원, 고정 및 인쇄 전용 CSS 가능), **Stations**(스테이션)(`StationManager.tsx`, `settings.edit` 권한만)입니다. `LiveAction.tsx`의 행 동작은 `POST /attendance/checkin/page`, `/attendance/visits/move`, `/attendance/visits/correct`를 호출하며, 헤더 버튼은 `/attendance/checkin/broadcast`를 호출합니다. 이 뷰는 `people.view`와 `attendance.view` 또는 `attendance.edit`가 필요하며, 동작에는 `attendance.edit`가 필요합니다.
- **설정** -- `/attendance`(`B1Admin/src/attendance/AttendancePage.tsx`)가 구조 트리를 보여 주고 예배(`ServiceEdit.tsx`)와 예배 시간(`ServiceTimeEdit.tsx`)을 만듭니다. 캠퍼스 데이터는 `useCampuses()` 훅으로 membership에서 가져옵니다.
- **수동 출석**은 출석 섹션이 아니라 그룹 쪽에 있습니다. `B1Admin/src/groups/components/GroupSessionsTab.tsx`가 세션을 만들고(`POST /attendance/sessions`. 추가할 때 `SessionEdit.tsx`는 선택한 예배 시간을 공유하는 다른 그룹마다 세션 하나를 포함할 수 있으며, 그날 이미 세션이 있는 그룹은 건너뜀), `POST /attendance/visitsessions/log`로 사람을 출석 처리합니다. 이 호출은 그 사람과 세션의 방문을 찾거나 만듭니다. 그룹 리더는 `attendance.edit` 권한 없이도 자기 그룹의 출석을 기록할 수 있습니다. 컨트롤러가 `au.leaderGroupIds`를 확인하기 때문입니다.
- **보고** -- 출석 추세와 그룹 출석은 서버에서 정의한 보고서입니다(`B1Admin/src/components/reporting/ReportWithFilter.tsx`가 ReportingApi를 사용하며, 정의는 `Api/reports/*.json`). 둘 다 `startDate`/`endDate`(종료일 포함)를 받습니다. 추세 보고서는 기본값으로 1년 전부터 오늘까지이며, 주별 `sessionDates` 열을 추가합니다. 그룹 출석의 화면 트리에는 각 방문의 `checkinTime`과 교인의 `membershipStatus`가 포함됩니다. 그룹 출석의 CSV는 짝이 되는 `groupAttendanceDownload` 보고서에서 가져오며, `GroupAttendanceDownloadHelper`가 그룹 구성원 또는 그룹에 체크인한 참석자마다 한 행으로 피벗하고(`groupMembers`와 방문의 `personId`의 합집합이며, 그룹마다 한 번씩 나타남), 날짜가 있는 세션마다 출석/결석 열을 붙이되 같은 세션 이름이 반복되면 ` #2`를 붙여 한 열이 다른 열을 덮어쓰지 않게 합니다. 교인별 이력은 `GET /attendance/attendancerecords?personId=`입니다(`B1Admin/src/people/components/PersonAttendance.tsx`).

## 라벨 인쇄

### 템플릿과 디자이너

교회는 B1Admin의 `/mobile/checkin/labels`(`B1Admin/src/attendance/LabelsPage.tsx` + `components/LabelEditor.tsx`, 체크인 설정 페이지에서 진입)에서 자체 라벨을 디자인합니다. 템플릿은 `labelTemplates` 행이며, `content`는 블록의 JSON 배열입니다. 블록은 `text`, `field`, `barcode`, `qrcode`, `box`이며, 각각 퍼센트 좌표로 배치되고 글꼴, 정렬, 기호 체계(`code39`/`code128`/`qr`), 선택적 표시 조건을 가집니다(예: `person.nametagNotes`가 비어 있지 않을 때만 알레르기 상자를 표시). `labelType`은 두 가지입니다. `nametag`(체크인한 사람마다 하나. `person.displayName`, `sessions`, `securityCode`, 그리고 `person.isBirthdayWeek` 같은 필드를 가지며, 생일의 월/일이 오늘로부터 3일 이내이면 `"true"`이고 연말을 넘어 계산됨. `LabelHelper.isBirthdayWithin()`이 계산)와 `pickup`(가족마다 하나. `children`, `childrenAllergies` 같은 필드를 가짐)입니다. 서버는 교회의 유형당 기본 템플릿을 하나로 강제합니다(`LabelTemplateController.save`). 디자이너에는 키오스크의 기본 제공 라벨을 본뜬 시작 템플릿이 들어 있으며, 샘플 데이터로 미리 보기를 할 수 있습니다.

### 키오스크에서 렌더링과 인쇄

체크인이 완료되면 `B1Checkin/src/helpers/LabelHelper.ts`가 각 대기 방문의 그룹 플래그를 보고 무엇을 인쇄할지 결정합니다. `printNametag` 그룹의 이름표와, 방문 중 하나라도 `parentPickup` 그룹에 해당하면 가족 픽업 라벨 하나입니다. `checkinType`이 `volunteer`인 방문은 `LabelHelper.selectChildVisits()`에서 건너뜁니다. 그래서 Parent Pickup 방에 있는 보육 봉사자는 픽업 라벨을 유발하지 않습니다. 체크인 응답의 보안 코드는 아이 이름표와 픽업 라벨에 들어가며, 성인 이름표에는 코드 없이 인쇄됩니다. 교회에 템플릿이 있으면 `LabelRenderer`(`src/helpers/LabelRenderer.ts`)가 블록과 필드 컨텍스트를 독립형 HTML 문서로 바꿉니다. 없으면 `B1Checkin/assets/labels/`의 기본 제공 HTML 라벨에 자리표시자를 채워 사용합니다.

바코드는 `B1Checkin/src/helpers/barcode.ts`의 순수 TypeScript 인코더가 인라인 SVG로 만듭니다. Code 39 패턴 표와 Code 128(모듈로 103 체크섬이 있는 코드 세트 B) 너비 표가 있으며, QR은 `qrcode` 패키지로 만듭니다. **이 인코더들은 B1Admin에도 의도적으로 복제되어 있습니다**(`LabelEditor.tsx`가 같은 표를 인라인으로 담고 있으며, 코드 주석에 기록됨). 그래서 디자이너 미리 보기가 키오스크 출력과 픽셀 단위로 같습니다. 한쪽을 바꾸면 다른 쪽에도 똑같이 반영해야 합니다.

인쇄 파이프라인(`src/components/PrintUI.tsx`)은 각 HTML 라벨을 `WebView`에서 렌더링하고, `react-native-view-shot`으로 JPG로 캡처한 뒤, 이미지 URI를 네이티브 **printer-helper** Expo 모듈(`B1Checkin/modules/printer-helper/`)에 넘깁니다. 이 모듈은 `scan()`, `checkInit()`, `printUris()`와 상태 이벤트를 노출하며, 두 플랫폼 모두에 브랜드별 제공자가 있습니다.

| 브랜드 | Android | iOS | 참고 |
|-------|---------|-----|-------|
| Brother | `BrotherProvider.kt`(Brother 인쇄 SDK) | `BrotherProvider.swift`(`BRLMPrinterKit.xcframework`) | QL 시리즈 네트워크 프린터(QL-800/810W/820NWB/1100/1110NWB…), 다이컷 29×90 라벨, 권장 기본값 |
| Zebra | `ZebraProvider.kt`(Link-OS SDK) | `ZebraProvider.swift` + `ZebraBridge` | 네트워크 검색 + TCP/ZPL 이미지 인쇄 |
| 기타 | `OtherProvider.kt` + `LabelEncoder.kt` | `OtherProvider.swift` + `LabelEncoder.swift` | ZPL 또는 TSPL(203/300 dpi) 또는 ESC/POS(80 mm)를 원시 포트 9100으로 받는 모든 프린터. 검색은 없으며, 언어와 해상도는 `ZPL 203 dpi`처럼 모델 이름에서 읽습니다 |

프린터 선택은 `app/printers.tsx`에서 합니다(네트워크 스캔은 `brand~model~ip` 항목을 반환합니다. **Enter IP address**(IP 주소 입력) 시트는 `src/helpers/PrinterList.ts`에 있는 고정된 `MANUAL_MODELS` 목록에서 IPv4 검증과 함께 하나를 수동으로 추가하며, 저장된 수동 프린터는 스캔 후에도 목록에 다시 추가됩니다. 선택은 AsyncStorage에 저장됩니다). `src/helpers/PrinterLog.ts`는 기기 내 진단 로그를 유지하며 프린터 설정에서 보여 주고, 키오스크 헤더에는 별도의 프린터 상태 필이 표시됩니다(위 참고).

## 손님 등록

체크인 도중 사람을 만드는 경로는 두 가지입니다.

- **키오스크에서** — 가구 화면의 "Add guest"는 `B1Checkin/app/addGuest.tsx`를 엽니다. 이 화면은 먼저 현재 가구에서 같은 전체 이름을 가진 비회원을 찾고, 없으면 `POST /membership/people`로 만들어 현재 가구에 연결합니다(등록된 스테이션에서는 `POST /membership/people/stationGuest`를 사용하며, 이는 기존 가구에만 사람을 만들 수 있습니다). 선택 사항인 이메일 필드를 채웠다면 `contactInfo.email`을 함께 저장합니다(일치하는 기록은 업데이트하지 않습니다). 손님은 다른 교인과 똑같이 그룹 배정 단계를 거칩니다.
- **QR로 셀프 등록** -- 교회 설정 `enableQRGuestRegistration`이 켜져 있으면(B1Admin 체크인 설정에서 구성하며, `GET /membership/settings/public/{churchId}`에서 읽음), 키오스크 조회 화면에 `https://{subdomain}.b1.church/guest-register?serviceId=`로 연결되는 QR 코드가 표시됩니다. 이 B1App 페이지(`src/app/[sdSlug]/(public)/guest-register/page.tsx`)는 방문 가족이 자기 휴대폰에서 익명 `POST /membership/people/guest-register` 엔드포인트로 직접 등록할 수 있게 하여, 키오스크 줄이 계속 움직이도록 합니다. QR 시트에는 같은 페이지를 키오스크에서 여는 **Register here** 버튼도 있습니다(`app/guestRegister.tsx`). 이 버튼은 시크릿 모드에서 캐시를 끈 `WebView`로 엽니다. `src/helpers/GuestRegisterHelper.ts`가 QR과 WebView 모두의 URL을 만들고, `https://{subdomain}.b1.church/guest-register` 밖으로 나가는 이동을 막습니다. 화면은 **Done**을 누르거나, 뒤로 가거나, 120초 동안 활동이 없으면 조회 화면으로 돌아갑니다(양식 입력은 WebView에서 활동으로 전달됨). 그리고 WebView를 언마운트하므로, 한 가족이 입력한 내용이 다음 가족에게 넘어가지 않습니다.

QR 가입은 B1Admin의 **QR Guest Registration** 카드(`src/mobile/CheckInPage.tsx`)에서 저장한 교회 설정으로 제어됩니다.

| 설정 | 공개 여부 | 목적 |
|---|---|---|
| `enableQRGuestRegistration` | 공개 | 키오스크 QR과 익명 엔드포인트를 켜는 옵트인 스위치 |
| `guestRegistrationFields` | 공개 | `title`, `email`, `phone`, `householdRole`, `address`, `birthDate`, `gender`, `maritalStatus`, `grade`, `comments`, `photo`를 `"off"` / `"optional"` / `"required"`로 매핑한 JSON. 기본값: 이메일, 전화번호, 가구 역할은 선택, 나머지는 끔. 이름과 성은 항상 필수 |
| `guestRegistrationImage` | 공개 | 머리글 사진 URL. B1App은 양식과 확인 화면에서 아이콘 대신 16:9로 표시함 |
| `guestRegistrationGroupId` | 비공개 | 모든 가입이 추가되는 그룹(손님은 이를 보거나 고를 수 없음) |
| `guestRegistrationRecordAttendance` | 비공개 | `"true"`이면 그 그룹의 출석도 함께 기록함 |

B1App의 `src/components/checkin/GuestRegister.tsx`는 익명 `GET /membership/people/guest-register/options?churchId=`에서 체크리스트를 가져와, 포함된 필드만 렌더링합니다(주 연락처의 결혼 여부와 주소. 교인마다 이메일, 전화번호, 생년월일, 성별, 학년, 사진. 이메일, 전화번호, 사진은 주 연락처에서만 필수가 될 수 있으며, 댓글 상자 하나). 그리고 그 필드들만 보냅니다. 사진은 브라우저에서 apphelper의 `ImageEditor`로 4:3으로 자르고 PNG 데이터 URL로 보냅니다. `sanitize()`가 `PhotoDataUrl.isAcceptable`로 검사하면 새 교인의 프로필 사진이 됩니다. 서버는 `PersonHelper.registerGuestHousehold()`가 실행되기 전에 `GuestRegistrationHelper.sanitize()`에서 체크리스트를 다시 적용합니다. 꺼진 필드는 버리고, 필수 값이 없거나 목록에 없는 값은 400으로 거부합니다. 먼저 이메일이나 전화번호가 있는 교인마다 `PersonRepo.findGuestMatch()`를 호출합니다. 같은 이름과 같은 이메일이나 전화번호 숫자를 가진 살아 있는 사람이 정확히 한 명이면 재사용합니다. 0명이거나 여러 명이면 새 사람을 만듭니다. 그래서 추측하지 않습니다. 연락처가 없는 교인은 일치한 가구 안에서 이름으로 매칭합니다. 재사용된 사람은 절대 수정하지 않으므로, 익명 양식이 저장된 정보를 덮어쓸 수 없습니다. 응답에는 제출된 이름이 그대로 되돌아옵니다. 매칭되지 않은 교인은 일치한 가구 또는 새 가구에 `membershipStatus: "Visitor"`로 들어가며, 새 사람마다 `person.created`를 발송합니다. 그 뒤의 실패는 응답에 담지 않고 기록만 합니다. 교인은 설정된 그룹에 추가되며(`group.member.added`), 출석 기록이 켜져 있으면 `AttendanceModuleGateway.recordAttendance()`가 그 그룹의 예배 시간 중 일정이 있고 체크인 창(`CheckinGateHelper.isServiceTimeOpen`)이 지금 열려 있는 모든 시간에 대해 교인을 출석 처리합니다. 필요하면 교회 현지 날짜의 세션을 만듭니다. 일정이 없는 예배 시간이나 창 밖의 가입은 아무것도 기록하지 않습니다. 댓글은 가구장에 대한 숨김 교인 메모 대화가 되며(메시지 작성자 "Guest sign-up"), `person.conversationId`로 연결됩니다.

## 관련 문서

- [출석 엔드포인트](../api/endpoints/attendance.md) -- 캠퍼스, 예배, 세션, 방문, 방문 세션의 전체 REST 인터페이스
- [Membership 엔드포인트](../api/endpoints/membership.md) -- 교인, 가구, 그룹
- [웹훅](../api/webhooks.md) -- `session.created`, `attendance.recorded`, `attendance.checkout` 이벤트
- [모듈 구조](../api/module-structure.md) -- 출석 모듈이 서버 측에서 구성되는 방식
