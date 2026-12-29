# Shortest Distance in a Binary Maze (GFG)

- **Target:** SDE-3
- **Pattern:** Shortest Path
- **Sub-pattern:** Unweighted Grid BFS (Dijkstra with Uniform Unit Weight)
- **Complexity:** `Time: O(M * N)` | `Space: O(M * N)`

## Quick-Brush Revision Note
Run breadth-first search from `src` across 4-directional traversable (`1`) cells using a FIFO `ArrayDeque` and `dist[][]` initialized to `INF`. Because all step weights equal `1`, BFS expands in non-decreasing distance order—returning `distance + 1` as soon as `dest` is discovered on a valid relaxation without needing a min-heap or stale-entry checks.

---

## Problem Statement
Given a binary matrix `mat[][]` containing values `0` and `1`, and a source cell `src[]` and destination cell `dest[]`, find the minimum number of steps required to reach the destination cell from the source cell. From any cell, you can move to its adjacent cells in the up, down, left, and right directions.
- `1` represents a traversable cell.
- `0` represents a blocked cell that cannot be visited.
- If the destination cannot be reached from the source, return `-1`.

### Examples
- **Input:** `mat[][] = [[1, 1, 1, 1], [1, 1, 0, 1], [1, 1, 1, 1], [1, 1, 0, 0], [1, 0, 0, 1]]`, `src[] = [0, 1]`, `dest[] = [2, 2]`
  - **Output:** `3`
  - **Explanation:** From `(0, 1)`, the minimum number of steps to reach `(2, 2)` is `3` (e.g., `(0, 1) -> (0, 2) -> (1, 2)` or `(0, 1) -> (1, 1) -> (2, 1) -> (2, 2)`).
- **Input:** `mat[][] = [[1, 1, 1, 1, 1], [1, 1, 1, 1, 1], [1, 1, 1, 1, 0], [1, 0, 1, 0, 1]]`, `src[] = [0, 0]`, `dest[] = [3, 4]`
  - **Output:** `-1`
  - **Explanation:** From `(0, 0)`, the destination `(3, 4)` cannot be reached because all possible paths are blocked by `0` cells, so no valid route exists.

### Constraints
- $1 \le \text{mat.size()}, \text{mat}[i].\text{size()} \le 500$
- $0 \le \text{mat}[i][j] \le 1$
- The source and destination cells are always inside the given matrix.

---

## Key Takeaways
- **Trigger / Signal:** Shortest path (minimum steps) on a 2D grid with uniform step cost (`1`) and blocked/open cells.
- **Core Insight (1-liner):** Unit edge weights make Dijkstra's min-heap redundant—a FIFO `ArrayDeque` naturally processes cells in non-decreasing distance order, so the first valid improvement to a cell is always optimal.
- **Trap / Edge Case:**
  1. **Using a `PriorityQueue` unnecessarily:** Adds a $\log(MN)$ factor and heap allocation overhead when uniform unit weights already give monotonic distance order via FIFO queue.
  2. **Blocked endpoints or `src == dest`:** Always check `mat[src] == 0 || mat[dest] == 0` (return `-1`) and `src` equal to `dest` (return `0`) before allocating `dist[][]`.

---

## Time & Space Complexity
- **Time Complexity:** `O(M * N)`
  - **Derivation:** Initializing the `M x N` `dist` matrix takes `O(M * N)`. Each traversable cell has shortest distance at most `1` greater than its predecessor, so once `dist[nextRow][nextCol]` is set on first discovery, no later path can achieve a strictly smaller step count (`distance + 1 < dist[nextRow][nextCol]` is false afterward). Each cell is enqueued and dequeued at most once, performing `O(1)` work across 4 neighbors.
  - **Complexity Pitfalls:**
    - **Claiming `O(M * N * log(M * N))`:** Only applies if you use a `PriorityQueue` instead of a FIFO `ArrayDeque` for uniform unit-weight steps.
    - **Overcounting neighbor checks:** Checking 4 neighbors per popped cell is `4 * O(M * N) = O(M * N)`, not quadratic in grid size.
