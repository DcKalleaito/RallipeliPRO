# Rallipeli Beta 1 — flat GitHub Pages build

Upload every file in this ZIP directly to the root of the GitHub repository. Do not create subfolders.

Files required:
- index.html
- style.css
- game.js
- multiplayer.js
- manifest.json
- favicon.svg
- favicon.png
- favicon-180.png
- rallipeli-logo.svg
- rallipeli-social-card.png

Multiplayer uses one shared Supabase Realtime lobby named `main`. No SQL setup is required for the current multiplayer build.

Fixes in this build:
- Multiplayer starts on the concrete stunt map.
- Multiplayer uses one lobby, not random room links.
- Share link uses the current site URL and no duplicate room link.
- Remote car model/color sync improved.
- Nearby remote cars have distance-based engine audio.
- Nearby remote crashes have impact audio.
- Main menu music restarts when returning to the menu.
- Game engine sounds are muted when returning to the menu.
- Button/UI click sounds added.
- Concrete ramp edge collision improved.
