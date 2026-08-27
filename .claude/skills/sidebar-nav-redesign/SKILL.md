---
name: sidebar-nav-redesign
description: Redesigns this app's top-navigation-bar shell (App.vue + FilterBar) into a fixed-width vertical left-sidebar SaaS layout with design tokens and consistent spacing. Use when asked to add a sidebar, move navigation to the side, redesign/modernize the nav, make the UI look like a modern SaaS dashboard, or restyle the app shell/layout. Desktop-only, no responsive/collapse behavior.
---

# Sidebar Navigation Redesign

Turns this app's horizontal top-nav shell into a modern SaaS-style vertical left sidebar, with consistent spacing via CSS design tokens. This is an active, checkpointed workflow — work through the phases below in order and do not skip the checkpoint.

Re-read the live files at the start of each run rather than trusting this document's snapshot of them — the app can drift between runs.

## Phase 1 — Analyze Current Shell

Read in full:
- `client/src/App.vue` (template + global `<style>`)
- `client/src/components/FilterBar.vue`
- `client/src/components/LanguageSwitcher.vue`
- `client/src/components/ProfileMenu.vue`
- `client/src/main.js`

Confirm (or note drift from) this baseline:
- `App.vue` renders a horizontal `<header class="top-nav">` containing a logo, 6 `router-link` nav items (Overview `/`, Inventory `/inventory`, Orders `/orders`, Finance `/spending`, Demand Forecast `/demand`, Reports `/reports`), a `LanguageSwitcher`, and a `ProfileMenu`, followed by a sticky `<FilterBar />` and `<main class="main-content"><router-view /></main>`.
- Active-nav-item logic is a manual `:class="{ active: $route.path === '/...' }"` comparison per link, not `router-link-active`.
- `FilterBar.vue`'s `.filters-bar` is `position: sticky; top: 70px; z-index: 90` — hardcoded to sit just below the top-nav's `height: 70px` / `z-index: 100`.
- `LanguageSwitcher.vue` and `ProfileMenu.vue` both position `.dropdown-menu` with `top: calc(100% + 0.5rem); right: 0`.
- No `:root {}` design tokens or standalone CSS files exist anywhere in `client/src` — every color/spacing value is a hardcoded literal, repeated across `App.vue`'s global styles and each view's `<style scoped>`.
- No `@media` queries exist anywhere — the app is fixed-width desktop-only via a repeated `max-width: 1600px; margin: 0 auto` convention (`.nav-container`, `.main-content`, `.filters-container`).
- `client/src/views/Backlog.vue` exists but is **not** routed in `main.js` and **not** linked in nav — its content is duplicated inline inside `Dashboard.vue` instead.

Spot-check the six routed views' `<style scoped>` blocks (`Dashboard.vue`, `Inventory.vue`, `Orders.vue`, `Demand.vue`, `Spending.vue`, `Reports.vue`) for any hardcoded chart/table width that assumes the current centered `max-width: 1600px` column — note these, don't fix them yet.

## Phase 2 — Propose Design

Present the design below to the user as a concrete spec (exact values, not "make it look modern"):

