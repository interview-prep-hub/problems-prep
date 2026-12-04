# Tree BFS Problems

> **Level:** Beginner · **Priority:** T1 · **Time:** 270 min · **Read first:** [Binary trees from zero](01-binary-tree-from-zero.md), [Queue from zero](../03-linked-lists-stacks-queues/07-queue-from-zero.md) · **Next:** [Tree construction and serialization](05-tree-construction-and-serialization.md)

**Breadth-first search** (BFS) visits a tree level by level: first the root, then all its children, then all grandchildren. One short loop with a queue solves almost every question about levels, sides, neighbors and distances.

## Quick revision

- The **level** (or depth) of a node is the number of edges from the root to it. The root is on level 0.
- BFS uses a **queue**: pop a node from the front, push its children at the back.
- **Level-size trick:** read `count = queue.size()` before the inner loop, then pop exactly `count` nodes. Those are one whole level.
- BFS is O(n) time. The queue needs O(w) space, where **w** is the most nodes on one level. That can be about n / 2.
- **Left view** is the first node of each level. **Right view** is the last node of each level.
- **Zigzag:** keep the queue order. Only change the index where you write the value.
- For a level **sum**, use `long long`. For a level **maximum**, start from `INT_MIN`, not from 0.
- **Next pointers with O(1) extra space:** walk a finished level through `next`, and link the level below it.
- **Position index:** root is 0, the children of position p are `2p` and `2p + 1`. Width of a level is `last - first + 1`.
- Positions double on each level. **Subtract the first position of the level** so that they do not overflow.
- A tree is **complete** exactly when no real node comes after a missing one in level order.
- **Distance from a node that is not the root:** record each node's parent, then BFS in three directions (left, right, parent) and never revisit.
- "Time until the whole tree is infected or burned" is the largest distance from the start node.
- **Tree diameter** (edges on the longest path): BFS from any node to a farthest node `a`. The farthest distance from `a` is the answer.
- **Height after removing a subtree:** each level needs only its two largest subtree heights.

## How to recognize it

Ask these three questions. If all three answers are yes, use BFS on the tree.

1. Is the input a tree?
2. Does the answer depend on how far nodes are from one starting node (the root, or another node)?
3. Do you need all nodes at the same distance together, or the nearest one first?

| Words in the problem | What they tell you |
|---|---|
| "level order", "level by level", "each row" | The basic loop with the level-size trick |
| "from leaf to root, level by level" | Do the normal loop, then reverse the list of levels |
| "average, sum, largest value of each level" | One variable that you reset for every level |
| "the level with the maximum sum", "k-th largest level sum" | Compute every level sum, then compare |
| "seen from the right side" or "left side" | The last or first node of each level |
| "zigzag", "alternate direction" | Flip the write position on every second level |
| "next right pointer", "neighbor on the same level" | Link nodes while you pass along a level |
| "width", "count the missing nodes between the ends" | Give every node a position index |
| "complete binary tree" | Level order including the missing children |
| "minimum depth", "closest leaf below the root" | BFS and stop at the first leaf |
| "cousins" | Compare depth and parent. Cousins share a depth but not a parent |
| "distance k from a target node" | The tree is a graph: add parent links, then BFS |
| "minutes to infect or burn the whole tree" | BFS from the start node and count the rounds |
| "join two trees with one edge", "minimum diameter" | Find each diameter with two BFS runs, then join the middles |
| "remove a subtree", "height after each query" | Compare each node with the others on its level |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Height, diameter or balance of one binary tree | [Tree DFS](03-tree-dfs-problems.md) | The answer of a node is built from the answers of its subtrees. |
| Root-to-leaf paths, path sums | [Tree DFS](03-tree-dfs-problems.md) | A path goes down one branch. DFS keeps the current path on its stack. |
| "vertical order", "top view", "bottom view" | [Tree traversals](02-tree-traversals.md) | Nodes are grouped by column, not by level. |
| Sorted order or the k-th smallest in a search tree | [Binary search trees](06-bst-from-zero.md) | The question is about values in order. Inorder traversal gives that. |
| Distance between many pairs of nodes | [LCA and binary lifting](../12-advanced-data-structures/09-lca-and-binary-lifting.md) | One BFS per query costs O(n) each time. |
| The farthest distance **for every** node | [Tree DP](../09-dynamic-programming/11-tree-dp.md) | One BFS per node costs O(n^2). |
| A graph or a grid with cycles | [BFS and DFS](../08-graphs/02-bfs-and-dfs.md), [grid graphs](../08-graphs/03-grid-graphs.md) | The same loop works, but you must keep a visited set from the start. |
| Edges with different positive weights in a general graph | [Dijkstra](../08-graphs/08-dijkstra.md) | BFS counts edges, not weights. (In a tree there is only one path, so any traversal can add up the weights.) |

```mermaid
flowchart TD
    A["Question about a tree"] --> B{"Talks about levels or rows?"}
    B -->|yes| C["Queue with the level-size trick"]
    B -->|no| D{"Distance from some node?"}
    D -->|"from the root"| C
    D -->|"from another node"| E["Parent links, then BFS with a visited set"]
    D -->|no| F["Probably tree DFS"]
```

## 1. The idea in plain English

A company boss shares some news. In round one, only the boss knows it. In round two, the boss tells the direct reports. In round three, they tell their own reports. Each round reaches exactly one more level of the company chart.

BFS reads a tree the same way:

```text
level 0           1
                /   \
level 1        2     3
              / \     \
level 2      4   5     6

BFS order: 1, 2, 3, 4, 5, 6
```

How do you remember who is next? Use a **queue**. A queue works like a line at a bank: the first one to join is the first one served. When you serve a node, its children join the back of the line. All nodes of level 1 join before any node of level 2, so they are served first.

## 2. The level-size trick

Most questions need to know where one level ends and the next begins. Look at the queue at the moment you finish a level. It holds **only** the nodes of the next level, and all of them. So read the queue size at that moment, and pop exactly that many nodes.

| Level | Queue at the start | count | Pop and push inside the level | Queue at the end |
|---|---|---|---|---|
| 0 | `[1]` | 1 | pop 1, push 2 and 3 | `[2, 3]` |
| 1 | `[2, 3]` | 2 | pop 2, push 4 and 5. pop 3, push 6 | `[4, 5, 6]` |
| 2 | `[4, 5, 6]` | 3 | pop 4, 5 and 6, push nothing | `[]` |

This is the template. Learn to write it from memory. The small `node` helper builds test trees by hand. Most programs in this chapter use it.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
};

// Test helper: makes one node. On LeetCode the tree is already built.
TreeNode* node(int val, TreeNode* left = nullptr, TreeNode* right = nullptr) {
    return new TreeNode{val, left, right};
}

void printLevels(TreeNode* root) {
    queue<TreeNode*> pending;  // found, but not yet visited
    if (root) pending.push(root);
    for (int level = 0; !pending.empty(); level++) {
        int count = pending.size();  // read it now: the loop below adds children
        cout << "level " << level << ":";
        for (int i = 0; i < count; i++) {
            TreeNode* current = pending.front();
            pending.pop();
            cout << ' ' << current->val;  // the work for one node goes here
            if (current->left) pending.push(current->left);
            if (current->right) pending.push(current->right);
        }
        cout << '\n';
    }
}

int main() {
    printLevels(node(1, node(2, node(4), node(5)), node(3, nullptr, node(6))));
}
```

```text output
level 0: 1
level 1: 2 3
level 2: 4 5 6
```

**Cost.** Every node is pushed once and popped once, so the time is O(n). The queue only ever holds nodes from two neighboring levels, so its size is O(w). In a **perfect** tree (every parent has two children and all leaves are on one level), the last level has about half of all nodes.

## 3. One loop, many answers

Only the work inside the loop changes.

| Question about each level | What you change |
|---|---|
| List the values | Push each value into a list for this level |
| Sum, average, maximum | Keep one variable and reset it for each level |
| Left view | Take the value when `i == 0` |
| Right view | Take the value when `i == count - 1` |
| Zigzag | Write the value at index `i`, or at `count - 1 - i` |
| Link neighbors | If `i < count - 1`, the front of the queue is the right neighbor |
| Minimum depth | Return as soon as you pop a node with no children |

A **view** is what you see when you look at the tree from one side. On each level, the nearest node hides the others.

```text
        1            left view:  1, 2, 4
      /   \          right view: 1, 3, 4
     2     3
    /
   4                 4 is the only node on level 2, so both views see it
