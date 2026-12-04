# DP Optimizations

> **Level:** Expert · **Priority:** T3 · **Time:** 300 min · **Read first:** [Dynamic programming from zero](01-dp-from-zero.md), [Monotonic queue](../05-core-patterns/13-monotonic-queue.md), [Segment tree](../12-advanced-data-structures/01-segment-tree.md) · **Next:** [DP state design tricks](16-dp-state-design-tricks.md)

This chapter shows the standard ways to speed up a slow DP, what each one needs, and how to spot it.

## Quick revision

- First write a correct slow DP. Its time is states times work per state. Speed up the work, usually "try every previous state".
- **Min or max over a window of earlier indices that only moves one way:** [monotonic deque](../05-core-patterns/13-monotonic-queue.md), amortized O(1) per state (averaged over the run).
- **Best earlier state in a range of values:** [segment tree](../12-advanced-data-structures/01-segment-tree.md), O(log n). For prefixes: [Fenwick tree](../12-advanced-data-structures/03-fenwick-tree.md).
- **Convex hull trick:** `dp[i] = min over j of (m[j] * x[i] + b[j])`. Each old state is a line.
- A deque of lines needs sorted slopes and queries. A **Li Chao tree** takes any order.
- **Quadrangle inequality (QI):** `w(a,c) + w(b,d) <= w(a,d) + w(b,c)` for `a <= b <= c <= d`.
- **Divide and conquer:** `dp[g][i] = min dp[g-1][j] + w(j,i)` with QI. O(k n log n).
- **Knuth:** interval DP with QI and a cost that never shrinks on a bigger interval. O(n^2).
- **Sum over subsets (SOS):** for all B-bit masks, total over their submasks (masks using only their 1 bits) in O(B * 2^B). Bit loop outside.
- **Matrix power:** fixed linear recurrence, huge `n`.
- **Slope trick:** store the corners of a convex DP function in a heap.
- **Aliens trick:** replace "exactly k parts" by a fee per part. Needs convexity in k.
- Test every optimized DP against the slow DP on small random inputs.

## How to recognize it

If all four answers are yes, look in the table below.

1. Do you have a correct DP with a clear state and transition?
2. Is it too slow for the limits? For example, `n = 100,000` with an O(n^2) DP.
3. Is the slow part a choice or sum over many states, a huge `n`, or an extra count or value in the state?
4. Does the DP, or its cost formula, have one of the shapes below?

| Shape of the transition | Condition to check | Technique | Total time |
|---|---|---|---|
| `dp[i] = c[i] + max dp[j]`, `j` in `[L(i), R(i)]` | Those `dp[j]` are ready; `L` and `R` never move back | Monotonic deque | O(n) |
| Same, but the range is over **values** or jumps around | Max or sum over one range | Segment tree (Fenwick for sums or prefix max) | O(n log n) |
| `dp[i] = min (m[j] * x[i] + b[j])` | `m` and `b` depend only on `j`, `x` only on `i` | Convex hull trick, Li Chao | O(n) or O(n log X) |
| `dp[g][i] = min dp[g-1][j] + w(j,i)` | `w` satisfies QI | Divide and conquer | O(k n log n) |
| `dp[l][r] = min dp[l][m] + dp[m+1][r] + w(l,r)` | QI, and `w` is monotone on nested intervals | Knuth | O(n^2) |
| `g[mask] = sum of f[sub]` over all submasks | About 20 to 22 bits at most | SOS | O(B * 2^B) |
| `f(n)` is a fixed linear mix of the last `k` values | `n` is huge, `k` is small | [Matrix exponentiation](../11-math-geometry-games/05-matrix-exponentiation.md) | O(k^3 log n) |
| State "(item, value)" with a huge value range | The DP is convex in the value, with straight pieces | Slope trick | O(n log n) |
| "exactly k parts", and `dp[k][i]` is too big | The best answer is convex in `k` | Aliens trick | O(log C) runs of a simpler DP |

| Words in the problem | Think of |
|---|---|
| "chosen indices differ by at most k", "jump at most k steps" | Monotonic deque on the DP |
| "adjacent values differ by at most k" | Segment tree indexed by value |
| "values must not decrease", with a best sum or length | Fenwick tree of prefix maximums |
| cost `(h[i] - h[j])^2`, or `a[j] * b[i]` | Convex hull trick |
| "split into exactly k contiguous groups", `n` in the thousands | Divide and conquer, if the cost passes QI |
| "merge adjacent piles", "cut a stick", `n` in the thousands | Knuth |
| "for every mask, over all its submasks", "AND equals zero" | SOS |
| "n up to 10^18", with a fixed recurrence | Matrix exponentiation |
| "minimum total change to make the array non-decreasing" | Slope trick |
| "exactly k", with `n` and `k` both near 100,000 | Aliens trick, if convex in `k` |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Limits the plain DP passes | The plain DP | A trick adds risk. |
| Maximum of each window, with no DP | [Monotonic queue](../05-core-patterns/13-monotonic-queue.md) | It is the same tool, without a recurrence. |
| Split into `k` blocks, minimize the **largest** block sum | [Binary search on the answer](../04-sorting-searching/07-binary-search-on-answer.md) | A greedy check tests one limit. It needs non-negative values. |
| Strictly increasing subsequence with no extra limit | [LIS with binary search](06-longest-increasing-subsequence.md) | A shorter method exists. |
| Interval DP whose merge cost depends on the split point `m`, such as burst balloons | [Plain interval DP](09-interval-dp.md) | Knuth needs a cost that depends only on `l` and `r`. |

