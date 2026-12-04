# B-Trees and B+ Trees

> **Level:** Advanced · **Priority:** T2 · **Time:** 150 min · **Read first:** [Binary search trees from zero](06-bst-from-zero.md) · **Next:** [Heaps and priority queues from zero](11-heap-from-zero.md)

A B-tree is a balanced search tree with many keys in each node, made for data on disk. Its variant, the B+ tree, is the usual structure behind database indexes (structures that find rows fast), so interviewers ask about it when they talk about storage.

## Quick revision

- A disk (or SSD) transfers a whole block, called a **page**, in one read. Reading pages costs far more than comparing keys in memory.
- So make a node as big as a page. Many children per node (high **fan-out**) gives a very short tree.
- **B-tree of minimum degree t** (t >= 2): every node has at most `2t - 1` keys. Every node except the root has at least `t - 1` keys.
- A non-leaf node with k keys has exactly `k + 1` children. All leaves are at the same depth.
- Height is at most `log_t((n + 1) / 2)`, counted in edges, so search, insert and delete read O(log_t n) pages.
- **Insert:** on the way down, **split** every full child before you enter it. Put the new key in a leaf.
- **Delete:** on the way down, make sure the child you enter has at least t keys. **Borrow** from a sibling through the parent, or **merge** with a sibling.
- To delete a key in a non-leaf node, replace it with its **predecessor** or **successor**, or merge its two children around it.
- The tree grows only when the **root** splits, and shrinks only when the root runs out of keys.
- **B+ tree:** all records are in the leaves, which are linked. Non-leaf nodes hold only keys that guide the search.
- A B+ **range scan** is one walk down, then a walk along the leaf links.
- In a B+ tree, a leaf split **copies** a key up and a non-leaf split **moves** it up.
- A **2-3-4 tree** is a B-tree with t = 2, and it maps to a red-black tree. A **2-3 tree** has 1 or 2 keys per node.

## How to recognize it

Ask these four questions. If all four answers are yes, think of a B+ tree (or a B-tree).

1. Is the data too big for memory, or stored where one read brings a whole block (disk, SSD, remote storage)?
2. Do the questions depend on sorted order, such as ranges, "the next key" or sorted output?
3. Does the data change while you query it?
4. Must every lookup and update stay fast in the worst case?

You will rarely code a B-tree in a coding round. Expect "how does an index work?", a design question, or "draw the tree after these inserts".

