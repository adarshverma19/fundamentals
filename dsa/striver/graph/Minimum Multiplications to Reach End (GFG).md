# Minimum Multiplications to Reach End (GFG)

- **Target:** SDE-3
- **Pattern:** Shortest Path
- **Sub-pattern:** Implicit Unweighted Directed Graph BFS (Modular State Space)
- **Complexity:** `Time: O(M * N)` | `Space: O(M)` *(where `M = MOD = 1000`, `N = arr.length`)*

## Quick-Brush Revision Note
Treat every residue `0 .. MOD - 1` as a vertex in an implicit directed graph where multiplying by any `arr[i]` modulo `MOD` is an unweighted (`cost = 1`) edge. Run a FIFO `ArrayDeque` BFS from `start` with `dist[MOD]` initialized to `INF`; because every step costs `1`, states are discovered in non-decreasing step order, allowing immediate return of `steps + 1` the instant `end` is generated.

---

## Problem Statement
Given two integers `start` and `end`, along with an array of integers `arr[]`. In one operation, you can multiply the current value by any element from `arr[]`, and then take the result modulo `1000` to obtain a new value.

Find the minimum number of steps required to reach `end` starting from `start`. If it is not possible to reach `end`, return `-1`.

### Examples
- **Input:** `arr[] = [2, 5, 7]`, `start = 3`, `end = 30`
  - **Output:** `2`
  - **Explanation:**
    - Step 1: `(3 * 2) % 1000 = 6`
    - Step 2: `(6 * 5) % 1000 = 30`
- **Input:** `arr[] = [3, 4, 65]`, `start = 7`, `end = 175`
  - **Output:** `4`
  - **Explanation:**
    - Step 1: `(7 * 3) % 1000 = 21`
    - Step 2: `(21 * 3) % 1000 = 63`
    - Step 3: `(63 * 65) % 1000 = 4095 % 1000 = 95`
    - Step 4: `(95 * 65) % 1000 = 6175 % 1000 = 175`

### Constraints
- $1 \le \text{arr.size()}, \text{arr}[i] \le 10^3$
- $0 \le \text{start}, \text{end} < 10^3$

---

## Key Takeaways
- **Trigger / Signal:** Minimum number of uniform-cost state transitions (`+1` step per operation) bounded inside a finite residue space (`% MOD`), where no explicit adjacency list is given.
- **Core Insight (1-liner):** Modulo arithmetic collapses an infinite number line into at most `MOD` vertices (`0..MOD-1`); because every transition costs `1`, a plain FIFO `ArrayDeque` BFS finds the shortest path without Dijkstra's `PriorityQueue` overhead.
- **Trap / Edge Case:**
  1. **`start == end` upfront guard:** Must return `0` *before* entering BFS; otherwise early-exit inside the neighbor loop only triggers after at least `1` multiplication (wrongly returning a non-zero cycle length or `-1`).
  2. **Overflow under larger `MOD` variants:** Under current constraints (`MOD = 1000`, `arr[i] <= 10^3`), `number * arr[i] <= 999,000` fits safely in `int`. On the older GFG variant (`MOD = 100_000`, `arr[i] <= 10^5`), `int` multiplication overflows (`10^10 > Integer.MAX_VALUE`)—requiring `(int) (((long) number * arr[i]) % MOD)`.
  3. **Naming constants by role, not value:** Name the state bound `MOD` rather than `THOUSAND` so the code stays accurate if the modulus changes.

---

## Step-by-Step Explanation
1. **Upfront Zero-Step Guard:** If `start == end`, return `0` immediately without allocating `dist[]` or a queue.
2. **Initialize State Space:** Allocate `int[] dist = new int[MOD]` representing vertices `0..MOD-1`, fill with `INF` (`Integer.MAX_VALUE`), and set `dist[start] = 0`.
3. **Seed the FIFO Frontier:** Create an `ArrayDeque<NodePath>` and enqueue `NodePath(0, start)`. Because every edge adds exactly `+1` step, the queue stays sorted in non-decreasing order of `steps`.
4. **Expand Implicit Neighbors:** While the queue is non-empty, poll `(steps, number)` and iterate over every multiplier `arr[i]` to compute `newNumber = (number * arr[i]) % MOD`.
5. **Early Return on Discovery:** If `newNumber == end`, immediately return `steps + 1`. Because the queue expands level by level, the first transition that lands on `end` is guaranteed optimal.
6. **Relax & Enqueue Unvisited States:** If `steps + 1 < dist[newNumber]` (which holds only on the very first discovery of `newNumber`), update `dist[newNumber] = steps + 1` and offer `NodePath(steps + 1, newNumber)` to the queue.
7. **Unreachable Fallback:** If the queue empties without reaching `end` (e.g., `end` is not in the multiplicative closure of `start` modulo `MOD`), return `-1`.

---

## Time & Space Complexity
- **Time Complexity:** `O(M * N)` *(where `M = MOD`, `N = arr.length`)*
  - **Derivation:** Initializing `dist[M]` takes `O(M)`. Because edge weights are uniform (`1`), each state `0..M-1` improves `dist[state]` and enters the queue **at most once**. For each of the at most `M` popped states, the inner loop iterates through all `N` multipliers in `arr`, giving `O(M * N)` total edge evaluations.
  - **Complexity Pitfalls:**
    - **Claiming `O(1)` or `O(1000)`:** Drops the input variable `N = arr.length`. Even with fixed `M = 1000`, the runtime scales linearly with `N`, and parameterizing as `O(M * N)` accurately reflects scaling when `MOD` grows (e.g., `10^5`).
    - **Using `PriorityQueue` unnecessarily:** Adds a redundant `log M` factor (`O(M * N * log M)`) when FIFO `ArrayDeque` already preserves monotonic step order.
