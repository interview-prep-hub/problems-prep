# Tree Traversals

> **Level:** Beginner · **Priority:** T1 · **Time:** 270 min · **Read first:** [Binary trees from zero](01-binary-tree-from-zero.md), [Recursion from zero](../06-recursion-backtracking-greedy/01-recursion-from-zero.md), [Stack from zero](../03-linked-lists-stacks-queues/05-stack-from-zero.md) · **Next:** [Tree DFS problems](03-tree-dfs-problems.md)

A **traversal** is a plan that visits every node of a tree exactly once. (To **visit** a node means to do your work on it, such as adding its value to a list.) Most tree solutions are one of these plans with a few lines added.

## Quick revision

- **Preorder:** node, left subtree, right subtree. The parent comes **before** its children.
- **Inorder:** left subtree, node, right subtree. In a binary search tree (smaller values on the left, larger on the right) it gives sorted order.
- **Postorder:** left subtree, right subtree, node. The parent comes **after** its children.
- **Level order:** row by row from the top, left to right. It uses a queue.
- All of them take O(n) time. The first three need O(h) extra space, where h is the height of the tree. Level order needs O(w), where w is the size of the widest row.
- **Iterative preorder:** pop a node, visit it, push the right child, then the left child.
- **Iterative inorder:** go left and push, pop, visit, then move to the right child.
- **Iterative postorder:** build "node, right, left" and reverse it. Or keep the last visited node to know when the right subtree is done.
- **One walk, three orders:** a depth-first walk meets each node three times: before the left subtree, between the two, and after the right subtree.
- **Morris traversal:** O(n) time and O(1) extra space. It lends empty right pointers as temporary links back up. A **threaded tree** keeps such links for good.
- **Columns:** left is column - 1, right is column + 1. **Diagonals:** right stays, left adds 1.
- **Boundary:** root, left edge going down, leaves from left to right, right edge going up. No node appears twice.
- **Preorder with depths:** keep the current path on a stack, pop until its size equals the new depth, and the parent is on top.
- **LeetCode 314 vs 987:** for two nodes in the same row and column, 314 orders them left to right, and 987 orders them by value.

## How to recognize it

Ask these questions. If the first three answers are yes, the problem is a traversal problem.

1. Is the input a tree?
2. Do you need to look at every node, or at nodes in a certain order?
3. Is the answer decided by the **position** of nodes (above or below, left or right, row or column), or by the order in which you meet them?
4. Then pick the order. Does a node need something from its **parent** (preorder), from its **children** (postorder), from the **smaller values** of a search tree (inorder), or from its **row** (level order)?

| Words in the problem | What they tell you |
|---|---|
| "copy the tree", "serialize", "pass the depth or a running sum down" | Preorder: a parent must be handled before its children |
| "binary search tree" with "sorted", "k-th smallest", "previous value", "minimum difference" | Inorder: you meet the values in increasing order |
| "height", "sum of each subtree", "evaluate the expression", "free the tree" | Postorder: a node's answer is built from its children. |
| "level by level", "each row", "nearest leaf", "seen from the side" | Level order with a queue: it reaches shallow nodes first |
| "vertical", "column", "seen from the top", "seen from the bottom" | Give each node a column number, then group by it |
| "diagonal" | Right keeps the group number, left adds 1 |
| "boundary", "outline", "anticlockwise" | Left edge, leaves, right edge reversed |
| "without recursion", "iterative" | Your own stack |
| "O(1) extra space" | Morris traversal |
| "next node in sorted order without a stack or parent pointers" | Threaded binary tree |
| a preorder string that also gives each node's depth, as dashes or indents | Rebuild the tree with a stack that holds the current path |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "path sum", "diameter", "lowest common ancestor" | [Tree DFS problems](03-tree-dfs-problems.md) | The order is not enough. You must decide what each call receives and returns. |
| "zigzag levels", "connect next pointers", "width", "nodes at distance k" | [Tree BFS problems](04-tree-bfs-problems.md) | These need more work on top of plain level order. |
| You are given traversal lists without depths and must rebuild the tree | [Tree construction and serialization](05-tree-construction-and-serialization.md) | You run the traversal backwards, from lists to nodes. |
| "search", "insert", "delete" a key in a binary search tree | [Binary search trees from zero](06-bst-from-zero.md) | You follow one path. Visiting every node wastes time. |
| The links can form a cycle, or a node can be reached in two ways | [Graph BFS and DFS](../08-graphs/02-bfs-and-dfs.md) | You need a visited set. A tree never needs one when you only move down. |
| `next()` must return one node per call | [Iterators](../13-design-problems/03-iterators.md) | The traversal must pause and resume, so its stack becomes part of an object. |

## 1. The idea in plain English

Think of a manager who must visit every team in a company chart. One manager greets the boss first and then walks down to the teams. Another asks all the teams to report first and meets the boss last. The people are the same. Only the order changes.

This chapter uses one small tree almost everywhere.

```text
        1
      /   \
     2     3
    / \     \
   4   5     6
      /
     7
```

`1` is the **root** (the top node). `4`, `7` and `6` are **leaves** (nodes with no children). A **subtree** is a node together with everything below it.

The three **depth-first** orders go deep into one subtree before they start the next. Their names say when the node itself is visited: **pre** is before its subtrees, **in** is between them, **post** is after them. The left subtree always comes before the right one.

| Order | Rule | Result on this tree |
|---|---|---|
| Preorder | node, left, right | `1 2 4 5 7 3 6` |
| Inorder | left, node, right | `4 2 7 5 1 3 6` |
| Postorder | left, right, node | `4 7 5 2 6 3 1` |
| Level order | row by row | `1 2 3 4 5 6 7` |

**Preorder by hand:** write `1`, then its left side `2 4 5 7`, then its right side `3 6`.

**Inorder by hand:** before you may write `1`, you must finish its left subtree. Before `2`, finish `4`. So you write `4`, then `2`, then the subtree of `5` (`7 5`), then `1`. The right side gives `3 6`, because `3` has no left child.

**Postorder by hand:** the left side gives `4 7 5 2`, the right side gives `6 3`, and the root `1` is last.

## 2. One walk, three moments

Imagine you walk around the tree, keeping it on your left side. You pass every node three times:

- **a:** when you arrive from the parent, before the left subtree.
- **b:** when you come back from the left side, before the right subtree.
- **c:** when you come back from the right side, just before you leave.

A missing child still counts: you go there and come straight back.

```text
1a 2a 4a 4b 4c 2b 5a 7a 7b 7c 5b 5c 2c 1b 3a 3b 6a 6b 6c 3c 1c
```

Read only the `a` entries and you get preorder. The `b` entries give inorder. The `c` entries give postorder. Each recursive traversal is `walk` below with only one `push_back` line.

### All three orders in one traversal

