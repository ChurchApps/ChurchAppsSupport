---
title: "Doing 엔드포인트"
description: "예배 계획, 봉사 배정, 할 일, 워크플로, 사이니지 화면을 다루는 Doing API 엔드포인트 참조입니다. 경로, 인증, 권한을 설명합니다."
---

# Doing 엔드포인트

<div class="article-intro">

Doing 모듈은 예배 계획, 봉사자 일정, 할 일, 워크플로, 사이니지 화면을 관리합니다. 시간과 자리가 있는 예배 계획을 만들고, 봉사자를 배정하고, 불가능한 날짜와 일정 선호도를 관리하고, 예배 순서 항목을 구성하고, 외부 콘텐츠 제공자에 연결하는 도구를 제공합니다. 워크플로는 카드를 순서가 있는 단계로 옮기며, 트리거, 조건, 단계 동작으로 후속 조치를 자동화합니다. 화면 엔드포인트는 재생목록, 계획 유형, 제공자 폴더를 사이니지 화면 그룹에 편성합니다.

</div>

**기본 경로:** `/doing`

권한 열에서 **Ministry edit**은 호출자가 Plans.Edit을 가지고 있거나, 사역(계획 또는 계획 유형이 속한 그룹이며 `ministry` 태그가 붙은 그룹)의 리더인 경우를 뜻하며, **Plan edit**은 계획을 소유한 사역에 대해 같은 확인을 한다는 뜻입니다. 나열된 확인을 통과하지 못한 호출자는 401을 받습니다.

## 계획 {#plans}

기본 경로: `/doing/plans`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | — | 교회의 모든 계획 목록 |
| GET | `/:id` | JWT | — | ID로 계획 가져오기 |
| GET | `/ids?ids=` | JWT | — | 쉼표로 구분된 ID로 여러 계획 가져오기 |
| GET | `/types/:planTypeId` | JWT | — | 계획 유형별 계획 가져오기 |
| GET | `/overview?startDate=&endDate=&ministryId=&planTypeId=` | JWT | — | 범위 안에 `serviceDate`가 있는 계획의 봉사 개요. 사역이나 계획 유형으로 선택적으로 제한할 수 있음. 자리와 배정된 봉사자마다 한 행: `{ serviceDate, ministryId, planId, planName, positionId, categoryName, positionName, groupId, needed, assignmentId, personId, status }`를 카테고리, 자리, 날짜 순으로 정렬. 수락됨과 미확인 배정만 포함되며, 배정이 없는 자리도 배정 필드가 빈 행 하나를 반환. `startDate`와 `endDate`는 필수 |
| GET | `/textRange?startDate=&endDate=&ministryId=&planTypeId=` | JWT | Texting.Send + Ministry edit | 봉사 개요의 **Text Volunteers** 발송을 미리 보기: 범위에서 배정된 봉사자에 대한 `{ totalMembers, eligibleCount, optedOutCount, noPhoneCount, capped }`(사람마다 한 번, 수신 거부한 사람과 번호가 없는 사람은 건너뛰며, 공유 번호는 중복을 제거하고, 200명으로 제한) |
| GET | `/presenter` | JWT | — | 향후 7일 동안의 계획 가져오기(프레젠터 보기) |
| GET | `/confirmationWorkflows?ministryId=` | JWT | Ministry edit | 계획이 선택할 수 있는 활성 봉사 배정 확인 워크플로(`workflowType = "assignmentConfirmation"`): `[{ id, name }]` |
| GET | `/public/current/:planTypeId` | Public | — | 계획 유형의 현재 계획 가져오기 |
| GET | `/public/signup/:churchId` | Public | — | 셀프 가입이 열린 계획을 가까운 순서로 나열. 각 계획에는 셀프 가입 자리(`categoryName`, 그다음 `name`으로 정렬, 수락됨과 미확인 배정의 `filledCount` 포함)와 시간이 포함됨. 봉사자 이름은 없음. 교회 설정 `volunteerSignupNextOnly`가 `"true"`이면 계획 유형마다 첫 번째 계획만 반환. 각 `plan`에는 계산된 `signupDeadline`(ISO 시각 또는 `null`)이 포함되며, 이는 계획의 가장 이른 `service` 유형 시간보다 `signupDeadlineHours`만큼 앞선 시각(서비스 시간이 없으면 시간이 있는 항목 중 아무거나, 계획에 시간이 전혀 없으면 `serviceDate`의 교회 시간대로 9:00) |
| GET | `/signup/:planId/volunteers` | JWT | — | 계획의 셀프 가입 자리별 `[{ positionId, names }]`(수락됨과 미확인 배정자의 표시 이름). 계획의 `showVolunteerNames`가 켜져 있지 않으면 `[]` 반환 |
| POST | `/` | JWT | Ministry edit | 계획 생성 또는 업데이트(단일 객체 또는 배열 허용). `confirmationWorkflowId`를 설정하면 계획이 봉사 확인 워크플로에 참여하고, `null`이면 이후 요청부터 참여하지 않음. `signupDeadlineHours: null`을 보내면 마감일을 지움. 필드를 생략하면 저장된 값 유지 |
| POST | `/copy/:id` | JWT | Ministry edit | 자리, 시간, 배정, 예배 순서 항목을 포함해 계획 복사. 본문에는 `ministryId`, `serviceDate`, `copyMode`("none", "positions", "all"), `copyServiceOrder`(불리언)가 포함됨. `targetPlanId`가 없으면 새 계획을 만들며, 본문에서 값을 주지 않는 한 `notes`, `signupDeadlineHours`, `showVolunteerNames`, `autoReplaceOnDecline`은 원본 계획에서 이어짐. `targetPlanId`가 있으면 복사 내용이 그 기존 계획을 채움(호출자는 그 계획을 편집할 수 있어야 함). B1Admin의 **Repeat weekly** 옵션은 주마다 이 엔드포인트를 한 번씩 호출하며, 매번 바로 전 주에 만든 계획에서 복사함 |
| POST | `/notifyRange` | JWT | Ministry edit | 날짜 범위에 배정된 모든 봉사자에게 봉사 일정 알림 하나를 보냄. 배정 내용(계획, 날짜, 자리)을 요약한 이메일. 본문: `{ startDate, endDate, ministryId, planTypeId? }`. 앞의 세 값은 필수(없으면 400). 수락됨과 미확인 배정을 포함하며, 사람마다 메시지 하나, 최대 200명. `{ sent, failed, capped }`를 반환 |
| POST | `/textRange` | JWT | Texting.Send + Ministry edit | 날짜 범위에 배정된 모든 봉사자에게 교회의 문자 제공자를 통해 문자 보내기. 본문: `{ startDate, endDate, ministryId, planTypeId?, message }`(메시지는 1,600자 이하이며, 병합 필드는 수신자마다 해석됨). 미리 보기 수치와 함께 `recipientCount`, `successCount`, `failCount`를 반환하며, 발송이 중간에 멈추면 `error`(`no_provider` 또는 `insufficient_credits`)를 반환 |
| POST | `/:id/issueRequests` | JWT | Plan edit | 계획의 새 미확인 배정 중 아직 알림을 받지 않은 것을 확인 워크플로로 발급. 각 배정을 알림 완료로 표시하고 배정마다 워크플로 카드 하나를 시작함. 빈 본문. `{ issued }`를 반환. 계획이 게시되지 않았거나(`prepared`가 아님), 활성 `confirmationWorkflowId`가 없거나, 단계가 하나도 없거나, 응답 마감이 지났으면 실패 |
| POST | `/:id/sendRequests` | JWT | Plan edit | 게시된 계획에서 아직 요청받지 않은 모든 사람에게 알림을 보냄. 한 사람당 한 건의 알림이며 그 사람의 모든 자리를 나열. 본문은 무시되며, 거절한 사람은 건너뜀. `{ sent, failed, unsaved }`를 반환. 계획이 잠정 배정(penciled in)이거나 확인 워크플로를 사용하면 `400`(`/:id/issueRequests`를 사용); 해당 계획이 없으면 `404` |
| POST | `/autofill/:id` | JWT | Plan edit | 계획의 봉사자 배정을 자동으로 채움. 본문: `{ teams: [{ positionId, personIds }] }` |
| POST | `/autofill/:id/undo` | JWT | Plan edit | 계획의 가장 최근 자동 채우기를 되돌림: 그 실행이 만든 배정 중 아직 미확인 상태인 것을 삭제하고 계획의 `lastAutofillRunId`를 지움. `{ removed }`를 반환(되돌릴 실행이 없으면 0) |
| DELETE | `/:id` | JWT | Plan edit | 계획과 관련된 모든 시간, 배정, 자리, 계획 항목 삭제 |

