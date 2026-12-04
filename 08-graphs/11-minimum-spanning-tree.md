# Minimum Spanning Trees

> **Level:** Intermediate · **Priority:** T1 · **Time:** 240 min · **Read first:** [Union-Find](07-union-find.md), [Heaps and priority queues from zero](../07-trees/11-heap-from-zero.md) · **Next:** [Strongly connected components](12-strongly-connected-components.md)

A minimum spanning tree connects every node of a graph at the least total cost. This chapter teaches why a greedy choice is safe here, three algorithms that use it, and how to recognize the problems that hide it.

## Quick revision

- A **spanning tree** connects all V nodes with exactly V - 1 edges and has no cycle. A **minimum spanning tree (MST)** has the smallest total weight. This is for **undirected** graphs.
- Signal: "connect everything at the minimum total cost".
- **Cut property:** split the nodes into two sides. A cheapest edge between the sides belongs to some MST. If it is strictly the cheapest, it belongs to every MST.
- **Cycle property:** an edge that is strictly the heaviest on some cycle belongs to no MST.
- **Kruskal:** sort the edges. Take an edge if it joins two different groups ([Union-Find](07-union-find.md)). O(E log E).
- **Prim:** grow one tree. Always add the cheapest edge that leaves it. With a heap it is O(E log E).
- **Dense Prim:** no heap, O(V^2). Use it when almost every pair is an edge, for example points on a plane.
- **Boruvka:** in each round, every group picks its cheapest outgoing edge. There are O(log V) rounds.
- Fewer than V - 1 edges chosen means the graph is **not connected**.
- All weights different means the MST is **unique**.
- "A node can pay alone or connect to another" means: add a **virtual node**.
- The MST path between two nodes also makes the **largest edge** on the way as small as possible. It is **not** a shortest path.
- Stop Kruskal when k groups remain to split the nodes into k clusters. Sort from heavy to light for a **maximum** spanning tree.
- A **critical** edge is in every MST. A **pseudo-critical** edge is in some MSTs but not all.
- A second-best spanning tree is one **swap** away from an MST.

## How to recognize it

Ask these four questions. If all four answers are yes, use a minimum spanning tree.

1. Can you see the items as nodes, and the possible links as edges with a cost?
2. Does each link work in both directions?
3. Do you choose which links to build, and pay once for each chosen link?
4. Must the chosen links connect everything (or leave exactly k groups), with the smallest total cost?

| Words in the problem | What they tell you |
|---|---|
| "connect all cities / computers / houses with minimum cost" | Plain MST |
| "the cost to connect any two points is ..." | Every pair is an edge: dense Prim |
| "minimum cost so that there is a path between every pair" | The chosen links form a spanning tree (when costs are not negative) |
| "some links already exist" | Join them first at cost 0 |
| "build a well here, or lay a pipe to another house" | Virtual node |
| "split into k clusters, as far apart as possible" | Kruskal, and stop at k groups |
| "earliest time when everyone is connected" | Add links in time order, as Kruskal does |
| "minimize the largest edge on the way from a to b" | The MST path, or any [minimax method](08-dijkstra.md) |
| "remove links of the largest total cost, but stay connected" | Keep an MST and remove the rest |
| "keep the most valuable links without a cycle" | Maximum spanning tree: sort from heavy to light |
| "which edges appear in every / some cheapest network" | Critical and pseudo-critical edges |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "cheapest route from a to b" | [Dijkstra](08-dijkstra.md) | An MST makes the total of the whole network small, not the distance between two nodes. |
| "each node must be close to one center" | [Dijkstra](08-dijkstra.md) | You need a tree of shortest paths. It can cost more in total than an MST. |
| Links work in one direction only | [Cuts and graph theory](19-cuts-and-general-matching.md) (minimum arborescence) | Kruskal and Prim can give wrong answers on directed edges. |
| No costs, only "are they connected?" or "how many groups?" | [Union-Find](07-union-find.md) or [DFS](02-bfs-and-dfs.md) | Any spanning tree is as good as any other. |
| Only **some** nodes must be connected, and the others are optional | [Bitmask DP](../09-dynamic-programming/12-bitmask-dp.md) for a few required nodes | This is the Steiner tree problem. It is [NP-hard](../06-recursion-backtracking-greedy/09-np-hard-and-approximation.md) in general. |
| One route that visits every node once, at least cost | [Bitmask DP](../09-dynamic-programming/12-bitmask-dp.md) | A tree may branch. A route may not. |
| "join two sticks, pay the sum of their lengths" | A greedy with a [min-heap](../07-trees/11-heap-from-zero.md) | The cost of a join changes after earlier joins. Edge weights in an MST are fixed. |
| "cheapest set of links whose removal separates a from b" | [Network flow](15-network-flow.md) (minimum cut) | You want to disconnect, not connect. |
| "which link, if it fails, disconnects the network" | [Bridges](13-bridges-and-articulation-points.md) | The network is already fixed. |

## 1. The idea in plain English

A company must connect five offices with network cable. Not every pair of offices can be joined directly. Each possible cable has a price. Every office must be able to reach every other one, maybe through other offices. What is the cheapest set of cables to buy?

```text
        4
  (0)-------(1)
    \       / \
    1\    2/   \5
      \   /     \
       (2)-------(3)
         \   8   /
        10\     /3
           \   /
            (4)
```

Some words first:

- A **graph** is a set of **nodes** (also called vertices) joined by **edges**. Here the offices are nodes and the cables are edges. The price is the **weight** of the edge. V is the number of nodes and E is the number of edges.
- A graph is **undirected** if each edge works both ways.
- A graph is **connected** if you can walk from every node to every other node.
- A **cycle** is a walk that returns to its start and repeats no edge and no other node.
- A **tree** is a connected graph with no cycle.
- A **spanning tree** is a set of edges from the graph that forms a tree and touches every node.

A spanning tree always has **V - 1 edges**. Start with V nodes and no edges, so there are V separate groups. In a tree, no edge closes a cycle. So each edge joins two groups into one. To get from V groups to 1 group you need exactly V - 1 edges.

Why do you want a tree? Suppose the cables you bought contain a cycle. Remove one cable of that cycle. Every office can still reach every other office, the other way round the cycle. With prices of zero or more, removing it never raises the total. With negative prices it can, so check that the question really asks for a tree.

