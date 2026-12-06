## 1.24.0
- **Public sharing**: Share button on every tournament; read-only visitor page at `/tournament/<id>` (Overview, Standings, Fixtures with matchday navigation, Statistics incl. recorded real-life stats, match details with stats and events). Enable, update, new link, stop sharing, preview, copy, WhatsApp, share sheet.
- Netlify Functions + Supabase backend (`netlify/functions`, `supabase/schema.sql`, `netlify.toml`), see `DEPLOY-NETLIFY-SUPABASE.md`. Allow-list snapshot sanitised on device and on server; passcode stored only in localStorage.
- Match Centre redesigned (scoreboard, action grid, stats card, event timeline); fixture row actions now wrap instead of being cut off.
- Popups follow the on-screen keyboard (Save/Cancel stay on top of it, side by side on phones). Match Centre score is bigger and bolder and shows shoot-outs as 4(4) : 4(3) like the rest of the app. Match details form redesigned in cards.
- Service worker bypasses `/api/`, `/tournament/`, `/public/`.

# Changelog

## 1.23.0
- Tournament categories: Virtual and Real-life (chosen at creation, permanent, separate from the format). The category shows on tournament cards, the dashboard, fixtures, statistics and graphics.
- Real-life matches: venue, referee, kick-off, half-time / extra-time / penalty scores, 12 optional team statistics and goal/card/event entries. Statistics are optional; missing is never 0.
- Match progress: Scheduled, First Half, Half-Time, Second Half, Extra Time, Penalties, Full-Time, Postponed, Abandoned. Live matches are shown distinctly and never count until Full-Time, which uses the existing result engine.
- Match Centre: scoreboard, status, teams, statistic comparison bars, events, half-time and full-time.
- Real-life statistics table (possession and shots averages, conversion, clean sheets, discipline, home/away) that only averages recorded figures.
- Real-life "Match report" image with a conventional broadcast look and the recorded statistics. Virtual graphics keep their identity (the sub-title now names the category).
- Database schema 3 -> 4, additive (see MIGRATION-1.23.0.md).

## 1.22.0
- ELITE AI identity and scope: it introduces itself once at the start of a chat (not again), explains what it can do, answers general knowledge and follows a complete change of subject, and says naturally when the app has no such data or no tournament exists (never invents).
- Greetings, "what can you do", "who are you" and thanks are conversation, no longer answered by the data engine; with no tournament, only genuine data requests get the "no tournament yet" note.
- Response shape is decided by the question (paragraph, table for comparisons, numbered steps, sections for reports, copy-ready WhatsApp); no forced tables or reports.
- Chips follow the conversation: after a greeting (What can you help me do? / Analyse my tournament / Show available tournaments), after standings (title race / improving / compare top three / WhatsApp update), after analysis (Explain the prediction / Compare recent form / Different perspective / Match banter), after a WhatsApp post (funnier / professional / shorter / banter card). Already-asked prompts are skipped.

## 1.21.0
- Banter Card adopted from the v2.4.0 design and architecture: the AI writes the copy (a short heading and a banter note, text only) from its latest reply, you can edit both in a form (with "Rewrite with AI" and a "Show the teams" switch), then the app draws the card locally (Portrait / Square / Landscape). Teams and the real score come from the chat scope, or from the teams named in the text (so the heading always agrees with the banter). Fallback copy is made from the reply when the AI is offline.
- Graphics Studio "Banter card" template now uses the same card, with Heading and Banter note fields and Write with AI.
- Chips: after a banter reply in a match chat, "Banter card" is offered again.
- Removed the older quote-style banter renderer.

## 1.20.1
- Banter card: a finished match now shows its real score between the crests (replacing "VS"), and when the line is about specific teams the card uses the match those teams actually played, so the heading always agrees with the line.
- AI insight image: new "Key factors" switch in the export preview (shown on the AI insight tab). The tab strip no longer shows greyed-out tabs that looked tappable; it lists only the sections the image contains.

## 1.20.0
- Team AI: every team in the Teams list has a sparkle button that opens an ELITE AI chat about that team only: form, recent results, upcoming matches, head to head with rivals, banter, WhatsApp posts and a Banter Card from its latest result.
- Each team chat has its own saved history (key `tm:<team>`), kept apart from tournament, match and "all" chats. Chips are team-specific. No new calculations; the team facts reuse the existing standings, form and head-to-head data. No extra API requests beyond the question you ask.

## 1.19.2
- Banter card redesigned: the big score heading is gone (it had nothing to do with the banter). The two crests with a small VS mark sit on top and the banter line gets the whole card, in larger type.

## 1.19.1
- ELITE AI personality restored to the v1.15.0 football-pundit identity and unified: one shared identity module (`ai-personality.js`) now drives chat, match insight, automatic reactions, banter lines and WhatsApp flair, each with only its own job on top. Natural paragraph-first answers, length set by the question, playful banter, genuine reactions, plain-language statistics, earlier messages remembered.
- The long rule list and forced "verdict, evidence, caveat" structure from 1.18.4 are gone. Match insight cards keep their structured JSON but are written in the same voice.
- Chat memory default raised from 6 to 10 turns (existing installs on 6 move once). Insight cache refreshes when personality settings change.
- No change to calculations, the Gemini integration or the number of requests.

## 1.19.0
- Graphics Studio: new **Banter card (one match)** template under Fixtures. Pick a completed match, write the headline yourself, leave it empty for an automatic line from the result, or tap **Write with AI**. Portrait, Square and Landscape; same preview, resolution, theme, watermark, download and share as every other graphic. The AI only writes the words; the app draws the picture.
- Added a Square size to the shared size list (used by the Banter card only).

