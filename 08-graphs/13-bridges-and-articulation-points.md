# Bridges and Articulation Points

> **Level:** Advanced · **Priority:** T2 · **Time:** 180 min · **Read first:** [Graphs from zero](01-graph-from-zero.md), [BFS and DFS](02-bfs-and-dfs.md) · **Next:** [Euler and Hamiltonian paths](14-euler-and-hamiltonian-paths.md)

This chapter teaches how to find the critical roads and critical cities of a network: the single parts whose failure splits it. One depth-first search (DFS) finds all of them.

## Quick revision

- A **connected component** is a group of nodes that can all reach each other, as large as possible.
- A **bridge** is an edge whose removal increases the number of components. It is a critical road.
- An **articulation point** (or **cut vertex**) is a node whose removal, together with its edges, increases the number of components. It is a critical city.
- Run a DFS. Edges that discover a new node are **tree edges**. In an undirected graph, every other edge is a **back edge**: it joins a node to one of its ancestors.
- `disc[u]` is the order number in which DFS first reached `u`.
- `low[u]` is the smallest `disc` among `u` and all nodes that a back edge from the subtree of `u` leads to.
- Tree child `v`: `low[u] = min(low[u], low[v])`. Back edge to `x`: `low[u] = min(low[u], disc[x])`.
- **Bridge:** tree edge `u-v` (`v` is the child) is a bridge exactly when `low[v] > disc[u]`. A back edge is never a bridge.
- **Articulation point, not the root:** `u` is one exactly when some tree child `v` has `low[v] >= disc[u]`.
- **Root:** it is an articulation point exactly when it has **2 or more tree children**.
- **Parallel edges:** skip the edge you came by, using its edge number, not the parent node.
- **Disconnected graph:** start a DFS from every node that is still unvisited.
- A **biconnected component** is a group of edges, as large as possible, that no single node removal can split. Find them with a stack of edges.
- All of this is O(V + E) time and O(V + E) space, for V nodes and E edges.

## How to recognize it

Ask these four questions. If all four answers are yes, use the method of this chapter.

1. Is the graph **undirected**? Roads, cables and friendships usually go both ways.
2. Does the question ask what breaks when **one** edge or **one** node is removed?
3. Do you need the answer for **every** edge or node, so that removing each one and searching again is too slow?
4. Is the graph **fixed**? You get all edges at the start.

