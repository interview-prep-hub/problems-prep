# LCA and Binary Lifting

> **Level:** Advanced · **Priority:** T2 · **Time:** 180 min · **Read first:** [Tree DFS problems](../07-trees/03-tree-dfs-problems.md), [Sparse table and range minimum queries](04-sparse-table-and-rmq.md) · **Next:** [Heavy-light and centroid decomposition](10-heavy-light-and-centroid-decomposition.md)

This chapter answers many questions about one tree quickly, mainly with a table of jumps whose lengths are powers of two.

## Quick revision

- **LCA** (lowest common ancestor): the deepest node that is an ancestor of both `u` and `v`. A node counts as its own ancestor.
- **Jump table:** `up[j][v] = up[j-1][ up[j-1][v] ]` is the node `2^j` steps above `v`. Build one whole level at a time.
- **k-th ancestor:** jump with `up[j]` for every 1 bit `j` of `k`.
- **Finding the LCA:** level the depths. If the nodes are equal, stop. Else, from large jumps to small, jump both when they land on **different** nodes. Answer: the parent.
- **Distance in edges:** `depth[u] + depth[v] - 2 * depth[l]`, where `l` is the LCA.
- **Entry times:** in DFS preorder, the subtree of `v` is the range `[tin[v], tin[v] + size[v])`.
- **O(1) LCA:** in the full DFS walk, take the shallowest node between the first visits of `u` and `v`, with a sparse table.
- **Path sum:** with `S[v]` = sum from the root to `v`: `S[u] + S[v] - 2*S[l]`, plus `val[l]` for node values.
- **Diameter** (longest path): BFS to a farthest node `a`, then BFS from `a`. Its middle holds the **centers**.
- **Functional graph** (one out-edge per node): the same table answers "where after k steps?"
- Lifting: O(n log n) setup and memory, O(log n) for each query.

## How to recognize it

If all four answers below are yes, you need a tool from this chapter.

1. Is the input a tree, or does every node point to exactly one next node?
2. Is walking again for every question, node or step too slow?
3. Is each question about an ancestor, a path, a subtree, a distance, or "k steps from here"?
4. Does the **shape** stay the same during the questions?

| Words or shapes in the problem | What they tell you |
|---|---|
| "k-th ancestor", "lowest common ancestor", many queries | Jump table |
| "distance between u and v" in a tree, many queries | Depths plus LCA |
| "sum, count or XOR on the path from u to v", fixed values | Prefix values from the root, plus LCA |
| "largest edge on the path from u to v" | Jump table that also stores the maximum of each jump |
| "is u inside the subtree of v?" asked many times | Entry times and subtree sizes |
| "change a node value, ask for the sum of a subtree" | Flat array in entry order, plus a [Fenwick tree](03-fenwick-tree.md) |
| "remove an edge, then look at both parts" | One part is a subtree |
| "longest path in the tree", "two nodes farthest apart" | Diameter |
| "root with minimum height", "minimize the largest distance" | Centers |
| one next index for each index, `k` up to `10^10` | Binary lifting on a functional graph |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| One LCA question on a binary tree | [Tree DFS](../07-trees/03-tree-dfs-problems.md) | One O(n) recursion is enough. |
| LCA in a binary **search** tree | [BST walk](../07-trees/06-bst-from-zero.md) | Compare values while going down. |
| Path maximum while values change | [Heavy-light decomposition](10-heavy-light-and-centroid-decomposition.md) | A table of jump maximums goes out of date. |
| "count all paths of length k" | [Centroid decomposition](10-heavy-light-and-centroid-decomposition.md) | It asks about all pairs. |
| "for **every** node, the total distance to all others" | [Rerooting DP](../09-dynamic-programming/11-tree-dp.md) | One DFS can move the root edge by edge. |
| Shortest paths in a graph with cycles | [BFS](../08-graphs/04-bfs-shortest-path-patterns.md) or [Dijkstra](../08-graphs/08-dijkstra.md) | With many paths, there is no LCA. |
| Only "where does this chain start to repeat?" | [Fast and slow pointers](../05-core-patterns/03-fast-and-slow-pointers.md) | It needs no table. |

## 1. The idea in plain English

In a family tree with 100,000 generations, climbing one parent at a time is slow. If everybody knows their 1st, 2nd, 4th, 8th ancestor and so on, you can climb in a few big jumps. That is **binary lifting**.

Most examples use this tree:

```text
          0              depth 0
        /   \
       1     2           depth 1
      / \     \
     3   4     5         depth 2
     |
     6                   depth 3
     |
     7                   depth 4
```

- The **root** is the top node. The **depth** of a node is its number of edges from the root.
- An **ancestor** of `v` is any node on the path from `v` to the root, including `v`.
- The **subtree** of `v` is `v` and everything below it.
- `LCA(7, 4) = 1`, `LCA(7, 5) = 0`, `LCA(7, 3) = 3`.

The only path from `u` to `v` without repeats goes up to the LCA, then down.

## 2. Ways to find the LCA

Here `n` is the number of nodes and `h` is the height (the largest depth).

| Method | Setup | One query | Use it when |
|---|---|---|---|
| [Recursion on a binary tree](../07-trees/03-tree-dfs-problems.md) | none | O(n) | One query |
| Climb parent by parent, deeper node first | O(n) | O(h) | The tree is short |
| Binary lifting | O(n log n) | O(log n) | The default |
| Euler tour plus sparse table | O(n log n) | O(1) | Very many LCA queries |
| Tarjan's offline method: one DFS plus [union-find](../08-graphs/07-union-find.md) with both speed-ups | O(n) | almost O(1) amortized | All queries are known in advance |

