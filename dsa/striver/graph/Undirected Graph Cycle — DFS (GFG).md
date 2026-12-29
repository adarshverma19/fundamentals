# Undirected Graph Cycle — DFS (GFG)

- **Target:** SDE-3
- **Pattern:** Graph Traversal
- **Sub-pattern:** DFS with Parent Tracking (Cycle Detection)
- **Complexity:** `Time: O(V + E)` | `Space: O(V)`

## Quick-Brush Revision Note
Run DFS from every unvisited vertex `0..V-1` (for disconnected components), passing `(node, parent)` down the recursion stack. Mark `visited[node] = true` on entry; skip `adjacentNode == parent`, and if any other neighbor is already `visited` (or returns `true` recursively), a cycle exists—return `true`.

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
- **Core Insight (1-liner):** Pass `(node, parent)` down DFS recursion; encountering an already `visited` neighbor other than `parent` indicates a back-edge to an ancestor, proving a cycle.
- **Trap / Edge Case:** In Java, recursive DFS reaches $10^5$ stack frames on a linear chain when $V = 10^5$, risking `StackOverflowError`—proactively call out an explicit-stack iterative DFS or BFS alternative in interviews.

---

## Annotated Final Java Code

```java
class Solution {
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
                // Start DFS with parent = -1 since component root has no parent
                if (dfs(adj, i, -1, visited)) {
                    return true;
                }
            }
        }
        return false;
    }

    private boolean dfs(ArrayList<ArrayList<Integer>> adj, int node, int parent, boolean[] visited) {
        // Mark current vertex visited immediately upon entering its recursion frame
        visited[node] = true;

        for (int adjacentNode : adj.get(node)) {
            // Skip the trivial undirected edge back to the immediate parent
            if (adjacentNode == parent) {
                continue;
            }

            // Back-edge to an already-visited ancestor proves a cycle exists
            if (visited[adjacentNode]) {
                return true;
            } else {
                // Propagate cycle detection up the call stack immediately
                if (dfs(adj, adjacentNode, node, visited)) {
                    return true;
                }
            }
        }
        return false;
    }
}
```

---

## Tiered Follow-Ups (To Solve Later)
- **Easy:** *Convert this recursive DFS into an **iterative DFS using an explicit `ArrayDeque`** so it cannot trigger a `StackOverflowError` when $V = 10^5$ on a linear chain.* What subtle bug happens if you mark `visited[node] = true` on `push()` vs. on `pop()` in iterative DFS?
- **Medium:** *In a recursive DFS on an undirected graph, **count the total number of simple cycles** (or determine if every connected component has at most one cycle, i.e., a pseudoforest).* Why does simply incrementing a counter whenever `visited[adjacentNode]` is true overcount each cycle by $2\times$, and how do you avoid double-counting?
- **Hard:** *Given a connected undirected graph, **find all edges that belong to at least one cycle** (i.e., identify all non-bridge edges) in a single $O(V + E)$ DFS pass.* How do you track discovery times and low-link values (`tin[]` and `low[]`) to isolate bridge edges from cycle edges?