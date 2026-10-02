# Why pythonbots-core

## The problem

A bespoke bot sold through a freelancing marketplace is usually written from scratch, or copied from
the previous one. Both roads end badly: the first makes every bot expensive, the second spreads the
same bugs and the same shortcuts across every client, with no way to fix them once.

## The answer: one core, and everything else is yours

Each delivered bot is split in two:

- **the core** (this library) — the parts that must be right for everyone: verifying that requests
  really come from Discord, routing commands, the user's data rights, integrity checks, the public
  documents. It is the same for every client, and it improves for every client;
- **your bot** — the commands, the texts, the configuration. It is written for you, and it is
  **yours**: change it, extend it, give it to another developer.

The rule that decides where something goes is simple: **if you might want to change it, it is not in
the core.** Texts, commands and the terms of service template live in your part for this reason.

## Why it is published, and why it is not open source

Each release is published on PyPI and GitHub so that it is a **dated, public fact**: anyone can see
which version of the core a bot runs, and check that the installed files are the published ones.

The licence is a **use licence** in two layers. Anyone may read and study the source and run it for a
short evaluation. With an order, you may run the core as part of your bot, for the applications
listed in your `LICENSE-ADDENDUM`, but not modify or redistribute it. This is what keeps corrective updates cheap — a fix is made once, in
the core, and reaches every bot as a new release. The full terms are in
[`LICENSE`](https://github.com/lucasacchiricciardi/pythonbots-core/blob/main/LICENSE) and in the
`LICENSE-ADDENDUM` of your order.

## Integrity is detected, never enforced

The core carries a manifest with the sha256 of every file. At start-up, and whenever someone types
`/about`, the bot writes one line saying the version, the licence, whether the files match the
manifest, and the sha256 of the installed package. A modified core **keeps running**: the bot is
yours and must keep working. What changes is support — corrective updates cover the core as it was
delivered.

## Design choices you will notice

- **Declarations, not configuration spread around.** Each command declares what it does, which
  texts it uses and which personal data it keeps. The privacy notice is generated from those
  declarations, so it cannot drift away from what the code does.
- **No secrets in files.** Tokens and keys live in the environment. A missing variable stops the bot
  at start-up and says which one; nothing falls back to a default.
- **One container per role.** The bot and the public documents run in separate containers: the page
  server has no access to the bot's data.
