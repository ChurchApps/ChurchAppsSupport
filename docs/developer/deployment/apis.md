---
title: "API Deployment"
description: "Deploy the ChurchApps API to AWS Lambda with CloudFormation, covering the demo and prod workflows, change-set previews, rollbacks, database migrations, and SSM configuration."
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

1. Builds the code (`yarn build`) and the Lambda layer of runtime dependencies (`yarn build-layer`).
2. Runs `node deploy/deploy.mjs deploy --stage <demo|Prod>`. This updates the CloudFormation stack `api-<Stage>` from `deploy/template.json` through a change set. The Serverless Framework and `serverless.yml` are no longer used.
3. Invokes the `migrate` function (see below), then checks that every function is running the new build.

The change set is printed and checked before it runs. Anything other than Lambda code and configuration updates (and the usual Lambda version, layer version, and API Gateway deployment rotation) stops the job before anything changes. After the update, the script compares each function's live configuration with the template.

- **Preview** - Run the workflow manually with `plan` checked, from any branch. It creates, prints, and deletes the change set and shows how the live functions differ from the build. Nothing changes.
- **Roll back** - Every deploy logs `recorded release <id>`, and the last 10 releases per stage are kept. For production, run **Rollback Prod** (`releases_back`, default 1, or an exact `release_id`; check `plan` to preview). For demo, run **Deploy Demo** with `rollback_release` set. A rollback redeploys that release's template, code, and layer.
- **Package without AWS** - `yarn deploy-package` builds and writes the zips, the template, and `.deploy/resolved-template.json` (every stage value filled in, SSM values shown as `<ssm:/path>`) without touching AWS.

## Changing Infrastructure

To add a function, a timer, a REST route, or an SSM setting, edit `deploy/template.json` directly, copying an existing block. The Api's `README.md` lists the resources each kind of change needs.

Because the change-set gate stops anything new, test the change by running the stage's workflow with `plan` checked from your branch. The plan lists the new resources. After merging, deploy with `allow_changes` set to exactly those entries, comma-separated, as `[Add|Modify|Remove:]<ResourceType>:<LogicalId>` (for example `Add:AWS::Lambda::Function:FooLambdaFunction,Add:AWS::Logs::LogGroup:FooLogGroup`). Only the listed changes pass, and an entry that matches nothing fails the run. Demo deploys on merge, so the first demo deploy of such a change stops at the gate without changing anything: rerun **Deploy Demo** manually from `main` with `allow_changes`, then **Deploy Prod** the same way.

## Database Migrations

**Deploy Prod** applies pending database migrations as part of the deploy. The production databases only accept connections from inside the VPC, so right after the stack update the workflow invokes the `migrate` Lambda (`api-Prod-migrate`), which runs every module's pending migrations and returns `{ ok, environment, modules }`. If any module fails or is refused (for example a database with no migration history), the job fails so the schema is never left behind the code. **Rollback Prod** reverts the Lambda code only; migrations stay applied, so keep them additive. See [Server Admin -- Database Migrations](../server-admin.md#database-migrations) for checking status or running migrations by hand.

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
| `migrate` | Applies pending database migrations; invoked by the deploy workflows |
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
