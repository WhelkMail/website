---
title: "IMAP IDLE vs Polling: How Email Clients Check for New Messages"
description: "Learn how IMAP IDLE and periodic synchronization work, why serverless environments make persistent IMAP connections difficult, and how WhelkMail handles new email."
date: 2026-11-30T10:00:00+01:00
lastmod: 2026-11-30T10:00:00+01:00
sitemap:
  priority: 0.7
  changefreq: monthly
author: "WhelkMail Team"
keywords: ["IMAP IDLE vs polling", "IMAP IDLE explained", "how IMAP sync works", "IMAP email synchronization", "check for new emails automatically"]
---

How does an email client know when a new message arrives?

If you use webmail or a desktop email application, you probably expect your inbox to update automatically. Sometimes a new message appears almost immediately. Other times, you have to wait for the next refresh.

Behind this apparently simple behavior are different synchronization strategies. Two common approaches are IMAP IDLE and periodic polling.

They solve the same basic problem, but they work differently and have different implications for connections, resources, and infrastructure.

When we developed WhelkMail, this was an important architectural decision. We wanted to build a webmail client that could run on Cloudflare Workers and Pages, as well as in a Docker container, without relying on permanently open IMAP connections.

Here's how the approaches compare and why WhelkMail uses background synchronization instead of IMAP IDLE.

## What is IMAP IDLE?

IMAP IDLE is an extension to the IMAP protocol that allows a client to receive notifications about changes in a mailbox without repeatedly asking the server for updates.

Without IDLE, an email client generally needs to send commands to check whether something has changed.

With IDLE, the client can tell the IMAP server that it is ready to receive updates. The server can then notify the client when relevant mailbox changes occur, such as the arrival of a new message or a change in message flags.

The basic sequence looks like this:

1. The client connects to the IMAP server.
2. It authenticates and selects a mailbox.
3. It sends the IDLE command.
4. The server keeps the connection open.
5. When something changes, the server sends an unsolicited response.
6. The client processes the notification and updates its local view.

This is why IDLE is often described as push-like email synchronization.

It doesn't mean that email is literally pushed to a browser or that the connection can remain open forever. The IMAP connection still needs to be maintained, and clients must periodically leave and re-enter IDLE according to the protocol.

Network interruptions, server timeouts, and connection limits also need to be handled.

Nevertheless, IDLE can make new-message detection much faster than periodic checks.

## What is polling?

Polling takes a simpler approach.

Instead of waiting for the server to announce changes, the client periodically asks whether anything has changed.

For example, an email client might check a mailbox every five minutes:

1. Connect to the IMAP server.
2. Authenticate if necessary.
3. Check for new messages or updated flags.
4. Process the changes.
5. Close the connection.
6. Repeat at the next scheduled interval.

The main advantage is simplicity.

The client doesn't need to maintain a long-lived connection. It can perform a synchronization operation, finish it, and wait until the next scheduled check.

The trade-off is latency. If a message arrives just after a check, the client may not discover it until the next one.

A shorter interval reduces that delay but increases the number of connections and synchronization operations.

## IMAP IDLE vs polling: the main differences

| Characteristic | IMAP IDLE | Periodic polling |
|---|---|---|
| Connection | Long-lived IMAP connection | Connections opened when needed |
| New-message detection | Usually very fast | Depends on the interval |
| Server interaction | Notifications over an open connection | Repeated checks |
| Connection management | Requires persistent connection handling | Easier to schedule and retry |
| Network interruptions | Connection must be re-established | Next check can establish a new connection |
| Serverless environments | More difficult to implement reliably | Often easier to schedule |
| Resource usage | Depends on active connections and server behavior | Depends on interval and synchronization workload |

Neither approach is universally better.

The right choice depends on the application architecture, hosting environment, expected workload, and how quickly users need to see new messages.

## Why persistent IMAP connections are difficult in serverless environments

Traditional email clients and server applications can keep IMAP connections open for extended periods.

A desktop application can maintain a connection while the computer is running. A dedicated mail service can manage a pool of connections in a continuously running process.

Serverless platforms work differently.

Cloudflare Workers, for example, execute code in response to requests, scheduled events, and other triggers. They are not designed around keeping arbitrary application processes alive indefinitely.

A persistent IMAP connection therefore introduces several challenges:

- The execution environment may not remain active for the lifetime of the connection.
- Connections can be interrupted and need to be recreated.
- Multiple accounts and folders require connection management.
- The application must handle timeouts and reconnection logic.
- Resource limits can make long-running operations impractical.

This doesn't mean IMAP IDLE is impossible in every serverless architecture. It means that the application needs to be designed around the platform's execution model rather than assuming it can behave like a continuously running desktop client.

