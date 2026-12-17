---
title: "Prerequisites"
description: "Set up Node.js, npm, Git, and platform toolchains before working on ChurchApps projects like B1 Admin, Lessons.church, FreePlay, or the API locally."
---

# Prerequisites

<div class="article-intro">

The tools you need depend on which projects you plan to work on. This page lists all required software organized by development area, from the universal requirements to platform-specific toolchains.

</div>

<div class="prereqs">
<h4>Before You Begin</h4>

- Review the [Project Overview](./project-overview.md) to determine which projects you want to work on
- Have administrator access on your development machine for installing software

</div>

## All Projects

These are required regardless of which project you work on:

| Tool | Version | Notes |
|------|---------|-------|
| **Node.js** | 24+ | Every project's `package.json` requires Node.js 24 or later (`engines`), and CI builds on Node 24. B1App and LessonsApp include an `.nvmrc` |
| **npm** | Comes with Node.js | Used by projects that don't pin a Yarn version |
| **Yarn** | Pinned by each project | The APIs, web apps, mobile apps, and Packages use Yarn. Run `corepack enable` once, and each project picks up the version in its `package.json` |
| **Git** | Latest | Each project is a separate repository |

:::tip
Use a Node version manager like [nvm](https://github.com/nvm-sh/nvm) (macOS/Linux) or [nvm-windows](https://github.com/coreybutler/nvm-windows) (Windows) to switch between Node versions easily.
:::

## Backend API Development

The tools above are all you need to run the API locally (rather than pointing to the demo APIs). The API stores its data in SQLite, which is built into Node.js 24, and creates the database files the first time it starts. See the [API local setup](../api/local-setup.md) guide.

## Mobile App Development

For B1Checkin, LessonsScreen, or other React Native / Expo apps:

| Tool | Version | Notes |
|------|---------|-------|
| **Expo CLI** | Latest | Install globally: `npm install -g expo-cli` |
| **Android Studio** | Latest | Required for Android development (includes Android SDK) |
| **Xcode** | Latest | Required for iOS development (macOS only) |

:::info
You can use the Expo Go app on a physical device for quick testing without Android Studio or Xcode. However, building production binaries requires the native toolchains.
:::

## FreeShow (Desktop App) Development

FreeShow has additional native build dependencies because it compiles native Node modules (like `canvas`):

### All Platforms

| Tool | Version | Notes |
|------|---------|-------|
| **Python** | 3.12 | Required by `node-gyp` for native module compilation |
| **setuptools** | Latest | Install via `pip install setuptools` |

### Windows

| Tool | Notes |
|------|-------|
| **Visual Studio** | Community edition is sufficient |
| **"Desktop development with C++" workload** | Select during Visual Studio installation |
| **Windows 10 SDK** | Included in the C++ workload; ensure it is checked |

You can install the Visual Studio build tools via the command line:

```bash
npm install --global windows-build-tools
```

Or install Visual Studio Community and select the "Desktop development with C++" workload during installation.

### Linux

```bash
sudo apt-get install libfontconfig1-dev
```

### macOS

Xcode Command Line Tools are typically sufficient:

```bash
xcode-select --install
```

## Verify Your Installation

Run these commands to confirm everything is installed:

```bash
node --version    # Should print v24.x.x or higher
npm --version     # Should print 10.x.x or higher
git --version     # Should print git version 2.x.x
```

## Next Steps

- **[Project Overview](./project-overview.md)** -- See all projects and what they do
- **[Environment Variables](./environment-variables.md)** -- Configure your `.env` files