## 3. Jump tables and the k-th ancestor

Row `j` of the table stores the ancestor `2^j` steps up. A dash means "above the root".

```text
node           0  1  2  3  4  5  6  7
up[0] (1 up)   -  0  0  1  1  2  3  6
up[1] (2 up)   -  -  -  0  0  0  1  3
up[2] (4 up)   -  -  -  -  -  -  -  0
```

A jump of 4 is two jumps of 2: `up[1][7] = 3`, then `up[1][3] = 0`, so `up[2][7] = 0`. The rule:

`up[j][v] = up[j-1][ up[j-1][v] ]`

**k-th ancestor:** jump once per 1 bit of `k`. For `k = 3 = 1 + 2` from node 7: jump 1 to node 6, then 2 to node 1. The order does not matter.

For "above the root", store `-1` (never use it as an index), or let the root be its own parent and reject `k > depth[v]`.

## 4. LCA with binary lifting

1. Let `u` be the deeper node. Jump it up by `depth[u] - depth[v]`.
2. If now `u == v`, that node is the answer.
3. For `j` from the largest level down to 0: if `up[j][u] != up[j][v]`, jump **both**.
4. The answer is the parent of `u`.

**Why jump only when the targets differ?** Equal targets are a common ancestor, maybe not the lowest. Different targets mean the LCA is higher, so the jump is safe.

**More general:** if a test passes from `v` up to some ancestor and fails above it, jump from large `j` to small whenever the target passes. You end on the highest passing node.

## 5. Euler tours: turning a tree into an array

