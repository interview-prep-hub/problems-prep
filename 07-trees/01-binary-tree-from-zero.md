# Binary Trees From Zero

> **Level:** Beginner · **Priority:** T1 · **Time:** 180 min · **Read first:** [Recursion from zero](../06-recursion-backtracking-greedy/01-recursion-from-zero.md), [Queue from zero](../03-linked-lists-stacks-queues/07-queue-from-zero.md) · **Next:** [Tree traversals](02-tree-traversals.md)

A binary tree is a structure where each item can have up to two items under it. This chapter teaches the words, the shapes, how to store a tree in C++, and how to think recursively about it. Every other tree chapter builds on these ideas.

## Quick revision

- A **binary tree** is made of **nodes**. Each node holds a value and has at most two **children**: `left` and `right`.
- The **root** is the top node and has no parent. A **leaf** has no children. An **internal node** has at least one child.
- **Depth** of a node: edges from the root down to it. **Height** of a node: edges on the longest way down to a leaf.
- In this chapter a leaf has height 0 and an empty tree has height -1. If a problem counts **nodes** instead of edges, the number is one bigger.
- Level `L` (root is level 0) holds at most `2^L` nodes. A tree of height `h` holds at most `2^(h+1) - 1` nodes.
- With `n` nodes, the height is at least `floor(log2 n)` and at most `n - 1`.
- A non-empty tree with `n` nodes has `n - 1` edges and `n + 1` null child pointers. Leaves = nodes with two children, plus 1.
- **Full:** 0 or 2 children everywhere. **Perfect:** full, and all leaves at one depth. **Complete:** all levels filled, except that the last may be filled only from the left.
- **Balanced:** at every node, the two subtree heights differ by at most 1. **Degenerate:** every internal node has one child.
- **Array form:** children of index `i` are `2i + 1` and `2i + 2`. The parent is `(i - 1) / 2`. It suits complete trees.
- A **level-order list** such as `[1,null,2,3]` skips the children of missing nodes. Build it with a queue, not with the `2i + 1` formula.
- **Recursion recipe:** say what the function returns, answer the empty tree, ask both children, combine.
- Size is `1 + L + R`. Height is `1 + max(L, R)`. For leaf counting, a leaf returns 1.
- Visiting every node is O(n) time. Recursion uses O(h) stack space, where `h` is the height.
- In a complete tree, if the leftmost and rightmost paths have equal length, the tree is perfect. This counts nodes in O(log^2 n).

## How to recognize it

Ask these questions about the data in a problem.

1. Is there one starting item, and does every other item have exactly one parent, with no cycles? Then it is a **tree**.
2. Does each item have at most two children? Then it is a **binary tree**.
3. Is the question about the shape or the contents, such as a count, a depth, a path or a level? Then you must walk the tree.
4. Can the answer for a node be built from the answers of its two subtrees? Then write a recursive function.

If a function signature takes `TreeNode* root`, questions 1 and 2 are already answered.

### What a binary tree is good for

| You need | Does a plain binary tree help? |
|---|---|
| To store a hierarchy, such as a math expression or a yes or no decision flow | Yes. This is its natural job. |
| To find a value quickly | No. Nothing tells you which side to take, so a search is O(n). Use a [hash table](../02-arrays-strings-hashing/03-hash-tables-from-zero.md) or a [balanced search tree](07-avl-tree.md). |
| To delete a value quickly | No. You must find it first, and that is O(n). |
| A base for a faster structure | Yes. Search trees and heaps are binary trees with an extra rule. |

### Signal table

| Words in the problem | What they tell you |
|---|---|
| "given the root of a binary tree" | Nodes with pointers. Start by thinking about recursion. |
| "leaf" | A node where **both** child pointers are null |
| "number of nodes", "sum of all values" | Add the answers from both sides |
| "depth", "height", "longest way down" | Take the larger answer from both sides, then add 1 |
| "root-to-leaf path" | Walk down and carry information with you |
| "level by level", "row", "closest to the root" | A queue, visiting level by level ([Tree BFS problems](04-tree-bfs-problems.md)) |
| "complete binary tree" | The shape is known. Index formulas work, and you may skip whole subtrees |
| "perfect binary tree" | The node count follows from the height: `2^(h+1) - 1` |
| "full binary tree" | A node that is not a leaf has both children |
| "node i has children 2i and 2i + 1" | Array form. Do the math on indexes and build no nodes |
| "given as `[1,null,2,3]`" | A level-order list, which is how test inputs are written |

### Which tool for a tree question

```mermaid
flowchart TD
    A["A binary tree question"] --> B{"Is the tree promised to be<br/>complete or perfect?"}
    B -- yes --> C["Use the shape: index math,<br/>or skip whole subtrees"]
    B -- no --> D{"Is it about levels<br/>or rows?"}
    D -- yes --> E["Visit level by level with a queue"]
    D -- no --> F{"Is it a binary<br/>search tree?"}
    F -- yes --> G["Use the order rule<br/>to choose a side"]
    F -- no --> H["Recurse: combine the answers<br/>of left and right"]
```

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "binary **search** tree" | [Binary search trees](06-bst-from-zero.md) | There is an order rule, so you can often ignore one side. |
| "repeatedly take the smallest or largest" | [Heaps](11-heap-from-zero.md) | A heap is a binary tree with an order rule that keeps the best item on top. |
| "words that share a prefix" | [Trie](13-trie.md) | A node needs one child per letter, not two. |
| A node may have any number of children | [N-ary and general trees](14-n-ary-trees.md) | `left` and `right` are not enough. |
| A list of edges, with cycles or several parents possible | [Graphs from zero](../08-graphs/01-graph-from-zero.md) | It may not be a tree at all. You need a visited set. |
| Many sum or maximum queries on an array that changes | [Segment tree](../12-advanced-data-structures/01-segment-tree.md) | The tree is a helper that you build over the array. |

## 1. The idea in plain English

Think of folders on a computer. One folder is at the top. Folders sit inside it, and more folders sit inside those. Every folder except the top one is inside exactly one folder. That shape is a **tree**.

