# Heavy-Light and Centroid Decomposition

> **Level:** Expert · **Priority:** T3 · **Time:** 240 min · **Read first:** [LCA and binary lifting](09-lca-and-binary-lifting.md), [Segment tree](01-segment-tree.md) · **Next:** [Probabilistic data structures](11-probabilistic-data-structures.md)

In a **tree** (a connected graph with n - 1 edges on n nodes), exactly one path with no repeated node joins any two nodes. This chapter shows how to make hard tree questions fast: heavy-light decomposition for a given path, centroid decomposition for all paths, and small-to-large merging for every subtree.

## Quick revision

- The **subtree** of a node is the node and everything below it. Its **size** is the number of those nodes.
- The **heavy child** is the child with the largest subtree. The edge to it is **heavy**. All other edges are **light**.
- Going down a light edge leaves less than half of the subtree size. So a path from the root has at most floor(log2 n) light edges.
- A **chain** is a run of nodes joined by heavy edges. Its top node is the **head**.
- Number nodes depth first, **heavy child first**. Each chain and each subtree is then one unbroken range of an array.
- Path query: while the two heads differ, take the range from the **deeper head** down to its node, then jump above that head. Finish inside one chain.
- With a [segment tree](01-segment-tree.md): path query O(log^2 n), one value update O(log n).
- Values on **edges**: store each edge at its lower node, and skip the position of the lowest common ancestor (LCA), the deepest node on both ends' ways up to the root.
- A **centroid** is a node whose removal leaves parts of at most n / 2 nodes each.
- **Centroid decomposition:** take the centroid, remove it, repeat in each part. There are O(log n) levels.
- Every path is counted at exactly one centroid: the first one on the path to be removed.
- At a centroid, **ask first, then add** each branch, so that two nodes of one branch never pair up.
- **Small-to-large:** always pour the smaller set into the larger one. All merges together move O(n log n) items.
- A forest whose edges are added and removed: link-cut or Euler tour trees.

## How to recognize it

Ask these questions. If the first two answers are yes, and one of the last three is yes, use a tool from this chapter.

1. Is the input a tree?
2. Is the plain way too slow, for example with n and the number of queries near 100,000?
3. Do queries name two nodes and ask about the path between them, while values **change**?
4. Does it count or minimize over **many paths** (all pairs, or one node to any marked node) by length or weight?
5. Does **every subtree** need an answer that comes from a set or a map, not from one number?

```mermaid
flowchart TD
    A["Tree problem, plain walking is too slow"] --> B{"What is asked?"}
    B -->|"a given path u to v, with updates"| C["Heavy-light decomposition"]
    B -->|"all pairs or all paths, by distance"| D["Centroid decomposition"]
    B -->|"a set or map for every subtree"| E["Small-to-large merging"]
    B -->|"edges are added and removed"| F["Link-cut tree or Euler tour tree"]
```

| Words in the problem | What they tell you |
|---|---|
| "update the value of node u", then "maximum on the path from u to v" | Heavy-light decomposition and a segment tree |
| "change the weight of an edge", then "largest edge between u and v" | The same, with each edge stored at its lower node |
| "add x to every node on the path", "sum over the subtree of u" | Heavy-light and a [lazy segment tree](02-segment-tree-lazy-propagation.md): one array serves paths and subtrees |
| "number of pairs of nodes at distance exactly k" or "at most k" | Centroid decomposition |
| "number of paths whose total weight is ..." | Centroid decomposition, with a map of weights at each centroid |
| "paint a node", then "distance to the nearest painted node" | The centroid tree (section 4) |
| "for each node, how many different values are in its subtree" | Small-to-large merging |
| "the most frequent value in every subtree" | Small-to-large merging of count maps |
| "cut an edge", "are u and v connected now" | Section 6 |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Path maximum or minimum, values never change | [Binary lifting](09-lca-and-binary-lifting.md) | Store the maximum of each jump. It is shorter to write, and a query is O(log n). |
| Path sum or XOR, values never change | [Prefix sums](../05-core-patterns/06-prefix-sums.md) from the root, and the LCA | A path is two root paths with the shared top removed. This needs an operation that you can undo, which max is not. |
| Distance from the root, edge weights change | Euler tour (a depth-first order where each subtree is one range) and a [Fenwick tree](03-fenwick-tree.md) | One edge change adds the same amount to one subtree. |
| Only subtree queries with updates | Euler tour and a [segment tree](01-segment-tree.md) | A subtree is already one range. |
| One best path in the whole tree, such as the diameter | [Tree DP](../09-dynamic-programming/11-tree-dp.md) | One pass from the leaves up is O(n). |
| Count paths of length k, small k | [Tree DP](../09-dynamic-programming/11-tree-dp.md), counts per depth | O(n * k), and simpler. |
| Edges are only added | [Union-Find](../08-graphs/07-union-find.md) | It handles merging. It cannot split. |

