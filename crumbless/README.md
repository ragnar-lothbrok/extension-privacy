# Crumbless privacy policy

Last updated: 28 November 2026

Crumbless rejects cookie banners on the pages you visit. It does this entirely inside your browser.

**What it stores, on your device only** (in Chrome's extension storage):
- How many banners it handled, overall, per website address (host name only, such as `example.com`) and per consent platform.
- An activity log of the last 500 banners and pop-ups it handled: time, host name, what it did, and the text of the button it clicked. You can turn the log off or clear it in Settings.
- Your settings, the websites where you paused it, and any rules you made.
- For the current browsing session, what it did on each open tab, so the popup can tell you.

**What it does not do:**
- It makes no network requests. There is no server, no account, no analytics, no ads and no tracking.
- It does not read or keep page content, form data, cookies or browsing history.
- It does not sell or share any data, because it never collects any.

**Report a banner it missed** copies the page address and the banner's HTML to your clipboard when you press the button. Crumbless does not send it anywhere; you decide whether to paste it somewhere.

**Permissions:**
- *Read and change data on websites* (content script on all pages): needed to find and dismiss cookie banners wherever they appear, including in consent iframes.
- *storage*: keeps the counts and your paused sites.
- *activeTab* and *scripting*: used only when you press "Report a banner it missed", "Pick a banner to remove…" or "Check this page again" in the popup, on the current tab.
- *contextMenus*: the "Pause or resume on this site" entry on the toolbar icon's right-click menu.

**Backup files** you export are saved where you choose and contain only your settings, paused sites and rules.

Removing the extension deletes all of its stored data.
