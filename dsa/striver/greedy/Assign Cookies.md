# Assign Cookies (GFG / LC 455)

- **Link:** [GeeksforGeeks — Assign Cookies](https://www.geeksforgeeks.org/problems/assign-cookies/1)
- **Target:** SDE-2 / SDE-3
- **Pattern:** Greedy
- **Sub-pattern:** Sorting + Two-Pointer Matching
- **Complexity:** `Time: O(N log N + M log M)` | `Space: O(log N + log M)`

## Quick-Brush Revision Note
Sort both `greed` and `cookie` in ascending order, then advance two pointers to match the least greedy remaining child with the smallest cookie that satisfies them (`cookie[cookieIndex] >= greed[greedIndex]`). If a cookie is too small for the least greedy remaining child, it cannot satisfy any remaining child and is discarded. The loop terminates as soon as either all children are satisfied or all cookies are exhausted.

---

## Problem Statement
You are given two integer arrays `greed[]` and `cookie[]`. Each element `greed[i]` represents the minimum cookie size required to satisfy the `i`-th child, and each element `cookie[j]` represents the size of the `j`-th cookie.

Each child can be assigned **at most one** cookie, and each cookie can be assigned to **at most one** child. A child `i` is satisfied by cookie `j` if and only if `cookie[j] >= greed[i]`.

Return the maximum number of children that can be satisfied.

### Examples
- **Input:** `greed = [1, 10, 3]`, `cookie = [1, 2, 3]`
  - **Output:** `2`
  - **Explanation:** Assign cookie `1` to child with greed `1`, and cookie `3` to child with greed `3`. Cookie `2` cannot satisfy the child with greed `10`.
- **Input:** `greed = [10, 100]`, `cookie = [1, 2]`
  - **Output:** `0`
  - **Explanation:** No cookie is large enough to satisfy any child.

### Constraints
- `1 <= greed.length <= 10^5` (on LeetCode 455: `1 <= g.length <= 3 * 10^4`, `0 <= s.length <= 3 * 10^4`)
- `0 <= cookie.length <= 10^5`
- `1 <= greed[i], cookie[j] <= 10^9`

---

## Key Takeaways
- **Trigger / Signal:** Maximize the count of 1-to-1 pairings between a demand array and a supply array under a `>=` threshold condition where every matched item has equal unit value (`+1`).
- **Core Insight (1-liner):** Always satisfy the least greedy child with the smallest sufficient cookie—by an exchange argument, using any larger cookie can only hurt or match future pairings, never improve them.
- **Trap / Edge Case:** Calling `Arrays.sort` before checking for `null` or empty arrays causes an `NPE` or wastes `O(N log N)` sorting work when the other array is empty; also, Java's primitive `Arrays.sort` is `O(log N)` stack space, **not** `O(1)`.

---

## Step-by-Step Explanation
1. **Upfront Guard & Sorting:** Check if either `greed` or `cookie` is `null` or empty and immediately return `0` to avoid `NPE` and unnecessary sorting. Sort both `greed` and `cookie` in ascending order using `Arrays.sort`.
2. **Greedy Two-Pointer Sweep:** Maintain `greedIndex = 0`, `cookieIndex = 0`, and `count = 0`. At each step, compare `cookie[cookieIndex]` against `greed[greedIndex]`.
   - If `cookie[cookieIndex] >= greed[greedIndex]`, assign the cookie: increment `count`, `cookieIndex`, and `greedIndex`.
   - Otherwise, `cookie[cookieIndex]` is strictly smaller than the *minimum* remaining greed, so it cannot satisfy any remaining child—discard it by incrementing only `cookieIndex`.
3. **Termination:** Exit the loop as soon as `cookieIndex == cookie.length` (no cookies left) or `greedIndex == greed.length` (all children satisfied) and return `count`.

---

## Time & Space Complexity
- **Time Complexity:** `O(N log N + M log M)` where `N = greed.length` and `M = cookie.length`
  - **Derivation:** Sorting `greed` takes `O(N log N)` and sorting `cookie` takes `O(M log M)`. The subsequent two-pointer scan visits each element at most once, taking `O(N + M)`, which is dominated by sorting.
  - **Complexity Pitfalls:** Skipping the upfront empty check causes `O(N log N)` wasted sorting time when `cookie.length == 0` (or `O(M log M)` when `greed.length == 0`).
- **Space Complexity:** `O(log N + log M)` auxiliary space
  - **Derivation:** `Arrays.sort(int[])` in Java uses Dual-Pivot Quicksort, requiring `O(log N)` and `O(log M)` recursion stack space respectively (plus constant `O(1)` variables for pointers and `count`).
  - **Complexity Pitfalls:** Claiming `O(1)` space after `Arrays.sort` is inaccurate in MAANG interviews. Furthermore, if the caller forbids in-place input mutation, cloning both arrays bumps auxiliary space to `O(N + M)`.

---

## Optimizations & Caveats
- **Counting-Sort / Frequency-Array Optimization:** If `greed[i]` and `cookie[j]` are bounded by a small constant `K` (e.g., `[1, 1000]`), replace comparison sorting with frequency arrays of size `K + 1` and run the same two-pointer sweep over bucket indices to achieve `O(N + M + K)` time and `O(K)` space. Breaks when values span up to `10^9`.
- **In-Place Mutation Caveat:** `Arrays.sort` mutates caller-owned arrays directly. In production APIs or interviews where inputs must remain immutable, copy the arrays first (trading `O(N + M)` space for safety).
- **Redundant Counter Trade-off:** Since `greedIndex` increments if and only if a child is satisfied, `greedIndex` always equals `count`. Keeping an explicit `count` variable is a deliberate readability choice with zero runtime cost.

---

## Annotated Final Java Code

```java
import java.util.Arrays;

class Solution {
    public int maxChildren(int[] greed, int[] cookie) {
        // Guard against NPE and avoid paying O(N log N) / O(M log M) sorting cost
        // when either array is empty and no matches are possible.
        if (greed == null || cookie == null || greed.length == 0 || cookie.length == 0) {
            return 0;
        }

        // Dominant runtime cost: O(N log N + M log M) time, O(log N + log M) stack space
        // via Java's Dual-Pivot Quicksort. Mutates caller arrays in place.
        Arrays.sort(greed);
        Arrays.sort(cookie);

        // Two monotonic pointers scanning sorted supply (cookies) and demand (greed).
        int cookieIndex = 0;
        int greedIndex = 0;
        int count = 0;

        // Invariant: all indices < greedIndex are satisfied using the smallest possible
        // cookies; all indices < cookieIndex are either assigned or too small for greed[greedIndex].
        while (cookieIndex < cookie.length && greedIndex < greed.length) {
            if (cookie[cookieIndex] >= greed[greedIndex]) {
                // Exchange argument: pairing the smallest sufficient cookie with the least
                // greedy child preserves all larger cookies for greedier children.
                cookieIndex++;
                greedIndex++;
                count++;
            } else {
                // Since greed[] is sorted ascending, if cookie[cookieIndex] < greed[greedIndex],
                // it cannot satisfy any remaining child greed[k] (k >= greedIndex) — discard it.
                cookieIndex++;
            }
        }

        return count;
    }
}
```

---

## Tiered Follow-Ups (To Solve Later)
- **Easy (Immutability + Assignment Mapping):** You are not allowed to mutate `greed` or `cookie`, and instead of returning just the count, return the list of `(originalChildIndex, originalCookieIndex)` pairs for each satisfied child. How do you adapt the algorithm, and what happens to your time and space complexity?
- **Medium (Domain-Bounded Linear Time):** Suppose `N` and `M` can be up to `10^7`, but all values in `greed` and `cookie` are guaranteed to lie in `[1, 1000]`. Can you beat `O(N log N + M log M)` time? Walk through the exact data structure and pointer movement.
- **Hard (Boosted Cookies — Binary Search + Greedy):** You are also given `P` magic sugar packets. Each packet can be applied to a cookie to increase its size by `S` (at most one packet per cookie). Maximize the number of satisfied children. Why does a single greedy pass break here, and how do you solve it using Binary Search on the Answer + Greedy verification?