The same idea works with your own stack. Store each node with a **stage** number that says which of the three moments comes next. It is also a general way to remove recursion.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) : val(v), left(l), right(r) {}
};

struct Orders {
    vector<int> pre, in, post;
};

void walk(TreeNode* node, Orders& out) {  // recursive form
    if (node == nullptr) return;
    out.pre.push_back(node->val);   // moment a
    walk(node->left, out);
    out.in.push_back(node->val);    // moment b
    walk(node->right, out);
    out.post.push_back(node->val);  // moment c
}

Orders walkWithStack(TreeNode* root) {
    Orders out;
    stack<pair<TreeNode*, int>> work;  // node, and which moment comes next
    if (root) work.push({root, 0});
    while (!work.empty()) {
        TreeNode* node = work.top().first;
        int stage = work.top().second++;  // read the stage, then advance the stored one
        if (stage == 0) {
            out.pre.push_back(node->val);
            if (node->left) work.push({node->left, 0});
        } else if (stage == 1) {
            out.in.push_back(node->val);
            if (node->right) work.push({node->right, 0});
        } else {
            out.post.push_back(node->val);
            work.pop();  // nothing is left to do for this node
        }
    }
    return out;
}

int main() {
    TreeNode n7(7), n4(4), n5(5, &n7), n6(6), n2(2, &n4, &n5), n3(3, nullptr, &n6), n1(1, &n2, &n3);
    Orders a;
    walk(&n1, a);
    Orders b = walkWithStack(&n1);
    assert((a.pre == vector<int>{1, 2, 4, 5, 7, 3, 6}));
    assert((a.in == vector<int>{4, 2, 7, 5, 1, 3, 6}));
    assert((a.post == vector<int>{4, 7, 5, 2, 6, 3, 1}));
    assert(a.pre == b.pre && a.in == b.in && a.post == b.post);
    assert(walkWithStack(nullptr).pre.empty());  // empty tree
    cout << "All tests passed\n";
}
```

**Cost.** O(n) time, because each node passes through three stages. The stack holds only the path from the root to the current node, so extra space is O(h). Here **h** is the **height**, counted as the number of nodes on the longest path from the root to a leaf. (The binary tree chapter counts edges: one less.) h is about log n in a balanced tree and n in a tree that is one long chain.

Recursion has the same costs, because the **call stack** (the memory that remembers unfinished function calls) also holds that path. A very deep tree can overflow the call stack.

## 3. Morris traversal: no stack at all

A stack exists for one reason: after you finish a left subtree, you must find your way back up. Nodes have no parent pointer.

But the tree has many empty pointers. Look at the node visited just before `X` in inorder, when `X` has a left child. It is the rightmost node of the left subtree, called the **inorder predecessor** of `X`. Its right pointer is empty. Morris traversal points it back to `X` for a while. This temporary link is called a **thread**.

At the current node `cur`:

1. **No left child:** visit `cur`, then go right. (The right pointer may be a child or a thread.)
2. **Left child, and the predecessor's right pointer is empty:** this is the first arrival. Create the thread, then go left.
3. **Left child, and the predecessor already points to `cur`:** you came back through the thread. Remove it, visit `cur`, then go right.

Drawn on a small search tree, where `~>` is a thread:

```text
start              after step 2           after step 4
      4                  4                      4
     / \                / \                    / \
    2   5              2   5                  2   5
   / \                / \                    / \
  1   3              1   3                  1   3

                     3 ~> 4                 3 ~> 4
                     1 ~> 2                 (1 ~> 2 removed, 1 and 2 visited)
```

| Step | cur | Predecessor | What happens | Output so far |
|---|---|---|---|---|
| 1 | 4 | 3 | create `3 ~> 4`, go left | |
| 2 | 2 | 1 | create `1 ~> 2`, go left | |
| 3 | 1 | none | no left child: visit 1, follow the thread to 2 | `1` |
| 4 | 2 | 1 | thread found: remove it, visit 2, go right | `1 2` |
| 5 | 3 | none | visit 3, follow the thread to 4 | `1 2 3` |
| 6 | 4 | 3 | thread found: remove it, visit 4, go right | `1 2 3 4` |
| 7 | 5 | none | visit 5, go right to nothing | `1 2 3 4 5` |

At the end every thread is gone, and the tree is exactly as before. The code is in [P9](#p9-morris-inorder-traversal-classic-medium).

## 4. Level order preview

Level order does not go deep. It finishes one row before it starts the next. A [queue](../03-linked-lists-stacks-queues/07-queue-from-zero.md) gives this order: nodes leave in the order they joined, and children join behind all the nodes of the current row.

The **level-size trick** keeps the rows apart. When a row starts, the queue holds exactly that row. So read the queue size once, and take that many nodes.

```cpp compile
struct TreeNode {
    int val;
    TreeNode *left, *right;
};

