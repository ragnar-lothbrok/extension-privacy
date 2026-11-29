# Privacy Policy — Page Capture Pro

**Effective date:** November 29, 2026

Page Capture Pro is a Chrome extension that saves web pages as screenshots, MHTML/HTML files, single self-contained HTML files and ZIP bundles, copies screenshots to the clipboard, and builds side-by-side comparison reports. It can also open a screenshot in its own editor (crop, arrows, boxes, text, blur), save just a selected part of a page, let you edit a page before saving it, make a clean print or PDF copy, download a page's images, and save several open tabs at once. This policy explains what the extension does with data.

## Summary

Page Capture Pro does **not** collect, transmit, sell or share any personal data. Everything happens locally in your browser. Every file it creates is saved to your own computer, and screenshots you copy go only to your own clipboard.

## What the extension accesses

To do its job, the extension reads the pages you ask it to capture:

- **The current tab**, only when you click a capture, copy or tool button, choose one of the extension's right-click menu items, or press one of its keyboard shortcuts.
- **What you select on a page**, when you choose Save selection. Only the selected part (with the styles it needs) goes into the file or screenshot.
- **The screenshot editor**, a page of the extension itself. A screenshot you open in it is handed over through the extension's own storage in your browser (IndexedDB) and deleted from there as soon as the editor tab has it. Crops, marks and blurred or blacked-out areas are drawn into the image on your computer when you download or copy it; blurred parts are changed in the image pixels, so the original is not in the saved file. Nothing is uploaded.
- **Edit mode**, which adds a small toolbar to the page you are on. Your edits (removed blocks, highlights, notes, hidden images) change only that tab, are not stored anywhere, and are gone when you reload the page.
- **Clean print / PDF**, which reads the page you are on to build a clean copy: the article text is picked out on your computer, with no reader service involved. Printing and "Save as PDF" use Chrome's own print dialog.
- **Download images**, which lists the images of the page you are on and downloads the ones you choose. The images are loaded from the page's own servers, as when you view the page.
- **Your open tabs**, only when you click "Save tabs" in "Save several tabs": all tabs in the window, or the ones you selected, are saved into one ZIP. Tabs you did not choose are not read.
- **URLs you enter or choose**: "Capture this URL in a new tab", Compare, the URL list for batch capture, and links you right-click and choose "Capture this link". The extension opens these in a temporary tab, captures them, and closes that tab. Your current page is not changed.
- **Go to URL**, which loads the URL you type in your current tab.
- **Page assets** (images, stylesheets, scripts) when you turn on "Download Page Assets". These are downloaded from the page's own servers, just as your browser loads them when you view the page.
- **Images, stylesheets, fonts and icons of the page** when you save a single HTML file, so they can be built into that one file. They are fetched from the same servers the page loaded them from, usually straight from your browser's cache. Scripts are not saved, and password fields are left empty in the saved file.

This content is processed in memory and written straight to your Downloads folder, or to your clipboard when you choose Copy. None of it is sent to the developer or any third party.

## What the extension stores

The extension saves only your own preferences and drafts in Chrome's extension storage, so they are still there the next time you open it:

- The on/off state of its options (overlay removal, page assets, editing screenshots before saving, capture in a new tab, and which tabs and formats "Save several tabs" uses). Chrome may sync these between your own signed-in browsers, like other extension settings.
- The URLs you last typed into Compare and the batch list. These stay on this device only.

It does not keep captures, page content or browsing history. The only exception is brief: a screenshot on its way to the screenshot editor waits in the extension's IndexedDB until the editor tab opens it (usually under a second) and is then deleted; one the editor never opened (for example, its tab was closed while loading) is removed the next time a screenshot is sent to the editor, once it is more than 10 minutes old. Removing the extension deletes all of this stored data.

## What the extension does not do

- No accounts, sign-ins or user profiles.
- No analytics, tracking, telemetry or advertising.
- No remote servers. The extension has no backend and makes no network requests other than loading the pages, page assets and images you ask it to capture or download. Article extraction, page cleaning, edits and image lists are all worked out in your browser.
- No browsing history collection. Its background script only runs captures you start; it does not watch the pages you visit.

## Permissions

| Permission | Why it is needed |
|---|---|
| `activeTab` | Access the tab you are on, only after you open the extension or press its keyboard shortcut. |
| `tabs` | Read the current tab's URL and title for file names, and open the temporary tabs used to capture URLs you enter. |
| `scripting` | Run capture code in the page: scroll for full-page screenshots, hide cookie banners and overlays, collect assets and images, read a selection or the article text, and show the edit toolbar. |
| `pageCapture` | Save the page as an MHTML file. |
| `downloads` | Save screenshots, MHTML/HTML files, ZIP bundles, images and reports to your computer. |
| `contextMenus` | Add "Capture this link" to the right-click menu on links, "Save selection" on selected content, and the page tools (edit, clean print, download images) on pages. |
| `storage` | Remember your options and the URLs you last typed, as described above. |
| Optional site access (`<all_urls>`) | Requested only when you capture a URL in a new tab, run Compare or batch capture, use Go to URL, save a single HTML file, save several tabs, download images as a ZIP, or press "Allow access" in Clean print or Download images, so the extension can capture pages on other sites, read the tabs you chose, and fetch images and fonts hosted on other sites. You can decline it or remove it at any time in `chrome://extensions`. |

Versions 2.8 and 2.9 add no new permissions; the 2.9 screenshot editor uses only the existing `downloads` permission to save edited images. Clean print does not use Chrome's debugger permission: printing goes through Chrome's normal print dialog.

## Your files

Captured files exist only where you save them. The extension cannot see or delete them afterwards. You control them completely.

## Children's privacy

The extension collects no data from anyone, including children under 13.

## Changes to this policy

If the extension's data practices ever change, this policy will be updated and the effective date above will change. Material changes will be noted in the extension's release notes.

## Contact

Questions about this policy can be raised at https://github.com/ragnar-lothbrok/webpage-capture-pro/issues.
