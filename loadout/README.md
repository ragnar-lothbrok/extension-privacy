# Loadout privacy policy

_Last updated: 29 November 2026_

Loadout is an extension manager that works entirely inside your browser.

## What Loadout stores

- Your profiles (names and which extensions each one turns on), groups, always-on list and schedule rules.
- Notes you write about extensions.
- Your settings (theme, sort order, what the popup shows).
- A short undo history: the on/off state of your extensions before each of the last 15 bulk changes.

All of this is kept in `chrome.storage.local` in your browser profile. It never leaves your device unless you export it yourself.

## What Loadout does not do

- No account, sign-in or sync service.
- No servers: Loadout makes no network requests at all, to us or anyone else.
- No analytics, telemetry, crash reporting, advertising or tracking.
- No access to websites or the pages you visit. Loadout asks for no site access.
- No remote code: everything Loadout runs ships inside the extension.
- No selling or sharing of data. There is no data on our side to share.

## Why Loadout needs these permissions

- **management** (“Manage your apps, extensions, and themes”): this is the whole job. Chrome only lets an extension list your other extensions, show their names, icons and permissions, and turn them on or off if it has this permission. Loadout uses it to show the list, switch profiles, run “disable all except…”, undo, open an extension’s options or details page, and ask Chrome to remove an extension when you click Remove (Chrome shows its own confirmation). The risk badge is worked out on your device from the permission lists Chrome reports; nothing is looked up online.
- **storage**: to keep your profiles, groups, notes, rules and settings in your browser.
- **alarms**: to check once a minute whether a scheduled profile is due.

## Export and import

Export saves a JSON file (profiles, groups, rules, notes, settings and the names of your installed extensions) to your downloads folder. Import reads a file you pick. Neither sends anything anywhere.

## Removing your data

Use *Reset Loadout* on the Backup page, or remove the extension: Chrome deletes all of its stored data. Your extensions stay as they are.

## Contact

Questions about this policy can be raised on the extension’s store listing.
