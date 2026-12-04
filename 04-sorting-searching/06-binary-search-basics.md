# Binary Search Basics

> **Level:** Beginner · **Priority:** T1 · **Time:** 300 min · **Read first:** [Big-O from zero](../00-start-here/03-big-o-from-zero.md), [Arrays from zero](../02-arrays-strings-hashing/01-arrays-from-zero.md) · **Next:** [Binary search on the answer](07-binary-search-on-answer.md)

Binary search finds a place in a large range by throwing away half of the range with each check. It needs about 30 checks for a billion items. Interviewers ask it often, because the idea is easy and the small details are easy to get wrong.

## Quick revision

- **Binary search** keeps a range that can still hold the answer. It looks at the middle and drops one side.
- It does not really need sorted data. It needs a check at `mid` that tells you which side is safe to drop.
- **Invariant:** a fact that is true before the loop and after every step, such as "if the target exists, it is inside `[low, high]`".
- **Exact search:** `low = 0`, `high = n - 1`, `while (low <= high)`, then `mid + 1` or `mid - 1`.
- **Lower bound** (first index with `a[i] >= x`): `low = 0`, `high = n`, `while (low < high)`. If `a[mid] < x`, `low = mid + 1`, else `high = mid`.
- **Upper bound** (first index with `a[i] > x`): the same code with `<=` in place of `<`.
- Count of `x` = upper bound minus lower bound.
- **First true:** when a test reads `false false true true`, lower bound finds the first `true`.
- **Last true:** if you write `low = mid`, round `mid` up: `mid = low + (high - low + 1) / 2`.
- Write `mid = low + (high - low) / 2`, because `low + high` can overflow.
- C++: `lower_bound` and `upper_bound` return an iterator. Subtract `begin()` to get the index.
- **Rotated array:** at least one half around `mid` is sorted. If `a[low] <= a[mid]`, the left half is sorted (distinct values).
- **Rotated array with duplicates:** the ends may tell you nothing. Shrink by one. The worst case is O(n).
- **Peak:** if `a[mid] < a[mid + 1]`, a peak exists to the right of `mid`.
- **Two sorted arrays:** binary search how many items the first array gives to the left part. O(log(min(m, n))).

## How to recognize it

Ask these three questions. If all three answers are yes, use binary search.

1. Is the answer a **position or a value inside a known range**?
2. Can you **check one point** `mid` of that range fast?
3. Does that one check tell you for sure that **one whole side of `mid` can be dropped**?

Question 3 is the real test. Sorted data is the most common reason for a yes, but not the only one.

| Words in the problem | What they tell you |
|---|---|
| "sorted in ascending order", "non-decreasing" | Order lets one check drop half. Think of binary search first |
| "must run in O(log n)" | You cannot read every item, so you must drop half each step |
| "find the target, or -1" in sorted data | Exact search |
| "where it would be inserted" | Lower bound |
| "smallest item greater than x" | Upper bound |
| "first and last position", "how many times x appears" | Lower bound and upper bound |
| "first bad version", "first day when" and the state never goes back | First true |
| "largest k such that k * k <= x" | Last true |
| "I picked a number, you get higher or lower" | Exact search with a three-way reply |
| "sorted array rotated at an unknown point" | One half is always sorted |
| "mountain array", "find a peak element" | Follow the rising slope |
| "every element appears twice except one", sorted, O(log n) | Pairs start at even indexes before the single item, and at odd indexes after it |
| "k closest elements to x" in a sorted array | The answer is one block. Search for where it starts |
| "two sorted arrays", "median", "k-th smallest" | Search for the cut between left part and right part |
| "many queries" on data that never changes | Sort once, then binary search each query |

Choose the template by what you want back:

| You want | Use |
|---|---|
| Any index where `a[i] == x`, or -1 | Exact search |
| First index with `a[i] >= x` | Lower bound |
| First index with `a[i] > x` | Upper bound |
| Last index with `a[i] < x` | Lower bound minus 1 (-1 means none) |
| Last index with `a[i] <= x` | Upper bound minus 1 (-1 means none) |
| First value where a test becomes true | First true |
| Last value where a test is still true | Last true |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Unsorted array, one lookup | A plain scan, or a [hash map](../02-arrays-strings-hashing/04-hashing-patterns.md) for many lookups | One check at `mid` says nothing about the sides. Sorting first costs more than one scan. |
| Sorted array, **two** items with a given sum | [Two pointers from both ends](../05-core-patterns/01-two-pointers-opposite-ends.md) | Two pointers cost O(n). A binary search for each item costs O(n log n). |
| "minimum speed / capacity / days so that the job fits" | [Binary search on the answer](07-binary-search-on-answer.md) | The same loop, but you must design the test yourself. |
| k-th largest in an **unsorted** array | [Quickselect](03-quick-sort-and-quickselect.md) or a [heap](../05-core-patterns/14-top-k-and-heaps.md) | There is no order to use yet. |
| Items are inserted and removed between searches | A [balanced search tree](../07-trees/06-bst-from-zero.md), such as `std::set` | Inserting into a sorted array costs O(n). |
| A sorted **linked list** | A scan, or a [skip list](../12-advanced-data-structures/08-skip-list.md) | You cannot jump to the middle in O(1). |
| Find the highest point of a curve that rises and then falls, defined by a formula | [Ternary search](08-other-searches.md) or binary search on the slope | The values are not sorted. But the slope changes sign only once. |
| The size of the array is unknown | [Exponential search](08-other-searches.md) | First double a bound, then binary search inside it. |

## 1. The idea in plain English

Your friend picks a number from 1 to 100. After each guess, your friend says "higher", "lower" or "correct".

You could guess 1, 2, 3 and so on. That can take 100 guesses. A better plan is to guess the **middle**. If the answer is "higher", every number up to your guess is gone. Half of the numbers disappear at once.

Say the secret number is 73. `low` and `high` are the smallest and largest numbers that are still possible.

| Guess | low | high | mid | Reply | What you learn |
|---|---|---|---|---|---|
| 1 | 1 | 100 | 50 | higher | 1 to 50 are gone |
| 2 | 51 | 100 | 75 | lower | 75 to 100 are gone |
| 3 | 51 | 74 | 62 | higher | 51 to 62 are gone |
| 4 | 63 | 74 | 68 | higher | 63 to 68 are gone |
| 5 | 69 | 74 | 71 | higher | 69 to 71 are gone |
| 6 | 72 | 74 | 73 | correct | done |

No secret from 1 to 100 needs more than 7 guesses. After a wrong guess, at most half of the candidates remain: 100, 50, 25, 12, 6, 3, 1. In general, n candidates need at most about `log2(n) + 1` checks. That is **O(log n)**.

| Items | Checks in the worst case: scan | Checks in the worst case: binary search |
|---|---|---|
| 100 | 100 | 7 |
| 1,000,000 | 1,000,000 | 20 |
| 1,000,000,000 | 1,000,000,000 | 30 |

## 2. The invariant

An **invariant** is a fact that stays true during the whole loop. In the game, the invariant is: "the secret number is between `low` and `high`".

Every binary search is correct for the same three reasons. Say them out loud in an interview.

1. **Start:** the first range holds the answer, so the invariant is true.
2. **Step:** you only drop numbers that cannot be the answer, so the invariant stays true.
3. **End:** the range gets smaller in every step. When it is empty or has one candidate, you know the answer.

### The most useful picture

Many problems turn into a row of yes or no answers that changes **only once**:

```text
index:      0      1      2      3      4      5      6
a:          1      3      4      6      9      9     12
a[i] >= 6?  no     no     no     yes    yes    yes    yes
                                 ^
                                 first yes
```

If `mid` says "yes", the first yes is at `mid` or to its left. If `mid` says "no", it is to the right. So binary search finds the border between "no" and "yes". A test that flips at most once like this is called **monotonic** (it may also be all "no" or all "yes").

## 3. The three templates

Learn these three well. Most index problems in this chapter are one of them with a different test.

### Template 1: find an exact value