vector<vector<int>> levelOrder(TreeNode* root) {  // main tree: [1] [2,3] [4,5,6] [7]
    vector<vector<int>> rows;
    queue<TreeNode*> waiting;
    if (root) waiting.push(root);
    while (!waiting.empty()) {
        int rowSize = (int)waiting.size();  // read it now: the queue grows inside the loop
        rows.push_back({});
        for (int i = 0; i < rowSize; i++) {
            TreeNode* node = waiting.front();
            waiting.pop();
            rows.back().push_back(node->val);
            if (node->left) waiting.push(node->left);
            if (node->right) waiting.push(node->right);
        }
    }
    return rows;
}
```

O(n) time, and O(w) space for the queue, where w is the size of the widest row.

## 5. Positions: columns, diagonals and the boundary

Some traversals group nodes by **where they are drawn**. Give the root row 0 and column 0. A child is one row lower. A left child is one column to the left (-1), and a right child one to the right (+1).

```text
column:  -2  -1   0   1   2
row 0             1
row 1         2       3
row 2     4       5       6
row 3         7
```

| View | Rule | Result |
|---|---|---|
| Vertical order | group by column, left to right, top to bottom | `[4] [2,7] [1,5] [3] [6]` |
| Top view | the first node of each column | `4 2 1 3 6` |
| Bottom view | the last node of each column | `4 7 5 3 6` |
| Diagonal | right keeps the number, left adds 1 | `[1,3,6] [2,5] [4,7]` |
| Boundary | the outline, anticlockwise | `1 2 4 7 6 3` |

## 6. Solved problems

Where the tests create nodes as local variables, nothing needs deleting.

### P1. Binary Tree Preorder Traversal ([LeetCode 144](https://leetcode.com/problems/binary-tree-preorder-traversal/), Easy)

**Problem:** Return the values of a binary tree in preorder.

**Example:** `root = [1,null,2,3]` (node 1 has only a right child 2, and 2 has a left child 3) gives `[1,2,3]`.

**Pattern:** Tree DFS, Stack simulation

**How to recognize it:** The order is named in the problem. The follow-up asks for a loop instead of recursion, so you need your own stack.

**Key idea:** The recursive form is `walk` in [section 2](#2-one-walk-three-moments). For the loop, pop a node and visit it at once. Then push its **right** child first and its **left** child second. A stack gives back the last item first, so the whole left subtree is finished before the right child comes out.

**Dry run:** on the tree of section 1. The right end of the stack is the top.

| Popped | Pushed | Stack after | Output so far |
|---|---|---|---|
| | 1 | `1` | |
| 1 | 3, 2 | `3 2` | `1` |
| 2 | 5, 4 | `3 5 4` | `1 2` |
| 4 | | `3 5` | `1 2 4` |
| 5 | 7 | `3 7` | `1 2 4 5` |
| 7 | | `3` | `1 2 4 5 7` |
| 3 | 6 | `6` | `1 2 4 5 7 3` |
| 6 | | empty | `1 2 4 5 7 3 6` |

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
    vector<int> preorderTraversal(TreeNode* root) {
        vector<int> result;
        stack<TreeNode*> todo;
        if (root) todo.push(root);
        while (!todo.empty()) {
            TreeNode* node = todo.top();
            todo.pop();
            result.push_back(node->val);
            if (node->right) todo.push(node->right);  // pushed first, so it comes out last
            if (node->left) todo.push(node->left);
        }
        return result;
    }
};

int main() {
    Solution solution;
    TreeNode c(3), b(2, &c), a(1, nullptr, &b);  // [1,null,2,3]
    assert((solution.preorderTraversal(&a) == vector<int>{1, 2, 3}));
    assert(solution.preorderTraversal(nullptr).empty());
    TreeNode n7(7), n4(4), n5(5, &n7), n6(6), n2(2, &n4, &n5), n3(3, nullptr, &n6), n1(1, &n2, &n3);
    assert((solution.preorderTraversal(&n1) == vector<int>{1, 2, 4, 5, 7, 3, 6}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each node is pushed and popped once. O(h) extra space: the stack holds at most one waiting right child for each level of the current path, plus the next left child.

### P2. Binary Tree Inorder Traversal ([LeetCode 94](https://leetcode.com/problems/binary-tree-inorder-traversal/), Easy)

**Problem:** Return the values of a binary tree in inorder.

**Example:** `root = [1,null,2,3]` gives `[1,3,2]`: node 1 has no left side, and 3 is on the left of 2.

**Pattern:** Tree DFS, Stack simulation

**How to recognize it:** "Inorder" is named. You also need this exact loop for search tree problems, where it produces sorted values.

**Key idea:** You cannot visit a node until its left side is finished. So walk left as far as you can, pushing every node. Pop one: its left side is done, so visit it. Then do the same for its right child.

**Dry run:** on the tree of section 1.

| Push while going left | Popped and visited | Next `cur` (its right child) | Stack after |
|---|---|---|---|
| 1, 2, 4 | 4 | none | `1 2` |
| nothing | 2 | 5 | `1` |
| 5, 7 | 7 | none | `1 5` |
| nothing | 5 | none | `1` |
| nothing | 1 | 3 | empty |
| 3 | 3 | 6 | empty |
| 6 | 6 | none | empty |

The loop ends only when `cur` is empty **and** the stack is empty. After visiting `1` the stack is empty, but the whole right side is still waiting in `cur`.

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
    vector<int> inorderTraversal(TreeNode* root) {
        vector<int> result;
        stack<TreeNode*> waiting;  // nodes whose left side is being walked
        TreeNode* cur = root;
        while (cur || !waiting.empty()) {
            while (cur) {
                waiting.push(cur);
                cur = cur->left;
            }
            cur = waiting.top();
            waiting.pop();
            result.push_back(cur->val);
            cur = cur->right;  // may be null: then the next round just pops
        }
        return result;
    }
};

int main() {
    Solution solution;
    TreeNode c(3), b(2, &c), a(1, nullptr, &b);
    assert((solution.inorderTraversal(&a) == vector<int>{1, 3, 2}));
    assert(solution.inorderTraversal(nullptr).empty());
    TreeNode n7(7), n4(4), n5(5, &n7), n6(6), n2(2, &n4, &n5), n3(3, nullptr, &n6), n1(1, &n2, &n3);
    assert((solution.inorderTraversal(&n1) == vector<int>{4, 2, 7, 5, 1, 3, 6}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time: each node is pushed once and popped once, even though there is a loop inside a loop. O(h) extra space for the stack.

### P3. Binary Tree Postorder Traversal ([LeetCode 145](https://leetcode.com/problems/binary-tree-postorder-traversal/), Easy)

**Problem:** Return the values of a binary tree in postorder.

**Example:** `root = [1,null,2,3]` gives `[3,2,1]`: children always come before parents.

**Pattern:** Tree DFS, Stack simulation

**How to recognize it:** "Postorder" is named. In other problems the sign is that a node needs the results of both children.

**Key idea:** When you see a node on top of the stack, you may be arriving for the first time, coming back from the left, or coming back from the right. You may visit it only in the last case.

- **Reverse trick.** Postorder is "left, right, node". Read backwards, that is "node, right, left", which is preorder with the children swapped. Build that, then reverse it.
- **Last visited node.** Keep a pointer `last`. If the top node has a right child and that child is not `last`, the right side is not done yet.

The reverse trick is shorter. But it does not visit nodes in postorder: it only produces the list at the end. If real work must happen in postorder, such as deleting nodes, use `last`.

**Dry run** of the `last` method on the tree of section 1:

| Stack after pushing the left path | Top | Right child | Decision | Output so far |
|---|---|---|---|---|
| `1 2 4` | 4 | none | visit 4 | `4` |
| `1 2` | 2 | 5, not `last` | go to 5 | `4` |
| `1 2 5 7` | 7 | none | visit 7 | `4 7` |
| `1 2 5` | 5 | none | visit 5 | `4 7 5` |
| `1 2` | 2 | 5 = `last` | visit 2 | `4 7 5 2` |
| `1` | 1 | 3, not `last` | go to 3 | `4 7 5 2` |
| `1 3` | 3 | 6, not `last` | go to 6 | `4 7 5 2` |
| `1 3 6` | 6 | none | visit 6 | `4 7 5 2 6` |
| `1 3` | 3 | 6 = `last` | visit 3 | `4 7 5 2 6 3` |
| `1` | 1 | 3 = `last` | visit 1 | `4 7 5 2 6 3 1` |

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
    vector<int> postorderTraversal(TreeNode* root) {
        vector<int> result;
        stack<TreeNode*> waiting;
        TreeNode* cur = root;
        TreeNode* last = nullptr;  // the node visited most recently
        while (cur || !waiting.empty()) {
            while (cur) {
                waiting.push(cur);
                cur = cur->left;
            }
            TreeNode* node = waiting.top();  // look, do not pop yet
            if (node->right && node->right != last) {
                cur = node->right;  // the right side must be finished first
            } else {
                result.push_back(node->val);
                last = node;
                waiting.pop();  // cur stays null, so we do not walk left again
            }
        }
        return result;
    }

    vector<int> byReversing(TreeNode* root) {
        vector<int> result;
        stack<TreeNode*> todo;
        if (root) todo.push(root);
        while (!todo.empty()) {
            TreeNode* node = todo.top();
            todo.pop();
            result.push_back(node->val);  // order here: node, right, left
            if (node->left) todo.push(node->left);
            if (node->right) todo.push(node->right);
        }
        reverse(result.begin(), result.end());
        return result;
    }
};

int main() {
    Solution solution;
    TreeNode c(3), b(2, &c), a(1, nullptr, &b);
    assert((solution.postorderTraversal(&a) == vector<int>{3, 2, 1}));
    assert(solution.postorderTraversal(nullptr).empty());
    TreeNode n7(7), n4(4), n5(5, &n7), n6(6), n2(2, &n4, &n5), n3(3, nullptr, &n6), n1(1, &n2, &n3);
    assert((solution.postorderTraversal(&n1) == vector<int>{4, 7, 5, 2, 6, 3, 1}));
    assert(solution.byReversing(&n1) == solution.postorderTraversal(&n1));
    TreeNode x(1), y(1, nullptr, &x);  // equal values: compare pointers, not values
    assert((solution.postorderTraversal(&y) == vector<int>{1, 1}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time for both methods, because each node is pushed and popped once. Both use O(h) extra space besides the output.

### P4. Top view and bottom view of a binary tree (Classic, Medium)

**Problem:** Seen from above, each column of the tree shows only its highest node. Seen from below, it shows only its lowest node. Return both views from left to right. Two nodes can share a row and column. Then the top view takes the first in level order, and the bottom view takes the last.

**Example:** the tree of section 1 gives top `[4,2,1,3,6]` and bottom `[4,7,5,3,6]`.

**Pattern:** Tree BFS

**How to recognize it:** "Seen from the top" talks about columns, and "highest" talks about rows. Level order meets rows from top to bottom, so it answers both.

**Brute force:** Search the whole tree once for each of the c columns: O(n * c), which is O(n^2) when c is close to n.

**Key idea:** Run level order and carry each node's column. The **first** node that reaches a column is its top view. Every later node overwrites the bottom view, so the **last** one remains.

**Dry run:**

```text
node taken    1     2     3     4     5     6     7
column        0    -1     1    -2     0     2    -1
top view     new   new   new   new   keep  new   keep
bottom view   every node replaces the value of its column
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) : val(v), left(l), right(r) {}
};

