# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the game

Open `index.html` directly in a browser — no build step or server required.

```bash
open index.html
```

## Git workflow

All changes must be committed and pushed to GitHub (carloscabrera77/tictactoe) after every meaningful change.

```bash
git add index.html
git commit -m "descriptive message"
git push
```

## Architecture

The entire app lives in a single `index.html` file with three co-located sections:

- **CSS** (`<style>`) — dark theme using CSS variables-like color constants (`#1a1a2e` bg, `#e94560` X/red, `#0f9b8e` O/teal). Layout is flexbox (body) + CSS Grid (board).
- **HTML** — 9 `.cell` divs with `data-i` attributes (0–8) as the board. Score display and a restart button sit outside the board.
- **JavaScript** (`<script>`) — vanilla JS, no frameworks. Key state: `board` (9-element array), `current` ('X'|'O'), `over` (boolean), `scores` object. `WINS` is a hardcoded array of the 8 winning index triplets. `init()` resets board state and DOM. `checkWin()` iterates `WINS`. Click handlers are attached once on page load; `init()` resets class names rather than re-attaching handlers.

Cell state is tracked both in the `board` array and via CSS classes (`.x`, `.o`, `.taken`, `.win`) applied to DOM elements.
