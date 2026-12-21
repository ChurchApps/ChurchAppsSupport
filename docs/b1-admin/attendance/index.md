---
title: "Attendance"
description: "Review weekly attendance, rooms, and guests in B1 Admin, then set up campuses, service times, headcounts, and kiosk check-in from the Attendance page."
---

# Attendance

<div class="article-intro">

The Attendance section in B1 Admin gives you a complete view of who is showing up at your church and how your groups are growing over time. From configuring campuses and service times to reviewing trends and setting up self check-in, everything you need to track and understand attendance is managed from this page.

</div>

## Page Overview

To open the page, open the [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (the search bar at the top-left), expand **People**, and click **Attendance**. The page opens on a summary of **this week** (Sunday through Saturday).

The left column shows the week's dates and the total number of people **in the room** -- your headcount total if headcounts were entered this week, otherwise the number of people checked in. Below the total you'll see how many were checked in, counted, and guests, plus a split by service when you have more than one. If no one has checked in yet this week, it says so and shows the last date attendance was recorded (for example, "Last recorded Jan 25, 2026: 10").

The main area of the page shows:

- **Rooms** -- each group people checked in to this week, with the number checked in (and a capacity bar for groups with a check-in capacity). Click a group to open it, or click **Today** beside it to see who is in that room today.
- **Guests** -- people who checked in as guests this week. Click a name to open their record.
- **Last 13 weeks** -- a small bar chart of weekly check-ins, with how many of those weeks had check-ins. Its **All years** link opens the reports.
- **Headcounts this week** -- headcounts entered for this week's services.

### Seeing Who Is in a Room Today

Click **Today** beside a room in the **Rooms** list to open a window named after the room (for example, "Kids Room 1 today"). It lists everyone checked in to that room's sessions dated today, earliest check-in first, with a summary such as "12 checked in, 3 not picked up yet" at the top.

Each row shows the person's name and the [check-in details](recording-attendance.md#check-in-details): **Checked In**, and once anyone has them, **Checked In By**, **Checked Out**, and **Picked Up By**. If the room meets at more than one service time today, a **Service Time** column is added. Click a name to open the person's record (if you can view people). If no one has checked in to the room today, the window says "No one has checked in to this room today."

:::tip
Use this during a service to answer "who is still in the nursery?" at a glance: anyone without a **Checked Out** time has not been picked up yet.
:::

## Actions

The left column also holds the page's actions. Each one opens in the main area; click the **Attendance** back link to return to the weekly summary.

### Live Check-in

Click **Live Check-in** to supervise check-in for a service that is underway: room counts, capacity and volunteer staffing refreshed every 15 seconds, paging a parent, moving a child to another room, today's pickups, an evacuation roster you can freeze and print, and the emergency broadcast. People with **Edit Church Settings** also get a **Stations** tab for managing registered check-in tablets. See [Live Check-in](live-check-in.md).

### Setup

Click **Setup** to configure the building blocks of attendance tracking (it appears only for people with the **Edit Services** attendance permission). Here you define your campuses, add services and service times to each campus (including an optional check-in schedule for each service time), and see which [groups](../groups/creating-groups.md) are assigned to those service times. Counts of campuses, service times, scheduled and unscheduled groups, and total groups appear across the top. You only need to do this once, though you can update it whenever your schedule changes. See [Attendance Setup](setup.md) for a full walkthrough.

### All years (Reports)

Click **All years** to open the attendance reports. Tabs across the top switch between **Attendance Trend** (church-wide trends over time), **Headcount Trend** (headcount totals by week), and **Group Attendance** (attendance broken down by individual group). Use the filters to narrow results by date range, campus, or service time. See [Tracking Attendance](tracking-attendance.md) for details on using reports and filters.

### Enter headcount

Click **Enter headcount** to record a simple total count for a service, service time, or group instead of a named roster. See [Headcount Entry & Trend](headcount-entry.md) for details.

### Kiosk

Click **Kiosk** to open the **Kiosk Theme** settings, where you set the check-in kiosk's background image and idle screen. A **Check-in kiosk, QR, and labels** link takes you to the full [B1 CheckIn settings](check-in.md), which also cover QR guest sign-up and the [label designer](labels.md). The kiosk's colors come from **Mobile > App Theme**.

## Who Sees What

The Attendance page shows each part only to people whose role allows it:

| Part of the page | Permission needed |
|------------------|-------------------|
| This week's total, **Rooms**, **Guests**, **Headcounts this week**, and the **Today** room lists | **View Attendance** |
| The **Last 13 weeks** chart and the **All years** reports | **View Attendance Summary** for the chart; **View Attendance** for **All years** |
| **Live Check-in** | **View People** plus **View Attendance** or **Edit Attendance**. Paging, moving rooms, correcting types, and the emergency broadcast need **Edit Attendance**; the **Stations** tab needs **Edit Church Settings** |
| **Enter headcount** | **Edit Attendance** |
| **Setup** | **Edit Services** |
| **Kiosk** | **Edit Attendance** or **Edit Church Settings** |

Without **View Attendance**, the page shows only its title and the actions you are allowed to use. Recording who attended happens on each group's page and needs **Edit Attendance** -- see [Recording Attendance](recording-attendance.md). The permission names are as they appear in the **Edit Permissions** panel; see [Configuring Permissions](../settings/roles-permissions.md#configuring-permissions).

## Next Steps

- [Attendance Setup](setup.md) -- configure campuses, service times, and groups
- [Recording Attendance](recording-attendance.md) -- manually enter attendance for a group session and print class roll sheets
- [Tracking Attendance](tracking-attendance.md) -- view trends and filter reports
- [Headcount Entry & Trend](headcount-entry.md) -- record and chart total counts without a named roster
- [Check-In](check-in.md) -- set up self check-in for services
- [Live Check-in](live-check-in.md) -- supervise rooms, pickups, and stations during a service
- [Check-In Safety](checkin-safety.md) -- room capacities, volunteer ratios, pickup people, and paging
- [Check-In Label Designer](labels.md) -- design the nametags and pickup slips printed at check-in

:::tip
If you are setting up attendance for the first time, start with the [Attendance Setup](setup.md) guide to define your campuses and service times. Once that is in place, you can begin [recording attendance](recording-attendance.md) manually or set up [self check-in](check-in.md).
:::
