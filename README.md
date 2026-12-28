# CYBER//BREACH — Neon Protocol

A self-contained, static browser game designed for GitHub Pages.

## Run locally
Open `index.html` in a modern browser. No build step or package manager is required.

## Deploy to GitHub Pages
1. Create a GitHub repository (for example, `cyber-breach`).
2. Upload `index.html`, `styles.css`, and `game.js` to the repository root.
3. In **Settings → Pages**, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish. The public URL will be shown on the Pages settings screen.

## Files and assets
- `index.html` — game screens, HUD, mission map, dialog, network SVG.
- `styles.css` — responsive cyberpunk styling, animations and layout.
- `game.js` — five missions, answer validation, energy, score, countdowns, hints, synthesized sound effects, endings and restart.
- No external image assets are required. The network diagram is inline SVG and the city skyline is CSS-generated.
- Google Fonts are loaded remotely for Orbitron and Rajdhani. If offline, the page falls back to monospace/system fonts.

## Controls
Use mouse, touch or keyboard focus to choose challenge answers. Sound can be toggled from the command-center header. Restart resets the campaign.
