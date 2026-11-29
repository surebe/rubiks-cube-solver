# Self-check — rubiks-cube-solver-01-run-20261129

Graded against every criterion in the kit (competition.yaml, RULES.txt,
checker, generator) on 29 Nov 2026, before submission. Verdicts are honest:
KUAT = strong, with the evidence named.

## 1. Correctness — every instance answered, every answer solves — KUAT

- Kit practice set, scored with the kit's own scorer: **passed = 1,
  answered = 10/10**, all 10 solutions replay to solved under the checker.
- Randomized harness (the kit's own generator + rng streams, 20 sets × 10
  instances = **200 cubes** drawn exactly as the scored set will be):
  **200/200 solutions verified to solve their cube** by simulation with the
  kit's own `Cube` class; zero unanswered, zero invalid tokens.
- A cube that fails to parse yields an empty answer rather than a crash, and
  a last-resort pass with a 10M-node budget on the primary axis stands behind
  the three axis searches, so a set is never left unanswered by a search
  failure. (In 210 tested cubes the fallback never fired.)

## 2. Score vs the reward gate (house baseline) — KUAT

- Practice set: **ours 711,750** vs house baseline (two-phase 1.0.0, measured
  locally on the same set, same scorer) **564,967** → +146,783 (+26.0%).
- Randomized projection over the 200 harness cubes: **735,043** mean score
  (per-set medians consistent with the practice result).
- The gate is "strictly above the baseline on the scored set". The baseline
  takes the first two-phase solution of ≤ 22 moves (its practice answers were
  21–22 moves on all 10 cubes); ours averages ~19. The margin is structural,
  not a practice-set accident.

## 3. Solution length (the scored quantity) — KUAT, with a stated residue

- Practice set: 16–20 moves (pars 14–16). Harness: **median 19, P90 20,
  max 21** over 200 cubes.
- On 27 of 30 practice axis searches the search *completed* its pass inside
  the node budget, i.e. the returned solution is provably the shortest
  two-phase solution (phase-1 length ≤ 12) on that axis view; the other 3
  axes were cut by the budget after already finding the cube's best answer.
- Residue, stated plainly: solutions whose shortest two-phase form needs a
  phase-1 longer than 12, and true optimal solutions (~17–18 HTM via large
  pattern databases / native optimal solvers), are beyond what this runtime
  (Node stdlib, 1 CPU, 60 s for 10 cubes, 1 MiB repo) lets us reach. Within
  the two-phase family and these limits this entry is at the ceiling we
  could reach: deeper budgets were measured to buy almost nothing (the
  searches complete; they are not budget-starved).

## 4. Time limit (60 s per set, 1 CPU) — KUAT

- Practice set end-to-end on one core (`taskset -c 0`): ~17 s including
  ~2.8 s of table generation.
- Harness batch times: **median 17.4 s**, worst clean batch 19.4 s.
- Worst case is hard-bounded by construction: the per-cube node budget
  (6.5M nodes shared across the three axis views, unspent budget rolling
  over) caps total search work at 65M nodes per set regardless of input;
  at the measured ~2.8M nodes/s that is ~23 s of search plus ~3 s of table
  generation — under half the wall even before any machine-speed difference.

## 5. Memory (512 MB) — KUAT

- Peak RSS measured on the practice run: **138 MB**. All tables are
  generated at startup into typed arrays (~25 MB); nothing is loaded from
  disk and nothing grows with the input beyond the 10 instances.

## 6. Determinism (two executions, byte-identical) — KUAT

- The program never reads the clock or any random source (verified by
  inspection: no `Date`, `performance`, `hrtime`, or `Math.random` in
  `main.ts`); all search cutoffs are node counts, a pure function of the
  input.
- Three independent executions on the practice set (including one from a
  read-only copy of this repository) produced **byte-identical** outputs.

## 7. Size caps — KUAT

- Repository: ~30 KB total vs the 1 MiB cap (main.ts 22,841 B; all tables
  are computed at startup, none are shipped).
- Each `solution.txt`: 42–55 B vs the 1,024 B cap.

## 8. Intake checks (kit `check`) — PASS except the clock

- `snapshot`, `license_osi` (SPDX line present), `entrypoint` (node22),
  `entry_size`: **pass**. All transcript gates: **skip** — this competition
  sets `transcripts_required: false`, `min_authored_coverage: 0`.
- The only failure is `competition_open`: entries open 2026-11-29T12:00:00Z.
  The remaining "at submission" items (public GitHub repo owned by the
  entrant, created at/after the opening, commit pushed) are satisfied at
  submission time by creating the repository after the opening.

## Ceiling verdict

This is the strongest entry I could build for this competition: a
shortest-two-phase search (not first-solution) over all three axis views,
with exact BFS pruning including a (twist, flip) table the house baseline
does not use, verified on 210 cubes with zero failures and a +26% margin
over the reward gate on the practice set. The only known headroom left is
the optimal-solver class (~1–2 moves per cube), which does not fit this
runtime's constraints as far as I could determine.
