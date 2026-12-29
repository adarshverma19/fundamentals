# LeetCode 344 — Reverse String

> [!info] Problem  
> Given a character array `s`, reverse the array **in-place**.

**Pattern:** Two Pointers / In-place Array Manipulation  
**Difficulty:** Easy  
**LeetCode:** 344

---

# 🪜 Rung 1 — Play the Problem by Hand

Example:

```text
[h, e, l, l, o]
```

Desired result:

```text
[o, l, l, e, h]
```

### Observation

We can reverse the array by:

1. Swapping the first and last characters.
    
2. Moving inward from both sides.
    
3. Continuing until we reach the middle.
    

Example:

```text
[h, e, l, l, o]
 ↑           ↑
 L           R

swap

[o, e, l, l, h]
    ↑       ↑
    L       R

swap

[o, l, l, e, h]
```

---

# 🪜 Rung 2 — Find the Structure

After swapping the first and last characters, those two positions are solved permanently.

The remaining problem is:

```text
reverse(left + 1, right - 1)
```

So the problem naturally reduces to a smaller version of itself.

Recursive structure:

```text
reverse(0, 4)
    ↓
swap(0, 4)
    ↓
reverse(1, 3)
    ↓
swap(1, 3)
    ↓
reverse(2, 2)
```

---

# 🪜 Rung 3 — Define the Minimal State

Initially, the state was described as:

```text
reverse(left, right)
```

### Correct state definition

> `reverse(left, right)` means: reverse the portion of the character array from index `left` through index `right`, inclusive.

Important distinction:

**State** describes the current subproblem.

It does **not** describe how we solve it.

---

# 🪜 Rung 4 — Base Case

We move:

```text
left++
right--
```

Eventually:

### Odd-length array

```text
left == right
```

One character remains in the middle. It is already correctly positioned.

### Even-length array

```text
left > right
```

The pointers have crossed.

Therefore the combined base condition is:

```text
left >= right
```

---

# 🪜 Rung 5 — Complexity Budget

For an array of size `n`, approximately:

```text
n / 2
```

swaps are performed.

Each swap takes `O(1)`.

Therefore:

```text
Time = O(n)
```

### Recursive version

The recursion depth is approximately:

```text
n / 2
```

Therefore:

```text
Recursive stack space = O(n)
```

---

# 🪜 Rung 6 — Challenge the Obvious Approach

The problem naturally supports recursion:

```text
reverse(left, right)
    swap(left, right)
    reverse(left + 1, right - 1)
```

But recursion does not provide any computational advantage.

The only state being passed between recursive calls is:

```text
left
right
```

Therefore, the recursion stack can be replaced with two ordinary variables.

This gives us an iterative solution.

### Key insight

> If recursion is only being used to repeatedly update a small amount of state, ask whether the call stack can be replaced by iteration.

---

# 🪜 Rung 7 — Pattern Recognition

The problem is fundamentally:

> Reverse an array in-place by processing elements from both ends.

This suggests:

```text
Two Pointers
```

The two pointers move toward each other:

```text
left  → → →
right ← ← ←
```

---

# 🪜 Rung 8 — Derive the Algorithm

Maintain:

```text
left = 0
right = n - 1
```

While the two pointers haven't crossed:

```text
swap(s[left], s[right])

left++
right--
```

Pseudocode:

```text
left = 0
right = n - 1

while left < right:
    swap(s, left, right)
    left++
    right--
```

---

# 🪜 Rung 9 — Correctness / Invariant

### Invariant

> After every iteration, all positions outside `[left, right]` are already in their final correct positions and will never be modified again.

Example:

```text
[a, b, c, d, e, f]
 ↑           ↑
 L           R
```

After swapping:

```text
[f, b, c, d, e, a]
 ↑           ↑
done        done
```

The remaining problem is:

```text
[b, c, d, e]
```

So we shrink the active interval:

```text
left++
right--
```

Eventually:

```text
left >= right
```

At that point, every position is correctly placed.

Therefore the algorithm correctly reverses the array.

---

# 🪜 Rung 10 — Implementation Plan

1. Set `left = 0`.
    
2. Set `right = s.length - 1`.
    
3. While `left < right`:
    
    - Swap `s[left]` and `s[right]`.
        
    - Increment `left`.
        
    - Decrement `right`.
        
4. Stop when the pointers meet or cross.
    

---

# 🪜 Rung 11 — Initial Code

This is my original submitted code:

```java
class Solution {
    public void reverseString(char[] s) {
        int left = 0, right = s.length - 1;

        while (left < right) {
            swap(s, left, right);
            left++;
            right--;
        }
    }

    public void swap(char[] s, int x, int y) {
        char temp = s[x];
        s[x] = s[y];
        s[y] = temp;
    }
}
```

---

# 🪜 Rung 12 — Code Review

## Correctness

**Correct.**

The implementation maintains the invariant:

```text
Everything outside [left, right] is already solved.
```

Each iteration permanently places two characters.

---

## Edge Cases

The implementation naturally handles:

```text
[]
```

No iterations.

```text
[a]
```

No iterations.

```text
[a, b]
```

One swap.

```text
[a, b, c]
```

