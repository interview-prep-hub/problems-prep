# Meet in the Middle

> **Level:** Advanced · **Priority:** T2 · **Time:** 150 min · **Read first:** [Backtracking: subsets](02-backtracking-subsets.md), [Binary search basics](../04-sorting-searching/06-binary-search-basics.md), [Two pointers: opposite ends](../05-core-patterns/01-two-pointers-opposite-ends.md) · **Next:** [NP-hard problems and approximation](09-np-hard-and-approximation.md)

Meet in the middle splits a search into two halves, solves each half by brute force, and then joins the two result lists quickly. It replaces an impossible search of 2^40 subsets with two lists of about a million sums each.

## Quick revision

- A **subset** is any selection of the items, including none and all of them. n items have 2^n subsets.
- 2^40 is about 1.1 * 10^12 (too slow). 2^20 is about 10^6 (easy).
- **Main clue:** n is about 30 to 44, and the numbers are too big for a DP (dynamic programming) table with one cell for every possible sum.
- **Step 1:** split the items into a left half and a right half.
- **Step 2:** list the sum of every subset of each half.
- **Step 3:** join the lists. For each left sum `a`, search the right list for a good partner `b`.
- Every subset of all items is exactly one pair (left part, right part), so nothing is lost.
- **Never try all pairs.** That is 2^n work again. Sort one list, or both.
- **Exact sum:** look for `target - a` with binary search or a hash set.
- **Closest sum:** check the first `b >= goal - a` and the value just before it, or walk two pointers.
- **Count with sum at most S:** sort both lists. Walk one up and the other down.
- **Exactly k items must be chosen:** keep a separate list for each count. Join count `j` with count `k - j`.
- **Cost:** O(2^(n/2) * n) time with sorting, O(2^(n/2)) memory.
- **Types:** sums and pair counts often need `long long`. There can be 2^40 subsets.

## How to recognize it

Ask these four questions. If all four answers are yes, use meet in the middle.

1. Is n too big to try all 2^n choices, but small, about 30 to 44?
2. Does each item make its own small choice, such as take or skip, or left group or right group?
3. Can the result of a full choice be built from the result of the left half and the result of the right half? A sum can: it is `a + b`.
4. Given a left result `a`, can you find its best partner fast, with a hash lookup, a binary search or two pointers?

Then check the size of the numbers. This decides between the three usual tools.

| n | Numbers and target | Use |
|---|---|---|
| up to about 22 | any size | Try all 2^n subsets. It is simpler. |
| large, such as 200 | small: n * (sum of all absolute values) is about 10^8 or less | [Knapsack DP](../09-dynamic-programming/04-zero-one-knapsack.md) |
| about 23 to 44, most often 30 to 40 | large, such as 10^7 or 10^12 | **Meet in the middle** |
| large | large | Neither works in general. Look for special structure in the problem. |

| Words or shapes in the problem | What they tell you |
|---|---|
| `n <= 40`, "subsequence" or "subset", "sum" | Two halves of 20. In a sum problem, order does not matter, so a subsequence is the same as a subset |
| `n <= 30`, "split into two arrays" | Two halves of 15 |
| Values up to 10^7 or 10^9 with a tiny n | A table indexed by sum is too big |
| "closest to goal", "minimize the absolute difference" | Sorted half lists, then binary search or two pointers |
| "two arrays of equal length" | Group the half sums by how many items they use |
| "how many subsets have sum at most S" | Sort both lists and count partners |
| Four arrays, pick one value from each | Join the pair sums of two arrays with the pair sums of the other two |
| A known start state and a known goal state, many branches at each step | Search from both ends |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| n up to 100 or more, values and target small | [0/1 knapsack](../09-dynamic-programming/04-zero-one-knapsack.md) | 2^50 is hopeless, but the table has only n * target cells. |
| n at most about 20, with rules between items (who is paired with whom, which order) | [Bitmask DP](../09-dynamic-programming/12-bitmask-dp.md) or [backtracking](04-backtracking-constraint-search.md) | The two halves depend on each other, so one number per half is not enough. |
| You must list all subsets | [Backtracking: subsets](02-backtracking-subsets.md) | The output itself has 2^n entries. No split can shrink it. |
| Pick exactly 2, 3 or 4 items with a target sum | [Two pointers](../05-core-patterns/01-two-pointers-opposite-ends.md) or [hashing](../02-arrays-strings-hashing/04-hashing-patterns.md) | The number of choices is a small polynomial such as n^3. There is no 2^n. |
| The chosen items must be **contiguous** (next to each other) | [Prefix sums](../05-core-patterns/06-prefix-sums.md) or a [sliding window](../05-core-patterns/05-sliding-window-variable.md) | There are only about n^2 / 2 such pieces. |
| Large n, and "take the biggest first" can be proved | [Greedy](06-greedy-foundations.md) | No search is needed. |

## 1. The idea in plain English

