---
title: "보고서"
description: "현재 위치한 섹션에 따라 생일, 출석 추이, 헌금 총액, 감사 로그 등 B1 Admin에 내장된 보고서를 찾아 실행하세요."
---

# 보고서

<div class="article-intro">

B1 Admin은 교인, 출석, 헌금에 관한 데이터를 가져올 수 있는 여러 방법을 제공합니다. 보고 기능은 하나의 보고서 페이지가 아니라 앱의 관련 섹션에 포함되어 있습니다.

</div>

## 교육 동영상 {#training-video}

<YouTube id="WGhXBPTf_Ac" title="Running Reports in B1" next="B1에서 통합 기능 연결하기" nextUrl="/docs/b1-admin/integrations" />

## 보고서 찾는 곳 {#where-to-find-reports}

### 사람 {#people}
- **[생일 및 기념일 목록](./birthday-report.md)** -- **People → Advanced Search**(사람 → 고급 검색)에서 Birth Month(생일 월) 또는 Anniversary Month(기념일 월)로 필터링하여 다가오는 생일이나 기념일 목록을 확인하세요. 또는 아래 설명대로 **Birthdays by Month**와 **Anniversaries by Month** 보고서를 주소로 실행할 수 있습니다.

### 출석 {#attendance}
- **[출석 보고서](./attendance-reports.md)** -- 출석 추이와 그룹 출석 데이터는 **Attendance**(출석) 섹션에서 찾을 수 있습니다.
- **[Engagement Report](./engagement-report.md)** -- 기간을 바로 앞 기간과 비교합니다: 돌아온 첫 방문자, 출석을 멈춘 사람, 그룹과 자원봉사 참여. **Attendance > All years** 아래의 **Engagement** 탭에서 찾을 수 있습니다.

### 헌금 {#donations}
- **[헌금 요약](./donation-summary.md)** -- 헌금 총액과 헌금 항목별 내역은 **Donations**(헌금) 섹션에서 찾을 수 있습니다.

### 설정 {#settings}
- **[감사 로그](./audit-log.md)** -- 교회 관리 시스템 전반의 모든 변경 사항과 작업을 추적하세요(**Settings → Audit Log**(설정 → 감사 로그)에서 찾을 수 있습니다).

## 주소로 보고서 실행하기 {#running-a-report-by-address}

B1의 내장 보고서는 **admin.b1.church/reports/`<name>`** 주소에서 열립니다. 메뉴에는 항목이 없으므로 자주 쓰는 보고서는 즐겨찾기에 추가해 두세요. 각 보고서 페이지에는 보고서 제목과 설명, 오른쪽의 보고서 드롭다운과 날짜가 있는 **Filter Report** 패널, 그리고 **Run Report** 버튼이 있습니다. 결과는 왼쪽에 표나 차트로 나타나며, 보고서가 제공하는 경우 인쇄와 **Download Options**도 사용할 수 있습니다. 보고서는 필요한 권한이 있는 사람에게만 열립니다.

| 주소 | 보고서 | 필터 | 필요한 권한 |
|---|---|---|---|
| `/reports/birthdays` | **Birthdays by Month** -- 선택한 달에 생일인 모든 사람 | **Month**, **Group** | View People |
| `/reports/anniversaries` | **Anniversaries by Month** -- 선택한 달에 기념일인 모든 사람 | **Month**, **Group** | View People |
| `/reports/attendanceTrend` | [출석 추이](./attendance-reports.md#attendance-trend) -- 주별 방문 수 | Campus, Service, Service Time, Group, 날짜 | View Attendance |
| `/reports/headcountTrend` | **Headcount Trend** -- 직접 입력한 [인원 수](../attendance/headcount-entry.md) 합계를 주별로 꺾은선 차트와 표로 보기 | Campus, Service, Service Time, Group | View Attendance |
| `/reports/groupAttendance` | [그룹 출석](./attendance-reports.md#group-attendance) -- 각 그룹 세션에 누가 참석했는지 | Campus, Service, 날짜 | View Attendance |
| `/reports/dailyGroupAttendance` | [요일별 그룹 출석](./attendance-reports.md#daily-group-attendance) -- 한 그룹의 날짜별 인원 수 | Campus, Service, Service Time, Group | View Attendance |
| `/reports/donationSummary` | [헌금 요약](./donation-summary.md) -- 기금별 헌금 합계 | Fund, 날짜 | View Donation Summaries |
| `/reports/lapsedGivers` | [이탈 헌금자](../donations/donation-reports.md#lapsed-givers) -- 한 기간에는 헌금했지만 그 이후로는 헌금하지 않은 사람 | 기간 날짜 | View Donations |

[Engagement Report](./engagement-report.md)에는 자체 주소가 없으므로 **Attendance > All years > Engagement**에서 여세요. 출석 및 헌금 보고서는 각 섹션(**Attendance > All years**, **Donations > Summary**)에서도 열 수 있으며, 보통은 이 방법으로 실행합니다.

:::info
보고서 데이터는 일관된 데이터 입력에 달려 있습니다. 가장 정확한 결과를 얻으려면 팀이 [출석을 기록](../attendance/tracking-attendance.md)하고, [헌금을 기록](../donations/recording-donations.md)하며, [사람 기록](../people/adding-people.md)을 최신 상태로 유지하고 있는지 확인하세요.
:::
