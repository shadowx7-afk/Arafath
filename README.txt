SHAD0W.X7 PWA — Arafath

Files:
- index.html: your original app, PWA-enabled
- manifest.webmanifest: install name, icon, fullscreen settings
- sw.js: offline app-shell cache
- icons/: supplied pixel-heart icon in PWA sizes

Install:
1. Upload the contents of this folder to a static HTTPS host (for example, GitHub Pages).
2. Open the hosted site in Chrome.
3. Use Chrome menu > Install app (or Add to Home screen).
4. Launch it from the home screen for the fullscreen app experience.

Important:
- Service workers and PWA installation require HTTPS or localhost; opening index.html directly as a file will not enable them.
- Your existing app data continues to use browser localStorage. Avoid clearing site data. Use the app's Backup section regularly.