```

## 4. Next pointers

Some problems give each node an extra pointer called `next`. You must point it to the node on its right on the same level, or to null for the last node.

```text
          1 --> null
        /   \
      2 ----> 3 --> null
     / \       \
    4 -> 5 ----> 7 --> null
```

After a level is linked, it is a linked list. You can walk it without a queue, and link the children as you go. That brings the extra space down to O(1). See [P8](#p8-populating-next-right-pointers-in-each-node-leetcode-116-medium) and [P9](#p9-populating-next-right-pointers-in-each-node-ii-leetcode-117-medium).

## 5. Position indexes

Sometimes you must know **where** a node sits on its level, counting the empty places too. Number the places as if the tree were perfect:

```text
                 0
             /       \
           0           1
         /   \       /   \
        0     1     2     3

left child of position p:  2p
right child of position p: 2p + 1
```

Every place on the level above splits into two places. So there are 2p places before the children of position p. A missing node still keeps its number, which is exactly what a **width** question needs.

## 6. Completeness

A binary tree is **complete** when every level is full, except possibly the last one, and the last level is filled from the left with no holes.

```text
complete            not complete (hole)     not complete (level 1 not full)

      1                    1                        1
    /   \                /   \                    /
   2     3              2     3                  2
  / \   /              / \     \                /
 4   5 6              4   5     7              4
```

Read each tree level by level, down to its lowest node, and write `-` for a missing child. The first tree gives `1 2 3 4 5 6 -`: all holes are at the end. The second gives `1 2 3 4 5 - 7`: a node comes after a hole. [P11](#p11-check-completeness-of-a-binary-tree-leetcode-958-medium) turns this into code.

## 7. The tree as a graph

A tree node knows its children, but not its parent. Distance does not care about direction. A node that is two steps away may be up and then down.

```text
          3            target = 5
        /   \          distance 1: 6, 2, 3     (3 is above)
      [5]    1         distance 2: 7, 4, 1     (1 is up, then down)
      / \   / \        distance 3: 0, 8
     6   2 0   8
        / \
       7   4
```

So treat the tree as a **graph**: a set of nodes joined by two-way edges.

1. Walk the tree once and store the parent of every node in a hash map.
2. BFS from the target. The neighbors of a node are its left child, right child and parent.
3. Keep a **visited** set. Without it, you would step from a node to its parent and straight back.

Each BFS round is now one step of distance.

## 8. BFS or DFS?

**Depth-first search** (DFS) follows one branch to the bottom before it tries the next. DFS can also answer level questions, because you can pass the depth down as an argument.

| | BFS | DFS |
|---|---|---|
| Extra space | O(w), the widest level | O(h), the height h of the tree |
| Cheap on | Tall, thin trees | Short, wide trees |
| Nearest leaf | Stops at the first leaf it meets | Must check every branch that may be shorter |
| Natural for | Levels, sides, distance | Subtree answers, paths |
| Very deep tree | Safe, the queue is on the heap | Recursion may overflow the call stack |

## 9. Solved problems

Easiest first. Learn P1 well: most others change only a few of its lines.

### P1. Average of Levels in Binary Tree ([LeetCode 637](https://leetcode.com/problems/average-of-levels-in-binary-tree/), Easy)

**Problem:** Return the average of the node values on each level, from top to bottom.

**Example:** `[3,9,20,null,null,15,7]` gives `[3, 14.5, 11]`. Level 1 holds 9 and 20, and their average is 14.5.

```text
      3
    /   \
   9     20
        /  \
      15    7
```

**Pattern:** Tree BFS

**How to recognize it:** "On each level" means you must group nodes by depth. The level-size trick gives you both numbers you need: the sum and the count.

**Brute force:** For each depth, walk the whole tree and pick the nodes at that depth. That is O(n * h) time for height h, which is O(n^2) when the tree is a chain.

**Key idea:** One BFS round is one level. Add the values during the round, then divide by `count`.

**Dry run:** on the tree above.

| Level | count | Popped | sum | Average | Queue after |
|---|---|---|---|---|---|
| 0 | 1 | 3 | 3 | 3.0 | `[9, 20]` |
| 1 | 2 | 9, 20 | 29 | 14.5 | `[15, 7]` |
| 2 | 2 | 15, 7 | 22 | 11.0 | `[]` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode { int val; TreeNode* left; TreeNode* right; };
TreeNode* node(int val, TreeNode* left = nullptr, TreeNode* right = nullptr) {
    return new TreeNode{val, left, right};
}

class Solution {
public:
    vector<double> averageOfLevels(TreeNode* root) {
        vector<double> averages;
        queue<TreeNode*> pending;
        if (root) pending.push(root);
        while (!pending.empty()) {
            int count = pending.size();  // the size of this level, fixed before we push
            long long sum = 0;           // two large int values already overflow an int
            for (int i = 0; i < count; i++) {
                TreeNode* current = pending.front();
                pending.pop();
                sum += current->val;
                if (current->left) pending.push(current->left);
                if (current->right) pending.push(current->right);
            }
            averages.push_back((double)sum / count);
        }
        return averages;
    }
};

int main() {
    Solution s;
    TreeNode* root = node(3, node(9), node(20, node(15), node(7)));
    assert((s.averageOfLevels(root) == vector<double>{3, 14.5, 11}));
    assert((s.averageOfLevels(node(5)) == vector<double>{5}));  // one node
    TreeNode* big = node(0, node(INT_MAX), node(INT_MAX));      // the sum needs long long
    assert((s.averageOfLevels(big) == vector<double>{0, (double)INT_MAX}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each node is pushed and popped once. O(w) extra space for the queue, where w is the widest level.

### P2. Binary Tree Level Order Traversal ([LeetCode 102](https://leetcode.com/problems/binary-tree-level-order-traversal/), Medium)

**Problem:** Return the values grouped by level, top to bottom, and left to right inside a level.

**Example:** `[3,9,20,null,null,15,7]` (the tree in P1) gives `[[3],[9,20],[15,7]]`.

**Pattern:** Tree BFS

**How to recognize it:** The words "level order" name the technique. The output is a list of lists, one list per level.

**Brute force:** The same repeated walk as in P1: O(n * h).

**Key idea:** The template from section 2. Make a new list at the start of each round and fill it during the round.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode { int val; TreeNode* left; TreeNode* right; };
TreeNode* node(int val, TreeNode* left = nullptr, TreeNode* right = nullptr) {
    return new TreeNode{val, left, right};
}

class Solution {
public:
    vector<vector<int>> levelOrder(TreeNode* root) {
        vector<vector<int>> levels;
        queue<TreeNode*> pending;
        if (root) pending.push(root);
        while (!pending.empty()) {
            int count = pending.size();
            levels.emplace_back();  // a new empty list for this level
            for (int i = 0; i < count; i++) {
                TreeNode* current = pending.front();
                pending.pop();
                levels.back().push_back(current->val);
                if (current->left) pending.push(current->left);
                if (current->right) pending.push(current->right);
            }
        }
        return levels;
    }
};

int main() {
    Solution s;
    TreeNode* root = node(3, node(9), node(20, node(15), node(7)));
    assert((s.levelOrder(root) == vector<vector<int>>{{3}, {9, 20}, {15, 7}}));
    assert(s.levelOrder(nullptr).empty());  // empty tree
    TreeNode* mixed = node(1, node(2, nullptr, node(4)), node(3, node(5)));
    assert((s.levelOrder(mixed) == vector<vector<int>>{{1}, {2, 3}, {4, 5}}));  // two parents
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time. O(w) space for the queue, not counting the output.

**Follow-up:** "Can you do it with DFS?" Yes. Pass the depth down and append the value to `levels[depth]`. Add a new list when you reach a depth for the first time. Visit the left child first. "And without a queue or recursion?" Keep two vectors, one for this level and one for the level below, as in [P10](#p10-reverse-odd-levels-of-binary-tree-leetcode-2415-medium).

### P3. Binary Tree Level Order Traversal II ([LeetCode 107](https://leetcode.com/problems/binary-tree-level-order-traversal-ii/), Medium)

**Problem:** Return the levels from the bottom to the top. Each level still reads left to right.

**Example:** `[3,9,20,null,null,15,7]` gives `[[15,7],[9,20],[3]]`.

**Pattern:** Tree BFS

**How to recognize it:** It is level order again. Only the order of the **levels** changes.

**Brute force:** Insert every new level at the front of the answer. It works, but each insert shifts all earlier levels, which adds O(h^2) moves.

**Key idea:** BFS can only go from the top down. So collect the levels normally, then reverse the outer list once. Do not reverse the inner lists.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode { int val; TreeNode* left; TreeNode* right; };
TreeNode* node(int val, TreeNode* left = nullptr, TreeNode* right = nullptr) {
    return new TreeNode{val, left, right};
}

class Solution {
public:
    vector<vector<int>> levelOrderBottom(TreeNode* root) {
        vector<vector<int>> levels;
        queue<TreeNode*> pending;
        if (root) pending.push(root);
        while (!pending.empty()) {
            levels.emplace_back();
            for (int i = pending.size(); i > 0; i--) {  // size is read once, at the start
                TreeNode* current = pending.front();
                pending.pop();
                levels.back().push_back(current->val);
                if (current->left) pending.push(current->left);
                if (current->right) pending.push(current->right);
            }
        }
        reverse(levels.begin(), levels.end());  // only the order of the levels
        return levels;
    }
};

int main() {
    Solution s;
    TreeNode* root = node(3, node(9), node(20, node(15), node(7)));
    assert((s.levelOrderBottom(root) == vector<vector<int>>{{15, 7}, {9, 20}, {3}}));
    assert(s.levelOrderBottom(nullptr).empty());
    TreeNode* chain = node(1, nullptr, node(2, node(3)));  // zigzag shaped chain
    assert((s.levelOrderBottom(chain) == vector<vector<int>>{{3}, {2}, {1}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time: the BFS is O(n) and the reverse is O(h). O(w) extra space, not counting the output.

### P4. Find Largest Value in Each Tree Row ([LeetCode 515](https://leetcode.com/problems/find-largest-value-in-each-tree-row/), Medium)

**Problem:** Return the largest value on each level, from top to bottom.

**Example:** `[1,3,2,5,3,null,9]` gives `[1,3,9]`.

```text
        1
      /   \
     3     2
    / \     \
   5   3     9
