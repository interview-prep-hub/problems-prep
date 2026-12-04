# DP State Design Tricks

> **Level:** Advanced · **Priority:** T2 · **Time:** 200 min · **Read first:** [DP from zero](01-dp-from-zero.md), [0/1 knapsack](04-zero-one-knapsack.md) · **Next:** [Palindromes and Manacher](../10-string-algorithms/01-palindromes-and-manacher.md)

Many hard DP problems are hard for one reason: the first state you think of does not work. It is too big, or it forgets something. This chapter gives names to the standard repairs, so that you can try them one by one in an interview.

## Quick revision

- A **state** is the set of values that names one subproblem, such as `(index, remaining capacity)`. A **transition** is the rule that builds one state from others.
- A state must be **enough**: two situations with the same state have the same possible futures.
- DP time is (number of states) times (work for each state).
- **Add a dimension** when a new rule depends on something the state forgets: run length, last choice, skips used.
- **Invert the DP** when one index is huge but the answer is small. `dp[index] = answer` becomes `dp[answer] = best index`.
- To read the answer as "the first budget whose largest size reaches `n`", a budget that solves a size must also solve every smaller size.
- **Egg drop:** `reach[m][e] = reach[m-1][e-1] + reach[m-1][e] + 1` is the most floors you can solve with `m` drops and `e` eggs.
- **Drop a dimension** when a formula of the other values gives it, such as `k = i + j`.
- **Best value per answer size:** for each length or count, keep only one value, the one that beats all others in every future.
- **Map instead of array** when the range of states is huge but only a few are ever reached.
- **Difference as state:** when only the gap between two totals matters, store the gap.
- **Insert one by one:** build a permutation by placing the values 1, 2, 3, ... into it.
- **Running sum:** if a transition adds a continuous range of old states, update the range sum instead of adding it again.
- When you update one array in place, choose the loop direction so that you read **old** values.

## How to recognize it

Ask these three questions. If all three answers are yes, use the moves in this chapter.

1. Does the problem look like DP: a best value or a count, over a chain of decisions where the same situation comes back?
2. Does your first state fail? Either it is too big for the limits, or it cannot tell which next moves are legal.
3. Can you say what the future really needs to know in a few small numbers?

Then match the way it fails to a move.

