---
title: "Membership 엔드포인트"
description: "ChurchApps Membership API 엔드포인트 참조: 교인, 가구, 그룹, 목록, 사용자 지정 필드, 역할, 양식, 설정, 도메인, 웹훅, 감사 로그를 다루며, 인증 및 권한 규칙을 설명합니다."
---

# Membership 엔드포인트

<div class="article-intro">

Membership 모듈은 교인, 교회, 캠퍼스, 그룹, 가구, 저장된 목록, 사용자 지정 교인 필드, 역할, 권한, 양식, 설정을 관리합니다. 가장 큰 모듈이며, 다른 모든 모듈의 핵심 신원 및 인가 계층을 제공합니다. 또한 교회 관리자용 도구도 담당합니다. 도메인과 사이트, 웹훅, 감사 로그, 실행 취소 가능한 일괄 작업, GDPR 내보내기와 삭제, 서버 상태 점검이 여기에 포함됩니다.

</div>

**기본 경로:** `/membership`

## 교인 {#people}

기본 경로: `/membership/people`

행에 **Member**가 적혀 있는 경우, People.View가 없는 호출자는 교회의 `directoryVisibility` 설정에 따라 허용됩니다. `Members`(기본값)는 교인 상태가 Member 또는 Staff인 사람을 허용하고, `Regular Attendees`는 Regular Attendee를 추가하며, `Everyone`은 Visitor를 추가하고, `Staff`는 아무도 허용하지 않습니다.

