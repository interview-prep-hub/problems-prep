# Bitmask DP

> **Level:** Advanced · **Priority:** T2 · **Time:** 300 min · **Read first:** [Dynamic programming from zero](01-dp-from-zero.md), [Bit manipulation](../05-core-patterns/17-bit-manipulation.md) · **Next:** [Digit DP](13-digit-dp.md)

Bitmask DP is dynamic programming where part of the state is a **set** of items, stored inside one integer. It solves problems where you must try every order, assignment or grouping of a small number of items, much faster than trying them one by one.

## Quick revision

- A **mask** is an integer used as a set: bit `i` is 1 exactly when item `i` is in the set.
- The signal is a **tiny size**: n up to about 20, or one grid side up to about 10.
- n items give `2^n` masks. All of them are the numbers `0` to `(1 << n) - 1`.
- Test: `mask & (1 << i)`. Add: `mask | (1 << i)`. Remove: `mask & ~(1 << i)`. Size: `__builtin_popcount(mask)`.
- Adding a bit makes the number bigger. So a loop from `0` upwards finishes every subset of a mask before the mask.
- **`dp[mask]`:** only the used set matters. In assignment problems, the next person is `popcount(mask)`.
- **`dp[mask][last]`:** the next cost also depends on the last item. Travelling salesman: O(n^2 * 2^n).
- **Submask loop:** `for (int sub = mask; sub > 0; sub = (sub - 1) & mask)`. It skips the empty set.
- All submasks of all masks cost **O(3^n)**: each item is outside the mask, only in the mask, or also in the submask.
- **Two sides of different size:** put the mask on the small side and loop over the big side.
- **Grids:** the mask describes one row (row profile), or the boundary between finished and unfinished cells (**broken profile**).
- `1 << i` is an `int`. Use `1LL << i` when `i` can be 31 or more.

## How to recognize it

Ask these four questions. If all four answers are yes, use bitmask DP.

1. Is one size in the problem tiny (n up to about 20, or a grid width up to about 10)?
2. Must you choose an **order**, an **assignment** or a **grouping** of those items?
3. Does the future depend only on **which** items are used (plus one small extra fact), and not on the order in which you used them?
4. Does `2^n` times the other factors fit in the time limit?

Question 3 is the heart of it. Say you already visited cities A, B and C, and you now stand at C. The best way to finish is the same whether you came as A, B, C or as B, A, C. So the two histories can share one state.

| Words or limits in the problem | What they tell you |
|---|---|
| `n <= 12`, `n <= 15`, `n <= 20` | Exponential time is expected. Think about a mask |
| "each person gets exactly one task", "assign", "match one to one" | `dp[mask]` of used tasks |
| "count the permutations such that position i ..." | `dp[mask]` of used values. The position is `popcount(mask)` |
| "visit every city or node", "shortest route through all" | `dp[mask][last]` |
| "neighbouring items in the order must ...", "cost depends on the previous one" | `dp[mask][last]` |
| "minimum number of sessions, trips or boxes" with a capacity | `dp[mask]` holding a pair: groups used, load of the last group |
| "split into k groups", "distribute among k workers" | Loop over submasks, O(k * 3^n) |
| "at most 16 required skills", "cover all letters of a short word" | The mask is the set of **requirements** already met |
| "up to 10 people, up to 40 hats" | Mask on the 10, loop over the 40 |
| "at most k courses per term", with prerequisites and `n <= 15` | `dp[mask]` of finished courses, choose a submask of the available ones |
| A grid with width at most 8 to 12, where neighbours restrict each other | Row masks, or broken profile |
| "words made only of letters from this 7-letter set" | Enumerate the submasks of that set |

**Which limit allows which cost?** These are rough guides.

| n | A cost that usually fits | Typical shape |
|---|---|---|
| up to about 10 | `n!` | Plain backtracking is often enough |
| up to about 15 or 16 | `3^n` | Masks and their submasks |
| up to about 18 | `n^2 * 2^n` | `dp[mask][last]` |
| up to about 20 or 22 | `n * 2^n` | `dp[mask]` |
| about 30 to 40 | `2^n` is already too big | Meet in the middle, or another idea |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "return **all** permutations / all valid boards" | [Backtracking](../06-recursion-backtracking-greedy/03-backtracking-permutations-combinations.md) | You must build every answer, so states cannot be merged. |
| n about 30 to 40, "subset with sum closest to X" | [Meet in the middle](../06-recursion-backtracking-greedy/08-meet-in-the-middle.md) | `2^40` is about a trillion. Splitting into two halves of `2^20` works. |
| n is 100 or more, but the target sum is small | [0/1 knapsack](04-zero-one-knapsack.md) | The state is the sum, not the set. |
| A one to one assignment with n in the hundreds | [Bipartite matching](../08-graphs/16-bipartite-matching.md) and the Hungarian algorithm | They run in polynomial time. |
| Items are identical, so only **how many** were used matters | [1D DP](02-one-dimensional-dp.md) | A count is a much smaller state than a set. |
| You merge or cut **neighbouring** pieces of a line | [Interval DP](09-interval-dp.md) | The finished part is always a segment, given by two indexes. |
| Bits matter as **numbers** (XOR, OR, parity) and you choose no set of items | [Bit manipulation](../05-core-patterns/17-bit-manipulation.md) | There is no set to use as a state. |

## 1. The idea in plain English

Think of a delivery checklist with tick boxes. To know what is left, you look at which boxes are ticked. You do not care in what order you ticked them.

A row of tick boxes is a row of bits. With 3 items:

```text
item:        2 1 0
mask = 5 ->  1 0 1   means the set {0, 2}
mask = 0 ->  0 0 0   means the empty set
mask = 7 ->  1 1 1   means all three items ("full")
```

| Task | Code | Example with `mask = 101` |
|---|---|---|
| Is item i in the set? | `mask & (1 << i)` is not zero | item 2: yes, item 1: no |
| Add item i | `mask \| (1 << i)` | add 1: `111` |
| Remove item i | `mask & ~(1 << i)` | remove 0: `100` |
| The full set of n items | `(1 << n) - 1` | n = 3: `111` |
| Number of items | `__builtin_popcount(mask)` | 2 |

