---
title: "Creating Forms"
description: "Build custom forms in B1 Admin for event registrations, surveys, and visitor cards, then share them by link, QR code, or print."
---

# Creating Forms

<div class="article-intro">

Build custom forms to collect information from your congregation. You can create forms for event registrations, surveys, visitor cards, membership applications, and more. Forms can be linked to people in your database or used as standalone pages with their own public URL.

</div>

## Training Video

<YouTube id="ZoJgln8E_wU" title="Creating Forms and Managing Submissions in B1" next="Launching Your Church Website in B1" nextUrl="/docs/b1-admin/guides/launch-website" />

<div class="prereqs">
<h4>Before You Begin</h4>

- For **People** forms (linked to person records), you need [people in your database](../people/adding-people.md) first.
- For forms that collect **payments**, you must have [Stripe configured for online giving](../donations/online-giving-setup.md).

</div>

## Creating a New Form

1. Open the [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (the search bar at the top-left of B1 Admin), expand **People**, and click **Forms**.
2. Click **Add Form**.
3. Enter a **name** for your form.
4. Choose the form type from the **Associate With** dropdown (the helper text reads "People forms are filled in from a person's record. Choose Stand Alone to get a shareable link."):
   - **People** — Associates submissions with [people records](../people/adding-people.md) in your database. People forms are filled in from a person's record, so they don't get a shareable link.
   - **Stand Alone** — Creates an independent form with its own public URL, ideal for external registrations. Only Stand Alone forms offer a [header photo](#adding-a-header-photo), a [QR code](#sharing-a-form-with-a-qr-code), a [linked group](#linking-a-form-to-a-group), and [**Create a person record from submissions**](#creating-a-person-record).
5. For a Stand Alone form, you can fill in the rest of its [properties](#configuring-form-properties) now or later.
6. Click **Save** to create the form.

Your new form will appear in the list. Click on it to start adding questions.

## Printing a Blank Form {#printing-a-blank-form}

Need a paper copy to hand out -- for a visitor card at the welcome desk, or a form someone without internet access can fill in by hand? Click **Print** next to a form on the main Forms list to open a **Print Form** preview, then click **Print**. Blank fields print with an underline or checkbox for each question so people can fill them in by hand: a box for **Text Area** questions, **Yes** and **No** checkboxes for **Yes/No** questions, a round marker per choice for **Multiple Choice**, and a square per choice for **Checkbox**. Required questions are marked with an asterisk, and **Payment** questions are left off the paper copy since they can only be paid online. The top of the page shows your church logo (the **Light Background Logo** from [Website > Appearance](../website/appearance.md), if you've uploaded one) with your church's name beneath it, then the form name. There are no other print options -- print the whole form or nothing.

## Sharing a Form with a QR Code {#sharing-a-form-with-a-qr-code}

Stand Alone forms have a **QR Code** link next to them on the main Forms list (archived forms don't). Click it to open a QR code for the form's public URL, with the link shown beneath it. Click **Download PNG** to save the code as an image you can print on bulletins or show on slides. Anyone who scans it opens the form on their phone.

To show a Stand Alone form inside a website you host outside B1, open the form, click **Embed code**, and follow [Embedding B1 on Your Own Website](../website/embedding.md).

## Adding Questions {#adding-questions}

1. Open your form and go to the **Questions** tab.
2. Click **Add Question**.
3. Select a **Field Type**:
   - **Heading** — A section title that splits a long form into parts (see [Adding Section Headings](#adding-section-headings))
   - **Textbox** — For short text answers
   - **Whole Number** and **Decimal** — For numbers
   - **Date** — For date selections
   - **Yes/No** — For a yes-or-no answer
   - **Email** — For email addresses
   - **Phone Number** — For phone input
   - **Text Area** — For longer answers
   - **Multiple Choice** — For picking one of several options
   - **Checkbox** — For checking any number of options
   - **Payment** — For collecting payments
   - **File Upload** — For a document or photo, such as a driver's licence (see [Collecting Files](#collecting-files)). Only listed once your church has connected its own storage.
4. Enter a **Title** and optional **Description** for the question. The description appears under the question when people fill out the form, so use it for hints like "Include any allergies we should know about." Descriptions can be up to 255 characters and support Markdown: `**bold**`, `*italic*`, lists, and links such as `[our policy](https://example.com)`.
5. Fill in the extra fields for the type you chose:
   - For text, number, date, email, and phone questions, an optional **Placeholder** shows sample text inside the empty box.
   - For **Multiple Choice** and **Checkbox**, add each option under **Choices**: enter a **Value** (what is saved) and **Text** (what people see), then click the add button. Click the remove icon to take an option off. Options are shown in the order listed: use the up and down arrows on a row to move it, or, once there are two or more, click **Sort A–Z** at the top of the list to put them in alphabetical order by their text (numbers sort in numeric order, so 2 comes before 10). The new order is saved with the question.
   - For **Payment**, choose the **Fund** the money goes to and the **Amount**. Tick **Let the respondent choose the amount** to make that amount a suggestion the person filling in the form can change; if they enter 0 the form is submitted without a payment.
6. Check **Require an answer for this question** if the field is mandatory. (Payment questions don't have this option.)
7. Click **Save**.
8. Repeat to add more questions.

The **Questions** tab lists each question with its type and whether it is required. Click a question's title to edit it, or click **Delete** in the question's form and confirm to remove it. Use the **Move up** and **Move down** arrows on a row to change the order the questions appear in.

To add a question that is similar to one you already have, click the copy icon (**Duplicate question**) on its row. The copy, with the same type, description, and choices, is placed right below the original with "(copy)" after its title, and opens for editing so you can change what you need.

:::warning
The **Payment** field type requires Stripe to be configured. If you haven't set up online giving yet, see [Online Giving Setup](../donations/online-giving-setup.md) before adding payment fields. People who pay on a form without signing in must tick the **I'm not a robot** check before the card is accepted.
:::

### Showing a Question Only When It Applies {#conditional-questions}

You can keep a form short by showing a question only after someone gives a certain answer, for example asking "What are the allergies?" only when "Does your child have allergies?" is answered **Yes**.

1. Put the question that decides first. Only questions earlier in the list can be used as a condition.
2. Click the title of the question you want to hide until it's needed (or add a new one).
3. Under **Condition**, choose the earlier question. **Heading**, **Payment**, and **File Upload** questions can't be chosen.
4. Under **Answer**, choose the answer that should make this question appear. For **Yes/No**, **Multiple Choice**, and **Checkbox** questions you can pick a specific answer or leave it on any answer. For other types, such as a text box, the question appears once anything has been entered.
5. Click **Save**.

Conditions can build on each other: a question that is itself conditional can decide whether a later one shows. If a question is hidden, every question that depends on it is hidden too.

### Collecting Files {#collecting-files}

A **File Upload** question lets the person filling in the form attach one **PDF**, **JPG** or **PNG** file of up to 10 MB, such as a copy of a driver's licence or a working-with-children card for a volunteer application. It works only when your church has connected its own **Google Drive**, **Dropbox** or **OneDrive** under [Settings > File Storage](../settings/church-settings.md#file-storage), so the **File Upload** type appears in the **Field Type** list once storage is connected. Files are saved privately to that storage and are never shared publicly. Visitors who are not signed in can upload too, after the same **I'm not a robot** check the form already asks for. After **Submit**, the button shows a spinner and reads **Submitting…**, and each File Upload question shows a progress bar with the percent sent until its file has uploaded.

In the submissions table and on a submission, the answer shows the file's name as a link. Staff who manage the form can click it to open the file: with Dropbox or OneDrive it opens through a short-lived link; with Google Drive it opens in Drive, so sign in with the Google account that connected storage (or one it has shared the **B1 Files** folder with). The CSV export shows the file name, and **File Upload** questions are left off the [printed form](#printing-a-blank-form). Files stay in your storage until the submission is deleted. If your church disconnects its storage later, people see "File uploads are not available for this form right now." when they submit a form with a File Upload question.

### Adding Section Headings {#adding-section-headings}

Choose the **Heading** field type to break a long form into sections, such as "Contact Information" or "Medical Details." Enter the heading's **Title** and, optionally, a **Description** with instructions for that section. Headings have no placeholder and can't be required.

On the form, a heading shows as a section title with its description beneath it, and on the [printed form](#printing-a-blank-form) it prints as a title with a line under it. Headings don't collect an answer, so they are left out of the submissions table, the summary, and the CSV export.

## Managing Form Members {#managing-form-members}

Stand Alone forms have a **Form Members** tab for giving people access to just that form.

1. Open your form and go to the **Form Members** tab.
2. In **Add Person**, search for a person and click the add icon next to their name. New members start as **View Only**.
3. In the **Permission** column, click the role you want:
   - **Admin** — Can edit the form and view all submissions.
   - **View Only** — Can view submissions but cannot edit the form.
4. Turn on **Email Notification** for anyone who should get an email each time the form is submitted.

To take someone off the form, click **Remove** on their row and confirm. For how form members compare with the church-wide **Form Admin** and **Edit Forms** permissions, and what each can see, read [Form Access & Permissions](./form-access.md).

## Creating a Person Record from Submissions {#creating-a-person-record}

A Stand Alone form, such as an online connect card, can add each new visitor to **People** for you. Open the form, click **Edit Form**, check **Create a person record from submissions**, and click **Save**.

B1 uses the titles of your questions to decide which answers to save to the new person:

| Question title | Saved as |
|---|---|
| **First Name** and **Last Name** (or a single **Name** question) | Name |
| **Email** | Email |
| **Phone** | Mobile phone |
| **Address** (or **Street Address**) | Street address |
| **Apartment or Suite** (or **Address Line 2**) | Second address line |
| **City** | City |
| **State** (or **Province**) | State |
| **Zip** (or **Postal Code**) | Zip |

Use a separate **Textbox** question for each part of the address, and title it exactly as shown. Answers to any other questions stay with the submission.

A new person is created only when the submission includes an email address, so make the **Email** question required. The new person is added as a **Guest** in their own household.

If someone with that email is already in B1, the submission is attached to them and their record is not changed, not even blank fields, because anyone can fill out a public form. To see what they entered, open the person in **People** and look under **Forms** (see [Managing Submissions](./managing-submissions.md)).

To let staff know when someone submits the form, either:

- Add them as [form members](#managing-form-members) and turn on **Email Notification**.
- Build a workflow with a [**Form · Submitted** trigger](../serving/workflows.md#triggers) for this form and a step that has a **Create Task** action.

## Linking a Form to a Group {#linking-a-form-to-a-group}

You can link any Stand Alone form to a group -- for example, a prayer request form for a small group, or a medical release for a youth trip:

1. Open the form and click **Edit Form** (or click **Edit** next to the form on the Forms list).
2. Under **Linked group**, select the group, or leave it set to **None**.
3. Click **Save**.

Once a form is linked:

- **Group members** see the form in a **Forms** section on the group's page on B1.church while the form is open, with a **Fill out** button that opens it (see [Group Details](../../b1-church/groups/group-details.md#linked-forms)).
- **Group leaders** also see closed forms, and can read every submission's answers and print them (one submission or **Print all**). Leaders can only view answers -- they can't edit the form unless they are also [form members](#managing-form-members).
- **In B1 Admin**, the group's page shows a **Linked forms** section listing each linked form as **Open** or **Closed**. It appears for the group's leaders and for people who can administer forms. See [Group Members](../groups/group-members.md#linked-forms).

A form is closed when it is outside its availability timeframe. Archived forms are not shown on the group page.

### Automatically Adding Submitters to a Group {#automatically-adding-submitters-to-a-group}

Linking a form to a group doesn't add anyone to it on its own. To add every submitter to the linked group's roster, also check **Create a person record from submissions** in the form's settings and click **Save**.

Each time someone submits the form, the matched or newly created person is added to the group (existing group members are skipped). This is useful for things like a camp sign-up form that should automatically build the camp's roster group.

### Sending a Follow-up Email {#sending-a-follow-up-email}

With **Create a person record from submissions** checked, you can also email each person who submits the form. Fill in **Follow-up Email Subject** and **Follow-up Email Body** in the form's settings. You can use the `{firstName}` and `{churchName}` tokens in both. The email is only sent when both fields are filled in.

Add the `{answers}` token to the body to include a copy of what the person submitted: a table with each question and their answer. Yes/No questions read **Yes** or **No**, multiple choice and checkbox answers show the choice text people saw, and headings and questions left blank are skipped. `{answers}` only works in the body; in the subject it is left out.

Replies to the follow-up email go to your church's [Support Contact](../settings/church-settings.md#general-support-contact) when it is an email address.

:::info
Follow-up emails only go out after your church has been approved to send group email, and they count toward your church's daily email limit. See [Turning On Group Email for Your Church](../groups/group-members.md#turning-on-group-email-for-your-church).
:::

## Duplicating a Form {#duplicating-a-form}

To reuse a form as a starting point for a new one, click **Duplicate** next to the form in the Forms list and confirm. A **Form duplicated** message appears, and B1 creates an exact copy of the form — including all questions — which you can then rename and edit independently.

:::tip
Duplication is handy for recurring events where the registration questions stay the same from year to year. Duplicate last year's form, update the name and dates, and you're ready to go.
:::

## Configuring Form Properties {#configuring-form-properties}

You can update your form's name and settings at any time: open the form and click **Edit Form** on the left side of the page, or click **Edit** next to the form on the Forms list. The left side of the form page shows the form's type (**People** or **Stand Alone**) and, for Stand Alone forms, whether it is **Public** or **Restricted** and its unique **public URL** that you can share with anyone.

The **Edit Form** settings are:

- **Form Name** -- The name shown in B1 Admin and at the top of the form.
- **Description** *(Stand Alone)* -- Text shown above the questions on the public form page, useful for telling people what the form is for before they start filling it out. It supports Markdown, so you can use `**bold**`, `*italic*`, lists, and links. The formatting shows on the public form page, on the form's page in B1 Admin, and on the printed form. Plain text with line breaks looks the same as before.
- **Header Photo** *(Stand Alone)* -- See [Adding a Header Photo](#adding-a-header-photo).
- **Form Access** *(Stand Alone)* -- **Public** lets anyone with the link fill in the form; **Restricted** requires people to sign in to your church's site before they can open it. See [Who Can Fill In a Form](./form-access.md#who-can-fill-in-a-form).
- **Set Form Availability Timeframe** *(Stand Alone)* -- Choose **Yes** and set an **Availability Start Date** and **Availability End Date** to accept submissions only between those dates (the end date counts in full). Outside them, the form is closed, though people who manage the form can still submit it.
- **Thank You Message** -- What people see after they submit (see below).
- **Display Mode** -- **Standard** shows every question on one page; **Conversational (one question at a time)** steps through the questions one by one.
- [**Create a person record from submissions**](#creating-a-person-record) *(Stand Alone)*, **Linked group**, and the follow-up email fields -- See [Creating a Person Record from Submissions](#creating-a-person-record), [Linking a Form to a Group](#linking-a-form-to-a-group), and [Sending a Follow-up Email](#sending-a-follow-up-email).

Click **Save** to keep your changes. To remove a form permanently, click **Delete** in the form's settings and confirm; to keep it but hide it from the list, [archive](./index.md#what-you-can-do) it instead.

### Adding a Header Photo {#adding-a-header-photo}

Stand Alone forms can show a **Header Photo** across the top of the form. In the form's details, click the photo box or **Add Photo**, then pick or upload an image (it is cropped to a 16:9 shape). Click **Save**. The photo appears under the form's name, above the description, on the form's public URL page and wherever the form is embedded with the website **Form** element. Use **Change Photo** to replace it or **Remove** to take it off.

Use the **Thank You Message** field to set what people see after they submit the form, including on the form's public URL page. If you leave it blank, they see "Thank you for submitting the form!" For what members see when they open a Public or Restricted form, and where their past submissions appear, see [Filling Out Forms](../../b1-church/getting-started/filling-out-forms.md) and [My Forms](../../b1-church/getting-started/my-forms.md).

:::tip
Stand Alone forms are great for event registrations. Share the public URL via email, social media, or embed the form directly on your church website.
:::

:::info
To embed a form on your B1 website, go to your website editor, add a new section, and select the **Form** element. Then choose the form you want to display. See [Managing Pages](../website/managing-pages.md) for details on editing your website.
:::
