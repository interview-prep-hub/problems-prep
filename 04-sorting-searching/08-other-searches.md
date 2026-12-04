# Other Searching Algorithms

> **Level:** Intermediate · **Priority:** T3 · **Time:** 90 min · **Read first:** [Binary search basics](06-binary-search-basics.md) · **Next:** [External sorting and sorting networks](09-external-sorting-and-sorting-networks.md)

This chapter shows how to search when data is unsorted, has an unknown size, is evenly spread, or rises and then falls.

## Quick revision

- **Linear search** checks items one by one. It needs no order. O(n).
- **Sentinel search** writes the target at the end, so the loop needs no bound check. Still O(n).
- **Jump search:** in a sorted array, jump in blocks of size sqrt(n), then scan one block. O(sqrt n).
- **Exponential search:** probe 1, 2, 4, 8, ... until you pass the target, then binary search. O(log p), where p is the target's position.
- Use it when the **size is unknown** or the target is **near the start**.
- **Interpolation search** guesses the position from the value. O(log log n) on average for uniformly random keys, O(n) worst.
- **Fibonacci search** splits by Fibonacci numbers. O(log n), with only addition and subtraction to find the probe.
- A **unimodal** function goes strictly one way and then strictly the other way. It has exactly one peak (or one valley).
- **Ternary search** probes two points, `m1 < m2`. For a peak: if `f(m1) < f(m2)`, drop everything up to `m1`. Otherwise drop everything from `m2`.
- On real numbers, run a **fixed number of iterations**, such as 100.
- On integers, stop when 3 or fewer candidates remain and check them. Comparing `f(mid)` with `f(mid + 1)` needs fewer calls.
- **Golden section search** is ternary search that reuses one probe, so each step needs only one new evaluation.
- **Flat parts away from the best value break ternary search.**
- **Mountain array:** find the peak, search the rising side, then the falling side.

## How to recognize it

Ask these four questions. Four times yes means plain binary search is enough.

1. Is there an order that lets one probe (one look) rule out many positions: sorted, or rising then falling? If no, use linear search (or prepare the data first).
2. Can you read any position directly? If you can only walk forward, as in a linked list, use linear search.
3. Do you know where the range ends? If no, use exponential search to find an end.
4. Do the values only go up? If they go up and then down, plain binary search on the values is not enough. Find the peak first, or use ternary search.

| Words in the problem | What they tell you |
|---|---|
| "unsorted", "search once", "small list" | Linear search |
| "unknown size", "infinite array", "you cannot ask for the length" | Exponential search |
| "the target is usually near the start" | Exponential search |
| "sorted, and the keys are evenly spread" | Interpolation search is an option |
| "moving forward is cheap, moving back is expensive" | Jump search: you step back only once |
| "mountain array", "increases then decreases", "bitonic" | Find the peak by comparing `mid` with `mid + 1`, or use ternary search |
| "unimodal", "convex", "find the x that makes f(x) smallest" | Ternary search (or golden section) |
| "within 1e-6", one real variable, one best point | Ternary search on real numbers |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| A sorted array with a known size and nothing special | [Binary search basics](06-binary-search-basics.md) | It is simple, O(log n), and in the C++ library. |
| "smallest capacity (or speed) such that it is possible" | [Binary search on the answer](07-binary-search-on-answer.md) | The yes or no answers are monotonic: all no, then all yes. There is no peak. |
| Unsorted data and many lookups | [A hash table](../02-arrays-strings-hashing/03-hash-tables-from-zero.md), or sort once and binary search | Repeating a linear search costs O(n) every time. |
| An array with many peaks, and any one peak is fine | [Binary search basics](06-binary-search-basics.md) (peaks) | Follow the rising slope. Ternary search needs a single peak. |
| Many peaks, need the highest | Check every element | No probe can rule out a side. |
| "minimize the sum of distances to x" on a line | [The median](03-quick-sort-and-quickselect.md) | The best x is known directly. |

## 1. The idea in plain English

Think of looking for a word in a paper dictionary.

- Read every page from the start: **linear search**.
- Flip 50 pages at a time until you pass the word, then go back: **jump search**.
- Look at page 1, 2, 4, 8, until you pass it: **exponential search**.
- For "apple", open near the front, not in the middle: **interpolation search**.

Every search keeps a set of places where the answer can still be. A **probe** is one look at one place. The methods differ in **which place they probe next**.

Here they all look for `23` in the same array, using the code in this chapter and the usual binary search.

