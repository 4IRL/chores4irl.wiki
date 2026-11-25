# META-PLAN — folding chores-reaper features into chores4irl

> **What this page is.** The planning index for bringing the features the Raspberry Pi kiosk app (`rehankalu/chores-reaper`) gained after the two apps diverged into this Cloudflare app. It holds **effort, order, dependencies and decisions**. Each item's **spec lives in its GitHub issue** (labelled [`fold`](https://github.com/4IRL/chores4irl/issues?q=label%3Afold)). Planning lives here, not in the repo.
>
> **Created:** 2026-10-16 · baseline **chores4irl** @ `fddd58e`, **chores-reaper** @ `479b729`
>
> **IDs.** `B#` are bugs and `F#` are features, both chores4irl IDs numbered in implementation order. Bugs are fixed in turn, before any feature. `CR-F#` and `CR-#nn` are chores-reaper F-IDs and PR numbers, cited only to show where an item came from.
>
> **Architecture rule.** Keep chores4irl's architecture: Workers + Hono, D1, Pages, Access, multi-household scoping, the offline outbox, and document scroll on phones. Every port is adapted to it, never copied.

## Divergence

chores4irl's first commit `37cb116` (2026-07-03) was seeded from chores-reaper `42040cc` (CR-#21, 2026-06-30). Its SSE frontend was deliberately dropped at the seed, because Worker isolates have no shared in-process emitter. Every chores-reaper feature merged after that point was assessed against this app, along with its unbuilt undo/redo backlog.

## Decisions (2026-10-16)

- **F10 stable order:** retained. On phones the list stays put until midnight.
- **F16 swipe threshold:** applies only to the *Settings › Chore swipe style › Android* mode.
- **F11 undo / F12 redo:** folded in as features.
- **Realtime push (Durable Objects) dropped:** F3's refresh on focus plus polling is sufficient. The former F18 ([#92](https://github.com/4IRL/chores4irl/issues/92)) is closed as not planned.
- **Bugs B1–B4:** each gets its own issue and is fixed in turn, before features.
- **Kiosk work:** the wall-display work (kiosk shell, screen blank, touch lock, how the Pi displays the app) is out of scope for this plan and tracked elsewhere.

## Item list

Effort: S=1 · M=2 · L=3. The ID order is the implementation order. ★ marks the focus.

