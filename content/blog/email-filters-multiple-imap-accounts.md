---
title: "How Email Filters Work Across Multiple IMAP Accounts"
description: "Learn how email filters organize messages across multiple IMAP accounts, how server-side and client-side rules differ, and how WhelkMail handles labels and automatic forwarding."
date: 2026-12-02T10:00:00+01:00
lastmod: 2026-12-02T10:00:00+01:00
sitemap:
  priority: 0.7
  changefreq: monthly
author: "WhelkMail Team"
keywords: ["email filters multiple accounts", "IMAP email filters", "filter emails from multiple accounts", "email forwarding rules", "self hosted email filters"]
---

Email filters are one of those features that seem simple until you start managing several accounts.

You might want to label messages from a particular sender, forward invoices to another address, or organize incoming messages according to their recipient.

If you use a single mailbox, configuring these rules is usually straightforward.

But what happens when you manage several IMAP accounts from one webmail client?

Do you need to create the same filters separately for every account? Can one rule apply to messages from different providers? And what happens when an address on a custom domain forwards messages to another mailbox?

These are some of the problems we wanted to address when developing WhelkMail.

In this article, we'll explain how email filters work, the difference between server-side and application-side rules, and how WhelkMail applies filters across multiple accounts.

## What are email filters?

An email filter is a rule that checks incoming messages against a set of conditions and performs one or more actions when those conditions match.

For example, you might create a rule that says:

- If the sender is `billing@example.com`, apply the `Invoices` label.
- If the subject contains `Order confirmation`, apply the `Orders` label.
- If a message is sent to `support@example.com`, forward it to another address.

Instead of manually organizing every message, the application evaluates the rules automatically.

Most email filtering systems use two basic components:

1. Conditions that determine which messages match.
2. Actions that are performed when a message matches.

The available conditions and actions depend on the email provider or application.

## Server-side filters vs client-side filters

One important distinction is where the filtering rules are executed.

### Server-side filters

Server-side filters run on the mail server.

The provider receives a message, evaluates the configured rules, and performs the corresponding actions without requiring an email client to be open.

This is useful because the rules continue to work even when your computer is turned off or you aren't using webmail.

However, server-side filtering is generally configured separately for each provider or mailbox.

If you manage accounts from several providers, you may need to maintain similar rules in several different places.

### Client-side or application-side filters

Application-side filters are handled by the email client or another application connected to the mailbox.

The application retrieves messages and evaluates its own rules.

This makes it possible to define a consistent set of rules across accounts managed by the same application.

The trade-off is that the application needs to be running, or have a working background process, for automatic actions to happen.

This is the approach used by WhelkMail.

Our filters are managed centrally by the application and can apply across the connected accounts, rather than requiring identical rules to be configured separately at every email provider.

## Why use shared filters across multiple accounts?

Consider a fairly common setup.

You have:

- A personal Gmail account.
- A work mailbox hosted by Microsoft 365.
- A custom-domain address hosted by another provider.
- A second address that forwards messages to your main mailbox.

You might want to organize all invoices under the same label, regardless of which account received them.

Without shared filters, you may need to configure similar rules separately in each provider.

With shared application-side filters, you can define the rule once and let the webmail application apply it to incoming messages across the accounts it manages.

This is particularly useful when the goal is to organize messages by their content or purpose rather than by the provider that stores them.

## How filters work in WhelkMail

WhelkMail includes a Gmail-style filter system shared across connected accounts.

You can define conditions based on:

- From address.
- To address.
- Subject.
- Message words or snippet content.
- Attachments.

When a message matches a filter, WhelkMail can:

- Apply one or more labels.
- Forward the original message as an EML attachment.

You can combine these actions in the same filter.

For example, a rule could identify messages from a particular billing address, apply an `Invoices` label, and forward the original message to an accounting mailbox.

The rules are managed centrally, so you don't need to recreate the same filter for every connected account.

## Filtering messages sent to different addresses

Filtering by recipient is particularly useful when you manage several addresses on a custom domain.

Imagine that you have:

- `info@example.com`
- `sales@example.com`
- `support@example.com`

All three addresses forward incoming messages to a single mailbox hosted by another provider.

The forwarded messages may arrive in the same IMAP account, but you still want to distinguish which original address received each message.

Looking only at the visible `To` field is not always enough.

Forwarding services often add headers such as:

- `Delivered-To`
- `X-Original-To`
- `Envelope-To`
- `Received` headers containing a recipient

WhelkMail can use supported forwarding headers when evaluating recipient conditions.

For example, a filter targeting `support@example.com` can match a message that was forwarded to your provider mailbox, even if the visible recipient field contains a different address.

This makes it possible to organize forwarded mail without creating a separate IMAP account for every address on your domain.

