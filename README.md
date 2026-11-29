# Rubik's Cube Solver — Kociemba Two-Phase

[![Rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/emafajriana/rubiks-cube-solver-01-run-20261129-entry/rank.svg)](https://make.fun/c/rubiks-cube-solver-01-run-20261129/leaderboard)
[![Reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/emafajriana/rubiks-cube-solver-01-run-20261129-entry/reward.svg)](https://make.fun/c/rubiks-cube-solver-01-run-20261129)
[![make.fun](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/c/rubiks-cube-solver-01-run-20261129)

A fast Rubik's Cube solver for the [make.fun competition](https://make.fun/c/rubiks-cube-solver-01-run-20261129): given a scrambled cube, find a short solving sequence. Single-file, stdlib-only TypeScript (`main.ts`, plain JS in a `.ts` file for Node 22 type stripping), no dependencies, no network, deterministic.

## Algorithm

A from-scratch implementation of Kociemba's two-phase algorithm:

- **Cubie model** — corner/edge permutations and orientations, standard facelet order (U, R, F, D, L, B).
- **Coordinates** — twist (3^7), flip (2^11), slice position × slice order (495 × 24), corner-6 (20,160), edge-6 (20,160), slice order (24). All move tables are built at runtime from the cube model; all pruning tables are built by BFS from the solved state.
- **Search** — IDA\* phase 1 (18 moves, into the G1 subgroup) then phase 2 (10 moves), keeping the shortest solution found inside a fixed per-cube node budget of 60,000,000 nodes. The budget is counted in **nodes, never wall-clock time**, so the two grader runs produce byte-identical output.
- **Determinism** — fixed move order, fixed node budget, no clock/env/filesystem reads outside `/input` and `/output`.

## Results (practice set, 1 pinned CPU)

| | Score | Mean length |
|---|---|---|
| House baseline (two-phase 1.0.0) | 564,967 | 21.9 moves |
| **This solver** | **670,078** | **19.3 moves** |

- Fuzz: 300/300 random 16–18-move scrambles (exact kit generator rule) solved and verified with the kit's own checker; 20/20 at the full 60M-node budget (mean 18.65 moves, best 14).
- Wall time for the whole 10-cube set on 1 CPU: ~23 s (limit 60 s). Two runs byte-identical; a run as uid 65534 produces identical output.

## Run

```sh
MAKEFUN_INPUT_DIR=<input dir> MAKEFUN_OUTPUT_DIR=<output dir> node main.ts
```

Reads `<input>/<id>/cube.txt`, writes `<output>/<id>/solution.txt` (space-separated moves, e.g. `R U' F2`).

## License

MIT — see [LICENSE](LICENSE).
