# Proofnook privacy policy

_Last updated: 29 November 2026_

Proofnook is a writing helper for Chrome: it proofreads, rewrites, summarizes and translates text. It does all of this on your device.

## How the AI works

Proofnook uses the AI that is built into Google Chrome (Gemini Nano and Chrome's on-device translation models). Chrome downloads these models once and then runs them locally on your computer. When you ask Proofnook to check or change text, the text is passed to that local model and the answer comes back from your own computer. It is not sent to Proofnook, to Google or to anyone else for processing.

Chrome itself downloads and updates the models; that download is between Chrome and Google, like any other Chrome component update, and does not include your text.

If the on-device model isn't available on your computer, Proofnook uses its own small rule-based checker, which also runs entirely in your browser. There is no cloud fallback.

## What Proofnook stores

- Your settings (for example the default rewrite style, languages, and sites where the button is turned off).
- Your personal dictionary.
- Your saved actions ("My actions"): the name and instruction you typed for each, and its shortcut slot.

These are kept in your browser's extension storage (`chrome.storage.local`) on this device. Text you check, rewrite, summarize or translate is processed in memory and is not stored. Text you send to the workspace from a page is held in session storage until the workspace opens, and cleared when the browser closes.

## What Proofnook does not do

- No account, sign-in or sync.
- No servers: Proofnook makes no network requests of its own.
- No analytics, telemetry, crash reporting, advertising or tracking.
- No selling or sharing of data. There is no data on our side to share.
- No remote code: everything Proofnook runs ships inside the extension.

## Permissions

- **storage**: keep your settings, dictionary and saved actions on this device.
- **contextMenus**: the right-click menu on selected text.
- **activeTab, scripting**: when you use the right-click menu or a shortcut, run Proofnook in that tab only.
- **sidePanel**: the workspace panel.
- **offscreen**: a hidden extension page that runs Chrome's on-device AI for requests coming from web pages (Chrome only offers these APIs in pages, not in the background worker).
- **Site access (optional)**: only if you allow it on the setup page, so the Proofnook button and underlines appear in text fields as you type. You can remove it at any time in `chrome://extensions`, and you can turn the button off per site in Settings.

## Your control

- Settings → *Reset settings*, and remove dictionary words or saved actions at any time.
- Uninstalling the extension removes all of its data from the browser. Chrome's on-device model is part of Chrome and can be removed by Chrome when disk space runs low.

## Contact

Questions about this policy can be raised through the extension's Chrome Web Store support page.
