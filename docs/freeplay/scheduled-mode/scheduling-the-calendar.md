---
title: "Scheduling the Calendar"
description: "Add calendars in FreePlay Admin, pair screens to them, and schedule weekly or one-time events that play playlists, service plans, or provider folders, with a default loop between events."
---

# Scheduling the Calendar

<div class="article-intro">

The **Calendars** page in FreePlay Admin controls what your screens play and when. Each calendar is a weekly schedule, usually for one place like the Lobby or Kids Wing, and every screen paired to it plays what's on it. Add an event for a playlist, a service plan, or a provider folder, and set it to repeat weekly or play one time. Between events, the calendar's default loop plays.

</div>

## Training Video

<YouTube id="DwXM9T9q3OU" title="Scheduling the Calendar in FreePlay" next="Setting Up FreePlay on Your TV" nextUrl="/docs/freeplay/getting-started" />

<div class="prereqs">
<h4>Before You Begin</h4>

- Sign in to FreePlay Admin at [admin.freeplay.church](https://admin.freeplay.church)
- [Build a playlist](./building-playlists.md), or have a plan type set up in B1 Admin

</div>

## Adding a Calendar

1. Go to **Calendars**.
2. If you don't have a calendar yet, click **Add calendar**. Otherwise click the **Add calendar** tab at the end of the calendar tabs.
3. Enter a **Name**, usually a place, like "Lobby" or "Kids Wing".
4. Choose a **Default loop** playlist, or leave it on **None — screens go dark**. The default loop plays whenever nothing is scheduled.
5. Click **Add calendar**.

You can also add a calendar while you pair or edit a screen by choosing **＋ New calendar…** in the **Calendar** field, or by choosing **Add calendar** from the command palette (**Ctrl+K** or **⌘K**).

:::info
Calendars used to be called **screen groups**, and they were managed from a **Groups** view on the **Screens** page. Each group is now a calendar on the **Calendars** page, with the same screens, schedule, and default loop. Old links to the calendar or the groups view open the **Calendars** page.
:::

## Reading a Calendar

1. Go to **Calendars**.
2. Pick a calendar from the tabs along the top.
3. Under the tabs, a summary shows:
   - **Screens on this calendar** - Each screen paired to it. Click one to open it. If there are none, click **Pair a screen** to open the pairing form with this calendar already chosen
   - **Between events** - **Plays** followed by the default loop's name, or **Screens go dark**. Click **Change** or **Set a default loop** to pick one
   - **Sync screens** - Shown when screens are on the calendar. See [How Screens Pick Up Changes](#how-screens-pick-up-changes)
   - **Settings** - Rename the calendar, change its default loop, or delete it
4. The week view runs from Monday to Sunday in half-hour rows, 6 AM to 10 PM. If an event starts earlier or ends later, the grid grows to show it. A red line marks the current time, and today's column is highlighted.
5. Use the arrows to move to the previous or next week, or click **Today** to come back to this week.

The page subtitle shows the time zone used for the calendar. Events follow your church's time zone, which you set in B1 Admin under [Church Information](../../b1-admin/settings/church-settings.md#time-zone). If your church doesn't have a time zone set, FreePlay uses your campus's time zone. The calendar and your TVs use the same time zone, so a block placed at 9:00 AM on the calendar plays at 9:00 AM on the screen, even if your computer is set to a different time zone.

Events are color-coded by type. A legend explains the colors:

- **Default loop** - Hatched background, shown behind everything when the calendar has a default loop
- **Playlist**
- **Service plan**
- **Provider folder**

Each block shows its name, and taller blocks also show the times, whether it repeats (**weekly** or **once**), and what happens when it finishes early. Provider folders show the folder's name.

## Adding an Event

There are three ways to start a new event:

- Click an empty spot on the calendar. The form opens with that day and half-hour as the **Start**, and an **End** one hour later.
- Click **Add event** in the header. The form opens for today, 9:00 AM to 10:00 AM.
- Choose **Add calendar event** from the command palette (**Ctrl+K** or **⌘K**).

The form's title names the calendar, for example **Add event · Lobby**. It starts with the first playlist selected, the clicked day's weekday turned on, and **Loop until the end time**.

Then fill in the form:

1. **Play** - Choose what plays:
   - **Playlists** - Any playlist you've built
   - **Service plans** - A plan type from B1 Admin, marked **(current plan)**. The screen plays that week's plan for the plan type, including GO! Curriculum lessons (customized ones too), which use the Go login linked to the plan type's ministry
   - **Provider folder…** - Opens **Choose a provider folder**. Browse to a folder and click **Use this folder**. To pick a different folder later, click **Change**
2. **Repeats every week on** - Select the days of the week this event plays. For a single date instead, turn on **One time only** (the heading changes to **Happens once**) and pick the **Date**.
3. **Start** and **End** - The times the event starts and stops, in 5-minute steps. If the end time is earlier than the start time, the event runs past midnight into the next day, and the form shows **Runs past midnight into the next day.**
4. **How it plays** - How slides advance and what to do when content finishes:
   - **Loop until the end time** - Starts over from the beginning. Good for signage loops, announcements, and countdowns
   - **Teacher paced** - Slides wait for the teacher's remote. The lesson stays up past the end time until the last slide finishes
   - **Play once, then go back to the default loop**
5. For repeating events, set **Starts** to the first date. Under **Ends**, choose **Never**, or choose **On date** and enter an **End date**.
6. Click **Save**.

:::info
**Teacher paced** replaced the older "hold the last slide" option. Events saved with that option now play as teacher paced.
:::

If something is missing, the form tells you what to fix, for example **Pick at least one day, or turn on One time only.** or **End time can't be the same as start time.**

## Editing or Deleting an Event

1. Click the event's block on the calendar. The **Edit event** form opens.
2. Change any field and click **Save**, or click **Delete** to remove the event.
3. For an event that repeats, FreePlay Admin asks whether to delete it, or change what plays, its times, or how it plays, for **This week only** or **Every week**. Changes to its days or dates always apply to the whole event.

## Overlapping Events

If two events overlap, the form shows a warning: **Overlaps another event. The one that starts later wins.** While the later event is running, the screens play it. When it ends, they go back to the earlier event if it's still running.

## Renaming or Deleting a Calendar

1. Pick the calendar's tab and click **Settings**. The **Calendar settings** dialog opens.
2. Change the **Name** or **Default loop** and click **Save**.
3. To remove the calendar, click **Delete** and confirm.

:::warning
Deleting a calendar deletes its events too. Screens paired to it go dark until you move them to another calendar. The confirmation tells you how many screens follow it.
:::

To move a screen to a different calendar, edit the screen. See [Editing a Screen](./managing-screens.md#editing-a-screen).

## How Screens Pick Up Changes {#how-screens-pick-up-changes}

Paired screens download everything scheduled for the next 7 days. They check FreePlay Admin for calendar, playlist, and plan changes about every 5 minutes. Content inside connected third-party providers refreshes whenever FreePlay starts or wakes up, every 15 minutes while actively playing a scheduled provider folder (such as a Dropbox or Google Drive signage folder), and every 4 hours when idle or playing playlists or plans.

To pull new provider content sooner, click **Sync screens** on the calendar. Every screen on it checks for new content within 5 minutes. To sync a single screen, click **Sync now** on its page. You don't need to touch the TV after you edit the calendar. To see when a screen has everything it needs, check **Ready through** on the [Screens page](./managing-screens.md).

## Related Articles

- **[Building Playlists](./building-playlists.md)** - Create the playlists you schedule
- **[Pairing a Screen](./pairing-a-screen.md)** - Pair a TV to a calendar
- **[Scheduled Playback on the TV](./scheduled-playback.md)** - How teacher paced lessons and the remote work on the TV
- **[Managing Screens](./managing-screens.md)** - Move a screen to another calendar and check its downloads
- **[Keeping Only Part of Every Lesson](/docs/b1-admin/serving/scheduling-lessons#keeping-only-part-of-every-lesson)** - Trim every scheduled lesson in a plan type to the parts your room plays
