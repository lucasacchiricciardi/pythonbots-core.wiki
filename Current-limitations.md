# Current limitations

What version 0.1.x does not do yet. Written down so you do not have to discover it.

- **Data access is by equality only.** `dati.righe` filters on equal values; there are no ranges,
  sorting or free SQL. Sort and aggregate in Python.
- **A long copy of a person's data is cut in chat.** Discord messages stop at 2000 characters:
  `/i-miei-dati` shows what fits and says how many rows it left out. A complete copy on request has to
  be handled by the contact in the privacy notice.
- **Commands have no options.** A command is its name only (`/orari`); Discord slash-command options
  are not declared yet.
- **Discord only**, and only through the Interactions Endpoint: the bot answers commands, it does not
  read messages in channels. This is also why it needs no privileged intents.
- **No scheduled tasks.** `prese` and `lavoro` in the declaration are reserved for them and must stay
  empty.

These are the next steps of the core, and they arrive as releases: see [[Updating the core]].
