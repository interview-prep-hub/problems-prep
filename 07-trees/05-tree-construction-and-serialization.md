# Tree Construction and Serialization

> **Level:** Intermediate · **Priority:** T1 · **Time:** 240 min · **Read first:** [Binary trees from zero](01-binary-tree-from-zero.md), [Tree traversals](02-tree-traversals.md) · **Next:** [Binary search trees from zero](06-bst-from-zero.md)

This chapter teaches how to build a tree from lists, how to turn a tree into a string and back, and how to find equal subtrees. All of it rests on one question: which item is the root, and which items belong to each side?

## Quick revision

- **Build recipe:** find the root of the current piece, split the rest into a left piece and a right piece, and recurse on both.
- **Preorder alone is not enough:** it names each parent first, but it does not say where the left subtree ends.
- **Preorder + inorder:** the next preorder value is the root. Its position in inorder splits the left side from the right side. Build **left first**.
- **Inorder + postorder:** read postorder from the **back**. Build **right first**.
- Keep a map from value to inorder index. Building then takes O(n) time on average, not O(n^2). The values must be **distinct**.
- **Preorder + postorder:** with distinct values, the tree is unique exactly when no node has only one child.
- **Sorted array to balanced BST:** the middle value is the root. In a BST (binary search tree), each node is larger than its whole left subtree and smaller than its whole right subtree.
- **Sorted linked list to balanced BST:** count the nodes, then create them in inorder while you walk the list once.
- **Maximum binary tree:** the largest value is the root. A decreasing stack builds it in O(n).
- **Serialize any binary tree:** preorder with a marker such as `#` for every missing child. n nodes give n + 1 markers.
- **Serialize a BST:** preorder values only. Rebuild with an upper bound.
- **Equal subtrees:** give each subtree an id, looked up by (value, left id, right id). Equal subtrees get equal ids.
- **Expression tree from postfix:** a stack. An operator pops its right child first, then its left child.
- **Merging small BSTs:** start at the root value that no child has, attach by value, and check bounds.

## How to recognize it

Ask these questions. Question 1 must be yes. To build a tree, 2 to 4 must be yes too.

1. Does the problem go between a tree and another form (arrays, a string, small trees), or compare whole subtrees?
2. For any piece of the input, can you say which item is its **root**?
3. Can you say which items go to the **left** subtree and which go to the **right**?
4. Is each side a smaller problem of the same kind?

Questions 2 and 3 are the whole solution. Each input answers them in its own way:

| You are given | Root of a piece | Where it splits |
|---|---|---|
| Preorder and inorder | First value of the preorder piece | At the root's position in inorder |
| Inorder and postorder | Last value of the postorder piece | At the root's position in inorder |
| Preorder and postorder | First value of the preorder piece | The second preorder value ends the left piece in postorder |
| Sorted array or list | The middle item | Before and after the middle |
| "The largest value is the root" | The largest value | Before and after it |
| Preorder of a BST | The next value | Smaller values left, larger values right |
| Preorder with null markers | The next token | The whole left subtree is read, then the right |
| Postfix expression | An operator | The two newest finished subtrees on a stack |

| Words in the problem | What they tell you |
|---|---|
| "construct the tree" from two traversals | Split at the root, with a value-to-index map |
| "preorder and postorder", "return any of them" | Several trees may fit. Treat a single child as a left child |
| "sorted" and "height-balanced" | The middle item is the root |
| "the maximum is the root", then both sides | Split at the maximum, or use a monotonic stack |
| "postfix", "expression tree" | A stack of subtrees |
| "replace a leaf with the tree whose root has the same value" | Map root value to tree, grow from the root value that no child has |
| "serialize", "deserialize", "encode and decode", "store or send a tree" | Preorder with null markers, or level order with null markers |
| "binary search tree" with "as compact as possible" | No null markers: the values already fix the shape |
| "duplicate subtrees", "identical subtrees", "how many different subtrees" | Subtree ids |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "return the inorder (or preorder) of this tree" | [Tree traversals](02-tree-traversals.md) | You already have the tree. You only walk it. |
| "is t a subtree of s" (one pair of trees) | [Tree DFS problems](03-tree-dfs-problems.md) | One search for one pattern. You do not need ids for every subtree. |
| "insert and delete keys" in a BST | [Binary search trees from zero](06-bst-from-zero.md) | The tree changes one key at a time. |
| "stay balanced while keys keep arriving" | [AVL trees](07-avl-tree.md) | The middle-item trick needs all the data at the start. |
| "here is a list of edges or a parent array" | [N-ary and general trees](14-n-ary-trees.md) | The links are given. You attach children and find the root. |
| "calculate the value of this expression string" | [Stacks for expressions](../03-linked-lists-stacks-queues/06-stack-expressions-and-parentheses.md) | Only the number is needed, so no tree has to be built. |

## 1. The idea in plain English

You take a shelf apart to move house. You write notes so that a friend can rebuild **exactly** the same shelf. If the notes allow two different shelves, they are not good enough.

A tree in memory is nodes and pointers. A saved address means nothing on another machine, so you write the tree as a flat list. This is **serialization**. Reading the list and building the tree again is **deserialization**.

### Why preorder alone is not enough

**Preorder** visits the node, then the left subtree, then the right subtree. **Inorder** visits left, node, right. **Postorder** visits left, right, node.

```text
  tree A      tree B
    1           1
   /             \
  2               2

preorder     1 2     1 2     same
postorder    2 1     2 1     same
inorder      2 1     1 2     different
```

Both trees have preorder `1 2`. The list says that 1 is the parent, but not on which side 2 hangs. With three values `1 2 3`, five different trees have that preorder.

You need extra information. There are four common sources:

1. A **second list**: inorder (sections 2 and 3).
2. **Null markers**, which record the empty places (section 5).
3. A **rule about values**, such as the BST rule (section 5).
4. A **known number of children** for each node, such as two for every operator ([P8](#p8-build-and-evaluate-an-expression-tree-classic-medium)).

## 2. Build from preorder and inorder

Take `preorder = [3, 9, 20, 15, 7]` and `inorder = [9, 3, 15, 20, 7]`.

- Preorder starts with the root, so the root is `3`.
- In inorder, everything left of `3` is in the left subtree. Everything right of `3` is in the right subtree.

```text
preorder:  [3]  [9]  [20 15 7]
          root  left   right

inorder:   [9]  [3]  [15 20 7]
          left  root   right
```

Now each side is the same problem again. Preorder lists the root, then the **whole left subtree**, then the right subtree. So if you build left first, the next unused preorder value is always the root of the piece you are building.

```text
take 3: inorder splits      take 9: a leaf        take 20: [15] 20 [7]    take 15, then 7

       3                         3                       3                      3
     /   \                     /   \                   /   \                  /   \
  [9]     [15 20 7]           9     [15 20 7]         9     20               9     20
                                                           /  \                   /  \
                                                        [15]  [7]               15    7
```

In code, a piece is a range `[lo, hi)` of inorder: `lo` is included and `hi` is not. `lo == hi` means an empty piece.

| Call | Inorder piece | Root taken (preorder index) | Left call | Right call |
|---|---|---|---|---|
| build(0, 5) | 9 3 15 20 7 | 3 (0) | build(0, 1) | build(2, 5) |
| build(0, 1) | 9 | 9 (1) | build(0, 0), empty | build(1, 1), empty |
| build(2, 5) | 15 20 7 | 20 (2) | build(2, 3) | build(4, 5) |
| build(2, 3) | 15 | 15 (3) | build(2, 2), empty | build(3, 3), empty |
| build(4, 5) | 7 | 7 (4) | build(4, 4), empty | build(5, 5), empty |

**The map.** A linear search for the root in inorder can cost O(n) per call. Store `value -> inorder index` in a hash map first. Each lookup then takes O(1) on average.

**Distinct values are required.** With `preorder = [1, 1]` and `inorder = [1, 1]`, both tree A and tree B from section 1 fit (put 1 in place of 2).

## 3. Other pairs

With distinct values:

| Pair | One tree only? | How to find root and split |
|---|---|---|
| preorder + inorder | Yes | First of preorder, split inorder |
| postorder + inorder | Yes | Last of postorder, split inorder |
| level order (top to bottom, left to right) + inorder | Yes | First of level order, split inorder. Each side keeps its values in their level-order order |
| preorder + postorder | Only if no node has exactly one child | See [P6](#p6-construct-binary-tree-from-preorder-and-postorder-traversal-leetcode-889-medium) |

**Why preorder + postorder can fail, in both directions.**

- If some node has exactly one child, move that child to the other side. Neither preorder nor postorder changes, as trees A and B show. So the tree is not unique.
- The two lists always fix who is whose ancestor: `a` is an ancestor of `b` (on the path from the root down to `b`) exactly when `a` comes before `b` in preorder and after `b` in postorder. This fixes every parent, and preorder fixes the order of siblings. The only open choice is the side of an **only** child. If no node has one child, nothing is open.

## 4. Sorted data to a balanced BST

A tree is **height-balanced** when, at every node, the heights of the two subtrees differ by at most 1.

In a BST, inorder gives the values in sorted order. So a sorted array **is** the inorder list, and you may choose any item as the root. Choose the middle one, so that both sides get almost the same number of items.

For an even count there are two middle items, and both give a balanced tree.

## 5. Serialization

### With null markers

Write the preorder, and write `#` every time a child is missing.

```text
      1
     / \            serialized:  1 2 # # 3 4 # # 5 # #
    2   3
       / \
      4   5
```

**Why this gives exactly one tree.** Read one **token** (one item of the list, such as `12` or `#`). If it is `#`, this subtree is empty and finished. If it is a number, it is a root. Read one complete left subtree, then one complete right subtree. No step has a choice, and each subtree ends at a known token.

**Count:** n nodes have 2n child places. n - 1 of them hold a node (every node except the root). So there are **n + 1** markers, and 2n + 1 tokens.

| Format | Can you rebuild the tree? |
|---|---|
| Preorder with markers | Yes |
| Postorder with markers | Yes: read from the back, as root, right, left |
| Level order with markers (LeetCode's format) | Yes: see [Binary trees from zero](01-binary-tree-from-zero.md) |
| Inorder with markers | **No.** It is always `# v # v ... v #`, so the markers say nothing. Trees A and B (with equal values) look the same |

Always put a **separator** between tokens. Without it, `12` could be one value or two.

### A BST needs no markers

The inorder list of a BST is its values in sorted order. So the preorder alone gives you both lists of section 2, if the values are distinct. [P7](#p7-construct-binary-search-tree-from-preorder-traversal-leetcode-1008-medium) shows how to rebuild in O(n) without sorting. Postorder alone also works: read it from the back, build right first, and use a lower bound.

Inorder alone does **not** work for a BST. `1 2` can be root 1 with a right child, or root 2 with a left child.

## 6. Hashing subtrees

To find equal subtrees quickly, turn each subtree into a **key** and put the keys in a map.

**Way 1: the serialized string, with markers.** Equal strings mean equal subtrees. But each string contains those of all descendants, so a long chain needs O(n^2) characters.

**Way 2: ids.** Work from the bottom up. The empty tree has id 0. A node is described by three small numbers: its value, the id of its left subtree and the id of its right subtree. If this triple is new, give it the next free id. If you saw it before, reuse the old id.

```text
        1                 postorder visit:
      /   \               leaf 2:    (2, 0, 0)  new        -> id 1
     2     3              leaf 2:    (2, 0, 0)  seen       -> id 1
          /               node 3:    (3, 1, 0)  new        -> id 2
         2                root 1:    (1, 1, 2)  new        -> id 3
```

Two subtrees get the same id **exactly when** they are equal. If they are equal, their children are equal and get equal ids, so the triples match. If the ids match, the triples match, so the values match and, by the same argument one level down, the children are equal.

A number from a hash formula can **collide**: two different trees get the same number. Ids from a map never do.

## 7. Solved problems

Tests compare trees with `show`, the preorder with `#` markers (section 5). On LeetCode, `TreeNode` already exists, so paste only the class.

### P1. Convert Sorted Array to Binary Search Tree ([LeetCode 108](https://leetcode.com/problems/convert-sorted-array-to-binary-search-tree/), Easy)

**Problem:** Given values in strictly increasing order (at least one), build a height-balanced BST that holds them.

**Example:** `[-10,-3,0,5,9]` can give root `0`, with `-3` (left child `-10`) and `9` (left child `5`). Other balanced answers are accepted.

**Pattern:** Tree construction, Divide and conquer

**How to recognize it:** "Sorted" plus "BST" means you hold the inorder list. "Balanced" tells you which root to pick.

**Brute force:** Insert the values one by one into an empty BST. Sorted input makes a chain: O(n^2) time, and not balanced.

**Key idea:** The middle value is the root. The values before it build the left subtree, and the values after it build the right subtree.

**Dry run:** `mid = lo + (hi - lo) / 2`.

| Call `[lo, hi)` | mid | Node | Left call | Right call |
|---|---|---|---|---|
| [0, 5) | 2 | 0 | [0, 2) | [3, 5) |
| [0, 2) | 1 | -3 | [0, 1) | [2, 2), empty |
| [0, 1) | 0 | -10 | empty | empty |
| [3, 5) | 4 | 9 | [3, 4) | [5, 5), empty |
| [3, 4) | 3 | 5 | empty | empty |

**Why it is balanced:** the two sides differ by at most one item. A part with n items has a height equal to the number of binary digits of n (5 is `101`, height 3), because its larger side has n / 2 items. Two sizes that differ by one have digit counts that differ by at most one.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left = nullptr, *right = nullptr;
    TreeNode(int x) : val(x) {}
};

string show(TreeNode* t) {  // preorder, with # for a missing child
    if (!t) return "# ";
    return to_string(t->val) + " " + show(t->left) + show(t->right);
}

class Solution {
public:
    TreeNode* sortedArrayToBST(vector<int>& nums) {
        return build(nums, 0, (int)nums.size());
    }
private:
    TreeNode* build(const vector<int>& nums, int lo, int hi) {  // uses nums[lo, hi)
        if (lo == hi) return nullptr;
        int mid = lo + (hi - lo) / 2;  // equal halves keep the height small
        TreeNode* root = new TreeNode(nums[mid]);
        root->left = build(nums, lo, mid);
        root->right = build(nums, mid + 1, hi);
        return root;
    }
};

int balancedHeight(TreeNode* t) {  // the height, or -1 if some node is not balanced
    if (!t) return 0;
    int a = balancedHeight(t->left), b = balancedHeight(t->right);
    if (a < 0 || b < 0 || abs(a - b) > 1) return -1;
    return 1 + max(a, b);
}

int main() {
    Solution s;
    vector<int> a = {-10, -3, 0, 5, 9}, one = {7}, two = {1, 3};
    assert(show(s.sortedArrayToBST(a)) == "0 -3 -10 # # # 9 5 # # # ");
    assert(show(s.sortedArrayToBST(one)) == "7 # # ");
    assert(show(s.sortedArrayToBST(two)) == "3 1 # # # ");  // upper middle is the root
    vector<int> nums;
    for (int n = 1, digits = 0; n <= 64; n++) {
        if ((n & (n - 1)) == 0) digits++;  // a power of two adds a binary digit
        nums.push_back(2 * n);
        assert(balancedHeight(s.sortedArrayToBST(nums)) == digits);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one call per value plus the empty calls. O(log n) space for the call stack, besides the n nodes of the answer.

**Follow-up:** "Rebalance a BST." Put its inorder into an array and run this ([LeetCode 1382](https://leetcode.com/problems/balance-a-binary-search-tree/)).

### P2. Maximum Binary Tree ([LeetCode 654](https://leetcode.com/problems/maximum-binary-tree/), Medium)

**Problem:** Given at most 1000 distinct numbers, make the largest one the root. Build the left subtree the same way from the numbers before it, and the right subtree from the numbers after it.

**Example:** `[3,2,1,6,0,5]` gives:

```text
        6
      /   \
     3     5
      \   /
       2 0
        \
         1
```

**Pattern:** Tree construction, Monotonic stack

**How to recognize it:** The statement tells you the root (the maximum) and the split (before and after). A tree in which every parent is larger than its children, and inorder is the array order, is called a **Cartesian tree**.

**Brute force:** Follow the definition: scan the range for the maximum, then recurse on both sides. It is O(n^2) time for a sorted array. Say this first: it passes here.

**Key idea:** Read from left to right. Keep the **right edge** of the tree so far (root, its right child, and so on) on a stack. Its values decrease. A new value `x` is the last in inorder, so it must join that edge. Smaller nodes on the edge come before `x`, so they become its left subtree. A larger node above them takes `x` as its right child.

**Dry run:**

| x | Popped | Left child of x | x becomes right child of | Stack after (bottom first) |
|---|---|---|---|---|
| 3 | none | none | none | 3 |
| 2 | none | none | 3 | 3 2 |
| 1 | none | none | 2 | 3 2 1 |
| 6 | 1, 2, 3 | 3 | none | 6 |
| 0 | none | none | 6 | 6 0 |
| 5 | 0 | 0 | 6 | 6 5 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left = nullptr, *right = nullptr;
    TreeNode(int x) : val(x) {}
};

string show(TreeNode* t) {
    if (!t) return "# ";
    return to_string(t->val) + " " + show(t->left) + show(t->right);
}

class Solution {
public:
    TreeNode* constructMaximumBinaryTree(vector<int>& nums) {
        vector<TreeNode*> edge;  // right edge of the tree so far, values decreasing
        for (int x : nums) {
            TreeNode* node = new TreeNode(x);
            while (!edge.empty() && edge.back()->val < x) {
                node->left = edge.back();  // the last one popped is the one that stays
                edge.pop_back();
            }
            if (!edge.empty()) edge.back()->right = node;
            edge.push_back(node);
        }
        return edge.empty() ? nullptr : edge.front();  // the bottom is the root
    }
};

int main() {
    Solution s;
    vector<int> a = {3, 2, 1, 6, 0, 5}, one = {7}, rising = {1, 2, 3};
    assert(show(s.constructMaximumBinaryTree(a)) == "6 3 # 2 # 1 # # 5 0 # # # ");
    assert(show(s.constructMaximumBinaryTree(one)) == "7 # # ");
    assert(show(s.constructMaximumBinaryTree(rising)) == "3 2 1 # # # # ");  // all pops
    vector<int> falling = {3, 2, 1};
    assert(show(s.constructMaximumBinaryTree(falling)) == "3 # 2 # 1 # # ");  // no pops
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each node is pushed once and popped at most once. O(n) space for the stack.

### P3. Construct Binary Tree from Preorder and Inorder Traversal ([LeetCode 105](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/), Medium)

**Problem:** Given the preorder and inorder lists of a tree with distinct values (at least one node), rebuild the tree.

**Example:** `preorder = [3,9,20,15,7]`, `inorder = [9,3,15,20,7]` gives root `3`, left child `9`, and right child `20` with children `15` and `7`.

**Pattern:** Tree construction, Divide and conquer

**How to recognize it:** Two traversals as input and a tree as output. Preorder answers "who is the root?" and inorder answers "who is on each side?".

**Brute force:** Search inorder linearly for each root and copy sub-arrays: O(n^2) time in the worst case (a chain).

**Key idea:** Pass index ranges instead of copies, find roots with a map, and take preorder values one after another. The **dry run** is the call table in [section 2](#2-build-from-preorder-and-inorder).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left = nullptr, *right = nullptr;
    TreeNode(int x) : val(x) {}
};

string show(TreeNode* t) {
    if (!t) return "# ";
    return to_string(t->val) + " " + show(t->left) + show(t->right);
}

class Solution {
    unordered_map<int, int> where;  // value -> index in inorder
    int next = 0;                   // first unused index of preorder
public:
    TreeNode* buildTree(vector<int>& preorder, vector<int>& inorder) {
        where.clear();  // reset, so that one object can be called twice
        next = 0;
        for (int i = 0; i < (int)inorder.size(); i++) where[inorder[i]] = i;
        return build(preorder, 0, (int)inorder.size());
    }
private:
    TreeNode* build(const vector<int>& preorder, int lo, int hi) {  // inorder[lo, hi)
        if (lo == hi) return nullptr;
        TreeNode* root = new TreeNode(preorder[next++]);
        int mid = where.at(root->val);
        root->left = build(preorder, lo, mid);  // first: preorder lists the left side first
        root->right = build(preorder, mid + 1, hi);
        return root;
    }
};

int main() {
    Solution s;
    vector<int> pre = {3, 9, 20, 15, 7}, in = {9, 3, 15, 20, 7};
    assert(show(s.buildTree(pre, in)) == "3 9 # # 20 15 # # 7 # # ");
    vector<int> one = {-1};
    assert(show(s.buildTree(one, one)) == "-1 # # ");
    vector<int> down = {3, 2, 1}, up = {1, 2, 3};
    assert(show(s.buildTree(down, up)) == "3 2 1 # # # # ");  // a left chain
    vector<int> mixedPre = {1, 2, 3}, mixedIn = {2, 3, 1};
    assert(show(s.buildTree(mixedPre, mixedIn)) == "1 2 # 3 # # # ");  // a zigzag
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time on average, because each node is built once with one map lookup. O(n) space for the map, plus O(h) for the call stack (h is the height of the tree).

**Follow-up:** "Without the shared index." If the left side has `mid - lo` nodes, the left root is at `preStart + 1` and the right root is at `preStart + 1 + (mid - lo)`.

### P4. Construct Binary Tree from Inorder and Postorder Traversal ([LeetCode 106](https://leetcode.com/problems/construct-binary-tree-from-inorder-and-postorder-traversal/), Medium)

**Problem:** Given the inorder and postorder lists of a tree with distinct values (at least one node), rebuild the tree.

**Example:** `inorder = [9,3,15,20,7]`, `postorder = [9,15,7,20,3]` gives the same tree as P3.

**Pattern:** Tree construction, Divide and conquer

**How to recognize it:** The same as P3, but the root is at the **end** of its piece.

**Key idea:** Read postorder from the back. Backwards it is: root, whole right subtree, whole left subtree. So build **right first**.

**Dry run:** the values come in the order 3 (root), 20 (right of 3), 7 (right of 20), 15 (left of 20), 9 (left of 3).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left = nullptr, *right = nullptr;
    TreeNode(int x) : val(x) {}
};

string show(TreeNode* t) {
    if (!t) return "# ";
    return to_string(t->val) + " " + show(t->left) + show(t->right);
}

class Solution {
    unordered_map<int, int> where;
    int next = 0;  // last unused index of postorder
public:
    TreeNode* buildTree(vector<int>& inorder, vector<int>& postorder) {
        where.clear();
        next = (int)postorder.size() - 1;
        for (int i = 0; i < (int)inorder.size(); i++) where[inorder[i]] = i;
        return build(postorder, 0, (int)inorder.size());
    }
private:
    TreeNode* build(const vector<int>& postorder, int lo, int hi) {  // inorder[lo, hi)
        if (lo == hi) return nullptr;
        TreeNode* root = new TreeNode(postorder[next--]);
        int mid = where.at(root->val);
        root->right = build(postorder, mid + 1, hi);  // first: it is next from the back
        root->left = build(postorder, lo, mid);
        return root;
    }
};

int main() {
    Solution s;
    vector<int> in = {9, 3, 15, 20, 7}, post = {9, 15, 7, 20, 3};
    assert(show(s.buildTree(in, post)) == "3 9 # # 20 15 # # 7 # # ");
    vector<int> one = {-1};
    assert(show(s.buildTree(one, one)) == "-1 # # ");
    vector<int> up = {1, 2, 3}, down = {3, 2, 1};
    assert(show(s.buildTree(up, up)) == "3 2 1 # # # # ");    // left chain
    assert(show(s.buildTree(up, down)) == "1 # 2 # 3 # # ");  // right chain
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time on average and O(n) space, for the same reasons as P3.

### P5. Convert Sorted List to Binary Search Tree ([LeetCode 109](https://leetcode.com/problems/convert-sorted-list-to-binary-search-tree/), Medium)

**Problem:** Given the head of a singly linked list in increasing order (it may be empty), build a height-balanced BST.

**Example:** `-10 -> -3 -> 0 -> 5 -> 9` can give the same tree as P1.

**Pattern:** Tree construction, Linked list manipulation

**How to recognize it:** P1, but you cannot jump to the middle. The list can only be read from front to back, which is exactly the order of an inorder walk.

**Brute force:** Find the middle with [fast and slow pointers](../05-core-patterns/03-fast-and-slow-pointers.md) in every call: O(n log n). Or copy into an array and use P1: O(n) extra space.

**Key idea:** Count the nodes. Run the P1 recursion on positions only. Build the left subtree first, then take the current list node as the root, then build the right subtree. Nodes are created in inorder, so the list pointer is always in the right place.

**Dry run:** n = 5, in the order the nodes are created.

| Call `[lo, hi)` | Left subtree already built | List value taken |
|---|---|---|
| [0, 1) | empty | -10 |
| [0, 2) | -10 | -3 |
| [0, 5) | the tree under -3 | 0 |
| [3, 4) | empty | 5 |
| [3, 5) | 5 | 9 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;
    ListNode(int x, ListNode* n = nullptr) : val(x), next(n) {}
};
struct TreeNode {
    int val;
    TreeNode *left = nullptr, *right = nullptr;
    TreeNode(int x) : val(x) {}
};

string show(TreeNode* t) {
    if (!t) return "# ";
    return to_string(t->val) + " " + show(t->left) + show(t->right);
}

class Solution {
public:
    TreeNode* sortedListToBST(ListNode* head) {
        int n = 0;
        for (ListNode* p = head; p; p = p->next) n++;
        return build(head, 0, n);
    }
private:
    // cur is a reference: every call moves the same pointer forward.
    TreeNode* build(ListNode*& cur, int lo, int hi) {
        if (lo == hi) return nullptr;
        int mid = lo + (hi - lo) / 2;
        TreeNode* left = build(cur, lo, mid);  // uses up the mid - lo smaller values
        TreeNode* root = new TreeNode(cur->val);
        cur = cur->next;
        root->left = left;
        root->right = build(cur, mid + 1, hi);
        return root;
    }
};

int main() {
    Solution s;
    ListNode e(9), d(5, &e), c(0, &d), b(-3, &c), a(-10, &b);
    assert(show(s.sortedListToBST(&a)) == "0 -3 -10 # # # 9 5 # # # ");
    assert(show(s.sortedListToBST(nullptr)) == "# ");  // empty list
    ListNode y(3), x(1, &y);
    assert(show(s.sortedListToBST(&x)) == "3 1 # # # ");
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time: one pass to count and one call per node. O(log n) stack space, besides the answer.

### P6. Construct Binary Tree from Preorder and Postorder Traversal ([LeetCode 889](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-postorder-traversal/), Medium)

**Problem:** Given the preorder and postorder lists of a tree whose values are 1 to n (each once), return any tree that has both.

**Example:** `preorder = [1,2,4,5,3,6,7]`, `postorder = [4,5,2,6,7,3,1]` gives the perfect tree (every level is full) with root `1`, children `2` and `3`, and leaves `4 5 6 7`.

**Pattern:** Tree construction, Divide and conquer

**How to recognize it:** No inorder, and the words "return any". So some inputs allow several trees.

**Key idea:** The second preorder value is the root of the left subtree (if the node has only one child, we choose to call it left). In postorder that value is the **last** item of the left subtree. So its position gives the left size.

In the example, `2` is at postorder index 2 of `4 5 2 6 7 3 1`, so the left subtree has 3 nodes: `2 4 5` in preorder.

**Dry run:** a call is (start in preorder, start in postorder, size). Calls of size 1 are leaves.

| Call | Root | Second preorder value | Its postorder index | Left size | Right size |
|---|---|---|---|---|---|
| (0, 0, 7) | 1 | 2 | 2 | 3 | 3 |
| (1, 0, 3) | 2 | 4 | 0 | 1 | 1 |
| (4, 3, 3) | 3 | 6 | 3 | 1 | 1 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left = nullptr, *right = nullptr;
    TreeNode(int x) : val(x) {}
};

string show(TreeNode* t) {
    if (!t) return "# ";
    return to_string(t->val) + " " + show(t->left) + show(t->right);
}

class Solution {
public:
    TreeNode* constructFromPrePost(vector<int>& preorder, vector<int>& postorder) {
        int n = preorder.size();
        vector<int> where(n + 1);  // values are 1..n, so a vector works as the map
        for (int i = 0; i < n; i++) where[postorder[i]] = i;
        return build(preorder, where, 0, 0, n);
    }
private:
    // The subtree owns preorder[pre, pre + size) and postorder[post, post + size).
    TreeNode* build(const vector<int>& preorder, const vector<int>& where,
                    int pre, int post, int size) {
        if (size == 0) return nullptr;
        TreeNode* root = new TreeNode(preorder[pre]);
        if (size == 1) return root;  // there is no second value to read
        int leftSize = where[preorder[pre + 1]] - post + 1;
        root->left = build(preorder, where, pre + 1, post, leftSize);
        root->right = build(preorder, where, pre + 1 + leftSize, post + leftSize,
                            size - 1 - leftSize);
        return root;
    }
};

int main() {
    Solution s;
    vector<int> pre = {1, 2, 4, 5, 3, 6, 7}, post = {4, 5, 2, 6, 7, 3, 1};
    assert(show(s.constructFromPrePost(pre, post)) == "1 2 4 # # 5 # # 3 6 # # 7 # # ");
    vector<int> one = {1};
    assert(show(s.constructFromPrePost(one, one)) == "1 # # ");
    vector<int> down = {1, 2, 3}, up = {3, 2, 1};
    assert(show(s.constructFromPrePost(down, up)) == "1 2 3 # # # # ");  // only children go left
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one call per node plus the empty calls. O(n) space for the position table and the stack.

**Follow-up:** "How many trees fit?" 2^k, for k nodes with exactly one child.

### P7. Construct Binary Search Tree from Preorder Traversal ([LeetCode 1008](https://leetcode.com/problems/construct-binary-search-tree-from-preorder-traversal/), Medium)

**Problem:** Given the preorder list of a BST with distinct values (at least one), rebuild the tree.

**Example:** `[8,5,1,7,10,12]` gives root `8`, left child `5` (children `1` and `7`), and right child `10` (right child `12`).

**Pattern:** Tree construction, BST property

**How to recognize it:** Only one list, but the tree is a BST. The value rule replaces the second list.

**Brute force:** Insert the values in the given order: O(n^2) for a sorted list. Or sort a copy to get inorder and use P3: O(n log n) on average.

**Key idea:** Give each call an **upper bound**. It may take the next value only if the value is below the bound. A left child gets its parent's value as the bound. A right child inherits the parent's bound. No lower bound is needed: the left call stops only at the end of the list or at a value above the parent, so whatever comes next belongs on the right or higher up.

**Dry run:**

| Value taken | Bound it passed | Place | Calls that refused it first |
|---|---|---|---|
| 8 | none | root | - |
| 5 | 8 | left of 8 | - |
| 1 | 5 | left of 5 | - |
| 7 | 8 | right of 5 | left of 1 (bound 1), right of 1 (bound 5) |
| 10 | none | right of 8 | left of 7 (bound 7), right of 7 (bound 8) |
| 12 | none | right of 10 | left of 10 (bound 10) |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left = nullptr, *right = nullptr;
    TreeNode(int x) : val(x) {}
};

string show(TreeNode* t) {
    if (!t) return "# ";
    return to_string(t->val) + " " + show(t->left) + show(t->right);
}

class Solution {
public:
    TreeNode* bstFromPreorder(vector<int>& preorder) {
        int next = 0;
        return build(preorder, next, INT_MAX);  // INT_MAX means "no bound"
    }
private:
    TreeNode* build(const vector<int>& preorder, int& next, int bound) {
        // A value above the bound belongs to an ancestor's right side. Leave it.
        if (next == (int)preorder.size() || preorder[next] > bound) return nullptr;
        TreeNode* root = new TreeNode(preorder[next++]);
        root->left = build(preorder, next, root->val);
        root->right = build(preorder, next, bound);
        return root;
    }
};

int main() {
    Solution s;
    vector<int> a = {8, 5, 1, 7, 10, 12}, one = {4}, falling = {3, 2, 1}, bend = {5, 1, 4, 2};
    assert(show(s.bstFromPreorder(a)) == "8 5 1 # # 7 # # 10 # 12 # # ");
    assert(show(s.bstFromPreorder(one)) == "4 # # ");
    assert(show(s.bstFromPreorder(falling)) == "3 2 1 # # # # ");
    assert(show(s.bstFromPreorder(bend)) == "5 1 # 4 2 # # # # ");  // a zigzag
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because every call either takes a new value or is an empty child, and there are n + 1 of those. O(h) stack space.

**Follow-up:** "Without recursion." Keep a [monotonic stack](../05-core-patterns/12-monotonic-stack.md) of decreasing values. A smaller value is the left child of the top. A larger value pops all smaller nodes and becomes the right child of the last one popped. Push every new node.

### P8. Build and evaluate an expression tree (Classic, Medium)

**Problem:** Given a valid postfix expression as a list of tokens (single items: integers and `+ - * /`), build its tree, evaluate it, and print it with brackets. Assume no division by zero and that all results fit in `long long`.

**Example:** `3 4 + 5 2 - *` gives `((3 + 4) * (5 - 2))`, with value `21`.

**Pattern:** Tree construction, Stack simulation

**How to recognize it:** "Postfix" (the operator comes after its two operands) is the postorder of a tree. Numbers are leaves, and every operator has exactly **two** children. Known child counts replace null markers.

**Key idea:** Keep a stack of finished subtrees. A number pushes a leaf. An operator pops two subtrees, joins them, and pushes the result. The first pop is the **right** child.

**Dry run:** the stack after each token, with each subtree written in brackets form.

| Token | Action | Stack (bottom first) |
|---|---|---|
| 3 | push leaf | `3` |
| 4 | push leaf | `3`, `4` |
| + | join two | `(3 + 4)` |
| 5 | push leaf | `(3 + 4)`, `5` |
| 2 | push leaf | `(3 + 4)`, `5`, `2` |
| - | join two | `(3 + 4)`, `(5 - 2)` |
| * | join two | `((3 + 4) * (5 - 2))` |

The preorder of the finished tree is the **prefix** form, its postorder is the **postfix** form, and its inorder with brackets is the **infix** form.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class ExpressionTree {
    struct Node {
        string token;
        Node *left, *right;
    };
    deque<Node> nodes;  // owns all nodes: push_back never moves the old ones
    Node* root = nullptr;
public:
    explicit ExpressionTree(const vector<string>& postfix) {  // valid and not empty
        vector<Node*> finished;
        for (const string& token : postfix) {
            nodes.push_back({token, nullptr, nullptr});
            Node* node = &nodes.back();
            if (token == "+" || token == "-" || token == "*" || token == "/") {
                node->right = finished.back();  // the newest one is the right side
                finished.pop_back();
                node->left = finished.back();
                finished.pop_back();
            }
            finished.push_back(node);
        }
        root = finished.back();
    }
    ExpressionTree(const ExpressionTree&) = delete;  // a copy would point into the original
    ExpressionTree& operator=(const ExpressionTree&) = delete;
    long long evaluate() const { return evaluate(root); }
    string infix() const { return infix(root); }
private:
    static long long evaluate(const Node* node) {
        if (!node->left) return stoll(node->token);  // a leaf is a number
        long long a = evaluate(node->left), b = evaluate(node->right);
        if (node->token == "+") return a + b;
        if (node->token == "-") return a - b;
        if (node->token == "*") return a * b;
        return a / b;  // C++ drops the fraction
    }
    static string infix(const Node* node) {
        if (!node->left) return node->token;
        return "(" + infix(node->left) + " " + node->token + " " + infix(node->right) + ")";
    }
};

int main() {
    ExpressionTree t({"3", "4", "+", "5", "2", "-", "*"});
    assert(t.evaluate() == 21);
    assert(t.infix() == "((3 + 4) * (5 - 2))");
    assert(ExpressionTree({"42"}).evaluate() == 42);                       // one leaf
    assert(ExpressionTree({"-7", "2", "/"}).evaluate() == -3);             // "-7" is a number
    assert(ExpressionTree({"10", "3", "-"}).evaluate() == 7);              // order matters
    assert(ExpressionTree({"100000", "100000", "*"}).evaluate() == 10000000000LL);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time to build and evaluate n tokens, and O(n) space. This counts tokens as short. `infix` copies strings at each level, so it can cost O(n^2) on a deep tree.

**Follow-up:** "Start from infix." Use an operator stack and a stack of nodes, with the precedence rules of [Stacks for expressions](../03-linked-lists-stacks-queues/06-stack-expressions-and-parentheses.md).

### P9. Serialize and Deserialize BST ([LeetCode 449](https://leetcode.com/problems/serialize-and-deserialize-bst/), Medium)

**Problem:** Turn a BST into a string that is as compact as possible, and turn that string back into the same tree. The tree may be empty. We assume distinct values (ask: the limits do not say).

**Example:** root `2` with children `1` and `3` becomes `"2 1 3 "`.

**Pattern:** Tree construction, BST property

**How to recognize it:** "Serialize" plus "BST" plus "compact". The BST rule lets you drop every null marker.

**Key idea:** Write the preorder values only. Read them back with the upper bound method of P7.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left = nullptr, *right = nullptr;
    TreeNode(int x) : val(x) {}
};

class Codec {
public:
    string serialize(TreeNode* root) {
        string out;
        write(root, out);
        return out;
    }
    TreeNode* deserialize(string data) {
        istringstream in(data);
        vector<int> preorder;
        for (int value; in >> value;) preorder.push_back(value);
        int next = 0;
        return build(preorder, next, INT_MAX);
    }
private:
    void write(TreeNode* t, string& out) {
        if (!t) return;  // no marker: the values alone fix the shape
        out += to_string(t->val) + " ";
        write(t->left, out);
        write(t->right, out);
    }
    TreeNode* build(const vector<int>& preorder, int& next, int bound) {
        if (next == (int)preorder.size() || preorder[next] > bound) return nullptr;
        TreeNode* root = new TreeNode(preorder[next++]);
        root->left = build(preorder, next, root->val);
        root->right = build(preorder, next, bound);
        return root;
    }
};

int main() {
    Codec codec;
    TreeNode a(1), b(2), c(3);
    b.left = &a;
    b.right = &c;
    assert(codec.serialize(&b) == "2 1 3 ");
    TreeNode* copy = codec.deserialize("2 1 3 ");
    assert(copy->val == 2 && copy->left->val == 1 && copy->right->val == 3);
    assert(codec.serialize(nullptr) == "" && codec.deserialize("") == nullptr);
    TreeNode* chain = codec.deserialize("1 2 3 ");  // same values, a different shape
    assert(!chain->left && chain->right->val == 2 && chain->right->right->val == 3);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time for each direction, if values have a limited number of digits. O(n) space for the string and the list, plus O(h) stack.

**Follow-up:** "Make it smaller." Here values are from 0 to 10000, so each fits in 2 raw bytes, with no separators.

### P10. Find Duplicate Subtrees ([LeetCode 652](https://leetcode.com/problems/find-duplicate-subtrees/), Medium)

**Problem:** Find every subtree shape (with its values) that appears at least twice. Return the root of one copy of each.

**Example:** in the tree below, the leaf `4` appears three times, and `2` with left child `4` appears twice. Return one root for each.

```text
         1
       /   \
      2     3
     /     / \
    4     2   4
         /
        4
```

**Pattern:** Tree DFS, Hashing

**How to recognize it:** "Duplicate subtrees" compares **whole subtrees** with each other, all at once. Each needs a key that a map can look up.

**Brute force:** Compare every pair of subtrees node by node: O(n^3) in the worst case. Storing every serialized subtree is better, but still O(n^2) characters on a chain.

**Key idea:** Subtree ids from [section 6](#6-hashing-subtrees). Report a node when the count of its id becomes **exactly 2**, so each shape is reported once.

**Dry run:** nodes in postorder.

| Node | Key (value, left id, right id) | id | Count | Report? |
|---|---|---|---|---|
| 4 under the left 2 | (4, 0, 0) | 1 | 1 | no |
| left 2 | (2, 1, 0) | 2 | 1 | no |
| 4 under the lower 2 | (4, 0, 0) | 1 | 2 | yes |
| lower 2 | (2, 1, 0) | 2 | 2 | yes |
| right 4 | (4, 0, 0) | 1 | 3 | no |
| 3 | (3, 2, 1) | 3 | 1 | no |
| 1 | (1, 2, 3) | 4 | 1 | no |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int x, TreeNode* l = nullptr, TreeNode* r = nullptr) : val(x), left(l), right(r) {}
};

class Solution {
    map<array<int, 3>, int> ids;  // (value, left id, right id) -> id
    vector<int> seen;             // seen[id] = number of copies so far
    vector<TreeNode*> answer;
public:
    vector<TreeNode*> findDuplicateSubtrees(TreeNode* root) {
        ids.clear();
        seen = {0};  // id 0 is the empty tree
        answer.clear();
        idOf(root);
        return answer;
    }
private:
    int idOf(TreeNode* t) {
        if (!t) return 0;
        int a = idOf(t->left), b = idOf(t->right);
        auto [it, isNew] = ids.try_emplace({t->val, a, b}, (int)seen.size());
        if (isNew) seen.push_back(0);
        int id = it->second;
        if (++seen[id] == 2) answer.push_back(t);  // a third copy is not reported again
        return id;
    }
};

int main() {
    Solution s;
    auto leaf = [](int v) { return new TreeNode(v); };
    TreeNode* root = new TreeNode(1, new TreeNode(2, leaf(4)),
                                  new TreeNode(3, new TreeNode(2, leaf(4)), leaf(4)));
    vector<TreeNode*> r = s.findDuplicateSubtrees(root);
    assert(r.size() == 2 && r[0]->val == 4 && !r[0]->left);
    assert(r[1]->val == 2 && r[1]->left->val == 4 && !r[1]->right);
    assert(s.findDuplicateSubtrees(leaf(1)).empty());
    // A left child and a right child are different shapes: only the leaf 2 repeats.
    TreeNode* sides = new TreeNode(0, new TreeNode(1, leaf(2)), new TreeNode(1, nullptr, leaf(2)));
    r = s.findDuplicateSubtrees(sides);
    assert(r.size() == 1 && r[0]->val == 2);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time, because each node does one lookup in a balanced-tree map with fixed-size keys. O(n) space.

### P11. Serialize and Deserialize Binary Tree ([LeetCode 297](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/), Hard)

**Problem:** Design `serialize` and `deserialize` for any binary tree, which may be empty and may repeat values.

**Example:** root `1` with children `2` and `3`, where `3` has children `4` and `5`, can become `"1 2 # # 3 4 # # 5 # # "`.

**Pattern:** Tree construction, Design: data structure

**How to recognize it:** You choose the format. Nothing is sorted and values may repeat, so the string itself must record the shape.

**Brute force:** Send preorder and inorder and use P3. It fails when values repeat.

**Key idea:** Preorder with `#` markers ([section 5](#5-serialization)). The reader is one recursive function: read a token, and if it is a number, read the left subtree and then the right one.

**Dry run:**

| Tokens read | What the reader does |
|---|---|
| `1` | makes the root, then reads its left subtree |
| `2` | makes the left child of 1 |
| `# #` | both children of 2 are empty, so 2 is finished |
| `3` | makes the right child of 1 |
| `4 # #` | left child of 3, a leaf |
| `5 # #` | right child of 3, a leaf |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left = nullptr, *right = nullptr;
    TreeNode(int x) : val(x) {}
};

class Codec {
public:
    string serialize(TreeNode* root) {
        string out;
        write(root, out);
        return out;
    }
    TreeNode* deserialize(string data) {
        istringstream in(data);  // splits at spaces
        return read(in);
    }
private:
    void write(TreeNode* t, string& out) {  // appends to one string, so nothing is recopied
        if (!t) {
            out += "# ";
            return;
        }
        out += to_string(t->val) + " ";
        write(t->left, out);
        write(t->right, out);
    }
    TreeNode* read(istringstream& in) {
        string token;
        in >> token;
        if (token == "#") return nullptr;
        TreeNode* t = new TreeNode(stoi(token));  // stoi handles the minus sign
        t->left = read(in);
        t->right = read(in);
        return t;
    }
};

int main() {
    Codec codec;
    string text = "1 2 # # 3 4 # # 5 # # ";
    assert(codec.serialize(codec.deserialize(text)) == text);
    assert(codec.serialize(nullptr) == "# " && codec.deserialize("# ") == nullptr);
    TreeNode a(-1000), b(1000);
    a.right = &b;
    assert(codec.serialize(&a) == "-1000 # 1000 # # ");
    string twins = "7 7 # # 7 # # ";  // repeated values
    assert(codec.serialize(codec.deserialize(twins)) == twins);
    string chain;
    for (int i = 0; i < 10000; i++) chain += "5 ";
    for (int i = 0; i <= 10000; i++) chain += "# ";
    assert(codec.serialize(codec.deserialize(chain)) == chain);  // a deep left chain
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time for each direction, since there are 2n + 1 short tokens. O(n) space for the string, plus O(h) for the call stack.

**Follow-up:** "Use level order instead." Write the nodes with a queue, with `#` for missing children. Read them back with a queue of waiting parents. No recursion is needed.

### P12. Merge BSTs to Create Single BST ([LeetCode 1932](https://leetcode.com/problems/merge-bsts-to-create-single-bst/), Hard)

**Problem:** You get n BSTs (1 to 50,000). Each is a root with at most two children, values are 1 to 50,000, and root values differ. One operation replaces a leaf of one tree with another tree whose root has the leaf's value. Do n - 1 operations so that one valid BST remains, and return its root. If that is impossible, return null.

**Example:** `[2,1]`, `[3,2,5]` and `[5,4]` (each root first, then its left and right child) merge into one BST:

```text
    2      3       5               3
   /      / \     /      ->      /   \
  1      2   5   4              2     5
                               /     /
                              1     4
```

**Pattern:** Tree construction, BST property, Hash map lookup

**How to recognize it:** "Replace a leaf with the tree whose root has the same value" says how pieces connect. "Root values differ" means a map finds each piece at once. "Valid BST" is a rule about the **whole** result. So grow from the root, with P7's upper bound plus a lower one.

**Brute force:** Try every sequence of operations and check the BST rule at the end. A leaf fits only one tree and there are at most 2n leaves, so a step has up to 2n choices. Finding them costs up to O(n^2): O(n^2 * (2n)^(n - 1)) time in total.

**Key idea:** You never have to choose. A valid BST never repeats a value, so in any valid result:

1. **No input child has the final root's value.** Only the final tree could replace that child, and it never moves. So the value would appear twice.
2. **Every merge is forced.** Let a child leaf have value v, where v is the root of a tree that is not the final one. That tree must replace some child leaf of value v. If it replaced a different one, v would appear twice.

So start at a root value that no child has. Walk down. At each leaf, attach the unused tree with that value, if there is one. Keep each node strictly between two bounds: going left lowers `high`, and going right raises `low`.

**Both ways:** if every node passes and every tree is used, you hold a valid BST. Now suppose a valid result exists. A tree whose root value no child has can never move. So there is only one such tree, the final one. Fact 2 forces the merges, so the walk builds that result. (With two such trees, one stays unused: null.)

**Dry run:** 3 is the only root value that no child has. Trees 2 and 5 are unused.

| Node | Must be inside | Action | Unused after |
|---|---|---|---|
| 3 | (0, no limit) | the start, has children | 2, 5 |
| 2 | (0, 3) | leaf: attach tree 2, which adds left child 1 | 5 |
| 1 | (0, 2) | leaf: no tree 1 | 5 |
| 5 | (3, no limit) | leaf: attach tree 5, which adds left child 4 | none |
| 4 | (3, 5) | leaf: no tree 4 | none |

Now take `[5,3,8]` and `[3,2,6]`, both valid. After the merge, 6 must be inside (3, 5), so the answer is null.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int x, TreeNode* l = nullptr, TreeNode* r = nullptr) : val(x), left(l), right(r) {}
};

string show(TreeNode* t) {
    if (!t) return "# ";
    return to_string(t->val) + " " + show(t->left) + show(t->right);
}

class Solution {
public:
    TreeNode* canMerge(vector<TreeNode*>& trees) {
        unordered_map<int, TreeNode*> unused;  // root value -> tree not placed yet
        unordered_set<int> leafValues;
        for (TreeNode* t : trees) {
            unused[t->val] = t;
            if (t->left) leafValues.insert(t->left->val);
            if (t->right) leafValues.insert(t->right->val);
        }
        TreeNode* root = nullptr;
        for (TreeNode* t : trees)
            if (!leafValues.count(t->val)) root = t;
        if (!root) return nullptr;
        unused.erase(root->val);  // already placed
        bool valid = grow(root, 0, INT_MAX, unused);
        return valid && unused.empty() ? root : nullptr;
    }
private:
    bool grow(TreeNode* t, int low, int high, unordered_map<int, TreeNode*>& unused) {
        if (!t) return true;
        if (t->val <= low || t->val >= high) return false;
        auto it = unused.find(t->val);
        if (!t->left && !t->right && it != unused.end()) {
            t->left = it->second->left;  // the leaf takes over the children
            t->right = it->second->right;
            unused.erase(it);
        }
        return grow(t->left, low, t->val, unused) && grow(t->right, t->val, high, unused);
    }
};

TreeNode* make(int v, int l = 0, int r = 0) {  // 0 means "no child"
    return new TreeNode(v, l ? new TreeNode(l) : nullptr, r ? new TreeNode(r) : nullptr);
}

int main() {
    Solution s;
    vector<TreeNode*> a = {make(2, 1), make(3, 2, 5), make(5, 4)};
    assert(show(s.canMerge(a)) == "3 2 1 # # # 5 4 # # # ");
    vector<TreeNode*> one = {make(7)};
    assert(show(s.canMerge(one)) == "7 # # ");  // a single tree
    vector<TreeNode*> deep = {make(5, 3, 8), make(3, 2, 6)};  // 6 ends up left of 5
    assert(!s.canMerge(deep));
    vector<TreeNode*> apart = {make(5, 4), make(3)};  // tree 3 stays unused
    assert(!s.canMerge(apart));
    vector<TreeNode*> loop = {make(2, 1), make(1, 0, 2)};  // no possible start
    assert(!s.canMerge(loop));
    vector<TreeNode*> twice = {make(5, 3, 7), make(3, 2), make(7, 3)};  // two leaves 3
    assert(!s.canMerge(twice));
    vector<TreeNode*> chain;
    for (int v = 10000; v >= 1; v--) chain.push_back(make(v, 0, v + 1));
    TreeNode* t = s.canMerge(chain);
    for (int v = 1; v <= 10001; v++, t = t->right) assert(t && t->val == v && !t->left);
    assert(!t);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time on average: the input has at most 3n nodes, and each visited node costs one hash lookup. O(n) space for the map and the set, plus O(h) call stack, where the height h can reach n + 1.

## Common pitfalls

1. **Searching inorder in a loop.** It makes building O(n^2) on a chain. Build a value-to-index map once.
2. **Building left first from postorder.** Reading from the back, the right subtree comes first. Call `right`, then `left`.
3. **Passing the preorder index by value.** `build(..., int next, ...)` gives each call a private copy, so the right call reuses the left call's values. Pass `int&` or use a member, and reset the member each time the public method is called.
4. **Serializing without markers or separators.** Without markers, trees A and B give the same string. Without separators, values 1, 11 and 11, 1 both give `111`.
5. **Reading digit by digit.** `data[i] - '0'` breaks on `-5` and `42`. Read whole tokens with `>>`.
6. **Building strings by returning and joining them.** `val + serialize(left) + serialize(right)` copies deep text again at every level: O(n^2) on a chain. Append to one string.

## Practice list

- [ ] [Create Binary Tree From Descriptions](https://leetcode.com/problems/create-binary-tree-from-descriptions/) (LeetCode 2196, Medium): map each value to its node. The root is never a child.
- [ ] [Maximum Binary Tree II](https://leetcode.com/problems/maximum-binary-tree-ii/) (LeetCode 998, Medium): walk down the right edge.
- [ ] [Verify Preorder Serialization of a Binary Tree](https://leetcode.com/problems/verify-preorder-serialization-of-a-binary-tree/) (LeetCode 331, Medium): count free child places. A token fills one, and a number opens two.
- [ ] [Design an Expression Tree With Evaluate Function](https://leetcode.com/problems/design-an-expression-tree-with-evaluate-function/) (LeetCode 1628, Medium, Premium): P8 with one class for each node kind.
- [ ] [Recover a Tree From Preorder Traversal](https://leetcode.com/problems/recover-a-tree-from-preorder-traversal/) (LeetCode 1028, Hard): the dashes give the depth. Keep the current path on a stack.

## Interview questions

<details>
<summary><strong>Q1. Why can you not always rebuild a tree from preorder and postorder?</strong></summary>

An only child gives the same preorder and postorder on either side. If every node has zero or two children and the values are distinct, the pair does fix the tree.

</details>

<details>
<summary><strong>Q2. Why is preorder with null markers enough on its own?</strong></summary>

The reader never has a choice. A marker is an empty subtree. A number is a root, followed by one complete left subtree and one complete right subtree.

</details>

<details>
<summary><strong>Q3. Why does a BST need no null markers?</strong></summary>

Its inorder is just its values sorted, so preorder gives you both traversals when values are distinct. In practice you rebuild in O(n) with an upper bound for each call, without sorting.

</details>

<details>
<summary><strong>Q4. How do you find equal subtrees without comparing long strings?</strong></summary>

Bottom-up, I give each subtree an id, looked up by its value and its two child ids. Equal ids mean equal subtrees, with no collisions. The total is O(n log n) with an ordered map, or O(n) on average with a hash map.

</details>
