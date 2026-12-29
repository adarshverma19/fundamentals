# Implementing Dijkstra Algorithm (GFG)

- **Target:** SDE-3
- **Pattern:** Shortest Path
- **Sub-pattern:** Dijkstra's Algorithm (Min-Heap with Lazy Deletion)
- **Complexity:** `Time: O((V + E) log V)` | `Space: O(V + E)`

## Quick-Brush Revision Note
Initialize `dist[]` to infinity (`(int) 1e9` or `Integer.MAX_VALUE`) with `dist[src] = 0`, and push `(0, src)` into a min-heap ordered by distance. On each `poll()`, immediately discard stale entries (`if (distance > dist[node]) continue;`), then relax outgoing edges and push improved `(newDist, adjNode)` states onto the heap.

---

## Problem Statement
Given a weighted, undirected, and connected graph of $V$ vertices represented as an adjacency list `adj`, where `adj[i]` is a list of lists containing two integers `[v, w]` denoting an edge between vertex `i` and vertex `v` with non-negative weight `w`, and a source vertex `src`. Find the shortest distance of all vertices from the source vertex `src`, and return a list of integers denoting the shortest distance between each node and the source vertex `src`.

> *Note: The graph does not contain any negative weight edges.*

### Examples
- **Input:** `adj = [[[1, 9]], [[0, 9]]]`, `src = 0`
  - **Output:** `[0, 9]`
  - **Explanation:** The source vertex is `0`. The shortest distance from `0` to `0` is `0`, and from `0` to `1` is `9`.
- **Input:** `adj = [[[1, 1], [2, 6]], [[2, 3], [0, 1]], [[1, 3], [0, 6]]]`, `src = 2`
  - **Output:** `[4, 3, 0]`
  - **Explanation:** From source `2`: distance to `2` is `0`, distance to `1` is `3` (`2 -> 1`), and distance to `0` is `4` (`2 -> 1 -> 0`).

### Constraints
- $1 \le \text{adj.size()} \le 10^6$
- $0 \le \text{adj}[i][j][0], \text{src} < \text{adj.size()}$
- $0 \le \text{adj}[i][j][1] \le 10^6$
- $\text{adj}[i][j].\text{size()} = 2$

---

## Key Takeaways
- **Trigger / Signal:** Single-source shortest path in a weighted graph with **non-negative** edge weights.
- **Core Insight (1-liner):** Greedily finalize the closest unfinalized vertex via a min-heap; because all edge weights are non-negative, the first time a vertex is popped with its minimum distance, no future path can shorten it.
- **Trap / Edge Case:**
  1. **Stale heap entries:** Without `if (distance > dist[node]) continue;`, Java's `PriorityQueue` (which lacks `decreaseKey`) re-scans high-degree adjacency lists and degrades worst-case time from $O((V + E) \log V)$ to $O(V \cdot E)$.
  2. **Comparator overflow:** Use `Integer.compare(x.distance(), y.distance())` instead of subtraction (`x - y`).
  3. **Path-sum overflow:** With $V \le 10^6$ and weights $\le 10^6$, long paths can exceed `(int) 1e9` (and `Integer.MAX_VALUE`); watch for `long` distance requirements when the signature allows it.

---

## Annotated Final Java Code

```java
class Solution {
    // Domain-specific heap entry ordered by shortest known distance from src
    private record NodeDist(int distance, int vertex) {}

    public ArrayList<Integer> dijkstra(ArrayList<ArrayList<ArrayList<Integer>>> adj, int src) {
        int V = adj.size();
        int[] dist = new int[V];
        // Initialize all distances to sentinel infinity; source distance is 0
        Arrays.fill(dist, (int) 1e9);
        dist[src] = 0;

        // Min-heap using Integer.compare to avoid subtraction overflow
        PriorityQueue<NodeDist> pq =
            new PriorityQueue<>((x, y) -> Integer.compare(x.distance(), y.distance()));
        pq.add(new NodeDist(0, src));

        while (!pq.isEmpty()) {
            NodeDist nd = pq.poll();
            int node = nd.vertex();
            int distance = nd.distance();

            // Lazy-deletion guard: skip outdated entries so each vertex's edges are scanned at most once
            if (distance > dist[node]) {
                continue;
            }

            for (ArrayList<Integer> connNode : adj.get(node)) {
                int adjNode = connNode.get(0);
                int weight = connNode.get(1);
                int cand = distance + weight;

                // Relax edge and push improved distance onto the min-heap
                if (cand < dist[adjNode]) {
                    dist[adjNode] = cand;
                    pq.add(new NodeDist(cand, adjNode));
                }
            }
        }

        // Pre-size result list to V to avoid dynamic array resizing
        ArrayList<Integer> list = new ArrayList<>(V);
        for (int d : dist) {
            list.add(d);
        }

        return list;
    }
}
```

---
## Time & Space Complexity
- **Time Complexity:** `O((V + E) log V)` (tighter bound: `O(V + E log V)`)
  - **Derivation:** Initializing `dist[]` takes `O(V)`. With the stale-entry guard (`if (distance > dist[node]) continue;`), each vertex's adjacency list is scanned at most once (`O(E)` total edge relaxations). Each relaxation can push an entry onto the min-heap, leading to at most `O(E)` pushes and `O(E)` pops. Each heap operation costs `O(log E)`, which simplifies to `O(log V)` since $E \le V^2 \implies \log E \le 2 \log V$.
  - **Complexity Pitfalls:**
    - **Missing stale-entry check:** Without discarding outdated heap entries, a high-degree vertex relaxed $O(V)$ times gets its adjacency list re-scanned $O(V)$ times, degrading worst-case runtime to `O(V * E)`.
    - **Dense graphs ($E \approx V^2$):** Binary-heap Dijkstra runs in `O(V^2 log V)`, whereas an array-based Dijkstra (scanning for the minimum unvisited node) runs in `O(V^2)`.
- **Space Complexity:** `O(V + E)`
  - **Derivation:** The `dist[]` array and output list take `O(V)` space. Because Java's `PriorityQueue` lacks `decreaseKey`, duplicate/stale entries accumulate in the heap up to `O(E)` in the worst case.
  - **Complexity Pitfalls:**
    - **Claiming `O(V)` space:** Only true if using an indexed min-heap or `TreeSet` with explicit removal of old entries; with standard lazy-deletion `PriorityQueue`, worst-case heap size is `O(E)`.

## Tiered Follow-Ups (To Solve Later)
- **Easy:** *Suppose instead of distances to all vertices, you are given a specific `target` vertex and must return the **actual shortest path** from `src` to `target` (e.g., `[src, ..., target]`).* Where can you safely **early-exit** the `while` loop without scanning the rest of the graph, and how do you reconstruct the path in $O(V)$ space?
- **Medium:** *Suppose you are given a coupon that lets you **halve the weight of at most $k$ edges** along your path from `src` to `target`.* Why does a 1D `dist[V]` array break down here, how do you redefine the Dijkstra state and stale-entry check, and what happens to Time and Space complexity?
- **Hard:** *Instead of the shortest path, return the length of the **strictly second shortest path** from `src` to `target` (vertices and edges may be revisited).* How do you modify your `dist[]` array, relaxation condition, and stale-entry guard so that Dijkstra still runs in $O((V + E) \log V)$?