(A **submask** of `mask` is a mask whose set is inside the set of `mask`. For `101` the submasks are `101`, `100`, `001` and `000`.)

**Why this is faster than trying every order.** Suppose 3 people do tasks in a line. The orders "task 0 then task 1" and "task 1 then task 0" both leave the same set `{0, 1}` used. Everything after that point is identical. DP solves it once.

| n | Orders (`n!`) | Sets times n (`n * 2^n`) |
|---|---|---|
| 5 | 120 | 160 |
| 10 | about 3.6 million | about 10 thousand |
| 20 | about 2.4 * 10^18 | about 21 million |

It is still exponential. The limit only moves from about 10 items to about 20.

## 2. Designing the state

Write one sentence before you write code: "`dp[mask]` is the best result when exactly the items in `mask` are ...". Then ask: **is this enough to price the next step?** If not, add the missing fact.

| Shape | Meaning of the state | One step | Time | Solved here |
|---|---|---|---|---|
| `dp[mask]` | these items are used | add one item | O(n * 2^n) | P1, P2, P3 |
| `dp[mask][last]` | used, and I stand at `last` | go to a new item | O(n^2 * 2^n) | P4 |
| `dp[needs]` | these requirements are met | add any person or tool | O(items * 2^m) steps | P6, P7 |
| `dp[mask]` after each thing | these people are served by the things seen so far | give the thing to one person or nobody | O(things * n * 2^n) | P8 |
| `dp[mask]` with submasks | these items are done | take a whole group at once | O(3^n), times k for k layers | P9, P10 |
| `dp[row][rowMask]` | choice made in the last row | choose the next row | O(rows * 4^width) at most | P11 |
| broken profile | cells on the boundary | fill one cell | O(rows * width * 2^width) | section 4 |

**Order of the loop.** Adding items to a mask gives a bigger number. So `for (int mask = 0; mask <= full; mask++)` reaches a state only after all states that lead to it. You can also write it top-down, as a recursive function with a memo table (a table of saved results). Top-down is handy when many masks can never be reached.

## 3. Submasks and why they cost 3^n

Some problems take a whole **group** at once: "which jobs does the next worker get?" The group is a submask of the jobs that remain. This loop visits every non-empty submask, from large to small:

```cpp snippet
for (int sub = mask; sub > 0; sub = (sub - 1) & mask) {
    // use sub, and mask ^ sub is the rest of mask
}
```

Trace for `mask = 1011`:

| sub | sub - 1 | `(sub - 1) & 1011` |
|---|---|---|
| `1011` | `1010` | `1010` |
| `1010` | `1001` | `1001` |
| `1001` | `1000` | `1000` |
| `1000` | `0111` | `0011` |
| `0011` | `0010` | `0010` |
| `0010` | `0001` | `0001` |
| `0001` | `0000` | `0000`, so the loop stops |

**Why it works.** `sub - 1` turns the lowest 1 of `sub` into 0, and turns every bit below it into 1. `& mask` throws away the bits that are not in `mask`. The result is the **largest submask that is smaller than `sub`**. So no submask is skipped and none repeats.

**Why the total is 3^n.** Count all pairs (`mask`, `sub`) with `sub` inside `mask`. Each of the n items has exactly three choices: outside `mask`, in `mask` but not in `sub`, or in both. So there are `3^n` pairs. For n = 15 that is about 14 million. The lazy way, testing every number up to `2^n` for every mask, costs `4^n`, which is about 1 billion.

## 4. Grids: row profiles and the broken profile

Take a grid that is narrow, for example 8 columns wide. You fill it from top to bottom. What must you remember about the rows already filled? Often only a few bits at the border. Those bits are called the **profile**.

