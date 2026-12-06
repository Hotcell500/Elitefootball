# Public sharing: Netlify + Supabase (v1.24.0)

A plain static upload has **no database**, so live sharing needs two small services: Supabase (stores the published snapshot) and Netlify Functions (the only code that can talk to it). Your organiser app stays offline-first; sharing is optional.

## 1. Supabase (once)
1. Create a project at supabase.com.
2. SQL editor → paste `supabase/schema.sql` → Run. (Row Level Security is on with **no policies**: the public/anon key cannot read or write the table.)
3. Settings → API: copy the **Project URL** and the **service_role** key. The service_role key is secret: it goes only into Netlify (step 2), never into the app, ZIP, chat or git.

## 2. Netlify
1. Deploy this folder from Git (or `netlify deploy --prod` with the Netlify CLI). Build command: none. Publish directory: `.` (already in `netlify.toml`, which also sets the `/tournament/*` rewrite, security and caching headers).
2. Site settings → Environment variables:
   - `SUPABASE_URL` = your Project URL
   - `SUPABASE_SERVICE_ROLE_KEY` = the service_role key
   - `PUBLISH_PASSCODE` = a long passphrase of your choice (this protects publishing)
3. Redeploy so the functions see the variables. Open `https://YOUR-SITE.netlify.app/api/publish` – it should answer `{"configured":true}`.

## 3. Publish from the app
Tournaments → **Share** → enter the publishing passcode (and the site address if the app is not opened from the Netlify site) → **Publish**. Copy the link `https://YOUR-SITE.netlify.app/tournament/<id>` or send it by WhatsApp / share sheet. The passcode is stored only on this device (never in backups or exports).

* **Update**: results are re-published automatically (a few seconds after a change, while online); **Update now** does it on demand.
* **New link**: old link dies immediately, new id, same row (no duplicates).
* **Stop sharing**: the stored snapshot is wiped and the link returns "not available".
* **Preview**: opens the portal from local data without publishing.

## What visitors can and cannot see
Read-only: overview, standings, fixtures, statistics, match details (and recorded stats/events for real-life). The snapshot is an allow-list built on the device and **re-sanitised on the server**; it never contains settings, API keys (including Gemini), backups, organiser details or private notes.

## Notes
* Public reads are cached at the edge for about 20 s, so new results and revocation can take up to ~30 s to reach every visitor.
* The service worker never caches `/api/`, `/tournament/` or `/public/`; the public page needs a connection.
* Publishing is limited by the passcode, a 2 MB body cap and server-side validation. Rotate `PUBLISH_PASSCODE` in Netlify if it leaks.
* Free Supabase projects pause after a week of inactivity; unpause from the dashboard.
