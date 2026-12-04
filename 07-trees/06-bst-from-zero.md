# Binary Search Trees From Zero

> **Level:** Beginner · **Priority:** T1 · **Time:** 220 min · **Read first:** [Binary trees from zero](01-binary-tree-from-zero.md), [Tree traversals](02-tree-traversals.md) · **Next:** [AVL trees](07-avl-tree.md)

A binary search tree is a binary tree that keeps its keys in order. The order lets you find, add and remove a key by walking one path from the top. It is also the base of the balanced trees behind `std::set` and `std::map`.

## Quick revision

- **The BST rule:** at **every** node, all keys in the left subtree are smaller, and all keys in the right subtree are larger. It covers whole subtrees, not only the two children.
- An **inorder** walk (left, node, right) gives the keys in sorted order. A binary tree is a BST (with distinct keys) **exactly when** its inorder list is strictly increasing.
- **Search and insert:** compare, then go left or right. A new key always becomes a leaf. **Minimum:** far left. **Maximum:** far right.
- **Floor, ceiling, successor, predecessor:** walk down, remember the best candidate.
- **Range query:** go left only if the node is above `low`, right only if below `high`.
- **Delete:** a leaf is removed. A node with one child is replaced by that child. A node with two children takes the key of its **successor** (smallest key on the right), and then the successor's node is removed.
- **Validate:** give each node an open range `(low, high)` inherited from all its ancestors.
- **Duplicates:** best kept as a `count` field in the node.
- Every one-path operation costs **O(h)**, where `h` is the height. That is O(log n) for a balanced tree and O(n) for a chain. Sorted input builds a chain.
- **Changing the shape** (insert, delete, trim): return the new root of each subtree.
- **Is some subtree a BST?** Report upward: BST or not, smallest key, largest key, size or sum.
- The number of BST shapes with `n` keys is the **Catalan number**: 1, 2, 5, 14, 42 for n = 1 to 5.

## How to recognize it

Ask these three questions. If all three answers are yes, use the BST rule.

1. Does the problem give you a binary search tree, ask you to check, repair or build one, or need changing data kept in sorted order?
2. Does the question depend on the **order** of the keys: smaller, larger, closest, k-th, a range?
3. Can the order let you **skip** a side, or give you **sorted order for free**?

Exception: to count or list all BST shapes (P13, P14), try every key as the root.

### The signal table

| Words in the problem | What they tell you |
|---|---|
| "binary search tree" with "search", "find", "insert" | Walk down one path |
| "closest", "floor", "ceiling", "next larger key", "successor" | Walk down and remember the best candidate |
| "all values in the range `[low, high]`" | DFS that skips useless sides |
| "k-th smallest" | Inorder, stop at the k-th node |
| "k-th largest", "sum of all greater keys" | Reverse inorder: right, node, left |
| "minimum difference between any two nodes", "most frequent value" | Inorder, compare with the previous key |
| "two nodes were swapped by mistake" | Inorder, look for places where the order drops |
| "is it a valid BST" | Bounds passed down, or a strictly increasing inorder |
| "lowest common ancestor" in a BST | The first node that does not have both targets on one side |
| "delete a node", "remove keys outside a range" | Recursion that returns the new subtree root |
| "how many different BSTs", "build all BSTs" | Try every key as the root |
| "largest subtree that is a BST" in a plain binary tree | Postorder: children report facts upward |
| "data arrives over time, keep it ordered" | `std::set` or `std::map` |

### Which BST tool

```mermaid
flowchart TD
    A["A question about a search tree"] --> B{"Is the BST rule promised?"}
    B -- "no, find or check it" --> C["Bounds going down,<br/>or facts coming up"]
    B -- yes --> D{"One target key, or the<br/>border next to it?"}
    D -- yes --> E["Walk down one path"]
    D -- no --> F{"All keys inside<br/>a range?"}
    F -- yes --> G["DFS that skips sides"]
    F -- no --> H{"Neighbors in sorted order,<br/>ranks or running totals?"}
    H -- yes --> I["Inorder or reverse inorder"]
    H -- no --> J["Counting or building shapes:<br/>try every root"]
```

### Why a BST and not something else

| You need | Sorted array | Hash table | Balanced BST |
|---|---|---|---|
| Find a key | O(log n) | O(1) on average | O(log n) |
| Insert or delete | O(n) | O(1) on average | O(log n) |
| Next larger key | O(log n) | O(n) | O(log n) |
| All keys in order | O(n) | O(n log n) | O(n) |

A plain BST reaches the last column only while its height stays small.

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| A binary tree with no order rule | [Tree DFS problems](03-tree-dfs-problems.md) | You cannot skip a side. You must look at both. |
| Only exact lookups | [Hash table](../02-arrays-strings-hashing/03-hash-tables-from-zero.md) | It is O(1) on average, and order is never used. |
| Only the smallest or largest, again and again | [Heap](11-heap-from-zero.md) | Less code, and reading the top is O(1). |
| The data never changes | [Binary search](../04-sorting-searching/06-binary-search-basics.md) on a sorted array | Same halving idea, with no pointers. |
| A guaranteed O(log n) on any input | [AVL tree](07-avl-tree.md) or `std::set` ([ordered set patterns](../05-core-patterns/19-ordered-set-patterns.md)) | A plain BST can become a chain. |
| "next greater element to the right" in an array | [Monotonic stack](../05-core-patterns/12-monotonic-stack.md) | "Next" means next by **position**. A BST orders by value only. |
| Sums over index ranges, with updates | [Fenwick tree](../12-advanced-data-structures/03-fenwick-tree.md) | Positions, not keys. |
| "build the tree from traversals", "serialize" | [Tree construction and serialization](05-tree-construction-and-serialization.md) | The task is rebuilding a shape. |

## 1. The idea in plain English

Think of guessing a number from 1 to 100. You guess 50, hear "smaller", and half the numbers are gone. A binary search tree stores that game: each node is a guess, with the smaller keys on the left and the larger keys on the right.

A **key** is the value that decides the order. A **subtree** is a node together with everything below it.

```text
          50
        /    \
      30      70
     /  \    /  \
   20    40 60    80
```

To find 60: it is larger than 50, so go right. It is smaller than 70, so go left. Found, after looking at 3 of the 7 nodes. The whole left half of the tree was never touched.

**The BST rule.** For every node with key `k`:

- every key in its **left subtree** is smaller than `k`,
- every key in its **right subtree** is larger than `k`.

"Every key in the subtree" is the part people forget. Look at this tree:

```text
      50
     /  \
   30    70
        /
      40        40 < 70, but 40 sits to the right of 50
```

Each parent and child pair looks fine. It is still **not** a BST. A search for 40 goes left at 50 and never finds it.

