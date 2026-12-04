# Elementary Sorts

> **Level:** Beginner · **Priority:** T2 · **Time:** 150 min · **Read first:** [Big-O from zero](../00-start-here/03-big-o-from-zero.md), [Arrays from zero](../02-arrays-strings-hashing/01-arrays-from-zero.md) · **Next:** [Merge sort](02-merge-sort.md)

Elementary sorts are the short, simple sorting methods: bubble, selection, insertion and shell sort. Interviewers use them to check that you can write a loop correctly, analyze it, and say when a simple method is the right one.

## Quick revision

- **Bubble, selection and insertion sort** take O(n^2) time on average and in the worst case. They need O(1) extra space.
- An **inversion** is a pair of items in the wrong order. A sorted array has none. A reversed array of different values has n(n-1)/2.
- **Bubble sort:** swap neighbours that are out of order. After k passes, the k largest items are at the end. With an early-exit flag, sorted input costs O(n). Stable.
- **Selection sort:** pick the smallest of the rest and swap it to the front. Always n(n-1)/2 comparisons, but at most n-1 swaps. **Not stable.**
- **Insertion sort:** take the next item and shift bigger items right until it fits. O(n + I) time, where I is the number of inversions. Stable. Usually the best of the three.
- **Shell sort:** insertion sort on items that are `gap` positions apart, with shrinking gaps. **Not stable.** Its speed depends on the gaps.
- **Stable** means that items with equal keys keep their original order.
- Bubble sort's number of swaps equals the number of inversions. That is also the **minimum number of adjacent swaps** needed to sort.
- n up to a few thousand: O(n^2) is usually fine. n = 100,000: it is too slow.
- In real C++ code, use `std::sort` (not stable) or `std::stable_sort` (stable).
- On a **linked list**, insertion sort only changes pointers.
- **Two groups only** (even and odd) need one O(n) pass, not a sort. **Small integer values** can be counted instead of compared.
- **Timsort** finds already sorted pieces, grows short ones with insertion sort, and merges them. It is stable.
- **Stooge sort** is about O(n^2.71). **Bogosort** needs about n! shuffles on average.

## How to recognize it

First decide whether a simple sort is enough. Ask these three questions.

1. Do you need the items in order, or does the question ask **how** a sort moves them (swaps, shifts, passes)?
2. Is n at most a few thousand, or is the data **almost sorted** (each item only a few places from its final place, called its **home**)?
3. Is there a reason not to call `std::sort`? For example: you must show the method, the data is a linked list, writing to memory is expensive, or items arrive one at a time.

If all three answers are yes, use an elementary sort. If only question 3 is "no", call `std::sort`. If question 2 is "no", you need an O(n log n) method or a counting method.

