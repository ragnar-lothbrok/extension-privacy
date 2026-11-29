# Sidelane privacy policy

_Last updated: 29 November 2026_

Sidelane is a task board extension that works entirely inside your browser.

## What Sidelane stores

- Your boards, columns, labels and tasks: titles, notes, due dates, checklists, priorities, reminders, repeat rules and archive state.
- For tasks you create from a page, selection or link: that page's address and title, and the text you selected.
- Your settings (theme, where captured tasks go, badge on or off).

Boards and tasks are stored in IndexedDB and settings in `chrome.storage.local`, both inside your browser profile. Nothing leaves your device unless you export it yourself.

## What Sidelane does not do

- No account, sign-in or sync service.
- No network requests of any kind. Sidelane has no servers and contacts no one.
- No analytics, telemetry, crash reporting, advertising or tracking.
- No reading of pages in the background. Sidelane has no content scripts and no host permissions. It only sees a page's address, title and selected text at the moment you choose *Add as task*.
- No remote code: everything Sidelane runs ships inside the extension.

## Links in your tasks

Links saved in tasks open only when you click them, like any other link in your browser.

## Exports

JSON, CSV and Markdown exports are files saved by your browser to your computer. What you do with them is up to you.

## Removing your data

Settings → *Delete all data* removes every board, task and setting. Uninstalling the extension also deletes all of its data.

## Contact

Questions about this policy: open an issue at https://github.com/ragnar-lothbrok/extension-privacy/issues or use the support link on the Chrome Web Store listing.
