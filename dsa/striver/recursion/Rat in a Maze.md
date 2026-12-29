# GFG: Rat in a Maze

- **Link:** [GeeksforGeeks - Rat in a Maze](https://www.geeksforgeeks.org/problems/rat-in-a-maze-problem/1)
- **Target:** SDE-2 / SDE-3
- **Pattern:** Recursion & Backtracking
- **Sub-pattern:** Grid DFS Path Enumeration (Lexicographical Direction Ordering)
- **Complexity:** `Time: O(N^2 * 3^(N^2))` | `Space: O(N^2)` auxiliary (`O(P * N^2)` including output)

## Quick-Brush Revision Note
Run DFS backtracking from `(0, 0)` to `(N - 1, N - 1)` using a `visited[N][N]` matrix to prevent cycles and a `StringBuilder` to track the current move sequence. Iterate directions in strict alphabetical order (`D`, `L`, `R`, `U`) so valid paths are naturally emitted in lexicographically increasing order without a final sort. Mark `visited[row][col] = true` on entry, restore it to `false` on backtrack, and short-circuit immediately if `maze[0][0] == 0` or `maze[N - 1][N - 1] == 0`.

---

## Problem Statement
Consider a rat placed at position `(0, 0)` in an `N x N` square matrix `maze[][]`. The rat's goal is to reach the destination at position `(N - 1, N - 1)`. The rat can move in four possible directions: **Up (`U`)**, **Down (`D`)**, **Left (`L`)**, and **Right (`R`)**.

- `1` represents an open cell through which the rat can move.
- `0` represents a blocked cell that cannot be traversed.

Return all valid paths as strings consisting of `'U'`, `'D'`, `'L'`, and `'R'`, representing the sequence of moves taken by the rat. No cell can be visited more than once in the same path.

**Note:** Return the paths in **lexicographically increasing order**. If no valid path exists, return an empty list.

### Examples
- **Input:** `maze[][] = [[1, 0, 0, 0], [1, 1, 0, 1], [1, 1, 0, 0], [0, 1, 1, 1]]`
  - **Output:** `["DDRDRR", "DRDDRR"]`
  - **Explanation:** The rat can reach `(3, 3)` from `(0, 0)` via two valid paths, returned in lexicographical order.
- **Input:** `maze[][] = [[1, 0], [1, 0]]`
  - **Output:** `[]`
  - **Explanation:** No path exists because the destination cell `(1, 1)` is blocked.

### Constraints
- `2 <= maze.size() <= 5`
- `0 <= maze[i][j] <= 1`
- `maze[i].size() == maze.size()`

---

## Key Takeaways
- **Trigger / Signal:** "Return *all valid paths*" on a tiny grid (`N <= 5`) with no cell revisits signals exhaustive DFS backtracking rather than BFS or DP.
- **Core Insight (1-liner):** Exploring directions in alphabetical order (`D < L < R < U`) guarantees lexicographically sorted output directly from the DFS traversal order, eliminating any post-processing sort.
- **Trap / Edge Case:**
  1. **Blocked start or destination:** If `maze[0][0] == 0` or `maze[N - 1][N - 1] == 0`, return an empty list upfront—otherwise DFS from `(0, 0)` would still step out of a blocked origin because `isValid` is only checked on neighbors.
  2. **Forgetting to unmark `visited[row][col]`:** Leaving `visited[row][col] = true` after returning from a branch turns backtracking into a standard graph DFS, silently missing all alternative paths that share that cell.
  3. **Branching factor misconception:** Checking 4 directions doesn't mean branching factor 4—since you can never step back into the parent cell you just came from, the tight branching factor is **3**, not 4.

---

## Step-by-Step Explanation
1. **Upfront Guards & State Setup:**
   - Define `ROW_DIR`, `COL_DIR`, and `DIR_SYM` aligned in lexicographical order: `D (+1, 0)`, `L (0, -1)`, `R (0, +1)`, `U (-1, 0)`.
   - Guard impossible boards immediately: `if (maze[0][0] == 0 || maze[N - 1][N - 1] == 0) return ans;`.
   - Allocate `boolean[][] visited = new boolean[N][N]` and launch `moveAhead(0, 0, maze, new StringBuilder(), ans, N, visited)`.
2. **DFS Backtracking (`moveAhead`):**
   - **Base case:** If `row == N - 1 && col == N - 1`, snapshot `path.toString()` into `ans` and return.
   - **Mark active cell:** Set `visited[row][col] = true` before looping over neighbors so no deeper call can revisit `(row, col)`.
   - **Explore 4 directions:** For each neighbor `(nRow, nCol)` that is in bounds, unvisited, and open (`maze[nRow][nCol] == 1`):
     - **Choose:** `path.append(DIR_SYM[i])`
     - **Explore:** `moveAhead(nRow, nCol, ...)`
     - **Unchoose:** `path.deleteCharAt(path.length() - 1)`
   - **Unmark active cell:** Reset `visited[row][col] = false` before returning so other branches can traverse this cell.
3. **Result Return:**
   - Return `ans`, which is already in lexicographically increasing order.

---

## Time & Space Complexity
- **Time Complexity:** `O(3^(N^2))` recursive calls, or **`O(N^2 * 3^(N^2))`** including leaf string copies.
  - **Derivation (Recursion Tree Model):**
    $$\text{Total work} \approx (\text{branching factor})^{\text{max depth}} \times (\text{work at each leaf})$$
    1. **Max Depth = `N^2`:** An `N x N` grid has `N^2` cells. Because `visited[row][col]` forbids revisiting any cell on the current path, the longest simple path snakes through every cell at most once—giving max recursion depth `N^2 - 1` (`O(N^2)`).
    2. **Branching Factor = `3` (not `4`):** Although the loop inspects 4 directions, you always arrived at `(row, col)` from an adjacent parent cell that is already marked `visited = true` (and the start cell `(0, 0)` only has 2 in-bounds neighbors). That leaves **at most 3** unvisited directions to recurse into from any cell, capping recursive calls at `O(3^(N^2))`.
    3. **Work at Each Leaf = `O(N^2)`:** Reaching `(N - 1, N - 1)` calls `path.toString()`, which allocates and copies up to `N^2 - 1` characters into a new `String`. Multiplying leaves by leaf work yields `O(N^2 * 3^(N^2))`.
  - **Complexity Pitfalls:** Stating `O(4^(N^2))` (the loose bound that ignores parent-cell exclusion—note GFG lists this looser bound) or omitting the `O(N^2)` string-copy cost at each valid leaf.
- **Space Complexity:** `O(N^2)` auxiliary (`O(P * N^2)` including output `ans`, where `P` is the number of valid paths).
  - **Derivation:** `visited[N][N]` takes `O(N^2)`, the recursion call stack reaches depth at most `N^2`, and `StringBuilder path` grows to at most `N^2 - 1` characters.
  - **Complexity Pitfalls:** Conflating auxiliary recursion/visited space with output list storage, or thinking in-place mutation (`maze[r][c] = 0`) drops auxiliary space to `O(1)` (it stays `O(N^2)` because of the recursion call stack and `path`).

---

## Optimizations & Caveats
- **Zero-Sort Lexicographical Ordering:** Ordering `DIR_SYM` as `{'D', 'L', 'R', 'U'}` avoids a post-DFS `Collections.sort(ans)` pass.
- **Start/End Fast-Fail Pruning:** Checking `maze[0][0] == 0 || maze[N - 1][N - 1] == 0` avoids allocating `visited` and running any DFS when no path can possibly exist.
- **Non-Mutating vs. In-Place Trade-off:** Using a dedicated `visited[][]` keeps caller input `maze` untouched (safer default for production/interviews). If in-place mutation is explicitly allowed, toggling `maze[row][col]` between `0` and `1` saves the `visited` allocation while keeping `O(N^2)` auxiliary stack space.
- **Optional Polish (SDE-3 Notes):** In a live interview, you can guard `maze == null || maze.length == 0`, omit redundant parameter `N` (read `maze.length`), and pre-size `new StringBuilder(N * N)` or use a fixed `char[N * N]` buffer with a `depth` index to avoid `StringBuilder` resizing.

---

## Annotated Final Java Code

```java
class Solution {

  // Directions ordered strictly alphabetically ('D' < 'L' < 'R' < 'U') so DFS naturally
  // discovers and appends paths in lexicographically increasing order without sorting.
  private static final int[] ROW_DIR = {1, 0, 0, -1};
  private static final int[] COL_DIR = {0, -1, 1, 0};
  private static final char[] DIR_SYM = {'D', 'L', 'R', 'U'};

  public ArrayList<String> ratInMaze(int[][] maze) {
    int N = maze.length;
    ArrayList<String> ans = new ArrayList<>();

    // Upfront guard: if start or destination is blocked, no valid path can exist.
    // Checking maze[0][0] here is critical because moveAhead only validates neighbors.
    if (maze[0][0] == 0 || maze[N - 1][N - 1] == 0) return ans;

    // Separate visited matrix preserves the caller's `maze` without in-place mutation (O(N^2) space).
    boolean[][] visited = new boolean[N][N];

    moveAhead(0, 0, maze, new StringBuilder(), ans, N, visited);

    return ans;
  }

  private void moveAhead(int row, int col, int[][] maze, StringBuilder path, ArrayList<String> ans, int N, boolean[][] visited) {
    // Base case: reached destination; snapshot current StringBuilder into a new String (O(N^2) copy).
    if (row == N - 1 && col == N - 1) {
      ans.add(path.toString());
      return;
    }

    // Mark cell visited before branching so the active path cannot form a cycle
    // (also caps branching factor at 3 since we can never step back into the parent cell).
    visited[row][col] = true;

    for (int i = 0; i < 4; i++) {
      int nRow = row + ROW_DIR[i];
      int nCol = col + COL_DIR[i];

      if (isValid(nRow, nCol, N) && !visited[nRow][nCol] && maze[nRow][nCol] == 1) {
        path.append(DIR_SYM[i]);                           // Choose move
        moveAhead(nRow, nCol, maze, path, ans, N, visited); // Explore deeper (max depth N^2)
        path.deleteCharAt(path.length() - 1);              // Unchoose move
      }
    }

    // Backtrack: unmark cell so other distinct paths are free to traverse (row, col).
    visited[row][col] = false;
  }

  private boolean isValid(int row, int col, int N) {
    return row >= 0 && row < N && col >= 0 && col < N;
  }
}
```

---

## Tiered Follow-Ups (To Solve Later)
- **Easy — Lexicographically Smallest Shortest Path:** Instead of returning *all* paths, return only the **shortest path** from `(0, 0)` to `(N - 1, N - 1)` (breaking ties lexicographically) on a grid up to `N = 1000`. Why does DFS backtracking blow up here, and how does BFS with `D, L, R, U` ordering (or reverse BFS + greedy walk) solve it in `O(N^2)`?
- **Medium — Shortest Path with `k` Wall Breaks:** The rat can now break through **at most `k`** blocked cells (`0`) on its way to `(N - 1, N - 1)`. How do you expand the state from 2D `(row, col)` to 3D `(row, col, remainingBreaks)` (or prune via `bestRemaining[row][col]`), and what is the resulting time/space complexity?
- **Hard — Collect All Cheese Cells (`K <= 12`):** The maze now contains up to `K` cheese cells that must all be collected before reaching `(N - 1, N - 1)`, and cells *may* be revisited. Why does a plain `visited[row][col]` matrix fail, and how do you combine BFS with a bitmask state `(row, col, collectedMask)` in `O(N^2 * 2^K)`?