- **Space Complexity:** `O(M * N)`
  - **Derivation:** The `dist` matrix uses `O(M * N)` space, and the queue can hold up to `O(M * N)` cells simultaneously.
  - **Complexity Pitfalls:**
    - **Assuming queue space is only `O(min(M, N))`:** In an unobstructed grid, the frontier is `O(M + N)`, but in a maze with obstacles/branching corridors, up to `Theta(M * N)` cells can share the same distance layer and sit in the queue at once.

---

## Optimizations & Caveats
- **Early Return on Destination Discovery:**
  - **What it saves:** Returns `distance + 1` immediately when a valid neighbor equals `dest` instead of queueing and draining the rest of the current and subsequent BFS layers.
  - **Why it works mathematically:** Because `ArrayDeque` processes nodes in non-decreasing order of `distance`, the first path that reaches `dest` via a valid step of length `distance + 1` is guaranteed to be a shortest path.
  - **When it breaks (Caveat):** Only safe when edge weights are non-negative and uniform (or in non-decreasing frontier order); if edge weights vary (0-1 BFS or general Dijkstra), a node reached earlier in traversal order can still have a larger total path cost than one discovered later via a cheaper path.

---

## Annotated Final Java Code

```java
class Solution {

  private record Cell(int distance, int row, int col) {}

  private static final int[] ROW_DIR = {0, 0, 1, -1};
  private static final int[] COL_DIR = {1, -1, 0, 0};

  private static final int INF = Integer.MAX_VALUE;

  public int shortestPath(int[][] mat, int[] src, int[] dest) {
    // Fast-fail if either source or destination cell is blocked
    if (mat[src[0]][src[1]] == 0 || mat[dest[0]][dest[1]] == 0)
      return -1;
    // Zero steps needed when source and destination are the same open cell
    if (src[0] == dest[0] && src[1] == dest[1])
      return 0;

    int m = mat.length;
    int n = mat[0].length;
    int[][] dist = new int[m][n];

    for (int[] arr : dist) {
      Arrays.fill(arr, INF);
    }
    dist[src[0]][src[1]] = 0;

    // FIFO ArrayDeque preserves non-decreasing distance order for uniform unit weights
    Queue<Cell> q = new ArrayDeque<>();
    q.offer(new Cell(0, src[0], src[1]));

    while (!q.isEmpty()) {
      Cell cell = q.poll();
      int distance = cell.distance();
      int row = cell.row();
      int col = cell.col();

      for (int i = 0; i < 4; i++) {
        int nextRow = row + ROW_DIR[i];
        int nextCol = col + COL_DIR[i];
        int nextDist = distance + 1;

        if (isValid(nextRow, nextCol, m, n) && mat[nextRow][nextCol] == 1 &&
            nextDist < dist[nextRow][nextCol]) {
          // Early exit: first valid arrival at dest gives the minimum step count
          if (dest[0] == nextRow && dest[1] == nextCol)
            return nextDist;
          dist[nextRow][nextCol] = nextDist;
          q.offer(new Cell(nextDist, nextRow, nextCol));
        }
      }
    }

    return -1;
  }

  private boolean isValid(int row, int col, int rows, int cols) {
    return row >= 0 && row < rows && col >= 0 && col < cols;
  }
}
```

---

## Tiered Follow-Ups (To Solve Later)
- **Easy:** *Suppose moving into a `1` cell costs `1`, and a new cell type `2` (a boost tile) costs **`0`** to enter.* Why does your FIFO `ArrayDeque` break here, and how can you still solve it in **$O(M \cdot N)$** using a `Deque` (`offerFirst` vs. `offerLast`) instead of falling back to an $O(MN \log(MN))$ `PriorityQueue`?
- **Medium:** *Suppose you are allowed to **smash through at most $k$ blocked (`0`) cells** along your path from `src` to `dest`.* Why does a 2D `dist[m][n]` array fail here, how do you expand the state/visited tracking, and what $O(1)$ shortcut can you apply when $k$ is large enough to cover the Manhattan distance between `src` and `dest`?
- **Hard:** *Suppose the grid scales to $10^4 \times 10^4$ (mostly open with sparse obstacles) under tight latency constraints, making single-direction expansion too slow.* How do you adapt this into **Bidirectional BFS** (expanding the smaller frontier at each step), and what subtle bug happens if you mix early-exit-on-discovery with unequal frontier levels?