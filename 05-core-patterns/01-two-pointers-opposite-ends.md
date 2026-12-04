# Two Pointers: Opposite Ends

> **Level:** Beginner · **Priority:** T1 · **Time:** 240 min · **Read first:** [Arrays from zero](../02-arrays-strings-hashing/01-arrays-from-zero.md), [Big-O from zero](../00-start-here/03-big-o-from-zero.md) · **Next:** [Two pointers: same direction](02-two-pointers-same-direction.md)

This chapter teaches how to put one index at each end of an array and move them toward each other. It often turns an O(n^2) search over pairs into one O(n) pass, and interviewers expect you to explain why no answer is lost.

## Quick revision

- Keep two indexes, called **pointers**: `left` starts at the first item, `right` at the last. Each step moves at least one inward.
- The pattern is allowed only if, after looking at both ends, you can **prove** that one end (or both) is finished.
- **Pair sum in a sorted array:** sum too small, move `left`. Sum too big, move `right`. O(n) time, O(1) extra space.
- **Why:** if the sum is too big, `a[right]` is too big even with the smallest partner, so no pair needs it.
- **Closest sum:** the same moves, but save the best sum before each move.
- **Count pairs with sum < target:** if `a[left] + a[right] < target`, add `right - left` and move `left`. Otherwise move `right`.
- **Triple sum:** sort, fix one value with a loop, run the pair search on the rest. O(n^2). For k values, fix k - 2: O(n^(k-1)).
- **Unique answers:** skip a fixed value that equals the one before it. After a hit, skip repeated values too.
- **Palindrome or reverse:** compare or swap the two ends, then move both. No sorting needed.
- **Sorted array with negative values:** the largest square is at one of the two ends. Fill the result from the back.
- **Container With Most Water:** area is `min(h[left], h[right]) * (right - left)`. Move the **shorter** side.
- **Trapping Rain Water:** move the shorter side and keep the highest bar seen on each side.
- **Outward variation:** best `minimum * length` of a subarray containing index `k`: start both pointers at `k` and take in the larger neighbor.
- Sorting costs O(n log n) and destroys the original positions. If you need original indexes, use a hash map or sort (value, index) pairs.
- Use `long long` for sums of 4 large values and for large counts.

## How to recognize it

Ask these three questions. If all three answers are yes, use two pointers from opposite ends.

1. Is the question about **two items** at a time (a pair, the first and last character, two walls), or can it become that after you fix the other items with a loop?
2. Is there a **helpful order**? The input is sorted, or you are allowed to sort it, or the positions themselves matter in a mirrored or width-based way.
3. When you look at the items at `left` and `right`, can you always name an end that is **finished**, and say why nothing is lost?

Question 3 is the real test. Questions 1 and 2 only suggest the idea.

