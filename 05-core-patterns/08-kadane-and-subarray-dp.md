# Kadane's Algorithm

> **Level:** Intermediate · **Priority:** T1 · **Time:** 210 min · **Read first:** [Arrays from zero](../02-arrays-strings-hashing/01-arrays-from-zero.md), [Prefix sums](06-prefix-sums.md) · **Next:** [Merge intervals](09-merge-intervals.md)

Kadane's algorithm finds the contiguous piece of an array with the largest sum, in one pass. The same way of thinking also solves problems about products, circular arrays, one allowed deletion and rectangles in a grid.

## Quick revision

- A **subarray** is a part of an array with no gaps. **Contiguous** means "with no gaps".
- Kadane finds the largest sum of a non-empty subarray in O(n) time and O(1) space.
- The state is `current`: the largest sum of a subarray that **ends exactly here**.
- The rule is `current = max(x, current + x)`. Extend a positive past. Drop a negative past.
- The answer is the largest `current` you ever saw, not the last one.
- **Non-empty subarray:** start `current` and `best` at `nums[0]`.
- **Empty subarray allowed:** start both at 0 and use `current = max(0, current + x)`.
- **To return the piece:** remember where it started when you restart. Save both ends when `best` improves.
- **Smallest sum:** the same loop with `min`.
- **Largest product:** keep the largest and the smallest product. A negative number swaps their roles.
- **Circular array:** `max(maxSum, total - minSum)`. If every value is negative, return `maxSum`.
- **One deletion allowed:** keep two states, "nothing deleted" and "one element deleted".
- **Array repeated k times (k >= 2, empty allowed):** Kadane on two copies, plus `(k - 2) * max(total, 0)`.
- **Largest rectangle sum:** fix the top and bottom rows, add up each column, and run Kadane on those sums.
- Plain Kadane cannot obey a maximum length or a sum limit. Those need another tool.

## How to recognize it

Ask these four questions. If all four answers are yes, think of Kadane.

1. Is the answer **one contiguous piece** of an array or string?
2. Do you want the **best** piece (largest, smallest or longest), and not a count or an exact target?
3. When you add one item, can you find the best piece that **ends at this item** from a few numbers about the previous item?
4. Is the piece free of a **global limit**, such as "length at most k" or "sum at most k"?

| Words in the problem | What they tell you |
|---|---|
| "subarray with the largest sum" | Plain Kadane |
| "best stretch of consecutive days", with gains and losses | Plain Kadane with a story around it |
| "buy once and sell once later" | Kadane on the daily price changes, with the empty piece allowed |
| "maximum absolute sum" | Run a largest-sum and a smallest-sum Kadane together |
| "turbulent", "alternating", "mountain" with "longest" | The same extend or restart choice, but the state is a length |
| "subarray with the largest product" | Keep both the largest and the smallest product |
| "circular array", "the end connects to the start" | Normal Kadane, and total minus the smallest subarray |
| "delete at most one element" | Two states: not deleted yet, and already deleted |
| "the array is repeated k times" | Reason about how many copies the piece can touch |
| "submatrix" or "rectangle" with the largest sum | Fix two rows, then Kadane on the column sums |
| "change one segment" (flip, swap, replace) to raise a total | Write the **gain** of changing each item. Run Kadane on the gains |
| "largest difference between the counts of two letters" in a substring | For each ordered pair, score +1 and -1. Run a Kadane that must include a -1 |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "subarray sum equals k", or "how many subarrays" | [Prefix sums and a hash map](06-prefix-sums.md) | Kadane remembers only the best past. An exact target needs all past sums. |
| The length is given as exactly k | [Fixed sliding window](04-sliding-window-fixed.md) | There is no choice between extending and restarting. |
| Longest or shortest piece with a sum limit, all values 0 or more | [Variable sliding window](05-sliding-window-variable.md) | A limit tells you when to move the left end. |
| Largest sum with length at most k | [Prefix sums and a monotonic queue](13-monotonic-queue.md) | The best past may become too old. You need the next best one too. |
| Shortest subarray with sum at least k, with negative values | [Monotonic queue](13-monotonic-queue.md) | You need many candidate start points, not one. |
| Largest rectangle sum that is not larger than k | [Prefix sums](06-prefix-sums.md) with an [ordered set](19-ordered-set-patterns.md) | The largest piece may break the cap, so dropping other pasts is unsafe. |
| You may skip any items (a **subsequence**) | [1D DP](../09-dynamic-programming/02-one-dimensional-dp.md). With no other rule, just add the positive values (if there are none, take the largest value) | The answer is not one piece. |
| A total over **all** subarrays | [Contribution technique](18-contribution-technique.md) | You need every piece, not the best one. |
| Many range questions, or the array changes | [Segment tree](../12-advanced-data-structures/01-segment-tree.md) | Running Kadane again for each question is too slow. |

## 1. The idea in plain English

You walk through a shop's daily results: gains and losses. You want the stretch of days in a row with the largest total.

Each morning you hold the total of the stretch that ended yesterday. If that total is positive, it helps you, so you keep it and add today. If it is negative, it is a debt. You throw it away and start a new stretch today.

Here is a tiny example:

```text
nums = [2, -3, 4, -1, 2]
```

`current` is the best sum of a subarray that ends at index `i`. `best` is the largest `current` so far.

| i | x | Extend: old current + x | Start new: x | current | best |
|---|---|---|---|---|---|
| 0 | 2 | (no past) | 2 | 2 | 2 |
| 1 | -3 | -1 | -3 | -1 (extend) | 2 |
| 2 | 4 | 3 | 4 | 4 (start new) | 4 |
| 3 | -1 | 3 | -1 | 3 (extend) | 4 |
| 4 | 2 | 5 | 2 | 5 (extend) | 5 |

The answer is 5, from `[4, -1, 2]`.

Look at two rows. At `i = 1` you extend although `x` is negative, because the past (2) is positive. At `i = 2` you start new, because the past (-1) is negative. **The sign of the past decides, not the sign of `x`.**

