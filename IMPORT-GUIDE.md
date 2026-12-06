# Importing the 2026 league (EFOOTBALL ELITE v1.5.0)

File: `samples/EFOOTBALL-ELITE-2026-IMPORT.json` (20 teams, 380 league fixtures, 180 recorded results, 42 matchdays, top-16 knockout settings).

## Steps
1. Open **Data Management**.
2. Choose the file under **Restore**, review the preview, press **Restore** (mode: merge).
3. Existing tournaments are not changed. If a tournament with the same id already exists, a "(Restored copy)" is created instead of overwriting.
4. Open **League Table**: 180 matches counted, top 16 marked as the knockout qualification zone. No knockout fixtures exist until the league is complete and you press **Create knockout stage**.

## What was corrected compared with the file you sent
| Problem | Fix |
|---|---|
| Matchday ids `md_1`…`md_38` collide between tournaments | `md_t_efootball_elite_2026_full_<n>` (the app's own format) |
| Team field `shortName` (single letters, duplicates) is not used by the app | `short`: unique 3-letter codes (AMG, BIS, SMM …) |
| Checksum / counts | recomputed |

Fixtures, results, dates, settings and team ids are unchanged: 380 fixtures and 180 results match `EFOOTBALL_ELITE_Full_Fixtures.txt` exactly. No knockout fixtures were invented.
Regenerate with `node samples/make-2026-import.mjs <original.json> <out.json>`.

## Your existing data
Importing never resets the database. Replace mode (not used here) always makes an automatic backup first.
