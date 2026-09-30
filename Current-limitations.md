# Current limitations

What version 0.1.x does not do yet. Written down so you do not have to discover it.

- **Data access is by equality only.** `dati.righe` filters on equal values; there are no ranges,
  sorting or free SQL. Sort and aggregate in Python.
- **The download link checks the link, not the person.** When a copy of someone's data is larger than
  a Discord attachment, `/i-miei-dati` sends a one-time link that expires after 15 minutes. Whoever
  holds the link can use it, once. Without `PB_URL_PUBBLICO` there is no link, and the bot points to
  the contact in the privacy notice.
- **Options are flat.** A command takes options of four types (text, integer, yes/no, user); there are no
  sub-commands, choice lists or autocomplete yet.
- **Discord only**, and only through the Interactions Endpoint: the bot answers commands, it does not
  read messages in channels. This is also why it needs no privileged intents.
- **Scheduled jobs write text to a channel, and nothing else.** No private messages, buttons or files
  from a job; and a missed occurrence is recovered only on the same day.
- **`prese` is reserved** for integrations with external services, and must stay empty.

These are the next steps of the core, and they arrive as releases: see [[Updating the core]].
