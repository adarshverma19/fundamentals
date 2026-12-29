# 1631. Path With Minimum Effort (LeetCode)

- **Target:** SDE-3
- **Pattern:** Shortest Path
- **Sub-pattern:** Minimax Dijkstra on a 2D Grid (Bottleneck Path)
- **Complexity:** `Time: O(M * N * log(M * N))` | `Space: O(M * N)`

## Quick-Brush Revision Note
Model the grid as a 4-connected weighted graph where moving between adjacent cells costs `|heights[r][c] - heights[nr][nc]|`, and a path's effort is the **maximum** edge weight along it (`Math.max(edgeWeight, currentDiff)`). Run min-heap Dijkstra from `(0, 0)` with `dist[][]` initialized to `INF` and a lazy-deletion stale check; because `Math.max` is monotonically non-decreasing, the first time `(m - 1, n - 1)` is **polled** from the heap, its `diff` is guaranteed optimal.

---

## Problem Statement
Given an $m \times n$ integer grid `heights` where `heights[r][c]` denotes the elevation of cell `(r, c)`, find a 4-directional path (up, down, left, right) from the top-left cell `(0, 0)` to the bottom-right cell `(m - 1, n - 1)` that minimizes the path's **effort**.

A path's **effort** is defined as the **maximum absolute elevation difference** between any two consecutive cells along that route. Return the minimum possible effort needed to reach `(m - 1, n - 1)`.

### Examples
- **Input:** `heights = [[1, 2, 2], [3, 8, 2], [5, 3, 5]]`
  - **Output:** `2`
  - **Explanation:** Following `1 -> 3 -> 5 -> 3 -> 5` keeps every consecutive step difference at most `2`, beating `1 -> 2 -> 2 -> 2 -> 5` (which has a jump of `3`).
- **Input:** `heights = [[1, 2, 3], [3, 8, 4], [5, 3, 5]]`
  - **Output:** `1`
  - **Explanation:** Following `1 -> 2 -> 3 -> 4 -> 5` has consecutive step differences of at most `1`.
- **Input:** `heights = [[1, 2, 1, 1, 1], [1, 2, 1, 2, 1], [1, 2, 1, 2, 1], [1, 2, 1, 2, 1], [1, 1, 1, 2, 1]]`
  - **Output:** `0`
  - **Explanation:** A connected path of `1`s links `(0, 0)` to `(4, 4)` with zero height change.

### Constraints
- `m == heights.length`, `n == heights[i].length`
- $1 \le m, n \le 100$
- $1 \le \text{heights}[i][j] \le 10^6$

---

## Key Takeaways
- **Trigger / Signal:** Minimize the **maximum** edge weight (bottleneck / minimax cost) along a path between source and destination on a grid or weighted graph.
- **Core Insight (1-liner):** Dijkstra only requires **path-cost monotonicity** (extending a path never reduces its cost), not addition—since $\max(\text{diff}, w) \ge \text{diff}$ for $w \ge 0$, standard min-heap Dijkstra directly finds the minimax bottleneck.
- **Trap / Edge Case:**
  1. **Early-exit timing (`poll()` vs. discovery):** Unlike unweighted BFS (Binary Maze), you **cannot** return immediately when `(m - 1, n - 1)` is first *discovered* inside the neighbor loop—a longer-hop path discovered later may have a strictly smaller bottleneck. Only return when `(m - 1, n - 1)` is **polled** from the min-heap.
  2. **No overflow risk here:** Because `Math.max` never sums weights and $\text{heights}[i][j] \le 10^6$, max effort is $\le 10^6 - 1$, so `int` is completely safe (no `long` needed).
  3. **Single-cell grid ($1 \times 1$):** Handled automatically—`(0, 0)` starts at `diff = 0` and immediately satisfies `row == m - 1 && col == n - 1` on its first poll.

---

