---
title: "Scheduling the Calendar"
description: "Set up a weekly or one-time schedule in FreePlay Admin's Calendar to play playlists, service plans, or provider folders on your screen groups, with default loops as fallback."
---

# Scheduling the Calendar

<div class="article-intro">

The **Calendar** page in FreePlay Admin controls what each screen group plays and when. Add a schedule for a playlist, a service plan, or a provider folder, and set it to repeat weekly or play one time. When nothing is scheduled, the group's default loop plays.

</div>

## Training Video

<YouTube id="DwXM9T9q3OU" title="Scheduling the Calendar in FreePlay" next="Setting Up FreePlay on Your TV" nextUrl="/docs/freeplay/getting-started" />

<div class="prereqs">
<h4>Before You Begin</h4>

- Create at least one screen group. See [Managing Screens and Groups](./managing-screens.md#screen-groups)
- [Build a playlist](./building-playlists.md), or have a plan type set up in B1 Admin

</div>

## Reading the Calendar

1. Go to **Calendar**.
2. Pick a screen group from the tabs along the top. Each tab shows how many schedules the group has.
3. The week view runs from Monday to Sunday, 6 AM to 10 PM, in half-hour rows. A red line marks the current time, and today's column is highlighted.
4. Use the arrows to move to the previous or next week, or click **Today** to come back to this week.

:::info
The grid draws the hours between 6 AM and 10 PM. A schedule that runs entirely outside those hours still plays on the screens, but it won't be visible on the week grid—keep schedules inside the visible hours if you want to click them directly on the calendar.
:::

The page subtitle shows the time zone used for the calendar. Schedules follow your church's time zone, which you set in B1 Admin under [Church Information](../../b1-admin/settings/church-settings.md#time-zone). If your church doesn't have a time zone set, FreePlay uses your campus's time zone. The calendar and your TVs use the same time zone, so a block placed at 9:00 AM on the calendar plays at 9:00 AM on the screen, even if your computer is set to a different time zone.

Schedules are color-coded by type. A legend explains the colors:

- **Default loop** - Hatched background, shown behind everything when the group has a default loop
- **Playlist**
- **Service plan**
- **Provider folder**

Each block shows its name, and taller blocks also show the times, whether it repeats (**weekly** or **once**), and what happens when it finishes early.

## Setting the Default Loop

The default loop plays on the group's screens whenever nothing is scheduled.

1. On the **Calendar** page, click **Default loop…** in the header. If a default loop is already set, the button shows **Default loop:** followed by the playlist's name.
2. Choose a **Playlist**, or choose **None — screen goes dark**.
3. Click **Save**.

## Adding a Schedule

There are three ways to start a new schedule:

- Click an empty spot on the calendar. The form opens with that day and half-hour as the **Start**, and an **End** one hour later.
- Click **Add schedule** in the header. The form opens for today, 9:00 AM to 10:00 AM.
- Choose **Add schedule** from the command palette (**Ctrl+K** or **⌘K**).

The form starts with the first playlist selected, the clicked day's weekday turned on under **Frequency**, and **Loop until the end time**.

Then fill in the form:

1. **Play** - Choose what plays:
   - **Playlists** - Any playlist you've built
   - **Service plans** - A plan type from B1 Admin, marked **(current plan)**. The screen plays whatever plan is current for that plan type each week, including GO! Curriculum lessons (customized ones too), which use the Go login linked to the plan type's ministry
   - **Provider folder…** - Opens **Choose a provider folder**. Browse to a folder and click **Use this folder**. To pick a different folder later, click **Change**
2. **Frequency** - Select the days of the week this schedule plays. For a single date instead, turn on **One time only** and pick the **Date**.
3. **Start** and **End** - The times the schedule starts and stops, in 5-minute steps. If the end time is earlier than the start time, the schedule runs past midnight into the next day (and the form displays a note confirming it).
4. **Playback behavior** - How slides advance and what to do when content finishes:
   - **Loop until the end time** - Starts over from the beginning. Good for signage loops, announcements, and countdowns
   - **Teacher paced** - Slides wait for the teacher's remote. The lesson stays up past the end time until the last slide finishes
   - **Play once, then go back to the default loop**
5. For repeating schedules, set **Starts** to the first date. Under **Ends**, choose **Never**, or choose **On date** and enter an **End date**.
6. Click **Save**.

:::info
**Teacher paced** replaced the older "hold the last slide" option. Schedules saved with that option now play as teacher paced.
:::

If something is missing, the form tells you what to fix, for example **Pick at least one day, or switch to One time.** or **End time can't be the same as start time.**

## Editing or Deleting a Schedule

1. Click the schedule's block on the calendar. The **Edit schedule** form opens.
2. Change any field and click **Save**, or click **Delete** to remove the schedule. Deleting a weekly schedule removes every week of it.

## Overlapping Schedules

If two schedules overlap, the form shows a warning: **Overlaps another schedule. The one that starts later wins.** While the later schedule is running, the screens play it. When it ends, they go back to the earlier schedule if it's still running.

## How Screens Pick Up Changes

Paired screens download everything scheduled for the next 7 days. They check FreePlay Admin for calendar, playlist, and plan changes about every 5 minutes. Content inside connected third-party providers refreshes whenever FreePlay starts or wakes up, every 15 minutes while actively playing a scheduled provider folder (such as a Dropbox or Google Drive signage folder), every 4 hours when idle or playing playlists/plans, or within 5 minutes after clicking **Sync now** on a screen or group in FreePlay Admin. You don't need to touch the TV after you edit the calendar. To see when a screen has everything it needs, check **Ready through** on the [Screens page](./managing-screens.md).

## Related Articles

- **[Building Playlists](./building-playlists.md)** - Create the playlists you schedule
- **[Scheduled Playback on the TV](./scheduled-playback.md)** - How teacher paced lessons and the remote work on the TV
- **[Managing Screens and Groups](./managing-screens.md)** - Add groups and check each screen's downloads
- **[Keeping Only Part of Every Lesson](/docs/b1-admin/serving/scheduling-lessons#keeping-only-part-of-every-lesson)** - Trim every scheduled lesson in a plan type to the parts your room plays