```text
index:  0  1  2   3   4   5   6   7
nums : [2, 5, 8, 12, 16, 23, 38, 56]
```

| Method | Needs | Time | Indexes probed here |
|---|---|---|---|
| Linear | nothing | O(n) | 0, 1, 2, 3, 4, 5 |
| Binary | sorted, known size | O(log n) | 3, 5 |
| Jump, block size 2 | sorted | O(sqrt n) | 1, 3, 5, then 4, 5 |
| Exponential | sorted, any size | O(log p), p = target's position | 1, 2, 4, then 6, 5, 4, last check 5 |
| Interpolation | sorted numbers | O(log log n) average on uniform keys, O(n) worst | 2, 4, 5 |
| Fibonacci | sorted, known size | O(log n) | 4, 7, 5, last check 5 |

**Binary search is the default for sorted data.** The others need a special reason.

## 2. Linear search and sentinel search

**Linear search** compares each item with the target until it finds it or runs out. It works on unsorted arrays, linked lists and values that arrive one at a time. If the target is equally likely to be at each of the n positions, it needs (n + 1) / 2 comparisons on average. If it is absent, it needs n.

The usual loop makes **two checks** per item: "am I still inside the array?" and "is this the target?". **Sentinel search** removes the first check. A **sentinel** is a value you place yourself, so that a loop is sure to stop. Here you write the target into the last slot, and put the old value back afterwards.

```text
find 5 in [4, 9, 2, 7]
  save last = 7, write the target   [4, 9, 2, 5]
  walk: 4, 9, 2, 5                  stop at index 3
  restore                           [4, 9, 2, 7]
  index 3 is the last slot, and last (7) is not 5   -> -1
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int linearSearch(const vector<int>& nums, int target) {
    for (int i = 0; i < (int)nums.size(); i++) {
        if (nums[i] == target) return i;
    }
    return -1;
}

// Changes the array for a moment, so it cannot take a const vector.
int sentinelSearch(vector<int>& nums, int target) {
    int n = nums.size();
    if (n == 0) return -1;      // there is no last slot to write into
    int last = nums[n - 1];
    nums[n - 1] = target;       // now the loop must stop inside the array
    int i = 0;
    while (nums[i] != target) i++;
    nums[n - 1] = last;
    if (i < n - 1 || last == target) return i;
    return -1;
}

int main() {
    vector<int> nums = {4, 9, 2, 7};
    assert(linearSearch(nums, 2) == 2 && sentinelSearch(nums, 2) == 2);
    assert(linearSearch(nums, 7) == 3 && sentinelSearch(nums, 7) == 3);    // real last item
    assert(linearSearch(nums, 5) == -1 && sentinelSearch(nums, 5) == -1);
    assert((nums == vector<int>{4, 9, 2, 7}));                             // restored
    vector<int> empty;
    assert(linearSearch(empty, 1) == -1 && sentinelSearch(empty, 1) == -1);
    cout << "All tests passed\n";
}
```

The cost stays O(n). The price: the array must be writable, and no other thread may use it during the search.

## 3. Four ways to choose the next probe

All four need a **sorted** array that you can index.

### Jump search: why blocks of size sqrt(n)

Pick a block size `m`. While the **last** item of a block is smaller than the target, skip the whole block. Then scan one block. In the worst case that is about `n / m` jumps plus `m` steps. The sum is smallest when the two parts are equal, at `m = sqrt(n)`. It is slower than binary search, but it goes **backwards only once**.

### Exponential search: why O(log p)

Probe indexes 1, 2, 4, 8, ... while the value there is smaller than the target. Then binary search between the last two probes. Let `p` be the first index whose value is at least the target. About log2(p) doublings pass `p`. The range left has about `p` items at most, so binary search also takes about log2(p) probes. The array length does not appear.

### Interpolation search: guess the position

The values run from 10 at index 0 to 50 at index 7, and you want 41. It is 31/40 of the way from 10 to 50, so guess 31/40 of the way from index 0 to index 7.

```text
pos = low + (target - nums[low]) * (high - low) / (nums[high] - nums[low])
```

If the values grow at a steady rate, the guess is very close. If they grow unevenly, each guess may remove only one item.

### Fibonacci search: split without division

In the Fibonacci numbers 1, 1, 2, 3, 5, 8, 13, ... each is the sum of the two before it. So a range of size F(k) splits exactly into parts of sizes F(k-2) and F(k-1): 8 = 3 + 5, then 5 = 2 + 3. You find every probe with addition and subtraction only. The worst case needs more probes than binary search (about 1.44 times log2 n).

