# Tree DFS Problems

> **Level:** Beginner · **Priority:** T1 · **Time:** 450 min · **Read first:** [Binary trees from zero](01-binary-tree-from-zero.md), [Tree traversals](02-tree-traversals.md), [Recursion from zero](../06-recursion-backtracking-greedy/01-recursion-from-zero.md) · **Next:** [Tree BFS problems](04-tree-bfs-problems.md)

DFS (depth-first search) means that you finish one whole branch of a tree before you start the next one. Many binary tree interview questions are a DFS with one small decision at each node, and this chapter teaches you how to make that decision.

## Quick revision

- Solve a tree problem for **one node**. Trust the recursive calls to solve the two subtrees.
- Always decide the answer for an **empty tree** first. It is the base case.
- **Bottom-up:** the children **return** facts, and the node combines them. Use it for questions about a subtree (height, sum, balanced).
- **Top-down:** the parent **passes** facts down as parameters. Use it for questions about the path from the root (sum so far, largest value so far).
- **Two facts:** if one return value is not enough, return a small struct or a pair.
- **Two trees:** recurse on a pair of nodes. Handle "both empty" and "one empty" first.
- A **leaf** has no children. A node with one child is not a leaf.
- **Collect paths:** push the node, recurse, pop the node. The pop is called **backtracking**.
- **Longest or best path anywhere:** at each node, update a **global best** with the path that bends there (left arm + node + right arm). **Return only one arm** to the parent.
- **Count downward paths with sum k:** use prefix sums and a hash map along the current path. Remove each prefix when you leave the node.
- **LCA** (lowest common ancestor) of `p` and `q`, both in the tree: return the node if it is empty, `p` or `q`. If both sides return something, return this node. If not, pass up what one side returned.
- **Path between two nodes:** go up from the first node to the LCA, then down to the second.
- **Cut a tree into equal sums** (positive values): try piece counts, largest first. Bottom-up, cut when a sum hits the target, and fail above it.
- Cost of one DFS: O(n) time, O(h) space for the call stack, where h is the height. h can be as large as n.

## How to recognize it

Ask these questions.

1. Is the input a tree, or something with the same shape (one root, and each item has its own children)?
2. Does the answer depend on whole branches: subtrees, or paths between parents and children?
3. Can you say what **one node** must do if its children are already solved, or if its parent hands it a note?

If all three answers are yes, use a tree DFS. Then choose the shape of the recursion.

```mermaid
flowchart TD
    A["What does a node need?"] --> B{"Facts from its ancestors?"}
    B -->|"yes"| C["Top-down: pass them as parameters"]
    B -->|"no"| D{"Facts from its subtree?"}
    D -->|"yes"| E{"Is the final answer the root's return value?"}
    E -->|"yes"| F["Bottom-up: return one value or a struct"]
    E -->|"no, it can be anywhere"| G["Return one value, update a global best"]
    D -->|"no, only its own children"| H["Check locally and recurse"]
```

| Words in the problem | What they tell you |
|---|---|
| "depth", "height", "number of nodes", "sum of the subtree" | Bottom-up: combine the two children |
| "every node of the tree satisfies ..." | Bottom-up, often with a second fact such as the height |
| "root-to-leaf path" | Top-down, and check the answer **at a leaf** |
| "all root-to-leaf paths", "return the paths" | Top-down with a path list and backtracking |
| "on the path from the root to X", "ancestor" | Top-down: carry the sum, maximum or minimum so far |
| "same", "identical", "mirror", "symmetric", "merge two trees" | Recurse on a pair of nodes |
| "is t a subtree of s" | Try every node of s, and compare pairs |
| "longest path between any two nodes", "the path does not need to pass through the root" | Global best with a local return |
| "path that goes downwards, starting at any node", "count paths with sum k" | Prefix sums on the current path |
| "lowest common ancestor", "distance between two nodes", "directions from one node to another" | LCA, or two root-to-node paths |
| "move items between a parent and a child, minimum moves" | Count what must cross each edge: bottom-up balance |
| "delete tree edges so that all pieces have the same sum" | Try each piece count that divides the total, and check it with a bottom-up DFS |
| "each node has a parent pointer" | You can walk upwards, like in a linked list |
| "flatten", "invert", "prune", "change the tree" | DFS that rewires pointers, in a careful order |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "level by level", "right side view", "zigzag", "width of the tree" | [Tree BFS](04-tree-bfs-problems.md) | The answer is grouped by depth. A queue visits one level at a time. |
| "nearest" or "first" node from the top | [Tree BFS](04-tree-bfs-problems.md) | BFS can stop at the first match. DFS may explore a deep branch first. |
| "all nodes at distance k from a given node" | [Tree BFS](04-tree-bfs-problems.md), with parent pointers | You must move up as well as down, so the tree acts like a graph. |
| The tree is a binary **search** tree | [Binary search trees](06-bst-from-zero.md) | The ordering tells you which side to skip. |
| "build the tree from ...", "serialize" | [Tree construction](05-tree-construction-and-serialization.md) | The tree is the output, not the input. |
| "no two chosen nodes are adjacent", "fewest cameras", "answer for every node as root" | [Tree DP](../09-dynamic-programming/11-tree-dp.md) | Each node has several choices or states to compare. |
| Many LCA or k-th ancestor questions on one tree | [LCA and binary lifting](../12-advanced-data-structures/09-lca-and-binary-lifting.md) | One DFS for each question is too slow. Precompute jumps. |
| "O(1) extra space traversal" | [Tree traversals](02-tree-traversals.md) (Morris) | Recursion uses O(h) space. |
| The links can form a cycle | [Graph BFS and DFS](../08-graphs/02-bfs-and-dfs.md) | A tree DFS has no visited set, so it would never stop. |

## 1. The idea in plain English

A manager wants to know how many people are in her department. She does not count everyone herself. She asks each person directly below her: "How many people are in your team, including you?" They ask the people below them. When the numbers come back, she adds them and adds 1 for herself.

That is a tree DFS. Here is a tiny tree.

```text
        1
       / \
      2   3
     / \
    4   5
```

The words you need:

- The **root** is the top node (1). The nodes directly below a node are its **children**. A binary tree allows at most two: `left` and `right`.
- A **leaf** has no children (4, 5 and 3).
- The **subtree** of a node is the node and everything below it. The subtree of 2 holds 2, 4 and 5.
- The **ancestors** of a node are its parent, its grandparent and so on up to the root.
- The **depth** of a node is the number of nodes on the path from the root to it. The root has depth 1.
- The **height** of a node is the number of nodes on the longest path from it down to a leaf. A leaf has height 1. An empty tree has height 0.

This chapter counts **nodes** for depth and height, as LeetCode's "maximum depth" does. [Binary trees from zero](01-binary-tree-from-zero.md) counts **edges**, so its numbers are 1 smaller. Check which one a problem means.

To count the nodes, each node does the same thing: `1 + count(left) + count(right)`. An empty place counts as 0. Node 4 returns 1 and node 5 returns 1. So node 2 returns 3. Node 3 returns 1. The root returns 1 + 3 + 1 = 5.

You never trace the whole recursion in your head. You check two things: the empty case is right, and one node combines correct child answers correctly.

## 2. Top-down and bottom-up

There are two directions in which information can travel.

- **Bottom-up** (returning state up): ask the children first, then compute. The result travels up as a **return value**. The work happens **after** the recursive calls.
- **Top-down** (passing state down): compute something for this node first, then hand it to the children as a **parameter**. The work happens **before** the recursive calls.

The maximum depth of the tree above can be found both ways.

**Bottom-up:** each node returns the height of its subtree.

| Node finishes | Left returned | Right returned | Returns `1 + max` |
|---|---|---|---|
| 4 | 0 | 0 | 1 |
| 5 | 0 | 0 | 1 |
| 2 | 1 | 1 | 2 |
| 3 | 0 | 0 | 1 |
| 1 | 2 | 1 | 3 |

**Top-down:** each node receives its depth, and a shared `best` keeps the largest one.

| Node visited | Depth received | best |
|---|---|---|
| 1 | 1 | 1 |
| 2 | 2 | 2 |
| 4 | 3 | 3 |
| 5 | 3 | 3 |
| 3 | 2 | 3 |

Every program in this chapter builds test trees with the small `node(value, left, right)` helper below. On LeetCode, `TreeNode` already exists, so you paste only the `Solution` class.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l, TreeNode* r) : val(v), left(l), right(r) {}
};

TreeNode* node(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) {  // builds test trees
    static deque<TreeNode> pool;  // owns all nodes, and their addresses never change
    pool.emplace_back(v, l, r);
    return &pool.back();
}

// Bottom-up: the answer is built from the answers of the children.
int height(TreeNode* root) {
    if (!root) return 0;
    return 1 + max(height(root->left), height(root->right));
}

// Top-down: the parent tells each child its depth.
void walk(TreeNode* root, int depth, int& best) {
    if (!root) return;
    best = max(best, depth);
    walk(root->left, depth + 1, best);
    walk(root->right, depth + 1, best);
}

int main() {
    TreeNode* root = node(1, node(2, node(4), node(5)), node(3));
    assert(height(root) == 3);
    int best = 0;
    walk(root, 1, best);
    assert(best == 3);
    assert(height(nullptr) == 0);
    cout << "All tests passed\n";
}
```

How do you choose? Look at what the question about one node needs.

| The question at a node is about | Direction | Typical parameter or return |
|---|---|---|
| Everything **below** it | Bottom-up | return height, size, sum |
| Everything **above** it | Top-down | pass depth, sum so far, max so far |
| Both | Mix them | pass facts down and return a result up |

## 3. Returning two facts

Sometimes one number is not enough. Say you need the average of a subtree. You cannot build it from the averages of the two children, because the sizes differ. Return **two** facts, the count and the sum.

```text
      6          node 3 returns {count 1, sum 3}
     / \         node 9 returns {count 1, sum 9}
    3   9        node 6 returns {count 1+1+1 = 3, sum 6+3+9 = 18}, average 6
```

```cpp compile
struct TreeNode {
    int val;
    TreeNode *left, *right;
};

struct Info {
    int count;
    long long sum;
};

Info measure(TreeNode* root) {
    if (!root) return {0, 0};
    Info left = measure(root->left);
    Info right = measure(root->right);
    return {1 + left.count + right.count, root->val + left.sum + right.sum};
}
```

Use this whenever the parent needs a fact that you would otherwise compute with a second traversal. Other common pairs are {height, is balanced} and {smallest value, largest value}.

## 4. Global best with a local return

Take the question "how long is the longest path between any two nodes?" Count the length in edges.

```text
        1            At node 1:
       / \             left arm  = 2 edges (1, 2, 4)
      2   3            right arm = 1 edge  (1, 3)
     /                 bent path = 2 + 1 = 3 edges (4, 2, 1, 3)
    4                  value for a parent = max(2, 1) = 2 edges
