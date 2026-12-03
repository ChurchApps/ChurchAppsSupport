---
title: "Scheduling Lessons from Lessons.church in B1 Admin"
sidebar_label: "Scheduling Lessons"
description: "Link Lessons.church to B1 Admin, then schedule lessons, bulk-schedule a series, or apply a year plan to a ministry's service plans."
---

# Scheduling Lessons from Lessons.church

<div class="article-intro">

B1 Admin integrates directly with [Lessons.church](https://lessons.church) so you can schedule curriculum for your classrooms right inside your service plans. This keeps everything — volunteers, assignments, and lesson content — in one place.

</div>

## Training Video

<YouTube id="weuZJQwA6w0" title="Reusing a Lesson Trim for Every Week in B1" next="Plan Templates, Tasks, and Workflows in B1" nextUrl="/docs/b1-admin/serving/plan-templates" />

<div class="prereqs">
<h4>Before You Begin</h4>

- Set up your ministries in the Serving area
- Have an active [Lessons.church](https://lessons.church) account — sign up there first if your church doesn't have one yet

</div>

:::tip Follow a guided walkthrough
Want to see the full setup from start to finish? Our **<a href="/guides/freeplay-b1admin" target="_blank">step-by-step guide</a>** covers linking providers, scheduling a lesson, and connecting FreePlay to your classroom TV — with short videos and written steps you can check off as you go.
:::

## Step 1 — Link Your Lessons.church Account {#link-your-lessonschurch-account}

This is a one-time setup per ministry. You need to connect your Lessons.church account before you can browse and schedule content.

1. Log in to [B1 Admin](https://admin.b1.church/) and go to **Serving**
2. Open the ministry you want to connect (e.g., Children's Ministry)
3. Scroll down to the **Content Providers** section
4. Click **Link New Provider**
5. Select **Lessons.church** from the list
6. A device authorization screen will appear with a code
7. Go to [lessons.church](https://lessons.church), log in, and enter the code to authorize the connection
8. Once approved, you will see **Linked** under Lessons.church in B1 Admin

:::info
The Content Providers section is per ministry. If you run multiple ministries (e.g., Children's and Youth), you will need to link Lessons.church for each one separately.
:::

Lessons.church is not the only option. The same **Link New Provider** list also offers other curriculum and file sources, including SignPresenter, The Bible Project, Jesus Film Project, GO! Curriculum, Dropbox, Google Drive, and OneDrive. Link any of them the same way, and they appear as providers you can switch to when selecting a lesson. Providers that need a login use one of two flows: a device code you enter on the provider's site (like Lessons.church above), or a sign-in popup window (allow popups for B1 Admin if the dialog reports *"Failed to open popup. Please allow popups for this site."*). A provider that doesn't need an account is linked as soon as you pick it.

### Managing Linked Providers

Each linked provider is listed in the **Content Providers** card with its logo, the words **Linked**, and, for accounts that expire, an **Expires:** date. When a login has lapsed the line reads **Token expired - please re-link** instead, and lessons from that provider stop loading until you fix it.

- Click the **Refresh** icon to sign in to the provider again without unlinking it. Use this when you see **Token expired** or when the provider's content stops appearing.
- Click **Unlink** to disconnect the provider from this ministry. Plans that already contain its lessons keep their order of service, but new lessons can't be browsed until it is linked again.
- **Link New Provider** only offers providers that aren't linked yet.

### Adding a Custom Provider {#adding-a-custom-provider}

If your church publishes its own media library as a provider config file (a `.json` file hosted at an `https://` address), you can add it to the **Link New Provider** list for every ministry in your church. You need the **Edit Church Settings** permission.

1. Open the Content Providers section of Settings. Either click **Custom Providers** at the bottom of the **Link New Provider** window, or choose **Settings > Settings** from the [Jump menu](../introduction.md#getting-around-with-the-jump-menu) and click **Content Providers** in the left-hand list.
2. Click **Add Provider**.
3. Enter the file's address in **Config URL** and click **Add Provider**. B1 Admin loads and checks the file first. An address that doesn't start with `https://` or a file that isn't a valid provider config is rejected with a message saying why.

The provider then appears in each ministry's **Link New Provider** list, and in its **Content Providers** card once linked, with a **Custom** tag. Link it like any other provider.

Back in the Content Providers section of Settings, each custom provider is listed with its name and address. A **Could not reach URL** tag means B1 Admin couldn't load the file the last time it tried. Click **Refresh config** after you change the file so B1 Admin picks up the new version, or **Delete** to remove the provider from your church.

:::info
The provider file format is described in the [custom provider guide](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md) (the **Learn how to create one** link in the add form). The same file can also be added to a FreePlay TV; see [Adding a Custom Provider](../../freeplay/content-providers/connecting-providers.md#adding-a-custom-provider) in the FreePlay docs. Custom providers you add here also appear on the **Providers** page in FreePlay Admin, and ones added there appear here (see [Custom Providers](../../freeplay/scheduled-mode/building-playlists.md#custom-providers)).
:::

## Step 2 — Schedule a Lesson

Once linked, you can schedule lessons directly from Plans.

1. In B1 Admin, go to **Serving → Plans**
2. Select your ministry tab and click **Add Plan Type** (or **Create Plan Type** if the ministry has none yet) — give the plan type a name such as Children's Church or Sunday School
3. Click on the plan type you just made and click **Schedule Lesson**. From that menu you can schedule one lesson, bulk-schedule a series, or **Apply Year Plan** to drop in a published year sequence from Lessons.church.
4. Select the **Scheduled Date** for the lesson (defaults to the upcoming Sunday)
5. Click **Select Lesson** — a content browser dialog opens
6. The dialog opens with **Lessons.church** selected as the provider (or the provider used for this plan type's earlier lessons). If you have linked other providers, you can switch between them at the top of the dialog
7. Browse through the content:
   - Select a **Program** (e.g., "Bible Stories for Kids")
   - Select a **Study** within that program (e.g., "Creation and Early Stories")
   - Select the specific **Lesson**
   - Select the **Venue** — this is the age-group version of the lesson

   Other providers organize content differently. For example, **GO! Curriculum** starts with **Elementary** or **Preschool**, then a series, then the lesson itself — there is no venue to pick.
8. Click **Associate Lesson** to confirm
9. Choose your **copy option** for volunteers:
   - **Nothing** — fresh plan, no volunteers carried over
   - **Positions Only** — copies volunteer roles from the previous plan but not who is assigned
   - **Positions and Assignments** — copies both roles and assigned volunteers *(most common)*
10. Click **Save**

The plan is created and named automatically (e.g., "Feb 23 - Elementary"). Volunteers can open the plan to see their assignments and review the lesson content before Sunday.

:::warning
Make sure to select the correct **Venue** for your classroom's age group. Choosing the wrong venue means your volunteers will see content designed for a different age level.
:::

## Bulk Schedule a Series

To schedule several lessons from the same series at once, click **Schedule Lesson → Bulk Schedule**:

1. Under **Starting Lesson**, click **Select Lesson** and pick the first lesson you want to schedule
2. Set the **Start Date** and choose an **Interval** (**Weekly** or **Bi-Weekly**)
3. Choose what to copy from the previous plan (**Nothing**, **Positions Only**, or **Positions and Assignments**)
4. Review the list — the starting lesson and the rest of its series, each with a date. Uncheck any you want to skip
5. Click **Save** to create one plan per lesson

For Lessons.church, the list also shows the **Venue** each lesson will use, matched by name to the venue you picked for the starting lesson (if a lesson doesn't have that venue, another is used and marked **substituted**). Providers whose lessons have no venue level, such as GO! Curriculum, schedule the lessons directly and the Venue column is hidden.

## Keeping Only Part of Every Lesson

If your classroom uses the same parts of every lesson (for example the opening video, the memory verse, and the story questions) and runs the rest live, you can save that trim once per plan type instead of editing every plan:

1. Open one scheduled lesson's plan, click **Edit order of service**, and click **Customize**
2. Delete the sections you don't use, as you normally would. To keep only one step of a section, such as the memory verse video, expand that section into its steps and delete the others
3. Under the order of service, click **Use this for every lesson in Elementary** (the link names your plan type)
4. Check the list of parts to keep. Leave **Also trim the upcoming lessons already scheduled** checked to trim the lessons you have already scheduled into this plan type (this replaces their order of service)
5. Click **Save**

From then on, every lesson scheduled into that plan type with **Schedule Lesson**, **Bulk Schedule**, **Apply Year Plan**, or **Associate Lesson** (on a plan's order of service) comes out already trimmed to the same parts, so FreePlay plays only those parts on the classroom TV. Parts are matched by name, so a section that is renamed slightly ("Bible Story Questions" instead of "Big Bible Story Questions") is still found. A step inside a section whose name changes every week, like a memory verse video named after its reference, is kept by its place in the section.

When a lesson doesn't fit the pattern (a part is missing, has no video or image that week, or was kept by its place instead of its name), that plan is still trimmed to what matched and is flagged: a warning appears under the plan in the plan list and at the top of the plan page, and the ministry's leaders get a notification. Check that plan's order of service before Sunday. The warning goes away when you edit the order of service or click **Dismiss**. If nothing in a lesson matches, the lesson is left whole and flagged.

Plans that already have an order of service are not changed when they are scheduled. To change the saved trim, customize another plan and click **Replace the saved trim for Elementary** (again named for your plan type). To stop trimming, open the plan type's **Edit** dialog and click **Clear** next to **Lesson trim**.

## GO! Curriculum Leader Guides

When you schedule a GO! Curriculum lesson, the plan's service order is built from the lesson's **Large Group** leader guide: each part of the guide becomes a section, and each step inside it is listed with its type (such as say, do, play, or note) and its text. Steps that play a video or other media carry that file with them, so it plays in order. (A lesson without a Large Group guide falls back to a plain list of its media files.)

Each series that has small group material also starts with a **Small Group Guides** folder. Open it and pick a lesson to schedule that lesson's **Small Group** guide, named like "Lesson Name - Small Group" -- useful for a separate small group plan type. Small Group guides are mostly discussion steps and usually have no media. Because the folder is listed first, bulk scheduling a series from one of its lessons never picks it up.
## Apply a Year Plan

If a curriculum publisher has published a year plan on Lessons.church, you can load the whole sequence onto this plan type in one step:

1. Click **Schedule Lesson → Apply Year Plan**
2. Choose the published year plan
3. If the plan is calendar-anchored (for example Ark Kids), choose the **target year**. Easter and Christmas studies land on that year's dates. Adjust the first and last class dates if you are only scheduling part of the year.
4. If the plan is not calendar-anchored, set the first class date (week 1 lands on that date; later weeks are seven days apart) and how many weeks to write (12, 24, 44, or 52)
5. Optionally copy volunteer positions from the previous plan
6. Preview the list. Uncheck any week you do not want — later lessons in that stretch move onto the next open Sunday instead of leaving a hole. Dates that already have a plan are skipped the same way for calendar-anchored plans.
7. Save. Each week becomes a serving plan you can edit as usual — change the lesson, volunteers, or date — and FreePlay will play whatever is on that week's plan.

:::tip
**Plan ahead** — You can schedule multiple weeks of lessons at once so your team can prepare in advance. Use the past lesson list in the plan view to avoid accidentally repeating content.
:::

## Customizing Lesson Content

Once a lesson is scheduled, you can tailor it for your specific classroom — remove sections that don't apply, hide roles your room doesn't use, or reorder the content to match your preferred flow. Customizations can be saved for just one classroom or applied across all classrooms at your church.

See the [Customizing Lessons](/docs/lessons-church/customization/customizing-lessons) guide for step-by-step instructions.

## Playing Lessons on a Classroom TV with FreePlay

Scheduling a lesson in B1 Admin pairs perfectly with **[FreePlay](/docs/freeplay/)** — ChurchApps' free media player for classroom TVs and Fire Sticks. When your plan is set up, FreePlay can pull the lesson content directly from Lessons.church and play it full-screen in the classroom. Your teacher controls the pace with a TV remote, advancing through videos and slides as the lesson flows.

This means your volunteers see the plan on their phones while the content plays on the room's TV — no separate setup, no USB drives, no last-minute scrambling.

[Learn how to connect FreePlay to a content provider →](/docs/freeplay/content-providers/connecting-providers)

## Don't See Your Curriculum Provider?

The list of available providers is growing. If your church uses a curriculum provider that isn't showing in B1 Admin yet, reach out to us and we'll work on getting them added.

Feel free to copy and send the message below directly to your curriculum provider — once they reach out to us we'll get the integration set up:

---

> **Subject: ChurchApps Integration Request**
>
> Hi [Curriculum Provider Team],
>
> We love your curriculum and use it every week with our kids. We also use ChurchApps to manage our volunteers and service plans, and we use FreePlay (freeplay.church) to play lesson content directly on our classroom TVs. It has been a game changer for our teachers.
>
> Right now we have to manage your curriculum separately, but if you were integrated with ChurchApps we could schedule your lessons right inside our service plans and play them through FreePlay on our classroom screens — all without leaving the tools we already use.
>
> ChurchApps already works with several curriculum providers and their team is ready to work with you too. Could you reach out to them at **support@churchapps.org** to get the conversation started? We'd love to see this happen!
>
> Thank you!

---

## Related Articles

- [Service Plans](./plans.md)
- [Service Order](./service-order.md)
- [Customizing Lessons](/docs/lessons-church/customization/customizing-lessons)
- [FreePlay — Playing Lessons on a Classroom TV](/docs/freeplay/content-providers/playing-content)
- [Lessons.church Scheduling Guide](/docs/lessons-church/classrooms/scheduling-lessons)
- [Teaching from the B1 App](/docs/lessons-church/presenting/b1-teacher-view)
- [Classroom Pages, Feeds, and B1 Groups](/docs/lessons-church/classrooms/sharing-and-feeds)