For WhelkMail, we chose a different approach.

## How WhelkMail synchronizes email

WhelkMail currently does not support IMAP IDLE.

Instead, it uses incremental IMAP synchronization and a background scheduler.

When an account is initialized, WhelkMail retrieves the relevant mailbox metadata and stores it in D1. Subsequent synchronization operations use IMAP identifiers such as UIDNEXT and bounded backfill windows to discover changes without repeatedly scanning the entire mailbox.

The process is incremental and resumable.

This means that if a synchronization operation is interrupted, it can continue later rather than starting the entire process again.

The application uses the D1 mirror to serve folder lists and search results, while message bodies are fetched from the provider when needed and cached temporarily.

### Automatic background synchronization

Each IMAP account can have its own automatic synchronization interval.

The available intervals are:

- 1 minute
- 2 minutes
- 5 minutes
- 10 minutes
- 15 minutes
- 30 minutes

The default is five minutes.

On Cloudflare Workers, a scheduled trigger wakes the application every minute. The scheduler checks which accounts are due for synchronization and processes them accordingly.

On Cloudflare Pages, background synchronization requires a separate worker deployment.

With Docker, the application runs its own scheduler inside the container.

This gives the same application different deployment options without requiring a permanently open IMAP connection.

### What happens while synchronization is running?

There are two different operations that are easy to confuse.

The background process communicates with the IMAP provider and performs synchronization.

Meanwhile, the browser checks the lightweight synchronization status endpoint while an operation is in progress. It uses backoff rather than repeatedly downloading the entire mailbox.

When the synchronization detects new messages, updated flags, or other relevant changes, the application refreshes the displayed list.

In other words, browser polling is not the same thing as repeatedly polling the IMAP server.

This distinction matters because the browser does not need to maintain its own IMAP connection.

## What about notifications?

Synchronization and notifications are related, but they are not the same operation.

Discovering a new message updates the application's local view. Delivering a notification to a device requires another mechanism.

WhelkMail supports Web Push notifications through VAPID.

The background scheduler handles notification processing, while the browser or installed PWA receives the push notification.

This requires the appropriate VAPID configuration and a working scheduler:

- Cloudflare Workers can run the scheduled work through their cron trigger.
- Cloudflare Pages requires the separate worker deployment.
- Docker includes its own scheduler.

Web Push is not identical to native mobile push notifications. Browser and operating-system restrictions still apply, particularly on mobile devices.

## Why we chose this architecture

We wanted WhelkMail to run in more than one environment.

Cloudflare Workers and Pages have different execution constraints from a traditional VPS. Docker, on the other hand, runs in a more conventional server environment.

Rather than build separate synchronization systems for each deployment target, we designed a common background synchronization process that can run through the scheduler available in each environment.

There are trade-offs.

Without IMAP IDLE, new messages are not detected immediately. The actual delay depends on the account's synchronization interval and the time needed to complete the operation.

A one-minute interval can reduce that delay, but it also means more frequent IMAP connections. On Cloudflare, this has resource implications, and we recommend a Workers Paid plan because IMAP and SMTP TLS handshakes can exceed the Free plan's CPU budget.

For personal use, administrators can choose a less frequent interval according to their needs and hosting limits.

We prefer to be explicit about these limitations rather than describe WhelkMail as providing instant synchronization.

## Which approach should an email client use?

IMAP IDLE is useful when an application can reliably maintain persistent connections and needs fast notification of mailbox changes.

Periodic synchronization is often easier to manage when an application runs in an environment based on scheduled execution, short-lived processes, or background jobs.

The important thing is not simply choosing the approach with the shortest possible delay. A reliable email client also needs to handle interruptions, multiple accounts, large mailboxes, and synchronization that takes longer than expected.

That's the problem we're working on with WhelkMail.

## Final thoughts

IMAP IDLE and periodic synchronization are two different ways to keep an email client up to date.

IDLE offers faster change detection through a persistent connection. Polling provides a simpler model based on scheduled checks, with a delay determined by the chosen interval.

WhelkMail currently uses incremental background synchronization rather than IMAP IDLE. This is a deliberate architectural choice that allows us to support Cloudflare Workers, Pages, and Docker with a common synchronization model.

If you want to understand the implementation in more detail, you can inspect the source code and documentation:

- [WhelkMail on GitHub](https://github.com/WhelkMail/WhelkMail)
- [WhelkMail documentation](https://github.com/WhelkMail/WhelkMail/tree/main/docs)
- [Try the WhelkMail demo](https://demo.whelkmail.eu)
