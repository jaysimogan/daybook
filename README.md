# Daybook — private meeting & notes app (iPhone + MacBook) · ₱0/month

Record (no time limit) → Whisper transcript (Tagalog / English / Taglish) → meeting notes → think deeper with **your** Claude / ChatGPT → private Google Drive folder → Google Calendar.

---

## What's free, and how
| Part | Uses | Cost |
|---|---|---|
| Hosting | GitHub Pages | Free |
| Speech → text | Groq Whisper, free tier (no card) | Free up to ~8 hrs of audio/day |
| Meeting notes draft | Groq Llama 3.3 70B, free tier | Free (rate-limited; app waits and retries) |
| Deeper thinking | Your Claude / ChatGPT app (copy → paste), or their Google Drive connector | Already in your subscription |
| Storage | Your Google Drive (private app folder) | Free (your Drive quota) |
| Calendar | Your Google Calendar | Free |

---

## Setup (about 20 minutes, one time)

### 1. Host on GitHub Pages
1. github.com → **New repository** → name it something plain, e.g. `daybook` → Create.
   (A *public* repo is required for free Pages. Only the app code is public — your notes, audio and keys never go to GitHub.)
2. **Add file → Upload files** → upload: `index.html, manifest.json, sw.js, icon-180.png, icon-192.png, icon-512.png` → Commit.
3. **Settings → Pages** → Deploy from branch → `main` / root → Save.
4. Your URL: `https://YOUR-USERNAME.github.io/daybook/`

### 2. Google Cloud (Drive + Calendar)
1. console.cloud.google.com → new project.
2. **APIs & Services → Library** → enable **Google Drive API** + **Google Calendar API**.
3. **OAuth consent screen** → External → app name "Daybook" → add **your Gmail as a test user**. Leave in *Testing*.
4. **Credentials → Create → OAuth client ID → Web application**
   - Authorized JavaScript origins: `https://YOUR-USERNAME.github.io`
   - Authorized redirect URIs: `https://YOUR-USERNAME.github.io/daybook/` (trailing slash matters)
5. Copy the **Client ID**.

Scope `drive.file` = the app can only see files **it** created. It never sees the rest of your Drive.

### 3. Free Groq key
console.groq.com → sign in → **API Keys → Create** → copy (starts with `gsk_`). One key does both transcription and notes.

### 4. Install
**iPhone 15 Pro Max:** open the URL in **Safari** → Share → **Add to Home Screen**.
**MacBook:** open in **Safari** → File → **Add to Dock** (macOS Sonoma or later). Chrome also works (⋮ → Cast, save, share → Install).

Then in the app: ⚙︎ Settings → paste Client ID + Groq key → **Save** → **Connect Google** → **Set PIN**.
Do this on BOTH devices (each device keeps its own keys and PIN).

---

## Daily use
- **👥 Meeting** → confirm everyone agreed to be recorded → Start. The screen goes dark and minimal. Tap it to show the controls.
  - **★ Mark** flags an important moment. The notes pay extra attention to it.
  - Audio saves every 10 minutes. If iOS interrupts (a call, or you leave the app), tap **▶ Resume**. Nothing is lost.
  - **■ End & save** → the transcript finishes → meeting notes are written → everything goes to Drive automatically.
- **● Memo** is a quick voice thought for yourself.
- **⤒ Import** brings in audio from **Voice Memos / Files / Mac**. Very long files are split automatically.
- **🧠 Think deeper** → pick a lens (Strategic plan, Gaps & risks, Action plan, Challenge my thinking, Follow-up message, Deep analysis) → it's copied → open Claude or ChatGPT → paste → send → paste the answer back to keep it with the meeting.
- **⇅** syncs both ways. Your iPhone and Mac share the same notes through the Drive backup.

## Drive layout (private)
```
Daybook/
  Meetings/   2026-12-01 BIM deliverables review.md   ← notes + transcript, readable by Claude/ChatGPT Drive connectors
  Notes/      ideas, memos
  Audio/      every recorded part (.m4a / .webm)
  daybook-backup.json   ← lets iPhone and Mac stay in step
```

---

## Honest limits
1. **The iPhone must stay in the app while recording.** iOS cuts the mic if you switch apps or lock the screen. Plug in the charger for long meetings and use the dark screen. If you truly need recording with the screen locked, record in **Voice Memos** and import the file with ⤒.
2. **The MacBook must stay awake.** The app window can sit behind other windows, but don't close the lid.
3. **The free tier has limits** (~2 hrs of audio per hour, 8 hrs per day). The app pauses and resumes automatically if it hits them.
4. **The Google session lasts ~1 hour.** Tap the grey dot to reconnect (one tap). Nothing is lost.
5. **The PIN locks the app screen, but the data on the device is not encrypted.** Keep your phone and Mac passcodes on.
6. **Online meetings (Zoom / Meet / Teams):** the app records through the microphone, so use speakers (not headphones) or import the meeting's own recording.
7. **Consent:** Philippine law (RA 4200) requires everyone's consent before recording a private conversation. The app asks you to confirm consent before every meeting.

## Updating
Edit files on GitHub → commit. In `sw.js`, change `daybook-v2` → `daybook-v3` so devices load the new version.
