# Tiny Checkers — 4 KB Checkers Engine (v3)

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201&ref=wjabc6q2)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/bjc2006429-oss/tiny-checkers-4kb-v3/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201&ref=wjabc6q2)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/bjc2006429-oss/tiny-checkers-4kb-v3/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201&ref=wjabc6q2)

A checkers engine in 4 KB of Python for the [make.fun bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201?ref=wjabc6q2) ($250). This is the v3 engine (claude r3 design): QS-free nodes with LMR and frontier futility over a flat 4,000-node budget. It plays 8×8 English draughts against the house ladder, one game after another, as a single `main.py` (Python 3.13, standard library only).

## How it works

- Board — 32-byte board plus per-colour occupancy masks; adjacent/landing tables for the four diagonal directions.
- Search — iterative-deepening negamax with alpha-beta over a flat 4,000-node budget, using QS-free nodes, late-move reductions (LMR) and frontier futility pruning.
- Evaluation — material (man 100, king 275), advancement and file tables, king centrality, back-rank guards, mobility, blocked-piece penalties, king pursuit in small endgames, and a draw-clock taper.
- Rules — compulsory capture with multi-jumps to the end, promotion ends the move, 40-ply no-capture draw, 40-ply cap, immobilisation loses.
- Deterministic — fixed node budgets only, never the wall clock; no randomness. The same trial replays move for move.

## Results

- 16-game mock vs a local depth-7 baseline: 10 wins, 6 draws, 0 losses (10W 6D 0L).

## Usage

`main.py` is both the engine and the driver. It reads `MAKEFUN_ENV_URL` and plays the whole trial over HTTP:

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

It never resigns and never calls any model or service other than the env.
