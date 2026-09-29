# Current limitations

What version 0.1.x does not do yet. Written down so you do not have to discover it.

- **Handlers cannot store data yet.** A handler receives the message and the reply, and nothing else:
  there is no supported way to reach the database from `gestisci`. The storage layer exists in the
  core and is tested, but it is not yet wired to handlers. Until it is, bots are made of commands
  that answer without keeping state.
- **Commands have no options.** A command is its name only (`/orari`); Discord slash-command options
  are not declared yet.
- **Discord only**, and only through the Interactions Endpoint: the bot answers commands, it does not
  read messages in channels. This is also why it needs no privileged intents.
- **No scheduled tasks.** `prese` and `lavoro` in the declaration are reserved for them and must stay
  empty.

These are the next steps of the core, and they arrive as releases: see [[Updating the core]].
