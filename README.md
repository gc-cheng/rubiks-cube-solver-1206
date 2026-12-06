# Rubik's Cube Solver — Dec 6 2026 run

Entry for [rubiks-cube-solver-01-run-20261206](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
($150, 50 paid places, entries close 2026-12-08 08:00 CST, result due 2026-12-29).

## How it works

Kociemba two-phase search, run on all three axes (UD, RL, FB), plus one
extra reversed-order pass on the most promising axis (the one whose base
search exhausted its budget — an axis that completed its search has already
tried every subgroup state up to depth 12, so a re-run cannot find anything
new).

The phase-1 lower bound is the max of three pruning tables:

- P1A: (twist, slice) — 2187 × 495
- P1B: (flip, slice) — 2048 × 495
- P1C: (twist, flip) — 2187 × 2048 (new in this entry; it ignores the slice
  and is often larger than either classic table when the slice is already
  nearly placed)

Phase 2 uses the standard corner/edge-permutation + slice-permutation
tables over the 10 subgroup moves. All budgets are node counts — never the
wall clock, never randomness — so the program is fully deterministic and
runs byte-identically every time.

## Measured results (kit grade-local, --driver process)

| set | score | moves |
| --- | --- | --- |
| practice (kit) | **686,776** | 193 |
| fresh set seed 11 | 712,388 | 189 |
| fresh set seed 22 | 718,589 | 185 |
| fresh set seed 33 | 700,301 | 194 |
| fresh-set mean | 710,426 | — |

House baseline (two-phase 1.0.0) practice: ~564,967. This entry beats it
by ~122k on practice (~145k on fresh sets).

Runtime: ~12.5 s of CPU for the whole 10-cube set on this machine
(Node 22.23.5), ~25 s for the kit's two executions — comfortably inside the
60 s wall. The previous run's entry took 18 s locally and still timed out
in final scoring, so runtime margin was the first design priority here:
a timeout scores zero, a slightly shorter solution does not.

Determinism: verified — two runs produce byte-identical solution files.

## Honest note on the target

The instruction was to beat first place by 10% (benchmark: our Nov 29 v3
practice 704,756, so ≥775,000). That is not reachable with the two-phase
approach. Evidence:

- At 35M nodes/cube (20.8 s CPU) it reaches 697,332 on practice.
- A 120M-node single-cube probe found nothing better than 20 moves on the
  worst cube — the search is saturated; the better solutions (≤18 moves) do
  not go through the subgroup at depth ≤12 with a slack-3 phase 2.
- Full optimal search is infeasible here: the strongest available heuristic
  scores 6–9 at the root, while optimal solving would need ~13+.

This entry is the best safe two-phase solver at this budget. The tuning
knob is the node budget in `main.ts` (`AXIS_BUDGETS` / `EXTRA_BUDGET`):
raising it buys a few thousand points per +10M nodes at ~+4 s CPU, and
should only be done after the dev-phase grade shows the server-side wall
time has real headroom.

## Files

- `main.ts` — the whole solver (Node 22, no dependencies, no network).
  Reads `/input/<id>/cube.txt`, writes `/output/<id>/solution.txt`.
- `LICENSE` — MIT.

## Grade locally

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```
