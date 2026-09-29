# Delivered project layout

A delivery is a zip file. Unpacked, it looks like this:

```
your-bot/
  wheels/                  the core, as a Python wheel: installed by the containers, not edited
  pyproject.toml           your project; pins the core version: pythonbots-core==X.Y.Z
  LICENSE-ADDENDUM         your order: licensee, core version, fingerprints, update dates
  bot/                     YOURS
    handlers/              one file per feature — see "Writing a handler"
    strings/               every sentence the bot says, per language
    documenti/termini.md   the terms of service template — a draft for your lawyer
    config.yaml
  deploy/                  YOURS: Docker Compose, Dockerfiles, the endpoint
    .env.example           the environment variables, with explanations
    compose.yml
  README.md                how to start the bot, step by step
  SCOPE.md                 what the order includes, and what counts as a bug
  INPUTS.md                what the bot takes in, generated from the declarations
  INFORMATIVA.md           the privacy notice, generated from the declarations
  consegna.bundle          the git history of your bot: `git clone consegna.bundle`
```

## Yours, and the core

Everything except `wheels/` is yours. The core is installed inside the container from the wheel in
`wheels/`, and `pyproject.toml` pins its version. You do not edit the core; you extend the bot
around it.

## Files you create

Three files are never in the zip, because they hold your data or your secrets:

- `deploy/.env` — copied from `deploy/.env.example` and filled in;
- `ordine.yaml` — the order data used to generate the public documents;
- `deploy/data/` — the data volume.

## Checking what you run

The line the bot writes at start-up — and repeats on `/about` — contains the core version, the
manifest fingerprint and the sha256 of the installed wheel. The same figures are written in
`LICENSE-ADDENDUM`, and the wheel's sha256 is the one published on
[PyPI](https://pypi.org/project/pythonbots-core/#files).
