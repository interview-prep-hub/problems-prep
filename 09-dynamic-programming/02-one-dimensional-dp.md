# 1D Dynamic Programming

> **Level:** Beginner · **Priority:** T1 · **Time:** 360 min · **Read first:** [Dynamic programming from zero](01-dp-from-zero.md) · **Next:** [Grid DP](03-grid-dp.md)

In 1D dynamic programming (DP), one number, usually the length of a prefix, describes each subproblem. (A **subproblem** is a smaller copy of the question. A **prefix** is the first `i` items. The numbers that describe a subproblem are its **state**.) You store the answers in a one-dimensional array and build each one from earlier ones.

## Quick revision

- **State:** say `dp[i]` in one full sentence, such as "the best answer for the first `i` items".
- With that meaning, the array has size `n + 1`, `dp[0]` is the empty prefix, and the last item of prefix `i` is `items[i - 1]`.
- **Last step analysis:** list every possible last decision. Each one leaves a smaller prefix.
- **Combine the choices:** `min` or `max` for a best value, `+` for counting, "or" for yes or no.
- **Fixed look-back:** `dp[i]` uses `dp[i-1]`, `dp[i-2]`, and so on (stairs, decoding digits, tiling).
- **Take or skip:** `dp[i] = max(dp[i-1], dp[i-2] + value)`.
- **Partition:** the last piece is items `j` to `i-1`, so try all `j < i`.
- **Jump forward:** if taking item `i` blocks later items, fill the array from the back.
- **Weighted scheduling:** sort jobs by end time, and binary search for the earlier jobs that fit.
- **Circle:** the first and last items are neighbors. Solve two lines (drop the first, drop the last) and keep the better one.
- **Exactly d pieces:** add the number of pieces to the state: `dp[t][i]`.
- If `dp[i]` needs only the last few values, keep variables instead of the array.
- **Time** is (number of states) times (work per state). Fixed look-back is O(n), trying all `j` is O(n^2).
- Counting answers grow fast. Use `long long`, or take the remainder if the problem gives a modulus.

## How to recognize it

Ask these questions. If the answers are all yes, try 1D DP.

1. Do the items come in a fixed order (an array, a string, a staircase, the numbers 0 to n), or can you sort them into a useful one?
2. Does the problem ask for the **best value**, the **number of ways**, or **whether it is possible**?
3. If you make the last decision (or the first one), is the rest the same question on fewer items?
4. Is one index enough to describe what is left, with no need to remember the earlier choices?
5. Would plain recursion ask for the same index again and again?

