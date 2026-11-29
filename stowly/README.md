# Stowly privacy policy

_Last updated: 29 November 2026 (version 1.1.0)_

Stowly is a session manager and tab saver that works entirely inside your browser.

## What Stowly stores

- **Saved sessions**: the address, title and tab-group details (name, colour, collapsed) of the tabs you park or import, which window they were in, whether they were pinned, and the session names you choose.
- **History snapshots**: a copy of your open windows (the same details as above) taken every few minutes when something changed, when you close a window, and when Chrome closed with tabs that did not come back on the next start. The most recent 60 automatic snapshots are kept (you can change this), plus up to 40 others.
- **A live copy of your open windows**, updated as you browse, so your tabs can be brought back if Chrome closes or crashes.
- **Settings**, such as the snapshot interval and theme.
- **If you turn on automatic backup:** your backup choices (where, how often, how many to keep), when the last backup ran and how it went, and a reference to the folder you picked so Stowly can write there again. The folder reference is kept in the extension's own IndexedDB; it is not a copy of the folder and gives no access to anything else on your computer.
- Tabs showing `data:` or `javascript:` addresses are never saved (they can't be reopened), so parking leaves them open.
- If a page uses a small inline (data URL) icon, that icon is kept with the tab. Stowly never downloads icons; it shows the ones Chrome already has cached through Chrome's own favicon service.

All of this is kept in your browser profile (IndexedDB and `chrome.storage.local`). It never leaves your device: automatic backups, if you turn them on, are files on your own computer, and exports are files you save yourself.

## Automatic backups (optional, off until you turn them on)

Extension storage is deleted with the extension, so a reinstall, a profile reset or a broken update could lose your sessions. Automatic backup copies them to a real file on your computer:

- **What is in a backup:** the same JSON as the "JSON backup" export: your saved sessions (tab addresses and titles, windows, pins, tab groups, session names). History snapshots, the live copy of your windows, page content, cookies and passwords are never in it. User names and passwords written inside an address (`https://name:password@…`) are removed. Private (incognito) windows are never captured, so they are never in a backup.
- **Where it goes:** either a folder you pick (Chrome's folder picker; Stowly can only write inside that folder and only creates files named `stowly-backup-<date>.json`), or your Downloads folder in `Downloads/Stowly/`.
- **When:** about a minute after your saved sessions change, and at least once a day (you can change both). Stowly keeps the last 10 backups (you can change that) and deletes only older backup files it wrote itself; other files are never touched.
- **Nothing is uploaded.** The files stay on your computer. If that folder is synced by a cloud drive you use, the drive's own policy applies to the copies.
- **A folder you pick needs no extra permission**, but Chrome may ask you to allow the folder again, for example after it restarts. Until you do, backups wait, and Stowly shows a warning with an "Allow access" button.
- **The Downloads option uses the optional `downloads` permission.** Chrome asks for it only when you choose this option; it is not requested at install. Stowly uses it only to save its backup files and to remove its own older backups. It doesn't read, open or list your other downloads. Switching back to a folder gives the permission back.
- Restoring a backup reads the file you pick (or one listed from your backup folder) on your device. You choose to add only what's missing or to replace your sessions; nothing else happens with the file.

## What Stowly does not do

- No account, sign-in or sync service.
- No servers: Stowly makes no network requests of its own, to us or anyone else. Its pages are locked to make no connections at all.
- No analytics, telemetry, crash reporting, advertising or tracking.
- No reading of page content. Stowly sees tab addresses and titles through Chrome's tabs API, never what is on the page.
- No remote code: everything Stowly runs ships inside the extension.
- No selling or sharing of data. There is no data on our side to share.

## Permissions

- **tabs**: read the address and title of your tabs so they can be saved, closed, restored, searched, and put to sleep.
- **tabGroups**: save and recreate tab group names, colours and collapsed state.
- **storage** and **unlimitedStorage**: keep your sessions and history on your device, however many tabs you save.
- **alarms**: take the automatic snapshot every few minutes.
- **alarms** also runs the optional automatic backup: a minute after sessions change, and an hourly check for the daily backup.
- **favicon**: show site icons from Chrome's own cache, without fetching anything from the web.
- **downloads** (optional, requested only if you choose to keep automatic backups in your Downloads folder): save backup files to `Downloads/Stowly/` and remove Stowly's own older backups.

Stowly has no access to the content of any website.

## Removing your data

Delete sessions or snapshots in Stowly (Settings → Data has *Delete all sessions* and *Clear history*), or remove the extension: Chrome deletes all of its stored data. Backup files are ordinary files on your computer, so they stay where they are when Stowly is removed (that's what lets you get your sessions back after reinstalling); delete them like any other file if you don't want them.

## Contact

Questions about this policy can be raised at https://github.com/ragnar-lothbrok/extension-privacy/issues.
