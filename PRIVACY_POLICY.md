# Metro New Tab privacy policy

Metro New Tab replaces the new tab page with your Chrome bookmarks. It runs in your browser. It has no analytics, advertising, tracking or developer-operated backend.

## Bookmarks and permissions

- **`bookmarks`** lets Metro read the Chrome bookmark tree for display and local search. When you press Save, Metro can create a bookmark, update a name or URL, or move a bookmark or folder in Chrome. Undoing a move restores the previous location in Chrome. Chrome may sync these changes according to your browser settings. Pinning, hiding and rearranging the Metro layout are local to the profile. Metro has no delete action.
- **`favicon`** lets Metro request icons by page URL from Chrome's built-in favicon service. Metro samples the icon in memory to choose a tile background and keep the icon visible. If Chrome has no icon, Metro shows an initial and uses the hostname to choose a color. Metro does not contact the site to retrieve the icon or save sampled colors in extension storage.
- **`tabGroups`** lets Metro name a group after the folder you choose to open as a tab group.
- **`search`** lets Chrome send a submitted web search to your default provider. Metro does not change your browser settings.
- **`storage`** lets Metro save preferences and layout as described below.

## Searches and navigation

Typing filters bookmarks locally. Metro doesn't save a query history or send keystrokes to a search engine. Choosing a local result opens that bookmark or folder. When you submit a recognized web address, Metro opens it directly. For other submissions, Metro uses the default search provider in Chrome through `chrome.search`. If you explicitly choose Google, Bing, DuckDuckGo, Brave or Ecosia in Metro instead, your submitted query goes to that provider. This choice applies only to Metro. Metro blocks detected passwords in URLs. Avoid entering secrets, as unrecognized addresses can become searches.

Opening a site or a group of sites contacts those destinations. Sites and search providers apply their own policies. Copying a link places its address on the system clipboard.

## Storage and updates

- `chrome.storage.sync` holds the theme, accent, density, language, search and bookmark-opening preferences. Chrome may sync these across devices for the same extension ID if enabled. Chrome handles bookmark sync separately, including edits you save.
- `chrome.storage.local` holds the start folder ID, pinned and hidden IDs, link view, section layout, display order, grid positions and individual tile size and color choices keyed by bookmark ID for this profile. IDs can differ across profiles. If a sync write fails, Metro can keep pending preferences locally and retry on a later save.
- The extension's `localStorage` holds only a theme hint (`metro-theme`) for the initial background. Chrome storage supplies the actual preferences.

On upgrade from Curate under the same extension ID, Metro imports legacy hidden and order lists into the local profile and keeps old collapsed folder IDs there. It removes layout fields from sync after saving locally. Unrecognized legacy preferences can remain in storage. Different extension IDs do not share these settings.

Use **Settings** to choose **All bookmarks**, restore hidden items or reset order and positions. To remove a shortcut, choose **Unpin from Start** in its menu. Hidden bookmarks remain accessible in Chrome.

## Data use and removal

Metro uses bookmark titles, URLs, folder names and your choices to show and manage bookmarks on the new tab page. The developer does not receive, sell or share those records, use them for advertising or train models on them. Metro uses data from Chrome APIs only to provide the features described above, in accordance with the Chrome Web Store User Data Policy, including its [Limited Use requirements](https://developer.chrome.com/docs/webstore/program-policies/limited-use).

Remove Metro from Chrome to clear its local extension storage. Your Chrome bookmarks and saved edits remain in Chrome. You can manage them in Chrome’s bookmark manager. Chrome handles any synced copies according to your sync settings.