For the offices, the answer is the cables 0-2, 1-2, 3-4 and 1-3, with a total of 1 + 2 + 3 + 5 = **11**.

All the algorithms below are **greedy**: they take one cheap edge at a time and never take it back. Greedy is often wrong in other problems. The next section shows why it is right here.

## 2. Why greedy works: the cut and cycle properties

### The cut property

A **cut** splits the nodes into two sides, and each side has at least one node. An edge **crosses** the cut if its two ends are on different sides.

In the office graph, put {0, 1, 2} on one side and {3, 4} on the other.

```text
side A = {0, 1, 2}     side B = {3, 4}

crossing edges:   1-3 (5)    2-3 (8)    2-4 (10)
```

Any spanning tree must use at least one of these three, or side B is cut off. The cut property says that taking the cheapest one, 1-3, is safe.

> **Cut property:** for any cut, a cheapest crossing edge belongs to some MST.

**Proof (an exchange argument).** Let `e` be a cheapest crossing edge. Take any MST `T` that does not use `e`.

1. Add `e` to `T`. A tree plus one edge has exactly one cycle, and `e` is on it.
2. The cycle goes from side A to side B through `e`. To close, it must come back. So it holds another crossing edge `f`.
3. Remove `f`. The graph is still connected, and it has V - 1 edges again. So it is a spanning tree.
4. `e` is a cheapest crossing edge, so `w(e) <= w(f)`, where `w` means weight. The new tree costs no more than `T`. So it is also an MST, and it uses `e`.

If `e` is **strictly** cheaper than every other crossing edge, step 4 makes a tree cheaper than an MST, which is impossible. So every MST uses `e`.

The algorithms need this in a slightly stronger form. Say you already chose a set of edges that is part of some MST, and none of them crosses the cut. Then a cheapest crossing edge can be added, and the set is still part of some MST. The proof is the same: start from an MST that holds your edges. The removed edge `f` crosses the cut, so it is not one of yours.

### The cycle property

Look at the cycle 0-1-2. Its weights are 4, 2 and 1. The edge 0-1 is the heaviest, and you never need it: 0-2-1 joins the same two nodes with edges that are both cheaper.

> **Cycle property:** if an edge is strictly heavier than every other edge on some cycle, it belongs to no MST.

**Proof.** Suppose an MST uses such an edge `e`. Remove `e`, and the tree falls into two parts. The rest of the cycle still leads from one end of `e` to the other. So some edge `f` of the cycle crosses between the parts. Add `f`. You get a spanning tree with `w(f) < w(e)`, so it is cheaper than an MST. That is impossible.

With ties, the statement is weaker: if `e` is **one of** the heaviest edges on a cycle, **some** MST avoids it.

The cut property tells you which edges to **take**. The cycle property tells you which edges to **throw away**.

## 3. Which algorithm to use

