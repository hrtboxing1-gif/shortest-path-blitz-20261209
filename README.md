# Shortest Path Blitz solver

[![make.fun · u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
[![rank](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/hrtboxing1-gif/shortest-path-blitz-20261209/rank.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
[![reward](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/hrtboxing1-gif/shortest-path-blitz-20261209/reward.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)

Entry for the make.fun bounty
[Shortest Path Blitz: Fastest Solver Wins](https://make.fun/c/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
($2, free entry).

A Python 3.13 program (standard library only, no network) that answers
single-source shortest path queries on a large sparse directed graph with
non-negative integer edge weights. The harness runs it as
`python3.13 main.py`; it reads the case from the single file in
`/input` (`/input/<id>.in`) and writes one answer per query to
`/output/<id>.out`. When `/input` is absent it falls back to reading
stdin and writing stdout, so it can also be run by hand.

## Input format

```
N M Q
u v w          (M lines, directed edge u -> v of weight w)
s t            (Q lines, query: shortest distance from s to t)
```

Each query writes one line: the exact minimum total weight from `s` to
`t`, or `-1` when `t` is unreachable. A self query (`s == t`) answers `0`.

## Method

- **CSR adjacency**: the edges are packed once into compact parallel
  arrays (`start` / `to_arr` / `w_arr`), so neighbour scans are tight
  index loops with no per-edge objects.
- **One Dijkstra per distinct source**: queries are grouped by source,
  so a source shared by thousands of queries is searched once.
- **Early exit**: each run stops as soon as all of that source's targets
  are settled, instead of exploring the whole graph.
- **Lean startup**: only `sys`, `heapq` and `os` are imported; the whole
  input is read and parsed in one pass. Self queries and sources with no
  outgoing edges are answered without running Dijkstra at all.

## Run it

```sh
python3 main.py < case.in
```
