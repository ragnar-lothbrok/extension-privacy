# Loudnest privacy policy

_Last updated: 29 November 2026_

Loudnest is a volume booster and equalizer that works entirely inside your browser.

## What Loudnest stores

- Your preferences: remember sound per site, badge on or off, theme.
- Presets you save: their name and sound settings (equalizer, preamp, night mode, width).
- If "Remember the sound per site" is on: for each site where you changed the sound, the site's host name (for example `example.com`), your settings for it and when you last changed them. At most 500 sites are kept, the oldest are dropped first.
- While a tab is being processed: that tab's settings, title and site name, kept in session storage and cleared when the browser closes or Loudnest is reloaded or updated.

Everything is kept in `chrome.storage` inside your browser profile. In Settings you can forget one site or all of them, and delete presets. Removing the extension deletes everything.

## Tab audio

To change a tab's sound, Loudnest captures that tab's audio and plays it straight back to your speakers through a volume, equalizer and compressor graph. The audio is processed in memory as it plays. The level meter, spectrum and loudness leveler only look at the current sound level, and it is never recorded, saved or sent anywhere. Capturing only starts after you click the Loudnest icon or press one of its shortcuts on that tab. It stops when you reset the tab to 100% flat or close it.

## Backups

"Export settings" and "Export presets" save a JSON file to your computer through your browser's downloads. "Import" reads a file you choose. Nothing is uploaded.

## What Loudnest does not do

- No account, sign-in or sync service.
- No network requests of any kind. Loudnest has no servers and contacts no one.
- No analytics, telemetry, crash reporting, advertising or tracking.
- No reading of page content. Loudnest has no content scripts and no host permissions.
- No remote code: everything Loudnest runs ships inside the extension.

## Optional "tabs" permission

If you click "Show tab names", Chrome asks you to allow Loudnest to read tab titles. Loudnest uses them only to label the list of tabs playing audio in the popup. You can remove the permission at any time from the extension's details page.
