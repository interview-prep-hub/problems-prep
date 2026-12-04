# Spatial Data Structures

> **Level:** Expert · **Priority:** T3 · **Time:** 180 min · **Read first:** [Binary search trees from zero](../07-trees/06-bst-from-zero.md), [Merge intervals](../05-core-patterns/09-merge-intervals.md) · **Next:** [LRU and LFU cache](../13-design-problems/01-lru-and-lfu-cache.md)

A spatial data structure stores points, intervals or rectangles, and finds what is near or overlapping without checking every item.

## Quick revision

- One idea drives them all: **group nearby items, remember where each group can be, and skip groups that cannot matter.**
- Closed intervals `[a, b]` and `[c, d]` overlap exactly when `a <= d` and `c <= b`.
- **Interval tree:** a balanced BST ordered by start, with the **largest end** of each subtree.
- **Only counting** overlaps of fixed intervals: two sorted arrays.
- **Region quadtree:** a square of one value is a leaf. Otherwise it splits into four.
- OR of two quadtrees: a leaf of 1 wins, a leaf of 0 copies the other side, four equal leaves merge.
- **k-d tree:** a binary tree that cuts on x, then y, then x, at the median point.
- k-d nearest neighbor: your own side first, the other side only if the cutting line is closer than the best point.
- It is often about O(log n) on random 2-D points, O(n) at worst.
- **Geohash:** latitude and longitude as one string. Check the 8 neighbor cells too.
- **R-tree:** a balanced tree of bounding boxes, for shapes in databases.
- **Range tree:** sorted y lists in a tree on x. **Fractional cascading** removes one log factor.
- **Priority search tree:** rectangle queries with one side open.

## How to recognize it

If all four answers are yes, think of a spatial structure.

1. Does each item have a **place**: a point, an interval on a line, or a box in a plane?
2. Do queries ask for items that are **near**, **inside** or **overlapping** something?
3. Is scanning all items for every query too slow?
4. Does one sorted list fail? For example, you need two coordinates at once, or the intervals overlap and change over time.

Then match the operation that must be fast:

| Words in the problem or need | Structure |
|---|---|
| "all bookings that conflict with this one", with inserts and deletes | Interval tree |
| "closest point to each query point", 2 or 3 dimensions | k-d tree |
| "grid side is a power of two", "four children", "isLeaf" | Region quadtree |
| "points in the map view", with new points | PR quadtree |
| "latitude and longitude", an ordinary database index | Geohash, then filter by true distance |
| "bounding box", shapes stored on disk | R-tree |
| "points with x in `[a, b]` and y in `[c, d]`", fixed points | Range tree, or an offline sweep |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Merge overlapping intervals, once | [Merge intervals](../05-core-patterns/09-merge-intervals.md) | Sort and pass once. |
| The largest number of intervals active at one time | [Difference arrays and sweep line](../05-core-patterns/07-difference-array-and-sweep-line.md) | Count sorted starts and ends. |
| Stored intervals never overlap (no double booking) | [Ordered set patterns](../05-core-patterns/19-ordered-set-patterns.md) | In a `std::set` sorted by start, only neighbors can conflict. |
| Only **how many** fixed intervals overlap `[l, r]` | Two sorted arrays, see section 2 | The members are not needed. |
| All rectangle-count queries are given in advance | [Offline query processing](../05-core-patterns/20-offline-query-processing.md) | Sort by x and keep y values in a [Fenwick tree](03-fenwick-tree.md). |
| The k closest points to one point, asked once | [Top K with heaps](../05-core-patterns/14-top-k-and-heaps.md) | Building a tree costs more than one scan. |
| The closest pair of points, once | [Divide and conquer](../06-recursion-backtracking-greedy/05-divide-and-conquer.md) | A direct O(n log n) method exists. |

## 1. The idea in plain English

If a pharmacy is 1 km away, you can ignore a city 15 km away. On a line: find the stored number nearest to 5.

```text
group A: 1 2 3 4        covers 1..4
group B: 20 21 22 23    covers 20..23
```

Group A gives 4, at distance 1. Nothing in B can be closer than `20 - 5 = 15`, so you skip B unread. Every structure here is a tree of such groups, each with a **summary** (a box, a largest end) that says when to skip it.

## 2. Interval tree

An **interval** `[lo, hi]` is every value from `lo` to `hi`, ends included. A stored interval overlaps a query `[l, r]` exactly when `lo <= r` and `l <= hi`. If either test fails, one interval ends before the other begins. If both pass, they share the point `max(lo, l)`.

**Sorting by start is not enough**, because any earlier interval may be long enough to reach `l`. So each BST node also stores `maxHi`, the largest end in its subtree: the maximum of its own `hi` and its children's `maxHi`.

### State after each operation