```

**Pattern:** Tree BFS

**How to recognize it:** "Each row" is "each level". You need one number per level, so you need one variable per round.

**Key idea:** Start the maximum of a level at `INT_MIN`, then compare it with every node of the level. Each level has at least one node, so `INT_MIN` is never a wrong leftover.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode { int val; TreeNode* left; TreeNode* right; };
TreeNode* node(int val, TreeNode* left = nullptr, TreeNode* right = nullptr) {
    return new TreeNode{val, left, right};
}

class Solution {
public:
    vector<int> largestValues(TreeNode* root) {
        vector<int> result;
        queue<TreeNode*> pending;
        if (root) pending.push(root);
        while (!pending.empty()) {
            int largest = INT_MIN;  // not 0: all values on a level may be negative
            for (int i = pending.size(); i > 0; i--) {
                TreeNode* current = pending.front();
                pending.pop();
                largest = max(largest, current->val);
                if (current->left) pending.push(current->left);
                if (current->right) pending.push(current->right);
            }
            result.push_back(largest);
        }
        return result;
    }
};

int main() {
    Solution s;
    TreeNode* root = node(1, node(3, node(5), node(3)), node(2, nullptr, node(9)));
    assert((s.largestValues(root) == vector<int>{1, 3, 9}));
    assert(s.largestValues(nullptr).empty());
    TreeNode* low = node(INT_MIN, node(-5), node(INT_MIN, node(INT_MIN)));
    assert((s.largestValues(low) == vector<int>{INT_MIN, -5, INT_MIN}));  // negative levels
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time and O(w) extra space.

### P5. Binary Tree Right Side View ([LeetCode 199](https://leetcode.com/problems/binary-tree-right-side-view/), Medium)

**Problem:** You look at the tree from its right side. Return the values you can see, from top to bottom.

**Example:** `[1,2,3,4]` gives `[1,3,4]`. Node 4 is on the left, but nothing else is on its level, so you can see it.

```text
        1   <- see 1
      /   \
     2     3   <- see 3
    /
   4           <- see 4
```

**Pattern:** Tree BFS

**How to recognize it:** "Side view" means one node per level: the last one in left to right order.

**Brute force:** Build all levels as in P2 and take the last value of each. It is O(n) time, but it stores every value. A tempting shortcut is wrong: following only `right` pointers gives `[1,3]` here and misses 4.

**Key idea:** Run the level loop. The node at `i == count - 1` is the last of its level.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode { int val; TreeNode* left; TreeNode* right; };
TreeNode* node(int val, TreeNode* left = nullptr, TreeNode* right = nullptr) {
    return new TreeNode{val, left, right};
}

class Solution {
public:
    vector<int> rightSideView(TreeNode* root) {
        vector<int> view;
        queue<TreeNode*> pending;
        if (root) pending.push(root);
        while (!pending.empty()) {
            int count = pending.size();
            for (int i = 0; i < count; i++) {
                TreeNode* current = pending.front();
                pending.pop();
                if (i == count - 1) view.push_back(current->val);  // hides all others
                if (current->left) pending.push(current->left);
                if (current->right) pending.push(current->right);
            }
        }
        return view;
    }
};

int main() {
    Solution s;
    TreeNode* root = node(1, node(2, node(4)), node(3));
    assert((s.rightSideView(root) == vector<int>{1, 3, 4}));  // a left node is visible
    assert(s.rightSideView(nullptr).empty());
    TreeNode* other = node(1, node(2, nullptr, node(5)), node(3, nullptr, node(4)));
    assert((s.rightSideView(other) == vector<int>{1, 3, 4}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time and O(w) extra space.

**Follow-up:** "And the left side view?" Take the node at `i == 0`. With DFS, visit the right child first (for the right view) and record the first node you reach at each new depth. That uses O(h) space.

### P6. Maximum Level Sum of a Binary Tree ([LeetCode 1161](https://leetcode.com/problems/maximum-level-sum-of-a-binary-tree/), Medium)

**Problem:** The tree is not empty, and its root is on level **1**. Return the smallest level number whose sum of values is the largest.

**Example:** `[1,7,0,7,-8]` gives `2`. The level sums are 1, then 7 + 0 = 7, then 7 + (-8) = -1.

**Pattern:** Tree BFS

**How to recognize it:** The question compares levels with each other. So compute one sum per level.

**Key idea:** Replace the best level only when the new sum is **strictly** larger. A tie then keeps the earlier level. Sums can be negative, so start the best sum at the smallest possible number.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode { int val; TreeNode* left; TreeNode* right; };
TreeNode* node(int val, TreeNode* left = nullptr, TreeNode* right = nullptr) {
    return new TreeNode{val, left, right};
}

class Solution {
public:
    int maxLevelSum(TreeNode* root) {
        long long bestSum = LLONG_MIN;
        int bestLevel = 0;
        queue<TreeNode*> pending;
        pending.push(root);  // the tree has at least one node
        for (int level = 1; !pending.empty(); level++) {
            long long sum = 0;
            for (int i = pending.size(); i > 0; i--) {
                TreeNode* current = pending.front();
                pending.pop();
                sum += current->val;
                if (current->left) pending.push(current->left);
                if (current->right) pending.push(current->right);
            }
            if (sum > bestSum) {  // ">=" would pick the deepest level of a tie
                bestSum = sum;
                bestLevel = level;
            }
        }
        return bestLevel;
    }
};

int main() {
    Solution s;
    assert(s.maxLevelSum(node(1, node(7, node(7), node(-8)), node(0))) == 2);
    assert(s.maxLevelSum(node(-100)) == 1);                   // one negative node
    assert(s.maxLevelSum(node(5, node(2), node(3))) == 1);    // tie: 5 and 5
    assert(s.maxLevelSum(node(-10, node(-2), node(-3))) == 2);  // -5 beats -10
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time and O(w) extra space.

### P7. Binary Tree Zigzag Level Order Traversal ([LeetCode 103](https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal/), Medium)

**Problem:** Return the levels from top to bottom. Read the first level left to right, the next right to left, and keep alternating.

**Example:** a perfect tree with values 1 to 7 gives `[[1],[3,2],[4,5,6,7]]`.

```text
        1         ->
      /   \
     2     3      <-
    / \   / \
   4   5 6   7    ->
