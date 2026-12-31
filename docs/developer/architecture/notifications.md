---
title: "Notifications & Reminders Architecture"
description: "How the B1 Admin API routes notifications, scheduled reminders, church email limits, and text opt-outs through one delivery funnel and preference gate."
---

# Notifications & Reminders Architecture

<div class="article-intro">

Every message a church member sees outside the page they're looking at — a badge count, a push notification, a digest email — passes through one of two doors in the MessagingApi. This page documents the funnel, the reminder engine that feeds it on a schedule, and the preference model that decides what actually reaches a person.

</div>

## Overview — two doors

```
scheduled anything ──▶ ReminderEngine (definitions → occurrences → scan) ─┐
scheduled staff push ─▶ scheduledNotifications (1-minute timer) ───────────┤
chat / requests / workflow / bulk sends ──────────────────────────────────┼─▶ createNotifications()
                                                                          │    in_app gate → socket → push → email
     (reminder channels include sms) ──▶ ReminderEngine.sendSms() ──▶ sms gate → sendPersonText() via church provider
provider STOP reply ──▶ POST /messaging/texting/inbound/:churchId/:token ──▶ SmsOptOutHelper.optOut()
account/legal mail ──▶ TransactionalEmailHelper.sendTransactional()  [allowlisted, lint-enforced]
```

1. **Anything that tells a person something** goes through `NotificationHelper.createNotifications()` in the messaging module. It persists a `notifications` row and escalates socket → push → email, evaluating `PreferenceGateHelper` per channel — including `in_app` at level 0.
2. **Anything scheduled** is a `reminderDefinition` (entity-level or scope-level) expanded into `reminderOccurrences` and dispatched by `ReminderEngine.scan()` on a recurring timer. One expander, one dispatcher, one send ledger (`reminderSentLog`). The one exception is a staff push scheduled from B1Admin's **Mobile > Push Notifications** page or a group's **Notify** dialog: it is a `scheduledNotifications` row (audience `church` or `group`), sent by `ScheduledNotificationHelper.dispatchDue()` on the 1-minute timer. A row more than 30 minutes past its `sendAt` on its first attempt is marked failed with `missed send window` instead of sent late, and a failing send is retried up to 3 times. Recipients are resolved at send time by `PushAudienceHelper`, the same helper the immediate group send uses, and delivered through `createNotifications()` as `churchPushNotification` (preference category `announcements`) or `groupPushNotification`.
3. **Direct email** exists only behind `TransactionalEmailHelper.sendTransactional()`. An ESLint rule enforces this at compile time — see below.

:::tip The email door is lint-enforced, not just convention
`Api/tools/eslint-rules/email-door.cjs` defines `no-direct-email-helper`: any call to `EmailHelper.sendTemplatedEmail()` or `EmailHelper.sendEmail()` outside `NotificationHelper.ts` or `TransactionalEmailHelper.ts` fails lint. If you need to send an email, route it through the funnel (`createNotifications` with `emailImmediate`) or through `TransactionalEmailHelper.sendTransactional()` — there is no third way that passes CI.
:::

## The notification funnel

`NotificationHelper.createNotifications()` is the single entry point for anything that isn't scheduled or transactional:

```typescript
createNotifications(
  peopleIds: string[],
  churchId: string,
  contentType: string,
  contentId: string,
  message: string,
  link?: string,
  triggeredByPersonId?: string,
  options?: {
    deliveryStartLevel?: number;      // 0 socket (default), 1 push, 2 email-only
    category?: string;                // preference axis; derived from contentType if omitted
    emailByPerson?: Record<string, { subject: string; html: string }>;
    emailImmediate?: boolean;         // send email now instead of waiting for the digest
  }
)
```