A **binary tree** adds one limit: each item has at most two items directly under it. One is called the **left** child and the other the **right** child. Here is a small one:

```text
        8
      /   \
     3     5
    / \     \
   1   7     2
```

Each item (here, just a number) is a **node**. The lines are **edges**. Computer trees are drawn upside down, with the root at the top.

Left and right are different. The node `5` above has only a right child. If `2` moved to the left side, it would be a different binary tree.

### Why trees

- **Hierarchies.** `(2 + 3) * 4` is a tree: `*` on top, `+` and `4` under it.
- **Fast search.** A tree that keeps values in order, and stays short, finds a value in O(log n) steps.

### A first example

How many nodes are in the tree above? Do not count them one by one from the top. Ask each side instead:

- The part under `3` (including `3`) has 3 nodes: `3`, `1`, `7`.
- The part under `5` (including `5`) has 2 nodes: `5`, `2`.
- The total is those two answers plus the node `8` itself: `3 + 2 + 1 = 6`.

Each part is a smaller binary tree, so you can ask it the same question. That is the whole idea of recursion on trees.

## 2. The words

All the words below use this tree.

```text
level 0           8              <- root
                /   \
level 1        3     5
              / \     \
level 2      1   7     2         <- 1, 7 and 2 are leaves
```

| Term | Meaning | In the picture |
|---|---|---|
| Root | The only node with no parent | `8` |
| Parent | The node directly above | The parent of `7` is `3` |
| Child | A node directly below | The children of `3` are `1` and `7` |
| Sibling | Another child of the same parent | `1` and `7` |
| Leaf | A node with no children | `1`, `7`, `2` |
| Internal node | A node with at least one child | `8`, `3`, `5` |
| Edge | The link between a parent and a child | `8 - 3` |
| Path | Nodes joined by edges, with no node repeated | `8, 3, 7` |
| Ancestor | The parent, the parent's parent, and so on | The ancestors of `7` are `3` and `8` |
| Descendant | A child, a child's child, and so on | The descendants of `8` are all the other nodes |
| Subtree | A node together with all its descendants | The subtree rooted at `5` holds `5` and `2` |
| Depth of a node | Number of edges from the root to the node | `8` has depth 0, `7` has depth 2 |
| Level | All nodes with the same depth | Level 1 is `3` and `5` |
| Height of a node | Number of edges on the longest path from the node down to a leaf | `3` has height 1, a leaf has height 0 |
| Height of a tree | The height of its root | 2 |

(Some books also treat a node as its own ancestor and descendant. LeetCode does this in lowest common ancestor problems. In this table a node is not its own ancestor.)

**Depth looks up. Height looks down.**

| Node | 8 | 3 | 5 | 1 | 7 | 2 |
|---|---|---|---|---|---|---|
| Depth (from the root) | 0 | 1 | 1 | 2 | 2 | 2 |
| Height (to the farthest leaf below) | 2 | 1 | 1 | 0 | 0 | 0 |

**Watch the counting.** This chapter counts **edges**, so one node alone has height 0, and an empty tree has height -1. Many problems, such as LeetCode's "maximum depth", count **nodes** on the path instead. Their answer is 1 for one node and 0 for an empty tree. Ask which one is meant before you write code.

## 3. Types of binary trees

Interviewers use these names to promise you something about the shape.

### Full binary tree

Every node has **0 or 2** children. No node has exactly one.

```text
      1
     / \
    2   3
       / \
      4   5
```

### Perfect binary tree

Every internal node has two children, **and** all leaves are at the same depth. Every level is completely filled.

```text
        1
      /   \
     2     3
    / \   / \
   4   5 6   7
```

### Complete binary tree

Every level is completely filled, except possibly the last one. The last level is filled **from the left**, with no gaps.

```text
     complete                 NOT complete (gap before 6)
        1                            1
      /   \                        /   \
     2     3                      2     3
    / \   /                      /     /
   4   5 6                      4     6
```

### Balanced binary tree

In this guide, **balanced** means height-balanced: at **every** node, the heights of the left and right subtrees differ by at most 1. A missing subtree has height -1.

```text
     balanced                 NOT balanced
        1                          1
      /   \                       / \
     2     3                     2   3
      \     \                   /
       4     5                 4
                              /
                             5
```

On the right side, the left subtree of `1` has height 2 and the right subtree has height 0. The difference is 2. (People also say "balanced" for any rule that keeps the height O(log n), as in [red-black trees](08-red-black-tree.md). Say which one you mean.)

### Degenerate and skewed trees

In a **degenerate** tree, every internal node has exactly one child. It behaves like a linked list. If all the children are on the same side, it is also called **skewed**.

```text
  right-skewed     left-skewed     degenerate, not skewed
   1                    3               1
    \                  /                 \
     2                2                   2
      \              /                   /
       3            1                   3
```

### How the types relate

| Type | Rule in one line | Also guaranteed |
|---|---|---|
| Perfect | All levels completely filled | Full, complete and balanced |
| Complete | Filled level by level, left to right | Balanced |
| Full | 0 or 2 children | Nothing else. It can be very tall. |
| Balanced | Subtree heights differ by at most 1 | Height O(log n), explained in [AVL trees](07-avl-tree.md) |

Why is a complete tree balanced? Take any node in it. The last level fills from the left, so the left subtree is never shorter than the right one. All levels above the last are full, so the right subtree is at most one level shorter.

Names differ between books. "Proper" or "strict" often means full, and some books use "complete" for what we call perfect. In an interview, state the definition you are using.

## 4. Facts about nodes and height

Check each fact on a small tree before you trust it.

