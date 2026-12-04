# Tree DP

> **Level:** Advanced · **Priority:** T2 · **Time:** 300 min · **Read first:** [Tree DFS problems](../07-trees/03-tree-dfs-problems.md), [Dynamic programming from zero](01-dp-from-zero.md) · **Next:** [Bitmask DP](12-bitmask-dp.md)

Tree DP is dynamic programming (DP) where each subproblem is a subtree: a node and everything below it. You solve the children first, then combine them at the parent.

## Quick revision

- **State:** `dp[node][choice]` = the best answer inside the subtree of `node`, under that choice.
- **Order:** children before parents (post-order). A recursive DFS does this by itself.
- **Design question:** "What must my parent know about me?" The reply is your list of states.
- **Rob or skip:** `take = value + sum of skip(child)`. `skip = sum of max(take, skip)` over the children.
- **Cameras:** three states: has a camera, covered by a child, not covered yet.
- **Longest path anywhere:** at each node, join the best arm so far with the new child's arm. Return **one** arm to the parent.
- **Rerooting:** use it when you need an answer for **every** node as the root. One pass goes up, one pass goes down.
- **Sum of distances:** moving the root from parent to child gives `ans[child] = ans[parent] - size[child] + (n - size[child])`.
- **Rerooting with max:** you cannot subtract from a maximum. Keep the **two best** child arms.
- **Tree knapsack:** `best[v][j]` = best value of j connected nodes whose highest node is `v`. Merge children one at a time.
- **Tree knapsack cost:** O(n^2) without a size limit, O(n * k) with the limit k, if each loop stops at the subtree size.
- Deep trees (about 100,000 nodes in a line) can overflow the call stack. A breadth-first order, read backwards, avoids recursion.
- Most tree DP is O(n) time: each edge is combined once.

## How to recognize it

Ask these questions. If all four answers are yes, use tree DP.

1. Is the structure a tree: connected, with no cycle? (n nodes and n - 1 edges, plus "connected", means a tree.)
2. Do you choose, count, add or maximize something over many nodes, or over paths between them?
3. If you fix a few facts about a node, do its child subtrees become independent of each other?
4. Can you name those facts with a small number of states?

Then pick the shape.

```mermaid
flowchart TD
    A["Tree problem"] --> B{"Answer needed for every node as root?"}
    B -->|"yes"| C["Rerooting: pass up, then pass down"]
    B -->|"no"| D{"Is there a budget, such as pick k nodes?"}
    D -->|"yes"| E["Tree knapsack: a table per node"]
    D -->|"no"| F{"A single path anywhere in the tree?"}
    F -->|"yes"| G["Arms: join two at the bend, return one"]
    F -->|"no"| H["A few states per node, such as take or skip"]
```

| Words in the problem | What they tell you |
|---|---|
| "no two directly connected nodes", "parent and child cannot both" | Two states: take or skip |
| "minimum number of cameras, guards or stations to cover all nodes" | Several states: who covers this node |
| "longest path", "maximum path sum", "diameter" (the longest path), on a tree | Arms and bends |
| "path where adjacent nodes are different" (or another edge rule) | Arms, and join a child only if the edge is allowed |
| "for each node i, return the sum or maximum over all other nodes" | Rerooting |
| "select exactly k nodes", "connected", "budget", on a tree | Tree knapsack |
| "remove edges so that every component ..." | A state for what is still attached to the parent |
| "number of ways to color or choose nodes" | The same states, but add the options and multiply the children |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| One fact per subtree, such as height or sum, with no choice | [Tree DFS problems](../07-trees/03-tree-dfs-problems.md) | A plain DFS return value is enough. |
| The graph has cycles and about 20 nodes | [Bitmask DP](12-bitmask-dp.md) | Subtrees are not independent, so you must remember which nodes you chose. |
| Directed graph with no cycle, where paths meet again | [Topological sort](../08-graphs/06-topological-sort.md) with DP | A node can have several parents, so adding subtree counts can count a node twice. |
| Minimum cover on a large general graph | [NP-hard problems](../06-recursion-backtracking-greedy/09-np-hard-and-approximation.md) | No fast exact method is known. |
| Many questions "distance between u and v" | [LCA and binary lifting](../12-advanced-data-structures/09-lca-and-binary-lifting.md) | You need fast queries, not one value per subtree. |

## 1. The idea in plain English

A company plans a party. Each person has a "fun" score. Nobody may come together with their direct boss. You want the largest total fun.

```text
        A(5)          A is the boss of B and C.
        /  \          B is the boss of D.
     B(4)  C(3)
      /
    D(6)
```

The boss cannot decide alone. So she asks each direct report for **two** numbers: "What is the best total in your group **if you come**, and **if you stay home**?"

| Person | If they come | If they stay home |
|---|---|---|
| D | 6 | 0 |
| C | 3 | 0 |
| B | 4 + D stays (0) = 4 | best of D (6) = 6 |
| A | 5 + B stays (6) + C stays (0) = 11 | best of B (6) + best of C (3) = 9 |

The answer is `max(11, 9) = 11`: invite A and D.

