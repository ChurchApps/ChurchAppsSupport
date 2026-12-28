---
title: "사역, 팀, 계획 유형"
description: "B1 Admin에서 봉사 영역을 설정하세요. 사역을 만들고, 봉사 팀과 리더를 추가하고, 계획 유형을 만들고 편집하며, 첫 계획을 만들기 전에 콘텐츠 제공자를 연결합니다."
---

# 사역, 팀, 계획 유형

<div class="article-intro">

봉사 영역의 모든 것은 세 가지 기본 요소에 바탕을 둡니다. **사역**은 예배, 어린이 등과 같은 부서이며, 그 안에 계획 유형, 팀, 콘텐츠 제공자를 둡니다. **봉사 팀**은 사역 안에서 자원봉사자를 묶은 그룹으로, 포지션을 채울 때 이 팀에서 사람을 뽑습니다. **계획 유형**은 사역 안에서 반복되는 예배 종류로, "일요일 오전 9시"나 "초등부"처럼 계획들을 담고 있습니다. 이 요소들을 한 번 설정해 두면 매주의 계획이 그 위에서 만들어집니다.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- 자원봉사자를 [사람 목록](../people/adding-people.md)에 추가하세요
- 사역과 팀을 만들려면 **Edit Groups** 권한이 필요합니다([역할 및 권한](../settings/roles-permissions.md) 참조). 사역과 팀은 내부적으로 그룹입니다.
- 계획 유형을 만들려면 **Plans Edit** 권한이 있거나 해당 사역의 리더여야 합니다.

</div>

## 봉사 페이지 {#the-serving-page}

