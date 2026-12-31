---
title: "Custom Fields"
description: "Track extra person details in B1 Admin, like background-check expiration dates or shirt sizes, with custom fields defined in a customization pack, then search and filter on them."
---

# Custom Fields

<div class="article-intro">

**Custom Fields** let you track your own information on every person record — things B1 doesn't have a built-in field for, like a background-check expiration date, a T-shirt size, or a baptism class status. You define person fields in a [customization pack](./customizations.md), fill in a value on each person's profile, and search or build lists on them. This replaces the older workaround of creating a People form just to store a single piece of custom data.

</div>

## Training Video

<YouTube id="yUfDEbp2HQ4" title="Custom Fields, Bulk Editing, and Exporting in B1" next="Creating Groups and Adding Members in B1" nextUrl="/docs/b1-admin/groups/creating-groups" />

:::info Custom Fields moved into Customizations
B1 Admin no longer has a separate **Custom Fields** section in Settings, so the video shows an older screen. Person fields are now defined in the **Customizations** section, the same way as fields on groups, funds, donations and other records. Fields your church created on the old screen were moved over for you, with their values, into a pack named **Custom Person Fields**. Old links to **/settings/custom-fields** open the Customizations section.
:::

<div class="prereqs">
<h4>Before You Begin</h4>

- You need the **Edit Church Settings** permission to open the Settings page, publish customization packs, and save the Titles list. Filling in values on a person takes **People** edit permission, and anyone with People view permission can see the values. See [Roles & Permissions](./roles-permissions.md).
- Decide what you want to track and which type fits best (text, a number, a date, a yes/no answer, or a pick-list) before you start.

</div>

## Opening Customizations

