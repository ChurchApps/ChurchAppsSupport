---
title: "Server Administration"
description: "For Server.Admin users only: reset two-factor sign-in, impersonate accounts, moderate Commons, and approve church email in B1 Admin."
---

# Server Administration

<div class="article-intro">

Server administration features in ChurchApps are available only to users with the **Server.Admin** permission. These tools are used for platform operations, support, and troubleshooting across all churches in the system.

</div>

:::warning Access Restricted
The features described on this page require **Server.Admin** permission and are not available to regular church administrators. They are intended for platform operators and support staff only.
:::

## Accessing Server Admin

Users with Server.Admin permission can access the server admin panel from B1 Admin:

1. Log in to [admin.b1.church](https://admin.b1.church)
2. Open the [Jump menu](../b1-admin/introduction.md#getting-around-with-the-jump-menu), expand **Settings**, and click **Server Admin**. (You can also go straight to `admin.b1.church/admin`.)
3. The Server Admin panel lists its sections down the left side in three groups: **Directory** (Churches, Users, Impersonate User), **Operations** (Today, Background Jobs, Commons, Scorecard), and **System** (Translation Lookups, Server Health, Database Migrations)

## Today {#today}

The **Today** section shows what needs a person now. So far one of its six boxes is in use: **Scheduled jobs**. The others say **Not watched yet**.

**Scheduled jobs** reads **All ran on time**, or how many jobs need attention. Jobs that stopped or keep failing are listed below the boxes, each with where it runs (**AWS** or **GitHub**) and its last success. If the check itself fails, the box says **Couldn't check** or **Couldn't check GitHub**, so a failed check never looks like good news. The page refreshes every 5 minutes.

The GitHub jobs are checked only on the ChurchApps production server, which also emails support once when one of them stops succeeding. The data comes from [`GET /membership/serverHealth/today`](./api/endpoints/membership.md#server-health).

## Resetting Two-Factor Sign-In

If a user has [two-factor sign-in](../b1-admin/profile/managing-profile.md#two-factor-sign-in) turned on and has lost both their phone and their backup codes, a server admin can turn it off:

1. Open the **Users** section of the Server Admin panel and look up the user.
2. Users with two-factor sign-in show a **Two-factor on** badge. Click **Reset 2FA** next to it.
3. Confirm the prompt. Only do this after confirming who you're talking to.

The user can then log in with just their password and set up two-factor sign-in again from their profile. Resets are written to the audit log as `mfa_reset`. The endpoint is `POST /membership/users/mfa/reset/:userId` and requires Server.Admin.

## User Impersonation

The impersonation feature allows server admins to log in as another user for support and troubleshooting purposes. This is useful when investigating user-reported issues or helping churches configure their systems.

### How to Impersonate a User

1. Open the **Impersonate User** section of the Server Admin panel
2. Enter the user's name or email address in the search field
3. Click **Search** or press Enter
4. From the search results, click on the user you want to impersonate
5. Confirm the impersonation in the dialog that appears
6. You will be logged in as that user and redirected to their account

### Important Notes

- Impersonation creates a new session with the target user's permissions and church access
- Your original admin session ends when you impersonate another user
- All actions taken while impersonated are logged in the audit trail
- To return to your admin account, log out and log back in with your credentials
- Use impersonation only when necessary for support purposes and always inform users when accessing their accounts for support

### API Endpoint

The impersonation feature is backed by the `/users/:userId/impersonate` endpoint in the Membership API. See [Membership Endpoints](/docs/developer/api/endpoints/membership#users) for technical details.

### Security Considerations

- Impersonation requires Server.Admin permission - this permission should be granted sparingly and only to trusted platform operators
- All impersonation events are logged with the admin user ID and target user ID
- Churches are not notified when impersonation occurs, so establish clear policies for when and how this feature should be used
- Consider documenting impersonation events in your support ticket system for accountability

## Commons Moderation

Commons is the shared moderation queue for user-submitted content across products — WorshipCommons songs, Lessons.church lessons, FreeShow templates, and B1 website builder templates all flow through the same queue instead of separate per-product review tools.

### Accessing Commons

1. Choose **Commons** in the Server Admin panel's left list.
2. You will see three sub-tabs: **Queue**, **Reports**, and **Assets**.

A limited **music editor** role can also see the Queue tab, but is blocked from approving submissions that change a song's rights or licensing.

### Queue

The Queue lists every pending submission across all products, filterable by product and asset type. Each row shows whether the submission is a new asset, an edit by its original author, or an edit by a third party, along with the submitter's approval track record and how long the submission has been waiting (flagged once it passes 72 hours).

Click **Review** to open a drawer with field-level diffs, file previews, and an embedded read-only preview of the item. Use the **a**/**r** keyboard shortcuts to approve or reject, and **j**/**k** to move to the next or previous submission without leaving the drawer. Rejecting requires selecting a reason (for example quality, duplicate, licensing, ccli, ai, or off-topic) and a note.

### Reports

The Reports tab handles copyright and policy/quality reports filed against already-published assets, split into separate Copyright and Policy & Other queues plus a Resolved history. Claim a report to start working it, then resolve it with a resolution (upheld, dismissed, or duplicate) and an action (none, unpublish, or remove).

### Assets

The Assets tab is a searchable browser of published content with actions to **Feature** an asset (highlights it on the product's home page), **Unpublish**/**Republish** it, or **Remove** it (with a copyright or policy reason).

For songs specifically, this is also where a song becomes **Sunday-ready**, the badge churches see on it in B1 Admin's song search: a reviewer opens the asset and marks each published key as **Listened** once they've listened through it and confirmed the score, chords, and slides are all present. A song only becomes Sunday-ready once every key is checked off.

:::info
Commons moderation is staff-only — individual churches never see this queue. The one place an individual church's B1 Admin touches Commons data is the "WorshipCommons — free" section of the [song search](/docs/b1-admin/serving/songs#free-songs-from-worshipcommons), which only surfaces published songs.
:::

### Writers

The Writers tab connects a songwriter's ChurchApps account to their WorshipCommons writer page. Search for the writer, then click **Link account** and choose the account, or **Unlink** to remove the connection. The linked account can edit the writer page's bio, links, and support links. Use this for co-writers: one who has no writer record yet can be linked by their full credit name.

See the [Content Commons architecture](/docs/developer/architecture/commons) page for the underlying data model and submission lifecycle.

## Group Email Approval

Churches cannot send church-written email (group email, form follow-ups, workflow emails, and account invites) until a server admin approves them. This keeps bot-registered churches from using the shared ChurchApps sending address for spam.

1. Choose **Churches** in the Server Admin panel's left list.
2. Each church shows a **Group Email** chip: **Approved** (green) or **Not approved** (outlined).
3. Click the chip and confirm to approve the church, or to revoke an approval.

Church staff ask for approval with the **Request review** button in B1 Admin's Send Email dialog. The request is emailed to the support address and lists the church's name, ID, registration date, location, and who asked. A church can send one request per week. See [Church-authored email limits](/docs/developer/architecture/notifications#church-authored-email-limits) for the daily allowance and the automatic pause on bounces and complaints.

## Scorecard {#scorecard}

The **Scorecard** section replaced Usage Trends. It has a row for each of the last 12 full months:

- **Signed In** -- churches where someone signed in to B1 Admin, B1, Lessons.church, or FreePlay, with a count for each product. FreePlay TVs count too.
- **FreeShow** -- an estimate, because FreeShow has no login: computers that opened it that month, from Google Analytics, divided by 3.
- **Active Churches** -- signed-in churches plus the FreeShow estimate.
- **Countries** -- where the signed-in churches are.
- **New That Stayed** -- of the churches that signed up that month, how many signed in on 5 or more days in their first 90. It is empty until all of them have had their 90 days.
- **Cost Per Church** and **Equivalent Per Church** -- what each active church costs to serve, next to what an average church would pay for similar tools.

Point at an underlined number to see how it was worked out. **What the numbers mean**, under the table, explains each column. The columns that depend on FreeShow stay empty until Google Analytics is connected on the server.

## New Churches Report {#new-churches-report}

To see how many new churches keep using B1, open `/admin/report/newChurches` in B1 Admin. There is no menu item for it. Choose a **Start Date** and an **Application**, and the report shows, for each month:

- how many churches signed up
- how many came back on another day
- how many logged in on 5 or more days
- how many logged in during a later month

The latest month always looks low, because those churches have had little time to return.

## Database Migrations {#database-migrations}

The **Database Migrations** tab has nothing to manage any more. The Api stores its data in SQLite files and upgrades them itself (see [Schema Changes](/docs/developer/api/database#schema-changes)). The tab shows only the note "SQLite databases are upgraded automatically when the server opens them. No manual migration is required."

`GET /membership/serverHealth/migrations` still answers, with `storage: "sqlite"` and an empty `modules` list. The routes that ran, detected, or recorded migrations have been removed.

## Delegating Server Admin Access to Connected Apps {#oauth-delegation}

Apps connected through OAuth (such as the [Claude connector](/docs/b1-admin/integrations/claude)) never receive your **Server.Admin** permission by default. When a server admin connects a self-registered app, the B1 Admin consent page adds a **Grant full server admin access** checkbox. Ticking it gives the app all of your permissions in the church plus server-wide admin rights, including changes that affect other churches. Its access tokens last at most 15 minutes, and renewal fails as soon as you lose **Server.Admin**. Only enable it for an app you trust. See [Server Admin Delegation](/docs/developer/api/connected-apps#server-admin-delegation) for the full rules.

## Related Pages

- [Authentication & Permissions](/docs/developer/api/endpoints/authentication) — Permission model and JWT authentication
- [Membership Endpoints](/docs/developer/api/endpoints/membership) — User and church management API
- [Audit Log](/docs/b1-admin/reports/audit-log) — View activity logs for a church
- [Content Commons Architecture](/docs/developer/architecture/commons) — Shared asset model and moderation lifecycle