## 1. The idea in plain English

You hire a helper each day, and each one continues the work of one earlier helper. The slow way interviews **all** of them. The fast way keeps a short, ordered list, so the best one is easy to find.

```text
a = [5, 1, 4, 2]       dp[i] = a[i] + max(dp[i-1], dp[i-2])   (missing = 0)
dp = [5, 6, 10, 12]
```

If you look back `k` places, the slow loop costs O(n k). A list of useful candidates costs O(n).

## 2. Range choices: deque or segment tree

- **Monotonic deque:** candidates arrive in order and the window moves one way. Drop a candidate when a newer one is as good, because it also stays longer. See P1 and P3.
- **Segment tree:** the range can be anywhere, for example over values, which arrive in no useful order. See P4. For prefixes only, as in P5, a Fenwick tree is shorter.

## 3. Lines: convex hull trick and Li Chao tree

Open the square in `dp[i] = min over j of (dp[j] + (h[i] - h[j])^2)`:

```text
dp[i] = h[i]^2 + min over j of ( (-2 * h[j]) * h[i]  +  (dp[j] + h[j]^2) )
                                  slope m      x        intercept b
```

Each old state `j` is now a line `y = m*x + b`. Computing `dp[i]` means: **at `x = h[i]`, which line is lowest?**

### A picture of lines

Lines A and C cross, and the lower of the two looks like a roof. A flat line B matters only if it cuts below the top of the roof.

```text
 B is useful                        B is useless
                                    -------------------   B
           .                                 .
          / \                               / \
   ------*---*------   B                   /   \
        /     \                           /     \
    A /         \ C                   A /         \ C
```

With numbers: A is `y = x` and C is `y = 10 - x`. They cross at `(5, 5)`. The line `y = 4` is lowest from `x = 4` to `x = 6`. The line `y = 6` is never lowest.

You only need the lines that are lowest somewhere. They form the **lower envelope** (hull). A **monotone deque of lines** needs slopes and queries in sorted order, and costs amortized O(1) per operation. With sorted slopes only, binary search the hull. A **Li Chao tree** takes any order, for integer `x` in a known range. P6 builds the deque. For a maximum, store `-m` and `-b` and negate the answer.

### Li Chao tree

It is a segment tree over the `x` values. Each node keeps **one** line. To insert a line at a node:

1. Compare the new line with the stored line at the middle `x`. Keep the winner in the node. The loser moves on.
2. Two straight lines cross at most once. So the loser can still win on **one** side only. Check the left end and the right end, and go to that side.

A query walks from the root to the leaf of `x` and takes the lowest value among the lines it passes. Here is the state after each operation, for `x` in `[0, 7]`:

```text
insert A: y = x       [0,7]=A
insert C: y = 10 - x  [0,7]=A                    (A wins at mid 3; C wins at 7)
                      [4,7]=C
insert B: y = 4       [0,7]=A                    (A wins at mid 3; B wins at 7)
                      [4,7]=B                    (B beats C at mid 5; C wins at 7)
                      [6,7]=C
query(2) -> 2         A=2
query(5) -> 4         A=5, B=4
query(7) -> 3         A=7, B=4, C=3
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Line {
    long long m = 0, b = LLONG_MAX;  // the default is an "empty" line that never wins
    long long at(long long x) const { return m * x + b; }
};

class LiChaoTree {  // minimum, integer x in [0, size - 1]; the caller keeps m*x+b in range
    int size;
    vector<Line> tree;

    void insert(int node, int lo, int hi, Line line) {
        int mid = (lo + hi) / 2;
        if (line.at(mid) < tree[node].at(mid)) swap(line, tree[node]);
        if (lo == hi) return;
        if (line.at(lo) < tree[node].at(lo)) insert(2 * node, lo, mid, line);
        else if (line.at(hi) < tree[node].at(hi)) insert(2 * node + 1, mid + 1, hi, line);
    }

public:
    explicit LiChaoTree(int n) : size(n), tree(4 * n) {}  // needs n >= 1
    void insert(long long m, long long b) { insert(1, 0, size - 1, Line{m, b}); }
    long long query(int x) const {  // LLONG_MAX if no line was inserted
        int node = 1, lo = 0, hi = size - 1;
        long long best = tree[node].at(x);
        while (lo < hi) {
            int mid = (lo + hi) / 2;
            if (x <= mid) { node = 2 * node; hi = mid; }
            else { node = 2 * node + 1; lo = mid + 1; }
            best = min(best, tree[node].at(x));
        }
        return best;
    }
};

int main() {
    LiChaoTree t(8);
    assert(t.query(3) == LLONG_MAX);                  // empty tree
    t.insert(1, 0); t.insert(-1, 10); t.insert(0, 4);  // A, C, B
    assert(t.query(2) == 2 && t.query(5) == 4 && t.query(7) == 3);

    mt19937 rng(7);  // fixed seed; sizes start at 1
    for (int round = 0; round < 200; round++) {
        int n = rng() % 20 + 1;
        LiChaoTree tree(n);
        vector<long long> best(n, LLONG_MAX);  // the simple model
        for (int step = 0; step < 15; step++) {
            int m = (int)(rng() % 21) - 10, b = (int)(rng() % 201) - 100;
            tree.insert(m, b);
            for (int x = 0; x < n; x++) {
                best[x] = min(best[x], (long long)m * x + b);
                assert(tree.query(x) == best[x]);
            }
        }
    }
    cout << "All tests passed\n";
}
```

