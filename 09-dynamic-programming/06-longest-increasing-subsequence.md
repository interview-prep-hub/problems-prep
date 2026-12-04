# Longest Increasing Subsequence

> **Level:** Intermediate · **Priority:** T1 · **Time:** 240 min · **Read first:** [1D Dynamic Programming](02-one-dimensional-dp.md), [Binary search basics](../04-sorting-searching/06-binary-search-basics.md) · **Next:** [LCS and edit distance](07-lcs-and-edit-distance.md)

The longest increasing subsequence (LIS) problem asks for the longest chain of items that keeps going up, where you may skip items. Many interview questions about chains, nesting boxes and "fewest removals" are this problem in disguise.

## Quick revision

- A **subsequence** keeps the original order but may skip items. A **subarray** may not skip.
- **Strictly increasing** means every item is bigger than the one before. **Non-decreasing** also allows equal items.
- **O(n^2) DP:** `len[i]` is the length of the longest increasing subsequence that **ends at** item `i`. Look at every earlier smaller item.
- The answer is the **maximum of all** `len[i]`, not `len[n - 1]`.
- **O(n log n):** `tails[k]` is the **smallest last value** of any increasing subsequence of length `k + 1` seen so far.
- For each value `x`, replace the first tail that is `>= x`. If there is none, append `x`.
- `tails` is always sorted. Its **size** is the LIS length. Its **content** is usually not a real subsequence.
- **Strict:** use `lower_bound`. **Non-decreasing:** use `upper_bound`.
- The position `p` where `x` lands tells you that the best subsequence ending at `x` has length `p + 1`.
- **To print the sequence,** store indexes in `tails` and a `parent` link for every item.
- **To count the longest ones,** keep `len[i]` and `cnt[i]` in the O(n^2) DP.
- **Fewest removals to become sorted** is `n - LIS` (strict or non-decreasing, as asked).
- **Pairs that must grow in both numbers:** sort the first ascending, ties by the second **descending**, then take the strict LIS of the second.
- **Other rules** (divides, one letter added): put possible predecessors first, then run the chain DP.
- **Up then down:** compute LIS from the left and from the right, and join them at each peak.

## How to recognize it

Ask these questions. If the first four answers are yes, think of a **chain DP**: the best chain ending at an item extends the best chain of an earlier item.

1. Do you pick items one after another, keeping their order (or may you choose any order, so that you can sort first)?
2. May you **skip** items?
3. To decide if an item can come next, is it enough to look at the **last** chosen item (or the last few)?
4. Do you want the **longest** chain, the best chain, the number of best chains, or the fewest items to remove?
5. Extra question for speed: is the rule just "next value is bigger" on **one** number? Then the O(n log n) method works.

| Words in the problem | What they tell you |
|---|---|
| "longest increasing subsequence", "strictly increasing" | LIS. Use `lower_bound` |
| "non-decreasing", "not shorter than the one before" | LIS that allows equal values. Use `upper_bound` |
| "minimum number of elements to remove so that it is sorted" | Keep the longest sorted subsequence: `n - LIS` |
| "for each position, the longest ... that ends here" | The landing position in `tails`, plus 1 |
| "how many longest increasing subsequences" | `len[i]` and `cnt[i]` |
| "envelopes", "boxes inside boxes", "both dimensions strictly bigger" | Sort by one, LIS on the other |
| "pairs", "chain", "you may pick them in any order" | Sort, then chain DP or greedy |
| "every pair in the subset divides one another" | Sort, then chain DP with parent links |
| "add one letter to get the next word" | Chain DP with a hash map |
| "difference between neighbours equals d" | `best[x] = best[x - d] + 1` |
| "arithmetic subsequence", difference not given | State is (last item, difference) |
| "first increases, then decreases", "mountain", "bitonic" | LIS from both sides |
| "differences switch between up and down" | Two states: last move up, last move down |
| "fewest insertions so that `target` is a subsequence", `target` has no repeats | Replace values by their position in `target`, then LIS |

**Read the limit on n.** With n up to a few thousand, O(n^2) is fine. With n = 100,000, you need O(n log n) or a faster structure.

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "increasing **subarray**", "contiguous" | One running counter, or a [variable window](../05-core-patterns/05-sliding-window-variable.md) | Nothing may be skipped, so only the previous element matters. |
| "longest **consecutive** sequence" in any order | [Hashing patterns](../02-arrays-strings-hashing/04-hashing-patterns.md) | Positions do not matter. You only ask whether `x + 1` exists. |
| A common subsequence of **two** strings with repeated letters | [LCS and edit distance](07-lcs-and-edit-distance.md) | There are two positions to remember, not one chain in one list. |
| "next greater element", "days until a warmer day" | [Monotonic stack](../05-core-patterns/12-monotonic-stack.md) | You want the nearest bigger item, not a long chain. |
| A **total** must reach a target or stay under a capacity | [0/1 knapsack](04-zero-one-knapsack.md) | The state is a running total, not the last item. |
| "list all increasing subsequences" | [Backtracking: subsets](../06-recursion-backtracking-greedy/02-backtracking-subsets.md) | The output itself can be exponential. |
| "is s a subsequence of t" | [Two pointers: same direction](../05-core-patterns/02-two-pointers-same-direction.md) | There is nothing to choose. Match greedily. |
| "increasing, and neighbours differ by at most k", n = 100,000 | [DP optimizations](15-dp-optimizations.md) | You need a range maximum over values, for example with a segment tree. |

## 1. The idea in plain English

People stand in a queue. You ask some of them to step forward, without changing their order. Each person who steps forward must be taller than the one who stepped forward before. How many people can you get?

```text
index   0  1  2  3  4  5  6
nums  [ 4, 7, 8, 2, 3, 9, 5 ]
```

- `[4, 7, 8, 9]` is an increasing subsequence of length 4.
- `[2, 3, 5]` is another one, of length 3.
- `[2, 3, 8]` is **not** a subsequence, because 8 stands before 2 and 3.

The LIS length here is 4.

The slow way tries every subset. There are `2^n` subsets. For `n = 50`, that is already about a million billion.

Starting at the smallest value is not safe either: a chain that starts at 2 has at most 3 items. You must compare many chains without listing them.

## 2. The O(n^2) DP: the best chain that ends here

To know whether a new item can join a chain, you only need the **last value** of the chain. So define:

> `len[i]` = the length of the longest increasing subsequence that **ends at** `nums[i]` (it must use `nums[i]`).

Such a chain is either `nums[i]` alone, or a chain ending at an earlier, smaller `nums[j]` with `nums[i]` added. So:

> `len[i] = 1 + the largest len[j]` over all `j < i` with `nums[j] < nums[i]` (use 0 if there is no such `j`).

`parent[i]` remembers which `j` gave the best value.

| i | nums[i] | Earlier smaller values (their len) | len[i] | parent[i] |
|---|---|---|---|---|
| 0 | 4 | none | 1 | none |
| 1 | 7 | 4 (1) | 2 | 0 |
| 2 | 8 | 4 (1), 7 (2) | 3 | 1 |
| 3 | 2 | none | 1 | none |
| 4 | 3 | 2 (1) | 2 | 3 |
| 5 | 9 | 4 (1), 7 (2), 8 (3), 2 (1), 3 (2) | 4 | 2 |
| 6 | 5 | 4 (1), 2 (1), 3 (2) | 3 | 4 |

