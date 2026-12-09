---
title: "Content Providers"
description: "Browse and download lesson materials, videos, and images from Lessons.church, Dropbox, OneDrive, and other providers in the FreePlay TV app."
---

# Content Providers

<div class="article-intro">

Content providers are external services that supply lesson materials, videos, and images for playback on your TV. FreePlay supports multiple providers, letting you browse and download content from different sources all in one app.

</div>

## Available Providers

FreePlay currently includes the following providers:

- **SignPresenter** - Presentation and signage content for churches. Connects with a QR code and a short code
- **[Lessons.church](../../lessons-church/index.md)** - Free, open-source children's ministry curriculum. No sign-in needed
- **B1.Church** - The current service plan from your own B1 Admin setup. Connects with a QR code and a short code, and can supply **Today's Plan** -- see [Playing Today's Plan](../plan-mode/playing-todays-plan.md)
- **Bible Project** - Videos and resources exploring the Bible. No sign-in needed
- **Dropbox** - Browse and play images and videos from your own Dropbox. Sign in from your phone
- **Jesus Film Project** - Films and video clips from the Jesus Film Project. No sign-in needed
- **GO! Curriculum** - Curriculum from gocurriculum.com, organized by age group (**Elementary** and **Preschool**), then collection and lesson. You only see the age groups and videos your Go membership includes. Sign in from your phone
- **OneDrive** - Browse and play images, videos, and audio from your own Microsoft OneDrive. Sign in with your Microsoft account from your phone

The cards appear in this order on the **Content Providers** screen. See [Connecting to Providers](./connecting-providers.md) for each sign-in method.

You can also add your own provider from a `.json` config file with the **Add Provider** card at the end of the list. See [Adding a Custom Provider](./connecting-providers.md#adding-a-custom-provider).

:::note
Google Drive and FreeShow are no longer shown in the FreePlay TV app. To use Google Drive content on your TVs, connect it in [FreePlay Admin](../scheduled-mode/building-playlists.md#connecting-providers), add the files to a playlist, and schedule that playlist.
:::

:::info
Some providers are still being added. If a provider card shows "Coming Soon," it is not yet available for connection.
:::

## How Providers Work

Each provider has its own content library organized into folders and files. Once you connect to a provider, its content appears in a folder browser where you can drill into categories, select items, and download them for playback.

Connected providers appear in the sidebar on the left side of the screen, under the **Browse** heading. You can switch between providers by selecting them in the sidebar, making it easy to jump between content sources during setup.

You can also pick a folder from any connected provider to loop as [announcements](./announcements.md) on your TV.

:::tip
Providers you connect on the TV are only for that TV. If you use [Scheduled Mode](../scheduled-mode/index.md), connect providers once in FreePlay Admin instead, and every scheduled screen can play content from them.
:::

## In This Section

- **[Connecting to Providers](./connecting-providers.md)** - How to authenticate and connect
- **[Browsing and Downloading Content](./browsing-content.md)** - Navigate folders, download files, and play content
- **[Playing Content](./playing-content.md)** - TV remote controls, skipping, and jumping to any slide
- **[Announcements](./announcements.md)** - Loop a folder of slides from a provider
