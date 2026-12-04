# More Tree Types

> **Level:** Expert · **Priority:** T3 · **Time:** 240 min · **Read first:** [Binary search trees from zero](06-bst-from-zero.md), [AVL trees](07-avl-tree.md) · **Next:** [Graphs from zero](../08-graphs/01-graph-from-zero.md)

This chapter collects more balanced and special trees. You will rarely code them in an interview, but you should know when to name each one.

## Quick revision

- Most special trees are a binary tree plus **one extra rule**. Learn the rule, its repair, and the problem it solves.
- **Left-leaning red-black (LLRB) tree:** red links only lean left. On the way back up from an insert: rotate left, rotate right, flip colors.
- **AA tree:** each node stores a **level**. Only a right child may share its parent's level. `skew` and `split` repair it.
- **Weight-balanced tree:** stores subtree sizes and rotates when one side is much heavier.
- **Randomized BST:** a new key becomes the root of a subtree of size s with probability 1/(s+1). O(log n) expected for any key order.
- **Scapegoat tree:** nothing extra per node. A too-deep insert rebuilds one subtree. Updates are O(log n) amortized (averaged over many operations).
- A BST built from keys in **random order** has expected node depth at most 2 ln n (about 1.39 log2 n).
- **DSW algorithm:** turns any BST into a chain, then folds it into a balanced tree. O(n) time, O(1) extra space.
- **Tournament tree:** leaves are players, inner nodes are matches. A **winner tree** stores winners. A **loser tree** stores losers and merges k sorted runs with one comparison per level.
- **van Emde Boas (vEB) tree:** integer keys from 0 to u-1. Successor, insert and delete take O(log log u). Space is O(u).
- **x-fast and y-fast tries:** O(log log u) successor with hash tables. y-fast uses only O(n) space.
- **Link-cut tree:** a forest whose edges are added and removed, with path queries, O(log n) amortized.
- **Merkle tree:** a tree of hashes. It finds or proves one data block with about log n hashes.
- **Forest to binary tree:** left link = first child, right link = next sibling.

## How to recognize it

Ask these three questions. If all three answers are yes, a tree from this chapter may fit.

1. Do you need one operation again and again, such as a search, the next key or the smallest value?
2. Is the standard library not enough (you must write the structure yourself, or it is too slow or lacks the operation)?
3. Can you name what is special? Examples: your own balanced set, small integer keys, k sorted sources, changing tree edges, two large copies to compare.

Then match the words, or the operation you need quickly:

| Words or needs in the problem | Tree and cost | Why it beats the usual choice |
|---|---|---|
| "implement an ordered set without the library" | LLRB, AA or [treap](09-splay-tree-and-treap.md), O(log n) (treap: expected) | Fewer cases than a classic red-black tree |
| A balanced BST with no extra field in the nodes | Scapegoat, amortized updates | No height, color or priority to store |
| A balanced BST that also needs subtree sizes | Weight-balanced or randomized BST | The sizes both balance and give ranks |
| "keys from 0 to u-1" with "successor" or "predecessor" | vEB tree, O(log log u) | The cost depends on the bits, not on n. `std::set` is usually accepted |
| "merge k sorted files", "knockout", "replace the winner" | Loser tree, O(log k) | Fewer comparisons than a binary heap |
| "second smallest with the fewest comparisons" | Tournament tree | Only those who lost to the champion can be second |
| "link two trees", "cut an edge", with path queries | Link-cut tree, amortized O(log n) | A decomposition built once cannot follow a changing shape |
| "verify one block without downloading everything", "sync replicas" | Merkle tree | You compare short hashes, not the data |
| "rebalance in place" | DSW, O(n) once | O(1) extra space |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Ordered data, and the library is allowed | [Ordered set patterns](../05-core-patterns/19-ordered-set-patterns.md) | `std::set` is already a balanced BST. |
| Only the smallest or largest matters | [Heap](11-heap-from-zero.md) | Less code, and one flat array. |
| Merge k sorted lists in an interview | [K-way merge](../05-core-patterns/16-k-way-merge.md) | `std::priority_queue` gives the same O(log k) with less code. |
| Sum or minimum over index ranges, with updates | [Segment tree](../12-advanced-data-structures/01-segment-tree.md) | It is built for ranges of positions. |
| Edges are only added, and you ask "same group?" | [Union-Find](../08-graphs/07-union-find.md) | Far shorter than a link-cut tree. |
| Path questions on a tree that never changes shape | [LCA and binary lifting](../12-advanced-data-structures/09-lca-and-binary-lifting.md) or [heavy-light decomposition](../12-advanced-data-structures/10-heavy-light-and-centroid-decomposition.md) | Nothing is linked or cut. |

## 1. The idea in plain English

Think of a toolbox. For almost every job you take the same hammer: `std::set`, `std::map` or `std::priority_queue`. Other tools are for jobs with a special shape.

Many of these tools answer one old problem. Insert 1, 2, 3 into a plain [binary search tree](06-bst-from-zero.md) (BST, where smaller keys go left and larger keys go right):

```text
plain BST          balanced
1                     2
 \                   / \
  2                 1   3
   \
    3
```

The chain gets worse with every sorted key. Each balanced tree keeps a different "note" to notice a lopsided shape: a height ([AVL](07-avl-tree.md)), a color bit ([red-black](08-red-black-tree.md) and LLRB), a level (AA), a subtree size (weight-balanced and randomized), or nothing in the nodes at all (scapegoat).

A [rotation](07-avl-tree.md) lifts a child above its parent. It keeps the sorted order and changes only a few links. `rotateLeft(h)` lifts the right child of `h`, and `rotateRight(h)` lifts the left child.

## 2. Left-leaning red-black tree

A **2-3 tree** is a search tree where a node holds one or two keys. An inner node with k keys has k + 1 children. All leaves are at the same depth. A [red-black tree](08-red-black-tree.md) can store such a tree with binary nodes. A **red link** glues two binary nodes into one 2-3 node. A **black link** is a real step down.

The **left-leaning** version (LLRB) allows only one way to draw a two-key node: the red link goes left.

```text
2-3 node           LLRB drawing ("r" = the link above this node is red)

[10 | 20]              20
 /  |  \              /  \
a   b   c          10r    c
                   / \
                  a   b
```

In code, a node stores the color of the link **from its parent**. An empty child counts as black.

**The rules of a finished LLRB tree:**

1. It is a binary search tree.
2. No right child is red.
3. No red node has a red left child.
4. Every path from the root down to an empty child passes the same number of black nodes.
5. The root is black.

**Insert.** Add the new key as a **red** leaf. A red node adds nothing to the black count, so rule 4 stays true. Rules 2 and 3 may now be broken. Repair them on the way back up, in this order, at each node `h`:

