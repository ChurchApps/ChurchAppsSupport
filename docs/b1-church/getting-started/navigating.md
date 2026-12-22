---
title: "Navigating B1App"
description: "Find your way around the B1.church member portal on a phone or computer: the Home dashboard, bottom tab bar, More page, and Me page."
---

# Navigating B1App

<div class="article-intro">

The member portal in B1.church is a phone-first web app that lives under `/mobile`. It works in any browser and can be installed on your home screen. This page explains the Home dashboard, the bottom tab bar, the More page, and the Me page.

</div>

## Tour Video

<YouTube id="TKZAHuWOQI0" title="A Tour of the B1.church Member App" next="A Tour of B1 Check-In" nextUrl="/docs/b1-checkin" />

<div class="prereqs">
<h4>Before You Begin</h4>

- You need to be [logged in](./logging-in.md) to see your personal information. Signed-out visitors can still browse public content and are offered a **Sign In** button where a feature requires an account.

</div>

## Home {#home}

Opening `https://yourchurchname.b1.church/mobile` takes you to the **Home** dashboard at `/mobile/dashboard`. Home is the landing page of the member portal. It starts with a greeting ("Good morning", "Good afternoon", or "Good evening" with your first name) and today's date, followed by sections that only appear when they apply:

- **Announcement bar** -- if your church has turned on the announcement bar for its website (B1 Admin **Site → Appearance**), the same banner shows at the very top of Home, above everything else. Tap its link to open the page it points to inside the app (a link to one of your church's own pages opens as that tab), or tap the **×** to dismiss it for a day (a changed announcement shows again right away). If your church turned on the scroll option, the message moves across the bar on one line; press and hold the bar to pause it.
- **Turn on notifications** -- when you are signed in and this device isn't set up for push notifications yet, a card at the top offers an **Enable Notifications** button (on an iPhone, **Install App** first) -- see [Push Notifications on This Device](./notification-preferences.md#push-notifications-on-this-device).
- **News** -- if your church turns it on, your church's latest blog posts as photo cards that slide along on their own. Tap a card to read the whole post without leaving the app, or tap **All news** for the full list. Each post has a **View on website** link to the same post on your church's website -- see [News](../content/news.md).
- **Photo tiles** -- tabs your church gave a photo (including Verse of the Day) appear as photo tiles under your church's name. Depending on your church's choice they are laid out as a two-column grid, a row you swipe sideways (which can also move along on its own), a list with a small thumbnail beside each name, or a combined layout -- three featured tiles as a grid with the next three listed beneath, or every tile in a self-advancing row with the first three listed beneath -- and an **All** link to the full list -- see [Home Screen Tiles](../../b1-admin/settings/mobile-app.md#home-screen-tiles). When the sideways row has more tiles than fit on screen, a row of dots under it shows where you are; tap a dot to jump to that tile. The row keeps moving forward, starting over from the first tile after the last. Every photo tab appears here, even one that also has a slot in the tab bar.
- **Your follow-ups** -- when you are signed in, your two newest open tasks and workflow cards (cards first), with an **All** link to the full **My tasks** list. Tasks and cards are listed newest first there and on your [Me page](./me-page.md) too -- see [My Tasks and Cards](./my-tasks.md).
- **Latest sermon** -- your church's newest sermon, with an **All sermons** link. A sermon without its own picture shows its series picture.
- **Verse of the Day** -- today's verse, over a picture if your church turns that on; tap it to open the full [Verse of the Day](../content/verse-of-the-day.md) page. Here on Home, the verse appears in your device's language when a translation is available (Chinese, Danish, Dutch, French, German, Italian, Korean, Norwegian, Portuguese, Russian, Spanish, or Swedish) and in English otherwise
- **You're serving** -- your next upcoming serving assignments, with an **All plans** link. If any assignment still needs your answer, those are shown first with a **Needs reply** badge and **Accept** / **Decline** buttons so you can respond right from Home (**Decline** asks you to confirm first); otherwise your next assignments show an **Accepted** or **Confirmed** badge. Tap an assignment to open its plan.
- **Your groups** -- up to three of your groups with their meeting time and location, and an **All groups** link
- **Upcoming events** -- when you are signed in, your next three upcoming group events and event registrations together, in date order, each with its date and time (and a thumbnail if the event has a photo). Each row is tagged **Event** (an event from a group you belong to) or **Registration** (an event you have [registered for](../events/registering.md)); an event you are registered for shows once, as a registration. Tap an event to open its group's events, or a registration to open your [registrations](../events/my-registrations.md). Tap **All upcoming events** to open the full upcoming list on your [Me page](./me-page.md#upcoming), which also includes your serving assignments and registrations.
- **My Attendance** and **My Forms** -- if your church turns them on, how many times you attended in the last 90 days with your two most recent visits, and your two most recent form submissions, with links to the full lists ([My Attendance](./my-attendance.md) and [My Forms](./my-forms.md)). These always appear on your [Me page](./me-page.md) either way -- see [Home Screen Sections](../../b1-admin/settings/mobile-app.md#home-screen-sections).
- **Giving** -- how much you have given this year ("Given in" the current year), a **Give** button (shown only when your church offers online giving), and a **History** link to your [donation history](../giving/donation-history.md). Hidden if your church has limited members' giving history to an earlier year or hidden it, in which case your church's giving tool shows as a button under **More from** instead
- **More from** *your church* -- buttons for the rest of the tools your church has turned on that are not already in the tab bar or shown above. The ones you use most move to the front.

The serving, groups, attendance, forms, and giving sections only appear when you are signed in, your church has that tool turned on, and you have something to show -- for example, an upcoming assignment or at least one group. On a computer, Home is laid out in two columns.

If you are signed out, Home shows a **Welcome** heading in place of the greeting and, under **Upcoming events**, up to three of the church's upcoming events that take registrations, each with a **Register** link (plus an **All upcoming events** link to the **Groups** screen when there are more). It also shows a short prompt ("Sign in to see your groups, giving, and more.") and a **Sign In** button. The prompt shows even when your church hasn't set up anything else for Home yet. Your church can reword this prompt or hide it -- see [Mobile App Settings](../../b1-admin/settings/mobile-app.md#home-screen-sign-in-prompt). When it is hidden, you can still sign in from the **More** page or the **Me** page.

## The Bottom Tab Bar

On a phone, a tab bar is fixed to the bottom of the screen:

- **Home** -- always the first tab
- Up to three of the tabs your church configured
- **More** -- opens the More page

Built-in screens (such as Groups, Giving, or Plans) get the tab slots first; any slots left over go to your church's custom pages. Only links to outside websites and the Verse of the Day are never given a tab. If your church has configured more tabs than fit, the rest are not lost: they appear on the **More** page and in the **More from** section on Home. Church administrators set the tab order in B1 Admin under **Mobile → Navigation**.

### Folder Tabs {#folder-tabs}

Your church can group several tabs into a **folder**. A folder appears like any other tab -- in the tab bar, on the **More** page, or as a photo tile on Home -- and tapping it opens a screen with the folder's name that lists the tabs inside it. Tabs that have a photo are shown first, each as a full-width photo banner, and the tabs without a photo are listed below them. Links to outside websites in a folder open in a new browser tab. Tabs inside a folder appear only on the folder's screen, not in the tab bar or on the **More** page. A folder with nothing in it that you can see is hidden (opening one directly says "Nothing here yet").

### Custom Page Tabs {#custom-page-tabs}

A tab your church points at one of its own website pages (for example a "Food Pantry" page built in B1 Admin) opens that page inside the app, under the tab's name, with an **Open in new tab** link above it in case you'd rather read it in your browser. Links on the page to the church's giving, daily verse, check-in, directory, groups, plans, or a group's page open the matching app screen instead of the website. If the page hasn't loaded after a while, you'll see "Unable to load page" with a **Retry** button, and a page on another website that refuses to be embedded shows "This site can't be shown inside the app." with an **Open Website** button.

## On a Computer

On a wider screen, such as a computer or a large tablet, the bottom tab bar is replaced by a header across the top of the screen in your church's color. It shows your church's logo, or its name if no logo is set (click it to return to Home), **Home**, up to five of the tabs your church configured, and **More**, with the bell and your profile photo on the right. When you open a detail screen, a **Back** link appears above the page content.

## The More Page {#the-more-page}

Tapping **More** opens the More page at `/mobile/more`. It contains:

- Your name and photo, with an **Edit Profile** link — see [Editing Your Profile](./editing-your-profile.md)
- Every tab your church configured, in order, under your church's name. If your church added separators between tabs in B1 Admin, each run of tabs becomes its own section. Links to outside websites open in a new browser tab.
- An **Account** section with:
  - **Me** -- your personal page (signed in only)
  - **Appearance** -- switch between **Light Mode** and **Dark Mode**
  - **Admin Portal** -- only shown if you can edit your church's website content; it opens B1 Admin in a new tab
  - **Install App** -- opens the [install instructions](./installing-pwa.md) at `/mobile/install` (hidden once the app is installed)
- **Sign out**, or a **Sign In** button if you are signed out
- Your church's name and a link to the privacy policy

## The App Bar

On a phone, the bar across the top of every screen shows:

- Your church's logo (or its name, if your church hasn't uploaded a logo) on Home and the other main screens, or a back arrow when you have drilled into a detail screen. The screen's title appears at the top of the page itself.
- A **bell** icon for notifications and messages, with a badge for unread items -- see [Notifications and Messages](#notifications-and-messages) below
- Your **profile photo**, which opens your profile at `/mobile/profileEdit` — see [Editing Your Profile](./editing-your-profile.md)

The bell and profile photo only appear when you are signed in.

## Notifications and Messages {#notifications-and-messages}

Tapping the bell opens a panel with two sections:

- **Messages** -- your most recent private conversations, with a **New message** link to start one
- **Notifications** -- your most recent notifications, with a **New** badge on unread ones. Tap a notification to go to the group, plan, or conversation it came from. A notification about a task or workflow card assigned to you opens that task in **My tasks** (see [My Cards and My Tasks](./me-page.md#my-cards-and-my-tasks)).

Each section shows how many unread items it has (the bell's badge stops counting at 99+). Tap **See all** at the bottom to open your full inbox at `/mobile/notifications`.

## Pages With Sections

Detail pages -- a group, a plan, your Me page, the Plans and Giving screens -- are laid out as one page of sections instead of tabs. Each section shows a short preview, and a link in the section's header (such as **All members**, **All events**, or **Full service order**) opens the full list. A **Back to** link at the top of that view returns you to the page you came from.

## The Me Page

**Me** (`/mobile/me`) is your personal hub. It shows your name and photo with **Edit Profile** and **Settings** ([notification preferences](./notification-preferences.md)) buttons, then what is coming up for you -- serving assignments, event registrations, and group events -- followed by your household, your groups, your [giving](../giving/index.md) this year, the forms you've submitted, your attendance history, your [registrations](../events/my-registrations.md), and your recent notifications and messages. See [The Me Page](./me-page.md) for details.

If you are signed out, the Me page shows a **Sign In** button instead.

## Installing to Your Home Screen

The member portal is a Progressive Web App. Visit `/mobile/install` (or choose **Install App** on the More page) for step-by-step instructions for your device. Once installed, it opens full-screen from your home screen without browser chrome. See [Installing as an App (PWA)](./installing-pwa.md).

## Your Church's Public Website

Outside the member portal, your church's public website has its own header navigation with links your administrators configured -- pages like [sermons](../content/sermons.md), the [Bible](../content/bible.md), [live streaming](../content/live-streaming.md), the [blog](../content/blog.md), and the public [group list](../groups/browsing-groups.md). On a phone those links live behind the hamburger icon in the top-right of the header. Click your church's logo or name to return to the home page. If your church hasn't built a home page, its web address opens the member portal instead.

When you are signed in, the header shows your name. Click it for **Member Portal** (opens `/mobile`), **Admin Portal** (only if you can edit the website), **Edit Profile** (with **Edit Account** and **Edit Church Profile**), and **Logout**. On a phone the same links are at the top of the hamburger menu. When you are signed out, the header shows a **Login** button if your church turned it on.

Some pages are only for church members. If you open one while signed out, you'll see "This page is for church members" with a **Login** button; if you are signed in but the page isn't shared with you, you'll see "You don't have access to this page."

:::info
The tabs and tools you see vary by church. Administrators control which sections are visible to members through B1 Admin, so if you do not see a feature described here, your church may not have turned it on.
:::