## 1. The idea in plain English

Think of a road map with highways and short side streets. A long trip stays on highways and changes road only a few times. We want to mark "highways" in a tree with the same effect.

**Why path queries are hard.** A segment tree gives the maximum of any range of an array in O(log n). A tree path is not a range. Take this tree. The value of each node is in brackets. Double lines are explained in section 2.

```text
                 0(3)
               //    \
           1(5)       2(2)
          //   \         \\
      3(8)     4(6)       5(7)
      //
   6(1)
   //
7(4)
```

Node 0 is the **root**, and the **depth** of a node is its number of edges from the root. The path from 4 to 5 is 4, 1, 0, 2, 5, with values 6, 5, 3, 2, 7, so its maximum is 7. Walking node by node takes up to n steps in a tree shaped like a line. With 100,000 nodes and 100,000 queries, that is up to 10 billion steps.

The plan: cut the tree into straight pieces, lay them in one array, and build a segment tree on it.

## 2. Heavy and light edges

For each node with children, pick the child with the largest subtree (if two tie, pick either). That is the **heavy child**. In the picture, `//` and `\\` are heavy edges, and `/` and `\` are light edges.

| Node | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| Subtree size | 8 | 5 | 2 | 3 | 1 | 1 | 2 | 1 |
| Heavy child | 1 | 3 | 5 | 6 | none | none | 7 | none |
| Head of its chain | 0 | 0 | 2 | 0 | 4 | 2 | 0 | 0 |

The chains are `0-1-3-6-7`, `4` alone, and `2-5`. Every node is in exactly one chain.

**Why there are few light edges.** Let `c` be a light child of `p`, and `h` the heavy child. Then `size(c) <= size(h)`. Both subtrees fit under `p`, so `size(c) + size(h) <= size(p) - 1`. Together, `size(c)` is less than half of `size(p)`. You start at the root with n nodes and can halve at most floor(log2 n) times. So any path from the root down has at most floor(log2 n) light edges.

## 3. A path becomes a few segments

Visit the tree depth first, and always visit the heavy child **first**. Give each node the next free position.

```text
position   0   1   2   3   4     5     6   7
node       0   1   3   6   7     4     2   5
value      3   5   8   1   4     6     2   7
          [------ chain 0 -----] [4]   [chain 2]
```

- A chain is one unbroken range, because after a node we go straight to its heavy child.
- A subtree is one unbroken range too, because a depth-first walk finishes a subtree before it leaves.

To cover the path from `u` to `v`:

1. While `u` and `v` are in different chains, look at the two heads. Take the **deeper** head. Cover the range from that head down to its node, then move the node to the parent of the head.
2. Now both are in one chain. Cover the range between them. The higher of the two is the LCA.

Why the deeper head? The other node cannot be below that head. If it were, it would be in the same chain, or in a chain with an even deeper head. So the path must leave upwards, through that head.

`pathMax(4, 5)`:

| Step | u | v | head(u), head(v) | Action | Positions | Values | best |
|---|---|---|---|---|---|---|---|
| 1 | 4 | 5 | 4, 2 | head 4 is deeper: take its piece, u = parent(4) = 1 | [5,5] | 6 | 6 |
| 2 | 1 | 5 | 0, 2 | head 2 is deeper: take its piece, v = parent(2) = 0 | [6,7] | 2, 7 | 7 |
| 3 | 1 | 0 | 0, 0 | same chain: take the range, LCA = 0 | [0,1] | 3, 5 | 7 |

Each jump above a head crosses one light edge. A path has at most floor(log2 n) of them on each side of the LCA, so there are O(log n) pieces. Each piece is one segment tree query.

## 4. Centroid and centroid decomposition

A **centroid** is a node whose removal leaves connected parts of at most n / 2 nodes each. In our tree, node 0 is not one, because the part under node 1 keeps 5 of 8 nodes. Node 1 is one. Removing it leaves the parts, or **branches**, `{0, 2, 5}`, `{3, 6, 7}` and `{4}`.

**How to find it.** Compute subtree sizes from any start node. While some child's subtree has more than n / 2 nodes, step into that child. When you stop, every child part is small enough. The part above you is also small, because you stepped into a part with more than n / 2 nodes. So every tree has a centroid.

**Centroid decomposition:** find the centroid, remove it, and do the same in each part. Drawing each new centroid under the one that made its part gives the **centroid tree**:

```text
           1            level 0
        /  |  \
      2    6    4       level 1
     / \  / \
    0   5 3   7         level 2
