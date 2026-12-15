# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Browser Tetris in vanilla JS, HTML5 Canvas and CSS. Keep it that way: no npm packages, frameworks, bundlers, CDNs or build step.

Run it with `open index.html`, or `python3 -m http.server 8000`. There are no tests or linter, so verify changes by playing in the browser.

## Language

- UI text, README and CSS comments: Spanish.
- JS identifiers and code comments: English.
- The existing English headings (SCORE, LINES, LEVEL, NEXT, CONTROLS, GAME OVER) are fine as they are.

## Known bugs: intentional exercises

Do not fix these unless asked, including as a side effect of other work:

- Resuming from pause leaves the "PAUSA" overlay visible (`togglePause`).
- After a game over caused by gravity, the game loop keeps running (`endGame` / `loop`).

## Values that must stay in sync

- `COLS`, `ROWS` and `BLOCK` in `game.js` must match the `#board` canvas `width`/`height` in `index.html`.
- A piece type (1-7) is its index in both `PIECES` and `COLORS`, and also the cell value in shapes and `board`. `randomPiece` hardcodes the count `7`.
- Controls are listed in three places: the `keydown` handler, the panel in `index.html` and the table in `README.md`.
