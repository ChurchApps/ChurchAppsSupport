---
title: "报表"
description: "根据您所在的版块，在 B1 Admin 中查找并运行内置报表，包括生日、出勤趋势、奉献总额和审计日志。"
---

# 报表

<div class="article-intro">

B1 Admin 提供多种方式让你提取会众、出勤和奉献的相关数据。报表功能内置于应用的相关版块中，而不是集中在单独的报表页面。

</div>

## 培训视频 {#training-video}

<YouTube id="vn5SonVe94Q" title="在 B1 中运行报表" next="在 B1 中连接整合" nextUrl="/docs/b1-admin/integrations" />

## 报表位置 {#where-to-find-reports}

### 人员 {#people}
- **[生日和周年纪念列表](./birthday-report.md)** -- 在 **People → Advanced Search**（人员 → 高级搜索）中按 Birth Month（出生月份）或 Anniversary Month（纪念日月份）筛选，即可获得即将到来的生日或纪念日列表，或按地址运行 **Birthdays by Month** 与 **Anniversaries by Month** 报表（见下文）。

### 出勤 {#attendance}
- **[出勤报表](./attendance-reports.md)** -- 出勤趋势和小组出勤数据位于 **Attendance**（出勤）版块中。
- **[参与度报告](./engagement-report.md)** -- 将某一时期与前一时期进行比较：回访的首次访客、已停止参加的人员，以及小组和志愿者的参与情况。可在 **Attendance > All years** 下的 **Engagement** 标签页中找到。

### 奉献 {#donations}
- **[奉献汇总](./donation-summary.md)** -- 奉献总额和基金明细位于 **Donations**（奉献）版块中。

### 设置 {#settings}
- **[审计日志](./audit-log.md)** -- 追踪教会管理系统中的所有更改和操作（位于 **Settings → Audit Log**（设置 → 审计日志）下）。

## 按地址运行报表

B1 的内置报表会在 **admin.b1.church/reports/`<name>`** 下打开。它们不在菜单中，因此请将你常用的报表加入书签。每个报表页面都会显示报表的标题与说明、右侧的 **Filter Report**（筛选报表）面板（包含报表的下拉菜单与日期），以及 **Run Report**（运行报表）按钮；结果会以表格或图表的形式显示在左侧，若报表提供打印与 **Download Options**（下载选项），也会在此显示。报表只会为拥有其所需权限的人员载入。

| 地址 | 报表 | 筛选条件 | 所需权限 |
|---|---|---|---|
| `/reports/birthdays` | **Birthdays by Month**（按月份的生日）——所选月份中有生日的所有人 | **Month**（月份）、**Group**（小组） | View People（查看人员） |
| `/reports/anniversaries` | **Anniversaries by Month**（按月份的纪念日）——所选月份中有纪念日的所有人 | **Month**、**Group** | View People |
| `/reports/attendanceTrend` | [出勤趋势](./attendance-reports.md#attendance-trend)——每周到访次数 | Campus（校区）、Service（礼拜）、Service Time（礼拜时间）、Group、日期 | View Attendance（查看出勤） |
| `/reports/headcountTrend` | **Headcount Trend**（人数趋势）——每周手动输入的[人数](../attendance/headcount-entry.md)总计，以折线图与表格显示 | Campus、Service、Service Time、Group | View Attendance |
| `/reports/groupAttendance` | [小组出勤](./attendance-reports.md#group-attendance)——每次小组聚会的出席者 | Campus、Service、日期 | View Attendance |
| `/reports/dailyGroupAttendance` | [按日的小组出勤](./attendance-reports.md#daily-group-attendance)——某一小组每天的人数 | Campus、Service、Service Time、Group | View Attendance |
| `/reports/donationSummary` | [奉献汇总](./donation-summary.md)——按基金统计的奉献总额 | Fund（基金）、日期 | View Donation Summaries（查看奉献汇总） |
| `/reports/lapsedGivers` | [流失奉献者](../donations/donation-reports.md#lapsed-givers)——在某一时段曾奉献、但之后未再奉献的人员 | 时段日期 | View Donations（查看奉献） |

[参与度报告](./engagement-report.md)没有独立的地址；请从 **Attendance > All years > Engagement** 中打开。出勤与奉献报表也可以从各自的版块进入（**Attendance > All years** 和 **Donations > Summary**），这通常是运行它们的方式。

:::info
报表数据依赖于持续、准确的数据录入。请确保你的团队[持续追踪出勤](../attendance/tracking-attendance.md)、[录入奉献](../donations/recording-donations.md)，并及时更新[人员记录](../people/adding-people.md)，以获得最准确的结果。
:::
