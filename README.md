# Mate in 1 — Chess Puzzle Trainer (Chapter 1)

A lightweight, standalone **Mate in 1** chess puzzle web app built for mobile and desktop browsers. Designed for zero-backend hosting on **GitHub Pages**, it features 35 curated Chapter 1 puzzles, synthesized Web Audio API sound effects, confetti celebration animations, and automatic local progress saving.

## Features

- **35 Chapter 1 Mate-in-1 Puzzles:** Progresses from foundational back-rank and ladder mates to piece-supported queen mates, tactical patterns (such as Arabian, Smothered, and Anastasia's mates), pawn promotions, and a chapter finale.
- **Responsive Mobile & Desktop UI:** Adapts cleanly to wide desktop screens and touch-friendly mobile viewports with tap-to-select, legal move indicators, and a pawn promotion picker.
- **Zero-Asset Web Audio API Sound Engine:** Synthesizes piece selection ticks, move/capture sounds, checkmate fanfares, and error cues directly in the browser with no external audio files required.
- **Checkmate & Confetti Feedback:** Highlights the checkmated king square, triggers a canvas confetti burst on solve, and shakes/resets the board smoothly on non-mating moves.
- **Local Progress & Sound Persistence:** Saves solved puzzle IDs and sound toggle state in `localStorage` without requiring a server or user account.

## Quick Start & GitHub Pages Deployment

1. Create a new repository on GitHub (for example, `mate-in-1-chess-trainer`).
2. Add `index.html` and `README.md` to the root of the repository.
3. In your repository on GitHub, go to **Settings > Pages**.
4. Under **Build and deployment**, select the **`main`** branch and **`/ (root)`** folder, then click **Save**.
5. Open the generated `https://<your-username>.github.io/<your-repo-name>/` URL on desktop or mobile to play.

## Controls & Shortcuts

- **Click / Tap:** Select a White piece and tap a highlighted destination square to move.
- **Hint:** Displays a tactical clue for the current puzzle.
- **Reset (`R`):** Resets the current board position.
- **Next Stage (`Enter` or `Space` after solve):** Advances to the next puzzle.

## Tech Stack

- **HTML5, CSS3, and Vanilla JavaScript** (single-file `index.html` architecture)
- **[chess.js](https://github.com/jhlywa/chess.js)** (loaded via CDN for legal move and checkmate validation)
- **Web Audio API & HTML5 Canvas** for sound synthesis and confetti effects