### 예시: 계획 복사하기

```
POST /doing/plans/copy/abc-123
Authorization: Bearer <token>

{
  "serviceDate": "2026-03-01T10:00:00.000Z",
  "copyMode": "all",
  "copyServiceOrder": true
}
```

```json
{
  "id": "def-456",
  "churchId": "church-1",
  "serviceDate": "2026-03-01T10:00:00.000Z"
}
```

## 계획 유형 {#plan-types}

기본 경로: `/doing/planTypes`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | — | 모든 계획 유형 목록 |
| GET | `/:id` | JWT | — | ID로 계획 유형 가져오기 |
| GET | `/ids?ids=` | JWT | — | 쉼표로 구분된 ID로 여러 계획 유형 가져오기 |
| GET | `/ministryId/:ministryId` | JWT | — | 사역의 계획 유형 가져오기 |
| POST | `/` | JWT | Ministry edit | 계획 유형 생성 또는 업데이트. 계획 유형을 다른 사역으로 옮기려면 두 사역 모두에서 Ministry edit 권한이 필요합니다 |
| POST | `/:id/lessonTrim` | JWT | Ministry edit | 계획 유형의 수업 다듬기(lesson trim)를 저장. 사용자가 맞춤 설정한 계획 하나가 예배 순서에 남긴 수업 부분을, 이 계획 유형에 편성된 수업에 다시 적용함. 본문: `{ fromPlanId, applyUpcoming?, preview? }`. `fromPlanId`는 이 계획 유형의 수업 연결 계획이어야 하며, 그 예배 순서에 아직 수업 항목이 남아 있어야 함(그 밖에는 400). `preview: true`이면 아무것도 저장하지 않고 `{ keep, upcoming: [{ planId, name, serviceDate }] }`를 반환하며, 이는 다듬기를 적용할 예정 수업 목록. 그 밖에는 `{ keep, applied }`를 반환. `applyUpcoming: true`이면 예정된 수업을 다시 다듬어 그 예배 순서를 교체하고, 이를 `applied`에 `{ planId, name, serviceDate, warning }`로 나열 |
| DELETE | `/:id/lessonTrim` | JWT | Ministry edit | 계획 유형에 저장된 수업 다듬기를 지움 |
| DELETE | `/:id` | JWT | Ministry edit | 계획 유형 삭제 |

## 계획 템플릿 {#plan-templates}

기본 경로: `/doing/plantemplates`

사역별로 저장되는 계획의 재사용 가능한 스냅숏입니다. `data`는 `{ notes, items, positions }`을 담은 JSON 문자열입니다. 계획의 메모, 예배 순서 항목, 자리입니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/ministry/:ministryId` | JWT | Ministry edit | 사역의 계획 템플릿을 이름순으로 나열 |
| GET | `/:id` | JWT | Ministry edit | ID로 계획 템플릿 가져오기(없으면 404) |
| POST | `/` | JWT | Ministry edit | 계획 템플릿 생성 또는 업데이트(일괄). 필드: `ministryId`, `name`, `data` |
| POST | `/fromPlan/:planId` | JWT | Plan edit | 계획을 템플릿으로 저장: 계획의 메모, 예배 순서 항목, 자리를 `data`에 담음. 템플릿을 만들려면 `{ name, ministryId }`, 기존 템플릿의 스냅숏을 새로 고치려면 `{ id }`를 보냄(이름과 사역은 따로 주지 않으면 유지되며, 호출자는 그 템플릿에 대해 Ministry edit가 필요. 없으면 404) |
| POST | `/apply/:id` | JWT | Plan edit on each target plan | 템플릿을 계획에 적용. 본문: `{ planIds, serviceOrder?, positions? }`. 템플릿에 메모가 있으면 각 계획의 메모를 대체함. `serviceOrder`(기본값 true)는 계획의 예배 순서 항목을 대체하고, `positions`(기본값 false)는 자리를 대체하며 기존 배정을 삭제함. 적용된 계획 수인 `{ applied }`를 반환. 템플릿이 없으면 404 |
| DELETE | `/:id` | JWT | Ministry edit | 계획 템플릿 삭제(없으면 404) |

## 계획 항목 {#plan-items}

기본 경로: `/doing/planItems`

부모-자식 트리 구조로 정리된 예배 순서 항목(머리글, 섹션, 찬양 등)을 관리합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:id` | JWT | — | ID로 계획 항목 가져오기 |
| GET | `/ids?ids=` | JWT | — | 쉼표로 구분된 ID로 여러 계획 항목 가져오기 |
| GET | `/songs?startDate=&endDate=` | JWT | Plans.Edit or Content.Edit | 범위 안에 `serviceDate`가 있는 계획의 찬양 항목(`itemType`이 `song` 또는 `arrangementKey`이고 `relatedId`가 있음), 오래된 순서로 나열: `{ id, planId, itemType, relatedId, label, serviceDate, planName }`. 두 날짜는 `YYYY-MM-DD` 형식의 필수 값(400) |
| GET | `/plan/:planId` | JWT | — | 계획의 모든 계획 항목 가져오기(트리 구조로 반환) |
| GET | `/presenter/:churchId/:planId` | Public | — | 프레젠터 보기용 계획 항목 가져오기(트리 구조로 반환) |
| POST | `/` | JWT | Plan edit | 계획 항목 생성 또는 업데이트 |
| POST | `/sort` | JWT | Plan edit | 계획 항목의 정렬 순서 업데이트(형제 항목을 다시 정렬) |
| DELETE | `/:id` | JWT | Plan edit | 계획 항목 삭제 |

## 계획 항목 시간 {#plan-item-times}

기본 경로: `/doing/planItemTimes`

예배 순서 항목마다 예배 시간별로 저장되는 기록입니다. 각 기록은 계획 항목(`planItemId`)을 계획의 시간 하나(`timeId`)에 연결하며, `excluded` 플래그(그 예배 시간에서 항목을 제외)와 선택 사항인 `positionId`를 가집니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/plan/:planId` | JWT | — | 계획의 모든 항목에 대한 기록 가져오기 |
| GET | `/planItem/:planItemId` | JWT | — | 계획 항목 하나의 기록 가져오기 |
| POST | `/` | JWT | Plan edit | 계획 항목 시간 생성 또는 업데이트(일괄). 필드: `planItemId`, `timeId`, `excluded`, `positionId`. `planItemId`가 없으면 401 반환 |
| DELETE | `/:id` | JWT | Plan edit | 계획 항목 시간 삭제 |

## 계획 피드 {#plan-feed}

기본 경로: `/doing/planFeed`

프레젠터를 위한 계획 항목 피드를 제공합니다. 계획 항목이 없으면 계획의 `contentId`를 사용해 Lessons.church 장소 피드에서 자동으로 채웁니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/presenter/:churchId/:planId` | Public | — | 프레젠터용 계획 피드 가져오기(비어 있으면 장소 피드에서 자동으로 채움) |
| GET | `/signage/:planTypeId` | Public | — | 계획 유형의 현재 계획(어제 이후 날짜 중 가장 이른 계획)을 위한 사이니지 피드: `{ messages: [{ name, files: [{ name, url, seconds, loopVideo, mediaType }] }], planName, lessonName, venueName }`. 메시지는 계획의 예배 순서 항목에서 가져오며, 계획에 항목이 없으면 연결된 Lessons.church 장소 피드에서 가져옴. 계획 유형에 현재 계획이 없으면 `{ messages: [] }`를 반환 |

## 자리 {#positions}

