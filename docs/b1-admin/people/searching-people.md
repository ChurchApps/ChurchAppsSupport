---
title: "Searching People"
description: "Search your B1 Admin People directory by name, sort and choose columns in the table view, build filters with Advanced Search, and export matches to CSV."
---

# Searching People

<div class="article-intro">

The **People** page displays your church directory as a searchable list of households, or as a sortable table of individual people. You can quickly find anyone in your congregation, customize which information is shown, and export your results. Efficient searching is essential for day-to-day church administration tasks like following up with visitors, preparing contact lists, and managing member records.

</div>

## Training Video

<YouTube id="7Y-tN9RmnDQ" title="Searching People and Building Lists in B1" next="Custom Fields, Bulk Editing, and Exporting in B1" nextUrl="/docs/b1-admin/settings/custom-fields" />

<div class="prereqs">
<h4>Before You Begin</h4>

- You need an active B1 Admin account with permission to view people. See [Roles & Permissions](roles-permissions.md) if you're unsure about your access level.
- Your church directory should have people in it. If you haven't added anyone yet, see [Adding People](adding-people.md) or [Importing Data](importing-data.md).

</div>

## Households and Table Views

The People page lists your directory by **household**, grouped alphabetically. Each row shows the household's photos, its name (for example, "The Smith Family"), and the names of everyone in it. Click a household to open the head of household's profile, or click any member's name to open that person. A count above the list shows how many households and people are showing.

Use the **View as** toggle above the list to switch between **Households** and **Table**. The **Table** view lists one person per row and is where you can sort and choose columns (see below). B1 remembers your choice on that device.

In the **Table** view, each person's membership status appears under their name, and each of the seven statuses has its own color, the same one used on the person's profile. Anyone whose household role is set to **Child** also shows a **Child** tag beside the status. To mark someone as a child, set their role in the [household panel](./adding-people.md#managing-households) on their profile.

By default the page loads the first part of your directory. If you have more people, click **Show All Members** below the list to load everyone.

## Quick Search

The **Find a household or person** box at the top of the People page lets you find members in real time:

1. Click the **search box** at the top of the People page.
2. Start typing a name.
3. Results will filter automatically as you type (there is a brief delay of about half a second so the search does not fire on every keystroke).
4. The list below updates to show only the matching results.

Click **Clear** (below the search box) to reset the search and show your whole directory again.

:::tip
You do not need to press Enter. The search runs automatically after you stop typing.
:::

## Sorting Results

In the **Table** view, people are listed by last name, then first name. You can sort the directory a different way by clicking any column header:

1. Click a **column header** (for example, **Name** or **Email**) to sort by that column.
2. Click the same header again to reverse the sort order.

The first click sorts the column in ascending order (A to Z, youngest to oldest, earliest date first), and the arrow beside the header shows the direction. People with no value in that column are always listed last. This makes it easy to find people alphabetically, by age, or by any other visible column. B1 remembers the sort on that device, so the table stays sorted the same way after you refresh the page or come back later.

## Customizing Columns

Not every piece of information needs to be visible at once. You can choose which columns appear in the table:

1. Click the **Select columns** icon in the People page header. (Columns apply to the **Table** view, so checking a column also switches the page to the **Table** view.)
2. Check or uncheck columns to show or hide them. The **Standard** tab offers:
   - **Photo** and **Display Name** (shown by default)
   - **Last Name**, **First Name**, and **Middle Name**
   - **Address**, **City**, **State/Province**, and **Zip/Postal**
   - **Primary Email** and **Primary Phone** (the mobile number, or the home or work number when there is no mobile)
   - **Birth Date**, **Birthday (No Year)**, and **Age**
   - **Gender**, **Membership Status**, **Campus**, **Marital Status**, and **Anniversary**
   - **Name Tag Notes** and **Donor Number**
   - **Date Added** -- when the person's record was created
   - **Delete Option** -- adds a delete icon to each row (only offered if you can edit people)
3. The table updates immediately to reflect your selections. Click **Done** (or **Close**) to close the **Select Columns** dialog. B1 remembers your columns on that device.

### Showing Custom Fields as Columns

The column chooser has two tabs: **Standard** holds the built-in columns listed above, and **Custom** holds your church's [Custom Fields](../settings/custom-fields.md) along with the questions from any People forms. Check a custom field on the **Custom** tab to add it as a column, and each person's value for that field appears in the table. Values are shown the same way as on the person's profile -- Yes/No fields read *Yes* or *No*, Multiple Choice fields show the option's label, and dates are shown as short dates. People with no value for the field show a blank cell.


## Exporting Search Results

You can download your current search results as a CSV file at any time:

1. Apply any search or filters you want.
2. Click the **Export** button in the People page header.
3. A CSV file will download to your computer, ready to open in Excel, Google Sheets, or any spreadsheet application.

For more details on exporting, see [Exporting Data](./exporting-data.md).

:::tip
For more advanced queries -- like finding everyone who hasn't attended in the last three months -- try the [AI Search](./ai-search.md) feature, which lets you search using plain language questions.
:::

## Advanced Search

Advanced Search lets you build precise filters by combining conditions. Open it by clicking **Advanced** below the search box on the People page, then expand a category and check the fields you want to filter on (you can click the field's name or its checkbox), choosing an operator and value for each. Categories include **Names**, **Demographics**, **Contact Information**, **Membership & Groups** (membership status, campus, date added, group membership, and group category), **Activity** (donations and attendance), and **Custom Fields**.

There is no search button: the results update automatically about half a second after you change a filter, and people must match every filter you check. The filters you have turned on appear as chips above the categories -- click the **x** on a chip to remove that filter, or **Clear All** to remove them all. Click **Advanced** again to hide the panel.

**Membership Status** lets you pick several statuses at once: open its list and check each status you want. Choose **is any of** to find people with any of the checked statuses (for example, **Member** and **Regular Attendee**), or **is none of** to leave those statuses out (for example, everyone except **Inactive** and **Deceased**).

**Group Category** finds people by the kind of group they are in rather than one group at a time. Pick a category, such as *Small Groups*, and choose **is member of** to find everyone in any group in that category, or **is not member of** to find people who are in none of them. It only appears if at least one of your groups has a category (its **Category Name**, see [Creating Groups](../groups/creating-groups.md)), and it uses the categories of regular groups, not serving teams. If you save a Group Category search as a [List](./lists.md), the list keeps the groups that were in the category when you saved it; a group added to the category later isn't included until you save the list again.

To find new people, open **Membership & Groups** and check **Date Added**. It starts on **in the last N days** with 30 filled in, so you can find everyone added in the last month in one click; change the number of days, or switch to *equals / after / before* to pick a date. **Birth Date** and **Anniversary** also offer **in the last N days**. Date Added is only recorded for people created since late October 2026; people added earlier have no date, so this filter doesn't find them.

The **Custom Fields** category lists your church's [Custom Fields](../settings/custom-fields.md) — the fields you define in Settings to track your own information (such as a background-check expiration date). The operators offered match each field's type: text fields support *contains / equals / starts with / ends with*, number fields support the comparison operators, date fields support *equals / after / before*, and Yes/No and Multiple Choice fields let you pick a value. Any field you can filter on here can be saved as a live [List](./lists.md).

## Saving Searches as Lists

After running a search that returns at least one person, a **Save as List** button appears in the People page header (for staff who can edit people). Click it to store your current query under a name and optional category, so you can reload it instantly in future sessions. See [Saved Lists](./lists.md) for full details.
