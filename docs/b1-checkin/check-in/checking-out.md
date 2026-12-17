---
title: "Checking Out & Child Safety"
description: "Check children out on a manned B1 Checkin station with security codes, verified pickup people, parent paging, label reprints, and emergency broadcasts."
---

# Checking Out & Child Safety

<div class="article-intro">

Check-out closes the loop on child check-in: a parent presents the security code from their pickup label (or staff look the family up by name or phone), the kiosk verifies who is picking up, and the children are checked out. Manned stations also get safety tools — trusted-pickup verification, page-a-parent texts, security-label reprints, and an emergency broadcast.

</div>

<div class="prereqs">
<h4>Before You Begin</h4>

- Check-out is available on stations set to **manned** mode in the kiosk admin settings
- Children must have been [checked in](./completing-checkin.md) today. A printed pickup label with the security code is the usual way in, but staff can also find the family by name or phone
- Paging and emergency broadcasts require your church to have a texting provider connected in B1 Admin

</div>

## Starting a Check-Out

1. On a manned station, tap **Check Out** on the lookup screen.
2. Enter the 4-character **security code** from the family's pickup label. You can type it, use the on-screen keypad, or scan the label's barcode with a USB or Bluetooth scanner — the code submits automatically once all 4 characters are entered.
   - No scanner? Tap **Scan** below the code field to use the tablet's camera instead. Hold the pickup label's QR code or barcode up to the camera in the **Scan pickup code** window and the code is entered for you. The back camera is used by default; tap the flip button to switch cameras, or tap **Cancel** to go back to typing.
3. The kiosk shows the children checked in under that code.

### Finding a Family Without the Code

If the parent lost the pickup label or checked in without printing one, staff can look the family up instead:

1. On the **Check Out** screen, tap **Search by name**.
2. Enter at least 2 letters of the family's last name and tap **Search**. To use a phone number instead, tap **Use phone number** and enter at least 4 digits.
3. Tap a person in the results. The kiosk finds everyone in that person's household who is checked in today and not yet checked out.

If no one in the household is checked in, the kiosk says **No one in this household is checked in right now.** Tap **New search** to try again, or **Enter code instead** to go back to the code keypad.

If a code is typed wrong, the kiosk shows **No active check-ins match that code. Please try again.** and clears the field; a connection problem shows **Couldn't look up that code. Please try again.** You see that same message, by code or by name, when the kiosk can't load the household's pickup list or one of the children. It stops there so that no one marked **Not Authorized** is missed. Try again, and if it keeps happening, look the family up in B1 Admin and follow your church's child-safety procedure. The code keypad only offers the characters a code can contain (digits 2-9 and consonants), so a code can never include a vowel or a 0 or 1.

:::warning
Looking a family up by name skips the security-code match, so follow your church's child-safety procedure, such as checking ID or confirming the person against the household's trusted pickup list, before checking children out this way.
:::

## Choosing Which Children to Check Out

Under **Checking out**, each child appears with a checkbox, and every child starts checked. Uncheck any child who is staying, for example when one parent picks up a toddler while an older sibling stays for a later service. Only the checked children are checked out; the others stay checked in and can be checked out later with the same code.

If you uncheck everyone, the kiosk shows "Select at least one child to check out." and the pickup buttons are disabled until you check at least one child.

## Verifying Who Is Picking Up

The check-out screen asks who is picking the children up:

- **Trusted pickup people** for the household appear as tappable cards with their photo and relationship — tap the person standing in front of you.
- **Household adults** also appear in a photo grid.
- **Other** lets you type a name (at least 2 characters) for someone not on the list, then tap **Check Out**.

If a typed name matches someone marked **Not Authorized** for that household -- the match is forgiving about capitalization, word order, and small typos -- the kiosk blocks the check-out with a **Not authorized for pickup** warning: *Rick Sanders is flagged as not authorized for pickup. Follow your child-safety procedure.* A staff member can choose **Override** to proceed anyway; the attendance record then shows the pickup person as "OVERRIDE: " followed by the typed name, so the exception is visible later.

Tapping a pickup person (or entering a name under **Other** and tapping **Check Out**) checks out the selected children. The check-out time and the pickup person's name are stored with each child's attendance record, and staff can see them in B1 Admin as **Checked Out** and **Picked Up By**. See [Check-In Details](../../b1-admin/attendance/recording-attendance.md#check-in-details).

:::info
Trusted and not-authorized pickup people are managed by church staff on each person's page in B1 Admin — see [Check-In Safety](../../b1-admin/attendance/checkin-safety.md#trusted-and-not-authorized-pickup-people).
:::

## Paging a Parent

Need a parent during the service -- a diaper change, a crying child? From the check-out screen on a manned station, staff can send a **page**: a text message to the child's parents or guardians through the church's texting provider.

1. Enter the child's security code (or find the family by name) so their check-in is on screen.
2. Tap **Page parent**.
3. Tap the preset message -- **Please come to Nursery.** (using the child's pickup room) or **Please come to check-in.** when no room applies -- or type a **Custom message** and tap **Send custom message**.
4. The kiosk reports **Sent to 2 phone(s). 0 skipped.** Parents who opted out of texts or have no mobile number are skipped. Tap **OK** to close.

If the church has no texting provider, the kiosk says **No SMS provider configured -- set one up in B1Admin Texting settings.**

## Reprinting Labels

If a nametag or pickup label is lost or damaged, staff on a manned station can reprint the family's labels from the check-out screen: enter the security code (or find the family by name), then tap **Reprint labels**. The reprint uses the same printer, label templates, and security code as the original check-in, and the kiosk confirms with **Labels sent to printer**. If the family's groups do not print labels, it says **No labels to print.**

When you find a family by name and the children were checked in at different times, each label keeps the code from its own check-in. **Reprint labels** is turned off if any of the check-ins on screen has no 4-character security code.

## Emergency Broadcast

In an emergency, staff can text the guardians of **every checked-in child** for the current service at once:

1. Open the kiosk [Admin Settings](../getting-started/admin-settings.md) (7 rapid taps on the header logo, plus the PIN if one is set).
2. Tap **Emergency broadcast**. This option works on any station, not only manned ones.
3. Tap the **service** to broadcast to. The kiosk's current service is pre-selected; the message goes to the guardians of everyone checked in to that service today.
4. Type the **Message** (at least 2 characters), then type **EMERGENCY** in the **Type EMERGENCY to confirm** field -- the **Send broadcast** button stays disabled until you do.
5. The kiosk reports **Sent to 42 phone(s). 3 skipped.** -- skipped means opted out of texts or no mobile number on file. Tap **OK** to close.

:::warning
The broadcast goes to every checked-in household for the selected service. Use it for genuine emergencies — evacuations, lockdowns, severe weather.
:::

## Related Articles

- [Completing Check-In](./completing-checkin.md) — where security codes and pickup labels come from
- [Check-In Safety](../../b1-admin/attendance/checkin-safety.md) — configuring capacities, ratios, pickup people, and the texting provider requirement
- [Printer Setup](../getting-started/printer-setup.md) — label printer configuration
- [Admin Settings and Kiosk PIN](../getting-started/admin-settings.md) — turning on manned station mode