pair<vector<int>, vector<int>> topAndBottomView(TreeNode* root) {
    map<int, int> top, bottom;  // column -> value, kept sorted from left to right
    queue<pair<TreeNode*, int>> waiting;
    if (root) waiting.push({root, 0});
    while (!waiting.empty()) {
        auto [node, column] = waiting.front();
        waiting.pop();
        top.insert({column, node->val});  // insert does nothing if the column is taken
        bottom[column] = node->val;       // [] overwrites
        if (node->left) waiting.push({node->left, column - 1});
        if (node->right) waiting.push({node->right, column + 1});
    }
    pair<vector<int>, vector<int>> views;
    for (auto [column, value] : top) views.first.push_back(value);
    for (auto [column, value] : bottom) views.second.push_back(value);
    return views;
}

int main() {
    TreeNode n7(7), n4(4), n5(5, &n7), n6(6), n2(2, &n4, &n5), n3(3, nullptr, &n6), n1(1, &n2, &n3);
    auto views = topAndBottomView(&n1);
    assert((views.first == vector<int>{4, 2, 1, 3, 6}));
    assert((views.second == vector<int>{4, 7, 5, 3, 6}));
    assert(topAndBottomView(nullptr).first.empty());
    // 6 and 5 share row 2 of column 0. 5 comes later in level order.
    TreeNode d(4), f(6), e(5), g(7), b(2, &d, &f), c(3, &e, &g), a(1, &b, &c);
    assert((topAndBottomView(&a).second == vector<int>{4, 2, 5, 3, 7}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log c) time for n nodes and c columns, because each node does a `map` operation. O(n) space for the queue and the maps.

### P5. Diagonal traversal (Classic, Medium)

**Problem:** A node's diagonal number is the count of left steps on the path from the root to it. A diagonal is all nodes with the same number. Return the nodes grouped by diagonal, in preorder inside each group. (Some sites lean the diagonals the other way. Ask.)

**Example:** the tree of section 1 gives `[[1,3,6],[2,5],[4,7]]`.

**Pattern:** Tree BFS

**How to recognize it:** The groups depend only on how many **left** steps lead to a node. Right steps are free.

**Key idea:** Keep a queue of chain starts. Take one and walk right to the end of its chain. Every left child you pass starts a chain on the next diagonal, so put it in the queue.

**Dry run:**

| Diagonal | Queue at the start | Chains walked | Left children queued |
|---|---|---|---|
| 0 | `1` | 1, 3, 6 | 2 |
| 1 | `2` | 2, 5 | 4, 7 |
| 2 | `4 7` | 4, then 7 | none |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) : val(v), left(l), right(r) {}
};

vector<vector<int>> diagonalTraversal(TreeNode* root) {
    vector<vector<int>> result;
    queue<TreeNode*> starts;
    if (root) starts.push(root);
    while (!starts.empty()) {
        int chains = (int)starts.size();  // exactly the chains of one diagonal
        result.push_back({});
        for (int i = 0; i < chains; i++) {
            TreeNode* node = starts.front();
            starts.pop();
            for (; node; node = node->right) {
                result.back().push_back(node->val);
                if (node->left) starts.push(node->left);
            }
        }
    }
    return result;
}