```

An **arm** is a path that starts at a node and only goes down. Every path in a tree has exactly one highest node. At that node, the path is at most a left arm plus a right arm. So each node does two different jobs.

1. **Record** the bent path, which uses both arms. It cannot grow any further upwards. Keep the largest one in `best`.
2. **Return** only the longer arm. A parent can extend one arm. If it took both, the path would fork, and a path cannot fork.

The **global best** is one variable that all the calls share. In the code it is a local variable passed by reference, not a C++ global variable. This is the most important idea for hard tree questions. P11, P22 and P26 all use it.

## 5. Path problems

Read carefully where a path may start and end. That one detail picks the technique.

| Shape of the path | Technique | Problems |
|---|---|---|
| Root to leaf | Top-down, check at the leaf | P7, P8, P15, P16 |
| Root to one given node | Search with backtracking | P9, P24 |
| Root to any node (an ancestor rule) | Top-down state | P14, P17 |
| Downward, any start and any end | Prefix sums on the current path | P25 |
| Any node to any node (it may bend once) | Global best, return one arm | P11, P22, P26 |
| Between two given nodes | Find the LCA | P19, P20, P24 |

## 6. Lowest common ancestor

The **lowest common ancestor** (LCA) of two nodes is the deepest node that has both of them in its subtree. Here a node counts as part of its own subtree.

```text
          3
        /   \            LCA(6, 2) = 5   the two are on different sides of 5
       5     1           LCA(6, 8) = 3   the two are on different sides of 3
      / \   / \          LCA(5, 2) = 5   one node is an ancestor of the other
     6   2 0   8
```

The path between two nodes goes up from the first one to the LCA, then down to the second. So if you count depths as in section 1:

`distance in edges = depth(p) + depth(q) - 2 * depth(lca)`

For nodes 6 and 8 that is 3 + 3 - 2 * 1 = 4 edges.

| Situation | Method | Cost |
|---|---|---|
| One question, plain binary tree | [P19](#p19-lowest-common-ancestor-of-a-binary-tree-leetcode-236-medium) | O(n) |
| Nodes have parent pointers | [P20](#p20-lowest-common-ancestor-of-a-binary-tree-iii-leetcode-1650-medium-premium) | O(h) |
| Binary search tree | Compare values while walking down, see [BST](06-bst-from-zero.md) | O(h) |
| Many questions on one tree | [Binary lifting](../12-advanced-data-structures/09-lca-and-binary-lifting.md) | O(log n) each after setup |

## 7. The cost of a DFS

Most solutions here visit each node a constant number of times, so they take **O(n) time**. The memory is the call stack. At any moment it holds one call for each node on the current path (plus one for an empty child). So the space is **O(h)**.

For a balanced tree (the two sides of every node have about the same height), h is about log n. In a **degenerate** tree, every node except the leaf has exactly one child, so h equals n. A very deep tree like this can overflow the call stack. The fix is to keep your own stack on the heap, as shown in [Tree traversals](02-tree-traversals.md).

## 8. Solved problems

### P1. Maximum Depth of Binary Tree ([LeetCode 104](https://leetcode.com/problems/maximum-depth-of-binary-tree/), Easy)

**Problem:** Return the number of nodes on the longest path from the root down to a leaf. An empty tree has depth 0.

**Example:** the tree below gives `3`, from the path 3, 20, 15.

```text
      3
     / \
    9  20
      /  \
     15   7
```

**Pattern:** Tree DFS

**How to recognize it:** The "depth" of a tree is built from the depths of its two subtrees. A node needs nothing from above.

**Key idea:** The depth of a node is 1 plus the larger depth of its two subtrees. An empty tree is 0. Section 2 traces this method on the tree of section 1.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l, TreeNode* r) : val(v), left(l), right(r) {}
};

TreeNode* node(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) {  // builds test trees
    static deque<TreeNode> pool;
    pool.emplace_back(v, l, r);
    return &pool.back();
}

class Solution {
public:
    int maxDepth(TreeNode* root) {
        if (!root) return 0;
        return 1 + max(maxDepth(root->left), maxDepth(root->right));
    }
};

int main() {
    Solution s;
    assert(s.maxDepth(node(3, node(9), node(20, node(15), node(7)))) == 3);
    assert(s.maxDepth(nullptr) == 0);
    assert(s.maxDepth(node(1, nullptr, node(2, node(3)))) == 3);  // a zigzag chain
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each node is visited once. O(h) space for the call stack.

**Edge cases:** an empty tree, one node, and a long chain.

**Follow-up:** "Do it without recursion." Walk the tree level by level with a queue and count the levels.

### P2. Same Tree ([LeetCode 100](https://leetcode.com/problems/same-tree/), Easy)

**Problem:** Given two trees, check whether they have the same shape and the same value at every position.

**Example:** `p = [1,2]` (2 is a left child) and `q = [1,null,2]` (2 is a right child) give `false`. The brackets list the tree level by level, and `null` marks a missing child.

**Pattern:** Tree DFS

**How to recognize it:** You compare two trees position by position. So one recursive call looks at a **pair** of nodes.

**Key idea:** Two trees are the same when both are empty, or when both roots exist, have equal values, and the left pair and the right pair are also the same.

**Dry run:** on the example.

| Pair (p, q) | Check | Result |
|---|---|---|
| (1, 1) | both exist, values equal | compare the left pair |
| (2, empty) | only one exists | `false` |

The right pair is never checked, because `&&` stops at the first `false`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l, TreeNode* r) : val(v), left(l), right(r) {}
};

TreeNode* node(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) {  // builds test trees
    static deque<TreeNode> pool;
    pool.emplace_back(v, l, r);
    return &pool.back();
}

class Solution {
public:
    bool isSameTree(TreeNode* p, TreeNode* q) {
        if (!p || !q) return p == q;  // true only when both are empty
        return p->val == q->val && isSameTree(p->left, q->left) && isSameTree(p->right, q->right);
    }
};

int main() {
    Solution s;
    assert(s.isSameTree(node(1, node(2), node(3)), node(1, node(2), node(3))));
    assert(!s.isSameTree(node(1, node(2)), node(1, nullptr, node(2))));  // same values, other shape
    assert(!s.isSameTree(node(1, node(2), node(1)), node(1, node(1), node(2))));
    assert(s.isSameTree(nullptr, nullptr));
    cout << "All tests passed\n";
}
```

**Complexity:** O(min(n, m)) time for trees of n and m nodes, because the walk stops where the shapes differ. O(h) space, where h is the smaller height.

**Edge cases:** both empty, and one empty.

### P3. Invert Binary Tree ([LeetCode 226](https://leetcode.com/problems/invert-binary-tree/), Easy)

**Problem:** Turn the tree into its mirror image and return the root.

**Example:**

```text
       4                 4
     /   \             /   \
    2     7    -->    7     2
   / \   / \         / \   / \
  1   3 6   9       9   6 3   1
```

**Pattern:** Tree DFS

**How to recognize it:** "Mirror" or "invert" is the same small change at every node.

**Key idea:** Swap the two children of a node, and do the same inside each child. You may swap before or after the recursive calls.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l, TreeNode* r) : val(v), left(l), right(r) {}
};

TreeNode* node(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) {  // builds test trees
    static deque<TreeNode> pool;
    pool.emplace_back(v, l, r);
    return &pool.back();
}

class Solution {
public:
    TreeNode* invertTree(TreeNode* root) {
        if (!root) return nullptr;
        swap(root->left, root->right);
        invertTree(root->left);
        invertTree(root->right);
        return root;
    }
};

int main() {
    Solution s;
    TreeNode* r = s.invertTree(node(4, node(2, node(1), node(3)), node(7, node(6), node(9))));
    assert(r->left->val == 7 && r->right->val == 2);
    assert(r->left->left->val == 9 && r->right->right->val == 1);
    assert(s.invertTree(nullptr) == nullptr);
    TreeNode* one = s.invertTree(node(1, node(2)));  // a single child moves to the other side
    assert(!one->left && one->right->val == 2);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one swap for each node. O(h) space for the stack.

**Edge cases:** an empty tree, and a node with only one child.

**Follow-up:** "Can you swap between the two recursive calls (the inorder position: first call, own work, second call)?" Yes, but then both calls must use `left`. After the swap, the subtree you have not visited yet is on the left. A second call on `right` would invert the same subtree twice.

### P4. Symmetric Tree ([LeetCode 101](https://leetcode.com/problems/symmetric-tree/), Easy)

**Problem:** Check whether a tree is a mirror image of itself around its center.

**Example:** the first tree gives `true`, the second gives `false`.

```text
        1                 1
      /   \             /   \
     2     2           2     2
    / \   / \           \     \
   3   4 4   3           3     3
```

**Pattern:** Tree DFS

**How to recognize it:** "Mirror" compares the left half with the right half. That is a comparison of two trees, as in P2, but crossed.

**Key idea:** Nodes `a` and `b` mirror each other when their values are equal, `a.left` mirrors `b.right`, and `a.right` mirrors `b.left`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l, TreeNode* r) : val(v), left(l), right(r) {}
};

TreeNode* node(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) {  // builds test trees
    static deque<TreeNode> pool;
    pool.emplace_back(v, l, r);
    return &pool.back();
}

class Solution {
    bool mirror(TreeNode* a, TreeNode* b) {
        if (!a || !b) return a == b;
        // outer pair first, then inner pair
        return a->val == b->val && mirror(a->left, b->right) && mirror(a->right, b->left);
    }
public:
    bool isSymmetric(TreeNode* root) {
        return !root || mirror(root->left, root->right);
    }
};

int main() {
    Solution s;
    assert(s.isSymmetric(node(1, node(2, node(3), node(4)), node(2, node(4), node(3)))));
    assert(!s.isSymmetric(node(1, node(2, nullptr, node(3)), node(2, nullptr, node(3)))));
    assert(s.isSymmetric(node(1)));
    assert(!s.isSymmetric(node(1, node(2), node(3))));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each node is in at most one compared pair. O(h) space.

**Edge cases:** one node; equal values but a wrong shape.

**Follow-up:** "Do it with a loop." Keep a queue of pairs. Pop a pair, check it, and push the outer pair and the inner pair.

### P5. Minimum Depth of Binary Tree ([LeetCode 111](https://leetcode.com/problems/minimum-depth-of-binary-tree/), Easy)

**Problem:** Return the number of nodes on the shortest path from the root down to a **leaf**.

**Example:** the tree below gives `3`, not 1. The root is not a leaf, so a path cannot stop there.

```text
    2
     \
      3
       \
        4
```

**Pattern:** Tree DFS

**How to recognize it:** "Depth" combines two subtrees, as in P1. The word "leaf" adds the trap.

**Key idea:** If a node has only one child, you must go through that child. Take the minimum only when both children exist.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l, TreeNode* r) : val(v), left(l), right(r) {}
};

