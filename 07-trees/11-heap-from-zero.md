# Heaps and Priority Queues From Zero

> **Level:** Beginner · **Priority:** T1 · **Time:** 300 min · **Read first:** [Binary trees from zero](01-binary-tree-from-zero.md), [Big-O from zero](../00-start-here/03-big-o-from-zero.md) · **Next:** [Advanced heaps](12-advanced-heaps.md)

A heap quickly gives you the smallest (or largest) item of a changing collection. This chapter covers how it works, what it costs and when a problem needs it.

## Quick revision

- A **priority queue** is a collection where the most important item leaves first. A **binary heap** is the usual way to build one.
- A heap is a **complete binary tree** (every level is full, except that the last one fills from the left) stored in a plain array.
- Indexes start at 0: left child `2i + 1`, right child `2i + 2`, parent `(i - 1) / 2` for `i > 0`.
- **Min-heap rule:** every parent is less than or equal to its children. So `a[0]` is the smallest. A **max-heap** reverses the rule.
- A heap is **not sorted**. Two siblings may be in any order.
- **Sift up:** swap an item with its parent while it is smaller than the parent.
- **Sift down:** swap an item with its **smaller** child while that child is smaller than the item.
- `push` is append, then sift up. `pop` is move the last item to the root, then sift down.
- Costs: `top` is O(1). `push` and `pop` are O(log n). Finding any other value is O(n).
- **Build-heap:** sift down every parent, from index `n/2 - 1` back to 0. It is O(n).
- **Heap sort:** build a max-heap, swap the top to the end, shrink, sift down, repeat. O(n log n), O(1) extra space, not stable (equal keys may change their order).
- `std::priority_queue` is a **max-heap** by default. Use `greater<int>` for a min-heap.
- It cannot change an item inside. Push a new copy and skip old ones, or write an **indexed heap** that remembers where each item sits.
- Use a heap when you need the best item **again and again** while the collection **keeps changing**.

## How to recognize it

A data structure fits when it makes the needed operations fast. Ask these four questions. If all four answers are yes, use a heap.

1. Do you need the **smallest or largest** item **many times**?
2. Does the collection **change** between those requests? New items arrive, or the item you took goes back with a new value.
3. Is that one extreme item **enough**? You do not need to search for other values or walk in order.
4. Is scanning (O(n)) or sorting again after every change **too slow**?

