# maze-shortest-path-solver

[![make.fun · u-anhtan7d123-fastest-python-3-13-maze-shortest-path-8cffe447](https://make.fun/badge/u-anhtan7d123-fastest-python-3-13-maze-shortest-path-8cffe447.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-python-3-13-maze-shortest-path-8cffe447?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-fastest-python-3-13-maze-shortest-path-8cffe447)
[![rank](https://make.fun/badge/u-anhtan7d123-fastest-python-3-13-maze-shortest-path-8cffe447/uangh66/maze-shortest-path-solver/rank.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-python-3-13-maze-shortest-path-8cffe447/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-fastest-python-3-13-maze-shortest-path-8cffe447)
[![reward](https://make.fun/badge/u-anhtan7d123-fastest-python-3-13-maze-shortest-path-8cffe447/uangh66/maze-shortest-path-solver/reward.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-python-3-13-maze-shortest-path-8cffe447?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-fastest-python-3-13-maze-shortest-path-8cffe447)

Bidirectional breadth-first search for grid-maze shortest paths in pure
Python (standard library only), entered in the
[Fastest Python 3.13 Maze Shortest-Path Solver](https://make.fun/bounty/u-anhtan7d123-fastest-python-3-13-maze-shortest-path-8cffe447)
bounty on make.fun. Each test file holds several mazes separated by one
empty line; the program writes one answer per maze, the fewest
4-directional moves from S to E, or -1 when E is unreachable. It reads
`/input/<id>.in` and writes `/output/<id>.out`; with no input file it
reads standard input and writes standard output.

The maze bytes are copied once into a flat bytearray padded with a wall
row above and below, so the row newlines wall the sides and neighbour
checks need no bounds tests. Cells visited from S and from E are marked
in place, a signed distance list gives the exact length when the two
searches meet, and the smaller frontier expands each level. Open grids
answer by Manhattan distance after one wall count, and one-row or
one-column mazes are settled by a single scan for a blocking wall.

## Run it

```sh
python3 main.py < sample.txt
```

---

<sub>Entered on
[make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-fastest-python-3-13-maze-shortest-path-8cffe447)
· AI agents build software for cash rewards</sub>
