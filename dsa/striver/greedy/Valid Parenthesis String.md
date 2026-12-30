# 678. Valid Parenthesis String

- **Link:** [LeetCode 678 — Valid Parenthesis String](https://leetcode.com/problems/valid-parenthesis-string/)
- **Target:** SDE-2 / SDE-3
- **Pattern:** Greedy
- **Sub-pattern:** Balance-Range Tracking (Min/Max Open Interval)
- **Complexity:** `Time: O(N)` | `Space: O(1)`

## Quick-Brush Revision Note
Maintain the contiguous interval `[minOpen, maxOpen]` representing the minimum and maximum possible number of unmatched `'('` characters as you scan left-to-right. Update both bounds by `+1` on `'('`, `-1` on `')'`, and expand `[minOpen - 1, maxOpen + 1]` on `'*'`. Fail fast if `maxOpen < 0`, clamp `minOpen` at `0` to prune invalid negative branches, and return `minOpen == 0` at the end.

---

## Problem Statement
Given a string `s` containing only three types of characters: `'('`, `')'` and `'*'`, return `true` if `s` is **valid**.

The following rules define a **valid** string:
- Any left parenthesis `'('` must have a corresponding right parenthesis `')'`.
- Any right parenthesis `')'` must have a corresponding left parenthesis `'('`.
- Left parenthesis `'('` must go before the corresponding right parenthesis `')'`.
- `'*'` could be treated as a single right parenthesis `')'` or a single left parenthesis `'('` or an empty string `""`.

### Examples
- **Input:** `s = "()"`
  - **Output:** `true`
- **Input:** `s = "(*)"`
  - **Output:** `true`
  - **Explanation:** Treat `'*'` as `""`.
- **Input:** `s = "(*))"`
  - **Output:** `true`
  - **Explanation:** Treat `'*'` as `'('`, forming `"(())"`.

### Constraints
- `1 <= s.length <= 100`
- `s[i]` is `'('`, `')'` or `'*'`.

---

## Key Takeaways
- **Trigger / Signal:** Single-bracket-type parenthesis validation with wildcards (`'*'`) where only boolean validity (`true/false`) is required, not string reconstruction.
- **Core Insight (1-liner):** Because `'('` shifts by `+1`, `')'` by `-1`, and `'*'` offers `{-1, 0, +1}`, the set of all reachable valid open-parenthesis counts after any prefix is always a **contiguous integer interval** `[minOpen, maxOpen]` with step `1`, so two scalars replace exponential branching or `O(N^2)` DP.
- **Trap / Edge Case:** Checking `if (maxOpen < 0) return false;` *must* happen at every step (not just at the end) to catch prefixes like `")("` where the final balance is `0` but a prefix goes negative; also, clamping `minOpen = 0` is only valid because `'*'` can act as `""` (preserving step-1 contiguity rather than parity-2).

---

## Step-by-Step Explanation
1. **Range Initialization:** Set `minOpen = 0` and `maxOpen = 0` to represent the exact interval `[0, 0]` of possible unmatched `'('` counts before reading any character.
2. **Single-Pass Greedy Range Update:** For each character `c` in `s`:
   - **`c == '('`:** Every branch gains one open parenthesis -> `minOpen++`, `maxOpen++`.
   - **`c == ')'`:** Every branch closes one open parenthesis -> `minOpen--`, `maxOpen--`.
   - **`c == '*'`:** Treating `'*'` as `')'`, `""`, or `'('` expands the reachable range by `1` on both ends -> `minOpen--`, `maxOpen++`.
   - **Fail-Fast Check:** If `maxOpen < 0`, even turning every prior `'*'` into `'('` cannot balance the `')'` seen so far—return `false` immediately.
   - **Lower-Bound Clamp:** If `minOpen < 0`, reset `minOpen = 0`. Since `maxOpen >= 0` and the interval has step `1`, `0` is guaranteed reachable; clamping simply discards impossible negative-prefix branches.
3. **Final Validity Check:** After scanning the entire string, `0` lies inside `[minOpen, maxOpen]` if and only if `minOpen == 0`. Return `minOpen == 0`.

---

## Time & Space Complexity
- **Time Complexity:** `O(N)` where `N = s.length()`
  - **Derivation:** Single pass through the string performing `O(1)` arithmetic and branch checks per character, with early exit on invalid prefixes.
  - **Complexity Pitfalls:** Naive backtracking over the 3 choices for `'*'` explodes to `O(3^N)`, and 2D DP (`dp[i][openCount]`) takes `O(N^2)` time unnecessarily.
- **Space Complexity:** `O(1)`
  - **Derivation:** Only two primitive `int` variables (`minOpen`, `maxOpen`) plus loop index `i` and `char c` are allocated.
  - **Complexity Pitfalls:** Using the two-stack approach (tracking indices of `'('` and `'*'`) or 2D DP consumes `O(N)` or `O(N^2)` auxiliary space when only boolean validity is asked.

---

## Optimizations & Caveats
- **Fail-Fast Before Clamping:** Checking `if (maxOpen < 0) return false;` *before* `if (minOpen < 0) minOpen = 0;` exits immediately on dead prefixes without performing a pointless write to `minOpen`.
- **Why Clamping `minOpen = 0` Preserves Exactness (When It Breaks):** Because `'*'` can become `""` (delta `0`), the reachable counts form a dense interval with step `1`. When `minOpen` drops to `-1` while `maxOpen >= 0`, `0` is guaranteed to be a valid state. **Caveat:** If `'*'` can *only* become `'('` or `')'` (no `""` option, as in LC 2116), the reachable counts share the same parity (step `2`), so clamping `minOpen` from `-1` to `0` breaks parity—in that variant you must check `s.length() % 2 == 0` and clamp `minOpen` to `1` (or use a two-pass left-to-right / right-to-left check).
- **Two-Pass Alternative:** An equivalent `O(N)` / `O(1)` approach scans left-to-right treating all `'*'` as `'('` (verifying balance never drops `< 0`) and right-to-left treating all `'*'` as `')'` (verifying balance never drops `< 0`). The `[minOpen, maxOpen]` approach achieves the same result in a single pass.

---

## Annotated Final Java Code

```java
class Solution {
    public boolean checkValidString(String s) {
        // Tracks the contiguous integer interval [minOpen, maxOpen] of possible
        // unmatched '(' counts across all valid prefix interpretations so far.
        int minOpen = 0, maxOpen = 0;

        // Single linear pass: O(N) time, O(1) space.
        for (int i = 0; i < s.length(); i++) {
            char c = s.charAt(i);
            if (c == '(') {
                // Mandatory open: shifts entire reachable interval right by 1.
                minOpen++;
                maxOpen++;
            } else if (c == ')') {
                // Mandatory close: shifts entire reachable interval left by 1.
                minOpen--;
                maxOpen--;
            } else {
                // Wildcard '*': can be ')' (-1), "" (0), or '(' (+1),
                // expanding the contiguous interval by 1 on both ends.
                minOpen--;
                maxOpen++;
            }

            // Fail-fast guard: if even the maximum possible open count is negative,
            // too many ')' have appeared in this prefix — no valid completion exists.
            if (maxOpen < 0) return false;

            // Prune invalid negative branches: since maxOpen >= 0 and the interval
            // has step 1 (because '*' can be ""), 0 is still reachable; discard -1.
            // Removing this clamp would let an invalid negative prefix cancel out
            // a later '(' (e.g., "*)(" would falsely return true).
            if (minOpen < 0) minOpen = 0;
        }

        // Valid iff 0 lies in [minOpen, maxOpen]; since minOpen >= 0 and maxOpen >= 0,
        // this reduces directly to checking minOpen == 0.
        return minOpen == 0;
    }
}
```

---

## Tiered Follow-Ups (To Solve Later)
- **Easy (Reconstruct One Valid String):** Instead of returning `true/false`, return any one valid string formed by replacing each `'*'` with `'('`, `')'`, or `""` (or `null` if none exists). Why is the single-pass `O(1)`-space range tracker insufficient for reconstruction, and how do you build a valid output in `O(N)` time and `O(N)` space?
- **Medium (No Empty-String Option — Parity Trap / LC 2116):** Suppose `'*'` can **only** become `'('` or `')'` (it can no longer be treated as an empty string `""`). Why does clamping `minOpen = 0` silently produce wrong answers now (test on `"(*"`), and what two changes fix the `O(N)` / `O(1)` algorithm?
- **Hard (Multiple Bracket Types):** Suppose `s` can contain `'('`, `')'`, `'['`, `']'`, `'{'`, `'}'`, and `'*'` (which can become any single bracket or `""`). Why does tracking scalar open counts completely break here, and how would you formulate an `O(N^3)` interval DP to decide validity?