| Words in the problem | What they tell you |
|---|---|
| "each time, choose the largest (smallest) pile" | Max-heap (min-heap): pop, change, push back |
| "apply k operations, maximize the total" and each operation uses one item | Greedy with a heap, if you can prove that taking the best now is safe |
| "smallest available seat, number or server", and they get returned | Min-heap of the free ones |
| "k largest", "k-th largest in a stream" | Min-heap of size k: [Top K with heaps](../05-core-patterns/14-top-k-and-heaps.md) |
| "median of a stream" | [Two heaps](../05-core-patterns/15-two-heaps.md) |
| "merge k sorted lists" | [K-way merge](../05-core-patterns/16-k-way-merge.md) |
| "tasks arrive over time, run the shortest one that is ready" | Sort by arrival time, keep the ready ones in a heap |
| "cheapest route", weights that are not negative | [Dijkstra's algorithm](../08-graphs/08-dijkstra.md) uses a min-heap |
| "lower the priority of an item that is already waiting" | Indexed heap ([P9](#p9-indexed-priority-queue-with-decrease-key-classic-hard)) or push a second copy |
| "sort in place, O(n log n) even in the worst case" | Heap sort |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| All items are known first, and you handle each one once in order | [Sorting](../04-sorting-searching/05-custom-sorting.md) | Nothing changes, so one sort is simpler. |
| You need the maximum only once | One scan | O(n) with no extra memory. |
| The k-th smallest of a fixed array, once | [Quickselect](../04-sorting-searching/03-quick-sort-and-quickselect.md) | O(n) on average. |
| Delete any value, find the next larger value, or read both ends | [Ordered set](../05-core-patterns/19-ordered-set-patterns.md) (`set`, `multiset`) | A heap only knows its top. |
| Maximum of every sliding window | [Monotonic queue](../05-core-patterns/13-monotonic-queue.md) | O(n) in total. A heap needs O(n log n). |
| Items leave in the order they arrived | [Queue](../03-linked-lists-stacks-queues/07-queue-from-zero.md) | Arrival order needs no comparing. |
| "Is x present?" | [Hash table](../02-arrays-strings-hashing/03-hash-tables-from-zero.md) | A heap must check every item. |
| You often join two whole heaps | [Advanced heaps](12-advanced-heaps.md) | An array heap must copy at least one of the two. |

## 1. The idea in plain English

Think of a hospital emergency room. Patients arrive at any time. The doctor always takes the **most urgent** one, not the one who came first. Nobody needs the whole waiting room in order. You only need to know who is next.

That is a **priority queue**. Here smaller numbers mean more urgent:

```text
push(5)         waiting: {5}
push(2)         waiting: {5, 2}
push(8)         waiting: {5, 2, 8}
pop()  -> 2     waiting: {5, 8}
push(1)         waiting: {5, 8, 1}
pop()  -> 1     waiting: {5, 8}
```

A priority queue is a promise about behavior. A **heap** is one way to keep it. It works like a company chart: each manager is at least as urgent as the people directly below, so the boss is the most urgent of all. Two colleagues on one level have no order between them. So only some pairs are ordered. This is cheap to keep, and that is why a heap is fast.

## 2. A tree stored in an array

A **binary tree** gives each node at most two children. The top node is the **root**. A **level** is all the nodes that are the same number of steps below the root. A **subtree** is a node together with everything below it. A binary tree is **complete** when every level is full, except possibly the last, which fills from left to right.

A complete tree has no gaps, so you can write it level by level into an array and need no pointers. The array `[2, 4, 3, 9, 6, 8, 7]` is this tree. The numbers beside the nodes are array indexes.

```text
                 (0) 2
               /       \
          (1) 4         (2) 3
          /    \         /    \
      (3) 9  (4) 6   (5) 8  (6) 7
```

| From index i | Formula | Check on the picture |
|---|---|---|
| Left child | `2i + 1` | left child of 1 is 3 |
| Right child | `2i + 2` | right child of 1 is 4 |
| Parent (`i > 0`) | `(i - 1) / 2`, integer division | parent of 5 and of 6 is 2 |

**Why the formulas work.** Level d (the root is level 0) starts at index `2^d - 1`. Take the node at position p of that level, so `i = 2^d - 1 + p`. Before its children, level d + 1 holds two children for each of the p earlier nodes. So its left child is at `2^(d+1) - 1 + 2p`, which equals `2i + 1`. Going back, `(2i + 1 - 1) / 2` and `(2i + 2 - 1) / 2` both give i with integer division.

Three facts follow, for n items:

- Index i has a child only if `2i + 1 < n`. So the **parents** are `0 .. n/2 - 1` and the **leaves** (nodes with no child) are `n/2 .. n - 1`.
- The longest path from the root down has `floor(log2 n)` steps, because each full level doubles the number of nodes.
- Some books start at index 1. Then the children are `2i` and `2i + 1`, and the parent is `i / 2`.

### The heap property

In a **min-heap**, every parent is less than or equal to each of its children. This is the **heap property**.

- The root is a smallest item: walking from any node up to the root, values never increase.
- The second smallest is `a[1]` or `a[2]`, because every deeper node sits below one of these two and is not smaller than it.
- A largest item is among the leaves, but you do not know which leaf.
- The array need not be sorted: above, `4` comes before `3`. But every increasing array is a valid min-heap.

## 3. Sift up and sift down

Every heap change breaks the property in at most one place, and one of two repairs fixes it.

### Sift up: used by push

To add an item, put it at the end of the array. That keeps the tree complete. The new item may be smaller than its parent, so swap it upward until it is not.

`push(1)` into `[2, 4, 3, 9, 6, 8, 7]`:

```text
append                     swap with parent 9         swap with parent 4         swap with parent 2

        2                          2                          2                          1
     /     \                    /     \                    /     \                    /     \
    4       3                  4       3                  1       3                  2       3
   / \     / \                / \     / \                / \     / \                / \     / \
  9   6   8   7              1   6   8   7              4   6   8   7              4   6   8   7
 /                          /                          /                          /
1                          9                          9                          9

[2,4,3,9,6,8,7,1]          [2,4,3,1,6,8,7,9]          [2,1,3,4,6,8,7,9]          [1,2,3,4,6,8,7,9]
```

**Why it is enough:** at first, only the pair (new item, its parent) can be wrong. After a swap, the old parent moves down, and it was already not larger than anything below that place. The new item is smaller than the old parent, so it also fits above the sibling. Only the pair one level higher can still be wrong.

### Sift down: used by pop

You want to remove the root. Removing index 0 directly would leave a hole. So copy the **last** item to the root and delete the last slot. The tree stays complete, but the root is probably too large. Swap it with its **smaller** child until both children are at least as large.

`pop()` on `[1, 2, 3, 4, 6, 8, 7, 9]` returns 1:

```text
move last (9) to root   swap with child 2       swap with child 4

        9                       2                       2
     /     \                 /     \                 /     \
    2       3               9       3               4       3
   / \     / \             / \     / \             / \     / \
  4   6   8   7           4   6   8   7           9   6   8   7

[9,2,3,4,6,8,7]         [2,9,3,4,6,8,7]         [2,4,3,9,6,8,7]
```

At the start, 9 is above 2 and 3. It stops at index 3, where it has no children.

**Why the smaller child:** it becomes the parent of the other child, so it must not be larger than that sibling.

Both repairs follow one path between the root and a leaf, so each costs O(log n).

## 4. Ways to build a priority queue

Insert 5, 2 and 8 into three structures:

```text
unsorted array              [5, 2, 8]     new items go to the end
sorted array, largest first [8, 5, 2]     the minimum is at the end
binary min-heap             [2, 5, 8]
```

| Structure | Insert | Read the minimum | Remove the minimum |
|---|---|---|---|
| Unsorted array | O(1) amortized | O(n), scan | O(n), scan, then move the last item into the gap |
| Sorted array, largest first | O(n), shift items | O(1) | O(1), drop the last |
| Sorted linked list | O(n), walk to the place | O(1), head | O(1), unlink the head |
| Binary heap | O(log n) | O(1) | O(log n) |
| `std::set`, a balanced search tree | O(log n) | O(1) with `begin()` | O(log n) |

([Amortized](../00-start-here/07-amortized-analysis.md) means averaged over a long run of operations.) With n inserts and n removals, both array versions can cost O(n^2) in total. Each does one of the two jobs cheaply and pays for the other. The heap costs O(n log n), because it keeps only a partial order.

**Sorted linked list.** Keep the nodes in increasing order, such as `2 -> 5 -> 8`. It makes sense when the queue stays very small, or when new items usually belong near the front. You cannot binary search a list to find the place faster.

### Bucket queue: an array of buckets

Say every priority is a whole number from 0 to C, and C is small. Make one list (a **bucket**) for each priority. Remember the lowest bucket that may hold something.

```text
push(3, item 10)    bucket 3: [10]
push(1, item 20)    bucket 1: [20]    bucket 3: [10]
push(3, item 30)    bucket 1: [20]    bucket 3: [10, 30]
pop() -> (1, 20)    bucket 3: [10, 30]
pop() -> (3, 30)    bucket 3: [10]
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class BucketQueue {
    vector<vector<int>> buckets;
    int lowest;      // no bucket below this index holds an item
    int count = 0;

public:
    explicit BucketQueue(int maxKey) : buckets(maxKey + 1), lowest(maxKey + 1) {}

    bool empty() const { return count == 0; }

    void push(int key, int item) {  // 0 <= key <= maxKey
        buckets[key].push_back(item);
        lowest = min(lowest, key);
        count++;
    }

    pair<int, int> pop() {  // returns (key, item) with the smallest key
        if (empty()) throw runtime_error("pop on an empty queue");
        while (buckets[lowest].empty()) lowest++;
        int item = buckets[lowest].back();
        buckets[lowest].pop_back();
        count--;
        return {lowest, item};
    }
};

int main() {
    BucketQueue queue(5);
    queue.push(3, 10);
    queue.push(1, 20);
    queue.push(3, 30);
    assert(queue.pop() == make_pair(1, 20));
    assert(queue.pop() == make_pair(3, 30));  // same key: newest first
    queue.push(0, 40);                        // a smaller key moves the pointer back
    assert(queue.pop() == make_pair(0, 40));
    assert(queue.pop() == make_pair(3, 10));
    assert(queue.empty());
    cout << "All tests passed\n";
}
```

`push` is O(1) amortized. Creating the queue costs O(C), and it uses O(C + n) space for n items. One `pop` may walk over C empty buckets. If no push is ever smaller than the last key you popped, `lowest` only moves forward, so n pushes and n pops cost O(n + C) in total. This case appears in shortest paths with small whole-number weights (see [BFS shortest path patterns](../08-graphs/04-bfs-shortest-path-patterns.md) for the 0 and 1 case).

## 5. `std::priority_queue`

In an interview, use the library heap unless you are asked to build one.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int main() {
    priority_queue<int> maxHeap;  // the LARGEST item is on top by default
    for (int x : {5, 1, 9}) maxHeap.push(x);
    assert(maxHeap.top() == 9 && maxHeap.size() == 3);
    maxHeap.pop();                // pop() returns nothing: read top() first
    assert(maxHeap.top() == 5);

    priority_queue<int, vector<int>, greater<int>> minHeap;
    for (int x : {5, 1, 9}) minHeap.push(x);
    assert(minHeap.top() == 1);

    // Pairs compare by the first value, then by the second.
    priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> tasks;
    tasks.emplace(2, 7);
    tasks.emplace(1, 9);
    tasks.emplace(1, 4);
    assert(tasks.top() == make_pair(1, 4));

    // A custom order. The function answers: "must a come out AFTER b?"
    auto comesLater = [](const string& a, const string& b) {
        if (a.size() != b.size()) return a.size() > b.size();  // short words first
        return a > b;                                          // then alphabetical
    };
    priority_queue<string, vector<string>, decltype(comesLater)> words(comesLater);
    for (string w : {"pear", "fig", "apple", "date"}) words.push(w);
    assert(words.top() == "fig");
    words.pop();
    assert(words.top() == "date");

    // Building from a whole range is O(n).
    vector<int> values = {4, 8, 2};
    priority_queue<int> built(values.begin(), values.end());
    assert(built.top() == 8);

    // The same algorithms, working on your own vector.
    make_heap(values.begin(), values.end());  // max-heap
    values.push_back(10);
    push_heap(values.begin(), values.end());  // sift up the last item
    assert(values.front() == 10);
    pop_heap(values.begin(), values.end());   // moves the top to the back
    assert(values.back() == 10);
    values.pop_back();
    assert(values.front() == 8 && is_heap(values.begin(), values.end()));
    cout << "All tests passed\n";
}
```

Calling `top()` or `pop()` on an empty queue is undefined behavior, so check `empty()` first. The class has no way to walk over the items, to find one, or to change one.

## 6. Variations

### Turning a min-heap into a max-heap

The old order does not help much. The largest item may be any leaf, and about half the items are leaves. So just run build-heap ([P4](#p4-build-heap-in-on-classic-medium)) with the max rule, in O(n). For example, `[1, 4, 2, 5, 9, 8, 7]` becomes `[9, 5, 8, 1, 4, 2, 7]`.

If you only have a min-heap class and need a max-heap, store changed numbers instead. `-x` reverses the order, but `-INT_MIN` overflows. `~x` (flip every bit) equals `-x - 1` and is safe for every `int`. So push `~x`, and apply `~` again to what you read.

### d-ary heaps

A **d-ary heap** gives each node up to d children. The children of i are `d*i + 1` to `d*i + d`, and the parent is `(i - 1) / d`. This ternary (d = 3) min-heap is stored as `[1, 4, 2, 6, 9, 5, 7]`:

```text
              1
        /     |    \
      4       2     6
    / | \
  9   5   7
```

A larger d gives a shorter tree. Sift up does one comparison on each of about `log_d n` levels, so it gets faster. Sift down must find the smallest of d children on each level, so it costs O(d log_d n). Choose d > 2 when pushes and priority decreases far outnumber pops, as in [Dijkstra](../08-graphs/08-dijkstra.md) on a graph with many edges. Only the two loops change:

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

void push(vector<int>& heap, int d, int value) {  // d >= 2
    heap.push_back(value);
    int i = (int)heap.size() - 1;
    while (i > 0 && heap[i] < heap[(i - 1) / d]) {
        swap(heap[i], heap[(i - 1) / d]);
        i = (i - 1) / d;
    }
}

int pop(vector<int>& heap, int d) {  // the heap must not be empty
    int result = heap[0];
    heap[0] = heap.back();
    heap.pop_back();
    int n = heap.size(), i = 0;
    while (true) {
        int best = i;
        for (int child = d * i + 1; child <= d * i + d && child < n; child++)
            if (heap[child] < heap[best]) best = child;
        if (best == i) return result;
        swap(heap[i], heap[best]);
        i = best;
    }
}

int main() {
    for (int d = 2; d <= 5; d++) {
        vector<int> heap;
        for (int x : {6, 2, 9, 2, 7, 1, 5}) push(heap, d, x);
        vector<int> out;
        while (!heap.empty()) out.push_back(pop(heap, d));
        assert((out == vector<int>{1, 2, 2, 5, 6, 7, 9}));
    }
    cout << "All tests passed\n";
}
```

### Decrease-key

**Decrease-key** means: an item already inside gets a smaller priority. A plain heap cannot do it quickly, because it does not know where the item is. You have two choices:

| Choice | How | Cost |
|---|---|---|
| Lazy deletion | Push a second entry with the new priority. When an old entry reaches the top, throw it away. | Easy. The heap holds one entry per push, including old ones. |
| Indexed heap | Keep an array with the position of every item, and repair from that position. | More code. One entry per item. See [P9](#p9-indexed-priority-queue-with-decrease-key-classic-hard). |

### Min-max heap: the idea

A **double-ended priority queue** gives both the minimum and the maximum. A **min-max heap** does it in one array. The levels alternate: a node on a **min level** (0, 2, 4) is not larger than anything below it, and a node on a **max level** (1, 3, 5) is not smaller than anything below it.

```text
level 0 (min)                 2
level 1 (max)          20           15
level 2 (min)        4    7       3    9
```

The minimum is the root. The maximum is the larger of the root's children (or the root, if it is alone). A new item is added at the end. Comparing it with its parent shows whether it belongs to the min or the max levels, and they swap if it must change sides. Then it climbs two levels at a time, comparing with grandparents. Adding 25 here puts it under 4, on a max level. It is larger than 4, so it stays on the max side. It is larger than its grandparent 20, so they swap. Insert and both removals are O(log n).

In an interview, `std::multiset` is usually the easier answer: `*begin()` is the minimum and `*rbegin()` is the maximum. [Advanced heaps](12-advanced-heaps.md) covers other double-ended structures.

### Young tableau

A **Young tableau** is a grid in which every row and every column is sorted in increasing order. Empty cells count as infinity. It works as a priority queue on a grid: the minimum is always at the top left. Below, `-` is an empty cell.

```text
start               extractMin() -> 2       then insert(1)
 2   4   9           3   4   9               1   4   9
 3   8  16           5   8  16               3   8  16
 5  14   -          14   -   -               5  14   -
```

- **Extract the minimum:** empty the top left cell. Swap the hole with the smaller of its right and lower neighbors until neither holds a value. Here 3, 5 and 14 move.
- **Insert:** put the value in the bottom right cell, which must be empty. Swap it with the larger of its left and upper neighbors while that neighbor is larger.

Both walk one way across the grid, so they cost O(rows + columns). In code, each is a loop that compares the current cell with two neighbors, much like sift down.

## 7. Solved problems

### P1. Check whether an array is a heap (Classic, Easy)

**Problem:** Given an array, decide whether it is a valid min-heap in the array layout of section 2.

**Example:** `[2, 4, 3, 9, 6]` gives `true`. `[2, 4, 3, 9, 1]` gives `false`, because 1 sits below 4.

**Pattern:** Data structure implementation

**How to recognize it:** The question is about the definition itself: "is this a heap?". A heap in an array is complete by construction, so only the order rule needs a check.

**Brute force:** Compare each node with every node below it. Each node is compared once with each node above it, so the cost is O(n log n).

**Key idea:** Checking every child against its **direct** parent is enough. If each step upward never increases the value, then every node is also not smaller than all the nodes above it.

**Dry run:** on `[2, 4, 3, 9, 1]`.

| i | a[i] | Parent index | Parent value | Rule holds? |
|---|---|---|---|---|
| 1 | 4 | 0 | 2 | yes |
| 2 | 3 | 0 | 2 | yes |
| 3 | 9 | 1 | 4 | yes |
| 4 | 1 | 1 | 4 | no, return false |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

bool isMinHeap(const vector<int>& a) {
    for (int i = 1; i < (int)a.size(); i++)
        if (a[i] < a[(i - 1) / 2]) return false;  // equal values are allowed
    return true;
}

int main() {
    assert(isMinHeap({2, 4, 3, 9, 6}));
    assert(!isMinHeap({2, 4, 3, 9, 1}));
    assert(isMinHeap({}));
    assert(isMinHeap({7}));
    assert(isMinHeap({5, 5, 5}));            // duplicates are fine
    assert(isMinHeap({1, 9, 2, 10, 11, 3})); // a heap, although not sorted
    assert(!isMinHeap({1, 2, 3, 4, 5, 2}));  // only the last pair is wrong
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one comparison for each child. O(1) extra space.

**Follow-up:** "Is there a library call?" Yes: `is_heap(a.begin(), a.end(), greater<int>())` for a min-heap. Without the third argument it checks for a max-heap.

### P2. Take Gifts From the Richest Pile ([LeetCode 2558](https://leetcode.com/problems/take-gifts-from-the-richest-pile/), Easy)

**Problem:** You have piles of gifts. k times, pick the largest pile and shrink it to the square root of its size, rounded down. Return the total number of gifts left.

**Example:** `gifts = [25, 64, 9, 4, 100]`, `k = 4` gives `29`. The final piles are 5, 8, 9, 4 and 3.

**Pattern:** Heap simulation

**How to recognize it:** "Pick the largest" happens **k times**, and the changed pile goes back, so the next largest can be a different one. That is a max-heap: pop, change, push.

**Brute force:** Scan for the largest pile each time. O(nk). It passes here, because n and k are at most 1000, but a heap is the answer the interviewer wants.

**Key idea:** Keep all piles in a max-heap. Each round touches only the top, so keep a running total and subtract what that pile lost.

**Dry run:** the piles are listed from large to small only for reading.

| Round | Top | Rounded-down root | Piles after the round |
|---|---|---|---|
| start | | | 100, 64, 25, 9, 4 |
| 1 | 100 | 10 | 64, 25, 10, 9, 4 |
| 2 | 64 | 8 | 25, 10, 9, 8, 4 |
| 3 | 25 | 5 | 10, 9, 8, 5, 4 |
| 4 | 10 | 3 | 9, 8, 5, 4, 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    long long pickGifts(vector<int>& gifts, int k) {
        long long total = accumulate(gifts.begin(), gifts.end(), 0LL);  // may pass int
        priority_queue<int> heap(gifts.begin(), gifts.end());          // O(n) build
        while (k-- > 0) {
            int largest = heap.top();
            heap.pop();
            // For values up to 1e9, cutting off the fraction gives the exact floor.
            int root = (int)sqrt((double)largest);
            total -= largest - root;
            heap.push(root);
        }
        return total;
    }
};

int main() {
    Solution solution;
    vector<int> a = {25, 64, 9, 4, 100}, ones = {1, 1, 1, 1}, twins = {9, 9};
    assert(solution.pickGifts(a, 4) == 29);
    assert(solution.pickGifts(ones, 4) == 4);    // the root of 1 is 1
    assert(solution.pickGifts(twins, 2) == 6);   // both equal piles get one turn
    vector<int> big(4, 1000000000);              // the total does not fit in int
    assert(solution.pickGifts(big, 1) == 3000031622LL);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + k log n) time: O(n) to add up and build, then k rounds of O(log n). O(n) space for the heap.

**Edge cases:** all piles equal to 1; one pile; a total above the `int` range.

### P3. Implement a min heap (Classic, Medium)

**Problem:** Write a min-heap with `push`, `pop`, `top`, `size`, `empty` and a constructor that builds a heap from a whole array.

**Example:** push 5, 3, 8 and 1, then pop. You get `1`.

**Pattern:** Data structure implementation

**How to recognize it:** "Implement a priority queue without the library", or a task that needs an operation the library does not have.

**Brute force:** An unsorted array. `push` is O(1), but every `pop` scans all items, O(n).

**Key idea:** The array stays complete because items are added and removed only at the end. `siftUp` and `siftDown` restore the order rule.

**Dry run:** the array after each operation.

```text
push(5)       [5]
push(3)       [3, 5]
push(8)       [3, 5, 8]
push(1)       [1, 3, 8, 5]     1 climbed two levels
top() -> 1    [1, 3, 8, 5]
pop() -> 1    [3, 5, 8]        5 moved to the root, then sank one level
pop() -> 3    [5, 8]
pop() -> 5    [8]
pop() -> 8    []

build [9, 5, 8, 1, 4, 2, 7]  ->  [1, 4, 2, 5, 9, 8, 7]
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class MinHeap {
    vector<int> data;

    void siftUp(int i) {
        while (i > 0) {  // the root has no parent
            int parent = (i - 1) / 2;
            if (data[parent] <= data[i]) return;
            swap(data[parent], data[i]);
            i = parent;
        }
    }

    void siftDown(int i) {
        int n = size();
        while (true) {
            int smallest = i, left = 2 * i + 1, right = left + 1;
            if (left < n && data[left] < data[smallest]) smallest = left;
            if (right < n && data[right] < data[smallest]) smallest = right;
            if (smallest == i) return;
            swap(data[i], data[smallest]);
            i = smallest;
        }
    }

public:
    MinHeap() = default;

    explicit MinHeap(vector<int> values) : data(std::move(values)) {  // build-heap, O(n)
        for (int i = size() / 2 - 1; i >= 0; i--) siftDown(i);
    }

    int size() const { return (int)data.size(); }
    bool empty() const { return data.empty(); }
    const vector<int>& items() const { return data; }  // for tests

    void push(int value) {
        data.push_back(value);
        siftUp(size() - 1);
    }

    int top() const {
        if (empty()) throw runtime_error("the heap is empty");
        return data[0];
    }

    int pop() {
        int result = top();  // throws if empty
        data[0] = data.back();
        data.pop_back();
        siftDown(0);         // does nothing if the heap is now empty
        return result;
    }
};

int main() {
    MinHeap heap;
    heap.push(5);
    heap.push(3);
    heap.push(8);
    heap.push(1);
    assert((heap.items() == vector<int>{1, 3, 8, 5}));
    assert(heap.top() == 1 && heap.pop() == 1);
    assert((heap.items() == vector<int>{3, 5, 8}));
    assert(heap.pop() == 3 && (heap.items() == vector<int>{5, 8}));
    assert(heap.pop() == 5 && heap.pop() == 8 && heap.empty());

    bool threw = false;
    try { heap.pop(); } catch (const runtime_error&) { threw = true; }
    assert(threw);

    MinHeap built({9, 5, 8, 1, 4, 2, 7});
    assert((built.items() == vector<int>{1, 4, 2, 5, 9, 8, 7}));
    assert(MinHeap(vector<int>{}).empty());

    // Random operations, compared with std::multiset.
    mt19937 random(12345);
    MinHeap tested;
    multiset<int> model;
    for (int step = 0; step < 4000; step++) {
        if (model.empty() || random() % 5 < 3) {
            int value = (int)(random() % 50);  // small range, so many duplicates
            tested.push(value);
            model.insert(value);
        } else {
            assert(tested.pop() == *model.begin());
            model.erase(model.begin());  // erase one copy only
        }
        assert(tested.size() == (int)model.size());
        assert(is_heap(tested.items().begin(), tested.items().end(), greater<int>()));
        if (!model.empty()) assert(tested.top() == *model.begin());
    }
    cout << "All tests passed\n";
}
```

**Complexity:** `push` and `pop` are O(log n), because they follow one path of the tree. A `push` that grows the vector copies all items, so `push` is O(log n) amortized. `top`, `size` and `empty` are O(1). Building is O(n) ([P4](#p4-build-heap-in-on-classic-medium)). The heap uses O(n) space.

### P4. Build heap in O(n) (Classic, Medium)

**Problem:** Rearrange an array of n numbers into a min-heap, in place, in linear time.

**Example:** `[9, 5, 8, 1, 4, 2, 7]` becomes `[1, 4, 2, 5, 9, 8, 7]`.

**Pattern:** Data structure implementation

**How to recognize it:** All items are available **at the start**. Then you can do better than n separate pushes.

**Brute force:** Push the items one at a time. Each push may climb the whole height, so the worst case is O(n log n). Sorting also gives a valid min-heap, but costs O(n log n) too.

**Key idea:** Leaves are already heaps of size 1. Sift down each parent, **from the last parent back to the root**. Then both subtrees of a node are heaps before you handle it, which is exactly what sift down needs.

**Dry run:** n = 7, so the parents are indexes 2, 1 and 0.

| i | Value | Swaps | Array after |
|---|---|---|---|
| 2 | 8 | with 2 | `[9, 5, 2, 1, 4, 8, 7]` |
| 1 | 5 | with 1 | `[9, 1, 2, 5, 4, 8, 7]` |
| 0 | 9 | with 1, then with 4 | `[1, 4, 2, 5, 9, 8, 7]` |

**Why it is O(n).** The **height** of a node is the number of steps down to the deepest leaf below it. A node of height h makes at most h swaps. Most nodes are low:

```text
15 items:   height 0    8 nodes    8 x 0 = 0
            height 1    4 nodes    4 x 1 = 4
            height 2    2 nodes    2 x 2 = 4
            height 3    1 node     1 x 3 = 3     at most 11 swaps
```

In general, about n/4 nodes have height 1, n/8 have height 2, n/16 have height 3, and so on. The total is `n/4 x 1 + n/8 x 2 + n/16 x 3 + ...`. Write it as rows: `(n/4 + n/8 + ...) + (n/8 + n/16 + ...) + ...`. That is `n/2 + n/4 + n/8 + ...`, which stays below n. So the whole build is O(n).

Pushing one by one is the opposite case. An item's cost is its **depth** (steps from the root), and most nodes are deep.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Both builders return the number of swaps, so that you can compare them.
long long siftDown(vector<int>& a, int i) {
    int n = a.size();
    long long swaps = 0;
    while (true) {
        int smallest = i;
        for (int child = 2 * i + 1; child <= 2 * i + 2 && child < n; child++)
            if (a[child] < a[smallest]) smallest = child;
        if (smallest == i) return swaps;
        swap(a[i], a[smallest]);
        i = smallest;
        swaps++;
    }
}

long long buildMinHeap(vector<int>& a) {
    long long swaps = 0;
    for (int i = (int)a.size() / 2 - 1; i >= 0; i--) swaps += siftDown(a, i);
    return swaps;
}

long long buildByPushing(vector<int>& a) {
    long long swaps = 0;
    for (int last = 1; last < (int)a.size(); last++)
        for (int i = last; i > 0 && a[i] < a[(i - 1) / 2]; i = (i - 1) / 2, swaps++)
            swap(a[i], a[(i - 1) / 2]);
    return swaps;
}

int main() {
    vector<int> a = {9, 5, 8, 1, 4, 2, 7};
    assert(buildMinHeap(a) == 4);
    assert((a == vector<int>{1, 4, 2, 5, 9, 8, 7}));

    vector<int> empty, one = {3};
    assert(buildMinHeap(empty) == 0 && buildMinHeap(one) == 0);

    // Falling input is the worst case for pushing: every item climbs to the root.
    for (auto [n, buildSwaps, pushSwaps] : {tuple{15, 11, 34}, tuple{1023, 1013, 8194}}) {
        vector<int> falling(n);
        for (int i = 0; i < n; i++) falling[i] = n - i;
        vector<int> copy = falling;
        assert(buildMinHeap(falling) == buildSwaps);
        assert(buildByPushing(copy) == pushSwaps);
        assert(is_heap(falling.begin(), falling.end(), greater<int>()));
        assert(is_heap(copy.begin(), copy.end(), greater<int>()));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** `buildMinHeap` takes O(n) time by the sum above, and O(1) extra space. `buildByPushing` takes O(n log n) time in the worst case.

**Edge cases:** an empty array and one item, where `n/2 - 1` is -1 and the loop does not run. This needs a signed `int`.

### P5. Merge two binary heaps (Classic, Medium)

**Problem:** Given two min-heaps as arrays, return one min-heap with all their items.

**Example:** `[1, 5, 3]` and `[2, 4]` give, for instance, `[1, 2, 3, 5, 4]`.

**Pattern:** Data structure implementation

**How to recognize it:** Both inputs are already heaps, and the answer must be **one** heap with all the items. Writing one array after the other is not enough, because the items of the second array get new parents.

**Brute force:** Push the m items of the second heap into the first: O(m log(n + m)). This is not always worse. It wins when m is tiny compared with n.

**Key idea:** Join the arrays and run build-heap on the result. For the example, joining gives `[1, 5, 3, 2, 4]`, which is **not** a heap (2 is below 5). Build-heap swaps 5 with 2 and gives `[1, 2, 3, 5, 4]`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<int> mergeMinHeaps(const vector<int>& a, const vector<int>& b) {
    vector<int> result = a;
    result.insert(result.end(), b.begin(), b.end());
    make_heap(result.begin(), result.end(), greater<int>());  // build-heap, linear
    return result;
}

void check(const vector<int>& a, const vector<int>& b, const vector<int>& sortedAnswer) {
    vector<int> merged = mergeMinHeaps(a, b);
    assert(is_heap(merged.begin(), merged.end(), greater<int>()));
    sort(merged.begin(), merged.end());
    assert(merged == sortedAnswer);  // no item lost or invented
}

int main() {
    check({1, 5, 3}, {2, 4}, {1, 2, 3, 4, 5});
    check({}, {}, {});
    check({}, {7, 9}, {7, 9});
    check({10, 20, 30}, {1, 2, 3}, {1, 2, 3, 10, 20, 30});  // the second root must win
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + m) time: copy both arrays, then a linear build. O(n + m) space for the result.

**Follow-up:** "What if merging happens all the time?" Use a heap that is built for it, such as a leftist or pairing heap, which join by changing links. See [Advanced heaps](12-advanced-heaps.md).

### P6. Heap sort (Classic, Medium)

**Problem:** Sort an array in increasing order, in place, in O(n log n) time even in the worst case.

**Example:** `[4, 10, 3, 5, 1]` becomes `[1, 3, 4, 5, 10]`.

**Pattern:** Sorting, Data structure implementation

**How to recognize it:** "Worst case O(n log n)" together with "O(1) extra space". Quick sort fails the first, and merge sort on an array usually fails the second.

**Brute force:** Selection sort finds the largest remaining item by scanning, n times: O(n^2). Heap sort is the same plan with a fast way to find the largest.

**Key idea:** Build a **max-heap**. Its root is the largest item, so swap it with the last slot, where it belongs. The heap is now one shorter. Sift the new root down and repeat.

**Dry run:** the part after `|` is finished.

| Step | Swap | After sift down |
|---|---|---|
| build the max-heap | | `[10, 5, 3, 4, 1]` |
| 1 | 10 and 1 | `[5, 4, 3, 1 \| 10]` |
| 2 | 5 and 1 | `[4, 1, 3 \| 5, 10]` |
| 3 | 4 and 3 | `[3, 1 \| 4, 5, 10]` |
| 4 | 3 and 1 | `[1 \| 3, 4, 5, 10]` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Max-heap rule, inside the first `size` slots of the array only.
void siftDown(vector<int>& a, int i, int size) {
    while (true) {
        int largest = i;
        for (int child = 2 * i + 1; child <= 2 * i + 2 && child < size; child++)
            if (a[child] > a[largest]) largest = child;
        if (largest == i) return;
        swap(a[i], a[largest]);
        i = largest;
    }
}

void heapSort(vector<int>& a) {
    int n = a.size();
    for (int i = n / 2 - 1; i >= 0; i--) siftDown(a, i, n);
    for (int end = n - 1; end > 0; end--) {
        swap(a[0], a[end]);  // the largest remaining item reaches its final place
        siftDown(a, 0, end); // slots from `end` on are no longer part of the heap
    }
}

int main() {
    vector<int> a = {4, 10, 3, 5, 1};
    heapSort(a);
    assert((a == vector<int>{1, 3, 4, 5, 10}));
    vector<int> empty, equal = {2, 2, 2}, extremes = {INT_MAX, 0, INT_MIN, 0};
    heapSort(empty);
    heapSort(equal);
    heapSort(extremes);
    assert(empty.empty() && (equal == vector<int>{2, 2, 2}));
    assert((extremes == vector<int>{INT_MIN, 0, 0, INT_MAX}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time in the worst case: O(n) to build, then n - 1 sift downs of O(log n). O(1) extra space, because the loops use no recursion and no second array.

**Follow-up:** "Is it stable?" (A **stable** sort keeps equal keys in their old order.) No. Take two items `1a` and `1b` with the same key 1. `[1a, 1b]` is already a max-heap, and the first swap gives `[1b, 1a]`. The library version is `make_heap` followed by `sort_heap`.

### P7. Maximal Score After Applying K Operations ([LeetCode 2530](https://leetcode.com/problems/maximal-score-after-applying-k-operations/), Medium)

**Problem:** Do exactly k operations. Each one picks a number, adds it to your score, and replaces it with one third of it, rounded up. Return the largest possible score.

**Example:** `nums = [1, 10, 3, 3, 3]`, `k = 3` gives `17`, from taking 10, then 4, then 3.

**Pattern:** Heap simulation, Greedy

**How to recognize it:** k separate operations, each on one item, and you want the **maximum** total. The item comes back **changed**. n and k reach 100,000, so scanning each time is too slow.

**Brute force:** Scan for the largest value each time: O(nk), up to 10^10 steps. Trying every sequence of choices is far worse, about n^k.

**Key idea:** Always take the current largest. **Why this greedy choice is safe:** each position offers a chain of values, such as 10, 4, 2, 1, 1, and the chain never rises. You may only take a chain from its front. So your score is the sum of k offered values, and it cannot beat the sum of the k largest of all of them. Taking the current maximum each time collects exactly those k largest.

**Dry run:**

| Operation | Heap contents | Take | Push back | Score |
|---|---|---|---|---|
| 1 | 10, 3, 3, 3, 1 | 10 | 4 | 10 |
| 2 | 4, 3, 3, 3, 1 | 4 | 2 | 14 |
| 3 | 3, 3, 3, 2, 1 | 3 | 1 | 17 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    long long maxKelements(vector<int>& nums, int k) {
        priority_queue<int> heap(nums.begin(), nums.end());
        long long score = 0;  // k values of up to 1e9 each
        while (k-- > 0) {
            int value = heap.top();
            heap.pop();
            score += value;
            heap.push((value + 2) / 3);  // rounds up, with integers only
        }
        return score;
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 10, 3, 3, 3}, tens = {10, 10, 10, 10, 10};
    assert(solution.maxKelements(a, 3) == 17);
    assert(solution.maxKelements(tens, 5) == 50);
    vector<int> one = {1};
    assert(solution.maxKelements(one, 5) == 5);  // 1 stays 1
    vector<int> big(3, 1000000000);
    assert(solution.maxKelements(big, 3) == 3000000000LL);
    vector<int> again = {100, 20};
    assert(solution.maxKelements(again, 3) == 154);  // 100, 34, 20
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + k log n) time: a linear build and k rounds. O(n) space for the heap.

**Edge cases:** k larger than n; a score above the `int` range.

**Follow-up:** "Use no extra memory." Call `make_heap` on `nums` itself, then `pop_heap` and `push_heap` in the loop.

### P8. Seat Reservation Manager ([LeetCode 1845](https://leetcode.com/problems/seat-reservation-manager/), Medium)

**Problem:** Seats are numbered 1 to n, all free at the start. `reserve()` takes and returns the smallest free seat. `unreserve(x)` frees seat x. Every call is valid.

**Example:** with n = 5: reserve gives 1, then 2. After `unreserve(2)`, reserve gives 2 again, then 3.

**Pattern:** Design: data structure, Heap simulation

**How to recognize it:** "**Smallest** free number" asked many times, while numbers keep returning. That is a min-heap of free items. A queue fails, because it would give back the seat that returned first, not the smallest.

**Brute force:** A boolean array, scanned from seat 1. That is O(n) for each `reserve`. LeetCode allows n = 100,000 and 100,000 calls, so the total can reach billions of steps.

**Key idea:** You could put all n seats into the heap. Better: seats that were never used form the block `nextFresh, nextFresh + 1, ..., n`, so one counter describes them. Only **returned** seats go into the heap. Each of them is below `nextFresh`, so the heap, if not empty, holds the answer.

**Dry run:** n = 5.

| Call | Returns | nextFresh after | Heap of returned seats |
|---|---|---|---|
| reserve | 1 | 2 | empty |
| reserve | 2 | 3 | empty |
| unreserve(2) | | 3 | 2 |
| reserve | 2 | 3 | empty |
| reserve | 3 | 4 | empty |
| reserve | 4 | 5 | empty |
| reserve | 5 | 6 | empty |
| unreserve(5) | | 6 | 5 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class SeatManager {
    int nextFresh = 1;  // every seat from here up has never been used
    priority_queue<int, vector<int>, greater<int>> returned;

public:
    SeatManager(int /* n: calls are always valid, so it is not needed */) {}

    int reserve() {
        if (returned.empty()) return nextFresh++;
        int seat = returned.top();  // smaller than every fresh seat
        returned.pop();
        return seat;
    }

    void unreserve(int seatNumber) { returned.push(seatNumber); }
};

int main() {
    SeatManager manager(5);
    assert(manager.reserve() == 1 && manager.reserve() == 2);
    manager.unreserve(2);
    assert(manager.reserve() == 2);
    assert(manager.reserve() == 3);
    assert(manager.reserve() == 4);
    assert(manager.reserve() == 5);
    manager.unreserve(5);
    assert(manager.reserve() == 5);

    SeatManager tiny(1);
    assert(tiny.reserve() == 1);
    tiny.unreserve(1);
    assert(tiny.reserve() == 1);

    SeatManager mixed(6);
    for (int seat = 1; seat <= 4; seat++) assert(mixed.reserve() == seat);
    mixed.unreserve(3);
    mixed.unreserve(1);  // returned after 3, but must come out first
    assert(mixed.reserve() == 1 && mixed.reserve() == 3 && mixed.reserve() == 5);
    cout << "All tests passed\n";
}
```

**Complexity:** the constructor is O(1). `reserve` is O(log n) in the worst case. `unreserve` is O(log n) amortized, because the vector inside the heap sometimes grows and copies its items. The heap holds at most n seats, so O(n) space.

**Follow-up:** "What if `unreserve` may be called on a free seat?" Then the same seat could be handed out twice. Keep a `taken` array (one flag for each seat) and ignore the call if the seat is not taken. Replacing the heap with a `std::set` is not enough by itself: it drops a second copy, but you must also ignore every seat from `nextFresh` up.

### P9. Indexed priority queue with decrease-key (Classic, Hard)

**Problem:** Keep items with ids `0 .. n - 1`, each with a priority called its key. Support insert, read and remove the smallest, change the key of any id, and erase any id, each change in O(log n).

**Example:** insert id 0 with key 50 and id 1 with key 30, then lower the key of id 0 to 10. The top is now id 0.

**Pattern:** Data structure implementation

**How to recognize it:** The task changes or cancels an item that is **already waiting**, and finds it by id: "update the priority of task 7", "remove this order". Dijkstra with one entry for each node is the textbook case.

**Brute force:** Search the heap array for the id, then repair. The search is O(n).

**Key idea:** Store **ids** in the heap, and keep a second array `pos`, where `pos[id]` is the id's place in the heap (-1 if absent). Every swap updates both. Then you can jump to any id in O(1) and repair from there. A smaller key sifts up, and a larger key sifts down.

**Dry run:** `id:key` pairs in heap order after each call.

```text
insert(0, 50)         [0:50]
insert(1, 30)         [1:30, 0:50]
insert(2, 40)         [1:30, 0:50, 2:40]
insert(3, 20)         [3:20, 1:30, 2:40, 0:50]
decreaseKey(2, 10)    [2:10, 1:30, 3:20, 0:50]
pop() -> 2            [3:20, 1:30, 0:50]
changeKey(3, 60)      [1:30, 3:60, 0:50]
erase(1)              [0:50, 3:60]
```

Right after `decreaseKey(2, 10)` the arrays are:

```text
heap (position -> id)   [2, 1, 3, 0]
pos  (id -> position)   [3, 1, 0, 2]
key  (id -> key)        [50, 30, 10, 20]
```

**Erase in the middle:** swap the item with the last one and drop it. The item that moved into the gap came from another branch, so it may need to go **up or down**.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class IndexedMinHeap {
    vector<int> heap;     // position -> id
    vector<int> pos;      // id -> position, -1 if absent
    vector<long long> key;

    // Equal keys are ordered by id, so the top is always predictable.
    bool before(int i, int j) const {
        return make_pair(key[heap[i]], heap[i]) < make_pair(key[heap[j]], heap[j]);
    }
    void swapAt(int i, int j) {
        swap(heap[i], heap[j]);
        pos[heap[i]] = i;
        pos[heap[j]] = j;
    }
    void siftUp(int i) {
        for (; i > 0 && before(i, (i - 1) / 2); i = (i - 1) / 2) swapAt(i, (i - 1) / 2);
    }
    void siftDown(int i) {
        while (true) {
            int best = i;
            for (int child = 2 * i + 1; child <= 2 * i + 2 && child < size(); child++)
                if (before(child, best)) best = child;
            if (best == i) return;
            swapAt(i, best);
            i = best;
        }
    }
    void repair(int i) {  // at most one of the two calls moves anything useful
        siftUp(i);
        siftDown(i);
    }
    static void require(bool condition) {
        if (!condition) throw runtime_error("invalid heap operation");
    }

public:
    explicit IndexedMinHeap(int capacity) : pos(capacity, -1), key(capacity, 0) {}

    int size() const { return (int)heap.size(); }
    bool empty() const { return heap.empty(); }
    bool contains(int id) const { return pos[id] != -1; }  // 0 <= id < capacity
    long long keyOf(int id) const { require(contains(id)); return key[id]; }
    int topId() const { require(!empty()); return heap[0]; }

    void insert(int id, long long value) {
        require(!contains(id));
        key[id] = value;
        pos[id] = size();
        heap.push_back(id);
        siftUp(pos[id]);
    }
    void changeKey(int id, long long value) {
        require(contains(id));
        key[id] = value;
        repair(pos[id]);
    }
    void decreaseKey(int id, long long value) {
        require(contains(id) && value <= key[id]);
        key[id] = value;
        siftUp(pos[id]);
    }
    void erase(int id) {
        require(contains(id));
        int i = pos[id];
        swapAt(i, size() - 1);
        heap.pop_back();
        pos[id] = -1;
        if (i < size()) repair(i);  // nothing to repair if id was last
    }
    int pop() {  // removes and returns the id with the smallest key
        int id = topId();
        erase(id);
        return id;
    }

    vector<pair<int, long long>> snapshot() const {  // for tests
        vector<pair<int, long long>> result;
        for (int id : heap) result.push_back({id, key[id]});
        return result;
    }
    bool valid() const {
        for (int i = 0; i < size(); i++)
            if (pos[heap[i]] != i || (i > 0 && before(i, (i - 1) / 2))) return false;
        return count(pos.begin(), pos.end(), -1) == (int)pos.size() - size();
    }
};

int main() {
    using State = vector<pair<int, long long>>;
    IndexedMinHeap h(4);
    h.insert(0, 50);
    h.insert(1, 30);
    h.insert(2, 40);
    h.insert(3, 20);
    assert((h.snapshot() == State{{3, 20}, {1, 30}, {2, 40}, {0, 50}}));
    h.decreaseKey(2, 10);
    assert((h.snapshot() == State{{2, 10}, {1, 30}, {3, 20}, {0, 50}}));
    assert(h.pop() == 2 && !h.contains(2));
    assert((h.snapshot() == State{{3, 20}, {1, 30}, {0, 50}}));
    h.changeKey(3, 60);
    assert((h.snapshot() == State{{1, 30}, {3, 60}, {0, 50}}));
    h.erase(1);
    assert((h.snapshot() == State{{0, 50}, {3, 60}}));
    assert(h.pop() == 0 && h.pop() == 3 && h.empty());

    // The item that fills the gap must move UP here.
    IndexedMinHeap gap(7);
    int keys[] = {1, 10, 2, 11, 12, 3, 4};
    for (int id = 0; id < 7; id++) gap.insert(id, keys[id]);
    gap.erase(3);
    assert((gap.snapshot() == State{{0, 1}, {6, 4}, {2, 2}, {1, 10}, {4, 12}, {5, 3}}));
    assert(gap.valid() && gap.size() == 6);

    // Random operations, compared with a set of (key, id) pairs.
    const int n = 20;
    mt19937 random(2024);
    IndexedMinHeap tested(n);
    set<pair<long long, int>> model;
    vector<long long> current(n);
    for (int step = 0; step < 20000; step++) {
        int id = random() % n, action = random() % 4;
        long long value = random() % 40;  // many equal keys
        if (!tested.contains(id)) {
            tested.insert(id, value);
        } else {
            model.erase({current[id], id});
            if (action == 0) {
                tested.erase(id);
            } else if (action == 1) {
                value = current[id] - value;
                tested.decreaseKey(id, value);
            } else {
                tested.changeKey(id, value);
            }
        }
        if (tested.contains(id)) {
            current[id] = value;
            model.insert({value, id});
            assert(tested.keyOf(id) == value);
        }
        if (!model.empty() && random() % 4 == 0) {
            assert(tested.pop() == model.begin()->second);
            model.erase(model.begin());
        }
        assert(tested.valid() && tested.size() == (int)model.size());
        if (!model.empty()) assert(tested.topId() == model.begin()->second);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** `insert`, `changeKey`, `decreaseKey`, `erase` and `pop` are O(log n), one path each (`insert` is amortized, because the vector may grow). `contains`, `keyOf` and `topId` are O(1). O(n) space for the three arrays.

**Edge cases:** erasing the last position; erasing the only item; a gap filler that must move up. In the keys `[1, 10, 2, 11, 12, 3, 4]`, erasing 11 puts 4 under 10, so 4 must climb.

**Follow-up:** "What if the ids are strings or very large numbers?" Replace the `pos` array with a hash map from id to position. Each lookup is then O(1) on average.

## Common pitfalls

1. **Forgetting that `priority_queue` is a max-heap.** For the smallest first, write `priority_queue<int, vector<int>, greater<int>>`. A custom comparator that returns `a < b` also gives the **largest** on top.
2. **Calling `top()` or `pop()` on an empty heap.** It is undefined behavior. Write `while (!heap.empty())`.
3. **Swapping with the wrong child.** In `[5, 3, 2]`, swapping 5 with the first smaller child gives `[3, 5, 2]`, and 2 is below 3. Always pick the **smaller** child.
4. **Building from the front with sift down.** On `[4, 3, 2, 1]` a loop from index 0 upward ends with `[2, 1, 4, 3]`, which is broken. Go from `n/2 - 1` down to 0.
5. **Unsigned index math.** `heap.size() / 2 - 1` on an empty vector is a huge number, because `size()` is unsigned. Cast to `int` first.
6. **Only sifting down after erasing from the middle.** The item that fills the gap can be smaller than its new parent. Try both directions.
7. **Keeping a reference to the top.** `const auto& t = heap.top(); heap.pop();` leaves `t` pointing at changed data. Copy the value.

## Practice list

- [ ] [Last Stone Weight](https://leetcode.com/problems/last-stone-weight/) (LeetCode 1046, Easy): pop two, push the difference.
- [ ] [Sort an Array](https://leetcode.com/problems/sort-an-array/) (LeetCode 912, Medium): write heap sort from memory.
- [ ] [Smallest Number in Infinite Set](https://leetcode.com/problems/smallest-number-in-infinite-set/) (LeetCode 2336, Medium): P8, but ignore `addBack` for a number that is already in the set.
- [ ] [Search a 2D Matrix II](https://leetcode.com/problems/search-a-2d-matrix-ii/) (LeetCode 240, Medium): start at the top right corner of the tableau-like grid.
- [ ] [The Number of the Smallest Unoccupied Chair](https://leetcode.com/problems/the-number-of-the-smallest-unoccupied-chair/) (LeetCode 1942, Medium): sort by arrival, one heap for free chairs, one for leaving times.
- [ ] [Process Tasks Using Servers](https://leetcode.com/problems/process-tasks-using-servers/) (LeetCode 1882, Medium): a heap of free servers and a heap of busy ones.
- [ ] [Construct Target Array With Multiple Sums](https://leetcode.com/problems/construct-target-array-with-multiple-sums/) (LeetCode 1354, Hard): work backward from the largest value, using a remainder.
- [ ] [Minimize Deviation in Array](https://leetcode.com/problems/minimize-deviation-in-array/) (LeetCode 1675, Hard): double the odd numbers first, then halve the maximum while it is even.

## Interview questions

<details>
<summary><strong>Q1. Why is building a heap O(n), when n pushes can cost O(n log n)?</strong></summary>

Build-heap sifts down, so a node pays for its height, and half the nodes are leaves that pay nothing. The heights add up to less than n. Pushing sifts up, so a node pays for its depth, and most nodes are near the bottom.

</details>

<details>
<summary><strong>Q2. When would you use <code>std::set</code> instead of a priority queue?</strong></summary>

When I need to remove or update an arbitrary value, read both the minimum and the maximum, or find the next larger key. A set does all of these in O(log n). A heap is smaller and usually faster, because it is one flat array, but it only knows its top. A set also drops duplicates, so for repeated values I use `multiset`.

</details>

<details>
<summary><strong>Q3. <code>std::priority_queue</code> has no decrease-key. What do you do in Dijkstra?</strong></summary>

I push a new pair with the shorter distance and leave the old one inside. When a pair comes out with a distance larger than the best known one, I skip it. The heap can hold one entry for each edge, so the time is still O(E log V) on a graph without repeated edges. An indexed heap keeps at most V entries but needs more code.

</details>

<details>
<summary><strong>Q4. How do you get the k smallest items of a min-heap without changing it?</strong></summary>

I keep a second min-heap of candidates, as pairs of value and index, starting with the root. k times, I pop the smallest candidate and push its two children. The next smallest item is always a child of one already taken. That is O(k log k), which does not depend on n.

</details>

<details>
<summary><strong>Q5. Heap sort is O(n log n) in the worst case with O(1) space. Why is quick sort more common?</strong></summary>

Heap sort jumps between far apart indexes, so it uses the memory cache badly and is usually slower on real data. It is also not stable. It is still useful as a safety net: introsort, a common way to implement `std::sort`, starts as quick sort and switches to heap sort when the recursion gets too deep.

</details>