- **Space Complexity:** `O(M)`
  - **Derivation:** `dist[]` has fixed size `M`, and since each residue enters the queue at most once, the `ArrayDeque` holds at most `M` elements at any point. No explicit adjacency list is built.
  - **Complexity Pitfalls:**
    - **Building an explicit `adj` list upfront:** Precomputing edges for all `M` states takes `O(M * N)` extra space and builds transitions for states that are never even reachable from `start`. Generating neighbors on the fly keeps space strictly `O(M)`.

---

## Optimizations & Caveats
- **Early Return on Discovery (`if (newNumber == end) return steps + 1;`):**
  - **What it saves:** Terminates BFS the instant `end` is first generated, skipping the remaining multipliers of the current state and the rest of the current/final BFS layer.
  - **Why it works mathematically:** Uniform edge weight (`+1`) + FIFO `ArrayDeque` guarantees that all states at distance `d` are expanded before any state at distance `d + 1`; therefore, the first transition reaching `end` always achieves the minimum possible step count.
  - **When it breaks (Caveat):**
    1. Requires `if (start == end) return 0;` upfront, otherwise `start == end` misses the `0`-step answer.
    2. Breaks immediately if multipliers have **non-uniform positive costs** (`cost[i]`)—for weighted transitions, you must switch to a `PriorityQueue` and move early exit to `poll()`.
- **Optional Preprocessing for Large / Duplicate `arr`:**
  - **What it saves:** Deduplicating `arr[i] % MOD` (and dropping `1`, which only creates self-loops) caps the effective branching factor at `min(N, M)`, bounding runtime to `O(N + M * min(N, M))` when `N >> M`.
  - **Caveat:** Unnecessary when `N <= M` with small constants, as the `HashSet`/`boolean[MOD]` setup overhead isn't needed unless duplicates are dense.

---

## Annotated Final Java Code

```java
class Solution {

  // Named by domain role (`MOD`), not literal value (`THOUSAND`), so modulus changes stay clean
  private static final int MOD = 1000;
  private static final int INF = Integer.MAX_VALUE;

  // Immutable BFS state holding step count and current residue in [0, MOD - 1]
  private record NodePath(int steps, int number) {}

  public int minSteps(int[] arr, int start, int end) {
    // Mandatory upfront guard: early return inside the loop only catches steps >= 1,
    // so skipping this would wrongly force at least one multiplication when start == end
    if (start == end) return 0;

    // Implicit graph has exactly MOD vertices (0 .. MOD - 1); Space: O(M)
    // dist[x] tracks minimum steps to reach residue x (acts as both distance table and visited guard)
    int[] dist = new int[MOD];
    Arrays.fill(dist, INF);
    dist[start] = 0;

    // FIFO ArrayDeque replaces Dijkstra's PriorityQueue because every edge has uniform weight 1:
    // states pop in non-decreasing order of `steps`, avoiding O(log M) heap overhead
    Queue<NodePath> q = new ArrayDeque<>();
    q.offer(new NodePath(0, start));

    // Each residue [0 .. MOD - 1] is relaxed and enqueued at most once -> at most M pops total
    while (!q.isEmpty()) {
      NodePath np = q.poll();
      int steps = np.steps();
      int number = np.number();

      // Generate implicit directed edges on the fly (avoids O(M * N) adjacency list memory)
      // Total inner-loop iterations across the whole BFS: O(M * N) time
      for (int i = 0; i < arr.length; i++) {
        // Safe in 32-bit int under current constraints: max product is 999 * 1000 = 999,000 << 2.14e9
        // CAVEAT: If MOD or arr[i] scales to 10^5, widen to `(int) (((long) number * arr[i]) % MOD)`
        int newNumber = (number * arr[i]) % MOD;

        // Safe discovery-time early exit: uniform unit weight guarantees first arrival is optimal
        // CAVEAT: Must move to poll() if edges ever have variable weights
        if (newNumber == end) return steps + 1;

        // Strict `<` ensures each residue enters the queue at most once (no stale-entry check needed)
        if (steps + 1 < dist[newNumber]) {
          dist[newNumber] = steps + 1;
          q.offer(new NodePath(steps + 1, newNumber));
        }
      }
    }

    // Queue exhausted without generating `end` -> unreachable in the modular state graph
    return -1;
  }
}
```

---

## Tiered Follow-Ups (To Solve Later)
- **Easy:** *Suppose the constraints scale up so `MOD = 100_000`, `arr[i] <= 10^5`, and `arr.length <= 10^5` with many duplicate values (or duplicate residues mod `MOD`).* What silently overflows in your current code, and how does preprocessing `arr` (deduplicating `x % MOD` and dropping `1`) prevent a TLE?
- **Medium:** *Suppose each multiplier `arr[i]` now carries a positive weight `cost[i] >= 1` instead of costing `1` step, and you must find the **minimum total cost** to reach `end`.* What changes in your queue and relaxation structure, and why must you remove `if (newNumber == end) return ...` from the neighbor loop and move termination to `poll()`?
- **Hard:** *Suppose `MOD` is $10^6$ and `arr.length <= 10`, and an interviewer asks whether **Bidirectional BFS** (expanding from both `start` and `end`) can shrink the search space.* Why can't you simply divide backwards from `end` using a modular inverse when $\gcd(\text{arr}[i], \text{MOD}) > 1$, and how does the number of pre-images of a state $y$ under $x \cdot a \equiv y \pmod{M}$ affect whether backward expansion is even feasible?