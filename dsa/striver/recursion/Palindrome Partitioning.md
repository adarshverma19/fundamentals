# 131. Palindrome Partitioning

- **Link:** [LeetCode 131 - Palindrome Partitioning](https://leetcode.com/problems/palindrome-partitioning/)
- **Target:** SDE-2 / SDE-3
- **Pattern:** Recursion & Backtracking
- **Sub-pattern:** String Partitioning with Top-Down Interval Memoization
- **Complexity:** `Time: O(N * 2^N)` | `Space: O(N^2)` auxiliary (`O(N * 2^N)` including output)

## Quick-Brush Revision Note
Use backtracking from index `ind` to try every prefix `s[ind..i]` (`i` from `ind` to `N - 1`). Before branching, check whether `s[ind..i]` is a palindrome via a top-down recursive `isPalindrome(left, right)` helper memoized in a `byte[N][N]` table (`0` = unassigned, `1` = palindrome, `-1` = not palindrome), so every `(left, right)` interval is evaluated at most once. When `ind == s.length()`, snapshot `new ArrayList<>(path)` into `ans` and backtrack by popping the last added substring.

---

## Problem Statement
Given a string `s`, partition `s` such that every substring of the partition is a **palindrome**. Return *all possible palindrome partitioning of `s`*.

### Examples
- **Input:** `s = "aab"`
  - **Output:** `[["a","a","b"],["aa","b"]]`
  - **Explanation:** Both `["a", "a", "b"]` and `["aa", "b"]` partition `"aab"` into substrings that are all palindromes.
- **Input:** `s = "a"`
  - **Output:** `[["a"]]`
  - **Explanation:** A single character is always a palindrome.

### Constraints
- `1 <= s.length <= 16`
- `s` contains only lowercase English letters.

---

## Key Takeaways
- **Trigger / Signal:** "Return *all possible* valid partitions/combinations" combined with a tiny input bound (`N <= 16`) strongly signals exhaustive backtracking (`O(2^N)` search space).
- **Core Insight (1-liner):** At index `ind`, choose any end index `i` where `s[ind..i]` is a palindrome and recursively partition the remaining suffix `s[i + 1..N - 1]`, caching palindrome checks recursively in `dp[left][right]` so inner subproblems are never recomputed.
- **Trap / Edge Case:**
  1. **Silent memoization leak (iterative check trap):** Returning `dp[left][right]` early inside a `while (left < right)` loop without assigning `dp[originalLeft][originalRight] = dp[left][right]` leaves every palindrome of length `>= 4` uncached forever. A recursive `isPalindrome` naturally caches every intermediate `(left, right)` pair on the way back up.
  2. **Reference aliasing at base case:** Adding `path` directly (`ans.add(path)`) instead of `ans.add(new ArrayList<>(path))` mutates all stored results during backtracking, leaving empty lists in `ans`.
  3. **Java version compatibility:** `path.removeLast()` requires Java 21+ (`SequencedCollection`); use `path.remove(path.size() - 1)` on Java 11/17 interview environments.

---

## Step-by-Step Explanation
1. **State & Cache Initialization:**
   - Initialize `ans` for all valid partitions, `path` for the active partition along the current recursion branch, and `byte[][] dp = new byte[N][N]` (default-initialized to `UNASSIGNED = 0`).
   - Kick off recursion at `partitionString(0, s, path, ans, dp)`.
2. **Backtracking Exploration (`partitionString`):**
   - **Base case:** When `ind == s.length()`, every character has been validly partitioned—snapshot `new ArrayList<>(path)` into `ans` and return.
   - **Choice loop:** Iterate `i` from `ind` to `s.length() - 1`. If `isPalindrome(s, ind, i, dp) == PALINDROME`:
     - **Choose:** `path.add(s.substring(ind, i + 1))`
     - **Explore:** `partitionString(i + 1, s, path, ans, dp)`
     - **Unchoose:** `path.removeLast()` to restore `path` for the next split point `i + 1`.
3. **Memoized Recursive Palindrome Check (`isPalindrome`):**
   - **Base case:** `left >= right` (0- or 1-character span) is trivially `PALINDROME`.
   - **Cache hit:** If `dp[left][right] != UNASSIGNED`, return `dp[left][right]` in `O(1)`.
   - **Mismatch:** If `s.charAt(left) != s.charAt(right)`, cache and return `NOT_PALINDROME`.
   - **Recurse & cache:** Otherwise, compute `isPalindrome(s, left + 1, right - 1, dp)`, store the result in `dp[left][right]`, and return it.

---

## Time & Space Complexity
- **Time Complexity:** `O(N * 2^N)`
  - **Derivation:** There are $N - 1$ gaps between characters where a cut can either be placed or omitted, yielding at most $2^{N - 1}$ valid partitions (achieved when all characters are identical, e.g., `"aaaa...a"`). Each valid leaf requires `O(N)` work to extract substrings and copy `path` into `ans`, giving `O(N * 2^N)`. Total work spent inside `isPalindrome` across the entire run is bounded by `O(N^2)` since each `(left, right)` state is computed at most once, which is dominated by `O(N * 2^N)`.
  - **Complexity Pitfalls:** Forgetting the `O(N)` per-leaf cost (`substring` + `new ArrayList<>(path)`) and misstating the time as `O(2^N)`.
- **Space Complexity:** `O(N^2)` auxiliary (`O(N * 2^N)` including output `ans`)
  - **Derivation:** `dp` uses `O(N^2)` bytes; the backtracking call stack (`partitionString`), `isPalindrome` call stack, and `path` list each have depth at most `O(N)`. Output storage `ans` holds up to $2^{N - 1}$ partitions of total length $N$ each, costing `O(N * 2^N)`.
  - **Complexity Pitfalls:** Conflating auxiliary space with output space, or forgetting that dropping `dp` and scanning palindromes on the fly lowers auxiliary space to `O(N)` without changing the `O(N * 2^N)` worst-case time bound.

---

## Optimizations & Caveats
- **Compact `byte[][]` Tri-State Cache:** Uses 1 byte per cell (`UNASSIGNED`, `PALINDROME`, `NOT_PALINDROME`) instead of `Boolean[][]` object references, avoiding heap boxing overhead and improving cache locality.
- **Named Constants over Magic Numbers:** Using `UNASSIGNED`, `PALINDROME`, and `NOT_PALINDROME` keeps the tri-state logic self-documenting and prevents silent sign bugs.
- **Space-vs-Time Trade-off (`dp` vs. On-the-Fly Check):** Because $N \le 16$, `byte[16][16]` is only ~256 bytes and saves repeated scans on overlapping suffixes. If memory were tightly constrained on larger inputs, omitting `dp` reduces auxiliary space to `O(N)` while keeping worst-case time `O(N * 2^N)`.
- **Live-Interview Defensive Guard:** LeetCode guarantees `1 <= s.length() <= 16`; in an interview, add `if (s == null || s.isEmpty()) return ans;` at the start of `partition`.

---

## Annotated Final Java Code

```java
class Solution {
    // Tri-state byte flags avoid Boolean[][] boxing overhead while keeping cache intent explicit
    private static final byte UNASSIGNED = 0, PALINDROME = 1, NOT_PALINDROME = -1;

    public List<List<String>> partition(String s) {
        List<List<String>> ans = new ArrayList<>();
        // Live interview guard: if (s == null || s.isEmpty()) return ans;
        List<String> path = new ArrayList<>();
        int N = s.length();

        // dp[l][r] caches whether s[l..r] is a palindrome; all entries start as UNASSIGNED (0).
        // Total palindrome-check work across all branches is capped at O(N^2).
        byte[][] dp = new byte[N][N];

        partitionString(0, s, path, ans, dp);

        return ans;
    }

    private void partitionString(int ind, String s, List<String> path, List<List<String>> ans, byte[][] dp) {
        // Base case: entire string has been partitioned into valid palindromes
        if (ind == s.length()) {
            // Must copy `path` (O(N)) because `path` is mutated in place during backtracking
            ans.add(new ArrayList<>(path));
            return;
        }

        // Try every possible palindrome prefix s[ind..i] starting at `ind`
        for (int i = ind; i < s.length(); i++) {
            if (isPalindrome(s, ind, i, dp) == PALINDROME) {
                path.add(s.substring(ind, i + 1));       // Choose
                partitionString(i + 1, s, path, ans, dp); // Explore remaining suffix
                path.removeLast();                        // Unchoose (use path.remove(path.size() - 1) on Java < 21)
            }
        }
    }

    private byte isPalindrome(String s, int left, int right, byte[][] dp) {
        // Base case: empty or single-character substring is always a palindrome
        if (left >= right) return PALINDROME;

        // Memoization hit: O(1) lookup
        if (dp[left][right] != UNASSIGNED) return dp[left][right];

        // Endpoint mismatch immediately rules out palindrome
        if (s.charAt(left) != s.charAt(right)) return dp[left][right] = NOT_PALINDROME;

        // Recursive call ensures EVERY intermediate (left, right) span is cached on return,
        // preventing the memoization leak that occurs when returning early inside a while loop.
        return dp[left][right] = isPalindrome(s, left + 1, right - 1, dp);
    }
}
```

---

## Tiered Follow-Ups (To Solve Later)
- **Easy — Count Valid Partitions (`N <= 1000`):** Instead of returning every `List<String>`, return only the *total count* of valid palindrome partitions (modulo $10^9 + 7$). How do you turn your exact `partitionString(ind)` recursion into an `O(N^2)` top-down memoized solution?
- **Medium — Minimum Cuts (Palindrome Partitioning II, `N <= 2000`):** Return the *minimum number of cuts* needed so every substring is a palindrome. How does your recursive contract change from collecting paths to minimizing cuts, and how could you drop the `O(N^2)` palindrome table to `O(N)` space using expand-around-center?
- **Hard — Exactly `k` Palindromes with Minimum Edits (Palindrome Partitioning III, `N <= 100`):** Given an integer `k`, you may change any character in `s` to any other letter. Return the *minimum number of character changes* to split `s` into **exactly `k`** non-empty palindromes. What replaces your boolean/byte `isPalindrome` table, what is the recursive state `(ind, remainingParts)`, and what is the tight time complexity?