In B1 Admin, open the [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (the search bar at the top-left), choose **Settings > Settings**, and click **Customizations** in the left-hand list to scroll to that section. It lists your church's customization packs, with each pack's version, an **Enabled** switch, and buttons to edit, view history, download, or delete it. Below the list are the **Titles** card, the **Membership Statuses** card and the **Safe Mode** switch.

## Titles

The **Titles** card in the Customizations section lists the titles offered in the **Title** box when someone adds or edits a person, in B1 Admin and in the B1 app (the profile editor and the guest registration form). The list starts as Mr, Mrs, Miss, Ms, Dr, Prof, Rev and Pastor.

1. Type a title in **New title** (up to 10 characters), such as *Deacon* or *Elder*, and click **Add Title**.
2. To take a title off the list, click the **×** on its chip.
3. Click **Save**. A *Titles saved.* message confirms the change. Adding a title that's already in the list shows *That title is already in the list.*

:::tip
The Title box still accepts typing, so staff and members can enter a title that is not listed. Removing a title from the list does not change people who already have it.
:::

## Membership Statuses

Every person has a **Membership Status**. B1 comes with seven: Visitor, Guest, Regular Attendee, Member, Staff, Inactive and Deceased. These built-in statuses decide who appears in the member directory, who can open member-only and staff-only pages, and whose contact details other members can see. The **Membership Statuses** card in the Customizations section lets you add your own statuses and hide built-in ones your church doesn't use.

**Adding your own status**

1. Type a name in **New status** (up to 30 characters), such as *Op Shop Volunteer* or *Deacon*.
2. Pick what it **Behaves like**: Guest, Visitor, Regular Attendee, Member, Staff or Inactive. The new status follows every rule of the status you pick. For example, a status that behaves like Member is listed in the member directory and can open member-only pages; one that behaves like Guest never appears in the directory.
3. Click **Add Status**, then **Save**. A *Membership statuses saved.* message confirms the change.

Your statuses then appear in the **Membership Status** box on the person edit form, in bulk edit, in Advanced Search, in list and automation conditions, and as the status chip on the person and in the People list (in the color of the status it behaves like).

**Renaming or removing your status**

- Change the name in its row and click **Save**. Everyone who has that status is moved to the new name.
- Change **Behaves like** and click **Save** to change how it is treated. People who are signed in get the new rules the next time they sign in.
- Click the trash icon to remove a status. A status that people still have shows *In use* with a count and cannot be removed; rename it, or use [bulk editing](../people/bulk-editing.md) to give those people another status first.

**Hiding built-in statuses**

Turn off the switch next to a built-in status to hide it. A hidden status is left out when choosing a person's status (the edit form and bulk edit), but:

- People who already have it keep it, and their edit form still shows it, so saving a person never changes their status.
- Advanced Search and list and automation conditions still offer it, so you can find those people.
- It keeps working everywhere else (directory, member-only pages, contact details).

Guest and Visitor cannot be hidden, because B1 gives them to new people automatically. Built-in statuses cannot be renamed or removed.

## Adding or Changing a Field

Person fields live in a pack's JSON under `objects.person.fields`. Each field has a permanent `key`, a `label` (the name staff see) and a `type`:

| Type | What it holds | Old Custom Fields type |
|---|---|---|
| `text` | Free-form short text | Textbox |
| `number` | A whole number | Whole Number |
| `decimal` | A number that can include decimals | Decimal |
| `date` | A calendar date | Date |
| `boolean` | A yes-or-no answer | Yes/No |
| `select` | A pick-list (give its options in `choices`) | Multiple Choice |

Declaring a field only creates it. The pack also has to place the field where it is shown (for example the details beside the person's contact information) and where it is edited (the person's **Edit** form). [Customizations](./customizations.md) explains how, with complete examples you can copy.

To add a field to the ones moved over from the old screen:

1. In the Customizations section, click the **Edit JSON** (pencil) button on the **Custom Person Fields** pack. If your church never had custom fields, click **Add Pack** instead and start from a starter pack or one of the examples.
2. Add the field to `objects.person.fields`, then add it to the `identity.details` slot of `person.overview` and the `custom.sections` slot of `person.edit`, the same way the existing fields are listed there.
3. Fix any errors the editor shows (each names the exact place in the JSON), then click **Publish**. A message confirms the new version.

To rename a field, change its `label`, not its `key`: values are stored by key, so a new key starts empty.

:::tip
You don't have to write the JSON yourself. **Download .json** on the pack, give the file and the [Customizations](./customizations.md) page to an AI assistant, and describe the field you want. Paste its reply into the editor, which checks it before anything is published.
:::

## Showing a Field to Members {#showing-a-field-to-members}

Custom fields are for staff only unless you open them to members. To show a person field on each member's own profile in the B1 app, add `memberApp` to the field in the pack:

- `"memberApp": "view"` -- members can see their own value.
- `"memberApp": "edit"` -- members can also change it.

```json
{ "key": "shirt_size", "label": "T-shirt size", "type": "select", "choices": ["S", "M", "L", "XL"], "memberApp": "edit" }
```

Publish the pack, and the field appears under **Additional info** on the member's [profile](../../b1-church/getting-started/editing-your-profile.md#additional-info). If your church has a [Directory Approval Group](../profile/approving-profile-changes.md), members' changes go to that group first. Otherwise they are saved right away.

:::warning
A member always sees their own value in a field you mark this way, even if you limited which staff can view it. Don't mark fields that hold private staff notes.
:::

## Removing a Field

Delete the field from the pack (along with the places it is shown) and publish. The field is archived: it disappears from profiles, forms and search, but its stored values are kept. Deleting a whole pack works the same way: fields only that pack defined are archived, and their values are kept. Each pack keeps its version history, so **History / Rollback** brings back an earlier version.

## Filling In Values on a Person

Each field shows wherever its pack places it. The fields moved over from the old Custom Fields screen sit with the built-in details on each person's record.

1. Open a person's record in **People**.
2. Click the **Edit** button on the left of the profile, below the person's contact details.
3. Scroll to the bottom of the edit form and fill in a value for each field. Each field shows the input that matches its type — a date picker for date fields, a yes/no choice for yes/no fields, a pick-list for pick-list fields, and so on.
4. Click **Save**. Your custom-field values are saved together with the rest of the person's details.

Back on the profile, any field that has a value shows below the person's contact details. Fields left blank are hidden.

:::tip
The classic use case is volunteer safety: create a **date** field called *Background check expires*, record each volunteer's date, then build a [Saved List](../people/lists.md) that flags anyone whose date has passed.
:::

## Searching and Building Lists on Custom Fields

Custom fields are fully searchable:

1. On the **People** page, open the [Advanced Search](../people/searching-people.md).
2. Expand the **Custom Fields** category.
3. Check the field you want to filter on, choose an operator, and enter a value. The operators offered match the field's type:
   - **Textbox** — contains, equals, starts with, ends with.
   - **Whole Number / Decimal** — equals, greater than, greater than or equal, less than, less than or equal.
   - **Date** — equals, after (greater than), before (less than).
   - **Yes/No** — equals Yes or No.
   - **Multiple Choice** — equals or contains one of the choices.

Save any custom-field search as a [List](../people/lists.md). Lists are live queries, so a list built on *Background check expires is before today* re-checks every person each time you open it — no manual upkeep.

## Showing a Custom Field as a Column

To see a field's values for everyone at once, add it as a column on the **People** page. Switch **View as** to **Table**, click the **Select columns** icon in the page header, switch to the **Custom** tab, and check the field. Each person's value appears in its own column next to the built-in ones. See [Showing Custom Fields as Columns](../people/searching-people.md#showing-custom-fields-as-columns).

## Exporting Custom Fields

The **Export** button on the **People** page includes your custom fields. The `people.csv` file gets one column for each field, placed after the standard columns and headed with the field's name. Dates are written as a short date, Yes/No answers as *Yes* or *No*, and Multiple Choice answers as the option's label. See [Exporting from the People Page](../people/exporting-data.md#exporting-from-the-people-page).

## Setting a Custom Field from a Workflow

A [workflow](../serving/workflows.md) step can fill in a custom field for you. Add a **Set Field** action to the step, pick the field under **Custom fields**, and choose the value. The value box matches the field's type, so a Yes/No field offers **Yes** and **No** and a Multiple Choice field offers its options. See [Setting a field](../serving/workflows.md#setting-a-field).

If you delete a custom field that a **Set Field** action uses, that action stops setting anything. The step editor flags it with *This custom field no longer exists, so nothing will be set. Pick another field.*

## What Happens on Merge

When you [merge two person records](../people/adding-people.md), custom-field values carry over automatically. The person you keep holds on to their own values; for any field where only the removed person had a value, that value is copied over so nothing is lost.

## Related Articles

- [Searching People](../people/searching-people.md) — advanced search, including the Custom Fields category, and showing custom fields as columns
- [Saved Lists](../people/lists.md) — save a custom-field search and re-run it live
- [Customizations](./customizations.md) — write the pack that defines and places your fields
- [Roles & Permissions](./roles-permissions.md) — who can define fields and edit values
- [Creating Forms](../forms/creating-forms.md) — for multi-question data collection where a full form fits better than single fields