The largest `len` is 4, at index 5. Note that the last index has only 3.

```cpp snippet
// len starts as all 1, parent as all -1
for (int i = 0; i < n; i++) {
    for (int j = 0; j < i; j++) {
        if (nums[j] < nums[i] && len[j] + 1 > len[i]) {
            len[i] = len[j] + 1;
            parent[i] = j;
        }
    }
}
```

This costs O(n^2) time and O(n) space. The full program is in section 4. It still works when the rule is not a simple `<`.

## 3. O(n log n): patience sorting

### The card piles

The method is named after patience, a card game for one person. You read cards one by one. Put each card on the **leftmost pile whose top card is greater than or equal to it**. If no pile fits, start a new pile on the right.

The cards are our `nums = [4, 7, 8, 2, 3, 9, 5]`. Only the top cards are shown:

```text
read 4:   4                  new pile
read 7:   4  7               new pile
read 8:   4  7  8            new pile
read 2:   2  7  8            2 covers 4
read 3:   2  3  8            3 covers 7
read 9:   2  3  8  9         new pile
read 5:   2  3  5  9         5 covers 8

all cards, newest card at the bottom of each column:
pile 0   pile 1   pile 2   pile 3
   4        7        8        9
   2        3        5
```

There are 4 piles, and the LIS length is 4. The list of top cards is called `tails`.

### What `tails` really means

> `tails[k]` = the **smallest last value** of any increasing subsequence of length `k + 1` among the items read so far.

Read the final list `[2, 3, 5, 9]` with this meaning:

| Slot | Value | One chain of that length that ends with it |
|---|---|---|
| `tails[0]` | 2 | `[2]` |
| `tails[1]` | 3 | `[2, 3]` |
| `tails[2]` | 5 | `[2, 3, 5]` |
| `tails[3]` | 9 | `[4, 7, 8, 9]` |

Each slot speaks about a **different** chain. So `[2, 3, 5, 9]` is **not** a subsequence of `nums`: 9 stands before 5. Only its length is the answer.

**Why keep the smallest end?** A smaller end accepts more future items. After reading `4 7 8 2 3`, `tails` is `[2, 3, 8]`. Suppose the next items were 4 and 5. `tails` would become `[2, 3, 4]` and then `[2, 3, 4, 5]`. The old chain `[4, 7, 8]` could never take them.

### Why one change per item is enough

**`tails` is always strictly increasing.** Take a chain of length `k + 1` that ends with `tails[k]`. Remove its last item. You get a chain of length `k` with a smaller end. So `tails[k - 1] <= that end < tails[k]`. (In the non-decreasing version, equal neighbours are possible.)

**A new item `x` changes one slot.** `x` can extend some chain of length `k` exactly when `tails[k - 1] < x`. If that is true, the chain with the smallest end accepts `x`. If it is false, every chain of length `k` ends at `x` or higher. Let `p` be the first index with `tails[p] >= x` (or the size, if there is none).

| New chain length | Can `x` end such a chain? | Effect on `tails` |
|---|---|---|
| `k + 1` with `k < p` | Yes, but `tails[k]` is already smaller than `x` | No change |
| `p + 1` | Yes, because `tails[p - 1] < x` (an empty chain if `p = 0`) | `tails[p] = x`, replace or append |
| `k + 1` with `k > p` | No, because `tails[k - 1] >= tails[p] >= x` | No change |

The table gives a bonus fact: **the longest increasing subsequence that ends at `x` has length exactly `p + 1`.**

Because `tails` is sorted, binary search finds `p`. So the total time is O(n log n).

### Strict or non-decreasing: `lower_bound` or `upper_bound`

`lower_bound(x)` finds the first element `>= x`. `upper_bound(x)` finds the first element `> x`.

| You want | Equal values may chain? | Use | `[2, 2, 2]` gives |
|---|---|---|---|
| Strictly increasing | No, so a new 2 **replaces** the old 2 | `lower_bound` | `tails = [2]`, length 1 |
| Non-decreasing | Yes, so a new 2 goes **after** the old 2 | `upper_bound` | `tails = [2, 2, 2]`, length 3 |

## 4. Recovering the sequence

To print a real subsequence, store two more things:

- `tailIndex[k]`: the **index** of the item that sits in `tails[k]`.
- `parent[i]`: the item index stored in `tailIndex[p - 1]` when item `i` is placed in slot `p` (none if `p = 0`).

At that moment, `tailIndex[p - 1]` is an earlier item with a smaller value, and it ends a chain of length `p`. The link is written once and never changes, even if the slot is replaced later.

| i | nums[i] | Slot p | tails after | tailIndex after | parent[i] |
|---|---|---|---|---|---|
| 0 | 4 | 0 | [4] | [0] | none |
| 1 | 7 | 1 | [4, 7] | [0, 1] | 0 |
| 2 | 8 | 2 | [4, 7, 8] | [0, 1, 2] | 1 |
| 3 | 2 | 0 | [2, 7, 8] | [3, 1, 2] | none |
| 4 | 3 | 1 | [2, 3, 8] | [3, 4, 2] | 3 |
| 5 | 9 | 3 | [2, 3, 8, 9] | [3, 4, 2, 5] | 2 |
| 6 | 5 | 2 | [2, 3, 5, 9] | [3, 4, 6, 5] | 4 |

Start at the last entry of `tailIndex`, which is 5, and follow the parents: `5 -> 2 -> 1 -> 0`. The values are 9, 8, 7, 4. Reverse them: `[4, 7, 8, 9]`.

This program has both methods with recovery. It checks them against a brute force on random inputs.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Follows parent links back from 'end' (-1 means there is nothing to build).
vector<int> buildPath(const vector<int>& nums, const vector<int>& parent, int end) {
    vector<int> path;
    for (int i = end; i != -1; i = parent[i]) path.push_back(nums[i]);
    reverse(path.begin(), path.end());
    return path;
}

// O(n^2): len[i] is the best length of a chain that ends at i.
vector<int> lisQuadratic(const vector<int>& nums) {
    int n = (int)nums.size(), bestEnd = -1;
    vector<int> len(n, 1), parent(n, -1);
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < i; j++) {
            if (nums[j] < nums[i] && len[j] + 1 > len[i]) {
                len[i] = len[j] + 1;
                parent[i] = j;
            }
        }
        if (bestEnd == -1 || len[i] > len[bestEnd]) bestEnd = i;
    }
    return buildPath(nums, parent, bestEnd);
}

// O(n log n): patience sorting with indexes.
vector<int> lisFast(const vector<int>& nums) {
    int n = (int)nums.size();
    vector<int> tails, tailIndex, parent(n, -1);
    for (int i = 0; i < n; i++) {
        int p = lower_bound(tails.begin(), tails.end(), nums[i]) - tails.begin();
        if (p == (int)tails.size()) {
            tails.push_back(nums[i]);
            tailIndex.push_back(i);
        } else {
            tails[p] = nums[i];
            tailIndex[p] = i;
        }
        if (p > 0) parent[i] = tailIndex[p - 1];  // a smaller item that ends a chain of length p
    }
    return buildPath(nums, parent, tailIndex.empty() ? -1 : tailIndex.back());
}