The rule above allows no equal keys. [Section 7](#7-duplicates) handles duplicates.

The **height** `h` is the number of edges on the longest path from the root down to a leaf. The tree of seven keys has height 2. An empty tree has height -1.

## 2. Why inorder is sorted

An **inorder** walk visits the left subtree, then the node, then the right subtree. On the tree of seven keys:

```text
inorder(50) = inorder(30)    50    inorder(70)
            = [20 30 40]     50    [60 70 80]
```

**Why it is always sorted.** At any node, the left keys are printed before it and are smaller. The right keys are printed after it and are larger. Each side is sorted for the same reason.

**The other direction is also true.** If the inorder list is strictly increasing, then at every node the keys printed before it (its left subtree) are smaller, and those printed after it (its right subtree) are larger. That is the BST rule.

So many BST problems are problems on a sorted list. You need not store it: remember the **previous** key.

## 3. Search, minimum, maximum and insert

**Search** repeats one step: stop if the key matches, go left if the target is smaller, otherwise go right. If you fall off the tree, the key is not there.

```text
search 65:  50 (go right)  ->  70 (go left)  ->  60 (go right)  ->  empty: not found
```

**Minimum:** go left until there is no left child. From 50: 30, then 20. **Maximum:** the same to the right: 80.

**Insert** is a failed search. Hang the new key where the search ended: that place agrees with every comparison made. So it becomes a leaf, and no node moves.

## 4. Floor, ceiling, successor and predecessor

All four ask for the nearest key on one side of `x`.

| Name | Meaning | With keys 20 30 40 50 60 70 80 |
|---|---|---|
| **Floor** of x | Largest key `<= x` | floor(65) = 60, floor(60) = 60 |
| **Ceiling** of x | Smallest key `>= x` | ceil(65) = 70, ceil(90) = none |
| **Predecessor** of x | Largest key `< x` | predecessor(50) = 40 |
| **Successor** of x | Smallest key `> x` | successor(40) = 50 |

One walk solves all four. Here is floor(65):

| Node | Is it `<= 65`? | Best so far | Move, and why |
|---|---|---|---|
| 50 | yes | 50 | right: a better answer must be larger |
| 70 | no | 50 | left: 70 and its right side are all too big |
| 60 | yes | 60 | right: look for something larger |
| empty | | **60** | stop |

**Why the last candidate is the answer.** Each time you go right, you save the node. Its left subtree holds only smaller keys, so it cannot beat the saved node. Each time you go left, the node and its right subtree are all too big. So nothing better is ever thrown away.

Ceiling and successor are the mirror image: save the node when it is large enough, then go left.

Seen from the node of `x`, the successor is the minimum of its right subtree. With no right child, it is the lowest ancestor where the path down turned left (if any). The walk covers both.

## 5. Range query

List all keys in `[35, 65]`, in sorted order. Do an inorder walk, but skip any side that cannot hold such a key.

```text
          50            50 is in range: visit both sides
        /    \
      30      70        30 < 35: do not go left.   70 > 65: do not go right.
     /  \    /  \
   20    40 60    80    40 and 60 are in range.    20 and 80 are never visited.

output: 40 50 60
```

Go **left** only if `node > low`, and **right** only if `node < high`. The cost is **O(h + k)** for `k` keys reported, because every visited node outside the range lies on the search path of `low` or of `high`.

## 6. Delete: the three cases

What happens depends on how many children the node has.

**Case 1: a leaf.** Remove it. Delete 20:

```text
          50                       50
        /    \                   /    \
      30      70       ->      30      70
     /  \    /  \                \    /  \
   20    40 60    80              40 60    80
```

**Case 2: one child.** The child, with everything below it, takes the node's place. This is safe because all those keys were already inside the range of that place. Delete 30:

```text
        50                       50
      /    \                   /    \
    30      70       ->      40      70
      \    /  \                     /  \
       40 60    80                60    80
```

**Case 3: two children.** Two subtrees cannot hang from one parent link. So keep the node and change its key. The new key must be larger than the whole left side and smaller than the rest of the right side. The **successor** (smallest key on the right) is exactly that. Copy it up, then remove its old node. That node has no left child, so this is case 1 or 2.

Delete 50, in a tree where 60 has a right child 65:

```text
        50                       60   <- copied up
      /    \                   /    \
    40      70       ->      40      70
           /  \                     /  \
         60    80                 65    80   <- 65 took the old place of 60
           \
            65
```

The **predecessor** works just as well.

## 7. Duplicates

When keys repeat, pick one policy and say it out loud.

| Policy | How | Trade-off |
|---|---|---|
| Reject | Insert does nothing if the key exists | This is a set, like `std::set`. |
| **Count in the node** | Insert does `count++` | Best for a multiset. The tree gets no taller. |
| Send to one side | Equal keys always go, say, right | Equal keys form a chain. Rotations in a balanced tree can move a copy to the other side. |

Some problems, such as [P5](#p5-find-mode-in-binary-search-tree-leetcode-501-easy), allow copies on **both** sides.

## 8. A complete BST class

This class is a multiset with a `count` in each node. `erase` removes one copy.

A **link** is the pointer variable that holds a node: either `root_`, or some node's `left` or `right`. `findLink` returns the **address** of that variable (type `Node**`). Writing to `*link` rewires the tree, and the root needs no special case.

The state after each operation in `main`, shown in **preorder** (node, left, right). For distinct keys, a BST's preorder fixes its shape.

```text
operation                    result           preorder afterwards
insert 50 30 70 20 40 60 80                   50 30 20 40 70 60 80
min, max, height             20, 80, 2        unchanged
floor 65, ceiling 65         60, 70           unchanged
floor 10, ceiling 90         none, none       unchanged
predecessor 50, successor 40 40, 50           unchanged
range 35..65                 40 50 60         unchanged
insert 60 (a second copy)    count(60) = 2    same shape
erase 60 (one copy)          count(60) = 1    same shape
erase 20   (leaf)            true             50 30 40 70 60 80
erase 30   (one child)       true             50 40 70 60 80
insert 65                                     50 40 70 60 65 80
erase 50   (two children)    true             60 40 70 65 80
erase 99   (not there)       false            unchanged
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class BST {
    struct Node {
        int key;
        int count = 1;  // copies of this key
        Node* left = nullptr;
        Node* right = nullptr;
        explicit Node(int k) : key(k) {}
    };
    Node* root_ = nullptr;
    int size_ = 0;  // counts every copy

    // Returns the link that holds key, or the empty link where key would go.
    Node** findLink(int key) {
        Node** link = &root_;
        while (*link && (*link)->key != key) link = key < (*link)->key ? &(*link)->left : &(*link)->right;
        return link;
    }

    // Largest key below x (or equal to x, if allowed).
    optional<int> below(int x, bool orEqual) const {
        optional<int> best;
        for (const Node* node = root_; node;) {
            if (node->key < x || (orEqual && node->key == x)) { best = node->key; node = node->right; }
            else node = node->left;
        }
        return best;
    }
    // Smallest key above x (or equal to x, if allowed).
    optional<int> above(int x, bool orEqual) const {
        optional<int> best;
        for (const Node* node = root_; node;) {
            if (node->key > x || (orEqual && node->key == x)) { best = node->key; node = node->left; }
            else node = node->right;
        }
        return best;
    }

    static void collect(const Node* node, int low, int high, vector<int>& out) {
        if (!node) return;
        if (node->key > low) collect(node->left, low, high, out);
        if (node->key >= low && node->key <= high) out.insert(out.end(), node->count, node->key);
        if (node->key < high) collect(node->right, low, high, out);
    }
    static void walkPreorder(const Node* node, vector<int>& out) {
        if (!node) return;
        out.push_back(node->key);
        walkPreorder(node->left, out);
        walkPreorder(node->right, out);
    }
    static int heightOf(const Node* node) {
        return node ? 1 + max(heightOf(node->left), heightOf(node->right)) : -1;
    }
    static bool fits(const Node* node, long long low, long long high) {
        if (!node) return true;
        if (node->key <= low || node->key >= high || node->count < 1) return false;
        return fits(node->left, low, node->key) && fits(node->right, node->key, high);
    }

public:
    BST() = default;
    BST(const BST&) = delete;  // two objects must never free the same nodes
    BST& operator=(const BST&) = delete;

    ~BST() {
        vector<Node*> waiting{root_};  // our own stack: a chain can be too deep for recursion
        while (!waiting.empty()) {
            Node* node = waiting.back();
            waiting.pop_back();
            if (!node) continue;
            waiting.push_back(node->left);
            waiting.push_back(node->right);
            delete node;
        }
    }

    void insert(int key) {
        Node** link = findLink(key);
        if (*link) (*link)->count++;
        else *link = new Node(key);
        size_++;
    }

    bool erase(int key) {
        Node** link = findLink(key);
        Node* node = *link;
        if (!node) return false;
        size_--;
        if (--node->count > 0) return true;  // other copies keep the node alive
        if (node->left && node->right) {     // case 3
            Node** next = &node->right;
            while ((*next)->left) next = &(*next)->left;  // the successor
            node->key = (*next)->key;
            node->count = (*next)->count;  // all copies of the successor move up
            link = next;
            node = *next;
        }
        *link = node->left ? node->left : node->right;  // cases 1 and 2: at most one child
        delete node;
        return true;
    }

    int count(int key) const {
        const Node* node = root_;
        while (node && node->key != key) node = key < node->key ? node->left : node->right;
        return node ? node->count : 0;
    }
    bool contains(int key) const { return count(key) > 0; }
    int size() const { return size_; }
    bool empty() const { return size_ == 0; }

    optional<int> minKey() const { return above(INT_MIN, true); }
    optional<int> maxKey() const { return below(INT_MAX, true); }
    optional<int> floorKey(int x) const { return below(x, true); }
    optional<int> predecessor(int x) const { return below(x, false); }
    optional<int> ceilKey(int x) const { return above(x, true); }
    optional<int> successor(int x) const { return above(x, false); }

    vector<int> range(int low, int high) const { vector<int> out; collect(root_, low, high, out); return out; }
    vector<int> inorder() const { return range(INT_MIN, INT_MAX); }
    vector<int> preorder() const { vector<int> out; walkPreorder(root_, out); return out; }
    int height() const { return heightOf(root_); }
    bool isValid() const { return fits(root_, LLONG_MIN, LLONG_MAX) && (int)inorder().size() == size_; }
};

int main() {
    using V = vector<int>;
    BST tree;
    assert(tree.empty() && tree.height() == -1 && !tree.minKey() && !tree.floorKey(5) && !tree.erase(5));
    for (int key : {50, 30, 70, 20, 40, 60, 80}) tree.insert(key);
    assert((tree.preorder() == V{50, 30, 20, 40, 70, 60, 80}));
    assert(tree.minKey() == 20 && tree.maxKey() == 80 && tree.height() == 2);
    assert(tree.floorKey(65) == 60 && tree.ceilKey(65) == 70 && tree.floorKey(60) == 60);
    assert(!tree.floorKey(10) && !tree.ceilKey(90));
    assert(tree.predecessor(50) == 40 && tree.successor(40) == 50);
    assert((tree.range(35, 65) == V{40, 50, 60}));

    tree.insert(60);
    assert(tree.count(60) == 2 && tree.size() == 8);
    assert((tree.inorder() == V{20, 30, 40, 50, 60, 60, 70, 80}));
    assert(tree.erase(60) && tree.count(60) == 1);

    assert(tree.erase(20) && (tree.preorder() == V{50, 30, 40, 70, 60, 80}));
    assert(tree.erase(30) && (tree.preorder() == V{50, 40, 70, 60, 80}));
    tree.insert(65);
    assert((tree.preorder() == V{50, 40, 70, 60, 65, 80}));
    assert(tree.erase(50) && (tree.preorder() == V{60, 40, 70, 65, 80}));
    assert(!tree.erase(99) && tree.size() == 5 && tree.isValid());
    for (int key : {60, 40, 70, 65, 80}) assert(tree.erase(key));
    assert(tree.empty() && tree.preorder().empty());

    // Random test against std::multiset, with a small key range so that duplicates are common.
    mt19937 rng(7);
    BST random;
    multiset<int> model;
    for (int step = 0; step < 3000; step++) {
        int x = (int)(rng() % 60);
        if (rng() % 2) { random.insert(x); model.insert(x); }
        else {
            auto found = model.find(x);
            assert(random.erase(x) == (found != model.end()));
            if (found != model.end()) model.erase(found);  // one copy only
        }
        assert(random.isValid() && random.inorder() == V(model.begin(), model.end()));
        int y = (int)(rng() % 62) - 1;
        auto atLeast = model.lower_bound(y), more = model.upper_bound(y);
        assert(random.count(y) == (int)model.count(y));
        assert(random.ceilKey(y) == (atLeast == model.end() ? nullopt : optional<int>(*atLeast)));
        assert(random.successor(y) == (more == model.end() ? nullopt : optional<int>(*more)));
        assert(random.predecessor(y) == (atLeast == model.begin() ? nullopt : optional<int>(*prev(atLeast))));
        assert(random.floorKey(y) == (more == model.begin() ? nullopt : optional<int>(*prev(more))));
        assert(random.range(y, y + 10) == V(atLeast, model.upper_bound(y + 10)));
    }
    cout << "All tests passed\n";
}
```

**Cost:** insert, erase, count and the six nearest-key queries (min to successor) follow one path: O(h). `range` is O(h + k). `inorder`, `preorder`, `height`, `isValid` and the destructor touch every node: O(n). One-path loops use O(1) extra space. Full walks use an O(h) stack. `inorder`, `preorder` and `isValid` also build O(n) lists.

## 9. When the tree becomes a chain

Insert 10, 20, 30, 40, in that order:

```text
10
  \
   20
     \
      30
        \
         40        height 3 = n - 1
```

Every new key is the largest so far, so it goes right. The tree is now a linked list. The seven keys of section 1 give height 2 when the middle keys are inserted first, and height 6 in sorted order.

- Building a chain from `n` sorted keys costs 0 + 1 + ... + (n - 1) comparisons: **O(n^2)**.
- Keys in random order give height O(log n) on average. Do not count on it: growing IDs and timestamps arrive sorted.
- If all keys are known in advance, sort them and build from the middle ([Tree construction and serialization](05-tree-construction-and-serialization.md)).
- If keys keep arriving, use a self-repairing tree: [AVL](07-avl-tree.md), [red-black](08-red-black-tree.md), or `std::set` and `std::map` in C++.

So always say "O(h)" first. Then add: "O(log n) if the tree is balanced, O(n) in the worst case."

## 10. Solved problems

### P1. Search in a Binary Search Tree ([LeetCode 700](https://leetcode.com/problems/search-in-a-binary-search-tree/), Easy)

**Problem:** Given the root of a BST and a value, return the node that holds the value. Return null if no node holds it.

**Example:** `root = [4,2,7,1,3]`, `val = 2` returns node 2, which has the children 1 and 3. With `val = 5` the answer is null.

```text
      4
     / \
    2   7
   / \
  1   3
```

**Pattern:** BST property

**How to recognize it:** "Binary search tree" plus "find a value". One comparison tells you which side cannot hold it.

**Brute force:** Visit every node: O(n) time.

**Key idea:** At each node, either you are done, or exactly one side can still hold the value. So you follow one path and need no recursion.

**Dry run:** `val = 2`, then `val = 5`.

| Search for | Node | Comparison | Move |
|---|---|---|---|
| 2 | 4 | 2 < 4 | left |
| 2 | 2 | equal | return this node |
| 5 | 4 | 5 > 4 | right |
| 5 | 7 | 5 < 7 | left |
| 5 | null | fell off the tree | return null |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) : val(v), left(l), right(r) {}
};

