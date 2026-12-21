---
title: "Recording Attendance"
description: "Record attendance for each group meeting in B1 Admin: create a session, mark who attended, save notes, and print roll sheets or export to a spreadsheet."
---

# Recording Attendance

<div class="article-intro">

Once your campuses, service times, and groups are set up, you can manually record attendance after each gathering. B1 Admin organizes attendance around **sessions** -- one session per group per meeting date. You create the session, mark who showed up, and the data feeds directly into your attendance reports.

</div>

## Training Video

<YouTube id="gS8h2rhyMys" title="Recording and Tracking Attendance in B1" next="Creating Plans and Scheduling Volunteers in B1" nextUrl="/docs/b1-admin/serving/plans" />

<div class="prereqs">
<h4>Before You Begin</h4>

- Your campuses, service times, and groups must be configured. See [Attendance Setup](setup.md) if you haven't done this yet.
- The groups you want to track must have **Track Attendance** enabled. See [Attendance Setup](setup.md) for details.
- You need the **Edit Attendance** permission to add sessions and save attendance in B1 Admin. **View Attendance** lets you open sessions and see who was present without changing anything. Volunteers who only have **View People Names Only** for people can still take attendance this way -- they open classes from **Groups** and see members by name only. See [People Names Only](../settings/roles-permissions.md#people-names-only).

</div>

:::info
Group leaders can see their own group's sessions and attendance in B1 Admin without any attendance permission. To record attendance and write meeting notes themselves, leaders use the group's page on B1.church. See [Group Details](../../b1-church/groups/group-details.md#meeting-notes-and-attendance).
:::

## Turning On Attendance Tracking from the Group Page {#turning-on-attendance-tracking-from-the-group-page}

Sessions are only available for groups with **Track Attendance** turned on. When it is off, the **Sessions** section of the [group page](../groups/group-page.md#sessions) says "Turn on attendance tracking to record sessions and check-ins for this group," and clicking **All sessions** shows **Attendance tracking isn't enabled**. People with **Edit Groups** can click **Enable Attendance** in either place to turn it on immediately, without opening the group's settings; the sessions list appears as soon as it saves. To turn it off again, set **Track Attendance** back to **No** in the group's settings. See [Configuring Group Settings](../groups/creating-groups.md#configuring-group-settings).

## Creating a Session

A session represents one occurrence of a group meeting -- for example, your K--3rd grade class on a specific Sunday.

1. Open **B1 Admin**, open the [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (the search bar at the top-left), expand **People**, and click **Groups**.
2. Select the group you want to record attendance for.
3. In the **Sessions** section of the group's page, click **All sessions**.
4. Click **New** to create a new session.
5. If the group is assigned to a service time, choose the **Service Time**. If it is an unscheduled group, this field will not appear.
6. Select the **Session Date** -- this can be today, a past date, or a future date.
7. Click **Save**.

### Adding Sessions for Every Class in a Service Time {#adding-sessions-for-every-class-in-a-service-time}

If other groups meet at the same service time (for example, all of your children's classes at Sunday 9:00 AM), you can create their sessions in one step instead of visiting each group.

1. Follow the steps above and choose a **Service Time**.
2. Check **Also add for the other _N_ groups in _service time_**. The checkbox shows how many other groups are assigned to that service time. It only appears when adding a new session and at least one other group meets at that time.
3. Click **Save**.

A session is created for the current group and for each of the other groups on the same date and service time. Groups that already have a session for that date and service time are skipped, so you won't get duplicates.

:::tip
You can create sessions for past dates to catch up on attendance you haven't recorded yet, or create them in advance so they are ready when your group meets.
:::

## Browsing Sessions {#browsing-sessions}

The **Sessions** list on the left of the view shows the group's sessions, newest first, with a count of how many are listed:

- **Year buttons** above the list filter it to one year. The most recent year is selected when the list opens; when the group has sessions in more than one year, click **All Years** to see them all.
- Each row shows the session's **date** and weekday, its service time when it has one, and, on the right, the number of people recorded present. Sessions dated in the future show **upcoming** instead of a count, and the selected session is marked **Active**. The counts appear for people who can view attendance and for the group's leaders.
- Long lists are split into pages of 25; use the page numbers at the bottom of the list.
- When you open the view, the most recent session that isn't in the future is selected for you. Click any other row to open that session's attendance list on the right.

The **New** button at the bottom of the list (shown with **Edit Attendance**) adds a session, as described above. If the group has no sessions yet, the list reminds you to assign the group to a service time under **People > Attendance > Setup**; that is optional, but it lets you pick a **Service Time** for each session.

## Editing or Deleting a Session {#editing-or-deleting-a-session}

1. In the **Sessions** list, click the **Edit** (pencil) icon on the session's row. The **Edit Session** form opens above the attendance list.
2. Change the **Service Time** (for groups assigned to one), the **Session Date**, or the **Notes**, and click **Save**. The sessions list and attendance list update to match.
3. To remove the session instead, click **Delete** at the bottom of the form and confirm. The session disappears from the group and its attendance no longer counts in reports, so [export it](#exporting-attendance-to-a-spreadsheet) first if you need a record.

Editing and deleting sessions need **Edit Attendance**.

## Session Notes {#session-notes}

Each session can have notes -- a recap of what was covered, announcements, or prayer requests.

1. When adding a session, or after clicking the **Edit** (pencil) icon next to a session in the list, type in the **Notes (what was covered, announcements, prayer requests)** box below the date. The toolbar lets you add bold text, lists, and links.
2. Click **Save**.

The notes appear at the top of the session's attendance list. They are also the meeting notes that the group's members read in the **Meetings** section of the group's page on B1.church, where group leaders can write and edit them too. See [Group Details](../../b1-church/groups/group-details.md#meeting-notes-and-attendance).

## Marking Attendance

Select a session to see its attendance list, headed **Attendance for** the group's name with the session's date and service time beneath it. The number of people already recorded present appears beside the heading, along with a count of checked-in **volunteers** when there are any. Every group member is listed with a checkbox, sorted by last name, and anyone already recorded as present is checked. A **Type** column shows a **Volunteer** or **Guest** chip for kiosk check-ins and a **Guest** chip for anyone who isn't a group member.

1. Check the box next to each person who attended. Use **Select All** or **Select None** to change everyone at once.
2. The count above the list (for example, "12 of 15 present") updates as you check boxes.
3. Click **Save Attendance**. Nothing is recorded until you save, and a message confirms when the save is done. If you try to close or reload the browser tab while a save is still going, your browser warns you first so the changes are not lost.

Unchecking someone who was already recorded as present and then saving removes them from the session. **Save Attendance** stays disabled until you change at least one box, and the checkboxes are read-only for people without **Edit Attendance**.

### Adding Visitors

To record someone who is not a member of the group, search for them in the **Add Person** box below the attendance list. If they are not in your database yet, you can create them from the search. Either way, they are added to the list already checked. Click **Save Attendance** to record them.

## Check-In Details {#check-in-details}

When people check in at a [B1 Checkin kiosk](check-in.md) or through [self check-in](../../b1-church/checkin/self-checkin.md), the session's attendance list shows extra columns beside each name:

| Column | What it shows |
|--------|---------------|
| **Checked In** | The time the person checked in. Always shown. |
| **Checked In By** | The adult who checked the family in. At the kiosk this is the adult whose name or phone number was looked up; for self check-in it is the member who was signed in. Blank when no clear adult did the lookup (for example, when a child's name was searched). |
| **Checked Out** | The time the child was checked out at an Assisted Check-in or Checkout kiosk station. |
| **Picked Up By** | The name chosen on the kiosk's check-out screen. A staff override of a not-authorized pickup shows as "OVERRIDE:" followed by the name and, in brackets, the station or staff account ID that recorded it. |

**Checked In By**, **Checked Out**, and **Picked Up By** only appear once at least one person in the session has a value. People marked present by hand show a dash.

The same columns appear in a person's full attendance history: open their profile, find the **Attendance** summary, and click **All years**. See [Adding People](../people/adding-people.md) for the rest of the profile.

:::tip
To see everyone in one room today, with who has not been picked up yet, click **Today** beside the room on the [Attendance page](index.md#seeing-who-is-in-a-room-today).
:::

## Checking Which Groups Still Need Attendance

When several classes meet at the same service time, you can see at a glance which ones still need their attendance entered for that date.

1. Open a session that has a service time.
2. Click **Who Still Needs Attendance** at the top of the attendance list.
3. A dialog lists every group assigned to that service time, with a summary such as "5 of 8 groups entered" at the top.

Groups with no one marked present for that date show a **Not entered** chip and are listed first. Groups that have attendance show **Entered** with the number of people marked present (for example, "Entered (12)"). Click a group's name to open that group's sessions with the session for the same date already selected, so you can record its attendance right away. If the group has no session for that date yet, its sessions list opens so you can add one.

:::tip
Pair this with **Print All Classes** and [adding sessions for every class in a service time](#adding-sessions-for-every-class-in-a-service-time): create the sessions, hand out roll sheets, then use **Who Still Needs Attendance** to see which sheets haven't been entered yet.
:::

## Printing a Roll Sheet {#printing-a-roll-sheet}

A roll sheet is a printable class list that teachers can mark by hand and give back to you to enter later. Each sheet shows your church logo (the **Light Background Logo** from [Website > Appearance](../website/appearance.md), if you've uploaded one) with the church name beneath it, the class, a large **Date** line under the class name, and the service time. Members are listed in two columns (read down the left column, then the right) so more names fit on a page, and every member has **Present** and **Absent** boxes. There are blank lines for visitors and a **Teacher / Notes** area.

- **From a session** -- Click the **Print Roll Sheet** (printer) icon at the top of the session's attendance list. The sheet is dated with the session's date and shows that session's service time. The icon appears for people with **View Group Members** and for the group's leaders.
- **All classes for a service** -- If the session has a service time, click **Print All Classes** to print one sheet per class assigned to that service time. Each class prints on its own page. This needs **View Group Members**.
- **From the member list** -- On the group's page, click **All members**, then click the **Print Roll Sheet** icon above the member list and choose **Attendance Sheet** to print an undated sheet. The same menu has a **Contact Roster** layout with each member's phone, email, and address -- see [Printing the Member List](../groups/group-members.md#printing-the-member-list).

The sheet opens in a new tab and your browser's print dialog appears automatically.

## Exporting Attendance to a Spreadsheet {#exporting-attendance-to-a-spreadsheet}

You can download a record of the session as a CSV file to use in Excel, Numbers, or Google Sheets.

1. Open the session you want to export.
2. Click the **Export** button at the top of the attendance list. It appears once the session has at least one person recorded, for people with **View Attendance**.
3. Open the downloaded file (named after the group, for example `Kids Room 1_visits.csv`) in your spreadsheet application.

The file has one row per group member with their name and whether they were present or absent, plus the session date and the session's notes. For people who checked in at a kiosk or on their phone, it also has the check-in details: **checkinTime**, **checkedInBy**, **checkoutTime**, **pickedUpBy**, and **checkinType** (member, guest, or volunteer).

## Viewing Recorded Attendance

After recording sessions, the data appears in your attendance reports.

- **Attendance Trend tab** (under **All years** on the Attendance page) -- shows church-wide trends over time. See [Tracking Attendance](tracking-attendance.md).
- **Group Attendance tab** -- shows attendance broken down by individual group. See [Attendance Reports](../reports/attendance-reports.md#group-attendance).

:::tip
If a session you just created does not appear in reports right away, make sure the session date falls within the date range selected in the report filters.
:::
