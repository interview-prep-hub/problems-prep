# Network Flow

> **Level:** Expert · **Priority:** T3 · **Time:** 240 min · **Read first:** [Graphs from zero](01-graph-from-zero.md), [BFS and DFS](02-bfs-and-dfs.md) · **Next:** [Bipartite matching](16-bipartite-matching.md)

Network flow finds the largest amount you can send between two nodes when edges have limits. Picking projects and separating cities also turn into it.

## Quick revision

- **Flow network:** a directed graph with a **capacity** (limit) on each edge, a **source** `s` and a **sink** `t`.
- At every node except `s` and `t`, flow in equals flow out.
- **Residual graph:** room `capacity - flow` forward, and `flow` backward on the **reverse edge** (undo).
- **Augmenting path:** a path from `s` to `t` with room. A flow is maximum **exactly when** none exists.
- **Max-flow min-cut:** the largest flow equals the smallest capacity that separates `s` from `t`.
- **Find the cut:** the edges from nodes reachable from `s` (in the final residual graph) to the rest.
- **Ford-Fulkerson** (any path): O((V + E) * F). **Edmonds-Karp** (BFS): O(V * E^2). **Dinic:** O(V^2 * E).
- **Node limit:** split the node in two. **Many sources:** add a super source.
- **Project selection:** total pay minus the minimum cut.
- **Min-cost max-flow:** augment along the cheapest path. A reverse edge has the negated cost.

## How to recognize it

If all four answers are yes, think of network flow. Cut problems, such as P5, may show nothing moving: use the table.

1. Can you see units (water, paths, pairs, choices) moving from a start to an end?
2. Do edges or nodes limit how many units may use them?
3. Do you need the **most** units, the **cheapest** way to move them, or the **cheapest way to separate** two sides?
4. Can an early choice block a better one, so that a greedy rule fails?

| Words in the problem | What they tell you |
|---|---|
| "maximum amount that can be sent through the network" | Plain max flow |
| "each worker takes at most k tasks, each task one worker" | Source to workers (k), workers to tasks (1), tasks to sink (1) |
| "maximum number of paths that share no road" | Every edge gets capacity 1 |
| "paths that share no city", "each cell used once" | Split each node, capacity 1 |
| "fewest roads to close so that A cannot reach B" | Minimum cut, capacity 1 |
| "cheapest set of links to remove to separate A from B" | Minimum cut, capacity = removal cost |
| "choosing X forces Y", with gains and costs | Project selection (minimum cut) |
| "put each item in group A or B", penalty for a split pair | Minimum cut: the sides are the groups |
| "assign, with minimum total cost" | Min-cost max-flow |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| One cheapest path, or one widest path | [Dijkstra](08-dijkstra.md) | Flow spreads over many paths. |
| Only "most pairs" between two groups | [Bipartite matching](16-bipartite-matching.md) | It is a flow, but shorter code solves it. |
| Assignment of about 20 items or fewer | [Bitmask DP](../09-dynamic-programming/12-bitmask-dp.md) | Often shorter, and handles extra rules. |
| Which single edge disconnects the graph | [Bridges](13-bridges-and-articulation-points.md) | One DFS finds all such edges. |
| A cheapest cut with no `s` and `t` given | [Global minimum cut](19-cuts-and-general-matching.md) | There is a direct algorithm. |
| Pairs in a graph that is not bipartite | [General matching](19-cuts-and-general-matching.md) | The source and sink model does not work. |
| Several kinds of goods, each with its own source and sink | [NP-hard problems](../06-recursion-backtracking-greedy/09-np-hard-and-approximation.md) | With whole units it is NP-hard. One flow mixes the kinds. |

## 1. The idea in plain English

Think of water pipes between a pump (the source `s`) and a tank (the sink `t`). Each pipe carries at most its **capacity**, and no water is lost at a joint. How much can reach the tank?

```mermaid
graph LR
    s -->|3| a
    s -->|2| b
    a -->|5| b
    a -->|2| t
    b -->|3| t
```

One **legal** flow (it obeys both rules) sends 3 on `s to a`, 2 on `s to b`, 1 on `a to b`, 2 on `a to t` and 3 on `b to t`. At `a`, 3 comes in and 2 + 1 goes out. At `b`, 2 + 1 comes in and 3 goes out. The **value** of a flow is the net amount leaving `s`, here 5. No flow is larger, because the pipes out of `s` hold only 5.