## 4. Ternary search: finding a peak

A function or array is **unimodal** when it rises strictly up to one peak and then falls strictly. (The upside-down case, falling and then rising, has one valley.) A rising or falling line also counts: its peak is at one end.

```text
index:  0  1  2  3  4  5  6  7
f    : [1, 4, 6, 9, 8, 5, 3, 2]
              m1       m2
```

One value tells you nothing here. Is `6` before or after the peak? So you probe **two** points, `m1 < m2`, and compare them.

| You see | What you know | Why | Keep |
|---|---|---|---|
| `f(m1) < f(m2)` | The peak is right of `m1` | If the peak were at `m1` or left of it, both probes would be on the falling side, so `f(m1) > f(m2)` | Everything after `m1` |
| `f(m1) > f(m2)` | The peak is left of `m2` | The mirror of the row above | Everything before `m2` |
| `f(m1) = f(m2)` | The peak is between them | Points on the same side always differ | Either rule is safe |

In the picture, `f(m1) = 6` is larger than `f(m2) = 5`, so index 5 and everything after it goes. With `m1` and `m2` one third in from each end, every step removes at least about a third of the range. **Ternary** means "in three parts". For a valley, flip the comparison.

## 5. Real numbers, integers and golden section

**Real numbers.** You shrink the range a fixed number of times, so the loop cannot run forever. After 100 steps the length is multiplied by (2/3)^100, far below the precision of a `double`.

Near a smooth peak the curve is almost flat. So very close points give the same `double` value. Expect the **position** `x` to be right to only about 1e-8 for values near 1. The **height** `f(x)` is much more accurate.

**Golden section idea.** Ternary search throws away both values after each step. Place the probes by the golden ratio instead. Let `r = 0.618...`, the number with `r * r = 1 - r`.

```text
range [0, 1]:        probes at 0.382 and 0.618
keep  [0, 0.618]:    new probes at 0.236 and 0.382
                     0.382 was already evaluated
```

One old probe lands exactly where the new range needs one. So each step costs **one** new evaluation and keeps 62% of the range. To shrink a range a million times, golden section needs about 30 evaluations and ternary search about 70. This matters if evaluation is slow.

**Integers.** On integer positions, ternary search stops at 3 candidates and checks them (see P6). It also finds the minimum of a **convex** function: one whose step `f(x + 1) - f(x)` never gets smaller as `x` grows. Such a function can be flat only **at the bottom**. So you may also binary search for the first `x` with `f(x + 1) >= f(x)`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Position of the peak of a unimodal function on [low, high].
double ternaryMax(const function<double(double)>& f, double low, double high) {
    for (int step = 0; step < 100; step++) {
        double m1 = low + (high - low) / 3, m2 = high - (high - low) / 3;
        if (f(m1) < f(m2)) low = m1;
        else high = m2;
    }
    return (low + high) / 2;
}

double goldenMax(const function<double(double)>& f, double low, double high) {
    const double r = (sqrt(5.0) - 1) / 2;
    double m1 = high - r * (high - low), m2 = low + r * (high - low);
    double f1 = f(m1), f2 = f(m2);
    for (int step = 0; step < 60; step++) {
        if (f1 < f2) {          // keep [m1, high]; the old m2 becomes the new m1
            low = m1;
            m1 = m2, f1 = f2;
            m2 = low + r * (high - low), f2 = f(m2);
        } else {                // keep [low, m2]; the old m1 becomes the new m2
            high = m2;
            m2 = m1, f2 = f1;
            m1 = high - r * (high - low), f1 = f(m1);
        }
    }
    return (low + high) / 2;
}

