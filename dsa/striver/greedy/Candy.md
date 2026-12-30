# 135. Candy

- **Link:** [LeetCode 135 - Candy](https://leetcode.com/problems/candy/description/)
- **Target:** SDE-2 / SDE-3
- **Pattern:** Greedy
- **Sub-pattern:** Single-Pass Slope Counting (Mountain & Plateau Decomposition)
- **Complexity:** `Time: O(N)` | `Space: O(1)`

## Quick-Brush Revision Note
Decompose `ratings` into flat plateaus (`==`) and mountains (an ascending slope followed by a descending slope) in a single `O(N)` pass with `O(1)` space. Track `peak` while climbing (`peak++` then `sum += peak`) and reverse-sum the descent via `down` (`sum += down` then `down++`) so `down` finishes at `1 + descentLength`. If `down > peak`, add `down - peak` to lift the summit to satisfy the steeper right slope without double-counting valleys or summits.

---

## Problem Statement
There are `n` children standing in a line. Each child is assigned a rating value given in the integer array `ratings`.

You are giving candies to these children subjected to the following requirements:
- Each child must have at least one candy.
- Children with a higher rating get more candies than their neighbors.

Return *the minimum number of candies you need to have to distribute the candies to the children*.

### Examples
- **Input:** `ratings = [1, 0, 2]`
  - **Output:** `5`
  - **Explanation:** You can allocate to the first, second, and third child with `2, 1, 2` candies respectively.
- **Input:** `ratings = [1, 2, 2]`
  - **Output:** `4`
  - **Explanation:** You can allocate to the first, second, and third child with `1, 2, 1` candies respectively. The third child gets `1` candy because it satisfies both conditions (equal neighbors have no ordering constraint).

### Constraints
- `n == ratings.length`
- `1 <= n <= 2 * 10^4`
- `0 <= ratings[i] <= 2 * 10^4`

---

## Key Takeaways
- **Trigger / Signal:** Local neighbor-comparison constraints (`arr[i] > arr[i-1]` and `arr[i] > arr[i+1]`) asking for a minimum global sum. Standard greedy uses two passes + an `O(N)` array, while recognizing monotonic mountain/plateau geometry unlocks `O(1)` space.
- **Core Insight (1-liner):** Every descending slope of length `L` can be reverse-summed (`1 + 2 + ... + L` instead of `L + ... + 2 + 1`) on the fly, and the shared mountain summit only needs `max(peak, down)` candies—so you simply add `down - peak` whenever the descent is steeper than the climb.
- **Trap / Edge Case:**
  1. **Asymmetry between `peak++` and `down++`:** `peak++` happens *before* `sum += peak` (starting at `2` above the base `1`), whereas `down++` happens *after* `sum += down` (adding `1..L` and leaving `down = L + 1` as the summit height required by the descent). Swapping either order causes off-by-one errors on every mountain.
  2. **Plateau transitions (`ratings[i] == ratings[i - 1]`):** Equal neighbors reset all constraints; child `i` starts fresh at `1` candy (`sum += 1; i++; continue;`).
  3. **Empty/null input (live-interview note):** Because `sum` starts at `1`, guard `if (ratings == null || ratings.length == 0) return 0;` in a live interview.

---

## Step-by-Step Explanation

### Core Intuition (Why `O(1)` Space Works)
Every rating array decomposes into **flat plateaus** (`a == b`) and **mountains** (an optional climb followed by an optional descent). Three invariants eliminate the need for an `O(N)` candy array:

1. **The Reverse-Summing Trick (Why `down` counts `1, 2, 3` forward):**
   On a 3-step descent like `5 -> 4 -> 3 -> 2`, the true candies for `4, 3, 2` are `3, 2, 1`—which you wouldn't know until reaching the valley floor. Because addition is commutative (`3 + 2 + 1 == 1 + 2 + 3`), adding `down = 1, 2, 3` as you walk down yields the exact same subtotal without looking ahead.
2. **Why `peak++` is Before `sum +=` and `down++` is After:**
   - **Climbing (`peak`):** Index `0` (or the previous valley/plateau) already received `1` candy, so the first upward step must receive `2`. Incrementing `peak` *before* adding gives `2, 3, ...`, and when the climb finishes, `peak` equals the exact candy height given to the summit.
   - **Descending (`down`):** Starting `down = 1` and incrementing *after* adding gives `1, 2, ..., L` to the `L` descending children (reverse-summed). When the descent ends, `down` has incremented one extra time to `L + 1`—the **minimum candy height the summit needs from the right side**.
   - **Summit Reconciliation (`if (down > peak)`):** The summit already got `peak` candies during the climb. If the descent is steeper (`down > peak`), it is short by `down - peak` candies, so top it up once. If `down <= peak`, the summit is already tall enough.
3. **Why Valleys Never Double-Count:**
   At a valley (`5 -> 4 -> 3 -> 2 -> 4`), the descending slope's reverse sum implicitly assigned `1` to the valley floor (`2`). When the next outer iteration starts at `4`, it sets `peak = 1`, increments to `2`, and adds `2`—building right on top of the valley's `1` without touching it again.

### Algorithm Walkthrough
1. **Initialization:** Set `i = 1`, `sum = 1` (gives child `0` its base `1` candy), and `n = ratings.length`.
2. **Outer Loop (`while (i < n)`):**
   - **Plateau:** If `ratings[i] == ratings[i - 1]`, add `1` to `sum`, advance `i++`, and `continue`.
   - **Ascending Slope:** Set `peak = 1`. While `i < n && ratings[i] > ratings[i - 1]`, increment `peak++`, add `peak` to `sum`, and advance `i++`.
   - **Descending Slope:** Set `down = 1`. While `i < n && ratings[i] < ratings[i - 1]`, add `down` to `sum`, increment `down++`, and advance `i++`.
   - **Summit Reconciliation:** If `down > peak`, add `down - peak` to `sum`.
3. **Termination:** Return `sum` once `i == n`.

### Step-by-Step Dry Run: `ratings = [1, 3, 5, 4, 3, 2, 4, 4, 1]`
Exercises every edge case in one pass: **steeper descent**, **direct valley**, **plateau**, and **descent off a plateau**.

**Init:** `i = 1`, `sum = 1` (assigns `1` candy to index `0`).

| Outer Iter | Indices & Ratings | Phase | `peak` | `down` | `sum` Update | Running `sum` | What Actually Happened |
| :---: | :--- | :--- | :---: | :---: | :--- | :---: | :--- |
| **1** | `1:3, 2:5` | Up-slope | `1 -> 2 -> 3` | — | `+2 + 3` | `6` | Climbs to summit idx `2` (height `3`). |
| **1** | `3:4, 4:3, 5:2` | Down-slope | `3` | `1 -> 2 -> 3 -> 4` | `+1 + 2 + 3` | `12` | Reverse-sums `3, 2, 1` for indices `3, 4, 5`; `down` ends at `4`. |
| **1** | Summit `2:5` | Reconcile | `3` | `4` | `+(4 - 3) = +1` | **`13`** | Descent needs height `4`, climb gave `3` -> lift summit by `+1`. |
| **2** | `6:4` (from `5:2`) | Up-slope (Valley) | `1 -> 2` | `1` | `+2` | **`15`** | Valley floor `5:2` already has `1`; `6:4` gets `2`. No descent, `down <= peak`. |
| **3** | `7:4` (from `6:4`) | Plateau | — | — | `+1` | **`16`** | `4 == 4` resets constraint; idx `7` starts at `1`, `continue`. |
| **4** | `8:1` (from `7:4`) | Down-slope | `1` | `1 -> 2` | `+1` | `17` | No climb (`peak = 1`); idx `8` gets `1`, `down` ends at `2`. |
| **4** | Edge `7:4` | Reconcile | `1` | `2` | `+(2 - 1) = +1` | **`18`** | Plateau edge `7:4` only had `1`, needs `2` above `8:1` -> lift by `+1`. |

**Final candy distribution:** `[1, 2, 4, 3, 2, 1, 2, 2, 1]` -> Total = **`18`**.

---

## Time & Space Complexity
- **Time Complexity:** `O(N)`
  - **Derivation:** Although there are nested `while` loops, pointer `i` only ever increments monotonically from `1` to `n`. Every index is processed in `O(1)` exactly once, yielding tight `O(N)` time.
  - **Complexity Pitfalls:** Seeing nested `while` loops and mistakenly calling it `O(N^2)`—the shared monotonic pointer `i` guarantees linear time.
- **Space Complexity:** `O(1)`
  - **Derivation:** Uses only fixed primitive variables (`i`, `sum`, `n`, `peak`, `down`).
  - **Complexity Pitfalls:** Stopping at the standard two-pass left/right `candies[]` array solution, which uses `O(N)` space when only the total sum (not the individual allocation array) is required.

---

## Optimizations & Caveats
- **Beats Two-Pass `O(N)` Space:** Eliminates both the `int[n]` allocation and the second backward pass over memory, improving cache locality.
- **Overflow Check:** Under LeetCode constraints (`n <= 2 * 10^4`), the worst-case strictly monotonic array sums to `n * (n + 1) / 2` (~`2 * 10^8`), safely inside 32-bit `int`. If `n` scaled to `10^5`, `sum` would need `long` (~`5 * 10^9`).
- **Live-Interview Defensive Guard:** Add `if (ratings == null || ratings.length == 0) return 0;` upfront so an empty array does not return `1`.

---

## Annotated Final Java Code

```java
class Solution {
    public int candy(int[] ratings) {
        // Live-interview guard: if (ratings == null || ratings.length == 0) return 0;
        int i = 1, sum = 1, n = ratings.length; // Child 0 starts with 1 base candy

        // Pointer `i` advances monotonically from 1 to n across all inner loops -> O(N) time, O(1) space.
        while (i < n) {
            // Case 1: Flat plateau — equal ratings impose no constraint; child `i` resets to 1 candy.
            if (ratings[i] == ratings[i - 1]) {
                sum += 1;
                i++;
                continue;
            }

            // Case 2: Ascending slope — base (index 0, valley, or plateau) already has 1 candy.
            // Increment `peak` BEFORE adding so steps receive 2, 3, ..., peak (exact summit height).
            int peak = 1;
            while (i < n && ratings[i] > ratings[i - 1]) {
                peak++;
                sum += peak;
                i++;
            }

            // Case 3: Descending slope — reverse-sum the L descending children as 1 + 2 + ... + L.
            // Increment `down` AFTER adding so at loop exit `down == L + 1` (summit height required by right slope),
            // and the valley floor implicitly received 1 candy ready for the next climb.
            int down = 1;
            while (i < n && ratings[i] < ratings[i - 1]) {
                sum += down;
                down++;
                i++;
            }

            // Summit reconciliation: summit currently has `peak` candies; if the descent is steeper,
            // lift the summit by the shortfall (down - peak).
            if (down > peak) {
                sum += down - peak;
            }
        }

        return sum;
    }
}
```

---

## Tiered Follow-Ups (To Solve Later)
- **Easy — Equal Ratings Must Get Equal Candies:** Suppose the rule tightens so adjacent children with *equal* ratings (`ratings[i] == ratings[i - 1]`) must receive the **exact same** number of candies (instead of resetting to `1`). How does compressing consecutive equal ratings into weighted runs `(rating, count)` modify your slope counting while keeping `O(N)` time and `O(1)` space?
- **Medium — Circular Line of Children:** Children now sit in a circle so index `0` and index `n - 1` are neighbors. Why can starting your single-pass scan at index `0` miscalculate the wrap-around mountain, and how does rotating your starting index to a global minimum rating (which is guaranteed to get `1` candy) reduce the circular problem back to the linear `O(N)` time, `O(1)` space algorithm?
- **Hard — 2D Grid Candy Distribution:** Instead of a 1D line, children sit in an `M x N` grid and every child with a strictly higher rating than any of its 4 orthogonal neighbors must get more candies than that neighbor. Why do two directional passes (or slope counting) fail in 2D, and how do you solve it in `O(MN log(MN))` by sorting cells by rating ascending (or `O(MN)` via Kahn's topological sort on the DAG of strictly increasing edges)?