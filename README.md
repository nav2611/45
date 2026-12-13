# STARK AI Ultimate Edition

A Python-free, browser-based JARVIS + FRIDAY assistant.

## What is included
- JARVIS / FRIDAY personality switch and best-effort browser voice selection.
- Optional wake words: "Hey JARVIS" and "Hey FRIDAY" using Web Speech API.
- Chat UI, local browser memory, notes, reminders, timers, date/time, weather.
- Open web searches and URLs.
- Cloud AI through a Cloudflare Worker; API key stays server-side.

## Requirements
- Desktop Chrome or Edge recommended.
- Microphone permission and internet for speech recognition / cloud AI.
- A Cloudflare account and an OpenAI API key for intelligent cloud chat. API usage is billed separately from ChatGPT subscriptions.
- GitHub account for GitHub Pages.

## 1. Publish the website on GitHub
1. Create a **public** repository named `STARK-AI`.
2. Upload all files from this project, keeping the `cloudflare` folder and the website files (`index.html`, `style.css`, `app.js`) at the repository root.
3. In the repository, open **Settings → Pages**.
4. Under Build and deployment choose **Deploy from a branch**.
5. Select branch `main`, folder `/(root)`, and Save.
6. Wait for the Pages URL to appear, usually `https://YOUR-USERNAME.github.io/STARK-AI/`.

## 2. Deploy the secure AI backend
1. Sign in at https://dash.cloudflare.com/ and open **Workers & Pages**.
2. Create a Worker (for example `stark-ai-api`).
3. Paste the contents of `cloudflare/worker.js` into its editor and deploy.
4. Open the Worker **Settings → Variables and Secrets**.
5. Add a secret named `OPENAI_API_KEY` with your API key. Never put this key in GitHub.
6. Optionally add a variable `OPENAI_MODEL` with a model available to your API account (default in this project is `gpt-5.5`).
7. Copy the Worker URL, e.g. `https://stark-ai-api.YOUR-SUBDOMAIN.workers.dev`.

## 3. Connect the dashboard to the Worker
1. Open your GitHub Pages STARK AI site.
2. Press F12 → Console.
3. Run: `localStorage.setItem('stark_worker_url','https://YOUR-WORKER-URL')`
4. Refresh the page. (Replace the example with your actual Worker URL.)

## Voice and wake word notes
- Click **Start listening** and allow microphone access.
- Say "Hey JARVIS" or "Hey FRIDAY", followed by your command.
- Recognition support and continuous listening vary by browser/device; some browsers use a remote speech service.
- The tab must remain open and active enough for the browser to keep microphone recognition running. This is not a true always-on OS wake-word service.
- Voice selection is best effort based on voices installed in the browser/Windows. Exact male/female voice or accent cannot be guaranteed.

## Important limitations
- GitHub Pages is a static host. It cannot run a Windows background service or control arbitrary PC apps.
- Reminders and timers run in the open page; browser storage is local to that browser/device.
- PC automation, Windows startup launch, notifications while closed, and secure multi-device memory require a separate desktop app/backend and explicit permissions.
- Weather uses browser geolocation and Open-Meteo.
- Do not commit API keys, passwords, or private data to this public repository.

## Keyboard shortcut
Alt + S starts voice listening.


## Chrome companion extension (tabs and media controls)
1. Open `chrome://extensions` in Chrome and enable **Developer mode**.
2. Click **Load unpacked** and select this project's `chrome-extension` folder.
3. Copy the extension ID shown on its card.
4. Open your STARK Pages site, paste the ID into **Chrome Connection**, and click **Connect extension**.
5. Try: "switch tab", "open YouTube", "stop video", "resume video", "volume 30", "close this tab".

The extension only controls the active tab when you issue a command. Media controls target standard HTML audio/video players; some protected/embedded players may block control. Volume changes the active page's media element, not Windows master volume.

## Google Calendar setup
1. In Google Cloud Console create/select a project and enable **Google Calendar API**.
2. Configure the OAuth consent screen and add your Google account as a test user if the app is in testing.
3. Create an OAuth client ID of type **Chrome Extension**; enter the extension ID from `chrome://extensions`.
4. Replace `YOUR_GOOGLE_OAUTH_CLIENT_ID.apps.googleusercontent.com` in `chrome-extension/manifest.json` with that client ID.
5. Reload the unpacked extension at `chrome://extensions`.
6. In STARK click **Google Calendar** and approve read-only calendar access. It will show the next 7 days of events.

If you change `manifest.json`, reload the extension. Calendar access is read-only; the assistant cannot create or edit events in this version.

## Theme and voice
JARVIS uses a blue glass theme; FRIDAY uses a violet glass theme. Voice choice is best effort using voices installed in Chrome/Windows. Exact gender/accents depend on available system voices.