You and a friend must pay exactly 16 together. You hold the coins 3 and 5. Your friend holds 8 and 11.

One slow way is to try every group of the four coins. A faster way is this. You write down every amount **you** can pay. Your friend does the same. Then you look for one number from each paper that adds to 16.

```text
nums = [3, 5, 8, 11]      target = 16

left half  [3, 5]    sums:  {}=0   {3}=3   {5}=5    {3,5}=8
right half [8, 11]   sums:  {}=0   {8}=8   {11}=11  {8,11}=19
```

| Left sum a | Partner needed: 16 - a | In the right list? |
|---|---|---|
| 0 | 16 | no |
| 3 | 13 | no |
| 5 | 11 | yes: `{5} + {11} = 16` |

You built 4 + 4 = 8 sums, not all 16 subsets. With 4 items the gain is small. With 40 items it is huge.

## 2. Why it works and what it saves

**Nothing is lost.** Take any subset of all the items. Cut it into the items from the left half and the items from the right half. That gives one pair. In the other direction, any left subset plus any right subset is a subset of all the items. So "is there a subset with sum 16" and "is there a pair `a + b = 16`" are the same question.

**The saving comes from the join.** There are still 2^n pairs. You do not look at them one by one. For a fixed `a`, you know which `b` you want, and a sorted list or a hash set finds it without reading all the others.

| n | All subsets: 2^n | One half: 2^(n/2) |
|---|---|---|
| 20 | about 10^6 | 1,024 |
| 30 | about 10^9 | 32,768 |
| 40 | about 1.1 * 10^12 | about 10^6 |
| 50 | about 1.1 * 10^15 | about 3.4 * 10^7 |

At n = 50, one list of `long long` sums takes about 268 MB, so memory becomes the limit.

**Why halves of equal size?** With k items on the left, you build 2^k + 2^(n-k) sums. For n = 40, a split of 20 and 20 builds about 2 million. A split of 10 and 30 builds about a billion.

## 3. Step one: list every sum of a half

**Doubling.** Start with the empty subset, whose sum is 0. For each new item `x`, every old subset gives two subsets: one without `x` (already in the list) and one with `x`. So you copy the list and add `x` to the copy.

```text
items [8, 3, 5]
start     [0]
add 8     [0, 8]
add 3     [0, 8, 3, 11]
add 5     [0, 8, 3, 11, 5, 13, 8, 16]
```

A useful side effect: write index `i` in binary. Its 1 bits tell you which items are in that sum. Number the bits from the right and the items from the left, both from 0. Index 6 is `110`: bits 1 and 2 are set, so it holds items 1 and 2, and 3 + 5 = 8. (A **bitmask** is a number used this way. See [bit manipulation](../05-core-patterns/17-bit-manipulation.md).)

**Doubling with merge, so the list stays sorted.** The old list is sorted. The copy with `x` added is also sorted. Merge the two, as in [merge sort](../04-sorting-searching/02-merge-sort.md).

```text
items [8, 3, 5]
start     [0]
add 8     merge [0] and [8]                    -> [0, 8]
add 3     merge [0, 8] and [3, 11]             -> [0, 3, 8, 11]
add 5     merge [0, 3, 8, 11] and [5, 8, 13, 16]
          -> [0, 3, 5, 8, 8, 11, 13, 16]
```

The merges write 2 + 4 + 8 + ... + 2^m values for m items. That is less than 2 * 2^m, so you get a sorted list in O(2^m) time. Building first and sorting afterwards costs O(2^m * m).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// All subset sums of nums[from, to). Index i holds the sum of the items whose bits are set in i.
vector<long long> allSums(const vector<long long>& nums, int from, int to) {
    vector<long long> sums = {0};  // the empty subset
    for (int i = from; i < to; i++) {
        int size = sums.size();
        for (int k = 0; k < size; k++) sums.push_back(sums[k] + nums[i]);
    }
    return sums;
}

// The same sums in increasing order, without a separate sort.
vector<long long> sortedSums(const vector<long long>& nums, int from, int to) {
    vector<long long> sums = {0};
    for (int i = from; i < to; i++) {
        vector<long long> withItem = sums;
        for (long long& s : withItem) s += nums[i];  // adding one value keeps the order
        vector<long long> merged;
        merge(sums.begin(), sums.end(), withItem.begin(), withItem.end(), back_inserter(merged));
        sums = merged;
    }
    return sums;
}