기본 경로: `/doing/positions`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:id` | JWT | — | ID로 자리 가져오기 |
| GET | `/ids?ids=` | JWT | — | 쉼표로 구분된 ID로 여러 자리 가져오기 |
| GET | `/plan/ids?planIds=` | JWT | — | 쉼표로 구분된 계획 ID로 여러 계획의 자리 가져오기 |
| GET | `/plan/:planId` | JWT | — | 계획의 모든 자리 가져오기 |
| POST | `/` | JWT | Plan edit | 자리 생성 또는 업데이트 |
| DELETE | `/:id` | JWT | Plan edit | 자리 삭제 |

## 시간 {#times}

기본 경로: `/doing/times`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/all?startDate=&endDate=` | JWT | — | 교회의 시간 목록. `startDate`와 `endDate`(ISO 타임스탬프, 둘 다 또는 둘 다 없음)를 주면 해당 범위와 겹치는 시간만 나열. 둘 중 하나가 없거나 날짜가 아니면 `400` |
| GET | `/:id` | JWT | — | ID로 시간 가져오기 |
| GET | `/plans?planIds=` | JWT | — | 쉼표로 구분된 계획 ID로 여러 계획의 시간 가져오기 |
| GET | `/plan/:planId` | JWT | — | 계획의 모든 시간 가져오기 |
| POST | `/` | JWT | Plan edit | 시간 생성 또는 업데이트 |
| DELETE | `/:id` | JWT | Plan edit | 시간 삭제 |

## 자녀를 대신하기 {#acting-for-a-child}

가구의 세대주 또는 배우자는 본인 계정으로 로그인한 상태에서 가구 자녀들의 봉사 기록을 다룰 수 있습니다. 자녀는 자녀 역할을 가지며 18세 이상임이 확인되지 않은 사람입니다. 18세 미만인 것으로 확인된 세대주 또는 배우자는 해당하지 않습니다. 규칙은 `Api/src/shared/helpers/`의 `HouseholdRole`이며, `HouseholdAccess`를 통해 적용됩니다.

- **목록**: `GET /doing/assignments/my`, `/doing/blockoutDates/my`, `/doing/schedulingPreferences/my`, `/doing/tasks`(자녀에게 배정된 작업만), 또는 `/doing/tasks/cards/my`에 자녀의 id와 함께 `?personId=`를 추가하세요. 호출자가 그 사람을 대신할 수 없으면 `401`을 반환합니다.
- **변경**: 배정 수락 또는 거절, 불가능한 날짜와 일정 선호도 저장 또는 삭제(자녀의 `personId`를 보냄), 그리고 자녀에게 배정된 카드에 대한 `POST /doing/tasks/:id/complete`.

연결된 앱과 API 키는 소유자만을 위해 작동하므로, 자녀에 대해서는 거부됩니다.

## 배정 {#assignments}