This is tree DP. Each node keeps a few numbers about its subtree, computed only from the numbers of its children. The root gives the answer. It works because a tree has no cycles: once you decide about A, the groups under B and C cannot affect each other.

## 2. Compute from the children

### Designing the state

Use four steps.

| Step | Question | Party example |
|---|---|---|
| 1 | What can the parent's decision depend on? | Whether the child comes |
| 2 | So which states does each node need? | `come`, `stay` |
| 3 | How do the children combine into each state? | Add them, with only the allowed child states |
| 4 | What is the answer at the root? | The better of the two states |

Common ways to combine children:

| Goal | Combine |
|---|---|
| Best total, children independent | **Add** the best allowed state of each child |
| Number of ways | **Add** the options of one child, then **multiply** across children |
| "At least one child must be X" | Take the cheapest total, then pay the smallest extra to force one child into X |
| Longest single path | Keep only the **largest** one or two children |
| Shared budget of k | **Merge** tables, as in [section 7](#7-knapsack-on-trees) |

### Trees given as edge lists

Many problems give `n - 1` edges and no root. Pick node 0 as the root and never walk back to the parent ([N-ary and general trees](../07-trees/14-n-ary-trees.md) covers this storage).

A line of 100,000 nodes makes a recursion 100,000 calls deep, which can overflow the call stack. Instead, list the nodes breadth-first from the root, so parents come first. Read the list **backwards** and children come first. [Section 6](#when-you-cannot-subtract) has the code.

## 3. Choose or skip

The party problem is the **maximum weight independent set** on a tree. (An independent set is a set of nodes with no edge between any two of them.) The same two states solve several problems. Here `in` means the node is chosen, `out` means it is not, and `c` runs over the children.

| Problem | `in(v)` | `out(v)` | Answer at the root |
|---|---|---|---|
| Largest total, no two adjacent | `value[v] + sum out(c)` | `sum max(in(c), out(c))` | `max(in, out)` |
| Smallest set that touches every edge (vertex cover) | `1 + sum min(in(c), out(c))` | `sum in(c)` | `min(in, out)` |
| Count the independent sets | `product of out(c)` | `product of (in(c) + out(c))` | `in + out` |

Counts grow fast, so such problems usually ask for a remainder (modulo).

Read the second row like this. If `v` is not chosen, each edge from `v` to a child must be touched by the child. So every child must be chosen. [P2](#p2-house-robber-iii-leetcode-337-medium) is the first row.

## 4. More than two states

Sometimes "chosen or not" is not enough. In a covering problem, a node without a camera can be in two different situations. Either someone below already watches it, or it still waits for its parent. The parent must treat these differently, so they are separate states.

```text
  state A: I have a camera.            my parent is watched for free
  state B: no camera, a child sees me. my parent needs nothing from me, gives nothing
  state C: no camera, nobody sees me.  my parent MUST have a camera
```

A good set of states covers every valid solution, and tells the parent what it may do. [P4](#p4-binary-tree-cameras-leetcode-968-hard) writes the formulas.

## 5. Longest path: arms and bends

An **arm** is a path that starts at a node and only goes down. Every path in a rooted tree has one highest node, its **bend**. At the bend, the path is made of at most two arms from two **different** children.

Do not compare every pair of children. Keep the longest arm so far, and for each new child do this in order.

```text
1. candidate = longest arm so far + arm through the new child
2. best      = max(best, candidate)
3. longest   = max(longest, arm through the new child)
```

Step 3 comes last, so an arm is never joined with itself. The node returns only `longest`, because two arms plus the parent edge would fork.

## 6. Rerooting, drawn step by step

Some problems want an answer for **every** node, as if it were the root. One DFS per node costs O(n^2). **Rerooting** needs only two passes.

Take this question: for each node, what is the sum of distances to all other nodes? (Distance is the number of edges.)

```text
    root at 0                  root moved to 2

        0                            2
      /   \                      /  / \  \
     1     2          ->        3  4   5  0
         / | \                             \
        3  4  5                             1

  1+1+2+2+2 = 8                1+1+1+1+2 = 6
```

**Step 1: pass up.** Root the tree at 0. Children first, compute `size[v]` (nodes in the subtree) and `down[v]` (sum of distances from `v` to the nodes below it). Each node under child `c` is one edge farther from `v` than from `c`, so `down[v] = sum of (down[c] + size[c])`.

| Node | size | down |
|---|---|---|
| 3, 4, 5, 1 | 1 | 0 |
| 2 | 4 | 3 |
| 0 | 6 | (0 + 1) + (3 + 4) = 8 |

**Step 2: the root is finished.** Every node is below the root, so `ans[0] = down[0] = 8`.

**Step 3: move the root across one edge**, from 0 to 2.

```text
   {0, 1}  ----- edge -----  {2, 3, 4, 5}
   2 nodes get 1 farther     4 nodes get 1 closer

   ans[2] = 8 - 4 + 2 = 6
```

**Step 4: pass down.** Do the same for every edge, parents before children, because `ans[parent]` must be ready:

`ans[c] = ans[p] - size[c] + (n - size[c])`

The pattern behind all rerooting: the answer for `c` has a part from **inside** its subtree (pass up) and a part from **the parent's side** (pass down). [P5](#p5-sum-of-distances-in-tree-leetcode-834-hard) is the full code.

### When you cannot subtract

A sum is easy to undo: remove the child's share from the parent's total. A **maximum** cannot be undone. Say you need, for each node, the distance to the farthest node.

- `down[v]` = longest arm below `v`.
- `up[c]` = longest path that starts at `c` and first goes to its parent `p`. After that step it stops, keeps going up (`up[p]`), or turns down into a **sibling** of `c`.

So you need the best arm of `p` that does not use `c`. Keep the **two** longest arms of `p`. If `c` owns the longest, use the second.

```text
          0
          |
          1            edges: 0-1, 1-2, 2-3, 1-4, 4-5
        /   \
       2     4
       |     |
       3     5
```

| Node | down | up of parent | Best sibling arm, from the parent | up | Answer `max(down, up)` |
|---|---|---|---|---|---|
| 0 | 3 | none | none | 0 | 3 |
| 1 | 2 | 0 | none (0) | 1 | 2 |
| 2 and 4 | 1 | 1 | 2, through the other one | 1 + max(1, 2) = 3 | 3 |
| 3 and 5 | 0 | 3 | none (0) | 4 | 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<int> farthestDistances(const vector<vector<int>>& graph) {  // needs at least one node
    int n = graph.size();
    vector<int> order{0}, parent(n, -1);
    for (int i = 0; i < (int)order.size(); i++)
        for (int next : graph[order[i]])
            if (next != parent[order[i]]) {
                parent[next] = order[i];
                order.push_back(next);
            }

    vector<int> first(n, 0), second(n, 0);  // two longest arms below each node, in edges
    for (int i = n - 1; i > 0; i--) {       // pass up: children before parents
        int node = order[i], p = parent[node], arm = first[node] + 1;
        if (arm > first[p]) {
            second[p] = first[p];
            first[p] = arm;
        } else {
            second[p] = max(second[p], arm);
        }
    }

    vector<int> up(n, 0), answer(n, 0);
    for (int node : order) {  // pass down: parents before children
        int p = parent[node];
        if (p != -1) {
            // if two arms tie for longest, second equals first, so this is still right
            int sibling = (first[node] + 1 == first[p]) ? second[p] : first[p];
            up[node] = 1 + max(up[p], sibling);
        }
        answer[node] = max(first[node], up[node]);
    }
    return answer;
}

int main() {
    assert(farthestDistances({{1}, {0, 2, 4}, {1, 3}, {2}, {1, 5}, {4}}) ==
           (vector<int>{3, 2, 3, 4, 3, 4}));
    assert(farthestDistances({{}}) == vector<int>{0});  // one node
    // a star: two arms tie for longest at the center
    assert(farthestDistances({{1, 2, 3}, {0}, {0}, {0}}) == (vector<int>{1, 2, 2, 2}));
    cout << "All tests passed\n";
}
```

## 7. Knapsack on trees

Question: choose **exactly k connected nodes** with the largest total value. Values may be negative.

```text
            0 (-4)              k = 3
           /      \
       1 (2)      2 (5)         best piece: {1, 3, 4} = 2 + 10 + 3 = 15
      /     \
   3 (10)   4 (3)
```

Every connected piece has exactly one highest node. So define:

`best[v][j]` = the largest total of a connected piece of `j` nodes whose highest node is `v`.

Start with only `v`: `best[v][1] = value[v]`. Then **merge** one child at a time, as in a [knapsack](04-zero-one-knapsack.md). If `v` already holds `i` nodes and you take `j` nodes from child `c`:

`merged[i + j] = max of best[v][i] + best[c][j]`, with `i >= 1`, `j >= 0` and `best[c][0] = 0`.

`j = 0` means "take nothing from this child". If `j >= 1`, the child's piece contains `c`, which touches `v`, so the result stays connected.

The trace for `k = 3`, where `x` means not possible yet:

| Step | size 1 | size 2 | size 3 |
|---|---|---|---|
| node 1 alone | 2 | x | x |
| node 1, merge child 3 (sizes `[0, 10]`) | 2 | 2 + 10 = 12 | x |
| node 1, merge child 4 (`[0, 3]`) | 2 | max(12, 2 + 3) = 12 | 12 + 3 = 15 |
| node 0 alone | -4 | x | x |
| node 0, merge child 1 (`[0, 2, 12, 15]`) | -4 | -4 + 2 = -2 | -4 + 12 = 8 |
| node 0, merge child 2 (`[0, 5]`) | -4 | max(-2, -4 + 5) = 1 | max(8, -2 + 5) = 8 |

The answer is the largest `best[v][k]` over **all** nodes `v`, here 15 at node 1, not at the root.

### Why it is not O(n * k^2)

Let `i` stop at the number of nodes merged so far, and `j` at the child's size. The steps of one merge with `j >= 1` then number at most one per **pair** of nodes, one from each side (the `j = 0` steps only copy). A pair is joined only once, at its lowest common ancestor (the lowest node whose subtree holds both). So the total is **O(n^2)**.

If `i` and `j` also stop at `k`, the total is **O(n * k)**. List the nodes in DFS order. The merged part sits just before the child's subtree in that list. A merge pairs only the last k nodes of the first with the first k of the second, so partners are less than 2k places apart. Each node has fewer than 2k such partners after it.

These bounds count **nodes**. With a cost per node and a budget `B`, index the table by cost. The total becomes O(n * B^2).

## 8. Solved problems

### P1. Tree Diameter ([LeetCode 1245](https://leetcode.com/problems/tree-diameter/), Medium, Premium)

**Problem:** A tree with nodes `0` to `n - 1` is given as a list of edges. Return the number of edges on its longest path.

**Example:** `edges = [[0,1],[1,2],[2,3],[1,4],[4,5]]` gives `4`, from the path 3, 2, 1, 4, 5.

**Pattern:** Tree DP

**How to recognize it:** "Longest path" in a tree, between any two nodes. No root is given, and the best path can bend anywhere.

**Brute force:** Run a DFS from every node and keep the farthest distance. O(n^2) time.

**Key idea:** The arms and bends method from [section 5](#5-longest-path-arms-and-bends), with arms measured in edges.

**Dry run:** the tree drawn in [When you cannot subtract](#when-you-cannot-subtract), rooted at 0.

| Child done | Parent | Arm through child | Parent's longest before | Candidate | best | Parent's longest after |
|---|---|---|---|---|---|---|
| 3 | 2 | 1 | 0 | 1 | 1 | 1 |
| 2 | 1 | 2 | 0 | 2 | 2 | 2 |
| 5 | 4 | 1 | 0 | 1 | 2 | 1 |
| 4 | 1 | 2 | 2 | 4 | 4 | 2 |
| 1 | 0 | 3 | 0 | 3 | 4 | 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    int longestArm(const vector<vector<int>>& graph, int node, int parent, int& best) {
        int longest = 0;
        for (int next : graph[node]) {
            if (next == parent) continue;
            int arm = 1 + longestArm(graph, next, node, best);  // 1 for the edge to the child
            best = max(best, longest + arm);  // join before updating, so the arms differ
            longest = max(longest, arm);
        }
        return longest;
    }
public:
    int treeDiameter(vector<vector<int>>& edges) {
        vector<vector<int>> graph(edges.size() + 1);
        for (auto& e : edges) {
            graph[e[0]].push_back(e[1]);
            graph[e[1]].push_back(e[0]);
        }
        int best = 0;
        longestArm(graph, 0, -1, best);
        return best;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> edges{{0, 1}, {1, 2}, {2, 3}, {1, 4}, {4, 5}};
    assert(solution.treeDiameter(edges) == 4);
    vector<vector<int>> none;  // a single node
    assert(solution.treeDiameter(none) == 0);
    vector<vector<int>> star{{0, 1}, {0, 2}, {0, 3}};  // only two arms may be used
    assert(solution.treeDiameter(star) == 2);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each edge is handled once from each end. O(n) space for the lists and the recursion stack.

### P2. House Robber III ([LeetCode 337](https://leetcode.com/problems/house-robber-iii/), Medium)

**Problem:** Each node of a binary tree holds an amount of money (zero or more). Return the largest total you can take without taking both a node and its child.

**Example:** `root = [3,4,5,1,3,null,1]` gives `9`, from the nodes 4 and 5.

```text
        3
      /   \
     4     5
    / \     \
   1   3     1
```

**Pattern:** Tree DP

**How to recognize it:** A tree, a "best total", and a rule between **directly linked** nodes. That is take or skip.

**Brute force:** `rob(node) = max(value + rob(grandchildren), rob(children))` without saving results. The same subtrees are solved again and again, which takes exponential time on a long chain.

**Key idea:** Return both answers at once: `{take, skip}`. Then no subtree is solved twice. Note that "skip" does not force the children to be taken.

**Dry run:**

| Node | take | skip |
|---|---|---|
| leaf 1 (under 4) | 1 | 0 |
| leaf 3 | 3 | 0 |
| 4 | 4 + 0 + 0 = 4 | 1 + 3 = 4 |
| leaf 1 (under 5) | 1 | 0 |
| 5 | 5 + 0 = 5 | 1 |
| 3 (root) | 3 + 4 + 1 = 8 | max(4, 4) + max(5, 1) = 9 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
};

TreeNode* node(int v, TreeNode* l = nullptr, TreeNode* r = nullptr) {  // builds test trees
    static deque<TreeNode> pool;
    pool.push_back({v, l, r});
    return &pool.back();
}

class Solution {
    pair<int, int> solve(TreeNode* root) {  // {best if taken, best if skipped}
        if (!root) return {0, 0};
        auto [leftTake, leftSkip] = solve(root->left);
        auto [rightTake, rightSkip] = solve(root->right);
        int take = root->val + leftSkip + rightSkip;
        int skip = max(leftTake, leftSkip) + max(rightTake, rightSkip);  // each child is free
        return {take, skip};
    }
public:
    int rob(TreeNode* root) {
        auto [take, skip] = solve(root);
        return max(take, skip);
    }
};

int main() {
    Solution s;
    assert(s.rob(node(3, node(4, node(1), node(3)), node(5, nullptr, node(1)))) == 9);
    assert(s.rob(node(3, node(2, nullptr, node(3)), node(3, nullptr, node(1)))) == 7);
    assert(s.rob(node(0)) == 0);
    // a chain 4-1-1-4: taking every second level gives only 5
    assert(s.rob(node(4, node(1, node(1, node(4))))) == 8);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one visit per node. O(h) space for the stack, where h is the height.

### P3. Longest Path With Different Adjacent Characters ([LeetCode 2246](https://leetcode.com/problems/longest-path-with-different-adjacent-characters/), Hard)

**Problem:** A tree rooted at 0 is given by a `parent` array, and node `i` has the letter `s[i]`. Return the number of **nodes** on the longest path where neighbors always have different letters.

**Example:** `parent = [-1,0,0,1,1,2]`, `s = "abacbe"` gives `3`, from the path 0, 1, 3.

```text
          0 a
        /     \
     1 b       2 a
    /   \        \
  3 c    4 b      5 e
```

**Pattern:** Tree DP

**How to recognize it:** "Longest path" in a tree, plus a rule on each **edge** of the path. Use arms, and join only across allowed edges.

**Brute force:** Search from every node, moving only across allowed edges. O(n^2) time, too slow for n = 100,000.

**Key idea:** `arm[v]` = most nodes on a valid downward path from `v`. A child with the same letter as `v` cannot join `v`. Its own paths were already counted when its children were joined to it.

**Dry run:** nodes in reverse breadth-first order. `best` and every `arm` start at 1.

| Child | Parent | Letters differ? | Candidate | best | arm of parent after |
|---|---|---|---|---|---|
| 5 | 2 | yes (e, a) | 1 + 1 = 2 | 2 | 2 |
| 4 | 1 | no (b, b) | none | 2 | 1 |
| 3 | 1 | yes (c, b) | 1 + 1 = 2 | 2 | 2 |
| 2 | 0 | no (a, a) | none | 2 | 1 |
| 1 | 0 | yes (b, a) | 1 + 2 = 3 | 3 | 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int longestPath(vector<int>& parent, string s) {
        int n = parent.size();
        vector<vector<int>> children(n);
        for (int i = 1; i < n; i++) children[parent[i]].push_back(i);

        vector<int> order{0};  // breadth-first: parents before children
        for (int i = 0; i < (int)order.size(); i++)
            for (int child : children[order[i]]) order.push_back(child);

        vector<int> arm(n, 1);
        int best = 1;
        for (int i = n - 1; i > 0; i--) {  // backwards: arm[node] is already final
            int node = order[i], p = parent[node];
            if (s[node] == s[p]) continue;  // this edge cannot be on any path
            best = max(best, arm[p] + arm[node]);
            arm[p] = max(arm[p], arm[node] + 1);
        }
        return best;
    }
};

int main() {
    Solution solution;
    vector<int> parent{-1, 0, 0, 1, 1, 2};
    assert(solution.longestPath(parent, "abacbe") == 3);
    vector<int> single{-1};
    assert(solution.longestPath(single, "z") == 1);
    vector<int> hidden{-1, 0, 1, 1};  // the best path 2-1-3 never touches the root
    assert(solution.longestPath(hidden, "aabc") == 3);
    cout << "All tests passed\n";
}
```

Do not assume `parent[i] < i`. The problem does not promise it, so a plain loop from `n - 1` down to 1 can read an arm too early.

**Complexity:** O(n) time, each node is processed once. O(n) space for the lists.

### P4. Binary Tree Cameras ([LeetCode 968](https://leetcode.com/problems/binary-tree-cameras/), Hard)

**Problem:** A camera on a node watches that node, its parent and its children. Return the fewest cameras that watch every node of a binary tree.

**Example:** `root = [0,0,null,0,0]` gives `1`: put the camera on `b`.

```text
        a
       /
      b
     / \
    c   d
```

**Pattern:** Tree DP

**How to recognize it:** "Minimum number ... to cover all nodes", where one item covers its neighbors. Whether a node is covered depends on both sides, so one number per node is not enough.

**Brute force:** Try every set of nodes. O(2^n * n) time.

**Key idea:** The three states of [section 4](#4-more-than-two-states). In each, everything **below** the node is already watched.

| State of `v` | Formula (children L and R) | Reason |
|---|---|---|
| `camera` | `1 + min of all L states + min of all R states` | The camera watches both children, so they may be in any state |
| `covered` | `min(L.camera + min(R.camera, R.covered), R.camera + min(L.camera, L.covered))` | At least one child has a camera, and neither child may wait |
| `waiting` | `L.covered + R.covered` | No camera here or in a child, so each child is watched from below |

An empty place cannot hold a camera and needs nothing: `{impossible, 0, 0}`. At the root, `waiting` is not allowed, because there is no parent.

**Dry run:** `x` means impossible.

| Node | camera | covered | waiting |
|---|---|---|---|
| c (leaf) | 1 | x | 0 |
| d (leaf) | 1 | x | 0 |
| b | 1 + 0 + 0 = 1 | 1 + 1 = 2 | x |
| a (left b, right empty) | 1 + 1 + 0 = 2 | 1 + 0 = 1 | 2 + 0 = 2 |

The answer is `min(2, 1) = 1`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left, *right;
};

TreeNode* node(TreeNode* l = nullptr, TreeNode* r = nullptr) {  // builds test trees
    static deque<TreeNode> pool;
    pool.push_back({0, l, r});
    return &pool.back();
}

class Solution {
    static const int IMPOSSIBLE = 1000000;  // far more cameras than any tree here needs
    struct State {
        int camera, covered, waiting;
    };

    State solve(TreeNode* root) {
        if (!root) return {IMPOSSIBLE, 0, 0};
        State l = solve(root->left), r = solve(root->right);
        int camera = 1 + min({l.camera, l.covered, l.waiting}) +
                     min({r.camera, r.covered, r.waiting});
        int covered = min(l.camera + min(r.camera, r.covered),
                          r.camera + min(l.camera, l.covered));
        int waiting = l.covered + r.covered;
        return {camera, covered, waiting};
    }
public:
    int minCameraCover(TreeNode* root) {
        State s = solve(root);
        return min(s.camera, s.covered);  // nobody above the root can watch it
    }
};

int main() {
    Solution s;
    assert(s.minCameraCover(node(node(node(), node()))) == 1);
    assert(s.minCameraCover(node()) == 1);  // one node still needs a camera
    assert(s.minCameraCover(node(node(node()))) == 1);        // chain of 3
    assert(s.minCameraCover(node(node(node(node())))) == 2);  // chain of 4
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, constant work per node. O(h) stack space.

**Follow-up:** "Is there a greedy solution?" Yes. Work bottom-up, put a camera on a node only when a child is still unwatched, and check the root last. The DP also handles a different cost per node.

### P5. Sum of Distances in Tree ([LeetCode 834](https://leetcode.com/problems/sum-of-distances-in-tree/), Hard)

**Problem:** For every node of a tree with `n` nodes, return the sum of its distances to all other nodes.

**Example:** `n = 6`, `edges = [[0,1],[0,2],[2,3],[2,4],[2,5]]` gives `[8,12,6,10,10,10]`.

**Pattern:** Rerooting DP

**How to recognize it:** The output has one answer **per node**, and each answer looks at the whole tree. Solving each root alone repeats almost all the work.

**Brute force:** A DFS from every node. O(n^2) time, too slow for n = 30,000.

**Key idea:** [Section 6](#6-rerooting-drawn-step-by-step). Compute `size` and the root's answer going up. Then derive each child's answer from its parent's.

**Dry run:** the pass down. The pass up is the first table in section 6.

| Node c | Parent p | ans[p] | size[c] | ans[c] = ans[p] - size[c] + (6 - size[c]) |
|---|---|---|---|---|
| 1 | 0 | 8 | 1 | 8 - 1 + 5 = 12 |
| 2 | 0 | 8 | 4 | 8 - 4 + 2 = 6 |
| 3, 4, 5 | 2 | 6 | 1 | 6 - 1 + 5 = 10 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> sumOfDistancesInTree(int n, vector<vector<int>>& edges) {
        vector<vector<int>> graph(n);
        for (auto& e : edges) {
            graph[e[0]].push_back(e[1]);
            graph[e[1]].push_back(e[0]);
        }
        vector<int> order{0}, parent(n, -1);
        for (int i = 0; i < (int)order.size(); i++)
            for (int next : graph[order[i]])
                if (next != parent[order[i]]) {
                    parent[next] = order[i];
                    order.push_back(next);
                }

        vector<int> size(n, 1), answer(n, 0);  // answer holds "down" during the pass up
        for (int i = n - 1; i > 0; i--) {
            int node = order[i], p = parent[node];
            size[p] += size[node];
            answer[p] += answer[node] + size[node];
        }
        for (int i = 1; i < n; i++) {  // parents first, so answer[parent] is already final
            int node = order[i];
            answer[node] = answer[parent[node]] - size[node] + (n - size[node]);
        }
        return answer;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> edges{{0, 1}, {0, 2}, {2, 3}, {2, 4}, {2, 5}};
    assert(solution.sumOfDistancesInTree(6, edges) == (vector<int>{8, 12, 6, 10, 10, 10}));
    vector<vector<int>> none;
    assert(solution.sumOfDistancesInTree(1, none) == vector<int>{0});
    vector<vector<int>> path{{3, 2}, {1, 0}, {2, 1}};  // edges in any order and direction
    assert(solution.sumOfDistancesInTree(4, path) == (vector<int>{6, 4, 4, 6}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time for the three linear passes. O(n) space.

**Edge cases:** one node. With n = 30,000 the largest sum is about 450 million, so `int` is enough.

### P6. Difference Between Maximum and Minimum Price Sum ([LeetCode 2538](https://leetcode.com/problems/difference-between-maximum-and-minimum-price-sum/), Hard)

**Problem:** Each node of a tree has a positive price. For a chosen root, the cost is the largest minus the smallest price sum over all paths that start at the root. Return the largest cost over all roots.

**Example:** `n = 6`, `edges = [[0,1],[1,2],[1,3],[3,4],[3,5]]`, `price = [9,8,7,6,10,5]` gives `24`: root 2, path 2, 1, 3, 4 has sum 31, and 31 - 7 = 24.

```text
        0 (9)
          |
        1 (8)
       /     \
   2 (7)     3 (6)
            /     \
        4 (10)    5 (5)
```

**Pattern:** Tree DP

**How to recognize it:** "Over all root choices" suggests rerooting. First simplify. Prices are positive, so the smallest path from the root is the root alone. So a cost is **a path minus the price of one end** (the root). For any path, rooting at the dropped end costs at least that much. Now it is just a longest path problem.

**Brute force:** From every root, search for the largest path sum. O(n^2) time.

**Key idea:** At a bend, exactly one of the two arms drops its far end. So keep two arms per node: `full` (every price counted) and `cut` (the far end not counted). Join `full` of one side with `cut` of the other, both ways.

**Dry run:** reverse breadth-first order. At the start `full = price` and `cut = 0`.

| Child (full, cut) | Parent (full, cut) before | full(p) + cut(c) | cut(p) + full(c) | best | Parent after |
|---|---|---|---|---|---|
| 5 (5, 0) | 3 (6, 0) | 6 | 5 | 6 | (11, 6) |
| 4 (10, 0) | 3 (11, 6) | 11 | 16 | 16 | (16, 6) |
| 3 (16, 6) | 1 (8, 0) | 14 | 16 | 16 | (24, 14) |
| 2 (7, 0) | 1 (24, 14) | 24 | 21 | 24 | (24, 14) |
| 1 (24, 14) | 0 (9, 0) | 23 | 24 | 24 | (33, 23) |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    long long maxOutput(int n, vector<vector<int>>& edges, vector<int>& price) {
        vector<vector<int>> graph(n);
        for (auto& e : edges) {
            graph[e[0]].push_back(e[1]);
            graph[e[1]].push_back(e[0]);
        }
        vector<int> order{0}, parent(n, -1);
        for (int i = 0; i < (int)order.size(); i++)
            for (int next : graph[order[i]])
                if (next != parent[order[i]]) {
                    parent[next] = order[i];
                    order.push_back(next);
                }

        vector<long long> full(price.begin(), price.end()), cut(n, 0);
        long long best = 0;
        for (int i = n - 1; i > 0; i--) {
            int node = order[i], p = parent[node];
            best = max({best, full[p] + cut[node], cut[p] + full[node]});
            full[p] = max(full[p], full[node] + price[p]);
            cut[p] = max(cut[p], cut[node] + price[p]);
        }
        return best;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> edges{{0, 1}, {1, 2}, {1, 3}, {3, 4}, {3, 5}};
    vector<int> price{9, 8, 7, 6, 10, 5};
    assert(solution.maxOutput(6, edges, price) == 24);
    vector<vector<int>> none;
    vector<int> one{5};
    assert(solution.maxOutput(1, none, one) == 0);
    vector<vector<int>> pairEdge{{0, 1}};
    vector<int> uneven{1, 100};  // drop the cheap end, keep the expensive one
    assert(solution.maxOutput(2, pairEdge, uneven) == 100);
    vector<vector<int>> chain;
    for (int i = 1; i < 100000; i++) chain.push_back({i - 1, i});
    vector<int> big(100000, 100000);
    assert(solution.maxOutput(100000, chain, big) == 9999900000LL);  // needs long long
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, constant work per edge. O(n) space.

### P7. Tree knapsack: pick k connected nodes for the maximum value (Classic, Advanced)

**Problem:** Given a tree with a value on each node (negative allowed) and `k` with `1 <= k <= n`, return the largest total value of exactly `k` connected nodes.

**Example:** the tree of [section 7](#7-knapsack-on-trees) with `k = 3` gives `15`.

**Pattern:** Tree DP, 0/1 knapsack

**How to recognize it:** A fixed count or budget ("exactly k nodes", "cost at most B") together with a tree rule ("connected", or "to take a node you must take its parent").

**Brute force:** Check each of the C(n, k) sets of k nodes for connection. O(n * C(n, k)) time.

**Key idea:** `best[v][j]` for pieces whose highest node is `v`. Merge the children one by one into a **new** table, so that no child is used twice.

**Dry run:** the table in section 7. Node 1 ends with `[0, 2, 12, 15]` and the root with `[0, -4, 1, 8]`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// table[j] = best total of j connected nodes whose highest node is `node`. table[0] = 0.
vector<long long> solve(const vector<vector<int>>& graph, const vector<int>& value,
                        int node, int parent, int k, long long& best) {
    vector<long long> table{0, value[node]};
    for (int child : graph[node]) {
        if (child == parent) continue;
        vector<long long> sub = solve(graph, value, child, node, k, best);
        int have = table.size() - 1, extra = sub.size() - 1;
        vector<long long> merged(min(have + extra, k) + 1, LLONG_MIN);
        merged[0] = 0;
        for (int i = 1; i <= have; i++)  // i starts at 1: this node is always in the piece
            for (int j = 0; j <= extra && i + j <= k; j++)
                merged[i + j] = max(merged[i + j], table[i] + sub[j]);
        table = merged;
    }
    if ((int)table.size() > k) best = max(best, table[k]);
    return table;
}

long long bestConnected(const vector<int>& value, const vector<pair<int, int>>& edges, int k) {
    vector<vector<int>> graph(value.size());
    for (auto [a, b] : edges) {
        graph[a].push_back(b);
        graph[b].push_back(a);
    }
    long long best = LLONG_MIN;
    solve(graph, value, 0, -1, k, best);
    return best;
}

int main() {
    vector<int> value{-4, 2, 5, 10, 3};
    vector<pair<int, int>> edges{{0, 1}, {0, 2}, {1, 3}, {1, 4}};
    assert(bestConnected(value, edges, 3) == 15);
    assert(bestConnected(value, edges, 1) == 10);
    assert(bestConnected(value, edges, 5) == 16);  // the whole tree
    assert(bestConnected({-5, -2, -9}, {{0, 1}, {1, 2}}, 2) == -7);  // all negative
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * k) time, by the pair argument in section 7. O(n) space: the tables waiting on the recursion path cover different nodes.

**Follow-up:** "The piece must contain the root, as with course prerequisites." Return only the root's `table[k]`.

## Common pitfalls

1. **Walking back to the parent.** `for (int next : graph[node]) dfs(next);` bounces between two nodes forever. Fix: skip `next == parent`.
2. **Solving the same subtree again.** `rob(root->left) + rob(root->left->left) + ...` takes exponential time on a chain. Fix: return all states from one call.
3. **Skipping a blocked subtree.** In P3, a child with the same letter cannot join its parent, but its subtree may hold the best path. Fix: skip only the join.
4. **Updating the arm before joining.** If `longest = max(longest, arm)` runs first, `longest + arm` can use one child twice. Fix: candidate, best, then update.
5. **Allowing the "waiting" state at the root.** `min` over all three camera states can leave the root unwatched. Fix: use only `camera` and `covered`.
6. **Subtracting from a maximum in rerooting.** The parent's longest arm may go through the child itself. Fix: keep the two longest arms.
7. **Merging a child into the same table.** `table[i + j] = max(..., table[i] + sub[j])` while increasing `i` can take the same child twice. Fix: write into a new `merged` table.
8. **Path sums in `int`.** 100,000 nodes with price 100,000 give sums near 10 billion. Fix: use `long long`.

## Practice list

- [ ] [Minimum Time to Collect All Apples in a Tree](https://leetcode.com/problems/minimum-time-to-collect-all-apples-in-a-tree/) (LeetCode 1443, Medium): pay for an edge only if the subtree below it needs a visit.
- [ ] [Maximum Score After Applying Operations on a Tree](https://leetcode.com/problems/maximum-score-after-applying-operations-on-a-tree/) (LeetCode 2925, Medium): find the cheapest set of values to keep on every root-to-leaf path.
- [ ] [Minimum Height Trees](https://leetcode.com/problems/minimum-height-trees/) (LeetCode 310, Medium): reroot with the two longest arms, or peel leaves.
- [ ] [Minimum Edge Reversals So Every Node Is Reachable](https://leetcode.com/problems/minimum-edge-reversals-so-every-node-is-reachable/) (LeetCode 2858, Hard): crossing one edge changes the answer by plus or minus 1.
- [ ] [Count Number of Possible Root Nodes](https://leetcode.com/problems/count-number-of-possible-root-nodes/) (LeetCode 2581, Hard): moving the root changes the truth of at most two guesses.
- [ ] [Maximize Sum of Weights after Edge Removals](https://leetcode.com/problems/maximize-sum-of-weights-after-edge-removals/) (LeetCode 3367, Hard): two states per node, then pick the best child gains by sorting.
- [ ] [Time Taken to Mark All Nodes](https://leetcode.com/problems/time-taken-to-mark-all-nodes/) (LeetCode 3241, Hard): rerooting for a maximum.
- [ ] [Maximum Profit from Trading Stocks with Discounts](https://leetcode.com/problems/maximum-profit-from-trading-stocks-with-discounts/) (LeetCode 3562, Hard): tree knapsack over the budget, with a state for "did the boss buy?".

## Interview questions

<details>
<summary><strong>Q1. How do you find the states for a new tree DP problem?</strong></summary>

I ask what the parent must know about a child to make its own decision. Each different situation becomes a state. Then I check that every valid solution fits one state.

</details>

<details>
<summary><strong>Q2. There is a loop over children inside the DFS. Why is it still O(n)?</strong></summary>

The loop at a node runs once per neighbor. Each edge is seen twice, once from each end. So all the loops together run about 2n times, with constant work each time.

</details>

<details>
<summary><strong>Q3. When do you need rerooting, and what does it cost?</strong></summary>

I need it when every node wants an answer that looks at the whole tree. One pass up collects the subtree part, and one pass down adds the parent's side. With sums, or with the two best arms for a maximum, it is O(n).

</details>

<details>
<summary><strong>Q4. The tree can be a chain of a million nodes. What changes?</strong></summary>

A recursive DFS could overflow the call stack. I build a breadth-first order with a parent array and process it backwards. The formulas stay the same.

</details>