```

Its edges need not be original edges (1-2 is not). Each new part has at most half of the nodes, so there are at most floor(log2 n) + 1 levels. The parts of one level do not overlap, so one level costs O(n) and all levels cost O(n log n).

**Every path belongs to exactly one centroid.** Take any path. Look at the first of its nodes to be chosen as a centroid, `c`. At that moment no node of the path is removed, so the whole path is inside the part of `c`, and it passes through `c`. After `c` is removed, the path is broken, so no later centroid sees it. To count paths, you only count the paths **through the centroid** of each part (P3).

**The centroid tree answers queries too.** Task: paint nodes over time, and ask for the distance from `v` to the nearest painted node. Each node saves its distance, in the original tree, to each of its O(log n) ancestors in the centroid tree (itself included). One walk per part finds them. Each centroid `c` keeps `best[c]`, the distance to the closest painted node of its part.

```text
paint(v):    for each ancestor c of v:  best[c] = min(best[c], dist(c, v))
nearest(v):  smallest  dist(v, c) + best[c]  over the ancestors c of v
```

| Operation | best[1] | best[2] | best[6] | best[7] | best[0] | Answer |
|---|---|---|---|---|---|---|
| start | none | none | none | none | none | |
| paint(7) | 3 | none | 1 | 0 | none | |
| nearest(5) | 3 | none | 1 | 0 | none | 3 + 3 = 6, through centroid 1 |
| paint(0) | 1 | 1 | 1 | 0 | 0 | |
| nearest(5) | 1 | 1 | 1 | 0 | 0 | 1 + 1 = 2, through centroid 2 |

It is correct for two reasons. No sum is smaller than the true distance, because each sum is the length of a real walk to a painted node. And for the nearest painted node `m`, the first centroid on the path from `v` to `m` is an ancestor of both, so its sum is exactly that distance. Both operations are O(log n), and the saved distances take O(n log n) space.

## 5. Small-to-large merging

Sometimes each node needs a set about its whole subtree, built from the sets of its children. Copying every child into a new set can move O(n^2) items on a line-shaped tree.

The fix is one `if`: **keep the larger set, and pour the smaller one into it.** Swapping two C++ sets takes O(1), so you can always arrange this. P1 shows the code.

**Why the total is small.** Call the tree nodes that a set stands for its **group**. A set never holds more items than its group has nodes. So a merge moves at most as many items as the **smaller group** has nodes. Charge one move to each node of that group. After the merge, that node's group is at least twice as big. A group can double at most floor(log2 n) times. So all merges move at most n log2 n items.

## 6. Briefly: dynamic connectivity

**Dynamic connectivity** means: edges are added and removed, and in between you answer "are `u` and `v` connected?". [Union-Find](../08-graphs/07-union-find.md) cannot remove an edge. The two structures below keep a **forest** (separate trees) with `link` (add an edge between two trees), `cut` (remove an edge) and `connected`. Know the idea only.

**Link-cut tree:** think of heavy-light decomposition whose chains **change** as you use it. Each chain is kept in a [splay tree](../07-trees/09-splay-tree-and-treap.md), ordered by depth. The key step `access(v)` rearranges the chains so that the root to `v` path becomes one chain. In the line `a-b-c` with root `a`, `access(c)` puts `a, b, c` in one splay tree, which can store their sum. `cut(b, c)` leaves one tree with `a, b` and one with `c`. Operations cost O(log n) **amortized** (averaged over a long run). It answers **path** questions.

**Euler tour tree:** write each tree as the walk that goes down and up every edge, and keep that sequence in a balanced search tree, such as a [treap](../07-trees/09-splay-tree-and-treap.md).

```text
tree A: a b a        tree C: c d c
link(a, c):  a b a  +  c d c  +  a   =  a b a c d c a
cut(a, c):   take out the block  c d c,  and drop the extra a after it
```

So `link` and `cut` are a few splits and joins. If a tour does not start at the node you need, rotate it first. `connected` asks whether two nodes are in the same sequence. Operations are O(log n), expected with a treap. It answers **subtree** questions, not path questions.

Both need a forest. If a general graph loses edges and you know all operations in advance, use a segment tree over time with a Union-Find that can undo its joins.

## 7. Solved problems

### P1. Small-to-large merging on a tree (Classic, Medium)

**Problem:** Each node of a rooted tree has a color. For every node, count the different colors in its subtree.

**Example:** on the tree of section 1, colors `[1, 2, 3, 2, 2, 3, 1, 1]` for nodes 0 to 7 give `[3, 2, 1, 2, 1, 1, 1, 1]`. Node 1 covers nodes 1, 3, 4, 6, 7, with only colors 1 and 2.

**Pattern:** Small-to-large merging, Tree DFS

**How to recognize it:** every subtree needs an answer. Counts from two children cannot be added, because the same color may be in both. You need the real sets.

**Brute force:** walk each subtree and build a new set. On a line-shaped tree that is O(n^2) set inserts, so O(n^2 log n) time.

**Key idea:** build the parent's set from the children's sets, and always insert the smaller set into the larger (section 5).

**Dry run:** children come before parents. "Moves" counts the items inserted from the smaller set.

| Node | Own color | Child sets | Swap? | Moves | Result |
|---|---|---|---|---|---|
| 7 | 1 | | | 0 | {1} |
| 6 | 1 | {1} | no | 1 | {1} |
| 3 | 2 | {1} | no | 1 | {1, 2} |
| 4 | 2 | | | 0 | {2} |
| 1 | 2 | {1, 2}, then {2} | yes, for the first | 1 + 1 | {1, 2} |
| 5 | 3 | | | 0 | {3} |
| 2 | 3 | {3} | no | 1 | {3} |
| 0 | 1 | {1, 2}, then {3} | yes, for the first | 1 + 1 | {1, 2, 3} |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class SubtreeColors {
public:
    // The tree is rooted at node 0. children[v] lists the children of v.
    vector<int> distinct(const vector<vector<int>>& children, const vector<int>& color) {
        vector<int> answer(color.size(), 0);
        if (!color.empty()) collect(0, children, color, answer);
        return answer;
    }

private:
    set<int> collect(int v, const vector<vector<int>>& children, const vector<int>& color,
                     vector<int>& answer) {
        set<int> mine = {color[v]};
        for (int child : children[v]) {
            set<int> other = collect(child, children, color, answer);
            if (other.size() > mine.size()) mine.swap(other);  // O(1): keep the larger set
            mine.insert(other.begin(), other.end());           // pay only for the smaller one
        }
        answer[v] = mine.size();  // read it now: the parent will take this set over
        return mine;
    }
};

int main() {
    SubtreeColors solver;
    vector<vector<int>> children = {{1, 2}, {3, 4}, {5}, {6}, {}, {}, {7}, {}};
    assert((solver.distinct(children, {1, 2, 3, 2, 2, 3, 1, 1}) ==
            vector<int>{3, 2, 1, 2, 1, 1, 1, 1}));
    assert(solver.distinct({}, {}).empty());                       // empty tree
    assert((solver.distinct({{}}, {5}) == vector<int>{1}));        // one node
    assert((solver.distinct({{1}, {2}, {}}, {4, 4, 4}) == vector<int>{1, 1, 1}));  // repeats
    // the swap must happen here
    assert((solver.distinct({{1}, {2, 3}, {}, {}}, {1, 1, 2, 3}) == vector<int>{3, 3, 1, 1}));
    cout << "All tests passed\n";
}
```

