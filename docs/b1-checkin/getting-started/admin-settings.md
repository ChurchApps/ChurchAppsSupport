---
title: "Admin Settings and Kiosk PIN"
sidebar_label: "Admin Settings"
description: "Open the hidden Admin Settings on a B1 Checkin kiosk, protect them with a PIN, choose Self Check-in, Assisted Check-in, or Checkout mode, register a managed station, run station diagnostics, and log the tablet out."
---

# Admin Settings and Kiosk PIN

<div class="article-intro">

Every B1 Church Checkin tablet has a hidden **Admin Settings** screen for the volunteer or staff member who looks after it. From there you choose the station mode, change the service or printer, test the station, protect the kiosk with a PIN, pick the scanner camera, make the tablet start on the camera scanner, register it as a managed station, or log out. These settings live on the tablet itself, so each kiosk can be set up differently.

</div>

<div class="prereqs">
<h4>Before You Begin</h4>

- [Log in](./logging-in.md) to the kiosk and select your church
- Know the kiosk PIN -- there is no way to reset it from inside the app

</div>

## Opening Admin Settings

Admin Settings are intentionally hidden so families using the kiosk cannot change its configuration.

1. Tap the **church logo** in the header **seven times** in quick succession. Pause for more than two seconds and the count starts over. The gesture only works once a church has been selected.
2. If a kiosk PIN is set, the **Enter Admin PIN** window appears. Type the PIN on the number pad and tap **OK**.
3. The **Admin Settings** screen opens.

Tap **Back to Kiosk** at the bottom to leave. The kiosk clears any family in progress and returns to the start screen for its station mode (the lookup screen, or the check-out keypad on a Checkout station), or to the services screen if no service is selected yet.

