---
name: recall
description: >-
  Generate a Recall flashcard deck for any topic and deliver a one-tap
  recall:// deep link that imports it into the Recall spaced-repetition app on
  the user's iPhone/iPad (or iOS simulator). Use when the user asks to create
  flashcards / study cards / a deck for topic X, or to send cards to Recall.
version: 1.0.0
license: MIT
source: https://github.com/rorshopping/hermes-skill-recall
---

# Recall deck creation (Hermes → Recall bridge)

Turn any topic into a study deck that appears in the **Recall** app with one tap.
Hermes researches the topic, writes a deck file, serves it over HTTP on the local
network, and hands back a `recall://import?url=...` link the user taps to import.

> **Configure me first.** Recall imports by pulling JSON off a host your device can
> reach over the local network. This skill requires `HERMES_DECK_HOST` to be set in
> the environment (there is **no default**): export it to the hostname/IP that
> serves your deck files before running any step (see step 3).

## Contract (mandatory JSON shape)

Every deck must be valid Recall import JSON — nothing extra, no prose around it:

```json
{
  "deck": "Topic name",
  "cards": [
    { "front": "Question or term", "back": "Answer or definition",
      "hint": "optional clue", "tags": "optional, comma separated" }
  ]
}
```

Rules:
- **10–30 cards** (fewer is fine for a focused topic; never more than ~30).
- front = question/term, back = answer/definition, kept short and clear.
- hint — a small clue (optional; omit or empty string is fine).
- tags — comma-separated, optional.
- Only the JSON, no surrounding text.

## Do this on a request

> Run every shell snippet below in a **single shell session** (or carry the values
> between steps yourself): later steps reuse variables (`$TOPIC`, `$HOST`,
> `$DECK_DIR`, `$TS`, `$SLUG`, `$PORT`) that earlier snippets set. In a fresh
> shell those variables would be empty.

1. **Research.** Use web search (a couple of queries) to ground the cards. That's
   the point of doing this with Hermes instead of typing.
2. **Synthesize.** Pick the 10–30 most useful, factually-sound flashcards. Choose
   concrete, testable facts (dates, terms, numbers) over fluffy statements.
3. **Build the deck file.** Write the JSON to the serving directory with a unique
   token name:

   ```bash
   TOPIC="<user topic>"         # <-- the topic from the user's request
   if [ -z "$HERMES_DECK_HOST" ]; then
     echo "ERROR: HERMES_DECK_HOST is not set." >&2
     echo "Export it to the host that will serve your decks, e.g.:" >&2
     echo "  export HERMES_DECK_HOST=<your-host-ip-or-name>" >&2
     exit 1
   fi
   HOST="$HERMES_DECK_HOST"     # required env var, no default
   DECK_DIR="${HERMES_DECK_DIR:-$HOME/.hermes/decks}"
   TS=$(date +%s)
   SLUG=$(echo "$TOPIC" | tr '[:upper:]' '[:lower:]' | tr -sc 'a-z0-9' '-')
   mkdir -p "$DECK_DIR"
   cat > "$DECK_DIR/${SLUG}-${TS}.json" <<'JSON'
   { ...deck json... }
   JSON
   ```

4. **Verify the file serves** over HTTP. If `$DECK_DIR` is not already served, start
   a tiny static server on it (e.g. on port 8650):

   ```bash
   PORT="${HERMES_DECK_PORT:-8650}"
   BIND="${HERMES_DECK_BIND:-127.0.0.1}"   # loopback by default; see trust note
   ( cd "$DECK_DIR" && python3 -m http.server "$PORT" --bind "$BIND" >/dev/null 2>&1 & )
   ```

   > **Trust note:** `python3 -m http.server` has no authentication and no TLS.
   > The default `127.0.0.1` bind means only this machine can fetch decks. For
   > the phone to pull the file directly you must expose a LAN interface
   > (`export HERMES_DECK_BIND=0.0.0.0`, or that interface's IP) — doing so serves
   > `$DECK_DIR` unauthenticated to everyone on that network: they can read decks
   > or tamper with the JSON before import (deck-content injection). Only widen
   > the bind on a network you trust.

5. **Construct the deep link** — URL-encode the full URL, then prefix it:

   ```bash
   FILE=$(basename "$DECK_DIR/$SLUG-$TS.json")
   DECK_URL="http://${HOST}:${PORT}/${FILE}"
   ENC=$(python3 -c "import urllib.parse,sys;print(urllib.parse.quote(sys.argv[1],safe=''))" "$DECK_URL")
   echo "recall://import?url=${ENC}"
   ```

6. **Deliver.** Output the resulting `recall://import?url=...` link as your final
   message. Hermes relays it to whichever messaging platform this user has
   configured (WhatsApp, Telegram, etc.) — just return the link plainly, plus a
   one-liner: "Tap this link on your iPhone/iPad to import the deck." Do not dump
   the full JSON as the primary output; the link is the deliverable.

## Validation (optional)

This skill does **not** bundle Recall's generator/validator — `generate-deck.mts`
ships with the Recall app, not this repo — so there is no default validation
command. To validate against the app's own parser, point `HERMES_RECALL_GENERATOR`
at that script's absolute path; if it is unset (the common case for anyone who
installed only this skill), skip validation and rely on the JSON contract above.

```bash
DECK="$DECK_DIR/${SLUG}-${TS}.json"
if [ -n "$HERMES_RECALL_GENERATOR" ] && [ -f "$HERMES_RECALL_GENERATOR" ]; then
  node --experimental-strip-types "$HERMES_RECALL_GENERATOR" \
    --in "$DECK" --out "$DECK.tmp" '--deck' "$TOPIC" --json \
    && mv "$DECK.tmp" "$DECK"   # temp output first, then replace: never clobber input
else
  echo "Validation skipped: HERMES_RECALL_GENERATOR is not set."
fi
```

## Notes / gotchas

- **Apple ID is NOT needed to *move the data*.** The bridge is a deep link + HTTP
  pull. But Recall gates the link-import behind **being signed into an Apple/iCloud
  account** on the device (a light "is the user real" check, not a full Sign-in).
  So tell the user: "Make sure you're signed into iCloud on the iPhone, then tap
  the link." Signing in to iCloud *in-app* controls Recall's separate iCloud sync.
- **Real device:** the phone must be on the same LAN/Wi-Fi as `HOST` to fetch the
  file. Recall already allows local-network HTTP.
- **Don't invent deck/card IDs, ease, intervals** — the app assigns those. Only the
  `deck` and `cards[].{front,back,hint,tags}` fields are used.
- If the user only wants the JSON (not the link), print the JSON itself.