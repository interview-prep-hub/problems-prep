# Merge Sort

> **Level:** Intermediate · **Priority:** T1 · **Time:** 240 min · **Read first:** [Elementary sorts](01-elementary-sorts.md), [Recursion from zero](../06-recursion-backtracking-greedy/01-recursion-from-zero.md) · **Next:** [Quick sort and quickselect](03-quick-sort-and-quickselect.md)

Merge sort cuts an array in half, sorts each half, and joins the two sorted halves. It takes O(n log n) time on every input. The same joining step can also count pairs of items, which solves several Hard interview problems.

## Quick revision

- **Merge sort** is divide and conquer: split in the middle, sort both halves with the same method, then **merge** them.
- **Merge:** keep one finger on the front of each sorted half. Take the smaller front value. When one half is used up, copy the rest of the other.
- Merging p items with q items takes O(p + q) time when you use a second array.
- This chapter uses half-open ranges: `[left, right)` includes `left` and excludes `right`. The size is `right - left`.
- Base case: `right - left < 2`. A piece with 0 or 1 item is already sorted.
- **Time:** O(n log n) in the best, average and worst case. There are about log2(n) levels, and each level merges at most n items.
- **Space:** O(n) for the buffer, plus O(log n) for the recursion stack.
- **Stable** (equal keys keep their order) only if you take from the **left** half on a tie.
- **Bottom-up:** merge pieces of width 1, 2, 4, 8 and so on, with two loops and no recursion.
- **Natural merge sort** starts from the sorted pieces that already exist. Sorted input costs O(n).
- **External sorting:** sort chunks that fit in memory, write them to disk, then merge them.
- **Counting trick:** every pair i < j is inside the left half, inside the right half, or **crosses** them. Count the crossing pairs while both halves are sorted.
- **Inversions** (i < j and a[i] > a[j]): when a right item is taken first, add `mid - i`.
- If the pair test differs from the sort order, as in `a[i] > 2 * a[j]`, count in a **separate loop** before merging.
- Use `long long` for pair counts and prefix sums. n = 100,000 has about 5 billion pairs.

## How to recognize it

Merge sort appears in interviews in two roles: as a **sort**, and as a **pair counter**.

For the pair counter, ask these five questions. If all answers are yes, think of merge sort counting.

1. Does the answer count pairs (i, j) where **i comes before j**?
2. Is the test a **comparison** between one value from i and one value from j, such as `a[i] > a[j]`?
3. Do you have the **whole input** before you must answer?
4. Say both halves are sorted. When the left value grows, does the group of matching right values change in **one direction only**, so that a pointer never moves back?
5. Is n so large (about 100,000) that checking every pair is too slow?

For the sort itself, merge sort is the answer when you need one of these: O(n log n) even in the worst case, a stable order, a sort of a linked list, or a sort of data that does not fit in memory.