The range is **closed**: both `low` and `high` can still be the answer. The invariant is "if the target is in the array, its index is in `[low, high]`". If `a[mid]` is too small, then `mid` and everything left of it is too small, so `low = mid + 1`. If it is too big, `high = mid - 1`. When `low > high`, the range is empty and the target is not there. [P1](#p1-binary-search-leetcode-704-easy) traces it.

### Template 2: lower bound

The **lower bound** of `x` is the first index with `a[i] >= x`. If every value is smaller than `x`, the answer is `n`, one past the end. So the range starts as `low = 0`, `high = n`.

The invariant has two halves:

```text
everything left of low is < x          everything from high on is >= x

[ < x  < x  < x |  ?    ?    ?    ?  | >= x  >= x ]
                   ^                   ^
                   low                 high
```

The unknown part is `[low, high)`: `low` is in it, `high` is not. When `low == high`, nothing is unknown, and `low` is the border.

Trace `lowerBound` on `a = [1, 3, 3, 3, 5, 7]` with `x = 3`:

| Step | low | high | mid | a[mid] | a[mid] < 3? | Change |
|---|---|---|---|---|---|---|
| 1 | 0 | 6 | 3 | 3 | no | high = 3 |
| 2 | 0 | 3 | 1 | 3 | no | high = 1 |
| 3 | 0 | 1 | 0 | 1 | yes | low = 1 |

Now `low == high == 1`. The first `3` is at index 1. Notice that the search did not stop when it saw a `3`. It kept going left, because an earlier `3` might exist.

### Template 3: upper bound

The **upper bound** of `x` is the first index with `a[i] > x`. Only one character changes: `<` becomes `<=`.

| Step | low | high | mid | a[mid] | a[mid] <= 3? | Change |
|---|---|---|---|---|---|---|
| 1 | 0 | 6 | 3 | 3 | yes | low = 4 |
| 2 | 4 | 6 | 5 | 7 | no | high = 5 |
| 3 | 4 | 5 | 4 | 5 | no | high = 4 |

The upper bound is 4. So the `3`s fill the indexes 1, 2 and 3, and there are `4 - 1 = 3` of them.

### All three in code

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Template 1: an index of target, or -1. Closed range [low, high].
int exactSearch(const vector<int>& a, int target) {
    int low = 0, high = (int)a.size() - 1;
    while (low <= high) {  // a range with one item must still be checked
        int mid = low + (high - low) / 2;
        if (a[mid] == target) return mid;
        if (a[mid] < target) low = mid + 1;
        else high = mid - 1;
    }
    return -1;
}

// Template 2: first index with a[i] >= x, or n. Unknown part [low, high).
int lowerBound(const vector<int>& a, int x) {
    int low = 0, high = (int)a.size();
    while (low < high) {
        int mid = low + (high - low) / 2;
        if (a[mid] < x) low = mid + 1;  // mid is on the "no" side
        else high = mid;                // mid may be the first "yes"
    }
    return low;
}

// Template 3: first index with a[i] > x, or n.
int upperBound(const vector<int>& a, int x) {
    int low = 0, high = (int)a.size();
    while (low < high) {
        int mid = low + (high - low) / 2;
        if (a[mid] <= x) low = mid + 1;
        else high = mid;
    }
    return low;
}

int main() {
    vector<int> a = {1, 3, 3, 3, 5, 7};
    assert(lowerBound(a, 3) == 1 && upperBound(a, 3) == 4);
    assert(lowerBound(a, 4) == 4 && upperBound(a, 4) == 4);  // missing value: count is 0
    assert(lowerBound(a, 9) == 6 && upperBound(a, 0) == 0);  // past the end, before the start
    assert(exactSearch(a, 5) == 4 && exactSearch(a, 4) == -1);
    assert(exactSearch({}, 1) == -1 && lowerBound({}, 1) == 0);

    mt19937 rng(1);  // fixed seed, so every run is the same
    for (int test = 0; test < 3000; test++) {
        vector<int> b(rng() % 9);
        for (int& value : b) value = rng() % 10;
        sort(b.begin(), b.end());
        int x = (int)(rng() % 12) - 1;
        assert(lowerBound(b, x) == lower_bound(b.begin(), b.end(), x) - b.begin());
        assert(upperBound(b, x) == upper_bound(b.begin(), b.end(), x) - b.begin());
        int found = exactSearch(b, x);
        if (found == -1) assert(count(b.begin(), b.end(), x) == 0);
        else assert(b[found] == x);
    }
    cout << "All tests passed\n";
}
```

## 4. Midpoint, termination and off-by-one rules

### Why `mid = low + (high - low) / 2`

An `int` holds at most 2,147,483,647. Take `low = 2,000,000,000` and `high = 2,100,000,000`. The sum `low + high` is 4.1 billion. It does not fit, and signed overflow is undefined behaviour in C++. The difference `high - low` is only 100,000,000. Half of it, added to `low`, gives the same middle safely.

This form is safe when `low` and `high` are both zero or more. If your range goes from a large negative number to a large positive one, `high - low` can overflow too. Then use `long long`.

### Why the loop must shrink the range

`/ 2` drops the remainder. So with two candidates, `mid` is the **left** one. That matters:

```text
low = 3, high = 4

mid = low + (high - low) / 2     = 3     then "low = mid" changes nothing: endless loop
mid = low + (high - low + 1) / 2 = 4     "low = mid" gives low = 4: the loop ends
```

Only these three combinations are needed. Pick one and never mix their parts.

| Loop | Updates | mid rounds | The loop ends with |
|---|---|---|---|
| `while (low <= high)` | `low = mid + 1`, `high = mid - 1` | down | an empty range |
| `while (low < high)` | `low = mid + 1`, `high = mid` | down | one candidate, `low == high` |
| `while (low < high)` | `low = mid`, `high = mid - 1` | **up** | one candidate, `low == high` |

To check any loop of your own, test the range with exactly two items. Both branches must make it smaller.

### First true and last true

Replace `a[mid] < x` with any monotonic test, and the same loop works on numbers, days or versions. The **last true** is also "first false, minus 1", if you prefer to write only one loop.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// The test reads false...false true...true. First true in [low, high), or high if none.
template <class Test>
long long firstTrue(long long low, long long high, Test test) {
    while (low < high) {
        long long mid = low + (high - low) / 2;
        if (test(mid)) high = mid;
        else low = mid + 1;
    }
    return low;
}

// The test reads true...true false...false. Last true in [low, high]. Needs: test(low) is true.
template <class Test>
long long lastTrue(long long low, long long high, Test test) {
    while (low < high) {
        long long mid = low + (high - low + 1) / 2;  // round up, because of "low = mid"
        if (test(mid)) low = mid;
        else high = mid - 1;
    }
    return low;
}

int main() {
    assert(firstTrue(0, 100, [](long long x) { return x * x >= 50; }) == 8);
    assert(firstTrue(0, 5, [](long long x) { return x > 9; }) == 5);  // no true value
    assert(lastTrue(0, 100, [](long long x) { return x * x <= 50; }) == 7);
    assert(lastTrue(3, 3, [](long long) { return true; }) == 3);  // one candidate
    cout << "All tests passed\n";
}
```

## 5. lower_bound and upper_bound in C++

The standard library already has templates 2 and 3. Use them unless the interviewer asks you to write the loop.

| Call | Returns |
|---|---|
| `lower_bound(v.begin(), v.end(), x)` | iterator to the first item `>= x`, or `v.end()` |
| `upper_bound(v.begin(), v.end(), x)` | iterator to the first item `> x`, or `v.end()` |
| `equal_range(v.begin(), v.end(), x)` | both of the above as a pair |
| `binary_search(v.begin(), v.end(), x)` | only `true` or `false` |
| `partition_point(v.begin(), v.end(), test)` | the first item where `test` is false. The test must be true, then false |

An **iterator** is a pointer-like position. `it - v.begin()` turns it into an index. The data must be sorted in the order that the call expects.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int main() {
    vector<int> v = {1, 3, 3, 3, 5, 7};
    auto range = equal_range(v.begin(), v.end(), 3);
    assert(range.first - v.begin() == 1 && range.second - v.begin() == 4);

    auto it = upper_bound(v.begin(), v.end(), 4);
    assert(it != v.begin() && *prev(it) == 3);  // largest value <= 4

    vector<int> down = {9, 7, 4, 2};  // sorted from large to small: pass the same order
    // With greater, lower_bound finds the first item <= 5.
    assert(*lower_bound(down.begin(), down.end(), 5, greater<int>()) == 4);

    // Search pairs by their first part only.
    vector<pair<int, string>> events = {{2, "a"}, {5, "b"}, {9, "c"}};
    auto first = lower_bound(events.begin(), events.end(), 5,
        [](const pair<int, string>& event, int time) { return event.first < time; });
    assert(first->second == "b");
    auto after = upper_bound(events.begin(), events.end(), 5,
        [](int time, const pair<int, string>& event) { return time < event.first; });
    assert(after->second == "c");  // upper_bound passes the value FIRST

    auto bad = partition_point(v.begin(), v.end(), [](int value) { return value * value < 20; });
    assert(*bad == 5);

    set<int> s = {10, 20, 30};
    assert(*s.lower_bound(15) == 20);  // the member function: O(log n)
    cout << "All tests passed\n";
}
```

For `std::set` and `std::map`, always call the **member** function `s.lower_bound(x)`. The free function `lower_bound(s.begin(), s.end(), x)` gives the right answer but moves through the set one step at a time, so it costs O(n).

## 6. Rotated arrays: which half is sorted

A **rotated** sorted array was sorted, then cut once, and the two pieces swapped places.

```text
sorted:   0  1  2  4  5  6  7
rotated:  4  5  6  7 | 0  1  2
          ----------   -------
          sorted       sorted, and every value here is smaller
```

There is at most one **drop**, a place where the next value is smaller. Cut the range at `mid`. The drop can be in only one of the two halves, so **the other half is sorted**.

```text
index:    0  1  2  3  4  5  6
value:    4  5  6  7  0  1  2
          L        M        H

a[L] = 4 <= a[M] = 7   ->  left half [L..M] is sorted. The drop is on the right.
```

With distinct values:

- `a[low] <= a[mid]`: the left half is sorted. With a drop inside it, `a[mid]` would be smaller than `a[low]`.
- Otherwise: the drop is on the left, so the right half is sorted.

A sorted half is useful because two comparisons tell you whether the target is inside it. If yes, keep that half. If no, keep the other one. [P13](#p13-search-in-rotated-sorted-array-leetcode-33-medium) does exactly this.

## 7. Peaks: binary search with no sorted order

A **peak** is an item that is larger than its neighbours. In these problems, imagine a value of minus infinity just outside both ends. Neighbours are never equal.

```text
value
  7 |                   *
  5 |             *
  4 |                         *
  2 |       *
  1 |                               *
  0 | *
      0     1     2     3     4     5     index
                  M --> uphill: a peak is somewhere to the right
```

**Claim:** if `a[mid] < a[mid + 1]`, a peak exists at index `mid + 1` or later.

**Why:** start at `mid + 1` and keep walking right while the next value is larger. Either you reach a point where the next value is smaller, and that point is a peak. Or you reach the last item, and it is a peak too, because outside is minus infinity.

The same holds to the left when `a[mid] > a[mid + 1]`: a peak exists at `mid` or earlier.

**Why the peak stays inside `[low, high]`:** the loop keeps this invariant: `a[low]` is larger than its left neighbour, and `a[high]` is larger than its right neighbour. `low = mid + 1` happens only after an uphill step into `mid + 1`. `high = mid` happens only when `mid` is higher than `mid + 1`. So an uphill walk inside the range never has to leave it. When `low == high`, that item beats both neighbours. So one comparison always drops half, although the array is not sorted.

## 8. Cutting two sorted arrays

You have two sorted arrays and you want the smallest `k` items of both together. They are always some first `i` items of `a` and some first `j` items of `b`, with `i + j = k`.

```text
k = 5
            left part       |  right part
a:          1  4            |  7  9              i = 2
b:          2  3  5         |  8  10             j = 3
```

A cut is correct when nothing on the left is larger than anything on the right. Each array is sorted, so you only need to check across:

- `a[i - 1] <= b[j]` (here `4 <= 8`)
- `b[j - 1] <= a[i]` (here `5 <= 7`)

A check that involves a missing item, such as `a[i - 1]` when `i = 0`, passes automatically.

Only `i` is free, because `j = k - i`. If `b[j - 1] > a[i]`, then `a` gives **too few** items. As `i` grows, `a[i]` grows and `b[k - i - 1]` shrinks, so "too few" reads `true true false false`. Binary search finds the first `i` that is not too few. A count `i` is **legal** when `i` and `j` both fit inside their arrays. The largest legal `i` is never too few, because `a[i]` or `b[j - 1]` is missing there.

**Why that `i` passes both checks:** it is not too few, so `b[j - 1] <= a[i]`. For `a[i - 1] <= b[j]` there are two cases. If `i - 1` is still a legal count, it was too few, which means `b[j] > a[i - 1]`. If it is not legal, then `i = 0` or `j` is the length of `b`, so one of the two items is missing.

[P19](#p19-k-th-element-of-two-sorted-arrays-classic-hard) and [P20](#p20-median-of-two-sorted-arrays-leetcode-4-hard) use this.

## 9. Solved problems

### P1. Binary Search ([LeetCode 704](https://leetcode.com/problems/binary-search/), Easy)

**Problem:** You get a sorted array of different integers and a `target`. Return the index of `target`, or -1 if it is not there.

**Example:** `nums = [-1, 0, 3, 5, 9, 12]`. For `target = 9` the answer is `4`. For `target = 2` it is `-1`.

**Pattern:** Binary search on index

**How to recognize it:** The array is **sorted**, you look for one value, and the problem asks for O(log n).

**Brute force:** Scan from left to right. O(n) time. It ignores the order.

**Key idea:** Template 1. One comparison at `mid` removes `mid` and one whole side.

**Dry run:** `target = 2`.

| Step | low | high | mid | nums[mid] | Compare with 2 | Change |
|---|---|---|---|---|---|---|
| 1 | 0 | 5 | 2 | 3 | too big | high = 1 |
| 2 | 0 | 1 | 0 | -1 | too small | low = 1 |
| 3 | 1 | 1 | 1 | 0 | too small | low = 2 |

Now `low = 2` is larger than `high = 1`. The range is empty, so return -1. Step 3 shows why the condition is `low <= high`: a range with one item still needs a check.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int search(vector<int>& nums, int target) {
        int low = 0, high = (int)nums.size() - 1;
        while (low <= high) {
            int mid = low + (high - low) / 2;
            if (nums[mid] == target) return mid;
            if (nums[mid] < target) low = mid + 1;  // mid and its left side are too small
            else high = mid - 1;                    // mid and its right side are too big
        }
        return -1;
    }
};

int main() {
    Solution solution;
    vector<int> nums = {-1, 0, 3, 5, 9, 12}, one = {5};
    assert(solution.search(nums, 9) == 4);
    assert(solution.search(nums, 2) == -1);
    assert(solution.search(one, 5) == 0);                                    // one item
    assert(solution.search(nums, -1) == 0 && solution.search(nums, 12) == 5);  // both ends
    assert(solution.search(nums, 100) == -1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(log n) time, because each step halves the range. O(1) space.

**Edge cases:** an array of one item; a target at either end; a target smaller or larger than everything.

**Follow-up:** "What if values repeat?" This loop returns **some** matching index. For the first one, use a lower bound, as in [P9](#p9-find-first-and-last-position-of-element-in-sorted-array-leetcode-34-medium).

### P2. Guess Number Higher or Lower ([LeetCode 374](https://leetcode.com/problems/guess-number-higher-or-lower/), Easy)

**Problem:** A number from 1 to `n` is hidden. `guess(num)` returns -1 if `num` is higher than the hidden number, 1 if `num` is lower, and 0 if it is correct. Find the hidden number.

**Example:** `n = 10`, hidden `6`. Guess 5 (reply 1), guess 8 (reply -1), guess 6 (reply 0).

**Pattern:** Binary search on index, Interactive problem

**How to recognize it:** The value is hidden, and each reply says **which side** it is on. (An interactive problem is one where you learn about the input only by calling a function.)

**Brute force:** Try 1, 2, 3 and so on. Up to `n` calls, and `n` can be about 2 billion.

**Key idea:** Template 1, with the reply in place of `nums[mid]`. Read the signs with care: **-1 means your guess is too high**.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int hidden = 6;  // LeetCode provides guess(). This copy is for testing.
int guess(int num) { return num > hidden ? -1 : (num < hidden ? 1 : 0); }

class Solution {
public:
    int guessNumber(int n) {
        int low = 1, high = n;
        while (low <= high) {
            int mid = low + (high - low) / 2;  // low + high can pass the int limit
            int reply = guess(mid);
            if (reply == 0) return mid;
            if (reply < 0) high = mid - 1;     // my guess was too high
            else low = mid + 1;                // here mid < hidden, so mid + 1 fits in int
        }
        return -1;  // not reached when 1 <= hidden <= n
    }
};

int main() {
    Solution solution;
    assert(solution.guessNumber(10) == 6);
    hidden = 1;
    assert(solution.guessNumber(1) == 1);
    hidden = INT_MAX;  // overflow trap
    assert(solution.guessNumber(INT_MAX) == INT_MAX);
    cout << "All tests passed\n";
}
```

**Complexity:** O(log n) calls and time. O(1) space.

**Follow-up:** "Each wrong guess costs that much money. What budget is enough to always win?" That is [Guess Number Higher or Lower II](https://leetcode.com/problems/guess-number-higher-or-lower-ii/) (LeetCode 375). The middle is not always the best guess, and it needs [interval DP](../09-dynamic-programming/09-interval-dp.md).

### P3. Search Insert Position ([LeetCode 35](https://leetcode.com/problems/search-insert-position/), Easy)

**Problem:** In a sorted array of different integers, return the index of `target`. If it is missing, return the index where it should be inserted to keep the order.

**Example:** `nums = [1, 3, 5, 6]`: target `5` gives `2`, target `2` gives `1`, target `7` gives `4`.

**Pattern:** Binary search on index

**How to recognize it:** "Where it would be inserted" means "how many values are smaller than the target". That is the lower bound.

**Brute force:** Scan for the first value `>= target`. O(n) time.

**Key idea:** Template 2. Its answer is correct whether the target is present or not.

**Dry run:** `target = 2`.

| Step | low | high | mid | nums[mid] | nums[mid] < 2? | Change |
|---|---|---|---|---|---|---|
| 1 | 0 | 4 | 2 | 5 | no | high = 2 |
| 2 | 0 | 2 | 1 | 3 | no | high = 1 |
| 3 | 0 | 1 | 0 | 1 | yes | low = 1 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int searchInsert(vector<int>& nums, int target) {
        int low = 0, high = (int)nums.size();  // n is a legal answer: insert at the end
        while (low < high) {
            int mid = low + (high - low) / 2;
            if (nums[mid] < target) low = mid + 1;
            else high = mid;
        }
        return low;
    }
};

int main() {
    Solution solution;
    vector<int> nums = {1, 3, 5, 6};
    assert(solution.searchInsert(nums, 5) == 2);
    assert(solution.searchInsert(nums, 2) == 1);
    assert(solution.searchInsert(nums, 7) == 4);  // past the end
    assert(solution.searchInsert(nums, 0) == 0);  // before the start
    cout << "All tests passed\n";
}
```

**Complexity:** O(log n) time, O(1) space.

**Edge cases:** a target before the first value or after the last.

### P4. First Bad Version ([LeetCode 278](https://leetcode.com/problems/first-bad-version/), Easy)

**Problem:** Versions are numbered 1 to `n`. After the first bad version, every version is bad. At least one is bad. Find the first bad one with few calls to `isBadVersion(v)`.

**Example:** `n = 5`, first bad `4`: the answers for versions 1 to 5 are `no no no yes yes`.

**Pattern:** Binary search on index, Interactive problem

**How to recognize it:** "Once bad, always bad" is a test that flips only once. "First" asks for the border.

**Brute force:** Check version 1, 2, 3 and so on. O(n) calls.

**Key idea:** First true. The answer always exists inside `[1, n]`, so start with `high = n`. Using `n + 1` would overflow when `n` is the largest `int`.

**Dry run:** `low = 1, high = 5`. `mid = 3` is good, so `low = 4`. `mid = 4` is bad, so `high = 4`. Answer 4.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int firstBad = 4;  // LeetCode provides isBadVersion(). This copy is for testing.
bool isBadVersion(int version) { return version >= firstBad; }

class Solution {
public:
    int firstBadVersion(int n) {
        int low = 1, high = n;  // the first bad version is always in [low, high]
        while (low < high) {
            int mid = low + (high - low) / 2;
            if (isBadVersion(mid)) high = mid;  // mid may be the first one: keep it
            else low = mid + 1;
        }
        return low;
    }
};

int main() {
    Solution solution;
    assert(solution.firstBadVersion(5) == 4);
    firstBad = 1;
    assert(solution.firstBadVersion(1) == 1);
    firstBad = INT_MAX;  // overflow trap
    assert(solution.firstBadVersion(INT_MAX) == INT_MAX);
    cout << "All tests passed\n";
}
```

**Complexity:** O(log n) calls and time. O(1) space.

**Follow-up:** "What if a bug can be fixed and come back?" If you know that the last version is bad, the loop still ends on a bad version whose previous version is good (or on version 1). It may not be the **first** such place.

### P5. Find Smallest Letter Greater Than Target ([LeetCode 744](https://leetcode.com/problems/find-smallest-letter-greater-than-target/), Easy)

**Problem:** `letters` is sorted and may repeat. It has at least two different letters. Return the smallest letter that is strictly greater than `target`. If there is none, return the first letter.

**Example:** `letters = ['c', 'f', 'j']`: target `'c'` gives `'f'`, target `'j'` gives `'c'`.

**Pattern:** Binary search on index

**How to recognize it:** "Smallest item **strictly greater** than x" in sorted data is the upper bound.

**Brute force:** Scan for the first larger letter. O(n) time.

**Key idea:** Call `upper_bound`. If it returns `end()`, wrap around to the first letter.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    char nextGreatestLetter(vector<char>& letters, char target) {
        auto it = upper_bound(letters.begin(), letters.end(), target);
        return it == letters.end() ? letters[0] : *it;  // never read *end()
    }
};

