# Hueprobe privacy policy

Last updated: 29 November 2026

Hueprobe does not collect, send or sell any data. It has no account, no server, no analytics and makes no network requests.

## What is stored, and where

Only in your browser's extension storage (`chrome.storage.local`), on your computer:

- **Colour history**: the last 50 colours you picked, each with the time and the address of the page you picked it on.
- **Palettes**: the palettes you create, with their names and colours.
- **Saved fonts**: fonts you save, with the address of the page you saved them on.
- **Settings**: copy format, picker options and similar preferences.

You can export or delete everything from Settings. Removing the extension deletes everything.

## Page access

Hueprobe has no permanent access to any website. It uses Chrome's `activeTab` permission: it can read the current tab only after you click its toolbar button or press one of its shortcuts, and only that tab.

When you use it on a page:

- **Colour picker** takes a screenshot of the visible part of the tab so the loupe can show the pixels under the pointer. The screenshot stays in memory in that tab and is thrown away when the picker closes. It is never saved or sent anywhere.
- **Page, Fonts and Assets tabs** read the computed styles (colours, fonts, gradients) of the page's elements, including frames from the same site, and the addresses of its images and icons, and show them in the popup. Nothing is stored unless you save a palette or a font, and the popup never downloads the page's images.
- **Font finder** reads the styles of the text you hover or focus.

Text you copy (colour values, CSS) goes to your clipboard only when you pick a colour or press a copy button.

## Permissions

| Permission | Why |
|---|---|
| `activeTab` | Read the current tab after you click the toolbar button or press a shortcut. |
| `scripting` | Run the picker, font finder and page scan in that tab. |
| `storage` | Keep your colour history, palettes and settings in your browser. |

## Contact

Questions about this policy: open an issue on the extension's support page in the Chrome Web Store.