## 1.18.5
- Fixed: the suggestion chips under AI replies were squashed and hidden on phones. They now show as one row that scrolls sideways.

## 1.18.4
- ELITE AI analysis answers use the v1.17.6 insight style again, but chosen by the AI itself: a bold verdict, then the evidence with figures, then the caveat, using stat tiles, callouts, bullets and tables only when they help. Casual questions, banter and general football chat stay natural paragraphs.

## 1.18.3
- ELITE AI now reasons and answers like a general assistant that knows your tournament: it works out what you really ask, answers in natural, well-formatted text sized to the question, and can chat about anything (football history, tactics, rules, writing, ideas). The old fixed template (verdict box, stat tiles, forced follow-up questions) is gone; tables, lists and match cards appear only when they help.
- Chat answers use a livelier temperature (0.7); match insights stay precise (0.3). Existing installs on the old 0.4 default are moved once.

## 1.18.2
- Enter no longer sends on phones (it adds a new line; the keyboard key shows "enter"). Desktop still sends with Enter, Shift+Enter adds a line.
- No more browser pop-ups: renaming, deleting and clearing a chat use the app's own dialogs.
- WhatsApp posts follow the group-post layout: tournament header, bold title, divider lines, the real data, a short witty closing (written by Gemini when available, a built-in line otherwise) and "Organised by". Shown as a WhatsApp-style bubble with copy and share.
- "Make it WhatsApp text with emojis" (and "make it funnier / more savage / shorter / more professional") now rewrite the previous answer instead of rebuilding a table.
- Action chips are dynamic: they follow the topic and teams in the last reply, name the real loser after a match, never repeat what you already asked, and scroll sideways in one row. WhatsApp posts get Copy again / Funnier / More savage / Shorten / Professional / Create image.

## 1.18.1
- Enter now sends on the phone too (Shift+Enter adds a new line).
- The AI knows the league storylines: title race gap, drop zone, win/loss streaks, best and worst form, best attack and defence.
- WhatsApp post for a single match (result or fixture), from the match chat.
- Banter card can also be made from the table chat (uses the latest result).
- Usage tab shows requests per key. Chat history rows no longer clash with usage history styling.

## 1.18.0 — ELITE AI overhaul
- Gemini image generation removed. The AI writes words only; every picture is drawn by the app (new local **Banter Card**: portrait / square / landscape, preview, download, share).
- **Multi-key manager**: add several Gemini keys, test each, order them, Automatic or Manual switching, optional fallback to other keys. Bad key (401/403) and quota (429) rotate to the next key; network errors, wrong model (404) and 5xx never rotate keys. Keys are masked and never appear in backups, exports, logs or prompts. A legacy single key is migrated automatically.
- Conversation fix: opinion questions ("Who is the best team?", "Roast the bottom three") now go to Gemini; plain data requests ("Show the table") stay instant and local.
- Five personalities (Balanced, Funny, Savage, Analyst, Rage-bait), banter intensity, emoji/banter switches, contextual action chips, and an "ELITE AI IS CURRENTLY UNAVAILABLE" card with Set up / Try again.
- **Chat history** per tournament and per match: new, open, rename, pin, delete, search, clear. Optional auto titles and saving.
- **AI RESPONSE** button in each fixture's action panel (own conversation per fixture).
- **Automatic match reaction** after a NEW result (not corrections, not bulk saves; once per match; switchable; tap the notice to open, tap to retry if Gemini is unavailable).
- **WhatsApp posts** (fixtures, results, table, top three, title race) built only from real data; copy or share.
- Settings reorganised: Connect, Models, Personality, Chats, Usage.

## 1.17.6
- ELITE AI composer redesigned: one rounded box with an auto-growing text area, Attach image (images only) and Send / Stop; Send is disabled while empty. Pictures are shrunk on the phone and sent to Gemini only for analysis; no image generation.
- The Gemini model name in chat messages and insight cards is replaced by a robot icon (the name shows on long-press as a tooltip; a fallback model is still flagged).

## 1.17.5
- Fixed: Standings by matchday only counts a points deduction or bonus from the date it was recorded, so earlier matchdays no longer show it early.
- "PTS" is now "Points" in tables, cards, team list (CSV column names are unchanged so existing spreadsheets keep working).
- Icons replace text glyphs and plain labels: Previous/Next arrows, Studio field labels (category, group, matchday, match, watermark), AI sparkle and setup-step ticks.

## 1.17.0
- Champions category now holds the League leaders, 2nd and 3rd place cards; the old winners/2nd/3rd cards are removed (old ids open the new ones; knockout tournaments use the final placings).
- New Standings card (League table): the league table as it stood after any chosen matchday.
- Fixed: ticked columns (GF, GA, D) were silently dropped from crowded league tables; every ticked column now shows.
- Previous / Next buttons under the Studio preview step through matchdays, matches or groups.
- AI insight image uses the stadium-header card design (crests, score, section tabs, AI panel).
- Fixed: points-adjustment badges (-3 / +1) in league tables no longer overlap the WIN% column; PTS column widens and numbers shift left when badges are shown.
- League leaders, 2nd place and 3rd place cards (new design, huge faded team name behind the crest, gold / silver / bronze banner).
- New Top Three standings card replaces the podium card (old podium ids open Top Three).
- Full-time card redesigned; new single Fixture card (upcoming match) with a toggleable AI panel, in Match insights and Graphics Studio. Matchday list variant renamed "Matchday".
- Watermark: one Off / Small / Large setting shared by Settings, Graphics Studio and Match insights; Off now hides it everywhere (a legacy Off no longer overrides the choice).

