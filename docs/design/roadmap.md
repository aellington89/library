# Library roadmap

**Status:** In review

Five phases, in order, and the reason for the order. Each phase is a GitHub milestone, and the
milestone is the living list of its issues: this page records how the plan was made, not what's
open today. Priority, Size, and Status are on the
[GitHub project](https://github.com/users/aellington89/projects/35).

## How Library and Floppy share the work

Library keeps merging [Floppy](https://github.com/dannyvfilms/Floppy)'s changes
(`docs/PROCESS.md`, "Upgrades"). Most of Library's issues are copies of Floppy's, and Floppy is
still working through them, so three rules decide what goes in a phase:

1. **A phase holds what Library would build itself.** Work Floppy has its own multi-phase roadmap
   for stays in the backlog, and arrives by merge.
2. **Check Floppy before designing.** `/design` on a copied issue starts with the original, which
   its first line links. If Floppy has merged the work, take it by merge and close the issue. If
   Floppy has an open pull request for it, wait for that.
3. **Build new behavior in files of Library's own** where the code allows it, since an edit to
   Floppy's files can conflict with every later merge.

## Phases

| Phase                      | Delivers                                                        | Comes here because                                                    |
| -------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------------- |
| 1. Library's Own Product   | Library's name, Docker image, first release, and bug fixes      | Nothing else reaches anyone until Library can publish an image        |
| 2. Everyday Use            | Better filters, sorting, bulk actions, and music and list views | Mostly small changes to existing pages, used daily                    |
| 3. Integrations            | Imports that keep your data right, and new sources              | The insights in Phase 4 are only as good as the data that arrives     |
| 4. Insights and Collection | Statistics on what you own and like, and physical copies        | It reads what Phases 2 and 3 improve                                  |
| 5. Reviews and Social      | Reviews with context, and discussion on outside communities     | It depends on other services' permission, so it has the most unknowns |

Only [Phase 1](phase-1-librarys-own-product.md) has a proposal. Each later phase gets its own, with
roadmap ids, when the one before it is nearly done: `/design phase <N> <theme>`. Until then, its
issues keep their titles, and the lists below are a starting point its proposal can change.

### Phase 1: Library's Own Product

See the [proposal](phase-1-librarys-own-product.md).

### Phase 2: Everyday Use

Done when the everyday pages can be narrowed, sorted, and edited in bulk without workarounds.

- **Filters and sorting:** several genres at once (#127), a year filter that counts every season of
  a show (#31), viewer sorts on a season's episodes (#77), album track sorts (#76), Chinese animation
  in Anime (#68), and the same filters on the list-items API (#67).
- **Bulk actions:** select everything in a list (#117), and remove items from History in bulk (#36).
- **Views:** remember the Music view (#104), ratings on an artist's albums (#103), pinned History
  views (#57), untracked releases in the calendar (#100), and lists that open without waiting for
  completion counts (#71).
- **Details:** prices in your number format (#119), and post-credit scene markers (#72).
- **Discovery:** languages in Discover (#125), and a list that follows a director (#122).
- **Research:** which daily tasks still take too many steps (#65).

### Phase 3: Integrations

Done when a repeated import changes only what changed at the source, and unmatched items can be
cleared without opening each one.

- **Trustworthy imports:** re-imports that keep their dates (#98), a matching review that handles
  thousands of items (#18), newer playtime for Steam games already in the library (#53), and the
  rest of a Trakt export (#21).
- **Richer data:** book metadata from BookOrbit (#113), TVDB season names in your language (#93),
  and cast in the CSV export (#59).
- **Two-way and live sync:** Audiobookshelf (#120), and Komga's event stream (#52).
- **New sources:** Nextcloud GPodder Sync (#75), Grimmory (#78), Lidarr (#66), and Plex tags (#124).

### Phase 4: Insights and Collection

Done when Statistics covers what you own as well as what you watch, and a physical copy can be
recorded from its barcode.

- **Statistics:** a Your Collection section (#73), and taste analysis (#61).
- **Ratings:** albums, tracks, and podcasts on the Ratings page (#60).
- **Backlog:** a watchlist that knows what's released (#62).
- **Collection:** scanned barcodes saved on the copy (#50), covers and wishlists per volume (#51),
  shared collections (#99), and your own clips and links on a title (#30).

### Phase 5: Reviews and Social

Done when a published review can show its author's history with the title, and can be posted to at
least one outside community.

- Reviewer activity and taste on a published review (#97).
- The shared design for outside discussion providers, starting with CommsUni (#94). #95 and #96
  depend on it.
- Publishing a review elsewhere (#96), and more providers (#95).

## Not in a phase

These stay open in the backlog, with no milestone.

| Work                           | Issues                           | Why                                                                                                                   |
| ------------------------------ | -------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Performance                    | #106 to #112, #48, #58           | Floppy's own roadmap, and work related to it                                                                          |
| Native apps                    | #89 to #92, #25, #35, #101, #102 | Floppy's own roadmap                                                                                                  |
| Custom media types             | #79 to #82, #74                  | Floppy's own roadmap, and work related to it. Concerts (#6), sports (#15), theatre (#28), and papers (#29) wait on it |
| Offline and standalone         | #83 to #88, #63, #64             | Floppy's own roadmap                                                                                                  |
| Services with no public way in | #7, #38, #115, #116              | Backloggd has neither a public API nor an export. Netflix and HBO Max would need private endpoints                    |
| Small leftovers                | #39, #41, #49                    | The main work is in Library already; what's left is minor                                                             |
| Waiting on others              | #5, #14                          | Nuvio's side is an open pull request in its own app, and no single source lists what cinema chains are showing        |

To take on one of Floppy's roadmaps, plan it as a phase with `/design phase`, and add it here.