:::tip
Once a service is selected, a small printer status indicator sits at the right edge of the header. Tapping it opens the [printer settings](./printer-setup.md) directly; the PIN prompt appears first if a PIN is set. See [Printer Status in the Header](./printer-setup.md#the-printer-status-dot).
:::

## The Admin Settings Options

The screen has two parts: **Station mode** at the top and **Device settings** below it.

| Option | What it does |
|---|---|
| **Station mode** | Choose **Self Check-in**, **Assisted Check-in**, or **Checkout**. See [Station Modes](#self-service-and-manned-stations). |
| **Change Service** | Returns to the [services screen](../check-in/selecting-service.md) so you can pick a different service for this kiosk. |
| **Change Printer** | Opens [printer settings](./printer-setup.md) to scan for, select, and test a label printer. |
| **Station diagnostics** | Checks the connection, the service, the camera, and the printer. See [Station Diagnostics](#station-diagnostics). |
| **Set Admin PIN** / **Change Admin PIN** | Creates or changes the PIN that protects Admin Settings. See [Protecting the Kiosk with a PIN](#protecting-the-kiosk-with-a-pin). |
| **Scanner camera** | Shows **Front** or **Rear**. Tap to switch which camera the code scanners open with. The front camera is the default, for a tablet facing the family. |
| **Start on scanner** | Switch. Opens the camera scanner instead of the keypad, and returns to it after each check-in. Not shown in Checkout mode. See [Starting on the Scanner](../check-in/scanning-codes.md#starting-on-the-scanner). |
| **Register station** | Turns this tablet into a managed station with its own device sign-in. Only shown until the tablet is registered. See [Registering a Managed Station](#registering-a-managed-station). |
| **Server** | Shows **Standard server**, or the address of your church's own B1 server. Only change it if your church runs its own server; changing it signs the tablet out. See [Using Your Own B1 Server](./logging-in.md#using-your-own-b1-server). |
| **Logout** | Signs the tablet out. See [Logging Out](#logging-out). |

The app version number is shown at the bottom of the screen. Have it handy if you contact support.

:::info
The **Emergency broadcast** option has moved off the kiosk. Staff now send emergency broadcasts and parent pages from [Live Check-in](../../b1-admin/attendance/live-check-in.md) in B1 Admin.
:::

## Protecting the Kiosk with a PIN

The kiosk asks for a PIN as part of setup: right after you [select your church](./logging-in.md#selecting-your-church), and whenever the app starts on a tablet that has no PIN, the **Set Admin PIN** screen asks you to *Create a 4-6 digit PIN to protect admin settings* before the services screen opens.

### Setting a PIN

1. On the **Set Admin PIN** screen (or in Admin Settings, **Set Admin PIN**), type **4 to 6 digits** on the number pad under **Enter a PIN**. The six circles above the keypad fill in as you type; the last two are dashed because they are optional. Tap **Continue**. A PIN shorter than four digits shows **PIN must be at least 4 digits**.
2. Under **Confirm your PIN**, type the same digits again and tap **Confirm your PIN**. If the two entries differ, the app shows **PINs do not match. Please try again.** and clears the second entry.

The PIN takes effect immediately. From now on the seven-tap gesture and the header printer indicator both ask for it.

### Changing the PIN

1. Open Admin Settings (entering the current PIN) and tap **Change Admin PIN**.
2. Enter the **current PIN** and tap **OK**.
3. Enter the **new PIN** and tap **Continue**, then confirm it.

### Wrong PIN and Lockout

Each wrong entry shows **Incorrect PIN. Please try again.** with the number of attempts remaining. After **three** wrong attempts the keypad locks for **30 seconds** with a countdown and the message **Too many failed attempts. Please wait.** The count resets once the lockout ends or a correct PIN is entered.

:::warning
There is no "forgot PIN" option. The PIN is stored only on the tablet, so if nobody remembers it the only way back into Admin Settings is to clear the app's data or uninstall and reinstall the app, then [log in](./logging-in.md) and set the kiosk up again. Write the PIN down somewhere your check-in team can find it.
:::

### Removing the PIN

The PIN cannot be removed on its own. [Logging out](#logging-out) clears the PIN along with the church selection; after logging back in and choosing the church, the kiosk asks for a new PIN.

## Station Modes {#self-service-and-manned-stations}

Under **Station mode**, tap one of the three modes. The choice applies to this tablet only and is remembered across restarts.

| Mode | Shown on the tablet as | What the station does |
|---|---|---|
| **Self Check-in** | *Families check themselves in and print labels.* | The default. Families search or scan, choose rooms, and print their own labels. There is no check-out on this station. |
| **Assisted Check-in** | *Help families, manage waiting arrivals and handle pickups.* | For a desk a volunteer is standing at. Adds the check-out tools, profile editing, and the waiting list (see below). |
| **Checkout** | *Verify pickups and return to the code keypad.* | A pickup-only desk. The station opens on the [check-out](../check-in/checking-out.md) code keypad instead of the lookup screen and returns to it after every pickup. It can't check anyone in. |

**Assisted Check-in** adds these tools:

- A **Check out** button on the [lookup screen](../check-in/looking-up-members.md), which opens the [check-out flow](../check-in/checking-out.md) with security-code entry, scanning, and name or phone search.
- A **pencil icon** on each household member card for [editing the person's profile](../check-in/household-review.md#editing-a-profile-manned-stations) -- name, birth date, mobile phone, email, and name tag notes. Registered stations don't show the pencil.
- **Reprint labels** on the check-out screen.
- The **Arrival list**, a waiting list for families who arrive while the kiosk can't reach the server. See [Keeping a Waiting List During an Outage](./troubleshooting.md#keeping-a-waiting-list-during-an-outage).

A **Checkout** station also has check-out, reprinting, scanning, and name search. Because it never checks anyone in, it ignores the service's check-in schedule and still opens when every service time's check-in window is closed.

:::tip
A common setup is one or two Self Check-in kiosks in the lobby, an Assisted Check-in station at the children's desk for questions and lost labels, and a Checkout station by the classroom doors at pickup time.
:::

Once a tablet is [registered](#registering-a-managed-station), its mode is managed from B1 Admin and the mode options on the tablet are greyed out. The screen shows **Managed in B1Admin** and the station's name.

## Station Diagnostics {#station-diagnostics}

Tap **Station diagnostics** to test the station before opening check-in. The screen checks:

- **Membership API** and **Attendance API** -- **Connected**, or **Check connection or permissions** if the tablet can't reach the server or the account lacks access. Tap **Run checks again** to repeat.
- **Service** -- the names of the selected service's times, or **Select a service**.
- **Camera** -- tap **Test camera** to open a preview with the selected scanner camera. It reports **Preview opened**, **Permission denied**, or **Camera unavailable**.
- **Label printer** -- the selected printer model, or **No printer selected**. Tap **Print test label** to print a short test label, then check the label itself: **Driver confirmed · check label** means the printer accepted it. In a web browser this row reads **Requires the native app**.

## Registering a Managed Station {#registering-a-managed-station}

By default a kiosk stays signed in with the staff account that logged in, and it can do anything that account's permissions allow. Registering the tablet swaps that sign-in for a device sign-in of its own that can only do the kiosk tasks its station mode allows. Registered stations are listed, renamed, switched between modes, and revoked from the **Stations** tab of [Live Check-in](../../b1-admin/attendance/live-check-in.md#stations) in B1 Admin.

The account signed in to the kiosk needs the **Edit Church Settings** permission to register a station.

1. Finish any check-ins in progress and clear the waiting list.
2. In **Station mode**, choose the mode this station should use.
3. Tap **Register station**.
4. Type a **Station name** (up to 60 characters), such as "Nursery checkout", and tap **Register device**.

The kiosk replaces the staff sign-in with the station's own and returns to its start screen. If registration fails, it shows **Registration failed. Check the connection and Settings Edit permission.**

After registration:

- The native app keeps the registration across restarts and signs in with it automatically. In a web browser the registration only lasts until the page reloads.
- The station checks with the server about every 15 seconds. When someone changes its mode in B1 Admin, the station clears the family on screen and switches to the new mode's start screen. When the station is revoked, it signs out and returns to the login screen.
- The station can still look up families, check them in, add guests, and record pickups as its mode allows, but it cannot edit profiles.
- Signing in on the tablet with a staff account again removes the station registration from the tablet. Revoke the old registration in B1 Admin so it doesn't stay listed.

:::warning
Logging out of a registered tablet does not revoke its registration on the server. When you retire or replace a tablet, revoke it on the **Stations** tab of Live Check-in.
:::

## Starting on the Scanner

Turn on **Start on scanner** on a station where most families [check in on their phones](../../b1-church/checkin/self-checkin.md) first and only need labels printed. The lookup screen opens straight to the camera scanner and stays there after each family's labels print. Details are in [Scanning a Phone Check-In Code](../check-in/scanning-codes.md#starting-on-the-scanner).

## Logging Out

1. Open Admin Settings and tap **Logout**.
2. A window asks **Are you sure you want to logout?** and warns: *Signing out clears your waiting lists on this station for all services. Complete any pending check-ins first.* Tap **Logout** to confirm or **Cancel** to stay signed in.

Logging out removes the saved sign-in (or the station registration), the church selection, the kiosk PIN, and any waiting list, resets the station mode to **Self Check-in**, and returns to the [login screen](./logging-in.md). The printer selection, **Scanner camera**, **Start on scanner**, and **Server** settings stay on the tablet, so after logging back in you do not need to set the printer up again.

:::warning
Only log out when you need to switch accounts or churches. A logged-out kiosk needs the account email, password, and any two-factor code before it can check anyone in.
:::

## What Is Stored on the Tablet

| Item | Where it is set | Cleared by |
|---|---|---|
| Sign-in token (not your password), or the station registration | [Logging in](./logging-in.md) or **Register station** | Logout |
| Selected church and its logo | Church selection | Logout |
| Kiosk PIN and lock | Admin Settings | Logout |
| Station mode | Admin Settings (or B1 Admin for a registered station) | Logout, which resets it to Self Check-in |
| Waiting list (last four phone digits only, for up to two hours) | Arrival list on an Assisted Check-in station | Removing each entry, expiry, or Logout |
| Selected printer | [Printer settings](./printer-setup.md) | Choosing **No Printer** |
| Scanner camera, Start on scanner | Admin Settings | Changing the setting |
| Server address, if your church runs its own | Login screen or Admin Settings | **Use the standard server** |
| Cached label templates and kiosk theme | Downloaded automatically | Refreshed on each load |

## Related Articles

- [Logging In](./logging-in.md) -- signing in and selecting a church
- [Printer Setup](./printer-setup.md) -- choosing and testing a label printer
- [Checking Out & Child Safety](../check-in/checking-out.md) -- the Assisted Check-in and Checkout station tools
- [Live Check-in](../../b1-admin/attendance/live-check-in.md) -- supervising rooms and managing registered stations in B1 Admin
- [Kiosk Display, Idle Screen, and Language](./kiosk-display.md) -- the church-wide settings this kiosk honors