The tree is a BST ordered by `lo` (ties by `hi`). `m` means `maxHi`. Each insert goes down as in any BST and raises `m` on its path:

```text
insert [15,20]   root, m20
insert [10,30]   left of 15, m30.     root m: 20 -> 30
insert [17,19]   right of 15, m19
insert [5,20]    left of 10, m20
insert [12,15]   right of 10, m15
insert [30,40]   right of 17, m40.    node 17 m: 19 -> 40, root m: 30 -> 40
```

```text
after the six inserts

               [15,20] m40
              /           \
     [10,30] m30        [17,19] m40
     /       \                  \
[5,20] m20  [12,15] m15        [30,40] m40

after erase [10,30]: its subtrees are joined, here with [12,15] on top

               [15,20] m40
              /           \
     [12,15] m20        [17,19] m40
     /                          \
[5,20] m20                     [30,40] m40
```

The code in P3 balances the tree as a [treap](../07-trees/09-splay-tree-and-treap.md): a BST that is also a heap on random priorities. Its shape can differ from this picture, but the `maxHi` rule is the same.

### Only counting? Use two sorted arrays

An interval misses `[l, r]` if it ends before `l` or starts after `r`. It cannot do both, because `lo <= hi` and `l <= r`. So:

```text
overlapping = n - (number of ends < l) - (number of starts > r)
```

Sort the starts and the ends separately. Each count is one [binary search](../04-sorting-searching/06-binary-search-basics.md), so a query is O(log n).

## 3. Quadtree

### Region quadtree

A **region quadtree** stores a square grid whose side is a power of two. If every cell in the square has the same value, the square is one **leaf**. If not, cut it into four equal squares and repeat.

```text
grid            quarters            tree
1 1 | 0 0       TL = all 1                  root
1 1 | 0 0       TR = all 0          /     /     \     \
----+----       BL = all 1        TL=1  TR=0   BL=1    BR
1 1 | 1 0       BR = mixed                          / |  | \
1 1 | 0 1                                          1  0  0  1
```

Large flat areas save nodes, and a checkerboard saves nothing. P1 builds the tree, and P2 combines two trees by union or intersection.

### PR quadtree for map data

In a **PR (point-region) quadtree**, each leaf square keeps a short list of points. (A classic "point quadtree" instead cuts at a stored point.) Past a limit, the square splits into four and hands its points down. Say the limit is 2 and the square is `0..8` by `0..8`:

```text
add (1,1)   root holds (1,1)
add (6,7)   root holds (1,1) (6,7)
add (2,1)   third point: root splits at (4,4)
            lower left holds (1,1) (2,1)     upper right holds (6,7)
```

To list the points in a rectangle, start at the root. Skip squares that do not touch it, test leaf points, and recurse into children. A query with x and y both from 5 to 8 only enters the upper right square. Close points force many splits, and equal points could split forever, so limit the depth.

## 4. k-d tree

A **k-d tree** is a binary tree over points with `k` coordinates, here 2. Each node cuts the plane with a line through its point: on x at the root, on y below, then x again. To stay balanced, the node is the **median**: the middle point in order on that axis (the upper one of two).

```text
(2,3) (5,4) (9,6) (4,7) (8,1) (7,2)
```

| Step | Points in this part | Axis | Sorted on that axis | Median becomes a node |
|---|---|---|---|---|
| 1 | all six | x | 2, 4, 5, **7**, 8, 9 | (7,2) |
| 2 | (2,3) (5,4) (4,7) | y | 3, **4**, 7 | (5,4) |
| 3 | (9,6) (8,1) | y | 1, **6** | (9,6) |
| 4 | one point each | x | | (2,3), (4,7), (8,1) |

```text
                     (7,2)  cuts on x = 7
                  /                       \
       (5,4) cuts on y = 4          (9,6) cuts on y = 6
        /            \                /
     (2,3)          (4,7)          (8,1)
```

Store the points in one array: the middle element of a range is the node, and the two halves are its subtrees. `nth_element` puts the median in the middle, with no larger value before it and no smaller value after it.

**Nearest neighbor** search (find a closest point) is in P4. A query for **points inside a rectangle** goes left only if the rectangle starts at or before the cut, and right only if it ends at or after the cut. In a balanced 2-D tree with distinct coordinates, it costs O(sqrt(n) + results) in the worst case.

Rotations do not work here: they move nodes to levels with the other axis. If points change, insert as in a BST and rebuild sometimes.

## 5. Geohash

A **geohash** turns a place into a string, so that an ordinary one-dimensional database index can find nearby places.

Halve the two ranges in turn, longitude first. Write 1 for the upper half (the middle counts as upper), else 0, and keep that half. Every 5 bits become one of the 32 characters `0123456789bcdefghjkmnpqrstuvwxyz`.

For latitude 57.6, longitude 10.4:

| Axis | Range | Middle | Bit |
|---|---|---|---|
| longitude | -180 to 180 | 0 | 1 |
| latitude | -90 to 90 | 0 | 1 |
| longitude | 0 to 180 | 90 | 0 |
| latitude | 0 to 90 | 45 | 1 |
| longitude | 0 to 90 | 45 | 0 |

The bits `11010` are the number 26, and character 26 (counting from 0) is `u`.

Each string names a rectangle, a **cell**. A longer string is a smaller cell inside it. So "all places in cell `u4pr`" is one range scan over strings that start with `u4pr`.

**The trap.** A shared prefix means close, but close does not mean a shared prefix. The point `(0, 0)` starts with `s0000`. The point `(-0.000001, -0.000001)`, less than a meter away, starts with `7zzzz`.

To search nearby, pick cells at least as wide and tall as the radius. Read your cell and its **8 neighbors**, then filter by true distance. Cells get narrower near the poles, and longitude wraps from 180 to -180.

## 6. R-tree

A cutting line may pass through a shape, so an **R-tree** groups nearby shapes instead. For each group it stores the **minimum bounding rectangle**: the smallest box with sides parallel to the axes that holds them all.

```text
leaf 1: A = x 0..2, y 0..2     B = x 1..3, y 1..3     box: x 0..3, y 0..3
leaf 2: C = x 8..9, y 8..9     D = x 7..8, y 6..7     box: x 7..9, y 6..9
```

Query `x 5..6, y 4..5` touches neither box, so no shape is read. Query `x 3..4, y 2..4` touches only the first box, and inside it only `B`.

It is balanced like a [B-tree](../07-trees/10-b-tree-and-b-plus-tree.md). Sibling boxes may **overlap**, so a search may follow several children, with no good worst-case bound. MySQL spatial indexes use R-trees.

## 7. Range tree, fractional cascading and priority search tree

### Range tree

It finds fixed points with x in `[a, b]` and y in `[c, d]`. Each node of a balanced tree on x stores its y values sorted, like the merge sort tree in [segment tree with lazy propagation](02-segment-tree-lazy-propagation.md).

```text
points (1,5) (2,2) (3,8) (4,1)

root       x 1..4   y: [1, 2, 5, 8]
children   x 1..2   y: [2, 5]          x 3..4   y: [1, 8]
leaves     [5]  [2]                    [8]  [1]
```

For x in `1..3`, y in `2..6`: node `x 1..2` and leaf `x 3` cover the x range. Binary search finds 2 points in `[2, 5]` and none in `[8]`. Counting costs O(log^2 n), listing adds the results, and space is O(n log n).

### Fractional cascading

It is for searching one value in many related lists. Each parent position stores where to continue in a child.

```text
parent       [1, 2, 5, 8]  end
left [2, 5]   0  0  1  2    2     first left index with value >= parent
right [1, 8]  0  1  1  1    2     same for the right
```

The first parent value `>= 3` is at position 2. The stored numbers give left position 1 (value 5) and right position 1 (value 8). Each child costs O(1), so counting drops to O(log n).

### Priority search tree

It answers **three-sided** queries: x in `[a, b]` and y at most `c`. Each node takes the point with the smallest y, and splits the other points into halves by x, remembering the dividing x. So it is a heap on y and a search tree on x at once.

For points `(1,5) (2,2) (3,8) (4,1)`, the root takes `(4,1)`. Of the other three, split by x, the left child takes `(2,2)`, with `(1,5)` below it, and the right child takes `(3,8)`.

If a node's y is above `c`, so is everything below it. A balanced one answers in O(log n + results) with O(n) space.

## 8. Solved problems

### P1. Construct Quad Tree ([LeetCode 427](https://leetcode.com/problems/construct-quad-tree/), Medium)

**Problem:** Build the region quadtree of an `n x n` grid of 0s and 1s (n is a power of two, at most 64). An inner node may have any `val`.

**Example:** in the grid of section 3, three quarters become leaves `1, 0, 1`. The bottom right is mixed, so it gets four leaves `1, 0, 0, 1`.

**Pattern:** Spatial data structure + Divide and conquer

**How to recognize it:** A power-of-two side and four children. Each quarter is the same problem at half the size.

**Brute force:** Scan each square, and split it if it is mixed. Each recursion level can scan all n^2 cells: O(n^2 log n).

**Key idea:** Build the four children first. If all four are leaves with the same value, merge them. No square is ever scanned.

**Dry run:** on the grid from section 3. Squares are named by the (row, column) of the top left cell.