Each insert or query follows one path: O(log X). Space is O(X). For huge or scattered `x`, build it over the sorted query points (known in advance).

## 4. The quadrangle inequality: two optimizations

Let `w(l, r)` be the cost of one block from `l` to `r`. **QI** says, for `a <= b <= c <= d`:

```text
w(a,c) + w(b,d)  <=  w(a,d) + w(b,c)
   two crossing         one wide and one narrow
```

Example: `w = (block sum)^2`. Cut `a..d` at `b` and `c` into pieces with sums `x, y, z >= 0`. Right side minus left side is `(x+y+z)^2 + y^2 - (x+y)^2 - (y+z)^2 = 2xz`, never negative.

**Why QI helps (divide and conquer).** In `dp[g][i] = min dp[g-1][j] + w(j,i)`, let `opt(i)` be the smallest best `j`. Take `i < i2`, and any `j < opt(i)`. We know two things:

```text
(1) dp[g-1][opt] + w(opt,i)   <  dp[g-1][j] + w(j,i)        opt wins at i
(2) w(j,i) + w(opt,i2)       <=  w(j,i2) + w(opt,i)         QI
add them:  dp[g-1][opt] + w(opt,i2)  <  dp[g-1][j] + w(j,i2)
```

So `j` also loses at `i2`. Therefore `opt(i2) >= opt(i)`: the best split never moves left.

**Knuth** is the interval version. It needs QI, and also `w(b,c) <= w(a,d)`: a block inside another never costs more. Then the best split of `[l, r]` lies between the best splits of `[l, r-1]` and `[l+1, r]`.

**To check QI,** it is enough to test `w(i,j) + w(i+1,j+1) <= w(i,j+1) + w(i+1,j)` for all `i < j`.

## 5. Matrix exponentiation on recurrences

**Condition:** each new value is a sum of fixed multiples of the last `k` values, and `n` is too big for a loop. One step is one matrix multiplication, so many steps are one matrix power. See [Matrix Exponentiation](../11-math-geometry-games/05-matrix-exponentiation.md).

Example: `f(n) = f(n-1) + f(n-3)` with `f(0) = f(1) = f(2) = 1`.

```text
[ f(n)   ]   [1 0 1]   [ f(n-1) ]
[ f(n-1) ] = [1 0 0] * [ f(n-2) ]
[ f(n-2) ]   [0 1 0]   [ f(n-3) ]
```

The start vector `(f(2), f(1), f(0))` is all ones. So for `n >= 2`, `f(n)` is the sum of the first row of the matrix to the power `n - 2`. The cost is O(k^3 log n) time and O(k^2) space. Large answers are often asked modulo a number.

## 6. Slope trick (short note)

**What it is.** The DP is a function `F(x)` over a huge range. If `F` is convex (its slope never decreases) and made of straight pieces, store only the corners, the points where the slope changes.

**Tiny example.** Change `a = [3, 1, 2]` into a non-decreasing array `b`. The cost is the sum of `|a[i] - b[i]|`. Let `F(x)` be the least cost so far when every `b` is at most `x`. A max-heap holds the corners, one entry per rise of 1 in the slope. For each `a`, push it. If the top is above `a`, add `top - a` to the cost and replace the top by `a`.

| Read | Heap after push | Top above the new value? | Cost | Heap after |
|---|---|---|---|---|
| 3 | {3} | no | 0 | {3} |
| 1 | {3, 1} | yes: pay 3 - 1, replace 3 by 1 | 2 | {1, 1} |
| 2 | {2, 1, 1} | no | 2 | {2, 1, 1} |

The answer is 2, for example `b = [2, 2, 2]`. Adding `|x - a|` adds two corners at `a`. "At most `x`" then flattens the rising part, which removes the largest corner.

**When it applies:** costs like `|x - a|` or `max(0, x - a)`, mixed with "shift", "at most x" or "at least x" steps. It takes O(n log n) time and O(n) space.

## 7. The Aliens trick (Lagrangian relaxation, short note)

**What it is.** You need the best result with **exactly `k`** parts. Remove the count from the state. Instead, charge a fee `L` for every part, and solve the simpler DP once per fee. A higher fee never makes the best solution use more parts. Binary search the fee until the count fits `k`.

**Condition:** the best total `g(k)` is convex in `k`: each extra part helps no more than the one before. For splitting costs with QI, this is true.

**Tiny example.** Split `[1, 3, 2, 4]` into blocks, each costing its sum squared. The best totals are `g(1..4) = 100, 52, 36, 30`. The gains are 48, 16, 6, so `g` is convex. With `L = 20`, the values `g(k) + 20k` are `120, 92, 96, 110`. The fee DP returns 92 with 2 blocks. So `g(2) = 92 - 2 * 20 = 52`.

**The safe recipe for a minimum with integer costs:**