```

**Pattern:** Tree BFS

**How to recognize it:** "Zigzag" or "alternate direction", level by level.

**Brute force:** Build the normal level order, then reverse every second list. This is also O(n) and a fair answer.

**Key idea:** Do **not** change the order in the queue. The next level depends on it. Only change where you **write**: the i-th node you pop goes to index `i`, or to index `count - 1 - i`.

**Dry run:** on the tree above.

| Level | Direction | Popped, in order | Written at indexes | List for the level |
|---|---|---|---|---|
| 0 | left to right | 1 | 0 | `[1]` |
| 1 | right to left | 2, 3 | 1, 0 | `[3, 2]` |
| 2 | left to right | 4, 5, 6, 7 | 0, 1, 2, 3 | `[4, 5, 6, 7]` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode { int val; TreeNode* left; TreeNode* right; };
TreeNode* node(int val, TreeNode* left = nullptr, TreeNode* right = nullptr) {
    return new TreeNode{val, left, right};
}

class Solution {
public:
    vector<vector<int>> zigzagLevelOrder(TreeNode* root) {
        vector<vector<int>> levels;
        queue<TreeNode*> pending;
        if (root) pending.push(root);
        bool leftToRight = true;
        while (!pending.empty()) {
            int count = pending.size();
            vector<int> values(count);  // sized first, so we can write anywhere
            for (int i = 0; i < count; i++) {
                TreeNode* current = pending.front();
                pending.pop();
                values[leftToRight ? i : count - 1 - i] = current->val;
                if (current->left) pending.push(current->left);  // always left first
                if (current->right) pending.push(current->right);
            }
            levels.push_back(values);
            leftToRight = !leftToRight;
        }
        return levels;
    }
};

int main() {
    Solution s;
    TreeNode* full = node(1, node(2, node(4), node(5)), node(3, node(6), node(7)));
    assert((s.zigzagLevelOrder(full) == vector<vector<int>>{{1}, {3, 2}, {4, 5, 6, 7}}));
    assert(s.zigzagLevelOrder(nullptr).empty());
    TreeNode* gaps = node(1, node(2, node(4, nullptr, node(8))),
                          node(3, nullptr, node(7, node(9))));
    assert((s.zigzagLevelOrder(gaps) == vector<vector<int>>{{1}, {3, 2}, {4, 7}, {9, 8}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time and O(w) extra space, not counting the output.

**Follow-up:** "Can you use a [deque](../03-linked-lists-stacks-queues/09-deque.md)?" Yes: add each value at the back or the front, by direction.

### P8. Populating Next Right Pointers in Each Node ([LeetCode 116](https://leetcode.com/problems/populating-next-right-pointers-in-each-node/), Medium)

**Problem:** The tree is **perfect**. Set the `next` pointer of every node to its right neighbor on the same level, or leave it null. The follow-up asks for O(1) extra space.

**Example:** for the perfect tree with values 1 to 7, the chains are `1`, then `2 -> 3`, then `4 -> 5 -> 6 -> 7`.

**Pattern:** Tree BFS

**How to recognize it:** "Next right node" means neighbors on one level, so it is a level question. "Perfect" and "constant space" tell you to use the links you have already built instead of a queue.

**Brute force:** Normal BFS. When you pop a node with `i < count - 1`, point it to the front of the queue. It is O(n) time, but the queue needs O(n) space, because the last level holds about half the nodes.

**Key idea:** Stand on a level that is already linked, and link the level below. A parent gives two kinds of links:

```text
      P  ------->  Q            1. inside P:      P.left.next  = P.right
     / \          / \           2. across parents: P.right.next = P.next.left
    a   b        c   d             (here a -> b, and b -> c)