## 1.16.0
- **Broadcast look, redone to your reference cards:** procedural night-stadium background, emblem + title header, purple title bands, scoreboard strip on the Match insight card (team plates, score block, positions, matchday pill), Team form panel, white position boxes with gold points boxes on league tables, purple footer bar. The app's own emblem replaces any real-world league/broadcaster logo.
- New **League leader card** (League table group).
- Points adjustments on table images are small -n / +n badges, no asterisk.
- Fixes: AI strip tag on matches with no prediction; watermark (Small) is sparser.

## 1.15.0
- **Fixture card (new):** every match of a matchday/round in the broadcast card style: logos, names, table positions, kick-off or score, date, and the AI pick/verdict when the AI panel is on. Open it from a match's image export ("Fixtures").
- **Themes:** only Broadcast, Team colours, White and Custom. Older themes map to the nearest one.
- **Custom theme on every card:** colours, light/dark text, picture background with tint, heading and tagline text, font style (Default, Serif, Rounded, Condensed).
- **Watermark per export:** Off, Small (scattered) or Large; Small is the default, so the big mark no longer shows every time.
- **AI panel switch:** the organiser decides whether the AI prediction/outcome strip appears on exported match cards.
- **Fix:** the DQ badge on the league table image no longer overlaps the next column.

## 1.14.0
- **Analyst-style insight.** The AI now speaks like an analytics agent: a one-line verdict, then evidence with points per game, goals for/against per match, clean-sheet rate, form index, head-to-head and sample size. The insight is a structured report: verdict, win probability, side-by-side numbers (computed from your data, never by the AI), Form / Head to head / Attack / Defence cards and numbered key factors.
- **Predictions vs real outcomes.** Upcoming-match predictions are now recorded and, once the match is played, compared with the real score (correct/missed, probability given to the real outcome, score-pick hit, comment). Matches played before any prediction was recorded say so; nothing is invented afterwards. Shown on the match popup, the Match insight card, the Full-time card and the AI insight image.
- **Replies:** icon-only message tools, a header badge on every answer, suggestions as 2-3 icon rows (no more raw `["..."]`), context-aware follow-ups after an insight.
- **Tables:** `*` replaced by small red/green point-adjustment badges (e.g. -2 / +3).
- **Images:** the assistant now answers "can you create images?" correctly; AI insight image sizes its panel to its content (no overlap with the disclaimer).
- Additive only: predictions use existing `ai_settings` rows; no database reset.

## 1.13.0
- **ELITE AI redesign.**
  - **Match popup:** the AI card is now an **ELITE AI insight** button (space reserved). It opens its own pane over the match, shows the insight automatically (summary, probability scale, correct-score picks, confidence, expandable sections) and lets you keep chatting about that match. A **Probabilities** switch shows or hides the scale (also in settings).
  - **All tournaments:** the assistant now receives a directory of every tournament plus full facts (table, every result, upcoming fixtures, rules, bracket) for the selected one, or compact facts for all. A tournament picker is in the header and on the welcome screen; naming a tournament in a question switches to it; "list my tournaments" is answered locally.
  - **Structured replies:** answers lead with one bold sentence, then key-figure tiles, match rows (home | score | away, no sideways scrolling), aligned tables, callouts and tappable follow-up chips. Team names with `|` can no longer break tables (the "Musiala" overflow).
  - **Chat polish:** no more repaint flicker while typing (messages are appended, not re-rendered; sheet follows the keyboard without transitions; 16 px input), new answers scroll to their first line, the page behind no longer scrolls.
  - **Images:** Image buttons now open the export dialog **over** the chat. Ask "create an image of..." and the assistant uses a Gemini image model (set in ELITE AI > Models); results can be saved or shared. Posters of tables, fixtures, results, champions and podiums still use the Graphics Studio, not AI.
  - **Exports:** new **AI insight** image variant (scoreline, AI summary, optional probability scale, correct-score picks, confidence, key factors).
  - **ELITE AI page redesigned:** status hero, Setup / Models / Behaviour / Usage tabs, setup steps, switches, 7-day usage chart.
- **Aggregate:** when two teams have met twice or more, the match popup gets a **This match | Aggregate** swap and the image export gets an **Aggregate** card.
- **Themes:** image dialogs show the 3 most recently used themes (current first) plus **More**.
- Schema unchanged from 1.12.0 (v3).

## 1.12.0
- **ELITE AI (Google Gemini).** Real integration, lazy-loaded; the app still works fully offline without it.
  - **ELITE AI MATCH INSIGHTS** card inside every Match insight popup: summary, recent form, head to head, attack and defence comparison, home/draw/away estimate, up to 3 possible scores (most likely marked), confidence (Low / Moderate / High, separate from win probability) and key factors. Buttons: Analyse Match, Refresh Analysis, View Full Analysis. Honest "not enough data" state; completed matches get a review instead of a prediction.
  - **Floating violet "Ask ELITE AI" button** with a bottom-sheet chat on phones (grab handle, scrollable chat, composer that follows the Android keyboard) and a floating panel on desktop. The conversation is saved; New conversation button. Table, fixtures, results, team stats, head to head, qualification, highest scoring / best defence and tournament reports are answered **by the app's own engines** (the AI never reorders a table; `*` deductions and `+` extra points are kept). Other questions go to Gemini with compact tournament facts; general football knowledge is kept separate. Copy, Share, Text file and Image (reuses the Graphics Studio export) on replies. Navigation by voice-like commands ("open settings"). The AI cannot change any data.
  - **ELITE AI page** (menu): health status and connection test, API key (masked, replace, remove), optional custom endpoint for a server-side proxy, model manager (default **Gemini 3.5 Flash Lite**, list models from Google, choose, test each, automatic fallback on/off, last model used), behaviour settings, and a **usage monitor** (requests, success rate, average time, fallbacks, per-model, history, today / 7 days / 30 days / all time, measured on this device only).
  - Errors are classified (No API key, Offline, Slow, Rate limited with cooldown, Invalid key, Model unavailable, Provider unavailable, Error). A fallback model is only used when allowed and the model that really answered is always shown.
  - Saved analyses are cached per fixture and invalidated automatically when results, stats or model settings change.
