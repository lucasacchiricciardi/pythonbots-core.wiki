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
cd deploy && docker compose exec lavori python3 deploy/registra_comandi.py
```

## The declaration

`DICHIARAZIONE` is a dictionary with these nine keys — no more, no fewer — plus `opzioni` when a
command takes options (see [Command options](#command-options)).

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

### Command options

A command can take options, which Discord shows as fields to fill in (`/nota testo:… urgente:…`).
Declare them per command in `opzioni`, and read them with `messaggio.opzione(nome)`:

```python
    "chiavi_stringhe": ["nota.fatto", "nota.opzione-testo", "nota.opzione-urgente"],
    "opzioni": {"/nota": [
        {"nome": "testo", "tipo": "testo", "obbligatoria": True, "descrizione": "nota.opzione-testo"},
        {"nome": "urgente", "tipo": "booleano", "obbligatoria": False, "descrizione": "nota.opzione-urgente"},
    ]},
```

```python
def gestisci(messaggio, risposta):
    testo = messaggio.opzione("testo")
    urgente = messaggio.opzione("urgente", False)     # the second value is used when the user left it out
```

- `tipo` is one of `testo`, `intero`, `booleano`, `utente`. An `utente` option gives the user's
  identifier: if you store it, declare that field with `da_api: True`.
- `nome`: lowercase letters, digits, `_` and `-`, up to 32 characters. At most 25 options per command,
  and the required ones come first — Discord's rules, checked before registering.
- `descrizione` is a **string key**, listed in `chiavi_stringhe`: Discord shows it next to the field,
  so it is a sentence like any other. At most 100 characters.
- After changing options, register the commands again.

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
| `opzioni` | the command's options; read one with `messaggio.opzione(nome, predefinito)` |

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

## Scheduled jobs

A handler can also work on a schedule, with nobody typing a command: a weekly summary, a reminder, a
periodic clean-up. Declare the schedule and write a `lavora` function next to `gestisci`:

```python
    "lavoro": True,
    "programma": [
        {"nome": "riepilogo", "alle": "09:00", "giorni": ["lun"], "canale": "annunci"},
        {"nome": "pulizia", "ogni_minuti": 60},
    ],
```

```python
def lavora(nome, risposta, dati):
    if nome == "riepilogo":
        risposta.testo("avvisi.riepilogo")
    elif nome == "pulizia":
        dati.cancella("avvisi", scaduto=1)
```

- Each job has a `nome` and **exactly one** of `ogni_minuti` (every N minutes, 1 to 10080) or `alle`
  (at `HH:MM`, every day, or only on `giorni` among `lun mar mer gio ven sab dom`).
- `alle` uses the time zone set in `bot/config.yaml` (see [[Configuration and deployment]]). Without
  it the jobs process does not start: falling back to UTC would move a reminder by an hour or two.
- A job may **only write text to a channel**, with `risposta.testo`. It names the channel (`canale`);
  the channel id is in `bot/config.yaml`. Private replies, buttons and files are refused: nobody sent
  a command, so there is nobody to reply to.
- Mentions in a job's text do not notify anyone: `@everyone` is sent as plain text.
- A job whose time has passed while the bot was down runs **once** when it comes back, on the same
  day; occurrences of earlier days are skipped.
- A job that raises does not stop the others; it is tried again after 5 minutes.
- To post in a channel, the bot must be **in the server**, with permission to send messages in that
  channel. Declare it in `permessi`, for example `["inviare messaggi"]`.
- `lavoro: True` is required when there is a `programma`.

## Rules worth knowing

- **Reply within three seconds.** Discord gives up after three seconds and shows the user an error.
- **Private by default for personal data.** A reply that shows someone's data in a public channel
  shows it to everyone.
- **Every sentence is a string key.** Texts in the code cannot be translated or corrected without a
  release; texts in `bot/strings/` can. See [[Strings and languages]].
- Files starting with `_` in `bot/handlers/` are ignored: use them for shared helpers.
