MY LIFE PLANNER — INSTALLABLE PWA

Files:
- index.html: planner app
- manifest.webmanifest: install metadata and app identity
- sw.js: offline cache/service worker
- icons/: app icons

INSTALLATION:
1. Upload ALL files and folders, preserving their structure, to the ROOT of an HTTPS website.
   GitHub Pages is one free option.
2. Open the published HTTPS website in Chrome on Android.
3. Open Chrome menu (⋮) and choose "Install app" or "Add to home screen".
4. Confirm installation. It should launch in standalone app mode.

IMPORTANT:
- A PWA cannot be installed directly from a local file:// HTML file.
- It must be served from HTTPS (localhost is only for development).
- Planner data is stored locally in the browser/app origin. Avoid clearing its site data.
- Keep the manifest, service worker and icons alongside index.html.
