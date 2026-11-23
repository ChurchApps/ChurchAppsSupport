---
title: "Print Directory"
description: "Generate a printable, household-grouped member directory from B1 Admin with photos, contact info, and birthdays, sized for letter paper."
---

# Print Directory

<div class="article-intro">

The Print Directory feature generates a formatted, printable member directory for your church. It organizes members by household, includes contact information and photos, and is designed to look professional when printed on standard letter-size paper.

</div>

<div class="prereqs">
<h4>Before You Begin</h4>

- You need an active B1 Admin account with permission to view people.
- People in your directory should have photos and contact information filled in for the best results.

</div>

## Opening the Print Directory

1. Navigate to **People** in B1 Admin.
2. Click **Print Directory** in the People page header.
3. The Print Directory opens in a new browser tab and loads your directory data.
4. Choose what to include (see below), then click **Print** in the bar at the top of the page to open your browser's print dialog. Click **Close** to go back to the People page without printing.

:::tip
The directory opens in a separate tab so you can print it without leaving the People page. After the print dialog closes, that tab switches to the People page, so you can close it or keep working there.
:::

### Choosing What to Include {#choosing-what-to-include}

The bar at the top of the directory has an **Include** checkbox for each kind of information: **Photos**, **Address**, **Phone**, **Email**, **Birthdays**, and **Anniversaries**. All of them are checked the first time. Uncheck any you want to leave out, and the preview below updates right away. The bar itself does not print.

B1 remembers your choices in this browser, so the next directory you print starts with the same fields.

## What Gets Included

The print directory includes all **active members** of your church. Specifically:

- People with an **Inactive**, **Visitor**, or **Deceased** membership status are automatically excluded.
- People who have **opted out** of the directory are excluded.
- Everyone else is grouped by **household**.

### Printing Only Your Search Results

After you run a search on the People page -- a quick search, an [Advanced Search](./searching-people.md#advanced-search), a [Saved List](./lists.md), or an [AI Search](./ai-search.md) -- the **Print Directory** button changes to **Print Results**. Clicking it prints a directory of just the people in your results instead of the whole church, using the same layout.

When printing search results, the membership-status filter above does not apply: everyone you searched for is included, even Visitors or Inactive people. People who have opted out of the directory are still left out. To go back to printing the full directory, clear your search first.

## Directory Layout

The printed directory has two parts:

### Cover Page

The first page includes:
- Your church logo, if one is set
- Your church name
- The title "Member Directory"
- The current year
- Your church's city and state
- The date it was printed and a count of the households included

### Member Listings

The remaining pages list households alphabetically by last name. Each household card shows:

- **Household display name** -- For example, "The Smith Family", "John & Jane Doe", or just the person's name for individuals. If the household has a name saved in B1, that name is used as the family's last name. A parent and child in the same household print as a family ("The Smith Family"); "John & Jane Doe" is only used for two adults.
- **Photos** -- Circular thumbnails for each household member, with their first name below. A member whose last name differs from the household's shows their own last name too (for example, "Emma Jones" in "The Smith Family").
- **Address** -- Street address, city, state, and zip
- **Phone** -- Every home, mobile, and work number in the household. When more than one person is in the household, each number is labeled with the first name of the member it belongs to (for example, "Jane: 555-0142"). A number that several members share prints once, without a name.
- **Email** -- Each member's email, labeled the same way
- **Birthdays** -- Each member's first name and birthday (month and day)
- **Anniversary** -- If recorded

Members are listed in household order: the **Head**, then the **Spouse**, then **Children** (oldest first), then anyone else in the household. If you turn off **Photos**, the members' names are listed under the household name instead, unless the household name already includes them (as in "John & Jane Doe").

Households are organized into **alphabetical sections** (A, B, C, ...) with a decorative section header before each letter group. Two household cards appear side by side on each row.

## Print Settings

The directory is formatted for **letter-size paper** (8.5" × 11") with 0.5-inch margins. When the browser print dialog appears:

- Leave the paper size set to **Letter**
- Enable **Background graphics** (sometimes called "Print backgrounds") in your browser's print settings if you want section headers to print with their color styling
- Portrait orientation is recommended

:::info
The directory respects page breaks. Household cards are printed two to a row, and a row is never split across pages, so a family's card always stays on one page. A letter's section header always prints on the same page as the first households under it.
:::

## Related Articles

- [Searching People](./searching-people.md) -- Filter your directory before printing
- [Exporting Data](./exporting-data.md) -- Export directory data as a spreadsheet instead
- [Adding People](./adding-people.md) -- Add or update member records
