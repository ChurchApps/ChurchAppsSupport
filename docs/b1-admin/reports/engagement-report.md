---
title: "Engagement Report"
description: "Use B1 Admin's Engagement report to compare attendance with the previous period, see first-time visitors who came back, spot people who stopped attending, and track group and volunteer participation."
---

# Engagement Report

<div class="article-intro">

The Engagement report compares a date range with the same number of days just before it. It shows who attended, who visited for the first time and came back, who attended last period but not this one, how group participation changed, and (for plan editors) how many people served in each ministry. Every list can be opened to the people behind the number and exported to a spreadsheet.

</div>

<div class="prereqs">
<h4>Before You Begin</h4>

- You need both the **View Attendance** and **View People** [permissions](../settings/roles-permissions.md). Without either one, the **Engagement** tab doesn't appear.
- The **Volunteers** count and the **Ministry volunteers** table also need **Edit Plans**.
- The report is built from check-ins and recorded attendance, so make sure attendance is being [tracked consistently](../attendance/tracking-attendance.md).

</div>

## Running the Report {#running-the-report}

1. Open the [Jump menu](../introduction.md#getting-around-with-the-jump-menu) and choose **People > Attendance**.
2. Click **All years**, then choose the **Engagement** tab (after **Group Attendance**).
3. The report opens on the last 28 days, ending today. To change the period, set **From** and **Through** and click **Run report**. The period can be 1 to 366 days long; outside that, **Run report** is disabled and the report shows "Choose a period of 1 to 366 days."

The heading shows the period, followed by "Compared with the same number of days starting" the start of the comparison period. For example, a 28-day period is compared with the 28 days just before it. Each person counts once per date, even if they attended more than one service that day.

## Summary Cards {#summary-cards}

Across the top, a row of cards shows the counts for the period. Click a card to list the people it counts.

| Card | Who it counts |
|---|---|
| **Attended** | Everyone who attended at least once in the period. The card also shows how many attended in the previous period. |
| **First recorded visit** | People whose first attendance on file falls in the period ("No earlier visit on file"). |
| **Came back** | First-time visitors who attended on more than one date in the period, with the percentage of first visitors who returned. |
| **Absent this period** | People who attended in the previous period but not in this one. |
| **Volunteers** | People with an accepted serving assignment on a plan dated in the period, in a ministry that isn't confidential. Shown only to people with **Edit Plans**. |

Below the cards, a line reports households: how many households had a first recorded visit in the period, and how many of them attended on another date. Different members of a household may have come on different visits.

People who have been removed from your directory are left out of every count.

## Weekly Attendance {#weekly-attendance}

The **Weekly attendance** chart shows the number of unique people in each seven-day stretch, counted from the **From** date (not from Sunday). The last stretch may be shorter than seven days. Click **Export weeks** to download the start date and count for each week.

## People List {#people-list}

Under the chart, the list for the selected card shows each person's name, **Days attended** in the period, **Previous days** attended in the comparison period, and **Last visit in range or comparison**. Names are sorted alphabetically and link to the person's record.

- Type in **Find a person** to narrow the list by name.
- The list shows 25 people at a time; click **Show more** for the next 25.
- Click **Export people** to download the list you are looking at, including any name filter, as a CSV file.

## Ministry Volunteers {#ministry-volunteers}

People with **Edit Plans** also see the **Ministry volunteers** table. For each ministry it lists **Volunteers** (people with an accepted assignment in the period), **Previous** (the same count for the comparison period), and the **Change**, with the biggest gains first. Each person counts once per ministry. Confidential ministries are left out. Click **Export ministries** to download the table.

## Group Participation {#group-participation}

The **Group participation** table lists each group that had attendance sessions in either period:

- **People** -- unique people who attended a session in the period.
- **Previous** -- the same count for the comparison period.
- **Change** -- the difference, with the biggest gains listed first.
- **Peak session** -- the most people at a single session in the period.
- **Capacity** -- the group's capacity, if one is set. When the peak session reached 80% of capacity or more, it is marked **Near or over limit**.

Group names link to the group. Confidential groups are left out. Click **Export groups** to download the table.

:::tip
Use **Absent this period** to build a follow-up list of people who have stopped attending, and **Came back** to see whether first-time guests are returning.
:::

## Related Articles

- [Attendance Reports](./attendance-reports.md) -- Attendance Trend, Group Attendance, and Group attendance by day
- [Tracking Attendance](../attendance/tracking-attendance.md) -- How attendance data is collected
- [Roles & Permissions](../settings/roles-permissions.md) -- Grant the permissions the report needs