| Fact | Why it is true |
|---|---|
| Level `L` holds at most `2^L` nodes | Level 0 has 1 node. Each node has at most 2 children, so a level can at most double: 1, 2, 4, 8. |
| A tree of height `h` has at most `2^(h+1) - 1` nodes | Add the levels: `1 + 2 + 4 + ... + 2^h`. A perfect tree reaches this. |
| A tree of height `h` has at least `h + 1` nodes | The longest path alone has `h + 1` nodes. |
| A non-empty tree with `n` nodes has `n - 1` edges | Every node except the root has exactly one edge to its parent. |
| A tree with `n` nodes has `n + 1` null child pointers | There are `2n` child pointers. Only `n - 1` of them point at a node. (An empty tree has one: the root pointer.) |
| In a non-empty tree, leaves = nodes with two children, plus 1 | See below. |
| A perfect tree of height `h` has `2^h` leaves | All leaves are on level `h`, and that level is full. |

**Proof of the leaf rule.** Let `n0`, `n1` and `n2` be the number of nodes with 0, 1 and 2 children. The node count is `n0 + n1 + n2`. The edge count is `n1 + 2 * n2`, and it is also the node count minus 1. So `n0 + n1 + n2 - 1 = n1 + 2 * n2`, which gives `n0 = n2 + 1`. In the example tree, `8` and `3` have two children, and there are 3 leaves.

**Height bounds.** For `n >= 1` nodes:

- The **largest** height is `n - 1`: a degenerate tree.
- The **smallest** height is `floor(log2 n)`. (`floor` means round down.) A tree of height `h` holds fewer than `2^(h+1)` nodes, so `log2 n < h + 1`. A complete tree reaches this value, because it has at least `2^h` nodes.

| Nodes `n` | Smallest height | Largest height |
|---|---|---|
| 1 | 0 | 0 |
| 3 | 1 | 2 |
| 7 | 2 | 6 |
| 8 | 3 | 7 |
| 1,000,000 | 19 | 999,999 |

The last row is why balance matters. A walk from the root to a leaf can take 19 steps or 999,999 steps, for the same number of nodes.

## 5. How to store a binary tree

There are two ways: separate nodes joined by pointers, or one array.

### Node representation

Each node is a small object with a value and two pointers. A pointer is `nullptr` when that child does not exist. This is the definition that LeetCode uses, with one constructor kept:

```cpp compile
struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};
```

You attach a child with a line such as `root->left = new TreeNode(3);`. The whole tree is reached through one pointer, `root`. An empty tree is `root == nullptr`. A plain node has no pointer to its parent.

### Array representation

Number the positions of a tree level by level, from left to right, starting at 0. Store each value at its number.

```text
          values                    array indexes
            1                             0
          /   \                         /   \
         2     3                       1     2
        / \   /                       / \   /
       4   5 6                       3   4 5

array:  [1, 2, 3, 4, 5, 6]
index:   0  1  2  3  4  5
```

| You want | Formula (root at index 0) |
|---|---|
| Left child of `i` | `2i + 1` |
| Right child of `i` | `2i + 2` |
| Parent of `i`, for `i > 0` | `(i - 1) / 2` (integer division) |
| Does the node exist? | The index is below the array size, and the slot is not marked empty |

Why `2i + 1`? Before the children of `i` come the root (1 slot) and two child slots for each of the positions `0` to `i - 1` (`2i` slots).

Some books and problems number from 1. Then the children are `2i` and `2i + 1`, and the parent is `i / 2`. In that numbering the binary digits of a label spell the path. Drop the leading 1, then read `0` as left and `1` as right. Label 6 is `110` in binary, so the path is right, then left.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Only index math: no nodes and no pointers are needed.
vector<int> pathFromRoot(int index) {
    vector<int> path{index};
    while (index > 0) {
        index = (index - 1) / 2;  // step up to the parent
        path.push_back(index);
    }
    reverse(path.begin(), path.end());
    return path;
}

int main() {
    assert((pathFromRoot(5) == vector<int>{0, 2, 5}));
    assert((pathFromRoot(0) == vector<int>{0}));     // the root itself
    assert((pathFromRoot(14) == vector<int>{0, 2, 6, 14}));  // right, right, right
    cout << "All tests passed\n";
}
```

The array form wastes space when the tree is not complete. A right-skewed tree with 4 nodes uses indexes 0, 2, 6 and 14:

```text
[1, -, 2, -, -, -, 3, -, -, -, -, -, -, -, 4]      15 slots for 4 nodes
```

A right-skewed tree with `n` nodes needs `2^n - 1` slots.

| | Nodes and pointers | Array |
|---|---|---|
| Space | O(n) for any shape | Compact for complete trees, huge for skewed ones |
| Go to the parent | Needs an extra pointer | Free: `(i - 1) / 2` |
| Move a whole subtree | Change one pointer | Copy every value in it |
| Used for | Most tree problems, search trees | [Heaps](11-heap-from-zero.md), [segment trees](../12-advanced-data-structures/01-segment-tree.md), numbered trees |

## 6. The level-order list

Problem statements and test cases write a tree as a flat list, such as `[1,2,3,null,4,5]`. **Level order** means top to bottom, and left to right inside a level. The rules are:

1. The first item is the root.
2. Then take the existing nodes in the order they appeared. The next two items are the left and right child of the next such node.
3. `null` means "no child here". A `null` gets **no** items for children of its own.
4. `null`s at the very end are usually left out.

```text
[1, 2, 3, null, 4, 5]

root is 1                           1
children of 1 are 2, 3            /   \
children of 2 are null, 4        2     3
children of 3 are 5, (nothing)    \   /
                                   4 5
```

**This is not the array representation.** The two look the same until a missing node has a place below it:

```text
level-order list [1, null, 2, 3]        the same tree in array form
                                        [1, null, 2, null, null, 3]
    1
     \                                  Array form keeps a slot for every
      2                                 position, even under a missing node.
     /                                  3 sits at index 5 = 2 * 2 + 1.
    3