The full code is in the solved problems: [P1 Kruskal](#p1-kruskals-algorithm-classic-medium), [P2 Prim](#p2-prims-algorithm-classic-medium) and [P6 Boruvka](#p6-boruvkas-algorithm-classic-hard).

| | Kruskal | Prim with a heap | Dense Prim | Boruvka |
|---|---|---|---|---|
| Idea | Cheapest edge first, anywhere | Grow one tree | Grow one tree | All groups grow at once |
| Natural input | List of edges | Adjacency list (the neighbors of each node) | Matrix of costs, or points | List of edges |
| Time | O(E log E) | O(E log E) | O(V^2) | O(E log V) on a connected graph |
| Extra tool | Sort and Union-Find | Min-heap | Two arrays | Union-Find |
| Graph not connected | Builds one tree in each part | Stops after the first part | Stops: no next node can be reached | Builds one tree in each part |
| Good at | Sparse graphs (few edges), stopping at k groups | Graphs you explore from node to node | Dense graphs (E close to V^2) | Parallel work, huge hidden edge sets |

How to choose: for a list of edges, use **Kruskal**, which is short to write and to explain. For a complete graph (every pair is an edge), use **dense Prim**, because Kruskal would store and sort all pairs. For an adjacency list, use **Prim with a heap**. For **Boruvka**, know the round idea.

## 4. What else the tree tells you

**The smallest possible largest edge.** Take the MST path between two nodes `u` and `v`. Let `e` be its largest edge. No other path from `u` to `v` has a smaller largest edge. Proof: remove `e` from the tree. This gives a cut with `u` and `v` on different sides. `e` is a cheapest crossing edge, or a swap would make the tree cheaper. Every path from `u` to `v` must cross the cut, so it uses an edge of weight at least `w(e)`.

**How to test a tree.** A spanning tree is minimum exactly when no outside edge is lighter than an edge on the tree path between its ends. If one is lighter, swapping the two gives a cheaper tree. If none is, then each tree edge is a cheapest edge across the cut that appears when you remove it. So by the stronger cut property, all of them fit in one MST.

**Maximum spanning tree.** Sort from heavy to light, and Kruskal builds the heaviest spanning tree. Its paths make the **smallest** edge on the way as large as possible.

**k clusters.** Kruskal starts with V groups and each taken edge removes one. Stop when k groups remain (k at least 2). Call the weight of the lightest edge between two clusters their distance. Your groups make the smallest such distance as large as possible. Let `d` be the weight of the next edge that would join two of your groups. That is your smallest distance. Any other split into k clusters must cut one of your groups. That group is held together by edges of weight at most `d`, so the other split has two clusters at distance `d` or less.

**Links that already exist.** Join their ends in Union-Find before you start, and pay nothing for them.

**Graph not connected.** There is no spanning tree. Kruskal still gives a **minimum spanning forest**: one MST for each connected part. With c parts it has V - c edges.

## 5. Second-best spanning tree

The **second-best** spanning tree is the cheapest one that differs from your MST `T` in at least one edge. It may have the same total as `T`.

**Simple method.** Every other spanning tree has V - 1 edges too, so it misses at least one edge of `T`. So ban one edge of `T`, run Kruskal again, and keep the cheapest result over all V - 1 bans. This costs O(V * E) Union-Find work after one sort.

**Swap method.** Ban an edge `e` of `T`. Each other edge `f` of `T` is still a cheapest edge across the cut that appears when you remove `f` from `T`. So some MST of the smaller graph keeps all of them, and adds one edge to join the two parts that `e` held together. This shows that a second-best tree is always one swap away. Turn this around: for each edge `(u, v)` **outside** `T`, add it and remove the heaviest edge on the tree path from `u` to `v`.

In the office graph the MST costs 11:

| Edge outside the tree | Tree path | Heaviest on path | New total |
|---|---|---|---|
| 0-1 (4) | 0-2-1 | 2 | 11 + 4 - 2 = 13 |
| 2-3 (8) | 2-1-3 | 5 | 11 + 8 - 5 = 14 |
| 2-4 (10) | 2-1-3-4 | 5 | 11 + 10 - 5 = 16 |

The second best is 13. To find the heaviest edge on a tree path quickly, store maximums in [binary lifting](../12-advanced-data-structures/09-lca-and-binary-lifting.md) tables. Then the whole task is O(E log V).

If the question asks for a total **strictly** larger than the MST, a swap of two equal weights does not count. Then remove the heaviest path edge that is strictly lighter than the added edge. So you keep the two largest different weights of each path.

## 6. Counting spanning trees: Kirchhoff's theorem

How many spanning trees does a graph have? **Kirchhoff's matrix tree theorem** answers this.

1. Make a V by V table. Cell `(i, i)` holds the **degree** of node i (the number of edges at it, ignoring edges from a node to itself). Cell `(i, j)` holds minus the number of edges between i and j. This is the **Laplacian matrix**.
2. Delete one row and the column with the same number.
3. The **determinant** of what is left is the number of spanning trees. A determinant is one number computed from a square table. For a table with rows `a b` and `c d` it is `a*d - b*c`.

For a triangle:

```text
Laplacian          delete row 0 and column 0
 2 -1 -1
-1  2 -1                 2 -1
-1 -1  2                -1  2        determinant = 2*2 - (-1)*(-1) = 3
```

A triangle has 3 spanning trees: drop any one of its edges. The theorem counts **all** spanning trees and ignores weights. To count only the **minimum** ones, go through the weights from light to heavy. For each weight, shrink the groups joined by lighter edges into single nodes. Count each connected part made by the edges of this weight, and multiply all the counts. This is rare in interviews. [Cuts and graph theory](19-cuts-and-general-matching.md) computes the count in code.

## 7. Solved problems

### P1. Kruskal's algorithm (Classic, Medium)

**Problem:** You get `n` nodes, numbered 0 to n - 1 (with n at least 1), and a list of undirected weighted edges. Find the edges and the total weight of an MST, or report that the graph is not connected.

**Example:** the office graph of section 1, with 5 nodes and 7 edges, gives total `11`.

**Pattern:** Minimum spanning tree, Union-Find

**How to recognize it:** the input is a list of possible links with costs, and every node must be connected at the least total cost.

**Brute force:** try every set of V - 1 edges. Check that it has no cycle and add up its weights. There are "E choose V - 1" sets and each costs about O(V) to check. That number grows exponentially.

**Key idea:** look at the edges from cheapest to most expensive. Take an edge if its two ends are in different groups. Skip it if they are already in the same group, because it would close a cycle. [Union-Find](07-union-find.md) keeps the groups: `find(x)` returns the one node that names the group of `x` (its root), and `unite` merges two groups.

Why is a taken edge `(u, v)` safe? Use the cut with the group of `u` on one side and all other nodes on the other. No chosen edge crosses it, because chosen edges lie inside groups. All earlier edges lie inside groups too (taken, or skipped for that reason). So no earlier edge crosses, and `(u, v)` is a cheapest crossing edge. The cut property does the rest.

**Dry run:** the office graph, edges already sorted by weight.

| Edge (weight) | Same group already? | Action | Groups after | Total |
|---|---|---|---|---|
| 0-2 (1) | no | take | {0,2} {1} {3} {4} | 1 |
| 1-2 (2) | no | take | {0,1,2} {3} {4} | 3 |
| 3-4 (3) | no | take | {0,1,2} {3,4} | 6 |
| 0-1 (4) | yes | skip | {0,1,2} {3,4} | 6 |
| 1-3 (5) | no | take | {0,1,2,3,4} | 11 |

Four edges are taken, which is V - 1, so you stop. The edges 2-3 and 2-4 are never examined.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Edge { int u, v, w; };

struct UnionFind {
    vector<int> parent, sizeOf;
    UnionFind(int n) : parent(n), sizeOf(n, 1) { iota(parent.begin(), parent.end(), 0); }
    int find(int x) {
        while (parent[x] != x) {
            parent[x] = parent[parent[x]];  // path halving: shorten the walk for next time
            x = parent[x];
        }
        return x;
    }
    bool unite(int a, int b) {  // false: already in one group
        a = find(a);
        b = find(b);
        if (a == b) return false;
        if (sizeOf[a] < sizeOf[b]) swap(a, b);
        parent[b] = a;
        sizeOf[a] += sizeOf[b];
        return true;
    }
};

struct Mst {
    bool connected;
    long long total;  // can pass the int range even when every weight fits
    vector<Edge> chosen;
};

Mst kruskal(int n, vector<Edge> edges) {
    sort(edges.begin(), edges.end(), [](const Edge& a, const Edge& b) { return a.w < b.w; });
    UnionFind groups(n);
    Mst result{false, 0, {}};
    for (const Edge& e : edges) {
        if (!groups.unite(e.u, e.v)) continue;  // this edge would close a cycle
        result.total += e.w;
        result.chosen.push_back(e);
        if ((int)result.chosen.size() == n - 1) break;  // the tree is complete
    }
    result.connected = (int)result.chosen.size() == n - 1;
    return result;
}

int main() {
    Mst offices = kruskal(5, {{0,1,4}, {0,2,1}, {1,2,2}, {1,3,5}, {2,3,8}, {2,4,10}, {3,4,3}});
    assert(offices.connected && offices.total == 11 && offices.chosen.size() == 4);
    assert(offices.chosen.back().w == 5);

    assert(kruskal(1, {}).connected && kruskal(1, {}).total == 0);  // one node needs no edge
    assert(!kruskal(3, {{0,1,7}}).connected);                       // node 2 cannot be reached

    // Negative weights, two edges between the same pair, and an edge from a node to itself.
    Mst odd = kruskal(3, {{0,1,-5}, {0,1,-2}, {1,1,-9}, {1,2,4}});
    assert(odd.connected && odd.total == -1);                       // -5 + 4
    assert(kruskal(3, {{0,1,2000000000}, {1,2,2000000000}}).total == 4000000000LL);
    cout << "All tests passed\n";
}
```

**Complexity:** O(V + E log E) time. Setting up Union-Find is O(V), sorting is O(E log E), and the finds after it are almost O(E). O(V + E) space for the sorted copy and the Union-Find arrays.

**Edge cases:** one node; a graph that is not connected; negative weights (no change needed).

### P2. Prim's algorithm (Classic, Medium)

**Problem:** Find the MST total of a connected undirected graph by growing a single tree from node 0. Report it if the graph is not connected. There is at least one node.

**Example:** the office graph gives `11`.

**Pattern:** Minimum spanning tree

**How to recognize it:** the graph is given as neighbor lists or as a full cost matrix, so "which edges leave the part I already have?" is easy to answer.

**Brute force:** in every step, scan all E edges for the cheapest one with exactly one end in the tree. V - 1 steps give O(V * E).

**Key idea:** use the cut "tree on one side, everything else on the other". The cheapest crossing edge is safe. Keep the candidate edges in a min-heap as `(weight, node)` pairs. When a node enters the tree, push the edges to its neighbors outside. A popped pair whose node is already in the tree is **stale** (out of date): skip it.

**Dry run:** heap version on the office graph. The start is the pair (weight 0, node 0).

| Pop (weight, node) | Stale? | Pushed | Heap after, as (weight, node) | Total |
|---|---|---|---|---|
| (0, 0) | no | (4,1) (1,2) | (1,2) (4,1) | 0 |
| (1, 2) | no | (2,1) (8,3) (10,4) | (2,1) (4,1) (8,3) (10,4) | 1 |
| (2, 1) | no | (5,3) | (4,1) (5,3) (8,3) (10,4) | 3 |
| (4, 1) | yes | none | (5,3) (8,3) (10,4) | 3 |
| (5, 3) | no | (3,4) | (3,4) (8,3) (10,4) | 8 |
| (3, 4) | no | none | (8,3) (10,4) | 11 |

All five nodes are in, so the loop stops.

**Dense version.** When almost every pair has an edge, drop the heap. Keep `best[v]`: the cheapest edge from the tree to node `v`. Each round, scan for the smallest `best`, add that node, and update the others. `-` means no edge yet, and `in` means the node is in the tree.

| Round | Node added (cost) | best[0..4] after the update | Total |
|---|---|---|---|
| 1 | 0 (0) | in, 4, 1, -, - | 0 |
| 2 | 2 (1) | in, 2, in, 8, 10 | 1 |
| 3 | 1 (2) | in, in, in, 5, 10 | 3 |
| 4 | 3 (5) | in, in, in, in, 3 | 8 |
| 5 | 4 (3) | in, in, in, in, in | 11 |

The code returns `optional<long long>`, which means "a number, or nothing".

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// adj[u] holds {neighbor, weight}. Each undirected edge is listed at both ends.
optional<long long> primHeap(const vector<vector<pair<int, int>>>& adj) {
    int n = adj.size(), added = 0;
    vector<bool> inTree(n, false);
    priority_queue<pair<int, int>, vector<pair<int, int>>, greater<>> heap;  // {weight, node}
    heap.push({0, 0});
    long long total = 0;
    while (!heap.empty() && added < n) {
        auto [weight, node] = heap.top();
        heap.pop();
        if (inTree[node]) continue;  // stale: a cheaper edge already brought this node in
        inTree[node] = true;
        total += weight;
        added++;
        for (auto [next, w] : adj[node])
            if (!inTree[next]) heap.push({w, next});  // the edge weight only, not a path length
    }
    if (added < n) return nullopt;
    return total;
}

const int NONE = INT_MAX;  // marks a missing edge, so real weights must be smaller

// cost[u][v] is the weight of the edge between u and v, or NONE.
optional<long long> primDense(const vector<vector<int>>& cost) {
    int n = cost.size();
    vector<int> best(n, NONE);  // cheapest edge from the tree to each node
    vector<bool> inTree(n, false);
    best[0] = 0;
    long long total = 0;
    for (int round = 0; round < n; round++) {
        int pick = -1;
        for (int v = 0; v < n; v++)
            if (!inTree[v] && (pick == -1 || best[v] < best[pick])) pick = v;
        if (best[pick] == NONE) return nullopt;  // nothing connects the tree to the rest
        inTree[pick] = true;
        total += best[pick];
        for (int v = 0; v < n; v++)
            if (!inTree[v]) best[v] = min(best[v], cost[pick][v]);
    }
    return total;
}

// Runs both versions on the same edge list {u, v, w} and checks that they agree.
optional<long long> both(int n, const vector<array<int, 3>>& edges) {
    vector<vector<pair<int, int>>> adj(n);
    vector<vector<int>> cost(n, vector<int>(n, NONE));
    for (auto [u, v, w] : edges) {
        adj[u].push_back({v, w});
        adj[v].push_back({u, w});
        cost[u][v] = cost[v][u] = min(cost[u][v], w);
    }
    optional<long long> sparse = primHeap(adj);
    assert(sparse == primDense(cost));
    return sparse;
}

int main() {
    assert(both(5, {{0,1,4}, {0,2,1}, {1,2,2}, {1,3,5}, {2,3,8}, {2,4,10}, {3,4,3}}) == 11);
    assert(both(1, {}) == 0);                              // one node
    assert(!both(4, {{0,1,1}, {2,3,1}}).has_value());      // two separate parts
    assert(both(3, {{0,1,-3}, {1,2,-4}, {0,2,5}}) == -7);  // negative weights work
    assert(both(2, {{0,1,9}, {0,1,2}}) == 2);              // the cheaper of two parallel edges
    cout << "All tests passed\n";
}
```

**Complexity:** the heap version is O(V + E log E) time, because each edge is pushed at most once, by the end that joins the tree first. Its space is O(V + E). The dense version is O(V^2) time, with V rounds of two O(V) scans. It needs O(V) space besides the matrix.

**Edge cases:** several edges between one pair (the matrix must keep the cheapest).

**Follow-up:** "Print the edges too." Store `from[v]` whenever you lower `best[v]`, or push `(weight, node, from)` into the heap.

### P3. Connecting Cities With Minimum Cost ([LeetCode 1135](https://leetcode.com/problems/connecting-cities-with-minimum-cost/), Medium, Premium)

**Problem:** There are `n` cities, numbered 1 to n. Each connection `[x, y, cost]` can join two cities. There are up to 10^4 cities and 10^4 connections, each costing at most 10^5. Return the least total cost that connects all cities, or -1 if that is impossible.

**Example:** `n = 3`, `connections = [[1,2,5],[1,3,6],[2,3,1]]` gives `6`: buy 2-3 (1) and 1-2 (5).

**Pattern:** Minimum spanning tree, Union-Find

**How to recognize it:** "connect all cities", "minimum cost", two-way connections with fixed prices. This is the MST definition with a story around it.

**Brute force:** try every subset of connections and keep the cheapest one that connects everything. With m connections that is 2^m subsets, and each one costs O(n + m) to check.

**Key idea:** run Kruskal. Count the groups, starting at `n`. The cities are all connected exactly when one group is left.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    vector<int> parent;
    int find(int x) {
        while (parent[x] != x) {
            parent[x] = parent[parent[x]];
            x = parent[x];
        }
        return x;
    }

public:
    int minimumCost(int n, vector<vector<int>>& connections) {
        sort(connections.begin(), connections.end(),
             [](const vector<int>& a, const vector<int>& b) { return a[2] < b[2]; });
        parent.assign(n + 1, 0);  // cities start at 1, so index 0 stays unused
        iota(parent.begin(), parent.end(), 0);
        int total = 0, groups = n;  // at most about 10^9 with these limits, so int is enough
        for (const vector<int>& c : connections) {
            int a = find(c[0]), b = find(c[1]);
            if (a == b) continue;
            parent[a] = b;
            total += c[2];
            groups--;
        }
        return groups == 1 ? total : -1;
    }
};

