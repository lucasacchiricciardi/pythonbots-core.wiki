# Writing a handler

A handler is **one file** in `bot/handlers/`. Adding a feature means adding a file; nothing else in
the project changes. The bot finds handlers by reading their declarations when it starts.

## A complete example

`bot/handlers/orari.py`:

```python
DICHIARAZIONE = {
    "nome": "orari",
    "piattaforme": ["discord"],
    "trigger": ["/orari"],
    "permessi": [],
    "input_esterni": [],
    "dati_memorizzati": [],
    "chiavi_stringhe": ["orari.risposta"],
    "prese": [],
    "lavoro": False,
}


def gestisci(messaggio, risposta):
    risposta.testo("orari.risposta")
```

and in `bot/strings/it.yaml`:

```yaml
orari.risposta: "Siamo aperti dal lunedì al venerdì, dalle 9 alle 18."
```

Then register the commands with Discord (step 7 of the delivered README):

```sh
cd deploy && docker compose up -d --build
cd deploy && docker compose exec bot python3 deploy/registra_comandi.py
```

## The declaration

`DICHIARAZIONE` is a dictionary with exactly these nine keys — no more, no fewer.

| key | type | meaning |
|---|---|---|
| `nome` | string | the handler's name: lowercase letters, digits, underscores |
| `piattaforme` | list, not empty | `["discord"]` |
| `trigger` | list, not empty | the commands, with the slash: `["/orari"]` |
| `permessi` | list | Discord permissions the handler needs; `[]` for plain commands |
| `input_esterni` | list | external services it reads from, if any |
| `dati_memorizzati` | list | the personal data it keeps — see below |
| `chiavi_stringhe` | list | every string key it uses; checked at start-up |
| `prese` | list | reserved for scheduled tasks; `[]` |
| `lavoro` | bool | reserved for background work; `False` |

Each entry of `dati_memorizzati` has four keys: `campo` (the field), `contiene` (what it holds, in
plain words), `conservato` (for how long) and `da_api` (`True` if the value comes from Discord —
such values are pseudonymised before they are stored). These entries become the privacy notice.

The declarations are checked twice. At delivery, a handler with a missing or unknown key is refused
before the bot is packaged. At start-up, a declared string key without a text stops the bot and is
named — see [[Strings and languages]].

## The function

`gestisci(messaggio, risposta)` is called once per command.

`messaggio` — what arrived. It is read-only.

| field | meaning |
|---|---|
| `comando` | the command, e.g. `/orari` |
| `testo` | the text of the message, when there is one |
| `mittente` | an identifier of the user |
| `conversazione` | an identifier of the channel |
| `allegati` | attachments, when there are any |

`risposta` — what you want to say. You record intentions; the core turns them into Discord replies.

| method | effect |
|---|---|
| `risposta.testo(chiave)` | a reply with the text of that string key |
| `risposta.privata(chiave)` | a reply only the user sees — **use it for anything about a person's data** |
| `risposta.pulsanti(chiave, opzioni)` | a reply with buttons; degraded to text where buttons are not available |

Handlers never see Discord objects, and never send anything themselves. This is what lets the same
handler run on another platform when an adapter for it exists.

## Rules worth knowing

- **Reply within three seconds.** Discord gives up after three seconds and shows the user an error.
- **Private by default for personal data.** A reply that shows someone's data in a public channel
  shows it to everyone.
- **Every sentence is a string key.** Texts in the code cannot be translated or corrected without a
  release; texts in `bot/strings/` can. See [[Strings and languages]].
- Files starting with `_` in `bot/handlers/` are ignored: use them for shared helpers.