```

In C++ this chapter writes such a list as `vector<optional<int>>`. An `optional<int>` (C++17) holds either an `int` or nothing, and `nullopt` means nothing. [P3](#p3-build-a-tree-from-a-level-order-array-classic-medium) builds the tree from this list.

## 7. How to think recursively on trees

Think of a manager who needs a headcount. She asks her two team leads, "How many people are in your part?" and adds 1 for herself. Each lead does the same, and a person with no team answers 1. This works on a binary tree because **each child of a node is the root of a smaller binary tree**.

Answer these four questions before you write code.

1. **What does the function return for any subtree?** Say it in one sentence: "`countNodes(node)` returns the number of nodes in the subtree rooted at `node`."
2. **What is the answer for an empty tree?** This is the base case. For counting, it is 0.
3. **If both children answered correctly, how do I get my answer?** For counting: `1 + left + right`.
4. **Is a leaf special?** For counting nodes, no. For counting leaves, yes.

Do not follow the calls all the way down in your head. Trust question 1 for the children, and check only the step at the current node. This is safe because the empty tree is answered correctly, and each call works on a strictly smaller tree.

```text
countNodes(8)
  countNodes(3)
    countNodes(1)        -> 1
    countNodes(7)        -> 1
    returns 1 + 1 + 1    -> 3
  countNodes(5)
    countNodes(nullptr)  -> 0
    countNodes(2)        -> 1
    returns 1 + 0 + 1    -> 2
  returns 1 + 3 + 2      -> 6
```

(The calls that a leaf makes on its two null children are not shown. Each returns 0.)

A node can only finish after both children finish. Here are two more questions on the same tree, in the order in which the nodes finish:

| Node finishes | Height: left, right, result | Leaves: result |
|---|---|---|
| 1 | -1, -1, **0** | **1** (a leaf) |
| 7 | -1, -1, **0** | **1** (a leaf) |
| 3 | 0, 0, **1** | 1 + 1 = **2** |
| 2 | -1, -1, **0** | **1** (a leaf) |
| 5 | -1, 0, **1** | 0 + 1 = **1** |
| 8 | 1, 1, **2** | 2 + 1 = **3** |

Only the base case and the combine step change from question to question:

| Question | Empty tree | Leaf case | Combine (`L`, `R` are the child answers) |
|---|---|---|---|
| Count nodes | 0 | not needed | `1 + L + R` |
| Sum of values | 0 | not needed | `val + L + R` |
| Height (edges) | -1 | not needed | `1 + max(L, R)` |
| Count leaves | 0 | return 1 | `L + R` |
| Does `x` exist? | false | not needed | `val == x` or `L` or `R` |
| Largest value | smallest `int` | not needed | `max(val, L, R)` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x, TreeNode* l = nullptr, TreeNode* r = nullptr) : val(x), left(l), right(r) {}
};

int countNodes(TreeNode* node) {
    if (node == nullptr) return 0;
    return 1 + countNodes(node->left) + countNodes(node->right);
}

long long sumValues(TreeNode* node) {
    if (node == nullptr) return 0;
    return node->val + sumValues(node->left) + sumValues(node->right);
}

int height(TreeNode* node) {
    if (node == nullptr) return -1;  // so that a leaf gets 1 + (-1) = 0
    return 1 + max(height(node->left), height(node->right));
}

int countLeaves(TreeNode* node) {
    if (node == nullptr) return 0;
    if (node->left == nullptr && node->right == nullptr) return 1;
    return countLeaves(node->left) + countLeaves(node->right);
}

int main() {
    // Local variables are enough for a fixed test tree: nothing to delete.
    TreeNode n1(1), n7(7), n2(2);
    TreeNode n3(3, &n1, &n7), n5(5, nullptr, &n2);
    TreeNode n8(8, &n3, &n5);

    assert(countNodes(&n8) == 6);
    assert(sumValues(&n8) == 26);
    assert(height(&n8) == 2);
    assert(countLeaves(&n8) == 3);

    assert(countNodes(nullptr) == 0 && height(nullptr) == -1 && countLeaves(nullptr) == 0);
    assert(height(&n1) == 0 && countLeaves(&n1) == 1);  // a single node
    assert(height(&n5) == 1 && countLeaves(&n5) == 1);  // only one child
    cout << "All tests passed\n";
}
```

Each of these functions visits a node at most once, so it takes O(n) time. The recursion keeps one call per level on the stack, so it uses O(h) extra space. That is O(log n) for a balanced tree and O(n) for a degenerate one. A very deep tree can overflow the call stack. Then keep your own stack or queue instead.

Information can also travel **down**, as an extra parameter such as the current depth. [Tree DFS problems](03-tree-dfs-problems.md) teaches both directions.

## 8. A complete binary tree class

A plain binary tree has no rule about where a value belongs. So a class must choose one. With these two rules the tree is always complete:

- **Insert:** put the new node in the **first free child position** in level order. This keeps the tree short.
- **Remove:** find the node with the value. Copy the value of the **deepest, rightmost** node into it. Then delete that deepest node. It is always a leaf, so nothing else has to be reconnected.

Start from an empty tree. The right column is the level-order list after each step.

```text
operation          result    tree as a list
insert(1)                    [1]            the root
insert(2)                    [1,2]
insert(3)                    [1,2,3]
insert(4)                    [1,2,3,4]      a new level starts
insert(5)                    [1,2,3,4,5]
contains(4)        true      [1,2,3,4,5]
remove(2)          true      [1,5,3,4]      5 moves into the place of 2
remove(9)          false     [1,5,3,4]      not found, nothing changes
size()             4
height()           2
leaves()           2                        the nodes 4 and 3
remove(1)          true      [4,5,3]        4 moves into the root
remove(4)          true      [3,5]
remove(5)          true      [3]            5 was the deepest node itself
remove(3)          true      []             the tree is empty again
```

The step `remove(2)` as a picture:

```text
       before                 after
          1                     1
        /   \                 /   \
       2     3               5     3
      / \                   /
     4   5 <- deepest      4
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

class BinaryTree {
    TreeNode* root = nullptr;

    static void destroy(TreeNode* node) {
        if (!node) return;
        destroy(node->left);
        destroy(node->right);
        delete node;
    }
    static int size(const TreeNode* node) {
        return node ? 1 + size(node->left) + size(node->right) : 0;
    }
    static int height(const TreeNode* node) {
        return node ? 1 + max(height(node->left), height(node->right)) : -1;
    }
    static int leaves(const TreeNode* node) {
        if (!node) return 0;
        if (!node->left && !node->right) return 1;
        return leaves(node->left) + leaves(node->right);
    }
    static bool contains(const TreeNode* node, int x) {
        return node && (node->val == x || contains(node->left, x) || contains(node->right, x));
    }

public:
    BinaryTree() = default;
    ~BinaryTree() { destroy(root); }
    // A copy would share the nodes, and both objects would delete them.
    BinaryTree(const BinaryTree&) = delete;
    BinaryTree& operator=(const BinaryTree&) = delete;

    int size() const { return size(root); }
    int height() const { return height(root); }
    int leaves() const { return leaves(root); }
    bool contains(int x) const { return contains(root, x); }

    void insert(int x) {
        TreeNode* node = new TreeNode(x);
        if (!root) {
            root = node;
            return;
        }
        queue<TreeNode*> pending;
        pending.push(root);
        while (true) {  // a finite tree always has a free position
            TreeNode* current = pending.front();
            pending.pop();
            if (!current->left) { current->left = node; return; }
            if (!current->right) { current->right = node; return; }
            pending.push(current->left);
            pending.push(current->right);
        }
    }

    // Removes the first node in level order that holds x.
    bool remove(int x) {
        if (!root) return false;
        TreeNode* target = nullptr;
        TreeNode* last = nullptr;
        TreeNode** lastLink = nullptr;  // the pointer that points at `last`
        queue<TreeNode**> pending;
        pending.push(&root);
        while (!pending.empty()) {
            lastLink = pending.front();
            pending.pop();
            last = *lastLink;
            if (!target && last->val == x) target = last;
            if (last->left) pending.push(&last->left);
            if (last->right) pending.push(&last->right);
        }
        if (!target) return false;
        target->val = last->val;
        *lastLink = nullptr;  // works for a child pointer and for root itself
        delete last;
        return true;
    }

    vector<int> levelOrder() const {
        vector<int> out;
        queue<const TreeNode*> pending;
        if (root) pending.push(root);
        while (!pending.empty()) {
            const TreeNode* node = pending.front();
            pending.pop();
            out.push_back(node->val);
            if (node->left) pending.push(node->left);
            if (node->right) pending.push(node->right);
        }
        return out;
    }
};

using List = vector<int>;

int main() {
    BinaryTree tree;
    assert(tree.size() == 0 && tree.height() == -1 && tree.leaves() == 0);
    assert(!tree.remove(1) && tree.levelOrder().empty());
    for (int x = 1; x <= 5; x++) tree.insert(x);
    assert((tree.levelOrder() == List{1, 2, 3, 4, 5}));
    assert(tree.contains(4));
    assert(tree.remove(2));
    assert((tree.levelOrder() == List{1, 5, 3, 4}));
    assert(!tree.remove(9));
    assert(tree.size() == 4 && tree.height() == 2 && tree.leaves() == 2);
    assert(tree.remove(1) && (tree.levelOrder() == List{4, 5, 3}));
    assert(tree.remove(4) && (tree.levelOrder() == List{3, 5}));
    assert(tree.remove(5) && (tree.levelOrder() == List{3}));
    assert(tree.remove(3) && tree.levelOrder().empty());

    // Random test. A tree grown from empty stays complete, so a plain vector models it:
    // insert appends, and remove moves the last value into the first match.
    BinaryTree random;
    vector<int> model;
    mt19937 rng(7);
    for (int step = 0; step < 3000; step++) {
        int x = rng() % 8;  // few distinct values, so duplicates are common
        if (rng() % 2) {
            random.insert(x);
            model.push_back(x);
        } else {
            auto it = find(model.begin(), model.end(), x);
            bool found = it != model.end();
            if (found) {
                *it = model.back();
                model.pop_back();
            }
            assert(random.remove(x) == found);
        }
        int n = model.size();
        assert(random.levelOrder() == model);
        assert(random.size() == n && random.leaves() == (n + 1) / 2);
        int expectedHeight = -1;
        for (int m = n; m > 0; m /= 2) expectedHeight++;  // floor(log2 n)
        assert(random.height() == expectedHeight);
        assert(random.contains(x) == (find(model.begin(), model.end(), x) != model.end()));
    }
    cout << "All tests passed\n";
}
```

| Operation | Time | Extra space |
|---|---|---|
| `size`, `height`, `leaves`, `contains` | O(n) | O(h) recursion stack |
| `insert`, `remove` | O(n) | O(w) queue, where `w` is the number of nodes on the widest level |
| `levelOrder` | O(n) | O(n) |
| Destructor | O(n) | O(h) recursion stack |

This kind of removal moves a value far from its old place. A search tree cannot do that, because positions there have a meaning. [Binary search trees](06-bst-from-zero.md) delete in a different way.

## 9. Solved problems

### P1. Root Equals Sum of Children ([LeetCode 2236](https://leetcode.com/problems/root-equals-sum-of-children/), Easy)

**Problem:** A tree has exactly three nodes: a root and its two children. Return `true` if the root's value equals the sum of the two children's values. Values are between -100 and 100.

**Example:** `root = [10,4,6]` gives `true`, because `4 + 6 = 10`. `root = [5,3,1]` gives `false`.

**Pattern:** Tree DFS

**How to recognize it:** The statement fixes the shape: one root and two children. There is nothing to search. The task only tests that you can follow `left` and `right`.

**Key idea:** Read `root->left->val` and `root->right->val` and compare. No null check is needed here, only because the problem promises that both children exist.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x, TreeNode* l = nullptr, TreeNode* r = nullptr) : val(x), left(l), right(r) {}
};

class Solution {
public:
    bool checkTree(TreeNode* root) {
        return root->val == root->left->val + root->right->val;
    }
};

bool check(int top, int a, int b) {
    TreeNode left(a), right(b);
    TreeNode root(top, &left, &right);
    return Solution().checkTree(&root);
}

