---
title: "Assigning Roles"
description: "Assign roles in B1 Admin to give staff and volunteers access to only the people, donation, attendance, and group areas they need."
---

# Assigning Roles

<div class="article-intro">

B1 Admin uses a role-based permission system to control what each user on your team can see and do. By assigning roles, you can give staff and volunteers access to exactly the areas they need -- and nothing more. Proper role management keeps your church data secure while empowering your team to work efficiently.

</div>

<div class="prereqs">
<h4>Before You Begin</h4>

- You need **Domain Admin** access or a role with permission to manage **Settings** in B1 Admin.
- The people you want to assign roles to must already exist in your directory. See [Adding People](adding-people.md) if you need to add them first.

</div>

## Understanding Roles

A role is a set of permissions that you assign to one or more users. For example, you might create a "Finance Team" role that grants access to [donation records](../donations/recording-donations.md), or a "Check-In Volunteer" role that only allows access to [attendance features](../attendance/check-in.md).

Each role controls access to specific areas of B1 Admin, including:

- **People** -- viewing and editing member profiles. The Notes section on a person record requires **Edit People**, and a separate **View Confidential Notes** permission controls access to the Confidential Notes section (for pastoral care, personal history, and similar sensitive notes). **View People Names Only** lets someone look people up by name (seeing only name, photo, and membership status) without access to the full directory. Combined with **View Attendance** or **Edit Attendance**, it lets a volunteer open **Groups** and see class rosters by name; with **Edit Attendance** they can also [record attendance](../attendance/recording-attendance.md). See [People Names Only](../settings/roles-permissions.md#people-names-only).
- **Donations** -- managing contributions and financial reports. **Enter Donations** is a narrower option for counting teams: it lets someone open and enter gifts, but only in [batches](../donations/batches.md#who-can-change-a-batch) that are still open, and closed batches are hidden from them.
- **Attendance** -- recording and viewing attendance data
- **Forms** -- creating and managing [custom forms](../forms/creating-forms.md)
- **Groups** -- managing [group memberships](../groups/group-members.md) and calendars
- **Settings** -- configuring church-wide settings

:::warning
**Domain Admins** have full access to every area of B1 Admin. Their permissions cannot be edited or restricted. Use this role only for your primary administrators.
:::

## Viewing and Managing Roles

1. Open the [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (the search bar at the top-left of B1 Admin) and expand **Settings**.
2. Click **Roles**.
3. You will see a list of all roles configured for your church, with a **Members** column showing how many users are in each role. The **(Everyone)** role applies to all users.
4. Click on any role to view its members and permissions.

## Adding Users to a Role

1. In the Jump menu, choose **Settings > Roles**.
2. Click the role you want to add a user to.
3. In the **Members** section, click **Add**.
4. Search for the person by name (or pick them from **Recent people**), then click their name or the add icon next to it. They are added to the role right away.

The user will now have all permissions associated with that role the next time they log in.

## Editing Role Permissions

1. In the Jump menu, choose **Settings > Roles**.
2. Click the role you want to modify.
3. In the **Edit Permissions** section, expand a permission group (such as **People and Groups**, **Donations**, or **Attendance**) and check or uncheck the permissions you want the role to have. Each group shows how many of its permissions are checked (for example, **2 of 5**). Type in **Filter permissions** to find a permission by name.
4. Each change saves as soon as you check or uncheck a box.

:::tip
Follow the principle of least privilege -- give each role only the permissions it truly needs. This keeps your data secure and reduces the chance of accidental changes.
:::

## Common Role Examples

- **Office Staff** -- access to People, Donations, Attendance, and Forms
- **Group Leaders** -- access to [Groups](../groups/creating-groups.md) only
- **Check-In Volunteers** -- the **Checkin** attendance permission, which the account signed in to a [check-in kiosk](../attendance/check-in.md) needs
- **Finance Team** -- access to [Donations](../donations/recording-donations.md) and reporting
- **Counting Team** -- **Enter Donations** only, so volunteers can enter the offering into open batches without seeing closed batches, giving summaries, or donor history

See [Roles & Permissions](../settings/roles-permissions.md) for a closer look at the donation and people permissions.
