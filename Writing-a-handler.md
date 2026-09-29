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
| `risposta.testo(chiave, **valori)` | a reply with the text of that string key |
| `risposta.privata(chiave, **valori)` | a reply only the user sees — **use it for anything about a person's data** |
| `risposta.pulsanti(chiave, opzioni, **valori)` | a reply with buttons; degraded to text where buttons are not available |
| `risposta.file(chiave, nome, contenuto, **valori)` | a reply with a file attached (`contenuto` in bytes); private unless you pass `privata=False`. `messaggio.limite_allegati` says how large it may be, `0` when the platform does not say |

Values fill the placeholders of the text: with `punti.totale: "You have {quanti} points."`,
`risposta.privata("punti.totale", quanti=3)` says *You have 3 points.* A placeholder without a value
is an error that names the key and the placeholder. Without values the text is used as it is, braces
included.

Handlers never see Discord objects, and never send anything themselves. This is what lets the same
handler run on another platform when an adapter for it exists.

## Storing data

A handler that keeps data asks for it with a third parameter:

```python
def gestisci(messaggio, risposta, dati):
```

Handlers with two parameters do not change. Three things go together:

1. **A migration** in `bot/migrations/`, numbered: `001_punti.sql`. It runs once, at start-up, after
   the core's own. Use plain types (`INTEGER`, `TEXT`, `VARCHAR(n)`, `NUMERIC(p,s)`).
2. **The table is named after the handler**: `punti`, or `punti_something`. A handler reaches only
   its own tables; any other name raises `PermissionError`.
3. **Every column is declared** in `dati_memorizzati`. A column that identifies a person is called
   `persona` and has `da_api: True`. This is how `/i-miei-dati` and `/cancellami` find it.

`bot/migrations/001_punti.sql`:

```sql
CREATE TABLE punti (persona TEXT NOT NULL, quanti INTEGER NOT NULL);
```

`bot/handlers/punti.py`:

```python
DICHIARAZIONE = {
    "nome": "punti",
    "piattaforme": ["discord"],
    "trigger": ["/punto", "/totale"],
    "permessi": [],
    "input_esterni": [],
    "dati_memorizzati": [
        {"campo": "persona", "contiene": "Discord identifier", "conservato": "until deleted", "da_api": True},
        {"campo": "quanti", "contiene": "points", "conservato": "until deleted", "da_api": False},
    ],
    "chiavi_stringhe": ["punti.totale"],
    "prese": [],
    "lavoro": False,
}


def gestisci(messaggio, risposta, dati):
    if messaggio.comando == "/punto":
        dati.scrivi("punti", persona=messaggio.mittente, quanti=1)
    totale = sum(r["quanti"] for r in dati.righe("punti", persona=messaggio.mittente))
    risposta.privata("punti.totale", quanti=totale)
```

| method | effect |
|---|---|
| `dati.scrivi(tabella, **valori)` | inserts a row |
| `dati.righe(tabella, **filtri)` | the rows where every filter is equal, as dictionaries |
| `dati.aggiorna(tabella, dove, **valori)` | updates the rows matching `dove` (a dictionary); returns how many |
| `dati.cancella(tabella, **filtri)` | deletes the matching rows, at least one filter; returns how many |

Fields declared `da_api: True` are pseudonymised when written **and** when used as a filter, so
`righe("punti", persona=messaggio.mittente)` finds the rows while the database never holds the
Discord identifier. Each write is committed at once.

You do not write anything for the users' rights: `/i-miei-dati` shows every row with their
`persona`, in every declared table, and `/cancellami` deletes them. Both act only on the person who
sent the command.

To try a handler that stores data without Discord, give the fake adapter a database with the
migrations applied:

```python
from pythonbots_core.adapters.finto import FintoChiamato
from pythonbots_core.deposito import Deposito, avvia

avvia(albero, db)                       # albero: the project folder; db: a file path
bot = FintoChiamato(deposito=Deposito(db))
```

Without `deposito`, the fake adapter uses an empty in-memory database. `PB_CHIAVE_DATI` must be set
in the environment as soon as a handler writes a `da_api` field.

### When two commands write at once

The database accepts one writer at a time. If another command is writing, a write waits up to
**2 seconds**; after that the handler stops, and the user gets a private reply asking to try again
(`core.occupato`, see [[Strings and languages]]). This keeps the answer inside Discord's three
seconds.

Each write is committed as soon as it is made, so **writes done before that point stay**. A handler
that writes two related rows can be stopped between the first and the second. Prefer one write per
command; if you need two, put last the one that can be missing without harm.

Reads do not wait for writers.

## Rules worth knowing

- **Reply within three seconds.** Discord gives up after three seconds and shows the user an error.
- **Private by default for personal data.** A reply that shows someone's data in a public channel
  shows it to everyone.
- **Every sentence is a string key.** Texts in the code cannot be translated or corrected without a
  release; texts in `bot/strings/` can. See [[Strings and languages]].
- Files starting with `_` in `bot/handlers/` are ignored: use them for shared helpers.