## Step-by-Step Explanation
1. **Initialize State & Sentinel Matrix:** Read grid dimensions `m` and `n`. Allocate `dist[m][n]` (storing the minimum effort found so far to reach each cell), fill every cell with `INF` (`Integer.MAX_VALUE`), and set `dist[0][0] = 0`.
2. **Seed the Min-Heap:** Create a `PriorityQueue<Cell>` ordered ascending by `diff` using `Integer.compare` and offer the starting state `Cell(0, 0, 0)`.
3. **Pop Minimum-Effort Frontier State:** While the heap is non-empty, poll the cell `(diff, row, col)` with the smallest bottleneck effort discovered so far.
4. **Check Optimal Termination & Stale Entries:**
   - If `(row, col)` is `(m - 1, n - 1)`, return `diff` immediately—because the heap extracts states in non-decreasing order of `diff`, no remaining path in the heap can beat it.
   - If `diff > dist[row][col]`, skip this outdated lazy-deletion entry so we do not redundantly re-explore its neighbors.
5. **Relax 4 Orthogonal Neighbors:** For each valid neighbor `(nextRow, nextCol)`, compute the candidate path effort as `newEffort = Math.max(Math.abs(heights[row][col] - heights[nextRow][nextCol]), diff)`. If `newEffort < dist[nextRow][nextCol]`, record `dist[nextRow][nextCol] = newEffort` and offer `Cell(newEffort, nextRow, nextCol)` to the heap.
6. **Return Result:** Every cell in a rectangular 4-connected grid is reachable from `(0, 0)`, so the `while` loop always returns at Step 4; `return dist[m - 1][n - 1]` serves as a clean fallback.

---

## Time & Space Complexity
- **Time Complexity:** `O(M * N * log(M * N))`
  - **Derivation:** Treating each cell as a vertex ($V = M \cdot N$) with at most 4 incident edges ($E \le 4MN$), initializing `dist[][]` takes `O(MN)`. Each cell's edges are scanned at most once (with the stale-entry check), producing at most `O(E) = O(MN)` heap pushes and pops. Each heap operation takes `O(log E) = O(log(4MN)) = O(log(MN))`, yielding `O(MN log(MN))`.
  - **Complexity Pitfalls:**
    - **Confusing with Binary Search + BFS (`O(MN log(Delta H))`):** Binary search over the height difference range `[0, maxH - minH]` takes `O(MN log(10^6))` (~20 full traversals). For small grids with huge height ranges, Dijkstra (`log(MN)`) is faster; for huge grids with tiny height ranges, Binary Search + BFS can outperform Dijkstra's heap overhead.
    - **Forgetting stale-entry guard on general graphs:** On a 4-connected grid, omitting `if (diff > dist[row][col]) continue;` still stays `O(MN log(MN))` asymptotically because max degree is constant (`4`), but it wastes work on stale pops—and on general high-degree graphs, omitting it degrades worst-case time to `O(V * E)`.
- **Space Complexity:** `O(M * N)`
  - **Derivation:** `dist[m][n]` uses `O(MN)` space, and the lazy-deletion `PriorityQueue` stores at most `O(E) = O(4MN) = O(MN)` entries.
  - **Complexity Pitfalls:**
    - **Underestimating heap duplicates:** Because Java's `PriorityQueue` has no `decreaseKey`, a cell can have up to 4 active entries in the heap simultaneously (one per neighbor relaxation), though bounded degree keeps total heap space `O(MN)`.

---

## Optimizations & Caveats
- **Early Exit on Destination `poll()` (`if (row == m - 1 && col == n - 1) return diff;`):**
  - **What it saves:** Terminates Dijkstra as soon as the target's minimum effort is finalized, skipping all remaining cells whose required effort exceeds the optimal answer.
  - **Why it works mathematically:** Because `Math.max(diff, edgeWeight) >= diff` is monotonically non-decreasing, the min-heap guarantees that no unpopped path can ever yield a smaller effort than the currently popped `diff`. Thus the very first pop of `(m - 1, n - 1)` is guaranteed both non-stale and globally optimal.
  - **When it breaks (Caveat):** Never move this check into the neighbor discovery loop (before `pq.offer(...)`). A high-effort direct edge can discover `(m - 1, n - 1)` before a lower-effort detour reaches it—breaking optimality.

---

## Annotated Final Java Code

