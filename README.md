# ပုပ္ပားတောင်ဥယျာဉ် | Popa Mountain Park — PWA & Android App

Git-ready Progressive Web App (PWA) repository for **ပုပ္ပားတောင်ဥယျာဉ် (Popa Mountain Park)** featuring offline caching, instant launch, and automatic GitHub Pages update notifications.

## Included Files
- `index.html` — Main Management Portal
- `01_Main.html` — Main Database System (ပင်မဒေတာဘေ့စ်စနစ်)
- `02_Admin.html` — Administration Section (စီမံဌာနစိတ်)
- `03_Operations.html` — Operations Section (လုပ်ငန်းဌာနစိတ်)
- `04_Finance.html` — Finance & Accounts Section (ငွေစာရင်းဌာနစိတ်)
- `manifest.webmanifest` — Standalone Android PWA configuration & Home Screen App Shortcuts
- `sw.js` — Offline Service Worker with `SKIP_WAITING` update prompt integration
- `icon.svg`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` — Adaptive & standard app icons
- `.nojekyll` — Ensures GitHub Pages serves all assets directly without Jekyll filtering

## 1. Deploy to GitHub Pages
```bash
git init
git add .
git commit -m "Deploy Popa Mountain Park Android PWA"
git branch -M main
git remote add origin https://github.com/drkyawseinwintunpopa-eng/<YOUR-REPO-NAME>.git
git push -u origin main
```
Enable **Settings → Pages → Deploy from branch (`main` / `/root`)**.

## 2. Install Directly as an Android App (Zero Build Needed)
1. Open your published GitHub Pages HTTPS URL in **Google Chrome** on Android.
2. Tap the in-app **Install App** button (or Chrome menu `⋮` → **Install app**).
3. Android generates a standalone WebAPK with full-screen mode, offline caching, and long-press shortcuts for Main DB, Admin, Operations, and Finance.

## 3. Optional: Package as a Standalone `.apk` / `.aab` (PWABuilder / Bubblewrap)
If you want a distributable `.apk` file for staff phones without using Chrome's install prompt:
1. Go to [PWABuilder.com](https://www.pwabuilder.com/) and paste your live GitHub Pages URL.
2. Click **Package for Stores → Android** to download a signed `.apk` and `.aab` (Trusted Web Activity) plus `assetlinks.json` (place inside `.well-known/assetlinks.json` in this repo to hide the browser URL bar completely).
