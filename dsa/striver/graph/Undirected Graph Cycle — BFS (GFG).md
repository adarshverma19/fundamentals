# Undirected Graph Cycle (GFG)

- **Target:** SDE-3
- **Pattern:** Graph Traversal
- **Sub-pattern:** BFS with Parent Tracking (Cycle Detection)
- **Complexity:** `Time: O(V + E)` | `Space: O(V)`

## Quick-Brush Revision Note
Run BFS from every unvisited vertex `0..V-1` (for disconnected components), pushing `(node, parent)` into an `ArrayDeque` and marking `visited` on `offer()`. If an adjacent vertex is already `visited` and `!= parent`, a cycle exists—return `true`.

---

## Problem Statement
Given an undirected graph with $V$ vertices, represented by an adjacency list `adj[][]`, where `adj[u]` contains all vertices adjacent to vertex `u`, check whether the graph contains a cycle.

> *Note: The graph may have multiple connected components.*

### Examples
- **Input:** `adj[][] = [[1, 2], [0, 2], [0, 1, 3], [2]]`
  - **Output:** `true`
  - **Explanation:** `1 -> 2 -> 0 -> 1` is a cycle.
- **Input:** `adj[][] = [[1], [0, 2], [1, 3], [2]]`
  - **Output:** `false`
  - **Explanation:** No cycle in the graph.

### Constraints
- $1 \le \text{adj.size()} \le 10^5$
- $0 \le \text{adj}[i][j] < \text{adj.size()}$

---

## Key Takeaways
- **Trigger / Signal:** Unweighted, undirected graph represented as an adjacency list asking for boolean cycle existence across potentially disconnected components.
- **Core Insight (1-liner):** Track `(node, parent)` during BFS; encountering an already `visited` neighbor that is not the immediate `parent` proves an alternate path exists, forming a cycle.
- **Trap / Edge Case:** Forgetting the outer `0..V-1` loop misses cycles in disconnected components; marking `visited` on `poll()` instead of `offer()` causes duplicate queueing and false-positive self-collisions.

---

## Annotated Final Java Code

```java
class Solution {
    // Encapsulates BFS traversal state: current vertex and the vertex it was discovered from
    private record NodeState(int node, int parent) {}

    public boolean isCycle(ArrayList<ArrayList<Integer>> adj) {
        // Defensive guard against null or empty adjacency list
        if (adj == null || adj.isEmpty()) {
            return false;
        }

        int V = adj.size();
        boolean[] visited = new boolean[V];

        // Iterate over all vertices to handle disconnected graph components
        for (int i = 0; i < V; i++) {
            if (!visited[i]) {
                if (bfs(i, adj, visited)) {
                    return true;
                }
            }
        }
        return false;
    }

    private boolean bfs(int src, ArrayList<ArrayList<Integer>> adj, boolean[] visited) {
        // ArrayDeque avoids LinkedList node-allocation overhead
        Deque<NodeState> q = new ArrayDeque<>();
        
        // Root of the BFS tree has no parent (-1); mark visited immediately upon enqueueing
        q.offer(new NodeState(src, -1));
        visited[src] = true;

        while (!q.isEmpty()) {
            NodeState ns = q.poll();

            for (int adjacentNode : adj.get(ns.node())) {
                // Ignore the trivial undirected back-edge to the immediate parent
                if (adjacentNode != ns.parent()) {
                    // Core cycle invariant: reaching an already-visited vertex via a non-parent edge proves a cycle
                    if (visited[adjacentNode]) {
                        return true;
                    }
                    // Mark visited on offer() rather than poll() to prevent duplicate queue entries
                    visited[adjacentNode] = true;
                    q.offer(new NodeState(adjacentNode, ns.node()));
                }
            }
        }
        return false;
    }
}
```

---

## Tiered Follow-Ups (To Solve Later)
- **Easy:** *What if the graph is **directed** instead of undirected?* Why does `(node, parent)` fail, and how do you modify the traversal state to fix it?
- **Medium:** *What if you must **return the actual vertices forming any single simple cycle in order** (e.g., `[1, 2, 0, 1]`)?* How do you reconstruct that path cleanly without $O(V^2)$ memory?
- **Hard:** *Edges arrive **one by one as an online stream** of arbitrary 64-bit vertex ID pairs `(u, v)` without knowing `V` in advance, and you must detect the first cycle and output its exact cycle path.*