| ID | Item | Source | Track | Effort | Depends on | Issue |
|---|---|---|---|---|---|---|
| ★B1 | Add/edit form dates are off by one day for households west of UTC | CR-F21 (date fix) | A · Bugs | S | — | [#71](https://github.com/4IRL/chores4irl/issues/71) |
| B2 | Chore bar fills are opaque (dead Tailwind v3 `bg-opacity-50`) | CR-#32 | A · Bugs | S | — | [#72](https://github.com/4IRL/chores4irl/issues/72) |
| B3 | Chore bars turn red on the due date instead of after it | CR-#32 | A · Bugs | S | — | [#73](https://github.com/4IRL/chores4irl/issues/73) |
| B4 | Failed chore edits (non-409) are swallowed silently | (chores4irl-only) | A · Bugs | S | — | [#74](https://github.com/4IRL/chores4irl/issues/74) |
| F1 | Last Completed defaults to today in add mode | CR-F21 (defaults) | B · Form & feedback | S | B1 | [#75](https://github.com/4IRL/chores4irl/issues/75) |
| F2 | Apply D1 migrations in CI before Worker deploy | (gap vs CR boot migration) | E · Ops | S | — | [#76](https://github.com/4IRL/chores4irl/issues/76) |
| F3 | Live refresh: re-pull on visible/focus + slow poll while visible | CR-#21 (stage 1) | D · Sync & recovery | S | — | [#77](https://github.com/4IRL/chores4irl/issues/77) · shipped in [#126](https://github.com/4IRL/chores4irl/pull/126) |
| F4 | Chore-name search filter | CR-#25 | C · List UX | S | — | [#78](https://github.com/4IRL/chores4irl/issues/78) |
| F5 | Clear-✕ on free-text inputs | CR-F14 | C · List UX | S | F4 (soft) | [#79](https://github.com/4IRL/chores4irl/issues/79) |
| F6 | Feedback toast (success / error, one at a time) | CR-F21 (toast) | B · Form & feedback | M | B4 | [#80](https://github.com/4IRL/chores4irl/issues/80) |
| F7 | Remove Details and Long-term task fields (D1 migration) | CR-F4 | S · Status & sort | M | F2 | [#81](https://github.com/4IRL/chores4irl/issues/81) |
| F8 | Status-bucketed quota sort + Urgency weighting | CR-F16 (algorithm) | S · Status & sort | M | B2, B3, F7 | [#82](https://github.com/4IRL/chores4irl/issues/82) |
| F9 | Status-count strip (done today / due soon / overdue) | CR-F17 | S · Status & sort | S | F8; F4 (soft) | [#83](https://github.com/4IRL/chores4irl/issues/83) |
| F10 | Stable list order: re-sort only on load / midnight / household switch | CR-F16 (behaviour) | S · Status & sort | M | F8 | [#84](https://github.com/4IRL/chores4irl/issues/84) |
| F11 | Undo last complete / edit / delete | CR-F11 (unbuilt) | D · Sync & recovery | M | F6 | [#85](https://github.com/4IRL/chores4irl/issues/85) |
| F12 | Redo | CR-F12 (unbuilt) | D · Sync & recovery | S | F11 | [#86](https://github.com/4IRL/chores4irl/issues/86) |
| F13 | Frosted sticky bottom Add-Chore deck | CR-F5 | C · List UX | M | — | [#87](https://github.com/4IRL/chores4irl/issues/87) |
| F14 | Floating scroll-to-top button (window scroll) | CR-F18 | C · List UX | S | F13 (offset) | [#88](https://github.com/4IRL/chores4irl/issues/88) |
| F15 | `scrollbar-none` utility + hide native bars on modal cards | CR-F22 (subset) | C · List UX | S | — | [#89](https://github.com/4IRL/chores4irl/issues/89) |
| F16 | Android swipe style: threshold as a fraction of bar width | CR-#23 (part) | C · List UX | S | — | [#90](https://github.com/4IRL/chores4irl/issues/90) |
| F17 | Off-Cloudflare D1 backup export (scheduled) | (gap vs CR backups) | E · Ops | S | — | [#91](https://github.com/4IRL/chores4irl/issues/91) |

**Tally:** bugs 4 · features 23 · total **27 points**.

**Focus path:** B1 → B2 → B3 → B4, then F2 → F7 → F8 → F9 → F10. The bugs come first, then the
migration safety net, then the field removal and the sort it unblocks. F1 and F3–F6 are
independent quick wins and can be interleaved after the bugs.

### Tracks
- **A · Bugs:** defects chores4irl ships today. Fixed in turn, before features.
- **B · Form & feedback:** add-mode default and the toast.
- **S · Status & sort:** CR-#32 → CR-F4 → CR-F16 → CR-F17 lineage.
- **C · List UX:** search, clear-✕, deck, scroll chrome, swipe.
- **D · Sync & recovery:** cross-device freshness (F3), undo and redo.
- **E · Ops:** deploy safety and backups.

## Schedule (suggested, 2026-10-16)

Mirrored on the [project board](https://github.com/orgs/4IRL/projects/2) Roadmap view through the `Start date`, `Target date`, `Days` and `Lane` fields. Durations are working days: S = 1, M = 2. That pace matches chores-reaper, which shipped about one feature per day including review and PR.

- **Lane 1 · main path** runs bugs B1–B4 in turn, then the status-and-sort chain and undo/redo.
- **Lane 2 · worktree** runs in parallel in its own git worktree (`scripts/worktree.mjs` gives it its own ports and local D1). It holds items that don't touch the same files as Lane 1 on the same days.

| Week of | Lane 1 · main path | Lane 2 · worktree |
|---|---|---|
| Oct 19 | B1 · B2 · B3 · B4 · F1 | F2 (CI) · F17 (backup) · F15 (CSS) · F16 (Android swipe) · F4 (search) |
| Oct 26 | F7 (Mon–Tue) · F8 (Wed–Thu) · F9 (Fri) | F3 (Mon) · F6 (Tue–Wed) · F5 (Thu) · F13 (Fri→) |
| Nov 2 | F10 (Mon–Tue) · F11 (Wed–Thu) · F12 (Fri) | F13 (→Mon) · F14 (Tue) |

**Why the lanes are split this way**
- F2 runs first in Lane 2 because F7's migration needs it.
- Lane 2 stays on CI, CSS and other isolated work until B4 lands. Then it takes the `ChoresView` features.
- F5 waits for F7, so it doesn't add a clear-✕ to the Details field that F7 removes.
- **Overlap to watch:**
  - **F9 and F13:** both edit `ChoresView` layout, at the top and bottom of the list.
  - **F10 and F14:** F10 changes sort state and F14 adds the scroll button.

  Merge Lane 1 first and rebase Lane 2.
- Done by about 2026-11-06, with 15 working days on the critical path (Lane 1).

## Not ported (decided)

| Source | Why |
|---|---|
| CR-#24 room datalist (+ its mobile follow-up) | Rooms here are managed D1 entities chosen by native `<select>`, which is already correct on phones. |
| CR-F22 overlay thumb + full-bleed | Phones already draw fading overlay scrollbars. Only the CSS subset (F15) is worth taking. |
| CR-#23 direction swap + progressive reveal | This app's per-user `android` swipe style already does this. Only the threshold (F16) remains. |
| CR-F6 `c4i.local` hostname | Pi host config. This app is on `chores.4irl.app`. |