## 2. The residual graph and reverse edges

The first idea is: find a path with free room, fill it, and repeat. **This idea alone is wrong.** Here every capacity is 1.

```mermaid
graph LR
    s -->|1| a
    s -->|1| b
    a -->|1| b
    a -->|1| t
    b -->|1| t
```

Suppose the first path is `s, a, b, t`. It fills `s to a` and `b to t`. Every other path needs one of these, so you stop at 1. But `s, a, t` plus `s, b, t` carry 2.

The fix is to allow **undo**. When you push 1 unit through `a to b`, you give the **reverse edge** `b to a` a room of 1. Using it means "take that unit back".

```text
after path s, a, b, t     room left:  s->a 0   a->b 0   b->t 0   s->b 1   a->t 1
                          undo room:  a->s 1   b->a 1   t->b 1
new path s, b, a, t       push 1
```

The unit on `a to b` is cancelled. The flow is 2.

The **residual graph** holds all remaining room. An edge with capacity `c` and flow `f` has `c - f` forward and `f` backward. An **augmenting path** goes from `s` to `t` using only room above 0. Its **bottleneck**, the smallest room on it, is how much you push.

**Storing the edges:** keep them in one array, and add each edge together with its reverse, at indexes `e` and `e + 1` with `e` even. Then `e ^ 1` (flip the lowest bit) is the partner of any edge. A push is:

```cpp snippet
edges[e].room -= pushed;      // less room forward
edges[e ^ 1].room += pushed;  // more room to undo
```

## 3. Max-flow min-cut theorem

A **cut** splits the nodes into side S, which contains `s`, and side T, which contains `t`. Its **capacity** is the sum of the capacities of the edges **from S to T**. Edges from T back to S do not count. In section 1, S = {s} has capacity 3 + 2 = 5, and S = {s, a} has capacity 2 + 5 + 2 = 9.

**Theorem:** the maximum flow value equals the minimum cut capacity. For a legal flow `f`, these three statements are all true or all false:

1. `f` is a maximum flow.
2. There is no augmenting path.
3. The value of `f` equals the capacity of some cut.

- **1 gives 2:** if a path existed, you could push more.
- **2 gives 3:** let S be the nodes reachable from `s` through room. `t` is not in S. Edges from S to T are full and edges from T to S are empty, or one more node would be reachable. So the value equals the capacity of this cut.
- **3 gives 1:** a flow's value is (flow from S to T) minus (flow from T to S), at most the cut's capacity.

With whole-number capacities, every push is a whole number, so some maximum flow uses only whole units. This is why flow can count pairs and paths.

## 4. The three max-flow algorithms

V counts nodes and E counts edges.

