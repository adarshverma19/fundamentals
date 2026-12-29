# Shortest Job First (GFG)

- **Link:** [GeeksforGeeks — Shortest Job First](https://www.geeksforgeeks.org/problems/shortest-job-first/1)
- **Target:** SDE-2 / SDE-3
- **Pattern:** Greedy
- **Sub-pattern:** Scheduling / Prefix-Sum Minimization
- **Complexity:** `Time: O(N log N)` | `Space: O(log N)`

## Quick-Brush Revision Note
Sort all burst times `bt[]` in ascending order so shorter jobs execute first and minimize cumulative delay for every subsequent process. Accumulate `waitingTime` and `totalTime` in 64-bit `long` variables—adding `totalTime` to `waitingTime` *before* adding `bt[i]` to `totalTime`—and return `(int) (waitingTime / bt.length)` after dividing in `long` precision.

---

## Problem Statement
Geek is a software engineer. He is assigned with the task of calculating **average waiting time** of all the processes by following **Shortest Job First (SJF)** policy.

The Shortest Job First (SJF) or Shortest Job Next is a scheduling policy that selects the waiting process with the smallest execution time to execute next.

Given an array of integers `bt` of size `n` denoting the burst time of each process (all processes arrive at time `0`, and execution is non-preemptive), calculate the average waiting time of all the processes and return the nearest integer which is smaller or equal to the output (i.e., the floor of the average waiting time).

### Examples
- **Input:** `bt = [4, 3, 7, 1, 2]`
  - **Output:** `4`
  - **Explanation:** After sorting burst times ascending (`[1, 2, 3, 4, 7]`), the waiting times are `0, 1, 3, 6, 10`. Total waiting time = `20`, average = `20 / 5 = 4`.
- **Input:** `bt = [1, 2, 3, 4]`
  - **Output:** `2`
  - **Explanation:** Waiting times are `0, 1, 3, 6`. Total waiting time = `10`, average = `floor(10 / 4) = 2`.

### Constraints
- `1 <= n <= 10^5`
- `1 <= bt[i] <= 10^5`

---

## Key Takeaways
- **Trigger / Signal:** Minimize average waiting time (or sum of completion times) for a batch of jobs all available at `t = 0` with no preemption.
- **Core Insight (1-liner):** Sorting burst times ascending is optimal by an adjacent-swap exchange argument: swapping any out-of-order pair `(a, b)` with `a > b` reduces the second