int cheapest(int n, vector<vector<int>> connections) {
    return Solution().minimumCost(n, connections);
}

int main() {
    assert(cheapest(3, {{1,2,5}, {1,3,6}, {2,3,1}}) == 6);
    assert(cheapest(4, {{1,2,3}, {3,4,4}}) == -1);
    assert(cheapest(1, {}) == 0);                              // nothing to connect
    assert(cheapest(2, {{1,2,9}, {1,2,2}}) == 2);              // two offers for one pair
    assert(cheapest(4, {{1,2,1}, {2,3,1}, {1,3,1}}) == -1);    // n - 1 edges, but city 4 is alone
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + m log m + m log n) time for m connections: the sort, then up to two finds for each connection (path halving alone gives O(log n) per find on average over all calls). O(n) space for `parent`, plus the sort's stack.

**Edge cases:** having at least n - 1 connections does not prove that the cities are connected. Count the groups.

### P4. Min Cost to Connect All Points ([LeetCode 1584](https://leetcode.com/problems/min-cost-to-connect-all-points/), Medium)

**Problem:** You get 1 to 1000 distinct points on a plane, with coordinates from -10^6 to 10^6. Joining two points costs their **Manhattan distance**, `|x1 - x2| + |y1 - y2|`. Return the least total cost that connects all points.