| Square | Its children (TL, TR, BL, BR) | Result |
|---|---|---|
| (0,0) side 2 | leaves 1, 1, 1, 1 | merge into leaf 1 |
| (0,2) side 2 | leaves 0, 0, 0, 0 | merge into leaf 0 |
| (2,0) side 2 | leaves 1, 1, 1, 1 | merge into leaf 1 |
| (2,2) side 2 | leaves 1, 0, 0, 1 | stays an inner node |
| (0,0) side 4 | leaf, leaf, leaf, inner | inner root |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Node {  // LeetCode defines Node: paste only the Solution class there
    bool val, isLeaf;
    Node *topLeft = nullptr, *topRight = nullptr, *bottomLeft = nullptr, *bottomRight = nullptr;
    Node(bool v, bool leaf) : val(v), isLeaf(leaf) {}
    Node(bool v, bool leaf, Node* tl, Node* tr, Node* bl, Node* br)
        : val(v), isLeaf(leaf), topLeft(tl), topRight(tr), bottomLeft(bl), bottomRight(br) {}
    ~Node() { delete topLeft; delete topRight; delete bottomLeft; delete bottomRight; }
};

class Solution {
public:
    Node* construct(vector<vector<int>>& grid) {
        return build(grid, 0, 0, (int)grid.size());
    }

private:
    Node* build(const vector<vector<int>>& grid, int row, int col, int side) {
        if (side == 1) return new Node(grid[row][col] == 1, true);
        int half = side / 2;
        Node* tl = build(grid, row, col, half);
        Node* tr = build(grid, row, col + half, half);
        Node* bl = build(grid, row + half, col, half);
        Node* br = build(grid, row + half, col + half, half);
        bool allLeaves = tl->isLeaf && tr->isLeaf && bl->isLeaf && br->isLeaf;
        if (allLeaves && tl->val == tr->val && tl->val == bl->val && tl->val == br->val) {
            delete tr, delete bl, delete br;
            return tl;  // one child is reused as the merged leaf
        }
        return new Node(false, false, tl, tr, bl, br);
    }
};

string show(const Node* t) {  // "0", "1", or four children in brackets
    if (t->isLeaf) return t->val ? "1" : "0";
    return "(" + show(t->topLeft) + show(t->topRight) + show(t->bottomLeft) +
           show(t->bottomRight) + ")";
}

string built(vector<vector<int>> grid) {
    unique_ptr<Node> root(Solution().construct(grid));
    return show(root.get());
}

