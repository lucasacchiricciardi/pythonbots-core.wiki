# Updating the core

A corrective update of the core is a **new release of the package**. It reaches your bot as a new
wheel, together with any database migrations it needs.

1. Remove the old wheel from `wheels/` and put the new one there. **Keep exactly one wheel**: the
   Dockerfile installs what it finds, and two versions would fail the build.
2. Update the pin in `pyproject.toml`: `pythonbots-core==X.Y.Z`.
3. Rebuild: `cd deploy && docker compose up -d --build`.
4. Check `/about`: it must show the new version, `manifesto integro`, and the sha256 of the new
   wheel — the same one listed on [PyPI](https://pypi.org/project/pythonbots-core/#files).

Your `bot/` folder is not touched by an update: your handlers, texts and templates stay as they
are. The changes of each release are in the
[`CHANGELOG`](https://github.com/lucasacchiricciardi/pythonbots-core/blob/main/CHANGELOG.md).