| Words in the problem | What they tell you |
|---|---|
| "critical connection", "if removed, some server cannot reach another" | Bridges |
| "critical router", "single point of failure", "if this city is closed" | Articulation points |
| "stays connected after any one cable fails" | The graph is connected and has no bridge |
| "stays connected after any one computer fails" | The graph is connected and has no articulation point |
| "edges that are on no cycle" | These are exactly the bridges |
| "make every road one-way and still reach everywhere" | Possible exactly when the graph is connected and has no bridge (Robbins' theorem) |
| "two routes from a to b that share no road" | Possible exactly when `a` and `b` are connected and no bridge separates them |
| "how many pairs lose contact if this link fails" | Bridges, plus the size of each DFS subtree |
| "minimum number of cells to remove to split the island" | Check whether the answer is tiny. With 2 or more cells, one is enough exactly when some cell is an articulation point |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| A **directed** graph and "nodes that can reach each other" | [Strongly connected components](12-strongly-connected-components.md) | With directions, a non-tree edge need not lead to an ancestor, so these rules fail. |
| Edges are **added** over time and you ask "connected now?" | [Union-Find](07-union-find.md) | It merges groups quickly. It does not tell you which edge is critical. |
| Only "is there a cycle?" or "which edge closed the first cycle?" | [Cycle detection](05-cycle-detection-and-bipartite.md) or [Union-Find](07-union-find.md) | You need one yes or no, not a verdict for every edge. |
| "fewest edges to remove to separate s from t", and it may be many | [Network flow](15-network-flow.md) | Bridges only answer whether **one** edge is enough. |
| "fewest edges to remove to split the graph anywhere", and it may be many | [Cuts and general matching](19-cuts-and-general-matching.md) | This is the global minimum cut. |
| "cheapest set of roads that connects everything" | [Minimum spanning tree](11-minimum-spanning-tree.md) | You choose edges by cost. Nothing is being removed. |
| "shortest bridge between two islands" | [BFS shortest path patterns](04-bfs-shortest-path-patterns.md) | Here "bridge" means cells that you add. It is a distance question. |
| "use every road exactly once" | [Euler paths](14-euler-and-hamiltonian-paths.md) | The famous Konigsberg bridges puzzle is about walks, not about cut edges. |

## 1. The idea in plain English

Think of towns joined by roads. If one road is closed for repair, can everyone still drive everywhere? If not, that road is critical. If a whole town is closed, can all the **other** towns still reach each other? If not, that town is critical.

Here is the example graph for this chapter.

```text
  0               4
  | \             | \
  |  \            |  \
  2---1 --------- 3---5
```

- Close road `1-3`. Towns 0, 1, 2 can no longer reach towns 3, 4, 5. So `1-3` is a **bridge**. It is the only one.
- Close any road inside a triangle. You can drive the other way round. So it is not a bridge.
- Close town 1. Towns 0 and 2 are cut off from 3, 4, 5. So 1 is an **articulation point**.
- Close town 3. Towns 4 and 5 are cut off from the rest. So 3 is one too.

In short: a road is safe when there is a **second way around** it. The method searches for that way.

The slow method removes one edge, runs a search, puts the edge back, and repeats. That costs O(E * (V + E)). With 100,000 edges, it means billions of steps. We want one search.

## 2. The DFS tree

Run a DFS from node 0. Visit neighbors in the order in which the edges are listed: `0-1, 1-2, 2-0, 1-3, 3-4, 4-5, 5-3`. Keep only the edges that led to a new node. They form a tree, called the **DFS tree**.

```text
0
|
1
|\
| 2          2 also has an edge up to 0
|
3
|
4
|
5            5 also has an edge up to 3
```

- A **tree edge** is an edge that DFS used to discover a new node.
- An **ancestor** of a node is any node on the tree path from the start node (the **root**) down to it, not counting the node itself.
- The **subtree** of `u` is `u` plus everything discovered below it.
- A **back edge** is a non-tree edge that goes from a node to one of its ancestors. Here: `2-0` and `5-3`.

**The fact that makes everything work:** in an undirected graph, every non-tree edge is a back edge. No edge joins two different branches.

Why? Take an edge `a-b`, and say DFS reaches `a` first. To **finish** a node is to check all its edges and return from it. DFS cannot finish `a` while its neighbor `b` is still unvisited. So `b` is discovered before `a` is finished, which puts `b` in the subtree of `a`. So `a` is an ancestor of `b`.

So a subtree has only two kinds of connection to the outside: the tree edge to its parent, and back edges to higher ancestors. To know whether a subtree can be cut off, you only need to know **how high its back edges reach**.

## 3. Discovery time and low value, by hand

- `disc[u]`, the **discovery time**: a counter 0, 1, 2, ... given to nodes in the order DFS first reaches them. An ancestor always has a smaller `disc`. So among the ancestors of a node, smaller means higher in the tree.
- `low[u]`, the **low value**: the smallest `disc` among `u` itself and all nodes that a back edge from the subtree of `u` leads to. In words: the highest place this subtree can reach with its own back edges.

Three rules compute it:

1. When you enter `u`: `low[u] = disc[u]`.
2. After a tree child `v` is finished: `low[u] = min(low[u], low[v])`, because whatever the child's subtree reaches, your subtree reaches.
3. For a back edge from `u` to `x`: `low[u] = min(low[u], disc[x])`.

The edge you arrived by is not a back edge. Skip it. In the trace below, sections 4 and 5 explain the tests in the Verdict column.

| Step | What happens | Update | Verdict |
|---|---|---|---|
| 1 | Enter 0 | `disc[0] = low[0] = 0` | |
| 2 | Go 0 to 1 | `disc[1] = low[1] = 1` | |
| 3 | Go 1 to 2 | `disc[2] = low[2] = 2` | |
| 4 | At 2, edge to visited 0 | `low[2] = min(2, disc[0]) = 0` | |
| 5 | Return from 2 to 1 | `low[1] = min(1, 0) = 0` | `low[2] > disc[1]` means `0 > 1`, which is false: no bridge |
| 6 | Go 1 to 3 | `disc[3] = low[3] = 3` | |
| 7 | Go 3 to 4 | `disc[4] = low[4] = 4` | |
| 8 | Go 4 to 5 | `disc[5] = low[5] = 5` | |
| 9 | At 5, edge to visited 3 | `low[5] = min(5, disc[3]) = 3` | |
| 10 | Return from 5 to 4 | `low[4] = min(4, 3) = 3` | `3 > 4` is false: no bridge. `3 >= 4` is false: this child does not make 4 critical |
| 11 | Return from 4 to 3 | `low[3] = min(3, 3) = 3` | `3 > 3` is false: no bridge. `3 >= 3` is true: **3 is an articulation point** |
| 12 | At 3, edge to visited 5 | `low[3] = min(3, disc[5]) = 3` | no change |
| 13 | Return from 3 to 1 | `low[1] = min(0, 3) = 0` | `3 > 1`: **`1-3` is a bridge**. `3 >= 1`: **1 is an articulation point** |
| 14 | Return from 1 to 0 | `low[0] = min(0, 0) = 0` | `0 > 0` is false: no bridge. 0 is the root with 1 child: not critical |
| 15 | At 0, edge to visited 2 | `low[0] = min(0, disc[2]) = 0` | no change |

| Node | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| `disc` | 0 | 1 | 2 | 3 | 4 | 5 |
| `low` | 0 | 0 | 0 | 3 | 3 | 3 |

In steps 12 and 15 you see a back edge from its upper end. It never changes anything, because the node below has a larger `disc`.

## 4. The bridge rule

Let `u-v` be a tree edge, with `v` the child.

> `u-v` is a bridge **exactly when** `low[v] > disc[u]`.

- **If `low[v] <= disc[u]`, it is not a bridge.** Some back edge from the subtree of `v` reaches `u` or an ancestor of `u`. So there is a second way from `v` up to `u` that does not use the edge `u-v`.
- **If `low[v] > disc[u]`, it is a bridge.** No back edge from the subtree of `v` reaches `u` or higher. By the fact in section 2, there are no sideways edges either. So `u-v` is the only connection between that subtree and the rest.

A back edge is never a bridge, because the tree path already joins its two ends.

## 5. The articulation rule and the root

Now you remove the **node** `u`, not just one edge. Reaching `u` itself no longer helps, because `u` is gone. A child's subtree survives only if it reaches **strictly above** `u`.

> A node `u` that is not the root is an articulation point **exactly when** it has a tree child `v` with `low[v] >= disc[u]`.

- **If such a child exists:** nothing in the subtree of `v` reaches above `u`. Removing `u` cuts that subtree off from the parent of `u`.
- **If every child has `low[v] < disc[u]`:** each child's subtree has a back edge to an ancestor of `u`. That edge survives. So every child subtree stays joined to the part above `u`. That part holds together through its own tree edges, so nothing splits.

**The root is special.** Nothing in its component has a smaller `disc`, so `low[v] >= disc[root]` is true for every child. So the rule above would always say yes. Use this instead:

> The root is an articulation point **exactly when** it has 2 or more tree children.

With two or more children, no edge joins their subtrees (no sideways edges), so removing the root separates them. With one child, what remains is that child's subtree, which its tree edges hold together. With no child, the root is alone.

Count **tree children**, not neighbors:

```text
Triangle, start at 0        Path 1 - 0 - 2, start at 0

      0                            0
     / \                          / \
    1---2                        1   2

DFS tree: 0 -> 1 -> 2       DFS tree: 0 -> 1 and 0 -> 2
0 has 2 neighbors           0 has 2 tree children
but only 1 tree child       0 IS an articulation point
0 is NOT critical
```

| | Bridge | Articulation point |
|---|---|---|
| What you remove | one edge `u-v` | the node `u` and all its edges |
| Test for a tree child `v` | `low[v] > disc[u]` | `low[v] >= disc[u]` |
| Root | no special case | needs 2 or more tree children |

## 6. Parallel edges

**Parallel edges** are two or more edges between the same pair of nodes, such as two cables between two servers. Cutting one cable leaves the other, so neither is a bridge.

So in code, each adjacency entry is a pair: the neighbor and the **edge number** (the position of the edge in the input). The search skips only the number of the edge it arrived by.

```text
0 ===== 1        edge 0 joins 0 and 1, edge 1 also joins 0 and 1
```

| Skip rule at node 1 | Edges used at 1 | `low[1]` | Is `low[1] > disc[0] = 0`? |
|---|---|---|---|
| Wrong: skip every edge to the parent **node** | none | 1 | yes: reports a bridge |
| Right: skip only edge number 0 | edge 1 is a back edge to 0 | 0 | no: no bridge |

If the problem promises that there are no repeated edges, both rules work. The edge number rule is always safe, so learn that one.

A **self-loop** (an edge from a node to itself) changes no `low` value, so it needs no special code here.

## 7. Biconnected components: the idea

A graph is **biconnected** if it is connected and has no articulation point. A single edge with its two ends counts too. A **biconnected component**, also called a **block**, is a biconnected part that cannot be made any larger.

```text
Example graph:   block A = {0-1, 1-2, 2-0}
                 block B = {1-3}              a bridge is a block of one edge
                 block C = {3-4, 4-5, 5-3}
```

- Every edge (self-loops aside) belongs to **exactly one** block.
- A node can belong to several blocks. Those nodes are exactly the articulation points (1 and 3).
- So blocks are groups of **edges**, not groups of nodes.

A related idea is the **2-edge-connected component**: what stays together after you delete all bridges. These are groups of **nodes**, and each node is in exactly one. The two ideas differ when two triangles share a node:

```text
    0       3
   / \     / \          blocks:                     2  (one per triangle)
  1---- 2 ----4         2-edge-connected components: 1  (there is no bridge)
```

Here the edges are `0-1, 1-2, 2-0, 2-3, 3-4, 4-2`. Node 2 is an articulation point. Problem P4 builds the blocks.

## 8. Solved problems

### P1. Critical Connections in a Network ([LeetCode 1192](https://leetcode.com/problems/critical-connections-in-a-network/), Hard)

**Problem:** `n` servers are joined by two-way connections, and all servers can reach each other. Return every connection whose removal would stop some server from reaching another. Limits: `n` and the number of connections are at most 100,000, with no repeated connections.

**Example:** `n = 4`, `connections = [[0,1],[1,2],[2,0],[1,3]]` gives `[[1,3]]`. The other three connections form a triangle, so each has a way around.

**Pattern:** Bridges and articulation points

**How to recognize it:** The network is undirected. "Critical connection" is defined as an edge whose removal disconnects something. That is the definition of a bridge. You need all of them, and the limits rule out testing one edge at a time.

**Brute force:** Remove each edge and run a DFS to see whether everything is still reachable. O(E * (V + E)) time, which is about 20 billion steps at the limits.

**Key idea:** A tree edge `u-v` is a bridge when the subtree of `v` has no back edge to `u` or higher, which means `low[v] > disc[u]`.

**Dry run:** on the example. Edges are numbered 0 to 3 in input order.

| Step | What happens | `disc` | `low` after the step | Bridge? |
|---|---|---|---|---|
| 1 | Enter 0 | `disc[0] = 0` | `low[0] = 0` | |
| 2 | Edge 0: go to 1 | `disc[1] = 1` | `low[1] = 1` | |
| 3 | Edge 1: go to 2 | `disc[2] = 2` | `low[2] = 2` | |
| 4 | Edge 2: from 2, back to 0 | | `low[2] = 0` | |
| 5 | Return to 1 | | `low[1] = 0` | `0 > 1` no |
| 6 | Edge 3: go to 3 | `disc[3] = 3` | `low[3] = 3` | |
| 7 | Return to 1 | | `low[1] = 0` | `3 > 1` **yes: 1-3** |
| 8 | Return to 0 | | `low[0] = 0` | `0 > 0` no |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<vector<int>> criticalConnections(int n, vector<vector<int>>& connections) {
        graph.assign(n, {});
        for (int id = 0; id < (int)connections.size(); id++) {
            int a = connections[id][0], b = connections[id][1];
            graph[a].push_back({b, id});
            graph[b].push_back({a, id});
        }
        disc.assign(n, -1);  // -1 means not visited
        low.assign(n, 0);
        timer = 0;
        bridges.clear();
        for (int u = 0; u < n; u++) {
            if (disc[u] == -1) dfs(u, -1);
        }
        return bridges;
    }

private:
    vector<vector<pair<int, int>>> graph;  // {neighbor, edge number}
    vector<int> disc, low;
    vector<vector<int>> bridges;
    int timer = 0;

    void dfs(int u, int parentEdge) {
        disc[u] = low[u] = timer++;
        for (auto [v, id] : graph[u]) {
            if (id == parentEdge) continue;  // the road we came by is not a second way
            if (disc[v] == -1) {
                dfs(v, id);
                low[u] = min(low[u], low[v]);
                if (low[v] > disc[u]) bridges.push_back({u, v});  // v's subtree cannot get around
            } else {
                low[u] = min(low[u], disc[v]);
            }
        }
    }
};