For each recipient it saves a row in `notifications` and calls `attemptDeliveryWithEscalation`, which walks the channel ladder below. A still-unread row for the same `(contentType, contentId)` suppresses re-creation. For tasks and workflow cards, an assignment alert and a "New message" note alert are matched separately, so an unread assignment doesn't hide a later note. The dedup guard is skipped for `emailImmediate` sends (reminder offsets, staff "email all", workflow steps own their own dedup) and for direct messages, which always ping the socket.

`shared/helpers/NotificationService.ts` mirrors the same signature (`NotificationServiceOptions`) for callers outside the messaging module and is registered with the messaging module at boot.

**Task and card notes.** A new note on a `task` or `workflowCard` conversation goes to everyone subscribed to the thread plus the current assignee, or every member of the assigned group (`NotificationHelper.loadTaskNoteRecipients`). Anyone who turned the thread off, and the person who wrote the note, are left out. The task's creator is not added automatically, because some tasks (such as join requests) are created in a member's name and staff notes must not reach that member.

**Card assignments.** When a workflow card gets a new assignee who is a person, `WorkflowHelper` passes `emailImmediate` with a rendered "Card assigned" email, so it doesn't wait for the digest. The person's `tasks` preferences still apply. If the email can't be built, the plain notification goes out instead.

**Approval-group requests.** A new Open `directoryUpdate` task saved through `POST /doing/tasks?type=directoryUpdate` calls `DirectoryUpdateHelper.notifyReviewers`, which notifies every member of the church's `directoryApprovalGroupId` group except the task's creator, with `emailImmediate` and the fixed text "A profile change request is waiting for your review." (never the member-supplied task title, which would become the email subject) linking to `/serving/tasks/:id` in B1Admin. One notification goes out per save, and none when the submitting member already has an Open `directoryUpdate` task about themselves. Photo tasks created from an SSO login (`sso.photoSubmitted`) don't notify. Account deletion requests notify the same group through `AccountDeletionHelper.notifyReviewers`.

**Copies to parents.** A caller that passes `includeParents` sends a child's Head and Spouse their own copy, starting "For Emma: ". Volunteer requests, emailed schedules, and `serving_schedule` reminders (not leader gap alerts) use it. `NotificationHelper.parentCopies` builds the copies, and a child who shares a parent's email gets only the in-app one. Each parent's own preferences apply. Reminder texts, **Text Volunteers**, and confirmation workflow requests add parents in their own code, and a shared phone number gets one text. Who counts as a parent and child is decided by `HouseholdRole` (see [Acting for a child](../api/endpoints/doing.md#acting-for-a-child)).

## Channel escalation chain

Delivery starts at a level (0 by default, or higher for reminders/explicit sends) and only proceeds to the next channel if the previous one didn't succeed. Each level is gated by `PreferenceGateHelper` before anything is attempted.

| Level | Channel | Behavior |
|-------|---------|----------|
| 0 | **in_app / socket** | The `in_app` gate is checked first. If suppressed (muted), the row is persisted with `isNew=false` and delivery stops entirely — no socket ping, no badge, no further escalation. Otherwise the server looks up open socket connections for the person's `alerts` room and pushes a `notification` (or `privateMessage`) frame. For ordinary notifications, a successful socket delivery stops the chain here — the 30-minute timer re-checks unread items and escalates them later. Direct messages never stop at socket: an installed PWA can hold the alerts socket open in the background, which would otherwise suppress the OS-level push. |
| 1 | **push** | Gated on `allowPush` / category opt-out / quiet hours. Sends to both Expo push tokens and Web Push subscriptions found on the person's `devices` rows, deduplicating by endpoint and pruning stale tokens along the way. |
| 2 | **email** | Gated on `emailFrequency` and category opt-out. Immediate sends (`emailImmediate`) render right away and write a `deliveryLogs` row; otherwise the notification is left pending for the batch digest, described below. |
| — | **sms** | Not a level in the escalation ladder. The only gated SMS producer is the reminder engine: when a definition's `channels` include `sms`, `ReminderEngine.sendSms()` texts each recipient **in addition to** the push/email notification (see [Text reminders](#text-reminders)). Bulk texting (`TextingController` / `@churchapps/texting`), the serving overview **Text Volunteers** send (`MatrixTextHelper` → `MessagingModuleGateway.sendPersonText`), and the workflow **Send Text** step action (`StepActionHelper.sendText` → `sendPersonText`) all text directly through the church's provider, so notification preferences and quiet hours do not apply to them — only the person's `smsOptedOut` flag is honored. |

