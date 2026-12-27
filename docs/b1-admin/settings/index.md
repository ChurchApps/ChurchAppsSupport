---
title: "Settings"
description: "Find your way around B1 Admin's Settings: church info, branding, campuses, custom fields, user roles, and the B1.church app navigation."
---

# Settings

<div class="article-intro">

The Settings section is where you configure your church's account, branding, and administrative options in B1 Admin. From here you can manage everything from your church name and subdomain to user permissions and mobile app configuration.

</div>

## What You Will Find Here

The Settings area is organized into the following sub-sections:

1. **Settings** -- Configure your church's basic information, subdomain, region (date and phone format), giving, texting provider, file storage, and more. See [Church Settings](./church-settings.md) for details. To use your own domain name (e.g. yourchurch.org), see [Custom Domain](./custom-domain.md).
2. **Campuses** -- Add and manage multiple physical locations for your church. Once created, campuses appear on person profiles, in attendance setup, and in the Demographics dashboard. Reached as a section on the main Settings page rather than a separate navigation item. See [Campuses](./campuses.md) for details.
3. **Customizations** -- Add custom fields to people, groups, funds, donations and other records with a JSON customization pack, and choose where each field shows. Also holds the **Titles** list and **Safe Mode**. It replaced the old **Custom Fields** section, and its fields were moved into a pack for you. See [Customizations](./customizations.md) and, for person fields, [Custom Fields](./custom-fields.md).
4. **Roles** -- Control what each staff member and volunteer can see and change. See [Roles & Permissions](./roles-permissions.md).
5. **Email Templates** -- Save reusable email content for sending manually or from a workflow. See [Email Templates](./email-templates.md) for details.
6. **Audit Log** and **Batches** -- Review changes made across your account ([Audit Log](../reports/audit-log.md)), and review or undo bulk imports and bulk people actions within 30 days ([Batches](./batches.md)).
7. **Server Admin** -- Advanced administration tools, shown only to ChurchApps server administrators.

:::info
**Mobile Apps** configuration and **Forms** now have their own top-level navigation items -- **Mobile** and **Forms** (found under **People**) -- rather than living inside Settings. See [Mobile App Settings](./mobile-app.md) and [Creating Forms](/docs/b1-admin/forms/creating-forms) for details.
:::

## The Main Settings Page

When you first open the Settings page, the panel on the left shows your **church name**, **subdomain**, and address, along with an **Import/Export** link that opens the import/export tool for transferring data between systems.

Below that, a **Configuration** list links to each settings section: **Church Information**, **General**, **Region**, **Giving**, **Texting**, **File Storage**, **Content Providers** (your church's [custom content providers](../serving/scheduling-lessons.md#adding-a-custom-provider)), **Domains**, **Grade Promotion**, **Check-In**, **Volunteer Signup**, **Giving privacy**, **Campuses**, **Customizations**, and **Developer**. Each item shows a one-line summary of its current setting, and sections that still need setting up (such as Giving, Texting, or Domains) are marked with a small dot. **Giving** only appears for people who can edit giving settings. On a phone the list is hidden; scroll the page to reach each section. All of the sections are on one page -- click a name in the list to scroll to it, or just scroll down. Each section shows its current settings; click **Edit** in a section to change them.

The **Developer** section has three tabs: **API Keys**, **Webhooks**, and **Connected Apps**. See [API Keys, Webhooks & Connected Apps](../integrations/developer-settings.md) for the admin walkthrough, and [API Keys](../../developer/api/api-keys.md), [Webhooks](../../developer/api/webhooks.md), and [Connected Apps](../../developer/api/connected-apps.md) in the developer docs.

**Email Templates**, **Audit Log**, and **Batches** are separate pages -- open them from the [Jump menu](../introduction.md#getting-around-with-the-jump-menu) under **Settings**. Someone whose role has **View Roles and Users** but not **Edit Church Settings** still sees **Settings** in the Jump menu, but for them it opens straight to **Roles**, and the other Settings pages are not listed.

Start with the **Church Information** section to edit your church's name, address, and contact information -- see [Church Settings](./church-settings.md). To manage user roles, open the [Jump menu](../introduction.md#getting-around-with-the-jump-menu) and choose **Settings > Roles** -- see [Roles & Permissions](./roles-permissions.md).

:::tip
Start by configuring your church name and branding under **Church Information**, then set up [Roles](./roles-permissions.md) to invite your team members with the right level of access.
:::

:::info
For information about how your data is protected, see [Data Security](./data-security.md).
:::

## Next Steps

- [Church Settings](./church-settings.md) -- Configure your church information and branding
- [WhatsApp Texting](./whatsapp.md) -- Send your church's texts over WhatsApp
- [Campuses](./campuses.md) -- Add locations for multi-site churches
- [Customizations](./customizations.md) -- Add fields, cards, buttons and columns to B1 Admin screens with a JSON pack
- [Roles & Permissions](./roles-permissions.md) -- Set up user roles and access control
- [Email Templates](./email-templates.md) -- Reusable email and text templates
- [Batches](./batches.md) -- Review and undo bulk imports and bulk people actions
- [Audit Log](../reports/audit-log.md) -- Who changed what, and when
- [Mobile App Settings](./mobile-app.md) -- Customize the navigation tabs and app theme colors of the B1.church PWA
- [Push Notifications](./mobile-app.md#push-notifications) -- Send or schedule push notifications to your app's users
- [Data Security](./data-security.md) -- Learn how your data is protected