기본 경로: `/doing/assignments`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/my` | JWT | — | 현재 사용자의 배정 가져오기 |
| GET | `/my/upcoming` | JWT | — | 어제 이후 날짜의 계획에 있는 현재 사용자의 배정을 최대 20개까지 가까운 순서로 반환(임시(penciled-in) 계획이나 `prepared` 계획은 건너뜀): `{ assignmentId, status, positionName, planId, planName, serviceDate }`. 교인 홈 페이지의 봉사 미리 보기를 뒷받침 |
| GET | `/my/calendar` | JWT | — | 현재 사용자의 개인 봉사 캘린더 피드 인증 정보 `{ churchId, personId, token }`. 세 값을 모두 `GET /public/calendar`의 쿼리 문자열로 전달하면 구독 링크를 만들 수 있음. 로그인에 연결된 교인이 없으면 400 |
| GET | `/monthCounts?date=` | JWT | — | `date`가 속한 달력 월(기본값은 이번 달)에 계획에 있는 각 교인의 거절되지 않은 배정 수: `[{ personId, count }]` |
| GET | `/picker/:positionId` | JWT | Plan edit | 자리에 봉사자를 고르기 위한 정보. 자리 그룹의 구성원을 대상으로 함: `{ lastServed: [{ personId, serviceDate }], sameDay: [{ personId, planId, planName, positionName }] }`. `lastServed`는 각 사람이 이 계획 날짜 이전에 마지막으로 봉사한 날짜이며, `sameDay`는 그날 그 사람이 맡은 다른 봉사. 자리에 그룹이 없거나 계획에 날짜가 없으면 둘 다 빈 값 |
| GET | `/public/calendar?churchId=&personId=&token=` | Public | — | 교인의 수락됨 배정 중 게시된 계획에서 60일 전부터의 것을 담은 iCalendar 피드(`text/calendar`, 최대 500개). 자리의 팀에 적용되는 예배 시간마다 이벤트 하나를 만들며, 그런 시간이 없으면 `service` 유형 시간마다 하나를 만듦. 쓸 만한 시간이 없는 계획은 종일 이벤트가 됨. `GET /my/calendar`의 `token`이 인증 정보이며, 교회와 교인이 일치해야 함(그 밖에는 401) |
| GET | `/public/respond?token=` | Public | — | 봉사 요청 이메일의 수락 및 거절 링크 뒤에 있는 HTML 확인 페이지. 확인 버튼을 보여 주며, 거절의 경우 선택 사항인 사유 입력란도 보여 줌. 양식이 전송되기 전까지는 아무것도 바뀌지 않음. 서명되고 만료되는 `token`이 인증 정보이며, 토큰이 잘못되었거나 만료되었거나, 요청이 그 뒤로 바뀌었으면(다른 교인, 자리, 계획, 날짜가 다르거나, 계획이 초안으로 돌아간 경우) 400, 배정이 더 이상 없으면 404 |
| GET | `/:id` | JWT | — | ID로 배정 가져오기 |
| GET | `/plan/ids?planIds=` | JWT | — | 쉼표로 구분된 계획 ID로 여러 계획의 배정 가져오기 |
| GET | `/plan/:planId` | JWT | — | 계획의 모든 배정 가져오기 |
| POST | `/` | JWT | Plan edit | 배정 생성 또는 업데이트(상태 기본값은 "Unconfirmed") |
| POST | `/accept/:id` | JWT | — | 배정 수락(배정된 교인 본인 또는 [부모](#acting-for-a-child)여야 함) |
| POST | `/decline/:id` | JWT | — | 배정 거절(배정된 교인 본인 또는 [부모](#acting-for-a-child)여야 함) |
| POST | `/my/calendar/reset` | JWT | — | 현재 사용자의 새 캘린더 토큰을 발급. 이전에 발급된 모든 링크는 동작을 멈춤. `{ churchId, personId, token }`을 반환 |
| POST | `/public/respond?token=` | Public | — | 토큰이 담고 있는 응답을 적용: 배정을 수락됨 또는 거절됨으로 설정하고, 사역의 리더에게 알리며, 거절의 경우 선택 사항인 양식 필드 `reason`(255자까지)을 저장하고, 계획에 `autoReplaceOnDecline`이 있으면 대체자로 자리를 채움. HTML 페이지를 반환. GET과 같은 토큰 규칙과 오류 |
| POST | `/signup` | JWT | — | 자리에 셀프 가입. 본문: `{ positionId }`. 자리가 셀프 가입을 허용하고 자리가 남아 있어야 하며, 수락됨 상태의 배정을 만듦. 계획의 셀프 가입 마감(위와 같이 첫 예배 시간에서 거꾸로 계산)이 지나면 "Signup deadline has passed"로 거부됨 |
| DELETE | `/signup/:id` | JWT | — | 본인의 셀프 가입 취소. 계획의 셀프 가입 마감이 지나면 "Removal deadline has passed"로 거부됨 |
| DELETE | `/:id` | JWT | Plan edit | 배정 삭제 |

### 예시: 배정 수락하기

```
POST /doing/assignments/accept/assign-123
Authorization: Bearer <token>
```

```json
{
  "id": "assign-123",
  "personId": "person-456",
  "positionId": "pos-789",
  "planId": "plan-abc",
  "status": "Accepted"
}
```

## 불가능한 날짜 {#blockout-dates}

기본 경로: `/doing/blockoutDates`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:id` | JWT | — | ID로 불가능한 날짜 가져오기 |
| GET | `/ids?ids=` | JWT | — | 쉼표로 구분된 ID로 여러 불가능한 날짜 가져오기 |
| GET | `/my` | JWT | — | 현재 사용자의 불가능한 날짜 가져오기 |
| GET | `/upcoming` | JWT | — | 교회의 모든 예정된 불가능한 날짜 가져오기 |
| POST | `/` | JWT | Plans.Edit, own record, or [own child's](#acting-for-a-child) | 불가능한 날짜 생성 또는 업데이트(personId를 주지 않으면 현재 사용자로 기본 설정) |
| DELETE | `/:id` | JWT | Plans.Edit, own record, or [own child's](#acting-for-a-child) | 불가능한 날짜 삭제 |

## 일정 선호도 {#scheduling-preferences}

기본 경로: `/doing/schedulingPreferences`

교인마다 기록 하나가 있으며, 계획 자동 채우기가 이를 읽습니다. `maxPerMonth`(계획의 달력 월에 상한에 도달한 사람은 건너뜀), `preferredTimes`(쉼표로 구분된 예배 시간 이름이나 `9:00` 같은 시각. 선호도가 계획의 시간 중 어느 것과도 맞지 않는 사람은 다른 사람들 뒤에 배정됨), `householdScheduling`(`none`, `together`, `apart` 중 하나로, 자동 채우기가 교인을 가구의 다른 사람과 같은 날에 배정할지 여부)입니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/my` | JWT | — | 현재 사용자의 일정 선호도 가져오기 |
| GET | `/people?ids=` | JWT | — | 쉼표로 구분된 교인 ID로 여러 사람의 선호도 가져오기(`ids`가 없으면 `[]`) |
| GET | `/:id` | JWT | — | ID로 일정 선호도 가져오기 |
| POST | `/` | JWT | Plans.Edit, own record, or [own child's](#acting-for-a-child) | 일정 선호도 생성 또는 업데이트(일괄). `personId`의 기본값은 현재 사용자. 교인은 기록 하나만 가지므로, 저장하면 기존 기록이 업데이트됨 |
| DELETE | `/:id` | JWT | Plans.Edit or own record | 일정 선호도 삭제 |

## 할 일 {#tasks}

기본 경로: `/doing/tasks`

`workflowId`가 있는 할 일은 워크플로 카드입니다([워크플로](#workflows) 참고). 카드는 `/addToWorkflow`로 직접 추가하고, 아래의 `/bulk/...` 및 `/:id/...` 카드 동작으로 변경합니다. `/:id/moveStep`부터 `/:id/snooze`까지의 카드 동작은 업데이트된 카드를 반환하며, 카드가 없으면 404, 호출자에게 편집 권한이 없으면 401을 반환합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | — | 현재 사용자의 열린 할 일 가져오기 |
| GET | `/:id` | JWT | Can view the task: Tasks.View, or its subject, creator, or assignee (creator and assignee can be one of the caller's groups) | ID로 할 일 가져오기 |
| GET | `/:id/contact` | JWT | Can view the card | 워크플로 카드가 다루는 교인의 연락처: `{ personId, displayName, mobilePhone, email }`. 교인 정보에 접근 권한이 없는 배정된 호출자도 그 교인에게 연락할 수 있게 함 |
| GET | `/open` | JWT | Tasks.View | 워크플로 카드가 아닌 교회의 모든 열린 작업을 `taskNumber` 순으로 나열 |
| GET | `/closed` | JWT | — | 현재 사용자의 완료된 할 일 가져오기 |
| GET | `/timeline?taskIds=` | JWT | — | 쉼표로 구분된 할 일 ID로 할 일의 타임라인 데이터 가져오기 |
| GET | `/directoryUpdate/:personId` | JWT | Tasks.View or own record | 교인의 교인 정보 업데이트 할 일 가져오기 |
| GET | `/person/:personId` | JWT | Tasks.View | 교인에 관한 모든 할 일과 워크플로 카드를 열린 것과 닫힌 것 모두, 최신순으로 나열 |
| GET | `/cards/my` | JWT | — | 현재 사용자에게 배정된 열린 워크플로 카드를 `dueDate` 순으로 나열 |
| GET | `/board/:workflowId` | JWT | Tasks.View | 워크플로 보드에 필요한 모든 것을 한 번의 호출로 제공: `{ workflow, steps, cards, routes, actions }`. `steps`는 `sort` 순서, `cards`는 워크플로의 열린 카드(`sort`, 그다음 `taskNumber` 순), `routes`와 `actions`는 워크플로의 모든 단계 라우트와 단계 동작 |
| POST | `/` | JWT | Tasks.Edit, or any caller linked to a person for `?type=directoryUpdate` and `?type=accountDeletion` | 할 일 생성 또는 업데이트. 교인 정보 업데이트 할 일을 처리하려면 `?type=directoryUpdate`를 추가(사진을 자동으로 업로드). Tasks.Edit이 없으면 `directoryUpdate` 요청은 할 일 생성만 가능하며(`id`를 보내면 401), 호출자 본인에 관한 것이거나, 호출자가 그 가구의 Head 또는 Spouse일 때 Child 역할의 가구 구성원에 관한 것이어야 함(그 밖에는 401. 기록된 생년월일로 아이가 18세 이상이거나 호출자가 18세 미만이면 안 됨). `accountDeletion` 요청은 항상 호출자에 관해 제출됨. `workflowId`나 `stepId`가 있는 할 일은 거부(400) |
| POST | `/:id/conversation` | JWT | Tasks.Edit or card assignee | 카드에 메모 대화를 연결. 본문: `{ conversationId }`. 처음 연결된 대화가 유지되며, 이후 호출은 카드를 바꾸지 않고 반환 |
| POST | `/loadForGroups` | JWT | Tasks.View | 특정 그룹의 할 일 불러오기. 본문: `{ groupIds: [], status: "Open" }` |
| POST | `/:id/accountDeletionDecision` | JWT | People.Edit | 교인의 계정 삭제 요청(`taskType`이 `accountDeletion`인 할 일)을 결정. 본문: `{ outcome, reason? }`이며, `outcome`은 `approved` 또는 `rejected`. 승인하면 교인을 익명화하고 로그인을 제거하며, 거절하려면 10자 이상의 `reason`이 필요. 어느 경우든 할 일은 닫히고 요청자에게 알림. 삭제 요청이 아니면 404, 이미 닫혔거나 본문이 올바르지 않으면 400 |
| POST | `/addToWorkflow` | JWT | Tasks.Edit | 주제 하나를 카드로 워크플로에 추가. 본문: `{ workflowId, stepId?, associatedWith: { type, id, label } }`(`type`의 기본값은 `person`). 카드는 `stepId` 또는 워크플로의 첫 단계에서 시작하며, 그 단계의 동작과 `onEnter` 라우트가 실행됨. 워크플로에 이미 열린 카드가 있는 주제는 두 번째 카드를 만들지 않고 그 카드를 반환. 카드를 반환(워크플로에 단계가 없으면 `{}`). 카드가 계획에서 발급되는 봉사 확인 워크플로는 400 |
| POST | `/bulkAddToWorkflow` | JWT | Tasks.Edit | 여러 교인을 워크플로에 추가. 본문: `{ workflowId, stepId?, people: [{ id, label }] }`. 워크플로에 이미 열린 카드가 있는 교인은 건너뜀. 만들어진 카드를 반환. 봉사 확인 워크플로는 400 |
| POST | `/bulk/moveStep` | JWT | Tasks.Edit or card assignee | `/:id/moveStep`과 같이 여러 카드를 단계로 옮김. 본문: `{ ids, stepId }`. `{ updated, skipped }`(ID 배열)를 반환. 카드가 없거나, 호출자가 편집할 수 없거나, `stepId`가 카드의 워크플로에 없으면 그 카드는 건너뜀 |
| POST | `/bulk/complete` | JWT | Tasks.Edit or card assignee | `/:id/complete`와 같이 결과 라우트 없이 여러 카드를 완료. 본문: `{ ids }`. `{ updated, skipped }`를 반환 |
| POST | `/bulk/reassign` | JWT | Tasks.Edit or card assignee | 여러 카드를 다시 배정. 본문: `{ ids, assignedToType, assignedToId, assignedToLabel }`. `{ updated, skipped }`를 반환 |
| POST | `/bulk/snooze` | JWT | Tasks.Edit or card assignee | 여러 카드를 미루기. `/:id/snooze`와 같이 본문은 `{ ids, days }` 또는 `{ ids, until }`. `{ updated, skipped }`를 반환. 미루기 값이 잘못되면 모든 ID가 `skipped`로 돌아감 |
| POST | `/:id/moveStep` | JWT | Tasks.Edit or card assignee | 카드를 워크플로의 다른 단계로 옮김. 본문: `{ stepId }`(단계가 카드의 워크플로에 없으면 400). 이는 수동 이동이며, 그 단계의 동작과 `onEnter` 라우트는 실행되지 않지만, 단계의 마감일과 담당자가 없는 카드의 경우 그 단계의 기본 담당자는 여전히 적용됨 |
| POST | `/:id/skip` | JWT | Tasks.Edit or card assignee | `sort` 순서에서 다음 단계로 카드를 수동으로 옮김. 다음 단계가 없으면 카드를 바꾸지 않고 반환 |
| POST | `/:id/sendBack` | JWT | Tasks.Edit or card assignee | 카드를 이전 단계로 수동으로 옮김. 이전 단계가 없으면 카드를 바꾸지 않고 반환 |
| POST | `/:id/complete` | JWT | Tasks.Edit, card assignee, or [their parent](#acting-for-a-child) | 카드의 현재 단계를 완료. 본문: `{ routeId? }`. 카드의 현재 단계에 있는 라우트 ID를 주면 카드는 그 라우트를 따라감. 라우트의 `targetStepId`로 가거나(그 단계의 동작과 `onEnter` 라우트를 실행), `targetWorkflowId`이면 카드는 닫히고 같은 주제에 대한 새 카드가 그 워크플로에서 시작됨. 라우트가 없거나 대상이 없는 라우트이면 카드가 닫힘. 봉사 확인 카드는 이런 방식으로 닫히지 않음. 봉사자가 응답할 때까지 응답 마감까지 미뤄진 상태로 열려 있음 |
| POST | `/:id/remove` | JWT | Tasks.Edit or card assignee | 라우트와 동작을 실행하지 않고 카드를 닫으며, 기록에 `Removed`를 남김. 보드에서 카드를 치울 때 사용. `DELETE /:id`는 워크플로 카드를 거부함 |
| POST | `/:id/reassign` | JWT | Tasks.Edit or card assignee | 카드를 다시 배정. 본문: `{ assignedToType, assignedToId, assignedToLabel }`. 변경 사항은 카드의 기록에 남으며, 새로 배정된 교인은 본인에게 배정한 것이 아니라면 알림을 받음 |
| POST | `/:id/pin` | JWT | Tasks.Edit or card assignee | 카드의 배정을 고정하거나 고정 해제. 본문: `{ pinned }`(기본값 true). 고정된 동안에는 카드가 단계에 들어갈 때 그 단계의 기본 담당자를 적용하지 않음 |
| POST | `/:id/snooze` | JWT | Tasks.Edit or card assignee | 카드를 미룸. 본문: `{ days }`(양수) 또는 `{ until }`(미래의 날짜와 시각. 둘 다 보내면 이 값을 사용). 그 밖에는 400 `Invalid snooze date`. `snoozedUntil`을 설정하며, 미루기가 끝나면 배정된 교인에게 알림 |
| DELETE | `/:id` | JWT | Tasks.Edit | 일반 할 일을 영구 삭제(없으면 404). 워크플로 카드와 계정 삭제 요청은 400으로 거부됨. 카드는 `POST /:id/remove`로 닫고, 삭제 요청은 `POST /:id/accountDeletionDecision`으로 처리 |

## 워크플로 {#workflows}

기본 경로: `/doing/workflows`

워크플로는 이전의 자동화를 대체했습니다. `/doing/automations`와 `/doing/actions` 엔드포인트는 더 이상 없으며, 예약된 자동화는 이제 `schedule` 워크플로 트리거입니다. 구성 요소는 다음과 같이 연결됩니다.

- **워크플로**는 순서가 있는 **단계**(열)로 이루어진 보드입니다. 워크플로는 **워크플로 카테고리** 아래에 분류할 수 있습니다.
- **카드**는 `workflowId`와 `stepId`를 가진 할 일이며, 한 주제(보통 교인, `associatedWithType`과 `associatedWithId`에 있음)에 관한 것입니다. 카드는 [할 일](#tasks)의 카드 동작으로 추가하고 옮기며, `POST /doing/tasks`는 카드를 거부합니다.
- 단계에는 **단계 동작**이 있는데, 카드가 그 단계에 들어올 때 `sort` 순서로 실행됩니다(이메일이나 문자 보내기, 일정 기간 기다리기, 그룹에 교인 추가, 할 일 만들기, 웹훅 호출 등). 또한 **단계 라우트**가 있는데, 카드가 다음에 어디로 갈지 정합니다. `onEnter` 라우트는 항상 또는 교인이 라우트의 조건과 맞을 때 카드를 자동으로 다음 단계로 보냅니다. `onComplete` 라우트는 호출자가 카드를 완료할 때 고르는 결과로, 다른 단계, 다른 워크플로로 가거나 카드를 닫습니다.
- **워크플로 트리거**는 카드를 자동으로 추가합니다. `event` 트리거는 API의 다른 곳에서 일어나는 활동(교인 생성, 헌금, 양식 제출, 그룹 가입 등)에 반응하며, 트리거에 저장된 조건 트리로 이를 필터링합니다. `schedule` 트리거는 교회의 시간대 기준으로 자정 직후에 평가되며, **조건**에 맞는 모든 교인을 추가합니다. 조건은 **접속사**로 AND/OR로 묶입니다. `personMatch` 단계 라우트도 같은 조건과 접속사를 사용합니다.
- 트리거가 카드를 추가할 때마다 **실행 기록**(`pending`, `success`, `failed`, `paused`)을 남깁니다. 실패한 시도는 자동으로 재시도되며, 총 6번까지 시도합니다. 실행은 수동으로 재시도, 일시 중지, 재개할 수 있습니다.

`workflowType`이 `assignmentConfirmation`인 워크플로는 봉사 확인 워크플로입니다. 그 카드는 계획에서 배정마다 하나씩 발급되며(`POST /doing/plans/:id/issueRequests`), 봉사자가 수락하거나 거절하거나, 요청이 바뀌거나 철회되거나, 응답 마감이 지나면 닫힙니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | Tasks.View | 교회의 모든 워크플로를 `sort`, 그다음 이름 순으로 나열 |
| GET | `/:id` | JWT | Tasks.View | ID로 워크플로 가져오기 |
| GET | `/:id/report` | JWT | Tasks.View | 보드 보고서: `{ stepCounts, overdue, throughput }`. `stepCounts`는 단계별 열린 카드 수(`[{ stepId, count }]`), `overdue`는 `dueDate`가 지났고 미뤄지지 않은 열린 카드(마감이 가장 이른 순서), `throughput`은 지난 30일 동안 하루에 닫힌 카드 수(`[{ day, count }]`) |
| GET | `/templates` | JWT | Tasks.Admin | 새 워크플로를 위한 시작 템플릿: `[{ key, name, description, workflowType?, steps }]` |
| POST | `/` | JWT | Tasks.Admin | 워크플로 생성 또는 업데이트(일괄). 필드: `name`, `categoryId`, `active`, `sort`, `workflowType`. `workflowType`은 비어 있거나 `assignmentConfirmation`이어야 하며, 워크플로가 존재한 뒤에는 바꿀 수 없음(400) |
| POST | `/fromTemplate` | JWT | Tasks.Admin | 시작 템플릿으로 워크플로를 만들며, 템플릿의 단계, 단계 동작, 라우트를 포함. 본문: `{ templateKey, name? }`. 알 수 없는 키이면 404. `assignmentConfirmation` 템플릿은 문자를 보내므로 Texting.Send도 필요(401) |
| POST | `/:id/duplicate` | JWT | Tasks.Admin | 원본 이름에 `(copy)`를 붙인 워크플로를 단계 및 단계 동작과 함께 복사. 단계 라우트와 그 조건은 봉사 확인 워크플로인 경우에만 복사되며, 트리거와 카드는 절대 복사되지 않음. 새 워크플로를 반환하며, 원본을 찾을 수 없으면 404, 호출자에게 [단계 동작](#workflow-step-actions) 중 하나에 대한 권한이 없으면 401 |
| DELETE | `/:id` | JWT | Tasks.Admin | 워크플로를 트리거, 단계, 단계 동작, 단계 라우트와 함께 삭제. 워크플로의 열린 카드는 삭제되지 않고 닫힘 |

## 워크플로 카테고리 {#workflow-categories}

기본 경로: `/doing/workflowCategories`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | Tasks.View | 워크플로 카테고리를 `sort`, 그다음 이름 순으로 나열 |
| GET | `/:id` | JWT | Tasks.View | ID로 워크플로 카테고리 가져오기 |
| POST | `/` | JWT | Tasks.Admin | 워크플로 카테고리 생성 또는 업데이트(일괄). 필드: `name`, `sort` |
| DELETE | `/:id` | JWT | Tasks.Admin | 워크플로 카테고리 삭제. 이를 참조하는 워크플로는 그대로 남음 |

## 워크플로 단계 {#workflow-steps}

기본 경로: `/doing/workflowSteps`

단계는 워크플로(`workflowId`)에 속하며, `name`, `sort`, 선택 사항인 `instructions`, 기본 담당자(`defaultAssignToType`, `defaultAssignToId`, `defaultAssignToLabel`)를 가집니다. 기본 담당자는 이 단계에 들어가는 담당자 없는 카드에 적용되며, `expectedResponseDays`는 들어갈 때 카드의 마감일을 설정합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/workflow/:workflowId` | JWT | Tasks.View | 워크플로의 단계를 `sort` 순서로 나열 |
| GET | `/:id` | JWT | Tasks.View | ID로 단계 가져오기 |
| POST | `/` | JWT | Tasks.Admin | 단계 생성 또는 업데이트(일괄) |
| DELETE | `/:id` | JWT | Tasks.Admin | 단계와 그 단계 동작 삭제. 단계에 있는 열린 카드는 워크플로에 남은 첫 단계로 옮겨지며, 남은 단계가 없으면 닫힘. 단계에 있는 봉사 확인 카드는 닫힘 |

## 워크플로 단계 라우트 {#workflow-step-routes}

기본 경로: `/doing/workflowStepRoutes`

라우트는 단계(`stepId`, 그리고 `workflowId`)에 속하며, `trigger`(`onEnter` 또는 `onComplete`), `kind`(`always`, `personMatch`, `outcome` 중 하나), `label`, `sort`를 가집니다. 목표는 워크플로 안으로 옮기는 `targetStepId`, 다른 워크플로로 주제를 넘기는 `targetWorkflowId`(`onComplete`에만 해당), 또는 카드를 닫는 것(둘 다 없음)입니다. 카드가 단계에 들어가면 그 단계의 `onEnter` 라우트를 `sort` 순서로 확인하며, 맞는 첫 번째 라우트를 따릅니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/step/:stepId` | JWT | Tasks.View | 단계의 라우트를 `sort` 순서로 나열 |
| GET | `/workflow/:workflowId` | JWT | Tasks.View | 워크플로의 모든 라우트 나열 |
| POST | `/` | JWT | Tasks.Admin | 라우트 생성 또는 업데이트(일괄). `personMatch` 라우트를 저장할 때 루트 접속사(`groupType` `and`)가 없으면 함께 만들어 조건을 받을 준비를 함 |
| DELETE | `/:id` | JWT | Tasks.Admin | 라우트를 그 조건과 접속사와 함께 삭제 |

## 워크플로 단계 동작 {#workflow-step-actions}

기본 경로: `/doing/workflowStepActions`

동작은 단계(`stepId`)에 속하며, `sort`, `actionType`, `config`를 가집니다. `config`는 키가 유형에 따라 달라지는 JSON 문자열입니다.

- `delay`: `days`. 카드를 대기시키며, 기다림이 끝나면 그 단계의 나머지 동작이 실행됨.
- `addNote`: `note`.
- `sendEmail`: `templateId`, `subject`. `sendText`: `message`. 둘 다 카드의 교인에게 보냄.
- `addToGroup`, `removeFromGroup`, `recordAttendance`: `groupId`, `groupLabel`.
- `addToWorkflow`: `workflowId`, `stepId`, `workflowLabel`.
- `setField`: `field`, `value`, `fieldLabel`.
- `createTask`: `title`, `description`, `dueDays`, `assignedToType`, `assignedToId`, `assignedToLabel`.
- `notifyPerson`: `personId`, `personLabel`, `message`.
- `webhook`: `url`. `{ cardId, workflowId, stepId, personId, personName }`을 JSON으로 전송.
- `sendAssignmentRequest`(봉사 확인 워크플로에만 해당): `channel`(`email` 또는 `sms`), `message`.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/step/:stepId` | JWT | Tasks.View | 단계의 동작을 `sort` 순서로 나열 |
| GET | `/workflow/:workflowId` | JWT | Tasks.View | 워크플로의 모든 단계에 있는 동작 나열 |
| POST | `/` | JWT | Tasks.Admin | 단계 동작 생성 또는 업데이트(일괄). 동작의 `stepId`가 없으면 404. `config`가 올바른 JSON이 아니면 400. `sendAssignmentRequest`는 봉사 확인 워크플로에서만 허용되며, `channel`이 `email` 또는 `sms`여야 함(400). `sms`이면 Texting.Send도 필요(401). 이런 워크플로는 `sendEmail`, `sendText`, `addToWorkflow`를 거부(400) |
| DELETE | `/:id` | JWT | Tasks.Admin | 단계 동작 삭제 |

## 워크플로 트리거 {#workflow-triggers}

기본 경로: `/doing/workflowTriggers`

트리거는 `name`, `triggerKind`(`event`가 기본값, 또는 `schedule`), 카드를 추가할 `workflowId`, 그리고 시작할 선택 사항인 `stepId`(없으면 워크플로의 첫 단계)를 가집니다. `event` 트리거는 `eventType`과 `conditions`도 가지며, `conditions`는 필터 트리를 담은 JSON 문자열입니다. 그룹 노드 `{ type: "group", conjunction, children }`(`conjunction`은 `AND` 또는 `OR`)와 조건 노드 `{ type: "condition", field, operator, value }`로 구성되며, `operator`는 `=`, `!=`, `contains`, `>`, `<`, `>=`, `<=`, `in`, `notIn` 중 하나입니다. `GET /fields`는 이벤트 유형과 각 유형이 제공하는 필드를 나열합니다. `schedule` 트리거에는 `recurs`(`daily`, `weekly`, `monthly`, `yearly`)가 있으며, 이는 기간마다 교인 한 명당 트리거가 만드는 카드를 하나로 제한합니다(비워 두면 평생 한 번). 그 조건은 [조건](#conditions)이며 [접속사](#conjunctions)로 묶입니다. `oncePerSubject`(기본값 true)가 켜져 있으면 워크플로에 카드가 한 번이라도 있었던 주제는 다시 추가되지 않으며, `allowRepeatAfterClose`(기본값 false)는 이를 열린 카드가 있는 주제로만 좁힙니다. `active`의 기본값은 true입니다.

실행 기록은 `{ id, triggerId, workflowId, subjectType, subjectId, subjectLabel, eventType, status, attemptCount, nextAttemptAt, lastError, dateCreated, dateCompleted }` 형태이며, `eventType`은 원래 이벤트, `schedule`, 또는 `runNow`입니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | Tasks.View | 교회의 모든 트리거를 이름순으로 나열 |
| GET | `/workflow/:workflowId` | JWT | Tasks.View | 워크플로에 카드를 추가하는 트리거 나열 |
| GET | `/fields` | JWT | Tasks.View | `event` 트리거가 쓸 수 있는 이벤트 유형과 그 조건이 검사할 수 있는 필드: `[{ eventType, label, recordType, fields: [{ key, label, type, options?, optionsSource? }] }]` |
| GET | `/:id/executions` | JWT | Tasks.View | 트리거의 가장 최근 실행 100건을 최신순으로 반환 |
| GET | `/executions/workflow/:workflowId` | JWT | Tasks.View | 워크플로의 가장 최근 실행 200건을 최신순으로 반환 |
| GET | `/check` | Internal | — | 모든 교회의 활성 `schedule` 트리거를 지금 모두 실행. 예약 타이머를 위한 서버 간 대체 수단이며, 내부 API 키 헤더로 보호됨(키가 없으면 401). `{ success: true }`를 반환 |
| POST | `/` | JWT | Tasks.Admin | 트리거 생성 또는 업데이트(일괄). `donation.` 또는 `subscription.` 이벤트에 대한 트리거를 추가하거나, 그중 하나를 다른 워크플로로 연결하려면 Donations.View도 필요함(없으면 401). `schedule` 트리거를 저장할 때 루트 접속사(`groupType` `and`)가 없으면 함께 만듦 |
| POST | `/:id/runNow` | JWT | Tasks.Admin | 지금 조건에 맞는 모든 사람에게 트리거를 적용. `schedule` 트리거는 평소의 기간당 한 번, 교인당 한 번 규칙에 따라 조건을 실행. `event` 트리거는 `person.created`와 `person.updated`(조건에 맞는 모든 사람), 그리고 `group.member.added`와 `list.member.added`(조건에 명시된 그룹이나 목록의 현재 구성원)를 지원하며, 워크플로에 카드가 한 번이라도 있었던 사람은 건너뜀. `{ created, skipped }`를 반환. 그 밖의 이벤트 유형이거나 그룹이나 목록 조건이 없으면 `{ error }`와 함께 400. 없으면 404 |
| POST | `/:id/pauseAll` | JWT | Tasks.Admin | 트리거를 비활성화하고 대기 중인 실행을 일시 중지. 트리거를 반환하며, 없으면 404 |
| POST | `/:id/resumeAll` | JWT | Tasks.Admin | 트리거를 다시 활성화하고 일시 중지된 실행을 즉시 실행 대상인 대기 상태로 되돌림. 트리거를 반환하며, 없으면 404 |
| POST | `/executions/:id/retry` | JWT | Tasks.Admin | 실행을 지금 재시도하고 새 상태와 함께 반환. 없으면 404. 이미 성공했거나 트리거가 삭제되었으면 400 |
| POST | `/executions/:id/pause` | JWT | Tasks.Admin | 대기 중인 실행을 일시 중지해 재시도하지 않게 함. 없으면 404, 대기 상태가 아니면 400 |
| POST | `/executions/:id/resume` | JWT | Tasks.Admin | 일시 중지된 실행을 즉시 실행 대상인 대기 상태로 되돌림. 없으면 404, 일시 중지 상태가 아니면 400 |
| DELETE | `/:id` | JWT | Tasks.Admin | 트리거를 그 조건과 접속사와 함께 삭제 |

## 조건 {#conditions}

기본 경로: `/doing/conditions`

조건은 `schedule` 워크플로 트리거나 `personMatch` 단계 라우트의 조건 트리에 있는 검사 하나입니다. 접속사(`conjunctionId`)에 속하며, `field`, `fieldData`, `operator`, `value`, `label`을 가집니다. `field`는 `today`(교회의 현재 날짜에 대한 검사. `fieldData`는 JSON 문자열이며 `datePart`를 `dayOfMonth`, `dayOfWeek`, `month` 중 하나로 설정할 수 있음), `giving`(지난 기간 헌금이 끊긴 정기 헌금자. `fieldData`로 `regularWeeks`, `minWeeks`, `lapsedWeeks`를 설정), 또는 멤버십 모듈이 매칭하는 교인 필드입니다. 교인 필드에서 `value`는 `{currentMonth}` 같은 상대 토큰이 될 수 있습니다. `field`가 `giving`인 조건을 저장하거나 삭제하려면 Tasks.Admin과 함께 Donations.View도 필요합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:id` | JWT | Tasks.View | ID로 조건 가져오기 |
| GET | `/trigger/:id` | JWT | Tasks.View | 워크플로 트리거의 모든 조건 가져오기 |
| GET | `/stepRoute/:id` | JWT | Tasks.View | 단계 라우트의 모든 조건 가져오기 |
| POST | `/` | JWT | Tasks.Admin, plus Donations.View for a `giving` condition | 조건 생성 또는 업데이트 |
| DELETE | `/:id` | JWT | Tasks.Admin, plus Donations.View for a `giving` condition | 조건 삭제 |

## 접속사 {#conjunctions}

기본 경로: `/doing/conjunctions`

접속사는 조건을 트리로 묶습니다. 각 접속사는 정확히 한 소유자, 즉 워크플로 트리거(`triggerId`)나 단계 라우트(`stepRouteId`)에 속하며, 다른 접속사(`parentId`, 루트는 없음) 아래에 중첩될 수 있습니다. `groupType`이 `OR`이면 그 조건이나 하위 그룹 중 하나라도 맞는 교인과 일치하며, 그 밖의 값은 모두 맞아야 합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/:id` | JWT | Tasks.View | ID로 접속사 가져오기 |
| GET | `/trigger/:id` | JWT | Tasks.View | 워크플로 트리거의 모든 접속사 가져오기 |
| GET | `/stepRoute/:id` | JWT | Tasks.View | 단계 라우트의 모든 접속사 가져오기 |
| POST | `/` | JWT | Tasks.Admin | 접속사 생성 또는 업데이트 |
| DELETE | `/:id` | JWT | Tasks.Admin | 접속사 삭제 |

## 콘텐츠 제공자 인증 {#content-provider-auths}

기본 경로: `/doing/contentProviderAuths`

외부 콘텐츠 제공자(예: 프레젠테이션 소프트웨어 연동)의 OAuth 인증 기록을 관리합니다.

`accessToken`과 `refreshToken`은 `EncryptionHelper`로 저장 시 암호화되며 읽을 때 복호화됩니다. API는 `accessToken`을 평문 토큰으로 반환하고, `refreshToken`은 모든 응답에서 제외합니다. 클라이언트는 `POST /refresh`로 갱신합니다. 암호화 이전에 저장된 행은 평문을 담고 있으며(평문에는 `|`가 들어 있지 않음), 그대로 읽히고 다음 저장 때 암호화됩니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | Plans.Edit | 모든 콘텐츠 제공자 인증 목록 |
| GET | `/:id` | JWT | Plans.Edit | ID로 콘텐츠 제공자 인증 가져오기 |
| GET | `/ids?ids=` | JWT | Plans.Edit | 쉼표로 구분된 ID로 여러 콘텐츠 제공자 인증 가져오기 |
| GET | `/ministry/:ministryId` | JWT | Plans.Edit | 사역의 모든 콘텐츠 제공자 인증 가져오기 |
| GET | `/ministry/:ministryId/:providerId` | JWT | Plans.Edit | 특정 사역과 제공자의 인증 기록 가져오기 |
| GET | `/church` | JWT | Plans.Edit | 교회 수준 연결 목록 조회. `ministryId`가 없는 기록 |
| GET | `/church/:providerId` | JWT | Plans.Edit | 제공자의 교회 수준 연결 가져오기 |
| POST | `/` | JWT | Plans.Edit | 콘텐츠 제공자 인증 생성 또는 업데이트 |
| POST | `/church/:providerId` | JWT | Plans.Edit | 제공자의 교회 수준 연결을 만들거나 교체. 본문: `{ accessToken, refreshToken?, tokenType?, expiresAt?, scope? }`. `accessToken`은 필수(400). `refreshToken`을 생략하면 저장된 값을 유지하며, `tokenType`의 기본값은 `Bearer` |
| POST | `/exchange` | JWT | Plans.Edit | 서버에서 제공자의 OAuth(PKCE) 로그인을 마무리하고 토큰을 저장. 본문: `{ providerId, code, codeVerifier, redirectUri, ministryId? }`. `ministryId`를 보내면 그 사역의 연결에 저장하고, 아니면 교회 수준 연결에 저장하며, 저장되어 있던 값은 대체됨. 매개 변수가 없거나, 제공자가 코드 교환을 지원하지 않거나, 교환이 실패하면 400 |
| POST | `/refresh` | JWT | Plans.Edit | 사용할 수 있는 액세스 토큰을 가진 연결을 반환하며, 만료되었으면 먼저 갱신함. 본문: `{ providerId, ministryId? }`. 이 컨트롤러의 응답은 `refreshToken`을 제외하므로 클라이언트는 이 라우트로 갱신함. 연결이 없으면 404 `Not linked`, 갱신할 수 없으면 400 |
| DELETE | `/:id` | JWT | Plans.Edit | 콘텐츠 제공자 인증 삭제 |

## 제공자 프록시 {#provider-proxy}

기본 경로: `/doing/providerProxy`

외부 콘텐츠 제공자(예: ProPresenter, EasyWorship)로 요청을 전달합니다. 토큰이 만료되면 토큰 갱신을 자동으로 처리합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| POST | `/browse` | JWT | Plans.Edit | 콘텐츠 제공자의 파일 찾아보기. 본문: `{ ministryId, providerId, path }` |
| POST | `/getPresentations` | JWT | Plans.Edit | 콘텐츠 제공자에서 프레젠테이션 가져오기. 본문: `{ ministryId, providerId, path }` |
| POST | `/getPlaylist` | JWT | Plans.Edit | 콘텐츠 제공자에서 재생목록 가져오기. 본문: `{ ministryId, providerId, path, resolution }` |
| POST | `/getInstructions` | JWT | Plans.Edit | 콘텐츠 항목의 지침 가져오기. 본문: `{ ministryId, providerId, path }` |
| POST | `/getExpandedInstructions` | JWT | Plans.Edit | 콘텐츠 항목의 확장된 지침 가져오기. 본문: `{ ministryId, providerId, path }` |

## 화면 {#screens}

기본 경로: `/doing/screens`

사이니지 화면은 교회가 FreePlay 앱에 등록한 기기입니다. 화면은 자신이 배정된 화면 그룹의 일정을 재생합니다(기기의 `contentType`은 `freeplayScreen`이고 `contentId`는 화면 그룹 ID). 두 기기 라우트는 화면 자신이 호출하며, 기기의 비밀 값을 `x-device-secret` 헤더에 담아 인증합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | Plans.Edit | 교회의 FreePlay 기기 목록: `{ id, deviceId, label, deviceInfo, registrationDate, lastActiveDate, contentType, contentId, screenGroupId, screenGroupName, status }`. 화면 그룹에 배정된 기기에는 `screenGroupId`와 `screenGroupName`이 설정되며, `status`는 `POST /status/:deviceId`로 마지막으로 보고한 상태 |
| GET | `/timeZone` | JWT | Plans.Edit | `{ timeZone }`: 일정 항목 시각을 읽는 시간대(교회의 시간대, 없으면 캠퍼스의 시간대, 그것도 없으면 `America/New_York`) |
| GET | `/manifest/:deviceId` | Public | — | 화면이 내려받는 재생 매니페스트: `{ timeZone, screenGroupName, generatedAt, rev, validUntil, fallbackTitle, fallback, occurrences }`. `occurrences`는 겹침을 해결한 다음 7일 동안의 화면 그룹 일정(`[{ id, title, start, end, endBehavior, items }]`)이고, `fallback`은 그룹 기본 재생목록의 항목이며, `rev`는 변경 감지를 위한 콘텐츠 해시. 각 항목에는 `cacheKey`, `title`, `mediaType`, `seconds`, `loopVideo`, `url`, 선택 사항인 요청 `headers`, `resolve`(`url`, 또는 화면이 로컬 네트워크에서 찾는 미디어의 경우 `lan`)가 있음. `x-device-secret` 헤더가 필요(401). 기기가 화면 그룹에 배정되지 않았거나 그룹이 없어졌으면 404 |
| POST | `/status/:deviceId` | Public | — | 화면의 상태를 보고. JSON 본문은 기기의 `status`로 저장되며 `lastActiveDate`가 업데이트됨. `x-device-secret` 헤더가 필요(401) |

## 화면 준비 상태 {#screen-readiness}

기본 경로: `/doing/screenReadiness`

일요일 준비가 안 된 화면을 나열하는, 선택 제공 토요일 이메일의 설정입니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | `{ enabled, personIds, people }`. `people`은 선택할 수 있는 사람을 `[{ id, displayName }]`로 나열: Plans.Edit 권한이 있는 모든 사람, 교회 관리자, 호출자 본인 |
| POST | `/` | JWT | Plans.Edit | 설정 저장. 본문: `{ enabled, personIds }`. `people`에 없는 id는 제외됨. 저장된 `{ enabled, personIds }`를 반환; `enabled`가 true이고 아무도 남지 않으면 `400` |

## 화면 그룹 {#screen-groups}

기본 경로: `/doing/screenGroups`

화면 그룹은 하나의 일정을 공유하는 화면들의 묶음입니다. `defaultPlaylistId`는 그룹의 대체 재생목록을 지정하며, 화면 매니페스트에서 `fallback`으로 반환됩니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | Plans.Edit | 화면 그룹을 이름순으로 나열 |
| GET | `/:id` | JWT | Plans.Edit | ID로 화면 그룹 가져오기 |
| POST | `/` | JWT | Plans.Edit | 화면 그룹 생성 또는 업데이트(일괄). 필드: `name`, `defaultPlaylistId` |
| DELETE | `/:id` | JWT | Plans.Edit | 화면 그룹과 그 일정 항목 삭제 |

## 재생목록 {#doing-playlists}

기본 경로: `/doing/playlists`

재생목록은 이름이 있고 순서가 있는 미디어 `items`의 목록입니다. 각 항목은 `{ id, title, mediaType, thumbnail, url, seconds, loopVideo, providerId, providerPath, fileId }`이며, `mediaType`은 `video`, `image`, `audio` 중 하나입니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | Plans.Edit | 재생목록을 이름순으로 나열 |
| GET | `/:id` | JWT | Plans.Edit | ID로 재생목록 가져오기 |
| POST | `/` | JWT | Plans.Edit | 재생목록 생성 또는 업데이트(일괄). 필드: `name`, `items`. 서버가 `updatedAt`을 설정 |
| DELETE | `/:id` | JWT | Plans.Edit | 재생목록 삭제 |

## 일정 항목 {#schedule-entries}

기본 경로: `/doing/scheduleEntries`

일정 항목은 화면 그룹의 캘린더(`screenGroupId`)에 콘텐츠를 올립니다. `targetType`은 `playlist`(`targetId`는 재생목록 ID), `planType`(`targetId`는 계획 유형 ID이며, 화면은 그 계획 유형의 현재 계획을 재생), `providerFolder`(`providerId`와 `providerPath`) 중 하나입니다. `start`와 `end`는 교회의 시간대 기준 벽시계 시각이며, 오프셋 없이 `YYYY-MM-DDTHH:mm:ss` 형식으로 씁니다. `recurrenceRule`은 iCalendar RRULE 문자열이며(하루보다 자주 반복되는 규칙은 한 번만 재생), `exceptionDates`는 건너뛸 날짜를 나열합니다. `endBehavior`는 `loop`(기본값), `fallback`, `teacherPaced` 중 하나이며, 폐지된 `holdLast`는 `teacherPaced`로 재생됩니다. `enabled`의 기본값은 true입니다. 항목이 겹치면 가장 늦게 시작한 항목이 재생됩니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------|------|
| GET | `/` | JWT | Plans.Edit | 교회의 모든 일정 항목을 `start` 순으로 나열 |
| GET | `/group/:screenGroupId` | JWT | Plans.Edit | 화면 그룹의 일정 항목을 `start` 순으로 나열 |
| GET | `/:id` | JWT | Plans.Edit | ID로 일정 항목 가져오기 |
| POST | `/` | JWT | Plans.Edit | 일정 항목 생성 또는 업데이트(일괄) |
| DELETE | `/:id` | JWT | Plans.Edit | 일정 항목 삭제 |

## 관련 문서

- [Membership 엔드포인트](./membership.md) — 교인, 그룹, 역할, 권한
- [Attendance 엔드포인트](./attendance.md) — 출석 및 방문 기록
- [모듈 구조](../module-structure.md) — 코드 구성 패턴