class Solution {
public:
    TreeNode* searchBST(TreeNode* root, int val) {
        while (root != nullptr && root->val != val) {
            root = val < root->val ? root->left : root->right;  // the other side cannot hold val
        }
        return root;
    }
};

int main() {
    Solution solution;
    TreeNode n1(1), n3(3), n7(7), n2(2, &n1, &n3), n4(4, &n2, &n7);
    assert(solution.searchBST(&n4, 2) == &n2);
    assert(solution.searchBST(&n4, 5) == nullptr);  // not in the tree
    assert(solution.searchBST(&n4, 3) == &n3);
    assert(solution.searchBST(nullptr, 1) == nullptr);
    cout << "All tests passed\n";
}
```

**Complexity:** O(h) time, one node per level. O(1) extra space.

### P2. Insert into a Binary Search Tree ([LeetCode 701](https://leetcode.com/problems/insert-into-a-binary-search-tree/), Medium)

**Problem:** Add a value that is not yet in the BST, and return the root. Any valid BST that results is accepted.

**Example:** inserting 5 into `[4,2,7,1,3]` can give `[4,2,7,1,3,5]`: 5 becomes the left child of 7.

**Pattern:** BST property

**How to recognize it:** "Insert and keep it a BST." Nobody asks for balance, so add a leaf where a search for the value ends.

**Key idea:** Let the recursive function **return the root of the subtree after the change**. The parent stores that result in its child pointer. An empty subtree returns the new node.

**Dry run:** insert 5. At node 4, go right: `4.right = insert(node 7, 5)`. At node 7, go left: `7.left = insert(null, 5)`, which returns the new node 5.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v) : val(v), left(nullptr), right(nullptr) {}
};

class Solution {
public:
    TreeNode* insertIntoBST(TreeNode* root, int val) {
        if (root == nullptr) return new TreeNode(val);
        if (val < root->val) root->left = insertIntoBST(root->left, val);
        else root->right = insertIntoBST(root->right, val);
        return root;
    }
};

int main() {
    Solution solution;
    TreeNode* root = nullptr;
    for (int value : {4, 2, 7, 1, 3}) root = solution.insertIntoBST(root, value);  // starts empty
    root = solution.insertIntoBST(root, 5);
    assert(root->val == 4 && root->right->left->val == 5);
    root = solution.insertIntoBST(root, -10);  // a new minimum
    assert(root->left->left->left->val == -10);
    cout << "All tests passed\n";
}
```

