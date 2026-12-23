---
title: "Managing Screens"
description: "Check which FreePlay TVs are online and ready for Sunday, then rename screens, move them to another calendar, or sync them in FreePlay Admin."
---

# Managing Screens

<div class="article-intro">

The **Screens** page in FreePlay Admin lists every TV paired to your church, with what it's playing now and whether it's ready for Sunday. Each scheduled screen follows one calendar, and several screens can share a calendar. You add and edit calendars on the [Calendars page](./scheduling-the-calendar.md).

</div>

## Training Video

<YouTube id="tCi6kxTF4DY" title="Pairing and Managing Screens in FreePlay" next="Scheduling the Calendar in FreePlay" nextUrl="/docs/freeplay/scheduled-mode/scheduling-the-calendar" />

<div class="prereqs">
<h4>Before You Begin</h4>

- Sign in to FreePlay Admin at [admin.freeplay.church](https://admin.freeplay.church)
- [Pair at least one screen](./pairing-a-screen.md)

</div>

## The Screens Page

Across the top, three numbers give you a quick health check:

- **Online now** - Screens that have checked in during the last 15 minutes
- **Ready for Sunday** - How many scheduled screens have everything downloaded through this coming Sunday
- **Needs attention** - Screens that are offline, missing files, or playing older content because a provider couldn't be reached. Those last ones show how many events **couldn't be updated**

The subtitle under the page title sums it up, for example **4 screens · 2 calendars · First Church**.

Below that, use **Search screens** to find a screen by label, calendar, or what it's playing. The filter chips narrow the list to **All**, **Scheduled**, **Manual**, **Needs attention**, or a single calendar. Switch between **Table** and **Grid** views with the toggle on the right; FreePlay Admin remembers your choice in this browser.

Each screen shows its:

- **Label** - The name you gave it, with the device model and FreePlay version underneath. A screen paired without a label reads **Unnamed screen**
- **Calendar** - The calendar a scheduled screen follows. Manual screens show **—**
- **Mode** - **Scheduled** or **Manual**
- **Now playing** - What's on screen right now. Manual screens show **Manual · controlled with TV remote**
- **Ready through** - The date the screen has downloaded through. If files didn't download, it shows **N files missing** instead. A new screen shows **Waiting for first sync**, and manual screens show **—**
- **Last seen** - When the screen last checked in, for example **3 min ago**. A screen that hasn't checked in for 15 minutes shows **Offline · 3 hr ago**, and one that never connected shows **Never seen**

Use **Present** (scheduled screens only) to play the screen's calendar in your browser, or **Edit** to change its settings. Click the label to open the screen's own page.

## The Saturday Email

FreePlay can email you on Saturday when a screen on a calendar isn't ready for Sunday. It is off until you turn it on:

1. On the **Screens** page, click **Saturday email**.
2. Turn on **Send the email**.
3. Under **Who gets it**, choose the people. Only people who can manage screens are listed.
4. Click **Save**.

Nothing is sent when every screen is ready.

## Viewing a Screen

Click a screen's label to open its page. On the left:

- The screen's label, device model, and FreePlay version, with pills for its calendar (for example **Lobby calendar**, which opens that calendar) and its mode
- A status line: **Online · last seen 2 min ago**, **Offline · last seen 3 hr ago**, or **N files missing · last seen ...**
- **Present in browser** (scheduled screens only) - Play this screen's calendar full screen in your browser, as it would look on the TV. See [Presenting from a Browser](./scheduled-playback.md#presenting-from-a-browser)
- **Sync now** (scheduled screens only) - Tell the TV to pull fresh content from connected third-party providers (such as newly dropped Dropbox or Google Drive files) on its next 5-minute check-in
- **Edit** - Change the label, calendar, or mode
- **More** > **Unpair** - Disconnect the TV. It goes back to showing a pairing code
- **Paired** - The date the TV was paired

The rest of the page has these sections:

- **Now and next** (scheduled screens) - What's playing now and until when, followed by up to six upcoming items from the next 7 days. If nothing is scheduled, it shows the default loop and when the next schedule starts, or **Nothing (screen is dark)**. Click **Open Lobby calendar** (named for the screen's calendar) to jump to it
- **Manual mode** (manual screens) - A reminder that someone picks content with the remote, and that **Edit** switches the screen to **Scheduled**
- **Downloads** (scheduled screens) - **Ready through** a date when everything is downloaded, or a table of the files that are missing. A screen that hasn't checked in yet says **This screen hasn't reported its downloads yet**
- **Device** - **Device ID**, **Platform**, **Model**, **App version**, **IP address**, **Schedule sync** (how often the TV checks in and its current manifest revision), **Storage** (used and free), **Last seen**, and **Mode**
- **Recent** - The latest activity the screen has reported, up to ten entries

:::tip
If a screen shows missing files, make sure it's online and has free storage. The TV downloads missing files on its own the next time it checks in.
:::

## Editing a Screen {#editing-a-screen}

1. Click **Edit** next to the screen, or on its page.
2. Change the **Label**, **Calendar**, or **Mode** (**Scheduled** or **Manual**).
3. Click **Save**.

Choosing another calendar moves the screen to it. Choosing **Manual** turns the **Calendar** field off, because a manual screen doesn't follow a calendar. You can also create a calendar from here with **＋ New calendar…** and a **New calendar name**.

## Related Articles

- **[Pairing a Screen](./pairing-a-screen.md)** - Add a new TV
- **[Scheduling the Calendar](./scheduling-the-calendar.md)** - Add calendars, set what each one plays, and its default loop
- **[Scheduled Playback on the TV](./scheduled-playback.md)** - What the "Ready through" date means on the TV itself
