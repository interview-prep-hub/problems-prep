# Offline Query Processing

> **Level:** Advanced · **Priority:** T2 · **Time:** 210 min · **Read first:** [Sorting with a custom order](../04-sorting-searching/05-custom-sorting.md), [Union-Find](../08-graphs/07-union-find.md), [Fenwick tree](../12-advanced-data-structures/03-fenwick-tree.md) · **Next:** [Transform the input](21-transform-the-input.md)

Some problems give you the data and a whole list of questions about it at once. You are free to answer the questions in any order you like. This chapter shows how a good order turns many slow, separate searches into one pass over the data.

## Quick revision

- A **query** is one question about the data. **Online** means you must answer each query before you see the next. **Offline** means you see all queries first.
- The core recipe: **sort the queries, sweep once, write each answer back to its original index**.
- A **sweep** is one pass in sorted order. A pointer adds items to a **state** as they start to qualify.
- Sort the indices of the queries (or pairs of value and index), so that you never lose the original position.
- Condition `item <= q`: sweep upwards. Condition `item >= q`: sweep downwards.
- Pick the state by the question: one variable (max, sum), a **heap** (best item that can expire), **Union-Find** (connectivity), a **Fenwick tree** (a second condition), an ordered set (nearest value).
- **Two conditions:** the sort order handles one, and the data structure handles the other.
- **Distinct values in `[l, r]`:** sweep `r`, keep a 1 only at the latest position of each value, then sum `[l, r]`.
- A Fenwick tree that stores maximums supports only prefix queries and values that go up.
- **Deletions** are hard for many structures. Read the operations backwards, and they become insertions.
- **Parallel binary search:** every query binary searches its own answer, and one shared sweep per round tests all the middles.
- Typical cost: `O((n + q) log n + q log q)` for `n` items and `q` queries.
- Offline is **not allowed** if a query depends on the previous answer, or if queries arrive through separate method calls.

## How to recognize it

Ask these five questions. If all five answers are yes, process the queries offline.

1. Are **all queries given up front**, usually as an array, with an array of answers to return?
2. Is each query independent? No query may depend on the answer to another one.
3. Does each query look at a **set of items chosen by a condition**, such as "price at most q"?
4. Is there an order of the queries in which this set mostly **only grows**? (Removals are fine if they are cheap.)
5. Is there a structure that can add one item and answer one query quickly?

Question 4 is the key. Take three queries "price at most 3", "price at most 5" and "price at most 9". In that order, each set contains the one before it. So you never rebuild anything.

