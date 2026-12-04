# 12-Week Lean Bulk Tracker

A personal, offline-capable web app for iPhone. It stores workout logs and body measurements locally in the browser on the device.

## Important: one-time setup
To install it as a Home Screen app on iPhone, the files must first be hosted at an HTTPS address. This ZIP is the complete app, but it is not itself an installed iPhone app and is not hosted yet.

A simple free option is GitHub Pages:
1. Sign in to GitHub or create a free account.
2. Create a new public repository, e.g. `lean-bulk-tracker`.
3. Upload all files and folders from this ZIP (keep the `icons` folder).
4. In the repository, open Settings → Pages.
5. Under Build and deployment, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site. Open the published HTTPS URL in Safari on your iPhone.
7. In Safari tap Share → Add to Home Screen → Add.

After the first successful visit, the service worker caches the app so it can open offline. Reopen it from the Home Screen icon. Do not clear Safari website data if you want to retain local logs.

## Included
- Workout A, B and C with all prescribed exercises.
- 12 weeks, including deload weeks 4, 8 and 12.
- Set-by-set weight and repetition logging.
- Double-progression guidance.
- Weekly body-weight and waist measurements.
- Training history and JSON backup/restore.

## Privacy and data
The app does not send training data to a server. Logs are stored in local browser storage on the iPhone. Export a backup periodically, and before changing device or clearing browser data.

## Note
This is a practical training log, not a medical device or a substitute for coaching. Use pain-free ranges and adjust exercises if needed.