## 2. Why it works: DP with one state

**Dynamic programming** (DP) means that you solve a big problem from the saved answers of smaller ones. A **state** is the small question whose answer you save. [Dynamic programming from zero](../09-dynamic-programming/01-dp-from-zero.md) teaches this in full.

**The state.** Let `end[i]` be the largest sum of a subarray that ends exactly at index `i`.

**The choices.** A subarray that ends at `i` is one of two kinds:

```text
kind 1:   only nums[i]                              sum = nums[i]
kind 2:   a subarray ending at i-1, then nums[i]    sum = (its sum) + nums[i]
```

Among all of kind 2, the largest uses the largest sum that ends at `i-1`. That is `end[i-1]`. So:

```text
end[0] = nums[0]                              (nothing comes before it)
end[i] = max(nums[i], end[i-1] + nums[i])     for i >= 1
       = nums[i] + max(0, end[i-1])
```

**The answer.** Every subarray ends somewhere. So the answer is the largest of all `end[i]`.

**The memory.** `end[i]` only needs `end[i-1]`. One variable, `current`, replaces the whole array.

**Why dropping a negative past is safe.** Say the past sum is -4. Take any future piece that includes it. Remove the part with sum -4, and the total goes up by 4. So no best answer ever needs it.

### The prefix sum view

A **prefix sum** `P[i]` is the total of the first `i` items. The sum of a subarray is the difference of two prefix sums.

```text
nums =     [ 2, -3,  4, -1,  2 ]
P    =  [0,  2, -1,  3,  2,  4 ]
```

The best subarray ending at index `r` is `P[r+1]` minus the **smallest earlier prefix**. At `r = 4` that is `4 - (-1) = 5`, the same answer as before.

This view is useful in two places:

- **Buy once, sell once.** Read `P` as share prices. The largest rise from an earlier price to a later one is the largest subarray sum of the daily changes. For this problem you may also do nothing, so the answer is at least 0.
- **Length at least k.** For a subarray that ends at index `r` (with `r >= k-1`), take `P[r+1]` minus the smallest prefix among `P[0]` to `P[r+1-k]`. A prefix joins the minimum only when it is far enough behind.

## 3. The templates

There are two versions. Read the problem and check **whether the empty subarray is allowed**. The empty subarray has sum 0.

```cpp compile
// nums must not be empty, and the chosen subarray must not be empty.
long long maxSubarray(const vector<int>& nums) {
    long long current = nums[0], best = nums[0];
    for (int i = 1; i < (int)nums.size(); i++) {
        current = max<long long>(nums[i], current + nums[i]);  // a negative past only hurts
        best = max(best, current);
    }
    return best;
}

// The empty subarray (sum 0) is allowed. nums may be empty.
long long maxSubarrayOrEmpty(const vector<int>& nums) {
    long long current = 0, best = 0;
    for (int x : nums) {
        current = max<long long>(0, current + x);  // a negative total is replaced by "take nothing"
        best = max(best, current);
    }
    return best;
}
```

| Input | Non-empty version | Empty allowed |
|---|---|---|
| `[2, -3, 4, -1, 2]` | 5 | 5 |
| `[-3, -1, -2]` | -1 | 0 |

The two versions give different answers only when every value is negative. Also, only the second one accepts an empty array. Ask the interviewer which rule applies.

## 4. Returning the subarray itself

A common follow-up is "which subarray is it?" You need two more facts:

1. `start`: where the current piece began. It changes only when you start new.
2. `bestLeft` and `bestRight`: copy `start` and `i` when `best` improves.

On `[2, -3, 4, -1, 2, -5, 3]`:

| i | x | Old current | Action | current | start | best | Best range |
|---|---|---|---|---|---|---|---|
| 0 | 2 | (none) | begin | 2 | 0 | 2 | 0..0 |
| 1 | -3 | 2 | extend | -1 | 0 | 2 | 0..0 |
| 2 | 4 | -1 | start new | 4 | 2 | 4 | 2..2 |
| 3 | -1 | 4 | extend | 3 | 2 | 4 | 2..2 |
| 4 | 2 | 3 | extend | 5 | 2 | 5 | 2..4 |
| 5 | -5 | 5 | extend | 0 | 2 | 5 | 2..4 |
| 6 | 3 | 0 | start new | 3 | 6 | 5 | 2..4 |

At `i = 6` the past is exactly 0. Extending and starting new give the same sum. The code starts new, which gives the shorter piece. Because `best` changes only on a **strictly** larger sum, the first best piece found is kept.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Piece {
    long long sum;
    int left, right;  // both ends are included
};

// nums must not be empty.
Piece bestPiece(const vector<int>& nums) {
    Piece best{nums[0], 0, 0};
    long long current = nums[0];
    int start = 0;
    for (int i = 1; i < (int)nums.size(); i++) {
        if (current <= 0) {  // the past adds nothing, so a shorter piece is at least as good
            current = nums[i];
            start = i;
        } else {
            current += nums[i];
        }
        if (current > best.sum) best = {current, start, i};
    }
    return best;
}

