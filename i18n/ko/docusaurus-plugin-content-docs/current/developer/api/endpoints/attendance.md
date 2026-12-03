---
title: "출석 엔드포인트"
description: "B1 Admin과 B1 Checkin의 출석 API 참조: 예배, 예배 시간, 세션, 방문, 체크인과 체크아웃, 인원 집계, 라벨 템플릿을 다룹니다."
---

# 출석 엔드포인트

<div class="article-intro">

출석(Attendance) 모듈은 예배, 예배 시간, 출석 세션, 방문(visit), 방문 세션을 관리하며, 인원 집계와 체크인 라벨 템플릿도 관리합니다. 누가 어떤 예배나 소그룹 모임에 참석했는지 추적하는 기반을 제공하며, 체크인과 체크아웃 워크플로를 지원(체크인한 사람의 가족 성인에게 문자 보내기 포함)하고 출석 추세와 요약 보고서를 제공합니다. 캠퍼스는 이제 멤버십 모듈에서 관리하며, 여기의 캠퍼스 라우트는 읽기 전용입니다.

</div>

**기본 경로:** `/attendance`

## 캠퍼스

기본 경로: `/attendance/campuses`

사용 중단되었으며 읽기 전용입니다. 캠퍼스는 이제 멤버십 모듈에서 관리합니다. `/membership/campuses`를 통해 생성, 수정, 삭제하세요(Settings.Edit 필요). 이는 [멤버십 엔드포인트](./membership.md) 페이지에 문서화되어 있습니다. 아래 두 라우트는 출석 모듈이 보관하는 고정된 캠퍼스 목록 사본을 읽는데, 이 사본은 제거될 예정이므로 새 연동에서는 `/membership/campuses`에서 캠퍼스를 읽어야 합니다. `POST /attendance/campuses`와 `DELETE /attendance/campuses/:id`는 더 이상 존재하지 않습니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | 교회의 모든 캠퍼스 목록 조회 |
| GET | `/:id` | JWT | — | ID로 캠퍼스 조회 |

## 예배

기본 경로: `/attendance/services`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | 모든 예배 목록 조회(캠퍼스 정보 포함) |
| GET | `/:id` | JWT | — | ID로 예배 조회 |
| GET | `/search?campusId=` | JWT | — | 캠퍼스 ID로 예배 검색 |
| POST | `/` | JWT | Services.Edit | 예배 생성 또는 수정 |
| DELETE | `/:id` | JWT | Services.Edit | 예배 삭제 |

### 예제: 캠퍼스별 예배 검색

```
GET /attendance/services/search?campusId=abc-123
Authorization: Bearer <token>
```

```json
[
  {
    "id": "svc-001",
    "churchId": "church-123",
    "campusId": "abc-123",
    "name": "Sunday Morning"
  }
]
```

## 예배 시간 {#service-times}

기본 경로: `/attendance/servicetimes`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | 모든 예배 시간 목록 조회. `?serviceId=`로 필터링. `?include=groups`를 추가하면 그룹 데이터를 함께 반환. 각 행에는 계산된 `checkinOpen` 불리언 값이 포함됨(체크인 일정이 있고 현재 시간이 그 일정 기간 밖일 때만 false). 기간은 예배가 속한 캠퍼스의 시간대를 기준으로 측정하며, 없으면 교회의 시간대, 그다음으로 시간대가 설정된 첫 번째 캠퍼스, 마지막으로 `America/New_York`을 사용 |
| GET | `/:id` | JWT | — | ID로 예배 시간 조회 |
| GET | `/search?campusId=&serviceId=` | JWT | — | 캠퍼스와 예배 기준으로 예배 시간 검색 |
| GET | `/public/:churchId` | Public | — | 교회의 캠퍼스 → 예배 → 예배 시간 트리 조회. 웹사이트 빌더의 `serviceTimes` 요소에 데이터를 제공 |
| POST | `/` | JWT | Services.Edit | 예배 시간 생성 또는 수정. 선택적 일정 필드: `dayOfWeek`(0 = 일요일 … 6), `startTime` / `endTime`(`HH:mm`), `checkinOpenMinutes`(시작 전), `checkinCloseMinutes`(종료 후). 체크인은 `dayOfWeek`와 `startTime`이 모두 설정된 경우에만 시간으로 제한됨 |
| DELETE | `/:id` | JWT | Services.Edit | 예배 시간 삭제 |