- **Row profile:** the mask says what you chose in the previous row. You then try every mask for the next row. [P11](#p11-maximum-students-taking-exam-leetcode-1349-hard) does this.
- **Broken profile:** you fill **one cell at a time**. The border between filled and unfilled cells then has a step in it, so it looks broken. Each step has only a few choices, which is much cheaper than trying whole rows.

The classic example: **in how many ways can you cover an h by w grid with 1 by 2 dominoes?** A 2 by 2 grid has 2 ways: two flat dominoes, or two upright ones.

You visit cells row by row, left to right. Before cell `(r, c)`, the `w` bits describe the next unvisited cell of each column. A 1 means "already covered".

```text
x = finished, ? = current cell, bN = bit N of the mask

            col 0   col 1   col 2   col 3
row r         x       x     b2 (?)   b3
row r + 1    b0      b1       .       .
```

At cell `(r, c)`:

- If bit `c` is 1, the cell is already covered. Clear the bit, because it now describes the empty cell below.
- Otherwise you must cover it now. Place an **upright** domino (set bit `c`: the cell below is covered), if a row below exists.
- Or place a **flat** domino (set bit `c + 1`), if column `c + 1` exists and its bit is 0.

You never look up or to the left, because those cells are finished.

Trace on the 2 by 2 grid. Each entry is `mask: ways`, with bit 0 written on the right.

| Cell | Before | After |
|---|---|---|
| (0,0) | `00: 1` | `01: 1` (upright), `10: 1` (flat) |
| (0,1) | `01: 1`, `10: 1` | `11: 1` (upright), `00: 1` (was covered) |
| (1,0) | `11: 1`, `00: 1` | `10: 2` (one was covered, one placed flat) |
| (1,1) | `10: 2` | `00: 2` |

At the end, only mask `00` is valid, because nothing may stick out below the grid. The answer is 2.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Ways to cover an h x w grid with 1 x 2 dominoes. Keep w small (the narrow side).
long long countTilings(int h, int w) {
    vector<long long> dp(1 << w, 0);
    dp[0] = 1;
    for (int r = 0; r < h; r++) {
        for (int c = 0; c < w; c++) {
            vector<long long> next(1 << w, 0);
            for (int mask = 0; mask < (1 << w); mask++) {
                if (dp[mask] == 0) continue;
                int bit = 1 << c;
                if (mask & bit) {                 // covered already
                    next[mask ^ bit] += dp[mask];
                    continue;
                }
                if (r + 1 < h) next[mask | bit] += dp[mask];  // upright domino
                if (c + 1 < w && !(mask & (bit << 1))) {
                    next[mask | (bit << 1)] += dp[mask];      // flat domino
                }
            }
            dp = next;
        }
    }
    return dp[0];  // nothing may stick out below the last row
}

int main() {
    assert(countTilings(2, 2) == 2);
    assert(countTilings(2, 3) == 3);
    assert(countTilings(1, 2) == 1);
    assert(countTilings(3, 3) == 0);          // an odd number of cells
    assert(countTilings(3, 4) == 11);
    assert(countTilings(4, 3) == 11);         // turning the grid changes nothing
    assert(countTilings(8, 8) == 12988816);   // the chessboard, a well known value
    cout << "All tests passed\n";
}
```

**Cost:** O(h * w * 2^w) time and O(2^w) space. The counts grow fast, so a large grid needs a modulus.

## 5. Solved problems

The problems go from the basic shape to the harder ones. In the dry runs, bit 0 is the rightmost digit.

### P1. Assign n tasks to n people at minimum cost (Classic, Medium)

**Problem:** `cost[p][t]` is the price of person `p` doing task `t`. Give each person exactly one task, and each task to exactly one person. Find the smallest total price, for `1 <= n <= 20`.

**Example:** `cost = [[9,2,7],[6,4,3],[5,8,1]]` gives `9`: person 0 takes task 1 (2), person 1 takes task 0 (6), person 2 takes task 2 (1). Greedy fails here. If each person in turn takes the cheapest free task, the total is 2 + 3 + 5 = 10.

**Pattern:** Bitmask DP

**How to recognize it:** A one to one matching between two groups, with n at most 20 and no rule that makes a greedy choice safe.

**Brute force:** Try all `n!` assignments and add n prices for each: O(n * n!). For n = 20 there are about `2.4 * 10^18` assignments.

**Key idea:** Serve the people in the fixed order 0, 1, 2, ... Then the only thing to remember is **which tasks are used**. The number of used tasks tells you whose turn it is. So `dp[mask]` is the cheapest way to give the tasks in `mask` to the first `popcount(mask)` people.

**Dry run:** masks in increasing order. "Writes" shows each new value.

| mask | dp | Next person | Writes |
|---|---|---|---|
| `000` | 0 | 0 | `001` = 9, `010` = 2, `100` = 7 |
| `001` | 9 | 1 | `011` = 13, `101` = 12 |
| `010` | 2 | 1 | `011` = 8 (better), `110` = 5 |
| `011` | 8 | 2 | `111` = 9 |
| `100` | 7 | 1 | `101` = 13 (keep 12), `110` = 11 (keep 5) |
| `101` | 12 | 2 | `111` = 20 (keep 9) |
| `110` | 5 | 2 | `111` = 10 (keep 9) |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// cost is n x n, with 1 <= n <= 20.
long long minAssignmentCost(const vector<vector<int>>& cost) {
    int n = cost.size();
    vector<long long> dp(1 << n, LLONG_MAX);
    dp[0] = 0;
    for (int mask = 0; mask < (1 << n) - 1; mask++) {
        int person = __builtin_popcount(mask);  // people before this one are served
        for (int task = 0; task < n; task++) {
            if (mask & (1 << task)) continue;   // task already taken
            int next = mask | (1 << task);
            dp[next] = min(dp[next], dp[mask] + cost[person][task]);
        }
    }
    return dp.back();  // the full mask
}

int main() {
    assert(minAssignmentCost({{9, 2, 7}, {6, 4, 3}, {5, 8, 1}}) == 9);
    assert(minAssignmentCost({{5}}) == 5);
    assert(minAssignmentCost({{-4, 0}, {-9, 0}}) == -9);  // negative prices work too
    assert(minAssignmentCost({{2000000000, 2000000000},
                              {2000000000, 2000000000}}) == 4000000000LL);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * 2^n) time, because each of the `2^n` masks tries n tasks. O(2^n) space.

**Follow-up:** "Who gets which task?" Store the task behind each best value, then walk back from the full mask. "What if n is 500?" Use the Hungarian algorithm from [bipartite matching](../08-graphs/16-bipartite-matching.md).

### P2. Beautiful Arrangement ([LeetCode 526](https://leetcode.com/problems/beautiful-arrangement/), Medium)

**Problem:** Count the orderings of the numbers 1 to n (`n <= 15`) in which, at every position `i` (counting from 1), the value divides `i` or `i` divides the value.

**Example:** `n = 3` gives `3`: `[1,2,3]`, `[2,1,3]` and `[3,2,1]`.

**Pattern:** Bitmask DP

**How to recognize it:** "Count the permutations" with a rule about **value and position**, and n at most 15. The rule does not look at the order of earlier values.

**Key idea:** The same shape as P1, but you **add counts** instead of taking a minimum. Fill the positions from left to right. The next position is `popcount(mask) + 1`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int countArrangement(int n) {
        vector<int> dp(1 << n, 0);  // dp[mask]: ways to fill the first positions with these values
        dp[0] = 1;
        for (int mask = 0; mask < (1 << n); mask++) {
            if (dp[mask] == 0) continue;
            int pos = __builtin_popcount(mask) + 1;
            for (int value = 1; value <= n; value++) {
                int bit = 1 << (value - 1);
                if (mask & bit) continue;
                if (value % pos == 0 || pos % value == 0) dp[mask | bit] += dp[mask];
            }
        }
        return dp.back();
    }
};

int main() {
    Solution solution;
    assert(solution.countArrangement(3) == 3);
    assert(solution.countArrangement(1) == 1);
    assert(solution.countArrangement(4) == 8);
    assert(solution.countArrangement(15) == 24679);  // the largest input
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * 2^n) time and O(2^n) space.

### P3. Minimum Number of Work Sessions to Finish the Tasks ([LeetCode 1986](https://leetcode.com/problems/minimum-number-of-work-sessions-to-finish-the-tasks/), Medium)

**Problem:** Each task takes some hours. A session holds at most `sessionTime` hours, and a task cannot be split between sessions. Find the fewest sessions for all tasks (`n <= 14`, no task is longer than a session).

**Example:** `tasks = [1,2,3]`, `sessionTime = 3` gives `2`: one session for 1 and 2, one for 3.

**Pattern:** Bitmask DP

**How to recognize it:** Pack items into the fewest containers of one size, with n only 14. This is **bin packing**, where simple greedy rules can fail.

**Brute force:** Try every way to split the tasks into groups. For 14 tasks there are about 190 million ways, and each needs a check of the group sums.

**Key idea:** For each set of finished tasks, keep the pair **(sessions opened, hours used in the last one)** and take the smallest pair: fewer sessions first, then fewer hours. This is safe because adding the same task to two pairs never lets the larger pair overtake the smaller one. Any packing can be built this way, by adding its tasks one session at a time.

**Dry run:** on the example. Each pair is (sessions, hours).

| mask | Built from | Best |
|---|---|---|
| `000` | start | (1,0) |
| `001` | add 1 to `000` | (1,1) |
| `010` | add 2 to `000` | (1,2) |
| `100` | add 3 to `000` | (1,3) |
| `011` | `001` + 2 or `010` + 1, both (1,3) | (1,3) |
| `101` | `001` + 3 gives (2,3), `100` + 1 gives (2,1) | (2,1) |
| `110` | `010` + 3 gives (2,3), `100` + 2 gives (2,2) | (2,2) |
| `111` | all three ways give (2,3) | (2,3) |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minSessions(vector<int>& tasks, int sessionTime) {
        int n = tasks.size();
        // {sessions opened, hours used in the last one}. Pairs compare in exactly that order.
        vector<pair<int, int>> dp(1 << n, {INT_MAX, 0});
        dp[0] = {1, 0};
        for (int mask = 0; mask < (1 << n); mask++) {
            for (int i = 0; i < n; i++) {
                if (mask & (1 << i)) continue;
                pair<int, int> next = dp[mask];
                if (next.second + tasks[i] <= sessionTime) next.second += tasks[i];
                else next = {next.first + 1, tasks[i]};  // open a new session
                dp[mask | (1 << i)] = min(dp[mask | (1 << i)], next);
            }
        }
        return dp.back().first;
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 2, 3}, b = {3, 1, 3, 1, 1}, c = {7}, d = {4, 4, 3, 3, 3, 3};
    assert(solution.minSessions(a, 3) == 2);
    assert(solution.minSessions(b, 8) == 2);
    assert(solution.minSessions(c, 7) == 1);   // one task that fills a session
    assert(solution.minSessions(d, 10) == 2);  // 4+3+3 twice; largest first greedy needs 3
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * 2^n) time, because each mask tries n tasks. O(2^n) space.

### P4. Travelling salesman (Classic, Hard)

**Problem:** Given the distance between every pair of n cities, find the shortest round trip that starts at city 0, visits every other city exactly once, and returns to city 0 (`1 <= n <= 18`, distances are not negative).

**Example:** the answer for this matrix is `80`, by the trip 0, 1, 3, 2, 0: 10 + 25 + 30 + 15.

```text
        0   1   2   3
    0 [ 0, 10, 15, 20]
    1 [10,  0, 35, 25]
    2 [15, 35,  0, 30]
    3 [20, 25, 30,  0]
```

**Pattern:** Bitmask DP

**How to recognize it:** "Visit every point exactly once" or "best order of all items", where the price of a step depends on the **two neighbours in the order**, and n is small.

**Brute force:** Try all `(n - 1)!` orders and add n distances for each: O(n!). For n = 18 that is about `6 * 10^15` basic steps.

**Key idea:** The set alone is not enough, because the next distance depends on where you stand. So `dp[mask][last]` is the shortest path that starts at city 0, visits exactly the cities in `mask`, and ends at `last`.

**Dry run:** every set contains city 0. Each cell shows the best length for that `last`.

| Visited | End at 1 | End at 2 | End at 3 |
|---|---|---|---|
| {0,1} | 10 | | |
| {0,2} | | 15 | |
| {0,3} | | | 20 |
| {0,1,2} | 15 + 35 = 50 | 10 + 35 = 45 | |
| {0,1,3} | 20 + 25 = 45 | | 10 + 25 = 35 |
| {0,2,3} | | 20 + 30 = 50 | 15 + 30 = 45 |
| {0,1,2,3} | min(50 + 35, 45 + 25) = 70 | min(45 + 35, 35 + 30) = 65 | min(50 + 25, 45 + 30) = 75 |

Now drive home: 70 + 10 = 80, 65 + 15 = 80, 75 + 20 = 95. The answer is 80.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long shortestTour(const vector<vector<int>>& dist) {
    int n = dist.size();
    const long long INF = LLONG_MAX / 4;
    vector<vector<long long>> dp(1 << n, vector<long long>(n, INF));
    dp[1][0] = 0;  // only city 0 is visited, and we stand on it
    for (int mask = 1; mask < (1 << n); mask += 2) {  // odd masks contain city 0
        for (int last = 0; last < n; last++) {
            if (dp[mask][last] == INF) continue;
            for (int next = 0; next < n; next++) {
                if (mask & (1 << next)) continue;
                long long& target = dp[mask | (1 << next)][next];
                target = min(target, dp[mask][last] + dist[last][next]);
            }
        }
    }
    long long best = INF;
    for (int last = 0; last < n; last++) {
        best = min(best, dp.back()[last] + dist[last][0]);  // the way home
    }
    return best;
}

int main() {
    assert(shortestTour({{0, 10, 15, 20}, {10, 0, 35, 25}, {15, 35, 0, 30}, {20, 25, 30, 0}}) == 80);
    assert(shortestTour({{0}}) == 0);              // one city
    assert(shortestTour({{0, 3}, {9, 0}}) == 12);  // going and coming back may differ
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2 * 2^n) time: `2^n` masks, n endings, n next cities. O(n * 2^n) space. For n = 20 that is over 160 MB.

**Follow-up:** "No need to return, and any start is allowed." Set `dp[1 << i][i] = 0` for every i, loop over all masks, and take the minimum at the full mask. This is a shortest Hamiltonian path (a path through every node once), related to [Euler and Hamiltonian paths](../08-graphs/14-euler-and-hamiltonian-paths.md).

### P5. Number of Valid Words for Each Puzzle ([LeetCode 1178](https://leetcode.com/problems/number-of-valid-words-for-each-puzzle/), Hard)

**Problem:** A word is valid for a puzzle if it contains the puzzle's first letter, and every letter of the word appears in the puzzle. For each puzzle, count the valid words. A puzzle has 7 different letters. There are up to 100,000 words and 10,000 puzzles.

**Example:** shrunk to a 3-letter puzzle so that you can trace it: `words = ["a","ba","cab","bc","ad"]`, puzzle `"abc"` gives `3`. `"bc"` misses `a`, and `"ad"` uses `d`.

**Pattern:** Bit manipulation, Hash map lookup

**How to recognize it:** Only the **set** of letters matters, not their order or number. The puzzle set is tiny (7), so it has very few submasks.

**Key idea:** Turn each word into a 26-bit mask and count equal masks in a hash map. For a puzzle, do not search the words. List the possible valid masks instead: they are the first letter plus any submask of the other 6 letters. That is only 64 lookups. This is not a DP. It is the submask loop on its own.

**Dry run:** bits are `d c b a`. Here `first = 0001` and `rest = 0110`.

| sub | Look up `sub \| first` | Word found | Total |
|---|---|---|---|
| `0110` | `0111` | `"cab"` | 1 |
| `0100` | `0101` | none | 1 |
| `0010` | `0011` | `"ba"` | 2 |
| `0000` | `0001` | `"a"` | 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    static int toMask(const string& text) {
        int mask = 0;
        for (char ch : text) mask |= 1 << (ch - 'a');
        return mask;
    }

public:
    vector<int> findNumOfValidWords(vector<string>& words, vector<string>& puzzles) {
        unordered_map<int, int> count;  // letter set -> number of words with exactly that set
        for (const string& word : words) count[toMask(word)]++;
        vector<int> answer;
        for (const string& puzzle : puzzles) {
            int first = 1 << (puzzle[0] - 'a');
            int rest = toMask(puzzle) ^ first;
            int total = 0;
            for (int sub = rest;; sub = (sub - 1) & rest) {
                auto found = count.find(sub | first);
                if (found != count.end()) total += found->second;
                if (sub == 0) break;  // the empty submask must be tried too
            }
            answer.push_back(total);
        }
        return answer;
    }
};

int main() {
    Solution solution;
    vector<string> words = {"a", "ba", "cab", "bc", "ad"}, puzzles = {"abc"};
    assert((solution.findNumOfValidWords(words, puzzles) == vector<int>{3}));

    words = {"aaaa", "asas", "able", "ability", "actt", "actor", "access"};
    puzzles = {"aboveyz", "abrodyz", "abslute", "absoryz", "actresz", "gaswxyz"};
    assert((solution.findNumOfValidWords(words, puzzles) == vector<int>{1, 1, 3, 2, 4, 0}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(L + p * 64) time on average, where L is the total length of all words and puzzles and p is the number of puzzles. O(w + p) space for w words, including the answer.

**Edge cases:** repeated words each count; a word with more than 7 different letters never matches.

### P6. Smallest Sufficient Team ([LeetCode 1125](https://leetcode.com/problems/smallest-sufficient-team/), Hard)

**Problem:** Given a list of required skills (at most 16) and the skills of each person (at most 60 people), return the indexes of a smallest team that has every required skill. A team always exists.

**Example:** skills `["java","nodejs","reactjs"]`, people `[["java"], ["nodejs"], ["nodejs","reactjs"]]` gives `[0,2]`.

**Pattern:** Bitmask DP

**How to recognize it:** "Cover all requirements with the fewest items", and the **requirements** are few (16). The people are many (60), so a mask of people is too big. This problem is called **set cover**.

**Key idea:** The state is the set of skills covered. Adding person `p` moves `mask` to `mask | skills[p]`. There are at most 60 people, so each team also fits in one 64-bit integer. That avoids a separate step to rebuild the answer.

**Dry run:** java is bit 0, nodejs bit 1, reactjs bit 2. The people are `001`, `010` and `110`.

| Covered | Team | Writes |
|---|---|---|
| `000` | {} | `001` = {0}, `010` = {1}, `110` = {2} |
| `001` | {0} | `011` = {0,1}, `111` = {0,2} |
| `010` | {1} | person 2 reaches `110`, but size 2 does not beat {2} |
| `011` | {0,1} | person 2 reaches `111`, but size 3 does not beat {0,2} |
| `110` | {2} | person 0 reaches `111`, but size 2 does not beat {0,2} |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> smallestSufficientTeam(vector<string>& req_skills,
                                       vector<vector<string>>& people) {
        int m = req_skills.size(), p = people.size();
        unordered_map<string, int> id;
        for (int i = 0; i < m; i++) id[req_skills[i]] = i;
        vector<int> skills(p, 0);
        for (int i = 0; i < p; i++) {
            for (const string& skill : people[i]) skills[i] |= 1 << id[skill];
        }
        // team[mask]: bit i set means person i is in the best team covering exactly mask.
        // All 64 bits set means "no team yet". It counts as bigger than any real team.
        vector<unsigned long long> team(1 << m, ~0ULL);
        team[0] = 0;
        for (int mask = 0; mask < (1 << m); mask++) {
            if (team[mask] == ~0ULL) continue;
            for (int i = 0; i < p; i++) {
                int next = mask | skills[i];
                if (next == mask) continue;  // this person adds nothing
                if (__builtin_popcountll(team[mask]) + 1 < __builtin_popcountll(team[next])) {
                    team[next] = team[mask] | (1ULL << i);  // 1ULL: i can be up to 59
                }
            }
        }
        vector<int> result;
        for (int i = 0; i < p; i++) {
            if (team.back() >> i & 1) result.push_back(i);
        }
        return result;
    }
};

int main() {
    Solution solution;
    vector<string> need = {"java", "nodejs", "reactjs"};
    vector<vector<string>> people = {{"java"}, {"nodejs"}, {"nodejs", "reactjs"}};
    assert((solution.smallestSufficientTeam(need, people) == vector<int>{0, 2}));

    need = {"a"};
    people = {{}, {"a"}};  // a person with no skills
    assert((solution.smallestSufficientTeam(need, people) == vector<int>{1}));

    // Taking the person with the most skills first would give a team of three.
    need = {"a", "b", "c", "d", "e", "f"};
    people = {{"a", "b", "c", "d"}, {"a", "b", "e"}, {"c", "d", "f"}};
    assert((solution.smallestSufficientTeam(need, people) == vector<int>{1, 2}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(p * 2^m) time for p people and m skills, about 4 million steps here. O(2^m + m + p) space, plus the skill map.

### P7. Stickers to Spell Word ([LeetCode 691](https://leetcode.com/problems/stickers-to-spell-word/), Hard)

**Problem:** You have unlimited copies of some stickers, each with a word on it. You may cut out single letters. Return the fewest stickers that spell `target` (at most 15 letters), or -1.

**Example:** `stickers = ["ab","bc"]`, `target = "abbc"` gives `2`: `"ab"` gives `a` and `b`, `"bc"` gives `b` and `c`.

**Pattern:** Bitmask DP

**How to recognize it:** A target of **at most 15** characters, and items that each cover some of them. This is set cover again, but a letter can be needed twice.

**Key idea:** The mask says which **positions** of the target are covered. Take the first uncovered position. Some sticker must cover it, and the order of stickers does not matter. So only try stickers that contain that letter. Each sticker then covers as many uncovered positions as its letters allow. Two equal letters in the target are interchangeable, so it does not matter which one you cover first.

**Dry run:** `-` is an uncovered position.

| Covered | Stickers | First missing | Try | Result |
|---|---|---|---|---|
| `----` | 0 | `a` | `"ab"` | `ab--` = 1 |
| `ab--` | 1 | `b` | `"ab"` | `abb-` = 2 |
| `ab--` | 1 | `b` | `"bc"` | `abbc` = 2 |
| `abb-` | 2 | `c` | `"bc"` | `abbc` stays 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minStickers(vector<string>& stickers, string target) {
        int n = target.size();
        vector<array<int, 26>> letters;
        for (const string& sticker : stickers) {
            array<int, 26> count{};
            for (char ch : sticker) count[ch - 'a']++;
            letters.push_back(count);
        }
        vector<int> dp(1 << n, INT_MAX);
        dp[0] = 0;
        for (int mask = 0; mask < (1 << n) - 1; mask++) {
            if (dp[mask] == INT_MAX) continue;
            int first = __builtin_ctz(~mask);  // ctz: index of the lowest 1 bit
            for (const auto& sticker : letters) {
                if (sticker[target[first] - 'a'] == 0) continue;
                array<int, 26> unused = sticker;  // a copy: each letter is used once
                int next = mask;
                for (int i = first; i < n; i++) {
                    if ((mask & (1 << i)) == 0 && unused[target[i] - 'a'] > 0) {
                        unused[target[i] - 'a']--;
                        next |= 1 << i;
                    }
                }
                dp[next] = min(dp[next], dp[mask] + 1);
            }
        }
        return dp.back() == INT_MAX ? -1 : dp.back();
    }
};

int main() {
    Solution solution;
    vector<string> a = {"ab", "bc"}, b = {"with", "example", "science"};
    vector<string> c = {"notice", "possible"}, d = {"a"};
    assert(solution.minStickers(a, "abbc") == 2);
    assert(solution.minStickers(b, "thehat") == 3);
    assert(solution.minStickers(c, "basicbasic") == -1);  // no sticker has an 'a'
    assert(solution.minStickers(d, "aaa") == 3);          // one sticker, used three times
    cout << "All tests passed\n";
}
```

**Complexity:** O(2^t * s * (t + 26)) time for a target of length t and s stickers, plus the time to count the sticker letters. O(2^t + 26 * s) space.

### P8. Number of Ways to Wear Different Hats to Each Other ([LeetCode 1434](https://leetcode.com/problems/number-of-ways-to-wear-different-hats-to-each-other/), Hard)

**Problem:** There are at most 10 people and 40 hat types, numbered 1 to 40. Each person likes some hats. Count the ways to give every person a liked hat, with no two people wearing the same hat, modulo `10^9 + 7`.

**Example:** `hats = [[3,4],[4,5],[5]]` gives `1`: person 2 must take 5, so person 1 takes 4 and person 0 takes 3.

**Pattern:** Bitmask DP

**How to recognize it:** A matching with **two very different sizes**: 10 and 40. The small side goes into the mask.

**Key idea:** A mask of used hats needs `2^40` states. So swap the roles. Go through the **hats** one by one. Each hat goes to nobody, or to one person who likes it and has no hat yet. `dp[mask]` counts the ways in which exactly the people in `mask` have hats. Update the array in place from large masks to small ones, like the [0/1 knapsack](04-zero-one-knapsack.md), so that one hat is never given twice.

**Dry run:** bits are persons `2 1 0`. Only non-zero entries are shown.

| After | Who likes it | dp |
|---|---|---|
| start | | `000`:1 |
| hat 3 | 0 | `000`:1, `001`:1 |
| hat 4 | 0, 1 | `000`:1, `001`:2, `010`:1, `011`:1 |
| hat 5 | 1, 2 | `000`:1, `001`:2, `010`:2, `011`:3, `100`:1, `101`:2, `110`:1, `111`:1 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int numberWays(vector<vector<int>>& hats) {
        const int MOD = 1000000007;
        int n = hats.size();
        vector<vector<int>> likers(41);
        for (int person = 0; person < n; person++) {
            for (int hat : hats[person]) likers[hat].push_back(person);
        }
        vector<int> dp(1 << n, 0);
        dp[0] = 1;
        for (int hat = 1; hat <= 40; hat++) {
            // Masks go down, so dp[mask] does not include this hat yet when we read it.
            for (int mask = (1 << n) - 1; mask >= 0; mask--) {
                for (int person : likers[hat]) {
                    if (mask & (1 << person)) continue;
                    int next = mask | (1 << person);
                    dp[next] = (dp[next] + dp[mask]) % MOD;  // the sum still fits in int
                }
            }
        }
        return dp.back();
    }
};