int main() {
    Solution solution;
    vector<char> letters = {'c', 'f', 'j'}, repeated = {'x', 'x', 'y', 'y'};
    assert(solution.nextGreatestLetter(letters, 'c') == 'f');
    assert(solution.nextGreatestLetter(letters, 'a') == 'c');
    assert(solution.nextGreatestLetter(letters, 'j') == 'c');   // wraps around
    assert(solution.nextGreatestLetter(repeated, 'x') == 'y');  // skips every 'x'
    assert(solution.nextGreatestLetter(repeated, 'z') == 'x');
    cout << "All tests passed\n";
}
```

**Complexity:** O(log n) time, O(1) space.

**Edge cases:** repeated letters; a target at or after the last letter.

### P6. Sqrt(x) ([LeetCode 69](https://leetcode.com/problems/sqrtx/), Easy)

**Problem:** Return the square root of a non-negative integer `x`, rounded down. Do not use `sqrt` or `pow`.

**Example:** `x = 20` gives `4`, because `4 * 4 = 16 <= 20` and `5 * 5 = 25 > 20`.

**Pattern:** Binary search on answer

**How to recognize it:** You want the **largest** `k` with `k * k <= x`. The test reads true up to the answer, then false forever. There is no array: you search the possible answers.

**Brute force:** Try `k = 0, 1, 2, ...`. O(sqrt(x)) time.

**Key idea:** Last true on the range `[0, x]`. Round `mid` up.

**Dry run:** `x = 20`.

| Step | low | high | mid | mid * mid | <= 20? | Change |
|---|---|---|---|---|---|---|
| 1 | 0 | 20 | 10 | 100 | no | high = 9 |
| 2 | 0 | 9 | 5 | 25 | no | high = 4 |
| 3 | 0 | 4 | 2 | 4 | yes | low = 2 |
| 4 | 2 | 4 | 3 | 9 | yes | low = 3 |
| 5 | 3 | 4 | 4 | 16 | yes | low = 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int mySqrt(int x) {
        long long low = 0, high = x;  // long long: mid * mid and "+ 1" must not overflow
        while (low < high) {
            long long mid = low + (high - low + 1) / 2;  // round up, because of "low = mid"
            if (mid * mid <= x) low = mid;
            else high = mid - 1;
        }
        return (int)low;
    }
};

int main() {
    Solution solution;
    assert(solution.mySqrt(20) == 4);
    assert(solution.mySqrt(0) == 0 && solution.mySqrt(1) == 1);
    assert(solution.mySqrt(15) == 3 && solution.mySqrt(16) == 4);  // around a square
    assert(solution.mySqrt(INT_MAX) == 46340);
    cout << "All tests passed\n";
}
```

