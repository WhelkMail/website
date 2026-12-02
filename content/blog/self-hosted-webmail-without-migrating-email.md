---
title: "Do You Need to Migrate Your Email to Use Self-Hosted Webmail?"
description: "Learn how self-hosted webmail works with existing email accounts, why you don't need to migrate your mail, and how WhelkMail connects to IMAP and SMTP providers."
date: 2026-12-01T10:00:00+01:00
lastmod: 2026-12-01T10:00:00+01:00
sitemap:
  priority: 0.7
  changefreq: monthly
author: "WhelkMail Team"
keywords: ["self hosted webmail without migrating email", "use existing email account with webmail", "self hosted webmail client", "connect existing IMAP account", "webmail without hosting email"]
---

When people hear about self-hosted email, they often assume it means running their own mail server.

That usually brings to mind a fairly complicated setup: configuring DNS records, handling incoming and outgoing mail, managing spam protection, maintaining server reputation, and making sure messages are delivered reliably.

But there's another possibility.

You can host your own webmail interface while continuing to use the email accounts and providers you already have.

You don't necessarily need to move your mailbox, change your email address, or operate a mail server.

That's the idea behind WhelkMail.

We built it as a self-hosted webmail client that connects to existing IMAP and SMTP accounts. In this article, we'll explain how this architecture works, what stays with your provider, and what actually happens when you connect an existing mailbox.

## Webmail, email hosting, and mail servers are different things

These terms are often used interchangeably, but they describe different parts of an email system.

### Email hosting

An email hosting provider manages your mailbox and the infrastructure required to receive and store messages.

Examples include:

- Gmail
- Outlook and Microsoft 365
- iCloud Mail
- Fastmail
- Yahoo Mail
- Infomaniak
- Email services provided with custom domains

Your provider is responsible for receiving incoming messages, storing them, and making them available through supported protocols.

### Mail server

A mail server handles the actual sending and receiving of email.

SMTP is used for sending messages. IMAP is commonly used by email clients to access and synchronize mailboxes.

Operating your own mail server means taking responsibility for much more than simply displaying messages in a browser.

### Webmail client

A webmail client provides an interface for reading, organizing, and sending email through existing accounts.

It connects to the mail provider using protocols such as IMAP and SMTP.

The webmail application doesn't need to operate the infrastructure that delivers messages across the internet.

This distinction is important: self-hosting your webmail interface does not automatically mean self-hosting your email infrastructure.

## Can you use self-hosted webmail without migrating your email?

Yes.

If your provider supports the protocols required by the webmail application, you can connect an existing account without moving the mailbox to another provider.

For example, you might have:

- A personal Gmail account.
- A Microsoft 365 work account.
- An iCloud address.
- A Fastmail mailbox.
- An address on your own domain hosted by another provider.

Instead of opening a different webmail interface for every account, you can connect them to a single application.

The original mailboxes remain with their respective providers.

This is the model WhelkMail uses.

## How does a self-hosted webmail client connect to existing accounts?

The connection generally relies on two protocols: IMAP and SMTP.

### IMAP: reading and synchronizing messages

IMAP allows an email client to access a mailbox stored on a remote server.

Through IMAP, a client can:

- Retrieve message headers.
- Read message bodies.
- Access folders.
- Download attachments.
- Mark messages as read or unread.
- Move and delete messages.
- Synchronize changes.

The exact operations available depend on the provider and its IMAP implementation.

When you connect an account to WhelkMail, you provide the IMAP server settings and the credentials or authentication method required by that provider.

WhelkMail then communicates directly with the provider.

### SMTP: sending messages

SMTP is used to send outgoing email.

A webmail client needs an SMTP connection to send messages through an existing account.

WhelkMail uses the SMTP server configured for each account. This means messages are sent through the provider associated with that mailbox, rather than through a mail server operated by WhelkMail.

Depending on the provider, authentication can use a password, an app password, or a supported OAuth2 flow.

## What happens to your original emails?

This is one of the most important questions when choosing a self-hosted webmail client.

With WhelkMail, the provider remains the primary location of your original mailbox.

By default, WhelkMail reads messages from the provider and maintains a local metadata mirror to make listing and searching more efficient.

Recently opened message bodies are cached temporarily in D1. This cache is not intended to replace the provider's mailbox or act as a permanent archive.

The optional long-term archive is a separate feature.

If you enable it, WhelkMail can store message bodies and attachments using Cloudflare R2 or Google Drive.

This is particularly useful if you want to retain a separate copy of messages or use the application's archive and cleanup functionality.

The important distinction is that long-term archiving is optional. Connecting an account does not automatically mean that WhelkMail permanently copies your entire mailbox.

## Does self-hosted webmail change your email address?

No.

Connecting an existing account doesn't change the address people use to contact you.

If you connect `you@example.com`, people can continue sending messages to that address.

