# External Sorting and Sorting Networks

> **Level:** Expert · **Priority:** T3 · **Time:** 150 min · **Read first:** [Merge sort](02-merge-sort.md), [K-way merge](../05-core-patterns/16-k-way-merge.md) · **Next:** [Two pointers: opposite ends](../05-core-patterns/01-two-pointers-opposite-ends.md)

This chapter is about sorting when the normal rules change: the data does not fit in memory, the comparisons must be fixed in advance, or only one strange move is allowed.

## Quick revision

- **External sorting** sorts data that is bigger than memory. First make sorted **runs** (sorted pieces on disk). Then merge them.
- Load-and-sort with room for `M` of the `n` items gives `ceil(n / M)` runs.
- Merging `k` runs at a time needs the smallest `p` with `k^p >= runs` merge passes. Each pass reads and writes all the data once.
- **Replacement selection** makes longer runs with a min-heap. Every run except the last has at least `M` items. On random input the average is about `2M`.
- A **loser tree** merges `k` runs with at most `ceil(log2 k)` comparisons per output item.
- **Polyphase merge** is for a few tapes: it splits the runs unevenly (Fibonacci counts), so that no pass only copies data.
- A **sorting network** is a fixed list of compare-and-swap steps. **Size** is their number. **Depth** is the number of parallel steps.
- **0-1 principle:** a network sorts every input exactly when it sorts every input made of 0s and 1s.
- **Batcher's odd-even merge sort** and **bitonic sort** have O(n log^2 n) comparators and O(log^2 n) depth.
- **Introsort** = quick sort + heap sort as a safety net + insertion sort for small pieces. **pdqsort** improves it. **Timsort** is a stable merge sort that uses the order already in the data.
- **Cycle sort** is O(n^2), but it makes the fewest possible writes to the array.
- **Pancake sort** may only reverse a prefix. Put the largest unplaced value in its place with at most 2 flips.

## How to recognize it

This chapter holds several tools. Each "yes" below points to one of them.

1. Is the data **bigger than memory**, so that you cannot index it freely? Use external merge sort.
2. Do you have **many sorted sources** and need one sorted output? Use a k-way merge: a heap, or a loser tree.
3. Must the comparisons be **the same for every input**, as in a circuit, a GPU or vector instructions? Use a sorting network.
4. Is **writing** much more expensive than reading, or does the task ask for the fewest writes? Think of cycle sort.
5. Does the task allow **only one kind of move**, such as reversing a prefix? Build the answer by placing one value at a time.

| Words in the problem | What they tell you |
|---|---|
| "a 100 GB file", "does not fit in memory", "limited RAM" | External merge sort |
| "the input arrives as a stream, make sorted files" | Replacement selection for fewer, longer runs |
| "merge k sorted files" with a very large k | Heap or loser tree, O(N log k) |
| "only a few tape drives or output files" | Polyphase merge |
| "fixed sequence of compare and swap", "in hardware", "in parallel" | Sorting network |
| "prove that this network sorts" | 0-1 principle |
| "minimize writes", "flash memory wears out" | Cycle sort |
| "reverse the first k elements", "flip" | Pancake sorting |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| The data fits in memory | `std::sort`, see [Quick sort](03-quick-sort-and-quickselect.md) and [Custom sorting](05-custom-sorting.md) | Disk tricks only add work. |
| Only the k largest items of a huge stream, and k items fit in memory | [Top K with heaps](../05-core-patterns/14-top-k-and-heaps.md) | One pass with a heap of size k is enough. No full sort. |
| Huge data, but the values lie in a small range | [Counting sort](04-non-comparison-sorts.md) | One count per value fits in memory, even when the items do not. |
| Values 1 to n, "find the missing or repeated number" | [Cyclic sort](../05-core-patterns/10-cyclic-sort.md) | Each value tells you its index, so it takes O(n). Cycle sort must count smaller values, so it takes O(n^2). |
| "minimum number of **swaps** to sort" | [Cyclic sort](../05-core-patterns/10-cyclic-sort.md) | For distinct values, the answer is `n` minus the number of permutation cycles. |
| "minimum number of **adjacent** swaps" | [Merge sort](02-merge-sort.md) | The answer is the number of inversions (pairs in the wrong order). |
| Merge k sorted lists in memory, in an interview | [K-way merge](../05-core-patterns/16-k-way-merge.md) | `priority_queue` is shorter to write. Mention the loser tree as an improvement. |

## 1. The idea in plain English

You must sort thousands of exam papers by roll number, but your desk holds only a few of them. So you take one deskful, sort it, and put it on the floor as a sorted pile. You repeat this for all papers. Then you merge: you look only at the **top paper of each pile**, take the smallest, and look again.

Here the desk holds 3 numbers:

```text
input on disk:  7 2 9 4 1 8 3 6

load 7 2 9, sort, write    run A = 2 7 9
load 4 1 8, sort, write    run B = 1 4 8
load 3 6,   sort, write    run C = 3 6
```

A **run** is a sorted piece of data. Now merge the three runs. Only the front value of each run is in memory.