bool isStrictlyIncreasing(const vector<int>& v) {
    for (int i = 1; i < (int)v.size(); i++) {
        if (v[i - 1] >= v[i]) return false;
    }
    return true;
}

bool isSubsequence(const vector<int>& part, const vector<int>& whole) {
    int matched = 0;
    for (int value : whole) {
        if (matched < (int)part.size() && part[matched] == value) matched++;
    }
    return matched == (int)part.size();
}

int bruteLength(const vector<int>& nums) {
    int n = (int)nums.size(), best = 0;
    for (int mask = 0; mask < (1 << n); mask++) {
        vector<int> picked;
        for (int i = 0; i < n; i++) {
            if (mask & (1 << i)) picked.push_back(nums[i]);
        }
        if (isStrictlyIncreasing(picked)) best = max(best, (int)picked.size());
    }
    return best;
}

int main() {
    vector<int> nums = {4, 7, 8, 2, 3, 9, 5};
    assert((lisQuadratic(nums) == vector<int>{4, 7, 8, 9}));
    assert((lisFast(nums) == vector<int>{4, 7, 8, 9}));
    assert(lisFast({}).empty() && lisQuadratic({}).empty());
    assert(lisFast({2, 2, 2}).size() == 1);

    mt19937 rng(7);
    for (int round = 0; round < 300; round++) {
        vector<int> a(rng() % 11);
        for (int& value : a) value = rng() % 10;
        int expected = bruteLength(a);
        for (const vector<int>& found : {lisQuadratic(a), lisFast(a)}) {
            assert((int)found.size() == expected);
            assert(isStrictlyIncreasing(found) && isSubsequence(found, a));
        }
    }
    cout << "All tests passed\n";
}
```

## 5. Small changes to the question

| The question | What you change |
|---|---|
| Longest **non-decreasing** subsequence | `upper_bound`. In the O(n^2) DP, use `<=` |
| Longest **decreasing** subsequence | Reverse the array and find the LIS. (Negating also works, but `-INT_MIN` overflows) |
| Fewest removals to make the array strictly increasing | `n - LIS` |
| Longest increasing subsequence that **ends at** each index | The answer at index `i` is `p + 1` |
| Longest **decreasing** subsequence that **starts at** each index | LIS ending at each index of the **reversed** array. This gives the **two-sided** idea in [P11](#p11-minimum-number-of-removals-to-make-mountain-array-leetcode-1671-hard) |

**Fewest non-increasing groups.** Split an array into as few non-increasing subsequences as possible. The answer is the strict LIS length. Each pile is such a subsequence, so LIS-many groups are enough. You cannot use fewer, because two items of an increasing subsequence can never share a non-increasing group. For `[4, 7, 8, 2, 3, 9, 5]`, the piles are `[4, 2]`, `[7, 3]`, `[8, 5]` and `[9]`.

**Another O(n log n) method.** Replace each value by its **rank** (0 for the smallest, 1 for the next). For every rank, keep the best length of a chain that ends with it. For each item, ask for the maximum over all smaller ranks. A [Fenwick tree](../12-advanced-data-structures/03-fenwick-tree.md) answers that in O(log n). It is longer, but it can also keep sums or counts.

## 6. Chains: sort first, then link

Many problems are LIS with a different "may follow" rule.

1. **What does "b may follow a" mean?** For example: `b` is divisible by `a`, or `b` is `a` plus one letter.
2. **May you pick items in any order?** Then sort them so that every possible predecessor comes **before** its successor.
3. **Run the chain DP:** `len[i] = 1 + max len[j]` over earlier `j` that item `i` may follow.
4. **Speed up the search for `j`** if you can: binary search, a hash map, or a table.

| Rule | Sort by | How to find the best `j` |
|---|---|---|
| Next number is bigger, order fixed | Do not sort | Binary search in `tails` |
| Pair `(c, d)` follows `(a, b)` if `b < c` | Start, or end for greedy | O(n^2), or greedy |
| Next number is divisible by the last | Value | O(n^2) |
| Next word adds one letter | Length | Delete each letter and look it up in a hash map |
| Both width and height grow | Width up, ties by height down | Binary search on heights |

Patience sorting needs more than a sorted list. It needs "the smaller end is always at least as good". That is true for `<` on one number. It is false for divisibility: a chain that ends at 5 is not as good as one that ends at 6, because only the second one accepts 12.

## 7. Maximum sum increasing subsequence

**What it is:** among all non-empty strictly increasing subsequences, find the largest **sum**.

**Tiny example:** in `[1, 101, 2, 3]`, the longest chain is `[1, 2, 3]` with sum 6. The best sum is `[1, 101]` with 102. So the longest chain is not the heaviest one.

**How:** use the O(n^2) DP. Store the best sum instead of the best length: `best[i] = nums[i] + max(0, best[j])` over earlier smaller `nums[j]`. The 0 means "start a new chain here". This takes O(n^2) time and O(n) space.

**When it applies:** each item has a weight or a score, and you want the heaviest chain. Plain `tails` does not work here. A chain has two qualities now, its end and its sum. For large n, use the Fenwick method with the sum as the stored value.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Needs a non-empty array.
long long maxSumIncreasing(const vector<int>& nums) {
    int n = (int)nums.size();
    vector<long long> best(n);  // best sum of a chain that ends at i
    for (int i = 0; i < n; i++) {
        best[i] = nums[i];      // start a new chain here
        for (int j = 0; j < i; j++) {
            if (nums[j] < nums[i]) best[i] = max(best[i], best[j] + nums[i]);
        }
    }
    return *max_element(best.begin(), best.end());
}

int main() {
    assert(maxSumIncreasing({1, 101, 2, 3}) == 102);
    assert(maxSumIncreasing({5, 4, 3}) == 5);
    assert(maxSumIncreasing({-5, -2}) == -2);  // adding -5 would only hurt
    assert(maxSumIncreasing({1000000000, 1500000000, 2000000000}) == 4500000000LL);
    cout << "All tests passed\n";
}
```

## 8. Solved problems

### P1. Longest Increasing Subsequence ([LeetCode 300](https://leetcode.com/problems/longest-increasing-subsequence/), Medium)

**Problem:** Return the length of the longest strictly increasing subsequence of `nums`.

**Example:** `[10, 9, 2, 5, 3, 7, 101, 18]` gives `4`, for example `[2, 3, 7, 101]`.

**Pattern:** LIS DP

**How to recognize it:** "Subsequence" means you may skip. "Strictly increasing" means only the last chosen value limits the next one.

**Brute force:** Try all `2^n` subsets and check each: O(n * 2^n). The O(n^2) DP of section 2 is fast enough for `n <= 2500`, but interviewers often ask for O(n log n).

**Key idea:** For each chain length, keep only the smallest last value.

**Dry run:**

| x | Slot p | tails after |
|---|---|---|
| 10 | 0 | [10] |
| 9 | 0 | [9] |
| 2 | 0 | [2] |
| 5 | 1 | [2, 5] |
| 3 | 1 | [2, 3] |
| 7 | 2 | [2, 3, 7] |
| 101 | 3 | [2, 3, 7, 101] |
| 18 | 3 | [2, 3, 7, 18] |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int lengthOfLIS(vector<int>& nums) {
        vector<int> tails;  // tails[k]: smallest end of an increasing chain of length k + 1
        for (int x : nums) {
            auto it = lower_bound(tails.begin(), tails.end(), x);
            if (it == tails.end()) tails.push_back(x);  // x extends the longest chain
            else *it = x;                               // same length, an end that is not worse
        }
        return (int)tails.size();
    }
};

