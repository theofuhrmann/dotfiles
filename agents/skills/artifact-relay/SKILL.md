---
name: artifact-relay
description: >
  Hand claude.ai artifact pages between Codex and Claude: only a Claude session can read or publish artifacts, so
  Claude seeds a local copy, Codex edits it and asks for a publish, Claude publishes and tells Codex. Trigger when
  Codex needs to read or edit a claude.ai artifact, when Claude is asked to share an artifact with Codex or to publish
  Codex's edits, or on mention of "artifact relay", ".artifact-relay" or PUBLISH_REQUEST.
---

# Artifact relay

Relay folder: `R=$(git rev-parse --path-format=absolute --git-common-dir)/../.artifact-relay/<name>` (main checkout,
so Codex's sandbox can write it). Keep it out of Git with `.artifact-relay/` in `.git/info/exclude`, never in
`.gitignore`.

| File | Written by | Holds |
|---|---|---|
| `page.html` (+ assets) | Claude seeds, Codex edits | the page |
| `.base.html` | Claude | the live version's HTML, for diffing |
| `URL`, `VERSION` | Claude | artifact link, live version id |
| `NOTE` | Claude | caveats, e.g. read-only: shared as viewer, cannot publish |
| `PUBLISH_REQUEST` | Codex | `base: <VERSION>`, `thread: <codex thread>`, one-line summary |
| `PUBLISHED` | Claude | `live: <version>` and the URL |

## Claude

- Seed: `read_artifact` (multi-file: `list_files` + `read_file`), write `page.html`, `.base.html`, `URL`, `VERSION`,
  `NOTE` if it can't be published; remove stale `PUBLISH_REQUEST`/`PUBLISHED`. Give Codex the folder path.
- Watch for requests with Monitor on `ls <repo>/.artifact-relay/*/PUBLISH_REQUEST`.
- Publish: if `base` isn't live, re-read and merge Codex's diff (`.base.html` → `page.html`) onto the live page.
  Small diffs via `edit_version`, otherwise `publish_version`/`publish_files`; pass `shared_live` when shared.
- After: write `VERSION`, copy `page.html` to `.base.html`, write `PUBLISHED`, delete `PUBLISH_REQUEST`, then
  `codex queue --thread <thread> --message "<name> published as <version> (<URL>)"`.
- Expire idle folders: `systemd-run --user --unit=artifact-relay-<name> --on-active=7d rm -rf "$R"` (stop the old
  `.timer` first when re-arming).

## Codex

- Edit `page.html` in place; never touch `URL`, `VERSION`, `.base.html`. A `NOTE` saying read-only means no publish.
- Ask for a publish by writing `PUBLISH_REQUEST` with the current `VERSION` as `base`, your thread id, and a summary.
- Wait for `PUBLISHED` (or a queued message) before editing again.
