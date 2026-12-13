# EDITH AI 2.0 — Browser Companion

Python-free, browser-based personal assistant with JARVIS and FRIDAY voice/personality modes, rebranded as EDITH.

## Included
- EDITH glass-style dashboard.
- JARVIS and FRIDAY assistant modes and wake phrases.
- Browser voice input/output (browser support and available voices vary).
- Chrome companion extension for tab navigation and page media controls.
- Browser-local memory, notes, reminders, timers, weather and time.
- Cloudflare Worker for cloud AI; keep your API key in Worker Secrets.
- Google Calendar bridge in the extension (requires Google OAuth setup).

## Deploy dashboard to GitHub Pages
1. Upload the contents of this folder to the root of your GitHub repository.
2. GitHub repository → Settings → Pages.
3. Choose **Deploy from a branch**, branch `main`, folder `/(root)`.
4. Open the Pages URL after the deployment completes.

## Install Chrome companion
1. Extract this project folder on your computer.
2. In Chrome open `chrome://extensions`.
3. Enable Developer mode.
4. Click **Load unpacked** and select the `chrome-extension` folder.
5. Copy the extension ID and enter it in the EDITH dashboard's Chrome Connection section.
6. Use the dashboard's Connect extension button.

## Cloud AI
1. Deploy `cloudflare/worker.js` as a Cloudflare Worker.
2. Add `OPENAI_API_KEY` as a Worker Secret (never commit it to GitHub).
3. Optionally set `OPENAI_MODEL` to a model available to your API account.
4. Copy the deployed Worker URL (for example `https://edith-ai.<your-subdomain>.workers.dev`).
5. Open the dashboard, paste the URL into **CLOUD AI CONNECTION**, click **Save Cloud AI URL**, then **Test Cloud AI connection**.
6. Send a chat message. API usage is billed separately from ChatGPT subscriptions.

## Important limits
- Wake-word detection uses the browser Web Speech API; keep the tab open and microphone permission enabled. It is not an always-on Windows service.
- Voice gender/accent is best-effort based on voices installed in Chrome/Windows.
- Browser storage is local to that browser profile.
- Arbitrary Windows desktop control and launch-at-startup require a separate desktop application.
- Calendar access requires a configured Google OAuth client and user consent.
