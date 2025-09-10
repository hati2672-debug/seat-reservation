Seat Reservation — PWA Package
==============================

This is a Progressive Web App (PWA) build of your seat reservation site.
It works offline and can be installed on Android via Chrome (Add to Home screen).

Files:
- index.html, seats.html, confirm.html
- manifest.webmanifest
- service-worker.js
- icons/icon-192.png, icons/icon-512.png

Quick Start (no server):
1) You can open index.html directly, but for install prompts you need HTTPS or localhost.

Quick Start (recommended - GitHub Pages):
1) Create a new GitHub repo (public), upload all files from this folder (keep paths).
2) In the repo: Settings → Pages → Source: 'Deploy from a branch' → Branch: main / root → Save.
3) Open the site URL shown under Pages. Chrome on Android will show 'Install app' or 'Add to Home screen'.

Convert to APK (optional):
- Go to https://www.pwabuilder.com
- Enter your deployed URL (GitHub Pages link), click 'Start', then 'Build My PWA' → 'Android' → 'Generate APK'.
- You’ll get a ready-made APK without using Android Studio.

Enjoy!