int main() {
    Solution solution;
    vector<vector<int>> a = {{3, 4}, {4, 5}, {5}}, b = {{3, 5, 1}, {3, 5}};
    vector<vector<int>> c(4, {1, 2, 3, 4}), d = {{7}, {7}};
    assert(solution.numberWays(a) == 1);
    assert(solution.numberWays(b) == 4);
    assert(solution.numberWays(c) == 24);  // 4!
    assert(solution.numberWays(d) == 0);   // both want the only hat
    cout << "All tests passed\n";
}
```

**Complexity:** O(h * n * 2^n) time for h = 40 hats and n people, about 400,000 steps. O(2^n + h * n) space.

### P9. Find Minimum Time to Finish All Jobs ([LeetCode 1723](https://leetcode.com/problems/find-minimum-time-to-finish-all-jobs/), Hard)

**Problem:** Give every job to one of k workers (`k <= number of jobs <= 12`). A worker's time is the sum of their jobs. Make the largest worker time as small as possible.

**Example:** `jobs = [1,2,4,7,8]`, `k = 2` gives `11`: one worker takes 1, 2 and 8, the other takes 4 and 7.

**Pattern:** Bitmask DP

**How to recognize it:** "Distribute n items among k groups, minimize the **largest** group", with n only 12. Here a worker takes a whole **subset**.

**Brute force:** Try all `k^n` ways, O(n * k^n). `12^12` is about `9 * 10^12`.

**Key idea:** Let `sum[mask]` be the total time of the jobs in `mask`. With w workers, `dp[mask] = min over sub of max(sum[sub], previous[mask ^ sub])`, where `sub` is the share of the new worker and `previous` is the table for w - 1 workers. One array is enough: go through the masks from large to small. `mask ^ sub` is smaller than `mask`, so it still holds the value of the previous layer.

**Dry run:** full mask, some shares of worker 2, in loop order.

| sub | sum[sub] | Sum of the rest | New dp[full] |
|---|---|---|---|
| {1,2,4,7,8} | 22 | 0 | 22 |
| {7,8} | 15 | 7 | 15 |
| {4,8} | 12 | 10 | 12 |
| {4,7} | 11 | 11 | 11 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minimumTimeRequired(vector<int>& jobs, int k) {
        int n = jobs.size(), full = (1 << n) - 1;
        vector<int> sum(1 << n, 0);
        for (int mask = 1; mask <= full; mask++) {
            // the sum without the lowest job, plus the lowest job
            sum[mask] = sum[mask & (mask - 1)] + jobs[__builtin_ctz(mask)];
        }
        vector<int> dp = sum;  // one worker does everything
        for (int worker = 2; worker <= k; worker++) {
            for (int mask = full; mask > 0; mask--) {
                for (int sub = mask; sub > 0; sub = (sub - 1) & mask) {
                    dp[mask] = min(dp[mask], max(sum[sub], dp[mask ^ sub]));
                }
            }
        }
        return dp[full];
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 2, 4, 7, 8}, b = {3, 2, 3}, c = {5}, d = {3, 3, 2, 2, 2};
    assert(solution.minimumTimeRequired(a, 2) == 11);
    assert(solution.minimumTimeRequired(b, 3) == 3);
    assert(solution.minimumTimeRequired(c, 1) == 5);
    assert(solution.minimumTimeRequired(d, 2) == 6);  // largest job to the freest worker gives 7
    cout << "All tests passed\n";
}
```

