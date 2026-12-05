# Simple Chess

A complete, playable chess game in a **single HTML file** — no build step, no
frameworks, and no external dependencies. It's written in vanilla **HTML + CSS +
JavaScript** and uses Unicode glyphs for the pieces (♔♕♖♗♘♙ / ♚♛♜♝♞♟).

---

## What it does

- Renders a full 8×8 board with the standard starting position.
- Lets two players take turns on one screen (**hot-seat**), or lets you play
  against a built-in **computer opponent**.
- Enforces piece-movement rules and **validates every move** so you can never
  leave your own king in check.
- Detects **check**, **checkmate**, and **stalemate**.
- Promotes a pawn to a **queen** when it reaches the far rank.
- Tracks **captured pieces** and a scrolling **move history**.
- Highlights the selected piece, legal destination dots, capture targets, the
  last move, and a king that is in check.
- Responsive layout (board scales down on small screens) and a dark, modern UI
  driven entirely by CSS variables for easy re-theming.

---

## How to run

1. Open `index.html` in any modern browser (double-click it, or `open index.html`
   on macOS).
2. That's it — no server, no package manager, no internet connection required.

---

## How to play

1. **Select a piece** by clicking it. Its square turns green and legal
   destinations are marked:
   - A **dot** = an empty square you can move to.
   - A **red ring** = a square where you'd capture an enemy piece.
2. **Click a destination** to move. The previous move stays highlighted.
3. The **Status** panel tells you whose turn it is and whether someone is in
   check, checkmate, or stalemate.
4. The **Captured** and **Move history** panels update automatically.

### Game modes (the "Mode" dropdown)

| Option | Behavior |
| --- | --- |
| `Two players` | Hot-seat play — both players share the board. |
| `One player — you are White` | You play White; the computer plays Black. |
| `One player — you are Black` | You play Black; the computer plays White and opens. |

**New Game** / **Reset Game** both clear the board and start over. Changing the
mode also starts a fresh game.

---

## Project structure

Everything lives in the one file `index.html`, organized in three layers:

| Layer | Where | Purpose |
| --- | --- | --- |
| HTML | `<body>` | Page skeleton: board container, sidebar panels, buttons, dropdown. |
| CSS | `<style>` | All styling, driven by CSS custom properties (variables). |
| JavaScript | `<script>` | All game logic and DOM rendering. |

The JavaScript is split into numbered, commented sections (described in the
walkthrough below). A small `plan-act-notes .rtf` and a few `_test*.html` /
`_t.html` files are scratch artifacts from development and are **not** part of
the game.

---

## Core concepts (read this first)

### The board data model

The board is an **8×8 array of arrays**:

```js
board[row][col] = { type: 'queen', color: 'white' }; // an occupied square
board[row][col] = null;                              // an empty square
```

Grid coordinates vs. chess notation:

- `row` 0 is the **top** rank (rank 8, Black's back rank); `row` 7 is the
  **bottom** (rank 1, White's back rank). White's pieces start on rows 6–7.
- `col` 0 is file **a**; `col` 7 is file **h**.

`squareName(row, col)` turns grid coordinates into names like `e4`.

### Pieces

- **Types:** `pawn`, `knight`, `bishop`, `rook`, `queen`, `king`.
- **Colors:** `white` or `black`.

The `PIECES` lookup maps a type + color to its Unicode glyph and friendly name.

### Rendering model

The app follows a **"state is the single source of truth; re-render on change"**
pattern. After every change, `render()` wipes and **rebuilds the entire board and
sidebar** from the current state. There is no incremental DOM patching — the DOM
always reflects the state, which keeps the code simple and avoids desync bugs.

### Immutability for "what-if" analysis

Several operations need to test a move without changing the live game
(legal-move validation, check detection during AI search). They do this by
working on a **deep copy** made with `cloneBoard()` and then mutating the copy.
The real `board` is never modified during analysis.

---

## Code walkthrough

The `<script>` is split into these sections:

1. Reference data → 2. Helpers → 3. Board setup → 4. Piece movement → 5. Check
detection → 6. Legal moves → 7. Game state → 8. Making moves → 9. Selecting
pieces → 10. Rendering → AI opponent → 11. Reset & event listeners

### 1. Reference data

- `PIECES` — maps each piece type to its white/black glyph and name.
- `KNIGHT_OFFSETS`, `KING_OFFSETS` — fixed `[Δrow, Δcol]` jumps for leaping pieces.
- `ROOK_DIRECTIONS`, `BISHOP_DIRECTIONS`, `QUEEN_DIRECTIONS` — the straight lines
  sliding pieces travel along (queen = rook + bishop directions).

### 2. Small helpers

| Function | What it does |
| --- | --- |
| `inBounds(row, col)` | True if the square is on the board. |
| `opposite(color)` | Flips `'white'` ↔ `'black'`. |
| `squareName(row, col)` | Converts grid coords to `e4`-style names. |
| `capitalize(word)` | Title-cases a word for status messages. |

### 3. Board setup

- `createInitialBoard()` — returns a fresh board with pieces in the standard
  starting position.
- `cloneBoard()` — returns a **deep copy** (so nested piece objects are copied,
  not shared by reference).

### 4. Piece movement (pseudo-legal moves)

These functions return every square a piece **could** attack/move to, *ignoring*
whether the move would expose your own king. Check-safety is applied later.

- `slidingMoves(board, r, c, directions)` — used by rook, bishop, queen. Steps
  outward in each direction until it hits a piece (an enemy stops it and is
  capturable; a friend stops it and is not).
- `pawnMoves(board, r, c)` — moves one square forward (two from the start row)
  and captures one square diagonally.
- `stepMoves(board, r, c, offsets)` — used by knight and king; jumps to a fixed
  list of offsets, staying in bounds and never landing on its own color.
- `pieceMoves(board, r, c)` — dispatches to the correct function by piece type.

### 5. Check detection

- `isSquareAttacked(board, tr, tc, attackingColor)` — scans every piece of
  `attackingColor` and asks whether it attacks the target square. Pawns are
  handled specially because they attack diagonally, not straight ahead.
- `findKing(board, color)` — locates a king (returns `{ row, col }` or `null`).
- `isInCheck(board, color)` — true if that side's king is attacked by the enemy.

### 6. Legal moves (validated)

- `legalMovesFor(board, r, c)` — takes the pseudo-legal moves and **filters out**
  any that would leave your own king in check. For each candidate it clones the
  board, applies the move, and tests `isInCheck`. This single filter is what
  makes the game play by real chess rules.
- `hasAnyLegalMove(board, color)` — true if a side can make at least one legal
  move (used to detect mate/stalemate).

### 7. Game state

Top-level mutable state:

| Variable | Meaning |
| --- | --- |
| `board` | The 8×8 grid (source of truth). |
| `currentTurn` | `'white'` or `'black'`. |
| `selected` | `{ row, col }` of the clicked piece, or `null`. |
| `legalMoves` | Destinations for the currently selected piece. |
| `moveHistory` | Array of human-readable move strings. |
| `captured` | `{ white: [], black: [] }` — pieces each side has taken. |
| `lastMove` | `{ from, to }` used to highlight the previous move. |
| `gameOver` | Stops further input after mate/stalemate. |
| `aiEnabled` / `aiColor` / `aiToken` | AI settings + a reset counter. |

### 8. Making moves — `makeMove(fromRow, fromCol, toRow, toCol)`

1. Moves the piece in `board`, clears the source square.
2. **Promotes** a pawn that reaches the back rank into a queen.
3. Records any captured piece into `captured`.
4. Appends a readable entry to `moveHistory` (glyph + `e2 → e4`, with `✕` for a
   capture and `= ♛` for a promotion).
5. Sets `lastMove`, clears the selection, flips `currentTurn`, and re-renders.
6. Calls `maybePlayAi()` so the computer responds if it's now its turn.

### 9. Selecting pieces — `handleSquareClick(row, col)`

This is the **click state machine** entry point (guarded by `gameOver`):

- No selection yet → selecting your own piece shows its legal moves.
- With a selection:
  - Clicking a legal destination → `makeMove`.
  - Clicking another of your own pieces → re-select it.
  - Clicking anything else → deselect.

The board-level click listener (section 11) maps a click to `(row, col)` using
each square's `data-row` / `data-col` attributes, then calls this function.

### 10. Rendering

- `render()` — calls all four sub-renderers.
- `renderBoard()` — rebuilds the 64 squares, assigning classes for the selected
  piece, legal-move dots, capture rings, last move, and an in-check king.
- `renderStatus()` — decides and sets the status text: whose turn, "check!",
  "Checkmate! X wins", or "Stalemate — it is a draw". It also flips `gameOver`.
- `renderCaptured()` — lists the pieces each side has captured (with glyphs).
- `renderHistory()` — prints the move list and scrolls to the bottom.

### AI opponent (basic minimax)

The computer plays via a small search:

- `PIECE_VALUES` — material weights (pawn 1, knight/bishop 3, rook 5, queen 9,
  king 0).
- `allLegalMovesFor(board, color)` — collects every legal move for a side as
  `{ from, to }`.
- `applyMoveOnClone(board, from, to)` — returns a copied board with a move
  applied (handling promotion), so search never mutates the real board.
- `evaluateBoardAI(board)` — scores the board as **material balance from the
  AI's point of view** (positive = good for the AI).
- `minimax(board, depth, color, alpha, beta)` — standard minimax with
  **alpha-beta pruning**. At `depth === 0` it returns the material score; when a
  side has no legal moves it returns a large checkmate value (or `0` for
  stalemate).
- `chooseAiMove()` — tries every legal move, runs `minimax` to `AI_DEPTH - 1`,
  and picks the best, adding a tiny random jitter so it doesn't always play the
  same opening.
- `maybePlayAi()` — if it's the AI's turn and the game isn't over, waits ~400ms
  (showing "Computer is thinking…") then makes the chosen move.

`AI_DEPTH` is set to `2` (a 2-ply lookahead). That's strong enough to grab
hanging pieces and avoid simple blunders, but intentionally light so it stays
snappy. Raise `AI_DEPTH` for a stronger (slower) opponent.

### 11. Reset & event listeners

- `newGame()` — resets all game state (and bumps `aiToken` to cancel any queued
  AI move), re-renders, then calls `maybePlayAi()` in case the computer plays
  White and should open.
- Event listeners:
  - `#board` click → resolves `(row, col)` and calls `handleSquareClick`.
  - `#newGameBtn` / `#resetGameBtn` → `newGame()`.
  - `#modeSelect` change → sets `aiEnabled`/`aiColor` and restarts the game.

---

## Theming

All major colors are CSS variables defined in `:root`, so the theme can be
changed in one place:

| Variable | Default | Used for |
| --- | --- | --- |
| `--light-sq` | `#f0d9b5` | Light board squares |
| `--dark-sq` | `#b58863` | Dark board squares |
| `--selected` | `#86c04d` | Selected square |
| `--check` | `#e74c3c` | A king in check |
| `--panel` / `--panel-line` | `#2a2f3a` / `#3a4050` | Sidebar panels |
| `--text` / `--muted` | `#e5e7eb` / `#9aa2af` | Text colors |
| `--sq` | `64px` | Square size (shrinks on mobile) |

The page background is a dark navy (`body { background: #1b1f28 }`).

---

## Known simplifications

This project is intentionally compact, so a few advanced rules aren't
implemented:

- **No castling** and **no en passant**.
- **Pawn promotion is always to a queen** (no choice dialog).
- **No draw detection** for threefold repetition or the 50-move rule (only
  stalemate counts as a draw).
- The **AI is 2-ply** — basic tactics only, no positional understanding or
  opening book.

---

## Extending the game

Likely next steps and where they'd live:

- **Castling / en passant** — add logic in `legalMovesFor` / `makeMove`, and
  track flags (king/rook has moved, last move was a double pawn push) in game
  state.
- **Undo move** — keep a stack of previous states (board + turn + captured) and
  pop in a new handler.
- **Choice of promotion piece** — replace the automatic queen in `makeMove` with
  a small prompt.
- **Save/resume** — serialize `board`, `currentTurn`, `captured`, `moveHistory`
  to `localStorage` and restore on load.
- **Stronger AI** — raise `AI_DEPTH`, add move ordering, or an opening book; add
  simple eval terms (piece-square tables) in `evaluateBoardAI`.