| Words in the question | What they tell you |
|---|---|
| "database index", "primary key lookup" | B+ tree |
| "range query", `BETWEEN`, `ORDER BY`, "all rows from date A to date B" | B+ tree: find the start, then walk the linked leaves |
| "data does not fit in memory", "minimize disk reads", "page", "block" | High fan-out: B-tree family |
| "minimum degree t", "order m", "node split" | Apply the B-tree rules by hand |
| "2-3 tree", "2-3-4 tree" | Small B-trees: see [section 8](#8-2-3-trees-and-2-3-4-trees) |

How the choices compare, counted in page reads (n keys, B keys per page, k results):

| Structure | Exact search | Insert | Range of k keys |
|---|---|---|---|
| Hash index | O(1) average | O(1) average | Reads everything: there is no order |
| Balanced binary tree, one node per page | O(log2 n) | O(log2 n) | O(log2 n + k) |
| B-tree or B+ tree | O(log_B n) | O(log_B n) | O(log_B n + k/B) |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| A coding problem that needs sorted data in memory | [`std::set` and `std::map`](../05-core-patterns/19-ordered-set-patterns.md) | They are ready to use and balanced. |
| "Implement a balanced binary tree" | [AVL tree](07-avl-tree.md) or [red-black tree](08-red-black-tree.md) | Each node has one key and two children. |
| Only exact lookups | [Hash table](../02-arrays-strings-hashing/03-hash-tables-from-zero.md) | O(1) on average, and order is not needed. |
| Only the smallest or largest item | [Heap](11-heap-from-zero.md) | Less code, stored in one array. |
| A huge file sorted once | [External sorting](../04-sorting-searching/09-external-sorting-and-sorting-networks.md) | No updates are needed. |
| Sums or minimums over index ranges | [Segment tree](../12-advanced-data-structures/01-segment-tree.md) | A range scan visits every item. A segment tree stores ready answers for blocks. |
| Far more writes than reads on disk | An LSM tree (it buffers writes in memory, then writes sorted files) | It avoids updating pages in place on every write. |

## 1. Why disks need wide trees

Think of books in a far basement. Each trip is slow, so you bring back a whole box. A disk works the same way. It transfers a **page** (a fixed-size block, often 4 to 16 KB) at a time. Reading 8 bytes costs about as much as reading the whole page. So count **page reads**, not comparisons.

**A cost example.** You have 1 billion keys. Say one page read takes 10 ms.

- A perfectly balanced **binary** tree has 30 levels, because 2^30 - 1 is just over 1 billion. If each node on the path is on a different page, one search is 30 reads: 300 ms.
- A **B-tree** with t = 250 has up to 499 keys and 500 children per node. With 8-byte keys and 8-byte child pointers, that is 7,992 bytes, which fits in an 8 KB page. With 1 billion keys it has exactly 4 levels. One search is 4 reads: 40 ms.

The small top levels usually stay cached in memory, so even fewer reads reach the disk.

## 2. B-tree rules

Here is a B-tree with `t = 2`:

```text
                 [40]
           /             \
        [20]             [60]
       /    \           /    \
    [10]    [30]     [50]    [70 80 90]
```

The **minimum degree** `t` is a number you choose, at least 2. (The **degree** of a node is its number of children.) The rules:

1. Keys inside a node are sorted.
2. Every node has **at most** `2t - 1` keys. A node with that many is **full**.
3. Every node except the root has **at least** `t - 1` keys. The root has at least 1 key, unless the tree is empty.
4. A **leaf** has no children. Any other node with k keys has exactly `k + 1` children.
5. The keys in child i lie between key `i - 1` and key `i` of the node. The first child holds keys below the first key, the last child keys above the last one.
6. All leaves are at the same depth.

So a non-root, non-leaf node has between t and 2t children. In the picture, t = 2, so each node holds 1 to 3 keys.

Some books use the **order** m instead: the **most** children a node may have. A tree with minimum degree t has order 2t.

**Why the tree stays short.** Count the fewest keys in a tree of height h (h edges from root to leaf). The root has 1 key and 2 children. Depth 1 has at least 2 nodes, depth 2 at least 2t, and depth d at least `2 * t^(d-1)`. Each of those nodes has at least `t - 1` keys:

```text
n >= 1 + (t - 1) * 2 * (1 + t + ... + t^(h-1))  =  1 + 2 * (t^h - 1)  =  2 * t^h - 1
```

So `h <= log_t((n + 1) / 2)`.

## 3. Search

Search is like in a BST, with more directions.

1. In the current node, find the first key that is at least your target.
2. If it equals the target, you are done.
3. Otherwise go to the child just before that key (the last child, if every key is smaller). In a leaf, the target is absent.

In the tree above, search for 70: at `[40]`, 70 is larger, so take the right child. At `[60]`, go right again. The leaf `[70 80 90]` holds 70. That is 3 page reads.

## 4. Insert: split full nodes

A new key always goes into a **leaf**. The problem is a full leaf. The fix is a **split**: cut a full node into two halves and move its middle key (the **median**) into the parent.

Splitting a full child with t = 2:

```text
before:        [20]                 after:        [20 40]
              /    \                             /   |   \
          [10]     [30 40 50]                [10]  [30]   [50]
```

The left half keeps `t - 1` keys, the right half gets `t - 1` keys, and the median goes up. If the node has children, the first t go left and the last t go right.

The parent needs a free slot for the median. So on the way **down**, split every full child **before** you enter it. Then the parent is never full, and one pass is enough.

A full **root** has no parent. So you first put an empty new root above it, then split. This is the only way a B-tree gets taller. [P1](#p1-b-tree-insert-and-search-classic-medium) shows it at the inserts of 40 and 90.

Another method inserts first and splits upward when a node overflows. It can build a different tree, so say which method you use. That method works for any order m: a node that reaches m keys splits and sends a middle key up. Every non-root node then keeps at least `ceil(m / 2) - 1` keys.

## 5. Delete: borrow and merge

Removing a key can leave a node with fewer than `t - 1` keys. The fix again happens on the way down: **before you enter a child, make sure it has at least t keys**. Then it can safely lose one.

### Case 1: the key is in a leaf

Remove it. The rule above guarantees that the leaf can spare it (or it is the root).

### Case 2: the key is lower down, and the next child has only t - 1 keys

**2a. Borrow**, if a neighbor sibling (just left or right of the child) has at least t keys. A key cannot jump across, because the order would break. It **rotates through the parent**. Here we delete 50:

```text
          [20 40 60]                              [20 40 70]
        /   |    |   \          borrow          /   |    |   \
    [10]  [30]  [50]  [70 80]   ------>     [10]  [30]  [50 60]  [80]
```

60 moves down into `[50]`, and 70 moves up to take its place. Then 50 is removed from the leaf, which leaves `[60]`. In a non-leaf sibling, the child next to the moved key moves with it.

**2b. Merge**, if no neighbor sibling can spare a key. Join the child, the separating key from the parent, and one sibling. A **separator** is the parent key that lies between two children. Here we delete 90:

```text
                [40]
           /             \                         [20 40 60]
        [20]             [60]        merge       /   |    |   \
       /    \           /    \       ----->   [10] [30]  [50]  [70 80 90]
    [10]    [30]     [50]    [70 80 90]
```

The merged node has `(t-1) + 1 + (t-1) = 2t - 1` keys, so it fits. The empty root is removed, which is the only way a B-tree gets shorter. Then 90 leaves its leaf.

### Case 3: the key is in a non-leaf node

You cannot just remove it, because it separates two children.

- **3a.** The child on its left has at least t keys: overwrite the key with its **predecessor** (the largest key in that child's subtree), then delete the predecessor from there.
- **3b.** Otherwise, the child on its right has at least t keys: do the same with the **successor** (the smallest key on that side).
- **3c.** Both children have `t - 1` keys: merge them around the key, then delete the key from the merged node.

Deleting 40 (case 3c), then 20 (case 3b):

```text
     [20 40 70]                 [20 70]                    [30 70]
   /   |    |   \            /     |     \              /     |     \
[10] [30] [60]  [80]      [10]  [30 60]  [80]        [10]    [60]    [80]
       start                   after 40                   after 20
```

## 6. B+ trees

A **B+ tree** is the variant that databases use. Here a **record** means a key together with its data. Only the leaves hold records.

| | B-tree | B+ tree |
|---|---|---|
| Records live in | every node | leaves only |
| A key in a non-leaf node is | a real item | a **separator**: only a signpost |
| A key can appear | once | in a leaf, and again above it |
| Leaves are linked | no | yes, left to right |

This is the tree after inserting 10, 20, ..., 100 with at most M = 3 keys per node:

```text
                              [70]
                   /                         \
              [30 50]                        [90]
           /     |     \                   /      \
    [10 20] -> [30 40] -> [50 60]  ->  [70 80] -> [90 100]
```

**Routing rule in this chapter:** a key equal to a separator goes **right**. So the child between separators a and b holds keys k with `a <= k < b`.

**Two kinds of split:**

- A **leaf** splits by **copying** up. `[30 40 50 60]` becomes `[30 40]` and `[50 60]`, and a copy of 50 goes to the parent. The record 50 must stay in a leaf.
- A **non-leaf** node splits by **moving** up. `[30 50 70 90]` becomes `[30 50]` and `[90]`, and 70 moves to the parent. It is only a signpost, so one copy at this height is enough.

With this M, a non-root leaf keeps at least `ceil(M / 2)` keys and a non-root non-leaf node at least `floor(M / 2)`. Books differ in these definitions.

**Range scan:** walk down to the leaf where the low bound belongs, then move right until you pass the high bound.

### Why databases use B+ trees

- **Shorter trees.** Take 8 KB pages, 8-byte keys and child pointers, 100 bytes of data per record, and ignore page headers. A B-tree node fits 70 records and 71 pointers, so 1 billion records need at least 5 levels. A B+ non-leaf node fits about 500 children, and a leaf fits 75 records, so 4 levels are enough if nodes are full.
- **Easy to cache.** In that example, the three upper levels are about 26,700 pages, roughly 210 MB. With them in memory, a lookup needs one disk read.
- **Cheap ranges.** A scan reads leaf after leaf. In a B-tree, it must also climb up and down.

For example, MySQL's InnoDB engine stores table rows in the leaves of a B+ tree ordered by primary key. The leaves of its secondary indexes (on other columns) hold the primary key, so a lookup through them may walk two trees.

## 7. B+ tree deletion, briefly

Remove the record from its leaf. If the leaf now has too few keys:

1. **Borrow** a record from a neighbor sibling that can spare one, and update the separator between them.
2. Otherwise **merge** the two leaves, remove their separator from the parent, and repair the leaf link.

The parent may now be too small. Non-leaf nodes borrow and merge exactly as in a B-tree: the separator moves down. A root left with no keys is removed. With M = 3, a leaf needs at least 2 keys:

```text
start                 [30 50]
              [10 20] [30 40 45] [50 60]

delete 20             [40 50]            [10] was too small. It borrowed 30,
              [10 30] [40 45] [50 60]    and the separator 30 became 40.

delete 60             [40]               [50] was too small and no spare existed:
              [10 30] [40 45 50]         merge, and drop the separator 50.
```

A separator may stay after its record is deleted. It still sends every search to the correct side.

## 8. 2-3 trees and 2-3-4 trees

These are the smallest B-trees, of order 3 and order 4. Their names list the allowed numbers of children.

**2-3 tree:** every non-leaf node has 2 or 3 children, so a node holds 1 or 2 keys. All leaves are at one depth. Insert into a leaf. If a node now has 3 keys, split it and send the middle key up. Repeat in the parent if needed.

```text
insert 10, 20, 30    [10 20 30] too big  ->  [20] / [10] [30]
insert 40, 50        [20] / [10] [30 40 50]  ->  [20 40] / [10] [30] [50]
insert 60, 70        [20 40] / [10] [30] [50 60 70]  ->  [20 40 60] / [10] [30] [50] [70]
                     the root is too big     ->  [40] / [20] [60] / [10] [30] [50] [70]
```

Here `/` separates the levels, root first.

**2-3-4 tree:** a B-tree with t = 2, as in sections 2 to 5.

A 2-3-4 tree maps to a [red-black tree](08-red-black-tree.md). Each B-tree node becomes one black node with its red children:

```text
[b]            [a b]                 [a b c]
 B(b)           B(b)                   B(b)
               /                      /    \
            R(a)                   R(a)    R(c)
```

(`[a b]` may also be a black a with a red right child b.) Equal leaf depth becomes "every path has the same number of black nodes". Splitting `[a b c]` becomes a color flip, plus rotations if two reds then touch.

## 9. Solved problems

### P1. B-Tree Insert and Search (Classic, Medium)

**Problem:** Build a set of integers as a B-tree with minimum degree `t >= 2`. Support `insert` and `contains`, and ignore duplicates.

**Example:** With t = 2, inserting 10, 20, ..., 90 gives `[40] / [20] [60] / [10] [30] [50] [70 80 90]`.

**Pattern:** Data structure implementation, Self-balancing tree

**How to recognize it:** The question names a B-tree, a minimum degree or node splitting. You need ordered keys with many keys per node.

**Brute force:** A sorted array searches in O(log n), but an insert shifts O(n) keys, which rewrites many pages.

**Key idea:** Split every full node on the way down. Then the node you stand in always has room for a median from below.

**Dry run:** t = 2, so a node with 3 keys is full.

| Insert | Split on the way down | Tree after |
|---|---|---|
| 10, 20, 30 | none | `[10 20 30]` |
| 40 | root is full, 20 goes up | `[20] / [10] [30 40]` |
| 50 | none | `[20] / [10] [30 40 50]` |
| 60 | child `[30 40 50]`, 40 goes up | `[20 40] / [10] [30] [50 60]` |
| 70 | none | `[20 40] / [10] [30] [50 60 70]` |
| 80 | child `[50 60 70]`, 60 goes up | `[20 40 60] / [10] [30] [50] [70 80]` |
| 90 | root is full, 40 goes up | `[40] / [20] [60] / [10] [30] [50] [70 80 90]` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class BTree {
    struct Node {
        vector<int> keys;    // sorted
        vector<Node*> kids;  // empty in a leaf, otherwise keys.size() + 1 children
        bool isLeaf() const { return kids.empty(); }
    };
    int t;  // minimum degree, at least 2
    Node* root = new Node;

    bool isFull(const Node* node) const { return (int)node->keys.size() == 2 * t - 1; }

    // Index of the first key >= key. It is also the child to go down into.
    static int position(const Node* node, int key) {
        return lower_bound(node->keys.begin(), node->keys.end(), key) - node->keys.begin();
    }

    // parent is not full, and child i of parent is full.
    void splitChild(Node* parent, int i) {
        Node* left = parent->kids[i];
        Node* right = new Node;
        int median = left->keys[t - 1];
        right->keys.assign(left->keys.begin() + t, left->keys.end());  // the last t - 1
        left->keys.resize(t - 1);                                      // the first t - 1
        if (!left->isLeaf()) {  // the children must move with their keys
            right->kids.assign(left->kids.begin() + t, left->kids.end());
            left->kids.resize(t);
        }
        parent->keys.insert(parent->keys.begin() + i, median);
        parent->kids.insert(parent->kids.begin() + i + 1, right);
    }

    static void destroy(Node* node) {
        for (Node* kid : node->kids) destroy(kid);
        delete node;
    }

public:
    explicit BTree(int minDegree) : t(minDegree) { assert(t >= 2); }
    ~BTree() { destroy(root); }
    BTree(const BTree&) = delete;  // a copy would free the same nodes twice
    BTree& operator=(const BTree&) = delete;

    bool contains(int key) const {
        const Node* node = root;
        while (true) {
            int i = position(node, key);
            if (i < (int)node->keys.size() && node->keys[i] == key) return true;
            if (node->isLeaf()) return false;
            node = node->kids[i];
        }
    }

    bool insert(int key) {  // false if the key is already there
        if (contains(key)) return false;
        if (isFull(root)) {  // a full root has no parent yet
            root = new Node{{}, {root}};
            splitChild(root, 0);
        }
        Node* node = root;  // never full from here on
        while (!node->isLeaf()) {
            int i = position(node, key);
            if (isFull(node->kids[i])) {
                splitChild(node, i);
                if (key > node->keys[i]) i++;  // the median came up: choose a side again
            }
            node = node->kids[i];
        }
        node->keys.insert(node->keys.begin() + position(node, key), key);
        return true;
    }

    // Level by level, root first. "/" separates the levels.
    string toString() const {
        string out;
        for (vector<const Node*> level{root}, below; !level.empty(); level.swap(below), below.clear()) {
            if (!out.empty()) out += " /";
            for (const Node* node : level) {
                string text;
                for (int key : node->keys) text += (text.empty() ? "" : " ") + to_string(key);
                out += (out.empty() ? "[" : " [") + text + "]";
                below.insert(below.end(), node->kids.begin(), node->kids.end());
            }
        }
        return out;
    }
};

int main() {
    BTree tree(2);
    assert(!tree.contains(10));  // empty tree
    for (int key : {10, 20, 30, 40}) assert(tree.insert(key));
    assert(tree.toString() == "[20] / [10] [30 40]");  // the first root split
    for (int key : {50, 60, 70, 80}) assert(tree.insert(key));
    assert(tree.toString() == "[20 40 60] / [10] [30] [50] [70 80]");
    assert(tree.insert(90));  // the second root split
    assert(tree.toString() == "[40] / [20] [60] / [10] [30] [50] [70 80 90]");
    assert(tree.contains(70));
    assert(tree.contains(40) && !tree.contains(75));  // 40 is in the root
    assert(!tree.insert(60));     // duplicate
    BTree wide(3);                // 1000 keys in a mixed order
    for (int i = 0; i < 1000; i++) assert(wide.insert(i * 7 % 1000));
    for (int key = -1; key <= 1000; key++) assert(wide.contains(key) == (key >= 0 && key < 1000));
    cout << "All tests passed\n";
}
```

**Complexity:** Both operations visit O(h) = O(log_t n) nodes. `contains` makes O(log n) comparisons with binary search in each node. `insert` takes O(t h) time, because each level may move O(t) items. The tree uses O(n) space, and both operations use O(1) extra space.

**Edge cases:** an empty tree; a duplicate key; a key equal to a median that has just moved up (handled here, because `contains` runs first).

**Follow-up:** "Can you avoid the extra walk made by `contains`?" Yes. Test for the key at each node on the way down, including the median that comes up from a split. A split made before you find a duplicate does no harm.

### P2. B+ Tree Insert and Range Scan (Classic, Hard)

**Problem:** Build an ordered map as a B+ tree with at most `maxKeys >= 2` keys per node. Support `insert` (overwrite an existing key), `find`, and all pairs with `low <= key <= high`.

**Example:** With `maxKeys = 3` and the keys 10, 20, ..., 100, the scan from 35 to 75 returns the keys `40 50 60 70`.

**Pattern:** Data structure implementation, Self-balancing tree

**How to recognize it:** It asks for all pairs between two keys, in order, while inserts continue. Usual words: "range query", "index".

**Brute force:** Keep unsorted records and check all n for every range. That is O(n) per query, even when the result is tiny.

**Key idea:** Insert into the correct leaf, and let each node that overflows report a new separator and a new right node to its parent. The leaf links turn a range query into one search plus a walk to the right.

**Dry run:** inserting 10, 20, ..., 100, the leaf splits come at 40, 60, 80 and 100 (copying 30, 50, 70 and 90 up). At 100 the root also overflows and moves 70 up, which gives the tree drawn in section 6.

Then the scan from 35 to 75:

| Node read | Action | Result so far |
|---|---|---|
| root `[70]` | 35 < 70, go left | empty |
| `[30 50]` | 30 <= 35 < 50, take the middle child | empty |
| leaf `[30 40]` | skip 30, take 40, follow the link | 40 |
| leaf `[50 60]` | take both, follow the link | 40 50 60 |
| leaf `[70 80]` | take 70. 80 > 75, stop | 40 50 60 70 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class BPlusTree {
    struct Node {
        bool leaf;
        vector<int> keys;      // sorted
        vector<int> values;    // leaf only: values[i] belongs to keys[i]
        vector<Node*> kids;    // internal only: keys.size() + 1 children
        Node* next = nullptr;  // leaf only: the leaf to the right
        explicit Node(bool isLeaf) : leaf(isLeaf) {}
    };
    struct Split {  // what a node tells its parent after it splits
        int separator;
        Node* right;  // nullptr means "no split"
    };
    int maxKeys;  // most keys in any node, at least 2
    Node* root = new Node(true);

    // The child that may hold key. A key equal to a separator is on its RIGHT.
    static int childIndex(const Node* node, int key) {
        return upper_bound(node->keys.begin(), node->keys.end(), key) - node->keys.begin();
    }
    static int firstAtLeast(const Node* node, int key) {
        return lower_bound(node->keys.begin(), node->keys.end(), key) - node->keys.begin();
    }

    const Node* findLeaf(int key) const {
        const Node* node = root;
        while (!node->leaf) node = node->kids[childIndex(node, key)];
        return node;
    }

    Split insertInto(Node* node, int key, int value) {
        if (node->leaf) {
            int i = firstAtLeast(node, key);
            if (i < (int)node->keys.size() && node->keys[i] == key) {
                node->values[i] = value;  // existing key: only the value changes
                return {0, nullptr};
            }
            node->keys.insert(node->keys.begin() + i, key);
            node->values.insert(node->values.begin() + i, value);
            if ((int)node->keys.size() <= maxKeys) return {0, nullptr};
            return splitLeaf(node);
        }
        int i = childIndex(node, key);
        Split below = insertInto(node->kids[i], key, value);
        if (!below.right) return {0, nullptr};
        node->keys.insert(node->keys.begin() + i, below.separator);
        node->kids.insert(node->kids.begin() + i + 1, below.right);
        if ((int)node->keys.size() <= maxKeys) return {0, nullptr};
        return splitInternal(node);
    }

    Split splitLeaf(Node* left) {
        Node* right = new Node(true);
        int half = left->keys.size() / 2;
        right->keys.assign(left->keys.begin() + half, left->keys.end());
        right->values.assign(left->values.begin() + half, left->values.end());
        left->keys.resize(half);
        left->values.resize(half);
        right->next = left->next;  // keep the leaf chain unbroken
        left->next = right;
        return {right->keys[0], right};  // COPY up: the key stays in the leaf
    }

    Split splitInternal(Node* left) {
        Node* right = new Node(false);
        int mid = left->keys.size() / 2;
        int up = left->keys[mid];
        right->keys.assign(left->keys.begin() + mid + 1, left->keys.end());
        right->kids.assign(left->kids.begin() + mid + 1, left->kids.end());
        left->keys.resize(mid);
        left->kids.resize(mid + 1);
        return {up, right};  // PUSH up: the key leaves this level
    }

    static void destroy(Node* node) {
        for (Node* kid : node->kids) destroy(kid);
        delete node;
    }

    // Returns the height of the subtree. Every key in it must be in [low, high).
    int check(const Node* node, long long low, long long high, vector<const Node*>& leaves) const {
        int count = node->keys.size();
        assert(count <= maxKeys);
        if (node != root) assert(count >= (node->leaf ? (maxKeys + 1) / 2 : maxKeys / 2));
        for (int i = 0; i < count; i++) {
            assert(node->keys[i] >= low && node->keys[i] < high);
            if (i > 0) assert(node->keys[i - 1] < node->keys[i]);
        }
        if (node->leaf) {
            assert(node->kids.empty() && node->values.size() == node->keys.size());
            leaves.push_back(node);
            return 0;
        }
        assert(count >= 1 && (int)node->kids.size() == count + 1);
        int height = -1;
        for (int i = 0; i <= count; i++) {
            long long from = i == 0 ? low : node->keys[i - 1];
            long long to = i == count ? high : node->keys[i];
            int h = check(node->kids[i], from, to, leaves);
            assert(height == -1 || h == height);  // all leaves at one depth
            height = h;
        }
        return height + 1;
    }

public:
    explicit BPlusTree(int mostKeys) : maxKeys(mostKeys) { assert(maxKeys >= 2); }
    ~BPlusTree() { destroy(root); }
    BPlusTree(const BPlusTree&) = delete;
    BPlusTree& operator=(const BPlusTree&) = delete;

    void insert(int key, int value) {
        Split split = insertInto(root, key, value);
        if (!split.right) return;
        Node* old = root;
        root = new Node(false);  // the tree gets taller
        root->keys = {split.separator};
        root->kids = {old, split.right};
    }

    // Pointer to the value of key, or nullptr. It is valid until the next insert.
    const int* find(int key) const {
        const Node* leaf = findLeaf(key);
        int i = firstAtLeast(leaf, key);
        if (i == (int)leaf->keys.size() || leaf->keys[i] != key) return nullptr;
        return &leaf->values[i];
    }

    // All (key, value) pairs with low <= key <= high, in key order.
    vector<pair<int, int>> rangeScan(int low, int high) const {
        vector<pair<int, int>> result;
        for (const Node* leaf = findLeaf(low); leaf; leaf = leaf->next) {
            for (int i = firstAtLeast(leaf, low); i < (int)leaf->keys.size(); i++) {
                if (leaf->keys[i] > high) return result;
                result.push_back({leaf->keys[i], leaf->values[i]});
            }
        }
        return result;
    }

    void checkInvariants() const {
        vector<const Node*> leaves;
        check(root, LLONG_MIN, LLONG_MAX, leaves);
        for (int i = 0; i < (int)leaves.size(); i++) {  // the chain visits every leaf in order
            assert(leaves[i]->next == (i + 1 < (int)leaves.size() ? leaves[i + 1] : nullptr));
        }
    }
};

int main() {
    BPlusTree tree(3);
    assert(tree.rangeScan(0, 100).empty() && !tree.find(10));  // empty tree
    for (int key = 10; key <= 100; key += 10) tree.insert(key, key + 1);
    tree.checkInvariants();
    vector<pair<int, int>> scan{{40, 41}, {50, 51}, {60, 61}, {70, 71}};
    assert(tree.rangeScan(35, 75) == scan);
    assert(*tree.find(70) == 71);  // 70 is also the separator in the root
    assert(!tree.find(75));
    tree.insert(70, 700);          // overwrite
    assert(*tree.find(70) == 700);
    assert(tree.rangeScan(70, 70).size() == 1);
    assert(tree.rangeScan(41, 49).empty() && tree.rangeScan(80, 20).empty());

    mt19937 random(7);
    for (int maxKeys : {2, 3, 4, 7}) {  // randomized test against std::map
        BPlusTree mine(maxKeys);
        map<int, int> model;
        for (int step = 0; step < 1500; step++) {
            int key = random() % 1000, value = random() % 1000;
            mine.insert(key, value);
            model[key] = value;
            mine.checkInvariants();
            int low = random() % 1000, high = low + random() % 60;
            vector<pair<int, int>> expected(model.lower_bound(low), model.upper_bound(high));
            assert(mine.rangeScan(low, high) == expected);
            const int* found = mine.find(low);
            assert((found != nullptr) == (model.count(low) == 1));
            if (found) assert(*found == model[low]);
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** `find` and `insert` visit O(h) = O(log n) nodes, with the log base about `maxKeys / 2 + 1`. `insert` takes O(maxKeys * h) time and O(h) recursion stack. A scan with k results takes O(log n + k) time. In pages: one walk down, plus about one per `maxKeys / 2` results. The tree uses O(n) space.

**Edge cases:** an empty tree; `low > high`; a range between two stored keys.

**Follow-up:** "How do you scan in descending order?" Add a `previous` link to each leaf, and update it during a split.

### P3. B-Tree Delete (Classic, Advanced)

**Problem:** Add `erase` to the B-tree. It returns false when the key is absent, and every B-tree rule must still hold afterwards.

**Example:** In the t = 2 tree from P1, deleting 90 gives `[20 40 60] / [10] [30] [50] [70 80]`.

**Pattern:** Data structure implementation, Self-balancing tree

**How to recognize it:** A B-tree question that removes keys, or mentions too few keys, borrowing or merging.

**Brute force:** Rebuild the tree from the other keys, at O(n) or more per deletion.

**Key idea:** Never enter a node that has only `t - 1` keys. Fix it first with a borrow or a merge. Then a removal at the bottom cannot break any rule, and you never walk back up to repair.

**Dry run:** section 5 draws four deletes in order: 90 (merge below the root, which removes the root), 50 (borrow from the right sibling), 40 (case 3c) and 20 (case 3b). The program asserts the tree after each one.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class BTree {
    struct Node {
        vector<int> keys;    // sorted
        vector<Node*> kids;  // empty in a leaf, otherwise keys.size() + 1 children
        bool isLeaf() const { return kids.empty(); }
    };
    int t;  // minimum degree, at least 2
    Node* root = new Node;

    static int size(const Node* node) { return node->keys.size(); }
    static int position(const Node* node, int key) {  // index of the first key >= key
        return lower_bound(node->keys.begin(), node->keys.end(), key) - node->keys.begin();
    }

    void splitChild(Node* parent, int i) {  // child i is full, parent is not
        Node* left = parent->kids[i];
        Node* right = new Node;
        int median = left->keys[t - 1];
        right->keys.assign(left->keys.begin() + t, left->keys.end());
        left->keys.resize(t - 1);
        if (!left->isLeaf()) {
            right->kids.assign(left->kids.begin() + t, left->kids.end());
            left->kids.resize(t);
        }
        parent->keys.insert(parent->keys.begin() + i, median);
        parent->kids.insert(parent->kids.begin() + i + 1, right);
    }

    // The separator moves down into child i, and a sibling key moves up.
    void borrowFromLeft(Node* parent, int i) {
        Node* child = parent->kids[i];
        Node* left = parent->kids[i - 1];
        child->keys.insert(child->keys.begin(), parent->keys[i - 1]);
        parent->keys[i - 1] = left->keys.back();
        left->keys.pop_back();
        if (!left->isLeaf()) {  // the subtree beside the moved key moves too
            child->kids.insert(child->kids.begin(), left->kids.back());
            left->kids.pop_back();
        }
    }

    void borrowFromRight(Node* parent, int i) {
        Node* child = parent->kids[i];
        Node* right = parent->kids[i + 1];
        child->keys.push_back(parent->keys[i]);
        parent->keys[i] = right->keys.front();
        right->keys.erase(right->keys.begin());
        if (!right->isLeaf()) {
            child->kids.push_back(right->kids.front());
            right->kids.erase(right->kids.begin());
        }
    }

    // Child i, separator i and child i+1 become child i.
    void mergeChildren(Node* parent, int i) {
        Node* left = parent->kids[i];
        Node* right = parent->kids[i + 1];
        left->keys.push_back(parent->keys[i]);
        left->keys.insert(left->keys.end(), right->keys.begin(), right->keys.end());
        left->kids.insert(left->kids.end(), right->kids.begin(), right->kids.end());
        parent->keys.erase(parent->keys.begin() + i);
        parent->kids.erase(parent->kids.begin() + i + 1);
        delete right;  // only this node: its children now belong to left
    }

    // Child i has t-1 keys. Give it more. Returns the index of the child to enter.
    int refill(Node* parent, int i) {
        if (i > 0 && size(parent->kids[i - 1]) >= t) {
            borrowFromLeft(parent, i);
        } else if (i < size(parent) && size(parent->kids[i + 1]) >= t) {
            borrowFromRight(parent, i);
        } else {
            if (i == size(parent)) i--;  // the last child merges with its left sibling
            mergeChildren(parent, i);
        }
        return i;
    }

    // key is in this subtree. node is the root, or has at least t keys.
    void eraseFrom(Node* node, int key) {
        int i = position(node, key);
        bool here = i < size(node) && node->keys[i] == key;
        if (node->isLeaf()) {  // case 1
            assert(here);
            node->keys.erase(node->keys.begin() + i);
        } else if (!here) {  // case 2: the key is lower down
            if (size(node->kids[i]) < t) i = refill(node, i);
            eraseFrom(node->kids[i], key);
        } else if (size(node->kids[i]) >= t) {  // case 3a: use the predecessor
            const Node* walk = node->kids[i];
            while (!walk->isLeaf()) walk = walk->kids.back();
            int predecessor = walk->keys.back();
            node->keys[i] = predecessor;
            eraseFrom(node->kids[i], predecessor);
        } else if (size(node->kids[i + 1]) >= t) {  // case 3b: use the successor
            const Node* walk = node->kids[i + 1];
            while (!walk->isLeaf()) walk = walk->kids.front();
            int successor = walk->keys.front();
            node->keys[i] = successor;
            eraseFrom(node->kids[i + 1], successor);
        } else {  // case 3c: both neighbor children are minimal
            mergeChildren(node, i);  // the key moves down into child i
            eraseFrom(node->kids[i], key);
        }
    }

    static void destroy(Node* node) {
        for (Node* kid : node->kids) destroy(kid);
        delete node;
    }
    // Checks every rule below node and returns the height. Keys must be inside (low, high).
    int check(const Node* node, long long low, long long high) const {
        assert(size(node) <= 2 * t - 1);
        if (node != root) assert(size(node) >= t - 1);
        for (int i = 0; i < size(node); i++) {
            assert(node->keys[i] > low && node->keys[i] < high);
            if (i > 0) assert(node->keys[i - 1] < node->keys[i]);
        }
        if (node->isLeaf()) return 0;
        assert(size(node) >= 1 && (int)node->kids.size() == size(node) + 1);
        int height = -1;
        for (int i = 0; i <= size(node); i++) {
            long long from = i == 0 ? low : node->keys[i - 1];
            long long to = i == size(node) ? high : node->keys[i];
            int h = check(node->kids[i], from, to);
            assert(height == -1 || h == height);  // all leaves at one depth
            height = h;
        }
        return height + 1;
    }

public:
    explicit BTree(int minDegree) : t(minDegree) { assert(t >= 2); }
    ~BTree() { destroy(root); }
    BTree(const BTree&) = delete;
    BTree& operator=(const BTree&) = delete;

    bool contains(int key) const {
        const Node* node = root;
        while (true) {
            int i = position(node, key);
            if (i < size(node) && node->keys[i] == key) return true;
            if (node->isLeaf()) return false;
            node = node->kids[i];
        }
    }

    bool insert(int key) {  // false if the key is already there
        if (contains(key)) return false;
        if (size(root) == 2 * t - 1) {
            root = new Node{{}, {root}};
            splitChild(root, 0);
        }
        Node* node = root;
        while (!node->isLeaf()) {
            int i = position(node, key);
            if (size(node->kids[i]) == 2 * t - 1) {
                splitChild(node, i);
                if (key > node->keys[i]) i++;
            }
            node = node->kids[i];
        }
        node->keys.insert(node->keys.begin() + position(node, key), key);
        return true;
    }

    bool erase(int key) {  // false if the key is not there
        if (!contains(key)) return false;
        eraseFrom(root, key);
        if (root->keys.empty() && !root->isLeaf()) {  // height shrinks
            Node* old = root;
            root = root->kids[0];
            delete old;
        }
        return true;
    }

    void checkInvariants() const { check(root, LLONG_MIN, LLONG_MAX); }

    string toString() const {  // same format as in P1
        string out;
        for (vector<const Node*> level{root}, below; !level.empty(); level.swap(below), below.clear()) {
            if (!out.empty()) out += " /";
            for (const Node* node : level) {
                string text;
                for (int key : node->keys) text += (text.empty() ? "" : " ") + to_string(key);
                out += (out.empty() ? "[" : " [") + text + "]";
                below.insert(below.end(), node->kids.begin(), node->kids.end());
            }
        }
        return out;
    }
};

int main() {
    BTree tree(2);
    assert(!tree.erase(10));  // empty tree
    for (int key = 10; key <= 90; key += 10) tree.insert(key);
    assert(tree.erase(90));
    assert(tree.toString() == "[20 40 60] / [10] [30] [50] [70 80]");
    assert(tree.erase(50));
    assert(tree.toString() == "[20 40 70] / [10] [30] [60] [80]");
    assert(tree.erase(40));
    assert(tree.toString() == "[20 70] / [10] [30 60] [80]");
    assert(tree.erase(20));
    assert(tree.toString() == "[30 70] / [10] [60] [80]");
    tree.checkInvariants();
    assert(!tree.erase(40));  // already gone
    for (int key : {70, 10, 80, 30, 60}) assert(tree.erase(key));  // down to empty
    assert(tree.toString() == "[]" && !tree.contains(60));

    mt19937 random(12345);
    for (int t : {2, 3, 5}) {  // randomized test against std::set
        BTree mine(t);
        set<int> model;
        for (int step = 0; step < 4000; step++) {
            int key = random() % 300;
            bool adding = (int)(random() % 10) < (step < 2000 ? 7 : 3);
            if (adding) assert(mine.insert(key) == model.insert(key).second);
            else assert(mine.erase(key) == (model.erase(key) == 1));
            assert(mine.contains(key) == (model.count(key) == 1));
            mine.checkInvariants();
        }
        for (int key = 0; key < 300; key++) assert(mine.contains(key) == (model.count(key) == 1));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(log_t n) nodes visited, O(t log_t n) time, and O(log_t n) recursion stack. The predecessor or successor walk adds only one more path.

**Edge cases:** an empty tree; an absent key; deleting every key; a root that loses its last key after a merge.

**Follow-up:** "Do real systems merge this eagerly?" Often not. Some merge only below a fill limit, or free a page only when it is empty. That saves writes and avoids splitting the same page again soon.

## Common pitfalls

1. **Mixing up degree and order.** "Order 4" usually means at most 4 children. "Minimum degree 4" means at most 8. Fix: ask for the definition, or state yours.
2. **Not choosing the side again after a split.** Going into `kids[i]` at once puts a large key into the left half. Fix: `if (key > node->keys[i]) i++;`.
3. **Splitting on the way down with an even maximum.** A full node with 2 keys (2-3 tree) has no median that leaves a key on both sides. Fix: insert first, then split the node that overflows.
4. **Moving keys but not children.** A forgotten child pointer loses a subtree. Fix: check `kids = keys + 1`.
5. **Using the old child index after a merge.** When the last child merges into its left sibling, index i no longer exists. Fix: let the repair function return the new index, as `refill` does.
6. **Sending an equal key left in a B+ tree.** With `lower_bound` in a non-leaf node, a search for 70 goes left of the separator 70 and misses it. Fix: use `upper_bound` there, and `lower_bound` inside leaves.
7. **Confusing copy up and move up.** Moving a leaf key up loses its record. Fix: leaves copy, non-leaf nodes move.

## Practice list

None needs a hand-written B-tree.

- [ ] [Design HashSet](https://leetcode.com/problems/design-hashset/) (LeetCode 705, Easy): as an exercise, submit your B-tree as the set.
- [ ] [Time Based Key-Value Store](https://leetcode.com/problems/time-based-key-value-store/) (LeetCode 981, Medium): find the last time that is not after the query.
- [ ] [My Calendar I](https://leetcode.com/problems/my-calendar-i/) (LeetCode 729, Medium): keep bookings sorted and check both neighbors.
- [ ] [Data Stream as Disjoint Intervals](https://leetcode.com/problems/data-stream-as-disjoint-intervals/) (LeetCode 352, Hard): map each start to its end and join neighbors.
- [ ] [Range Module](https://leetcode.com/problems/range-module/) (LeetCode 715, Hard): scan the overlapping intervals and replace them.

## Interview questions

<details>
<summary><strong>Q1. Why does a database index use a B+ tree and not a binary tree or a hash table?</strong></summary>

The cost is page reads. A binary tree with one node per page needs about log2 n reads, while a B+ tree with hundreds of children per page needs only a few. A hash table is fast for exact matches, but it cannot answer ranges or return rows in sorted order. A B+ tree does all three.

</details>

<details>
<summary><strong>Q2. What is the difference between a B-tree and a B+ tree?</strong></summary>

A B-tree stores records in every node. A B+ tree stores them only in the leaves, uses copies of keys as signposts above, and links the leaves. That gives more children per non-leaf page and simple range scans. The price is that a lookup always goes to a leaf, and some keys are stored twice.

</details>

<details>
<summary><strong>Q3. How does a B-tree keep all leaves at the same depth?</strong></summary>

It never adds a level at the bottom. A root split pushes every leaf one level deeper at once, and removing an empty root pulls them all up. Splits, borrows and merges elsewhere change no depth.

</details>

<details>
<summary><strong>Q4. What changes if keys are inserted in increasing order instead of random order?</strong></summary>

All inserts hit the rightmost leaf, so few pages need to be cached. With a plain half split, the pages left behind stay about half full, so many databases split the rightmost page unevenly to keep them fuller. Random keys touch pages all over the index and cause more disk reads.

</details>