**Complexity:** O(2^n + k * 3^n) time: about 6 million steps for n = k = 12. O(2^n) space.

**Follow-up:** "Any other way?" [Binary search on the answer](../04-sorting-searching/07-binary-search-on-answer.md) T, and use backtracking to check whether capacity T is enough. Its worst case is still exponential.

### P10. Parallel Courses II ([LeetCode 1494](https://leetcode.com/problems/parallel-courses-ii/), Hard)

**Problem:** There are n courses (`n <= 15`) with prerequisites that form no cycle. In one semester you can take at most k courses whose prerequisites were all finished in earlier semesters. Find the fewest semesters.

**Example:** `n = 4`, `relations = [[2,1],[3,1],[1,4]]` (the first course of a pair comes first), `k = 2` gives `3`: take {2,3}, then {1}, then {4}.

**Pattern:** Bitmask DP

**How to recognize it:** Ordering with prerequisites **and a limit per round**, with n at most 15. A plain [topological sort](../08-graphs/06-topological-sort.md) cannot decide **which** k courses to take now.

**Key idea:** The state is the set of finished courses. Store each course's prerequisites as a mask, so course c is open when `(done & need[c]) == need[c]`. Take a submask of the open courses. Taking more courses never hurts, so take exactly `min(k, number of open courses)`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minNumberOfSemesters(int n, vector<vector<int>>& relations, int k) {
        vector<int> need(n, 0);
        for (const auto& pairOf : relations) need[pairOf[1] - 1] |= 1 << (pairOf[0] - 1);
        vector<int> dp(1 << n, INT_MAX);
        dp[0] = 0;
        for (int done = 0; done < (1 << n) - 1; done++) {
            if (dp[done] == INT_MAX) continue;
            int open = 0;  // courses that may be taken now
            for (int c = 0; c < n; c++) {
                if ((done & (1 << c)) == 0 && (done & need[c]) == need[c]) open |= 1 << c;
            }
            int size = min(k, __builtin_popcount(open));  // fill every place we can
            for (int take = open; take > 0; take = (take - 1) & open) {
                if (__builtin_popcount(take) != size) continue;
                dp[done | take] = min(dp[done | take], dp[done] + 1);
            }
        }
        return dp.back();
    }
};

