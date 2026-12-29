# Shortest Path in Weighted Undirected Graph (GFG)

- **Target:** SDE-3
- **Pattern:** Shortest Path
- **Sub-pattern:** Reverse Dijkstra + Greedy Lexicographical Path Reconstruction
- **Complexity:** `Time: O((V + E) log V)` | `Space: O(V + E)`

## Quick-Brush Revision Note
Run reverse Dijkstra from `dest` using `long[] dist` (with stale-entry guard and early `break` when `node == src`) to compute the shortest distance from every node to `dest`. Then walk greedily forward from `src` to `dest`, always picking the smallest vertex ID `next` satisfying `edge.weight() + dist[next] == dist[curr]` to guarantee the lexicographically smallest shortest path.

---

## Problem Statement
Given a weighted undirected graph with $V$ vertices numbered from $1$ to $V$ and edges `edges[][]`, where `edges[i] = [u, v, w]` represents an undirected edge between vertices `u` and `v` with positive weight `w`. You are also given two vertices `src` and `dest`. Find the shortest path from `src` to `dest`:
- If multiple shortest paths exist with the same total weight, return the one whose sequence of vertices is **lexicographically smallest**.
- If no path exists between `src` and `dest`, return `[-1]`.

### Examples
- **Input:** `V = 6`, `edges[][] = [[1, 2, 1], [1, 3, 1], [2, 4, 1], [3, 4, 1], [4, 6, 1], [2, 5, 2], [5, 6, 1]]`, `src = 1`, `dest = 6`
  - **Output:** `[1, 2, 4, 6]`
  - **Explanation:** There are two shortest paths of total weight `3`: `1 -> 2 -> 4 -> 6` and `1 -> 3 -> 4 -> 6`. Since `[1, 2, 4, 6]` is lexicographically smaller, it is returned.
- **Input:** `V = 5`, `edges[][] = [[1, 2, 4], [2, 3, 2], [4, 5, 1]]`, `src = 1`, `dest = 5`
  - **Output:** `[-1]`
  - **Explanation:** Vertices `1` and `5` are in disconnected components, so no path exists.

### Constraints
- $2 \le V \le 10^5$
- $0 \le \text{edges.size()} \le 2 \times 10^5$
- $1 \le \text{edges}[i][2] \le 10^4$
- $1 \le \text{src}, \text{dest} \le V$
- $\text{edges}[i].\text{size()} = 3$

---

## Key Takeaways
- **Trigger / Signal:** Weighted graph with positive edge weights asking not just for shortest distance, but for the **lexicographically smallest shortest path** from `src` to `dest`.
- **Core Insight (1-liner):** Lexicographical order is decided left-to-right starting from `src`; computing `dist[u -> dest]` via **reverse Dijkstra** lets you greedily pick the smallest valid next hop `u -> v` without backtracking or comparing full paths.
- **Trap / Edge Case:**
  1. **Forward Dijkstra + `parent[]` tie-breaking fails:** Breaking ties on the *last* predecessor into a shared merge node optimizes suffix order rather than prefix order (e.g., choosing `1 -> 3 -> 2 -> 5` over `1 -> 2 -> 4 -> 5` if `2 < 4` at `5`, even though `2 < 3` earlier).
  2. **Integer overflow / thin sentinel margin:** With $V \le 10^5$ and $w \le 10^4$, max simple path distance is $\approx 10^9$—using `(int) 1e9` leaves almost zero headroom, and half-migrating `dist[]` to `long` while keeping `NodeDist`/`cand` as `int` silently overflows. Use `long` end-to-end.
  3. **Sentinel arithmetic during reconstruction:** Always check `dist[next] != Long.MAX_VALUE` before computing `edge.weight() + dist[next]` to prevent `Long.MAX_VALUE + w` wrap-around.

---

## Time & Space Complexity
- **Time Complexity:** `O((V + E) log V)`
  - **Derivation:** Building the 1-indexed adjacency list takes `O(V + E)`. Reverse Dijkstra with lazy deletion performs at most `O(E)` heap pushes/pops (`O(E log E) = O(E log V)`) and scans each vertex's adjacency list at most once thanks to the stale-entry guard. Greedy reconstruction visits each vertex on the shortest path at most once (since $w \ge 1$ guarantees `dist[curr]` strictly decreases), taking at most `O(V + E)` time.
  - **Complexity Pitfalls:**
    - **Missing stale-entry check (`if (distance > dist[node]) continue;`):** Degrades worst-case Dijkstra from `O((V + E) log V)` to `O(V * E)`.
    - **Comparing full paths during forward Dijkstra:** Storing or comparing `List<Integer>` paths on ties blows up worst-case runtime to `O(V * E log V)`.
- **Space Complexity:** `O(V + E)`
  - **Derivation:** Adjacency list stores `2E` directed entries (`O(V + E)`), lazy-deletion `PriorityQueue` holds up to `O(E)` entries, and `dist[]` + `pathList` use `O(V)`.
  - **Complexity Pitfalls:**
    - **1-indexed off-by-one:** Vertices are `1..V`, so allocating size `V` instead of `V + 1` causes `ArrayIndexOutOfBoundsException`.

