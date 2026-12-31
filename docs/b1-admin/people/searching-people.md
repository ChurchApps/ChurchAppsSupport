---
title: "Searching People"
description: "Search your B1 Admin People directory by name, sort and choose columns in the table view, build filters with Advanced Search, and export matches to CSV."
---

# Searching People

<div class="article-intro">

The **People** page displays your church directory as a searchable list of households, or as a sortable table of individual people. You can quickly find anyone in your congregation, customize which information is shown, and export your results. Efficient searching is essential for day-to-day church administration tasks like following up with visitors, preparing contact lists, and managing member records.

</div>

## Training Video

<YouTube id="-hl-gpqbYLk" title="Searching People and Building Lists in B1" next="Custom Fields, Bulk Editing, and Exporting in B1" nextUrl="/docs/b1-admin/settings/custom-fields" />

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

### Inactive and Deceased People

People whose membership status is **Inactive** or **Deceased** are left off the People page by default, so the list shows the people you're working with today. To see them, turn on **Include inactive and deceased** next to the **View as** toggle. B1 remembers this setting on that device.

When a search leaves out matching inactive or deceased people, a line above the results says so, for example **3 inactive or deceased people also match**. Click **Show** to include them. A search or saved list that filters on membership status itself, such as an **Inactive** list, always shows the statuses it asks for.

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
   - **Gender**, **Grade**, **School**, **Membership Status**, **Donor Number**, **Campus**, **Marital Status**, and **Anniversary**
   - **Name Tag Notes**
   - **Date Added** -- when the person's record was created
   - **Has Login**, **Login Email**, and **Login Created** -- whether the person has a B1 account, the email they sign in with, and the date they made the account, which can be earlier than the day they joined your church (only offered if you can view people)
   - **Delete Option** -- adds a delete icon to each row (only offered if you can edit people)
   **Donor Number** is unchecked by default. Turn it on if your church numbers its givers, and click its header to sort by it.
3. The table updates immediately to reflect your selections. Click **Done** (or **Close**) to close the **Select Columns** dialog. B1 remembers your columns on that device.

### Showing Custom Fields as Columns {#showing-custom-fields-as-columns}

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

## Advanced Search {#advanced-search}

Advanced Search lets you build precise filters by combining conditions. Open it by clicking **Advanced** below the search box on the People page, then expand a category and check the fields you want to filter on (you can click the field's name or its checkbox), choosing an operator and value for each. Categories include **Names**, **Demographics** (including **Grade** and **School**), **Contact Information**, **Membership & Groups** (membership status, campus, date added, has login, group membership, and group category), **Activity** (donations and attendance), and **Custom Fields**.

There is no search button: the results update automatically about half a second after you change a filter, and people must match every filter you check. The filters you have turned on appear as chips above the categories -- click the **x** on a chip to remove that filter, or **Clear All** to remove them all. Click **Advanced** again to hide the panel.

**Membership Status** lets you pick several statuses at once. Choose **is any of** to find people with any of the checked statuses (for example, Members and Regular Attendees together), or **is none of** to find everyone except those statuses (for example, everyone who isn't a Visitor). **Grade** works the same way, with **is any of** / **is none of** and a list of grades; **School** is a text filter.

**Group Category** (under **Membership & Groups**, right after **Group Member**) finds everyone in any group of a category. Pick a category, such as Homegroups, with **is member of**, or use **is not member of** to find people in none of those groups. It only appears if you can see group members and your church's groups have categories. Ministry teams aren't listed as categories.

**Birth Month** and **Anniversary Month** include a **This month** option. A [saved list](./lists.md) that uses it always follows the calendar, so a "Birthdays this month" list shows December birthdays in December without being edited.

To find new people, open **Membership & Groups** and check **Date Added**. It starts on **in the last N days** with 30 filled in, so you can find everyone added in the last month in one click; change the number of days, or switch to *equals / after / before* to pick a date. **Birth Date** and **Anniversary** also offer **in the last N days**. Date Added is only recorded for people created since late October 2026; people added earlier have no date, so this filter doesn't find them.

**Has Login** (under **Membership & Groups**) finds people who have a B1 account (**Yes**) or don't have one yet (**No**). Save the **No** search as a [List](./lists.md) to keep track of who still needs an invite. It only appears if you can view people.

### Finding People Who Have Not Donated

Under **Activity**, check **Member Donations** and click **Configure**. In the **Type** box, choose:

- **has donated (in general)** or **has donated to** (pick a **Fund**) to find givers, or
- **has not donated (in general)** or **has not donated to** (pick a **Fund**) to find people with no gifts in the range.

Set the **From** and **To** dates and click **Save**. The filter chip reads *Not donated: ...* for the "has not" choices. You can save it as a live [List](./lists.md), for example "Regular attendees who haven't given this year." **Member Donations** only appears for staff who can view donations.

The **Custom Fields** category lists your church's [Custom Fields](../settings/custom-fields.md) — the person fields your church defines in a [customization pack](../settings/customizations.md) to track its own information (such as a background-check expiration date). The operators offered match each field's type: text fields support *contains / equals / starts with / ends with*, number fields support the comparison operators, date fields support *equals / after / before*, and Yes/No and Multiple Choice fields let you pick a value. Any field you can filter on here can be saved as a live [List](./lists.md).

## Possible Duplicates {#possible-duplicates}

Staff who can edit people see a **Possible duplicates** button in the row of saved lists, next to **Everyone**. Click it to see pairs of records that may be the same person. B1 lists two people as possible duplicates when they have the same first name and the same email or phone number, or the same first name, last name, and birth date. (A shared home phone or email alone isn't enough, so spouses and children aren't listed.)

Each pair shows both people's name, email, phone, birth date, and the date they were **Added**, plus what they matched on (for example, *Same email, phone*). Click a name to open that person's record.

1. Click **Merge** next to a pair.
2. The merge dialog opens with the record added first set as the one to keep (if one of the pair is your own record, yours is kept instead).
3. Resolve any fields where the two records differ, then click **Confirm**.

Merging moves everything from the other record onto the one you keep. The list reloads when the merge finishes. If no pairs are found, the page says "No possible duplicates found". Click **Everyone** to go back to your directory.

:::tip
After a large [import](./importing-data.md), check **Possible duplicates** to catch people who came in twice. To stop new duplicates as they are added, see [Duplicate Warnings](./adding-people.md#duplicate-warnings).
:::

## Saving Searches as Lists

After running a search that returns at least one person, a **Save as List** button appears in the People page header (for staff who can edit people). Click it to store your current query under a name and optional category, so you can reload it instantly in future sessions. See [Saved Lists](./lists.md) for full details.
