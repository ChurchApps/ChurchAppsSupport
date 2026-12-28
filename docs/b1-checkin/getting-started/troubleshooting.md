---
title: "Troubleshooting and Offline Behavior"
sidebar_label: "Troubleshooting"
description: "Fix common B1 Checkin kiosk problems: no services, failed searches, labels not printing, camera access, lost PINs, and what the kiosk can and cannot do without internet."
---

# Troubleshooting and Offline Behavior

<div class="article-intro">

Most kiosk problems come down to one of three things: the tablet lost its internet connection, the printer is not reachable, or something is not set up yet in B1 Admin. This page lists the messages the kiosk shows, what each one means, and what to do about it.

</div>

## The Kiosk Needs an Internet Connection

B1 Church Checkin talks to the ChurchApps servers for every step: loading services, searching for families, saving check-ins, and recording pickups. It does **not** queue check-ins while offline. If the Wi-Fi drops mid-service, families cannot check in until it is back, and nothing they tapped during the outage is recorded. An Assisted Check-in station can keep a [waiting list](#keeping-a-waiting-list-during-an-outage) so staff know who to check in once the connection returns.

The kiosk only shows **You're all set!** and prints labels after the server confirms the check-in, so a family never leaves with labels for a check-in that wasn't saved.

What the kiosk keeps on the tablet so it can recover gracefully:

- The **sign-in token**, selected church, printer, PIN, and station settings, so it restarts without asking for anything.
- The church **logo, colors, and idle screen** settings, so it still looks right while reconnecting.
- The most recently downloaded **label templates**, so labels still print with your design if the template download fails on a given load.

If the tablet starts without a connection, the splash screen cannot sign in and falls back to the login screen. Restore the connection and reopen the app rather than typing the password again; the saved sign-in is still on the tablet.

### Keeping a Waiting List During an Outage {#keeping-a-waiting-list-during-an-outage}

On an [Assisted Check-in](./admin-settings.md#self-service-and-manned-stations) station, the lookup screen has an **Arrival list** button that also shows whether the kiosk can reach the server. When the kiosk can't reach the server, the button reads **Offline**; once the server answers again it reads **Connected**. When families are waiting it shows the count, for example **Offline · 3 waiting**.

1. Keep the signed-in tablet open, and keep children with their guardians.
2. Tap **Arrival list**. The **Waiting for check-in** window opens.
3. Type the **Last four phone digits** of each arriving family and tap **Add to waiting list**. The list shows each entry's time and the time it expires.
4. When the kiosk shows **Connected**, tap **Look up** on an entry. The kiosk runs a phone search with those digits. Check that you have the right household and whether anyone is already checked in, then check them in as usual.
5. Tap **Remove** on the entry once the family is checked in.

The waiting list is a reminder only. It does not check anyone in, print labels or pickup codes, or allow check-out. It stores only the last four phone digits, on this tablet, for up to two hours, and holds up to 50 entries. Several families can share the same last four digits, so always confirm the household. If the list can't be saved, the window says **Could not update the list. Check device storage or use a paper list.**

If the station restarts, reconnect, sign in on the same tablet with the same staff account, and select the church. On the services screen, a service with entries shows **Resume waiting list** with the count; choose it and open the **Arrival list** again. Logging out clears the waiting list for every service, so finish it first. Switching the station to Self Check-in hides the list.

## Startup Messages

The splash screen reports what it is doing: **Initializing...**, **Checking for updates...**, **Downloading update...**, **Logging in...**, and **Loading church data...**.

- The app checks for an over-the-air update each time it starts and installs it before continuing. If the check fails (for example, no connection), it carries on with the version already installed.
- If the tablet starts before Wi-Fi is ready, it shows **Can't connect. Retrying...** and tries again every 5 seconds. It keeps its sign-in and station setup, so you don't need to do anything but wait.
- If the saved sign-in is no longer valid, the kiosk returns to the [login screen](./logging-in.md).

## Messages on the Kiosk and What to Do

| Message | Where | Cause and fix |
|---|---|---|
| **No check-in access** | Church selection | The account has no church where it holds the **Checkin** or **Edit Attendance** permission. Have an admin add it under **Settings > Roles** -- see [Check-In Kiosk Accounts](../../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts). Tap **Logout** and sign in again once it is added. |
| **Couldn't load services.** | Services screen | The tablet could not reach the server. Check Wi-Fi and tap **Try again**. |
| **No services set up yet** | Services screen | No services exist in B1 Admin. See the [attendance setup guide](../../b1-admin/attendance/setup.md). |
| **Check-in for this service opens ...** / **Check-in isn't open for this service right now.** | Services screen | Every service time has a [check-in schedule](../../b1-admin/attendance/setup.md#setting-a-check-in-schedule) and all windows are closed. Wait, choose another service, or have an admin widen the window. Make sure the tablet's clock and time zone are correct. |
| **Unable to complete search. Please try again.** | Lookup | The search request failed. Check the connection and tap **Try again**. |
| **No Matches Found** | Lookup | No person matches the digits or letters typed. Try the other search mode, or add the family in B1 Admin. First-time visitors can use [Register as guest](../check-in/looking-up-members.md#registering-as-a-guest) if it is enabled. |
| **No household members found** | Household | The person's household loaded empty. Check the person's household in B1 Admin. |
| **No groups available for this time** | Select group | No groups are linked to that service time. See [attendance setup](../../b1-admin/attendance/setup.md). |
| **Can't check in yet** | Check-in complete | A room is full, closed, short on volunteers, or its window closed. Tap **Change Rooms** and pick another. See [Full Rooms and Volunteer Ratios](../check-in/completing-checkin.md#full-rooms-and-volunteer-ratios). |
| **Check-in unconfirmed** | Check-in complete | The kiosk couldn't confirm the check-in with the server, usually because the connection dropped. No labels print. Keep the children with the family, tap **Back to lookup**, look the family up again, and check whether anyone already shows **Already checked in** before checking them in again. See [If Something Goes Wrong](../check-in/completing-checkin.md#if-something-goes-wrong). |
| **Labels need attention** | After check-in, reprint, or test print | The check-in was saved, but the labels could not be sent to the printer. Check the printer, then tap **Retry printing** (this sends the whole set again, so some labels may print twice) or **Continue without printing**. In a web browser it says printing needs a native station. |
| **Couldn't add the guest. Please try again.** | Add guest | The person record could not be saved. Check the connection and tap **Add Guest** again. |
| **No active check-ins match that code.** | Scan / Check out | The code was not found among today's active check-ins. See [Scanning a Phone Check-In Code](../check-in/scanning-codes.md). |
| **Registration failed. Check the connection and Settings Edit permission.** | Register station | The kiosk couldn't register as a managed station. The signed-in account needs **Edit Church Settings**. See [Registering a Managed Station](./admin-settings.md#registering-a-managed-station). |

## Labels Are Not Printing

1. Look at the **printer status** at the right edge of the header, for example **Last print OK**, **Not detected**, or **Print error**. **No printer** means **No Printer** is selected on this tablet. See [Printer Status in the Header](./printer-setup.md#the-printer-status-dot).
2. Open [printer settings](./printer-setup.md) (tap the printer status, or **Change Printer** in [Admin Settings](./admin-settings.md)) and tap **Test Print**, or use **Print test label** in [Station Diagnostics](./admin-settings.md#station-diagnostics). A test label should print within a few seconds.
3. If the test fails:
   - Confirm the printer is powered on and on the **same Wi-Fi network** as the tablet. The kiosk prints over the network, not over USB or Bluetooth.
   - Tap **Rescan**. If the printer is not found, [enter it by IP address](./printer-setup.md#entering-a-printer-by-ip-address). Printers that get a new address from the router each time they power on will stop printing until re-selected, so give the printer a reserved address.
   - Brother QL printers only print when the loaded roll matches the label size, **DK-1201 (1.1" x 3.5")**. A wrong roll fails silently.
   - If a ZPL, TSPL, or ESC/POS printer prints lines of code, nothing, or a label of the wrong size, choose a different language or resolution. See [Entering a Printer by IP Address](./printer-setup.md#entering-a-printer-by-ip-address).
   - After changing the selection, tap **Save & Restart**.
4. Expand **Diagnostics** at the bottom of printer settings to see the printer log. It records each print job, how many labels were produced, and any error the printer driver returned. Tap **Share** to send the log to your support contact, or **Clear** to start fresh.

If check-in finished but no labels came out and the family has already walked away, an [Assisted Check-in or Checkout station](../check-in/checking-out.md#reprinting-labels) can reprint their labels from the check-out screen using the security code.

If a check-in produced **no labels at all** but the printer works, the groups chosen probably do not have **Print Nametag** or **Parent Pickup** turned on. A phone check-in scan then says **You're checked in! No labels needed.** See [Label Printing](../check-in/completing-checkin.md#label-printing).

## Camera Problems

The scanner needs camera access. The first time it opens, the tablet asks for permission; tap **Allow**. If the kiosk shows **Camera access is needed to scan check-in codes.**, tap **Allow Camera**. If that button is missing, the permission was denied permanently -- open the tablet's system settings, find the B1 Checkin app, and allow the camera there.

If the camera is pointing the wrong way, tap the **flip** button in the corner of the camera view. Both the lookup scanner and the check-out scanner start on the camera chosen under **Scanner camera** in [Admin Settings](./admin-settings.md#the-admin-settings-options) -- **Front** by default, for a tablet facing the family. To check the camera before a service, use **Test camera** in [Station Diagnostics](./admin-settings.md#station-diagnostics).

## Forgotten Kiosk PIN

There is no PIN reset inside the app. Clear the app's data or uninstall and reinstall it, then [log in](./logging-in.md) and set it up again. See [Protecting the Kiosk with a PIN](./admin-settings.md#protecting-the-kiosk-with-a-pin).

## A Registered Station Signed Itself Out

A [managed station](./admin-settings.md#registering-a-managed-station) returns to the login screen when its registration has been revoked in B1 Admin under **Live Check-in > Stations**. Sign in with a staff account and register the tablet again if it should keep running. If its mode changed on its own, someone changed it on the **Stations** tab; the station switches within about 15 seconds.

## The Kiosk Shows the Wrong Service, Church, or Branding

- **Wrong service** -- open [Admin Settings](./admin-settings.md) and tap **Change Service**.
- **Wrong church** -- tap **Logout** in Admin Settings, sign in, and pick the right church.
- **Old logo or colors** -- tap **Change Service** or restart the app so the kiosk reloads the theme. See [When Appearance Changes Take Effect](./kiosk-display.md#when-appearance-changes-take-effect).

## Getting Help

Email [support@churchapps.org](mailto:support@churchapps.org) with the app **version number** (shown at the bottom of the login screen and the Admin Settings screen), the tablet model, the printer model, and a copy of the **Diagnostics** log if the problem involves printing.

## Related Articles

- [Printer Setup](./printer-setup.md)
- [Admin Settings and Kiosk PIN](./admin-settings.md)
- [Completing Check-In](../check-in/completing-checkin.md)
- [Check-In Safety](../../b1-admin/attendance/checkin-safety.md)
