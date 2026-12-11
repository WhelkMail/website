---
title: "How to Switch Email Providers Without Losing Your Messages"
description: "A practical guide to moving a mailbox to a new email provider with IMAP: what to copy, how to handle DNS, and how to avoid downtime during the switch."
date: 2026-12-08T10:00:00+01:00
lastmod: 2026-12-08T10:00:00+01:00
sitemap:
  priority: 0.7
  changefreq: monthly
author: "WhelkMail Team"
keywords: ["switch email providers", "move email to new provider", "transfer imap mailbox", "change email host without losing emails", "migrate email account", "email migration checklist"]
---

Changing email providers sounds risky. You have years of messages, contacts, saved folders and a custom domain that other people already know. The fear is that something gets lost, that mail bounces during the move, or that you discover a missing folder weeks later.

The good news is that with IMAP, moving providers is usually a controlled, reversible operation rather than a leap of faith. The key is to copy messages first, change delivery second, and keep the old account available until you are sure everything works.

This guide walks through the process in the right order, with the mistakes that most often cause problems.

## Understand what you are actually moving

There are two different things to separate:

1. **The mailbox history.** Old messages, folders, sent items and attachments, stored on your current provider's servers.
2. **The delivery address.** Where new mail is routed when someone sends to your address.

A provider migration touches both, but not at the same time. First you copy the history. Then you redirect new delivery. If you change delivery before copying, some messages may only exist on a server you are about to abandon.

Email is not a single file you drag from one folder to another. It is a mailbox with structure: folders, flags such as read and unread, and sometimes labels. A clean migration preserves that structure, not just the messages.

## Decide what needs to move

Not every mailbox needs to travel in full.

Ask a few questions before starting:

- Which folders matter? Inbox and Sent are obvious, but what about Archive, Drafts and custom folders?
- How far back do you need to keep mail? Some providers let you keep older mail archived elsewhere.
- Are there shared or delegated mailboxes that need separate handling?
- Do you have aliases, distributions lists or forwarding rules attached to the account?

Writing this down avoids the most common surprise: discovering a folder you forgot about after the old account is already closed.

## Prepare the new account first

Create the new mailbox before touching anything else. Set up the address, confirm you can send and receive a test message, and check that the provider supports IMAP access.

Some providers enable IMAP only after an explicit setting or require an app password. Doing this early saves you from stalling halfway through the copy.

If you use a custom domain, you can create the new mailbox on the new provider while the domain still points to the old one. The new mailbox exists, but no new mail is delivered to it yet. That is exactly the state you want for the copying phase.

## Copy messages over IMAP

The safest way to move history is to connect to both accounts at once and let one copy into the other.

Most desktop clients and many migration tools can do this:

1. Add both the old and the new account to the same client.
2. Create the folder structure on the new account if it does not exist.
3. Select a folder on the old account and copy its messages to the matching folder on the new one.
4. Repeat for Inbox, Sent, Drafts and each custom folder.
5. Verify message counts and spot-check a few attachments.

This works because IMAP is designed for exactly this: an authenticated client reading from one server and writing to another. The copies preserve most flags, including read and unread state.

A few practical notes:

- Copy folder by folder rather than everything at once. Large mailboxes can hit timeouts or rate limits.
- If a folder is huge, do it in batches or over more than one session.
- Watch for special folders. "Sent" and "Drafts" may have different names on the new provider, and messages need to land in the correct special-use folder.
- Keep the old account read-only during the copy. Do not delete anything yet.

If you are not comfortable running this by hand, many providers offer a built-in import tool that connects to the old account and performs the same operation. Use it, but still verify the result afterward.

## Check the details that are easy to miss

Message bodies usually copy cleanly. The subtle problems hide elsewhere.

**Flags and read state.** Confirm that unread messages are still unread and that important mail is not accidentally marked as read.

**Attachments.** Open a couple of larger attachments on the new side to make sure they transferred intact.

**Contacts and calendars.** These often do not live in the IMAP mailbox. If your provider stores them separately, export them and import them into the new service, or plan to keep them where they are.

**Filters and rules.** Server-side filters usually do not migrate automatically. Recreate them on the new provider, or decide to move that logic elsewhere.

**Signatures.** Recreate them in the new account. They are configuration, not mail.

## Handle DNS at the right moment

Only after the history is copied and verified should you change where new mail is delivered.

For a custom domain, this usually means updating the MX records to point at the new provider. A few rules make this safer:

- **Lower the TTL before the change.** If your MX records have a long time-to-live, reduce it a day or two in advance so the change propagates quickly.
- **Update one record set at a time.** Do not change MX, SPF, DKIM and DMARC all in a single uncertain step.
- **Keep the old provider active during propagation.** Incoming mail may still arrive at the old server for a while, depending on caching and the sender's resolver.

Changing MX records does not move existing mail. It only changes where future mail is routed. That is why the copy comes first.

## Reconfigure SPF, DKIM and DMARC

Receiving mail is only half of the story. If you also send from the domain, the new provider needs to be authorized.

After the switch:

- Update the SPF record to include the new provider's sending servers.
- Generate and publish the DKIM keys provided by the new provider.
- Keep a DMARC record in place so receivers can evaluate alignment.

Do this carefully. A broken SPF or missing DKIM does not usually stop mail from being delivered, but it can push messages into spam and damage your domain's reputation.

If you are unsure about the records, our [SPF, DKIM and DMARC checklist](https://whelkmail.eu/blog/spf-dkim-dmarc-setup-checklist/) walks through the setup step by step.

## Keep a transition period

Do not cancel the old provider on the same day you change delivery.

Give it a buffer, ideally a couple of weeks. Keep the old mailbox active and check it for messages that still arrive there, especially from senders with stale MX caching. Set up forwarding from the old account to the new one if the provider supports it, so nothing is stranded.

During this period, also watch for:

- Mail that bounces or ends up in spam on the new side.
- Senders that still use an old configuration.
- Automatic notifications from services that were tied to the old account.

Closing the old account is the last step, not the first.

## What about the webmail interface?

A provider switch changes where your mailbox lives. It does not force you to change how you read it.

If you use self-hosted webmail such as WhelkMail, the interface connects to whatever IMAP accounts you configure. You can add the new account alongside the old one during the transition, then remove the old one once you are confident nothing depends on it.

This is a useful property during a migration: both accounts appear in the same place, so you can compare them side by side and confirm that everything arrived before you let the old one go.

For reference on running the webmail in different environments, see the [documentation](https://docs.whelkmail.eu) and the [GitHub repository](https://github.com/WhelkMail/WhelkMail).

## A short migration checklist

To recap, the safe order is:

1. Decide which folders and data must move.
2. Create and test the new mailbox.
3. Copy messages over IMAP, folder by folder.
4. Verify flags, attachments, contacts, filters and signatures.
5. Lower DNS TTL and wait.
6. Update MX records for new delivery.
7. Reconfigure SPF, DKIM and DMARC.
8. Keep the old account active for a transition period.
9. Close the old account only when everything is verified.

Done in this order, a provider migration is boring in the best sense. You copy first, redirect later, and nothing is lost along the way.

## Final thoughts

Switching email providers is less about a single big move and more about doing a few small things in the right sequence. Copy the history while both accounts are live, change delivery only after verification, and keep the old mailbox around until you are certain.

The underlying protocol, IMAP, has supported this workflow for decades. The main risk is skipping a step, not the technology itself.

If you want a browser interface that can sit on top of both accounts during the switch, you can explore WhelkMail in the [live demo](https://demo.whelkmail.eu).
