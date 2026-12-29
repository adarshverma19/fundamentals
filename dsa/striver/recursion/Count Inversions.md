# GFG: Count Inversions

- **Link:** [GeeksforGeeks - Count Inversions](https://www.geeksforgeeks.org/problems/inversion-of-array-1587115620/1)
- **Target:** SDE-2 / SDE-3
- **Pattern:** Divide and Conquer
- **Sub-pattern:** Modified Merge Sort (Cross-Partition Counting)
- **Complexity:** `Time: O(N log N)` | `Space: O(N)`

## Quick-Brush Revision Note
Run a top-down Merge Sort using a single pre-allocated scratch buffer `temp` of size `N`. Whenever `arr[first] > arr[second]` during the merge of two sorted halves `[left..mid]` and `[mid+1..right]`, every remaining element in `[first..mid]` is also strictly greater than `arr[second]`, adding `mid - first + 1` cross-inversions in `O(1)`. Skip the merge entirely if `arr[mid] <= arr[mid + 1]`, and use `<=` for the left-pick comparison so equal elements are never counted as inversions.

---

## Problem Statement
Given an array of integers `arr[]`. You have to find the **Inversion Count** of the array.
Inversion count is the number of pairs of elements `(i, j)` such that `i < j` and `arr[i] > arr[j]`.

### Examples
- **Input:** `arr[] = [2, 4, 1, 3, 5]`
  - **Output:** `3`
  - **Explanation:** The sequence `2, 4, 1, 3, 5` has three inversions: `(2, 1)`, `(4, 1)`, `(4, 3)`.
- **Input:** `arr[] = [2, 3, 4, 5, 6]`
  - **Output:** `0`
  - **Explanation:** As the sequence is already sorted, there is no inversion count.
- **Input:** `arr[] = [10, 10, 10]`
  - **Output:** `0`
  - **Explanation:** As all the elements of the array are the same, there is no inversion count.

### Constraints
- `1 <= arr.size() <= 10^5`
- `1 <= arr[i] <= 10^4`

---

## Key Takeaways
- **Trigger / Signal:** Counting pairs `(i, j)` with `i < j` that satisfy an order-violation predicate (`arr[i] > arr[j]`) on an array of size `N <= 10^5` (eliminating `O(N^2)` brute force).
- **Core Insight (1-liner):** Sorting both halves preserves all cross-partition index relationships (`i` in left half `<` `j` in right half) while letting a single comparison `arr[first] > arr[second]` batch-count `mid - first + 1` inversions at once.
- **Trap / Edge Case:**
  1. **Base case for `N < 2`:** Must return `0`, not `N` (a 1-element array has `0` inversions).
  2. **Duplicates (`<=` vs `<`):** Must pick from the left half when `arr[first] <= arr[second]`; using `<` miscounts equal pairs as inversions and breaks sort stability.
  3. **32-bit `int` overflow (interview note):** Max inversions is `N * (N - 1) / 2` (~`5 * 10^9` at `N = 10^5`), which exceeds `Integer.MAX_VALUE`. GFG locks the return type to `int`, but in a live interview proactively call this out and use `long`.

---

## Step-by-Step Explanation
1. **Upfront Guard & Scratch Buffer Setup:**
   - Check `if (N < 2) return 0;` (add `arr == null` in a live interview).
   - Allocate a single reusable `int[] temp = new int[N]` once at the top level to avoid per-merge allocations.
2. **Divide & Conquer Recursion (`mergeSortAndCount`):**
   - Base case: `left >= right` represents a 0- or 1-element range, contributing `0` inversions.
   - Split at `mid = left + (right - left) / 2` and recursively count left-half inversions (`[left..mid]`) and right-half inversions (`[mid+1..right]`).
   - **Early-Exit Pruning:** After both halves return sorted, if `arr[mid] <= arr[mid + 1]`, the combined range `[left..right]` is already sorted with `0` cross-inversions—return immediately without calling `merge`.
3. **Cross-Inversion Merge (`merge`) & Copy-Back:**
   - Maintain two pointers `first = left` and `second = mid + 1` scanning the two sorted halves into `temp[writeIndex]`.
   - If `arr[first] <= arr[second]`, write `arr[first++]` (no inversion).
   - Otherwise (`arr[first] > arr[second]`), write `arr[second++]` and add `mid - first + 1` to `inversions`, since `arr[first..mid]` is sorted in non-decreasing order.
   - Flush any remaining elements from either half into `temp`, then copy `temp[left..right]` back into `arr[left..right]` using `System.arraycopy`.

---

## Time & Space Complexity
- **Time Complexity:** `O(N log N)`
  - **Derivation:** Follows the recurrence $T(N) = 2T(N/2) + O(N)$. The recursion tree has $\lceil \log_2 N \rceil$ levels and each level touches every element at most once during `merge` and `System.arraycopy`, giving $\Theta(N \log N)$ worst-case time (and $O(N)$ best-case time on already-sorted arrays thanks to the `arr[mid] <= arr[mid + 1]` check).
  - **Complexity Pitfalls:** Allocating `new int[right - left + 1]` inside every `merge` call doesn't change the asymptotic bound, but creates $O(N)$ temporary heap objects and heavy GC pressure.
- **Space Complexity:** `O(N)`
  - **Derivation:** `O(N)` auxiliary space for the single pre-allocated `temp` array plus `O(log N)` call-stack frames for top-down recursion, simplifying to `O(N)`.
  - **Complexity Pitfalls:** Forgetting to state the `O(log N)` recursion stack component in interviews, or overlooking that sorting `arr` in place mutates caller input (if mutation is disallowed, cloning `arr` adds another `O(N)` buffer without changing the asymptotic bound).

---

## Optimizations & Caveats
- **Single Reusable `temp` Array:** Pre-allocating `temp` once eliminates `O(N)` array allocations across recursive calls, reducing GC overhead and improving cache locality.
- **Already-Sorted Early Exit (`arr[mid] <= arr[mid + 1]`):** Exploits the invariant that both `[left..mid]` and `[mid+1..right]` are sorted upon return from recursion. If the max of the left half is `<=` the min of the right half, zero cross-inversions exist and no merge or copy-back is needed—dropping runtime on sorted inputs from `O(N log N)` to `O(N)`.
- **`System.arraycopy` Intrinsic:** Replaces the manual element-by-element copy-back loop with a JVM-optimized native block copy.
- **In-Place Mutation Caveat:** This implementation sorts `arr` in place. In a real interview, clarify whether input mutation is permitted; if not, operate on `arr.clone()`.

---

## Annotated Final Java Code

```java
class Solution {
    public int inversionCount(int arr[]) {
        int N = arr.length;
        // Base-case trap: a 0- or 1-element array has 0 inversions (never return N).
        // Live interview note: also guard `arr == null` and confirm if `long` return
        // or defensive `arr.clone()` (to avoid mutating input) is expected.
        if (N < 2) return 0;

        // Pre-allocate a single O(N) scratch buffer to avoid O(N) heap allocations
        // and GC churn inside recursive merge calls.
        int[] temp = new int[N];

        return mergeSortAndCount(0, N - 1, arr, temp);
    }

    private int mergeSortAndCount(int left, int right, int[] arr, int[] temp) {
        if (left >= right) return 0;

        // Overflow-safe midpoint calculation
        int mid = left + (right - left) / 2;
        int inversions = 0;

        // 1. Count inversions strictly inside left and right halves (both halves return sorted)
        inversions += mergeSortAndCount(left, mid, arr, temp);
        inversions += mergeSortAndCount(mid + 1, right, arr, temp);

        // Early-exit optimization: both halves are sorted, so if max(left) <= min(right),
        // there are 0 cross-inversions and [left..right] is already sorted.
        if (arr[mid] <= arr[mid + 1]) return inversions;

        // 2. Count cross-partition inversions while merging the two sorted halves
        inversions += merge(left, mid, right, arr, temp);

        return inversions;
    }

    private int merge(int left, int mid, int right, int[] arr, int[] temp) {
        int first = left;
        int second = mid + 1;
        int writeIndex = left;
        int inversions = 0;

        // Core invariant: arr[left..mid] and arr[mid+1..right] are each sorted,
        // and every index in the left half is strictly less than every index in the right half.
        while (first <= mid && second <= right) {
            // Must use `<=` (not `<`) so duplicate values are NOT counted as inversions
            // and relative order (stability) is preserved.
            if (arr[first] <= arr[second]) {
                temp[writeIndex++] = arr[first++];
            } else {
                temp[writeIndex++] = arr[second++];
                // Since arr[first..mid] is sorted and arr[first] > arr[second],
                // all remaining elements from `first` through `mid` form inversions with arr[second].
                inversions += mid - first + 1;
            }
        }

        // Flush remaining elements from whichever half wasn't exhausted
        while (first <= mid) {
            temp[writeIndex++] = arr[first++];
        }
        while (second <= right) {
            temp[writeIndex++] = arr[second++];
        }

        // Copy merged sorted segment back into `arr` using JVM intrinsic block copy
        System.arraycopy(temp, left, arr, left, right - left + 1);

        return inversions;
    }
}
```

---

## Tiered Follow-Ups (To Solve Later)
- **Easy — Global vs. Local Inversions:** Suppose you only need a `boolean` telling whether total (global) inversions equal adjacent (local) inversions (`arr[i] > arr[i + 1]`). Can you beat `O(N log N)` time and `O(N)` space? What invariant lets you do it in a single `O(N)` pass with `O(1)` extra space?
- **Medium — Scaled Condition (`arr[i] > 2 * arr[j]`):** Change the inversion condition to `i < j` and `arr[i] > 2 * arr[j]`, where `arr[i]` can be any signed 32-bit integer (including negatives and `Integer.MIN_VALUE` / `Integer.MAX_VALUE`). Why does counting inline inside the existing `merge` comparison break, and how do you modify the algorithm while keeping `O(N log N)` time?
- **Hard — Streaming & Dynamic Updates:** Instead of a static array, numbers arrive continuously in an unbounded stream (or the array must support interleaved `update(index, newVal)` and `getInversionCount()` operations). Merge sort is offline and would cost `O(N log N)` per query—what data structure(s) would you switch to, how would you handle unbounded value ranges, and what are the exact time/space complexities per operation?