**Complexity:** at most O(n log n) moves, and each `set` insert is O(log n), so O(n log^2 n) time. O(n) space, because an item lives in only one set at a time and the recursion stack is O(n).

**Edge cases:** an empty tree; one node; all the same color. On a very deep tree, recursion can overflow the stack. Then process the nodes in reverse breadth-first order.

**Follow-up:** *"Report the most frequent color."* Merge color-to-count maps the same way, and keep the best count with each map.

### P2. Path maximum with heavy-light decomposition (Classic, Hard)

**Problem:** A tree has a value on each node. Handle two operations, many times: change one value, or report the largest value on the path from `u` to `v`.

**Example:** in the tree of section 1, `pathMax(7, 4)` is 8, from values 4, 1, 8, 5, 6. After node 3 changes from 8 to 0, it is 6.

**Pattern:** Heavy-light decomposition, Segment tree

**How to recognize it:** the query names two nodes, it asks about the path between them, and values change between queries. A maximum cannot be "subtracted", so root-to-node totals do not work.

**Brute force:** walk both nodes up to the LCA. O(n) per query.

**Key idea:** with heavy-first positions, every path is O(log n) ranges of one array. A segment tree handles the ranges and the updates.

**Dry run:** the state after each operation. `array` is the values by position. `levels` are the upper levels of the segment tree, root first. An empty cell means no change.