```

**Dry run:** on values 1 to 7.

| Level you walk | Parent | Link inside the parent | Link to the next parent |
|---|---|---|---|
| 0 | 1 | 2 -> 3 | none, 1 has no `next` |
| 1 | 2 | 4 -> 5 | 5 -> 6 |
| 1 | 3 | 6 -> 7 | none, 3 has no `next` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Node { int val; Node* left; Node* right; Node* next; };

class Solution {
public:
    Node* connect(Node* root) {
        // Stop at the leaf level: it has no level below it.
        for (Node* first = root; first && first->left; first = first->left) {
            for (Node* parent = first; parent; parent = parent->next) {
                parent->left->next = parent->right;
                if (parent->next) parent->right->next = parent->next->left;
            }
        }
        return root;
    }
};

// Test helpers: a perfect tree with values 1..n, numbered level by level.
Node* perfect(int value, int n) {
    if (value > n) return nullptr;
    return new Node{value, perfect(2 * value, n), perfect(2 * value + 1, n), nullptr};
}
vector<int> chain(Node* start) {
    vector<int> values;
    for (; start; start = start->next) values.push_back(start->val);
    return values;
}

int main() {
    Solution s;
    Node* root = s.connect(perfect(1, 7));
    assert((chain(root) == vector<int>{1}));
    assert((chain(root->left) == vector<int>{2, 3}));
    assert((chain(root->left->left) == vector<int>{4, 5, 6, 7}));
    assert(s.connect(nullptr) == nullptr);
    Node* big = s.connect(perfect(1, 15));  // 11 -> 12 joins two far cousins
    assert((chain(big->left->left->left) == vector<int>{8, 9, 10, 11, 12, 13, 14, 15}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each parent is visited once. O(1) extra space: only two pointers.

### P9. Populating Next Right Pointers in Each Node II ([LeetCode 117](https://leetcode.com/problems/populating-next-right-pointers-in-each-node-ii/), Medium)

**Problem:** The same task as P8, but the tree can have **any** shape.

**Example:** `[1,2,3,4,5,null,7]` gives the chains `1`, then `2 -> 3`, then `4 -> 5 -> 7`.

**Pattern:** Tree BFS

**How to recognize it:** It is P8 without the word "perfect". A child may be missing, and the right neighbor may belong to a parent far along the level.

**Brute force:** The queue BFS of P8 works without any change. It costs O(n) space.

**Key idea:** Build the level below as a new linked list. A fake node called a **dummy** stands before its first member, and `tail` points to its last member. Walk the current level through `next` and append every child that exists.

**Dry run:** on the example.

| Level you walk | Parent | Children appended | List for the level below |
|---|---|---|---|
| `1` | 1 | 2, 3 | `2 -> 3` |
| `2 -> 3` | 2 | 4, 5 | `4 -> 5` |
| `2 -> 3` | 3 | 7 | `4 -> 5 -> 7` |
| `4 -> 5 -> 7` | 4, 5, 7 | none | empty, so stop |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Node { int val; Node* left; Node* right; Node* next; };
Node* node(int val, Node* left = nullptr, Node* right = nullptr) {
    return new Node{val, left, right, nullptr};
}

class Solution {
public:
    Node* connect(Node* root) {
        Node* levelStart = root;
        while (levelStart) {
            Node dummy{0, nullptr, nullptr, nullptr};  // stands before the level below
            Node* tail = &dummy;
            for (Node* parent = levelStart; parent; parent = parent->next) {
                for (Node* child : {parent->left, parent->right}) {
                    if (!child) continue;
                    tail->next = child;
                    tail = child;
                }
            }
            levelStart = dummy.next;  // the first real child, or null at the bottom
        }
        return root;
    }
};

// Test helper: reads every level through the next pointers.
vector<vector<int>> readLevels(Node* first) {
    vector<vector<int>> levels;
    while (first) {
        levels.emplace_back();
        Node* below = nullptr;
        for (Node* cur = first; cur; cur = cur->next) {
            levels.back().push_back(cur->val);
            if (!below) below = cur->left ? cur->left : cur->right;
        }
        first = below;
    }
    return levels;
}

int main() {
    Solution s;
    Node* root = s.connect(node(1, node(2, node(4), node(5)), node(3, nullptr, node(7))));
    assert((readLevels(root) == vector<vector<int>>{{1}, {2, 3}, {4, 5, 7}}));
    assert(s.connect(nullptr) == nullptr);
    // 5 has no children, so 8 must skip over it to reach 9.
    Node* gap = s.connect(node(1, node(2, node(4, node(8)), node(5)),
                               node(3, nullptr, node(7, nullptr, node(9)))));
    assert((readLevels(gap) == vector<vector<int>>{{1}, {2, 3}, {4, 5, 7}, {8, 9}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each node is a parent once and a child once. O(1) extra space: the dummy and a few pointers.

**Edge cases:** the leftmost node of a level has no children. Starting the next level at `levelStart->left` fails here. `dummy.next` always finds the real first child.

### P10. Reverse Odd Levels of Binary Tree ([LeetCode 2415](https://leetcode.com/problems/reverse-odd-levels-of-binary-tree/), Medium)

**Problem:** In a non-empty perfect tree, reverse the order of the values on every odd level. The root is on level 0.

**Example:** `[1,2,3,4,5,6,7]` gives `[1,3,2,4,5,6,7]`. Only level 1 is odd here.

**Pattern:** Tree BFS

**How to recognize it:** "Every odd level" is a rule about whole levels. Reversing needs the first and last node of a level at the same time, so keep each level in a list.

**Key idea:** Keep the nodes of one level in a vector. On an odd level, swap **values** from both ends towards the middle. The links of the tree never change.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode { int val; TreeNode* left; TreeNode* right; };

class Solution {
public:
    TreeNode* reverseOddLevels(TreeNode* root) {
        vector<TreeNode*> level = {root};  // the tree has at least one node
        for (bool odd = false; !level.empty(); odd = !odd) {
            if (odd) {
                for (int i = 0, j = (int)level.size() - 1; i < j; i++, j--)
                    swap(level[i]->val, level[j]->val);
            }
            vector<TreeNode*> below;
            for (TreeNode* current : level) {
                if (!current->left) continue;  // perfect tree: two children or none
                below.push_back(current->left);
                below.push_back(current->right);
            }
            level = below;
        }
        return root;
    }
};

// Test helpers: a perfect tree with values 1..n, and a level by level reader.
TreeNode* perfect(int value, int n) {
    if (value > n) return nullptr;
    return new TreeNode{value, perfect(2 * value, n), perfect(2 * value + 1, n)};
}
vector<int> flatten(TreeNode* root) {
    vector<TreeNode*> order = {root};
    vector<int> values;
    for (int i = 0; i < (int)order.size(); i++) {
        values.push_back(order[i]->val);
        if (order[i]->left) order.push_back(order[i]->left);
        if (order[i]->right) order.push_back(order[i]->right);
    }
    return values;
}

int main() {
    Solution s;
    assert((flatten(s.reverseOddLevels(perfect(1, 7))) == vector<int>{1, 3, 2, 4, 5, 6, 7}));
    assert((flatten(s.reverseOddLevels(perfect(1, 1))) == vector<int>{1}));
    // Levels 1 and 3 are reversed. Level 2 (values 4 to 7) must stay.
    assert((flatten(s.reverseOddLevels(perfect(1, 15))) ==
            vector<int>{1, 3, 2, 4, 5, 6, 7, 15, 14, 13, 12, 11, 10, 9, 8}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time. O(n) extra space, because the last level holds about half the nodes.

**Follow-up:** "Can you use less space?" Use DFS on **mirror pairs**. Start with the two children of the root. For a pair `(a, b)` on an odd level, swap their values. Then recurse on `(a.left, b.right)` and `(a.right, b.left)`. The stack is only O(log n) deep.

### P11. Check Completeness of a Binary Tree ([LeetCode 958](https://leetcode.com/problems/check-completeness-of-a-binary-tree/), Medium)

**Problem:** Decide whether the tree is complete, as defined in section 6.

**Example:** `[1,2,3,4,5,6]` gives `true`. `[1,2,3,4,5,null,7]` gives `false`, because 7 has an empty place on its left.

**Pattern:** Tree BFS

**How to recognize it:** "Complete" is a rule about positions in level order: filled from the top, then from the left, with no holes.

**Brute force:** Collect each level with its null places and check the rules level by level. It works, but it has many special cases.

**Key idea:** Push the **null** children into the queue too. A popped null is a hole. The tree is complete exactly when no real node comes out after a hole.

Why both directions hold: in a complete tree all nodes fill the first n positions, so every null comes after them. In a tree that is not complete, take the first empty position that has a node somewhere after it. Its parent comes earlier, so it is a real node. BFS pushes that null from it, and pops it before the later node.

**Dry run:** on `[1,2,3,4,5,null,7]`. A `-` is a null.

| Popped | Hole seen before? | Action | Queue after |
|---|---|---|---|
| 1 | no | push 2, 3 | `2 3` |
| 2 | no | push 4, 5 | `3 4 5` |
| 3 | no | push -, 7 | `4 5 - 7` |
| 4 | no | push -, - | `5 - 7 - -` |
| 5 | no | push -, - | `- 7 - - - -` |
| - | no | remember the hole | `7 - - - -` |
| 7 | **yes** | return false | |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode { int val; TreeNode* left; TreeNode* right; };
TreeNode* node(int val, TreeNode* left = nullptr, TreeNode* right = nullptr) {
    return new TreeNode{val, left, right};
}

class Solution {
public:
    bool isCompleteTree(TreeNode* root) {
        queue<TreeNode*> pending;
        pending.push(root);
        bool seenHole = false;
        while (!pending.empty()) {
            TreeNode* current = pending.front();
            pending.pop();
            if (!current) {
                seenHole = true;
                continue;
            }
            if (seenHole) return false;   // a real node to the right of, or below, a hole
            pending.push(current->left);  // push even when null
            pending.push(current->right);
        }
        return true;
    }
};

int main() {
    Solution s;
    assert(s.isCompleteTree(node(1, node(2, node(4), node(5)), node(3, node(6)))));
    assert(!s.isCompleteTree(node(1, node(2, node(4), node(5)), node(3, nullptr, node(7)))));
    assert(s.isCompleteTree(node(1)));
    assert(!s.isCompleteTree(node(1, nullptr, node(2))));  // right child without a left one
    // Node 2 lacks a right child, but node 3 on the same level has a child.
    assert(!s.isCompleteTree(node(1, node(2, node(4)), node(3, node(6)))));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because there are n nodes and n + 1 null places. O(n) space for the queue.

**Follow-up:** "Solve it with position indexes." Number the root 1 and the children of p as 2p and 2p + 1. A tree with n nodes is complete exactly when no position is larger than n, because n different positions up to n must be 1 to n. Stop at the first larger one, so that numbers stay small.

### P12. Maximum Width of Binary Tree ([LeetCode 662](https://leetcode.com/problems/maximum-width-of-binary-tree/), Medium)

**Problem:** The width of a level counts its places from the leftmost node to the rightmost node, including empty places between them. Return the largest width of a non-empty tree. The answer fits in a 32-bit signed integer.

**Example:** `[1,3,2,5,3,null,9]` (the tree in P4) gives `4`. Level 2 is `5, 3, -, 9`.

**Pattern:** Tree BFS

**How to recognize it:** Empty places count. So counting the nodes in the queue is not enough. You need to know **where** each node is.

**Brute force:** Push every empty place into the queue and trim the empty ends of each level. The places between the ends can double on every level. Only 61 nodes, in two arms that move apart, can make a level with about a billion places.

**Key idea:** Store a position next to each node (section 5). The width of a level is `last - first + 1`. Positions double on every level, so they overflow after about 63 levels. Subtract the first position of the level before you make the child positions. This moves the whole level by the same amount, so no distance changes, and the level below also just moves as one block. After the shift, a position is smaller than the width, so its children fit easily in `long long`.

**Dry run:** on the example. "Shifted" means position minus first.

| Level | (value, position) in queue | first | Shifted | Width | Children (value, position) |
|---|---|---|---|---|---|
| 0 | (1,0) | 0 | 0 | 1 | (3,0) (2,1) |
| 1 | (3,0) (2,1) | 0 | 0, 1 | 2 | (5,0) (3,1) (9,3) |
| 2 | (5,0) (3,1) (9,3) | 0 | 0, 1, 3 | 4 | none |

Here `first` is always 0. In a tree where the root has only a right child, level 1 has `first = 1`, and the shift moves that child to 0.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode { int val; TreeNode* left; TreeNode* right; };
TreeNode* node(int val, TreeNode* left = nullptr, TreeNode* right = nullptr) {
    return new TreeNode{val, left, right};
}

class Solution {
public:
    int widthOfBinaryTree(TreeNode* root) {
        long long best = 0;
        queue<pair<TreeNode*, long long>> pending;  // node and its position
        pending.push({root, 0});  // the tree has at least one node
        while (!pending.empty()) {
            long long first = pending.front().second;
            long long shifted = 0;
            for (int i = pending.size(); i > 0; i--) {
                auto [current, position] = pending.front();
                pending.pop();
                shifted = position - first;  // this level now starts at 0
                if (current->left) pending.push({current->left, 2 * shifted});
                if (current->right) pending.push({current->right, 2 * shifted + 1});
            }
            best = max(best, shifted + 1);  // shifted now belongs to the last node
        }
        return (int)best;
    }
};

int main() {
    Solution s;
    assert(s.widthOfBinaryTree(node(1, node(3, node(5), node(3)),
                                    node(2, nullptr, node(9)))) == 4);
    assert(s.widthOfBinaryTree(node(1)) == 1);
    TreeNode* chain = node(0);
    for (int i = 0; i < 100; i++) chain = node(0, nullptr, chain);  // positions would overflow
    assert(s.widthOfBinaryTree(chain) == 1);
    TreeNode* outerLeft = nullptr;
    TreeNode* outerRight = nullptr;
    for (int i = 0; i < 30; i++) {  // two long arms that move apart
        outerLeft = node(0, outerLeft, nullptr);
        outerRight = node(0, nullptr, outerRight);
    }
    assert(s.widthOfBinaryTree(node(0, outerLeft, outerRight)) == (1 << 30));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time and O(w) space, where w counts real nodes only.

### P13. All Nodes Distance K in Binary Tree ([LeetCode 863](https://leetcode.com/problems/all-nodes-distance-k-in-binary-tree/), Medium)

**Problem:** Given a node `target` in the tree and a number `k`, return the values of all nodes exactly `k` edges away from `target`, in any order.

**Example:** on the tree in section 7, with target 5 and `k = 2`, the answer is `[7,4,1]`.

**Pattern:** Tree BFS, Graph BFS

**How to recognize it:** The distance starts at a node that is **not** the root. Some answers are below the target and some are reached by going up first.

**Brute force:** For every node, compute its distance to the target with a separate walk. That is O(n^2).

**Key idea:** Build a parent map. Then run BFS from the target with three neighbors per node. After exactly `k` rounds, the queue holds the answer.

**Dry run:**

| Round | Queue after the round | How they were reached |
|---|---|---|
| start | 5 | the target |
| 1 | 6, 2, 3 | left, right and parent of 5 |
| 2 | 7, 4, 1 | 7 and 4 from 2, and 1 from 3 |

`k = 2`, so stop here.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode { int val; TreeNode* left; TreeNode* right; };
TreeNode* node(int val, TreeNode* left = nullptr, TreeNode* right = nullptr) {
    return new TreeNode{val, left, right};
}

class Solution {
public:
    vector<int> distanceK(TreeNode* root, TreeNode* target, int k) {
        unordered_map<TreeNode*, TreeNode*> parent;
        queue<TreeNode*> pending;
        pending.push(root);
        while (!pending.empty()) {  // first walk: remember every parent
            TreeNode* current = pending.front();
            pending.pop();
            for (TreeNode* child : {current->left, current->right}) {
                if (!child) continue;
                parent[child] = current;
                pending.push(child);
            }
        }
        unordered_set<TreeNode*> visited = {target};
        pending.push(target);  // second walk: spread out from the target
        for (int distance = 0; distance < k && !pending.empty(); distance++) {
            for (int i = pending.size(); i > 0; i--) {
                TreeNode* current = pending.front();
                pending.pop();
                for (TreeNode* next : {current->left, current->right, parent[current]}) {
                    if (next && visited.insert(next).second) pending.push(next);
                }
            }
        }
        vector<int> result;
        for (; !pending.empty(); pending.pop()) result.push_back(pending.front()->val);
        return result;
    }
};

int main() {
    TreeNode* seven = node(7);
    TreeNode* five = node(5, node(6), node(2, seven, node(4)));
    TreeNode* root = node(3, five, node(1, node(0), node(8)));
    auto sortedAnswer = [&](TreeNode* target, int k) {
        vector<int> found = Solution().distanceK(root, target, k);
        sort(found.begin(), found.end());
        return found;
    };
    assert((sortedAnswer(five, 2) == vector<int>{1, 4, 7}));
    assert((sortedAnswer(five, 0) == vector<int>{5}));  // only the target
    assert(sortedAnswer(five, 10).empty());             // farther than any node
    assert((sortedAnswer(seven, 3) == vector<int>{3, 6}));  // up two or three levels
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time on average, because of the hash tables. O(n) space for the map, the set and the queue.

**Follow-up:** "Can you avoid the parent map?" Yes. Let a DFS return how far below the current node the target is. At an ancestor d steps above the target, with d < k, collect the nodes k - d - 1 steps below its **other** child. If d = k, take the ancestor itself. Also collect the nodes k steps below the target. The extra space is then the recursion stack, O(h).

### P14. Amount of Time for Binary Tree to Be Infected ([LeetCode 2385](https://leetcode.com/problems/amount-of-time-for-binary-tree-to-be-infected/), Medium)

**Problem:** All values are different. At minute 0 the node with value `start` is infected. Each minute the infection spreads to every neighbor (parent or child). Return the minutes needed to infect the whole tree.

**Example:** `[1,5,3,null,4,10,6,9,2]` with `start = 3` gives `4`.

```text
          1
        /   \
       5    [3]      minute 0: 3
        \   / \      minute 1: 1, 10, 6
        4  10  6     minute 2: 5
       / \           minute 3: 4
      9   2          minute 4: 9, 2
