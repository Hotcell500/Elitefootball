# 1.24.0 test report
- Node: 144 passed / 0 failed / 74 skipped (adds sanitizer allow-list, wrong passcode 401, publish, no duplicate rows, share-id conflict 409, revoke 404, oversize 413, not-configured 503).
- Chrome suite: 215 passed / 0 failed. Overflow check at 360 px: clean.
- Acceptance (Playwright, two separate browser contexts, local simulator `tests/share-sim.mjs` = real function handlers + in-memory fake Supabase): publish a real-life tournament, open the link in another browser, standings/fixtures/match details with recorded stats and events, update a result and see the public page change, stop sharing -> page "not available" and API 404, no horizontal overflow at 390 px, desktop 1280 px layout, no secrets in the public response.
- NOT tested: real Netlify deploy, real Supabase, edge-cache timing, real Android device. Service worker was blocked in the test browser; its bypass rule is a code change only.
- Note: the site publishes the project root, so source files (not secrets) are downloadable; secrets exist only as Netlify env vars.

# Test report

## v1.23.0
Node 141/0 (74 browser-only skipped). Chrome suite 215/0 including new reallife tests: virtual league, real league (score only, live, half-time, full-time, postponed, missing stats), standings unchanged by live matches, backup/restore of both categories, and a real 3 -> 4 migration. 390 px UI run in headless Chrome: create real tournament, live row, Match Centre, Full-Time form, statistic bars, report image rendered. Not tested: real Android, printing/export on device.

## v1.22.0
Node 136/0 (69 skipped). 10 acceptance scenarios run at 390 px with a faked Gemini: routing (chat vs data engine), first-turn vs ongoing notes in the prompt, chips per context. The wording and formatting of real answers depends on live Gemini and is not tested.

## v1.21.0
Node 133 passed, Chrome suite 202/0, overflow clean / 0 failed / 69 skipped. Playwright 390 px with a faked Gemini: chat banter chip, edit form, card drawn (checked the PNG), Graphics Studio banter template. Not tested: real Android and live Gemini.

## v1.20.1
Banter portrait render checked (score pill); insight export Key factors switch toggled in headless Chrome; suites below re-run.

## v1.20.0
Node 131 passed / 0 failed / 69 skipped (browser-only). Chrome suite 200/0. Overflow check at 360 px clean. Playwright at 390 px with a faked Gemini: Team AI button (20 on the sample), team-only prompt context with head to head, chips, WhatsApp post, own history. Not tested: real Android and live Gemini.

## v1.19.2
Renderer-only change, checked visually in portrait, square and landscape. Node 130/0, Chrome 199/0.

## v1.19.1
Node 130/0, Chrome 199/0. Faked-Gemini browser run still passes (routing, chips, WhatsApp, history, dialogs, banter, auto reaction). Real answer tone needs your phone with live Gemini.

## v1.19.0
Browser check at 390 px with a faked Gemini reply: template appears, Write with AI fills the headline, Square renders, switching to another template restores Portrait/Landscape. Node 129/0, Chrome 198/0, overflow clean.

## v1.18.5
CSS fix for chips, checked visually at 390 px (row height 50 px, scrolls sideways). Node 129/0, Chrome 198/0.

## v1.18.4
Prompt change only. Node 129/0; Chrome 198/0. Live answer quality needs your phone.

## v1.18.3
Prompt and temperature change only. Node 129/0 and Chrome 198/0. Answer quality needs live Gemini on your phone; it cannot be judged from the sandbox.

## v1.18.2
Node: 129 passed / 0 failed / 69 skipped. Chrome suite: 198 passed / 0 failed. Overflow at 360 px clean. Browser check with faked Gemini at 390 px: WhatsApp post layout, rewrite request goes to Gemini, chip "Make it funnier" goes to Gemini, rename and delete use in-app dialogs (no native pop-ups fired), history search, banter card and poster from chips, automatic reaction for new result only. NOT tested: real Gemini wording, real Android keyboard behaviour.