| Operation | array | levels | Result |
|---|---|---|---|
| build | `3 5 8 1 4 6 2 7` | `8 / 8 7 / 5 8 6 7` | |
| `pieces(4, 5)` | | | `[5,5] [6,7] [0,1]` |
| `pathMax(4, 5)` | | | 7 |
| `lca(7, 4)` | | | 1 |
| `pathMax(7, 4)` | | | ranges `[5,5] [1,4]`: 8 |
| `update(3, 0)` | `3 5 0 1 4 6 2 7` | `7 / 5 7 / 5 1 6 7` | |
| `pathMax(7, 4)` | | | 6 |
| `subtreeMax(1)` | | | range `[1,5]`: 6 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class HeavyLight {
public:
    // Nodes are 0..n-1, node 0 is the root, and the edges must form a tree.
    HeavyLight(int n, const vector<pair<int, int>>& edges, const vector<int>& values)
        : n(n), parent(n, -1), depth(n, 0), subtreeSize(n, 1), heavy(n, -1),
          head(n, 0), pos(n, 0), nodeAt(n, 0) {
        vector<vector<int>> graph(n);
        for (auto [a, b] : edges) {
            graph[a].push_back(b);
            graph[b].push_back(a);
        }
        vector<int> order;  // parents come before children
        if (n > 0) order.push_back(0);
        for (int i = 0; i < (int)order.size(); i++) {
            int v = order[i];
            for (int next : graph[v]) {
                if (next == parent[v]) continue;
                parent[next] = v;
                depth[next] = depth[v] + 1;
                order.push_back(next);
            }
        }
        for (int i = n - 1; i > 0; i--) {  // backwards: children before parents
            int v = order[i], p = parent[v];
            subtreeSize[p] += subtreeSize[v];
            if (heavy[p] == -1 || subtreeSize[v] > subtreeSize[heavy[p]]) heavy[p] = v;
        }
        vector<int> todo;  // our own stack for the depth-first walk
        if (n > 0) todo.push_back(0);
        for (int timer = 0; !todo.empty(); timer++) {
            int v = todo.back();
            todo.pop_back();
            pos[v] = timer;
            nodeAt[timer] = v;
            bool continuesChain = v != 0 && heavy[parent[v]] == v;
            head[v] = continuesChain ? head[parent[v]] : v;
            for (int next : graph[v])
                if (next != parent[v] && next != heavy[v]) todo.push_back(next);
            if (heavy[v] != -1) todo.push_back(heavy[v]);  // pushed last, so visited next
        }
        while (base < n) base *= 2;
        tree.assign(2 * base, INT_MIN);
        for (int v = 0; v < n; v++) tree[base + pos[v]] = values[v];
        for (int i = base - 1; i > 0; i--) tree[i] = max(tree[2 * i], tree[2 * i + 1]);
    }

    void update(int node, int value) {
        int i = base + pos[node];
        tree[i] = value;
        for (i /= 2; i > 0; i /= 2) tree[i] = max(tree[2 * i], tree[2 * i + 1]);
    }

    // The path from u to v, as ranges of positions (both ends included).
    vector<pair<int, int>> pieces(int u, int v) const {
        vector<pair<int, int>> result;
        while (head[u] != head[v]) {
            if (depth[head[u]] < depth[head[v]]) swap(u, v);  // u has the deeper head
            result.push_back({pos[head[u]], pos[u]});
            u = parent[head[u]];  // cross the light edge above the chain
        }
        if (depth[u] > depth[v]) swap(u, v);
        result.push_back({pos[u], pos[v]});  // same chain, and u is the LCA
        return result;
    }

    int lca(int u, int v) const { return nodeAt[pieces(u, v).back().first]; }

    int pathMax(int u, int v) const {
        int best = INT_MIN;
        for (auto [left, right] : pieces(u, v)) best = max(best, rangeMax(left, right));
        return best;
    }

    // A subtree is one unbroken range of positions.
    int subtreeMax(int v) const { return rangeMax(pos[v], pos[v] + subtreeSize[v] - 1); }

    // All segment tree nodes, root first. The last level is the array by position.
    vector<int> stored() const { return {tree.begin() + 1, tree.end()}; }

    bool invariantsHold() const {
        for (int v = 0; v < n; v++) {
            if (nodeAt[pos[v]] != v) return false;  // positions are all different
            if (heavy[v] != -1 && pos[heavy[v]] != pos[v] + 1) return false;
            if (v == 0) continue;
            int p = parent[v];  // a child's range lies inside its parent's range
            if (pos[v] <= pos[p] || pos[v] + subtreeSize[v] > pos[p] + subtreeSize[p]) return false;
            if (heavy[p] != v && 2 * subtreeSize[v] >= subtreeSize[p]) return false;
        }
        for (int i = 1; i < base; i++)
            if (tree[i] != max(tree[2 * i], tree[2 * i + 1])) return false;
        return true;
    }

private:
    int rangeMax(int left, int right) const {
        int best = INT_MIN;
        for (left += base, right += base + 1; left < right; left /= 2, right /= 2) {
            if (left % 2 == 1) best = max(best, tree[left++]);
            if (right % 2 == 1) best = max(best, tree[--right]);
        }
        return best;
    }

    int n, base = 1;
    vector<int> parent, depth, subtreeSize, heavy, head, pos, nodeAt, tree;
};

