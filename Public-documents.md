# Public documents

Discord asks every application for a public **privacy policy** and, for some features, public
**terms of service**. The bot publishes both on its own host, so you do not need a website.

## Privacy notice — `/informativa`

Generated from the handlers' declarations and from the data controller in `ordine.yaml`. It says
what the bot keeps, why, for how long, and how a user exercises their rights. Because it is
generated, it changes when the code changes: add a handler that keeps data and the notice lists it
at the next build.

## Terms of service — `/termini`

The terms are **yours**: they regulate the relation between you, who run the bot, and its users.
The delivery includes a template in `bot/documenti/termini.md`, filled at build time with your order
data. **It is a draft**: it starts with a notice saying so, and it must be reviewed and adapted by
your lawyer, who edits the file directly. Remove the draft notice once the text is final.

The template can use these placeholders: `{bot}`, `{contatto}`, `{informativa}`, `{titolare_nome}`,
`{titolare_indirizzo}`, `{titolare_email}`. An unknown placeholder stops the build and is named, so a
half-filled document is never published.

## Publishing them elsewhere

Set `documenti: {informativa: false}` or `documenti: {termini: false}` in `ordine.yaml`: the page is
not generated and not listed, and you enter your own URL in the Developer Portal.