**Layout shell**
- Sidebar: fixed width (see Phase 3 Q1), `position: sticky; top: 0; height: 100vh`, background `#ffffff`, right border `1px solid #e2e8f0` (reuses `.top-nav`'s existing border color), no box-shadow (a full-height rail reads fine with a border alone against the `#f8fafc` page background).
- `.app` becomes `display: flex; flex-direction: row` (currently `column`): sidebar + a content column (`flex: 1; min-width: 0`) wrapping `FilterBar` and `<main class="main-content">`.
- Drop the `max-width: 1600px; margin: 0 auto` centering on `.main-content` and `FilterBar`'s `.filters-container` — that convention centered content under a full-width bar; next to a flush-left sidebar it should just fill the remaining width. Keep existing padding (`1.5rem 2rem`).

**Sidebar internals, top to bottom**
1. Logo block: stack `h1` + `.subtitle` vertically (drop the horizontal `border-left` divider — it separated them side-by-side, not needed stacked), padding `1.5rem`, bottom border `1px solid #e2e8f0`.
2. Nav list: `flex-direction: column; gap: 4px; padding: 1rem 0.75rem`. Each item becomes a full-width block instead of an inline pill, keeping today's padding/weight/size (`padding: 0.625rem 0.75rem; font-weight: 500; font-size: 0.938rem; border-radius: 8px`).
3. The nav list wrapper takes `flex: 1` so the footer block below is pushed to the bottom via normal flex layout — no `margin-top: auto` hacks.
4. Footer utility block: `LanguageSwitcher` + `ProfileMenu`, stacked with `gap: 0.5rem`, top border `1px solid #e2e8f0`, padding `1rem 0.75rem`. **Both components' `.dropdown-menu` must flip from `top: calc(100% + 0.5rem)` to `bottom: calc(100% + 0.5rem); top: auto`** so dropdowns open upward — pinned to the bottom of a tall sidebar, opening downward would render them off-screen.

**Active nav item**
Keep the exact existing colors (`color: #2563eb; background: #eff6ff`). Replace the current bottom `::after` bar with a left `::before` accent bar: `position: absolute; left: 0; top: 6px; bottom: 6px; width: 3px; border-radius: 2px; background: #2563eb` (the nav item needs `position: relative`). Keep the existing `:class="{ active: $route.path === '/...' }"` map as-is — don't refactor working router logic as a side effect of a visual change.

**Design tokens** — add a `:root {}` block inside `App.vue`'s existing global `<style>` (not a new CSS file — there's no precedent for a standalone stylesheet in this Vite/SFC-per-component codebase). Every value below is pulled from colors/spacing already present in `App.vue` today, nothing invented:

```css
:root {
  --color-text-heading: #0f172a;
  --color-text-body: #1e293b;
  --color-text-muted: #64748b;
  --color-text-table: #334155;
  --color-text-table-head: #475569;
  --color-border: #e2e8f0;
  --color-border-light: #f1f5f9;
  --color-border-strong: #cbd5e1;
  --color-accent: #2563eb;
  --color-accent-bg: #eff6ff;
  --color-bg-page: #f8fafc;
  --color-bg-surface: #ffffff;
  --color-warning: #ea580c;
  --color-success: #059669;
  --color-danger: #dc2626;
  --color-info: #2563eb;
  --space-1: 4px;  --space-2: 8px;  --space-3: 12px;
  --space-4: 16px; --space-5: 20px; --space-6: 24px; --space-8: 32px;
  --radius-sm: 6px; --radius-md: 8px; --radius-lg: 10px;
}
```

Leave the badge-variant color pairs (success/warning/danger pastels used by `.badge.*`) as literals — a separate, denser palette not worth forcing into these token names; an optional future pass, not part of this redesign.

Swap existing `.card`/`.stat-card`/`.badge`/table literals for the new `var(--...)` equivalents in place — this should be a zero-visual-change, single-source-of-truth cleanup. Do not use it as an excuse to also adjust spacing values nobody asked about.

## Phase 3 — Checkpoint (blocking)

Before touching any file, ask the user via AskUserQuestion:

