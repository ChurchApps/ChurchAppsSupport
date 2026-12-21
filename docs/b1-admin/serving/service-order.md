---
title: "Service Order in B1 Admin"
sidebar_label: "Service Order"
description: "Set up a B1 Admin service order for a worship plan: add songs, lessons, and custom items, arrange them into sections, and print the run sheet."
---

# Service Order

<div class="article-intro">

The service order defines the sequence of elements in your worship service. Use it to lay out everything from the opening song to the closing prayer, so your entire team knows the flow of the service ahead of time.

</div>

## Training Video

<YouTube id="U_SQeSjFvfQ" title="Building the Service Order and Song Library in B1" next="Plan Templates, Tasks, and Workflows in B1" nextUrl="/docs/b1-admin/serving/plan-templates" />

<div class="prereqs">
<h4>Before You Begin</h4>

- [Create a service plan](./plans.md) for the date you want to build a service order for
- Optionally, add [songs](./songs.md) to your library so you can link them directly into the service order

</div>

## Accessing the Service Order

1. Go to **Serving** and select your ministry.
2. Click on a **plan type**, then open a specific **plan**.
3. The plan page shows a preview of the **Order of Service**. Click **Edit order of service** (or **View order of service** if you can't edit the plan) to open the full order of service on its own page. Click **Back to plan** to return.

To work through several weeks in a row, use the arrows beside the service date at the top of the page. They open the order of service of the previous or next plan of the same plan type.

## Building Your Service Order

The service order is a list of items arranged in the sequence they will occur during the service. Common elements include:

- Worship songs
- Prayers
- Scripture readings
- Announcements
- Sermon or message
- Offering
- Closing

## Adding Items to the Service Order

1. On the **Order of Service** page, click **Add** and choose what to add: **Add Section** (a heading that groups items), **Item** (a custom item), **Song** (from your library), or **Add From Lesson**. You can also click **Add Section** directly.
2. To add something inside a section, use the add menu on that section's header and choose **Song**, **Item**, or **External Item**.
3. Enter the details for the item, such as the title and any notes.
4. Click **Save**.

:::tip
You can add songs directly from your [Songs](./songs.md) library. This links the song details, including lyrics and arrangements, to your service plan so your worship team has everything they need. When you pick a song, each key choice shows the arrangement name next to the key, so arrangements that share a key are easy to tell apart.
:::

### Copying from a Previous Plan

To reuse an order of service you already built, click **Copy from Previous Plan** on the **Order of Service** page, pick one of the earlier plans in the same ministry, and click **Copy**. Before you copy, the dialog lists the earlier plan's sections and items so you can check you picked the right one. Positions and service times carry over only when their names match exactly one position or service time in this plan; any that don't are listed in orange under **Unmatched**, and you'll need to set those on the copied items yourself. Its sections and items are added after whatever this plan already has; the earlier plan is not changed.

### Importing Multiple Items from an External Provider

Choosing **External Item** (or **Add From Lesson**) opens a browser for your linked lesson providers instead of a single-item form. Browse (or search) into a provider's content, and check the box next to each section or action you want. The dialog tracks how many you have selected (for example, "3 selected") -- click **Import (3)** to add all of them to the service order at once, instead of repeating the add-item flow for each one.

Some providers, such as GO! Curriculum, Dropbox, Google Drive, and OneDrive, deliver a lesson as a set of files (videos, slides, images) rather than sections. When you browse one of these in **Add From Lesson**, the files appear alongside the folders -- click a file to add it to the service order as its own item.

:::tip
This is the fastest way to pull a whole lesson's worth of sections and cues into a service order in one pass, rather than adding each item individually.
:::

### Customizing a Linked Lesson

To link a whole lesson to the plan, click **Associate Lesson** above the order of service and pick the lesson. The lesson's name then appears above the order of service with an **Unlink** link to remove it. (Plans created with [Schedule Lesson](./scheduling-lessons.md) are already linked.)

When a plan has a lesson linked to it, the order of service first shows a **Lesson Preview** of that lesson. Click **Customize** (or add a section, item, or song) to copy the lesson's sections into the plan so you can edit them. For lessons that are just a list of files, such as GO! Curriculum lessons, the files are grouped under a section named after the lesson, so you still have a section bar to add your own items into.

### Editing an Item's Details

Click the pencil icon on an item to open its edit dialog (**Edit Item**, **Edit Song**, **Edit Header** for a section, or **Edit Add-On** for a file from a provider). Depending on the kind of item you can set:

- **Name** and **Description** -- what the row says. For a song, the description starts as the artist and the key you picked.
- **Minutes** and **Seconds** -- how long the item runs. See [Timing and Media](#timing-and-media).
- **Position** -- the serving position responsible for this item, so the volunteer covering it is shown next to it (see [Linking an Item to a Position](#linking-an-item-to-a-position)). This dropdown only appears once the plan has positions.
- **Include in services** -- which service times the item appears in, when the plan has more than one (see [Including Items in Specific Service Times](#including-items-in-specific-service-times)).

Click **Save**. The dialog also has **Delete** and, for anything but a section header, **Duplicate**, which adds a copy right after the original.

### Linking an Item to a Position {#linking-an-item-to-a-position}

Setting a **Position** on an item or section header connects the service order to the serving team: the order of service shows the assigned volunteer's name beside the row (or the position's name if nobody is assigned yet), and the printed plan does the same when **Show volunteer names on signup page** is on.

1. Add the positions first on the plan's serving team page (see [Assigning Team Members](./plans.md#assigning-team-members)).
2. Back on the order of service, click the pencil icon on the item or section header.
3. Choose the position from **Position** (listed as category and name, for example "Worship - Worship Leader"), or **None** to clear it.
4. Click **Save**.

Set it on a section header (for example "Worship" led by the worship leader, "Message" by the speaker) when one person owns a whole part of the service, and on individual items when they are handled by different people.

### Viewing a Song's Chart from the Service Order

Click a song's title in the order of service to open its song dialog without leaving the plan. The dialog shows the song's details on the right and, on the left:

- **Files** -- anything attached to the key chosen for this plan: PraiseCharts downloads for that key (see [Importing from PraiseCharts](./songs.md#importing-from-praisecharts)), external links, and audio tracks you can play right there.
- **Lyrics** -- the arrangement's chord chart, in the key chosen for this plan. Use the **Key** dropdown above it to transpose on the fly.

The details on the right use the plan's arrangement and key: **Key Signature** shows the key chosen for the plan (or the key you transposed to), and **BPM**, **Meter**, and **Length** come from the arrangement when it has them, falling back to the song's library details. When you add a song to the plan, the item's length is also taken from the arrangement you picked.

Click **Close** to return to the order of service. This is the same view your team gets when they open the song from a plan in the member app.

## Reordering Items

Drag items by the handle on the left of each row to rearrange the order — drop onto the blue line where you want the item to land, or onto a section header to move it into that section. The sequence shown on screen is the order your team will follow during the service.

If you move or change something by mistake, click **Undo** next to the **Order of Service** heading to put the order back the way it was before your last change. If someone else changed the same item while you had the page open, B1 shows "This item changed. Review the refreshed order before editing." and reloads the order instead of overwriting their change.

### Quick Edit {#quick-edit}

To make small changes without opening the full edit dialog, click an item's length (shown underlined with dots on the right of the row). A bar opens under the item with:

- **Minutes** and **Seconds** -- the item's length.
- **Default position** -- the [position linked to the item](#linking-an-item-to-a-position), or **—** for none.
- **Key** -- for a song, switch to another key of the same arrangement.
- **Insert below**, **Move up**, and **Move down** -- add an item after this one, or move it one place without dragging (handy on a phone).

Click **Save** to keep your changes, or **Cancel** (or press Esc) to close the bar.

## Editing a Lesson Section

Lesson and curriculum sections (for example, "Large Group" or "Engage 1") hold their own script lines, slides and videos. To change what is inside one, click the section in the service order. The section opens showing everything in it: spoken and instruction lines appear as full text marked **Say**, **Do** or **Note**, and slides or videos appear with a thumbnail.

- Click the **x** beside any line to take it out of your plan. It stays in the list, crossed out, with an arrow to put it back.
- Click any text to reword it. A reworded line offers **restore original wording**.
- Click **Save**. The section stays a single row in your service order, with a small label such as **6 of 8 items** showing that you have customized it, and its running time updates.

Open the section again at any time to see your changes, put lines back, or choose **Restore original section** to undo all of them. Your edits only affect your plan -- the original lesson is never changed -- and they carry through to printed plans and to what your volunteers see.

If you need an item from the section as its own row (for example, to place a song between two lines), click the arrow at the right end of the section row to show its contents as separate rows. Click the arrow on the first of those rows to fold them back into one. This works the same way for content from any connected provider.

Volunteers assigned to an item show up next to it in the service order, so anyone reviewing the plan can see who's covering each part at a glance.

## Timing and Media

Each item and section shows how long it runs and when it starts:

- Next to the **Order of Service** heading, B1 shows the total length of the order and, for the selected service time, the clock time it **Ends at**. When the service time has an end time, you also see how much time is **remaining** or, in red, how far the order runs **over**.
- If the plan has service times, a **Viewing as** list appears above the order of service. With a service time selected (the first one is selected for you), the left rail shows the actual **clock time** each item starts in that service (for example, 9:14 AM). Choose **Run Times** to see the elapsed time from the start of the service instead, which is also what the rail shows when the plan has no service times.
- Section headers total up the running time of everything inside them.
- Songs and custom items count toward this schedule once you enter **Minutes**/**Seconds** on the item's edit screen.
- Items you add from your media library (images or video clips) show a **thumbnail** and are timed automatically — a video's duration is measured from the file itself, while an image contributes a ~5:00 planning estimate (shown in italics) since it stays on screen until an operator advances it. You can still edit either one to a specific duration.

## Editing and Removing Items

- Click the pencil icon on any item (or on a section header) to **edit** its details (see [Editing an Item's Details](#editing-an-items-details)).
- Click the trash icon on an item, or on a section header, to **delete** it after confirming. Deleting a section also removes the items in it. You can still delete from the edit dialog too.
- Click the copy icon on an item to **duplicate** it.

:::info
The service order is specific to each plan. Changes you make here only affect the selected plan and will not alter other plans or your song library.
:::

### Bulk Selecting and Deleting Items

To clear out several items in a section at once instead of deleting them one by one:

1. Click **Select items** on the section header.
2. Check the items you want to remove, or check **Select all in section** to grab everything directly under that section.
3. Click **Delete Selected** and confirm.
4. Click **Done selecting** to exit selection mode.

:::info
Bulk select only applies to a section's direct children, not items nested inside a sub-section folder.
:::

## Including Items in Specific Service Times

If your plan has more than one service time (for example, an 8 a.m. and 10 a.m. service), you can choose which services each item should appear in. This is useful when an announcement is only relevant to one service, or when a song is sung in one service but not another.

1. Open a plan that has two or more service times. The plan page lists them under **Times**, where you can also add more (see [Service Times](./plans.md#service-times)).
2. On the **Order of Service** page, click an item's pencil icon to edit it.
3. Under **Include in Services**, you will see a checkbox for each service time, labeled with the time.
4. Uncheck any service where the item should be skipped.
5. Click **Save**.

By default, every item is included in every service. An item left out of some services shows a chip on its row, such as **9:00 AM only**, or **Excluded from all services** if every box is unchecked, and the running times for each service skip it. When you print the plan, each service gets its own time column, and an item left out of a service shows a dash in that column instead of a start time.

:::tip
The **Include in Services** section only appears when the plan has more than one service time. If you only see one service, click **Add time** under **Times** on the plan page to add additional services first.
:::

### Showing a Different Position per Service

If an item has a **Position** set, each checked service time in **Include in Services** also gets its own **Position for this service** dropdown. Use it when the same section is covered by a different volunteer at each service -- leave it set to **Same as above** to keep the item's default position, or pick a different position to override it just for that service time.

## Sharing the Service Order

Once your service order is complete, you can print the full plan (including the service order) with the **Print** button at the top of the plan page. This gives your team a complete rundown of the service, headed with your church's name and the plan's name. When the plan's **Show volunteer names on signup page** setting is on (see [Plan Settings](./plans.md#plan-settings)), each item and section header with a **Position** also prints with the names of the volunteers assigned to that position next to it (or the position's name, if nobody is assigned yet), so your team can see who's covering that section without opening the app. If a heading's position is overridden for specific services, the print shows each distinct result across the services on that plan (for example, "Worship Team / Youth Team").

## Next Steps

- Manage your worship repertoire on the [Songs](./songs.md) page
- Assign volunteers to the service in the plan's [Serving Team Assignments](./plans.md#assigning-team-members) section
- Create [Tasks](./tasks.md) for any follow-up items related to the service
