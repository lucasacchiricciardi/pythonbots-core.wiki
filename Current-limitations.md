# Current limitations

What version 0.1.x does not do yet. Written down so you do not have to discover it.

- **Data access is by equality only.** `dati.righe` filters on equal values; there are no ranges,
  sorting or free SQL. Sort and aggregate in Python.
- **The download link checks the link, not the person.** When a copy of someone's data is larger than
  a Discord attachment, `/i-miei-dati` sends a one-time link that expires after 15 minutes. Whoever
  holds the link can use it, once. Without `PB_URL_PUBBLICO` there is no link, and the bot points to
  the contact in the privacy notice.
- **Commands have no options.** A command is its name only (`/orari`); Discord slash-command options
  are not declared yet.
- **Discord only**, and only through the Interactions Endpoint: the bot answers commands, it does not
  read messages in channels. This is also why it needs no privileged intents.
- **No scheduled tasks.** `prese` and `lavoro` in the declaration are reserved for them and must stay
  empty.

These are the next steps of the core, and they arrive as releases: see [[Updating the core]].
