---
title: "WhatsApp Texting"
description: "Send B1 texts over WhatsApp: connect your church's own number, get message templates approved by Meta, and learn how sending differs from SMS."
---

# WhatsApp Texting

<div class="article-intro">

If your members use WhatsApp instead of SMS, you can choose WhatsApp as your church's texting provider. Group and individual texts, reminders, serving requests, workflow texts, and check-in messages then go out from your church's own WhatsApp number. Setup happens partly in B1 Admin and partly on the website of Meta, the company that owns WhatsApp.

</div>

<div class="prereqs">
<h4>Before You Begin</h4>

- A phone number for the church that can receive an SMS or a voice call and is **not in use on WhatsApp**. A number already on WhatsApp has to be deleted there first, and it can't be used in the WhatsApp or WhatsApp Business app while it is connected to B1.
- A Facebook account for the person doing the setup
- A payment card for Meta's message charges
- The web address of your church's privacy policy, which Meta asks for when you publish your app
- A B1 Admin user who can edit church settings and send texts
- Permission from the people you will message (see [Getting Permission](#getting-permission))

</div>

## How WhatsApp Differs from SMS {#how-whatsapp-differs-from-sms}

- **Meta approves the wording first.** B1 sends every WhatsApp message with a **template**, which is wording Meta has reviewed. A template can have blanks that you fill in each time. B1 gives you two general templates to submit, so you can start without writing your own.
- **Meta charges your church directly.** The price depends on the kind of message and the recipient's country. Marketing messages, which include general announcements, usually cost more than utility messages such as reminders. See [Meta's pricing](https://business.whatsapp.com/products/platform-pricing).
- **New accounts have a daily limit.** You can start messages with up to 250 different people in any 24 hours. Verifying your organization with Meta is one way to raise the limit to 2,000.
- **Delivery is not guaranteed.** Meta can limit how many marketing messages a person receives, and it does not deliver them to United States numbers.
- **Messages are shorter.** A message you write yourself can have up to 900 characters, and its line breaks are removed.

## Set Up Your Meta Account {#set-up-your-meta-account}

Keep a private note open as you work. You will collect three values for B1: an **access token**, a **WhatsApp Business Account ID**, and a **phone number ID**.

:::info
Meta changes its screens often, so a button may have a slightly different name from the one shown here. Meta's own [getting started guide](https://developers.facebook.com/documentation/business-messaging/whatsapp/get-started) has the latest steps.
:::

### 1. Create a Meta App {#create-a-meta-app}

1. Go to the [Meta App Dashboard](https://developers.facebook.com/apps/), sign in, and click **Create App**.
2. Enter a name, such as your church's name, and a contact email.
3. Choose **Connect with customers through WhatsApp** and click **Next**.
4. Choose your church's business portfolio, or create one if you don't have one yet.
5. Finish the remaining screens and click **Create app**.
6. Click **Start using the API**. In **API Setup**, select your account or click **Create a WhatsApp Business account**.
7. Copy the account's ID. This is your **WhatsApp Business Account ID**. Meta now calls it the **Messaging account ID** on some screens.

### 2. Add Your Phone Number {#add-your-phone-number}

1. In **API Setup**, add your church's phone number. Meta also gives you a test number, but don't use that one in B1.
2. Enter your church's name as the display name. This is the name people see in WhatsApp.
3. Enter the code Meta sends to the number by SMS or voice call.
4. Select your number in the **From** list and copy its **Phone number ID**. This is a long ID, not the phone number itself.
5. In [WhatsApp Manager](https://business.facebook.com/wa/manage/home/), add a payment method to the account.

### 3. Create a Permanent Access Token {#create-a-permanent-access-token}

The token that **API Setup** offers is for testing and soon stops working. Create a permanent one instead:

1. Open [Meta Business Settings](https://business.facebook.com/settings/) and click **System users**.
2. Click **Add**, enter a name such as *B1*, and choose the **Admin** role.
3. Select the new system user and click **Assign assets**.
4. Select your app and turn on **Manage app**. Then select your WhatsApp account and turn on full control. If Meta lists a WhatsApp account and a Messaging account separately, do this for both.
5. Click **Assign assets**. It can take a few minutes for the change to appear.
6. Click **Generate token**, select your app, and choose the option for a token that never expires.
7. Select the **whatsapp_business_messaging** and **whatsapp_business_management** permissions.
8. Click **Generate token** and copy the token.

:::warning
Anyone with this token can send messages that your church pays for. Don't email it or share it in a chat.
:::

## Connect WhatsApp in B1 Admin {#connect-whatsapp-in-b1-admin}

1. On the **Settings** page, click **Texting** in the left-hand list, then click **Edit** in the **Texting** section.
2. Set **Provider** to **WhatsApp**.
3. Enter your **Access Token**, **WhatsApp Business Account ID**, and **Phone Number ID**.
4. Click **Save**.

Saving replaces your previous texting provider. If you go back to that provider later, you need to enter its keys again.

### Register Your Number {#register-the-number}

Meta won't send messages from your number until it is registered. Add and verify the number with Meta first, as described in [Add Your Phone Number](#add-your-phone-number).

1. After saving your WhatsApp details, open the **Texting** section again with **Edit**. Find **WhatsApp number**, which shows your number, its display name, and whether it is **Connected** or **Not connected**.
2. If it is **Not connected**, enter a **6-digit PIN**. If the number already has a two-step verification PIN, enter that one. Otherwise, choose a new one, and it becomes the number's PIN.
3. Click **Register number**. When it works, you see *The number is registered with Meta.*

B1 does not save the PIN, so keep it with your church's other passwords.

If Meta later approves a new display name for the number, click **Register again** so the new name takes effect. You don't need it at any other time.

:::warning
Meta blocks a number for 72 hours after 10 registration attempts. If you get an error, read it before you try again.
:::

### Connect Replies and Delivery Results {#connect-replies}

This lets B1 record STOP replies and mark messages that could not be delivered. Your church needs it before you message members.

1. In B1 Admin, go back to the **Texting** section. If it is closed, click **Edit**. Copy the two read-only fields: **Inbound (STOP) webhook URL** and **Webhook verify token**.
2. In the [Meta App Dashboard](https://developers.facebook.com/apps/), open your app. Go to **Use cases**, click **Customize** next to the WhatsApp use case, and open **Configuration**.
3. Paste the inbound URL into **Callback URL** and the verify token into **Verify token**, then click **Verify and save**.
4. In the list of webhook fields, subscribe to **messages**.
5. Click **Publish** in the app's menu and complete what Meta asks for, such as an app icon and your privacy policy address. Until the app is published, Meta may send B1 only test events, and real STOP replies would be missed.

You also need to submit at least one general template from B1 Admin, as described next. That step tells Meta to send your account's replies to your app.

## Get Your Templates Approved {#get-your-templates-approved}

Once WhatsApp is saved, a **Message templates** area appears in the **Texting** section. It has two general templates:

| Template | Used for | Meta category |
|---|---|---|
| **Reminder** | Event, serving, and task reminders, volunteer requests, and check-in messages | Utility |
| **General announcement** | Anything your staff write themselves, including group texts and workflow texts | Marketing |

1. Choose a **Language**: English, Français, Português, or Kiswahili.
2. Under each template, click **Submit to Meta**. Your church's name is added to the wording for you.
3. Reopen the section later to check the status: **In review**, **Approved**, or **Rejected**. Review can take up to 24 hours.

For example, the English reminder reads:

> Reminder from Grace Church: *your message*
>
> Reply STOP to stop these messages.

Submit each general template in one language, the one most of your members read. B1 does not choose a language for each person. The word to reply with is STOP in every language.

If only **General announcement** is approved, reminders go out with it. The reverse is not true: until **General announcement** is approved, staff can send only the templates your church has written.

:::info
Meta decides the final category and can reject a template or change its category later. If it rejects one, the reason appears under the template.
:::

### Writing Your Own Templates {#writing-your-own-templates}

For messages you send often, such as a welcome to visitors, write a template in [WhatsApp Manager](https://business.facebook.com/wa/manage/message-templates/). Specific wording is clearer to Meta than a general announcement, and it keeps its line breaks.

- Mark each blank with double curly braces, such as `{{first_name}}` or `{{1}}`, and use each blank only once.
- Put wording before the first blank and after the last one. Meta does not accept a template that starts or ends with a blank.
- Keep blanks in the body of the message. B1 can't use templates with a picture, video, or document at the top, or with blanks in the header or buttons.

Approved templates appear under **Your own templates** in the **Texting** section and in the Text window.

## Send a Test Message {#send-a-test-message}

Try it with your own number before you message members:

1. Open your own record in B1 Admin and check that your mobile number is right.
2. Click **Send text message**, write a short message, and click **Send**.
3. When the message arrives in WhatsApp, reply **STOP**. After a moment, B1 should show that you have opted out of texts.
4. Reply **START** to get messages again.

If the message arrives but STOP has no effect, go back over [Connect Replies and Delivery Results](#connect-replies).

## Sending Messages {#sending-messages}

The **Text** button works in the same places as it does with [other texting providers](./church-settings.md#texting). In the Text window:

- **To use one of your own templates**, choose it under **WhatsApp template** and fill in each **Blank**. The finished message is shown below the blanks. Click a chip such as **First Name** to put a merge field in a blank.
- **To write a message yourself**, leave **Write your own message** selected. It goes out inside the **General announcement** template, on one line, with up to 900 characters.

[Workflow texts](../serving/workflows.md#sending-a-text) have no template list. If the finished text matches one of your approved templates word for word, apart from the blanks, B1 uses that template. Otherwise it uses **General announcement**. Reminders and check-in messages work the same way but use **Reminder**.

Replies other than STOP and START do not appear in B1.

:::warning
Don't rely on WhatsApp alone to reach parents in an emergency. A message can be delayed, or not delivered at all, so always have a second way to reach them.
:::

### Phone Numbers {#phone-numbers}

It is best to save numbers with the country code, such as +234 803 123 4567. If a number has no country code, B1 uses the country of your church's WhatsApp number. For a church with a Nigerian number, 0803 123 4567 becomes +234 803 123 4567.

## Getting Permission {#getting-permission}

Meta requires people to agree before you message them. The person must give you their mobile number and confirm that they want messages from your church, and your church's name must be clear when they agree. A paper form or a form on your website is fine. Keep a record of who agreed, and follow your country's privacy laws.

Members turn on reminders themselves with **WhatsApp messages** in their [Notification Preferences](../../b1-church/getting-started/notification-preferences.md).

Anyone can reply **STOP** to opt out. The exception is a person who hides their phone number behind a WhatsApp username. B1 can't tell who sent that STOP, so if someone tells you they are still getting messages, remove the mobile number from their record in B1 Admin.

## Troubleshooting {#troubleshooting}

- **"Your templates could not be loaded"** -- The access token or WhatsApp Business Account ID is wrong, or the token is missing the **whatsapp_business_management** permission. Check that you did not enter the phone number ID in the wrong box.
- **Meta can't verify the callback URL** -- Copy the **Inbound (STOP) webhook URL** and the **Webhook verify token** again from B1 Admin. Both must match exactly.
- **"The template was submitted, but Meta did not connect replies"** -- Your template is fine, but STOP replies won't reach B1. Check that the system user has full control of both the app and the WhatsApp account. Then submit a general template again, in another language if needed.
- **"Meta has not approved any of your WhatsApp templates yet"** -- Submit the general templates, or wait for Meta to finish its review.
- **"No approved WhatsApp template fits this message"** -- **General announcement** is not approved yet, and the message does not match any of your own templates.
- **"Your number could not be loaded"** -- Check the access token and **Phone Number ID**.
- **Registering fails with error 133005** -- The PIN is wrong. If you forgot it, open the number's settings in WhatsApp Manager and change it under **Two-step verification**.
- **Registering fails with error 133016** -- There were too many attempts. Wait 72 hours, then try again.
- **Every message fails** -- Check that the number shows as [**Connected**](#register-the-number), that the account has a payment method, and that the **Phone Number ID** in B1 is for your own number and not Meta's test number.
- **Some messages fail** -- The person may not use WhatsApp on that number, you may have reached your daily limit, or Meta may have held back a marketing message.

## Related Articles

- [Church Settings: Texting](./church-settings.md#texting) -- Other texting providers
- [Texting Group Members](../groups/group-members.md#texting-group-members) -- Message a whole group
- [Event Reminders](../calendars/event-reminders.md) -- Remind people about upcoming events
- [Notification Preferences](../../b1-church/getting-started/notification-preferences.md) -- What members can control
