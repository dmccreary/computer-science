# TODO (migration-flagged, pre-existing content gaps)

Written during the Zensical migration. These are genuine, pre-existing gaps
found while auditing the book -- not introduced by the migration, and not
fabricated to work around them. This file is excluded from the built site
via `exclude_docs:` in `mkdocs.yml`.

- **`docs/stories/jeannette-wing/` has no illustration assets at all.** The
  story's `cover.png` (referenced in frontmatter `image:` and from
  `docs/stories/index.md`) and all 12 `panel-01.png`...`panel-12.png` files
  it references in the body are missing -- only `index.md` exists in that
  directory. The social-preview tags and every in-story image will 404 until
  real images are generated.
- **`docs/license.md` references `./img/license.png`**, but no such file (or
  anything resembling a license badge) exists in `docs/img/`. Pre-existing,
  unrelated to this migration.
- **`learning-graph/diagram-table.md` and `learning-graph/diagram-details.md`
  link to chapter anchors that don't exist** (e.g.
  `chapters/19-algorithm-analysis/index.md#diagram-...`) -- the auto-generated
  diagram report expected heading IDs in the chapters that were never added.
  10 such broken anchors under `zensical build -s`, 4 reported by `mkdocs
  build --strict` (both builders agree on the underlying gap; counts differ
  because of how each tool batches anchor warnings). Pre-existing, unrelated
  to this migration -- `mkdocs build --strict` does not pass clean on this
  repo for this reason, which is consistent with the project's standing
  "document, don't fabricate" policy for this class of gap.
- **`docs/learning-graph/linked-in-announcement-full.md`** is an internal
  marketing draft (a LinkedIn launch post, from the `book-publisher` skill),
  not reader content -- excluded from the built site via `exclude_docs:`
  rather than added to `nav:`.
- **Several `learning-graph`/top-level nav entries pointed at files that were
  never generated for this book** (no corresponding file anywhere in the
  repo): `learning-graph/quiz-generation-report.md`,
  `learning-graph/progress.md`, `learning-graph/microsim-quality-report.md`,
  `claude-usage-limits.md`, and a top-level `references.md`. These looked
  like leftover `nav:` entries from the standard intelligent-textbook
  template rather than real content for this book (no chapter has a
  `references.md` or quiz page either, suggesting the `reference-generator`
  and `quiz-generator` pipeline steps were never run here). Removed the dead
  `nav:` entries so `mkdocs build --strict` passes; if quizzes/references are
  wanted for this book, re-run those generator skills rather than treating
  this removal as the fix.