**Complexity:** O(h) time. O(h) space for the recursion stack.

### P3. Range Sum of BST ([LeetCode 938](https://leetcode.com/problems/range-sum-of-bst/), Easy)

**Problem:** Return the sum of all values in a BST that lie in the range `[low, high]`, both ends included. All values are different.

**Example:** `root = [10,5,15,3,7,null,18]`, `low = 7`, `high = 15` gives `32`, from 7 + 10 + 15.

```text
      10
     /  \
    5    15
   / \     \
  3   7     18
```

**Pattern:** BST property, Tree DFS

**How to recognize it:** "All values in a range" in a BST. A whole side can often be skipped.

**Brute force:** Test every node. Always O(n).

**Key idea:** If the node is not above `low`, everything on its left is too small. If it is not below `high`, everything on its right is too large.

**Dry run:** range `[7, 15]`.

| Node | In range? | Go left? (node > 7) | Go right? (node < 15) | Sum |
|---|---|---|---|---|
| 10 | yes | yes | yes | 10 |
| 5 | no | no, so 3 is skipped | yes | 10 |
| 7 | yes | no | yes (empty) | 17 |
| 15 | yes | yes (empty) | no, so 18 is skipped | 32 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) : val(v), left(l), right(r) {}
};

class Solution {
public:
    // With LeetCode's limits (at most 20,000 different values up to 100,000), the sum fits in int.
    int rangeSumBST(TreeNode* root, int low, int high) {
        if (root == nullptr) return 0;
        int sum = (root->val >= low && root->val <= high) ? root->val : 0;
        if (root->val > low) sum += rangeSumBST(root->left, low, high);    // smaller values may fit
        if (root->val < high) sum += rangeSumBST(root->right, low, high);  // larger values may fit
        return sum;
    }
};

int main() {
    Solution solution;
    TreeNode n3(3), n7(7), n18(18), n5(5, &n3, &n7), n15(15, nullptr, &n18), n10(10, &n5, &n15);
    assert(solution.rangeSumBST(&n10, 7, 15) == 32);
    assert(solution.rangeSumBST(&n10, 8, 9) == 0);    // the range falls between two values
    assert(solution.rangeSumBST(&n10, 1, 100) == 58);
    cout << "All tests passed\n";
}
```

**Complexity:** O(h + k) time for `k` values in the range (section 5). O(h) stack space.

### P4. Minimum Absolute Difference in BST ([LeetCode 530](https://leetcode.com/problems/minimum-absolute-difference-in-bst/), Easy)

**Problem:** Return the smallest difference between the values of any two nodes. The BST has at least two nodes, and no value is negative.

**Example:** `root = [4,2,6,1,3]` gives `1`, for example 2 - 1.

**Pattern:** BST property

**How to recognize it:** "Closest two values" in a BST. Close values are neighbors in sorted order, and inorder gives sorted order for free.

**Brute force:** Every pair: O(n^2) time.

**Key idea:** In a sorted list `a < b < c`, the gap from `a` to `c` is larger than the gap from `a` to `b`. So only neighbors matter. Walk inorder and remember the previous value. Neighbors in sorted order are often **not** parent and child.

**Dry run:** the tree of P1, with 6 in place of 7.

| Visited | Previous | Difference | Best |
|---|---|---|---|
| 1 | none | | |
| 2 | 1 | 1 | 1 |
| 3 | 2 | 1 | 1 |
| 4 | 3 | 1 | 1 |
| 6 | 4 | 2 | 1 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) : val(v), left(l), right(r) {}
};

class Solution {
    void walk(TreeNode* node, int& previous, int& best) {
        if (node == nullptr) return;
        walk(node->left, previous, best);
        if (previous >= 0) best = min(best, node->val - previous);  // -1 means "no previous yet"
        previous = node->val;
        walk(node->right, previous, best);
    }
public:
    int getMinimumDifference(TreeNode* root) {
        int previous = -1, best = INT_MAX;
        walk(root, previous, best);
        return best;
    }
};

int main() {
    Solution solution;
    TreeNode n1(1), n3(3), n6(6), n2(2, &n1, &n3), n4(4, &n2, &n6);
    assert(solution.getMinimumDifference(&n4) == 1);
    TreeNode b(9), a(0, nullptr, &b);  // only two nodes, and one value is 0
    assert(solution.getMinimumDifference(&a) == 9);
    TreeNode y(49), x(10, nullptr, &y), z(90), root(50, &x, &z);
    assert(solution.getMinimumDifference(&root) == 1);  // 50 - 49, two levels apart
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, each node once. O(h) stack space.

### P5. Find Mode in Binary Search Tree ([LeetCode 501](https://leetcode.com/problems/find-mode-in-binary-search-tree/), Easy)

**Problem:** The BST may hold duplicates (left is `<=` the node, right is `>=`). Return every value that appears most often, in any order.

**Example:** `root = [1,null,2,2]` (1, its right child 2, and a left child 2 under that) gives `[2]`.

**Pattern:** BST property, Run-length grouping

**How to recognize it:** "Most frequent" in a BST. In sorted order, equal values stand together, so you count one run at a time.

**Brute force:** Count in a hash map: O(n) time on average, but O(n) extra space.

**Key idea:** During inorder, keep the length of the current run and the best length so far. A longer run **clears** the answer list. A run that ties the best **joins** it.

**Dry run:** inorder gives 1, 2, 2. The modes are `[1]`, then `[1, 2]` (a tie at length 1), then `[2]` (a run of length 2).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) : val(v), left(l), right(r) {}
};

class Solution {
    struct Run { int value = 0, length = 0, best = 0; vector<int> modes; };

    void walk(TreeNode* node, Run& run) {
        if (node == nullptr) return;
        walk(node->left, run);
        run.length = (run.length > 0 && node->val == run.value) ? run.length + 1 : 1;
        run.value = node->val;
        if (run.length > run.best) {
            run.best = run.length;
            run.modes.clear();  // every earlier value appears fewer times
        }
        if (run.length == run.best) run.modes.push_back(node->val);
        walk(node->right, run);
    }
public:
    vector<int> findMode(TreeNode* root) {
        Run run;
        walk(root, run);
        return run.modes;
    }
};

int main() {
    Solution solution;
    TreeNode low(2), high(2, &low), one(1, nullptr, &high);
    assert((solution.findMode(&one) == vector<int>{2}));
    TreeNode zero(0), l(5), r(5), mid(5, &l, &r);          // copies on both sides
    assert((solution.findMode(&zero) == vector<int>{0}));  // one node
    assert((solution.findMode(&mid) == vector<int>{5}));
    TreeNode a(1), c(3), b(2, &a, &c);                     // every value ties
    assert((solution.findMode(&b) == vector<int>{1, 2, 3}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time. O(h) stack space, plus the answer list.

**Follow-up:** "No stack at all." Walk inorder with [Morris traversal](02-tree-traversals.md).

### P6. Validate Binary Search Tree ([LeetCode 98](https://leetcode.com/problems/validate-binary-search-tree/), Medium)

**Problem:** Decide whether a binary tree is a BST with **strictly** smaller values on the left and strictly larger values on the right. Values can be any `int`.

**Example:** `root = [5,4,6,null,null,3,7]` gives `false`: 3 is in the right subtree of 5.

```text
    5
   / \
  4   6
     / \
    3   7
