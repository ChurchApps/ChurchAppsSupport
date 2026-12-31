---
title: "사용자 지정"
description: "B1 Admin 사용자 지정 팩을 작성하세요. 하나의 JSON 파일로 모든 ChurchApps 객체에 사용자 지정 필드를 추가하고, 이를 화면, 양식, 표에 배치할 수 있습니다."
---

# 사용자 지정

<YouTube id="F22CIuyo8zg" title="B1에서 나만의 사용자 지정 만들기" />

교회의 사용자 지정은 **JSON 파일 하나**("팩")입니다. 이 파일 하나에서 다음을 정의합니다:

1. 모든 ChurchApps 객체(사람, 그룹, 펀드, 기부, 캠페인, 이벤트 등)의 **사용자 지정 필드**. `objects.<objectType>.fields` 아래에 정의합니다.
2. **필드가 나타나는 모든 위치**: 기록 화면의 배지, 세부 정보와 카드, 편집 양식의 입력란, 인라인 양식과 팝업 대화 상자, 표의 열, 그리고 링크를 열거나 값을 복사하는 버튼.

팩을 작성하는 데 코드, 배포, 앱 업데이트가 필요하지 않습니다. **Settings → Customizations**(설정 → 사용자 지정)에 JSON을 붙여 넣거나 업로드하세요(시작 팩을 불러와 편집할 수도 있습니다). B1Admin은 `@churchapps/customizations`로 팩을 검증하며, 모든 오류를 수정하기 전에는 게시하지 않습니다. 각 오류는 정확한 JSON 경로와 함께 보고됩니다. 팩은 교회의 데이터베이스에 버전 기록과 함께 저장되며, 클릭 한 번으로 되돌릴 수 있습니다.

사용자 지정 섹션은 이전의 **Custom Fields**(사용자 지정 필드) 섹션을 대체했습니다. 각 교회의 기존 사람 필드는 **Custom Person Fields**(사용자 지정 사람 필드)(`legacy-person-fields`)라는 팩으로 옮겨졌습니다. 같은 섹션에는 **Titles**(직함) 목록도 있습니다. 두 가지 모두 [사용자 지정 필드](./custom-fields.md)를 참고하세요.

> ### 핵심 규칙: JSON에서 정의한 필드는 자동으로 나타나지 않습니다
>
> `objects.<entity>.fields`에 필드를 선언하면 저장 공간만 만들어집니다. 배치하기 전까지는 아무것도 표시되지 않습니다. 보거나 편집하고 싶은 곳마다 필드를 명시적으로 배치하세요:
>
> | 할 일... | 필드를 배치할 위치... |
> |---|---|
> | 기록에 표시하기 | 개요 화면 슬롯, 예: `screens["person.overview"].slots["identity.badges"]`, `["fund.overview"].slots["overview.details"]`, `["group.overview"].slots["overview.sections"]` |
> | 기록과 함께 편집하기 | 편집 화면 슬롯: `person.edit`, `person.create`, `group.edit`, `fund.edit`, `donation.edit`, `campaign.edit`, `task.edit` |
> | 기록 페이지에서 바로 편집하기 | 카드 안의 `form` 블록, `inlineEdit` 블록, 또는 양식이 들어 있는 `openModal` 액션 |
> | 목록에 표시하기 | `tables.<tableId>`의 열, 예: `people.directory`, `funds.list`, `groups.list` |
> | 링크나 버튼에서 사용하기 | `action`(`openUrl`, `copyToClipboard`, `navigate`)의 `{custom.<key>}` 템플릿 |
>
> 선언만 하고 배치하지 않은 필드는 저장되어 유지되지만 보이지 않습니다. 이는 의도된 동작입니다. 각 화면에 무엇을 표시할지는 직접 정합니다.

