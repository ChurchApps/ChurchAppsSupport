---
title: "API Deployment"
description: "Deploy the ChurchApps API to AWS Lambda with CloudFormation, covering the demo and prod workflows, change-set previews, rollbacks, database schema upgrades, and SSM configuration."
---

# API Deployment

<div class="article-intro">

ChurchApps APIs are deployed as AWS Lambda functions by a CloudFormation template and deploy script in the Api repo (`deploy/template.json` and `deploy/deploy.mjs`). This page covers the deploy workflows, previews and rollbacks, infrastructure changes, and configuration for the demo and production environments.

</div>

<div class="prereqs">
<h4>Before You Begin</h4>

- Set up the API locally -- see [Local API Setup](../api/local-setup.md)
- Have permission to run the **Deploy Demo**, **Deploy Prod**, and **Rollback Prod** workflows in the Api repository. Deploy credentials live in the repository's GitHub Actions secrets

</div>

## How a Deploy Runs

The Api is deployed by GitHub Actions only: **Deploy Demo** runs on every push to `main`, and **Deploy Prod** is started manually (workflow dispatch). There is no staging environment, and there is no longer a `deploy-demo` or `deploy-prod` script to run from your machine.

Each workflow:

1. Checks whether the release changes the database schema or storage code, and updates the SQLite workers first if it does (see [Database Schema Upgrades](#database-migrations)).
2. Builds the code (`yarn build`) and the Lambda layer of runtime dependencies (`yarn build-layer`).
3. Runs `node deploy/deploy.mjs deploy --stage <demo|Prod>`. This updates the CloudFormation stack `api-<Stage>` from `deploy/template.json` through a change set. The Serverless Framework and `serverless.yml` are no longer used.
4. Checks that every function is running and that the API reports healthy.

The change set is printed and checked before it runs. Anything other than Lambda code and configuration updates (and the usual Lambda version, layer version, and API Gateway deployment rotation) stops the job before anything changes. After the update, the script compares each function's live configuration with the template.

- **Preview** - Run the workflow manually with `plan` checked, from any branch. It creates, prints, and deletes the change set and shows how the live functions differ from the build. Nothing changes.
- **Roll back** - Every deploy logs `recorded release <id>`, and the last 10 releases per stage are kept. For production, run **Rollback Prod** (`releases_back`, default 1, or an exact `release_id`; check `plan` to preview). For demo, run **Deploy Demo** with `rollback_release` set. A rollback redeploys that release's template, code, and layer.
- **Package without AWS** - `yarn deploy-package` builds and writes the zips, the template, and `.deploy/resolved-template.json` (every stage value filled in, SSM values shown as `<ssm:/path>`) without touching AWS.

## Changing Infrastructure

To add a function, a timer, a REST route, or an SSM setting, edit `deploy/template.json` directly, copying an existing block. The Api's `README.md` lists the resources each kind of change needs.

Because the change-set gate stops anything new, test the change by running the stage's workflow with `plan` checked from your branch. The plan lists the new resources. After merging, deploy with `allow_changes` set to exactly those entries, comma-separated, as `[Add|Modify|Remove:]<ResourceType>:<LogicalId>` (for example `Add:AWS::Lambda::Function:FooLambdaFunction,Add:AWS::Logs::LogGroup:FooLogGroup`). Only the listed changes pass, and an entry that matches nothing fails the run. Demo deploys on merge, so the first demo deploy of such a change stops at the gate without changing anything: rerun **Deploy Demo** manually from `main` with `allow_changes`, then **Deploy Prod** the same way.

## Database Schema Upgrades {#database-migrations}

Production and demo store their data in SQLite files on private worker servers (see [Database](../api/database.md)). The workers upgrade the files themselves, so a deploy has no separate migration step to run:

- The deploy workflow compares the storage code with the last verified release. If it changed, the workflow updates and checks the workers before it deploys the API. Other releases leave the workers alone.
- **Deploy Prod** only ships a storage change after the same commit has been deployed to demo successfully.
- A church's file gets any required upgrade before the API serves that church.

**Rollback Prod** reverts the Lambda code only. Upgraded files stay upgraded, so make schema changes that the previous API version can still work with. Running a workflow with `plan` checked never touches storage.

For hosted operations such as backups, checks, and recovery, see [Hosted SQLite operations](https://github.com/ChurchApps/Api/blob/main/deploy/sqlite/README.md) in the Api repository.

## What Gets Created

Each API deployment creates or updates the following AWS Lambda functions:

| Function | Purpose |
|----------|---------|
| `web` | HTTP request handler via API Gateway |
| `mcpAuthorizer` | Token pre-check for `/mcp` requests |
| `socket` | WebSocket connection handler |
| `timer15Min` | Individual email notifications, every 30 minutes (the name is historical) |
| `timerMidnight` | Daily digest emails |
| `timerScheduledTasks` | Daily scheduled tasks |
| `timerWebhooks` | Webhook deliveries and scheduled pushes, every minute |
| `migrate` | Confirms that the SQLite directory is configured. It no longer changes the schema |
| `sesFeedback` | SES bounce and complaint notifications from SNS |

## Environment Configuration

In deployed environments, configuration comes from **AWS SSM Parameter Store** rather than `.env` files. The deploy script reads the SSM values listed under `Metadata.SsmParameters` in `deploy/template.json` (paths like `/demo/...` and `/prod/...`) and passes them to the functions as environment variables through NoEcho stack parameters, so they are never printed. Because the values are read at deploy time, redeploy (or roll back, which reads them fresh) after you change one.

:::warning
Never commit production credentials to the repository. All sensitive configuration should be stored in AWS SSM Parameter Store and accessed at runtime.
:::

:::tip
Every merge to `main` deploys to the demo environment first. Check your change there (for example on [demo.b1.church](https://demo.b1.church)) before running Deploy Prod.
:::

## Related Articles

- **[Local API Setup](../api/local-setup.md)** -- Setting up the API for development
- **[Module Structure](../api/module-structure.md)** -- Understanding the Lambda function architecture
- **[Web App Deployment](./web-apps.md)** -- Deploying the frontend applications