TreeNode* node(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) {  // builds test trees
    static deque<TreeNode> pool;
    pool.emplace_back(v, l, r);
    return &pool.back();
}

class Solution {
public:
    int minDepth(TreeNode* root) {
        if (!root) return 0;
        // a missing child is not a leaf, so its 0 must not win the minimum
        if (!root->left) return 1 + minDepth(root->right);
        if (!root->right) return 1 + minDepth(root->left);
        return 1 + min(minDepth(root->left), minDepth(root->right));
    }
};

int main() {
    Solution s;
    assert(s.minDepth(node(2, nullptr, node(3, nullptr, node(4)))) == 3);
    assert(s.minDepth(node(3, node(9), node(20, node(15), node(7)))) == 2);
    assert(s.minDepth(nullptr) == 0);
    assert(s.minDepth(node(1, node(2))) == 2);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time and O(h) space.

**Edge cases:** an empty tree, and a root with one child.

**Follow-up:** "Can you stop early?" Use [BFS](04-tree-bfs-problems.md). The first leaf it meets is the shallowest one, so it need not visit the deeper levels.

### P6. Merge Two Binary Trees ([LeetCode 617](https://leetcode.com/problems/merge-two-binary-trees/), Easy)

**Problem:** Lay one tree over another. Where both have a node, add the values. Where only one has a node, keep that node.

**Example:**

```text
      t1           t2             merged
      1            2                3
     / \          / \             /   \
    3   2        1   3           4     5
   /              \   \         / \     \
  5                4   7       5   4     7
```

**Pattern:** Tree DFS

**How to recognize it:** Two trees are walked together, position by position, to build one result.

**Key idea:** If one side is empty, return the whole other subtree at once. Otherwise add the values and merge the two child pairs.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l, TreeNode* r) : val(v), left(l), right(r) {}
};

TreeNode* node(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) {  // builds test trees
    static deque<TreeNode> pool;
    pool.emplace_back(v, l, r);
    return &pool.back();
}

class Solution {
public:
    TreeNode* mergeTrees(TreeNode* root1, TreeNode* root2) {
        if (!root1) return root2;  // nothing to add: reuse the whole subtree
        if (!root2) return root1;
        root1->val += root2->val;
        root1->left = mergeTrees(root1->left, root2->left);
        root1->right = mergeTrees(root1->right, root2->right);
        return root1;
    }
};

int main() {
    Solution s;
    TreeNode* a = node(1, node(3, node(5)), node(2));
    TreeNode* b = node(2, node(1, nullptr, node(4)), node(3, nullptr, node(7)));
    TreeNode* m = s.mergeTrees(a, b);
    assert(m->val == 3 && m->left->val == 4 && m->right->val == 5);
    assert(m->left->left->val == 5 && m->left->right->val == 4 && m->right->right->val == 7);
    assert(s.mergeTrees(nullptr, nullptr) == nullptr);
    TreeNode* only = node(9);
    assert(s.mergeTrees(nullptr, only) == only);
    cout << "All tests passed\n";
}
```

**Complexity:** O(min(n, m)) time, because the walk goes deeper only where both trees have a node. O(h) space, where h is the smaller height.

**Follow-up:** "The inputs must not change." Create a new node for every position, and copy the lonely subtrees too. That costs O(n + m) time and space.

### P7. Path Sum ([LeetCode 112](https://leetcode.com/problems/path-sum/), Easy)

**Problem:** Is there a root-to-leaf path whose values add up to `targetSum`?

**Example:** with `targetSum = 17` the answer is `true`, from 5, 8, 4. With 13 it is `false`: 5 + 8 = 13, but 8 is not a leaf.

```text
        5
      /   \
     4     8
    /     / \
   11    13  4
```

**Pattern:** Tree DFS

**How to recognize it:** "Root-to-leaf path" and "sum". What a node needs to know is what happened **above** it, so go top-down.

**Key idea:** Pass down what is still missing. Subtract the value of each node. At a leaf, check that the missing part equals the leaf.

**Dry run:** `targetSum = 17`.

| Node | Missing on arrival | Leaf? | Result |
|---|---|---|---|
| 5 | 17 | no | go down |
| 4 (left) | 12 | no | go down |
| 11 | 8 | yes, 11 is not 8 | `false` |
| 8 | 12 | no | go down |
| 13 | 4 | yes, 13 is not 4 | `false` |
| 4 (right) | 4 | yes, equal | `true` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l, TreeNode* r) : val(v), left(l), right(r) {}
};

TreeNode* node(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) {  // builds test trees
    static deque<TreeNode> pool;
    pool.emplace_back(v, l, r);
    return &pool.back();
}

class Solution {
public:
    bool hasPathSum(TreeNode* root, int targetSum) {
        if (!root) return false;  // an empty place is not a path
        if (!root->left && !root->right) return root->val == targetSum;
        int missing = targetSum - root->val;
        return hasPathSum(root->left, missing) || hasPathSum(root->right, missing);
    }
};

int main() {
    Solution s;
    TreeNode* t = node(5, node(4, node(11)), node(8, node(13), node(4)));
    assert(s.hasPathSum(t, 17));
    assert(!s.hasPathSum(t, 13));  // the path 5, 8 does not end at a leaf
    assert(!s.hasPathSum(nullptr, 0));
    assert(s.hasPathSum(node(-2, nullptr, node(-3)), -5));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time and O(h) space.

**Edge cases:** an empty tree with target 0 is `false`. Values may be negative, so you cannot stop early when the sum passes the target.

### P8. Binary Tree Paths ([LeetCode 257](https://leetcode.com/problems/binary-tree-paths/), Easy)

**Problem:** Return every root-to-leaf path as a string such as `"1->2->5"`, in any order.

**Example:** the tree below gives `["1->2->5", "1->3"]`.

```text
      1
     / \
    2   3
     \
      5
```

**Pattern:** Tree DFS

**How to recognize it:** "All root-to-leaf paths". Each node must know the path above it, so pass the path down.

**Key idea:** Pass the string **by value**. Each call gets its own copy, so a sibling never sees your changes. At a leaf, save the string.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l, TreeNode* r) : val(v), left(l), right(r) {}
};

TreeNode* node(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) {  // builds test trees
    static deque<TreeNode> pool;
    pool.emplace_back(v, l, r);
    return &pool.back();
}

class Solution {
    void walk(TreeNode* root, string path, vector<string>& result) {  // path is a copy
        path += to_string(root->val);
        if (!root->left && !root->right) {
            result.push_back(path);
            return;
        }
        path += "->";
        if (root->left) walk(root->left, path, result);
        if (root->right) walk(root->right, path, result);
    }
public:
    vector<string> binaryTreePaths(TreeNode* root) {
        vector<string> result;
        if (root) walk(root, "", result);
        return result;
    }
};

int main() {
    Solution s;
    auto paths = s.binaryTreePaths(node(1, node(2, nullptr, node(5)), node(3)));
    assert((paths == vector<string>{"1->2->5", "1->3"}));
    assert((s.binaryTreePaths(node(7)) == vector<string>{"7"}));
    assert((s.binaryTreePaths(node(-1, node(10))) == vector<string>{"-1->10"}));
    assert(s.binaryTreePaths(nullptr).empty());
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * h) time in the worst case, because strings of length about h are copied at the nodes. Besides the output, the copies on the call stack take O(h^2) space.

**Follow-up:** "Avoid the copies." Keep one shared list, push on entry and pop on exit. P9 shows this.

### P9. Root to node path (Classic, Easy)

**Problem:** All values in a tree are different. Return the values on the path from the root down to the node with value `target`. Return an empty list if there is no such node.

**Example:** in the tree of section 1, `target = 5` gives `[1, 2, 5]`.

**Pattern:** Tree DFS

**How to recognize it:** You need the path itself, not only a yes or no. And you do not know which branch holds the target.

**Key idea:** Push the node on entry. If it is the target, or a child finds the target, return `true` and keep it. Otherwise pop it, because it is not on the path. Pushing, trying and undoing is [backtracking](../06-recursion-backtracking-greedy/02-backtracking-subsets.md).

**Dry run:** `target = 5`.

| Step | Action | Path |
|---|---|---|
| 1 | enter 1 | `[1]` |
| 2 | enter 2 | `[1, 2]` |
| 3 | enter 4 | `[1, 2, 4]` |
| 4 | 4 has nothing below it, so pop it | `[1, 2]` |
| 5 | enter 5, the target | `[1, 2, 5]` |
| 6 | return `true` all the way up, so node 3 is never visited | `[1, 2, 5]` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l, TreeNode* r) : val(v), left(l), right(r) {}
};

TreeNode* node(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) {  // builds test trees
    static deque<TreeNode> pool;
    pool.emplace_back(v, l, r);
    return &pool.back();
}

bool findPath(TreeNode* root, int target, vector<int>& path) {
    if (!root) return false;
    path.push_back(root->val);
    if (root->val == target || findPath(root->left, target, path) || findPath(root->right, target, path))
        return true;
    path.pop_back();  // the target is not below this node
    return false;
}

vector<int> rootToNode(TreeNode* root, int target) {
    vector<int> path;
    findPath(root, target, path);
    return path;
}

int main() {
    TreeNode* t = node(1, node(2, node(4), node(5)), node(3));
    assert((rootToNode(t, 5) == vector<int>{1, 2, 5}));
    assert((rootToNode(t, 1) == vector<int>{1}));
    assert((rootToNode(t, 3) == vector<int>{1, 3}));  // the whole left side was popped
    assert(rootToNode(t, 9).empty());
    assert(rootToNode(nullptr, 1).empty());
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each node is entered at most once. O(h) space for the stack and the path.

**Follow-up:** "Find the LCA with this." Build the paths to both nodes. The last value they share is the LCA.

### P10. Children Sum Property (Classic, Easy)

**Problem:** Check that every node with children has a value equal to the sum of its children's values. A missing child counts as 0. Leaves always pass.

**Example:** this tree gives `true`: 10 = 8 + 2, 8 = 3 + 5 and 2 = 0 + 2.

```text
      10
     /  \
    8    2
   / \    \
  3   5    2
