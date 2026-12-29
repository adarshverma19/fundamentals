# 60. Permutation Sequence

- **Link:** [LeetCode 60 - Permutation Sequence](https://leetcode.com/problems/permutation-sequence/)
- **Target:** SDE-2 / SDE-3
- **Pattern:** Combinatorics / Factorial Number System (Lehmer Code)
- **Sub-pattern:** Direct Block-Skipping (Tail-Recursive Reduction of Permutation Tree)
- **Complexity:** `Time: O(N^2)` | `Space: O(N)`

## Quick-Brush Revision Note
Convert `k` to 0-indexed (`k = k - 1`) and maintain a sorted list `numbers = [1..n]` alongside `fact = (n - 1)!`, which is the size of each top-level permutation block. At each step, pick and remove `numbers.remove(k / fact)` to lock in the next digit, then shrink the subproblem via `k %= fact` and `fact /= numbers.size()` until `numbers` is empty. This skips `O(N!)` backtracking completely and directly jumps to the `k`-th permutation in `O(N^2)` time.

---

## Problem Statement
The set `[1, 2, 3, ..., n]` contains a total of `n!` unique permutations.

By listing and labeling all of the permutations in order, we get the following sequence for `n = 3`:
1. `"123"`
2. `"132"`
3. `"213"`
4. `"231"`
5. `"312"`
6. `"321"`

Given `n` and `k`, return the `k`th permutation sequence.

### Examples
- **Input:** `n = 3, k = 3`
  - **Output:** `"213"`
  - **Explanation:** The 3rd permutation in the lexicographical list of `[1, 2, 3]` is `"213"`.
- **Input:** `n = 4, k = 9`
  - **Output:** `"2314"`
  - **Explanation:** Permutations starting with `1` occupy indices `1..6` (`3! = 6`). The 9th permutation is the 3rd permutation starting with `2`, which is `"2314"`.
- **Input:** `n = 3, k = 1`
  - **Output:** `"123"`
  - **Explanation:** The 1st permutation is always the ascending sequence `1..n`.

### Constraints
- `1 <= n <= 9`
- `1 <= k <= n!`

---

## Key Takeaways
- **Trigger / Signal:** Asking for *only the `k`-th* lexicographical permutation (not all permutations) signals that generating all `N!` branches via recursion/backtracking is wasteful and the permutation tree's uniform `(N - 1)!` subtree sizes can be skipped mathematically.
- **Core Insight (1-liner):** With `m` remaining digits, fixing the first digit partitions the `m!` permutations into `m` equal blocks of size `(m - 1)!`; converting `k` to 0-based indexing lets `k / fact` select the exact block and `k % fact` recurse into the remaining `(m - 1)` digits.
- **Trap / Edge Case:**
  1. **1-based vs. 0-based `k`:** Forgetting `k = k - 1` upfront causes off-by-one errors whenever `k` lands on an exact block boundary (e.g., `k = (n - 1)!` or `k = n!`).
  2. **Division by zero on the final digit:** After removing the last element, `numbers.size()` becomes `0`. You must break *before* executing `fact = fact / numbers.size()`.
  3. **Input `n = 1, k = 1`:** Loop `i` from `1` to `n - 1` never runs, leaving `fact = 1` and `numbers = [1]`. `k = 0` picks index `0 / 1 = 0`, removes `1`, and breaks cleanly before dividing.

---

## Step-by-Step Explanation
1. **0-Based Indexing & Initial Block Size:**
   - Shift `k` to 0-indexed (`k = k - 1`).
   - Pre-size `numbers = new ArrayList<>(n)` and `sb = new StringBuilder(n)`.
   - Compute `fact = (n - 1)!` while populating `numbers` with `1, 2, ..., n - 1`, then append `n`.
2. **Iterative Block-Skipping Loop (`while (!numbers.isEmpty())`):**
   - **Select & remove digit:** The digit at `idx = k / fact` belongs in the current position. `numbers.remove(idx)` both retrieves and removes it in one call, maintaining the remaining digits in sorted ascending order.
   - **Termination check:** If `numbers` is now empty, break immediately to avoid dividing by zero.
   - **Shrink subproblem:** Update `k = k % fact` (offset within the chosen block) and `fact = fact / numbers.size()` (the next block size, `(remaining - 1)!`).
3. **Result Construction:**
   - Return `sb.toString()`.

---

## Time & Space Complexity
- **Time Complexity:** `O(N^2)`
  - **Derivation:** Building `numbers` and `(n - 1)!` takes `O(N)`. The `while` loop executes exactly `N` iterations. Each `ArrayList.remove(index)` shifts up to `O(N)` trailing elements, giving $\sum_{i=1}^{N} O(i) = O(N^2)$ total time.
  - **Complexity Pitfalls:** Assuming `numbers.remove(k / fact)` is `O(1)` and misstating the time as `O(N)`. (Conversely, switching to `LinkedList` does not fix this—`remove(index)` still traverses `O(N)` nodes to locate the index.)
- **Space Complexity:** `O(N)`
  - **Derivation:** `O(N)` for `numbers` (size `N`) and `O(N)` for `StringBuilder` / output `String`. No recursion stack is used.
  - **Complexity Pitfalls:** None beyond forgetting to count the `numbers` list or output buffer.

---

## Optimizations & Caveats
- **Single Lookup via `numbers.remove(idx)`:** `List.remove(int index)` returns the removed element directly, avoiding a redundant `numbers.get(idx)` call and duplicate `k / fact` division.
- **Pre-sized Buffers (`new ArrayList<>(n)`, `new StringBuilder(n)`):** Eliminates internal array resizing/copying since the exact size `n` is known upfront.
- **Early-Exit Opportunity (`k == 0`):** Once `k` reaches `0`, all remaining digits in `numbers` are already in the exact lexicographical order needed—you can append them directly and break without further modulo/division (optional micro-optimization).
- **Asymptotic `O(N log N)` Trade-off (Interview Talking Point):** For large `N`, replacing `ArrayList` with a Fenwick Tree (BIT) + binary lifting (or Order Statistic Tree) finds and deletes the `m`-th remaining element in `O(log N)`, yielding `O(N log N)` total time. For `N <= 9`, `ArrayList` is faster in practice due to cache locality and zero tree overhead.
- **Live-Interview Input Validation:** Under LeetCode constraints `1 <= n <= 9` and `1 <= k <= n!`. In a live interview, confirm bounds or guard `n < 1 || k < 1 || k > fact * n` to fail fast with `IllegalArgumentException`.

---

## Annotated Final Java Code

```java
class Solution {
    public String getPermutation(int n, int k) {
        // Convert to 0-based indexing so block selection (k / fact) and offset (k % fact)
        // work cleanly without off-by-one errors on block boundaries (e.g., k = n!).
        k = k - 1;

        // `fact` tracks (remaining - 1)!, i.e., the number of permutations per fixed leading digit.
        int fact = 1;
        // Pre-size to `n` to avoid internal array resizing.
        List<Integer> numbers = new ArrayList<>(n);

        // Compute (n - 1)! while populating [1 .. n - 1] in sorted order
        for (int i = 1; i < n; i++) {
            fact = fact * i;
            numbers.add(i);
        }
        numbers.add(n); // `numbers` now holds [1, 2, ..., n] in ascending order

        StringBuilder sb = new StringBuilder(n);

        // Tail-recursive reduction flattened into a loop: each step locks in 1 digit
        while (!numbers.isEmpty()) {
            // ArrayList.remove(idx) returns the removed element directly (O(N) shift -> O(N^2) total)
            sb.append(numbers.remove(k / fact));

            // Critical guard: break BEFORE dividing by numbers.size() to prevent division by zero
            if (numbers.isEmpty()) break;

            // Narrow `k` to the offset inside the chosen block, and shrink block size to (remaining - 1)!
            k = k % fact;
            fact = fact / numbers.size();
        }

        return sb.toString();
    }
}
```

---

## Tiered Follow-Ups (To Solve Later)
- **Easy — Reverse Mapping (Permutation Rank):** Given a valid permutation of `1..n` as a string (e.g., `"2314"`), return its 1-based lexicographical rank `k` (with `n <= 20`, so `n!` fits in a `long`). How do you invert your factorial-block math to count how many permutations precede it in `O(N^2)` time?
- **Medium — Multiset Permutations (Duplicate Characters):** Instead of distinct digits `1..n`, you are given a string `s` that may contain duplicate characters (e.g., `"aabb"`, `k = 4`) and must return the `k`-th lexicographically smallest *unique* permutation. Why does the fixed `(remaining - 1)!` block size break, and how do you compute each character's block size using multinomial coefficients?
- **Hard — Scaling to `N = 10^5`:** Suppose `N` scales up to `10^5`:
  1. If `k` is still a 64-bit `long` (`k <= 10^18`), why do only the last ~20 elements ever move, and how does that give you an `O(N)` solution?
  2. If `k` is instead provided as its full `N`-digit Lehmer code (so all `N` positions can shift), how do you replace `ArrayList.remove(idx)` (`O(N^2)`) with a Fenwick Tree (BIT) + binary lifting to bring total runtime down to `O(N log N)`?