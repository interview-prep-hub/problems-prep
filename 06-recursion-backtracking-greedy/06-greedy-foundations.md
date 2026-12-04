# Greedy Foundations

> **Level:** Intermediate · **Priority:** T1 · **Time:** 240 min · **Read first:** [Sorting with a custom order](../04-sorting-searching/05-custom-sorting.md), [Top K with heaps](../05-core-patterns/14-top-k-and-heaps.md) · **Next:** [Classic greedy algorithms](07-greedy-classics.md)

A greedy algorithm builds an answer one step at a time. At each step it takes the choice that looks best now, and it never changes that choice. This chapter teaches how to find such a choice, how to prove it, and how to catch a wrong one.

## Quick revision

- **Greedy:** make the best local choice and never look back.
- It is correct only if you can argue for it. Passing the examples proves nothing.
- **Greedy choice property:** at least one best answer starts with the greedy choice.
- **Optimal substructure:** after that choice, a smaller problem of the same kind is left. The choice plus a best answer to it is a best answer to the whole.
- **Exchange argument:** take any best answer. Swap its choice for the greedy one. Show that it gets no worse.
- **Stays ahead:** after every step, the greedy answer is at least as far along as any other answer.
- **Break a wrong greedy** with a tiny input: ties, or one big item against two smaller ones.
- Coins `{1, 3, 4}`, amount 6: greedy uses 3 coins (4+1+1), the best is 2 (3+3). Arbitrary coins need dynamic programming (DP).
- **Reach with jumps:** `reach = max(reach, i + nums[i])`. You are stuck when `i > reach`.
- **Reach with sums:** values sorted, all sums `0..reach` can be made. If the next value is at most `reach + 1`, add it to `reach`. Otherwise `reach + 1` is a gap.
- **Diminishing gains:** give each unit to the item with the largest gain now, using a max-heap.
- **Regret greedy:** take now, and later undo the worst earlier choice if something better appears.
- **Split into k parts** with a cost per cut: sort the cut costs and take k - 1 of them.
- Most greedy solutions are a sort, a heap or one scan: O(n log n) or O(n).

## How to recognize it

Ask these five questions. If all five answers are yes, use a greedy algorithm.

1. Does the problem ask for a **maximum**, a **minimum**, or **whether something is possible**?
2. Is there a natural order or rule that picks the next choice, such as "smallest first" or "farthest reach"?
3. After the choice, is the rest the **same problem, only smaller**, described by a few numbers?
4. Can you say why the choice never hurts, with an exchange or a stays-ahead argument?
5. Did your attempts to build a small counter-example fail?

| Words or shapes in the problem | What they suggest |
|---|---|
| "maximum number of children, items, pairs", each used once | Sort both sides, match the smallest that fits |
| "you must serve in order", "give change" | One scan, and spend the least flexible resource first |
| "buy and sell as many times as you like" | Add up every gain |
| "maximum jump length", "can you reach" | Reach extension |
| "minimum number of taps, clips, jumps to cover" | Reach extension that counts each new layer |
| "every number from 1 to n can be formed" | Reach with sorted values, and a gap rule |
| "circular route", "find the starting point" | One scan that drops a whole failed segment |
| "partition into as many parts as possible" | Cut as early as the rule allows |
| "groups of consecutive numbers" | The smallest value left is forced to start a group |
| "each neighbour with a higher value gets more" | Two passes, one from each side |
| "at most one swap", "largest number you can get" | Fix the leftmost digit that can improve |
| "add k units one at a time", each gain smaller than the last | Max-heap of gains |
| "pick exactly k items", bonus for variety | Regret greedy |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Fewest coins with any set of values | [Unbounded knapsack](../09-dynamic-programming/05-unbounded-knapsack.md) | The biggest coin can lead to a worse total. |
| Each item taken once, with a weight limit and a value | [0/1 knapsack](../09-dynamic-programming/04-zero-one-knapsack.md) | The best ratio can leave space that nothing fills. |
| "Count the number of ways" | [Counting DP](../09-dynamic-programming/14-counting-and-probability-dp.md) | Greedy follows one path. Counting needs all of them. |
| "List all solutions" | [Backtracking](02-backtracking-subsets.md) | You must visit every answer. |
| A choice blocks its neighbours and each has its own value | [1D dynamic programming](../09-dynamic-programming/02-one-dimensional-dp.md) | Taking the largest value now can block two values that add up to more. |
| Trades with a cooldown or a limit on their number | [State machine DP](../09-dynamic-programming/10-state-machine-dp.md) | A gain taken now can block a larger one later. |
| "Minimize the largest part" | [Binary search on the answer](../04-sorting-searching/07-binary-search-on-answer.md) | You guess the limit, then a greedy scan checks it. |
| Activities, deadlines, merging costs | [Classic greedy algorithms](07-greedy-classics.md) | Still greedy, with well-known rules worth learning by name. |

```mermaid
flowchart TD
    A["Max, min or possible?"] --> B["Guess a local rule"]
    B --> C{"Small counter-example found?"}
    C -->|yes| D["Try another rule, or use DP"]
    C -->|no| E{"Exchange or stays-ahead argument works?"}
    E -->|yes| F["Code the greedy"]
    E -->|no| D
```

## 1. The idea in plain English

You are at a market with 10 coins in your pocket. You want to buy **as many items as possible**. The prices are:

```text
prices = [4, 2, 7, 3]     money = 10
```

You take the cheapest item first. It leaves the most money for the others.

| Step | Cheapest left | Money before | Buy? | Money after | Items |
|---|---|---|---|---|---|
| 1 | 2 | 10 | yes | 8 | 1 |
| 2 | 3 | 8 | yes | 5 | 2 |
| 3 | 4 | 5 | yes | 1 | 3 |
| 4 | 7 | 1 | no, stop | 1 | 3 |

The answer is 3. You never tried other groups of items, and you never returned an item. That is a **greedy algorithm**: a rule picks one choice, you commit to it, and you move on.

Compare it with the other ways to solve an optimization problem. (An **optimization problem** asks for the largest or smallest result.)

| Method | What it does with a choice | Typical cost |
|---|---|---|
| [Backtracking](02-backtracking-subsets.md) | Tries every choice, then undoes it | exponential |
| [Dynamic programming](../09-dynamic-programming/01-dp-from-zero.md) | Considers every choice, but solves each smaller problem once | number of states times choices |
| Greedy | Takes one choice and drops the others | often O(n log n) |

Greedy is the fastest and the shortest to write. The hard part is knowing that it is correct.

## 2. When greedy works

A greedy algorithm is usually justified by two properties.

**Greedy choice property:** there is a best answer that contains the greedy choice. "A best answer" matters. There may be many best answers, and you only need one of them to agree with you.

At the market: take any best shopping list. If it does not contain the cheapest item, swap one of its items for the cheapest one. The count stays the same and the total price does not rise.

**Optimal substructure:** after the greedy choice, what is left is a smaller problem of the same kind. A best answer to it, plus the greedy choice, is a best answer to the whole.

At the market: after you buy the item for 2, you have 8 coins and the prices `[4, 7, 3]`. It is the same question with smaller numbers.

Dynamic programming also needs optimal substructure. The greedy choice property is the extra fact. It lets you solve **one** smaller problem instead of comparing many.

## 3. How to break a wrong greedy

Most greedy ideas that sound right are wrong. So attack your rule before you prove it. A **counter-example** is one input where the rule gives a worse answer than the best one. One is enough to reject the rule.

| Tempting rule | Counter-example | Greedy gets | Best |
|---|---|---|---|
| Fewest coins: take the biggest coin first | coins `{1, 3, 4}`, amount 6 | 3 coins: 4+1+1 | 2 coins: 3+3 |
| Most meetings without overlap: take the shortest first | `[1,5]`, `[4,7]`, `[6,10]` | 1 meeting: `[4,7]` | 2 meetings: the other two |
| 0/1 knapsack, room 10: best value per weight first | (weight 6, value 7), (5, 5), (5, 5) | value 7 | value 10 |

How to find a counter-example quickly:

1. **Use three items.** Make one look best but block the other two.
2. **Use ties.** Give two items the same value for your sorting rule. See if their order changes the result.
3. **Use near halves.** Many rules take one item slightly over half the limit. Then two items of exactly half no longer fit.
4. **Compare with brute force.** Write the slow correct solution, run both on all small inputs, and stop at the first difference. The next section does this for coins.

