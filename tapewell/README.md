# Tapewell privacy policy

_Last updated: 5 December 2026_

Tapewell records how you do something on your computer, either as a video (your screen, a tab or your camera, with sound) or as a step-by-step guide with screenshots. It works entirely inside your browser. There is no Tapewell account, server or cloud.

## What Tapewell stores

Videos:

- Your recordings (video and audio), their names, thumbnails and trim/cut settings.
- Your recording settings (what to record, audio and camera choices, bubble position, quality).

Guides:

- The guides you record: each step's instruction text, the page address and title, the position of the element you used and how to find it again (its place in the page and its label, never what you typed), and a screenshot of the visible part of the tab.
- The highlight, zoom and masking settings a guide was recorded with, so steps added later match the rest.
- Your edits: titles, introductions, step text, tips, headings, crops, blurred areas, highlights, arrows, boxes and text labels.
- Your guide settings, including the list of sites you never want recorded.

Both: whether exports carry the "Made with Tapewell" credit (see below), and which mode the popup last showed.

Recordings are saved in your browser profile (IndexedDB) while you record, one second at a time; guides and screenshots are saved there too. Settings are kept in `chrome.storage`. Nothing leaves your device unless you download or copy something and share it yourself.

## What Tapewell does not do

- No account, sign-in or sync service.
- No uploads and no servers of our own: Tapewell makes no network requests at all.
- No analytics, telemetry, crash reporting, advertising or tracking.
- No selling or sharing of data. There is no data on our side to share.
- No remote code: everything Tapewell runs ships inside the extension.

## Recording a video: camera, microphone and screen

- The camera and microphone are used only while you record (and for the live preview and level meter in the popup while it is open).
- Screen and window recording always go through Chrome's own picker; you choose what is shared each time and can stop it from Chrome's "Stop sharing" bar.
- Tab recording captures only the tab you started it on.

## Recording a guide

- Tapewell only records the browser window you started the guide in, and only between **Record** and **Stop**. **Pause** stops it collecting anything until you resume.
- Typed text is **masked by default**: the step says "Type in **Email**", not what you typed, and the field is blurred in the screenshot. You can turn masking off in Settings. **Password fields are always masked**, and their values are never read.
- Anything a site marks as private is **always blurred and never read**: password, card-number and one-time-code fields, and elements carrying the privacy markers used by screen-recording tools (for example `data-private`, `data-sensitive`, `fs-mask`, `hj-suppress`, `rr-block`, `sentry-mask`, `ph-no-capture`). Their text is left out of step instructions too. You can add your own CSS selectors in Settings.
- E-mail addresses and long numbers (card, account and phone numbers) that appear in the page are found when each screenshot is taken and blurred automatically. Detection works on page text and form fields; text drawn inside images, videos or canvases can't be detected, so check screenshots before you share a guide.
- Sites on your excluded list are never recorded: no steps, no screenshots.
- Blurring is applied to the pixels of exported images, so the hidden content can't be recovered from an export. The original screenshot stays in your browser so you can change the blur later; deleting a step or guide deletes its screenshot.
- **Record more** adds steps to a guide you already have, exactly like a new recording, using the masking the guide was recorded with or today's settings, whichever masks more. **Retake screenshot** captures one screenshot of the tab you pick, once; the new screenshot is kept on your device until you choose **Use new screenshot** or **Keep current**, and the one you don't keep is deleted (after a short Undo window).

One recording runs at a time: a video and a guide can't record together.

## Exports, backups and the "Made with Tapewell" credit

Videos (MP4, WebM, GIF, still frames) and guides (HTML, Markdown/ZIP, PDF, copied rich text) are created on your device and saved to your downloads folder or clipboard. Where they go next is up to you.

By default, exported guides (HTML, PDF and Markdown) end with a small "Made with Tapewell" link, and videos exported from the editor end with a 2-second "Recorded with Tapewell" card. The link is a plain link to the Chrome Web Store search for Tapewell: it carries no identifier, nothing is tracked, and Tapewell itself never contacts it. One switch in **Library → Settings → Sharing** turns both off.

A guide **backup** is a single JSON file containing your guides and their screenshots, saved to your downloads folder. Treat it like the guides themselves: it holds the original screenshots, so it can restore blurs you later remove. **Import** reads only the file you pick; its contents are checked and cleaned before anything is saved, and nothing is sent anywhere.

## Permissions

- **tabCapture**: record the current tab and its sound.
- **offscreen**: keep recording a video after the popup closes.
- **activeTab, scripting**: show the countdown, click highlights and drawing pen on the tab you record; for guides, take screenshots and watch for clicks and typing in the tab you record. Only after you start a recording there.
- **storage, unlimitedStorage**: keep your recordings, guides, screenshots and settings on your device; long recordings need more than the default browser quota.
- **Site access (optional)**: asked for only when you start recording a guide (or use Record more or Retake screenshot in the guide editor), so the guide can follow you to other pages and tabs in the same window and the editor can list and capture the tab you pick. Without it, only the page you started on is recorded, and Record more and Retake are started from the Tapewell toolbar button on that tab. Video recording never needs it. You can remove it at any time in `chrome://extensions`.

Tapewell 1.1.0 added "Record a guide" without adding any permission that is granted on install.

## Your control

- Delete single recordings, guides or steps, all videos, or all guides (*Settings → Delete all guides*), in the library. Storage use is shown there.
- Uninstalling the extension removes all of its data from the browser.

## Contact

Questions about this policy can be raised through the extension's Chrome Web Store support page.
