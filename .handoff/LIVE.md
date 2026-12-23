# Live Handoff

## Goal
Dentist's offline-capable oral health screening PWA: DMFT/dmft, PUFA/pufa,
CPITN, oral cancer screening. GitHub Pages frontend + Google Apps
Script/Sheets backend. Must work with zero connectivity in field camps.

## State
- Repo default branch `claude/nice-goldberg-d7pv4c` (no `main`, no PR
  possible/made). Full PWA built, Gender->Sex rename done, Sheet-columns
  lazy-creation bug fixed (doGet + testSetup()) - all from earlier sessions.
- This session: created Google Sheet "Oral Screening Data" (user's Drive)
  for the user, but could NOT bind/deploy Apps Script to it or write
  headers (no Apps Script API access; Sheets MCP connector got
  permission-denied on a Drive-created spreadsheet it didn't make itself)
  - still needs user's manual Extensions>Apps Script setup.
- GitHub Pages enable attempt blocked by proxy (repo-settings API path not
  permitted) - gave user manual Settings>Pages steps instead.
- Did a code-grounded UX review (8 findings, prioritized by data-loss risk).
- Implemented + shipped the top 2: draft autosave (commit bc4602d) and
  sync-failure-reason surfacing (same commit). Verified via real Playwright
  runs (mock Apps Script servers: invalid_access_code / network-unreachable
  / ok) - all passed, then pushed.

## Key decisions (why)
- Draft only starts autosaving from the dmft step onward (not during quick
  patient-info entry) - avoids cluttering home screen with near-empty drafts.
- Single-draft-slot design (localStorage, not IndexedDB) - simplest fix for
  the actual risk (losing a half-charted exam), not a multi-draft system.
- "+New Screening" with an existing draft now confirms before overwriting;
  discard also confirms - cheap native `confirm()`, no new modal UI built.
- sync.js describeFailure() maps known Apps Script error codes
  (invalid_access_code, server_not_configured, etc.) to human text; falls
  back to the fetch error message for network failures.

## Gotchas
- A PostToolUse formatter hook rewrites whole-file quote style on every
  Edit, inflating diffs far beyond the actual logic change - cosmetic only.
- Google Sheets MCP connector can't write to spreadsheets Drive's connector
  created - cross-connector permission boundary, not a propagation delay
  (confirmed via repeated retries).

## Open questions / next steps
- User's "Give me the link" from an earlier turn was answered (repo URL +
  Pages URL pattern) but Pages enablement + Apps Script binding are still
  pending on the user's side.
- 6 more UX findings from the review not yet actioned (hardware back
  button, no confirm before discard mid-wizard [now partly covered by
  draft persistence], no record editing, no step validation before
  Review, generic toast-only errors, lowercase sex in review text) -
  offer if user wants more.