## 4. Greedy against DP: coin change

You have an unlimited supply of some coins. Make an amount with as few coins as possible ([LeetCode 322](https://leetcode.com/problems/coin-change/)).

- **Greedy:** take the largest coin that still fits. Repeat.
- **DP:** for every amount from 1 upwards, try **every** coin as the last one. `best[a] = 1 + min(best[a - coin])`.

For coins `{1, 3, 4}`:

| Amount | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| DP: fewest coins | 0 | 1 | 2 | 1 | 1 | 2 | 2 |
| Greedy: coins used | 0 | 1 | 2 | 1 | 1 | 2 | **3** |

Greedy can also fail completely. With coins `{3, 4}` and amount 6, it takes 4, and then nothing fits the remaining 2. The answer 3+3 exists.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Largest coin first. Returns -1 if it gets stuck. All coins must be positive.
int greedyCoins(vector<int> coins, int amount) {
    sort(coins.rbegin(), coins.rend());
    int used = 0;
    for (int coin : coins) {
        used += amount / coin;
        amount %= coin;
    }
    return amount == 0 ? used : -1;
}

// Tries every coin as the last one. Always correct.
int dpCoins(const vector<int>& coins, int amount) {
    const int INF = INT_MAX / 2;  // room to add 1 without overflow
    vector<int> best(amount + 1, INF);
    best[0] = 0;
    for (int a = 1; a <= amount; a++)
        for (int coin : coins)
            if (coin <= a) best[a] = min(best[a], best[a - coin] + 1);
    return best[amount] == INF ? -1 : best[amount];
}

// The first amount up to limit where the two disagree, or -1 if there is none.
int firstDifference(const vector<int>& coins, int limit) {
    for (int a = 1; a <= limit; a++)
        if (greedyCoins(coins, a) != dpCoins(coins, a)) return a;
    return -1;
}

int main() {
    assert(greedyCoins({1, 3, 4}, 6) == 3);
    assert(dpCoins({1, 3, 4}, 6) == 2);
    assert(greedyCoins({3, 4}, 6) == -1);  // greedy gets stuck
    assert(dpCoins({3, 4}, 6) == 2);
    assert(dpCoins({3, 4}, 5) == -1);      // truly impossible
    assert(dpCoins({3, 4}, 0) == 0);
    assert(firstDifference({1, 3, 4}, 200) == 6);
    assert(firstDifference({1, 5, 10, 25}, 200) == -1);
    cout << "All tests passed\n";
}
```

The coins `{1, 5, 10, 25}` showed no difference. A test up to 200 is not a proof, but a short proof exists. Look at any answer with the fewest coins:

- It has at most 4 coins of 1, because five of them become one 5.
- It has at most 1 coin of 5, because two of them become one 10.
- It has at most 2 coins of 10, because three of them become 25 + 5.
- It cannot have two 10s **and** a 5, because they become one 25.

So its coins below 25 add up to at most 24 (10 + 10 + 4). If the amount is 25 or more, the answer **must** use a 25. That is exactly the greedy choice. The same limits show that a 10 is forced next (at most 5 + 4 = 9 without it), then a 5.

This proof depends on these four values. For coins given as input, use DP.

## 5. How to prove a greedy

### 5.1 Exchange argument

The idea: take any best answer that differs from yours. Change one thing to make it look more like yours. Show that it did not get worse. Repeat until it is your answer.

**Example:** three jobs take 3, 1 and 2 minutes. One worker does them one by one. Choose the order that makes the **sum of finish times** smallest.

| Order | Finish times | Sum |
|---|---|---|
| 3, 1, 2 | 3, 4, 6 | 13 |
| 1, 2, 3 (shortest first) | 1, 3, 6 | 10 |

**Proof.** Say an order has a longer job `a` directly before a shorter job `b`, and this pair starts at time `t`.

```text
before:  ... [ a ][ b ] ...     their finish times: (t + a) + (t + a + b)
after:   ... [ b ][ a ] ...     their finish times: (t + b) + (t + a + b)
```

All other jobs finish at the same time as before. The sum changes by `b - a`, which is negative. So every order with such a pair can be improved. The only order without one is shortest first.

Swap **neighbours** when you can. Only two items change, so the comparison is easy.

### 5.2 Stays ahead

The idea: compare your answer with any other answer step by step. Show that after every step, yours is at least as good by some measure.

**Example:** the market. The measure is money spent after `i` items.

| Items bought | 1 | 2 | 3 |
|---|---|---|---|
| Greedy spent (2, 3, 4) | 2 | 5 | 9 |
| Another list spent (3, 4, 2) | 3 | 7 | 9 |

**Proof.** The greedy list holds the `i` cheapest items after `i` steps. No `i` items can cost less. So if any list of `m` items fits in your money, the `m` cheapest items fit too, and greedy buys at least `m`.

### Which proof to use

| Shape of the answer | Usual proof |
|---|---|
| An order of items, or which item gets which partner | Exchange argument |
| A count of steps, or how far you can get | Stays ahead |
| A fixed bound that no answer can beat | Show the bound, then show that greedy reaches it |

In an interview, two or three sentences are enough: "Suppose a best answer does not take X. I can swap its first choice for X, and nothing gets worse, because..."

## 6. Reach extension

Many greedy solutions keep one number called `reach`: everything up to it is already possible. New items push it forward. When no item can connect to it, you have found a **gap**.

**Example with sums.** All values are positive. What is the smallest sum that **no** subset of `values` can make? (A **subset** is any choice of the values, each used at most once.) Sort the values and keep this promise: every sum from 0 to `reach` can be made.

```text
values = [1, 2, 4, 11, 20]
```

| Next value | At most reach + 1? | reach after | Sums you can make |
|---|---|---|---|
| (start) | | 0 | 0 |
| 1 | 1 <= 1, yes | 1 | 0 to 1 |
| 2 | 2 <= 2, yes | 3 | 0 to 3 |
| 4 | 4 <= 4, yes | 7 | 0 to 7 |
| 11 | 11 <= 8, **no** | 7 | 8 is a gap |

The rule is right in both directions:

- **If `value <= reach + 1`:** without it you make `0..reach`. With it you make `value..value + reach`. The two blocks touch or overlap, so together they give `0..reach + value`.
- **If `value > reach + 1`:** the earlier values add up to only `reach`. Any sum that uses this value or a later one is at least `value`, because the list is sorted. So nothing makes `reach + 1`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// All values must be positive.
long long smallestMissingSum(vector<int> values) {
    sort(values.begin(), values.end());
    long long reach = 0;  // every sum in 0..reach can be made
    for (int value : values) {
        if (value > reach + 1) break;  // later values are even larger
        reach += value;
    }
    return reach + 1;
}

int main() {
    assert(smallestMissingSum({1, 2, 4, 11, 20}) == 8);
    assert(smallestMissingSum({20, 4, 1, 11, 2}) == 8);  // order of input does not matter
    assert(smallestMissingSum({}) == 1);
    assert(smallestMissingSum({2, 3}) == 1);             // the gap is at the very start
    assert(smallestMissingSum({1, 1, 1, 1}) == 5);
    assert(smallestMissingSum({1, 2, 4, 8}) == 16);
    cout << "All tests passed\n";
}
```

The cost is O(n log n) time for the sort. The same idea has three forms:

| Form | You can use the next item if | New reach |
|---|---|---|
| Jumps along an array (P6, P7) | its index `i <= reach` | `max(reach, i + nums[i])` |
| Covering a line with intervals (P15) | its left end `<= reach` | `max(reach, right end)` |
| Making sums (P16) | its value `<= reach + 1` | `reach + value` |

Intervals and jumps take a **maximum**. Sums **add**, because you may use all the values together.

## 7. Greedy shapes

| Shape | The rule | Solved in |
|---|---|---|
| Sort and match | Give the smallest thing that works | P1 |
| Keep flexibility | Spend the least useful resource first | P2 |
| Best effect first | Make the change that helps most | P3, P4, P11 |
| Collect every gain | Take each step that is positive | P5 |
| Reach extension | Push the boundary as far as possible | P6, P7, P15, P16 |
| Drop a failed block | One failure rules out many starts | P8 |
| Cut as early as allowed | Close a part the moment it is legal | P9 |
| Filter, then take all | Remove what can only hurt | P10 |
| Forced move | The smallest item has only one possible use | P12 |
| Extend before you start | Prefer the choice that needs nothing more | P13 |
| Two passes | Satisfy the left side, then the right side | P14 |

Three more shapes are not in this table. Each gets a short section.

### 7.1 Largest gain first, with a heap

**What it is:** you hand out identical units one at a time. Each unit goes where it raises the total the most **now**. A [max-heap](../07-trees/11-heap-from-zero.md) finds that place.

**Example** ([LeetCode 1792](https://leetcode.com/problems/maximum-average-pass-ratio/)): each class is `[pass, total]`. Add 2 students who will surely pass, to make the average pass ratio as large as possible.

| Class | Gain at the start | Gain after student 1 | Class after student 2 |
|---|---|---|---|
| `[1, 2]` | 2/3 - 1/2 = **0.167** | 3/4 - 2/3 = **0.083** | `[3, 4]` |
| `[3, 5]` | 4/6 - 3/5 = 0.067 | 0.067 | `[3, 5]` |
| `[2, 2]` | 3/3 - 2/2 = 0 | 0 | `[2, 2]` |

Both students join `[1, 2]`, because it has the largest gain each time. The answer is (3/4 + 3/5 + 2/2) / 3 = 0.7833.

**When it applies:** each place has **diminishing gains**, so its next unit never gains more than its previous one. Here the gain is `(total - pass) / (total * (total + 1))`. The top part stays the same as students join and the bottom part grows. If a gain could grow later, for example a bonus after three units, this greedy fails.

**Why it is safe:** list the gains of every unit at every place. No answer with k units can beat the k largest gains in that list. Gains at one place never rise, so the largest gain on offer now is always the largest one left in the list. The heap therefore collects exactly the k largest.

Choosing the **lowest ratio** is the wrong rule. For `[1, 100]` the gain is under 0.01, while for `[1, 2]` it is 0.167.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    double maxAverageRatio(vector<vector<int>>& classes, int extraStudents) {
        auto gain = [](int pass, int total) {
            return (pass + 1.0) / (total + 1) - 1.0 * pass / total;
        };
        priority_queue<tuple<double, int, int>> heap;  // largest gain on top
        for (auto& c : classes) heap.push({gain(c[0], c[1]), c[0], c[1]});
        while (extraStudents-- > 0) {
            auto [oldGain, pass, total] = heap.top();
            heap.pop();
            heap.push({gain(pass + 1, total + 1), pass + 1, total + 1});
        }
        double sum = 0;
        while (!heap.empty()) {
            auto [lastGain, pass, total] = heap.top();
            heap.pop();
            sum += 1.0 * pass / total;
        }
        return sum / classes.size();
    }
};

int main() {
    Solution solution;
    vector<vector<int>> classes = {{1, 2}, {3, 5}, {2, 2}};
    assert(fabs(solution.maxAverageRatio(classes, 2) - 2.35 / 3) < 1e-9);
    vector<vector<int>> full = {{2, 2}};
    assert(fabs(solution.maxAverageRatio(full, 5) - 1.0) < 1e-9);
    vector<vector<int>> trap = {{1, 100}, {1, 2}};  // the lowest ratio is the wrong target
    assert(fabs(solution.maxAverageRatio(trap, 1) - (0.01 + 2.0 / 3) / 2) < 1e-9);
    cout << "All tests passed\n";
}
```

The cost is O((n + k) log n) time for n classes and k students, and O(n) space.

### 7.2 Regret greedy

**What it is:** take the obvious choice now, and remember which choices are the weakest. When a later item offers something new, **undo** the weakest choice and take the new item.

**Example** ([LeetCode 2813](https://leetcode.com/problems/maximum-elegance-of-a-k-length-subsequence/)): items are `[profit, category]`. Pick exactly k. The score is the total profit plus the **square** of the number of different categories.

With `k = 2`, sorted by profit: `[10,1]`, `[5,1]`, `[3,2]`.

| Step | Chosen profits | Categories | Score | Spare (safe to drop) |
|---|---|---|---|---|
| Take the top 2 | 10, 5 | 1 | 15 + 1 = 16 | 5 |
| See `[3,2]`: drop 5, take 3 | 10, 3 | 2 | 13 + 4 = **17** | none |

The rules, with their reasons:

- Only swap in an item with a **new** category. A repeated one adds less profit and no category.
- Only drop a **spare** item, one whose category stays chosen. Then the category count rises by exactly 1.
- Drop the smallest spare. They are pushed in falling order of profit, so a stack gives it.
- Keep the best score seen, because a later swap can cost more profit than it gains.

A choice with fewer categories than the first one cannot win, because the first one already has the most profit.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    long long findMaximumElegance(vector<vector<int>>& items, int k) {
        sort(items.rbegin(), items.rend());  // largest profit first
        unordered_set<int> seen;
        stack<int> spare;  // profits whose category is chosen more than once
        long long total = 0, best = 0;
        for (int i = 0; i < (int)items.size(); i++) {
            int profit = items[i][0], category = items[i][1];
            if (i < k) {
                total += profit;
                if (!seen.insert(category).second) spare.push(profit);
            } else if (!spare.empty() && !seen.count(category)) {
                total += profit - spare.top();
                spare.pop();
                seen.insert(category);
            }
            long long distinct = seen.size();
            if (i >= k - 1) best = max(best, total + distinct * distinct);
        }
        return best;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> a = {{3, 2}, {5, 1}, {10, 1}};
    assert(solution.findMaximumElegance(a, 2) == 17);
    vector<vector<int>> same = {{1, 1}, {2, 1}, {3, 1}};
    assert(solution.findMaximumElegance(same, 3) == 7);
    vector<vector<int>> costly = {{10, 1}, {9, 1}, {1, 2}};  // swapping would lose
    assert(solution.findMaximumElegance(costly, 2) == 20);
    cout << "All tests passed\n";
}
```

The cost is O(n log n) time for the sort (the hash set is O(1) on average) and O(n) space. The same "take now, regret later" idea solves Course Schedule III, with a heap, in [Classic greedy algorithms](07-greedy-classics.md).

### 7.3 Sort the cost of each cut

**What it is:** you split a line into k parts, which means choosing k - 1 cut points. If each cut point adds its own cost, whatever the other cuts are, sort the costs and take the k - 1 you like best.

**Example** ([LeetCode 2551](https://leetcode.com/problems/put-marbles-in-bags/)): split the weights into k contiguous bags (each bag is a non-empty block of neighbours). A bag costs its first weight plus its last weight. Find the largest total minus the smallest total.

```text
weights = [1 | 3 | 5 | 1]     k = 2, so choose 1 cut
cut cost:    4   8   6        (the two neighbours of the cut)
```

Every total is `first weight + last weight + chosen cut costs`. The first part is fixed. The smallest total is 2 + 4 = 6, the largest is 2 + 8 = 10, and the difference is 4.

**When it applies:** the total is a fixed part plus one separate cost per cut, and any set of cuts is allowed. If a part's cost depends on everything inside it, such as the square of its sum, the cuts affect each other. Then you need DP.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    long long putMarbles(vector<int>& weights, int k) {
        vector<long long> cut;
        for (int i = 0; i + 1 < (int)weights.size(); i++)
            cut.push_back((long long)weights[i] + weights[i + 1]);
        sort(cut.begin(), cut.end());
        long long difference = 0;  // the fixed first and last weights cancel out
        for (int i = 0; i < k - 1; i++) difference += cut[cut.size() - 1 - i] - cut[i];
        return difference;
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 3, 5, 1}, b = {1, 3}, c = {5}, d = {1, 4, 2, 5, 2};
    assert(solution.putMarbles(a, 2) == 4);
    assert(solution.putMarbles(b, 2) == 0);  // only one way to split
    assert(solution.putMarbles(c, 1) == 0);  // no cuts at all
    assert(solution.putMarbles(d, 3) == 3);  // costs 5 6 7 7: (7 + 7) - (5 + 6)
    cout << "All tests passed\n";
}
```

The cost is O(n log n) time and O(n) space.

## 8. Matroids: a general reason greedy works

You will rarely need this word in an interview. It explains why one family of greedy algorithms is always right.

You have items with weights of zero or more, and a rule that says which sets are **allowed**. The rule forms a **matroid** when:

1. The empty set is allowed.
2. Every subset of an allowed set is allowed.
3. **Exchange:** if allowed set `A` is smaller than allowed set `B`, some item of `B` that is not in `A` can be added to `A`.

For such a family, this greedy always finds an allowed set of largest total weight: go through the items from heavy to light, and keep each one if the set stays allowed. When rules 1 and 2 hold but rule 3 fails, some choice of weights makes this greedy lose.

| Allowed sets | Matroid? |
|---|---|
| Any set of at most k items | Yes. Greedy takes the k heaviest. |
| Edges of a graph that form no cycle | Yes. This explains Kruskal's [minimum spanning tree](../08-graphs/11-minimum-spanning-tree.md). |
| Time intervals that do not overlap | **No.** |

Kruskal wants the **smallest** total. Give each edge the weight `C - cost`, where `C` is larger than every cost. In a connected graph, all spanning trees have the same number of edges. So the heaviest tree is the cheapest tree, and heavy-first means cheap-first.

For intervals, take `A = {[1,4]}` and `B = {[1,2], [3,4]}`. Neither interval of `B` can join `A`. With weights 3 for `[1,4]` and 2 for each short one, heavy-first gets 3 while the best is 4.

Matroids are not the only reason a greedy can work. Picking the **most** intervals by earliest end is correct, and it has its own exchange proof.

## 9. Solved problems

### P1. Assign Cookies ([LeetCode 455](https://leetcode.com/problems/assign-cookies/), Easy)

**Problem:** Child `i` is happy with a cookie of size at least `g[i]`. Each child gets at most one cookie, and each cookie is used once. Find the largest number of happy children.

**Example:** `g = [2, 1, 4]`, `s = [1, 3, 1, 2]` gives `2`. No cookie is large enough for greed 4.

**Pattern:** Greedy, Sorting

**How to recognize it:** "Maximum number" of matches between two lists, and a match only needs `size >= greed`.

**Brute force:** Try every way to hand out cookies. The number of ways grows exponentially.

**Key idea:** Go through cookies from small to large. Give each one to the least greedy child still waiting, if it fits. If it does not fit that child, it fits nobody, so drop it. If it does fit, using it there is safe. Take a best answer. If this child has a larger cookie there, swap the two cookies, and nobody becomes unhappy. If this child has none, move the cookie to this child. At most one other child loses it, so the count does not drop.

**Dry run:** sorted `g = [1, 2, 4]`, `s = [1, 1, 2, 3]`.

| Cookie | Waiting child's greed | Fits? | Happy |
|---|---|---|---|
| 1 | 1 | yes | 1 |
| 1 | 2 | no, drop | 1 |
| 2 | 2 | yes | 2 |
| 3 | 4 | no, drop | 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int findContentChildren(vector<int>& g, vector<int>& s) {
        sort(g.begin(), g.end());
        sort(s.begin(), s.end());
        int child = 0;  // also the number of happy children
        for (int cookie : s)
            if (child < (int)g.size() && cookie >= g[child]) child++;
        return child;
    }
};

int main() {
    Solution solution;
    vector<int> g = {2, 1, 4}, s = {1, 3, 1, 2};
    assert(solution.findContentChildren(g, s) == 2);
    vector<int> g2 = {1, 2}, none = {};
    assert(solution.findContentChildren(g2, none) == 0);  // no cookies
    vector<int> g3 = {5, 1}, s3 = {5, 1};
    assert(solution.findContentChildren(g3, s3) == 2);    // the big cookie must be saved
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n + m log m) time for n children and m cookies, because of the two sorts. The sorts use O(log n + log m) stack space.

**Follow-up:** "Can you serve the greediest child first?" Yes. Offer that child the largest cookie left. If it is too small, no cookie fits, so skip the child.

### P2. Lemonade Change ([LeetCode 860](https://leetcode.com/problems/lemonade-change/), Easy)

**Problem:** A drink costs 5. Customers pay in order with a 5, 10 or 20 bill. You start with no money. Can you give every customer correct change?

**Example:** `[5, 5, 5, 5, 10, 20, 10]` gives `true`.

**Pattern:** Greedy, Simulation

**How to recognize it:** The order is fixed, and the only decision is which bills to give back.

**Brute force:** Try both ways of paying 15 at every 20 bill. That is exponential.

**Key idea:** For a 20, give back 10 + 5 when you can. A 5 can be change for both a 10 and a 20. A 10 can only help with a 20. So keep the 5s. You never need to remember the 20s, because you cannot give them as change.

**Dry run:**

| Bill | Change given | 5s after | 10s after |
|---|---|---|---|
| 5, 5, 5, 5 | none | 4 | 0 |
| 10 | 5 | 3 | 1 |
| 20 | 10 + 5 | 2 | 0 |
| 10 | 5 | 1 | 1 |

If you pay the 20 with three 5s, you hold no 5 when the last 10 arrives.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool lemonadeChange(vector<int>& bills) {
        int five = 0, ten = 0;
        for (int bill : bills) {
            if (bill == 5) five++;
            else if (bill == 10) five--, ten++;
            else if (ten > 0) ten--, five--;  // keep 5s, they are more flexible
            else five -= 3;
            if (five < 0) return false;
        }
        return true;
    }
};

int main() {
    Solution solution;
    vector<int> a = {5, 5, 5, 5, 10, 20, 10}, b = {5, 5, 10, 10, 20}, c = {10}, d = {5, 5, 5, 20};
    assert(solution.lemonadeChange(a));
    assert(!solution.lemonadeChange(b));  // only 10s are left for a change of 15
    assert(!solution.lemonadeChange(c));  // the first customer needs change
    assert(solution.lemonadeChange(d));   // three 5s are the only way
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one step per customer. O(1) space, two counters.

### P3. Maximize Sum Of Array After K Negations ([LeetCode 1005](https://leetcode.com/problems/maximize-sum-of-array-after-k-negations/), Easy)

**Problem:** Exactly `k` times, pick an index and flip the sign of its value. You may pick an index again. Find the largest possible sum.

**Example:** `nums = [2, -3, -1, 5, -4]`, `k = 2` gives `13`. Flip -4 and -3.

**Pattern:** Greedy, Sorting

**How to recognize it:** A fixed number of identical operations, and the goal is a maximum sum.

**Brute force:** Try all n choices for each of the k flips, and add up each result: O(n^k * n).

**Key idea:** Flipping a negative `x` adds `2|x|`, so flip the most negative values first. If flips remain after no negative is left, pairs of them can cancel on one index. If one flip is left over, it must be used: apply it to the smallest value.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int largestSumAfterKNegations(vector<int>& nums, int k) {
        sort(nums.begin(), nums.end());
        for (int& x : nums)
            if (x < 0 && k > 0) x = -x, k--;
        int sum = accumulate(nums.begin(), nums.end(), 0);  // the limits keep this small
        // If flips remain, nothing is negative, so the minimum is the cheapest to lose.
        if (k % 2 == 1) sum -= 2 * *min_element(nums.begin(), nums.end());
        return sum;
    }
};

int main() {
    Solution solution;
    vector<int> a = {2, -3, -1, 5, -4}, b = {3, -1, 0, 2}, c = {-2, 5}, d = {7};
    assert(solution.largestSumAfterKNegations(a, 2) == 13);
    assert(solution.largestSumAfterKNegations(b, 3) == 6);  // spare flips go to the 0
    assert(solution.largestSumAfterKNegations(c, 2) == 3);  // the flipped 2 is flipped back
    assert(solution.largestSumAfterKNegations(d, 1) == -7);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for the sort, and O(log n) stack space inside it.

**Edge cases:** `k` much larger than n; a zero in the array, which absorbs any spare flip.

### P4. Minimum Sum of Four Digit Number After Splitting Digits ([LeetCode 2160](https://leetcode.com/problems/minimum-sum-of-four-digit-number-after-splitting-digits/), Easy)

**Problem:** Use all four digits of `num` to form two numbers, leading zeros allowed. Find the smallest possible sum of the two.

**Example:** `num = 2932` gives `52`, as 29 + 23.

**Pattern:** Greedy, Sorting

**How to recognize it:** You arrange digits to make a total as small as possible. Each position has a fixed weight.

**Brute force:** Try all 24 orders of the digits and every split point. It works here, but not for long inputs.

**Key idea:** Make two numbers of two digits. A split of three and one is never better: move the hundreds digit in front of the single digit, and it counts 10 instead of 100. Then the two tens places weigh 10 each, so they get the two smallest digits.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minimumSum(int num) {
        string digits = to_string(num);
        sort(digits.begin(), digits.end());
        int tens = (digits[0] - '0') + (digits[1] - '0');  // smallest digits, heaviest places
        int ones = (digits[2] - '0') + (digits[3] - '0');
        return 10 * tens + ones;
    }
};

int main() {
    Solution solution;
    assert(solution.minimumSum(2932) == 52);
    assert(solution.minimumSum(4009) == 13);   // zeros take the tens places
    assert(solution.minimumSum(1000) == 1);
    assert(solution.minimumSum(9999) == 198);
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time and space, because there are always four digits.

**Follow-up:** "What if there are n digits?" Sort them and deal them in turn to the two numbers, smallest first. Build the numbers as strings, since they may not fit in any integer type.

### P5. Best Time to Buy and Sell Stock II ([LeetCode 122](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/), Medium)

**Problem:** You know the price on each day. You may trade many times but hold at most one share. Selling and buying on the same day is allowed. Find the largest profit.

**Example:** `[7, 1, 5, 3, 6, 4]` gives `7`: (5 - 1) + (6 - 3).

**Pattern:** Greedy

**How to recognize it:** Unlimited trades, with no fee and no waiting time. One decision does not limit later ones.

**Brute force:** Try buy, sell or wait on every day: exponential.

**Key idea:** A trade from day `i` to day `j` earns the sum of the daily changes between them. Trades do not overlap, so no plan can earn more than the sum of all **positive** changes. Holding the share on exactly the rising days earns that sum.

**Dry run:**

| Day's price | 7 | 1 | 5 | 3 | 6 | 4 |
|---|---|---|---|---|---|---|
| Change | (none) | -6 | +4 | -2 | +3 | -2 |
| Profit so far | 0 | 0 | 4 | 4 | 7 | 7 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxProfit(vector<int>& prices) {
        int profit = 0;
        for (int day = 1; day < (int)prices.size(); day++)
            profit += max(0, prices[day] - prices[day - 1]);  // skip falling days
        return profit;
    }
};

int main() {
    Solution solution;
    vector<int> a = {7, 1, 5, 3, 6, 4}, b = {1, 2, 3, 4, 5}, c = {7, 6, 4, 3, 1}, d = {5};
    assert(solution.maxProfit(a) == 7);
    assert(solution.maxProfit(b) == 4);  // many small gains equal one long trade
    assert(solution.maxProfit(c) == 0);
    assert(solution.maxProfit(d) == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one pass. O(1) space.

**Follow-up:** "Add a fee per trade, or a rest day after selling." Now small gains are not free, so use [state machine DP](../09-dynamic-programming/10-state-machine-dp.md).

### P6. Jump Game ([LeetCode 55](https://leetcode.com/problems/jump-game/), Medium)

**Problem:** You start at index 0. From index `i` you may jump forward by at most `nums[i]`. Can you reach the last index?

**Example:** `[3, 2, 1, 0, 4]` gives `false`. Every path stops at index 3.

**Pattern:** Greedy reach extension

**How to recognize it:** "Maximum jump length" and a yes or no question about reaching the end.

**Brute force:** Try every jump length from every index: exponential. DP over the indexes is O(n^2).

**Key idea:** A shorter jump is always allowed. So the reachable indexes form one block, `0..reach`, with no holes. One number describes them all.

**Dry run:**

| i | `nums[i]` | i <= reach? | reach after |
|---|---|---|---|
| 0 | 3 | yes | 3 |
| 1 | 2 | yes | 3 |
| 2 | 1 | yes | 3 |
| 3 | 0 | yes | 3 |
| 4 | 4 | **no**: return false | |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool canJump(vector<int>& nums) {
        int reach = 0;  // every index in 0..reach can be reached
        for (int i = 0; i < (int)nums.size(); i++) {
            if (i > reach) return false;  // a gap: nothing earlier gets here
            reach = max(reach, i + nums[i]);
        }
        return true;
    }
};

int main() {
    Solution solution;
    vector<int> a = {2, 3, 1, 1, 4}, b = {3, 2, 1, 0, 4}, c = {0}, d = {2, 0, 0};
    assert(solution.canJump(a));
    assert(!solution.canJump(b));
    assert(solution.canJump(c));  // already at the end
    assert(solution.canJump(d));  // jump over the zero
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one pass. O(1) space.

**Follow-up:** "You may only jump **exactly** `nums[i]`, forwards or backwards." The block has holes now, so search the indexes with [graph traversal](../08-graphs/02-bfs-and-dfs.md).

### P7. Jump Game II ([LeetCode 45](https://leetcode.com/problems/jump-game-ii/), Medium)

**Problem:** Same jumps as P6, and the last index is guaranteed to be reachable. Find the smallest number of jumps.

**Example:** `[2, 3, 1, 1, 4]` gives `2`: index 0 to 1 to 4.

**Pattern:** Greedy reach extension

**How to recognize it:** "Minimum number of jumps", and each position covers a range ahead of it.

**Brute force:** DP where each index updates every index it can jump to: O(n^2).

**Key idea:** Think in layers. `end` is the farthest index reachable with the current number of jumps. While you walk up to `end`, record the farthest index `reach` that one more jump can give. When you arrive at `end`, you must jump again, and the new `end` is `reach`.

This is a stays-ahead proof: after `j` jumps, no strategy can be beyond `end`. So no strategy finishes in fewer layers.

**Dry run:**

| i | i + `nums[i]` | reach | At `end`? | jumps | end |
|---|---|---|---|---|---|
| (start) | | 0 | | 0 | 0 |
| 0 | 2 | 2 | yes | 1 | 2 |
| 1 | 4 | 4 | no | 1 | 2 |
| 2 | 3 | 4 | yes | 2 | 4 |
| 3 | 4 | 4 | no | 2 | 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int jump(vector<int>& nums) {
        int jumps = 0, end = 0, reach = 0;
        // Stop before the last index: standing there needs no more jumps.
        for (int i = 0; i + 1 < (int)nums.size(); i++) {
            reach = max(reach, i + nums[i]);
            if (i == end) {  // the current layer is used up
                jumps++;
                end = reach;
            }
        }
        return jumps;
    }
};

int main() {
    Solution solution;
    vector<int> a = {2, 3, 1, 1, 4}, b = {0}, c = {1, 1, 1, 1}, d = {4, 1, 1, 1, 1};
    assert(solution.jump(a) == 2);
    assert(solution.jump(b) == 0);  // one element
    assert(solution.jump(c) == 3);
    assert(solution.jump(d) == 1);  // exactly reaches the end
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time and O(1) space.

**Edge cases:** if the end could be unreachable, return -1 when `reach <= i` at the end of a layer, as P15 does.

### P8. Gas Station ([LeetCode 134](https://leetcode.com/problems/gas-station/), Medium)

**Problem:** Stations stand on a circle. Station `i` gives `gas[i]`, and driving to the next one costs `cost[i]`. You start with an empty tank. Return a station from which you can drive one full circle, or -1.

**Example:** `gas = [1,2,3,4,5]`, `cost = [3,4,5,1,2]` gives `3`.

**Pattern:** Greedy

**How to recognize it:** A circular route and "find the starting point". Each stop adds a net gain or loss.

**Brute force:** Simulate a lap from every station: O(n^2).

**Key idea:** Let `change = gas[i] - cost[i]`.

- If you start at `s` and first run out after station `i`, no station between `s` and `i` works either. You arrived at each of them with zero or more fuel. Starting there with zero cannot do better. So jump to `i + 1`.
- If the sum of all changes is negative, no start works.
- Otherwise the last start works. It reaches the end of the array with some fuel `T`. The earlier part splits into failed blocks, each with a negative sum. Inside a block, the running sum is not negative until its last station. So your lowest fuel is at the end of a block. It equals `T` plus the blocks passed, which is at least `T` plus **all** blocks, the total, which is not negative.

**Dry run:**

| i | change | tank after adding | Failed? | start | tank kept |
|---|---|---|---|---|---|
| 0 | -2 | -2 | yes | 1 | 0 |
| 1 | -2 | -2 | yes | 2 | 0 |
| 2 | -2 | -2 | yes | 3 | 0 |
| 3 | 3 | 3 | no | 3 | 3 |
| 4 | 3 | 6 | no | 3 | 6 |

The total is 0, so station 3 is the answer.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int canCompleteCircuit(vector<int>& gas, vector<int>& cost) {
        int total = 0, tank = 0, start = 0;
        for (int i = 0; i < (int)gas.size(); i++) {
            total += gas[i] - cost[i];
            tank += gas[i] - cost[i];
            if (tank < 0) {  // no station in start..i can be the answer
                start = i + 1;
                tank = 0;
            }
        }
        return total >= 0 ? start : -1;
    }
};

int main() {
    Solution solution;
    vector<int> g = {1, 2, 3, 4, 5}, c = {3, 4, 5, 1, 2};
    assert(solution.canCompleteCircuit(g, c) == 3);
    vector<int> g2 = {2, 3, 4}, c2 = {3, 4, 3};
    assert(solution.canCompleteCircuit(g2, c2) == -1);  // total is negative
    vector<int> g3 = {2}, c3 = {2};
    assert(solution.canCompleteCircuit(g3, c3) == 0);   // exactly enough
    vector<int> g4 = {5, 1, 2, 3, 4}, c4 = {4, 4, 1, 5, 1};
    assert(solution.canCompleteCircuit(g4, c4) == 4);   // the start moves twice
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one pass. O(1) space.

### P9. Partition Labels ([LeetCode 763](https://leetcode.com/problems/partition-labels/), Medium)

**Problem:** Cut a string into as many pieces as possible so that no letter appears in two pieces. Return the piece lengths.

**Example:** `"abacdcde"` gives `[3, 4, 1]`: `"aba"`, `"cdcd"`, `"e"`.

**Pattern:** Greedy

**How to recognize it:** "As many parts as possible", and each letter forces its first and last copy into one part.

**Brute force:** Try every set of cuts: exponential.

**Key idea:** A piece that contains a letter must extend to that letter's **last** position. Keep `end`, the farthest last position seen. When `i` reaches `end`, cut. Cutting at once is safe, because it only leaves more room for later cuts.

**Dry run:**

| i | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| letter | a | b | a | c | d | c | d | e |
| its last position | 2 | 1 | 2 | 5 | 6 | 5 | 6 | 7 |
| end | 2 | 2 | 2 | 5 | 6 | 6 | 6 | 7 |
| cut, with length | | | 3 | | | | 4 | 1 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> partitionLabels(string s) {
        vector<int> last(26, 0);
        for (int i = 0; i < (int)s.size(); i++) last[s[i] - 'a'] = i;
        vector<int> sizes;
        int start = 0, end = 0;
        for (int i = 0; i < (int)s.size(); i++) {
            end = max(end, last[s[i] - 'a']);
            if (i == end) {  // no letter in this piece appears later
                sizes.push_back(i - start + 1);
                start = i + 1;
            }
        }
        return sizes;
    }
};

int main() {
    Solution solution;
    assert((solution.partitionLabels("abacdcde") == vector<int>{3, 4, 1}));
    assert((solution.partitionLabels("ababcbacadefegdehijhklij") == vector<int>{9, 7, 8}));
    assert((solution.partitionLabels("eccbbbbdec") == vector<int>{10}));  // one letter ties all
    assert((solution.partitionLabels("a") == vector<int>{1}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, two passes. O(1) extra space for 26 positions, not counting the output.

**Follow-up:** This is [merging intervals](../05-core-patterns/09-merge-intervals.md) in disguise: each letter is the interval from its first to its last position.

### P10. Merge Triplets to Form Target Triplet ([LeetCode 1899](https://leetcode.com/problems/merge-triplets-to-form-target-triplet/), Medium)

**Problem:** You may replace a triplet by the position-by-position maximum of itself and another triplet, any number of times. Can some triplet become `target`?

**Example:** `[[2,5,3], [1,8,4], [1,7,5]]` with target `[2,7,5]` gives `true`: merge the first and the third.

**Pattern:** Greedy

**How to recognize it:** The operation is a maximum, so values only go up and never come back.

**Brute force:** Try every subset of triplets: exponential.

**Key idea:** A triplet with **any** value above the target can never be used. Every other triplet is harmless, so merge them all. Then check whether the result equals the target.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool mergeTriplets(vector<vector<int>>& triplets, vector<int>& target) {
        vector<int> merged(3, 0);
        for (auto& t : triplets) {
            // Using a triplet that overshoots would ruin the result for good.
            if (t[0] > target[0] || t[1] > target[1] || t[2] > target[2]) continue;
            for (int j = 0; j < 3; j++) merged[j] = max(merged[j], t[j]);
        }
        return merged == target;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> a = {{2, 5, 3}, {1, 8, 4}, {1, 7, 5}}, b = {{3, 4, 5}, {4, 5, 6}};
    vector<int> ta = {2, 7, 5}, tb = {3, 2, 5};
    assert(solution.mergeTriplets(a, ta));
    assert(!solution.mergeTriplets(b, tb));  // every triplet overshoots the 2
    vector<vector<int>> c = {{5, 1, 1}, {1, 5, 6}};
    vector<int> tc = {5, 5, 5};
    assert(!solution.mergeTriplets(c, tc));  // the only second 5 comes with a 6
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one pass. O(1) space.

### P11. Maximum Swap ([LeetCode 670](https://leetcode.com/problems/maximum-swap/), Medium)

**Problem:** Swap two digits of a non-negative number at most once to make it as large as possible.

**Example:** `1993` gives `9913`. Swap the 1 with the **last** 9.

**Pattern:** Greedy

**How to recognize it:** "At most one swap" and "largest number". Digits on the left are worth the most.

**Brute force:** Try all pairs of the d digits and build each number: O(d^3).

**Key idea:** Find the leftmost digit that has a larger digit somewhere to its right. Swap it with the largest such digit. If that digit appears twice, take the rightmost copy, so the small digit moves to the least valuable place.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maximumSwap(int num) {
        string s = to_string(num);
        vector<int> last(10, -1);  // last position of each digit
        for (int i = 0; i < (int)s.size(); i++) last[s[i] - '0'] = i;
        for (int i = 0; i < (int)s.size(); i++) {
            for (int digit = 9; digit > s[i] - '0'; digit--) {
                if (last[digit] > i) {
                    swap(s[i], s[last[digit]]);
                    return stoi(s);  // only one swap is allowed
                }
            }
        }
        return num;
    }
};

int main() {
    Solution solution;
    assert(solution.maximumSwap(2736) == 7236);
    assert(solution.maximumSwap(1993) == 9913);
    assert(solution.maximumSwap(98368) == 98863);  // the first two digits cannot improve
    assert(solution.maximumSwap(9973) == 9973);
    assert(solution.maximumSwap(0) == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** O(d) time for d digits, because the inner loop has at most 9 steps. O(d) space.

### P12. Hand of Straights ([LeetCode 846](https://leetcode.com/problems/hand-of-straights/), Medium)

**Problem:** Can the cards be split into groups of `groupSize` cards with consecutive values?

**Example:** `hand = [3,1,2,2,4,3]`, `groupSize = 3` gives `true`: `[1,2,3]` and `[2,3,4]`.

**Pattern:** Greedy, Sorting

**How to recognize it:** "Groups of consecutive values", where every card must be used.

**Brute force:** Try every way to form groups: exponential.

**Key idea:** The smallest card left has no smaller card to follow. So it **must** start a group. If it has `c` copies, they start `c` groups, and each of the next values needs at least `c` copies.

**Dry run:**

| Smallest card left | Copies | Groups taken | Counts of 1, 2, 3, 4 after |
|---|---|---|---|
| 1 | 1 | `1 2 3` | 0, 1, 1, 1 |
| 2 | 1 | `2 3 4` | 0, 0, 0, 0 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool isNStraightHand(vector<int>& hand, int groupSize) {
        if ((int)hand.size() % groupSize != 0) return false;
        map<int, int> count;  // sorted by card value
        for (int card : hand) count[card]++;
        for (auto& [card, copies] : count) {
            if (copies == 0) continue;
            int groups = copies;  // saved, because copies drops to 0 below
            for (int next = card; next < card + groupSize; next++) {
                auto it = count.find(next);
                if (it == count.end() || it->second < groups) return false;
                it->second -= groups;
            }
        }
        return true;
    }
};

int main() {
    Solution solution;
    vector<int> a = {3, 1, 2, 2, 4, 3}, b = {1, 2, 3, 4, 5}, c = {1, 1, 2, 3}, d = {7};
    assert(solution.isNStraightHand(a, 3));
    assert(!solution.isNStraightHand(b, 4));  // 5 cards cannot fill groups of 4
    assert(!solution.isNStraightHand(c, 2));  // two 1s need two 2s
    assert(solution.isNStraightHand(d, 1));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for n cards. Each started value removes at least `groupSize` cards, so the inner loops make O(n) map lookups in total. O(n) space.

### P13. Split Array into Consecutive Subsequences ([LeetCode 659](https://leetcode.com/problems/split-array-into-consecutive-subsequences/), Medium)

**Problem:** Split a sorted array into subsequences of consecutive integers, each of length 3 or more. (A **subsequence** keeps the order and may skip elements.) Is it possible?

**Example:** `[1,2,3,3,4,4,5,5]` gives `true`: `1 2 3 4 5` and `3 4 5`.

**Pattern:** Greedy, Frequency counting

**How to recognize it:** "Consecutive" chains again, as in P12, but "length 3 or more" lets the lengths differ. So each card (one number of the array) has a real choice: join a chain or start one.

**Brute force:** Try both choices for every card: exponential.

**Key idea:** **Extend a chain if you can.** Otherwise start a new one, and take `x`, `x+1` and `x+2` at once, so that no chain is ever too short. Extending is safe: if a best answer starts a new chain at `x` while another chain ends at `x - 1`, you can glue the two into one valid chain.

**Dry run:** repeated cards that an earlier chain already took are skipped.

| Card taken | Action | Chains end at |
|---|---|---|
| 1 | nothing ends at 0: start `1 2 3` | 3 |
| 3 | nothing ends at 2: start `3 4 5` | 3, 5 |
| 4 | a chain ends at 3: extend it | 4, 5 |
| 5 | a chain ends at 4: extend it | 5, 5 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool isPossible(vector<int>& nums) {
        unordered_map<int, int> unused, ends;  // ends[v] = chains whose last card is v
        for (int x : nums) unused[x]++;
        for (int x : nums) {
            if (unused[x] == 0) continue;  // an earlier chain took it
            if (ends[x - 1] > 0) {
                ends[x - 1]--;
                ends[x]++;
            } else if (unused[x + 1] > 0 && unused[x + 2] > 0) {
                unused[x + 1]--;
                unused[x + 2]--;
                ends[x + 2]++;
            } else {
                return false;
            }
            unused[x]--;
        }
        return true;
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 2, 3, 3, 4, 4, 5, 5}, b = {1, 2, 3, 4, 4, 5}, c = {1};
    vector<int> d = {1, 2, 3, 4, 5, 5, 6, 7};
    assert(solution.isPossible(a));
    assert(!solution.isPossible(b));  // the second 4 can only start 4, 5
    assert(!solution.isPossible(c));
    assert(solution.isPossible(d));   // extend with the first 5, start with the second
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time on average, with constant hash map work per card. O(n) space.

**Follow-up:** "The minimum length is k." The same rule works if a new chain takes k cards at once: O(nk) time.

### P14. Candy ([LeetCode 135](https://leetcode.com/problems/candy/), Hard)

**Problem:** Children stand in a line, each with a rating. Every child gets at least one candy, and a child with a higher rating than a neighbour gets more than that neighbour. Find the fewest candies.

**Example:** `ratings = [1, 0, 2]` gives `5`, as `[2, 1, 2]`.

**Pattern:** Greedy, Prefix and suffix scan

**How to recognize it:** Each rule compares **neighbours**, on both sides, and you want the smallest total.

**Brute force:** Give everyone 1, then repeat passes that fix broken rules until none is left. This is O(n^2).

**Key idea:** Handle one side at a time. Going left to right, a child rated above the left neighbour gets one more than that neighbour. Going right to left, do the same for the right neighbour, but keep the **larger** of the two numbers.

Why it is the minimum: each pass gives a number that the child needs at least, because of the rising run on that side. So no valid answer can give less than the larger of the two.

Why that larger number is valid: say a child is rated above the left neighbour. The right pass gives that neighbour only 1. So the neighbour keeps its left-pass number, and the child has at least one more. The other side works the same way.

**Dry run:**

| ratings | 1 | 3 | 4 | 5 | 2 | 1 |
|---|---|---|---|---|---|---|
| after the left pass | 1 | 2 | 3 | 4 | 1 | 1 |
| after the right pass | 1 | 2 | 3 | 4 | 2 | 1 |

The total is 13. At rating 5 the right pass asks for only 3, so the 4 stays.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int candy(vector<int>& ratings) {
        int n = ratings.size();
        vector<int> candies(n, 1);
        for (int i = 1; i < n; i++)
            if (ratings[i] > ratings[i - 1]) candies[i] = candies[i - 1] + 1;
        for (int i = n - 2; i >= 0; i--)
            if (ratings[i] > ratings[i + 1])
                candies[i] = max(candies[i], candies[i + 1] + 1);  // keep the left rule true
        return accumulate(candies.begin(), candies.end(), 0);      // fits in int for n <= 50000
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 0, 2}, b = {1, 2, 2}, c = {1, 3, 4, 5, 2, 1}, d = {7};
    assert(solution.candy(a) == 5);
    assert(solution.candy(b) == 4);   // equal ratings put no rule on each other
    assert(solution.candy(c) == 13);  // the peak needs the longer side
    assert(solution.candy(d) == 1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, two passes. O(n) space for the candy counts.

**Follow-up:** "Use O(1) space." Walk once and count the length of each rising and falling run. Add each run's sum, and give the peak the longer of the two sides.

### P15. Minimum Number of Taps to Open to Water a Garden ([LeetCode 1326](https://leetcode.com/problems/minimum-number-of-taps-to-open-to-water-a-garden/), Hard)

**Problem:** A garden is the line `[0, n]`. Tap `i` waters `[i - ranges[i], i + ranges[i]]`. Find the fewest taps that water the whole line, or -1.

**Example:** `n = 5`, `ranges = [1,2,0,1,2,0]` gives `2`: tap 1 covers up to 3, and tap 4 covers from 2 to the end.

**Pattern:** Greedy reach extension

**How to recognize it:** "Minimum number" of intervals that **cover** a whole segment.

**Brute force:** Try every subset of taps: exponential. DP over taps and positions costs O(n * range).

**Key idea:** For each left end, keep only the interval that goes farthest right. Then it is P7: `farthest[i]` plays the role of `i + nums[i]`. One new case appears: a gap, where nothing reaches past `i`.

**Dry run:** the taps give `farthest = [3, 0, 6, 0, 0, 5]`. (A 0 means that no interval starts there.)

| i | `farthest[i]` | reach | At `end`? | taps | end |
|---|---|---|---|---|---|
| 0 | 3 | 3 | yes | 1 | 3 |
| 1 | 0 | 3 | no | 1 | 3 |
| 2 | 6 | 6 | no | 1 | 3 |
| 3 | 0 | 6 | yes | 2 | 6 |
| 4 | 0 | 6 | no | 2 | 6 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minTaps(int n, vector<int>& ranges) {
        vector<int> farthest(n + 1, 0);
        for (int i = 0; i <= n; i++) {
            int left = max(0, i - ranges[i]);
            farthest[left] = max(farthest[left], i + ranges[i]);
        }
        int taps = 0, end = 0, reach = 0;
        for (int i = 0; i < n; i++) {  // i stands for the segment from i to i + 1
            reach = max(reach, farthest[i]);
            if (i == end) {
                if (reach <= i) return -1;  // nothing waters just after i
                taps++;
                end = reach;
            }
        }
        return taps;
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 2, 0, 1, 2, 0}, b = {3, 4, 1, 1, 0, 0}, c = {0, 0, 0, 0};
    assert(solution.minTaps(5, a) == 2);
    assert(solution.minTaps(5, b) == 1);
    assert(solution.minTaps(3, c) == -1);
    vector<int> d = {1, 0, 0, 1};
    assert(solution.minTaps(3, d) == -1);  // points 0..3 are wet, but not the ground from 1 to 2
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one pass to build and one to cover. O(n) space.

**Edge cases:** watering every whole-number point is not enough. The ground between the points counts too.

### P16. Patching Array ([LeetCode 330](https://leetcode.com/problems/patching-array/), Hard)

**Problem:** Given sorted positive numbers and `n`, add as few numbers as possible so that every value in `[1, n]` is the sum of some elements.

**Example:** `nums = [1, 5, 10]`, `n = 20` gives `2`: add 2 and 4.

**Pattern:** Greedy reach extension

**How to recognize it:** "Every number in `[1, n]` can be formed as a sum" is the reach rule for sums. `n` can be about 2 billion, so DP over the sums is too slow.

**Brute force:** Try sets of added numbers of growing size, and check all sums. Hopeless for large `n`.

**Key idea:** Let `miss` be the smallest sum you cannot make yet (`reach + 1`). If the next number is at most `miss`, use it. If not, you must add some number that is at most `miss`. Adding `miss` itself is best, because it doubles the covered range. No other choice reaches as far, so greedy stays ahead after every patch.

**Dry run:**

| miss before | Next number | Action | miss after |
|---|---|---|---|
| 1 | 1 | use 1 | 2 |
| 2 | 5 | too large: add 2 | 4 |
| 4 | 5 | too large: add 4 | 8 |
| 8 | 5 | use 5 | 13 |
| 13 | 10 | use 10 | 23, which is past 20 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minPatches(vector<int>& nums, int n) {
        long long miss = 1;  // all sums below miss can be made; it can pass the int range
        int i = 0, patches = 0;
        while (miss <= n) {
            if (i < (int)nums.size() && nums[i] <= miss) {
                miss += nums[i++];
            } else {
                miss += miss;  // add the number miss itself
                patches++;
            }
        }
        return patches;
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 3}, b = {1, 5, 10}, c = {1, 2, 2}, d = {2};
    assert(solution.minPatches(a, 6) == 1);
    assert(solution.minPatches(b, 20) == 2);
    assert(solution.minPatches(c, 5) == 0);
    assert(solution.minPatches(d, INT_MAX) == 30);  // add 1, then 4, 8, ..., 2^30
    cout << "All tests passed\n";
}
```

**Complexity:** O(m + log n) time for m numbers: each loop step uses a number or doubles `miss`. O(1) space.

## Common pitfalls

1. **Trusting the examples.** "My rule passed all three samples" is not a reason. Try ties and near halves, or compare with brute force on small inputs.
2. **Sorting by the wrong key.** For "most non-overlapping intervals", sorting by length or by start fails. Sort by the **end**. Write down why your key is right before you code.
3. **Greedy coin change on any coins.** `amount / largest` works for special sets such as `{1, 5, 10, 25}`. For coins given as input, use DP.
4. **Spending the flexible resource.** In Lemonade Change, paying a 20 with three 5s while you hold a 10 can strand a later customer.
5. **Forgetting the impossible case.** A covering loop must check `reach <= i` and return -1. Without the check it returns a count although part of the line is still dry.
6. **Overflow in reach.** In Patching Array, `miss` doubles past the `int` range, so use `long long`. In 7.2, the square of the category count needs it too.
7. **Dropping the wrong item in a regret greedy.** The weakest item overall may be the only one of its category. Drop only what is safe to drop.
8. **A heap without diminishing gains.** If a later unit can gain more than an earlier one, the largest gain now is a trap.

## Practice list

- [ ] [Array Partition](https://leetcode.com/problems/array-partition/) (LeetCode 561, Easy): sort and pair neighbours.
- [ ] [Can Place Flowers](https://leetcode.com/problems/can-place-flowers/) (LeetCode 605, Easy): plant at the first legal spot.
- [ ] [Maximum Units on a Truck](https://leetcode.com/problems/maximum-units-on-a-truck/) (LeetCode 1710, Easy): load the richest boxes first.
- [ ] [Non-overlapping Intervals](https://leetcode.com/problems/non-overlapping-intervals/) (LeetCode 435, Medium): keep the interval that ends first.
- [ ] [Boats to Save People](https://leetcode.com/problems/boats-to-save-people/) (LeetCode 881, Medium): pair the heaviest with the lightest if they fit.
- [ ] [Two City Scheduling](https://leetcode.com/problems/two-city-scheduling/) (LeetCode 1029, Medium): sort by the difference of the two costs.
- [ ] [Video Stitching](https://leetcode.com/problems/video-stitching/) (LeetCode 1024, Medium): P15 with clips.
- [ ] [Maximum Number of Consecutive Values You Can Make](https://leetcode.com/problems/maximum-number-of-consecutive-values-you-can-make/) (LeetCode 1798, Medium): reach with sums.
- [ ] [Valid Parenthesis String](https://leetcode.com/problems/valid-parenthesis-string/) (LeetCode 678, Medium): keep the lowest and highest possible open count.
- [ ] [Largest Number](https://leetcode.com/problems/largest-number/) (LeetCode 179, Medium): compare `a + b` with `b + a`.
- [ ] [Remove K Digits](https://leetcode.com/problems/remove-k-digits/) (LeetCode 402, Medium): delete a digit that is larger than the next one.
- [ ] [IPO](https://leetcode.com/problems/ipo/) (LeetCode 502, Hard): from the affordable projects, take the largest profit.
- [ ] [Set Intersection Size At Least Two](https://leetcode.com/problems/set-intersection-size-at-least-two/) (LeetCode 757, Hard): sort by end and choose points as far right as possible.

## Interview questions

<details>
<summary><strong>Q1. How do you convince yourself that a greedy algorithm is correct?</strong></summary>

First I try to break it with small inputs, especially ties. Then I use an exchange argument: I take a best answer that does not make my choice, swap my choice in, and show that nothing gets worse. For "how far" or "how few steps" questions, I show that greedy stays ahead of any other answer after every step.

</details>

<details>
<summary><strong>Q2. What is the difference between greedy and dynamic programming?</strong></summary>

Both need optimal substructure. Dynamic programming compares all choices at each step and stores the results of smaller problems. Greedy proves that one particular choice is always safe, so it solves only one smaller problem. If I cannot prove that, I use dynamic programming.

</details>

<details>
<summary><strong>Q3. Why does greedy solve the fractional knapsack but not the 0/1 knapsack?</strong></summary>

In the fractional version, I can take part of an item, so the room is always filled with the best value per weight. Swapping any worse material for better material of the same weight gains value. In the 0/1 version an item is all or nothing, so the best ratio may leave room that nothing fills. Then I need dynamic programming.

</details>

<details>
<summary><strong>Q4. In Gas Station, why can you skip every station between the start and the failure?</strong></summary>

I reached each of those stations from the old start with zero or more fuel. Starting there gives exactly zero, so I can never have more fuel than before at any later point. Therefore each of them also fails at or before the same station. That is why one pass is enough.

</details>

<details>
<summary><strong>Q5. Jump Game II takes the farthest reach. Why is the number of jumps minimal?</strong></summary>

I treat the indexes as layers: layer `j` ends at the farthest index that `j` jumps can reach. I compute the next end as the maximum over every index in the current layer. So no sequence of `j` jumps can go beyond my boundary. The first layer that contains the last index therefore gives the minimum.

</details>

<details>
<summary><strong>Q6. What is a matroid, in one answer?</strong></summary>

It is a family of allowed sets that contains the empty set, is closed under taking subsets, and has the exchange property: a smaller allowed set can always grow using an item of a larger one. If all weights are zero or more, taking items from heaviest to lightest while the set stays allowed gives the largest total weight. Forests (edge sets with no cycle) are the classic example, and they explain Kruskal's algorithm.

</details>