## v1.18.1
Node: 128 passed / 0 failed / 69 skipped. Chrome suite: 197 passed / 0 failed. Overflow check at 360 px clean. Extra browser check with faked Gemini: table request stays local, opinion question reaches Gemini with storylines in the prompt, chips, history search, WhatsApp block, banter card opens from the table chat, an automatic reaction is created for a new result and not for a correction. No real Gemini or Android.

## v1.18.0
Node: 127 passed / 0 failed / 69 skipped. Chrome suite: 196 passed / 0 failed. Overflow check at 360 px clean. Key rotation verified with faked Gemini responses (Playwright); Banter Card rendered in headless Chrome with sample data. NOT tested: real Gemini calls (sandbox cannot reach the API) and real Android devices (share sheet, downloads, keyboard).

## v1.17.5
Node: 123 passed / 0 failed / 70 skipped. Chrome suite: 193 passed / 0 failed. Overflow check at 360 px clean. Headless Chrome with sample data only; no real Android or Gemini testing.

## v1.17.0
Node: 123 passed / 0 failed / 70 skipped. Chrome suite: 193 passed / 0 failed. Overflow check at 360 px clean. Cards rendered in headless Chrome with sample data only; no real Android or Gemini testing.

## 1.16.0
Node 123/0 (70 skipped), Chrome 193/0; visual check of Match insight, Top 10 table and League leader in Broadcast.

## 1.15.0
Node 123 passed / 0 failed / 70 skipped. Chrome suite 193 / 0. Browser screenshot run of the export dialog (themes, watermark, custom editor, Fixtures). Not tested: real Android, real Gemini.

## 1.14.0
Node: 123 passed / 0 failed / 70 skipped (browser DB tests). Headless Chrome suite: 193 / 0. Overflow check at 360 px: none. Mocked-Gemini UI run (insight, ledger strips, images, chat). Not tested: real Gemini, image model, Android.


| Run | Result |
|---|---|
| `node tests/run-node.mjs` | 117 passed, 0 failed, 70 skipped (database tests need a browser) |
| Headless Chrome, `tests/index.html` | 187 passed, 0 failed |
| Mocked-Gemini UI runs, 390 px: assistant, structured fixtures, tournament picker, match insight pane, follow-up chat, AI insight image variant, Image dialog over the chat, aggregate swap (with a rematch added to sample data), AI settings tabs | worked, no console errors |

New automated tests: structured markdown blocks, pipe-safe table cells, tournament detection and "which tournament" prompt, image intent (app graphic vs AI art), 3-theme list, image generation (mocked). Not tested: real Gemini or its image model; real Android keyboard.

# Earlier report – v1.12.0

| Run | Result |
|---|---|
| `node tests/run-node.mjs` | 112 passed, 0 failed, 69 skipped (database tests need a browser) |
| Headless Chrome, `tests/index.html` (incl. IndexedDB and 17 new ELITE AI tests) | 181 passed, 0 failed |
| Overflow audit incl. the new ELITE AI page, 320 / 390 / 1280 px | no overflow, no console errors |
| UI run with **mocked** Gemini (headless Chrome, 390 px): floating button, assistant sheet, local table answer, no-key state, key save, model list, default-model 404 then fallback, general reply, match insight card | worked, no console errors |

## ELITE AI: what the tests prove and do not prove
Covered (mocked `fetch`): default model used first; key only in a header, never in URL, body or history; fallback when the default is unavailable (model that answered is recorded and shown); no fallback when disabled; rate-limit cooldown blocks further calls; invalid key never falls back; no key means no request; cancellation is not logged as a failure; model list filtering; connection test; analysis JSON validation (probabilities sum to 100, max 3 scores, confidence capped on thin data); cache key changes with stats/results/settings and stale analyses are replaced; table markdown keeps the app order with * and +; local assistant intents; markdown escapes HTML.
**Not tested:** real Gemini responses or quota, the real model id `gemini-3.5-flash-lite`, a real Android device or keyboard behaviour (only a visual-viewport based layout was checked in desktop Chrome).

# Earlier report – v1.11.0

All numbers below come from runs in this build session.