// The answer may come in any order, so put it in one fixed form before comparing.
set<pair<int, int>> solve(int n, vector<vector<int>> edges) {
    Solution solution;
    set<pair<int, int>> result;
    for (auto& e : solution.criticalConnections(n, edges)) result.insert(minmax(e[0], e[1]));
    return result;
}

int main() {
    using Edges = set<pair<int, int>>;
    assert(solve(4, {{0, 1}, {1, 2}, {2, 0}, {1, 3}}) == (Edges{{1, 3}}));
    assert(solve(2, {{0, 1}}) == (Edges{{0, 1}}));  // smallest input
    assert(solve(2, {{0, 1}, {1, 0}}) == Edges{});  // parallel edges
    assert(solve(6, {{0, 1}, {1, 2}, {2, 0}, {1, 3}, {3, 4}, {4, 5}, {5, 3}}) == (Edges{{1, 3}}));
    assert(solve(4, {{0, 1}, {1, 2}, {2, 3}}) == (Edges{{0, 1}, {1, 2}, {2, 3}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(V + E) time, because DFS enters each node once and looks at each edge twice. O(V + E) space for the graph, the two arrays and a recursion stack up to V deep.

**Edge cases:** a single connection; a graph that is one big cycle (no bridge); a long chain (every edge is a bridge, and the recursion is `n` deep).

**Follow-up:** "For each bridge, how many pairs of servers lose contact?" Return the subtree size from the DFS. If the subtree of `v` has `s` nodes and the graph is connected, the answer is `s * (n - s)`. Use `long long`. Another follow-up is "avoid recursion". Then keep your own stack. For each node, store the edge you came by and the next neighbor to try. Do the parent update and the bridge test when you pop a node.

### P2. Articulation points (Classic, Hard)

**Problem:** Given an undirected graph with `n` nodes and a list of edges, return all articulation points in increasing order. The graph may be disconnected.

**Example:** `n = 6`, edges `0-1, 1-2, 2-0, 1-3, 3-4, 4-5, 5-3` gives `[1, 3]`. This is the graph from section 1.

**Pattern:** Bridges and articulation points

**How to recognize it:** A **node** fails, not an edge. Look for words such as "critical router" or "single point of failure". You need the verdict for every node.

**Brute force:** Remove each node in turn and count the components with a DFS. A node is critical if the count goes up. O(V * (V + E)) time.

**Key idea:** Use the same `disc` and `low` values. A node that is not the root is critical when one child subtree cannot reach above it (`low[v] >= disc[u]`). The root is critical when it has 2 or more tree children.

**Dry run:** the values come from the trace in section 3.

| Node | Tree children | `low` of each child against `disc` of the node | Critical? |
|---|---|---|---|
| 0 (root) | 1 | root rule: only 1 child | no |
| 1 | 2 and 3 | `0 >= 1` no, `3 >= 1` yes | **yes** |
| 2 | none | | no |
| 3 | 4 | `3 >= 3` yes | **yes** |
| 4 | 5 | `3 >= 4` no | no |
| 5 | none | | no |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct CutNodeSearch {
    vector<vector<pair<int, int>>> graph;  // {neighbor, edge number}
    vector<int> disc, low;
    vector<bool> isCut;  // a flag, so a node with several cut-off children is listed once
    int timer = 0;

    void dfs(int u, int parentEdge) {
        disc[u] = low[u] = timer++;
        bool isRoot = (parentEdge == -1);
        int children = 0;  // tree children, not neighbors
        for (auto [v, id] : graph[u]) {
            if (id == parentEdge) continue;
            if (disc[v] == -1) {
                children++;
                dfs(v, id);
                low[u] = min(low[u], low[v]);
                if (!isRoot && low[v] >= disc[u]) isCut[u] = true;  // v cannot get above u
            } else {
                low[u] = min(low[u], disc[v]);  // disc, not low: we may not travel through v
            }
        }
        if (isRoot && children >= 2) isCut[u] = true;  // nothing else joins its subtrees
    }
};

vector<int> articulationPoints(int n, const vector<vector<int>>& edges) {
    CutNodeSearch search;
    search.graph.resize(n);
    for (int id = 0; id < (int)edges.size(); id++) {
        int a = edges[id][0], b = edges[id][1];
        search.graph[a].push_back({b, id});
        search.graph[b].push_back({a, id});
    }
    search.disc.assign(n, -1);
    search.low.assign(n, 0);
    search.isCut.assign(n, false);
    for (int u = 0; u < n; u++) {
        if (search.disc[u] == -1) search.dfs(u, -1);  // each component gets its own root
    }
    vector<int> result;
    for (int u = 0; u < n; u++) {
        if (search.isCut[u]) result.push_back(u);
    }
    return result;
}

// Simple model: count the components after deleting one node (-1 deletes nothing).
int countParts(int n, const vector<vector<int>>& edges, int removed) {
    vector<int> label(n);
    iota(label.begin(), label.end(), 0);
    for (int round = 0; round < n; round++) {
        for (auto& e : edges) {
            if (e[0] == removed || e[1] == removed) continue;
            label[e[0]] = label[e[1]] = min(label[e[0]], label[e[1]]);
        }
    }
    set<int> parts;
    for (int u = 0; u < n; u++) {
        if (u != removed) parts.insert(label[u]);
    }
    return parts.size();
}

int main() {
    using V = vector<int>;
    assert(articulationPoints(6, {{0, 1}, {1, 2}, {2, 0}, {1, 3}, {3, 4}, {4, 5}, {5, 3}}) == (V{1, 3}));
    assert(articulationPoints(1, {}) == V{});  // one node
    assert(articulationPoints(2, {{0, 1}}) == V{});  // one edge
    assert(articulationPoints(3, {{0, 1}, {1, 2}, {2, 0}}) == V{});  // root in a cycle
    assert(articulationPoints(3, {{1, 0}, {0, 2}}) == V{0});  // root with 2 children
    assert(articulationPoints(5, {{0, 1}, {1, 2}, {2, 0}, {2, 3}, {3, 4}, {4, 2}}) == V{2});
    assert(articulationPoints(6, {{0, 1}, {1, 2}, {3, 4}, {4, 5}}) == (V{1, 4}));  // disconnected
    mt19937 rng(11);
    for (int test = 0; test < 400; test++) {
        int n = 2 + rng() % 6;
        vector<vector<int>> edges(rng() % 10);
        for (auto& e : edges) {
            int a = rng() % n;
            e = {a, (int)((a + 1 + rng() % (n - 1)) % n)};
        }
        V expected;
        for (int u = 0; u < n; u++) {
            if (countParts(n, edges, u) > countParts(n, edges, -1)) expected.push_back(u);
        }
        assert(articulationPoints(n, edges) == expected);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(V + E) time for one DFS over everything. O(V + E) space for the graph, the arrays and the recursion stack.

**Edge cases:** an isolated node (never critical); a graph that is just one edge (neither end is critical); a root with many neighbors but one tree child.

**Follow-up:** "Into how many parts does the component of `u` break when `u` is removed?" For a node that is not the root, it is 1 (the part above) plus the number of children with `low[v] >= disc[u]`. For the root, it is the number of tree children. A root with no child leaves 0 parts.

### P3. Minimum Number of Days to Disconnect Island ([LeetCode 1568](https://leetcode.com/problems/minimum-number-of-days-to-disconnect-island/), Hard)

**Problem:** A grid holds land (1) and water (0). An island is a group of land cells joined up, down, left or right. The grid counts as connected only if it has exactly one island. Each day you may turn one land cell into water. Return the fewest days needed to make the grid not connected. Both sides of the grid are at most 30.

**Example:** `grid = [[0,1,1,0],[0,1,1,0],[0,0,0,0]]` gives `2`. The island is a 2 by 2 square, and removing any one cell leaves it in one piece.

**Pattern:** Bridges and articulation points

**How to recognize it:** Turning land into water removes a **node**: each land cell is a node, and neighbor cells share an edge. "Fewest days to disconnect" asks for the fewest node removals. In a grid that number is tiny (see the key idea), so the real question is whether **one** removal is enough: is there an articulation point?

**Brute force:** First count the islands. Then remove each land cell, count again, and put it back. That is O((rows * cols)^2). With at most 900 cells it is fast enough here, so say that. The method below stays linear on a much larger grid.

**Key idea:** The answer is never more than 2. Take the leftmost cell of the top row of the island. Its only possible land neighbors are to the right and below. Remove those neighbors, and the corner cell is cut off from all other land. This splits the island unless there is no other land. In that case the island had at most 3 cells:

- 1 cell: removing it leaves 0 islands, so the answer is 1.
- 2 cells: removing one leaves 1 island, and removing both leaves 0. The answer is 2.
- 3 cells in an L shape or a line: the middle cell splits them, so the answer is 1.

So only three answers exist:

| Situation | Answer |
|---|---|
| The island count is not 1 (including no land) | 0 |
| Exactly 1 land cell, or some cell is an articulation point | 1 |
| Anything else | 2 |

**Dry run:** on the example. Name the cells `A = (0,1)`, `B = (0,2)`, `C = (1,1)`, `D = (1,2)`. The search tries down, up, right, left.

| Cell | `disc` | final `low` | Tree child | Does the child make it critical? |
|---|---|---|---|---|
| A (root) | 0 | 0 | C | root with 1 child: no |
| C | 1 | 0 | D | `low[D] = 0 >= 1` no |
| D | 2 | 0 | B | `low[B] = 0 >= 2` no |
| B | 3 | 0 (back edge to A) | none | |

There is one island, with 4 cells and no critical cell, so the answer is 2.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minDays(vector<vector<int>>& grid) {
        rows = grid.size();
        cols = grid[0].size();
        disc.assign(rows * cols, -1);
        low.assign(rows * cols, 0);
        timer = 0;
        hasCutCell = false;
        int islands = 0;
        for (int cell = 0; cell < rows * cols; cell++) {
            if (grid[cell / cols][cell % cols] == 1 && disc[cell] == -1) {
                islands++;
                dfs(grid, cell, -1);
            }
        }
        if (islands != 1) return 0;
        if (timer == 1) return 1;  // timer is now the number of land cells
        return hasCutCell ? 1 : 2;
    }

private:
    int rows = 0, cols = 0, timer = 0;
    bool hasCutCell = false;
    vector<int> disc, low;

    void dfs(const vector<vector<int>>& grid, int u, int parent) {
        disc[u] = low[u] = timer++;
        int children = 0;
        const int dr[4] = {1, -1, 0, 0}, dc[4] = {0, 0, 1, -1};
        for (int d = 0; d < 4; d++) {
            int r = u / cols + dr[d], c = u % cols + dc[d];
            if (r < 0 || r >= rows || c < 0 || c >= cols || grid[r][c] == 0) continue;
            int v = r * cols + c;
            if (v == parent) continue;  // a grid has no parallel edges, so the node is enough
            if (disc[v] == -1) {
                children++;
                dfs(grid, v, u);
                low[u] = min(low[u], low[v]);
                if (parent != -1 && low[v] >= disc[u]) hasCutCell = true;
            } else {
                low[u] = min(low[u], disc[v]);
            }
        }
        if (parent == -1 && children >= 2) hasCutCell = true;
    }
};

int solve(vector<vector<int>> grid) {
    Solution solution;
    return solution.minDays(grid);
}

int main() {
    assert(solve({{0, 1, 1, 0}, {0, 1, 1, 0}, {0, 0, 0, 0}}) == 2);
    assert(solve({{1, 1}}) == 2);  // two cells
    assert(solve({{1}}) == 1);  // one cell
    assert(solve({{0, 0}}) == 0);  // no land
    assert(solve({{1, 0, 1}}) == 0);  // already two islands
    assert(solve({{1, 1, 1}}) == 1);  // the middle cell
    assert(solve({{1, 1, 1}, {1, 0, 1}, {1, 1, 1}}) == 2);  // a ring
    assert(solve({{1, 1, 0, 0}, {1, 1, 1, 1}, {0, 0, 1, 1}}) == 1);  // two squares, one link
    cout << "All tests passed\n";
}
```

**Complexity:** O(rows * cols) time, because each cell is entered once and looks at 4 neighbors. O(rows * cols) space for the two arrays and the recursion stack.

**Edge cases:** no land; one or two cells; two or more islands at the start.

**Follow-up:** "What if the grid is 2000 by 2000?" The algorithm is still linear, but the recursion can be millions of calls deep and overflow the stack. Rewrite the DFS with your own stack.

### P4. Biconnected components (Classic, Advanced)

**Problem:** Given `n` nodes and a list of undirected edges with no self-loops, split the edges into biconnected components (blocks). Return each block as a list of edge numbers.

**Example:** For the graph of section 1, with edges `0-1, 1-2, 2-0, 1-3, 3-4, 4-5, 5-3` numbered 0 to 6, the blocks are `{0,1,2}`, `{3}` and `{4,5,6}`.

**Pattern:** Bridges and articulation points

**How to recognize it:** The question wants the **groups** that survive any single node failure, or says "two edges lie on a common simple cycle". (A simple cycle repeats no node.) Two different edges are in the same block exactly when such a cycle contains both.

**Key idea:** Keep a stack of edges. Push each tree edge and each back edge as DFS meets it. When a child `v` of `u` returns with `low[v] >= disc[u]`, the subtree of `v` cannot get above `u`. So the tree edge `u-v` and the edges above it on the stack form one block. Pop them. The root needs no special case: every root child passes this test, and each one closes its own block.

**Dry run:** on the example.

| Event | Edge stack afterwards (top on the right) | Block popped |
|---|---|---|
| Tree edges 0-1, 1-2, back edge 2-0 | `0-1, 1-2, 2-0` | |
| 2 returns to 1: `0 >= 1` no | same | |
| Tree edges 1-3, 3-4, 4-5, back edge 5-3 | `0-1, 1-2, 2-0, 1-3, 3-4, 4-5, 5-3` | |
| 5 returns to 4: `3 >= 4` no | same | |
| 4 returns to 3: `3 >= 3` yes | `0-1, 1-2, 2-0, 1-3` | `5-3, 4-5, 3-4` |
| 3 returns to 1: `3 >= 1` yes | `0-1, 1-2, 2-0` | `1-3` |
| 1 returns to 0: `0 >= 0` yes | empty | `2-0, 1-2, 0-1` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct BlockSearch {
    vector<vector<pair<int, int>>> graph;  // {neighbor, edge number}
    vector<int> disc, low, edgeStack;
    vector<vector<int>> blocks;
    int timer = 0;

    void dfs(int u, int parentEdge) {
        disc[u] = low[u] = timer++;
        for (auto [v, id] : graph[u]) {
            if (id == parentEdge) continue;
            if (disc[v] == -1) {
                edgeStack.push_back(id);
                dfs(v, id);
                low[u] = min(low[u], low[v]);
                if (low[v] >= disc[u]) {  // everything from edge id upwards is one block
                    blocks.push_back({});
                    int top = -1;
                    while (top != id) {
                        top = edgeStack.back();
                        edgeStack.pop_back();
                        blocks.back().push_back(top);
                    }
                }
            } else if (disc[v] < disc[u]) {  // seen from the lower end only, so pushed once
                edgeStack.push_back(id);
                low[u] = min(low[u], disc[v]);
            }
        }
    }
};

vector<vector<int>> biconnectedComponents(int n, const vector<vector<int>>& edges) {
    BlockSearch search;
    search.graph.resize(n);
    for (int id = 0; id < (int)edges.size(); id++) {
        int a = edges[id][0], b = edges[id][1];
        search.graph[a].push_back({b, id});
        search.graph[b].push_back({a, id});
    }
    search.disc.assign(n, -1);
    search.low.assign(n, 0);
    for (int u = 0; u < n; u++) {
        if (search.disc[u] == -1) search.dfs(u, -1);
    }
    return search.blocks;
}

using Groups = set<set<int>>;

Groups solve(int n, const vector<vector<int>>& edges) {
    Groups result;
    for (auto& block : biconnectedComponents(n, edges)) result.insert(set<int>(block.begin(), block.end()));
    return result;
}

bool connectedWithout(int n, const vector<vector<int>>& edges, int from, int to, int removed) {
    vector<int> seen(n, 0);
    seen[from] = 1;
    for (int round = 0; round < n; round++) {
        for (auto& e : edges) {
            if (e[0] != removed && e[1] != removed && (seen[e[0]] || seen[e[1]])) seen[e[0]] = seen[e[1]] = 1;
        }
    }
    return seen[to];
}

// Simple model: edges v-a and v-b share a block if a can still reach b after v is deleted.
Groups slow(int n, const vector<vector<int>>& edges) {
    int m = edges.size();
    vector<int> group(m);
    iota(group.begin(), group.end(), 0);
    for (int i = 0; i < m; i++) {
        for (int j = 0; j < m; j++) {
            for (int v : edges[i]) {
                if (i == j || (v != edges[j][0] && v != edges[j][1])) continue;
                int a = edges[i][0] ^ edges[i][1] ^ v;  // the other end of edge i
                int b = edges[j][0] ^ edges[j][1] ^ v;
                if (connectedWithout(n, edges, a, b, v)) replace(group.begin(), group.end(), int(group[j]), int(group[i]));
            }
        }
    }
    map<int, set<int>> members;
    for (int i = 0; i < m; i++) members[group[i]].insert(i);
    Groups result;
    for (auto& entry : members) result.insert(entry.second);
    return result;
}

int main() {
    assert(solve(6, {{0, 1}, {1, 2}, {2, 0}, {1, 3}, {3, 4}, {4, 5}, {5, 3}}) == (Groups{{0, 1, 2}, {3}, {4, 5, 6}}));
    assert(solve(3, {}) == Groups{});  // no edges, no blocks
    assert(solve(3, {{0, 1}, {1, 2}}) == (Groups{{0}, {1}}));  // each bridge alone
    assert(solve(2, {{0, 1}, {1, 0}}) == (Groups{{0, 1}}));  // parallel edges
    assert(solve(5, {{0, 1}, {1, 2}, {2, 0}, {2, 3}, {3, 4}, {4, 2}}) == (Groups{{0, 1, 2}, {3, 4, 5}}));
    mt19937 rng(23);
    for (int test = 0; test < 300; test++) {
        int n = 2 + rng() % 5;
        vector<vector<int>> edges(rng() % 9);
        for (auto& e : edges) {
            int a = rng() % n;
            e = {a, (int)((a + 1 + rng() % (n - 1)) % n)};
        }
        assert(solve(n, edges) == slow(n, edges));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(V + E) time, because every edge is pushed once and popped once. O(V + E) space.

**Edge cases:** an isolated node belongs to no block here, because blocks are made of edges; parallel edges share a block; the code never pushes a self-loop.

**Follow-up:** "Which nodes lie on every route from `a` to `b`?" Say `a` and `b` are different and connected. Build the **block-cut tree**: one tree node for each block and one for each articulation point, with a link when the block contains the point. It has no cycle. Walk the tree path from `a` to `b` (a node that is not an articulation point is found at its only block). The answer is `a`, `b` and the articulation points on that path.

## Common pitfalls

1. **Using `low[v]` for a back edge:** `low[u] = min(low[u], low[v])` on an already visited `v`. This lets the path travel **through** `v`, which may be the node you remove. In the two-triangle graph of section 7, it hides articulation point 2. Fix: use `disc[v]`.
2. **Skipping the parent node instead of the parent edge.** With two cables between the same servers, both are skipped, and a safe pair is reported as a bridge. Fix: pass the edge number.
3. **Mixing up `>` and `>=`.** Bridges use `low[v] > disc[u]`. Articulation points use `low[v] >= disc[u]`. With `>=` for bridges, edges inside cycles are reported.
4. **Forgetting the root rule.** Without it, every root that has a child is reported. Count tree children, not neighbors.
5. **Starting only at node 0.** In a disconnected graph the other components are never searched. Loop over all nodes.
6. **Listing an articulation point several times.** A node can pass the test once for each child. Set a flag, and collect the flags at the end.
7. **Pushing a back edge from both ends.** Its upper end sees it later, maybe after its block was popped. Then it lands in a second block. Push it only when `disc[v] < disc[u]`.

## Practice list

- [ ] [Find if Path Exists in Graph](https://leetcode.com/problems/find-if-path-exists-in-graph/) (LeetCode 1971, Easy): warm up by building an undirected graph and running one DFS.
- [ ] [Number of Provinces](https://leetcode.com/problems/number-of-provinces/) (LeetCode 547, Medium): count the DFS roots.
- [ ] [Number of Operations to Make Network Connected](https://leetcode.com/problems/number-of-operations-to-make-network-connected/) (LeetCode 1319, Medium): you need enough cables in total, then count the components.
- [ ] [Redundant Connection](https://leetcode.com/problems/redundant-connection/) (LeetCode 684, Medium): the answer is the last edge in the input that is not a bridge. Then compare with Union-Find.
- [ ] [Disconnect Path in a Binary Matrix by at Most One Flip](https://leetcode.com/problems/disconnect-path-in-a-binary-matrix-by-at-most-one-flip/) (LeetCode 2556, Medium): moves go only right and down, so `low` values do not apply. Look for two routes that share no middle cell.
- [ ] [Minimize Malware Spread](https://leetcode.com/problems/minimize-malware-spread/) (LeetCode 924, Hard): work with component sizes and the number of infected nodes in each.
- [ ] [Minimize Malware Spread II](https://leetcode.com/problems/minimize-malware-spread-ii/) (LeetCode 928, Hard): now the node is removed with its edges. Try each removal first, then think about DFS subtrees.
- [ ] [Find Critical and Pseudo-Critical Edges in Minimum Spanning Tree](https://leetcode.com/problems/find-critical-and-pseudo-critical-edges-in-minimum-spanning-tree/) (LeetCode 1489, Hard): for each group of equal weights, find bridges among the merged components. Parallel edges appear.

## Interview questions

<details>
<summary><strong>Q1. Why is the bridge test strict (&gt;) and the articulation test not (&gt;=)?</strong></summary>

For a bridge I remove only the edge `u-v`, so a back edge from the subtree of `v` to `u` itself is a second way around. For an articulation point I remove `u`, so reaching `u` is useless. The subtree has to reach strictly above `u`, and `low[v] >= disc[u]` says that it cannot.

</details>

<details>
<summary><strong>Q2. Why does the root need its own rule?</strong></summary>

Every child satisfies `low[v] >= disc[root]`, so the normal test tells us nothing. No edge joins the subtrees of different children. So removing the root splits the graph exactly when the root has at least two tree children.

</details>

<details>
<summary><strong>Q3. What happens with two cables between the same two servers?</strong></summary>

Neither cable is a bridge, because the other one still connects the servers. So I store an edge number in the adjacency list and skip only the exact edge I arrived by. The second cable then acts as a back edge and lowers `low`. Parallel edges can change which edges are bridges, but never which nodes are articulation points.

</details>

<details>
<summary><strong>Q4. A connected network has some bridges. How many links must you add so that none is left?</strong></summary>

I remove the bridges, shrink each remaining connected piece to one node, and put the bridges back. The result is a tree, called the bridge tree. If it has only one node, the answer is 0. Otherwise, with `L` leaves, the answer is `(L + 1) / 2` using integer division, because one new link can fix at most two leaves, and the leaves can be paired so that this is enough. This assumes that a second link between the same two servers is allowed.

</details>