```

**Pattern:** BST property

**How to recognize it:** "Valid BST" is a rule about whole subtrees. A node must obey **every** ancestor, so information has to travel down.

**Brute force:** At each node, find the left maximum and the right minimum. O(n^2) time for a chain.

**Key idea:** Give every node an open range `(low, high)`. The root has no limits. Going left, the current value becomes the upper limit. Going right, it becomes the lower limit. So the range carries the limits of **all** ancestors at once.

**Dry run:**

| Node | Allowed range | Inside? |
|---|---|---|
| 5 | (-inf, +inf) | yes |
| 4 | (-inf, 5) | yes |
| 6 | (5, +inf) | yes |
| 3 | (5, 6) | **no**, because 3 is not above 5 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) : val(v), left(l), right(r) {}
};

class Solution {
    bool fits(TreeNode* node, long long low, long long high) {
        if (node == nullptr) return true;
        if (node->val <= low || node->val >= high) return false;
        return fits(node->left, low, node->val) && fits(node->right, node->val, high);
    }
public:
    bool isValidBST(TreeNode* root) {
        return fits(root, LLONG_MIN, LLONG_MAX);  // long long: a node may hold INT_MIN or INT_MAX
    }
};

int main() {
    Solution solution;
    TreeNode n3(3), n7(7), n4(4), n6(6, &n3, &n7), n5(5, &n4, &n6);
    assert(!solution.isValidBST(&n5));  // every parent and child pair looks fine
    TreeNode a(1), c(3), b(2, &a, &c);
    assert(solution.isValidBST(&b));
    TreeNode smallest(INT_MIN), largest(INT_MAX, &smallest);
    assert(solution.isValidBST(&largest));
    TreeNode twin(1), top(1, &twin);
    assert(!solution.isValidBST(&top));  // equal values are not allowed
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, each node once. O(h) stack space.

### P7. Kth Smallest Element in a BST ([LeetCode 230](https://leetcode.com/problems/kth-smallest-element-in-a-bst/), Medium)

**Problem:** Return the k-th smallest value in a BST, counting from 1. `k` is between 1 and the number of nodes.

**Example:** `root = [5,3,6,2,4,null,null,1]`, `k = 3` gives `3`.

```text
        5
       / \
      3   6
     / \
    2   4
   /
  1
```

**Pattern:** BST property, Stack simulation

**How to recognize it:** "k-th smallest" in a BST. Inorder produces values from small to large, so stop at number k.

**Brute force:** Collect the whole inorder list and read item `k`. O(n) time and space.

**Key idea:** Run inorder with your own stack. A loop can stop at once, with a plain `return`.

**Dry run:** `k = 3`.

| Pushed while going left | Popped | k after | Stack (top on the right) |
|---|---|---|---|
| 5, 3, 2, 1 | 1 | 2 | `5 3 2` |
| nothing | 2 | 1 | `5 3` |
| nothing | 3 | 0, answer 3 | `5` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) : val(v), left(l), right(r) {}
};

class Solution {
public:
    int kthSmallest(TreeNode* root, int k) {
        stack<TreeNode*> waiting;  // nodes whose left side is being walked
        TreeNode* cur = root;
        while (cur || !waiting.empty()) {
            while (cur) {
                waiting.push(cur);
                cur = cur->left;
            }
            cur = waiting.top();
            waiting.pop();
            if (--k == 0) return cur->val;
            cur = cur->right;
        }
        return -1;  // not reached when 1 <= k <= number of nodes
    }
};

int main() {
    Solution solution;
    TreeNode n1(1), n4(4), n6(6), n2(2, &n1), n3(3, &n2, &n4), n5(5, &n3, &n6);
    assert(solution.kthSmallest(&n5, 3) == 3);
    assert(solution.kthSmallest(&n5, 1) == 1 && solution.kthSmallest(&n5, 6) == 6);  // both ends
    assert(solution.kthSmallest(&n5, 5) == 5);  // the root, after the whole left side
    cout << "All tests passed\n";
}
```

**Complexity:** O(h + k) time: each pushed node is one of the `k` popped, or still on the stack, which holds at most `h + 1`. O(h) space.

**Follow-up:** "The tree changes often, and you ask many times." Store the size of each subtree. Let `s` be the size of the left subtree. If `k <= s`, go left. If `k == s + 1`, this node is the answer. Otherwise go right with `k - s - 1`. That is O(h) per query. Insert and delete must keep the sizes correct.

### P8. Convert BST to Greater Tree ([LeetCode 538](https://leetcode.com/problems/convert-bst-to-greater-tree/), Medium)

**Problem:** Replace every value in a BST (all different) with its own value plus the sum of all larger values.

**Example:** `[4,1,6,null,null,5,7]` becomes `[22,23,13,null,null,18,7]`.

```text
    4                  22
   / \                /  \
  1   6      ->     23    13
     / \                 /  \
    5   7              18    7
```

**Pattern:** BST property, Tree DFS

**How to recognize it:** "Sum of all greater keys." In sorted order that is a running total from the **large** end.

**Brute force:** Add up the larger values separately for each node. O(n^2) time.

**Key idea:** **Reverse inorder** (right, node, left) visits values from largest to smallest. Keep one running sum.

**Dry run:** visits 7, 6, 5, 4, 1 give the new values 7, 13, 18, 22, 23.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) : val(v), left(l), right(r) {}
};

class Solution {
    void walk(TreeNode* node, int& sum) {
        if (node == nullptr) return;
        walk(node->right, sum);  // all larger values first
        sum += node->val;
        node->val = sum;
        walk(node->left, sum);
    }
public:
    TreeNode* convertBST(TreeNode* root) {
        int sum = 0;  // fits in int under LeetCode's limits: 10,000 values, each at most 10,000 in size
        walk(root, sum);
        return root;
    }
};