| Run | Result |
|---|---|
| `node tests/run-node.mjs` (pure-logic tests) | 104 passed, 0 failed, 59 skipped (database tests need a browser) |
| Headless Chrome, `tests/index.html` (all tests incl. IndexedDB) | 163 passed, 0 failed |
| Headless Chrome with an Android-WebView user agent: CSV export, poster export, copy backup → paste into a fresh browser profile → restore | save sheet appeared for CSV (text) and poster (image); pasted backup validated and restored, 20 table rows; no console errors |
| Team card "View image" theme picker (3 themes, choice remembered) | worked, no console errors |
| Horizontal-overflow audit, 11 routes + League Table, at 320, 360, 375, 390, 412, 430, 768, 1280 px (sample data) | no overflowing element, no console errors |
| Knockout flow screenshots: 16 qualifiers, two legs + third place, and single leg, on the 2026 import | league completed, bracket created, no console errors |

## Covered by automated tests (tests/v15-tests.js and existing files)
Deductions (earned/deducted/official, re-ranking, soft void with backup, validation); form from league matches only; qualification zones; tournament validators (qualifiers 2..teamCount, away goals only with two legs); seeding 1v16…8v9; two-leg home/away reversal; aggregate; away goals off by default; level ties; manual decision; third place; refused winner-changing edits; leg-2-needs-leg-1; post-seeding edit guard; 2026 import validation (checksum, counts, ids, unique short codes); merge into a DB holding another tournament; re-import creates a copy, never overwrites.

## Checked visually (Chrome screenshots at 320–390 px)
Results page, compact/expanded league table, create-knockout confirmation, two-leg bracket, tournament form (fixed an overflow found here).

## Not tested
- Real Android / iOS devices and phone WebViews (only desktop Chrome with mobile viewports).
- Service-worker offline behaviour was not re-tested after the cache version change (tests ran with service workers blocked); the precache list was checked to include every JS/CSS file.
- Manual visual pass of: deduction dialogs, image preview, select-sheet outside tap, full-table mode with full names (covered only by code review and logic tests).
- Poster/CSV exports do not yet show ✳️ deductions or qualification zones.
- Zones editor UI does not exist (`settings.zones` is read but not editable).
- Winner-changing knockout edits are refused, not confirmed and cascaded.

## v1.5.1 notes
- Real Code Studio / Android WebView was **not** available here. The fallbacks were tested with a WebView-style user agent in desktop Chrome; whether Code Studio itself blocks downloads, share or clipboard is untested. The save sheet is designed so at least one path (select-and-copy text, press-and-hold image) works without any of those APIs.
- Overflow audit re-run at 320, 390 and 1280 px after the form, sidebar and standings changes: clean.

## v1.5.2 notes
- New test: knockout gate (5 of 6 locked; postponed locked; completed without result locked; non-numeric result locked; unlocked with counts when all valid).
- Checked in headless Chrome with a 360 px mobile viewport: table scrolls sideways (scroll width 780 inside a 334 px wrapper, page itself 360, no page overflow); the points number is centred with 0 px offset for rows with and without the `*` marker; the poster has a FORM column and a clean footer; the save sheet keeps its width with data-management.css and forms.css blocked.
- Overflow audit re-run at 320, 390, 768 and 1280 px: clean.
- Not tested: a real Android WebView (the overlap you circled could not be reproduced in desktop Chrome, so the fix targets the most likely cause).
- Not measured by an automated test: PTS alignment (checked by a one-off browser script, not part of the suite).


## Added in v1.6.0
Extra-points engine and marker, validation, DB audit trail and reversal, CSV columns, text-backup round trip with parser markers, duplicate detection, version validation, extra-time setting.

Not tested: real Android WebView / device, offline update after the cache bump, the AET dialog and the new buttons visually on a device.

v1.6.1 check: measured in Chrome (390 px): both tables have overflow-x auto, 780 px content in a 364 px viewport, no sticky cells; a wheel-style scroll gesture moved scrollLeft by 250 px. Synthetic touch swipes do not work in this headless setup even on a plain control element, so a real finger swipe was not verified.