- **Full-time card redesigned**: both crests, one huge score (winner bright, other dimmed), FULL-TIME pill, soft glow from each team's colour. In Portrait the crests sit above the score.
- **Font**: Plus Jakarta Sans first, then Inter and system fonts (as in QUIZNova). No font file is bundled; devices without it use the next font in the stack.
- **Cards reviewed**: the redundant "1st place card" is removed (Tournament winners already shows the champion). Kept: Tournament winners, 2nd place, 3rd place, Podium, Full-time.
- Database schema v3 adds four AI tables (additive; existing data untouched; not part of backups so an API key can never land in a backup file).

## 1.11.0
- **Champions cards redesigned: minimal and modern.** One flat colour field, one huge condensed headline, the crest, a few quiet lines. The trophy / rays / confetti design was removed.
- **Cards follow the selected theme.** New theme **Team colours**: each card is coloured from the team's crest (a stable colour made from the name if there is no crest). Every other theme (Navy & gold, White, Classic, Broadcast, Custom) gives the card its own background, text and accent, light or dark.
- **New Podium card** (2nd, 1st, 3rd as flat blocks with crests, name and points / record).
- **New Full-time card** for any completed match: big colour field on top, light panel below with both crests, the score and FULL-TIME (penalties shown when there were any). Available as a **Full-time** tab in every match image preview, and in the Graphics Studio (Fixtures → Full-time card, with a Match picker).
- The Processing… screen applies to all of these previews.

## 1.10.0
- **New Champions cards (Graphics Studio → Champions):** Tournament winners card, 1st place, 2nd place and 3rd place. Dedicated "trophy night" design: light rays, vector trophy, laurel wreath around the crest, confetti, gold / silver / bronze metallic type, boxed stat tiles and form. Portrait and landscape. Winners come from the knockout final when there is one (with the final score and penalties), otherwise from the league table; if the league or knockout is not finished the cards say so ("Leaders", "so far") instead of claiming a title. Long team names wrap onto two lines.
- **Top 10 / league table posters:** columns no longer crowd or overlap; the layout adapts (drops GF/GA, then draws, only when needed), sizes headers to fit, leaves room for the red * and green +. Label renamed **WIN%**.

## 1.9.3
- **Watermark:** the scattered diagonal pattern is back and now sits behind the new centred bold word (it was wrongly replaced in 1.9.2). A new On/Off switch for the scattered pattern in Settings and the Graphics Studio; Strength applies to both layers, Size to the centred word.
- Strength and Size sliders now look and behave like the Picture tint slider (label above, full width).

## 1.9.2
- **Watermark redesigned:** now one bold, centred word, much fainter (default 6%) and larger (default 70% of the image width), slightly slanted. Strength and Size sliders in Settings and in the Graphics Studio.
- **Graphics Studio:** new collapsible Watermark card (on/off, text, strength, size) that saves to your settings and repaints the preview.

## 1.9.1
- **Fixed: Graphics Studio flicker / theme jumping back to Navy & gold.** Ticking or unticking an option was being read as a theme click (a side-effect of the dark-mode attribute), which reset your chosen background. Your chosen theme now stays put.
- **Preview "Processing…" screen:** the preview dims with a spinner for about 1.5 s whenever anything changes, then shows the new image; the old image stays underneath so nothing flashes. Same in the team and match image previews.
- **Text watermark on every exported image** (posters, team cards, match insight, fixtures and history): faint diagonal repeated text, colour follows the theme. Settings → Poster branding: switch it on/off and set the text (default: organiser name).
- **Broadcast theme:** the organiser badge moved to the top-right so it no longer overlaps the summary tiles; the title may now use the full width.
- **Team card image:** Performance and Home-and-away redesigned as boxed tiles, four per row, with home/away GD added.
- **Fixed: teams missing from the Teams page** in a Groups + Knockout tournament until they were placed in a group.

## 1.9.0
- **Dark mode:** new sun/moon button in the top bar, plus Light / Dark / Auto in Settings (Auto follows the phone and is the default). The choice is stored on the device only, never in your tournament data. Text, chips, form badges, inputs, popups and tables were checked for contrast. Posters keep their own themes.
- **New Classic poster theme:** cream paper, deep green and gold, serif type, double frame.
- **Broadcast poster theme redesigned:** deep slate with glows and angled slabs, gradient title tag, glowing italic title, gradient underline and stripe.
- Win% column header shortened to W% on posters.

## 1.8.2
- **Team card image:** always shows the five latest results (the card grows taller instead of cutting rows); points deductions and extras show each reason in its own wrapped box; Performance and Home-and-away gained win rate, home win rate and away win rate.
- **Match insight image:** padding fixed in the head-to-head tiles and comparison rows, win rate in the head-to-head tiles and comparison, and a new Recent meetings panel (last five, with result chip, stage and date).
- **Match history and fixtures images:** boxed rows with a coloured result bar, MD and date chips that no longer crowd each other, and a win rate / home win rate / away win rate / record strip on the history image.
- **Win rate added** to: league table (Win% after Form), Teams summary card, team popup match history, head-to-head popup (tiles and comparison), and the league table posters (WIN% column, can be unticked).
- **Coloured left bar** on rows: fixtures, results, matchday cards and upcoming rows (played, to play, postponed), alongside the existing W/D/L bar in team lists.
- Earlier note: the clipped "MD" chip seen on one screenshot was the red marker line, not a bug.