One variation runs the other way: both pointers start at a required index and move apart ([P14](#p14-maximum-score-of-a-good-subarray-leetcode-1793-hard)). The three questions do not cover it, so look for its own row in the table below.

| Words or shape in the problem | What they tell you |
|---|---|
| "sorted array", "two numbers that add up to target" | Pair sum from both ends |
| "constant extra space" with a sorted input | Two pointers instead of a hash map |
| "all unique triplets", "all unique quadruplets" | Sort, fix some values, pair search, skip duplicates |
| "sum closest to target" | Pair search that remembers the best sum |
| "number of triplets with sum smaller than target" | Count a whole block of pairs in one step |
| "how many triplets add up to target" | The same moves, but count the copies |
| "can form a triangle" | Sort, fix the longest side, count pairs |
| "palindrome", "reverse in place" | Compare or swap the two ends and move inward |
| "sorted array", "return the squares (or absolute values) sorted" | The largest remaining item is at an end |
| "each boat carries at most two", "pair people under a limit" | Sort, try the heaviest with the lightest |
| "two lines form a container", "area between two walls" | Start with the widest pair, move the weaker side |
| "elevation map", "trapped water" | Two pointers with a running maximum on each side |
| "subarray must contain index k", score is minimum times length | Start both pointers at `k`, grow toward the larger neighbor |
| "subsequences where min plus max is at most target" | Order does not matter for min and max, so sort |

| Not this pattern if | Use instead | Why |
|---|---|---|
| The array is unsorted and you must return the original indexes of a pair | [Hashing patterns](../02-arrays-strings-hashing/04-hashing-patterns.md) | A hash map does it in one pass, O(n) on average, and keeps positions |
| The answer is a **contiguous** piece: longest, shortest, at most k | [Sliding window: variable size](05-sliding-window-variable.md) | Both indexes move forward, and the items between them are the answer |
| You filter, compact or merge while one index reads and another writes | [Two pointers: same direction](02-two-pointers-same-direction.md) | Nothing starts at the far end |
| You need a pair with a given **difference** in a sorted array | Two pointers that both start at the left ([section 2](#when-elimination-fails)) | From opposite ends you cannot tell which end to drop |
| A subarray sum must equal k and values may be negative | [Prefix sums](06-prefix-sums.md) | The subarray order matters, so you cannot sort |
| You search for **one** value in sorted data | [Binary search basics](../04-sorting-searching/06-binary-search-basics.md) | You can throw away half at each step |
| The chosen group may have **any size** and must reach an exact sum | [0/1 knapsack](../09-dynamic-programming/04-zero-one-knapsack.md) | Fixing all but two values is no longer possible |
| You need the next greater element for each position | [Monotonic stack](12-monotonic-stack.md) | Every position needs its own answer, not one best pair |
| The data is a linked list and you look for a cycle or the middle | [Fast and slow pointers](03-fast-and-slow-pointers.md) | You cannot walk backward from the end of a singly linked list |

## 1. The idea in plain English

Imagine a shop shelf with items sorted by price. You have a gift card, and you must spend it exactly on two items. You put your left hand on the cheapest item and your right hand on the most expensive one.

- If the two together cost **too much**, the expensive item is hopeless. Even with the cheapest partner it is too much. Move your right hand to the next cheaper item.
- If the two together cost **too little**, the cheap item is hopeless. Even with the most expensive partner it is not enough. Move your left hand to the next more expensive item.

Take `a = [1, 3, 4, 6, 8, 11]` and `target = 10`.

| Step | left | right | a[left] + a[right] | Decision |
|---|---|---|---|---|
| 1 | 0 (value 1) | 5 (value 11) | 12 | Too big: drop 11 |
| 2 | 0 (value 1) | 4 (value 8) | 9 | Too small: drop 1 |
| 3 | 1 (value 3) | 4 (value 8) | 11 | Too big: drop 8 |
| 4 | 1 (value 3) | 3 (value 6) | 9 | Too small: drop 3 |
| 5 | 2 (value 4) | 3 (value 6) | 10 | Found |

Six items make 15 pairs. You found the answer after looking at only 5 of them.

## 2. Why it is correct: proof by elimination

**Elimination** means removing choices that cannot be the answer.

Here is every pair of the same array. Rows are the first item of the pair and columns are the second. Each cell names the step of the trace that removed it, and `**` is the answer.

```text
        3    4    6    8   11
  1    s2   s2   s2   s2   s1
  3         s4   s4   s3   s1
  4              **   s3   s1
  6                   s3   s1
  8                        s1
```

Each step removes a **whole row or a whole column**, not one pair. That is where the speed comes from.

### The general argument

The claim to keep true is: **if a valid pair exists, a valid pair still lies inside `left..right`.** A statement that stays true at every step like this is called an **invariant**.

- **At the start** the range is the whole array, so the claim is true.
- **Sum too big** (`a[left] + a[right] > target`). Take any index `i` from `left` to `right - 1`. The array is sorted, so `a[i] >= a[left]`. Therefore `a[i] + a[right] >= a[left] + a[right] > target`. No pair with `a[right]` works, so removing it loses nothing.
- **Sum too small.** Take any index `j` from `left + 1` to `right`. Then `a[j] <= a[right]`, so `a[left] + a[j] < target`. No pair with `a[left]` works.
- **At the end.** If the pointers meet, fewer than two items remain. By the claim, no valid pair existed.

So the method returns a pair **exactly when** one exists: it only returns pairs whose sum it has checked, and it never throws away the last valid one. Each step shrinks the range by one, so there are at most `n - 1` steps.

### When elimination fails

Look for a pair with `a[j] - a[i] = 2` in `[1, 3, 8, 20]`, starting from the two ends. The difference `20 - 1 = 19` is too big. You could make it smaller by moving `left` **or** by moving `right`. Here the answer is `(1, 3)`, so dropping 1 loses it. In `[1, 10, 18, 20]` the ends are the same, but the answer is `(18, 20)`, so dropping 20 loses it. The ends cannot tell you what to drop, so question 3 fails.

For a difference `d > 0`, start with `i = 0` and `j = 1` instead. If `a[j] - a[i] < d`, move `j`: no remaining `i` can make this `a[j]` work. If it is above `d`, move `i`: no later `j` can help this `a[i]`. Stop on a hit, or when `j` passes the end.

## 3. The templates

The pattern has four shapes. **Symmetric:** compare or swap mirror positions (P1). **Largest at an end:** write the larger end into the result (P2). **Pair search:** drop the hopeless end of a sorted range. **Walls:** move the weaker side ([section 5](#5-walls-and-water)). The basic **find** search is the code in [P3](#p3-two-sum-ii---input-array-is-sorted-leetcode-167-medium). The code below holds the other two pair searches: closest and count.

**Closest sum.** If the sum is above the target, every other pair that uses `a[right]` has a sum that is at least as large. So it cannot be closer than the current one. You have already recorded the current one, so drop `a[right]`. The case below the target is the mirror image.

**Count pairs below a target.** Suppose `a[left] + a[right] < target`. Then `a[left]` also works with every item between them, because those items are not larger than `a[right]`.

```text
a = [1, 3, 4, 6, 8, 11], target = 10
     ^           ^
     1 + 8 = 9 < 10, so (1,3), (1,4), (1,6), (1,8) all work: add right - left = 4
```

You counted all pairs of `a[left]`, so drop it. If instead the sum is not below the target, `a[right]` fails with every partner that remains, so drop it and count nothing.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Both functions need `a` sorted in non-decreasing order.

// Returns the pair sum nearest to target. Needs at least 2 items.
long long closestPairSum(const vector<int>& a, long long target) {
    int left = 0, right = (int)a.size() - 1;
    long long best = (long long)a[left] + a[right];
    while (left < right) {
        long long sum = (long long)a[left] + a[right];
        if (llabs(sum - target) < llabs(best - target)) best = sum;
        if (sum < target) left++;
        else if (sum > target) right--;
        else return sum;  // nothing can be closer than an exact hit
    }
    return best;
}

// Counts index pairs i < j with a[i] + a[j] < target.
long long countPairsBelow(const vector<int>& a, long long target) {
    long long count = 0;
    int left = 0, right = (int)a.size() - 1;
    while (left < right) {
        if ((long long)a[left] + a[right] < target) {
            count += right - left;  // a[left] works with every index in (left, right]
            left++;
        } else {
            right--;
        }
    }
    return count;
}

int main() {
    vector<int> a = {1, 3, 4, 6, 8, 11};
    assert(closestPairSum(a, 13) == 12);              // 12 and 14 tie, 12 is met first
    assert(closestPairSum({2, 5}, 100) == 7);         // only one pair
    // below 10: 1 with 3,4,6,8 (4 pairs) and 3 with 4,6 (2 pairs)
    assert(countPairsBelow(a, 10) == 6);
    assert(countPairsBelow({7}, 100) == 0);           // no pair at all
    assert(countPairsBelow({2, 2, 2}, 5) == 3);       // equal values are still separate indexes
    cout << "All tests passed\n";
}
```

Both run in O(n) time and O(1) extra space. If you must sort first, the total is O(n log n).

## 4. Triple sum: fix one, then search pairs

To find three values with sum `target`, walk through the sorted array. Call the current value the **anchor**. Then you need a pair to the right of the anchor with sum `target - anchor`. That is the pair search from section 1.

```text
sorted   -4   -1   -1    0    1    2
          i    L                   R     anchor -4, search a pair with sum 4
               i    L              R     anchor -1, search a pair with sum 1
```

There are n anchors and each pair search is O(n), so the total is O(n^2). For four values, use two nested anchors: O(n^3).

### Skipping duplicates

Many problems ask for **unique** triplets: the same three values must not be listed twice. Sorting puts equal values next to each other, so you can skip them without a set.

1. **Anchor:** if `a[i] == a[i - 1]`, skip `i`. The earlier anchor searched a longer range, so it already found every triplet that starts with this value.
2. **After a hit:** move both pointers. Then move `left` past any value equal to the one you just used. With the same anchor and the same second value, the third value is forced, so it would be the same triplet.

You do not need a second skip loop for `right`. After rule 2, the new `a[left]` is larger. If `a[right]` still has its old value, the sum is now too big, and the normal rule drops it.

Compare with the **previous** value, not the next one. The first copy must be allowed to run, because it may use the second copy as a partner, as in `[-1, -1, 2]`.

Why no triplet is lost: take any valid triplet of values `x <= y <= z`. The first copy of `x` is used as an anchor. All copies of `y` and `z` that it needs are to its right. When the pair search removes a value after a hit, the only partner for that value is the one just recorded.

## 5. Walls and water

In some problems the two ends are **walls** of different heights.

```text
height = [2, 6, 3, 4, 7, 1]          best container: walls at index 1 and index 4
index     0  1  2  3  4  5           water level = min(6, 7) = 6
                                     width       = 4 - 1     = 3
                                     area        = 6 * 3     = 18
```

The shorter wall limits the water level. That gives the rule for both famous problems: **move the shorter side**. The two problems ask different questions.

| | Container With Most Water | Trapping Rain Water |
|---|---|---|
| What counts | Only the two chosen lines. Bars between them are ignored | Every bar is solid. Water sits on top of each one |
| Answer | The largest single rectangle | The total water over all positions |
| What you track | The best area | The highest bar seen from each side, and a running total |
| Solved in | [P10](#p10-container-with-most-water-leetcode-11-medium) | [P13](#p13-trapping-rain-water-leetcode-42-hard) |

## 6. Solved problems

### P1. Valid Palindrome ([LeetCode 125](https://leetcode.com/problems/valid-palindrome/), Easy)

**Problem:** Return true if the string reads the same forward and backward, after you ignore case and every character that is not a letter or a digit. Such a string is a **palindrome**.

**Example:** `s = "A man, a plan, a canal: Panama"` gives `true`, because the cleaned text is `amanaplanacanalpanama`.

**Pattern:** Two pointers: opposite ends

**How to recognize it:** "Reads the same forward and backward" compares position 1 with the last position, position 2 with the one before last, and so on. Those pairs are exactly what two pointers from the ends visit.

**Brute force:** Build a cleaned copy and compare it with its reverse: O(n) time, but O(n) extra space.

**Key idea:** Skip useless characters in place. When both pointers stand on a letter or digit, they must match. Then both are finished.

**Dry run:** on `s = "a,b:A"`.

| left | right | Characters | Action |
|---|---|---|---|
| 0 | 4 | `a`, `A` | Same letter, move both |
| 1 | 3 | `,`, `:` | `,` is skipped, move left |
| 2 | 3 | `b`, `:` | `:` is skipped, move right |
| 2 | 2 | | The pointers met: true |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool isPalindrome(string s) {
        int left = 0, right = (int)s.size() - 1;
        while (left < right) {
            // isalnum and tolower are only safe with unsigned char values
            unsigned char a = s[left], b = s[right];
            if (!isalnum(a)) {
                left++;
            } else if (!isalnum(b)) {
                right--;
            } else {
                if (tolower(a) != tolower(b)) return false;
                left++;
                right--;
            }
        }
        return true;
    }
};

int main() {
    Solution solution;
    assert(solution.isPalindrome("A man, a plan, a canal: Panama"));
    assert(!solution.isPalindrome("race a car"));
    assert(solution.isPalindrome("a,b:A"));
    assert(solution.isPalindrome(" "));    // nothing left after cleaning
    assert(!solution.isPalindrome("0P"));  // digits count, and '0' is not 'P'
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each step moves at least one pointer. O(1) extra space inside the function (LeetCode's signature copies `s`).

**Follow-up:** "What if you may delete at most one character?" At the first mismatch, try skipping the left one or the right one, and check the rest.

### P2. Squares of a Sorted Array ([LeetCode 977](https://leetcode.com/problems/squares-of-a-sorted-array/), Easy)

**Problem:** An array is sorted from small to large (equal values allowed) and may hold negative numbers. Return the squares of its values, also sorted.

**Example:** `nums = [-4, -1, 0, 3, 10]` gives `[0, 1, 9, 16, 100]`.

**Pattern:** Two pointers: opposite ends

**How to recognize it:** The input is sorted, but squaring breaks the order in a predictable way. Large squares come from very negative values (left end) or very positive values (right end).

**Brute force:** Square everything and sort. O(n log n) time. It ignores that the input is already sorted.

**Key idea:** The largest square that remains is always at one of the two ends. So fill the result **from the back**: take the larger end, write it, and move that pointer.

**Dry run:** on `[-4, -1, 0, 3, 10]`.

| left | right | Squares at the ends | Write at index | Result so far |
|---|---|---|---|---|
| 0 | 4 | 16, 100 | 4 | `[_, _, _, _, 100]` |
| 0 | 3 | 16, 9 | 3 | `[_, _, _, 16, 100]` |
| 1 | 3 | 1, 9 | 2 | `[_, _, 9, 16, 100]` |
| 1 | 2 | 1, 0 | 1 | `[_, 1, 9, 16, 100]` |
| 2 | 2 | 0 | 0 | `[0, 1, 9, 16, 100]` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> sortedSquares(vector<int>& nums) {
        int n = (int)nums.size();
        vector<int> result(n);
        int left = 0, right = n - 1;
        for (int write = n - 1; write >= 0; write--) {
            int leftSquare = nums[left] * nums[left];  // |value| <= 10^4, so no overflow
            int rightSquare = nums[right] * nums[right];
            if (leftSquare > rightSquare) {
                result[write] = leftSquare;
                left++;
            } else {
                result[write] = rightSquare;
                right--;
            }
        }
        return result;
    }
};

int main() {
    Solution solution;
    vector<int> a = {-4, -1, 0, 3, 10};
    assert(solution.sortedSquares(a) == vector<int>({0, 1, 9, 16, 100}));
    vector<int> b = {-5, -3, -2};  // all negative: the order flips
    assert(solution.sortedSquares(b) == vector<int>({4, 9, 25}));
    vector<int> c = {-2, 2};       // equal squares
    assert(solution.sortedSquares(c) == vector<int>({4, 4}));
    vector<int> d = {7};  // one element
    assert(solution.sortedSquares(d) == vector<int>({49}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, with one write per step. O(1) extra space besides the result.

### P3. Two Sum II - Input Array Is Sorted ([LeetCode 167](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/), Medium)

**Problem:** In a sorted array, find the two different positions whose values add up to `target`. Return the positions counting from 1. Exactly one answer exists, and you may use only constant extra space.

**Example:** `numbers = [2, 7, 11, 15]`, `target = 9` gives `[1, 2]`, because 2 + 7 = 9.

**Pattern:** Two pointers: opposite ends

**How to recognize it:** "Sorted", "two numbers add up to target" and "constant extra space" together. The space limit rules out the hash map used in the unsorted version, which is [solved here](../00-start-here/05-how-to-solve-any-problem.md).

**Brute force:** Try every pair, O(n^2). A binary search for each partner is O(n log n).

**Key idea:** This is the pair search of [section 1](#1-the-idea-in-plain-english), with the [proof in section 2](#2-why-it-is-correct-proof-by-elimination). Only the output format is new.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> twoSum(vector<int>& numbers, int target) {
        int left = 0, right = (int)numbers.size() - 1;
        while (left < right) {
            int sum = numbers[left] + numbers[right];  // values are at most 1000 in size
            if (sum == target) return {left + 1, right + 1};  // positions start at 1
            if (sum < target) left++;
            else right--;
        }
        return {};  // not reached when an answer exists
    }
};

int main() {
    Solution solution;
    vector<int> a = {2, 7, 11, 15};
    assert(solution.twoSum(a, 9) == vector<int>({1, 2}));
    vector<int> b = {-1, 0};         // smallest possible input
    assert(solution.twoSum(b, -1) == vector<int>({1, 2}));
    vector<int> c = {1, 3, 3, 8};    // the pair is two equal values
    assert(solution.twoSum(c, 6) == vector<int>({2, 3}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each step removes one item. O(1) extra space.

### P4. 3Sum ([LeetCode 15](https://leetcode.com/problems/3sum/), Medium)

**Problem:** Return all unique triplets of values, taken from three different positions, that add up to zero.

**Example:** `nums = [-1, 0, 1, 2, -1, -4]` gives `[[-1, -1, 2], [-1, 0, 1]]`.

**Pattern:** Two pointers: opposite ends

**How to recognize it:** Three values with a fixed sum, the output is values (not positions), and duplicates are forbidden. Because positions do not matter, you may sort.

**Brute force:** Three nested loops and a set to remove repeats: O(n^3 log n) in the worst case.

**Key idea:** Sort. For each anchor, run a pair search for `-anchor` on the items to its right. Skip repeated anchors and repeated second values, as in [section 4](#4-triple-sum-fix-one-then-search-pairs). Once the anchor is positive, all three values are positive, so you can stop.

**Dry run:** the sorted array is `[-4, -1, -1, 0, 1, 2]`.

| Anchor index (value) | left, right (values) | Sum | Action |
|---|---|---|---|
| 0 (-4) | 1, 5 (-1, 2) | -3 | Too small, left++ |
| 0 (-4) | 2, 5 (-1, 2) | -3 | Too small, left++ |
| 0 (-4) | 3, 5 (0, 2) | -2 | Too small, left++ |
| 0 (-4) | 4, 5 (1, 2) | -1 | Too small, left++, search ends |
| 1 (-1) | 2, 5 (-1, 2) | 0 | Record `[-1, -1, 2]`, move both |
| 1 (-1) | 3, 4 (0, 1) | 0 | Record `[-1, 0, 1]`, move both, search ends |
| 2 (-1) | | | Same as the previous anchor, skip |
| 3 (0) | 4, 5 (1, 2) | 3 | Too big, right--, search ends |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<vector<int>> threeSum(vector<int>& nums) {
        sort(nums.begin(), nums.end());
        int n = (int)nums.size();
        vector<vector<int>> result;
        for (int i = 0; i < n - 2; i++) {
            if (nums[i] > 0) break;  // the other two are not smaller, so the sum stays positive
            if (i > 0 && nums[i] == nums[i - 1]) continue;  // this anchor value is done
            int left = i + 1, right = n - 1;
            while (left < right) {
                int sum = nums[i] + nums[left] + nums[right];
                if (sum < 0) {
                    left++;
                } else if (sum > 0) {
                    right--;
                } else {
                    result.push_back({nums[i], nums[left], nums[right]});
                    left++;
                    right--;
                    // the same second value would force the same third value
                    while (left < right && nums[left] == nums[left - 1]) left++;
                }
            }
        }
        return result;
    }
};

int main() {
    Solution solution;
    vector<int> a = {-1, 0, 1, 2, -1, -4};
    assert(solution.threeSum(a) == vector<vector<int>>({{-1, -1, 2}, {-1, 0, 1}}));
    vector<int> b = {0, 0, 0, 0, 0};  // many copies, one answer
    assert(solution.threeSum(b) == vector<vector<int>>({{0, 0, 0}}));
    vector<int> c = {0, 1, 1};
    assert(solution.threeSum(c).empty());
    vector<int> d = {-2, 0, 0, 2, 2};
    assert(solution.threeSum(d) == vector<vector<int>>({{-2, 0, 2}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time: sorting is O(n log n), then n pair searches of O(n) each. Extra space is what the sort uses (usually O(log n)), plus the output.

### P5. 3Sum Closest ([LeetCode 16](https://leetcode.com/problems/3sum-closest/), Medium)

**Problem:** Pick three values from different positions whose sum is as close as possible to `target`. Return that sum.

**Example:** `nums = [-1, 2, 1, -4]`, `target = 1` gives `2`, from `-1 + 2 + 1`.

**Pattern:** Two pointers: opposite ends

**How to recognize it:** It is a triple sum, but "closest" replaces "equal". The answer is a sum, so positions do not matter and you may sort.

**Brute force:** Try all triples: O(n^3).

**Key idea:** Use the anchor loop of 3Sum with the closest-pair moves from [section 3](#3-the-templates). Check the sum against the best one **before** you move.

**Dry run:** the sorted array is `[-4, -1, 1, 2]`, target 1.

| Anchor | left, right (values) | Sum | Distance to 1 | Best | Move |
|---|---|---|---|---|---|
| -4 | -1, 2 | -3 | 4 | -3 | left++ |
| -4 | 1, 2 | -1 | 2 | -1 | left++ |
| -1 | 1, 2 | 2 | 1 | 2 | right-- |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int threeSumClosest(vector<int>& nums, int target) {
        sort(nums.begin(), nums.end());
        int n = (int)nums.size();
        int best = nums[0] + nums[1] + nums[2];  // a real sum, so no fake "infinity" is needed
        for (int i = 0; i < n - 2; i++) {
            int left = i + 1, right = n - 1;
            while (left < right) {
                int sum = nums[i] + nums[left] + nums[right];
                if (abs(sum - target) < abs(best - target)) best = sum;
                if (sum < target) left++;
                else if (sum > target) right--;
                else return sum;  // distance 0 cannot be beaten
            }
        }
        return best;
    }
};

int main() {
    Solution solution;
    vector<int> a = {-1, 2, 1, -4};
    assert(solution.threeSumClosest(a, 1) == 2);
    vector<int> b = {0, 0, 0};
    assert(solution.threeSumClosest(b, 1) == 0);      // only one triple
    vector<int> c = {1, 1, 1, 10};
    assert(solution.threeSumClosest(c, 100) == 12);   // target far above every sum
    vector<int> d = {4, 0, 5, -5, 3, 3, 0, -4, -5};
    assert(solution.threeSumClosest(d, -2) == -2);    // an exact hit exists: -5 + 0 + 3
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time and the sort's extra space (usually O(log n)).

### P6. 3Sum Smaller ([LeetCode 259](https://leetcode.com/problems/3sum-smaller/), Medium, Premium)

**Problem:** Count the index triplets `i < j < k` whose values add up to less than `target`.

**Example:** `nums = [-2, 0, 1, 3]`, `target = 2` gives `2`: the triples `(-2, 0, 1)` and `(-2, 0, 3)`.

**Pattern:** Two pointers: opposite ends

**How to recognize it:** "**Number of** triplets" with a sum **below** a limit. You only need a count, not the positions. Sorting moves items, but each group of three items is still one group with the same sum.

**Brute force:** Check all triples: O(n^3).

**Key idea:** For a fixed anchor, use the block count from [section 3](#3-the-templates). If the sum with `left` and `right` is small enough, every `right` between them also works: add `right - left`. Do **not** skip duplicates, because different positions count separately.

**Dry run:** on the sorted array `[-2, 0, 1, 3]`, target 2.

| Anchor | left, right (values) | Sum | Added | Count | Move |
|---|---|---|---|---|---|
| -2 | 0, 3 | 1 | 2 (pairs with 1 and with 3) | 2 | left++ |
| -2 | 1, 3 | 2 | 0 | 2 | right-- |
| 0 | 1, 3 | 4 | 0 | 2 | right-- |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int threeSumSmaller(vector<int>& nums, int target) {
        sort(nums.begin(), nums.end());
        int n = (int)nums.size();
        int count = 0;  // LeetCode promises the answer is at most 10^9
        for (int i = 0; i < n - 2; i++) {
            int left = i + 1, right = n - 1;
            while (left < right) {
                if (nums[i] + nums[left] + nums[right] < target) {
                    count += right - left;  // every third index in (left, right] works
                    left++;
                } else {
                    right--;  // nums[right] fails even with the smallest partner
                }
            }
        }
        return count;
    }
};

int main() {
    Solution solution;
    vector<int> a = {-2, 0, 1, 3};
    assert(solution.threeSumSmaller(a, 2) == 2);
    vector<int> b;  // empty input
    assert(solution.threeSumSmaller(b, 0) == 0);
    vector<int> c = {1, 1, 1, 1};
    assert(solution.threeSumSmaller(c, 4) == 4);  // all C(4,3) triples have sum 3
    assert(solution.threeSumSmaller(c, 3) == 0);  // "less than" is strict
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time and the sort's extra space (usually O(log n)).

### P7. Valid Triangle Number ([LeetCode 611](https://leetcode.com/problems/valid-triangle-number/), Medium)

**Problem:** Count the choices of three positions whose values can be the side lengths of a triangle. Values are not negative.

**Example:** `nums = [2, 2, 3, 4]` gives `3`: `(2, 3, 4)` twice (once with each 2) and `(2, 2, 3)`.

**Pattern:** Two pointers: opposite ends

**How to recognize it:** "Number of triplets" with a condition that compares a sum of two values with the third. After sorting, it becomes a pair count for each choice of the third.

**Brute force:** Check all triples: O(n^3).

**Key idea:** Sort and name the sides `a <= b <= c`. A triangle needs each pair of sides to add up to more than the third side. Here only `a + b > c` needs a check. If it holds, then `a > c - b >= 0`, so `c + a > c >= b` and `b + c > a` hold too. So fix the **largest** side and count pairs to its left with a sum above it. If `nums[left] + nums[right] > c`, every index from `left` to `right - 1` also works with `right`, so add `right - left` and drop `right`. Otherwise drop `left`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int triangleNumber(vector<int>& nums) {
        sort(nums.begin(), nums.end());
        int count = 0;  // n <= 1000, so the answer fits in int
        for (int k = (int)nums.size() - 1; k >= 2; k--) {
            int left = 0, right = k - 1;
            while (left < right) {
                if (nums[left] + nums[right] > nums[k]) {
                    count += right - left;  // larger first sides also work with nums[right]
                    right--;
                } else {
                    left++;  // nums[left] is too short even with the largest partner
                }
            }
        }
        return count;
    }
};

int main() {
    Solution solution;
    vector<int> a = {2, 2, 3, 4};
    assert(solution.triangleNumber(a) == 3);
    vector<int> b = {4, 2, 3, 4};
    assert(solution.triangleNumber(b) == 4);
    vector<int> c = {1, 1, 2};     // a flat "triangle" does not count
    assert(solution.triangleNumber(c) == 0);
    vector<int> d = {0, 0, 0};     // zero lengths
    assert(solution.triangleNumber(d) == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time and the sort's extra space (usually O(log n)).

### P8. 4Sum ([LeetCode 18](https://leetcode.com/problems/4sum/), Medium)

**Problem:** Return all unique quadruplets of values, from four different positions, that add up to `target`.

**Example:** `nums = [1, 0, -1, 0, -2, 2]`, `target = 0` gives `[[-2, -1, 1, 2], [-2, 0, 0, 2], [-1, 0, 0, 1]]`.

**Pattern:** Two pointers: opposite ends

**How to recognize it:** It is 3Sum with one more value and any target. The small limit (n at most 200) allows O(n^3).

**Brute force:** Four loops plus a set: O(n^4 log n) in the worst case.

**Key idea:** Two nested anchors, then a pair search. Skip a repeated value at **each** anchor level. The inner test is `b > a + 1`, so the first choice of the second anchor always runs. Values can be 10^9, so add them as `long long`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<vector<int>> fourSum(vector<int>& nums, int target) {
        sort(nums.begin(), nums.end());
        int n = (int)nums.size();
        vector<vector<int>> result;
        for (int a = 0; a < n - 3; a++) {
            if (a > 0 && nums[a] == nums[a - 1]) continue;
            for (int b = a + 1; b < n - 2; b++) {
                if (b > a + 1 && nums[b] == nums[b - 1]) continue;
                long long need = (long long)target - nums[a] - nums[b];
                int left = b + 1, right = n - 1;
                while (left < right) {
                    long long sum = (long long)nums[left] + nums[right];
                    if (sum < need) {
                        left++;
                    } else if (sum > need) {
                        right--;
                    } else {
                        result.push_back({nums[a], nums[b], nums[left], nums[right]});
                        left++;
                        right--;
                        while (left < right && nums[left] == nums[left - 1]) left++;
                    }
                }
            }
        }
        return result;
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 0, -1, 0, -2, 2};
    assert(solution.fourSum(a, 0) ==
           vector<vector<int>>({{-2, -1, 1, 2}, {-2, 0, 0, 2}, {-1, 0, 0, 1}}));
    vector<int> b = {2, 2, 2, 2, 2};
    assert(solution.fourSum(b, 8) == vector<vector<int>>({{2, 2, 2, 2}}));
    vector<int> c = {5};  // fewer than four values
    assert(solution.fourSum(c, 5).empty());
    // the real sum is 4 * 10^9; a 32-bit sum could wrap around to this target
    vector<int> d = {1000000000, 1000000000, 1000000000, 1000000000};
    assert(solution.fourSum(d, -294967296).empty());
    vector<int> e = {-5, -4, -3, -2};  // the first value is already above the target
    assert(solution.fourSum(e, -14) == vector<vector<int>>({{-5, -4, -3, -2}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^3) time: O(n^2) anchor pairs, each with an O(n) search. Extra space is what the sort uses, plus the output.

**Follow-up:** "Solve k-sum for any k." Fix one value, recurse with `k - 1`, and use the pair search when `k` is 2. For `k >= 2` the time is O(n^(k-1)) after sorting, and the recursion stack is O(k) deep.

### P9. Boats to Save People ([LeetCode 881](https://leetcode.com/problems/boats-to-save-people/), Medium)

**Problem:** Each boat carries at most two people with a total weight of at most `limit`. Everyone weighs at most `limit`. Return the smallest number of boats.

**Example:** `people = [3, 2, 2, 1]`, `limit = 3` gives `3`: the boats are `(1, 2)`, `(2)` and `(3)`.

**Pattern:** Two pointers: opposite ends

**How to recognize it:** "At most **two** per boat" under a weight limit is a pairing problem. Only weights matter, so sort.

**Brute force:** Try every way to split people into boats. The number of ways grows exponentially.

**Key idea:** Look at the heaviest person. If even the lightest cannot join, the heaviest goes alone. Otherwise put those two together.

Why pairing them is safe: suppose a best plan has heaviest `H` with `X`, and lightest `L` with `Y`, but `H + L <= limit`. Swap so that `H` rides with `L`, and `X` with `Y`. Since `Y <= H`, we get `X + Y <= X + H <= limit`. The number of boats does not grow. If `H` or `L` was alone, the same swap works with one fewer person.

**Dry run:** on the sorted weights `[1, 2, 2, 3]`, limit 3.

| left, right (weights) | Sum | Boat | Boats |
|---|---|---|---|
| 1, 3 | 4 | `(3)` alone | 1 |
| 1, 2 (index 2) | 3 | `(1, 2)` | 2 |
| 2, 2 (same person) | | `(2)` alone | 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int numRescueBoats(vector<int>& people, int limit) {
        sort(people.begin(), people.end());
        int left = 0, right = (int)people.size() - 1, boats = 0;
        while (left <= right) {  // <= because one remaining person still needs a boat
            if (people[left] + people[right] <= limit) left++;  // the lightest joins
            right--;  // the heaviest leaves in this boat in both cases
            boats++;
        }
        return boats;
    }
};

int main() {
    Solution solution;
    vector<int> a = {3, 2, 2, 1};
    assert(solution.numRescueBoats(a, 3) == 3);
    vector<int> b = {3, 5, 3, 4};
    assert(solution.numRescueBoats(b, 5) == 4);  // nobody can share
    vector<int> c = {5};
    assert(solution.numRescueBoats(c, 5) == 1);
    vector<int> d = {1, 1, 1, 1};                // still only two per boat
    assert(solution.numRescueBoats(d, 10) == 2);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for sorting, then O(n). Extra space is what the sort uses (usually O(log n)).

### P10. Container With Most Water ([LeetCode 11](https://leetcode.com/problems/container-with-most-water/), Medium)

**Problem:** `height[i]` is a vertical line at position `i`. Choose two lines. The water between them has area `min(of the two heights) * distance`. Return the largest area.

**Example:** `height = [2, 6, 3, 4, 7, 1]` gives `18`, from the lines 6 and 7: `6 * 3`.

**Pattern:** Two pointers: opposite ends

**How to recognize it:** You choose **two** positions, and the score uses their distance and the **smaller** of the two values. Do not sort the heights, because the distance depends on the original positions.

**Brute force:** Try every pair: O(n^2).

**Key idea:** Start with the widest pair and move the **shorter** line. Say `height[left] <= height[right]`. Any other container that uses `left` is narrower, and its water level is still at most `height[left]`. So it cannot beat the current one, and `left` is finished. If the heights are equal, either one may be dropped for the same reason.

**Dry run:** on `[2, 6, 3, 4, 7, 1]`.

| left, right (heights) | Width | Area | Best | Move |
|---|---|---|---|---|
| 2, 1 | 5 | 5 | 5 | right-- |
| 2, 7 | 4 | 8 | 8 | left++ |
| 6, 7 | 3 | 18 | 18 | left++ |
| 3, 7 | 2 | 6 | 18 | left++ |
| 4, 7 | 1 | 4 | 18 | left++, stop |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxArea(vector<int>& height) {
        int left = 0, right = (int)height.size() - 1, best = 0;
        while (left < right) {
            int area = min(height[left], height[right]) * (right - left);  // at most about 10^9
            best = max(best, area);
            // the shorter line cannot do better with any narrower partner
            if (height[left] < height[right]) left++;
            else right--;
        }
        return best;
    }
};

int main() {
    Solution solution;
    vector<int> a = {2, 6, 3, 4, 7, 1};
    assert(solution.maxArea(a) == 18);
    vector<int> b = {1, 8, 6, 2, 5, 4, 8, 3, 7};
    assert(solution.maxArea(b) == 49);
    vector<int> c = {0, 0};
    assert(solution.maxArea(c) == 0);
    vector<int> d = {4, 1, 1, 4};       // equal ends
    assert(solution.maxArea(d) == 12);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each step drops one line. O(1) extra space.

### P11. Number of Subsequences That Satisfy the Given Sum Condition ([LeetCode 1498](https://leetcode.com/problems/number-of-subsequences-that-satisfy-the-given-sum-condition/), Medium)

**Problem:** A subsequence keeps some elements in their original order. Count the non-empty subsequences whose smallest plus largest value is at most `target`. Return the count modulo 10^9 + 7 (the remainder after dividing by it).

**Example:** `nums = [3, 3, 6, 8]`, `target = 10` gives `6`: `[3]`, `[3]`, `[3, 3]`, `[3, 6]`, `[3, 6]` and `[3, 3, 6]`.

**Pattern:** Two pointers: opposite ends

**How to recognize it:** "Subsequence" suggests that order matters, but the condition uses only the **minimum and maximum**. Order cannot change those. So sorting keeps the count the same.

**Brute force:** Build all 2^n - 1 subsequences. Far too slow for n = 10^5.

**Key idea:** After sorting, let `left` be the first chosen position, which holds the minimum. If `nums[left] + nums[right] <= target`, each of the `right - left` later items up to `right` may be taken or not: `2^(right - left)` subsequences. Items after `right` were already dropped as too large, so `left` is finished. Otherwise `nums[right]` is too large for any remaining minimum.

**Dry run:** on `[3, 3, 6, 8]`, target 10.

| left, right (values) | Sum | Added | Total | Move |
|---|---|---|---|---|
| 3, 8 | 11 | 0 | 0 | right-- |
| 3, 6 (index 0, 2) | 9 | 2^2 = 4 | 4 | left++ |
| 3, 6 (index 1, 2) | 9 | 2^1 = 2 | 6 | left++ |
| 6, 6 | 12 | 0 | 6 | right--, stop |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int numSubseq(vector<int>& nums, int target) {
        const int MOD = 1000000007;
        sort(nums.begin(), nums.end());
        int n = (int)nums.size();
        vector<int> power(n, 1);  // power[i] = 2^i mod MOD
        for (int i = 1; i < n; i++) power[i] = (int)(power[i - 1] * 2LL % MOD);

        int left = 0, right = n - 1, total = 0;
        while (left <= right) {  // left == right is the one-element subsequence
            if (nums[left] + nums[right] <= target) {
                total = (total + power[right - left]) % MOD;
                left++;
            } else {
                right--;
            }
        }
        return total;
    }
};

int main() {
    Solution solution;
    vector<int> a = {3, 3, 6, 8};
    assert(solution.numSubseq(a, 10) == 6);
    vector<int> b = {7, 6, 3, 5};     // unsorted input
    assert(solution.numSubseq(b, 9) == 4);
    vector<int> c = {5};              // 5 + 5 is above the target
    assert(solution.numSubseq(c, 9) == 0);
    vector<int> d(40, 1);             // 2^40 - 1, reduced
    assert(solution.numSubseq(d, 2) == 511620082);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for sorting, then O(n). O(n) space for the powers.

### P12. 3Sum With Multiplicity ([LeetCode 923](https://leetcode.com/problems/3sum-with-multiplicity/), Medium)

**Problem:** Count the index triplets `i < j < k` with `arr[i] + arr[j] + arr[k] == target`, modulo 10^9 + 7. There are up to 3000 values, each from 0 to 100.

**Example:** `arr = [1, 1, 2, 2, 2, 2]`, `target = 5` gives `12`: one of the two 1s (2 ways) with two of the four 2s (6 ways).

**Pattern:** Two pointers: opposite ends

**How to recognize it:** It looks like 3Sum, but it asks "**how many** index triplets". So you must not skip duplicates. You must **count** them. Which three indexes you pick matters, not their order, so sorting is safe.

**Brute force:** Three loops: O(n^3), too slow for n = 3000.

**Key idea:** On an exact hit there are two cases.

- `arr[left] != arr[right]`: count the copies of each value, `x` and `y`. Add `x * y` and jump over both blocks.
- `arr[left] == arr[right]`: the whole range holds one value. Any two of its `m` items work: add `m * (m - 1) / 2` and stop.

**Dry run:** on `[1, 1, 2, 2, 2, 2]`, target 5.

| Anchor index (value) | Pair needed | What the search finds | Added | Total |
|---|---|---|---|---|
| 0 (1) | 4 | 1 + 2 is small, then a block of four 2s | 6 | 6 |
| 1 (1) | 4 | a block of four 2s | 6 | 12 |
| 2 and 3 (2) | 3 | 2 + 2 is too big until the pointers meet | 0 | 12 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int threeSumMulti(vector<int>& arr, int target) {
        sort(arr.begin(), arr.end());
        int n = (int)arr.size();
        long long count = 0;  // C(3000, 3) is about 4.5 * 10^9, too big for int
        for (int i = 0; i < n - 2; i++) {
            int need = target - arr[i];
            int left = i + 1, right = n - 1;
            while (left < right) {
                int sum = arr[left] + arr[right];
                if (sum < need) {
                    left++;
                } else if (sum > need) {
                    right--;
                } else if (arr[left] == arr[right]) {
                    long long m = right - left + 1;
                    count += m * (m - 1) / 2;
                    break;
                } else {
                    int low = arr[left], high = arr[right];
                    long long x = 0, y = 0;  // the values differ, so the blocks cannot overlap
                    while (arr[left] == low) { left++; x++; }
                    while (arr[right] == high) { right--; y++; }
                    count += x * y;
                }
            }
        }
        return (int)(count % 1000000007);
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 1, 2, 2, 2, 2};
    assert(solution.threeSumMulti(a, 5) == 12);
    vector<int> b = {1, 1, 2, 2, 3, 3, 4, 4, 5, 5};
    assert(solution.threeSumMulti(b, 8) == 20);
    vector<int> c = {0, 0, 0};
    assert(solution.threeSumMulti(c, 1) == 0);
    vector<int> d(3000, 0);  // C(3000, 3) = 4495501000, then the modulus
    assert(solution.threeSumMulti(d, 0) == 495500972);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time, because for each anchor the two pointers only move toward each other. Extra space is what the sort uses.

**Follow-up:** "Can you use the limit of 0 to 100 on the values?" Count each value, loop over pairs of values and compute the third. With `V` possible values this is O(n + V^2). Equal values need their own formulas.

### P13. Trapping Rain Water ([LeetCode 42](https://leetcode.com/problems/trapping-rain-water/), Hard)

**Problem:** `height[i]` is the height of a bar of width 1. After rain, how many units of water stay between the bars?

**Example:** `height = [3, 0, 1, 4, 2, 0, 2]` gives `7`.

```text
index    0  1  2  3  4  5  6          # = bar, w = water
  4               #
  3      #  w  w  #
  2      #  w  w  #  #  w  #
  1      #  w  #  #  #  w  #
```

**Pattern:** Two pointers: opposite ends

**How to recognize it:** "Elevation map" and "trapped water". The water at a position depends on the tallest bar on its left **and** on its right, so information must come from both ends.

**Brute force:** The water above bar `i` is `min(tallest in 0..i, tallest in i..n-1) - height[i]`. Scanning both sides for every bar is O(n^2). Storing both maximums in arrays is O(n) time and O(n) space ([left and right scans](22-left-and-right-scans.md)).

**Key idea:** Handle the lower of `height[left]` and `height[right]`, and keep a running maximum on each side. When `height[left] < height[right]`, `leftMax` (the tallest bar from the start through `left`) alone decides the water above `left`.

Why: each bar already passed on the left was lower than the right-side bar it was compared with, and so is `height[left]` now. All those right-side bars are to the right of `left`. So the tallest bar on the left side is not above the tallest on the right side, and the `min` is `leftMax`. The other side works the same way, with "not higher" in place of "lower".

**Dry run:** on `[3, 0, 1, 4, 2, 0, 2]`.

| left, right (heights) | Side handled | leftMax | rightMax | Added | Water |
|---|---|---|---|---|---|
| 3, 2 (index 0, 6) | right | 0 | 2 | 0 | 0 |
| 3, 0 (index 0, 5) | right | 0 | 2 | 2 | 2 |
| 3, 2 (index 0, 4) | right | 0 | 2 | 0 | 2 |
| 3, 4 (index 0, 3) | left | 3 | 2 | 0 | 2 |
| 0, 4 (index 1, 3) | left | 3 | 2 | 3 | 5 |
| 1, 4 (index 2, 3) | left | 3 | 2 | 2 | 7 |

The pointers meet at index 3. A bar is dropped only when the bar at the other end is at least as high. So the last bar is a tallest one and holds no water.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int trap(vector<int>& height) {
        int left = 0, right = (int)height.size() - 1;
        int leftMax = 0, rightMax = 0;
        int water = 0;  // below 2 * 10^4 bars * 10^5 height = 2 * 10^9, so int is enough
        while (left < right) {
            if (height[left] < height[right]) {
                leftMax = max(leftMax, height[left]);
                water += leftMax - height[left];  // a higher wall exists on the right
                left++;
            } else {
                rightMax = max(rightMax, height[right]);
                water += rightMax - height[right];
                right--;
            }
        }
        return water;
    }
};

int main() {
    Solution solution;
    vector<int> a = {3, 0, 1, 4, 2, 0, 2};
    assert(solution.trap(a) == 7);
    vector<int> b = {0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1};
    assert(solution.trap(b) == 6);
    vector<int> c = {1, 2, 3};  // a slope holds nothing
    assert(solution.trap(c) == 0);
    vector<int> d = {2, 0, 2};  // equal walls
    assert(solution.trap(d) == 2);
    vector<int> e = {5};
    assert(solution.trap(e) == 0);  // one bar
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each step finishes one bar. O(1) extra space.

**Follow-up:** "Can a stack solve it?" Yes, a [monotonic stack](12-monotonic-stack.md) can add the water in horizontal layers, in O(n) time and O(n) space.

### P14. Maximum Score of a Good Subarray ([LeetCode 1793](https://leetcode.com/problems/maximum-score-of-a-good-subarray/), Hard)

**Problem:** You get an array `nums` of up to 10^5 values, each from 1 to 2 * 10^4, and an index `k` (counting from 0). A **subarray** is a part of the array with no gaps. It is **good** if it contains index `k`. Its **score** is its smallest value times its length. Return the largest score of a good subarray.

**Example:** `nums = [2, 6, 5, 7, 4, 1]`, `k = 3` gives `16`. The best good subarray is `[6, 5, 7, 4]`: smallest value 4, length 4.

**Pattern:** Two pointers: opposite ends

**How to recognize it:** Every candidate must contain index `k`, so both pointers can start there and move apart. The score is a **smallest value times a length**, close to the area in [P10](#p10-container-with-most-water-leetcode-11-medium). The subarray must stay in one piece, so you cannot sort. With n = 10^5, checking every good subarray is too slow.

**Brute force:** Try every start from `k` down to 0 and every end from `k` to `n - 1`, keeping the minimum as you extend. That is O(n^2) time in the worst case (`k` in the middle) and O(1) extra space.

**Key idea:** Start with `left = right = k`, and call the range `left..right` the **window**. Its neighbors are the values just outside it, at `left - 1` and `right + 1`. At each step, take in the **larger** neighbor, because it lowers the minimum the least. Then score the new window. This is the elimination idea of P10 turned around: start narrow and grow toward the stronger side.

Why the best answer is not missed: let a best good subarray have minimum `h`. Take the longest piece around `k` in which every value is at least `h`, and call it the **block**. It contains that best subarray.

- The window starts inside the block, because `nums[k] >= h`.
- While the window is smaller than the block, some neighbor of the window lies in the block, so it is at least `h`.
- A neighbor outside the block that touches the window is below `h`, or the block would be longer. So the larger neighbor is always in the block.

Therefore the window grows until it equals the block exactly. There it scores at least `h` times the block length, which is not less than the best score.

**Dry run:** on `[2, 6, 5, 7, 4, 1]`, `k = 3`. "Outside" shows the two neighbors before the move. A dash means there is none.

| Step | Outside (left, right) | Window `left..right` | Minimum | Length | Score | Best |
|---|---|---|---|---|---|---|
| start | | 3..3 `[7]` | 7 | 1 | 7 | 7 |
| 1 | 5, 4 | 2..3 `[5, 7]` | 5 | 2 | 10 | 10 |
| 2 | 6, 4 | 1..3 `[6, 5, 7]` | 5 | 3 | 15 | 15 |
| 3 | 2, 4 | 1..4 `[6, 5, 7, 4]` | 4 | 4 | 16 | 16 |
| 4 | 2, 1 | 0..4 `[2, 6, 5, 7, 4]` | 2 | 5 | 10 | 16 |
| 5 | -, 1 | 0..5 `[2, 6, 5, 7, 4, 1]` | 1 | 6 | 6 | 16 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maximumScore(vector<int>& nums, int k) {
        int n = (int)nums.size();
        int left = k, right = k;
        int low = nums[k];  // smallest value inside left..right
        int best = low;     // the window of length 1
        while (left > 0 || right < n - 1) {
            // 0 means "no neighbor": every real value is at least 1
            int before = left > 0 ? nums[left - 1] : 0;
            int after = right < n - 1 ? nums[right + 1] : 0;
            if (before > after) {
                left--;
                low = min(low, before);
            } else {
                right++;
                low = min(low, after);
            }
            best = max(best, low * (right - left + 1));  // at most 2 * 10^9, fits in int
        }
        return best;
    }
};

int main() {
    Solution solution;
    vector<int> a = {2, 6, 5, 7, 4, 1};
    assert(solution.maximumScore(a, 3) == 16);
    vector<int> b = {7};  // one element
    assert(solution.maximumScore(b, 0) == 7);
    vector<int> c = {6, 2, 6, 6, 6, 6};  // the score drops to 4, later reaches 2 * 6
    assert(solution.maximumScore(c, 0) == 12);
    vector<int> d = {1, 100, 1};         // staying at k is best
    assert(solution.maximumScore(d, 1) == 100);
    vector<int> e(100000, 20000);        // the largest possible answer
    assert(solution.maximumScore(e, 99999) == 2000000000);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each step adds one new index to the window. O(1) extra space.

**Edge cases:** `k = 0` or `k = n - 1` (only one side can grow), one element, and equal neighbors (either side is safe). Do not stop when the score drops, because a longer window can recover.

**Follow-up:** "What if the subarray does not have to contain `k`?" That is [Largest Rectangle in Histogram](12-monotonic-stack.md): each value is a bar of width 1. With no fixed starting point, use a monotonic stack, in O(n) time and O(n) space.

## Common pitfalls

1. **Sorting when positions matter.** After `sort`, indexes are new. If the answer is original positions, use a hash map or sort (value, index) pairs.
2. **Using one item twice.** `while (left <= right)` in a pair search allows `a[left] + a[left]`. Use `<` for pairs. Use `<=` only when a single item is a valid choice, as in P9 and P11.
3. **Moving without a proof.** In Container With Most Water, moving the taller line loses answers. For every move, say which item is finished and why.
4. **Skipping duplicates the wrong way.** `if (nums[i] == nums[i + 1]) continue;` loses `[-1, -1, 2]`. Compare with the previous value: `i > 0 && nums[i] == nums[i - 1]`.
5. **Overflow.** `nums[a] + nums[b] + nums[c] + nums[d]` overflows `int` when values reach 10^9. Cast the first value to `long long`.
6. **Counting too little.** One successful check often proves `right - left` pairs, so adding 1 is wrong. Skipping copies as in 3Sum is also wrong when you count indexes (P6, P7, P12).
7. **Wrong early exit.** `if (nums[a] > target) break;` fails with negative values: in `[-5, -4, -3, -2]` with target -14, the first value is above the target, yet the answer uses it. The safe test compares the **smallest possible sum** (the four smallest remaining values) with the target.

## Practice list

- [ ] [Valid Palindrome II](https://leetcode.com/problems/valid-palindrome-ii/) (LeetCode 680, Easy): at the first mismatch, try dropping either end.
- [ ] [Count Pairs Whose Sum is Less than Target](https://leetcode.com/problems/count-pairs-whose-sum-is-less-than-target/) (LeetCode 2824, Easy): the block count from section 3.
- [ ] [Sum of Square Numbers](https://leetcode.com/problems/sum-of-square-numbers/) (LeetCode 633, Medium): pointers at 0 and at the integer square root.
- [ ] [Minimize Maximum Pair Sum in Array](https://leetcode.com/problems/minimize-maximum-pair-sum-in-array/) (LeetCode 1877, Medium): sort and pair the smallest with the largest.
- [ ] [Minimum Length of String After Deleting Similar Ends](https://leetcode.com/problems/minimum-length-of-string-after-deleting-similar-ends/) (LeetCode 1750, Medium): remove whole blocks of the shared end letter.
- [ ] [Bag of Tokens](https://leetcode.com/problems/bag-of-tokens/) (LeetCode 948, Medium): buy score with the cheapest token, sell it for the most power.
- [ ] [Count the Number of Fair Pairs](https://leetcode.com/problems/count-the-number-of-fair-pairs/) (LeetCode 2563, Medium): count pairs up to the upper limit, subtract those below the lower one.
- [ ] [Advantage Shuffle](https://leetcode.com/problems/advantage-shuffle/) (LeetCode 870, Medium): beat the largest opponent only if your largest can; otherwise spend your smallest.

## Interview questions

<details>
<summary><strong>Q1. The sum is too small and you move the left pointer. How do you know you lose no answer?</strong></summary>

The right pointer holds the largest value that is still possible. If `a[left]` plus that value is below the target, `a[left]` plus any other remaining value is also below it. So `a[left]` is in no valid pair, and I can drop it.

</details>

<details>
<summary><strong>Q2. For Two Sum, when do you use a hash map and when two pointers?</strong></summary>

For an unsorted array where I must return positions, I use a hash map: O(n) time on average and O(n) space. For a sorted array, two pointers give O(n) time and O(1) space. If the array is unsorted and only values matter, sorting plus two pointers costs O(n log n) and saves the map.

</details>

<details>
<summary><strong>Q3. How does 3Sum avoid duplicate triplets without a set?</strong></summary>

Sorting puts equal values together. I skip repeated anchors, and after a hit I move past repeated second values. The first two values fix the third, so no triplet appears twice.

</details>

<details>
<summary><strong>Q4. Can 3Sum be solved faster than O(n^2)?</strong></summary>

Not if I must list the triplets, because there can be on the order of n^2 different ones, for example when the array holds every integer from -m to m. For the yes or no version with arbitrary integers, no O(n^(2 - c)) algorithm with a constant `c > 0` is known.

</details>

<details>
<summary><strong>Q5. In Trapping Rain Water, how can you settle a bar without knowing the tallest bar on its other side?</strong></summary>

I do not need its exact value. I only need to know that it is at least as tall as the maximum on this side, because the water level is the smaller of the two. Handling the lower end guarantees that.

</details>
