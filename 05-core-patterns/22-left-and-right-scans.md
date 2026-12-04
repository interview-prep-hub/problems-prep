# Left and Right Scans

> **Level:** Intermediate · **Priority:** T1 · **Time:** 180 min · **Read first:** [Arrays from zero](../02-arrays-strings-hashing/01-arrays-from-zero.md), [Prefix sums](06-prefix-sums.md) · **Next:** [Interactive problems](23-interactive-problems.md)

Many questions about one position need to know something about everything before it and everything after it. This chapter teaches you to collect those facts with one pass from each end and join them, which often turns O(n^2) or O(n^3) into O(n).

## Quick revision

- **Core move:** compute something from the left, compute something from the right, and combine the two at each position.
- A **prefix** is the first part of an array. A **suffix** is the last part.
- `prefixMax[i]` is the largest of `nums[0..i]`. `suffixMax[i]` is the largest of `nums[i..n-1]`.
- Arrays of size n + 1 avoid index errors. `left[g]` covers `nums[0..g-1]` and `right[g]` covers `nums[g..n-1]`.
- To leave out index `i`, combine `left[i]` with `right[i + 1]`.
- The starting value must never win: `INT_MIN` for max, `INT_MAX` for min, 0 for sum and count, 1 for product.
- **Best partner on the left:** one variable is enough. Use it first, then add the current element to it.
- **Fix the middle** for `i < j < k`. If `i` and `k` each depend only on `j`, pick the best `i` and the best `k` separately.
- **Counting triples:** for each middle, multiply (valid choices on the left) by (valid choices on the right), then add up. Use `long long`.
- **Cut point:** try every place to split the array. The left part grows by one item while the right part shrinks by one.
- **Sum of the k smallest (or largest) on a side:** keep those k values in a heap while the side grows.
- **Nearest marker:** remember the last one seen, once in each direction.
- A sum can be undone by subtraction. A maximum cannot, so "max of everything after `i`" needs its own pass.
- **Save memory:** store one side in an array and carry the other side in a variable.
- It fails when a rule links a left item **directly** to a right item, or when the array changes between questions.

## How to recognize it

Ask these four questions. If all four answers are yes, use left and right scans.

1. Can you look at the problem **one split point at a time**: an index `i`, a middle element `j`, or a cut between two parts?
2. Does each side need only a **summary** that is cheap to update when one element joins: max, min, sum, product, count, last position, or the sum of its k smallest values?
3. Once the split point is fixed, are the two sides **independent**? That means no rule connects a left element directly to a right element.
4. Does the array **stay the same** while you answer?

Some problems need only one side, such as "the best earlier value". Then one pass with one variable is enough.

