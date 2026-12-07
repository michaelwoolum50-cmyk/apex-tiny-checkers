# Apex Tiny Checkers Engine

[![make.fun competition](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/michaelwoolum50-cmyk/apex-tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/michaelwoolum50-cmyk/apex-tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A deterministic, pure-Python 3.13 stdlib checkers engine for the [Tiny Checkers](https://make.fun/bounty/tiny-checkers-01-run-20261201) competition on [make.fun](https://make.fun).

## Architecture

- **SWAR-NNUE Evaluation (`H=12`, 4-phase dual perspective):** Int8-quantized accumulator packed into a single Python integer with incremental updates, precomputed 16-bit `array('h')` pairwise quadratic-ReLU lookup tables, and 4 piece-count phase heads trained on 409k self-play, house-play, and endgame tablebase positions.
- **36-Bit Bitboard PVS Search:** Side-unified `(U, T)` bitboard representation, depth-preferred transposition table (`QTT=26`, no repetition hallucination), reverse futility pruning, capture-safe futility pruning, killer and history move ordering, conservative LMR, zero-TT quiescence search, and deterministic per-game node-budget pacing.