```

**Pattern:** Tree BFS, Graph BFS

**How to recognize it:** Something spreads one edge per minute in all directions. That is BFS from the start node. The answer is the distance to the farthest node.

**Brute force:** Simulate each minute by scanning the whole tree for new infections. That is O(n * minutes), which is O(n^2) on a chain.

**Key idea:** Values are unique, so a value can name a node. Turn the tree into an **adjacency list** (for each node, the list of its neighbors) and run BFS. A tree has no cycles, so you do not need a visited set. It is enough to never step back to the node you came from.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode { int val; TreeNode* left; TreeNode* right; };
TreeNode* node(int val, TreeNode* left = nullptr, TreeNode* right = nullptr) {
    return new TreeNode{val, left, right};
}

class Solution {
public:
    int amountOfTime(TreeNode* root, int start) {
        unordered_map<int, vector<int>> neighbors;
        vector<TreeNode*> order = {root};
        for (int i = 0; i < (int)order.size(); i++) {  // a vector used as a queue
            TreeNode* current = order[i];
            for (TreeNode* child : {current->left, current->right}) {
                if (!child) continue;
                neighbors[current->val].push_back(child->val);
                neighbors[child->val].push_back(current->val);
                order.push_back(child);
            }
        }
        queue<pair<int, int>> infected;  // node, and the neighbor that infected it
        infected.push({start, -1});      // all values are positive, so -1 is no node
        int minutes = -1;                // the first round is minute 0
        while (!infected.empty()) {
            minutes++;
            for (int i = infected.size(); i > 0; i--) {
                auto [current, from] = infected.front();
                infected.pop();
                for (int next : neighbors[current]) {
                    if (next != from) infected.push({next, current});
                }
            }
        }
        return minutes;
    }
};

int main() {
    Solution s;
    TreeNode* root = node(1, node(5, nullptr, node(4, node(9), node(2))),
                          node(3, node(10), node(6)));
    assert(s.amountOfTime(root, 3) == 4);
    assert(s.amountOfTime(node(7), 7) == 0);  // a single node
    TreeNode* chain = node(100000);
    for (int v = 99999; v >= 1; v--) chain = node(v, nullptr, chain);  // very deep tree
    assert(s.amountOfTime(chain, 1) == 99999);
    assert(s.amountOfTime(chain, 50000) == 50000);  // start in the middle: 100000 is farther
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time on average, because of the hash map. O(n) space. No recursion is used, so a very deep tree is safe.

**Follow-up:** "Solve it with O(h) space." Use one DFS that returns the number of levels in each subtree, and the distance down to `start` if it is there. At each ancestor, one candidate is its distance to `start` plus the number of levels in the other child's subtree. Another candidate is the deepest node below `start`. The answer is the largest candidate.

### P15. Find Minimum Diameter After Merging Two Trees ([LeetCode 3203](https://leetcode.com/problems/find-minimum-diameter-after-merging-two-trees/), Hard)

**Problem:** Two trees are edge lists with `n` and `m` nodes numbered from 0 (`1 <= n, m <= 100000`). Add one edge between a node of the first tree and a node of the second. Return the smallest possible **diameter** of the new tree: the number of edges on its longest path.

**Example:** `edges1 = [[0,1],[1,2],[1,3],[3,4]]` and `edges2 = [[0,1],[1,2]]` give `4`. Join node 1 of both trees: from node 4 to node 0 of the second tree there are then 4 edges.

```text
first tree:  0 - 1 - 3 - 4        second tree:  0 - 1 - 2
                 |
                 2
