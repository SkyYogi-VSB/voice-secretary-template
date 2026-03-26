# Voice Secretary

A minimal PWA that captures voice notes on your phone and saves them as weekly markdown files in Google Drive. No backend, no AI tokens — uses the browser's built-in speech recognition.

## How it works

1. **Hold the button** and speak your note
2. **Release** when done — transcript appears on screen
3. **Tap "Save to Work" or "Save to Personal"** — appends to a weekly markdown file in the corresponding Google Drive folder

Notes are organized as `2026-W13.md` files, one per week, with timestamped entries. Each context (work/personal) gets its own Drive folder.

## Features

- **Push-to-talk** recording via Web Speech API (on-device, no cloud transcription costs)
- **Google Drive** storage using the restrictive `drive.file` scope (app can only see its own files)
- **Weekly rollover** — new file every Monday, ISO week numbering
- **PWA** — installable on Android home screen, works offline (except Drive saves)
- **Discard buttons** on both sides of the record button (lefty/righty friendly)

## Setup

### 1. Google Cloud OAuth

1. Go to [Google Cloud Console](https://console.cloud.google.com)
2. Create a project (or use existing)
3. Enable the **Google Drive API** (APIs & Services > Library)
4. Go to **APIs & Services > Credentials > Create Credentials > OAuth Client ID**
   - Application type: **Web application**
   - Authorized JavaScript origins: your GitHub Pages URL (e.g. `https://yourusername.github.io`)
   - Authorized redirect URIs: same URL
5. Copy the **Client ID**
6. Go to **OAuth consent screen** > add your email as a **test user**

### 2. Deploy

1. Fork or clone this repo
2. Edit `config.js` — replace `YOUR_CLIENT_ID.apps.googleusercontent.com` with your actual Client ID
3. Optionally change the folder names in `config.js`
4. Push to GitHub
5. Enable GitHub Pages: **Settings > Pages > Source: Deploy from branch > main > / (root)**
6. Open `https://yourusername.github.io/your-repo-name/` on your phone
7. Chrome will prompt to "Add to Home Screen" — tap to install

### 3. First use

- Tap the record button, grant microphone permission
- Record a note, tap Save — grant Google Drive permission (one-time consent, re-prompts after token expires ~1hr)
- The app creates Drive folders automatically on first save

## Security

- **`drive.file` scope** — the app can only access files it created. It cannot see, read, or modify anything else in your Drive.
- **Content Security Policy** — locks down script sources, connect targets, and frame origins.
- **No inline scripts** — all JS is in `app.js`, enabling strict CSP.
- **`.textContent` only** — no `.innerHTML` with dynamic content, preventing XSS.
- **Token cached in localStorage** with expiry — short-lived (~1hr), narrow scope, re-auth only on user action.
- **No audio stored** — voice is transcribed in-memory and discarded. Only text reaches Drive.

## File structure

```
index.html        — UI shell and styles
app.js            — all application logic
config.js         — your Google Client ID and folder names
manifest.json     — PWA manifest for home screen install
sw.js             — service worker for offline caching
```

## Notes

- **Service worker caching**: bump the version in `sw.js` (`CACHE_NAME`) on every deploy, otherwise phones serve stale code.
- **manifest.json paths**: if your repo name changes, update `start_url` and `scope` to match.
- **Desktop testing**: speech recognition works in Chrome on desktop too (uses Google's servers). Mouse click simulates push-to-talk.

## License

MIT
