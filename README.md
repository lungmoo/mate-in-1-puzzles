# Mate in 1 — Chess Puzzle Trainer (Chapter 1)

A lightweight, standalone **Mate in 1** chess puzzle web app for mobile and desktop browsers. Built for zero-backend hosting on **GitHub Pages**, it includes 35 curated Chapter 1 puzzles, Web Audio API sound effects, confetti celebration animations, and automatic `localStorage` save progress.

## How to Play

1. **Goal:** You play as **White**. Find the **single legal move** that delivers **checkmate** to the Black King in 1 move.
2. **Select a Piece:** Tap or click on a **White piece** on the board. Legal destination squares will appear with a dot (empty square) or a red ring (capture).
3. **Make Your Move:** Tap or click a highlighted target square to move the piece.
   - **Pawn Promotion:** If a White pawn reaches the 8th rank, choose a promotion piece (`Q`, `R`, `B`, or `N`) from the pop-up selector.
4. **Win or Retry:**
   - **Checkmate:** The checkmated Black King square lights up in gold, confetti bursts on screen, a fanfare plays, and the stage is marked as solved (`✓`).
   - **Not Checkmate:** If your move is legal but does not checkmate Black (or causes stalemate), the board shakes briefly and resets so you can try again right away.
5. **Advance:** Click **Next Stage ->** (or press `Enter` / `Space` after solving) to move to the next puzzle, or pick any puzzle directly from the **01–35** stage grid.

## Chapter 1 Puzzle Progression (Stages 01–35)

- **Stages 01–10 (Back Rank & Ladder Mates):** Trapping the Black King along the 8th rank and coordinating rooks or queens.
- **Stages 11–22 (Queen & Piece Support):** Using bishops, knights, pawns, and your king to back up decisive queen mates.
- **Stages 23–30 (Special Mates & Tactics):** Classic checkmate patterns including Arabian mate, Smothered mate, Anastasia's mate, and double check.
- **Stages 31–35 (Promotions, Pins & Finale):** Pawn promotions (including knight underpromotion), pins, and the Chapter 1 finale.

## Controls, Shortcuts & Settings

| Action / Control | How to Use |
| :--- | :--- |
| **Move Piece** | Click or tap a White piece, then click or tap a legal destination square |
| **Hint** | Click **Hint** to display a tactical clue for the current board |
| **Reset Board** | Click **Reset** or press `R` on your keyboard |
| **Next Puzzle** | Click **Next Stage ->** or press `Enter` / `Space` after solving |
| **Sound Toggle** | Click **ON / OFF** in the top-right header to mute or unmute synthesized audio |
| **Reset Progress** | Click **Reset Progress** above the stage grid to clear saved completion marks |

## Deploy on GitHub Pages

1. Create a new repository on GitHub (for example, `mate-in-1-chess-trainer`).
2. Upload `index.html` and `README.md` to the repository root.
3. Open **Settings > Pages** in your repository.
4. Under **Build and deployment**, choose branch **`main`** and folder **`/ (root)`**, then save.
5. Visit `https://<your-username>.github.io/<your-repo-name>/` on desktop or mobile to play.

## Tech Stack

- **HTML5, CSS3, and Vanilla JavaScript** (single-file `index.html`)
- **[chess.js](https://github.com/jhlywa/chess.js)** via CDN for move legality and checkmate detection
- **Web Audio API & HTML5 Canvas** for sound synthesis and confetti effects
- 