WhelkMail uses the account's configured SMTP server when sending messages.

Replies are also associated with the account that received the original message, subject to the account's reply settings and supported forwarding-header handling.

This is useful if you manage several addresses and want to keep their identities separate while using one interface.

## What if you have multiple email providers?

This is where a unified webmail client becomes particularly useful.

Imagine managing:

- `personal@gmail.com`
- `work@company.com`
- `contact@example.com`
- `name@icloud.com`

Without a unified interface, you may need to open several applications or browser tabs to check each mailbox.

With WhelkMail, you can connect multiple IMAP/SMTP accounts and access them from one interface.

Each account retains its own server settings and credentials.

WhelkMail also provides shared labels, contacts, filters, and other tools designed to make working with multiple accounts easier.

The goal is not to merge the underlying mailboxes. It's to make them easier to manage from one place.

## What about email addresses on custom domains?

A custom domain doesn't necessarily require you to operate your own mail server.

You can register a domain and use an external email provider to host its mailboxes.

For example, you might:

1. Register `example.com`.
2. Configure an email provider to receive mail for the domain.
3. Set up the required DNS records.
4. Connect the resulting mailbox to WhelkMail through IMAP and SMTP.

You can also use email forwarding services.

In that setup, messages sent to an address on your domain are forwarded to an existing mailbox with another provider.

WhelkMail includes support for identifying forwarded recipient addresses through common forwarding headers, which helps it select the appropriate reply address in supported configurations.

This can be useful when several addresses on a custom domain forward to a single provider mailbox.

However, forwarding configurations differ between providers, and not every header can be trusted automatically. WhelkMail applies additional checks before using forwarding information to determine a sender address.

## What are the advantages of keeping your existing email provider?

Using a self-hosted webmail client instead of migrating your mail has several practical advantages.

### You don't need to move your mailbox

Your existing provider continues to store your messages.

You don't have to export and import years of email just to change the interface you use to access it.

### You keep your existing email address

Contacts, websites, services, and business relationships can continue using the same address.

### You don't have to operate a mail server

You avoid taking responsibility for the infrastructure involved in receiving and delivering email.

### You can use different providers together

You aren't tied to a single email hosting company.

You can connect different accounts and manage them from the same application.

### You retain control over your webmail interface

You can host the application on infrastructure you control instead of relying exclusively on a provider's webmail interface.

That doesn't mean every part of your email system becomes independent of external providers. The underlying mailboxes and delivery infrastructure still depend on the services you use.

## What are the limitations?

A self-hosted webmail client is not a replacement for every email service.

There are a few things worth understanding before choosing this architecture.

### You still need an email provider

WhelkMail does not create mailboxes or receive messages directly from the internet.

You need an existing provider or mail server that supports the required protocols.

### Provider compatibility varies

Some providers require app passwords, OAuth2, or specific account settings before allowing external IMAP and SMTP connections.

Others may impose connection limits or restrictions.

### Your webmail application depends on the provider

If your provider is unavailable, the original mailbox may not be accessible through IMAP or SMTP.

A self-hosted interface cannot remove that dependency.

### Synchronization is not necessarily instant

WhelkMail currently uses incremental background synchronization rather than IMAP IDLE.

New messages are discovered according to the configured synchronization schedule, so there can be a delay before they appear.

### Self-hosting still requires maintenance

You are responsible for keeping your WhelkMail deployment updated, protecting its credentials, configuring backups, and maintaining the infrastructure where it runs.

Self-hosting gives you more control, but it also gives you more responsibility.

## Why we built WhelkMail this way

We started WhelkMail with a fairly simple idea: people should be able to choose where their email is hosted without being forced to use that provider's webmail interface.

We didn't want to build another mail server.

Instead, we wanted to create a self-hosted application that connects to the IMAP and SMTP accounts people already have.

This also influenced the architecture.

WhelkMail runs on Cloudflare Workers, Cloudflare Pages, or Docker. It uses the existing provider for mailbox storage and delivery, while maintaining the application data needed for its interface and synchronization.

Credentials are encrypted at rest, and the application does not require a separate WhelkMail account or a hosted service operated by us.

You can inspect the implementation and deploy your own instance:

- [WhelkMail on GitHub](https://github.com/WhelkMail/WhelkMail)
- [Deployment documentation](https://github.com/WhelkMail/WhelkMail/blob/main/docs/DEPLOYMENT.md)
- [Try the public demo](https://demo.whelkmail.eu)

## Final thoughts

You don't need to migrate your email to use self-hosted webmail.

A webmail client and an email hosting provider perform different jobs. If your provider supports IMAP and SMTP, you can use a separate interface to access and manage your existing mailbox.

That's exactly what we're building with WhelkMail.

We want to give people more control over the application they use to manage email, without requiring them to abandon their existing providers or operate a mail server.

Your mailbox can stay where it is. Your webmail interface can be yours.