int main() {
    TreeNode n7(7), n4(4), n5(5, &n7), n6(6), n2(2, &n4, &n5), n3(3, nullptr, &n6), n1(1, &n2, &n3);
    assert((diagonalTraversal(&n1) == vector<vector<int>>{{1, 3, 6}, {2, 5}, {4, 7}}));
    assert(diagonalTraversal(nullptr).empty());
    TreeNode b(2), a(1, &b);  // one left step
    assert(diagonalTraversal(&a).size() == 2);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each node is walked once and queued at most once. O(n) space for the queue.

### P6. Binary Tree Vertical Order Traversal ([LeetCode 314](https://leetcode.com/problems/binary-tree-vertical-order-traversal/), Medium, Premium)

**Problem:** Return the values column by column, from left to right. Inside a column, go from top to bottom. Two nodes in the same row and column are listed left to right.

**Example:** `[3,9,20,null,null,15,7]` gives `[[9],[3,15],[20],[7]]`: 15 sits below 3, in the same column.

**Pattern:** Tree BFS

**How to recognize it:** "Column by column, top to bottom", with ties broken by "left to right". Level order already meets nodes top to bottom and left to right.

**Key idea:** In level order, which meets high nodes first, append each node to its column list. Every list is then already in the right order. No column is skipped, because neighbors in the tree are one column apart. So loop from the leftmost column to the rightmost, with no sorting.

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
    vector<vector<int>> verticalOrder(TreeNode* root) {
        if (!root) return {};
        unordered_map<int, vector<int>> columns;
        int leftmost = 0, rightmost = 0;
        queue<pair<TreeNode*, int>> waiting;
        waiting.push({root, 0});
        while (!waiting.empty()) {
            auto [node, column] = waiting.front();
            waiting.pop();
            columns[column].push_back(node->val);
            leftmost = min(leftmost, column);
            rightmost = max(rightmost, column);
            if (node->left) waiting.push({node->left, column - 1});
            if (node->right) waiting.push({node->right, column + 1});
        }
        vector<vector<int>> result;
        for (int column = leftmost; column <= rightmost; column++) result.push_back(columns[column]);
        return result;
    }
};

