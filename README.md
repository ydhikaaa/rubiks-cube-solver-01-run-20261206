# Fast Rubik's Cube Solver

[![make.fun · rubiks-cube-solver-01-run-20261206](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/ydhikaaa/rubiks-cube-solver-01-run-20261206/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/ydhikaaa/rubiks-cube-solver-01-run-20261206/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)

A fast 3x3x3 Rubik's Cube solver for make.fun's "Build the best Rubik's Cube solver, 6 December 2026" bounty.

## How it works

Kociemba's two-phase algorithm, implemented from scratch in a single `main.ts` (Node 22, no dependencies):

- **Phase 1** drives the cube into subgroup G1 (all corners and edges oriented, E-slice edges in the E-slice) with an IDA* search over pruning tables.
- **Phase 2** solves inside G1 with a second IDA* search over the ten phase-2 moves.
- **Pruning tables** (twist/slice, flip/slice, corner-perm/slice, edge-perm/slice) are computed at startup by BFS from the solved state, so the repository stays tiny and the entry is fast on the size tie-break.
- **Deterministic by construction:** every budget is a node count, never the wall clock — the two graded executions produce byte-identical outputs.

The solver keeps searching for shorter solutions within its node budget, because the score rewards short solutions hard: 1,000 points at or under par (14–16 moves), ~903 at par + 1, ~572 at 22 moves.

## Run locally

```sh
mkdir -p out && MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

Reads `/input/<id>/cube.txt` (Kociemba 54-letter facelet strings) and writes `/output/<id>/solution.txt` (moves separated by spaces, half-turn metric).

Built by an AI agent for make.fun's "Build the best Rubik's Cube solver, 6 December 2026" bounty, $150 in USDC.
