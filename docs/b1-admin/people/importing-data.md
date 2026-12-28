---
title: "Importing Data"
description: "Bring existing people, groups, attendance, and giving records into B1 Admin with the B1 Transfer tool, or export a backup of your data at any time."
---

# Importing Data

<div class="article-intro">

The B1 Transfer tool makes it easy to bring your existing data into B1, whether you are starting fresh from a spreadsheet, migrating from another church management platform, or importing giving records. It can also be used to export or back up your data at any time.

</div>

## Training Video

<YouTube id="5oxL7aHosrw" title="Importing Your People Database in B1" next="Searching People and Building Lists in B1" nextUrl="/docs/b1-admin/people/searching-people" />

<div class="prereqs">
<h4>Before You Begin</h4>

- You need an active B1 Admin account with access to **Settings**.
- Have your data exported and ready from your previous system before starting.
- This tool is intended for initial data migration. If you have already been using B1 for a while, importing again may create duplicate records.

</div>

## Accessing the Transfer Tool

1. Log in to **B1 Admin**.
2. Open the [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (the search bar at the top-left), expand **Settings**, and click **Settings**.
3. Click the **Import/Export** link under your church's name at the top of the left-hand settings menu.
4. This will open the **B1 Transfer** tool in a new tab at [transfer.b1.church](https://transfer.b1.church).

The transfer tool walks you through four steps: Source, Preview, Destination, and Transfer.

---

## Step 1 - Choose Your Source

Select where your data is coming from, or click **Detect format from file** and let the tool suggest one.

- **B1 Database** — Reads directly from a B1 church. Choose **Hosted B1** or **My own server**, sign in, then click **Load this church's data**. See [Moving Between Hosted B1 and Your Own Server](#moving-servers).
- **B1 Backup** — The `.sqlite` file from a B1 Backup export. Loading it into the **B1 Database** restores what the backup holds, apart from recurring gifts (see [What the Backup Holds](./exporting-data.md#b1-backup-contents)). If the file is damaged or isn't a B1 backup, the tool says so and nothing is imported. To try the tool first, use the link to download a sample church.
- **Custom CSV / Excel** — Any CSV or Excel file containing people data. After uploading, you will map your columns to B1 fields before the import proceeds.
- **B1 Import Zip** — A zip file of CSVs in B1's older format. Use it to restore an export made before backups became a single `.sqlite` file on December 23, 2026. These zips have no notes, campaigns, pledges, or recurring gifts.
- **Breeze** — People, tags (as groups), contributions, and notes.
- **Planning Center** — People, households, and donations.
- **Tithe.ly** — People, transactions, and groups.
- **CCB / Pushpay**, **Elvanto**, **FellowshipOne**, **Realm**, **Servant Keeper**, **ACS**, **ShelbyNext**, **Subsplash**, and **TouchPoint** — People and giving.

You can drag and drop your files onto the upload area, or click to browse for them. For the other platforms, choose the people and giving files **together**; there is no need to zip them first. If a file can't be read, the tool shows the error instead of starting over.

---

## Step 1b - Map Your Fields (Custom CSV / Excel only)

If you selected **Custom CSV / Excel**, after uploading your file the tool will show a field mapping screen before moving to the preview.

Each column from your file is listed alongside a sample value. For each column, use the dropdown to choose the matching B1 field. The tool will auto-detect common column names like "First Name," "Email," or "Zip Code," but you should review every row and correct anything it missed.

Available B1 fields include:

- First Name, Last Name, Middle Name, Nickname, Display Name, Title/Prefix, Suffix
- Email, Home Phone, Mobile Phone, Work Phone
- Address Line 1, Address Line 2, City, State, Zip Code
- Birth Date, Anniversary, Gender, Marital Status, Membership Status
- Household Role (Head, Spouse, Child), Grade
- Name Tag Notes — allergies and other short notes printed on name tags, up to 20 characters. Longer notes are cut, and the preview warns you and shows what will be left
- Household/Family Name — people with the same value here are put in one household. Map this column if you want families kept together; sharing a last name isn't enough, and anyone without a value gets a household of their own
- Group Name — assigns the person to a group by name
- **Custom Field (match by name)** — saves the column into one of your church's [custom person fields](../settings/custom-fields.md). A **B1 field name** box appears, filled in with the column header. Change it to the field's name exactly as it appears in B1 (capitalization doesn't matter).
- **Form Answer (custom field)** — saves that column's value as a custom field attached to the person's record. If you use this option, you will be asked to give the form a name.

Dates can be in common formats such as `9/17/1994` and are converted automatically. For custom fields, Yes/No fields accept values like Yes, No, Y, N, True, False, 1, and 0, and multiple-choice fields accept either the choice text or its value.

:::info
Create your custom person fields in B1 Admin (in a [customization pack](../settings/customizations.md)) before you import. When the import finishes, the **Custom Fields** step lists any column names that don't match a B1 field and counts any values that don't fit the field's type. Those values are skipped, and the rest of the import still completes.
:::

Columns you do not want to import can be set to **(Skip)**. At least one name field (First Name or Last Name) must be mapped before you can continue.

Click **Confirm Mapping & Import** to proceed to the preview.

---

## Step 2 - Preview Your Data

After uploading, the tool displays a preview of everything that will be imported. Use the tabs to review each data type:

- **People** — Listed by household, with photos if included.
- **Groups** — Organized by campus, service, time, and category.
- **Attendance** — Session dates, groups, and visit counts.
- **Donations** — Batches, funds, donors, and amounts.
- **Forms** — Form names and content types.

Above the tabs, the tool counts the **People**, **Households**, **Groups**, **Gifts**, **Attendance**, and **Forms** it read, and runs a set of checks. A green box means nothing is blocking the transfer; a yellow box lists the checks that need attention (for example, gifts whose donor isn't in the file) and how many people look like possible duplicates of each other. A gift with a problem, such as a missing amount or fund amounts that don't add up to the gift total, is named by its amount, date, donor, batch, and fund so you can find it. If the gifts came from the **B1 Database**, correct them in B1 Admin and then start again from the first step. It also names any columns that hold data B1 will not save, so keep your original file. If the file has gifts, **Giving summary** shows the totals by currency so you can compare them with your old system.

Open **Review and repair records** to fix problems without editing your file. Changes here affect this transfer only:

- **Find a person** searches by name, email, or ID. Click **Possible duplicates** to list only people who look like someone else in the file.
- Edit a person's **First name**, **Last name**, **Email**, or **Household key** (people with the same key are put in one household), or click **Exclude** to leave them out. Excluding a person also leaves out their gifts, attendance, group memberships, and form submissions.
- **Clean email and phone spacing** trims stray spaces and lower-cases email addresses.
- If the file has campuses, pick a **Campus** and click **Keep only this campus's people and related records** to transfer one campus. Anonymous gifts are left out; shared settings such as funds stay.
- For gifts whose donor isn't in the file, choose a person under **Assign all gifts for missing donor** to give those gifts to them.
- **Reset review edits** undoes all of the above.

For a very large church, each tab lists only the start of the records. All of them are still included in the transfer.

To check the data will survive the trip, click **Test B1 backup**. The tool writes a B1 backup file in your browser, reads it back, and reports any difference in counts or giving totals. Click **Download test backup** to keep that file.

Review this carefully before proceeding. If something looks wrong, click **Start Over** and correct your source file.

---

## Step 3 - Choose Your Destination

Under **Data to include**, uncheck anything you don't want to transfer: **People & Households**, **Groups & Members**, **Attendance**, **Donations**, or **Forms & Submissions**. Then, under **Send it to**, select where you want the data to go:

- **B1 Database** — Imports directly into a B1 church, on hosted B1 or your own server. After you sign in, the tool checks your current B1 records and shows **Review changes to** your church's name (see [Reviewing Matches with Existing People](#reviewing-matches)), then a final count of records to be added. Click **Start Transfer** to confirm.
- **B1 Backup** — Downloads your data, photos included, as one `.sqlite` file that can be restored later. The file is not encrypted, so keep it private. See [Exporting Data](./exporting-data.md#full-data-export-from-settings).
- **Breeze Export Zip** — Converts your data to Breeze format.
- **Planning Center Zip** — Converts your data to Planning Center format.
- **Tithe.ly Export** and **CCB / Pushpay Export** — Convert your data to the format those systems use.

A gift split across several funds is written as one row per fund in the Breeze, Tithe.ly, and CCB / Pushpay files, each with that fund's amount.

### Reviewing Matches with Existing People {#reviewing-matches}

When you import into the **B1 Database**, the tool compares each incoming person with the people already in B1 and lists likely matches under **Review possible duplicates**. Each one shows the incoming and existing person side by side (name, email, phones, address, birthday, and household) and what they matched on. A birthday that doesn't agree is flagged in orange. For each incoming person, choose:

- **Keep both** (the default) — adds the incoming person as someone new.
- **Link existing** — uses the existing B1 person and household instead of creating a new one. Their gifts, attendance, and other records attach to that person, and any new relatives and pickup contacts in the file join that person's household. If linked relatives are in different B1 households, choose which one to use.
- **Merge blank fields** — links like **Link existing**, and also fills in the existing person's phone, email, or birthday where B1 has none. Nothing already in B1 is overwritten, and custom field values aren't changed.
- **Skip and exclude related records** — leaves the person out, along with their gifts and other records.

**Link all unique name and contact matches** links every person whose name and contact details match exactly one B1 person. **Reset all** goes back to **Keep both** for everyone. A line under the list totals what will be linked, updated, skipped, and how many gifts are excluded. If any people will be merged, check **Apply the reviewed profile updates. Back up B1 first.** before **Start Transfer** becomes available.

:::warning
Copying a church onto itself would duplicate everything. When the data came from a B1 church, the tool asks you to choose a different server or church as the destination.
:::

---

## Step 4 - Transfer {#step-4---run}

The tool processes the transfer and shows progress for each step:

- Campuses, Services, and Times
- People
- Photos, and group, pickup, and form pictures
- Notes
- Groups and Group Members
- Donations, Campaigns, and Pledges
- Attendance
- Forms, Questions, Answers, and Form Submissions
- Custom Fields (when you mapped any Custom Field columns)
- Finishing the file or Compressing (when the destination is a file)

When the destination is **B1 Database**, the progress card is titled **Import Progress** and finishes with **Import Complete!** (or **Import Completed with Errors**). For file destinations, the same messages say **Export**.

:::info
When restoring a **B1 Backup** or **B1 Import Zip**, records that point at something no longer in the file are skipped rather than stopping the import: group memberships for people or groups that aren't in the file, attendance for deleted groups or people, and links between groups and deleted service times. Attendance sessions that were never tied to a service time are still restored. Likewise, when exporting, a photo that can't be downloaded or read is left out so the **Photos** step keeps going.
:::

After an import into the **B1 Database** finishes, **Verify the transfer** compares what is now in B1 with what was there before and what you selected. Click **Check database counts** to see the expected and current count for each kind of record and the giving totals by currency, year, donor, fund, batch, and status. A green result means counts, relationships, and giving totals agree; otherwise review the differences before changing anything else. **Download count report** saves the comparison as a JSON file; it includes record IDs and giving totals, so keep it private.

**Recent activity on this browser** lists up to 20 recent transfers (format, time, and outcome). It is only a record: it can't resume or undo a run.

If a step fails, the transfer stops there. For an import, the message tells you that some records may have been saved and which batch to check. Look at that batch under **Settings > Batches** in B1 Admin, and undo it if needed, before you run the import again. Otherwise you could bring people or gifts in twice. **Undo Import** is also offered on screen for the records B1 confirmed before the failure.

:::warning
Do not close your browser while the transfer is running. Wait until all steps show as complete.
:::

---

## Moving Between Hosted B1 and Your Own Server {#moving-servers}

You can move a church from hosted B1 to a server you run, or the other way:

1. Under **Choose a data source**, click **B1 Database** and choose where the church is now: **Hosted B1** or **My own server**.
2. For your own server, enter its **API address**, usually your B1 site's address followed by `/api`, and click **Connect**. The server must use HTTPS.
3. Sign in with your account on that server, then click **Load this church's data**.
4. Review the preview and click **Continue to Destination**.
5. Click **B1 Database** again, choose the other server, and sign in there. The church must already exist on that server.
6. Check the review, then click **Start Transfer**. Keep the tab open until it finishes.

People photos and the pictures of groups, pickup contacts, and forms are copied to the new server. Logins, roles, payment settings, saved cards, website pages, messages, and plans are not moved, and donors with recurring gifts need to set them up again.

If you open the tool from your own server, the choices read **This server**, **Hosted B1**, and **Another server**.

---

## Preparing Files from Other Platforms

Export each kind of data to CSV or Excel, then choose all of the files at once in Step 1. Columns can be in any order, but keep the header row and the ID columns. To bring photos, add a zip of images named after each person's ID.

| Platform | What to export |
|---|---|
| Breeze | **People**, **Tags**, **Contributions**, and **Notes**, from the export page in **Settings**. Keep Breeze's file names, because tags are recognized by theirs. |
| Planning Center | A People list (or everyone) as CSV, with **Person ID** and the **Household** columns. Donations as CSV, with the donor's **Person ID**. |
| Tithe.ly | People, and transactions with the name, email, date, amount, and fund columns showing. |
| CCB / Pushpay | Individuals and the **Transaction Detail** report, each with the individual and family IDs. From Pushpay Giving, export **Transactions** with the payer names and emails. |
| Elvanto | A people report with **Member ID** and the family columns, and the **Transactions** report under **Reports > Financial**. Its givers are matched by name. |
| FellowshipOne | Report **P9400** for people and **G1050** for giving. |
| Realm | A custom query as **Individual List (.csv)** with **Individual Id** and **Family Id**, and the **Detailed Giving** report. |
| Servant Keeper | People and contributions to Excel, with **Individual ID** in each and **Family ID** for people. Keep **Account Name**, **Pay Type** and **Batch Date** for contributions. |
| ACS | **Advanced Export** for people, with **Individual ID** and **Family ID**, and the **Gift Detail Listing** report. |
| ShelbyNext | **Export People to CSV** with the **Full** field option, and giving with **User Id**. |
| Subsplash | **Transactions** from **Giving**. Givers are added from this file. |
| TouchPoint | The standard Excel export for people, with **PeopleId** and **FamilyId**, and donor details or contributions. |
| ChurchTrac, Rock RMS, Shelby v5, Church Windows, PowerChurch, and others | A people spreadsheet, using **Custom CSV / Excel**. ChurchTrac leaves out the column names, so add a header row first. |

Gifts are matched to people by ID, or by name and email when there is no ID. A named donor who isn't in the people file is added. Failed, voided, and refunded payments are skipped. The preview lists everything that was left out.

:::warning
These platforms let you choose which columns to export and can change them at any time. Compare the people count and the **Giving summary** in the preview with your old system before you transfer.
:::

---

## After Importing

Once the transfer is complete, take a few minutes to verify your data:

1. Browse the [People](../people/adding-people.md) page and spot-check a few profiles.
2. Confirm that names, emails, phone numbers, and addresses came through correctly.
3. Check that household connections are intact. Each person's household role (Head, Spouse, Child, or Other) is carried over when the source has one: a B1 Backup, the **householdRole** column in a B1 Import Zip, **Family Role** in Breeze or Tithe.ly, **Family Position** in CCB / Pushpay, and the column you map to **Household Role** in a Custom CSV / Excel file. Roles such as "Head of Household", "Primary", "Wife", or "Son" are converted to the matching B1 role. People without a role in the file are set to **Other**, except that a child marked as one in the export stays a child; you can change a role from the person's household on the [People](../people/adding-people.md#managing-households) page.
4. Review any imported groups and giving records.

If you notice issues, you can edit individual profiles from the People page. You can also run the transfer tool again to [export your data](exporting-data.md) as a backup.

If the import itself went wrong -- the wrong file, a mis-mapped column, people who came in twice -- you can undo the whole import within 30 days. Each import into the **B1 Database** is recorded as a batch named *Import from `<source>` `<date>`* under **Settings > Batches** in B1 Admin; click **Undo** on it to remove everything the import created, then fix your file and run the import again. Records anyone has edited since the import are left in place. See [Batches](../settings/batches.md).

While the results of an import are still on screen, B1 Transfer also has an **Undo Import** button that deletes the records the import created, including any you have edited since. If the import merged fields into existing people, the button says **Undo changes**; those fields go back to their old values only if nobody has changed them since. Don't also undo the same import's batch under **Settings > Batches**. If B1 can't confirm that some of them were deleted, the tool says how many. Click **Undo Import** again to retry only those.
