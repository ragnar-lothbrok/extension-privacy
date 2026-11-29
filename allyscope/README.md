# Allyscope privacy policy

_Last updated: 29 November 2026_

Allyscope is an accessibility checker that runs entirely inside your browser.

## What Allyscope reads

When you run an audit, Allyscope reads the page in that tab (its elements, styles and text) to check it against accessibility guidelines. It only does this for the tab you choose and only when you ask: it has no scripts that run on pages by themselves and no access to sites at install time.

Clicking the toolbar button gives Allyscope access to that one tab. If you start an audit from the side panel or DevTools instead, Allyscope asks you to allow access (to that site, or to all sites when the browser hides the tab's address). You can decline, and you can remove the access at any time on the extensions page. It is only used to run the audits you start.

## What Allyscope stores

- Your settings (WCAG version, level, which rules are on), in `chrome.storage.local`.
- The latest report for each tab you audited (the page's address and title, the elements with issues, and the page's headings and landmarks), in session storage. It is removed when the tab is closed or navigates, and when the browser closes.

## What Allyscope does not do

- No network requests. There are no servers, and no page content, addresses, screenshots or reports are sent anywhere.
- No analytics, telemetry, crash reporting, advertising or tracking.
- No account or sign-in.
- No remote code: everything Allyscope runs ships inside the extension.

The *Understanding WCAG* links in a report open w3.org only when you click them.

## Exports

JSON, CSV, HTML and PDF exports are files your browser saves to your computer. What you do with them is up to you.

## Removing your data

Closing the tab clears its report. *Settings → Reset to defaults* clears your settings. Uninstalling the extension removes everything it stored.
