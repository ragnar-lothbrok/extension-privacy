# Plugdeck privacy policy

_Last updated: 29 November 2026 (version 1.1.1)_

Plugdeck is an extension manager that works entirely inside your browser.

## What Plugdeck stores

- Your profiles (names and which extensions each one turns on), groups, always-on list and schedule rules.
- Notes you write about extensions.
- Your settings (theme, sort order, what the popup shows).
- A short undo history: the on/off state of your extensions before each of the last 15 bulk changes.
- The permissions and version each installed extension had when Plugdeck last looked, so it can tell you when an update adds new access, plus a list of the last 50 such changes until you dismiss them.

All of this is kept in `chrome.storage.local` in your browser profile. It never leaves your device unless you export it yourself.

## What Plugdeck does not do

- No account, sign-in or sync service.
- No servers: Plugdeck makes no network requests at all, to us or anyone else.
- No analytics, telemetry, crash reporting, advertising or tracking.
- No access to websites or the pages you visit. Plugdeck asks for no site access and doesn't read your tabs.
- No remote code: everything Plugdeck runs ships inside the extension.
- No selling or sharing of data. There is no data on our side to share.

## Why Plugdeck needs these permissions

- **management** (“Manage your apps, extensions, and themes”): this is the whole job. Chrome only lets an extension list your other extensions, show their names, icons and permissions, and turn them on or off if it has this permission. Plugdeck uses it to show the list, switch profiles, run “disable all except…”, undo, reload an unpacked extension, launch an app, notice when an extension is installed, updated or removed, and ask Chrome to remove an extension when you click Remove (Chrome shows its own confirmation). The risk badge is worked out on your device from the permission lists Chrome reports; nothing is looked up online.
- **storage**: to keep your profiles, groups, notes, rules and settings in your browser.
- **alarms**: to check once a minute whether a scheduled profile is due.

Plugdeck also registers keyboard shortcuts (open Plugdeck, apply your first three profiles). Shortcuts need no permission and you can change or clear them at chrome://extensions/shortcuts.

## Export and import

Export saves a JSON file (profiles, groups, rules, notes, settings and the names of your installed extensions) to your downloads folder. The extension list (Copy list / Download .md) puts the names, versions, on/off state, notes and, for Web Store extensions, their store addresses in your clipboard or a file. Import reads a file you pick. None of these sends anything anywhere.

## Removing your data

Use *Reset Plugdeck* on the Backup page, or remove the extension: Chrome deletes all of its stored data. Your extensions stay as they are.

## Contact

Questions about this policy can be raised on the extension’s store listing.