| Words or shapes in the problem | What they tell you |
|---|---|
| "you are given an array `queries`", "return an array `answer`" | All queries are known. Think about reordering them |
| "price less than or equal to `queries[i]`" | Sort items and queries by price, sweep upwards |
| "`nums1[j] >= x` and `nums2[j] >= y`" | Two conditions: sort by one, use a tree for the other |
| "distinct values in the range `[l, r]`", with no updates | Sort queries by `r`, use a Fenwick tree |
| "using only edges with weight less than `limit`" | Sort edges and queries by weight, use Union-Find |
| "the smallest or cheapest interval that covers point `q`" | Sort queries by point, use a heap and drop expired intervals |
| "start at a cell, enter only cells smaller than `queries[i]`" | The region only grows with the query value: heap or Union-Find |
| "the largest XOR with a value that is at most `m`" | Sort by `m`, insert into a trie |
| "edges are removed one by one", "after each hit" | Reverse time, so that removals become additions |
| "for each query, the first day when ...", and once true it stays true | Parallel binary search |
| `n` and `q` both near `10^5` | `n * q` is `10^10`, far too slow. You need to share work between queries |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| The next query is built from the last answer (for example, XOR with it) | A structure that answers online, such as a [segment tree](../12-advanced-data-structures/01-segment-tree.md) or a [persistent structure](../12-advanced-data-structures/06-persistent-data-structures.md) | You cannot sort queries that you do not know yet. |
| A class whose methods are called one at a time | An online structure, such as a heap or an [ordered set](19-ordered-set-patterns.md) | Each call must return before the next one exists. |
| Updates and queries mixed, where the order in time matters | A [Fenwick tree](../12-advanced-data-structures/03-fenwick-tree.md) or segment tree, run in the given order | Sorting the queries would let a query see the wrong updates. (CDQ in section 7 is the advanced exception.) |
| Range sums on an array that never changes | [Prefix sums](06-prefix-sums.md) | Each query is already O(1) online. |
| Range minimum on an array that never changes | [Sparse table](../12-advanced-data-structures/04-sparse-table-and-rmq.md) | O(1) per query after one build, with no reordering. |
| Range answers that are easy to update when either end moves by one, but no sweep that only adds | [Mo's algorithm](../12-advanced-data-structures/05-sqrt-decomposition-and-mos-algorithm.md) | It is also offline, but it both adds and removes, in a special order. |
| Only one query | A plain scan, BFS or [binary search on the answer](../04-sorting-searching/07-binary-search-on-answer.md) | There is nothing to share between queries. |

## 1. The idea in plain English

You work in a library. Five people hand you notes: "how many books were printed before 1990?", "before 1950?", and so on. You could walk along the shelf once for each note. A smarter way is to sort the notes by year. Then you walk the shelf, ordered by year, only once. Each time you pass a note's year, you write your current count on that note. At the end, you hand the notes back to their owners.

Here is a tiny version: **for each `x` in `queries`, count the values that are at most `x`.**

```text
values  = [5, 1, 4, 2]
queries = [4, 1, 5]        (original indexes 0, 1, 2)

sorted values:           1  2  4  5
queries in sorted order: 1 (index 1), 4 (index 0), 5 (index 2)
```

| Step | Query x | Original index | Values added now | Count | Answers so far |
|---|---|---|---|---|---|
| 1 | 1 | 1 | 1 | 1 | `[?, 1, ?]` |
| 2 | 4 | 0 | 2, 4 | 3 | `[3, 1, ?]` |
| 3 | 5 | 2 | 5 | 4 | `[3, 1, 4]` |

The slow way compares every query with every value: O(n * q). The sweep touches each value once. Its cost is the two sorts plus O(n + q).

## 2. The template: sort, sweep, write back

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<int> countAtMost(vector<int> values, const vector<int>& queries) {
    sort(values.begin(), values.end());
    // Sort the indices, not the queries, so that each answer finds its way home.
    vector<int> order(queries.size());
    iota(order.begin(), order.end(), 0);  // 0, 1, 2, ...
    sort(order.begin(), order.end(), [&](int a, int b) { return queries[a] < queries[b]; });

    vector<int> answer(queries.size());
    int next = 0;   // first value that is not added yet
    int count = 0;  // the state of the sweep
    for (int index : order) {
        while (next < (int)values.size() && values[next] <= queries[index]) {
            count++;  // add the item to the state
            next++;
        }
        answer[index] = count;  // original position
    }
    return answer;
}

int main() {
    assert((countAtMost({5, 1, 4, 2}, {4, 1, 5}) == vector<int>{3, 1, 4}));
    assert((countAtMost({}, {7}) == vector<int>{0}));                   // no values
    assert((countAtMost({3, 3, 3}, {3, 2, 3}) == vector<int>{3, 0, 3}));  // ties and repeats
    cout << "All tests passed\n";
}
```

**Why it is correct.** Queries come in increasing order. So a value that qualified for an earlier query still qualifies now. When the `while` loop stops, the state holds exactly the values that are at most the current `x`.

**Why it is fast.** The loop inside the loop is not O(n * q). `next` only moves forward, so over all queries it moves at most n times.

Only two things change from problem to problem: **what you add** and **what the state is**.

| The query needs | Keep this state during the sweep | Cost to add one item |
|---|---|---|
| Maximum, minimum, sum or count of everything added | One variable | O(1) |
| Count, sum or maximum of added items that also pass a second condition | [Fenwick tree](../12-advanced-data-structures/03-fenwick-tree.md) | O(log n) |
| Whether two nodes are connected, or the size of a group | [Union-Find](../08-graphs/07-union-find.md) | Almost O(1) |
| The best added item, where items can expire | [Heap](../07-trees/11-heap-from-zero.md) | O(log n) |
| The added value closest to a target | [Ordered set](19-ordered-set-patterns.md) (`std::set`) | O(log n) |
| The largest XOR with an added number | [Binary trie](../07-trees/13-trie.md) | O(number of bits) |

## 3. Offline with a heap

A **min-heap** (`priority_queue` with `greater`) gives the smallest item quickly. It is the state to use when items **join and also expire**.

Example: shop offers are valid from `start` to `end`, both included. For each time `t` in `queries`, find the cheapest valid offer, or -1.

```text
offers: A = [1, 4] price 5      B = [2, 3] price 2
        C = [3, 7] price 8      D = [6, 7] price 6
queries: t = 6, 2, 4
```

Sweep the times upwards. Push every offer that has started. Then pop from the top while the top offer has ended.

| t | Pushed now | Popped as expired | Top of heap | Answer |
|---|---|---|---|---|
| 2 | A, B | none | B, price 2 | 2 |
| 4 | C | B (ended at 3) | A, price 5 | 5 |
| 6 | D | A (ended at 4) | D, price 6 | 6 |

In the original order, the answers are `[6, 2, 5]`.

An expired offer deep inside the heap does no harm, because you only read the top. You remove it when it reaches the top. This is **lazy deletion**. It is safe because `t` only grows, so an expired offer never becomes valid again.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// offers[i] = {start, end, price}, with start <= end and price >= 0.
vector<int> cheapestAt(vector<array<int, 3>> offers, const vector<int>& queries) {
    sort(offers.begin(), offers.end());  // by start
    vector<pair<int, int>> byTime;       // {t, original index}
    for (int i = 0; i < (int)queries.size(); i++) byTime.push_back({queries[i], i});
    sort(byTime.begin(), byTime.end());

    priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> heap;  // {price, end}
    vector<int> answer(queries.size(), -1);
    int next = 0;
    for (auto [t, index] : byTime) {
        while (next < (int)offers.size() && offers[next][0] <= t) {
            heap.push({offers[next][2], offers[next][1]});
            next++;
        }
        while (!heap.empty() && heap.top().second < t) heap.pop();  // expired forever
        if (!heap.empty()) answer[index] = heap.top().first;
    }
    return answer;
}

int main() {
    vector<array<int, 3>> offers = {{1, 4, 5}, {2, 3, 2}, {3, 7, 8}, {6, 7, 6}};
    assert((cheapestAt(offers, {6, 2, 4}) == vector<int>{6, 2, 5}));
    assert((cheapestAt(offers, {0, 8}) == vector<int>{-1, -1}));  // before and after all offers
    assert((cheapestAt(offers, {3, 7}) == vector<int>{2, 6}));    // end is included
    cout << "All tests passed\n";
}
```

The cost is O(n log n + q log q) time, because each offer is pushed and popped at most once. The space is O(n + q). A harder version, with intervals ranked by size, is LeetCode 1851 in [Merge intervals](09-merge-intervals.md). [P3](#p3-maximum-number-of-points-from-grid-queries-leetcode-2503-hard) uses a heap in a second way: as the edge of a growing region.

## 4. Offline with Union-Find

**Union-Find** keeps items in groups. `find(x)` returns the leader of the group of `x`. `unite(a, b)` merges two groups. It can merge but it cannot split. So it fits a sweep that only adds.

Example: 5 cities and some roads `{u, v, length}`. For each `limit`, count the pairs of cities that can reach each other using only roads of length at most `limit`.

```text
roads sorted by length: 0-1 (2), 3-4 (3), 1-2 (4), 2-3 (7), 0-2 (9)
queries: limit = 3, 1, 8, 4
```

When two groups of sizes `a` and `b` merge, exactly `a * b` new pairs appear.

| limit | Roads added now | New pairs | Groups | Total pairs |
|---|---|---|---|---|
| 1 | none | 0 | `{0} {1} {2} {3} {4}` | 0 |
| 3 | 0-1, 3-4 | 1 + 1 | `{0,1} {2} {3,4}` | 2 |
| 4 | 1-2 | 2 * 1 | `{0,1,2} {3,4}` | 4 |
| 8 | 2-3 | 3 * 2 | `{0,1,2,3,4}` | 10 |

In the original order, the answers are `[2, 0, 10, 4]`.

In code, this is the template of section 2. The `while` loop calls `unite`, which returns the product of the two group sizes if it merges, and 0 otherwise. Keep the total in a `long long`: 10^5 cities have about 5 * 10^9 pairs. [P5](#p5-parallel-binary-search-classic-advanced) shows a Union-Find class.

Sorting costs O(m log m + q log q) for `m` roads and `q` limits. The rest is almost O(n + m + q). LeetCode 1697 in [Union-Find](../08-graphs/07-union-find.md) uses this sweep.

**Reverse time.** If roads are **destroyed** one by one, Union-Find cannot follow, because it cannot split. All the operations are known, so read them backwards. Start with the final map, and each destruction becomes an addition.

## 5. Offline with a Fenwick tree: two conditions

A **two-condition query** asks about items that pass two tests at once. Example: given points `(a, b)`, count the points with `a <= x` **and** `b <= y`.

```text
points:  (1,3)  (2,1)  (3,4)  (4,2)
queries: (x,y) = (3,3), (4,4), (2,2)
```

One sort order can only take care of one condition. So you split the work:

1. **The sweep handles `a <= x`.** Sort points by `a` and queries by `x`. A point is added when `a <= x` becomes true.
2. **A data structure handles `b <= y`.** Among the added points, it must count those with a small enough `b`.

A [Fenwick tree](../12-advanced-data-structures/03-fenwick-tree.md) (or binary indexed tree) does step 2. It works on positions 1 to n. `add(i, 1)` records one item at position `i`. `prefix(i)` returns the total of positions 1 to `i`. Both take O(log n).

Here the position is the value of `b`.

| Query (x,y) | Original index | b values added now | All added b values | Count with b <= y |
|---|---|---|---|---|
| (2,2) | 2 | 3, 1 | 1, 3 | 1 |
| (3,3) | 0 | 4 | 1, 3, 4 | 2 |
| (4,4) | 1 | 2 | 1, 2, 3, 4 | 4 |

In the original order, the answers are `[2, 4, 1]`.

The `b` values may be as large as 10^9, too large to be array positions. **Coordinate compression** fixes this: sort the distinct values, and use the rank of a value in that list as its position. Only the order of the values matters, and the ranks keep it.

In code, the loop of section 2 calls `add` at the rank of `b`. A query reads `prefix(k)`, where `k` is the number of distinct `b` values that are at most `y`. [P4](#p4-maximum-sum-queries-leetcode-2736-hard) is a complete program of this shape.

The cost is O((n + q) log n + q log q) time and O(n + q) space.

**A two-sided condition.** To count added items with `lo <= b <= hi`, take `prefix(up to hi) - prefix(below lo)`. The same trick works on the sweep side: "items with index in `[l, r]`" is the count after index `r` minus the count after index `l - 1`. This subtraction works for counts and sums. It does **not** work for maximums.

## 6. Parallel binary search: the idea

Sometimes each query asks: "**at which step** did something first become true?" Steps are things like days or added edges. Once true, it stays true.

For **one** query, you binary search the step. To test a middle step `mid`, you replay all steps up to `mid`. For `q` queries, doing this separately costs about `q * log T` replays, where `T` is the number of steps.

But one replay passes through **every** step. So it can test the middle of every query on the way.

```text
Round 1: every query has its own range [lo, hi] and its own middle.
         Replay the steps once. When you reach step t,
         test all queries whose middle is t. Halve each range.
Round 2: start the replay again from nothing, with the new middles.
...
After about log T rounds, every range has one value left.
```

This is **parallel binary search**. "Parallel" means that the searches advance together, without threads. [P5](#p5-parallel-binary-search-classic-advanced) solves a full problem with it.

Use it when queries are known up front, each answer is a step number, and the yes or no test is **monotone** (false up to some step, then true forever). It pays off when you cannot easily tell, at the moment a step happens, which queries just became true. If you can, one plain sweep is enough.

## 7. Short advanced notes

These four tools are rare in interviews. Skip them on a first reading. Except for 7.3, which needs only the edges, all need every operation.

### 7.1 CDQ divide and conquer

**What it is.** A divide and conquer over the **list of operations**, named after a Chinese competitive programmer's initials. Split the list in two halves by time. Solve each half alone. Then add the effect of the **updates on the left** to the **queries on the right**. In that last step, every left update is before every right query. So it is an easy offline problem that you can sort and sweep.

**Tiny example.** `insert 5`, `count <= 4`, `insert 2`, `insert 4`, `count <= 4`. The answers are 0 and 2.

**The step across the middle.** Split the example after the first two operations. The first query gets 0 inside the left half. The only left insert, 5, adds nothing to the second query. Inside the right half, the inserts 2 and 4 each add 1. For speed, sort the left inserts and the right queries by value, and run the loop of section 2.

**When it applies.** Updates and queries are mixed and all known in advance, and an answer is a sum of separate effects of earlier updates. It also counts points under three conditions in O(n log^2 n). Each pair (update, later query) is separated at exactly one level of the recursion, so it is counted exactly once.

### 7.2 Segment tree over time, with rollback Union-Find

**What it is.** Edges are added **and removed**. Each edge is alive during a time interval. Build a [segment tree](../12-advanced-data-structures/01-segment-tree.md) over the time axis, and store each edge in the O(log T) nodes that together cover its interval. Walk the tree depth first. On entering a node, unite its edges. At a leaf, answer the question for that time. On leaving, **undo** those unions.

**Rollback Union-Find** is a Union-Find that remembers each merge and can undo the latest ones. It unites by size and uses **no path compression**, so one merge changes only two entries.

**Tiny example.** 3 nodes. Edge 0-1 is alive at times 0 to 2, and edge 1-2 at times 1 to 3. The number of groups at times 0, 1, 2, 3 is 2, 1, 1, 2.

```text
                 [0,3]
            /              \
      [0,1]: 0-1          [2,3]: 1-2
       /      \             /      \
   [0,0]   [1,1]: 1-2   [2,2]: 0-1   [3,3]
```

**When it applies.** Dynamic connectivity with deletions, when the whole timeline is known.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class TimelineConnectivity {
    int times, groups;
    vector<int> parent, size, merged;        // merged: attached roots, newest last
    vector<vector<pair<int, int>>> edgesAt;  // edges stored in each tree node

    int find(int x) const {
        while (parent[x] != x) x = parent[x];  // no compression, so that undo stays easy
        return x;
    }
    void unite(int a, int b) {
        a = find(a), b = find(b);
        if (a == b) return;
        if (size[a] < size[b]) swap(a, b);
        parent[b] = a;
        size[a] += size[b];
        merged.push_back(b);
        groups--;
    }
    void undoTo(int mark) {
        while ((int)merged.size() > mark) {
            int b = merged.back();
            merged.pop_back();
            size[parent[b]] -= size[b];
            parent[b] = b;
            groups++;
        }
    }
    void insert(int node, int lo, int hi, int from, int to, pair<int, int> edge) {
        if (to < lo || hi < from) return;
        if (from <= lo && hi <= to) {
            edgesAt[node].push_back(edge);
            return;
        }
        int mid = (lo + hi) / 2;
        insert(2 * node, lo, mid, from, to, edge);
        insert(2 * node + 1, mid + 1, hi, from, to, edge);
    }
    void walk(int node, int lo, int hi, vector<int>& answer) {
        int mark = merged.size();
        for (auto [a, b] : edgesAt[node]) unite(a, b);
        if (lo == hi) {
            answer[lo] = groups;
        } else {
            int mid = (lo + hi) / 2;
            walk(2 * node, lo, mid, answer);
            walk(2 * node + 1, mid + 1, hi, answer);
        }
        undoTo(mark);  // leave the structure as the parent had it
    }

public:
    TimelineConnectivity(int n, int times)  // needs times >= 1
        : times(times), groups(n), parent(n), size(n, 1), edgesAt(4 * times) {
        iota(parent.begin(), parent.end(), 0);
    }
    void addEdge(int a, int b, int from, int to) {  // alive at from..to, both included
        insert(1, 0, times - 1, from, to, {a, b});
    }
    vector<int> groupsAtEachTime() {
        vector<int> answer(times);
        walk(1, 0, times - 1, answer);
        return answer;
    }
};

int main() {
    TimelineConnectivity timeline(3, 4);
    timeline.addEdge(0, 1, 0, 2);
    timeline.addEdge(1, 2, 1, 3);
    assert((timeline.groupsAtEachTime() == vector<int>{2, 1, 1, 2}));
    assert((timeline.groupsAtEachTime() == vector<int>{2, 1, 1, 2}));  // everything was undone
    cout << "All tests passed\n";
}
```

For `m` edge intervals, the cost is O(m log T) stored copies, each with an O(log n) union, plus O(n + T) to set up and walk the tree. The space is O(n + T + m log T).

### 7.3 Kruskal reconstruction tree

**What it is.** Run Kruskal's algorithm ([minimum spanning tree](../08-graphs/11-minimum-spanning-tree.md)) on edges sorted by weight. Each time an edge merges two groups, create a **new node** that holds the edge weight. Its two children are the tree nodes of those groups.

**Tiny example.** Edges 0-1 (2), 2-3 (3), 1-2 (5), 0-3 (9).

```text
            (5)
          /     \
       (2)       (3)        edge 0-3 (9) joins nothing new,
      /   \     /   \       so it creates no node
     0     1   2     3
```

- The **LCA** (lowest common ancestor: the deepest node above both) of `u` and `v` holds the smallest possible "largest edge" on a path from `u` to `v`. For 0 and 3 it is 5.
- Using only edges of weight at most `L`, the nodes you can reach from `u` are the leaves under the highest ancestor of `u` with weight at most `L` (only `u`, if there is none). For `u = 0`, `L = 4`, that is `{0, 1}`.

**When it applies.** Threshold questions about edge weights that must be answered **online**, or that need the whole group as a subtree. Weights never fall on the way up, so [binary lifting](../12-advanced-data-structures/09-lca-and-binary-lifting.md) finds that ancestor. A disconnected graph gives several trees.

### 7.4 Offline LCA (Tarjan)

**What it is.** All LCA queries on a rooted tree are answered during **one** DFS, with Union-Find. A node is **open** while the DFS is still inside its subtree. When the DFS finishes a child, attach the child's group to its parent. Then `find(v)`, for an already visited `v`, climbs through finished nodes and stops at the lowest ancestor of `v` that is still open. While you are at `u`, that node is `lca(u, v)`. So you answer each pair when you reach its second node.

**Tiny example.** Root 0 has children 1 and 2. Node 1 has children 3 and 4. When the DFS is at 4, node 3 is finished and attached to 1, so `find(3) = 1 = lca(3, 4)`.

**When it applies.** All pairs are known and you want short code with no jump tables. With path compression, `n` nodes and `q` pairs cost O((n + q) log n) at most. For online queries, use binary lifting. [Union-Find](../08-graphs/07-union-find.md) also covers this method.

## 8. Solved problems

### P1. Most Beautiful Item for Each Query ([LeetCode 2070](https://leetcode.com/problems/most-beautiful-item-for-each-query/), Medium)

**Problem:** Each item is `[price, beauty]`. For each query value, return the largest beauty among items with price at most that value, or 0 if there is none.

**Example:** `items = [[1,2],[3,2],[2,4],[5,6],[3,5]]`, `queries = [5,1,3]` gives `[6,2,5]`. With a budget of 3, the best affordable item is `[3,5]`.

**Pattern:** Offline query processing, Sorting

**How to recognize it:** All queries are given as an array. Each one is a threshold, "price at most q". A larger threshold keeps every old item and may add more.

**Brute force:** For each query, scan all items. O(n * q) time, which is 10^10 when both are 10^5.

**Key idea:** Sort items by price and visit queries from small to large. The state is one number: the best beauty added so far.

**Dry run:** items sorted by price: `(1,2) (2,4) (3,2) (3,5) (5,6)`.

| Query | Original index | Items added now | Best beauty | Answers so far |
|---|---|---|---|---|
| 1 | 1 | (1,2) | 2 | `[?, 2, ?]` |
| 3 | 2 | (2,4), (3,2), (3,5) | 5 | `[?, 2, 5]` |
| 5 | 0 | (5,6) | 6 | `[6, 2, 5]` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> maximumBeauty(vector<vector<int>>& items, vector<int>& queries) {
        sort(items.begin(), items.end());  // by price
        vector<int> order(queries.size());
        iota(order.begin(), order.end(), 0);
        sort(order.begin(), order.end(), [&](int a, int b) { return queries[a] < queries[b]; });

        vector<int> answer(queries.size());
        int next = 0, best = 0;  // 0 is the required answer when nothing is affordable
        for (int index : order) {
            while (next < (int)items.size() && items[next][0] <= queries[index]) {
                best = max(best, items[next][1]);
                next++;
            }
            answer[index] = best;
        }
        return answer;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> items = {{1, 2}, {3, 2}, {2, 4}, {5, 6}, {3, 5}};
    vector<int> queries = {5, 1, 3};
    assert((solution.maximumBeauty(items, queries) == vector<int>{6, 2, 5}));
    vector<vector<int>> costly = {{10, 1000}};
    vector<int> small = {5};
    assert((solution.maximumBeauty(costly, small) == vector<int>{0}));  // nothing affordable
    vector<vector<int>> samePrice = {{1, 2}, {1, 4}, {1, 3}};
    vector<int> twice = {1, 1};
    assert((solution.maximumBeauty(samePrice, twice) == vector<int>{4, 4}));  // ties
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n + q log q) time for the two sorts, plus O(n + q) for the sweep. O(q) extra space for the order and the answers, plus the stack of the sort.

**Edge cases:** queries cheaper than every item; many items with one price; repeated queries.

**Follow-up:** "What if queries arrive one at a time?" Sort the items, store the best beauty of each sorted prefix, and binary search each query: O(log n) per query after an O(n log n) build.

### P2. Count distinct values in ranges with an offline Fenwick tree (Classic, Medium)

**Problem:** Given an array `nums` and queries `(l, r)` with `0 <= l <= r < n`, count the different values in `nums[l..r]` for each query. The array never changes.

**Example:** `nums = [1,2,1,3,2,1]`, queries `(0,2) (3,5) (1,4) (2,2)` give `[2,3,3,1]`. For `(1,4)` the part is `2,1,3,2`, with values 1, 2 and 3.

**Pattern:** Offline query processing, Fenwick tree

**How to recognize it:** Many range queries, no updates, all known. Prefix sums fail: you cannot subtract distinct counts, because one value may be on both sides.

**Brute force:** Put each range into a set. O(n log n) per query, so O(q * n log n) in total.

**Key idea:** Sweep the right end `r`. For each value, keep a mark of 1 **only at its latest position** so far, and 0 at its older positions. Then the answer to `(l, r)` is the sum of the marks in `[l, r]`.

Why: a value occurs in `nums[l..r]` exactly when its latest position up to `r` is at least `l`. If it occurs at some position in `[l, r]`, the latest one is that far right or further. If the latest position is at least `l`, it is itself an occurrence inside the range. Each value has one mark, so it is counted once.

**Dry run:** queries sorted by `r`.

| r | Value added | Mark change | Marks at 0..5 | Queries answered |
|---|---|---|---|---|
| 0 | 1 | add at 0 | `100000` | none |
| 1 | 2 | add at 1 | `110000` | none |
| 2 | 1 | move from 0 to 2 | `011000` | (0,2) = 2, (2,2) = 1 |
| 3 | 3 | add at 3 | `011100` | none |
| 4 | 2 | move from 1 to 4 | `001110` | (1,4) = 3 |
| 5 | 1 | move from 2 to 5 | `000111` | (3,5) = 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Fenwick {
    vector<int> tree;
    Fenwick(int n) : tree(n + 1, 0) {}
    void add(int i, int delta) {  // 1-based
        for (; i < (int)tree.size(); i += i & -i) tree[i] += delta;
    }
    int prefix(int i) const {
        int sum = 0;
        for (; i > 0; i -= i & -i) sum += tree[i];
        return sum;
    }
};

vector<int> countDistinct(const vector<int>& nums, const vector<pair<int, int>>& queries) {
    vector<int> order(queries.size());
    iota(order.begin(), order.end(), 0);
    sort(order.begin(), order.end(), [&](int a, int b) { return queries[a].second < queries[b].second; });

    Fenwick marks(nums.size());
    unordered_map<int, int> latest;  // value -> latest position added so far
    vector<int> answer(queries.size());
    int next = 0;
    for (int index : order) {
        auto [l, r] = queries[index];
        for (; next <= r; next++) {
            auto found = latest.find(nums[next]);
            if (found != latest.end()) marks.add(found->second + 1, -1);  // old mark goes away
            marks.add(next + 1, 1);
            latest[nums[next]] = next;
        }
        answer[index] = marks.prefix(r + 1) - marks.prefix(l);  // positions l..r, 0-based
    }
    return answer;
}

int main() {
    assert((countDistinct({1, 2, 1, 3, 2, 1}, {{0, 2}, {3, 5}, {1, 4}, {2, 2}}) == vector<int>{2, 3, 3, 1}));
    assert((countDistinct({7}, {{0, 0}}) == vector<int>{1}));  // one element
    assert((countDistinct({-4, -4, -4}, {{0, 2}, {1, 1}}) == vector<int>{1, 1}));  // one value repeated
    cout << "All tests passed\n";
}
```

**Complexity:** O(q log q) to sort the queries, then O((n + q) log n) for the Fenwick operations. The hash map adds O(n) on average. O(n + q) space.

**Edge cases:** one element; all values equal; negative values; many queries with the same `r`.

**Follow-up:** "Answer online." Save one version of the marks for each `r` in a [persistent segment tree](../12-advanced-data-structures/06-persistent-data-structures.md). The space grows to O(n log n).

### P3. Maximum Number of Points From Grid Queries ([LeetCode 2503](https://leetcode.com/problems/maximum-number-of-points-from-grid-queries/), Hard)

**Problem:** You start at the top-left cell of a grid. For a query value `v`, you may stand only on cells **strictly smaller** than `v`, moving up, down, left or right. For each query, count the different cells you can reach.

**Example:** `grid = [[1,2,3],[2,5,7],[3,5,1]]`, `queries = [5,6,2]` gives `[5,8,1]`. With `v = 2`, only the start cell is small enough.

**Pattern:** Offline query processing, Heap simulation

**How to recognize it:** An array of thresholds over one fixed grid. A larger threshold can only make the reachable region bigger.

**Brute force:** One [BFS](../08-graphs/03-grid-graphs.md) per query: O(k * m * n). With `k = 10^4` and `m * n = 10^5`, that is 10^9 cell visits.

**Key idea:** Grow one region for all queries, from the smallest threshold to the largest. The min-heap holds the **border**: cells that touch the region but are not in it yet. While the cheapest border cell is below `v`, move it into the region and push its new neighbors. If the cheapest one is not below `v`, no border cell is, so the region is complete.

**Dry run:** sorted queries are 2, 5, 6. Cells are written as `value@(row,col)`.

| v | Cells that join the region | Border afterwards | Count | Original index |
|---|---|---|---|---|
| 2 | `1@(0,0)` | 2@(0,1), 2@(1,0) | 1 | 2 |
| 5 | `2@(0,1)`, `2@(1,0)`, `3@(0,2)`, `3@(2,0)` | 5@(1,1), 5@(2,1), 7@(1,2) | 5 | 0 |
| 6 | `5@(1,1)`, `5@(2,1)`, `1@(2,2)` | 7@(1,2) | 8 | 1 |

The cell `1@(2,2)` is tiny, but it joins only at `v = 6`, after a path to it opens. So you cannot just count all cells below `v`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> maxPoints(vector<vector<int>>& grid, vector<int>& queries) {
        int rows = grid.size(), cols = grid[0].size();
        vector<int> order(queries.size());
        iota(order.begin(), order.end(), 0);
        sort(order.begin(), order.end(), [&](int a, int b) { return queries[a] < queries[b]; });

        priority_queue<pair<int, int>, vector<pair<int, int>>, greater<>> border;  // {value, cell}
        vector<bool> seen(rows * cols, false);
        border.push({grid[0][0], 0});
        seen[0] = true;

        const int dr[4] = {1, -1, 0, 0};
        const int dc[4] = {0, 0, 1, -1};
        vector<int> answer(queries.size());
        int points = 0;
        for (int index : order) {
            while (!border.empty() && border.top().first < queries[index]) {
                int cell = border.top().second;
                border.pop();
                points++;
                for (int d = 0; d < 4; d++) {
                    int r = cell / cols + dr[d], c = cell % cols + dc[d];
                    if (r < 0 || r >= rows || c < 0 || c >= cols || seen[r * cols + c]) continue;
                    seen[r * cols + c] = true;  // mark on push, so a cell enters the heap once
                    border.push({grid[r][c], r * cols + c});
                }
            }
            answer[index] = points;
        }
        return answer;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> grid = {{1, 2, 3}, {2, 5, 7}, {3, 5, 1}};
    vector<int> queries = {5, 6, 2};
    assert((solution.maxPoints(grid, queries) == vector<int>{5, 8, 1}));
    vector<vector<int>> blocked = {{5, 2, 1}, {1, 1, 2}};
    vector<int> low = {3};
    assert((solution.maxPoints(blocked, low) == vector<int>{0}));  // the start is too big
    vector<vector<int>> square = {{1, 2}, {3, 4}};
    vector<int> edges = {1, 2, 100, 2};
    assert((solution.maxPoints(square, edges) == vector<int>{0, 1, 4, 1}));  // "strictly", repeats
    cout << "All tests passed\n";
}
```

**Complexity:** O(k log k + mn log(mn)) time: sorting the queries, plus one push and one pop per cell. O(mn + k) space.

**Edge cases:** the start cell is not below `v` (answer 0); a value equal to `v` is blocked; every cell is reachable.

**Follow-up:** "Solve it with Union-Find." Sort the cells by value too. Add cells below `v` and unite each with its already added neighbors. The answer is the size of the group of cell (0,0), or 0 if that cell is not added.

### P4. Maximum Sum Queries ([LeetCode 2736](https://leetcode.com/problems/maximum-sum-queries/), Hard)

**Problem:** You have two arrays of length `n`. For each query `[x, y]`, find the largest `nums1[j] + nums2[j]` over indices with `nums1[j] >= x` and `nums2[j] >= y`, or -1.

**Example:** `nums1 = [4,3,1,2]`, `nums2 = [2,4,9,5]`, `queries = [[4,1],[1,3],[2,5]]` gives `[6,10,7]`. For `[4,1]`, only index 0 has `nums1 >= 4`.

**Pattern:** Offline query processing, Fenwick tree, Coordinate compression

**How to recognize it:** Two "at least" conditions on every query, both arrays up to 10^5, and all queries given. It is a two-condition query that asks for a maximum.

**Brute force:** Check every index for every query. O(n * q) time.

**Key idea:** Sweep `x` from large to small, adding pairs with `nums1 >= x`. Store each sum in a **max** Fenwick tree, at the position of its `nums2`. You need a maximum over `nums2 >= y`, which is a suffix. A max Fenwick tree reads prefixes. So flip the positions: the largest `nums2` gets position 1.

Pairs are only added, so each stored maximum only goes up. That is why a Fenwick tree is enough here.

**Dry run:** queries sorted by `x`, largest first.

| Query (x,y) | Original index | Pairs added now, as (nums1,nums2): sum | Sums of added pairs with nums2 >= y | Answer |
|---|---|---|---|---|
| (4,1) | 0 | (4,2): 6 | 6 | 6 |
| (2,5) | 2 | (3,4): 7, (2,5): 7 | 7, from (2,5) | 7 |
| (1,3) | 1 | (1,9): 10 | 7, 7, 10 | 10 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    vector<int> tree;  // max Fenwick tree, -1 means "nothing here"

    void raise(int i, int value) {
        for (; i < (int)tree.size(); i += i & -i) tree[i] = max(tree[i], value);
    }
    int prefixMax(int i) const {
        int best = -1;
        for (; i > 0; i -= i & -i) best = max(best, tree[i]);
        return best;
    }

public:
    vector<int> maximumSumQueries(vector<int>& nums1, vector<int>& nums2, vector<vector<int>>& queries) {
        int n = nums1.size();
        vector<pair<int, int>> pairs;
        for (int i = 0; i < n; i++) pairs.push_back({nums1[i], nums2[i]});
        sort(pairs.rbegin(), pairs.rend());  // nums1 from large to small

        vector<int> ys = nums2;  // coordinate compression of nums2
        sort(ys.begin(), ys.end());
        ys.erase(unique(ys.begin(), ys.end()), ys.end());
        int distinct = ys.size();
        tree.assign(distinct + 1, -1);

        vector<int> order(queries.size());
        iota(order.begin(), order.end(), 0);
        sort(order.begin(), order.end(), [&](int a, int b) { return queries[a][0] > queries[b][0]; });

        vector<int> answer(queries.size());
        int next = 0;
        for (int index : order) {
            int x = queries[index][0], y = queries[index][1];
            while (next < n && pairs[next].first >= x) {
                auto [a, b] = pairs[next++];
                int rank = lower_bound(ys.begin(), ys.end(), b) - ys.begin();  // 0 = smallest
                raise(distinct - rank, a + b);  // flipped. a + b <= 2 * 10^9 fits in int
            }
            int atLeastY = ys.end() - lower_bound(ys.begin(), ys.end(), y);  // distinct values >= y
            answer[index] = prefixMax(atLeastY);
        }
        return answer;
    }
};

int main() {
    Solution solution;
    vector<int> a = {4, 3, 1, 2}, b = {2, 4, 9, 5};
    vector<vector<int>> queries = {{4, 1}, {1, 3}, {2, 5}};
    assert((solution.maximumSumQueries(a, b, queries) == vector<int>{6, 10, 7}));
    vector<int> big = {1000000000};
    vector<vector<int>> one = {{1, 1}};
    assert((solution.maximumSumQueries(big, big, one) == vector<int>{2000000000}));  // largest sum
    vector<int> same = {2, 2}, other = {1, 5};
    vector<vector<int>> ties = {{2, 5}, {2, 1}, {3, 1}, {1, 6}};
    assert((solution.maximumSumQueries(same, other, ties) == vector<int>{7, 7, -1, -1}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n + q log q) to sort, plus O((n + q) log n) for compression lookups and tree work. O(n + q) space.

**Edge cases:** no pair passes (-1); equal `nums1` values, which must all be added before the query; a `y` above every `nums2`.

**Follow-up:** "Can you do it without a tree?" Yes, with a [monotonic stack](12-monotonic-stack.md) of `(nums2, sum)` in which, from bottom to top, `nums2` rises and sum falls. A new pair whose `nums2` is not above the top is useless: its `nums1` is not larger either, so the top is at least as good. Otherwise, pop entries with a sum not above the new sum, then push. Binary search the first `nums2 >= y`.

### P5. Parallel binary search (Classic, Advanced)

**Problem:** There are `n` islands. Bridge `i` (counting from 1) opens on day `i`. For each query `(x, y, need)`, two friends start on islands `x` and `y`. Find the first day on which the islands that at least one of them can reach number at least `need`, or -1. Day 0 has no bridges.

**Example:** `n = 5`, bridges `0-1, 2-3, 1-2, 3-4`, queries `(0,2,4) (0,4,3) (1,3,5)` give `[2,1,4]`. For the first query, on day 2 the friends have `{0,1}` and `{2,3}`, which is 4 islands.

**Pattern:** Parallel binary search, Union-Find

**How to recognize it:** Each answer is a day. Reach never shrinks as bridges open, so the test "reach >= need on day t" is monotone. One merge can satisfy queries that are hard to find at that moment, because a query depends on two groups at once.

**Brute force:** For each query, build a new Union-Find and add bridges until the test passes: about O(q * (n + m)).

**Key idea:** Give every query its own range `[lo, hi]` of possible days. Use `hi = m + 1` to mean "never". In each round, file each open query under its middle day. Replay the bridges once from an empty Union-Find, and test each query when the replay reaches its day.

**Dry run:** `m = 4`, so every range starts as `[0,5]`. "r" is the reach on the middle day.

| Round | (0,2,4) | (0,4,3) | (1,3,5) |
|---|---|---|---|
| 1 | day 2, r = 4, yes: `[0,2]` | day 2, r = 3, yes: `[0,2]` | day 2, r = 4, no: `[3,5]` |
| 2 | day 1, r = 3, no: `[2,2]` | day 1, r = 3, yes: `[0,1]` | day 4, r = 5, yes: `[3,4]` |
| 3 | finished: 2 | day 0, r = 2, no: `[1,1]` | day 3, r = 4, no: `[4,4]` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct DSU {  // Union-Find, also called disjoint set union
    vector<int> parent, size;
    DSU(int n) : parent(n), size(n, 1) { iota(parent.begin(), parent.end(), 0); }
    int find(int x) {
        while (parent[x] != x) x = parent[x] = parent[parent[x]];
        return x;
    }
    void unite(int a, int b) {
        a = find(a), b = find(b);
        if (a == b) return;
        if (size[a] < size[b]) swap(a, b);
        parent[b] = a;
        size[a] += size[b];
    }
    int reach(int x, int y) {
        int a = find(x), b = find(y);
        return a == b ? size[a] : size[a] + size[b];  // never count a group twice
    }
};

// queries[i] = {x, y, need}
vector<int> earliestDays(int n, const vector<pair<int, int>>& bridges, const vector<array<int, 3>>& queries) {
    int m = bridges.size(), q = queries.size();
    vector<int> lo(q, 0), hi(q, m + 1);  // m + 1 stands for "never"
    while (true) {
        vector<vector<int>> askOn(m + 1);  // askOn[day] = queries whose middle is that day
        bool anyOpen = false;
        for (int i = 0; i < q; i++) {
            if (lo[i] == hi[i]) continue;
            askOn[(lo[i] + hi[i]) / 2].push_back(i);  // the middle is below hi, so at most m
            anyOpen = true;
        }
        if (!anyOpen) break;

        DSU islands(n);  // every round replays from day 0
        for (int day = 0; day <= m; day++) {
            if (day > 0) islands.unite(bridges[day - 1].first, bridges[day - 1].second);
            for (int i : askOn[day]) {
                auto [x, y, need] = queries[i];
                if (islands.reach(x, y) >= need) hi[i] = day;
                else lo[i] = day + 1;
            }
        }
    }
    for (int& day : lo)
        if (day == m + 1) day = -1;
    return lo;
}

int main() {
    vector<pair<int, int>> bridges = {{0, 1}, {2, 3}, {1, 2}, {3, 4}};
    assert((earliestDays(5, bridges, {{0, 2, 4}, {0, 4, 3}, {1, 3, 5}}) == vector<int>{2, 1, 4}));
    assert((earliestDays(2, {}, {{0, 1, 2}, {0, 0, 2}}) == vector<int>{0, -1}));  // no bridges
    assert((earliestDays(5, bridges, {{3, 3, 1}, {0, 1, 6}}) == vector<int>{0, -1}));
    cout << "All tests passed\n";
}
```

**Complexity:** There are about log2(m + 2) rounds, because every range halves. One round costs almost O(n + m + q), since each Union-Find step is almost O(1). So the time is almost O((n + m + q) log m). The space is O(n + m + q).

**Edge cases:** `x == y`; a query already true on day 0; a query that is never true; no bridges at all.

**Follow-up:** "Why not one sweep?" A merge raises the reach of every query that touches the two groups. Retesting them all can cost about `q * m` tests. Parallel binary search makes about `q log m`.

## Common pitfalls

1. **Losing the original positions.** Sorting `queries` itself returns the answers shuffled. Fix: sort an array of indices, and write `answer[index]`.

2. **`if` instead of `while` when adding items.** Many items may start to qualify between two neighboring queries.

3. **`<=` where the problem says "strictly less".** In P3 an equal value does **not** qualify. Copy the comparison from the statement, and test a query equal to an item.

4. **Sweeping in the wrong direction.** For `item >= x`, sorting upwards would force you to **remove** items. Sort downwards, as in P4.

5. **Asking a max Fenwick tree for too much.** It cannot lower a value, remove an item, or subtract two prefixes. For a suffix, flip the positions. Otherwise use a [segment tree](../12-advanced-data-structures/01-segment-tree.md).

6. **Sorting away the order of time.** With updates between queries, sorting by value lets a query see a later update. Fix: use CDQ, or answer online.

7. **Reusing state between rounds of parallel binary search.** Each round must replay from an **empty** structure. Also give "never" its own value (`m + 1`).

8. **Path compression in a rollback Union-Find.** It changes parents that you did not record, so the undo leaves wrong parents. Use union by size alone.

## Practice list

- [ ] [Longest Subsequence With Limited Sum](https://leetcode.com/problems/longest-subsequence-with-limited-sum/) (LeetCode 2389, Easy): sort the numbers, then sweep the sorted queries while adding the smallest ones.
- [ ] [Count Zero Request Servers](https://leetcode.com/problems/count-zero-request-servers/) (LeetCode 2747, Medium): sort queries by time and slide a window over the sorted logs.
- [ ] [Checking Existence of Edge Length Limited Paths](https://leetcode.com/problems/checking-existence-of-edge-length-limited-paths/) (LeetCode 1697, Hard): sort edges and limits, then Union-Find.
- [ ] [Minimum Interval to Include Each Query](https://leetcode.com/problems/minimum-interval-to-include-each-query/) (LeetCode 1851, Hard): heap ordered by interval size, with lazy deletion.
- [ ] [Maximum XOR With an Element From Array](https://leetcode.com/problems/maximum-xor-with-an-element-from-array/) (LeetCode 1707, Hard): sort by the limit and insert numbers into a binary trie.
- [ ] [Closest Room](https://leetcode.com/problems/closest-room/) (LeetCode 1847, Hard): add rooms from large to small into a set of ids.
- [ ] [Find Building Where Alice and Bob Can Meet](https://leetcode.com/problems/find-building-where-alice-and-bob-can-meet/) (LeetCode 2940, Hard): park each query at its right index, then use a min-heap of needed heights.
- [ ] [Number of Good Paths](https://leetcode.com/problems/number-of-good-paths/) (LeetCode 2421, Hard): activate nodes by value and count equal values per group.

## Interview questions

<details>
<summary><strong>Q1. What does it mean to process queries offline, and when can you not do it?</strong></summary>

It means that I read all the queries first and answer them in an order that I choose, then return the answers in the original order. I cannot do it when a query depends on an earlier answer, or when queries arrive one call at a time. If updates are mixed with queries, I must also respect their order in time.

</details>

<details>
<summary><strong>Q2. For "best beauty with price at most q", would you sort the queries or binary search each one?</strong></summary>

Both cost O((n + q) log n) when q is close to n. Binary search over prefix maximums also works online, so I would pick it if queries may arrive later. The sweep wins when the state is costly to save for every prefix, such as a Union-Find.

</details>

<details>
<summary><strong>Q3. How do you handle a query with two conditions?</strong></summary>

I sort by one condition, so that the sweep guarantees it. I put the added items into a structure indexed by the other value, usually a Fenwick tree over compressed values. If the sorted condition is a minimum, I sweep downwards. If the tree condition is a minimum, I flip the positions.

</details>

<details>
<summary><strong>Q4. How is parallel binary search faster than binary searching each query on its own?</strong></summary>

On its own, every test replays the steps from the start. In parallel, one replay serves the current test of every query. There are about log T rounds, so about log T replays instead of about q * log T. The price is that all queries must be known up front. As in any binary search, the test must be monotone.

</details>
