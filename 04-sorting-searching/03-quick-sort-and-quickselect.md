# Quick Sort and Quickselect

> **Level:** Intermediate · **Priority:** T1 · **Time:** 240 min · **Read first:** [Recursion from zero](../06-recursion-backtracking-greedy/01-recursion-from-zero.md), [Merge sort](02-merge-sort.md) · **Next:** [Counting, radix and bucket sort](04-non-comparison-sorts.md)

Quick sort sorts an array in place by splitting it around one chosen value. Quickselect uses the same split to find the k-th smallest element in O(n) time on average. Interviewers ask you to write both, to name the worst case, and to say how you avoid it.

## Quick revision

- **Partition** means: pick a value (the **pivot**) and move smaller values before larger ones. It takes O(n) time and works in place.
- **Quick sort:** partition, then sort the two sides. O(n log n) on average, O(n^2) in the worst case. **Not stable** (equal items may change their order).
- **Lomuto:** the pivot is the last element. One pointer scans, one marks the end of the "smaller" zone. The pivot ends in its final place.
- **Hoare:** two pointers move toward each other. It returns a split point `p`. Recurse on `[lo, p]` and `[p+1, hi]`.
- **Random pivot:** no fixed input is always bad. The expected time is O(n log n) when values are different.
- **Many equal values** break the two-way Lomuto scheme. Use a **three-way partition**: `<`, `==`, `>`.
- **Dutch national flag:** that partition for three kinds of items. One pass, O(1) space.
- **Quickselect:** partition, then continue in only the side that holds the wanted index. O(n) on average, O(n^2) worst case.
- The k-th **largest** item has index `n - k` in ascending order. The k-th **smallest** has index `k - 1`.
- **Median of medians** picks a pivot that guarantees O(n) worst case. It is slower in practice, so it is mostly theory.
- C++: `nth_element` does selection for you. `sort` guarantees O(n log n) comparisons. Common libraries use **introsort** for it.
- **Introsort:** quick sort that switches to heap sort when the recursion gets too deep.
- Recurse on the smaller side and loop on the larger side. Then the stack is O(log n).
- The **median** minimizes the sum of `|a[i] - x|`.
- **Arrays:** quick sort fits well. **Linked lists:** merge sort fits better.

## How to recognize it

You rarely get a problem that says "use quick sort". You get a problem where **partition** or **selection** is enough. Ask these four questions.

1. Do you need only one position of the sorted order (k-th, median, top k in any order), or only groups around a value?
2. Is all the data in an array at the same time?
3. May you reorder that array, or a copy of it?
4. Is O(n) **on average** good enough?

If all four answers are yes, use quickselect or one partition pass. If you need the whole array in order, call `std::sort`, or write quick sort if the interviewer asks for it.