int main() {
    assert(built({{0, 1}, {1, 0}}) == "(0110)");
    assert(built({{1, 1, 0, 0}, {1, 1, 0, 0}, {1, 1, 1, 0}, {1, 1, 0, 1}}) == "(101(1001))");
    assert(built({{1}}) == "1");  // smallest grid
    assert(built(vector<vector<int>>(8, vector<int>(8, 0))) == "0");  // merges cascade
    // Uniform quarters with different values must not merge.
    assert(built({{1, 1, 1, 1}, {1, 1, 1, 1}, {0, 0, 0, 0}, {0, 0, 0, 0}}) == "(1100)");
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time: fewer than 2n^2 calls, each with constant work. O(log n) recursion space, plus O(n^2) output nodes at worst.

### P2. Logical OR of Two Binary Grids Represented as Quad-Trees ([LeetCode 558](https://leetcode.com/problems/logical-or-of-two-binary-grids-represented-as-quad-trees/), Medium)

**Problem:** Given the quadtrees of two `n x n` binary grids (n is a power of two, at most 512), return the quadtree of their cell-by-cell OR.

**Example:** A is the grid of section 3, B has rows `0011 0011 0001 0010`. Their OR is all ones: a single leaf `1`.

**Pattern:** Spatial data structure + Divide and conquer

**How to recognize it:** Two trees cut space the same way, and the operation is per cell. Walk them together.

**Brute force:** Expand both trees into grids, OR them and rebuild: O(n^2), even for two single leaves.

**Key idea:** If one side is a leaf of **1**, the answer is a leaf of 1. If one side is a leaf of **0**, the answer is a copy of the other side. Only when both are inner nodes do you recurse. Then merge four equal leaves.

**Dry run:** A's top left and bottom left quarters are leaves of 1, so both results are 1. A's top right is a leaf of 0, so copy B's leaf of 1. The bottom right is inner on both sides: `1001` OR `0110` gives four leaves of 1, which merge. So does the root.

The same function gives **intersection** (AND): there a leaf of 0 decides the result.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Node {  // LeetCode defines Node: paste only the Solution class there
    bool val, isLeaf;
    Node *topLeft = nullptr, *topRight = nullptr, *bottomLeft = nullptr, *bottomRight = nullptr;
    Node(bool v, bool leaf) : val(v), isLeaf(leaf) {}
    Node(bool v, bool leaf, Node* tl, Node* tr, Node* bl, Node* br)
        : val(v), isLeaf(leaf), topLeft(tl), topRight(tr), bottomLeft(bl), bottomRight(br) {}
    ~Node() { delete topLeft; delete topRight; delete bottomLeft; delete bottomRight; }
};

class Solution {
public:
    Node* intersect(Node* quadTree1, Node* quadTree2) {  // LeetCode's name, but it is OR
        return combine(quadTree1, quadTree2, true);
    }

    // winner = true computes OR. winner = false computes AND.
    Node* combine(Node* a, Node* b, bool winner) {
        if (a->isLeaf) return a->val == winner ? new Node(winner, true) : copyTree(b);
        if (b->isLeaf) return b->val == winner ? new Node(winner, true) : copyTree(a);
        Node* tl = combine(a->topLeft, b->topLeft, winner);
        Node* tr = combine(a->topRight, b->topRight, winner);
        Node* bl = combine(a->bottomLeft, b->bottomLeft, winner);
        Node* br = combine(a->bottomRight, b->bottomRight, winner);
        bool allLeaves = tl->isLeaf && tr->isLeaf && bl->isLeaf && br->isLeaf;
        if (allLeaves && tl->val == tr->val && tl->val == bl->val && tl->val == br->val) {
            delete tr, delete bl, delete br;
            return tl;
        }
        return new Node(false, false, tl, tr, bl, br);
    }

private:
    Node* copyTree(const Node* t) {
        if (t->isLeaf) return new Node(t->val, true);
        return new Node(false, false, copyTree(t->topLeft), copyTree(t->topRight),
                        copyTree(t->bottomLeft), copyTree(t->bottomRight));
    }
};

Node* leaf(bool v) { return new Node(v, true); }
Node* inner(Node* a, Node* b, Node* c, Node* d) { return new Node(false, false, a, b, c, d); }
Node* four(bool a, bool b, bool c, bool d) { return inner(leaf(a), leaf(b), leaf(c), leaf(d)); }
Node* gridA() { return inner(leaf(1), leaf(0), leaf(1), four(1, 0, 0, 1)); }
Node* gridB() { return inner(leaf(0), leaf(1), leaf(0), four(0, 1, 1, 0)); }

string show(const Node* t) {  // "0", "1", or four children in brackets
    if (t->isLeaf) return t->val ? "1" : "0";
    return "(" + show(t->topLeft) + show(t->topRight) + show(t->bottomLeft) +
           show(t->bottomRight) + ")";
}

string run(Node* x, Node* y, bool winner) {  // takes ownership of both inputs
    unique_ptr<Node> a(x), b(y), result(Solution().combine(x, y, winner));
    return show(result.get());
}

int main() {
    assert(run(gridA(), gridB(), true) == "1");    // merges cascade up to one leaf
    assert(run(gridA(), gridB(), false) == "0");   // the two grids share no 1
    assert(run(leaf(0), leaf(0), true) == "0");    // 1 x 1
    assert(run(gridA(), leaf(0), true) == "(101(1001))");  // a copy of A
    assert(run(four(1, 0, 0, 0), four(0, 1, 0, 0), true) == "(1100)");
    cout << "All tests passed\n";
}
```

**Complexity:** O(A + B) time for trees of A and B nodes, because each node is visited or copied at most once. O(log n) recursion space, plus the output tree.

**Follow-up:** "Can you avoid the copies?" Return the other subtree itself. Then two trees share nodes, so only one may free them.

### P3. Interval tree: find all overlapping intervals (Classic, Hard)

**Problem:** Keep a changing set of closed intervals with `lo <= hi`. For a query `[l, r]`, return every stored interval that shares at least one point with it.

**Example:** store `[15,20] [10,30] [17,19] [5,20] [12,15] [30,40]`. Query `[21,23]` returns only `[10,30]`.

**Pattern:** Spatial data structure + Self-balancing tree

**How to recognize it:** Intervals come and go between queries, they may overlap each other, and you must report **which** ones meet a range.

**Brute force:** Test every interval: O(n) per query.

**Key idea:** Two skips are safe. If `maxHi < l`, the whole subtree ends too early. If `node.lo > r`, the right subtree starts too late.

**Dry run:** query `[21,23]` on the first tree drawn in section 2.

| Visit | Node | Decision | Found |
|---|---|---|---|
| 1 | `[15,20]` m40 | 40 >= 21: look left first | |
| 2 | `[10,30]` m30 | 30 >= 21: look left first | |
| 3 | `[5,20]` m20 | 20 < 21: skip this subtree | |
| 4 | back at `[10,30]` | overlaps. 10 <= 23: look right | `[10,30]` |
| 5 | `[12,15]` m15 | skip | |
| 6 | back at `[15,20]` | ends before 21. 15 <= 23: look right | |
| 7 | `[17,19]` m40 | ends before 21. 17 <= 23: look right | |
| 8 | `[30,40]` m40 | starts after 23 | |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;
using Interval = pair<int, int>;  // closed: {lo, hi}

class IntervalTree {
    struct Node {
        int lo, hi, maxHi;
        unsigned priority;
        Node *left = nullptr, *right = nullptr;
    };
    Node* root = nullptr;
    mt19937 rng{12345};

    static Interval key(const Node* n) { return {n->lo, n->hi}; }
    static int maxOf(const Node* n) { return n ? n->maxHi : INT_MIN; }
    static void pull(Node* n) { n->maxHi = max({n->hi, maxOf(n->left), maxOf(n->right)}); }

    // Keys below k go to `less`, all others to `rest`.
    static void split(Node* n, const Interval& k, Node*& less, Node*& rest) {
        if (!n) { less = rest = nullptr; return; }
        if (key(n) < k) { less = n; split(n->right, k, n->right, rest); }
        else { rest = n; split(n->left, k, less, n->left); }
        pull(n);
    }
    static Node* merge(Node* a, Node* b) {  // every key in a <= every key in b
        if (!a) return b;
        if (!b) return a;
        Node* top = a->priority > b->priority ? a : b;
        if (top == a) a->right = merge(a->right, b);
        else b->left = merge(a, b->left);
        pull(top);
        return top;
    }
    static Node* eraseOne(Node* n, const Interval& k, bool& removed) {
        if (!n) return nullptr;
        if (k < key(n)) n->left = eraseOne(n->left, k, removed);
        else if (key(n) < k) n->right = eraseOne(n->right, k, removed);
        else {
            Node* joined = merge(n->left, n->right);
            delete n;
            removed = true;
            return joined;
        }
        pull(n);
        return n;
    }
    static void collect(const Node* n, int l, int r, vector<Interval>& found) {
        if (!n || n->maxHi < l) return;  // everything here ends before the query
        collect(n->left, l, r, found);
        if (n->lo > r) return;           // this node and its right side start too late
        if (n->hi >= l) found.push_back(key(n));
        collect(n->right, l, r, found);
    }
    static bool validNode(const Node* n) {
        if (!n) return true;
        for (const Node* c : {n->left, n->right})
            if (c && c->priority > n->priority) return false;
        return n->maxHi == max({n->hi, maxOf(n->left), maxOf(n->right)}) &&
               validNode(n->left) && validNode(n->right);
    }
    static void destroy(Node* n) {
        if (!n) return;
        destroy(n->left), destroy(n->right);
        delete n;
    }

public:
    IntervalTree() = default;
    IntervalTree(const IntervalTree&) = delete;
    IntervalTree& operator=(const IntervalTree&) = delete;
    ~IntervalTree() { destroy(root); }

    void insert(int lo, int hi) {  // needs lo <= hi
        Node *less, *rest;
        split(root, {lo, hi}, less, rest);
        Node* fresh = new Node{lo, hi, hi, (unsigned)rng()};
        root = merge(merge(less, fresh), rest);
    }
    bool erase(int lo, int hi) {  // removes one copy
        bool removed = false;
        root = eraseOne(root, {lo, hi}, removed);
        return removed;
    }
    vector<Interval> findAll(int l, int r) const {  // sorted by (lo, hi)
        vector<Interval> found;
        collect(root, l, r, found);
        return found;
    }
    optional<Interval> findAny(int l, int r) const {  // one path from the root
        const Node* n = root;
        while (n) {
            if (n->lo <= r && l <= n->hi) return key(n);
            n = maxOf(n->left) >= l ? n->left : n->right;
        }
        return nullopt;
    }
    bool valid() const { return validNode(root); }
};

int main() {
    IntervalTree tree;
    assert(tree.findAll(0, 100).empty() && !tree.findAny(0, 100) && !tree.erase(1, 2));
    for (auto [lo, hi] : vector<Interval>{{15, 20}, {10, 30}, {17, 19}, {5, 20}, {12, 15}, {30, 40}})
        tree.insert(lo, hi);
    assert((tree.findAll(21, 23) == vector<Interval>{{10, 30}}));
    assert((tree.findAll(14, 16) == vector<Interval>{{5, 20}, {10, 30}, {12, 15}, {15, 20}}));
    assert((tree.findAll(40, 50) == vector<Interval>{{30, 40}}));  // touching counts
    assert(tree.erase(10, 30) && tree.findAll(21, 23).empty() && tree.valid());

    IntervalTree other;
    multiset<Interval> model;
    mt19937 rng(7);
    for (int step = 0; step < 3000; step++) {
        int lo = rng() % 50, hi = lo + rng() % 9;
        auto it = model.lower_bound({lo, hi});
        if (rng() % 3 == 0 && it != model.end()) {
            assert(other.erase(it->first, it->second));
            model.erase(it);
        } else {
            other.insert(lo, hi);
            model.insert({lo, hi});
        }
        int l = rng() % 60, r = l + rng() % 5;
        vector<Interval> expected;
        for (auto [a, b] : model)
            if (a <= r && l <= b) expected.push_back({a, b});
        auto one = other.findAny(l, r);
        assert(other.findAll(l, r) == expected && other.valid());
        assert(one ? binary_search(expected.begin(), expected.end(), *one) : expected.empty());
    }
    cout << "All tests passed\n";
}
```

**Why `findAny` needs one path.** If the left `maxHi >= l`, some left interval ends at `l` or later. If it does not overlap, it starts after `r`, and so does everything on the right. If the left `maxHi < l`, nothing on the left overlaps.

**Complexity:** with a treap, `insert`, `erase` and `findAny` take O(log n) expected time. `findAll` with `k` results takes O(min(n, (k + 1) log n)) expected time. Space is O(n), plus an expected O(log n) recursion stack.

**Follow-up:** "Half-open intervals, as in meetings?" For `[lo, hi)` and `[l, r)`, overlap is `lo < r` and `l < hi`. Change the skips to match.

### P4. k-d tree nearest neighbor (Classic, Hard)

**Problem:** You get a fixed set of points in the plane. For each query point, return a closest stored point. All coordinates, in queries too, are integers from -10^9 to 10^9.

**Example:** with `(2,3) (5,4) (9,6) (4,7) (8,1) (7,2)`, the closest point to `(2,4)` is `(2,3)`, at squared distance (`dx^2 + dy^2`) 1.

**Pattern:** Spatial data structure + Divide and conquer

**How to recognize it:** Fixed points, many closest-point queries, and only two coordinates.

**Brute force:** Measure every point: O(n) per query.

**Key idea:** Search the side that holds the query first. Let `gap` be the distance to the cutting line. Every point on the other side is at least `gap` away, so visit it only if `gap^2` is below the best squared distance.

**Dry run:** query `(2,4)` on the tree from section 4.

| Visit | Node | Squared distance | Best so far | Decision |
|---|---|---|---|---|
| 1 | (7,2), cuts x = 7 | 29 | 29 | 2 < 7: left first |
| 2 | (5,4), cuts y = 4 | 9 | 9 | 4 is not below 4: right first |
| 3 | (4,7) | 13 | 9 | no children |
| 4 | back at (5,4) | | 9 | gap^2 = 0 < 9: check left too |
| 5 | (2,3) | 1 | 1 | no children |
| 6 | back at (7,2) | | 1 | gap^2 = 25, not below 1: skip the right side |

The nodes (9,6) and (8,1) are never read.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;
using Point = array<int, 2>;

long long squaredDistance(const Point& a, const Point& b) {
    long long dx = (long long)a[0] - b[0], dy = (long long)a[1] - b[1];
    return dx * dx + dy * dy;  // fits while every coordinate is within 1e9
}

class KdTree {
    vector<Point> points;  // middle of a range = node, the two halves = its subtrees

    void build(int first, int last, int axis) {
        if (last - first <= 1) return;
        int mid = first + (last - first) / 2;
        nth_element(points.begin() + first, points.begin() + mid, points.begin() + last,
                    [axis](const Point& a, const Point& b) { return a[axis] < b[axis]; });
        build(first, mid, 1 - axis);
        build(mid + 1, last, 1 - axis);
    }
    void search(int first, int last, int axis, const Point& q, long long& best, Point& answer) const {
        if (first >= last) return;
        int mid = first + (last - first) / 2;
        long long d = squaredDistance(points[mid], q);
        if (d < best) { best = d; answer = points[mid]; }
        long long gap = (long long)q[axis] - points[mid][axis];
        if (gap < 0) search(first, mid, 1 - axis, q, best, answer);
        else search(mid + 1, last, 1 - axis, q, best, answer);
        if (gap * gap >= best) return;  // the far side cannot hold anything closer
        if (gap < 0) search(mid + 1, last, 1 - axis, q, best, answer);
        else search(first, mid, 1 - axis, q, best, answer);
    }
    void collect(int first, int last, int axis, const Point& low, const Point& high,
                 vector<Point>& found) const {
        if (first >= last) return;
        int mid = first + (last - first) / 2;
        const Point& p = points[mid];
        if (low[0] <= p[0] && p[0] <= high[0] && low[1] <= p[1] && p[1] <= high[1])
            found.push_back(p);
        if (low[axis] <= p[axis]) collect(first, mid, 1 - axis, low, high, found);
        if (high[axis] >= p[axis]) collect(mid + 1, last, 1 - axis, low, high, found);
    }

public:
    explicit KdTree(vector<Point> input) : points(move(input)) { build(0, (int)points.size(), 0); }

    optional<Point> nearest(const Point& q) const {
        if (points.empty()) return nullopt;
        long long best = LLONG_MAX;
        Point answer{};
        search(0, (int)points.size(), 0, q, best, answer);
        return answer;
    }
    vector<Point> inside(const Point& low, const Point& high) const {  // borders included
        vector<Point> found;
        collect(0, (int)points.size(), 0, low, high, found);
        sort(found.begin(), found.end());
        return found;
    }
};

int main() {
    KdTree tree({{2, 3}, {5, 4}, {9, 6}, {4, 7}, {8, 1}, {7, 2}});
    assert((*tree.nearest({2, 4}) == Point{2, 3}));  // lies across a cutting line
    assert((*tree.nearest({9, 2}) == Point{8, 1}));
    assert((tree.inside({4, 1}, {8, 5}) == vector<Point>{{5, 4}, {7, 2}, {8, 1}}));
    assert(!KdTree({}).nearest({0, 0}));
    int big = 1000000000;
    assert((*KdTree({{-big, -big}}).nearest({big, big}) == Point{-big, -big}));

    mt19937 rng(11);
    for (int round = 0; round < 500; round++) {
        vector<Point> all(rng() % 30 + 1);
        for (auto& p : all) p = {int(rng() % 12), int(rng() % 12)};  // many equal values
        KdTree t(all);
        Point q{int(rng() % 16) - 2, int(rng() % 16) - 2};
        long long expected = LLONG_MAX;
        for (auto& p : all) expected = min(expected, squaredDistance(p, q));
        assert(squaredDistance(*t.nearest(q), q) == expected);
        Point high{q[0] + 4, q[1] + 3};
        vector<Point> within;
        for (auto& p : all)
            if (q[0] <= p[0] && p[0] <= high[0] && q[1] <= p[1] && p[1] <= high[1]) within.push_back(p);
        sort(within.begin(), within.end());
        assert(t.inside(q, high) == within);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** building takes O(n log n) on average: O(log n) levels, and `nth_element` is linear on average. A nearest query is about O(log n) on average for random points in the plane, and O(n) in the worst case, for example for points on a circle with the query at its center. Space is O(n), including O(log n) for recursion.

**Follow-up:** "The k nearest?" Keep a max-heap of the best k. Skip a side only when the heap is full and `gap^2` reaches its top.

## Common pitfalls

1. **Skipping a subtree by `hi`, not `maxHi`.** A short node can have a long interval below it.
2. **A stale `maxHi`.** Insert, erase and rotations change subtrees. Recompute it bottom-up.
3. **Searching only your own side of a k-d tree.** Check the other side whenever `gap^2 < best`.
4. **Mixing distance and squared distance.** Compare `gap * gap < best`, not `gap < best`.
5. **Squaring in `int`.** A difference of 100,000 already overflows. Use `long long`.
6. **Searching only one geohash cell.** Add the 8 neighbors, then filter by true distance.

## Practice list

- [ ] [My Calendar I](https://leetcode.com/problems/my-calendar-i/) (LeetCode 729, Medium): bookings stay disjoint.
- [ ] [K Closest Points to Origin](https://leetcode.com/problems/k-closest-points-to-origin/) (LeetCode 973, Medium): one query, so use a heap or quickselect.
- [ ] [Number of Flowers in Full Bloom](https://leetcode.com/problems/number-of-flowers-in-full-bloom/) (LeetCode 2251, Hard): only a count is needed, so use two sorted arrays.
- [ ] [Minimum Interval to Include Each Query](https://leetcode.com/problems/minimum-interval-to-include-each-query/) (LeetCode 1851, Hard): sort the queries and keep a heap of intervals.

## Interview questions

<details>
<summary><strong>Q1. How does an interval tree differ from a segment tree?</strong></summary>

An interval tree stores intervals and finds those that overlap a query. A segment tree combines values over ranges of fixed positions.
</details>

<details>
<summary><strong>Q2. Quadtree or k-d tree: what is the difference?</strong></summary>

A quadtree cuts a square into four equal parts, so it can grow deep when points are very close. A k-d tree cuts one axis at the median, so a freshly built tree has O(log n) depth. Inserts are easy in a quadtree, while a k-d tree needs rebuilding to stay balanced.
</details>

<details>
<summary><strong>Q3. Why do k-d trees work badly with many dimensions?</strong></summary>

A side is skipped only when one coordinate difference reaches the best distance. With many dimensions that is rare, so most points are visited.
</details>

<details>
<summary><strong>Q4. How would you find drivers near a rider?</strong></summary>

I would map each driver to a cell, using a geohash or a quadtree. A query reads the rider's cell and its neighbors, then filters by real distance. Drivers move, so I would keep a hash map in memory from cell to drivers. In crowded areas I would use smaller cells.
</details>
