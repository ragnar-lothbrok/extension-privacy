# Tuckaway privacy policy

_Last updated: 29 November 2026_

Tuckaway is a tab saver that works entirely inside your browser.

## What Tuckaway stores

- The tabs you save: their address, title, whether they were pinned, and when they were saved, grouped the way you arrange them (group names, stars, locks).
- For tabs that were in a Chrome tab group, the group's name and colour, so the group can be rebuilt when you restore them.
- Group notes and reopen times you set.
- Session snapshots: the addresses and titles of the tabs in your open windows, taken every 30 minutes and when Chrome starts, so you can recover after a crash. You can turn this off and delete snapshots at any time.
- Your settings (auto-sleep rules, never-sleep and never-save sites, saving options, theme).
- Two counters for the popup: how many tabs you have saved and how many were put to sleep.

All of this is kept in `chrome.storage.local` inside your browser profile. Nothing leaves your device unless you export it yourself.

## What Tuckaway does not do

- No account, sign-in or sync service.
- No network requests of any kind. Tuckaway has no servers and contacts no one. Site icons come from Chrome's local icon cache.
- No analytics, telemetry, crash reporting, advertising or tracking.
- No reading of page content. Tuckaway sees the address and title of your tabs so it can save, restore and put them to sleep.
- Incognito tabs are never saved, snapshotted or written to disk, even if you allow Tuckaway in incognito. Saving in an incognito window leaves its tabs open and tells you why.
- The only system information read is free memory, and only if you turn on "only sleep when free memory is low". It is used on the spot and not stored.
- No remote code: everything Tuckaway runs ships inside the extension.

## Permissions

- `tabs`, `tabGroups`: read the address and title of your tabs and the name and colour of their tab groups, so they can be saved, closed, reopened and regrouped.
- `storage`, `unlimitedStorage`: keep the data above in your browser.
- `contextMenus`, `alarms`: right-click menu items, idle-tab checks, snapshots and scheduled reopening.
- `favicon`: site icons from Chrome's local icon cache.
- `system.memory`: free memory, only for the optional low-memory rule.
- `scripting` and optional access to all sites: only for the unsaved-form guard below.

## The optional unsaved-form guard

If you turn on "Don't sleep tabs with unsaved form text", Chrome asks you to allow Tuckaway on all sites. Tuckaway then runs a small script on pages that only notices *that* you typed in a form field, so auto-sleep can skip that tab. It never reads, stores or sends what you typed. Turning the option off removes the script and gives the permission back.

## Exports

JSON and text exports are files saved by your browser to your computer. What you do with them is up to you.

## Removing your data

Delete groups in the saved list, or remove the extension: Chrome deletes all of its stored data with it.
