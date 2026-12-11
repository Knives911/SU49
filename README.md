# SU49 Call-Out (offline iPhone/iPad web app)

App files: index.html, sw.js, manifest.webmanifest, icon-180.png, icon-512.png

## Put it online once (free, never expires)
1. On GitHub, make a new repo (for example `su49-callout`) and upload the five app files.
2. Go to Settings → Pages → Source: "Deploy from a branch" → `main` / root → Save.
3. After about a minute the app is at `https://knives911.github.io/su49-callout/`.

**Never upload `su49-data.json` or a backup file to GitHub.** GitHub Pages sites are public. The app code holds no names or numbers; the roster only lives on your device.

## Install on the iPhone (and iPad)
1. Open the URL in Safari → Share → **Add to Home Screen**.
2. Open **SU49** from the Home Screen icon (not from Safari, because the icon version keeps its own storage).
3. Tap **Choose su49-data.json** and pick the file (AirDrop it or save it to Files first).
4. Test it: turn on Airplane Mode, force-quit the app, open it again. It should load and show your lists.
5. Settings → **Export backup** after a call-out keeps a copy of your log and IRT next up.

## Updating the roster
Edit `su49-data.json` (or ask Claude to) → Settings → Replace roster file.
Your call-out log and IRT next up are kept.
