# Strings and languages

Every sentence the bot says to a user lives in `bot/strings/<language>.yaml`, as `key: text`.

```yaml
orari.risposta: "Siamo aperti dal lunedì al venerdì, dalle 9 alle 18."
```

- The language is chosen with the environment variable `LINGUA` (default `it`): the bot reads
  `bot/strings/<LINGUA>.yaml`.
- A handler lists every key it uses in `chiavi_stringhe`. At start-up the bot checks that each
  declared key has a text, and **refuses to start** if one is missing, naming it — so a missing
  translation is found by you, not by a user.
- The core has sentences of its own, including those of the rights commands. You can override them
  by writing the same key in your file: your texts win.

  | key | when it is said |
  |---|---|
  | `core.comando-sconosciuto` | a command no handler answers |
  | `core.occupato` | another command is writing and this one could not wait longer |
  | `core.copia-titolo` | title of the page behind the one-time download link |
  | `core.copia-spiegazione` | that page's explanation, above the download button |
  | `core.copia-pulsante` | the download button |
  | `core.copia-non-valida` | the page shown for a used, expired or unknown link |
  | `diritti.copia` | `/i-miei-dati`, with the attached copy; `{riassunto}` is the rows per table |
  | `diritti.copia-link` | `/i-miei-dati` when the copy is too large for an attachment; `{link}` is the one-time link |
  | `diritti.copia-troppo-grande` | `/i-miei-dati` when the copy is too large and there is no public address |
  | `diritti.nulla-da-mostrare` | `/i-miei-dati` when the bot keeps nothing on the person |
  | `diritti.cancellato` | `/cancellami` after deleting; `{quante}` is the rows removed |
  | `diritti.nulla-da-cancellare` | `/cancellami` when there was nothing to delete |
- The `/about` reply does **not** go through strings: it reports facts (version, integrity,
  fingerprints) and cannot be reworded.

Multi-line texts use the YAML block form:

```yaml
orari.dettaglio: |
  Siamo aperti dal lunedì al venerdì.
  Il sabato solo su appuntamento.
```
