# Library Phase 1: Library's Own Product

| Field            | Value                                                 |
| ---------------- | ----------------------------------------------------- |
| Status           | In review                                             |
| Milestone        | Phase 1: Library's Own Product                        |
| Estimated effort | 4 weeks, adding up the upper limit of each row's Size |
| Depends on       | None                                                  |

## 1. Executive summary

Library has nothing of its own to install yet. Its pages say Floppy, its "report a bug" links open
Floppy's issue tracker, its compose files pull Floppy's image, and the workflow that builds an image
publishes to an address Library can't write to. This phase gives Library its own name, its own
Docker image, and a first release, for anyone who runs it.

It also fixes five bugs that were reported to Floppy and are still in Library's code, and retests a
sixth, so the first release is one worth installing. It comes first because every later phase needs a
way to reach people.

## 2. Goals and non-goals

### 2.1 Goals

- Everything a user reads says Library, and help links open this repository.
- An operator configures Library with Library's own setting names and paths, and an install set up
  with Floppy's keeps working.
- A Docker image anyone can pull, and a release with notes.
- The About page shows Library's releases, not Floppy's.
- The bugs in the breakdown below are fixed, each with a test that reproduces it.

### 2.2 Non-goals

- Renaming code identifiers, database tables, API routes, or packages (section 4).
- App store builds of the iOS and Android apps. They get Library's name (#3), and no new bundle
  identifier.
- A user guide of Library's own. Floppy's wiki still covers using the app.
- New features. They start in Phase 2 ([roadmap](roadmap.md)).

## 3. Architecture impact

| Part                     | What changes                                                                                      | What stays                                         |
| ------------------------ | ------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| Web templates and React  | Names, artwork, and links. 320 lines in 83 templates mention Floppy, plus 295 translated lines    | Layout, routes, and components                     |
| Expo apps                | Display name and permission prompts                                                               | Bundle identifier, URL scheme, and behavior        |
| Settings and entrypoints | `LIBRARY_*` names are read first, then `FLOPPY_*`. `/library` and `/floppy` reach the same folder | Every existing setting, mount, and default         |
| Release workflow         | The image name, the trigger, and a check of the tag                                               | The build, smoke test, attestation, and scan steps |
| CI                       | The `Upgrade` jobs fetch the version they upgrade from                                            | Every other job                                    |
| Database, Celery, Redis  | Nothing                                                                                           | Everything                                         |

## 4. Resolved design decisions