int main() {
    Piece a = bestPiece({2, -3, 4, -1, 2, -5, 3});
    assert(a.sum == 5 && a.left == 2 && a.right == 4);
    Piece b = bestPiece({-3, -1, -2});  // all negative: the largest single value
    assert(b.sum == -1 && b.left == 1 && b.right == 1);
    Piece c = bestPiece({0, 0, 5});     // leading zeros are left out
    assert(c.sum == 5 && c.left == 2 && c.right == 2);

    // Compare with trying every subarray.
    mt19937 rng(12345);
    for (int test = 0; test < 2000; test++) {
        vector<int> nums(1 + rng() % 8);
        for (int& x : nums) x = (int)(rng() % 11) - 5;
        long long expected = LLONG_MIN;
        for (int l = 0; l < (int)nums.size(); l++) {
            long long sum = 0;
            for (int r = l; r < (int)nums.size(); r++) {
                sum += nums[r];
                expected = max(expected, sum);
            }
        }
        Piece got = bestPiece(nums);
        assert(got.sum == expected);
        // The reported range must really have the reported sum.
        assert(accumulate(nums.begin() + got.left, nums.begin() + got.right + 1, 0LL) == got.sum);
    }
    cout << "All tests passed\n";
}
```

## 5. Building a variant: choose what to remember

Most Kadane variants come from one recipe.

1. Write the question as "the best piece that **ends exactly at `i`**".
2. Ask what else you must remember about that piece. Each answer is one more state.
3. For each state, list the ways to reach it from the states at `i-1`. "Start new here" is often one of them.
4. Take the best over all `i`.
5. Check whether the empty piece is allowed.

| Problem | What you keep for "ending at i" | Why one number is not enough |
|---|---|---|
| Largest sum | Largest sum | (one number is enough) |
| Largest absolute sum | Largest and smallest sum | A very negative sum is also a candidate |
| Longest turbulent | Length if the last step went up, and if it went down | The next step must go the other way |
| Largest product | Largest and smallest product | A negative number flips them |
| Circular array | Largest sum, smallest sum, total | A wrapped piece is the total minus a gap |
| One deletion | Best with no deletion, best with one deletion | You may delete only once |
| Largest variance | Best score, and best score with a -1 letter inside | A piece without the -1 letter does not count |

**A hidden Kadane.** You are given bits, and you may flip all bits inside one segment (or do nothing). You want the most ones. Take `[1, 0, 0, 1, 0]`, which has 2 ones. Flipping a 0 gains +1. Flipping a 1 gains -1. The gains are `[-1, 1, 1, -1, 1]`. Their largest subarray sum, with the empty piece allowed, is 2. So the answer is `2 + 2 = 4`.

## 6. Solved problems

### P1. Maximum Subarray ([LeetCode 53](https://leetcode.com/problems/maximum-subarray/), Medium)

**Problem:** Find the largest sum of a non-empty subarray of `nums`. The array has at least one element, and values may be negative.

**Example:** `nums = [-2, 1, -3, 4, -1, 2, 1, -5]` gives `6`, from `[4, -1, 2, 1]`.

**Pattern:** Kadane

**How to recognize it:** "Subarray" means one contiguous piece. "Largest sum" means you want the best, not a count. There is no length rule and no limit. Negative values stop you from taking the whole array.

**Brute force:** Try every start and extend to every end, keeping a running sum. That is O(n^2) time. With 100,000 elements it is about 5 billion sums, which is too slow.

**Key idea:** At each index, the best subarray ending here either extends the best one ending just before, or starts here.

**Dry run:**

| i | x | current = max(x, current + x) | best |
|---|---|---|---|
| 0 | -2 | -2 | -2 |
| 1 | 1 | max(1, -1) = 1 | 1 |
| 2 | -3 | max(-3, -2) = -2 | 1 |
| 3 | 4 | max(4, 2) = 4 | 4 |
| 4 | -1 | max(-1, 3) = 3 | 4 |
| 5 | 2 | max(2, 5) = 5 | 5 |
| 6 | 1 | max(1, 6) = 6 | 6 |
| 7 | -5 | max(-5, 1) = 1 | 6 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxSubArray(vector<int>& nums) {
        // Start from a real element, so that an all-negative array works.
        int current = nums[0], best = nums[0];
        for (int i = 1; i < (int)nums.size(); i++) {
            current = max(nums[i], current + nums[i]);
            best = max(best, current);  // the best piece may end anywhere
        }
        return best;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> nums) { return solution.maxSubArray(nums); };
    assert(run({-2, 1, -3, 4, -1, 2, 1, -5}) == 6);
    assert(run({7}) == 7);                 // one element
    assert(run({-3, -1, -2}) == -1);       // all negative: not 0
    assert(run({5, 4, -1, 7, 8}) == 23);   // a small dip is worth keeping
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each element is handled once. O(1) space, for two variables. `int` is enough here: LeetCode allows at most 100,000 values of size at most 10,000, so no sum passes 1 billion in size. Use `long long` when the limits are larger.

**Edge cases:** one element; all values negative; all values positive (the answer is the total).

**Follow-up:** "Return the subarray too." Track the start, as in [section 4](#4-returning-the-subarray-itself). "Solve it with divide and conquer." That takes more code. See [Divide and conquer](../06-recursion-backtracking-greedy/05-divide-and-conquer.md).

### P2. Maximum Absolute Sum of Any Subarray ([LeetCode 1749](https://leetcode.com/problems/maximum-absolute-sum-of-any-subarray/), Medium)

**Problem:** The absolute sum of a subarray is its sum with any minus sign removed. Find the largest absolute sum. The empty subarray is allowed.

**Example:** `nums = [1, -3, 2, 3, -4]` gives `5`, from `[2, 3]`.

**Pattern:** Kadane

**How to recognize it:** "Subarray" and "maximum", with no limit. "Absolute" means that a very negative sum counts as much as a very positive one. So you need both extremes.

**Brute force:** Compute the sum of every subarray and take the largest absolute value. O(n^2) time.

**Key idea:** The answer is either the largest sum, or the smallest sum with its sign flipped. Run both Kadanes in one loop. Because the empty piece is allowed, `high` never goes below 0 and `low` never goes above 0.

**Dry run:**

| x | high = max(0, high + x) | low = min(0, low + x) | best |
|---|---|---|---|
| 1 | 1 | 0 | 1 |
| -3 | 0 | -3 | 3 |
| 2 | 2 | -1 | 3 |
| 3 | 5 | 0 | 5 |
| -4 | 1 | -4 | 5 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxAbsoluteSum(vector<int>& nums) {
        int high = 0, low = 0, best = 0;  // 0 is the empty subarray
        for (int x : nums) {
            high = max(0, high + x);  // largest sum ending here
            low = min(0, low + x);    // smallest sum ending here
            best = max({best, high, -low});
        }
        return best;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> nums) { return solution.maxAbsoluteSum(nums); };
    assert(run({1, -3, 2, 3, -4}) == 5);
    assert(run({2, -5, 1, -4, 3, -2}) == 8);  // the winner is negative: [-5, 1, -4]
    assert(run({0}) == 0);
    assert(run({-7}) == 7);
    assert(run({3, -1, -1, 3}) == 4);         // the whole array
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time with one pass. O(1) space.

**Edge cases:** all zeros; all negative, where the answer is minus the total.

**Follow-up:** "Is there an even shorter way?" Yes. A subarray sum is `P[j] - P[i]` for two prefix sums. Its absolute value is largest for the largest and the smallest prefix sum, in either order. So the answer is `max(P) - min(P)`, where `P` includes the starting 0.

### P3. Longest Turbulent Subarray ([LeetCode 978](https://leetcode.com/problems/longest-turbulent-subarray/), Medium)

**Problem:** A subarray is **turbulent** if its neighbour comparisons alternate: up, down, up, and so on (or starting with down). Equal neighbours are neither. Find the length of the longest turbulent subarray. The array has at least one element.

**Example:** `arr = [4, 2, 10, 7, 8, 8, 1]` gives `5`, from `[4, 2, 10, 7, 8]`: down, up, down, up.

**Pattern:** Kadane

**How to recognize it:** "Longest subarray" with a rule about **neighbours only**. To extend a piece, you need to know only the direction of its last step. That is a small state, so extend or restart works.

**Brute force:** Check every subarray. There are O(n^2) of them and each check is O(n), so O(n^3). Extending from each start until the rule breaks is O(n^2).

**Key idea:** Keep two lengths. `up` is the longest turbulent subarray ending here whose last step went up. `down` is the same for a last step down. An up step extends `down`. A down step extends `up`. The other state falls back to 1, which is the current element alone.

**Dry run:**

| i | arr[i] | Step | up | down | best |
|---|---|---|---|---|---|
| 0 | 4 | (none) | 1 | 1 | 1 |
| 1 | 2 | down | 1 | 2 | 2 |
| 2 | 10 | up | 3 | 1 | 3 |
| 3 | 7 | down | 1 | 4 | 4 |
| 4 | 8 | up | 5 | 1 | 5 |
| 5 | 8 | equal | 1 | 1 | 5 |
| 6 | 1 | down | 1 | 2 | 5 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxTurbulenceSize(vector<int>& arr) {
        int up = 1, down = 1, best = 1;
        for (int i = 1; i < (int)arr.size(); i++) {
            if (arr[i] > arr[i - 1]) {
                up = down + 1;  // an up step must follow a down step
                down = 1;
            } else if (arr[i] < arr[i - 1]) {
                down = up + 1;
                up = 1;
            } else {
                up = down = 1;  // an equal pair cannot be inside a turbulent piece
            }
            best = max({best, up, down});
        }
        return best;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> arr) { return solution.maxTurbulenceSize(arr); };
    assert(run({4, 2, 10, 7, 8, 8, 1}) == 5);
    assert(run({9, 4, 2, 10, 7, 8, 8, 1, 9}) == 5);
    assert(run({100}) == 1);
    assert(run({7, 7, 7}) == 1);          // equal neighbours
    assert(run({4, 8, 12, 16}) == 2);     // never alternates
    assert(run({1, 2, 1, 2, 1}) == 5);    // the whole array
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time with one pass. O(1) space.

**Edge cases:** one element gives 1; all equal gives 1; a rising array gives 2.

**Follow-up:** "Is this a sliding window?" It can be written as one: move `left` to `i - 1` when two steps go the same way, and to `i` after an equal pair. Both views are the same extend or restart choice.

### P4. Maximum Product Subarray ([LeetCode 152](https://leetcode.com/problems/maximum-product-subarray/), Medium)

**Problem:** Find the largest product of a non-empty subarray of integers. LeetCode promises that the product of every subarray fits in 32 bits.

**Example:** `nums = [2, 3, -2, 4, -1]` gives `48`, the product of the whole array.

**Pattern:** Kadane

**How to recognize it:** "Subarray" and "largest", as in P1. But the operation is now multiplication. A negative number turns a very small product into a very large one.

**Brute force:** From every start, extend to the right and keep a running product. O(n^2) time.

**Key idea:** Keep `high` and `low`, the largest and the smallest product of a subarray ending here. For a new value `x`, the only candidates are `x` alone, `high * x` and `low * x`. Why is that enough? If `x` is positive, `p * x` is largest for the largest past `p`. If `x` is negative, it is largest for the smallest past `p`. The same holds in reverse for the smallest result. If `x` is 0, every product is 0.

**Dry run:**

| x | x, old high * x, old low * x | high | low | best |
|---|---|---|---|---|
| 2 | (start) | 2 | 2 | 2 |
| 3 | 3, 6, 6 | 6 | 3 | 6 |
| -2 | -2, -12, -6 | -2 | -12 | 6 |
| 4 | 4, -8, -48 | 4 | -48 | 6 |
| -1 | -1, -4, 48 | 48 | -4 | 48 |

In the last row, the very bad `-48` becomes the answer.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxProduct(vector<int>& nums) {
        long long high = nums[0], low = nums[0], best = nums[0];
        for (int i = 1; i < (int)nums.size(); i++) {
            long long x = nums[i];
            // Compute both products first: each new state needs both OLD states.
            long long a = high * x, b = low * x;
            high = max({x, a, b});
            low = min({x, a, b});
            best = max(best, high);
        }
        return (int)best;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> nums) { return solution.maxProduct(nums); };
    assert(run({2, 3, -2, 4}) == 6);
    assert(run({2, 3, -2, 4, -1}) == 48);  // two negatives cancel
    assert(run({-2, 0, -1}) == 0);         // zero separates the two negatives
    assert(run({-3}) == -3);
    assert(run({-2, 3, -4}) == 24);
    assert(run({0, 2}) == 2);              // start again after a zero
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time with one pass. O(1) space.

**Edge cases:** zeros; one negative element; an odd number of negatives.

**Follow-up:** "Is there another way?" Cut the array at the zeros. In a block with an even number of negatives, the whole block is best, because every integer in it has size at least 1. With an odd number, you must drop one end up to a negative. So the best piece touches the left or the right end of its block. Scan from both directions with a running product, reset it after each zero, and take the largest value seen.

### P5. Maximum Sum Circular Subarray ([LeetCode 918](https://leetcode.com/problems/maximum-sum-circular-subarray/), Medium)

**Problem:** The array is a circle: the first element follows the last one. Find the largest sum of a non-empty piece that uses each element at most once.

**Example:** `nums = [5, -3, 5]` gives `10`, from the last `5` followed by the first `5`.

**Pattern:** Kadane

**How to recognize it:** "Maximum subarray" plus "circular". The only new thing is that a piece may wrap around the end.

**Brute force:** Try every start and every length from 1 to n, with a running sum. O(n^2) time.

**Key idea:** A best piece either wraps or does not. Without wrapping, it is plain Kadane. A wrapped piece is **everything except a gap in the middle**:

```text
nums = [ 5 | -3 | 5 ]
         ^   ^    ^
       take  gap  take       wrapped sum = total - gap = 7 - (-3) = 10