int main() {
    Solution solution;
    TreeNode n1(1), n5(5), n7(7), n6(6, &n5, &n7), n4(4, &n1, &n6);
    solution.convertBST(&n4);
    assert(n4.val == 22 && n1.val == 23 && n6.val == 13 && n5.val == 18 && n7.val == 7);
    assert(solution.convertBST(nullptr) == nullptr);
    TreeNode a(-3), c(-1), b(-2, &a, &c);  // negative values: the sums go down
    solution.convertBST(&b);
    assert(c.val == -1 && b.val == -3 && a.val == -6);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, each node once. O(h) stack space.

### P9. Lowest Common Ancestor of a Binary Search Tree ([LeetCode 235](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/), Medium)

**Problem:** Given two different nodes `p` and `q` of a BST with unique values, return the deepest node that has both in its subtree. A node belongs to its own subtree.

**Example:** in `[6,2,8,0,4,7,9]`, the answer for 0 and 4 is `2`, and for 2 and 8 it is `6`.

```text
        6
      /   \
     2     8
    / \   / \
   0   4 7   9
```

**Pattern:** BST property, Lowest common ancestor

**How to recognize it:** "Lowest common ancestor" **and** "binary search tree". The values say where both targets are, so you do not search.

**Brute force:** The [plain binary tree method](03-tree-dfs-problems.md). O(n) time.

**Key idea:** If both targets are smaller than the node, the answer is on the left. If both are larger, it is on the right. Otherwise they split here, or the node is one of them. Then no child holds both, so this node is the answer.

**Dry run:** `p = 0`, `q = 4`. At 6 both are smaller: go left. At 2, 0 is smaller and 4 is larger: answer 2.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) : val(v), left(l), right(r) {}
};

class Solution {
public:
    TreeNode* lowestCommonAncestor(TreeNode* root, TreeNode* p, TreeNode* q) {
        while (root) {
            if (p->val < root->val && q->val < root->val) root = root->left;
            else if (p->val > root->val && q->val > root->val) root = root->right;
            else return root;  // the paths to p and q separate here
        }
        return nullptr;  // not reached when p and q are in the tree
    }
};

int main() {
    Solution solution;
    TreeNode n0(0), n4(4), n7(7), n9(9), n2(2, &n0, &n4), n8(8, &n7, &n9), n6(6, &n2, &n8);
    assert(solution.lowestCommonAncestor(&n6, &n0, &n4) == &n2);
    assert(solution.lowestCommonAncestor(&n6, &n2, &n8) == &n6);
    assert(solution.lowestCommonAncestor(&n6, &n2, &n4) == &n2);  // p is above q
    cout << "All tests passed\n";
}
```

**Complexity:** O(h) time and O(1) extra space.

### P10. Delete Node in a BST ([LeetCode 450](https://leetcode.com/problems/delete-node-in-a-bst/), Medium)

**Problem:** Remove the node with value `key`, if it exists, from a BST with unique values. Return the root.

**Example:** deleting 3 from `[5,3,6,2,4,null,7]` can give `[5,4,6,2,null,null,7]`: 4 moves into the place of 3.

**Pattern:** BST property, Recursion

**How to recognize it:** "Delete from a BST and keep it a BST." The root itself may go, so the function must return the new root.

**Brute force:** Rebuild without the key: O(n) or more.

**Key idea:** The three cases of section 6, in the "return the new subtree root" shape of P2.

**Dry run:** `delete(node 5, key 3)` goes left. At node 3, there are two children. Copy the successor 4 into the node, then call `delete(right child, key 4)`. That child is a leaf: it is freed.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) : val(v), left(l), right(r) {}
};

class Solution {
public:
    TreeNode* deleteNode(TreeNode* root, int key) {
        if (root == nullptr) return nullptr;  // the key is not there
        if (key < root->val) root->left = deleteNode(root->left, key);
        else if (key > root->val) root->right = deleteNode(root->right, key);
        else if (!root->left || !root->right) {
            TreeNode* child = root->left ? root->left : root->right;  // may be null
            delete root;
            return child;
        } else {
            TreeNode* successor = root->right;
            while (successor->left) successor = successor->left;
            root->val = successor->val;
            root->right = deleteNode(root->right, successor->val);  // remove the old copy
        }
        return root;
    }
};

string shape(TreeNode* node) {  // preorder, as text
    if (!node) return "";
    return to_string(node->val) + shape(node->left) + shape(node->right);
}

int main() {
    Solution solution;
    TreeNode* root = new TreeNode(5, new TreeNode(3, new TreeNode(2), new TreeNode(4)),
                                  new TreeNode(6, nullptr, new TreeNode(7)));
    root = solution.deleteNode(root, 3);
    assert(shape(root) == "54267");
    root = solution.deleteNode(root, 0);  // missing key
    assert(shape(root) == "54267");
    root = solution.deleteNode(root, 5);  // the root, with two children
    assert(shape(root) == "6427");
    assert(solution.deleteNode(nullptr, 1) == nullptr);
    cout << "All tests passed\n";
}
```

**Complexity:** O(h) time: to the key, then on to its successor. O(h) stack space.

**Follow-up:** "Move nodes, do not copy values." Unlink the successor, then put it in the place of the deleted node, with that node's two children.

### P11. Trim a Binary Search Tree ([LeetCode 669](https://leetcode.com/problems/trim-a-binary-search-tree/), Medium)

**Problem:** Remove every value outside `[low, high]` from a BST with unique values. A node that stays below another node must still be below it. Return the new root.

**Example:** `[3,0,4,null,2,null,null,1]` with `low = 1`, `high = 3` gives `[3,2,null,1]`.

```text
      3                   3
     / \                 /
    0   4       ->      2
     \                 /
      2               1
     /
    1
```

**Pattern:** BST property, Recursion

**How to recognize it:** "Remove everything outside a range" in a BST. One bad node condemns a whole side with it.

**Brute force:** Delete bad values one by one: O(n * h) time.

**Key idea:** If the node is below `low`, it and its left subtree are all too small. The trimmed result is the trimmed **right** subtree. A node above `high` is the mirror image. A node inside the range stays, with both sides trimmed.

**Dry run:** 3 is inside, so trim both sides. 0 is too small, so return trim(2), which keeps 2 and 1. 4 is too large, so return its trimmed left side, which is empty.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) : val(v), left(l), right(r) {}
};

class Solution {
public:
    TreeNode* trimBST(TreeNode* root, int low, int high) {
        if (root == nullptr) return nullptr;
        if (root->val < low) return trimBST(root->right, low, high);
        if (root->val > high) return trimBST(root->left, low, high);
        root->left = trimBST(root->left, low, high);
        root->right = trimBST(root->right, low, high);
        return root;
    }
};

