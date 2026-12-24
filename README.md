# Graph Traversal Visualizer (Desktop)

A Python desktop app that shows how depth-first (DFS) and breadth-first (BFS) search work, one step at a time.

## Features

- Runs DFS or BFS from any starting node
- Colours nodes and edges as they are visited
- Highlights the matching line of pseudocode at each step

## Run

Needs Python 3 with Tkinter, which most Python installers include. On Debian or Ubuntu, install it with `sudo apt install python3-tk`.

```bash
git clone https://github.com/subhasis-kalia-dev/Graph-Visualizer.git
cd Graph-Visualizer
python app101.py
```

Choose an algorithm and a start node, then select **Run**. **Reset** clears the graph.

## Change it

All the code is in `app101.py`. The settings are near the top:

- `graph` - the nodes and their connections
- `DELAY_MS` - the pause between steps

If you add nodes to `graph`, give them a position on the canvas too.

A browser version is in [PyJsDFSBFS](https://github.com/subhasis-kalia-dev/PyJsDFSBFS).