int main() {
    vector<long long> items = {8, 3, 5};
    assert((allSums(items, 0, 3) == vector<long long>{0, 8, 3, 11, 5, 13, 8, 16}));
    assert((sortedSums(items, 0, 3) == vector<long long>{0, 3, 5, 8, 8, 11, 13, 16}));
    assert((sortedSums(items, 1, 1) == vector<long long>{0}));  // empty range: only the empty subset

    vector<long long> mixed = {4, -7, 0, 4, -1, 9};  // negative, zero and repeated values
    vector<long long> plain = allSums(mixed, 0, 6);
    sort(plain.begin(), plain.end());
    assert(plain.size() == 64 && plain == sortedSums(mixed, 0, 6));
    assert(plain.front() == -8 && plain.back() == 17);  // all negatives, all positives
    cout << "All tests passed\n";
}
```

## 4. Step two: join the two lists

Call the left list `A` and the right list `B`. What you do depends on the question.

| Question | For each `a` in `A`, in sorted `B` | Faster with both sorted |
|---|---|---|
| Is some sum equal to T? | `binary_search` for `T - a`, or use a hash set | two pointers |
| How many subsets have sum T? | size of `equal_range` of `T - a`, or a hash map of counts | two pointers over groups of equal values |
| How many have sum at most S? | count the values `<= S - a` with `upper_bound` | one pointer moves down `B` |
| Which sum is closest to T? | `lower_bound` of `T - a`, and the value before it | two pointers |
| Largest sum at most S? | the last value `<= S - a` | two pointers |
| Items have weight and value: best value with weight at most W? | sort `B` by weight, store the best value of each prefix, then binary search by weight | one pointer moves down `B` |

The names in the table are C++ functions for a **sorted** list. `binary_search` says whether a value is present. `lower_bound(x)` points to the first value `>= x`. `upper_bound(x)` points to the first value `> x`. `equal_range(x)` returns both, and the distance between them is the number of copies of `x`.

**How two pointers work on two lists.** Put `i` on the smallest value of `A` and `j` on the largest value of `B`. Look at `A[i] + B[j]` and compare it with the target.

- **Too small:** `A[i]` is finished. Its largest remaining partner is `B[j]`, so no other pair with `A[i]` is bigger than this one. Move `i` up.
- **Too big:** `B[j]` is finished. Its smallest remaining partner is `A[i]`, so no other pair with `B[j]` is smaller than this one. Move `j` down.

Each step drops one value that cannot give anything better. So the walk takes at most `|A| + |B|` steps.

**Total cost.** Sorted lists built by merging, joined with two pointers, take O(2^(n/2)) time. If you sort and binary search, it is O(2^(n/2) * n). Both are fine for n = 40. Memory is O(2^(n/2)).

### The same idea in other shapes

- **Four arrays.** Store the sums of one value from each of the first two arrays. Then look up the negated sums from the other two. This costs O(n^2) on average instead of O(n^4). It is solved in [hashing patterns](../02-arrays-strings-hashing/04-hashing-patterns.md).
- **Three choices per item** (first group, second group, unused). Each half has 3^(n/2) outcomes instead of 3^n in total.
- **Search from both ends.** When you know the start and the goal, grow a search from each side until they touch. This is bidirectional BFS, covered in [BFS shortest path patterns](../08-graphs/04-bfs-shortest-path-patterns.md). If each state has b neighbors and the answer is d steps, the work drops from about b^d to about 2 * b^(d/2).

## 5. Solved problems

### P1. Subset sum with n = 40 (Classic, Medium)

**Problem:** You get at most 40 integers and a target. Each of them is between -10^12 and 10^12. Is there a subset whose sum is exactly the target? The empty subset counts, with sum 0.

**Example:** `nums = [9, 4, 6, 15, 2]`, `target = 19` gives `true`, because 4 + 15 = 19.

**Pattern:** Meet in the middle

**How to recognize it:** "Subset" and "exact sum" sound like knapsack. But the values go up to 10^12, so no table can be indexed by sum. n = 40 is the second clue: 2^40 is too big and 2^20 is not.

**Brute force:** Build the sum of every subset. O(2^n) time with doubling, which is about 10^12 steps for n = 40.

**Key idea:** A subset sum is `a + b`, where `a` comes from the left half and `b` from the right half. For each `a`, the only useful `b` is `target - a`.

**Dry run:** on the example. The left half is `[9, 4]` and the right half is `[6, 15, 2]`. The right sums, sorted, are `[0, 2, 6, 8, 15, 17, 21, 23]`.

| a (left sum) | Needed: 19 - a | Found in the right list? |
|---|---|---|
| 0 | 19 | no |
| 9 | 10 | no |
| 4 | 15 | yes, return true |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solver {
public:
    // At most 40 numbers. Numbers and target are between -10^12 and 10^12.
    bool subsetWithSum(const vector<long long>& nums, long long target) {
        int n = nums.size();
        vector<long long> left = allSums(nums, 0, n / 2);
        vector<long long> right = allSums(nums, n / 2, n);  // gets the extra item when n is odd
        sort(right.begin(), right.end());                   // only the searched list must be sorted
        for (long long a : left)
            if (binary_search(right.begin(), right.end(), target - a)) return true;
        return false;
    }

private:
    vector<long long> allSums(const vector<long long>& nums, int from, int to) {
        vector<long long> sums = {0};
        for (int i = from; i < to; i++) {
            int size = sums.size();
            for (int k = 0; k < size; k++) sums.push_back(sums[k] + nums[i]);
        }
        return sums;
    }
};

int main() {
    Solver solver;
    assert(solver.subsetWithSum({9, 4, 6, 15, 2}, 19));
    assert(!solver.subsetWithSum({3, 5, 8, 11}, 15));
    assert(solver.subsetWithSum({}, 0));               // the empty subset
    assert(!solver.subsetWithSum({}, 1));
    assert(solver.subsetWithSum({-7, 3, 10}, -4));     // -7 + 3

    // 40 powers of two: their subset sums are exactly 0 .. 2^40 - 1.
    vector<long long> powers;
    for (int i = 0; i < 40; i++) powers.push_back(1LL << i);
    assert(solver.subsetWithSum(powers, 987654321987LL));
    assert(!solver.subsetWithSum(powers, 1LL << 40));
    cout << "All tests passed\n";
}
```

