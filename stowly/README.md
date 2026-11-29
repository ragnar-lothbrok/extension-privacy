# Stowly privacy policy

_Last updated: 29 November 2026 (version 1.0.1)_

Stowly is a session manager and tab saver that works entirely inside your browser.

## What Stowly stores

- **Saved sessions**: the address, title and tab-group details (name, colour, collapsed) of the tabs you park or import, which window they were in, whether they were pinned, and the session names you choose.
- **History snapshots**: a copy of your open windows (the same details as above) taken every few minutes when something changed, when you close a window, and when Chrome closed with tabs that did not come back on the next start. The most recent 60 automatic snapshots are kept (you can change this), plus up to 40 others.
- **A live copy of your open windows**, updated as you browse, so your tabs can be brought back if Chrome closes or crashes.
- **Settings**, such as the snapshot interval and theme.
- Tabs showing `data:` or `javascript:` addresses are never saved (they can't be reopened), so parking leaves them open.
- If a page uses a small inline (data URL) icon, that icon is kept with the tab. Stowly never downloads icons; it shows the ones Chrome already has cached through Chrome's own favicon service.

All of this is kept in your browser profile (IndexedDB and `chrome.storage.local`). It never leaves your device unless you export it yourself.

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
- **favicon**: show site icons from Chrome's own cache, without fetching anything from the web.

Stowly has no access to the content of any website.

## Removing your data

Delete sessions or snapshots in Stowly (Settings → Data has *Delete all sessions* and *Clear history*), or remove the extension: Chrome deletes all of its stored data.

## Contact

Questions about this policy can be raised at https://github.com/ragnar-lothbrok/extension-privacy/issues.
