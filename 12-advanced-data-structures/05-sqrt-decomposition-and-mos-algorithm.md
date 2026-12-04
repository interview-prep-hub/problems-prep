# Sqrt Decomposition and Mo's Algorithm

> **Level:** Expert · **Priority:** T3 · **Time:** 180 min · **Read first:** [Prefix sums](../05-core-patterns/06-prefix-sums.md), [Offline query processing](../05-core-patterns/20-offline-query-processing.md) · **Next:** [Persistent data structures](06-persistent-data-structures.md)

**Sqrt** means square root. This chapter shows three ways to turn about n steps of work into about sqrt(n) steps: cutting an array into blocks, answering range questions in a clever order (Mo's algorithm), and treating big and small items differently.

## Quick revision

- **Sqrt decomposition:** cut the array into blocks of about sqrt(n) elements. Keep a summary of each block, such as its sum.
- A **query** is one question. A query on `[l, r]` reads a partly covered block element by element, and a whole block from its summary.
- Index `i` is in block `i / B`. The last block may be shorter than `B`.
- Range sum with blocks: O(n) build, O(1) point update, O(sqrt n) query, O(sqrt n) range add with a **pending** value per block.
- Choose `B` so that "work inside a block" and "work over all blocks" are about equal.
- **Mo's algorithm** answers range queries **offline** (all queries are known first). It keeps one window and moves its two ends one step at a time.
- You need cheap `add(i)` and `remove(i)`. You never need to merge two summaries.
- Sort the queries by `(l / B, r)`. Reverse the order of `r` in odd blocks.
- **Expand the window first, then shrink it.**
- With `B = max(1, n / sqrt(q))` for `q` queries, the ends move O(n * sqrt(q) + n + q) times. Sorting adds O(q log q).
- **Mo with updates:** a third pointer for time. Block size about n^(2/3). About O(n^(5/3)) when there are about n queries and n updates.
- **Heavy and light:** if all item sizes add up to `S`, at most `S / B` items are bigger than `B`. Loop over small items. Precompute or maintain something for the few big ones.
- If two summaries merge cheaply, a [segment tree](01-segment-tree.md) is faster: O(log n) instead of O(sqrt n).

## How to recognize it

Ask these questions for **Mo's algorithm**. If all four answers are yes, use it.

1. Are there many questions about **ranges** `[l, r]` of a fixed array?
2. Are **all questions given up front**?
3. If you know the answer state for a window, can you add or remove **one element at either end** cheaply?
4. Is it hard to build the answer for a range from the answers of two halves? ("How many distinct values" is like this.)

Use **blocks** when queries and updates arrive one at a time and a block can keep a useful summary. Use **heavy and light** when items have different sizes and the total size is limited.

| Words or shapes in the problem | What they tell you |
|---|---|
| "update `nums[i]`" and "sum of `nums[l..r]`", mixed | Blocks work. A [Fenwick tree](03-fenwick-tree.md) is faster |
| "count the values at most `x` in `[l, r]`", with updates | Blocks that each keep a sorted copy |
| "number of distinct values in `[l, r]`", all queries given | Mo's algorithm, or an offline Fenwick tree |
| "the most frequent value in `[l, r]`", "pairs of equal values in `[l, r]`" | Mo's algorithm with frequency counts |
| "a value that fills more than half of `[l, r]`" | Mo if offline. Heavy and light values if online (one query at a time) |
| "add `v` to every `k`-th element from `l`" | Split by step: small `k` and large `k` |
| a graph where some nodes have a huge number of neighbors | Split nodes by degree (number of neighbors) |
| `n` and `q` up to about `10^5`, and no O(log n) idea | `n * q` is `10^10`, too slow. `n * sqrt(n)` is about `3 * 10^7` |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Range sums, array never changes | [Prefix sums](../05-core-patterns/06-prefix-sums.md) | O(1) per query. |
| Range minimum or GCD, array never changes | [Sparse table](04-sparse-table-and-rmq.md) | O(1) or close to it after one build. |
| Sum, min or max with updates | [Segment tree](01-segment-tree.md), or [lazy propagation](02-segment-tree-lazy-propagation.md) for range updates | Two halves merge in O(1), so O(log n) is possible. |
| Distinct counts, offline, no updates, and speed matters | [Offline Fenwick tree](../05-core-patterns/20-offline-query-processing.md) | O(log n) per step instead of O(sqrt n). |
| The next query depends on the last answer | Blocks, or a [persistent structure](06-persistent-data-structures.md) | Mo must see all queries before it starts. |

## 1. The idea in plain English

You keep a diary of money spent, one line per day. Someone asks for the total from day 17 to day 230. Adding 214 lines is slow. So at the end of each month you write the month's total in the margin. Now you add the loose days of the first month, then whole monthly totals, then the loose days of the last month.

Months are **blocks**. The margin notes are **block summaries**. If one day's amount changes, you fix one line and one monthly total.

A tiny version with blocks of size 3:

```text
index     0  1  2 | 3  4  5 | 6  7
value     5  2  7 | 1  4  3 | 6  2
blockSum    14    |    8    |   8

sum(1, 7) = 2 + 7      (loose elements of block 0)
          + 8          (all of block 1)
          + 8          (all of block 2)
          = 25
```

## 2. The block array: every operation

For each block we store `blockSum`, its true sum. We also store `pending`: an amount that was added to the whole block but is not yet written into its elements. So the real value of element `i` is `value[i] + pending[i / B]`.

- `get(i)`: return `value[i] + pending[b]`, where `b = i / B`.
- `set(i, x)`: the sum of block `b` changes by `x - get(i)`. Store `x - pending[b]`, so that `get(i)` returns `x`.
- `add(l, r, d)`: for a whole block, add `d` to `pending` and `d * length` to `blockSum`. For a single element, add `d` to `value` and to `blockSum`.
- `sum(l, r)`: for a whole block, take `blockSum`. For a single element, take `get(i)`.

The state after every operation, with `n = 8` and `B = 3`:

```text
                 value                    blockSum      pending
build            [5,2,7 | 1,4,3  | 6,2]   [14, 8, 8]    [0,0,0]
sum(1, 7) -> 25  nothing changes
set(4, 10)       [5,2,7 | 1,10,3 | 6,2]   [14,14, 8]    [0,0,0]
add(2, 6, +5)    [5,2,12| 1,10,3 |11,2]   [19,29,13]    [0,5,0]
get(4) -> 15     = value 10 + pending 5
sum(0, 4) -> 40  = blockSum 19 + (1+5) + (10+5)
set(3, 0)        [5,2,12|-5,10,3 |11,2]   [19,23,13]    [0,5,0]

real array now   [5,2,12 | 0,15,8 | 11,2]
```

## 3. Block size and other summaries

A range touches at most two partly covered blocks, with fewer than `2B` elements in them, and at most `n / B + 1` whole blocks (a short last one included). So one query costs about `2B + n / B` steps at most. For `n = 100`:

| B | 2B | n / B | Total |
|---|---|---|---|
| 2 | 4 | 50 | 54 |
| 10 | 20 | 10 | 30 |
| 50 | 100 | 2 | 102 |

When `B` is about `sqrt(n)`, both parts are about `sqrt(n)`.

You can also move cost from one operation to the other:

| Design for range sum with point updates | Update | Query |
|---|---|---|
| Plain array | O(1) | O(n) |
| [Prefix sums](../05-core-patterns/06-prefix-sums.md) | O(n) | O(1) |
| Block sums | O(1) | O(sqrt n) |
| Prefix sums inside each block, plus prefix sums over the blocks | O(sqrt n) | O(1) |
| [Fenwick tree](03-fenwick-tree.md) | O(log n) | O(log n) |

Blocks work with other summaries too:

| Question | Each block keeps | Point update | Query |
|---|---|---|---|
| Range minimum | the minimum | O(B): rescan the block, because the old minimum may be gone | O(B + n / B) |
| Count of values `<= x` in `[l, r]` | a sorted copy | O(B): remove the old value and insert the new one | O(B + (n / B) log B): binary search each whole block |

In the last row, two sorted lists cannot be merged in O(1), so a segment tree has a harder time there.

## 4. Mo's algorithm

**Mo's algorithm** keeps the answer for one window `[l, r]`. To answer the next query, it moves `l` and `r` step by step to the new range. Each step adds or removes one element, so the **order of the queries** decides the cost.

Take `n = 8` and four queries. The window starts empty, as `l = 0, r = -1`. One query costs `|new l - old l| + |new r - old r|` steps.

```text
given order:   (0,1)  (6,7)  (1,2)  (5,6)
steps:           2  +  12  +  10  +   8    = 32

Mo's order:    (0,1)  (1,2)  (5,6)  (6,7)
steps:           2  +   2  +   8  +   2    = 14
```

### 4.1 The order

Cut the indices into blocks of size `B`. Sort the queries:

1. First by the block of `l`, which is `l / B`.
2. Inside the same block, by `r`: upwards in even blocks, downwards in odd blocks.

With `B = 3`, the four queries above have `l` blocks 0, 0, 1 and 2 in this order. The zigzag in rule 2 lets `r` walk back during an odd block, instead of jumping back first. It saves moves, but the big-O is the same without it.

### 4.2 The four loops

```cpp snippet
// Grow first. The new window then contains both the old range and the new one.
while (l > ql) add(--l);
while (r < qr) add(++r);
// Only now shrink, so that we never remove an element that is not inside.
while (l < ql) remove(l++);
while (r > qr) remove(r--);
answer[index] = distinct;  // index is the position of this query in the input
```

### 4.3 Why the order works, and the cost

Count the moves of each end separately, for `n` elements and `q` queries.

**Left end.**
- Two queries in a row from the same block have left ends less than `B` apart. Over all queries that is at most `q * B` moves.
- A jump from one block to a later one costs at most the gap between the blocks plus one more block. The blocks only go forward, so all jumps together cost at most about `2n`.

**Right end.**
- Inside one block, `r` moves in one direction only. So it travels at most `n`.
- Between two blocks it may travel at most `n` again.
- There are about `n / B` blocks, so `r` moves O(n * (n / B + 1)) times.

The total is O(q * B + n * n / B + n). The first two terms are equal when `B = n / sqrt(q)`. Then the total is O(n * sqrt(q) + n). If `B` would be less than 1, use 1, which adds O(q). When `q` is about `n`, this is the familiar `B = sqrt(n)` and about `n * sqrt(n)` moves.

Multiply the moves by the cost of one `add` or `remove`. Add O(q log q) for sorting.

### 4.4 What to keep in the window

| Question about `[l, r]` | State, and what `add` does |
|---|---|
| Number of distinct values | `count[v]`. If it rises from 0 to 1, `distinct++` |
| Pairs `i < j` with equal values | First `pairs += count[v]`, then `count[v]++` |
| Sum of `count[v]^2` | `total += 2 * count[v] + 1`, then `count[v]++` |
| Highest frequency | `count[v]` and `howMany[f]`, the number of values with frequency `f`. `best = max(best, count[v])`. On removal, if `howMany[best]` becomes 0, then `best--` |
| `k`-th smallest value | `count[v]`, plus block sums over the value range: O(1) add, O(sqrt) query |

`remove` does the same steps backwards. Use `long long` for pair counts and squares. The values `v` must be small array indices, so [compress](../05-core-patterns/21-transform-the-input.md) large values first. (Compressing means replacing each value by its rank: 0 for the smallest, 1 for the next.)

A plain maximum is awkward: after a removal, one number cannot tell you the next largest. Use a `multiset` (one more log factor).

## 5. Mo's algorithm with updates: the idea

Now some operations change one element. Add a third pointer, `t`: the number of updates that are applied. Each query remembers how many updates came before it.

```text
nums = [1, 2, 1]
input:       distinct(0, 2)     set index 1 to 1     distinct(0, 2)
queries:     (l=0, r=2, t=0)                         (l=0, r=2, t=1)
answers:     2, from {1, 2}                          1, from {1}
```

Going from the first query to the second moves only `t`. Time can move forward (apply an update) or backward (undo it). If the changed position is inside the window, remove the old value and add the new one.

```cpp compile
struct Update { int position, value; };  // value is what the next crossing writes
// Values index count, so compress update values too.

// Moves time across one update. The same call applies it and, later, undoes it.
void cross(Update& u, vector<int>& nums, int l, int r, vector<int>& count, int& distinct) {
    int& current = nums[u.position];
    if (l <= u.position && u.position <= r) {  // only then does the window see the change
        if (--count[current] == 0) distinct--;
        if (count[u.value]++ == 0) distinct++;
    }
    swap(current, u.value);  // u now holds the value we need to go back
}
// To reach time qt:  while (t < qt) cross(updates[t++], ...);
//                    while (t > qt) cross(updates[--t], ...);
```

Sort by `(l / B, r / B, t)`. With `n` elements, `q` queries and `u` updates:

| Pointer | Total moves |
|---|---|
| `l` | O(q * B + n) |
| `r` | O(q * B + n * n / B) |
| `t` | O(u * (n / B)^2): there are `(n / B)^2` pairs of blocks, and inside one pair time only moves forward |

When `n`, `q` and `u` are about equal, `B = n^(2/3)` balances the large terms. The total is O(n^(5/3)). This is rare in interviews.

## 6. The heavy and light trick

Some items are big and some are small. If all sizes add up to `S`, then **fewer than `S / B` items can be bigger than `B`**. So:

- **Light** item (size `<= B`): just loop over it. That costs at most `B`.
- **Heavy** item (size `> B`): there are few of them. You can afford to store something for each one, or to loop over all of them.

`B = sqrt(S)` makes both costs about `sqrt(S)`.

**Example.** Each node of a graph has a value. Support `set(u, x)` and `query(u)`, the sum of the values of the neighbors of `u`. Adding up on each query is slow for a node with a huge degree. Keeping every sum ready makes `set` slow for that node.

The fix: keep a ready sum **only for heavy nodes**. When a value changes, update only its heavy neighbors.

```text
edges: 0-1 0-2 0-3 0-4 0-5 1-2        values: node i holds i
degrees: node 0 has 5, nodes 1 and 2 have 2, nodes 3, 4, 5 have 1
S = 12 (sum of degrees), B = 3, so only node 0 is heavy. Its ready sum is 15.

set(3, 10)   value of node 3 rises by 7. Its heavy neighbor is 0: ready sum 22
query(0)     heavy: return 22
query(1)     light: loop over neighbors 0 and 2: 0 + 2 = 2
```

The graph must have no self loops and no repeated edges.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class NeighborSums {
    vector<vector<int>> adjacent, heavyAdjacent;
    vector<long long> value, ready;  // ready[u] is used only when u is heavy
    vector<bool> heavy;

public:
    NeighborSums(const vector<int>& start, const vector<pair<int, int>>& edges)
        : adjacent(start.size()), heavyAdjacent(start.size()), value(start.begin(), start.end()),
          ready(start.size(), 0), heavy(start.size(), false) {
        for (auto [a, b] : edges) {
            adjacent[a].push_back(b);
            adjacent[b].push_back(a);
        }
        int limit = (int)sqrt(2.0 * edges.size());
        for (int u = 0; u < (int)start.size(); u++) heavy[u] = (int)adjacent[u].size() > limit;
        for (int u = 0; u < (int)start.size(); u++)
            for (int v : adjacent[u])
                if (heavy[v]) {
                    heavyAdjacent[u].push_back(v);
                    ready[v] += value[u];
                }
    }
    void set(int u, long long x) {
        for (int h : heavyAdjacent[u]) ready[h] += x - value[u];  // few heavy nodes exist
        value[u] = x;
    }
    long long query(int u) const {
        if (heavy[u]) return ready[u];
        long long total = 0;
        for (int v : adjacent[u]) total += value[v];  // a light node has few neighbors
        return total;
    }
};

int main() {
    NeighborSums graph({0, 1, 2, 3, 4, 5}, {{0, 1}, {0, 2}, {0, 3}, {0, 4}, {0, 5}, {1, 2}});
    assert(graph.query(0) == 15 && graph.query(1) == 2);
    graph.set(3, 10);
    assert(graph.query(0) == 22 && graph.query(3) == 0);
    graph.set(0, 100);  // heavy node changes
    assert(graph.query(1) == 102 && graph.query(0) == 22);

    NeighborSums lonely({7}, {});  // no edges
    assert(lonely.query(0) == 0);
    cout << "All tests passed\n";
}
```

`set` costs O(sqrt m) and `query` costs O(sqrt m), where `m` is the number of edges. Building costs O(n + m), and so does the space.

Other shapes of the same idea:

| Problem | Cheap case: do it directly | Costly case: few exist, so prepare |
|---|---|---|
| Value that fills more than half of `[l, r]` | Range of at most `2B` elements: count it | Longer range: the answer occurs more than `B` times in the array. Fewer than `n / B` values do. Count each in `[l, r]` by binary search on its positions |
| "Add `v` to every `k`-th index from `l` to `r`", all updates first | Step `k > B`: at most about `n / B` writes | Steps `k <= B`: only `B` different steps. Keep a [difference array](../05-core-patterns/07-difference-array-and-sweep-line.md) for each step and apply it once |
| Count triangles in a graph | Point each edge from the lower degree to the higher degree (ties: lower index first) | Then every node has at most about `sqrt(2m)` outgoing edges, so checking all two-edge paths is O(n + m sqrt m) |

## 7. Solved problems

### P1. Range sum with sqrt decomposition (Classic, Medium)

**Problem:** Build a structure over an array of `n` integers that can read or set one element, add `d` to every element of `[l, r]`, and return the sum of `[l, r]`. Indices are valid and `l <= r`. All sums fit in `long long`.

**Example:** For `[5,2,7,1,4,3,6,2]`, `sum(1, 7)` is `25`. After `set(4, 10)` and `add(2, 6, 5)`, `sum(0, 4)` is `40`.

**Pattern:** Sqrt decomposition

**How to recognize it:** Changes and range questions arrive mixed, one at a time. Prefix sums would need O(n) work after a change.

**Brute force:** A plain array. `set` is O(1), but each range `add` or `sum` is O(n), so `q` operations cost O(n * q).

**Key idea:** Walk through `[l, r]`. If you stand at the start of a block and the whole block fits, handle it in one step and jump over it. Otherwise handle one element. Both `add` and `sum` use this same walk.

**Dry run:** `add(2, 6, 5)`, after `set(4, 10)`, with `B = 3`.

| i | Block | At the start and fits? | Change | Block sum |
|---|---|---|---|---|
| 2 | 0 | no, not the start | element 2: 7 to 12 | 14 to 19 |
| 3 | 1 | yes, indices 3 to 5 | pending: 0 to 5 | 14 to 29 |
| 6 | 2 | no, the block ends at 7 | element 6: 6 to 11 | 8 to 13 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class BlockArray {
    int n, size;
    vector<long long> value;     // element i really is value[i] + pending[i / size]
    vector<long long> blockSum;  // true sum of each block, pending included
    vector<long long> pending;   // added to a whole block, not written into value

    // Covers [l, r] with whole blocks where possible, and single elements elsewhere.
    template <class Whole, class Single>
    void walk(int l, int r, Whole whole, Single single) const {
        for (int i = l; i <= r;) {
            int b = i / size;
            int last = min(n, (b + 1) * size) - 1;  // the last block may be short
            if (i == b * size && last <= r) {
                whole(b, last - i + 1);
                i = last + 1;
            } else {
                single(i, b);
                i++;
            }
        }
    }

public:
    explicit BlockArray(const vector<int>& start)
        : n(start.size()), size(max(1, (int)ceil(sqrt((double)n)))), value(start.begin(), start.end()),
          blockSum((n + size - 1) / size, 0), pending(blockSum.size(), 0) {
        for (int i = 0; i < n; i++) blockSum[i / size] += start[i];
    }
    long long get(int i) const { return value[i] + pending[i / size]; }
    void set(int i, long long x) {
        blockSum[i / size] += x - get(i);
        value[i] = x - pending[i / size];  // so that get(i) gives exactly x
    }
    void add(int l, int r, long long d) {
        walk(l, r,
             [&](int b, int length) { pending[b] += d; blockSum[b] += d * length; },
             [&](int i, int b) { value[i] += d; blockSum[b] += d; });
    }
    long long sum(int l, int r) const {
        long long total = 0;
        walk(l, r,
             [&](int b, int) { total += blockSum[b]; },
             [&](int i, int) { total += get(i); });
        return total;
    }
    bool consistent() const {  // every block sum matches its elements
        vector<long long> check(blockSum.size(), 0);
        for (int i = 0; i < n; i++) check[i / size] += get(i);
        return check == blockSum;
    }
};

int main() {
    BlockArray blocks({5, 2, 7, 1, 4, 3, 6, 2});
    assert(blocks.sum(1, 7) == 25);
    blocks.set(4, 10);
    blocks.add(2, 6, 5);
    assert(blocks.get(4) == 15 && blocks.sum(0, 4) == 40);
    blocks.set(3, 0);  // set inside a block that has a pending value
    assert(blocks.get(3) == 0 && blocks.sum(3, 5) == 23 && blocks.consistent());

    BlockArray one({2000000000});
    one.add(0, 0, 2000000000);  // passes the int limit
    assert(one.sum(0, 0) == 4000000000LL);
    BlockArray empty({});
    assert(empty.consistent());

    mt19937 random(7);  // compare with a plain vector
    for (int round = 0; round < 300; round++) {
        int n = 1 + random() % 30;
        vector<int> start(n, 3);
        vector<long long> model(n, 3);
        BlockArray tested(start);
        for (int step = 0; step < 60; step++) {
            int l = random() % n, r = random() % n;
            if (l > r) swap(l, r);
            long long x = (long long)(random() % 21) - 10;
            int kind = random() % 3;
            if (kind == 0) {
                tested.set(l, x);
                model[l] = x;
            } else if (kind == 1) {
                tested.add(l, r, x);
                for (int i = l; i <= r; i++) model[i] += x;
            }
            assert(tested.sum(l, r) == accumulate(model.begin() + l, model.begin() + r + 1, 0LL));
            assert(tested.get(r) == model[r] && tested.consistent());
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) to build. `get` and `set` are O(1). `add` and `sum` are O(sqrt n): fewer than `2B` single elements and at most `n / B + 1` whole blocks. O(n) space.

**Edge cases:** a range inside one block; a range that ends on the short last block; `set` after range `add`; large totals.

**Follow-up:** "Can you do better?" Yes. A [segment tree with lazy propagation](02-segment-tree-lazy-propagation.md) does range add and range sum in O(log n).

### P2. Count distinct values in a range with Mo's algorithm (Classic, Hard)

**Problem:** Given an array `nums` and queries `(l, r)` with `0 <= l <= r < n`, return the number of different values in `nums[l..r]` for each query. All queries are given at once, and the array never changes.

**Example:** `nums = [1,2,1,3,2,1]` with queries `(0,2) (3,5) (1,4) (2,3) (4,4)` gives `[2,3,3,2,1]`. For `(1,4)` the part is `2,1,3,2`, with values 1, 2 and 3.

**Pattern:** Mo's algorithm, Offline query processing

**How to recognize it:** Many range queries, all known, no updates. You cannot add the answers of two halves, because one value may be in both. But with a count for each value, adding or removing one element is O(1).

**Brute force:** Put each range into a hash set. O(n) per query on average, so O(n * q) in total.

**Key idea:** Keep `count[v]` for the window. `distinct` changes only when a count goes from 0 to 1 or from 1 to 0. Answer the queries in Mo's order, so that the window moves little.

**Dry run:** the window starts empty. `n = 6`, `q = 5`, so `B = floor(6 / sqrt(5)) = 2`. The `l` blocks are: `(0,2)` 0, `(1,4)` 0, `(3,5)` 1, `(2,3)` 1, `(4,4)` 2. In block 1, `r` goes downwards.

| Query | Add (index) | Remove (index) | Window values | distinct |
|---|---|---|---|---|
| (0,2) | 0, 1, 2 | none | `1 2 1` | 2 |
| (1,4) | 3, 4 | 0 | `2 1 3 2` | 3 |
| (3,5) | 5 | 1, 2 | `3 2 1` | 3 |
| (2,3) | 2 | 5, 4 | `1 3` | 2 |
| (4,4) | 4 | 2, 3 | `2` | 1 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<int> countDistinct(const vector<int>& nums, const vector<pair<int, int>>& queries) {
    int n = nums.size(), q = queries.size();
    vector<int> sorted(nums), id(n);  // compress: replace each value by its rank
    sort(sorted.begin(), sorted.end());
    sorted.erase(unique(sorted.begin(), sorted.end()), sorted.end());
    for (int i = 0; i < n; i++) id[i] = lower_bound(sorted.begin(), sorted.end(), nums[i]) - sorted.begin();

    int block = max(1, (int)(n / sqrt((double)max(1, q))));
    vector<int> order(q);
    iota(order.begin(), order.end(), 0);
    sort(order.begin(), order.end(), [&](int a, int b) {
        int blockA = queries[a].first / block, blockB = queries[b].first / block;
        if (blockA != blockB) return blockA < blockB;
        if (blockA % 2 == 0) return queries[a].second < queries[b].second;
        return queries[a].second > queries[b].second;  // zigzag in odd blocks
    });

    vector<int> count(sorted.size(), 0), answer(q);
    int l = 0, r = -1, distinct = 0;  // empty window
    auto add = [&](int i) { if (count[id[i]]++ == 0) distinct++; };
    auto remove = [&](int i) { if (--count[id[i]] == 0) distinct--; };
    for (int index : order) {
        auto [ql, qr] = queries[index];
        while (l > ql) add(--l);  // grow first
        while (r < qr) add(++r);
        while (l < ql) remove(l++);  // then shrink
        while (r > qr) remove(r--);
        answer[index] = distinct;
    }
    return answer;
}

int main() {
    assert((countDistinct({1, 2, 1, 3, 2, 1}, {{0, 2}, {3, 5}, {1, 4}, {2, 3}, {4, 4}}) == vector<int>{2, 3, 3, 2, 1}));
    assert((countDistinct({7}, {{0, 0}}) == vector<int>{1}));  // one element
    assert(countDistinct({1, 2}, {}).empty());                 // no queries
    assert((countDistinct({-5, 1000000000, -5}, {{0, 2}, {2, 2}, {0, 2}}) == vector<int>{2, 1, 2}));

    mt19937 random(3);  // random cases against a set
    for (int round = 0; round < 500; round++) {
        int n = 1 + random() % 25;
        vector<int> nums(n);
        for (int& x : nums) x = (int)(random() % 8) - 4;
        vector<pair<int, int>> queries(1 + random() % 40);
        for (auto& [l, r] : queries) {
            l = random() % n;
            r = l + random() % (n - l);
        }
        vector<int> got = countDistinct(nums, queries);
        for (int i = 0; i < (int)queries.size(); i++) {
            set<int> seen(nums.begin() + queries[i].first, nums.begin() + queries[i].second + 1);
            assert(got[i] == (int)seen.size());
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) to compress. O(q log q) to sort the queries. O(n * sqrt(q) + n + q) pointer moves, each O(1). O(n + q) space.

**Edge cases:** no queries; one element; the same query twice; negative or huge values (compression handles them).

**Follow-up:** "Make it faster." The [offline Fenwick tree](../05-core-patterns/20-offline-query-processing.md) sweep is O((n + q) log n) plus sorting. Mo is more flexible: for "pairs of equal values", only `add` and `remove` change.

## Common pitfalls

1. **Reading `value[i]` without `pending`.** After a range add, the stored element is old. Always read through `get`, and in `set` store `x - pending[b]`.
2. **Treating the last block as full.** With `n = 8` and `B = 3`, the last block has 2 elements. Adding `3 * d` to its sum is wrong.
3. **Shrinking before growing in Mo.** The window can become "negative", with `l > r + 1`. A frequency count may survive this, but a set that erases a missing item will not. Grow first.
4. **Sorting by `l`, then `r`, without blocks.** `l` moves little, but `r` may cross almost the whole array per query: about `n * q` moves if `q <= n`.
5. **A broken zigzag comparator.** `(a.r < b.r) ^ (block & 1)` returns true both ways for two equal `r` in an odd block. `std::sort` then has undefined behaviour. Use `<` in one branch and `>` in the other.
6. **Saving answers in sorted order.** Sort an array of query indices, and write to `answer[index]`.

## Practice list

- [ ] [Range Sum Query - Mutable](https://leetcode.com/problems/range-sum-query-mutable/) (LeetCode 307, Medium): block sums with a single element update.
- [ ] [Range Frequency Queries](https://leetcode.com/problems/range-frequency-queries/) (LeetCode 2080, Medium): a sorted list of positions for each value is enough; compare it with blocks.
- [ ] [Online Majority Element In Subarray](https://leetcode.com/problems/online-majority-element-in-subarray/) (LeetCode 1157, Hard): count short ranges directly; for long ranges, test only the frequent values.
- [ ] [Threshold Majority Queries](https://leetcode.com/problems/threshold-majority-queries/) (LeetCode 3636, Hard): Mo's algorithm, with an ordered set of values for each frequency.
- [ ] [XOR After Range Multiplication Queries II](https://leetcode.com/problems/xor-after-range-multiplication-queries-ii/) (LeetCode 3655, Hard): do large steps directly; for each small step, use a difference array of factors with modular inverses.

## Interview questions

<details>
<summary><strong>Q1. Why is the block size sqrt(n)?</strong></summary>

A query touches fewer than `2B` loose elements and about `n / B` whole blocks at most. One term grows with `B` and the other shrinks, so I make them about equal. If updates and queries have different costs or counts, I balance those instead.

</details>

<details>
<summary><strong>Q2. When would you pick blocks over a segment tree?</strong></summary>

A segment tree is faster when two summaries merge cheaply, as with sums or minimums. Blocks help when merging is expensive but asking many summaries one by one is easy, such as binary searching a sorted copy in each block. The price is usually about sqrt(n) instead of log n.

</details>

<details>
<summary><strong>Q3. Why does Mo's order give about n * sqrt(n) moves when q is about n?</strong></summary>

With block size sqrt(n), the left end moves about sqrt(n) per query inside a block, plus O(n) in total for jumps between blocks. The right end moves in one direction inside a block, so it costs O(n) per block, and there are sqrt(n) blocks. Both parts add up to O(n * sqrt(n)).

</details>

<details>
<summary><strong>Q4. Explain the heavy and light trick.</strong></summary>

When all sizes add up to S, fewer than S / B items can be larger than B. I loop over a small item, which costs at most B. For the few large items I store or maintain something in advance. Choosing B near sqrt(S) balances the two sides. A graph split by node degree is the usual example.

</details>
