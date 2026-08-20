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
> reach over the local network. This skill's `HOST` below is the author's home Pi;
> set it to the host that serves your deck files (see step 4/5).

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

1. **Research.** Use web search (a couple of queries) to ground the cards. That's
   the point of doing this with Hermes instead of typing.
2. **Synthesize.** Pick the 10–30 most useful, factually-sound flashcards. Choose
   concrete, testable facts (dates, terms, numbers) over fluffy statements.
3. **Build the deck file.** Write the JSON to the serving directory with a unique
   token name:

   ```bash
   HOST="192.168.0.52"          # <-- your deck serving host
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
   ( cd "$DECK_DIR" && python3 -m http.server "$PORT" --bind 0.0.0.0 >/dev/null 2>&1 & ) 
   ```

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

If you want the deck checked against the app's own parser before delivery, use the
generator that ships next to the Recall app:

```bash
node --experimental-strip-types scripts/generate-deck.mts --in deck.json --out deck.json '--deck' "$TOPIC" --json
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