| Step | Front of A | Front of B | Front of C | Output so far |
|---|---|---|---|---|
| 1 | 2 | **1** | 3 | 1 |
| 2 | **2** | 4 | 3 | 1 2 |
| 3 | 7 | 4 | **3** | 1 2 3 |
| 4 | 7 | **4** | 6 | 1 2 3 4 |
| 5 | 7 | 8 | **6** | 1 2 3 4 6 |
| 6 | **7** | 8 | empty | 1 2 3 4 6 7 |
| 7 | 9 | **8** | empty | 1 2 3 4 6 7 8 |
| 8 | **9** | empty | empty | 1 2 3 4 6 7 8 9 |

This works because each run is sorted: the smallest value not yet written is at the front of some run.

## 2. External merge sort

**External** means that the data stays on disk. Disks work in **blocks** (fixed-size chunks), and reading blocks in order is much faster than jumping around. Merge sort reads each run from front to back, so it fits well.

Phase 1 loads, sorts and writes runs. Phase 2 merges `k` runs at a time, again and again, until one run is left.

**Buffers.** You do not read one number at a time. Each input run gets a **buffer**, a block of memory that is refilled when it is used up. The output also gets one. So if memory is `M` and a buffer is `B`, you can merge about `k = M / B - 1` runs at once. This `k` is called the **fan-in**.

**Cost.** Say the file is 100 GB, memory is 1 GB and a buffer is 1 MB.

- Phase 1 makes 100 runs of 1 GB.
- Memory has room for about 1000 buffers, so one pass can merge all 100 runs.
- In total, the data is read twice and written twice.

With `R` runs and fan-in `k`, the number of passes is the smallest `p` with `k^p >= R`. For 100 runs and `k = 10` that is 2. A larger fan-in means fewer passes, but smaller buffers, so the disk jumps between files more often.