```

To make the wrapped sum large, make the gap sum small. That is Kadane with `min`.

**The trap:** if every value is negative, the smallest gap is the whole array. Then `total - minSum` is 0, which means an empty piece. So when `maxSum < 0`, return `maxSum`. When `maxSum >= 0`, an empty piece (sum 0) cannot give a wrong, larger answer.

**Dry run:**

| x | high | maxSum | low | minSum | total |
|---|---|---|---|---|---|
| 5 | 5 | 5 | 5 | 5 | 5 |
| -3 | 2 | 5 | -3 | -3 | 2 |
| 5 | 7 | 7 | 2 | -3 | 7 |

The answer is `max(7, 7 - (-3)) = 10`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxSubarraySumCircular(vector<int>& nums) {
        int total = nums[0];
        int high = nums[0], maxSum = nums[0];
        int low = nums[0], minSum = nums[0];
        for (int i = 1; i < (int)nums.size(); i++) {
            int x = nums[i];
            total += x;
            high = max(x, high + x);
            maxSum = max(maxSum, high);
            low = min(x, low + x);
            minSum = min(minSum, low);
        }
        if (maxSum < 0) return maxSum;  // all negative: the wrapped case would be empty
        return max(maxSum, total - minSum);
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> nums) { return solution.maxSubarraySumCircular(nums); };
    assert(run({5, -3, 5}) == 10);
    assert(run({1, -2, 3, -2}) == 3);          // wrapping does not help
    assert(run({-3, -2, -3}) == -2);           // all negative
    assert(run({7}) == 7);
    assert(run({-5, 1, -5}) == 1);
    assert(run({2, -2, 2, 7, 8, 0}) == 19);    // leave out only the -2
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time with one pass. O(1) space. LeetCode's limits (30,000 values of size at most 30,000) keep every sum inside `int`.

**Edge cases:** one element; all negative; the whole array is the answer.

**Follow-up:** "The piece may have length at most k." The total minus the minimum trick no longer works, because it ignores the length. Build prefix sums of the array written twice, and keep the smallest recent prefix in a [monotonic queue](13-monotonic-queue.md).

### P6. Maximum Subarray Sum with One Deletion ([LeetCode 1186](https://leetcode.com/problems/maximum-subarray-sum-with-one-deletion/), Medium)

**Problem:** Choose a subarray and delete at most one element from it. At least one element must remain. Find the largest possible sum.

**Example:** `arr = [1, -2, 0, 3]` gives `4`: take everything and delete `-2`.

**Pattern:** Kadane

**How to recognize it:** A maximum subarray with **one free pass**. "At most one" of something is a small fact about the past, so it becomes a second state.

**Brute force:** For every subarray, keep its sum and its smallest element. Deleting the smallest is the best choice if it is negative and the length is at least 2. O(n^2) time.

**Key idea:** Keep two sums for pieces ending here: `kept` (nothing deleted) and `deleted` (one element already deleted).

```mermaid
flowchart LR
    S(("start")) -->|"take x"| K["kept: nothing deleted"]
    K -->|"take x"| K
    K -->|"delete x"| D["deleted: one element gone"]
    D -->|"take x"| D