int main() {
    Solution solution;
    TreeNode x(15), y(7), z(20, &x, &y), w(9), r(3, &w, &z);
    assert((solution.verticalOrder(&r) == vector<vector<int>>{{9}, {3, 15}, {20}, {7}}));
    assert(solution.verticalOrder(nullptr).empty());
    // 5 is deep on the left side, 3 is high on the right side, both in column 1.
    TreeNode e(5), d(4, nullptr, &e), b(2, nullptr, &d), c(3), a(1, &b, &c);
    assert((solution.verticalOrder(&a) == vector<vector<int>>{{2}, {1, 4}, {3, 5}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time on average, because each node does a constant number of queue and hash map operations. O(n) space.

### P7. Boundary traversal (Classic, Medium)

**Problem:** Return the outline of a tree anticlockwise: the root, the left edge going down, all leaves from left to right, then the right edge going up. The left edge starts at the root's left child. At each step it goes left if it can, and right otherwise. The right edge mirrors this. List every node once.

**Example:** the tree of section 1 gives `[1,2,4,7,6,3]`.

**Pattern:** Tree DFS

**How to recognize it:** "Boundary", "outline" or "anticlockwise". No single standard order produces these three parts.

**Key idea:** Collect the three parts separately. **Leave the leaves out of both edges**, because the leaf walk already takes them.

**Dry run:**

```text
root          1
left edge     2          (stop at leaf 4)
leaves        4 7 6
right edge    3          (stop at leaf 6), then added in reverse
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) : val(v), left(l), right(r) {}
};

bool isLeaf(TreeNode* node) { return !node->left && !node->right; }

void addLeaves(TreeNode* node, vector<int>& result) {
    if (!node) return;
    if (isLeaf(node)) result.push_back(node->val);
    addLeaves(node->left, result);
    addLeaves(node->right, result);
}

vector<int> boundaryTraversal(TreeNode* root) {
    if (!root) return {};
    vector<int> result = {root->val};
    if (isLeaf(root)) return result;  // otherwise the leaf walk would add the root again
    for (TreeNode* n = root->left; n && !isLeaf(n); n = n->left ? n->left : n->right) {
        result.push_back(n->val);
    }
    addLeaves(root, result);
    vector<int> rightEdge;  // collected top down, needed bottom up
    for (TreeNode* n = root->right; n && !isLeaf(n); n = n->right ? n->right : n->left) {
        rightEdge.push_back(n->val);
    }
    result.insert(result.end(), rightEdge.rbegin(), rightEdge.rend());
    return result;
}

int main() {
    TreeNode n7(7), n4(4), n5(5, &n7), n6(6), n2(2, &n4, &n5), n3(3, nullptr, &n6), n1(1, &n2, &n3);
    assert((boundaryTraversal(&n1) == vector<int>{1, 2, 4, 7, 6, 3}));
    assert((boundaryTraversal(&n4) == vector<int>{4}));  // the root alone
    assert(boundaryTraversal(nullptr).empty());
    // The left edge turns right when there is no left child.
    TreeNode s(4), t(5), u(3, &s, &t), v(2, nullptr, &u), w(6), top(1, &v, &w);
    assert((boundaryTraversal(&top) == vector<int>{1, 2, 3, 4, 5, 6}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time: the two edge walks take O(h) and the leaf walk visits every node once. O(h) extra space for the recursion and the right edge.

### P8. Boundary of Binary Tree ([LeetCode 545](https://leetcode.com/problems/boundary-of-binary-tree/), Medium, Premium)

**Problem:** Return the root, the left boundary, the leaves and the reversed right boundary. The two boundaries are the edges of P7 without leaves. One is empty if the root has no child on that side. A single node gives only itself.

**Example:** `[1,null,2,3,4]` gives `[1,3,4,2]`: no left boundary, leaves 3 and 4, right boundary 2.

**Pattern:** Tree DFS

**How to recognize it:** The statement names a left boundary, leaves and a reversed right boundary, as in P7. Here is a second technique, for "do it in one walk".

**Key idea:** Do one depth-first walk, and give each call two flags: "I am on the left edge" and "I am on the right edge". Add left edge nodes and leaves **before** the children (preorder), so they go downwards and left to right. Add right edge nodes **after** the children (postorder), so they come out bottom up. No list has to be reversed.

A child stays on the left edge if it is the left child of an edge node. A right child stays on it only when there is no left child. The right edge mirrors this.

**Dry run** on the tree of section 1, in the order the calls start:

| Node | Edge flag | Leaf? | Added before its children | Added after its children |
|---|---|---|---|---|
| 2 | left | no | 2 | |
| 4 | left | yes | 4 | |
| 5 | none | no | | |
| 7 | none | yes | 7 | |
| 3 | right | no | | 3, after node 6 is done |
| 6 | right | yes | 6 | |

With the root first, the result is `1 2 4 7 6 3`.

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
    vector<int> boundaryOfBinaryTree(TreeNode* root) {
        if (!root) return {};
        vector<int> result = {root->val};
        walk(root->left, true, false, result);
        walk(root->right, false, true, result);
        return result;
    }

private:
    void walk(TreeNode* node, bool leftEdge, bool rightEdge, vector<int>& result) {
        if (!node) return;
        bool leaf = !node->left && !node->right;
        if (leftEdge || leaf) result.push_back(node->val);
        walk(node->left, leftEdge, rightEdge && !node->right, result);
        walk(node->right, leftEdge && !node->left, rightEdge, result);
        if (rightEdge && !leaf) result.push_back(node->val);  // a leaf was added already
    }
};

int main() {
    Solution solution;
    TreeNode c(3), d(4), b(2, &c, &d), a(1, nullptr, &b);
    assert((solution.boundaryOfBinaryTree(&a) == vector<int>{1, 3, 4, 2}));
    assert((solution.boundaryOfBinaryTree(&c) == vector<int>{3}));  // the root alone
    // [1,2,3,4,5,6,null,null,null,7,8,9,10]
    TreeNode g(7), h(8), i(9), j(10), p(4), q(5, &g, &h), s(6, &i, &j), t(2, &p, &q), u(3, &s), r(1, &t, &u);
    assert((solution.boundaryOfBinaryTree(&r) == vector<int>{1, 2, 4, 7, 8, 9, 10, 6, 3}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each node is handled once. O(h) space for the recursion.

### P9. Morris inorder traversal (Classic, Medium)

**Problem:** Return the inorder list using only O(1) extra space (the output list does not count). The tree must be unchanged at the end.

**Example:** the search tree `[4,2,5,1,3]` gives `[1,2,3,4,5]`.

**Pattern:** Tree DFS

**How to recognize it:** "Without recursion **and** without a stack", or "O(1) extra space", on a tree with no parent pointers.

**Brute force:** The loop of P2 uses O(h) extra space.

**Key idea:** Before going left, make the inorder predecessor point back to the current node. When you find that pointer already there, the left side is done. [Section 3](#3-morris-traversal-no-stack-at-all) traces this exact tree.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) : val(v), left(l), right(r) {}
};

vector<int> morris(TreeNode* root, bool preorder) {
    vector<int> result;
    TreeNode* cur = root;
    while (cur) {
        if (!cur->left) {
            result.push_back(cur->val);
            cur = cur->right;  // a real child or a thread
            continue;
        }
        TreeNode* before = cur->left;  // find the inorder predecessor
        while (before->right && before->right != cur) before = before->right;
        if (!before->right) {  // first arrival
            if (preorder) result.push_back(cur->val);
            before->right = cur;
            cur = cur->left;
        } else {  // back through the thread
            before->right = nullptr;  // restore the tree
            if (!preorder) result.push_back(cur->val);
            cur = cur->right;
        }
    }
    return result;
}

int main() {
    TreeNode n1(1), n3(3), n2(2, &n1, &n3), n5(5), n4(4, &n2, &n5);
    assert((morris(&n4, false) == vector<int>{1, 2, 3, 4, 5}));
    assert((morris(&n4, true) == vector<int>{4, 2, 1, 3, 5}));
    assert(n1.right == nullptr && n3.right == nullptr);  // every thread was removed
    assert(morris(nullptr, false).empty());
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time. Each node with a left child walks its predecessor path twice. Different paths never share a node, so all searches together cost O(n). O(1) extra space.

**Follow-up:** "Morris preorder?" Visit the node when you create its thread, not when you remove it. The code shows both. For postorder, swap left and right in that preorder version, then reverse the list.

### P10. Threaded binary tree (Classic, Medium)

**Problem:** Build a binary search tree in which every missing right child is replaced by a permanent thread to the inorder successor (the next node in inorder). Values are distinct. Support insert, search, delete and a full inorder walk without recursion or a stack.

**Example:** after inserting 5, 3, 8, 1, 4 the tree looks like this.

```text
        5
      /   \
     3     8 ~> null
   /   \
  1     4        1 ~> 3     4 ~> 5
```

**Pattern:** Data structure implementation

**How to recognize it:** "Find the next node in sorted order quickly, with no stack and no parent pointer." One flag per node pays for that.

**Key idea:** Each node has a flag that says what its right pointer means. The successor of a node is its thread, or else the leftmost node of its right subtree. Insert and delete must keep every thread correct:

- A new **left** child threads to its parent. A new **right** child takes over its parent's thread.
- To delete a node with two children, copy the successor's value into it, then delete the successor, which has no left child.
- If the removed node has a left subtree, the rightmost node there has a thread to it. Redirect that thread.
- A removed right leaf gives its thread back to its parent.

The program prints the values in order after each operation. `3~>5` means that 3 has a thread to 5.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class ThreadedBST {  // right-threaded binary search tree, no duplicates
    struct Node {
        int val;
        Node* left = nullptr;
        Node* right;         // a child, or a thread to the inorder successor
        bool thread = true;  // true: right is not a child
        Node(int v, Node* r) : val(v), right(r) {}
    };
    Node* root = nullptr;

    static Node* leftmost(Node* node) {
        while (node && node->left) node = node->left;
        return node;
    }
    static Node* successor(Node* node) {
        return node->thread ? node->right : leftmost(node->right);
    }
    static void collect(Node* node, vector<Node*>& out) {  // uses real children only
        if (!node) return;
        collect(node->left, out);
        out.push_back(node);
        if (!node->thread) collect(node->right, out);
    }

public:
    ThreadedBST() = default;
    ThreadedBST(const ThreadedBST&) = delete;
    ThreadedBST& operator=(const ThreadedBST&) = delete;
    ~ThreadedBST() {
        for (Node* node = leftmost(root); node;) {
            Node* following = successor(node);  // read it before deleting
            delete node;
            node = following;
        }
    }

    bool contains(int val) const {
        Node* cur = root;
        while (cur && cur->val != val) {
            if (val < cur->val) cur = cur->left;
            else cur = cur->thread ? nullptr : cur->right;
        }
        return cur != nullptr;
    }

    bool insert(int val) {
        if (!root) {
            root = new Node(val, nullptr);
            return true;
        }
        Node* cur = root;
        while (cur->val != val) {
            if (val < cur->val) {
                if (!cur->left) {
                    cur->left = new Node(val, cur);  // its successor is the parent
                    return true;
                }
                cur = cur->left;
            } else {
                if (cur->thread) {
                    cur->right = new Node(val, cur->right);  // takes over the thread
                    cur->thread = false;
                    return true;
                }
                cur = cur->right;
            }
        }
        return false;
    }

    bool erase(int val) {
        Node* parent = nullptr;
        Node* cur = root;
        while (cur && cur->val != val) {
            parent = cur;
            if (val < cur->val) cur = cur->left;
            else cur = cur->thread ? nullptr : cur->right;
        }
        if (!cur) return false;
        if (cur->left && !cur->thread) {  // two children
            Node* target = cur;
            parent = cur;
            cur = cur->right;
            while (cur->left) {
                parent = cur;
                cur = cur->left;
            }
            target->val = cur->val;  // now remove the successor instead
        }
        Node* child = nullptr;  // cur has at most one child
        if (cur->left) {
            child = cur->left;
            Node* before = child;
            while (!before->thread) before = before->right;
            before->right = cur->right;  // skip the node that goes away
        } else if (!cur->thread) {
            child = cur->right;
        }
        if (!parent) {
            root = child;
        } else if (parent->left == cur) {
            parent->left = child;
        } else if (child) {
            parent->right = child;
        } else {
            parent->right = cur->right;  // the parent inherits the thread
            parent->thread = true;
        }
        delete cur;
        return true;
    }

    vector<int> values() const {  // inorder, with O(1) extra space
        vector<int> result;
        for (Node* n = leftmost(root); n; n = successor(n)) result.push_back(n->val);
        return result;
    }

    string describe() const {
        string text;
        for (Node* n = leftmost(root); n; n = successor(n)) {
            if (!text.empty()) text += ' ';
            text += to_string(n->val);
            if (n->thread) text += "~>" + (n->right ? to_string(n->right->val) : string("null"));
        }
        return text.empty() ? "(empty)" : text;
    }

    bool valid() const {  // sorted, and every thread points to the true successor
        vector<Node*> order;
        collect(root, order);
        for (size_t i = 0; i < order.size(); i++) {
            Node* following = i + 1 < order.size() ? order[i + 1] : nullptr;
            if (following && following->val <= order[i]->val) return false;
            if (order[i]->thread && order[i]->right != following) return false;
            if (!order[i]->thread && !order[i]->right) return false;
        }
        return true;
    }
};

int main() {
    ThreadedBST tree;
    for (int x : {5, 3, 8, 1, 4}) {
        tree.insert(x);
        cout << "insert " << x << ": " << tree.describe() << "\n";
    }
    assert(!tree.insert(4) && tree.contains(4) && !tree.contains(7));
    for (int x : {1, 4, 5, 8, 3}) {
        assert(tree.erase(x) && tree.valid());
        cout << "erase " << x << ": " << tree.describe() << "\n";
    }
    assert(!tree.erase(3) && !tree.contains(3));  // empty tree

    mt19937 random(7);  // fixed seed
    ThreadedBST big;
    set<int> model;
    for (int step = 0; step < 4000; step++) {
        int x = random() % 60;
        if (random() % 2) assert(big.insert(x) == model.insert(x).second);
        else assert(big.erase(x) == (model.erase(x) == 1));
        assert(big.valid() && big.contains(x) == (model.count(x) == 1));
        assert(big.values() == vector<int>(model.begin(), model.end()));
    }
}
```

```text output
insert 5: 5~>null
insert 3: 3~>5 5~>null
insert 8: 3~>5 5 8~>null
insert 1: 1~>3 3~>5 5 8~>null
insert 4: 1~>3 3 4~>5 5 8~>null
erase 1: 3 4~>5 5 8~>null
erase 4: 3~>5 5 8~>null
erase 5: 3~>8 8~>null
erase 8: 3~>null
erase 3: (empty)
```

**Complexity:** insert, search and delete take O(h). A full walk takes O(n) time and O(1) extra space. The tree is not balanced, so h can be n.

**Follow-up:** "What does a fully threaded tree add?" Empty left pointers become threads to the inorder predecessor, so you can walk backwards too.

### P11. Vertical Order Traversal of a Binary Tree ([LeetCode 987](https://leetcode.com/problems/vertical-order-traversal-of-a-binary-tree/), Hard)

**Problem:** Return the values column by column from left to right, each column from top to bottom. Nodes in the same row **and** column are ordered by value.

**Example:** `[1,2,3,4,6,5,7]` gives `[[4],[2],[1,5,6],[3],[7]]`. Nodes 6 and 5 share row 2 of column 0, so 5 comes first. LeetCode 314 would give `[1,6,5]` for that column.

**Pattern:** Tree DFS, Sorting with custom order

**How to recognize it:** Columns again, but the tie rule uses **values**. The order no longer comes from any walk, so you must sort.

**Key idea:** Turn every node into the triple (column, row, value). Sorting triples compares the column first, then the row, then the value, which is exactly the required order. Then cut the sorted list where the column changes.

**Dry run:** the sorted triples.

```text
(-2,2,4) | (-1,1,2) | (0,0,1) (0,2,5) (0,2,6) | (1,1,3) | (2,2,7)
   [4]   |    [2]   |         [1,5,6]         |   [3]   |   [7]
```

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
    vector<vector<int>> verticalTraversal(TreeNode* root) {
        vector<tuple<int, int, int>> cells;  // column, row, value: this is the sort order
        collect(root, 0, 0, cells);
        sort(cells.begin(), cells.end());
        vector<vector<int>> result;
        int lastColumn = INT_MIN;
        for (auto [column, row, value] : cells) {
            if (column != lastColumn) result.push_back({});
            lastColumn = column;
            result.back().push_back(value);
        }
        return result;
    }

private:
    void collect(TreeNode* node, int row, int column, vector<tuple<int, int, int>>& cells) {
        if (!node) return;
        cells.push_back({column, row, node->val});
        collect(node->left, row + 1, column - 1, cells);
        collect(node->right, row + 1, column + 1, cells);
    }
};

int main() {
    Solution solution;
    TreeNode d(4), f(6), e(5), g(7), b(2, &d, &f), c(3, &e, &g), a(1, &b, &c);
    assert((solution.verticalTraversal(&a) == vector<vector<int>>{{4}, {2}, {1, 5, 6}, {3}, {7}}));
    assert((solution.verticalTraversal(&d) == vector<vector<int>>{{4}}));  // one node
    // In column 1 the row decides first: 9 (row 1) stays above 2 (row 3).
    TreeNode s(2), t(4, nullptr, &s), u(8, nullptr, &t), v(9), top(1, &u, &v);
    assert((solution.verticalTraversal(&top) == vector<vector<int>>{{8}, {1, 4}, {9, 2}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for the sort. O(n) space for the triples and the recursion.

### P12. Recover a Tree From Preorder Traversal ([LeetCode 1028](https://leetcode.com/problems/recover-a-tree-from-preorder-traversal/), Hard)

**Problem:** A binary tree was written in preorder: each node as `d` dashes and then its value, where the **depth** `d` is the number of edges from the root. A node with only one child has it on the **left**. Rebuild the tree from this string `traversal` and return its root (1 to 1000 nodes, values 1 to 10^9).

**Example:** `"1-2--3---4--5-6"` gives `[1,2,6,3,5,null,null,4]`. `2` and `6` have one dash, so they are the children of `1`.

```text
        1
       / \
      2   6
     / \
    3   5
   /
  4
```

**Pattern:** Tree construction, Stack simulation

**How to recognize it:** The input is one **preorder** string, and the dashes give the **depth** of every node. "One child means left child" removes the only doubt about sides. The stack in [section 2](#2-one-walk-three-moments) holds the path from the root to the current node. Here you rebuild that path while you read.

**Brute force:** Follow the definition. The first number is the root. Cut the rest where a run of exactly one dash starts: each piece is a child's subtree. Cut each piece at runs of exactly two dashes, and so on. Every level reads its pieces again, so the cost is O(L * h) for a string of length L and a tree of height h. In a chain of n nodes, h = n and L grows like n^2, so this is O(n^3).

**Key idea:** In preorder, the parent of a new node at depth `d` is the latest earlier node at depth `d - 1`. Why: after a parent, preorder writes its left subtree and then its right one, so any node between the parent and this child is at depth `d` or more. Keep the path from the root to the last node on a stack, so that position `k` holds the node at depth `k`.

- Pop until the stack has exactly `d` nodes. The popped subtrees are finished, because preorder never returns to a subtree that it has left.
- The top is now the parent. If its left side is empty, the new node goes there: it is the first child, and a lone child is a left child. Otherwise it goes right.
- Push the new node.

**Dry run:** on the example. The right end of the stack is the top.

| Depth, value | Popped | Attached as | Stack after |
|---|---|---|---|
| 0, 1 | | the root | `1` |
| 1, 2 | | left of 1 | `1 2` |
| 2, 3 | | left of 2 | `1 2 3` |
| 3, 4 | | left of 3 | `1 2 3 4` |
| 2, 5 | 4, 3 | right of 2 | `1 2 5` |
| 1, 6 | 5, 2 | right of 1 | `1 6` |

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
    TreeNode* recoverFromPreorder(string traversal) {
        vector<TreeNode*> path;  // a stack: path[k] is the node at depth k
        int i = 0, length = (int)traversal.size();
        while (i < length) {
            int depth = 0;
            while (traversal[i] == '-') {  // stops in range: a value follows the dashes
                depth++;
                i++;
            }
            int value = 0;  // a value can have many digits, and 10^9 fits in int
            while (i < length && traversal[i] != '-') {
                value = value * 10 + (traversal[i] - '0');
                i++;
            }
            TreeNode* node = new TreeNode(value);
            path.resize(depth);  // pops the finished nodes, so the parent is on top
            if (!path.empty()) {
                if (!path.back()->left) path.back()->left = node;
                else path.back()->right = node;
            }
            path.push_back(node);
        }
        return path[0];  // only the root has depth 0, so it was never popped
    }
};

vector<int> levels(TreeNode* root) {  // level order, 0 for a missing child, end zeros cut
    vector<int> result;
    queue<TreeNode*> waiting;
    waiting.push(root);
    while (!waiting.empty()) {
        TreeNode* node = waiting.front();
        waiting.pop();
        result.push_back(node ? node->val : 0);
        if (node) {
            waiting.push(node->left);
            waiting.push(node->right);
        }
    }
    while (!result.empty() && result.back() == 0) result.pop_back();
    return result;
}

void destroy(TreeNode* node) {
    if (!node) return;
    destroy(node->left);
    destroy(node->right);
    delete node;
}

void check(const string& traversal, const vector<int>& expected) {
    TreeNode* root = Solution().recoverFromPreorder(traversal);
    assert(levels(root) == expected);
    destroy(root);
}

int main() {
    check("1-2--3---4--5-6", {1, 2, 6, 3, 5, 0, 0, 4});
    check("1000000000", {1000000000});                        // one node, largest value
    check("1-401--349---90--88", {1, 401, 0, 349, 88, 90});  // long values, lone left children
    string chain = "1";                                       // the deepest input: 1000 nodes in a chain
    for (int depth = 1; depth < 1000; depth++) chain += string(depth, '-') + "1";
    TreeNode* root = Solution().recoverFromPreorder(chain);
    int count = 0;
    for (TreeNode* node = root; node; node = node->left) {
        assert(!node->right);
        count++;
    }
    assert(count == 1000);
    destroy(root);
    cout << "All tests passed\n";
}
```

**Complexity:** O(L) time for a string of length L: each character is read once, and each node is pushed once and popped at most once. O(h) extra space for the stack, not counting the input and the new tree.

**Edge cases:** one node; values with several digits; a next node that is several levels higher; a long chain, where most of the string is dashes.

**Follow-up:** "What if a lone child could be on either side?" Then the string no longer fixes the tree: `"1-2"` could mean a left or a right child. The writer must record more, such as a mark for each missing child.

## Common pitfalls

1. **Pushing the left child first in iterative preorder.** The stack then returns the right child first, and you get "node, right, left". Push right, then left.
2. **Writing `while (!waiting.empty())` for iterative inorder.** The stack is empty at the start, and again after the root is popped. Use `while (cur || !waiting.empty())`.
3. **Breaking Morris.** Without the test `before->right != cur`, the predecessor search follows the thread and loops forever. Returning early leaves threads in the tree.
4. **Taking `waiting.size()` in the loop condition of level order.** The queue grows while you read it, so rows merge. Store the size first.
5. **Mixing up 314 and 987.** Same row and column means "left to right" in 314 and "smaller value first" in 987.
6. **Listing boundary nodes twice.** Keep leaves out of both edges, and handle a root that is a leaf on its own.

## Practice list

- [ ] [N-ary Tree Preorder Traversal](https://leetcode.com/problems/n-ary-tree-preorder-traversal/) (LeetCode 589, Easy): push the children in reverse order.
- [ ] [Leaf-Similar Trees](https://leetcode.com/problems/leaf-similar-trees/) (LeetCode 872, Easy): collect the leaves of both trees from left to right.
- [ ] [Flip Binary Tree To Match Preorder Traversal](https://leetcode.com/problems/flip-binary-tree-to-match-preorder-traversal/) (LeetCode 971, Medium): swap when the left value is not the expected one.
- [ ] [Recover Binary Search Tree](https://leetcode.com/problems/recover-binary-search-tree/) (LeetCode 99, Medium): find the places where inorder goes down.

## Interview questions

<details>
<summary><strong>Q1. Why is iterative postorder harder than iterative preorder?</strong></summary>

In preorder you visit a node when you pop it and then forget it. In postorder it waits for both subtrees, so you see it on the stack more than once. You need the last visited node or a stage number. Or you build "node, right, left" and reverse it.

</details>

<details>
<summary><strong>Q2. How can Morris traversal use O(1) space and still run in O(n)?</strong></summary>

It stores the way back inside the tree, in right pointers that were empty. Each predecessor path is walked once to create the thread and once to remove it, and different nodes have separate paths. So the total work is O(n). The cost is that the tree changes during the walk, so no other code may read it at that time.

</details>

<details>
<summary><strong>Q3. Can you rebuild a binary tree from one traversal list?</strong></summary>

No: two different trees can give the same list. A lone left child and a lone right child give the same preorder. With distinct values, inorder together with preorder or postorder fixes the tree. Preorder that also records the empty children is enough on its own. See [tree construction](05-tree-construction-and-serialization.md).

</details>

<details>
<summary><strong>Q4. When do you prefer your own stack over recursion?</strong></summary>

When the tree can be very deep, because the call stack can overflow. Also when the walk must pause and continue later, as in an iterator. Both ways use O(h) memory.

</details>
