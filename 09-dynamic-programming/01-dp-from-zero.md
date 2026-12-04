# Dynamic Programming From Zero

> **Level:** Beginner · **Priority:** T1 · **Time:** 300 min · **Read first:** [Recursion from zero](../06-recursion-backtracking-greedy/01-recursion-from-zero.md) · **Next:** [1D dynamic programming](02-one-dimensional-dp.md)

**Dynamic programming** (DP) means that you solve each smaller problem once, save its answer, and build bigger answers from the saved ones. This chapter teaches the idea, a five-step method that works for any DP problem, and how to see that a new problem needs it.

## Quick revision

- **DP** is recursion plus saved answers. A **subproblem** is a smaller question of the same kind as the big one.
- **Overlapping subproblems:** the same subproblem is needed more than once. Without this, saving answers gains nothing.
- **Optimal substructure:** the best answer to a problem is built from best answers to its subproblems.
- A **state** is the few values that describe one subproblem. A **transition** is the rule that computes a state from smaller states.
- **Five steps:** state in words, transition, base cases, order of computation, final answer.
- **Memoization** (top-down): write the recursion and cache each result.
- **Tabulation** (bottom-up): fill a table with loops, so that every value is ready before you read it.
- **Space optimization:** keep only the values that later states still read. Do it last. It often removes your way to print the solution.
- **Cost:** time = number of states * work per state. Memo space also includes the call stack.
- **To find the state,** write the brute force recursion. The parameters that change what can happen next form the state.
- **Return the answer for what is left.** Do not pass your score so far as a parameter when it cannot change what happens next, because that multiplies the states.
- **Greedy** keeps one choice and never goes back. **DP** compares all choices.
- **Divide and conquer** also splits a problem, but its parts do not repeat.
- **To print the solution,** store the choice made in each state, or walk back through the table and find which earlier state gave each value.
- Plain recursive Fibonacci takes exponential time. With saved answers it takes O(n) time. With only two variables it needs O(1) space. (This counts one addition as one step.)

## How to recognize it

Ask these four questions. If all four answers are yes, use dynamic programming, unless a simpler tool in the "Not this pattern if" table below fits.

1. Can you build a solution as a series of choices, where each choice leaves a smaller problem of the same kind?
2. Does the problem ask for the **best value**, the **number of ways**, or **yes or no**? (It may also ask for one best solution, but not for a list of every solution.)
3. Can you describe the smaller problem with a few small values, so that it no longer matters how you got there?
4. Do different series of choices reach the **same** smaller problem, and is the number of different smaller problems small enough to store? (A rough limit is 10 million.)