```

**Pattern:** Tree DFS

**How to recognize it:** The rule talks only about a node and its own children. "Every node" means: check it at each node.

**Key idea:** A tree passes when the root passes and both subtrees pass.

A common follow-up is to **change** a tree with non-negative values so that it passes, where you may only increase values. On the way down, if the children add up to less than the node, raise each child to the node's value. On the way up, set the node to the sum of its children. Values only grow, so that sum is never below the node's own value.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l, TreeNode* r) : val(v), left(l), right(r) {}
};

TreeNode* node(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) {  // builds test trees
    static deque<TreeNode> pool;
    pool.emplace_back(v, l, r);
    return &pool.back();
}

long long valueOf(TreeNode* root) { return root ? root->val : 0; }

bool hasChildrenSum(TreeNode* root) {
    if (!root || (!root->left && !root->right)) return true;
    return root->val == valueOf(root->left) + valueOf(root->right)
        && hasChildrenSum(root->left) && hasChildrenSum(root->right);
}

// Follow-up. Values must be non-negative, and the final sums must fit in int.
void makeChildrenSum(TreeNode* root) {
    if (!root || (!root->left && !root->right)) return;
    if (valueOf(root->left) + valueOf(root->right) < root->val) {  // raise now, sum later
        if (root->left) root->left->val = root->val;
        if (root->right) root->right->val = root->val;
    }
    makeChildrenSum(root->left);
    makeChildrenSum(root->right);
    root->val = (int)(valueOf(root->left) + valueOf(root->right));
}

int main() {
    assert(hasChildrenSum(node(10, node(8, node(3), node(5)), node(2, nullptr, node(2)))));
    assert(!hasChildrenSum(node(10, node(8, node(3), node(4)), node(2))));  // fails lower down
    assert(hasChildrenSum(nullptr) && hasChildrenSum(node(7)));

    TreeNode* t = node(50, node(7, node(3), node(5)), node(2, node(1), node(30)));
    makeChildrenSum(t);
    assert(hasChildrenSum(t));
    assert(t->left->val == 100 && t->right->val == 100 && t->val == 200);
    TreeNode* small = node(1, node(3), node(4));
    makeChildrenSum(small);
    assert(small->val == 7);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time and O(h) space, for both functions.

**Edge cases:** a node with one child, an empty tree, and a failure far below the root.

### P11. Diameter of Binary Tree ([LeetCode 543](https://leetcode.com/problems/diameter-of-binary-tree/), Easy)

**Problem:** Return the number of **edges** on the longest path between any two nodes. The path does not need to pass through the root.

**Example:** in the tree of section 1 the answer is `3`, for the path 4, 2, 1, 3.

**Pattern:** Tree DFS

**How to recognize it:** "Longest path between any two nodes". The best path can bend at any node, so the answer is not simply what the root returns.

**Brute force:** At every node, call a separate height function on both sides. Each call walks the whole subtree, so a chain costs O(n^2).

**Key idea:** The longest path that bends at a node has `height(left) + height(right)` edges. Compute heights bottom-up, and update a global best on the way.

**Dry run:** on the tree of section 1.

| Node | Left height | Right height | Bent path | best | Returns |
|---|---|---|---|---|---|
| 4 | 0 | 0 | 0 | 0 | 1 |
| 5 | 0 | 0 | 0 | 0 | 1 |
| 2 | 1 | 1 | 2 | 2 | 2 |
| 3 | 0 | 0 | 0 | 2 | 1 |
| 1 | 2 | 1 | 3 | 3 | 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l, TreeNode* r) : val(v), left(l), right(r) {}
};

TreeNode* node(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) {  // builds test trees
    static deque<TreeNode> pool;
    pool.emplace_back(v, l, r);
    return &pool.back();
}

class Solution {
    int height(TreeNode* root, int& best) {
        if (!root) return 0;
        int left = height(root->left, best);
        int right = height(root->right, best);
        best = max(best, left + right);  // the longest path whose highest node is this one
        return 1 + max(left, right);     // a parent can extend only one side
    }
public:
    int diameterOfBinaryTree(TreeNode* root) {
        int best = 0;
        height(root, best);
        return best;
    }
};

int main() {
    Solution s;
    assert(s.diameterOfBinaryTree(node(1, node(2, node(4), node(5)), node(3))) == 3);
    assert(s.diameterOfBinaryTree(node(1)) == 0);
    // The longest path bends at node 2 and does not pass through the root.
    TreeNode* t = node(1, node(2, node(3, node(4)), node(5, nullptr, node(6))));
    assert(s.diameterOfBinaryTree(t) == 4);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because heights are computed once. O(h) space.

**Edge cases:** one node gives 0. Do not mix up edges and nodes.

### P12. Balanced Binary Tree ([LeetCode 110](https://leetcode.com/problems/balanced-binary-tree/), Easy)

**Problem:** A tree is balanced when, at **every** node, the heights of the two subtrees differ by at most 1. Check this.

**Example:** `[3,9,20,null,null,15,7]` is balanced. The chain 1, 2, 3 is not, because the root has heights 2 and 0.

**Pattern:** Tree DFS

**How to recognize it:** A rule about heights at every node. You need two facts from each child: its height, and whether it already failed.

**Brute force:** At each node, compute both heights with a separate function, then check the children. A node is measured again for each of its ancestors, so the cost can reach O(n * h).

**Key idea:** Pack both facts into one number. Return the height, or `-1` for "already unbalanced".

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l, TreeNode* r) : val(v), left(l), right(r) {}
};

TreeNode* node(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) {  // builds test trees
    static deque<TreeNode> pool;
    pool.emplace_back(v, l, r);
    return &pool.back();
}

class Solution {
    int height(TreeNode* root) {  // -1 means: something below is unbalanced
        if (!root) return 0;
        int left = height(root->left);
        if (left < 0) return -1;
        int right = height(root->right);
        if (right < 0 || abs(left - right) > 1) return -1;
        return 1 + max(left, right);
    }
public:
    bool isBalanced(TreeNode* root) {
        return height(root) >= 0;
    }
};

int main() {
    Solution s;
    assert(s.isBalanced(node(3, node(9), node(20, node(15), node(7)))));
    assert(!s.isBalanced(node(1, node(2, node(3)))));
    assert(s.isBalanced(nullptr));
    // Both sides of the root have height 3, but each side is a chain.
    TreeNode* t = node(1, node(2, node(3, node(4))), node(5, nullptr, node(6, nullptr, node(7))));
    assert(!s.isBalanced(t));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each node is visited once. O(h) space.

**Edge cases:** an empty tree is balanced. Checking only the root is wrong.

### P13. Subtree of Another Tree ([LeetCode 572](https://leetcode.com/problems/subtree-of-another-tree/), Easy)

**Problem:** Is there a node in `root` whose whole subtree is identical to the tree `subRoot`?

**Example:** `root = [3,4,5,1,2]` and `subRoot = [4,1,2]` give `true`. If node 2 in `root` had a child, the answer would be `false`, because the subtree must match all the way down.

**Pattern:** Tree DFS

**How to recognize it:** "Subtree" plus "identical". You know how to compare two trees (P2). The only new question is where to start.

**Key idea:** Try every node of `root` as the starting point, and run the same-tree check there.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l, TreeNode* r) : val(v), left(l), right(r) {}
};

TreeNode* node(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) {  // builds test trees
    static deque<TreeNode> pool;
    pool.emplace_back(v, l, r);
    return &pool.back();
}

class Solution {
    bool same(TreeNode* a, TreeNode* b) {
        if (!a || !b) return a == b;
        return a->val == b->val && same(a->left, b->left) && same(a->right, b->right);
    }
public:
    bool isSubtree(TreeNode* root, TreeNode* subRoot) {
        if (!root) return !subRoot;
        return same(root, subRoot) || isSubtree(root->left, subRoot) || isSubtree(root->right, subRoot);
    }
};

int main() {
    Solution s;
    TreeNode* sub = node(4, node(1), node(2));
    assert(s.isSubtree(node(3, node(4, node(1), node(2)), node(5)), sub));
    assert(!s.isSubtree(node(3, node(4, node(1), node(2, node(0))), node(5)), sub));  // extra node
    assert(s.isSubtree(node(1, node(1)), node(1)));  // the first start fails, a lower one works
    assert(!s.isSubtree(node(12), node(2)));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * m) time in the worst case, for trees of n and m nodes. O(h) space, where h is the height of `root`.

**Follow-up:** "Do it in O(n + m)." Write both trees as strings in preorder (node, then left subtree, then right subtree), with a marker for every empty child, and a separator **before** every value, so that 2 does not match inside 12. Then search one string in the other with [KMP](../10-string-algorithms/02-kmp.md).

### P14. Count Good Nodes in Binary Tree ([LeetCode 1448](https://leetcode.com/problems/count-good-nodes-in-binary-tree/), Medium)

**Problem:** A node is **good** when no node on the path from the root to it has a larger value. Count the good nodes.

**Example:** this tree gives `4`. The good nodes are the root, the lower 3, the 4 and the 5.

```text
        3
      /   \
     1     4
    /     / \
   3     1   5
```

**Pattern:** Tree DFS

**How to recognize it:** "On the path from the root to X". Only ancestors matter, so go top-down.

**Brute force:** For each node, walk up through all its ancestors. That is O(n * h), up to O(n^2).

**Key idea:** Pass down the largest value seen so far. A node is good when its value is at least that large. The function also returns a count, so this mixes both directions.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l, TreeNode* r) : val(v), left(l), right(r) {}
};

TreeNode* node(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) {  // builds test trees
    static deque<TreeNode> pool;
    pool.emplace_back(v, l, r);
    return &pool.back();
}

class Solution {
    int count(TreeNode* root, int largestAbove) {
        if (!root) return 0;
        int good = root->val >= largestAbove ? 1 : 0;  // equal values still count
        int largest = max(largestAbove, root->val);
        return good + count(root->left, largest) + count(root->right, largest);
    }
public:
    int goodNodes(TreeNode* root) {
        return count(root, INT_MIN);
    }
};

int main() {
    Solution s;
    assert(s.goodNodes(node(3, node(1, node(3)), node(4, node(1), node(5)))) == 4);
    assert(s.goodNodes(node(1)) == 1);
    assert(s.goodNodes(node(-1, node(-5), node(-1))) == 2);  // negative values
    assert(s.goodNodes(node(9, node(3, node(6)))) == 1);     // 6 beats its parent, not 9
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time and O(h) space.

**Edge cases:** the root is always good. Negative values break a starting maximum of 0.

### P15. Path Sum II ([LeetCode 113](https://leetcode.com/problems/path-sum-ii/), Medium)

**Problem:** Return **all** root-to-leaf paths whose values add up to `targetSum`.

**Example:** with `targetSum = 16` the answer is `[[5,4,7], [5,8,3]]`.

```text
        5
      /   \
     4     8
    /     / \
   7     3   4
