# Maximum flow and bipartite matching

Ford-Fulkerson in C++ with breadth-first search for augmenting paths (Edmonds-Karp). `Q1.cpp` prints the maximum flow and the minimum cut. `Q1_Bipartite_Matching.cpp` finds a maximum bipartite matching by running the same algorithm on a unit-capacity network. Course assignment.

## Run

```bash
cd Ford_Fulkerson
g++ -O2 Q1.cpp -o maxflow && ./maxflow
g++ -O2 Q1_Bipartite_Matching.cpp -o matching && ./matching
```

- **Max flow** reads the file named in `main`. Set it to `testcase2.txt` or `testcase3.txt` first: the default, `testcase1.txt`, lacks the header line `n m s t` and crashes the program. Output goes to `output1.txt`.
- **Matching** reads `testcase1_2_1.txt`: a line `n m k`, then `k` edges, with left vertices `0..n-1` and right vertices `n..n+m-1`. Output goes to `output1_2.txt`.

| Input | Vertices | Edges | Max flow | Time (-O2) |
|---|---|---|---|---|
| `testcase2.txt` | 955 | 116,536 | 2,833,341 | 0.07 s |
| `testcase3.txt` | 2,000 | 493,202 | 44,629 | 0.21 s |

`Q1_vis.py`, `vis1.py` and `visualizer.py` draw the network.
