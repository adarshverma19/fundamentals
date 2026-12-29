# LeetCode 125 — Valid Palindrome

> [!info] Problem  
> Given a string `s`, determine whether it is a palindrome after:
> 
> - ignoring all non-alphanumeric characters
>     
> - treating uppercase and lowercase letters as equivalent
>     

**Pattern:** Two Pointers + Skip Irrelevant Elements  
**Difficulty:** Easy  
**LeetCode:** 125

---

# 🪜 Rung 1 — Understand & Play

## Problem in my own words

We need to determine whether the string reads the same from left to right and right to left after:

1. Ignoring non-alphanumeric characters.
    
2. Treating uppercase and lowercase as equivalent.
    

Example:

```text
"A man, a plan, a canal: Panama"
```

becomes conceptually:

```text
"amanaplanacanalpanama"
```

which is a palindrome.

---

## Manual approach

Use two indices:

```text
left = 0
right = s.length - 1
```

Compare characters from both ends.

If they match:

```text
left++
right--
```

Continue until:

```text
left >= right
```

But if either side points to a non-alphanumeric character, skip it.

Example:

```text
"a!b@c#b!a"
 ↑         ↑
 L         R
```

The `!`, `@`, `#` etc. don't participate in the palindrome.

So:

```text
left  → next alphanumeric
right → previous alphanumeric
```

Then compare.

---

# 🪜 Rung 2 — Model the Problem

## State

Define:

```text
check(left, right)
```

as:

> Determine whether the relevant portion of the string between `left` and `right` is a palindrome, assuming everything outside that range has already been verified.

The minimal state is therefore:

```text
(left, right)
```

No history of previously checked characters is necessary.

---

## What makes a comparison meaningful?

Before comparing:

```text
s[left]
s[right]
```

both characters must be alphanumeric.

Therefore:

```text
while left points to a non-alphanumeric:
    left++

while right points to a non-alphanumeric:
    right--
```

Only after this should we compare.

---

## Case normalization

The problem treats:

```text
'A' == 'a'
'B' == 'b'
...
```

So both characters need to be normalized to the same case before comparison.

Conceptually:

```text
lowercase(s[left]) == lowercase(s[right])
```

---

## Alternative: Clean the string first

A straightforward solution would be:

```text
1. Remove non-alphanumeric characters
2. Convert everything to lowercase
3. Reverse the cleaned string
4. Compare
```

This works, but requires additional storage.

```text
Time  = O(n)
Space = O(n)
```

We don't actually need the cleaned string.

We can process the original string directly.

---

# 🪜 Rung 3 — Derive & Prove

## Algorithm

```text
left = 0
right = n - 1

while left < right:

    move left forward until it points to an alphanumeric character

    move right backward until it points to an alphanumeric character

    compare the normalized characters

    if they are different:
        return false

    left++
    right--

return true
```

---

## Correctness / Invariant

### Invariant

> Everything outside `[left, right]` has already been correctly verified as part of the palindrome.

Example:

```text
[a, b, c, d, e, f]
 ↑           ↑
 L           R
```

If:

```text
a == f
```

then those two characters are permanently verified.

We can safely move inward:

```text
    [b, c, d, e]
     ↑       ↑
     L       R
```

The same reasoning applies repeatedly.

If we ever find:

```text
normalized(s[left]) != normalized(s[right])
```

then the string cannot be a palindrome.

If all relevant pairs match until:

```text
left >= right
```

then every relevant character pair has been verified.

Therefore the string is a palindrome.

---

# Complexity

```text
Time  = O(n)
Space = O(1)
```

### Why isn't the nested loop O(n²)?

The code contains nested loops:

```java
while (...) {
    while (...) {
        left++;
    }

    while (...) {
        right--;
    }
}
```

But `left` only moves forward and `right` only moves backward.

Across the **entire execution**:

```text
left movements  ≤ n
right movements ≤ n
```

Therefore:

```text
O(n) + O(n) = O(n)
```

### Important complexity lesson

> **Nested loops do not automatically mean O(n²). Analyze how many times the loop variables can move across the entire execution.**

This is especially important for:

- Two pointers
    
- Sliding window
    
- Monotonic stack
    
- Some graph algorithms
    

---

# 🪜 Rung 4 — Code & Review

## My Initial Code

```java
class Solution {
    public boolean isPalindrome(String s) {
        int left = 0, right = s.length() - 1;

        while (left < right) {
            while (!isAlphanumeric(s.charAt(left)) && left < right)
                left++;

            while (!isAlphanumeric(s.charAt(right)) && left < right)
                right--;

            if (left < right &&
                Character.toLowerCase(s.charAt(left)) !=
                Character.toLowerCase(s.charAt(right)))
                return false;

            left++;
            right--;
        }

        return true;
    }

    private boolean isAlphanumeric(char c) {
        return (c >= 65 && c <= 90) ||
               (c >= 97 && c <= 122) ||
               (c >= 48 && c <= 57);
    }
}
```

---

# Code Review

## Correctness

**Correct.**

The implementation correctly handles:

- spaces
    
- punctuation
    
- uppercase letters
    
- lowercase letters
    
- digits
    
- odd-length strings
    
- even-length strings
    
- empty strings
    
- strings containing only non-alphanumeric characters
    

---

## Good decisions

### Two pointers

```java
int left = 0;
int right = s.length() - 1;
```

Correctly captures the relevant state.

### Skipping irrelevant characters

```java
while (!isAlphanumeric(s.charAt(left)) && left < right)
    left++;
```

and:

```java
while (!isAlphanumeric(s.charAt(right)) && left < right)
    right--;
```

Correctly avoid comparing characters that don't participate in the palindrome.

### Case normalization

```java
Character.toLowerCase(...)
```

