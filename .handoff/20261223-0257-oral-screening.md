# handoff: oral-screening
project: oral-screening
type: code
generated: 2026-12-23 02:57
goal: Offline-capable oral health screening PWA (DMFT/dmft, PUFA/pufa, CPITN,
oral cancer screening) for a dentist. GitHub Pages frontend (static PWA) +
Google Apps Script/Sheets backend. Must work with zero connectivity in field
camps.

## next-steps  <!-- resume here -->
1. User still needs to do the Google-side setup themselves (not done by
   Claude): create Sheet, paste apps-script/Code.gs, set ACCESS_CODE script
   property, deploy as Web App, enable GitHub Pages (branch
   claude/nice-goldberg-d7pv4c, root folder). Steps are in README.md.
2. Once they've deployed, offer to help verify live end-to-end sync.
3. User's last message was "Give me the link" (ambiguous which link — repo?
   Pages URL? never resolved before handoff triggered) — answer that first
   in the new session if they repeat it.

## state
- done: full PWA built from an empty repo, pushed to `claude/nice-goldberg-d7pv4c`
  — this branch IS the repo's default branch (repo had no prior branches, so
  no `main` exists and no PR was made/possible).
- done: Gender field renamed to Sex, Male/Female only, no silent default
  (index.html, js/app.js, apps-script/Code.gs) — commit 9c8b8e2.
- done: fixed "no columns in my Sheet" bug — Screenings tab/header row were
  only created on first successful doPost (real synced screening), so
  deploying + Test Connection alone left the Sheet empty. doGet() now also
  calls getOrCreateSheet(); added testSetup() helper function in Code.gs so
  user can force-create it from the Apps Script editor without a device.
  Added troubleshooting section to README.md — commit f66dbe5.
- todo: user's own Google Sheet / Apps Script deploy + GitHub Pages enable
  (nothing more for Claude to build until they do this).

## changes
- A index.html, css/styles.css, js/{scoring,db,sync,app}.js,
  service-worker.js, manifest.json, assets/icons/* — initial PWA (commit 84ef4e8)
- A apps-script/Code.gs — Apps Script backend: doGet/doPost, access-code
  check, dedup by record id, Sheet header auto-create (commit 84ef4e8)
- A README.md, docs/CLINICAL-REFERENCE.md — setup steps + WHO criteria/citations
- M index.html:76-81, js/app.js (patient.sex), apps-script/Code.gs — Gender->Sex
- M apps-script/Code.gs:doGet, +testSetup() — create Sheet columns earlier
- M README.md — added Troubleshooting section

## decisions  <!-- carried forward + new -->
- Both child (dmft/pufa) + adult (DMFT/PUFA) via toggle; mixed dentition
  (ages 6-12) -> examiner picks one set, no true mixed chart (scope cut).
- Full interactive 32/20-tooth chart + full 6-sextant CPITN — user's explicit
  choice over quick-count/simplified alternatives.
- Access code + Apps Script URL live in browser localStorage via in-app
  Settings screen, never committed to repo (it's public).
- Sync POST uses `Content-Type: text/plain` (not json) specifically to dodge
  CORS preflight — Apps Script can't handle OPTIONS. Verified working against
  a mock server.
- Anonymized patient ID recommended, not enforced — Sheets isn't HIPAA-grade.
- Sheet columns/header row created lazily (on first write) by original
  design; changed so doGet also creates them, since "just testing" shouldn't
  look broken — rejected keeping lazy-only: too confusing for non-technical
  users doing one-time setup.

## verified
- works: full form flow, offline reload, sync vs mock Apps Script server
  (text/plain CORS workaround), bad-access-code correctly rejected — all via
  real headless Chromium (Playwright), no console errors.
- works: Sex field — exactly 2 selectable options, no silent default,
  live-tested.
- unverified: the doGet Sheet-creation fix and testSetup() — written and
  syntax-checked (node --check on a .js copy) but NOT run against a real
  Apps Script/Sheet, since Claude has no Apps Script access. User needs to
  confirm this actually works once they deploy.
- unverified: real Google Sheet + Apps Script deployment end-to-end (user
  hasn't completed their side of setup yet).

## gotchas
- `.modal-overlay[hidden]` CSS bug already fixed: author `display:flex` beat
  UA `[hidden]` default — explicit `.modal-overlay[hidden]{display:none}`
  added. Watch for this pattern elsewhere if adding new modals/overlays.
- ACCESS_CODE must be set via Apps Script Script Properties, not hardcoded —
  Code.gs is a public template committed to the repo.
- If user deployed Sheet before the Sex rename, old column header was
  "patientGender"; new writes use "patientSex" — may need manual header
  reconciliation on their existing sheet.
- Claude cannot create/deploy Google Sheets or Apps Script projects directly
  (no Apps Script API access) — all Google-side setup is manual steps for
  the user, given in README.md.

## git
- branch: claude/nice-goldberg-d7pv4c (= repo default branch, no main exists)
- uncommitted: clean
- recent: f66dbe5 Create Sheet columns on Test connection, not just first
  sync / 6e2507b chore(handoff): live update / 9c8b8e2 Change Gender field
  to Sex with Male/Female only

## open-questions
- Which link did the user want with "Give me the link"? (repo URL, GitHub
  Pages URL, or something else — never clarified before handoff fired)
- Has the user completed their Google Sheet + Apps Script + GitHub Pages
  setup yet? Unknown as of this handoff.