| Decision                                      | Resolution                                                                                                                                                         | Rationale                                                                                                                                                                              |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Whether Library keeps taking Floppy's changes | Yes, by merge, as `docs/PROCESS.md` ("Upgrades") describes. Decided by the owner on 2026-12-31                                                                     | Floppy releases often: v26.12.31 is already 31 commits past the commit Library started from. Going it alone would mean redoing that work                                               |
| How far #4 renames                            | Settings and container paths, with the old names still accepted. Code identifiers, tables, API routes, `floppy_id`, and packages keep Floppy's name                | "Floppy" is in about 1,200 files, so renaming identifiers would make most merges conflict, for names no user sees. Rejected: the full rename in #4 as first written                    |
| How the old names keep working                | The way Floppy kept Yamtrack's: a fallback when reading a setting (`src/config/settings.py:520`), and a link from the old folder to the new one (`Dockerfile:127`) | Floppy already does it for the same reason. The Dockerfile's comment says why the link matters: without it, an old mount lands on a stale path and the app creates an empty database   |
| When to merge Floppy v26.12.31                | Before 1.1, as its own `Chore:` PR                                                                                                                                 | The rename touches the same templates. Merging first means resolving those conflicts once                                                                                              |
| Where the image lives                         | `ghcr.io/aellington89/library`, with no copy under an older name                                                                                                   | Floppy's second name, `yamtrack`, is for installs that Library doesn't have                                                                                                            |
| When an image is published                    | On a `v*` tag only, after the tag is checked with `release.mjs verify`. A push to `latest` publishes nothing                                                       | Floppy publishes on every push to `latest`. Library is meant to release reviewed versions, and its changelog describes those                                                           |
| Which workflow publishes                      | `docker-image.yml`, edited in place                                                                                                                                | Floppy's address is set once, near the top (`docker-image.yml:55`), and the other 900 or so lines build, smoke test, attest, and scan. A copy would miss Floppy's later fixes to those |
| Security work on the image (#12)              | Close it. Its scanning and attestation checks are in the workflow already, and its leftover repository settings become criteria of 1.3                             | The settings it lists, such as who can move a version tag, only matter for a repository that publishes                                                                                 |

## 5. Data model changes

None: no migration in this phase. The one risk to data is an operator's mount. 1.2 must keep an
install mounted at `/floppy/db` (`docker-compose.yml:43`) on the same database after the upgrade,
and its tests cover both paths.

## 6. Issue breakdown

Before 1.1: merge Floppy v26.12.31, as a `Chore:` PR.

| Id  | Issue                                       | Description                                                                                                                                                 | Priority | Size | PRs | Depends on |
| --- | ------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | ---- | --- | ---------- |
| 1.1 | Rename the App from Floppy to Library (#3)  | Name, artwork, links, and docs, with a CI check that keeps the old name from returning in a merge                                                           | P0       | M    | 2–3 | None       |
| 1.2 | Library's Names for Settings and Paths (#4) | `LIBRARY_*` settings and `/library` paths, with the old ones still accepted. Narrows #4's scope and criteria to match section 4                             | P1       | M    | 1–2 | 1.1        |
| 1.3 | Library's Docker Image and First Release    | New. The workflow publishes Library's image on a checked tag and drafts the release. Rewrites `docs/releasing.md`, and covers #12's leftovers               | P0       | M    | 1–2 | 1.1, 1.4   |
| 1.4 | Library's Releases on the About Page        | New. Reads this repository's releases. Otherwise About would call every Floppy release newer, since it compares v0.x with v26.x (`src/users/views.py:3569`) | P0       | S    | 1   | None       |

These bugs are in the milestone too. Their features were built before Library used roadmap ids, so
they have none:

| Issue                                       | What's wrong in Library's code                                                                                                        | Priority | Size | PRs |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | -------- | ---- | --- |
| Approvals can't be reached (#114)           | The approval page has a route (`src/lists/urls.py:209`), but no page on the web links to it                                           | P1       | S    | 1   |
| Comics page empty after a sync (#121)       | It always opens on series (`src/app/media_list_views.py:2035`), and the sync creates only issues                                      | P1       | S    | 1   |
| Scrobbles refused with 409 (#123)           | Any show with an episode order set is rejected (`src/api/fork_views_playback.py:190`), though the webhooks resolve it                 | P1       | M    | 1   |
| No progress card on grouped anime (#128)    | The card is included only for TV and seasons (`src/templates/app/components/detail_score_chips.html:21`)                              | P1       | S    | 1   |
| One dropped connection ends an import (#69) | A failed read is never retried (`src/app/providers/services.py:462`), on purpose for timeouts, which also catches a closed connection | P1       | S    | 1   |
| Upgrade checks fail in this fork            | New. They start from Floppy's v26.9.24 tag (`.github/workflows/app-tests.yml:772`), which isn't here                                  | P1       | S    | 1   |
| Artwork missing when offline (#118)         | Floppy fixed most of it, and the fix is in Library. What the reporter still sees needs a retest                                       | P2       | S    | 1   |

**Order:** the merge, then the upgrade checks, so the rest of the phase has them. Then 1.1 and 1.4,
then 1.3, which publishes the first release. 1.2 can follow in the next release. The other bugs can
land at any point, and each goes in the first release if it's ready.

## 7. UI and UX specifications

- **1.1** keeps the layout and replaces names and artwork. #3's spec decides the logo, and what to
  do about "Library" already being the name of a page.
- **1.4** keeps the About page's release notes as they are. With no release yet, it says so, and
  doesn't show an error.
- **#114** adds a link where a list's owner works, with the number of recommendations waiting. The
  list page already counts them (`src/lists/views.py:334`).
- **#121** opens on issues when there are no series. The switch between the two stays in the filter
  menu (`src/templates/app/components/filter_menu.html:382`).
- **#128** shows the card TV shows already have.
- Each issue's spec names the interaction and the component it reuses, and covers the web, iOS, and
  Android, as `docs/PROCESS.md` ("Definition of Ready additions") asks.

## 8. Testing strategy

| Part           | How it's tested                                                                                                                                             |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Name (1.1)     | A CI check that fails on user-visible "Floppy" outside a short list of credits, and screenshots on the web, iOS, and Android                                |
| Settings (1.2) | Unit tests for each setting under the old name, the new name, and both                                                                                      |
| Paths (1.2)    | The image's smoke test, run with data mounted at the old path and then at the new one                                                                       |
| Image (1.3)    | The workflow's own smoke test, then release QA: a new install, and an upgrade of an existing Floppy install, on amd64 and arm64, with SQLite and PostgreSQL |
| Releases (1.4) | Unit tests with a canned reply, no releases, and a failed request                                                                                           |
| Bugs           | A test for each that fails before the fix                                                                                                                   |

## 9. Open questions

None block this proposal. These are deferred to an issue's spec:

- The logo, and a name for the **Library** page that doesn't clash with the product's: #3.
- How long the old setting names and paths keep working: #4.
- Whether to publish the bundled image (the one with PostgreSQL and Valkey inside) as well as the
  standard one: 1.3.