## 그룹 예배 시간

기본 경로: `/attendance/groupservicetimes`

그룹을 특정 예배 시간에 연결합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | 모든 그룹-예배 시간 연결 목록 조회. `?groupId=`로 필터링하면 예배 이름이 포함된 연결 정보를 반환 |
| GET | `/:id` | JWT | — | ID로 그룹-예배 시간 연결 조회 |
| POST | `/` | JWT | Services.Edit | 그룹-예배 시간 연결 생성 또는 수정 |
| DELETE | `/:id` | JWT | Services.Edit | 그룹-예배 시간 연결 삭제 |

## 출석 기록

기본 경로: `/attendance/attendancerecords`

보고 및 표시를 위해 출석 데이터의 읽기 전용 집계 보기를 제공합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View | 한 사람의 출석 기록 조회. `?personId=` 필수 |
| GET | `/my` | JWT | — | 본인 전용: 로그인한 구성원 본인의 최근 12개월 출석 기록을 최신순으로 반환. 사용자가 사람 정보와 연결되어 있지 않으면 `401` 반환. B1 Me 페이지의 **내 출석** 섹션에 데이터를 제공 |
| GET | `/tree` | JWT | — | 전체 출석 트리(캠퍼스, 예배, 예배 시간, 그룹) 조회 |
| GET | `/trend?campusId=&serviceId=&serviceTimeId=&groupId=` | JWT | Attendance.View Summary | 선택적 필터를 적용한 출석 추세 데이터 조회 |
| GET | `/groups?serviceId=&week=` | JWT | Attendance.View | 특정 주의 예배에 대한 그룹 출석 조회 |
| GET | `/groupsummary?weeks=` | JWT | Attendance.View Summary | 최근 `weeks`주 안에 날짜가 있는 세션을 기준으로 한 그룹별 출석 요약: `[{ groupId, sessionCount, totalVisits, averageAttendance, lastSessionDate }]`. `averageAttendance`는 세션당 방문 수이며 소수점 한 자리로 반올림. 기간 안에 세션이 없는 그룹은 제외(기본값 13주, 최소 1주) |
| GET | `/sessionStatus?serviceTimeId=&date=` | JWT | Attendance.View | 예배 시간에 배정된 모든 그룹에 대해 해당 날짜의 `{ groupId, sessionId, attendanceCount }`를 반환(`date`는 `YYYY-MM-DD` 형식, 그룹에 세션이 없으면 `sessionId`는 null). B1Admin의 **아직 출석이 필요한 그룹** 대화상자에 데이터를 제공 |
| GET | `/search?campusId=&serviceId=&serviceTimeId=&groupId=&startDate=&endDate=` | JWT | Attendance.View | 필터(캠퍼스, 예배, 예배 시간, 그룹, 날짜 범위)로 출석 기록 검색 |

### 예제: 출석 추세

```
GET /attendance/attendancerecords/trend?serviceId=svc-001
Authorization: Bearer <token>
```

```json
[
  { "week": "2025-01-05", "count": 142 },
  { "week": "2025-01-12", "count": 156 },
  { "week": "2025-01-19", "count": 138 }
]
```

## 세션

기본 경로: `/attendance/sessions`

그룹 리더는 자신이 이끄는 그룹의 세션을 만들고 수정할 수 있으며, 그룹의 구성원과 리더는 출석 권한이 없어도 그 그룹의 세션 목록을 볼 수 있습니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View or group member | 모든 세션 목록 조회. `?groupId=`로 필터링(이름 포함). Attendance.View가 없으면 호출자가 속하거나 이끄는 그룹의 `groupId`를 전달해야 함 |
| GET | `/:id` | JWT | Attendance.View | ID로 세션 조회 |
| POST | `/` | JWT | Attendance.Edit or Group Leader | 세션 생성 또는 수정. 그룹 리더는 자신이 맡은 그룹의 세션을 저장할 수 있음 |
| DELETE | `/:id` | JWT | Attendance.Edit | 세션 삭제 |

