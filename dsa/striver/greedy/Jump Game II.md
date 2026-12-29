# 45. Jump Game II

- **Link:** [LeetCode 45 — Jump Game II](https://leetcode.com/problems/jump-game-ii/)
- **Target:** SDE-2 / SDE-3
- **Pattern:** Greedy
- **Sub-pattern:** Implicit BFS / Level-by-Level Frontier Expansion
- **Complexity:** `Time: O(N)` | `Space: O(1)`

## Quick-Brush Revision Note
Treat each jump as expanding an implicit BFS level represented by the inclusive window `[left, right]` of indices reachable in `jumps` steps. Scan every index `i` in `[left, right]` to compute `farthest = max(i + nums[i])`, then advance to the next level (`left = right + 1`, `right = farthest`) and increment `jumps`. Stop as soon as `right >= nums.length - 1`.

---

## Problem Statement
You are given a **0-indexed** array of integers `nums` of length `n`. You are initially positioned at `nums[0]`.

Each element `nums[i]` represents the maximum length of a forward jump from index `i`. In other words, if you are at `nums[i]`, you can jump to any `nums[i + j]` where:
- `0 <= j <= nums[i]` and
- `i + j < n`

Return the **minimum number of jumps** to reach `nums[n - 1]`. The test cases are generated such that you can reach `nums[n - 1]`.

### Examples
- **Input:** `nums = [2, 3, 1, 1, 4]`
  - **Output:** `2`
  - **Explanation:** The minimum number of jumps to reach the last index is `2`. Jump `1` step from index `0` to `1`, then `3` steps to the last index.
- **Input:** `nums = [2, 3, 0, 1, 4]`
  - **Output:** `2`
  - **Explanation:** Jump `1` step from index `0` to `1`, then `3` steps to the last index.

### Constraints
- `1 <= nums.length <= 10^4`
- `0 <= nums[i] <= 1000`
- It is guaranteed that you can reach `nums[n - 1]`.

---

## Key Takeaways
- **Trigger / Signal:** Minimum number of unweighted steps/jumps across a 1D array where each position unlocks a contiguous forward range `[i, i + nums[i]]`.
- **Core Insight (1-liner):** Because all jumps have equal unit cost (`1`), the indices reachable in exactly `k` jumps form a contiguous BFS layer `[left, right]`, and the farthest index reachable in `k + 1` jumps is simply `max(i + nums[i])` across that layer.
- **Trap / Edge Case:** If reachability is *not* guaranteed (common interview twist), `farthest <= right` causes an **infinite loop** because `left = right + 1 > farthest` skips the inner loop and resets `right = 0`; also, never mistake the nested `while`/`for` structure for `O(N^2)`—each index is visited at most once.

---

## Step-by-Step Explanation
1. **Window Initialization:** Set `left = 0`, `right = 0`, and `jumps = 0`. This represents BFS level `0`: with `0` jumps, only index `0` is reachable. If `nums.length == 1`, `right < nums.length - 1` is immediately `false` and `0` is returned.
2. **Level-by-Level Greedy Expansion:** While `right < nums.length - 1` (the last index is not yet in our current reachable frontier):
   - Initialize `farthest = 0` to track the maximum index reachable with one additional jump from anywhere in `[left, right]`.
   - Scan `i` from `left` to `right` inclusive and update `farthest = Math.max(farthest, i + nums[i])`.
   - Advance the window to the strictly disjoint next BFS layer: `left = right + 1`, `right = farthest`, and increment `jumps++`.
3. **Termination:** Once `right >= nums.length - 1`, the final index lies inside the current reachable frontier—exit the `while` loop and return `jumps`.

---

## Time & Space Complexity
- **Time Complexity:** `O(N)` where `N = nums.length`
  - **Derivation:** Even though there is a `for` loop inside a `while` loop, `left` strictly advances to `right + 1` on every outer iteration. The windows `[left, right]` partition `[0, N - 2]` into disjoint ranges, so every index is inspected at most once across the entire run.
  - **Complexity Pitfalls:** Using standard bottom-up DP (`dp[i] = 1 + min(dp[j])` for `j` in `[i + 1, i + nums[i]]`) degrades runtime to `O(N * max(nums[i]))` (up to `O(N^2)`). Similarly, building an explicit graph and running BFS with a queue adds `O(N^2)` edge relaxations if you don't prune visited ranges.
- **Space Complexity:** `O(1)`
  - **Derivation:** Only four primitive `int` variables (`left`, `right`, `jumps`, `farthest`) plus the loop index `i` are allocated.
  - **Complexity Pitfalls:** Using an explicit `Queue<Integer>` + `boolean[] visited` for BFS or a `dp[]` array consumes `O(N)` auxiliary space unnecessarily because each BFS layer is a contiguous interval representable by just two endpoints `[left, right]`.

---

## Optimizations & Caveats
- **Early Exit Inside Level Scan:** Adding `if (farthest >= nums.length - 1) return jumps + 1;` inside the `for` loop avoids scanning the remaining elements of the current `[left, right]` window once the end is already reachable.
- **Unreachable-End Guard (When Constraint Is Relaxed):** Under LC 45, reaching `n - 1` is guaranteed. If an interviewer removes that guarantee, check `if (farthest <= right) return -1;` right after the `for` loop (and initialize `farthest = right`) to prevent an infinite loop on inputs like `[1, 0, 2]`.
- **Single-Loop Equivalent:** An alternative `O(N)` / `O(1)` formulation runs a single `for (int i = 0; i < nums.length - 1; i++)` tracking `currentEnd` and `farthest`, incrementing `jumps` whenever `i == currentEnd`. Both have identical complexity; the `[left, right]` window version is often cleaner to reason about and less prone to off-by-one bugs at `i == nums.length - 1`.

---

## Annotated Final Java Code

```java
class Solution {
    public int jump(int[] nums) {
        // [left, right] represents the contiguous BFS layer of indices reachable
        // in exactly `jumps` steps. Starts at [0, 0] with 0 jumps.
        // If nums.length == 1, the while condition is immediately false and returns 0.
        int left = 0, right = 0, jumps = 0;

        // Loop until the reachable frontier covers or passes the last index.
        // Checking `right < nums.length - 1` guarantees `i` in the inner loop
        // never goes out of bounds, even if a previous jump overshot the array.
        while (right < nums.length - 1) {
            int farthest = 0;

            // Amortized O(N) total across all iterations: because `left` jumps to
            // `right + 1`, consecutive windows are strictly disjoint and each index
            // in [0, N - 2] is visited at most once.
            for (int i = left; i <= right; i++) {
                // Greedy choice: maximize the right boundary of the next BFS layer.
                farthest = Math.max(farthest, i + nums[i]);
            }

            // Note: under LC 45, reachability is guaranteed (so farthest > right).
            // If reachability were not guaranteed, add: if (farthest <= right) return -1;
            left = right + 1;
            right = farthest;
            jumps++;
        }

        return jumps;
    }
}
```

---

## Tiered Follow-Ups (To Solve Later)
- **Easy (Unreachable Target):** What if reachability to `nums[n - 1]` is not guaranteed and you must return `-1` if impossible? Trace exactly how the current `while` loop enters an infinite loop on `[1, 0, 2]`, and show the one-line fix.
- **Medium (Path Reconstruction):** Instead of returning only the minimum number of jumps, return one valid sequence of indices `[0, ..., n - 1]` achieving that minimum jump count. Can you reconstruct it in `O(N)` time, and what auxiliary space is required?
- **Hard (Minimum-Cost Jumps — Monotonic Deque / DP):** Suppose each index `i` has a landing cost `cost[i]` and you want to minimize total cost to reach `n - 1` (either with a fixed max jump `k` or variable max jump `nums[i]`). Why does greedy BFS-level windowing fail once jumps have non-uniform costs, and how do you optimize DP transitions using a Monotonic Deque (for fixed `k`) or Segment Tree / Min-Heap (for variable `nums[i]`)?