Unread notifications left at socket or push are escalated by the 30-minute timer (`NotificationHelper.escalateDelivery`). Batch email is sent by `NotificationHelper.sendEmailNotifications(frequency)`, driven by each person's `emailFrequency` preference: `individual` runs on the 30-minute timer, `daily` runs at the nightly timer. (`weekly` is a valid preference value but has no dedicated batch run yet.)

## Reminder Engine

Scheduled reminders — event reminders, task due dates, serving/plan assignment reminders — all go through one generalized engine rather than bespoke per-feature cron logic.

```
reminderDefinitions ──expand──▶ reminderOccurrences ──scan (30 min)──▶ createNotifications()
     │                                  │                                    │
     ▼                                  ▼                                    ▼
 entity- or scope-level          one row per (definition,              deliveryStartLevel: 1
 offsets/channels/message        entity, occurrence, offset)           + reminderSentLog ledger
```

**Definitions** (`reminderDefinitions`) are either entity-level (`entityId` set — a specific event, task, or plan) or scope-level (`entityId` null, `scopeId` set — e.g. every plan under a serving plan type). A definition carries a CSV of minute offsets (`offsets`, e.g. `"1440,60"` for one day and one hour before), a local send time (`sendLocalTime`), a CSV of channels (`channels` — including `email` triggers an immediate rich email at send time), a `recipientMode`, and an optional custom `message`.

**Expansion** materializes fire rows for the horizon ahead (a rolling multi-day window). It runs on the nightly timer, and synchronously whenever a definition is saved so a reminder for a last-minute event still fires. Scope definitions fan out via the adapter's `loadScopeEntities`, producing one occurrence set per concrete entity; entity-level occurrences use the key `definitionId:occurrenceISO:offset`, while scoped occurrences namespace by entity id so they never collide. Upserting an occurrence **resurrects** a previously-cancelled row — cancel-then-re-expand is the standard way to re-sync a reminder after the underlying entity changes; rows already `sent`, `failed`, or `processing` are left untouched.

**Dispatch** (`ReminderEngine.scan()`) runs on the 30-minute timer. It claims due occurrences (a lease prevents double-processing), loads recipients through the entity's adapter, filters out anyone already recorded in `reminderSentLog` for that occurrence, and calls `createNotifications` with `deliveryStartLevel: 1` (skip straight to push) plus `emailImmediate`/`emailByPerson` when the definition's channels include email.

### Text reminders {#text-reminders}

When a definition's `channels` include `sms`, `scan()` calls `ReminderEngine.sendSms()` after the push/email notifications are created, for the same fresh recipients. Texting is opt-in per member:

