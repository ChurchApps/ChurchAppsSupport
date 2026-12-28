---
title: "Guide: Set Up Children's Ministry Check-In"
description: "Set up children's check-in in B1 Admin: link families, create age-based groups, configure services, and print name tags for the B1 Checkin kiosk."
---

# Set Up Children's Ministry Check-In

<div class="article-intro">

This guide walks you through everything needed to get a children's check-in system running at your church — from entering families in the database, to configuring age-appropriate groups, to printing name tags on Sunday morning. By the end, parents will be able to check in their kids at a kiosk tablet and receive a matching security tag.

</div>

## Training Video

<YouTube id="Ep9CBUcJwPI" title="Setting Up Children's Check-In in B1" next="Recording and Tracking Attendance in B1" nextUrl="/docs/b1-admin/attendance/recording-attendance" />

<div class="prereqs">
<h4>Before You Begin</h4>

- Create your church account at [admin.b1.church](https://admin.b1.church)
- Make sure you have admin access — see [Roles & Permissions](../people/roles-permissions.md) if needed
- Optional: Prepare a CSV file of families if you're migrating from another system

</div>

## Step 1: Add Families to Your Database

Before check-in can work, the system needs to know about your families. Each child needs to be linked to a parent through the household feature.

Follow the [Adding People](../people/adding-people.md) guide to add at least one family. Be sure to:

- Add the parent(s) first
- Add each child
- Link them in the same household using the [household editor](../people/adding-people.md#managing-households)

:::tip
If you have more than a handful of families to add, use the [CSV Import](../people/importing-data.md) tool instead of adding them one by one. You can import your entire directory in minutes.
:::

## Step 2: Create Children's Groups

Groups define the classes kids check into. You'll typically want one group per age range.

Follow the [Creating Groups](../groups/creating-groups.md) guide to create groups like:

- **Nursery** (ages 0–2)
- **Preschool** (ages 3–5)
- **Elementary** (ages 6–10)

You can adjust the names and age ranges to match your ministry structure. Then open each group's settings (click **Edit** on the group page) and:

- Set **Track Attendance** to **Yes** so the group can be checked into
- Turn on **Print Nametag** (and **Parent Pickup** if you print pickup tags)
- Optionally set the **Age & Grade** limits so the kiosk suggests the right room — see [Check-In Safety](../attendance/checkin-safety.md)

## Step 3: Configure Campuses and Services

Check-in is tied to specific service times. You need at least one campus and one service configured.

Follow the [Attendance Setup](../attendance/setup.md) guide to:

1. Go to **People > Attendance** and click **Setup**
2. Add your campus (e.g., "Main Campus")
3. Add a service (e.g., "Sunday Morning")
4. Add the service time (e.g., "9:00 AM") and, optionally, a [check-in schedule](../attendance/setup.md#setting-a-check-in-schedule) so check-in opens automatically before each service and closes after it
5. Link each children's group to the service time: open the group, click **Edit**, choose the time in **Add Service Time**, and click the plus button

## Step 4: Set Up the Check-In App

Now connect everything by installing the check-in app on a tablet.

1. Install the **B1 Checkin app** — see the [Check-In](../attendance/check-in.md) article for download links
2. Sign in with an account that has the **Checkin** attendance permission (or **Edit Attendance**) — see [Check-In Kiosk Accounts](../settings/roles-permissions.md#check-in-kiosk-accounts)
3. Set the kiosk's **Admin PIN** when the app asks for it
4. Select your service
5. Choose a station mode in the kiosk's [Admin Settings](../../b1-checkin/getting-started/admin-settings.md#self-service-and-manned-stations): **Self Check-in** for family kiosks in the lobby, **Assisted Check-in** for a volunteer desk, or **Checkout** for a pickup-only station

See the full [Check-In](../attendance/check-in.md) article for detailed setup steps.

:::tip
Two optional touches for Sunday morning: design your own nametags in the [Label Designer](../attendance/labels.md) (it can print a child's age or grade, a volunteer badge, and the name and phone of the adult who checked them in), and set a [check-in announcement](../attendance/check-in.md#check-in-announcement) that families see on the kiosk before choosing who to check in.
:::

## Step 5: Get Your Hardware

You need a tablet for the kiosk and optionally a network label printer for name tags.

At minimum:
- **One iPad, Android, or Amazon Fire tablet** — see [recommended tablets](../attendance/check-in.md#recommended-hardware)
- **One label printer that connects to your network** — a Brother QL model such as the QL-1110NWB, or a Zebra network label printer. Other network label printers that understand ZPL or TSPL also work
- **Labels** — Brother DK-1201 (1.1" x 3.5") for a Brother printer, or 1.1" x 3.5" labels for any other label printer

:::warning
The B1 Checkin app prints only to printers on the same network as the tablet. USB-only and Bluetooth-only printers will not work. See [Printer Setup](../../b1-checkin/getting-started/printer-setup.md#supported-printers-and-labels).
:::

## Step 6: Run a Test Check-In

Before Sunday morning, do a test run:

1. Open the B1 Checkin app on your tablet
2. Select your campus and the correct service time
3. Search for one of the families you added
4. Check in a child and verify:
   - The attendance shows up in B1 Admin under **People > Attendance**
   - If using a printer, a name tag prints correctly
   - The child's session in B1 Admin shows the **Checked In** time and **Checked In By** (see [Check-In Details](../attendance/recording-attendance.md#check-in-details))
5. On an Assisted Check-in or Checkout station, check the child out and confirm the session now shows **Checked Out** and **Picked Up By**. See [Checking Out](../../b1-checkin/check-in/checking-out.md).
6. In B1 Admin, open **People > Attendance** and click **Live Check-in**. Pick the service and confirm the child's room count and the **Pickup history** tab look right. This is where your team will watch rooms, page parents, and print an evacuation roster on Sunday. See [Live Check-in](../attendance/live-check-in.md).

:::tip
Train your welcome team volunteers on the check-in process before launching. A quick 5-minute walkthrough is usually all that's needed.
:::

## You're Done!

Your children's ministry check-in is ready. Parents can search for their family, select their children, and check in at the kiosk. Attendance is automatically recorded in B1 Admin.

## Related Articles

- [Adding People](../people/adding-people.md) — add more families as they visit
- [Creating Groups](../groups/creating-groups.md) — manage your children's groups
- [Attendance Setup](../attendance/setup.md) — configure campuses and services
- [Check-In](../attendance/check-in.md) — detailed check-in app setup and hardware
- [Live Check-in](../attendance/live-check-in.md) — supervise rooms and pickups during the service
- [Tracking Attendance](../attendance/tracking-attendance.md) — view check-in reports
