# Changelog

## 1.1.0 — 2026-12-27

- Updates the DSH compatibility declaration to `^0.4.0-rc.1` (verified on DSH 0.4.0-rc.1), restoring loading after DSH refused 1.0.1 as incompatible.
- Verified on 0.4.0-rc.1: the view-options item is injected, the three-column grid and full-row groups render, opened workspaces and the selected session keep their accents, the sidebar opens at its 420px maximum, and the toggle state persists.
- Fixes the dark-theme tile background. The old selectors put `body[data-ds-dark-theme]` before an `html[...]` scope, so they could never match; the tile palette now switches through `html:has(> body[data-ds-dark-theme])`.
- The client module format, menu DOM, workspace row class suffixes and sidebar drag handle used by the plugin remain compatible in 0.4.0-rc.1.
- Confirmed keyboard arrow navigation reaches the injected Grid item on 0.4.0-rc.1, and removed the outdated keyboard limitation from both READMEs.

## 1.0.1 — 2026-11-20

- Adds the `repository`, `bugs` and `homepage` fields, so the npm page and any market listing link to the public source repository.
- No runtime change: `lib/` is identical to 1.0.0.

## 1.0.0

- Packaged as an installable bundle (`dsh.bundle.patch`) with title, description, detail image and icon, so it appears in **Plugins** and can be enabled, disabled or removed there.
- Same behavior as the 0.1.0 local prototype: a **Grid (3 columns)** item in the workspace view options menu, tile layout for workspaces without sessions, accent highlight for the opened workspace and the selected session, and the sidebar opened at its 420px maximum on startup.
- The menu label follows the browser language (Chinese or English).
- The injected menu item now also updates its accessible label and, when the row is checkable, `aria-checked`.
- The toggle still reads and writes `dsh.workspaceGrid.enabled`, so the existing state is kept.

## 0.1.0

- Local prototype mounted from `~/.dsh/local-plugins/workspace-grid` by a hand-written patch line.
