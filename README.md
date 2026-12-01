# Tiny Checkers — 4 KB engine

A checkers engine (8x8 English draughts) in 3,618 bytes of Python, stdlib only.

`main.py` is an lzma+base85 packed form of the readable source (the pack is
mechanical compression of my own authored code). It unpacks and runs in-process.

## Engine

- Bitboards (b/w/k), packed-int moves (from/to/caps-mask/crown), full move
  generator: mandatory captures, multi-jumps, crowning ends the move.
- PVS search with iterative deepening, fixed node budget (12,000 nodes/move),
  transposition table (exact/lower/upper bounds, mate-score adjustment),
  killer + history move ordering, LMR on late quiet moves, futility pruning,
  mate-distance pruning, capture extension in quiescence.
- Eval: material (man 100, king 275), piece-square tables, trade term,
  mobility x2. Deterministic: no clock, no unseeded randomness.

## Local verification

- Move generator validated against the house env's legal moves (0 mismatches).
- Depth-6-only gauntlet (24 games vs house depth-6, 1086/1087 Elo):
  2W/12D/10L with this build; sibling prototypes scored 4W/12D/8L and
  2W/11D/11L on the same gauntlet (24-game trials are noisy, ~+/-100 Elo).
- Full practice trial via `grade-local` (see report back to the parent).
