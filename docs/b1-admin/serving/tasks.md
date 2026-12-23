---
title: "Tasks"
description: "Create, assign, and close tasks in B1 Admin, find them under Serving > My Work, and set due-date reminders so follow-up items never slip through."
---

# Tasks

<div class="article-intro">

Tasks let you assign action items to people or groups in your church. Whether it is a one-time to-do or a recurring responsibility, tasks help you track what needs to be done and who is responsible so nothing gets overlooked.

</div>

<div class="prereqs">
<h4>Before You Begin</h4>

- Make sure the people or [groups](../groups/creating-groups.md) you want to assign tasks to exist in B1 Admin
- In the [Jump menu](../introduction.md#getting-around-with-the-jump-menu), choose **Serving > My Work** to see tasks

</div>

## Viewing Tasks

In the Jump menu, choose **Serving > My Work** (or search for "My Work"). The **Tasks** list shows each task's title and number (for example, "#42"), who it is associated with, who it is assigned to, when it was opened and by whom, when it is due, and its status. A task past its due date is marked **Overdue**. Your [workflow](./workflows.md) cards appear alongside it under **My Cards**. A **Workflows** link at the top of the page opens the Workflows list. Assignees can also see and work their cards and open tasks from the **Me** screen in the B1 app.

Every signed-in staff member can open **My Work** and see the tasks assigned to them, to their groups, or that they requested. Seeing other people's workflow boards, editing cards you aren't assigned, and managing workflows are separate **Tasks** permissions (see [Workflows](./workflows.md#who-can-do-what)).

Use the tabs above the list to switch between tasks **Assigned to Me**, **Assigned to My Groups**, and **Requested by Me**. People who can view workflows also get an **All open** tab with every open task in the church. Each tab shows how many tasks it holds. Tasks and **My Cards** are listed newest first, so whatever just arrived is at the top; click the **Due** heading to sort the tasks by due date, soonest first. The list shows when each task was opened in short form, such as "3d ago"; hover over it to see the exact date and time.

:::tip
By default, only open tasks are shown. Choose **Closed** above the list to see completed tasks instead.
:::

## Creating a Task

1. On the **My Work** page, click **Add Task**. A **New Task** form opens.
2. Optionally click the **Associate with** box and choose the person or group the task is about. Leave it blank for a plain to-do that is not about anyone, such as a reminder for yourself.
3. Click the **Assign to** box. In the **Select people or a group** window, type a name on the **Person** tab, or switch to the **Group** tab and type a group's name, then select the result. Results appear as you type; on the **Person** tab you can also click the search button. The **Associate with** box uses the same window.
4. Enter a **Title** for the task.
5. Optionally pick a **Due date**.
6. Add **Notes** with any details or instructions for the assignee.
7. Click **Save**.

The task will now appear in the task list and will be visible to the assignee on their dashboard and mobile app.

:::tip
Both **Associate with** and **Assign to** take several people. Keep picking people in the window, then click **Done**; they show as chips under the box. On the **Group** tab, check **Create a separate task for each member** to add everyone in a group. **Save** creates one task for each person, and when both boxes hold several people every assignee gets a task for each associated person (two assignees and three people makes six tasks). Editing a task you already created still changes one person at a time.
:::

## Managing a Task

Click on any task to open its detail page. The top of the page shows the task's title, when it was created and by whom (for example, "Created Nov 12, 2026 6:25 PM by Jane Smith"), and, for a closed task, the date and time it was closed. The **Associated** and **Assigned** names are links: a group opens [the group's page](../groups/group-page.md), and a person opens their record if you can view people. The same links appear in the **Associated** and **Assigned** columns of the task list. When the task is about a person, their mobile phone and email appear next to **Associated** as links you can click to call or email them. Only people who can view the task see them. If you can edit group members, clicking the email address opens the **Email** window so you can send from B1 (see [Emailing a Person](../people/adding-people.md#emailing-a-person)); otherwise it opens your own email app.

From here you can:

- **Close or reopen the task** -- Click **Close task** when the work is done, or **Reopen task** to open it again.
- **Reassign the task** -- Click **Assign** to choose a different person or group. The new assignee gets the same "New Assignment" notification a new task sends (for a group, every member of the group is notified). Nothing is sent if you pick the current assignee again.
- **Change who it's about** -- Click **Associate** to pick a different person or group, or choose **No person or group** to clear it.
- **Change the due date** -- Pick a date in the **Due** field; it saves when you click away. (Tasks created for a [serving assignment confirmation](./workflows.md#serving-assignment-confirmations) show their due date but can't be changed here.)
- **Add notes** -- Post updates or details for the assignee in the task's notes. Each new note notifies the assignee (or everyone in the assigned group) and anyone who has already written a note on the task, but not the person who wrote it.
- **Set reminders** -- See [Task Reminders](#task-reminders) below.
- **Rename the task** -- Click the pencil (**Edit title**) next to the title, type the new title, and click **Save** (or press **Enter**). Click **Cancel** (or press **Esc**) to keep the old title.
- **Delete the task** -- Click **Delete task** and confirm "Delete this task? This cannot be undone." You return to **My Work**. To keep a record instead, close the task.

Renaming and deleting are available to people with permission to edit all cards and tasks (the **Tasks** section of a role's permissions; see [Roles & Permissions](../settings/roles-permissions.md)). [Account deletion requests](../profile/account-deletion.md) can't be deleted this way.

### Task History

When a task has been reassigned, a **History** list below the task's details records each change with its date and time, for example "Reassigned from Jane Smith to Youth Leaders." This lets you see who has had the task before, even after it changes hands several times.

## Task Reminders

A task with a due date can remind its assignee before it is due.

1. On the task's page, click **Edit** next to **Reminders**.
2. Turn on **Send reminders for this task**.
3. Under **When should reminders go out?**, pick up to three timings: **7 days before**, **3 days before**, **1 day before**, or **Day of**.
4. Set the **Time of Day** and, optionally, a **Message**.
5. Under **Send By**, choose **Push**, **Email**, and, if your church has a [texting provider](../settings/church-settings.md#texting) connected, **Text**.
6. Click **Save Reminders**.

If the task has no due date, B1 warns you that no reminders will be sent until one is set in the **Due** field. Text reminders only reach people who turned on **Text messages** in their [Notification Preferences](../../b1-church/getting-started/notification-preferences.md), and each text may cost your church. Staff with permission to send texts can turn **Text reminders** on for a person from that person's [record](../people/adding-people.md#text-reminders), on the line under their mobile number.

To send a saved reminder right away, click **Send now**. When the reminder includes **Text**, B1 shows how many people were reminded and how many were texted and skipped, for example *Sent to 2 people · 1 texted, 1 skipped*. People are skipped when they have **Text messages** off, have no mobile number, or replied STOP.

## Task Lifecycle

1. A new task starts with a status of **Open**.
2. The assignee receives a notification and can view the task from their dashboard, **Serving > My Work**, or the mobile app.
3. Once the work is complete, the assignee (or an admin) clicks **Close task**.
4. Closed tasks are removed from the default view but can still be found by choosing **Closed** above the task list.

:::info
B1 Admin no longer creates recurring tasks on a schedule. For repeating follow-up with people, use a [workflow](./workflows.md) with a [schedule trigger](./workflows.md#schedule-triggers).
:::

:::tip
When you need to move many people through the same set of stages -- such as new-visitor follow-up or a membership process -- use [Workflows](./workflows.md). Workflows turn tasks into cards on a drag-and-drop board with steps, due dates, and routing.
:::

:::info
Some tasks are created automatically by other parts of B1 and open to a special review card instead of the standard note/reassign view -- [group join requests](../groups/group-join-requests.md#approving-from-the-tasks-page), [profile change requests](../profile/approving-profile-changes.md), and [account deletion requests](../profile/account-deletion.md) all work this way.
:::

## Next Steps

- Move people through a multi-step process with [Workflows](./workflows.md)
- Use [Workflows](./workflows.md) to move people through repeatable processes automatically
- Use tasks alongside [Service Plans](./plans.md) to track service preparation action items
