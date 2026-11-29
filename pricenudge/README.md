# PriceNudge Privacy Policy

**Effective date:** 28 November 2026

PriceNudge is a browser extension that alerts you when a price or number you picked on a web page goes up, down or past a target. This policy explains what the extension handles and where it goes.

**The short version:** everything stays in your browser. PriceNudge has no account, no servers, no analytics and no ads. We never receive, sell or share your data.

## What PriceNudge stores

PriceNudge saves only what it needs to run your alerts, in your browser's own extension storage (`chrome.storage.local`) on your device:

| What | Why |
|---|---|
| Each alert you create: its name, the page address, the XPath / CSS path of the element you picked, the values it read (baseline, latest, a short list of recent readings for the trend line), your rule, check schedule and quiet time, and when it was last checked or fired | To check the right element on the right page and decide when to alert you |
| The last 50 alerts that fired (name, page address, old and new value, % change, time) | To show your alert history |
| A count of alerts you haven't looked at yet | To show the number on the toolbar icon |
| The ids of any background tabs open for a check (in temporary session storage, cleared when the browser closes) | To close them again if the extension restarts mid-check |

None of this is sent to us or anyone else. It is deleted when you delete an alert, clear the history, or remove the extension.

## What PriceNudge reads on web pages

- **Only the element you picked.** On a page that matches one of your alerts, PriceNudge reads the text of the single element you chose and turns it into a number. It does not collect, store or send the rest of the page.
- **While you pick.** When you start the picker, PriceNudge shows the text of the element under your pointer so you can see what it will read. Nothing is saved until you press Save.
- **Signed-in pages.** Because checks run inside your own browser, alerts work on pages you are signed in to (for example a brokerage or bank portal). Your passwords, cookies and sign-in details are never read or stored by PriceNudge.

## Network activity

PriceNudge itself makes **no network requests**: no servers, no analytics, no crash reporting, no remote code.

When an alert is scheduled and its page isn't open, PriceNudge opens that page in a background tab, reads the element, and closes the tab. The website receives an ordinary page visit from your browser, exactly as if you had opened it yourself (including your normal cookies for that site). PriceNudge does not add anything to that request and does not see or keep the website's response beyond the one value it reads.

## Backups

**Back up (export JSON)** creates a file on your device with your alerts and history. **Restore** reads a file you choose. These files never leave your device unless you move them yourself.

## Permissions and why they're needed

| Permission | Used for |
|---|---|
| Storage | Saving your alerts and history on your device |
| Alarms | Running checks on the schedule you set |
| Tabs | Finding an already-open page for an alert, and opening / closing a background tab to check a page that isn't open |
| Scripting | Reading the one picked element on a page, and enabling the picker on tabs that were open before installing |
| Notifications | Showing desktop alerts |
| Access to http and https sites | Alerts can be set on any website you choose; PriceNudge only reads the element you picked on pages that match your alerts |

## Sharing and selling

We do not collect your data, so there is nothing to sell, share, rent or transfer. PriceNudge's use of information follows the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq), including the Limited Use requirements.

## Children

PriceNudge is a general-purpose tool and does not knowingly collect information from anyone, including children under 13.

## Your choices

- Delete any alert from the dashboard, or clear the alert history from the ⋯ menu.
- Pause an alert to stop it being checked.
- Remove the extension to delete everything it stored.

## Not financial advice

Alerts depend on each web page's layout and are for information only. They are not a live market feed or financial advice.

## Changes to this policy

If this policy changes, the new version will be posted here with a new effective date. If a change ever affected how your data is handled, the extension would ask before applying it.

## Contact

Questions or concerns: please [open an issue](https://github.com/ragnar-lothbrok/pricenudge-privacy/issues) on this repository.