int main() {
    Solution solution;
    TreeNode n1(1), n2(2, &n1), n0(0, nullptr, &n2), n4(4), n3(3, &n0, &n4);
    TreeNode* root = solution.trimBST(&n3, 1, 3);
    assert(root == &n3 && n3.left == &n2 && n3.right == nullptr && n2.left == &n1);
    assert(solution.trimBST(&n3, 1, 1) == &n1);        // the root changes
    assert(solution.trimBST(&n1, 5, 9) == nullptr);    // nothing survives
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time at worst, because no node is handled twice. O(h) stack space.

### P12. Recover Binary Search Tree ([LeetCode 99](https://leetcode.com/problems/recover-binary-search-tree/), Medium)

**Problem:** The values of exactly two nodes of a BST were swapped. Repair the tree without changing its shape.

**Example:** `[3,1,4,null,null,2]` becomes `[2,1,4,null,null,3]`.

**Pattern:** BST property

**How to recognize it:** "Two values swapped." A correct BST has a sorted inorder list, so you are looking at a sorted list with one swap.

**Brute force:** Collect the values inorder, sort them, write them back. O(n log n) time.

**Key idea:** Look for **drops**: places where a value is smaller than the one before. The first wrong node is the **earlier** value of the first drop. The second wrong node is the **later** value of the last drop.

**Dry run:** two cases.

| Inorder seen | Drops | first | second |
|---|---|---|---|
| `1 3 2 4` (the example: neighbors swapped) | (3, 2) | 3 | 2 |
| `1 4 3 2 5` (2 and 4 swapped, not neighbors) | (4, 3), (3, 2) | 4 | 2 |

**Why at most two drops.** The larger value moved earlier, so it exceeds its right neighbor. The smaller value moved later, so its left neighbor exceeds it. All other neighbors stay in order. For adjacent places the two drops are one.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) : val(v), left(l), right(r) {}
};

class Solution {
    struct Found { TreeNode *previous = nullptr, *first = nullptr, *second = nullptr; };

    void walk(TreeNode* node, Found& found) {
        if (node == nullptr) return;
        walk(node->left, found);
        if (found.previous && found.previous->val > node->val) {
            if (!found.first) found.first = found.previous;
            found.second = node;  // a second drop overwrites this
        }
        found.previous = node;
        walk(node->right, found);
    }
public:
    void recoverTree(TreeNode* root) {
        Found found;
        walk(root, found);
        swap(found.first->val, found.second->val);  // the problem promises exactly one swap
    }
};

int main() {
    Solution solution;
    TreeNode n2(2), n1(1), n4(4, &n2), n3(3, &n1, &n4);
    solution.recoverTree(&n3);
    assert(n3.val == 2 && n2.val == 3 && n1.val == 1 && n4.val == 4);
    TreeNode b(3), a(1, &b);  // only two nodes: 3 is left of 1
    solution.recoverTree(&a);
    assert(a.val == 3 && b.val == 1);
    TreeNode p(1), r(3), q(4, &p, &r), t(5), s(2, &q, &t);  // inorder 1 4 3 2 5
    solution.recoverTree(&s);
    assert(q.val == 2 && s.val == 4 && p.val == 1 && r.val == 3 && t.val == 5);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one inorder walk. O(h) stack space.

**Follow-up:** "Use O(1) extra space." Check for drops during a [Morris traversal](02-tree-traversals.md). Finish the walk, so that every temporary link is removed.

### P13. Unique Binary Search Trees ([LeetCode 96](https://leetcode.com/problems/unique-binary-search-trees/), Medium)

**Problem:** How many differently shaped BSTs hold exactly the values 1 to `n`? Here `n` is from 1 to 19.

**Example:** `n = 3` gives `5`.

```text
   1        1         2        3      3
    \        \       / \      /      /
     2        3     1   3    1      2
      \      /                \    /
       3    2                  2  1
```

**Pattern:** Counting DP

**How to recognize it:** "How many structurally different BSTs." Only a count is asked, and each choice of root leaves two smaller problems of the same kind.

**Key idea:** Choose the root. If it is the `r`-th smallest of `size` values, `r - 1` values go left and `size - r` go right. Only **how many** there are matters, not which values. Every left shape combines with every right shape, so multiply. Then add over all roots.

**Dry run:** size 0, the empty tree, counts 1.

| size | Sum over the roots (left count * right count) | Result |
|---|---|---|
| 1 | 1*1 | 1 |
| 2 | 1*1 + 1*1 | 2 |
| 3 | 1*2 + 1*1 + 2*1 | 5 |
| 4 | 1*5 + 1*2 + 2*1 + 5*1 | 14 |

These are the **Catalan numbers**. They also equal `C(2n, n) / (n + 1)`, where `C` means "choose" ([Combinatorics](../11-math-geometry-games/04-combinatorics.md)).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int numTrees(int n) {
        vector<int> count(n + 1, 0);  // the 19th Catalan number, 1767263190, still fits in int
        count[0] = 1;                 // one way to build an empty tree
        for (int size = 1; size <= n; size++) {
            for (int root = 1; root <= size; root++) {
                count[size] += count[root - 1] * count[size - root];
            }
        }
        return count[n];
    }
};

int main() {
    Solution solution;
    assert(solution.numTrees(3) == 5);
    assert(solution.numTrees(1) == 1);
    assert(solution.numTrees(19) == 1767263190);  // the largest allowed n
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time for the two loops. O(n) space.

### P14. Unique Binary Search Trees II ([LeetCode 95](https://leetcode.com/problems/unique-binary-search-trees-ii/), Medium)

**Problem:** Return all structurally different BSTs that hold the values 1 to `n`, where `n` is from 1 to 8.

**Example:** `n = 3` gives the 5 trees drawn in P13.

**Pattern:** Recursion, Tree construction

**How to recognize it:** "Return **all** trees", with a tiny limit on `n`. You must build them, not only count them.

**Brute force:** Insert all `n!` orderings, drop repeated trees: at least `n! * n` work.

**Key idea:** `build(low, high)` returns every BST on those values. For each root, pair every left tree with every right tree. An empty range returns a list with **one** item, the null tree. An empty list would make the pairing loops produce nothing.

**Dry run:** `build(1, 2)` returns two trees: root 1 with right child 2, and root 2 with left child 1.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) : val(v), left(l), right(r) {}
};

class Solution {
    vector<TreeNode*> build(int low, int high) {
        if (low > high) return {nullptr};  // one choice: the empty tree
        vector<TreeNode*> trees;
        for (int root = low; root <= high; root++) {
            vector<TreeNode*> lefts = build(low, root - 1), rights = build(root + 1, high);
            for (TreeNode* left : lefts)
                for (TreeNode* right : rights)
                    trees.push_back(new TreeNode(root, left, right));  // results share subtrees: do not free one alone
        }
        return trees;
    }
public:
    vector<TreeNode*> generateTrees(int n) { return build(1, n); }
};

string preorder(TreeNode* node) {
    if (!node) return "";
    return to_string(node->val) + preorder(node->left) + preorder(node->right);
}

int main() {
    Solution solution;
    set<string> shapes;
    for (TreeNode* tree : solution.generateTrees(3)) shapes.insert(preorder(tree));
    assert((shapes == set<string>{"123", "132", "213", "312", "321"}));
    assert(solution.generateTrees(1).size() == 1);
    assert(solution.generateTrees(8).size() == 1430);  // the largest allowed n
    cout << "All tests passed\n";
}
```

**Complexity:** `O(n * C(n))` is a safe bound for time and space, where `C(n)` is the n-th Catalan number. It grows almost as fast as 4^n.

### P15. Largest BST Subtree ([LeetCode 333](https://leetcode.com/problems/largest-bst-subtree/), Medium, Premium)

**Problem:** In a plain binary tree, find the largest number of nodes in a subtree that is a BST (strict order). A subtree includes **all** descendants of its root. Values are between -10,000 and 10,000.

**Example:** `[10,5,15,1,8,null,7]` gives `3`: the subtree of node 5.

```text
       10
      /  \
     5    15
    / \     \
   1   8     7
