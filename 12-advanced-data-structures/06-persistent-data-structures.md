# Persistent Data Structures

> **Level:** Expert · **Priority:** T3 · **Time:** 180 min · **Read first:** [Segment tree](01-segment-tree.md), [Prefix sums](../05-core-patterns/06-prefix-sums.md) · **Next:** [Order statistics and policy-based trees](07-order-statistics-and-pbds.md)

A persistent data structure keeps all its old versions. After a change, you can still read how it looked before. This chapter shows how to do that without copying everything, and how old versions answer hard range questions such as "what is the k-th smallest value between positions l and r?".

## Quick revision

- **Persistent:** a change creates a new **version**, and old versions stay readable. (It does not mean "saved to disk" here.)
- **Partial persistence:** read any version, change only the newest. **Full persistence:** change any version.
- **Path copying:** never edit an old node. Copy the path to the change, and share everything else.
- **Persistent stack:** a version is a top pointer. Push adds one node, pop adds none. Both are O(1).
- **Persistent segment tree:** one root per version. An update adds O(log n) nodes.
- **Fat node method:** each cell keeps its own history of (version, value). Read with binary search.
- **k-th smallest in a range:** version i is a counting tree of the first i elements. `roots[r + 1]` minus `roots[l]` counts positions l to r.
- Walk both trees together. If the left half holds at least k values, go left. Otherwise subtract that count from k and go right.
- Compress the values first: one leaf per distinct value.
- Keep nodes in a `vector` and use indexes as pointers.
- Memory: about 2n nodes for a first build, plus about log2(n) + 1 per update.
- **Persistent trie:** path copying on a trie, for "best XOR with x among positions l to r".
- If all queries are known in advance, an offline solution is often simpler.

## How to recognize it

Ask these questions.

1. Does the problem ask about an **earlier state**: a snapshot, a version number, a time, or "after the first i operations"? Or can the answer for a range come from **two prefix states**?
2. Is each change small, compared with the whole structure?
3. Is copying the whole structure for each state too slow or too big?
4. Must you answer **online**? Online means each answer is needed before you see the next query.

If questions 1 to 3 are all yes, persistence fits. If the answer to question 4 is no, you can often avoid it by reordering the queries.

| Words in the problem | What they tell you |
|---|---|
| "snapshot", "the value at `snap_id`" | A history per cell, then binary search |
| "the value of this key at time t", times only increase | A history per key, then binary search |
| "apply the operation to version v and create a new version" | Versions branch: path copying |
| "go back to version v and continue", "keep the old one unchanged" | Full persistence: path copying |
| "k-th smallest between positions l and r", many queries | Persistent segment tree over values |
| "how many values at most x between l and r", answered online | The same tree (or a merge sort tree: a segment tree with a sorted list in each node) |
| "maximum XOR with x among positions l to r" | Persistent binary trie |
| "values on the path from the root to node u" | One version per tree node, built from the parent's version |
| "the next query depends on the previous answer" | Online, so you cannot reorder the queries |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Only the current state is asked about | [Segment tree](01-segment-tree.md) or [Fenwick tree](03-fenwick-tree.md) | Old versions are never read, so you can change nodes in place. |
| Range sum or minimum, array never changes | [Prefix sums](../05-core-patterns/06-prefix-sums.md) or a [sparse table](04-sparse-table-and-rmq.md) | No versions are needed. |
| All queries are given up front | [Offline query processing](../05-core-patterns/20-offline-query-processing.md) | Often you can sort the queries and keep only one live structure. |
| You only undo the latest change, then forget it | A [stack](../03-linked-lists-stacks-queues/05-stack-from-zero.md) of old values | You never return to a version after you undo it. |
| k-th smallest of the whole array, asked once | [Quickselect](../04-sorting-searching/03-quick-sort-and-quickselect.md) | O(n) on average, with nothing built in advance. |
| k-th smallest while elements change | A [Fenwick tree](03-fenwick-tree.md) of counting trees, or an offline method | One change affects every later prefix version. |

## 1. The idea in plain English

Think of a binder of recipes with an index page. You want to change one recipe, but you must keep the old binder too. You do not photocopy every page. You write one new recipe page and one new index page. The new index points to the new recipe and to all the other old pages.

Here is the same thing with an array.

```text
version 0:  [5, 2, 7, 4]
version 1:  [5, 2, 1, 4]    set position 2 to 1, starting from version 0
version 2:  [9, 2, 1, 4]    set position 0 to 9, starting from version 1
version 3:  [5, 2, 7, 10]   set position 3 to 10, starting from version 0 again
```