- Each recipient runs through `PreferenceGateHelper.evaluate(..., "sms", ...)`, so `allowSms` must be on (it defaults off and is set from B1App's **Text messages** switch) and the category's `sms` channel must not be overridden off. `event_reminders`, `serving_schedule`, and `tasks` list `sms` in both `defaultChannels` and `allowedChannels`.
- People with no `mobilePhone` or with `smsOptedOut` set are suppressed. If the church has no texting provider the rest of the batch is suppressed with reason `no_provider`.
- The body is built by `ReminderEngine.smsBody()`: `"<Church name>: <message> Reply STOP to opt out."`, trimmed to one 160-character segment.
- Each recipient gets its own `reminderSentLog` row with `channel: "sms"` and status `sent` / `suppressed` / `failed`, keyed separately from the push/email row, so a failed text never re-sends the push or email.

Editors only offer **Text** when `GET /messaging/texting/status` returns `{ enabled: true }` (the church's first texting provider is enabled).

**STOP opt-out.** `POST /messaging/texting/inbound/:churchId/:token` is an anonymous webhook the church pastes into its provider (B1Admin shows the URL from `GET /messaging/texting/inboundUrl` in texting settings). The token is an HMAC of the church id (`SmsOptOutHelper.token`). `SmsOptOutHelper.parse` accepts Twilio-style form fields and Clearstream/TextInChurch-style JSON; if the reply is exactly a carrier stop word (`STOP`, `STOPALL`, `UNSUBSCRIBE`, `CANCEL`, `END`, `QUIT`, `OPTOUT`, `REVOKE`), every non-removed person in the church whose mobile number matches gets `people.smsOptedOut = true` and `allowSms = false`. (`people.optedOut` is a different flag: it hides a person from the member directory.) Other replies are acknowledged and ignored.

**WhatsApp.** The `whatsapp` provider calls Meta's Cloud API with the church's own credentials: `apiKey` is the access token, `apiSecret` the WhatsApp Business Account ID, and `fromNumber` the phone number ID. Every message goes out as an approved template. `WhatsAppProvider` first looks for a template whose wording matches the finished text, and otherwise puts the text in the blank of a general template: `b1_church_notice` when the caller passes `purpose: "notice"` (reminders, serving requests, check-in), or `b1_church_announcement`. The same inbound URL receives Meta's webhook. `WhatsAppHelper` reads STOP and START replies from it, and marks accepted messages as failed when Meta reports that they could not be delivered. To find the row, `deliveryLogs.errorMessage` holds Meta's message id (`wamid.…`) while a message counts as sent.

An internal event bus reacts to entity mutations without waiting for the nightly expansion: content events (via the webhook dispatcher) and plan/task update events trigger immediate re-expansion or cancellation for the affected entity, and a plan update also re-expands any scope definitions tied to its plan type.

### Adapters

The engine is entity-agnostic; each supported entity type plugs in through an adapter (`helpers/adapters/`):

| Entity type | Adapter | Notes |
|-------------|---------|-------|
| `event` | `EventReminderAdapter` | Recipients scoped to registrants or group members depending on the event and `recipientMode`. |
| `plan` | `PlanReminderAdapter` | Recipients are Accepted + Unconfirmed assignments on published (non-draft) plans. Unconfirmed assignments issued through a serving confirmation workflow are excluded until they are accepted (see below). `buildEmails` calls into `DoingModuleGateway.buildPlanReminderEmails`, which renders positions, notes, and a custom message via `doing/helpers/PlanReminderEmailHelper`, including Accept/Decline buttons signed by `ReminderTokenHelper` that post to a public assignment-response endpoint. |
| `task` | `TaskReminderAdapter` | Recipients are the task's assignee(s). |

### Endpoints

| Method | Path | Purpose |
|--------|------|---------|
| `GET` / `POST` | `/messaging/reminders/:entityType/:entityId` | Load or save the reminder definition for one entity. |
| `GET` / `POST` | `/messaging/reminders/scope/:entityType/:scopeId` | Load or save a scope-level (inherited) reminder definition. |
| `DELETE` | `/messaging/reminders/:defId` | Delete a definition and cancel its pending occurrences. |
| `GET` | `/messaging/reminders/event/:eventId/preview` | Preview recipient count and next fire times for an event reminder before saving. |
| `GET` | `/messaging/reminders/log` | Recent reminder occurrence history for a church. |
| `POST` | `/messaging/reminders/mute` | Mute reminders for a specific entity. |

Saving a definition triggers a synchronous re-expansion for that entity or scope, so editors see up-to-date "next fires" without waiting for the nightly job.

## Direct messages

Direct messages ride the same funnel as everything else rather than a separate escalation path. Each unread conversation gets one **shadow row** in `notifications` (`contentType='privateMessage'`, `contentId` = the private message id, `category='direct_messages'`) that owns all delivery state — socket/push/email escalation, read tracking, everything. The `privateMessages` table itself keeps the message payload and a `notifyPersonId` column, which is the source of the unread badge and gets cleared when the recipient reads the conversation.

Shadow rows are invisible to the notifications bell: they're excluded from the unread count query, the notification list query, and the mark-read/delete queries, all of which filter `contentType <> 'privateMessage'`. Every DM ping hits the socket regardless of unread state (live chat semantics — no dedup), and DMs never stop at socket delivery the way ordinary notifications do, since a backgrounded PWA can hold a socket open while still needing an OS-level push. If a person mutes DM notifications, the shadow row is parked (`isNew=false`, `notifyPersonId` cleared) — still visible inside the conversation itself, just without badges or alerts.

## Preferences & gating

Every send passes through `PreferenceGateHelper.evaluate()`, a pure function (all state passed in, no DB calls on the hot path) that returns `allow`, `suppress`, or `defer`. The layers run in order, and the first one that decides wins:

1. **Locked category** — some categories are mandatory (tier 0) and bypass every other layer.
2. **Master mute / channel kill** — `masterMute`, `allowPush`, `allowSms` (off by default — members opt in), or `emailFrequency='never'` suppress outright.
3. **Quiet hours** — push and SMS only (email is considered non-intrusive). If the current wall-clock time in the person's timezone falls in their quiet window, a transactional category still gets through; a non-transactional one is deferred to the end of the quiet window, computed as a DST-correct UTC instant via `TimezoneHelper.wallClockToUtc`.
4. **Per-category preference override** — an explicit opt-out for one category × channel pair; absence means the category's default.
5. **Per-entity mute** — a mute recorded against a specific entity (e.g. one event, one plan) restricts further than the category-level setting, but only applies when the caller supplies an entity id/type alongside the notification.

Tables involved: `notificationPreferences` (global — `masterMute`, `emailFrequency` of `individual|daily|weekly|never`, `allowPush`, quiet-hours window + timezone, `allowSms`), `notificationPreferenceOverrides` (per category × channel), and `notificationEntityMutes` (per entity).

This gate is enforced for in-app (level 0), push (level 1), and email (level 2) inside the funnel — including immediate reminder/digest emails — and for reminder texts in `ReminderEngine.sendSms()`. Transactional email (auth codes, password resets, invites, donation receipts) bypasses it by design; that's the whole point of the second door.

### Serving confirmation workflows

A plan can opt into a `workflowType = "assignmentConfirmation"` workflow (`plans.confirmationWorkflowId`). Publish/Notify then calls `POST /doing/plans/:id/issueRequests` instead of the per-assignment notification: each new Unconfirmed assignment gets `notified` + `confirmationWorkflowId` and one workflow card (`tasks.assignmentId`, unique `followupKey`). The card sends an app-only alert (`appOnly: true` — no push/email escalation), then runs the workflow's `sendAssignmentRequest` actions, which go through `MessagingModuleGateway.sendServingWorkflowMessage`: email via `NotificationHelper.sendWorkflowEmail` (preference gate + `ChurchEmailLimiter`, metered as `workflowEmail`), SMS via `sendPersonText` only with `allowSms` and the `serving_schedule` category gate. Accept/Decline (`assignment.updated` on the event bus) closes the card; the 30-minute timer (`AssignmentWorkflowHelper.processPending`) repairs missed starts and events and turns an unanswered request at the follow-up deadline into a leader review task. Full lifecycle: `Api/docs/assignment-confirmation-workflows.md`.

### Volunteer requests

`POST /doing/plans/:id/sendRequests` notifies everyone on a published plan who hasn't been asked yet, through `VolunteerRequestHelper`. Anyone who can edit the plan may call it (Plans > Edit, or membership of the plan's ministry); it doesn't need a messaging permission. Each person gets one notification that lists all their positions, and people who declined are skipped. A plan with a confirmation workflow uses `issueRequests` instead.

### Staff alerts in the installed B1 Admin app

Devices registered with `appName: "B1AdminPwa"` belong to the installed B1 Admin app. They receive only notifications that link into B1 Admin or concern a task or form; broadcasts to members never go there. When the same browser is registered for both apps, a person gets the alert once.

### Saturday screen check

`ScreenReadinessHelper` sends an opt-in email on Saturday, between 9am and 8pm church time, listing screens that aren't ready for Sunday. TVs that have been off for more than 30 days are left out. Recipients are stored in a church setting managed through [`/doing/screenReadiness`](../api/endpoints/doing.md#screen-readiness).

## Group email and text sends {#group-sends}

A message staff write to a group or list goes through `GroupSendHelper`, not `createNotifications()`. The recipients are saved first as `deliveryLogs` rows with a null `success`, along with a job row in `scheduledNotifications`. The request then sends for up to 10 seconds, and `GroupSendHelper.processDue` on the 1-minute timer carries on with whatever is left.

- **Never twice.** A row is marked before its message goes out. If a worker dies partway, the row is recorded as failed rather than sent again. Anything still waiting after 24 hours is marked failed.
- **Double presses.** The client sends a `sendKey` per press of **Send**; a repeated request returns the first job's progress.
- **Unsubscribe.** Every group email carries an **Unsubscribe** link and one-click `List-Unsubscribe` headers. Using it turns off the email channel of the `group_email` category (`GroupEmailOptOutHelper`); no other notification is affected. People who opted out are counted in `optedOutCount` and skipped.

## Church-authored email limits

Email whose content a church wrote goes out from the shared ChurchApps SES identity, so it is metered per church by `Api/src/shared/helpers/ChurchEmailLimiter.ts`. Four paths call it: group/template sends (`EmailTemplateController`, content type `email`), form follow-up emails (`FormSubmissionController`, `formFollowUp`), workflow **Send Email** actions (`NotificationHelper` with `churchAuthored`, `workflowEmail`), and serving confirmation request emails (`NotificationHelper.sendWorkflowEmail`, `workflowEmail`). System mail (auth codes, receipts, reminders) and role and group invites (`UserController.sendInviteEmail`, a fixed template) are not metered.

- **Approval gate.** A church sends nothing until a server admin sets `churches.emailApprovedDate` (`POST /membership/churches/:id/emailApproval`, Server Admin → Churches → **Group Email** chip). Archived churches are always blocked. B1Admin's Send Email dialog reads `GET /messaging/emailTemplates/sendStatus` (`approved`, `paused`, `remaining`, `requested`) and, when unapproved, shows a **Request review** card instead of the editor. The workflow step editor reads the same endpoint (open to `tasks.admin` as well as `groupMembers.edit`) to warn on **Send Email** actions when the church is unapproved or paused. At send time, `MessagingModuleGateway.sendTemplatedEmail` returns `false` without creating a notification when `ChurchEmailLimiter.remaining()` is below 1, so the card's history never claims **Email sent** for mail that was dropped. `POST /messaging/emailTemplates/requestApproval` emails support, at most once per church per week.
- **Earned allowance.** An approved church gets `max(150, 2 × its best church-authored day in the prior 30 days)`, capped at 2,000 per rolling 24 hours. The current 24 hours is excluded from "best day" so a burst can't raise its own limit.
- **Reserve, then settle.** `reserve()` writes one `deliveryLogs` row per recipient before sending, re-checks the allowance with those rows counted, and backs out if two requests raced past the limit (the send returns 429). `settle()` marks each row sent or failed.
- **Complaint pause.** The `sesFeedback` Lambda (`Api/src/lambda/ses-feedback-handler.ts`, fed by SES → SNS) pins each permanent bounce or complaint to the church whose church-authored email reached that address around that time, stored as `deliveryMethod` `sesBounce` / `sesComplaint`. A church is paused at 2+ complaints (≥ 0.3% of sends) or 10+ hard bounces (≥ 5%) over 7 days.

## Scheduling

Both the reminder engine and the notification digest ride existing scheduled timers rather than introducing new infrastructure:

| Timer | Schedule | Runs |
|-------|----------|------|
| 30-minute timer | every 30 minutes | Escalate unread notifications; send `individual`-frequency digest emails; dispatch due reminder occurrences (`ReminderEngine.scan`); approval digests; due automation executions |
| 1-minute timer (`timerWebhooks`) | every minute | Send due scheduled push notifications (`ScheduledNotificationHelper.dispatchDue`, job `scheduledNotifications`); continue unfinished group emails and texts (`GroupSendHelper.processDue`) |
| Nightly timer | 05:00 UTC | Group attendance reminders; advance recurring streaming services; refresh auto-refresh lists; expand reminder occurrences for the next horizon (`ReminderEngine.expandAll`); send `daily`-frequency digest emails |

Locally, the same logic can be triggered on demand with `npm run timer:30min` and `npm run timer:midnight` from the `Api` project.

## File inventory

| Area | Files |
|------|-------|
| Funnel | `Api/src/modules/messaging/helpers/NotificationHelper.ts`, `PreferenceGateHelper.ts`, `NotificationCategoryHelper.ts`, `WebPushHelper.ts`, `ExpoPushHelper.ts`, `SocketHelper.ts`, `DeliveryHelper.ts` |
| Shared entry | `Api/src/shared/helpers/NotificationService.ts` |
| Transactional door | `Api/src/shared/helpers/TransactionalEmailHelper.ts`, lint rule `Api/tools/eslint-rules/email-door.cjs` |
| Church email limits | `Api/src/shared/helpers/ChurchEmailLimiter.ts`, `Api/src/lambda/ses-feedback-handler.ts`, `Api/src/modules/messaging/repositories/DeliveryLogRepo.ts` |
| Group sends | `Api/src/modules/messaging/helpers/GroupSendHelper.ts`, `GroupEmailOptOutHelper.ts` |
| Reminder engine | `Api/src/modules/messaging/helpers/ReminderEngine.ts`, `ReminderBootstrap.ts`, `helpers/adapters/*`, `controllers/ReminderController.ts` |
| Texting / STOP opt-out | `Api/src/modules/messaging/helpers/SmsOptOutHelper.ts`, `controllers/TextingController.ts` (`/status`, `/inboundUrl`, `/inbound/:churchId/:token`), `Api/src/modules/doing/helpers/MatrixTextHelper.ts` (serving overview **Text Volunteers**) |
| Reminder repositories | `Api/src/modules/messaging/repositories/ReminderDefinitionRepo.ts`, `ReminderOccurrenceRepo.ts`, `ReminderSentLogRepo.ts` |
| Serving/plan email | `Api/src/modules/doing/helpers/PlanReminderEmailHelper.ts`, `ReminderTokenHelper.ts`, `Api/src/shared/modules/DoingModuleGateway.ts` |
| Reminder editors (B1Admin) | `serving/components/PlanTypeReminderEdit.tsx`, `calendars/components/EventReminderEdit.tsx`, `serving/tasks/components/TaskReminderEdit.tsx`, `hooks/useTextingEnabled.ts` |
| Reminder editor / preferences (B1App) | `EventReminderEdit.tsx`, `NotificationPrefsPage.tsx`, `useRealtimeNotifications.ts` |

## Related Pages

- [Real-time Architecture](../realtime.md) — the WebSocket protocol and client primitives (`SocketHelper`, `SubscriptionManager`, `ConversationStore`) that the in-app delivery level rides on
- [Web Push Notifications](../web-push.md) — VAPID setup and the browser Push API path used by the push escalation level
- [Messaging Endpoints](../api/endpoints/messaging.md) — full REST surface for messages, conversations, connections, and notification/reminder routes