int main() {
    auto hill = [](double x) { return 5 - (x - 2) * (x - 2); };
    assert(fabs(ternaryMax(hill, -10, 10) - 2) < 1e-6);
    assert(fabs(goldenMax(hill, -10, 10) - 2) < 1e-6);
    auto line = [](double x) { return x; };              // peak at the right end
    assert(fabs(ternaryMax(line, 0, 1) - 1) < 1e-6 && fabs(goldenMax(line, 0, 1) - 1) < 1e-6);
    cout << "All tests passed\n";
}
```

## 6. Solved problems

### P1. Jump search (Classic, Easy)

**Problem:** Find a target in a sorted array by jumping in blocks of size sqrt(n). Return the first index that holds it, or `-1`.

**Example:** `nums = [2, 5, 8, 12, 16, 23, 38, 56]`, `target = 23` gives `5`.

**Pattern:** Sqrt decomposition

**How to recognize it:** The array is sorted, and the question limits how you may move: many jumps forward are fine, but you should go back at most once.

**Brute force:** Linear search, O(n).

**Key idea:** The last item of a block is its largest. If it is smaller than the target, the whole block is useless.

**Dry run:** n = 8, so the block size is 2 (the square root, rounded down).

| Block | Last value read | Smaller than 23? | Action |
|---|---|---|---|
| indexes 0 to 1 | 5 | yes | jump |
| indexes 2 to 3 | 12 | yes | jump |
| indexes 4 to 5 | 23 | no | scan this block: 16, then 23. Return 5 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int jumpSearch(const vector<int>& nums, int target) {
    int n = nums.size();
    int block = max(1, (int)sqrt((double)n));   // at least 1, so the loop moves
    int start = 0;
    while (start < n && nums[min(start + block, n) - 1] < target) start += block;
    for (int i = start; i < min(start + block, n); i++) {
        if (nums[i] >= target) return nums[i] == target ? i : -1;
    }
    return -1;
}

int main() {
    vector<int> nums = {2, 5, 8, 12, 16, 23, 38, 56};
    assert(jumpSearch(nums, 23) == 5);
    assert(jumpSearch(nums, 1) == -1 && jumpSearch(nums, 13) == -1 && jumpSearch(nums, 99) == -1);
    assert(jumpSearch({}, 5) == -1 && jumpSearch({2}, 2) == 0);
    assert(jumpSearch({1, 4, 4, 4, 4, 9}, 4) == 1);   // duplicates cross a block border
    cout << "All tests passed\n";
}
```

**Complexity:** O(sqrt n) time: about sqrt(n) jumps at most, then one block. O(1) space.

### P2. Exponential search (Classic, Easy)

**Problem:** Find a target in a sorted array so that the cost depends on where the target is, not on the array length. Return the first index that holds it, or `-1`.

**Example:** `nums = [2, 5, 8, 12, 16, 23, 38, 56]`, `target = 12` gives `3`.

**Pattern:** Binary search on index

**How to recognize it:** The array is huge or has no known end, or the target is expected near the front.

**Brute force:** Linear search, O(p) for a target at position p.

**Key idea:** Double the bound until it passes the target. Then binary search only up to that bound.

**Dry run:** reads 1 and 2 give 5 and 8, both below 12. Read 4 gives 16: stop. Binary search from 2 to 4: read 3 (12, `high = 3`), read 2 (8, `low = 3`). Index 3 holds 12.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int exponentialSearch(const vector<int>& nums, int target) {
    long long n = nums.size();
    long long bound = 1;                        // long long: doubling cannot overflow
    while (bound < n && nums[bound] < target) bound *= 2;
    // The first index with a value >= target is now between bound / 2 and min(bound, n).
    long long low = bound / 2, high = min(bound, n);
    while (low < high) {
        long long mid = low + (high - low) / 2;
        if (nums[mid] < target) low = mid + 1;
        else high = mid;
    }
    return low < n && nums[low] == target ? (int)low : -1;
}