## 방문

기본 경로: `/attendance/visits`

개별 방문 기록(특정 날짜에 한 사람이 참석한 기록)을 관리하고 체크인 워크플로를 제공합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View | 모든 방문 목록 조회. `?personId=`로 필터링 |
| GET | `/:id` | JWT | Attendance.View | ID로 방문 조회 |
| GET | `/checkin?serviceId=&peopleIds=` | JWT | Attendance.View or Attendance.Checkin | 예배에 참석한 사람들의 체크인 데이터 조회. 마지막으로 기록된 날짜의 방문 세션이 포함된 방문 정보를 반환 |
| GET | `/active?peopleIds=` | JWT | Attendance.View or Attendance.Checkin | 쉼표로 구분된 사람 ID 목록에 대해, 오늘 체크아웃되지 않은 방문. 각 방문에는 `visitSessions`와 각 세션의 `session`이 포함됨. `peopleIds`가 비어 있으면 `400` |
| GET | `/code/:code` | JWT | Attendance.View or Attendance.Checkin | 오늘 체크아웃되지 않았고 보안 코드 `code`(대소문자 무관)를 가진 방문. `visitSessions`와 그 `session`이 포함됨. 체크아웃할 때 한 코드로 체크인한 모든 사람을 찾는 데 사용 |
| GET | `/:id/guardians` | JWT | Attendance.Checkin or Attendance.Edit | 방문 대상 사람의 가족 중 성인(역할이 `Child`가 아닌 가족 구성원): `[{ personId, name, mobilePhone }]`. 방문을 찾을 수 없으면 `[]` 반환 |
| POST | `/` | JWT | Attendance.Edit | 방문 생성 또는 수정 |
| POST | `/checkin?serviceId=&peopleIds=` | JWT | Attendance.Edit or Attendance.Checkin | 체크인 데이터 제출. 방문과 방문 세션을 생성 또는 수정하고 오래된 기록은 제거. `{ streaks, securityCode }`를 반환: `streaks`는 `peopleIds`의 각 사람 ID를 이번 주까지 연속으로 참석한 주 수에 매핑하고, `securityCode`는 이 배치의 4자리 코드입니다(같은 날 재체크인하는 사람은 요청에 그 코드를 다시 보내면 이미 가진 코드를 유지) |
| POST | `/checkout` | JWT | Attendance.Edit or Attendance.Checkin | 방문 체크아웃. 본문: `{ visitIds, checkedOutBy?, checkedOutById? }`. 각 방문의 `checkoutTime`을 현재 시각으로 설정하고 누가 데려갔는지 저장하며, 방문마다 `attendance.checkout` 웹훅을 보내고 갱신된 방문을 반환. 빈 `visitIds`는 `[]`를 반환 |
| DELETE | `/:id` | JWT | Attendance.Edit | 방문 삭제 |

### 예제: 체크인 흐름

**1단계 -- 기존 체크인 데이터 불러오기:**

```
GET /attendance/visits/checkin?serviceId=svc-001&peopleIds=person-1,person-2
Authorization: Bearer <token>
```

```json
[
  {
    "id": "visit-001",
    "personId": "person-1",
    "visitDate": "2025-01-19T00:00:00.000Z",
    "visitSessions": [
      {
        "id": "vs-001",
        "sessionId": "sess-001",
        "visitId": "visit-001",
        "session": {
          "id": "sess-001",
          "groupId": "group-001",
          "serviceTimeId": "st-001",
          "sessionDate": "2025-01-19T00:00:00.000Z"
        }
      }
    ]
  }
]
```

**2단계 -- 체크인 제출:**

