# Live Handoff

## Goal
Dentist's offline-capable oral health screening PWA: DMFT/dmft, PUFA/pufa,
CPITN, oral cancer screening. GitHub Pages frontend + Google Apps
Script/Sheets backend. Must work with zero connectivity in field camps.

## State
- Repo default branch `claude/nice-goldberg-d7pv4c` (no `main`, no PR
  possible). Full PWA built from earlier sessions.
- Still pending on the user's side (can't be done from this session): bind
  Apps Script to the "Oral Screening Data" Sheet (Extensions > Apps
  Script, paste CURRENT Code.gs from this branch - see below) and enable
  GitHub Pages (Settings > Pages > Deploy from branch, proxy blocks the
  API route for this).
- Did a code-grounded UX review (8 findings). Shipped 4, one per explicit
  user ask, each Playwright-verified then pushed: draft autosave +
  sync-failure-reason surfacing (bc4602d), hardware back button (a3607ed),
  edit-after-save (5cb498c).
- IMPORTANT: 5cb498c changed apps-script/Code.gs - doPost's duplicate-id
  handling now overwrites the Sheet row instead of silently skipping it,
  needed so an edited+resynced record actually updates the Sheet. Any
  future (re)deploy must use the current Code.gs, not an earlier copy.

## Key decisions (why)
- Single-draft-slot autosave (localStorage, from dmft step onward) -
  simplest fix for the real risk (losing a half-charted exam). New
  screening/discard both confirm via native `confirm()`.
- sync.js describeFailure() maps known Apps Script error codes to human
  text; falls back to the fetch error message for network failures.
- Back button: every forward nav pushes one history level; every backward
  UI action calls history.back() instead of its own step logic, so one
  popstate handler drives hardware back and on-screen back identically.
- Edit-after-save: Edit button deep-clones the saved record into `wizard`
  (shape already matches 1:1) and reuses the new-screening submit path -
  buildFinalRecord() already unconditionally resets syncedAt, so editing
  naturally re-queues for sync with no special casing. editingRecordId
  rides in the draft payload so a resumed mid-edit isn't mistaken for new.

## Gotchas
- A PostToolUse formatter hook rewrites whole-file quote style on every
  Edit, inflating diffs far beyond the actual logic change - cosmetic only.
- Google Sheets MCP connector can't write to spreadsheets the Drive
  connector created - cross-connector permission boundary, not a lag.

## Open questions / next steps
- Settings-Save/Submit-Screening still call goHome() directly (not via
  history.back()), leaving harmless "phantom" history entries - at most
  1-2 extra back presses needed from Home before exit. Not worth fixing.
- 4 more UX findings not yet actioned (no step validation before Review,
  generic toast-only errors, lowercase sex in review text, one more) -
  offer if user wants more.