int main() {
    vector<int> nums = {2, 5, 8, 12, 16, 23, 38, 56};
    assert(exponentialSearch(nums, 12) == 3);
    for (int i = 0; i < 8; i++) assert(exponentialSearch(nums, nums[i]) == i);
    assert(exponentialSearch(nums, 1) == -1 && exponentialSearch(nums, 99) == -1);
    assert(exponentialSearch({}, 3) == -1 && exponentialSearch({3}, 3) == 0);
    assert(exponentialSearch({1, 7, 7, 7, 7}, 7) == 1);     // first copy
    cout << "All tests passed\n";
}
```

**Complexity:** O(log p) time, where p is the first index with a value at least the target (or n if there is none): about log2(p) doublings and log2(p) halvings. For p = 0 or 1 it is O(1). O(1) space.

**Follow-up:** "You search many increasing targets." Start at the previous result and double the **distance** from there. This is called galloping.

### P3. Search in a Sorted Array of Unknown Size ([LeetCode 702](https://leetcode.com/problems/search-in-a-sorted-array-of-unknown-size/), Medium, Premium)

**Problem:** A hidden array is sorted in strictly increasing order. `reader.get(i)` returns the value at index `i`, or `2^31 - 1` if `i` is past the end. Return the index of `target`, or `-1`, in O(log n) time. The array is not empty, and its values and `target` are between -10^4 and 10^4.

**Example:** `secret = [1, 4, 6, 9, 13, 18]`, `target = 18` gives `5`.

**Pattern:** Binary search on index, Interactive problem

**How to recognize it:** The data is sorted, but there is no length. Binary search needs a right end, so you must find one first.

**Brute force:** Read indexes 0, 1, 2, ... in order. O(n) calls.

**Key idea:** A read past the end returns a number larger than any target. So imagine the array continues forever with huge values. It is still sorted, and exponential search works without any special case.

**Dry run:** indexes 1, 2 and 4 hold 4, 6 and 13, all below 18. Index 8 is past the end, so it reads as huge: stop. Binary search from 4 to 8: index 6 (huge, `high = 6`), 5 (18, `high = 5`), 4 (13, `low = 5`). Index 5 holds 18.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// A local stand-in for the judge's interface.
class ArrayReader {
    vector<int> secret;
public:
    explicit ArrayReader(vector<int> values) : secret(move(values)) {}
    int get(int index) const { return index < (int)secret.size() ? secret[index] : INT_MAX; }
};

class Solution {
public:
    int search(const ArrayReader& reader, int target) {
        int high = 1;
        while (reader.get(high) < target) high *= 2;   // a read past the end stops this
        int low = high / 2;
        while (low < high) {                           // first index with value >= target
            int mid = low + (high - low) / 2;
            if (reader.get(mid) < target) low = mid + 1;
            else high = mid;
        }
        return reader.get(low) == target ? low : -1;
    }
};

int main() {
    Solution solution;
    ArrayReader reader({1, 4, 6, 9, 13, 18});
    assert(solution.search(reader, 18) == 5);
    assert(solution.search(reader, 1) == 0);
    assert(solution.search(reader, 7) == -1);     // between two values
    assert(solution.search(reader, 20) == -1);    // larger than everything
    assert(solution.search(ArrayReader({5}), 5) == 0);   // one item
    cout << "All tests passed\n";
}
```

**Complexity:** O(log p) calls and time, where p is the first index whose value is at least the target. p is at most n. O(1) space.

**Follow-up:** "Can you find a right end without doubling?" Yes, here. The values are different integers, so `secret[k] >= secret[0] + k`. The target cannot be past index `target - secret[0]`. Doubling is still better when p is small.

### P4. Interpolation search (Classic, Medium)

**Problem:** Find a target in a sorted array of integers by guessing its position from its value. Return any index that holds it, or `-1`.

**Example:** `nums = [10, 12, 15, 21, 30, 33, 41, 50]`, `target = 41` gives `6`.

**Pattern:** Binary search on index

**How to recognize it:** The keys are numbers that grow at a fairly steady rate, such as evenly issued IDs or uniformly random keys, and each read is costly.

**Brute force:** Linear search, O(n).

**Key idea:** Draw a straight line between the two ends of the range, and probe where that line reaches the target.

**Dry run:**

| low | high | Guess | Value | Action |
|---|---|---|---|---|
| 0 | 7 | 0 + 31 * 7 / 40 = 5 | 33 | smaller, low = 6 |
| 6 | 7 | 6 + 0 * 1 / 9 = 6 | 41 | found |

A bad input: search `7` in `[1, 2, 3, 4, 5, 6, 7, 1000]`. The huge last value makes every guess land on `low`, so it probes indexes 0 to 6 one by one.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int interpolationSearch(const vector<int>& nums, int target) {
    int low = 0, high = (int)nums.size() - 1;
    // The range test keeps the guess inside [low, high].
    while (low <= high && nums[low] <= target && target <= nums[high]) {
        if (nums[low] == nums[high]) return low;          // avoids dividing by zero
        long long part = (long long)target - nums[low];
        long long whole = (long long)nums[high] - nums[low];
        int pos = low + (int)(part * (high - low) / whole);
        if (nums[pos] < target) low = pos + 1;
        else if (nums[pos] > target) high = pos - 1;
        else return pos;
    }
    return -1;
}

