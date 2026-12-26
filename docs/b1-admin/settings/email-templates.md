---
title: "Email Templates"
description: "Set up email and text message templates in B1 Admin, with merge fields, text message options, and previews for mass communication."
---

# Email Templates

<div class="article-intro">

Email Templates let you save reusable email content -- a welcome message, an event reminder, a giving thank-you -- so you (or a [workflow](../serving/workflows.md)) can send it in one click instead of writing it from scratch every time. The same list also holds text message templates for the group and person Text windows and the workflow **Send Text** action.

</div>

<div class="prereqs">
<h4>Before You Begin</h4>

- You need the **Edit Church Settings** permission (the **Email Templates** menu item only shows with it). People with **Edit Group Members** can also open the page directly at **/settings/email-templates**.

</div>

## Accessing Email Templates

1. In B1 Admin, open the [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (the search bar at the top-left) and expand **Settings**.
2. Click **Email Templates**.
3. You will see a list of existing templates with their **Name**, **Subject**, **Category**, and **Modified** date.

## Creating a Template

1. Click **New Template**.
2. Enter a **Template Name** to identify it in the list, and choose a **Category** (General, Events, Groups, Giving, Welcome, or Text) to help organize your templates. Choose **Text** to make a text message template instead (see [Text Templates](#text-templates) below).
3. Enter the **Subject** line.
4. Write the **Body** using the rich text editor. The body box is 400 pixels tall.
5. Click **Save**.

## Custom HTML Designs {#custom-html}

To paste in a designed email (for example, one built in another email tool, with tables, images, or colored sections), click the **HTML Source** button (the code icon at the end of the editor's toolbar), replace the source with your HTML, and click the button again (**Visual Editor**) to switch back. The source view uses your B1 Admin colors, so it is readable in Dark Mode too.

If the HTML uses anything the visual editor can't edit without losing part of the design -- tables, images, a style sheet, or background colors and spacing on whole sections -- B1 keeps it exactly as written. Instead of the editable body you see a preview of the design with the note *This email uses custom HTML. Use HTML Source to edit it.*, and the formatting buttons are grayed out. Make changes in **HTML Source**. Merge field chips still work there: click into the source where you want the field, then click the chip.

Simpler HTML stays editable in the visual editor, and text colors, sizes, and fonts are kept when you reopen a saved template. The Send Email dialog for [emailing a group](../groups/group-members.md#emailing-group-members) keeps custom HTML designs the same way.

## Merge Fields {#merge-fields}

Click a merge field chip above the Subject or Body to insert it at your cursor -- click into the text where you want the field first, then click the chip. Your cursor stays in place, so you can keep typing right after the inserted field. If you click a Body chip without first clicking into the body, the field is added at the end of the body. When the email is sent, each merge field is replaced with the recipient's actual information:

- `{{firstName}}`, `{{lastName}}`, `{{displayName}}` -- The recipient's name
- `{{email}}` -- The recipient's email address
- `{{donorNumber}}` -- The **Donor Number** on the recipient's [person record](../people/adding-people.md), useful in giving letters and thank-yous. It is left blank for people without one. **Preview** shows the sample number 1042.
- `{{churchName}}` -- Your church's name

:::info
`{{donorNumber}}` is filled in when a template is sent by a [workflow](../serving/workflows.md#sending-email) **Send Email** or **Send Text** action, or in a text to a single person from their record. In other emails and texts, such as messages to a whole group, it is left blank.
:::

### Gift merge fields {#gift-merge-fields}

These fields fill in only when the email is sent by a [workflow](../serving/workflows.md#sending-email) that a **Donation · Created** trigger started. In any other email they are left blank.

- `{{amount}}` -- The amount of the gift, such as $50.00
- `{{giftDate}}` -- The date of the gift
- `{{fund}}` -- The fund or funds the gift went to
- `{{receipt}}` -- A gift summary: the date and method, a row for each fund with its amount, and the total. Use it to send the donor a receipt in the same email as your thank-you. It is only offered for the body, not the subject.

## Text Templates {#text-templates}

A template with the **Text** category is a plain-text message for texting rather than an email:

- It has no subject. The rich text editor is replaced with a plain **Text Message** box that holds up to 1,600 characters.
- The merge field chips above the box insert `{{firstName}}`, `{{lastName}}`, `{{displayName}}`, `{{donorNumber}}`, `{{churchName}}`, or the [gift merge fields](#gift-merge-fields) at your cursor. In a text, `{{receipt}}` becomes one line, such as *$50.00 to General Fund on Nov 8, 2026*.
- Text templates show up in the **Load Template (optional)** picker of the Text window for a [group](../groups/group-members.md#texting-group-members) or a single person. Picking one fills in the message, and you can still edit it before you send.
- They also show up in the **Start from a template** list of the workflow [Send Text](../serving/workflows.md#sending-a-text) action.
- They are left out of the email template pickers, including the workflow **Send Email** action.

Texting requires a connected [texting provider](./church-settings.md#texting). If your provider is WhatsApp, these are not the templates that Meta approves: a text template here goes out inside your general announcement, on one line and with up to 900 characters. See [WhatsApp Texting](./whatsapp.md#sending-messages).

## Previewing a Template

Click **Preview** to see how the subject and body will look with sample data filled in for the merge fields, before you save or send.

## Using a Template

Saved templates are available to select from when composing an email to people or a group, and as an action in [Workflows](../serving/workflows.md). Before your church can send them, the ChurchApps team needs to approve it for group email once. See [Turning On Group Email for Your Church](../groups/group-members.md#turning-on-group-email-for-your-church).

## Editing and Deleting

Click **Edit** on a template's row to update it, or **Delete** to remove it permanently. B1 asks you to confirm before deleting.

## Next Steps

- [Workflows](../serving/workflows.md) -- Trigger a template email automatically based on rules
