---
title: "역할 및 권한"
description: "B1 Admin에서 역할을 설정하여 직원과 봉사자가 볼 수 있고 변경할 수 있는 내용을 관리하세요. 헌금, 출석, 교인, 그룹까지 모두 해당됩니다."
---

# 역할 및 권한

<div class="article-intro">

역할(Roles)을 사용하면 ChurchApps 계정 안에서 사용자마다 접근 범위를 조절할 수 있습니다. 직원, 봉사자, 기타 팀원을 위해 사용자 지정 역할을 만들 수 있으며, 각 역할은 고유한 접근 수준을 가져 데이터를 안전하게 보호합니다.

</div>

## 교육 영상

<YouTube id="ZzCIkinVMnE" title="Roles, Permissions, and Inviting Your Team in B1" next="Setting Up Services and Attendance in B1" nextUrl="/docs/b1-admin/attendance/setup" />

<div class="prereqs">
<h4>시작하기 전에</h4>

- 도메인 관리자(Domain Admin) 접근 권한이 있거나, 역할을 관리할 권한이 있는 역할이 필요합니다.
- 팀원 목록과 각자 필요한 접근 영역을 준비하세요.
- 아래의 권한 카테고리를 검토하여 역할을 계획하세요.

</div>

## 역할 접근하기