```java
class Solution {

    // Immutable min-heap state: `diff` is the max single-step height jump along the path to (row, col)
    private record Cell(int diff, int row, int col) {}

    // `static final` enforces true class constants; INF represents an unreached cell
    // No `long` needed here: Math.max never sums weights, so max effort <= max(heights) - min(heights) < 10^6
    private static final int INF = Integer.MAX_VALUE;
    private static final int[] ROW_DIR = {0, 0, 1, -1};
    private static final int[] COL_DIR = {1, -1, 0, 0};

    public int minimumEffortPath(int[][] heights) {
        int m = heights.length;
        int n = heights[0].length;

        // dist[r][c] stores the minimum bottleneck effort known so far to reach (r, c)
        // Kept named `dist` for cross-problem Dijkstra template consistency (O(M * N) space)
        int[][] dist = new int[m][n];
        for (int[] arr : dist) {
            Arrays.fill(arr, INF);
        }
        dist[0][0] = 0;

        // Min-heap ordered by smallest bottleneck effort; Integer.compare avoids subtraction overflow
        // Heap holds at most O(E) = O(4 * M * N) = O(M * N) entries -> O(log(M * N)) per op
        PriorityQueue<Cell> pq = new PriorityQueue<>((x, y) -> Integer.compare(x.diff(), y.diff()));
        pq.offer(new Cell(0, 0, 0));

        while (!pq.isEmpty()) {
            Cell cell = pq.poll();
            int diff = cell.diff();
            int row = cell.row();
            int col = cell.col();

            // Early exit MUST happen on poll(), NOT on neighbor discovery:
            // Min-heap + non-decreasing Math.max guarantees the first pop of destination is globally optimal
            // Also cleanly handles the 1x1 grid edge case (returns 0 on first pop)
            if (row == m - 1 && col == n - 1) return diff;

            // Lazy-deletion stale guard: Java's PriorityQueue lacks decreaseKey, so older higher-effort
            // entries for (row, col) may still be in the heap; discard them to avoid redundant neighbor scans
            if (diff > dist[row][col]) continue;

            for (int i = 0; i < 4; i++) {
                int nextRow = row + ROW_DIR[i];
                int nextCol = col + COL_DIR[i];

                if (isValid(nextRow, nextCol, m, n)) {
                    // Core minimax relaxation: path effort is the worst single step taken so far, not a sum
                    // Since Math.max(step, diff) >= diff, Dijkstra's greedy monotonicity invariant holds
                    int newEffort = Math.max(Math.abs(heights[row][col] - heights[nextRow][nextCol]), diff);

                    // Strict `<` prevents re-queueing ties and guarantees finite termination
                    if (newEffort < dist[nextRow][nextCol]) {
                        dist[nextRow][nextCol] = newEffort;
                        pq.offer(new Cell(newEffort, nextRow, nextCol));
                    }
                }
            }
        }

        // Defensive fallback (unreachable for valid non-empty grids since all cells are 4-connected)
        return dist[m - 1][n - 1];
    }

    // Coordinates grouped together, bounds grouped together to prevent argument-swap bugs
    private boolean isValid(int row, int col, int rows, int cols) {
        return row >= 0 && row < rows && col >= 0 && col < cols;
    }
}
```

---

## Tiered Follow-Ups (To Solve Later)
- **Easy:** *Solve this **without a `PriorityQueue`** using **Binary Search on the Answer** (`[0, maxHeight - minHeight]`) paired with BFS/DFS.* Compare its time complexity $O(MN \log(\Delta H))$ against Dijkstra's $O(MN \log(MN))$—under what grid/height distributions does Binary Search beat Dijkstra, and when does Dijkstra win?
- **Medium:** *Suppose you have a grappling hook that lets you **ignore the height difference (effort = `0`) on at most $k$ moves** along your path.* Why does a 2D `dist[m][n]` array fail here, how do you expand the Dijkstra state and relaxation table, and what is the resulting Time and Space complexity?
- **Hard:** *Suppose you must answer **$Q$ queries** ($Q \le 10^5$) on the **same static `heights` grid**, where each query asks for the minimum effort between an arbitrary `(sr, sc)` and `(dr, dc)`.* Rerunning Dijkstra per query is too slow—why is the minimax path between *any* two cells guaranteed to lie on the grid's **Minimum Spanning Tree (MST)**, and how can you preprocess the grid once (Kruskal's + Binary Lifting / LCA max-edge query) to answer each query in $O(\log(MN))$?