# Quick Draw (PWA)

A tiny reaction-time game packaged as a Progressive Web App. Installable on iPhone/Android via **Add to Home Screen**.

## Play it
Once this repo is published to GitHub Pages, open the URL in Safari/Chrome. Tap **Share → Add to Home Screen** to install.

## Files
- `index.html` — the game (touch-friendly)
- `manifest.webmanifest` — PWA manifest
- `service-worker.js` — offline caching
- `icons/` — app icons (192, 512)

## One-time setup (GitHub Pages)
1. Create a **new repo** on GitHub (e.g., `quick-draw-pwa`), keep it **Public**.
2. Upload all files from this folder to the repo root (drag/drop in the web UI works).
3. Go to **Settings → Pages**:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` (or `master`) / **root**
4. Save. After ~30–60s, you’ll get a Pages URL like:
   `https://<your-username>.github.io/quick-draw-pwa/`

## Optional: Custom name/icon
- Change `"name"` and `"short_name"` in `manifest.webmanifest`.
- Replace icons in `/icons` (keep the same filenames).

## Local test (optional)
You can serve locally with Python:
```
python3 -m http.server 8080
```
Then open http://localhost:8080 (PWA features still work).

Enjoy the duel! 🤠
