---
title: "Connecting Providers and Building Playlists"
description: "Set up connected content providers in FreePlay Admin, then build, arrange, and preview playlists for scheduled TV screens."
---

# Connecting Providers and Building Playlists

<div class="article-intro">

A playlist is a loop of images and videos that you put on the calendar. In FreePlay Admin you connect your content providers once for the whole church. Then you build playlists by picking files from those providers.

</div>

## Training Video

<YouTube id="YPWR51ZOubc" title="Connecting Providers and Building Playlists in FreePlay" next="Pairing and Managing Screens in FreePlay" nextUrl="/docs/freeplay/scheduled-mode/pairing-a-screen" />

<div class="prereqs">
<h4>Before You Begin</h4>

- Sign in to FreePlay Admin at [admin.freeplay.church](https://admin.freeplay.church)
- Have the login for any provider account you want to link, such as Dropbox or OneDrive

</div>

## Connecting Providers {#connecting-providers}

The **Providers** page lists your content sources in sections:

- **Connected** - Providers you can use right now. Public providers that don't need a sign-in, such as Lessons.church and Bible Project, are always listed here as **Public · no sign-in needed**. Linked accounts show **Account linked** and when the link expires.
- **Available** - Cloud providers that need you to sign in before you can use them.
- **Local network** - LAN-only providers such as **FreeShow** (**On your church network · each TV finds it itself**), which don't require signing in through FreePlay Admin.
- **Custom** - Your church's own custom provider `.json` files.

To connect a provider:

1. Go to **Providers**.
2. Find the provider under **Available** and click **Connect**.
3. Sign in to your account with that provider:
   - **Dropbox**, **Google Drive**, **OneDrive**, and **GO! Curriculum** open a sign-in popup. The row says so, for example **Sign in with Google · opens a popup**. If nothing appears, allow popups for admin.freeplay.church. Closing the popup cancels the sign-in.
   - **SignPresenter** and **B1.Church** show a link and a code. Visit the link, enter the code (there's a copy button next to it), and approve access. The dialog says **Waiting for you to authorize...** and updates on its own when you're done.
4. When you see **Account linked successfully!**, the provider moves to **Connected**.

Connected providers have up to three actions:

- **Browse** - Look through the provider's folders in a dialog, the same view you get when adding playlist items
- **Refresh** - Renew the provider's sign-in and confirm with a status message. Only shown for linked accounts
- **Unlink** - Disconnect the account after you confirm. Playlists that use its files stay as they are, but screens can't fetch those files until you connect it again

If a provider shows **Sign-in expired · reconnect so screens can keep updating**, click **Reconnect** and sign in again. Screens keep playing what they already downloaded in the meantime.

Public providers only have **Browse**, since there's nothing to sign in to.

:::info
Provider connections in FreePlay Admin belong to the whole church, not to one person or one TV. Scheduled screens get their files through these connections, so you don't need to sign in to each provider on every TV.
:::

### Custom Providers {#custom-providers}

If your church publishes its own media library as a provider file (a `.json` file at an `https://` address), add it in the **Custom** section at the bottom of the **Providers** page. You need the **Edit Church Settings** permission to add, refresh, or remove one.

1. Click **Add custom provider**.
2. Paste the file's address in **Provider JSON URL** and click **Add provider**. FreePlay Admin loads and checks the file first and tells you if it can't. The **How to make one** link opens the [custom provider guide](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md).
3. The provider shows up in the provider lists with a **Custom** tag. Connect it like any other provider. One that needs no sign-in is ready to browse right away.

Each custom provider in the **Custom** section shows its name and address. **Refresh** picks up changes after you edit the file, and **Remove** takes it off after you confirm. Screens scheduled to one of its folders stop loading them. **Couldn't reach this URL · the last saved copy is in use** means the file couldn't be loaded the last time FreePlay Admin tried.

The list is shared with B1 Admin: a custom provider added here also appears in B1 Admin's Content Providers settings, and one added there appears here. See [Adding a Custom Provider](../../b1-admin/serving/scheduling-lessons.md#adding-a-custom-provider).

## The Playlists Page

The **Playlists** page lists each playlist in a table with its **Name**, number of **Items**, total **Duration**, **Used by** (**Default loop · Lobby** for a calendar, **2 calendar events**, or **Not on a calendar**), and when it was last **Updated**. Use **Search playlists** to filter the list. Each row has these actions:

- **Present** - Play the playlist full screen in your browser. Only shown when the playlist has items
- **Edit** - Open the playlist editor. Clicking the name does the same
- **Duplicate** - Make a copy named "(copy)" and open it

## Creating a Playlist

1. Go to **Playlists** and click **Add playlist**.
2. Enter a **Name**, for example "Welcome loop".
3. Click **Add playlist**. The playlist editor opens.

## Adding Items

The playlist editor shows your playlist's **Items** on the left and **Add from provider** on the right.

1. On the right, choose a provider tab. Only connected providers are listed. To add another source, click **Connect another**, which opens the **Providers** page.
2. Click folders to drill in. Use the breadcrumb trail to go back up. A folder with nothing in it says **Nothing in this folder.**
3. Click a file to add it to the end of the playlist. Each file card says **Image**, **Video**, or **Audio**, with the length when the provider reports one. Files already in the playlist are marked with a check.
4. To add everything in the current folder at once, click **Add all**. The button shows how many files aren't in the playlist yet, for example **Add all (6)**.
5. Click **Save** at the top of the editor. The summary there reads **Items · 8 · 2:30**.

:::warning
Changes aren't saved until you click **Save**. While you have unsaved changes, the summary reads **Unsaved changes**. Click **Discard changes** to put the playlist back the way it was last saved.
:::

## Arranging Items

In the **Items** list on the left:

- **Reorder** - Drag an item by its handle on the left
- **Image timing** - Images show for 10 seconds by default. Change the number of seconds next to an image (1 second is the minimum)
- **Videos** - Videos show **Plays to end** (or **Loops** for looping background videos) with the length after it when the provider reports one
- **Remove** - Take an item out of the playlist

Each item shows its thumbnail, title, and where it came from, for example **Dropbox · Lobby / welcome.jpg**. The summary at the top shows the number of items and the playlist's total length, counting each video's reported length where there is one.

## Renaming, Duplicating, and Deleting

The panel on the left side of the editor shows a stack of the first three thumbnails, the item count and total length, and where the playlist is used: a **Default loop · Lobby** pill for each calendar that loops it, and **Used by 2 calendar events** or **Not on a calendar yet**, plus when it was last saved. It also has these actions:

- **Present** - Play the playlist in your browser. Turned off while the playlist is empty
- **Rename** - Change the playlist's name. The new name is saved right away
- **Duplicate** - Make a copy to edit separately
- **Delete** - Remove the playlist after you confirm. If it is a calendar's default loop, the confirmation dialog warns you that those screens will go dark between events; calendar events that play it show the default loop instead

## Presenting a Playlist in Your Browser

Click **Present** to play the playlist full screen in your browser. This is handy for previewing a playlist, or for running it from a laptop that's connected to a projector. The playlist loops. Move the mouse to show the controls bar, which reads for example **Welcome loop · 2 of 8 — Welcome.jpg** with **Next:**, a progress bar, and clickable buttons for Previous, Play/Pause, Next, Fullscreen, and Exit, and hides again after a few seconds. You can also use these keys:

| Key | Action |
|---|---|
| **Space** | Pause or resume |
| **←** / **→** | Previous or next item |
| **F** | Toggle fullscreen |
| **Esc** | Exit |

## Related Articles

- **[Scheduling the Calendar](./scheduling-the-calendar.md)** - Put your playlist on a calendar
- **[Managing Screens](./managing-screens.md)** - Check that your screens have downloaded your playlists
- **[Content Providers](../content-providers/index.md)** - Providers you can connect on the TV itself
