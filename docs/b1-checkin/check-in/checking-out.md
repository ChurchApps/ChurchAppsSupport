---
title: "Checking Out & Child Safety"
description: "Check children out on a B1 Checkin Assisted Check-in or Checkout station with security codes, verified pickup people, a pickup confirmation, and label reprints."
---

# Checking Out & Child Safety

<div class="article-intro">

Check-out closes the loop on child check-in: a parent presents the security code from their pickup label (or staff look the family up by name or phone), the kiosk verifies who is picking up, and the children are checked out after a final confirmation. Check-out stations also verify trusted pickup people and reprint security labels. Paging a parent and the emergency broadcast are sent from [Live Check-in](../../b1-admin/attendance/live-check-in.md) in B1 Admin.

</div>

<div class="prereqs">
<h4>Before You Begin</h4>

- Check-out is available on stations set to **Assisted Check-in** or **Checkout** mode in the kiosk [Admin Settings](../getting-started/admin-settings.md#self-service-and-manned-stations)
- Children must have been [checked in](./completing-checkin.md) today, or within the last 12 hours for an event that runs past midnight. A printed pickup label with the security code is the usual way in, but staff can also find the family by name or phone

</div>

## Starting a Check-Out

1. On an Assisted Check-in station, tap **Check out** on the lookup screen. A Checkout station opens on the **Check Out** keypad already.
2. Enter the 4-character **security code** from the family's pickup label. You can type it, use the on-screen keypad, or scan the label's barcode with a USB or Bluetooth scanner — the code submits automatically once all 4 characters are entered.
   - No scanner? Tap **Scan** below the code field to use the tablet's camera instead. Hold the pickup label's QR code or barcode up to the camera in the **Scan pickup code** window and the code is entered for you. The camera chosen under **Scanner camera** in Admin Settings is used (the front camera unless you changed it); tap the flip button to switch cameras, or tap **Cancel** to go back to typing.
3. The kiosk shows the children checked in under that code.

### Finding a Family Without the Code

If the parent lost the pickup label or checked in without printing one, staff can look the family up instead:

1. On the **Check Out** screen, tap **Search by name**.
2. Enter at least 2 letters of the family's last name and tap **Search**. To use a phone number instead, tap **Use phone number** and enter at least 4 digits.
3. Tap a person in the results. The kiosk finds everyone in that person's household who is checked in and not yet checked out.

If no one in the household is checked in, the kiosk says **No one in this household is checked in right now.** Tap **New search** to try again, or **Enter code instead** to go back to the code keypad.

If a code is typed wrong, the kiosk shows **No active check-ins match that code. Please try again.** and clears the field; a connection problem shows **Couldn't look up that code. Please try again.** You see that same message, by code or by name, when the kiosk can't load the household's pickup list or one of the children. It stops there so that no one marked **Not Authorized** is missed. Try again, and if it keeps happening, look the family up in B1 Admin and follow your church's child-safety procedure. The code keypad only offers the characters a code can contain (digits 2-9 and consonants), so a code can never include a vowel or a 0 or 1.

:::warning
Looking a family up by name skips the security-code match, so follow your church's child-safety procedure, such as checking ID or confirming the person against the household's trusted pickup list, before checking children out this way.
:::

## Choosing Which Children to Check Out

Under **Checking out**, each child appears with a checkbox, and every child starts checked. Uncheck any child who is staying, for example when one parent picks up a toddler while an older sibling stays for a later service. Only the checked children are checked out; the others stay checked in and can be checked out later with the same code.

If you uncheck everyone, the kiosk shows "Select at least one child to check out." and the pickup buttons and **Reprint labels** are disabled until you check at least one child.

## Verifying Who Is Picking Up

The check-out screen asks who is picking the children up:

- **Trusted pickup people** for the household appear as tappable cards with their photo and relationship — tap the person standing in front of you.
- **Household adults** also appear in a photo grid.
- People marked **Not Authorized** are never offered in either list.
- **Other** lets you type a name (at least 2 characters) for someone not on the list, then tap **Check Out**.

If a typed name matches someone marked **Not Authorized** for that household -- the match is forgiving about capitalization, word order, and small typos, and works in any alphabet as long as both names are written in the same one -- the kiosk blocks the check-out with a **Not authorized for pickup** warning: *Rick Sanders is flagged as not authorized for pickup. Follow your child-safety procedure.* A staff member can choose **Override** to proceed anyway. The same warning can appear after you tap **Confirm checkout**, because B1 checks the household's current pickup list again at that point. This catches someone staff marked **Not Authorized** after the kiosk loaded the family. The attendance record of an override shows the pickup person as "OVERRIDE: " followed by the typed name and the ID of the station or staff account that recorded it, so the exception is visible later. A shared station can't tell which volunteer was using it, so follow your church's procedure for noting who approved an override.

Tapping a pickup person (or entering a name under **Other** and tapping **Check Out**) opens **Confirm pickup**, which lists the selected children and *Picking up — Name* (*Override • Picking up — Name* after an override). Check the names against the person in front of you, then tap **Confirm checkout**, or **Cancel** to go back. The kiosk shows **Checked out successfully** and returns to its start screen: the lookup screen on an Assisted Check-in station, or the code keypad on a Checkout station. The check-out time and the pickup person's name are stored with each child's attendance record, and staff can see them in B1 Admin as **Checked Out** and **Picked Up By**. See [Check-In Details](../../b1-admin/attendance/recording-attendance.md#check-in-details).

:::info
Trusted and not-authorized pickup people are managed by church staff on each person's page in B1 Admin — see [Check-In Safety](../../b1-admin/attendance/checkin-safety.md#trusted-and-not-authorized-pickup-people).
:::

## Paging a Parent {#paging-a-parent}

Need a parent during the service -- a diaper change, a crying child? Paging is no longer on the kiosk. Staff with **Edit Attendance** send pages from [Live Check-in](../../b1-admin/attendance/live-check-in.md#paging-a-parent) in B1 Admin: find the child in a room or under **Recent families**, click **Page parent**, type the message, and click **Send page**.

## Reprinting Labels

If a nametag or pickup label is lost or damaged, staff on an Assisted Check-in or Checkout station can reprint the family's labels from the check-out screen: enter the security code (or find the family by name), make sure the children whose labels you need are checked, then tap **Reprint labels**. Only the checked children's labels are reprinted. The reprint uses the same printer, label templates, and security code as the original check-in, and the kiosk confirms with **Labels sent to printer**. Reprinting does not check anyone out.

After staff [move a child to another room](../../b1-admin/attendance/live-check-in.md#moving-a-child-to-another-room) in Live Check-in, reprint the child's labels this way so the nametag shows the new room. If the family's groups do not print labels, it says **No labels to print.**

When you find a family by name and the children were checked in at different times, each label keeps the code from its own check-in. **Reprint labels** is turned off if any of the selected check-ins has no 4-character security code.

If the labels can't be sent, the **Labels need attention** window offers **Retry printing** or **Continue without printing**.

## Emergency Broadcast {#emergency-broadcast}

The emergency broadcast, which texts the adults of every household checked in to a service, has moved from the kiosk's Admin Settings to [Live Check-in](../../b1-admin/attendance/live-check-in.md#emergency-broadcast) in B1 Admin. Keep B1 Admin open on a phone or computer at the check-in desk so staff can reach it quickly. The same page has an [evacuation roster](../../b1-admin/attendance/live-check-in.md#evacuation-roster) you can freeze and print.

## Related Articles

- [Completing Check-In](./completing-checkin.md) — where security codes and pickup labels come from
- [Check-In Safety](../../b1-admin/attendance/checkin-safety.md) — configuring capacities, ratios, pickup people, and the texting provider requirement
- [Live Check-in](../../b1-admin/attendance/live-check-in.md) — paging parents, the emergency broadcast, and pickup history in B1 Admin
- [Printer Setup](../getting-started/printer-setup.md) — label printer configuration
- [Admin Settings and Kiosk PIN](../getting-started/admin-settings.md) — choosing the Assisted Check-in or Checkout station mode