int main() {
    Solution solution;
    vector<int> example = {10, 9, 2, 5, 3, 7, 101, 18}, same = {7, 7, 7};
    vector<int> repeats = {0, 1, 0, 3, 2, 3}, one = {-5};
    assert(solution.lengthOfLIS(example) == 4);
    assert(solution.lengthOfLIS(same) == 1);     // equal values do not chain
    assert(solution.lengthOfLIS(repeats) == 4);  // 0, 1, 2, 3
    assert(solution.lengthOfLIS(one) == 1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time, one binary search for each item. O(n) space for `tails`.

**Edge cases:** one element; all equal; a decreasing array (answer 1).

**Follow-up:** "Print the subsequence." Use `tailIndex` and `parent` from section 4.

### P2. Increasing Triplet Subsequence ([LeetCode 334](https://leetcode.com/problems/increasing-triplet-subsequence/), Medium)

**Problem:** Are there indexes `i < j < k` with `nums[i] < nums[j] < nums[k]`?

**Example:** `[2, 1, 5, 0, 4, 6]` gives `true`, for example `0, 4, 6`.

**Pattern:** Greedy, LIS DP

**How to recognize it:** It asks "is the LIS length at least 3?". A fixed small length means `tails` has a fixed size.

**Brute force:** Three nested loops, O(n^3).

**Key idea:** Keep only two tails. `first` is the smallest value so far. `second` is the smallest value that has a smaller value before it. Anything bigger than `second` completes a triplet.

**Dry run:**

| x | first | second | Note |
|---|---|---|---|
| 2 | 2 | none | |
| 1 | 1 | none | smaller start |
| 5 | 1 | 5 | pair (1, 5) |
| 0 | 0 | 5 | `second` still has the 1 before it |
| 4 | 0 | 4 | pair (0, 4) |
| 6 | 0 | 4 | 6 > 4, return true |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool increasingTriplet(vector<int>& nums) {
        int first = INT_MAX, second = INT_MAX;
        for (int x : nums) {
            if (x <= first) first = x;         // <= keeps an equal value from counting as bigger
            else if (x <= second) second = x;  // first < x
            else return true;                  // something < second < x
        }
        return false;
    }
};

int main() {
    Solution solution;
    vector<int> example = {2, 1, 5, 0, 4, 6}, falling = {5, 4, 3, 2, 1}, same = {1, 1, 1};
    vector<int> lateSmall = {2, 5, 1, 6}, huge = {1, 2, INT_MAX};
    assert(solution.increasingTriplet(example));
    assert(!solution.increasingTriplet(falling));
    assert(!solution.increasingTriplet(same));
    assert(solution.increasingTriplet(lateSmall));  // 2, 5, 6 although first became 1
    assert(solution.increasingTriplet(huge));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one pass. O(1) space.

**Follow-up:** "Length k instead of 3?" Keep `tails` and stop when its size reaches `k`: O(n log k).

### P3. Longest Arithmetic Subsequence of Given Difference ([LeetCode 1218](https://leetcode.com/problems/longest-arithmetic-subsequence-of-given-difference/), Medium)

**Problem:** Return the length of the longest subsequence in which each element minus the one before it equals `difference`.

**Example:** `arr = [1, 5, 7, 5, 3, 2, 1]`, `difference = -2` gives `4`, from `[7, 5, 3, 1]`.

**Pattern:** LIS DP, Hash map lookup

**How to recognize it:** It is a chain in a fixed order, and the previous value is **known exactly**: `x - difference`.

**Brute force:** The O(n^2) chain DP. With `n = 100,000`, that is about 5 billion pairs.

**Key idea:** `best[v]` is the longest chain so far that ends with value `v`. Then `best[x] = best[x - difference] + 1`. A later copy of `x` may overwrite the earlier result: stored values never go down, so the new length is never smaller.

**Dry run:** here `x - difference` is `x + 2`.

```text
x           1  5  7  5  3  2  1
looks for   3  7  9  7  5  4  3
length      1  1  1  2  3  1  4
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int longestSubsequence(vector<int>& arr, int difference) {
        unordered_map<int, int> best;  // value -> longest chain ending with it
        int answer = 0;
        for (int x : arr) {
            auto it = best.find(x - difference);
            int length = it == best.end() ? 1 : it->second + 1;
            best[x] = length;
            answer = max(answer, length);
        }
        return answer;
    }
};

int main() {
    Solution solution;
    vector<int> example = {1, 5, 7, 5, 3, 2, 1}, same = {4, 4, 4}, wrongOrder = {3, 1};
    assert(solution.longestSubsequence(example, -2) == 4);
    assert(solution.longestSubsequence(same, 0) == 3);        // difference 0 counts copies
    assert(solution.longestSubsequence(wrongOrder, 2) == 1);  // 1 comes after 3
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time on average, one hash lookup and one write per item. O(n) space.

### P4. Wiggle Subsequence ([LeetCode 376](https://leetcode.com/problems/wiggle-subsequence/), Medium)

**Problem:** A wiggle sequence has differences between neighbours that switch between positive and negative. A zero difference is not allowed. Return the length of the longest wiggle subsequence.

**Example:** `[1, 4, 7, 2, 8, 6]` gives `5`, for example `[1, 7, 2, 8, 6]`.

**Pattern:** State machine DP, Greedy

**How to recognize it:** A longest subsequence where the rule depends on the last value **and** the last direction.

**Brute force:** The O(n^2) chain DP with two arrays: best chain ending at `i` with a rise, or with a fall.

**Key idea:** Keep two numbers: `up` is the longest wiggle so far whose last move is a rise, and `down` the same for a fall. When the array rises, `up = down + 1`. When it falls, `down = up + 1`. Equal neighbours change nothing.

Why reading only neighbours is enough: join all neighbouring steps with the same direction into one **run**, and ignore zero steps. A rise in your subsequence needs at least one rising step between its two items. A later fall needs a later falling step. So a subsequence with `m` moves needs `m` alternating runs. Taking the first item and the end of every run reaches that limit. The two numbers count these runs.

**Dry run:**

| Step | Direction | up | down |
|---|---|---|---|
| start | | 1 | 1 |
| 1 to 4 | rise | 2 | 1 |
| 4 to 7 | rise | 2 | 1 |
| 7 to 2 | fall | 2 | 3 |
| 2 to 8 | rise | 4 | 3 |
| 8 to 6 | fall | 4 | 5 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int wiggleMaxLength(vector<int>& nums) {
        int up = 1, down = 1;
        for (int i = 1; i < (int)nums.size(); i++) {
            if (nums[i] > nums[i - 1]) up = down + 1;
            else if (nums[i] < nums[i - 1]) down = up + 1;
        }
        return max(up, down);
    }
};

int main() {
    Solution solution;
    vector<int> example = {1, 4, 7, 2, 8, 6}, flat = {3, 3, 3}, pause = {1, 2, 2, 1};
    assert(solution.wiggleMaxLength(example) == 5);
    assert(solution.wiggleMaxLength(flat) == 1);
    assert(solution.wiggleMaxLength(pause) == 3);  // 1, 2, 1
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one pass. O(1) space.

### P5. Maximum Length of Pair Chain ([LeetCode 646](https://leetcode.com/problems/maximum-length-of-pair-chain/), Medium)

**Problem:** Each pair `[left, right]` has `left < right`. Pair `[c, d]` may follow `[a, b]` if `b < c`. Pick pairs in any order and find the longest chain.

**Example:** `[[1,10], [2,3], [4,5], [6,7]]` gives `3`: `[2,3], [4,5], [6,7]`.

**Pattern:** Interval scheduling, LIS DP

**How to recognize it:** "Longest chain" and free order. Each pair is an interval, and you want the most intervals that do not touch.

**Brute force:** Sort by start and run the chain DP: O(n^2). It passes for `n <= 1000`.

**Key idea:** Greedy is better. Sort by **right end**. Take a pair whenever it starts after the end of the last taken pair. Proof: let `g` be the pair with the smallest end. Take any best chain. Replace its first pair with `g`. `g` ends no later, so the second pair can still follow. So some best chain starts with `g`. Repeat with the pairs that start after `g` ends.

**Dry run:** sorted by right end.

| Pair | Last end | Starts after it? | Count |
|---|---|---|---|
| [2,3] | none | yes | 1 |
| [4,5] | 3 | yes | 2 |
| [6,7] | 5 | yes | 3 |
| [1,10] | 7 | no | 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int findLongestChain(vector<vector<int>>& pairs) {
        sort(pairs.begin(), pairs.end(), [](const vector<int>& a, const vector<int>& b) {
            return a[1] < b[1];
        });
        int count = 0, lastEnd = INT_MIN;
        for (const vector<int>& p : pairs) {
            if (p[0] > lastEnd) {  // strictly after: touching is not allowed
                count++;
                lastEnd = p[1];
            }
        }
        return count;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> example = {{1, 10}, {2, 3}, {4, 5}, {6, 7}};
    vector<vector<int>> touching = {{1, 2}, {2, 3}, {3, 4}}, copies = {{-5, -2}, {-5, -2}};
    assert(solution.findLongestChain(example) == 3);
    assert(solution.findLongestChain(touching) == 2);  // [1,2], [3,4]
    assert(solution.findLongestChain(copies) == 1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for sorting. O(log n) space for the sort's recursion.

**Follow-up:** "Each pair has a profit; maximize it." Greedy fails, because the pair that ends first may earn very little. Sort by end and use DP with binary search.

### P6. Longest String Chain ([LeetCode 1048](https://leetcode.com/problems/longest-string-chain/), Medium)

**Problem:** Word `a` comes before word `b` if inserting exactly one letter into `a`, anywhere, gives `b`. Pick words in any order and find the longest chain.

**Example:** `["cat", "at", "a", "cart", "chart", "dog"]` gives `5`: `a, at, cat, cart, chart`.

**Pattern:** LIS DP, Hash map lookup

**How to recognize it:** "Longest chain", free order, and each link makes the word one letter longer. So sort by length.

**Brute force:** Chain DP that compares all pairs: O(n^2 * L) for `n` words of length up to `L`.

**Key idea:** Do not search all earlier words. A word of length `m` has only `m` possible predecessors: delete each letter once. Look each one up in a hash map.

**Dry run:** the words by length are `a, at, cat, dog, cart, chart`.

| Word | Predecessor found | Chain length |
|---|---|---|
| a | none | 1 |
| at | a | 2 |
| cat | at | 3 |
| dog | none | 1 |
| cart | cat | 4 |
| chart | cart | 5 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int longestStrChain(vector<string>& words) {
        sort(words.begin(), words.end(), [](const string& a, const string& b) {
            return a.size() < b.size();  // predecessors are shorter, so they come first
        });
        unordered_map<string, int> best;
        int answer = 0;
        for (const string& word : words) {
            int length = 1;
            for (int k = 0; k < (int)word.size(); k++) {
                auto it = best.find(word.substr(0, k) + word.substr(k + 1));
                if (it != best.end()) length = max(length, it->second + 1);
            }
            best[word] = length;
            answer = max(answer, length);
        }
        return answer;
    }
};

int main() {
    Solution solution;
    vector<string> example = {"cat", "at", "a", "cart", "chart", "dog"};
    vector<string> reordered = {"abcd", "dbqca"}, branches = {"a", "b", "ba", "aa"};
    assert(solution.longestStrChain(example) == 5);
    assert(solution.longestStrChain(reordered) == 1);  // letters may not be rearranged
    assert(solution.longestStrChain(branches) == 2);   // equal lengths never chain
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n + n * L^2) time on average: each word builds and hashes `L` strings of length below `L`. O(n * L) space.

### P7. Largest Divisible Subset ([LeetCode 368](https://leetcode.com/problems/largest-divisible-subset/), Medium)

**Problem:** From distinct positive integers, return a largest subset in which, for every pair, one number divides the other.

**Example:** `[4, 3, 9, 2, 8, 16]` gives `[2, 4, 8, 16]`, in any order.

**Pattern:** LIS DP, Sorting

**How to recognize it:** A "subset", so you may sort. The rule is about all pairs, but sorting reduces it to neighbours.

**Brute force:** Check all `2^n` subsets. With `n = 1000`, that is impossible.

**Key idea:** Sort. If `a` divides `b` and `b` divides `c`, then `a` divides `c`. So in sorted order, a new number only has to be divisible by the **last** one in the chain. And every valid subset, once sorted, is such a chain.

**Dry run:** sorted: `[2, 3, 4, 8, 9, 16]`.

| Number | Best earlier divisor | len |
|---|---|---|
| 2 | none | 1 |
| 3 | none | 1 |
| 4 | 2 | 2 |
| 8 | 4 | 3 |
| 9 | 3 | 2 |
| 16 | 8 | 4 |

Follow parents from 16: `16, 8, 4, 2`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> largestDivisibleSubset(vector<int>& nums) {
        sort(nums.begin(), nums.end());
        int n = (int)nums.size(), end = 0;
        vector<int> len(n, 1), parent(n, -1);
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < i; j++) {
                if (nums[i] % nums[j] == 0 && len[j] + 1 > len[i]) {
                    len[i] = len[j] + 1;
                    parent[i] = j;
                }
            }
            if (len[i] > len[end]) end = i;
        }
        vector<int> subset;
        for (int i = end; i != -1; i = parent[i]) subset.push_back(nums[i]);
        return subset;  // largest first, any order is accepted
    }
};

vector<int> solveSorted(vector<int> nums) {
    vector<int> subset = Solution().largestDivisibleSubset(nums);
    sort(subset.begin(), subset.end());
    return subset;
}

int main() {
    assert((solveSorted({4, 3, 9, 2, 8, 16}) == vector<int>{2, 4, 8, 16}));
    assert((solveSorted({7}) == vector<int>{7}));
    assert((solveSorted({2, 3, 9, 27, 4}) == vector<int>{3, 9, 27}));  // not from the smallest
    assert((solveSorted({2000000000, 5, 1000000000}) == vector<int>{5, 1000000000, 2000000000}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time, because each pair is tested once. O(n) space.

**Follow-up:** "Can you use `tails`?" Not directly. A smaller last number is not always better, as section 6 shows.

### P8. Longest Arithmetic Subsequence ([LeetCode 1027](https://leetcode.com/problems/longest-arithmetic-subsequence/), Medium)

**Problem:** Return the length of the longest subsequence whose neighbouring differences are all equal. The array has 2 to 1500 elements, each from 0 to 500.

**Example:** `[9, 4, 7, 2, 10]` gives `3`, from `[4, 7, 10]`.

**Pattern:** LIS DP

**How to recognize it:** It is P3 without a given difference. Now the last value alone does not say what can come next.

**Brute force:** Choose the first two items, then scan to extend: O(n^3).

**Key idea:** The state is (last index, difference). `len[i][d]` is the longest arithmetic chain that ends at `i` with difference `d`. For each earlier `j`, let `d = nums[i] - nums[j]` and extend `len[j][d]`. A start of 1 means "just `j`", so any pair gets length 2.

**Dry run:** only the step that reaches 3 matters. At value 10, the earlier value 7 gives `d = 3`. `len[2][3]` is already 2 (the pair `4, 7`), so the new length is 3. Every other pair has length 2.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int longestArithSeqLength(vector<int>& nums) {
        const int OFFSET = 500;  // differences run from -500 to 500
        int n = (int)nums.size(), answer = 1;
        vector<vector<int>> len(n, vector<int>(2 * OFFSET + 1, 1));
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < i; j++) {
                int d = nums[i] - nums[j] + OFFSET;
                len[i][d] = max(len[i][d], len[j][d] + 1);
                answer = max(answer, len[i][d]);
            }
        }
        return answer;
    }
};

int main() {
    Solution solution;
    vector<int> example = {9, 4, 7, 2, 10}, same = {7, 7, 7, 7};
    vector<int> falling = {20, 1, 15, 3, 10, 5, 8}, two = {0, 500};
    assert(solution.longestArithSeqLength(example) == 3);
    assert(solution.longestArithSeqLength(same) == 4);     // difference 0
    assert(solution.longestArithSeqLength(falling) == 4);  // 20, 15, 10, 5
    assert(solution.longestArithSeqLength(two) == 2);
    cout << "All tests passed\n";
}
```

**Complexity:** with `D = 1001` possible differences, O(n^2 + n * D) time: all pairs, plus building the table. O(n * D) space.

**Follow-up:** "Values up to a billion?" Use one hash map for each index: O(n^2) time on average and O(n^2) space.

### P9. Number of Longest Increasing Subsequence ([LeetCode 673](https://leetcode.com/problems/number-of-longest-increasing-subsequence/), Medium)

**Problem:** Count the strictly increasing subsequences that have the maximum length. Different positions count as different subsequences. The answer fits in a 32-bit integer.

**Example:** `[1, 3, 5, 4, 7]` gives `2`: `[1, 3, 5, 7]` and `[1, 3, 4, 7]`.

**Pattern:** LIS DP, Counting DP

**How to recognize it:** "How many" longest chains. `tails` keeps one end per length and forgets how many chains exist.

**Brute force:** Check all `2^n` subsets.

**Key idea:** Store `len[i]` and `cnt[i]`, the number of longest chains that end at `i`. For each earlier smaller `j`: if `len[j] + 1` is **better**, copy `cnt[j]`. If it is **equal**, add `cnt[j]`. No chain is counted twice, because each has one second-to-last item.

**Dry run:**

| Value | Predecessors that give the best length | len | cnt |
|---|---|---|---|
| 1 | none | 1 | 1 |
| 3 | 1 | 2 | 1 |
| 5 | 3 | 3 | 1 |
| 4 | 3 | 3 | 1 |
| 7 | 5 and 4 | 4 | 1 + 1 = 2 |

**An overflow trap:** only the final answer is promised to fit. Counts for **shorter** chains can be huge. Use an unsigned type, whose overflow is defined (it wraps around). Every count that feeds the answer is no larger than the answer, so it stays exact.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int findNumberOfLIS(vector<int>& nums) {
        int n = (int)nums.size(), longest = 0;
        vector<int> len(n, 1);
        vector<unsigned long long> cnt(n, 1);
        unsigned long long total = 0;
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < i; j++) {
                if (nums[j] >= nums[i]) continue;
                if (len[j] + 1 > len[i]) {
                    len[i] = len[j] + 1;
                    cnt[i] = cnt[j];  // the old, shorter chains no longer count
                } else if (len[j] + 1 == len[i]) {
                    cnt[i] += cnt[j];
                }
            }
            if (len[i] > longest) {
                longest = len[i];
                total = cnt[i];
            } else if (len[i] == longest) {
                total += cnt[i];
            }
        }
        return (int)total;
    }
};