---

## Optimizations & Caveats
- **Early Exit on `node == src` (`if (node == src) break;`):**
  - **What it saves:** Stops Dijkstra the instant `src`'s shortest distance to `dest` is finalized, skipping all vertices farther from `dest` than `src`.
  - **Why it works mathematically:** Because the min-heap pops vertices in non-decreasing order of `dist`, and all edge weights are **strictly positive ($w \ge 1$)**, every vertex `u` on *any* shortest path from `src` to `dest` satisfies `dist[u] < dist[src]`. Therefore, every candidate vertex needed for reconstruction is already finalized before `(dist[src], src)` pops.
  - **When it breaks (Caveat):** If **$0$-weight edges ($w = 0$)** are allowed, a vertex `u` on a lexicographically smaller tied path can have `dist[u] == dist[src]` and still be sitting in the heap when `src` pops. For $w \ge 0$, you must instead break only when `distance > dist[src]`.

---

## Annotated Final Java Code

```java
import java.util.*;

class Solution {

  // End-to-end long distances prevent int overflow on long weighted chains
  private record NodeDist(long distance, int vertex) {}
  private record Edge(int node, int weight) {}

  public ArrayList<Integer> shortestPath(int V, int[][] edges, int src, int dest) {
    // 1-indexed adjacency list (indices 1..V)
    ArrayList<ArrayList<Edge>> adj = new ArrayList<>();
    for (int i = 0; i <= V; i++) {
      adj.add(new ArrayList<>());
    }

    for (int[] edge : edges) {
      adj.get(edge[0]).add(new Edge(edge[1], edge[2]));
      adj.get(edge[1]).add(new Edge(edge[0], edge[2]));
    }

    // 1. Run reverse Dijkstra from dest to compute shortest distance from every node to dest
    long[] dist = new long[V + 1];
    Arrays.fill(dist, Long.MAX_VALUE);
    dist[dest] = 0;

    // Safe long comparator avoiding subtraction overflow
    PriorityQueue<NodeDist> pq = new PriorityQueue<>(
        Comparator.comparingLong(NodeDist::distance)
    );
    pq.add(new NodeDist(0L, dest));

    while (!pq.isEmpty()) {
      NodeDist nd = pq.poll();
      int node = nd.vertex();
      long distance = nd.distance();

      // Lazy-deletion guard: guarantees each vertex's edges are relaxed at most once
      if (distance > dist[node]) continue;

      // Early exit: safe because all weights >= 1, so every shortest-path node has dist < dist[src]
      if (node == src) break;

      for (Edge edge : adj.get(node)) {
        int adjNode = edge.node();
        long cand = distance + edge.weight();

        if (cand < dist[adjNode]) {
          dist[adjNode] = cand;
          pq.add(new NodeDist(cand, adjNode));
        }
      }
    }

    ArrayList<Integer> pathList = new ArrayList<>();
    // Unreachable source guard
    if (dist[src] == Long.MAX_VALUE) {
      pathList.add(-1);
      return pathList;
    }

    // 2. Greedy left-to-right reconstruction: smallest valid next hop yields lexicographically smallest path
    int curr = src;
    pathList.add(curr);

    while (curr != dest) {
      int bestNext = Integer.MAX_VALUE;
      for (Edge edge : adj.get(curr)) {
        int next = edge.node();
        // Guard against Long.MAX_VALUE overflow; verify edge lies on a shortest path to dest
        if (dist[next] != Long.MAX_VALUE && edge.weight() + dist[next] == dist[curr]) {
          if (next < bestNext) {
            bestNext = next;
          }
        }
      }
      // Guaranteed to terminate since w >= 1 strictly decreases dist[curr] each iteration
      curr = bestNext;
      pathList.add(curr);
    }

    return pathList;
  }
}
```

---

## Tiered Follow-Ups (To Solve Later)
- **Easy:** *What if the graph is **directed** instead of undirected?* Why does running reverse Dijkstra directly on `adj` fail, and what minimal graph-building change makes the exact same reverse-Dijkstra + greedy-walk strategy work?
- **Medium:** *What if edge weights can be **`0`** ($w \ge 0$, including 0-weight cycles)?* Two parts of your current code break: `if (node == src) break;` and the `while (curr != dest)` reconstruction loop (which can ping-pong forever between two nodes connected by a `0`-weight edge). How do you fix both while still returning the lexicographically smallest simple shortest path?
- **Hard:** *Suppose you must answer **$Q$ independent queries** ($Q \le 10^5$), where each query temporarily **removes a single edge $(u, v)$** from the graph and asks for the new shortest distance from `src` to `dest`.* Rerunning Dijkstra per query is $O(Q(V + E)\log V)$—too slow. How can you answer each query fast using **forward Dijkstra from `src` + reverse Dijkstra from `dest`** (and handling the case where $(u, v)$ is a critical edge on all shortest paths)?