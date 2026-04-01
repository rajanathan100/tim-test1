# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Git workflow

After completing any meaningful unit of work — a feature, a fix, a refactor — commit and push immediately. Never leave unsaved progress locally.

Commit message format:
- `feat: short description` — new functionality
- `fix: short description` — bug fix
- `style: short description` — CSS/visual changes only
- `refactor: short description` — code restructure, no behaviour change
- `docs: short description` — documentation only

```bash
git add <file>
git commit -m "feat: describe what was done"
git push
```

## Running the project

Open `TicTocToe.html` directly in a browser — no build step, no server, no dependencies.

## Architecture

Single self-contained HTML file with three sections:

- **CSS** (lines 7–140): Dark-themed UI with a `#1a1a2e` background. Layout uses flexbox for the page and CSS Grid for the 3×3 board.
- **HTML** (lines 142–176): Static markup — mode buttons (`vs Human` / `vs Computer`), difficulty buttons (Easy/Medium/Hard), scoreboard, status line, 9 `.cell` divs (indexed 0–8 via `data-i`), and a Restart button.
- **JavaScript** (lines 178–327): Vanilla JS, no frameworks.

### Key JS state

| Variable | Purpose |
|---|---|
| `board` | `string[9]` — `''`, `'X'`, or `'O'` per cell |
| `current` | Whose turn it is (`'X'` or `'O'`) |
| `gameOver` | Boolean gate to block input after a result |
| `mode` | `'human'` or `'cpu'` |
| `difficulty` | `'easy'`, `'medium'`, or `'hard'` |
| `score` | `{ X, O, D }` — persists across rounds until mode changes |

### AI logic

- **Hard**: full minimax (`minimax` → `bestMove`) — plays optimally, unbeatable.
- **Medium**: 50/50 split between `bestMove` and `randomMove`.
- **Easy**: pure `randomMove`.
- CPU always plays as `'O'`; human is always `'X'`.

### Game flow

`init()` resets board/state → player clicks call `applyMove(i)` → `checkResult()` checks all 8 winning lines in `WINS` → if no result, turn switches; if CPU's turn, a 300 ms `setTimeout` fires `applyMove(cpuMove())`.
