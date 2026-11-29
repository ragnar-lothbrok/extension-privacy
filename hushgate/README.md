# Hushgate privacy policy

_Last updated: 28 November 2026_

Hushgate is a focus and site-blocking extension that works entirely inside your browser.

## What Hushgate stores

- Your block list, allow list, schedules and settings.
- Daily counts: how many times each gated site was opened (knocks), how many passes you took, and how many minutes you focused.
- The reasons you type on the pause page, if you use that gate style (the last 300, each up to 280 characters).
- Daily counts older than about four months are removed automatically.

All of this is kept in `chrome.storage.local` in your browser profile. It never leaves your device unless you export it yourself.

## What Hushgate does not do

- No account, sign-in or sync service.
- No servers: Hushgate makes no network requests at all, to us or anyone else.
- No analytics, telemetry, crash reporting, advertising or tracking.
- No reading of the pages you visit. Gating uses Chrome's `declarativeNetRequest` rules, which match addresses inside the browser without the extension seeing your browsing history.
- No remote code: everything Hushgate runs ships inside the extension.
- No selling or sharing of data. There is no data on our side to share.

## Site access

Chrome only lets an extension redirect a site to its own page if it has access to that site. Hushgate asks for access to the sites you put behind the gate (or to all sites in allow-list mode) and uses it only for that redirect, and to reload tabs of a site when a pass ends. You can refuse: the site is then blocked with Chrome's own error page instead. You can remove access any time at `chrome://extensions`.

## Ambient noise

Noise is generated on your device with the Web Audio API. No audio is downloaded or recorded.

## Removing your data

Use *Clear stats & reasons* on the dashboard, or remove the extension: Chrome deletes all of its stored data.

## Contact

Questions about this policy can be raised on the extension's store listing.