```

**Pattern:** Tree DP, BST property

**How to recognize it:** "Subtree that is a BST" inside a tree with no promise. Every node asks the same question about its children.

**Brute force:** Run P6 from every node. O(n^2) time.

**Key idea:** Walk **postorder** (children first). Each subtree reports four facts: is it a BST, its size, its smallest value and its largest. A node forms a BST when both sides do, the left maximum is smaller than the node, and the right minimum is larger.

**Dry run:**

| Node | Left report | Right report | BST? | Size and range | Best |
|---|---|---|---|---|---|
| 1 | empty | empty | yes | 1, [1, 1] | 1 |
| 8 | empty | empty | yes | 1, [8, 8] | 1 |
| 5 | max 1 | min 8 | yes | 3, [1, 8] | 3 |
| 7 | empty | empty | yes | 1, [7, 7] | 3 |
| 15 | empty | min 7 | no, 7 < 15 | | 3 |
| 10 | BST | broken | no | | 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) : val(v), left(l), right(r) {}
};

class Solution {
    struct Report { bool isBst; int size, smallest, largest; };

    Report walk(TreeNode* node, int& best) {
        // The empty tree's range is reversed, so it never blocks its parent.
        if (node == nullptr) return {true, 0, INT_MAX, INT_MIN};
        Report left = walk(node->left, best);
        Report right = walk(node->right, best);  // walk both sides, even if the left one failed
        if (!left.isBst || !right.isBst || left.largest >= node->val || right.smallest <= node->val) {
            return {false, 0, 0, 0};  // then no ancestor can be a BST either
        }
        int size = left.size + right.size + 1;
        best = max(best, size);
        return {true, size, min(left.smallest, node->val), max(right.largest, node->val)};
    }
public:
    int largestBSTSubtree(TreeNode* root) {
        int best = 0;
        walk(root, best);
        return best;
    }
};

int main() {
    Solution solution;
    TreeNode n1(1), n8(8), n7(7), n5(5, &n1, &n8), n15(15, nullptr, &n7), n10(10, &n5, &n15);
    assert(solution.largestBSTSubtree(&n10) == 3);
    assert(solution.largestBSTSubtree(nullptr) == 0);
    TreeNode deep(6), mid(3, nullptr, &deep), high(5, &mid);
    assert(solution.largestBSTSubtree(&high) == 2);  // 6 is fine under 3, but not left of 5
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each node does constant work. O(h) stack space.

### P16. Maximum Sum BST in Binary Tree ([LeetCode 1373](https://leetcode.com/problems/maximum-sum-bst-in-binary-tree/), Hard)

**Problem:** In a plain binary tree, find the largest sum of values of a subtree that is a BST (strict order). The empty tree, with sum 0, is allowed.

**Example:** `[1,4,3,2,4,2,5]` gives `10`, from the subtree of node 3.

```text
        1
      /   \
     4     3
    / \   / \
   2   4 2   5
```

**Pattern:** Tree DP, BST property

**How to recognize it:** "Maximum **sum**" of a "subtree that is a BST", with no order promise: P15 by sum. Values may be **negative**.

**Brute force:** Check and sum each subtree separately. O(n^2) time.

**Key idea:** Report the sum instead of the size. Take the best at **every** BST node, not only at the highest one, because adding negative parts lowers a sum. Start the best at 0.

**Dry run:** leaves 2 and 4 make the best 4. Their parent fails (4 is not above 4). Leaves 2 and 5 make it 5. Node 3 passes (2 < 3 < 5) with sum 10. The root fails.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) : val(v), left(l), right(r) {}
};

class Solution {
    // At most 40,000 values, each at most 40,000 in size: every sum fits in int.
    struct Report { bool isBst; int sum, smallest, largest; };

    Report walk(TreeNode* node, int& best) {
        if (node == nullptr) return {true, 0, INT_MAX, INT_MIN};
        Report left = walk(node->left, best);
        Report right = walk(node->right, best);
        if (!left.isBst || !right.isBst || left.largest >= node->val || right.smallest <= node->val) {
            return {false, 0, 0, 0};
        }
        int sum = left.sum + right.sum + node->val;
        best = max(best, sum);
        return {true, sum, min(left.smallest, node->val), max(right.largest, node->val)};
    }
public:
    int maxSumBST(TreeNode* root) {
        int best = 0;  // the empty BST
        walk(root, best);
        return best;
    }
};

int main() {
    Solution solution;
    TreeNode a(2), b(4), c(2), d(5), l(4, &a, &b), r(3, &c, &d), top(1, &l, &r);
    assert(solution.maxSumBST(&top) == 10);
    TreeNode x(-2), y(-5), z(-4, nullptr, &x);
    assert(solution.maxSumBST(&z) == 0 && solution.maxSumBST(&y) == 0);  // all negative
    TreeNode low(-3), five(5, &low);
    assert(solution.maxSumBST(&five) == 2);  // node 5 cannot drop its child
    TreeNode big(9), neg(-20, nullptr, &big);
    assert(solution.maxSumBST(&neg) == 9);  // the best BST is below the root
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, constant work per node. O(h) stack space.

## Common pitfalls

1. **Validating only parent and child.** It accepts the tree of P6. Pass a range down.
2. **`INT_MIN` and `INT_MAX` as starting bounds.** A node may hold those values. Use `long long`.
3. **Dropping the returned root.** `deleteNode(root->left, key);` loses a change of the child itself. Write `root->left = deleteNode(root->left, key);`.
4. **Half a two-child delete.** After copying the successor's value, remove the old successor from the **right** subtree, or the value appears twice.
5. **Skipping the wrong side.** A node below `low` rules out its **left** side only. Continue on the right.
6. **`static` variables for "previous".** They keep their value between calls, so the second test starts wrong. Pass a reference.

## Practice list

- [ ] [Two Sum IV - Input is a BST](https://leetcode.com/problems/two-sum-iv-input-is-a-bst/) (LeetCode 653, Easy): keep a set of visited values.
- [ ] [Inorder Successor in BST](https://leetcode.com/problems/inorder-successor-in-bst/) (LeetCode 285, Medium, Premium): the candidate walk of section 4.
- [ ] [Binary Search Tree Iterator](https://leetcode.com/problems/binary-search-tree-iterator/) (LeetCode 173, Medium): the stack of P7, paused between calls.
- [ ] [Construct Binary Search Tree from Preorder Traversal](https://leetcode.com/problems/construct-binary-search-tree-from-preorder-traversal/) (LeetCode 1008, Medium): read values while they fit an upper bound.
- [ ] [Balance a Binary Search Tree](https://leetcode.com/problems/balance-a-binary-search-tree/) (LeetCode 1382, Medium): inorder, then build from the middle.
- [ ] [Merge BSTs to Create Single BST](https://leetcode.com/problems/merge-bsts-to-create-single-bst/) (LeetCode 1932, Hard): start at a root value that is no leaf; validate, and use every tree.

## Interview questions

<details>
<summary><strong>Q1. If the inorder list of a binary tree is strictly increasing, is it always a BST?</strong></summary>

Yes. Inorder prints a node's whole left subtree before it and its whole right subtree after it, so an increasing list forces the BST rule. The reverse also holds.

</details>

<details>
<summary><strong>Q2. When you delete a node with two children, why use the successor?</strong></summary>

The new key must separate the two subtrees, and the smallest key on the right does. It has no left child, so removing its old node is easy. The predecessor also works.

</details>

<details>
<summary><strong>Q3. What is the worst case of a BST, and how do you avoid it?</strong></summary>

Sorted input makes a chain, so each operation costs O(n). An AVL or red-black tree repairs its shape and keeps O(log n). In C++ I would use `std::set` or `std::map`.

</details>

<details>
<summary><strong>Q4. When would you choose a hash table over a balanced BST?</strong></summary>

When I only need exact lookup, insert and delete: O(1) on average, O(n) in the worst case. I choose a balanced BST for order queries, such as the next larger key or a range, or for a worst-case O(log n) guarantee.

</details>
