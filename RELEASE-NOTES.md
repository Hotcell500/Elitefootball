# 1.24.0 – Public sharing + Match Centre redesign
Share a tournament as a read-only, professional visitor page (`/tournament/<id>`), backed by Netlify Functions + Supabase. Match Centre redesigned; fixture action buttons wrap. Setup: DEPLOY-NETLIFY-SUPABASE.md. Not tested against a live Netlify/Supabase account or a real Android phone (see TEST-REPORT).

# Release notes

## 1.23.0
Virtual and Real-life tournament categories, Match Centre, live match progress, optional match statistics, real-life statistics and match report image. Additive migration; existing tournaments stay Virtual. See MIGRATION-1.23.0.md. Mock data and headless Chrome only.

## 1.22.0
ELITE AI identity, greetings, scope, format guidance and context-aware chips. No tournament calculations changed. Mock data, faked Gemini, headless Chrome only: answer quality from live Gemini is untested.

## 1.21.0
Banter Card now follows the v2.4.0 design: heading + banter note, editable before drawing, teams and score shown. Mock data and headless Chrome only.

## 1.20.1
Banter card shows the real score and matches its heading to the line. AI insight image gets a Key factors switch. Tested with mock data and headless Chrome only.

## 1.20.0
Team AI chat on every team (Teams screen). Own history per team; team chips, WhatsApp post and Banter Card from the team's latest result. Tested with mock data and a faked Gemini only.

## 1.19.2
- Banter card without the score heading; larger banter text.

## 1.19.1
- ELITE AI sounds like the original football pundit again, and every AI feature now shares that one personality.

## 1.19.0
- Banter card is now a Graphics Studio template (Fixtures group) with headline box, Write with AI, and Portrait / Square / Landscape.

## 1.18.5
- Suggestion chips visible again (one scrollable row).

## 1.18.4
- Analysis answers follow the 1.17.6 insight style (verdict, evidence, caveat), picked by the AI per question.

## 1.18.3
- ELITE AI answers freely and thoughtfully (no fixed template), with your tournament data as the source of truth.

## 1.18.2
- Enter adds a new line on phones, in-app dialogs instead of browser pop-ups, spec-style WhatsApp posts, rewrite requests refine the last answer, dynamic scrollable chips.

## 1.18.1
- Enter sends on mobile, league storylines for the AI, single-match WhatsApp posts, Banter Card from the table chat, per-key usage.

## 1.18.0
- ELITE AI overhaul: several Gemini keys with automatic or manual switching, five personalities, chat history, an AI RESPONSE button on every fixture, automatic reactions to new results, WhatsApp-ready posts and a locally drawn Banter Card. Image generation is gone; the AI writes words, the app draws.
- Opinion questions now reach Gemini instead of being answered with a table.
- Needs live checking on your phone: Gemini replies, share sheet, downloads.

## 1.17.6
- ELITE AI composer redesigned: one rounded box with an auto-growing text area, Attach image (images only) and Send / Stop; Send is disabled while empty. Pictures are shrunk on the phone and sent to Gemini only for analysis; no image generation.
- The Gemini model name in chat messages and insight cards is replaced by a robot icon (the name shows on long-press as a tooltip; a fallback model is still flagged).

## 1.17.5
- Fixed: Standings by matchday only counts a points deduction or bonus from the date it was recorded, so earlier matchdays no longer show it early.
- "PTS" is now "Points" in tables, cards, team list (CSV column names are unchanged so existing spreadsheets keep working).
- Icons replace text glyphs and plain labels: Previous/Next arrows, Studio field labels (category, group, matchday, match, watermark), AI sparkle and setup-step ticks.

## 1.17.0
- Champions category now holds the League leaders, 2nd and 3rd place cards; old winners/2nd/3rd cards removed.
- New Standings card (table by matchday); column checkbox fix; Previous/Next buttons under the preview; AI insight image redesigned.
- Fixed: points-adjustment badges (-3 / +1) in league tables no longer overlap the WIN% column; PTS column widens and numbers shift left when badges are shown.
- League leaders, 2nd place and 3rd place cards (new design, huge faded team name behind the crest, gold / silver / bronze banner).
- New Top Three standings card replaces the podium card (old podium ids open Top Three).
- Full-time card redesigned; new single Fixture card (upcoming match) with a toggleable AI panel, in Match insights and Graphics Studio. Matchday list variant renamed "Matchday".
- Watermark: one Off / Small / Large setting shared by Settings, Graphics Studio and Match insights; Off now hides it everywhere (a legacy Off no longer overrides the choice).

## 1.16.0
Broadcast card redesign to the reference style, League leader card, badges instead of asterisks. Checked in headless Chrome only; not on a real Android phone.

## 1.15.0
Fixture card, four fixed themes, custom theme editor on all cards, per-export watermark (Off/Small/Large), AI-panel switch, DQ badge overlap fix. Mocked-data browser run only; not tested on real Android.

## 1.14.0
Analyst-style structured AI insight, prediction vs real outcome on score cards, icon-only message tools, icon suggestion rows, badge markers instead of `*` in tables, image-capability answer, non-overlapping AI insight image. Verified with mocked Gemini only; real Gemini and real Android were not testable here.