**Example:** `[[0,0],[2,2],[3,10],[5,2],[7,0]]` gives `20`.

**Pattern:** Minimum spanning tree

**How to recognize it:** "connect all points" at minimum cost, and **any** two points may be joined. No edge list is given: every pair is an edge. With up to 1000 points that is 499,500 edges.

**Brute force:** build all pairs and run Kruskal. It is correct, but needs O(n^2) memory and O(n^2 log n) time.

**Key idea:** dense Prim. You never store the edges. When a point joins the tree, compute its distance to each outside point and keep the smaller value in `best`.

**Dry run:** name the points A(0,0), B(2,2), C(3,10), D(5,2), E(7,0).

| Added (cost) | best B | best C | best D | best E | Total |
|---|---|---|---|---|---|
| A (0) | 4 | 13 | 7 | 7 | 0 |
| B (4) | in | 9 | 3 | 7 | 4 |
| D (3) | in | 9 | in | 4 | 7 |
| E (4) | in | 9 | in | in | 11 |
| C (9) | in | in | in | in | 20 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minCostConnectPoints(vector<vector<int>>& points) {
        int n = points.size();
        vector<int> best(n, INT_MAX);  // cheapest link from the tree to each point
        vector<bool> inTree(n, false);
        best[0] = 0;
        long long total = 0;
        for (int round = 0; round < n; round++) {
            int pick = -1;
            for (int v = 0; v < n; v++)
                if (!inTree[v] && (pick == -1 || best[v] < best[pick])) pick = v;
            inTree[pick] = true;
            total += best[pick];
            for (int v = 0; v < n; v++) {
                if (inTree[v]) continue;
                // the edge is computed when needed, so no edge list is stored
                int distance = abs(points[pick][0] - points[v][0]) + abs(points[pick][1] - points[v][1]);
                best[v] = min(best[v], distance);
            }
        }
        return (int)total;  // the return type of the problem
    }
};

int cost(vector<vector<int>> points) { return Solution().minCostConnectPoints(points); }