1. B1 Admin에서 [점프 메뉴](../introduction.md#getting-around-with-the-jump-menu)(왼쪽 상단의 검색창)를 열고 **Settings**를 펼칩니다.
2. **Roles**를 클릭합니다.
3. Roles 페이지에는 교회에 정의된 모든 역할이 표시됩니다. **Members** 열은 각 역할에 속한 사용자 수를 보여 주며, **(Everyone)** 행은 **All users**를 표시합니다.

Roles 페이지를 보려면 **People and Groups** 섹션의 **View Roles and Users** 권한이 필요하며, 무엇이든 변경하려면 **Edit Roles and Users** 권한이 필요합니다. **Edit Church Settings** 권한이 없고 **View Roles and Users** 권한만 있는 사람도 점프 메뉴에 **Settings**가 보이지만, 이를 열면 바로 이 Roles 페이지가 나옵니다. **Add role** 버튼과 **(Everyone)** 행은 역할을 수정할 수 있는 사람에게만 나타나며, 역할 행의 **Edit** 링크는 사람을 볼 수 있는 권한도 필요합니다.

## 역할 만들기

Roles 페이지 상단의 **Add role**을 클릭합니다. 메뉴에는 다음이 있습니다.

- **Add Custom Role** -- 목록 위에 **Edit Role** 양식을 엽니다. **Role Name**을 입력하고 **Save**를 클릭합니다. 새 역할은 권한이 하나도 없는 상태로 시작합니다.
- **Add "Accounting" Role**, **Add "Church Staff" Role**, **Add "Content Admin" Role**, **Add "Lessons Admin" Role** -- 적절한 권한이 이미 체크되어 있는 기본 제공 역할입니다. B1이 확인을 요청한 뒤 역할을 만듭니다. 이후에는 다른 역할과 마찬가지로 권한을 변경할 수 있습니다.

## 역할 이름 변경 또는 삭제

역할 행 위에 마우스를 올리고 **Edit**를 클릭합니다. **Edit Role** 양식에서 **Role Name**을 바꾸고 **Save**를 클릭하거나, **Delete**를 클릭하고 확인하여 역할을 제거하세요. **Domain Admins** 역할은 삭제할 수 없습니다.

## 역할 페이지 이해하기

역할 이름을 클릭하면 역할 페이지가 열립니다. 이 페이지에는 두 개의 패널이 있습니다.

- **Members**(왼쪽) -- 역할에 속한 사람들의 이름과 이메일입니다.
- **Edit Permissions**(오른쪽) -- 역할에 부여할 수 있는 권한입니다.

**(Everyone)** 행은 교회의 모든 사용자에게 적용되는 권한 페이지를 열며, 구성원 목록은 없습니다.

## 역할에 사용자 추가하기 {#adding-users-to-a-role}

1. 역할을 열고 **Members** 패널의 **Add**를 클릭합니다. 해당 역할의 **Add To** 양식이 열립니다.
2. 검색창에 이름이나 이메일을 입력하고 검색 버튼을 클릭합니다.
3. 사람 옆의 추가 버튼을 클릭합니다. 즉시 역할에 추가되며, B1은 그 사람이 로그인할 수 있도록 초대 이메일을 보낼지 묻습니다.
4. 사람이 아직 교회에 없다면, 검색 결과 아래의 **Create New User**를 클릭하고 **First Name**, **Last Name**, **Email**을 입력한 뒤 **Save**를 클릭합니다.

구성원의 이름이나 이메일을 바꾸려면 해당 행의 편집 아이콘을 클릭하세요.

## 역할에서 사용자 제거하기

1. 제거할 사용자가 속한 역할을 엽니다.
2. **Members** 목록에서 그 사람을 찾습니다.
3. 해당 행의 삭제 아이콘을 클릭하고 확인합니다.

교회에는 항상 최소 한 명의 도메인 관리자가 있어야 하므로, **Domain Admins**의 마지막 구성원은 제거할 수 없습니다. B1은 "At least one Domain Admin is required. Add another Domain Admin before removing this one."이라고 표시합니다. 유일한 도메인 관리자는 다른 사람이 **Domain Admins**에 추가되기 전까지 교회를 떠나거나 자신의 계정을 삭제할 수도 없습니다.

## 권한 구성하기 {#configuring-permissions}

각 역할에는 B1 Admin의 특정 영역에 대한 접근 권한을 부여할 수 있습니다. **Edit Permissions** 패널에서 권한은 **Attendance**, **Content**, **Donations**, **Forms and Plans**, **Lessons**, **Messaging**, **People and Groups**, **Tasks** 등 펼칠 수 있는 섹션으로 묶여 있습니다. **Filter permissions** 상자에 입력하면 일치하는 권한만 표시됩니다.

권한을 체크하거나 해제하면 해당 역할에 부여되거나 제거됩니다. 각 변경 사항은 즉시 저장되며, 저장 버튼은 없습니다. **Edit Church Settings**(설정 페이지를 여는 권한)는 **Content** 섹션에 있다는 점에 유의하세요. 각 섹션 제목에는 역할이 가진 권한 수가 **2 of 5**처럼 표시되며, 체크박스를 선택하거나 해제할 때마다 숫자가 갱신됩니다.

### 헌금 권한

**Donations** 섹션에는 다음 권한이 있습니다.

- **View Donation Summaries** -- 헌금 섹션(요약, 배치, 기금, 캠페인, 헌금 명세서 페이지)을 봅니다.
- **View Donations** -- 배치 안의 헌금 등 개별 헌금과 [실패한 헌금](../donations/failed-gifts.md) 페이지를 봅니다.
- **Edit Donations** -- 전체 제어 권한입니다. 헌금과 배치를 추가, 수정, 삭제하고, [배치를 마감하거나 다시 열고](../donations/batches.md#closing-and-reopening-a-batch), 실패한 헌금을 다시 시도하고, [누락된 헌금 가져오기](../donations/stripe-import.md)를 실행할 수 있습니다.
- **Enter Donations** -- 배치를 추가하고, 열고, 헌금을 입력, 수정, 삭제할 수 있지만, 아직 열려 있는 배치에서만 가능합니다. 이 권한만 가진 사람은 마감된 배치를 볼 수 없고, 배치를 삭제하거나, 마감 또는 다시 열거나, 배치 목록을 인쇄 또는 내보내거나, 온라인 헌금으로 들어온 헌금을 변경할 수 없습니다.
- **Edit Settings** -- 헌금 설정을 관리합니다.

**Enter Donations**는 있지만 **View Donation Summaries**가 없는 사람은, 열려 있는 배치와 함께 **Donations** 아래의 **Batches** 페이지만 봅니다. **Enter Donations** 권한만으로도 집계 팀이 배치를 열고 자신이 입력한 헌금을 볼 수 있습니다. 마감된 배치나 누구의 헌금 내역도 보지 못하도록 **View Donations**는 끄세요. 자세한 내용은 [배치 변경 권한](../donations/batches.md#who-can-change-a-batch)을, 모든 Donations 페이지에 대해서는 [누가 무엇을 볼 수 있는지](../donations/index.md#who-can-see-what)를 참고하세요.

### 콘텐츠 권한

**Content** 섹션은 웹사이트, 설교, 캘린더, 등록을 다룹니다.

- **Edit Content** -- 웹사이트 페이지, 블록과 모양, 캘린더와 행사, 교인 포털 메뉴, 푸시 알림을 편집합니다. 대부분의 캘린더와 웹사이트 페이지에 이 권한이 필요합니다.
- **Edit Services** -- 설교 아래에서 실시간 스트리밍 시간과 스트림 설정을 관리합니다. 이는 **Attendance** 섹션의 **Edit Services**와 다른 권한입니다. 출석 설정(캠퍼스, 예배, 예배 시간)을 관리하는 권한이므로, 부여할 때 섹션 제목을 확인하세요.
- **View Registrations**와 **Edit Registrations** -- 행사 신청 명단을 읽거나, 결제, 환불, 취소를 기록할 수도 있습니다. [등록 관리하기](../calendars/managing-registrations.md)를 참고하세요.
- **Resolve Calendar Conflicts & Approvals** -- [승인](../calendars/approvals.md) 페이지에서 방, 자원, 행사 요청을 승인하거나 거부합니다.
- **Edit Church Settings** -- 캠퍼스, [사용자 지정 팩](./customizations.md)(사용자 지정 필드), [배치](./batches.md)를 포함한 설정 페이지를 엽니다.

### 각 영역의 권한 설명 위치

이 사이트의 여러 섹션에는 각 권한이 어떤 버튼을 열어 주는지 정확히 나와 있습니다.

- [그룹 페이지 -- 누가 무엇을 할 수 있는지](../groups/group-page.md#who-can-do-what)
- [양식 접근 및 권한](../forms/form-access.md)
- [출석 -- 누가 무엇을 보는지](../attendance/index.md#who-sees-what)
- [헌금 -- 누가 무엇을 볼 수 있는지](../donations/index.md#who-can-see-what)
- 사역 부서의 [사역, 팀, 계획 유형](../serving/ministries-and-teams.md), 그리고 [워크플로](../serving/workflows.md)의 보기/편집/관리 단계

### 사람 이름만 보기 {#people-names-only}

**People and Groups** 섹션에는 **View People Names Only**가 포함되어 있습니다. 이 권한은 검색 상자에서 사람을 고르는 등 이름으로 사람을 찾아야 하지만 전체 디렉터리에는 접근할 필요가 없는 봉사자에게 유용합니다. 이 권한만 가진 사람은 다음과 같습니다.

- 이름으로 사람을 검색하고 최근에 추가된 사람 목록을 볼 수 있지만, 각 사람의 이름, 사진, 교인 상태만 볼 수 있습니다.
- 이메일로 검색하거나, 연락처 정보를 보거나, **People** 디렉터리를 열 수 없습니다.

**View People Names Only**를 **View Attendance** 또는 **Edit Attendance**와 함께 부여하면, 반 출석을 기록하는 봉사자에게 맞습니다. 그러면 이들의 메뉴에 있는 **People**은 **Groups**를 열고, 여기서 **All groups** 목록을 열어 각 반의 구성원 이름과 모임을 볼 수 있습니다. **Edit Attendance**가 있으면 [출석을 기록](../attendance/recording-attendance.md)하고 이름으로 검색하여 방문자를 추가할 수도 있습니다. 이름은 사람 기록으로 연결되는 링크가 아니며, 비공개 그룹은 봉사자가 구성원이 아닌 한 계속 숨겨집니다.

B1 Admin은 역할에 없는 권한이 필요한 링크와 버튼을 숨깁니다. 예를 들어 **All groups** 목록은 그룹을 수정할 수 있거나, 그룹 구성원을 볼 수 있거나, 사람을 볼 수 있는 사람, 또는 **View People Names Only**와 **View Attendance** 또는 **Edit Attendance**를 함께 가진 사람에게만 제공됩니다(그 외에는 대시보드로 돌아갑니다). 출석 설정은 **Edit Services**가 있어야 나타나고, 그룹의 **Email** 버튼은 **Edit Group Members**(그룹 이메일을 보내는 데 필요한 권한)가 있는 사람에게만 나타납니다. 그룹 명단을 인쇄하려면 **View Group Members** 또는 해당 그룹을 이끄는 권한이 필요하며, 행사 캘린더 항목을 삭제하려면 **Edit Content**(또는 자신이 보낸 대기 중인 요청을 철회하는 권한)가 필요합니다.

### 체크인 키오스크 계정 {#check-in-kiosk-accounts}

[B1 Checkin](../../b1-checkin/getting-started/logging-in.md) 키오스크에 로그인하는 계정에는 **Attendance** 섹션의 **Checkin** 권한(또는 **Edit Attendance**)이 필요합니다. **Checkin**만 있으면, 키오스크는 이름이나 전화번호로 가족을 찾고, 체크인과 체크아웃을 하고, 어린이를 데려갈 수 있는 사람을 보여 줄 수 있으며, 사람 디렉터리에는 접근할 수 없습니다.

**Checkin**은 이제 **(Everyone)** 행을 통해 부여되지 않습니다. 다른 권한이 있는 역할에 속해 있다고 해서 키오스크를 운영할 수 있는 것은 아닙니다. "체크인 봉사자" 같은 역할에 **Checkin**을 추가하고, 키오스크 계정을 그 역할에 넣으세요.

[Live Check-in](../attendance/live-check-in.md)에서 체크인을 감독하는 직원은 **View People**과 **View Attendance** 또는 **Edit Attendance**가 필요합니다. 학부모 호출, 객실 이동, 체크인 유형 수정, 긴급 방송에는 **Edit Attendance**가 필요합니다. **Stations** 탭에서 체크인 스테이션을 등록하고 관리하려면 **Edit Church Settings**가 필요합니다.

:::warning
**Domain Admins**는 ChurchApps 계정의 모든 영역에 대해 전체 접근 권한을 가집니다. 이들의 권한은 수정하거나 제한할 수 없습니다. 가장 신뢰하는 관리자에게만 이 역할을 사용하세요.
:::

:::tip
**Donations**만 접근할 수 있는 "재무 담당자", **Enter Donations**만 있는 "집계 팀", **Attendance**만 접근할 수 있는 "체크인 봉사자" 같은 구체적인 역할을 만드세요. 이는 최소 권한 원칙을 따르며 데이터를 안전하게 유지합니다. ChurchApps가 정보를 보호하는 방식은 [데이터 보안](./data-security.md)을 참고하세요.
:::