| Algorithm | Path choice | Worst-case time |
|---|---|---|
| Ford-Fulkerson with DFS ([P1](#p1-ford-fulkerson-with-dfs-classic-medium)) | Any path | O((V + E) * F): whole capacities, flow F |
| Edmonds-Karp ([P2](#p2-edmonds-karp-classic-medium)) | Fewest edges (BFS) | O(V * E^2) |
| Dinic ([P4](#p4-dinics-algorithm-classic-hard)) | Many shortest paths per BFS | O(V^2 * E) |

## 5. Modeling problems as flow

The hard step is building the network.

**Many sources or sinks.** Add a **super source** with an edge to every real source, and a **super sink** with an edge from every real sink. The capacity is the supply or demand. If two factories make 4 and 3 boxes and one shop takes 5, the answer is 5.

**Node capacity.** A node that passes at most `k` units becomes two nodes, joined by one edge of capacity `k`. With nodes 0 to n - 1, number them `2v` (in) and `2v + 1` (out).

```text
before:  s --10--> [a, limit 3] --10--> t           flow 10 if the limit is ignored
after:   s --10--> a_in --3--> a_out --10--> t      flow 3
```

**Undirected edge** with capacity `c`: both the edge and its partner start with room `c`.

**Disjoint paths.** With capacity 1 on every edge, the max flow counts the most paths from `s` to `t` that share no edge. By **Menger's theorem**, that is also the fewest edges that separate `s` from `t`. To forbid shared **nodes**, also split all but `s` and `t`, capacity 1.

**Matching** (pairs, no item used twice). Source to each left node, allowed pairs, each right node to sink, all with capacity 1.

**Dependent choices** use a minimum cut ([P5](#p5-project-selection-classic-hard)). **Prices per unit** use min-cost max-flow ([P6](#p6-min-cost-max-flow-classic-advanced)). Edges that **must** carry a minimum amount are covered in [Cuts and general matching](19-cuts-and-general-matching.md).

## 6. Solved problems

### P1. Ford-Fulkerson with DFS (Classic, Medium)

**Problem:** You get `n` nodes (0 to n - 1), directed pipes `{from, to, capacity}` with capacity at least 0, a source `s` and a different sink `t`. Return the maximum flow.

**Example:** the five pipes of section 2, each with capacity 1, give `2`: one unit goes through `a` and one through `b`.

**Pattern:** Network flow

**How to recognize it:** "maximum amount from `s` to `t`", every connection has a limit, and many paths work together.

**Brute force:** try every whole flow value on every pipe, which is exponential in E.

**Key idea:** DFS finds any path with room. Push its bottleneck, update both edges of each pair, and repeat until DFS cannot reach `t`.

**Dry run:** nodes `s=0, a=1, b=2, t=3`.

| Round | Path found | Bottleneck | Total flow |
|---|---|---|---|
| 1 | s, a, b, t | 1 | 1 |
| 2 | s, b, a, t (`b to a` is a reverse edge) | 1 | 2 |
| 3 | none | - | 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct FlowNetwork {
    struct Edge { int to; long long room; };
    vector<Edge> edges;       // edge e and its reverse e ^ 1 sit side by side
    vector<vector<int>> adj;  // adj[u] = indexes of the edges that leave u
    vector<bool> visited;

    void addEdge(int u, int v, long long capacity) {
        adj[u].push_back((int)edges.size());
        edges.push_back({v, capacity});
        adj[v].push_back((int)edges.size());
        edges.push_back({u, 0});
    }

    long long dfs(int u, int t, long long limit) {
        if (u == t) return limit;
        visited[u] = true;
        for (int e : adj[u]) {
            int v = edges[e].to;
            if (edges[e].room == 0 || visited[v]) continue;
            long long pushed = dfs(v, t, min(limit, edges[e].room));
            if (pushed > 0) {
                edges[e].room -= pushed;
                edges[e ^ 1].room += pushed;
                return pushed;
            }
        }
        return 0;
    }

    long long maxFlow(int n, const vector<array<int, 3>>& pipes, int s, int t) {
        edges.clear();
        adj.assign(n, {});
        for (auto& p : pipes) addEdge(p[0], p[1], p[2]);
        long long total = 0;
        while (true) {
            visited.assign(n, false);
            long long pushed = dfs(s, t, LLONG_MAX);
            if (pushed == 0) return total;
            total += pushed;
        }
    }
};

int main() {
    FlowNetwork net;
    vector<array<int, 3>> diamond = {{0, 1, 1}, {0, 2, 1}, {1, 2, 1}, {1, 3, 1}, {2, 3, 1}};
    assert(net.maxFlow(4, diamond, 0, 3) == 2);       // needs the reverse edge
    assert(net.maxFlow(2, {{1, 0, 5}}, 0, 1) == 0);   // the pipe points the wrong way
    vector<array<int, 3>> wide = {{0, 1, 1000}, {0, 2, 1000}, {1, 2, 1}, {1, 3, 1000}, {2, 3, 1000}};
    assert(net.maxFlow(4, wide, 0, 3) == 2000);
    int big = 2000000000;  // two such pipes: the total does not fit in int
    assert(net.maxFlow(2, {{0, 1, big}, {0, 1, big}}, 0, 1) == 4000000000LL);
    cout << "All tests passed\n";
}
```

**Complexity:** O((V + E) * F) time with whole-number capacities: each DFS costs O(V + E) and adds at least 1 to the total F. O(V + E) space, including the recursion stack.

**Follow-up:** "Why is F a problem?" In `wide`, paths may alternate `s, a, b, t` and `s, b, a, t`, 1 unit each: 2000 rounds. This DFS order needs only 4.

### P2. Edmonds-Karp (Classic, Medium)

**Problem:** Max flow again, with a running time that does not depend on the size of the capacities.

**Example:** this network gives `19`.

```mermaid
graph LR
    s -->|10| a
    s -->|10| b
    a -->|2| b
    a -->|4| c
    a -->|8| d
    b -->|9| d
    d -->|6| c
    c -->|10| t
    d -->|10| t
```

**Pattern:** Network flow

**How to recognize it:** max flow with capacities up to a billion.

**Key idea:** always take an augmenting path with the **fewest edges**, which BFS finds. Then no node's distance from `s` ever gets smaller, and one can show that each edge is the bottleneck only O(V) times. So there are O(V * E) rounds.

**Dry run:** BFS tries the edges of a node in the order they were added.

| Round | Shortest path | Bottleneck | Total |
|---|---|---|---|
| 1 | s, a, c, t | 4 (`a to c`) | 4 |
| 2 | s, a, d, t | 6 (`s to a` has 10 - 4) | 10 |
| 3 | s, b, d, t | 4 (`d to t` has 10 - 6) | 14 |
| 4 | s, b, d, c, t | 5 (`b to d` has 9 - 4) | 19 |
| 5 | none: only `s` and `b` are reachable | - | 19 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long maxFlow(int n, const vector<array<int, 3>>& pipes, int s, int t) {
    struct Edge { int to; long long room; };
    vector<Edge> edges;
    vector<vector<int>> adj(n);
    for (auto& p : pipes) {
        adj[p[0]].push_back((int)edges.size());
        edges.push_back({p[1], p[2]});
        adj[p[1]].push_back((int)edges.size());
        edges.push_back({p[0], 0});
    }
    long long total = 0;
    while (true) {
        vector<int> via(n, -1);  // via[v] = the edge that first reached v
        queue<int> q;
        q.push(s);
        while (!q.empty() && via[t] == -1) {
            int u = q.front();
            q.pop();
            for (int e : adj[u]) {
                int v = edges[e].to;
                if (v != s && via[v] == -1 && edges[e].room > 0) {
                    via[v] = e;
                    q.push(v);
                }
            }
        }
        if (via[t] == -1) return total;  // no augmenting path is left
        long long push = LLONG_MAX;
        // edges[e ^ 1].to is the node where edge e starts
        for (int v = t; v != s; v = edges[via[v] ^ 1].to) push = min(push, edges[via[v]].room);
        for (int v = t; v != s; v = edges[via[v] ^ 1].to) {
            edges[via[v]].room -= push;
            edges[via[v] ^ 1].room += push;
        }
        total += push;
    }
}

int main() {
    // s=0, a=1, b=2, c=3, d=4, t=5
    vector<array<int, 3>> pipes = {{0, 1, 10}, {0, 2, 10}, {1, 2, 2}, {1, 3, 4}, {1, 4, 8},
                                   {2, 4, 9},  {4, 3, 6},  {3, 5, 10}, {4, 5, 10}};
    assert(maxFlow(6, pipes, 0, 5) == 19);
    assert(maxFlow(3, {{0, 1, 7}}, 0, 2) == 0);  // nothing enters the sink
    vector<array<int, 3>> trap = {{0, 1, 1}, {1, 2, 1}, {2, 7, 1}, {0, 3, 1}, {3, 4, 1},
        {4, 2, 1}, {1, 5, 1}, {5, 6, 1}, {6, 7, 1}};
    assert(maxFlow(8, trap, 0, 7) == 2);  // needs undo
    cout << "All tests passed\n";
}
```

**Complexity:** O(V * E^2) time for a connected graph: O(V * E) rounds, and each BFS is O(V + E). O(V + E) space.

**Follow-up:** "How much flows through pipe `i`?" It is the room of edge `2 * i + 1`, the amount you can undo.

### P3. Max-flow min-cut: find the cut (Classic, Hard)

**Problem:** Each pipe can be removed at a price equal to its capacity. Return the pipes to remove, as `{from, to}`, so that no path from `s` to `t` remains and the total price is smallest.

**Example:** in the network of P2, remove `s to a` (10) and `b to d` (9). The total is `19`, the max flow.

**Pattern:** Network flow

**How to recognize it:** "cheapest way to disconnect", "block", or "separate" `s` from `t`. That is a minimum cut.

**Brute force:** try every split of the nodes into two sides: O(2^V * E).

**Key idea:** run max flow. Let S be the nodes still reachable from `s` through room. The answer is every original edge from S to outside S. The last search, the one that fails, has already marked S.

**Dry run:** after round 4 of P2, `s to a` is full but `s to b` has room 10 - 4 - 5 = 1. From `b`, `b to d` is full, and `a to b` carries nothing to undo. So S = {s, b}, as after any maximum flow. The edges `s to a` and `b to d` leave S, so they form the cut.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long send(vector<vector<long long>>& room, vector<bool>& seen, int u, int t, long long limit) {
    if (u == t) return limit;
    seen[u] = true;
    for (int v = 0; v < (int)room.size(); v++) {
        if (seen[v] || room[u][v] == 0) continue;
        long long got = send(room, seen, v, t, min(limit, room[u][v]));
        if (got > 0) {
            room[u][v] -= got;
            room[v][u] += got;  // undo room
            return got;
        }
    }
    return 0;
}

vector<pair<int, int>> minCut(int n, const vector<array<int, 3>>& pipes, int s, int t) {
    vector<vector<long long>> room(n, vector<long long>(n, 0));
    for (auto& p : pipes) room[p[0]][p[1]] += p[2];
    vector<bool> seen;
    do {
        seen.assign(n, false);
    } while (send(room, seen, s, t, LLONG_MAX) > 0);
    vector<pair<int, int>> cut;  // the failed search left seen = the source side
    for (auto& p : pipes)
        if (seen[p[0]] && !seen[p[1]]) cut.push_back({p[0], p[1]});
    return cut;
}

int main() {
    using Cut = vector<pair<int, int>>;
    vector<array<int, 3>> pipes = {{0, 1, 10}, {0, 2, 10}, {1, 2, 2}, {1, 3, 4}, {1, 4, 8},
                                   {2, 4, 9},  {4, 3, 6},  {3, 5, 10}, {4, 5, 10}};
    assert((minCut(6, pipes, 0, 5) == Cut{{0, 1}, {2, 4}}));
    assert((minCut(2, {{0, 1, 0}}, 0, 1) == Cut{{0, 1}}));  // free pipe
    assert((minCut(3, {{0, 1, 1}, {1, 2, 1}}, 0, 2) == Cut{{0, 1}}));
    cout << "All tests passed\n";
}
```

**Complexity:** with DFS on a matrix, O(V^2 * F) time for flow F and O(V^2) space beside the input. For large capacities, use P2: its last BFS marks the same set.

**Follow-up:** "Among cheapest cuts, use the fewest pipes." Change each capacity `c` to `c * (E + 1) + 1`, in `long long`. Price decides first, and the 1s count pipes.

### P4. Dinic's algorithm (Classic, Hard)

**Problem:** Max flow again, on a graph too large for one BFS per path.

**Example:** the network of P2 gives `19`.

**Pattern:** Network flow

**How to recognize it:** max flow, minimum cut or matching on a large graph.

**Key idea:** Edmonds-Karp throws each BFS away after one path. Reuse it for many.

- A node's **level** is its BFS distance from `s` through room. The **level graph** keeps only edges from level L to L + 1.
- A **blocking flow** leaves a full edge on every `s` to `t` path of the level graph.
- Each node remembers its next edge to try (`nextEdge`), so a dead end is not tried again.

One **phase** is one BFS plus one blocking flow. The distance from `s` to `t` grows after each phase, so there are at most V - 1 phases.

**Dry run:**

| Phase | Levels | Paths in the blocking flow | Total |
|---|---|---|---|
| 1 | s=0; a, b=1; c, d=2; t=3 | s,a,c,t (4); s,a,d,t (6); s,b,d,t (4) | 14 |
| 2 | s=0; b=1; d=2; a, c=3; t=4 | s,b,d,c,t (5). Node `a` is a dead end | 19 |
| 3 | `t` has no level | none, so stop | 19 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct FlowNetwork {
    struct Edge { int to; long long room; };
    vector<Edge> edges;
    vector<vector<int>> adj;
    vector<int> level, nextEdge;

    bool buildLevels(int s, int t) {
        level.assign(adj.size(), -1);
        level[s] = 0;
        queue<int> q;
        q.push(s);
        while (!q.empty()) {
            int u = q.front();
            q.pop();
            for (int e : adj[u]) {
                int v = edges[e].to;
                if (level[v] == -1 && edges[e].room > 0) {
                    level[v] = level[u] + 1;
                    q.push(v);
                }
            }
        }
        return level[t] != -1;
    }

    long long send(int u, int t, long long limit) {
        if (u == t) return limit;
        // a reference, so a useless edge is skipped for the rest of the phase
        for (int& i = nextEdge[u]; i < (int)adj[u].size(); i++) {
            int e = adj[u][i];
            int v = edges[e].to;
            if (edges[e].room == 0 || level[v] != level[u] + 1) continue;
            long long pushed = send(v, t, min(limit, edges[e].room));
            if (pushed > 0) {
                edges[e].room -= pushed;
                edges[e ^ 1].room += pushed;
                return pushed;  // i does not move: this edge may still have room
            }
        }
        return 0;
    }

    long long maxFlow(int n, const vector<array<int, 3>>& pipes, int s, int t) {
        edges.clear();
        adj.assign(n, {});
        for (auto& p : pipes) {
            adj[p[0]].push_back((int)edges.size());
            edges.push_back({p[1], p[2]});
            adj[p[1]].push_back((int)edges.size());
            edges.push_back({p[0], 0});
        }
        long long total = 0;
        while (buildLevels(s, t)) {
            nextEdge.assign(n, 0);
            while (long long pushed = send(s, t, LLONG_MAX)) total += pushed;
        }
        return total;
    }
};

int main() {
    FlowNetwork net;
    vector<array<int, 3>> pipes = {{0, 1, 10}, {0, 2, 10}, {1, 2, 2}, {1, 3, 4}, {1, 4, 8},
                                   {2, 4, 9},  {4, 3, 6},  {3, 5, 10}, {4, 5, 10}};
    assert(net.maxFlow(6, pipes, 0, 5) == 19);
    assert(net.maxFlow(2, {}, 0, 1) == 0);
    vector<array<int, 3>> trap = {{0, 1, 1}, {1, 2, 1}, {2, 7, 1}, {0, 3, 1}, {3, 4, 1},
        {4, 2, 1}, {1, 5, 1}, {5, 6, 1}, {6, 7, 1}};
    assert(net.maxFlow(8, trap, 0, 7) == 2);  // needs undo
    cout << "All tests passed\n";
}
```

**Complexity:** O(V^2 * E) time: at most V - 1 phases, and each has at most E paths (each fills an edge) of fewer than V edges, plus O(E) skipped edges. O(V + E) space.

**Follow-up:** "How fast is it for bipartite matching?" On that network it is O(E * sqrt(V)).

### P5. Project selection (Classic, Hard)

**Problem:** Project `i` pays `pay[i]` and needs the tools in `needs[i]`. Tool `j` costs `price[j]`, bought once and shared. No number is negative. Return the largest pay minus tool cost. You may choose nothing.

**Example:** tools `x` (8) and `y` (5). Project A pays 10 and needs `x`. B pays 4 and needs `x` and `y`. C pays 3 and needs `y`. The answer is `4`: take all three, 17 - 13. A alone gives 2, and B or C alone loses money.

**Pattern:** Network flow

**How to recognize it:** you choose a subset, one choice **forces** others, things earn or cost, and forced things are **shared**.

**Brute force:** try all sets of the m projects and add up the tools each needs: O(2^m * (m + k + R)), with k tools and R requirements.

**Key idea:** build this network and cut it.

```text
s --pay--> project --huge--> each tool it needs --price--> t
```

Put chosen projects and bought tools on the side of `s`. The cut pays `s to project` for every **rejected** project and `tool to t` for every **bought** tool. Each legal choice is such a cut, and each cut without a huge edge is a legal choice. So profit = total pay - (rejected pay + tool cost), and the best profit is **total pay minus the minimum cut**. "Huge" can be total pay + 1.

**Dry run:** total pay is 17.

| Choice | Rejected pay | Tool cost | Cut | Profit = 17 - cut |
|---|---|---|---|---|
| nothing | 17 | 0 | 17 | 0 |
| A | 7 | 8 | 15 | 2 |
| A, B | 3 | 13 | 16 | 1 |
| A, B, C | 0 | 13 | 13 | 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long send(vector<vector<long long>>& room, vector<bool>& seen, int u, int t, long long limit) {
    if (u == t) return limit;
    seen[u] = true;
    for (int v = 0; v < (int)room.size(); v++) {
        if (seen[v] || room[u][v] == 0) continue;
        long long got = send(room, seen, v, t, min(limit, room[u][v]));
        if (got > 0) {
            room[u][v] -= got;
            room[v][u] += got;
            return got;
        }
    }
    return 0;
}

long long bestProfit(const vector<int>& pay, const vector<int>& price,
                     const vector<vector<int>>& needs) {
    int m = pay.size(), k = price.size();
    int s = 0, t = m + k + 1, n = m + k + 2;  // projects are 1..m, tools are m+1..m+k
    long long total = accumulate(pay.begin(), pay.end(), 0LL);
    vector<vector<long long>> room(n, vector<long long>(n, 0));
    for (int i = 0; i < m; i++) {
        room[s][1 + i] = pay[i];
        for (int j : needs[i]) room[1 + i][1 + m + j] = total + 1;  // never worth cutting
    }
    for (int j = 0; j < k; j++) room[1 + m + j][t] = price[j];
    long long flow = 0, got = 0;
    do {
        vector<bool> seen(n, false);
        got = send(room, seen, s, t, LLONG_MAX);
        flow += got;
    } while (got > 0);
    return total - flow;
}

int main() {
    assert(bestProfit({10, 4, 3}, {8, 5}, {{0}, {0, 1}, {1}}) == 4);
    assert(bestProfit({}, {3}, {}) == 0);              // no projects
    assert(bestProfit({5, 5}, {8}, {{0}, {0}}) == 2);  // each alone loses, together they win
    assert(bestProfit({6, 1}, {9}, {{}, {0}}) == 6);   // needs no tool
    cout << "All tests passed\n";
}
```

**Complexity:** with n = m + k + 2 nodes, O(n^2 * F) time, where F is at most the total pay, and O(n^2) space beside the input. For large pays, run Dinic from P4.

**Follow-up:** "Which projects are chosen?" Those the failed search reaches. "A requires project B?" Add a huge edge from A to B. This is **maximum weight closure**.

### P6. Min-cost max-flow (Classic, Advanced)

**Problem:** Each pipe `{from, to, capacity, cost}` charges `cost` for every unit. Among all maximum flows from `s` to `t`, find the cheapest. Return `{flow, cost}`. The network has no cycle of negative total cost.

**Example:** workers A and B, two jobs, one job each. A costs 1 on job 1 and 2 on job 2. B costs 3 on job 1 and 10 on job 2. The answer is `{2, 5}`: A takes job 2 and B takes job 1.

**Pattern:** Network flow

**How to recognize it:** there are capacities **and** a price per unit, such as "assign every worker with minimum total cost".

**Brute force:** try all n! assignments of n workers to n jobs.

**Key idea:** push along the **cheapest** augmenting path each time. The reverse of an edge with cost `c` costs `-c`, so undoing refunds the money. Negative costs rule out plain Dijkstra, so use [Bellman-Ford](09-bellman-ford-and-spfa.md).

**Why it works:** a flow is the cheapest for its value exactly when its residual graph has no negative-cost cycle. With such a cycle, pushing around it saves money. With a cheaper flow of the same value, the difference of the two splits into residual cycles, and one is negative. The zero flow has none, as given, and no push creates one. Let `d` be the distances before a push. After it, each residual edge `u to v` among reached nodes has `cost + d[u] - d[v] >= 0`. Around a cycle `d` cancels. The rest is unchanged.

**Dry run:** all capacities are 1. The greedy choice "A takes job 1" is later repaired.

| Round | Cheapest path | Path cost | Flow | Total cost |
|---|---|---|---|---|
| 1 | s, A, job1, t | 1 | 1 | 1 |
| 2 | s, B, job1, A, job2, t | 3 - 1 + 2 = 4 | 2 | 5 |
| 3 | none | - | 2 | 5 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

pair<long long, long long> minCostMaxFlow(int n, const vector<array<int, 4>>& pipes, int s, int t) {
    struct Edge { int to; long long room, cost; };
    vector<Edge> edges;  // edge e pairs with e ^ 1
    for (auto& p : pipes) {
        edges.push_back({p[1], p[2], p[3]});
        edges.push_back({p[0], 0, -p[3]});  // undoing a unit gives its cost back
    }
    long long flow = 0, cost = 0;
    while (true) {
        vector<long long> dist(n, LLONG_MAX);
        vector<int> via(n, -1);
        dist[s] = 0;
        for (bool changed = true; changed;) {  // Bellman-Ford: relax until nothing improves
            changed = false;
            for (int e = 0; e < (int)edges.size(); e++) {
                int u = edges[e ^ 1].to, v = edges[e].to;
                if (edges[e].room == 0 || dist[u] == LLONG_MAX) continue;
                if (dist[u] + edges[e].cost >= dist[v]) continue;
                dist[v] = dist[u] + edges[e].cost;
                via[v] = e;
                changed = true;
            }
        }
        if (dist[t] == LLONG_MAX) return {flow, cost};
        long long push = LLONG_MAX;
        for (int v = t; v != s; v = edges[via[v] ^ 1].to) push = min(push, edges[via[v]].room);
        for (int v = t; v != s; v = edges[via[v] ^ 1].to) {
            edges[via[v]].room -= push;
            edges[via[v] ^ 1].room += push;
        }
        flow += push;
        cost += push * dist[t];  // dist[t] is the price of one unit on this path
    }
}

int main() {
    using Result = pair<long long, long long>;
    // s=0, A=1, B=2, job1=3, job2=4, t=5
    vector<array<int, 4>> jobs = {{0, 1, 1, 0}, {0, 2, 1, 0}, {1, 3, 1, 1},  {1, 4, 1, 2},
                                  {2, 3, 1, 3}, {2, 4, 1, 10}, {3, 5, 1, 0}, {4, 5, 1, 0}};
    assert((minCostMaxFlow(6, jobs, 0, 5) == Result{2, 5}));
    assert((minCostMaxFlow(2, {}, 0, 1) == Result{0, 0}));
    // maximum flow comes first
    assert((minCostMaxFlow(2, {{0, 1, 1, 1}, {0, 1, 1, 100}}, 0, 1) == Result{2, 101}));
    assert((minCostMaxFlow(3, {{0, 1, 2, -3}, {1, 2, 2, 1}}, 0, 2) == Result{2, -4}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(F * V * E) time in the worst case for flow F: at most F rounds of Bellman-Ford. O(V + E) space. A queue version (SPFA) is often faster, with the same worst case.

**Follow-up:** "Maximize a score instead?" Use the negated score as cost, if that creates no negative cycle. "Any amount of flow is allowed?" Stop when the cheapest path cost is no longer negative.

## Common pitfalls

1. **No reverse edges.** Greedy filling gives 1 instead of 2 in section 2. Add edges in pairs.
2. **Wrong room on the partner.** For a one-way edge it starts at 0. Starting it at `capacity` makes the edge two-way.
3. **`int` totals.** Two pipes of 2 billion carry 4 billion. Use `long long`.
4. **"The cut is every full edge."** In the chain `s, a, t` with capacities 1, both edges are full, but the cut has one. Take the edges that leave the set reached from `s`.
5. **Bad node splitting.** Incoming edges end at `v_in`, outgoing edges start at `v_out`. Otherwise the limit is bypassed.
6. **Plain Dijkstra for min-cost flow.** Reverse edges have negative costs. Use Bellman-Ford, or Dijkstra with potentials (a number per node that makes residual costs non-negative).

## Practice list

- [ ] [Find Valid Matrix Given Row and Column Sums](https://leetcode.com/problems/find-valid-matrix-given-row-and-column-sums/) (LeetCode 1605, Medium): rows send to columns.
- [ ] [Minimum Moves to Spread Stones Over Grid](https://leetcode.com/problems/minimum-moves-to-spread-stones-over-grid/) (LeetCode 2850, Medium): min-cost flow from extra stones to empty cells.
- [ ] [Maximum Compatibility Score Sum](https://leetcode.com/problems/maximum-compatibility-score-sum/) (LeetCode 1947, Medium): negated scores as costs.
- [ ] [Maximum AND Sum of Array](https://leetcode.com/problems/maximum-and-sum-of-array/) (LeetCode 2172, Hard): each slot has capacity 2.
- [ ] [Maximum Students Taking Exam](https://leetcode.com/problems/maximum-students-taking-exam/) (LeetCode 1349, Hard): good seats minus a maximum matching, sides by column parity.

## Interview questions

<details>
<summary><strong>Q1. Why do you need reverse edges?</strong></summary>

An early path can block a better total. The reverse edge lets a later path cancel that flow.

</details>

<details>
<summary><strong>Q2. How do you know the final flow is maximum?</strong></summary>

The nodes still reachable from the source form a cut that the flow fills exactly. No flow can exceed a cut.

</details>

<details>
<summary><strong>Q3. Compare Ford-Fulkerson, Edmonds-Karp and Dinic.</strong></summary>

Ford-Fulkerson takes any path, so its time depends on the flow value. Edmonds-Karp takes shortest paths, so its bound does not depend on the capacities. Dinic reuses one BFS for many shortest paths.

</details>

<details>
<summary><strong>Q4. Why can a flow count pairs without returning half units?</strong></summary>

With whole-number capacities, every push is whole. With capacity 1, an edge is used or not: "this pair is chosen".

</details>
