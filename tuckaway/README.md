# Tuckaway privacy policy

_Last updated: 29 November 2026_

Tuckaway is a tab saver that works entirely inside your browser.

## What Tuckaway stores

- The tabs you save: their address, title, whether they were pinned, and when they were saved, grouped the way you arrange them (group names, stars, locks).
- For tabs that were in a Chrome tab group, the group's name and colour, so the group can be rebuilt when you restore them.
- Group notes and reopen times you set.
- Session snapshots: the addresses and titles of the tabs in your open windows, taken every 30 minutes and when Chrome starts, so you can recover after a crash. You can turn this off and delete snapshots at any time.
- Your settings (auto-sleep rules, never-sleep and never-save sites, saving options, theme).
- Two counters for the popup: how many tabs you have saved and how many were put to sleep.
- If you turn on automatic backup: your backup choices (where, how often, how many to keep), when the last backup ran and how it went, and a reference to the folder you picked, so Tuckaway can write there again. The folder reference is kept in the extension's own IndexedDB; it is not a copy of the folder and gives no access to anything else on your computer.

All of this is kept in `chrome.storage.local` (and that one folder reference in IndexedDB) inside your browser profile. Nothing leaves your device: automatic backups, if you turn them on, are files on your own computer, and exports are files you save yourself.

## What Tuckaway does not do

- No account, sign-in or sync service.
- No network requests of any kind. Tuckaway has no servers and contacts no one. Site icons come from Chrome's local icon cache.
- No analytics, telemetry, crash reporting, advertising or tracking.
- No reading of page content. Tuckaway sees the address and title of your tabs so it can save, restore and put them to sleep.
- Incognito tabs are never saved, snapshotted or written to disk, even if you allow Tuckaway in incognito. Saving in an incognito window leaves its tabs open and tells you why.
- The only system information read is free memory, and only if you turn on "only sleep when free memory is low". It is used on the spot and not stored.
- No remote code: everything Tuckaway runs ships inside the extension.

## Automatic backups (optional, off until you turn them on)

Extension storage is deleted with the extension, so a reinstall, a profile reset or a broken update could lose your saved tabs. Automatic backup copies them to a real file on your computer:

- **What is in a backup:** the same JSON as "Export everything": your saved groups (tab addresses and titles, pins, tab groups, notes, stars, locks, reopen times) and your settings. Session snapshots, page content, history, cookies and passwords are never in it. User names and passwords written inside an address (`https://name:password@…`) are removed. Incognito tabs are never saved, so they are never in a backup.
- **Where it goes:** either a folder you pick (Chrome's folder picker; Tuckaway can only write inside that folder and only creates files named `tuckaway-backup-<date>.json`), or your Downloads folder in `Downloads/Tuckaway/`.
- **When:** about a minute after your saved tabs change, and at least once a day (you can change both). Tuckaway keeps the last 10 backups (you can change that) and deletes only older backup files it wrote itself; other files are never touched.
- **Nothing is uploaded.** The files stay on your computer. If that folder is synced by a cloud drive you use, the drive's own policy applies to the copies.
- **A folder you pick needs no extra permission**, but Chrome may ask you to allow the folder again, for example after it restarts. Until you do, backups wait, and Tuckaway shows a warning with an "Allow access" button.
- **The Downloads option uses the optional `downloads` permission.** Chrome asks for it only when you choose this option; it is not requested at install. Tuckaway uses it only to save its backup files and to remove its own older backups. It doesn't read, open or list your other downloads. Switching back to a folder gives the permission back.
- Restoring a backup reads the file you pick (or one listed from your backup folder) on your device. You choose to add only what's missing or to replace your saved tabs; nothing else happens with the file.

## Permissions

- `tabs`, `tabGroups`: read the address and title of your tabs and the name and colour of their tab groups, so they can be saved, closed, reopened and regrouped.
- `storage`, `unlimitedStorage`: keep the data above in your browser.
- `contextMenus`, `alarms`: right-click menu items, idle-tab checks, snapshots and scheduled reopening.
- `favicon`: site icons from Chrome's local icon cache.
- `system.memory`: free memory, only for the optional low-memory rule.
- `scripting` and optional access to all sites: only for the unsaved-form guard below.
- `downloads` (optional, requested only if you choose to keep automatic backups in your Downloads folder): save backup files to `Downloads/Tuckaway/` and remove Tuckaway's own older backups.

## The optional unsaved-form guard

If you turn on "Don't sleep tabs with unsaved form text", Chrome asks you to allow Tuckaway on all sites. Tuckaway then runs a small script on pages that only notices *that* you typed in a form field, so auto-sleep can skip that tab. It never reads, stores or sends what you typed. Turning the option off removes the script and gives the permission back.

## Exports

JSON and text exports are files saved by your browser to your computer. What you do with them is up to you.

## Removing your data

Delete groups in the saved list, or remove the extension: Chrome deletes all of its stored data with it. Backup files are ordinary files on your computer, so they stay where they are when Tuckaway is removed (that's what lets you get your tabs back after reinstalling); delete them like any other file if you don't want them.