1. Solve the fee DP. Among equal totals, prefer **fewer** parts.
2. Binary search the smallest integer fee `L` whose solution uses at most `k` parts. The search can start at 0 if an extra part never raises the cost. Otherwise allow negative fees. The top of the search is the largest possible gain.
3. Answer `total(L) - L * k`. Use `k`, not the count you got, because several counts can tie.

The cost is O(T log C): `T` per run, and `C` fees to search.

## 8. Solved problems

### P1. Minimum Number of Coins for Fruits ([LeetCode 2944](https://leetcode.com/problems/minimum-number-of-coins-for-fruits/), Medium)

**Problem:** Fruits are numbered 1 to n. If you buy fruit `i` for `prices[i-1]` coins, you may take the next `i` fruits for free. You may still buy a free fruit to get its reward. Find the fewest coins that get all fruits.

**Example:** `prices = [3,1,2]` gives `4`: buy fruit 1 (3) and fruit 2 (1). Fruit 3 is then free.

**Pattern:** DP optimization, Monotonic queue

**How to recognize it:** After you buy fruit `i`, the next fruit you buy is one of `i+1 .. 2i+1`. So the transition is a minimum over a range of positions. When `i` goes down, both ends of the range only move left.

**Brute force:** Try every next fruit in the range: O(n^2). It passes `n <= 1000`.

**Key idea:** Let `best[i]` be the cost of fruits `i..n` when you buy fruit `i`. Then `best[i] = prices[i-1] + min best[j]` over `j` in `[i+1, 2i+1]`, with `best[n+1] = 0`. Keep the candidates in a deque.

**Dry run:** on `[3,1,2]`. The deque shows `index:value`, front first.

| i | Add j = i+1 | Largest j allowed | Deque | best[i] |
|---|---|---|---|---|
| 3 | 4:0 | 7 | `4:0` | 2 + 0 = 2 |
| 2 | 3:2 | 5 | `4:0, 3:2` | 1 + 0 = 1 |
| 1 | 2:1, which removes 3:2 | 3, which removes 4:0 | `2:1` | 3 + 1 = 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minimumCoins(vector<int>& prices) {
        int n = prices.size();
        vector<int> best(n + 2, 0);
        deque<int> window;  // next-fruit candidates; best[] rises from front to back
        for (int i = n; i >= 1; i--) {
            while (!window.empty() && best[window.back()] >= best[i + 1]) window.pop_back();
            window.push_back(i + 1);
            while (window.front() > 2 * i + 1) window.pop_front();  // too far from fruit i
            best[i] = prices[i - 1] + best[window.front()];
        }
        return best[1];
    }
};

