# My Puasa Tracker — standalone iPhone app

This folder is the whole app. It has no server and no account system. Your records are saved only on your iPhone, in the app's own storage.

## Files

- `index.html` — the app
- `sw.js` — lets the app open offline
- `manifest.webmanifest` and the four `.png` files — the Home Screen name and icon

None of these files contain your records. Your data only enters the app when you restore your backup on your phone.

## 1. Export your records from the Claude version

1. Open the tracker in Claude.
2. Go to **Settings (gear) → Export backup (JSON)**.
3. Save the file to **Files** (iCloud Drive or On My iPhone).

## 2. Host the folder on GitHub Pages (free)

A computer is easiest. On iPhone, use Safari and choose **aA → Request Desktop Website** on github.com.

1. Create a free account at github.com and turn on two-factor authentication (Settings → Password and authentication).
2. Create a new repository, e.g. `puasa`, set to **Public** (needed for free GitHub Pages; it holds only the app, not your data).
3. Choose **Add file → Upload files** and upload all 8 files in this folder. Then commit.
4. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch → main → / (root)** and save.
5. After a minute or two, your app is live at `https://<your-username>.github.io/puasa/`.

## 3. Install it on your iPhone

1. Open that address in **Safari** (it must be Safari).
2. Tap **Share → Add to Home Screen → Add**.
3. Open **Puasa** from your Home Screen, tap **Choose your backup file**, pick the JSON from Files, then tap **Restore my records**.
4. Check that the dashboard shows your balance, e.g. 58 days remaining.

From then on, always open the app from the Home Screen icon. The Home Screen app has its own storage, separate from Safari tabs.

## Backups

- **Settings → Export backup (JSON)** opens the share sheet. Choose **Save to Files**.
- The app reminds you if your last backup is more than 30 days old.
- To move to a new phone, install the app there and restore your latest backup.

## Updating the app

Upload the new files to the same repository. The next time you open the app online, it offers **Update**. Your records are kept.
