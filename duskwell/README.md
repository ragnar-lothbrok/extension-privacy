# Duskwell privacy policy

_Last updated: 29 November 2026_

Duskwell is a dark mode extension that works entirely inside your browser.

## What Duskwell stores

- Your settings: the master switch, default engine, colour palette, look (brightness, contrast, saturation, hue, sepia, grayscale, image brightness, grey images, font, bolder text), warm light, reading focus, schedule and the other switches on the settings page.
- For sites you change: the site's host name (for example `example.com`) with its on/off choice, engine and look.
- Fixes you make to parts of a site (a CSS selector and the chosen fix) and any custom CSS you add.
- If you use the sunset-to-sunrise schedule: the latitude and longitude you type in. Sun times are worked out on your device.
- For sites found to be dark already: the host name and the time it was checked, so the next visit starts without a flash.
- While a tab is open, which engine its page uses, so the page's embedded frames match. This is cleared when the tab closes.

All of this is kept in `chrome.storage` inside your browser profile. Nothing leaves your device unless you export it yourself, or turn on **Sync with your Chrome profile** (off by default). In that case Chrome's own sync carries your settings to your other signed-in browsers. Duskwell has no server of its own.

## Why Duskwell runs on every site

Dark mode has to change how each page looks, and it has to do so before the page first paints, or you'd see a white flash. So Duskwell's content script is registered for all sites (`<all_urls>`) at `document_start`, in all frames.

On each page the script only:

- reads the page's stylesheets and style attributes to work out which colours to change,
- adds its own style elements (and, on pages built from web components, its own stylesheet inside their shadow roots) and, for the smart engine, adjusts colour values in style attributes (all put back exactly when you turn it off),
- samples a few background colours to tell whether the page is already dark,
- draws the optional on-page tools you turn on (warm light, reading focus, the page switch and the fix-a-part picker).

It does not read or keep page text, form contents, passwords, cookies, browsing history or the address of the page beyond its host name for settings. It does not send anything anywhere.

## What Duskwell does not do

- No account, sign-in or sync service.
- No network requests of any kind. Duskwell has no servers and contacts no one.
- No analytics, telemetry, crash reporting, advertising or tracking.
- No remote code: everything Duskwell runs ships inside the extension.
- Permissions: `storage`, `contextMenus` (the optional right-click items), plus the content script described above.

## Exports

Settings exports are JSON files saved by your browser to your computer. What you do with them is up to you.
