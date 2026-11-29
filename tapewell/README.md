# Tapewell privacy policy

_Last updated: 28 November 2026_

Tapewell is a screen and camera recorder that works entirely inside your browser. There is no Tapewell account, server or cloud.

## What Tapewell stores

- Your recordings (video and audio), their names, thumbnails and trim/cut settings.
- Your recording settings (what to record, audio and camera choices, bubble position, quality).

Recordings are saved in your browser profile (IndexedDB) while you record, one second at a time. Settings are kept in `chrome.storage.local`. Nothing leaves your device unless you download a file and share it yourself.

## What Tapewell does not do

- No account, sign-in or sync service.
- No uploads and no servers of our own: Tapewell makes no network requests at all.
- No analytics, telemetry, crash reporting, advertising or tracking.
- No selling or sharing of data. There is no data on our side to share.
- No remote code: everything Tapewell runs ships inside the extension.

## Camera, microphone and screen

- The camera and microphone are used only while you record (and for the live preview and level meter in the popup while it is open).
- Screen and window recording always go through Chrome's own picker; you choose what is shared each time and can stop it from Chrome's "Stop sharing" bar.
- Tab recording captures only the tab you started it on.

## Permissions

- **tabCapture**: record the current tab and its sound.
- **offscreen**: keep recording after the popup closes.
- **activeTab, scripting**: show the countdown, click highlights and drawing pen on the tab you record, only after you start a recording there.
- **storage, unlimitedStorage**: keep your recordings and settings on your device; long recordings need more than the default browser quota.

## Your control

- Delete single recordings or all of them in the library. Storage use is shown there.
- Uninstalling the extension removes all of its data from the browser.

## Contact

Questions about this policy can be raised through the extension's Chrome Web Store support page.