| Words in the problem | What they tell you |
|---|---|
| "k-th largest", "k-th smallest" in an unsorted array | Quickselect, target index `n - k` or `k - 1` |
| "the k closest", "k most frequent", "in any order" | Quickselect on a key, then take one side |
| "median" of an array | Quickselect with target `n / 2` (even n may also need `n / 2 - 1`) |
| "only 0, 1 and 2", "three colors", "sort in one pass" | Dutch national flag |
| "all items smaller than x before all others" | One partition pass |
| "do not use the library sort" | Quick sort with a random pivot, or [merge sort](02-merge-sort.md) |
| "minimum total moves to make all elements equal", step of +1 or -1 | The target is the median |
| "meet at one point on a line with the least total distance" | Median |
| "small, large, small, large" arrangement | Find the median, then place the two halves |
| "can you do better than O(n log n)?" after you sorted for one item | Quickselect |
| "using as few comparisons as possible" | Compare in pairs, or hold a tournament ([P1](#p1-minimum-and-maximum-in-3n2-comparisons-classic-easy), [P5](#p5-second-largest-in-n--log-n-comparisons-classic-medium)) |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Numbers keep arriving, report the k-th largest each time | [Min-heap of size k](../05-core-patterns/14-top-k-and-heaps.md) | Quickselect needs all the data and costs O(n) for every question. |
| n is huge, k is small, the data does not fit in memory | [Heap of size k](../05-core-patterns/14-top-k-and-heaps.md) | The heap keeps only k items and reads the data once. |
| Median of a stream | [Two heaps](../05-core-patterns/15-two-heaps.md) | It must be updated after each new item. |
| Equal items must keep their order | [Merge sort](02-merge-sort.md) or `stable_sort` | Partition swaps items over long distances. |
| O(n log n) must be guaranteed | [Merge sort](02-merge-sort.md) or [heap sort](../07-trees/11-heap-from-zero.md) | Plain quick sort has an O(n^2) worst case. |
| Sorting a linked list | [Merge sort](02-merge-sort.md) | A list has no indexes, and merging only changes pointers. |
| Values are integers in a small range | [Counting sort](04-non-comparison-sorts.md) | Counting needs no comparisons. |
| Values are exactly `1..n` | [Cyclic sort](../05-core-patterns/10-cyclic-sort.md) | Each value already tells you its index. |
| Minimize the sum of **squared** distances | The average (mean) | Squares punish large distances more, so the best point moves toward them. |

## 1. The idea in plain English

A teacher must line up a class by height. She picks one student. She says: "Shorter than this student, go to the left. The others, go to the right."

After this, the chosen student stands in the correct final place. No student ever needs to cross from one side to the other. So she can repeat the same rule inside the left group and inside the right group.

```text
nums = [5, 1, 4, 2, 3]        pivot = 3

after one partition:   [1, 2]   3   [5, 4]
                       smaller  ^    larger
                                final place

sort [1, 2] and [5, 4] the same way  ->  [1, 2, 3, 4, 5]
```

- The chosen value is the **pivot**.
- Rearranging the array around the pivot is called **partition**.
- **In place** means that you reorder inside the same array and use only a little extra memory.

**Quick sort** partitions and then handles **both** sides. **Quickselect** partitions and then handles **one** side, because it looks for only one position.

## 2. Lomuto partition, by hand

This is the shorter of the two classic schemes. The pivot is the **last** element. During the scan the array has four zones.

```text
 lo           i               j               hi
 [  < pivot   |  >= pivot     |  not seen yet  | pivot ]
```

- `j` scans from left to right.
- `i` is the first index of the ">= pivot" zone.
- When `a[j]` is smaller than the pivot, swap it with `a[i]` and move `i`. The "smaller" zone grows by one.
- At the end, swap the pivot with `a[i]`. Now it sits between the two zones.

**Dry run** on `a = [7, 2, 9, 4, 3, 5]`, with pivot 5.

| j | a[j] | Smaller than 5? | Action | i after | Array after |
|---|---|---|---|---|---|
| 0 | 7 | no | none | 0 | `[7, 2, 9, 4, 3, 5]` |
| 1 | 2 | yes | swap `a[0]`, `a[1]` | 1 | `[2, 7, 9, 4, 3, 5]` |
| 2 | 9 | no | none | 1 | `[2, 7, 9, 4, 3, 5]` |
| 3 | 4 | yes | swap `a[1]`, `a[3]` | 2 | `[2, 4, 9, 7, 3, 5]` |
| 4 | 3 | yes | swap `a[2]`, `a[4]` | 3 | `[2, 4, 3, 7, 9, 5]` |
| end | | | swap `a[3]`, `a[5]` | 3 | `[2, 4, 3, 5, 9, 7]` |

The pivot 5 is now at index 3. The left side `[2, 4, 3]` is not sorted yet, but every value in it belongs before 5.

## 3. Hoare partition, by hand

In Hoare's scheme, two pointers start outside the two ends and walk toward each other.

1. Move `i` right at least once, until `a[i] >= pivot`.
2. Move `j` left at least once, until `a[j] <= pivot`.
3. If the pointers have met or crossed, stop and return `j`.
4. Otherwise both items are on the wrong side. Swap them and repeat.

**Dry run** on `a = [5, 9, 2, 7, 3, 4]`, with pivot `a[0] = 5`.

| Round | i stops at | j stops at | Action | Array after |
|---|---|---|---|---|
| 1 | 0 (value 5) | 5 (value 4) | swap | `[4, 9, 2, 7, 3, 5]` |
| 2 | 1 (value 9) | 4 (value 3) | swap | `[4, 3, 2, 7, 9, 5]` |
| 3 | 3 (value 7) | 2 (value 2) | crossed, return 2 | `[4, 3, 2, 7, 9, 5]` |

The result: every item in `a[0..2]` is `<= 5`, and every item in `a[3..5]` is `>= 5`.

Look at the pivot. It ended at index 5, not at the split. **Hoare does not put the pivot in its final place.** So you recurse on `[lo, p]` and `[p+1, hi]`, and `p` stays inside the left part.

The pivot value must not be taken from `a[hi]`. With `[1, 2]` and pivot 2, the function would return `p = hi`. The call on `[lo, p]` would then be the same call again, forever.

| | Lomuto | Hoare |
|---|---|---|
| Pivot taken from | the end | the start, or the middle rounded down |
| Returns | the final index of the pivot | a split point |
| Recursive calls | `[lo, p-1]` and `[p+1, hi]` | `[lo, p]` and `[p+1, hi]` |
| Swaps on random data | more | fewer |
| All values equal | O(n^2) | splits near the middle, O(n log n) |
| Ease of writing | easier | easy to get wrong |

## 4. Quick sort in code

Stop if the range has fewer than two items. Otherwise pick a pivot, partition, and sort each side. All the work happens **before** the recursive calls. Merge sort is the opposite: it recurses first and does its work while merging.

Both versions below choose a random pivot. Section 5 explains why.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int randomIndex(int lo, int hi, mt19937& rng) {
    return uniform_int_distribution<int>(lo, hi)(rng);  // both ends included
}

int lomutoPartition(vector<int>& a, int lo, int hi) {
    int pivot = a[hi];  // a copy, because swaps will change the array
    int i = lo;         // first index of the ">= pivot" zone
    for (int j = lo; j < hi; j++) {
        if (a[j] < pivot) swap(a[i++], a[j]);
    }
    swap(a[i], a[hi]);  // the pivot goes between the two zones
    return i;
}

void quickSortLomuto(vector<int>& a, int lo, int hi, mt19937& rng) {
    if (lo >= hi) return;
    swap(a[randomIndex(lo, hi, rng)], a[hi]);  // move a random pivot to the end
    int p = lomutoPartition(a, lo, hi);
    quickSortLomuto(a, lo, p - 1, rng);  // a[p] is final, so leave it out
    quickSortLomuto(a, p + 1, hi, rng);
}

int hoarePartition(vector<int>& a, int lo, int hi) {
    int pivot = a[lo];
    int i = lo - 1, j = hi + 1;
    while (true) {
        do i++; while (a[i] < pivot);  // stop on equal values too, so duplicates get split
        do j--; while (a[j] > pivot);
        if (i >= j) return j;
        swap(a[i], a[j]);
    }
}

void quickSortHoare(vector<int>& a, int lo, int hi, mt19937& rng) {
    if (lo >= hi) return;
    swap(a[randomIndex(lo, hi, rng)], a[lo]);  // Hoare takes its pivot from the front
    int p = hoarePartition(a, lo, hi);
    quickSortHoare(a, lo, p, rng);  // p stays in the left part
    quickSortHoare(a, p + 1, hi, rng);
}

int main() {
    vector<int> a = {7, 2, 9, 4, 3, 5};
    assert(lomutoPartition(a, 0, 5) == 3);
    assert((a == vector<int>{2, 4, 3, 5, 9, 7}));  // the dry run in section 2

    vector<int> b = {5, 9, 2, 7, 3, 4};
    assert(hoarePartition(b, 0, 5) == 2);
    assert((b == vector<int>{4, 3, 2, 7, 9, 5}));  // the dry run in section 3

    mt19937 rng(12345);
    for (int test = 0; test < 600; test++) {
        int n = test % 30;  // includes the empty array
        vector<int> original(n);
        for (int& x : original) x = randomIndex(-5, 5, rng);  // many duplicates
        vector<int> expected = original;
        sort(expected.begin(), expected.end());

        vector<int> first = original, second = original;
        quickSortLomuto(first, 0, n - 1, rng);
        quickSortHoare(second, 0, n - 1, rng);
        assert(first == expected);
        assert(second == expected);
    }
    cout << "All tests passed\n";
}
```

**Why it is not stable.** Take the cards `(2, red)`, `(2, blue)`, `(1, green)` and sort by number. Lomuto uses `(1, green)` as the pivot. Nothing is smaller, so the last step swaps it with `(2, red)`. The order becomes green, blue, red. The two 2s have changed places.

## 5. Why the pivot choice matters

The cost of quick sort depends on how even the splits are. Each level of recursion costs O(n) for all its partitions together. So the number of levels decides the total.

```text
good pivots: halves                bad pivots: one side empty

          [8 items]                [8 items]
        /           \                  \
     [4]             [3]               [7]
    /   \           /   \                \
  [2]   [1]       [1]   [1]              [6]
                                           \
  about log2(n) levels                     ...  about n levels
```

**Worst case.** Use the last element as the pivot on the sorted array `[1, 2, 3, 4, 5]`. The pivot is the largest. One side gets four items and the other gets none. The next call repeats this. The partitions cost 4 + 3 + 2 + 1 comparisons. For n items that is n(n-1)/2, so O(n^2). The recursion also goes about n calls deep, which can overflow the call stack.

**A split does not need to be perfect.** If every pivot leaves at least one tenth of the items on each side, there are still only O(log n) levels. Only very uneven splits, again and again, are a problem.

| Pivot rule | Weak point |
|---|---|
| First or last element | Sorted and reversed inputs give O(n^2). These inputs are common. |
| Middle element | Handles sorted input well. An input can still be built to defeat it. |
| Median of first, middle and last | Better splits on ordinary data. An input can still be built to defeat it. |
| **Random element** | The bad case depends on luck, not on the input. This is the usual answer. |
| Median of medians (section 8) | Guaranteed good splits, but much extra work for each split. |

### Why a random pivot gives O(n log n)

Assume all values are different. Call the values by their sorted order: 1st, 2nd, and so on. Look at the i-th and j-th values, with i < j. There are `j - i + 1` values from one to the other.

These two are compared exactly when one of them is the **first** pivot chosen from that group, because a pivot is compared with its whole range. If a value strictly between them is chosen first, they go to different sides and never meet. Each member of the group is equally likely to be first. So the chance of a comparison is `2 / (j - i + 1)`.

For example, the 1st and 2nd values are always compared (chance 2/2). The 1st and 100th are compared with chance 2/100. Adding this chance over all pairs gives at most about `2 n ln n`. That is O(n log n) expected comparisons, for **every** input with different values.

"Expected" means the average over the random choices. A single unlucky run can still be slow, but on a large array this is very unlikely.

### Two things a random pivot does not fix

- **Equal values.** If all items are 7, every pivot is 7. Lomuto with `<` sends nothing to the smaller side. That is O(n^2). Use the three-way partition in the next section.
- **Stack depth.** To keep the stack small, make the recursive call on the **smaller** side only. Handle the larger side with a loop. Each recursive call gets at most half of the range, so the depth is at most about log2(n). This bounds the space, not the time. The next program does it.

## 6. Three-way partition and the Dutch national flag

Split the range into **three** zones: smaller than the pivot, equal to it, and larger. The equal zone is already in its final place. You never touch it again.

```text
pivot = 5
before:  [5, 2, 5, 8, 1, 5]
after:   [2, 1 | 5, 5, 5 | 8]
          < 5     == 5     > 5
```

The **Dutch national flag** problem asks you to arrange red, white and blue items in three blocks, in one pass. (The Dutch flag has three stripes.) It is the same partition with the pivot "white".

During the pass the range looks like this:

```text
 lo          lt          i              gt          hi
 [  < pivot  |  == pivot |  not seen yet |  > pivot  ]
```

| `a[i]` is | Action | Why |
|---|---|---|
| smaller | swap `a[lt]` and `a[i]`, then `lt++`, `i++` | The item that comes back to `i` is an equal one, or the same item. It needs no second look. |
| equal | `i++` | It is already in the right zone. |
| larger | swap `a[i]` and `a[gt]`, then `gt--`. **Do not move `i`** | The item that arrives from `gt` has not been checked. |

The loop ends when `i > gt`. Each step makes the "not seen yet" zone one shorter, so the pass is O(n). [P2](#p2-sort-colors-leetcode-75-medium) traces it step by step.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Returns the first and last index of the "== pivot" zone.
pair<int, int> threeWayPartition(vector<int>& a, int lo, int hi, int pivot) {
    int lt = lo, i = lo, gt = hi;
    while (i <= gt) {
        if (a[i] < pivot) swap(a[lt++], a[i++]);
        else if (a[i] > pivot) swap(a[i], a[gt--]);  // the new a[i] is still unchecked
        else i++;
    }
    return {lt, gt};
}

void quickSort(vector<int>& a, int lo, int hi, mt19937& rng) {
    while (lo < hi) {
        int pivot = a[uniform_int_distribution<int>(lo, hi)(rng)];  // a copy of the value
        auto [lt, gt] = threeWayPartition(a, lo, hi, pivot);
        if (lt - lo < hi - gt) {
            quickSort(a, lo, lt - 1, rng);  // recurse on the smaller side
            lo = gt + 1;                    // loop on the larger side
        } else {
            quickSort(a, gt + 1, hi, rng);
            hi = lt - 1;
        }
    }
}

int main() {
    vector<int> a = {5, 2, 5, 8, 1, 5};
    assert((threeWayPartition(a, 0, 5, 5) == pair<int, int>{2, 4}));
    assert((a == vector<int>{2, 1, 5, 5, 5, 8}));

    mt19937 rng(7);
    for (int test = 0; test < 600; test++) {
        vector<int> v(test % 40);
        for (int& x : v) x = uniform_int_distribution<int>(-4, 4)(rng);
        vector<int> expected = v;
        sort(expected.begin(), expected.end());
        quickSort(v, 0, (int)v.size() - 1, rng);
        assert(v == expected);
    }

    vector<int> same(200000, 7);  // one pass is enough: everything is "equal"
    quickSort(same, 0, (int)same.size() - 1, rng);
    assert(same == vector<int>(200000, 7));
    cout << "All tests passed\n";
}
```

## 7. Quickselect: the k-th element

**Goal:** find the value that would be at index `target` if the array were sorted. You do not need the rest in order.

After one partition, the pivot is at its final index `p`.

```text
if target == p:  the pivot is the answer
if target <  p:  look only in the left side
if target >  p:  look only in the right side
```

With a three-way partition, "the pivot" is the whole zone `lt..gt`. [P4](#p4-kth-largest-element-in-an-array-leetcode-215-medium) has that version in code.

**Dry run:** find the 2nd smallest value (`target = 1`) in `[7, 2, 9, 4, 3, 5]`. To keep it repeatable, use Lomuto with the last element as the pivot.

| Round | Range | Pivot | Array after partition | Pivot index | Next step |
|---|---|---|---|---|---|
| 1 | 0..5 | 5 | `[2, 4, 3, 5, 9, 7]` | 3 | 1 < 3, keep 0..2 |
| 2 | 0..2 | 3 | `[2, 3, 4, 5, 9, 7]` | 1 | found: the answer is 3 |

The values 9 and 7 were never sorted.

### Why it is O(n) on average

Suppose every pivot cuts the range in half. The work is `n + n/2 + n/4 + ...`, which is less than `2n`. Quick sort cannot drop a half, so it pays about `n` on each of its `log n` levels.

Random pivots are not perfect, but they are good enough. Assume different values (else use three-way):

1. Call a pivot **good** if it falls in the middle half of the sorted range. Then the next range has at most 3/4 of the items.
2. A random pivot is good with a chance of about 1/2. So you need about 2 partitions, on average, to get a good one.
3. The expected work is at most about `2n * (1 + 3/4 + 9/16 + ...)`. The sum in brackets is 4. So the total is at most about `8n`, which is O(n).

The worst case is still O(n^2): the pivot is the smallest or largest value every time.

## 8. Median of medians: O(n) in the worst case

Can you choose a pivot that is **always** reasonably good? Yes.

1. Cut the array into groups of 5.
2. Sort each group and take its middle value (its **median**). A group has a fixed size, so this costs O(1) for each group.
3. Find the median of those medians, by calling this same selection method.
4. Partition around that value, and continue as in quickselect.

**Why the pivot is good.** Draw each group as a sorted column. Order the columns by their medians. `P` is the median of medians.

```text
   a   a   a   .   .      smallest of each group on top
   a   a   a   .   .
   a   a  [P]  b   b      <- the five medians
   .   .   b   b   b
   .   .   b   b   b      largest of each group at the bottom

   a: surely <= P          b: surely >= P
```

In this picture of 25 items, at least 9 are `<= P` (counting `P`) and at least 9 are `>= P`. In general it is about 3n/10 on each side. So the side you continue in has at most about 7n/10 items.

The cost is `T(n) = T(n/5) + T(7n/10) + O(n)`. The first term finds the pivot, the second continues the search. Since `1/5 + 7/10 = 9/10`, the total work shrinks by a constant factor at each level. So `T(n)` is O(n). With groups of 3, the same argument gives `n/3 + 2n/3 = n`: nothing shrinks, and the proof fails.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Value at index k (0-based) of the sorted order. Requires 0 <= k < v.size().
int selectMoM(vector<int> v, int k) {
    int n = v.size();
    if (n <= 5) {
        sort(v.begin(), v.end());
        return v[k];
    }
    vector<int> medians;
    for (int start = 0; start < n; start += 5) {
        int end = min(start + 5, n);  // the last group may be shorter
        sort(v.begin() + start, v.begin() + end);
        medians.push_back(v[start + (end - start - 1) / 2]);
    }
    int middle = (int)medians.size() / 2;
    int pivot = selectMoM(move(medians), middle);

    vector<int> smaller, larger;
    for (int x : v) {
        if (x < pivot) smaller.push_back(x);
        else if (x > pivot) larger.push_back(x);
    }
    int below = smaller.size();
    int equal = n - below - (int)larger.size();
    if (k < below) return selectMoM(move(smaller), k);
    if (k < below + equal) return pivot;
    return selectMoM(move(larger), k - below - equal);
}

int main() {
    assert(selectMoM({7, 2, 9, 4, 3, 5}, 1) == 3);  // example from section 7
    assert(selectMoM({4}, 0) == 4);
    mt19937 rng(99);
    for (int test = 0; test < 500; test++) {
        int n = 1 + test % 80;
        vector<int> v(n);
        for (int& x : v) x = uniform_int_distribution<int>(-20, 20)(rng);
        vector<int> sorted = v;
        sort(sorted.begin(), sorted.end());
        for (int k = 0; k < n; k += 1 + n / 7) assert(selectMoM(v, k) == sorted[k]);
    }
    cout << "All tests passed\n";
}
```

This version uses O(n) extra space.

## 9. `nth_element` in C++

C++ has it built in.

```text
nth_element(v.begin(), v.begin() + k, v.end());
```

After this call:

- `v[k]` holds the value that a full sort would put there.
- Every item before index `k` is `<= v[k]`.
- Every item after index `k` is `>= v[k]`.
- Neither side is sorted, and you must not rely on their order.

It takes O(n) time on average.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int main() {
    vector<int> v = {7, 2, 9, 4, 3, 5};
    nth_element(v.begin(), v.begin() + 2, v.end());
    assert(v[2] == 4);                // sorted order is 2 3 4 5 7 9
    assert(max(v[0], v[1]) <= v[2]);  // the two smallest are in front, in any order
    assert(*min_element(v.begin() + 3, v.end()) >= v[2]);

    // k-th largest: reverse the order with greater<int>() and use index k - 1.
    nth_element(v.begin(), v.begin() + 1, v.end(), greater<int>());
    assert(v[1] == 7);                // 2nd largest
    cout << "All tests passed\n";
}
```

## 10. The median minimizes the sum of distances

Houses stand at positions 1, 2 and 9 on a street. Where should you put a mailbox so that the total walking distance is smallest?

```text
mailbox x    distances      total
    1        0 + 1 + 8        9
    2        1 + 0 + 7        8    <- the median, best
    3        2 + 1 + 6        9
    4        3 + 2 + 5       10    <- the average, (1 + 2 + 9) / 3
```

The best spot is the **median**: the middle value in sorted order.

**Proof by moving the point.** Stand at some `x` where there is no point, with `L` points on your left and `R` on your right. Take a small step of length `d` to the right, without passing any point.

```text
each left distance grows by d        change = +d * L
each right distance shrinks by d     change = -d * R
                                     total  =  d * (L - R)
```

- If `L < R`, the change is negative. Moving right helps.
- If `L > R`, moving right hurts. The same argument shows that moving left helps.
- So walk until neither side has the majority. That place is the median.

With an **odd** number of points, the best spot is exactly the middle point. With an **even** number, `L = R` everywhere between the two middle points. The total is flat there, so every position between them is equally good. In both cases, `a[n/2]` of the sorted array is a best choice.

Related facts:

- On a grid where distance is `|dx| + |dy|`, solve x and y separately. Take the median of each.
- If point `i` has weight `w[i]`, replace "number of points" with "total weight". The answer is the **weighted median**: the first point, in sorted order, where the running weight reaches half of the total.

## 11. Compared with merge sort and introsort

| | Quick sort, random pivot | [Merge sort](02-merge-sort.md) | [Heap sort](../07-trees/11-heap-from-zero.md) | Introsort |
|---|---|---|---|---|
| Average time | O(n log n) | O(n log n) | O(n log n) | O(n log n) |
| Worst time | O(n^2) | O(n log n) | O(n log n) | O(n log n) |
| Extra space on an array | O(log n) stack, with smaller-side recursion | O(n) | O(1) | O(log n) |
| Stable | no | yes | no | no |
| Choose it for | fast in-memory array sorting | stability, linked lists, data on disk | a guarantee with almost no memory | general library sorting |

**Introsort** combines three methods:

1. Run quick sort.
2. If the recursion goes deeper than a limit, about `2 * log2(n)`, switch to heap sort for that range. The pivots there were clearly bad.
3. Finish very small ranges with [insertion sort](01-elementary-sorts.md), which has little overhead.

The quick sort levels cost O(n) each, and there are O(log n) of them. Heap sort costs O(n log n) for the rest. So the worst case is O(n log n).

In C++, `std::sort` must use O(n log n) comparisons in the worst case. Common standard libraries use introsort for it. It is not stable. Use `std::stable_sort` when equal items must keep their order.

### Why quick sort suits arrays and merge sort suits linked lists

**On an array:**

- Quick sort swaps inside the array. Merge sort needs a second array of size n.
- Quick sort reads neighbouring memory cells, which processor caches handle well.
- It can jump to any index, so a random pivot is free.

**On a linked list:**

```text
a:  1 -> 4          merge by changing "next" pointers only:
b:  2 -> 3          1 -> 2 -> 3 -> 4        no new nodes, no second array
```

- Merging only relinks nodes, so the main cost of merge sort on arrays, the second array, disappears.
- Merge sort reads each list from head to tail, which is what a list does well.
- Finding the middle takes O(n) with [slow and fast pointers](../05-core-patterns/03-fast-and-slow-pointers.md). That is no more than the merge itself, so the total stays O(n log n).
- Quick sort **can** work on a list, by building three lists and joining them. But choosing a random pivot needs a walk, Hoare's backward pointer is impossible on a singly linked list, and the O(n^2) risk remains.

## 12. Three more variants, briefly

### 12.1 Iterative quicksort with an explicit stack

**What:** replace recursion with your own stack of ranges that still need sorting. **When:** the interviewer says "without recursion", or the call stack is small.

Push the larger side first and the smaller side second. The smaller side is popped next, and it has at most half of the items. So only O(log n) ranges wait on the stack, even with terrible pivots.

For example, if `[0..7]` splits at index 5, push `[0..4]` and then `[6..7]`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Sorts a and returns the largest size the stack reached.
// The pivot is the last element on purpose, to show that even bad splits keep the stack small.
int quickSortIterative(vector<int>& a) {
    vector<pair<int, int>> ranges = {{0, (int)a.size() - 1}};
    int largestStack = 1;
    while (!ranges.empty()) {
        auto [lo, hi] = ranges.back();
        ranges.pop_back();
        if (lo >= hi) continue;
        int pivot = a[hi], p = lo;
        for (int j = lo; j < hi; j++) {
            if (a[j] < pivot) swap(a[p++], a[j]);
        }
        swap(a[p], a[hi]);
        pair<int, int> bigger = {lo, p - 1}, smaller = {p + 1, hi};
        if (bigger.second - bigger.first < smaller.second - smaller.first) swap(bigger, smaller);
        ranges.push_back(bigger);
        ranges.push_back(smaller);  // on top, so it is handled first
        largestStack = max(largestStack, (int)ranges.size());
    }
    return largestStack;
}

int main() {
    vector<int> a = {7, 2, 9, 4, 3, 5};
    quickSortIterative(a);
    assert((a == vector<int>{2, 3, 4, 5, 7, 9}));

    vector<int> empty;
    quickSortIterative(empty);  // must not crash

    vector<int> sorted(2000);
    iota(sorted.begin(), sorted.end(), 0);  // worst case for time with this pivot
    assert(quickSortIterative(sorted) <= 13);  // about log2(2000) + 2
    assert(is_sorted(sorted.begin(), sorted.end()));

    vector<int> repeated = {4, 1, 4, 4, 0, 1};
    quickSortIterative(repeated);
    assert((repeated == vector<int>{0, 1, 1, 4, 4, 4}));
    cout << "All tests passed\n";
}
```

### 12.2 Dual-pivot quicksort

**What:** use two pivots `p <= q` and make three parts: smaller than `p`, from `p` to `q`, and larger than `q`. Then sort each part.

```text
nums = [3, 9, 1, 5, 8, 2, 7]     pivots p = 3 and q = 7

{1, 2}    3    {5}    7    {9, 8}
 < p      p    p..q   q      > q
```

**When:** in libraries. Java documents it for `Arrays.sort` on primitive arrays. The plain algorithm still has an O(n^2) worst case.

A three-way partition is different: it has **one** pivot value, and its middle part is already finished.

### 12.3 Three-way string quicksort

**What:** partition strings by **one character**, at position `d`, into smaller, equal and larger. Only the equal group moves on to position `d + 1`.

```text
words: cat car dog ca bat        d = 0, pivot character 'c'
  smaller: bat
  equal:   cat car ca            -> continue at d = 1, then d = 2
  larger:  dog
result:    bat ca car cat dog
```

**When:** many strings that share long beginnings, such as file paths. An ordinary string comparison reads the shared beginning again every time. This method moves past it for the whole group. The recursion can go as deep as the longest word.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int charAt(const string& s, int d) {
    return d < (int)s.size() ? (unsigned char)s[d] : -1;  // "ended" sorts before every character
}

void stringQuickSort(vector<string>& words, int lo, int hi, int d, mt19937& rng) {
    if (lo >= hi) return;
    int pivot = charAt(words[uniform_int_distribution<int>(lo, hi)(rng)], d);
    int lt = lo, i = lo, gt = hi;
    while (i <= gt) {
        int c = charAt(words[i], d);
        if (c < pivot) swap(words[lt++], words[i++]);
        else if (c > pivot) swap(words[i], words[gt--]);
        else i++;
    }
    stringQuickSort(words, lo, lt - 1, d, rng);
    if (pivot >= 0) stringQuickSort(words, lt, gt, d + 1, rng);  // -1: these words are identical
    stringQuickSort(words, gt + 1, hi, d, rng);
}

int main() {
    mt19937 rng(11);
    vector<string> words = {"cat", "car", "dog", "ca", "bat"};
    stringQuickSort(words, 0, 4, 0, rng);
    assert((words == vector<string>{"bat", "ca", "car", "cat", "dog"}));

    vector<string> tricky = {"b", "", "a", "", "aa"};  // empty and repeated strings
    stringQuickSort(tricky, 0, 4, 0, rng);
    assert((tricky == vector<string>{"", "", "a", "aa", "b"}));

    cout << "All tests passed\n";
}
```

## 13. Solved problems

### P1. Minimum and maximum in 3n/2 comparisons (Classic, Easy)

**Problem:** Find both the smallest and the largest value of a non-empty array. Use as few comparisons between values as you can.

**Example:** `[5, 2, 9, 4, 7]` gives minimum `2` and maximum `9`, with 6 comparisons.

**Pattern:** Candidate elimination

**How to recognize it:** The question counts **comparisons**, not O notation. You need both ends at once.

**Brute force:** Compare every item with the current minimum and the current maximum. That is `2(n - 1)` comparisons, or 8 for five items.

**Key idea:** Take items in pairs. First compare the two items with each other. Only the smaller one can be a new minimum, and only the larger one can be a new maximum. A pair costs 3 comparisons instead of 4.

**Dry run:** on `[5, 2, 9, 4, 7]`. The length is odd, so both start at 5.

| Pair | Compare the pair | Update min | Update max | Total comparisons |
|---|---|---|---|---|
| start | none | 5 | 5 | 0 |
| (2, 9) | 2 is smaller | 2 | 9 | 3 |
| (4, 7) | 4 is smaller | 2 | 9 | 6 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct MinMax { int smallest, largest, comparisons; };

MinMax findMinMax(const vector<int>& a) {  // a must not be empty
    int n = a.size(), count = 0;
    auto isLess = [&count](int x, int y) { count++; return x < y; };
    int lo = a[0], hi = a[0], start = 1;
    if (n % 2 == 0) {  // even length: the first pair gives both starting values
        if (isLess(a[1], a[0])) lo = a[1];
        else hi = a[1];
        start = 2;
    }
    for (int i = start; i + 1 < n; i += 2) {
        int small = a[i], big = a[i + 1];
        if (isLess(big, small)) swap(small, big);
        if (isLess(small, lo)) lo = small;
        if (isLess(hi, big)) hi = big;
    }
    return {lo, hi, count};
}

int main() {
    MinMax r = findMinMax({5, 2, 9, 4, 7});
    assert(r.smallest == 2 && r.largest == 9 && r.comparisons == 6);
    MinMax one = findMinMax({3});
    assert(one.smallest == 3 && one.largest == 3 && one.comparisons == 0);
    MinMax two = findMinMax({8, -1});
    assert(two.smallest == -1 && two.largest == 8 && two.comparisons == 1);

    mt19937 rng(1);
    for (int n = 1; n <= 60; n++) {
        vector<int> v(n);
        for (int& x : v) x = uniform_int_distribution<int>(-30, 30)(rng);
        MinMax m = findMinMax(v);
        assert(m.smallest == *min_element(v.begin(), v.end()));
        assert(m.largest == *max_element(v.begin(), v.end()));
        assert(m.comparisons == (3 * n + 1) / 2 - 2);  // ceil(3n/2) - 2
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time and O(1) space. The exact count is `ceil(3n/2) - 2`: three for each pair, plus one for the first pair when n is even. (`ceil` means round up.)

**Follow-up:** "Can any method do better?" No. Any method that only compares needs `ceil(3n/2) - 2` comparisons in its worst case.

### P2. Sort Colors ([LeetCode 75](https://leetcode.com/problems/sort-colors/), Medium)

**Problem:** An array holds only 0, 1 and 2 (red, white, blue). Sort it in place without the library sort. The follow-up asks for one pass and O(1) extra space.

**Example:** `[2, 0, 2, 1, 1, 0]` becomes `[0, 0, 1, 1, 2, 2]`.

**Pattern:** In-place array manipulation

**How to recognize it:** There are only **three kinds** of items, and you must group them in order, in place. That is the Dutch national flag.

**Brute force:** Count the 0s, 1s and 2s, then overwrite the array. It is O(n), but it needs two passes. A general sort costs O(n log n).

**Key idea:** Three-way partition with the pivot 1. `low` marks the next place for a 0. `high` marks the next place for a 2.

**Dry run:** on `[2, 0, 2, 1, 1, 0]`. Start with `low = 0`, `mid = 0`, `high = 5`.

| mid | Value | Action | low, mid, high after | Array after |
|---|---|---|---|---|
| 0 | 2 | swap with `high` | 0, 0, 4 | `[0, 0, 2, 1, 1, 2]` |
| 0 | 0 | swap with `low` | 1, 1, 4 | `[0, 0, 2, 1, 1, 2]` |
| 1 | 0 | swap with `low` | 2, 2, 4 | `[0, 0, 2, 1, 1, 2]` |
| 2 | 2 | swap with `high` | 2, 2, 3 | `[0, 0, 1, 1, 2, 2]` |
| 2 | 1 | move on | 2, 3, 3 | `[0, 0, 1, 1, 2, 2]` |
| 3 | 1 | move on | 2, 4, 3 | `[0, 0, 1, 1, 2, 2]` |

Now `mid > high`, so nothing is unchecked.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    void sortColors(vector<int>& nums) {
        int low = 0, mid = 0, high = (int)nums.size() - 1;
        while (mid <= high) {  // "<=": the item at high is still unchecked
            if (nums[mid] == 0) swap(nums[low++], nums[mid++]);
            else if (nums[mid] == 2) swap(nums[mid], nums[high--]);  // mid stays
            else mid++;
        }
    }
};

int main() {
    Solution solution;
    vector<int> a = {2, 0, 2, 1, 1, 0};
    solution.sortColors(a);
    assert((a == vector<int>{0, 0, 1, 1, 2, 2}));
    vector<int> b = {1};
    solution.sortColors(b);
    assert((b == vector<int>{1}));
    vector<int> c = {1, 2, 0};  // a 0 arrives from the back and must be checked again
    solution.sortColors(c);
    assert((c == vector<int>{0, 1, 2}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because every step either moves `mid` up or `high` down. O(1) space.

**Follow-up:** "What if there are k colors?" Count them in O(n + k) with [counting sort](04-non-comparison-sorts.md).

### P3. Minimum Moves to Equal Array Elements II ([LeetCode 462](https://leetcode.com/problems/minimum-moves-to-equal-array-elements-ii/), Medium)

**Problem:** In one move you add 1 to one element or subtract 1 from it. Return the fewest moves that make all elements equal. The answer fits in a 32-bit integer.

**Example:** `[1, 10, 2, 9]` gives `16`. Moving everything to 2 costs `1 + 8 + 0 + 7`.

**Pattern:** Median minimizes distance, Quickselect

**How to recognize it:** Changing `x` into a target `t` costs `|x - t|`. You choose `t` to minimize the **sum** of these costs. That is the median (section 10).

**Brute force:** Try every element as the target: O(n^2). Trying every integer between the minimum and the maximum is even worse, because the values reach a billion in size.

**Key idea:** The target is the median. You need only that one value of the sorted order, so use `nth_element`.

**Dry run:** the total cost for several targets on `[1, 10, 2, 9]`.

| Target | 1 | 2 | 5 | 9 | 10 |
|---|---|---|---|---|---|
| Total moves | 18 | 16 | 16 | 16 | 18 |

The total is flat between the two middle values, 2 and 9.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minMoves2(vector<int>& nums) {
        auto middle = nums.begin() + nums.size() / 2;
        nth_element(nums.begin(), middle, nums.end());
        long long median = *middle, moves = 0;
        for (int x : nums) moves += llabs(x - median);  // x - median can pass the int range
        return (int)moves;
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 10, 2, 9};
    assert(solution.minMoves2(a) == 16);
    vector<int> b = {1, 2, 3};
    assert(solution.minMoves2(b) == 2);
    vector<int> one = {7};
    assert(solution.minMoves2(one) == 0);
    vector<int> skewed = {1, 0, 0, 8, 6};  // median 1: 0 + 1 + 1 + 7 + 5
    assert(solution.minMoves2(skewed) == 14);
    vector<int> wide = {-1000000000, 1000000000};
    assert(solution.minMoves2(wide) == 2000000000);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time on average: `nth_element` plus one pass. O(1) extra space. It reorders the input.

**Edge cases:** one element; even length; large negative and positive values.

**Follow-up:** "What if one move adds 1 to `n - 1` elements?" That is a different problem ([LeetCode 453](https://leetcode.com/problems/minimum-moves-to-equal-array-elements/)). Relative to the others, it lowers one element by 1. So the target is the minimum, and the answer is `sum - n * min`.

### P4. Kth Largest Element in an Array ([LeetCode 215](https://leetcode.com/problems/kth-largest-element-in-an-array/), Medium)

**Problem:** Return the k-th largest element of an array, where `1 <= k <= n`. Repeated values count separately. Can you do it without sorting?

**Example:** `nums = [3, 2, 1, 5, 6, 4]`, `k = 2` gives `5`.

**Pattern:** Quickselect

**How to recognize it:** "k-th largest" in an unsorted array is one position of the sorted order. "Without sorting" asks you to beat O(n log n).

**Brute force:** Sort and read index `n - k`: O(n log n). A [min-heap of size k](../05-core-patterns/14-top-k-and-heaps.md) gives O(n log k).

**Key idea:** The k-th largest is at index `n - k` in ascending order. Quickselect for that index. Use a random pivot and a three-way partition, so that sorted input and duplicates are both safe.

**Dry run:** `target = 6 - 2 = 4`. Suppose the random pivots are 3 and then 5.

| Round | Range | Pivot | Array after partition | Equal zone | Next step |
|---|---|---|---|---|---|
| 1 | 0..5 | 3 | `[2, 1, 3, 6, 4, 5]` | 2..2 | 4 > 2, keep 3..5 |
| 2 | 3..5 | 5 | `[2, 1, 3, 4, 5, 6]` | 4..4 | target is inside: answer 5 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int findKthLargest(vector<int>& nums, int k) {
        int target = (int)nums.size() - k;
        int lo = 0, hi = (int)nums.size() - 1;
        mt19937 rng(random_device{}());
        while (true) {
            int pivot = nums[uniform_int_distribution<int>(lo, hi)(rng)];
            int lt = lo, i = lo, gt = hi;
            while (i <= gt) {
                if (nums[i] < pivot) swap(nums[lt++], nums[i++]);
                else if (nums[i] > pivot) swap(nums[i], nums[gt--]);
                else i++;
            }
            if (target < lt) hi = lt - 1;
            else if (target > gt) lo = gt + 1;
            else return pivot;  // target is inside the equal zone
        }
    }
};

int main() {
    Solution solution;
    vector<int> a = {3, 2, 1, 5, 6, 4};
    assert(solution.findKthLargest(a, 2) == 5);
    vector<int> b = {3, 2, 3, 1, 2, 4, 5, 5, 6};  // descending: 6 5 5 4 ...
    assert(solution.findKthLargest(b, 4) == 4);
    vector<int> one = {-7};
    assert(solution.findKthLargest(one, 1) == -7);
    vector<int> same(100000, 7);  // would be quadratic with a two-way Lomuto
    assert(solution.findKthLargest(same, 50000) == 7);

    mt19937 rng(21);
    for (int test = 0; test < 500; test++) {
        vector<int> v(1 + test % 30);
        for (int& x : v) x = uniform_int_distribution<int>(-6, 6)(rng);
        vector<int> sorted = v;
        sort(sorted.rbegin(), sorted.rend());
        int k = 1 + test % (int)v.size();
        assert(solution.findKthLargest(v, k) == sorted[k - 1]);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) expected time, because the range shrinks by a constant factor after an expected constant number of pivots. O(n^2) in the worst case. O(1) extra space apart from the random generator, which has a fixed size.

**Edge cases:** `k = 1` (the maximum); `k = n` (the minimum); all values equal.

**Follow-up:** "The numbers arrive as a stream." Keep a min-heap of the k largest seen so far. "Values are only between -10^4 and 10^4, as in this problem." Counting them also works, in O(n + range).

### P5. Second largest in n + log n comparisons (Classic, Medium)

**Problem:** An array has `n >= 2` values. Find the value at the second position in descending order, using about `n + log2(n)` comparisons. If the maximum appears twice, it is also the second largest.

**Example:** `[3, 8, 1, 6, 5, 9, 2, 7]` gives `8`.

**Pattern:** Candidate elimination

**How to recognize it:** Again the question counts comparisons. "Second best" in a **knockout tournament** is the sign.

**Brute force:** Find the maximum (`n - 1` comparisons), then the maximum of the rest (`n - 2`). Total `2n - 3`, or 13 for eight items.

**Key idea:** Play a tournament. The second largest can only lose to the champion. So it is among the few values that lost directly to the champion.

**Dry run:**

```text
round 1:   3 vs 8    1 vs 6    5 vs 9    2 vs 7      4 comparisons
winners:     8         6         9         7
round 2:      8 vs 6              9 vs 7             2 comparisons
winners:        8                   9
final:                  8 vs 9                       1 comparison
champion:                  9

9 beat: 5, 7, 8   ->  their maximum is 8             2 comparisons
```

The total is 9 comparisons.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Result { int second, comparisons; };

Result secondLargest(const vector<int>& a) {  // needs at least 2 values
    int n = a.size(), count = 0;
    vector<vector<int>> beaten(n);  // beaten[i]: values that lost directly to a[i]
    vector<int> alive(n);
    iota(alive.begin(), alive.end(), 0);
    while (alive.size() > 1) {
        vector<int> winners;
        for (int i = 0; i + 1 < (int)alive.size(); i += 2) {
            int w = alive[i], l = alive[i + 1];
            count++;
            if (a[w] < a[l]) swap(w, l);
            beaten[w].push_back(a[l]);
            winners.push_back(w);
        }
        if (alive.size() % 2 == 1) winners.push_back(alive.back());  // a free pass
        alive = winners;
    }
    const vector<int>& rivals = beaten[alive[0]];
    int best = rivals[0];
    for (int i = 1; i < (int)rivals.size(); i++) {
        count++;
        best = max(best, rivals[i]);
    }
    return {best, count};
}

int main() {
    Result r = secondLargest({3, 8, 1, 6, 5, 9, 2, 7});
    assert(r.second == 8 && r.comparisons == 9);
    Result two = secondLargest({4, 10});
    assert(two.second == 4 && two.comparisons == 1);
    assert(secondLargest({9, 1, 9}).second == 9);  // the maximum appears twice

    mt19937 rng(3);
    for (int n = 2; n <= 70; n++) {
        vector<int> v(n);
        for (int& x : v) x = uniform_int_distribution<int>(-50, 50)(rng);
        Result got = secondLargest(v);
        int rounds = 0;
        while ((1 << rounds) < n) rounds++;  // ceil(log2 n)
        assert(got.comparisons <= n + rounds - 2);
        sort(v.rbegin(), v.rend());
        assert(got.second == v[1]);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time. The tournament has exactly `n - 1` matches, because each match removes one player. The champion plays at most `ceil(log2 n)` of them, so the last step needs one comparison fewer than that. The total is at most `n + ceil(log2 n) - 2`. O(n) space, for the lists of beaten values.

**Follow-up:** "And the second largest **distinct** value?" This trick does not give it directly. One pass that keeps the top two distinct values is the simple answer.

### P6. Wiggle Sort II ([LeetCode 324](https://leetcode.com/problems/wiggle-sort-ii/), Medium)

**Problem:** Reorder `nums` so that `nums[0] < nums[1] > nums[2] < nums[3] ...`. All comparisons are strict, and a valid answer is guaranteed. The follow-up asks for O(n) time and O(1) extra space.

**Example:** `[1, 5, 1, 1, 6, 4]` can become `[1, 6, 1, 5, 1, 4]`. Other answers are accepted.

**Pattern:** Quickselect, In-place array manipulation

**How to recognize it:** Odd positions need "large" values and even positions need "small" ones. You only need to know which half each value is in. That is selection of the median, not a full sort.

**Brute force:** Try every order: O(n! * n). The simple good solution sorts a copy, O(n log n) time and O(n) space.

**Key idea:** First, the solution with sorting. Cut the sorted array into a small half (the longer one, if n is odd) and a large half. Fill the even positions from the small half and the odd positions from the large half. Take **each half from its largest value down**.

```text
nums = [1, 2, 2, 3]    small half [1, 2]    large half [2, 3]

taken upward:    1 2 2 3     wrong: 2 > 2 is false
taken downward:  2 3 1 2     right: 2 < 3 > 1 < 2
```

**Why downward is safe.** Neighbours come from sorted places at least `n/2` (rounded down) apart. If two of them were equal, one value would fill all places between, across both halves. For even n that is more than half of the items, so no valid order exists. For odd `n = 2m + 1`, `m + 1` copies fit only on all the even positions. So they must be the smallest value, and then they cannot reach into the large half.

**Second, without sorting.** Find the median with `nth_element`. Then do a three-way partition with **larger values first**, over a renamed set of indexes. Virtual index `i` means real index `(1 + 2i) % (n | 1)`. (`n | 1` is n if n is odd, and n + 1 if n is even.)

```text
n = 6      virtual:  0  1  2  3  4  5
           real:     1  3  5  0  2  4
                     odd positions first, then even positions
```

So the larger values land on odd positions from the left. The smaller values land on even positions from the right. Median copies fill the places between, exactly as in the downward filling.

**Dry run:** `nums = [1, 5, 1, 1, 6, 4]`, median 4. The view in virtual order is `[5, 1, 4, 1, 1, 6]`. To keep the trace repeatable, it skips the reordering that `nth_element` does first. `left` and `right` are virtual indexes.

| i | Value | Action | left, i, right after | Virtual view after |
|---|---|---|---|---|
| 0 | 5 | larger: swap with `left` | 1, 1, 5 | `[5, 1, 4, 1, 1, 6]` |
| 1 | 1 | smaller: swap with `right` | 1, 1, 4 | `[5, 6, 4, 1, 1, 1]` |
| 1 | 6 | larger: swap with `left` | 2, 2, 4 | `[5, 6, 4, 1, 1, 1]` |
| 2 | 4 | equal | 2, 3, 4 | `[5, 6, 4, 1, 1, 1]` |
| 3 | 1 | smaller: swap with `right` | 2, 3, 3 | `[5, 6, 4, 1, 1, 1]` |
| 3 | 1 | smaller: swap with `right` | 2, 3, 2 | `[5, 6, 4, 1, 1, 1]` |

Put each value at its real index: `nums = [1, 5, 1, 6, 1, 4]`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    void wiggleSort(vector<int>& nums) {
        int n = nums.size();
        auto middle = nums.begin() + n / 2;
        nth_element(nums.begin(), middle, nums.end());
        int median = *middle;  // a copy: the partition moves values around
        auto at = [&nums, n](int i) -> int& { return nums[(1 + 2 * i) % (n | 1)]; };

        int left = 0, i = 0, right = n - 1;
        while (i <= right) {
            if (at(i) > median) swap(at(left++), at(i++));  // larger values go first
            else if (at(i) < median) swap(at(i), at(right--));
            else i++;
        }
    }
};

// The O(n log n) version, used here to know whether an answer exists.
vector<int> wiggleBySorting(vector<int> s) {
    sort(s.begin(), s.end());
    int n = s.size();
    int small = (n + 1) / 2 - 1, large = n - 1;  // last index of each half
    vector<int> result(n);
    for (int i = 0; i < n; i++) result[i] = (i % 2 == 0) ? s[small--] : s[large--];
    return result;
}

bool isWiggle(const vector<int>& a) {
    for (int i = 1; i < (int)a.size(); i++) {
        if (i % 2 == 1 ? a[i - 1] >= a[i] : a[i - 1] <= a[i]) return false;
    }
    return true;
}

void check(vector<int> nums) {
    vector<int> before = nums;
    Solution().wiggleSort(nums);
    assert(isWiggle(nums));
    sort(before.begin(), before.end());
    sort(nums.begin(), nums.end());
    assert(nums == before);  // same values, only reordered
}

int main() {
    check({1, 5, 1, 1, 6, 4});
    check({1, 3, 2, 2, 3, 1});
    check({1, 2, 2, 3});  // copies of the median must stay apart
    check({4, 5, 5, 6});
    check({1});
    assert((wiggleBySorting({1, 2, 2, 3}) == vector<int>{2, 3, 1, 2}));

    mt19937 rng(17);
    for (int test = 0; test < 3000; test++) {
        vector<int> v(1 + test % 11);
        for (int& x : v) x = uniform_int_distribution<int>(0, 4)(rng);
        if (isWiggle(wiggleBySorting(v))) check(v);  // skip inputs with no answer
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time on average: `nth_element` plus one partition pass. O(1) extra space.

**Edge cases:** one item; many copies of the median, such as `[4, 5, 5, 6]`.

**Follow-up:** "What if `<=` and `>=` are allowed?" That is [Wiggle Sort](https://leetcode.com/problems/wiggle-sort/) (LeetCode 280, Premium). One pass that swaps wrong neighbours solves it.

## Common pitfalls

1. **Two-way Lomuto on data with many duplicates.** With all values equal it takes O(n^2), even with a random pivot. Fix: three-way partition.
2. **Fixed first or last pivot.** Sorted input becomes the worst case. Fix: swap a random element into the pivot position first.
3. **Mixing the two schemes.** After Hoare, `quickSort(lo, p - 1)` and `quickSort(p + 1, hi)` is wrong, because `a[p]` may not be final. Use `[lo, p]` and `[p + 1, hi]`. Also, do not take the Hoare pivot from `a[hi]`.
4. **Moving `i` after a swap with `gt`.** The value that arrived has not been checked. Only `gt` moves.
5. **Holding the pivot by reference or index.** `int& pivot = a[hi]` changes when you swap. Copy the value: `int pivot = a[hi]`.
6. **Wrong target index.** The k-th largest is at `n - k`, not at `k` or `n - k - 1`. Check with `k = 1`: you must get index `n - 1`.
7. **Expecting `nth_element` to sort.** Only position `k` is exact. The two sides are in no useful order.
8. **`rand()` for the pivot.** On some Windows compilers `RAND_MAX` is only 32767, so large ranges are not covered. Use `mt19937`.

## Practice list

- [ ] [Sort Array By Parity](https://leetcode.com/problems/sort-array-by-parity/) (LeetCode 905, Easy): one Lomuto-style pass.
- [ ] [Sort an Array](https://leetcode.com/problems/sort-an-array/) (LeetCode 912, Medium): random pivot and three-way partition.
- [ ] [Partition Array According to Given Pivot](https://leetcode.com/problems/partition-array-according-to-given-pivot/) (LeetCode 2161, Medium): keep the order, so build three lists.
- [ ] [K Closest Points to Origin](https://leetcode.com/problems/k-closest-points-to-origin/) (LeetCode 973, Medium): quickselect on the squared distance.
- [ ] [Find the Kth Largest Integer in the Array](https://leetcode.com/problems/find-the-kth-largest-integer-in-the-array/) (LeetCode 1985, Medium): compare number strings by length, then by text.
- [ ] [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) (LeetCode 347, Medium): count, then quickselect on the counts.
- [ ] [Sort List](https://leetcode.com/problems/sort-list/) (LeetCode 148, Medium): merge sort on a linked list.
- [ ] [Minimum Operations to Make a Uni-Value Grid](https://leetcode.com/problems/minimum-operations-to-make-a-uni-value-grid/) (LeetCode 2033, Medium): check the remainders, then use the median.
- [ ] [Minimum Cost to Make Array Equal](https://leetcode.com/problems/minimum-cost-to-make-array-equal/) (LeetCode 2448, Hard): weighted median.
- [ ] [Best Meeting Point](https://leetcode.com/problems/best-meeting-point/) (LeetCode 296, Hard, Premium): median of rows and median of columns.

## Interview questions

<details>
<summary><strong>Q1. When is quick sort O(n^2), and how do you prevent it?</strong></summary>

It happens when pivots keep landing at the edge of the range, so one side is almost empty. A fixed last-element pivot does this on sorted input. I choose the pivot at random and use a three-way partition for duplicates. If I need a guarantee, I use introsort, merge sort or heap sort.

</details>

<details>
<summary><strong>Q2. Why is quickselect O(n) on average when quick sort is O(n log n)?</strong></summary>

Quick sort continues in both sides, so each of its levels touches about n items. Quickselect keeps one side, so the sizes shrink like n + n/2 + n/4, which is O(n). The worst case is still O(n^2).

</details>

<details>
<summary><strong>Q3. Quickselect or a heap for the k-th largest?</strong></summary>

With all data in memory, quickselect is O(n) on average with O(1) extra space, but it reorders the input. A min-heap of size k is O(n log k) in the worst case, leaves the input alone and works on a stream.

</details>

<details>
<summary><strong>Q4. Quick sort and merge sort: which do you choose?</strong></summary>

For an array in memory I usually choose quick sort, because it works in place and scans neighbouring memory. I choose merge sort when I need stability, a guaranteed O(n log n), a linked list, or data too large for memory. A likely follow-up is `std::sort`: common libraries use introsort.

</details>

<details>
<summary><strong>Q5. Why is the median, and not the average, the best meeting point?</strong></summary>

A small step to the right adds distance for each point on the left and removes it for each point on the right. So moving right helps while more points are on the right, and this stops at the median. The average solves a different problem: the sum of squared distances.

</details>