| Words in the problem | What they tell you |
|---|---|
| "how many distinct ways to reach step n" | Counting with a fixed look-back |
| "cannot pick two adjacent items" | Take or skip |
| "each one stays alone or pairs with one other" | Look at the last item: alone, or paired with any earlier one |
| "choosing x removes x - 1 and x + 1" | Take or skip over the **values**, not the positions |
| "arranged in a circle", "first and last are neighbors" | Two linear runs |
| "decode the string", "how many ways to read it" | Look back one or two characters, with a validity test |
| "tile a 2 x n board" | Fixed look-back, sometimes with a second state for a half-filled column |
| "can the string be split into dictionary words" | Partition: try every start of the last word |
| "partition into contiguous pieces", "each piece at most k long" | Partition: try every length of the last piece |
| "minimum number of squares that add up to n" | Try every possible last number |
| "if you solve question i, you must skip the next x" | Fill from the back |
| "jobs with start, end and profit, no overlap, maximum profit" | Sort by end time, then DP with binary search |
| "in exactly d days, in the given order" | Partition with a second dimension for the number of pieces |
| "return all possible sentences" | DP to prune, then backtracking to build them |
| "modulo 10^9 + 7" | Usually a counting DP |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Moves on a grid, such as right and down | [Grid DP](03-grid-dp.md) | The state needs a row and a column. |
| Each item usable once, with a capacity or a target sum | [0/1 knapsack](04-zero-one-knapsack.md) | The state must also remember how much capacity is used. |
| Unlimited coins and a target amount | [Unbounded knapsack](05-unbounded-knapsack.md) | The index is an amount. Loop order decides what you count. |
| Longest increasing **subsequence** (you may skip items) | [Longest increasing subsequence](06-longest-increasing-subsequence.md) | It is a special 1D DP with a faster method. |
| Two strings compared | [LCS and edit distance](07-lcs-and-edit-distance.md) | You need one index for each string. |
| Best sum of one contiguous subarray | [Kadane's algorithm](../05-core-patterns/08-kadane-and-subarray-dp.md) | Here `dp[i]` means "ending exactly at i". |
| Removing an item makes its two sides neighbors | [Interval DP](09-interval-dp.md) | The subproblem has two ends. |
| You must remember a mode, such as "holding a stock" | [State machine DP](10-state-machine-dp.md) | One value per index is not enough. |
| Take or skip on a tree | [Tree DP](11-tree-dp.md) | The "previous items" are children, not a prefix. |
| "minimize the largest piece sum" with k pieces and non-negative values | [Binary search on the answer](../04-sorting-searching/07-binary-search-on-answer.md) | A greedy check for one guess is much faster than DP. |
| The most non-overlapping intervals, all of equal worth | [Merge intervals](../05-core-patterns/09-merge-intervals.md) | Greedy by earliest end is already optimal. |
| "list all ways" and nothing to count or compare | [Backtracking](../06-recursion-backtracking-greedy/02-backtracking-subsets.md) | The output itself can be exponential. |

## 1. The idea in plain English

Imagine you stand on a staircase and write on each step the number of ways to reach it. To fill in a new step, you do not walk all the paths again. You read the numbers on the steps just below.

You climb 1 or 2 steps at a time. How many ways are there to reach step 4? Listed by hand, there are 5:

```text
1+1+1+1    2+1+1    1+2+1    |    1+1+2    2+2
          (last move is 1)   |   (last move is 2)
```

Look at the **last move**. If it is 1 step, you came from step 3, and the three paths on the left are exactly the 3 ways to reach step 3, each with `+1` added. If it is 2 steps, you came from step 2, and the two paths on the right are the 2 ways to reach step 2. So:

```text
ways[4] = ways[3] + ways[2] = 3 + 2 = 5
```

That is the whole method: describe a subproblem with an index, look at the last move, and add up (or compare) the smaller answers.

## 2. What dp[i] means

Write the meaning of `dp[i]` as a sentence before you write code. Three meanings cover almost every 1D problem.

| Meaning of dp[i] | Where the answer is | Typical use |
|---|---|---|
| Answer for the **first i items** | `dp[n]` | Default choice: robbing houses, splitting strings |
| Answer for the items **from i to the end** | `dp[0]` | A choice that affects later items |
| Best answer that **ends exactly at item i** | The best over all `i` | Kadane, increasing subsequences |

```text
s            =    l    e    e    t
index i      = 0    1    2    3    4        dp has 5 slots
dp[2] talks about "le", and its last character is s[1]
```

The "first i items" meaning gives you a clean base case. `dp[0]` is the empty prefix. For a count it is usually 1, because there is one way to do nothing. For a minimum cost or a maximum profit it is usually 0. For yes or no it is usually true.

## 3. Last step analysis

This is how you find the formula (also called the **transition**).

1. Imagine a finished solution for the first `i` items.
2. Ask: what was the last decision? List **every** possibility.
3. For each one, find which smaller prefix is left, and what the decision adds.
4. Combine the possibilities.

| The question asks for | Combine with | `dp[0]` | An impossible state holds |
|---|---|---|---|
| Maximum value | `max` | usually 0 | a very small number |
| Minimum cost | `min` | usually 0 | a very large number (infinity) |
| Number of ways | `+` | usually 1 | 0 |
| Is it possible? | "or" | true | false |

Two checks make the formula correct. The choices must **cover** every solution. For counting, they must also **not overlap**, or you count a solution twice.

## 4. The shapes of 1D DP

### Shape A: fixed look-back

`dp[i]` reads a fixed number of earlier cells. Climbing stairs reads two. Tribonacci reads three. Since older cells are never read again, a few variables replace the array.

### Shape B: take or skip

For each item you decide: take it or skip it. Taking it forbids the item before it.

```text
dp[i] = max( dp[i-1],                    skip item i-1
             dp[i-2] + value[i-1] )      take it, so item i-2 is not allowed
```

### Shape C: partition (try every last piece)

The items are cut into **contiguous** pieces: each piece is a run of neighbors with no gaps. The last piece is items `j` to `i-1`, and before it lies the prefix of length `j`.

```text
items:  [ ........ prefix of length j ........ ][ last piece: j .. i-1 ]
                      dp[j]                          cost(j, i-1)

dp[i] = best over all j < i of ( dp[j] combined with cost(j, i-1) )
```

This is O(n^2) pairs `(j, i)`. Walk `j` **downward** from `i-1`, so the last piece grows by one item each step and you can update its cost instead of computing it again.

### Shape D: jump forward (fill from the back)

If taking item `i` blocks the next few items, then "from i to the end" is the easy meaning. `dp[i]` is the better of `dp[i+1]` (skip) and `value + dp[next free index]` (take).

### Shape E: weighted scheduling

Each job has a start, an end and a profit. You want the most profit from jobs that do not overlap. Sort by end time. Then for job number `i` in that order, the earlier jobs that fit with it are exactly those with `end <= start of job i`. In a sorted list of ends they form a prefix, so binary search finds its length `p`:

```text
dp[i] = max( dp[i-1],             skip job i
             dp[p] + profit_i )   take it, with the best of the first p jobs
```

### Shape F: a circle, solved as two lines

In a circle the first and last items are neighbors, so they cannot both be taken. Every legal choice therefore avoids at least one of them. Solve the line without the first item and the line without the last item, and keep the better result. [P5](#p5-house-robber-ii-leetcode-213-medium) shows why this loses nothing and allows nothing illegal.

### The templates in code

```cpp compile
// Shape B: best sum with no two neighbors taken.
long long takeOrSkip(const vector<int>& value) {
    long long twoBack = 0, oneBack = 0;  // dp[i-2] and dp[i-1]
    for (int x : value) {
        long long current = max(oneBack, twoBack + x);
        twoBack = oneBack;
        oneBack = current;
    }
    return oneBack;
}

// Shape C: cheapest way to cut n items into pieces. cost(j, last) prices one piece.
// Every piece needs a real price. For a forbidden piece, skip it: do not add LLONG_MAX.
long long cheapestSplit(int n, const function<long long(int, int)>& cost) {
    vector<long long> dp(n + 1, LLONG_MAX);
    dp[0] = 0;
    for (int i = 1; i <= n; i++)
        for (int j = i - 1; j >= 0; j--)  // the last piece is j .. i-1
            dp[i] = min(dp[i], dp[j] + cost(j, i - 1));
    return dp[n];
}

// Shape E: jobs are {end, start, profit}, with start < end. A job may start when another ends.
long long bestSchedule(vector<array<int, 3>> jobs) {
    sort(jobs.begin(), jobs.end());
    vector<int> ends;
    vector<long long> dp(1, 0);
    for (const auto& [end, start, profit] : jobs) {
        int p = upper_bound(ends.begin(), ends.end(), start) - ends.begin();
        dp.push_back(max(dp.back(), dp[p] + profit));
        ends.push_back(end);
    }
    return dp.back();
}

// Shape F: take or skip on a circle.
long long takeOrSkipCircle(const vector<int>& value) {
    if (value.size() <= 1) return takeOrSkip(value);  // one item has no neighbor
    vector<int> dropLast(value.begin(), value.end() - 1);
    vector<int> dropFirst(value.begin() + 1, value.end());
    return max(takeOrSkip(dropLast), takeOrSkip(dropFirst));
}
```

## 5. Order, memory and printing the choice

- **Order.** Every cell you read must already be filled. If `dp[i]` reads smaller indexes, loop upward. If it reads larger ones, loop downward. Memoization (recursion that saves each answer) handles the order for you, but adds a recursion stack.
- **Memory.** If only the last `k` cells are read, keep `k` variables. If any earlier cell may be read, keep the array.
- **Printing the choice.** Store, for each `i`, which option won. Then follow those pointers from the final state. The [word wrap problem](#p12-word-wrap-classic-medium) does this. You cannot do it after shrinking the array to a few variables.

## 6. The friends pairing problem

There are `n` friends at a party. Each one either stays single or pairs with exactly one other friend. How many arrangements are there?

For `n = 3`, with friends A, B and C, there are 4: all single, `(AB) C`, `(AC) B` and `A (BC)`.

Look at the **last friend**. If they stay single, the other `n - 1` friends form any arrangement. If they pair up, there are `n - 1` possible partners, and the other `n - 2` friends form any arrangement.

```text
f(n) = f(n-1) + (n-1) * f(n-2),   f(0) = 1, f(1) = 1
```

It applies whenever the last item is either alone or grouped with **any one** earlier item. The factor `n - 1` is the difference from climbing stairs, where the partner can only be the neighbor. The code below takes O(n) time and O(1) space.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long friendPairings(int n) {  // 0 <= n <= 31, larger values overflow
    long long twoBack = 1, oneBack = 1;  // f(0) and f(1)
    for (int i = 2; i <= n; i++) {
        long long current = oneBack + (i - 1) * twoBack;
        twoBack = oneBack;
        oneBack = current;
    }
    return oneBack;
}

int main() {
    assert(friendPairings(0) == 1);
    assert(friendPairings(1) == 1);
    assert(friendPairings(3) == 4);
    assert(friendPairings(4) == 10);  // 4 + 3 * 2
    assert(friendPairings(5) == 26);  // 10 + 4 * 4
    cout << "All tests passed\n";
}
```

## 7. Solved problems

P1 to P3 are Easy, P4 to P14 are Medium, and P15 to P18 are Hard.

### P1. Climbing Stairs ([LeetCode 70](https://leetcode.com/problems/climbing-stairs/), Easy)

**Problem:** A staircase has `n` steps (1 to 45). Each move climbs 1 or 2 steps. Count the different ways to reach the top.

**Example:** `n = 5` gives `8`.

**Pattern:** 1D DP

**How to recognize it:** "How many distinct ways" is counting. The last move is 1 or 2, so each answer is built from the two answers just below it.

**Brute force:** Recurse on "last move was 1" and "last move was 2" without saving anything. The call tree roughly doubles at each level, so the time is exponential (at most O(2^n)), with O(n) stack space. It solves the same step again and again.

**Key idea:** `dp[i]` is the number of ways to reach step `i`. The last move starts at `i-1` or `i-2`, so `dp[i] = dp[i-1] + dp[i-2]`. `dp[0] = 1` (stand still) and `dp[1] = 1`.

**Dry run:** on `n = 5`.

| i | dp[i-2] | dp[i-1] | dp[i] |
|---|---|---|---|
| 2 | 1 | 1 | 2 |
| 3 | 1 | 2 | 3 |
| 4 | 2 | 3 | 5 |
| 5 | 3 | 5 | 8 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int climbStairs(int n) {
        int twoBack = 1, oneBack = 1;  // dp[0] and dp[1]
        for (int i = 2; i <= n; i++) {
            int current = twoBack + oneBack;
            twoBack = oneBack;
            oneBack = current;
        }
        return oneBack;
    }
};

int main() {
    Solution solution;
    assert(solution.climbStairs(5) == 8);
    assert(solution.climbStairs(1) == 1);           // the loop does not run
    assert(solution.climbStairs(2) == 2);           // 1+1 and 2
    assert(solution.climbStairs(45) == 1836311903);  // largest input still fits in int
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one addition for each step. O(1) space, because only two earlier values are kept.

**Follow-up:** "What if the allowed moves are given as a list?" Then `dp[i]` is the sum of `dp[i - move]` over all moves that are at most `i`. The time is O(n * number of moves), and the answers can overflow, so ask for a modulus.

### P2. N-th Tribonacci Number ([LeetCode 1137](https://leetcode.com/problems/n-th-tribonacci-number/), Easy)

**Problem:** The sequence starts with `0, 1, 1`. Every later term is the sum of the three terms before it. Return term number `n` (counting from 0, with `n` at most 37).

**Example:** `n = 4` gives `4`, because the terms are `0, 1, 1, 2, 4`.

**Pattern:** 1D DP

**How to recognize it:** The formula is given to you. Each term reads a fixed number of earlier terms, so this is the fixed look-back shape.

**Brute force:** Direct recursion makes three calls at every level. That is exponential time (at most O(3^n)) and O(n) stack space.

**Key idea:** Keep the last three terms and slide them forward. Stop exactly at `n`: term 38 does not fit in `int`, so computing "one extra term for convenience" overflows.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int tribonacci(int n) {
        if (n == 0) return 0;
        if (n <= 2) return 1;
        int a = 0, b = 1, c = 1;  // terms 0, 1 and 2
        for (int i = 3; i <= n; i++) {
            int next = a + b + c;  // never computes a term after n
            a = b;
            b = c;
            c = next;
        }
        return c;
    }
};

int main() {
    Solution solution;
    assert(solution.tribonacci(4) == 4);
    assert(solution.tribonacci(0) == 0);
    assert(solution.tribonacci(2) == 1);
    assert(solution.tribonacci(25) == 1389537);
    assert(solution.tribonacci(37) == 2082876103);  // close to the int limit
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one step for each term. O(1) space, three variables.

**Edge cases:** `n = 0`, 1 and 2 are base cases and must not enter the loop.

### P3. Min Cost Climbing Stairs ([LeetCode 746](https://leetcode.com/problems/min-cost-climbing-stairs/), Easy)

**Problem:** `cost[i]` is the price you pay when you leave step `i`, by 1 or 2 steps. You may start on step 0 or step 1 for free. Find the cheapest way to get past the last step. There are at least 2 steps.

**Example:** `cost = [5, 1, 1, 5]` gives `2`: start on step 1, pay 1 to move to step 2, then pay 1 to jump over step 3 to the top.

**Pattern:** 1D DP

**How to recognize it:** "Minimum cost" to reach a position, with moves of 1 or 2. It is climbing stairs with `min` instead of `+`.

**Brute force:** Try every sequence of moves. Exponential time.

**Key idea:** `dp[i]` is the cheapest price to **stand on** position `i`. Position `n` is the top. The last move came from `i-1` or `i-2`, and you paid to leave it:

```text
dp[i] = min(dp[i-1] + cost[i-1], dp[i-2] + cost[i-2]),   dp[0] = dp[1] = 0
```

On the example, `dp = [0, 0, 1, 1, 2]`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minCostClimbingStairs(vector<int>& cost) {
        int twoBack = 0, oneBack = 0;  // both starting steps are free to stand on
        for (int i = 2; i <= (int)cost.size(); i++) {
            int current = min(oneBack + cost[i - 1], twoBack + cost[i - 2]);
            twoBack = oneBack;
            oneBack = current;
        }
        return oneBack;
    }
};

int main() {
    Solution solution;
    vector<int> a = {5, 1, 1, 5};
    assert(solution.minCostClimbingStairs(a) == 2);
    vector<int> b = {10, 15};
    assert(solution.minCostClimbingStairs(b) == 10);  // two steps: leave step 0 and jump over
    vector<int> c = {1, 100, 1, 1, 1, 100, 1, 1, 100, 1};
    assert(solution.minCostClimbingStairs(c) == 6);  // pay six cheap steps, avoid every 100
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each position compares two options. O(1) space.

**Edge cases:** The top is index `n`, not `n - 1`. The answer is `dp[n]`, so the loop uses `<=`.

### P4. House Robber ([LeetCode 198](https://leetcode.com/problems/house-robber/), Medium)

**Problem:** Houses on a street hold the non-negative amounts in `nums`. You may not rob two neighboring houses. Return the largest total.

**Example:** `nums = [2, 7, 9, 3, 1]` gives `12`, from `2 + 9 + 1`.

**Pattern:** 1D DP

**How to recognize it:** "Maximum total" from items in a line, where taking one forbids its neighbors. This is the classic take or skip shape.

**Brute force:** Try all `2^n` subsets and keep the legal ones. O(n * 2^n) time. Greedy ideas fail too: on `[3, 4, 3]`, taking the largest house first gives 4, but the answer is 6.

**Key idea:** `dp[i]` is the best total from the first `i` houses. For house `i` (value `nums[i-1]`), either skip it and keep `dp[i-1]`, or rob it and add its value to `dp[i-2]`.

**Dry run:** on `nums = [2, 7, 9, 3, 1]`, with `dp[0] = 0`.

| i | House value | Skip: dp[i-1] | Rob: dp[i-2] + value | dp[i] |
|---|---|---|---|---|
| 1 | 2 | 0 | 0 + 2 = 2 | 2 |
| 2 | 7 | 2 | 0 + 7 = 7 | 7 |
| 3 | 9 | 7 | 2 + 9 = 11 | 11 |
| 4 | 3 | 11 | 7 + 3 = 10 | 11 |
| 5 | 1 | 11 | 11 + 1 = 12 | 12 |

For `i = 1` there is no `dp[i-2]`. The code treats it as 0.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int rob(vector<int>& nums) {
        int twoBack = 0, oneBack = 0;  // best totals of the two shorter prefixes
        for (int value : nums) {
            int current = max(oneBack, twoBack + value);  // skip it, or rob it
            twoBack = oneBack;
            oneBack = current;
        }
        return oneBack;
    }
};

int main() {
    Solution solution;
    vector<int> a = {2, 7, 9, 3, 1};
    assert(solution.rob(a) == 12);
    vector<int> b = {5};
    assert(solution.rob(b) == 5);
    vector<int> c = {2, 1, 1, 2};
    assert(solution.rob(c) == 4);  // skip two in a row: "every second house" gives only 3
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one comparison for each house. O(1) space, two variables.

**Edge cases:** one house; all zeros; and cases where the best choice skips two houses in a row, such as `[2, 1, 1, 2]`.

**Follow-up:** "Which houses did you rob?" Keep the whole `dp` array and walk back from `i = n`. If `dp[i] == dp[i-1]`, house `i` was not needed, so go to `i - 1`. Otherwise record it and go to `i - 2`.

### P5. House Robber II ([LeetCode 213](https://leetcode.com/problems/house-robber-ii/), Medium)

**Problem:** The same as House Robber, but the houses stand in a circle, so the first and last houses are neighbors.

**Example:** `nums = [2, 3, 2]` gives `3`. The two 2s are neighbors in the circle.

**Pattern:** 1D DP

**How to recognize it:** Take or skip, plus the words "arranged in a circle".

**Brute force:** Try all `2^n` subsets and check neighbors, including the pair (last, first). O(n * 2^n) time.

**Key idea:** Run the line solution twice: on houses `0 .. n-2` and on houses `1 .. n-1`. Both directions hold:

- **Nothing is lost.** A legal choice in the circle never takes both house 0 and house `n-1`. So it fits inside at least one of the two ranges.
- **Nothing illegal is added.** The only new neighbor pair in the circle is (house 0, house `n-1`), and neither range contains both. So every legal choice inside a range is legal in the circle.

This needs `n >= 2`. With one house both ranges are empty, so handle it separately.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    int robLine(const vector<int>& nums, int from, int to) {  // houses from .. to
        int twoBack = 0, oneBack = 0;
        for (int i = from; i <= to; i++) {
            int current = max(oneBack, twoBack + nums[i]);
            twoBack = oneBack;
            oneBack = current;
        }
        return oneBack;
    }

public:
    int rob(vector<int>& nums) {
        int n = nums.size();
        if (n == 1) return nums[0];
        return max(robLine(nums, 0, n - 2), robLine(nums, 1, n - 1));
    }
};

int main() {
    Solution solution;
    vector<int> a = {2, 3, 2};
    assert(solution.rob(a) == 3);
    vector<int> b = {7};
    assert(solution.rob(b) == 7);  // a single house
    vector<int> c = {1, 5};
    assert(solution.rob(c) == 5);
    vector<int> d = {200, 3, 140, 20, 10};
    assert(solution.rob(d) == 340);  // a straight street would allow 200 + 140 + 10
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time for two passes. O(1) space, because the ranges are given by indexes and nothing is copied.

**Edge cases:** one house, and two houses.

### P6. Delete and Earn ([LeetCode 740](https://leetcode.com/problems/delete-and-earn/), Medium)

**Problem:** You repeatedly pick a number `x` from `nums` and earn `x` points. Picking it removes it, and also removes every copy of `x - 1` and of `x + 1`. Return the most points. Values are from 1 to 10,000.

**Example:** `nums = [2, 2, 3, 3, 3, 4]` gives `9`: take the three 3s. Taking the 2s and the 4 gives only 8.

**Pattern:** 1D DP

**How to recognize it:** Choosing one thing forbids its "neighbors", but the neighbors are neighbor **values**, not neighbor positions. The order of the array does not matter at all.

**Brute force:** Try every subset of the distinct values. With `m` distinct values that is O(m * 2^m) time.

**Key idea:** Once you take one copy of `x`, the other copies are still there and cost nothing extra, so take them all. Build `points[v] = v * (number of copies of v)`. Now you choose values with no two next to each other: House Robber on `points`.

For the example, `points` for values 0 to 4 is `[0, 0, 4, 9, 4]`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int deleteAndEarn(vector<int>& nums) {
        int largest = *max_element(nums.begin(), nums.end());
        vector<int> points(largest + 1, 0);
        for (int x : nums) points[x] += x;  // all copies of x are taken together
        int twoBack = 0, oneBack = 0;
        for (int total : points) {  // missing values hold 0, so gaps work by themselves
            int current = max(oneBack, twoBack + total);
            twoBack = oneBack;
            oneBack = current;
        }
        return oneBack;
    }
};

int main() {
    Solution solution;
    vector<int> a = {2, 2, 3, 3, 3, 4};
    assert(solution.deleteAndEarn(a) == 9);
    vector<int> b = {1};
    assert(solution.deleteAndEarn(b) == 1);
    vector<int> c = {8, 10, 4, 9, 1, 3, 5, 9, 4, 10};
    // separate groups: {1} gives 1, {3,4,5} gives 8, {8,9,10} gives 8 + 20
    assert(solution.deleteAndEarn(c) == 37);
    cout << "All tests passed\n";
}
```

**Complexity:** With `n` numbers and largest value `M`: O(n + M) time to fill and scan `points`. O(M) space for `points`. The total of at most 20,000 values of 10,000 fits in `int`.

**Follow-up:** "What if values go up to 10^9?" Sort the distinct values instead of using an array. Walk through them. If the next value is exactly one more than the previous, apply take or skip. Otherwise there is a gap, so you can always take it. That is O(n log n). The total can now pass 2 billion, so use `long long`.

### P7. Decode Ways ([LeetCode 91](https://leetcode.com/problems/decode-ways/), Medium)

**Problem:** Letters are coded as `A = "1"`, `B = "2"`, up to `Z = "26"`. Given a string of 1 to 100 digits, count the ways to decode it. A code never starts with `0`, so `"06"` is not a code. The answer fits in a 32-bit integer.

**Example:** `s = "12106"` gives `2`: the splits `1 2 10 6` and `12 10 6`.

**Pattern:** 1D DP

**How to recognize it:** "How many ways" to read a string from left to right. The last piece is 1 or 2 characters long, so this is climbing stairs where each step has a validity test.

**Brute force:** Recursively try a 1-digit and a 2-digit first code. Exponential time, with O(n) stack space.

**Key idea:** `dp[i]` is the number of ways to decode the first `i` characters, and `dp[0] = 1`. The last code is either:

- the one digit `s[i-1]`, valid if it is not `0`: add `dp[i-1]`;
- the two digits `s[i-2] s[i-1]`, valid if they form a number from 10 to 26: add `dp[i-2]`.

**Dry run:** on `s = "12106"`.

| i | Last digit | Add dp[i-1]? | Last two | Add dp[i-2]? | dp[i] |
|---|---|---|---|---|---|
| 1 | 1 | yes, 1 | none | none | 1 |
| 2 | 2 | yes, 1 | 12 | yes, 1 | 2 |
| 3 | 1 | yes, 2 | 21 | yes, 1 | 3 |
| 4 | 0 | no | 10 | yes, 2 | 2 |
| 5 | 6 | yes, 2 | 06 | no | 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int numDecodings(string s) {
        // Unsigned: a long prefix of an undecodable string can have a huge count.
        // Unsigned numbers wrap without undefined behaviour, and that answer is 0 anyway.
        unsigned long long twoBack = 0, oneBack = 1;  // oneBack starts as dp[0]
        for (int i = 1; i <= (int)s.size(); i++) {
            unsigned long long current = 0;
            if (s[i - 1] != '0') current += oneBack;
            if (i >= 2) {
                int pairValue = (s[i - 2] - '0') * 10 + (s[i - 1] - '0');
                if (pairValue >= 10 && pairValue <= 26) current += twoBack;
            }
            twoBack = oneBack;
            oneBack = current;
        }
        return (int)oneBack;
    }
};

int main() {
    Solution solution;
    assert(solution.numDecodings("12106") == 2);
    assert(solution.numDecodings("226") == 3);  // 2 2 6, 22 6, 2 26
    assert(solution.numDecodings("0") == 0);
    assert(solution.numDecodings("06") == 0);   // leading zero
    assert(solution.numDecodings("30") == 0);   // 30 is not a code
    assert(solution.numDecodings("27") == 1);   // only 2 7
    assert(solution.numDecodings(string(98, '1') + "00") == 0);  // huge prefix, no decoding
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, two checks for each character. O(1) space.

**Edge cases:** a leading `0`; `"00"`; `"30"` and larger; and `"10"` or `"20"`, which have exactly one reading.

**Follow-up:** "A `*` can stand for any digit from 1 to 9." This is Decode Ways II ([LeetCode 639](https://leetcode.com/problems/decode-ways-ii/)). Multiply each term by the number of valid codes that its one or two characters can form, and take the result modulo 10^9 + 7. A single `*` forms 9 codes. The pair `**` forms only 15 (11 to 19 and 21 to 26), not 9 * 9.

### P8. Integer Break ([LeetCode 343](https://leetcode.com/problems/integer-break/), Medium)

**Problem:** Split an integer `n` (2 to 58) into at least two positive integers. Return the largest possible product of the parts.

**Example:** `n = 6` gives `9`, from `3 + 3`.

**Pattern:** 1D DP

**How to recognize it:** You split something into pieces and want the best product. After you choose the first part, the rest is the same question on a smaller number. There is no fixed look-back, so try every part size.

**Brute force:** Generate every way to write `n` as a sum. The number of ordered ways is 2^(n-1).

**Key idea:** `dp[i]` is the best product when `i` is split into **at least two** parts. Choose the first part `j`. The remaining `i - j` may stay whole, or be split further. So:

```text
dp[i] = max over j in 1..i-1 of  j * max(i - j, dp[i - j])
```

Forgetting the `i - j` choice is the common bug: `dp[3]` is only 2, but a remaining 3 should stay whole.

**Dry run:** for `n = 6`.

| i | Products for j = 1, 2, ..., i-1 | dp[i] |
|---|---|---|
| 2 | 1 | 1 |
| 3 | 2, 2 | 2 |
| 4 | 3, 4, 3 | 4 |
| 5 | 4, 6, 6, 4 | 6 |
| 6 | 6, 8, 9, 8, 5 | 9 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int integerBreak(int n) {
        vector<int> dp(n + 1, 0);
        for (int i = 2; i <= n; i++)
            for (int j = 1; j < i; j++)  // j is the first part
                dp[i] = max(dp[i], j * max(i - j, dp[i - j]));
        return dp[n];
    }
};

int main() {
    Solution solution;
    assert(solution.integerBreak(6) == 9);
    assert(solution.integerBreak(2) == 1);   // forced to cut: 1 * 1
    assert(solution.integerBreak(3) == 2);   // 3 itself is not allowed
    assert(solution.integerBreak(10) == 36);  // 3 * 3 * 4
    assert(solution.integerBreak(58) == 1549681956);  // 3^18 * 4
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time, because each `i` tries every `j`. O(n) space.

**Follow-up:** "Can you do better with math?" For `n >= 4`, use as many 3s as possible. A part of 5 or more can be cut into 3 and the rest with a larger product, and `2 * 2 * 2 = 8` loses to `3 * 3 = 9`. If the remainder after the 3s is 1, use `2 * 2` in place of `3 * 1`. The cases `n = 2` and `n = 3` are separate.

### P9. Perfect Squares ([LeetCode 279](https://leetcode.com/problems/perfect-squares/), Medium)

**Problem:** Return the fewest perfect squares (1, 4, 9, 16 and so on) that add up to `n`, where `n` is 1 to 10,000. You may reuse a square.

**Example:** `n = 12` gives `3`, from `4 + 4 + 4`.

**Pattern:** 1D DP

**How to recognize it:** "Least number of pieces that sum to n", with unlimited copies of each piece. It is coin change where the coins are the squares ([unbounded knapsack](05-unbounded-knapsack.md)).

**Brute force:** Recursively try every square as the next term. Exponential time. Greedy is wrong: for 12 it takes 9 first and ends with `9 + 1 + 1 + 1`, which is 4 terms.

**Key idea:** `dp[i]` is the fewest squares for the sum `i`. The last square `k * k` leaves the sum `i - k * k`, so `dp[i] = 1 + min(dp[i - k*k])` over all `k * k <= i`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int numSquares(int n) {
        vector<int> dp(n + 1, INT_MAX);
        dp[0] = 0;
        for (int i = 1; i <= n; i++)
            for (int k = 1; k * k <= i; k++)
                dp[i] = min(dp[i], dp[i - k * k] + 1);  // 1 is a square, so dp never stays INT_MAX
        return dp[n];
    }
};

int main() {
    Solution solution;
    assert(solution.numSquares(12) == 3);
    assert(solution.numSquares(1) == 1);
    assert(solution.numSquares(13) == 2);     // 9 + 4
    assert(solution.numSquares(7) == 4);      // 4 + 1 + 1 + 1
    assert(solution.numSquares(10000) == 1);  // 100 squared
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * sqrt(n)) time, because each `i` tries about `sqrt(i)` squares. O(n) space.

**Follow-up:** "Is there a faster way?" Number theory says that four squares always suffice, and that four are needed exactly when `n` has the form `4^a * (8b + 7)`. For any other `n`, test for 1 square, then for 2 squares, and else the answer is 3. That takes O(sqrt(n)) time. In an interview, the DP is a good first answer. You can also see the question as a [BFS shortest path](../08-graphs/04-bfs-shortest-path-patterns.md) from `n` down to 0.

### P10. Word Break ([LeetCode 139](https://leetcode.com/problems/word-break/), Medium)

**Problem:** Can the string `s` be cut into a sequence of words from `wordDict`? A word may be used many times. `s` has at most 300 characters and each word at most 20.

**Example:** `s = "cars"`, `wordDict = ["car", "ca", "rs"]` gives `true`, from `"ca" + "rs"`.

**Pattern:** 1D DP

**How to recognize it:** "Can the string be segmented" means contiguous pieces covering the whole string. The question is yes or no, and the last piece can start anywhere.

**Brute force:** Try every first word and recurse on the rest. With up to 2^(n-1) ways to place the cuts, this is exponential. Taking the longest word first is wrong: on the example it takes `"car"` and gets stuck at `"s"`.

**Key idea:** `dp[i]` is true if the first `i` characters can be cut into words. It is true when some `j < i` has `dp[j]` true and the piece from `j` to `i-1` is a word. A piece longer than the longest word cannot match, so stop there.

**Dry run:** on `s = "cars"`.

| i | Prefix | Pieces tried (j downward) | dp[i] |
|---|---|---|---|
| 1 | `c` | `c` is not a word | false |
| 2 | `ca` | `a` no; `ca` is a word and dp[0] is true | true |
| 3 | `car` | `r` no; `ar` no; `car` is a word and dp[0] is true | true |
| 4 | `cars` | `s` no; `rs` is a word and dp[2] is true | true |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool wordBreak(string s, vector<string>& wordDict) {
        unordered_set<string> words(wordDict.begin(), wordDict.end());
        int longest = 0;
        for (const string& w : wordDict) longest = max(longest, (int)w.size());
        int n = s.size();
        vector<bool> dp(n + 1, false);
        dp[0] = true;  // the empty prefix needs no words
        for (int i = 1; i <= n; i++) {
            for (int j = i - 1; j >= max(0, i - longest); j--) {
                if (dp[j] && words.count(s.substr(j, i - j))) {
                    dp[i] = true;
                    break;  // one way is enough
                }
            }
        }
        return dp[n];
    }
};

int main() {
    Solution solution;
    vector<string> a = {"car", "ca", "rs"};
    assert(solution.wordBreak("cars", a) == true);
    vector<string> b = {"leet", "code"};
    assert(solution.wordBreak("leetcode", b) == true);
    assert(solution.wordBreak("leetcod", b) == false);
    vector<string> c = {"cats", "dog", "sand", "and", "cat"};
    assert(solution.wordBreak("catsandog", c) == false);  // "og" is left over
    vector<string> d = {"a"};
    assert(solution.wordBreak("aaaa", d) == true);  // a word is reused
    cout << "All tests passed\n";
}
```

**Complexity:** Let `L` be the longest word length and `D` the total length of the dictionary. Building the set is O(D) on average. Each of the `n` positions tries at most `L` pieces, and building and hashing a piece costs O(L), so the main loop is O(n * L^2) on average. Space is O(n + D).

**Follow-up:** "How can you avoid making substrings?" Put the words in a [trie](../07-trees/13-trie.md). From each position `j` where `dp[j]` is true, walk the trie forward along `s` and mark every end of a word. That is O(n * L) after building the trie.

### P11. Partition Array for Maximum Sum ([LeetCode 1043](https://leetcode.com/problems/partition-array-for-maximum-sum/), Medium)

**Problem:** Cut `arr` into contiguous pieces of length at most `k`. Every element in a piece becomes the largest value of that piece. Return the largest possible total. The values are non-negative.

**Example:** `arr = [1, 15, 7, 9, 2, 5, 10]`, `k = 3` gives `84`: the pieces `[1,15,7]`, `[9]`, `[2,5,10]` give `45 + 9 + 30`.

**Pattern:** 1D DP

**How to recognize it:** "Partition into contiguous subarrays", with a score for each piece, and a limit on the piece length. This is the partition shape with at most `k` choices for the last piece.

**Brute force:** Try every set of cut positions. There are up to 2^(n-1) of them.

**Key idea:** `dp[i]` is the best total for the first `i` elements. If the last piece has length `len`, it adds `len * (largest of those len elements)` to `dp[i - len]`. Grow `len` from 1 to `k` and keep the running maximum.

On the example, `dp = [0, 1, 30, 45, 54, 63, 72, 84]`. For the last cell the three choices are `72 + 10 = 82`, `63 + 2*10 = 83` and `54 + 3*10 = 84`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxSumAfterPartitioning(vector<int>& arr, int k) {
        int n = arr.size();
        vector<long long> dp(n + 1, 0);
        for (int i = 1; i <= n; i++) {
            long long largest = 0;
            for (int len = 1; len <= min(k, i); len++) {
                largest = max(largest, (long long)arr[i - len]);  // the piece grew leftward
                dp[i] = max(dp[i], dp[i - len] + largest * len);
            }
        }
        return (int)dp[n];  // the problem promises that the answer fits
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 15, 7, 9, 2, 5, 10};
    assert(solution.maxSumAfterPartitioning(a, 3) == 84);
    assert(solution.maxSumAfterPartitioning(a, 1) == 49);  // nothing can change
    assert(solution.maxSumAfterPartitioning(a, 7) == 105);  // one piece: 7 * 15
    vector<int> b = {4};
    assert(solution.maxSumAfterPartitioning(b, 1) == 4);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * k) time, because each position tries at most `k` lengths. O(n) space. Only the last `k` cells are read, so a circular buffer can reduce it to O(k).

### P12. Word Wrap (Classic, Medium)

**Problem:** Put words, in their given order, into lines of at most `width` characters, with one space between words. Each line except the last costs the square of its unused characters. Return the smallest total cost and the lines. Assume every word has 1 to `width` characters, and that `width` and the number of words are at most 10,000.

**Example:** `words = [aaa, bb, cc, ddddd]`, `width = 6` gives cost `10`: the lines `aaa` (cost 9), `bb cc` (cost 1) and `ddddd` (last, free).

**Pattern:** 1D DP

**How to recognize it:** An ordered list is cut into contiguous groups (lines). Each group has its own price, and you want the smallest sum. That is the partition shape.

**Brute force:** Between every two words, choose "new line" or not. That is 2^(n-1) layouts. Greedy (fill each line as full as possible) gives `aaa bb`, `cc`, `ddddd`, with cost `0 + 16 + 0 = 16`.

**Key idea:** `best[i]` is the cheapest layout of the words from `i` to the end, with a new line starting at word `i`. Try every possible end `j` of that first line: `best[i] = min(lineCost(i, j) + best[j+1])`. Filling from the back makes the free last line easy: it is the line where `j = n-1`. Also store which `j` won, so you can print the lines.

**Dry run:** word lengths `[3, 2, 2, 5]`, `width = 6`, `best[4] = 0`.

| i | Possible first lines: line cost + best after it | best[i] | Next line starts at |
|---|---|---|---|
| 3 | `[5]`: 0 + 0 | 0 | 4 |
| 2 | `[2]`: 16 + 0 | 16 | 3 |
| 1 | `[2]`: 16 + 16 = 32, `[2 2]`: 1 + 0 = 1 | 1 | 3 |
| 0 | `[3]`: 9 + 1 = 10, `[3 2]`: 0 + 16 = 16 | 10 | 1 |

Following the last column from 0 gives line breaks before words 1 and 3.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

pair<long long, vector<string>> wordWrap(const vector<string>& words, int width) {
    int n = words.size();
    vector<long long> best(n + 1, LLONG_MAX);
    vector<int> nextStart(n + 1, n);
    best[n] = 0;
    for (int i = n - 1; i >= 0; i--) {
        int length = -1;  // cancels the space counted before the first word
        for (int j = i; j < n; j++) {
            length += 1 + (int)words[j].size();
            if (length > width) break;  // longer lines will not fit either
            long long unused = width - length;
            long long lineCost = (j == n - 1) ? 0 : unused * unused;
            if (lineCost + best[j + 1] < best[i]) {
                best[i] = lineCost + best[j + 1];
                nextStart[i] = j + 1;
            }
        }
    }
    vector<string> lines;
    for (int i = 0; i < n; i = nextStart[i]) {
        string line = words[i];
        for (int j = i + 1; j < nextStart[i]; j++) line += " " + words[j];
        lines.push_back(line);
    }
    return {best[0], lines};
}

int main() {
    auto [cost, lines] = wordWrap({"aaa", "bb", "cc", "ddddd"}, 6);
    assert(cost == 10);
    assert((lines == vector<string>{"aaa", "bb cc", "ddddd"}));
    assert(wordWrap({}, 5).first == 0);       // no words
    assert(wordWrap({"hello"}, 5).first == 0);  // one word, and it is the last line
    auto oneLine = wordWrap({"a", "b"}, 3);
    assert(oneLine.first == 0 && oneLine.second.size() == 1);  // exact fit
    cout << "All tests passed\n";
}
```

**Complexity:** A line holds at most about `width / 2` words, so the loops visit O(n * min(n, width)) pairs `(i, j)`, each in O(1) time. Building the output is linear in its length. O(n) extra space besides the output.

**Follow-up:** "What if the last line also costs?" Remove the special case. Note that Text Justification ([LeetCode 68](https://leetcode.com/problems/text-justification/)) looks similar, but it asks for the greedy layout, so it needs no DP.

### P13. Solving Questions With Brainpower ([LeetCode 2140](https://leetcode.com/problems/solving-questions-with-brainpower/), Medium)

**Problem:** Question `i` is `[points, brainpower]`. Go through the questions in order. If you solve one, you earn its points but must skip the next `brainpower` questions. Otherwise you move to the next one. Return the most points. There are up to 100,000 questions, and both numbers are 1 to 100,000.

**Example:** `[[3,2],[4,3],[4,4],[2,5]]` gives `5`: solve question 0 (3 points), skip two, solve question 3 (2 points).

**Pattern:** 1D DP

**How to recognize it:** Take or skip, but taking blocks a number of **later** items that differs from item to item.

**Brute force:** Recurse on solve or skip for every question. O(2^n) time and O(n) stack space.

**Key idea:** Let `best[i]` be the most points from questions `i` to the end. This depends only on later questions, so fill from the back:

```text
best[i] = max( best[i+1],                               skip
               points[i] + best[i + brainpower[i] + 1] )   solve (past the end counts as 0)
```

A forward array is harder: whether you may solve question `i` depends on which earlier question you solved.

**Dry run:** on the example, with `best[4] = 0`.

| i | Question | Skip | Solve | best[i] |
|---|---|---|---|---|
| 3 | [2, 5] | 0 | 2 + 0 = 2 | 2 |
| 2 | [4, 4] | 2 | 4 + 0 = 4 | 4 |
| 1 | [4, 3] | 4 | 4 + 0 = 4 | 4 |
| 0 | [3, 2] | 4 | 3 + best[3] = 5 | 5 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    long long mostPoints(vector<vector<int>>& questions) {
        int n = questions.size();
        vector<long long> best(n + 1, 0);  // best[n] = 0: nothing is left
        for (int i = n - 1; i >= 0; i--) {
            int nextFree = min(n, i + questions[i][1] + 1);  // clamp jumps past the end
            best[i] = max(best[i + 1], questions[i][0] + best[nextFree]);
        }
        return best[0];
    }
};

int main() {
    Solution solution;
    vector<vector<int>> a = {{3, 2}, {4, 3}, {4, 4}, {2, 5}};
    assert(solution.mostPoints(a) == 5);
    vector<vector<int>> b = {{7, 100}};
    assert(solution.mostPoints(b) == 7);
    vector<vector<int>> c(100000, vector<int>{100000, 1});
    assert(solution.mostPoints(c) == 5000000000LL);  // every second question: needs long long
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each question compares two options. O(n) space for the array.

### P14. Domino and Tromino Tiling ([LeetCode 790](https://leetcode.com/problems/domino-and-tromino-tiling/), Medium)

**Problem:** Count the ways to cover a `2 x n` board (`n` up to 1000) with dominoes (2 cells) and L-shaped trominoes (3 cells), in any rotation. Return the count modulo 10^9 + 7.

**Example:** `n = 3` gives `5`.

**Pattern:** 1D DP

**How to recognize it:** "Count the tilings of a board with a fixed small height." You build column by column, and a tromino can leave a column half filled, so one array is not enough.

**Brute force:** Place tiles by backtracking and count the finished boards. The count grows exponentially with `n`.

**Key idea:** Use two states.

- `full[i]`: columns 1 to `i` are completely covered.
- `gap[i]`: columns 1 to `i` are covered, plus only the **top** cell of column `i+1`. By mirror symmetry, "only the bottom cell" has the same count.

How can a full board of width `i` end? (`A` and `B` are the last tiles.)

```text
vertical domino      two flat dominoes      tromino on a half-filled column
  # # A                # A A                  # x A        x = already filled
  # # A                # B B                  # A A
  full[i-1]            full[i-2]              2 * gap[i-2]  (x on top or bottom)
```

How can `gap[i]` end? The tile on the extra top cell is either a tromino that also fills all of column `i` (before it: `full[i-1]`), or a flat domino reaching back into column `i` (before it: columns up to `i-1` plus the bottom cell of column `i`, which is `gap[i-1]`).

No other shape can finish. For example, a tromino using one cell of column `i` and both cells of column `i-1` would leave a hole in column `i` that no tile fits.

**Dry run:**

| i | full[i] = full[i-1] + full[i-2] + 2 gap[i-2] | gap[i] = full[i-1] + gap[i-1] |
|---|---|---|
| 0 | 1 (base) | 0 (base) |
| 1 | 1 (base) | 1 (base) |
| 2 | 1 + 1 + 0 = 2 | 1 + 1 = 2 |
| 3 | 2 + 1 + 2 = 5 | 2 + 2 = 4 |
| 4 | 5 + 2 + 4 = 11 | 5 + 4 = 9 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int numTilings(int n) {
        const long long MOD = 1000000007;
        vector<long long> full(n + 1, 0), gap(n + 1, 0);
        full[0] = full[1] = 1;
        gap[1] = 1;  // one tromino covers column 1 and the top of column 2
        for (int i = 2; i <= n; i++) {
            full[i] = (full[i - 1] + full[i - 2] + 2 * gap[i - 2]) % MOD;
            gap[i] = (full[i - 1] + gap[i - 1]) % MOD;
        }
        return (int)full[n];
    }
};

int main() {
    Solution solution;
    assert(solution.numTilings(3) == 5);
    assert(solution.numTilings(1) == 1);
    assert(solution.numTilings(4) == 11);
    // Cross-check every size against the one-array formula f(n) = 2 f(n-1) + f(n-3).
    vector<long long> f = {1, 1, 2};
    for (int n = 3; n <= 1000; n++) {
        f.push_back((2 * f[n - 1] + f[n - 3]) % 1000000007);
        assert(solution.numTilings(n) == f[n]);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time and O(n) space. Only the last two columns are read, so O(1) space is possible.

**Follow-up:** "Can it be one recurrence?" Yes: `f(n) = 2 * f(n-1) + f(n-3)` for `n >= 3`, which you get by removing `gap` from the two formulas. For `n` around 10^18, use [matrix exponentiation](../11-math-geometry-games/05-matrix-exponentiation.md).

### P15. Maximum Profit in Job Scheduling ([LeetCode 1235](https://leetcode.com/problems/maximum-profit-in-job-scheduling/), Hard)

**Problem:** Job `i` runs from `startTime[i]` to `endTime[i]` and pays `profit[i]`. Choose jobs that do not overlap, with the largest total profit. A job may start exactly when another ends. There are up to 50,000 jobs.

**Example:** `startTime = [1,2,3,3]`, `endTime = [3,4,5,6]`, `profit = [50,10,40,70]` gives `120`: the jobs `1-3` and `3-6`.

**Pattern:** 1D DP

**How to recognize it:** Intervals, each with a **weight**, no overlaps, maximize the total. Greedy by earliest end maximizes the number of jobs, not the profit, so you need DP. Times go up to 10^9, so the index cannot be a time.

**Brute force:** Try all `2^n` subsets and check every pair in each for overlaps. O(n^2 * 2^n) time, which is impossible for large `n`.

**Key idea:** Sort the jobs by end time. `dp[i]` is the best profit using the first `i` jobs in this order. Job `i` is either skipped, giving `dp[i-1]`, or it is the last job in the chosen set. In that case every other chosen job must end at or before its start. (It cannot come after job `i`, because it ends no later than job `i`.) Those jobs are a prefix of the sorted list, of length `p`. So `dp[i] = max(dp[i-1], profit + dp[p])`.

`upper_bound` returns the first end that is **greater** than the start, so a job ending exactly at the start is counted as compatible.

**Dry run:** the jobs `(start, end, profit)` sorted by end are `(1,3,50)`, `(2,4,10)`, `(3,5,40)`, `(3,6,70)`.

| i | Job | Earlier ends | p (ends <= start) | Skip | Take: profit + dp[p] | dp[i] |
|---|---|---|---|---|---|---|
| 1 | (1,3,50) | none | 0 | 0 | 50 + 0 | 50 |
| 2 | (2,4,10) | 3 | 0 | 50 | 10 + 0 | 50 |
| 3 | (3,5,40) | 3, 4 | 1 | 50 | 40 + 50 = 90 | 90 |
| 4 | (3,6,70) | 3, 4, 5 | 1 | 90 | 70 + 50 = 120 | 120 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int jobScheduling(vector<int>& startTime, vector<int>& endTime, vector<int>& profit) {
        int n = startTime.size();
        vector<array<int, 3>> jobs(n);  // {end, start, profit}, so sorting orders by end
        for (int i = 0; i < n; i++) jobs[i] = {endTime[i], startTime[i], profit[i]};
        sort(jobs.begin(), jobs.end());
        vector<int> ends(n), dp(n + 1, 0);
        for (int i = 1; i <= n; i++) {
            auto [end, start, gain] = jobs[i - 1];
            // search only the i - 1 earlier ends, which are already filled and sorted
            int p = upper_bound(ends.begin(), ends.begin() + i - 1, start) - ends.begin();
            dp[i] = max(dp[i - 1], dp[p] + gain);
            ends[i - 1] = end;
        }
        return dp[n];
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> s, vector<int> e, vector<int> p) {
        return solution.jobScheduling(s, e, p);
    };
    assert(run({1, 2, 3, 3}, {3, 4, 5, 6}, {50, 10, 40, 70}) == 120);
    assert(run({4}, {9}, {7}) == 7);
    assert(run({1, 2, 3, 4, 6}, {3, 5, 10, 6, 9}, {20, 20, 100, 70, 60}) == 150);
    assert(run({1, 2}, {3, 4}, {5, 6}) == 6);          // overlap: only one fits
    assert(run({5, 1, 3}, {7, 3, 5}, {4, 4, 4}) == 12);  // unsorted input, touching ends
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time, for sorting and one binary search per job. O(n) space.

**Edge cases:** touching jobs (`end == next start`) are allowed; several jobs with the same end; input in any order.

**Follow-up:** "At most `k` jobs." Add the number of jobs to the state: `dp[count][i] = max(dp[count][i-1], profit + dp[count-1][p])`, in O(n log n + n * k) time. See [LeetCode 1751](https://leetcode.com/problems/maximum-number-of-events-that-can-be-attended-ii/), where the end day is inclusive, so use `lower_bound`.

### P16. Minimum Cost to Split an Array ([LeetCode 2547](https://leetcode.com/problems/minimum-cost-to-split-an-array/), Hard)

**Problem:** Cut `nums` into contiguous pieces. For each piece, delete the values that appear only once in it. The piece costs `k` plus the number of elements left. Return the smallest total cost. There are up to 1000 elements, with `0 <= nums[i] < n`, and `1 <= k <= 10^9`.

**Example:** `nums = [1,2,1,2]`, `k = 2` gives `4`: the pieces `[1,2]` and `[1,2]` have no repeats, so each costs 2.

**Pattern:** 1D DP

**How to recognize it:** "Split into subarrays" and "minimum total cost", where the cost depends on the whole content of a piece. `n <= 1000` allows O(n^2).

**Brute force:** Try all 2^(n-1) ways to cut and count the repeats in each piece. Exponential time.

**Key idea:** The partition shape: `dp[i] = min over j < i of dp[j] + k + trimmed(j .. i-1)`. Computing `trimmed` from scratch for each pair would be O(n^3). Walk `j` downward instead, and update it when one value `x` joins the piece:

- first copy of `x`: it would be deleted, so nothing changes;
- second copy: both copies now count, so add 2;
- third or later copy: add 1.

**Dry run:** on `[1,2,1,2]`, `k = 2`, with `dp[0] = 0`.

| i | dp[j] + 2 + trimmed, for j = i-1 down to 0 | dp[i] |
|---|---|---|
| 1 | 0+2+0 | 2 |
| 2 | 2+2+0, 0+2+0 | 2 |
| 3 | 2+2+0, 2+2+0, 0+2+2 | 4 |
| 4 | 4+2+0, 2+2+0, 2+2+2, 0+2+4 | 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minCost(vector<int>& nums, int k) {
        int n = nums.size();
        vector<long long> dp(n + 1, LLONG_MAX);
        dp[0] = 0;
        for (int i = 1; i <= n; i++) {
            vector<int> count(n, 0);  // copies of each value in the last piece
            int trimmed = 0;
            for (int j = i - 1; j >= 0; j--) {  // the last piece is j .. i-1
                int copies = ++count[nums[j]];
                if (copies == 2) trimmed += 2;
                else if (copies > 2) trimmed += 1;
                dp[i] = min(dp[i], dp[j] + k + trimmed);
            }
        }
        return (int)dp[n];  // at most k + n, the cost of not cutting at all
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 2, 1, 2};
    assert(solution.minCost(a, 2) == 4);
    vector<int> b = {0};
    assert(solution.minCost(b, 1000000000) == 1000000000);
    vector<int> c = {1, 2, 1, 2, 1, 3, 3};
    assert(solution.minCost(c, 2) == 8);
    vector<int> d = {1, 2, 1, 2, 1};
    assert(solution.minCost(d, 5) == 10);  // cuts are expensive: keep one piece
    vector<int> e = {0, 0, 0};
    assert(solution.minCost(e, 1) == 3);  // three single pieces beat one piece of cost 4
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time, because there are O(n^2) pairs and each update is O(1). Clearing `count` adds O(n) for each `i`, which is also O(n^2) in total. O(n) space.

**Follow-up:** "What if `n` is 100,000?" Keep `dp[j] + trimmed(j .. i-1)` for every `j` in a [segment tree with lazy propagation](../12-advanced-data-structures/02-segment-tree-lazy-propagation.md). Adding `nums[i]` adds 2 to one range of starts (those holding exactly one earlier copy) and 1 to another range (those holding two or more). Then take the minimum. That is O(n log n).

### P17. Word Break II ([LeetCode 140](https://leetcode.com/problems/word-break-ii/), Hard)

**Problem:** Return **every** sentence you get by cutting `s` into dictionary words, with spaces between the words. `s` has at most 20 characters.

**Example:** `s = "catsanddog"`, `wordDict = ["cat","cats","and","sand","dog"]` gives `"cat sand dog"` and `"cats and dog"`.

**Pattern:** 1D DP

**How to recognize it:** "Return all possible sentences" asks for the solutions themselves, so you must build them with backtracking. The tiny limit on `s` confirms it. The DP from Word Break removes the dead ends.

**Brute force:** Backtrack over all cuts. On a string such as `"aaaaaaaaab"` with words made of `a`, it explores a huge number of paths and returns nothing.

**Key idea:** First compute `can[i]`: can the suffix starting at `i` be cut into words? Then backtrack, and step to position `to` only when the piece is a word **and** `can[to]` is true. Now every branch ends in at least one sentence.

For the example, `can` is true at positions 10, 7 (`dog`), 4 (`and`), 3 (`sand`) and 0.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    void build(const string& s, const unordered_set<string>& words, const vector<bool>& can,
               int from, string& sentence, vector<string>& result) {
        int n = s.size();
        if (from == n) {
            result.push_back(sentence);
            return;
        }
        for (int to = from + 1; to <= n; to++) {
            if (!can[to]) continue;  // the rest could never be finished
            string piece = s.substr(from, to - from);
            if (!words.count(piece)) continue;
            size_t oldSize = sentence.size();
            if (!sentence.empty()) sentence += ' ';
            sentence += piece;
            build(s, words, can, to, sentence, result);
            sentence.resize(oldSize);  // undo the choice
        }
    }

public:
    vector<string> wordBreak(string s, vector<string>& wordDict) {
        unordered_set<string> words(wordDict.begin(), wordDict.end());
        int n = s.size();
        vector<bool> can(n + 1, false);
        can[n] = true;
        for (int i = n - 1; i >= 0; i--)
            for (int to = i + 1; to <= n && !can[i]; to++)
                if (can[to] && words.count(s.substr(i, to - i))) can[i] = true;
        vector<string> result;
        string sentence;
        if (can[0]) build(s, words, can, 0, sentence, result);
        return result;
    }
};

int main() {
    Solution solution;
    auto run = [&](const string& s, vector<string> dict) {
        vector<string> result = solution.wordBreak(s, dict);
        sort(result.begin(), result.end());  // any order is accepted
        return result;
    };
    assert((run("catsanddog", {"cat", "cats", "and", "sand", "dog"}) ==
            vector<string>{"cat sand dog", "cats and dog"}));
    assert(run("catsandog", {"cats", "dog", "sand", "and", "cat"}).empty());
    assert((run("a", {"a"}) == vector<string>{"a"}));
    assert((run("aaa", {"a", "aa"}) == vector<string>{"a a a", "a aa", "aa a"}));
    assert(run("aaaaaaaaab", {"a", "aa", "aaa"}).empty());  // pruned at once
    cout << "All tests passed\n";
}
```

**Complexity:** The table checks O(n^2) pieces of up to `n` characters: O(n^3) in the worst case, with hashing on average. Let `A` be the number of sentences. Every recursive call leads to a sentence, so there are at most `A * n + 1` calls, each doing O(n^2) work, for O(A * n^3). `A` can be 2^(n-1). Space is O(n) for the table and the recursion stack, plus the dictionary and the output.

**Follow-up:** "Can you memoize the list of sentences for each suffix?" Yes. It is also correct, but it stores many long strings that backtracking builds only once.

### P18. Minimum Difficulty of a Job Schedule ([LeetCode 1335](https://leetcode.com/problems/minimum-difficulty-of-a-job-schedule/), Hard)

**Problem:** Do all jobs in the given order over exactly `d` days, with at least one job each day. A day's difficulty is its hardest job. Return the smallest sum of day difficulties, or `-1` if it is impossible. There are at most 300 jobs and 10 days.

**Example:** `jobDifficulty = [6,5,4,3,2,1]`, `d = 2` gives `7`: day one does the first five jobs (6), day two does the last (1).

**Pattern:** 1D DP

**How to recognize it:** The order is fixed, so each day is a contiguous piece. "Exactly `d` days" means the number of pieces matters, so it joins the state.

**Brute force:** Choose the `d - 1` cut points among `n - 1` gaps, which is C(n-1, d-1) schedules, and score each in O(n). Far too slow for `n = 300` and `d = 10`.

**Key idea:** `dp[t][i]` is the smallest difficulty for the first `i` jobs in exactly `t` days. The last day does jobs `j` to `i-1`:

```text
dp[t][i] = min over j >= t-1 of  dp[t-1][j] + max(job[j .. i-1])
```

`j >= t-1` leaves at least one job for each earlier day. Only the previous row is needed, so keep two 1D arrays.

**Dry run:** on the example. `-` means impossible.

| i | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| 1 day | 6 | 6 | 6 | 6 | 6 | 6 |
| 2 days | - | 11 | 10 | 9 | 8 | 7 |

For the last cell, `j = 5` gives `6 + 1 = 7`, `j = 4` gives `6 + 2 = 8`, and so on up to `j = 1` with `6 + 5 = 11`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minDifficulty(vector<int>& jobDifficulty, int d) {
        int n = jobDifficulty.size();
        if (n < d) return -1;
        const int INF = 1000000000;  // far above any real total, and safe to add to
        vector<int> previous(n + 1, INF);
        previous[0] = 0;  // zero jobs in zero days
        for (int day = 1; day <= d; day++) {
            vector<int> current(n + 1, INF);
            for (int i = day; i <= n; i++) {
                int hardest = 0;
                for (int j = i - 1; j >= day - 1; j--) {  // today does jobs j .. i-1
                    hardest = max(hardest, jobDifficulty[j]);
                    current[i] = min(current[i], previous[j] + hardest);
                }
            }
            previous = current;
        }
        return previous[n];
    }
};

int main() {
    Solution solution;
    vector<int> a = {6, 5, 4, 3, 2, 1};
    assert(solution.minDifficulty(a, 2) == 7);
    vector<int> b = {9, 9, 9};
    assert(solution.minDifficulty(b, 4) == -1);  // more days than jobs
    assert(solution.minDifficulty(b, 3) == 27);  // one job each day
    vector<int> c = {7, 1, 7, 1, 7, 1};
    assert(solution.minDifficulty(c, 3) == 15);  // 7, then 1, then the rest (7)
    vector<int> e = {0};
    assert(solution.minDifficulty(e, 1) == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** O(d * n^2) time: `d` rows, and O(n^2) pairs `(j, i)` in each. O(n) space for two rows.

**Follow-up:** "Can you remove one factor of `n`?" Yes, in O(d * n) with a [monotonic stack](../05-core-patterns/12-monotonic-stack.md) that groups the starts `j` sharing the same maximum. Mention it, and write the O(d * n^2) version first.

## Common pitfalls

1. **No clear meaning for `dp[i]`.** Mixing "first `i` items" with "ending at item `i`" gives answers that are off by one. Write the sentence as a comment. With "first `i` items", item number `i` is `items[i - 1]`.
2. **Wrong base case.** In a counting problem, `dp[0] = 0` makes later counts too small. In Climbing Stairs, `dp[2]` becomes 1 instead of 2. There is one way to do nothing, so `dp[0] = 1`.
3. **Impossible states.** In a minimum problem, `0` must not mean "impossible", because `min` will pick it. Use a large value. Also, `INT_MAX + 1` overflows, so either skip impossible cells or use a smaller infinity such as `10^9`.
4. **Overflow.** Counts of ways and sums of many profits can pass 2 billion. Use `long long`, or take the modulus after every addition. Do not compute cells past `n`.
5. **Running a circle as a line.** The plain loop may take both the first and the last item. Run the two ranges, and handle `n = 1` separately.
6. **Wrong binary search in scheduling.** If a job may start when another ends, count the ends `<= start` with `upper_bound`. If the two may not touch, count the ends `< start` with `lower_bound`.
7. **Recomputing the piece cost.** Looping over the piece again for every pair `(j, i)` turns O(n^2) into O(n^3). Walk `j` downward and update the maximum, the count or the length.
8. **Greedy where choices interact.** "Take the biggest first" fails for House Robber, Perfect Squares and weighted jobs. Use greedy only when you can argue why it is safe.

## Practice list

Ordered from easier to harder.

- [ ] [Minimum Cost For Tickets](https://leetcode.com/problems/minimum-cost-for-tickets/) (LeetCode 983, Medium): `dp[day]`, and the last pass covers 1, 7 or 30 days.
- [ ] [Count Ways To Build Good Strings](https://leetcode.com/problems/count-ways-to-build-good-strings/) (LeetCode 2466, Medium): climbing stairs with two custom step sizes.
- [ ] [Count Number of Ways to Place Houses](https://leetcode.com/problems/count-number-of-ways-to-place-houses/) (LeetCode 2320, Medium): count one side with no two adjacent, then square it.
- [ ] [Unique Binary Search Trees](https://leetcode.com/problems/unique-binary-search-trees/) (LeetCode 96, Medium): try every root and multiply the two sides.
- [ ] [Check if There is a Valid Partition For The Array](https://leetcode.com/problems/check-if-there-is-a-valid-partition-for-the-array/) (LeetCode 2369, Medium): the last piece has length 2 or 3.
- [ ] [Extra Characters in a String](https://leetcode.com/problems/extra-characters-in-a-string/) (LeetCode 2707, Medium): Word Break that counts unused characters.
- [ ] [Filling Bookcase Shelves](https://leetcode.com/problems/filling-bookcase-shelves/) (LeetCode 1105, Medium): word wrap with book heights.
- [ ] [Maximum Earnings From Taxi](https://leetcode.com/problems/maximum-earnings-from-taxi/) (LeetCode 2008, Medium): weighted scheduling.
- [ ] [Maximum Total Damage With Spell Casting](https://leetcode.com/problems/maximum-total-damage-with-spell-casting/) (LeetCode 3186, Medium): Delete and Earn with sorted values and a wider blocked range.
- [ ] [Decode Ways II](https://leetcode.com/problems/decode-ways-ii/) (LeetCode 639, Hard): count how many digits each `*` case allows.
- [ ] [Restore The Array](https://leetcode.com/problems/restore-the-array/) (LeetCode 1416, Hard): the last number has only a few digits and no leading zero.
- [ ] [Maximum Number of Events That Can Be Attended II](https://leetcode.com/problems/maximum-number-of-events-that-can-be-attended-ii/) (LeetCode 1751, Hard): weighted scheduling with a limit of `k`.

## Interview questions

<details>
<summary><strong>Q1. How do you find the recurrence for a new problem?</strong></summary>

I first say in one sentence what `dp[i]` means. Then I imagine a finished best solution and ask what its last decision was. I list every possibility, see which smaller prefix each one leaves, and combine them with max, min, sum or "or". Last, I set the base cases and check a tiny input by hand.

</details>

<details>
<summary><strong>Q2. Memoization or a bottom-up loop: which do you choose?</strong></summary>

Both use the same recurrence and have the same worst-case time. Memoization is easy to write from the recursion and only visits the states it needs, but it uses the call stack and can overflow it for large `n`. A bottom-up loop has no recursion and makes it easy to keep only the last few cells.

</details>

<details>
<summary><strong>Q3. Why is it enough to solve a circle as two straight lines?</strong></summary>

The first and last items are neighbors, so no legal choice takes both. Every legal choice therefore lies inside "all but the last" or "all but the first". Each range contains only one of the two ends, so nothing chosen inside it breaks the circle rule.

</details>

<details>
<summary><strong>Q4. In weighted job scheduling, why sort by end time?</strong></summary>

After sorting by end, the earlier jobs that do not overlap job `i` are those that end by its start, and they form a prefix of the list. So one index `p` describes them, and binary search finds it. With another order, the compatible jobs could be scattered, and one index would not describe them.

</details>

<details>
<summary><strong>Q5. You reduced the space to O(1). Now print the chosen items.</strong></summary>

Two variables forget which option won at earlier positions. I would keep the full `dp` array, or one parent entry per index, and walk back from the final state. That costs O(n) space again. A likely follow-up is whether this changes the time, and it does not: the walk back is O(n).

</details>
