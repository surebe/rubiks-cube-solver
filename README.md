# rubiks-cube-solver

A Rubik's Cube solver for the make.fun bounty
[rubiks-cube-solver-01-run-20261129](https://make.fun/c/rubiks-cube-solver-01-run-20261129).

![Competition](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)
![Rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/surebe/rubiks-cube-solver/rank.svg)
![Reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/surebe/rubiks-cube-solver/reward.svg)

## What it does

`main.ts` (Node 22, standard library only, no dependencies) reads every
instance under `$MAKEFUN_INPUT_DIR` (`<id>/cube.txt`, a 54-letter facelet
string in Kociemba's U,R,F,D,L,B order) and writes a solution to
`$MAKEFUN_OUTPUT_DIR/<id>/solution.txt` in the half-turn metric.

## How it works

An original implementation of Kociemba's two-phase algorithm, tuned to search
for the *shortest* two-phase solution rather than the first one:

- Cubie model and coordinates (twist, flip, UD-slice, corner/edge permutation,
  slice permutation) with all move tables generated at startup — nothing is
  loaded from disk, so the repository stays small.
- Exact BFS pruning tables: (flip, slice), (twist, slice), (twist, flip) for
  phase 1 and (corner permutation, slice permutation), (edge permutation,
  slice permutation) for phase 2.
- Search: one pass over phase-1 depths with a live tightening bound — the
  first G1 leaf that completes in phase 2 sets the bound, and every later leaf
  must beat it. When the pass completes, the result is the shortest two-phase
  solution on that axis.
- The same search runs on all three axis views of the cube (whole-cube
  rotations, with the solution mapped back), and the shortest wins.
- Work is budgeted by deterministic node counts shared across the three views
  (an axis that finishes early rolls its budget over to the next). The program
  never reads the clock, so two executions on the same set produce
  byte-identical output, and the whole set finishes well inside the 60-second
  wall on one CPU.

On the kit's practice set it scores **711,750** against the house baseline's
564,967 (two-phase 1.0.0, first solution of at most 22 moves), answering all
10 instances in 16–20 moves.

## Layout

- `main.ts` — the whole solver.
- `SELF-CHECK.md` — criterion-by-criterion self-assessment with measurements.
- `NOTICE` — algorithm and convention credits.
- `LICENSE` — MIT.

## License

MIT — see `LICENSE`.