Correctly handles case-insensitive comparison.

### Early termination

```java
return false;
```

as soon as a mismatch is found.

No unnecessary work after the answer is known.

---

# Minor Improvements

## 1. Use character literals instead of ASCII numbers

Instead of:

```java
c >= 65 && c <= 90
```

prefer:

```java
c >= 'A' && c <= 'Z'
```

This is much more readable.

Improved:

```java
private boolean isAlphanumeric(char c) {
    return (c >= 'A' && c <= 'Z') ||
           (c >= 'a' && c <= 'z') ||
           (c >= '0' && c <= '9');
}
```

---

## 2. Make the comparison condition cleaner

The original code has:

```java
if (left < right &&
    Character.toLowerCase(s.charAt(left)) !=
    Character.toLowerCase(s.charAt(right)))
```

After skipping irrelevant characters, this can be expressed more cleanly by structuring the loop so the comparison happens only when a valid pair remains.

This is mainly a **readability improvement**, not a correctness fix.

---

# Improved Code

```java
class Solution {
    public boolean isPalindrome(String s) {
        int left = 0;
        int right = s.length() - 1;

        while (left < right) {
            while (left < right && !isAlphanumeric(s.charAt(left))) {
                left++;
            }

            while (left < right && !isAlphanumeric(s.charAt(right))) {
                right--;
            }

            if (Character.toLowerCase(s.charAt(left)) !=
                Character.toLowerCase(s.charAt(right))) {
                return false;
            }

            left++;
            right--;
        }

        return true;
    }

    private boolean isAlphanumeric(char c) {
        return (c >= 'A' && c <= 'Z') ||
               (c >= 'a' && c <= 'z') ||
               (c >= '0' && c <= '9');
    }
}
```

The **algorithm itself did not need improvement**.

The changes are primarily about readability and making the intent clearer.

---

# 🪜 Rung 5 — Extract & Remember

## Pattern

### Two Pointers + Skip Irrelevant Elements

Use this when:

> We need to process/compare elements from both ends, but some elements don't participate in the operation.

General template:

```text
left = beginning
right = end

while left < right:

    move left until relevant
    move right until relevant

    process/compare left and right

    move both inward
```

---

# Connection to LeetCode 344

Previous problem:

### 344 — Reverse String

```text
left  → →
right ← ←

swap(left, right)
```

Current problem:

### 125 — Valid Palindrome

```text
left  → →
right ← ←

skip irrelevant elements
normalize
compare
```

The underlying pattern is the same:

> **Two pointers define an active region, and each iteration permanently resolves something at its boundaries.**

---

# 🔑 Pattern Trigger

When you see:

- processing from both ends
    
- symmetric comparisons
    
- palindrome
    
- reverse
    
- in-place processing
    
- irrelevant elements that can be skipped
    

Think:

> **Two pointers moving toward each other.**

---

# ⚠️ Common Candidate Mistakes

### Mistake 1 — Build a cleaned string unnecessarily

```text
Original string
    ↓
Clean string
    ↓
Reverse
    ↓
Compare
```

Works, but uses `O(n)` extra space.

---

### Mistake 2 — Assume nested loops mean O(n²)

Incorrect reasoning:

```text
while
    while
```

therefore:

```text
O(n²)
```

Instead, track pointer movement globally.

Each pointer moves at most `n` times.

Therefore:

```text
O(n)
```

---

### Mistake 3 — Compare before skipping

For example:

```text
"a!b"
 ↑ ↑
```

Comparing `a` with `!` is meaningless.

Both pointers must first reach relevant characters.

---

### Mistake 4 — Forget case normalization

```text
'A' != 'a'
```

at the character-value level, even though the problem considers them equal.

---

### Mistake 5 — Move both pointers when only one is invalid

If:

```text
left → '!'
right → 'A'
```

only `left` should move.

Similarly, if only `right` is irrelevant, only `right` should move.

---

# 🧠 Interview Explanation

A strong explanation would be:

> "I'll use two pointers starting at the beginning and end of the string. For each iteration, I'll skip any non-alphanumeric characters on either side. Once both pointers point to relevant characters, I'll compare them case-insensitively. If they differ, the string isn't a palindrome. If they match, I'll move both pointers inward. The invariant is that everything outside the current `[left, right]` range has already been verified. Each pointer moves only forward or backward through the string, so the total time is O(n), with O(1) auxiliary space."

---

# 🏆 Interview Verdict

**SDE-2/SDE-3: Strong Pass — 8.5/10**

|Area|Verdict|
|---|---|
|Problem understanding|🟢 Strong|
|State definition|🟢 Strong|
|Pattern recognition|🟢 Strong|
|Algorithm|🟢 Optimal|
|Correctness|🟢 Correct|
|Complexity|🟢 Correct|
|Edge cases|🟢 Handled|
|Code quality|🟢 Good|
|Optimization|🟢 Optimal|
|Interview explanation|🟢 Good|

### Main things to improve

1. Prefer `'A'`, `'Z'`, `'0'` etc. over raw ASCII numbers.
    
2. Make the comparison flow slightly cleaner.
    
3. Be ready to explain **why the nested loops are still O(n)**.
    

---

# 🧠 What I Learned

### New pattern

> **Two pointers + skipping irrelevant elements**

### New complexity lesson

> **Nested loops can still be O(n) when their variables move monotonically across the input.**

### New invariant

> **Everything outside `[left, right]` has already been verified.**

### Connection to previous problem

```text
344 Reverse String
    ↓
Two pointers + swap

125 Valid Palindrome
    ↓
Two pointers + skip + compare
```

The abstraction to remember is not the individual solution.

It is:

> **Two pointers shrink an active region from both ends while permanently resolving the boundaries.**