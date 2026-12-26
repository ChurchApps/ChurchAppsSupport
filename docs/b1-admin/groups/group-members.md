---
title: "Group Members"
description: "Add, remove, and designate leaders for group members in B1 Admin, then email, text, print, or export the member list from the group page."
---

# Group Members

<div class="article-intro">

Once you have created a group, the next step is adding members. From a group's detail page you can search for people, add them to the group, assign leaders, send messages, and export the member list. Managing group membership is essential for coordinating small groups, committees, and classes.

</div>

<div class="prereqs">
<h4>Before You Begin</h4>

- You need at least one group set up in B1 Admin. See [Creating Groups](creating-groups.md) if you haven't created one yet.
- The people you want to add should already be in your [People](../people/adding-people.md) directory. If someone isn't, you can create them from the member search (see below).

</div>

## Adding Members to a Group

1. In the [Jump menu](../introduction.md#getting-around-with-the-jump-menu), choose **People > Groups** and click on the group you want to manage.
2. In the **Members** section of the group page, click **All members**. (Teams and ministries open straight to their member list; they are groups with the *team* or *ministry* tag, and a team's page also shows **Block-out dates**. See [Ministries, Teams, and Plan Types](../serving/ministries-and-teams.md).)
3. In the **Add Person** box below the member list, type the name of the person you want to add and press **Enter** or click the search icon. People who are already in the group are left out of the results. To find people by other fields instead of their name, click **Advanced**.
4. Click the person's name, or the add icon next to it, in the search results.
5. The person now appears in the group member list. If they have an email address on file, a **Send Invite Email?** dialog asks whether to email them an invitation; click **Send Invite** or **No Thanks**.

:::tip
Before you type anything, the **Add Person** box shows a short list of **Recent people** you can add with one click: the people you picked most recently in any person search (remembered in this browser), then the people added to B1 most recently.
:::

When you are done, click the **Back to** link with the group's name to return to the group page, where the **Members** section shows the first few members, the member and leader counts, and how many join requests are pending. See [The Group Page](./group-page.md) for the rest of the page.

The member list has a **Name** column and a **Role** column that shows a **Leader** badge for each leader. Adding and removing members and changing leaders need **Edit Group Members**; with **View Group Members** (or **View Attendance** / **Edit Attendance**) you can see the list but not change it. Names are links to person records only if you can view people.

### Adding Someone Who Isn't in B1 Yet

If your search finds no one, the search shows **No records found** with an **Add New Person** link. Click it, enter the person's first name and last name, optionally their title, email, and mobile phone, and click **Add**. The new person is created in your People directory and added to the group in one step -- you don't need to search for them again.

## Designating Group Leaders {#designating-group-leaders}

Group leaders have special privileges -- they can edit the [group calendar](group-calendar.md), manage events, and help coordinate the group.

1. In the group member list, find the person you want to make a leader.
2. Click the **star icon** (**Make Leader**) next to their name.
3. The person is now designated as a group leader and shows a **Leader** badge.

To remove leader status, click the star icon (**Remove Leader Access**) again. The top of the member list counts the group's members and leaders.

:::info
Any group member can view the group calendar and events, but only leaders can add or edit calendar events.
:::

## Linked Forms {#linked-forms}

When a Stand Alone form is [linked to the group](../forms/creating-forms.md#linking-a-form-to-a-group), the group page shows a **Linked forms** section with each form's name, whether it is **Open** or **Closed**, and how many forms are linked. The section appears only for the group's leaders and for people who can administer forms, and only when at least one form is linked. Forms administrators can click a form's name to open it, or click **All forms** to go to the Forms page.

Group leaders read and print the answers to these forms from the group's page on [B1.church](../../b1-church/groups/group-details.md#linked-forms).

## Leader Notes {#leader-notes}

Group leaders can keep private notes about the group -- for example, follow-ups, prayer needs, or pastoral concerns -- that the rest of the group never sees.

The **Leader notes** section appears on the group page only for people who are leaders of that group. It shows the newest note, who wrote it and when, and how many notes there are.

1. On the group page, click **All notes** in the **Leader notes** section.
2. Type your note in the box and post it. To format it, highlight text and pick **Bold**, **Italic**, **Bulleted list**, or **Numbered list** from the popup that appears (or press **Ctrl+B** / **Ctrl+I**). Notes are listed with the author's name and photo and the date and time each was posted.
3. Click the **Back to** link with the group's name to return to the group page.

:::info
Leader notes are visible only to the group's leaders. Other members can't see them, and neither can staff or administrators -- even with full permissions -- unless they are also leaders of that group. To give another person access, [make them a leader](#designating-group-leaders). Leaders also see these notes in the **Leader notes** section of the group's page on [B1.church](../../b1-church/groups/group-details.md#leader-notes), and on the **Groups** tab of the [Notes](../people/notes.md) page in B1 Admin.
:::

## Sending Messages to Group Members

You can communicate with all members of a group directly from B1 Admin:

1. In the group's member list, click the **Send a message to members** icon above the list.
2. Type your message in the text box, up to 140 characters. To start from a ready-made message, click **Show Templates** and pick one from **Templates**.
3. Click **Send**. A **Message sent.** notice confirms it.

Your message is delivered as an app notification to every other member of the group, starting with "Message from" and your first name.

## Emailing Group Members {#emailing-group-members}

You can send formatted emails to all members of a group:

1. From the group detail page, click the **Email** button on the left side of the page.
2. The Send Email dialog opens, showing how many members will receive the email, how many have no email address on file, and how many have unsubscribed from group email and will be skipped.
3. Optionally pick a saved email from **Load Template (optional)**, or compose a message from scratch. Click **Manage Templates** to create or edit templates.
4. Enter a **Subject**. You can insert merge fields by clicking the field chips: **First Name** (`{{firstName}}`), **Last Name** (`{{lastName}}`), **Display Name** (`{{displayName}}`), **Email** (`{{email}}`), **Church Name** (`{{churchName}}`), and **Group Name** (`{{groupName}}`), which is filled in with the group's name.
5. Compose the **email body** using the formatting editor. The same merge fields are available here. Click the **Preview** tab to check the message before sending.
6. Click **Send Email**.
7. A summary shows how many emails were sent successfully and how many members were skipped (no email on file or unsubscribed).

Every group email ends with an **Unsubscribe** link. Someone who uses it stops getting group emails from your church, but still gets their other B1 notifications. They can turn **Group Email** back on in their [notification preferences](../../b1-church/getting-started/notification-preferences.md).

:::info
Messages to a large group are sent in the background. The window shows how many are left, and you can close it; the rest go out on their own.
:::

:::tip
Create reusable email templates for recurring communications like weekly updates, event announcements, or prayer requests. Templates save time and ensure consistent messaging.
:::

### Turning On Group Email for Your Church {#turning-on-group-email-for-your-church}

All churches on B1 send email from the same address (your church's name shows as the sender name), so they share one sending reputation. To keep everyone's email out of spam folders, the ChurchApps team reviews each church once before it can send group email.

If your church has not been reviewed yet, the Send Email dialog shows **Group email needs a quick review** instead of the message editor:

1. Click **Request review**. The ChurchApps support team is notified.
2. The dialog changes to **Review requested**. You can close it.
3. Group email is usually turned on within one business day. Open the Send Email dialog again after that to send your message.

Until your church is approved, B1 also does not send [form follow-up emails](../forms/creating-forms.md#sending-a-follow-up-email) or the **Send Email** step in [workflows](../serving/workflows.md).

:::info Sending limits
After approval, a church can send up to 150 church-written emails a day. The limit grows as your church builds a clean sending history, up to 2,000 a day. If recent messages bounced or were marked as spam, group email pauses and the dialog asks you to contact support. If a send would go over your daily limit, B1 does not send it and shows an error.
:::

## Texting Group Members {#texting-group-members}

Once your church has connected a [texting provider](../settings/church-settings.md#texting), a **Text** button (**Text this group**) appears next to the **Email** button on the group page.

1. From the group detail page, click **Text**.
2. The dialog shows how many members will get the text. Members with no mobile phone on file or who have opted out are skipped.
3. Optionally pick a saved text message from **Load Template (optional)** to fill in the message. The picker appears once your church has [text templates](../settings/email-templates.md#text-templates); people who can edit settings also see a **Manage Templates** link.
4. Type or edit your message. To personalize it, click a placeholder chip below the message box -- **First Name**, **Last Name**, **Display Name**, **Church Name**, or **Group Name** -- to insert it at your cursor. Each placeholder is filled in with the recipient's own details when the text is sent; **Group Name** becomes the group's name.
5. Click **Send**.

If your church texts over WhatsApp, you can also choose an approved **WhatsApp template** and fill in its blanks. See [WhatsApp Texting](../settings/whatsapp.md#sending-messages).

See [Personalizing Texts with Merge Fields](../settings/church-settings.md#personalizing-texts-with-merge-fields) for more detail.

## Exporting Group Data {#exporting-group-data}

To download the group member list as a file:

1. In the group's member list, click **Export** above the list.
2. A CSV file (`groupmembers.csv`) containing the group's member information will download to your computer.

The file has one row per member. Along with the membership details (the group and person IDs, whether the person is a **leader**, and when they joined), each row carries the person's record fields and contact details: **personName**, **personEmail**, **personHomePhone**, **personMobilePhone**, **personWorkPhone**, and **personAddress1**, **personAddress2**, **personCity**, **personState**, and **personZip**, plus fields such as membership status, gender, and birth date.

A CSV export is useful for importing data into other tools, or keeping offline records. For more export options, see [Exporting Data](../people/exporting-data.md).

## Printing the Member List {#printing-the-member-list}

In the group's member list, click the **Print Roll Sheet** (printer) icon above the list and choose a layout. The icon appears for people who can view group members and for the group's leaders. The page opens in a new tab and your browser's print dialog appears automatically.

- **Attendance Sheet** -- an undated class list with **Present** and **Absent** boxes for teachers to mark by hand. See [Printing a Roll Sheet](../attendance/recording-attendance.md#printing-a-roll-sheet).
- **Contact Roster** -- a contact list for the group, dated today and headed with your church logo (the **Light Background Logo** from [Website > Appearance](../website/appearance.md), if you've uploaded one) with your church's name beneath it, and the group name. Each member has a row with their **Name**, **Phone**, **Email**, and **Address**. Leaders are listed first and marked **Leader**, then everyone else by last name. The phone shown is the member's mobile number, or their home or work number if there is no mobile. Contact details are left blank for anyone who has opted out.

:::warning
A contact roster contains members' personal contact information. Share printed copies only with the group's leaders and others who need them.
:::

## Sending Push Notifications to Group Members {#sending-push-notifications-to-group-members}

You can send a push notification directly to all group members who have the B1.church app installed on their device with push notifications enabled.

1. From the group detail page, click **Notify** (below the **Email** and **Text** buttons -- the **Text** button appears once a [texting provider](../settings/church-settings.md#texting) is connected).
2. A dialog opens showing how many of your group's members have push enabled. You aren't counted, since you are the sender.
3. Under **When**, keep **Send now**, or choose **Schedule for later** and pick a **Send at** date and time. Scheduled notifications can be viewed, edited, or cancelled under **Mobile > [Push Notifications](../settings/mobile-app.md#push-notifications)**.
4. Fill in the notification details:
   - **Title** *(required)* -- A short summary, up to 80 characters.
   - **Message** *(required)* -- The notification body, up to 240 characters.
   - **Open link or flyer URL** *(optional)* -- A relative app path (for example, `/mobile/groups`) or a full `https://` URL that the notification opens when tapped.
   - **Image URL** *(optional)* -- An `https://` URL to an image that appears alongside the notification on supported devices.
5. A live preview shows how the notification will appear on the device.
6. Click **Send Notification** (or **Schedule Notification**).

:::info
Push notifications are delivered only to group members who have the B1.church PWA installed and have not disabled push notifications. Members without a registered push device or with push turned off are counted as skipped, and the send summary shows how many were reached versus skipped.
:::

:::tip
After sending, the dialog shows how many notifications were queued successfully. If most members are showing as skipped, remind them to visit their B1.church site, install it as a home-screen app, and allow notifications when prompted.
:::

## Removing Members

To remove someone from a group, locate their name in the member list, click the **Remove** icon next to their entry, and confirm.

:::info
Removing a person from a group does not delete them from your church directory. They will still appear in the [People](../people/adding-people.md) section and can be re-added to the group at any time.
:::