```

**Pattern:** Tree DFS

**How to recognize it:** "All root-to-leaf paths" with a condition. You need the sum so far and the list of values so far.

**Key idea:** Use one shared list. Push on entry and pop on exit, so the list always equals the current path. Copy it only when a path qualifies.

**Dry run:** `targetSum = 16`.

| Action | Path | Missing after this node |
|---|---|---|
| enter 5 | `[5]` | 11 |
| enter 4 | `[5, 4]` | 7 |
| enter 7, a leaf | `[5, 4, 7]` | 0, save a copy |
| leave 7 and 4, enter 8 | `[5, 8]` | 3 |
| enter 3, a leaf | `[5, 8, 3]` | 0, save a copy |
| leave 3, enter 4, a leaf | `[5, 8, 4]` | -1, nothing to save |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l, TreeNode* r) : val(v), left(l), right(r) {}
};

TreeNode* node(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) {  // builds test trees
    static deque<TreeNode> pool;
    pool.emplace_back(v, l, r);
    return &pool.back();
}

class Solution {
    void walk(TreeNode* root, int missing, vector<int>& path, vector<vector<int>>& result) {
        if (!root) return;
        path.push_back(root->val);
        missing -= root->val;
        if (!root->left && !root->right && missing == 0) result.push_back(path);
        walk(root->left, missing, path, result);
        walk(root->right, missing, path, result);
        path.pop_back();  // undo, so that the sibling starts from a clean path
    }
public:
    vector<vector<int>> pathSum(TreeNode* root, int targetSum) {
        vector<int> path;
        vector<vector<int>> result;
        walk(root, targetSum, path, result);
        return result;
    }
};

int main() {
    Solution s;
    TreeNode* t = node(5, node(4, node(7)), node(8, node(3), node(4)));
    assert((s.pathSum(t, 16) == vector<vector<int>>{{5, 4, 7}, {5, 8, 3}}));
    assert(s.pathSum(t, 9).empty());  // 5 + 4 does not end at a leaf
    assert(s.pathSum(nullptr, 0).empty());
    assert((s.pathSum(node(1, node(-1)), 0) == vector<vector<int>>{{1, -1}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * h) time in the worst case: O(n) for the walk, plus up to h steps to copy each saved path. O(h) space besides the output.

**Edge cases:** do not `return` early after saving a leaf, or you skip the `pop_back`.

### P16. Sum Root to Leaf Numbers ([LeetCode 129](https://leetcode.com/problems/sum-root-to-leaf-numbers/), Medium)

**Problem:** Every value is a digit from 0 to 9. Each root-to-leaf path spells a number. Return the sum of all these numbers. The tree depth is at most 10, and the answer fits in a 32-bit integer.

**Example:** this tree gives `1026`, which is 495 + 491 + 40.

```text
        4
       / \
      9   0
     / \
    5   1
```

**Pattern:** Tree DFS

**How to recognize it:** A number is built along the path from the root. The value at a node depends only on what is above it.

**Key idea:** Pass the number down: `number * 10 + digit`. A leaf returns its number. Other nodes return the sum of their children.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l, TreeNode* r) : val(v), left(l), right(r) {}
};

TreeNode* node(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) {  // builds test trees
    static deque<TreeNode> pool;
    pool.emplace_back(v, l, r);
    return &pool.back();
}

class Solution {
    int walk(TreeNode* root, int number) {
        if (!root) return 0;  // a missing child adds no number
        number = number * 10 + root->val;
        if (!root->left && !root->right) return number;
        return walk(root->left, number) + walk(root->right, number);
    }
public:
    int sumNumbers(TreeNode* root) {
        return walk(root, 0);
    }
};

int main() {
    Solution s;
    assert(s.sumNumbers(node(4, node(9, node(5), node(1)), node(0))) == 1026);
    assert(s.sumNumbers(node(0)) == 0);
    assert(s.sumNumbers(node(0, node(1))) == 1);  // the number "01"
    assert(s.sumNumbers(node(1, nullptr, node(0))) == 10);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time and O(h) space.

**Edge cases:** return `number` only at a real leaf. Returning it at an empty child counts leaves twice and counts half-finished paths.

### P17. Maximum Difference Between Node and Ancestor ([LeetCode 1026](https://leetcode.com/problems/maximum-difference-between-node-and-ancestor/), Medium)

**Problem:** Find the largest `|a - b|`, where `a` and `b` are the values of two nodes and one is an ancestor of the other. The tree has at least 2 nodes.

**Example:** this tree gives `7`, from 8 and its descendant 1.

```text
        8
      /   \
     3     10
    / \      \
   1   6      14
```

**Pattern:** Tree DFS

**How to recognize it:** "Ancestor" means both nodes lie on one downward path.

**Brute force:** Compare every node with every ancestor: O(n * h), up to O(n^2).

**Key idea:** On one root-to-leaf path, any two nodes are ancestor and descendant. So the best difference on that path is its maximum minus its minimum. Pass both down.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l, TreeNode* r) : val(v), left(l), right(r) {}
};

TreeNode* node(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) {  // builds test trees
    static deque<TreeNode> pool;
    pool.emplace_back(v, l, r);
    return &pool.back();
}

class Solution {
    int walk(TreeNode* root, int low, int high) {
        if (!root) return high - low;  // the path above is complete
        low = min(low, root->val);
        high = max(high, root->val);
        return max(walk(root->left, low, high), walk(root->right, low, high));
    }
public:
    int maxAncestorDiff(TreeNode* root) {
        return walk(root, root->val, root->val);
    }
};

int main() {
    Solution s;
    assert(s.maxAncestorDiff(node(8, node(3, node(1), node(6)), node(10, nullptr, node(14)))) == 7);
    assert(s.maxAncestorDiff(node(2, node(2))) == 0);
    assert(s.maxAncestorDiff(node(5, node(1), node(9))) == 4);  // 1 and 9 are not related
    assert(s.maxAncestorDiff(node(1, nullptr, node(9, node(4)))) == 8);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time and O(h) space.

**Edge cases:** the difference of two nodes in **different** branches does not count.

### P18. Most Frequent Subtree Sum ([LeetCode 508](https://leetcode.com/problems/most-frequent-subtree-sum/), Medium)

**Problem:** Each node has a subtree sum: the total of all values in its subtree. Return the sum that appears most often. If several tie, return all of them in any order.

**Example:** root 5 with children 2 and -5 gives `[2]`. The three sums are 2, -5 and 5 + 2 - 5 = 2.

**Pattern:** Tree DFS, Frequency counting

**How to recognize it:** "Subtree sum" for every node is the plainest bottom-up value. "Most frequent" adds a counting [hash map](../02-arrays-strings-hashing/03-hash-tables-from-zero.md).

**Brute force:** Add up every subtree separately: O(n * h) time.

**Key idea:** One postorder walk (children before parent) produces every subtree sum exactly once. Count each sum as it appears.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l, TreeNode* r) : val(v), left(l), right(r) {}
};

TreeNode* node(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) {  // builds test trees
    static deque<TreeNode> pool;
    pool.emplace_back(v, l, r);
    return &pool.back();
}

class Solution {
    int total(TreeNode* root, unordered_map<int, int>& count, int& best) {
        if (!root) return 0;
        // at most 10^4 nodes of size at most 10^5, so every sum fits in int
        int sum = root->val + total(root->left, count, best) + total(root->right, count, best);
        best = max(best, ++count[sum]);
        return sum;
    }
public:
    vector<int> findFrequentTreeSum(TreeNode* root) {
        unordered_map<int, int> count;
        int best = 0;
        total(root, count, best);
        vector<int> result;
        for (auto& [sum, times] : count)
            if (times == best) result.push_back(sum);
        return result;
    }
};

vector<int> sorted(vector<int> v) {
    sort(v.begin(), v.end());
    return v;
}

int main() {
    Solution s;
    assert((s.findFrequentTreeSum(node(5, node(2), node(-5))) == vector<int>{2}));
    assert((sorted(s.findFrequentTreeSum(node(5, node(2), node(-3)))) == vector<int>{-3, 2, 4}));
    assert((s.findFrequentTreeSum(node(0)) == vector<int>{0}));
    assert((s.findFrequentTreeSum(node(0, node(0), node(0))) == vector<int>{0}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time on average, because each node does one hash map update. O(n) space for the map and the stack.

**Edge cases:** all sums different, so all of them are returned.

### P19. Lowest Common Ancestor of a Binary Tree ([LeetCode 236](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/), Medium)

**Problem:** Given two different nodes `p` and `q` that are both in the tree, return their lowest common ancestor. A node counts as its own ancestor.

**Example:** in the tree of section 6, `p = 6` and `q = 2` give `5`.

**Pattern:** Tree DFS, Lowest common ancestor

**How to recognize it:** You get two nodes and must find their "lowest common ancestor". There are no parent pointers, so you search from the root, and each subtree reports which of `p` and `q` it holds.

**Brute force:** Build both root-to-node paths (P9) and take the last shared node. It is also O(n), but it needs two searches and two lists.

**Key idea:** Let each call report what it found. It returns empty if its subtree holds neither node. It returns `p` or `q` if it found one of them, and the LCA once both are found. If both sides of a node report something, one target is on each side, so this node is the LCA.

**Why stopping at `p` is safe:** say the current node is `p`. If `q` is below it, then `p` is the answer. If `q` is elsewhere, then `p` is the correct thing to report upwards.

**Dry run:** `p = 6`, `q = 2`.

| Call on | Left reports | Right reports | Returns |
|---|---|---|---|
| 6 | not searched | not searched | 6, it is `p` |
| 2 | not searched | not searched | 2, it is `q` |
| 5 | 6 | 2 | 5, both sides report |
| 0 | empty | empty | empty |
| 8 | empty | empty | empty |
| 1 | empty | empty | empty |
| 3 | 5 | empty | 5 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l, TreeNode* r) : val(v), left(l), right(r) {}
};

TreeNode* node(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) {  // builds test trees
    static deque<TreeNode> pool;
    pool.emplace_back(v, l, r);
    return &pool.back();
}

class Solution {
public:
    TreeNode* lowestCommonAncestor(TreeNode* root, TreeNode* p, TreeNode* q) {
        if (!root || root == p || root == q) return root;
        TreeNode* left = lowestCommonAncestor(root->left, p, q);
        TreeNode* right = lowestCommonAncestor(root->right, p, q);
        if (left && right) return root;  // one target on each side: the paths split here
        return left ? left : right;      // pass up whatever was found
    }
};

int main() {
    Solution s;
    TreeNode *six = node(6), *two = node(2), *eight = node(8);
    TreeNode* five = node(5, six, two);
    TreeNode* root = node(3, five, node(1, node(0), eight));
    assert(s.lowestCommonAncestor(root, six, two) == five);
    assert(s.lowestCommonAncestor(root, six, eight) == root);
    assert(s.lowestCommonAncestor(root, five, two) == five);  // one is above the other
    assert(s.lowestCommonAncestor(root, root, eight) == root);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each node is visited at most once. O(h) space.

**Edge cases:** one node is the ancestor of the other; one node is the root. Compare pointers, so equal values cannot confuse you.

**Follow-up:** "What if `p` or `q` may be missing?" This code would return the one that exists. Then you must not stop at a match. Search the whole tree, count the targets found, and return the answer only if the count is 2. This is LeetCode 1644 (Premium).

### P20. Lowest Common Ancestor of a Binary Tree III ([LeetCode 1650](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree-iii/), Medium, Premium)

**Problem:** Every node has a `parent` pointer. Given only two different nodes `p` and `q` of one tree, return their lowest common ancestor.

**Example:** in the tree of section 6, `p = 6` and `q = 1` give `3`.

**Pattern:** Lowest common ancestor

**How to recognize it:** Parent pointers, and no root is given. Walking upwards from a node is walking along a linked list.

**Brute force:** Store all ancestors of `p` in a hash set, then walk up from `q` until you hit the set. O(h) time on average, but also O(h) space.

**Key idea:** The two upward chains are two linked lists that join at the LCA. Walk one pointer from each node. When a pointer passes the root, restart it at the **other** node. Both then travel the same total distance.

**Why they meet:** say `p` is `a` steps below the LCA, `q` is `b` steps below it, and the chain from the LCA to the end has `c` nodes. The first pointer reaches the LCA the second time after `a + c + b` moves. The second pointer needs `b + c + a`. These are equal.

**Dry run:** `p = 6`, `q = 1`.

| Move | First pointer | Second pointer |
|---|---|---|
| 0 | 6 | 1 |
| 1 | 5 | 3 |
| 2 | 3 | 6, restarted at `p` |
| 3 | 1, restarted at `q` | 5 |
| 4 | 3 | 3, they meet |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Node {
public:
    int val;
    Node* left;
    Node* right;
    Node* parent;
};

class Solution {
public:
    Node* lowestCommonAncestor(Node* p, Node* q) {
        Node *a = p, *b = q;
        while (a != b) {
            a = a->parent ? a->parent : q;  // past the root: walk the other chain
            b = b->parent ? b->parent : p;
        }
        return a;
    }
};

int main() {
    Solution s;
    // The algorithm only reads parent pointers, so the child pointers stay empty.
    Node three{3, nullptr, nullptr, nullptr};
    Node five{5, nullptr, nullptr, &three}, one{1, nullptr, nullptr, &three};
    Node six{6, nullptr, nullptr, &five}, two{2, nullptr, nullptr, &five};
    assert(s.lowestCommonAncestor(&six, &one) == &three);  // different depths
    assert(s.lowestCommonAncestor(&six, &two) == &five);   // same depth
    assert(s.lowestCommonAncestor(&six, &five) == &five);  // one is above the other
    assert(s.lowestCommonAncestor(&three, &two) == &three);
    cout << "All tests passed\n";
}
```