| Check at `h` | Repair | Why |
|---|---|---|
| Right child red, left child black | `rotateLeft(h)` | The red link must lean left |
| Left child red, and its left child red | `rotateRight(h)` | Two reds in a row: lift the middle key |
| Both children red | `flipColors(h)`: both children black, `h` red | Three keys do not fit in one 2-3 node. The middle key moves up |

The order matters because one repair can create the next problem. A left rotation can create two left reds in a row. A right rotation always creates two red children. Finally, paint the root black.

**Why the height is O(log n).** Say every path passes b black nodes. Glue each red node into its parent. You get a 2-3 tree with b full levels, so it has at least 2^b - 1 nodes. So b is at most log2(n+1). Reds never touch each other, so a path has at most 2b nodes. The height is at most 2 log2(n+1).

**When it is useful:** you want a red-black tree with short insert code. Deletion is much harder here. The full code is [P1](#p1-left-leaning-red-black-tree-insert-classic-hard).

## 3. AA tree

An AA tree replaces the color with a **level**. An empty child has level 0 and a leaf has level 1. A child on the **same** level as its parent is glued to it, like a red link. This time the glued child must be on the **right**.

**The rules:**

1. A left child's level is exactly one less than its parent's level.
2. A right child's level is equal to its parent's level, or one less.
3. A right grandchild's level is less than its grandparent's level.

Rules 1 and 2 mean that a node above level 1 always has two children.

Only two repairs exist. In these drawings the number in brackets is the level, and a horizontal arrow joins nodes on the same level.

```text
skew: a left child on the same level (rotate right)

  L(2) <-- T(2)          L(2) --> T(2)
 /  \        \    ===>  /        /  \
A    B        C        A        B    C

split: two right links in a row on one level (rotate left, raise the middle)

  T(2) --> R(2) --> X(2)             R(3)
 /        /                ===>     /    \
A        B                       T(2)     X(2)
                                /    \
                               A      B
```

**Insert:** add a level-1 leaf. On the way back up, apply `skew` and then `split` at every node.

**Delete:** delete a leaf. For an inner node, copy the next larger or next smaller key into it, then delete that key lower down. On the way up, at each node: lower its level if a child became too low, then apply at most three skews and two splits.

**Why the height is O(log n).** A node on level L has at least 2^L - 1 nodes in its subtree: itself, plus two children on level L-1 or higher. A path stays at most 2 nodes on each level. So the height is at most 2 log2(n+1).

**When it is useful:** you must write a balanced BST **with delete** by hand. Insert has two repairs instead of the many cases of a red-black tree. The full code is [P2](#p2-aa-tree-insert-classic-hard).

## 4. Balance by size or by chance

### Weight-balanced tree (idea)

Each node stores the **size** of its subtree. Define weight = size + 1. A common rule: neither child's weight may be more than 3 times the other's.

```text
left size 5, right size 1:  weights 6 and 2.   6 <= 3 * 2, allowed
left size 6, right size 1:  weights 7 and 2.   7 >  3 * 2, rotate
```

After an insert or delete, walk back up and apply a single or double [rotation](07-avl-tree.md) where the rule fails. Each child then has at most 3/4 of its parent's weight, so the height is O(log n).

**When it is useful:** you need the size anyway, for ranks, or for splitting and joining whole sets.

### Randomized BST (idea)

In a BST built from n keys in random order, each key is the root with the same probability, 1/n. A randomized BST keeps that true for **any** insert order, by tossing its own coins.

To insert a new key into a subtree of size s:

1. With probability 1/(s+1), make the new key the root here. **Split** the old subtree into "smaller keys" and "larger keys", and hang them under it.
2. Otherwise, go left or right as usual, and repeat.

With {10, 20} stored, 30 becomes the root with probability 1/3. To delete a node, **join** its two subtrees. The left one's root wins with probability L/(L+R), where L and R are the two sizes. Every operation is O(log n) **expected** (averaged over its coin tosses).

**When it is useful:** you already store sizes and want a [treap](09-splay-tree-and-treap.md)-like tree without a saved priority.

### Expected height of a randomly built BST

Take a plain BST and insert n distinct keys in random order. With n = 3, the six orders give heights (counted in nodes) 3, 3, 2, 2, 3, 3. The average is 16/6.

Number the keys 1 to n in sorted order. Key i is an ancestor of key j **exactly when** i is inserted first among all keys from i to j.

- If i comes first, the keys of that range walk the same path until they meet i. So j passes through i.
- If j comes first, i is not above it. If a key between them comes first, it sends i and j to different sides.

That probability is 1/d, where d = |i - j| + 1 is the size of the range. Adding over all i on both sides of j gives an expected depth of at most 2 ln n, about 1.39 log2 n. The same sum appears for [quick sort](../04-sorting-searching/03-quick-sort-and-quickselect.md). The expected **height** (the deepest node) is larger: for large n it grows like 4.31 ln n, about 3 log2 n. Sorted order still gives height n.

## 5. Scapegoat tree

A scapegoat tree stores **nothing extra in the nodes**. When the tree gets too deep, it rebuilds one subtree from scratch.

We use the limit 2/3. A node is **unbalanced** if one child holds more than 2/3 of the node's subtree.

- **Insert** as in a plain BST. If the new node's depth (links from the root) is more than log base 1.5 of the count, it is too deep.
- Walk back up. The first unbalanced ancestor is the **scapegoat**. Rebuild its whole subtree perfectly balanced.
- **Delete** as in a plain BST. If the count falls below 2/3 of its largest value since the last full rebuild, rebuild the whole tree.

**Why a scapegoat always exists:** suppose no ancestor is unbalanced. Then a subtree at depth d has at most (2/3)^d * n keys, and at least 1. So 1.5^d <= n. A node that is too deep breaks this.

Insert 1 to 5 in order:

```text
after 4:  1-2-3-4, depth of 4 is 3.  1.5^3 = 3.4 <= 4, allowed

insert 5: depth 4.  1.5^4 = 5.1 > 5, too deep. Walk up:
          at 4: child 5 holds 1 of 2 keys, fine
          at 3: child 4 holds 2 of 3 keys, fine (not more than 2/3)
          at 2: child 3 holds 3 of 4 keys, unbalanced: scapegoat

    1                      1
     \                      \
      2      rebuild         3
       \     at node 2      / \
        3    -------->     2   4
         \                      \
          4                      5
           \
            5
```

```cpp compile
class ScapegoatTree {
    struct Node {
        int key;
        Node* left = nullptr;
        Node* right = nullptr;
        explicit Node(int value) : key(value) {}
    };
    Node* root = nullptr;
    int count = 0;     // keys now
    int maxCount = 0;  // largest count since the last full rebuild

    static int sizeOf(const Node* n) { return n ? 1 + sizeOf(n->left) + sizeOf(n->right) : 0; }
    static void flatten(Node* n, vector<Node*>& sorted) {
        if (!n) return;
        flatten(n->left, sorted);
        sorted.push_back(n);
        flatten(n->right, sorted);
    }
    static Node* build(const vector<Node*>& sorted, int low, int high) {
        if (low > high) return nullptr;
        int mid = (low + high) / 2;
        sorted[mid]->left = build(sorted, low, mid - 1);
        sorted[mid]->right = build(sorted, mid + 1, high);
        return sorted[mid];
    }
    static Node* rebuild(Node* n) {  // perfectly balanced, O(size)
        vector<Node*> sorted;
        flatten(n, sorted);
        return build(sorted, 0, (int)sorted.size() - 1);
    }
    static void destroy(Node* n) {
        if (n) { destroy(n->left); destroy(n->right); delete n; }
    }

public:
    ScapegoatTree() = default;
    ScapegoatTree(const ScapegoatTree&) = delete;
    ScapegoatTree& operator=(const ScapegoatTree&) = delete;
    ~ScapegoatTree() { destroy(root); }

    bool contains(int key) const {
        const Node* n = root;
        while (n && n->key != key) n = key < n->key ? n->left : n->right;
        return n != nullptr;
    }
    void insert(int key) {
        vector<Node**> path;  // the links we follow, from the root link down
        Node** link = &root;
        while (*link) {
            if (key == (*link)->key) return;
            path.push_back(link);
            link = key < (*link)->key ? &(*link)->left : &(*link)->right;
        }
        Node* child = *link = new Node(key);
        maxCount = max(maxCount, ++count);
        if (pow(1.5, (double)path.size()) <= count) return;  // not too deep
        int childSize = 1;
        for (int i = (int)path.size() - 1; i >= 0; i--) {
            Node* parent = *path[i];
            Node* sibling = parent->left == child ? parent->right : parent->left;
            int parentSize = childSize + 1 + sizeOf(sibling);
            if (3 * childSize > 2 * parentSize) {  // the scapegoat, tested with integers
                *path[i] = rebuild(parent);
                return;
            }
            child = parent;
            childSize = parentSize;
        }
    }
    void erase(int key) {
        Node** link = &root;
        while (*link && (*link)->key != key) link = key < (*link)->key ? &(*link)->left : &(*link)->right;
        if (!*link) return;
        Node* target = *link;
        if (target->left && target->right) {  // copy the next larger key, remove its node instead
            link = &target->right;
            while ((*link)->left) link = &(*link)->left;
            target->key = (*link)->key;
            target = *link;
        }
        *link = target->left ? target->left : target->right;
        delete target;
        if (3 * --count < 2 * maxCount) {  // too many deletions
            root = rebuild(root);
            maxCount = count;
        }
    }
};
```

**Complexity:** search is O(log n) in the worst case, as both rules keep the height O(log n). Space is O(n). One rebuild can cost O(n), but a subtree needs many updates, in proportion to its size, before it is unbalanced again. So insert and delete are O(log n) amortized. A rebuild needs O(n) extra space.

**When it is useful:** memory per node is tight, or rotations are expensive for your node data.

## 6. DSW rebalancing

The Day-Stout-Warren (DSW) algorithm balances an existing BST **without** copying the keys into an array.

1. **Make a vine.** While some node on the right spine (the root, its right child, and so on) has a left child, rotate right there. The result is a **vine**: a chain that only goes right.
2. **First pass.** Let m be the largest power of two that is at most n + 1. Make n + 1 - m left rotations, at the 1st, 3rd, 5th vine node and so on. The lowered nodes form the bottom level.
3. **Fold.** Set r = m - 1. While r > 1, halve r (round down) and make a pass of r left rotations in the same way.

For n = 5, m = 4:

```text
start (vine)           1-2-3-4-5
first pass, 2 moves    2-4-5       1 hangs under 2, 3 hangs under 4
r = 3 becomes 1        4-5         2 (with 1 and 3) hangs under 4

result                     4
                          / \
                         2   5
                        / \
                       1   3
```

**Complexity:** O(n) time, because each phase does fewer than n rotations. O(1) extra space. The final tree has every level full except possibly the last.

**When it is useful:** you let a BST grow for a while and then rebalance it once, with little memory.

## 7. Tournament trees: winners, losers, selection

Think of a knockout competition. The players are the leaves and each inner node is a match. A **tournament tree** (also called a **selection tree**) stores this. Here the smaller value wins.

```text
winner tree: store winners        loser tree: store losers
                                          champion: 3
         3                                    5
       /   \                                /   \
      3     5                              7     9
     / \   / \                            / \   / \
    7   3 9   5                          7   3 9   5
```

**Replay.** Change the leaf 3 to 8. Only the matches on its path to the root can change.

- Winner tree: the left match is now 7 against 8, so 7 wins. The final is 7 against 5, so 5 wins. At each level you read both children.
- Loser tree: carry 8 upward. It meets the stored loser 7. 7 wins, so store 8 there and carry 7. At the root, 7 meets the stored 5. Store 7, and 5 is champion. One stored value per level.

The loser shortcut works **only when you change the champion's leaf**. Only then does every node on the path hold the winner of the other side.

**Second smallest.** It must have lost directly to the champion, because nobody else can beat it. There are at most ceil(log2 n) such players. So for n >= 2, you find the two smallest with at most n + ceil(log2 n) - 2 comparisons.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Node i has children 2i and 2i + 1. The leaf of player p is node count + p.
class WinnerTree {
    int count;
    vector<int> values;
    vector<int> winner;  // index of the player who won below each node

    int play(int a, int b) const { return values[b] < values[a] ? b : a; }

public:
    explicit WinnerTree(const vector<int>& players)  // at least one player
        : count((int)players.size()), values(players), winner(2 * players.size()) {
        for (int p = 0; p < count; p++) winner[count + p] = p;
        for (int node = count - 1; node >= 1; node--) winner[node] = play(winner[2 * node], winner[2 * node + 1]);
    }
    int champion() const { return winner[1]; }  // index of the smallest value
    void update(int player, int value) {        // O(log n)
        values[player] = value;
        for (int node = (count + player) / 2; node >= 1; node /= 2)
            winner[node] = play(winner[2 * node], winner[2 * node + 1]);
    }
};

// Merges sorted runs with a loser tree.
vector<int> mergeRuns(const vector<vector<int>>& runs) {
    int k = (int)runs.size();
    if (k == 0) return {};
    vector<int> position(k, 0), loser(k, 0), winner(2 * k, 0);
    auto beats = [&](int a, int b) {  // a finished run loses against everyone
        if (position[b] == (int)runs[b].size()) return true;
        if (position[a] == (int)runs[a].size()) return false;
        return runs[a][position[a]] <= runs[b][position[b]];
    };
    for (int run = 0; run < k; run++) winner[k + run] = run;
    for (int node = k - 1; node >= 1; node--) {  // the first tournament
        int a = winner[2 * node], b = winner[2 * node + 1];
        if (!beats(a, b)) swap(a, b);
        winner[node] = a;
        loser[node] = b;
    }
    int champion = winner[1];
    vector<int> merged;
    while (position[champion] < (int)runs[champion].size()) {  // false only when all runs ended
        merged.push_back(runs[champion][position[champion]++]);
        int current = champion;
        for (int node = (k + champion) / 2; node >= 1; node /= 2)
            if (!beats(current, loser[node])) swap(current, loser[node]);
        champion = current;
    }
    return merged;
}

int main() {
    WinnerTree tree({7, 3, 9, 5});
    assert(tree.champion() == 1);  // the value 3
    tree.update(1, 8);             // the old champion becomes weak
    assert(tree.champion() == 3);  // the value 5
    assert(WinnerTree({4}).champion() == 0);  // one player

    assert((mergeRuns({{1, 5, 9}, {2, 6}, {3, 4, 8}}) == vector<int>{1, 2, 3, 4, 5, 6, 8, 9}));
    assert(mergeRuns({}).empty() && mergeRuns({{}, {}}).empty());
    assert((mergeRuns({{}, {2, 2}, {1}}) == vector<int>{1, 2, 2}));  // an empty run, equal values
    cout << "All tests passed\n";
}
```

**Complexity:** a winner tree takes O(n) time to build, O(n) space, and O(log n) per replay. Merging N values from k runs costs O(k + N log k) time and O(k) extra space, plus the output.

**When it is useful:** merging many sorted **runs** (sorted lists), as in [external sorting](../04-sorting-searching/09-external-sorting-and-sorting-networks.md). A winner tree that allows any leaf to change is a [segment tree](../12-advanced-data-structures/01-segment-tree.md) for "minimum".

## 8. van Emde Boas tree

A **van Emde Boas (vEB) tree** stores integers from 0 to u - 1, where u (the **universe** size) is a power of two. It finds the next larger key in O(log log u) time.

**Universe splitting.** Cut the universe into about √u **clusters** of about √u numbers each. For u = 16, key x lives in cluster `x / 4` at position `x % 4`. In bits, these are the **high** half and the **low** half. A second small structure, the **summary**, remembers which clusters are not empty. Each cluster and the summary are vEB trees again.

**The special trick.** Each vEB node keeps its smallest key in the field `min` and does **not** store it in any cluster. It also keeps a copy of its largest key in `max`.

Here is {2, 3, 9, 14} with u = 16:

```text
min = 2   max = 14
summary:   {0, 2, 3}        clusters that are not empty
cluster 0: {3}      key 3  = 0 * 4 + 3     (2 is only in min)
cluster 1: { }
cluster 2: {1}      key 9  = 2 * 4 + 1
cluster 3: {2}      key 14 = 3 * 4 + 2
```

**Successor** of 3 (the smallest key greater than 3). High is 0 and low is 3. The max of cluster 0 is 3, so nothing larger is inside. Ask the summary for the next cluster after 0: it is 2. Answer with the min of cluster 2: 2 * 4 + 1 = 9.

It searched **either** inside one cluster **or** the summary, never both. Looking at `max` told it which, in O(1).

**Insert.** If the target cluster is empty, add its number to the summary and drop the key in, in O(1). Otherwise recurse into the cluster only.

**Time.** Each call halves the number of bits (for u = 2^32: 32, 16, 8, 4, 2, 1) and makes one real recursive call, so the depth is O(log log u). The full code is [P3](#p3-van-emde-boas-tree-classic-advanced).

**Space** is O(u), even for a nearly empty set. If you create clusters only when needed, in hash tables, space is O(n log log u) for n keys, and the times hold on average.

**When it is useful:** a small integer universe and a huge number of successor queries. In interviews, name it when asked "can you beat O(log n) for integer keys?"

### x-fast and y-fast tries (notes)

Let w = log2 u be the number of bits in a key.

- An **x-fast trie** is a binary [trie](13-trie.md) of the keys' bits, with a hash table of the existing prefixes on each level and a sorted linked list of the leaves. Each prefix also stores its smallest and largest leaf. If a prefix exists, all shorter ones do. So **binary search** for the longest existing prefix of x. Its stored leaf and the list give the successor, in O(log w) = O(log log u) on average. Updates take O(w) on average and space is O(n w).
- A **y-fast trie** splits the sorted keys into groups of about w neighbors, each in a balanced BST. Only one representative per group goes into an x-fast trie. Space drops to O(n). Successor stays O(log log u), and updates become O(log log u) amortized, both on average.

## 9. Link-cut tree (idea)

A **link-cut tree** keeps a **forest** (a set of separate trees) that changes. It supports `link` (attach one tree under a node), `cut` (remove an edge), `findRoot`, and queries such as the sum on a path.

The idea is to cut each tree into **preferred paths**, which are vertical chains. A chain continues from a node into at most one child. Each chain is stored in a [splay tree](09-splay-tree-and-treap.md), ordered by depth.

```text
real tree          preferred paths (double lines)     after access(4)
     1                    1                                 1
    / \                 //  \                             //  \
   2   3               2     3                           2     3
  / \                 / \\                             // \
 4   5               4    5                           4    5
                    chains: 1-2-5, 3, 4              chains: 1-2-4, 3, 5
```

The key operation, `access(v)`, makes the path from the root to v one chain. Its splay tree then holds exactly that path. Each operation is O(log n) amortized.

**When it is useful:** connectivity and path queries in a forest while edges change. It is very rare in interviews.

## 10. More trees in brief

### m-way search trees, B* trees and ISAM

An **m-way search tree** lets a node hold up to m - 1 sorted keys and m children. The keys cut the range into gaps, one for each child:

```text
            [20 | 40]              a 3-way search tree
           /    |    \
   [10 | 15]  [30]  [50 | 60]
```

It has no balance rule, so it can become a chain. A [B-tree](10-b-tree-and-b-plus-tree.md) is an m-way search tree with balance rules.

A **B\* tree** keeps non-root nodes about two thirds full or more, not half. A full node first passes keys to a sibling. When both are full, the two become three.

**ISAM** (indexed sequential access method) is a **fixed** multi-level index over sorted disk pages. A record that does not fit goes into an **overflow chain** behind its page. Long chains make searches slow until the index is rebuilt.

### Digital search tree

A **digital search tree** stores one whole key in every node, like a BST. But it chooses the branch by a **bit** of the key: the first bit at the root, the second one level down, and so on (0 goes left). Insert 110, 010, 100, 001:

```text
        110
       /   \
    010     100
    /
  001
```

A search compares the whole key at each node, then follows the next bit. With w-bit keys the height is at most w + 1 nodes, with no rebalancing. But an inorder walk is **not** sorted: here it gives 001, 010, 110, 100. A [trie](13-trie.md) keeps the order.

### Merkle tree

A **Merkle tree** is a tree of hashes. A **hash** is a short fingerprint of some data. Each leaf is the hash of one data block. Each inner node is the hash of its children's hashes.

```text
            root = H(h12, h34)
           /                  \
  h12 = H(h1, h2)        h34 = H(h3, h4)
    /        \             /        \
h1 = H(A)  h2 = H(B)   h3 = H(C)  h4 = H(D)
```

- **Compare two copies:** equal roots mean equal data (unless two inputs collide, which a cryptographic hash makes practically impossible). Otherwise, go down only into children whose hashes differ.
- **Prove that C is included:** send C, h4 and h12. The receiver rebuilds the root and compares it with a root it trusts. That is about log2 n hashes.
- **Update one block:** only the hashes on its path change.

Hash leaves and inner nodes differently, for example with different prefixes. Otherwise two child hashes can pass as a data block. Git, blockchains and replica repair in some databases use this idea.

### Forests and the forest to binary tree conversion

A **forest** is a set of separate trees. Remove the root of a tree, and its subtrees form a forest. Any forest can be stored as **one binary tree**: the left link is the **first child**, and the right link is the **next sibling**. The roots count as siblings.

```text
forest:     1          5    binary tree:      1
          / | \        |                    /   \
         2  3  4       6                   2     5
                                            \   /
                                             3 6
                                              \
                                               4
```

The preorder of the forest equals the preorder of the binary tree. The postorder of the forest equals the **inorder** of the binary tree.

[Delete Nodes And Return Forest](https://leetcode.com/problems/delete-nodes-and-return-forest/) (LeetCode 1110) makes a forest by cutting: delete the listed values from a binary tree and return the roots that remain. Process the children first. A deleted node gives its surviving children to the answer and returns null to its parent. A surviving original root is also an answer.

```cpp compile
struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
};

class Solution {
    TreeNode* prune(TreeNode* node, const unordered_set<int>& doomed, vector<TreeNode*>& roots) {
        if (!node) return nullptr;
        node->left = prune(node->left, doomed, roots);
        node->right = prune(node->right, doomed, roots);
        if (!doomed.count(node->val)) return node;
        if (node->left) roots.push_back(node->left);  // surviving children become roots
        if (node->right) roots.push_back(node->right);
        return nullptr;  // the parent drops its link
    }

public:
    vector<TreeNode*> delNodes(TreeNode* root, vector<int>& to_delete) {
        unordered_set<int> doomed(to_delete.begin(), to_delete.end());
        vector<TreeNode*> roots;
        if (prune(root, doomed, roots)) roots.push_back(root);
        return roots;
    }
};
```

This takes O(n + d) time on average for d values to delete, because of the hash set. It uses O(d + h) extra space for a tree of height h, plus the output.

## 11. Solved problems

In the trees below, `20(10r,-)` means: key 20, a left child 10, and no right child. The `r` marks a red node.

### P1. Left-leaning red-black tree insert (Classic, Hard)

**Problem:** Keep a set of integers in a binary search tree with insert and lookup, both O(log n) in the worst case.

**Example:** inserting 10, 20, 30, 5, 3, 7, 8 gives a perfect tree with root 8 and height 3. A plain BST would have height 4.

**Pattern:** Self-balancing tree, Data structure implementation

**How to recognize it:** you must write the ordered set yourself, a worst-case O(log n) is required, and nothing is deleted.

**Brute force:** a plain BST. It costs O(n) per operation when the keys arrive sorted.

**Key idea:** add a red leaf as in a normal BST. While the recursion returns, apply the three repairs of [section 2](#2-left-leaning-red-black-tree) at each node.

**Dry run:**

| Insert | What happens on the way up | Tree after |
|---|---|---|
| 10 | the root is red: paint it black | `10` |
| 20 | red right child: `rotateLeft(10)` | `20(10r,-)` |
| 30 | two red children: `flipColors(20)`, paint the root black | `20(10,30)` |
| 5 | nothing breaks | `20(10(5r,-),30)` |
| 3 | two reds in a row below 10: `rotateRight(10)`, `flipColors(5)` | `20(5r(3,10),30)` |
| 7 | nothing breaks | `20(5r(3,10(7r,-)),30)` |
| 8 | a chain of repairs, below | `8(5(3,7),20(10,30))` |

```text
insert 8 (a red right child of 7)
  at 7:   right child is red     rotateLeft(7)
  at 10:  two reds in a row      rotateRight(10), then flipColors(8): 8 turns red
  at 5:   right child 8 is red   rotateLeft(5)
  at 20:  two reds in a row      rotateRight(20), then flipColors(8)
  root:   paint 8 black
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class LLRBTree {
    struct Node {
        int key;
        bool red = true;  // the color of the link from the parent
        Node* left = nullptr;
        Node* right = nullptr;
        explicit Node(int value) : key(value) {}
    };
    Node* root = nullptr;

    static bool isRed(const Node* n) { return n && n->red; }  // an empty child is black

    static Node* rotateLeft(Node* h) {
        Node* x = h->right;
        h->right = x->left;
        x->left = h;
        x->red = h->red;  // x takes over the link from the parent
        h->red = true;
        return x;
    }
    static Node* rotateRight(Node* h) {
        Node* x = h->left;
        h->left = x->right;
        x->right = h;
        x->red = h->red;
        h->red = true;
        return x;
    }
    static void flipColors(Node* h) {
        h->red = true;  // the middle key joins the parent
        h->left->red = h->right->red = false;
    }
    static Node* insert(Node* h, int key) {
        if (!h) return new Node(key);
        if (key < h->key) h->left = insert(h->left, key);
        else if (key > h->key) h->right = insert(h->right, key);
        // the order matters
        if (isRed(h->right) && !isRed(h->left)) h = rotateLeft(h);
        if (isRed(h->left) && isRed(h->left->left)) h = rotateRight(h);
        if (isRed(h->left) && isRed(h->right)) flipColors(h);
        return h;
    }
    static void destroy(Node* n) {
        if (n) { destroy(n->left); destroy(n->right); delete n; }
    }
    static string show(const Node* n) {
        if (!n) return "-";
        string text = to_string(n->key) + (n->red ? "r" : "");
        if (n->left || n->right) text += "(" + show(n->left) + "," + show(n->right) + ")";
        return text;
    }
    // The number of black nodes on every path down, or -1 if a rule is broken.
    static int blackHeight(const Node* n, long long low, long long high) {
        if (!n) return 0;
        if (n->key <= low || n->key >= high || isRed(n->right)) return -1;
        if (n->red && isRed(n->left)) return -1;
        int a = blackHeight(n->left, low, n->key);
        int b = blackHeight(n->right, n->key, high);
        if (a < 0 || a != b) return -1;
        return a + (n->red ? 0 : 1);
    }

public:
    LLRBTree() = default;
    LLRBTree(const LLRBTree&) = delete;
    LLRBTree& operator=(const LLRBTree&) = delete;
    ~LLRBTree() { destroy(root); }

    void insert(int key) {  // a repeated key changes nothing
        root = insert(root, key);
        root->red = false;
    }
    bool contains(int key) const {
        const Node* n = root;
        while (n && n->key != key) n = key < n->key ? n->left : n->right;
        return n != nullptr;
    }
    string show() const { return show(root); }
    bool isValid() const { return !isRed(root) && blackHeight(root, LLONG_MIN, LLONG_MAX) >= 0; }
};

int main() {
    LLRBTree tree;
    assert(tree.show() == "-" && !tree.contains(1) && tree.isValid());  // empty
    vector<pair<int, string>> steps = {
        {10, "10"}, {20, "20(10r,-)"}, {30, "20(10,30)"}, {5, "20(10(5r,-),30)"},
        {3, "20(5r(3,10),30)"}, {7, "20(5r(3,10(7r,-)),30)"}, {8, "8(5(3,7),20(10,30))"}};
    for (const auto& [key, expected] : steps) {
        tree.insert(key);
        assert(tree.show() == expected && tree.isValid());
    }
    tree.insert(8);  // duplicate
    assert(tree.show() == "8(5(3,7),20(10,30))" && tree.contains(7) && !tree.contains(9));

    LLRBTree sorted;  // sorted input
    for (int key = 1; key <= 1023; key++) sorted.insert(key);
    assert(sorted.isValid() && sorted.contains(1023));

    mt19937 rng(7);
    for (int round = 0; round < 200; round++) {
        LLRBTree actual;
        set<int> model;
        for (int step = 0; step < 100; step++) {
            int key = (int)(rng() % 150), probe = (int)(rng() % 150);
            actual.insert(key);
            model.insert(key);
            assert(actual.isValid() && actual.contains(probe) == (model.count(probe) == 1));
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(log n) time for insert and lookup, because the height is at most 2 log2(n+1) and each level costs O(1). O(n) space, plus O(log n) recursion stack during insert.

**Follow-up:** "How do you delete?" On the way down, move red links along so that the node you remove is red. Repair on the way up. It has many details, so describe it, or use the [classic red-black tree](08-red-black-tree.md) or an AA tree.

### P2. AA tree insert (Classic, Hard)

**Problem:** Keep a set of integers in an AA tree with insert and lookup in O(log n). The code below also deletes.

**Example:** inserting 10, 20, 30, 5, 3, 7, 8 gives root 8 on level 3, with 5 and 20 on level 2. The shape matches P1.

**Pattern:** Self-balancing tree, Data structure implementation

**How to recognize it:** you must write a balanced BST by hand, with as few special cases as possible.

**Brute force:** a sorted array finds keys fast but needs O(n) per insert.

**Key idea:** insert a level-1 leaf. Then every node on the way back runs `split(skew(t))`.

**Dry run:** the notation is `key:level`.

| Insert | Repairs that change something | Tree after |
|---|---|---|
| 10 | none | `10:1` |
| 20 | none: a right child on the same level is allowed | `10:1(-,20:1)` |
| 30 | split at 10: 20 rises | `20:2(10:1,30:1)` |
| 5 | skew at 10 | `20:2(5:1(-,10:1),30:1)` |
| 3 | skew at 5, split at 3 (5 rises), skew at 20 | `5:2(3:1,20:2(10:1,30:1))` |
| 7 | skew at 10 | `5:2(3:1,20:2(7:1(-,10:1),30:1))` |
| 8 | skew at 10, split at 7 (8 rises), skew at 20, split at 5 (8 rises) | `8:3(5:2(3:1,7:1),20:2(10:1,30:1))` |

Deleting 3 from the last tree gives `8:2(5:1(-,7:1),20:2(10:1,30:1))`. Node 5 lost a child, so it drops to level 1. Then 8 drops to level 2.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class AATree {
    struct Node {
        int key;
        int level = 1;
        Node* left = nullptr;
        Node* right = nullptr;
        explicit Node(int value) : key(value) {}
    };
    Node* root = nullptr;

    static int levelOf(const Node* n) { return n ? n->level : 0; }
    static Node* skew(Node* t) {  // no left child on the same level
        if (!t || levelOf(t->left) != t->level) return t;
        Node* l = t->left;
        t->left = l->right;
        l->right = t;
        return l;
    }
    static Node* split(Node* t) {  // no two right links in a row on one level
        if (!t || !t->right || levelOf(t->right->right) != t->level) return t;
        Node* r = t->right;
        t->right = r->left;
        r->left = t;
        r->level++;  // the middle node moves up
        return r;
    }
    static Node* insert(Node* t, int key) {
        if (!t) return new Node(key);
        if (key < t->key) t->left = insert(t->left, key);
        else if (key > t->key) t->right = insert(t->right, key);
        return split(skew(t));
    }
    static Node* erase(Node* t, int key) {
        if (!t) return nullptr;  // not found
        if (key < t->key) t->left = erase(t->left, key);
        else if (key > t->key) t->right = erase(t->right, key);
        else if (!t->left && !t->right) {
            delete t;
            return nullptr;
        } else {  // copy a neighbor key here, then erase that key lower down
            bool useNext = !t->left;
            Node* n = useNext ? t->right : t->left;
            while (useNext ? n->left : n->right) n = useNext ? n->left : n->right;
            t->key = n->key;
            Node*& side = useNext ? t->right : t->left;
            side = erase(side, t->key);
        }
        int allowed = min(levelOf(t->left), levelOf(t->right)) + 1;
        if (allowed < t->level) {  // a child became lower, so t must move down
            t->level = allowed;
            if (levelOf(t->right) > allowed) t->right->level = allowed;
        }
        t = skew(t);
        t->right = skew(t->right);
        if (t->right) t->right->right = skew(t->right->right);
        t = split(t);
        t->right = split(t->right);
        return t;
    }
    static void destroy(Node* n) {
        if (n) { destroy(n->left); destroy(n->right); delete n; }
    }
    static string show(const Node* n) {
        if (!n) return "-";
        string text = to_string(n->key) + ":" + to_string(n->level);
        if (n->left || n->right) text += "(" + show(n->left) + "," + show(n->right) + ")";
        return text;
    }
    static bool valid(const Node* t, long long low, long long high) {
        if (!t) return true;
        if (t->key <= low || t->key >= high) return false;
        if (levelOf(t->left) != t->level - 1) return false;
        if (levelOf(t->right) != t->level && levelOf(t->right) != t->level - 1) return false;
        if (t->right && levelOf(t->right->right) >= t->level) return false;
        return valid(t->left, low, t->key) && valid(t->right, t->key, high);
    }

public:
    AATree() = default;
    AATree(const AATree&) = delete;
    AATree& operator=(const AATree&) = delete;
    ~AATree() { destroy(root); }

    void insert(int key) { root = insert(root, key); }
    void erase(int key) { root = erase(root, key); }
    bool contains(int key) const {
        const Node* n = root;
        while (n && n->key != key) n = key < n->key ? n->left : n->right;
        return n != nullptr;
    }
    string show() const { return show(root); }
    bool isValid() const { return valid(root, LLONG_MIN, LLONG_MAX); }
};

int main() {
    AATree tree;
    tree.erase(4);  // empty tree
    assert(tree.show() == "-" && tree.isValid());
    vector<pair<int, string>> steps = {
        {10, "10:1"}, {20, "10:1(-,20:1)"}, {30, "20:2(10:1,30:1)"},
        {5, "20:2(5:1(-,10:1),30:1)"}, {3, "5:2(3:1,20:2(10:1,30:1))"},
        {7, "5:2(3:1,20:2(7:1(-,10:1),30:1))"}, {8, "8:3(5:2(3:1,7:1),20:2(10:1,30:1))"}};
    for (const auto& [key, expected] : steps) {
        tree.insert(key);
        assert(tree.show() == expected && tree.isValid());
    }
    tree.erase(3);  // tricky: levels drop on two nodes
    assert(tree.show() == "8:2(5:1(-,7:1),20:2(10:1,30:1))" && tree.isValid());

    mt19937 rng(11);
    for (int round = 0; round < 200; round++) {
        AATree actual;
        set<int> model;
        for (int step = 0; step < 200; step++) {
            int key = (int)(rng() % 60), probe = (int)(rng() % 60);
            if (rng() % 3 == 0) {
                actual.erase(key);
                model.erase(key);
            } else {
                actual.insert(key);
                model.insert(key);
            }
            assert(actual.isValid() && actual.contains(probe) == (model.count(probe) == 1));
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(log n) time per operation, because the height is at most 2 log2(n+1) and each level does a fixed number of skews and splits. O(n) space, plus O(log n) recursion stack.

**Follow-up:** "AA tree or treap?" An AA tree has a worst-case guarantee and no random numbers. A [treap](09-splay-tree-and-treap.md) gives O(log n) expected, and its split and merge help with range operations.

### P3. van Emde Boas tree (Classic, Advanced)

**Problem:** Store a set of integers from 0 to 2^bits - 1. Support insert, erase, lookup, minimum, maximum, successor and predecessor. Return -1 when there is no answer.

**Example:** with bits = 4 and the keys {2, 3, 9, 14}: `successor(3)` is 9 and `predecessor(3)` is 2.

**Pattern:** Data structure implementation, Ordered set

**How to recognize it:** the keys are integers below a known u, memory of O(u) is acceptable, and you need the next or previous key faster than O(log n).

**Brute force:** a boolean array of size u. Insert is O(1), but successor scans up to O(u) cells.

**Key idea:** split each key into the high and low halves of its bits. Keep `min` out of the clusters, and use `max` to decide where to search, so every operation makes only one real recursive call.

**Dry run:** `successor(3)` on {2, 3, 9, 14}. The summary is itself a vEB tree over 0 to 3 that holds {0, 2, 3}.

| Structure | Call | What happens | Returns |
|---|---|---|---|
| top (4 bits) | successor(3) | cluster 0 has max 3, not above low 3: ask the summary | 2 * 4 + 1 = 9 |
| summary (2 bits), min 0 | successor(0) | its cluster 0 is empty (0 is only in `min`): ask its own summary | 1 * 2 + 0 = 2 |
| summary of the summary (1 bit), holds {1} | successor(0) | its minimum 1 is greater than 0 | 1 |

`erase(2)` removes the top minimum. The smallest key in the clusters, 3, becomes `min`. It leaves cluster 0, which becomes empty, so 0 leaves the summary.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class VebTree {
    int bits;
    int lowBits = 0;
    int minKey = -1;  // stored only here, never in a cluster
    int maxKey = -1;  // a copy: also in a cluster, unless it equals minKey
    unique_ptr<VebTree> summary;  // the numbers of the clusters that are not empty
    vector<unique_ptr<VebTree>> clusters;

    int high(int x) const { return x >> lowBits; }  // cluster number
    int low(int x) const { return x & ((1 << lowBits) - 1); }
    int join(int h, int l) const { return (h << lowBits) | l; }

    void add(int x) {  // x must be absent
        if (empty()) {
            minKey = maxKey = x;
            return;
        }
        if (x < minKey) swap(x, minKey);  // the old minimum goes down
        if (x > maxKey) maxKey = x;
        if (bits == 1) return;
        int h = high(x);
        if (clusters[h]->empty()) summary->add(h);
        clusters[h]->add(low(x));  // O(1) if the cluster was empty
    }
    void remove(int x) {  // x must be present
        if (minKey == maxKey) {
            minKey = maxKey = -1;
            return;
        }
        if (bits == 1) {
            minKey = maxKey = 1 - x;      // only the other key stays
            return;
        }
        if (x == minKey) {                // promote the smallest key from the clusters
            int first = summary->minKey;
            x = minKey = join(first, clusters[first]->minKey);
        }
        int h = high(x);
        clusters[h]->remove(low(x));
        if (clusters[h]->empty()) summary->remove(h);  // then the line above was O(1)
        if (x == maxKey) {
            int last = summary->maxKey;
            maxKey = last == -1 ? minKey : join(last, clusters[last]->maxKey);
        }
    }

public:
    explicit VebTree(int universeBits) : bits(universeBits) {  // universeBits >= 1
        if (bits == 1) return;
        lowBits = bits / 2;
        int highBits = bits - lowBits;
        summary = make_unique<VebTree>(highBits);
        for (int i = 0; i < (1 << highBits); i++) clusters.push_back(make_unique<VebTree>(lowBits));
    }
    // Every argument x below must be from 0 to 2^bits - 1.
    bool empty() const { return minKey == -1; }
    int minimum() const { return minKey; }
    int maximum() const { return maxKey; }
    bool contains(int x) const {
        if (x == minKey || x == maxKey) return true;
        return bits > 1 && clusters[high(x)]->contains(low(x));
    }
    void insert(int x) {
        if (!contains(x)) add(x);
    }
    void erase(int x) {
        if (contains(x)) remove(x);
    }
    int successor(int x) const {  // smallest key greater than x
        if (!empty() && x < minKey) return minKey;
        if (bits == 1) return x == 0 && maxKey == 1 ? 1 : -1;
        int h = high(x);
        if (!clusters[h]->empty() && low(x) < clusters[h]->maxKey)
            return join(h, clusters[h]->successor(low(x)));  // inside the same cluster
        int next = summary->successor(h);
        return next == -1 ? -1 : join(next, clusters[next]->minKey);
    }
    int predecessor(int x) const {  // largest key smaller than x
        if (!empty() && x > maxKey) return maxKey;
        if (bits == 1) return x == 1 && minKey == 0 ? 0 : -1;
        int h = high(x);
        if (!clusters[h]->empty() && low(x) > clusters[h]->minKey)
            return join(h, clusters[h]->predecessor(low(x)));
        int before = summary->predecessor(h);
        if (before != -1) return join(before, clusters[before]->maxKey);
        return !empty() && x > minKey ? minKey : -1;  // minKey is in no cluster
    }
};

int main() {
    VebTree tree(4);
    assert(tree.empty() && tree.successor(0) == -1 && tree.predecessor(15) == -1);
    for (int key : {2, 3, 9, 14}) tree.insert(key);
    assert(tree.successor(3) == 9 && tree.successor(10) == 14 && tree.successor(14) == -1);
    assert(tree.predecessor(9) == 3 && tree.predecessor(2) == -1);
    assert(tree.predecessor(3) == 2);  // tricky: the answer is the minimum
    tree.erase(2);                     // tricky: 3 is promoted to minimum
    assert(tree.minimum() == 3 && !tree.contains(2) && tree.successor(3) == 9);
    tree.erase(14);
    tree.erase(14);  // missing key: nothing changes
    assert(tree.maximum() == 9);
    tree.erase(3);
    tree.erase(9);
    assert(tree.empty() && tree.maximum() == -1);

    mt19937 rng(5);
    for (int bits = 1; bits <= 9; bits++) {
        VebTree actual(bits);
        set<int> model;
        for (int step = 0; step < 3000; step++) {
            int key = (int)(rng() % (1u << bits)), x = (int)(rng() % (1u << bits));
            if (rng() % 2 == 0) {
                actual.insert(key);
                model.insert(key);
            } else {
                actual.erase(key);
                model.erase(key);
            }
            auto above = model.upper_bound(x);
            auto atLeast = model.lower_bound(x);
            assert(actual.contains(x) == (model.count(x) == 1));
            assert(actual.successor(x) == (above == model.end() ? -1 : *above));
            assert(actual.predecessor(x) == (atLeast == model.begin() ? -1 : *prev(atLeast)));
            assert(actual.minimum() == (model.empty() ? -1 : *model.begin()));
            assert(actual.maximum() == (model.empty() ? -1 : *model.rbegin()));
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** minimum and maximum are O(1). The other operations are O(log log u), because each call halves the bits and makes one real recursive call. Space is O(u), and building the empty tree takes O(u) time.

**Edge cases:** the 1-bit universe, erasing the minimum or maximum, and a predecessor that is the minimum.

**Follow-up:** "u is 2^30 but there are only a thousand keys." Create clusters on first use, or use `std::set` and accept O(log n).

## Common pitfalls

1. **LLRB repairs joined with `else if`, or reordered.** One node may need two or three of them in a row. Use three separate `if` statements: rotate left, rotate right, flip.
2. **Forgetting to paint the LLRB root black.** A color flip at the root turns it red. Set `root->red = false` after every insert.
3. **vEB with the minimum stored in a cluster too.** Inserting into an empty cluster then recurses, so one call makes two real calls. The time becomes O(log u). Keep `min` outside.
4. **vEB predecessor without the last check on `min`.** No cluster holds the minimum, so `predecessor(3)` in {2, 3} would return -1.
5. **Replaying a loser tree after changing any leaf.** The stored losers are right only for the champion's path. For other leaves, use a winner tree.
6. **Merkle tree with a weak hash or no leaf prefix.** Data can then be forged to match a root. Use a cryptographic hash.

## Practice list

- [ ] [Balance a Binary Search Tree](https://leetcode.com/problems/balance-a-binary-search-tree/) (LeetCode 1382, Medium): use DSW to balance with rotations only.
- [ ] [Find Duplicate Subtrees](https://leetcode.com/problems/find-duplicate-subtrees/) (LeetCode 652, Medium): give each subtree a fingerprint made from its children, as a Merkle tree does.
- [ ] [Smallest Number in Infinite Set](https://leetcode.com/problems/smallest-number-in-infinite-set/) (LeetCode 2336, Medium): the numbers form a small universe, so try your vEB tree.
- [ ] [Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) (LeetCode 23, Hard): replace the heap with a loser tree.
- [ ] [Number of Ways to Reorder Array to Get Same BST](https://leetcode.com/problems/number-of-ways-to-reorder-array-to-get-same-bst/) (LeetCode 1569, Hard): the root comes first, and the two sides may interleave.

## Interview questions

<details>
<summary><strong>Q1. How does a van Emde Boas tree reach O(log log u), and why is it rarely used?</strong></summary>

It splits a key into two halves of its bits and does real recursive work on only one half. It stores the minimum outside the clusters, so inserting into an empty cluster is O(1). The simple form needs O(u) memory and has a lot of overhead, so a balanced BST or a bitset is often chosen.

</details>

<details>
<summary><strong>Q2. Treap, randomized BST and scapegoat tree: what is different?</strong></summary>

A treap saves a random priority in each node, in heap order. A randomized BST saves subtree sizes and draws new random numbers during each update. Both give O(log n) expected. A scapegoat tree uses no randomness and no per-node data, and gives O(log n) worst-case search with O(log n) amortized updates.

</details>

<details>
<summary><strong>Q3. To merge k sorted files, why use a loser tree and not a heap?</strong></summary>

Both need O(log k) per output value. After the champion is replaced, a loser tree walks one fixed path and compares once per level. A heap sift-down compares the two children and then the parent. In an interview, `std::priority_queue` is usually enough.

</details>

<details>
<summary><strong>Q4. Two servers hold a million records. How do you find the few that differ without sending them all?</strong></summary>

Both build a Merkle tree over the records, grouped by the same key ranges. They compare the roots, then only the children of nodes whose hashes differ. Each changed range costs about log n hash comparisons. Do not group by position: one inserted record would shift every later position.

</details>