| Words in the problem | What they tell you |
|---|---|
| "implement sorting yourself", small n | Insertion sort is short and hard to get wrong |
| "almost sorted", "each element is at most k positions away" | Insertion sort takes O(nk). If k is large, use a [heap](../05-core-patterns/14-top-k-and-heaps.md) |
| "minimum number of **adjacent** swaps" to sort | Count the inversions |
| "writes are expensive", "as few swaps as possible" in a simple sort | Selection sort: at most n-1 swaps |
| "numbers arrive one by one, keep them in order" | One insertion step for each new number |
| "sort a linked list using insertion sort" | Move nodes by changing pointers ([P4](#p4-insertion-sort-list-leetcode-147-medium)) |
| "keep the original order of equal items" | You need a stable sort |
| "how many items are not in their sorted place" | Sort a copy and compare position by position |
| "for each number, how many are smaller" | Sort and take the first position of each value, or count the values |
| "all even numbers before all odd numbers" | Only two groups: partition them, do not sort them |
| "values are between 0 and 100" | Count the values |

### Which sort made this array?

A common quiz question shows an array in the middle of sorting. A **pass** is one run of the outer loop. Each sort leaves its own mark. All three rows start from `[5, 2, 4, 1, 3]`.

| Sort | Array after 2 passes | What is always true after k passes |
|---|---|---|
| Bubble | `[2, 1, 3, 4, 5]` | The k largest items are at the end, in their final places |
| Selection | `[1, 2, 4, 5, 3]` | The k smallest items are at the front, in their final places |
| Insertion | `[2, 4, 5, 1, 3]` | The first k+1 original items are sorted among themselves. The rest are untouched |

### Which sort should you name?

```mermaid
flowchart TD
    A["Need items in order"] --> B{"Must you write the sort yourself?"}
    B -- "No" --> C["std::sort, or std::stable_sort to keep ties in order"]
    B -- "Yes" --> D{"Is n small or the data almost sorted?"}
    D -- "No" --> E["Merge sort, quick sort or heap sort"]
    D -- "Yes" --> F{"Are writes very expensive?"}
    F -- "Yes" --> G["Selection sort"]
    F -- "No" --> H["Insertion sort"]
```

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| n = 100,000 or more, and not almost sorted | [`std::sort`](05-custom-sorting.md), [merge sort](02-merge-sort.md) or [quick sort](03-quick-sort-and-quickselect.md) | n squared is 10 billion. |
| Only the k-th smallest item | [Quickselect](03-quick-sort-and-quickselect.md) | You do not need the full order. |
| Only the k largest items | [Top K with heaps](../05-core-patterns/14-top-k-and-heaps.md) | A small heap is enough. |
| The fewest possible **writes** to memory | [Cycle sort](09-external-sorting-and-sorting-networks.md) | Selection sort limits swaps, not writes. |
| Minimum number of swaps of **any** two positions | [Permutation cycles](../05-core-patterns/10-cyclic-sort.md) | Inversions count adjacent swaps only. |
| Count the inversions of a large array | [Merge sort](02-merge-sort.md) | It counts many pairs at once. Bubble sort removes one per swap. |
| Integer values in a small range | [Counting sort](04-non-comparison-sorts.md) | It takes O(n + range) time with no comparisons. |
| The values are 1 to n, each once | [Cyclic sort](../05-core-patterns/10-cyclic-sort.md) | Each value already tells you its final index. |
| Many inserts and deletes while you need the order | [Ordered set](../05-core-patterns/19-ordered-set-patterns.md) | Inserting into a sorted array costs O(n) each time. |

## 1. The idea in plain English

Think of how you sort playing cards in your hand. You pick up one new card. You move the bigger cards to the right. You put the new card into the gap. After the last card, your hand is sorted. That is insertion sort.

Most examples here use this array:

```text
index:  0  1  2  3  4
value:  5  2  4  1  3
```

To **sort** it means to put the values in increasing order: `1 2 3 4 5`. With equal values the exact name is **non-decreasing** order.

| Word | Meaning |
|---|---|
| Comparison | One question such as "is `a[i]` bigger than `a[j]`?" |
| Swap | Two items exchange places |
| Shift | One item is copied one or more places along |
| In place | The sort uses only O(1) extra memory |
| Adaptive | The sort does less work when the input is closer to sorted |
| Online | The sort can accept new items while it runs |
| Inversion | A pair of positions `i < j` with `a[i] > a[j]` |

**Inversions** measure how unsorted an array is. `[5, 2, 4, 1, 3]` has 7 of them:

```text
(5,2) (5,4) (5,1) (5,3) (2,1) (4,1) (4,3)
```

**A key fact.** Swap two neighbours that are in the wrong order. The pair itself stops being an inversion. No other pair changes, because every other item is still on the same side of both. So the count drops by exactly 1.

## 2. What "stable" means

A sort is **stable** if two items with equal keys come out in the same order as they went in. (The **key** is the part you sort by.)

Say you sort students by score:

```text
input:     (Ali, 90)  (Sara, 85)  (Omar, 90)  (Lina, 85)

stable:    (Sara, 85) (Lina, 85)  (Ali, 90)   (Omar, 90)    Sara is still before Lina

unstable:  (Lina, 85) (Sara, 85)  (Ali, 90)   (Omar, 90)    also sorted, but ties moved
```

Why do you care?

- With plain numbers you cannot see the difference. With records you can.
- You can sort by two keys in two steps. First sort by the **second** key (name). Then sort **stably** by the first key (score). Students with the same score stay in name order.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int main() {
    vector<pair<string, int>> students = {{"Sara", 85}, {"Omar", 90}, {"Lina", 85}, {"Ali", 90}};

    sort(students.begin(), students.end());  // step 1: by name (pairs compare the first part first)
    stable_sort(students.begin(), students.end(),
                [](const auto& a, const auto& b) { return a.second < b.second; });  // step 2: by score

    vector<pair<string, int>> expected = {{"Lina", 85}, {"Sara", 85}, {"Ali", 90}, {"Omar", 90}};
    assert(students == expected);
    cout << "All tests passed\n";
}
```

`std::stable_sort` is guaranteed to be stable. `std::sort` is not. For custom orders, see [Sorting with a custom order](05-custom-sorting.md).

## 3. Bubble sort

**Idea:** walk along the array. Compare each pair of neighbours. If the left one is bigger, swap them. The biggest item gets carried to the end, like a bubble rising. Repeat on the part that is left.

First pass on `[5, 2, 4, 1, 3]`:

| Compare | Action | Array |
|---|---|---|
| 5 and 2 | swap | `[2, 5, 4, 1, 3]` |
| 5 and 4 | swap | `[2, 4, 5, 1, 3]` |
| 5 and 1 | swap | `[2, 4, 1, 5, 3]` |
| 5 and 3 | swap | `[2, 4, 1, 3, 5]` |

All passes:

| Pass | Comparisons | Swaps | Array after the pass |
|---|---|---|---|
| 1 | 4 | 4 | `[2, 4, 1, 3, 5]` |
| 2 | 3 | 2 | `[2, 1, 3, 4, 5]` |
| 3 | 2 | 1 | `[1, 2, 3, 4, 5]` |
| 4 | 1 | 0 | no swaps, so stop |

There are 7 swaps in total, the same as the number of inversions.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Returns the number of swaps.
long long bubbleSort(vector<int>& a) {
    long long swaps = 0;
    for (int end = (int)a.size() - 1; end > 0; end--) {  // positions after end are final
        bool swapped = false;
        for (int i = 0; i < end; i++) {
            if (a[i] > a[i + 1]) {  // strictly bigger, so equal items never pass each other
                swap(a[i], a[i + 1]);
                swaps++;
                swapped = true;
            }
        }
        if (!swapped) break;  // no neighbours are out of order, so the array is sorted
    }
    return swaps;
}

int main() {
    vector<int> a = {5, 2, 4, 1, 3};
    assert(bubbleSort(a) == 7 && (a == vector<int>{1, 2, 3, 4, 5}));
    vector<int> empty, same = {2, 2, 2};
    assert(bubbleSort(empty) == 0 && bubbleSort(same) == 0);
    vector<int> reversed = {4, 3, 2, 1};
    assert(bubbleSort(reversed) == 6);  // 4 * 3 / 2 inversions
    cout << "All tests passed\n";
}
```

| Case | Time | Why |
|---|---|---|
| Best | O(n) | Sorted input: one pass, no swaps, stop |
| Average | O(n^2) | Random order: half of all pairs are inversions on average, n(n-1)/4 |
| Worst | O(n^2) | Reversed input: n(n-1)/2 comparisons and swaps |

**Stable:** yes, because it swaps only neighbours that are strictly out of order. **When useful:** teaching, and checking whether an array is already sorted while fixing small disorder. In practice insertion sort does the same job with less work.

A weak point: a small item near the end moves only **one place left in each pass**. `[2, 3, 4, 5, 1]` needs four passes to bring the `1` home.

## 4. Selection sort

**Idea:** find the smallest item in the unsorted part. Swap it into the first unsorted position. That position is now final.

| i | Unsorted part | Smallest | Action | Array |
|---|---|---|---|---|
| 0 | `5 2 4 1 3` | 1 at index 3 | swap indexes 0 and 3 | `[1, 2, 4, 5, 3]` |
| 1 | `2 4 5 3` | 2 at index 1 | already in place | `[1, 2, 4, 5, 3]` |
| 2 | `4 5 3` | 3 at index 4 | swap indexes 2 and 4 | `[1, 2, 3, 5, 4]` |
| 3 | `5 4` | 4 at index 4 | swap indexes 3 and 4 | `[1, 2, 3, 4, 5]` |

The last item needs no step.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Returns the number of swaps.
int selectionSort(vector<int>& a) {
    int n = a.size(), swaps = 0;
    for (int i = 0; i + 1 < n; i++) {
        int minIndex = i;
        for (int j = i + 1; j < n; j++) {
            if (a[j] < a[minIndex]) minIndex = j;
        }
        if (minIndex != i) {
            swap(a[i], a[minIndex]);  // one swap puts a final item in place
            swaps++;
        }
    }
    return swaps;
}

int main() {
    vector<int> a = {5, 2, 4, 1, 3};
    assert(selectionSort(a) == 3 && (a == vector<int>{1, 2, 3, 4, 5}));
    vector<int> empty, sorted = {1, 2, 3};
    assert(selectionSort(empty) == 0 && selectionSort(sorted) == 0);
    vector<int> duplicates = {3, 1, 3, 1};
    selectionSort(duplicates);
    assert((duplicates == vector<int>{1, 1, 3, 3}));
    cout << "All tests passed\n";
}
```

**Time:** O(n^2) in the best, average and worst case. It always scans the whole unsorted part, so it makes n(n-1)/2 comparisons even on sorted input.

**Stable:** no. A long swap can jump an item over its twin:

```text
[2a, 2b, 1]     smallest is 1, swap it with 2a
[1, 2b, 2a]     2b is now before 2a
```

**When useful:** when writing is much more expensive than comparing. It makes at most n-1 swaps.

## 5. Insertion sort

**Idea:** the left part is sorted. Take the next item (the **key**). Shift every bigger item in the left part one place right. Drop the key into the gap.

| i | Key | Items shifted | Array after |
|---|---|---|---|
| 1 | 2 | 5 | `[2, 5, 4, 1, 3]` |
| 2 | 4 | 5 | `[2, 4, 5, 1, 3]` |
| 3 | 1 | 5, 4, 2 | `[1, 2, 4, 5, 3]` |
| 4 | 3 | 5, 4 | `[1, 2, 3, 4, 5]` |

One shift of one item removes one inversion. So there are 1 + 1 + 3 + 2 = 7 shifts.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Returns the number of shifts.
long long insertionSort(vector<int>& a) {
    long long shifts = 0;
    for (int i = 1; i < (int)a.size(); i++) {
        int key = a[i];  // saved, because the first shift overwrites a[i]
        int j = i - 1;
        while (j >= 0 && a[j] > key) {  // test j first, so a[-1] is never read
            a[j + 1] = a[j];
            j--;
            shifts++;
        }
        a[j + 1] = key;
    }
    return shifts;
}

int main() {
    vector<int> a = {5, 2, 4, 1, 3};
    assert(insertionSort(a) == 7 && (a == vector<int>{1, 2, 3, 4, 5}));
    vector<int> empty, one = {9};
    assert(insertionSort(empty) == 0 && insertionSort(one) == 0);
    vector<int> mixed = {3, -1, 3, 0, -1};  // duplicates and negatives
    assert(insertionSort(mixed) == 6 && (mixed == vector<int>{-1, -1, 0, 3, 3}));
    cout << "All tests passed\n";
}
```

**Time:** O(n + I), where I is the number of inversions. The outer loop costs n, and each inner step removes one inversion.

| Case | Time | Input |
|---|---|---|
| Best | O(n) | Already sorted: I = 0 |
| Average | O(n^2) | Random order of different values: I is n(n-1)/4 on average |
| Worst | O(n^2) | Reversed: I = n(n-1)/2 |
| Each item at most k places from home | O(nk) | Each item has fewer than 2k smaller items after it, so I < 2nk |

**Stable:** yes, because it never shifts an item that equals the key. **When useful:** small arrays, almost sorted data, and online input. Many library sorts switch to it for small pieces.

## 6. Shell sort

Insertion sort is slow when a small item is far to the right, because it moves one place at a time. **Shell sort** lets items jump. It picks a **gap**. It runs insertion sort on items that are `gap` places apart. Then it makes the gap smaller. The last gap is 1.

Use 8 items, with gaps 4, 2 and 1 (start at n/2 and halve).

| Gap | Groups before this round (items `gap` apart) | Shifts | Array after the round |
|---|---|---|---|
| start | | | `[8, 5, 3, 7, 6, 2, 4, 1]` |
| 4 | `(8,6) (5,2) (3,4) (7,1)` | 3 | `[6, 2, 3, 1, 8, 5, 4, 7]` |
| 2 | `(6,3,8,4) (2,1,5,7)` | 4 | `[3, 1, 4, 2, 6, 5, 8, 7]` |
| 1 | the whole array | 5 | `[1, 2, 3, 4, 5, 6, 7, 8]` |

That is 12 shifts. The array had 22 inversions, so plain insertion sort would need 22 shifts. One long jump can remove several inversions.

Why is the result always sorted? The last round is a normal insertion sort. The earlier rounds only make its job easier.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Insertion sort in which neighbours are gap positions apart. Returns the number of shifts.
long long gapInsertion(vector<int>& a, int gap) {
    long long shifts = 0;
    for (int i = gap; i < (int)a.size(); i++) {
        int key = a[i], j = i;
        while (j >= gap && a[j - gap] > key) {
            a[j] = a[j - gap];
            j -= gap;
            shifts++;
        }
        a[j] = key;
    }
    return shifts;
}

long long shellSortHalving(vector<int>& a) {  // gaps n/2, n/4, ..., 1
    long long shifts = 0;
    for (int gap = (int)a.size() / 2; gap > 0; gap /= 2) shifts += gapInsertion(a, gap);
    return shifts;
}

void shellSortKnuth(vector<int>& a) {  // gaps ..., 40, 13, 4, 1
    int gap = 1;
    while (gap < (int)a.size() / 3) gap = 3 * gap + 1;
    for (; gap > 0; gap /= 3) gapInsertion(a, gap);  // 13 / 3 = 4 and 4 / 3 = 1
}

int main() {
    vector<int> a = {8, 5, 3, 7, 6, 2, 4, 1};
    assert(shellSortHalving(a) == 12 && is_sorted(a.begin(), a.end()));
    vector<int> bad = {5, 1, 6, 2, 7, 3, 8, 4};  // gaps 4 and 2 find nothing to do
    assert(shellSortHalving(bad) == 10);

    mt19937 random(11);
    for (int round = 0; round < 500; round++) {
        vector<int> first(random() % 60);
        for (int& value : first) value = random() % 20;
        vector<int> second = first, expected = first;
        sort(expected.begin(), expected.end());
        shellSortHalving(first);
        shellSortKnuth(second);
        assert(first == expected && second == expected);
    }
    cout << "All tests passed\n";
}
```

**Time** depends on the gaps. There is no single answer.

| Gaps | Worst case | Note |
|---|---|---|
| n/2, n/4, ..., 1 | O(n^2) | In `[5,1,6,2,7,3,8,4]` the large items sit on even indexes. Gaps 4 and 2 never compare them with odd indexes. Longer arrays of this shape need about n^2/8 shifts |
| ..., 40, 13, 4, 1 (each is 3 times the last, plus 1) | O(n^1.5) | A common, easy choice |

On sorted input each round costs O(n), and there are about log n rounds: O(n log n). The average case depends on the gaps and is not fully understood for many sequences.

**Stable:** no. With `[2a, 2b, 1, 3]`, the gap 2 swaps `2a` with `1`, and the result is `[1, 2b, 2a, 3]`. **When useful:** medium-sized data when you want short code, no recursion and no extra memory.

## 7. Comparison table

| Sort | Best | Average | Worst | Extra space | Stable | Remember it for |
|---|---|---|---|---|---|---|
| Bubble (early exit) | O(n) | O(n^2) | O(n^2) | O(1) | Yes | Swaps = inversions |
| Selection | O(n^2) | O(n^2) | O(n^2) | O(1) | No | At most n-1 swaps |
| Insertion | O(n) | O(n^2) | O(n^2) | O(1) | Yes | Almost sorted data |
| Shell (halving gaps) | O(n log n) | no simple formula | O(n^2) | O(1) | No | Long jumps |

[Merge sort](02-merge-sort.md) and [quick sort](03-quick-sort-and-quickselect.md) take O(n log n), merge sort always and quick sort on average.

## 8. Cocktail shaker, comb and gnome sort

- **Cocktail shaker sort:** bubble sort that goes left to right, then right to left. One round fixes `[2, 3, 4, 5, 1]`: forward gives `[2, 3, 4, 1, 5]`, and backward carries `1` to the front. Stable, O(n^2) worst case.
- **Comb sort:** bubble sort that compares items `gap` apart. The gap starts near n and is divided by about 1.3 each pass. At gap 1 it repeats until a pass has no swaps. On `[5,2,4,1,3]`, gaps 3, 2, 1 give `[1,2,4,5,3]`, `[1,2,3,5,4]`, `[1,2,3,4,5]`. Usually much faster than bubble sort, still O(n^2) in the worst case. Not stable.
- **Gnome sort:** one index and no nested loop. If the item is not smaller than its left neighbour, step forward. Otherwise swap them and step back. It is insertion sort done with swaps. Stable, O(n) on sorted input, O(n^2) in the worst case.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

void cocktailSort(vector<int>& a) {
    int low = 0, high = (int)a.size() - 1;
    bool swapped = true;
    while (swapped) {
        swapped = false;
        for (int i = low; i < high; i++)
            if (a[i] > a[i + 1]) { swap(a[i], a[i + 1]); swapped = true; }
        high--;  // the largest item of the range is now at its end
        for (int i = high; i > low; i--)
            if (a[i - 1] > a[i]) { swap(a[i - 1], a[i]); swapped = true; }
        low++;   // the smallest item of the range is now at its start
    }
}

void combSort(vector<int>& a) {
    int n = a.size(), gap = n;
    bool swapped = true;
    while (gap > 1 || swapped) {
        gap = max(1, gap * 10 / 13);  // shrink by about 1.3
        swapped = false;
        for (int i = 0; i + gap < n; i++)
            if (a[i] > a[i + gap]) { swap(a[i], a[i + gap]); swapped = true; }
    }
}

void gnomeSort(vector<int>& a) {
    int i = 1;
    while (i < (int)a.size()) {
        if (i == 0 || a[i - 1] <= a[i]) i++;
        else { swap(a[i - 1], a[i]); i--; }  // follow the small item to the left
    }
}

int main() {
    for (auto sorter : {cocktailSort, combSort, gnomeSort}) {
        for (vector<int> a : {vector<int>{5, 2, 4, 1, 3}, vector<int>{},
                              vector<int>{2, 3, 4, 5, 1}, vector<int>{3, 1, 3, 1}}) {
            vector<int> expected = a;
            sort(expected.begin(), expected.end());
            sorter(a);
            assert(a == expected);
        }
    }
    cout << "All tests passed\n";
}
```

## 9. Tree sort

**What it is:** insert every item into a binary search tree, then read the tree in order (left, node, right).

```text
insert 5, 2, 4, 1, 3            5
                              /
                             2
                            / \
                           1   4
                              /
                             3
in-order walk: 1 2 3 4 5
```

**Cost:** O(n log n) if the tree stays balanced. A plain [binary search tree](../07-trees/06-bst-from-zero.md) turns into a chain on sorted input, which gives O(n^2). It needs O(n) extra space. **When it applies:** items keep arriving and you must read them in order at any time. In C++, `std::multiset` is a balanced tree that keeps duplicates.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<int> treeSort(const vector<int>& a) {
    multiset<int> tree(a.begin(), a.end());       // keeps its items in order
    return vector<int>(tree.begin(), tree.end());  // this walk is the in-order walk
}

int main() {
    assert((treeSort({5, 2, 4, 1, 3}) == vector<int>{1, 2, 3, 4, 5}));
    assert(treeSort({}).empty());
    assert((treeSort({2, 1, 2}) == vector<int>{1, 2, 2}));  // duplicates stay
    cout << "All tests passed\n";
}
```

## 10. Pigeonhole sort

**What it is:** make one box (a hole) for each possible key from the minimum to the maximum. Drop each item into its box. Empty the boxes from left to right.

```text
keys:   8 3 2 7 4 6 8
hole:   2    3    4    5    6    7    8
items:  [2]  [3]  [4]  [ ]  [6]  [7]  [8, 8]
output: 2 3 4 6 7 8 8
```

**Cost:** O(n + r) time and space, where r = maximum - minimum + 1. **When it applies:** integer keys, and r is not much bigger than n. It is stable if each box keeps arrival order. [Counting sort](04-non-comparison-sorts.md) is a close relative: it counts the keys instead of filling boxes.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Sorts (score, name) records by score. The range of scores must be small.
void pigeonholeSort(vector<pair<int, string>>& a) {
    if (a.empty()) return;
    int low = a[0].first, high = a[0].first;
    for (const auto& item : a) {
        low = min(low, item.first);
        high = max(high, item.first);
    }
    vector<vector<pair<int, string>>> holes(high - low + 1);
    for (const auto& item : a) holes[item.first - low].push_back(item);  // arrival order
    a.clear();
    for (const auto& hole : holes) a.insert(a.end(), hole.begin(), hole.end());
}

int main() {
    vector<pair<int, string>> a = {{90, "Ali"}, {85, "Sara"}, {90, "Omar"}, {85, "Lina"}};
    pigeonholeSort(a);
    assert((a == vector<pair<int, string>>{{85, "Sara"}, {85, "Lina"}, {90, "Ali"}, {90, "Omar"}}));
    vector<pair<int, string>> empty, negative = {{3, "x"}, {-2, "y"}};
    pigeonholeSort(empty);
    pigeonholeSort(negative);
    assert(empty.empty() && negative[0].first == -2);
    cout << "All tests passed\n";
}
```

## 11. Odd-even transposition sort

**What it is:** a bubble sort in **phases**. An even phase compares the pairs (0,1), (2,3) and so on. An odd phase compares (1,2), (3,4) and so on. After n phases the array is sorted.

| Phase | Pairs | Array after |
|---|---|---|
| 0 (even) | (0,1) (2,3) | `[2, 5, 1, 4, 3]` |
| 1 (odd) | (1,2) (3,4) | `[2, 1, 5, 3, 4]` |
| 2 (even) | (0,1) (2,3) | `[1, 2, 3, 5, 4]` |
| 3 (odd) | (1,2) (3,4) | `[1, 2, 3, 4, 5]` |
| 4 (even) | (0,1) (2,3) | no change |

**When it applies:** parallel hardware. The pairs in one phase share no item, so they can all run at the same time. With one processor for each pair, it takes O(n) time. On one processor it is O(n^2). It is stable. See [sorting networks](09-external-sorting-and-sorting-networks.md).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

void oddEvenSort(vector<int>& a) {
    int n = a.size();
    for (int phase = 0; phase < n; phase++) {
        for (int i = phase % 2; i + 1 < n; i += 2) {  // these pairs do not overlap
            if (a[i] > a[i + 1]) swap(a[i], a[i + 1]);
        }
    }
}

int main() {
    vector<int> a = {5, 2, 4, 1, 3}, empty, reversed = {6, 5, 4, 3, 2, 1};
    oddEvenSort(a);
    oddEvenSort(empty);
    oddEvenSort(reversed);
    assert((a == vector<int>{1, 2, 3, 4, 5}) && empty.empty());
    assert((reversed == vector<int>{1, 2, 3, 4, 5, 6}));
    cout << "All tests passed\n";
}
```

## 12. Stooge sort and bogosort: lessons in bad bounds

Nobody uses these. They teach you to find a cost.

**Stooge sort.** If the first item is bigger than the last, swap them. Then, for 3 or more items: sort the first two thirds, sort the last two thirds, and sort the first two thirds again. Round the size of a "two thirds" part **up**.

It is correct. The two parts share at least one third of the items. So the first call can move every item that belongs in the last third into the last two thirds. The second call puts them in their final places. The third call sorts the rest.

It is slow. Each call makes 3 calls on 2/3 of the size: `T(n) = 3T(2n/3) + O(1)`. This solves to O(n^(log 3 / log 1.5)), about O(n^2.71). That is worse than bubble sort. The recursion is O(log n) deep. **Lesson:** subproblems that overlap so much do the same work again and again.

**Bogosort.** Shuffle the array until it is sorted. With n different items, only 1 of the n! orders is sorted, so you need n! shuffles on average. Each shuffle and check costs O(n), so the expected time is O(n * n!). There is no worst-case limit. Trying the orders one by one instead guarantees an end after at most n! steps. **Lesson:** 10 items already have 3,628,800 orders.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Sorts a[low..high] and returns the number of calls made.
int stoogeSort(vector<int>& a, int low, int high) {
    if (low < high && a[low] > a[high]) swap(a[low], a[high]);
    int length = high - low + 1, calls = 1;
    if (length < 3) return calls;
    int third = length / 3;  // rounded down, so the two parts still overlap enough
    calls += stoogeSort(a, low, high - third);
    calls += stoogeSort(a, low + third, high);
    calls += stoogeSort(a, low, high - third);
    return calls;
}

// Bogosort that tries the orders one by one. Returns the number of orders tried.
int permutationSort(vector<int>& a) {
    int tries = 0;
    while (!is_sorted(a.begin(), a.end())) {
        next_permutation(a.begin(), a.end());  // after the last order it wraps to the sorted one
        tries++;
    }
    return tries;
}

int main() {
    vector<int> a = {8, 5, 3, 7, 6, 2, 4, 1};
    assert(stoogeSort(a, 0, 7) == 121 && is_sorted(a.begin(), a.end()));  // 121 calls for 8 items
    vector<int> one = {4};
    assert(stoogeSort(one, 0, 0) == 1);

    vector<int> b = {1, 3, 2};  // the second of 6 orders, so the longest way round
    assert(permutationSort(b) == 5 && (b == vector<int>{1, 2, 3}));
    vector<int> empty;
    assert(permutationSort(empty) == 0);
    cout << "All tests passed\n";
}
```

## 13. Timsort: what real libraries use

Real data often has pieces that are already in order. **Timsort** uses this.

1. It scans for **runs**: pieces that never go down, or that strictly go down. It reverses these. "Strictly" keeps the sort stable.
2. A short run is extended to a minimum length (at most 64) with insertion sort that finds each place by binary search.
3. It merges runs, as in [merge sort](02-merge-sort.md), in an order that keeps their sizes balanced.

It is stable. It takes O(n) on sorted input and O(n log n) in the worst case, and it can need O(n) extra space. Python's built-in sort is based on it, and Java uses it to sort arrays of objects.

C++ does not name an algorithm for `std::sort`. Common libraries use **introsort**: quick sort that falls back to heap sort when the recursion gets too deep, with insertion sort for small pieces. `std::stable_sort` is usually a merge sort.

## 14. Solved problems

### P1. Sort Array By Parity ([LeetCode 905](https://leetcode.com/problems/sort-array-by-parity/), Easy)

**Problem:** Rearrange an array of non-negative integers so that all even numbers come before all odd numbers. Any such order is accepted.

**Example:** `[3, 1, 2, 4]` can become `[4, 2, 1, 3]`. `[2, 4, 3, 1]` is also correct.

**Pattern:** Two pointers: opposite ends

**How to recognize it:** There are only two groups, and the order inside a group does not matter. That is a **partition** (a split into groups), not a full sort.

**Brute force:** Swap neighbours "odd, even" as in bubble sort: O(n^2). Sorting by parity costs O(n log n). Both do more than needed.

**Key idea:** `left` looks for an odd number and `right` looks for an even one. Both are on the wrong side, so swap them.

**Dry run:** on `[3, 1, 2, 4]`.

| left | right | Values | Action | Array after |
|---|---|---|---|---|
| 0 | 3 | 3 and 4 | both wrong: swap, move both | `[4, 1, 2, 3]` |
| 1 | 2 | 1 and 2 | both wrong: swap, move both | `[4, 2, 1, 3]` |
| 2 | 1 | | the pointers crossed: stop | `[4, 2, 1, 3]` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> sortArrayByParity(vector<int>& nums) {
        int left = 0, right = (int)nums.size() - 1;
        while (left < right) {
            if (nums[left] % 2 == 0) left++;         // an even number may stay on the left
            else if (nums[right] % 2 != 0) right--;  // an odd number may stay on the right
            else swap(nums[left++], nums[right--]);
        }
        return nums;
    }
};

bool isValid(vector<int> before) {
    vector<int> input = before;
    vector<int> after = Solution().sortArrayByParity(input);
    bool split = is_partitioned(after.begin(), after.end(), [](int x) { return x % 2 == 0; });
    sort(before.begin(), before.end());
    sort(after.begin(), after.end());
    return split && before == after;  // split correctly, and the same numbers as before
}

int main() {
    vector<int> example = {3, 1, 2, 4};
    assert((Solution().sortArrayByParity(example) == vector<int>{4, 2, 1, 3}));
    assert(isValid({0}));                 // one element
    assert(isValid({1, 3, 5}));           // no even number
    assert(isValid({2, 4, 1, 3}));        // already split
    assert(isValid({5, 2, 2, 7, 8, 1}));  // duplicates
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each step moves at least one pointer inward. O(1) extra space.

**Follow-up:** "Keep the original order inside each group." Copy the evens and then the odds into a new array: O(n) time and O(n) space. `std::stable_partition` does this job.

### P2. Height Checker ([LeetCode 1051](https://leetcode.com/problems/height-checker/), Easy)

**Problem:** Students stand in a line. The expected line has the same heights in non-decreasing order. Count the positions where the current height differs from the expected one. There are at most 100 students, with heights 1 to 100.

**Example:** `[1, 1, 4, 2, 1, 3]` gives `3`.

**Pattern:** Sorting

**How to recognize it:** The question compares the array with its own sorted form, position by position.

**Key idea:** Sort a **copy**. You need the original and the sorted version at the same time.

**Dry run:**

| Index | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| Current | 1 | 1 | 4 | 2 | 1 | 3 |
| Expected | 1 | 1 | 1 | 2 | 3 | 4 |
| Differs | no | no | yes | no | yes | yes |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int heightChecker(vector<int>& heights) {
        vector<int> expected = heights;  // a copy, because the original is still needed
        for (int i = 1; i < (int)expected.size(); i++) {  // insertion sort: n is at most 100
            int key = expected[i], j = i - 1;
            while (j >= 0 && expected[j] > key) {
                expected[j + 1] = expected[j];
                j--;
            }
            expected[j + 1] = key;
        }
        int wrong = 0;
        for (int i = 0; i < (int)heights.size(); i++) wrong += heights[i] != expected[i];
        return wrong;
    }
};

// No sorting: the counts alone tell which heights come next in the expected line.
int heightCheckerByCounting(const vector<int>& heights) {
    int count[101] = {};
    for (int height : heights) count[height]++;
    int index = 0, wrong = 0;
    for (int height = 1; height <= 100; height++) {
        for (int c = 0; c < count[height]; c++) wrong += heights[index++] != height;
    }
    return wrong;
}

int main() {
    vector<pair<vector<int>, int>> tests = {
        {{1, 1, 4, 2, 1, 3}, 3}, {{7}, 0}, {{2, 2, 2}, 0}, {{5, 1, 2, 3, 4}, 5}, {{100, 1}, 2}};
    for (auto& [heights, answer] : tests) {
        assert(Solution().heightChecker(heights) == answer);
        assert(heightCheckerByCounting(heights) == answer);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** the first method takes O(n^2) time for the insertion sort and O(n) space for the copy. Counting takes O(n + r) time and O(r) space, where r = 100 is the number of possible heights.

**Edge cases:** The answer is not a number of swaps. `[5, 1, 2, 3, 4]` has 5 wrong positions, but 4 swaps fix it.

### P3. How Many Numbers Are Smaller Than the Current Number ([LeetCode 1365](https://leetcode.com/problems/how-many-numbers-are-smaller-than-the-current-number/), Easy)

**Problem:** For each number in the array, count how many numbers in the array are strictly smaller. There are at most 500 numbers, each from 0 to 100.

**Example:** `[8, 1, 2, 2, 3]` gives `[4, 0, 1, 1, 3]`.

**Pattern:** Counting or bucket sort

**How to recognize it:** "How many are smaller" is the position of the value in sorted order. "Values from 0 to 100" invites counting.

**Brute force:** Compare every pair: O(n^2). It passes for n = 500, but you can do better.

**Key idea:** In the sorted array `[1, 2, 2, 3, 8]`, the **first index** of a value equals the count of smaller numbers. With small values you can find it without sorting: add up the counts of all values below.

**Dry run:**

| Value v | Times it appears | Numbers smaller than v |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 1 | 0 |
| 2 | 2 | 1 |
| 3 | 1 | 3 |
| 4 to 7 | 0 | 4 |
| 8 | 1 | 4 |

Now look up 8, 1, 2, 2, 3 and you get 4, 0, 1, 1, 3.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> smallerNumbersThanCurrent(vector<int>& nums) {
        array<int, 102> smaller{};
        for (int value : nums) smaller[value + 1]++;  // counted one place to the right
        for (int v = 1; v <= 100; v++) smaller[v] += smaller[v - 1];  // now: numbers below v
        vector<int> result;
        for (int value : nums) result.push_back(smaller[value]);
        return result;
    }
};

// For any int values: sort a copy and find the first position of each value.
vector<int> smallerBySorting(const vector<int>& nums) {
    vector<int> ordered = nums;
    sort(ordered.begin(), ordered.end());
    vector<int> result;
    for (int value : nums) {
        result.push_back(lower_bound(ordered.begin(), ordered.end(), value) - ordered.begin());
    }
    return result;
}

int main() {
    vector<pair<vector<int>, vector<int>>> tests = {
        {{8, 1, 2, 2, 3}, {4, 0, 1, 1, 3}},
        {{6, 5, 4, 8}, {2, 1, 0, 3}},
        {{7, 7, 7, 7}, {0, 0, 0, 0}},  // equal numbers are not smaller
        {{100, 0}, {1, 0}}};           // both ends of the value range
    for (auto& [nums, answer] : tests) {
        assert(Solution().smallerNumbersThanCurrent(nums) == answer);
        assert(smallerBySorting(nums) == answer);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** counting takes O(n + r) time, where r = 101 is the number of possible values, and O(r) space besides the answer. Sorting takes O(n log n) time and O(n) space.

**Follow-up:** "The values can be any integer." Use the sorting method. [`lower_bound`](06-binary-search-basics.md) is a binary search for the first item that is not smaller.

### P4. Insertion Sort List ([LeetCode 147](https://leetcode.com/problems/insertion-sort-list/), Medium)

**Problem:** Sort a singly linked list using insertion sort and return the new head. The list has 1 to 5000 nodes.

**Example:** `4 -> 2 -> 1 -> 3` becomes `1 -> 2 -> 3 -> 4`.

**Pattern:** Linked list manipulation, Sorting

**How to recognize it:** The problem names the method. The input is a linked list, so you cannot walk backwards or shift items. You move whole nodes.

**Brute force:** Copy the values into an array, sort, and write them back. That takes O(n log n) time, but it uses O(n) extra memory and is not insertion sort.

**Key idea:** Build a second, sorted list. Take the nodes one by one and link each into its place. A **dummy** node before the head means that inserting at the front is not a special case. Also remember the **tail** of the sorted list: a node that is not smaller goes there at once.

**Dry run:** on `4 -> 2 -> 1 -> 3`.

| current | Compare with tail | Where it goes | Sorted list |
|---|---|---|---|
| 4 | list is empty | append | `4` |
| 2 | 2 < 4 | search from dummy: before 4 | `2 4` |
| 1 | 1 < 4 | before 2 | `1 2 4` |
| 3 | 3 < 4 | after 2 | `1 2 3 4` |

Linking the `3` takes two pointer changes:

```text
dummy -> 1 -> 2 -> 4          current = 3,  prev = node 2
current->next = prev->next    3 -> 4
prev->next    = current       2 -> 3        result: 1 -> 2 -> 3 -> 4
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;
    ListNode(int x, ListNode* n = nullptr) : val(x), next(n) {}
};

class Solution {
public:
    ListNode* insertionSortList(ListNode* head) {
        ListNode dummy(0);
        ListNode* tail = &dummy;  // last node of the sorted list
        ListNode* current = head;
        while (current != nullptr) {
            ListNode* following = current->next;  // save it before overwriting current->next
            if (tail == &dummy || tail->val <= current->val) {
                tail->next = current;  // already in order, so sorted input costs only O(n)
                tail = current;
                tail->next = nullptr;
            } else {
                ListNode* prev = &dummy;
                // <= keeps equal values in order. The loop stops, because tail is bigger.
                while (prev->next->val <= current->val) prev = prev->next;
                current->next = prev->next;
                prev->next = current;
            }
            current = following;
        }
        return dummy.next;
    }
};

// Builds a list, sorts it, reads the values back and frees the nodes.
vector<int> sortAsList(const vector<int>& values) {
    ListNode* head = nullptr;
    for (int i = (int)values.size() - 1; i >= 0; i--) head = new ListNode(values[i], head);
    head = Solution().insertionSortList(head);
    vector<int> result;
    while (head != nullptr) {
        result.push_back(head->val);
        ListNode* following = head->next;
        delete head;
        head = following;
    }
    return result;
}

int main() {
    assert((sortAsList({4, 2, 1, 3}) == vector<int>{1, 2, 3, 4}));
    assert((sortAsList({-1, 5, 3, 4, 0}) == vector<int>{-1, 0, 3, 4, 5}));
    assert((sortAsList({7}) == vector<int>{7}));
    assert((sortAsList({3, 3, 1, 3}) == vector<int>{1, 3, 3, 3}));  // duplicates
    assert((sortAsList({3, 2, 1}) == vector<int>{1, 2, 3}));        // reversed
    assert((sortAsList({9, 1, 2, 3}) == vector<int>{1, 2, 3, 9}));  // long walks
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time in the worst case, because each node may walk the whole sorted list. O(n) on sorted input, thanks to the tail check. A reversed list is also O(n): each node goes straight to the front. `9, 1, 2, 3, ...` is slow: each node walks past all the smaller ones. O(1) extra space, because only pointers change.

**Follow-up:** "Do it in O(n log n)." Use merge sort on the list, as in LeetCode 148 in [Linked list problems](../03-linked-lists-stacks-queues/04-linked-list-problems.md).

## Common pitfalls

1. **Reading before checking the index.** `while (a[j] > key && j >= 0)` reads `a[-1]`. Write `j >= 0 && a[j] > key`.
2. **`a.size() - 1` on an empty vector.** `size()` is unsigned, so the result is a huge number. Convert first: `(int)a.size() - 1`.
3. **`>=` where `>` belongs.** In bubble or insertion sort, `>=` moves equal items past each other. You lose stability and do useless work. Bubble sort may also lose its early exit.
4. **Claiming O(n) best case for bubble sort without the `swapped` flag.** Without the flag, all passes still run.
5. **Quoting one complexity for shell sort.** Always name the gap sequence.
6. **Losing the rest of a linked list.** If you change `current->next` before saving it, you cannot reach the remaining nodes. Save it first.
7. **An O(n^2) sort for n = 100,000.** It will be too slow, unless you know the data is almost sorted.

## Practice list

- [ ] [Move Zeroes](https://leetcode.com/problems/move-zeroes/) (LeetCode 283, Easy): two groups, and the order of the non-zero items must stay.
- [ ] [Sort Array By Parity II](https://leetcode.com/problems/sort-array-by-parity-ii/) (LeetCode 922, Easy): one pointer on even indexes, one on odd indexes.
- [ ] [Can Make Arithmetic Progression From Sequence](https://leetcode.com/problems/can-make-arithmetic-progression-from-sequence/) (LeetCode 1502, Easy): sort, then compare neighbour differences.
- [ ] [Sort Even and Odd Indices Independently](https://leetcode.com/problems/sort-even-and-odd-indices-independently/) (LeetCode 2164, Easy): insertion sort with a gap of 2. Odd indices go in decreasing order.
- [ ] [Sort the People](https://leetcode.com/problems/sort-the-people/) (LeetCode 2418, Easy): move each name together with its height.
- [ ] [Sort Colors](https://leetcode.com/problems/sort-colors/) (LeetCode 75, Medium): three groups in one pass.
- [ ] [Shortest Unsorted Continuous Subarray](https://leetcode.com/problems/shortest-unsorted-continuous-subarray/) (LeetCode 581, Medium): find the first and last difference from a sorted copy.
- [ ] [Global and Local Inversions](https://leetcode.com/problems/global-and-local-inversions/) (LeetCode 775, Medium): look for an inversion between positions at least 2 apart.
- [ ] [Pancake Sorting](https://leetcode.com/problems/pancake-sorting/) (LeetCode 969, Medium): selection sort where the only move is reversing a prefix.
- [ ] [Sort List](https://leetcode.com/problems/sort-list/) (LeetCode 148, Medium): insertion sort is too slow, so merge.

## Interview questions

<details>
<summary><strong>Q1. Which sort do you choose for data that is almost sorted?</strong></summary>

Insertion sort. It takes O(n + I) time, where I is the number of inversions, and almost sorted data has few of them. It is also stable and in place. If each item is at most k places from home and k is large, I would use a heap of size k + 1.

</details>

<details>
<summary><strong>Q2. Why is the number of inversions the minimum number of adjacent swaps?</strong></summary>

One adjacent swap changes the inversion count by at most 1, and a sorted array has none. So you need at least I swaps. Bubble sort only swaps neighbours that are out of order, and each such swap removes exactly 1. So I swaps are also enough.

</details>

<details>
<summary><strong>Q3. Can binary search make insertion sort O(n log n)?</strong></summary>

No. Binary search cuts the comparisons to O(n log n). The items must still be shifted to open the gap, and that is O(n^2) in the worst case. It helps only when a comparison is much more expensive than a move.

</details>

<details>
<summary><strong>Q4. Why is selection sort not stable, and can you fix it?</strong></summary>

Its long swap can carry an item past an equal one. To fix it, take the minimum out and shift the items before it one place right, with no swap. That is stable, but it makes O(n^2) writes, so the advantage of few writes is gone. On a linked list, you can move the minimum node by changing pointers.

</details>
