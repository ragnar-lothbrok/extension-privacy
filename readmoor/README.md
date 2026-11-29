# Readmoor privacy policy

_Last updated: 28 November 2026_

Readmoor is a read-later, highlighting and offline reading extension that works entirely inside your browser.

## What Readmoor stores

- Pages you choose to save: their address, title, author, date, the cleaned article text and images, and (if you turn it on) a full-page copy.
- Your highlights, notes, tags, collections, reading progress and settings.

All of this is stored locally in your browser profile (IndexedDB and `chrome.storage.local`). It never leaves your device unless you export it yourself.

## What Readmoor does not do

- No account, sign-in or sync service.
- No servers of our own: Readmoor makes no network requests to us or to anyone else on our behalf.
- No analytics, telemetry, crash reporting, advertising or tracking.
- No selling or sharing of data. There is no data on our side to share.
- No remote code: everything Readmoor runs ships inside the extension.

## Network activity

The only network traffic is what saving a page needs:

- loading the page you save (or, for *Save link for later* and *Save all tabs*, loading those pages in a background tab), and
- downloading that page's own images, stylesheets and fonts so the offline copy works without a connection.

Requests go straight from your browser to the site you are saving, like visiting it yourself.

Text-to-speech uses only voices installed on your device; voices that stream audio from a server are skipped.

## Permissions

- **activeTab, scripting**: read the article in the tab you save and show the highlighter there.
- **storage, unlimitedStorage**: keep your library and offline copies on your device.
- **contextMenus**: right-click actions.
- **Site access (optional)**: only if you allow it, so highlights can re-appear when you revisit pages and links can be saved in the background. You can remove it at any time in `chrome://extensions`.

## Your control

- Export everything at any time (JSON backup, Markdown, CSV) from the library.
- Delete single items, or everything via *Settings → Delete everything*.
- Uninstalling the extension removes all of its data from the browser.

## Contact

Questions about this policy can be raised through the extension's Chrome Web Store support page.