**Complexity:** O(h) time, because each pointer walks at most both chains once. O(1) space.

**Edge cases:** one node is the root. The method relies on both nodes being in one tree, so that the chains join. The same trick solves [Intersection of Two Linked Lists](https://leetcode.com/problems/intersection-of-two-linked-lists/) (LeetCode 160).

### P21. Flatten Binary Tree to Linked List ([LeetCode 114](https://leetcode.com/problems/flatten-binary-tree-to-linked-list/), Medium)

**Problem:** Rearrange the nodes into a chain that follows preorder (node, then left subtree, then right subtree). Use the `right` pointers, and set every `left` pointer to empty.

**Example:**

```text
        1
      /   \
     2     5      -->    1 -> 2 -> 3 -> 4 -> 5 -> 6   (along right pointers)
    / \     \
   3   4     6
```

**Pattern:** Tree DFS, Linked list manipulation

**How to recognize it:** You must rewire the tree itself in a traversal order.

**Brute force:** Save the preorder in a vector, then relink. Simple, but O(n) extra space.

**Key idea:** Build the chain from its **end**. Visit right subtree, then left subtree, then the node. Keep `head`, the chain built so far, and put each node in front of it. Going forwards instead would overwrite a `right` pointer before you had visited it.

**Dry run:** on the example.

| Node attached | Chain starting at `head` |
|---|---|
| 6 | 6 |
| 5 | 5, 6 |
| 4 | 4, 5, 6 |
| 3 | 3, 4, 5, 6 |
| 2 | 2, 3, 4, 5, 6 |
| 1 | 1, 2, 3, 4, 5, 6 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l, TreeNode* r) : val(v), left(l), right(r) {}
};

TreeNode* node(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) {  // builds test trees
    static deque<TreeNode> pool;
    pool.emplace_back(v, l, r);
    return &pool.back();
}

class Solution {
    void build(TreeNode* root, TreeNode*& head) {
        if (!root) return;
        build(root->right, head);  // the back of the chain comes first
        build(root->left, head);
        root->right = head;        // safe: the old right subtree is already in the chain
        root->left = nullptr;
        head = root;
    }
public:
    void flatten(TreeNode* root) {
        TreeNode* head = nullptr;
        build(root, head);
    }
    // Follow-up: no recursion and O(1) extra space.
    void flattenInPlace(TreeNode* root) {
        for (TreeNode* cur = root; cur; cur = cur->right) {
            if (!cur->left) continue;
            TreeNode* tail = cur->left;
            while (tail->right) tail = tail->right;
            tail->right = cur->right;  // the right subtree must come after the left one
            cur->right = cur->left;
            cur->left = nullptr;
        }
    }
};

vector<int> chain(TreeNode* head) {
    vector<int> values;
    for (; head; head = head->right) {
        assert(!head->left);
        values.push_back(head->val);
    }
    return values;
}

TreeNode* sample() { return node(1, node(2, node(3), node(4)), node(5, nullptr, node(6))); }

int main() {
    Solution s;
    TreeNode* a = sample();
    s.flatten(a);
    assert((chain(a) == vector<int>{1, 2, 3, 4, 5, 6}));
    TreeNode* b = sample();
    s.flattenInPlace(b);
    assert(chain(b) == chain(a));
    s.flatten(nullptr);
    TreeNode* c = node(1, node(2, nullptr, node(3)));  // a zigzag
    s.flattenInPlace(c);
    assert((chain(c) == vector<int>{1, 2, 3}));
    cout << "All tests passed\n";
}
```

**Complexity:** both methods take O(n) time. In the loop, the searches for `tail` walk each right edge at most once in total. The recursive method uses O(h) space, the loop O(1).

**Edge cases:** an empty tree, and a tree that is already a chain.

### P22. Longest Univalue Path ([LeetCode 687](https://leetcode.com/problems/longest-univalue-path/), Medium)

**Problem:** Return the number of edges on the longest path in which all nodes have the same value. The path may start and end anywhere.

**Example:** this tree gives `2`, for the path of three 5s on the right.

```text
        5
      /   \
     4     5
    / \     \
   1   1     5
```

**Pattern:** Tree DFS

**How to recognize it:** "Longest path" that need not pass through the root. This is the diameter with a rule on the edges.

**Key idea:** An arm now counts only edges between equal values. If a child has another value, the arm on that side is 0. Record `left + right`, and return the longer arm.

**Dry run:** on the example, in the order in which the nodes finish.

| Node | Left arm | Right arm | Bent path | best | Returns |
|---|---|---|---|---|---|
| 1 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 0 | 0 | 0 |
| 4 | 0, child differs | 0, child differs | 0 | 0 | 0 |
| 5, bottom | 0 | 0 | 0 | 0 | 0 |
| 5, right child | 0 | 1 | 1 | 1 | 1 |
| 5, root | 0, child differs | 2 | 2 | 2 | 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l, TreeNode* r) : val(v), left(l), right(r) {}
};

TreeNode* node(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) {  // builds test trees
    static deque<TreeNode> pool;
    pool.emplace_back(v, l, r);
    return &pool.back();
}

class Solution {
    int arm(TreeNode* root, int& best) {
        if (!root) return 0;
        int left = arm(root->left, best);  // always recurse: the best path may be far below
        int right = arm(root->right, best);
        left = (root->left && root->left->val == root->val) ? left + 1 : 0;
        right = (root->right && root->right->val == root->val) ? right + 1 : 0;
        best = max(best, left + right);
        return max(left, right);
    }
public:
    int longestUnivaluePath(TreeNode* root) {
        int best = 0;
        arm(root, best);
        return best;
    }
};

int main() {
    Solution s;
    assert(s.longestUnivaluePath(node(5, node(4, node(1), node(1)), node(5, nullptr, node(5)))) == 2);
    assert(s.longestUnivaluePath(nullptr) == 0);
    // The best path bends at a 2, below a root with another value.
    assert(s.longestUnivaluePath(node(1, node(2, node(2), node(2)), node(3))) == 2);
    assert(s.longestUnivaluePath(node(7, node(7), node(7))) == 2);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time and O(h) space.

**Edge cases:** an empty tree and a single node both give 0.

### P23. Distribute Coins in Binary Tree ([LeetCode 979](https://leetcode.com/problems/distribute-coins-in-binary-tree/), Medium)

**Problem:** A tree has `n` nodes and `n` coins in total. One move takes one coin across one edge. Find the fewest moves so that every node has exactly one coin.

**Example:** `[0,3,0]` gives `3`.

```text
      0        The left child has 2 spare coins: 2 moves up.
     / \       The right child needs 1: 1 move down.
    3   0
```

**Pattern:** Tree DFS

**How to recognize it:** Items travel between parents and children, and you count moves. Do not simulate single coins. Ask how many must cross each edge.

**Brute force:** Try different orders of moves. The number of orders grows exponentially.

**Key idea:** Take any subtree. Its **balance** is `coins - nodes`. Only one edge connects it to the rest. So at least `|balance|` moves must use that edge: outwards if positive, inwards if negative. That many is also enough: first make all upward moves, starting from the bottom, and then all downward moves, starting from the top. Each node then holds enough coins when it has to send. So the answer is the sum of `|balance|` over all edges.

**Dry run:** `[0,3,0]`.

| Node | Coins | Balance it returns | Moves added at this node | Total |
|---|---|---|---|---|
| 3 | 3 | 2 | 0, no children | 0 |
| 0, right | 0 | -1 | 0, no children | 0 |
| 0, root | 0 | 0 - 1 + 2 - 1 = 0 | 2 + 1 | 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l, TreeNode* r) : val(v), left(l), right(r) {}
};

TreeNode* node(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) {  // builds test trees
    static deque<TreeNode> pool;
    pool.emplace_back(v, l, r);
    return &pool.back();
}

class Solution {
    int balance(TreeNode* root, int& moves) {  // coins minus nodes in this subtree
        if (!root) return 0;
        int left = balance(root->left, moves);
        int right = balance(root->right, moves);
        moves += abs(left) + abs(right);  // this many coins must cross the two child edges
        return root->val - 1 + left + right;
    }
public:
    int distributeCoins(TreeNode* root) {
        int moves = 0;
        balance(root, moves);
        return moves;
    }
};

int main() {
    Solution s;
    assert(s.distributeCoins(node(0, node(3), node(0))) == 3);
    assert(s.distributeCoins(node(1)) == 0);
    assert(s.distributeCoins(node(3, node(0), node(0))) == 2);
    assert(s.distributeCoins(node(0, node(0, node(3)))) == 3);  // 1 move for one coin, 2 for another
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time and O(h) space.

**Edge cases:** a subtree with balance 0 needs no move on the edge above it, even if coins move inside it.

### P24. Step-By-Step Directions From a Binary Tree Node to Another ([LeetCode 2096](https://leetcode.com/problems/step-by-step-directions-from-a-binary-tree-node-to-another/), Medium)

**Problem:** Values are unique. Return the shortest route from the node `startValue` to a different node `destValue` as a string: `U` for parent, `L` for left child, `R` for right child.

**Example:** from 3 to 6 the answer is `"UURL"`.

```text
        5
      /   \
     1     2
    /     / \
   3     6   4
