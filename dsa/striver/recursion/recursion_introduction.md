# Recursion — Mental Model & Foundations

## 1. What Is Recursion?

Recursion is a technique where a function solves a problem by calling itself on a **smaller or simpler version of the same problem**.

The key mental model is:

> **Solve a smaller subproblem → use its result to solve the current problem.**

A recursive function generally needs two components:

1. **Base case** — when to stop.
    
2. **Recursive case** — how to reduce the problem toward the base case.
    

---

# 2. The Two Fundamental Requirements

For recursion to terminate correctly:

### 1. There must be a base case

A condition under which the function stops making recursive calls.

Example:

```java
if (n == 1) return 1;
```

### 2. The recursive state must make progress toward the base case

It is not enough for the input to merely change.

Bad:

```text
f(n) → f(n + 1)
```

If the base case is `n == 0`, this moves away from termination.

Good:

```text
f(n) → f(n - 1)
```

if the base case is reachable.

### General principle

> **A recursive transition is valid only if it moves the state toward a reachable base case.**

---

# 3. Recursive Problem Decomposition

Consider:

> Find the sum of integers from `1` to `n`.

For:

```text
sum(5) = 1 + 2 + 3 + 4 + 5
```

Instead of solving the whole problem directly:

```text
sum(5)
```

recognize that:

```text
sum(5) = 5 + sum(4)
```

Then:

```text
sum(4) = 4 + sum(3)
sum(3) = 3 + sum(2)
sum(2) = 2 + sum(1)
```

The recursive relationship is:

```text
sum(n) = n + sum(n - 1)
```

The base case can be:

```text
sum(1) = 1
```

or:

```text
sum(0) = 0
```

Both are valid if the input domain and recursive transition are defined consistently.

---

# 4. Call Stack

For:

```text
sum(5)
```

the calls build up the call stack:

```text
sum(5)
sum(4)
sum(3)
sum(2)
sum(1)
```

At `sum(1)`, the base case is reached.

The important idea:

> Each caller is **suspended**, waiting for its recursive call to return.

For example:

```text
sum(2)
```

is effectively waiting for:

```text
sum(1)
```

to return an integer.

Then the stack unwinds:

```text
sum(1) → 1
sum(2) → 2 + 1 = 3
sum(3) → 3 + 3 = 6
sum(4) → 4 + 6 = 10
sum(5) → 5 + 10 = 15
```

---

# 5. Going Down vs. Coming Back Up

This is one of the most important recursion concepts.

## Going down

Recursive calls are created:

```text
f(5)
 ↓
f(4)
 ↓
f(3)
 ↓
f(2)
 ↓
f(1)
 ↓
f(0)
```

## Coming back up

The recursive calls return and suspended work continues:

```text
f(1) returns
 ↓
f(2) continues
 ↓
f(3) continues
 ↓
f(4) continues
 ↓
f(5) continues
```

Therefore:

> **Code before the recursive call executes while going down.**

> **Code after the recursive call executes while coming back up.**

---

# 6. Example: Print `n → 1`

```java
void f(int n) {
    if (n == 0) return;

    System.out.println(n);
    f(n - 1);
}
```

For:

```text
f(3)
```

Execution:

```text
f(3) → print 3 → f(2)
f(2) → print 2 → f(1)
f(1) → print 1 → f(0)
f(0) → return
```

Output:

```text
3
2
1
```

The printing happens **while going down**.

---

# 7. Example: Print `1 → n`

Move the print after the recursive call:

```java
void f(int n) {
    if (n == 0) return;

    f(n - 1);
    System.out.println(n);
}
```

For:

```text
f(3)
```

Going down:

```text
f(3)
 ↓
f(2)
 ↓
f(1)
 ↓
f(0)
```

Coming back up:

```text
print 1
print 2
print 3
```

Output:

```text
1
2
3
```

### Key insight

> **Moving work from before to after the recursive call can completely change the ordering of the result.**

This becomes extremely important in:

- Tree traversals
    
- DFS
    
- Backtracking
    
- Divide and conquer
    

