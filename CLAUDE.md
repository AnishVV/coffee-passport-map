# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single-page "DFW Coffee Passport" map: a list of Dallas–Fort Worth coffee shops on the left and a Leaflet map on the right. Clicking a shop highlights all of its locations on the map. Shops the owner has been to are marked as visited but stay visible.

The whole app is `index.html`, with inline CSS and JS. There's no build step, package manager, linter or test suite. Leaflet 1.9.4 loads from unpkg.com, and map tiles load from tile.openstreetmap.org.

## Running it

Open `index.html` directly in a browser. No server is needed.

To check a change in a headless browser, load `file://.../index.html` with Playwright. If unpkg.com is unreachable (as in sandboxed cloud sessions), run `npm i leaflet@1.9.4` in a scratch directory. Then use `page.route('https://unpkg.com/leaflet@1.9.4/dist/**', ...)` to serve the files from `node_modules/leaflet/dist`. Tiles can be stubbed with an empty response; the map will be grey, but the list and markers still render.

## Data model

All shop data is the `groups` array at the top of the `<script>`. Each entry is one shop or brand:

```js
{name:'White Rock Coffee', visited:true, locs:[[address, lat, lon], ...]}
```

- `visited:true` marks a shop as visited. Most edits will be adding this flag. The owner refers to shops loosely (e.g. "White Rino" means `White Rhino Coffee`), so match the request to the existing entry rather than adding a new one.
- Array order is display order (currently alphabetical). The numbered badge on a card is its index + 1, so inserting a shop renumbers the ones after it.
- Coordinates were entered by hand and are approximate. Nothing geocodes them at runtime.
- `passport` (used only on Café OLIVIA) is a note about which location counts for the passport. Nothing renders it.

## How rendering fits together

- `load()` builds everything in one pass. For each group it creates a `.shop` card (with `data-gi` = group index) and one `L.circleMarker` per location via `makeMarker()`. It stores the markers in `markersByGroup[gi]` and in the flat `allMarkers`, and fills in the header count (`X of Y shops visited • N locations`).
- `activate(gi)` calls `reset()`, which dims every marker and clears `.active` from all cards. It then enlarges that group's markers, marks its card `.active`, fits the map to those markers and opens the first one's popup.
- Visited styling happens in two places that must stay in sync:
  - **List:** the card gets the `done` class, a ✓ in place of the number, and a `.stamp` "Visited" label. The CSS is under `.shop.done`.
  - **Map:** the marker `color` is set once at creation (`VISITED_COLOR` green, otherwise `TODO_COLOR` blue). The popup shows "✓ Visited", and a Leaflet legend control in the bottom-left explains the colors.
- `setStyle` calls in `reset()`, `activate()` and `load()` only change radius, weight and opacity. They never pass `color`, which is how the visited and not-visited colors survive highlighting. Keep it that way, or re-apply the color.

## Conventions

- The JS and CSS are written as dense one-liners. Match that style when editing rather than reformatting the file.
- Theme colors are CSS variables on `:root`. The visited green `#2e7d4f` is hard-coded in both the CSS and `VISITED_COLOR`.
- The layout switches to a stacked map-over-list view below 800px (`@media(max-width:800px)`).
