# Learnings — board-kit

The curated digest. Read it after `CLAUDE.md`, before writing code here.

Edited only by consolidation, never on a task branch: a branch drops one
fragment at `.agents/learnings/<issue>-<slug>.md` and `version-bump.yml` folds
it in on merge.

## Toolchain

- **happy-dom cannot test a drag.** No pointer, no layout. `sortablejs` is
  mocked in `tests/BoardView.test.js`, and the logic that matters was pulled
  out into `src/lib/move.js` so it can be tested as plain functions. A real
  drag is checked in the playground, by hand.
- **SortableJS listens on `pointerdown`, not `mousedown`**, whenever the browser
  has `PointerEvent`. Driving a drag from a script — or from a browser
  automation tool that only sends mouse events — does nothing at all until you
  dispatch `pointerdown` / `pointermove` / `pointerup`. It looks exactly like a
  broken Sortable instance and is not one.

## Vue

- **A deep `ref` hands back a proxy of what you put in**, so `entry !== original`
  and any code that filters an array by object identity silently matches
  nothing. The pending-move list uses `shallowRef` plus an explicit token for
  this reason; with a plain `ref` a failed save left the card in its new column
  forever, and the unit test for `revert()` is what caught it.

## Verifying in a browser

- **A hidden browser pane has no `requestAnimationFrame`,** so every Vue
  `<Transition>` freezes half-applied: the element keeps its `*-enter-from`
  class, never gets `*-leave-to`, and is never unmounted. A drawer checked this
  way looks permanently stuck with its scrim swallowing clicks, and it is not -
  it is the tab. Check `document.hidden` and whether a `requestAnimationFrame`
  callback actually fires before believing a transition bug.
- `:duration` on `<Transition>` does **not** rescue that case. Vue arms the
  timeout inside a rAF callback, so no frames means no timer either. It is still
  worth setting, for the different failure where a host app kills CSS
  transitions and `transitionend` never fires.
- Structure, ARIA, focus management, scroll lock and computed colours can all be
  asserted from a script with the pane hidden. Only the animation itself needs a
  visible tab.

<!-- folded 2026-11-25 from .agents/learnings/4012-security-scan-4-new-finding.md -->

- `npm audit fix` / `npm update` crash on npm 10.9 here with `Cannot read properties of null (reading 'edgesOut')` (peer-set bug). `npx -y npm@11 audit fix` works. Cost: the first attempts burn minutes.


<!-- folded 2026-12-13 from .agents/learnings/4425-security-scan-1-new-finding.md -->

- js-beautify pins `glob ^10`, so `npm audit fix` cannot lift it; an `overrides` entry (`glob: ^15.0.3`) did, and tests/build stayed green. Use `npx -y npm@11` for the lock regen (npm 10.9 crashes here).