```
POST /attendance/visits/checkin?serviceId=svc-001&peopleIds=person-1,person-2
Authorization: Bearer <token>

[
  {
    "personId": "person-1",
    "visitSessions": [
      {
        "session": { "serviceTimeId": "st-001", "groupId": "group-001" }
      }
    ]
  }
]
```

대상 예배 시간에 체크인 일정이 있고 그 기간이 닫혀 있으면(`checkinOpen`과 같은 캠퍼스 우선 시간대 순서로 측정), 아무것도 저장되지 않고 응답은 `409 { "error": "notOpen", "groups": [{ "groupId", "groupName", "reason": "notOpen" }] }`가 됩니다. 정원 및 자원봉사자 비율 위반도 409를 반환합니다(`error: "capacity"` 또는 `"ratio"`). 사람이 오늘 이미 보유하고 있는 세션(체크인할 때마다 다시 전송됨)은 기간 확인을 건너뛰므로, 한 가구가 앞선 예배 시간의 기간이 닫힌 뒤에도 열려 있는 다른 예배 시간을 추가할 수 있습니다.

## 방문 세션

기본 경로: `/attendance/visitsessions`

방문과 세션 사이의 연결(방문 중 사람이 어떤 특정 세션에 참석했는지)을 관리합니다. 빠른 기록 엔드포인트와 다운로드/내보내기 엔드포인트도 제공합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View or Group Leader | 방문 세션 목록 조회. `?sessionId=`로 필터링. 그룹 리더는 자신이 맡은 그룹의 방문 세션을 조회할 수 있음 |
| GET | `/:id` | JWT | Attendance.View | ID로 방문 세션 조회 |
| GET | `/download/:sessionId` | JWT | Attendance.View | 세션의 출석 다운로드(출석/결석 상태가 포함된 사람 이름 반환) |
| POST | `/` | JWT | Attendance.Edit | 방문 세션 생성 또는 수정 |
| POST | `/log` | JWT | Attendance.Edit or Group Leader | 한 사람의 출석을 세션에 빠르게 기록. 필요하면 방문을 자동으로 생성. 그룹 리더는 자신이 맡은 그룹의 출석을 기록할 수 있음 |
| DELETE | `/:id` | JWT | Attendance.Edit | ID로 방문 세션 삭제 |
| DELETE | `/?personId=&sessionId=` | JWT | Attendance.Edit or Group Leader | 세션에서 한 사람을 제거. 방문 세션을 삭제하고, 남은 세션이 없으면 상위 방문도 삭제. 그룹 리더는 자신이 맡은 그룹의 출석을 제거할 수 있음 |

### 예제: 출석 빠른 기록

```
POST /attendance/visitsessions/log
Authorization: Bearer <token>

{
  "personId": "person-001",
  "visitSessions": [
    { "sessionId": "sess-001" }
  ]
}
```

```json
{}
```

### 예제: 세션 출석 다운로드

```
GET /attendance/visitsessions/download/sess-001
Authorization: Bearer <token>
```

```json
[
  {
    "id": "vs-001",
    "personId": "person-001",
    "visitId": "visit-001",
    "sessionDate": "2025-01-19T00:00:00.000Z",
    "personName": "John Smith",
    "status": "present"
  },
  {
    "id": "",
    "personId": "person-002",
    "visitId": "",
    "sessionDate": "2025-01-19T00:00:00.000Z",
    "personName": "Jane Doe",
    "status": "absent"
  }
]
```

## 체크인

기본 경로: `/attendance/checkin`