---

# 8. Recursive Call vs. Recursion Tree

Consider:

```java
void f(int n) {
    if (n == 0) return;

    f(n - 1);
    f(n - 1);
}
```

The recursion tree for `f(3)` looks like:

```text
                 f(3)
                /    \
             f(2)    f(2)
             /  \    /  \
          f(1) f(1) f(1) f(1)
```

Each call produces two more calls.

The number of calls grows exponentially:

```text
1 + 2 + 4 + ... + 2^n
```

which is:

```text
2^(n+1) - 1
```

Therefore:

```text
Time = O(2^n)
```

---

# 9. Recursion Tree ≠ Call Stack

This distinction is critical.

The **recursion tree** represents all calls made during the entire execution.

The **call stack** represents only the calls currently active at one point in time.

For:

```text
f(3)
```

even though the recursion tree contains many calls, the maximum active stack might only be:

```text
f(3)
f(2)
f(1)
```

Therefore:

```text
Number of calls = O(2^n)
Maximum stack depth = O(n)
```

So:

```text
Time  = O(2^n)
Space = O(n)
```

for this branching recursion.

### Remember

> **Tree = everything that happens.**
> 
> **Stack = what is currently active.**

---

# 10. Overlapping Subproblems

Consider Fibonacci:

```java
int f(int n) {
    if (n <= 1)
        return n;

    return f(n - 1) + f(n - 2);
}
```

For `f(5)`:

```text
              f(5)
             /    \
          f(4)    f(3)
          /  \    /  \
       f(3) f(2) f(2) f(1)
```

Notice:

```text
f(3)
```

is calculated multiple times.

Likewise:

```text
f(2)
```

is repeatedly calculated.

This is called:

> **Overlapping subproblems**

The naive recursive solution wastes time solving the same state repeatedly.

---

# 11. Memoization — Top Down DP

If:

```text
f(3) = 2
```

has already been calculated, store it.

For Fibonacci:

```text
memo[n] = answer to f(n)
```

For example:

```text
memo[3] = 2
```

When another branch asks for `f(3)`:

```text
Is f(3) already calculated?
        ↓
       Yes
        ↓
Return memo[3]
```

No need to recursively calculate it again.

Because Fibonacci has only `O(n)` distinct states:

```text
f(0)
f(1)
f(2)
...
f(n)
```

and each state is calculated once:

```text
Time  = O(n)
Space = O(n)
```

The space consists of:

```text
Memoization storage = O(n)
Recursion stack     = O(n)
```

Overall:

```text
Space = O(n)
```

---

# 12. Bottom-Up DP — Tabulation

Instead of starting from:

```text
f(n)
```

and recursively going down, we can start from the base cases:

```text
f(0)
f(1)
```

and build upward:

```text
f(0)
 ↓
f(1)
 ↓
f(2)
 ↓
f(3)
 ↓
...
 ↓
f(n)
```

This is:

> **Bottom-up DP / Tabulation**

Example:

```text
dp[0] = 0
dp[1] = 1

dp[2] = dp[1] + dp[0]
dp[3] = dp[2] + dp[1]
dp[4] = dp[3] + dp[2]
```

There is no recursion.

Therefore:

```text
Recursion stack = O(1)
```

The normal tabulation approach uses:

```text
Time  = O(n)
Space = O(n)
```

---

# 13. Space Optimization

Look at Fibonacci's recurrence:

```text
dp[i] = dp[i-1] + dp[i-2]
```

To calculate `dp[i]`, do we really need the entire array?

No.

We only need:

```text
dp[i-1]
dp[i-2]
```

Therefore we can maintain two variables:

```text
prev2 = dp[i-2]
prev1 = dp[i-1]

current = prev1 + prev2
```

Then shift:

```text
prev2 = prev1
prev1 = current
```

This reduces:

```text
Time  = O(n)
Space = O(1)
```

### General DP lesson

> **Don't automatically allocate a DP array. Analyze which previous states the transition actually depends on.**

If a state depends only on the previous two states, two variables may be enough.

---