int main() {
    vector<int> nums = {10, 12, 15, 21, 30, 33, 41, 50};
    assert(interpolationSearch(nums, 41) == 6);
    assert(interpolationSearch(nums, 5) == -1 && interpolationSearch(nums, 99) == -1);
    assert(interpolationSearch(nums, 31) == -1);
    assert(interpolationSearch({1, 2, 3, 4, 5, 6, 7, 1000}, 7) == 6);   // slow but correct
    assert(interpolationSearch({}, 1) == -1);
    assert(interpolationSearch({5, 5, 5}, 5) == 0 && interpolationSearch({5, 5, 5}, 4) == -1);
    assert(interpolationSearch({INT_MIN, 0, INT_MAX}, INT_MAX) == 2);   // large differences
    cout << "All tests passed\n";
}
```

**Complexity:** O(log log n) probes on average when the keys are uniformly random. O(n) in the worst case. O(1) space.

**Follow-up:** "How do you remove the O(n) worst case?" Take a normal middle probe after every interpolation probe. The range then halves at least every two probes, so the worst case is O(log n).

### P5. Fibonacci search (Classic, Medium)

**Problem:** Find a target in a sorted array, choosing probe positions with Fibonacci numbers and no division. Return the first index that holds it, or `-1`.

**Example:** `nums = [10, 22, 35, 40, 45, 50, 80, 82]`, `target = 80` gives `6`.

**Pattern:** Binary search on index

**How to recognize it:** The question names it, or forbids division when computing the probe.

**Key idea:** Let `size` be a Fibonacci number F(k). Keep this true: the first index with a value at least the target is among the `size` positions after `offset`. Probe `offset + F(k-2)`. If that value is smaller, move `offset` there, and F(k-1) positions remain. Otherwise F(k-2) positions remain. Indexes past the end count as huge values.

**Dry run:** n = 8. The answer can be 0 to 8 (8 means "no such index"), so start with the first Fibonacci number that is at least 9, which is 13.

| size | offset | Positions | Probe | Value | Action |
|---|---|---|---|---|---|
| 13 | -1 | 0 to 12 | -1 + 5 = 4 | 45 | smaller: offset = 4, size = 8 |
| 8 | 4 | 5 to 12 | 4 + 3 = 7 | 82 | not smaller: size = 3 |
| 3 | 4 | 5 to 7 | 4 + 1 = 5 | 50 | smaller: offset = 5, size = 2 |
| 2 | 5 | 6 to 7 | 5 + 1 = 6 | 80 | not smaller: size = 1 |

One position is left, `offset + 1 = 6`, and it holds 80.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int fibonacciSearch(const vector<int>& nums, int target) {
    long long n = nums.size();
    long long small = 0, middle = 1, size = 1;       // F(k-2), F(k-1), F(k)
    while (size < n + 1) {
        small = middle;
        middle = size;
        size = small + middle;
    }
    long long offset = -1;                           // the answer is in (offset, offset + size]
    while (size > 1) {
        long long probe = offset + small;
        if (probe < n && nums[probe] < target) {     // keep the right part, size F(k-1)
            offset = probe;
            size = middle;
            middle = small;
            small = size - middle;
        } else {                                     // keep the left part, size F(k-2)
            size = small;
            middle = middle - small;
            small = size - middle;
        }
    }
    long long found = offset + 1;
    return found < n && nums[found] == target ? (int)found : -1;
}

int main() {
    assert(fibonacciSearch({10, 22, 35, 40, 45, 50, 80, 82}, 80) == 6);
    assert(fibonacciSearch({}, 4) == -1);
    assert(fibonacciSearch({4}, 4) == 0 && fibonacciSearch({4}, 5) == -1);
    assert(fibonacciSearch({1, 3, 3, 3, 3, 3, 8}, 3) == 1);       // first copy
    assert(fibonacciSearch({1, 4, 9}, 10) == -1 && fibonacciSearch({1, 4, 9}, 0) == -1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(log n) time, because each step moves at least one place down the Fibonacci sequence, and F(k) grows exponentially. O(1) space.

### P6. Ternary search on a unimodal array (Classic, Medium)

**Problem:** A non-empty array rises strictly to a peak and then falls strictly. Either side may be empty. Return the index of the peak.

**Example:** `nums = [1, 3, 6, 10, 14, 12, 7, 2]` gives `4`.

**Pattern:** Ternary search

**How to recognize it:** The values go up and then down, and you want the turning point. There is no target to compare with.

**Brute force:** Scan for the maximum, O(n).

**Key idea:** Compare two inner points. The smaller one, with everything on its outer side, cannot contain the peak.

**Dry run:**

| low | high | m1, m2 | Values | Action |
|---|---|---|---|---|
| 0 | 7 | 2, 5 | 6, 12 | `m1` is smaller: low = 3 |
| 3 | 7 | 4, 6 | 14, 7 | `m1` is not smaller: high = 5 |
| 3 | 5 | none | 10, 14, 12 | 3 candidates: check them all. Peak at 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int peakIndex(const vector<int>& nums) {
    int low = 0, high = (int)nums.size() - 1;
    while (high - low > 2) {                      // so third >= 1 and m1 < m2
        int third = (high - low) / 3;
        int m1 = low + third, m2 = high - third;
        if (nums[m1] < nums[m2]) low = m1 + 1;    // m1 is not the peak: skip it too
        else high = m2 - 1;
    }
    int best = low;
    for (int i = low + 1; i <= high; i++) {
        if (nums[i] > nums[best]) best = i;
    }
    return best;
}

int main() {
    assert(peakIndex({1, 3, 6, 10, 14, 12, 7, 2}) == 4);
    assert(peakIndex({5}) == 0);
    assert(peakIndex({1, 2, 3}) == 2 && peakIndex({3, 2, 1}) == 0);   // one side only
    assert(peakIndex({1, 3, 5, 9, 5, 3, 1}) == 3);    // m1 and m2 are equal at first
    assert(peakIndex({1, 2}) == 1 && peakIndex({2, 1}) == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** O(log n) time, because each step keeps about two thirds of the range or less. O(1) space.

**Follow-up:** "Can you use fewer reads?" Yes. Compare `nums[mid]` with `nums[mid + 1]`. If it rises, the peak is to the right. That removes **half** the range for two reads, instead of one third. For an integer array, prefer it.

### P7. Find in Mountain Array ([LeetCode 1095](https://leetcode.com/problems/find-in-mountain-array/), Hard)

**Problem:** A mountain array has at least 3 items, rises strictly to one peak that is not at an end, and then falls strictly. You can only call `get(i)` and `length()`. Return the smallest index holding `target`, or `-1`, with at most 100 calls to `get`. The length is at most 10^4.

**Example:** `[1, 3, 5, 7, 6, 4, 3, 2]`, `target = 3` gives `1`. Index 6 also holds 3, but 1 is smaller.

**Pattern:** Binary search on index, Interactive problem

**How to recognize it:** "Mountain" means two sorted pieces joined at an unknown point. The call limit forbids a scan.

**Brute force:** Read indexes in order. Up to 10^4 calls.

**Key idea:** Do three binary searches. Find the peak. Search the rising side, which holds the smaller indexes. Only if that fails, search the falling side with the comparison reversed.

**Dry run:** on the example. In the peak search, `low = 0`, `high = 7`. At `mid = 3` it reads 7 and 6, falling, so `high = 3`. At `mid = 1` it reads 3 and 5, rising, so `low = 2`. At `mid = 2` it reads 5 and 7, so `low = 3`: the peak. The rising side is indexes 0 to 3. Its first read, at index 1, is 3. Return 1.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// A stand-in for the judge's interface. It also counts the calls.
class MountainArray {
    vector<int> values;
public:
    int calls = 0;
    explicit MountainArray(vector<int> v) : values(move(v)) {}
    int get(int index) { calls++; return values[index]; }
    int length() { return values.size(); }
};

class Solution {
public:
    int findInMountainArray(int target, MountainArray& mountainArr) {
        int n = mountainArr.length();
        int low = 0, high = n - 1;
        while (low < high) {                        // find the peak
            int mid = low + (high - low) / 2;       // mid < high, so mid + 1 exists
            if (mountainArr.get(mid) < mountainArr.get(mid + 1)) low = mid + 1;
            else high = mid;
        }
        int peak = low;
        int index = searchSide(mountainArr, target, 0, peak, true);
        if (index != -1) return index;
        return searchSide(mountainArr, target, peak + 1, n - 1, false);
    }

private:
    int searchSide(MountainArray& arr, int target, int low, int high, bool rising) {
        while (low <= high) {
            int mid = low + (high - low) / 2;
            int value = arr.get(mid);
            if (value == target) return mid;        // a strict side holds a value only once
            if ((value < target) == rising) low = mid + 1;   // the target is to the right
            else high = mid - 1;
        }
        return -1;
    }
};

int find(const vector<int>& values, int target) {
    MountainArray arr(values);
    return Solution().findInMountainArray(target, arr);
}

int main() {
    assert(find({1, 3, 5, 7, 6, 4, 3, 2}, 3) == 1);
    assert(find({1, 3, 5, 7, 6, 4, 3, 2}, 4) == 5);    // only on the falling side
    assert(find({1, 3, 5, 7, 6, 4, 3, 2}, 7) == 3);    // the peak itself
    assert(find({0, 5, 1}, 9) == -1);                  // smallest size, absent
    vector<int> big;                                   // largest size, to count the calls
    for (int i = 0; i < 10000; i++) big.push_back(i < 5000 ? 2 * i : 2 * (10000 - i) - 1);
    for (auto [target, index] : {pair{0, 0}, pair{9999, 5000}, pair{1, 9999}, pair{20000, -1}}) {
        MountainArray arr(big);
        assert(Solution().findInMountainArray(target, arr) == index && arr.calls <= 56);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(log n) time and calls. For n = 10^4, the peak search takes at most 14 steps of 2 calls, and each side search at most 14 calls: 56 in total, under the limit of 100. O(1) space.

**Follow-up:** "How would you use fewer calls?" Save every value you read in a hash map, so that no index is asked twice.

## Common pitfalls

1. **Ternary search on flat parts.** In `[2, 2, 2, 2, 2, 3, 1]`, the first probes both read 2. The code of P6 then drops the right side, and the peak with it. Use it only on strictly unimodal data, or to find the bottom of convex data.
2. **`low = m1` and `high = m2` on integers.** When `high - low < 3`, the third is 0, so `m1 = low` and `m2 = high`. Nothing changes and the loop never ends. Skip past the probe, and stop at 3 candidates.
3. **`while (high - low > 1e-12)` on large doubles.** Near 1,000,000, neighbouring `double` values are about 1e-10 apart, so the gap may never get that small. Use a fixed number of iterations.
4. **Interpolation without its guards.** Without the test `nums[low] <= target <= nums[high]`, the guess can fall outside the array. With equal end values you divide by zero. In `int`, the product can overflow.
5. **Reading before the bound check.** `while (nums[bound] < target && bound < n)` reads outside the array. Write `bound < n` first.
6. **A careless sentinel.** If you forget to restore the last item, you have damaged the data. If you do not check the saved value, a missing target looks found at index n - 1.

## Practice list

- [ ] [Valid Mountain Array](https://leetcode.com/problems/valid-mountain-array/) (LeetCode 941, Easy): walk up, then down.
- [ ] [Peak Index in a Mountain Array](https://leetcode.com/problems/peak-index-in-a-mountain-array/) (LeetCode 852, Medium): compare neighbours.
- [ ] [Find Peak Element](https://leetcode.com/problems/find-peak-element/) (LeetCode 162, Medium): many peaks, so follow the rising side.
- [ ] [Find Positive Integer Solution for a Given Equation](https://leetcode.com/problems/find-positive-integer-solution-for-a-given-equation/) (LeetCode 1237, Medium): a hidden increasing function.
- [ ] [Egg Drop With 2 Eggs and N Floors](https://leetcode.com/problems/egg-drop-with-2-eggs-and-n-floors/) (LeetCode 1884, Medium): jump search with jumps that shrink by one each time.
- [ ] [Find the Index of the Large Integer](https://leetcode.com/problems/find-the-index-of-the-large-integer/) (LeetCode 1533, Medium, Premium): compare two equal groups and keep one third.
- [ ] [Minimum Cost to Make Array Equal](https://leetcode.com/problems/minimum-cost-to-make-array-equal/) (LeetCode 2448, Hard): the cost is convex in the chosen value.

## Interview questions

<details>
<summary><strong>Q1. Binary search is O(log n). When would you use linear search?</strong></summary>

When data is unsorted and searched only once, because sorting alone costs O(n log n). Also when I cannot jump to an index, as in a linked list or a stream.

</details>

<details>
<summary><strong>Q2. Why is exponential search O(log p) and not O(log n)?</strong></summary>

The bound doubles only until it passes the target, about log2(p) steps. The range left is at most about p long, which costs another log2(p). When p is small this beats binary search. When p is close to n it makes about twice as many probes.

</details>

<details>
<summary><strong>Q3. Is ternary search faster than binary search on a sorted array, because it keeps only one third?</strong></summary>

No. It has fewer steps, log3(n), but each needs up to two comparisons: about 2 log3(n), or 1.26 log2(n), against log2(n). Ternary search is for a peak, where binary search on the values does not apply.

</details>

<details>
<summary><strong>Q4. When is interpolation search a bad choice?</strong></summary>

When the keys are unevenly spread, because it can fall to O(n) probes. I use it only when reads are costly and I know the key spread.

</details>
