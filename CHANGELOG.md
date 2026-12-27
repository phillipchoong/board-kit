# Changelog

All notable changes to board-kit are recorded here. The version and this file
are only ever changed by `version-bump.yml` on merge to `main`; a task branch
adds a fragment under `.changes/` instead.

## [0.1.11] - 2026-12-27

### Security

- Lift the dev dependency `ws` to 8.23.4 (GHSA-37g9-w4hg-h9qr).

## [0.1.10] - 2026-12-13

## [0.1.9] - 2026-11-29

- Security: upgrade dev dependency `happy-dom` to 21.0.4 (GHSA-834v-8h66-3h79, GHSA-c8p4-j97h-3vg8).

## [0.1.8] - 2026-11-25

### Fixed
- Upgraded `@vitest/mocker` (4.1.11 → 4.1.12, via vitest) and `brace-expansion` (5.0.9 → 2.1.8 via a `minimatch` / `editorconfig` bump) in `package-lock.json`, clearing GHSA-xp26-3454-mjgp, GHSA-q2hr-2g5m-vwhr, GHSA-qhr7-859c-m2p7 and GHSA-6j4f-fj2g-mc7p.

## [0.1.7] - 2026-10-06

### Changed

- `README.md` says how the release commit gets past the `main` ruleset (tasks#2883).

## [0.1.6] - 2026-10-06

### Changed

- `CLAUDE.md` says what the `main` ruleset requires (tasks#2883).

## [0.1.5] - 2026-10-06

### Changed

- CI now starts on every pull request, and skips the test job only when the PR changes docs alone. This lets `main` require the "Test & build" check without blocking docs-only PRs (tasks#2883).
- The version-bump job pushes its release commit with a deploy key when `VERSION_BUMP_DEPLOY_KEY` is set, so the push gets past the `main` ruleset (tasks#2883).

## [0.1.4] - 2026-09-19

### Fixed

- `version-bump.yml` now pushes an annotated `vX.Y.Z` tag on the release
  commit after the push lands, and skips tagging on a learnings-only merge.
  A tag that already exists fails the job loudly rather than being moved.
- Added the missing `v0.1.2` and `v0.1.3` tags on their existing release
  commits, so those two releases are installable again.

### Changed

- `README.md`'s install line now uses the `#semver:^0.1` range form instead
  of pinning an exact tag, and notes that the tag is the release and the
  workflow cuts it.

## [0.1.3] - 2026-09-09

### Fixed
- Added `./composables/*` to the `exports` map in `package.json` so consumers
  can import from `board-kit/composables/*` — previously only `./components/*`
  and `./lib/*` were exported, leaving the composables subpath unresolvable.

## [0.1.2] - 2026-09-09

### Added

- `homepage`, `bugs.url` and `keywords` in `package.json`, so the npm page and
  the GitHub package sidebar carry them (tasks#1536).

## [0.1.1] - 2026-08-31

### Added

- `BoardCardDrawer`, and a `drawer` prop on `BoardView` that opens a card into
  it. Bottom sheet under 768px, side panel above; focus trap, scroll lock,
  swipe-down to dismiss, and the move menu in its header. The drawer holds the
  card's id rather than a copy, so it follows the card and closes itself if the
  card disappears.
- Live updates: `updatedAt` renders a ticking "Updated 40s ago", `refreshing`
  and `showRefresh` add a refresh button that emits `refresh`, and cards that
  changed since the last load get about a second and a half of highlight -
  green for new, blue for moved, purple for edited, each with a word as well as
  a colour, and the batch announced to screen readers.
- One shared 30-second clock behind every relative timestamp, paused while the
  tab is hidden, so "2m ago" stops being a lie on a board left open.

### Changed

- The playground gained a light/dark/system switch, a button that simulates
  someone else changing a card, and a drawer, so all three can be seen rather
  than taken on trust.

### Fixed

- The change-highlight chip was painted with a translucent status tint, so the
  card's own border showed through the middle of the word and read as a
  strikethrough. It now composites that tint over an opaque card surface and
  sits above the highlight ring.
- Choosing a filter grew its button from "Source" to "Source: Facebook", which
  reflowed the toolbar and shifted the view switch out from under the pointer.
  Filter buttons now reserve a fixed width and truncate, and the toolbar's right
  hand group no longer moves when the left one grows.
- The drawer's move and close buttons were 2px apart and crowded against the
  title. They now have a real gap, a right inset, and separation from the body.

## 0.1.0

First release.

- `BoardView` — pipeline (swim-lane) and list views in one component, with the
  choice remembered per board.
- Drag between columns and reorder within one, via SortableJS, tuned for touch:
  hold 350ms to lift, 8px cancels, the board auto-scrolls while a card is held.
- Swimlanes: one shared grid, collapsible lanes and columns, optional cross-lane
  drags.
- Search, multi-select filters with live option counts, and per-column WIP limits
  in `warn` or `block` mode.
- A move menu on every card, so the board never needs a drag.
- Optimistic moves that settle themselves when the props catch up, and `revert()`
  for the failure path.
- No colours of its own; reads the host app's design tokens, dark mode included.