**Complexity:** O(2^(n/2) * n) time: building both lists is O(2^(n/2)), sorting one is O(2^(n/2) * n), and there are 2^(n/2) binary searches of O(n) steps each. O(2^(n/2)) space for the two lists.

**Edge cases:** target 0 (always true, by the empty subset); odd n (the halves differ by one item); negative values (nothing changes, because no step assumes positive numbers).

**Follow-up:** "Return the chosen items." With doubling, the index of a sum is its bitmask. Keep pairs `(sum, index)` in the right list before you sort it. When a match is found, read the bits of both indexes.

### P2. Count subsets with sum at most S (Classic, Medium)

**Problem:** You get at most 40 integers and a limit S, each between -10^12 and 10^12. Count the subsets whose sum is at most S. The empty subset counts.

**Example:** `nums = [4, 2, 5, 3]`, `S = 7` gives `9`: the empty subset, the 4 single items, and `{4,2}`, `{4,3}`, `{2,5}`, `{2,3}`.

**Pattern:** Meet in the middle

**How to recognize it:** "How many subsets" with n about 40. The answer itself can be near 10^12, so you cannot visit the subsets one at a time. You must count them in blocks.

**Brute force:** Sum every subset and compare it with S. O(2^n * n) time.

**Key idea:** For a fixed left sum `a`, the good partners are all `b <= S - a`. In a sorted right list they form a prefix (a block at the front), so you add its length at once. When `a` grows, that prefix can only shrink.

**Dry run:** on the example. `A` = sorted sums of `[4, 2]` = `[0, 2, 4, 6]`. `B` = sorted sums of `[5, 3]` = `[0, 3, 5, 8]`. `fit` is the number of values of `B` that still fit.

| a | b must be at most | Dropped from the end of B | fit | Total |
|---|---|---|---|---|
| 0 | 7 | 8 | 3 | 3 |
| 2 | 5 | nothing | 3 | 6 |
| 4 | 3 | 5 | 2 | 8 |
| 6 | 1 | 3 | 1 | 9 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solver {
public:
    // At most 40 numbers. Numbers and limit are between -10^12 and 10^12.
    long long countAtMost(const vector<long long>& nums, long long limit) {
        int n = nums.size();
        vector<long long> a = sortedSums(nums, 0, n / 2);
        vector<long long> b = sortedSums(nums, n / 2, n);
        long long count = 0;
        int fit = b.size();  // b[0 .. fit-1] are the partners that fit
        for (long long x : a) {
            // x only grows, so a partner that is too big now stays too big.
            while (fit > 0 && b[fit - 1] > limit - x) fit--;
            count += fit;
        }
        return count;
    }

private:
    vector<long long> sortedSums(const vector<long long>& nums, int from, int to) {
        vector<long long> sums = {0};
        for (int i = from; i < to; i++) {
            vector<long long> withItem = sums, merged;
            for (long long& s : withItem) s += nums[i];
            merge(sums.begin(), sums.end(), withItem.begin(), withItem.end(), back_inserter(merged));
            sums = merged;
        }
        return sums;
    }
};

