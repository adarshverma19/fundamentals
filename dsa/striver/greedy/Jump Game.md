# 55. Jump Game

- **Link:** [LeetCode 55 — Jump Game](https://leetcode.com/problems/jump-game/)
- **Target:** SDE-2 / SDE-3
- **Pattern:** Greedy
- **Sub-pattern:** Reachability / Remaining-Fuel Sweep
- **Complexity:** `Time: O(N)` | `Space: O(1)`

## Quick-Brush Revision Note
Track the remaining jump fuel (`maxReach`, representing steps still available from the current index) as you scan left-to-right up to `nums.length - 2`. At each index, if `nums[i] == 0` and you have no carryover fuel (`maxReach < 1`), you are trapped and return `false`; otherwise, refuel to `Math.max(maxReach, nums[i])` and spend `1` unit of fuel to step to `i + 1`. Reaching the end of the loop proves the last index is reachable.

---

## Problem Statement
You are given an integer array `nums`. You are initially positioned at the array's **first index**, and each element in the array represents your maximum jump length at that position.

Return `true` if you can reach the last index, or `false` otherwise.

### Examples
- **Input:** `nums = [2, 3, 1, 1, 4]`
  - **Output:** `true`
  - **Explanation:** Jump `1` step from index `0` to `1`, then `3` steps to the last index.
- **Input:** `nums = [3, 2, 1, 0, 4]`
  - **Output:** `false`
  - **Explanation:** You will always arrive at index `3` no matter what. Its maximum jump length is `0`, which makes it impossible to reach the last index.

### Constraints
- `1 <= nums.length <= 10^4`
- `0 <= nums[i] <= 10^5`

---

## Key Takeaways
- **Trigger / Signal:** Variable-length forward jumps from index `0` asking only for **reachability** (boolean `true/false`) to the end, not the exact path or minimum jumps.
- **Core Insight (1-liner):** Because you can jump *any* distance in `[0, nums[i]]`, the set of reachable indices is always a contiguous prefix `[0, farthest]`—so tracking a single scalar (farthest index or remaining steps) captures the entire reachable frontier without DP or BFS.
- **Trap / Edge Case:** Single-element arrays like `[0]` must return `true` (you are already at the last index), and you must stop the loop at `nums.length - 2` because landing on a `0` at the final index `nums.length - 1` is a win, not a trap.

---

## Step-by-Step Explanation
1. **Base Guard & State Setup:** If `nums.length < 2`, return `true` immediately since index `0` is already the last index. Initialize `maxReach = 0` to represent the carryover jump fuel entering index `i`.
2. **Greedy Fuel Sweep (`i = 0` to `nums.length - 2`):**
   - **Stuck Check:** If `nums[i] == 0 && maxReach < 1`, neither the current cell nor any previous cell provides a step past index `i`—fail fast and return `false`.
   - **Refuel:** Otherwise, take the better of your carryover fuel and the jump available at index `i`: `maxReach = Math.max(maxReach, nums[i])`.
   - **Step Forward:** Decrement `maxReach--` to pay the `1`-step cost of moving from `i` to `i + 1`.
3. **Completion:** If the loop completes without stalling at any index `< nums.length - 1`, index `nums.length - 1` is guaranteed reachable—return `true`.

---

## Time & Space Complexity
- **Time Complexity:** `O(N)` where `N = nums.length`
  - **Derivation:** Single pass over at most `N - 1` elements with `O(1)` comparisons and arithmetic per iteration, exiting early on dead ends.
  - **Complexity Pitfalls:** Modeling this with Top-Down Memoization or Bottom-Up DP (`dp[i]` checking all `j` in `[i + 1, i + nums[i]]`) degrades runtime to `O(N^2)` in the worst case (e.g., `[N, N-1, ..., 1, 0, 1]`).
- **Space Complexity:** `O(1)`
  - **Derivation:** Only two primitive `int` variables (`maxReach` and loop index `i`) are allocated.
  - **Complexity Pitfalls:** Using BFS/DFS with a `visited[]` array or a `dp[]` table uses `O(N)` space unnecessarily when the contiguous-prefix invariant reduces state to a single integer.

---

## Optimizations & Caveats
- **Early-Exit on Guaranteed Win:** Adding `if (maxReach >= nums.length - 1 - i) return true;` right after refueling short-circuits immediately when the end is already within reach (e.g., `nums[0] = 10000` on length `10000` finishes in `O(1)` instead of scanning `9,999` elements).
- **Relative Fuel vs. Absolute Index Formulation:** Here `maxReach` acts as *relative remaining steps* (`farthestIndex - i`), which is why it decrements (`maxReach--`) every iteration. An equivalent alternative tracks the *absolute farthest index* (`farthest = Math.max(farthest, i + nums[i])`, failing when `i > farthest`). Both are `O(N)` / `O(1)`; in interviews, naming the relative counter `remainingSteps` or `fuel` prevents readers from confusing it with an absolute index.
- **When Greedy Breaks:** This `O(1)`-space invariant relies on being able to choose **any** jump length `<= nums[i]` (guaranteeing a contiguous reachable prefix). If jumps must be **exact** (`i + nums[i]` or `i - nums[i]`, as in Jump Game III), reachability is no longer contiguous and requires BFS/DFS.

---

## Annotated Final Java Code

```java
class Solution {
    public boolean canJump(int[] nums) {
        // Already at the last index (e.g., [0] must return true).
        if (nums.length < 2) return true;

        // Tracks carryover jump fuel (remaining steps available entering index i),
        // mathematically equivalent to (farthestReachableIndex - i).
        int maxReach = 0;

        // Loop only up to nums.length - 2: once we step onto nums.length - 1,
        // we have won regardless of whether nums[nums.length - 1] is 0.
        // Single linear pass: O(N) time, O(1) space.
        for (int i = 0; i < nums.length - 1; i++) {
            // Invariant: entering index i, maxReach >= 0.
            // If current cell offers 0 jump and we have no leftover fuel (maxReach == 0),
            // we cannot advance to i + 1 — fail fast.
            if (nums[i] == 0 && maxReach < 1) {
                return false;
            } else {
                // Greedy choice: keep whichever gives more remaining reach from index i,
                // either our carryover fuel or a fresh jump starting at i.
                maxReach = Math.max(maxReach, nums[i]);
            }

            // Spend 1 unit of fuel to move from index i to index i + 1.
            // Because we checked (nums[i] == 0 && maxReach < 1) above,
            // maxReach is guaranteed >= 1 before decrementing, so >= 0 after.
            maxReach--;
        }

        // Successfully stepped onto the last index without stalling.
        return true;
    }
}
```

---

## Tiered Follow-Ups (To Solve Later)
- **Easy (Minimum Jumps — Jump Game II):** Instead of just returning whether the end is reachable, return the minimum number of jumps required to reach `nums.length - 1` (or `-1` if unreachable) in `O(N)` time and `O(1)` space. How does your single-variable tracker evolve into tracking implicit BFS levels (`currentEnd`, `farthest`, `jumps`)?
- **Medium (Bidirectional Exact Jumps — Jump Game III):** You start at a given `start` index, and from index `i` you can jump **exactly** to `i + nums[i]` or `i - nums[i]` (within bounds). Return `true` if you can reach any index where `nums[idx] == 0`. Why does the `O(1)`-space greedy invariant break here, and how do you handle cycles without extra `O(N)` visited space if mutation is allowed?
- **Hard (Dynamic Updates — Online Reachability):** Suppose the array receives a stream of `Q` interleaved operations: `update(index, newVal)` and `canJump()`. How would you beat `O(N)` per `canJump()` query? *(Hint: characterize the exact structural condition that blocks reachability across a prefix `[0..k]`, and see what data structure maintains it in `O(log N)`.)*