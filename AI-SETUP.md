# ELITE AI setup (Gemini)

1. Create a key in Google AI Studio (aistudio.google.com). Prefer a key restricted to the Generative Language API.
2. Open **ELITE AI** in the menu, paste the key, press Save, then **Test connection**.
3. Press **Load available models**. The default is **Gemini 3.5 Flash Lite** (`gemini-3.5-flash-lite`). If it is not in the list for your key, ELITE AI says so and never pretends another model is it; pick one, and decide whether automatic fallback is allowed.
4. Open any match and tap **ELITE AI insight**, or use the violet button at the bottom right. Pick the tournament (or All tournaments) at the top of the chat.
5. Image creation uses the image model under ELITE AI > Models (default `gemini-2.5-flash-image`). It depends on your key; if it is not available the app says so.

## What is sent
Compact facts from the current tournament (table, recent results, upcoming fixtures, or one match's stats) plus your question and the last few turns. The key is sent only in the `x-goog-api-key` header. Turn off "Share the current tournament's facts" to chat without any tournament data.

## Security and the browser key limit
This is a browser app, so the key is stored in IndexedDB on this device (never in a backup file) and anyone with access to the browser could read it. Use a restricted key and revoke it if the device is shared.

## Production: server-side proxy
Run a small server (Cloudflare Worker, Cloud Run, etc.) that holds the key and forwards `/v1beta/models` and `/v1beta/models/{id}:generateContent` to Gemini, adding the key itself and applying its own rate limits and CORS (allow only your app origin). Enter its address under **Custom endpoint**; the app then needs no key. Authenticate users to the proxy before real production use.

## Data safety
The AI receives facts only. It has no database access, cannot run code and cannot change results, standings, points, fixtures or knockout rounds. League tables come from the app's own engine and are never re-ordered by the AI. Predictions are labelled estimates and stay separate from official results.

## Usage monitor
Counts and timings are measured on this device only. Provider quota is not shown because Gemini does not report it to the app.