## 1.8.1
- **Team card popup:** hero box with position and current-run chips and the form strip; soft stat tiles; new summary tiles (win rate, points per match, goals and conceded per match); Performance and Home-and-away details now list every item in its own soft row, with new items (biggest defeat, home and away win rate, clean-sheet share).
- **Match history and fixtures (team popup):** every match is a boxed row with a stage chip, opponent, venue and date, and a coloured W/D/L result box (penalties shown beside the score).
- **Match insight popup:** header chips and score in soft boxes, head-to-head as three tiles plus record tiles and boxed last-meeting rows, boxed comparison rows, and recent form per team in its own box with the team name.
- **Team card and match insight images:** panels, detail rows, latest results, head-to-head tiles and comparison rows are boxed to match the posters.
- Chips wrap or shrink on narrow phones (320 px) so nothing spills out of its box.

## 1.8.0
- **Graphics Studio redesign:** every poster now has all its text in soft, theme-tinted boxes, so nothing hangs loose. The header shows season, match count and similar facts as chips; the footer shows the organiser and the note in two boxes (and the generated date when no note is set).
- **New summary tiles** on the league table, top 10, matchday and statistics posters (teams, matches, goals, goals per match, leader, home/draw/away split). The league-table legend is now a row of coloured chips.
- **Fixture list:** matchday headers are boxed with a date chip, scores sit in a pill, and the header shows how many fixtures are played.
- **Matchday posters:** boxed rows, status/date chip under each score.
- **Statistics posters:** each ranking row shows P, W/D/L, GD and points chips, and the value sits in its own box; the all-statistics sheet uses boxed panels and value pills.
- **Knockout bracket:** round names in boxed tags, boxed match cards, and a "ties decided" chip.
- Team cards, match history, insights and head-to-head popups follow in 1.8.1.

## 1.7.6
- **Overlaps:** checked every page and the common popups at 320, 360 and 390 px with an automated overlap/clipping scan. Fixed what it found: messages (toasts) no longer cover a popup's buttons (they appear at the top while a popup is open), and stacked blocks inside popups (text, field, button) now have proper spacing, e.g. "Paste from clipboard" no longer touches the box above it.
- **Wildcard and Disqualify team pickers:** every dropdown inside a popup now uses the same soft white field, rounded corners and round chevron as the rest of the app (they showed as a grey native box before).
- **Graphics Studio, Custom background:** redesigned into soft boxed sections with a live preview strip. Each colour is explained: Top and Bottom are the two ends of the background blend; Accent is the colour of lines, frames, highlights, the title underline and (with dark text) the header bar. Each pattern shows a one-line description. Text and picture options are in their own boxes.

## 1.7.5
- **League table (Full):** switching to short team names keeps the space of the full names, so no other column moves.
- **League table (Compact):** tapping a row (including the crest and name) only opens or closes its summary underneath; the team card opens from its "Open team card" button. Fixed a clash that made the row summary close itself.
- **Animation:** switching Full/Compact, the filter tabs or the names tick now swaps only the table, so the page no longer flickers. The page entrance animation plays once when you open a page and is switched off afterwards, so later redraws do not replay it.
- **Fixtures:** new "Create knockout" button for league tournaments with a knockout stage. It is disabled, with the reason shown, until every league match has a result; then it opens the same dialog as on the League Table page. Once the bracket exists it becomes a "Knockout bracket" link.
- **Regenerate fixtures (league):** you now choose what happens to the fixtures you added by hand: delete everything, or keep them (with their results) and replace the rest. Only fixtures added with "Add fixture" from this version on are remembered as hand-added. A generated match identical to a kept one is dropped so no pairing appears twice.

## 1.7.4 (fixes)
- **Back key:** the phone's Back key now closes the open popup (dialogs, confirmations, dropdown sheets, the side menu) instead of moving to another page. Closing a popup with its own button leaves no extra history step, and choosing a page from the side menu needs only one Back press to return.
- **Teams summary:** the form chips are in one horizontal row; points deductions (*), extra points (+) and disqualification (DQ) are shown, with the earned / deducted / official points line. Tapping a card only opens or closes its summary; the team card opens from the "Open team card" button (or the eye button).
- **Compact league table:** the team crest and name no longer open the team card; tapping anywhere on the row opens its summary, which has the "Open team card" button.

## 1.7.3 (polish)
- **Compact league table:** "Full team names" now shows the name (truncated with an ellipsis when long) instead of only the crest. P, Goals and Pts are one equal-width, centred group on the right; the team column takes the free space. The Compact button is no longer covered by the names switch.
- **Teams:** tap an empty part of a team card to open a clean summary table under it (P, W, D, L, GF, GA, GD, Pts, form) with an "Open team card" button. Tapping the crest or name still opens the team card.
- **Upcoming fixtures (Dashboard):** redesigned: date, time and matchday on top; crest and name each side; a round VS badge in the middle.
- **Penalties:** shown as a small raised number beside each score (1 (3) / 1 (2)), as on Flashscore, on the Dashboard, Fixtures, Matchdays, Results and cards. The old "(3-2 pens)" line is gone.
- **Knockout bracket (League Table page):** Flashscore-style round tabs, one round at a time, with arrows and swipe; grey match cards, winner in bold, penalties beside the score. One score column for single-match ties; Leg 1, Leg 2 and Agg columns for two-leg ties. The third-place match sits under the Final.