```

- `deleted` = the larger of: old `kept` (delete `x` now), or old `deleted + x` (the deletion was earlier).
- `kept` = `max(x, old kept + x)`, which is plain Kadane.

At index 0, `deleted` is impossible, because nothing would remain. Give it a very negative value so that it never wins. You never need to delete the first element of a piece: starting one step later does the same.

**Dry run:**

| i | x | deleted | kept | best |
|---|---|---|---|---|
| 0 | 1 | impossible | 1 | 1 |
| 1 | -2 | max(1, impossible) = 1 | max(-2, -1) = -1 | 1 |
| 2 | 0 | max(-1, 1 + 0) = 1 | max(0, -1) = 0 | 1 |
| 3 | 3 | max(0, 1 + 3) = 4 | max(3, 3) = 3 | 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maximumSum(vector<int>& arr) {
        const int impossible = INT_MIN / 2;  // below every real sum here (at least -10^9), and safe to add one value to
        int kept = arr[0], deleted = impossible, best = arr[0];
        for (int i = 1; i < (int)arr.size(); i++) {
            int x = arr[i];
            deleted = max(kept, deleted + x);  // first, because it needs the OLD kept
            kept = max(x, kept + x);
            best = max({best, kept, deleted});
        }
        return best;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> arr) { return solution.maximumSum(arr); };
    assert(run({1, -2, 0, 3}) == 4);
    assert(run({1, -2, -2, 3}) == 3);       // one deletion cannot remove both
    assert(run({-1, -1, -1, -1}) == -1);    // the result may not be empty
    assert(run({-5}) == -5);
    assert(run({8, -100, 9}) == 17);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time with one pass. O(1) space.

**Edge cases:** one element; all negative; no deletion needed.

**Follow-up:** "At most k deletions?" Keep k + 1 states, one for each number of deletions used. That is O(nk) time and O(k) space. Another way to solve the k = 1 case: store the best sum ending at each index and starting at each index, then join the two sides around each deleted element. Compare that with the plain Kadane answer. This uses the idea of [left and right scans](22-left-and-right-scans.md).

### P7. K-Concatenation Maximum Sum ([LeetCode 1191](https://leetcode.com/problems/k-concatenation-maximum-sum/), Medium)

**Problem:** Write `arr` k times in a row. Find the largest subarray sum of this long array, where the empty subarray (sum 0) is allowed. Return it modulo 1,000,000,007 (the remainder after dividing by that number).

**Example:** `arr = [-2, 4, -1]`, `k = 4` gives `7`.

```text
-2  4 -1 | -2  4 -1 | -2  4 -1 | -2  4 -1
    ^________________________________^
    end of copy 1 (3) + copies 2 and 3 (1 + 1) + start of copy 4 (2) = 7