int main() {
    Solution solution;
    vector<vector<int>> a = {{2, 1}, {3, 1}, {1, 4}};
    vector<vector<int>> b = {{2, 1}, {3, 1}, {4, 1}, {1, 5}}, none;
    assert(solution.minNumberOfSemesters(4, a, 2) == 3);
    assert(solution.minNumberOfSemesters(5, b, 2) == 4);
    assert(solution.minNumberOfSemesters(5, b, 1) == 5);     // one course each time
    assert(solution.minNumberOfSemesters(15, none, 15) == 1);
    assert(solution.minNumberOfSemesters(5, none, 2) == 3);  // 2 + 2 + 1
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * 2^n + 3^n) time at most, because the open courses are a submask of the unfinished ones. O(2^n) space, plus O(n) for `need`.

### P11. Maximum Students Taking Exam ([LeetCode 1349](https://leetcode.com/problems/maximum-students-taking-exam/), Hard)

**Problem:** A classroom is a grid (at most 8 by 8) of good seats `.` and broken seats `#`. A student can copy from the left, right, upper left and upper right neighbour. Seat as many students as possible on good seats so that nobody can copy.

**Example:** rows `...` and `.#.` give `4`: students in columns 0 and 2 of both rows. Sitting directly behind someone is allowed.

**Pattern:** Bitmask DP