| Words in the problem | What they tell you |
|---|---|
| "except self", "all other elements", "without division" | Product (or other summary) of the left, joined with that of the right |
| "greater than everything before it and smaller than everything after it" | Prefix max and suffix min |
| "three indices `i < j < k`", with rules that compare `i` and `k` only to `j` | Fix the middle |
| "maximize something for `i` plus something for `j`, with `i < j`" | Keep the best left value in one variable |
| "buy before you sell", "largest later minus earlier" | Running minimum: the smallest value seen so far |
| "split the array into two parts", "choose an index to cut at" | Score both parts for every cut |
| "remove n elements", then compare the sum of the first n remaining values with the sum of the next n | Try every cut, with one heap for each side |
| "distance to the closest ...", "nearest ... on either side" | Remember the last position seen in each direction |
| "pushed from both sides", "spreads one step each second" | Two scans, then compare the two distances |
| "each item must beat its neighbours" on both sides | One pass for each side, then take the larger requirement |
| "two (or three) non-overlapping subarrays" (a subarray is a part with no gaps) | Best on each side of a boundary |
| "remove exactly one element" | Join the part before it with the part after it |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "next greater" or "previous smaller" element | [Monotonic stack](12-monotonic-stack.md) | You need the **nearest** item that passes a test, not the largest of a whole side. |
| The partner must be within distance d, such as `j - i <= d` | [Monotonic queue](13-monotonic-queue.md) | Old values must leave the summary, and a single running max cannot forget. |
| "the largest left value that is still **below** `nums[j]`" | [Ordered set patterns](19-ordered-set-patterns.md) | The limit changes with `j`, so one running extreme is not enough. |
| A rule between `i` and `k` too, such as `nums[i] < nums[k] < nums[j]` | [Monotonic stack](12-monotonic-stack.md) (it solves 132 Pattern) | The two sides are not independent. |
| "how many earlier elements are smaller" | [Fenwick tree](../12-advanced-data-structures/03-fenwick-tree.md) | The answer depends on all earlier values, not on one summary. |
| Sum of many ranges `[l, r]` | [Prefix sums](06-prefix-sums.md) | A sum can be subtracted, so one prefix array answers any range. |
| Max or min of many ranges `[l, r]` | [Sparse table](../12-advanced-data-structures/04-sparse-table-and-rmq.md) | A range in the middle is neither a prefix nor a suffix. |
| Updates mixed with questions | [Segment tree](../12-advanced-data-structures/01-segment-tree.md) | One update can change many entries of your arrays. |
| Best contiguous subarray by sum | [Kadane's algorithm](08-kadane-and-subarray-dp.md) | It is a left scan with its own rule: extend or restart. |
| "increasing subsequence of the greatest length" | [Longest increasing subsequence](../09-dynamic-programming/06-longest-increasing-subsequence.md) | The chain can have any number of items, and each step depends on the value chosen before it. One running summary cannot hold that. |

## 1. The idea in plain English

Think of a street with houses of different heights. One surveyor walks from the west end. At each house she writes down the tallest house she has passed. A second surveyor does the same from the east end. Now stand at any house. You read two numbers and you know about the whole street, without walking it again.

Here is a tiny problem: **find the positions where every value before is smaller and every value after is larger.**

```text
nums = [3, 1, 2, 5, 7, 6]
```

The slow way takes each position and compares it with all the others. That is O(n^2).

The fast way notices two things:

- "Every value before is smaller" means: the **largest** value before is smaller.
- "Every value after is larger" means: the **smallest** value after is larger.

So each position needs only two numbers. One walk from the left gives the first number. One walk from the right gives the second.

| i | `nums[i]` | Largest before | Smallest after | before < `nums[i]` < after? |
|---|---|---|---|---|
| 0 | 3 | none | 1 | no, 3 is not below 1 |
| 1 | 1 | 3 | 2 | no, 3 is not below 1 |
| 2 | 2 | 3 | 5 | no, 3 is not below 2 |
| 3 | 5 | 3 | 6 | **yes** |
| 4 | 7 | 5 | 6 | no, 7 is not below 6 |
| 5 | 6 | 7 | none | no, 7 is not below 6 |

The answer is index 3. The work is three passes of length n: one from the left, one from the right and one to check.

## 2. Prefix and suffix arrays

A **prefix** of an array is its first few elements. A **suffix** is its last few elements. A **prefix max** array stores the largest value of each prefix. A **suffix max** array stores the largest value of each suffix.

```text
nums        3  1  4  1  5  2
prefixMax   3  3  4  4  5  5     largest of nums[0..i]
suffixMax   5  5  5  5  5  2     largest of nums[i..n-1]
```

Each entry comes from its neighbour in O(1):

```text
prefixMax[i] = max(prefixMax[i - 1], nums[i])     fill from left to right
suffixMax[i] = max(suffixMax[i + 1], nums[i])     fill from right to left
```

### Include index i, or not?

Mixing the two up is a common bug. The arrays above **include** `nums[i]`. Many problems need "strictly before `i`" and "strictly after `i`".

The clean way is to think about the **gaps** between elements. An array of n elements has n + 1 gaps, counting both ends. `leftMax[g]` describes everything left of gap `g`. `rightMin[g]` describes everything right of it.

```text
nums            3     1     2     5     7     6
gap          0     1     2     3     4     5     6
leftMax      -     3     3     3     5     7     7      largest of nums[0..g-1]
rightMin     1     1     2     5     6     6     -      smallest of nums[g..n-1]
```

Element `i` sits between gap `i` and gap `i + 1`. So "before `i`" is `leftMax[i]` and "after `i`" is `rightMin[i + 1]`.

A `-` means the part is empty. Store a **sentinel** there, which is a special starting value that can never change a real result:

| Summary | Sentinel for an empty part |
|---|---|
| max | `INT_MIN` (or -1 when all values are positive) |
| min | `INT_MAX` |
| sum, count, gcd, bitwise OR | 0 |
| product | 1 |

Here is the tiny problem from section 1 in code.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Values must lie strictly between INT_MIN and INT_MAX, because both are sentinels.
vector<int> separators(const vector<int>& nums) {
    int n = nums.size();
    vector<int> leftMax(n + 1, INT_MIN), rightMin(n + 1, INT_MAX);
    for (int g = 1; g <= n; g++) leftMax[g] = max(leftMax[g - 1], nums[g - 1]);
    for (int g = n - 1; g >= 0; g--) rightMin[g] = min(rightMin[g + 1], nums[g]);

    vector<int> result;
    for (int i = 0; i < n; i++)
        if (leftMax[i] < nums[i] && nums[i] < rightMin[i + 1])  // both sides leave out i
            result.push_back(i);
    return result;
}

int main() {
    assert(separators({3, 1, 2, 5, 7, 6}) == vector<int>({3}));
    assert(separators({1, 2, 3}) == vector<int>({0, 1, 2}));  // sorted: every position works
    assert(separators({2, 2}).empty());                       // equal is not smaller
    assert(separators({9}) == vector<int>({0}));              // both sides are empty
    assert(separators({}).empty());
    cout << "All tests passed\n";
}
```

### Why not compute one side from the total?

For sums you can. The sum after `i` is `total - (sum before i) - nums[i]`. Subtraction **undoes** an addition.

A maximum cannot be undone. Say the maximum of the whole array is 9, and you remove the 9. The single number 9 does not tell you what the next largest value is. So you need a separate pass from the right. The same is true for min, gcd and bitwise OR. Division can undo a product, but not when the array contains a zero, because the total product is then 0. Some problems also forbid division.

## 3. Five shapes of the pattern

Most problems in this family have one of these shapes. Learn to name the shape first. The code then follows from it.

### 3.1 Best partner on the left

**Find the largest `nums[j] - nums[i]` with `i < j`** in `[4, 2, 7, 1, 5]`.

Stand at `j`. The best partner on the left is the **smallest** earlier value. One variable holds it.

| j | `nums[j]` | Smallest before | Difference | Best | Smallest after adding `nums[j]` |
|---|---|---|---|---|---|
| 0 | 4 | none | none | none | 4 |
| 1 | 2 | 4 | -2 | -2 | 2 |
| 2 | 7 | 2 | 5 | 5 | 2 |
| 3 | 1 | 2 | -1 | 5 | 1 |
| 4 | 5 | 1 | 4 | 5 | 1 |

The answer is 5. The order inside one step matters:

- **Use, then add** when `i < j` is required. The variable holds only earlier items.
- **Add, then use** when `i = j` is allowed.

### 3.2 Fix the middle

For three indexes `i < j < k`, trying all triples is O(n^3). Instead, let each `j` take a turn as the middle.

```text
   choose i in here                      choose k in here
 [ nums[0] ... nums[j-1] ]   nums[j]   [ nums[j+1] ... nums[n-1] ]
```

This works when `i` has to agree only with `j`, and `k` has to agree only with `j`. Then every allowed `i` can be paired with every allowed `k`. So:

- For a **best sum**, add the best allowed `i`, `nums[j]` and the best allowed `k`.
- For a **count**, multiply the number of allowed `i` by the number of allowed `k`.

A rule that links `i` and `k` breaks this. Take `[4, 9, 2, 5]` with the rule `nums[i] < nums[k] < nums[j]`, and ask for the smallest sum. With 9 in the middle, the smallest left value is 4 and the smallest right value is 2. But 4 is not below 2, so you cannot use both. The real answer uses 4, 9 and 5.

### 3.3 The cut point

Here you split the array into a left part and a right part, and you want the best split. Take `[2, 7, 3, 5]`: **how far apart can the largest values of the two parts be?** Both parts must be non-empty.

| Cut after | Left part | Right part | Left max | Right max | Distance |
|---|---|---|---|---|---|
| 1 item | `2` | `7 3 5` | 2 | 7 | 5 |
| 2 items | `2 7` | `3 5` | 7 | 5 | 2 |
| 3 items | `2 7 3` | `5` | 7 | 5 | 2 |

The answer is 5. Count the cuts with care. There are n - 1 cuts when both parts need an item, and n + 1 when a part may be empty.

### 3.4 Nearest marker on each side

A row of seats is `x..x.`, where `x` is a taken seat. **How far is each seat from the nearest taken seat?** Walk right and remember the last `x` you saw. Then walk left and do the same.

```text
seats             x  .  .  x  .
distance left     0  1  2  0  1      to the last x at or before this seat
distance right    0  2  1  0  -      to the next x at or after this seat
nearest           0  1  1  0  1
```

### 3.5 A best that loses value with distance

**For each `j`, find the largest `a[k] - |j - k|` over all `k`.** Here `a = [1, 5, 2]`.

When you move one step, every earlier candidate loses exactly 1. So the best of them is still the best. Carry one number, subtract 1 from it, and compare it with the new value.

```text
a                        1  5  2
after the left pass      1  5  4      4 is the 5, one step away
after the right pass     4  5  4      the first 4 is the 5, one step away
```

### The templates in code

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Shape 3.1: largest a[j] - a[i] with i < j. Needs at least two values.
long long bestRise(const vector<int>& a) {
    long long lowest = a[0], best = LLONG_MIN;
    for (int j = 1; j < (int)a.size(); j++) {
        best = max(best, a[j] - lowest);        // use the left side first
        lowest = min(lowest, (long long)a[j]);  // then add a[j] to it
    }
    return best;
}

// Shape 3.3: largest |max(left part) - max(right part)|. Needs at least two values.
long long widestCut(const vector<int>& a) {
    int n = a.size();
    vector<int> rightMax(n + 1, INT_MIN);
    for (int g = n - 1; g >= 0; g--) rightMax[g] = max(rightMax[g + 1], a[g]);
    long long best = 0;
    int leftMax = INT_MIN;
    for (int cut = 1; cut < n; cut++) {  // the left part is a[0..cut-1]
        leftMax = max(leftMax, a[cut - 1]);
        best = max(best, llabs((long long)leftMax - rightMax[cut]));
    }
    return best;
}

// Shape 3.4: distance from each seat to the nearest 'x', or -1 if there is no 'x'.
vector<int> nearestMark(const string& seats) {
    int n = seats.size();
    vector<int> nearest(n, -1);
    int last = -1;
    for (int i = 0; i < n; i++) {
        if (seats[i] == 'x') last = i;
        if (last != -1) nearest[i] = i - last;
    }
    last = -1;
    for (int i = n - 1; i >= 0; i--) {
        if (seats[i] == 'x') last = i;
        if (last != -1 && (nearest[i] == -1 || last - i < nearest[i])) nearest[i] = last - i;
    }
    return nearest;
}

// Shape 3.5: for each j, the largest a[k] - |j - k| over all k.
vector<long long> bestWithDistance(const vector<int>& a) {
    int n = a.size();
    vector<long long> best(a.begin(), a.end());
    for (int j = 1; j < n; j++) best[j] = max(best[j], best[j - 1] - 1);
    for (int j = n - 2; j >= 0; j--) best[j] = max(best[j], best[j + 1] - 1);
    return best;
}

int main() {
    assert(bestRise({4, 2, 7, 1, 5}) == 5);
    assert(bestRise({9, 5}) == -4);  // every rise can be negative
    assert(widestCut({2, 7, 3, 5}) == 5);
    assert(widestCut({3, 3}) == 0);
    assert(widestCut({-5, 10}) == 15);
    assert(nearestMark("x..x.") == vector<int>({0, 1, 1, 0, 1}));
    assert(nearestMark("..x") == vector<int>({2, 1, 0}));
    assert(nearestMark("..") == vector<int>({-1, -1}));
    assert(bestWithDistance({1, 5, 2}) == vector<long long>({4, 5, 4}));
    assert(bestWithDistance({9, 0, 0}) == vector<long long>({9, 8, 7}));
    assert(bestWithDistance({}).empty());
    cout << "All tests passed\n";
}
```

## 4. How to save memory

Write the two-array solution first, because it is the easiest to get right. Then see which arrays you can remove.

| Level | Extra memory | When it works |
|---|---|---|
| Two arrays | O(n) | Always |
| One array and one variable | O(n), or O(1) when the array is the output | Store one side. Carry the other while you walk back. |
| A total and one running value | O(1) | The right side is "total minus left", as with sums and counts. See [P3](#p3-number-of-ways-to-select-buildings-leetcode-2222-medium). |
| Two pointers from both ends | O(1) | Comparing the two ends tells you which position can be finished now. |

The last level needs its own proof. [Trapping Rain Water](01-two-pointers-opposite-ends.md) is the standard example.

## 5. Famous members of this family

These problems are solved in full in other chapters. The table shows the left and right view of each, with its own way to join the two sides. Two of them are solved there with another method: Trapping Rain Water with two pointers, and the cards problem with a sliding window over the cards you leave behind.

| Problem | From the left | From the right | Join at each position | Solved in |
|---|---|---|---|---|
| [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/) (LeetCode 238) | product before `i` | product after `i` | multiply | [Arrays from zero](../02-arrays-strings-hashing/01-arrays-from-zero.md) |
| [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/) (LeetCode 42) | tallest bar in `0..i` | tallest bar in `i..n-1` | smaller of the two, minus `height[i]` | [Two pointers: opposite ends](01-two-pointers-opposite-ends.md) |
| [Candy](https://leetcode.com/problems/candy/) (LeetCode 135) | candies needed because of the left neighbours | candies needed because of the right neighbours | larger of the two | [Greedy foundations](../06-recursion-backtracking-greedy/06-greedy-foundations.md) |
| [Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) (LeetCode 121) | lowest earlier price | nothing | today's price minus the lowest | [Arrays from zero](../02-arrays-strings-hashing/01-arrays-from-zero.md) |
| [Find Pivot Index](https://leetcode.com/problems/find-pivot-index/) (LeetCode 724) | sum before `i` | total minus left minus `nums[i]` | are they equal? | [Prefix sums](06-prefix-sums.md) |
| [Maximum Points You Can Obtain from Cards](https://leetcode.com/problems/maximum-points-you-can-obtain-from-cards/) (LeetCode 1423) | sum of the first `t` cards | sum of the last `k - t` cards | add, then try every `t` | [Fixed sliding window](04-sliding-window-fixed.md) |

## 6. Solved problems

### P1. Minimum Sum of Mountain Triplets II ([LeetCode 2909](https://leetcode.com/problems/minimum-sum-of-mountain-triplets-ii/), Medium)

**Problem:** A mountain is a triple `i < j < k` with `nums[i] < nums[j]` and `nums[k] < nums[j]`. Return the smallest sum of a mountain, or -1 if there is none. There are 3 to 100,000 values, each from 1 to 10^8.

**Example:** `[8, 6, 1, 5, 3]` gives `9`, from the values 1, 5 and 3.

**Pattern:** Prefix and suffix scan

**How to recognize it:** Three indexes in order. Both outer values are compared with the middle one, and never with each other. So you can fix the middle and choose each side alone.

**Brute force:** Try all triples. O(n^3) time.

**Key idea:** For a middle `j`, the best `i` is the smallest value on its left. It gives the smallest sum, and it is also the value most likely to be below `nums[j]`. If even the smallest is not below `nums[j]`, no left value is. The right side works the same way.

**Dry run:** on `[8, 6, 1, 5, 3]`.

| j | `nums[j]` | Smallest before | Smallest after | Mountain? | Sum | Best |
|---|---|---|---|---|---|---|
| 0 | 8 | none | 1 | no, nothing before | | none |
| 1 | 6 | 8 | 1 | no, 8 is not below 6 | | none |
| 2 | 1 | 6 | 3 | no, 6 is not below 1 | | none |
| 3 | 5 | 1 | 3 | yes | 1 + 5 + 3 = 9 | 9 |
| 4 | 3 | 1 | none | no, nothing after | | 9 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minimumSum(vector<int>& nums) {
        int n = nums.size();
        vector<int> rightMin(n + 1, INT_MAX);  // rightMin[g] = smallest of nums[g..n-1]
        for (int g = n - 1; g >= 0; g--) rightMin[g] = min(rightMin[g + 1], nums[g]);

        int leftMin = INT_MAX, best = INT_MAX;
        for (int j = 0; j < n; j++) {
            // An empty side is INT_MAX, so it fails the test and is never added.
            if (leftMin < nums[j] && rightMin[j + 1] < nums[j])
                best = min(best, leftMin + nums[j] + rightMin[j + 1]);  // at most 3 * 10^8
            leftMin = min(leftMin, nums[j]);  // after the test, because i must be before j
        }
        return best == INT_MAX ? -1 : best;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> nums) { return solution.minimumSum(nums); };
    assert(run({8, 6, 1, 5, 3}) == 9);
    assert(run({5, 4, 8, 7, 10, 2}) == 13);   // 4 + 7 + 2
    assert(run({6, 5, 4, 3, 4, 5}) == -1);    // a valley has no mountain
    assert(run({1, 2, 1}) == 4);              // shortest input
    assert(run({2, 2, 2}) == -1);             // equal values do not count
    assert(run({1, 100, 1, 5, 3}) == 9);      // the first mountain found is not the best
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one pass from each side. O(n) space for `rightMin`.

**Edge cases:** no mountain at all; equal values; the first and last index can never be the middle.

**Follow-up:** "Find the **largest** sum of a mountain." Now you need, on each side, the largest value that is still **below** `nums[j]`. The running maximum may be too big to use. Keep the left values in a `set` and the right values in a `multiset`. At each `j`, first remove one copy of `nums[j]` from the right side. In each set, `lower_bound(nums[j])` finds the first value that is not below `nums[j]`, so the value just before that position is the one you want. If that position is the first one, there is no such value. Then add `nums[j]` to the left side. That is O(n log n). See [Ordered set patterns](19-ordered-set-patterns.md).

### P2. Best Sightseeing Pair ([LeetCode 1014](https://leetcode.com/problems/best-sightseeing-pair/), Medium)

**Problem:** The score of two spots `i < j` is `values[i] + values[j] - (j - i)`. Return the largest score. There are at least two spots, and every value is from 1 to 1000.

**Example:** `[8, 1, 5, 2, 6]` gives `11`, from `i = 0` and `j = 2`: 8 + 5 - 2.

**Pattern:** Prefix and suffix scan

**How to recognize it:** "Maximize over pairs `i < j`", and the formula can be cut into a part that uses only `i` and a part that uses only `j`.

**Brute force:** Try all pairs. O(n^2) time.

**Key idea:** Rewrite the score as `(values[i] + i) + (values[j] - j)`. At each `j`, the second part is fixed. You want the largest `values[i] + i` among earlier spots. That is one variable, `bestLeft`.

**Dry run:** on `[8, 1, 5, 2, 6]`.

| j | `values[j]` | `bestLeft` before | `values[j] - j` | Score | Best | `bestLeft` after |
|---|---|---|---|---|---|---|
| 0 | 8 | none | | | none | 8 |
| 1 | 1 | 8 | 0 | 8 | 8 | 8 |
| 2 | 5 | 8 | 3 | 11 | 11 | 8 |
| 3 | 2 | 8 | -1 | 7 | 11 | 8 |
| 4 | 6 | 8 | 2 | 10 | 11 | 10 |

Look at the last row. If you updated `bestLeft` first, it would be 10, and the score would be 10 + 2 = 12. That pairs spot 4 with itself.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxScoreSightseeingPair(vector<int>& values) {
        int bestLeft = values[0];  // largest values[i] + i seen so far
        int best = INT_MIN;
        for (int j = 1; j < (int)values.size(); j++) {
            best = max(best, bestLeft + values[j] - j);
            bestLeft = max(bestLeft, values[j] + j);  // only now may j be a left spot
        }
        return best;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> values) { return solution.maxScoreSightseeingPair(values); };
    assert(run({8, 1, 5, 2, 6}) == 11);
    assert(run({1, 2}) == 2);             // only one pair
    assert(run({10, 1, 1, 1, 1}) == 10);  // 10 may not be used twice
    assert(run({1, 1, 10, 10}) == 19);    // two close large values
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one pass. O(1) space.

**Follow-up:** "The pair must also satisfy `j - i <= d`." Old spots must now leave the summary, so one variable is not enough. Keep the candidates in a [monotonic queue](13-monotonic-queue.md). Time stays O(n).

### P3. Number of Ways to Select Buildings ([LeetCode 2222](https://leetcode.com/problems/number-of-ways-to-select-buildings/), Medium)

**Problem:** `s` is a string of `'0'` and `'1'` with length 3 to 100,000. Count the ways to choose three positions, in order, whose characters alternate: `010` or `101`.

**Example:** `"001101"` gives `6`.

**Pattern:** Prefix and suffix scan

**How to recognize it:** You **count** triples in order. Both ends must differ from the middle, and that is the only rule. (Two ends that both differ from the middle are automatically equal.)

**Brute force:** Try all triples. O(n^3) time.

**Key idea:** Let each position be the middle. It needs the other character on both sides. The number of ways is (other characters before) times (other characters after). Count the total of each character first. Then "after" is the total minus "before".

**Dry run:** on `"001101"`, which has three of each character.

| j | `s[j]` | Other character before | Other character after | Ways here | Total |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 3 - 0 = 3 | 0 | 0 |
| 1 | 0 | 0 | 3 - 0 = 3 | 0 | 0 |
| 2 | 1 | 2 | 3 - 2 = 1 | 2 | 2 |
| 3 | 1 | 2 | 3 - 2 = 1 | 2 | 4 |
| 4 | 0 | 2 | 3 - 2 = 1 | 2 | 6 |
| 5 | 1 | 3 | 3 - 3 = 0 | 0 | 6 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    long long numberOfWays(string s) {
        int totalZeros = count(s.begin(), s.end(), '0');
        int totalOnes = (int)s.size() - totalZeros;
        int zeros = 0, ones = 0;  // counts before the current position
        long long ways = 0;
        for (char c : s) {
            if (c == '0') {
                ways += (long long)ones * (totalOnes - ones);  // 1 0 1
                zeros++;
            } else {
                ways += (long long)zeros * (totalZeros - zeros);  // 0 1 0
                ones++;
            }
        }
        return ways;
    }
};

int main() {
    Solution solution;
    assert(solution.numberOfWays("001101") == 6);
    assert(solution.numberOfWays("11100") == 0);  // the types change only once
    assert(solution.numberOfWays("010") == 1);
    assert(solution.numberOfWays("000") == 0);    // one type only
    // 3000 zeros, 3000 ones, 3000 zeros: 3000^3 ways, too big for int.
    string big = string(3000, '0') + string(3000, '1') + string(3000, '0');
    assert(solution.numberOfWays(big) == 27000000000LL);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, two passes. O(1) space.

**Follow-up:** "The string arrives one character at a time, so you do not know the totals." Count shorter patterns instead. Keep how many ways you can form `0`, `1`, `01` and `10` from the characters so far, in order but not necessarily side by side. Use `long long`. When a `0` arrives, add the count of `01` to the answer (it completes `010`), add the count of `1` to `10`, and then count the `0`. A `1` is handled the same way with the roles swapped.

### P4. Push Dominoes ([LeetCode 838](https://leetcode.com/problems/push-dominoes/), Medium)

**Problem:** A row of dominoes is a string: `R` is pushed right, `L` is pushed left, `.` is standing. Each second, a falling domino knocks over the standing neighbour on its side. A domino hit from both sides at the same moment stays standing. A fallen or falling domino is not affected again. Return the final row.

**Example:** `".R...L.."` gives `".RR.LL.."`. The two waves meet at index 3, which stays standing.

**Pattern:** Prefix and suffix scan

**How to recognize it:** Each position is affected by something coming from the **left** and something coming from the **right**. Both move one step per second, so arrival time equals distance.

**Brute force:** Simulate second by second, and check the whole row in each second. One push can need about n seconds to cross the row, so this is O(n^2) time.

**Key idea:** A standing domino cares only about the nearest pushed domino on each side. A force from the left exists only if the nearest one on the left is `R`. If it is `L`, no force comes from the left. A push from an `R` further left would have to travel through that `L` domino, and a domino that is already falling takes no new push and passes none on. The right side mirrors this. The shorter distance wins. Equal distances, or no force at all, change nothing.

**Dry run:** on `".R...L.."`. A `-` means no force from that side.

| i | Start | Distance of `R` from the left | Distance of `L` from the right | Result |
|---|---|---|---|---|
| 0 | `.` | - | - | `.` |
| 1 | `R` | 0 | - | `R` |
| 2 | `.` | 1 | 3 | `R` |
| 3 | `.` | 2 | 2 | `.` |
| 4 | `.` | 3 | 1 | `L` |
| 5 | `L` | - | 0 | `L` |
| 6 | `.` | - | - | `.` |
| 7 | `.` | - | - | `.` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    string pushDominoes(string dominoes) {
        const int NONE = INT_MAX;  // no force from this side, so it never wins
        int n = dominoes.size();
        vector<int> fromLeft(n, NONE);
        int distance = NONE;
        for (int i = 0; i < n; i++) {
            if (dominoes[i] == 'R') distance = 0;
            else if (dominoes[i] == 'L') distance = NONE;  // blocks every R further left
            else if (distance != NONE) distance++;
            fromLeft[i] = distance;
        }

        string result = dominoes;
        distance = NONE;  // now the distance to an L on the right
        for (int i = n - 1; i >= 0; i--) {
            if (dominoes[i] == 'L') distance = 0;
            else if (dominoes[i] == 'R') distance = NONE;
            else if (distance != NONE) distance++;
            if (fromLeft[i] < distance) result[i] = 'R';
            else if (distance < fromLeft[i]) result[i] = 'L';
        }
        return result;
    }
};

int main() {
    Solution solution;
    assert(solution.pushDominoes(".R...L..") == ".RR.LL..");
    assert(solution.pushDominoes("RR.L") == "RR.L");  // equal distances at index 2
    assert(solution.pushDominoes(".L.R...LR..L..") == "LL.RR.LLRRLL..");
    assert(solution.pushDominoes(".") == ".");
    assert(solution.pushDominoes("R....L") == "RRRLLL");  // even gap: nothing stays up
    assert(solution.pushDominoes("L..R") == "L..R");      // the forces point away
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, two passes. O(n) space for the left distances and the result.

**Follow-up:** "Use O(1) extra space besides the result." Look at each pair of neighbouring pushed dominoes, and the gap between them. Equal letters fill the gap. `R...L` fills it from both ends towards the middle. `L...R` leaves it alone. Imagine an extra `L` before the row and an extra `R` after it, so the ends need no special case.

### P5. Maximum Sum of 3 Non-Overlapping Subarrays ([LeetCode 689](https://leetcode.com/problems/maximum-sum-of-3-non-overlapping-subarrays/), Hard)

**Problem:** A subarray is a part of an array with no gaps. Choose three subarrays of length `k` that do not overlap (they share no element), with the largest total sum. Return their start indexes. On a tie, return the lexicographically smallest answer: the one with the smaller index at the first place where two answers differ. There are n values, at most 20,000, each from 1 to 65,535, and `1 <= k <= n / 3` (rounded down).

**Example:** `nums = [1, 2, 1, 2, 6, 7, 5, 1]`, `k = 2` gives `[0, 3, 5]`: the pieces `[1, 2]`, `[2, 6]` and `[7, 5]` total 23.

**Pattern:** Prefix and suffix scan, Fixed sliding window

**How to recognize it:** **Three** non-overlapping pieces lie in a fixed order, so there is a middle one. Once its place is fixed, the first piece lives entirely on the left and the third entirely on the right.

**Brute force:** Compute all window sums, then try all triples of start indexes. O(n^3) time. For n = 20,000 and k = 1 that is more than 10^12 triples.

**Key idea:** Do it in three steps.

1. Compute `window[s]`, the sum of the piece that starts at `s`, with a [fixed sliding window](04-sliding-window-fixed.md).
2. `bestLeft[s]` is the start of the best window among starts `0..s`. `bestRight[s]` is the same among starts `s` to the end. Store the **index**, because the answer needs positions.
3. For each middle start `mid`, the first piece is `bestLeft[mid - k]` and the third is `bestRight[mid + k]`.

**Ties:** among equal windows, both arrays must keep the **smallest** start. Scanning to the right, replace only on a strictly larger sum (`>`). Scanning to the left, the new index is smaller, so replace on `>=`. In the middle loop, replace only on a strictly larger total.

Why the first best `mid` gives the smallest answer: for one fixed `mid`, the two arrays give the largest total, with the smallest first and third starts among ties. Across different values of `mid`, note that as `mid` grows, `bestLeft[mid - k]` never decreases. So a later `mid` with the same total cannot have a smaller first index. If the first indexes are equal, the earlier `mid` wins at the second place.

**Dry run:** `k = 2`, so there are 7 window starts.

| Start s | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| `window[s]` | 3 | 3 | 3 | 8 | 13 | 12 | 6 |
| `bestLeft[s]` | 0 | 0 | 0 | 3 | 4 | 4 | 4 |
| `bestRight[s]` | 4 | 4 | 4 | 4 | 4 | 5 | 6 |

| mid | First start (sum) | Middle sum | Third start (sum) | Total | Best answer |
|---|---|---|---|---|---|
| 2 | 0 (3) | 3 | 4 (13) | 19 | `[0, 2, 4]` |
| 3 | 0 (3) | 8 | 5 (12) | 23 | `[0, 3, 5]` |
| 4 | 0 (3) | 13 | 6 (6) | 22 | `[0, 3, 5]` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> maxSumOfThreeSubarrays(vector<int>& nums, int k) {
        int n = nums.size(), m = n - k + 1;  // m possible window starts
        vector<long long> window(m);
        long long sum = 0;
        for (int i = 0; i < n; i++) {
            sum += nums[i];
            if (i >= k) sum -= nums[i - k];
            if (i >= k - 1) window[i - k + 1] = sum;
        }

        vector<int> bestLeft(m, 0), bestRight(m, m - 1);
        for (int s = 1; s < m; s++)  // '>' keeps the earlier start on a tie
            bestLeft[s] = window[s] > window[bestLeft[s - 1]] ? s : bestLeft[s - 1];
        for (int s = m - 2; s >= 0; s--)  // '>=' moves to the earlier start on a tie
            bestRight[s] = window[s] >= window[bestRight[s + 1]] ? s : bestRight[s + 1];

        long long best = -1;
        vector<int> answer;
        for (int mid = k; mid + k < m; mid++) {
            int first = bestLeft[mid - k], third = bestRight[mid + k];
            long long total = window[first] + window[mid] + window[third];
            if (total > best) {
                best = total;
                answer = {first, mid, third};
            }
        }
        return answer;
    }
};

// Slow but easy to trust: every triple, visited in lexicographic order.
vector<int> slowAnswer(const vector<int>& nums, int k) {
    int m = (int)nums.size() - k + 1, best = -1;
    auto piece = [&](int s) { return accumulate(nums.begin() + s, nums.begin() + s + k, 0); };
    vector<int> answer;
    for (int a = 0; a < m; a++)
        for (int b = a + k; b < m; b++)
            for (int c = b + k; c < m; c++) {
                int total = piece(a) + piece(b) + piece(c);
                if (total > best) {
                    best = total;
                    answer = {a, b, c};
                }
            }
    return answer;
}

int main() {
    Solution solution;
    auto run = [&](vector<int> nums, int k) { return solution.maxSumOfThreeSubarrays(nums, k); };
    assert(run({1, 2, 1, 2, 6, 7, 5, 1}, 2) == vector<int>({0, 3, 5}));
    assert(run({1, 2, 1, 2, 1, 2, 1, 2, 1}, 2) == vector<int>({0, 2, 4}));  // all windows tie
    assert(run({4, 5, 6}, 1) == vector<int>({0, 1, 2}));                    // no free space
    // The best single window starts at 1, but using it leaves no room for three pieces.
    assert(run({8, 9, 9, 8, 1, 1}, 2) == vector<int>({0, 2, 4}));

    mt19937 random(7);  // small values give many ties
    for (int round = 0; round < 2000; round++) {
        int n = 3 + random() % 8;
        int k = 1 + random() % (n / 3);
        vector<int> nums(n);
        for (int& value : nums) value = 1 + random() % 3;
        assert(run(nums, k) == slowAnswer(nums, k));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time: one pass for the window sums, one for each best array and one for the middle. O(n) space for the three arrays.

**Edge cases:** `n = 3k`, where only one answer exists; many equal sums; `k = 1`.

**Follow-up:** "What if you need r pieces instead of 3?" Use DP over "pieces used" and "elements seen". At element `i`, either skip it, or end a piece there. In the second case, add the sum of that piece to the best result that uses one piece fewer and only the elements before the piece. That is O(nr) time. See [1D dynamic programming](../09-dynamic-programming/02-one-dimensional-dp.md).

### P6. Minimum Difference in Sums After Removal of Elements ([LeetCode 2163](https://leetcode.com/problems/minimum-difference-in-sums-after-removal-of-elements/), Hard)

**Problem:** `nums` has `3n` values. Remove exactly `n` of them, from any positions. The other `2n` keep their order: the first `n` form the first part and the next `n` form the second. Return the smallest possible value of (first sum) minus (second sum). Here `1 <= n <= 100,000`, and each value is from 1 to 100,000.

**Example:** `[7, 9, 2, 8, 1, 5]` (so `n = 2`) gives `-4`. Remove 9 and 1. The parts are `[7, 2]` and `[8, 5]`, and 9 - 13 = -4.

**Pattern:** Prefix and suffix scan, Top K with heap

**How to recognize it:** You remove exactly `n` values, then compare the **first** `n` of the rest with the **next** `n`. The order is kept, so one cut separates the two parts. No rule links a value in one part to a value in the other. This is the [cut point](#33-the-cut-point) shape. The new clue is the summary of a side, "the sum of its `n` smallest (or largest) values". One variable cannot keep it up to date.

**Brute force:** Try every set of `n` positions to remove, and add up the rest. There are C(3n, n) sets (the number of ways to choose `n` things out of `3n`), and each costs O(n). For `n = 10` that is already about 30 million sets. Trying every cut (see below) and sorting both sides each time is much better, but still O(n^2 log n).

**Key idea:** Cut the array after `c` values. The first part comes from `nums[0..c-1]`, and the second from `nums[c..3n-1]`. Each side must supply `n` values, so `n <= c <= 2n`.

For a fixed cut, you want a small first sum and a large second sum. So keep the `n` smallest on the left and the `n` largest on the right. The best result over all cuts is the answer:

- **Every cut is a real choice.** It removes `c - n` values on the left and `2n - c` on the right, which is `n` in total.
- **No removal does better.** Take any removal, and cut right after the last value of its first part. Its first sum is at least the sum of the `n` smallest on the left. Its second sum is at most the sum of the `n` largest on the right. This cut has at least `n` values on each side, so it is one we try. Its result is not larger than the difference of the removal.

To follow the left sum as the cut moves, keep the `n` smallest values in a **max-heap** (C++ `priority_queue`), a structure that gives you its largest value fast. Push the new value. If the heap now holds `n + 1` values, pop the largest. The popped value is never needed again, because `n` values that are not larger stay in the prefix. Keep the sum of the heap too, and save it as `smallest[c]`, the left sum for cut `c`. The right side is the mirror image: walk from the end with a **min-heap**, and pop the smallest. See [Top K with heaps](14-top-k-and-heaps.md).

**Dry run:** on `[7, 9, 2, 8, 1, 5]`, `n = 2`. First the left pass.

| c | Value added | Popped | Heap keeps | `smallest[c]` |
|---|---|---|---|---|
| 1 | 7 | none | 7 | 7 (too few values, never read) |
| 2 | 9 | none | 7, 9 | 16 |
| 3 | 2 | 9 | 2, 7 | 9 |
| 4 | 8 | 8 | 2, 7 | 9 |

Then the right pass, where the right part is `nums[c..5]`. Cuts run from 2 to 4.

| c | Value added | Popped | Heap keeps | Right sum | `smallest[c]` - right sum | Best |
|---|---|---|---|---|---|---|
| 5 | 5 | none | 5 | 5 | not a cut | none |
| 4 | 1 | none | 1, 5 | 6 | 9 - 6 = 3 | 3 |
| 3 | 8 | 1 | 5, 8 | 13 | 9 - 13 = -4 | -4 |
| 2 | 2 | 2 | 5, 8 | 13 | 16 - 13 = 3 | -4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    long long minimumDifference(vector<int>& nums) {
        int total = nums.size(), n = total / 3;

        vector<long long> smallest(2 * n + 1);  // [c]: sum of the n smallest in nums[0..c-1]
        priority_queue<int> keptSmall;          // largest on top, so it is the one to leave
        long long sum = 0;
        for (int c = 1; c <= 2 * n; c++) {
            keptSmall.push(nums[c - 1]);
            sum += nums[c - 1];
            if ((int)keptSmall.size() > n) {
                sum -= keptSmall.top();
                keptSmall.pop();
            }
            smallest[c] = sum;
        }

        priority_queue<int, vector<int>, greater<int>> keptLarge;  // smallest on top
        long long best = LLONG_MAX;
        sum = 0;  // now the sum of the n largest in nums[c..total-1]
        for (int c = total - 1; c >= n; c--) {
            keptLarge.push(nums[c]);
            sum += nums[c];
            if ((int)keptLarge.size() > n) {
                sum -= keptLarge.top();
                keptLarge.pop();
            }
            if (c <= 2 * n) best = min(best, smallest[c] - sum);  // both sides have n values
        }
        return best;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> nums) { return solution.minimumDifference(nums); };
    assert(run({7, 9, 2, 8, 1, 5}) == -4);  // the middle cut wins
    assert(run({3, 1, 2}) == -1);           // n = 1: keep 1, then 2
    assert(run({9, 9, 1, 1, 1, 1}) == 0);   // only the last cut avoids both 9s
    // 100,000 ones, then 200,000 large values: 100,000 - 10^10 does not fit in int.
    vector<int> big(300000, 100000);
    fill(big.begin(), big.begin() + 100000, 1);
    assert(run(big) == -9999900000LL);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time, because each pass pushes `2n` values into a heap of at most `n + 1`, and pops fewer than that. Each push or pop is O(log n). O(n) space for `smallest` and the heaps.

**Edge cases:** `n = 1`, where the two sides are just a running minimum and a running maximum; a negative answer; sums up to 10^10, which need `long long`.

**Follow-up:** "The array has any length `L >= 2m`, and each part must have `m` values." Use heaps of size `m` and try the cuts from `m` to `L - m`. That is O(L log m) time.

## Common pitfalls

1. **Letting index `i` into its own side.** In P2, updating `bestLeft` before using it pairs a spot with itself. Decide whether the side is "strictly before" or "up to and including", and check the order of the two lines.
2. **A sentinel that can win.** `vector<int> rightMin(n + 1, 0)` makes every minimum 0 when the values are positive. Use `INT_MAX` for min.
3. **Sentinel arithmetic.** `INT_MAX + nums[j]` overflows. Test that both sides exist before you add them, as P1 does.
4. **Arrays of size n.** Reading `right[i + 1]` at `i = n - 1` is out of range. Give the array n + 1 entries.
5. **Recomputing a side inside the loop.** Calling `*min_element(nums.begin(), nums.begin() + j)` for every `j` is O(n^2) again. Update a running value.
6. **Using the extreme when you need another value.** For the largest mountain sum in `[9, 5, 6, 1]` with 6 in the middle, the left maximum 9 is not allowed. The right choice is 5.
7. **Choosing linked sides separately.** If a rule compares `nums[i]` with `nums[k]`, the best `i` and the best `k` may not be allowed together.
8. **`int` for counts.** Two counts of 50,000 multiply to 2.5 * 10^9. Cast to `long long` before you multiply.

## Practice list

- [ ] [Maximum Score After Splitting a String](https://leetcode.com/problems/maximum-score-after-splitting-a-string/) (LeetCode 1422, Easy): try every cut with two non-empty parts, and count zeros on the left plus ones on the right.
- [ ] [Shortest Distance to a Character](https://leetcode.com/problems/shortest-distance-to-a-character/) (LeetCode 821, Easy): nearest marker, once in each direction.
- [ ] [Maximum Difference Between Increasing Elements](https://leetcode.com/problems/maximum-difference-between-increasing-elements/) (LeetCode 2016, Easy): running minimum, and count only a positive difference.
- [ ] [Maximum Value of an Ordered Triplet II](https://leetcode.com/problems/maximum-value-of-an-ordered-triplet-ii/) (LeetCode 2874, Medium): fix the middle, take the largest value on each side, and use `long long`.
- [ ] [Partition Array into Disjoint Intervals](https://leetcode.com/problems/partition-array-into-disjoint-intervals/) (LeetCode 915, Medium): the first cut where the left max is at most the right min.
- [ ] [Max Chunks To Make Sorted](https://leetcode.com/problems/max-chunks-to-make-sorted/) (LeetCode 769, Medium): the values are 0 to n - 1, each once. A chunk can end where the largest value so far equals the index.
- [ ] [Sum of Beauty in the Array](https://leetcode.com/problems/sum-of-beauty-in-the-array/) (LeetCode 2012, Medium): prefix max and suffix min.
- [ ] [Find All Good Indices](https://leetcode.com/problems/find-all-good-indices/) (LeetCode 2420, Medium): store the length of the sorted run on each side.
- [ ] [Longest Mountain in Array](https://leetcode.com/problems/longest-mountain-in-array/) (LeetCode 845, Medium): join the rising run that ends at `i` with the falling run that starts there. Both need at least one step.
- [ ] [Minimum Penalty for a Shop](https://leetcode.com/problems/minimum-penalty-for-a-shop/) (LeetCode 2483, Medium): score every closing hour as a cut.
- [ ] [Flip String to Monotone Increasing](https://leetcode.com/problems/flip-string-to-monotone-increasing/) (LeetCode 926, Medium): ones before the cut plus zeros after it.
- [ ] [Plates Between Candles](https://leetcode.com/problems/plates-between-candles/) (LeetCode 2055, Medium): nearest candle on each side, then prefix counts.
- [ ] [Maximum Sum of Two Non-Overlapping Subarrays](https://leetcode.com/problems/maximum-sum-of-two-non-overlapping-subarrays/) (LeetCode 1031, Medium): keep the best earlier window, and try both length orders.
- [ ] [Maximum Number of Points with Cost](https://leetcode.com/problems/maximum-number-of-points-with-cost/) (LeetCode 1937, Medium): go row by row, use shape 3.5 on the previous row, and use `long long`.
- [ ] [Max Chunks To Make Sorted II](https://leetcode.com/problems/max-chunks-to-make-sorted-ii/) (LeetCode 768, Hard): count the cuts where the left max is at most the right min, then add 1.
- [ ] [Best Time to Buy and Sell Stock III](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iii/) (LeetCode 123, Hard): best single trade before each day joined with the best one after it.
- [ ] [Subsequence With the Minimum Score](https://leetcode.com/problems/subsequence-with-the-minimum-score/) (LeetCode 2565, Hard): match `t` inside `s` from both ends, then find the shortest middle part to remove.

## Interview questions

<details>
<summary><strong>Q1. Why does a range sum need one prefix array, while "max of everything except index i" needs two?</strong></summary>

A sum can be undone. I can subtract what I do not want from a larger sum. A maximum cannot be undone, because removing the largest value tells me nothing about the second largest. So I build one summary from the left and one from the right, and neither of them ever contains index `i`.

</details>

<details>
<summary><strong>Q2. In "fix the middle", why may you choose the left and right items separately?</strong></summary>

Because every rule involves the middle and only one of the two sides. Any allowed left item can be paired with any allowed right item. So the best total uses the best of each side, and the count is the product of the two counts. If a rule links the two sides, this argument fails and I need another tool.

</details>

<details>
<summary><strong>Q3. Do you update the running value before or after you use it?</strong></summary>

It depends on whether the current index may be its own partner. If the problem says `i < j`, I use the value first and add `nums[j]` afterwards. If `i = j` is allowed, I add first. I check the choice on an input of one or two elements.

</details>

<details>
<summary><strong>Q4. Can you reduce the extra space from O(n)?</strong></summary>

Often one of the two arrays can become a variable: I store one side, then walk back while carrying the other. For sums and counts, the other side may be just the total minus the left part, which needs no array at all. Some problems, such as Trapping Rain Water, allow two pointers and O(1) space, but that needs a separate proof about which end can be finished.

</details>

<details>
<summary><strong>Q5. What changes if values can be updated between questions?</strong></summary>

One update can change up to n entries of a prefix array, so rebuilding is too slow when there are many updates. For sums I would use a Fenwick tree. For max or min with any kind of update, I would use a segment tree. Both give O(log n) per update and per prefix question.

</details>