int main() {
    assert(cost({{0,0}, {2,2}, {3,10}, {5,2}, {7,0}}) == 20);
    assert(cost({{3,12}, {-2,5}, {-4,1}}) == 18);                      // 12 + 6
    assert(cost({{5,5}}) == 0);                                        // one point
    assert(cost({{-1000000,-1000000}, {1000000,1000000}}) == 4000000); // largest distance
    assert(cost({{0,0}, {1,0}, {2,0}, {3,0}}) == 3);                   // a line: join neighbors
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time, with n rounds of two O(n) scans. O(n) space for `best` and `inTree`.

**Follow-up:** "What about 100,000 points?" All pairs are too many. For Manhattan distance it is enough to join each point to its nearest neighbor in each of eight 45-degree sectors around it. That leaves O(n) candidate edges for Kruskal.

### P5. Optimize Water Distribution in a Village ([LeetCode 1168](https://leetcode.com/problems/optimize-water-distribution-in-a-village/), Hard, Premium)

**Problem:** There are `n` houses, numbered 1 to n. House `i` can build its own well for `wells[i - 1]`. A pipe `[a, b, cost]` can join two houses and share water. There are up to 10^4 houses and 10^4 pipes, and each cost is from 0 to 10^5. Return the least total cost that gives every house water.

**Example:** `n = 3`, `wells = [1,2,2]`, `pipes = [[1,2,1],[2,3,1]]` gives `3`: one well at house 1 (cost 1) and both pipes.

**Pattern:** Minimum spanning tree, Virtual node

**How to recognize it:** every house is satisfied in one of two ways: it pays on its own, or it connects to someone who has water. "Build here or link to another" is the signal.

**Brute force:** try every non-empty set of houses for the wells (2^n - 1 sets). For each set, find the cheapest pipes that connect the other houses to a well. The cost is exponential.

**Key idea:** add a **virtual node** 0, an imaginary water source. Building a well at house `i` becomes an edge from 0 to `i` with cost `wells[i - 1]`. Now a choice of wells and pipes gives every house water exactly when it connects every house to node 0. The cost is the same sum. So the answer is the MST of n + 1 nodes.

```text
         (0)  water source
        / | \
      1/  |2 \2          0 to house i: the well cost
      /   |   \
    (1)--(2)--(3)        house to house: the pipe cost
        1    1
```

**Dry run:** the example above, with the edges sorted by cost.

| Edge (cost) | Meaning | Action | Edges taken | Total |
|---|---|---|---|---|
| 0-1 (1) | well at house 1 | take | 1 | 1 |
| 1-2 (1) | pipe | take | 2 | 2 |
| 2-3 (1) | pipe | take | 3 | 3 |

Three edges connect four nodes, so the loop stops. The two wells of cost 2 are never examined.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minCostToSupplyWater(int n, vector<int>& wells, vector<vector<int>>& pipes) {
        vector<array<int, 3>> edges;  // {cost, a, b}
        for (int house = 1; house <= n; house++) edges.push_back({wells[house - 1], 0, house});
        for (const vector<int>& p : pipes) edges.push_back({p[2], p[0], p[1]});
        sort(edges.begin(), edges.end());

        vector<int> parent(n + 1);  // houses 1..n and the virtual source 0
        iota(parent.begin(), parent.end(), 0);
        auto find = [&](int x) {
            while (parent[x] != x) {
                parent[x] = parent[parent[x]];
                x = parent[x];
            }
            return x;
        };
        int total = 0, taken = 0;  // n edges of at most 10^5 each fit in an int
        for (auto [cost, a, b] : edges) {
            int rootA = find(a), rootB = find(b);
            if (rootA == rootB) continue;
            parent[rootA] = rootB;
            total += cost;
            if (++taken == n) break;  // n + 1 nodes need n edges
        }
        return total;
    }
};

int supply(int n, vector<int> wells, vector<vector<int>> pipes) {
    return Solution().minCostToSupplyWater(n, wells, pipes);
}

