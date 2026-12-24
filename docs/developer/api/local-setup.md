---
title: "Local API Setup"
description: "Set up the ChurchApps API locally: clone the repo, install dependencies, start the hot-reload dev server with built-in SQLite storage, and load sample data."
---

# Local API Setup

<div class="article-intro">

This guide walks you through setting up the ChurchApps API for local development. You will clone the repository, install its dependencies, and start the dev server with hot reload. The API creates its own SQLite database, so there is no database server to install.

</div>

<div class="prereqs">
<h4>Before You Begin</h4>

- Install **Node.js 24+** and **Git** -- see [Prerequisites](../setup/prerequisites.md)
- Review the [Environment Variables](../setup/environment-variables.md) reference for API configuration

</div>

## Step-by-Step Setup

### 1. Clone the repository

```bash
git clone https://github.com/ChurchApps/Api.git
```

### 2. Install dependencies

The project uses Yarn (a guard blocks `npm install`):

```bash
cd Api
corepack enable
yarn install
```

### 3. Start the dev server

```bash
yarn dev
```

The API starts with hot reload at [http://localhost:8084](http://localhost:8084). On the first run it creates empty SQLite files and its own keys under `.storage/development`. No `.env` file or AWS credentials are needed.

### 4. Load sample data (optional)

Stop the dev server, then run:

```bash
yarn reset-demo
yarn dev
```

This creates three sample churches. Sign in as `demo@b1.church` with the password `password`. Your previous local data is kept in a timestamped folder next to the new one.

:::warning
These accounts are for local use only. Never expose the development server to the internet.
:::

### 5. Add optional settings

`yarn dev` does not read a `.env` file. To try a feature that needs a key (for example `YOUTUBE_API_KEY`), export the variable in your shell before you start the server. `.env.sample` lists the available settings. Database settings left over from an older setup, such as `MEMBERSHIP_CONNECTION_STRING`, `DATABASE_URL`, or anything starting with `MYSQL_`, stop the API from starting, so remove them from your shell.

## Key Commands

| Command | Description |
|---------|-------------|
| `yarn dev` | Start dev server with hot reload (tsx watch) |
| `yarn initdb` | Create or upgrade the local database files without starting the server |
| `yarn populateDemo` | Add sample data to an empty development directory |
| `yarn reset-demo` | Set the current data aside and start over with sample data |
| `yarn build` | Clean, compile TypeScript, and copy assets |
| `yarn test` | Run tests with the built-in Node test runner (`node:test`) |
| `yarn test:sqlite` | Check the API routes against a temporary server and sample data |
| `yarn test:watch` | Run tests in watch mode |
| `yarn test:coverage` | Run tests with coverage |
| `yarn lint` | Run ESLint with auto-fix (ESLint is the sole formatter) |

Stop the dev server before running a command that opens the same data. Only one process can use it at a time.

## Getting a Token for Command-Line Tools {#cli-token}

To call the hosted API from a script or terminal, the Api repo has a standalone helper that signs you in through the browser and prints an access token. It needs Node 20 or later and no packages.

```bash
JWT="$(node tools/churchapps-jwt.mjs groups:read)" || exit 1
printf 'Authorization: Bearer %s\n' "$JWT" | curl -fsS -H @- https://api.churchapps.org/membership/groups/my
unset JWT
```

Name the [scopes](./api-keys.md#scopes) your tool needs, or pass `--full-access` for everything you can do in that church. Add `--no-browser` to print the sign-in link instead of opening it. The token is a secret, so don't write it to a log or a file. For something that runs unattended, use an [API key](./api-keys.md) instead.

## Deployment

The staging environment has been retired. The Api deploys to the demo environment on every push to `main` and to production through the manual **Deploy Prod** workflow. Both update the database workers first when a release changes the schema. See [API Deployment](../deployment/apis.md) for details.

## Local Library Development

If you need to develop a shared library (`@churchapps/helpers` or `@churchapps/apihelper`) alongside the API, build it in the [Packages](https://github.com/ChurchApps/Packages) workspace and add a temporary Yarn portal in the API:

```bash
# In the Packages workspace
yarn build

# In the API directory
yarn link ../Packages/helpers
# ... test ...
yarn unlink ../Packages/helpers && yarn install
```

This lets you test library changes against the API without publishing to npm. See [Shared Libraries](../shared-libraries/index.md#local-development-against-a-consuming-app) for details -- and never commit the portal resolution the link writes into `package.json`.

## Related Articles

- **[Database](./database.md)** -- The shared directory, church files, and schema changes
- **[Module Structure](./module-structure.md)** -- How controllers, repositories, and models are organized
- **[Shared Libraries](../shared-libraries/index.md)** -- Working with `@churchapps/helpers` and `@churchapps/apihelper`
