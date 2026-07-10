# Roblox Time Studio — Website

Files created in this folder:

- `index.html` — main page (black background, white text).
- `styles.css` — styling for layout and text.
- `script.js` — full line-graph script (fetches group info and stores history in `localStorage`).
- `icon.svg` — simple black/white website icon.

This version also records "views" (when available from the Roblox group endpoint) alongside members and shows both as separate datasets in the chart.

How to use:

1. Open `index.html` in your browser (double-click or serve via a local HTTP server).
2. The page will fetch Roblox group info for ID `646395830`. The member count is stored in your browser to build a line graph over time.

Controls:
- Use the checkboxes to toggle Members/Views datasets.
- Click `Record Now` to fetch and store the current members+views immediately.

Notes:
- If the Roblox API is blocked by CORS in your browser or network, the script will fall back to a simulated initial value and continue building a local history.
- To reset stored history, open DevTools → Application → Local Storage and remove the key starting with `rts_group_`.
