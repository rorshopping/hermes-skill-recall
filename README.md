# hermes-skill-recall

A **Hermes skill** that turns any topic into a study deck for the **Recall**
spaced-repetition flashcard app, delivered as a one-tap `recall://` deep link.

- Research → synthesize 10–30 flashcards → host a JSON deck on your network →
  hand the user a `recall://import?url=…` link they tap to import.
- Works with whatever messaging platform Hermes is configured to deliver to
  (WhatsApp, Telegram, etc.) — the skill just returns the link.
- **Sign-in note:** Recall gates the import behind being signed into an
  Apple/iCloud account on the device. No full Sign-in-with-Apple needed.

## Status

**Prepared — not yet published to any registry.** See [PUBLISH.md](PUBLISH.md) for
how to publish when ready.

## The skill

- [SKILL.md](SKILL.md) — the skill definition (frontmatter + instructions).
- Configurable via env: `HERMES_DECK_HOST` (**required**, no default — the host
  that serves deck files), `HERMES_DECK_DIR`, `HERMES_DECK_PORT`, and
  `HERMES_DECK_BIND` (server bind address, default `127.0.0.1`).

## Install locally (no publishing required)

From any Hermes install, tap this repo and install the skill:

```bash
hermes skills tap add rorshopping/hermes-skill-recall
hermes skills install recall
# verify it's active
hermes skills list | grep recall
```

Or copy the skill files from this repository — `SKILL.md`, `README.md`,
`PUBLISH.md`, `LICENSE` (everything lives at the repo root; there is no
`recall/` subdirectory in the repo itself) — into
`~/.hermes/skills/<category>/recall/`.

## Packaged archive

No tarball is committed: a binary artifact checked in next to its sources
silently drifts on every edit. Build one at release time instead:

```bash
mkdir -p recall && cp SKILL.md README.md PUBLISH.md LICENSE recall/
tar -czf recall-skill-v1.0.0.tar.gz recall
rm -rf recall
```

Releases package the files under a top-level `recall/` directory so extracting
creates `./recall/…` rather than dropping files into the current directory.
Built archives (`*.tar.gz`) are git-ignored.

## License

[MIT](LICENSE)