```

**Pattern:** Tree DFS, Lowest common ancestor

**How to recognize it:** A route between two nodes. It always goes up to the LCA and then down.

**Brute force:** Record every parent in a hash map and run a BFS from the start. It is O(n) time on average, but it needs more memory and code.

**Key idea:** Find the route from the root to each node as a string of `L` and `R`. Their common prefix leads to the LCA, so remove it. Every step left in the start route becomes `U`. Then add what is left of the destination route.

**Dry run:**

| From, to | Root to start | Root to destination | Common prefix | Answer |
|---|---|---|---|---|
| 3, 6 | `LL` | `RL` | empty | `UU` + `RL` |
| 6, 4 | `RL` | `RR` | `R` | `U` + `R` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l, TreeNode* r) : val(v), left(l), right(r) {}
};

TreeNode* node(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) {  // builds test trees
    static deque<TreeNode> pool;
    pool.emplace_back(v, l, r);
    return &pool.back();
}

class Solution {
    bool find(TreeNode* root, int target, string& route) {
        if (!root) return false;
        if (root->val == target) return true;
        route.push_back('L');
        if (find(root->left, target, route)) return true;
        route.back() = 'R';
        if (find(root->right, target, route)) return true;
        route.pop_back();
        return false;
    }
public:
    string getDirections(TreeNode* root, int startValue, int destValue) {
        string toStart, toDest;
        find(root, startValue, toStart);
        find(root, destValue, toDest);
        int same = 0;
        while (same < (int)toStart.size() && same < (int)toDest.size() && toStart[same] == toDest[same])
            same++;
        return string(toStart.size() - same, 'U') + toDest.substr(same);
    }
};

int main() {
    Solution s;
    TreeNode* t = node(5, node(1, node(3)), node(2, node(6), node(4)));
    assert(s.getDirections(t, 3, 6) == "UURL");
    assert(s.getDirections(t, 6, 4) == "UR");   // the LCA is below the root
    assert(s.getDirections(t, 3, 5) == "UU");   // the destination is an ancestor
    assert(s.getDirections(t, 5, 4) == "RR");   // the start is an ancestor
    assert(s.getDirections(node(2, node(1)), 2, 1) == "L");
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, for two searches and string work of length at most h. O(h) space.

**Edge cases:** one node is the ancestor of the other. Remove the common prefix, not every matching letter.

**Follow-up:** "Return the distance only." It is the length of this string. That is LeetCode 1740 in the practice list.

### P25. Path Sum III ([LeetCode 437](https://leetcode.com/problems/path-sum-iii/), Medium)

**Problem:** Count the paths whose values add up to `targetSum`. A path goes only downwards, but it may start and end at any node.

**Example:** with `targetSum = 8` this tree gives `2`: the paths 5, 3 and -3, 11.

```text
        10
      /    \
     5     -3
    / \      \
   3   2      11
```

**Pattern:** Tree DFS, Prefix sum with hash map

**How to recognize it:** "Count downward paths with sum k, starting anywhere". On one root-to-node path this is "count subarrays with sum k". Negative values rule out a window.

**Brute force:** Start a new DFS at every node and add downwards: O(n * h), up to O(n^2).

**Key idea:** Let `running` be the sum from the root to the current node. A path that ends here has sum `targetSum` exactly when the prefix just above its start equals `running - targetSum`. Keep a map that counts the [prefix sums](../05-core-patterns/06-prefix-sums.md) on the **current path**. Add yours on entry and remove it on exit.

**Dry run:** `targetSum = 8`. The map starts with the empty prefix 0.

| Node | running | Looks for | Found | Prefixes on the path afterwards |
|---|---|---|---|---|
| 10 | 10 | 2 | 0 | 0, 10 |
| 5 | 15 | 7 | 0 | 0, 10, 15 |
| 3 | 18 | 10 | 1 | 0, 10, 15, 18 |
| 2 (18 removed first) | 17 | 9 | 0 | 0, 10, 15, 17 |
| -3 (17 and 15 removed) | 7 | -1 | 0 | 0, 10, 7 |
| 11 | 18 | 10 | 1 | 0, 10, 7, 18 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l, TreeNode* r) : val(v), left(l), right(r) {}
};

TreeNode* node(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) {  // builds test trees
    static deque<TreeNode> pool;
    pool.emplace_back(v, l, r);
    return &pool.back();
}

class Solution {
    int walk(TreeNode* root, long long running, int target, unordered_map<long long, int>& seen) {
        if (!root) return 0;
        running += root->val;  // values up to 10^9, so int would overflow
        auto it = seen.find(running - target);
        int count = it == seen.end() ? 0 : it->second;
        seen[running]++;  // added after the lookup, so an empty path is never counted
        count += walk(root->left, running, target, seen);
        count += walk(root->right, running, target, seen);
        seen[running]--;  // nodes outside this subtree must not use this prefix
        return count;
    }
public:
    int pathSum(TreeNode* root, int targetSum) {
        unordered_map<long long, int> seen{{0, 1}};  // allows paths that start at the root
        return walk(root, 0, targetSum, seen);
    }
};

int main() {
    Solution s;
    TreeNode* t = node(10, node(5, node(3), node(2)), node(-3, nullptr, node(11)));
    assert(s.pathSum(t, 8) == 2);
    assert(s.pathSum(nullptr, 0) == 0);
    // Without the removal, node 3 would match the prefix of its sibling and the answer would be 2.
    assert(s.pathSum(node(1, node(2), node(3)), 1) == 1);
    int big = 1000000000;  // the five values add up to 2^32, which is not 0
    TreeNode* chain = node(big, node(big, node(big, node(big, node(294967296)))));
    assert(s.pathSum(chain, 0) == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time on average, with a constant number of hash operations at each node. O(n) space, because the map keeps entries even when their count returns to 0.

**Edge cases:** a target of 0, negative values, and large values that overflow `int`.

### P26. Binary Tree Maximum Path Sum ([LeetCode 124](https://leetcode.com/problems/binary-tree-maximum-path-sum/), Hard)

**Problem:** A path is a chain of connected nodes that uses no node twice. It has at least one node and need not pass through the root. The tree is not empty. Return the largest sum of any path.

**Example:** this tree gives `42`, from 15, 20, 7.

```text
       -10
       /  \
      9    20
          /  \
         15   7
```

**Pattern:** Tree DFS

**How to recognize it:** "Any path", "maximum sum", and negative values. It is the diameter with sums instead of lengths.

**Brute force:** A path is fixed by its two ends. Starting a DFS at every node covers all of them in O(n^2).

**Key idea:** The **gain** of a node is the best sum of a path that starts there and only goes down. A child with negative gain is left out, so use `max(0, gain)`. The best path that bends here is `value + left + right`. The node returns `value + max(left, right)`.

**Dry run:** "Left" and "Right" are the gains after replacing negative ones with 0.

| Node | Left | Right | Bent path | best | Returns |
|---|---|---|---|---|---|
| 9 | 0 | 0 | 9 | 9 | 9 |
| 15 | 0 | 0 | 15 | 15 | 15 |
| 7 | 0 | 0 | 7 | 15 | 7 |
| 20 | 15 | 7 | 42 | 42 | 35 |
| -10 | 9 | 35 | 34 | 42 | 25 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l, TreeNode* r) : val(v), left(l), right(r) {}
};

TreeNode* node(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) {  // builds test trees
    static deque<TreeNode> pool;
    pool.emplace_back(v, l, r);
    return &pool.back();
}

class Solution {
    int gain(TreeNode* root, int& best) {  // best sum of a downward path that starts here
        if (!root) return 0;
        int left = max(0, gain(root->left, best));  // a negative arm is better left out
        int right = max(0, gain(root->right, best));
        best = max(best, root->val + left + right);
        return root->val + max(left, right);        // a parent can extend only one arm
    }
public:
    int maxPathSum(TreeNode* root) {
        int best = INT_MIN;  // not 0: all values may be negative, and a path cannot be empty
        gain(root, best);
        return best;         // at most 3 * 10^4 nodes of size 1000, so int is enough
    }
};

int main() {
    Solution s;
    assert(s.maxPathSum(node(-10, node(9), node(20, node(15), node(7)))) == 42);
    assert(s.maxPathSum(node(-3)) == -3);
    assert(s.maxPathSum(node(-2, node(-1))) == -1);
    assert(s.maxPathSum(node(2, node(-1))) == 2);
    assert(s.maxPathSum(node(1, node(2), node(3))) == 6);
    // Returning node 5's bent path (12) to the root would give a false 1 + 12 + 2 = 15.
    assert(s.maxPathSum(node(1, node(5, node(4), node(3)), node(2))) == 12);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time and O(h) space.

**Edge cases:** all values negative, and one node.

**Follow-up:** "Return the nodes of the path." Store the gain of every node, for example in a hash map. When you update `best`, remember that node. Afterwards walk down from it on each side, following the child with the larger gain while that gain is positive.

### P27. Create Components With Same Value ([LeetCode 2440](https://leetcode.com/problems/create-components-with-same-value/), Hard)

**Problem:** A tree has `n` nodes (1 to 2 * 10^4), numbered from 0, with `n - 1` undirected `edges`. Node `i` has the value `nums[i]` (1 to 50). Find the most edges you can delete so that all connected pieces have the same sum.

**Example:** `nums = [6,2,2,2,6]` and `edges = [[0,1],[1,2],[1,3],[3,4]]` give `2`. Deleting 0-1 and 3-4 leaves {0}, {1, 2, 3} and {4}, each with sum 6.

```text
    0(6) --- 1(2) --- 3(2) --- 4(6)    node(value)
              |
             2(2)
