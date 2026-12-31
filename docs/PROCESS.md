# Library process

Library follows the shared development process in `~/.claude/dev_process/PROCESS.md`. This page
adds only what's specific to Library, and records where it does things its own way. The facts
the process needs, such as commands and the default branch, are in the Dev process table in
`CLAUDE.md`.

Library is a fork of [Floppy](https://github.com/dannyvfilms/Floppy), and started identical to it.
Its `AGENTS.md`, `CONTRIBUTING.md`, and `.github/CONTRIBUTING.md` describe how Floppy's maintainer
works. Their engineering rules hold here; their rules for issues, pull requests, and merging apply
only to work sent to Floppy.

## Differences from the shared process

| Area           | This project                                                                                                                                                                                                                                                                                                                                                                                                                                          | Why, and whether to converge                                                                                                                                |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Default branch | `latest`, not `main`                                                                                                                                                                                                                                                                                                                                                                                                                                  | Floppy's CI, scripts, and docs name it throughout. Keep.                                                                                                    |
| PR template    | Floppy's `.github/PULL_REQUEST_TEMPLATE.md` stays, and the shared one isn't synced (`--skip`): the two paths differ only in case, so they can't both exist on macOS or Windows. A PR body starts from the shared sections, not from this template, because the PR standards check requires them. A UI change adds the lines Floppy's lint job reads (`UI families:`, `Design contracts:`, or `UI composition:`) and its before and after screenshots. | A PR opened on GitHub's page starts from the wrong template. Converge first: delete Floppy's file and run `sync --unskip .github/pull_request_template.md`. |
| Issue forms    | Floppy's `bug_report.yml` and `feature_request.yml` sit beside the shared forms. Use the shared ones; Floppy's link to its own security policy.                                                                                                                                                                                                                                                                                                       | Converge by deleting Floppy's two forms, with the two workflows that read them (`issue-form-labels.yml` and `issue-title-check.yml`).                       |
| Finishing work | `AGENTS.md` ends finished work with a draft PR, unasked, and marking it ready merges it once CI passes. Here, a PR opens as the shared process says, and merging is the owner's call after a clean review.                                                                                                                                                                                                                                            | Floppy's `owner-auto-merge.yml` and `merge-train.yml` need an `AUTO_MERGE_TOKEN` secret, and fail without it. Never add one; disable both workflows.        |
| Merging        | Squash, except a PR that merges Floppy's changes, which takes a merge commit.                                                                                                                                                                                                                                                                                                                                                                         | A squashed merge loses the shared history, so every later one would conflict again. Keep.                                                                   |
| Versions       | Library's own SemVer, from 0.0.0, while Floppy's are dates (`v26.12.24`).                                                                                                                                                                                                                                                                                                                                                                             | The shared calculator needs SemVer. The About page still shows Floppy's releases (Known gaps). Keep.                                                        |
| Release docs   | `docs/releasing.md` is Floppy's checklist, for its images and its `release` branch.                                                                                                                                                                                                                                                                                                                                                                   | Rewrite it when Library first publishes.                                                                                                                    |
| Dependabot     | Floppy's `.github/dependabot.yml` is unchanged: daily, with no labels or `Upgrade` prefix. Leave Dependabot version updates off in this fork.                                                                                                                                                                                                                                                                                                         | Floppy's updates arrive with each merge, and separate ones would conflict with them. Converge if Library stops taking Floppy's changes.                     |
| Committed docs | `AGENTS.md` keeps plans and per-task documents out of Git. Design docs (`docs/design`), decision records (`docs/decisions`), and this page are committed.                                                                                                                                                                                                                                                                                             | The skills read them. Working notes still go in `docs/plans/`, which Git ignores. Keep.                                                                     |
| Worktrees      | `AGENTS.md` puts them in a shared `trees/` folder beside an `app/` checkout. That layout is its maintainer's; use any folder outside the checkout.                                                                                                                                                                                                                                                                                                    | Keep.                                                                                                                                                       |

## Definition of Ready additions

- [ ] A UI change names the interaction and the existing component it reuses, from
      `npm run ui:plan` and `npm run ui:find` (`AGENTS.md`, "Mandatory interaction selection").
- [ ] A UI change says what it does on the web, iOS, and Android, or why it leaves one out.
- [ ] A change to a file Floppy owns says why it can't go in a file of Library's own, since it can
      conflict with every later merge.
- [ ] A new media type follows `docs/agents/media_type_integration.md`.

## Definition of Done additions

- [ ] A UI change updates `docs/ui/component-register.md` and `docs/ui/source-map.md`, and has
      before and after screenshots (`docs/agents/pr_screenshots.md`).
- [ ] An API change regenerates `src/api/contracts/openapi.yaml`, and the contract tests pass
      (`CONTRIBUTING.md`, "OpenAPI Specification & API Contracts").
- [ ] A new module, or one whose responsibility moves, is in `docs/architecture/code-map.md`.
- [ ] A migration passes `check_migration_hygiene --strict` and
      `scripts/check_migration_order.py`.
- [ ] The built UI (`src/static/ui/`) isn't committed.

## Code review additions

**Data safety**

- [ ] A published migration, Floppy's included, is never rewritten.
- [ ] A webhook writes tracking rows only as `docs/architecture/webhook-write-rules.md` allows.
- [ ] A write to tracked media clears the caches `docs/architecture/view-caches.md` lists.

**Security**

- [ ] Every query for a user's data is scoped to the signed-in user.
- [ ] A user-configured URL is fetched only through `docs/architecture/outbound-fetch.md`'s
      controls.
- [ ] Nothing logs a raw response body or a full URL (`docs/architecture/log-redaction.md`).

**UI and accessibility**

- [ ] Colors come from the `--color-*` tokens, and hold in all six theme states
      (`docs/architecture/theming.md`).
- [ ] A page reuses the presenter its siblings use, not a second one beside it.

**Maintainability**

- [ ] Background work a page doesn't wait for goes on the default `celery` queue, never
      `interactive`.

## Testing

| Level              | Tool                                                                                                       | Where it runs                                                                                                |
| ------------------ | ---------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Static             | Ruff, `check_code_map.py`, `check_ui_docs.py`, `check:ui-architecture`, `check:ui-copy`, the process check | The verify command, except the last two UI checks, which need a base commit; `lint` and `Quick checks` in CI |
| Unit and component | Django's test runner (`scripts/test.sh`) and `node --test` (`npm run test:js`)                             | The verify command; the `test` shards and `lint` in CI                                                       |
| Integration        | Migration hygiene and replays, MCP and script tests, PostgreSQL                                            | CI: `Migration, MCP and script checks`, `Migration replays`, `PostgreSQL`, and `Upgrade`                     |
| End to end         | Playwright (`scripts/test.sh --slow`)                                                                      | CI's browser shard, and by hand for a changed user flow                                                      |
| Release QA         | `docs/releasing.md`'s checklist, once Library publishes images                                             | Before publishing                                                                                            |

Tests that call a live provider are tagged `network`. They need API keys, and CI leaves them out.

## Release

Not set up yet. Floppy's `docker-image.yml` builds a multi-architecture Docker image on every push
to `latest`, and on `release` and `v*` tags, but it pushes to `ghcr.io/dannyvfilms/floppy`, where
Library can't publish. Before the first release, give the workflow Library's image name, have it
check the tag (`node scripts/dev-process/release.mjs verify`), and draft the GitHub release from the
changelog. Until then, keep the workflow disabled, and don't push a `v*` tag.

## Upgrades

**Taking Floppy's changes.** Its fixes, features, and dependency updates arrive as one PR,
`Chore: Merge Floppy <version>`, from a `chore/` branch:

1. `git fetch --no-tags https://github.com/dannyvfilms/Floppy.git latest`, then
   `git merge FETCH_HEAD`. For a release, fetch its tag's name in place of `latest`.
2. Resolve conflicts, keep Library's process files, and point any migration of Library's at the new
   last one (`scripts/check_migration_order.py`).
3. Run the verify command, add a changelog entry for what users will notice, and merge the PR with
   a merge commit.

GitHub's **Sync fork** button skips the review and the checks, so don't use it once the two have
diverged.

**High-risk packages:** Django, Celery, Redis, django-allauth, React, React Native, and Expo. They
wait for the owner, and preferably for Floppy to take them first. The dependency sources are
`pyproject.toml` with `uv.lock`, and `package.json` and `expo/package.json` with their lockfiles.

**Stored data:** migrations are in each app's `migrations/` folder under `src/`. CI replays them on
SQLite and PostgreSQL (`Migration replays`), and `scripts/replay_upgrade_matrix.sh` replays an
upgrade from an older version (Known gaps).

## Automation

| Automation                                                      | Trigger                                                            | Lives in                                  |
| --------------------------------------------------------------- | ------------------------------------------------------------------ | ----------------------------------------- |
| Lint, UI build, JavaScript tests, audits, and the process check | PRs, pushes to `latest`, daily                                     | `.github/workflows/lint.yml`              |
| Python tests, migrations, and upgrades                          | PRs                                                                | `.github/workflows/app-tests.yml`         |
| Migration order                                                 | PRs                                                                | `.github/workflows/migration-order.yml`   |
| Design review of protected UI                                   | PRs and reviews                                                    | `.github/workflows/design-acceptance.yml` |
| CodeQL                                                          | PRs from forks, pushes to `latest`, weekly                         | `.github/workflows/codeql.yml`            |
| Browser and other tests on `latest`                             | Pushes to `latest`, daily                                          | `.github/workflows/latest-health.yml`     |
| Coverage                                                        | Daily                                                              | `.github/workflows/coverage.yml`          |
| Pre-commit hooks                                                | Commits, once installed with `uv run --no-sync pre-commit install` | `.pre-commit-config.yaml`                 |
| Running the app in a browser, for Claude Code                   | The `run-floppy` skill                                             | `.claude/skills/run-floppy/SKILL.md`      |

These are Floppy's own, and should be disabled on the Actions tab rather than deleted, so its later
changes to them merge cleanly:

| Workflow                                                                           | Why it doesn't fit here                                            |
| ---------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| `docker-image.yml`                                                                 | Publishes to Floppy's packages, and opens an issue when that fails |
| `image-cleanup.yml`, `dry-image-cleanup.yml`                                       | Clean up those packages                                            |
| `owner-auto-merge.yml`, `merge-train.yml`, `auto-merge-label.yml`, `pr-signal.yml` | Merge a ready PR without the owner's go-ahead, or support that     |
| `update-sponsors-goal.yml`                                                         | Updates Floppy's sponsors card                                     |
| `issue-form-labels.yml`, `issue-title-check.yml`                                   | Read Floppy's issue forms (Known gaps)                             |

## Repository setup

- **Issues:** GitHub turns them off in a fork, so turn them on in Settings.
- **Actions:** on, so disable the workflows listed above on the Actions tab. A push to `latest`
  starts the image publishing one.
- **Merging:** allow squash merging, with the PR title as the default message, and merge commits,
  for Floppy's changes.
- **Required status checks:** `lint`, `test (3.12)`, and `migration-order`, beyond
  `Title and description`. Don't require the `Upgrade` jobs: GitHub skips them on most PRs, and a
  skipped matrix job doesn't report under those names.
- **Secrets:** the shared two. None of Floppy's: not `AUTO_MERGE_TOKEN`, `GHCR_TOKEN`,
  `CODECOV_TOKEN`, or `SPONSORS_GOAL_TOKEN`.

## Terms

The domain vocabulary is in `docs/agents/domain_model.md`, which is generated from the code.

| Term     | Meaning                                                                                                 |
| -------- | ------------------------------------------------------------------------------------------------------- |
| Library  | This fork and repository                                                                                |
| Floppy   | The project Library is forked from, and still the product's name in the code and the UI                 |
| Yamtrack | The project Floppy is forked from. `upstream` in `AGENTS.md` and the scripts means Yamtrack, not Floppy |

## Known gaps

- **The `Upgrade` jobs fail here.** They replay an upgrade from Floppy's `v26.9.24` tag, which this
  repository doesn't have, on any PR that changes models, migrations, settings, or dependencies.
  Pushing the tag here would make it the current version, so the fix is for the job to fetch it
  from Floppy.
- **Bugs from the shared form are flagged.** `issue-title-check.yml` asks for "Floppy version &
  commit", so it labels a bug `needs-version-info` when its version isn't one it recognizes.
  Disabling that workflow stops it.
- **The app reads Floppy's releases.** The About page's release notes come from
  `dannyvfilms/Floppy` (`src/users/release_notes.py`), so they won't show Library's.
- **`CLAUDE.md` is in `.gitignore`,** as `AGENTS.md` is. Both are tracked anyway, so edits to them
  show up as usual.