이 안내서는 그 자체로 완결됩니다. [규칙](#rules), 그대로 복사할 수 있는 [완전한 예제 세 가지](#example-1-background-checks), 그리고 모든 화면, 슬롯, 표, 블록, 입력, 액션, 아이콘, 함수를 다룬 전체 [참조](#top-level-manifest-customizationmanifest)를 제공합니다. 편집기 자동 완성을 위한 JSON 스키마는 `@churchapps/customizations/schema/customization.v1.schema.json`에 게시되어 있습니다.

---

## 팩 작성하기

1. **id와 name을 정하세요.** `id`는 변하지 않는 슬러그(`grace-child-safety`)입니다. `name`은 관리자에게 보이는 이름입니다.
2. **필드를 선언하세요.** `objects.<objectType>.fields` 아래에 각 필드마다 변하지 않는 `key`(`bg_check_status`), `label`, `type`을 지정합니다.
3. **모든 필드를 배치하세요.** 각 필드마다 **편집**되는 위치(편집 화면 슬롯 또는 인라인 `form`)와 **표시**되는 위치(배지, 세부 정보, 카드, 표 열)를 정하세요. 위 표를 참고하세요.
4. **검증하세요.** JSON을 **Settings → Customizations → Add Pack**에 붙여 넣으세요. 입력하는 동안 오류와 경고가 각각의 JSON 경로와 함께 나타납니다. `npx churchapps-customizations validate my-pack.json --strict`를 실행할 수도 있습니다.
5. **게시하세요.** 그다음 기록을 열어 확인합니다. 언제든지 편집하고 다시 게시할 수 있으며, 모든 버전이 보관됩니다. **History**에서 클릭 한 번으로 되돌릴 수 있습니다. 팩 때문에 화면이 깨지면 Settings → Customizations에서 **Safe Mode**(안전 모드)를 켜서 브라우저에서 모든 팩을 일시 중지하세요.

빈 파일보다는 아래 예제 중 하나나 기본 제공 시작 팩(편집기의 **Load starter pack**)에서 시작하세요.

### AI 어시스턴트 사용하기

팩은 엄격하고 완전히 문서화된 스키마를 따르므로, AI 어시스턴트가 팩을 대신 작성하거나 업데이트할 수 있습니다. 어시스턴트에게 이 페이지를 전달하고(본문을 복사하거나, 어시스턴트가 웹을 탐색할 수 있다면 주소를 전달), 원하는 내용을 평이한 말로 설명하세요. 예: *"이 안내서를 참고해서, 사람에 티셔츠 사이즈 필드를 추가하고, 사람 편집 양식에서 편집할 수 있게 하며, 사람 디렉터리에서 열로 보여주는 B1Admin 사용자 지정 팩을 작성해 주세요."* 기존 팩을 변경하려면 Settings → Customizations의 **Download .json**을 사용해 그 파일도 어시스턴트에게 전달하세요.

어시스턴트의 답변을 편집기에 붙여 넣으세요. B1Admin은 다른 팩과 똑같이 검증하므로, 어시스턴트가 틀린 부분이 있다면 고쳐야 할 경로가 정확히 표시됩니다(또는 오류를 어시스턴트에게 다시 붙여 넣을 수도 있습니다). 선언한 필드가 어디에도 나타나지 않으면 핵심 규칙을 다시 알려 주세요.

---

## 예제 1: 배경 조사 {#example-1-background-checks}

배경 조사 상태, 날짜, 지원자 ID를 위한 사람 필드입니다. 사람 기록에 상태 배지를, Protect My Ministry에서 조사를 여는 버튼을, 값을 업데이트하는 인라인 양식이 있는 **Child Safety**(아동 안전) 카드를, 그리고 사람 디렉터리에 **BG Check**(배경 조사) 열을 추가합니다.

```json
{
  "engine": 1,
  "id": "grace-background-checks",
  "name": "Background Checks",
  "description": "Track each person's background check, show its status, and link to Protect My Ministry.",
  "version": "1.0.0",
  "allowedHosts": ["app.protectmyministry.com"],
  "objects": {
    "person": {
      "fields": [
        {
          "key": "bg_check_status",
          "label": "Background Check",
          "type": "select",
          "choices": [
            { "value": "Not Started", "color": "default" },
            { "value": "Pending", "color": "warning" },
            { "value": "Cleared", "color": "success" },
            { "value": "Expired", "color": "error" }
          ]
        },
        { "key": "bg_check_date", "label": "Background Check Date", "type": "date", "helperText": "Date the most recent check cleared" },
        { "key": "pmm_applicant_id", "label": "PMM Applicant ID", "type": "text", "validation": { "maxLength": 50 } }
      ]
    }
  },
  "screens": {
    "person.overview": {
      "sections": { "order": ["attendance", "giving", "groups", "custom:safety"] },
      "slots": {
        "identity.badges": [
          {
            "type": "badge",
            "bind": "custom.bg_check_status",
            "showIf": "isNotEmpty(custom.bg_check_status)",
            "colorMap": { "Cleared": "success", "Pending": "warning", "Expired": "error" }
          }
        ],
        "identity.actions": [
          {
            "type": "action",
            "label": "View Background Check",
            "icon": "VerifiedUser",
            "variant": "outlined",
            "action": "openUrl",
            "url": "https://app.protectmyministry.com/applicants/{custom.pmm_applicant_id}",
            "target": "_blank",
            "showIf": "isNotEmpty(custom.pmm_applicant_id)"
          }
        ],
        "summary.top": [
          {
            "type": "alert",
            "severity": "error",
            "title": "Background Check Expired",
            "text": "{person.name.first} shouldn't serve with children until a new check clears.",
            "showIf": "custom.bg_check_status == 'Expired'"
          }
        ],
        "summary.sections": [
          {
            "id": "safety",
            "type": "card",
            "title": "Child Safety",
            "icon": "Shield",
            "children": [
              {
                "type": "form",
                "submitLabel": "Update Screening",
                "permissions": ["MembershipApi.People.Edit"],
                "fields": [
                  { "bind": "custom.bg_check_status", "input": "select", "grid": { "xs": 12, "sm": 4 } },
                  { "bind": "custom.bg_check_date", "input": "date", "grid": { "xs": 12, "sm": 4 } },
                  { "bind": "custom.pmm_applicant_id", "input": "text", "grid": { "xs": 12, "sm": 4 } }
                ]
              }
            ]
          }
        ]
      }
    }
  },
  "tables": {
    "people.directory": {
      "mode": "patch",
      "columns": [
        {
          "id": "bgStatus",
          "label": "BG Check",
          "bind": "custom.bg_check_status",
          "display": "badge",
          "colorMap": { "Cleared": "success", "Pending": "warning", "Expired": "error" },
          "after": "membershipStatus",
          "sortable": true
        },
        { "id": "bgDate", "label": "BG Check Date", "bind": "custom.bg_check_date", "display": "date", "after": "bgStatus", "defaultVisible": false }
      ]
    }
  }
}
```

각 필드가 위치하는 곳:

| 필드 | 편집 위치 | 표시 위치 |
|---|---|---|
| `bg_check_status` | Child Safety 카드의 양식 | 신원 배지, 만료 알림, **BG Check** 열 |
| `bg_check_date` | Child Safety 카드의 양식 | **BG Check Date**(배경 조사 날짜) 열(기본적으로 꺼져 있으며, 사용자는 열 선택기에서 켤 수 있습니다) |
| `pmm_applicant_id` | Child Safety 카드의 양식 | **View Background Check**(배경 조사 보기) 버튼의 링크 |

## 예제 2: 펀드 GL 계정 코드 {#example-2-fund-gl-account-codes}

총계정원장(GL) 코드, 부서, 제한 여부 표시를 위한 펀드 필드입니다. 펀드 편집 양식의 입력란, 펀드 페이지의 세부 정보 그리드와 배지, **Copy GL Code**(GL 코드 복사) 버튼, 그리고 펀드 목록의 세 열을 추가합니다.

```json
{
  "engine": 1,
  "id": "grace-gl-codes",
  "name": "Fund GL Account Codes",
  "description": "Map each fund to a general-ledger account code and department, and flag restricted funds.",
  "version": "1.0.0",
  "objects": {
    "fund": {
      "fields": [
        {
          "key": "gl_account_code",
          "label": "GL Account Code",
          "type": "text",
          "placeholder": "4010-100",
          "validation": { "pattern": "^[0-9]{4}-[0-9]{3}$", "message": "Use the format 4010-100" }
        },
        { "key": "department", "label": "Department", "type": "select", "choices": ["General", "Missions", "Youth", "Children", "Facilities"] },
        { "key": "restricted_fund", "label": "Restricted Fund", "type": "boolean", "defaultValue": false, "helperText": "Donor-restricted gifts" }
      ]
    }
  },
  "screens": {
    "fund.edit": {
      "slots": {
        "fields.extra": [
          { "input": "heading", "text": "Accounting" },
          { "bind": "custom.gl_account_code", "input": "text", "grid": { "xs": 12, "sm": 6 } },
          { "bind": "custom.department", "input": "select", "grid": { "xs": 12, "sm": 6 } },
          { "bind": "custom.restricted_fund", "input": "switch", "grid": { "xs": 12 } }
        ]
      }
    },
    "fund.overview": {
      "slots": {
        "header.badges": [
          { "type": "badge", "expr": "'Restricted'", "showIf": "custom.restricted_fund == true", "defaultColor": "warning" },
          { "type": "badge", "bind": "custom.department", "showIf": "isNotEmpty(custom.department)", "defaultColor": "info" }
        ],
        "header.actions": [
          {
            "type": "action",
            "label": "Copy GL Code",
            "icon": "ContentCopy",
            "variant": "text",
            "action": "copyToClipboard",
            "text": "{custom.gl_account_code}",
            "showIf": "isNotEmpty(custom.gl_account_code)"
          }
        ],
        "overview.details": [
          {
            "type": "keyValueGrid",
            "columns": 3,
            "items": [
              { "type": "text", "label": "GL Account Code", "bind": "custom.gl_account_code", "variant": "monospace", "emptyText": "Not set" },
              { "type": "text", "label": "Department", "bind": "custom.department", "emptyText": "Not set" },
              { "type": "boolean", "label": "Restricted", "bind": "custom.restricted_fund", "trueLabel": "Restricted", "falseLabel": "Unrestricted" }
            ]
          }
        ]
      }
    }
  },
  "tables": {
    "funds.list": {
      "mode": "patch",
      "columns": [
        { "id": "glCode", "label": "GL Code", "bind": "custom.gl_account_code", "after": "name", "sortable": true },
        { "id": "department", "label": "Department", "bind": "custom.department", "display": "badge", "defaultColor": "info", "after": "glCode", "sortable": true },
        { "id": "restricted", "label": "Restricted", "bind": "custom.restricted_fund", "display": "boolean", "trueLabel": "Restricted", "falseLabel": "", "after": "department", "align": "center" }
      ],
      "defaultSort": { "column": "name", "direction": "asc" }
    }
  }
}
```

## 예제 3: 소그룹 세부 정보 {#example-3-small-group-details}

모임 장소, 자녀 돌봄, 교육 과정 링크를 위한 그룹 필드입니다. 그룹 편집 양식의 입력란, 그룹 페이지의 배지와 **Group Details**(그룹 세부 정보) 카드(구성원 목록 앞에 배치), 그리고 그룹 목록의 **Room**(장소) 열을 추가합니다.

```json
{
  "engine": 1,
  "id": "grace-small-groups",
  "name": "Small Group Details",
  "description": "Record each small group's room, childcare and curriculum.",
  "version": "1.0.0",
  "objects": {
    "group": {
      "fields": [
        { "key": "room", "label": "Meeting Room", "type": "text", "validation": { "maxLength": 40 } },
        { "key": "childcare_provided", "label": "Childcare Provided", "type": "boolean", "defaultValue": false },
        { "key": "curriculum_url", "label": "Curriculum Link", "type": "url", "placeholder": "https://" }
      ]
    }
  },
  "screens": {
    "group.edit": {
      "slots": {
        "fields.extra": [
          { "bind": "custom.room", "input": "text", "grid": { "xs": 12, "sm": 6 } },
          { "bind": "custom.childcare_provided", "input": "switch", "grid": { "xs": 12, "sm": 6 } },
          { "bind": "custom.curriculum_url", "input": "url", "grid": { "xs": 12 } }
        ]
      }
    },
    "group.overview": {
      "sections": { "order": ["custom:group-details", "members"] },
      "slots": {
        "header.badges": [
          { "type": "badge", "expr": "'Childcare'", "showIf": "custom.childcare_provided == true", "defaultColor": "success" }
        ],
        "overview.sections": [
          {
            "id": "group-details",
            "type": "card",
            "title": "Group Details",
            "icon": "MenuBook",
            "children": [
              {
                "type": "keyValueGrid",
                "columns": 3,
                "items": [
                  { "type": "text", "label": "Room", "bind": "custom.room", "emptyText": "Not set" },
                  { "type": "boolean", "label": "Childcare", "bind": "custom.childcare_provided", "trueLabel": "Provided", "falseLabel": "Not provided" },
                  { "type": "link", "label": "Curriculum", "bind": "custom.curriculum_url", "target": "_blank", "emptyText": "None linked" }
                ]
              }
            ]
          }
        ]
      }
    }
  },
  "tables": {
    "groups.list": {
      "mode": "patch",
      "columns": [
        { "id": "room", "label": "Room", "bind": "custom.room", "after": "name", "sortable": true }
      ]
    }
  }
}
```

### 기본 제공 시작 팩

`STARTER_PACKS`에는 완전한 팩 열두 개가 들어 있습니다. 각 팩은 오류와 경고가 없이 검증되며, 선언한 모든 필드를 배치합니다. 편집기의 **Load starter pack**에서 하나를 불러와 읽거나 수정하세요:

| 팩 ID | 기능 |
|---|---|
| `background-checks` | 사람 필드 `bg_check_status`, `bg_check_date`, `pmm_applicant_id`. 상태 배지, 조건부 **View** 및 **Order Background Check**(배경 조사 주문) 버튼, 700일 후 갱신 알림, 인라인 **Child Safety & Screening**(아동 안전 및 심사) 양식 카드, 사람 디렉터리의 **BG Check** 열을 추가합니다. |
| `accounting-gl-codes` | 펀드 필드 `gl_account_code`, `restricted_fund`, `department`. 펀드 편집 양식에 입력란을, 펀드 페이지에 배지와 세부 정보를, 펀드 목록에 열을 추가합니다. |
| `small-group-details` | 그룹 필드 `childcare_provided`, `curriculum_url`, `meeting_notes`. 그룹 편집 양식에 입력란을, 그룹 페이지에 배지, 링크 복사 버튼, 세부 정보 카드를, 그룹 목록에 열을 추가합니다. |
| `pastoral-care` | 사람 필드 `baptism_date`, `salvation_date`, `care_priority`, `pastoral_shepherd`. 사람 편집 양식에 입력란을, 사람 페이지에 돌봄 우선순위 배지와 **Pastoral Care**(목회적 돌봄) 카드를 추가합니다. |
| `kids-medical` | 사람 필드 `allergies`, `medical_notes`, `emergency_contact_name`, `emergency_contact_relationship`, `emergency_contact_phone`. 사람 편집 양식에 입력란을, **Allergies**(알레르기) 배지와 알림, **Call Emergency Contact**(비상 연락처에 전화) 버튼, **Medical & Emergency**(의료 및 응급) 카드, 사람 디렉터리에 알레르기 열과 비상 연락 전화 열을 추가합니다. |
| `guest-follow-up` | 사람 필드 `first_visit_date`, `how_heard`, `invited_by`, `inviter_relationship`, `follow_up_status`, `last_contact_date`, `next_steps`. 사람 추가 및 편집 양식에 입력란을, **Follow Up**(후속 조치) 메뉴(전화, 이메일, **Log Follow-Up**(후속 조치 기록) 대화 상자), 알림, **Guest Follow-Up**(방문객 후속 조치) 카드, 사람 디렉터리에 첫 방문 및 후속 조치 열을 추가합니다. |
| `volunteer-onboarding` | 사람 필드 `volunteer_skills`, `serving_frequency`, `unavailable_until`, `shirt_size`, `volunteer_orientation_date`, `volunteer_agreement_signed`. 사람 편집 양식에 입력란을, 온보딩 진행 카드를, 빠른 편집 양식이 있는 **Volunteer Profile**(봉사자 프로필) 사용자 지정 보기를, 사람 디렉터리에 기술 및 셔츠 사이즈 열을 추가합니다. |
| `membership-leadership` | 사람 필드 `membership_class_date`, `membership_date`, `joined_by`, `previous_church`, `membership_certificate_url`, `leadership_role`, `leadership_term_start`, `leadership_term_end`. 이름 접두사의 레이블을 **Title**(직함)로 바꾸고, 사람 편집 양식에 입력란을, 역할 배지, 임기 종료 알림, **Membership & Leadership**(교인 및 리더십) 카드, 사람 디렉터리에 등록 시기 및 역할 열을 추가합니다. |
| `giving-statements` | 사람 필드 `statement_delivery`, `statement_email`, `statement_addressee`, 기부 필드 `in_kind_item`, `receipt_requested`. 사람 및 기부 편집 양식에 입력란을, 사람의 헌금 페이지에 명세서 설정과 기부자 번호 액션을, 사람 디렉터리, 기부 배치, 사람 기부 표에 열을 추가합니다. |
| `batch-deposits` | 기부 배치 필드 `counted_total`, `counted_by`, `verified_by`, `deposit_date`, `deposit_reference`, `ministry_group`, `reconciled`. **Record Count & Deposit**(집계 기록 및 입금) 대화 상자를, 배치 페이지에 집계/입력/차이 통계와 불일치 알림을, 배치 목록에 입금 열을, 대시보드의 헌금 뒤에 정렬되는 **Offering Counting Checklist**(헌금 집계 체크리스트) 카드를 추가합니다. |
| `service-plan-production` | 계획 필드 `sermon_title`, `sermon_series`, `speaker`, `stage_setup`, `livestream_url`, `production_notes`. 배지, **Production Details**(제작 세부 정보) 대화 상자, 예배 계획에 인라인 편집이 가능한 **Sermon**(설교) 카드와 **Production Notes**(제작 메모) 카드, 계획 목록에 설교 열을 추가합니다. |
| `task-event-tracking` | 할 일 필드 `task_priority`, `task_category`, `task_acknowledged`, `task_reference_url`, `estimated_hours`, 이벤트 필드 `setup_needs`, `expected_attendance`, `setup_lead`, `facility_terms_agreed`, `room_condition`, `room_condition_notes`. 할 일 입력란, 우선순위 배지, 인라인 **Acknowledged**(확인됨) 스위치와 할 일 목록의 우선순위 열을, 그리고 **Setup & Room Check**(준비 및 공간 점검) 대화 상자, 준비 세부 정보, 공간 상태 평가, 이벤트의 예상 참석 통계를 추가합니다. |

---

## 규칙 {#rules}

`validateCustomizationManifest`는 다음 모든 규칙을 적용합니다:

1. **코드가 아닌 데이터.** 어디에도 JavaScript, HTML, CSS를 쓸 수 없습니다. 모든 동적 값은 샌드박스된 **표현식**(`showIf`, `expr`) 또는 `{expression}` 부분이 있는 **템플릿**입니다.
   - **`==`와 `!=`**를 사용하세요. **`===`와 `!==`는 문법 오류입니다.** `==`는 엄격 비교이지만, `null`과 값이 없는 경우는 같은 것으로 취급합니다(`custom.x == null`은 `x`를 한 번도 설정하지 않았을 때 참입니다).
   - **메서드 호출은 없습니다.** `s.toLowerCase()`가 아니라 `lower(s)`를 쓰고, `list.map(...)`이 아니라 `map(list, x => x.id)`를 쓰세요. [기본 제공 함수](#built-in-functions)만 존재합니다.
2. **알 수 없는 키는 어디서나 오류입니다.** 검증기는 가장 가까운 올바른 키를 제안합니다(`unknown field "colour". Did you mean "color"?`).
3. **카탈로그에 있는 ID만 사용할 수 있습니다.** 화면 ID, 슬롯 이름, 섹션 ID, 표 ID, 기본 제공 열 ID, 아이콘, 위젯/입력/액션 유형, 함수는 [카탈로그](#catalogs)에 있는 것이어야 합니다. 오타는 조용히 무시되지 않고 오류가 됩니다.
4. **사용자 지정 필드를 선언한 다음 배치하세요.** 각 필드를 `objects.<objectType>.fields` 아래에 두고 `custom.<key>`로 읽습니다. 선언된 필드는 슬롯, 양식, 표 열 또는 액션이 사용하기 전까지 B1 Admin에서 **어디에도** 표시되지 않으므로, 편집되는 위치와 표시되는 위치에 모든 필드를 배치하세요. (`memberApp`은 별도입니다. 사람 필드를 B1 앱의 구성원 본인 프로필에 표시합니다.) 선언되지 않은 `custom.<key>`는 오류가 아니라 **경고**입니다. 다른 팩이 선언했을 수도 있기 때문입니다.
5. **필드 키는 영구적입니다.** `key`는 `/^[a-z][a-z0-9_]*$/`와 일치해야 합니다(예: `bg_check_status`). 값은 키로 저장되므로, 키의 이름을 바꾸면 기존 데이터가 고아가 됩니다. 대신 `label`을 바꾸세요.
6. **안전한 URL만 허용합니다.** `openUrl` 액션과 `link`/`image`의 `url` 템플릿은 **리터럴로 시작해야 합니다**: `https://<host>`, `mailto:`, `tel:` 또는 앱 내 `/path`. `http://`, `javascript:`, `data:`, `vbscript:`, `file:`, 프로토콜 상대 경로인 `//host`는 거부됩니다. 호스트는 리터럴로 적어야 합니다(`https://{custom.host}/`는 안 됩니다).
7. **외부 호스트는 허용 목록에 등록하세요.** 템플릿이 여는 모든 `https://` 호스트는 `allowedHosts`에 프로토콜, 경로, 와일드카드 없이 호스트 이름만 적어 등록해야 합니다(`"app.protectmyministry.com"`).
8. **URL의 모든 `{expression}`은 자동으로 URL 인코딩됩니다.** `a/b?c` 같은 값은 `a%2Fb%3Fc`가 되므로, 필드 데이터가 목적지를 바꿀 수 없습니다. URL 템플릿에서 값을 `urlEncode()`로 감싸지 마세요. 이중으로 인코딩됩니다.
9. **양식 안의 입력을 제외하면 모든 블록에 `type`이 있어야 합니다.** 양식 블록의 `fields` 안이나 **편집 화면** 슬롯에 직접 있을 때는 입력을 `{ "bind": "custom.key", "input": "select" }`처럼 쓸 수 있습니다. 그 밖의 곳에서는 입력이 `{ "type": "form", "fields": [...] }` 안에 있어야 합니다. 편집 화면에는 form 블록을 넣지 마세요. 편집 화면은 이미 양식을 가지고 있습니다.
10. **선택지.** `select`와 `multiSelect` 필드에는 `choices`가 필요합니다. `select`, `multiSelect`, `radio` 입력은, 선택지를 선언한 select 필드에 바인딩하지 않는 한 `choices`가 필요합니다.
11. **섹션 카드에는 ID가 필요합니다.** 섹션 슬롯(예: `person.overview`의 `summary.sections`)에 있는 카드는 `sections.order`가 `"custom:<id>"`로 배치할 수 있도록 `id`가 있어야 합니다.
12. **권한**은 `KNOWN_PERMISSIONS`에 있는 `"<Api>.<ContentType>.<Action>"` 문자열입니다(예: `"MembershipApi.People.Edit"`). `permissions`가 있는 블록은 그 권한을 모두 가진 사용자에게만 표시됩니다. 알 수 없는 권한은 아무도 가지고 있지 않으므로 경고입니다. `"MembershipApi.Domain.Admin"`은 로그인할 때 개별 권한으로 확장되며 사용자의 권한 목록에 나타나지 않으므로, 필요한 구체적인 권한을 사용하세요.
13. **올바른 `id`.** 팩의 `id`는 `/^[a-z0-9][a-z0-9-]*$/`와 일치해야 하며, `engine`은 `1`이어야 합니다.

---

## 최상위 매니페스트 (`CustomizationManifest`) {#top-level-manifest-customizationmanifest}

| 필드 | 필수 | 타입 | 설명 |
|---|---|---|---|
| `engine` | 예 | `1` | 엔진 버전(`CUSTOMIZATION_ENGINE_VERSION`). |
| `id` | 예 | `string` | 팩 슬러그, `/^[a-z0-9][a-z0-9-]*$/`. 팩의 모든 버전에서 같게 유지됩니다. |
| `name` | 예 | `string` | Settings → Customizations에 표시됩니다. |
| `description` | 아니요 | `string` | 팩이 하는 일. |
| `version` | 아니요 | `string` | 직접 붙이는 라벨(예: `"1.2.0"`). B1Admin도 게시된 모든 버전에 번호를 매깁니다. |
| `allowedHosts` | 아니요 | `string[]` | `https://` URL 템플릿이 열 수 있는 호스트 이름. |
| `objects` | 아니요 | `{ [objectType]: { fields: CustomFieldDefinition[] } }` | 객체 유형별 사용자 지정 필드. |
| `screens` | 아니요 | `{ [screenId]: ScreenCustomization }` | 화면별 슬롯 블록, 섹션 레이아웃, 필드 재정의, 사용자 지정 보기. |
| `tables` | 아니요 | `{ [tableId]: TableCustomization }` | 표별 열 변경. |
| `$schema` | 아니요 | `string` | 편집기용 JSON 스키마 URL. 엔진은 이를 무시합니다. |

---

## 사용자 지정 필드 (`objects`)

```json
"objects": {
  "fund": {
    "fields": [
      { "key": "gl_account_code", "label": "GL Account Code", "type": "text", "validation": { "pattern": "^[0-9]{4}-[0-9]{3}$", "message": "Use ####-###" } },
      { "key": "department", "label": "Department", "type": "select", "choices": ["General", { "value": "Missions", "color": "info" }] }
    ]
  }
}
```

| 필드 키 | 필수 | 설명 |
|---|---|---|
| `key` | 예 | 변하지 않는 슬러그, `/^[a-z][a-z0-9_]*$/`. 객체 유형마다 고유해야 합니다. |
| `label` | 예 | 필드가 나타나는 모든 곳에서 쓰이는 기본 레이블. |
| `type` | 예 | 아래 필드 유형 중 하나. |
| `choices` | `select` / `multiSelect` | 각 선택지는 `"Text"` 또는 `{ "value": "Stored", "label"?: "Shown", "color"?: "<color>" }` 중 하나입니다. 값은 고유해야 합니다. |
| `placeholder`, `helperText` | 아니요 | 입력 안내. |
| `defaultValue` | 아니요 | 새 기록의 초기 값. 타입과 일치해야 합니다. 불리언, 숫자, 선택지 값, 또는 `multiSelect`의 경우 배열입니다. |
| `required` | 아니요 | 편집 화면에서 필드를 반드시 입력해야 합니다. |
| `validation` | 아니요 | `{ min?, max?, minLength?, maxLength?, pattern?, message? }`. `pattern`은 슬래시 없이 최대 200자인 정규식 소스입니다. |
| `permissions` | 아니요 | `{ view?, edit? }`. 객체의 [기본 권한](#objects-and-native-fields)보다 엄격하며 API가 적용합니다. |
| `memberApp` | 아니요 | 사람 필드에만 사용합니다. `"view"`는 B1 앱에서 구성원 본인 프로필에 필드를 표시하고, `"edit"`는 구성원이 값도 변경할 수 있게 합니다. 교회에 디렉터리 승인 그룹이 있으면 그 그룹을 거칩니다. 이 설정이 없으면 직원만 필드를 볼 수 있습니다. `permissions` 설정과 관계없이 구성원은 자신의 값을 봅니다. `personRef`, `groupRef`, `fundRef`, `file` 필드에는 허용되지 않습니다. 자세한 내용은 [구성원에게 필드 보여 주기](./custom-fields.md#showing-a-field-to-members)를 참고하세요. |
| `sort` | 아니요 | 일반 필드 목록에서의 순서. |

**필드 유형:** `text`, `textarea`, `number`(정수), `decimal`, `currency`, `boolean`, `date`(저장 형식 `YYYY-MM-DD`), `dateTime`, `select`, `multiSelect`, `email`, `phone`, `url`, `rating`, `personRef` / `groupRef` / `fundRef`(기록 ID 저장), `file`.

**기존 사람 필드 유형**은 마이그레이션을 위해 이 유형으로 매핑됩니다(`LEGACY_PERSON_FIELD_TYPE_MAP`): `Textbox → text`, `Whole Number → number`, `Decimal → decimal`, `Date → date`, `Yes/No → boolean`, `Multiple Choice → select`.

**`validation.pattern`**은 JavaScript 정규식 소스입니다(슬래시나 플래그 없이, 최대 200자). 치명적인 백트래킹을 일으킬 수 있는 패턴은 거부됩니다. 반복 그룹 안에 또 다른 반복이나 `|`가 있는 경우로, `(a+)+`, `([a-z]+)*`, `(\w+\s?)+` 같은 것이 해당합니다. `^(\w+\s?)+$` 대신 `^\w+(\s\w+)*$`를 쓰세요.

팩을 게시하면 필드가 만들어지거나 업데이트됩니다. 필드는 팩이 배치한 곳에만 나타납니다([핵심 규칙](#핵심-규칙-json에서-정의한-필드는-자동으로-나타나지-않습니다) 참고). 팩에서 필드를 제거하면 그 필드는 보관됩니다. 저장된 값은 절대 삭제되지 않습니다.

---

## 화면 (`screens`)

```json
"screens": {
  "person.overview": {
    "sections": { "order": ["custom:safety", "attendance"], "hidden": ["deliveryProblems"], "labels": { "giving": "Donations" } },
    "slots": { "identity.badges": [ ... ], "summary.sections": [ ... ] },
    "customViews": [{ "id": "safety", "label": "Safety", "icon": "Shield", "blocks": [ ... ] }]
  },
  "person.edit": {
    "fieldOverrides": { "person.membershipStatus": { "label": "Status" } }
  }
}
```

- **`slots`**: 슬롯 이름을 블록 배열에 연결합니다. 매니페스트가 채우지 않은 슬롯은 아무것도 렌더링하지 않습니다. 모든 슬롯은 [화면, 슬롯, 섹션](#screens-slots-and-sections)을 참고하세요.
- **`sections`**: `order`는 표시할 순서대로 기본 제공 섹션 ID와 `custom:<cardId>` ID를 나열합니다. 나열하지 않은 섹션은 나열된 섹션 뒤에 기본 순서를 유지합니다. `hidden`은 섹션을 숨기고 `labels`는 이름을 바꿉니다. `person.overview`, `group.overview`, `dashboard`에만 섹션이 있으며, 다른 곳에서 `sections`를 쓰면 오류입니다.
- **`fieldOverrides`**(**편집 화면 전용**, 예: `person.edit`): 기본 필드 경로(`"person.membershipStatus"`) 또는 `"custom.<key>"`를 키로 사용합니다. 각 재정의는 `{ hidden?, required?, readOnly?, label?, placeholder?, helperText?, defaultValue?, showIf? }` 형태입니다. 필드는 숨김과 필수를 동시에 설정할 수 없습니다. 개요 화면에는 바꿀 기본 양식이 없으므로, 그곳에서 `fieldOverrides`를 쓰면 오류입니다.
- **`customViews`**: `?view=custom:<id>`에서 열리는 상세 페이지입니다. 각각 `{ id, label, icon?, permissions?, blocks }` 형태입니다. `person.overview`와 `group.overview`에서 사용할 수 있습니다.

**편집 화면**(`person.edit`, `person.create`, `group.edit`, `fund.edit`, `donation.edit`, `campaign.edit`, `task.edit`)은 슬롯 입력을 기본 양식 안에 넣으므로, 기본 양식과 함께 저장됩니다. 개요 화면에서는 `form` 블록, `inlineEdit` 블록 또는 양식이 들어 있는 `openModal` 액션으로 값을 수집하세요.

---

## 블록

모든 블록은 다음 **공통 키**를 받습니다:

| 키 | 설명 |
|---|---|
| `id` | 문자, 숫자, `-`, `_`. 화면 안에서 고유해야 합니다. `sections.order`가 배치하는 카드에 필요합니다. |
| `showIf` | 표현식. 참일 때만 블록이 렌더링됩니다. |
| `permissions` | `string[]`. 사용자가 이 권한을 모두 가지고 있어야 합니다. |
| `grid` | `{ xs?, sm?, md?, lg? }`, 각각 1–12(MUI Grid 열). |

### 표시 위젯

`{ "type": "<widget>", "bind": "<path>" }` 또는 `{ "type": "<widget>", "expr": "<expression>" }`. `bind`와 `expr` 중 정확히 하나가 필요합니다. `link`와 `image`는 `url`만 사용할 수 있습니다.

| 위젯 | 표시 내용 | 추가 키 |
|---|---|---|
| `text` | 일반 텍스트 | `variant`: `plain` \| `bold` \| `muted` \| `monospace`; `copyable` |
| `badge` | 색상이 있는 칩 | `colorMap`(값 → 색상), `defaultColor`, `variant`: `filled` \| `outlined` |
| `date` | 지역화된 날짜 | |
| `relativeDate` | "3일 전" / "2주 후" | |
| `age` | 날짜로부터 계산한 나이(년) | |
| `currency` | 금액 | |
| `number` | 서식이 적용된 숫자 | |
| `percent` | 백분율 포인트: `42`는 `42%`로 표시됩니다(0–1 비율이 아닙니다) | |
| `boolean` | 예 / 아니요 | `trueLabel`, `falseLabel` |
| `email` | `mailto:` 링크 | `copyable` |
| `phone` | `tel:` 링크 | `copyable` |
| `link` | 링크 | `url`(URL 템플릿) 또는 바인딩된 `url` 값; `target` |
| `tagList` | 배열이나 쉼표로 구분된 텍스트의 칩 | `colorMap`, `defaultColor`, `variant` |
| `rating` | 별점 | `max` |
| `progress` | 진행률 막대 | `max`(기본값 100) |
| `image` | 이미지 | `url` 또는 바인딩된 값. `expr`에서 가져온 이미지 주소는 앱 내 `/path` 또는 `allowedHosts`의 `https://` 호스트에서만 로드됩니다. |
| `markdown` | 렌더링된 Markdown(정화됨) | |
| `entityLink` | ID로 기록에 연결되는 링크 | `entityType`(필수) |

모든 위젯은 `label`(캡션으로, 또는 `keyValueGrid`에서는 키로 표시)과 `emptyText`(값이 비어 있을 때 표시)도 받습니다. `file` 필드는 업로드된 파일의 링크로 표시됩니다(기본 위젯은 `link`). `url` 템플릿 대신 `url` 사용자 지정 필드에 **바인딩된** `link`는 필드에 저장된 `https://` 주소를 엽니다. 호스트 허용 목록은 매니페스트에 작성된 URL 템플릿에만 적용되며, B1Admin은 실행 시 https가 아닌 값을 여전히 거부합니다.

**색상:** `default`, `primary`, `secondary`, `success`, `warning`, `error`, `info`.

### 레이아웃 블록

| 유형 | 키 | 비고 |
|---|---|---|
| `card` | `title`?, `subtitle`?(템플릿), `icon`?, `children` | 제목이 있는 카드. 섹션 슬롯에서는 `id`를 지정하세요. |
| `grid` | `spacing`?, `children` | 하위 요소는 각자의 `grid` 범위를 사용합니다. |
| `stack` | `direction`?(`row` \| `column`), `spacing`?, `children` | |
| `keyValueGrid` | `columns`?(1–4), `items` | `items`에는 표시 위젯이 들어갑니다. 각 항목의 `label`이 키가 됩니다. |
| `stat` | `label`, `bind` \| `expr`, `display`?, `icon`?, `color`?, `helperText`? | KPI 타일. |
| `alert` | `severity`(`success` \| `info` \| `warning` \| `error`), `title`?, `text` | `title`과 `text`는 템플릿입니다. |
| `divider` | `label`? | |

### 상호작용 블록

| 유형 | 키 | 비고 |
|---|---|---|
| `action` | [액션](#actions-links--buttons) 참고. | 버튼 또는 링크. |
| `actionGroup` | `label`?, `variant`?(`buttons` \| `menu`), `icon`?, `actions` | 버튼 줄 또는 메뉴. |
| `form` | `title`?, `submitLabel`?, `fields` | 현재 기록의 바인딩된 값을 저장하는 인라인 양식. `fields`에는 입력만 들어갈 수 있습니다. |
| `inlineEdit` | `bind`, `input`?, `label`?, `display`?, `choices`?, `validation`?, `colorMap`?, `defaultColor`?, `emptyText`? | 값 하나를 연필 버튼과 함께 보여 주며, 제자리에서 편집할 수 있습니다. |

### 입력

`form.fields` 또는 편집 화면 슬롯 안의 `{ "bind": "custom.key", "input": "<input>" }`. 명시적인 입력 블록에는 `{ "type": "input", ... }`를 쓰세요.

| 키 | 설명 |
|---|---|
| `input` | 아래 입력 유형 중 하나. `bind`가 팩에서 선언한 필드나 기본 필드를 가리키면 생략할 수 있으며, 이때 필드 유형에 따라 기본값이 정해집니다(`boolean` → `switch`, `select` → `select`, `date` → `date`, `personRef` → `personLookup`, ... `DEFAULT_INPUT_FOR_FIELD_TYPE` 참고). `heading`, `divider`, `infoText`와 선언되지 않은 필드에는 필요합니다. |
| `bind` | 입력이 편집하는 값 경로: `custom.<key>` 또는 `person.contactInfo.email`처럼 편집 가능한 기본 필드. `heading`, `divider`, `infoText`에서는 사용하지 않습니다. 읽기 전용 기본 필드는 바인딩할 수 없습니다. |
| `label`, `placeholder`, `helperText`, `choices`, `validation`, `required`, `defaultValue` | 기본값은 바인딩된 필드의 정의를 따릅니다. |
| `readOnly`, `showIf`, `permissions`, `grid` | |
| `text` | `heading`과 `infoText`의 템플릿, 또는 `consentCheckbox`의 전체 동의 문구(짧은 `label`과 별개). |
| `min`, `max`, `step` | `number`, `slider`, `rating`에 사용합니다. |

**입력 유형:** `text`, `textarea`, `number`, `decimal`, `currency`, `email`, `phone`, `url`, `markdown`, `select`, `multiSelect`, `radio`, `checkbox`, `switch`, `yesNo`, `consentCheckbox`, `date`, `dateTime`, `rating`, `slider`, `color`, `file`, `campusSelect`, `personLookup`, `groupLookup`, `fundLookup`, 그리고 레이아웃 전용인 `heading`, `divider`, `infoText`.

필드 유형에 맞지 않는 입력은 경고입니다. 예를 들어 `boolean` 필드에 바인딩된 `date` 입력이 여기에 해당합니다. 불리언은 `switch`, `checkbox`, `yesNo`, `consentCheckbox`, `select`, `radio`를 사용할 수 있습니다. `personRef` 필드는 `personLookup`, `groupRef`는 `groupLookup`, `fundRef`는 `fundLookup`을 사용합니다.

---

## 액션 (링크와 버튼) {#actions-links--buttons}

```json
{
  "type": "action",
  "label": "View Background Check",
  "icon": "VerifiedUser",
  "variant": "outlined",
  "color": "primary",
  "action": "openUrl",
  "url": "https://app.protectmyministry.com/applicants/{custom.pmm_applicant_id}",
  "target": "_blank",
  "showIf": "isNotEmpty(custom.pmm_applicant_id)",
  "permissions": ["MembershipApi.People.View"],
  "confirm": { "title": "Leave B1Admin?", "message": "Open {person.name.display} in PMM?", "confirmLabel": "Open" }
}
```

| `action` | 필수 키 | 동작 |
|---|---|---|
| `openUrl` | `url` | URL 템플릿을 채우고(모든 `{expr}`는 URL 인코딩됨), `isSafeActionUrl`로 검사한 다음 엽니다. `target`은 `_blank`(`rel="noopener noreferrer"`와 함께 열림) 또는 `_self`입니다. |
| `navigate` | `to` | 단일 `/`로 시작하는 경로 템플릿으로 앱 내 이동, 예: `"/people/{person.id}?view=custom:safety"`. |
| `copyToClipboard` | `text` | 채워진 템플릿을 복사하고 확인 메시지를 표시합니다. |
| `openModal` | `modal: { title, maxWidth?, blocks }` | `form`을 포함한 임의의 블록으로 대화 상자를 엽니다. |
| `startWorkflow` | `workflowId` | 현재 사람을 워크플로에 등록합니다. 사람 화면과 표에서만 작동합니다. |
| `triggerWebhook` | `webhookKey` | 현재 기록과 함께 `customization.action` 이벤트를, ID 또는 이름이 `webhookKey`인 웹훅으로 보냅니다(**Settings → Developer → Webhooks**). 서버를 거쳐 실행되므로 비밀 값이 브라우저에 전달되지 않습니다. 기록이 필요하므로 `dashboard`에서는 허용되지 않습니다. |

그 밖의 키: `variant`(`contained` \| `outlined` \| `text` \| `link` \| `icon`; `icon`은 `icon` 키가 필요함), `color`(`primary` \| `secondary` \| `success` \| `warning` \| `error` \| `info` \| `inherit`), `icon`([아이콘](#icons) 중에서), `confirm`(`{ title, message, confirmLabel? }`, 여기서 `message`는 템플릿). 다른 액션 유형에 속한 키는 오류입니다. 예: `openUrl`에 `to`를 쓰는 경우.

**URL 규칙:**

| URL 시작 | 허용 여부 |
|---|---|
| `https://<literal host>` | 예, 호스트가 `allowedHosts`에 있는 경우 |
| `mailto:`, `tel:` | 예 |
| `/path`(앱 내) | 예 |
| `{expression}`(리터럴 접두사 없음) | 아니요. 목적지를 확인할 수 없습니다. |
| `https://{expression}` | 아니요. 호스트는 리터럴이어야 합니다. |
| `http://`, `//host`, `javascript:`, `data:`, `vbscript:`, `file:`, 그 밖의 모든 것 | 아니요 |
| `\`를 포함한 모든 것(예: `/\evil.com`, `/foo\bar`) | 아니요. 브라우저는 `\`를 `/`로 읽습니다. |
| `https://user:pass@host` | 아니요 |

---

## 표 (`tables`)

```json
"tables": {
  "funds.list": {
    "mode": "patch",
    "columns": [
      { "id": "glCode", "label": "GL Code", "bind": "custom.gl_account_code", "after": "name", "sortable": true },
      { "id": "restricted", "label": "Restricted", "bind": "custom.restricted_fund", "display": "boolean", "after": "glCode" },
      { "id": "taxDeductible", "label": "Tax Status" }
    ],
    "defaultSort": { "column": "name", "direction": "asc" },
    "rowActions": [
      { "type": "action", "label": "Ledger", "icon": "Receipt", "variant": "icon", "action": "navigate", "to": "/donations/funds/{row.id}" }
    ]
  }
}
```

- **`mode: "patch"`**(기본값)은 기본 제공 열을 유지합니다. **기본 제공 열 ID**를 나열하면 `label`, `display`, `width`, `align`, `sortable`, `hidden`을 재정의하거나 열을 옮길 수 있습니다. `bind` 또는 `expr`과 함께 **새 ID**를 나열하면 열을 추가합니다. 새 열은 `before`/`after`로 위치를 지정하지 않는 한 끝의 시스템 열(`edit`, `actions`, `deleteOption`) 앞에 추가됩니다. 이동은 목록 순서대로 실행되며, 목록 뒤쪽에 추가되는 열을 참조할 수 있습니다.
- **`mode: "replace"`**는 나열한 열만 나열한 순서대로 표시합니다. 나열한 기본 제공 ID는 기본 렌더링을 유지합니다. `before`와 `after`는 무시됩니다.
- **열 키:** `id`, `label`, `bind` | `expr`, `display`(모든 표시 위젯; 기본값은 바인딩된 필드의 위젯이므로, 바인딩된 `select`는 `badge`, 바인딩된 `boolean`은 `boolean`이 됩니다), `colorMap` / `defaultColor`(`badge` / `tagList`), `url` + `target`(`link`), `trueLabel` / `falseLabel`(`boolean`), `max`(`rating` / `progress`), `entityType`(`entityLink`), `width`(픽셀 또는 `"120px"`, `"15%"` 같은 CSS 길이), `align`(`left` \| `center` \| `right`), `sortable`, `hidden`(완전히 제거됨), `defaultVisible`(`false`이면 열 선택기에 있지만 기본적으로 꺼져 있습니다), `before` / `after`, `permissions`, `exportable`(CSV 내보내기에 포함; 기본값 true).
- **행 범위:** `row`(및 객체 이름, 예: `person`, 같은 기록을 가리킴), `custom`(행의 사용자 지정 값), `user`, `church`.
- 사용자는 여전히 열을 직접 표시하거나 숨길 수 있습니다. **Reset to church default**(교회 기본값으로 재설정)를 누르면 매니페스트의 레이아웃으로 돌아갑니다.

---

## 표현식과 템플릿

### 사용 가능한 이름

| 위치 | 이름 |
|---|---|
| 기록이 있는 화면(예: `person.overview`) | `<objectType>`(예: `person`), `custom`, `user`, `church` |
| `dashboard` | `user`, `church` |
| 표(열, `rowActions`) | `row`, `<objectType>`, `custom`, `user`, `church` |

`user`는 로그인한 사용자입니다(`user.id`, `user.firstName`, `user.lastName`, `user.email`, `user.personId`). `church`는 현재 교회입니다(`church.id`, `church.name`, `church.subDomain`). 알 수 없는 이름을 읽으면 오류입니다. 알 수 없는 기본 경로(예: `person.contactInfo.emial`)를 읽으면 경고입니다.

### 문법

- 리터럴: `'text'`, `"text"`, `12`, `1.5`, `true`, `false`, `null`, 배열 `[a, ...b]`, 객체 `{ a: 1, ...c }`.
- 경로: `person.name.first`, `custom.bg_check_status`, `row['id']`, `items[0]`.
- 연산자: `!`, 단항 `-`, `*`, `/`, `%`, `+`(숫자를 더하고, 그 밖에는 텍스트를 연결), `-`, `<`, `>`, `<=`, `>=`, `==`, `!=`, `&&`, `||`, `??`, `? :`, 괄호. `<`, `>`, `<=`, `>=`는 한쪽이라도 비어 있으면(`null`, 값 없음, `''`) `false`입니다. 따라서 `age(person.birthDate) < 18`은 생년월일이 없는 사람에게 false입니다.
- 람다: `x => x.id`, `(x, i) => i`. `map`, `filter`, `find`의 인수로만 작동합니다.
- 허용되지 않음: `===`, `!==`, `=`, 메서드 호출, `__proto__`, `prototype`, `constructor`. 표현식은 중첩 200단계, 2,000자로 제한됩니다.
- 모든 평가에는 예산이 있습니다: 10,000 단계, 실행 시 200단계 중첩(람다를 통한 재귀 포함), 생성된 텍스트 50,000자, 5,000개 항목의 목록. 예산을 초과한 표현식은 실패하며, 이때 화면을 멈추는 대신 `showIf` 블록을 숨깁니다.

### 템플릿

텍스트 속성은 중괄호로 표현식을 넣습니다: `"Last cleared on {formatDate(custom.bg_check_date)}."`. 다음 속성은 템플릿입니다: alert의 `title`과 `text`, card의 `title`과 `subtitle`, stat의 `helperText`, `heading` / `infoText` / `copyToClipboard`의 `text`, modal의 `title`, confirm의 `message`, `url`, `to`. 값이 없으면 빈 텍스트로 렌더링됩니다. `url`과 `to`에서는 모든 값이 URL 인코딩됩니다.

### 기본 제공 함수 {#built-in-functions}

| 함수 | 설명 |
|---|---|
| `daysSince(date)` | `date`부터 오늘까지의 일수(정수). 비어 있으면 `null`. |
| `daysUntil(date)` | 오늘부터 `date`까지의 일수(정수). |
| `age(date)` | `date`부터 지금까지의 나이(정수 년), 예: `age(person.birthDate)`. 비어 있거나, 잘못되었거나, 미래이면 `null`. |
| `yearsSince(date)` | `date` 이후 경과한 연 단위(정수), 예: `yearsSince(custom.baptism_date)`. 비어 있으면 `null`이며, 미래 날짜는 음수입니다. |
| `today()` | 오늘 현지 날짜를 `'YYYY-MM-DD'` 형식으로. |
| `formatDate(date, format?)` | `short`(기본값), `long`, `iso`, `monthDay`, `monthYear` 또는 `dateTime`. `YYYY-MM-DD` 값(및 API의 UTC 자정 형식 `YYYY-MM-DDT00:00:00.000Z`)은 현지 날짜로 취급되므로 날짜가 하루 밀리지 않습니다. |
| `formatCurrency(amount, code?)` | 예: `$1,234.50`(기본값 `USD`). |
| `formatNumber(n, decimals?)` | 예: `1,234`. |
| `lower(s)`, `upper(s)`, `trim(s)` | 텍스트의 대소문자와 공백. |
| `concat(a, b, ...)` | 이어 붙인 텍스트. 첫 번째 인수가 배열이면 하나로 합쳐진 배열을 반환합니다. |
| `coalesce(a, b, ...)` | `null`, 값 없음, `''`가 아닌 첫 번째 값. |
| `includes(listOrText, value)` | 포함 여부 또는 부분 문자열 검사. |
| `len(v)` | 목록이나 텍스트의 길이, 또는 객체의 키 개수. 목록 함수는 원시 multiSelect 값 `'["a","b"]'`처럼 JSON으로 인코딩된 목록도 받습니다. |
| `map(list, x => ...)`, `filter(list, x => ...)`, `find(list, x => ...)` | 목록 도우미. `find`는 일치하는 항목이 없으면 `null`을 반환합니다. |
| `join(list, sep?)`, `split(text, sep?)` | 기본 구분자는 `join`이 `', '`, `split`이 `','`입니다(각 부분의 공백은 제거됩니다). |
| `replace(text, search, replacement)` | 모든 일치 항목을 바꿉니다. 정규식이 아닌 일반 텍스트입니다. |
| `startsWith(text, prefix)`, `endsWith(text, suffix)` | |
| `abs(n)`, `round(n, decimals?)`, `min(...)`, `max(...)` | `min`과 `max`는 목록도 받습니다. |
| `toNumber(v)`, `toString(v)` | `toNumber`는 값이 숫자가 아니면 `null`을 반환합니다. `toString`은 `null`을 `''`로 바꿉니다. |
| `urlEncode(v)` | `encodeURIComponent`. URL 템플릿 안에서는 필요하지 않습니다. |
| `isEmpty(v)`, `isNotEmpty(v)` | 비어 있음은 `null`, 값 없음, 공백 텍스트, `[]`, `{}`를 뜻합니다. |

### 자주 쓰는 패턴

```text
isNotEmpty(custom.pmm_applicant_id)
custom.bg_check_status == 'Cleared' && daysSince(custom.bg_check_date) > 700
includes(['High', 'Urgent'], custom.care_priority)
coalesce(person.name.nick, person.name.first) + ' ' + person.name.last
custom.restricted_fund ? 'Restricted' : 'Unrestricted'
```

---

## 팩 결합하기

교회는 여러 팩을 켤 수 있습니다. 예를 들어 *Background Checks*(배경 조사), *Accounting GL Codes*(회계 GL 코드), 교회 고유의 재정의 팩을 함께 쓸 수 있습니다. `mergeCustomizationManifests`는 저장된 순서대로 팩을 합치며, 충돌이 있으면 뒤의 팩이 우선합니다:

- `allowedHosts`는 합쳐집니다(합집합).
- **필드**는 `key`로 병합되며, 뒤의 정의가 앞의 정의를 대체합니다.
- **슬롯**은 이어 붙입니다. 각 팩의 블록이 뒤에 추가됩니다.
- **`sections`**: 뒤의 `order`가 앞의 것을 대체하고, `hidden` 목록은 합쳐지며, `labels`는 병합됩니다.
- **`fieldOverrides`**는 속성별로 병합됩니다.
- **`customViews`**는 `id`로 병합됩니다.
- `patch` 모드의 **표**는 열 단위로 합쳐지므로, 뒤의 팩이 앞의 팩이 추가한 열을 숨기거나 옮길 수 있습니다. 뒤의 `replace` 표는 앞의 열을 버립니다. `defaultSort`는 마지막으로 지정된 값을 사용합니다. `rowActions`는 누적되며 `id`로 대체됩니다.

---

## 카탈로그 {#catalogs}

### 객체와 기본 필드 {#objects-and-native-fields}

| 객체 유형 | 레이블 | 기본 보기 / 편집 권한 | 기본 필드 (`*` = 읽기 전용) |
|---|---|---|---|
| `person` | 사람 | `MembershipApi.People.View` / `MembershipApi.People.Edit` | `person.id`*, `person.name.display`*, `person.name.first`, `person.name.middle`, `person.name.last`, `person.name.nick`, `person.name.prefix`, `person.name.suffix`, `person.contactInfo.email`, `person.contactInfo.workEmail`, `person.contactInfo.mobilePhone`, `person.contactInfo.homePhone`, `person.contactInfo.workPhone`, `person.contactInfo.address1`, `person.contactInfo.address2`, `person.contactInfo.city`, `person.contactInfo.state`, `person.contactInfo.zip`, `person.membershipStatus`, `person.gender`, `person.birthDate`, `person.maritalStatus`, `person.anniversary`, `person.photo`*, `person.householdId`*, `person.householdRole`, `person.campusId`, `person.school`, `person.grade`, `person.graduationDate`, `person.employer`, `person.nametagNotes`, `person.donorNumber`, `person.inactiveReason`, `person.inactiveDate`, `person.optedOut`, `person.child`*, `person.dateAdded`*, `person.userId`* |
| `household` | 가족 | `MembershipApi.People.View` / `MembershipApi.People.Edit` | `household.id`*, `household.name` |
| `group` | 그룹 | `MembershipApi.People.View` / `MembershipApi.Groups.Edit` | `group.id`*, `group.name`, `group.categoryName`, `group.memberCount`*, `group.about`, `group.photoUrl`, `group.tags`, `group.meetingTime`, `group.meetingLocation`, `group.campusId`, `group.joinPolicy`, `group.trackAttendance`, `group.parentPickup`, `group.printNametag`, `group.capacity`, `group.minGrade`, `group.maxGrade`, `group.archived`*, `group.confidential`, `group.slug` |
| `groupMember` | 그룹 구성원 | `MembershipApi.Group Members.View` / `MembershipApi.Group Members.Edit` | `groupMember.id`*, `groupMember.personId`*, `groupMember.groupId`*, `groupMember.leader`, `groupMember.joinDate`, `groupMember.person.name.display`*, `groupMember.person.contactInfo.email`*, `groupMember.person.contactInfo.mobilePhone`* |
| `fund` | 펀드 | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `fund.id`*, `fund.name`, `fund.description`, `fund.taxDeductible`, `fund.visible` |
| `donation` | 기부 | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `donation.id`*, `donation.batchId`*, `donation.personId`, `donation.donationDate`, `donation.amount`, `donation.currency`, `donation.method`, `donation.methodDetails`, `donation.notes`, `donation.memo`, `donation.status`*, `donation.person.name.display`* |
| `donationBatch` | 기부 배치 | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `donationBatch.id`*, `donationBatch.name`, `donationBatch.batchDate`, `donationBatch.status`, `donationBatch.closedDate`*, `donationBatch.donationCount`*, `donationBatch.totalAmount`* |
| `campaign` | 캠페인 | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `campaign.id`*, `campaign.fundId`, `campaign.name`, `campaign.description`, `campaign.goalAmount`, `campaign.startDate`, `campaign.endDate`, `campaign.showPublic`, `campaign.allowSelfPledge` |
| `event` | 이벤트 | `ContentApi.Content.Edit` / `ContentApi.Content.Edit` | `event.id`*, `event.groupId`*, `event.title`, `event.description`, `event.start`, `event.end`, `event.allDay`, `event.visibility`, `event.registrationEnabled`, `event.capacity`, `event.waitlistEnabled`, `event.registrationOpenDate`, `event.registrationCloseDate`, `event.tags`, `event.photoUrl` |
| `plan` | 계획 | `MembershipApi.Plans.Edit` / `MembershipApi.Plans.Edit` | `plan.id`*, `plan.name`, `plan.ministryId`*, `plan.campusId`, `plan.serviceDate`, `plan.notes`, `plan.signupDeadlineHours`, `plan.showVolunteerNames` |
| `task` | 할 일 | `DoingApi.Tasks.View` / `DoingApi.Tasks.Edit` | `task.id`*, `task.taskNumber`*, `task.taskType`*, `task.title`, `task.status`, `task.dateCreated`*, `task.dateClosed`*, `task.dueDate`, `task.associatedWithType`*, `task.associatedWithId`*, `task.associatedWithLabel`*, `task.assignedToType`*, `task.assignedToId`*, `task.assignedToLabel`*, `task.createdByLabel`* |
| `song` | 곡 | `MembershipApi.Plans.Edit` / `ContentApi.Content.Edit` | `song.id`*, `song.title`, `song.artist`, `song.album`, `song.language`, `song.releaseDate`, `song.seconds`, `song.thumbnail` |
| `campus` | 캠퍼스 | `MembershipApi.People.View` / `MembershipApi.Settings.Edit` | `campus.id`*, `campus.name`, `campus.address1`, `campus.address2`, `campus.city`, `campus.state`, `campus.zip`, `campus.timezone`, `campus.website` |

### 화면, 슬롯, 섹션 {#screens-slots-and-sections}

| 화면 ID | 화면 | 기록 | 편집 화면 | 슬롯 | 기본 제공 섹션 |
|---|---|---|---|---|---|
| `person.overview` | 사람 기록 | `person` | 아니요 | `identity.header` — 신원 카드의 사람 이름 아래<br />`identity.badges` — 신원 카드의 회원 상태 옆 칩<br />`identity.details` — 신원 카드의 연락처 세부 정보에 추가되는 행<br />`identity.actions` — 신원 카드 하단의 버튼<br />`summary.top` — 요약 카드 위(알림, 배너)<br />`summary.sections` (섹션 슬롯) — 요약 섹션 사이의 카드. 각 카드에 ID를 지정하면 `custom:<id>`로 순서를 정할 수 있습니다<br />`summary.bottom` — 요약 카드 아래 | `attendance`, `giving`, `groups`, `notes`, `deliveryProblems`, `documents`, `forms`, `requests`, `tasks`<br />`customViews` 지원 |
| `person.edit` | 사람 편집 | `person` | 예 | `before.name` — 이름 필드 위 입력<br />`after.contact` — 연락처 필드 뒤 입력<br />`after.demographics` — 회원 상태, 생년월일, 성별 및 기타 인구통계 뒤 입력<br />`custom.sections` — 양식 끝에 추가되는 입력 카드<br />`actions` — 저장 / 취소 옆 버튼 | — |
| `person.create` | 사람 추가 | `person` | 예 | `fields.extra` — 기본 제공 이름 및 이메일 필드 뒤 입력 | — |
| `person.giving` | 사람 헌금 | `person` | 아니요 | `header.actions` — 헌금 헤더의 버튼<br />`summary.top` — 기부 목록 위<br />`summary.bottom` — 기부 목록 아래 | — |
| `group.overview` | 그룹 기록 | `group` | 아니요 | `header.badges` — 기록 제목 옆 칩<br />`header.actions` — 기록 헤더의 버튼<br />`overview.top` — 그룹 개요 위<br />`overview.sections` (섹션 슬롯) — 개요 섹션 사이의 카드. 각 카드에 ID를 지정하면 `custom:<id>`로 순서를 정할 수 있습니다<br />`overview.bottom` — 그룹 개요 아래 | `members`, `sessions`, `calendar`, `health`, `notes`<br />`customViews` 지원 |
| `group.edit` | 그룹 편집 | `group` | 예 | `fields.extra` — 기본 제공 그룹 필드 뒤 입력<br />`custom.sections` — 양식 끝에 추가되는 입력 카드 | — |
| `fund.overview` | 펀드 기록 | `fund` | 아니요 | `header.badges` — 기록 제목 옆 칩<br />`header.actions` — 기록 헤더의 버튼<br />`overview.top` — 펀드 기부 위<br />`overview.details` — 펀드 이름 아래의 키/값 세부 정보<br />`overview.bottom` — 펀드 기부 아래 | — |
| `fund.edit` | 펀드 편집 | `fund` | 예 | `fields.extra` — 기본 제공 펀드 필드 뒤 입력 | — |
| `donationBatch.overview` | 기부 배치 | `donationBatch` | 아니요 | `header.actions` — 배치 헤더의 버튼<br />`summary.top` — 배치의 기부 위<br />`summary.bottom` — 배치의 기부 아래 | — |
| `donation.edit` | 기부 편집 | `donation` | 예 | `fields.extra` — 기본 제공 기부 필드 뒤 입력 | — |
| `campaign.overview` | 캠페인 기록 | `campaign` | 아니요 | `header.badges` — 기록 제목 옆 칩<br />`header.actions` — 기록 헤더의 버튼<br />`overview.top` — 약정 진행률 위<br />`overview.bottom` — 약정 진행률 아래 | — |
| `campaign.edit` | 캠페인 편집 | `campaign` | 예 | `fields.extra` — 기본 제공 캠페인 필드 뒤 입력 | — |
| `plan.overview` | 예배 계획 | `plan` | 아니요 | `header.badges` — 기록 제목 옆 칩<br />`header.actions` — 기록 헤더의 버튼<br />`overview.top` — 계획의 항목 및 팀 위<br />`overview.bottom` — 계획의 항목 및 팀 아래 | — |
| `task.overview` | 할 일 | `task` | 아니요 | `header.badges` — 기록 제목 옆 칩<br />`header.actions` — 기록 헤더의 버튼<br />`details.extra` — 할 일 세부 정보에 추가되는 행<br />`overview.bottom` — 할 일 대화 아래 | — |
| `task.edit` | 할 일 편집 | `task` | 예 | `fields.extra` — 기본 제공 할 일 필드 뒤 입력 | — |
| `dashboard` | 대시보드 | — | 아니요 | `top` — 대시보드 카드 위<br />`sections` (섹션 슬롯) — 대시보드 카드 사이의 카드. 각 카드에 ID를 지정하면 `custom:<id>`로 순서를 정할 수 있습니다<br />`bottom` — 대시보드 카드 아래 | `plans`, `tasks`, `groups` |
| `event.overview` | 이벤트 | `event` | 아니요 | `header.actions` — 이벤트 헤더의 버튼<br />`details.extra` — 이벤트 세부 정보에 추가되는 행<br />`overview.bottom` — 이벤트 세부 정보 아래 | — |
| `registrations.overview` | 이벤트 등록 | `event` | 아니요 | `header.actions` — 등록 헤더의 버튼<br />`summary.top` — 등록 목록 위<br />`summary.bottom` — 등록 목록 아래 | — |

기본 제공 섹션(또는 섹션 슬롯)이 있는 화면만 `sections`를 받습니다. 그 밖의 화면에서는 조용히 무시되지 않고 오류가 됩니다.

### 표 {#tables}

| 표 ID | 표 | 행 | 기본 제공 열 ID |
|---|---|---|---|
| `people.directory` | 사람 디렉터리 | `person` | `photo`, `displayName`, `lastName`, `firstName`, `middleName`, `address`, `city`, `state`, `zip`, `email`, `phone`, `birthDate`, `birthDay`, `age`, `gender`, `grade`, `school`, `membershipStatus`, `donorNumber`, `campus`, `maritalStatus`, `anniversary`, `nametagNotes`, `dateAdded`, `deleteOption` |
| `groups.list` | 그룹 목록 | `group` | `name`, `memberCount`, `actions` |
| `group.members` | 그룹 구성원 | `groupMember` | `photo`, `name`, `leader`, `email`, `phone`, `actions` |
| `funds.list` | 펀드 목록 | `fund` | `name`, `taxDeductible`, `edit` |
| `fund.donations` | 펀드 기부 | `donation` | `date`, `donor`, `batch`, `amount` |
| `donations.batches` | 기부 배치 목록 | `donationBatch` | `name`, `batchDate`, `donationCount`, `totalAmount`, `status`, `edit` |
| `donations.batchItems` | 배치 기부 | `donation` | `donor`, `date`, `method`, `memo`, `notes`, `amount`, `edit` |
| `person.donations` | 사람 기부 | `donation` | `date`, `batch`, `method`, `fund`, `notes`, `amount` |
| `campaigns.list` | 캠페인 목록 | `campaign` | `name`, `fund`, `startDate`, `goal`, `pledged`, `given`, `progress`, `edit` |
| `tasks.list` | 할 일 목록 | `task` | `title`, `associatedWith`, `assignedTo`, `opened`, `status` |
| `plans.list` | 예배 계획 목록 | `plan` | `name`, `serviceDate`, `serviceOrder`, `actions` |
| `registrations.list` | 이벤트 등록 목록 | `event` | `name`, `email`, `status`, `registeredDate`, `actions` |


### 아이콘 {#icons}

`Add`, `Assignment`, `AttachMoney`, `AutoAwesome`, `Badge`, `Block`, `Bolt`, `Bookmark`, `Cake`, `CalendarMonth`, `Call`, `Campaign`, `CheckCircle`, `ChildCare`, `Church`, `Close`, `Cloud`, `ContentCopy`, `CreditCard`, `Delete`, `Description`, `Download`, `Edit`, `Email`, `Error`, `Event`, `Favorite`, `Flag`, `Folder`, `Group`, `Groups`, `Handshake`, `Help`, `History`, `Home`, `Info`, `Label`, `Launch`, `Link`, `LocalHospital`, `LocationOn`, `Lock`, `MenuBook`, `Message`, `MusicNote`, `Notes`, `Notifications`, `OpenInNew`, `People`, `Person`, `Phone`, `Print`, `Receipt`, `Schedule`, `School`, `Search`, `Security`, `Send`, `Settings`, `Share`, `Shield`, `Star`, `Sync`, `Task`, `ThumbUp`, `Upload`, `VerifiedUser`, `Visibility`, `VolunteerActivism`, `Warning`, `Webhook`, `Work`

---

## 검증과 테스트

게시하기 전에(또는 AI가 작성한 JSON을 관리자에게 넘기기 전에) 검증하세요. 모든 **오류**(게시가 차단됨)와 모든 **경고**를 수정하세요.

```bash
# CLI (installed with the package)
npx churchapps-customizations validate my-pack.json            # human-readable, exits 1 on errors
npx churchapps-customizations validate my-pack.json --strict   # also fails on warnings
npx churchapps-customizations validate my-pack.json --json     # full result + impact summary
```

```ts
import { validateCustomizationManifest, summarizeManifestImpact } from "@churchapps/customizations";

const result = validateCustomizationManifest(JSON.parse(text));
// { valid, errors: [{ path, message, severity }], warnings: [...] }
for (const e of result.errors) console.log(`${e.path}: ${e.message}`);
// e.g. screens['person.overview'].slots['identity.actions'][0].url: host "evil.com" isn't in allowedHosts; add "evil.com" to the manifest's "allowedHosts"

console.log(summarizeManifestImpact(manifest, previousVersion).summaryLines);
// ["+3 custom fields on Person", "Customizes Person record (10 blocks in 4 slots, section layout)", "People directory table: +2 columns", ...]
```
