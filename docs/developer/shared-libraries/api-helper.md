---
title: "ApiHelper"
description: "Reference for the @churchapps/apihelper package used by the ChurchApps Express APIs in the Packages workspace, covering local build, testing with a Yarn portal, and changeset publishing."
---

# ApiHelper

<div class="article-intro">

The `@churchapps/apihelper` package provides server-side utilities for ChurchApps Express.js APIs. It includes the base controller class, JWT authentication, database utilities, and AWS integrations.

</div>

<div class="prereqs">
<h4>Before You Begin</h4>

- Install **Node.js** and **Git** -- see [Prerequisites](../setup/prerequisites.md)
- Familiarize yourself with the [Packages workspace](./index.md) setup and release flow
- This package depends on [`@churchapps/helpers`](./helpers.md) (as a peer dependency) and re-exports it

</div>

## What's Included

- **CustomBaseController** -- base class for API controllers, built on `inversify-express-utils`
- **Auth** -- JWT authentication via `CustomAuthProvider`, `AuthenticatedUser`, and `Principal`
- **Database utilities** -- `DB.query` / `DB.queryOne` and the `Pool` class for MySQL connection management, plus `MySqlHelper` and `DBCreator` for schema setup. Api stores its data in SQLite and does not use these. Since 2.0.0, `mysql2` is an optional peer dependency: an app that uses `Pool`, `DB`, or `DBCreator` must add `mysql2` to its own dependencies, or `Pool.initPool()` throws an error that says so
- **AWS integrations** -- `AwsHelper` for S3 file storage and SSM Parameter Store reads
- **Email** -- `EmailHelper` supporting SES and SMTP transports
- **Config loading** -- `EnvironmentBase` reads connection strings and secrets from environment variables or Parameter Store
- **Logging** -- `LoggingHelper` writes one JSON line per message to stdout. On Lambda the lines go to the function's own CloudWatch log group; before 2.0.0 they went to a separate `<appName>_<appEnv>` group
- **Misc** -- `EncryptionHelper`, `FileStorageHelper`, `BasePermissions`, `SlugHelper`

## Setup for Local Development

This package lives in the [Packages](https://github.com/ChurchApps/Packages) workspace alongside the other shared libraries:

1. Clone the workspace:

   ```bash
   git clone https://github.com/ChurchApps/Packages.git
   ```

2. Install dependencies at the workspace root:

   ```bash
   cd Packages && yarn install
   ```

3. Build (compiles TypeScript to `dist/`):

   ```bash
   yarn workspace @churchapps/apihelper build
   ```

   Or run `yarn build` at the root to build every package in dependency order.

To test changes inside a consuming API, use a temporary Yarn portal -- see [Local Development Against a Consuming App](./index.md#local-development-against-a-consuming-app).

## Publishing

Releases go through changesets: run `yarn changeset` at the workspace root with every change, then `yarn publish-all` when ready to release. See the [Shared Libraries Overview](./index.md#releasing-with-changesets) for the full flow.

:::info
The core Api and AskApi depend on this package (AskApi is still on an older 0.x version). LessonsApi no longer uses it and keeps its own small helpers in `src/shared/` and `src/http/`. When making changes, test against the core Api locally before publishing.
:::

## Related Articles

- **[Helpers](./helpers.md)** -- The base utility package that this package depends on
- **[Module Structure](../api/module-structure.md)** -- How controllers and auth middleware are used in API modules
- **[Local API Setup](../api/local-setup.md)** -- Setting up the API for local development
