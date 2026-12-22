# Spending tracker

A phone app for logging daily spending. It has no account, server or ads. Entries are saved only on the phone that made them, never in this repository.

## Put it online

1. Create a **public** repository, for example `spending-tracker`.
2. Choose **Add file > Upload files**, drop in every file from this folder, and commit.
3. Open **Settings > Pages**. Set **Source** to **Deploy from a branch**, choose `main` and `/(root)`, then **Save**.
4. After up to 10 minutes the app is at `https://YOUR-USERNAME.github.io/spending-tracker/`.

## Install it on a phone

Do this before adding entries, because the installed app and the browser can keep separate records.

- iPhone: open the address in Safari, then Share > Add to Home Screen.
- Android: open it in Chrome, then the menu > Add to Home screen or Install app.

## Backups

Settings > **Save a backup** makes a file you can keep in Drive, iCloud or a chat to yourself. **Restore** adds a backup to what is on the phone and never deletes entries. Deleting the app or clearing the browser's data deletes the entries.

Never upload a backup file to this repository: it is public.

## Files

| File | What it does |
| --- | --- |
| `index.html` | The whole app |
| `sw.js` | Lets it open without internet |
| `manifest.webmanifest`, `icon-*.png` | Name and icon on the home screen |