```

**Pattern:** Tree BFS, Graph BFS

**How to recognize it:** "Connect one node of each tree" and "minimum diameter" ask which node of a tree has the **smallest distance to its farthest node**. The trees are only edge lists, so run BFS as in P14.

**Brute force:** Try all n * m new edges, and find the diameter of each joined tree in O(n + m). That is O(n * m * (n + m)), too slow.

**Key idea:** Join `x` in the first tree to `y` in the second. A longest path stays inside one tree or crosses the new edge. So the new diameter is `max(D1, D2, far(x) + 1 + far(y))`. Here D1 and D2 are the old diameters, and `far(x)` is the distance from `x` to the farthest node of its own tree. So make `far(x)` and `far(y)` as small as possible.

Take a longest path in one tree, from `u` to `v`, with D edges. Here `dist` is a distance in edges.

- `far(x)` is at least D / 2 rounded up, because `dist(x,u) + dist(x,v) >= D` for every `x`.
- A **middle** node of that path reaches this value. The way from it to any node shares no edge with at least one half of the path. So a farther node, joined with that half, would make a path longer than D.

So the best `far` is `(D + 1) / 2` in integer division. It is called the **radius**.

To find D, run BFS from any node `s` and take a node `a` on the last level. Run BFS again from `a`: its last level number is D. Why? Let `c` be the exact middle of the `u` to `v` path (halfway along an edge when D is odd, and D/2 is not rounded here). As above, no node is farther than D/2 from `c`. The way from `s` to `c` also misses one half, say the one to `u`. So the path from `s` to `u` goes through `c`: `dist(s,u) = dist(s,c) + D/2`, and no node can be farther from `s`. So the farthest node `a` is that far, and `dist(a,c) = D/2`. The same formula with `a` as the start gives `D/2 + D/2 = D`.

**Dry run:** the farthest node reported is the last one popped.

| Tree | BFS from | Level 0 | Level 1 | Level 2 | Level 3 | Farthest node, distance |
|---|---|---|---|---|---|---|
| first | 0 | 0 | 1 | 2, 3 | 4 | 4, 3 |
| first | 4 | 4 | 3 | 1 | 0, 2 | 2, 3 |
| second | 0 | 0 | 1 | 2 | none | 2, 2 |
| second | 2 | 2 | 1 | 0 | none | 0, 2 |

So D1 = 3, D2 = 2, and the answer is `max(3, 2, 2 + 1 + 1) = 4`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minimumDiameterAfterMerge(vector<vector<int>>& edges1, vector<vector<int>>& edges2) {
        int first = diameter(edges1);
        int second = diameter(edges2);
        int across = (first + 1) / 2 + 1 + (second + 1) / 2;  // radius, new edge, radius
        return max({first, second, across});  // an old long path may still be the longest
    }

private:
    int diameter(const vector<vector<int>>& edges) {
        vector<vector<int>> neighbors(edges.size() + 1);  // a tree has one node more than edges
        for (const vector<int>& edge : edges) {
            neighbors[edge[0]].push_back(edge[1]);
            neighbors[edge[1]].push_back(edge[0]);
        }
        int end = farthest(neighbors, 0).first;  // one end of a longest path
        return farthest(neighbors, end).second;
    }

    // BFS: a farthest node and its distance.
    pair<int, int> farthest(const vector<vector<int>>& neighbors, int start) {
        queue<pair<int, int>> pending;  // node, and the node we came from
        pending.push({start, -1});
        int last = start, distance = -1;
        while (!pending.empty()) {
            distance++;
            for (int i = pending.size(); i > 0; i--) {
                auto [current, from] = pending.front();
                pending.pop();
                last = current;
                for (int next : neighbors[current]) {
                    if (next != from) pending.push({next, current});  // never step back
                }
            }
        }
        return {last, distance};
    }
};

int main() {
    Solution s;
    auto solve = [&](vector<vector<int>> a, vector<vector<int>> b) {
        return s.minimumDiameterAfterMerge(a, b);
    };
    assert(solve({{0, 1}, {1, 2}, {1, 3}, {3, 4}}, {{0, 1}, {1, 2}}) == 4);
    assert(solve({}, {}) == 1);                // two single nodes: only the new edge
    assert(solve({{0, 1}}, {{0, 1}}) == 3);    // odd diameters: the radius rounds up
    vector<vector<int>> chain;                 // 100000 nodes in a line
    for (int i = 1; i < 100000; i++) chain.push_back({i - 1, i});
    assert(solve(chain, {}) == 99999);         // the old diameter wins
    assert(solve(chain, chain) == 100001);     // 50000 + 1 + 50000
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + m) time: two BFS runs per tree, and a run looks at each edge at most twice. O(n + m) space for the lists and the queue.

**Follow-up:** "And the **largest** possible diameter?" Join an end of a longest path in each tree: D1 + 1 + D2.

### P16. Height of Binary Tree After Subtree Removal Queries ([LeetCode 2458](https://leetcode.com/problems/height-of-binary-tree-after-subtree-removal-queries/), Hard)

**Problem:** A binary tree has `n` nodes with the different values 1 to `n` (`2 <= n <= 100000`). Each of up to `min(n, 10000)` queries names a node that is not the root. Remove that node with everything below it, and report the **height** of what remains: the edges from the root to the deepest node. Every query starts from the original tree.

**Example:** on the tree below, queries `[3,5,4,7]` give `[2,2,3,2]`. Without node 3 and its subtree, the deepest node is 4, two edges below the root.

```text
level 0          1
               /   \
level 1       2     3
             /     / \
level 2     4     5   6
                 /