**Member**로 들어온 호출자 중 People.Edit도 없는 사람은, 사람을 나열하거나 검색하는 경로에서만 디렉터리 필드를 받습니다: `id`, `name`, `contactInfo`, `photo`, `photoUpdated`, `membershipStatus`, `householdId`, `householdRole`, `allowDirectMessages`. `contactInfo`에서는 사람이 숨긴 항목을 제외하며, 이메일이나 전화번호 검색은 호출자가 볼 수 없는 값과 일치하지 않습니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | People.View or Member | 교회의 모든 사람 목록. People.View 또는 People.Edit이 없는 호출자는 디렉터리 필드만 받습니다. 가구가 있는 모든 사람에게는 `householdOrder`도 포함되며, 0부터 세는 가구 내 순서입니다: 가구주, 배우자, 자녀, 그 밖의 사람 순이며, 각각 나이 많은 순서부터 그다음 이름순입니다. 반환된 사람을 기준으로 계산되며 저장되지 않으므로, 클라이언트는 생년월일 없이도 가족을 정렬할 수 있습니다 |
| GET | `/list?pageSize=` | JWT | People.View or Member | 알파벳 순서(성, 그다음 이름)의 교인 목록. `pageSize`는 반환할 최대 인원 수입니다. 생략하거나 `0`을 보내면 모든 교인을 반환합니다. People.View가 없는 호출자는 디렉터리 접근 권한이 필요하며 디렉터리 보기를 받습니다. 공개를 거부한 교인과 교회의 `directoryVisibility` 등급 밖에 있는 사람은 제외되고, 호출자가 볼 수 없는 연락처 필드는 제거됩니다 |
| GET | `/:id` | JWT | People.View or own record | ID로 교인 가져오기(양식 제출 내역 포함) |
| GET | `/:id/household` | JWT | People.View or Member | 디렉터리에 나열된 대로의 사람의 가구: `[{ id, name: { display }, photo, photoUpdated, membershipStatus, householdRole }]`. 사람이 가구가 없거나 디렉터리에 없으면 `[]` |
| GET | `/ids?ids=` | JWT | People.View, Member, or People.ViewNames | 쉼표로 구분된 ID로 여러 교인 가져오기. People.View 없이 People.ViewNames만 있는 호출자는 기본 모델을 받으며, 공개를 거부한 교인은 제외됨(본인 제외) |
| GET | `/basic?ids=` | JWT | — | 여러 교인의 기본 정보(이름만) 가져오기 |
| GET | `/names?ids=` | JWT | Any church permission | 호출자가 이미 알고 있는 쉼표 구분 ID에 대해 `[{ id, name: { display, first, last }, photo }]`를 성, 그다음 이름 순으로 정렬해 반환. People.View가 없는 역할(헌금, 출석)도 교인에게 이름을 표시할 수 있음. 검색이나 디렉터리 필터는 없음 |
| POST | `/names` | JWT | Any church permission | `GET /names`와 같음. 본문: `{ peopleIds }`(또는 `{ ids }`) |
| GET | `/recent` | JWT | People.View, Member, or People.ViewNames | 최근 추가된 교인. People.View 없이 People.ViewNames만 있는 호출자(디렉터리 접근 권한이 있는 교인 포함)는 기본 모델(`id`, `name.display`, `photo`, `membershipStatus`)을 받으며, 공개를 거부한 교인은 제외됨 |
| GET | `/guest-register/options?churchId=` | Public | — | QR 손님 가입 체크리스트. `{ email, phone, address, birthDate, gender, maritalStatus, grade, comments }`를 반환하며, 각 값은 `"off"`, `"optional"`, `"required"` 중 하나입니다(공개 `guestRegistrationFields` 설정에서 파싱. 값이 없거나 잘못되어 있으면 이메일과 전화번호는 선택, 나머지는 끔으로 대체). 요청에 일치하는 사이트 또는 교회 토큰이 없으면 `enableQRGuestRegistration`이 필요하며, 요청 빈도가 제한됨(429) |
| GET | `/search?term=&email=` | JWT | People.View, Member, or People.ViewNames | 이름이나 이메일로 교인 검색(최대 100명, 성, 그다음 이름 순 정렬). People.View 없이 People.ViewNames만 있는 호출자(디렉터리 접근 권한이 있는 교인 포함)는 기본 모델을 반환하는 이름 검색만 받을 수 있으며, `email` 검색은 `[]`를 반환 |
| GET | `/search/phone?number=` | JWT | People.View or Member | 전화번호로 검색 |
| GET | `/search/group?groupId=` | JWT | People.View or Member | 특정 그룹의 사람 가져오기. 호출자가 GroupMembers.View 권한이 있거나 그 그룹의 구성원이 아니면 `401` |
| GET | `/household/:householdId` | JWT | People.View, People.Edit, Attendance.Checkin, or own household | 가구의 모든 교인 가져오기. Attendance.Checkin은 있지만 두 가지 교인 권한이 모두 없는 호출자는 체크인 모델(이름, 사진, `membershipStatus`, `householdId`, `householdRole`, `birthDate`, `grade`, `nametagNotes`)을 받음. People.View나 People.Edit이 없는 다른 사람은 본인 가구만 읽을 수 있음(그 밖에는 401) |
| GET | `/attendance` | JWT | People.Edit | 필터(campusId, serviceId, serviceTimeId, groupId, categoryName, startDate, endDate)로 참석자 불러오기 |
| GET | `/demographics` | JWT | People.View | 교회 교인의 인구 통계: `{ total, ageGroups, membershipStatus, gender, maritalStatus, campus }`. `ageGroups`에는 연령대(`0-3`부터 `65+`까지, 생년월일이 있는 교인만 집계)마다 `{ group, female, male, unassigned }` 항목이 하나씩 있음. 나머지는 `{ name, count }` 목록이며(`campus`에는 캠퍼스 `id`도 포함), 빈 값은 `Unassigned`로 집계됨 |
| GET | `/possibleDuplicates` | JWT | People.Edit | 교회 전체에서 중복일 가능성이 있는 기록을 검사. 최대 100쌍을 `{ person1, person2, matchedOn }` 형태로 반환하며, `matchedOn`에는 `email`, `phone`, `nameBirthDate`(이름, 성, 생년월일이 같음) 중 해당하는 항목이 들어감. 이메일과 전화번호가 일치하는 경우에도 이름이 같아야 하며, 여섯 명을 넘는 사람이 공유한 값은 건너뜀 |
| GET | `/timeline?personIds=&groupIds=` | JWT | — | 사람과 그룹의 타임라인 데이터 불러오기. People.View가 없으면 사람은 기본 모델로 반환되며, 공개를 거부한 사람은 제외됨. GroupMembers.View가 없으면 호출자가 속하지 않은 기밀 그룹은 제외됨 |
| GET | `/directory/:id` | JWT | People.View, Member, or own record | 디렉터리 보기용 교인 가져오기(공개 설정을 따름). 전체 디렉터리를 가져오려면 ID로 `all`을 보냄. People.View가 있으면 호출자는 양식 제출 내역을 포함한 전체 기록을 받으며, `all`이면 모든 교인을 받음. 본인 기록을 요청하는 호출자도 전체 기록을 받음. 그 밖의 호출자는 디렉터리 접근 권한이 필요하며(그 밖에는 401), 이름, 사진, `membershipStatus`, 공개 규칙이 허용하는 연락처 필드를 받음. `all`의 경우에는 교회의 `directoryVisibility` 등급에 해당하는 교인 중 공개를 거부하지 않은 사람들의 기본 모델을 받음 |
| GET | `/claim/:churchId` | JWT | — | 현재 사용자를 위해 교회의 교인 기록을 연결(claim) |
| POST | `/` | JWT | People.Edit or EditSelf | 교인 생성 또는 업데이트(일괄) |
| POST | `/search` | JWT | People.View, Member, or People.ViewNames | 교인 검색(POST 버전). 본문: `{ term }` 또는 `{ email }`. `GET /search`와 같은 이름 전용 규칙 적용 |
| POST | `/advancedSearch` | JWT | People.View or People.Edit | 여러 조건 검색(나이, birthMonth, membershipStatus 등). `hasLogin` 조건(`"true"` 또는 `"false"`)은 People.View가 필요하며, 없으면 403을 반환합니다. 본문은 조건의 배열이며, 본문이 비어 있으면 조건이 없는 것으로 보고, 배열이 아닌 다른 본문은 400을 반환 |
| POST | `/loadOrCreate` | Public | — | 이메일로 교인을 찾거나 만들기. 본문: `{ churchId, email, firstName, lastName }` |
| POST | `/guest-register` | Public | — | QR 손님 가입. 본문: `{ churchId, members: [{ firstName, lastName, email?, phone?, birthDate?, gender?, grade? }], address?, maritalStatus?, comments? }`(1~10명. email, phone, maritalStatus는 첫 번째 교인에게만 적용). 교회가 끈 필드는 버리며, 필수 값이 없거나 잘못된 값이면 400을 반환. 먼저 기존 교인을 재사용함. 교인은 같은 이름(대소문자 무시)을 가진 삭제되지 않은 사람이 정확히 한 명일 때, 같은 이메일 또는 전화번호 숫자(집, 직장, 휴대폰)를 가진 경우에 일치함. 이메일과 전화번호가 없는 교인은 일치한 가구 안에서 이름으로 일치함. 일치한 교인은 절대 수정하지 않음. 일치하지 않은 교인은 일치한 가구에 합류하거나, 그렇지 않으면 첫 번째 교인의 성을 이름으로 쓰는 새 가구에 공유 `address`와 함께 `membershipStatus: "Visitor"`로 추가됨. `comments`는 첫 번째 교인의 메모로 저장하며, `guestRegistrationGroupId`가 설정되어 있으면 모든 사람을 그 비공개 그룹에 추가함. `guestRegistrationRecordAttendance`가 `"true"`이면 그 그룹의 예정된 예배 시간 중 지금 체크인 기간이 열려 있는 시간에 출석을 기록함. `{ householdId, people: [{ id, name }] }`를 반환하며, 저장된 이름이 아니라 제출된 이름을 되돌려 줌. 옵션 호출과 같은 옵트인, 토큰, 요청 빈도 규칙 적용 |
| POST | `/household/:householdId` | JWT | People.Edit | 가구 구성원 배정 업데이트 |
| POST | `/public/email` | Public | — | 교인에게 이메일 보내기. 본문: `{ churchId, personId, subject, body, appName }` |
| POST | `/duplicates` | JWT | People.View or People.Edit | 기록을 만들기 전 등에, 한 세트의 정보를 기존 사람과 비교. 본문: `{ email, phone, firstName, lastName, birthDate }`(모두 선택 사항). 이메일이 일치하거나, 집, 직장, 휴대폰 번호의 숫자가 같거나, 이름, 성, 생년월일이 같은 사람을 최대 25명 반환. 본문에 이메일도, 전화번호도, 완전한 이름과 생년월일도 없으면 `[]`를 반환. People.View가 없는 호출자는 디렉터리에 등록된 사람만 받음 |
| POST | `/merge` | JWT | People.Edit, plus access to what moves | 두 기록을 병합. 본문: `{ winnerId, loserId, person? }`, 여기서 `person`은 유지할 필드 값을 담음. 그룹 구성원 자격, 출석, 헌금, 양식, 메모 등은 `winnerId`로 옮겨지고 `loserId`는 제거되며, 전부 아니면 전무(all or nothing). 호출자는 또한 그룹 구성원, 출석, 헌금에 대한 보기 권한, 양식 접근 권한, 제거되는 사람의 기록이 있는 곳에 대한 편집 권한이 있어야 하며, 그렇지 않으면 이유가 `error`에 담긴 `401`. `id`가 없거나, 둘이 같거나, `loserId`가 호출자 본인의 기록이면 `400`; 어느 한 사람이라도 찾을 수 없으면 `404`. `{ id, removedId, sharedLogin }`을 반환 |
| POST | `/stationGuest` | Station key | Attendance.Checkin | 체크인 스테이션에서 기존 가구에 손님을 추가. 본문: `{ first, last, email, householdId }`. `{ id }`를 반환. 다른 종류의 자격 증명이면 `403`; 필드가 없거나 가구가 존재하지 않으면 `400` |
| POST | `/familyMember` | JWT | People.EditSelf | 호출자 본인의 가구에 교인 추가. 본문: `{ first, last, prefix, mobilePhone, email, photo, householdRole }`. `first`만 필수(없으면 400). `last`는 호출자의 성이 기본값이고, `householdRole`(`Head`, `Spouse`, `Child`, 또는 `Other`)은 `Other`가 기본값. 호출자가 그 가구의 세대주나 배우자가 아니거나(또는 18세 미만인 것으로 확인된 경우) `Head` 또는 `Spouse`를 추가할 수 없으며, 그 역할은 `Other`로 저장됩니다. `photo`는 최대 5MB의 PNG 데이터 URL이며, 그 밖의 값은 무시됨. 교회에 디렉터리 승인 그룹(`directoryApprovalGroupId` 설정)이 있으면 403을 반환하고, 호출자에게 교인 기록이나 가구가 없으면 401을 반환. `person.created`를 보냄 |
| POST | `/bulk-update` | JWT | People.Edit | 여러 교인에게 같은 값을 설정. 본문: `{ personIds, updates }`이며, `updates`에는 `membershipStatus`, `maritalStatus`, `gender`, `optedOut`, `campusId`, `grade`, `school`이 들어갈 수 있고 다른 키는 무시됨. `personIds`가 비어 있거나 `updates`에 위 키가 하나도 없으면 400을 반환하며, 교회에 없는 ID가 하나라도 있으면 404(`missingIds` 포함)를 반환하고 아무것도 변경하지 않음. `{ success, updatedIds, count, batchId }`를 반환하고 교인마다 `person.updated`를 보냄. `batchId`는 [배치](#batches)를 통해 실행 취소할 수 있음 |
| POST | `/bulk-delete` | JWT | People.Edit | 여러 교인을 한 번에 삭제. 본문: `{ personIds }`. 목록이 비어 있으면 400을 반환하며, 교회에 없는 ID가 하나라도 있으면 404(`missingIds` 포함)를 반환하고 아무것도 삭제하지 않음. `{ success, deletedIds, count, batchId }`를 반환하고 교인마다 `person.destroyed`를 보냄. `batchId`는 [배치](#batches)를 통해 실행 취소할 수 있음 |
| DELETE | `/:id` | JWT | People.Edit | 교인 삭제 |

### 예시: 교인 검색하기

```
GET /membership/people/search?term=John
Authorization: Bearer <token>
```

```json
[
  {
    "id": "abc-123",
    "name": { "first": "John", "last": "Smith" },
    "contactInfo": { "email": "john@example.com" },
    "membershipStatus": "Member"
  }
]
```

### 예시: 교인 만들기

```
POST /membership/people
Authorization: Bearer <token>

[{ "firstName": "Jane", "lastName": "Doe", "contactInfo": { "email": "jane@example.com" } }]
```

## 사용자 {#users}

기본 경로: `/membership/users`

로그인, 등록, 비밀번호 관리 엔드포인트는 [인증 및 권한](./authentication.md)을 참고하세요.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| POST | `/login` | Public | — | 로그인(이메일/비밀번호, JWT 갱신, 또는 authGuid) |
| POST | `/register` | Public | — | 새 사용자 등록 |
| POST | `/forgot` | Public | — | 비밀번호 재설정 이메일 보내기 |
| POST | `/setPasswordGuid` | Public | — | 이메일 링크의 인증 GUID로 비밀번호 설정 |
| POST | `/verifyCredentials` | Public | — | 이메일/비밀번호를 확인하고 연결된 교회 반환 |
| POST | `/loadOrCreate` | JWT | — | 이메일이나 userId로 사용자를 찾거나 만들기 |
| POST | `/setDisplayName` | JWT | — | 사용자의 이름과 성 업데이트 |
| POST | `/updateEmail` | JWT | — | 사용자의 이메일 주소를 변경. 본문: `{ email, userId?, code? }`. 호출자가 본인 주소를 변경하고 서버가 메일을 보낼 수 있으면, `code` 없는 요청은 새 주소로 6자리 코드를 보내고 변경되지 않은 사용자를 `codeSent: true`와 함께 반환합니다. 15분 안에 `code`와 함께 반복하면 변경됩니다. 잘못되었거나 만료된 코드는 400, 너무 많은 코드나 시도 후에는 429를 반환합니다 |
| POST | `/updatePassword` | JWT | — | 사용자의 비밀번호 변경(최소 6자) |
| POST | `/updateOptedOut` | JWT | — | 교인의 수신 거부 상태 설정 |
| POST | `/sendInviteEmail` | JWT | People.Edit | 이 교회의 사람에게 초대 이메일 보내기(`email`, `personName`, `contextName`). 버튼은 계정이 없는 사람에게는 **Sign Up**, 기존 사용자에게는 **Log In**으로 표시됨. 한 번도 로그인하지 않은 사용자에게는 대신 7일 뒤 만료되는 **Set Your Password** 링크가 제공됨. 고정 템플릿이므로 교회의 일일 이메일 한도에는 포함되지 않음. 대신 별도의 한도가 있음: 한 주소에 하루 5건, 교회 전체에 하루 300건(초과하면 `429`) |
| GET | `/search?term=` | JWT | Server.Admin | 이름이나 이메일로 모든 사용자 검색 |
| DELETE | `/` | JWT | — | 현재 사용자 계정 삭제 |

## 교회 {#churches}

기본 경로: `/membership/churches`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | — | 현재 사용자의 모든 교회 불러오기 |
| GET | `/current` | JWT | — | 호출자 본인의 교회를 `{ id, name, subDomain }` 형태로 반환. 토큰만 가진 클라이언트용. 교회가 더 이상 없으면 404 |
| GET | `/:id` | JWT | — | ID로 교회 가져오기 |
| GET | `/:id/getDomainAdmin` | JWT | — | 교회의 도메인 관리자 사용자 가져오기 |
| GET | `/:id/impersonate` | JWT | Server.Admin | 교회로 대리 로그인(서버 관리자만) |
| GET | `/all?term=` | JWT | Server.Admin | 모든 교회 검색(관리자) |
| GET | `/search/?name=` | Public | — | 이름으로 교회 검색 |
| GET | `/lookup/?subDomain=&id=` | Public | — | 서브도메인이나 ID로 교회 찾기 |
| POST | `/` | JWT | Settings.Edit | 교회 정보 업데이트 |
| POST | `/add` | JWT | — | 새 교회 등록. 필수 필드: name, address1, city, state, zip, country |
| POST | `/search` | Public | — | 이름으로 교회 검색(POST 버전) |
| POST | `/select` | JWT | — | 교회 선택 또는 전환. 본문: `{ churchId }` 또는 `{ subDomain }` |
| POST | `/:id/archive` | JWT | Server.Admin | 교회 보관 또는 보관 해제 |
| POST | `/:id/emailApproval` | JWT | Server.Admin | 교회가 자체 이메일(이메일 템플릿, 양식 후속 조치, 워크플로 이메일)을 보내도록 승인하거나 승인을 철회. 본문: `{ approved }`. 교회의 `emailApprovedDate`를 설정하거나 지우고 교회를 반환. 교회가 없으면 404 |
| POST | `/byIds` | Public | — | ID로 여러 교회 불러오기 |
| DELETE | `/deleteAbandoned` | JWT | Server.Admin | 7일 이상 방치된 교회 삭제 |

## 캠퍼스 {#campuses}

기본 경로: `/membership/campuses`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | — | 교회의 캠퍼스를 이름순으로 나열 |
| GET | `/:id` | JWT | — | ID로 캠퍼스 가져오기 |
| GET | `/public/:churchId` | Public | — | 교회의 캠퍼스를 `{ id, name }` 형태로만 반환. 그룹 둘러보기 같은 공개 캠퍼스 필터용 |
| POST | `/` | JWT | Settings.Edit | 캠퍼스 생성 또는 업데이트(일괄). 필드: `name`, `address1`, `address2`, `city`, `state`, `zip`, `timezone`, `website` |
| DELETE | `/:id` | JWT | Settings.Edit | 캠퍼스 삭제. 해당 행은 삭제 표시되며 위의 어떤 조회에도 더 이상 나타나지 않음 |

## 그룹 {#groups}

기본 경로: `/membership/groups`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | — | 모든 그룹 목록 |
| GET | `/:id` | JWT | — | ID로 그룹 가져오기 |
| GET | `/search?campusId=&serviceId=&serviceTimeId=` | JWT | — | 예배 필터로 그룹 검색 |
| GET | `/my` | JWT | — | 현재 사용자의 그룹 가져오기 |
| GET | `/my/:tag` | JWT | — | 태그로 필터링한 현재 사용자의 그룹 가져오기 |
| GET | `/tag/:tag` | JWT | — | 특정 태그를 가진 모든 그룹 가져오기 |
| GET | `/public/:churchId/:id` | Public | — | 교회와 ID로 공개 그룹 가져오기 |
| GET | `/public/:churchId/tag/:tag` | Public | — | 태그로 공개 그룹 가져오기 |
| GET | `/public/:churchId/label?label=` | Public | — | 라벨로 공개 그룹 가져오기 |
| GET | `/public/:churchId/slug/:slug` | Public | — | 슬러그로 공개 그룹 가져오기 |
| GET | `/public/:churchId/list` | Public | — | 교회의 `standard` 태그 그룹을 나열하며, 보관되었거나 기밀인 그룹은 제외. 카테고리, 그다음 이름 순으로 정렬하고 각 그룹에 `memberCount`를 포함 |
| GET | `/health/summary` | JWT | GroupMembers.View | `standard` 그룹마다 한 행: `{ groupId, name, categoryName, memberCount, leaderCount, averageAge, femaleCount, maleCount, joins90, leaves90, churnRate90 }`. `joins90`과 `leaves90`은 최근 90일을 집계하며, `churnRate90`은 그 기간 시작 시점 그룹 인원 대비 탈퇴 인원의 백분율 |
| GET | `/:id/health` | JWT | GroupMembers.View or group leader | 그룹 하나의 상태 상세: `{ memberCount, leaderCount, averageAge, joins90, leaves90, churnRate90, monthly, demographics }`. `monthly`에는 최근 12개 달력 월마다 `{ month, joins, leaves }`가 있고, `demographics`에는 구성원의 `gender`와 `ageGroups` 분포가 있음 |
| GET | `/:id/plans` | JWT | Group member, Groups.Edit, or Plans.Edit | 그룹이 [연결된 그룹](#associated-groups)을 통해 연결된 예배 계획 중 콘텐츠 유형이 `planType`인 것. 최신 예배 날짜가 먼저 옴. `settings`가 `past` 또는 `future`인 연결은 계획을 오늘 기준 해당 쪽으로만 제한함. 구성원이 아니고 두 권한도 없는 호출자는 403을 반환하며, 연결된 계획 유형이 없으면 `[]`를 반환 |
| POST | `/` | JWT | Groups.Edit | 그룹 생성 또는 업데이트(슬러그 자동 생성). 본문은 배열이어야 하며, 배열이 아니거나 그룹에 `name`도 `slug`도 없으면 `400` |
| DELETE | `/:id` | JWT | Groups.Edit | 그룹 삭제(사역 그룹이면 하위 팀도 함께 삭제) |

## 그룹 구성원 {#group-members}

기본 경로: `/membership/groupmembers`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:id` | JWT | GroupMembers.View | ID로 그룹 구성원 가져오기 |
| GET | `/` | JWT | GroupMembers.View* | 그룹 구성원 목록. `?groupId=`, `?groupIds=`, `?personId=`로 필터링. *사용자가 그 그룹에 속해 있거나 본인의 personId를 조회하는 경우에도 허용되며, Attendance.View 또는 Attendance.Edit 권한이 있으면 기밀이 아닌 모든 그룹의 `?groupId=`도 허용됨(이 경우 13세 미만 구성원도 포함) |
| GET | `/my` | JWT | — | 현재 사용자의 그룹 소속 가져오기 |
| GET | `/basic/:groupId` | JWT | — (confidential groups: group member or GroupMembers.View) | 그룹의 기본 구성원 목록(`id`, `groupId`, `personId`, `displayName`) 가져오기. 기밀 그룹이면 호출자가 그 그룹에 속해 있거나 GroupMembers.View가 있어야 함(그 밖에는 401). 13세 미만인 것으로 알려진 구성원은 호출자가 GroupMembers.View, Attendance.View, Attendance.Edit을 가졌거나 그 그룹을 이끄는 경우가 아니면 제외됨 |
| GET | `/public/leaders/:churchId/:groupId` | Public | — | 그룹 리더 가져오기(공개) |
| GET | `/public/:churchId/:groupId` | Public | — | 그룹의 공개 명단 가져오기(최소 필드: `personId`, `displayName`, `leader`, 사진). 그룹이 `publicRoster`로 옵트인하고 보관되지 않았거나 기밀이 아닌 경우에만 제공. 웹사이트 빌더의 `staffGrid` 요소를 뒷받침 |
| POST | `/` | JWT | GroupMembers.Edit | 그룹 구성원 추가 또는 업데이트 |
| POST | `/bulk-add` | JWT | GroupMembers.Edit | 여러 교인을 한 그룹에 추가. 본문: `{ groupId, personIds }`. 이미 그룹에 있는 교인은 건너뛰고, 나머지는 리더가 아닌 구성원으로 합류함. `{ success, addedIds, count, batchId }`를 반환(`addedIds`는 교인 ID)하며, 교인마다 `group.member.added`를 보냄. `groupId`나 `personIds`가 없으면 400. `batchId`는 [배치](#batches)를 통해 실행 취소할 수 있음 |
| POST | `/bulk-remove` | JWT | GroupMembers.Edit | 여러 교인을 한 그룹에서 제거. 본문: `{ groupId, personIds }`. 그룹에 없는 ID는 무시됨. `{ success, removedIds, count, batchId }`를 반환(`removedIds`는 교인 ID)하며, 교인마다 `group.member.removed`를 보냄. `groupId`나 `personIds`가 없으면 400. `batchId`는 [배치](#batches)를 통해 실행 취소할 수 있음 |
| POST | `/self` | JWT | — | 로그인한 사람으로서 그룹에 가입. 본문: `{ groupId }`(없으면 400). 그룹의 `joinPolicy`가 기본값인 `open`일 때만 동작함. 그룹이 가입 요청을 받으면 409와 `{ redirect: "request" }`를 반환([그룹 가입 요청](#group-join-requests) 사용), 그룹이 `closed`이거나, 사역(`ministry` 태그가 붙음, `joinPolicy`와 관계없음)이거나, 요청을 받지 않는 기밀 그룹이면 403, 그룹이 없거나 보관되었으면 404, 호출자에게 사람 기록이 없으면 401을 반환. 이미 속한 호출자에게는 기존 구성원 자격을 돌려줌. `group.member.added`를 보냄 |
| DELETE | `/:id` | JWT | GroupMembers.Edit | 그룹 구성원 제거 |

## 그룹 가입 요청 {#group-join-requests}

기본 경로: `/membership/groupjoinrequests`

`joinPolicy`가 `request`인 그룹에 가입하기 위한 요청입니다. 요청의 `status`는 `pending`, `approved`, `declined`, `cancelled` 중 하나입니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/my` | JWT | — | 로그인한 교인의 요청을 최신순으로 반환. 각 항목의 `group`에 그룹의 `id`와 `name`이 있음 |
| GET | `/group/:groupId` | JWT | GroupMembers.Edit or group leader | 그룹 하나의 대기 중인 요청을 오래된 순서로 반환. 각 항목의 `person`에 요청자의 이름, 사진, 이메일이 있음 |
| GET | `/pending` | JWT | GroupMembers.Edit | 교회의 대기 중인 모든 요청을 오래된 순서로 반환. `person`과 `group`이 포함됨 |
| POST | `/` | JWT | — | 로그인한 교인으로서 그룹 가입을 요청. 본문: `{ groupId, message }`(단일 객체. `message`는 선택 사항이며 1,000자로 잘림). `groupId`가 없거나 그룹이 요청을 받지 않으면 400, 그룹이 없거나 보관되었으면 404, 호출자가 이미 구성원이면 409를 반환. 요청이 대기 중일 때 다시 요청하면 기존 요청을 반환함. 그룹의 리더에게 알리고 `group.member.requested`를 보냄 |
| POST | `/:id/approve` | JWT | GroupMembers.Edit or group leader | 대기 중인 요청 승인: 교인을 리더가 아닌 구성원으로 그룹에 추가하고, 요청을 `approved`로 표시하며, 요청자에게 알리고, `group.member.added`를 보냄. 찾을 수 없으면 404, 더 이상 대기 상태가 아니면 400 |
| POST | `/:id/decline` | JWT | GroupMembers.Edit or group leader | 대기 중인 요청을 거절하고 요청자에게 알림. 본문: `{ declineReason }`(선택 사항, 500자로 잘리며 알림에 포함됨). 찾을 수 없으면 404, 더 이상 대기 상태가 아니면 400 |
| DELETE | `/:id` | JWT | Requester or GroupMembers.Edit | 요청 취소. 대기 중인 요청은 삭제하지 않고 `cancelled`로 표시하며, 이미 처리된 요청은 그대로 둠. 찾을 수 없으면 404 |

## 연결된 그룹 {#associated-groups}

기본 경로: `/membership/associatedGroups`

그룹을 `contentType`과 `contentId`로 다른 레코드에 연결합니다. 예배 계획 유형(`contentType` `planType`)은 이를 사용해 어떤 그룹이 계획을 볼 수 있는지 결정합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/content/:contentType/:contentId` | JWT | — | 레코드 하나에 연결된 그룹을 `{ id, churchId, contentType, contentId, groupId, settings }` 행으로 반환 |
| GET | `/group/:groupId?contentType=` | JWT | — | 그룹 하나에 연결된 레코드. `contentType`은 선택 사항이며, 지정하면 결과를 그 유형으로 좁힘 |
| POST | `/` | JWT | Plans.Edit | 연결 생성 또는 업데이트(일괄). 각 항목: `{ contentType, contentId, groupId, settings }`. `planType` 연결에서 `settings`가 `past` 또는 `future`이면 그룹이 볼 수 있는 계획을 그 범위로 제한함 |
| DELETE | `/:id` | JWT | Plans.Edit | 연결 삭제 |

## 가구 {#households}

기본 경로: `/membership/households`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | People.View or People.Edit | 모든 가구 목록 |
| GET | `/:id` | JWT | People.View, People.Edit, or own household | ID로 가구 가져오기 |
| POST | `/` | JWT | People.Edit | 가구 생성 또는 업데이트 |
| DELETE | `/:id` | JWT | People.Edit | 가구 삭제 |

## 가구 픽업 {#household-pickup}

기본 경로: `/membership/householdpickup`

가구의 픽업 명단에 있는 사람들이며, 각 사람의 `status`는 `trusted` 또는 `notAuthorized`입니다. 체크인은 이 명단을 읽어, 체크아웃 때 누가 데려갈 수 있는지 키오스크에 표시합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:householdId` | JWT | People.View, People.Edit, Attendance.Checkin, or own household | 가구의 픽업 인원을 `status`, 그다음 `name` 순으로 정렬해 나열 |
| POST | `/` | JWT | People.Edit | 픽업 인원 생성 또는 업데이트(일괄). 각 항목: `{ householdId, name, status, personId, relationship, photoUrl, notes }`. `personId`, `relationship`, `photoUrl`, `notes`는 선택 사항 |
| DELETE | `/:id` | JWT | People.Edit | 픽업 인원 삭제 |

## 목록 {#lists}

기본 경로: `/membership/lists`

저장된 교인 목록입니다. 목록에는 `rules` 트리 `{ match, conditions, groups }`가 저장되며, 서버는 이를 평가해 목록의 교인을 찾습니다. `match`는 `all`, `any`, `none` 중 하나이고, 각 조건은 `provider`(`person`, `group`, `form`, `field`, `giving`, `attendance`, `list` 중 하나)를 지정합니다. 사용자 지정 필드 조건은 [사용자 지정 교인 필드](../custom-fields.md#filtering-people-and-saved-lists)를 참고하세요. `scope`가 `private`인 목록은 만든 교인의 것이며, 다른 사람이 요청하면 404를 받습니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | People.View | 저장된 목록을 카테고리, 그다음 이름 순으로 나열하며 각 목록에 `createdByPersonName`을 포함. 다른 사람의 비공개 목록은 제외 |
| GET | `/:id` | JWT | People.View | ID로 목록 가져오기. 없거나 다른 사람의 비공개 목록이면 404 |
| GET | `/:id/people` | JWT | People.View | 목록의 규칙을 평가해 일치하는 교인을 반환. 목록에 `rules`가 없으면 400. 헌금을 기준으로 필터링하는 규칙이 있는 목록은 Donations.View도 필요(없으면 401) |
| POST | `/preview` | JWT | People.View | 목록을 저장하지 않고 규칙을 평가해 일치하는 교인을 반환. 본문: `{ rules, householdInclusion }`. `rules`는 필수(없으면 400). 헌금을 기준으로 필터링하는 규칙은 Donations.View도 필요(없으면 401) |
| POST | `/` | JWT | People.Edit | 목록 생성 또는 업데이트(일괄). 필드: `name`, `category`, `rules`, `conditions`, `scope`(기본값 `org`, 또는 `private`), `householdInclusion`(기본값 `none`, `children`, 또는 `household`), `autoRefresh`, `notifyOnChange`, `actions`. 생성자는 목록을 만들 때 설정되며 바뀌지 않음. 헌금을 기준으로 필터링하는 규칙은 Donations.View도 필요(없으면 401)이며, 호출자가 볼 수 없는 목록을 업데이트하면 404를 반환 |
| DELETE | `/:id` | JWT | People.Edit | 목록과 저장된 구성원 삭제. 다른 사람의 비공개 목록이면 404 |

## 교인 필드 {#person-fields}

기본 경로: `/membership/personfields`

교회의 사용자 지정 교인 필드 정의입니다. 필드 유형, 값 형식, 필드로 교인을 필터링하는 방법은 [사용자 지정 교인 필드](../custom-fields.md)를 참고하세요.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | People.View | 교회의 사용자 지정 교인 필드를 `sort`, 그다음 `name` 순으로 나열. 호출자가 필드 자체의 `permissions.view`를 충족하지 않는 필드는 제외 |
| POST | `/` | JWT | People.Edit | 필드 생성 또는 업데이트(일괄). 각 항목: `{ name, fieldType, choices, sort }`. 업데이트는 모든 속성을 교체하므로 `choices`를 생략하면 비워짐. 커스터마이즈 팩이 소유한 필드나 자체 권한이 있는 필드를 변경하려면 Settings.Edit가 필요(없으면 403) |
| DELETE | `/:id` | JWT | People.Edit | 필드와 그 필드에 저장된 모든 값 삭제. 커스터마이즈 팩이 소유한 필드는 대신 보관되며(값은 유지), Settings.Edit가 필요 |

2026년 11월부터 이 교인 필드는 `entityType`이 `person`인 [사용자 지정 필드](#custom-fields)로 저장됩니다. 그래서 이 리소스와 `/personfieldvalues`는 새 필드와 함께 계속 동작합니다.

## 교인 필드 값 {#person-field-values}

기본 경로: `/membership/personfieldvalues`

각 교인이 사용자 지정 필드마다 저장한 값이며, 항상 문자열입니다. [사용자 지정 교인 필드](../custom-fields.md#field-values)를 참고하세요.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/person/:personId` | JWT | People.View | 교인 한 명에 대해 저장된 모든 사용자 지정 필드 값 |
| GET | `/field/:fieldId` | JWT | People.View | 값이 있는 모든 교인의 필드 값 하나 |
| POST | `/` | JWT | People.Edit | 값 설정 또는 지우기(일괄). 각 항목: `{ personId, fieldId, value }`. 교인과 필드로 값을 맞추므로, 이미 있는 값은 교체되고, 빈 `value`는 값을 삭제함. 요청에 포함된 각 교인에 대해 지금 저장된 모든 값을 반환 |

## 커스터마이즈 {#customizations}

기본 경로: `/membership/customizations`

교회의 커스터마이즈 팩입니다. 사용자 지정 필드를 선언하고 이를 B1 Admin 화면에 배치하는 JSON 매니페스트입니다. 매니페스트 형식은 [커스터마이즈](../../../b1-admin/settings/customizations.md)를 참고하세요.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/active` | JWT | — | 렌더링을 위해 교회에서 사용 설정된 팩을 순서대로 반환. 약한 ETag를 보내므로, 바뀌지 않은 세트는 304로 응답 |
| GET | `/` | JWT | Settings.Edit | 최신 버전, 사용 설정 상태, 순서와 함께 모든 팩을 반환 |
| GET | `/:packId/history` | JWT | Settings.Edit | 팩 하나의 저장된 모든 버전을 반환 |
| POST | `/validate` | JWT | Settings.Edit | 저장하지 않고 매니페스트를 검사. 본문: `{ manifest }`(객체) 또는 `{ manifestJson }`(문자열), 그리고 선택 사항인 `packId`. `{ valid, errors, warnings, impact }`를 반환하며, `impact`는 게시하면 팩의 최신 버전과 비교해 무엇이 바뀌는지 요약함 |
| POST | `/publish` | JWT | Settings.Edit | 검사한 뒤 새 버전을 저장. 본문은 `/validate`와 같고, 선택 사항인 `name`과 `sort`를 더 받을 수 있음. 매니페스트가 잘못되면 오류와 함께 400. 게시하면 팩의 필드를 만들거나 업데이트하고, 더 이상 선언하지 않는 필드를 보관함(값은 유지). `{ customization, impact, warnings, fieldSync }`를 반환 |
| POST | `/reorder` | JWT | Settings.Edit | 팩 순서 설정. 본문: `{ packIds }`. 두 팩이 같은 것을 정의하면 뒤에 있는 팩이 우선함 |
| POST | `/:packId/toggle` | JWT | Settings.Edit | 팩 사용 설정 또는 해제. 본문: `{ enabled }` |
| POST | `/:packId/rollback/:version` | JWT | Settings.Edit | 이전 버전을 팩의 가장 최신 버전으로 저장 |
| POST | `/trigger-webhook` | JWT | Object view, plus the action's `permissions` | 레코드 하나에 대해 팩의 웹훅 동작을 실행. 본문: `{ webhookKey, entityType, entityId, packId? }`. 해당 키를 가진 교회의 활성 [웹훅](#webhooks)에 `customization.action` 이벤트를 보냄. 활성화된 팩 중 그 객체의 화면에 해당 동작이 없으면 403, 일치하는 웹훅이 설정되어 있지 않으면 404 |
| DELETE | `/:packId` | JWT | Settings.Edit | 팩과 그 기록 삭제. 그 팩만 정의한 필드는 보관되며, 그 값은 유지됨 |

## 사용자 지정 필드 {#custom-fields}

기본 경로: `/membership/customfields`

모든 객체 유형(`person`, `group`, `fund`, `donation`, `campaign` 등 [커스터마이즈](../../../b1-admin/settings/customizations.md#objects-and-native-fields)에 나열된 다른 유형 포함)의 사용자 지정 필드 정의입니다. 접근은 객체 자체의 보기 및 편집 권한을 따르며, 필드의 `config.permissions`로 더 좁힐 수 있습니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/?entityType=&includeArchived=` | JWT | Object view | 교회의 필드를 객체 유형 하나에 대해, 또는 호출자가 볼 수 있는 모든 유형에 대해 반환. `includeArchived=true`가 아니면 보관된 필드는 제외. 알 수 없는 `entityType`이면 400 |
| POST | `/` | JWT | Object edit | 필드 하나 또는 필드 배열을 생성하거나 업데이트. `id`가 없는 항목은 `entityType`과 키로 기존 필드와 맞춤. 팩이 소유한 필드와 필드의 `config.permissions` 또는 `config.memberApp`은 Settings.Edit가 필요 |
| DELETE | `/:id?purge=` | JWT | Object edit | 필드를 보관(값은 유지). `purge=true`(Settings.Edit 필요)는 필드와 모든 값을 삭제 |

## 사용자 지정 필드 값 {#custom-field-values}

기본 경로: `/membership/customfieldvalues`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/self` | JWT | — | `memberApp`으로 표시된 사람 필드에 대해 로그인한 사람 본인의 값: `{ fields, values }`. 각 필드에는 `key`, `label`, `type`, `mode`(`view` 또는 `edit`)와 입력 설정이 있으며, `values`는 필드 키를 저장된 텍스트에 연결합니다. 로그인에 연결된 사람이 없으면 401 |
| POST | `/self` | JWT | People.EditSelf | 로그인한 사람 본인의 값을 설정. 본문: `[{ fieldKey, value }]`, `edit`로 표시된 필드에만 해당. 무언가를 쓰기 전에 모든 항목을 확인합니다(첫 번째 문제에서 400). 교회에 디렉터리 승인 그룹이 있으면 403. 대신 `custom.<key>` 행을 가진 `directoryUpdate` 작업을 보내세요. `GET /self`와 같은 형태로 반환 |
| GET | `/:entityType/:entityId` | JWT | Object view | 레코드 하나에 대해 호출자가 볼 수 있는 모든 값 |
| POST | `/query` | JWT | Object view | 여러 레코드의 값을 한 번에 조회. 본문: `{ entityType, entityIds, fieldKeys? }` |
| POST | `/` | JWT | Object edit | 값 설정 또는 지우기(항목 하나 또는 배열). 무엇이든 저장하기 전에 모든 항목을 객체와 필드의 편집 권한에 대해 확인 |

## 역할 {#roles}

기본 경로: `/membership/roles`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:id` | JWT | Roles.View | ID로 역할 가져오기 |
| GET | `/church/:churchId` | JWT | Roles.View | 교회의 모든 역할 가져오기. 각 역할에는 그 역할에 속한 서로 다른 사용자 수인 `memberCount`가 포함됨 |
| POST | `/` | JWT | Roles.Edit | 역할 생성 또는 업데이트 |
| DELETE | `/:id` | JWT | Roles.Edit | 역할 삭제(권한과 구성원도 함께 제거) |

## 역할 구성원 {#role-members}

기본 경로: `/membership/rolemembers`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/roles/:id` | JWT | Roles.View | 역할의 구성원 가져오기. 사용자 세부 정보를 포함하려면 `?include=users`를 추가 |
| POST | `/` | JWT | Roles.Edit | 역할에 구성원 추가(이메일이 없으면 사용자를 만듦) |
| DELETE | `/:id` | JWT | Roles.View | 역할 구성원 제거 |
| DELETE | `/self/:churchId/:userId` | JWT | — | 교회에서 본인 제거 |

## 역할 권한 {#role-permissions}

기본 경로: `/membership/rolepermissions`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/roles/:id` | JWT | Roles.View | 역할의 권한 가져오기("Everyone" 역할은 ID로 `null` 사용) |
| POST | `/` | JWT | Roles.Edit | 역할 권한 생성 또는 업데이트. 호출자가 서버 관리자가 아니면 `Lessons` 권한(Lessons.church 카탈로그 편집)에는 `400`. 교회 자체의 `Schedules` 권한은 허용됨 |
| DELETE | `/:id` | JWT | Roles.Edit | 역할 권한 삭제 |

## 권한 {#permissions}

기본 경로: `/membership/permissions`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | — | 사용 가능한 모든 권한의 전체 목록 가져오기 |

각 항목에는 `apiName`, `section`(콘텐츠 유형), `action`, 그리고 B1Admin 역할 편집기가 보여 주는 `displaySection` / `displayAction` 레이블이 있습니다. 최근 추가된 항목은 `MembershipApi` / `People` / `View Names`(**View People Names Only**, People and Groups 아래)와 `GivingApi` / `Donations` / `Enter`(**Enter Donations**, Donations 아래. [헌금 묶음](./giving.md#donation-batches) 참고)입니다.

## 양식 {#forms}

기본 경로: `/membership/forms`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | Forms.Admin or Forms.Edit | 모든 양식 목록(관리자는 모두 보고, 편집자는 배정된 양식과 교인이 아닌 사람을 위한 양식을 봄) |
| GET | `/:id` | JWT | Form access | ID로 양식 가져오기 |
| GET | `/archived` | JWT | Forms.Admin or Forms.Edit | 보관된 양식 목록 |
| GET | `/group/:groupId` | JWT | Group member, group leader, or Forms.Admin | 그룹에 연결된 독립형 양식(`forms.groupId`). 보관된 양식은 제외하고 이름순으로 정렬. `id`, `name`, `description`, `open`(사용 가능 기간 안에 있는지)을 반환. 구성원은 열린 양식만 받고, 리더와 양식 관리자는 닫힌 양식도 받음. 그룹 페이지의 연결된 양식을 뒷받침 |
| GET | `/standalone/:id?churchId=` | JWT | — | 독립형 양식 가져오기(제한된 양식은 인증 필요) |
| POST | `/` | JWT | Forms.Admin or Forms.Edit | 양식 생성 또는 업데이트. 독립형 양식은 선택 사항인 `photoUrl`(양식 위에 표시되는 머리글 사진)과 `groupId`(연결된 그룹)를 받을 수 있음 |
| POST | `/duplicate/:id` | JWT | Form access | 양식과 그 질문을 복사하고 새 양식을 반환. 복사본은 원본 이름에 ` (Copy)`를 붙이며 보관되지 않음. 복사된 각 질문의 `showIf` 조건은 그 조건이 의존하는 복사된 질문을 가리킴 |
| DELETE | `/:id` | JWT | Form access | 양식 삭제 |

## 양식 제출 {#form-submissions}

기본 경로: `/membership/formsubmissions`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | Forms.Admin or Forms.Edit | 제출 목록. `?personId=` 또는 `?formId=`로 필터링 |
| GET | `/my?include=questions,answers` | JWT | — | 본인 범위: 로그인한 교인이 제출했거나 본인의 교인 기록과 연결된 독립형 양식 제출(교인 양식 제외)을 최신순으로 최대 50개 반환. 각 항목에는 `form.name`이 포함됨. 연결된 교인 기록은 `contentType`이 `person`이고 `contentId`가 본인의 교인 ID인 것(예: 관리자가 교인 정보를 바꾼 뒤)을 말함. `include`를 지정하면 각 양식의 질문과 제출의 답변을 붙임. 사용자가 교인과 연결되어 있지 않으면 `401` 반환. 교인 Me 페이지의 **My Forms** 섹션을 뒷받침 |
| GET | `/group/:groupId` | JWT | Leader of the group | 그룹 리더를 위한 답변. 연결된 양식마다 한 항목, 등록 양식이 있는 그룹 행사마다 한 항목을 반환하며, 각각 `form`, `event`(`id`, `title`, `start`. 행사 항목에만 있음), `questions`, `submissions`(`answers`와 `personName`을 포함. 익명이면 `null`)를 가짐 |
| GET | `/:id` | JWT | Forms.Admin, Forms.Edit, or view access | ID로 제출 가져오기. `?include=form,questions,answers`를 추가할 수 있음. 양식에 연결된 그룹의 리더와 행사 등록이 속한 그룹의 리더도 읽을 수 있음 |
| GET | `/formId/:formId` | JWT | Form access (view) | 양식의 모든 제출 가져오기(양식, 질문, 답변, 그리고 `personName`: 제출이 관련된 사람 또는 제출한 사람, 알 수 없으면 null 포함). 양식에 연결된 그룹의 리더는 보기 권한이 있음 |
| POST | `/` | JWT | — | 양식 답변 제출(제한된 양식과 제한되지 않은 양식을 처리하고 이메일 알림을 보냄). 양식에 `autoCreatePerson`이 있으면 이메일로 손님 교인을 찾거나 만들고 제출을 그 교인에게 연결함. 양식에 `groupId`도 있으면 그 교인을 그룹에 추가함. `followUpSubject`나 `followUpBody`가 설정되어 있으면 제출자에게 템플릿 후속 이메일을 보냄. 호출자가 양식을 관리할 수 없으면 `submittedBy`는 항상 로그인한 교인의 교인 기록으로 설정됨(익명 제출이면 비워 둠) |
| POST | `/:id/person` | JWT | Form access | 제출을 교인에 연결하거나 연결을 해제. 본문: `{ personId }`. 교인 ID가 있으면(그 교인이 교회에 없으면 400) 제출의 `contentType`은 `person`, `contentId`는 그 교인의 ID가 됨. `null`이면 제출은 `contentType`이 `form`으로 돌아가고 `contentId`는 양식 ID가 되며, `submittedBy`는 지워짐. 어느 경우든 호출자는 `revisedBy`로 기록됨. 업데이트된 제출을 반환하며, 제출이 없으면 404 |
| DELETE | `/:id` | JWT | Forms.Admin or Forms.Edit | 제출과 그 답변 삭제 |

## 질문 {#questions}

기본 경로: `/membership/questions`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | Form access | 양식의 질문 목록. `?formId=`가 필요 |
| GET | `/:id` | JWT | Form access | ID로 질문 가져오기 |
| GET | `/unrestricted?formId=` | JWT | — | 제한되지 않은 양식의 질문 가져오기 |
| GET | `/sort/:id/up` | JWT | — | 질문을 정렬 순서에서 위로 이동 |
| GET | `/sort/:id/down` | JWT | — | 질문을 정렬 순서에서 아래로 이동 |
| POST | `/` | JWT | Form access | 질문 생성 또는 업데이트(정렬 순서 자동 배정) |
| DELETE | `/:id?formId=` | JWT | Form access | 질문 삭제 |

질문의 선택 사항인 `showIf`(`{ questionId, value }` 또는 `null`)는 질문을 조건부로 만듭니다. 양식은 `questionId` 질문에 답했을 때만 해당 질문을 표시하며, `value`가 설정되어 있으면 그 값으로 답했을 때만 표시합니다(Checkbox 트리거의 경우에는 `value`가 체크된 선택지 중 하나일 때). `@churchapps/apphelper`의 양식 렌더러(`QuestionVisibility`)는 조건이 충족되지 않은 질문을 숨기고, 필수 답변 및 결제 검사에서 제외하며, 제출 내용에서 해당 답변을 제거합니다. 삭제된 질문을 가리키는 조건은 무시됩니다.

## 답변 {#answers}

기본 경로: `/membership/answers`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | Forms.Admin or Forms.Edit | 답변 목록. `?formSubmissionId=`로 필터링 |
| POST | `/` | JWT | Forms.Admin or Forms.Edit | 답변 생성 또는 업데이트 |

## 교인별 권한 {#member-permissions}

기본 경로: `/membership/memberpermissions`

교인별로 특정 양식에 대한 접근을 제어합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:id` | JWT | Form access | ID로 교인 권한 가져오기 |
| GET | `/member/:id` | JWT | Form access | 교인의 모든 양식 권한 가져오기 |
| GET | `/form/:id` | JWT | Form access | 양식의 모든 교인 권한 가져오기 |
| GET | `/form/:id/my` | JWT | Form access | 양식에 대한 현재 사용자의 권한 가져오기 |
| POST | `/` | JWT | Form access | 교인 권한 생성 또는 업데이트 |
| DELETE | `/:id?formId=` | JWT | Form access | 교인 권한 삭제 |
| DELETE | `/member/:id?formId=` | JWT | Form access | 양식에 대한 교인의 모든 권한 삭제 |

## 설정 {#settings}

기본 경로: `/membership/settings`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | Settings.Edit | 교회의 모든 설정 가져오기 |
| GET | `/public/:churchId` | Public | — | 교회의 공개 설정 가져오기 |
| GET | `/public/:churchId/app-theme` | Public | — | 교회의 앱 테마: 공개 `appTheme` 설정 값을 JSON으로 파싱한 것. 설정이 없거나, 공개가 아니거나, 올바른 JSON이 아니면 `{}`를 반환 |
| GET | `/public/:churchId/checkin-theme` | Public | — | 교회의 체크인 테마: 공개 `checkinTheme` 설정 값을 JSON으로 파싱한 것. 설정이 없거나, 공개가 아니거나, 올바른 JSON이 아니면 `{}`를 반환 |
| POST | `/` | JWT | Settings.Edit | 설정 저장(base64 이미지 업로드 지원) |
| DELETE | `/:id` | JWT | Settings.Edit | ID로 설정 삭제 |

## 도메인 {#domains}

기본 경로: `/membership/domains`

`authorize`, `hostmap`, `caddy`, `caddy/init` 라우트는 클라이언트 앱이 아니라 사용자 지정 도메인 프록시와 이를 운영하는 사람들을 위한 것입니다. 프록시가 이들을 어떻게 사용하는지는 [Caddy 사용자 지정 도메인 프록시](../../deployment/caddy-proxy.md)를 참고하세요.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | — | 모든 도메인 목록 |
| GET | `/:id` | JWT | — | ID로 도메인 가져오기 |
| GET | `/lookup/:domainName` | JWT | Own church's domain, or Server.Admin | 이름으로 도메인 찾기. 등록되지 않은 도메인이면 `{}`를 반환하며, 다른 교회에 속한 도메인이어도 호출자가 Server.Admin이 아니면 `{}`를 반환 |
| GET | `/public/lookup/:domainName` | Public | — | 이름으로 공개 도메인 찾기 |
| GET | `/public/owner/:domainName?churchId=` | Public | — | 도메인이 교회에 속하는지 예/아니요로 확인. 도메인이 `churchId`에 등록되어 있으면 `{ owned: true }`, 아니면 `{ owned: false }`를 반환. 소유 교회는 절대 반환하지 않음 |
| GET | `/health/check` | Internal or JWT | Server.Admin (JWT callers) | 확인되지 않은 도메인에 대해 상태 점검 실행. 서버의 내부 API 키와 일치하는 `x-internal-key` 헤더가 필요하거나, Server.Admin이 있는 JWT가 필요(그 밖에는 401) |
| GET | `/authorize?domain=` | Public | — | Caddy 프록시가 호스트 이름이 등록된 사용자 지정 도메인인지 묻기 위해 호출. 호스트(또는 `www.` 호스트라면 그 기본 도메인)가 도메인 테이블에 있으면 200 `{ authorized: true }`를 반환하고, 그 밖에는 404를 반환. Caddy는 상태 코드만 읽음 |
| GET | `/hostmap` | Internal or JWT | Server.Admin (JWT callers) | JWT가 없는 프록시의 동기화 작업이 호출함. `text/plain`을 반환하며, 등록된 도메인마다 한 줄씩 정렬되고 중복이 제거된 형태로 도메인과 그 도메인이 제공되는 호스트를 담음. 서버의 내부 API 키와 일치하는 `x-internal-key` 헤더가 필요하거나, Server.Admin이 있는 JWT가 필요 |
| GET | `/caddy` | Internal or JWT | Server.Admin (JWT callers) | 운영자용. 등록된 도메인으로 프록시의 라우트 목록을 다시 만들고, 서버에 Caddy 관리 API가 설정되어 있으면 그 API로 보내며, 생성된 설정을 JSON으로 반환. 일치하는 `x-internal-key` 헤더나 Server.Admin이 있는 JWT가 필요(그 밖에는 401) |
| GET | `/caddy/init` | Internal or JWT | Server.Admin (JWT callers) | 운영자용. Caddy의 기본 설정(인증서 저장소, TLS 정책, HTTPS 프록시 서버, HTTP 리디렉션 서버)을 관리 API로 기록하고 `{ success, results }`를 반환. 실패하면 `error`와 `step`이 추가됨. 서버에 Caddy 관리 API가 설정되지 않았으면 아무 작업도 하지 않음. `/caddy`와 같은 보호 규칙 적용 |
| POST | `/` | JWT | Settings.Edit | 도메인 생성 또는 업데이트(Caddy 업데이트 발동) |
| DELETE | `/:id` | JWT | Settings.Edit | 도메인 삭제 |

## 사이트 {#sites}

기본 경로: `/membership/sites`

교회의 추가 웹사이트이며, 각각 고유한 서브도메인을 가집니다. 도메인은 `siteId`를 통해 사이트를 가리킵니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | — | 교회의 사이트를 이름순으로 나열 |
| POST | `/` | JWT | Settings.Edit | 사이트 생성 또는 업데이트(일괄). 각 항목에는 `name`과 소문자 문자와 숫자로만 이루어진 `subDomain`이 필요함(먼저 소문자로 바꾸고 앞뒤 공백을 제거함). 교회와 사이트의 서브도메인은 하나의 이름 공간을 공유하므로, 이미 교회나 다른 사이트가 쓰는 서브도메인은 거부됨. 항목 중 하나라도 실패하면 아무것도 저장하지 않으며, 응답은 `errors` 배열과 함께 400 |
| DELETE | `/:id` | JWT | Settings.Edit | 사이트를 그 사이트에 속한 웹사이트 콘텐츠(페이지, 블록, 링크, 전역 스타일)와 함께 삭제하고, 그 사이트를 가리키던 도메인의 `siteId`를 지움 |

## 사용자-교회 {#user-church}

기본 경로: `/membership/userchurch`

사용자와 교회의 연결을 관리합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/userid/:userId` | JWT | — | 사용자 ID로 사용자-교회 기록 가져오기 |
| GET | `/personid/:personId` | JWT | — | 교인과 연결된 사용자의 이메일 가져오기 |
| GET | `/logins` | JWT | People.View | 교회 내 사람에게 연결된 모든 로그인을 가장 오래된 계정부터: `[{ personId, email, registrationDate }]` |
| GET | `/user/:userId` | JWT | Server.Admin | 사용자의 모든 교회 불러오기 |
| POST | `/` | JWT | — | 사용자-교회 연결 생성 |
| PATCH | `/:userId` | JWT | — | 마지막 접근 시각을 업데이트하고 접근을 기록 |
| DELETE | `/record/:userId/:churchId/:personId` | JWT | — | 사용자-교회 기록 삭제 |

## 공개 설정 선호도 {#visibility-preferences}

기본 경로: `/membership/visibilityPreferences`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/my` | JWT | — | 현재 사용자의 공개 설정 선호도 가져오기 |
| POST | `/` | JWT | — | 공개 설정 선호도 저장(주소, 전화, 이메일 공개 여부) |

## 쿼리 {#query}

기본 경로: `/membership/query`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| POST | `/members` | JWT | — | AI를 사용한 자연어 교인 검색. 본문: `{ text, subDomain, siteUrl }` |

## 팔레트 {#palette}

기본 경로: `/membership/palette`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | — | B1Admin 명령 팔레트 뒤의 검색 색인: `{ items }`. 각 항목은 `{ n, a, t, u }`(이름, 선택 사항인 별칭, 유형, 대상 경로)임. `t`는 `do`(동작), `jump`(페이지), `person`, `group`, `plan`, `fund` 중 하나. 호출자가 열 수 있는 것만 포함되며, 교인은 People.View가, 계획은 Plans.Edit나 사역 그룹 구성원 자격이, 기금은 Donations.ViewSummary가 필요. 동작과 페이지 항목은 호출자의 다른 권한을 따름. 그룹은 항상 포함됨 |

## 클라이언트 오류 {#client-errors}

기본 경로: `/membership/clientErrors`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| POST | `/` | JWT | — | 클라이언트 측 오류 기록 |

## 웹훅 {#webhooks}

기본 경로: `/membership/webhooks`

교회의 발신 웹훅 구독을 관리하고 전송 내역을 확인합니다. 이벤트 목록, 페이로드 형식, 서명, 커넥터 유형, 재시도 규칙은 [웹훅](../webhooks.md)을 참고하세요.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | Settings.Edit | 교회의 웹훅을 최신순으로 나열. 서명용 `secret`은 제외됨 |
| GET | `/events` | JWT | Settings.Edit | 유효한 이벤트 이름을 `{ groups, all }` 형태로 반환. `groups`는 각 엔티티와 그 이벤트를 매핑하고, `all`은 평평한 목록 |
| GET | `/:id` | JWT | Settings.Edit | 웹훅 하나를 `secret` 없이 반환. 없으면 404 |
| GET | `/:id/deliveries` | JWT | Settings.Edit | 웹훅의 최근 전송 50건을 최신순으로 반환 |
| GET | `/deliveries/:deliveryId` | JWT | Settings.Edit | 전송 하나를, 보낸 페이로드와 받은 응답과 함께 반환. 없으면 404 |
| POST | `/` | JWT | Settings.Edit | 웹훅 하나를 생성(`id` 없음) 또는 업데이트(`id` 있음). 본문은 배열이 아니라 단일 객체: `{ name, url, events, active, connectorType, connectorConfig }`. `events`에는 유효한 이벤트 이름이 하나 이상 있어야 하며, `url`은 공개 `https` 주소여야 함(그 밖에는 400). `connectorType`은 `standard`(기본값), `slack`, `discord`, `mailchimp` 중 하나. 서명용 `secret`은 웹훅을 만들 때만 응답에 포함되며, `mailchimp` 웹훅에는 포함되지 않음. 없는 웹훅을 업데이트하려 하면 404 |
| POST | `/:id/test` | JWT | Settings.Edit | 지금 샘플 이벤트를 보내고 `responseStatus`, `responseBody`가 포함된 전송 결과를 반환. 본문: `{ event }`(선택 사항. 웹훅의 이벤트 중 하나가 아니면 구독된 첫 번째 이벤트를 사용). `mailchimp` 웹훅은 대신 저장된 자격 증명을 확인함. 없으면 404 |
| POST | `/:id/regenerate-secret` | JWT | Settings.Edit | 서명 secret을 교체하고 `{ id, secret }`을 반환. 새 값이 반환되는 것은 이때뿐임. 없으면 404 |
| POST | `/deliveries/:deliveryId/redeliver` | JWT | Settings.Edit | 이전 전송과 같은 이벤트와 페이로드로 새 전송을 대기열에 넣고 그 전송을 반환. 없으면 404 |
| DELETE | `/:id` | JWT | Settings.Edit | 웹훅 삭제 |

## 감사 로그 {#audit-logs}

기본 경로: `/membership/auditlogs`

감사 로그에는 누가 무엇을 바꿨는지 기록됩니다. 각 항목에는 `userId`, `category`, `action`, `entityType`, `entityId`, `details`(JSON 문자열), `ipAddress`, `module`, `batchId`, `created`가 있습니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/?category=&module=&userId=&entityType=&entityId=&startDate=&endDate=&limit=&offset=` | JWT | Settings.Edit | 교회의 감사 로그를 최신순으로 검색. 모든 필터는 선택 사항. `{ logs, count, limit, offset }`를 반환하며, `count`는 일치하는 항목의 전체 수. `limit`의 기본값은 100이고 최대 1,000 |
| GET | `/person/:personId?limit=&offset=` | JWT | Settings.Edit | ID 하나에 대한 항목을 최신순으로 반환: `entityType`이 `person`이고 `entityId`가 그 ID인 항목과, `userId`가 그 ID인 항목. `limit`의 기본값은 100이고 최대 1,000 |

## 배치 {#batches}

기본 경로: `/membership/batches`

배치는 여러 변경 사항을 묶어 함께 검토하고 실행 취소할 수 있게 합니다. `POST /`로 배치를 열고, 저장이나 삭제마다 `X-Batch-Id` 헤더에 그 ID를 보낸 뒤, 배치를 완료합니다. 헤더가 있는 동안 API는 요청이 건드리는 모든 레코드의 변경 전후 이미지를 기록합니다. 실행 취소할 수 있는 라우트만 이 헤더를 받으며(그 밖에는 400 `Route is not batch-capable`), 알 수 없거나, 닫혔거나, 다른 교회의 배치이면 403을 반환합니다. 교인과 그룹 구성원의 일괄 라우트는 자체 배치를 열고 완료하며, 그 `batchId`를 반환합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | Settings.Edit | 교회의 배치를 최신순으로 나열(최대 500개) |
| GET | `/:id/results` | JWT | Batch owner or Settings.Edit | `{ batch, rows }`: 배치와, 그 아래 기록된 감사 로그 항목을 오래된 순서로 반환. 없으면 404 |
| POST | `/` | JWT | — | 호출자가 소유한 배치를 엽니다. 본문: `{ label, source }`(둘 다 선택 사항). `id`와 `status`가 `open`인 배치를 반환 |
| POST | `/:id/complete` | JWT | Batch owner or Settings.Edit | 열린 배치를 닫고 기록된 항목 수를 저장. 배치가 열려 있지 않으면 400, 없으면 404 |
| POST | `/:id/undo` | JWT | Batch owner or Settings.Edit | 완료된 배치를 되돌림. 각 레코드는 배치 이전 상태로 돌아가며, 그 이후 다시 바뀐 레코드는 건너뜀. `{ restored, skippedConflicts, failed, status }`를 반환하며, `status`는 `undone` 또는 `partial`. 배치가 완료되지 않았거나 30일보다 전에 만들어졌으면 400, 없으면 404 |

## GDPR {#gdpr}

기본 경로: `/membership/gdpr`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/people/:personId/export` | JWT | Domain.Admin | 한 사람에 대해 모든 모듈에 걸쳐 저장된 정보를 하나의 JSON 객체로 반환: 사람과 가구, 그룹과 가입 요청, 공개 설정, 사용자 지정 필드 값, 양식 권한과 제출(답변 포함), 헌금과 결제 기록, 방문, 기기, 알림, 메모, 봉사 배정, 불가능한 날짜와 작업, 등록, 행사 RSVP와 예약, 문서. 비공개 메시지는 제외됨. 기밀 메모는 호출자에게 People.ViewConfidentialNotes도 있을 때만 포함되며, `confidentialNotesIncluded`가 포함 여부를 알려 줌 |
| DELETE | `/people/:personId/anonymize` | JWT | Domain.Admin | 한 사람의 개인 정보를 지움. 사람 기록은 남지만 이름이 바뀌고(이름 `Anonymized`, 성 `User`), 연락처와 개인 필드를 잃으며, 삭제 표시되고 수신 거부 상태가 됨. 그룹 구성원 자격, 결제 수단과 구독, 기기, 알림, 비공개 메시지, 봉사 배정, 불가능한 날짜, 등록, 문서, 사진은 삭제됨. 헌금과 방문은 사람 정보 없이 남고, 사람이 올린 메시지의 내용은 지워짐. 사람의 로그인은 이 교회에서 제거되며, 다른 교회가 쓰지 않으면 삭제됨. 사람이 교회의 유일한 Domain Admin이면 400을 반환. `person.destroyed`를 보냄. 되돌릴 수 없음 |

## 서버 상태 {#server-health}

기본 경로: `/membership/serverHealth`

서버를 운영하는 사람을 위한 진단 정보이며, 서버 관리자 페이지에서 사용합니다. 모든 라우트에는 Server.Admin 권한이 필요하며, 이 권한은 교회 역할이나 API 키 범위로는 부여되지 않습니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | Server.Admin | 구성 체크리스트: `{ environment, groups }`. 각 그룹은 `{ key, label, configured, detail }` 형태의 항목을 나열함. 각 설정이 있는지(비밀 값, 메일, 저장소, 제3자 키, 모듈 URL, 데이터베이스 연결)를 알려 주며, 비밀 값은 절대 반환하지 않음. `detail`에는 환경, 메일 시스템, 파일 저장소 같은 비밀이 아닌 이름만 담김 |
| GET | `/jobs` | JWT | Server.Admin | 예약 작업 상태: `{ latest, recentFailures }`. 각 작업의 가장 최근 실행과, 가장 최근 실패한 실행 25건을 반환 |
| GET | `/today` | JWT | Server.Admin | 지금 사람의 확인이 필요한 문제: `{ jobs: { problems, recorded, githubUnknown } }`. `problems`는 중단되었거나 계속 실패하는 예약 작업을 `{ job, runsOn, lastSuccess? }`로 나열합니다(`runsOn`은 `AWS` 또는 `GitHub`). `recorded`는 아직 실행된 작업이 없으면 `false`이며, `githubUnknown`은 GitHub에 물어볼 수 없었을 때 `true`입니다 |
| GET | `/migrations` | JWT | Server.Admin | 기존 클라이언트를 위해 유지됩니다. `{ environment, storage: "sqlite", modules: [] }`를 반환합니다. Api가 자체 데이터베이스 파일을 업그레이드하므로 나열하거나 실행할 것이 없습니다 |

## 관련 문서

- [인증 및 권한](./authentication.md) — 로그인 흐름, JWT, OAuth, 권한 모델
- [출석 엔드포인트](./attendance.md) — 예배 및 방문 기록
- [모듈 구조](../module-structure.md) — 코드 구성 패턴