## 1.7.2 (Phase 2, part 3)
- **Graphics Studio themes reduced to three, redesigned, plus Custom:** Broadcast (midnight blue with light beams, scan lines, glossy header band), Navy & gold (gold hairlines, warm glow, gold frame) and White (editorial grid with a soft accent glow). Themes you used before (Pitch, Royal, Crimson, Carbon, Sunset, Ice, Warm paper) are mapped automatically to the nearest of the three, so saved defaults and the Settings dropdown keep working; nothing is deleted.
- **Custom theme:** new background styles (Glow, Beams, Gold frame, Stripes, Plain) on top of your colours, text mode and picture with tint.
- **Preview before export:** all four themes shown as labelled swatches with a check mark, shimmer placeholder while rendering, soft stage behind the image, clearer size line, larger Export button.
- Studio theme picker uses larger swatches.
- Phase 2 is now complete (v1.7.0 to v1.7.2).

## 1.7.1 (Phase 2, part 2)
- **Statistics:** ranked lists have a gold leader row, medal-coloured ranks and value pills; the Home/draw/away tile no longer wraps.
- **Tournaments:** cards have a stat strip, a gradient progress bar with a percentage, and a single-row action bar (Open, Edit, Duplicate, Archive, Delete) that shrinks to fit.
- **Data Management and Settings:** icon chips, calmer danger zone, win/draw/loss points on one row, roomier tap targets.
- **Forms, tabs and dialogs:** focus rings on inputs, animated tab underline, softer dialog header and footer, dialogs rise in (bottom sheets slide up on phones). Motion is off for reduced-motion devices.
- Next: v1.7.2 (Graphics Studio: Football broadcast, Navy, White + custom, redesigned previews).

## 1.7.0 (Phase 2, part 1)
- **Design system layer** (`css/design.css`, loaded last): softer cards and shadows, accent-edged stat tiles, gradient icon chips, button press feedback, bigger page titles.
- **Subtle motion** (`js/core/motion.js`): pages rise in and stat numbers count up only when you open a page (not when it refreshes); progress bars fill. Everything is switched off when the device asks for reduced motion.
- **Dashboard:** Recent results and Upcoming fixtures use the same two-line Flashscore rows (crest, team, winner in bold, score column).
- **Teams:** the wide table is replaced by team cards (crest, short code, record, goal difference, points, edit/remove). DQ badge shown. Tapping a card still opens the team card.
- League Table, Fixtures, Matchdays and Results keep their v1.6.x layouts; the new design layer refines their cards.
- Next: v1.7.1 (Statistics, Tournaments, Data, Settings, dialogs) and v1.7.2 (Graphics Studio: Football broadcast, Navy, White + custom, redesigned previews).

## 1.6.5
- **Disqualification:** the organizer can disqualify any team (reason required, panel under the league table). The team stays in the table with a red `DQ` badge and a legend item, loses its medal/qualifier badge and cannot qualify for the knockout; the next-ranked team takes its place. Its unplayed league/group matches are awarded 3-0 to the opponents and tagged "Forfeit". Reinstating undoes untouched forfeits. A DQ team cannot be a wildcard. Locked once the knockout bracket exists. An automatic backup is stored first. Shown on the table poster (red badge, legend). No database version change (`disqualifications` in tournament settings).
- **Results page redesign:** Flashscore-style rows. Pending matches have the two score inputs and a green save button inline (plus postpone), finished matches show the score and a pencil, grouped under a date header and league band. "Recorded results" has a team search, All/League/Knockout filter and is grouped by matchday.
- **Fix (database shim):** an aborted transaction could reset the ambient transaction of the next one, which made a later write fail silently. The cleanup is now ownership-checked.

## 1.6.4
- **Team card:** header reads "Team card" again; the team name sits in the hero panel with its short code beneath.
- **League table:** zebra colour now covers the whole row (Pos and Team cells too). Compact + "Full team names" off shows the short code next to the logo instead of only the logo.
- **Matchdays page:** now uses the same Flashscore-style list as Fixtures (shared code, standings preview, "See full standings").
- **Fixtures/Matchdays actions:** buttons share the full width on one row, centred, shrinking as more are added (Delete included).
- **Dialogs in embedded WebViews (Code Studio):** extra bottom padding so footer buttons such as "View image" are not hidden under the host toolbar. Verified only by CSS logic and desktop Chrome, not on a real device.

## 1.6.3
- **Fix (my v1.6.0 regression):** opening a match card from Fixtures failed with "r is not defined" (a wrong variable in the new `+` marker). Fixed.
- **Organiser wildcard:** an extra team (outside the automatic places) can be added to the knockout with a required reason, before the bracket is created. It is seeded after the qualifiers, listed under the table, and shown with a light green `WC` badge and legend item. Locked once the bracket exists. No database version change (`knockoutWildcards` in tournament settings).
- **League table:** columns no longer stretch (about 660 px instead of 780 px with full names), soft zebra rows, same on the dashboard preview.
- **Image dialogs:** the "Theme" caption is gone; the Football-broadcast theme no longer clips the organizer name (it sits under the band).
- **Match insight (H2H):** badges instead of plain text (stage pills, W/D/L chips per meeting, "First meeting", tie state), a redesigned "First meeting" badge on the image card, and a soft entrance animation. Team fixtures/history lists in the app have an MD column.
- **Fixtures page:** Flashscore-style list grouped by matchday (date header, league band, two-line rows, score column, actions behind a ⋮ button) with a collapsible Standings preview per matchday and a "See full standings" button to the League Table page.

