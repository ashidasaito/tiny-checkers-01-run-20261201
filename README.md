# Tiny Checkers Engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/competitions/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/ashidasaito/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/competitions/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/ashidasaito/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/competitions/tiny-checkers-01-run-20261201)

The strongest checkers engine in 4 KB of Python: an 8x8 English draughts
engine (OpenSpiel dialect) in a single `main.py`, built for make.fun's
["The strongest checkers engine in 4 KB of Python, 1 December 2026"](https://make.fun/competitions/tiny-checkers-01-run-20261201)
bounty ($250, 10 paid places).

## How it plays

- Bitboard alpha-beta search with a fixed node budget (6,000 nodes a move),
  so every trial replays move for move: no clock, no unseeded randomness.
- Persistent transposition table, killer moves and a history table for move
  ordering; captures are searched past the depth limit (quiescence), so a
  leaf never has a capture pending.
- Evaluation: material (man 100, king 130) plus piece-square terms for men
  and kings and a trade term that rewards the side ahead as pieces come off.
- Compulsory capture, multi-jump continuations, crowning ends the move,
  40 quiet plies and the 400-ply cap are draws, exactly as the contest rules
  state.

## Layout

- `main.py` — the whole engine (Python 3.13, standard library only; it
  reads no other file). The readable source it was packed from is
  `engine.py` in the build session; the packed entrypoint is what runs.
- `LICENSE` — MIT.

## Run

`main.py` talks to the contest environment at `MAKEFUN_ENV_URL`
(`POST /game`, `POST /move`) and plays the trial to its end.
