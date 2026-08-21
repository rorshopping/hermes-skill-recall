# AUTOMATED_FIXES.md — hermes-skill-recall

Ledger of fixes applied in response to the automated review dated 2026-08-21
(`issues/hermes-skill-recall.md`). All 8 findings addressed: **7 FIXED, 1 FIXED
(with logged assumption), 0 PARTIAL, 0 SKIPPED.** No network calls, no git write
operations, tarball not regenerated.

| # | Severity | Finding | Status |
|---|----------|---------|--------|
| 1 | Medium | Hardcoded home-LAN host `192.168.0.52` | FIXED |
| 2 | Medium | Unauthenticated HTTP server bound to 0.0.0.0 | FIXED |
| 3 | Medium | Validation step references script not in repo; `--in`/`--out` same-file overwrite | FIXED |
| 4 | Low | Install instructions don't match actual layout | FIXED |
| 5 | Low | `$TOPIC` used but never defined | FIXED |
| 6 | Low | Shell variables assumed to persist across steps | FIXED |
| 7 | Low | Binary tarball committed alongside identical sources | FIXED (untrack manifest emitted; local file kept) |
| 8 | Low | License copyright holder unclear | FIXED (assumption logged below) |

## Per-finding detail

### #1 — FIXED: required `HERMES_DECK_HOST`, no default
- `SKILL.md` step 3 snippet now reads `HOST="$HERMES_DECK_HOST"` guarded by an
  explicit check that fails with a clear multi-line error (`ERROR:
  HERMES_DECK_HOST is not set.` + example `export HERMES_DECK_HOST=<...>`) and
  `exit 1` when unset. No default value anywhere.
- Intro "Configure me first" note rewritten to describe the required env var.
- `README.md` env list updated (`HERMES_DECK_HOST` marked **required**, no
  default); the stale `192.168.0.52:8650` mention removed.
- `PUBLISH.md` checklist item reworded to reference the required env var.

### #2 — FIXED: loopback bind by default, configurable, trust caveat documented
- Server command is now `python3 -m http.server "$PORT" --bind "$BIND"` with
  `BIND="${HERMES_DECK_BIND:-127.0.0.1}"`.
- Added a **Trust note** after step 4: no auth/TLS; `127.0.0.1` limits fetches to
  the local machine; widening via `HERMES_DECK_BIND=0.0.0.0` exposes `$DECK_DIR`
  unauthenticated to the whole LAN (deck reads and JSON tampering / deck-content
  injection) — only on a trusted network.

### #3 — FIXED: validation made configurable; overwrite fixed
- Removed the unresolvable `node --experimental-strip-types
  scripts/generate-deck.mts ...` default invocation. The Validation section now
  states the generator ships with the Recall app, not this repo, and gates the
  check on `HERMES_RECALL_GENERATOR` (absolute path, existence-tested); it prints
  "Validation skipped" when unset.
- Same-file overwrite fixed: output goes to `"${DECK}.tmp"` and replaces the
  input only on success (`&& mv "$DECK.tmp" "$DECK"`).

### #4 — FIXED: install/packaging docs match reality
- `README.md`: "copy the `recall` directory" replaced with the actual layout —
  copy `SKILL.md`, `README.md`, `PUBLISH.md`, `LICENSE` from the repo root into
  `~/.hermes/skills/<category>/recall/` (explicitly noting there is no `recall/`
  subdirectory in the repo).
- Packaging under a top-level `recall/` documented for future releases in both
  `README.md` ("Packaged archive") and `PUBLISH.md` Option B (`mkdir -p recall &&
  cp ... && tar -czf recall-skill-v1.0.0.tar.gz recall && rm -rf recall`) so
  extraction creates `./recall/…` instead of splattering into the CWD.

### #5 — FIXED: `TOPIC` defined
- Step 3 snippet starts with `TOPIC="<user topic>"   # <-- the topic from the
  user's request`.

### #6 — FIXED: single-shell-session requirement noted
- Blockquote added at the top of "Do this on a request": run every shell snippet
  in a single shell session (or carry values across steps), listing the shared
  variables (`$TOPIC`, `$HOST`, `$DECK_DIR`, `$TS`, `$SLUG`, `$PORT`).

### #7 — FIXED: tarball untracked, not rebuilt
- Constraint honored: the local `recall-skill-v1.0.0.tar.gz` was kept byte-for-byte
  and NOT regenerated.
- New `.gitignore` ignores `recall-skill-v1.0.0.tar.gz` (and `*.tar.gz`).
- Untrack manifest written to
  `C:\Users\Richard\AppData\Local\Temp\repo-review\fixmeta\hermes-skill-recall.json`
  as `{"untrack": ["recall-skill-v1.0.0.tar.gz"]}` for the orchestrator to apply
  (actual `git rm --cached` left to the caller per no-git-write constraint).
- Docs updated so nothing references a committed tarball anymore (`README.md`
  archive section explains build-at-release-time; `PUBLISH.md` closing note no
  longer says "(and the tarball)" is stored publicly).

### #8 — FIXED: license holder set to repo owner (assumption logged)
- `LICENSE` line 3 changed from "Copyright (c) 2026 Recall Labs" to
  **"Copyright (c) 2026 rorshopping"**, matching the GitHub owner used by the
  `license: MIT` frontmatter and `source:` URL.
- **Logged assumption:** the review could not confirm the intended legal entity;
  we assumed the repo owner handle `rorshopping` is the copyright holder. If a
  legal entity name exists (e.g. "Recall Labs"), replace this line accordingly.

## Files touched
- `SKILL.md` — findings 1, 2, 3, 5, 6
- `README.md` — findings 1, 4, 7
- `PUBLISH.md` — findings 1 (checklist wording), 4, 7 (closing note)
- `LICENSE` — finding 8
- `.gitignore` — new file, finding 7
- `AUTOMATED_FIXES.md` — this ledger
