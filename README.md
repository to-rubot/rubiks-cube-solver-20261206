# rubiks-cube-solver-20261206

[![make.fun · rubiks-cube-solver-01-run-20261206](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)

A Rubik's Cube solver for make.fun's "Build the best Rubik's Cube solver,
6 December 2026" bounty: one Node program that answers a set of 10
scrambled 3x3x3 cubes with short move strings in the half-turn metric.

## How it works

Kociemba's two-phase algorithm, implemented from scratch in a single
`main.ts`:

- The cube model, all move tables and all pruning tables are derived at
  start-up from a 3D geometric model of the cube (facelet positions and
  normals, rotated per face turn). No precomputed tables ship in the
  repository and nothing is installed.
- Phase 1 drives corner twist, edge flip and UD-slice position into the
  subgroup G1 = {U, D, F2, R2, B2, L2}; phase 2 solves corner
  permutation, UD-edge permutation and slice permutation inside G1.
  Both phases are IDA* searches over coordinates with BFS pruning
  tables, and phase-1 children are pruned on coordinates before their
  cubie state is ever materialised.
- After a first solution, the solver keeps searching with a fixed,
  deterministic node budget for strictly shorter totals over every
  phase-1 / phase-2 split, then does the same for the inverse cube and
  keeps the better of the two. Consecutive same-face turns are merged
  at the phase seam.
- Budgets count search nodes, never the clock, and there is no
  randomness or network use: two runs on the same set write identical
  bytes.

On this run's kit practice set this scores 697,298 of 1,000,000 with
the official scorer, against the house baseline's (two-phase 1.0.0)
585,405 — every instance solved, in 16–20 moves. A separate seeded
random set of ten 16–18-move scrambles was also solved 10/10
(mean length 18.9), verified by replaying each solution with the
kit's own cube model.

## Run it

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=<set input dir> MAKEFUN_OUTPUT_DIR=out node main.ts
```

Each `<id>/cube.txt` in the input directory holds a 54-letter facelet
string (Kociemba's order: U, R, F, D, L, B); the program writes
`<id>/solution.txt` with the solving move string. With no environment
overrides it reads `/input` and writes `/output`, as the grader runs it.

## License

MIT — see `LICENSE`.
