---
title: "Calendar Approvals"
description: "Review pending room and resource booking requests in B1 Admin, check for conflicts, approve or reject them, and look back at past decisions under History."
---

# Calendar Approvals

<div class="article-intro">

The Approvals page is where administrators review and act on pending room and resource booking requests, as well as calendar events that require approval before being published.

</div>

<div class="prereqs">
<h4>Before You Begin</h4>

- Configure rooms or resources with an **Approval Group** in [Rooms & Resources](./rooms-resources.md)
- You need the **Edit Content** permission, or **Resolve Calendar Conflicts & Approvals** (both in the **Content** section of [Roles & Permissions](../settings/roles-permissions.md)). Without **Edit Content**, the **Calendars** menu isn't shown -- open Approvals from the **Dashboard**'s pending-approvals link or the approval email instead.

</div>

## Opening Approvals

In B1 Admin, open the [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (the search bar at the top-left), expand **Calendars**, and click **Approvals**. Pending booking requests and events awaiting review are listed here. Use the **Pending** and **History** buttons at the top to switch between requests that still need a decision and ones that have already been decided.

## Booking Requests

When someone books a room or resource that has an **Approval Group**, and they aren't a member of that group, the request appears in the **Room & Resource Requests** section. (Bookings by members of the Approval Group are approved automatically.) Members of the Approval Group also get a digest email listing the new pending requests for their group, with a link to this page; digests go out about every half hour, so one email can cover several requests. Each row shows:

- The event name and date/time
- The room or resource being requested (with the quantity for multi-unit resources)
- **Requested by**, the person who asked for it, linked to their record
- A status badge showing whether the request has conflicts

### Conflict Indicators

If a request overlaps another booking or blockout for the same room or resource, its status shows a **Conflicts** badge; hover over it to see the details. Requests without overlaps show **No conflicts**. Review conflicting requests carefully before approving either one.

### Approving or Rejecting

Hover over a booking request and click **Approve** or **Reject**. The requester is notified of the decision (see [Rejecting with a Reason](#rejecting-with-a-reason)), and a "Booking approved." or "Booking rejected." message confirms it. Approved bookings are locked to that room or resource for the event; rejected bookings free the slot for others.

Each booking request also has **Edit**, which opens the event the booking belongs to, and **Delete**, which removes just that room or resource request after you confirm (the event itself stays). Delete needs the **Edit Content** permission. Both are on **History** too.

When you click **Approve**, an **Approve booking** dialog opens so you can also publish the event in the same step:

1. Check **Publish to public calendar** to make the event public on its group's calendar. Leave it unchecked to approve the booking without changing the event's visibility.
2. Once **Publish to public calendar** is checked, you can optionally choose a curated calendar from **Also add to calendar** to add the event to one of your [curated calendars](./curated-calendar.md) as well. Leave it set to **None** to skip this. (This box only appears if you have the **Edit Content** permission; **Resolve Calendar Conflicts & Approvals** on its own can publish but not add to a curated calendar.)
3. Click **Approve**.

## Rejecting with a Reason {#rejecting-with-a-reason}

Clicking **Reject** on a booking or an event request opens the **Reject Request** dialog, which asks "Are you sure you wish to reject this request?" and offers a **Reason (optional)** box (up to 500 characters).

1. Type the reason if you want the requester to know why, for example "The hall is being refloored that week; try the chapel." Leave it blank to send the decision alone.
2. Click **Reject**.

The requester gets a notification in the B1 app. Without a reason it reads, for example, *Your request for Fellowship Hall for "Youth Lock-In" was rejected.*; with a reason the text you typed follows the decision after a colon. Approvals send the same notification with *approved*. The notification links to the member's **My Requests** page.

## Pending Events

Events that members request (for example, from **Request an Event** in the B1 app) appear in the **Event Requests** section with their date, **Description**, and **Requested by**. Click **Approve** to publish the event: its **Visibility** is set to **Public** so it appears on its group's calendar. Click **Reject** to turn it down; the event is kept but set to **Private**, and the member is told, with your reason if you give one (see [Rejecting with a Reason](#rejecting-with-a-reason)). Click **Edit** to fix the request's details before you decide, or **Delete** to remove it entirely (after confirming).

When a member submits a request, the people who can approve it get a notification in B1, for example *Donald Clark requested an event: "Youth Retreat"*, which opens this page. Those are the people with the **Edit Content** or **Resolve Calendar Conflicts & Approvals** permission (or your Domain Admins, if no one else has those), not counting the member who asked.

Member requests don't belong to a group, so the editor shows **(no group)** in **Group**. You can save your changes without picking a group, or choose one if the event belongs to a ministry. Members can also enter an optional **Location** for events away from the church building, which shows in the editor's **Location** field.

:::tip
Set up an Approval Group on a room in [Rooms & Resources](./rooms-resources.md) to require approval for that room. Groups with access can then request the room when creating events, and those requests flow into this page.
:::

## Discussing a Request with the Requester {#discussing-a-request}

To ask a question or talk through details before you decide, click **Discuss** on an event request (in **Pending** or **History**). The **Discuss request** window shows the event title and who requested it, and holds a message thread between your calendar staff and that member. Type your message and send it. The member sees the thread under **My Requests** in the B1 app and is notified when you reply. Once a request has messages, its link shows how many, for example **Discuss (3)**.

- Only the requester and staff with the **Edit Content** or **Resolve Calendar Conflicts & Approvals** permission can read or post in the thread. It is separate from the event's staff notes, so those are never shown to the member.
- When the member replies, the staff who have posted in the thread and whoever approved or rejected the request are notified. The notification opens this page with that request's thread already open.
- Discussing a request doesn't approve or reject it. Use **Approve** and **Reject** when you're ready.

## Writing Your Own Request Instructions {#request-instructions}

The top of the **Request an Event** page in the B1 app says "Staff will approve each room and item." by default. You can replace that line with your own booking guidelines, notice periods, or terms.

1. In the [Jump menu](../introduction.md#getting-around-with-the-jump-menu), expand **Mobile** and click **Member portal** (the **Portal settings** page). You need the **Edit Church Settings** permission.
2. Under **Event request page**, type your text in **Event request instructions** (up to 1,000 characters). Line breaks are kept.
3. Click **Save** at the bottom of the page.

Members see your text at the top of the page the next time they open it. Clear the box and save to go back to the default line. See [Requesting Events & Rooms](../../b1-church/events/requesting-events.md) for what members see.

## Changing Who a Request Is For

If you entered a request on a member's behalf, for example when they called the office, it is listed under your name. Click the swap icon beside the name under **Requested by** (in either section, on **Pending** or **History**), search for the member, and click **Move to this person**. The whole request moves: the event request and every room and resource booking on it. The member then receives the approve or reject notification, sees the request under **My Requests** in the B1 app, and it appears in the requests section of their person record. Moving a request does not change whether it is approved.

## History

Approved and rejected requests stay on the page. Click **History** at the top of Approvals to see them; click **Pending** to go back to the open requests.

- **Room & Resource Requests** lists each decided booking with the event, the room or resource, **Requested by**, an **Approved** or **Rejected** badge, and **Decided**, which shows who made the decision and on what date. The most recently decided requests are listed first.
- **Event Requests** lists each decided event with its description, **Requested by**, an **Approved** or **Rejected** badge, and **Decided**, which shows who made the decision and on what date. Older event requests, decided before B1 started recording this, show a dash instead.

You can change your mind from History: an approved request has a **Reject** action and a rejected one has an **Approve** action. Rejecting an event request you had approved takes it back off the public calendar. Event requests can also be edited or deleted here.

Click a name under **Requested by** to open that person's record.

## Related Articles

- [Rooms, Resources & Scheduling](./rooms-resources.md) — configure bookable rooms and resources
- [Creating Calendars](./creating-calendars.md) — manage calendars and events
- [Requesting Events & Rooms](../../b1-church/events/requesting-events.md) — how members submit requests
