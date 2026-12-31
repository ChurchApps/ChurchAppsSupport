---
title: "Self Check-In Setup with B1 Checkin and B1 Admin"
sidebar_label: "Check-In"
description: "Set up self check-in for services with the B1 Checkin app in B1 Admin, covering devices, kiosk accounts, schedules, branding, and QR guest sign-up."
---

# Check-In

<div class="article-intro">

B1 Admin supports self check-in at services through the companion **B1 Checkin** app. Members can check themselves and their families in at kiosks or dedicated devices when they arrive, making the process fast and reducing the workload on your volunteers. Every check-in is automatically recorded as attendance.

</div>

<div class="prereqs">
<h4>Before You Begin</h4>

- Your campuses, service times, and groups must be configured in [Attendance Setup](setup.md).
- You need [people in your database](../people/adding-people.md) with [households](../people/adding-people.md#managing-households) set up so families can check in together.
- You'll need a tablet and optionally a network label printer (see [hardware recommendations](#recommended-hardware) below).

</div>

## How It Works

The B1 Checkin app connects to your B1 Admin attendance setup. When a member checks in, their attendance is automatically recorded against the correct campus, service time, and group. You do not need to enter attendance manually for anyone who uses the check-in system.

## Setting Up Check-In

1. **Configure your attendance structure first.** In B1 Admin, go to **People > Attendance** and click **Setup** to make sure your campuses, service times, and groups are in place. The check-in app relies on this configuration. Optionally give each service time a [check-in schedule](setup.md#setting-a-check-in-schedule) so check-in opens and closes automatically each week. Schedules use the time zone of the service's campus, or your church's time zone if the campus doesn't have one set; the kiosk lists service times whose window is closed as **Closed** and tells families when check-in opens. See [Attendance Setup](setup.md) for details.
2. **Install the B1 Checkin app** on the devices you plan to use. The app is available on the following platforms:
   - **iPad/iOS:** [Apple App Store](https://apps.apple.com/us/app/b1-church-check-in/id6775081998)
   - **Android/Samsung Tablets:** [Google Play Store](https://play.google.com/store/apps/details?id=church.b1.checkin)
   - **Amazon Fire Tablets:** [Amazon App Store](https://www.amazon.com/Live-Church-Solutions-B1-Check-In/dp/B0FW5HKRB5/)
3. **Sign in to the B1 Checkin app** using an account that has the **Checkin** attendance permission (or **Edit Attendance**). See [Check-In Kiosk Accounts](../settings/roles-permissions.md#check-in-kiosk-accounts).
4. **Set an Admin PIN.** After you pick the church, the kiosk asks for a 4-6 digit PIN that protects its settings. See [Admin Settings and Kiosk PIN](../../b1-checkin/getting-started/admin-settings.md#protecting-the-kiosk-with-a-pin).
5. **Select the service** for the current gathering.
6. **Choose the station mode** in the kiosk's Admin Settings: **Self Check-in** for families, **Assisted Check-in** for a volunteer desk that also handles pickups, or **Checkout** for a pickup-only station. See [Station Modes](#station-modes) below.
7. Members can now search for their name on the device and check in.

:::tip
Place check-in devices in visible, easy-to-reach locations such as lobby entrances or welcome desks. A brief announcement during services helps members know the option is available.
:::

:::tip
If your church has multiple campuses, you'll need to repeat the setup for each campus in [Attendance Setup](setup.md). Each check-in device can be configured for a different campus.
:::

## Station Modes and Managed Stations {#station-modes}

Each tablet runs in one of three modes, chosen in the kiosk's [Admin Settings](../../b1-checkin/getting-started/admin-settings.md#self-service-and-manned-stations):

| Mode | Use it for |
|------|------------|
| **Self Check-in** | Families search or scan, choose rooms, and print their own labels. |
| **Assisted Check-in** | A volunteer helps families check in, keeps a waiting list during an outage, and handles pickups and label reprints. |
| **Checkout** | A pickup desk. Volunteers enter or scan the pickup code, or search by name, and the station returns to the code keypad after each pickup. |

By default a tablet stays signed in with the staff account that logged in. Someone with **Edit Church Settings** can instead **register** the tablet as a managed station from its Admin Settings. A registered station replaces the staff sign-in with its own device sign-in. That sign-in doesn't carry the staff member's permissions: it can only do the kiosk tasks its mode allows (looking up families, checking in, adding guests, and pickups), not edit profiles, send texts, or open the Live Check-in desk. Its name and mode are then managed, and its access revoked, from the **Stations** tab of [Live Check-in](live-check-in.md#stations). See [Registering a Managed Station](../../b1-checkin/getting-started/admin-settings.md#registering-a-managed-station).

During a service, staff supervise rooms, page parents, and send the emergency broadcast from [Live Check-in](live-check-in.md) in B1 Admin.

## Recommended Hardware {#recommended-hardware}

**Tablets** — any of these work well with the app:

- **Compact:** Samsung Galaxy Tab A7 Lite 8.7"
- **Large Screen:** Samsung Galaxy Tab A8 10.5"
- **Budget:** Amazon Fire HD 10

**Printers** — check-ins print name tags on Brother QL and Zebra label printers connected to the same Wi-Fi network as the tablet. Other network label printers that understand ZPL or TSPL, and 80 mm ESC/POS receipt printers, work when you [enter their IP address](../../b1-checkin/getting-started/printer-setup.md#entering-a-printer-by-ip-address). Recommended Brother models:

- **Best:** Brother QL-1110NWB (supports multiple tablets via WiFi)
- **Good:** Brother QL-810W (supports multiple tablets via WiFi)
- **Budget:** Brother QL-1100 (WiFi only)

**Labels:** Brother DK-1201 (1-1/7" x 3-1/2")

:::warning
The B1 Checkin app prints over the network only; Bluetooth and USB connections are not used. See [Printer Setup](../../b1-checkin/getting-started/printer-setup.md) for discovery, test prints and the diagnostics log, and [Kiosk Display](../../b1-checkin/getting-started/kiosk-display.md) for the logo, colors, idle screen and language the kiosk shows.
:::

:::info
Follow your printer's setup instructions to connect it to the same WiFi network as your tablet. You can find Brother printer drivers and setup guides on the [Brother support site](https://support.brother.com).
:::

## Customizing the Kiosk Appearance {#customizing-the-kiosk-appearance}

You can customize the look and feel of the B1 Checkin app to match your church's branding. In B1 Admin, go to **Mobile > B1 CheckIn** (or click **Kiosk** on the Attendance page) and use the **Kiosk Theme** card. Click **Save** on the card after making changes.

### Colors

The kiosk uses the same colors as your church's app. Set them under **Mobile > App Theme**; the Kiosk Theme card doesn't have its own color settings.

### Background Image

Under **Background Image**, click **Upload Image** to add an optional background for the kiosk welcome and lookup screens. Recommended size is 1920x1080 pixels. Use **Change Image** or **Remove** to replace or clear it.

### Idle Screen / Screensaver

Configure a screensaver that activates after a period of inactivity:

1. Open **Idle Screen / Screensaver** and turn on **Enable idle screen**.
2. Set **Timeout (seconds)** -- how many seconds of inactivity before the screensaver starts (minimum 10).
3. Click **Add Slide** for each slide, click **Upload** to choose its image, and set its **Duration (s)** (minimum 3 seconds).

:::tip
Use the idle screen to display announcements, upcoming events, or welcome messages when the kiosk is not actively being used.
:::

## Guest Registration via QR Code {#guest-registration-via-qr-code}

The check-in kiosk can display a QR code that visitors scan to register themselves and their family on their own phone. This speeds up the check-in process for first-time guests.

When a guest scans the QR code, they are taken to a [guest registration page](../../b1-church/checkin/guest-registration.md) where they enter their family's names and whatever other details you choose to ask for. A volunteer can then look them up on the kiosk and check them in.

### Enabling QR Guest Registration

To turn on the QR code display:

1. In B1 Admin, open the [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (the search bar at the top-left) and expand **Mobile**.
2. Click **B1 CheckIn**.
3. Toggle **QR Guest Registration** on and click **Save**.

:::note
This setting is under **Mobile > B1 CheckIn** (the same page as the **Kiosk Theme** card), not under Attendance. The **Kiosk** action on the Attendance page has a link to this page.
:::

Once the toggle is on, the rest of the options below appear in the same **QR Guest Registration** card. Click **Save** on the card after changing any of them.

### Choosing Sign-up Fields

The **Sign-up fields** checklist controls what the registration form asks for. **First Name** and **Last Name** are always on the form and always required for every family member. For each other field, turn on **Include** to add it to the form, then turn on **Required** if guests must fill it in. **Required** can only be turned on for an included field, and turning **Include** off clears it.

| Field | Asked for | Included by default |
|-------|-----------|---------------------|
| **Title** | Each family member, as a dropdown in front of the name (Mr, Mrs, Miss, Ms, Dr, Prof, Rev, Pastor) | No |
| **Email** | Each family member. When required, only the primary contact must fill it in. | Yes (optional) |
| **Phone** | Each family member. When required, only the primary contact must fill it in. | Yes (optional) |
| **Household role** | Each family member after the primary contact -- Spouse, Child, or Other. The primary contact is head of a new household. Anyone without a role is saved as Other. | Yes (optional) |
| **Home address** | Once for the family -- street, address line 2, city, state, and zip. When required, everything except address line 2 must be filled in. The address is saved on every family member. | No |
| **Birth date** | Each family member | No |
| **Gender** | Each family member | No |
| **Marital status** | Primary contact only | No |
| **Grade** | Each family member (PreK through 12, or Graduated) | No |
| **Comments** | Once, in a box below the family members (up to 1,000 characters) | No |
| **Photo** | Each family member, with **Add Photo**, **Change Photo**, and **Remove Photo** buttons. Guests crop the picture to a 4:3 shape. When required, only the primary contact must add one. | No |

Fields you turn off are never saved, even if someone sends them to the sign-up some other way. A photo becomes the new person's profile photo, so volunteers can recognize the family at the kiosk and on the check-out screen. Comments are saved as a note on the primary contact's record (posted as "Guest sign-up"), so you can read them in the **Notes** section of their profile.

### Adding Guests to a Group

Use **Add new guests to group** to put everyone who signs up into one of your groups automatically -- for example, a "Newcomers" group or a group for this weekend's event. Choose **None** (the default) to skip this. Guests never see or choose the group; it's set only here. Change it before each event so you can follow up with that event's guests together.

### Recording Attendance

When a group is selected, an **Also record attendance** switch appears. Turn it on to mark guests present the moment they sign up, so you don't have to check them in separately.

Attendance is only recorded when the sign-up happens during one of the selected group's **scheduled** service times:

- The group must be linked to one or more service times, and those service times must have a [check-in schedule](setup.md#setting-a-check-in-schedule) (a **Day** and a **Start Time**).
- "During" means inside that service time's check-in window -- from the **Open check-in** minutes before the start until the **Close check-in** minutes after the end (or after the start, if no end time is set; with neither an end time nor close minutes, until the end of that day), in the same time zone the check-in schedule uses.
- Each family member is marked present in the group for every one of its service times that is open at that moment, on today's date.
- Sign-ups at any other time, or for a group whose service times have no schedule, are added to the group but are not counted as attending.

### Header Photo

Under **Header photo**, click **Change photo** to pick or upload an image (cropped to a 16:9 shape) to show at the top of the registration page in place of the default icon. Click **Remove** to go back to the icon.

### Sharing the Registration Link

Once QR Guest Registration is enabled, a **Share registration QR code** section appears at the bottom of the card. This gives you two ways to get guests to the registration form beyond the kiosk QR code:

- **Copy link** — copies the registration URL so you can paste it on your church website, in emails, or anywhere online.
- **Download PNG** — downloads the QR code as an image you can print on flyers, bulletins, or signage.

:::tip
Add the registration link to your church website's "Plan Your Visit" or "I'm New" page so guests can register before they even arrive.
:::

### What Happens After a Guest Signs Up

B1 first looks for people who are already in **People**. A family member is matched to an existing person when exactly one person has the same first name and the same email or phone number. A child entered without an email or phone is matched by first name within the household that was matched. Matched people are reused as they are -- the sign-up never changes their details, photo, or membership status -- and anyone new joins the matched household.

When nobody matches, the sign-up creates a new household named after the primary contact's last name, with a person record for every family member. Everyone new is added to **People** with the membership status **Visitor**, with the primary contact as head of household. Because anyone can open the sign-up page, it can't add a **Spouse** to a family you already have: that person is saved as **Other**, and staff can [change the role](../people/adding-people.md#managing-households).

Matched and new people alike are added to the group you chose (if they aren't in it already) and have their attendance recorded when that is turned on. Comments are saved as a note on the primary contact.

To follow up automatically, add a [workflow trigger](../serving/workflows.md#triggers) such as **Person · Created** with the condition *Membership Status is Visitor*, or **Group · Member Joined** for the group you chose above.

## Check-In Announcement {#check-in-announcement}

You can show families a short message on the kiosk before they choose who to check in, such as a room change, a special event this week, or a reminder to label diaper bags.

1. In B1 Admin, open the [Jump menu](../introduction.md#getting-around-with-the-jump-menu), expand **Mobile**, and click **B1 CheckIn**. You need the **Edit Church Settings** permission.
2. In the **Check-in announcement** card, type your message in the **Announcement** box (up to 500 characters).
3. Click **Save**.

On the kiosk, each household sees the message in an **Announcement** window right after they pick their name, before the household screen. They tap **OK** to continue. The window appears once per family: going back to the household screen to add a guest or change rooms doesn't show it again, but the next family sees it. The announcement is plain text, and nothing is recorded when a family taps **OK**.

To turn the announcement off, clear the **Announcement** box and click **Save**. There is one announcement for the whole church, and it shows on every kiosk and every service.

:::tip
Kiosks load the announcement when a service is selected. After you change it, choose the service again on the kiosk (or restart the app) to pick up the new text.
:::

See [Reviewing Your Household](../../b1-checkin/check-in/household-review.md#check-in-announcement) for what families see.

## What Gets Recorded

Every check-in creates an attendance record in B1 Admin. You can view these records on the [Attendance](tracking-attendance.md) page and in each [group's](../groups/group-members.md) sessions just like manually entered attendance. There is no difference in how the data appears — both methods feed into the same reports.

Kiosk check-ins also record details that manual attendance doesn't have: the check-in time, the check-in type (Member, Guest, or Volunteer), **who checked the family in**, and, after pickup, the check-out time and who picked the child up. These show on the session's attendance list and in each person's attendance history. See [Check-In Details](recording-attendance.md#check-in-details).