int main() {
    Solution s;
    vector<int> a{3, 1, 2}, one{7}, b{1, 10, 1, 1}, c{26, 18, 6, 12, 49, 7, 45, 45};
    assert(s.minimumCoins(a) == 4);
    assert(s.minimumCoins(one) == 7);
    assert(s.minimumCoins(b) == 2);   // buy fruits 1 and 3
    assert(s.minimumCoins(c) == 39);  // buy fruits 1, 3 and 6
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each index enters and leaves the deque at most once. O(n) space.

### P2. Sum over subsets DP (Classic, Medium)

**Problem:** You get an array `f` of length `2^B`. For every `mask`, return the sum of `f[sub]` over all `sub` whose 1 bits are all inside `mask`.

**Example:** `f = [1,2,3,4]` (`B = 2`) gives `[1,3,4,10]`. Mask `11` collects all four values.

**Pattern:** Sum over subsets, Bit manipulation

**How to recognize it:** The index is a set of bits, and you need a total over all submasks (or supermasks) of **every** mask. `B` is at most about 20 to 22.

**Brute force:** [Walking the submasks](12-bitmask-dp.md) of each mask is O(3^B). For `B = 20`, that is about 3.5 billion.

**Key idea:** Open one bit at a time. After round `bit`, `g[mask]` covers the submasks that may differ from `mask` only in bits `0..bit`. If `mask` has the new bit, add the group where that bit is off: `g[mask ^ (1 << bit)]`. The two groups do not overlap.

**Dry run:** `B = 3`, `f = [1,2,3,4,5,6,7,8]`.

| Mask | 000 | 001 | 010 | 011 | 100 | 101 | 110 | 111 |
|---|---|---|---|---|---|---|---|---|
| start | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| after bit 0 | 1 | 3 | 3 | 7 | 5 | 11 | 7 | 15 |
| after bit 1 | 1 | 3 | 4 | 10 | 5 | 11 | 12 | 26 |
| after bit 2 | 1 | 3 | 4 | 10 | 6 | 14 | 16 | 36 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<long long> subsetSums(vector<long long> g, int bits) {  // g.size() == 1 << bits
    for (int bit = 0; bit < bits; bit++)  // bits outside: each submask is counted once
        for (int mask = 0; mask < (1 << bits); mask++)
            if (mask >> bit & 1) g[mask] += g[mask ^ (1 << bit)];
    return g;
}

int main() {
    assert((subsetSums({1, 2, 3, 4}, 2) == vector<long long>{1, 3, 4, 10}));
    assert((subsetSums({9}, 0) == vector<long long>{9}));  // no bits
    assert(subsetSums({1, 2, 3, 4, 5, 6, 7, 8}, 3)[5] == 14);  // 1 + 2 + 5 + 6
    assert((subsetSums({5, -5}, 1) == vector<long long>{5, 0}));  // negative values
    cout << "All tests passed\n";
}
```

**Complexity:** O(B * 2^B) time: `B` rounds over all masks. O(2^B) space.

**Follow-up:** *Supermasks?* When the bit is off, add `g[mask | (1 << bit)]`. *How many array values `y` have `x & y == 0`?* Those `y` are the submasks of the complement of `x`.

### P3. Constrained Subsequence Sum ([LeetCode 1425](https://leetcode.com/problems/constrained-subsequence-sum/), Hard)

**Problem:** Pick a non-empty subsequence (keep the order, skipping is allowed) with the largest sum. Two neighbors in your pick must be at most `k` indices apart.

**Example:** `nums = [10,2,-10,5,20], k = 2` gives `37`, from `10, 2, 5, 20`.

**Pattern:** DP optimization, Monotonic queue

**How to recognize it:** "At most `k` apart" means the previous pick is in the last `k` positions. You want the **maximum** there, and the window slides forward.

**Brute force:** `dp[i] = nums[i] + max(0, max dp[i-k .. i-1])` with an inner loop: O(n * k), up to O(n^2).

**Key idea:** The `0` means "start fresh at `i`". A deque of indices with falling `dp` values keeps the window maximum at the front. On the example, `dp = [10, 12, 2, 17, 37]`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int constrainedSubsetSum(vector<int>& nums, int k) {
        vector<int> dp(nums.size());  // best sum of a valid pick that ends at i
        deque<int> window;
        int answer = INT_MIN;
        for (int i = 0; i < (int)nums.size(); i++) {
            if (!window.empty() && window.front() < i - k) window.pop_front();  // one leaves per step
            dp[i] = nums[i] + (window.empty() ? 0 : max(0, dp[window.front()]));
            answer = max(answer, dp[i]);
            while (!window.empty() && dp[window.back()] <= dp[i]) window.pop_back();
            window.push_back(i);  // added after use, so i never picks itself
        }
        return answer;
    }
};

int main() {
    Solution s;
    vector<int> a{10, 2, -10, 5, 20}, b{-1, -2, -3}, c{10, -2, -10, -5, 20};
    assert(s.constrainedSubsetSum(a, 2) == 37);
    assert(s.constrainedSubsetSum(b, 1) == -1);  // must pick at least one
    assert(s.constrainedSubsetSum(c, 2) == 23);  // 10, -2, -5, 20
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each index is pushed once and popped at most once. O(n) space.

### P4. Longest Increasing Subsequence II ([LeetCode 2407](https://leetcode.com/problems/longest-increasing-subsequence-ii/), Hard)

**Problem:** Find the longest strictly increasing subsequence in which each step up is at most `k`.

**Example:** `nums = [4,2,1,4,3,4,5,8,15], k = 3` gives `5`, from `1,3,4,5,8`.

**Pattern:** DP optimization, Segment tree

**How to recognize it:** The previous element must have a **value** in `[x-k, x-1]` and an earlier position. Scanning left to right handles the position. The value range needs a range maximum with updates.

**Brute force:** Check all earlier elements: O(n^2), too slow for `n = 100,000`.

**Key idea:** Let `dp[v]` be the longest valid subsequence that ends with value `v`. For each `x`, set `dp[x] = 1 + max dp[x-k .. x-1]`. A max [segment tree](../12-advanced-data-structures/01-segment-tree.md) over values does both steps.

**Dry run:** the first six elements.

| x | Values asked | Best found | New dp[x] |
|---|---|---|---|
| 4 | 1..3 | 0 | 1 |
| 2 | 1 | 0 | 1 |
| 1 | none | 0 | 1 |
| 4 | 1..3 | 1 | 2 |
| 3 | 1..2 | 1 | 2 |
| 4 | 1..3 | 2 (from value 3) | 3 |

Then 5 gets 4, 8 gets 5, and 15 gets 1.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int lengthOfLIS(vector<int>& nums, int k) {
        int size = *max_element(nums.begin(), nums.end()) + 1, answer = 0;
        vector<int> tree(2 * size, 0);  // leaf size + v holds dp[v]
        for (int x : nums) {
            int best = 0;
            // half-open range of values [x - k, x)
            for (int lo = max(1, x - k) + size, hi = x + size; lo < hi; lo /= 2, hi /= 2) {
                if (lo & 1) best = max(best, tree[lo++]);
                if (hi & 1) best = max(best, tree[--hi]);
            }
            for (int node = x + size; node >= 1; node /= 2) tree[node] = max(tree[node], best + 1);
            answer = max(answer, best + 1);
        }
        return answer;
    }
};

int main() {
    Solution s;
    vector<int> a{4, 2, 1, 4, 3, 4, 5, 8, 15}, b{7, 4, 5, 1, 8, 12, 4, 7}, c{3, 3, 3}, d{1, 5};
    assert(s.lengthOfLIS(a, 3) == 5);
    assert(s.lengthOfLIS(b, 5) == 4);  // 4,5,8,12
    assert(s.lengthOfLIS(c, 1) == 1);  // equal values do not increase
    assert(s.lengthOfLIS(d, 1) == 1);  // the step of 4 is too big
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log V) time for largest value `V`: one query and one update per element. O(V) space.

### P5. Maximum Balanced Subsequence Sum ([LeetCode 2926](https://leetcode.com/problems/maximum-balanced-subsequence-sum/), Hard)

**Problem:** Find the largest sum of a non-empty subsequence in which neighbors `j < i` satisfy `nums[i] - nums[j] >= i - j`.

**Example:** `nums = [3,3,5,6]` gives `14`, from indices 0, 2 and 3.

**Pattern:** DP optimization, Fenwick tree, Coordinate compression

**How to recognize it:** The condition mixes `i` and `j`. Move each to its own side: `nums[i] - i >= nums[j] - j`. Now it says "the key never decreases", which is an LIS shape with sums.

**Brute force:** For each `i`, scan all earlier `j`: O(n^2).

**Key idea:** `key = nums[i] - i` and `dp[i] = nums[i] + max(0, best dp with key <= mine)`. That is a **prefix** maximum, and stored values only grow, so a [Fenwick tree](../12-advanced-data-structures/03-fenwick-tree.md) works. Keys can be huge or negative, so replace each by its rank among the sorted distinct keys (**coordinate compression**).

**Dry run:** keys are `[3,2,3,3]`, so the ranks are `[2,1,2,2]`.

| i | nums[i] | Rank | Best dp at ranks <= mine | dp[i] |
|---|---|---|---|---|
| 0 | 3 | 2 | none, use 0 | 3 |
| 1 | 3 | 1 | none, use 0 | 3 |
| 2 | 5 | 2 | 3 | 8 |
| 3 | 6 | 2 | 8 | 14 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    long long maxBalancedSubsequenceSum(vector<int>& nums) {
        int n = nums.size();
        vector<int> keys(n);
        for (int i = 0; i < n; i++) keys[i] = nums[i] - i;
        vector<int> sorted = keys;
        sort(sorted.begin(), sorted.end());
        sorted.erase(unique(sorted.begin(), sorted.end()), sorted.end());
        vector<long long> tree(sorted.size() + 1, 0);  // Fenwick tree of prefix maximums
        long long answer = LLONG_MIN;
        for (int i = 0; i < n; i++) {
            int rank = lower_bound(sorted.begin(), sorted.end(), keys[i]) - sorted.begin() + 1;
            long long before = 0;  // 0 means: start a new subsequence here
            for (int r = rank; r > 0; r -= r & -r) before = max(before, tree[r]);
            long long total = before + nums[i];
            for (int r = rank; r < (int)tree.size(); r += r & -r) tree[r] = max(tree[r], total);
            answer = max(answer, total);
        }
        return answer;
    }
};

int main() {
    Solution s;
    vector<int> a{3, 3, 5, 6}, b{5, -1, -3, 8}, c{-2, -1}, d{999999998, 999999999, 1000000000};
    assert(s.maxBalancedSubsequenceSum(a) == 14);
    assert(s.maxBalancedSubsequenceSum(b) == 13);            // 5 and 8
    assert(s.maxBalancedSubsequenceSum(c) == -1);            // one element only
    assert(s.maxBalancedSubsequenceSum(d) == 2999999997LL);  // needs long long
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time: one sort, then three O(log n) steps per element (a search and two walks). O(n) space.

### P6. Convex hull trick (Classic, Hard)

**Problem:** Stones have strictly increasing heights `h`. A frog jumps from stone `j` to any later stone `i` and pays `(h[i] - h[j])^2 + C`. Find the cheapest way from the first stone to the last. Limits: `n >= 1`, `1 <= h[i] <= 10^6`, `0 <= C <= 10^12`.

**Example:** `h = [1,2,3,4,5], C = 6` gives `20`: jump from height 1 to 3 to 5, paying `10 + 10`.

**Pattern:** DP optimization, Convex hull trick

**How to recognize it:** Opening the square leaves a product of an `i` part and a `j` part, `-2 * h[j] * h[i]`. A window or a segment tree cannot handle that product, because the best `j` depends on `h[i]`.

**Brute force:** Try all earlier stones: O(n^2).

**Key idea:** Stone `j` is the line `m = -2h[j]`, `b = dp[j] + h[j]^2`, as in section 3. Heights increase, so new slopes get smaller and queries move right.

- **Front:** if the second line is already as low as the first at `x`, drop the first. Its slope is larger, so it never wins again.
- **Back:** take lines A, M, N with falling slopes. If N crosses A no later than M does, M never gets a turn. Drop M. Cross-multiplying avoids fractions.

**Dry run:** on the example. A line is written `(m, b)`.

| i | x | Hull, after front removals | Lowest value | dp[i] | New line, and back removals |
|---|---|---|---|---|---|
| 1 | 2 | (-2,1) | -3 | 4 + 6 - 3 = 7 | add (-4,11) |
| 2 | 3 | (-2,1) (-4,11) | -5 | 9 + 6 - 5 = 10 | add (-6,19), drop (-4,11) |
| 3 | 4 | (-2,1) (-6,19) | -7 | 16 + 6 - 7 = 15 | add (-8,31) |
| 4 | 5 | (-6,19) (-8,31) | -11 | 25 + 6 - 11 = 20 | add (-10,45) |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Line {
    long long m, b;
    long long at(long long x) const { return m * x + b; }
};

// slopes a.m > mid.m > c.m: true if mid is never the only lowest line
bool useless(const Line& a, const Line& mid, const Line& c) {
    return (__int128)(c.b - a.b) * (a.m - mid.m) <= (__int128)(mid.b - a.b) * (a.m - c.m);
}

long long frogCost(const vector<long long>& h, long long fee) {
    deque<Line> hull{{-2 * h[0], h[0] * h[0]}};
    long long cost = 0;  // dp of the current stone
    for (int i = 1; i < (int)h.size(); i++) {
        long long x = h[i];
        while (hull.size() > 1 && hull[0].at(x) >= hull[1].at(x)) hull.pop_front();
        cost = x * x + fee + hull[0].at(x);
        Line line{-2 * x, cost + x * x};
        while (hull.size() > 1 && useless(hull[hull.size() - 2], hull.back(), line)) hull.pop_back();
        hull.push_back(line);
    }
    return cost;
}

int main() {
    assert(frogCost({1, 2, 3, 4, 5}, 6) == 20);
    assert(frogCost({8}, 5) == 0);  // already at the end
    assert(frogCost({1, 1000000}, 1000000000000LL) == 1999998000001LL);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each line is added once and removed at most once. O(n) space.

**Follow-up:** *Heights in any order?* Slopes and queries are no longer sorted. Use the Li Chao tree: query `h[i]`, then insert line `i`.

### P7. Divide and conquer optimization (Classic, Hard)

**Problem:** Split `n` non-negative integers into exactly `k` non-empty contiguous groups (`1 <= k <= n`). Minimize the total of the squared group sums. The total sum is at most `10^9`.

**Example:** `a = [1,3,2,4,2], k = 2` gives `72`: `[1,3,2]` and `[4,2]`, so `36 + 36`.

**Pattern:** DP optimization, Divide and conquer

**How to recognize it:** "Exactly `k` contiguous groups", a layer-by-layer DP `dp[g][i] = min dp[g-1][j] + w(j,i)`, and a cost that satisfies QI (shown in section 4).

**Brute force:** Try every `j` for every `g` and `i`: O(k n^2).

**Key idea:** The best `j` never moves left as `i` grows. So solve the **middle** `i` of a layer first, by scanning. Its best `j` is an upper limit for all `i` on the left, and a lower limit for all `i` on the right.

**Dry run:** layer 2. Here `dp[1] = [0,1,16,36,100,144]`, indexed by length.

| i range | j range | mid i | j tried | best j | dp[2][mid] |
|---|---|---|---|---|---|
| 2..5 | 1..4 | 3 | 1, 2 | 2 | 20 |
| 2..2 | 1..2 | 2 | 1 | 1 | 10 |
| 4..5 | 2..4 | 4 | 2, 3 | 2 (tie, keep the first) | 52 |
| 5..5 | 2..4 | 5 | 2, 3, 4 | 3 | 72 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

using Row = vector<long long>;

// fills current[lo..hi]; their best split points lie in [optLo, optHi]
void solve(const Row& prefix, const Row& previous, Row& current, int lo, int hi, int optLo, int optHi) {
    if (lo > hi) return;
    int mid = (lo + hi) / 2, bestJ = optLo;
    long long best = LLONG_MAX;
    for (int j = optLo; j <= min(optHi, mid - 1); j++) {  // the last group is j..mid-1
        long long sum = prefix[mid] - prefix[j];
        if (previous[j] + sum * sum < best) { best = previous[j] + sum * sum; bestJ = j; }
    }
    current[mid] = best;
    solve(prefix, previous, current, lo, mid - 1, optLo, bestJ);
    solve(prefix, previous, current, mid + 1, hi, bestJ, optHi);
}

long long splitCost(const vector<int>& a, int k) {
    int n = a.size();
    Row prefix(n + 1, 0), previous(n + 1, 0), current(n + 1, 0);
    for (int i = 0; i < n; i++) prefix[i + 1] = prefix[i] + a[i];
    for (int i = 1; i <= n; i++) previous[i] = prefix[i] * prefix[i];  // one group
    for (int g = 2; g <= k; g++) {
        solve(prefix, previous, current, g, n, g - 1, n - 1);
        previous.swap(current);
    }
    return previous[n];
}

int main() {
    assert(splitCost({1, 3, 2, 4, 2}, 2) == 72);
    assert(splitCost({5}, 1) == 25);
    assert(splitCost({0, 0, 3, 0}, 4) == 9);  // zeros create many ties
    cout << "All tests passed\n";
}
```

**Complexity:** O(k n log n) time. One layer has O(log n) recursion depths, and at one depth the `j` ranges overlap only at their ends, so a depth costs O(n). O(n) space, including the O(log n) stack.

**Edge cases:** `k = 1`; `k = n`. Negative values break QI.

### P8. Knuth optimization (Classic, Advanced)

**Problem:** Piles of stones (non-negative sizes, at least one pile) stand in a row. Merging two **adjacent** piles costs their combined size. Find the cheapest way to make one pile.

**Example:** `[1,2,3,10]` gives `25`: the merges cost `3 + 6 + 16`.

**Pattern:** DP optimization, Interval DP

**How to recognize it:** "Merge adjacent" is interval DP. The merge cost is the sum of `[l, r]`, so it does not depend on the split. It satisfies QI with equality, and a bigger interval never has a smaller sum. `n` in the thousands rules out O(n^3).

**Brute force:** The usual [interval DP](09-interval-dp.md) tries all splits: O(n^3).

**Key idea:** Store `opt[l][r]`, the best split. Search only from `opt[l][r-1]` to `opt[l+1][r]`. Fill by increasing length, so both are ready.

**Dry run:** on `[1,2,3,10]`. A split `m` means `[l..m]` and `[m+1..r]`.

| Interval | Splits tried | Totals | opt | dp |
|---|---|---|---|---|
| [0,1] | 0 | 3 | 0 | 3 |
| [1,2] | 1 | 5 | 1 | 5 |
| [2,3] | 2 | 13 | 2 | 13 |
| [0,2] | 0, 1 | 11, 9 | 1 | 9 |
| [1,3] | 1, 2 | 28, 20 | 2 | 20 |
| [0,3] | 1, 2 (0 is skipped) | 32, 25 | 2 | 25 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long mergeCost(const vector<int>& piles) {
    int n = piles.size();
    vector<long long> prefix(n + 1, 0);
    for (int i = 0; i < n; i++) prefix[i + 1] = prefix[i] + piles[i];
    vector<vector<long long>> dp(n, vector<long long>(n, 0));
    vector<vector<int>> opt(n, vector<int>(n, 0));
    for (int i = 0; i < n; i++) opt[i][i] = i;
    for (int len = 2; len <= n; len++)
        for (int l = 0, r = len - 1; r < n; l++, r++) {
            dp[l][r] = LLONG_MAX;
            for (int m = opt[l][r - 1]; m <= min(opt[l + 1][r], r - 1); m++) {
                long long total = dp[l][m] + dp[m + 1][r] + prefix[r + 1] - prefix[l];
                if (total < dp[l][r]) { dp[l][r] = total; opt[l][r] = m; }
            }
        }
    return dp[0][n - 1];
}

int main() {
    assert(mergeCost({1, 2, 3, 10}) == 25);
    assert(mergeCost({7}) == 0);               // nothing to merge
    assert(mergeCost({4, 1, 3, 2}) == 20);     // 5 + 5 + 10
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time. For one length, the search sizes `opt[l+1][r] - opt[l][r-1] + 1` add up like a telescope to O(n), and there are `n` lengths. O(n^2) space.

## Common pitfalls

1. **Values in the deque, not indices.** You cannot tell when a candidate has left the window. Store indices.
2. **Pushing state `i` before computing it.** The state then picks itself. Query first, then push.
3. **A monotone hull with unsorted input.** It gives wrong answers. Prove the order, or use a Li Chao tree.
4. **Overflow or fractions in the crossing test.** Cross-multiply in `__int128`, a 128-bit integer type in GCC.
5. **Using divide and conquer or Knuth without QI.** Small tests may pass. Check the condition and compare with the slow DP.
6. **SOS with the mask loop outside.** Adding all bits of one mask before moving on counts some submasks twice. Put the bit loop outside.

## Practice list

- [ ] [N-th Tribonacci Number](https://leetcode.com/problems/n-th-tribonacci-number/) (LeetCode 1137, Easy): solve it again with a 3 by 3 matrix.
- [ ] [Jump Game VI](https://leetcode.com/problems/jump-game-vi/) (LeetCode 1696, Medium): window maximum on the DP.
- [ ] [Triples with Bitwise AND Equal To Zero](https://leetcode.com/problems/triples-with-bitwise-and-equal-to-zero/) (LeetCode 982, Hard): count pair results, then sum over submasks of a complement.
- [ ] [Minimum Cost to Cut a Stick](https://leetcode.com/problems/minimum-cost-to-cut-a-stick/) (LeetCode 1547, Hard): interval DP, then add Knuth.
- [ ] [Best Time to Buy and Sell Stock IV](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iv/) (LeetCode 188, Hard): try a fee per transaction (Aliens trick).
- [ ] [Make Array Non-decreasing or Non-increasing](https://leetcode.com/problems/make-array-non-decreasing-or-non-increasing/) (LeetCode 2263, Hard, Premium): the heap from section 6, twice.
- [ ] [Minimum Cost to Divide Array Into Subarrays](https://leetcode.com/problems/minimum-cost-to-divide-array-into-subarrays/) (LeetCode 3500, Hard): rewrite the cost so the group number disappears, then use lines.

## Interview questions

<details>
<summary><strong>Q1. Your DP looks back k places. How do you remove the factor k?</strong></summary>

For a window maximum, I keep a deque of indices in value order. Weak ones leave from the back, old ones from the front. Each index is pushed and popped at most once, so the total is O(n).

</details>

<details>
<summary><strong>Q2. Why can the convex hull trick throw lines away?</strong></summary>

I only need the lowest line at each x, so a line that is never the only lowest one can go. With sorted slopes I test the last lines of the hull. Without that order I use a Li Chao tree.

</details>

<details>
<summary><strong>Q3. How do divide and conquer optimization and Knuth differ?</strong></summary>

Divide and conquer speeds up a layered split DP, in O(k n log n). Knuth speeds up interval DP in O(n^2), using the best splits of two shorter intervals as limits. Both need QI. Knuth also needs a cost that does not shrink on a bigger interval.

</details>

<details>
<summary><strong>Q4. Why does the Aliens trick need convexity?</strong></summary>

A fee L picks a k that minimizes g(k) + L * k. If g is convex, every k wins for some fee between the gain before k and the gain after it. If not, some points `(k, g(k))` lie above the lower convex hull, and no fee selects them.

</details>
