# 860. Lemonade Change

- **Link:** [LeetCode 860 — Lemonade Change](https://leetcode.com/problems/lemonade-change/)
- **Target:** SDE-2 / SDE-3
- **Pattern:** Greedy
- **Sub-pattern:** Simulation / Denomination Conservation
- **Complexity:** `Time: O(N)` | `Space: O(1)`

## Quick-Brush Revision Note
Track only the counts of `$5` and `$10` bills as you process customers in order (`$20` bills are never usable as change). For a `$10` bill, spend one `$5`; for a `$20` bill, greedily prefer `$10 + $5` over `3 × $5` to conserve `$5` bills, which are strictly more versatile. Return `false` immediately if change cannot be made, or `true` after processing all customers.

---

## Problem Statement
At a lemonade stand, each lemonade costs `$5`. Customers are standing in a queue to buy from you and order one at a time (in the order specified by `bills`). Each customer will only buy one lemonade and pay with either a `$5`, `$10`, or `$20` bill. You must provide the correct change to each customer so that the net transaction is that the customer pays `$5`.

Note that you do not have any change in hand at first.

Given an integer array `bills` where `bills[i]` is the bill the `i`-th customer pays, return `true` if you can provide every customer with the correct change, or `false` otherwise.

### Examples
- **Input:** `bills = [5, 5, 5, 10, 20]`
  - **Output:** `true`
  - **Explanation:** Collect three `$5` bills from the first 3 customers. For the `$10` bill, give back one `$5`. For the `$20` bill, give back one `$10` and one `$5`. Every customer receives exact change.
- **Input:** `bills = [5, 5, 10, 10, 20]`
  - **Output:** `false`
  - **Explanation:** Collect two `$5` bills. The next two `$10` bills consume both `$5` bills, leaving two `$10` bills. For the `$20` bill, you cannot make `$15` in change.

### Constraints
- `1 <= bills.length <= 10^5`
- `bills[i]` is either `5`, `10`, or `20`.

---

## Key Takeaways
- **Trigger / Signal:** Sequential resource/inventory simulation with fixed canonical denominations where one resource (`$5`) is strictly more flexible than another (`$10`).
- **Core Insight (1-liner):** Two `$5` bills strictly dominate one `$10` bill in every future state (they can make change for `$10` *and* `$20`, whereas `$10` only helps with `$20`), so always offload `$10 + $5` before `3 × $5` when breaking a `$20`.
- **Trap / Edge Case:** Trying `3 × $5` before `$10 + $5` on a `$20` bill fails inputs like `[5, 5, 5, 10, 20, 10]`; also, tracking total cash sum (`total >= change`) is a classic bug because total value does not guarantee you have the right bill denominations (e.g., two `$10`s cannot make `$15`).

---

## Step-by-Step Explanation
1. **State Initialization:** Initialize two primitive counters, `five = 0` and `ten = 0`. Omit a `twenty` counter because `$20` bills can never be returned as change for any valid customer bill (`$5`, `$10`, or `$20`).
2. **Greedy Simulation Loop:** Iterate through each `bill` in `bills`:
   - **`bill == 5`:** No change needed; increment `five`.
   - **`bill == 10`:** Must return `$5`. If `five > 0`, decrement `five` and increment `ten`; otherwise return `false` immediately.
   - **`bill == 20`:** Must return `$15`. Greedily check `ten > 0 && five > 0` first and decrement both. Only if no `$10` is available, fall back to `five >= 3` and decrement `five` by `3`. Otherwise return `false`.
3. **Completion:** If the loop finishes without failing any transaction, return `true`.

---

## Time & Space Complexity
- **Time Complexity:** `O(N)` where `N = bills.length`
  - **Derivation:** Each customer in `bills` is processed once with `O(1)` arithmetic and branching operations, and execution terminates early on the first impossible transaction.
  - **Complexity Pitfalls:** Using a `TreeMap` or priority queue to manage denominations introduces unnecessary `O(log K)` overhead and object boxing (`Integer`) when only two fixed counters are needed.
- **Space Complexity:** `O(1)`
  - **Derivation:** Only two `int` variables (`five`, `ten`) are allocated regardless of input length.
  - **Complexity Pitfalls:** Storing the drawer as a `List<Integer>` or `HashMap<Integer, Integer>` adds avoidable heap allocation and GC overhead for a fixed 3-denomination domain.

---

## Optimizations & Caveats
- **