## 1.6.2
- **Qualification marker:** blue rounded position badge for qualifying places, gold/silver/bronze for 1-3, plain number for the rest. The side stripe and row tints are gone. The legend, dashboard preview and posters use the same markers (posters add a "Qualified for knockout stage" line).
- **Short names:** the Team column shrinks to the short code, so the table is about 595 px wide instead of 780 px.
- **Team card image:** the "Team card" title is replaced by the team name; new Points breakdown (earned, deducted, extra, official and each record's reason); `*` and `+` markers on the points box; redesigned, tighter layout. Fixtures and Match history lists have an MD column. A "Picture tint" slider appears when the custom background picture theme is used.
- **Top 10 poster:** less crowded (GF/GA dropped when more than six columns are selected, bigger form dots, solid row panels over picture backgrounds, no medal row tint).

## 1.6.1
- **Fix: league table could not be swiped sideways.** The table's scroll area was clipped by its card (`overflow: hidden`), so only programmatic scrolling worked. It now scrolls with touch, trackpad and mouse wheel.
- **Dashboard "Standings preview"** now uses the same table as the League Table page (full columns, scrollable, no fixed/sticky columns, no full-row highlights, blue qualification stripe, `*` and `+` markers) instead of the old compact table with fixed columns.

## 1.6.0
- **Extra points:** new, independent of deductions. Each record has team, points (1-99), reason, date, approver/record source (required), optional note. Edits keep a history; removal is a soft void with an automatic backup first. Official points = earned − deducted + extra. Green superscript `+` beside PTS (PTS stays centred), also on the poster, in the legend, the mobile row and the team card.
- **Readable text backup:** summary header plus the full JSON between `BEGIN/END EFOOTBALL-ELITE JSON` markers. "Copy backup text" and a new "Download readable backup (.txt)" use it; paste/choose accepts the readable text, plain JSON or fenced JSON. The backup now carries the app version and small device preferences (table layout, recent themes, sidebar), restored only where missing (replace mode overwrites).
- **Restore preview:** identical duplicates are flagged "duplicate"; backups with a newer format or schema are refused with a clear message.
- **CSV standings:** Earned Pts, Deducted Pts, Extra Pts and Form columns added.
- **Results:** recorded list stays newest first and corrected entries show an "Edited" label; duplicate results remain refused (one result per fixture).
- **Optional extra time (AET):** tournament setting, off by default. When on, the knockout score dialog has an "includes extra time" box; the result is tagged AET and a level score still goes to penalties.
- **No database version bump:** all new fields are additive (`kind`, `source` on team adjustments, `aet` on results, `knockoutExtraTime` setting, `appVersion`/`prefs` in backups). Existing records read as deductions.

## 1.5.2
- **League table back to the v1.4.0 structure:** full columns (Pos, Team, P, W, D, L, GF, GA, GD, Pts, Form) as the default, plain horizontal scrolling with a visible scrollbar, nothing frozen or sticky. The compact tap-to-expand layout stays as an optional switch. Full team names by default (toggle for short codes).
- **Qualification marker:** a narrow blue bar at the left edge of qualifying rows (count from the tournament settings). No row tinting.
- **Points deduction marker:** red superscript `*` beside the points. The points number stays exactly centred in the PTS column (measured: 0 px offset with and without a marker). Same marker on the team card, match insight and posters; legend updated.
- **LEAGUE → KNOCKOUT panel** below the table, always visible when the knockout stage is enabled: completed / scheduled / postponed / remaining counts, progress bar, qualifier count, seeding explanation and a prominent "Create knockout stage" button that stays disabled until every league fixture has a valid recorded result.
- **Knockout gate hardened:** a fixture only counts when it is completed AND has a valid numeric result for two registered, different teams. Postponed, unplayed and invalid-result fixtures keep it locked.
- **Graphics Studio:** FORM is now its own column after PTS (W green, D grey, L red); the deduction note sits above the footer and no longer overlaps "Organised by".
- **Save sheet:** layout no longer depends on the stylesheet (inline sizing), so the poster preview cannot overflow and shift the dialog in embedded WebViews; buttons stack full width.

## 1.5.1
**Exports never fail silently**
- New `js/core/save-file.js`. Every CSV, JSON backup, snapshot and poster export now shows a visible result. If the preview (Android WebView, in-app browser) ignores downloads, a "Save" sheet opens with: Share / save to device, Try download again, Open in new tab, Copy text (CSV/JSON, text shown in a box) and, for posters, the image itself (press and hold to save). Errors are shown as messages (no `alert()`).
- Create poster / Create poster from Statistics no longer depends on `sessionStorage` (can throw in WebViews).

**Move your data to another browser (e.g. Code Studio preview → Chrome)**
- Data Management: **Copy backup text** and **Paste backup text** (with "Paste from clipboard"). Pasted text is cleaned (BOM, code fences, extra words), validated and previewed before restore, exactly like a file. The existing file backup/restore is unchanged.

**UI**
- League table: Flashscore style, rows are no longer tinted; only the position badge carries the qualification colour; grey header bar; legend below; Full mode scrolls sideways with a scroll hint.
- Results: matches are grouped into "Results entered" (newest first, on top) and "Awaiting result".
- Graphics Studio: checkboxes for **Show form (last 5)** and **Mark teams with points deducted ✳** on table posters.
- Team card / match insight "View image": choose between the 3 most recently used themes.
- Desktop sidebar can collapse to an icon rail (round button on its edge); remembered.
- Forms redesigned (new `css/forms.css`): larger inputs, grouped sections, selectable option cards, phone dialogs as bottom sheets with a sticky action bar. New tournament form defaults qualifying teams to at most the team count.

## 1.5.0
**Knockout after the league**
- Optional knockout stage after a league: top N teams (2 to 64, never more than the team count), seeded 1 v N, 2 v N-1 … (16 teams: 1v16, 2v15 … 8v9). Bracket is created only after every league match is complete, from a fresh final table, after an automatic backup and a confirmation that lists the pairings. It can be created once.
- Single match or two legs (leg 2 reverses home and away; leg 2 needs leg 1). Optional third-place match. Away-goals rule (two legs only, **off by default**). Level ties: penalties entered with the score, or decided manually by the organiser.
- Knockout fixtures are per-leg, never placeholders; they never count in the league table. Editing a knockout result that would change a winner with later results is refused ("Nothing was changed") rather than silently cascaded.
- After seeding, the knockout switch, qualifiers and tie format are locked; third-place and away-goals changes are applied atomically.

**League table**
- Flashscore-style compact table (POS, TEAM, MP, GOALS, PTS) with tap-to-expand details; Full table (every column, sticky Pos/Team, horizontal scroll); Auto / Compact / Full switch and a Full team names toggle, both remembered.
- Qualification zone stripe and legend ("Knockout qualification zone", "Qualified" once the league is complete). Tie-break explanation under the table.
- Points deductions: reason, date, note, history; shown as ✳️ with earned / deducted / official points. Removing one is a soft void after an automatic backup (record kept). Form W/D/L uses league matches only.

**Pages and fixes**
- Results page redesigned (progress summary, match cards, recorded list, tie-aware score dialog with aggregate).
- "View image" preview now uses the Graphics Studio frame and caption bar.
- Data Management: Backup buttons no longer overlap text.
- Custom select: tapping outside the sheet closes it (phone and desktop); swipe down on the handle closes it.
- Tournament form: knockout fieldset no longer overflows the dialog.
- Import: restore normalises matchday ids to md_<tournament>_<n>. Dexie shim: reads during a finishing transaction fall back to a fresh one.
- samples/EFOOTBALL-ELITE-2026-IMPORT.json (corrected 2026 import, see IMPORT-GUIDE.md).

No database schema change: all additions are optional fields on existing records.

## 1.3.1
- Matchdays page redesigned: progress summary with legend, matchday numbers 10 per row, match cards with short codes, score block and actions.
- Custom dropdown replaces every native select (searchable when long, bottom sheet on phones, keyboard support). The hidden native select stays in sync, so nothing else changes.
- Team card: "View image" opens a preview first, then "Export image". The preview can switch between Team card, Fixtures and Match history images.
- Medals for positions 1 to 3 on the team card, match insight and their images.

## 1.3.0
- League table shows every column on phones (Pos and Team stay fixed, figures scroll sideways), including the W/D/L form chips.
- Teams have a 3-letter short name, generated automatically (Amigo = AMG), unique per tournament, editable when adding or editing a team. Used on phones, fixture cards and CSV export.
- Fixtures on phones are redesigned match cards; filter dropdowns no longer overlap their arrows.
- Team card and match insight card: redesigned header cards, a "Save as image" button (replaces Close) that exports a share image drawn like the posters. Head-to-head summary shortened to labelled values.
- Team names in the dashboard open the right team card even when the team belongs to another tournament.
- Row hover and tap colours removed; only the gold underline under the team name remains.
- Sample data loads with a normal module import (fixes "Failed to fetch dynamically imported module" in Chrome with folder names containing spaces or brackets).
- Graphics Studio: 10 redesigned themes plus a custom background (own colours or picture with tint). The organiser name moved to a bold "Organised by" band at the bottom; Football broadcast also keeps it in the header. Table posters fill the canvas.

## 1.2.0
- Every team name or row (league and group tables, fixtures, matchdays, results, dashboard, bracket, statistics, Teams page) opens a detailed team card: position, form, record, goals per match, clean sheets, streaks, home/away split, fixtures and history.
- Fixtures rows open a match insight card: head to head within the tournament, side-by-side comparison (points, goals, clean sheets, averages) and recent form for both teams.
- League table shows W/D/L form chips on phones; the fixtures table becomes one card per match on phones.
- Organiser name defaults to "Elite™" and appears as a badge in every poster header and in the footer.
- Statistics poster auto-fills the canvas for the ticked sections; league table poster widens its columns when fewer are ticked.
- New pure insights engine with tests (123 automated tests).

## 1.1.0
- New formats: Knockout (byes, penalties, automatic round creation) and Groups + Knockout (group tables, seeded knockout stage). Bracket view, bracket poster, group posters.
- Score dialog redesigned; penalty shoot-out entry for drawn knockout matches.
- Sample data is bundled as an ES module (no fetch); five sample tournaments.
- Friendlier error toasts (dismissible, plain headline plus short detail).
- Responsive hardening: no horizontal overflow from 320 px, match rows as compact cards on phones, dialogs as bottom sheets, fluid stat cards.
- Tournament form with format cards and live summary; 114 automated tests.

## 1.0.0
- Tournament CRUD, archive, reopen, duplicate.
- Teams with logos; duplicate detection.
- Round-robin fixture generator (single/double), manual edit, reschedule, postpone, integrity report.
- Matchdays and Results with guarded corrections and audit history.
- Derived league table with configurable points and ordered tie-breakers (incl. head-to-head).
- Statistics, Graphics Studio (11 templates, 3 themes, PNG/ZIP export).
- Backup/restore with checksum, merge/replace modes, safety snapshots, CSV export/import.
- Offline PWA, sample data, 100 automated tests.
