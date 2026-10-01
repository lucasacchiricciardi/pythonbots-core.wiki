# Updating the core

A corrective update of the core is a **new release of the package**. It reaches your bot as a new
wheel, together with any database migrations it needs.

**Read the release's upgrade note first.** Each version in the
[`CHANGELOG`](https://github.com/lucasacchiricciardi/pythonbots-core/blob/main/CHANGELOG.md) starts
with a line saying what to replace **besides the wheel** — some releases change files in `deploy/`
or the rights handler in `bot/`, and those do not arrive with the wheel. We send the files with the
update. When you skip versions, apply the notes of every version in between.

1. Remove the old wheel from `wheels/` and put the new one there. **Keep exactly one wheel**: the
   Dockerfile installs what it finds, and two versions would fail the build.
2. Update the pin in `pyproject.toml`: `pythonbots-core==X.Y.Z`.
3. Rebuild: `cd deploy && docker compose up -d --build`.
4. Check `/about`: it must show the new version, `manifesto integro`, and the sha256 of the new
   wheel — the same one listed on [PyPI](https://pypi.org/project/pythonbots-core/#files).
5. Check that `https://<your-host>/api/battito` answers 200. Rebuilding recreates the containers, and
   they may get new addresses: a reverse proxy that resolves container names only when it starts
   keeps sending `/api/interactions` to the old one, and Discord can no longer reach the bot while
   the pages still answer. If that happens, reload the proxy.

Your own handlers, texts and templates in `bot/` are not touched by an update. Since 0.1.8 the
rights commands (`/i-miei-dati`, `/cancellami`) and the three launchers in `deploy/` come with the
wheel too: the notes matter for earlier versions and for changes to `deploy/compose.yml`. The changes of each release are in the
[`CHANGELOG`](https://github.com/lucasacchiricciardi/pythonbots-core/blob/main/CHANGELOG.md).