| Words in the problem | What they tell you |
|---|---|
| "how many ways", "number of distinct ways" | Counting DP: add the counts of the choices |
| "answer modulo 1000000007" | The count is huge, so you cannot list the ways. Think of DP or [combinatorics](../11-math-geometry-games/04-combinatorics.md) |
| "minimum cost", "fewest steps", "maximum profit" | Optimization DP: take `min` or `max` over the choices |
| "is it possible", "can you reach", "can you form" | Yes or no DP: combine the choices with OR |
| "at each step you may either ... or ..." | Each choice is one branch of the transition |
| "the next jump is `k - 1`, `k` or `k + 1`": the next move depends on the last one | Put the last move into the state, as in [P5](#p5-frog-jump-leetcode-403-hard) |
| "exactly `steps` steps" in a range far longer than `steps` | Cut the range to the part that can matter, as in [P4](#p4-number-of-ways-to-stay-in-the-same-place-after-some-steps-leetcode-1269-hard) |
| "you cannot take two adjacent", "after selling you must wait" | A choice limits a later one, so the state or the transition must respect that |
| "longest subsequence" (items may be skipped) | Take or skip DP, often on an index |
| "two strings", "convert one word into another" | A state with [two indexes](07-lcs-and-edit-distance.md) |
| "paths in a grid, moving only right or down" | [Grid DP](03-grid-dp.md) |
| "each item once", "capacity", "target sum" | [Knapsack](04-zero-one-knapsack.md) |

The constraints give a second clue. These are rough guides.

| Constraints | Possible state and cost |
|---|---|
| n up to about 20 | The set of used items: [bitmask DP](12-bitmask-dp.md) |
| n up to about 500 | Two indexes and a loop inside: O(n^3), as in [interval DP](09-interval-dp.md) |
| n up to about 5,000 | Two indexes, or one index and a loop: O(n^2) |
| n up to about 200,000 | One index with O(1) or O(log n) work: O(n) or O(n log n) |
| n up to about 100 and a target up to about 10,000 | An index and the sum used so far, which limits what you may still add: O(n * target) |

[Constraints tell you the algorithm](../01-pattern-recognition/02-constraints-tell-you-the-algorithm.md) covers this idea for all patterns.

**A test you can run in a few minutes** when you are not sure:

1. Try the obvious greedy rule on a few tiny inputs. Look for one where it gives a worse answer.
2. Write the brute force as a recursive function.
3. Draw two or three levels of its calls. If the same arguments appear twice, saving answers will help.
4. Count the different arguments. That is the number of states, and it must fit in memory and time.

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "return **all** subsets", "list every path" | [Backtracking](../06-recursion-backtracking-greedy/02-backtracking-subsets.md) | You must produce every solution, so saving one value for each state is not enough. |
| A local rule that you can prove is always safe | [Greedy](../06-recursion-backtracking-greedy/06-greedy-foundations.md) | One choice is enough, so there is no need to compare them all. |
| The two halves never share a subproblem, as in merge sort | [Divide and conquer](../06-recursion-backtracking-greedy/05-divide-and-conquer.md) | Nothing repeats, so there is nothing to save. |
| "longest contiguous piece", where growing a broken piece keeps it broken | [Variable sliding window](../05-core-patterns/05-sliding-window-variable.md) | Two pointers usually answer it in O(n) with no DP table. |
| "fewest moves", every move costs 1, and moves can bring you back to an old state | [BFS shortest paths](../08-graphs/04-bfs-shortest-path-patterns.md) | The states can depend on each other in a circle, so no simple loop order can fill a table. |
| The same, but moves have different costs, none negative | [Dijkstra](../08-graphs/08-dijkstra.md) | It finds the right order while it runs. |
| "minimize the largest part", and a limit is easy to check | [Binary search on the answer](../04-sorting-searching/07-binary-search-on-answer.md) | Guessing the limit and checking it is often simpler and faster. |
| The state needs the exact set of used items, and n is 40 or more | [Backtracking with pruning](../06-recursion-backtracking-greedy/04-backtracking-constraint-search.md), or [NP-hard methods](../06-recursion-backtracking-greedy/09-np-hard-and-approximation.md) | There are 2^40 or more sets, which is too many to store. |

## 1. The idea in plain English

Someone asks you to add `3 + 8 + 4 + 9 + 2`. You work it out: 26. Then they ask, "Now add 5 more." You say 31 at once. You do not start again from the 3, because you remembered 26.

DP is that habit, used by a program. The name does not help you, so read it as "recursion with saved answers".

Our first example is the **Fibonacci sequence**. It starts with 0 and 1. Every later number is the sum of the two before it.

```text
n       0  1  2  3  4  5  6  7  8
F(n)    0  1  1  2  3  5  8  13 21
```

So `F(5) = F(4) + F(3) = 3 + 2 = 5`. To answer a question about 5, you ask the same kind of question about 4 and about 3. Those are the **subproblems**.

## 2. Plain recursion and the repeated work

The formula turns into code directly.

```cpp snippet
long long fibPlain(int n) {
    if (n < 2) return n;                         // base cases: F(0) = 0, F(1) = 1
    return fibPlain(n - 1) + fibPlain(n - 2);    // two smaller questions
}
```

A **base case** is an input that you answer at once, with no further call. The code is correct, but slow. A **recursion tree** shows why. Each name is one call, and the two names under it are the calls that it makes.

```text
                          fib(5)
                     /              \
               fib(4)                fib(3)
              /      \              /      \
         fib(3)      fib(2)     fib(2)    fib(1)
        /     \      /    \     /    \
    fib(2) fib(1) fib(1) fib(0) fib(1) fib(0)
    /    \
 fib(1) fib(0)
```

The whole subtree under `fib(3)` appears twice. The program computes it, throws the answer away, and later computes it again.

| Call | `fib(5)` | `fib(4)` | `fib(3)` | `fib(2)` | `fib(1)` | `fib(0)` | Total |
|---|---|---|---|---|---|---|---|
| Times computed | 1 | 1 | 2 | 3 | 5 | 3 | 15 |

There are only 6 **different** questions here, but 15 calls. The gap grows very fast.

| n | Different questions | Calls made by plain recursion |
|---|---|---|
| 5 | 6 | 15 |
| 10 | 11 | 177 |
| 20 | 21 | 21,891 |
| 30 | 31 | 2,692,537 |
| 50 | 51 | about 40 billion |

Each time n grows by 1, the number of calls grows by a factor that gets close to 1.6. That is **exponential** growth. O(2^n) is a safe upper limit.

## 3. The two properties that DP needs

### Overlapping subproblems

Subproblems **overlap** when the same one is needed more than once. In the tree above, `fib(2)` is needed 3 times.

Compare this with [merge sort](../04-sorting-searching/02-merge-sort.md). It sorts the left half and the right half. The two halves are different parts of the array, so no part is ever sorted twice. Saving answers would only waste memory.

### Optimal substructure

A problem has **optimal substructure** when a best answer to it can be built from best answers to its subproblems.

Here is an example that has it. You want the cheapest road from home to the office, and all road costs are positive. Say the cheapest road goes through a bridge. Then its first part must be a cheapest road from home to the bridge. If a cheaper first part existed, you could use it and make the whole trip cheaper.

Here is an example that does **not** have it. Find the **longest** path from `q` to `t` that visits no point twice. Count one for each line you walk.

```text
q ---- r
|      |
s ---- t
```

One longest path is `q, r, t`, with 2 lines. Its first part goes from `q` to `r` and has 1 line. But the longest path from `q` to `r` is `q, s, t, r`, with 3 lines. So the best answer is **not** made of best answers to its parts. You also cannot join two longest parts, because they would reuse points.

The problem is hidden information. What the second part may do depends on which points the first part used. If you put the set of used points into the state, DP becomes correct again, but there are very many sets. That is [bitmask DP](12-bitmask-dp.md), and it works only for small inputs.

For a **counting** problem, the matching condition is this: the ways split into groups, each group is counted by a smaller subproblem, and every way is in **exactly one** group. A missed way makes the count too small. A way in two groups makes it too big.

## 4. Memoization, tabulation and space saving

Fibonacci has both properties. So there are better ways to compute it than plain recursion. [P1](#p1-fibonacci-in-four-ways-classic-easy) has the full program for all of them.

### Memoization: top-down

Keep the recursion. Add a **memo**: a table of answers that you already know. Before you compute, look in the memo. After you compute, write into it. It is called **top-down** because you start at the big question and go down to the small ones.

```cpp snippet
long long fibMemo(int n, vector<long long>& memo) {
    if (n < 2) return n;
    if (memo[n] != -1) return memo[n];  // already solved
    memo[n] = fibMemo(n - 1, memo) + fibMemo(n - 2, memo);
    return memo[n];
}
```

Before the first call, `memo` has `n + 1` entries, all `-1`. The value `-1` means "not computed yet". It is safe here because no Fibonacci number is negative.

The tree for `n = 5` shrinks. A call that finds its answer in the memo makes no further calls.

```text
                 fib(5)
               /        \
          fib(4)         fib(3)   <- read from the memo
         /      \
     fib(3)      fib(2)   <- read from the memo
    /      \
 fib(2)     fib(1)
 /    \
fib(1) fib(0)
```

There are 9 calls instead of 15. For `n = 50` there are 99 calls instead of about 40 billion.

### Tabulation: bottom-up

Now remove the recursion. `fib(i)` needs only smaller values. So fill an array from small to large, and every value is ready when you need it. This is **tabulation**, also called **bottom-up** DP.

```cpp snippet
vector<long long> dp(n + 1, 0);
if (n >= 1) dp[1] = 1;
for (int i = 2; i <= n; i++) dp[i] = dp[i - 1] + dp[i - 2];
```

```text
index     0    1    2    3    4    5
dp        0    1    .    .    .    .     base cases
dp        0    1    1    .    .    .     dp[2] = dp[1] + dp[0]
dp        0    1    1    2    .    .     dp[3] = dp[2] + dp[1]
dp        0    1    1    2    3    .     dp[4] = dp[3] + dp[2]
dp        0    1    1    2    3    5     dp[5] = dp[4] + dp[3]
```

### Space optimization

Look at the loop. To compute `dp[i]` it reads only the two values before it. All older values are never read again. So keep two variables and drop the array.

```cpp snippet
// for n >= 1; when n = 0, return 0 before this
long long previous = 0, current = 1;  // F(0) and F(1)
for (int i = 2; i <= n; i++) {
    long long next = previous + current;
    previous = current;
    current = next;
}
```

The general rule: find how far back the transition reads, and keep only that much. If each row of a 2D table reads only the row above it, keep one or two rows.

### Which one should you write?

| Question | Memoization | Tabulation |
|---|---|---|
| What it looks like | Recursion plus a cache | Loops that fill a table |
| Who finds the order? | The recursion does | You do |
| Which states are computed? | Only those that you reach | Usually all of them |
| Extra memory | Table and call stack | Table |
| Main risk | [Stack overflow](../06-recursion-backtracking-greedy/01-recursion-from-zero.md) when the recursion is deep | A wrong fill order |
| Saving space | Hard | Often easy |

In an interview, start with memoization if the order is not obvious. It follows your brute force closely. Then offer the table version.

To turn a memo solution into a table:

1. The memo becomes the table, with the same meaning.
2. The base cases become the first entries that you fill.
3. Each recursive call becomes a read from the table.
4. Choose loops that fill every entry **after** the entries that it reads.
5. The arguments of your first call tell you which entry is the answer.

## 5. The five-step method

Use these steps for every DP problem. Write them down, or say them aloud, before you write code.

| Step | Ask yourself | For Fibonacci |
|---|---|---|
| 1. State | What does one table entry mean, as a full sentence? | `dp[i]` is the i-th Fibonacci number |
| 2. Transition | How do smaller states give this one? | `dp[i] = dp[i - 1] + dp[i - 2]` |
| 3. Base cases | Which states can the transition not compute? | `dp[0] = 0`, `dp[1] = 1` |
| 4. Order | In what order is everything ready when I read it? | `i` from 2 upwards |
| 5. Answer | Which entry, or which combination of entries, is the answer? | `dp[n]` |

**Step 1, the state.** A good sentence names the input of the subproblem and the value that you store: "`dp[i]` is the smallest cost to reach step `i`". The words "ending at" and "using the first" matter, because they lead to different transitions. If you cannot say the sentence, do not write code yet.

**Step 2, the transition.** Think about the **last** choice (or the first one). List every option for it. Each option leads to a smaller state. Then combine them:

| You want | Combine the options with |
|---|---|
| The smallest cost | `min` |
| The largest value | `max` |
| The number of ways | `+` |
| Whether it is possible | OR |
| A probability | A sum, where each option is multiplied by its chance |

Check that no option is missing. When you count, also check that no way is counted under two options.

**Step 3, base cases.** These are the smallest states, which you can answer without the formula. Some states are **impossible**. Give them a value that can never win: a very large number for `min`, a very small one for `max`, and 0 ways when you count.

**Step 4, order.** Draw an arrow from each state to the states that it reads. The arrows must never form a circle. Fill a state only after everything that it points to. (In graph words, this is a [topological order](../08-graphs/06-topological-sort.md) of these arrows, reversed.)

**Step 5, the answer.** It is not always the last entry. If `dp[i]` means "the best piece that **ends** at `i`", then the answer is the best over all `i`, as in [Kadane's algorithm](../05-core-patterns/08-kadane-and-subarray-dp.md).

**The cost** follows from the steps:

- **Time** = number of states * work to compute one state.
- **Space** = size of the table, plus the call stack if you use recursion.

[P2](#p2-minimum-steps-to-reduce-a-number-to-one-classic-medium) applies all five steps to a new problem.

## 6. How to find the state

This is the hard part. There are three ways in.

### Way 1: start from brute force

Write a recursive function that tries every choice. Then look at its parameters. The ones that change **what can happen next** form the state.

### Way 2: return the answer for what is left

There are two ways to write a brute force, and only one gives a good state. Say you want the fewest steps from `x` down to 1.

```text
Carries the past:    search(x, used)    "I am at x after `used` steps"
                     At the end, compare `used` with the best so far.

Returns the future:  solve(x)           "the fewest steps from x down to 1"
                     0 if x is 1, else 1 + the smallest solve(y) over every y one step from x
```

In the first form, reaching 3 after 2 steps and after 3 steps are two different calls. Yet everything after 3 is the same. The second form has one state for 3. So pass in only what limits the future, and **return** the value of the future.

### Way 3: ask what you must remember

Count the strings of length `n` made of `a` and `b` that never have two `a` in a row.

First try: `dp[len]` = the number of good strings of length `len`. To add one more letter, you must know whether the string ends in `a`. This state does not tell you. So put that fact into the state:

- `endA[len]` = good strings of length `len` that end in `a`
- `endB[len]` = good strings of length `len` that end in `b`
- `endA[len] = endB[len - 1]`, because an `a` may only follow a `b`
- `endB[len] = endA[len - 1] + endB[len - 1]`, because a `b` may follow anything

| len | endA | endB | Total | The strings |
|---|---|---|---|---|
| 1 | 1 | 1 | 2 | a, b |
| 2 | 1 | 2 | 3 | ba, ab, bb |
| 3 | 2 | 3 | 5 | aba, bba, bab, abb, bbb |

### Test your state

1. **Enough:** if two situations have the same state, do they always have the same answer? If not, add what is missing.
2. **Small:** multiply the number of values of each part. Does the result fit in time and memory?
3. **No circle:** does every transition move closer to a base case?

### Common state shapes

| The state means | Written as | Chapter |
|---|---|---|
| The answer for the first `i` items, or from item `i` onwards | `dp[i]` | [1D DP](02-one-dimensional-dp.md) |
| The best piece or chain that ends at item `i` | `dp[i]` | [LIS](06-longest-increasing-subsequence.md) |
| A cell of a grid | `dp[r][c]` | [Grid DP](03-grid-dp.md) |
| The first `i` items with capacity `w` | `dp[i][w]` | [0/1 knapsack](04-zero-one-knapsack.md) |
| The first `i` letters of one string and the first `j` of another | `dp[i][j]` | [LCS and edit distance](07-lcs-and-edit-distance.md) |
| The piece from index `l` to index `r` | `dp[l][r]` | [Interval DP](09-interval-dp.md) |
| A position and a mode, such as "holding a share" | `dp[i][mode]` | [State machine DP](10-state-machine-dp.md) |
| A node of a tree and its subtree | `dp[node]` | [Tree DP](11-tree-dp.md) |
| The set of items already used | `dp[mask]` | [Bitmask DP](12-bitmask-dp.md) |

If your state is too big or does not exist, see [DP state design tricks](16-dp-state-design-tricks.md).

## 7. DP, greedy and divide and conquer

All three solve a problem through smaller ones. They differ in how many smaller ones they look at, and whether those repeat.

| | Greedy | Dynamic programming | Divide and conquer |
|---|---|---|---|
| At each step | Takes one choice by a local rule | Compares every choice | Splits into parts and solves all of them |
| Do subproblems repeat? | Not an issue: you follow one path | Yes | No |
| What you must prove | The local choice is safe | The transition covers every choice | The way you combine the parts is right |
| Typical cost | Often a sort and one pass | States * work for each state | Often O(n log n) |
| Example | [Activity selection](../06-recursion-backtracking-greedy/07-greedy-classics.md) | Coin change | Merge sort |

**Greedy can fail without any warning.** Pay 6 with coins of 1, 3 and 4, using as few coins as possible. Greedy takes the biggest coin first: `4 + 1 + 1`, which is 3 coins. The best is `3 + 3`, which is 2 coins. Greedy never goes back on the 4.

Both greedy and DP need optimal substructure. Greedy needs one thing more: some best solution begins with the choice that the local rule picks. If you cannot argue that, and you find no counterexample either, use DP when the cost fits.

```mermaid
flowchart TD
    A["Choices that leave smaller problems"] --> B{"Can you prove that one local choice is always safe?"}
    B -->|Yes| C["Greedy"]
    B -->|No| D{"Do the same smaller problems repeat?"}
    D -->|Yes| E["Dynamic programming"]
    D -->|No| F["Divide and conquer, plain recursion or backtracking"]
```

## 8. How to print the solution, not only its value

A DP table holds values, such as "3 steps". Interviewers often ask next: "**which** 3 steps?" There are two methods.

| Method | While filling the table | Afterwards | Shown in |
|---|---|---|---|
| **Store the choice** | Each time an option becomes the best, write it into a second array | Follow the stored choices from the final state to a base case | [P2](#p2-minimum-steps-to-reduce-a-number-to-one-classic-medium) |
| **Walk back through the values** | Nothing extra | At each state, find an earlier state whose value explains this value | [P3](#p3-print-the-actual-path-from-a-dp-table-classic-medium) |

Three things to watch:

- **Direction.** If `dp[x]` describes the way from the start **to** `x`, you walk backwards from the end, so reverse the result. If `dp[x]` describes the way from `x` **to the goal**, you walk forwards from the start, and no reverse is needed.
- **Ties.** Two options may give the same best value. Either one gives a correct best solution, unless the problem asks for a certain one.
- **Space.** If you threw old rows away, you cannot walk back through them. Keep the full table, or keep a small choice record for every state.

## 9. Solved problems

### P1. Fibonacci in four ways (Classic, Easy)

**Problem:** `F(0) = 0`, `F(1) = 1`, and every later number is the sum of the two before it. Given `0 <= n <= 90`, return `F(n)`, and improve your solution step by step.

**Example:** `n = 5` gives `5`, from the sequence `0, 1, 1, 2, 3, 5`.

**Pattern:** 1D DP, Recursion

**How to recognize it:** The problem hands you a formula that builds `F(n)` from two smaller values. The two branches soon ask the same questions, so the subproblems overlap.

**Brute force:** Plain recursion, as in [section 2](#2-plain-recursion-and-the-repeated-work). It takes exponential time. For `n = 50` it makes about 40 billion calls.

**Key idea:** There are only `n + 1` different questions. Solve each once. Each needs only the two before it.

| Way | What changes from the way before |
|---|---|
| 1. Plain recursion | The formula, written as code |
| 2. Memoization | Save each answer, and reuse it |
| 3. Tabulation | Fill an array from small to large, with no recursion |
| 4. Two variables | Keep only the two values that are still needed |

**Dry run:** way 4 with `n = 5`. It starts with `previous = F(0) = 0` and `current = F(1) = 1`.

| i | next = previous + current | previous after | current after, which is F(i) |
|---|---|---|---|
| 2 | 0 + 1 = 1 | 1 | 1 |
| 3 | 1 + 1 = 2 | 1 | 2 |
| 4 | 1 + 2 = 3 | 2 | 3 |
| 5 | 2 + 3 = 5 | 3 | 5 |

The last column is the same as the array that way 3 builds.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Way 1: plain recursion. Only for small n.
long long fibPlain(int n) {
    if (n < 2) return n;                         // base cases: F(0) = 0, F(1) = 1
    return fibPlain(n - 1) + fibPlain(n - 2);    // two smaller questions
}

// Way 2: memoization (top-down).
long long fibMemo(int n, vector<long long>& memo) {
    if (n < 2) return n;
    if (memo[n] != -1) return memo[n];  // already solved
    memo[n] = fibMemo(n - 1, memo) + fibMemo(n - 2, memo);
    return memo[n];
}

// Way 3: tabulation (bottom-up).
long long fibTable(int n) {
    vector<long long> dp(n + 1, 0);
    if (n >= 1) dp[1] = 1;  // for n = 0 there is no index 1
    for (int i = 2; i <= n; i++) dp[i] = dp[i - 1] + dp[i - 2];
    return dp[n];
}

// Way 4: two variables.
long long fibTwoVariables(int n) {
    if (n == 0) return 0;
    long long previous = 0, current = 1;  // F(0) and F(1)
    for (int i = 2; i <= n; i++) {
        long long next = previous + current;
        previous = current;
        current = next;
    }
    return current;
}

// How many calls fibPlain(n) makes, counting the first one. Used to check section 2.
long long plainCalls(int n) {
    if (n < 2) return 1;
    return 1 + plainCalls(n - 1) + plainCalls(n - 2);
}

int main() {
    vector<long long> expected = {0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55};
    for (int n = 0; n <= 10; n++) {
        vector<long long> memo(n + 1, -1);
        assert(fibPlain(n) == expected[n]);
        assert(fibMemo(n, memo) == expected[n]);
        assert(fibTable(n) == expected[n]);
        assert(fibTwoVariables(n) == expected[n]);
    }

    // Large values: they do not fit in int, and plain recursion would be far too slow.
    vector<long long> memo(91, -1);
    assert(fibMemo(50, memo) == 12586269025LL);
    assert(fibMemo(90, memo) == 2880067194370816120LL);  // the same memo can be reused
    assert(fibTable(90) == 2880067194370816120LL);
    assert(fibTwoVariables(90) == 2880067194370816120LL);

    assert(plainCalls(5) == 15);
    assert(plainCalls(10) == 177);
    assert(plainCalls(20) == 21891);
    assert(plainCalls(30) == 2692537);
    cout << "All tests passed\n";
}
```

**Complexity:**

| Way | Time | Space | Why |
|---|---|---|---|
| Plain recursion | O(2^n) as an upper limit | O(n) | Every call can make two more. The stack holds one branch. |
| Memoization | O(n) | O(n) | Each value is computed once. Memo and stack grow with n. |
| Tabulation | O(n) | O(n) | One pass over an array. |
| Two variables | O(n) | O(1) | One pass, and two saved values. |

**Edge cases:** `n = 0` and `n = 1`. In way 3, writing `dp[1]` when `n = 0` goes outside the array. `F(92)` is the largest value that fits in `long long`.

**Follow-up:** "n is up to 10^18, and you want the result modulo 1000000007." O(n) is now too slow. [Matrix exponentiation](../11-math-geometry-games/05-matrix-exponentiation.md) needs only O(log n) steps. The small LeetCode version of this problem is solved in [Recursion from zero](../06-recursion-backtracking-greedy/01-recursion-from-zero.md).

### P2. Minimum steps to reduce a number to one (Classic, Medium)

**Problem:** Start with a whole number `n`, where `1 <= n <= 1000000`. In one step you may subtract 1, divide by 2 if the number is divisible by 2, or divide by 3 if it is divisible by 3. Return a shortest list of numbers from `n` down to 1.

**Example:** `n = 10` gives `10, 9, 3, 1`, which is 3 steps.

**Pattern:** 1D DP

**How to recognize it:** "Shortest" asks for a best value. At every number you have up to three choices. Different routes meet at the same number: `10, 9, 3` and `10, 5, 4, 3` both arrive at 3. What you can do from 3 does not depend on the route.

**Brute force:** Try every route with plain recursion. The same numbers are explored again and again, and the number of routes grows much faster than `n`.

A greedy rule is tempting: "divide when you can, by the largest number you can". From 10 it goes `10, 5, 4, 2, 1`, which is 4 steps. It is wrong, because subtracting first reaches 9, and 9 divides by 3 twice.

**Key idea:** Apply the five steps.

1. **State:** `steps[x]` is the fewest steps that turn `x` into 1.
2. **Transition:** the first step leads to `x - 1`, `x / 2` or `x / 3`. Take the best of the allowed ones and add 1.
3. **Base case:** `steps[1] = 0`.
4. **Order:** all three are smaller than `x`, so fill `x` from 2 upwards.
5. **Answer:** `steps[n]`. To get the list, also store `nextValue[x]`, the number that the best first step leads to.

**Dry run:** up to `n = 10`. A dash means that the division is not allowed. On a tie, the code keeps the option that it checked first: subtract, then divide by 2, then by 3.

| x | steps[x - 1] | steps[x / 2] | steps[x / 3] | steps[x] | nextValue[x] |
|---|---|---|---|---|---|
| 2 | 0 | 0 | - | 1 | 1 |
| 3 | 1 | - | 0 | 1 | 1 |
| 4 | 1 | 1 | - | 2 | 3 |
| 5 | 2 | - | - | 3 | 4 |
| 6 | 3 | 1 | 1 | 2 | 3 |
| 7 | 2 | - | - | 3 | 6 |
| 8 | 3 | 2 | - | 3 | 4 |
| 9 | 3 | - | 1 | 2 | 3 |
| 10 | 2 | 3 | - | 3 | 9 |

Now follow the choices from 10: `nextValue[10] = 9`, `nextValue[9] = 3`, `nextValue[3] = 1`. The list is `10, 9, 3, 1`.

The program below has the table version, which also builds the list. It also has the memo version, and a faster one for the follow-up.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Table {
    vector<int> steps;      // steps[x] = fewest steps from x down to 1
    vector<int> nextValue;  // the number that the best first step from x leads to
};

Table buildTable(int limit) {  // limit >= 1
    Table table{vector<int>(limit + 1, 0), vector<int>(limit + 1, 0)};
    for (int x = 2; x <= limit; x++) {
        int best = x - 1;  // subtracting 1 is always allowed
        if (x % 2 == 0 && table.steps[x / 2] < table.steps[best]) best = x / 2;
        if (x % 3 == 0 && table.steps[x / 3] < table.steps[best]) best = x / 3;
        table.steps[x] = 1 + table.steps[best];
        table.nextValue[x] = best;
    }
    return table;
}

vector<int> pathToOne(const Table& table, int n) {
    vector<int> path = {n};
    // steps[n] describes the way from n to the goal, so walk forwards. No reverse is needed.
    for (int x = n; x > 1; x = table.nextValue[x]) path.push_back(table.nextValue[x]);
    return path;
}

// Top-down version. memo must have n + 1 entries, all -1. The depth can reach n.
int stepsMemo(int x, vector<int>& memo) {
    if (x == 1) return 0;
    if (memo[x] != -1) return memo[x];
    int best = stepsMemo(x - 1, memo);
    if (x % 2 == 0) best = min(best, stepsMemo(x / 2, memo));
    if (x % 3 == 0) best = min(best, stepsMemo(x / 3, memo));
    return memo[x] = best + 1;
}

// Follow-up for huge n: subtract only as far as the next number that divides.
int stepsLarge(int n, unordered_map<int, int>& memo) {
    if (n <= 1) return 0;
    auto found = memo.find(n);
    if (found != memo.end()) return found->second;
    int best = n - 1;  // never divide at all
    best = min(best, n % 2 + 1 + stepsLarge(n / 2, memo));
    if (n >= 3) best = min(best, n % 3 + 1 + stepsLarge(n / 3, memo));
    memo[n] = best;
    return best;
}

// A simple model for testing: plain recursion with no saved answers. Small x only.
int stepsBrute(int x) {
    if (x == 1) return 0;
    int best = stepsBrute(x - 1);
    if (x % 2 == 0) best = min(best, stepsBrute(x / 2));
    if (x % 3 == 0) best = min(best, stepsBrute(x / 3));
    return best + 1;
}

bool isLegalPath(const vector<int>& path) {
    for (int i = 1; i < (int)path.size(); i++) {
        int from = path[i - 1], to = path[i];
        bool legal = to == from - 1 || (from % 2 == 0 && to == from / 2)
                                    || (from % 3 == 0 && to == from / 3);
        if (!legal) return false;
    }
    return path.back() == 1;
}

int main() {
    const int limit = 1000000;
    Table table = buildTable(limit);

    assert((pathToOne(table, 10) == vector<int>{10, 9, 3, 1}));  // greedy needs 4 steps
    assert((pathToOne(table, 1) == vector<int>{1}));             // already done
    assert(table.steps[19] == 4);
    assert(table.steps[729] == 6);  // 729 = 3^6, and one step shrinks a number at most 3 times

    for (int n = 1; n <= 40; n++) assert(table.steps[n] == stepsBrute(n));

    vector<int> memo(5001, -1);
    unordered_map<int, int> largeMemo;
    for (int n = 1; n <= 5000; n++) {
        assert(stepsMemo(n, memo) == table.steps[n]);
        assert(stepsLarge(n, largeMemo) == table.steps[n]);
    }

    vector<int> path = pathToOne(table, limit);
    assert(isLegalPath(path));
    assert((int)path.size() - 1 == table.steps[limit]);
    assert(stepsLarge(limit, largeMemo) == table.steps[limit]);
    assert(stepsLarge(387420489, largeMemo) == 18);  // 3^18
    cout << "All tests passed\n";
}
```

**Complexity:** The table takes O(n) time, because each number does at most three checks, and O(n) space for the two arrays. Walking the path takes one move for each step of the answer. `stepsMemo` is also O(n) time and space. Its first call goes down through `x - 1` all the way to 1, so for `n = 1000000` it risks a stack overflow. Prefer the table here.

**Edge cases:** `n = 1` needs 0 steps. Test a number such as 10, where the greedy rule fails.

**Follow-up:** "Now n is up to 2 * 10^9, and you need only the count." An array of that size is too big. Notice that you subtract 1 only to reach a number that divides. Say `r = n % d`. Subtracting `r + m * d` and then dividing by `d` takes `r + m * d + 1` steps. Subtracting `r`, dividing, then subtracting `m` reaches the same number in `r + 1 + m` steps, which is never more. So `stepsLarge` jumps straight to `n / 2` or `n / 3` and pays the remainder. (The option `n - 1` covers a way with no division at all.) Every number that it visits is `n / (2^a * 3^b)`, rounded down, so there are only O(log^2 n) states. That is also its time and memory, with hash lookups that are O(1) on average. The recursion depth is O(log n).

### P3. Print the actual path from a DP table (Classic, Medium)

**Problem:** A grid of numbers has `m` rows and `n` columns, with `1 <= m, n <= 200` and values from -1000 to 1000. Walk from the top left cell to the bottom right cell, moving only right or down. Return the cells of a path with the smallest sum.

**Example:**

```text
1  3  2
2  9  1
8  7  2
```

The answer is `(0,0), (0,1), (0,2), (1,2), (2,2)`, with values `1 + 3 + 2 + 1 + 2 = 9`. A cell is written as (row, column), and both start at 0.

**Pattern:** Grid DP

**How to recognize it:** You need a smallest sum over paths. You can only move right or down, so you never return to a cell. The best way to finish from a cell does not depend on how you reached it. The extra demand is "return the path", so you need more than the final number. The value alone is LeetCode 64, Minimum Path Sum, a [grid DP](03-grid-dp.md) problem.

**Brute force:** Try every path. It has `m + n - 2` moves, and you choose which of them go down. That gives C(m + n - 2, m - 1) paths, where C(a, b) is the number of ways to choose b things out of a. Adding up one path costs O(m + n), and a 20 by 20 grid already has about 35 billion paths.

Greedy fails too. If you always step to the smaller neighbor, you walk `1, 2, 8, 7, 2`, which is 20.

**Key idea:** `dp[r][c]` is the smallest sum of a path from the start to cell (r, c), including that cell. You enter a cell from above or from the left, so `dp[r][c] = grid[r][c] + min(dp[r - 1][c], dp[r][c - 1])`. The first row and the first column have only one way in. After the table is full, start at the end. The path came from the neighbor, above or left, with the smaller `dp`. Step there and repeat.

**Dry run:** first fill the table, row by row.

```text
grid            dp
1  3  2          1   4   6
2  9  1          3  12   7
8  7  2         11  18   9
```

Then walk back from (2,2).

| At cell | dp here | dp above | dp left | Move |
|---|---|---|---|---|
| (2,2) | 9 | 7 | 18 | up to (1,2) |
| (1,2) | 7 | 6 | 12 | up to (0,2) |
| (0,2) | 6 | none | 4 | left to (0,1) |
| (0,1) | 4 | none | 1 | left to (0,0) |
| (0,0) | 1 | none | none | stop |

The cells were collected from the end to the start, so reverse the list.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// The grid must have at least one row and one column.
vector<pair<int, int>> cheapestPath(const vector<vector<int>>& grid) {
    int rows = grid.size(), cols = grid[0].size();
    vector<vector<int>> dp(rows, vector<int>(cols, 0));  // sums stay within +-399,000
    for (int r = 0; r < rows; r++) {
        for (int c = 0; c < cols; c++) {
            int before = 0;  // used only by the start cell
            if (r > 0 && c > 0) before = min(dp[r - 1][c], dp[r][c - 1]);
            else if (r > 0) before = dp[r - 1][c];  // first column: only from above
            else if (c > 0) before = dp[r][c - 1];  // first row: only from the left
            dp[r][c] = grid[r][c] + before;
        }
    }

    vector<pair<int, int>> path;
    int r = rows - 1, c = cols - 1;
    path.push_back({r, c});
    while (r > 0 || c > 0) {
        if (r == 0) c--;
        else if (c == 0) r--;
        else if (dp[r - 1][c] <= dp[r][c - 1]) r--;  // on a tie, either one is a best path
        else c--;
        path.push_back({r, c});
    }
    reverse(path.begin(), path.end());  // we walked from the end to the start
    return path;
}

int pathSum(const vector<vector<int>>& grid, const vector<pair<int, int>>& path) {
    int sum = 0;
    for (auto [r, c] : path) sum += grid[r][c];
    return sum;
}

bool isLegalPath(const vector<vector<int>>& grid, const vector<pair<int, int>>& path) {
    pair<int, int> start = {0, 0};
    pair<int, int> goal = {(int)grid.size() - 1, (int)grid[0].size() - 1};
    if (path.front() != start || path.back() != goal) return false;
    for (int i = 1; i < (int)path.size(); i++) {
        int down = path[i].first - path[i - 1].first;
        int right = path[i].second - path[i - 1].second;
        if (!((down == 1 && right == 0) || (down == 0 && right == 1))) return false;
    }
    return true;
}

// A simple model for testing: the best sum from (r, c) to the goal, trying every path.
int bruteBest(const vector<vector<int>>& grid, int r, int c) {
    int rows = grid.size(), cols = grid[0].size();
    if (r == rows - 1 && c == cols - 1) return grid[r][c];
    int best = INT_MAX;
    if (r + 1 < rows) best = min(best, bruteBest(grid, r + 1, c));
    if (c + 1 < cols) best = min(best, bruteBest(grid, r, c + 1));
    return grid[r][c] + best;
}

int main() {
    vector<vector<int>> grid = {{1, 3, 2}, {2, 9, 1}, {8, 7, 2}};
    vector<pair<int, int>> expected = {{0, 0}, {0, 1}, {0, 2}, {1, 2}, {2, 2}};
    assert(cheapestPath(grid) == expected);
    assert(pathSum(grid, expected) == 9);

    assert((cheapestPath({{7}}) == vector<pair<int, int>>{{0, 0}}));                  // one cell
    assert((cheapestPath({{4, 1, 2}}) == vector<pair<int, int>>{{0, 0}, {0, 1}, {0, 2}}));
    assert((cheapestPath({{4}, {1}}) == vector<pair<int, int>>{{0, 0}, {1, 0}}));

    // Negative values are allowed, and this grid is not square. The best path is -1, -5, -1, -4.
    vector<vector<int>> negative = {{-1, -5}, {-2, -1}, {-3, -4}};
    assert(pathSum(negative, cheapestPath(negative)) == -11);

    mt19937 random(7);
    for (int test = 0; test < 500; test++) {
        int rows = 1 + random() % 5, cols = 1 + random() % 5;
        vector<vector<int>> g(rows, vector<int>(cols));
        for (auto& row : g)
            for (int& value : row) value = (int)(random() % 21) - 10;
        vector<pair<int, int>> path = cheapestPath(g);
        assert(isLegalPath(g, path));
        assert(pathSum(g, path) == bruteBest(g, 0, 0));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(m * n) time to fill the table, plus O(m + n) to walk back. O(m * n) space for the table, and O(m + n) for the returned path.

**Edge cases:** a single cell; a single row or column; negative values; and ties, where more than one path is best.

**Follow-up:** "Use less memory." The value needs only one row of `dp`. But then you cannot walk back through values, so store one true or false for each cell: "did I come from above?" That is still m * n entries, but each can be one bit in a `vector<bool>`. A second follow-up: "How many best paths are there?" Keep a second table of counts. Each cell adds the counts of the neighbors that give the minimum, so on a tie it adds both. The count can be huge, so expect to return it modulo some number.

### P4. Number of Ways to Stay in the Same Place After Some Steps ([LeetCode 1269](https://leetcode.com/problems/number-of-ways-to-stay-in-the-same-place-after-some-steps/), Hard)

**Problem:** A pointer starts at cell 0 of an array with `arrLen` cells. In each step it moves one cell left, moves one cell right, or stays, and it never leaves the array. Count the ways to be at cell 0 after exactly `steps` steps, modulo 1000000007 (the remainder after dividing by it), where `1 <= steps <= 500` and `1 <= arrLen <= 1000000`.

**Example:** `steps = 4, arrLen = 10` gives `9`. Write R, L and S for right, left and stay. `SSSS` is 1 way. One R, a later L and two S make 6 ways. `RRLL` and `RLRL` are the last 2.

**Pattern:** Counting DP

**How to recognize it:** "How many ways" with "modulo 1000000007" points to counting DP. "Exactly `steps` steps", with up to three moves in each, is a chain of choices. The limits are very uneven: `steps` is at most 500, but `arrLen` can be 10^6. So ask which part of the array can matter. The rest is the [five steps](#5-the-five-step-method) and [space optimization](#space-optimization).

**Brute force:** Try every allowed move at every step, and count the sequences that end at cell 0. That takes O(3^steps) time as an upper limit and O(steps) stack. It is hopeless for 500 steps.

**Key idea:** A way that visits cell `i` and ends at cell 0 needs at least `i` steps to get there and `i` steps to return. So `2 * i <= steps`. Only the first `width = min(arrLen, steps / 2 + 1)` cells matter, which is at most 251.

1. **State:** after `t` steps, `ways[i]` is the number of ways to stand at cell `i` without leaving the first `width` cells.
2. **Transition:** the last move came from cell `i - 1`, `i` or `i + 1`. Add the ones that exist. Each way is in exactly one of these groups. Keep only the remainder after each sum: with only additions, the final remainder is the same.
3. **Base case:** before the first step, `ways[0] = 1` and the rest are 0.
4. **Order:** step by step. A step reads only the step before it, so keep one row and build the next.
5. **Answer:** `ways[0]` after the last step.

**Dry run:** `steps = 4, arrLen = 10`, so `width = min(10, 3) = 3`. Each sum uses the row above.

| t | ways[0] | ways[1] | ways[2] |
|---|---|---|---|
| 0 | 1 | 0 | 0 |
| 1 | 1 + 0 = 1 | 1 + 0 + 0 = 1 | 0 + 0 = 0 |
| 2 | 1 + 1 = 2 | 1 + 1 + 0 = 2 | 1 + 0 = 1 |
| 3 | 2 + 2 = 4 | 2 + 2 + 1 = 5 | 2 + 1 = 3 |
| 4 | 4 + 5 = 9 | 4 + 5 + 3 = 12 | 5 + 3 = 8 |

In the full array, 9 ways end at cell 2, not 8. The missing way, `RRRL`, visits cell 3. It has no step left to return, so `ways[0]` is not affected.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int numWays(int steps, int arrLen) {
        const int MOD = 1000000007;
        // from a cell farther right than steps / 2, there is no time to walk there and back
        int width = min(arrLen, steps / 2 + 1);
        vector<int> ways(width, 0);
        ways[0] = 1;  // before the first step
        for (int t = 1; t <= steps; t++) {
            vector<int> next(width, 0);  // a new row, so that every read sees the step before
            for (int i = 0; i < width; i++) {
                long long total = ways[i];                // stayed (long long: three terms)
                if (i > 0) total += ways[i - 1];          // came from the left
                if (i + 1 < width) total += ways[i + 1];  // came from the right
                next[i] = total % MOD;
            }
            ways = next;
        }
        return ways[0];
    }
};

int main() {
    Solution solution;
    assert(solution.numWays(4, 10) == 9);
    assert(solution.numWays(3, 2) == 4);
    assert(solution.numWays(4, 2) == 8);    // RRLL would leave an array of 2 cells
    assert(solution.numWays(1, 1) == 1);    // the smallest input
    assert(solution.numWays(500, 1) == 1);  // one cell: only "stay"

    // With 2 cells each step is "stay" or "switch", and the number of switches must be even.
    // Half of the 2^500 sequences have that, so the answer is 2^499.
    long long power = 1;
    for (int i = 0; i < 499; i++) power = power * 2 % 1000000007;
    assert(solution.numWays(500, 2) == power);

    // A huge array gives the same answer as one with just the cells that matter.
    assert(solution.numWays(500, 1000000) == solution.numWays(500, 251));
    cout << "All tests passed\n";
}
```

**Complexity:** O(steps * width) time, because each of the `steps` rows has `width` entries with at most three terms each. O(width) space for two rows.

**Edge cases:** `arrLen = 1`; `arrLen` far larger than `steps`; and a sum of three values below the modulus, which can be too big for `int`.

**Follow-up:** "Now `steps` is up to 10^9 and `arrLen` is at most 50." One step multiplies the row by a fixed `arrLen` by `arrLen` matrix. [Matrix exponentiation](../11-math-geometry-games/05-matrix-exponentiation.md) raises that matrix to the power `steps` in O(arrLen^3 * log steps) time.

### P5. Frog Jump ([LeetCode 403](https://leetcode.com/problems/frog-jump/), Hard)

**Problem:** `stones` lists the positions of stones in a river in strictly increasing order, with `2 <= stones.length <= 2000`, `stones[0] = 0` and `stones[i] <= 2^31 - 1`. A frog starts on the first stone, and its first jump has length 1. After a jump of length `k`, the next one has length `k - 1`, `k` or `k + 1`, goes forward, and lands on a stone. Can the frog reach the last stone?

**Example:** `[0,1,3,5,6,8,12,17]` gives `true`. The frog visits 0, 1, 3, 5, 8, 12, 17 with jumps of 1, 2, 2, 3, 4, 5.

**Pattern:** 1D DP

**How to recognize it:** "Can it reach" is a yes or no question. "The next jump depends on the last jump" says that the position is not enough: on the same stone, different last jumps allow different futures. This is [Way 3, ask what you must remember](#way-3-ask-what-you-must-remember): the state is (stone, last jump). Different routes can arrive at the same pair. At most 2000 stones allows O(n^2) states. Positions up to 2^31 - 1 mean that you index by stone, not by position.

**Brute force:** From each stone try the three lengths, find the landing stone with binary search, and recurse. That is O(3^n * log n) time as an upper limit, and O(n) stack. Greedy, "always make the longest jump you can", fails on the example. It visits 0, 1, 3, 6, 8, arrives at 8 with a jump of 2, and finds no stone at 9, 10 or 11.

**Key idea:** `can[i][k]` is true if the frog can arrive at stone `i` with a last jump of length `k`. Think about that last jump. It started at an earlier stone `j`, so `k = stones[i] - stones[j]`. The jump before it had length `k - 1`, `k` or `k + 1`:

`can[i][k] = can[j][k - 1] or can[j][k] or can[j][k + 1]`

- **Base case:** `can[0][0]` is true. From length 0 the choices are -1, 0 and 1, and only 1 goes forward. So the first-jump rule needs no extra code.
- **Order and answer:** fill stones from left to right. The answer is true if any `can[n - 1][k]` is true.
- **Bound:** `k <= i` at stone `i`. Jump number `m` has length at most `m`, because the length starts at 1 and grows by at most 1. And `m <= i`, because every jump moves forward by at least one stone. So the table has `n` rows and columns `0` to `n`, which also covers the read of `k + 1`. While `j` moves left, the gap grows, so stop when it exceeds `i`.

**Dry run:** the example. "From 5, k = 1" means a jump of length 1 from position 5.

| i | Position | Jumps that work | Lengths k with `can[i][k]` true |
|---|---|---|---|
| 0 | 0 | start | 0 |
| 1 | 1 | from 0, k = 1 | 1 |
| 2 | 3 | from 1, k = 2 | 2 |
| 3 | 5 | from 3, k = 2 | 2 |
| 4 | 6 | from 5, k = 1; from 3, k = 3 | 1, 3 |
| 5 | 8 | from 6, k = 2; from 5, k = 3 | 2, 3 |
| 6 | 12 | from 8, k = 4 | 4 |
| 7 | 17 | from 12, k = 5 | 5 |

Position 8 cannot be reached from 3 with `k = 5`: that needs a jump of 4, 5 or 6 into position 3, which has only 2. The last row is not empty, so the answer is true.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool canCross(vector<int>& stones) {
        int n = stones.size();
        // can[i][k]: the frog can arrive at stone i with a last jump of length k
        vector<vector<bool>> can(n, vector<bool>(n + 1, false));
        can[0][0] = true;
        for (int i = 1; i < n; i++) {
            for (int j = i - 1; j >= 0; j--) {
                int k = stones[i] - stones[j];  // no overflow: no position is negative
                if (k > i) break;               // too long, and a farther j is longer still
                can[i][k] = can[j][k - 1] || can[j][k] || can[j][k + 1];
            }
        }
        for (bool arrived : can[n - 1])
            if (arrived) return true;
        return false;
    }
};

int main() {
    Solution solution;
    auto cross = [&](vector<int> stones) { return solution.canCross(stones); };

    assert(cross({0, 1, 3, 5, 6, 8, 12, 17}));
    assert(!cross({0, 1, 2, 3, 4, 8, 9, 11}));  // nothing before 8 allows a long enough jump
    assert(cross({0, 1}));                      // two stones
    assert(!cross({0, 2}));                     // the first jump must be 1
    assert(cross({0, 1, 3, 6, 10, 15}));        // every jump grows, so k = i at each stone
    assert(!cross({0, 1, 2147483647}));         // the largest position

    vector<int> row(2000);
    iota(row.begin(), row.end(), 0);  // 0, 1, 2, ..., 1999: jump 1 every time
    assert(cross(row));
    row.back() = 2147483647;
    assert(!cross(row));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time, because there are at most n(n - 1) / 2 pairs of stones, with constant work for each. O(n^2) space for the table of n * (n + 1) true or false values.

**Edge cases:** `stones[1]` is not 1; only two stones; a huge gap; and positions near the `int` limit, where an expression such as `position + k` can overflow.

**Follow-up:** "Return the stones that the frog visits." [Walk back through the values](#8-how-to-print-the-solution-not-only-its-value). Start at the final stone of the river, with any `k` that is true there. The previous stone is at the current position minus `k`, found by binary search. Its length is whichever of `k - 1`, `k`, `k + 1` is true there. Repeat until stone 0, then reverse the list.

## Common pitfalls

1. **A vague state.** "`dp[i]` is the answer for `i`" can mean "using the first `i` items" or "ending at item `i`". These need different transitions and a different final answer. **Fix:** write the full sentence above your table.

2. **A state that misses information.** In the `a` and `b` strings of [section 6](#6-how-to-find-the-state), `dp[len]` alone cannot tell whether another `a` is allowed. **Fix:** if two situations with the same state can have different answers, add a part to the state.

3. **A "not computed" mark that can be a real answer.** With `if (memo[x] != 0) return memo[x];`, every state whose true answer is 0 is computed again and again. The time can become exponential again. **Fix:** use a value that no answer can have, such as `-1` for counts, or keep a separate `computed` array.

4. **A memo passed by value.** `int solve(int x, vector<int> memo)` copies the whole table on every call, and what the call learns is lost. **Fix:** pass `vector<int>& memo`, and create it once, outside the recursion.

5. **The wrong fill order.** If `dp[i]` reads `dp[i + 1]` and your loop goes upwards, you read values that are not ready. Nothing crashes, but the answer is wrong. **Fix:** check what each entry reads, and fill those entries first.

6. **Wrong borders.** A table of size `n` has no index `n`, so you often need `n + 1`. A missing neighbor read as 0 looks like a free path when you take `min` of positive costs. **Fix:** handle the borders separately, or give impossible states a value that never wins.

7. **Overflow.** Counts of ways grow very fast. Also, `INT_MAX + 1` overflows when `INT_MAX` is your "impossible" value. **Fix:** use `long long`, apply the modulo after each addition if the problem gives one, and choose a large value that is still safe to add to.

8. **Recursion that is too deep.** A memo solution with `n = 1000000` that steps down by 1 can crash with a stack overflow. **Fix:** fill a table with a loop.

## Practice list

For each problem, write the five steps before the code.

- [ ] [N-th Tribonacci Number](https://leetcode.com/problems/n-th-tribonacci-number/) (LeetCode 1137, Easy): like Fibonacci, with three saved values.
- [ ] [Climbing Stairs](https://leetcode.com/problems/climbing-stairs/) (LeetCode 70, Easy): the last move is one step or two.
- [ ] [Min Cost Climbing Stairs](https://leetcode.com/problems/min-cost-climbing-stairs/) (LeetCode 746, Easy): the same moves, with `min` instead of `+`.
- [ ] [Pascal's Triangle II](https://leetcode.com/problems/pascals-triangle-ii/) (LeetCode 119, Easy): keep one row, and update it from right to left.
- [ ] [Counting Bits](https://leetcode.com/problems/counting-bits/) (LeetCode 338, Easy): the answer for `i` comes from the answer for `i / 2`.
- [ ] [2 Keys Keyboard](https://leetcode.com/problems/2-keys-keyboard/) (LeetCode 650, Medium): the last block of work was one copy and some pastes, so look at the divisors of `n`.
- [ ] [Count Ways To Build Good Strings](https://leetcode.com/problems/count-ways-to-build-good-strings/) (LeetCode 2466, Medium): the state is the length, and there are two possible last blocks.
- [ ] [Integer Replacement](https://leetcode.com/problems/integer-replacement/) (LeetCode 397, Medium): memoize, and watch for overflow in `n + 1`.
- [ ] [Arithmetic Slices](https://leetcode.com/problems/arithmetic-slices/) (LeetCode 413, Medium): count the slices that end at each index.
- [ ] [House Robber](https://leetcode.com/problems/house-robber/) (LeetCode 198, Medium): take the house or skip it.
- [ ] [Minimum Path Sum](https://leetcode.com/problems/minimum-path-sum/) (LeetCode 64, Medium): write it with one row, then print the path with the full table.
- [ ] [Best Team With No Conflicts](https://leetcode.com/problems/best-team-with-no-conflicts/) (LeetCode 1626, Medium): sort first, then find the best team that ends with each player.
- [ ] [Longest Increasing Path in a Matrix](https://leetcode.com/problems/longest-increasing-path-in-a-matrix/) (LeetCode 329, Hard): memoized depth-first search, because a row by row loop does not give a valid order.
- [ ] [Minimum Number of Days to Eat N Oranges](https://leetcode.com/problems/minimum-number-of-days-to-eat-n-oranges/) (LeetCode 1553, Hard): the follow-up idea of P2 with a goal of 0.

## Interview questions

<details>
<summary><strong>Q1. How do you know that a problem can be solved with dynamic programming?</strong></summary>

I look for two properties. Optimal substructure means that a best answer is built from best answers to smaller problems of the same kind. Overlapping subproblems means that the same smaller problem is needed many times. In practice I write the brute force recursion and check whether the same arguments appear again, and whether the number of different arguments is small enough to store.

</details>

<details>
<summary><strong>Q2. What is the difference between memoization and tabulation?</strong></summary>

Memoization keeps the recursion and caches each result, so it computes only the states that it reaches. Tabulation fills a table with loops, so I must choose an order in which every value is ready before it is read. Tabulation uses no call stack, and it often lets me drop old rows to save memory. When both compute the same states with the same transition, they have the same time complexity.

</details>

<details>
<summary><strong>Q3. When is greedy enough, and when do you need DP?</strong></summary>

Greedy is enough when I can prove that some best solution starts with the choice that my local rule picks. If I cannot prove it, I look for a small counterexample, such as paying 6 with coins 1, 3 and 4. DP compares every choice, so it does not depend on such a proof. It usually costs more time and memory.

</details>

<details>
<summary><strong>Q4. How do you work out the time and space of a DP solution?</strong></summary>

Time is the number of states multiplied by the work for one state. A table of n by m states with a loop of length k inside costs O(n * m * k). Space is the size of the table, and a memo solution also needs stack frames for the longest chain of calls. If each row reads only the row above, I can reduce the table to one or two rows.

</details>

<details>
<summary><strong>Q5. Your DP returns the best value. How do you return the actual solution?</strong></summary>

I either store the winning choice for each state, or I walk back through the table and find which earlier state explains each value. Both walk from the final state to a base case, and the cost is small compared with filling the table. The catch is memory: if I reduced the table to one row, the history is gone. Then I keep a compact choice record for each state.

Likely follow-up: "What about ties?" Any tied choice gives a correct best solution, unless the problem asks for a certain one, such as the smallest in dictionary order.

</details>

<details>
<summary><strong>Q6. You cannot find the state. What do you do?</strong></summary>

I write the plain recursion that tries every choice, and I list its parameters. I keep the ones that change what can happen next, and I make the function return the value of the remaining part instead of passing the total along. If two calls with equal parameters could still have different answers, something is missing. Then I count the states to see whether they fit.

</details>