An **Euler tour** here means listing nodes in the order a DFS walks through them. **Entry order** (preorder) lists each node once, for subtree questions. The **full walk** lists a node again after each child, for LCA ([P4](#p4-lca-with-euler-tour-and-sparse-table-classic-hard)).

### Subtree queries with a flat array

```text
position    0  1  2  3  4  5  6  7
node        0  1  3  6  7  4  2  5      (entry order)
subtree of 1:  [-------------]          tin[1] = 1, size[1] = 5
subtree of 2:                  [----]   tin[2] = 6, size[2] = 2
```

The **entry time** `tin[v]` is the position of `v` in this list, and `size[v]` counts the nodes in its subtree. A DFS finishes a whole subtree before it leaves it, so a subtree has no gaps. `u` is an ancestor of `v` exactly when `tin[u] <= tin[v] < tin[u] + size[u]`.

For "change a node, ask a subtree sum", put a Fenwick tree (O(log n) update and range sum) on this array. Nodes 0 to 7 hold `5, 3, 8, 1, 4, 2, 7, 6`.

| Operation | Positions used | Flat array after it | Result |
|---|---|---|---|
| build | all | `5 3 1 7 6 4 8 2` | |
| `subtreeSum(1)` | 1 to 5 | unchanged | 3+1+7+6+4 = 21 |
| `add(6, 10)` | 3 | `5 3 1 17 6 4 8 2` | |
| `subtreeSum(3)` | 2 to 4 | unchanged | 1+17+6 = 24 |
| `subtreeSum(2)` | 6 to 7 | unchanged | 8+2 = 10 |
| `subtreeSum(0)` | 0 to 7 | unchanged | 46 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int main() {
    vector<vector<int>> children{{1, 2}, {3, 4}, {5}, {6}, {}, {}, {7}, {}};
    vector<int> values{5, 3, 8, 1, 4, 2, 7, 6}, tin(8), tout(8);
    int timer = 0;
    function<void(int)> number = [&](int v) {
        tin[v] = timer++;
        for (int child : children[v]) number(child);
        tout[v] = timer;  // the subtree of v is the positions [tin[v], tout[v])
    };
    number(0);

    vector<long long> fenwick(9, 0);  // over positions 1..8 of the flat array
    auto add = [&](int v, long long delta) {
        for (int i = tin[v] + 1; i <= 8; i += i & -i) fenwick[i] += delta;
    };
    auto prefix = [&](int i) {
        long long total = 0;
        for (; i > 0; i -= i & -i) total += fenwick[i];
        return total;
    };
    auto subtreeSum = [&](int v) { return prefix(tout[v]) - prefix(tin[v]); };

    for (int v = 0; v < 8; v++) add(v, values[v]);
    assert(subtreeSum(1) == 21);
    add(6, 10);
    assert(subtreeSum(3) == 24);
    assert(subtreeSum(2) == 10);
    assert(subtreeSum(0) == 46);
    cout << "All tests passed\n";
}
```

Numbering is O(n). `add` and `subtreeSum` are O(log n). Space is O(n).

## 6. Path queries with prefix values from the root

This is the [prefix sum](../05-core-patterns/06-prefix-sums.md) idea on a tree. Let `S[v]` be the sum of the node values from the root down to `v`. With the values above, `S = 5, 8, 13, 9, 12, 15, 16, 22`.

The path `7, 6, 3, 1, 4` has sum 21, and `l = 1`. `S[7] + S[4]` counts the part from the root to `l` twice. Remove both copies, then add `val[l]` back: 22 + 12 - 16 + 3 = 21.

| Quantity | Values on nodes | Values on edges |
|---|---|---|
| path sum | `S[u] + S[v] - 2*S[l] + val[l]` | `S[u] + S[v] - 2*S[l]` |
| path XOR | `X[u] ^ X[v] ^ val[l]` | `X[u] ^ X[v]`, no LCA needed |

**Max and min cannot be subtracted.** Let `best[j][v]` be the largest edge weight on the `2^j` edges above `v`. So `best[0][v]` is the edge to the parent, and `best[j][v] = max(best[j-1][v], best[j-1][ up[j-1][v] ])`. While finding the LCA, take the maximum over every jump, including the final step of both nodes up to the LCA.

## 7. Diameter, centers and distances

- **Distance:** `depth[u] + depth[v] - 2 * depth[l]`. With edge weights, use distances from the root.
- **Eccentricity** of a node: the distance to its farthest node.
- **Diameter:** the longest path.
- **Centers:** the nodes with the smallest eccentricity. That value is the **radius**.

In the example tree, the path `7-6-3-1-0-2-5` is a diameter with 6 edges. Its middle node, 1, is the only center, and the radius is 3.

| Fact about a tree with unit edges | Consequence |
|---|---|
| The centers are the middle of any diameter | Even length: 1 center. Odd: 2. Radius = half, rounded up |
| With diameter ends `a` and `b`, the eccentricity of `v` is `max(dist(v, a), dist(v, b))` | Three BFS runs give every eccentricity |

## 8. Binary lifting on a functional graph

A **functional graph** is a graph where every node has exactly one out-edge, to `next[v]`. Every walk ends up in a cycle.

```text
next = [1, 2, 3, 1, 0]   4 -> 0 -> 1 -> 2
                                   ^    |
                                   +- 3-+

node              0  1  2  3  4
jump[0] (1 step)  1  2  3  1  0
jump[1] (2 steps) 2  3  1  2  1
jump[2] (4 steps) 1  2  3  1  3
```

Where is a walker from node 4 after 6 steps? `6 = 2 + 4`: `jump[1][4] = 1`, then `jump[2][1] = 2`.

There is no root, so no special case. The levels must reach the highest bit of `k`, even if `k` is far larger than `n`.

## 9. Solved problems

### P1. Tree diameter with two BFS runs (Classic, Medium)

**Problem:** Given a tree with `n >= 1` nodes as an edge list, find one longest path and the center or centers.

**Example:** The example tree gives the path `7-6-3-1-0-2-5` and the center `1`.

**Pattern:** Tree BFS

**How to recognize it:** "Longest path" or "farthest pair" on a tree.

**Brute force:** A BFS from every node. O(n^2) time.

**Key idea:** From any start `s`, a farthest node `a` is an end of some diameter. So a second BFS from `a` finds the other end.

Why: let `x-y` be a diameter, `m` its node closest to `s`, and `t` its node closest to `a`.

- If `t != m`, say `t` lies toward `y`. `a` is as far from `s` as `y` or farther, so also from `t`. So `x-a` is not shorter than `x-y`.
- If `t == m`: `dist(s, m) + dist(m, a) >= dist(s, a) >= dist(s, y) = dist(s, m) + dist(m, y)`. So again `x-a` is not shorter.

**Dry run:**

| Run | Start | Distances to nodes 0 to 7 | Farthest |
|---|---|---|---|
| 1 | 0 | 0, 1, 1, 2, 2, 2, 3, 4 | node 7 |
| 2 | 7 | 4, 3, 5, 2, 4, 6, 1, 0 | node 5, distance 6 |

The BFS parents from 5 back to 7 give `5, 2, 0, 1, 3, 6, 7`. The middle entry is node 1.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Fills parent[] and returns the nodes in BFS order.
vector<int> bfsOrder(const vector<vector<int>>& adj, int start, vector<int>& parent) {
    parent.assign(adj.size(), -1);
    vector<int> order{start};
    for (int i = 0; i < (int)order.size(); i++) {
        int u = order[i];
        for (int v : adj[u]) {
            if (v == parent[u]) continue;
            parent[v] = u;
            order.push_back(v);
        }
    }
    return order;
}

vector<int> longestPath(int n, const vector<pair<int, int>>& edges) {
    vector<vector<int>> adj(n);
    for (auto [u, v] : edges) adj[u].push_back(v), adj[v].push_back(u);
    vector<int> parent, path;
    int a = bfsOrder(adj, 0, parent).back();  // last in BFS order: farthest
    int b = bfsOrder(adj, a, parent).back();
    for (int v = b; v != -1; v = parent[v]) path.push_back(v);
    return path;
}

vector<int> centers(const vector<int>& path) {
    int length = (int)path.size() - 1;
    if (length % 2 == 0) return {path[length / 2]};
    return {path[length / 2], path[length / 2 + 1]};
}

int main() {
    vector<int> path = longestPath(8, {{0, 1}, {0, 2}, {1, 3}, {1, 4}, {2, 5}, {3, 6}, {6, 7}});
    assert(path == vector<int>({5, 2, 0, 1, 3, 6, 7}));
    assert(centers(path) == vector<int>{1});

    assert(longestPath(1, {}) == vector<int>{0});  // one node

    // two centers on the line 2-0-1-3
    assert(centers(longestPath(4, {{2, 0}, {0, 1}, {1, 3}})) == vector<int>({0, 1}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time and space, because each BFS visits every node and edge once.

### P2. Kth Ancestor of a Tree Node ([LeetCode 1483](https://leetcode.com/problems/kth-ancestor-of-a-tree-node/), Hard)

**Problem:** A tree with root 0 is given as a parent array. Answer many queries: the `k`-th ancestor of `node`, or `-1`. Here `1 <= k <= n <= 50,000`.

**Example:** `parent = [-1,0,0,1,1,2,2]`: `(3,1)` gives `1`, `(5,2)` gives `0`, `(6,3)` gives `-1`.

**Pattern:** Binary lifting

**How to recognize it:** "k-th ancestor" with many queries.

**Brute force:** Follow `parent` k times. Up to about 2.5 billion steps in total on a chain.

**Key idea:** Precompute jumps of length 1, 2, 4, ... and build any `k` from its bits.

**Dry run:** `up[0] = [-1,0,0,1,1,2,2]` and `up[1] = [-1,-1,-1,0,0,0,0]`.

| Query | k in binary | Jumps | Answer |
|---|---|---|---|
| (3, 1) | 01 | `up[0][3] = 1` | 1 |
| (5, 2) | 10 | `up[1][5] = 0` | 0 |
| (6, 3) | 11 | `up[0][6] = 2`, `up[1][2] = -1` | -1 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class TreeAncestor {
    static const int LEVELS = 16;  // 2^16 = 65536 is more than the largest k
    vector<vector<int>> up;

public:
    TreeAncestor(int n, vector<int>& parent) : up(LEVELS, vector<int>(n, -1)) {
        up[0] = parent;
        // Finish a whole level first: parent[i] may be larger than i.
        for (int j = 1; j < LEVELS; j++)
            for (int v = 0; v < n; v++)
                if (int middle = up[j - 1][v]; middle != -1) up[j][v] = up[j - 1][middle];
    }

    int getKthAncestor(int node, int k) {
        for (int j = 0; j < LEVELS && node != -1; j++)
            if (k >> j & 1) node = up[j][node];
        return node;
    }
};

int main() {
    vector<int> parent{-1, 0, 0, 1, 1, 2, 2};
    TreeAncestor tree(7, parent);
    assert(tree.getKthAncestor(3, 1) == 1);
    assert(tree.getKthAncestor(5, 2) == 0);
    assert(tree.getKthAncestor(6, 3) == -1);

    vector<int> alone{-1}, shuffled{-1, 2, 0};  // in shuffled, node 1 hangs below node 2
    assert(TreeAncestor(1, alone).getKthAncestor(0, 1) == -1);
    assert(TreeAncestor(3, shuffled).getKthAncestor(1, 2) == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time and space to build: log n rows of n entries. O(log n) for each query, one jump per bit.

### P3. LCA with binary lifting (Classic, Medium)

**Problem:** For a tree with `n >= 1` nodes, answer LCA, distance, k-th ancestor, "is u above v" and the k-th node on a path.

**Example:** In the example tree, `lca(7, 5) = 0` and `distance(7, 5) = 6`.

**Pattern:** Binary lifting, Lowest common ancestor

**How to recognize it:** Many questions about pairs of nodes in one fixed tree.

**Brute force:** Climb parent by parent. O(n) for each query.

**Key idea:** The path climbs `a` edges from `u` to the LCA, then descends `b` edges to `v`. Its node number `k > a` is the `(a + b - k)`-th ancestor of `v`.

**Dry run:** the table of section 3, with 0 for each dash.

| Operation | Work | Result |
|---|---|---|
| `lca(7, 4)` | lift 7 by 2 to node 3. No targets differ, so take the parent of 3 | 1 |
| `lca(7, 5)` | lift 7 to 3. Levels 2 and 1: equal targets. Level 0: jump to (1, 2). Take the parent | 0 |
| `kthOnPath(7, 5, 2)` | `a = 4`, so go 2 up from 7 | 3 |
| `kthOnPath(7, 5, 5)` | past the LCA: go 6 - 5 = 1 up from 5 | 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class TreeLifting {
    int levels = 1;
    vector<vector<int>> up;  // up[j][v] is 2^j steps above v; the root stays at the root
    vector<int> depth;

public:
    TreeLifting(int n, const vector<pair<int, int>>& edges, int root = 0) : depth(n, 0) {
        while ((1 << levels) < n) levels++;
        up.assign(levels, vector<int>(n, root));
        vector<vector<int>> adj(n);
        for (auto [u, v] : edges) adj[u].push_back(v), adj[v].push_back(u);
        vector<int> order{root};
        for (int i = 0; i < (int)order.size(); i++) {
            int u = order[i];
            for (int v : adj[u]) {
                if (v == up[0][u]) continue;
                up[0][v] = u;
                depth[v] = depth[u] + 1;
                order.push_back(v);
            }
        }
        for (int j = 1; j < levels; j++)
            for (int v = 0; v < n; v++) up[j][v] = up[j - 1][up[j - 1][v]];
    }

    int kthAncestor(int v, int k) const {  // k >= 0
        if (k > depth[v]) return -1;
        for (int j = 0; j < levels; j++)
            if (k >> j & 1) v = up[j][v];
        return v;
    }

    int lca(int u, int v) const {
        if (depth[u] < depth[v]) swap(u, v);
        u = kthAncestor(u, depth[u] - depth[v]);
        if (u == v) return u;
        for (int j = levels - 1; j >= 0; j--)
            if (up[j][u] != up[j][v]) u = up[j][u], v = up[j][v];
        return up[0][u];
    }

    int distance(int u, int v) const { return depth[u] + depth[v] - 2 * depth[lca(u, v)]; }
    bool isAncestor(int u, int v) const { return lca(u, v) == u; }

    int kthOnPath(int u, int v, int k) const {  // k = 0 is u itself
        int top = lca(u, v);
        int a = depth[u] - depth[top], b = depth[v] - depth[top];
        if (k < 0 || k > a + b) return -1;
        return k <= a ? kthAncestor(u, k) : kthAncestor(v, a + b - k);
    }
};

int main() {
    TreeLifting tree(8, {{0, 1}, {0, 2}, {1, 3}, {1, 4}, {2, 5}, {3, 6}, {6, 7}});
    assert(tree.kthAncestor(7, 3) == 1 && tree.kthAncestor(7, 5) == -1);
    assert(tree.lca(7, 4) == 1 && tree.lca(7, 5) == 0);
    assert(tree.isAncestor(3, 7) && !tree.isAncestor(4, 7));
    assert(tree.distance(7, 5) == 6);
    assert(tree.kthOnPath(7, 5, 2) == 3 && tree.kthOnPath(7, 5, 5) == 2);

    assert(TreeLifting(1, {}).lca(0, 0) == 0);

    mt19937 rng(7);  // random trees
    for (int round = 0; round < 200; round++) {
        int n = 1 + rng() % 25;
        vector<int> parent(n, -1);
        vector<pair<int, int>> edges;
        for (int v = 1; v < n; v++) {
            parent[v] = round % 2 ? v - 1 : rng() % v;  // odd rounds: a chain
            edges.push_back({v, parent[v]});
        }
        TreeLifting fast(n, edges);
        int u = rng() % n, v = rng() % n;
        vector<int> path, tail;
        int a = u, b = v;
        while (a != b)  // parents have smaller numbers, so move the larger one up
            if (a > b) path.push_back(a), a = parent[a];
            else tail.push_back(b), b = parent[b];
        path.push_back(a);  // the LCA
        path.insert(path.end(), tail.rbegin(), tail.rend());  // now the path from u to v
        assert(fast.lca(u, v) == a && fast.distance(u, v) == (int)path.size() - 1);
        for (int k = 0; k < (int)path.size(); k++) assert(fast.kthOnPath(u, v, k) == path[k]);
        assert(fast.kthOnPath(u, v, path.size()) == -1);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time and space to build. O(log n) for each operation.

### P4. LCA with Euler tour and sparse table (Classic, Hard)

**Problem:** On a fixed tree, answer each LCA query in O(1).

**Example:** In the example tree, `lca(7, 5) = 0`.

**Pattern:** Euler tour, Sparse table, Lowest common ancestor

**How to recognize it:** A huge number of LCA queries on a fixed tree.

**Brute force:** Binary lifting works, at O(log n) for each query.

**Key idea:** The full walk between the first visits of `u` and `v` goes from one to the other, so it passes through the LCA. It never leaves the subtree of the LCA. So the shallowest node in that stretch is the LCA. That is a [range minimum](04-sparse-table-and-rmq.md). A sparse table precomputes every block of length `2^j`. Two blocks, which may overlap, cover any range.

**Dry run:** the walk of the example tree.

```text
position  0  1  2  3  4  5  6  7  8  9 10 11 12 13 14
node      0  1  3  6  7  6  3  1  4  1  0  2  5  2  0
depth     0  1  2  3  4  3  2  1  2  1  0  1  2  1  0
```

| Query | Positions | Two blocks | Shallowest in each | LCA |
|---|---|---|---|---|
| (7, 5) | 4 to 12 | 4-11 and 5-12 | 0 and 0 | 0 |
| (7, 4) | 4 to 8 | 4-7 and 5-8 | 1 and 1 | 1 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class EulerLca {
    vector<int> first, depth;
    vector<vector<int>> table;  // table[j][i]: shallowest node in walk positions [i, i + 2^j)
    int shallower(int a, int b) const { return depth[a] <= depth[b] ? a : b; }
    // Recursive for clarity: very deep trees need your own stack.
    void visit(const vector<vector<int>>& adj, int u, int parent, vector<int>& walk) {
        first[u] = walk.size();
        walk.push_back(u);
        for (int v : adj[u]) {
            if (v == parent) continue;
            depth[v] = depth[u] + 1;
            visit(adj, v, u, walk);
            walk.push_back(u);  // back in u
        }
    }

public:
    EulerLca(int n, const vector<pair<int, int>>& edges) : first(n, 0), depth(n, 0) {
        vector<vector<int>> adj(n);
        for (auto [u, v] : edges) adj[u].push_back(v), adj[v].push_back(u);
        vector<int> walk;
        visit(adj, 0, -1, walk);
        table.push_back(walk);
        for (int j = 1; (1 << j) <= (int)walk.size(); j++) {
            vector<int> row(walk.size() - (1 << j) + 1);
            for (int i = 0; i < (int)row.size(); i++)
                row[i] = shallower(table[j - 1][i], table[j - 1][i + (1 << (j - 1))]);
            table.push_back(row);
        }
    }

    int lca(int u, int v) const {
        int low = min(first[u], first[v]), high = max(first[u], first[v]);
        int j = __lg(high - low + 1);
        return shallower(table[j][low], table[j][high - (1 << j) + 1]);
    }
};

int main() {
    EulerLca tree(8, {{0, 1}, {0, 2}, {1, 3}, {1, 4}, {2, 5}, {3, 6}, {6, 7}});
    assert(tree.lca(7, 5) == 0 && tree.lca(7, 4) == 1);
    assert(tree.lca(3, 7) == 3 && tree.lca(6, 6) == 6);
    assert(EulerLca(1, {}).lca(0, 0) == 0);

    mt19937 rng(11);
    for (int round = 0; round < 200; round++) {
        int n = 1 + rng() % 30;
        vector<int> parent(n, 0);
        vector<pair<int, int>> edges;
        for (int v = 1; v < n; v++) edges.push_back({parent[v] = rng() % v, v});
        int u = rng() % n, v = rng() % n, a = u, b = v;
        while (a != b)  // move the larger number up
            if (a > b) a = parent[a];
            else b = parent[b];
        assert(EulerLca(n, edges).lca(u, v) == a);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time and space to build a sparse table over 2n - 1 entries. O(1) for each query: two lookups.

### P5. Minimum Score After Removals on a Tree ([LeetCode 2322](https://leetcode.com/problems/minimum-score-after-removals-on-a-tree/), Hard)

**Problem:** Each node of a tree has a value, and `3 <= n <= 1000`. Remove two edges, take the XOR of each of the three parts, and score the largest minus the smallest. Return the minimum score.

**Example:** `nums = [1,5,5,4,11]`, edges `0-1, 1-2, 1-3, 3-4`. The answer is `9`.

**Pattern:** Euler tour, Tree DFS

**How to recognize it:** The part under a removed edge is a subtree. `n = 1000` allows all pairs of edges.

**Brute force:** Walk the tree again for each pair of edges: O(n^3).

**Key idea:** Name each edge by its lower node. Entry times tell whether one node is inside the other.

| Case | The three XOR values (`x` = subtree XOR, `x[0]` = whole tree) |
|---|---|
| `v` inside subtree of `u` | `x[v]`, `x[u] ^ x[v]`, `x[0] ^ x[u]` |
| `u` inside subtree of `v` | `x[u]`, `x[v] ^ x[u]`, `x[0] ^ x[v]` |
| neither | `x[u]`, `x[v]`, `x[0] ^ x[u] ^ x[v]` |

**Dry run:** the subtree XORs of nodes 0 to 4 are `14, 15, 5, 15, 11`. For (1, 2), node 2 is inside 1: the parts are 5, 10, 1, score 9. For (2, 3), neither is inside: 5, 15, 4, score 11. The other four pairs score 15, 10, 11 and 10, so the minimum is 9.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    void visit(const vector<vector<int>>& adj, int u, int parent, vector<int>& x) {
        tin[u] = timer++;
        for (int v : adj[u]) {
            if (v == parent) continue;
            visit(adj, v, u, x);
            x[u] ^= x[v];
        }
        tout[u] = timer;
    }
    vector<int> tin, tout;
    int timer = 0;

public:
    int minimumScore(vector<int>& nums, vector<vector<int>>& edges) {
        int n = nums.size();
        vector<vector<int>> adj(n);
        for (auto& e : edges) adj[e[0]].push_back(e[1]), adj[e[1]].push_back(e[0]);
        tin.assign(n, 0);
        tout.assign(n, 0);
        timer = 0;
        vector<int> x = nums;  // becomes the XOR of each subtree
        visit(adj, 0, -1, x);  // safe: n <= 1000
        auto inside = [&](int v, int u) { return tin[u] <= tin[v] && tin[v] < tout[u]; };

        int best = INT_MAX;
        for (int u = 1; u < n; u++) {  // node u > 0 stands for the edge to its parent
            for (int v = u + 1; v < n; v++) {
                int a = x[u], b = x[v], c = x[0] ^ x[u] ^ x[v];
                if (inside(v, u)) {
                    a = x[u] ^ x[v];
                    c = x[0] ^ x[u];
                } else if (inside(u, v)) {
                    b = x[v] ^ x[u];
                    c = x[0] ^ x[v];
                }
                best = min(best, max({a, b, c}) - min({a, b, c}));
            }
        }
        return best;
    }
};

int main() {
    Solution solution;
    vector<int> nums{1, 5, 5, 4, 11};
    vector<vector<int>> edges{{0, 1}, {1, 2}, {1, 3}, {3, 4}};
    assert(solution.minimumScore(nums, edges) == 9);

    vector<int> three{1, 2, 3};  // smallest tree: parts 1, 2, 3
    vector<vector<int>> line{{0, 1}, {1, 2}};
    assert(solution.minimumScore(three, line) == 2);

    vector<int> equal{5, 5, 2, 4, 4, 2};  // all three parts can be 0
    vector<vector<int>> mixed{{0, 1}, {1, 2}, {5, 2}, {4, 3}, {1, 3}};
    assert(solution.minimumScore(equal, mixed) == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time, because each pair costs O(1). O(n) space, including the recursion stack.

### P6. Smallest Missing Genetic Value in Each Subtree ([LeetCode 2003](https://leetcode.com/problems/smallest-missing-genetic-value-in-each-subtree/), Hard)

**Problem:** A tree with root 0 is given by `parents`. The nodes hold **distinct** values `nums[i]` from 1 to 100,000. For every node, find the smallest positive value missing from its subtree. Here `2 <= n <= 100,000`.

**Example:** `parents = [-1,0,1,0,3,3]`, `nums = [5,4,6,2,1,3]` gives `[7,1,1,4,2,1]`.

**Pattern:** Euler tour

**How to recognize it:** **Every subtree**, distinct values. Ask which answers can differ from 1.

**Brute force:** Collect each subtree's values: O(n^2) on a chain.

**Key idea:** Only the node holding 1 and its ancestors have an answer above 1. Walk up that path. Each range in the flat array contains the one before. Add the new positions at both ends.

**Dry run:** here the entry order is `0..5`. The value 1 is at node 4.

| Node | Its positions | Newly added values | Values seen | Answer |
|---|---|---|---|---|
| 4 | 4 to 4 | 1 | 1 | 2 |
| 3 | 3 to 5 | 2, 3 | 1 to 3 | 4 |
| 0 | 0 to 5 | 5, 4, 6 | 1 to 6 | 7 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> smallestMissingValueSubtree(vector<int>& parents, vector<int>& nums) {
        int n = parents.size();
        vector<int> answer(n, 1);
        int start = find(nums.begin(), nums.end(), 1) - nums.begin();
        if (start == n) return answer;  // no node holds 1

        vector<vector<int>> children(n);
        for (int v = 1; v < n; v++) children[parents[v]].push_back(v);
        vector<int> order, tin(n), subSize(n, 1), pending{0};
        while (!pending.empty()) {
            int u = pending.back();
            pending.pop_back();
            tin[u] = order.size();
            order.push_back(u);
            for (auto it = children[u].rbegin(); it != children[u].rend(); ++it) pending.push_back(*it);
        }
        for (int i = n - 1; i > 0; i--) subSize[parents[order[i]]] += subSize[order[i]];

        vector<bool> seen(100002, false);  // index 100001 stays false and stops the search
        int missing = 1;
        int low = tin[start], high = tin[start];  // positions [low, high) are already added
        for (int v = start; v != -1; v = parents[v]) {
            while (low > tin[v]) seen[nums[order[--low]]] = true;
            while (high < tin[v] + subSize[v]) seen[nums[order[high++]]] = true;
            while (seen[missing]) missing++;
            answer[v] = missing;
        }
        return answer;
    }
};

int main() {
    Solution solution;
    vector<int> parents{-1, 0, 1, 0, 3, 3}, nums{5, 4, 6, 2, 1, 3};
    assert(solution.smallestMissingValueSubtree(parents, nums) == vector<int>({7, 1, 1, 4, 2, 1}));

    vector<int> two{-1, 0}, noOne{2, 3};
    assert(solution.smallestMissingValueSubtree(two, noOne) == vector<int>({1, 1}));

    vector<int> chain{-1, 0, 1}, big{3, 100000, 1};  // 1 is at the bottom, with a gap above
    assert(solution.smallestMissingValueSubtree(chain, big) == vector<int>({2, 2, 2}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + V) time and space, where V = 100,000 is the value limit. Each position is added once, and `missing` only moves forward.

### P7. Minimum Edge Weight Equilibrium Queries in a Tree ([LeetCode 2846](https://leetcode.com/problems/minimum-edge-weight-equilibrium-queries-in-a-tree/), Hard)

**Problem:** A tree has `n <= 10,000` nodes and edge weights from 1 to 26. For each query `(a, b)`, find the fewest edge changes that make all weights on the path equal. Queries are independent.

**Example:** A chain `0-1-2-3-4-5-6` with weights `1,1,1,2,2,2`. Query `(2, 6)` gives `1`.

**Pattern:** Lowest common ancestor, Binary lifting, Prefix sum

**How to recognize it:** Many path questions, only 26 weights, no updates.

**Brute force:** Walk each path: O(n) for each query.

**Key idea:** Keep the most frequent weight and change the others: `answer = path length - highest count`. Each of the 26 counts is a path sum: `c[a] + c[b] - 2*c[l]`, where `c` counts from the root.

**Dry run:** root 0, query `(2, 6)`: LCA 2, 4 edges. Weight 1 appears 2 + 3 - 2*2 = 1 time. Weight 2 appears 0 + 3 - 0 = 3 times. The answer is 4 - 3 = 1.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> minOperationsQueries(int n, vector<vector<int>>& edges, vector<vector<int>>& queries) {
        vector<vector<pair<int, int>>> adj(n);
        for (auto& e : edges)  // weights become 0 to 25
            adj[e[0]].push_back({e[1], e[2] - 1}), adj[e[1]].push_back({e[0], e[2] - 1});
        int levels = 1;
        while ((1 << levels) < n) levels++;
        vector<vector<int>> up(levels, vector<int>(n, 0));
        vector<int> depth(n, 0), order{0};
        vector<array<int, 26>> fromRoot(n);
        fromRoot[0].fill(0);
        for (int i = 0; i < (int)order.size(); i++) {
            int u = order[i];
            for (auto [v, weight] : adj[u]) {
                if (v == up[0][u]) continue;
                up[0][v] = u;
                depth[v] = depth[u] + 1;
                fromRoot[v] = fromRoot[u];
                fromRoot[v][weight]++;
                order.push_back(v);
            }
        }
        for (int j = 1; j < levels; j++)
            for (int v = 0; v < n; v++) up[j][v] = up[j - 1][up[j - 1][v]];

        auto lca = [&](int u, int v) {
            if (depth[u] < depth[v]) swap(u, v);
            for (int j = 0, gap = depth[u] - depth[v]; j < levels; j++)
                if (gap >> j & 1) u = up[j][u];
            if (u == v) return u;
            for (int j = levels - 1; j >= 0; j--)
                if (up[j][u] != up[j][v]) u = up[j][u], v = up[j][v];
            return up[0][u];
        };
        vector<int> answer;
        for (auto& q : queries) {
            int a = q[0], b = q[1], top = lca(a, b), most = 0;
            for (int w = 0; w < 26; w++)
                most = max(most, fromRoot[a][w] + fromRoot[b][w] - 2 * fromRoot[top][w]);
            answer.push_back(depth[a] + depth[b] - 2 * depth[top] - most);
        }
        return answer;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> edges{{0, 1, 1}, {1, 2, 1}, {2, 3, 1}, {3, 4, 2}, {4, 5, 2}, {5, 6, 2}};
    vector<vector<int>> queries{{0, 3}, {3, 6}, {2, 6}, {0, 6}};
    assert(solution.minOperationsQueries(7, edges, queries) == vector<int>({0, 0, 1, 3}));

    vector<vector<int>> none, self{{0, 0}};  // one node, empty path
    assert(solution.minOperationsQueries(1, none, self) == vector<int>{0});

    vector<vector<int>> star{{1, 0, 26}, {1, 2, 3}, {1, 3, 3}}, ask{{2, 3}};  // avoids the root
    assert(solution.minOperationsQueries(4, star, ask) == vector<int>{0});
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n + 26n) time to build and O(log n + 26) for each query. O(n log n + 26n) space.

### P8. Maximize Value of Function in a Ball Passing Game ([LeetCode 2836](https://leetcode.com/problems/maximize-value-of-function-in-a-ball-passing-game/), Hard)

**Problem:** Player `i` passes to `receiver[i]`. Choose a start, make `k` passes, and maximize the sum of the indexes of all `k + 1` holders. Here `n <= 100,000` and `k <= 10^10`.

**Example:** `receiver = [2,0,1]`, `k = 4` gives `6`: the holders are `2, 1, 0, 2, 1`.

**Pattern:** Binary lifting, Functional graph

**How to recognize it:** One fixed next node for every node, a huge `k`, and a sum along the walk.

**Brute force:** Simulate from every start. O(nk) time.

**Key idea:** With each jump, store its **gain**: the sum of the players reached by those passes. Doubling gives `jump2[v] = jump[jump[v]]` and `gain2[v] = gain[v] + gain[jump[v]]`. All starts share `k`, so one level is enough.

**Dry run:** `k = 4`, binary `100`. Each start begins with a score equal to its own index.

| Bit | Passes | `jump` | `gain` | Used? |
|---|---|---|---|---|
| 0 | 1 | 2, 0, 1 | 2, 0, 1 | no |
| 1 | 2 | 1, 2, 0 | 3, 2, 1 | no |
| 2 | 4 | 2, 0, 1 | 5, 3, 4 | yes |

The scores are `0+5, 1+3, 2+4 = 5, 4, 6`. The maximum is 6.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    long long getMaxFunctionValue(vector<int>& receiver, long long k) {
        int n = receiver.size();
        vector<int> jump = receiver, at(n);
        vector<long long> gain(receiver.begin(), receiver.end()), score(n);
        iota(at.begin(), at.end(), 0);
        iota(score.begin(), score.end(), 0LL);
        for (long long rest = k; rest > 0; rest >>= 1) {
            if (rest & 1) {
                for (int i = 0; i < n; i++) {
                    score[i] += gain[at[i]];
                    at[i] = jump[at[i]];
                }
            }
            vector<int> nextJump(n);
            vector<long long> nextGain(n);
            for (int v = 0; v < n; v++) {  // new arrays: every v needs the old values
                nextJump[v] = jump[jump[v]];
                nextGain[v] = gain[v] + gain[jump[v]];
            }
            jump = move(nextJump);
            gain = move(nextGain);
        }
        return *max_element(score.begin(), score.end());
    }
};

int main() {
    Solution solution;
    vector<int> sample{2, 0, 1};
    assert(solution.getMaxFunctionValue(sample, 4) == 6);

    vector<int> alone{0};
    assert(solution.getMaxFunctionValue(alone, 10000000000LL) == 0);

    vector<int> swapPair{1, 0};  // from player 1: holders 1,0,...,1, so 5000000001 ones
    assert(solution.getMaxFunctionValue(swapPair, 10000000000LL) == 5000000001LL);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log k) time: one pass over the players for each of the at most 34 bits of `k`. O(n) space.

**Follow-up:** "Many values of `k`?" Keep all levels.

## Common pitfalls

1. **Filling the table node by node, in index order.** An ancestor may have a larger index, so its row is not ready. Finish each level first.
2. **Too few levels.** They must cover the largest jump: `n - 1` in a tree, `k` on a functional graph.
3. **Forgetting `if (u == v) return u;`** after leveling. You then return the parent of the answer.
4. **Mixing node and edge formulas.** Only node values need `+ val[l]`.
5. **Deep recursion.** A chain of 100,000 nodes may overflow the call stack. Use a BFS order or your own stack.

## Practice list

- [ ] [Lowest Common Ancestor of Deepest Leaves](https://leetcode.com/problems/lowest-common-ancestor-of-deepest-leaves/) (LeetCode 1123, Medium): each child returns its height and answer.
- [ ] [Cycle Length Queries in a Tree](https://leetcode.com/problems/cycle-length-queries-in-a-tree/) (LeetCode 2509, Hard): halve the larger label.
- [ ] [Height of Binary Tree After Subtree Removal Queries](https://leetcode.com/problems/height-of-binary-tree-after-subtree-removal-queries/) (LeetCode 2458, Hard): a subtree is a range of the flat array.
- [ ] [Shortest Path in a Weighted Tree](https://leetcode.com/problems/shortest-path-in-a-weighted-tree/) (LeetCode 3515, Hard): range add on the flat array.

## Interview questions

<details>
<summary><strong>Q1. Why use jumps of powers of two? Why not store every ancestor?</strong></summary>

Storing every ancestor needs O(n^2) memory on a chain. With powers of two, each node stores about log n entries, and any distance is a sum of them.

</details>

<details>
<summary><strong>Q2. In the LCA loop, why go from the largest jump to the smallest?</strong></summary>

You build the distance to the node just below the LCA bit by bit, from the top. So each power of two is needed at most once.

</details>

<details>
<summary><strong>Q3. Why do two BFS runs find the diameter, and when do they fail?</strong></summary>

A node farthest from any start is an end of some diameter, so the second search finds the other end. This needs a tree with non-negative weights. With weights, pick the largest distance, not the last node in BFS order.

</details>

<details>
<summary><strong>Q4. Node values change between path sum queries. What now?</strong></summary>

A node value affects the root sums of exactly its subtree, so I do a range add on the flat array. A path maximum needs heavy-light decomposition.

</details>