int main() {
    assert(supply(3, {1,2,2}, {{1,2,1}, {2,3,1}}) == 3);
    assert(supply(2, {1,1}, {{1,2,1}, {1,2,2}}) == 2);
    assert(supply(3, {1,1,1}, {{1,2,100}, {2,3,100}}) == 3);          // pipes are never worth it
    assert(supply(2, {0,100000}, {{1,2,100000}}) == 100000);          // a free well
    assert(supply(4, {5,5,5,5}, {{1,2,1}, {3,4,1}}) == 12);           // two wells: 1 + 1 + 5 + 5
    cout << "All tests passed\n";
}
```

**Complexity:** O((n + m) log (n + m)) time for m pipes, because of the sort. The Union-Find work is no larger. O(n + m) space.

**Edge cases:** there is no -1 case, because every house can dig a well.

**Follow-up:** "Why not build the MST of the pipes first and add one cheap well?" An expensive pipe may cost more than a second well, as in the third test.

### P6. Boruvka's algorithm (Classic, Hard)

**Problem:** Find the MST total in rounds, where every group grows at the same time. Report it if the graph is not connected.

**Example:** the office graph gives `11` in two rounds.

**Pattern:** Minimum spanning tree, Union-Find

**How to recognize it:** the question asks for parallel work, or the edges are too many to list but each group can quickly find its cheapest edge to the outside. A known case: the cost of a pair is the XOR of its two numbers.

**Key idea:** at the start every node is its own group. In each round, find for **every group** the cheapest edge that leaves it. Then add those edges and merge. Each one is a cheapest edge across the cut "this group against the rest".

Every group that has an outgoing edge merges with at least one other group. So in a connected graph the number of groups at least halves in each round.

**Ties need care.** Safe one by one does not yet mean safe together. Take a triangle with all weights 1. Group A may pick A-B, B may pick B-C, and C may pick C-A, which makes a cycle. The fix is one fixed order for all groups: compare by weight, then by edge number. Now no two edges count as equal, so there is exactly one MST in this order, and every picked edge belongs to it. In the code, the earlier edge wins a tie. `unite` also stops an edge picked by two groups from counting twice.

**Dry run:** the office graph.

| Round | Groups at the start | Cheapest edge of each group | Groups after | Total |
|---|---|---|---|---|
| 1 | {0} {1} {2} {3} {4} | 0-2, 1-2, 0-2, 3-4, 3-4 | {0,1,2} {3,4} | 1 + 2 + 3 = 6 |
| 2 | {0,1,2} {3,4} | 1-3, 1-3 | {0,1,2,3,4} | 6 + 5 = 11 |

In both rounds two groups pick the same edge, and the second `unite` returns false.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Edge { int u, v, w; };

struct UnionFind {
    vector<int> parent, sizeOf;
    UnionFind(int n) : parent(n), sizeOf(n, 1) { iota(parent.begin(), parent.end(), 0); }
    int find(int x) {
        while (parent[x] != x) {
            parent[x] = parent[parent[x]];
            x = parent[x];
        }
        return x;
    }
    bool unite(int a, int b) {
        a = find(a);
        b = find(b);
        if (a == b) return false;
        if (sizeOf[a] < sizeOf[b]) swap(a, b);
        parent[b] = a;
        sizeOf[a] += sizeOf[b];
        return true;
    }
};

optional<long long> boruvka(int n, const vector<Edge>& edges) {
    UnionFind groups(n);
    long long total = 0;
    int groupCount = n;
    while (groupCount > 1) {
        vector<int> cheapest(n, -1);  // for each root: number of the cheapest edge leaving its group
        for (int i = 0; i < (int)edges.size(); i++) {
            int a = groups.find(edges[i].u), b = groups.find(edges[i].v);
            if (a == b) continue;  // the edge does not leave the group
            for (int root : {a, b})
                if (cheapest[root] == -1 || edges[i].w < edges[cheapest[root]].w) cheapest[root] = i;
        }
        bool merged = false;
        for (int i : cheapest) {  // merge only after every group has chosen
            if (i == -1 || !groups.unite(edges[i].u, edges[i].v)) continue;
            total += edges[i].w;
            groupCount--;
            merged = true;
        }
        if (!merged) return nullopt;  // no edge leaves any group: not connected
    }
    return total;
}

// The simplest correct model: try every set of n - 1 edges.
optional<long long> bruteForce(int n, const vector<Edge>& edges) {
    optional<long long> best;
    int m = edges.size();
    for (int mask = 0; mask < (1 << m); mask++) {
        if (__builtin_popcount(mask) != n - 1) continue;
        UnionFind groups(n);
        long long total = 0;
        bool isTree = true;
        for (int i = 0; i < m; i++) {
            if (!(mask >> i & 1)) continue;
            if (!groups.unite(edges[i].u, edges[i].v)) isTree = false;
            total += edges[i].w;
        }
        if (isTree && (!best || total < *best)) best = total;
    }
    return best;
}

int main() {
    assert(boruvka(5, {{0,1,4}, {0,2,1}, {1,2,2}, {1,3,5}, {2,3,8}, {2,4,10}, {3,4,3}}) == 11);
    assert(boruvka(1, {}) == 0);
    assert(!boruvka(3, {{0,1,1}}).has_value());
    assert(boruvka(3, {{0,1,1}, {1,2,1}, {2,0,1}}) == 2);  // all ties: no cycle allowed

    mt19937 rng(11);
    for (int test = 0; test < 400; test++) {  // few different weights, so many ties
        int n = 1 + rng() % 6, m = rng() % 11;
        vector<Edge> edges;
        for (int i = 0; i < m; i++)
            edges.push_back({int(rng() % n), int(rng() % n), int(rng() % 4) - 1});
        assert(boruvka(n, edges) == bruteForce(n, edges));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** a connected graph needs at most log2(V) rounds. Each round scans all E edges and V roots. So the time is O(E log V), if you count a Union-Find call as constant (with union by size and path halving it is very close to that). O(V) extra space.

### P7. Find Critical and Pseudo-Critical Edges in Minimum Spanning Tree ([LeetCode 1489](https://leetcode.com/problems/find-critical-and-pseudo-critical-edges-in-minimum-spanning-tree/), Hard)

**Problem:** In a connected weighted graph, an edge is **critical** if deleting it makes the MST heavier or disconnects the graph. It is **pseudo-critical** if it is in some MSTs but not all. Return the numbers (positions in the input) of both kinds. There are at most 100 nodes and 200 edges.

**Example:** `n = 5`, `edges = [[0,1,1],[1,2,1],[2,3,2],[0,3,2],[0,4,3],[3,4,3],[1,4,6]]` gives `[[0,1],[2,3,4,5]]`. Edge 6 is in no MST.

**Pattern:** Minimum spanning tree, Union-Find

**How to recognize it:** the question is about **all** MSTs: "must this edge be used, can it be used?". The limits are tiny, so you may run an MST many times.

**Brute force:** list every spanning tree and compare their totals. The number of trees grows exponentially.

**Key idea:** first compute the MST weight, `best`. Then ask two questions about each edge.

1. **Ban it.** Is the weight now larger than `best`, or is there no tree? Then every MST needs this edge: **critical**. (If some MST did not use it, that tree would still exist after the ban.)
2. Otherwise some MST skips it. Now **force it**: take this edge first, then run Kruskal on the rest. This gives the cheapest tree that contains it, because it is Kruskal on the graph where the two ends of this edge are already one node. If its weight equals `best`, the edge is **pseudo-critical**. If it is larger, no MST uses it.

**Dry run:** on the example, `best = 7`.

| Edge number (u-v, w) | Weight without it | Weight with it forced | Verdict |
|---|---|---|---|
| 0 (0-1, 1) | 8 | not needed | critical |
| 1 (1-2, 1) | 8 | not needed | critical |
| 2 (2-3, 2) | 7 | 7 | pseudo-critical |
| 3 (0-3, 2) | 7 | 7 | pseudo-critical |
| 4 (0-4, 3) | 7 | 7 | pseudo-critical |
| 5 (3-4, 3) | 7 | 7 | pseudo-critical |
| 6 (1-4, 6) | 7 | 10 | in no MST |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    // Weight of the cheapest spanning tree that avoids edge `banned` and contains edge `forced`.
    // -1 for either one means "no such edge". Returns INT_MAX if no spanning tree exists.
    int treeWeight(int n, const vector<vector<int>>& edges, const vector<int>& order,
                   int banned, int forced) {
        vector<int> parent(n);
        iota(parent.begin(), parent.end(), 0);
        auto find = [&](int x) {
            while (parent[x] != x) {
                parent[x] = parent[parent[x]];
                x = parent[x];
            }
            return x;
        };
        int total = 0, taken = 0;
        auto tryTake = [&](int i) {
            int a = find(edges[i][0]), b = find(edges[i][1]);
            if (a == b) return;
            parent[a] = b;
            total += edges[i][2];
            taken++;
        };
        if (forced != -1) tryTake(forced);  // before all others, whatever its weight
        for (int i : order)
            if (i != banned) tryTake(i);
        return taken == n - 1 ? total : INT_MAX;
    }

public:
    vector<vector<int>> findCriticalAndPseudoCriticalEdges(int n, vector<vector<int>>& edges) {
        vector<int> order(edges.size());  // sort edge numbers, so the input positions survive
        iota(order.begin(), order.end(), 0);
        sort(order.begin(), order.end(), [&](int a, int b) { return edges[a][2] < edges[b][2]; });

        int best = treeWeight(n, edges, order, -1, -1);
        vector<int> critical, pseudo;
        for (int i = 0; i < (int)edges.size(); i++) {
            if (treeWeight(n, edges, order, i, -1) > best) critical.push_back(i);
            else if (treeWeight(n, edges, order, -1, i) == best) pseudo.push_back(i);
        }
        return {critical, pseudo};
    }
};

vector<vector<int>> classify(int n, vector<vector<int>> edges) {
    return Solution().findCriticalAndPseudoCriticalEdges(n, edges);
}

int main() {
    assert((classify(5, {{0,1,1}, {1,2,1}, {2,3,2}, {0,3,2}, {0,4,3}, {3,4,3}, {1,4,6}})
            == vector<vector<int>>{{0,1}, {2,3,4,5}}));
    assert((classify(4, {{0,1,1}, {1,2,1}, {2,3,1}, {0,3,1}})     // equal weights in one cycle
            == vector<vector<int>>{{}, {0,1,2,3}}));
    assert((classify(2, {{0,1,4}}) == vector<vector<int>>{{0}, {}}));
    assert((classify(3, {{0,1,5}, {1,2,1000}})                    // heavy, but the only way
            == vector<vector<int>>{{0,1}, {}}));
    assert((classify(3, {{0,1,3}, {1,2,1}, {0,2,1}})              // edge 0 is in no MST
            == vector<vector<int>>{{1,2}, {}}));
    cout << "All tests passed\n";
}
```