# 14. The Recursion → DP Progression

The progression we derived was:

```text
Naive recursion
      ↓
Repeated subproblems
      ↓
Memoization
      ↓
Bottom-up tabulation
      ↓
Space optimization
```

This is an important pattern to recognize.

Don't memorize:

> "Fibonacci is DP."

Instead understand:

> "The recursive formulation generates overlapping subproblems, so we can cache their answers."

---

# 15. The Rung Method for Recursion

When solving a recursive problem, ask:

### Rung 1 — What does `f(n)` mean?

Define the function precisely.

Example:

```text
sum(n) = sum of integers from 1 through n
```

### Rung 2 — What is the smallest problem?

Find the simplest case that can be answered directly.

```text
sum(1) = 1
```

### Rung 3 — What smaller problem can solve the current problem?

Example:

```text
sum(n) → sum(n-1)
```

### Rung 4 — How do I use the smaller answer?

Example:

```text
sum(n) = n + sum(n-1)
```

### Rung 5 — Does the recursive state move toward the base case?

Check that:

```text
n → n-1 → n-2 → ... → base case
```

### Rung 6 — What happens before vs. after recursion?

Ask:

```text
Should the work happen while going down?
```

or:

```text
Should the work happen while unwinding?
```

This determines ordering in many recursive problems.

### Rung 7 — Analyze complexity

Ask:

- How many calls?
    
- How many branches per call?
    
- How deep can the stack become?
    
- Are the same states being calculated repeatedly?
    

---

# 16. Common Recursion Mistakes

## Mistake 1 — No base case

```java
f(n) {
    f(n - 1);
}
```

Eventually causes stack overflow.

---

## Mistake 2 — State doesn't progress toward the base case

```java
f(n) {
    f(n + 1);
}
```

if the base case requires `n` to decrease.

---

## Mistake 3 — Confusing changing input with progress

The fact that:

```text
n changes
```

doesn't guarantee termination.

The state must move toward a **reachable base case**.

---

## Mistake 4 — Confusing recursion tree with stack

A recursion tree can have:

```text
O(2^n)
```

nodes while the stack may only have:

```text
O(n)
```

depth.

---

## Mistake 5 — Forgetting the unwinding phase

Many beginners think recursion only happens while going down.

But code after the recursive call executes while **unwinding**.

---

## Mistake 6 — Blindly using DP arrays

Ask:

> What previous states does my transition actually need?

Sometimes `O(n)` storage can be reduced to `O(1)`.

---

# 17. Interview Mental Checklist

When I see a recursion problem, I should ask:

```text
1. What does f(...) represent?
        ↓
2. What is the smallest subproblem?
        ↓
3. What is my base case?
        ↓
4. How can I express the current problem
   using a smaller problem?
        ↓
5. Does the state move toward the base case?
        ↓
6. What happens before recursion?
        ↓
7. What happens after recursion?
        ↓
8. How many recursive calls are generated?
        ↓
9. What is the maximum stack depth?
        ↓
10. Are subproblems repeated?
        ↓
11. If yes, can I memoize?
        ↓
12. Can I convert it to bottom-up DP?
        ↓
13. Can I optimize the space?
```

---

# 18. Core Takeaways

### Recursion

> **Current problem → smaller same problem → base case → return upward**

### Base case

> The smallest problem that can be answered directly.

### Recursive progress

> The state must move toward a reachable base case.

### Call stack

> Stores currently active recursive calls.

### Unwinding

> Suspended calls resume after their recursive calls return.

### Before vs. after recursion

> Before = work while going down.
> 
> After = work while coming back up.

### Recursion tree

> Represents the complete set of calls.

### DP connection

> Recursion + overlapping subproblems + caching = top-down DP.

### Tabulation

> Start from base cases and build toward the desired state.

### Space optimization

> Store only the previous states actually required by the transition.

---

# 19. One-Line Mental Model

> **Recursion is not "a function calling itself."**
> 
> **It is defining how the solution to a problem can be constructed from the solution to a smaller version of the same problem, with a base case that makes the process terminate.**