# Howlet privacy policy

_Last updated: 29 November 2026_

Howlet records step-by-step guides (clicks, typing, page changes and screenshots) and works entirely inside your browser.

## What Howlet stores

- The guides you record: each step's instruction text, the page address and title, the position of the element you used and how to find it again (its place in the page and its label, never what you typed), and a screenshot of the visible part of the tab.
- The highlight, zoom and masking settings a guide was recorded with, so steps added later match the rest.
- Your edits: titles, introductions, step text, tips, headings, crops, blurred areas, highlights, arrows, boxes and text labels.
- Your settings, including the list of sites you never want recorded.

All of this is stored locally in your browser profile (IndexedDB and `chrome.storage`). It never leaves your device unless you export it yourself.

## What Howlet does not do

- No account, sign-in or sync service.
- No servers: Howlet makes no network requests at all, to us or to anyone else.
- No analytics, telemetry, crash reporting, advertising or tracking.
- No selling or sharing of data. There is no data on our side to share.
- No remote code: everything Howlet runs ships inside the extension.

## While recording

- Howlet only records the browser window you started recording in, and only between **Record** and **Stop**. **Pause** stops it collecting anything until you resume.
- Typed text is **masked by default**: the step says "Type in **Email**", not what you typed, and the field is blurred in the screenshot. You can turn masking off in Settings. **Password fields are always masked**, and their values are never read.
- Anything a site marks as private is **always blurred and never read**: password, card-number and one-time-code fields, and elements carrying the privacy markers used by screen-recording tools (for example `data-private`, `data-sensitive`, `fs-mask`, `hj-suppress`, `rr-block`, `sentry-mask`, `ph-no-capture`). Their text is left out of step instructions too. You can add your own CSS selectors in Settings.
- E-mail addresses and long numbers (card, account and phone numbers) that appear in the page are found when each screenshot is taken and blurred automatically. Detection works on page text and form fields; text drawn inside images, videos or canvases can't be detected, so check screenshots before you share a guide.
- Sites on your excluded list are never recorded: no steps, no screenshots.
- Blurring is applied to the pixels of exported images, so the hidden content can't be recovered from an export. The original screenshot stays in your browser so you can change the blur later; deleting a step or guide deletes its screenshot.

## Adding to a guide later

- **Record more** adds steps to a guide you already have. It records exactly like a new recording (same window rule, same masking, Pause and Stop), using the masking the guide was recorded with or today's settings, whichever masks more.
- **Retake screenshot** captures one screenshot of the tab you pick, once, after the countdown you chose. On that page Howlet looks for the step's element to place the highlight and blurs private details as above; every filled-in text field is blurred when masking is on, because Howlet can't tell who typed it. The new screenshot is kept on your device until you choose **Use new screenshot** or **Keep current**; the one you don't keep is deleted (after a short Undo window).

## Exports and backups

HTML, Markdown/ZIP, PDF and copied rich text are created on your device and saved to your downloads folder or clipboard. Where they go next is up to you.

A **backup** is a single JSON file containing your guides and their screenshots, saved to your downloads folder. Treat it like the guides themselves: it holds the original screenshots, so it can restore blurs you later remove. **Import** reads only the file you pick; its contents are checked and cleaned before anything is saved, and nothing is sent anywhere.

## Permissions

- **activeTab, scripting**: take screenshots and watch for clicks and typing in the tab you record.
- **tabs**: follow the recording across tabs in the same window (tab switches, page addresses and titles), and list your open tabs so you can pick one for Record more or Retake screenshot.
- **storage, unlimitedStorage**: keep guides and screenshots on your device.
- **Site access (optional)**: asked for when you start recording (or use Record more or Retake screenshot in the editor), so the recorder can keep going when you move to other pages and tabs and the editor can capture the tab you pick. Without it, only the page you started on is recorded, and Record more and Retake are started from the Howlet toolbar button on that tab. You can remove it at any time in `chrome://extensions`.

No new permissions were added for Record more or Retake screenshot.

## Your control

- Delete single steps, whole guides, or everything (*Settings → Delete all guides*).
- Uninstalling the extension removes all of its data from the browser.

## Contact

Questions about this policy can be raised through the extension's Chrome Web Store support page.
