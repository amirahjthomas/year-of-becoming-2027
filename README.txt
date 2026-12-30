# My 2027 Planner — The Year of Becoming

This is a standalone, offline-first Progressive Web App (PWA) starter built for iPhone Safari.

## Included
- Home dashboard
- Annual goals with progress sliders
- Daily habit and priority checklists (reset by date)
- Faith declarations and rotating affirmations
- Scripture study notes
- Monthly intentions and three priorities
- Journal entries
- Local browser storage
- JSON backup export/import
- Web app manifest, icon, and service worker for offline caching

## Important privacy and offline notes
- Planner data stays in this browser profile on this device using localStorage. It is not encrypted, synced, or automatically backed up.
- Export a JSON backup regularly from More → Export backup.
- Offline operation requires the app to be served from HTTPS (or localhost); opening index.html directly as a file does not enable service workers.
- Publish all files in this folder to a static HTTPS host. Keep the files together in the same directory.

## Install on iPhone
1. Publish the folder to an HTTPS website.
2. Open the website in Safari while online.
3. Wait for it to load, then tap Share → Add to Home Screen.
4. Enable “Open as Web App” if shown, then tap Add.
5. Open the new Home Screen icon once while online to cache the app.
6. Test by turning on Airplane Mode and reopening the app.

## Updating
If you change files, update the CACHE version in sw.js (for example, year-of-becoming-v2) and republish.