| What is wrong with your first state | Move | Section |
|---|---|---|
| Same state, but different moves are legal | Add a dimension | [2](#2-add-a-dimension-for-a-new-rule) |
| One index goes up to 10^9 or more, the answer is small | Invert the DP | [3](#3-invert-the-dp-swap-the-answer-and-a-state) |
| One index is always a formula of the others | Drop it | [4](#4-drop-a-dimension-that-another-value-implies) |
| Many candidates of the same size, and one beats the rest | Keep the best value for each size | [5](#5-keep-the-best-value-for-each-answer-size) |
| Huge table, few cells ever used | Map | [6](#6-compress-the-state-with-a-map) |
| Two totals matter only through their gap | Difference as state | [7](#7-three-smaller-moves) |
| Count arrangements of 1 to n by a property | Insert one by one | [7](#7-three-smaller-moves) |
| Each cell adds a continuous range of old cells | Running sum | [7](#7-three-smaller-moves) |

| Words in the problem | What they suggest |
|---|---|
| "k eggs", "fewest tries that always work" | Invert: how large a case can t tries solve? |
| weights up to 10^9, but small values | Swap weight and value |
| "minimum number of skips to arrive in time" | `(position, skips)` stores the earliest time |
| "no more than r times in a row" | Add the current run length |
| "you may use this at most k times" | Add the number of uses |
| "two paths", two walkers that move together | One coordinate is implied by the step number |
| "two groups of equal sum", "same height" | Difference as state |
| "permutations with exactly k ..." | Insert one by one |
| huge `n`, and each step halves or divides it | Memo in a map |

**Reading the limits helps.** Suppose one quantity is up to 10^13 and another is up to 1,000. The small one fits as an array index. The big one does not, so first try to make it the stored value. (A map key also works, but only if few of its values occur.)

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| The first state already fits the limits | [Plain DP](01-dp-from-zero.md) | A clever state only adds risk. |
| The states are fine, but a min or max over many old states is slow | [DP optimizations](15-dp-optimizations.md) | The transition is the problem, not the state. |
| `n` is about 20, and you must know **which** items are used | [Bitmask DP](12-bitmask-dp.md) | No short number can replace the set. |
| Count integers up to 10^18 with a rule on digits | [Digit DP](13-digit-dp.md) | It has its own standard state. |
| `n` is up to 10^18 with one fixed linear recurrence | [Matrix exponentiation](../11-math-geometry-games/05-matrix-exponentiation.md) | You jump over the positions. |
| "minimize the maximum", and a fixed limit is easy to check greedily | [Binary search on the answer](../04-sorting-searching/07-binary-search-on-answer.md) | No table is needed. |
| About 40 items with huge values | [Meet in the middle](../06-recursion-backtracking-greedy/08-meet-in-the-middle.md) | Almost every subset can give a new sum, so a map grows too big. |
| One simple local choice can be proved best | [Greedy](../06-recursion-backtracking-greedy/06-greedy-foundations.md) | There is no need to keep other choices. |

## 1. The idea in plain English

You finish a work shift and leave a note for the next person. A good note holds everything they need to continue. It holds nothing else, because a long note wastes time.

The DP state is that note. Test it with two questions.

1. **Is it enough?** Take two different pasts that give the same note. Can the next person do exactly the same things in both? If not, add something.
2. **Is it small?** Multiply the sizes of all parts. Then multiply by the work for each state. As a rough guide, about 10^8 simple steps is usually near the limit.

For example, `(road number, time of arrival)` is enough for a travel problem. With 1,000 roads and 10^13 possible times, it is not small. The rest of this chapter shows how to fix such a note.

```mermaid
flowchart TD
    A["Write the first state"] --> B{"Is it enough?"}
    B -- "no" --> C["Add a dimension"]
    C --> D{"Is it small?"}
    B -- "yes" --> D
    D -- "yes" --> E["Code it"]
    D -- "no" --> F{"Why is it big?"}
    F -- "an index is implied" --> G["Drop it"]
    F -- "huge index, small answer" --> H["Invert"]
    F -- "many candidates per size" --> I["Keep the best one"]
    F -- "few cells reached" --> J["Use a map"]
```

## 2. Add a dimension for a new rule

Count the ways to climb `n` stairs with steps of 1 or 2. The plain DP is `ways[i] = ways[i-1] + ways[i-2]`.

Now add a rule: **never take two 2-steps in a row.** The state "I am on stair `i`" is no longer enough. Whether you may take a 2-step depends on the last step. So the last step becomes part of the state:

- `one[i]`: ways to reach stair `i` where the last step was 1 (or there was no step yet).
- `two[i]`: ways to reach stair `i` where the last step was 2.

A 1-step may follow anything: `one[i] = one[i-1] + two[i-1]`. A 2-step may only follow a 1-step: `two[i] = one[i-2]`.

| i | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| `one[i]` | 1 | 1 | 1 | 2 | 3 |
| `two[i]` | 0 | 0 | 1 | 1 | 1 |
| total | 1 | 1 | 2 | 3 | 4 |

The 4 ways for `n = 4` are `1111`, `112`, `121` and `211`. The way `22` is gone.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Ways to climb n stairs (0 <= n <= 80) with steps 1 and 2, never two 2-steps in a row.
long long climbNoDoubleTwo(int n) {
    long long one = 1, two = 0;       // stair 0: nothing taken yet, so a 2-step is allowed
    long long oneBefore = 0;          // one[i - 2]; stair -1 does not exist
    for (int i = 1; i <= n; i++) {
        long long newOne = one + two;
        long long newTwo = oneBefore; // a 2-step must start where the last step was not 2
        oneBefore = one;
        one = newOne;
        two = newTwo;
    }
    return one + two;
}

int main() {
    assert(climbNoDoubleTwo(4) == 4);
    assert(climbNoDoubleTwo(0) == 1);  // the empty climb
    assert(climbNoDoubleTwo(2) == 2);  // "11" and "2"
    assert(climbNoDoubleTwo(5) == 6);  // 11111, 1112, 1121, 1211, 2111, 212
    cout << "All tests passed\n";
}
```

Common things to add:

| Rule in the problem | New part of the state |
|---|---|
| "not the same as the previous one" | the previous choice |
| "at most r in a row" | the previous choice and its run length |
| "at most k times in total" | how many times you have used it |
| "alternate between up and down" | which direction comes next |

Add only what the rule needs. For "no two 2-steps in a row" one yes or no value is enough. The whole history of steps would be correct but far too big.

## 3. Invert the DP: swap the answer and a state

**To invert** a DP means that a state index and the stored value change places.

Take the **egg drop** puzzle. A building has `n` floors. There is a hidden floor `f`, from 0 to `n`. An egg dropped above `f` breaks. An egg dropped at `f` or below survives, and you can use it again. You must find `f` for sure, with as few drops as possible in the worst case.

With 2 eggs, here are both views:

```text
Normal view:    floors n          0  1  2  3  4  5  6
                fewest drops      0  1  2  2  3  3  3

Inverted view:  drops m           0  1  2  3
                most floors       0  1  3  6
```

The second table is much shorter and holds the same facts. For 5 floors, find the first `m` whose "most floors" is at least 5. It is `m = 3`.

**When is this allowed?** There are two forms.

**Form 1: largest size for each budget** (egg drop). You want the smallest budget `m` that solves size `n`. Let `most(m)` be the largest size that `m` solves. You need this property: if `m` solves size `n`, it also solves every smaller size. Then both directions hold:

- If `m` solves size `n`, then `most(m) >= n`, because `most(m)` is the largest such size.
- If `most(m) >= n`, then `m` solves `n`, because `n` is not larger than a size it solves.

So the answer is the smallest `m` with `most(m) >= n`.

**Form 2: best cost for each exact answer.** In knapsack with huge weights, store `light[v]`, the least weight that gives value exactly `v`. The answer is the largest `v` with `light[v] <= capacity`. You check every `v`, so you do not need the property above. You need that the least weight is always the best one to keep, which is the idea of [section 5](#5-keep-the-best-value-for-each-answer-size).

| First state, too big or too slow | Inverted state | Form |
|---|---|---|
| fewest drops for `(eggs, floors)` | most floors for `(drops, eggs)` | 1 |
| best value for `(items, weight)`, huge weights | least weight for `(items, value)` | 2 |
| fewest skips for `(roads, time)`, huge times | earliest time for `(roads, skips)` | 2 |
| best length for `(index, last value)` | best last value for each length | 2 |

The knapsack row is solved in [0/1 knapsack](04-zero-one-knapsack.md). The other three rows appear below.

## 4. Drop a dimension that another value implies

If one part of the state is always a formula of the other parts, it is not really part of the state. Do not store it.

**Interleaving two strings.** Can `s3 = "acbd"` be made by merging `s1 = "ab"` and `s2 = "cd"`, keeping the order inside each? A first state is `(i, j, k)`: how many characters of `s1`, `s2` and `s3` you have used. But every character of `s3` comes from `s1` or `s2`. So `k = i + j` always. The table `(i, j)` is enough: 9 cells here instead of 45. The full problem is in [LCS and edit distance](07-lcs-and-edit-distance.md).

**Two walkers.** Two people start at the top left of an `n x n` grid. Each step, both move right or down. A first state is `(r1, c1, r2, c2)`, which has `n^4` cells. After `t` steps, `r + c = t` for each walker. So `c1 = t - r1` and `c2 = t - r2`. The state `(t, r1, r2)` has about `2 * n^3` cells. [Grid DP](03-grid-dp.md) uses this.

How to find such a dimension: write down an equation that is true after every move, such as "items used = taken + skipped". If the equation lets you compute one variable, remove that variable.

A related but different saving: if row `i` reads only row `i - 1`, keep only one or two rows. This saves **memory**, not time, because every state is still computed.

## 5. Keep the best value for each answer size

Sometimes many partial answers have the same size, and one of them is at least as good as all others in every future. Keep only that one.

**Longest increasing subsequence.** (A **subsequence** keeps the order but may skip elements.) For each length, keep the **smallest last value** that any increasing subsequence of that length can have. A smaller last value accepts every next element that a larger one accepts.

For `nums = [3, 1, 4, 2]`, `tail[L]` is that value for length `L`:

| Read | tail[1] | tail[2] | Why |
|---|---|---|---|
| 3 | 3 | none | `[3]` |
| 1 | 1 | none | `[1]` ends lower than `[3]` |
| 4 | 1 | 4 | `[1, 4]` |
| 2 | 1 | 2 | `[1, 2]` ends lower than `[1, 4]` |

The longest length is 2. The values in `tail` always increase, so you can binary search them. See [longest increasing subsequence](06-longest-increasing-subsequence.md).

**The test you must pass.** Take two partial answers A and B of the same size. A's stored value is at least as good as B's. Then every move that is possible after B must be possible after A, with a result at least as good. We say A **dominates** B.

**When it fails.** In "longest arithmetic subsequence", the next element depends on the last value **and** the common difference. A subsequence with a smaller last value but another difference does not dominate. One number for each length loses answers.

## 6. Compress the state with a map

An array needs one cell for every **possible** state. A map needs one entry for every **reached** state. Use a map when the second number is much smaller.

Count the subsets of `[1000000, 3000000, 4000000]` with sum `4000000`. An array indexed by sum needs 4,000,001 cells. Only a few sums really occur:

```text
start            {0:1}
add 1000000      {0:1, 1000000:1}
add 3000000      {0:1, 1000000:1, 3000000:1, 4000000:1}
add 4000000      {0:1, 1000000:1, 3000000:1, 4000000:2}      (larger sums are dropped)
```

Each entry is `sum:number of subsets`. The answer is 2.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// All numbers must be positive, and there are at most 60 of them, so a count fits in long long.
long long countSubsets(const vector<long long>& nums, long long target) {
    unordered_map<long long, long long> ways = {{0, 1}};  // reached sum -> number of subsets
    for (long long x : nums) {
        unordered_map<long long, long long> updated = ways;  // the subsets that skip x
        for (const auto& [sum, count] : ways) {
            // Numbers are positive, so a sum above target can never come back down.
            if (x <= target - sum) updated[sum + x] += count;  // written so that nothing overflows
        }
        ways = move(updated);
    }
    auto found = ways.find(target);
    return found == ways.end() ? 0 : found->second;
}

int main() {
    assert(countSubsets({1000000, 3000000, 4000000}, 4000000) == 2);
    assert(countSubsets({}, 0) == 1);                // the empty subset
    assert(countSubsets({7, 9}, 8) == 0);            // not reachable
    assert(countSubsets({5, 5, 5}, 10) == 3);        // equal values, different positions
    assert(countSubsets({1000000000000, 2000000000000, 3000000000000}, 3000000000000) == 2);
    cout << "All tests passed\n";
}
```

With `S` stored sums, this takes O(n * S) time on average, because hash map operations are O(1) on average (O(S) in the worst case). It uses O(S) space. `S` is at most the smaller of `2^n` and `target + 1`.

The same idea works top down: memoize a recursive function in an `unordered_map`. It fits when `n` is huge but the calls only visit values such as `n / 2`, `n / 3` and their halves and thirds. For a state with two parts, use `map<pair<int, int>, int>`, or pack both into one `long long` key.

A map does not help when the states are dense. Then it holds almost as many entries as the array, and each one costs more time and memory.

## 7. Three smaller moves

### A difference as the state

**What it is:** you build two groups, and only the gap between their totals decides what can happen next. So you store the gap, not both totals.

**Tiny example:** from rods `[1, 2, 3]`, build two supports of equal height. Each rod joins one support or neither. Let `best[d]` be the largest height of the **shorter** support when the gap is `d`. It starts with only `best[0] = 0`. After all three rods, `best[0] = 3`, because `{1, 2}` and `{3}` are both 3 high.

**One rod of length `x`, from gap `d`:** skip it (nothing changes), put it on the taller support (the gap becomes `d + x`, the shorter height stays), or put it on the shorter one (the gap becomes `|d - x|`, the shorter height grows by `min(d, x)`).

**Why one value is enough:** with the same gap, a taller pair can copy every later move and stays taller.

**When it applies:** "two groups with equal sum", "smallest difference". [0/1 knapsack](04-zero-one-knapsack.md) solves Tallest Billboard this way.

### Insert numbers one by one to count permutations

**What it is:** a permutation of `1..m` is those numbers in some order. Build it by inserting `m` into a permutation of `1..m-1`. The new value is the largest, so its effect depends only on **where** you put it.

**Tiny example:** an **inversion** is a pair where a larger value stands before a smaller one. Take `2 1`, which has 1 inversion. Insert 3:

```text
3 2 1    two smaller values after 3    1 + 2 = 3 inversions
2 3 1    one smaller value after 3     1 + 1 = 2 inversions
2 1 3    none after 3                  1 + 0 = 1 inversion
```

So inserting `m` adds 0, 1, ..., `m-1` inversions, once each, whatever the old permutation looks like. The state is only `(m, inversions)`:

`row_m[k] = row_(m-1)[k] + row_(m-1)[k-1] + ... + row_(m-1)[k-m+1]`

Here `row_m[k]` counts the permutations of `1..m` with `k` inversions. A cell with a negative index counts as 0.

**When it applies:** "count permutations of `1..n`" with a property that you can update from the insert position. [Counting and probability DP](14-counting-and-probability-dp.md) applies it to LeetCode problems.

### Speed up a transition with a running sum

**What it is:** each new cell above is the sum of `m` old cells in a row. Neighbouring cells share almost all of them. Keep a window sum: add the value that enters and subtract the value that leaves.

**Tiny example:** from `row_3 = [1, 2, 2, 1]` with `m = 4`. At step `k`, `row_3[k]` enters the window and `row_3[k - 4]` leaves it. A cell outside the row is 0.

| k | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| enters | 1 | 2 | 2 | 1 | 0 | 0 | 0 |
| leaves | 0 | 0 | 0 | 0 | 1 | 2 | 2 |
| `row_4[k]` | 1 | 3 | 5 | 6 | 5 | 3 | 1 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// result[k] = permutations of 1..n with exactly k inversions, modulo 1e9+7. n >= 1, maxK >= 0.
vector<long long> inversionRow(int n, int maxK) {
    const long long MOD = 1000000007;
    vector<long long> row(maxK + 1, 0);
    row[0] = 1;  // the only permutation of one value
    for (int m = 2; m <= n; m++) {
        vector<long long> updated(maxK + 1);
        long long window = 0;  // row[k - m + 1] + ... + row[k]
        for (int k = 0; k <= maxK; k++) {
            window += row[k];
            if (k >= m) window -= row[k - m];
            window = (window + MOD) % MOD;  // the subtraction can go below zero after a modulo
            updated[k] = window;
        }
        row = move(updated);
    }
    return row;
}

int main() {
    assert((inversionRow(4, 6) == vector<long long>{1, 3, 5, 6, 5, 3, 1}));
    assert((inversionRow(1, 2) == vector<long long>{1, 0, 0}));
    assert((inversionRow(3, 5) == vector<long long>{1, 2, 2, 1, 0, 0}));  // k past the maximum
    for (int n = 1; n <= 6; n++) {  // compare with trying every permutation
        vector<int> p(n);
        iota(p.begin(), p.end(), 1);
        vector<long long> counted(16, 0);
        do {
            int inversions = 0;
            for (int i = 0; i < n; i++)
                for (int j = i + 1; j < n; j++) inversions += p[i] > p[j];
            counted[inversions]++;
        } while (next_permutation(p.begin(), p.end()));
        assert(inversionRow(n, 15) == counted);
    }
    cout << "All tests passed\n";
}
```

The time falls from O(n^2 * maxK) to O(n * maxK). More ways to speed up a transition are in [DP optimizations](15-dp-optimizations.md).

## 8. Solved problems

### P1. Egg Drop With 2 Eggs and N Floors ([LeetCode 1884](https://leetcode.com/problems/egg-drop-with-2-eggs-and-n-floors/), Medium)

**Problem:** You have 2 identical eggs and a building with `n` floors (`1 <= n <= 1000`). Using the egg drop rules from [section 3](#3-invert-the-dp-swap-the-answer-and-a-state), find the fewest drops that always reveal the hidden floor `f`.

**Example:** `n = 10` gives `4`. Also `n = 2` gives `2`, and `n = 100` gives `14`.

**Pattern:** 1D DP

**How to recognize it:** "Minimum number of moves" to find something "with certainty" means the best strategy in the worst case. An egg is a resource that you can lose, so plain binary search is not allowed.

**Brute force:** The normal DP: `drops[n] = min over first floor x of 1 + max(x - 1, drops[n - x])`. If the egg breaks, the last egg must walk up through `x - 1` floors. Otherwise 2 eggs face `n - x` floors. This is O(n^2). It passes for `n = 1000`, but there is a far shorter way.

**Key idea:** Invert it. Let `most(m)` be the most floors you can solve with `m` drops and 2 eggs.

- The first drop cannot be above floor `m`. If the egg broke at floor `x` above `m`, you would need `x - 1` more drops, and only `m - 1` remain.
- If it survives, `m - 1` drops and 2 eggs remain, so at most `most(m - 1)` floors above can be solved.
- So `most(m) <= m + most(m - 1)`. Dropping first at floor `m` reaches this bound.

So `most(m) = 1 + 2 + ... + m`. The answer is the first `m` where this sum is at least `n`.

**Dry run:** `n = 10`.

| m | Floors added | Floors covered | Enough? |
|---|---|---|---|
| 1 | 1 | 1 | no |
| 2 | 2 | 3 | no |
| 3 | 3 | 6 | no |
| 4 | 4 | 10 | yes |

The strategy drops the first egg at floors 4, then 7, then 9, then 10. If it breaks, the second egg walks up from the last safe floor. Every path uses at most 4 drops.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int twoEggDrop(int n) {
        int moves = 0, covered = 0;
        while (covered < n) {
            moves++;
            covered += moves;  // one more drop adds this many floors to what we can solve
        }
        return moves;
    }
};

// The normal O(n^2) DP, kept as a model to test against.
vector<int> normalDp(int n) {
    vector<int> drops(n + 1, 0);
    for (int floors = 1; floors <= n; floors++) {
        drops[floors] = floors;  // walking up one floor at a time always works
        for (int x = 1; x <= floors; x++)
            drops[floors] = min(drops[floors], 1 + max(x - 1, drops[floors - x]));
    }
    return drops;
}

int main() {
    Solution solution;
    assert(solution.twoEggDrop(10) == 4);
    assert(solution.twoEggDrop(2) == 2);
    assert(solution.twoEggDrop(100) == 14);   // 91 floors with 13 drops, 105 with 14
    assert(solution.twoEggDrop(1) == 1);      // smallest building
    assert(solution.twoEggDrop(11) == 5);     // one floor past 1 + 2 + 3 + 4
    assert(solution.twoEggDrop(1000) == 45);  // 990 floors with 44 drops, 1035 with 45
    vector<int> model = normalDp(1000);
    for (int n = 1; n <= 1000; n++) assert(solution.twoEggDrop(n) == model[n]);
    cout << "All tests passed\n";
}
```

**Complexity:** O(sqrt(n)) time, because the sum of `m` terms grows like `m^2 / 2`. O(1) space.

**Edge cases:** `n = 1`; `n` exactly on a sum such as 10, and one above it such as 11.

**Follow-up:** "Which floors do you drop from?" Go up by `m`, then `m - 1`, then `m - 2`, and stop at `n`. "What about `k` eggs?" That is [P4](#p4-super-egg-drop-leetcode-887-hard).

### P2. Dice Roll Simulation ([LeetCode 1223](https://leetcode.com/problems/dice-roll-simulation/), Hard)

**Problem:** Count the sequences of exactly `n` die rolls (`1 <= n <= 5000`) where face `i` never appears more than `rollMax[i]` times in a row (`1 <= rollMax[i] <= 15`). Return the count modulo 10^9 + 7.

**Example:** `n = 2`, `rollMax = [1,1,2,2,2,3]` gives `34`: of 36 pairs, `11` and `22` are not allowed. For `n = 3` the answer is `191`.

**Pattern:** Counting DP

**How to recognize it:** "Count sequences" with a rule on **consecutive** equal items. The number of sequences of length `i` cannot tell you whether face 1 may come next. That depends on how the sequence ends.

**Brute force:** Generate all 6^n sequences and check each. That is O(n * 6^n) time.

**Key idea:** Add dimensions: the last face and the length of its final run. `ways[f][r]` counts good sequences that end in exactly `r` copies of face `f`. To add one roll:

- Another face `g` starts a new run: `new[g][1]` = all sequences that do not end in `g`.
- The same face extends the run: `new[f][r+1] = ways[f][r]`, only while `r + 1 <= rollMax[f]`.

**Dry run:** `rollMax = [1,1,2,2,2,3]`. Each list shows `ways[f][1..rollMax[f]]`.

| Length | Faces 1 and 2, each | Faces 3, 4, 5, each | Face 6 | Total |
|---|---|---|---|---|
| 1 | [1] | [1, 0] | [1, 0, 0] | 6 |
| 2 | [5] | [5, 1] | [5, 1, 0] | 5*2 + 6*3 + 6 = 34 |
| 3 | [29] | [28, 5] | [28, 5, 1] | 29*2 + 33*3 + 34 = 191 |

At length 3, face 3 has 6 old sequences ending in it. So its new run of 1 is `34 - 6 = 28`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int dieSimulator(int n, vector<int>& rollMax) {
        const long long MOD = 1000000007;
        vector<vector<long long>> ways(6);  // ways[f][r]: ends in exactly r copies of face f
        for (int f = 0; f < 6; f++) {
            ways[f].assign(rollMax[f] + 1, 0);
            ways[f][1] = 1;  // the sequence of length 1
        }
        for (int length = 2; length <= n; length++) {
            long long total = 0;
            long long endsWith[6] = {};
            for (int f = 0; f < 6; f++) {
                for (long long w : ways[f]) endsWith[f] = (endsWith[f] + w) % MOD;
                total = (total + endsWith[f]) % MOD;
            }
            for (int f = 0; f < 6; f++) {
                // Longest run first, so that each cell reads a value that is still old.
                for (int r = rollMax[f]; r >= 2; r--) ways[f][r] = ways[f][r - 1];
                ways[f][1] = (total - endsWith[f] + MOD) % MOD;  // came from another face
            }
        }
        long long answer = 0;
        for (const auto& face : ways)
            for (long long w : face) answer = (answer + w) % MOD;
        return (int)answer;
    }
};

int main() {
    Solution solution;
    vector<int> example = {1, 1, 2, 2, 2, 3};
    assert(solution.dieSimulator(2, example) == 34);
    assert(solution.dieSimulator(3, example) == 191);
    assert(solution.dieSimulator(1, example) == 6);  // no run can be too long yet
    vector<int> other = {1, 1, 1, 2, 2, 3};
    assert(solution.dieSimulator(3, other) == 181);
    vector<int> ones = {1, 1, 1, 1, 1, 1};
    assert(solution.dieSimulator(4, ones) == 750);   // 6 * 5 * 5 * 5
    vector<int> loose = {15, 15, 15, 15, 15, 15};
    assert(solution.dieSimulator(10, loose) == 60466176);  // 6^10, the rule never applies
    cout << "All tests passed\n";
}
```

**Complexity:** with `M` the largest limit, O(n * 6 * M) time, because each length visits at most 6 * M cells. O(6 * M) space.

**Edge cases:** `n = 1`; every limit equal to 1; the modulo subtraction, which needs `+ MOD`.

**Follow-up:** "Can you remove the run length from the state?" Yes. Let `ending[len][f]` count good sequences of length `len` that end in `f`. First append `f` to **every** good sequence of length `len - 1`. Then subtract the bad results. A bad one ends in exactly `rollMax[f] + 1` copies of `f`. What stands before that run is a good sequence of length `p = len - 1 - rollMax[f]` that does not end in `f`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int countRolls(int n, const vector<int>& rollMax) {
    const long long MOD = 1000000007;
    vector<array<long long, 6>> ending(n + 1);  // value-initialized, so all zeros
    vector<long long> total(n + 1, 0);
    total[0] = 1;  // the empty sequence
    for (int len = 1; len <= n; len++) {
        for (int f = 0; f < 6; f++) {
            long long ways = total[len - 1];
            int p = len - 1 - rollMax[f];
            if (p == 0) ways -= 1;                        // the whole sequence is one long run
            if (p > 0) ways -= total[p] - ending[p][f];   // the prefix must not end in f
            ending[len][f] = (ways % MOD + MOD) % MOD;
            total[len] = (total[len] + ending[len][f]) % MOD;
        }
    }
    return (int)total[n];
}

int main() {
    assert(countRolls(2, {1, 1, 2, 2, 2, 3}) == 34);
    assert(countRolls(3, {1, 1, 2, 2, 2, 3}) == 191);
    assert(countRolls(3, {1, 1, 1, 2, 2, 3}) == 181);
    assert(countRolls(1, {1, 1, 1, 1, 1, 1}) == 6);
    assert(countRolls(4, {1, 1, 1, 1, 1, 1}) == 750);
    cout << "All tests passed\n";
}
```

This takes O(6 * n) time and O(6 * n) space. One subtraction replaces a sum over all run lengths.

### P3. Minimum Skips to Arrive at Meeting On Time ([LeetCode 1883](https://leetcode.com/problems/minimum-skips-to-arrive-at-meeting-on-time/), Hard)

**Problem:** You drive along `n` roads of lengths `dist[i]` at a fixed `speed`, and you have `hoursBefore` hours. After each road except the last, you wait until the next whole hour, unless you **skip** that rest. Return the fewest skips that get you there in time, or `-1`. Here `n <= 1000`, `dist[i] <= 10^5`, `speed <= 10^6` and `hoursBefore <= 10^7`.

**Example:** `dist = [1,3,2]`, `speed = 4`, `hoursBefore = 2` gives `1`. With no skip you arrive after 2.5 hours. Skipping the first rest gives 1.5 hours.

**Pattern:** 0/1 knapsack

**How to recognize it:** "Minimum number of skips" is a small count, at most `n - 1`. Each road is a yes or no choice. The arrival time is huge and has fractions, so it is a bad index.

**Brute force:** Try every set of skipped rests. That is O(n * 2^n) time.

**Key idea:** Invert. Do not ask "what is the fewest skips for this time?". Store `best[s]`, the **earliest time** after the roads so far with exactly `s` skips. Keeping only the earliest is safe: leaving earlier never makes you arrive later, even after rounding up.

Avoid fractions: measure time in units of `1 / speed` hours. Then a road takes `dist[i]` units, one hour is `speed` units, and a rest means "round up to a multiple of `speed`".

For each road except the last:

- Rest: `best[s]` becomes `best[s] + dist[i]`, rounded up.
- Skip: `best[s]` may come from `best[s-1] + dist[i]`.

**Dry run:** on the example. The limit is `2 * 4 = 8` units. A dash means not possible.

| After | best[0] | best[1] | best[2] |
|---|---|---|---|
| start | 0 | - | - |
| road of 1 | 4 | 1 | - |
| road of 3 | 8 | 4 | 4 |
| last road of 2, arrival | 10 | 6 | 6 |

The first arrival that is at most 8 is in column 1, so the answer is 1.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minSkips(vector<int>& dist, int speed, int hoursBefore) {
        int n = dist.size();
        long long limit = (long long)hoursBefore * speed;  // up to 10^13
        vector<long long> best(n, LLONG_MAX / 4);          // best[s]: earliest time with s skips
        best[0] = 0;
        for (int i = 0; i + 1 < n; i++) {
            // High s first: best[s - 1] must still be the value from before this road.
            for (int s = i + 1; s >= 0; s--) {
                long long rested = (best[s] + dist[i] + speed - 1) / speed * speed;
                if (s > 0) rested = min(rested, best[s - 1] + dist[i]);  // or skip the rest
                best[s] = rested;
            }
        }
        for (int s = 0; s < n; s++)
            if (best[s] + dist[n - 1] <= limit) return s;  // no rest after the last road
        return -1;
    }
};

int main() {
    Solution solution;
    vector<int> example = {1, 3, 2};
    assert(solution.minSkips(example, 4, 2) == 1);
    vector<int> longer = {7, 3, 5, 5};
    assert(solution.minSkips(longer, 2, 10) == 2);
    assert(solution.minSkips(longer, 1, 10) == -1);  // 20 km at 1 km/h cannot fit
    vector<int> single = {5};
    assert(solution.minSkips(single, 5, 1) == 0);    // no rests at all
    assert(solution.minSkips(single, 4, 1) == -1);
    vector<int> exact = {4, 4};
    assert(solution.minSkips(exact, 4, 2) == 0);     // an exact hour needs no waiting
    vector<int> thirds = {1, 1, 1};
    assert(solution.minSkips(thirds, 3, 1) == 2);    // both rests must go
    vector<int> huge = {100000, 100000};
    assert(solution.minSkips(huge, 1000000, 10000000) == 0);  // the limit needs long long
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time, for `n` roads times up to `n` skip counts. O(n) space.

**Edge cases:** one road; a road that ends exactly on an hour; the answer `-1`; `hoursBefore * speed`, which does not fit in `int`.

**Follow-up:** "Why not use `double`?" Fractions such as 1/3 are not stored exactly. A sum that should be a whole number can land just above it, and rounding up then adds a full hour. Whole units avoid this.

### P4. Super Egg Drop ([LeetCode 887](https://leetcode.com/problems/super-egg-drop/), Hard)

**Problem:** The egg drop puzzle with `k` eggs and `n` floors (`1 <= k <= 100`, `1 <= n <= 10^4`). Return the fewest drops that always reveal the hidden floor.

**Example:** `k = 3`, `n = 14` gives `4`. Also `k = 1`, `n = 2` gives `2`, and `k = 2`, `n = 6` gives `3`.

**Pattern:** DP optimization

**How to recognize it:** "Minimum moves with certainty" with a limited number of eggs. The first state `(eggs, floors)` also needs a loop over the drop floor, which is too slow. The answer (drops) is small, so it can become an index.

**Brute force:** `drops[e][n] = 1 + min over x of max(drops[e-1][x-1], drops[e][n-x])`. This is O(k * n^2), which is billions of steps at the limits. Binary search on `x` gives O(k * n log n), because one branch rises with `x` and the other falls. That passes, but inverting is simpler and faster.

**Key idea:** Let `reach[m][e]` be the most floors you can solve with `m` drops and `e` eggs. Make one drop at some floor.

- It **breaks:** you have `m - 1` drops and `e - 1` eggs for the floors below. So at most `reach[m-1][e-1]` floors can be below.
- It **survives:** you have `m - 1` drops and `e` eggs for the floors above. So at most `reach[m-1][e]` floors can be above.

With the tested floor, `reach[m][e] = reach[m-1][e-1] + reach[m-1][e] + 1`. You cannot do more, because either side would be too large for what is left. You can reach it by dropping at floor `reach[m-1][e-1] + 1`. With 0 drops or 0 eggs, the reach is 0. The answer is the first `m` with `reach[m][k] >= n`.

Row `m` reads only row `m - 1`, so one array over the eggs is enough.

**Dry run:** `k = 3`, `n = 14`.

| m | reach with 1 egg | with 2 eggs | with 3 eggs |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 1 | 1 | 1 | 1 |
| 2 | 2 | 3 | 3 |
| 3 | 3 | 6 | 7 |
| 4 | 4 | 10 | 14 |

For example, `reach[4][3] = 6 + 7 + 1 = 14`. This is the first row where 3 eggs cover 14 floors, so the answer is 4.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int superEggDrop(int k, int n) {
        vector<int> reach(k + 1, 0);  // reach[e]: most floors with `moves` drops and e eggs
        int moves = 0;
        while (reach[k] < n) {
            moves++;
            // More eggs first: reach[e - 1] must still belong to the previous number of drops.
            for (int e = k; e >= 1; e--) reach[e] += reach[e - 1] + 1;
        }
        return moves;
    }
};

// The normal O(k * n^2) DP, kept as a model to test against.
int normalDp(int k, int n) {
    vector<int> previous(n + 1);
    iota(previous.begin(), previous.end(), 0);  // one egg: walk up floor by floor
    for (int e = 2; e <= k; e++) {
        vector<int> current(n + 1, 0);
        for (int floors = 1; floors <= n; floors++) {
            current[floors] = floors;
            for (int x = 1; x <= floors; x++)
                current[floors] = min(current[floors], 1 + max(previous[x - 1], current[floors - x]));
        }
        previous = current;
    }
    return previous[n];
}

int main() {
    Solution solution;
    assert(solution.superEggDrop(3, 14) == 4);
    assert(solution.superEggDrop(1, 2) == 2);
    assert(solution.superEggDrop(2, 6) == 3);
    assert(solution.superEggDrop(1, 10000) == 10000);  // one egg: no risk is possible
    assert(solution.superEggDrop(100, 10000) == 14);   // 2^13 - 1 < 10000 <= 2^14 - 1
    assert(solution.superEggDrop(5, 1) == 1);          // more eggs than needed
    for (int k = 1; k <= 5; k++)
        for (int n = 1; n <= 60; n++) assert(solution.superEggDrop(k, n) == normalDp(k, n));
    cout << "All tests passed\n";
}
```

**Complexity:** O(k * m) time, where `m` is the answer and `m <= n`. With one egg, `m = n`. With two or more eggs and `n = 10^4`, `m` is at most 141. O(k) space.

**Edge cases:** `k = 1`; `n = 1`; many more eggs than needed, where the answer is the plain binary search count.

**Follow-up:** "What if `n` is up to 10^18?" The loop is too long for small `k`. The recurrence has a direct formula: `reach[m][k] = C(m,1) + C(m,2) + ... + C(m,k)`, where `C(m,i)` counts the ways to choose `i` of `m` things. It fits the recurrence because `C(m,i) = C(m-1,i-1) + C(m-1,i)`. Build each term as `C(m,i) = C(m,i-1) * (m-i+1) / i`. Binary search on `m`, and stop adding terms once the sum reaches `n`. Multiply in a 128-bit type, so that a term does not overflow.

## Common pitfalls

1. **A state that forgets something.** `ways[i]` alone for "no two 2-steps in a row" still counts `22`. Two different pasts share one state but allow different moves. Add the missing fact.

2. **Adding the whole history.** The set or list of all past choices is enough, but huge. Ask what the rule really reads. For a run limit, it is only the last value and the run length.

3. **Using "largest size per budget" without checking it.** It works only if solving a size also solves every smaller size. With coins of 5 only, one coin pays exactly 5 but cannot pay exactly 4.

4. **Keeping one best value when two things matter.** If a candidate with a worse value can still win later, you may not drop it. Check dominance, or add the second thing to the state.

5. **Updating one array in the wrong direction.** In P3 and P4, `best[s]` and `reach[e]` read the cell one to the left. If you loop upward, that cell is already new, so the same road or the same drop is counted twice. Loop downward.

6. **Fractions in a DP that rounds up.** In P3, add distances as whole numbers and compare with `hoursBefore * speed` in `long long`.

7. **Reading a memo map with `[]`.** `memo[x]` inserts `x` with value 0 if it is missing. Then "not computed" looks like "answer 0". Use `find` or `count`.

## Practice list

- [ ] [Integer Replacement](https://leetcode.com/problems/integer-replacement/) (LeetCode 397, Medium): few values are reached, so memo them in a map.
- [ ] [Length of Longest Fibonacci Subsequence](https://leetcode.com/problems/length-of-longest-fibonacci-subsequence/) (LeetCode 873, Medium): one last value is not enough, so the state is the last two elements.
- [ ] [Minimum Number of Days to Eat N Oranges](https://leetcode.com/problems/minimum-number-of-days-to-eat-n-oranges/) (LeetCode 1553, Hard): eat single oranges only to reach a multiple of 2 or 3, and memo in a map.
- [ ] [Minimum Swaps To Make Sequences Increasing](https://leetcode.com/problems/minimum-swaps-to-make-sequences-increasing/) (LeetCode 801, Hard): add one yes or no value, whether this position was swapped.
- [ ] [Frog Jump](https://leetcode.com/problems/frog-jump/) (LeetCode 403, Hard): the state is the stone and the last jump length; store the jumps in a set for each stone.
- [ ] [Number of Ways to Stay in the Same Place After Some Steps](https://leetcode.com/problems/number-of-ways-to-stay-in-the-same-place-after-some-steps/) (LeetCode 1269, Hard): positions that are too far to return from never need a cell.
- [ ] [Count All Possible Routes](https://leetcode.com/problems/count-all-possible-routes/) (LeetCode 1575, Hard): add the remaining fuel to the city.
- [ ] [Number of Music Playlists](https://leetcode.com/problems/number-of-music-playlists/) (LeetCode 920, Hard): state is (length, different songs used).
- [ ] [Number of Distinct Roll Sequences](https://leetcode.com/problems/number-of-distinct-roll-sequences/) (LeetCode 2318, Hard): the rule looks two rolls back, so keep the last two.
- [ ] [Paint House III](https://leetcode.com/problems/paint-house-iii/) (LeetCode 1473, Hard): add the number of neighbourhoods built so far.
- [ ] [Count the Number of Inversions](https://leetcode.com/problems/count-the-number-of-inversions/) (LeetCode 3193, Hard): grow the prefix instead of inserting the largest value. The rank of the new last element among `i + 1` elements adds 0 to `i` inversions. Use a running sum, and force the required counts.
- [ ] [Build Array Where You Can Find The Maximum Exactly K Comparisons](https://leetcode.com/problems/build-array-where-you-can-find-the-maximum-exactly-k-comparisons/) (LeetCode 1420, Hard): state is (length, maximum, comparisons), then add a running sum.

## Interview questions

<details>
<summary><strong>Q1. How do you decide what belongs in a DP state?</strong></summary>

I ask what the future needs to know. If two different pasts give the same state, they must allow the same next moves with the same effects. Anything the future never reads stays out. Then I multiply the sizes of the parts to check that the table fits the limits.

</details>

<details>
<summary><strong>Q2. Your table is indexed by time, and time can be 10^13. What do you do?</strong></summary>

I look for a small quantity, often the answer or a count such as skips used. I make that the index and store the time as the value. I may keep only the earliest time because leaving earlier is never worse. The answer is the smallest count whose time is within the limit.

</details>

<details>
<summary><strong>Q3. Why is reach(m, e) = reach(m-1, e-1) + reach(m-1, e) + 1 the maximum, not just one strategy?</strong></summary>

Every strategy starts with one drop at some floor. The floors below must be solved with m-1 drops and e-1 eggs, so there are at most reach(m-1, e-1) of them. The floors above get m-1 drops and e eggs, so there are at most reach(m-1, e). Dropping at floor reach(m-1, e-1) + 1 achieves both bounds at once.

</details>

<details>
<summary><strong>Q4. When can you keep only one value for each answer size?</strong></summary>

When that value dominates the others: whatever a rejected candidate can do later, the kept one can do at least as well. In the increasing subsequence problem, a smaller last value accepts every element a larger one accepts. If the future depends on two properties, such as last value and difference, one number is usually not enough.

</details>

<details>
<summary><strong>Q5. When would you use a hash map instead of an array for DP?</strong></summary>

When the range of states is huge but only a small part is reached, for example subset sums of a few very large numbers. A map costs memory only for reached states, and its operations are O(1) on average. If most cells get used, an array is better. It has lower constant costs and no bad worst case.

</details>