int main() {
    Solution solution;
    vector<int> example = {1, 3, 5, 4, 7}, same = {2, 2, 2}, mixed = {1, 2, 4, 3, 5, 4, 7, 2};
    assert(solution.findNumberOfLIS(example) == 2);
    assert(solution.findNumberOfLIS(same) == 3);
    assert(solution.findNumberOfLIS(mixed) == 3);

    vector<int> trap;  // 70 pairs give 2^70 chains of length 70
    for (int k = 0; k < 70; k++) trap.insert(trap.end(), {1001 + 2 * k, 1000 + 2 * k});
    for (int value = 1; value <= 80; value++) trap.push_back(value);  // one chain of length 80
    assert(solution.findNumberOfLIS(trap) == 1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time for all pairs. O(n) space.

**Follow-up:** "Faster?" A [Fenwick tree](../12-advanced-data-structures/03-fenwick-tree.md) over value ranks that stores (best length, count) gives O(n log n).

### P10. Find the Longest Valid Obstacle Course at Each Position ([LeetCode 1964](https://leetcode.com/problems/find-the-longest-valid-obstacle-course-at-each-position/), Hard)

**Problem:** For each index `i`, return the length of the longest non-decreasing subsequence of `obstacles[0..i]` that ends with `obstacles[i]`.

**Example:** `[2, 3, 1, 3, 2, 3]` gives `[1, 2, 1, 3, 2, 4]`. At the last index the course is `2, 3, 3, 3`.

**Pattern:** LIS DP

**How to recognize it:** "For each position", "must include this one", "not shorter than the one before". And `n` is up to 100,000.

**Brute force:** The O(n^2) DP, about 5 billion pairs.

**Key idea:** The slot where `x` lands in `tails`, plus 1, is the answer for `x`. Equal heights may chain, so use `upper_bound`.

**Dry run:**

| x | Slot p | tails after | Answer p + 1 |
|---|---|---|---|
| 2 | 0 | [2] | 1 |
| 3 | 1 | [2, 3] | 2 |
| 1 | 0 | [1, 3] | 1 |
| 3 | 2 | [1, 3, 3] | 3 |
| 2 | 1 | [1, 2, 3] | 2 |
| 3 | 3 | [1, 2, 3, 3] | 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> longestObstacleCourseAtEachPosition(vector<int>& obstacles) {
        vector<int> tails, answer;
        for (int x : obstacles) {
            // upper_bound: an equal tail stays, and x goes after it
            int p = upper_bound(tails.begin(), tails.end(), x) - tails.begin();
            if (p == (int)tails.size()) tails.push_back(x);
            else tails[p] = x;
            answer.push_back(p + 1);
        }
        return answer;
    }
};

int main() {
    Solution solution;
    vector<int> example = {2, 3, 1, 3, 2, 3}, same = {3, 3, 3}, falling = {5, 4, 3};
    assert((solution.longestObstacleCourseAtEachPosition(example) == vector<int>{1, 2, 1, 3, 2, 4}));
    assert((solution.longestObstacleCourseAtEachPosition(same) == vector<int>{1, 2, 3}));
    assert((solution.longestObstacleCourseAtEachPosition(falling) == vector<int>{1, 1, 1}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time, one binary search for each index. O(n) space.

### P11. Minimum Number of Removals to Make Mountain Array ([LeetCode 1671](https://leetcode.com/problems/minimum-number-of-removals-to-make-mountain-array/), Hard)

**Problem:** A mountain strictly rises to one peak and then strictly falls, with at least one item on each side of the peak. Find the fewest removals that leave a mountain. At least one mountain is guaranteed.

**Example:** `[2, 1, 1, 5, 6, 2, 3, 1]` gives `3`. One longest mountain is `[1, 5, 6, 3, 1]`.

**Pattern:** LIS DP, Prefix and suffix scan

**How to recognize it:** "Fewest removals" means "longest subsequence to keep". "Up then down" means two LIS runs that meet.

**Brute force:** Try all `2^n` subsets.

**Key idea:** Let `left[i]` be the LIS that ends at `i`. Let `right[i]` be the longest strictly decreasing subsequence that starts at `i`: it is the LIS ending at `i` in the **reversed** array. With peak `i`, the longest mountain is `left[i] + right[i] - 1`, because the peak is counted twice. Both values must be at least 2.

**Dry run:**

| i | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| nums | 2 | 1 | 1 | 5 | 6 | 2 | 3 | 1 |
| left | 1 | 1 | 1 | 2 | 3 | 2 | 3 | 1 |
| right | 2 | 1 | 1 | 3 | 3 | 2 | 2 | 1 |
| mountain | no | no | no | 4 | 5 | 3 | 4 | no |

The best is 5, so we remove `8 - 5 = 3`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    // result[i] = length of the strict LIS that ends at index i
    vector<int> lisEndingAt(const vector<int>& nums) {
        vector<int> tails, result;
        for (int x : nums) {
            int p = lower_bound(tails.begin(), tails.end(), x) - tails.begin();
            if (p == (int)tails.size()) tails.push_back(x);
            else tails[p] = x;
            result.push_back(p + 1);
        }
        return result;
    }

public:
    int minimumMountainRemovals(vector<int>& nums) {
        int n = (int)nums.size(), longest = 0;
        vector<int> left = lisEndingAt(nums);
        vector<int> right = lisEndingAt(vector<int>(nums.rbegin(), nums.rend()));
        reverse(right.begin(), right.end());  // back to the original indexes
        for (int i = 0; i < n; i++) {
            if (left[i] > 1 && right[i] > 1) longest = max(longest, left[i] + right[i] - 1);
        }
        return n - longest;
    }
};

int main() {
    Solution solution;
    vector<int> example = {2, 1, 1, 5, 6, 2, 3, 1}, ready = {1, 3, 1};
    vector<int> trap = {10, 9, 8, 7, 6, 5, 4, 5, 4};  // the long fall from 10 has no rise
    assert(solution.minimumMountainRemovals(example) == 3);
    assert(solution.minimumMountainRemovals(ready) == 0);
    assert(solution.minimumMountainRemovals(trap) == 6);  // only 4, 5, 4
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for two passes with binary search. O(n) space.

**Edge cases:** a long one-sided slope, which is not a mountain; flat neighbours near the peak.

**Follow-up:** "Longest bitonic subsequence, where one side may be empty?" Remove the `> 1` conditions.

### P12. Russian Doll Envelopes ([LeetCode 354](https://leetcode.com/problems/russian-doll-envelopes/), Hard)

**Problem:** Envelope `A` fits into `B` only if both its width and height are **strictly** smaller. No rotation. Find the largest number of envelopes nested one inside another.

**Example:** `[[4,5], [2,3], [4,6], [6,7], [5,4]]` gives `3`: `[2,3]` in `[4,5]` in `[6,7]`.

**Pattern:** LIS DP, Sorting with custom order

**How to recognize it:** Free order, and **two** numbers that must both grow. Sorting handles one number. LIS handles the other.

**Brute force:** Sort and run the O(n^2) chain DP. With `n = 100,000`, it is too slow.

**Key idea:** Sort by width ascending. For equal widths, sort by height **descending**. Then take the strict LIS of the heights.

- Every nesting chain appears in this order with strictly rising heights.
- Every strictly rising chain of heights nests. Its widths never fall. Two equal widths cannot both be in it, because their heights are listed from high to low. So its widths strictly rise.

**Dry run:** sorted: `[2,3], [4,6], [4,5], [5,4], [6,7]`.

| Height | tails after |
|---|---|
| 3 | [3] |
| 6 | [3, 6] |
| 5 | [3, 5] |
| 4 | [3, 4] |
| 7 | [3, 4, 7] |

The answer is 3. With ties sorted **ascending**, the heights would be `3, 5, 6, 4, 7`. The LIS `3, 5, 6, 7` has length 4, which is wrong: it nests two envelopes of width 4.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxEnvelopes(vector<vector<int>>& envelopes) {
        sort(envelopes.begin(), envelopes.end(), [](const vector<int>& a, const vector<int>& b) {
            if (a[0] != b[0]) return a[0] < b[0];
            return a[1] > b[1];  // equal widths must never chain
        });
        vector<int> tails;
        for (const vector<int>& e : envelopes) {
            auto it = lower_bound(tails.begin(), tails.end(), e[1]);
            if (it == tails.end()) tails.push_back(e[1]);
            else *it = e[1];
        }
        return (int)tails.size();
    }
};

int main() {
    Solution solution;
    vector<vector<int>> example = {{4, 5}, {2, 3}, {4, 6}, {6, 7}, {5, 4}};
    vector<vector<int>> same = {{1, 1}, {1, 1}, {1, 1}};
    vector<vector<int>> ties = {{2, 100}, {3, 200}, {4, 300}, {5, 500}, {5, 400},
                                {5, 250}, {6, 370}, {6, 360}, {7, 380}};
    assert(solution.maxEnvelopes(example) == 3);
    assert(solution.maxEnvelopes(same) == 1);
    assert(solution.maxEnvelopes(ties) == 5);  // heights 100, 200, 300, 360, 380
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for the sort and the binary searches. O(n) space.

**Follow-up:** "Touching sizes may nest (`<=`)?" Sort ties by height **ascending** and use `upper_bound`. "Three dimensions?" Two numbers remain after sorting, so one `tails` array is not enough. Start with the O(n^2) chain DP.

### P13. Minimum Operations to Make a Subsequence ([LeetCode 1713](https://leetcode.com/problems/minimum-operations-to-make-a-subsequence/), Hard)

**Problem:** `target` has distinct integers. In one operation you insert any integer anywhere in `arr`. Find the fewest operations that make `target` a subsequence of `arr`.

**Example:** `target = [7, 3, 9, 5]`, `arr = [3, 7, 5, 9, 3, 5]` gives `1`. `arr` already holds `7, 9, 5` in order.

**Pattern:** LIS DP, Hash map lookup

**How to recognize it:** It is a longest common subsequence (LCS) problem, but one side has **no repeats** and both lengths reach 100,000.

**Brute force:** The answer is `target.size() - LCS`, since each unmatched target item needs its own insertion. The LCS table is O(n * m), about 10 billion cells.

**Key idea:** Replace each value of `arr` by its **position in `target`**, and drop values that are not in `target`. A common subsequence is now exactly a strictly increasing sequence of positions. So LCS becomes LIS.

**Dry run:** positions are `7:0, 3:1, 9:2, 5:3`.

| Value in arr | Position x | tails after |
|---|---|---|
| 3 | 1 | [1] |
| 7 | 0 | [0] |
| 5 | 3 | [0, 3] |
| 9 | 2 | [0, 2] |
| 3 | 1 | [0, 1] |
| 5 | 3 | [0, 1, 3] |

LCS is 3, so the answer is `4 - 3 = 1`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minOperations(vector<int>& target, vector<int>& arr) {
        unordered_map<int, int> position;
        for (int i = 0; i < (int)target.size(); i++) position[target[i]] = i;
        vector<int> tails;
        for (int value : arr) {
            auto found = position.find(value);
            if (found == position.end()) continue;  // can never be matched
            int x = found->second;
            auto it = lower_bound(tails.begin(), tails.end(), x);  // strict: use a position once
            if (it == tails.end()) tails.push_back(x);
            else *it = x;
        }
        return (int)(target.size() - tails.size());
    }
};

int main() {
    Solution solution;
    vector<int> target = {7, 3, 9, 5}, arr = {3, 7, 5, 9, 3, 5};
    vector<int> one = {1}, copies = {1, 1, 1}, pair12 = {1, 2}, other = {8, 9};
    assert(solution.minOperations(target, arr) == 1);
    assert(solution.minOperations(one, copies) == 0);
    assert(solution.minOperations(pair12, copies) == 1);  // copies of 1 match only once
    assert(solution.minOperations(pair12, other) == 2);   // nothing in common
    cout << "All tests passed\n";
}
```

**Complexity:** with `n = target.size()` and `m = arr.size()`, O(n + m log n) time on average, because of the hash map. O(n) space.

**Follow-up:** "What if `target` has repeats?" For each `arr` value, feed **all** its positions in decreasing order, so that one `arr` item cannot be used twice. In the worst case that is O(n * m) positions.

## Common pitfalls

1. **Returning `len[n - 1]`.** The best chain may end anywhere. Return the maximum over all `i`.
2. **Printing `tails` as the sequence.** Its slots come from different chains. Use `tailIndex` and `parent`.
3. **Mixing up `lower_bound` and `upper_bound`.** Test with `[2, 2]`: strict gives 1, non-decreasing gives 2.
4. **Envelopes with ties sorted ascending.** Then two envelopes of equal width chain. Sort ties by height descending.
5. **A chain DP in the wrong order.** Sorting words alphabetically puts `ab` before `b`, so the link `b -> ab` is lost. Sort by length.
6. **Using `tails` for any chain problem.** It fails for divisibility, for maximum sum and for counting.
7. **Counting wrongly.** Adding 1 for each good `j` loses chains, because `j` may end many of them. Copy `cnt[j]` for a better length and add it for an equal one.
8. **A mountain with no rise or no fall.** Check `left[i] > 1` and `right[i] > 1` before you join.

## Practice list

- [ ] [Longest Continuous Increasing Subsequence](https://leetcode.com/problems/longest-continuous-increasing-subsequence/) (LeetCode 674, Easy): no skipping, so one running counter.
- [ ] [Longest Mountain in Array](https://leetcode.com/problems/longest-mountain-in-array/) (LeetCode 845, Medium): the contiguous mountain; compare it with P11.
- [ ] [Best Team With No Conflicts](https://leetcode.com/problems/best-team-with-no-conflicts/) (LeetCode 1626, Medium): sort by (age, score), then maximum sum non-decreasing subsequence.
- [ ] [Sorting Three Groups](https://leetcode.com/problems/sorting-three-groups/) (LeetCode 2826, Medium): keep the longest non-decreasing subsequence.
- [ ] [Length of Longest Fibonacci Subsequence](https://leetcode.com/problems/length-of-longest-fibonacci-subsequence/) (LeetCode 873, Medium): the state is the last two items.
- [ ] [Longest Ideal Subsequence](https://leetcode.com/problems/longest-ideal-subsequence/) (LeetCode 2370, Medium): keep the best length for each last letter.
- [ ] [Delete Columns to Make Sorted III](https://leetcode.com/problems/delete-columns-to-make-sorted-iii/) (LeetCode 960, Hard): a chain of columns that must hold in every row.
- [ ] [Minimum Operations to Make the Array K-Increasing](https://leetcode.com/problems/minimum-operations-to-make-the-array-k-increasing/) (LeetCode 2111, Hard): split into k separate arrays, then non-decreasing LIS on each.
- [ ] [Maximum Height by Stacking Cuboids](https://leetcode.com/problems/maximum-height-by-stacking-cuboids/) (LeetCode 1691, Hard): sort inside each box, sort the boxes, then a heaviest chain.
- [ ] [Maximum Profit in Job Scheduling](https://leetcode.com/problems/maximum-profit-in-job-scheduling/) (LeetCode 1235, Hard): a weighted pair chain with binary search.
- [ ] [Longest Increasing Subsequence II](https://leetcode.com/problems/longest-increasing-subsequence-ii/) (LeetCode 2407, Hard): segment tree over values; see [DP optimizations](15-dp-optimizations.md).
- [ ] [Make Array Strictly Increasing](https://leetcode.com/problems/make-array-strictly-increasing/) (LeetCode 1187, Hard): DP that keeps the smallest last value for each number of replacements.

## Interview questions

<details>
<summary><strong>Q1. What does the tails array mean? Is it the longest increasing subsequence?</strong></summary>

Slot `k` holds the smallest last value of any increasing subsequence of length `k + 1` seen so far. The slots can come from different chains, so the array is usually not a subsequence. Only its size is the answer. To get a real chain, I also store indexes and parent links.

</details>

<details>
<summary><strong>Q2. Why can you binary search tails, and why is changing one slot enough?</strong></summary>

In the strict version it is strictly increasing: cut the last item off a chain, and the end gets smaller. A new value `x` can end a chain of length `k + 1` only if `k = 0` or `tails[k - 1] < x`. It improves slot `k` only if that slot is new or `x < tails[k]`. Only the first slot with a value of at least `x` (or a new slot at the end) can pass both tests.

</details>

<details>
<summary><strong>Q3. How do you change the solution for non-decreasing subsequences?</strong></summary>

I replace `lower_bound` with `upper_bound`. An equal value then goes after the old one and does not replace it. In the O(n^2) version, I change `<` to `<=`.

</details>

<details>
<summary><strong>Q4. In Russian Doll Envelopes, why sort equal widths by height descending?</strong></summary>

Envelopes with the same width cannot nest. In descending height order, a strictly increasing subsequence can take at most one of them. So plain LIS on heights is enough.

</details>

<details>
<summary><strong>Q5. When is the O(n log n) method not enough?</strong></summary>

It keeps one number for each length, so a smaller end must always be at least as good. That is false when the rule is divisibility, when items have weights, or when I must count chains. Then I use the O(n^2) chain DP. If the rule is about a range of values, a Fenwick tree or a segment tree can speed it up.

</details>