void randomTest() {  // compare with plain walking
    mt19937 random(12345);
    for (int round = 0; round < 300; round++) {
        int n = 1 + random() % 30;
        vector<int> up(n, -1), values(n);
        vector<pair<int, int>> edges;
        for (int v = 0; v < n; v++) {
            if (v > 0) {
                up[v] = round % 4 == 0 ? v - 1 : (int)(random() % v);  // some pure lines
                edges.push_back({v, up[v]});
            }
            values[v] = (int)(random() % 101) - 50;
        }
        HeavyLight tree(n, edges, values);
        for (int step = 0; step < 60; step++) {
            int u = random() % n, v = random() % n;
            if (step % 3 == 0) {
                values[u] = (int)(random() % 101) - 50;
                tree.update(u, values[u]);
                assert(tree.invariantsHold());
            }
            vector<bool> above(n, false);  // u and all its ancestors
            for (int x = u; x != -1; x = up[x]) above[x] = true;
            int meet = v, best = INT_MIN;
            for (; !above[meet]; meet = up[meet]) best = max(best, values[meet]);
            for (int x = u; x != meet; x = up[x]) best = max(best, values[x]);
            best = max(best, values[meet]);
            int below = INT_MIN;
            for (int w = 0; w < n; w++)
                for (int x = w; x != -1; x = up[x])
                    if (x == u) below = max(below, values[w]);
            assert(tree.lca(u, v) == meet);
            assert(tree.pathMax(u, v) == best);
            assert(tree.subtreeMax(u) == below);
        }
    }
}