ELITE AI redesign (match insight pane, all-tournament knowledge, structured replies, image creation, redesigned AI page), AI insight and Aggregate image cards, 3 recent themes. Details in CHANGELOG.md. No database change since 1.12.0; your data is untouched.

**Not verified:** real Gemini output (including the image model: it may not be available for your key), and a real Android keyboard. The flicker fix targets the likely causes and was checked in desktop Chrome only.

# (previous) v1.12.0 – release notes

**ELITE AI with Gemini**, a redesigned Full-time card, the QUIZNova font stack and a card clean-up (1st place card removed). Full details in CHANGELOG.md; setup in AI-SETUP.md.

## Migration 1.12.0
Schema v2 to v3 adds four empty tables (`ai_settings`, `ai_conversations`, `ai_requests`, `ai_cache`). Nothing existing is changed or deleted. AI needs internet and your own Gemini API key; without a key everything else works as before.

## Known limitations 1.12.0
Gemini was never called for real in testing (no network from the build environment); it is covered by mocked tests. The default id `gemini-3.5-flash-lite` may not exist for your key: the app then tells you and lets you choose. Not tested on a real Android device. The API key lives in the browser on this device (see AI-SETUP.md for a proxy).

# (earlier) v1.11.0 notes

New: extra points (green +), readable text backup with markers, duplicate detection in restore preview, CSV earned/deducted/extra/form columns, Edited label on results, optional extra time (AET).

## Migration
No database version change. Open the app and your data is untouched. Old deductions are read as deductions; new fields are optional. Older backups (JSON) restore as before. v1.4.0 `pointDeductions` records are not auto-converted.

## Moving data from Code Studio to Chrome
Data Management → Download readable backup (.txt) or Copy backup text. In Chrome: Paste backup text (or Choose file). Review the preview (duplicates are flagged), then restore.

## Known limitations
Not tested on a real Android WebView. Winner-changing knockout edits are refused. No custom zones editor. Extra points cannot be converted to a deduction; remove and re-record.

## v1.11.0 highlights
- Minimal Champions cards that follow the theme, new Team colours theme, Podium card, Full-time card for any completed match. No database change.

## v1.10.0 highlights
- Champions cards (winners, 1st, 2nd, 3rd) and an uncluttered Top 10 table. No database change.

## v1.9.3 highlights
- Watermark = centred bold word plus optional scattered diagonal pattern; sliders match the Picture tint slider.

## v1.9.2 highlights
- Single bold centred, fainter watermark with strength and size sliders; collapsible Watermark card in the Graphics Studio.

## v1.9.1 highlights
- Studio flicker/theme-reset fixed, Processing… preview screen, watermark on all exported images, Broadcast overlap fixed, boxed team-card panels, Teams list shows unassigned teams in group tournaments. No database change.

## v1.9.0 highlights
- Dark mode (top-bar switch, Light/Dark/Auto in Settings), new Classic poster theme, redesigned Broadcast poster theme. No database change.

## v1.8.2 highlights
- Team and match card images fixed (five recent results, boxed deduction reasons, padding, recent meetings); win rate added across the app; coloured left bars on match rows.

## v1.8.1 highlights
- Team card, match history, match insight and head-to-head popups (and their images) redesigned with soft boxed rows, tiles and chips, plus extra details.

## v1.8.0 highlights
- Graphics Studio posters redesigned: all text boxed in soft theme-tinted chips, summary tiles, legend chips, boxed rows and panels (details in CHANGELOG).

## v1.7.6 highlights
Overlap pass (toasts, popup spacing), soft select fields in popups, redesigned Custom background card.

## v1.7.5 highlights
Stable column widths with short names, compact row summary fix, flicker-free table switching, Create knockout on Fixtures, keep-or-wipe choice when regenerating.

## v1.7.4 highlights
Back key closes popups; Teams summary form row horizontal, deduction/bonus/DQ marks; compact table rows open the summary only.

## v1.7.3 highlights
Compact table fixed (names, grouped columns), Teams summary on tap, redesigned Upcoming fixtures, penalties beside the score everywhere, Flashscore-style knockout bracket with round tabs (single or two-leg).

## v1.7.2 highlights
Graphics Studio: three redesigned themes (Broadcast, Navy & gold, White) plus a richer Custom theme, and a redesigned preview before export. See CHANGELOG.

## v1.7.1 highlights
Statistics, Tournaments, Data, Settings, forms, tabs and dialogs refreshed. See CHANGELOG.

## v1.7.0 highlights
Phase 2 part 1: design layer, subtle motion, Dashboard rows, Teams cards. See CHANGELOG.

## v1.6.5 highlights
Disqualification (DQ badge, 3-0 forfeits, next team qualifies, reversible before the bracket) and a Flashscore-style Results page. See CHANGELOG.

## v1.6.4 fixes
Team card title, full-row zebra, compact short names, Matchdays Flashscore list, one-row action buttons, WebView dialog footer clearance. See CHANGELOG.

## v1.6.3 highlights
Organiser wildcard (Standings → under the table), Flashscore-style Fixtures list, H2H badges, tighter zebra table. Phase 2 (full redesign of every page and the Graphics Studio themes) is not part of this release.