1. **Sidebar width** — 256px / 16rem (recommended) vs 240px vs 280px.
2. **Nav icons** — text-only labels (recommended: matches the fact that `client/package.json` has zero icon library — `vue`, `vue-router`, `axios` only) vs hand-authored inline SVG icons per nav item (means hand-drawing 6 icons matching the app's existing minimal stroke style, e.g. `FilterBar`'s reset icon or `LanguageSwitcher`'s globe — real added effort, not a dependency install).
3. **LanguageSwitcher/ProfileMenu placement** — sidebar footer block (recommended, standard SaaS pattern) vs a slim top-right utility strip above the content column (closer to today's position but re-creates a mini top bar).
4. **Confirm exclusions** — leave `Backlog.vue` unrouted/out of the sidebar nav, and leave existing i18n gaps (hardcoded English "Reports" label, untranslated `Reports.vue`/`Backlog.vue`) untouched rather than fixing them as a drive-by — yes/no.

Restate the final locked-in spec in one short paragraph before proceeding to Phase 4, so there's a clear record of what was approved.

## Phase 4 — Delegate Implementation

Per this project's CLAUDE.md mandatory rule, **every `.vue` edit must be delegated to the `vue-expert` subagent** — never edit `.vue` files directly. Delegate as three separate, focused slices so each is independently reviewable:

**Slice A — Shell restructure (`App.vue` only).** New template (sidebar `<aside>` replacing `<header class="top-nav">`, flex-row `.app`, sidebar internals per Phase 2/3), the active-item left-accent-bar CSS, and the new `:root` token block added to the same file's existing global `<style>` in this same slice (tokens land with the shell that first consumes them). Done when: App.vue renders a sidebar + content column with correct active-state highlighting; no other file touched.

**Slice B — Dependent components (`FilterBar.vue`, `LanguageSwitcher.vue`, `ProfileMenu.vue`).** Fix `FilterBar`'s `top: 70px → 0` and drop its `max-width` centering; flip both dropdown components' `top: calc(...)` to `bottom: calc(...)`. Explicitly tell vue-expert to use the `--color-border` / `--radius-lg` / etc. tokens Slice A just introduced rather than re-hardcoding literals in these files. Done when: FilterBar sits flush at the top of the content column; both dropdowns open upward without clipping.

**Slice C — Optional per-view token adoption (only if the user asked for it in Phase 3, or asks later).** One delegation covering all 6 routed views' `<style scoped>` blocks: replace hardcoded literals duplicating now-tokenized values with `var(--...)`, and address any hardcoded-width chart/table issue flagged in Phase 1 against the new (wider) content column. Keep this separable from Slices A/B — it's pure token-hygiene across many files, not part of the structural change, and carries more risk of unintended visual drift if bundled in.

## Phase 5 — Verify with Playwright

Bring servers up via the existing `start` skill rather than reimplementing port-killing/server-launch logic. Then, against `http://localhost:3000`:

1. Navigate to `/` (Dashboard). Snapshot: sidebar present with all 6 items, "Overview" shows the active left-accent-bar + `#eff6ff` fill. Screenshot for a visual baseline.
2. For each remaining route (`/inventory`, `/orders`, `/spending`, `/demand`, `/reports`): navigate, snapshot. Confirm sidebar persists unchanged, only that route's item is active, `FilterBar` sits flush under the sidebar's top edge with no gap/overlap, no horizontal overflow (this also validates dropping the old `max-width: 1600px` centering didn't break anything Phase 1 flagged).
3. Open the `ProfileMenu` dropdown — confirm it renders upward, fully visible, not clipped by the viewport or the sidebar's own bounds. Repeat for `LanguageSwitcher`.
4. Trigger `TasksModal` and `ProfileDetailsModal` via `ProfileMenu`'s dropdown items — confirm both still open/close correctly above the new shell.
5. Check console messages on at least two routes for new errors/warnings.
6. Resize to ~1280px and ~1920px — not to test responsiveness (explicitly out of scope), just to confirm the fixed sidebar + flexible content column doesn't visually break across common desktop widths.

If anything fails, report it back to `vue-expert` for a fix-forward delegation rather than patching it directly.

## Phase 6 — Summarize

Report what changed, restate what was flagged-but-left-alone (`Backlog.vue` staying unrouted, i18n gaps untouched), and suggest natural follow-ups (e.g. "want `Backlog.vue` added as a 7th sidebar item?" or "want Slice C's token-adoption pass across the view files?").