체크인 키오스크를 위한 지원 라우트입니다. 키오스크에 필요한 교회 설정과, 체크인한 사람들의 성인 가족에게 보내는 문자를 다룹니다. 문자는 교회의 문자 제공업체를 통해, 사람의 가족 중 각 성인의 휴대폰으로 전송됩니다(역할이 `Child`가 아닌 가족 구성원). 휴대폰 번호가 없거나 문자 수신을 거부한 성인은 건너뛰며, 여러 성인이 공유하는 번호에는 한 번만 보내고, 요청 한 번으로는 최대 500개 번호까지 도달합니다. 각 발송은 수신자별 전달 기록과 함께 보낸 문자로 저장됩니다. 체크인이 어떻게 함께 작동하는지는 [체크인](../../architecture/check-ins.md)을 참고하세요.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------------|-------------|
| GET | `/settings` | JWT | Attendance.Checkin or Attendance.View | 키오스크에 필요한 교회 설정: `{ gradePromotionDate, checkinAnnouncement }`. 설정되지 않았으면 `gradePromotionDate`는 `null`, `checkinAnnouncement`는 `""` |
| POST | `/page` | JWT | Attendance.Checkin or Attendance.Edit | 체크인한 한 사람의 가족 성인에게 문자. 본문: `{ visitId, message }`(`message`는 최대 480자). `{ sent, failed, skippedOptedOut, skippedNoPhone }`을 반환. 필드가 빠졌거나, 메시지가 너무 길거나, 교회에 문자 제공업체가 없으면 `400`; 방문을 찾을 수 없으면 `404` |
| POST | `/broadcast` | JWT | Attendance.Checkin or Attendance.Edit | 한 예배에 아직 체크인되어 있는 모든 사람(`serviceId`의 오늘 방문 중 체크아웃 시각이 없는 것)의 가족 성인에게 문자. 본문: `{ serviceId, message }`(`message`는 최대 480자). `{ sent, failed, skippedOptedOut, skippedNoPhone }`을 반환하며, 아무도 체크인되어 있지 않으면 `sent: 0`. 교회당 시간당 10회 방송으로 제한(`429`); `/page`와 같은 이유로 `400` |

## 인원 집계

기본 경로: `/attendance/headcounts`

수동으로 입력한 인원 수입니다. 날짜의 예배, 예배 시간, 또는 그룹에 대한 사람 수입니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View | 인원 수 목록 조회(최신 날짜순). `?serviceTimeId=` 또는 `?groupId=`로 필터링. 필터 없는 목록에는 `serviceName`과 `serviceTimeName`도 포함 |
| GET | `/:id` | JWT | Attendance.View | ID로 인원 수 조회 |
| POST | `/` | JWT | Attendance.Edit | 인원 수 생성 또는 수정(일괄). 각 항목에는 `headcountDate`, 0 이상의 정수 `value`, 그리고 `serviceId`, `serviceTimeId`, `groupId` 중 최소 하나가 필요(`campusId`는 선택). 없으면 `400`. 새 행은 호출자를 `enteredBy`로 기록 |
| DELETE | `/:id` | JWT | Attendance.Edit | 인원 수 삭제 |

## 라벨 템플릿

기본 경로: `/attendance/labeltemplates`

디자인할 수 있는 체크인 라벨 레이아웃입니다. 각 템플릿에는 `name`, `labelType`, `width`, `height`, `content`, 그리고 `isDefault` 플래그가 있으며, 교회는 `labelType`마다 기본 템플릿을 최대 하나만 가질 수 있습니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View or Attendance.Checkin | 교회의 라벨 템플릿 목록을 이름순으로 조회 |
| GET | `/:id` | JWT | Attendance.View or Attendance.Checkin | ID로 라벨 템플릿 조회 |
| POST | `/` | JWT | Attendance.Edit | 라벨 템플릿 생성 또는 수정(일괄). `isDefault`를 설정하여 저장하면 같은 `labelType`의 교회의 다른 템플릿에서 `isDefault`가 해제됨 |
| DELETE | `/:id` | JWT | Attendance.Edit | 라벨 템플릿 삭제 |

## 관련 페이지

- [체크인](../../architecture/check-ins.md) — 키오스크, 교인, 관리 앱에 걸친 체크인 동작 방식
- [멤버십 엔드포인트](./membership.md) — 사람, 그룹, 역할, 교회 관리
- [인증 및 권한](./authentication.md) — 로그인 흐름, JWT, 권한 모델
- [모듈 구조](../module-structure.md) — 코드 구성 패턴
