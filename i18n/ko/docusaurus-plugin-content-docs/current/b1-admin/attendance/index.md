---
title: "출석"
description: "B1 Admin에서 주간 출석, 방, 게스트를 확인하고, 출석 페이지에서 캠퍼스, 예배 시간, 인원수, 키오스크 체크인을 설정하세요."
---

# 출석

<div class="article-intro">

B1 Admin의 출석 섹션에서는 교회에 누가 나오고 있는지, 그룹이 시간에 따라 어떻게 성장하고 있는지 한눈에 볼 수 있습니다. 캠퍼스와 예배 시간을 설정하는 것부터 추이를 확인하고 셀프 체크인을 설정하는 것까지, 출석을 추적하고 이해하는 데 필요한 모든 작업을 이 페이지에서 관리합니다.

</div>

## 페이지 개요 {#page-overview}

페이지를 열려면 [점프 메뉴](../introduction.md#getting-around-with-the-jump-menu)(왼쪽 상단의 검색창)를 열고 **People**을 펼친 뒤 **Attendance**를 클릭합니다. 페이지는 **이번 주**(일요일부터 토요일까지)의 요약으로 열립니다.

왼쪽 열에는 이번 주의 날짜와 **현장에 있는** 총 인원이 표시됩니다. 이번 주에 인원수를 입력했다면 그 합계이고, 입력하지 않았다면 체크인한 인원 수입니다. 총계 아래에는 체크인, 집계, 게스트 인원이 표시되며, 예배가 둘 이상이면 예배별로 나누어 보여 줍니다. 이번 주에 아직 아무도 체크인하지 않았다면 그 사실을 알리고, 마지막으로 출석이 기록된 날짜를 보여 줍니다(예: "Last recorded Jan 25, 2026: 10").

페이지의 주요 영역에는 다음이 표시됩니다.

- **Rooms** -- 이번 주에 성도가 체크인한 그룹별 목록과 체크인 인원수입니다(체크인 정원이 설정된 그룹에는 정원 막대도 표시됩니다). 그룹을 클릭하면 열리고, 그룹 옆의 **Today**를 클릭하면 오늘 그 객실에 있는 사람을 볼 수 있습니다.
- **Guests** -- 이번 주에 게스트로 체크인한 사람들입니다. 이름을 클릭하면 해당 기록이 열립니다.
- **Last 13 weeks** -- 주별 체크인을 보여 주는 작은 막대 그래프이며, 체크인이 있었던 주의 수도 함께 표시됩니다. **All years** 링크를 클릭하면 보고서가 열립니다.
- **Headcounts this week** -- 이번 주 예배에 입력된 인원수입니다.

### 오늘 객실에 있는 사람 확인하기 {#seeing-who-is-in-a-room-today}

**Rooms** 목록에서 객실 옆의 **Today**를 클릭하면 객실 이름을 딴 창(예: "Kids Room 1 today")이 열립니다. 오늘 날짜의 해당 객실 세션에 체크인한 모든 사람이 가장 먼저 체크인한 순서로 나열되며, 맨 위에는 "12 checked in, 3 not picked up yet"과 같은 요약이 표시됩니다.

각 행에는 사람의 이름과 [체크인 세부 정보](recording-attendance.md#check-in-details)가 표시됩니다. **Checked In**이 있으며, 누군가 기록했다면 **Checked In By**, **Checked Out**, **Picked Up By**도 함께 나타납니다. 객실이 오늘 둘 이상의 예배 시간에 모이면 **Service Time** 열이 추가됩니다. 이름을 클릭하면 사람의 기록이 열립니다(사람을 볼 권한이 있는 경우). 오늘 아무도 해당 객실에 체크인하지 않았다면 창에 "No one has checked in to this room today."라고 표시됩니다.

:::tip
예배 중에 "보육실에 아직 누가 있지?"라는 질문에 한눈에 답하려면 이 기능을 사용하세요. **Checked Out** 시간이 없는 사람은 아직 픽업되지 않은 것입니다.
:::

## 작업 {#actions}

왼쪽 열에는 페이지의 작업도 있습니다. 각 작업은 주 영역에서 열리며, 주간 요약으로 돌아가려면 **Attendance** 뒤로 가기 링크를 클릭하세요.

### Live Check-in {#live-check-in}

**Live Check-in**을 클릭하면 진행 중인 예배의 체크인을 감독할 수 있습니다. 객실 인원, 정원, 봉사자 배치가 15초마다 갱신되며, 학부모 호출, 어린이를 다른 객실로 옮기기, 오늘의 픽업, 얼려서 인쇄할 수 있는 대피 명단, 긴급 방송 기능이 있습니다. **Edit Church Settings** 권한이 있는 사람은 등록된 체크인 태블릿을 관리하는 **Stations** 탭도 사용할 수 있습니다. 자세한 내용은 [Live Check-in](live-check-in.md)을 참조하세요.

### 설정(Setup) {#setup}

**Setup**을 클릭하면 출석 추적의 기본 구성 요소를 설정할 수 있습니다(**Edit Services** 출석 권한이 있는 사용자에게만 표시됩니다). 여기에서 캠퍼스를 정의하고, 각 캠퍼스에 예배와 예배 시간을 추가하며(예배 시간마다 선택 사항인 체크인 일정도 설정할 수 있습니다), 어떤 [그룹](../groups/creating-groups.md)이 각 예배 시간에 배정되었는지 확인할 수 있습니다. 상단에는 캠퍼스, 예배 시간, 일정이 있는 그룹과 없는 그룹, 전체 그룹의 수가 표시됩니다. 이 설정은 한 번만 하면 되며, 일정이 바뀌면 언제든지 수정할 수 있습니다. 자세한 안내는 [출석 설정](setup.md)을 참조하세요.

### 전체 기간(보고서) {#all-years-reports}

**All years**를 클릭하면 출석 보고서가 열립니다. 상단 탭으로 **Attendance Trend**(시간에 따른 교회 전체 추이), **Headcount Trend**(주별 인원수 합계), **Group Attendance**(개별 그룹별 출석)를 전환할 수 있습니다. 필터를 사용하면 날짜 범위, 캠퍼스, 예배 시간으로 결과를 좁힐 수 있습니다. 보고서와 필터 사용법은 [출석 추적하기](tracking-attendance.md)를 참조하세요.

### 인원수 입력(Enter headcount) {#enter-headcount}

**Enter headcount**를 클릭하면 명단 대신 예배, 예배 시간, 또는 그룹의 간단한 총 인원수를 기록할 수 있습니다. 자세한 내용은 [인원수 입력 및 추이](headcount-entry.md)를 참조하세요.

### 키오스크(Kiosk) {#kiosk}

**Kiosk**를 클릭하면 **Kiosk Theme** 설정이 열리며, 여기에서 체크인 키오스크의 배경 이미지와 대기 화면을 설정합니다. **Check-in kiosk, QR, and labels** 링크를 클릭하면 전체 [B1 CheckIn 설정](check-in.md)으로 이동하며, 이 설정에서는 QR 게스트 가입과 [라벨 디자이너](labels.md)도 다룹니다. 키오스크의 색상은 **Mobile > App Theme**에서 가져옵니다.

## 권한별 표시 내용 {#who-sees-what}

출석 페이지는 사용자의 역할이 허용하는 부분만 표시합니다:

| 페이지의 부분 | 필요한 권한 |
|------------------|-------------------|
| 이번 주 총계, **Rooms**, **Guests**, **Headcounts this week**, 그리고 **Today** 객실 목록 | **View Attendance** |
| **Last 13 weeks** 차트와 **All years** 보고서 | 차트는 **View Attendance Summary**; **All years**는 **View Attendance** |
| **Live Check-in** | **View People** 및 **View Attendance** 또는 **Edit Attendance**. 학부모 호출, 객실 이동, 유형 수정, 긴급 방송에는 **Edit Attendance**가 필요하며, **Stations** 탭에는 **Edit Church Settings**가 필요합니다 |
| **Enter headcount** | **Edit Attendance** |
| **Setup** | **Edit Services** |
| **Kiosk** | **Edit Attendance** 또는 **Edit Church Settings** |

**View Attendance** 권한이 없으면 페이지에는 제목과 사용할 수 있는 작업만 표시됩니다. 출석을 기록하는 작업은 각 그룹의 페이지에서 이루어지며 **Edit Attendance** 권한이 필요합니다 -- [출석 기록하기](recording-attendance.md)를 참조하세요. 권한 이름은 **Edit Permissions** 패널에 표시된 그대로입니다. [권한 설정하기](../settings/roles-permissions.md#configuring-permissions)를 참조하세요.

## 다음 단계 {#next-steps}

- [출석 설정](setup.md) -- 캠퍼스, 예배 시간, 그룹 구성
- [출석 기록하기](recording-attendance.md) -- 그룹 세션 출석을 수동으로 입력하고 수업 출석부 인쇄
- [출석 추적하기](tracking-attendance.md) -- 추이 확인 및 보고서 필터링
- [인원수 입력 및 추이](headcount-entry.md) -- 명단 없이 총 인원수를 기록하고 차트로 보기
- [체크인](check-in.md) -- 예배의 셀프 체크인 설정
- [Live Check-in](live-check-in.md) -- 예배 중 객실, 픽업, 스테이션 감독
- [체크인 안전](checkin-safety.md) -- 방 정원, 봉사자 비율, 픽업 담당자, 호출
- [체크인 라벨 디자이너](labels.md) -- 체크인 때 출력되는 이름표와 픽업 슬립 디자인

:::tip
출석을 처음 설정하는 경우에는 [출석 설정](setup.md) 안내에 따라 캠퍼스와 예배 시간을 먼저 정의하세요. 이것이 준비되면 [출석을 수동으로 기록](recording-attendance.md)하거나 [셀프 체크인](check-in.md)을 설정할 수 있습니다.
:::