int main() {
    Solver solver;
    assert(solver.countAtMost({4, 2, 5, 3}, 7) == 9);
    assert(solver.countAtMost({}, 0) == 1);
    assert(solver.countAtMost({}, -1) == 0);
    assert(solver.countAtMost({-5, 3}, -1) == 2);  // {-5} and {-5, 3}
    // Every subset of 40 zeros fits: 2^40, far beyond int.
    assert(solver.countAtMost(vector<long long>(40, 0), 0) == (1LL << 40));

    mt19937 rng(7);  // random test against the 2^n method
    for (int test = 0; test < 300; test++) {
        vector<long long> nums(rng() % 11);
        for (long long& x : nums) x = (long long)(rng() % 21) - 10;
        long long limit = (long long)(rng() % 41) - 20, expected = 0;
        for (int mask = 0; mask < (1 << nums.size()); mask++) {
            long long sum = 0;
            for (int i = 0; i < (int)nums.size(); i++)
                if (mask >> i & 1) sum += nums[i];
            if (sum <= limit) expected++;
        }
        assert(solver.countAtMost(nums, limit) == expected);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(2^(n/2)) time, because merging builds each sorted list in linear time in its size, and `fit` only moves down. O(2^(n/2)) space.

**Edge cases:** the answer needs `long long`; a negative limit with no negative items gives 0.

**Follow-up:** "Count sums in the range [L, R]." Return `countAtMost(R) - countAtMost(L - 1)`. "Find the k-th smallest subset sum." [Binary search on the answer](../04-sorting-searching/07-binary-search-on-answer.md): find the smallest S with `countAtMost(S) >= k`. Build the two lists once and reuse them.

### P3. Closest Subsequence Sum ([LeetCode 1755](https://leetcode.com/problems/closest-subsequence-sum/), Hard)

**Problem:** Given `nums` (1 to 40 integers, each between -10^7 and 10^7) and `goal` (between -10^9 and 10^9), choose any subsequence, possibly empty. (A subsequence is what remains after you delete some items, or none.) Return the smallest possible `abs(sum - goal)`.

**Example:** `nums = [7, -9, 15, -2]`, `goal = -5` gives `1`: the subsequence `[7, -9, -2]` has sum -4.

**Pattern:** Meet in the middle

**How to recognize it:** `n <= 40` is the loudest clue. "Subsequence sum" ignores order, so it is a subset sum. Sums range from -4 * 10^8 to 4 * 10^8, which is too wide for a quick DP table. "Closest" tells you to keep the half sums sorted.

**Brute force:** All 2^40 sums. Far too slow.

**Key idea:** Find the pair `a + b` closest to `goal` by walking two sorted lists from opposite ends.

**Dry run:** on the example. `A` = sorted sums of `[7, -9]` = `[-9, -2, 0, 7]`. `B` = sorted sums of `[15, -2]` = `[-2, 0, 13, 15]`.

| a | b | a + b | Distance to -5 | Best | Move |
|---|---|---|---|---|---|
| -9 | 15 | 6 | 11 | 11 | too big: next smaller b |
| -9 | 13 | 4 | 9 | 9 | too big: next smaller b |
| -9 | 0 | -9 | 4 | 4 | too small: next larger a |
| -2 | 0 | -2 | 3 | 3 | too big: next smaller b |
| -2 | -2 | -4 | 1 | 1 | too big: `B` is used up |

The answer is 1.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minAbsDifference(vector<int>& nums, int goal) {
        // int is enough: |sum| <= 4 * 10^8 and |goal| <= 10^9, so |sum - goal| <= 1.4 * 10^9.
        int n = nums.size();
        vector<int> a = sortedSums(nums, 0, n / 2);
        vector<int> b = sortedSums(nums, n / 2, n);
        int i = 0, j = (int)b.size() - 1, best = INT_MAX;
        while (i < (int)a.size() && j >= 0) {
            int sum = a[i] + b[j];
            best = min(best, abs(sum - goal));
            if (sum < goal) i++;       // a[i] cannot do better with a smaller b
            else if (sum > goal) j--;  // b[j] cannot do better with a larger a
            else break;                // distance 0
        }
        return best;
    }

private:
    vector<int> sortedSums(const vector<int>& nums, int from, int to) {
        vector<int> sums = {0};
        for (int i = from; i < to; i++) {
            vector<int> withItem = sums, merged;
            merged.reserve(2 * sums.size());
            for (int& s : withItem) s += nums[i];
            merge(sums.begin(), sums.end(), withItem.begin(), withItem.end(), back_inserter(merged));
            sums.swap(merged);  // no copy
        }
        return sums;
    }
};

int main() {
    Solution solution;
    vector<int> a = {7, -9, 15, -2};
    assert(solution.minAbsDifference(a, -5) == 1);
    vector<int> b = {5, -7, 3, 5};
    assert(solution.minAbsDifference(b, 6) == 0);   // take everything
    vector<int> c = {1, 2, 3};
    assert(solution.minAbsDifference(c, -7) == 7);  // the empty subsequence is best
    vector<int> d = {10};
    assert(solution.minAbsDifference(d, 6) == 4);   // one item: the left half is empty
    vector<int> e(40, 2);
    assert(solution.minAbsDifference(e, 41) == 1);  // only even sums exist
    vector<int> f(40, 10000000);
    assert(solution.minAbsDifference(f, -1000000000) == 1000000000);
    cout << "All tests passed\n";
}
```

**Complexity:** O(2^(n/2)) time: the merges are linear in the list sizes, and each step of the walk drops one value. O(2^(n/2)) space.

**Edge cases:** the empty subsequence is allowed, so the answer is never more than `abs(goal)`; n = 1; a goal far outside all sums.

**Follow-up:** "Can you solve it with `sort` and `lower_bound` instead of the walk?" Yes, in O(2^(n/2) * n) time. Sort `B`. For each `a`, check both the first `b >= goal - a` and the value just before it. The closest value can be on either side.

### P4. Partition Array Into Two Arrays to Minimize Sum Difference ([LeetCode 2035](https://leetcode.com/problems/partition-array-into-two-arrays-to-minimize-sum-difference/), Hard)

**Problem:** `nums` has `2n` integers (n from 1 to 15, each between -10^7 and 10^7). Split them into two arrays of exactly n items each. Return the smallest possible absolute difference of the two sums.

**Example:** `nums = [3, 9, 7, 3]` gives `2`: `[3, 9]` has sum 12 and `[7, 3]` has sum 10.

**Pattern:** Meet in the middle

**How to recognize it:** At most 30 items, each goes to one of two sides, and the values are large. The new rule is "exactly n items", so a half sum is not enough. You must also know **how many items** it used.

**Brute force:** Try every way to pick n of the 2n items: C(30, 15) = 155,117,520 choices, each needing up to 30 additions. (C(m, k) is the number of ways to pick k items out of m.)

**Key idea:** If the first array has sum `s`, the difference is `abs(total - 2 * s)`. Cut `nums` into the first n and the last n items. If the first array takes `k` items from the left, it takes `n - k` from the right. So group the half sums by their count, and join group `k` only with group `n - k`.

The groups are built like doubling. A new item `x` turns every sum in group `k - 1` into a sum in group `k`. Update `k` from high to low, so that `x` is used only once.

```text
left half [3, 9]
start    group0 = [0]
add 3    group0 = [0]   group1 = [3]
add 9    group0 = [0]   group1 = [3, 9]   group2 = [12]
```

**Dry run:** `total = 22`. The right half `[7, 3]` has groups `[0]`, `[3, 7]`, `[10]`. `diff` is `total - 2 * (a + b)`.

| k | a (from group k) | b (from group n - k) | diff | Best | Move |
|---|---|---|---|---|---|
| 0 | 0 | 10 | 2 | 2 | positive: next a, none left |
| 1 | 3 | 7 | 2 | 2 | positive: next a |
| 1 | 9 | 7 | -10 | 2 | negative: next smaller b |
| 1 | 9 | 3 | -2 | 2 | negative: b used up |
| 2 | 12 | 0 | -2 | 2 | negative: b used up |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minimumDifference(vector<int>& nums) {
        int n = nums.size() / 2;
        int total = accumulate(nums.begin(), nums.end(), 0);  // |total| <= 3 * 10^8, int is safe
        vector<vector<int>> left = sumsByCount(nums, 0, n);
        vector<vector<int>> right = sumsByCount(nums, n, 2 * n);
        int best = INT_MAX;
        for (int k = 0; k <= n; k++) {
            const vector<int>& a = left[k];
            const vector<int>& b = right[n - k];  // so that exactly n items are taken
            int i = 0, j = (int)b.size() - 1;
            while (i < (int)a.size() && j >= 0) {
                int diff = total - 2 * (a[i] + b[j]);  // other array minus this array
                best = min(best, abs(diff));
                if (diff > 0) i++;       // this array is too small
                else if (diff < 0) j--;  // this array is too big
                else return 0;
            }
        }
        return best;
    }

private:
    // group[k] = sorted sums of all ways to pick exactly k items from nums[from, to).
    vector<vector<int>> sumsByCount(const vector<int>& nums, int from, int to) {
        vector<vector<int>> group(to - from + 1);
        group[0] = {0};
        for (int i = from; i < to; i++)
            for (int k = i - from + 1; k >= 1; k--)  // downwards: nums[i] is used once
                for (int s : group[k - 1]) group[k].push_back(s + nums[i]);
        for (vector<int>& g : group) sort(g.begin(), g.end());
        return group;
    }
};

int main() {
    Solution solution;
    vector<int> a = {3, 9, 7, 3};
    assert(solution.minimumDifference(a) == 2);
    vector<int> b = {-36, 36};
    assert(solution.minimumDifference(b) == 72);  // n = 1: no choice
    vector<int> c = {2, -1, 0, 4, -2, -9};
    assert(solution.minimumDifference(c) == 0);   // {2, 4, -9} and {-1, 0, -2}
    vector<int> d = {1, 1, 1, 100};
    assert(solution.minimumDifference(d) == 99);  // 100 + 1 against 1 + 1
    vector<int> e(30, 10000000);
    e[0] = -10000000;
    // The side with the negative item sums to 13 * 10^7, the other to 15 * 10^7.
    assert(solution.minimumDifference(e) == 20000000);
    cout << "All tests passed\n";
}
```

**Complexity:** Each half has n items. Building the groups is O(2^n). Sorting them is O(2^n * n). The walks together are O(2^n). Total O(2^n * n) time and O(2^n) space. Here 2^15 = 32,768, so it is very fast.

**Edge cases:** negative numbers; n = 1; all values equal (answer 0).

**Follow-up:** "What if the two arrays may have any size?" Drop the groups. This is [LeetCode 1049](https://leetcode.com/problems/last-stone-weight-ii/) in another story. With small positive values, [knapsack DP](../09-dynamic-programming/04-zero-one-knapsack.md) is the better tool. With large values and about 40 items, use the walk from P3, and compare `2 * sum` with `total`.

### P5. Split Array With Same Average ([LeetCode 805](https://leetcode.com/problems/split-array-with-same-average/), Hard)

**Problem:** Given `nums` (1 to 30 integers, each from 0 to 10^4), can you split it into two **non-empty** arrays that have the same average?

**Example:** `nums = [2, 9, 3, 4, 7]` gives `true`: `[2, 9, 4]` and `[3, 7]` both have average 5.

**Pattern:** Meet in the middle

**How to recognize it:** n is at most 30, and each item goes to one of two arrays. The obstacle is that an average is not additive: you cannot add the averages of two halves. So first change the question into a sum question.

**Brute force:** Try all 2^30 (about 10^9) subsets and sum each one: O(2^n * n).

**Key idea:** Three steps.

1. **Equal averages means A has the average of the whole array.** Let the whole array have n items and sum `s`. Let A have k items and sum `t`, with `0 < k < n`. Then `t / k = (s - t) / (n - k)` is the same as `t * (n - k) = k * (s - t)`, which is the same as `t * n = k * s`, which is `t / k = s / n`. Every step works in both directions.
2. **Shift every item.** Let `v = x * n - s`. The sum of `v` over A is `t * n - k * s`. So A is valid exactly when its shifted values add to 0. Integers only, and the count k is gone.
3. **Ignore the last item.** All shifted values add to `s * n - n * s = 0`. So if A adds to 0, the other array does too, and one of the two does not contain the last item. Therefore search for a non-empty zero-sum subset of the first `n - 1` values. Such a subset can never be the whole array. In the other direction, any such subset is a valid A.

Now apply meet in the middle: a zero sum lies fully in the left half, fully in the right half, or it is `x + y = 0` with one part from each.

**Dry run:** on the example. `s = 25`, `n = 5`, so `v = [-15, 20, -10, -5, 10]`. Drop the last value. Left `[-15, 20]` has non-empty sums `{-15, 20, 5}`. No 0 among them.

| Right sum y | Is y = 0? | Is -y a left sum? |
|---|---|---|
| -10 | no | 10: no |
| -5 | no | 5: yes, return true |

The left sum 5 is `-15 + 20`, which comes from the original values 2 and 9. The right sum -5 comes from the value 4. So A is `[2, 9, 4]`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool splitArraySameAverage(vector<int>& nums) {
        int n = nums.size();
        int total = accumulate(nums.begin(), nums.end(), 0);
        vector<int> shifted;
        for (int x : nums) shifted.push_back(x * n - total);  // each is at most 3 * 10^5 in size
        shifted.pop_back();  // one of the two arrays never needs the last item
        int m = shifted.size();
        vector<int> left = nonEmptySums(shifted, 0, m / 2);
        vector<int> right = nonEmptySums(shifted, m / 2, m);
        unordered_set<int> seen(left.begin(), left.end());
        if (seen.count(0)) return true;
        for (int y : right)
            if (y == 0 || seen.count(-y)) return true;
        return false;
    }

private:
    vector<int> nonEmptySums(const vector<int>& values, int from, int to) {
        vector<int> sums = {0};
        for (int i = from; i < to; i++) {
            int size = sums.size();
            for (int k = 0; k < size; k++) sums.push_back(sums[k] + values[i]);
        }
        sums.erase(sums.begin());  // index 0 is the empty subset; other zeros stay
        return sums;
    }
};

bool check(vector<int> nums) {
    return Solution().splitArraySameAverage(nums);
}

int main() {
    assert(check({2, 9, 3, 4, 7}));
    assert(check({1, 2, 3, 4, 5, 6, 7, 8}));
    assert(!check({3, 1}));
    assert(!check({5}));           // two non-empty arrays need two items
    assert(check({0, 0}));
    assert(!check({1, 2, 4, 8}));  // 15 * k / 4 is never a whole number for k = 1, 2, 3
    vector<int> oneBig(30, 0);
    oneBig[0] = 1;                 // only the whole array has average 1/30
    assert(!check(oneBig));
    assert(check(vector<int>(30, 10000)));

    mt19937 rng(11);  // random test: t * n == k * s for some proper non-empty subset
    for (int test = 0; test < 500; test++) {
        int n = 1 + rng() % 9;
        vector<int> nums(n);
        for (int& x : nums) x = rng() % 12;
        int s = accumulate(nums.begin(), nums.end(), 0);
        bool expected = false;
        for (int mask = 1; mask < (1 << n) - 1; mask++) {
            int t = 0, k = 0;
            for (int i = 0; i < n; i++)
                if (mask >> i & 1) t += nums[i], k++;
            if (t * n == k * s) expected = true;
        }
        assert(check(nums) == expected);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** Each half has at most 15 items. O(2^(n/2)) time on average, because each right sum does one hash lookup. O(2^(n/2)) space. Sorting plus binary search gives O(2^(n/2) * n) with no "on average".

**Edge cases:** one item; a zero-sum "subset" that is the whole array (step 3 removes it); the empty subset (removed by `nonEmptySums`).

**Follow-up:** "Is there a DP?" Yes, because here the values are small. A must have size k and sum `k * s / n`, which must be a whole number. A subset-sum DP over (count, sum) finds it. If no k from 1 to n - 1 makes `k * s` divisible by n, you can return false at once.

## Common pitfalls

1. **Trying all pairs.** `for a in A, for b in B` is 2^(n/2) * 2^(n/2) = 2^n again. The join must use a hash lookup, a binary search or two pointers.
2. **Overflow.** With large values, the sums need `long long`. A count of subsets can reach 2^40, so it needs `long long` too.
3. **Wrong split for odd n.** The halves are `[0, n/2)` and `[n/2, n)`. Using `n/2` items twice silently drops the last item.
4. **Checking only one neighbor.** For "closest", `lower_bound` gives the first `b >= need`. The best may be the value before it. Check both, and never read `*it` when `it == end()`.
5. **Losing track of the empty subset.** Both lists contain 0. If the problem needs a non-empty choice, remove only the pair "empty + empty". Do not delete other subsets whose sum happens to be 0.
6. **Forgetting the size rule.** In P4, joining any left sum with any right sum gives arrays of unequal length. Group by count first.
7. **Allowing the whole array.** In P5, all shifted values add to 0, so a plain "is there a non-empty zero sum" always says true.
8. **Slow list building.** Summing every bitmask from scratch is O(2^m * m). Doubling is O(2^m) and is shorter to write.

## Practice list

- [ ] [Sum of All Subset XOR Totals](https://leetcode.com/problems/sum-of-all-subset-xor-totals/) (LeetCode 1863, Easy): warm up by listing all subset values with doubling.
- [ ] [4Sum II](https://leetcode.com/problems/4sum-ii/) (LeetCode 454, Medium): pair sums of two arrays in a map, then look up the negations.
- [ ] [Open the Lock](https://leetcode.com/problems/open-the-lock/) (LeetCode 752, Medium): search from the start and from the target, always growing the smaller side.
- [ ] [Closest Dessert Cost](https://leetcode.com/problems/closest-dessert-cost/) (LeetCode 1774, Medium): each topping is used 0, 1 or 2 times; split the toppings and binary search for the closest cost.
- [ ] [Partition Equal Subset Sum](https://leetcode.com/problems/partition-equal-subset-sum/) (LeetCode 416, Medium): decide from the limits why DP wins here and meet in the middle does not.
- [ ] [Last Stone Weight II](https://leetcode.com/problems/last-stone-weight-ii/) (LeetCode 1049, Medium): P4 without the size rule.
- [ ] [Word Ladder](https://leetcode.com/problems/word-ladder/) (LeetCode 127, Hard): bidirectional BFS over words.
- [ ] [Tallest Billboard](https://leetcode.com/problems/tallest-billboard/) (LeetCode 956, Hard): three choices per rod; for each half keep the best height for every difference.

## Interview questions

<details>
<summary><strong>Q1. Why does splitting in two help so much? You still have 2^n combinations.</strong></summary>

I build only the two half lists, about 2 * 2^(n/2) values. I never look at the pairs one by one. For each value on one side, sorting or hashing finds the partner I need directly. For n = 40 that is about two million values instead of a trillion subsets.

</details>

<details>
<summary><strong>Q2. When would you choose knapsack DP instead?</strong></summary>

DP costs about n times the sum range, so it wins when the values are small, even if n is large. Meet in the middle costs about 2^(n/2), so it does not care how big the values are, but n must stay near 40. I read both limits before I choose.

</details>

<details>
<summary><strong>Q3. Why can the two-pointer walk never skip the best pair?</strong></summary>

If the sum is below the goal, the current left value is already paired with the largest right value still alive. None of its other partners gives a bigger sum, so none of them is closer to the goal. So I can drop it. The case above the goal is the mirror image.

</details>

<details>
<summary><strong>Q4. How would you return the actual subset, not only its sum?</strong></summary>

I store each half sum together with the bitmask that produced it. After sorting the pairs by sum, the winning pair gives two masks, and their 1 bits are the chosen items. This costs extra memory but does not change the time bound.

</details>

<details>
<summary><strong>Q5. Memory is the problem. Can you do better than storing 2^(n/2) sums?</strong></summary>

Yes, the Schroeppel-Shamir method splits the items into four quarters. It uses heaps to produce the left half sums in increasing order and the right half sums in decreasing order, without storing them all. Time stays close to 2^(n/2), and memory drops to about 2^(n/4). I would mention it and code the two-half version unless asked.

</details>