| Words in the problem | What they tell you |
|---|---|
| "inversions", "pairs that are out of order" | Count during the merge ([P3](#p3-count-inversions-in-an-array-classic-medium)) |
| "minimum number of **adjacent** swaps to sort" | The answer is the number of inversions |
| "each item may move forward at most k times" | Check the limit, then count inversions ([P4](#p4-new-year-chaos-minimum-adjacent-swaps-with-a-limit-per-person-classic-medium)) |
| "for each element, count the smaller elements to its right" | Sort the indices and give each index its own count ([P5](#p5-count-of-smaller-numbers-after-self-leetcode-315-hard)) |
| "i < j and nums[i] > 2 * nums[j]" | A separate counting pointer before the merge ([P6](#p6-reverse-pairs-leetcode-493-hard)) |
| "number of subarrays (no gaps) with sum in [lower, upper]", negatives allowed | Merge sort on the prefix sums ([P7](#p7-count-of-range-sum-leetcode-327-hard)) |
| "a[i] - a[j] <= b[i] - b[j] + diff" | Move everything about i to one side and about j to the other. Then count pairs |
| "sort a linked list in O(n log n)" | Merge sort, because merging only walks forward |
| "keep the original order of equal items" with a guaranteed O(n log n) | Merge sort, or `std::stable_sort` |
| "the file does not fit in memory" | External merge sort |
| "the input is made of a few sorted pieces" | Merge the pieces |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Pairs where the order of positions does not matter, such as "two items with a sum above k" | Sort once, then [two pointers from both ends](../05-core-patterns/01-two-pointers-opposite-ends.md) | There is no "i before j" rule to protect, so one full sort is safe. |
| Pairs with an exact partner: `a[i] == a[j]` or `a[j] - a[i] == k` | [Hash map lookup](../02-arrays-strings-hashing/04-hashing-patterns.md) | One pass is enough, O(n) on average. |
| Items arrive one at a time and you must answer after each one | [Fenwick tree](../12-advanced-data-structures/03-fenwick-tree.md) or an [ordered set](../05-core-patterns/19-ordered-set-patterns.md) | Merge counting needs the whole input first. |
| The **nearest** greater or smaller item, not how many | [Monotonic stack](../05-core-patterns/12-monotonic-stack.md) | It takes O(n) and does not sort. |
| "subarrays with sum exactly k" | [Prefix sums with a hash map](../05-core-patterns/06-prefix-sums.md) | Equality is a lookup, not a range. |
| "subarray sum at most k" and no negative values | [Variable sliding window](../05-core-patterns/05-sliding-window-variable.md) | Growing the window never lowers the sum, and shrinking it never raises it. |
| "minimum swaps of **any** two positions" to sort | [Permutation cycles](../05-core-patterns/10-cyclic-sort.md) | Inversions count adjacent swaps only. |
| Only the k-th smallest item | [Quickselect](03-quick-sort-and-quickselect.md) | You do not need the full order. |
| Values come from a small range | [Counting sort](04-non-comparison-sorts.md) | It sorts without comparing items. |

## 1. The idea in plain English

Two teachers each hold a pile of exam papers, sorted by mark, lowest on top. To make one sorted pile, they only look at the two top papers and move the lower one. They never search inside a pile. Joining two sorted piles is **easy**.

But how do you get sorted piles? Split the papers into two halves and use the same method on each half. Keep splitting until a pile has one paper. One paper is already sorted.

This is **divide and conquer**:

1. **Divide:** cut the array into two halves.
2. **Conquer:** sort each half with the same method (recursion).
3. **Combine:** merge the two sorted halves.

```text
split            [6 3 8 5 2 7 4 1]
            [6 3 8 5]         [2 7 4 1]
          [6 3]   [8 5]     [2 7]   [4 1]
         [6] [3] [8] [5]   [2] [7] [4] [1]     one item: already sorted

merge     [3 6]   [5 8]     [2 7]   [1 4]
            [3 5 6 8]         [1 2 4 7]
                 [1 2 3 4 5 6 7 8]
```

The splitting does no real work. It only computes a middle index. All the sorting happens in the merges. See also [Divide and conquer](../06-recursion-backtracking-greedy/05-divide-and-conquer.md).

## 2. The merge step by hand

Merge `A = [3, 5, 6, 8]` and `B = [1, 2, 4, 7]`. Pointer `i` marks the front of A. Pointer `j` marks the front of B.

| Step | A front | B front | Take | Output so far |
|---|---|---|---|---|
| 1 | 3 | 1 | 1 from B | `1` |
| 2 | 3 | 2 | 2 from B | `1 2` |
| 3 | 3 | 4 | 3 from A | `1 2 3` |
| 4 | 5 | 4 | 4 from B | `1 2 3 4` |
| 5 | 5 | 7 | 5 from A | `1 2 3 4 5` |
| 6 | 6 | 7 | 6 from A | `1 2 3 4 5 6` |
| 7 | 8 | 7 | 7 from B | `1 2 3 4 5 6 7` |
| 8 | 8 | used up | 8 from A | `1 2 3 4 5 6 7 8` |

**Why the smaller front is always right.** Each list is sorted, so its front is its smallest remaining value. The smallest of everything that remains is therefore one of the two fronts.

**Cost.** Each step writes one item, so there are p + q steps for lists of p and q items. A step compares at most once. When one list is used up, no comparison is needed at all.

**Ties.** When the two fronts are equal, take from the left list. Section 5 shows why this matters.

## 3. The full code

The code works inside one array. The two halves sit next to each other: `a[left .. mid)` and `a[mid .. right)`. The merge writes into a **buffer** (a spare array of the same size) and copies the result back. You cannot write straight into `a`, because you would overwrite left values that you have not read yet.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Merges the sorted pieces a[left..mid) and a[mid..right).
void mergeHalves(vector<int>& a, vector<int>& buffer, int left, int mid, int right) {
    int i = left, j = mid;
    for (int out = left; out < right; out++) {
        // Take from the left piece, unless it is used up or the right front is strictly smaller.
        if (i < mid && (j == right || a[i] <= a[j])) buffer[out] = a[i++];
        else buffer[out] = a[j++];
    }
    copy(buffer.begin() + left, buffer.begin() + right, a.begin() + left);
}

void sortRange(vector<int>& a, vector<int>& buffer, int left, int right) {
    if (right - left < 2) return;  // 0 or 1 item is already sorted
    int mid = left + (right - left) / 2;
    sortRange(a, buffer, left, mid);
    sortRange(a, buffer, mid, right);
    mergeHalves(a, buffer, left, mid, right);
}

void mergeSort(vector<int>& a) {
    vector<int> buffer(a.size());  // one buffer, shared by every merge
    sortRange(a, buffer, 0, (int)a.size());
}

int main() {
    vector<int> a = {6, 3, 8, 5, 2, 7, 4, 1};
    mergeSort(a);
    assert((a == vector<int>{1, 2, 3, 4, 5, 6, 7, 8}));

    vector<int> empty, one = {9}, same = {2, 2, 2};
    mergeSort(empty);
    mergeSort(one);
    mergeSort(same);
    assert(empty.empty() && one == vector<int>{9} && (same == vector<int>{2, 2, 2}));

    vector<int> mixed = {3, -2, 3, 0, -2};  // odd size, negatives and duplicates
    mergeSort(mixed);
    assert((mixed == vector<int>{-2, -2, 0, 3, 3}));
    cout << "All tests passed\n";
}
```

### The state after each merge

The recursion finishes the whole left half before it starts the right half. So the merges happen in this order for `[6, 3, 8, 5, 2, 7, 4, 1]`.

| Merge | Pieces | Array afterwards |
|---|---|---|
| 1 | `[6]` + `[3]` | `3 6 8 5 2 7 4 1` |
| 2 | `[8]` + `[5]` | `3 6 5 8 2 7 4 1` |
| 3 | `[3 6]` + `[5 8]` | `3 5 6 8 2 7 4 1` |
| 4 | `[2]` + `[7]` | `3 5 6 8 2 7 4 1` |
| 5 | `[4]` + `[1]` | `3 5 6 8 2 7 1 4` |
| 6 | `[2 7]` + `[1 4]` | `3 5 6 8 1 2 4 7` |
| 7 | `[3 5 6 8]` + `[1 2 4 7]` | `1 2 3 4 5 6 7 8` |

A useful shortcut: if `a[mid - 1] <= a[mid]`, the two pieces are already in order. You can return without merging. With this check, sorted input costs only O(n) in total. [P1](#p1-sort-an-array-leetcode-912-medium) uses it.

## 4. Why it is O(n log n)

Count the work **level by level**. A level holds all the pieces that were made by the same number of splits.

```text
level 0   [               8               ]     merging writes 8 items
level 1   [       4       ][       4       ]    4 + 4         = 8 items
level 2   [   2   ][   2   ][   2   ][   2   ]  2 + 2 + 2 + 2 = 8 items
level 3    1    1    1    1    1    1    1    1  nothing to merge
```

- The pieces on one level never overlap, so together they hold at most n items. All merges on one level cost O(n).
- Each split halves the size. You can halve n only about log2(n) times before you reach 1. So there are `ceil(log2 n)` levels that merge. (`ceil` means round up.)
- Total: O(n) per level times O(log n) levels, which is **O(n log n)**.

For 8 items that is 3 levels of 8, so 24 writes into the buffer. For about a million items it is 20 levels, about 21 million writes, while the number of pairs is about 550 billion.

As a formula: `T(n) = 2 T(n / 2) + O(n)`. [Big-O from zero](../00-start-here/03-big-o-from-zero.md) shows how to solve it.

**Best, average and worst are the same order.** The split is always in the middle, whatever the values are. Only the number of comparisons changes a little: for 8 items it is between 12 and 17. (The early return from section 3 changes the best case to O(n).)

**No comparison sort can do better in the worst case.** Such a sort learns the order only by comparing items. n items have n! possible orders. Each comparison has two outcomes, so k comparisons can tell apart at most 2^k orders. You need `2^k >= n!`, and `log2(n!)` grows like n log n.

## 5. Stability and space

### Stability

A sort is **stable** if items with equal keys keep their original order. Take these (score, name) records, and sort them by score only.

```text
input:                      (7,A) (5,B) (7,C) (5,D)
take the left one on a tie: (5,B) (5,D) (7,A) (7,C)    stable
take the right one on ties: (5,D) (5,B) (7,C) (7,A)    equal scores swapped
```

The left piece holds items that came **earlier** in the input. So on a tie, the left item must go first. In code, that is one character: take from the left when `a[i] <= a[j]`, not only when `a[i] < a[j]`.

Stability matters when you sort twice. Sort by name first, then stably by score. People with the same score are still in name order.

### Space

| Part | Cost | Why |
|---|---|---|
| Buffer | O(n) | The last merge combines the whole array |
| Recursion stack | O(log n) | One frame per level on the current path |
| Total | O(n) | |

Create **one** buffer and pass it down. New vectors in every call still need only O(n) memory at any moment, but you pay for many allocations.

A **linked list** needs no buffer, because merging only changes `next` pointers. The recursive version then uses O(log n) stack, and the bottom-up version (next section) uses O(1) extra space.

### Compared with other sorts

| Sort | Average time | Worst time | Extra space | Stable |
|---|---|---|---|---|
| Merge sort | O(n log n) | O(n log n) | O(n) | Yes |
| [Quick sort](03-quick-sort-and-quickselect.md), random pivot | O(n log n) | O(n^2) | O(log n) stack on average | No |
| Heap sort (see [heaps](../07-trees/11-heap-from-zero.md)) | O(n log n) | O(n log n) | O(1) | No |
| [Insertion sort](01-elementary-sorts.md) | O(n^2) | O(n^2) | O(1) | Yes |

In C++, `std::stable_sort` is stable. It makes O(n log n) comparisons when it can get extra memory, and O(n log^2 n) when it cannot. `std::sort` is not stable. Two helpers do only the merge step: `std::merge` writes two sorted ranges into an output, and `std::inplace_merge` joins two sorted ranges that sit next to each other.

## 6. Bottom-up merge sort

The recursion splits down to single items before it merges anything. **Bottom-up** merge sort skips the splitting. It treats every item as a sorted piece of width 1, merges neighbours, then doubles the width.

| Pass | Width of the pieces merged | Array afterwards (`\|` separates sorted pieces) |
|---|---|---|
| start | | `6 \| 3 \| 8 \| 5 \| 2 \| 7 \| 4 \| 1` |
| 1 | 1 | `3 6 \| 5 8 \| 2 7 \| 1 4` |
| 2 | 2 | `3 5 6 8 \| 1 2 4 7` |
| 3 | 4 | `1 2 3 4 5 6 7 8` |

When n is not a power of 2, the last piece can be short, or can have no partner. With 7 items `[6 3 8 5 2 7 4]`, pass 1 gives `3 6 | 5 8 | 2 7 | 4`. The `4` waits. Pass 2 gives `3 5 6 8 | 2 4 7`.

The program below sorts records by score, and checks that equal scores keep their order.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Record {
    int score;
    int id;  // position in the input, used to check stability
};

void bottomUpSort(vector<Record>& a) {
    int n = (int)a.size();
    vector<Record> buffer(n);
    for (long long width = 1; width < n; width *= 2) {  // long long: doubling cannot overflow
        // A piece with no right neighbour (left + width >= n) stays where it is.
        for (long long left = 0; left + width < n; left += 2 * width) {
            int i = (int)left;
            int mid = (int)(left + width);
            int j = mid;
            int right = (int)min(left + 2 * width, (long long)n);  // the last piece may be short
            for (int out = (int)left; out < right; out++) {
                if (i < mid && (j == right || a[i].score <= a[j].score)) buffer[out] = a[i++];
                else buffer[out] = a[j++];
            }
            copy(buffer.begin() + left, buffer.begin() + right, a.begin() + left);
        }
    }
}

int main() {
    vector<Record> a = {{7, 0}, {5, 1}, {7, 2}, {5, 3}};
    bottomUpSort(a);
    assert(a[0].id == 1 && a[1].id == 3 && a[2].id == 0 && a[3].id == 2);

    vector<Record> empty;
    bottomUpSort(empty);
    assert(empty.empty());

    vector<Record> seven = {{6, 0}, {3, 1}, {8, 2}, {3, 3}, {2, 4}, {6, 5}, {3, 6}};  // lone last piece
    bottomUpSort(seven);
    vector<int> ids;
    for (const Record& record : seven) ids.push_back(record.id);
    assert((ids == vector<int>{4, 1, 3, 6, 0, 5, 2}));
    cout << "All tests passed\n";
}
```

Time is O(n log n), as before. Extra space is O(n) for the buffer, and there is no recursion stack.

## 7. Natural merge sort

Real data often has sorted pieces already. A **run** is a piece in which no item is smaller than the one before it, and which cannot be made longer. **Natural merge sort** finds the runs first, then merges neighbouring runs until one is left.

```text
input      [2 5 9] [1 4] [3 8]      3 runs
round 1    [1 2 4 5 9]   [3 8]      the third run has no partner
round 2    [1 2 3 4 5 8 9]          1 run: done
```

Use it when the input is made of a few long runs. With r runs there are `ceil(log2 r)` rounds, so the time is O(n + n log r). Sorted input is one run and costs O(n). Space is O(n). **Timsort**, the stable sort in several language libraries, builds on this idea (see [what real libraries use](09-external-sorting-and-sorting-networks.md)).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Sorts a and returns the number of merging rounds.
int naturalMergeSort(vector<int>& a) {
    int n = (int)a.size();
    vector<int> bounds = {0};  // run k is a[bounds[k] .. bounds[k + 1])
    for (int i = 1; i < n; i++)
        if (a[i] < a[i - 1]) bounds.push_back(i);
    bounds.push_back(n);

    int rounds = 0;
    while (bounds.size() > 2) {  // more than one run
        vector<int> next = {0};
        for (size_t k = 0; k + 2 < bounds.size(); k += 2) {
            inplace_merge(a.begin() + bounds[k], a.begin() + bounds[k + 1], a.begin() + bounds[k + 2]);
            next.push_back(bounds[k + 2]);
        }
        if (bounds.size() % 2 == 0) next.push_back(n);  // odd number of runs: keep the last one
        bounds = next;
        rounds++;
    }
    return rounds;
}

int main() {
    vector<int> a = {2, 5, 9, 1, 4, 3, 8};
    assert(naturalMergeSort(a) == 2);
    assert((a == vector<int>{1, 2, 3, 4, 5, 8, 9}));

    vector<int> sorted = {1, 2, 2, 3}, reversed = {5, 4, 3, 2, 1}, empty;
    assert(naturalMergeSort(sorted) == 0);    // one run already
    assert(naturalMergeSort(reversed) == 3);  // 5 runs, then 3, then 2, then 1
    assert(naturalMergeSort(empty) == 0);
    assert(is_sorted(reversed.begin(), reversed.end()));
    cout << "All tests passed\n";
}
```

## 8. The in-place merge idea

Can you merge two neighbouring pieces **without** the O(n) buffer? Yes, but you pay with time. The tool is a **rotation**: it swaps two neighbouring blocks while keeping the order inside each block. `std::rotate` does it in linear time with O(1) space.

Merge `[1 5 7]` and `[2 3 8]`, stored as `1 5 7 | 2 3 8`:

1. Take the middle value of the longer piece (here both have 3 items, so use the left one): 5.
2. Binary search the other piece for the values smaller than 5: `2 3`.
3. Rotate the block `5 7` with the block `2 3`: the array is now `1 2 3 5 7 8`.
4. The 5 is now in its final place. So merge `[1] + [2 3]` and `[7] + [8]` with the same method, until a piece is empty. Leave the 5 out, or the recursion may never end. If the right piece is longer, do the mirror image.

Because a longer piece is halved at each step, the recursion is O(log n) deep, and each depth moves O(n) items. So one merge of n items costs O(n log n) time, and a whole merge sort costs O(n log^2 n), with O(log n) stack space. Merges that take O(n) time and O(1) space exist, but they are long and hard. In an interview, name this trade-off. [P2](#p2-merge-two-sorted-arrays-without-extra-space-classic-medium) is the version that does get asked.

## 9. External sorting: the idea

What if the data does not fit in memory? Merge sort still works, because merging reads each list **from front to back**. It needs only the front of each list in memory.

1. Load as much as fits, sort it, and write it to disk as a sorted **run**.
2. Merge the runs. Read each run block by block, and write the output block by block.

```text
file on disk:  9 4 7 1 8 2 6 3          memory holds 4 numbers
make runs:     [1 4 7 9]  [2 3 6 8]     two sorted files
merge:         1 2 3 4 6 7 8 9          only the run fronts are in memory
```

A 100 GB file with 4 GB of memory gives 25 runs. One **25-way merge** can join them, with a min-heap that holds the front item of every run (see [K-way merge](../05-core-patterns/16-k-way-merge.md)). The details, such as what to do with very many runs, are in [External sorting and sorting networks](09-external-sorting-and-sorting-networks.md).

## 10. The counting trick

### Why you may sort and still count

Count the **inversions** of `[6, 3, 8, 5, 2, 7, 4, 1]`: pairs i < j with `a[i] > a[j]`. Checking every pair is O(n^2). Instead, cut the array in the middle. Every pair is in exactly one of three groups.

```text
          left half              right half
        [ 6  3  8  5 ]    |    [ 2  7  4  1 ]
          both here: counted by the left call
                                 both here: counted by the right call
          one here   and          one here: a crossing pair, counted now
```

For a **crossing** pair, `i < j` is true because i is on the left and j is on the right. The exact positions inside a half no longer matter. So after a half has counted its own pairs, you may **sort it**. Sorted halves make the crossing pairs easy to count.

### Counting during the merge

Both halves are now sorted. Merge them. Each time you take a **right** item first, it is smaller than **every left item that is still waiting**. So add `mid - i`.

| Take | From | Left items still waiting | Inversions added |
|---|---|---|---|
| 1 | right | `3 5 6 8` | 4 |
| 2 | right | `3 5 6 8` | 4 |
| 3 | left | | 0 |
| 4 | right | `5 6 8` | 3 |
| 5 | left | | 0 |
| 6 | left | | 0 |
| 7 | right | `8` | 1 |
| 8 | left | | 0 |

The crossing pairs are `4 + 4 + 3 + 1 = 12`. The left half had 3 inversions of its own and the right half had 4. The total is `3 + 4 + 12 = 19`.

Left items that are already gone are at most as large as the right item, so they form no inversion with it. That includes equal items, **because ties take the left one first**.

### Three ways to count

| Way | How | Use it when |
|---|---|---|
| A. Total, inside the merge | Taking a right item: add `mid - i` | The test is `a[i] > a[j]` and you want one number |
| B. Per element, inside the merge | Taking a left item: add `j - mid` to **that item** | You need a count for each element ([P5](#p5-count-of-smaller-numbers-after-self-leetcode-315-hard)) |
| C. A separate loop before the merge | For each left item in sorted order, move a pointer through the right half | The test differs from the sort order ([P6](#p6-reverse-pairs-leetcode-493-hard), [P7](#p7-count-of-range-sum-leetcode-327-hard)) |

Way C works when the pointer never has to move back. For a test on x (left value) and y (right value), this is enough: **if (x, y) counts, then a bigger x with the same y also counts, and so does the same x with a smaller y.** The tests `x > y`, `x > 2 * y` and `x > y + 5` all pass.

```cpp compile
// Counts pairs i < j for which counts(a[i], a[j]) is true. Sorts a[left..right) on the way.
// Rule needed: if counts(x, y) is true, it stays true for a bigger x and for a smaller y.
template <class Test>
long long countPairs(vector<long long>& a, int left, int right, Test counts) {
    if (right - left < 2) return 0;
    int mid = left + (right - left) / 2;
    long long total = countPairs(a, left, mid, counts) + countPairs(a, mid, right, counts);
    int j = mid;
    for (int i = left; i < mid; i++) {
        while (j < right && counts(a[i], a[j])) j++;  // never moves back, because a[i] only grows
        total += j - mid;                             // a[mid..j) are the partners of a[i]
    }
    inplace_merge(a.begin() + left, a.begin() + mid, a.begin() + right);
    return total;
}
```

If your test points the other way, such as `x <= y + 5`, the partners of x are at the **end** of the right half. Move the pointer to the first partner and add `right - j`. The pointer still only moves forward.

### Merge counting or a tree?

| Tool | Time for n items | Good | Limit |
|---|---|---|---|
| Merge sort counting | O(n log n) | Any values, large or negative, with no preparation | Needs the whole input first |
| [Fenwick tree](../12-advanced-data-structures/03-fenwick-tree.md) | O(n log n) | Answers while items arrive | Values must be mapped to small indexes first |
| [Order statistics tree](../12-advanced-data-structures/07-order-statistics-and-pbds.md) | O(n log n) | Supports insert, delete and rank | Not part of standard C++ |

## 11. Solved problems

### P1. Sort an Array ([LeetCode 912](https://leetcode.com/problems/sort-an-array/), Medium)

**Problem:** Sort an array of up to 50,000 integers in ascending order. Do not call a built-in sort. Take O(n log n) time and as little extra space as you can.

**Example:** `[5, 2, 3, 1]` gives `[1, 2, 3, 5]`.

**Pattern:** Sorting, Divide and conquer

**How to recognize it:** "Without built-in functions" plus "O(n log n)" asks you to write merge sort, heap sort or a careful quick sort. Merge sort has no bad inputs.

**Brute force:** Insertion sort is O(n^2). A reversed array of 50,000 items needs about 1.25 billion shifts.

**Key idea:** Merge sort with one buffer and two small improvements. Skip the merge if the pieces are already in order. When the left piece is used up, stop: the rest of the right piece is already in its place.

**Dry run:** on `[5, 2, 3, 1]`.

| Merge | Already in order? | Array afterwards |
|---|---|---|
| `[5]` + `[2]` | no, 5 > 2 | `2 5 3 1` |
| `[3]` + `[1]` | no, 3 > 1 | `2 5 1 3` |
| `[2 5]` + `[1 3]` | no, 5 > 1 | `1 2 3 5` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    vector<int> buffer;

    void sortRange(vector<int>& nums, int left, int right) {
        if (right - left < 2) return;
        int mid = left + (right - left) / 2;
        sortRange(nums, left, mid);
        sortRange(nums, mid, right);
        if (nums[mid - 1] <= nums[mid]) return;  // already in order
        int i = left, j = mid, out = left;
        while (i < mid && j < right) buffer[out++] = nums[j] < nums[i] ? nums[j++] : nums[i++];
        while (i < mid) buffer[out++] = nums[i++];
        // The right items that are still waiting are already in their final places.
        copy(buffer.begin() + left, buffer.begin() + out, nums.begin() + left);
    }

public:
    vector<int> sortArray(vector<int>& nums) {
        buffer.resize(nums.size());
        sortRange(nums, 0, (int)nums.size());
        return nums;
    }
};

int main() {
    Solution solution;
    vector<int> a = {5, 2, 3, 1}, one = {7}, b = {5, 1, 1, 2, 0, 0}, c = {3, -1, -1, -50000, 50000};
    assert((solution.sortArray(a) == vector<int>{1, 2, 3, 5}));
    assert(solution.sortArray(one) == vector<int>{7});
    assert((solution.sortArray(b) == vector<int>{0, 0, 1, 1, 2, 5}));
    assert((solution.sortArray(c) == vector<int>{-50000, -1, -1, 3, 50000}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time, from O(n) work on each of O(log n) levels. O(n) space for the buffer, plus O(log n) stack.

**Edge cases:** one item; many equal values; negative values; input that is already sorted.

**Follow-up:** "Use less memory." Heap sort needs only O(1) extra space. Here the values also lie between -50,000 and 50,000, so [counting sort](04-non-comparison-sorts.md) takes O(n + range) time.

### P2. Merge two sorted arrays without extra space (Classic, Medium)

**Problem:** Arrays `a` (n items) and `b` (m items) are sorted. Without a third array, move the n smallest values into `a` and the rest into `b`, with both sorted.

**Example:** `a = [1, 4, 7, 8]`, `b = [2, 3, 9]` becomes `a = [1, 2, 3, 4]`, `b = [7, 8, 9]`.

**Pattern:** In-place array manipulation, Sorting

**How to recognize it:** Two sorted inputs, "without extra space", and neither array has free room. If one array has empty room at its end, it is the easier [Merge Sorted Array](../02-arrays-strings-hashing/01-arrays-from-zero.md): fill from the back.

**Brute force:** While the largest value of `a` is bigger than the smallest of `b`, swap them. Then move both new values left or right to their places. Each round costs O(n + m), so the total can reach O((n + m) * min(n, m)).

**Key idea:** First put the right **values** into the right array, and fix the order later. The large values at the end of `a` must trade places with the small values at the start of `b`. Then sort each array.

**Dry run:** `i` starts at the end of `a`, `j` at the start of `b`.

| i | j | a[i] | b[j] | Action | a | b |
|---|---|---|---|---|---|---|
| 3 | 0 | 8 | 2 | swap | `1 4 7 2` | `8 3 9` |
| 2 | 1 | 7 | 3 | swap | `1 4 3 2` | `8 7 9` |
| 1 | 2 | 4 | 9 | stop, 4 <= 9 | | |

Sorting each array gives `1 2 3 4` and `7 8 9`.

**Why every value in `a` ends up at most every value in `b`.** Say you made k swaps. So the k largest of `a` left, and the k smallest of `b` arrived.

- The values that **stayed** in `a` are at most the values that **stayed** in `b`, because the loop stopped (or one side ran out).
- The values that stayed in `a` are at most those that left it, and the values that arrived from `b` are at most those that stayed there. Both arrays were sorted.
- The arrived values are smaller than the departed ones. In the last swap, the smallest departed value was bigger than the largest arrived value.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

void mergeBySwapAndSort(vector<int>& a, vector<int>& b) {
    int i = (int)a.size() - 1, j = 0;
    while (i >= 0 && j < (int)b.size() && a[i] > b[j]) swap(a[i--], b[j++]);
    sort(a.begin(), a.end());
    sort(b.begin(), b.end());
}

// The "gap method": compare items that are gap positions apart, then roughly halve the gap.
void mergeByGap(vector<int>& a, vector<int>& b) {
    int n = (int)a.size(), total = n + (int)b.size();
    auto at = [&](int k) -> int& { return k < n ? a[k] : b[k - n]; };  // both arrays as one
    int gap = total;
    while (gap > 1) {
        gap = (gap + 1) / 2;  // round up, so that the last pass has gap 1
        for (int k = 0; k + gap < total; k++)
            if (at(k) > at(k + gap)) swap(at(k), at(k + gap));
    }
}

int main() {
    for (auto method : {mergeBySwapAndSort, mergeByGap}) {
        vector<int> a = {1, 4, 7, 8}, b = {2, 3, 9};
        method(a, b);
        assert((a == vector<int>{1, 2, 3, 4}) && (b == vector<int>{7, 8, 9}));
        vector<int> c = {5, 6}, d = {1, 2, 3};  // every value of d belongs before c
        method(c, d);
        assert((c == vector<int>{1, 2}) && (d == vector<int>{3, 5, 6}));
        vector<int> empty, e = {1};
        method(empty, e);
        assert(empty.empty() && e == vector<int>{1});
    }
    cout << "All tests passed\n";
}
```

**Complexity:** Swap and sort takes O(n log n + m log m) time and no second array (`std::sort` uses a small recursion stack). The gap method takes O((n + m) log(n + m)) time, because there are O(log(n + m)) passes, and O(1) space.

**Edge cases:** one array empty; no swap needed; every value of one array must move.

**Follow-up:** "Do it without calling a sort." Use the gap method, a relative of [shell sort](01-elementary-sorts.md). For these arrays of total length 7 the gaps are 4, 2, 1. The proof that one pass per gap is enough is not short, so most people learn it as a known method.

### P3. Count inversions in an array (Classic, Medium)

**Problem:** Count the pairs i < j with `a[i] > a[j]`. n is up to 100,000.

**Example:** `[2, 4, 1, 3, 5]` gives `3`: the pairs (2, 1), (4, 1) and (4, 3).

**Pattern:** Merge sort counting

**How to recognize it:** Pairs, "i before j", and a comparison of the two values. Phrases such as "how far from sorted" mean the same.

**Brute force:** Check every pair. O(n^2), about 5 billion pairs for n = 100,000.

**Key idea:** Inversions = those in the left half + those in the right half + crossing ones. During the merge, a right item that goes first adds the number of waiting left items.

**Dry run:** on `[2, 4, 1, 3, 5]`.

| Merge | Right items that go before a waiting left item | Added | Total |
|---|---|---|---|
| `[2]` + `[4]` | none | 0 | 0 |
| `[3]` + `[5]` | none | 0 | 0 |
| `[1]` + `[3 5]` | none | 0 | 0 |
| `[2 4]` + `[1 3 5]` | 1 adds 2, then 3 adds 1 | 3 | 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long sortAndCount(vector<int>& a, vector<int>& buffer, int left, int right) {
    if (right - left < 2) return 0;
    int mid = left + (right - left) / 2;
    long long count = sortAndCount(a, buffer, left, mid) + sortAndCount(a, buffer, mid, right);
    int i = left, j = mid;
    for (int out = left; out < right; out++) {
        if (i < mid && (j == right || a[i] <= a[j])) {
            buffer[out] = a[i++];
        } else {
            count += mid - i;  // a[j] is smaller than every waiting left item (0 if none wait)
            buffer[out] = a[j++];
        }
    }
    copy(buffer.begin() + left, buffer.begin() + right, a.begin() + left);
    return count;
}

long long countInversions(vector<int> a) {  // a copy, so the caller's array does not change
    vector<int> buffer(a.size());
    return sortAndCount(a, buffer, 0, (int)a.size());
}

int main() {
    assert(countInversions({2, 4, 1, 3, 5}) == 3);
    assert(countInversions({6, 3, 8, 5, 2, 7, 4, 1}) == 19);
    assert(countInversions({}) == 0);
    assert(countInversions({2, 2, 2}) == 0);  // equal values are not inversions
    vector<int> reversed(100000);
    iota(reversed.rbegin(), reversed.rend(), 0);
    assert(countInversions(reversed) == 4999950000LL);  // n(n-1)/2, too big for int
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time, because counting adds O(1) to each merge step. O(n) space.

**Edge cases:** empty array; all equal; a reversed array, which has the most inversions.

**Follow-up:** "Why is this the minimum number of adjacent swaps to sort?" Swapping two neighbours changes the count by at most 1, so you need **at least** that many swaps. While the array is unsorted, some neighbours are in the wrong order, and swapping them removes exactly one inversion. So that many swaps are also **enough**.

### P4. New Year Chaos: minimum adjacent swaps with a limit per person (Classic, Medium)

**Problem:** People numbered 1 to n stand in a queue in that order. A person may bribe the one **directly in front** to swap places, at most twice per person. Numbers stay with people. Given the final queue `q`, return the minimum number of bribes, or -1 if the queue is impossible.

**Example:** `[2, 1, 5, 3, 4]` gives `3`: 2 bribes once and 5 bribes twice. `[2, 5, 1, 3, 4]` gives `-1`, because 5 moved from place 5 to place 2.

**Pattern:** Merge sort counting

**How to recognize it:** A bribe is an **adjacent swap**. "Minimum adjacent swaps" means inversions. The new part is the limit per person.

**Brute force:** Search all queues that bribes can reach. There are up to n! of them.

**Key idea:**

1. Take any pair with the bigger number in front. The bigger one must have bribed the smaller one at some time. Bubble sort, played backwards, shows that one bribe per such pair is enough. So person v pays k bribes, where k is the number of **smaller people behind v**. The queue is possible exactly when every k is at most 2.
2. Let L be the number of larger people in front of v. Then v has moved forward `k - L` places. So if some v moved forward more than 2 places, then k > 2: impossible.
3. The other direction: say some k > 2, and take the **largest** such v. A larger y in front of v would also be in front of everyone counted in k. With v, that is at least k + 1 bribes for y, but v is the largest with more than 2. So L = 0, and v moved forward k > 2 places. **The simple position test finds every impossible queue.**
4. If the test passes, the answer is the number of inversions. With limit 2 there is a shortcut. A larger person y started behind place v and moved forward at most 2, so y is now at index `v - 2` or later (counting from 0). Scan only from there.

**Dry run:** on `[2, 1, 5, 3, 4]`. All people pass the position test.

| i | v = q[i] | Indexes scanned | Larger values found | Total |
|---|---|---|---|---|
| 0 | 2 | none | | 0 |
| 1 | 1 | 0 | 2 | 1 |
| 2 | 5 | none (the scan would start at 3) | | 1 |
| 3 | 3 | 1, 2 | 5 | 2 |
| 4 | 4 | 2, 3 | 5 | 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

bool movedTooFar(const vector<int>& q, int limit) {
    for (int i = 0; i < (int)q.size(); i++)
        if (q[i] - (i + 1) > limit) return true;
    return false;
}

// Limit 2, O(n).
long long minimumBribes(const vector<int>& q) {
    if (movedTooFar(q, 2)) return -1;
    long long bribes = 0;
    for (int i = 0; i < (int)q.size(); i++)
        for (int j = max(0, q[i] - 2); j < i; j++) bribes += q[j] > q[i];
    return bribes;
}

long long sortAndCount(vector<int>& a, int left, int right) {
    if (right - left < 2) return 0;
    int mid = left + (right - left) / 2;
    long long count = sortAndCount(a, left, mid) + sortAndCount(a, mid, right);
    for (int i = left, j = mid; j < right; j++) {
        while (i < mid && a[i] <= a[j]) i++;
        count += mid - i;  // left items larger than a[j]
    }
    inplace_merge(a.begin() + left, a.begin() + mid, a.begin() + right);
    return count;
}

// Any limit, O(n log n).
long long bribesWithLimit(vector<int> q, int limit) {
    if (movedTooFar(q, limit)) return -1;
    return sortAndCount(q, 0, (int)q.size());
}

int main() {
    assert(minimumBribes({2, 1, 5, 3, 4}) == 3);
    assert(minimumBribes({2, 5, 1, 3, 4}) == -1);
    assert(minimumBribes({1}) == 0);
    assert(minimumBribes({2, 3, 4, 5, 1}) == 4);  // 1 is pushed far back, which is allowed
    assert(minimumBribes({1, 2, 5, 3, 7, 8, 6, 4}) == 7);
    assert(bribesWithLimit({4, 1, 2, 3}, 2) == -1);
    assert(bribesWithLimit({4, 1, 2, 3}, 3) == 3);
    cout << "All tests passed\n";
}
```

**Complexity:** The first version takes O(n) time and O(1) space. Each scan is at most one longer than the number of places v moved **back**. Moves back and forward balance over the whole queue, and nobody moved more than 2 forward, so all scans together are O(n). The second version takes O(n log n) time and O(n) space.

**Edge cases:** a queue with no bribes; a person pushed many places back; an impossible person near the end.

**Follow-up:** "The limit is k, not 2." Use the second version.

### P5. Count of Smaller Numbers After Self ([LeetCode 315](https://leetcode.com/problems/count-of-smaller-numbers-after-self/), Hard)

**Problem:** For each `nums[i]`, count the elements to its right that are strictly smaller. n is up to 100,000.

**Example:** `[5, 2, 6, 1]` gives `[2, 1, 1, 0]`. After 5 come the smaller values 2 and 1.

**Pattern:** Merge sort counting

**How to recognize it:** "Smaller", "to the right" and "for each element" mean inversions, counted separately for each left item.

**Brute force:** For each i, scan everything after it. O(n^2), about 5 billion comparisons.

**Key idea:** Sorting moves values, so you would forget whose count to raise. Therefore sort the **indices** by their values. When a left index is taken, the `j - mid` right items already taken are strictly smaller than it and come after it.

**Dry run:** on `[5, 2, 6, 1]`. `counts` is listed in the original order.

| Merge (shown as values) | Order taken | Counts raised | counts |
|---|---|---|---|
| `[5]` + `[2]` | 2, 5 | 5 gets 1 | `[1, 0, 0, 0]` |
| `[6]` + `[1]` | 1, 6 | 6 gets 1 | `[1, 0, 1, 0]` |
| `[2 5]` + `[1 6]` | 1, 2, 5, 6 | 2 gets 1, 5 gets 1 | `[2, 1, 1, 0]` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    void sortRange(const vector<int>& nums, vector<int>& order, vector<int>& buffer,
                   vector<int>& counts, int left, int right) {
        if (right - left < 2) return;
        int mid = left + (right - left) / 2;
        sortRange(nums, order, buffer, counts, left, mid);
        sortRange(nums, order, buffer, counts, mid, right);
        int i = left, j = mid;
        for (int out = left; out < right; out++) {
            // On a tie take the left one first: an equal value is not "smaller".
            if (i < mid && (j == right || nums[order[i]] <= nums[order[j]])) {
                counts[order[i]] += j - mid;
                buffer[out] = order[i++];
            } else {
                buffer[out] = order[j++];
            }
        }
        copy(buffer.begin() + left, buffer.begin() + right, order.begin() + left);
    }

public:
    vector<int> countSmaller(vector<int>& nums) {
        int n = (int)nums.size();
        vector<int> order(n), buffer(n), counts(n, 0);
        iota(order.begin(), order.end(), 0);  // order[k] is an index into nums
        sortRange(nums, order, buffer, counts, 0, n);
        return counts;
    }
};

int main() {
    Solution solution;
    vector<int> a = {5, 2, 6, 1}, one = {-1}, equal = {-1, -1}, b = {2, 0, 1};
    assert((solution.countSmaller(a) == vector<int>{2, 1, 1, 0}));
    assert(solution.countSmaller(one) == vector<int>{0});
    assert((solution.countSmaller(equal) == vector<int>{0, 0}));
    assert((solution.countSmaller(b) == vector<int>{2, 0, 0}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for the merge sort. O(n) space for `order`, `buffer` and the answer, plus O(log n) stack.

**Edge cases:** one element; equal values; negative values.

**Follow-up:** "Solve it without merge sort." Read from right to left and keep value counts in a [Fenwick tree](../12-advanced-data-structures/03-fenwick-tree.md). The values lie between -10,000 and 10,000, so shift them to positive indexes. [AVL trees](../07-trees/07-avl-tree.md) shows a tree version of the same task.

### P6. Reverse Pairs ([LeetCode 493](https://leetcode.com/problems/reverse-pairs/), Hard)

**Problem:** Count the pairs i < j with `nums[i] > 2 * nums[j]`. n is up to 50,000, and values use the whole `int` range.

**Example:** `[1, 3, 2, 3, 1]` gives `2`: each 3 pairs with the last 1.

**Pattern:** Merge sort counting

**How to recognize it:** Pairs with i < j and a comparison of the two values. The comparison has an extra factor, so it differs from the sort order.

**Brute force:** Check every pair. O(n^2), about 1.25 billion pairs.

**Key idea:** Count **before** merging, in a separate loop (way C). You cannot count inside the merge: for a left 3 and a right 2, the merge takes the 2 first, but `3 > 4` is false. As the left value grows, its partners are a growing front part of the right half.

**Dry run:** on `[1, 3, 2, 3, 1]`. Only merges are shown.

| Merge | Pairs found | Total |
|---|---|---|
| `[1]` + `[3]` | none, 1 > 6 is false | 0 |
| `[3]` + `[1]` | (3, 1), since 3 > 2 | 1 |
| `[2]` + `[1 3]` | none, 2 > 2 is false | 1 |
| `[1 3]` + `[1 2 3]` | left 1: none. Left 3: only with the right 1 | 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    long long sortAndCount(vector<int>& nums, int left, int right) {
        if (right - left < 2) return 0;
        int mid = left + (right - left) / 2;
        long long count = sortAndCount(nums, left, mid) + sortAndCount(nums, mid, right);
        int j = mid;
        for (int i = left; i < mid; i++) {
            while (j < right && nums[i] > 2LL * nums[j]) j++;  // 2LL: 2 * nums[j] can overflow int
            count += j - mid;
        }
        inplace_merge(nums.begin() + left, nums.begin() + mid, nums.begin() + right);
        return count;
    }

public:
    int reversePairs(vector<int>& nums) {
        // At most 50,000 * 49,999 / 2 pairs, about 1.25 billion, so the answer fits in int.
        return (int)sortAndCount(nums, 0, (int)nums.size());
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 3, 2, 3, 1}, b = {2, 4, 3, 5, 1}, one = {1};
    vector<int> big = {INT_MAX, INT_MAX, INT_MAX}, negative = {-5, -5};
    assert(solution.reversePairs(a) == 2);
    assert(solution.reversePairs(b) == 3);
    assert(solution.reversePairs(one) == 0);
    assert(solution.reversePairs(big) == 0);
    assert(solution.reversePairs(negative) == 1);  // -5 > -10
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time. At each merge, `i` and `j` only move forward, and `std::inplace_merge` is linear when it can get a temporary buffer. O(n) space for that buffer, plus O(log n) stack.

**Edge cases:** doubling near the `int` limits; negative values, where two equal values form a pair.

**Follow-up:** "Count `nums[i] > nums[j] + d`." Only the test in the `while` changes. Compute it in `long long`.

### P7. Count of Range Sum ([LeetCode 327](https://leetcode.com/problems/count-of-range-sum/), Hard)

**Problem:** Count the subarrays (pieces with no gaps) whose sum lies in `[lower, upper]`. n is up to 100,000, values use the whole `int` range, and the answer fits in `int`.

**Example:** `nums = [-2, 5, -1]`, `lower = -2`, `upper = 2` gives `3`: `[-2]`, `[-1]` and `[-2, 5, -1]`.

**Pattern:** Merge sort counting, Prefix sum

**How to recognize it:** "Number of range sums inside an interval". Negative values rule out a sliding window. An interval, not one exact sum, rules out a plain hash map.

**Brute force:** Extend a running sum from every start. O(n^2), about 5 billion subarrays.

**Key idea:** Let `P[k]` be the sum of the first k values, with `P[0] = 0` (see [prefix sums](../05-core-patterns/06-prefix-sums.md)). A subarray sum is `P[j] - P[i]` with i < j. So count pairs with `lower <= P[j] - P[i] <= upper` by merge sort on P. For each left value x, the partners are one block of the sorted right half. Both ends of the block only move right as x grows.

**Dry run:** `P = [0, -2, 3, 2]`. A right value y is a partner of x when `x - 2 <= y <= x + 2`.

| Merge | x | Wanted y | Partners | Total |
|---|---|---|---|---|
| `[0]` + `[-2]` | 0 | -2 to 2 | -2 | 1 |
| `[3]` + `[2]` | 3 | 1 to 5 | 2 | 2 |
| `[-2 0]` + `[2 3]` | -2 | -4 to 0 | none | 2 |
| `[-2 0]` + `[2 3]` | 0 | -2 to 2 | 2 | 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    long long sortAndCount(vector<long long>& p, int left, int right, int lower, int upper) {
        if (right - left < 2) return 0;
        int mid = left + (right - left) / 2;
        long long count = sortAndCount(p, left, mid, lower, upper)
                        + sortAndCount(p, mid, right, lower, upper);
        int low = mid, high = mid;  // partners of p[i] are p[low..high)
        for (int i = left; i < mid; i++) {
            while (low < right && p[low] - p[i] < lower) low++;
            while (high < right && p[high] - p[i] <= upper) high++;
            count += high - low;
        }
        inplace_merge(p.begin() + left, p.begin() + mid, p.begin() + right);
        return count;
    }

public:
    int countRangeSum(vector<int>& nums, int lower, int upper) {
        vector<long long> prefix(nums.size() + 1, 0);  // prefix[0] = 0 is the empty start
        for (int i = 0; i < (int)nums.size(); i++) prefix[i + 1] = prefix[i] + nums[i];
        return (int)sortAndCount(prefix, 0, (int)prefix.size(), lower, upper);
    }
};

int main() {
    Solution solution;
    vector<int> a = {-2, 5, -1}, zero = {0};
    vector<int> huge = {-2147483647, 0, -2147483647, 2147483647};  // prefix sums leave int
    assert(solution.countRangeSum(a, -2, 2) == 3);
    assert(solution.countRangeSum(zero, 0, 0) == 1);
    assert(solution.countRangeSum(huge, -564, 3864) == 3);
    mt19937 rng(9);
    for (int test = 0; test < 500; test++) {
        vector<int> values(1 + rng() % 30);
        for (int& value : values) value = (int)(rng() % 11) - 5;
        int lower = (int)(rng() % 11) - 5, upper = lower + (int)(rng() % 6);
        int expected = 0;
        for (int i = 0; i < (int)values.size(); i++) {
            int sum = 0;
            for (int j = i; j < (int)values.size(); j++) {
                sum += values[j];
                expected += sum >= lower && sum <= upper;
            }
        }
        assert(solution.countRangeSum(values, lower, upper) == expected);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time, because `i`, `low` and `high` only move forward in each merge, and `std::inplace_merge` is linear when it can get a buffer. O(n) space.

**Edge cases:** prefix sums beyond `int`; a single element; `lower == upper`.

**Follow-up:** "Another way?" Walk the prefix sums and ask a [Fenwick tree](../12-advanced-data-structures/03-fenwick-tree.md) how many earlier ones lie in `[P[j] - upper, P[j] - lower]`. First compress the values: replace each by its rank in sorted order.

## Common pitfalls

1. **Wrong base case.** With half-open ranges, `if (left >= right) return;` lets a one-item range call itself forever. Write `if (right - left < 2) return;`.
2. **Taking the right item on a tie.** `if (a[i] < a[j]) takeLeft` loses stability. When counting inversions, it also counts equal values as pairs.
3. **Passing vectors by value.** If every call copies the whole array, about 2n calls cost O(n^2). Pass by reference and share one buffer.
4. **`int` for counts or sums.** n = 100,000 allows 4,999,950,000 inversions. Prefix sums can leave `int` too. Use `long long`.
5. **Overflow in the test.** `nums[i] > 2 * nums[j]` overflows for large values. Write `2LL * nums[j]`.
6. **Counting inside the merge when the test differs from the sort order.** For `a[i] > 2 * a[j]` this misses pairs. Count in a separate loop first.
7. **Resetting the counting pointer.** If `j = mid` is set inside the `for` loop, each merge becomes O(n^2). Set it once, before the loop.
8. **Forgetting `P[0] = 0`.** Without it you lose every subarray that starts at index 0.

## Practice list

- [ ] [Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/) (LeetCode 21, Easy): the merge step, by relinking nodes.
- [ ] [Sort List](https://leetcode.com/problems/sort-list/) (LeetCode 148, Medium): find the middle with slow and fast pointers, cut, sort both, merge.
- [ ] [Global and Local Inversions](https://leetcode.com/problems/global-and-local-inversions/) (LeetCode 775, Medium): count both, then look for the O(n) observation.
- [ ] [Minimum Adjacent Swaps to Reach the Kth Smallest Number](https://leetcode.com/problems/minimum-adjacent-swaps-to-reach-the-kth-smallest-number/) (LeetCode 1850, Medium): build the target, match equal digits in order, count inversions.
- [ ] [Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) (LeetCode 23, Hard): merge the lists in pairs, round after round.
- [ ] [Number of Pairs Satisfying Inequality](https://leetcode.com/problems/number-of-pairs-satisfying-inequality/) (LeetCode 2426, Hard): subtract the two arrays, then count with way C.
- [ ] [Create Sorted Array through Instructions](https://leetcode.com/problems/create-sorted-array-through-instructions/) (LeetCode 1649, Hard): for each element, count earlier smaller and earlier larger ones.
- [ ] [Count Good Triplets in an Array](https://leetcode.com/problems/count-good-triplets-in-an-array/) (LeetCode 2179, Hard): map to positions, then count smaller before and larger after each middle item.

## Interview questions

<details>
<summary><strong>Q1. Why is merge sort O(n log n) on every input?</strong></summary>

It always splits in the middle, so there are about log2(n) levels whatever the values are. The merges on one level handle n items in total, which is O(n). Multiply the two. With an extra "already in order" check, sorted input drops to O(n).

</details>

<details>
<summary><strong>Q2. When do you choose merge sort over quick sort?</strong></summary>

I choose merge sort when I need a stable order or a guaranteed O(n log n) worst case. It also fits linked lists and data on disk, because it reads from front to back. For an array in memory with no such need, quick sort is common because it needs no O(n) buffer.

</details>

<details>
<summary><strong>Q3. Sorting destroys positions. Why can you still count pairs with i < j?</strong></summary>

A crossing pair has i in the left half and j in the right half, so i < j holds however each half is ordered. Pairs inside one half are counted by the recursive call, before that half is merged with anything. So every pair is counted exactly once.

</details>

<details>
<summary><strong>Q4. How do you sort a 100 GB file with 4 GB of memory?</strong></summary>

I read about 4 GB at a time, sort it in place (a merge sort buffer would halve the chunk), and write it out as a sorted run. That gives about 25 runs. Then I do a 25-way merge with a min-heap, reading each run and writing the output in blocks. The data is read twice and written twice. In practice the sorting memory is a bit less than 4 GB, so there may be a few more runs.

</details>

<details>
<summary><strong>Q5. How do you sort a linked list with O(1) extra space?</strong></summary>

Use bottom-up merge sort. Cut the list into pieces of width 1, 2, 4 and so on, merge neighbouring pieces by changing `next` pointers, and join the results. There is no recursion and no buffer, and the time stays O(n log n).

</details>
