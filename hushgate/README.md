# Hushgate privacy policy

_Last updated: 5 December 2026_

Hushgate is a focus and site-blocking extension that works entirely inside your browser. Its Calm YouTube part hides Shorts, the home feed and recommendations on YouTube when you turn it on.

## What Hushgate stores

- Your block list, allow list, schedules, time budgets and settings.
- Daily counts: how many times each gated site was opened (knocks), how many passes you took, and how many minutes you focused.
- For each time budget you set: how many minutes its sites were in use each day. Only the total per budget is kept, plus, for the current day, a few recent start and end times so two tabs of one budget aren't counted twice. Which pages you opened, and when, is not kept.
- The reasons you type on the pause page, if you use that gate style (the last 300, each up to 280 characters).
- For Calm YouTube, if you turn it on: its switches, block lists, allowlist and limits; how many seconds of video played on YouTube each day (kept about two months) and, for the last week, per channel name for the weekly report; and daily counts of YouTube pages it stopped (a blocked video or channel, a page not on your allowlist, the daily limit). The optional PIN is stored only as a salted SHA-256 hash and is never exported.
- Daily counts older than about four months are removed automatically.

All of this is kept in `chrome.storage.local` in your browser profile. It never leaves your device unless you export it yourself.

## What Hushgate does not do

- No account, sign-in or sync service.
- No servers: Hushgate makes no network requests at all, to us or anyone else.
- No analytics, telemetry, crash reporting, advertising or tracking.
- No reading of the pages you visit (the one exception is YouTube while Calm YouTube is on: see below). Gating uses Chrome's `declarativeNetRequest` rules, which match addresses inside the browser without the extension seeing your browsing history. The time meter for budgets (below) only checks whether its page is in use; it never reads the page's text, forms, cookies or storage.
- No remote code: everything Hushgate runs ships inside the extension.
- No selling or sharing of data. There is no data on our side to share.

## Site access

Chrome only lets an extension redirect a site to its own page if it has access to that site. Hushgate asks for access to the sites you put behind the gate or in a time budget (or to all sites in allow-list mode, and to YouTube when you turn on Calm YouTube) and uses it for that redirect, to send open tabs of a site to the pause page when the gate goes up or a pass ends, and to run the time meter on budget sites. You can refuse: a gated site is then blocked with Chrome's own error page instead, and a budget site's time is not counted. You can remove access any time at `chrome://extensions`.

## Calm YouTube

Calm YouTube is off until you turn it on. When you do, Chrome asks you to let Hushgate read and change pages on youtube.com, m.youtube.com and youtube-nocookie.com (the embedded player). Hushgate then registers a script for those addresses only, using the `scripting` permission. The script hides parts of the page with CSS and small changes inside the page (it reads titles and channel names of the videos on screen to apply your block lists and allowlist), turns autoplay off, sends short links to the normal player, and counts the seconds a video is actually playing. It does not read your account, comments you write, cookies or anything outside YouTube, and does not download videos.

The script keeps a small copy of your switches and schedule in the site's own storage so the page is calm from the first paint; your block lists, allowlist and PIN are never put there.

Right-click items ("Hushgate: block this channel", "block this video", "allow this channel") use the `contextMenus` permission and appear only on YouTube links while Calm YouTube is on. Turning Calm YouTube off removes the script and the menu items; you can also remove Hushgate's YouTube access at `chrome://extensions`.

## Time budgets

If you give sites a daily time budget, Hushgate runs a small script (the time meter) on those sites only, and only where you allowed site access. It needs the `scripting` permission to start that script on the sites you chose. The meter asks the browser four things every second: is this tab showing, is the window focused, was there a mouse, keyboard, scroll or touch event in the last 2 minutes, and is a video or sound playing on the page. From that it sends the extension the start and end times of the time in use, together with the page's address so Hushgate knows which budget it belongs to. The address is used for that match and not stored. Input events are noted only as "something happened"; no keys, text or positions are recorded.

Hushgate does not use the `idle` permission: the meter's own checks are enough to stop counting when you step away. When a budget is nearly used up, the meter can show a small note in the corner of the page; it is drawn in its own isolated layer and doesn't change the page.

## Ambient noise

Noise is generated on your device with the Web Audio API. No audio is downloaded or recorded.

## Removing your data

Use *Clear stats & reasons* on the dashboard (it also clears YouTube watch history; the time already used today on budgets and YouTube is kept, so clearing doesn't hand out a fresh budget or limit), *Reset* under Calm YouTube → Settings for its settings, or remove the extension: Chrome deletes all of its stored data.

## Contact

Questions about this policy can be raised on the extension's store listing.