**How to recognize it:** A **narrow grid**, a "maximum number of items" question, and conflicts only between the same row and the row above.

**Key idea:** A row of seats is a mask. A row is legal if it uses only good seats and has no two neighbours: `row & (row << 1)` is 0. It fits under the row above if no diagonal pair exists: `row & (prev << 1)` and `row & (prev >> 1)` are both 0. Only the previous row matters. This is the **row profile** from section 4.

**Dry run:** row 0 can be `000` (0), `001` (1), `010` (1), `100` (1) or `101` (2). For row 1, column 1 is broken.

| Row 1 | Best row above | Total |
|---|---|---|
| `000` | `101` | 2 |
| `001` | `101` | 3 |
| `100` | `101` | 3 |
| `101` | `101` | 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxStudents(vector<vector<char>>& seats) {
        int cols = seats[0].size();
        vector<int> dp(1 << cols, -1);  // -1: this pattern cannot be the last row
        dp[0] = 0;                      // an empty row above the classroom
        for (const auto& line : seats) {
            int good = 0;
            for (int c = 0; c < cols; c++) {
                if (line[c] == '.') good |= 1 << c;
            }
            vector<int> next(1 << cols, -1);
            for (int row = 0; row < (1 << cols); row++) {
                if (row & ~good) continue;       // someone on a broken seat
                if (row & (row << 1)) continue;  // two students side by side
                for (int prev = 0; prev < (1 << cols); prev++) {
                    if (dp[prev] < 0) continue;
                    if ((row & (prev << 1)) || (row & (prev >> 1))) continue;  // diagonal
                    next[row] = max(next[row], dp[prev] + __builtin_popcount(row));
                }
            }
            dp = next;
        }
        return *max_element(dp.begin(), dp.end());
    }
};

