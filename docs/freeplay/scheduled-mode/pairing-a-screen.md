---
title: "Pairing a Screen"
description: "Pair a FreePlay TV to a calendar in FreePlay Admin using the four-letter code on the TV, so it plays scheduled content on its own."
---

# Pairing a Screen

<div class="article-intro">

To put a TV on a calendar, pair it with **FreePlay Admin**. The TV shows a four-letter code. You enter that code at [admin.freeplay.church](https://admin.freeplay.church) and pick the calendar it should follow. You only do this once per TV.

</div>

## Training Video

<YouTube id="tCi6kxTF4DY" title="Pairing and Managing Screens in FreePlay" next="Scheduling the Calendar in FreePlay" nextUrl="/docs/freeplay/scheduled-mode/scheduling-the-calendar" />

<div class="prereqs">
<h4>Before You Begin</h4>

- Install and launch FreePlay on the TV. See [Getting Started](../getting-started/index.md)
- Have a ChurchApps login for your church so you can sign in to FreePlay Admin
- Optionally, [build a playlist](./building-playlists.md) and [schedule it](./scheduling-the-calendar.md) first so the TV has something to play right away

</div>

## Showing the Code on the TV

1. On the TV, open **Settings** at the bottom of the sidebar.
2. Select **Pair to a calendar**. The row shows **Not paired** when the TV isn't paired yet.
3. The **Pair this screen to a calendar** screen shows a QR code and a four-letter pairing code, with the message **Scan with your phone, or go to freeplay.church/pair and enter this code**.
4. Below the code, **Waiting for confirmation** pulses while FreePlay waits for you to finish pairing.

The code lasts 15 minutes, and a countdown below it shows how much time is left. When the time runs out, FreePlay shows a new code on its own. You can also select **Generate New Code** for a fresh one, or **Cancel** to go back to Settings.

## Pairing in FreePlay Admin

1. Scan the QR code with your phone, or go to **freeplay.church/pair** on any computer or phone. Sign in if you're asked to. FreePlay Admin opens the **Pair screen** form with the code already filled in.
   - You can also open the form yourself. Go to **Screens** in FreePlay Admin and click **Pair screen**.
2. Check the **Pairing code**. It's the four letters on the TV.
3. Enter a **Label** so you can tell this TV apart from the others, for example "Lobby left". This is optional.
4. Under **Calendar**, choose the calendar this TV should follow. Several screens can share one calendar. To start a new one, choose **＋ New calendar…** and enter a **New calendar name**. If you opened the form from **Pair a screen** on a calendar, that calendar is already chosen.
5. Under **Mode**, leave **Scheduled** selected. The TV will play its calendar on its own.
6. Click **Pair**.

The TV shows **Connected!** and then **Loading your schedule...**. It downloads what's scheduled and starts playing. See [Scheduled Playback on the TV](./scheduled-playback.md).

:::info
If FreePlay Admin says **That code didn't match a TV**, check the code on the screen. If it has expired, use the new code the TV is showing now.
:::

### Scheduled vs. Manual

The **Mode** setting has two options:

- **Scheduled** - Plays its calendar on its own. Nobody has to press Start.
- **Manual** - Someone browses and plays content with the TV remote instead of following a calendar. A manual screen still appears in your **Screens** list (with the **Calendar** field turned off), and on the TV it opens your connected provider library (or the **Providers** screen) instead of the scheduled player. Switching a scheduled screen to **Manual** under **Edit** takes it off the calendar without unpairing it from your church.

You can switch a screen's mode later from **Edit** on the [Screens page](./managing-screens.md).

## Pairing to a Service Plan Instead

The code on the **Pair this screen to a calendar** screen also works in B1 Admin. If you enter it there and pick a plan type under **Show Plans For**, the TV follows that plan type in [Plan Mode](../plan-mode/index.md) instead of a calendar. See [Pairing Your Device](../plan-mode/device-pairing.md).

## Changing or Unpairing from the TV {#changing-or-unpairing-from-the-tv}

Once the TV is paired, the **Pair to a calendar** row in **Settings** shows the name of the calendar it follows. Select the row to open the **This screen follows** dialog (for example **This screen follows Lobby**), which has three options:

- **Back to schedule** - Close the dialog and go back to the scheduled player. Nothing about the pairing changes.
- **Unpair** - Stop following a schedule. FreePlay opens the **Providers** screen.
- **Pair to a different calendar** - Unpair, then show a new pairing code so you can pair the TV again.

:::warning
Unpairing removes the files FreePlay downloaded for that calendar.
:::

## Unpairing from FreePlay Admin

1. Go to **Screens** and click the screen's label.
2. Click **More**, then **Unpair**.
3. Click **Unpair** again to confirm.

The TV goes back to showing a pairing code. Pair it again whenever you want it back.

## Related Articles

- **[Managing Screens](./managing-screens.md)** - Rename a screen, move it to another calendar, or check its downloads
- **[Scheduling the Calendar](./scheduling-the-calendar.md)** - Decide what the calendar's screens play
- **[Choosing a Pairing Mode](../getting-started/pairing-modes.md)** - Compare Scheduled Mode with Plan Mode and browsing providers yourself
