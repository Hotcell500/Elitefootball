# Migration notes: tournament categories (1.23.0)

**Database schema version 3 -> 4. Additive only. Nothing is deleted, reset or rewritten.**

| Change | Where | Detail |
|---|---|---|
| `category` | `tournaments` record | `'virtual'` or `'real'`. Chosen when the tournament is created and permanent (the edit form shows it but cannot change it). |
| `details` | `fixtures` record (optional) | `{venue, referee, kickoff, htHome, htAway, etHome, etAway, stats:{home,away}, events[]}`. Every statistic is optional; a statistic that was not recorded is `null` and is never shown or averaged as 0. |
| `live` | `fixtures` record (optional) | `{home, away}` display score while the match is in progress. It is not a result and never counts in the standings. |
| new `status` values | `fixtures.status` | `first_half`, `half_time`, `second_half`, `extra_time`, `penalties`, `abandoned` (besides the existing `scheduled`, `completed` = Full-Time, `postponed`). |

No table or index was added or changed, so the Dexie stores are identical. The version-4 upgrade only back-fills `category: 'virtual'` on tournaments that have no category, so **every existing tournament stays Virtual**. A tournament that already says `real` is left alone.

Full-Time goes through the existing `saveResult`, so standings and statistics still come from the existing engines. Only `completed` fixtures with a result count.

Backup and restore: tournaments and fixtures are exported and restored whole, so `category`, `details`, `live` and the new statuses travel with them. The backup validator accepts the new statuses. Backups made by older versions have no category and restore as Virtual. A backup made by this version restored into an older version will ignore the new fields; its live statuses may show as unknown there, so finish or reset live matches before downgrading.

Virtual tournaments are unchanged: no real-life fields are shown or required for them, and the real-life tools refuse to act on them.
