# Shortest Path Blitz: Fastest Solver Wins

Exact single-source shortest-path solver in Python 3.13 (standard library
only) for the [make.fun bounty](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6).

[![make.fun](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
[![rank](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/toirant/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6-repo/rank.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
[![reward](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/toirant/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6-repo/reward.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)

## How it works

`main.py` reads one case from `/input/<id>.in` and writes one answer line
per query to `/output/<id>.out` (standard input is closed and standard
output is not read). Input format: first line `N M Q`, then `M` lines
`u v w` for a directed edge from `u` to `v` of weight `w`, then `Q` lines
`s t` for each query. Output: one line per query, the least total weight
of a directed path from `s` to `t`, or `-1` when `t` is unreachable.

Weights are non-negative integers (0 allowed, up to 10^12), so Dijkstra's
algorithm with a binary heap gives exact answers, and Python ints keep
totals exact past 2^53 (paths reach about 10^16 on the hidden tests).

Speed plan (the board is decided by CPU time among entries that pass):

- Parse the whole file at once with a single integer-conversion pass.
- Run Dijkstra once per *distinct* source, never once per query.
- Stop each run the moment every target asked from that source is settled
  (heap pops are in distance order, so a settled target is final).
- Answer duplicate `(s, t)` pairs from the one computed distance.
- Fast paths: no edges at all means only `s == t` is reachable (0,
  everything else -1); a source with no outgoing edge reaches nothing
  but itself; a source asked only about itself needs no search.
- Keep the hot loop tight: local bindings, no function calls per edge.

## Local check

All 4 public examples byte-exact against the kit's reference outputs
(`ex1-brief`, `ex2-edges`, `ex3-single`, `p1-practice`), verified both by
calling `solve()` directly and end-to-end through the real `/input` and
`/output` paths. The practice case runs in ~0.16 s wall time including
interpreter start (cap 1.6 s), deterministic across repeated runs.

Also cross-checked against an independent reference (full Dijkstra per
distinct source, dict-based, no early stop) on random small graphs with
zero weights, self-loops, parallel edges and weights up to 10^12, plus
synthetic worst cases matching the hidden-test shapes: a 20,000-node
chain with 10^11–10^12 weights, a 15,000-node / 30,000-edge sparse graph,
a many-sources case, and 50,000 queries over only 25 pairs. All agree.
