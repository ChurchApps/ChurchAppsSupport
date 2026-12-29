---
title: "Data Security"
description: "See how ChurchApps protects your church's data in B1 Admin, what is stored, which outside services receive it, how long copies are kept, and the GDPR data tools."
---

# Data Security

<div class="article-intro">

While there is no such thing as a perfectly secure system, ChurchApps takes data security seriously. This page explains the measures taken to protect all data entered into B1.church Admin and other ChurchApps products.

</div>

<div class="prereqs">
<h4>Before You Begin</h4>

- Review this page to understand how your church's data is protected
- Set up [Roles & Permissions](./roles-permissions.md) to control who can access sensitive information
- Familiarize yourself with the [privacy policy](https://churchapps.org/privacy)

</div>

## Limiting Sensitive Data Stored

We never store the full card or bank account numbers used for giving. With Stripe, card details go straight from the giver's browser or phone to Stripe and never reach our servers. For a saved payment method we may keep a short description, such as the card type and last four digits.

We also never store passwords. Each password goes through a one-way hash, so nobody can read it back from the database, including us.

## What Is Stored

What B1 holds depends on what your church enters. Much of it is private, and some of it is sensitive:

- **People:** names, contact details, birth dates, gender, marital status, photos, households, and any custom fields, notes, and documents your church adds
- **Children:** the same details as other people, plus check-in records and who may pick them up
- **Health details:** name tag notes, which often hold a child's allergies, and anything about health your church puts in a form, note, or custom field
- **Giving:** who gave, when, how much, and to which fund
- **Attendance, groups, and serving**
- **Messages:** emails, texts, group conversations, and private messages sent through B1
- **Sign-ins:** login emails, sign-in times, and internet addresses

Being listed in a church's records can also show a person's religion, which UK and EU law treats as sensitive.

:::warning
If someone broke into a church's records, any of the information above could be exposed. Full card and bank account numbers and readable passwords would not be, because we don't store them. Enter only what your church needs, and use [Roles & Permissions](./roles-permissions.md) to limit who can see it.
:::

## Using Standard Best Practices

Data is encrypted on its way to and from our servers with HTTPS, and encrypted where it is stored on Amazon Web Services (AWS). The databases can't be reached directly from the internet.

You can turn on [two-factor sign-in](../profile/managing-profile.md#two-factor-sign-in) for your own account, and Domain Admins can review changes in the [Audit Log](../reports/audit-log.md).

## Backups

Each church's file is copied to separate AWS storage, usually within 15 minutes of a change. We also keep older copies, usually up to two weeks old, in case a problem isn't noticed right away. Copies made before server maintenance are kept for up to 30 days. Backups are encrypted and are not public.

When you delete or anonymize someone, the change is immediate in B1, but the older copies still hold that person until they are replaced or removed, which can take up to 30 days.

## Data Segregation

Each church's data is stored in its own database file. Your people, groups, giving, attendance, messages, tasks, and website content are kept in a file that belongs to your church only, and the file does not accept records from another church. Within a church's file, each part of B1 (Membership, Giving, Attendance, Messaging, Doing and Content) keeps its own set of tables.

A separate shared database holds what is needed before a church is chosen, such as login accounts with hashed passwords, the list of churches, and which churches each login belongs to.

:::info
Because every church has its own file, its records are kept apart from every other church's. Your roles and permissions control who inside your church can see each kind of data.
:::

## Limited Access

Only the server administrators who need it can sign in to the production servers. This is currently two individuals, who are also members of the board. Developers, volunteers, and other board members are not given access. Automated jobs also reach the servers to release updates and look after the databases.

## Privacy Policy

Your data is yours, and we never sell it. We do share some of it with the services that help us run B1, listed under [Sub-Processors](#sub-processors). You can read our full privacy policy [here](https://churchapps.org/privacy).

## GDPR Compliance

ChurchApps supports GDPR compliance for churches with members in the UK or European Union. Here's how we address the key requirements:

### Data Subject Rights

ChurchApps provides tools to help churches respond to data subject requests:

- **Right of Access (Article 15)** — Members can request a copy of their personal data by contacting their church. Domain Admins can export any person's data with **Export Data** on the person's record, or from the **Data Management** section of the person's edit form, in B1.church Admin.
- **Right to Erasure (Article 17)** — Members can request account deletion themselves from their Profile page (see [Reviewing Account Deletion Requests](../profile/account-deletion.md)), or by contacting their church directly. Domain Admins can also anonymize a person's data across all modules from the **Data Management** section on the person detail page. Anonymization replaces personal information with generic values while preserving aggregate records (donation totals, attendance counts) needed for church financial reporting.
- **Right to Restriction (Article 18)** — Members can request restriction of processing by contacting their church, including opting out of communications.
- **Right to Data Portability (Article 20)** — Domain Admins can export personal data in a structured, machine-readable JSON format on behalf of members who request it.

### Using the Data Management Tools

Only **Domain Admins** can use these tools. To access them for an individual:

1. Go to **People** in B1 Admin and open the person's record.
2. Click **Edit** to enter edit mode.
3. Scroll down to the **Data Management** section (collapsed by default) and click to expand it.
4. Use **Export Data** to download a JSON file of the data stored for that person. Private messages are not included. (The same **Export Data** link is also among the actions under the person's name, without opening the edit form.)
5. Use **Anonymize** to replace personal information with generic values. You will be asked to type `ANONYMIZE` to confirm — this action cannot be undone.

:::warning
Anonymization is permanent. Donation totals and attendance counts are preserved for financial reporting purposes, but all personal identifiers (name, email, address, etc.) are removed and cannot be recovered.
:::

### Data Processing

ChurchApps acts as a **data processor** on behalf of your church (the **data controller**). For our own records of the churches and leaders who sign up, ChurchApps is the controller. Our [Data Processing Agreement](https://churchapps.org/terms) outlines the responsibilities of each party, including sub-processor usage, breach notification procedures, and data handling on termination.

### International Data Transfers

ChurchApps data is hosted on Amazon Web Services (AWS) in the United States. Transfers to AWS from the UK/EU are covered by its Standard Contractual Clauses (SCCs) under the [AWS Data Processing Addendum](https://aws.amazon.com/compliance/data-processing-addendum/). The AWS DPA is automatically incorporated into the AWS Service Terms for all customers. The other services listed below have their own terms.

For details on how transfer risks have been evaluated, see the [Transfer Risk Assessment](./transfer-risk-assessment.md).

### Sub-Processors

These services receive some data so that B1 can work on churchapps.org's servers:

| Service | What it is for | What it can receive |
|---|---|---|
| **Amazon Web Services (AWS)** | Runs our servers, stores data, sends email | All data in B1 |
| **Vercel** | Runs the b1.church websites and member app | Pages visited, internet address, and browser details. When someone is signed in, their browser also sends their name, email, and sign-in token |
| **Sentry** | Tells us when something breaks | Error details, which can include what was being saved at that moment, page addresses, internet address, and device. It also records the screen steps of some visits, with text hidden and images blocked out |
| **Google Analytics** | Counts how B1 is used | Pages visited, device, approximate location, and which church's site it was |
| **HubSpot** and **Mautic** | Our contact with churches that sign up | The church's name and address, and the name and email of the person who registered it. Mautic also receives the email address used at sign-in, to count sign-ins by church leaders |
| **OpenRouter**, **Vercel**, **OpenAI**, and the AI companies they connect to | Help chat, AI people search, and AI website and sermon tools | What you type into the tool, which could include a name, website text and pictures, and sermon captions. AI people search does not send your member list |
| **Expo**, **Apple**, **Google**, and browser makers | Deliver notifications to phones and browsers | The notification's text and the device's address for notifications |
| **Google** | Checks against robots when someone gives, registers, or sends a form without signing in, and maps on church websites | Internet address, browser details, and the address being shown |
| **OpenStreetMap** | Finds a church on the map | The church's address |

These receive data only if your church or the person signing in chooses to use them:

| Service | What it can receive |
|---|---|
| **Stripe**, **PayPal**, **Square**, **Paystack**, **PawaPay**, **Kingdom Funding**, or **ePayMints** | The giver's name, contact details, gift, and payment details |
| **Google** or **Microsoft** sign-in | That the person is signing in to B1. They send us the person's name, email, and photo |
| **Texting and WhatsApp providers**, such as Twilio or Clearstream | Phone numbers and message text |
| **Google Drive**, **Dropbox**, **OneDrive**, and other file storage and content providers | The files your church links or stores there |
| **Apps you connect yourself** with an API key, webhook, or AI assistant | Whatever you allow the app to read |

If you run B1 on your own server, the services you set up take the place of these.

:::info
For full details on how we handle personal data, see our [Privacy Policy](https://churchapps.org/privacy) and [Terms of Service](https://churchapps.org/terms). If you have questions about GDPR compliance, contact us at support@churchapps.org.
:::
