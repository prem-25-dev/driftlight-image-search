# Driftlight — Image Search

Driftlight is a plain HTML, CSS and JavaScript image-search app: type a topic, hit Search, and browse a grid of image cards that re-flows to fit any screen. It is built in three parts, and this Part 1 delivers the scaffolded repo and a styled search UI with an empty results grid. Search fetching arrives in Part 2.

**Design decision 1 — Quick-pick chips:** I added a row of five topic chips under the search box so people can start a search in one click when they do not know what to type.

**Design decision 2 — Sunset light theme with a navy dark mode:** The palette is warm amber and cream in light mode and deep navy with amber in dark mode, switched automatically by `prefers-color-scheme`. I avoided purple so the app reads as its own product, and the warm accent keeps the image cards as the focus.

Files: `index.html` (structure), `styles.css` (theme, sticky header, responsive grid), `script.js` (empty until Part 2).
