# Pictrove privacy policy

Last updated: 29 November 2026 (version 1.3.0)

Pictrove – Image Downloader does not collect, store, sell or share any personal data.

**What it reads.** When you open Pictrove (toolbar button, keyboard shortcut, side panel or right-click menu) it looks at the current tab to list the images on that page: their addresses, sizes and alt text, plus copies of pictures the page drew itself (canvas drawings and images the page made in memory). Frames from other sites inside the page are read only if you have allowed Pictrove on those sites. If you choose "All tabs", it does the same for the tabs in that window. This list stays in Pictrove's window and is gone when you close it.

**What it sends.** Nothing. Pictrove has no server and no analytics. The only network requests are for the images on the pages you are viewing: to show previews, to compare them for duplicates, to convert them, and to save the files you choose. Those requests go straight to the sites that host the images, as they do when you view the page. On some large sites (for example Wikipedia, Pinterest, Reddit, X, Amazon, Etsy, eBay, Flickr, Shopify stores and WordPress blogs) the page shows a small copy of a picture and keeps the original at a predictable address on the same image server. Pictrove works out that address on your device, from a built-in list of rules, and loads the original from that same server instead of the small copy. If it can't be loaded, the copy shown on the page is used. You can turn this off in the settings ("Full-size images"). Some links on a page end like a picture's file name (for example ".jpg") but lead to a web page about the picture. To leave those out, Pictrove asks the page's own site for the headers of each such link (a HEAD request: the file itself isn't downloaded) and checks whether it is a picture. Links to other sites aren't checked this way. "Search web" opens a normal search tab with that image's address, only when you click it.

**What it stores.** Only your settings (filters, sort, save format, name patterns, theme), in Chrome's extension storage on your device. You can export, import or reset them on the settings page. While a full-size original is downloading, the address to use instead if it fails is kept in Chrome's session storage (in memory) and removed when that download ends.

**Permissions.** `activeTab` and `scripting` read the current page only when you ask. `downloads` saves files. `contextMenus` adds the right-click item. `storage` keeps your settings. `sidePanel` shows Pictrove in Chrome's side panel. Access to other sites is optional: Chrome asks you first, only when you save a ZIP, convert or compare images hosted on another site, or use "All tabs", and it is used only to read those images.

**Videos.** Pictrove does not download video.

Questions: use the support tab on the Chrome Web Store listing.
