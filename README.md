# Feedwire for Telegram

Turn public RSS feeds, Atom feeds and static web pages into a Telegram bulletin. Review the exact text and destination with your agent before anything is sent.

**Status** · Release candidate for Agensi. This repository contains the product overview, [individual license](LICENSE.md) and [privacy notice](PRIVACY.md). Distribution through Agensi is planned pending approval.

## From sources to a post

1. Choose up to 20 public HTTPS sources. Filter by keyword or age and assign hashtags to topics.
2. Ask for a digest or separate messages. Check each link, any source errors and the destination. You can stop here without a bot token.
3. Approve the exact messages and destination to publish with your own Telegram bot. A change requires a fresh preview and approval.

The skill runs on request. Local history helps prevent repeat posts to the same destination. If a delivery is uncertain, check the chat before retrying.

## Sample digest

The offline demo uses fictional entries from three sources.

```text
1. #release Version 3 is available
https://example.org/releases/3

2. #news New tutorials
https://example.org/learn

3. #news Community meetup
https://example.org/events
```

## What you need

- An agent that can run temporary Python scripts and use a persistent private directory.
- Python 3.12 or later with TLS, SQLite and Expat 2.7.2 or later for XML feeds. The scripts use the standard library.
- Direct public HTTPS URLs with UTF-8 content. Pages requiring JavaScript, cookies or sign-in are unsupported.
- To send, a bot with posting rights and a way to supply its token privately to the sending process.

## Who can use it

The individual buyer can share free updates on personal channels and channels belonging to their own business. The license excludes managing or posting to client channels and selling bulletins or paid access to them. Check that you have permission to publish the source material.
