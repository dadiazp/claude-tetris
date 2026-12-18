# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Vanilla JS Tetris (HTML5 Canvas). No `package.json`, no build, no tests, no linter. UI text and README are in Spanish.

## Running

Open `index.html` directly, or serve statically (e.g. `python -m http.server 8000`, `npx serve .`) and visit `http://localhost:8000`.

## Architecture

Three files: `index.html` (DOM + two canvases), `style.css` (dark/retro theme), `game.js` (all logic, ~300 lines, loaded as a classic script with `'use strict'`).

`game.js` details that span multiple functions:

- **Global mutable state** (`board`, `current`, `next`, `score`, `lines`, `level`, `paused`, `gameOver`, `dropInterval`, `animId`, …) is declared on one line and reset in `init()`. Restart re-calls `init()`.
- **Board** is a `ROWS×COLS` matrix; `0` = empty, `1–7` = piece type, which indexes both `COLORS` and `PIECES` (index 0 is `null` in both — keep them aligned when adding pieces).
- **Piece lifecycle**: `spawn()` promotes `next` → `current`; if the new piece collides immediately it calls `endGame()`. `lockPiece()` = `merge()` → `clearLines()` → `spawn()`. Both gravity (`loop`) and `softDrop`/`hardDrop` funnel into `lockPiece()`.
- **Game loop**: `requestAnimationFrame` `loop` accumulates `dropAccum` against `dropInterval`. Pause/game over use `cancelAnimationFrame(animId)`; resuming resets `lastTime` and re-enters `loop` manually. `init()` also cancels the previous frame to avoid duplicate loops.
- **Rotation**: `rotateCW` + `tryRotate` with simple horizontal kicks `[0,-1,1,-2,2]` (not SRS).
- **Scoring/level**: `LINE_SCORES[cleared] * level`; level = `floor(lines/10)+1`; `dropInterval = max(100, 1000 - (level-1)*90)`. Soft drop +1/row, hard drop +2/row.
- Keyboard handling is a single `keydown` listener using `e.code`; it ends with `updateHUD()` for every key.

## Coupling to keep in sync

Canvas pixel size is hard-coded in `index.html` (`#board` 300×600, `#next-canvas` 120×120) and must equal `COLS*BLOCK` × `ROWS*BLOCK` from `game.js`. The next-piece preview assumes a 4×4 cell area at 30px (`drawNext`). Overlay (`#overlay`, toggled via the `hidden` class) is shared by PAUSA and GAME OVER.