A **version** is one state of the structure. A normal structure keeps only the newest state. A **persistent** one keeps them all.

Version 3 starts from version 0, not from version 2. So the versions form a tree:

```text
v0 --> v1 --> v2
 |
 +---> v3
```

- **Partial persistence:** you may read every version, but you change only the newest. The versions form a straight line.
- **Full persistence:** you may change any version. The versions form a tree, as above.

The slow way stores each version as a full copy. With n = 100,000 and 100,000 changes, that is 10 billion stored numbers, and almost all are repeats.

| Method | Cost of one change | Cost of reading one old value | Which versions can you change |
|---|---|---|---|
| Full copy | O(n) time and space | O(1) | Any |
| Fat node: a history per cell (section 5) | O(1) amortized time and space | O(log c), where c is the number of changes to that cell | Only the newest, in its simple form |
| Path copying in a segment tree (section 3) | O(log n) time and space | O(log n) | Any |

**Amortized** O(1) means that a single step can be slow, but the average over many steps is O(1). Appending to a `vector` works like that.

## 2. A persistent list and stack

The simplest persistent structure is a stack made of [linked list](../03-linked-lists-stacks-queues/01-singly-linked-list.md) nodes. There is one rule: **a node never changes after you create it.**

- A version is only a pointer to its top node.
- **Push** creates one new node. It points to the old top.
- **Pop** creates nothing. The new version points to the second node.

```text
v0 = empty               v0: (empty)
v1 = push(v0, 10)        v1: 10
v2 = push(v1, 20)        v2: 20 -> 10
v3 = push(v2, 30)        v3: 30 -> 20 -> 10
v4 = pop(v2)             v4: 10              (v2 is still 20 -> 10)
v5 = push(v1, 40)        v5: 40 -> 10
```

There are only four nodes in memory. The versions share them:

```text
v3 ----> [30] ----> [20] ----> [10] ----> end
                     ^          ^ ^
v2 ------------------+          | |
v1, v4 -------------------------+ |
v5 ----> [40] --------------------+
```

Sharing is safe because no node ever changes. If push or pop edited a node, several versions would change at once.

**Changing a node in the middle.** Take the list `30 -> 20 -> 10` and change `20` to `25`. You cannot edit the node `20`. You also cannot redirect `30`, because older versions use it. So you copy every node from the head down to the changed one:

```text
old:  [30]  ----> [20] ----> [10]
new:  [30'] ----> [25] ------^        [10] is shared
```

This is **path copying**: copy the path from the entry point to the change, and share the rest. In a list the path can have n nodes. In a balanced tree it has only about log n.

