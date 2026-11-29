# Typeloom privacy policy

_Last updated: 28 November 2026_

Typeloom is a text expander that works entirely inside your browser.

## What Typeloom stores

- Your snippets, folders and settings.
- A per-snippet usage count (how many times it was used and roughly how many characters it saved).

All of this is stored in your browser profile with `chrome.storage.local`. It never leaves your device unless you export it yourself.

## What Typeloom reads

- To spot a shortcut, Typeloom looks at the few characters just before your caret in the field you are typing in. This happens on your device, the text is not stored, and it is never read in password fields or on sites you turned Typeloom off for.
- Your clipboard is read only when a snippet contains `{clipboard}` and only if you allowed clipboard access in Settings. Typeloom writes to the clipboard when a page refuses typed text, so you can paste the snippet yourself.

## What Typeloom does not do

- No account, sign-in or sync service.
- No servers: Typeloom makes no network requests at all.
- No analytics, telemetry, crash reporting, advertising or tracking.
- No selling or sharing of data. There is no data on our side to share.
- No remote code: everything Typeloom runs ships inside the extension.

## Permissions

- `storage`: keep your snippets and settings.
- `scripting` and `activeTab`: insert a snippet you picked in the popup or palette into the tab you are on.
- Access to all sites (optional, asked when you set Typeloom up): expand shortcuts as you type on any site.
- `clipboardRead` and `offscreen` (optional): only for the `{clipboard}` placeholder.

You can remove the optional permissions at any time in Typeloom's Settings or at `chrome://extensions`.

## Removing your data

Use *Import & export → Delete everything* in Typeloom's settings, or remove the extension: Chrome deletes its stored data with it.

## Children's privacy

Typeloom collects no data from anyone, including children under 13.

## Changes to this policy

If Typeloom's data practices ever change, this policy will be updated and the date above will change.

## Contact

Questions about this policy can be raised at https://github.com/ragnar-lothbrok/extension-privacy/issues.