**Complexity:** O(log x) time, O(1) space.

**Edge cases:** 0 and 1; one below a perfect square; the largest `int`.

**Follow-up:** "Give 6 decimal places." Binary search on a real number, for a fixed number of steps. See [binary search on the answer](07-binary-search-on-answer.md).

### P7. Valid Perfect Square ([LeetCode 367](https://leetcode.com/problems/valid-perfect-square/), Easy)

**Problem:** Is the positive integer `num` the square of a whole number? Do not use `sqrt`.

**Example:** `16` is true (4 * 4). `14` is false.

**Pattern:** Binary search on answer

**How to recognize it:** You look for one `k` with `k * k == num`, and `k * k` only grows as `k` grows.

**Brute force:** Try every `k` until `k * k >= num`. O(sqrt(num)) time.

**Key idea:** Exact search over the numbers `1` to `num`, comparing the square with `num`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool isPerfectSquare(int num) {
        long long low = 1, high = num;
        while (low <= high) {
            long long mid = low + (high - low) / 2;
            long long square = mid * mid;  // up to about 10^18 in the first step
            if (square == num) return true;
            if (square < num) low = mid + 1;
            else high = mid - 1;
        }
        return false;
    }
};

int main() {
    Solution solution;
    assert(solution.isPerfectSquare(16));
    assert(!solution.isPerfectSquare(14));
    assert(solution.isPerfectSquare(1));
    assert(solution.isPerfectSquare(2147395600));  // 46340 * 46340
    assert(!solution.isPerfectSquare(INT_MAX));
    cout << "All tests passed\n";
}
```

**Complexity:** O(log num) time, O(1) space.

### P8. Kth Missing Positive Number ([LeetCode 1539](https://leetcode.com/problems/kth-missing-positive-number/), Easy)

**Problem:** `arr` holds positive integers in strictly increasing order. Return the `k`-th positive integer that is **not** in `arr`.

**Example:** `arr = [2, 3, 4, 7, 11]`, `k = 5` gives `9`. The missing numbers are 1, 5, 6, 8, 9.

**Pattern:** Binary search on index

**How to recognize it:** Sorted input, and a value you can **compute** at each index that never decreases: the count of missing numbers before `arr[i]`.

**Brute force:** Walk through 1, 2, 3 and count the missing ones. O(n + k) time.

**Key idea:** Without gaps, `arr[i]` would be `i + 1`. So `arr[i] - (i + 1)` numbers are missing before `arr[i]`.

```text
index:             0    1    2    3    4
arr:               2    3    4    7    11
missing before:    1    1    1    3    6
                                       ^ first index with 5 or more missing
```

Find the first index `low` with at least `k` missing. The values before index `low` have fewer than `k` missing numbers before them, so they are below the answer. The values from `low` on are above it. So `low` array values and `k` missing numbers fill 1 up to the answer: it is `k + low = 9`.

**Dry run:** `k = 5`.

| Step | low | high | mid | missing at mid | < 5? | Change |
|---|---|---|---|---|---|---|
| 1 | 0 | 5 | 2 | 1 | yes | low = 3 |
| 2 | 3 | 5 | 4 | 6 | no | high = 4 |
| 3 | 3 | 4 | 3 | 3 | yes | low = 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int findKthPositive(vector<int>& arr, int k) {
        int low = 0, high = (int)arr.size();
        while (low < high) {
            int mid = low + (high - low) / 2;
            if (arr[mid] - (mid + 1) < k) low = mid + 1;  // the answer is above arr[mid]
            else high = mid;
        }
        return k + low;  // low values of arr sit below the answer
    }
};

int main() {
    Solution solution;
    vector<int> a = {2, 3, 4, 7, 11}, b = {1, 2, 3, 4}, c = {5};
    assert(solution.findKthPositive(a, 5) == 9);
    assert(solution.findKthPositive(b, 2) == 6);  // after the whole array
    assert(solution.findKthPositive(c, 2) == 2);  // before the whole array
    assert(solution.findKthPositive(c, 5) == 6);  // skips over 5
    cout << "All tests passed\n";
}
```

**Complexity:** O(log n) time, O(1) space.

### P9. Find First and Last Position of Element in Sorted Array ([LeetCode 34](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/), Medium)

**Problem:** In a sorted array with repeats, return the first and last index of `target`, or `[-1, -1]`. Use O(log n) time.

**Example:** `nums = [5, 7, 7, 8, 8, 10]`: target `8` gives `[3, 4]`, target `6` gives `[-1, -1]`.

**Pattern:** Binary search on index

**How to recognize it:** Sorted, repeats, and "**first and last**". That is two boundary searches.

**Brute force:** Scan the array. O(n) time. Finding one `8` and walking outward is also O(n) when every value is `8`.