[점프 메뉴](../introduction.md#getting-around-with-the-jump-menu)(B1 Admin 왼쪽 상단의 검색창)를 열고 **Serving**(봉사)을 펼친 다음 **Plans**(계획)를 클릭하세요. 페이지는 사역별로 구성되어 있습니다.

- 사역은 상단에 탭으로 나타납니다. 탭을 클릭하면 그 사역에서 작업할 수 있으며, 사역 이름이 페이지 제목이 됩니다.
- 관리자라면 **Mine**(내 사역) / **All**(전체) 전환 버튼이 보이는 탭을 정합니다. **Mine**은 내가 속한 사역과 구성원이 아직 없는 사역을 보여 주고, **All**은 모든 사역을 보여 줍니다. 구성원이 아닌 사역을 고른 뒤 **Mine**으로 돌아가면 페이지에 *"Your ministries are hidden because you're not a member. Choose "All" above to see them."*(구성원이 아니어서 사역이 숨겨져 있습니다. 위에서 "All"을 선택하면 볼 수 있습니다.)라고 표시됩니다.
- 교회에 사역이 여섯 개를 넘으면 **Find a ministry**(사역 찾기) 상자가 나타나 이름으로 탭을 걸러 볼 수 있습니다.
- 선택한 사역에는 카드 세 개가 있습니다. **Plan Types**(계획 유형)와 **Serving Teams**(봉사 팀)가 나란히 있고, 그 아래에 **Content Providers**(콘텐츠 제공자)가 있습니다. **Content Providers** 카드는 **Plans Edit** 권한이 있는 사람에게만 표시됩니다.

관리자가 아닌 직원은 자신이 속한 사역만 봅니다. 사역의 리더는 Plans Edit 권한이 없어도 해당 사역의 계획 유형과 계획을 만들고 봉사 팀을 관리할 수 있습니다. 다른 구성원은 계획을 볼 수는 있지만 바꿀 수는 없습니다.

## 사역 만들기 {#creating-a-ministry}

1. 봉사 페이지 오른쪽 위의 **Add Ministry**(사역 추가)를 클릭하세요. 탭 아래에 **New Ministry**(새 사역) 양식이 열립니다.
2. **Name**(이름)을 입력하세요(예: "Worship"(예배) 또는 "Children's Ministry"(어린이 사역)).
3. **Add**(추가)를 클릭하세요.

새 사역에는 자동으로 본인이 구성원으로 추가되므로 바로 **Mine** 아래에 나타납니다. **Add Ministry** 버튼은 **Edit Groups** 권한이 있는 사람에게만 표시됩니다.

### 사역과 리더 편집하기 {#editing-a-ministry-and-its-leaders}

봉사 페이지 상단의 **Edit Ministry**(사역 편집)를 클릭하면 사역의 그룹 페이지가 열립니다. 사역은 *ministry* 태그가 붙은 그룹이므로, 다른 그룹과 같은 방식으로 관리합니다.

- **Members**(구성원) 아래에서 사역에 속한 직원과 자원봉사자를 추가하거나 제외하세요([그룹 구성원](../groups/group-members.md) 참조). 사역의 구성원은 B1 Admin에서 그 사역의 계획을 볼 수 있고, 리더는 편집할 수 있습니다. **Enrollment** 설정이 어떻게 되어 있든, 사람들은 B1.church에서 스스로 사역에 가입할 수 없습니다.
- 구성원 옆의 별표(**Make Leader**(리더로 지정))를 클릭하면 리더로 표시됩니다. 사역 리더는 자원봉사자가 배정을 수락하거나 거절할 때, 예약된 수업을 예상대로 줄이지 못했을 때, [리더 공백 알림](./plans.md#leader-gap-alerts)이 나갈 때 B1이 알리는 대상입니다. 기본 담당자가 없는 [봉사 배정 확인](./workflows.md#serving-assignment-confirmations) 호출 단계는 사역의 리더에게 대신 전달됩니다.
- 그룹의 **Edit** 버튼을 사용하면 사역의 이름을 바꾸거나 사역을 삭제할 수 있습니다.

## 봉사 팀 만들기 {#creating-serving-teams}

봉사 팀은 포지션이 사람을 뽑아 오는 자원봉사자 풀입니다. 팀은 한 사역에 속합니다.

1. 봉사 페이지에서 사역의 탭을 선택하세요.
2. **Serving Teams** 카드에서 **Create Serving Team**(봉사 팀 만들기)을 클릭하세요(사역에 팀이 한 개 이상 생기면 **New Serving Team**(새 봉사 팀)). **New Team**(새 팀) 양식이 열립니다.
3. **Name**(이름)을 입력하세요(예: "Vocals"(보컬), "Sound & Media"(음향 및 미디어), "Greeters"(안내 봉사)). 그다음 **Add**를 클릭하세요.

카드에는 각 팀과 **Members**(구성원) 수가 나열됩니다. 팀 이름을 클릭하면 팀이 열립니다. 팀 페이지에는 두 가지가 있습니다.

- **Members**(구성원) -- 사람을 검색하여 추가하거나 제외하고, 별표(**Make Leader**)로 리더를 지정할 수 있습니다. [그룹 구성원](../groups/group-members.md)을 참조하세요.
- **Block-out dates**(불가 날짜) -- 구성원이 봉사할 수 없다고 알린 날짜입니다. 직원은 **Add block-out**(불가 날짜 추가)을 사용해 자원봉사자를 대신하여 날짜를 기록할 수 있습니다. [불가 날짜](./plans.md#block-out-dates)를 참조하세요.

계획에 포지션을 추가할 때 이 팀 중 하나를 그 포지션의 **Volunteer Group**(자원봉사 그룹)으로 고릅니다. 그 팀의 구성원만 **Assign Position**(포지션 배정) 대화 상자에 나타나고 **Auto Assign**(자동 배정)에 사용되므로, 하나의 큰 "Worship" 팀보다는 작고 구체적인 팀(보컬 한 팀, 음향 한 팀 등)을 두세요.

:::tip
팀은 같은 사역의 모든 계획 유형에서 포지션에 사용할 수 있으므로, 오전 9시와 오전 11시 계획 유형을 모두 운영하더라도 "Sound & Media" 팀은 하나만 있으면 됩니다.
:::

## 계획 유형 만들기 {#creating-a-plan-type}

계획 유형은 반복되는 예배 하나의 계획들을 묶습니다. 알림, 리더 알림, 템플릿, 연결된 그룹, 사이니지 피드, 수업 줄이기 설정은 모두 계획 유형별로 정합니다.

1. 봉사 페이지에서 사역의 탭을 선택하세요.
2. **Plan Types** 카드에서 **Create Plan Type**(계획 유형 만들기)을 클릭하세요(이미 있다면 **Add Plan Type**(계획 유형 추가)). **Add Plan Type** 대화 상자가 열립니다.
3. **Plan Type Name**(계획 유형 이름)을 입력하세요. 예배의 이름으로, 예를 들어 "Sunday Morning"(일요일 아침), "Wednesday Youth"(수요일 청소년), "Elementary"(초등부)처럼 입력합니다.
4. **Save**를 클릭하세요.

계획 유형은 이제 카드에 두 개의 링크와 함께 나타납니다. **Overview**(개요)는 그 계획 유형의 [계획 개요](./plans-overview.md) 표를 열고, **Edit**(편집)는 대화 상자를 다시 엽니다. 계획 유형의 이름을 클릭하면 계획 유형 페이지가 열립니다.

### 계획 유형 페이지 {#the-plan-type-page}

계획 유형 페이지에는 그 계획 유형의 계획이 나열되며, 주간 작업 대부분이 여기서 시작됩니다. 페이지 상단에는 다음이 있습니다.

- **Plans**(계획)는 봉사 페이지로 돌아갑니다.
- **Overview**(개요)는 이 계획 유형의 [계획 개요](./plans-overview.md)를 엽니다.
- **Associated Groups**(연결된 그룹)는 어떤 그룹이 앱에서 이 계획을 볼 수 있는지 고르는 섹션으로 이동합니다([계획 유형을 그룹과 연결하기](./plans.md#associating-groups-with-a-plan-type) 참조).
- **Digital Signage**(디지털 사이니지)는 로비 TV용 피드 대화 상자를 엽니다([디지털 사이니지](./digital-signage.md) 참조).
- **New Plan**(새 계획)은 계획을 시작합니다([계획 만들기](./plans.md#creating-a-plan) 참조).

계획 목록 위에서 **Schedule Lesson**(수업 예약)은 수업 메뉴(**Schedule Lesson**, **Bulk Schedule**(일괄 예약), **Apply Year Plan**(연간 계획 적용). [수업 예약하기](./scheduling-lessons.md) 참조)를 열고, **Templates**(템플릿)는 사역의 [계획 템플릿](./plan-templates.md)을 엽니다. 표 위의 알약 모양 버튼으로 **Upcoming**(예정)과 **Past**(지난) 계획을 전환하세요. 각 행에는 계획의 **Name**(이름), **Service date**(예배 날짜), 그리고 **Service Order**(예배 순서)가 있는지 여부가 나타나며, **Edit** 링크를 누르면 계획 설정이 열립니다.

### 계획 유형 편집 또는 삭제하기 {#editing-or-deleting-a-plan-type}

1. **Plan Types** 카드에서 계획 유형 옆의 **Edit**를 클릭하세요. **Edit Plan Type**(계획 유형 편집) 대화 상자가 열립니다.
2. 필요하면 **Plan Type Name**을 바꾸세요.
3. 이 계획 유형에 [수업 줄이기](./scheduling-lessons.md#keeping-only-part-of-every-lesson)가 저장되어 있다면, 이름 아래에 *"Lesson trim: 4 parts kept, saved from Oct 5 (Oct 1, 2026)"*와 같은 줄이 나타나며, 이를 제거하는 **Clear**(지우기) 링크가 함께 있습니다.
4. **Reminders**(알림)를 펼쳐 이 유형의 계획에 대한 [자원봉사자 알림](./plans.md#volunteer-reminders)과 [리더 공백 알림](./plans.md#leader-gap-alerts)을 설정하고, 그 섹션 안의 **Save Reminders**(알림 저장)를 클릭하세요.
5. 변경 사항을 유지하려면 **Save**를 클릭하세요. 확인 후 계획 유형을 삭제하려면 **Delete**를 클릭하세요.

:::warning
계획 유형을 삭제해도 그 계획들이 하나씩 삭제되지는 않습니다. 하지만 그 계획들은 봉사 영역 어디에도 나열되지 않으며, 계획 유형을 가리키는 사이니지 피드나 FreePlay 일정은 현재 계획을 더 이상 찾지 못합니다. 필요한 계획은 먼저 옮기거나 삭제하세요.
:::

## 콘텐츠 제공자 연결하기 {#linking-content-providers}

사역의 봉사 페이지 맨 아래에 있는 **Content Providers**(콘텐츠 제공자) 카드는 커리큘럼과 파일의 출처인 Lessons.church, GO! Curriculum, SignPresenter, The Bible Project, Jesus Film Project, Dropbox, Google Drive, OneDrive를 연결하여, 수업과 파일을 이 사역의 계획에 예약할 수 있게 합니다. **Link New Provider**(새 제공자 연결)를 클릭하여 하나를 연결하세요. 연결은 사역별로 이루어지므로, 청소년 사역과 어린이 사역은 각각 자신의 계정을 연결합니다. 단계별 안내와 **Refresh**(새로 고침) 및 **Unlink**(연결 해제) 버튼의 기능은 [수업 예약하기](./scheduling-lessons.md#link-your-lessonschurch-account)를 참조하세요.

## 누가 무엇을 할 수 있나요 {#who-can-do-what}

| 작업 | 필요한 권한 |
|---|---|
| 사역 추가, 팀 추가, 둘 중 하나의 이름 변경 또는 삭제, 구성원과 리더 변경 | **Edit Groups** 권한 |
| 계획 유형 추가, 편집, 삭제. 계획, 포지션, 배정, 시간, 예배 순서 만들기와 편집 | **Plans Edit** 권한, 또는 해당 계획 사역의 리더 |
| 팀 페이지에서 자원봉사자의 불가 날짜 기록 | **Plans Edit** 권한 |
| 계획 개요의 편집 도구 사용(표에서 배정, 자동 예약, 자원봉사자에게 이메일 또는 문자 보내기) | **Plans Edit** 권한(권한이 없는 사역 리더와 구성원은 표를 읽기 전용으로 봅니다) |
| 콘텐츠 제공자 연결 또는 연결 해제 | **Plans Edit** 권한 |

## 관련 문서 {#related-articles}

- [봉사 계획](./plans.md) -- 계획을 만들고 팀을 포지션에 배정하기
- [계획 개요](./plans-overview.md) -- 여러 주에 걸친 계획 유형의 인력 배치 보기
- [수업 예약하기](./scheduling-lessons.md) -- 제공자를 연결하고 커리큘럼을 계획 유형에 예약하기
- [그룹 구성원](../groups/group-members.md) -- 사역과 팀에 사람 추가하기
- [역할 및 권한](../settings/roles-permissions.md) -- Edit Groups와 Plans Edit 부여