One swap; the middle character remains untouched.

No special-case handling is required.

---

## Algorithm

Optimal.

The standard in-place two-pointer solution is used.

```text
Time  = O(n)
Space = O(1)
```

---

## Code Quality

Good:

```java
int left = 0, right = s.length - 1;
```

Clear initialization.

Good:

```java
while (left < right)
```

Correct and concise stopping condition.

Good:

```java
swap(s, left, right);
left++;
right--;
```

The main algorithm is immediately understandable.

---

## Minor Improvement

The helper method:

```java
public void swap(...)
```

could be:

```java
private void swap(...)
```

because it is an implementation detail.

This is purely a code-quality/encapsulation improvement and has no effect on the algorithm.

---

# 🪜 Rung 13 — Improved Code

```java
class Solution {
    public void reverseString(char[] s) {
        int left = 0;
        int right = s.length - 1;

        while (left < right) {
            swap(s, left, right);
            left++;
            right--;
        }
    }

    private void swap(char[] s, int left, int right) {
        char temp = s[left];
        s[left] = s[right];
        s[right] = temp;
    }
}
```

The algorithm itself did **not** need improvement.

The only change is better encapsulation of the helper method.

---

# 🪜 Rung 14 — Dry Run

Input:

```text
[h, e, l, l, o]
```

### Iteration 1

```text
left = 0
right = 4
```

Swap:

```text
[h, e, l, l, o]
 ↓
[o, e, l, l, h]
```

Move pointers:

```text
left = 1
right = 3
```

### Iteration 2

Swap:

```text
[o, e, l, l, h]
 ↓
[o, l, l, e, h]
```

Move:

```text
left = 2
right = 2
```

Condition:

```text
left < right
2 < 2 → false
```

Final:

```text
[o, l, l, e, h]
```

---

# 🪜 Rung 15 — Pattern Extraction

## Trigger

When a problem asks to:

- reverse an array/string
    
- modify it in-place
    
- process symmetric positions
    

Think:

> **Two pointers moving inward.**

### Template

```java
int left = 0;
int right = arr.length - 1;

while (left < right) {
    swap(arr, left, right);
    left++;
    right--;
}
```

### Invariant

> Everything outside `[left, right]` is already correctly positioned.

### Complexity

```text
Time:  O(n)
Space: O(1)
```

---

# ⚠️ Common Candidate Mistakes

## 1. Creating another array

```java
char[] result = new char[s.length];
```

This uses `O(n)` extra space and is unnecessary.

---

## 2. Using recursion without considering the stack

Recursive solution:

```text
Time:  O(n)
Space: O(n)
```

The iterative version achieves:

```text
Time:  O(n)
Space: O(1)
```

---

## 3. Incorrect stopping condition

Using something like:

```java
while (left <= right)
```

causes an unnecessary self-swap when the pointers meet.

It doesn't break correctness for a simple swap, but:

```java
left < right
```

better expresses the fact that we only need to swap **pairs**.

---

## 4. Overcomplicating odd/even lengths

No separate handling is necessary.

```java
while (left < right)
```

handles both.

---

# 🧠 Recursion Connection

This problem was useful because we first derived the recursive formulation:

```text
reverse(left, right)
    swap(left, right)
    reverse(left + 1, right - 1)
```

Then recognized:

```text
Only state:
left, right
```

Therefore:

```text
Recursive state
      ↓
Call stack stores state
      ↓
Replace stack with variables
      ↓
Iterative two-pointer solution
```

This is an important general pattern.

---

# 📝 Interview Explanation

A strong interview explanation:

> "I'll use two pointers, one at the beginning and one at the end of the array. At each iteration, I'll swap the characters at those positions and move both pointers toward the center. After every iteration, the characters outside the `[left, right]` range are permanently in their final positions. When the pointers meet or cross, the entire array has been reversed. The algorithm takes O(n) time and O(1) auxiliary space."

---

# 🏆 Interview Verdict

**SDE-2/SDE-3 verdict: Strong Pass ✅**

|Area|Result|
|---|---|
|Problem understanding|🟢 Strong|
|State definition|🟢 Strong|
|Pattern recognition|🟢 Strong|
|Algorithm|🟢 Optimal|
|Correctness|🟢 Correct|
|Complexity|🟢 Correct|
|Edge cases|🟢 Handled|
|Code quality|🟢 Clean|
|Optimization|🟢 Optimal|
|Interview explanation|🟢 Good|

### Overall

**No substantive algorithmic correction was required.**

The most valuable part wasn't the final code. It was the reasoning progression:

```text
Play by hand
    ↓
Symmetric swaps
    ↓
Smaller subproblem
    ↓
Define state: (left, right)
    ↓
Base case: left >= right
    ↓
Recursive formulation
    ↓
Recognize recursion adds no benefit
    ↓
Replace call stack with variables
    ↓
Two-pointer iterative solution
    ↓
Prove invariant
    ↓
O(n) time / O(1) space
```

---

# 🔑 Key Takeaway

> **When two boundaries define the unsolved portion of an array, ask whether the problem can be solved by shrinking those boundaries toward each other.**

This is the first **pattern trigger** to add to the DSA toolbox.