```

**Pattern:** Kadane

**How to recognize it:** A maximum subarray, but the array is a repetition that is too long to scan. Both the length and `k` can be 100,000, so there may be 10 billion elements. Look for what repeats.

**Brute force:** Run Kadane over all `n * k` elements. O(nk) time, which is too slow here.

**Key idea:** Let `total` be the sum of one copy and `two` be the Kadane answer on two copies. For `k >= 2`:

```text
answer = two + (k - 2) * max(total, 0)
```

**You can reach it.** If `total <= 0`, then `two` itself is a piece of the long array. If `total > 0`, a best piece of two copies crosses from copy 1 into copy 2. A piece that stays inside one copy can be stretched into the other copy: move its end one copy later, or its start one copy earlier. That adds `total`. So take the crossing piece and put `k - 2` full copies in its middle.

**You cannot beat it.** A piece touching at most 2 copies is at most `two`. A piece touching `t >= 3` copies is an end part, then `t - 2` full copies, then a start part. The two parts together fit in two copies, so they are at most `two`. The full copies add at most `(k - 2) * max(total, 0)`.

For `k = 1`, run Kadane on the single copy.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int kConcatenationMaxSum(vector<int>& arr, int k) {
        int n = arr.size();
        long long total = accumulate(arr.begin(), arr.end(), 0LL);
        long long current = 0, best = 0;  // the empty piece is allowed
        for (int i = 0; i < n * min(k, 2); i++) {
            current = max(0LL, current + arr[i % n]);
            best = max(best, current);
        }
        if (k > 2 && total > 0) best += (k - 2) * total;
        return (int)(best % 1000000007);  // only now: a remainder cannot be compared
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> arr, int k) { return solution.kConcatenationMaxSum(arr, k); };
    assert(run({-2, 4, -1}, 4) == 7);
    assert(run({1, 2}, 3) == 9);
    assert(run({1, -2, 1}, 5) == 2);   // total is 0: extra copies add nothing
    assert(run({-1, -2}, 7) == 0);     // take nothing
    assert(run({1, -2, 1}, 1) == 1);   // k = 1 has no crossing piece
    assert(run({3, -10, 3}, 3) == 6);  // negative total
    // The true sum is 10^14.
    assert(run(vector<int>(100000, 10000), 100000) == 999300007);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because at most two copies are scanned. O(1) extra space.

**Edge cases:** `k = 1`; all negative; a sum far beyond `int`.

**Follow-up:** "What if the empty piece is not allowed?" Start Kadane from a real element. The same formula and the same two arguments still hold. For example, if all values are negative, `total` is negative, and `two` is the largest single value.

### P8. Maximum sum rectangle in a 2D matrix (Classic, Hard)

**Problem:** A grid of integers has at least one row and one column. Find the largest sum of a non-empty rectangle made of neighbouring rows and neighbouring columns.

**Example:** the answer for this grid is `8`, from rows 1 to 2 and columns 1 to 2: `4 + 2 + 3 - 1`.

```text
        col0 col1 col2
row0      1   -2   -1
row1     -3    4    2
row2     -1    3   -1
```

**Pattern:** Kadane, Prefix sum

**How to recognize it:** "Largest sum" of a **rectangle** (submatrix), with negative values and no limit. It is maximum subarray with one more dimension.

**Brute force:** There are O(R^2 C^2) rectangles for R rows and C columns. Adding up each one cell by cell gives O(R^3 C^3). With 2D [prefix sums](06-prefix-sums.md) it is O(R^2 C^2).

**Key idea:** Fix the top row and the bottom row. Add up each column between them. A rectangle with these two rows is now a **subarray of the column sums**, so Kadane finds the best one. When the bottom moves down one row, you only add that row to the sums.

```text
rows 1 to 2:      -3    4    2
                  -1    3   -1