**Complexity:** one sort, then at most 2E + 1 Kruskal runs. Each run costs O(n) to set up and O(E log n) at most for the finds (path halving alone). Since n is at most E + 1 in a connected graph, the total is O(E^2 log n). O(n + E) space.

**Edge cases:** a graph that is already a tree (every edge is critical); all weights equal on one cycle.

**Follow-up:** "Make it faster for 100,000 edges." Handle the edges in blocks of equal weight, from light to heavy. Before you merge a block, view each Union-Find group as one node. A block edge with both ends in the same node is in no MST. The other block edges form a graph on these nodes. Its [bridges](13-bridges-and-articulation-points.md) (edges whose removal disconnects their part) are critical, and its other edges are pseudo-critical. Two parallel edges between the same nodes are never bridges. Then merge the block and continue. The total time is O(E log E).

## Common pitfalls

1. **Using an MST to find shortest paths.** In a triangle with 0-1 = 2, 1-2 = 2 and 0-2 = 3, the MST keeps the two edges of weight 2. Its path from 0 to 2 costs 4, but the direct edge costs 3. Use [Dijkstra](08-dijkstra.md) for paths.
2. **Not checking connectivity.** The loop ends with a partial total that looks like an answer. Count the taken edges and require V - 1.
3. **Adding the weight before checking the union.** `total += w; unite(a, b);` also counts edges that close a cycle. Add the weight only when the two roots differ.
4. **Prim without the stale check.** A node can sit in the heap several times. Without `if (inTree[node]) continue;` its weight is added more than once.
5. **Mixing Prim with Dijkstra.** Pushing `distance + w` builds a shortest path tree. Prim pushes only `w`.
6. **Sorting the raw input.** `sort` on rows `[u, v, w]` orders them by `u`. Give a comparator on `w`, or store the weight first.
7. **Overflow.** V - 1 weights of up to 10^9 do not fit in `int`. Use `long long` unless the limits prove that `int` is enough.
8. **Heap Prim or Kruskal on a huge complete graph.** n points give about n^2 / 2 edges. Use dense Prim and compute weights when you need them.

## Practice list

- [ ] [Number of Operations to Make Network Connected](https://leetcode.com/problems/number-of-operations-to-make-network-connected/) (LeetCode 1319, Medium): you need at least n - 1 cables; then count the groups.
- [ ] [The Earliest Moment When Everyone Become Friends](https://leetcode.com/problems/the-earliest-moment-when-everyone-become-friends/) (LeetCode 1101, Medium, Premium): sort by time and stop at one group.
- [ ] [Minimize Maximum Component Cost](https://leetcode.com/problems/minimize-maximum-component-cost/) (LeetCode 3613, Medium): run Kruskal only until at most k groups remain.
- [ ] [Minimum Time for K Connected Components](https://leetcode.com/problems/minimum-time-for-k-connected-components/) (LeetCode 3608, Medium): add edges from the latest time to the earliest, and watch the group count.
- [ ] [Path With Minimum Effort](https://leetcode.com/problems/path-with-minimum-effort/) (LeetCode 1631, Medium): add grid edges by height difference until the two corners meet.
- [ ] [Path With Maximum Minimum Value](https://leetcode.com/problems/path-with-maximum-minimum-value/) (LeetCode 1102, Medium, Premium): the maximum spanning tree idea, opening large cells first.
- [ ] [Swim in Rising Water](https://leetcode.com/problems/swim-in-rising-water/) (LeetCode 778, Hard): open cells by height until the corners join.
- [ ] [Remove Max Number of Edges to Keep Graph Fully Traversable](https://leetcode.com/problems/remove-max-number-of-edges-to-keep-graph-fully-traversable/) (LeetCode 1579, Hard): two Union-Finds, and take the shared edges first.
- [ ] [Checking Existence of Edge Length Limited Paths](https://leetcode.com/problems/checking-existence-of-edge-length-limited-paths/) (LeetCode 1697, Hard): sort the queries by limit and add edges as the limit grows.
- [ ] [Maximize Spanning Tree Stability with Upgrades](https://leetcode.com/problems/maximize-spanning-tree-stability-with-upgrades/) (LeetCode 3600, Hard): take the required edges, build a maximum spanning tree, then upgrade its weakest optional edges.

## Interview questions

<details>
<summary><strong>Q1. Why does a greedy method give the optimal tree?</strong></summary>

Because of the cut property. Suppose some MST holds the edges chosen so far, none of which crosses a split, but skips a cheapest edge across it. Add that edge to the MST, and remove another crossing edge of the new cycle. The total does not grow, so the choice was safe.

</details>

<details>
<summary><strong>Q2. Is the minimum spanning tree unique?</strong></summary>

It is unique if all edge weights are different. Take any edge of an MST and remove it: the edge must be the cheapest across the resulting cut, and with different weights it is strictly the cheapest. So every MST contains it. With equal weights there may be several MSTs, but there need not be: a graph that is itself a tree has only one.

</details>

<details>
<summary><strong>Q3. You have an MST and one new edge is added to the graph. How do you update the tree?</strong></summary>

Add the new edge to the tree, which creates exactly one cycle. Find a heaviest edge on that cycle with one DFS, in O(V), and remove it (on a tie with the new edge, remove the new one). No other old edge needs to enter. Each outside edge is still at least as heavy as every edge on its tree path, because any new part of that path is no heavier than the removed edge.

</details>

<details>
<summary><strong>Q4. If you add 10 to every edge weight, does the MST change? What about shortest paths?</strong></summary>

The MSTs stay the same. Every spanning tree has V - 1 edges, so every total grows by 10 * (V - 1). Shortest paths can change, because different paths have different numbers of edges.

</details>
