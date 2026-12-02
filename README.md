# My Little Habits 🌿

A mobile-first, offline-ready PWA habit tracker. It uses vanilla JavaScript and IndexedDB (no build step, external dependencies, account, or server database).

## Run locally

Serve this folder from a local HTTP server (service workers and installability require HTTPS or localhost). For example:

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080` in a browser.

## Deploy

1. Upload the contents of this folder to a static host that serves HTTPS (GitHub Pages, Netlify, or Cloudflare Pages).
2. Keep `index.html`, `app.js`, `styles.css`, `manifest.webmanifest`, `sw.js`, and `icons/` together at the same site path.
3. Open the deployed HTTPS URL in Safari on iPhone.
4. Tap Share → Add to Home Screen → Add.
5. Launch from the new Home Screen icon. Open it once while online so the service worker can cache the app for offline use.

## Included

- Four tabs: Home, Habits, Calendar, Insights.
- Habit create/edit/pause/archive/restore/delete; categories, frequency, selected weekdays, weekly target field, start date, optional reminder time, emoji and colour.
- Completion toggles stored by local date and habit ID; edits preserve historical records.
- Monthly calendar with completed and scheduled-not-completed markers, date detail, and monthly summaries.
- Daily, weekly and monthly progress summaries, simple weekday bars, garden milestones, no streak features.
- Settings, JSON export/import, IndexedDB persistence, service-worker offline cache, iOS safe-area layout and app icons.

## Data and limitations

Data is local to the browser installation on this device. Export JSON backups before clearing Safari website data or moving to another device. Restoring a backup replaces the current local data. The optional reminder time is stored with the habit as a planning field; this static offline build does not send background notifications. Browser/iOS notification scheduling requires additional notification permission and, for reliable background delivery, a push service. Custom weekly goals are shown separately on Home and can be checked off on flexible days; their weekly count is compared with the chosen target. They are not shown as missed days in the calendar.