There is an important security consideration here: forwarding headers are not all equally trustworthy.

A message can contain headers supplied by the sender, so an application should not blindly trust every value it finds.

WhelkMail applies additional checks when using forwarding information to determine the appropriate recipient and reply address. The exact behavior depends on the receiving server's headers and authentication results.

## When are filters executed?

A filter needs an event that causes the application to evaluate a message.

In WhelkMail, filters are evaluated when the inbox is loaded and when background synchronization ingests new incoming inbox messages.

This means that filters are not simply permanent rules running inside the provider's mail server.

They are part of WhelkMail's own synchronization and automation process.

The application uses its local metadata mirror to identify messages and evaluate the relevant conditions.

### What about messages already in the mailbox?

There is an important distinction between new messages and messages that were already present before a filter was created.

By default, automatic forwarding and provider cleanup are performed on newly detected incoming messages.

If you want to apply a filter to existing messages, WhelkMail provides options to run filters manually:

- You can use the tag action on an individual filter to apply its labeling action.
- You can use Settings → Filters → Apply every filter to process all enabled filters.

The second option also allows forwarding matching existing messages.

Each message is forwarded only once per filter, which helps avoid repeated forwarding when the same filter is applied again.

## Does filtering require the webmail interface to stay open?

No.

WhelkMail uses a background scheduler for automatic filter processing and related tasks.

The browser does not need to remain open for the scheduled work to run.

The scheduler depends on the deployment environment:

- **Cloudflare Workers:** scheduled work runs through the Worker's cron trigger.
- **Cloudflare Pages:** a separate worker deployment is required.
- **Docker:** the application runs its own scheduler inside the container.

This is also relevant to automatic forwarding.

If the scheduler is not configured or is not running, scheduled filter actions cannot be relied upon to execute automatically.

The filter configuration itself can still be managed through the application, but background automation needs the appropriate deployment setup.

## Are email filters the same as IMAP server rules?

No.

WhelkMail's filters are application-side rules. They are not automatically installed as server-side rules in Gmail, Outlook, or another IMAP provider.

This distinction has a few consequences.

First, the provider does not independently execute WhelkMail's filters when a message arrives.

Second, actions such as applying WhelkMail labels are managed by WhelkMail's own organization system.

Third, automatic forwarding depends on WhelkMail's background scheduler and the application's access to the relevant messages.

If you need rules to execute directly on the provider even when WhelkMail is unavailable, you should configure those rules through the provider itself.

The two approaches can coexist.

## How WhelkMail avoids repeated forwarding

Automatic forwarding needs to be handled carefully.

If a message is forwarded and then detected again during another synchronization operation, the application must avoid forwarding it indefinitely.

WhelkMail includes anti-loop forwarding headers and per-filter forwarding logs.

These mechanisms help identify messages that have already been processed and prevent repeated forwarding by the same filter.

They are important because forwarding is not just a matter of sending a copy of a message. The application also needs to track what it has done and handle retries safely.

## What about the original message?

When WhelkMail forwards a message through a filter, it forwards the original EML rather than constructing a new message containing only the visible text.

This preserves the original message structure and headers as much as possible.

That can be useful when forwarding invoices, automated notifications, or messages that need to be inspected by another system.

It is different from manually forwarding a message by copying its contents into a new email.

## Why we built shared filters into WhelkMail

We wanted WhelkMail to be useful for people who manage more than one mailbox.

A unified inbox is helpful, but it becomes much more useful when organization and automation work across those accounts too.

If you have to configure the same filters separately at every provider, you lose part of the convenience of using a unified webmail client.

That's why we implemented shared filters as part of the application.

We also wanted to support custom-domain setups where several addresses forward to a single mailbox. Recipient matching through forwarding headers helps make those configurations more practical.

There are still limitations.

Filters currently evaluate message headers and snippets rather than the complete message body. Word conditions are re-evaluated after the message body has been indexed, so they can match body content once that indexing is available.

Filtering also depends on synchronization and the background scheduler for automatic actions.

We prefer to document these details clearly because filtering and forwarding can affect important messages.

## Final thoughts

Email filters become more useful when they can organize messages across multiple accounts without requiring duplicate configuration at every provider.

Server-side filters are still valuable when you want rules to run directly at the provider. Application-side filters offer a different advantage: they let a unified webmail client apply consistent organization and automation across the accounts it manages.

That's the approach we've taken with WhelkMail.

Our goal is to make managing multiple IMAP accounts feel less like managing several separate mailboxes and more like working with one coherent email environment.

You can explore the filter system in the [WhelkMail demo](https://demo.whelkmail.eu) or inspect the implementation in the [GitHub repository](https://github.com/WhelkMail/WhelkMail).
