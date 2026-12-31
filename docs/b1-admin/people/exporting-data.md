---
title: "Exporting Data"
description: "Export people to CSV, group member lists, or a full B1 database backup from B1 Admin, and see what the B1 Backup file contains."
---

# Exporting Data

<div class="article-intro">

B1 Admin lets you export your church data so you can use it in spreadsheets, share it with your team, or keep a backup. Whether you need a quick list of names and emails or a complete database export, there are options to fit your needs.

</div>

<div class="prereqs">
<h4>Before You Begin</h4>

- You need an active B1 Admin account with permission to view the data you want to export. See [Roles & Permissions](roles-permissions.md) if you're unsure about your access level.
- For a full database export, you need access to the **Settings** area.

</div>

## Exporting from the People Page

The fastest way to export your directory is directly from the **People** page:

1. Open the [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (the search bar at the top-left of B1 Admin), expand **People**, and click **People**.
2. Use the search bar or filters to narrow down the results you want to export (or leave it unfiltered to export everyone). See [Searching People](searching-people.md) for tips on filtering.
3. Click the **Export** button in the People page header.
4. A CSV file named `people.csv` will download to your computer with the people currently in your results, including their name, contact information, address, grade and school, and other standard fields. If you haven't searched, the export includes your whole directory, even when the page is only showing the first part of it.

If the **Has Login**, **Login Email**, or **Login Created** [columns](searching-people.md#customizing-columns) are checked on the People page, the file includes them too.

The file also has one column for each of your church's [custom fields](../settings/custom-fields.md), placed after the standard columns and headed with the field's name:

- Text and numbers appear as they were entered, dates as a short date, Yes/No fields as *Yes* or *No*, and Multiple Choice fields as the option's label.
- The cell is blank for anyone who has no value, and a field nobody has filled in still gets its column.
- A custom field with the same name as a standard column gets " (custom)" added to its heading. For example, a custom field called *Grade* is exported as *Grade (custom)*.
- A value that starts with `=` or `@`, or with `+` or `-` when it isn't a number, gets a single quote (`'`) in front, so Excel and Google Sheets show it as text instead of running it as a formula. Phone numbers such as *+1 555 0100* are not changed. The other **Export** buttons in B1 Admin do the same.
- If B1 can't load a field's values, that column is left out and you see *Some custom fields could not be loaded and were left out of the export.*

:::tip
The export includes everyone in your current results. Run a search, load a [Saved List](./lists.md), or use **Advanced** search first to export just the people you need.
:::

## Full Data Export from Settings

For a complete export of all your B1 data (not just people), use the export tool in Settings:

1. In the Jump menu, choose **Settings > Settings**.
2. Click the **Import/Export** link under your church's name at the top of the left-hand settings menu.
3. Under **Choose a data source**, click the **B1 Database** card. Choose **Hosted B1** or your own server, sign in if asked, and click **Load this church's data**.
4. Review the data preview and click **Continue to Destination**.
5. Under **Data to include**, leave every box checked for a full backup.
6. Under **Send it to**, click **B1 Backup**, then click **Start Export**.
7. Monitor the export progress until every step is finished.
8. The backup downloads automatically as one file named with the date, such as `B1Backup-2026-12-24.sqlite`. Look for it in your downloads folder.

:::warning
The backup file is not encrypted. It holds contact details, giving records, and any confidential notes you can read. Store it as carefully as your giving records.
:::

### What the Backup Holds {#b1-backup-contents}

- people (with photos) and households, including household pickup contacts
- notes about people
- campuses, services, and service times
- groups and group members
- pictures for groups, pickup contacts, and forms
- funds and donations, including gifts split across several funds
- campaigns and pledges
- recurring gifts, as a record only
- attendance
- forms, questions, submissions, and answers
- custom fields and their values
- saved people lists

It does not hold logins, roles, saved payment methods, church and payment settings, messages, plans and serving schedules, tasks, calendars, website pages, uploaded files, archived groups and forms, or private lists made by other people.

**The backup holds only what you have permission to see.** If your role doesn't cover something, B1 Transfer lists it under **Left out** before you export, and again when the file is opened. For a full backup, have someone with full access make it. A photo or picture that can't be downloaded is skipped and noted in the file.

### Restoring a Backup

Choose **B1 Backup** as the source and **B1 Database** as the destination (see [Importing Data](./importing-data.md)). Households, pickup contacts, and saved lists are rebuilt along with the people. Saved list filters are pointed at the restored groups, funds, campuses, and custom fields. A few things come back differently:

- **Recurring gifts** are never imported. Existing schedules keep running at the payment provider. Donors moving to a new church account or provider need to set up their gift again.
- **Notes** are restored under the name of the person doing the import, with the original author and date on the first line.

:::info
Exports made before December 23, 2026 were zip files of CSVs. You can still restore them by choosing **B1 Import Zip** as the source.
:::

### Getting Spreadsheets Instead

The backup is a database file, so Excel and Google Sheets can't open it. For files you can open in a spreadsheet, pick **Breeze Export Zip** (people, tags, and giving), **Tithe.ly Export** (people, groups, and giving), or **CCB / Pushpay Export** (people and giving) under **Send it to**. If you only need people, [export from the People page](#exporting-from-the-people-page).

## Exporting One Person's Record

A person's profile has two export actions in the row of links under their household, next to **Workflow** and **Merge**. They do different jobs:

### Export (details and form answers as CSV)

**Export** builds a spreadsheet of one person's details plus the answers they have given on your [People forms](../forms/creating-forms.md). It appears for staff who can edit or administer forms.

1. Open the person's record and click **Export** under their household.
2. The **Export** dialog lists every People form the person has submitted. Under **Forms**, uncheck any form you want to leave out, or use **All Forms** to toggle them all. The table on the right previews each **Form**, **Question**, and **Answer** that will be included; type in **Search** to find a question or answer, and the chips above the table count the *matching responses* and *forms selected*.
3. Click **Export**. If you unchecked every form, the button reads **Export without forms** and the file holds only the personal details.

The download is named after the person (for example, `Jane_Smith_details.csv`). It starts with a **Person** section -- display, first, middle, last, and nick name, email, name tag notes, donor number, membership status, gender, marital status, birth date, anniversary, address, home, work, and mobile phone (with extensions), and whether the person is hidden from the member directory -- followed by one section per form with a row for each question and its answer. Heading and payment questions are left out. Yes/No answers read *Yes* or *No*, and dates are written as short dates.

### Export Data (what B1 holds, as JSON)

**Export Data** downloads a single JSON file of the data stored for the person across B1: their record, household, group memberships, attendance, giving, notes, documents, and form submissions. It is meant for data-subject access requests under GDPR and for giving a member a complete copy of their data. Private messages are left out, because only the people in a conversation can read them. It appears only for **Domain Admins**, and the same **Export Data** button is also in the **Data Management** section of the person's edit form. The file is named `person-data-<id>.json`. See [Using the Data Management Tools](../settings/data-security.md#using-the-data-management-tools).

:::tip
Use **Export** when a ministry leader needs one person's registration or intake answers in a spreadsheet. Use **Export Data** when the person themselves asks for their data.
:::

## Exporting Group Data

You can also export member lists for individual groups. From the **Groups** page, open a group and click the **download icon** to export that group's member list. See [Group Members](../groups/group-members.md) for more details.

:::info
Exported CSV files work with all major spreadsheet applications including Microsoft Excel, Google Sheets, and Apple Numbers.
:::