int main() {
    Solution solution;
    vector<vector<char>> a = {{'.', '.', '.'}, {'.', '#', '.'}}, b = {{'#'}}, c = {{'.'}, {'.'}};
    assert(solution.maxStudents(a) == 4);  // the example
    assert(solution.maxStudents(b) == 0);  // no good seat
    assert(solution.maxStudents(c) == 2);  // one column: nobody can copy
    cout << "All tests passed\n";
}
```

**Complexity:** O(m * 4^n) time at most for m rows and n columns, plus O(m * n) to read the grid. O(2^n) space.

**Follow-up:** "The grid is 100 by 100." All conflicts join an even column with an odd column. So the graph of conflicting seats is bipartite (two sides, no conflict inside a side). The answer is the number of good seats minus a [maximum matching](../08-graphs/16-bipartite-matching.md), by Konig's theorem.

## Common pitfalls

1. **Operator order.** `mask & (1 << i) == 0` means `mask & ((1 << i) == 0)`, because `==` binds tighter than `&`. Write `(mask & (1 << i)) == 0`.
2. **Shifting an `int` too far.** `1 << 40` is undefined behaviour. Use `1LL << 40` or `1ULL << 40`, and `__builtin_popcountll` to count the bits.
3. **A submask loop that never ends.** With `sub >= 0` as the condition, `(0 - 1) & mask` gives `mask` again. Use `sub > 0`, and handle the empty set separately.
4. **A missing fact in the state.** `dp[mask]` is wrong for travelling salesman, because two paths over the same cities can end in different places. Use `dp[mask][last]`.
5. **Using unreached states.** `INT_MAX + cost` overflows. Skip a state that still holds the "not reached" value.

## Practice list

- [ ] [Matchsticks to Square](https://leetcode.com/problems/matchsticks-to-square/) (LeetCode 473, Medium): keep the length used on the current side for each mask.
- [ ] [Partition to K Equal Sum Subsets](https://leetcode.com/problems/partition-to-k-equal-sum-subsets/) (LeetCode 698, Medium): the same shape as P3.
- [ ] [Minimum XOR Sum of Two Arrays](https://leetcode.com/problems/minimum-xor-sum-of-two-arrays/) (LeetCode 1879, Hard): P1 directly.
- [ ] [Shortest Path Visiting All Nodes](https://leetcode.com/problems/shortest-path-visiting-all-nodes/) (LeetCode 847, Hard): BFS on the state (node, mask).
- [ ] [Find the Shortest Superstring](https://leetcode.com/problems/find-the-shortest-superstring/) (LeetCode 943, Hard): travelling salesman on overlaps, then rebuild the path.
- [ ] [Maximize Grid Happiness](https://leetcode.com/problems/maximize-grid-happiness/) (LeetCode 1659, Hard): broken profile with three choices per cell.

## Interview questions

<details>
<summary><strong>Q1. How do you know that a problem needs bitmask DP?</strong></summary>

One size is very small, usually at most about 20. I have to choose an order, an assignment or a grouping, so trying everything is factorial or worse. And the future depends only on which items are used, so many histories share one state.

</details>

<details>
<summary><strong>Q2. Why does iterating over all submasks of all masks cost 3^n?</strong></summary>

I count pairs of a mask and one of its submasks. Each of the n items is in neither, only in the mask, or in both. That gives three independent choices per item, so there are `3^n` pairs.

</details>

<details>
<summary><strong>Q3. Travelling salesman is NP-hard. What does the DP achieve?</strong></summary>

It is still exponential, O(n^2 * 2^n). But it is far below factorial, so n around 18 becomes practical. For much larger n, you need pruning or an approximate answer, see [NP-hard problems and approximation](../06-recursion-backtracking-greedy/09-np-hard-and-approximation.md).

</details>

<details>
<summary><strong>Q4. What is a broken profile, and why is it faster than trying whole rows?</strong></summary>

I fill a grid cell by cell and keep one bit per column along the border of the filled part. That border has a step in it, hence the name. The work is about rows times width times `2^width`, while trying every pair of row masks costs rows times `4^width`.

</details>