level 3         7
```

**Pattern:** Tree BFS

**How to recognize it:** "Remove the subtree", "independent queries" and "height after" tell you to prepare every node's answer once. Height is about the deepest level, and a removed node competes only with the **others on its level**. So keep the nodes level by level, as in P10.

**Brute force:** For each query, walk the tree without entering the named node, and record the deepest level. For q queries that is O(n * q), up to a billion node visits.

**Key idea:** Remove node `x` on level `d`. A node that remains is either above level `d`, or inside the subtree of another node `y` of level `d`. Let `height(y)` count the edges from `y` down to the deepest node of its subtree. That subtree reaches level `d + height(y)`, which beats everything above level `d`.

- If other nodes share the level, the answer is `d` plus the **largest height among them**.
- If `x` is alone, the deepest remaining level is `d - 1`, where its parent is. The same formula works if "no other node" counts as height -1.

So each level needs only its two largest heights, `best` and `second`. If `x` has height `best`, use `second`, otherwise use `best`. With a tie, the two are equal, so the rule still holds.

Collect the levels top down. Then process them **bottom up**, so that children get their heights before their parent.

**Dry run:** on the example.

| Level d | node: height | best | second | Removed node: new height |
|---|---|---|---|---|
| 3 | 7: 0 | 0 | -1 | 7: 3 + (-1) = 2 |
| 2 | 4: 0, 5: 1, 6: 0 | 1 | 0 | 4: 3, 5: 2, 6: 3 |
| 1 | 2: 1, 3: 2 | 2 | 1 | 2: 3, 3: 2 |

The queries `[3,5,4,7]` read `[2,2,3,2]` from the last column.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode { int val; TreeNode* left; TreeNode* right; };
TreeNode* node(int val, TreeNode* left = nullptr, TreeNode* right = nullptr) {
    return new TreeNode{val, left, right};
}

class Solution {
public:
    vector<int> treeQueries(TreeNode* root, vector<int>& queries) {
        vector<vector<TreeNode*>> levels;
        vector<TreeNode*> level = {root};
        int n = 0;
        while (!level.empty()) {
            levels.push_back(level);
            n += level.size();
            vector<TreeNode*> below;
            for (TreeNode* current : level) {
                if (current->left) below.push_back(current->left);
                if (current->right) below.push_back(current->right);
            }
            level = below;
        }
        vector<int> height(n + 1), answer(n + 1);  // indexed by node value, 1 to n
        for (int d = (int)levels.size() - 1; d >= 0; d--) {  // bottom up: children first
            int best = -1, second = -1;                      // -1 means "no node"
            for (TreeNode* current : levels[d]) {
                int h = 0;
                for (TreeNode* child : {current->left, current->right}) {
                    if (child) h = max(h, height[child->val] + 1);
                }
                height[current->val] = h;
                if (h > best) {
                    second = best;
                    best = h;
                } else {
                    second = max(second, h);
                }
            }
            for (TreeNode* current : levels[d]) {  // best and second are now final
                int other = height[current->val] == best ? second : best;
                answer[current->val] = d + other;
            }
        }
        vector<int> result;
        for (int value : queries) result.push_back(answer[value]);
        return result;
    }
};

int main() {
    Solution s;
    auto solve = [&](TreeNode* root, vector<int> queries) { return s.treeQueries(root, queries); };
    TreeNode* root = node(1, node(2, node(4)), node(3, node(5, node(7)), node(6)));
    assert((solve(root, {3, 5, 4, 7}) == vector<int>{2, 2, 3, 2}));
    assert((solve(node(1, node(2)), {2}) == vector<int>{0}));  // only the root remains
    TreeNode* tie = node(1, node(2, node(4)), node(3, node(5)));
    assert((solve(tie, {2, 3, 4}) == vector<int>{2, 2, 2}));  // two equally tall subtrees
    TreeNode* chain = node(100000);  // value v is on level v - 1
    for (int v = 99999; v >= 1; v--) chain = node(v, nullptr, chain);
    assert((solve(chain, {2, 100000, 500}) == vector<int>{0, 99998, 498}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + q) time for q queries: O(n) to prepare, then one array read per query. O(n) extra space for the levels and arrays, not counting the output. No recursion, so a deep tree is safe.

**Follow-up:** "Solve it without levels." In DFS **preorder** (node, left subtree, right subtree), each subtree is one unbroken block. Take the largest depth before or after the block, using prefix and suffix maximums.

## Common pitfalls

1. **Writing `i < pending.size()` in the inner loop.** The size grows while you push children, so levels mix. Read `count` once, before the loop.
2. **Pushing a null root.** The next line reads `current->val` and crashes. Check `if (root)` when the tree may be empty.
3. **Following only `right` pointers for the right side view.** A deeper left branch is also visible. Take the last node of every level.
4. **Pushing the right child first on zigzag levels.** The next level then comes out in a mixed order. Keep the queue order and change the write index.
5. **Bad types and start values.** A level sum needs `long long`. A maximum that starts at 0 is wrong when all values are negative.
6. **Not shifting positions in the width problem.** A deep tree overflows. Subtract the first position of each level.
7. **No visited check after adding parent links.** The search goes from a node to its parent and back again, forever when it has no round limit.
8. **Assuming a perfect tree in P9.** `parent->next->left` may be null, and the real neighbor may be several parents away.

## Practice list

- [ ] [Minimum Depth of Binary Tree](https://leetcode.com/problems/minimum-depth-of-binary-tree/) (LeetCode 111, Easy): return the level of the first leaf you pop, plus 1 (it counts nodes).
- [ ] [Cousins in Binary Tree](https://leetcode.com/problems/cousins-in-binary-tree/) (LeetCode 993, Easy): record the depth and parent of both values.
- [ ] [Find Bottom Left Tree Value](https://leetcode.com/problems/find-bottom-left-tree-value/) (LeetCode 513, Medium): keep the first value of each level.
- [ ] [Deepest Leaves Sum](https://leetcode.com/problems/deepest-leaves-sum/) (LeetCode 1302, Medium): the sum of the last level.
- [ ] [Even Odd Tree](https://leetcode.com/problems/even-odd-tree/) (LeetCode 1609, Medium): check parity and strict order along each level.
- [ ] [Kth Largest Sum in a Binary Tree](https://leetcode.com/problems/kth-largest-sum-in-a-binary-tree/) (LeetCode 2583, Medium): collect all level sums.
- [ ] [Add One Row to Tree](https://leetcode.com/problems/add-one-row-to-tree/) (LeetCode 623, Medium): stop one level above the new row. Depth 1 is a new root.
- [ ] [Complete Binary Tree Inserter](https://leetcode.com/problems/complete-binary-tree-inserter/) (LeetCode 919, Medium): keep a queue of nodes that still miss a child.
- [ ] [Cousins in Binary Tree II](https://leetcode.com/problems/cousins-in-binary-tree-ii/) (LeetCode 2641, Medium): level sum minus the sum of a node and its sibling.

## Interview questions

<details>
<summary><strong>Q1. How does your loop know where a level ends?</strong></summary>

At the start of a round, the queue holds exactly the nodes of one level. I save that count and pop only that many. The children I push during the round form the next level.

</details>

<details>
<summary><strong>Q2. Which uses less memory, BFS or DFS?</strong></summary>

It depends on the shape. BFS needs space for the widest level, which is about n / 2 in a perfect tree. DFS needs space for the height, which is n in a chain. So DFS is better for wide trees, and BFS is better for deep ones.

</details>

<details>
<summary><strong>Q3. Why is BFS a good choice for minimum depth?</strong></summary>

BFS visits nodes in order of depth. So the first leaf it pops is a shallowest leaf, and I can stop there. The worst case is still O(n).

</details>

<details>
<summary><strong>Q4. In the width problem, why may you subtract the first position of a level?</strong></summary>

Width is a difference of two positions on the same level. Subtracting the same number from all of them keeps every difference. Their children then move together by twice that number, so the widths below do not change either.

</details>

<details>
<summary><strong>Q5. How do you search upwards in a tree without parent pointers?</strong></summary>

I walk the tree once and store each node's parent in a hash map. Then I treat the tree as a graph and run BFS with a visited set. This costs O(n) extra space. A DFS that returns the distance to the target avoids the map.

</details>
