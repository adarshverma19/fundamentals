# GFG: Job Sequencing Problem

- **Link:** [GeeksforGeeks - Job Sequencing Problem](https://www.geeksforgeeks.org/problems/job-sequencing-problem-1587115620/1)
- **Target:** SDE-2 / SDE-3
- **Pattern:** Greedy + Disjoint Set Union (DSU)
- **Sub-pattern:** Profit-First Scheduling with DSU Latest-Available-Slot Lookup
- **Complexity:** `Time: O(N log N)` | `Space: O(N)`

## Quick-Brush Revision Note
Clamp every job's deadline to `min(n, deadline[i])` (at most `n` jobs can ever be scheduled), then sort all jobs by `profit` descending. Use a Disjoint Set Union (`parent[0..maxDeadline]`) where `find(d)` returns the latest free time slot `<= d` (and `0` means no free slot). For each job, if `availableSlot = find(job.deadline) > 0`, book it by linking `parent[availableSlot] = find(availableSlot - 1)` and add its profit—using an **iterative** `find` to prevent `StackOverflowError` on `10^5`-length chains.

---

## Problem Statement
You are given two arrays: `deadline[]` and `profit[]`, where `deadline[i]` is the last time unit by which the `i`-th job must be completed, and `profit[i]` is the profit earned from completing it.

Each job takes **1 unit of time**, and only **one job** can be scheduled at a time. A job earns its profit only if it is completed on or before its deadline.

Find and return an array of two integers:
1. The maximum number of jobs that can be completed within their deadlines.
2. The total maximum profit earned by completing those jobs.

### Examples
- **Input:** `deadline[] = [4, 1, 1, 1]`, `profit[] = [20, 10, 40, 30]`
  - **Output:** `[2, 60]`
  - **Explanation:** Schedule Job 3 (profit `40`, deadline `1`) at slot `1` and Job 1 (profit `20`, deadline `4`) at slot `4`. Total jobs = `2`, total profit = `60`.
- **Input:** `deadline[] = [2, 1, 2, 1, 1]`, `profit[] = [100, 19, 27, 25, 15]`
  - **Output:** `[2, 127]`
  - **Explanation:** Schedule Job 1 (profit `100`, deadline `2`) at slot `2` and Job 3 (profit `27`, deadline `1`) at slot `1`. Total jobs = `2`, total profit = `127`.
- **Input:** `deadline[] = [3, 1, 2, 2]`, `profit[] = [50, 10, 20, 30]`
  - **Output:** `[3, 100]`
  - **Explanation:** Schedule Job 1 (`50`) at slot `3`, Job 4 (`30`) at slot `2`, and Job 3 (`20`) at slot `1`. Total jobs = `3`, total profit = `100`.

### Constraints
- `1 <= deadline.size() == profit.size() <= 10^5`
- `1 <= deadline[i] <= deadline.size()` *(Note: in general interviews `deadline[i]` may exceed `n`, so always clamp to `min(n, deadline[i])`.)*
- `1 <= profit[i] <= 500`

---

## Key Takeaways
- **Trigger / Signal:** Unit-duration jobs with deadlines and profits at `N <= 10^5`—sorting by profit descending is standard greedy, while `N = 10^5` kills the naive `O(N * D)` backward slot scan and signals DSU (or a min-heap) for fast slot allocation.
- **Core Insight (1-liner):** Always schedule the highest-profit job in the **latest** available slot `<= deadline` (leaving earlier slots open for tighter-deadline jobs); DSU turns "find latest free slot `<= d`" into near-`O(1)` amortized lookup by merging each booked slot `s` with `s - 1`.
- **Trap / Edge Case:**
  1. **`StackOverflowError` in recursive `find`:** Because slot booking always links `s -> s - 1` without union-by-rank, descending deadlines (`100000, 99999, ..., 2, 100000`) create an uncompressed chain of length `N - 1`. A recursive `find` blows the JVM stack at `N = 10^5`—always use **iterative** two-pass path compression or one-pass path halving.
  2. **Unclamped `deadline[i]` OOM / Out-of-Bounds:** If `deadline[i] > n`, sizing `parent` to `maxDeadline + 1` wastes memory (or OOMs), while clamping only `maxDeadline` without clamping each `Job.deadline()` throws `ArrayIndexOutOfBoundsException`. Clamp `Math.min(n, deadline[i])` upfront when creating each `Job`.
  3. **Comparator overflow:** Use `Comparator.comparingInt(Job::profit).reversed()` instead of `b.profit - a.profit`.

---

## Step-by-Step Explanation
1. **Job Construction & Deadline Clamping:**
   - Iterate `i` from `0` to `n - 1`. Compute `clampedDeadline = Math.min(n, deadline[i])` because at most `n` unit-time jobs can ever be scheduled.
   - Store `new Job(i + 1, clampedDeadline, profit[i])` and track `maxDeadline <= n`.
   - Sort `jobs` in descending order of `profit`.
2. **DSU Initialization (`parent[0..maxDeadline]`):**
   - Initialize `parent[i] = i` for all `0 <= i <= maxDeadline`.
   - Invariant: `find(parent, s)` returns the largest unbooked slot `<= s`. Slot `0` is a sentinel meaning "no slot available."
3. **Greedy Slot Booking Loop:**
   - For each `job` in descending profit order:
     - Query `availableSlot = find(parent, job.deadline())`.
     - If `availableSlot > 0`:
       - Book the slot by pointing `parent[availableSlot] = find(parent, availableSlot - 1)` so future queries landing on `availableSlot` jump directly to the next earlier free slot.
       - Increment `totalJobs` and add `job.profit()` to `totalProfit`.
   - Return `[totalJobs, totalProfit]`.

---

## Time & Space Complexity
- **Time Complexity:** `O(N log N)`
  - **Derivation:** Building and clamping `jobs` takes `O(N)`. Sorting `jobs` takes `O(N log N)`. Initializing `parent[0..maxDeadline]` takes `O(maxDeadline) <= O(N)`. Each of the `N` jobs performs at most two DSU `find` calls; with path compression (without union-by-rank), `N` finds take `O(N log N)` worst-case amortized (and `O(N * alpha(N))` practically). Overall runtime is dominated by `O(N log N)`.
  - **Complexity Pitfalls:** Claiming the DSU loop is strictly `O(N)` (it is `O(N * alpha(N))` / `O(N log N)` amortized) or forgetting to clamp `maxDeadline <= n`, which degrades initialization to `O(N log N + D)`.
- **Space Complexity:** `O(N)`
  - **Derivation:** `Job[] jobs` uses `O(N)`, `parent[maxDeadline + 1]` uses `O(min(N, maxDeadline)) <= O(N)`, Java's `TimSort` for object arrays uses up to `O(N)` temporary merge space, and iterative `find` uses `O(1)` stack space.
  - **Complexity Pitfalls:** Leaving `maxDeadline` unclamped breaks `O(N)` space (`O(N + D)`), and using recursive `find` adds up to `O(N)` hidden call-stack space that triggers `StackOverflowError`.

---

## Optimizations & Caveats
- **Iterative Two-Pass Path Compression (vs. Path Halving):** Two-pass `find` walks to `root` and then rewires every visited node directly to `root` in `O(1)` stack space. An equally fast 1-pass alternative is **path halving**:
  ```java
  while (parent[s] != s) {
      parent[s] = parent[parent[s]];
      s = parent[s];
  }
  return s;
  ```
- **Clamping at Source (`Math.min(n, deadline[i])`):** Enforces `job.deadline() <= maxDeadline <= n` as a single source of truth so `parent` never oversizes and `find` never goes out of bounds.
- **Optional Polish (SDE-3 Notes):**
  - Drop unused `id` from `Job` unless reconstructing the actual schedule.
  - Add `if (totalJobs == maxDeadline) break;` inside the loop to exit early once all slots `1..maxDeadline` are filled.
  - Lazy link `parent[availableSlot] = availableSlot - 1;` avoids the second `find` call during booking.
  - In a live interview, confirm whether `profit[i]` can be large enough for `totalProfit` to require `long`.

---

## Annotated Final Java Code

```java
class Solution {

    // Immutable carrier for sorting jobs by profit without losing their clamped deadline
    // (Note: `id` is unused for the count/profit output, but ready if schedule reconstruction is asked)
    private record Job(int id, int deadline, int profit) {}

    // Iterative two-pass path compression: returns the latest free slot <= s (0 if none).
    // Must be iterative (not recursive) because descending deadlines without union-by-rank
    // can build an uncompressed chain of length N - 1, causing StackOverflowError at N = 10^5.
    private int find(int[] parent, int s) {
        // Pass 1: Walk up to locate the root (the highest available slot <= s)
        int root = s;
        while (parent[root] != root) {
            root = parent[root];
        }

        // Pass 2: Rewire every visited node directly to `root` for future O(1) lookups
        while (parent[s] != root) {
            int next = parent[s]; // Save next link before overwriting parent[s]
            parent[s] = root;
            s = next;
        }

        return root;
    }

    public ArrayList<Integer> jobSequencing(int[] deadline, int[] profit) {
        int n = deadline.length;
        int maxDeadline = 0;

        Job[] jobs = new Job[n];
        for (int i = 0; i < n; i++) {
            // Clamp upfront to `n`: at most `n` unit-time jobs can ever be scheduled.
            // Clamping here (not just maxDeadline) prevents OOM and ArrayIndexOutOfBoundsException
            // when any deadline[i] > n, guaranteeing true O(N) space.
            int clampedDeadline = Math.min(n, deadline[i]);
            jobs[i] = new Job(i + 1, clampedDeadline, profit[i]);
            maxDeadline = Math.max(maxDeadline, clampedDeadline);
        }

        // Greedy order: process highest-profit jobs first; comparingInt avoids subtraction overflow.
        // Dominates overall time complexity at O(N log N).
        Arrays.sort(jobs, Comparator.comparingInt(Job::profit).reversed());

        // DSU state: parent[i] = i means slot `i` is free; index 0 is the "no slot left" sentinel.
        int[] parent = new int[maxDeadline + 1];
        for (int i = 0; i <= maxDeadline; i++) {
            parent[i] = i;
        }

        int totalProfit = 0;
        int totalJobs = 0;

        for (Job job : jobs) {
            int availableSlot = find(parent, job.deadline());

            if (availableSlot > 0) {
                // Book `availableSlot` by redirecting it to the latest free slot strictly before it
                parent[availableSlot] = find(parent, availableSlot - 1);
                totalProfit += job.profit();
                totalJobs++;
                // Optional early exit: if (totalJobs == maxDeadline) break;
            }
        }

        ArrayList<Integer> ans = new ArrayList<>();
        ans.add(totalJobs);
        ans.add(totalProfit);
        return ans;
    }
}
```

---

## Tiered Follow-Ups (To Solve Later)
- **Easy — Reconstruct the Actual Schedule:** Instead of only returning `[totalJobs, totalProfit]`, return the exact sequence of `jobId`s executed in chronological order (time slots `1..maxDeadline`). How do you use `Job.id` and `availableSlot` to record and emit the schedule in `O(N)` extra time without touching the DSU logic?
- **Medium — Solve Without DSU (Min-Heap Pivot):** Solve the same problem in `O(N log N)` *without* Disjoint Set Union. How does sorting by **deadline ascending** and maintaining a min-heap of chosen profits (evicting the lowest-profit job whenever `heap.size() > job.deadline`) match the exact same optimal profit, and how does it compare to DSU on memory and cache locality?
- **Hard — Variable Job Durations (`duration[i]`):** Each job `i` now takes `duration[i]` time units (not 1 unit) and must finish on or before `deadline[i]`.
  1. Why does greedy profit-first + DSU fail immediately when durations differ?
  2. If every job has profit `1` (maximize job count—*Course Schedule III*), how does sorting by deadline + a **max-heap** of durations solve it in `O(N log N)`?
  3. With arbitrary profits *and* arbitrary durations, why does the problem become NP-hard, and what is the pseudo-polynomial DP state `(i, currentTime)` after sorting by deadline?