column sums:      -4    7    1      best subarray: [7, 1] = 8
```

**Dry run:**

| top | bottom | column sums | Kadane result | best so far |
|---|---|---|---|---|
| 0 | 0 | [1, -2, -1] | 1 | 1 |
| 0 | 1 | [-2, 2, 1] | 3 | 3 |
| 0 | 2 | [-3, 5, 0] | 5 | 5 |
| 1 | 1 | [-3, 4, 2] | 6 | 6 |
| 1 | 2 | [-4, 7, 1] | 8 | 8 |
| 2 | 2 | [-1, 3, -1] | 3 | 8 |

If there are more rows than columns, pair up columns instead. The squared factor then belongs to the shorter side.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// grid must have at least one row and one column.
long long maxSumRectangle(const vector<vector<int>>& grid) {
    int rows = grid.size(), cols = grid[0].size();
    bool flip = rows > cols;  // pair up lines on the shorter side
    int shortSide = flip ? cols : rows;
    int longSide = flip ? rows : cols;
    long long best = LLONG_MIN;
    for (int first = 0; first < shortSide; first++) {
        vector<long long> sums(longSide, 0);  // new first line, so the sums restart
        for (int last = first; last < shortSide; last++) {
            long long current = 0;
            for (int i = 0; i < longSide; i++) {
                sums[i] += flip ? grid[i][last] : grid[last][i];
                current = (i == 0) ? sums[i] : max(sums[i], current + sums[i]);
                best = max(best, current);
            }
        }
    }
    return best;
}

long long bruteForce(const vector<vector<int>>& g) {
    int rows = g.size(), cols = g[0].size();
    long long best = LLONG_MIN;
    for (int r1 = 0; r1 < rows; r1++)
        for (int r2 = r1; r2 < rows; r2++)
            for (int c1 = 0; c1 < cols; c1++)
                for (int c2 = c1; c2 < cols; c2++) {
                    long long sum = 0;
                    for (int r = r1; r <= r2; r++)
                        for (int c = c1; c <= c2; c++) sum += g[r][c];
                    best = max(best, sum);
                }
    return best;
}

int main() {
    assert(maxSumRectangle({{1, -2, -1}, {-3, 4, 2}, {-1, 3, -1}}) == 8);
    assert(maxSumRectangle({{-5}}) == -5);
    assert(maxSumRectangle({{-4, -2}, {-3, -9}}) == -2);  // all negative
    assert(maxSumRectangle({{2}, {-1}, {3}}) == 4);       // taller than wide

    mt19937 rng(2024);
    for (int test = 0; test < 500; test++) {
        int rows = 1 + rng() % 4, cols = 1 + rng() % 4;
        vector<vector<int>> grid(rows, vector<int>(cols));
        for (auto& row : grid)
            for (int& x : row) x = (int)(rng() % 11) - 5;
        assert(maxSumRectangle(grid) == bruteForce(grid));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(min(R, C)^2 * max(R, C)) time: each pair of lines on the short side runs one Kadane along the long side. O(max(R, C)) space for the sums.

**Edge cases:** one cell; one row, which is plain Kadane; all negative.

**Follow-up:** "Return the corners." Track the Kadane start as in section 4, and save the two fixed lines when `best` improves. "The sum must not exceed k." Kadane no longer works. That is Max Sum of Rectangle No Larger Than K (LeetCode 363), covered in [Prefix sums](06-prefix-sums.md).

### P9. Substring With Largest Variance ([LeetCode 2272](https://leetcode.com/problems/substring-with-largest-variance/), Hard)

**Problem:** The variance of a string is the largest count difference between two letters that appear in it (the two may be the same letter, which gives 0). Find the largest variance of any substring of `s`. The string has 1 to 10,000 lowercase English letters.

**Example:** `s = "aababbb"` gives `3`, from `"babbb"`: four `b` and one `a`.

**Pattern:** Kadane, Enumeration

**How to recognize it:** "**Substring**" means one contiguous piece, and you want the **largest** value. The value is a **difference of two letter counts**. Score one letter +1, another -1 and all others 0, and the difference becomes a subarray sum, like the gains in section 5. **Only lowercase letters** means just 26 * 25 = 650 ordered pairs, so you can try them all. The catch is that the -1 letter must be inside the piece. That fact about the past becomes a second state, as in P6.

**Brute force:** Extend a substring from every start and keep 26 counts. After each step, scan them for the largest count and the smallest count above 0. That is O(26 n^2) time: with n = 10,000, about 1.3 billion count checks. This is too slow for a usual time limit.

**Key idea:** Pick two different letters. The `winner` scores +1, the `loser` scores -1, and every other letter scores 0. Find the largest sum of a subarray that **contains at least one loser**. Do this for every pair. The answer is the largest result, but never less than 0. This is right for two reasons:

- A positive score with a loser inside means that the winner is inside too. So it is a real count difference.
- A variance above 0 comes from two letters in the substring, and that pair gets exactly this score.

Plain Kadane is wrong here. On `"aaaa"` with winner `a` and loser `b`, it returns 4, but there is no `b`. So keep two states for pieces that end here:

- `current`: the best score of any piece, where the empty piece (0) is allowed. This is plain Kadane.
- `withLoser`: the best score of a piece that holds at least one loser. At the start no such piece exists, so the code stores a very negative number, as in P6.

A **winner** adds 1 to both states. A very negative `withLoser` still stays far below 0. For a **loser**, the new `withLoser` is the old `current - 1`: take the best piece that ended just before, with or without a loser, and add this one. Then `current` becomes `max(0, current - 1)`. Other letters change nothing.

**Dry run:** the pair with winner `b` and loser `a`. The other pairs do not beat its result.

| i | letter | score | current | withLoser | best |
|---|---|---|---|---|---|
| 0 | a | -1 | 0 | -1 | 0 |
| 1 | a | -1 | 0 | -1 | 0 |
| 2 | b | +1 | 1 | 0 | 0 |
| 3 | a | -1 | 0 | 0 | 0 |
| 4 | b | +1 | 1 | 1 | 1 |
| 5 | b | +1 | 2 | 2 | 2 |
| 6 | b | +1 | 3 | 3 | 3 |

At `i = 2`, `current` is 1 from the piece `"b"`. It has no `a`, so it does not count. `withLoser` is 0, from `"ab"`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int largestVariance(string s) {
        int best = 0;  // a substring of one letter has variance 0
        for (char winner = 'a'; winner <= 'z'; winner++) {
            for (char loser = 'a'; loser <= 'z'; loser++) {
                if (winner == loser) continue;
                int current = 0;              // best score ending here, empty allowed
                int withLoser = INT_MIN / 2;  // impossible until a loser appears
                for (char c : s) {
                    if (c == winner) {
                        current++;
                        withLoser++;
                    } else if (c == loser) {
                        withLoser = current - 1;  // first, because it needs the OLD current
                        current = max(0, current - 1);
                    }
                    best = max(best, withLoser);
                }
            }
        }
        return best;
    }
};

int main() {
    Solution solution;
    assert(solution.largestVariance("aababbb") == 3);
    assert(solution.largestVariance("abcde") == 0);   // every letter appears once
    assert(solution.largestVariance("a") == 0);
    assert(solution.largestVariance("aaaa") == 0);    // no second letter
    assert(solution.largestVariance("baaaa") == 3);   // the loser comes first
    assert(solution.largestVariance("aaaab") == 3);   // the loser comes last
    assert(solution.largestVariance("abbaaa") == 2);  // "baaa", not "aaa"
    assert(solution.largestVariance(string(9999, 'a') + "b") == 9998);
    cout << "All tests passed\n";
}
```