v1.6.3: wildcard database test added (reason, merit duplicate, extra entrant, lock). Chrome 162/0, Node 104/0 (58 skipped). Fixtures page, wildcard panel and card headers checked visually in Chrome at 390 px only; not on a real device.

v1.6.4: Chrome 162/0, Node 104/0 (58 skipped). Zebra rows, compact short names, Matchdays list and action row checked visually in headless Chrome at 390 px only; not on a real device.

v1.6.5: disqualification database test added (reason, 3-0 forfeits, next team qualifies, wildcard rejected, reinstate, locked after bracket). Chrome 163/0, Node 104/0 (59 skipped). Disqualification flow and the Results page checked visually in headless Chrome at 390 px only; not on a real device.

v1.7.0: Chrome 163/0, Node 104/0 (59 skipped). Dashboard and Teams checked visually in headless Chrome at 390 px only; motion not verified on a real device.

v1.7.1: Chrome 163/0, Node 104/0 (59 skipped). Statistics, Tournaments, Data, Settings and a dialog checked visually in headless Chrome at 390 px only; not on a real device.

v1.7.2: Chrome 163/0, Node 104/0 (59 skipped). Theme test updated (three presets plus custom, legacy ids mapped). Rendered the league table in all four themes and the team image preview in headless Chrome at 390 px; not on a real device. Poster themes other than the league table and team card were not re-rendered one by one.

v1.7.3: Chrome 163/0, Node 104/0 (59 skipped). No new automated tests: layout changes were checked in headless Chrome at 390 px (compact table with full and short names, Teams summary, Upcoming card, penalties on Dashboard/Results/Fixtures, bracket tabs for one-leg and two-leg ties, no horizontal overflow). Not tested on a real Android device.

v1.7.4: Chrome and Node suites re-run (Chrome 163 passed, 0 failed; Node 104 passed, 0 failed, 59 skipped). Back-key behaviour checked in headless Chrome with history navigation: dialog, dialog closed by its X button, side menu, menu then page change, dropdown sheet. Not tested with a real Android Back key.

v1.7.5: Headless Chrome at 360-390 px: column positions identical with full and short names; compact row tap opens the summary and no dialog; table switch keeps the page nodes; page-entrance class removed after 1 s; Create knockout disabled then enabled and opens its dialog; Back closes it; regenerate with keepManual kept the hand-added fixture and its result (380 fixtures, as expected). Suites: Chrome 163 passed, 0 failed; Node 104 passed, 0 failed, 59 skipped. Not tested on a real device.

v1.7.6: automated overlap/clipping scan (headless Chrome, 320/360/390 px) of all pages and about 15 popups; the remaining hits were sticky/scrolling false positives checked by eye. Suites: Chrome 163 passed, 0 failed; Node 104 passed, 0 failed, 59 skipped. The scan covers geometry only; it cannot judge looks. Not tested on a real device.

v1.8.0: all 12 poster templates rendered in headless Chrome (broadcast, navy, white; portrait and landscape; bracket with 1-leg knockout) and checked by eye. Node 104 passed / 0 failed / 59 skipped; Chrome suite 163 passed / 0 failed. Not tested on a real Android device.

v1.8.1: team card, match history and match insight popups checked in headless Chrome at 320/360/390 px (no horizontal overflow, no console errors); team and match card images rendered and checked by eye. Node 104 passed / 0 failed / 59 skipped; Chrome suite 163 passed / 0 failed. Not tested on a real Android device.

v1.9.0: team, match and history card images and the league table poster rendered and checked by eye; popups checked at 360 px. Node 104 passed / 0 failed / 59 skipped; Chrome suite 163 passed / 0 failed. Not tested on a real Android device.

v1.9.0: dark-mode contrast audit (scripted, computed colours) on dashboard, table, teams, fixtures, matchdays, results, statistics, graphics, data, settings and tournaments at 360 and 390 px; remaining flags are team-coloured crest initials (given a text shadow). Team and match popups checked by screenshot in dark. Not tested on a real Android device.