int main() {
    assert(check(10, 4, 6));
    assert(!check(5, 3, 1));
    assert(check(0, 0, 0));
    assert(check(-2, 3, -5));    // negative values
    assert(!check(100, 100, 100));
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time and O(1) space, because it always reads three nodes.

**Follow-up:** "Check the same rule at every node of any tree." Now a child may be missing and a leaf has no rule to check, so you need null checks and recursion. [Tree DFS problems](03-tree-dfs-problems.md) covers it as the Children Sum Property.

### P2. Count leaves and internal nodes (Classic, Easy)

**Problem:** Given the root of a binary tree, return how many nodes are leaves and how many are internal nodes. The tree may be empty.

**Example:** `[1,2,3,4,5]` has 3 leaves (`4`, `5`, `3`) and 2 internal nodes (`1`, `2`).

```text
      1
     / \
    2   3
   / \
  4   5
```

**Pattern:** Tree DFS

**How to recognize it:** You count nodes of a certain kind, so every node must be visited. A node knows its kind from its own two pointers. The counts of two subtrees simply add up.

**Key idea:** Return a pair of counts for each subtree. An empty tree gives `(0, 0)`. A leaf gives `(1, 0)`. Any other node adds the two child pairs, then adds 1 to the internal count.

**Dry run:** on the example. A pair is `(leaves, internal)`.

| Node finishes | From left | From right | Returns |
|---|---|---|---|
| 4 | not asked | not asked | (1, 0), a leaf |
| 5 | not asked | not asked | (1, 0), a leaf |
| 2 | (1, 0) | (1, 0) | (2, 1) |
| 3 | not asked | not asked | (1, 0), a leaf |
| 1 | (2, 1) | (1, 0) | (3, 2) |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x, TreeNode* l = nullptr, TreeNode* r = nullptr) : val(x), left(l), right(r) {}
};

// first = leaves, second = internal nodes
pair<int, int> countKinds(TreeNode* node) {
    if (!node) return {0, 0};
    if (!node->left && !node->right) return {1, 0};
    auto [leftLeaves, leftInternal] = countKinds(node->left);
    auto [rightLeaves, rightInternal] = countKinds(node->right);
    return {leftLeaves + rightLeaves, leftInternal + rightInternal + 1};
}

void check(TreeNode* root, int leaves, int internal) {
    assert(countKinds(root) == make_pair(leaves, internal));
}