**Complexity:** O(26^2 * n) time, because each of the 650 pairs reads the string once: at most 6.5 million steps. O(1) extra space.

**Edge cases:** only one distinct letter gives 0; all letters different gives 0; the only loser may be at either end of the best piece.

**Follow-up:** "Can you remove one factor of 26?" Yes. A letter changes only the 50 ordered pairs that contain it. Store both states for all pairs, read `s` once, and update just those 50. That is O(26n) time and O(26^2) space.

## Common pitfalls

1. **Starting `best` at 0 when the piece must be non-empty.** On `[-3, -1, -2]` you return 0, but the answer is -1. Start from `nums[0]`.
2. **Returning `current` instead of `best`.** `current` is only the best piece ending at the last index. The winner may end earlier.
3. **Product: using the new `high` to compute `low`.** The line below is wrong, because both new states need both old ones. Save `high * x` and `low * x` first.

   ```text
   high = max({x, high * x, low * x});
   low  = min({x, high * x, low * x});    // high has already changed
   ```

4. **Circular array without the all-negative check.** `total - minSum` becomes 0, an empty piece. Return `maxSum` when it is negative.
5. **One deletion: updating `kept` before `deleted`.** "Delete `x`" then reads a `kept` that already contains `x`. On `[1, -2, 0, 3]` this gives 3 instead of 4.
6. **Overflow.** A sum of many large values, or any product, can pass the `int` range. Use `long long` unless the limits prove that `int` is safe. With a modulus, compare first and take the remainder last.
7. **Adding a length limit to plain Kadane.** On `[1, 4, 4]` with length at most 2, the answer is `[4, 4]`. But `current` holds all three items, and restarting at the last one loses the 8. Use prefix sums with a [monotonic queue](13-monotonic-queue.md).
8. **2D: not resetting the column sums.** They must restart at zero for each new top row.

## Practice list

- [ ] [Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) (LeetCode 121, Easy): keep the lowest price so far.
- [ ] [Maximum Ascending Subarray Sum](https://leetcode.com/problems/maximum-ascending-subarray-sum/) (LeetCode 1800, Easy): extend while the values rise, otherwise start new.
- [ ] [Longest Alternating Subarray](https://leetcode.com/problems/longest-alternating-subarray/) (LeetCode 2765, Easy): when a run breaks, check if the last two items can start a new one.
- [ ] [Find the Substring With Maximum Cost](https://leetcode.com/problems/find-the-substring-with-maximum-cost/) (LeetCode 2606, Medium): turn each character into its value, empty allowed.
- [ ] [Longest Mountain in Array](https://leetcode.com/problems/longest-mountain-in-array/) (LeetCode 845, Medium): two lengths, still climbing or already descending.
- [ ] [Maximum Length of Subarray With Positive Product](https://leetcode.com/problems/maximum-length-of-subarray-with-positive-product/) (LeetCode 1567, Medium): keep the longest positive and negative lengths ending here.
- [ ] [Maximize Total Cost of Alternating Subarrays](https://leetcode.com/problems/maximize-total-cost-of-alternating-subarrays/) (LeetCode 3196, Medium): two states, the sign of the last item was plus or minus.
- [ ] [Maximum Subarray Sum With Length Divisible by K](https://leetcode.com/problems/maximum-subarray-sum-with-length-divisible-by-k/) (LeetCode 3381, Medium): for each remainder of the prefix length divided by k, keep the smallest prefix sum.
- [ ] [Maximum Score Of Spliced Array](https://leetcode.com/problems/maximum-score-of-spliced-array/) (LeetCode 2321, Hard): the gain of swapping index i is the difference of the two values there. Try both directions.

## Interview questions

<details>
<summary><strong>Q1. Why is it safe to throw away a negative running sum?</strong></summary>

Suppose a future piece starts with a part whose sum is negative. If I cut that part off, the rest has a larger sum. So no best subarray needs to begin with it.

</details>

<details>
<summary><strong>Q2. Is Kadane greedy or dynamic programming?</strong></summary>

It is easiest to explain as dynamic programming. The state is the best sum of a subarray ending at index i, and it depends only on the state at i minus 1. I keep one variable instead of an array. The choice "drop a negative past" looks greedy, and the formula for the state proves that it is correct.

</details>

<details>
<summary><strong>Q3. Why does the product version also keep the smallest product?</strong></summary>

Multiplying by a negative number reverses the order. The smallest product before it can become the largest product after it. With only the maximum, I would lose that candidate.

</details>

<details>
<summary><strong>Q4. How do you handle a circular array, and when does the trick fail?</strong></summary>

A wrapped piece is the whole array minus a gap in the middle, so I subtract the smallest subarray sum from the total. I compare that with the normal Kadane answer. If all values are negative, the gap is the whole array and the result would be empty. In that case I return the normal answer.

</details>

<details>
<summary><strong>Q5. The array now changes between questions. What do you do?</strong></summary>

I use a segment tree. Each node stores the total, the best prefix sum, the best suffix sum and the best subarray sum of its range. Two children combine in O(1), where the best subarray is in the left child, in the right child, or is the left suffix plus the right prefix. One update then costs O(log n), and the answer for the whole array is at the root.

</details>
