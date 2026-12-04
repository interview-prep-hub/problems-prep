# Unbounded Knapsack

> **Level:** Intermediate · **Priority:** T1 · **Time:** 210 min · **Read first:** [0/1 knapsack](04-zero-one-knapsack.md), [1D DP](02-one-dimensional-dp.md) · **Next:** [Longest increasing subsequence](06-longest-increasing-subsequence.md)

In an unbounded knapsack problem you have a few kinds of items, and you may use each kind as many times as you like. Coin change, rod cutting and many "number of ways to reach a total" problems are this pattern. The code is two short loops, so the hard part is choosing the loop order and explaining it.

## Quick revision

- **Unbounded knapsack:** each item kind has unlimited copies. Fill a capacity or a target total.
- **State:** `dp[j]` is the answer for capacity (or total) exactly or at most `j`.
- **2D transition:** `dp[i][j] = max(dp[i-1][j], dp[i][j-w] + v)`. The second term reads row `i`, not row `i - 1`.
- **1D loop:** items outside, and `j` going **up** from `w`. `dp[j - w]` may already contain this item, and that is what you want.
- **Backward** gives 0/1 knapsack. **Forward** gives unbounded knapsack.
- **Max, min, yes or no:** either loop nesting is correct.
- **Counting combinations** (1+2 and 2+1 are one way): **items outside**, total inside.
- **Counting sequences** (1+2 and 2+1 are two ways): **total outside**, items inside.
- **Fewest coins:** start with `dp[0] = 0` and every other cell "impossible". Greedy by the largest coin is wrong in general.
- **Counting:** start with `dp[0] = 1`, because there is one way to make 0: take nothing.
- **Rod cutting:** piece lengths are weights, prices are values, and the rod is the capacity.
- **Rebuild the choice:** store the item used at each total, or walk back through `dp`.
- **Bounded knapsack** (at most `c` copies): split `c` into bundles 1, 2, 4, ... plus a remainder, then run 0/1 knapsack.
- **Bundles do not work for counting**, because two different sets of bundles can mean the same number of copies. Instead, add going up, then subtract going down ([P9](#p9-number-of-ways-to-earn-points-leetcode-2585-hard)).
- **Cost:** O(kinds * total) time and O(total) space.

## How to recognize it

Ask these four questions. If all four answers are yes, this chapter has your tool.

1. Are there some kinds of items (coins, piece lengths, passes, digits, step sizes), and a total to fill or to stay within?
2. May the same kind be picked more than once?
3. Does the question ask for the best value, the lowest cost, the number of ways, or whether it is possible?
4. Is the total small enough to be an array index? (Kinds times total should be at most about 10^8.)

Then answer three more questions to pick the exact version.

```mermaid
flowchart TD
    A["How many copies of each kind?"] -->|"one"| B["0/1: total loop goes down"]
    A -->|"at most c"| C["Bounded: binary splitting. To count ways, use a running sum"]
    A -->|"no limit"| D["What is asked?"]
    D -->|"max, min, yes or no"| E["Total loop goes up, either nesting"]
    D -->|"number of ways"| F["Does a new order count as a new way?"]
    F -->|"no"| G["Items outside"]
    F -->|"yes"| H["Total outside"]
```

| Words in the problem | What they tell you |
|---|---|
| "infinite number of each", "unlimited supply", "any number of times", "may be reused" | Unbounded knapsack |
| "fewest coins", "minimum number of items that add up to" | `min`, with an "impossible" start value |
| "number of combinations", where `2+1` and `1+2` are the same | Count with items outside |
| "different sequences are counted as different", "number of ordered ways" | Count with the total outside |
| "cut into pieces", "sell pieces of any length" | Rod cutting |
| "total cost must be exactly target" | Exact fill: only `dp[0]` starts as valid |
| "budget", "at most W" | At most: all cells start at 0 for a maximum |
| "buy passes or packs to cover everything", extra cover is allowed | At least: cap the index with `max(0, j - size)` |
| "item i is available count[i] times", "limited stock" | Bounded knapsack |
| "number of ways", with `count` identical copies of each type | Bounded counting: add going up, then subtract going down ([P9](#p9-number-of-ways-to-earn-points-leetcode-2585-hard)) |
| "largest number you can build with this budget" | Maximize the number of digits, then rebuild |

The limits help too.

| Limits | What they suggest |
|---|---|
| A few hundred kinds, total up to about 10^4 | O(kinds * total) DP |
| Counting sequences, total up to 10^18, every step small | The table is too long. Use [matrix exponentiation](../11-math-geometry-games/05-matrix-exponentiation.md) |
| About 40 items or fewer, each used at most once, huge total | A total table cannot be built. Try all subsets (about 20 items) or [meet in the middle](../06-recursion-backtracking-greedy/08-meet-in-the-middle.md) (about 40). This is not unbounded knapsack |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "Each item at most once" | [0/1 knapsack](04-zero-one-knapsack.md) | The item must disappear after you take it, so the loop runs backwards. |
| You may take a fraction of an item | [Fractional knapsack](../06-recursion-backtracking-greedy/07-greedy-classics.md) | Items can be cut, so greedy by value per weight is exact. |
| "Return all combinations that reach the target" | [Backtracking: combinations](../06-recursion-backtracking-greedy/03-backtracking-permutations-combinations.md) | You must write down every answer. A table of counts does not list them. |
| The price of a cut depends on the current length of that part, and the cut positions are given | [Interval DP](09-interval-dp.md) | The state is a segment with two ends, not one total. |
| The pieces must match a string from left to right (word break) | [1D DP](02-one-dimensional-dp.md) | The state is a position in the string. It is the same shape as "total outside". |
| "Exactly n dice", "exactly k moves" | [Counting DP](14-counting-and-probability-dp.md) | The number of picks is also limited, so the state needs a second dimension. |
| A pick is forbidden after another pick ("never two 1-steps in a row") | [State machine DP](10-state-machine-dp.md) | The total is not enough. The state must also remember the last pick. |
| The coins are special and a proof shows that greedy works | [Greedy](../06-recursion-backtracking-greedy/06-greedy-foundations.md) | Greedy is faster, but only with a proof for these exact coins. |

## 1. The idea in plain English

Think of a shop shelf that never runs empty. You have a bag with room for 7 kg. Each time you take a box, the shop puts the same box back. So the only limit is your bag.

There are two kinds of boxes:

```text
box A: weight 2, value 3
box B: weight 3, value 5
bag capacity: 7
```

| Boxes taken | Weight | Value |
|---|---|---|
| A A A | 6 | 9 |
| B B | 6 | 10 |
| A B | 5 | 8 |
| A A B | 7 | **11** |

The best value is 11. A natural idea is to grab the box with the best value per kg first. That is B (5/3 is more than 3/2). It takes B, B and then has 1 kg left, where nothing fits. The result is 10, so this **greedy** idea (take what looks best now, and never undo it) is wrong here. You need to compare choices, and DP (dynamic programming: solve small cases once and reuse them) does that.

## 2. Why the loop runs forward

### The recurrence

A **state** is one small case, named by its indexes. A **recurrence** (also called a **transition**) is the formula that builds the answer of a state from smaller states.

Let `dp[i][j]` be the best value using only the first `i` kinds, with capacity `j`. For kind `i`, with weight `w` and value `v`, you have two options:

- **Stop using kind `i`.** The value is `dp[i-1][j]`.
- **Take one copy of kind `i`.** The value is `dp[i][j-w] + v`. You stay in row `i`, because you may take the same kind again.

```text
dp[i][j] = max(dp[i-1][j], dp[i][j-w] + v)      (second option only if j >= w)
```

The only difference from [0/1 knapsack](04-zero-one-knapsack.md) is the row of the second option. There it is `dp[i-1][j-w]`, because the item is used up.

The full table for the two boxes:

| Row | j=0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| no boxes | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| A (2, 3) | 0 | 0 | 3 | 3 | 6 | 6 | 9 | 9 |
| A and B (3, 5) | 0 | 0 | 3 | 5 | 6 | 8 | 10 | 11 |

Check the last cell: `max(dp[A][7], dp[A and B][4] + 5) = max(9, 6 + 5) = 11`.

### One array is enough

Keep one array. Before kind `i`, it holds row `i - 1`. Go through `j` from small to large:

- `dp[j]` has not changed yet, so it is `dp[i-1][j]`.
- `dp[j - w]` is to the left, so it has already changed. It is `dp[i][j-w]`.

Those are exactly the two cells that the recurrence needs.

```cpp snippet
for (int j = w; j <= capacity; j++) {   // upwards: dp[j - w] already allows this kind
    dp[j] = max(dp[j], dp[j - w] + v);
}
```

Look at box B on top of row A, at `j = 6`:

| Direction | `dp[3]` at that moment | `dp[6]` becomes | Meaning |
|---|---|---|---|
| Forward | 5 (it already holds one B) | `max(9, 5 + 5) = 10` | B can be used twice |
| Backward | 3 (still the value from row A) | `max(9, 3 + 5) = 9` | B can be used at most once |

So the direction of one loop decides between "once" and "many times".

### The other way to think: which pick was last?

You can also ask: "In the best filling of capacity `j`, what is one box that I took?" Try every kind:

```text
dp[j] = max(unused room: dp[j-1],  for every kind that fits: dp[j-w] + v)
```

This puts the capacity loop outside and the item loop inside. For a maximum, a minimum, or yes and no, both nestings give the same answer. The reason is that seeing the same set of picks twice does no harm there. For **counting** it does harm, as section 4 shows.

## 3. One shape, many questions

Only three things change between problems: what `dp[j]` stores, how it starts, and how two options combine. Here `c` is the size of one item.

| You want | Start | Update | Loop nesting |
|---|---|---|---|
| Best value, size at most W | All 0 | `dp[j] = max(dp[j], dp[j-c] + v)` | Either |
| Best value, size exactly W | `dp[0] = 0`, others impossible | The same, but skip an impossible `dp[j-c]` | Either |
| Fewest items for total W | `dp[0] = 0`, others infinity | `dp[j] = min(dp[j], dp[j-c] + 1)` | Either |
| Can total W be made? | `dp[0] = true`, others false | `dp[j] = dp[j] or dp[j-c]` | Either |
| Number of combinations | `dp[0] = 1`, others 0 | `dp[j] += dp[j-c]` | Items outside |
| Number of sequences | `dp[0] = 1`, others 0 | `dp[j] += dp[j-c]` | Total outside |

**Exactly or at most?** With all zeros, a chain of picks may start at any capacity, so some room can stay empty. With only `dp[0]` valid, every chain starts at 0, so the sizes add up to exactly `j`.

**At least?** Sometimes you must cover at least `j` units, and extra cover is free. After a pick of size `c`, you still need `max(0, j - c)` units. Start with `dp[0] = 0` and all other cells infinity. The update is `dp[j] = min(dp[j], dp[max(0, j - c)] + price)`. The loop over `j` starts at 1, not at `c`, because a pick larger than `j` is allowed. [P6](#p6-minimum-cost-for-tickets-leetcode-983-medium) uses this.

## 4. Combinations or permutations: the loop order

A **combination** is a group of picks where order does not matter. A **permutation** here means an ordered sequence of picks. Take the coins `{1, 2}` and the amount 3.

```text
combinations: {1,1,1}  {1,2}              -> 2 ways
sequences:    1+1+1    1+2    2+1         -> 3 ways
```

Both programs use the same line, `dp[a] += dp[a - coin]`, with `dp[0] = 1`. Only the nesting differs.

**Coins outside.** Finish one coin for all amounts, then move to the next coin.

| After | `dp[0..3]` | What happened |
|---|---|---|
| start | `[1, 0, 0, 0]` | only the empty choice |
| coin 1 | `[1, 1, 1, 1]` | each amount has one way: all ones |
| coin 2 | `[1, 1, 2, 2]` | `dp[2] = 1 + dp[0] = 2`, `dp[3] = 1 + dp[1] = 2` |

So the final array is `[1, 1, 2, 2]`, and the answer is **2**.

**Amount outside.** Finish one amount with all coins, then move to the next amount.

| amount | From coin 1 | From coin 2 | `dp[amount]` |
|---|---|---|---|
| 0 | | | 1 |
| 1 | `dp[0] = 1` | does not fit | 1 |
| 2 | `dp[1] = 1` | `dp[0] = 1` | 2 |
| 3 | `dp[2] = 2` | `dp[1] = 1` | **3** |

### Why the two nestings count different things

**Coins outside counts each combination once.** After the first `i` coins, `dp[a]` is the number of combinations of those coins with sum `a`. Add coin `c`. A combination with sum `a` either has no coin `c`, and the old `dp[a]` counts it. Or it has at least one, and removing one `c` leaves a combination with sum `a - c`. The forward loop has already updated `dp[a - c]`, so that smaller one may contain more copies of `c`. The two groups do not overlap and they cover everything. In effect, every combination is built in one fixed order: all copies of the first coin, then all copies of the second, and so on. So `2+1` can never appear.

**Amount outside counts each sequence once.** Split the sequences with sum `a` by their **last** coin. If the last coin is `c`, what stands before it is any sequence with sum `a - c`, and `dp[a - c]` counts those. Different last coins give different sequences. So `1+2` and `2+1` are both counted.

```cpp snippet
// combinations: the coin loop is outside
for (int coin : coins)
    for (int a = coin; a <= amount; a++) dp[a] += dp[a - coin];

// sequences: the amount loop is outside
for (int total = 1; total <= target; total++)
    for (int x : nums)
        if (x <= total) dp[total] += dp[total - x];
```

All three loop shapes side by side:

| Outer loop | Inner loop | What one "way" is |
|---|---|---|
| items | total, going **down** | a subset: each item at most once |
| items | total, going **up** | a combination with repeats |
| total, going up | items | a sequence: order matters |

To check which one a problem wants, take the smallest example with two different items. Ask whether the expected output counts `1+2` and `2+1` once or twice.

## 5. Bounded knapsack: a limited number of copies

Now kind `i` has at most `c` copies. This is **bounded knapsack**. It sits between 0/1 (`c = 1`) and unbounded (`c` has no limit).

**The slow way** treats every copy as its own 0/1 item. A kind with 13 copies becomes 13 items. With large counts that is too much work.

**Binary splitting** packs the copies into bundles of 1, 2, 4, ... copies, and puts what is left into one last bundle. A **bundle** is a group of copies that you take or leave as one 0/1 item.

```text
c = 13 copies   ->  bundles of  1, 2, 4, 6      (1 + 2 + 4 = 7, and 13 - 7 = 6 is left)
```

You need that every number of copies from 0 to 13 can be made, and nothing above 13.

| Bundles used | Copies you can make |
|---|---|
| some of 1, 2, 4 | 0, 1, 2, 3, 4, 5, 6, 7 |
| 6, plus some of 1, 2, 4 | 6, 7, 8, 9, 10, 11, 12, 13 |

Together they give 0 to 13. The bundle sizes add up to 13, so you can never take 14.

**Why it always works.** The bundles `1, 2, ..., 2^(k-1)` make every number from 0 to `s = 2^k - 1`. The last bundle `r` is what is left, and it is never more than the next power `2^k`, which is `s + 1`. With `r` you can make `r` to `r + s`. Since `r <= s + 1`, there is no gap between the two ranges, and `r + s` is exactly `c`.

So `c` copies become about `log2(c) + 1` bundles. A bundle of `k` copies has weight `k * w` and value `k * v`. [P7](#p7-bounded-knapsack-with-binary-splitting-classic-medium) has the code.

Two shortcuts and one warning:

- If `c * w >= capacity`, the limit can never matter. Treat the kind as unbounded and run one forward loop.
- Bundles work for max, min and yes or no.
- Bundles do **not** work for counting ways. With `c = 13`, six copies can be the bundle `6` or the bundles `2 + 4`. The same choice would be counted twice. [P7](#p7-bounded-knapsack-with-binary-splitting-classic-medium) gives the correct method in its follow-up, and [P9](#p9-number-of-ways-to-earn-points-leetcode-2585-hard) uses it in two passes.

An O(kinds * capacity) method also exists. It groups the cells by `j mod w` and takes a sliding window maximum with a [monotonic queue](../05-core-patterns/13-monotonic-queue.md). In an interview, binary splitting is usually enough.

## 6. Solved problems

### P1. Unbounded Knapsack (Classic, Easy)

**Problem:** You have `n` kinds of items with positive integer weights and non-negative values. Each kind has unlimited copies. Find the largest total value with total weight at most `capacity`.

**Example:** weights `{2, 3}`, values `{3, 5}`, capacity 7 gives `11`, from weights 2 + 2 + 3.

**Pattern:** Unbounded knapsack

**How to recognize it:** There is a capacity, each item has a weight and a value, and "unlimited copies" is stated. You want the maximum.

**Brute force:** For every kind, try every number of copies from 0 to `capacity / w`. The number of cases is the product of `(capacity / w + 1)` over all kinds, and each case costs O(n) to add up. This grows exponentially with the number of kinds.

**Key idea:** `dp[j]` is the best value with capacity `j`. Process one kind at a time with the capacity going up, so that the kind can be taken again.

**Dry run:** the array after each kind.

| Step | j=0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| start | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| after weight 2, value 3 | 0 | 0 | 3 | 3 | 6 | 6 | 9 | 9 |
| after weight 3, value 5 | 0 | 0 | 3 | 5 | 6 | 8 | 10 | 11 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Weights must be at least 1: a free item with value would give an endless total.
long long unboundedKnapsack(const vector<int>& weights, const vector<int>& values, int capacity) {
    vector<long long> dp(capacity + 1, 0);  // all 0: room may stay unused
    for (int i = 0; i < (int)weights.size(); i++) {
        // upwards, so that dp[j - w] may already contain item i
        for (int j = weights[i]; j <= capacity; j++) {
            dp[j] = max(dp[j], dp[j - weights[i]] + values[i]);
        }
    }
    return dp[capacity];
}

int main() {
    assert(unboundedKnapsack({2, 3}, {3, 5}, 7) == 11);
    assert(unboundedKnapsack({2, 3}, {3, 5}, 1) == 0);    // nothing fits
    assert(unboundedKnapsack({3}, {4}, 10) == 12);        // 3 copies, 1 unit unused
    assert(unboundedKnapsack({6, 5}, {7, 5}, 10) == 10);  // best ratio first would give only 7
    assert(unboundedKnapsack({1}, {1000000000}, 10000) == 10000000000000LL);  // needs long long
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * capacity) time, because each kind visits each capacity once. O(capacity) space for one array.

**Edge cases:** capacity 0; an item heavier than the capacity (its loop does not run); large values, which need `long long`.

**Follow-up:** "What if the capacity must be filled exactly?" Set `dp[0] = 0` and all other cells to a marker for impossible, such as -1 when values are not negative. Update `dp[j]` only from a cell that is not impossible.

### P2. Rod Cutting (Classic, Medium)

**Problem:** A rod has length `n`. A piece of length `L` sells for `price[L]`, for every `L` from 1 to `n`, and prices are not negative. Cut the rod into whole-number pieces (or do not cut) to earn the most. Cuts are free. Return the money and the pieces.

**Example:** prices for lengths 1 to 4 are `{1, 5, 8, 9}`. For `n = 4` the answer is `10`, from two pieces of length 2.

**Pattern:** Unbounded knapsack

**How to recognize it:** A length is split into pieces, and the same piece length can be sold many times. Piece length is the weight, price is the value, and the rod length is the capacity.

**Brute force:** There are `n - 1` places to cut, and each is cut or not. That is 2^(n-1) ways, each costing O(n) to price.

**Key idea:** Choose the first piece. If it has length `p`, you earn `price[p]` and then solve a shorter rod of length `len - p`. So `dp[len]` is the maximum of `price[p] + dp[len - p]`. Remember the best `p` to rebuild the pieces.

**Dry run:** prices `{1, 5, 8, 9}`.

| len | Options `price[p] + dp[len - p]` for p = 1, 2, ... | `dp[len]` | Best first piece |
|---|---|---|---|
| 1 | 1+0 | 1 | 1 |
| 2 | 1+1, 5+0 | 5 | 2 |
| 3 | 1+5, 5+1, 8+0 | 8 | 3 |
| 4 | 1+8, 5+5, 8+1, 9+0 | 10 | 2 |

To rebuild length 4: take piece 2, which leaves length 2. The best first piece of length 2 is 2. The pieces are `2, 2`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// price[i] is the price of a piece of length i + 1. The rod length is price.size().
pair<long long, vector<int>> rodCutting(const vector<int>& price) {
    int n = price.size();
    vector<long long> dp(n + 1, 0);
    vector<int> firstPiece(n + 1, 0);
    for (int len = 1; len <= n; len++) {
        dp[len] = -1;  // below any real value, so the first option is always accepted
        for (int p = 1; p <= len; p++) {
            long long money = price[p - 1] + dp[len - p];
            if (money > dp[len]) {
                dp[len] = money;
                firstPiece[len] = p;
            }
        }
    }
    vector<int> pieces;
    for (int len = n; len > 0; len -= firstPiece[len]) pieces.push_back(firstPiece[len]);
    return {dp[n], pieces};
}

int main() {
    auto small = rodCutting({1, 5, 8, 9});
    assert(small.first == 10 && (small.second == vector<int>{2, 2}));
    assert(rodCutting({}).first == 0);  // a rod of length 0
    assert(rodCutting({1, 1, 1, 10}).second == vector<int>{4});  // best is not to cut

    vector<int> price = {1, 5, 8, 9, 10, 17, 17, 20};
    auto result = rodCutting(price);
    assert(result.first == 22);  // lengths 2 and 6: 5 + 17
    long long money = 0;
    int length = 0;
    for (int p : result.second) {
        money += price[p - 1];
        length += p;
    }
    assert(money == 22 && length == 8);  // the pieces really give that money
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time, because length `len` tries `len` first pieces. O(n) space.

**Edge cases:** length 0 and 1; the whole rod being the best choice; several cuts with the same money (any of them is a correct answer).

**Follow-up:** "Each cut costs `k`." An option with `p < len` makes one cut now, so it is worth `price[p] + dp[len - p] - k`. The option `p == len` makes no cut, so it stays `price[len]`. The answer is never below `price[len]`, so starting `dp[len]` at -1 still works.

### P3. Coin Change ([LeetCode 322](https://leetcode.com/problems/coin-change/), Medium)

**Problem:** You have positive coin values, with unlimited coins of each value. Return the fewest coins that add up to `amount` (at most 10^4), or -1 if no choice of coins does.

**Example:** `coins = [1, 3, 4]`, `amount = 6` gives `2`, from 3 + 3.

**Pattern:** Unbounded knapsack

**How to recognize it:** "Unlimited coins", an exact total, and "fewest". Coins are item kinds, the amount is the capacity, and each pick costs 1.

**Brute force:** Recursion: try every coin as the next one and solve the rest. With k coins it makes up to k branches at each of up to `amount` levels, so the cost is exponential. The same remaining amounts are solved again and again.

**Key idea:** `dp[a]` is the fewest coins for amount `a`. If one of the coins used is `c`, the rest is the best way to make `a - c`, so `dp[a] = min(dp[a], dp[a - c] + 1)`. Start every cell except `dp[0]` at `amount + 1`. No real answer is that large, because every coin is worth at least 1.

Greedy fails on this example. It takes 4 first and then 1 + 1, which is three coins.

**Dry run:** `x` marks the start value 7, which means impossible.

| After coin | a=0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| none | 0 | x | x | x | x | x | x |
| 1 | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| 3 | 0 | 1 | 2 | 1 | 2 | 3 | 2 |
| 4 | 0 | 1 | 2 | 1 | 1 | 2 | 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int coinChange(vector<int>& coins, int amount) {
        const int impossible = amount + 1;  // safe to add 1 to, unlike INT_MAX
        vector<int> dp(amount + 1, impossible);
        dp[0] = 0;
        for (int coin : coins) {
            // if coin > amount the loop does not run, so a huge coin is harmless
            for (int a = coin; a <= amount; a++) {
                dp[a] = min(dp[a], dp[a - coin] + 1);
            }
        }
        return dp[amount] == impossible ? -1 : dp[amount];
    }
};

int main() {
    Solution solution;
    vector<int> coins = {1, 3, 4};
    assert(solution.coinChange(coins, 6) == 2);       // 3 + 3
    vector<int> usual = {1, 2, 5};
    assert(solution.coinChange(usual, 11) == 3);      // 5 + 5 + 1
    assert(solution.coinChange(usual, 0) == 0);       // nothing to pay
    vector<int> two = {2};
    assert(solution.coinChange(two, 3) == -1);        // an odd amount
    vector<int> huge = {INT_MAX};
    assert(solution.coinChange(huge, 2) == -1);
    vector<int> trap = {5, 3};
    assert(solution.coinChange(trap, 9) == 3);        // 3 + 3 + 3, taking 5 first gets stuck
    cout << "All tests passed\n";
}
```

**Complexity:** O(k * amount) time for k coins. O(amount) space.

**Edge cases:** amount 0 (the answer is 0, not -1); an amount that cannot be made; coins larger than the amount; coin values up to `INT_MAX`.

**Follow-up:** "Return the coins." Whenever `dp[a]` improves, store `last[a] = coin`. Then start at `amount`, output `last[a]`, and subtract it, until you reach 0. You can also see the problem as a shortest path: each amount is a node and each coin is an edge of length 1, so [BFS](../08-graphs/04-bfs-shortest-path-patterns.md) works too.

### P4. Coin Change II ([LeetCode 518](https://leetcode.com/problems/coin-change-ii/), Medium)

**Problem:** Count the combinations of coins that add up to `amount`. All coin values are positive and different, and each has unlimited coins. The final answer fits in a signed 32-bit integer.

**Example:** `amount = 5`, `coins = [1, 2, 5]` gives `4`: `5`, `2+2+1`, `2+1+1+1`, `1+1+1+1+1`.

**Pattern:** Unbounded knapsack

**How to recognize it:** "Number of combinations", with unlimited coins. In the example, `2+2+1` is listed once, and `1+2+2` is not listed again. So order does not matter, and the coin loop goes outside.

**Brute force:** For each coin, try every number of copies and recurse on the next coin. It reaches every combination one by one. With `k` fixed coins that include 1, the number of combinations grows like `amount^(k-1)`, which is hopeless for hundreds of coins.

**Key idea:** `dp[0] = 1` for the empty choice. Add the coins one at a time, with `dp[a] += dp[a - coin]` going up.

**Dry run:**

| After coin | a=0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| none | 1 | 0 | 0 | 0 | 0 | 0 |
| 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 2 | 1 | 1 | 2 | 2 | 3 | 3 |
| 5 | 1 | 1 | 2 | 2 | 3 | 4 |

**A hidden overflow.** Only the final answer is promised to fit in 32 bits. A count for a smaller amount can be far larger. For example, many even coins and an odd amount give a final answer of 0, while the even cells grow past even 64 bits. Signed overflow is undefined behaviour in C++. Use an **unsigned** type. A value that gets too large wraps around: only its remainder after division by 2^32 is kept ("modulo 2^32"). This is allowed for unsigned types. All the steps are additions, so the final cell is the true count modulo 2^32. The true count fits, so it is exact.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int change(int amount, vector<int>& coins) {
        vector<unsigned> dp(amount + 1, 0);  // unsigned: unused cells may wrap safely
        dp[0] = 1;                           // one way to make 0: take nothing
        for (int coin : coins) {             // coins outside, so order is not counted
            for (int a = coin; a <= amount; a++) {
                dp[a] += dp[a - coin];
            }
        }
        return (int)dp[amount];
    }
};

int main() {
    Solution solution;
    vector<int> coins = {1, 2, 5};
    assert(solution.change(5, coins) == 4);
    assert(solution.change(0, coins) == 1);     // the empty choice
    vector<int> two = {2};
    assert(solution.change(3, two) == 0);
    vector<int> three = {1, 2, 3};
    assert(solution.change(4, three) == 4);     // 1111, 112, 22, 13
    vector<int> evens;
    for (int c = 2; c <= 40; c += 2) evens.push_back(c);
    assert(solution.change(4999, evens) == 0);  // even coins never make an odd amount
    cout << "All tests passed\n";
}
```

**Complexity:** O(k * amount) time for k coins. O(amount) space.

**Edge cases:** amount 0 (the answer is 1); no way at all (0); the overflow above.

**Follow-up:** "Count the ways with exactly `m` coins." The total is no longer enough as a state. Add the number of coins: `dp[count][a]`, with the coin loop still outside. Time becomes O(k * m * amount).

### P5. Combination Sum IV ([LeetCode 377](https://leetcode.com/problems/combination-sum-iv/), Medium)

**Problem:** Given different positive integers `nums`, count the ordered sequences of them that add up to `target`. A number may be used any number of times. The answer fits in a 32-bit integer.

**Example:** `nums = [1, 2, 3]`, `target = 4` gives `7`: `1111`, `112`, `121`, `211`, `22`, `13`, `31`.

**Pattern:** Unbounded knapsack

**How to recognize it:** The title says "combination", but the examples count `112`, `121` and `211` separately. So these are sequences, and the total loop goes outside. Trust the examples, not the title.

**Brute force:** Recursion that tries every number as the next one. It visits every sequence one by one, which is exponential in `target`.

**Key idea:** Split by the last number: `dp[t]` is the sum of `dp[t - x]` over all `x` in `nums` with `x <= t`. This is climbing stairs where the allowed step sizes are `nums`.

**Dry run:**

| t | `dp[t-1]` | `dp[t-2]` | `dp[t-3]` | `dp[t]` |
|---|---|---|---|---|
| 0 | | | | 1 |
| 1 | 1 | | | 1 |
| 2 | 1 | 1 | | 2 |
| 3 | 2 | 1 | 1 | 4 |
| 4 | 4 | 2 | 1 | 7 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int combinationSum4(vector<int>& nums, int target) {
        vector<unsigned> dp(target + 1, 0);  // unsigned, for the same reason as in P4
        dp[0] = 1;
        for (int t = 1; t <= target; t++) {  // total outside: x is the LAST number
            for (int x : nums) {
                if (x <= t) dp[t] += dp[t - x];
            }
        }
        return (int)dp[target];
    }
};

int main() {
    Solution solution;
    vector<int> nums = {1, 2, 3};
    assert(solution.combinationSum4(nums, 4) == 7);
    vector<int> nine = {9};
    assert(solution.combinationSum4(nine, 3) == 0);    // nothing fits
    vector<int> unsorted = {2, 1};
    assert(solution.combinationSum4(unsorted, 3) == 3);  // 111, 12, 21
    vector<int> evens;
    for (int x = 2; x <= 400; x += 2) evens.push_back(x);
    assert(solution.combinationSum4(evens, 999) == 0);   // smaller cells overflow 64 bits
    cout << "All tests passed\n";
}
```

**Complexity:** O(target * n) time for n numbers. O(target) space.

**Edge cases:** no number fits; a target that cannot be reached; large counts in smaller cells.

**Follow-up:** "What if negative numbers are allowed?" Then there can be endless sequences. With 1 and -1, you can add the pair `1, -1` as often as you like without changing the sum. The problem needs a new limit, such as a maximum sequence length. The state then becomes (length, sum).

### P6. Minimum Cost For Tickets ([LeetCode 983](https://leetcode.com/problems/minimum-cost-for-tickets/), Medium)

**Problem:** You travel on the given days of a year (increasing, from 1 to 365). A pass covers 1, 7 or 30 days in a row and costs `costs[0]`, `costs[1]` or `costs[2]`. Find the lowest total cost that covers every travel day.

**Example:** `days = [1, 4, 6, 7, 8, 20]`, `costs = [2, 7, 15]` gives `11`: a 1-day pass on day 1, a 7-day pass from day 4 to day 10, and a 1-day pass on day 20.

**Pattern:** Unbounded knapsack

**How to recognize it:** Three kinds of passes, each can be bought many times, and you want the cheapest way to cover. It is coin change where a "coin" covers a block of days. Extra covered days are allowed, so this is the "at least" shape.

**Brute force:** On each travel day that is not yet covered, try all three passes. That is up to 3^n paths for n travel days.

**Key idea:** `dp[d]` is the lowest cost to cover all travel days up to day `d`. If you do not travel on day `d`, then `dp[d] = dp[d-1]`. If you do, some pass covers `d`. You may assume that it ends exactly on day `d`: moving it earlier to end there loses no travel day up to `d`. So `dp[d] = min over passes of dp[max(0, d - length)] + cost`.

**Dry run:** `costs = [2, 7, 15]`. Days that are not listed copy the day before.

| Day d | 1-day: `dp[d-1] + 2` | 7-day: `dp[max(0,d-7)] + 7` | 30-day: `dp[0] + 15` | `dp[d]` |
|---|---|---|---|---|
| 1 | 0+2 = 2 | 0+7 = 7 | 15 | 2 |
| 4 | 2+2 = 4 | 0+7 = 7 | 15 | 4 |
| 6 | 4+2 = 6 | 0+7 = 7 | 15 | 6 |
| 7 | 6+2 = 8 | 0+7 = 7 | 15 | 7 |
| 8 | 7+2 = 9 | `dp[1]`+7 = 9 | 15 | 9 |
| 20 | 9+2 = 11 | `dp[13]`+7 = 16 | 15 | 11 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int mincostTickets(vector<int>& days, vector<int>& costs) {
        const int length[3] = {1, 7, 30};
        int lastDay = days.back();
        vector<int> dp(lastDay + 1, 0);
        int next = 0;  // index of the next travel day
        for (int day = 1; day <= lastDay; day++) {
            if (day != days[next]) {
                dp[day] = dp[day - 1];  // no travel today, so nothing new to cover
                continue;
            }
            next++;
            dp[day] = INT_MAX;
            for (int p = 0; p < 3; p++) {
                int before = max(0, day - length[p]);  // a pass may start before day 1
                dp[day] = min(dp[day], dp[before] + costs[p]);
            }
        }
        return dp[lastDay];
    }
};

int main() {
    Solution solution;
    vector<int> costs = {2, 7, 15};
    vector<int> days = {1, 4, 6, 7, 8, 20};
    assert(solution.mincostTickets(days, costs) == 11);
    vector<int> busy = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 30, 31};
    assert(solution.mincostTickets(busy, costs) == 17);  // 30-day pass + one 1-day pass
    vector<int> one = {365};
    assert(solution.mincostTickets(one, costs) == 2);
    vector<int> odd = {9, 5, 3};                         // the longest pass is the cheapest
    assert(solution.mincostTickets(days, odd) == 3);
    cout << "All tests passed\n";
}
```

**Complexity:** O(L) time and space, where L is the last travel day (at most 365), with three options per day.

**Edge cases:** one travel day; a longer pass that costs less than a shorter one (the formula handles it, so do not assume that the prices increase).

**Follow-up:** "Days can be up to 10^9." Then do not index by day. Let `dp[i]` be the cost to cover the first `i` travel days (counting days from 0, `dp[0] = 0`). For travel day `days[i]` and each pass length, let `j` be the first index with `days[j] > days[i] - length`. A pass that ends today covers days `j` to `i`, so `dp[i+1]` is the minimum of `dp[j] + cost`. Each of the three `j` pointers only moves forward, so the time is O(n) for n travel days.

### P7. Bounded Knapsack With Binary Splitting (Classic, Medium)

**Problem:** Like P1, but kind `i` has only `counts[i]` copies. Find the largest total value with total weight at most `capacity`. Weights are positive and values are not negative.

**Example:** weights `{2, 3}`, values `{3, 5}`, counts `{3, 1}`, capacity 10 gives `14`: three copies of the first kind and one of the second, with weight 9. With unlimited copies the answer would be 16.

**Pattern:** 0/1 knapsack

**How to recognize it:** A capacity with weights and values, and each kind has its own limit above 1: "count[i] pieces", "at most two of each topping", "limited stock".

**Brute force:** One 0/1 item per copy. That is O(capacity * total copies) time. With 100 kinds of 10,000 copies each, there are a million items.

**Key idea:** Replace `c` copies with bundles of 1, 2, 4, ... and a remainder, as in [section 5](#5-bounded-knapsack-a-limited-number-of-copies). Each bundle is one 0/1 item, so its capacity loop runs **backwards**. First cut `c` down to `capacity / w`, because more copies can never fit. This also keeps `k * w` from overflowing.

**Dry run:** 3 copies become bundles of 1 and 2 copies. The single copy of the second kind is one bundle.

| Bundle (weight, value) | j=0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| start | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| first kind x1 (2, 3) | 0 | 0 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| first kind x2 (4, 6) | 0 | 0 | 3 | 3 | 6 | 6 | 9 | 9 | 9 | 9 | 9 |
| second kind x1 (3, 5) | 0 | 0 | 3 | 5 | 6 | 8 | 9 | 11 | 11 | 14 | 14 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long boundedKnapsack(const vector<int>& weights, const vector<int>& values,
                          const vector<int>& counts, int capacity) {
    vector<long long> dp(capacity + 1, 0);
    for (int i = 0; i < (int)weights.size(); i++) {
        int remaining = min(counts[i], capacity / weights[i]);  // more can never fit
        for (int k = 1; remaining > 0; k *= 2) {
            int take = min(k, remaining);  // the last bundle is whatever is left
            remaining -= take;
            int weight = take * weights[i];
            long long value = (long long)take * values[i];
            // backwards: each bundle is a single 0/1 item
            for (int j = capacity; j >= weight; j--) {
                dp[j] = max(dp[j], dp[j - weight] + value);
            }
        }
    }
    return dp[capacity];
}

// Simple model for testing: every copy is its own 0/1 item.
long long copyByCopy(const vector<int>& weights, const vector<int>& values,
                     const vector<int>& counts, int capacity) {
    vector<long long> dp(capacity + 1, 0);
    for (int i = 0; i < (int)weights.size(); i++) {
        for (int copy = 0; copy < counts[i]; copy++) {
            for (int j = capacity; j >= weights[i]; j--) {
                dp[j] = max(dp[j], dp[j - weights[i]] + values[i]);
            }
        }
    }
    return dp[capacity];
}

int main() {
    assert(boundedKnapsack({2, 3}, {3, 5}, {3, 1}, 10) == 14);
    assert(boundedKnapsack({2, 3}, {3, 5}, {0, 0}, 10) == 0);  // no stock
    assert(boundedKnapsack({1}, {7}, {13}, 100) == 91);        // never more than 13 copies
    assert(boundedKnapsack({1}, {7}, {1000000000}, 100) == 700);

    mt19937 rng(12345);
    for (int round = 0; round < 300; round++) {
        int n = 1 + rng() % 4, capacity = rng() % 40;
        vector<int> weights(n), values(n), counts(n);
        for (int i = 0; i < n; i++) {
            weights[i] = 1 + rng() % 8;
            values[i] = rng() % 20;
            counts[i] = rng() % 15;
        }
        assert(boundedKnapsack(weights, values, counts, capacity) ==
               copyByCopy(weights, values, counts, capacity));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** For each kind there are about `log2(c) + 1` bundles, where `c` is the count after the cut. The time is O(capacity * the total number of bundles). The space is O(capacity).

**Edge cases:** a count of 0; a count larger than `capacity / w`; a weight larger than the capacity (the cut makes the count 0).

**Follow-up:** "Count the ways instead, with at most `c` copies of each kind." Bundles would count some choices twice. Use a fresh array `next` for each kind, where `a` is a total up to the capacity and `next[a]` is the sum of `old[a - k*w]` for `k` from 0 to `c`. Neighbors `next[a - w]` and `next[a]` share almost all these terms. So `next[a] = next[a - w] + old[a] - old[a - (c+1)*w]`, where a term with a negative index is 0. This costs O(capacity) per kind, for any `c`.

### P8. Form Largest Integer With Digits That Add up to Target ([LeetCode 1449](https://leetcode.com/problems/form-largest-integer-with-digits-that-add-up-to-target/), Hard)

**Problem:** Writing digit `d` (1 to 9) costs `cost[d-1]`. Build the largest integer whose digit costs add up to exactly `target`. A digit may be used many times. Return it as a string, or `"0"` if no integer is possible.

**Example:** `cost = [4,3,2,5,6,7,2,5,5]`, `target = 9` gives `"7772"`: digit 7 costs 2 and digit 2 costs 3, so 2 + 2 + 2 + 3 = 9.

**Pattern:** Unbounded knapsack

**How to recognize it:** Nine item kinds (the digits), each usable many times, and a cost that must be hit exactly. The answer is huge (up to `target` digits), so it cannot be stored as a number.

**Brute force:** Try every collection of digits (repeats allowed, order ignored) that costs `target`. The number of collections grows like a high power of `target`, far too many for `target = 5000`.

**Key idea:** There is no digit 0, so a longer number is always larger. Work in two stages.

1. **Knapsack:** `dp[t]` is the largest number of digits with total cost exactly `t`, or -1 if impossible.
2. **Greedy rebuild:** from digit 9 down to digit 1, take digit `d` while it still allows the full length: `dp[t - cost] == dp[t] - 1`. A larger digit in an earlier position beats anything that comes later.

You never need to go back to a larger digit. Suppose digit `d` is in no longest filling of `t`. Then you take a smaller digit `e` that is in one. Digit `d` is still in no longest filling of the rest. If it were, `e` plus that filling would be a longest filling of `t` that uses `d`.

**Dry run:** the table for the example.

| t | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|---|
| `dp[t]` | 0 | -1 | 1 | 1 | 2 | 2 | 3 | 3 | 4 | 4 |

Rebuild from `t = 9`:

| Digit (cost) | Test | Taken | t after |
|---|---|---|---|
| 9 (5), 8 (5) | `dp[4] = 2`, but 3 is needed | none | 9 |
| 7 (2) | `dp[7] = 3`, `dp[5] = 2`, `dp[3] = 1`: each fits | `777` | 3 |
| 7 (2) again | `dp[1] = -1` | stop | 3 |
| 6, 5, 4 | they cost 7, 6, 5, more than 3 | none | 3 |
| 3 (2) | `dp[1] = -1` | none | 3 |
| 2 (3) | `dp[0] = 0` | `2` | 0 |

The result is `7772`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    string largestNumber(vector<int>& cost, int target) {
        vector<int> dp(target + 1, -1);  // most digits with cost exactly t, -1 = impossible
        dp[0] = 0;
        for (int c : cost) {
            for (int t = c; t <= target; t++) {
                if (dp[t - c] >= 0) dp[t] = max(dp[t], dp[t - c] + 1);
            }
        }
        if (dp[target] < 0) return "0";
        string result;
        int t = target;
        for (int digit = 9; digit >= 1; digit--) {  // big digits go to the front
            int c = cost[digit - 1];
            // dp[t] - 1 is at least 0 here, so an impossible cell never matches
            while (t >= c && dp[t - c] == dp[t] - 1) {
                result += char('0' + digit);
                t -= c;
            }
        }
        return result;
    }
};

int main() {
    Solution solution;
    vector<int> first = {4, 3, 2, 5, 6, 7, 2, 5, 5};
    assert(solution.largestNumber(first, 9) == "7772");
    vector<int> second = {7, 6, 5, 5, 5, 6, 8, 7, 8};
    assert(solution.largestNumber(second, 12) == "85");
    vector<int> even = {2, 4, 6, 2, 4, 6, 4, 4, 4};
    assert(solution.largestNumber(even, 5) == "0");  // even costs, odd target
    vector<int> ones(9, 1);
    assert(solution.largestNumber(ones, 3) == "999");
    // only digits 1 (cost 2) and 9 (cost 3) are cheap: "99" would leave 1 unpaid
    vector<int> trap = {2, 100, 100, 100, 100, 100, 100, 100, 3};
    assert(solution.largestNumber(trap, 7) == "911");
    cout << "All tests passed\n";
}
```

**Complexity:** O(9 * target) time for the table. The rebuild takes at most `target + 9` loop tests. O(target) space.

**Edge cases:** no exact filling (return `"0"`); two digits with the same cost (the larger one is tried first); a result thousands of digits long.

**Follow-up:** "Can you do it with one pass?" Store the best string in each cell, and compare first by length and then as text. It is correct, but it copies strings of up to `target` characters at every update. So it costs O(9 * target^2) time and O(target^2) space.

### P9. Number of Ways to Earn Points ([LeetCode 2585](https://leetcode.com/problems/number-of-ways-to-earn-points/), Hard)

**Problem:** A test has `n` types of questions (at most 50). `types[i] = [count, marks]` means that there are `count` questions of this type, each worth `marks` points (both from 1 to 50). Questions of one type are identical, so only how many you solve matters. Count the ways to score exactly `target` points (from 1 to 1000), modulo 10^9 + 7.

**Example:** `target = 5`, `types = [[3,1],[1,2],[1,3]]` gives `3`: `1+1+1+2`, `1+1+3` and `2+3`. Five 1-point questions are not possible, because there are only three.

**Pattern:** Counting DP

**How to recognize it:** "`count` questions of this type" is a limit on copies, so this is bounded knapsack. "Number of ways" to score "exactly" `target` is counting, with only `dp[0]` valid at the start. "Questions of one type are identical" and no order of solving means combinations, so types go outside, as in [P4](#p4-coin-change-ii-leetcode-518-medium). The method builds on that forward loop and on the running sum in the follow-up of [P7](#p7-bounded-knapsack-with-binary-splitting-classic-medium).

**Brute force:** Recursion: for each type, try every number of solved questions from 0 to `count`. That is up to 51^50 choices, far too many. A DP that tries every `k` for each type and total costs O(target * sum of counts). It is fast enough for these limits, but it slows down as the counts grow.

**Key idea:** `dp[a]` is the number of ways to score `a` points with the types handled so far. For the next type, let `c = count`, `m = marks`, and let `old` be the table before this type. If you solve `k` of its questions, the earlier types must give `a - k*m` points. So the new `dp[a]` is `old[a] + old[a-m] + ... + old[a-c*m]`, where a term with a negative index is 0. Build this sum in two passes.

1. **Add, going up:** `dp[a] += dp[a - m]`. This treats the type as unlimited. Now `dp[a] = old[a] + old[a-m] + old[a-2m] + ...`
2. **Subtract, going down:** you want only the terms with 0 to `c` copies. The unwanted tail is `old[a-(c+1)m] + old[a-(c+2)m] + ...`, and that is exactly the pass 1 value of cell `a - (c+1)m`. So `dp[a] -= dp[a - (c+1)m]`.

Pass 2 must go down, so that the smaller cell it reads still holds its pass 1 value.

**Dry run:** each row shows the array after one pass.

| Type (count, marks), pass | a=0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| start | 1 | 0 | 0 | 0 | 0 | 0 |
| (3, 1), add `dp[a-1]` | 1 | 1 | 1 | 1 | 1 | 1 |
| (3, 1), subtract `dp[a-4]` | 1 | 1 | 1 | 1 | 0 | 0 |
| (1, 2), add `dp[a-2]` | 1 | 1 | 2 | 2 | 2 | 2 |
| (1, 2), subtract `dp[a-4]` | 1 | 1 | 2 | 2 | 1 | 1 |
| (1, 3), add `dp[a-3]` | 1 | 1 | 2 | 3 | 2 | 3 |

After the first add, `dp[4] = 1` stands for four 1-point questions, but only three exist, so subtracting `dp[0] = 1` leaves 0. The last type has no subtraction, because `(c+1)m = 6` is more than 5. The answer is `dp[5] = 3`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int waysToReachTarget(int target, vector<vector<int>>& types) {
        const int MOD = 1000000007;  // two values below MOD still add up inside int
        vector<int> dp(target + 1, 0);
        dp[0] = 1;                                // one way to score 0: solve nothing
        for (const vector<int>& type : types) {   // types outside: order is not counted
            int count = type[0], marks = type[1];
            for (int a = marks; a <= target; a++) {  // up: as if the type were unlimited
                dp[a] = (dp[a] + dp[a - marks]) % MOD;
            }
            int tooMany = (count + 1) * marks;       // points from one copy too many
            for (int a = target; a >= tooMany; a--) {  // down: read cells not yet reduced
                dp[a] = (dp[a] - dp[a - tooMany] + MOD) % MOD;  // + MOD: never negative
            }
        }
        return dp[target];
    }
};

int main() {
    Solution solution;
    vector<vector<int>> small = {{3, 1}, {1, 2}, {1, 3}};
    assert(solution.waysToReachTarget(5, small) == 3);
    vector<vector<int>> big = {{1, 50}};
    assert(solution.waysToReachTarget(1, big) == 0);   // nothing fits
    vector<vector<int>> single = {{1, 1}};
    assert(solution.waysToReachTarget(4, single) == 0);  // subtracting upwards would give 1
    vector<vector<int>> twins = {{1, 1}, {1, 1}};
    assert(solution.waysToReachTarget(1, twins) == 2);   // equal marks, different types
    vector<vector<int>> mixed = {{6, 1}, {3, 2}, {2, 3}};
    assert(solution.waysToReachTarget(6, mixed) == 7);   // 4 + 2 + 1, by the number of 3s
    assert(solution.waysToReachTarget(18, mixed) == 1);  // solve everything
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * target) time, because each type makes two passes of at most `target` steps, whatever its count is. O(target) space.

**Edge cases:** a target that cannot be reached (0); `(count+1) * marks` above `target`, where the limit never matters; a negative difference after the modulus, fixed by adding `MOD`.

**Follow-up:** "What if `count` and `marks` can be 10^9?" The method and its cost stay the same. Only `(count+1) * marks` no longer fits in `int`, so compute `tooMany` and compare it with `a` in `long long`.

## Common pitfalls

1. **Wrong loop direction.** Going down with unlimited copies gives 0/1 knapsack: each kind is used at most once. Going up with single items reuses them. Fix: say "once means down, many times means up" before you write the loop.

2. **Wrong nesting when counting.** In Coin Change II, putting the amount loop outside counts `1+2` and `2+1` separately. Fix: combinations need coins outside, sequences need the total outside.

3. **`INT_MAX` as "impossible" in a minimum.** `dp[a - coin] + 1` overflows. Fix: use `amount + 1`, or skip impossible cells before you add.

4. **Greedy by the largest coin.** With coins `{1, 3, 4}` and amount 6 it uses 3 coins, and the best is 2. Fix: use DP unless you can prove that greedy works for the given coins.

5. **`dp[0] = 0` when counting.** Every other cell is built from `dp[0]`, so the whole table stays 0. Fix: `dp[0] = 1`.

6. **All zeros when the fill must be exact.** The code silently solves "at most". Fix: mark every cell except `dp[0]` as impossible.

7. **Signed overflow in counts.** A cell below the target can be much larger than the final answer. Fix: use unsigned cells when the final answer is promised to fit, or take the modulus the problem asks for.

8. **Broken bundles.** Using 1, 2, 4, 8 for 13 copies allows 15 copies. Fix: the last bundle is the remainder, and each bundle uses the backward loop.

## Practice list

- [ ] [Climbing Stairs](https://leetcode.com/problems/climbing-stairs/) (LeetCode 70, Easy): count sequences with step sizes 1 and 2.
- [ ] [Perfect Squares](https://leetcode.com/problems/perfect-squares/) (LeetCode 279, Medium): coin change where the coins are the square numbers.
- [ ] [Integer Break](https://leetcode.com/problems/integer-break/) (LeetCode 343, Medium): rod cutting with a product, and at least one cut.
- [ ] [Count Ways To Build Good Strings](https://leetcode.com/problems/count-ways-to-build-good-strings/) (LeetCode 2466, Medium): sequences with two step sizes, then add a range of totals.
- [ ] [Closest Dessert Cost](https://leetcode.com/problems/closest-dessert-cost/) (LeetCode 1774, Medium): each topping at most twice, then find the reachable total nearest to the target.
- [ ] [Number of Dice Rolls With Target Sum](https://leetcode.com/problems/number-of-dice-rolls-with-target-sum/) (LeetCode 1155, Medium): the number of picks is fixed, so add a dimension.
- [ ] [Shopping Offers](https://leetcode.com/problems/shopping-offers/) (LeetCode 638, Medium): unlimited offers, and the state is the list of remaining needs.
- [ ] [Minimum Cost to Cut a Stick](https://leetcode.com/problems/minimum-cost-to-cut-a-stick/) (LeetCode 1547, Hard): looks like rod cutting, but it is interval DP.
- [ ] [Count of Sub-Multisets With Bounded Sum](https://leetcode.com/problems/count-of-sub-multisets-with-bounded-sum/) (LeetCode 2902, Hard): bounded counting with a running sum, and treat zeros separately.

## Interview questions

<details>
<summary><strong>Q1. Why does the forward loop allow an item to be used many times?</strong></summary>

When I update `dp[j]`, I read `dp[j - w]`, which has a smaller index. Going upwards, that cell was already updated for the current item, so it may already contain copies of it. Adding one more copy is therefore allowed. Going downwards, that cell still holds the value from before this item, so the item is used at most once.

</details>

<details>
<summary><strong>Q2. In Coin Change II, what changes if you swap the two loops?</strong></summary>

With coins outside, I count combinations, because every combination is built in one fixed coin order. With the amount outside, `dp[a]` splits the ways by their last coin, so I count ordered sequences. For coins 1 and 2 and amount 3, the results are 2 and 3. In Coin Change, where I want a minimum, both nestings give the same answer.

</details>

<details>
<summary><strong>Q3. Is O(kinds * amount) polynomial time?</strong></summary>

No, it is pseudo-polynomial. It grows with the value of `amount`, but the input needs only about `log2(amount)` bits to write that number. So the DP is fast for amounts that fit in an array and unusable for an amount like 10^12.

</details>

<details>
<summary><strong>Q4. When does greedy work for coin change?</strong></summary>

It works for some coin sets, such as 1, 5, 10, 25, but not for every set. With 1, 3, 4 and amount 6, greedy uses three coins and the best uses two. If the coins are arbitrary input, I use DP, and I would only use greedy with a proof for that fixed set.

</details>

<details>
<summary><strong>Q5. How do you handle a limited number of copies?</strong></summary>

For a maximum or a yes or no question, I split each count into bundles of 1, 2, 4 and so on plus a remainder, and run 0/1 knapsack on the bundles. That turns `c` items into about `log2(c) + 1` items. For counting ways, bundles count some choices twice, so I use a running sum over cells that differ by `w`.

</details>
