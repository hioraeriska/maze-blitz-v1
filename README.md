# 64-Maze Blitz: Fastest Python Solver Wins

[![make.fun](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)
[![rank](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/hioraeriska/maze-blitz-v1/rank.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)
[![reward](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/hioraeriska/maze-blitz-v1/reward.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)

Fastest Python 3.13 solver for batches of 2D grid mazes. Reads the batch from
`/input/<id>.in`, writes one answer line per maze to `/output/<id>.out`: the
minimum number of 4-directional steps from `S` to `E`, or `-1` if unreachable.

## Algorithm

Bidirectional breadth-first search, level by level, over one flat grid padded
with walls (so no bounds checks are needed), always expanding the smaller
frontier first. Each side keeps its own distance list; when one side
generates a cell the other side already visited, the two distances sum to
the shortest path. Either side exhausting its reachable component proves
the maze unreachable.

Local benchmark (this machine, wall ms including ~30 ms interpreter startup,
9 runs, trimmed by min): practice test (212k cells) ~47 ms, open grids
~57 ms, rooms ~49 ms, unreachable-pocket test ~30 ms, serpentine corridors
~58 ms, braided mazes ~52 ms. Correct on all public examples plus ~34,000
generated/adversarial test mazes checked against an independent reference BFS.

## Files

- `main.py` — the solver (stdlib only, no network)
- `LICENSE` — MIT

## Run locally

```sh
mkdir -p /tmp/in /tmp/out
cp <case>.in /tmp/in/
MAKEFUN_INPUT_DIR=/tmp/in MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/<case>.out
```

With no input file present, the solver falls back to reading stdin and
writing stdout (the listing's sample check).