int main() {
    vector<pair<int, int>> edges = {{0, 1}, {0, 2}, {1, 3}, {1, 4}, {2, 5}, {3, 6}, {6, 7}};
    HeavyLight tree(8, edges, {3, 5, 2, 8, 6, 7, 1, 4});
    assert((tree.stored() == vector<int>{8, 8, 7, 5, 8, 6, 7, 3, 5, 8, 1, 4, 6, 2, 7}));
    assert((tree.pieces(4, 5) == vector<pair<int, int>>{{5, 5}, {6, 7}, {0, 1}}));
    assert(tree.pathMax(4, 5) == 7);
    assert(tree.lca(7, 4) == 1 && tree.pathMax(7, 4) == 8);
    tree.update(3, 0);
    assert((tree.stored() == vector<int>{7, 5, 7, 5, 1, 6, 7, 3, 5, 0, 1, 4, 6, 2, 7}));
    assert(tree.pathMax(7, 4) == 6);  // the old maximum, 8, is gone
    assert(tree.subtreeMax(1) == 6);
    assert(tree.pathMax(6, 6) == 1);  // a path of one node
    HeavyLight single(1, {}, {-9});
    assert(single.pathMax(0, 0) == -9 && single.subtreeMax(0) == -9);
    assert(HeavyLight(0, {}, {}).stored() == vector<int>{INT_MIN});  // an empty tree
    randomTest();
    cout << "All tests passed\n";
}
```

**Complexity:** build is O(n). `pathMax` makes O(log n) segment tree queries of O(log n) each, so O(log^2 n). `update`, `pieces`, `lca` and `subtreeMax` are O(log n). Space is O(n). Nothing is recursive, so a long line of nodes is safe.

**Edge cases:** `u == v`; one node; all values negative (so start from `INT_MIN`, not 0); a line, which is one chain.

**Follow-up:** *"The values are on the edges."* Store each edge's weight at its **lower** node, the end farther from the root. A jump range then includes the light edge above the head. In the last range, the position of the LCA holds the edge **above** the path, so start at `pos[lca] + 1`. If the jumps end with `u == v`, that range is empty.

### P3. Count paths of length k with centroid decomposition (Classic, Hard)

**Problem:** Given a tree with n nodes and a number `k >= 1`, count the unordered pairs of nodes whose path has exactly `k` edges.

**Example:** the tree of section 1 with `k = 3` has 6 such pairs: (1,5), (2,3), (0,6), (1,7), (2,4) and (4,6).

**Pattern:** Centroid decomposition

**How to recognize it:** the question counts **all** paths with a given length, no start node is given, and both n and k can be large.

**Brute force:** search from every node and count the nodes at distance k. O(n^2) time.

**Key idea:** count the paths through the centroid, remove it, and repeat in each part. A path through centroid `c` joins two different branches (or `c` and one branch), with depths that add to `k`. Keep `ways[d]`, the number of nodes seen at depth `d`. For each new branch, first add `ways[k - d]` for each of its depths, then insert its depths.

**Dry run:** `k = 3`, at the first centroid, node 1. At the start `ways[0] = 1`, for node 1 itself.

| Branch | Depths of its nodes | New paths | ways[0..3] after |
|---|---|---|---|
| start | | | 1, 0, 0, 0 |
| through 0 (nodes 0, 2, 5) | 1, 2, 3 | 1 | 1, 1, 1, 1 |
| through 3 (nodes 3, 6, 7) | 1, 2, 3 | 3 | 1, 2, 2, 2 |
| through 4 (node 4) | 1 | 2 | 1, 3, 2, 2 |

That is 6 paths. The three smaller parts are too short to hold a path of 3 edges, so the total stays 6.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class PathCounter {
public:
    // n >= 0 nodes, the edges form a tree, and k >= 1.
    long long countPaths(int n, const vector<pair<int, int>>& edges, int k) {
        if (k >= n) return 0;  // a simple path has at most n - 1 edges
        graph.assign(n, {});
        for (auto [a, b] : edges) {
            graph[a].push_back(b);
            graph[b].push_back(a);
        }
        size.assign(n, 0);
        removed.assign(n, false);
        ways.assign(k + 1, 0);
        length = k;
        total = 0;
        decompose(0);
        return total;
    }

private:
    int measure(int v, int from) {
        size[v] = 1;
        for (int next : graph[v])
            if (next != from && !removed[next]) size[v] += measure(next, v);
        return size[v];
    }

    int findCentroid(int v, int from, int whole) {
        for (int next : graph[v])
            if (next != from && !removed[next] && size[next] > whole / 2)
                return findCentroid(next, v, whole);  // the big part is that way
        return v;
    }

    void collect(int v, int from, int depth, vector<int>& depths) {
        if (depth > length) return;  // too deep to be on a useful path
        depths.push_back(depth);
        for (int next : graph[v])
            if (next != from && !removed[next]) collect(next, v, depth + 1, depths);
    }

    void decompose(int start) {
        int whole = measure(start, -1);  // sizes in this part only
        int center = findCentroid(start, -1, whole);
        ways[0] = 1;  // the centroid itself, at distance 0
        vector<int> used = {0};
        for (int next : graph[center]) {
            if (removed[next]) continue;
            vector<int> depths;
            collect(next, center, 1, depths);
            for (int d : depths) total += ways[length - d];  // ask first,
            for (int d : depths) {                           // then add this branch
                ways[d]++;
                used.push_back(d);
            }
        }
        for (int d : used) ways[d] = 0;  // clear only what was touched
        removed[center] = true;
        for (int next : graph[center])
            if (!removed[next]) decompose(next);
    }

    vector<vector<int>> graph;
    vector<int> size;
    vector<bool> removed;
    vector<long long> ways;  // ways[d] = nodes at depth d in the branches seen so far
    int length = 0;
    long long total = 0;
};

long long slowCount(int n, const vector<pair<int, int>>& edges, int k) {
    vector<vector<int>> d(n, vector<int>(n, n));
    for (int v = 0; v < n; v++) d[v][v] = 0;
    for (auto [a, b] : edges) d[a][b] = d[b][a] = 1;
    for (int m = 0; m < n; m++)
        for (int a = 0; a < n; a++)
            for (int b = 0; b < n; b++) d[a][b] = min(d[a][b], d[a][m] + d[m][b]);
    long long count = 0;
    for (int a = 0; a < n; a++)
        for (int b = a + 1; b < n; b++) count += d[a][b] == k;
    return count;
}

int main() {
    PathCounter solver;
    vector<pair<int, int>> edges = {{0, 1}, {0, 2}, {1, 3}, {1, 4}, {2, 5}, {3, 6}, {6, 7}};
    assert(solver.countPaths(8, edges, 3) == 6);
    assert(solver.countPaths(8, edges, 2) == 7);
    assert(solver.countPaths(8, edges, 8) == 0);  // k is too long
    assert(solver.countPaths(0, {}, 1) == 0);  // empty tree
    // a star
    assert(solver.countPaths(5, {{0, 1}, {0, 2}, {0, 3}, {0, 4}}, 2) == 6);

    mt19937 random(2024);
    for (int round = 0; round < 300; round++) {
        int n = 1 + random() % 20, k = 1 + random() % 8;
        vector<pair<int, int>> tree;
        for (int v = 1; v < n; v++)
            tree.push_back({v, round % 4 == 0 ? v - 1 : (int)(random() % v)});
        assert(solver.countPaths(n, tree, k) == slowCount(n, tree, k));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n + k) time: each of the O(log n) levels handles each node a constant number of times. Here `k < n`, so this is O(n log n). Space is O(n), including the recursion stack.

**Edge cases:** `k >= n` gives 0, also for an empty tree; one node; a star, where every path goes through one node. The count can reach about n^2 / 2, so use `long long`.

**Follow-up:** *"Paths of length at most k?"* Replace the array with a [Fenwick tree](03-fenwick-tree.md) over depths and ask for the number of depths up to `k - d`. This gives O(n log^2 n). With edge weights, sort the distances, use [two pointers](../05-core-patterns/01-two-pointers-opposite-ends.md), and subtract same-branch pairs.

## Common pitfalls

1. **Jumping the deeper node.** In the path loop, compare `depth[head[u]]` and `depth[head[v]]`, not `depth[u]` and `depth[v]`. The wrong test can jump above the LCA.
2. **Visiting the heavy child late.** Then a chain is not one range. In the stack version it must be pushed **last**. In a recursive version it must be called first.
3. **Edge values with the LCA included.** The LCA position stores the edge above it. Start the last range at `pos[lca] + 1`.
4. **Order of pieces.** It does not matter for maximum, sum or XOR. For a path string hash, keep the pieces from `u` and from `v` apart, and reverse one side.
5. **Old sizes in centroid search.** Recompute sizes inside the current part, and never walk into a removed node.
6. **Adding before asking.** `ways[d]++` before the query lets two nodes of the same branch pair up. Their walk through the centroid repeats an edge, so it is not a path.
7. **Clearing too much.** Filling all of `ways` at every centroid costs O(n * k). Reset only the used slots.
8. **Copying sets.** `mine = other` copies every item. Use `swap`, and pass sets by reference or move them.

## Practice list

- [ ] [Count Nodes With the Highest Score](https://leetcode.com/problems/count-nodes-with-the-highest-score/) (LeetCode 2049, Medium): subtree sizes give the parts left after removing a node.
- [ ] [Minimum Height Trees](https://leetcode.com/problems/minimum-height-trees/) (LeetCode 310, Medium): find the middle of the longest path, which is not always the centroid.
- [ ] [Smallest Missing Genetic Value in Each Subtree](https://leetcode.com/problems/smallest-missing-genetic-value-in-each-subtree/) (LeetCode 2003, Hard): merge small into large, and never move the missing value backwards.
- [ ] [Kth Smallest Path XOR Sum](https://leetcode.com/problems/kth-smallest-path-xor-sum/) (LeetCode 3590, Hard): merge ordered sets that can find the k-th item.
- [ ] [Count Paths That Can Form a Palindrome in a Tree](https://leetcode.com/problems/count-paths-that-can-form-a-palindrome-in-a-tree/) (LeetCode 2791, Hard): a parity bit mask from the root is enough, no decomposition needed.
- [ ] [Shortest Path in a Weighted Tree](https://leetcode.com/problems/shortest-path-in-a-weighted-tree/) (LeetCode 3515, Hard): Euler tour and a Fenwick tree beat heavy-light here.
- [ ] [Palindromic Path Queries in a Tree](https://leetcode.com/problems/palindromic-path-queries-in-a-tree/) (LeetCode 3841, Hard): XOR of letter masks, with heavy-light and a segment tree, or with an Euler tour and a Fenwick tree.

## Interview questions

<details>
<summary><strong>Q1. Why does a path have only O(log n) light edges?</strong></summary>

A light child's subtree is no larger than the heavy child's, so it has less than half of the parent's size. You can halve n only about log2 n times, on each side of the LCA.

</details>

<details>
<summary><strong>Q2. A path query is O(log^2 n). What if values never change?</strong></summary>

Every range except the last starts at a chain head, so a stored prefix maximum per chain answers it in O(1). A sparse table answers the last range in O(1). A query is then O(log n). Binary lifting also gives O(log n) and is easier to explain.

</details>

<details>
<summary><strong>Q3. Why is centroid decomposition O(n log n)?</strong></summary>

Each part is at most half the size, so there are O(log n) levels. Parts on one level do not overlap, so a level costs O(n) if the work per part is linear. Sorting inside each part adds one log factor.

</details>

<details>
<summary><strong>Q4. Why is small-to-large fast when one merge can be big?</strong></summary>

A merge moves at most one item per node of the smaller group, and each of those nodes ends up in a group at least twice as large. That happens O(log n) times per node: O(n log n) moves.

</details>

