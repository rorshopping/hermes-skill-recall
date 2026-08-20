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
- Configurable via env: `HERMES_DECK_DIR`, `HERMES_DECK_PORT`; the serving host
  is set in skill step 4/5 (default `192.168.0.52:8650` — change to your host).

## Install locally (no publishing required)

From any Hermes install, tap this repo and install the skill:

```bash
hermes skills tap add rorshopping/hermes-skill-recall
hermes skills install recall
# verify it's active
hermes skills list | grep recall
```

Or copy the `recall` directory into `~/.hermes/skills/<category>/recall/`.

## Packaged archive

- `recall-skill-v1.0.0.tar.gz` — standalone tarball of the skill for distribution.

## License

[MIT](LICENSE)