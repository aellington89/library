# Library

Library is a fork of [Floppy](https://github.com/dannyvfilms/Floppy) (itself a fork of Yamtrack):
a self-hosted media tracker built with Django, Celery, Redis, and shared React and Expo UI. The
code, the UI, and the docs still call the product Floppy.

@AGENTS.md

`AGENTS.md` comes from Floppy and is the source for this codebase's commands, architecture,
conventions, and engineering rules. Follow it for how to write, test, and check code. **For how
work moves (issues, branches, pull requests, merging, and releases), the Dev process section
below and `docs/PROCESS.md` win over it.** Where they differ, and why, is in the table at the top
of `docs/PROCESS.md`.

## Working in this fork

- **`origin` is `aellington89/library`, and work stays there.** `gh` can default to a fork's
  parent, so once per clone run `gh repo set-default aellington89/library`. Never open an issue or
  a pull request on `dannyvfilms/Floppy` unless asked to.
- **Keep edits to Floppy's own files small,** since each one can conflict when Floppy's changes
  are merged in (`docs/PROCESS.md`, "Upgrades").
- **Never fetch Floppy's tags** (`git fetch --no-tags`): its `v26.x` versions would become the
  current version that the Next version command counts from.

## Dev process

@~/.claude/dev_process/CONVENTIONS.md

This project follows the shared development process in `~/.claude/dev_process` (from
`aellington89/dev_process`; the version of its synced files is in `.dev-process.json`). Its
additions, and where it differs from the shared process, are in `docs/PROCESS.md`. The skills
read these facts:

| Fact              | Value |
| ----------------- | ----- |
| Default branch    | `latest` |
| Verify            | `node scripts/dev-process/check-process.mjs && uv run --no-sync ruff check src mcp_server && python3 scripts/check_code_map.py && python3 scripts/check_ui_docs.py && npm run build:ui && npm run test:js && SECRET=test-only scripts/test.sh`, after `uv sync --locked --all-packages --all-extras`, `npm ci --ignore-scripts`, and `npm --prefix expo ci --ignore-scripts`. CI runs the other gates (docs/PROCESS.md, "Testing") |
| Unit tests        | `SECRET=test-only scripts/test.sh` for Python, with a dotted label for a targeted run; `npm run test:js` for JavaScript |
| End-to-end tests  | `SECRET=test-only scripts/test.sh --slow` (Playwright and benchmarks; first `uv run --no-sync playwright install chromium`) |
| Run the app       | `scripts/dev.sh`, on port 8000; it needs a `.env` and Redis (CONTRIBUTING.md, "Local development") |
| Format            | `uv run --no-sync ruff format` and `uv run --no-sync djlint --reformat`, on the files you changed only |
| Next version      | `node scripts/dev-process/release.mjs next` |
| Prepare a release | `node scripts/dev-process/release.mjs prepare`; no file holds the version, which the image build takes from the tag. Publishing isn't set up yet (docs/PROCESS.md, "Release") |
| User guide        | n/a: Library has no guide of its own yet. README.md and docs/install.md cover installing it, and Floppy's wiki (https://github.com/dannyvfilms/Floppy/wiki) covers using it |
| Roadmap           | This repository's GitHub milestones, named `Phase <n>: <name>`. docs/design/roadmap.md gives their order, and what stays in the backlog |
| GitHub project    | https://github.com/users/aellington89/projects/35 |
