# How to publish this skill (do this later, not now)

This skill is **prepared but not published**. Publishing is a deliberate, visible
act — you share it with the wider Hermes community or submit it to a registry.
Nothing here has been pushed to a skill registry yet.

There are two good ways to make this skill publicly installable once you're ready.

---

## Option A — Publish to the Hermes skill GitHub registry (recommended)

`hermes skills publish` for GitHub works by forking a target skills repo, writing
the skill into it, and opening a **pull request** against that repo. When the PR
is merged, the skill is in the registry and discoverable via `hermes skills
search` / `browse`.

**Prereqs:**
- Hermes installed (`hermes skills --help`).
- GitHub auth with `repo` scope (e.g. `gh auth login`, or a PAT).

**Steps:**
```bash
# 1) Validate/audit your copy first
hermes skills check ~/hermes-skill-recall/SKILL.md

# 2) Publish to a well-known skills repo, e.g. openai/skills or the Hermes
#    community skills repo. This opens a PR (does NOT auto-merge).
hermes skills publish ~/hermes-skill-recall --to github --repo openai/skills

# 3) Go to the opened PR, review, and merge it.
```

After the merge, anyone can install it:
```bash
hermes skills install rorshopping/hermes-skill-recall   # direct
hermes skills search recall                              # via the registry
```

---

## Option B — Publish to ClawHub

ClawHub is another skill registry Hermes reads. It uses a manual web submission.

**Steps:**
```bash
# Create a clean tarball of the skill to upload. Package under a top-level
# recall/ directory so extraction creates ./recall/ instead of dropping
# files into the caller's working directory.
mkdir -p recall && cp SKILL.md README.md PUBLISH.md LICENSE recall/
tar -czf recall-skill-v1.0.0.tar.gz recall
rm -rf recall
```
Then submit the archive (or a link to this repo) at:
**https://clawhub.ai/submit**

`hermes skills publish <dir> --to clawhub` submits a request; the actual upload is
done at clawhub.ai/submit.

---

## Checklist before you hit publish

- [ ] `hermes skills check` passes
- [ ] Frontmatter has `name`, `description`, `version`, `license`
- [ ] No secrets / host-specific credentials hard-coded — the skill requires
      `HERMES_DECK_HOST` from the environment (no default). Double-check.
- [ ] `SKILL.md` is clean UTF-8 (no mojibake — verify, don't just trust a copy)
- [ ] `LICENSE` is present and matches the `license` field
- [ ] README + PUBLISH.md are accurate and not version-specific

## After publishing

- Tag a release here when you publish: `git tag v1.0.0 && git push --tags`
- Keep `version:` in `SKILL.md` in sync with the tag.

## Not-published note

This repo is stored publicly so the skill is *ready to publish*, but it has
**not** been submitted to any registry, and no release/tag has been created yet.
Do the above only when you intend to share it.