The full stack class is [P1](#p1-persistent-stack-classic-easy).

## 3. Path copying in a tree, drawn

A [segment tree](01-segment-tree.md) is a binary tree. Each node stores a summary of one range of the array, here the sum. The root covers everything, and each leaf covers one position.

Take `[5, 2, 7, 4]` and set position 2 to 1. Only three nodes have a range that contains position 2: the leaf, its parent and the root. Make new copies of those three. Share everything else.

```mermaid
graph TD
  R0["v0 root, 0..3: sum 18"] --> L["0..1: sum 7"]
  R0 --> M["2..3: sum 11"]
  L --> A["position 0: 5"]
  L --> B["position 1: 2"]
  M --> C["position 2: 7"]
  M --> D["position 3: 4"]
  R1["v1 root, 0..3: sum 12 (new)"] --> L
  R1 --> M1["2..3: sum 5 (new)"]
  M1 --> C1["position 2: 1 (new)"]
  M1 --> D
```

Start at the `v0` root and you see the old array. Start at the `v1` root and you see the new one. So a version is nothing more than a root.

**Where the nodes live.** Keep all nodes in one `vector`, and use an index in place of a pointer. This is called a **node pool**. You never call `new` or `delete`, and the whole pool is freed together.

**The state after every operation.** The first build creates 7 nodes, numbered 0 to 6. Children are created before their parent.

```text
node:      0     1     2      3     4     5      6
range:     0     1     0..1   2     3     2..3   0..3
sum:       5     2     7      7     4     11     18
children:  -     -     0,1    -     -     3,4    2,5
```

| Operation | Result | The new version holds | New nodes (sum, children) | Nodes in total |
|---|---|---|---|---|
| `build([5,2,7,4])` | version 0, root 6 | `[5, 2, 7, 4]` | nodes 0 to 6 | 7 |
| `update(0, 2, 1)` | version 1, root 9 | `[5, 2, 1, 4]` | 7 (1), 8 (5: 7,4), 9 (12: 2,8) | 10 |
| `update(1, 0, 9)` | version 2, root 12 | `[9, 2, 1, 4]` | 10 (9), 11 (11: 10,1), 12 (16: 11,8) | 13 |
| `update(0, 3, 10)` | version 3, root 15 | `[5, 2, 7, 10]` | 13 (10), 14 (17: 3,13), 15 (24: 2,14) | 16 |
| `sum(1, 1, 3)` | 7, which is 2 + 1 + 4 | no new version | none | 16 |
| `sum(0, 1, 3)` | 13, which is 2 + 7 + 4 | no new version | none | 16 |

**How much memory.** A path from the root to a leaf has at most `ceil(log2 n) + 1` nodes. With n = 100,000 and 100,000 updates, that is about 200,000 nodes for the build plus 100,000 times 18. The total is about 2 million nodes. At 16 bytes per node, that is about 32 MB.

The same idea works for any change that follows one path from the root, as in a [binary search tree](../07-trees/06-bst-from-zero.md). Keep the tree balanced, or the path can be long. The full segment tree class is [P3](#p3-persistent-segment-tree-classic-hard).

## 4. Prefix versions: counting inside a range

With [prefix sums](../05-core-patterns/06-prefix-sums.md), the sum of a range is one prefix minus another. Persistence lets you do the same with a **whole tree** in place of one number.

Take `a = [3, 1, 4, 1, 5]`. First **compress** the values: list the distinct values in order, `[1, 3, 4, 5]`, and use each value's position in that list. Then build a **counting tree**: a segment tree with one leaf per distinct value, where each node counts the elements whose value is in its range.

Version i is the counting tree of the first i elements. Each new element costs one new path.

| Version | Element added | Count of 1 | Count of 3 | Count of 4 | Count of 5 |
|---|---|---|---|---|---|
| 0 | none | 0 | 0 | 0 | 0 |
| 1 | 3 | 0 | 1 | 0 | 0 |
| 2 | 1 | 1 | 1 | 0 | 0 |
| 3 | 4 | 1 | 1 | 1 | 0 |
| 4 | 1 | 2 | 1 | 1 | 0 |
| 5 | 5 | 2 | 1 | 1 | 1 |

Now look at positions 1 to 4, which hold `[1, 4, 1, 5]`. Take version 5 and subtract version 1, node by node:

```text
                     values 1..5:  5 - 1 = 4
                    /                       \
        values 1..3:  3 - 1 = 2        values 4..5:  2 - 0 = 2
          /              \                /              \
   value 1: 2 - 0 = 2  value 3: 1 - 1 = 0  value 4: 1 - 0 = 1  value 5: 1 - 0 = 1
```

You get the counting tree of exactly those four elements, without ever building it. You compute a node's difference only when you visit it.

In general, for positions l to r (counted from 0, both included), the count in any node is `count in roots[r + 1]` minus `count in roots[l]`. This works because all versions have the **same shape**: each node in one version has a partner with the same value range in every other version.

## 5. The fat node method

Path copying makes new nodes. The **fat node** method keeps the nodes and makes each one "fatter": every cell stores a list of all its values, each with the version that wrote it.

```text
position 0:  (version 0, 5)  (version 2, 9)
position 1:  (version 0, 2)

read position 0 at version 1:  last entry with version <= 1  ->  5
read position 0 at version 2:  last entry with version <= 2  ->  9
```

The version numbers in a list only increase, so you find the right entry with [binary search](../04-sorting-searching/06-binary-search-basics.md). A write costs one new entry.

**When it applies:** versions form a straight line, and you read single cells. [Snapshot Array](#p2-snapshot-array-leetcode-1146-medium) is exactly this method.

**Where it breaks:**

- **Branches.** In section 1, version 3 was made from version 0. "Last entry with version <= 3" would find the 9 that version 2 wrote at position 0. The correct value in version 3 is 5. A bigger number no longer means "later on the same branch". Full persistence needs much more machinery.
- **Questions over many cells.** The sum of m cells at an old version needs m binary searches. A persistent segment tree reads only O(log n) nodes.

## 6. Persistent trie

A [trie](../07-trees/13-trie.md) is a tree where each step down reads one character, or one bit of a number. You make it persistent in the same way: an insert copies only the nodes on its own path. Each node also stores how many numbers pass through it.

**When it applies:** "the maximum XOR of x with a number among positions l to r". Version i holds the first i numbers. A branch is usable if its count in version `r + 1` minus its count in version `l` is above 0.

**Tiny example:** `a = [3, 10, 5, 2]` and `x = 5`. Positions 0 to 3 give 15, because `5 XOR 10 = 15`. Positions 2 to 3 hold only 5 and 2, so the answer is 7, from `5 XOR 2`.

A bit of `x XOR y` is 1 when the two bits differ. To make XOR large, you want each bit of the answer to be 1, starting from the highest bit. So at each level you go to the **opposite** bit of x, if that branch is usable. Otherwise you take the other one.

For positions 2 to 3 and `x = 0101`: at bit 3, neither `0101` nor `0010` has the wanted 1, so that answer bit is 0. At bits 2, 1 and 0, the number `0010` has the wanted bit each time. The answer is `0111`, which is 7.

The code is the walk of [P4](#p4-k-th-smallest-value-in-a-range-classic-hard), with bits in place of value halves. With B bits per number, an insert and a query each take O(B) time. Each insert adds B + 1 nodes, so n numbers use O(n x B) space.

## 7. Solved problems

### P1. Persistent stack (Classic, Easy)

**Problem:** Build a stack that keeps every version. `push(v, x)` and `pop(v)` start from version `v`, leave it unchanged, and return the number of a new version. Version 0 is the empty stack.

**Example:** `v1 = push(0, 10)`, `v2 = push(v1, 20)`, `v3 = pop(v2)`. Now `top(v3)` is 10 and `top(v2)` is still 20.

**Pattern:** Data structure implementation

**How to recognize it:** Operations name an **old version** to start from, and that version must stay usable. A normal stack destroys its past.

**Brute force:** Copy the whole stack for every new version. Each operation then costs O(n) time and space.

**Key idea:** A stack changes only at the top. So a version is just the index of its top node, and all nodes below are shared.

**Dry run:** the calls of section 2 create four nodes, written as (value, next): n0 (10, none), n1 (20, n0), n2 (30, n1) and n3 (40, n0). The tops of versions 1 to 5 are n0, n1, n2, n0 and n3. `pop(2)` creates no node.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class PersistentStack {
    struct Node { int value, next, size; };  // next is -1 at the bottom
    vector<Node> nodes;
    vector<int> heads{-1};  // heads[v] is the top node of version v, -1 means empty

    int newVersion(int head) {
        heads.push_back(head);
        return (int)heads.size() - 1;
    }

public:
    int push(int version, int value) {
        int below = heads.at(version);
        nodes.push_back({value, below, size(version) + 1});
        return newVersion((int)nodes.size() - 1);
    }
    // Popping an empty version gives a new version that is also empty.
    int pop(int version) {
        int head = heads.at(version);
        return newVersion(head == -1 ? -1 : nodes[head].next);
    }
    optional<int> top(int version) const {
        int head = heads.at(version);
        if (head == -1) return nullopt;
        return nodes[head].value;
    }
    int size(int version) const {
        int head = heads.at(version);
        return head == -1 ? 0 : nodes[head].size;
    }
    bool empty(int version) const { return heads.at(version) == -1; }
    int nodeCount() const { return (int)nodes.size(); }
};

int main() {
    PersistentStack s;
    int v1 = s.push(0, 10), v2 = s.push(v1, 20), v3 = s.push(v2, 30);
    int v4 = s.pop(v2), v5 = s.push(v1, 40);
    assert(s.top(v3) == 30 && s.size(v3) == 3);
    assert(s.top(v4) == 10 && s.top(v2) == 20);  // popping v2 did not change v2
    assert(s.top(v5) == 40 && s.size(v5) == 2);
    assert(s.nodeCount() == 4);
    assert(s.empty(0) && !s.top(0) && s.empty(s.pop(0)));  // empty stack
    assert(s.empty(s.pop(v1)));                            // one element
    cout << "All tests passed\n";
}
```

**Complexity:** `top`, `size` and `empty` take O(1) time. `push` and `pop` take O(1) amortized, because they append to a `vector`. Space is O(m) for m operations, because each adds at most one node and one version.

**Follow-up:** "Make a persistent queue." A queue changes at both ends. One simple way is a persistent array (P3, with a cell for every future push) plus a front index and a back index per version, for O(log n) per operation. The usual two-stack queue loses its amortized bound here, because you can repeat its one slow `pop` from the same old version again and again.

### P2. Snapshot Array ([LeetCode 1146](https://leetcode.com/problems/snapshot-array/), Medium)

**Problem:** Design an array of a given length, filled with zeros. `set(index, val)` writes a value. `snap()` saves the current state and returns its id: 0, then 1, and so on. `get(index, snap_id)` reads a value from a saved state.

**Example:** With length 3: `set(0, 5)`, `snap()` returns 0, `set(0, 6)`, then `get(0, 0)` returns 5.

**Pattern:** Design: data structure, Binary search on index

**How to recognize it:** "Snapshot" and "the value at the time of `snap_id`" ask for old states. Snapshots form a straight line, and each read is one cell. That is the fat node method.

**Brute force:** Copy the array on every `snap`. That is O(length) time and space per snapshot. With 50,000 cells and close to 50,000 snapshots, it is billions of numbers.

**Key idea:** Store a history **per index**: pairs of (snap id, value), added only when that index is written. `get` finds the last pair whose id is at most `snap_id`.

**Dry run:** `current` is the id that the next `snap` will return.

| Call | `current` before | History of index 0 after the call | Returns |
|---|---|---|---|
| `set(0,5)` | 0 | (0,5): the first pair is overwritten, same id | |
| `snap()` | 0 | (0,5) | 0 |
| `set(0,6)` | 1 | (0,5) (1,6) | |
| `set(0,7)` | 1 | (0,5) (1,7) | |
| `snap()`, `snap()` | 1, then 2 | (0,5) (1,7) | 1, then 2 |
| `set(0,8)` | 3 | (0,5) (1,7) (3,8) | |
| `snap()` | 3 | (0,5) (1,7) (3,8) | 3 |
| `get(0,2)` | 4 | the last id at most 2 is 1 | 7 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class SnapshotArray {
    vector<vector<pair<int, int>>> history;  // per index: (snap id, value), ids strictly increase
    int current = 0;

public:
    // The first pair means "0 since the start", so every get finds something.
    SnapshotArray(int length) : history(length, vector<pair<int, int>>{{0, 0}}) {}

    void set(int index, int val) {
        auto& list = history[index];
        if (list.back().first == current) list.back().second = val;  // not saved yet
        else list.push_back({current, val});
    }
    int snap() { return current++; }

    int get(int index, int snap_id) {
        const auto& list = history[index];
        // first entry written after snap_id; the one before it was visible in that snapshot
        auto after = upper_bound(list.begin(), list.end(), make_pair(snap_id, INT_MAX));
        return prev(after)->second;
    }
};

int main() {
    SnapshotArray a(3);
    a.set(0, 5);
    assert(a.snap() == 0);
    a.set(0, 6);
    assert(a.get(0, 0) == 5);
    a.set(0, 7);  // two writes between two snapshots: only the last one counts
    assert(a.snap() == 1);
    assert(a.snap() == 2);  // nothing changed
    a.set(0, 8);
    assert(a.snap() == 3);
    assert(a.get(0, 0) == 5 && a.get(0, 1) == 7 && a.get(0, 2) == 7 && a.get(0, 3) == 8);
    assert(a.get(1, 3) == 0);  // never written

    SnapshotArray one(1);
    assert(one.snap() == 0 && one.get(0, 0) == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** The constructor takes O(length). `set` is O(1) amortized and `snap` is O(1). `get` is O(log s), where s is the history length of that index. Space is O(length + number of `set` calls).

**Follow-up:** "Add `restore(snap_id)`, then continue writing, and keep all snapshots." Now versions branch. Use a persistent segment tree (P3): `restore` makes the saved root the current root, and reads and writes cost O(log n).

### P3. Persistent segment tree (Classic, Hard)

**Problem:** Keep every version of a non-empty integer array. `update(v, i, x)` makes a new version equal to version `v` with position `i` set to `x`. `sum(v, l, r)` returns the sum of positions l to r (both included) in version `v`.

**Example:** Version 0 is `[5, 2, 7, 4]`. After `update(0, 2, 1)`, `sum(1, 1, 3)` is 7 and `sum(0, 1, 3)` is still 13.

**Pattern:** Persistent segment tree

**How to recognize it:** You need range queries **and** updates **and** old versions, possibly with branches. A history per cell cannot add up a range quickly.

**Brute force:** A full copy per version: O(n) time and space per update, and O(n) per sum.

**Key idea:** An update changes only the nodes whose range contains `i`. They form one path. Build new copies of them and reuse every other node.

**Dry run:** `update(0, 2, 1)` with the node numbers of section 3. It goes down 6, 5, 3. At the leaf it creates node 7 with sum 1. Back at range 2..3, it creates node 8 from node 7 and the old node 4: sum 5. Back at the root, it creates node 9 from the old node 2 and node 8: sum 12.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class PersistentSegmentTree {
    struct Node { long long sum; int left, right; };  // a leaf has no children: -1
    int n;
    vector<Node> nodes;
    vector<int> roots;

    int add(long long sum, int left, int right) {
        nodes.push_back({sum, left, right});
        return (int)nodes.size() - 1;
    }
    int join(int left, int right) { return add(nodes[left].sum + nodes[right].sum, left, right); }

    int build(const vector<int>& a, int lo, int hi) {
        if (lo == hi) return add(a[lo], -1, -1);
        int mid = lo + (hi - lo) / 2;
        int left = build(a, lo, mid);  // two statements, so that the node order is fixed
        int right = build(a, mid + 1, hi);
        return join(left, right);
    }
    int change(int old, int lo, int hi, int index, int value) {
        if (lo == hi) return add(value, -1, -1);
        int mid = lo + (hi - lo) / 2;
        Node node = nodes[old];  // a copy, not a reference: the recursion grows the vector
        if (index <= mid) node.left = change(node.left, lo, mid, index, value);
        else node.right = change(node.right, mid + 1, hi, index, value);
        return join(node.left, node.right);
    }
    long long query(int id, int lo, int hi, int l, int r) const {
        if (r < lo || hi < l) return 0;
        if (l <= lo && hi <= r) return nodes[id].sum;
        int mid = lo + (hi - lo) / 2;
        return query(nodes[id].left, lo, mid, l, r) + query(nodes[id].right, mid + 1, hi, l, r);
    }

public:
    explicit PersistentSegmentTree(const vector<int>& a) : n((int)a.size()) {
        assert(n > 0);
        roots.push_back(build(a, 0, n - 1));
    }
    int update(int version, int index, int value) {  // needs 0 <= index < n
        roots.push_back(change(roots.at(version), 0, n - 1, index, value));
        return (int)roots.size() - 1;
    }
    long long sum(int version, int l, int r) const {  // needs 0 <= l <= r < n
        return query(roots.at(version), 0, n - 1, l, r);
    }
    long long get(int version, int index) const { return sum(version, index, index); }
    int nodeCount() const { return (int)nodes.size(); }
    bool consistent() const {  // invariant: a parent is the sum of its two children
        for (const Node& x : nodes)
            if (x.left != -1 && x.sum != nodes[x.left].sum + nodes[x.right].sum) return false;
        return true;
    }
};

int main() {
    PersistentSegmentTree t({5, 2, 7, 4});
    assert(t.nodeCount() == 7 && t.sum(0, 0, 3) == 18);
    assert(t.update(0, 2, 1) == 1 && t.nodeCount() == 10);
    assert(t.sum(1, 1, 3) == 7 && t.sum(0, 1, 3) == 13);
    assert(t.update(1, 0, 9) == 2 && t.sum(2, 0, 3) == 16);
    assert(t.update(0, 3, 10) == 3 && t.sum(3, 0, 3) == 24);  // a branch from version 0
    assert(t.get(3, 0) == 5 && t.get(3, 2) == 7 && t.nodeCount() == 16);

    PersistentSegmentTree single({7});
    assert(single.update(0, 0, -1) == 1 && single.get(0, 0) == 7 && single.get(1, 0) == -1);
    PersistentSegmentTree big({2000000000, 2000000000});
    assert(big.sum(0, 0, 1) == 4000000000LL);  // does not fit in int

    mt19937 rng(2);
    for (int n = 1; n <= 9; n++) {
        vector<vector<int>> model{vector<int>(n, 1)};
        PersistentSegmentTree tree(model[0]);
        int height = 1;  // nodes on the longest path from the root to a leaf
        while ((1 << (height - 1)) < n) height++;
        for (int step = 0; step < 40; step++) {
            int from = (int)(rng() % model.size()), i = (int)(rng() % n);
            vector<int> copy = model[from];
            copy[i] = (int)(rng() % 201) - 100;
            int before = tree.nodeCount();
            tree.update(from, i, copy[i]);
            model.push_back(copy);
            assert(tree.nodeCount() - before <= height && tree.consistent());
            int v = (int)(rng() % model.size());
            for (int l = 0; l < n; l++) {
                long long expected = 0;
                for (int r = l; r < n; r++) {
                    expected += model[v][r];
                    assert(tree.sum(v, l, r) == expected);
                }
            }
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** Building takes O(n) time and space. `update` takes O(log n) time and new space, because it creates one node per level. `sum` takes O(log n) time, as in a normal segment tree. The recursion stack is O(log n). After q updates the total space is O(n + q log n).

**Follow-up:** "Range updates too?" Use [lazy tags](02-segment-tree-lazy-propagation.md), but a push-down must copy the children before it changes them.

### P4. k-th smallest value in a range (Classic, Hard)

**Problem:** An array never changes. Each query gives l, r and k, and asks for the k-th smallest value among positions l to r. Positions start at 0, and k = 1 means the smallest. Queries arrive one at a time.

**Example:** `a = [3, 1, 4, 1, 5]`, query `(1, 4, 3)`. The values are `[1, 4, 1, 5]`, sorted `[1, 1, 4, 5]`, so the answer is 4.

**Pattern:** Persistent segment tree, K-th by counting

**How to recognize it:** "k-th smallest" or "median" of **many arbitrary ranges**, answered online, on a fixed array. The ranges do not slide in order, so a sliding window or two heaps cannot follow them.

**Brute force:** Copy the range and use `nth_element`. That is O(n) on average per query, so O(n x q) in total. With n = q = 100,000, this is about 10 billion steps.

**Key idea:** Build the prefix versions of section 4. At each node, `inLeft` is the number of range elements in the left half of the values. If `k <= inLeft`, the answer is there. If not, skip those `inLeft` smaller elements: go right with `k - inLeft`. Version 0 needs no build: node 0 is an empty subtree, and it is its own left and right child.

**Dry run:** query `(1, 4, 3)`, so we compare version 5 with version 1.

| Node (values) | Left half | Count in left: version 5 - version 1 | k | Decision |
|---|---|---|---|---|
| 1, 3, 4, 5 | 1, 3 | 3 - 1 = 2 | 3 | 3 > 2: go right, k = 3 - 2 = 1 |
| 4, 5 | 4 | 1 - 0 = 1 | 1 | 1 <= 1: go left |
| 4 | leaf | | 1 | answer 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class RangeKthSmallest {
    struct Node { int count, left, right; };
    vector<int> values;              // distinct values, sorted
    vector<Node> nodes{{0, 0, 0}};   // node 0: the empty subtree
    vector<int> roots{0};            // roots[i] counts the first i elements

    int insert(int old, int lo, int hi, int position) {
        Node node = nodes[old];  // a copy: the old version must not change
        node.count++;
        if (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            if (position <= mid) node.left = insert(node.left, lo, mid, position);
            else node.right = insert(node.right, mid + 1, hi, position);
        }
        nodes.push_back(node);
        return (int)nodes.size() - 1;
    }

public:
    explicit RangeKthSmallest(const vector<int>& a) : values(a) {
        sort(values.begin(), values.end());
        values.erase(unique(values.begin(), values.end()), values.end());
        for (int x : a) {
            int position = (int)(lower_bound(values.begin(), values.end(), x) - values.begin());
            roots.push_back(insert(roots.back(), 0, (int)values.size() - 1, position));
        }
    }
    // Needs 0 <= l <= r < n and 1 <= k <= r - l + 1.
    int query(int l, int r, int k) const {
        int before = roots[l], after = roots[r + 1];
        int lo = 0, hi = (int)values.size() - 1;
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            int inLeft = nodes[nodes[after].left].count - nodes[nodes[before].left].count;
            if (k <= inLeft) {
                before = nodes[before].left;
                after = nodes[after].left;
                hi = mid;
            } else {
                k -= inLeft;  // all of those are smaller than the answer
                before = nodes[before].right;
                after = nodes[after].right;
                lo = mid + 1;
            }
        }
        return values[lo];
    }
};

int main() {
    RangeKthSmallest example({3, 1, 4, 1, 5});
    assert(example.query(1, 4, 3) == 4);
    assert(example.query(1, 4, 1) == 1 && example.query(1, 4, 2) == 1);  // duplicates
    assert(example.query(1, 4, 4) == 5);
    assert(example.query(0, 0, 1) == 3);  // range of one element

    RangeKthSmallest same({-7, -7, -7});  // one distinct value: the tree is a single leaf
    assert(same.query(0, 2, 3) == -7);

    mt19937 rng(3);
    for (int round = 0; round < 60; round++) {
        int n = 1 + (int)(rng() % 12);
        vector<int> a(n);
        for (int& x : a) x = (int)(rng() % 11) - 5;
        RangeKthSmallest tree(a);
        for (int l = 0; l < n; l++) {
            for (int r = l; r < n; r++) {
                vector<int> part(a.begin() + l, a.begin() + r + 1);
                sort(part.begin(), part.end());
                for (int k = 1; k <= (int)part.size(); k++) assert(tree.query(l, r, k) == part[k - 1]);
            }
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** Let m be the number of distinct values. Preprocessing takes O(n log n) for the sort and the n inserts. Each query takes O(log m), one step per level. Each insert adds one node per level, so space is O(n log m) when m is at least 2. The recursion stack is O(log m).

**Follow-up:** "Count the values at most x in positions l to r." Find the largest distinct value that is at most x (if there is none, the answer is 0). Walk to its leaf in both versions. Each time you go right, add the left child's difference. At the end, add the leaf's difference. It is O(log m).

## Common pitfalls

1. **Editing an old node.** `nodes[old].count++` changes every version that shares the node. Copy the node, edit the copy, and append it.
2. **Holding a reference into the pool.** After `Node& node = nodes[old];`, a recursive `push_back` can move the vector's data, and the reference then points to freed memory. Take a copy, or use indexes.
3. **Sizing the pool like a normal segment tree.** `4 * n` nodes are too few after many updates. A growing `vector` avoids guessing the size.
4. **Off by one in the prefix versions.** `roots[0]` is the empty prefix, so there are n + 1 roots. Positions l to r are `roots[r + 1]` minus `roots[l]`. Subtracting `roots[l + 1]` loses `a[l]`.
5. **A wrong k-th walk.** The decision needs the **difference** between the two left children. When you go right, you must also subtract that difference from k.
6. **Two history entries with the same snapshot id.** Overwrite the last pair instead. If the new value is smaller, a second pair breaks the sorted order, and then binary search is not valid.
7. **The wrong binary search.** `get` needs the last entry with id **at most** `snap_id`. `lower_bound` on the id finds the first entry **at or after** it. Use `upper_bound`, then step back one.

## Practice list

- [ ] [Time Based Key-Value Store](https://leetcode.com/problems/time-based-key-value-store/) (LeetCode 981, Medium): one history per key, then binary search the timestamp.
- [ ] [Online Election](https://leetcode.com/problems/online-election/) (LeetCode 911, Medium): save the leader after each vote, then binary search the time.
- [ ] [Range Frequency Queries](https://leetcode.com/problems/range-frequency-queries/) (LeetCode 2080, Medium): a position list per value is enough.
- [ ] [Online Majority Element In Subarray](https://leetcode.com/problems/online-majority-element-in-subarray/) (LeetCode 1157, Hard): in the counting trees, follow the half whose count reaches `threshold`.
- [ ] [Maximum XOR With an Element From Array](https://leetcode.com/problems/maximum-xor-with-an-element-from-array/) (LeetCode 1707, Hard): a persistent trie over the sorted numbers, or sort the queries.
- [ ] [Maximum Genetic Difference Query](https://leetcode.com/problems/maximum-genetic-difference-query/) (LeetCode 1938, Hard): one trie version per tree node, or insert and remove during a DFS.

## Interview questions

<details>
<summary><strong>Q1. Why does an update in a persistent segment tree cost only O(log n) space?</strong></summary>

Only the nodes whose range contains the changed position get a new summary. They form one path from the root to a leaf, with O(log n) nodes. I copy that path and point to the old subtrees everywhere else. This is safe because I never edit an old node.

</details>

<details>
<summary><strong>Q2. Why may you subtract two versions to find the k-th smallest in a range?</strong></summary>

Version i counts the first i elements by value, and all versions have the same shape. So for any node, the count in version r + 1 minus the count in version l is the number of elements from positions l to r in that value range. With that number for the left child, I know which side holds the answer.

</details>

<details>
<summary><strong>Q3. How do you free the memory of one old version?</strong></summary>

I cannot simply delete its nodes, because other versions share them. With a node pool, everything is freed together at the end. To drop single versions I need reference counts, for example with `shared_ptr`, so that a node is freed when its last user disappears. The risk is that destroying a very long chain of such nodes recursively can overflow the stack.

</details>

<details>
<summary><strong>Q4. Would you use a persistent tree if all queries were known in advance?</strong></summary>

Often not. I would first try to sort the queries and sweep once with a Fenwick tree or a segment tree, which uses less memory. I need persistence when queries arrive online, or when new versions branch from old ones.

</details>