int main() {
    TreeNode n4(4), n5(5), n3(3);
    TreeNode n2(2, &n4, &n5), n1(1, &n2, &n3);
    check(&n1, 3, 2);
    check(nullptr, 0, 0);
    check(&n4, 1, 0);  // a single node is a leaf, not internal
    TreeNode c3(3), c2(2, nullptr, &c3), c1(1, nullptr, &c2);
    check(&c1, 1, 2);  // a chain has exactly one leaf
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each node is handled once. O(h) space for the recursion stack.

**Edge cases:** an empty tree; a single node; a chain, where only the bottom node is a leaf.

### P3. Build a tree from a level-order array (Classic, Medium)

**Problem:** Given a level-order list in the format of section 6, build the tree and return its root. An empty list, or a list that starts with null, means an empty tree.

**Example:** `[1,2,3,null,4,5]` gives root `1` with children `2` and `3`. Node `2` has only a right child `4`. Node `3` has only a left child `5`.

**Pattern:** Tree construction, Tree BFS

**How to recognize it:** The input lists nodes level by level. Parents receive their children in the same order in which the parents themselves were created. "First created, first served" is a [queue](../03-linked-lists-stacks-queues/07-queue-from-zero.md).

**Key idea:** Keep a queue of nodes that still wait for children, and an index `next` into the list. Take the front node. The next two items are its left and right child. Each real child joins the back of the queue. A null creates nothing, so it never gets children.

**Dry run:** on `[1,2,3,null,4,5]`. At the start, `1` is the root, the queue is `[1]` and `next = 1`.

| Parent taken | Left gets | Right gets | next after | Queue after |
|---|---|---|---|---|
| 1 | 2 | 3 | 3 | `[2, 3]` |
| 2 | null | 4 | 5 | `[3, 4]` |
| 3 | 5 | list ended | 7 | `[4, 5]` |

`next` has passed the end of the list, so the loop stops. Nodes `4` and `5` stay leaves.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

TreeNode* buildTree(const vector<optional<int>>& values) {
    if (values.empty() || !values[0]) return nullptr;
    TreeNode* root = new TreeNode(*values[0]);
    queue<TreeNode*> parents;
    parents.push(root);
    int next = 1, n = values.size();
    while (!parents.empty() && next < n) {
        TreeNode* parent = parents.front();
        parents.pop();
        if (values[next]) {
            parent->left = new TreeNode(*values[next]);
            parents.push(parent->left);
        }
        next++;  // a null also uses up one item
        if (next < n && values[next]) {
            parent->right = new TreeNode(*values[next]);
            parents.push(parent->right);
        }
        next++;
    }
    return root;
}

void destroy(TreeNode* node) {
    if (!node) return;
    destroy(node->left);
    destroy(node->right);
    delete node;
}

int main() {
    TreeNode* root = buildTree({1, 2, 3, nullopt, 4, 5});
    assert(root->val == 1 && root->left->val == 2 && root->right->val == 3);
    assert(!root->left->left && root->left->right->val == 4);
    assert(root->right->left->val == 5 && !root->right->right);
    destroy(root);

    assert(buildTree({}) == nullptr);
    assert(buildTree({nullopt}) == nullptr);

    // Not the 2i+1 layout: 3 is the left child of 2.
    root = buildTree({1, nullopt, 2, 3});
    assert(!root->left && root->right->val == 2);
    assert(root->right->left->val == 3 && !root->right->right);
    destroy(root);
    cout << "All tests passed\n";
}
```

**Complexity:** O(m) time for a list of `m` items, because each item is read once. O(m) space for the nodes and the queue.

**Edge cases:** an empty list; a list that ends after a left child; many nulls in a row for a chain.

**Follow-up:** "Do the reverse, tree to list." Walk level by level with a queue. Write `null` for each missing child of a real node, then trim the nulls at the end. [Tree construction and serialization](05-tree-construction-and-serialization.md) goes further.

### P4. Check whether a tree is full, complete or perfect (Classic, Medium)

**Problem:** Given the root of a binary tree, report three facts: is it full, is it complete, and is it perfect? (An empty tree counts as all three.)

**Example:** `[1,2,3,null,null,4,5]` is full, but not complete and not perfect.

```text
      1
     / \
    2   3        2 has no children, yet 3 has two:
       / \       the last level has a gap on its left
      4   5
```

**Pattern:** Tree DFS, Tree BFS

**How to recognize it:** "Full" is a rule that each node can check alone. "Perfect" compares the heights of two subtrees. "Complete" is about the order across a whole level, "from the left", so it needs a level-by-level walk.

**Key idea:**

- **Full:** no node has exactly one child.
- **Perfect:** at every node, both subtrees are perfect and have the same height. One function returns the height, or -2 for "not perfect".
- **Complete:** walk level by level and put null children in the queue too. After the first null, no real node may appear.

Why is the last rule exact? In a complete tree the nodes fill array indexes `0` to `n - 1`, and the walk meets the positions in index order, so all nodes come before the first null. In the other direction, if no null has appeared yet, every earlier node added two entries, so entry `k` (counting from 0) is array index `k`. If all `n` nodes come before the first null, they fill indexes `0` to `n - 1`.

**Dry run:** the completeness walk on the example.

| Taken from queue | Gap seen before? | Queue after |
|---|---|---|
| 1 | no | `[2, 3]` |
| 2 | no | `[3, null, null]` |
| 3 | no | `[null, null, 4, 5]` |
| null | no, now yes | `[null, 4, 5]` |
| null | yes | `[4, 5]` |
| 4 | yes: a node after a gap, so **not complete** | |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

bool isFull(TreeNode* node) {
    if (!node) return true;
    if (!node->left != !node->right) return false;  // exactly one child
    return isFull(node->left) && isFull(node->right);
}

// The height if the subtree is perfect, otherwise -2.
int perfectHeight(TreeNode* node) {
    if (!node) return -1;
    int left = perfectHeight(node->left);
    int right = perfectHeight(node->right);
    if (left == -2 || left != right) return -2;
    return left + 1;
}

bool isComplete(TreeNode* root) {
    queue<TreeNode*> pending;
    pending.push(root);
    bool seenGap = false;
    while (!pending.empty()) {
        TreeNode* node = pending.front();
        pending.pop();
        if (!node) { seenGap = true; continue; }
        if (seenGap) return false;
        pending.push(node->left);
        pending.push(node->right);
    }
    return true;
}

// Test helper: array form, where 0 means "no node". A deque never moves old items.
TreeNode* fromArray(deque<TreeNode>& pool, const vector<int>& a, int i = 0) {
    if (i >= (int)a.size() || a[i] == 0) return nullptr;
    pool.emplace_back(a[i]);
    TreeNode* node = &pool.back();
    node->left = fromArray(pool, a, 2 * i + 1);
    node->right = fromArray(pool, a, 2 * i + 2);
    return node;
}

void check(const vector<int>& a, bool full, bool complete, bool perfect) {
    deque<TreeNode> pool;
    TreeNode* root = fromArray(pool, a);
    assert(isFull(root) == full);
    assert(isComplete(root) == complete);
    assert((perfectHeight(root) != -2) == perfect);
}

int main() {
    check({1, 2, 3, 0, 0, 4, 5}, true, false, false);  // the example
    check({}, true, true, true);
    check({7}, true, true, true);
    check({1, 2, 3}, true, true, true);
    check({1, 2, 3, 4, 5}, true, true, false);
    check({1, 2}, false, true, false);
    check({1, 0, 2}, false, false, false);
    check({1, 2, 3, 4, 0, 5}, false, false, false);    // gap in the middle
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each of the three walks visits a node at most once. `isFull` and `perfectHeight` use O(h) stack space. `isComplete` uses O(n) queue space in the worst case.

**Follow-up:** "Why not test perfect with `nodes == 2^(h+1) - 1`?" It is correct, but a tall thin tree makes `h` large, and `1 << (h + 1)` overflows.

### P5. Count Complete Tree Nodes ([LeetCode 222](https://leetcode.com/problems/count-complete-tree-nodes/), Medium)

**Problem:** Given the root of a **complete** binary tree, return the number of nodes. Try to do better than O(n). The tree has at most 50,000 nodes.

**Example:** `[1,2,3,4,5,6]` gives `6`.

```text
        1
      /   \
     2     3
    / \   /
   4   5 6
```

**Pattern:** Tree DFS

**How to recognize it:** "Complete" is a strong promise about the shape. "Better than O(n)" means you must not visit every node. So look for subtrees whose size you can calculate without walking them.

**Brute force:** `1 + count(left) + count(right)`. It is O(n) time and ignores the promise.

**Key idea:** Count the nodes on the **leftmost path** and on the **rightmost path**. In a complete tree, the left path always reaches the last level. The right path reaches it only when that level is full. So equal lengths `k` mean the tree is perfect, with `2^k - 1` nodes. Otherwise, add 1 and ask both children. Each child of a complete tree is complete too.

**Dry run:** on the example.

| Call on | Left path | Right path | Result |
|---|---|---|---|
| 1 | 1, 2, 4: length 3 | 1, 3: length 2 | differ: `1 + f(2) + f(3)` |
| 2 | 2, 4: length 2 | 2, 5: length 2 | perfect: 3 |
| 3 | 3, 6: length 2 | 3: length 1 | differ: `1 + f(6) + f(null)` |
| 6 | length 1 | length 1 | perfect: 1 |
| null | | | 0 |

So `f(3) = 1 + 1 + 0 = 2`, and `f(1) = 1 + 3 + 2 = 6`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

class Solution {
public:
    int countNodes(TreeNode* root) {
        if (!root) return 0;
        int leftLength = 0, rightLength = 0;  // nodes on the two outer paths
        for (TreeNode* node = root; node; node = node->left) leftLength++;
        for (TreeNode* node = root; node; node = node->right) rightLength++;
        if (leftLength == rightLength) return (1 << leftLength) - 1;  // perfect
        return 1 + countNodes(root->left) + countNodes(root->right);
    }
};

// Test helper: the complete tree with n nodes, built with the array formulas.
TreeNode* complete(deque<TreeNode>& pool, int n, int i = 0) {
    if (i >= n) return nullptr;
    pool.emplace_back(i + 1);
    TreeNode* node = &pool.back();
    node->left = complete(pool, n, 2 * i + 1);
    node->right = complete(pool, n, 2 * i + 2);
    return node;
}

int main() {
    // 0 is the empty tree, 6 is the example, 8 has a single node on its last level.
    for (int n = 0; n <= 300; n++) {
        deque<TreeNode> pool;
        assert(Solution().countNodes(complete(pool, n)) == n);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(log^2 n) time. In a complete tree, at least one child subtree of any node is perfect. If the last level stops inside the left half, the right subtree is perfect and one level shorter. Otherwise the left half is full, so the left subtree is perfect. A perfect child returns after two path walks. So only one chain of calls keeps going, it is O(log n) long, and each step walks O(log n) nodes. O(log n) space for the recursion.

**Edge cases:** an empty tree; one node; a completely full last level; a last level with only one node.

**Follow-up:** "Solve it with binary search." Number the nodes from 1. With height `h`, the last level holds labels `2^h` to `2^(h+1) - 1`. Test whether label `k` exists by following its binary digits (section 5). Binary search for the largest label that exists. It is the count, again in O(log^2 n).

## Common pitfalls

1. **Reading through a null pointer.** `root->left->val` crashes when there is no left child. Check the pointer first, unless the problem promises the child exists.
2. **Mixing up "empty" and "leaf".** In leaf counting, `if (!node) return 1;` counts null pointers, which gives `n + 1`. A leaf is a real node with two null children.
3. **Mixing the two height rules.** Edges give 0 for a single node, and nodes give 1. Pick one and set the empty tree to match: -1 or 0.
4. **Reading a level-order list with `2i + 1`.** It breaks as soon as a missing node has a place below it. Build with a queue.
5. **Calling the same recursion twice.** `height(l) > height(r) ? 1 + height(l) : 1 + height(r)` repeats a whole subtree walk at every level. On a chain this is O(2^n) time. Use `1 + max(...)`, or store the results.
6. **Using `1 << h` on any tree.** It overflows an `int` when `h` reaches 31. It is safe only when the shape keeps `h` small, as in a complete tree.
7. **Deleting a parent first.** `delete node; destroy(node->left);` reads freed memory. Delete the children first, and set the parent's pointer to `nullptr` when you remove one node.

## Practice list

- [ ] [Univalued Binary Tree](https://leetcode.com/problems/univalued-binary-tree/) (LeetCode 965, Easy): every node must equal the root's value.
- [ ] [Evaluate Boolean Binary Tree](https://leetcode.com/problems/evaluate-boolean-binary-tree/) (LeetCode 2331, Easy): get both child answers, then apply the operator in the node.
- [ ] [Sum of Left Leaves](https://leetcode.com/problems/sum-of-left-leaves/) (LeetCode 404, Easy): the parent can tell whether a leaf is its left child.
- [ ] [Leaf-Similar Trees](https://leetcode.com/problems/leaf-similar-trees/) (LeetCode 872, Easy): collect the leaves of each tree from left to right.
- [ ] [Cousins in Binary Tree](https://leetcode.com/problems/cousins-in-binary-tree/) (LeetCode 993, Easy): record the depth and the parent of both values.
- [ ] [Sum of Root To Leaf Binary Numbers](https://leetcode.com/problems/sum-of-root-to-leaf-binary-numbers/) (LeetCode 1022, Easy): pass the number built so far down to the children.
- [ ] [Deepest Leaves Sum](https://leetcode.com/problems/deepest-leaves-sum/) (LeetCode 1302, Medium): add up one level at a time and keep the last sum.
- [ ] [Complete Binary Tree Inserter](https://leetcode.com/problems/complete-binary-tree-inserter/) (LeetCode 919, Medium): keep the nodes in a list and use the parent formula.
- [ ] [Path In Zigzag Labelled Binary Tree](https://leetcode.com/problems/path-in-zigzag-labelled-binary-tree/) (LeetCode 1104, Medium): halve the label, then mirror it inside its row.
- [ ] [All Possible Full Binary Trees](https://leetcode.com/problems/all-possible-full-binary-trees/) (LeetCode 894, Medium): try every odd size for the left side.

## Interview questions

<details>
<summary><strong>Q1. What is the difference between full, complete and perfect?</strong></summary>

In a full tree every node has zero or two children. In a complete tree every level is filled except possibly the last, which is filled from the left. In a perfect tree every internal node has two children and all leaves have the same depth, so it is both full and complete. Books use these names differently, so I would state my definition first.

</details>

<details>
<summary><strong>Q2. What are the smallest and largest heights of a tree with n nodes, and why does it matter?</strong></summary>

Counting edges, with at least one node, the largest is `n - 1`, for a chain. The smallest is `floor(log2 n)`, because a tree of height `h` holds fewer than `2^(h+1)` nodes. It matters because walking from the root down costs O(h). Balanced trees exist to keep `h` at O(log n).

</details>

<details>
<summary><strong>Q3. When would you store a tree in an array?</strong></summary>

When the tree is complete or close to it, as in a binary heap. Children and parents come from index arithmetic, so no pointers are stored. For a skewed tree the array can need about `2^n` slots.

</details>

<details>
<summary><strong>Q4. The tree may be a chain of a million nodes. What changes in your code?</strong></summary>

The time stays O(n), but a recursive solution now goes a million calls deep and can overflow the call stack. I would use my own stack or a queue instead, which keeps the pending nodes in heap memory.

</details>
