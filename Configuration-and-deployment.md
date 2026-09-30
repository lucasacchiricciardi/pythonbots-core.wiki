# Configuration and deployment

The delivered `README.md` walks through the first start in nine steps. This page is the reference.

## Environment — `deploy/.env`

| variable | required | meaning |
|---|---|---|
| `DISCORD_BOT_TOKEN` | to register commands and for scheduled jobs | the bot token; only the `lavori` container receives it |
| `DISCORD_APPLICATION_ID` | to register commands | your application's id |
| `DISCORD_PUBLIC_KEY` | yes | verifies that requests come from Discord |
| `PB_CHIAVE_DATI` | yes | the key used to pseudonymise identifiers — **keep it in your backup, apart from the data** |
| `PB_ISTANZA` | yes | this bot's name on the machine; names the containers |
| `PORTA` | no | the port inside the container, default `8080` |
| `LINGUA` | no | the strings file to use, default `it` |
| `PB_URL_PUBBLICO` | no | the bot's public address, `https://host` only; the base of the one-time links for copies larger than a Discord attachment. Without it, those users are pointed to your contact |

There are no defaults for the required variables: a missing one stops the bot at start-up and names
it. The token is used by `registra_comandi.py` and by the scheduled jobs, both in the `lavori`
container. The endpoint that faces the internet does not receive it: `compose.yml` empties it for the
`bot` service, and the endpoint refuses to start if it finds it.

## Order file — `ordine.yaml`

Holds the data of your order, used to generate the public documents: order reference, licensee,
bot name, contact for data requests, privacy notice URL, Developer Team id, application id, and the
data controller (`titolare`). The delivered README contains a complete example.

An optional section chooses which public documents the bot generates:

```yaml
documenti:
  informativa: true   # false if you publish your privacy notice elsewhere
  termini: true       # false if you publish your terms elsewhere
```

## Containers

`deploy/compose.yml` starts three containers:

- `pythonbots-<PB_ISTANZA>` — the bot. It answers Discord on `/api/interactions` and reports its
  heartbeat on `/api/battito`.
- `pythonbots-<PB_ISTANZA>-documenti` — the public pages: index, privacy notice, terms, support. The
  pages are generated when the image is built, from your handlers and your order.
- `pythonbots-<PB_ISTANZA>-lavori` — the scheduled jobs. It uses the bot's image and data, calls
  Discord with the bot token, and receives nothing. Without jobs it stays idle. The last successful
  run of each job appears in `/api/battito`, under `lavori`.

None publishes a port on the host: put a reverse proxy in front of them, on the network named in
`compose.yml`, with `/api` going to the bot and everything else to the documents container.

## Scheduled jobs — `bot/config.yaml`

Only when a handler declares a `programma`:

```yaml
lavori:
  fuso_orario: Europe/Rome
  canali:
    annunci: "123456789012345678"
```

The channel name is the one the handler declares; the id is yours (in Discord, right-click the
channel → *Copy Channel ID*, with developer mode on). Keep the quotes: it is text, not a number. A
missing id or time zone stops the jobs container at start-up and names what is missing.

## Data and backups

The bot keeps its data in `deploy/data/bot.db`, an SQLite database. It runs in WAL mode, so recent
writes live in `bot.db-wal` next to it: **back up the whole `deploy/data/` folder**, never `bot.db`
alone. For a consistent copy, stop the bot first, or copy with `sqlite3 bot.db ".backup copy.db"`.
Keep `PB_CHIAVE_DATI` in the backup too, but apart from the data.

## Developer Portal

| field | value |
|---|---|
| Interactions Endpoint URL | `https://<your-host>/api/interactions` |
| Privacy Policy URL | `https://<your-host>/informativa`, or your own |
| Terms of Service URL | `https://<your-host>/termini`, or your own |

No privileged gateway intents are needed.

## Checking it works

- `/about` in Discord, or the first log line: version, licence, `manifesto integro`, fingerprints.
- `https://<your-host>/api/battito` shows the heartbeat: requests received, succeeded, failed.
