---
title: "Live Check-in"
description: "Supervise check-in during a service in B1 Admin: watch room counts and staffing, page parents, move children between rooms, review pickups, print an evacuation roster, and manage registered check-in stations."
---

# Live Check-in

<div class="article-intro">

**Live Check-in** is the supervision desk for a service that is underway. It shows every room's head count, capacity, and volunteer staffing for one service, refreshed every 15 seconds, and lets staff page a parent, move a child to another room, correct a check-in type, send an emergency broadcast, review today's pickups, and print an evacuation roster. A **Stations** tab manages the check-in tablets registered to your church.

</div>

<div class="prereqs">
<h4>Before You Begin</h4>

- Set up your [services, service times, and rooms](setup.md) and your [check-in kiosks](check-in.md)
- Opening Live Check-in needs **View People** plus **View Attendance** or **Edit Attendance**. Paging, moving rooms, correcting types, and the emergency broadcast need **Edit Attendance**. The **Stations** tab needs **Edit Church Settings**. See [Roles & Permissions](../settings/roles-permissions.md)
- Paging and the emergency broadcast need a connected texting provider -- see [Page-a-Parent and Emergency Broadcast](checkin-safety.md#page-a-parent-and-emergency-broadcast)

</div>

## Opening Live Check-in

1. Open the [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (the search bar at the top-left), expand **People**, and click **Attendance**.
2. Click **Live Check-in** in the left column.
3. Pick the service in the **Service** dropdown. Services with a campus show it after the name (for example, "Sunday Morning · North Campus"). The first service is selected when the page opens.

The line beside the dropdown shows when the data was last **Updated**. The page refreshes itself every 15 seconds; click **Refresh** to update it right away. Click the **Attendance** back link to return to the weekly summary.

The tabs across the page are **Rooms**, **Recent families**, **Pickup history**, **Evacuation roster**, and **Stations**. Every tab except **Stations** shows only the selected service, for today.

:::warning
If the page cannot load, it shows **Attendance unavailable. Refresh before using this roster.** Do not rely on an old list during an emergency -- click **Refresh** or use your paper backup.
:::

## Rooms {#rooms}

The **Rooms** tab opens with the number of people **present** (everyone checked in to the service and not yet picked up, each counted once) and a chip with the number of **volunteers**. Below that is a card for each room scheduled for the service:

- **N here** -- people in this room for the selected service who have not been picked up.
- **Closed**, **Full**, **N spots left**, or **No limit** -- the room's status against its [capacity](checkin-safety.md#room-capacity-and-closing-a-room). A bar fills as the room approaches capacity and turns red when it is full.
- A staffing line such as "14 total / 15 · 2 volunteers · 1:5 · Need 1 more". **Total** counts everyone checked in to the room today across all services, which is what the capacity limit uses. **1:5** is the room's [volunteer ratio](checkin-safety.md#volunteer-ratios), and **Need N more** appears in red when the room is short of its ratio or minimum volunteers.

Click a room card to see its roster. Type in **Find a person** to filter by name, click **Group settings** to open the room's group, or click **All rooms** to go back.

Each person row shows the name, the room and service time, the check-in type, and the check-in time. People with **Edit Attendance** also see three buttons on each row: **Page parent**, **Move room**, and **Correct type**.

### Paging a Parent {#paging-a-parent}

1. Click **Page parent** on the child's row.
2. Type a **Message** (up to 480 characters). The message goes to the eligible adults in the child's household.
3. Click **Send page**.

A note at the top of the page reports the result, for example "Sent to 2 phones · 0 failed · 1 skipped". People who opted out of texts or have no mobile number are skipped. If the page shows **Delivery unconfirmed. Check texting status before sending again.**, check your texting provider before sending again so parents don't get duplicate texts.

### Moving a Child to Another Room {#moving-a-child-to-another-room}

1. Click **Move room** on the person's row.
2. If the person is checked in to more than one service time, choose which one to change under **Current room**.
3. Choose the **Destination**. Only rooms that meet at the same service time are listed; rooms marked **Closed** or **Full** can't be chosen.
4. Check the child's age and grade against the destination room, then click **Confirm move**.

The move keeps the original check-in and pickup code. The page confirms with **Room updated. Reprint the corrected label at the station.** -- reprint the child's labels from an Assisted Check-in or Checkout station (see [Reprinting Labels](../../b1-checkin/check-in/checking-out.md#reprinting-labels)).

The server checks the destination's capacity and volunteer staffing again before saving. If the room filled up or would fall short of volunteers, the dialog shows **Change unconfirmed. Refresh the roster and check capacity and staffing.** and nothing changes.

### Correcting a Check-In Type {#correcting-a-check-in-type}

If someone checked in as the wrong [type](checkin-safety.md#check-in-types) -- for example a volunteer who checked in as a member -- click **Correct type**, choose the right type (**member**, **guest**, or **volunteer**) under **Correct type**, and click **Save correction**. The type affects the room's volunteer staffing and guest counts.

You can only change people who are still checked in. If the person was picked up while the dialog was open, it shows **This visit is no longer active.**

## Emergency Broadcast {#emergency-broadcast}

The **Emergency broadcast** button at the top of the page (red) texts every eligible household adult for the active check-ins in the selected service. It needs **Edit Attendance** and is only available on the **Rooms**, **Recent families**, and **Evacuation roster** tabs while someone is checked in.

1. Check that the right service is selected in the **Service** dropdown.
2. Click **Emergency broadcast**.
3. Type the **Message** (up to 480 characters).
4. Type **SEND** in the **Type SEND to confirm** field. The **Send broadcast** button stays disabled until you do.
5. Click **Send broadcast**. The page reports how many phones were sent to, how many failed, and how many were skipped.

:::warning
Use the broadcast for genuine emergencies, such as an evacuation, lockdown, or severe weather. It goes to every household with someone still checked in to the service.
:::

## Recent Families {#recent-families}

The **Recent families** tab lists everyone still checked in to the service, grouped by household, newest check-ins first. Use **Find a person** to filter by name. The same **Page parent**, **Move room**, and **Correct type** buttons appear on each row.

## Pickup History {#pickup-history}

The **Pickup history** tab lists everyone picked up from the selected service, most recent first. Each row adds **Picked up by** with the collecting adult's name and the checkout time. Pickups recorded with a staff override show **OVERRIDE:** before the name (see [Verifying Who Is Picking Up](../../b1-checkin/check-in/checking-out.md#verifying-who-is-picking-up)).

- Type in **Find child or collecting adult** to search by the child's name or the adult's name.
- Choose a **Pickup date** to look at an earlier day. The list stops refreshing automatically while you look at a chosen date.

## Evacuation Roster {#evacuation-roster}

The **Evacuation roster** tab lists everyone checked in to the selected service who has not been picked up, sorted by room and then by name, with each person's room, service time, and check-in type. The heading shows the count, for example "42 people · Sunday Morning".

- Click **Freeze roster** to stop the list from changing while you work through it. The line beside the **Service** dropdown changes to **Frozen**. Click **Resume live** to go back to the live list.
- Click **Print roster** to print only the list, with a checkbox beside each name and a header showing the service, the time, and the head count.

Check each person against the physical head count. The roster covers the selected service only, so print one for each service that is running.

## Stations {#stations}

The **Stations** tab appears for people with **Edit Church Settings**. It lists every check-in tablet that has been [registered as a managed station](../../b1-checkin/getting-started/admin-settings.md#registering-a-managed-station) in B1 Checkin, with its name, its mode (**Self Check-in**, **Assisted Check-in**, or **Checkout**), its ID, and the **Last contact** time. The list refreshes every 30 seconds. If no tablet is registered, it shows **No registered stations.**

- **Configure** -- opens **Configure station**, where you change the **Station name** (up to 60 characters) and the **Station mode**. Click **Save**. The tablet picks up the change the next time it checks in with the server, about every 15 seconds, and returns to the start screen for its new mode.
- **Revoke** -- asks "Revoke *station name*?" and warns that **This device will lose access and must be registered again.** Click **Revoke access**. The tablet signs out the next time it checks in with the server.

:::tip
Finish any check-ins in progress and clear the tablet's waiting list before you change a station's mode. Revoke a station when you retire or replace the tablet -- logging out on the tablet alone does not remove its registration.
:::

If a change can't be confirmed, the dialog shows **Could not verify the change. Refresh the list.**

## Related Articles

- [Attendance](index.md) -- the weekly summary and the **Today** room lists
- [Check-In Safety](checkin-safety.md) -- capacities, volunteer ratios, check-in types, and pickup people
- [Admin Settings and Kiosk PIN](../../b1-checkin/getting-started/admin-settings.md) -- station modes and registering a station on the tablet
- [Checking Out & Child Safety](../../b1-checkin/check-in/checking-out.md) -- the kiosk side of pickup
- [Children's Check-In Guide](../guides/childrens-checkin.md)