```

**Pattern:** Tree DFS, Enumeration

**How to recognize it:** "Delete edges" of a tree, pieces with the "same value" (a sum), and the "maximum number" of deletions. `k` pieces need `k - 1` deletions, and each has sum `total / k`. So `k` must divide the total, which leaves few values to try. Check one `k` bottom-up, as in P23: each child reports what crosses the edge to its parent.

**Brute force:** Try all `2^(n-1)` sets of deleted edges, at O(n) each: O(n * 2^n).

**Key idea:** Try each `k` that divides the total, from `n` down to 2, with `target = total / k`. The tree has no given root, so start at node 0. A node's sum is its own value plus the **leftovers** that its children send up.

- Sum below `target`: not a full piece yet. Keep the edge and send the sum up.
- Sum equal to `target`: cut the edge above and send up 0.
- Sum above `target`: fail. Values are positive, so going up cannot make the piece smaller.

These choices are forced. Suppose a valid split exists, and every choice below a node matches it. Then the node's sum is the part of its piece inside its subtree. At the root, or if the split cuts the edge above, that is the whole piece: `target`. Otherwise the piece also holds the parent, so the sum is smaller. So the DFS never fails. In the other direction, if it never fails, every cut piece has sum `target`. The root's piece holds the rest of the total, a positive multiple of `target` and at most `target`, so it is full too. Large `k` come first, so the first success is best.

**Dry run:** the total is 18, so `k = 5` and `k = 4` are skipped. `k = 3` gives `target = 6`. Rows follow the finishing order.

| Node | Own value | Leftovers from children | Sum | Decision | Sends up |
|---|---|---|---|---|---|
| 2 | 2 | none | 2 | keep | 2 |
| 4 | 6 | none | 6 | cut | 0 |
| 3 | 2 | 0 | 2 | keep | 2 |
| 1 | 2 | 2 + 2 | 6 | cut | 0 |
| 0 | 6 | 0 | 6 | root piece is full | 0 |

The answer is `3 - 1 = 2`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    // What this subtree sends up after cutting off every full piece, or -1 on failure.
    int leftover(int node, int parent, int target, const vector<int>& nums, const vector<vector<int>>& graph) {
        int sum = nums[node];
        for (int next : graph[node]) {
            if (next == parent) continue;  // do not walk back
            int below = leftover(next, node, target, nums, graph);
            if (below < 0) return -1;
            sum += below;
        }
        if (sum > target) return -1;       // positive values: this piece can never shrink
        return sum == target ? 0 : sum;    // a full piece sends nothing to its parent
    }
public:
    int componentValue(vector<int>& nums, vector<vector<int>>& edges) {
        int n = nums.size();
        vector<vector<int>> graph(n);
        for (const auto& edge : edges) {
            graph[edge[0]].push_back(edge[1]);
            graph[edge[1]].push_back(edge[0]);
        }
        int total = accumulate(nums.begin(), nums.end(), 0);  // at most 10^6
        for (int pieces = n; pieces > 1; pieces--) {
            if (total % pieces != 0) continue;
            // Without a failure, the root can only end with a full piece.
            if (leftover(0, -1, total / pieces, nums, graph) == 0) return pieces - 1;
        }
        return 0;
    }
};

int main() {
    Solution s;
    auto solve = [&](vector<int> nums, vector<vector<int>> edges) { return s.componentValue(nums, edges); };
    assert(solve({6, 2, 2, 2, 6}, {{0, 1}, {1, 2}, {1, 3}, {3, 4}}) == 2);
    assert(solve({2}, {}) == 0);                                        // no edge
    assert(solve({1, 1, 1, 1}, {{0, 1}, {0, 2}, {0, 3}}) == 3);         // all alone
    assert(solve({1, 2, 2, 1}, {{0, 1}, {1, 2}, {2, 3}}) == 1);         // 3 divides 6, but sum 2 fails
    assert(solve({2, 1, 1}, {{0, 1}, {0, 2}}) == 0);                    // sum 2 is impossible
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * d) time: at most one DFS for each of the `d` divisors of the total (at most 240 up to 10^6). O(n) space for the graph and the call stack.

**Edge cases:** one node gives 0, and equal values give `n - 1`.

**Follow-up:** "Check one `k` without a new DFS." Compute all subtree sums once, from node 0. `k` pieces are possible exactly when `k` subtree sums are divisible by `target`. In a valid split, these are the root and the lower ends of the cut edges. Any other subtree holds whole pieces plus part of one, so its sum is not divisible. In the other direction, cut above those `k` nodes, except the root. Each of the `k` pieces then sums to a positive multiple of `target`, and the total is `k * target`, so each equals `target`.

## Common pitfalls

1. **Treating a node with one child as a leaf.** `if (!root) return missing == 0;` accepts a path that stops at a node which still has a child. In minimum depth, the empty side wins the `min`. Fix: a leaf is `!root->left && !root->right`.
2. **Returning the bent path to the parent.** `return root->val + left + right;` gives the parent a path that forks. Fix: record `val + left + right` in `best`, and return `val + max(left, right)`.
3. **Starting `best` at 0 when values can be negative.** A tree of only negative values then answers 0, which no path has. Fix: start at `INT_MIN`.
4. **Calling a height function inside every node.** The same subtrees are measured again and again, up to O(n^2) on a deep tree. Fix: return the height from the same recursion that checks the rule.
5. **Skipping the undo.** An early `return` before `path.pop_back()` leaves old values in the list. A prefix sum that stays in the map leaks into the sibling branch. Fix: every change on entry has a matching change on exit.
6. **Mixing up edges and nodes.** Maximum depth counts nodes. Diameter counts edges. Fix: test your code on a single node before anything else.
7. **Using search tree rules on a plain binary tree.** "Both values are smaller, so go left" is true only in a [binary search tree](06-bst-from-zero.md). In a plain tree you must search both sides.
8. **Keeping `best` in a global variable.** It keeps its value between two test cases. Fix: make it a local variable and pass it by reference.

## Practice list

- [ ] Check Sum Tree (Classic, Easy): is every non-leaf equal to the sum of **all** values in both subtrees, as in 26 over 10 (with children 4, 6) and 3 (with one child 3)? Return the subtree sum, or a failure flag.
- [ ] Convert to Sum Tree (Classic, Easy): replace each value by the sum of the **original** values in its two subtrees, so 1 with children 2, 3 becomes 5 with children 0, 0. Return old value plus new value.
- [ ] Leaves at the Same Level (Classic, Easy): do all leaves have one depth? Pass the depth down and compare each leaf with the first leaf you met.
- [ ] [Sum of Left Leaves](https://leetcode.com/problems/sum-of-left-leaves/) (LeetCode 404, Easy): tell each child whether it is a left child.
- [ ] [Binary Tree Tilt](https://leetcode.com/problems/binary-tree-tilt/) (LeetCode 563, Easy): the tilt of a node is the absolute difference of its two subtree sums; return the sum and add each tilt to a total.
- [ ] [Leaf-Similar Trees](https://leetcode.com/problems/leaf-similar-trees/) (LeetCode 872, Easy): collect the leaves of each tree from left to right.
- [ ] [Flip Equivalent Binary Trees](https://leetcode.com/problems/flip-equivalent-binary-trees/) (LeetCode 951, Medium): tree isomorphism (same shape and values after swapping the children of some nodes); compare the child pairs straight, or crossed.
- [ ] [Delete Leaves With a Given Value](https://leetcode.com/problems/delete-leaves-with-a-given-value/) (LeetCode 1325, Medium): handle the children first, then decide about the node.
- [ ] [Find Distance in a Binary Tree](https://leetcode.com/problems/find-distance-in-a-binary-tree/) (LeetCode 1740, Medium, Premium): distance between two nodes; find the LCA, then count the edges down to each.
- [ ] [Count Nodes Equal to Average of Subtree](https://leetcode.com/problems/count-nodes-equal-to-average-of-subtree/) (LeetCode 2265, Medium): return count and sum.
- [ ] [Pseudo-Palindromic Paths in a Binary Tree](https://leetcode.com/problems/pseudo-palindromic-paths-in-a-binary-tree/) (LeetCode 1457, Medium): pass down a bit mask of which digits appeared an odd number of times.
- [ ] [Lowest Common Ancestor of Deepest Leaves](https://leetcode.com/problems/lowest-common-ancestor-of-deepest-leaves/) (LeetCode 1123, Medium): return the depth and the answer together.
- [ ] [Longest ZigZag Path in a Binary Tree](https://leetcode.com/problems/longest-zigzag-path-in-a-binary-tree/) (LeetCode 1372, Medium): each node has one arm that starts left and one that starts right.
- [ ] [Delete Nodes And Return Forest](https://leetcode.com/problems/delete-nodes-and-return-forest/) (LeetCode 1110, Medium): pass down "my parent was deleted", and return the new child.
- [ ] [Height of Binary Tree After Subtree Removal Queries](https://leetcode.com/problems/height-of-binary-tree-after-subtree-removal-queries/) (LeetCode 2458, Hard): precompute, for every node, the height of the tree without its subtree.

## Interview questions

<details>
<summary><strong>Q1. How do you decide between top-down and bottom-up?</strong></summary>

I ask what one node needs. If it needs facts about its ancestors, such as the sum or maximum on the path, I pass them down as parameters. If it needs facts about its subtree, such as a height or a sum, I return them. Some problems need both at once.

</details>

<details>
<summary><strong>Q2. What is the space complexity of a recursive tree DFS?</strong></summary>

It is O(h), where h is the height, because the call stack holds the current path. That is O(log n) for a balanced tree and O(n) for a chain. If the tree can be very deep, I use an explicit stack to avoid a stack overflow.

</details>

<details>
<summary><strong>Q3. In maximum path sum, why do you return one thing and record another?</strong></summary>

A path may go down both sides of its highest node, and that path is a candidate answer. But a parent cannot extend it, because the path would then fork. So I record the two-sided value in a global best, and I return only the better single side.

</details>

<details>
<summary><strong>Q4. Why is the node where both sides return something the LCA?</strong></summary>

Both targets exist and each side reports only what it found inside itself. So two non-empty reports mean one target on the left and one on the right. No deeper node can contain both, and this node does. If a target might be missing, I would also count the targets found.

</details>

<details>
<summary><strong>Q5. How would you write a bottom-up DFS without recursion?</strong></summary>

I need every child to be finished before its parent. One way is to list the nodes with a stack, parents before children, and then process the list backwards. I store each node's result in a hash map, so the parent can read the results of its children. It still uses O(n) memory, but on the heap.

</details>

<details>
<summary><strong>Q6. What changes if you get thousands of LCA queries on the same tree?</strong></summary>

One O(n) search for each query becomes too slow. I would preprocess the tree once. With binary lifting, each node stores its ancestor 1, 2, 4, 8 and more steps above, and a query takes O(log n) after O(n log n) setup.

</details>