**Key idea:** The first position is the lower bound of `target`. The last position is one before the first value `>= target + 1`. For integers, that is the upper bound. So one function does both.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> searchRange(vector<int>& nums, int target) {
        int first = firstAtLeast(nums, target);
        if (first == (int)nums.size() || nums[first] != target) return {-1, -1};  // absent
        int last = firstAtLeast(nums, (long long)target + 1) - 1;  // long long: no overflow
        return {first, last};
    }

private:
    int firstAtLeast(const vector<int>& nums, long long x) {
        int low = 0, high = (int)nums.size();
        while (low < high) {
            int mid = low + (high - low) / 2;
            if (nums[mid] < x) low = mid + 1;
            else high = mid;
        }
        return low;
    }
};

int main() {
    Solution solution;
    vector<int> nums = {5, 7, 7, 8, 8, 10}, empty, same = {2, 2, 2}, big = {1, INT_MAX};
    assert((solution.searchRange(nums, 8) == vector<int>{3, 4}));
    assert((solution.searchRange(nums, 6) == vector<int>{-1, -1}));
    assert((solution.searchRange(nums, 11) == vector<int>{-1, -1}));  // first == n
    assert((solution.searchRange(empty, 0) == vector<int>{-1, -1}));
    assert((solution.searchRange(same, 2) == vector<int>{0, 2}));
    assert((solution.searchRange(big, INT_MAX) == vector<int>{1, 1}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(log n) time for two searches. O(1) space.

**Edge cases:** an empty array; a target larger than everything; all values equal.

**Follow-up:** "How many times does the target appear?" `last - first + 1`, or 0 when absent.

### P10. Peak Index in a Mountain Array ([LeetCode 852](https://leetcode.com/problems/peak-index-in-a-mountain-array/), Medium)

**Problem:** A mountain array strictly rises to one peak and then strictly falls. It has at least 3 items, and the peak is not at an end. Return the index of the peak in O(log n).

**Example:** `arr = [0, 2, 5, 7, 4, 1]` gives `3` (the value 7).

**Pattern:** Binary search on index

**How to recognize it:** "Mountain". The values are not sorted, but the question "am I still going up?" reads `yes yes yes no no`.

**Brute force:** Scan for the largest value. O(n) time.

**Key idea:** The peak is the first index where `arr[mid] > arr[mid + 1]`. While `low < high`, `mid` is below `high`, so `mid + 1` exists.

**Dry run:**

| Step | low | high | mid | arr[mid], arr[mid + 1] | Uphill? | Change |
|---|---|---|---|---|---|---|
| 1 | 0 | 5 | 2 | 5, 7 | yes | low = 3 |
| 2 | 3 | 5 | 4 | 4, 1 | no | high = 4 |
| 3 | 3 | 4 | 3 | 7, 4 | no | high = 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int peakIndexInMountainArray(vector<int>& arr) {
        int low = 0, high = (int)arr.size() - 1;
        while (low < high) {
            int mid = low + (high - low) / 2;
            if (arr[mid] < arr[mid + 1]) low = mid + 1;  // uphill: mid is not the peak
            else high = mid;                             // downhill: mid may be the peak
        }
        return low;
    }
};

int main() {
    Solution solution;
    vector<int> a = {0, 2, 5, 7, 4, 1}, b = {0, 1, 0}, c = {0, 10, 5, 2}, d = {1, 2, 3, 4, 0};
    assert(solution.peakIndexInMountainArray(a) == 3);
    assert(solution.peakIndexInMountainArray(b) == 1);  // smallest mountain
    assert(solution.peakIndexInMountainArray(c) == 1);  // long slope down
    assert(solution.peakIndexInMountainArray(d) == 3);  // long slope up
    cout << "All tests passed\n";
}
```

**Complexity:** O(log n) time, O(1) space.

**Follow-up:** "Now search for a value in the mountain." Find the peak, then binary search each side. That is [Find in Mountain Array](https://leetcode.com/problems/find-in-mountain-array/), covered in [other searching algorithms](08-other-searches.md).

### P11. Find Peak Element ([LeetCode 162](https://leetcode.com/problems/find-peak-element/), Medium)

**Problem:** Neighbours in `nums` are never equal. Return the index of **any** peak in O(log n). Values outside the array count as minus infinity.

**Example:** `nums = [1, 2, 1, 3, 5, 6, 4]` has peaks at index `1` and index `5`. Either answer is accepted.

**Pattern:** Binary search on index

**How to recognize it:** "**Any** peak" and "O(log n)", on data with no order at all.

**Brute force:** Return the first `i` with `nums[i] > nums[i + 1]`, or the last index. O(n) time.

**Key idea:** The same loop as P10. The difference is the reason it works. There may be many peaks, and the loop does not choose which one. By the claim in [section 7](#7-peaks-binary-search-with-no-sorted-order), the side you walk uphill into always keeps at least one.

**Dry run:**

| Step | low | high | mid | nums[mid], nums[mid + 1] | Uphill? | Change |
|---|---|---|---|---|---|---|
| 1 | 0 | 6 | 3 | 3, 5 | yes | low = 4 |
| 2 | 4 | 6 | 5 | 6, 4 | no | high = 5 |
| 3 | 4 | 5 | 4 | 5, 6 | yes | low = 5 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int findPeakElement(vector<int>& nums) {
        int low = 0, high = (int)nums.size() - 1;
        while (low < high) {
            int mid = low + (high - low) / 2;
            if (nums[mid] < nums[mid + 1]) low = mid + 1;  // a peak exists on the right
            else high = mid;                               // a peak exists here or left
        }
        return low;  // no minus-infinity value is ever needed in the code
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 2, 1, 3, 5, 6, 4}, one = {INT_MIN}, down = {2, 1}, up = {1, 2};
    assert(solution.findPeakElement(a) == 5);  // index 1 is also a peak
    assert(solution.findPeakElement(one) == 0);  // INT_MIN is a real value, not a sentinel
    assert(solution.findPeakElement(down) == 0);
    assert(solution.findPeakElement(up) == 1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(log n) time, O(1) space.

**Follow-up:** "Return **all** peaks." You need O(n), because there can be about n / 2 of them.

### P12. Find Minimum in Rotated Sorted Array ([LeetCode 153](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/), Medium)

**Problem:** A sorted array of different integers was rotated between 1 and `n` times. (One rotation moves the last item to the front.) Return the minimum in O(log n).

**Example:** `nums = [4, 5, 6, 7, 0, 1, 2]` gives `0`.

**Pattern:** Binary search on index

**How to recognize it:** "**Rotated sorted**" and "minimum".

**Brute force:** Scan the array. O(n) time.

**Key idea:** Compare `nums[mid]` with `nums[high]`.

- `nums[mid] > nums[high]`: the drop is to the right of `mid`. So `low = mid + 1`.
- Otherwise `[mid .. high]` is sorted. The minimum is `mid` or left of it. So `high = mid`.

Do not compare with `nums[low]`. In `[1, 2, 3]`, `nums[mid] > nums[low]`, yet the minimum is on the left.

**Dry run:**

| Step | low | high | mid | nums[mid], nums[high] | mid > high value? | Change |
|---|---|---|---|---|---|---|
| 1 | 0 | 6 | 3 | 7, 2 | yes | low = 4 |
| 2 | 4 | 6 | 5 | 1, 2 | no | high = 5 |
| 3 | 4 | 5 | 4 | 0, 1 | no | high = 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int findMin(vector<int>& nums) {
        int low = 0, high = (int)nums.size() - 1;
        while (low < high) {
            int mid = low + (high - low) / 2;
            if (nums[mid] > nums[high]) low = mid + 1;  // mid is before the drop
            else high = mid;
        }
        return nums[low];
    }
};

int main() {
    Solution solution;
    vector<int> a = {4, 5, 6, 7, 0, 1, 2}, sortedOne = {11, 13, 15, 17}, one = {7}, late = {2, 3, 4, 1};
    assert(solution.findMin(a) == 0);
    assert(solution.findMin(sortedOne) == 11);  // rotated n times: no drop
    assert(solution.findMin(one) == 7);
    assert(solution.findMin(late) == 1);  // minimum at the last index
    cout << "All tests passed\n";
}
```

**Complexity:** O(log n) time, O(1) space.

**Follow-up:** "How many times was it rotated?" As many times as the index of the minimum. If that index is 0, the answer here is `n`, because the problem says at least one rotation.

### P13. Search in Rotated Sorted Array ([LeetCode 33](https://leetcode.com/problems/search-in-rotated-sorted-array/), Medium)

**Problem:** A sorted array of different integers may be rotated. Return the index of `target`, or -1, in O(log n).

**Example:** `nums = [4, 5, 6, 7, 0, 1, 2]`: target `0` gives `4`, target `3` gives `-1`.

**Pattern:** Binary search on index

**How to recognize it:** "Rotated sorted" and "search for the target".

**Brute force:** Scan the array. O(n) time.

**Key idea:** Find the sorted half ([section 6](#6-rotated-arrays-which-half-is-sorted)). Its two ends tell you whether the target is inside. Keep the half that can hold it.

**Dry run:** `target = 0`.

| Step | low | high | mid | nums[mid] | Sorted half | Target inside it? | Change |
|---|---|---|---|---|---|---|---|
| 1 | 0 | 6 | 3 | 7 | left, values 4 to 7 | no | low = 4 |
| 2 | 4 | 6 | 5 | 1 | left, values 0 to 1 | yes | high = 4 |
| 3 | 4 | 4 | 4 | 0 | found | | return 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int search(vector<int>& nums, int target) {
        int low = 0, high = (int)nums.size() - 1;
        while (low <= high) {
            int mid = low + (high - low) / 2;
            if (nums[mid] == target) return mid;
            if (nums[low] <= nums[mid]) {  // left half is sorted ("<=" covers low == mid)
                if (nums[low] <= target && target < nums[mid]) high = mid - 1;
                else low = mid + 1;
            } else {                       // right half is sorted
                if (nums[mid] < target && target <= nums[high]) low = mid + 1;
                else high = mid - 1;
            }
        }
        return -1;
    }
};

int main() {
    Solution solution;
    vector<int> a = {4, 5, 6, 7, 0, 1, 2}, two = {3, 1};
    assert(solution.search(a, 0) == 4);
    assert(solution.search(a, 3) == -1);
    assert(solution.search(two, 1) == 1);  // fails if the test is "<" and not "<="

    // Every rotation of a small sorted array, every target.
    for (int shift = 0; shift < 6; shift++) {
        vector<int> b = {1, 3, 5, 7, 9, 11};
        rotate(b.begin(), b.begin() + shift, b.end());
        for (int target = 0; target <= 12; target++) {
            auto it = find(b.begin(), b.end(), target);
            assert(solution.search(b, target) == (it == b.end() ? -1 : (int)(it - b.begin())));
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(log n) time, O(1) space.

**Edge cases:** two items; no rotation at all.

**Follow-up:** "Is there another way?" Find the minimum as in P12, pick the sorted piece that can hold the target, and binary search it. Two simple loops, still O(log n).

### P14. Single Element in a Sorted Array ([LeetCode 540](https://leetcode.com/problems/single-element-in-a-sorted-array/), Medium)

**Problem:** In a sorted array, every value appears exactly twice, except one value that appears once. Return it in O(log n) time and O(1) space.

**Example:** `nums = [1, 1, 2, 3, 3, 4, 4, 8, 8]` gives `2`.

**Pattern:** Binary search on index

**How to recognize it:** Sorted, pairs, one single, and O(log n). The values do not guide the search. The **positions** of the pairs do.

**Brute force:** XOR all values, so that the pairs cancel ([bit manipulation](../05-core-patterns/17-bit-manipulation.md)). O(n) time.

**Key idea:** Before the single element, each pair starts at an even index. After it, each pair starts at an odd index.

```text
index:        0  1  2  3  4  5  6  7  8
value:        1  1  2  3  3  4  4  8  8
pair starts:  0     -  3     5     7
              even  ^  odd from here on
```

Make `mid` even. If `nums[mid] == nums[mid + 1]`, the single element is after this pair. If not, it is at `mid` or before.

**Dry run:**

| Step | low | high | even mid | nums[mid], nums[mid + 1] | Pair intact? | Change |
|---|---|---|---|---|---|---|
| 1 | 0 | 8 | 4 | 3, 4 | no | high = 4 |
| 2 | 0 | 4 | 2 | 2, 3 | no | high = 2 |
| 3 | 0 | 2 | 0 (from 1) | 1, 1 | yes | low = 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int singleNonDuplicate(vector<int>& nums) {
        int low = 0, high = (int)nums.size() - 1;  // both stay even
        while (low < high) {
            int mid = low + (high - low) / 2;
            if (mid % 2 == 1) mid--;                        // look at where a pair should start
            if (nums[mid] == nums[mid + 1]) low = mid + 2;  // skip this whole pair
            else high = mid;
        }
        return nums[low];
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 1, 2, 3, 3, 4, 4, 8, 8}, one = {1}, first = {0, 5, 5}, last = {5, 5, 9};
    assert(solution.singleNonDuplicate(a) == 2);
    assert(solution.singleNonDuplicate(one) == 1);
    assert(solution.singleNonDuplicate(first) == 0);
    assert(solution.singleNonDuplicate(last) == 9);
    cout << "All tests passed\n";
}
```

**Complexity:** O(log n) time, O(1) space.

### P15. Find K Closest Elements ([LeetCode 658](https://leetcode.com/problems/find-k-closest-elements/), Medium)

**Problem:** From a sorted array, return the `k` values closest to `x`, in sorted order (`1 <= k <= n`). On a tie in distance, the smaller value wins.

**Example:** `arr = [1, 2, 4, 5, 7, 9, 12]`, `k = 3`, `x = 8` gives `[5, 7, 9]`.

**Pattern:** Binary search on index

**How to recognize it:** Sorted input and "k closest". In sorted data, the closest values form **one contiguous block** of length `k`. So you only need its start.

**Brute force:** Sort by distance, O(n log n). Or remove the farther end until `k` items remain, O(n - k).

**Key idea:** Search the start in `[0, n - k]`. Moving the block from start `mid` to `mid + 1` loses `arr[mid]` and gains `arr[mid + k]`. Move right if `x - arr[mid] > arr[mid + k] - x`.

**Why this works:** the test is the same as `arr[mid] + arr[mid + k] < 2x`. That sum never falls as `mid` grows, so the test reads true, then false. When true, the entering value is closer than the leaving one, or equal to it, so moving right never hurts. The test is then true at every earlier start too, so some best block starts after `mid`. When false, it is false for all later starts too, and none of those moves helps. Do not use `abs`: it cannot tell "both values are left of x" from "one on each side".

**Dry run:** `x = 8`, `k = 3`, so the start is in `[0, 4]`.

| Step | low | high | mid | arr[mid], arr[mid + k] | x - arr[mid] > arr[mid + k] - x? | Change |
|---|---|---|---|---|---|---|
| 1 | 0 | 4 | 2 | 4, 9 | 4 > 1, yes | low = 3 |
| 2 | 3 | 4 | 3 | 5, 12 | 3 > 4, no | high = 3 |

The block starts at index 3: `[5, 7, 9]`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> findClosestElements(vector<int>& arr, int k, int x) {
        int low = 0, high = (int)arr.size() - k;  // possible starts of the block
        while (low < high) {
            int mid = low + (high - low) / 2;
            if (x - arr[mid] > arr[mid + k] - x) low = mid + 1;  // signed on purpose, no abs
            else high = mid;                                     // ties keep the smaller values
        }
        return vector<int>(arr.begin() + low, arr.begin() + low + k);
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 2, 4, 5, 7, 9, 12}, b = {1, 2, 3, 4, 5}, c = {1, 1, 2, 2, 2, 2, 2, 3, 3};
    assert((solution.findClosestElements(a, 3, 8) == vector<int>{5, 7, 9}));
    assert((solution.findClosestElements(b, 4, 3) == vector<int>{1, 2, 3, 4}));   // tie: 1 beats 5
    assert((solution.findClosestElements(b, 4, -1) == vector<int>{1, 2, 3, 4}));  // x left of all
    assert((solution.findClosestElements(b, 5, 9) == b));                         // k == n
    assert((solution.findClosestElements(c, 3, 3) == vector<int>{2, 3, 3}));      // breaks abs
    cout << "All tests passed\n";
}
```

**Complexity:** O(log(n - k + 1) + k) time: the search, then the copy. O(1) space besides the output.

**Follow-up:** "The array is not sorted." Use a [heap of size k](../05-core-patterns/14-top-k-and-heaps.md), or [quickselect](03-quick-sort-and-quickselect.md) on the distances.

### P16. Search in Rotated Sorted Array II ([LeetCode 81](https://leetcode.com/problems/search-in-rotated-sorted-array-ii/), Medium)

**Problem:** A sorted array that may contain repeats was rotated. Return whether `target` is in it.

**Example:** `nums = [2, 5, 6, 0, 0, 1, 2]`: target `0` gives `true`, target `3` gives `false`.

**Pattern:** Binary search on index

**How to recognize it:** "Rotated sorted" plus "**may contain duplicates**".

**Brute force:** Scan the array. O(n) time. No method has a better worst case here.

**Key idea:** `[1, 0, 1, 1, 1]` and `[1, 1, 1, 0, 1]` both show `1` at `low`, `mid` and `high`. You cannot know which side holds the `0`. In that case drop both ends. They equal `nums[mid]`, which is not the target. In every other case P13 works: if `nums[low] == nums[mid]` but `nums[high]` differs, the drop cannot be on the left.

**Dry run:** `nums = [1, 0, 1, 1, 1]`, `target = 0`.

| Step | low | high | mid | nums[low], nums[mid], nums[high] | Decision | Change |
|---|---|---|---|---|---|---|
| 1 | 0 | 4 | 2 | 1, 1, 1 | cannot tell | low = 1, high = 3 |
| 2 | 1 | 3 | 2 | 0, 1, 1 | left sorted, 0 is in it | high = 1 |
| 3 | 1 | 1 | 1 | 0, 0, 0 | found | return true |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool search(vector<int>& nums, int target) {
        int low = 0, high = (int)nums.size() - 1;
        while (low <= high) {
            int mid = low + (high - low) / 2;
            if (nums[mid] == target) return true;
            if (nums[low] == nums[mid] && nums[mid] == nums[high]) {
                low++;  // neither end is the target, because both equal nums[mid]
                high--;
            } else if (nums[low] <= nums[mid]) {  // left half is sorted
                if (nums[low] <= target && target < nums[mid]) high = mid - 1;
                else low = mid + 1;
            } else {                              // right half is sorted
                if (nums[mid] < target && target <= nums[high]) low = mid + 1;
                else high = mid - 1;
            }
        }
        return false;
    }
};

int main() {
    Solution solution;
    vector<int> a = {2, 5, 6, 0, 0, 1, 2}, hard = {1, 0, 1, 1, 1};
    assert(solution.search(a, 0) && !solution.search(a, 3));
    assert(solution.search(hard, 0) && !solution.search(hard, 2));

    mt19937 rng(7);  // random rotated arrays with many repeats, checked against find()
    for (int test = 0; test < 3000; test++) {
        vector<int> b(1 + rng() % 8);
        for (int& value : b) value = rng() % 4;
        sort(b.begin(), b.end());
        rotate(b.begin(), b.begin() + rng() % b.size(), b.end());
        int target = rng() % 5;
        assert(solution.search(b, target) == (find(b.begin(), b.end(), target) != b.end()));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time in the worst case, such as all values equal and the target missing. With few repeats it behaves like O(log n). O(1) space.

### P17. Find a Peak Element II ([LeetCode 1901](https://leetcode.com/problems/find-a-peak-element-ii/), Medium)

**Problem:** In an `m x n` grid, cells next to each other are never equal. Outside the grid every value is -1, and all cells are positive. Return the position of any cell that is larger than its up, down, left and right neighbours, in O(m log n) or O(n log m).

**Example:** In the grid below, `[2, 4]` (value 25) is a valid answer. `[0, 0]` is another.

```text
        c0   c1   c2   c3   c4
r0      10    8   11   12   13
r1       9    7   14   20   19
r2       6    5    4   22   25
```

**Pattern:** Binary search on index

**How to recognize it:** "Any peak" again, in two dimensions. The bound `m log n` means: binary search the columns, and read one whole column per step.

**Brute force:** Check every cell. O(mn) time.

**Key idea:** In column `mid`, take the **largest** cell. It already beats its up and down neighbours. If the cell on its left is bigger, keep the left columns. If the cell on its right is bigger, keep the right columns. Otherwise it is a peak.

**Why this works:** the invariant has two parts. The first kept column has a cell larger than everything in the column just left of it. The last kept column has a cell larger than everything in the column just right of it. Both are true at the start, against the -1 border. When you go right, `mid + 1` holds a cell larger than the maximum of column `mid`, so it stays true. Going left is the mirror case. The invariant also stops you from leaving the kept range, so it never becomes empty. When one column remains, its maximum beats both side columns, so it is a peak.

**Dry run:**

| Step | Columns | mid | Column values | Largest | Left, right of it | Change |
|---|---|---|---|---|---|---|
| 1 | 0 to 4 | 2 | 11, 14, 4 | 14 (row 1) | 7, 20 | go right |
| 2 | 3 to 4 | 3 | 12, 20, 22 | 22 (row 2) | 4, 25 | go right |
| 3 | 4 to 4 | 4 | 13, 19, 25 | 25 (row 2) | 22, -1 | peak `[2, 4]` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> findPeakGrid(vector<vector<int>>& mat) {
        int rows = mat.size(), cols = mat[0].size();
        int low = 0, high = cols - 1;
        while (low <= high) {
            int mid = low + (high - low) / 2;
            int best = 0;  // row of the largest value in column mid
            for (int r = 1; r < rows; r++)
                if (mat[r][mid] > mat[best][mid]) best = r;
            if (mid > 0 && mat[best][mid - 1] > mat[best][mid]) high = mid - 1;
            else if (mid + 1 < cols && mat[best][mid + 1] > mat[best][mid]) low = mid + 1;
            else return {best, mid};
        }
        return {-1, -1};  // not reached on valid input
    }
};

bool isPeak(const vector<vector<int>>& mat, const vector<int>& at) {
    int r = at[0], c = at[1], value = mat[r][c];
    return (r == 0 || mat[r - 1][c] < value) && (r + 1 == (int)mat.size() || mat[r + 1][c] < value)
        && (c == 0 || mat[r][c - 1] < value) && (c + 1 == (int)mat[0].size() || mat[r][c + 1] < value);
}

int main() {
    Solution solution;
    vector<vector<int>> grid = {{10, 8, 11, 12, 13}, {9, 7, 14, 20, 19}, {6, 5, 4, 22, 25}};
    assert((solution.findPeakGrid(grid) == vector<int>{2, 4}));
    vector<vector<int>> single = {{5}}, column = {{1}, {9}, {2}}, row = {{9, 3, 4, 5, 6}};
    assert(isPeak(single, solution.findPeakGrid(single)));
    assert(isPeak(column, solution.findPeakGrid(column)));
    assert(isPeak(row, solution.findPeakGrid(row)));
    cout << "All tests passed\n";
}
```

**Complexity:** O(m log n) time: about `log n` columns, and `m` cells in each. O(1) space.

**Follow-up:** "Why not just walk to a bigger neighbour until stuck?" It finds a peak, but on a long winding uphill path it can visit a number of cells proportional to `m * n`.

### P18. Find Minimum in Rotated Sorted Array II ([LeetCode 154](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array-ii/), Hard)

**Problem:** The same as P12, but values may repeat.

**Example:** `nums = [2, 2, 2, 0, 2]` gives `0`.

**Pattern:** Binary search on index

**How to recognize it:** "Rotated", "minimum" and "may contain duplicates".

**Brute force:** Scan the array. O(n) time.

**Key idea:** Compare `nums[mid]` with `nums[high]`. Greater: go right. Smaller: `high = mid`. **Equal:** you cannot tell the side, but you can safely do `high--`. The same value also sits at `mid`, so the minimum value does not leave the range.

**Dry run:**

| Step | low | high | mid | nums[mid], nums[high] | Change |
|---|---|---|---|---|---|
| 1 | 0 | 4 | 2 | 2, 2 (equal) | high = 3 |
| 2 | 0 | 3 | 1 | 2, 0 (greater) | low = 2 |
| 3 | 2 | 3 | 2 | 2, 0 (greater) | low = 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int findMin(vector<int>& nums) {
        int low = 0, high = (int)nums.size() - 1;
        while (low < high) {
            int mid = low + (high - low) / 2;
            if (nums[mid] > nums[high]) low = mid + 1;
            else if (nums[mid] < nums[high]) high = mid;
            else high--;  // a copy of nums[high] remains at mid
        }
        return nums[low];
    }
};

int main() {
    Solution solution;
    vector<int> a = {2, 2, 2, 0, 1}, hard = {2, 2, 2, 0, 2}, same = {3, 3, 3}, one = {1};
    assert(solution.findMin(a) == 0);
    assert(solution.findMin(hard) == 0);
    assert(solution.findMin(same) == 3);
    assert(solution.findMin(one) == 1);

    mt19937 rng(11);
    for (int test = 0; test < 3000; test++) {
        vector<int> b(1 + rng() % 8);
        for (int& value : b) value = rng() % 4;
        sort(b.begin(), b.end());
        rotate(b.begin(), b.begin() + rng() % b.size(), b.end());
        assert(solution.findMin(b) == *min_element(b.begin(), b.end()));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time in the worst case, when all values are equal. With few repeats it behaves like O(log n). O(1) space.

**Follow-up:** "Return the **index** where the original array starts." `high--` could jump over it. So first check: if `nums[high - 1] > nums[high]`, then `high` is the start, and you return it.

### P19. K-th element of two sorted arrays (Classic, Hard)

**Problem:** Given sorted arrays `a` and `b` and `k` with `1 <= k <= m + n`, return the `k`-th smallest value of both together (`k` counts from 1).

**Example:** `a = [1, 4, 7, 9]`, `b = [2, 3, 5, 8, 10]`, `k = 5` gives `5`. The merged list starts 1, 2, 3, 4, 5.

**Pattern:** Binary search on index

**How to recognize it:** Two **sorted** arrays, a position in their merged order, and a demand to do better than merging.

**Brute force:** Merge until you reach item `k`. O(k) time.

**Key idea:** [Section 8](#8-cutting-two-sorted-arrays): find how many items `i` come from `a`. `i` cannot be below `max(0, k - n)` or above `min(k, m)`. The answer is the largest value in the left part.

**Dry run:** `i` is in `[0, 4]`.

| Step | low | high | i = mid | j = k - i | b[j - 1] > a[i]? | Change |
|---|---|---|---|---|---|---|
| 1 | 0 | 4 | 2 | 3 | 5 > 7, no | high = 2 |
| 2 | 0 | 2 | 1 | 4 | 8 > 4, yes | low = 2 |

So `i = 2` and `j = 3`. The left part is `1, 4` and `2, 3, 5`. Its largest value is 5.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Needs: a and b are sorted, and 1 <= k <= a.size() + b.size().
int kthSmallest(const vector<int>& a, const vector<int>& b, int k) {
    int m = a.size(), n = b.size();
    int low = max(0, k - n), high = min(k, m);  // possible counts taken from a
    while (low < high) {
        int i = low + (high - low) / 2, j = k - i;
        // Here i < high, so a[i] exists and j >= 1. Also i >= k - n, so j <= n.
        if (b[j - 1] > a[i]) low = i + 1;  // a gives too few items
        else high = i;
    }
    int i = low, j = k - i;
    if (i == 0) return b[j - 1];
    if (j == 0) return a[i - 1];
    return max(a[i - 1], b[j - 1]);
}

int main() {
    assert(kthSmallest({1, 4, 7, 9}, {2, 3, 5, 8, 10}, 5) == 5);
    assert(kthSmallest({}, {4, 6}, 2) == 6);             // one array is empty
    assert(kthSmallest({1, 2}, {10, 11, 12}, 3) == 10);  // all of a, then b

    mt19937 rng(3);
    for (int test = 0; test < 3000; test++) {
        vector<int> a(rng() % 7), b(rng() % 7), merged;
        for (int& value : a) value = rng() % 10;
        for (int& value : b) value = rng() % 10;
        sort(a.begin(), a.end());
        sort(b.begin(), b.end());
        merge(a.begin(), a.end(), b.begin(), b.end(), back_inserter(merged));
        for (int k = 1; k <= (int)merged.size(); k++) assert(kthSmallest(a, b, k) == merged[k - 1]);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(log(min(m, n) + 1)) time at most, because the range of `i` is never wider than the shorter array. O(1) space.

**Edge cases:** an empty array; `k = 1`; `k = m + n`; all of one array smaller than the other.

### P20. Median of Two Sorted Arrays ([LeetCode 4](https://leetcode.com/problems/median-of-two-sorted-arrays/), Hard)

**Problem:** Return the median of all values of two sorted arrays (`m + n >= 1`), in O(log(m + n)) time. The median is the middle value, or the average of the two middle values.

**Example:** `[1, 4, 7]` and `[2, 3, 5]` give `3.5`. Merged they are `1 2 3 4 5 7`.

**Pattern:** Binary search on index

**How to recognize it:** Two sorted arrays, "median", and a logarithmic time limit that rules out merging.

**Brute force:** Merge up to the middle. O(m + n) time.

**Key idea:** Let the left part hold `k = (m + n + 1) / 2` items. Find the cut as in P19. The largest left value is `leftMax`. The smallest right value, `rightMin`, is the smaller of `a[i]` and `b[j]`. An odd total gives `leftMax`. An even total gives the average of both.

**Dry run:** `a = [1, 4, 7]`, `b = [2, 3, 5]`, `k = 3`.

| Step | low | high | i = mid | j = k - i | b[j - 1] > a[i]? | Change |
|---|---|---|---|---|---|---|
| 1 | 0 | 3 | 1 | 2 | 3 > 4, no | high = 1 |
| 2 | 0 | 1 | 0 | 3 | 5 > 1, yes | low = 1 |

Now `i = 1`, `j = 2`. `leftMax = max(1, 3) = 3` and `rightMin = min(4, 5) = 4`. The median is 3.5.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    double findMedianSortedArrays(vector<int>& nums1, vector<int>& nums2) {
        int m = nums1.size(), n = nums2.size();
        int k = (m + n + 1) / 2;  // size of the left part; it gets the extra item
        int low = max(0, k - n), high = min(k, m);
        while (low < high) {
            int i = low + (high - low) / 2;
            if (nums2[k - i - 1] > nums1[i]) low = i + 1;
            else high = i;
        }
        int i = low, j = k - i;
        int leftMax = INT_MIN, rightMin = INT_MAX;  // a missing item never wins
        if (i > 0) leftMax = nums1[i - 1];
        if (j > 0) leftMax = max(leftMax, nums2[j - 1]);
        if ((m + n) % 2 == 1) return leftMax;
        if (i < m) rightMin = nums1[i];
        if (j < n) rightMin = min(rightMin, nums2[j]);
        return ((double)leftMax + rightMin) / 2.0;
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 4, 7}, b = {2, 3, 5}, c = {1, 3}, d = {2}, empty, e = {1, 2}, f = {3, 4};
    assert(solution.findMedianSortedArrays(a, b) == 3.5);
    assert(solution.findMedianSortedArrays(c, d) == 2.0);
    assert(solution.findMedianSortedArrays(e, f) == 2.5);  // all of e is on the left
    assert(solution.findMedianSortedArrays(empty, d) == 2.0);

    mt19937 rng(5);
    for (int test = 0; test < 3000; test++) {
        vector<int> x(rng() % 7), y(1 + rng() % 7), all;
        for (int& value : x) value = (int)(rng() % 21) - 10;
        for (int& value : y) value = (int)(rng() % 21) - 10;
        sort(x.begin(), x.end());
        sort(y.begin(), y.end());
        merge(x.begin(), x.end(), y.begin(), y.end(), back_inserter(all));
        int size = all.size();
        double expected = (all[(size - 1) / 2] + all[size / 2]) / 2.0;
        assert(solution.findMedianSortedArrays(x, y) == expected);
        assert(solution.findMedianSortedArrays(y, x) == expected);  // order does not matter
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(log(min(m, n) + 1)) time, which is within the required bound. O(1) space.

**Edge cases:** one empty array; odd and even totals; equal values on both sides of the cut.

## Common pitfalls

1. **Overflow in the midpoint.** `int mid = (low + high) / 2;` fails when both are large. Write `low + (high - low) / 2`.
2. **Endless loop with `low = mid`.** When `high = low + 1`, a rounded-down `mid` equals `low`, so nothing changes. Round up: `low + (high - low + 1) / 2`.
3. **Mixing templates.** `while (low <= high)` together with `high = mid` can run forever: at `low == high`, `mid` equals `high`, so nothing changes. Take all the parts from one template.
4. **`high = n - 1` in a lower bound.** The answer can be `n`. On `[1, 3]` with `x = 9`, the loop would return 1 instead of 2. Start with `high = n`.
5. **Trusting the lower bound.** It returns the first value `>= x`, not "found". Check `index < n && a[index] == x`. In the same way, never read `*v.end()`.
6. **Overflow inside the test.** `mid * mid` in `int` overflows already for `mid = 46341`. Use `long long`, or compare `mid <= x / mid` when `mid > 0`.
7. **Wrong comparison on rotated arrays.** `nums[low] < nums[mid]` is wrong when `low == mid`: use `<=`. To find the minimum, compare with `nums[high]`, not `nums[low]`.
8. **Using the wrong data.** `lower_bound` on unsorted data can give a wrong answer with no error. On a `std::set`, the free function costs O(n): call `s.lower_bound(x)`.

## Practice list

- [ ] [Maximum Count of Positive Integer and Negative Integer](https://leetcode.com/problems/maximum-count-of-positive-integer-and-negative-integer/) (LeetCode 2529, Easy): lower bound and upper bound of 0.
- [ ] [Count Negative Numbers in a Sorted Matrix](https://leetcode.com/problems/count-negative-numbers-in-a-sorted-matrix/) (LeetCode 1351, Easy): find the first negative in each row.
- [ ] [Arranging Coins](https://leetcode.com/problems/arranging-coins/) (LeetCode 441, Easy): last `k` with `k * (k + 1) / 2 <= n`, in `long long`.
- [ ] [Search a 2D Matrix](https://leetcode.com/problems/search-a-2d-matrix/) (LeetCode 74, Medium): treat the rows as one long sorted array.
- [ ] [H-Index II](https://leetcode.com/problems/h-index-ii/) (LeetCode 275, Medium): first index with `citations[i] >= n - i`.
- [ ] [Successful Pairs of Spells and Potions](https://leetcode.com/problems/successful-pairs-of-spells-and-potions/) (LeetCode 2300, Medium): sort the potions, then lower bound for each spell.
- [ ] [Find Right Interval](https://leetcode.com/problems/find-right-interval/) (LeetCode 436, Medium): sort the starts with their indexes, lower bound each end.
- [ ] [Time Based Key-Value Store](https://leetcode.com/problems/time-based-key-value-store/) (LeetCode 981, Medium): upper bound of the time, then step back one.
- [ ] [Snapshot Array](https://leetcode.com/problems/snapshot-array/) (LeetCode 1146, Medium): keep a change history for each index and search it.
- [ ] [Random Pick with Weight](https://leetcode.com/problems/random-pick-with-weight/) (LeetCode 528, Medium): prefix sums, then the first sum that reaches a random number.
- [ ] [Count Complete Tree Nodes](https://leetcode.com/problems/count-complete-tree-nodes/) (LeetCode 222, Medium): compare subtree heights to skip a perfect half.
- [ ] [Maximum Profit in Job Scheduling](https://leetcode.com/problems/maximum-profit-in-job-scheduling/) (LeetCode 1235, Hard): DP over sorted jobs, binary search for the last job that fits.

## Interview questions

<details>
<summary><strong>Q1. Why do you write low + (high - low) / 2?</strong></summary>

`low + high` can be larger than the biggest `int`, even when both values fit. Signed overflow is undefined behaviour. The difference `high - low` is small and safe when both bounds are zero or more.

</details>

<details>
<summary><strong>Q2. How do you know that your loop ends and is correct?</strong></summary>

I state the invariant, for example "the first index with `a[i] >= x` is in `[low, high]`". Each branch keeps it true and makes the range at least one smaller. When `low == high`, only one candidate is left. I check the shrinking on a range of two items, because that is where endless loops appear.

</details>

<details>
<summary><strong>Q3. Can you binary search data that is not sorted?</strong></summary>

Yes, if one check at the middle tells me which side can be dropped. In Find Peak Element, an uphill step proves that a peak exists on the right. In a rotated array, one half is always sorted. Sorted order is only the most common way to get this property.

</details>

<details>
<summary><strong>Q4. Why do duplicates make rotated search O(n) in the worst case?</strong></summary>

Take an array of ones with a single zero somewhere. It is a rotation of `[0, 1, 1, ..., 1]`. Reading a one tells you only that the zero is not at that index. So every algorithm may have to read all positions.

</details>

<details>
<summary><strong>Q5. What is the difference between lower_bound and upper_bound?</strong></summary>

`lower_bound` returns the first item that is `>= x`. `upper_bound` returns the first item that is `> x`. The distance between them is the number of copies of `x`. Both cost O(log n) on a sorted vector.

</details>

<details>
<summary><strong>Q6. In the median of two sorted arrays, what exactly do you search?</strong></summary>

I search how many items the first array gives to the left half. The second array must give the rest. If the last left item of the second array is larger than the next item of the first, the first array gave too few. That test flips only once, and the range is never wider than the shorter array.

</details>