The code is in [P4](#p4-external-merge-sort-simulation-classic-medium).

## 3. Replacement selection: longer runs

Phase 1 above makes runs of exactly `M` items. **Replacement selection** usually makes longer ones, so there are fewer runs to merge.

Think of a waiting room with `M` seats. You always send out the smallest value, and a new value takes the free seat. If the new value is **at least as large** as the one just sent out, it can still join the current run. If it is smaller, it is too late: it must wait for the next run.

A min-heap of pairs `(run number, value)` does this. Pairs are compared by run number first, so waiting values come out after all values of the current run.

Same input, `7 2 9 4 1 8 3 6`, with `M = 3`. A star marks a value that waits for the next run.

| Step | Written | To run | New value | Joins | Memory after |
|---|---|---|---|---|---|
| start | | | 7, 2, 9 | run 1 | 2 7 9 |
| 1 | 2 | 1 | 4 | run 1, since 4 >= 2 | 4 7 9 |
| 2 | 4 | 1 | 1 | run 2, since 1 < 4 | 7 9 1* |
| 3 | 7 | 1 | 8 | run 1, since 8 >= 7 | 8 9 1* |
| 4 | 8 | 1 | 3 | run 2, since 3 < 8 | 9 1* 3* |
| 5 | 9 | 1 | 6 | run 2, since 6 < 9 | 1* 3* 6* |
| 6 to 8 | 1, 3, 6 | 2 | none left | | empty |

The result is two runs, `2 4 7 8 9` and `1 3 6`. Load-and-sort made three.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Needs memory >= 1.
vector<vector<int>> replacementSelection(const vector<int>& input, int memory) {
    using Item = pair<int, int>;  // (run index, value)
    priority_queue<Item, vector<Item>, greater<Item>> heap;
    size_t next = 0;
    while (next < input.size() && (int)heap.size() < memory) heap.push({0, input[next++]});

    vector<vector<int>> runs;
    while (!heap.empty()) {
        auto [run, value] = heap.top();
        heap.pop();
        if (run == (int)runs.size()) runs.push_back({});  // first value of a new run
        runs[run].push_back(value);
        if (next < input.size()) {
            int incoming = input[next++];
            // A smaller value cannot go behind `value` in a sorted run.
            heap.push({incoming >= value ? run : run + 1, incoming});
        }
    }
    return runs;
}

int main() {
    vector<vector<int>> expected = {{2, 4, 7, 8, 9}, {1, 3, 6}};
    assert(replacementSelection({7, 2, 9, 4, 1, 8, 3, 6}, 3) == expected);
    assert(replacementSelection({}, 3).empty());
    assert(replacementSelection({1, 2, 3, 4, 5}, 1).size() == 1);  // sorted input: one run
    assert(replacementSelection({5, 4, 3, 2, 1}, 2).size() == 3);  // reversed: runs of size 2
    cout << "All tests passed\n";
}
```

**How long are the runs?**

- Every run except the last has at least `M` items. When a run starts, all `M` items in memory belong to it.
- On random input the average run length is about `2M`.
- Sorted input gives a single run. Strictly falling input is the worst case: runs of exactly `M` (the last may be shorter).

The cost is O(n log M) time and O(M) working memory.

## 4. Merging: loser tree and polyphase merge

### Loser tree in one picture

To merge `k` runs, you need the smallest front value again and again. A heap does it. A **loser tree** does the same job like a knockout tournament. The runs are the players. Each match is "which front value is smaller?". Every inner node remembers the **loser** of its match, and the winner moves up.

```text
                  champion: R2 (1)
                        |
                 [1] loser R0 (2)
                /                 \
       [2] loser R1 (5)      [3] loser R3 (4)
        /          \           /          \
    R0: 2        R1: 5     R2: 1        R3: 4      (front values)
```

When the champion is written out, the next value of its run enters at the same leaf. Only the matches from that leaf to the top are replayed, with one comparison per level. A binary heap needs up to two per level. Full code is in [P5](#p5-tournament-tree-loser-tree-classic-hard).

### Polyphase merge

Old systems sorted on very few **tapes**. With 3 tapes you merge 2 into 1. If each input tape gets half the runs, everything lands on one tape after a pass, and you must copy half away before merging again.

**Polyphase merge** splits the runs **unevenly**, as two neighboring Fibonacci numbers (1, 1, 2, 3, 5, 8, ...). You merge until one input tape is empty, and that tape becomes the new output.

With 8 runs of size 1, written as `count x size`:

| Phase | Tape A | Tape B | Tape C |
|---|---|---|---|
| start | 5 x 1 | 3 x 1 | empty |
| 1 | 2 x 1 | empty | 3 x 2 |
| 2 | empty | 2 x 3 | 1 x 2 |
| 3 | 1 x 5 | 1 x 3 | empty |
| 4 | empty | empty | 1 x 8 |

No phase only copies. If the number of runs does not fit the pattern, you add empty **dummy runs**.

## 5. Sorting networks

### Comparators and networks

A **comparator** `(i, j)` looks at positions `i` and `j`. If the value at `i` is larger, it swaps them. So the smaller value ends up at `i`.

A **sorting network** is a **fixed** list of comparators that sorts every input of a given length. The list never depends on the values.

In pictures, each position is a horizontal **wire**, and each comparator is a vertical link. Here is a network for 3 values:

```text
wire 0  ---o---------o---
           |         |
wire 1  ---o----o----o---
                |
wire 2  --------o--------

input 3 2 1:  (0,1) -> 2 3 1    (1,2) -> 2 1 3    (0,1) -> 1 2 3
```

Two numbers describe a network:

- **Size:** the number of comparators. This is the total work.
- **Depth:** the number of **layers**. Comparators in one layer use different wires, so they can run at the same time. This is the running time with parallel hardware.

**The bubble network** is bubble sort written as a fixed list. For 4 wires it is `(0,1) (1,2) (2,3)`, then `(0,1) (1,2)`, then `(0,1)`. It has `n(n-1)/2` comparators. With overlapping passes its depth is `2n - 3` for `n >= 2`.

**Parallel hardware likes networks** because the wiring is known in advance. A comparator is just `min` and `max`, with no unpredictable branch. So a circuit, a GPU, or one vector instruction (SIMD: one instruction on many values) can run a whole layer at once.

### The 0-1 principle

**A comparator network sorts every input exactly when it sorts every input made of 0s and 1s.** So for `n` wires you test `2^n` inputs, not `n!` orders.

- **One direction** is trivial: inputs of 0s and 1s are inputs.
- **The other direction.** Take a function `f` that never decreases: if `x <= y` then `f(x) <= f(y)`. Then `min(f(x), f(y)) = f(min(x, y))`, and the same holds for `max`. So running the network on `f(input)` gives `f(output)`. Now suppose some input is not sorted correctly: the output has `u` just before `v`, with `u > v`. Let `f(x)` be 1 if `x >= u`, and 0 otherwise. On the 0-1 input `f(input)`, the network outputs a 1 just before a 0. So it also fails on a 0-1 input.

The principle holds **only** for fixed comparator networks. A program that counts the zeros and writes them first handles every 0-1 input, but it cannot sort general numbers.

### Batcher's odd-even merge sort

Sort each half, then merge them. A normal merge is not allowed, because its next step depends on the data. So:

1. Merge the values at **even** positions (recursively, the same way).
2. Merge the values at **odd** positions.
3. Compare the neighbors `(1,2)`, `(3,4)`, and so on.

```text
two sorted halves        2 5 6 9 | 1 3 7 8
even positions merged    1 . 2 . 6 . 7 .      (from 2, 6, 1, 7)
odd positions merged     . 3 . 5 . 8 . 9      (from 5, 9, 3, 8)
together                 1 3 2 5 6 8 7 9
compare (1,2) (3,4) (5,6)
result                   1 2 3 5 6 7 8 9
```

After step 2 each value is at most one neighbor swap from its place, so one layer finishes the job.

### Bitonic sort

A **bitonic** sequence first goes up and then goes down, such as `1 4 7 8 6 5 3 2`. (A rotation of such a sequence also counts.) To sort one of length `n` (a power of two), compare each position `i` in the first half with `i + n/2`:

```text
first half     1 4 7 8
second half    6 5 3 2
minimums       1 4 3 2     goes to the first half
maximums       6 5 7 8     goes to the second half
```

Now no value on the left is larger than any value on the right, and both halves are bitonic again. So you recurse on each half. To sort any input, first sort one half upward and the other downward. The pattern is very regular, which suits GPUs.

### The odd-even network in code

The code needs a power of two. For other sizes, build the next power of two and drop every comparator that touches a missing wire. Imagine those wires hold infinity. Every comparator of this network sends the larger value downward, so infinity never moves.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

using Network = vector<pair<int, int>>;  // comparators (i, j) with i < j

// Merges the wires low, low+step, ... (count of them) whose two halves are sorted.
void oddEvenMerge(Network& net, int low, int count, int step) {
    if (count == 2) {
        net.push_back({low, low + step});
        return;
    }
    oddEvenMerge(net, low, count / 2, 2 * step);         // even positions
    oddEvenMerge(net, low + step, count / 2, 2 * step);  // odd positions
    for (int i = 1; i + 1 < count; i += 2)
        net.push_back({low + i * step, low + (i + 1) * step});
}

void oddEvenSort(Network& net, int low, int count) {
    if (count < 2) return;
    oddEvenSort(net, low, count / 2);
    oddEvenSort(net, low + count / 2, count / 2);
    oddEvenMerge(net, low, count, 1);
}

Network batcher(int n) {  // any n >= 1
    int size = 1;
    while (size < n) size *= 2;
    Network full, net;
    oddEvenSort(full, 0, size);
    for (auto [i, j] : full)
        if (j < n) net.push_back({i, j});
    return net;
}

// The 0-1 principle: these 2^n inputs are enough.
bool sortsEverything(const Network& net, int n) {
    for (int mask = 0; mask < (1 << n); mask++) {
        vector<int> v(n);
        for (int i = 0; i < n; i++) v[i] = (mask >> i) & 1;
        for (auto [i, j] : net)
            if (v[i] > v[j]) swap(v[i], v[j]);
        if (!is_sorted(v.begin(), v.end())) return false;
    }
    return true;
}

int main() {
    for (int n = 1; n <= 12; n++) assert(sortsEverything(batcher(n), n));
    assert(batcher(1).empty());
    assert(batcher(4).size() == 5);
    assert(batcher(8).size() == 19);
    assert(batcher(16).size() == 63);
    assert(!sortsEverything({{0, 1}, {1, 2}}, 3));  // one comparator short
    cout << "All tests passed\n";
}
```

For `n = 2^p`, the odd-even and bitonic networks both have depth `p(p+1)/2`, so O(log^2 n) depth and O(n log^2 n) size. At `n = 8` the odd-even network has 19 comparators and the bitonic one has 24. The AKS network has depth O(log n), but its constant is far too large for practice.

## 6. What real libraries use

| Name | Made of | Stable? | Where you meet it |
|---|---|---|---|
| **Introsort** | Quick sort, heap sort, insertion sort | No | `std::sort` in many C++ standard libraries |
| **pdqsort** | Introsort plus detection of easy and bad inputs | No | Boost.Sort; Go's `sort` package since Go 1.19 |
| **Timsort** | Merge sort over natural runs, plus insertion sort | Yes | Python (where it was created); Java's sort for objects |

**Stable** means that equal keys keep their original order.

**Introsort** starts as quick sort and watches the recursion depth. Past a limit of about `2 log2 n`, the pivots are likely bad, so that part is finished with heap sort. This gives O(n log n) in the worst case. Insertion sort finishes the small parts. C++ promises O(n log n) comparisons for `std::sort`, but requires no particular algorithm.

**pdqsort** ("pattern-defeating quicksort") keeps that safety net. After a very uneven partition it moves a few elements, to break the pattern that fooled the pivot choice. It also handles many equal keys well, and it is O(n) on sorted, reversed or all-equal input.

**Timsort** looks for **natural runs**: parts that already rise, or fall strictly (these get reversed). It extends short runs with insertion sort, and merges runs in an order that keeps their lengths balanced. When one side keeps winning a merge, it searches ahead and copies a block (**galloping**). Sorted input costs O(n), the worst case is O(n log n), and the extra space is O(n).

## 7. Solved problems

### P1. A sorting network for 4 inputs (Classic, Easy)

**Problem:** Give a fixed list of comparators that sorts any 4 numbers. Use as few comparators and layers as you can.

**Example:** `[3, 1, 4, 2]` becomes `[1, 2, 3, 4]`.

**Pattern:** Sorting network

**How to recognize it:** "A fixed sequence of compare and swap steps" for a small, fixed size. No loop may depend on the values.

**Key idea:** A small knockout, where the smaller value wins. Sort two pairs. The smaller of the two winners is the minimum, and the larger of the two losers is the maximum. One last comparator orders the two middle values.

```text
              layer 1     layer 2     layer 3
wire 0  --------o-----------o---------------------
                |           |
wire 1  --------o-----------|----o---------o------
                            |    |         |
wire 2  --------o-----------o----|---------o------
                |                |
wire 3  --------o----------------o----------------
```

**Dry run:** on `[3, 1, 4, 2]`.

| Layer | Comparators | Values after | Now known |
|---|---|---|---|
| start | | 3 1 4 2 | nothing |
| 1 | (0,1), (2,3) | 1 3 2 4 | each pair is ordered |
| 2 | (0,2), (1,3) | 1 3 2 4 | wire 0 is the minimum, wire 3 the maximum |
| 3 | (1,2) | 1 2 3 4 | sorted |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

void compareExchange(int& low, int& high) {
    if (low > high) swap(low, high);
}

void sort4(array<int, 4>& v) {
    compareExchange(v[0], v[1]);  // layer 1
    compareExchange(v[2], v[3]);
    compareExchange(v[0], v[2]);  // layer 2
    compareExchange(v[1], v[3]);
    compareExchange(v[1], v[2]);  // layer 3
}

int main() {
    array<int, 4> a = {3, 1, 4, 2};
    sort4(a);
    assert((a == array<int, 4>{1, 2, 3, 4}));

    for (int mask = 0; mask < 16; mask++) {  // all 0-1 inputs prove the network
        array<int, 4> bits = {mask & 1, (mask >> 1) & 1, (mask >> 2) & 1, (mask >> 3) & 1};
        sort4(bits);
        assert(is_sorted(bits.begin(), bits.end()));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time and space: 5 comparators in 3 layers.

**Edge cases:** equal values, and extreme values such as `INT_MIN` (never compare by subtracting).

**Follow-up:** "Can you do it with 4 comparators?" No. A network is a comparison sort, and 4 values have 24 orders. 4 yes or no answers separate at most 16 cases. Depth 2 is also impossible, because 2 layers hold at most 4 comparators.

### P2. Pancake Sorting ([LeetCode 969](https://leetcode.com/problems/pancake-sorting/), Medium)

**Problem:** An array holds the numbers 1 to n in some order. One **flip** with size `k` reverses the first `k` elements. Return a list of flip sizes that sorts the array, with at most `10 * n` flips. Any valid list is accepted.

**Example:** `arr = [3, 2, 4, 1]`. One valid answer is `[3, 4, 2, 3, 2]`.

**Pattern:** Sorting, In-place array manipulation

**How to recognize it:** Only one move is allowed: reverse a prefix. You are not asked for the fewest moves, and the limit `10 * n` is generous. So a few flips per element are fine.

**Brute force:** Breadth-first search over all `n!` orders. Far too many for `n = 100`.

**Key idea:** Place the largest value first. Flip it to the **front**, then flip the whole unsorted part, which sends it to the **end** of that part. It never moves again, because later flips are shorter. Repeat with the next largest.

**Dry run:** on `[3, 2, 4, 1]`.

| Value to place | Array before | Its index | Flip sizes | Array after each flip |
|---|---|---|---|---|
| 4 | 3 2 4 1 | 2 | 3, then 4 | `4 2 3 1`, then `1 3 2 4` |
| 3 | 1 3 2 4 | 1 | 2, then 3 | `3 1 2 4`, then `2 1 3 4` |
| 2 | 2 1 3 4 | 0 | only 2 | `1 2 3 4` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> pancakeSort(vector<int>& arr) {
        vector<int> flips;
        auto flip = [&](int k) {
            reverse(arr.begin(), arr.begin() + k);
            flips.push_back(k);
        };
        for (int size = (int)arr.size(); size > 1; size--) {
            // The values are 1..n, so the largest unplaced value is `size`.
            int index = find(arr.begin(), arr.end(), size) - arr.begin();
            if (index == size - 1) continue;    // already home
            if (index > 0) flip(index + 1);     // bring it to the front
            flip(size);                         // send it home
        }
        return flips;
    }
};

int main() {
    Solution solution;
    vector<int> example = {3, 2, 4, 1};
    assert((solution.pancakeSort(example) == vector<int>{3, 4, 2, 3, 2}));

    vector<int> single = {1};
    assert(solution.pancakeSort(single).empty());
    vector<int> reversedInput = {3, 2, 1};  // the largest is already at the front
    assert((solution.pancakeSort(reversedInput) == vector<int>{3}));

    vector<int> middle = {1, 3, 2};
    assert((solution.pancakeSort(middle) == vector<int>{2, 3, 2}));
    assert((middle == vector<int>{1, 2, 3}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time: for each of the `n` values, one search and at most two reversals, each O(n). It uses at most `2(n - 1)` flips. Extra space is O(1), not counting the output of O(n).

**Edge cases:** one element; an already sorted array (the answer is empty); the target already at the front (skip the first flip).

**Follow-up:** "Find the fewest flips." That is NP-hard, so no polynomial algorithm is known. For tiny `n`, breadth-first search works.

### P3. Cycle sort (Classic, Medium)

**Problem:** Sort an array in place with O(1) extra space, writing to the array as few times as possible. Return the number of writes. Values may repeat.

**Example:** `[3, 1, 4, 2]` is sorted with `4` writes, because all four positions hold the wrong value.

**Pattern:** Sorting, Permutation cycles

**How to recognize it:** "Minimize the number of writes", or memory that wears out when written. Quadratic reading time is acceptable.

**Brute force:** Selection sort writes up to `2(n - 1)` times, and one of its swaps may fix only one of its two positions.

**Key idea:** The final index of a value is easy to count: `start` plus the number of smaller values after `start`. Take the value at `start` in your hand. Write it straight to its final index, and pick up the value that was there. Continue until some value belongs at `start`. This chain is one **cycle**.

**Dry run:** on `[3, 1, 4, 2]` with `start = 0`. You begin with 3 in your hand.

| In hand | Smaller values at indexes 1 to 3 | Write at index | Array after | Now in hand |
|---|---|---|---|---|
| 3 | 2 (the 1 and the 2) | 2 | `3 1 3 2` | 4 |
| 4 | 3 (1, 3, 2) | 3 | `3 1 3 4` | 2 |
| 2 | 1 (the 1) | 1 | `3 2 3 4` | 1 |
| 1 | 0 | 0 | `1 2 3 4` | cycle closed |

During the cycle, index 0 holds an old copy that only waits to be overwritten. For `start = 1` and `start = 2`, each value is already home.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int cycleSort(vector<int>& a) {
    int n = a.size(), writes = 0;
    for (int start = 0; start + 1 < n; start++) {
        int item = a[start];
        auto finalIndex = [&]() {
            int position = start;
            for (int i = start + 1; i < n; i++)
                if (a[i] < item) position++;
            return position;
        };
        int position = finalIndex();
        if (position == start) continue;  // already correct: do not write
        while (true) {
            while (item == a[position]) position++;  // equal values keep their seats
            swap(item, a[position]);
            writes++;
            if (position == start) break;  // the cycle is closed
            position = finalIndex();
        }
    }
    return writes;
}

int main() {
    vector<int> example = {3, 1, 4, 2};
    assert(cycleSort(example) == 4);
    assert((example == vector<int>{1, 2, 3, 4}));

    vector<int> empty;
    assert(cycleSort(empty) == 0);

    vector<int> repeated = {2, 2, 1};  // loops forever without the skip over equal values
    assert(cycleSort(repeated) == 2);
    assert((repeated == vector<int>{1, 2, 2}));
    cout << "All tests passed\n";
}
```

**Why the writes are minimal.** Each write fixes one wrong position for good, and correct positions are never written. So the writes equal the number of positions that were wrong at the start. No method can do less.

**Complexity:** O(n^2) time, even on sorted input, because each `start` and each write scans the rest of the array. O(1) space. At most `n` writes. It is not stable.

**Follow-up:** "The values are exactly 1 to n." Then the final index is `value - 1`, with no counting, and the same cycle walk takes O(n). That is [cyclic sort](../05-core-patterns/10-cyclic-sort.md).

### P4. External merge sort simulation (Classic, Medium)

**Problem:** A file of `n` numbers is on disk. Memory holds `M` numbers (`M >= 1`), and one merge can combine at most `k` runs (`k >= 2`). Sort the file and report the number of merge passes.

**Example:** file `7 2 9 4 1 8 3 6`, `M = 3`, `k = 2` gives the sorted file after `2` passes.

**Pattern:** External sorting, K-way merge

**How to recognize it:** "The data is larger than memory." You may read and write files in order, but you cannot index the whole input.

**Brute force:** Sort the file in place through virtual memory (the system loads pieces on demand). Heap sort then jumps around the file and may need a disk read at many of its O(n log n) steps. Quick sort scans in order, but splits only in two, so it needs many passes.

**Key idea:** Sort pieces that fit in memory. Then merge `k` runs at a time, pass after pass, until one run is left. A merge needs only the front of each run in memory.

**Dry run:** with `M = 3` and `k = 2`. A merge uses 3 slots: two inputs and one output.

| Stage | Runs on disk |
|---|---|
| phase 1 | `2 7 9`, `1 4 8`, `3 6` |
| pass 1 | `1 2 4 7 8 9`, `3 6` (copied) |
| pass 2 | `1 2 3 4 6 7 8 9` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct SortResult {
    vector<int> output;
    int passes = 0;
};

// Merges runs[first, last). Only one front value per run is in the heap.
vector<int> mergeGroup(const vector<vector<int>>& runs, size_t first, size_t last) {
    using Item = pair<int, size_t>;  // (value, run)
    priority_queue<Item, vector<Item>, greater<Item>> heap;
    vector<size_t> next(last - first, 0);  // one slot per run of this group only
    auto readFrom = [&](size_t r) {
        size_t& i = next[r - first];
        if (i < runs[r].size()) heap.push({runs[r][i++], r});
    };
    for (size_t r = first; r < last; r++) readFrom(r);

    vector<int> merged;
    while (!heap.empty()) {
        auto [value, r] = heap.top();
        heap.pop();
        merged.push_back(value);
        readFrom(r);  // refill from the run that just lost a value
    }
    return merged;
}

SortResult externalSort(const vector<int>& file, size_t memory, size_t fanIn) {
    SortResult result;
    vector<vector<int>> runs;
    for (size_t start = 0; start < file.size(); start += memory) {  // phase 1
        size_t end = min(file.size(), start + memory);
        vector<int> chunk(file.begin() + start, file.begin() + end);
        sort(chunk.begin(), chunk.end());
        runs.push_back(move(chunk));
    }
    while (runs.size() > 1) {  // phase 2: one iteration is one pass
        vector<vector<int>> longer;
        for (size_t first = 0; first < runs.size(); first += fanIn) {
            size_t last = min(runs.size(), first + fanIn);
            longer.push_back(mergeGroup(runs, first, last));
        }
        runs = move(longer);
        result.passes++;
    }
    if (!runs.empty()) result.output = runs[0];
    return result;
}

int main() {
    SortResult example = externalSort({7, 2, 9, 4, 1, 8, 3, 6}, 3, 2);
    assert((example.output == vector<int>{1, 2, 3, 4, 6, 7, 8, 9}));
    assert(example.passes == 2);

    assert(externalSort({}, 3, 2).output.empty());
    assert(externalSort({2, 1}, 10, 2).passes == 0);  // everything fits: one run

    SortResult tiny = externalSort({5, 5, 1, 5, 1}, 1, 100);  // duplicates, huge fan-in
    assert((tiny.output == vector<int>{1, 1, 5, 5, 5}) && tiny.passes == 1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log M) time for phase 1, plus O(n log k) for each of the `p` passes, where `p` is the smallest number with `k^p >= ceil(n / M)`. The data is read and written `p + 1` times, usually the real cost. A real program needs memory for `M` numbers in phase 1, and for `k + 1` buffers in a merge. The simulation uses O(n), because its vectors stand for files.

**Edge cases:** an empty file; `M >= n` (no merge pass); a last group with a single run.

**Follow-up:** "How do you make it faster?" Make longer runs, use a larger fan-in, read ahead while merging, or split the key ranges over several machines.

### P5. Tournament tree (loser tree) (Classic, Hard)

**Problem:** Merge `k` sorted lists with a loser tree. Support `empty`, `top` (the smallest remaining value) and `pop` (remove and return it).

**Example:** lists `[2, 9]`, `[5, 6]`, `[1, 8]`, `[4, 7]` come out as `1 2 4 5 6 7 8 9`.

**Pattern:** K-way merge, Data structure implementation

**How to recognize it:** Many sorted sources, one sorted output, and the number of sources stays fixed. The interviewer asks to do better than a heap, or each comparison is expensive.

**Brute force:** Scan all `k` front values for each output item. O(N k) for `N` items in total.

**Key idea:** The champion has just won every match on its path. So the loser stored at each of those nodes is exactly the best of the **other** side. When the champion's run shows its next value, replay only that path, one comparison per node.

**Layout.** Nodes `1` to `k - 1` are matches. The leaf of run `i` is node `k + i`. The parent of node `x` is `x / 2`. This works for any `k`, not only powers of 2. A finished run loses against every unfinished run, so no fake "infinity" value is needed.

**State after each operation.** Each cell shows the run and its front value. `-` means finished.

| Operation | Node 1 (loser) | Node 2 (loser) | Node 3 (loser) | Champion |
|---|---|---|---|---|
| build | R0: 2 | R1: 5 | R3: 4 | R2: 1 |
| `pop` gives 1 | R3: 4 | R1: 5 | R2: 8 | R0: 2 |
| `pop` gives 2 | R1: 5 | R0: 9 | R2: 8 | R3: 4 |
| `pop` gives 4 | R3: 7 | R0: 9 | R2: 8 | R1: 5 |
| `pop` gives 5 | R3: 7 | R0: 9 | R2: 8 | R1: 6 |
| `pop` gives 6 | R0: 9 | R1: - | R2: 8 | R3: 7 |
| `pop` gives 7 | R0: 9 | R1: - | R3: - | R2: 8 |
| `pop` gives 8 | R2: - | R1: - | R3: - | R0: 9 |
| `pop` gives 9 | R2: - | R1: - | R3: - | R0: -, so `empty` |

Follow the first `pop`. Run 2 moves on to 8 and climbs from leaf 6. At node 3 it meets R3 (4) and loses, so 8 stays there and R3 climbs. At node 1, R3 (4) meets R0 (2) and loses. R0 is the new champion.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class LoserTree {
    vector<vector<int>> runs;
    vector<size_t> next;  // index of the front value of each run
    vector<int> loser;    // loser[x] = run that lost the match at node x
    int k;
    int champion = 0;

    bool done(int r) const { return next[r] == runs[r].size(); }

    // A strict order on runs: unfinished first, then smaller value, then smaller run.
    bool beats(int a, int b) const {
        if (done(a) != done(b)) return done(b);
        if (!done(a) && runs[a][next[a]] != runs[b][next[b]])
            return runs[a][next[a]] < runs[b][next[b]];
        return a < b;
    }

    // Plays every match from the bottom. Returns the winner and fills `losers`.
    int playAll(vector<int>& losers) const {
        vector<int> winner(2 * k);
        for (int r = 0; r < k; r++) winner[k + r] = r;
        for (int x = k - 1; x >= 1; x--) {
            int a = winner[2 * x], b = winner[2 * x + 1];
            if (beats(b, a)) swap(a, b);
            winner[x] = a;
            losers[x] = b;
        }
        return k > 0 ? winner[1] : 0;
    }

public:
    explicit LoserTree(vector<vector<int>> sortedRuns)
        : runs(move(sortedRuns)), next(runs.size(), 0), loser(runs.size(), 0), k(runs.size()) {
        champion = playAll(loser);
    }

    bool empty() const { return k == 0 || done(champion); }

    int top() const {
        assert(!empty());
        return runs[champion][next[champion]];
    }

    int pop() {
        int value = top();
        int climber = champion;
        next[climber]++;
        for (int x = (k + climber) / 2; x >= 1; x /= 2)
            if (beats(loser[x], climber)) swap(loser[x], climber);  // the loser stays here
        champion = climber;
        return value;
    }

    // Invariant: the stored matches equal a tournament played from scratch.
    bool valid() const {
        vector<int> fresh(loser.size(), 0);
        return playAll(fresh) == champion && fresh == loser;
    }
};

int main() {
    LoserTree tree({{2, 9}, {5, 6}, {1, 8}, {4, 7}});
    assert(tree.top() == 1 && tree.valid());
    for (int expected : {1, 2, 4, 5, 6, 7, 8, 9}) assert(tree.pop() == expected && tree.valid());
    assert(tree.empty());

    assert(LoserTree({}).empty());              // no runs
    assert(LoserTree({{}, {}, {}}).empty());    // only empty runs
    LoserTree extreme({{INT_MAX}, {}, {INT_MIN, INT_MAX}});  // real values at the limits
    assert(extreme.pop() == INT_MIN && extreme.pop() == INT_MAX);
    assert(extreme.pop() == INT_MAX && extreme.empty());

    mt19937 rng(5);
    for (int test = 0; test < 2000; test++) {
        vector<vector<int>> input(rng() % 10);
        multiset<int> model;
        for (auto& run : input) {
            run.resize(rng() % 6);
            for (int& x : run) x = rng() % 15;
            sort(run.begin(), run.end());
            model.insert(run.begin(), run.end());
        }
        LoserTree merged(input);
        assert(merged.valid());
        while (!model.empty()) {
            assert(!merged.empty() && merged.pop() == *model.begin() && merged.valid());
            model.erase(model.begin());
        }
        assert(merged.empty());
    }
    cout << "All tests passed\n";
}
```

**Complexity:** Building plays `k - 1` matches, so O(k). `top` and `empty` are O(1). `pop` is O(log k), with at most `ceil(log2 k)` matches. Merging `N` items costs O(k + N log k). Space is O(k) besides the lists.

**Edge cases:** no runs; one run (no matches at all); empty runs; real data equal to `INT_MAX`.

**Follow-up:** "When would you still use a heap?" When sources appear and disappear, or when you want short code: `priority_queue` is already written.

## Common pitfalls

1. **Forgetting the output buffer.** With memory `M` and buffer `B`, the fan-in is about `M / B - 1`, not "all of memory".
2. **A huge fan-in with tiny buffers.** The disk keeps jumping between files. Keep buffers large.
3. **`INT_MAX` as the "run finished" value.** It breaks when `INT_MAX` is real data. Keep a finished check, as in P5.
4. **No skip over equal values in cycle sort.** On `[2, 2, 1]` the code swaps 2 with 2 forever. Skip equal values.
5. **Treating a flip size as an index.** To bring `arr[index]` to the front, flip `index + 1` elements.
6. **Testing a network on a few random inputs.** It may fail on only a few orders. Test all `2^n` inputs of 0s and 1s.
7. **Replaying any leaf of a loser tree.** This is correct only for the champion's leaf. Otherwise, rebuild.

## Practice list

- [ ] [Merge Sorted Array](https://leetcode.com/problems/merge-sorted-array/) (LeetCode 88, Easy): the two-way merge step, filled from the back.
- [ ] [Intersection of Two Arrays II](https://leetcode.com/problems/intersection-of-two-arrays-ii/) (LeetCode 350, Easy): for arrays on disk, external sort both, then walk them together.
- [ ] [Sort List](https://leetcode.com/problems/sort-list/) (LeetCode 148, Medium): bottom-up merge sort, like passes with fan-in 2.
- [ ] [Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) (LeetCode 23, Hard): swap the heap for a loser tree.
- [ ] [Smallest Range Covering Elements from K Lists](https://leetcode.com/problems/smallest-range-covering-elements-from-k-lists/) (LeetCode 632, Hard): a k-way merge that also tracks the largest front value.

## Interview questions

<details>
<summary><strong>Q1. How do you sort a 100 GB file with 1 GB of memory?</strong></summary>

I load 1 GB at a time, sort it and write it as a run, which gives about 100 runs. Then I merge them in one pass, with a buffer per run, one for the output and a heap over the front values. The data is read twice and written twice.

</details>

<details>
<summary><strong>Q2. Why is merge sort the usual choice for external sorting?</strong></summary>

It reads every run from front to back, and sequential reading is what disks do best. It needs only the front of each run in memory. Splitting by key ranges also works, but you must choose split points so that every part fits.

</details>

<details>
<summary><strong>Q3. What is the 0-1 principle, and why is it useful?</strong></summary>

A comparator network sorts all inputs exactly when it sorts all inputs of 0s and 1s, because a never-decreasing function can be applied before or after the network with the same result. So 16 wires need 65,536 test inputs instead of 16 factorial.

</details>

<details>
<summary><strong>Q4. What sorting algorithm does your language library use?</strong></summary>

In C++, `std::sort` is usually an introsort or a close relative, and it is not stable. `std::stable_sort` is typically a merge sort. Java sorts objects with Timsort, which is stable and fast on partly ordered data. It uses a quick sort variant for primitives.

</details>
