# MiniFind Privacy Policy

_Last updated: 2026-12-26_

MiniFind is a browser extension that searches the text of the page you are viewing. It has no
server, no account, no analytics and no advertising.

## What MiniFind reads
- **Page text.** To find matches, MiniFind reads the text of the page you open it on. This happens
  entirely in your browser. Page text is never sent anywhere.
- **Your search.** The current query and options live in memory for the open tab. MiniFind does not
  keep a search history.

## What MiniFind stores
Stored with `chrome.storage` in your browser. If Chrome Sync is on, the synced items follow your
Google account through Chrome; MiniFind itself never receives them.
- Saved filters, personal regex patterns, highlight colors and other settings (synced).
- Which MiniFind panel is open in each tab (session only, cleared when the browser closes).

## Share links
**Share Filter** puts a search into a link's fragment (the part after `#`). It is created on your
device and copied to your clipboard. Anyone with the link, and scripts on the page it opens, can read
the query inside it. MiniFind does not upload it.

## Permissions
- `storage` for the settings above.
- `sidePanel` and `contextMenus` for the Sidepanel and the right-click entries.
- `offscreen` to run regex searches in a background worker.
- Access to all sites so the Find bar can run on any page you choose to search. You can turn
  MiniFind off on a site under Settings → Site-specific settings.

## Data sharing
MiniFind does not sell, share or transmit your data to anyone.

## Contact
Open an issue on the [project's GitHub repository](https://github.com/seve71labs/minifind-ext/issues).
