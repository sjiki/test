# 3D Card Matching Game

A browser-based 3D card memory/matching game built with [Three.js](https://threejs.org/).

## How to Play

1. Open `index.html` in any modern browser (no build step required).
2. Click a card to flip it over in 3D.
3. Flip a second card — if the two cards match, they stay face-up and glow green.
4. If they don't match, both cards flip back over.
5. Match all 8 pairs to win!

## Features

- **3D card flip animations** powered by Three.js
- **16 cards** arranged in a 4 × 4 grid (8 unique pairs)
- **Hover effect** — cards lift slightly when you hover over them
- **Matched card glow** — a pulsing green emissive highlight on matched pairs
- **Stats HUD** — move counter, pairs found, and elapsed timer
- **Win screen** with your final score and a Play Again button
- **Fully self-contained** — no build tools, just one HTML file

## Tech Stack

- HTML5 Canvas (card texture generation)
- Three.js r160 (3D rendering, loaded via CDN)
- Vanilla JavaScript (game logic)