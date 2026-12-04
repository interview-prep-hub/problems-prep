# Strongly Connected Components

> **Level:** Advanced · **Priority:** T2 · **Time:** 180 min · **Read first:** [BFS and DFS](02-bfs-and-dfs.md), [Topological sort](06-topological-sort.md) · **Next:** [Bridges and articulation points](13-bridges-and-articulation-points.md)

A strongly connected component is a group of nodes in a directed graph where you can travel from any node to any other node. You learn to find these groups, to shrink a graph into one without cycles, and to handle graphs with one outgoing edge per node.

## Quick revision

- A **directed graph** has edges with a direction. `u -> v` lets you go from `u` to `v`, not back.
- A **strongly connected component (SCC)** is a largest possible group of nodes that can all reach each other. Every node is in exactly one SCC, even if it is alone.
- **Kosaraju:** DFS on the graph and list nodes by **finish** time. Then DFS on the **reversed** graph, from the latest finisher first. Each DFS tree is one SCC.
- **Tarjan:** one DFS. `disc[u]` is the visit number. `low[u]` starts as `disc[u]` and drops when the subtree of `u` has an edge to an earlier node still on a stack.
- `low[u] == disc[u]` means `u` was the first visited node of its SCC. Pop the stack down to `u`.
- Both run in O(V + E): V nodes, E edges.
- **Condensation:** shrink each SCC to one node. The result is always a DAG (a directed graph with no cycles).
- Label order: Kosaraju numbers SCCs in topological order. Tarjan numbers them in **reverse** topological order.
- Many hard problems become: find SCCs, then run dynamic programming (DP) on the condensation.
- A **source** SCC has no edge coming in. A **sink** SCC has no edge going out.
- Fewest edges to add to make the graph strongly connected: 0 if there is one SCC, else `max(sources, sinks)`.
- **Functional graph:** each node has exactly one outgoing edge. Every walk ends in a cycle. Walking with step numbers finds all cycles in O(n).

## How to recognize it

Ask these three questions. If all three answers are yes, think of SCCs.

1. Do the connections have a direction (one-way roads, "follows", "depends on", "points to")?
2. Can these directions form cycles?
3. Does the answer depend on which nodes can reach each other **both ways**, or would the problem become easy if all cycles disappeared?

There is one shortcut. If **every node has at most one outgoing edge**, you do not need Kosaraju or Tarjan. A simple walk is enough ([section 6](#6-functional-graphs-one-outgoing-edge-per-node)).

| Words or shapes in the problem | What they tell you |
|---|---|
| "can reach each other", "mutually reachable", "there and back" | Find the SCCs |
| "can you drive from every city to every other city?" on one-way roads | Check that there is only one SCC |
| "minimum number of one-way links to add so that everyone reaches everyone" | Condensation, then `max(sources, sinks)` |
| "minimum number of people to tell so that everyone hears" | Count the source SCCs |
| "a node that every other node can reach" | Look for exactly one sink SCC |
| "you may visit a node again, but collect its value once" | Condensation, then DP on the DAG |
| "circular dependencies must be built together, then order the groups" | SCCs, then topological order |
| `edges[i]`, `next[i]`, `favorite[i]`: one target per node | Functional graph |
| "from index i, jump to index nums[i]" | Functional graph |
| clauses such as "either A or not B must be true" | [2-SAT](17-two-sat.md), which is solved with SCCs |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| The edges have no direction | [BFS and DFS](02-bfs-and-dfs.md) or [Union-Find](07-union-find.md) | Every edge works both ways, so a plain connected component is enough. |
| "Connected if you ignore the directions" | [Union-Find](07-union-find.md) | This is called weak connectivity. It does not ask for a way back. |
| "How many different nodes can each start reach?", small n | [BFS or DFS](02-bfs-and-dfs.md) from every node | Adding up counts over successor SCCs can count a shared node twice. |
| Only "is there a cycle?" | [Cycle detection](05-cycle-detection-and-bipartite.md) | A DFS with three colors answers it with less code. |
| The graph is promised to have no cycles | [Topological sort](06-topological-sort.md) | Every SCC is a single node, so there is nothing to group. |
| "Which one road, if removed, disconnects the network?" (two-way roads) | [Bridges and articulation points](13-bridges-and-articulation-points.md) | It uses a similar `low` value, but asks about removing things. |
| One linked sequence, O(1) extra memory | [Fast and slow pointers](../05-core-patterns/03-fast-and-slow-pointers.md) | It finds the cycle from one start without a visited array. |
| Longest **simple** cycle (no repeated node) in a general directed graph | [NP-hard problems](../06-recursion-backtracking-greedy/09-np-hard-and-approximation.md), or [bitmask DP](../09-dynamic-programming/12-bitmask-dp.md) if n is tiny | An SCC does not tell you the longest cycle inside it. No fast general method is known. |

## 1. The idea in plain English

Think of a town with one-way streets. In one neighbourhood you can drive from any corner to any other corner and come back. From there, a one-way road leads to a second neighbourhood. Once you take it, you cannot return. Each neighbourhood is a strongly connected component.

Words you need:

- Node `u` **reaches** node `v` if you can follow arrows from `u` to `v`.
- A **strongly connected component** is a set of nodes where each node reaches every other one, and no further node can be added without breaking this.

Most examples use this graph, G.

```text
edges: 0->1  1->2  1->3  2->0  3->4  4->3  4->5  6->4
```

```mermaid
flowchart LR
  subgraph A["SCC {0, 1, 2}"]
    n0["0"] --> n1["1"]
    n1 --> n2["2"]
    n2 --> n0
  end
  subgraph B["SCC {3, 4}"]
    n3["3"] --> n4["4"]
    n4 --> n3
  end
  subgraph C["SCC {5}"]
    n5["5"]
  end
  subgraph D["SCC {6}"]
    n6["6"]
  end
  n1 --> n3
  n4 --> n5
  n6 --> n4
```

- `0`, `1` and `2` form a ring, so they reach each other.
- `3` and `4` point at each other.
- `1` reaches `3`, but `3` cannot get back to `1`. So they are in different SCCs.
- `5` and `6` are alone.

**A useful special case.** To test only whether the **whole** graph is strongly connected, run two searches from node 0: one on the graph and one on the reversed graph (every arrow turned around). The graph is strongly connected exactly when both searches visit every node. If they do, any `u` reaches `0` (second search) and `0` reaches any `v` (first search), so `u` reaches `v`. If one search misses a node, then some pair cannot reach each other.

## 2. Kosaraju: two passes of DFS

If you start a DFS inside a **sink** SCC (no edge leaves it), the DFS cannot escape. It visits exactly that SCC. In G, a DFS from `5` visits only `5`. A DFS from `0` visits almost everything, which tells you nothing.

So you want to start in a sink, remove it, and repeat. Kosaraju gets a safe starting order with a trick:

1. **Pass 1.** DFS over the whole graph. When a node **finishes** (its DFS call has checked all its edges and returns), add it to the end of a list.
2. **Reverse** every edge. The SCCs stay the same, because a round trip stays a round trip. But sources and sinks swap.
3. **Pass 2.** Take nodes from the **end** of the list. For each node without a label, DFS on the reversed graph. All new nodes it reaches get one new label. They form one SCC.

**Pass 1 on G.** Try start nodes 0, 1, 2 and so on. Neighbours are visited in the order of the edge list.

| Step | What happens | Finish list |
|---|---|---|
| 1 | Start at 0, go down 0, 1, 2. Node 2 only points to 0, which is visited. 2 finishes | `2` |
| 2 | From 1, go down 3, 4, 5. Node 5 has no edges. 5 finishes | `2 5` |
| 3 | 4 finishes, then 3, then 1, then 0 | `2 5 4 3 1 0` |
| 4 | Start at 6. It only points to 4, which is visited. 6 finishes | `2 5 4 3 1 0 6` |

**Pass 2 on the reversed G.** The reversed edges are `1->0, 2->1, 3->1, 0->2, 4->3, 3->4, 5->4, 4->6`.

| Take (from the end) | Already labelled? | Nodes the DFS on reversed edges finds | Label |
|---|---|---|---|
| 6 | no | 6 (it has no reversed edges) | 0 |
| 0 | no | 0, 2, 1 | 1 |
| 1 | yes | skip | |
| 3 | no | 3, 4 (their edges to 1 and 6 hit labelled nodes) | 2 |
| 4 | yes | skip | |
| 5 | no | 5 (its edge to 4 hits a labelled node) | 3 |
| 2 | yes | skip | |

The SCCs are `{6}`, `{0, 1, 2}`, `{3, 4}` and `{5}`. The full code is in [P1](#p1-kosarajus-algorithm-classic-medium).

## 3. Why Kosaraju works

Call the **finish time of an SCC** the latest finish time among its nodes.

**Claim.** If there is an edge from SCC `C` to a different SCC `D`, then `C` finishes later than `D`.

**Proof.** Look at the first node of `C` or `D` that pass 1 visits.

- **It is in `C`.** Call it `x`. At that moment no node of `C` or `D` is visited, and `x` reaches all of them without leaving `C` and `D`. So the DFS from `x` visits all of them before `x` finishes. `x` finishes after every node of `D`.
- **It is in `D`.** `D` cannot reach `C`. If it could, `C` and `D` would reach each other and be one SCC. So the DFS finishes all of `D` before it touches any node of `C`.

In both cases `C` finishes later.

**What follows.** The node at the end of the list belongs to an SCC that no other SCC points to: a source of the original graph. In the reversed graph that SCC is a sink. So the DFS from this node cannot leave it. After you label it, the same argument works for the nodes that are left. Edges into labelled SCCs are skipped.

**Why not simply start from the first finisher on the original graph?** The claim is only about the **latest** finish time of a whole SCC. Take edges `0->1, 1->0, 0->2`, with `1` visited before `2`. Node `1` finishes first. It is not in a sink: a DFS from `1` reaches `0` and then `2`, and merges two SCCs into one.

## 4. Tarjan: one pass with low-link values

Tarjan finds the SCCs during a single DFS, and it needs no reversed graph.

The DFS keeps these things:

- `disc[u]`: the visit number of `u`. The first node visited gets 0, the next gets 1, and so on.
- A **stack** of visited nodes whose SCC is not closed yet. A node is pushed when it is first visited.
- `low[u]`: the smallest `disc` that you know `u` can get back to. It starts as `disc[u]`.

The **DFS subtree** of `u` is `u` plus every node first visited while the DFS call of `u` runs. The **ancestors** of `u` are the nodes whose calls are still waiting for it.

How `low[u]` changes, for each edge `u -> v`:

| State of `v` | Action | Reason |
|---|---|---|
| Not visited | DFS into `v`, then `low[u] = min(low[u], low[v])` | Whatever the child can get back to, `u` can too. |
| Visited and still on the stack | `low[u] = min(low[u], disc[v])` | `v` has a way back up to the current path. |
| Visited and already popped | Ignore | `v` is in a closed SCC. There is no way back from it. |

When all edges of `u` are done, check `low[u] == disc[u]`. If true, pop the stack until `u` comes out. The popped nodes are one SCC.

**Dry run on G.** The stack is written bottom to top.

| Step | Event | disc / low of the node that changed | Stack | SCC closed |
|---|---|---|---|---|
| 1 | visit 0 | 0: 0 / 0 | `0` | |
| 2 | 0->1, visit 1 | 1: 1 / 1 | `0 1` | |
| 3 | 1->2, visit 2 | 2: 2 / 2 | `0 1 2` | |
| 4 | 2->0, 0 is on the stack | 2: 2 / **0** | `0 1 2` | |
| 5 | 2 done (0 != 2), back to 1 | 1: 1 / **0** | `0 1 2` | |
| 6 | 1->3, visit 3 | 3: 3 / 3 | `0 1 2 3` | |
| 7 | 3->4, visit 4 | 4: 4 / 4 | `0 1 2 3 4` | |
| 8 | 4->3, 3 is on the stack | 4: 4 / **3** | `0 1 2 3 4` | |
| 9 | 4->5, visit 5 | 5: 5 / 5 | `0 1 2 3 4 5` | |
| 10 | 5 done (5 == 5) | no change | `0 1 2 3 4` | `{5}` |
| 11 | back to 4, then 4 done (3 != 4) | 4: 4 / 3 | `0 1 2 3 4` | |
| 12 | back to 3, then 3 done (3 == 3) | 3: 3 / 3 | `0 1 2` | `{4, 3}` |
| 13 | back to 1, then 1 done (0 != 1) | 1: 1 / 0 | `0 1 2` | |
| 14 | back to 0, then 0 done (0 == 0) | 0: 0 / 0 | empty | `{2, 1, 0}` |
| 15 | new start: visit 6 | 6: 6 / 6 | `6` | |
| 16 | 6->4, 4 is already popped, ignore | 6: 6 / 6 | `6` | |
| 17 | 6 done (6 == 6) | no change | empty | `{6}` |

Look at step 16. If you used `disc[4] = 4` there, `low[6]` would become 4. Then `6` would never close as its own SCC.

**Why `low[u] == disc[u]` is exactly the right test.** The **root** of an SCC is its first visited node. The test must pick out exactly the roots. Look at the moment `u` finishes, and assume every SCC closed earlier was correct (induction).

- **If `low[u] < disc[u]`, then `u` is not a root.** The subtree of `u` has an edge to a stack node `w` with `disc[w] < disc[u]`. If `w` has finished, it failed the test, so it reaches a stack node with a smaller `disc`. Repeat until you hit an unfinished node `a`, which is an ancestor of `u`. Now `u` reaches `w`, `w` reaches `a`, and `a` reaches `u`. So `u` shares an SCC with an earlier node.
- **If `u` is not a root, then `low[u] < disc[u]`.** The root `r` is an ancestor of `u`, because the DFS from `r` visits its whole SCC. Take a path from `u` to `r`, and its first edge `x -> y` that leaves the subtree of `u`. `y` was not new when `x` looked at it, or it would be inside the subtree. So `disc[y] < disc[u]`. `y` is in the SCC of `r`, which is still open, so `y` is on the stack. Therefore `low[u] <= disc[y] < disc[u]`.

When the test is true, every node above `u` on the stack failed it, so each reaches an earlier stack node. Repeating this must end at `u`, because going below `u` would make `low[u]` smaller. So these nodes and `u` form the SCC, and no member is missing. The full code is in [P2](#p2-tarjans-scc-algorithm-classic-hard).

### Kosaraju or Tarjan?

| | Kosaraju | Tarjan |
|---|---|---|
| DFS passes | 2 | 1 |
| Needs the reversed graph | yes | no |
| SCC labels come out in | topological order (label 0 is a source) | reverse topological order (label 0 is a sink) |
| Easier to | remember and explain | extend to related ideas that use `low` |

**Topological order** means that every edge goes from an earlier item to a later one.

## 5. The condensation DAG and DP on it

Shrink every SCC to one node. Keep an edge between two shrunk nodes if some original edge joins the two SCCs. This new graph is the **condensation**. For G, using Tarjan's labels:

```text
c3 {6}  ----------------+
                        v
c2 {0,1,2}  -------->  c1 {3,4}  -------->  c0 {5}

sources: c3, c2        sink: c0
```

**It never has a cycle.** If SCC `C` reached SCC `D` and `D` reached `C`, all their nodes would reach each other. Then they would be one SCC, not two.

So every tool for a DAG now works. With Tarjan's labels you do not even need a topological sort. Every edge between two SCCs goes from a **higher** label to a **lower** one, because the SCC you point to closes first. If you handle labels 0, 1, 2 and so on, all successors are ready.

**Example question.** Each node has a value of 0 or more. You may start anywhere and walk along the arrows. You may visit a node many times, but you collect its value only once. What is the largest total?

Inside an SCC you can visit every node and still leave from any node you like. So you take the whole SCC. The state is:

`best[c] = (sum of values in c) + (largest best[d] over edges c -> d, or 0)`

With every value equal to 1, G gives:

| Label c | Nodes | Sum | Successors | best[c] |
|---|---|---|---|---|
| 0 | `{5}` | 1 | none | 1 |
| 1 | `{3, 4}` | 2 | 0 | 2 + 1 = 3 |
| 2 | `{0, 1, 2}` | 3 | 1 | 3 + 3 = 6 |
| 3 | `{6}` | 1 | 1 | 1 + 3 = 4 |

The answer is 6.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// comp must come from Tarjan: every edge u->v has comp[u] >= comp[v]. Values are 0 or more.
long long bestWalk(const vector<vector<int>>& edges, const vector<int>& comp,
                   int compCount, const vector<int>& value) {
    vector<long long> total(compCount, 0), best(compCount, 0);
    for (int u = 0; u < (int)comp.size(); u++) total[comp[u]] += value[u];
    vector<vector<int>> dag(compCount);
    for (const auto& e : edges)
        if (comp[e[0]] != comp[e[1]]) dag[comp[e[0]]].push_back(comp[e[1]]);
    long long answer = 0;
    for (int c = 0; c < compCount; c++) {  // successors have smaller labels, so they are ready
        long long tail = 0;
        for (int d : dag[c]) tail = max(tail, best[d]);
        best[c] = total[c] + tail;
        answer = max(answer, best[c]);
    }
    return answer;
}

int main() {
    vector<vector<int>> edges = {{0,1},{1,2},{1,3},{2,0},{3,4},{4,3},{4,5},{6,4}};
    vector<int> comp = {2, 2, 2, 1, 1, 0, 3};
    assert(bestWalk(edges, comp, 4, {1, 1, 1, 1, 1, 1, 1}) == 6);
    assert(bestWalk(edges, comp, 4, {1, 1, 1, 1, 1, 1, 10}) == 13);  // start at 6: 10 + 3
    assert(bestWalk({}, {0, 1}, 2, {4, 9}) == 9);                    // no edges: best single node
    assert(bestWalk({{0,1},{1,0}}, {0, 0}, 1, {2000000000, 2000000000}) == 4000000000LL);
    cout << "All tests passed\n";
}
```

The condensation also shows that with exactly one sink, its nodes are the ones every node can reach. With two or more sinks, no such node exists.

## 6. Functional graphs: one outgoing edge per node

A **functional graph** is a directed graph where every node has exactly one outgoing edge. You can store it as one array: `next[i]` is where `i` points. LeetCode often allows `-1` for "no edge", so "at most one".

```text
next = [1, 2, 3, 1, 0, 2, 7, 6]

4 ---> 0 ---> 1 ---> 2 <--- 5
              ^      |
              |      v
              +----- 3

6 <---> 7
```

Its shape is always the same:

- **Every walk ends in a cycle.** There are only n nodes, so a walk must repeat a node. After that it repeats the same steps forever. (With `-1` allowed, a walk may instead stop.)
- **Each connected piece has exactly one cycle.** Ignore directions. A piece with k nodes has k edges. A tree on k nodes uses k - 1 edges, so exactly one extra edge makes exactly one cycle. (With `-1` allowed, a piece has at most one.)
- **The other nodes form trees that flow into the cycle.** In the picture, `4 -> 0` and `5` are such tails.
- Each cycle is one SCC. Every tail node is an SCC alone.

| Task | Tool |
|---|---|
| Find every cycle and its length | Walk with step numbers ([P3](#p3-longest-cycle-in-a-graph-leetcode-2360-hard)) |
| Split cycle nodes from tail nodes, and measure the tails | Remove nodes with no incoming edge, again and again ([P5](#p5-maximum-employees-to-be-invited-to-a-meeting-leetcode-2127-hard)) |
| "Where am I after k steps?" for many queries with huge k | [Binary lifting](../12-advanced-data-structures/09-lca-and-binary-lifting.md), or reduce k by the cycle length once inside the cycle |
| `next` is a permutation (each node also has one incoming edge) | Only cycles, no tails. Walk each unvisited node until you return |

## 7. Solved problems

### P1. Kosaraju's algorithm (Classic, Medium)

**Problem:** You get a directed graph with `n` nodes (0 to n - 1) and a list of edges `[u, v]`. Give every node a label so that two nodes share a label exactly when they are in the same SCC.

**Example:** G with `n = 7` gives `[1, 1, 1, 2, 2, 3, 0]`. Node 6 is first in topological order, so it has label 0.

**Pattern:** Strongly connected components

**How to recognize it:** The task asks for groups of nodes that reach each other both ways, in a directed graph.

**Brute force:** Search from every node, then group `u` and `v` if each reaches the other. O(V * (V + E)) time and O(V^2) space, too slow for 100,000 nodes.

**Key idea:** DFS finish order tells you where to start. On the reversed graph, each new DFS from the latest finisher stays inside one SCC.

**Dry run:** [Section 2](#2-kosaraju-two-passes-of-dfs) traces both passes on G.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> kosaraju(int n, const vector<vector<int>>& edges) {
        vector<vector<int>> graph(n), backward(n);
        for (const auto& e : edges) {
            graph[e[0]].push_back(e[1]);
            backward[e[1]].push_back(e[0]);
        }
        vector<bool> visited(n, false);
        vector<int> finishList;
        for (int u = 0; u < n; u++)
            if (!visited[u]) fillList(u, graph, visited, finishList);
        vector<int> comp(n, -1);
        int count = 0;
        for (int i = n - 1; i >= 0; i--) {  // latest finisher first
            int u = finishList[i];
            if (comp[u] == -1) assignLabel(u, count++, backward, comp);
        }
        return comp;
    }

private:
    void fillList(int u, const vector<vector<int>>& graph, vector<bool>& visited,
                  vector<int>& finishList) {
        visited[u] = true;
        for (int v : graph[u])
            if (!visited[v]) fillList(v, graph, visited, finishList);
        finishList.push_back(u);  // added only after everything below u is done
    }

    void assignLabel(int u, int label, const vector<vector<int>>& backward, vector<int>& comp) {
        comp[u] = label;
        for (int v : backward[u])
            if (comp[v] == -1) assignLabel(v, label, backward, comp);
    }
};

int main() {
    Solution solution;
    vector<vector<int>> g = {{0,1},{1,2},{1,3},{2,0},{3,4},{4,3},{4,5},{6,4}};
    assert((solution.kosaraju(7, g) == vector<int>{1, 1, 1, 2, 2, 3, 0}));
    assert((solution.kosaraju(1, {}) == vector<int>{0}));
    assert((solution.kosaraju(3, {}) == vector<int>{2, 1, 0}));  // no edges: three SCCs
    // The first finisher (node 1) is not in a sink.
    assert((solution.kosaraju(4, {{0,1},{1,0},{0,2},{2,3},{3,2}}) == vector<int>{0, 0, 1, 1}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(V + E) time, because each pass visits every node once and every edge once. O(V + E) space for the two adjacency lists, the arrays and a recursion stack of depth up to V.

**Edge cases:** no edges; one node; self-loops (edges from a node to itself) and repeated edges, both harmless.

### P2. Tarjan's SCC algorithm (Classic, Hard)

**Problem:** The same task as P1, but with a single DFS and without building the reversed graph.

**Example:** G with `n = 7` gives `[2, 2, 2, 1, 1, 0, 3]`. The SCC `{5}` closes first, so it gets label 0.

**Pattern:** Strongly connected components

**How to recognize it:** You need SCCs, often followed by DP on the condensation, where the reverse topological label order saves a step.

**Key idea:** A node is the root of its SCC exactly when nothing in its subtree gets back to an earlier node that is still on the stack.

**Dry run:** [Section 4](#4-tarjan-one-pass-with-low-link-values) traces every step on G.

A visited node is on the stack exactly when it has no label yet. So the code needs no separate "on stack" array.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> tarjan(int n, const vector<vector<int>>& edges) {
        graph.assign(n, {});
        for (const auto& e : edges) graph[e[0]].push_back(e[1]);
        disc.assign(n, -1);
        low.assign(n, 0);
        comp.assign(n, -1);
        open.clear();
        timer = count = 0;
        for (int u = 0; u < n; u++)
            if (disc[u] == -1) dfs(u);
        return comp;
    }

private:
    vector<vector<int>> graph;
    vector<int> disc, low, comp, open;  // open: the stack of nodes with no closed SCC
    int timer = 0, count = 0;

    void dfs(int u) {
        disc[u] = low[u] = timer++;
        open.push_back(u);
        for (int v : graph[u]) {
            if (disc[v] == -1) {
                dfs(v);
                low[u] = min(low[u], low[v]);
            } else if (comp[v] == -1) {  // still open, so there is a way back from v
                low[u] = min(low[u], disc[v]);
            }
        }
        if (low[u] != disc[u]) return;  // u belongs to the SCC of a node above it
        int w;
        do {
            w = open.back();
            open.pop_back();
            comp[w] = count;
        } while (w != u);
        count++;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> g = {{0,1},{1,2},{1,3},{2,0},{3,4},{4,3},{4,5},{6,4}};
    assert((solution.tarjan(7, g) == vector<int>{2, 2, 2, 1, 1, 0, 3}));
    assert((solution.tarjan(1, {}) == vector<int>{0}));
    assert((solution.tarjan(3, {{0,1},{1,2},{2,0}}) == vector<int>{0, 0, 0}));
    assert((solution.tarjan(3, {}) == vector<int>{0, 1, 2}));
    // Self-loop, plus two rings that share node 1.
    assert((solution.tarjan(4, {{0,0},{0,1},{1,2},{2,1},{1,3},{3,1}}) == vector<int>{1, 0, 0, 0}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(V + E) time, because each node is visited, pushed and popped once, and each edge is looked at once. O(V + E) space with the adjacency list. The other arrays and the recursion stack take O(V).

**Edge cases:** an edge into an already closed SCC; self-loops; a long chain, which makes the recursion V deep.

**Follow-up:** "Remove the recursion." Keep your own stack of DFS nodes and, for each node, the index of its next edge. When a node has no edges left, run the root test, pop it, and update the `low` of the node below it.

### P3. Longest Cycle in a Graph ([LeetCode 2360](https://leetcode.com/problems/longest-cycle-in-a-graph/), Hard)

**Problem:** Each of `n` nodes has at most one outgoing edge: `edges[i]` is its target, or `-1`. Return the number of nodes in the longest cycle, or `-1` if there is no cycle.

**Example:** `edges = [3, 3, 4, 2, 3]` gives `3`, from the cycle `2 -> 4 -> 3 -> 2`.

**Pattern:** Functional graph

**How to recognize it:** "At most one outgoing edge" and "cycle". From any node there is only one way to walk, so no real search is needed.

**Brute force:** Walk from every node with a fresh visited array until the walk stops or repeats. O(n^2) time, too slow for n = 100,000.

**Key idea:** Number every step with one counter that never resets. If a walk hits a visited node whose number belongs to **this** walk, it found a new cycle. The length is the difference of the step numbers. If the number is older, this walk only ran into old ground.

**Dry run:**

| Start | Nodes numbered in this walk | Next node | Its number | Result |
|---|---|---|---|---|
| 0 | 0:1, 3:2, 2:3, 4:4 | 3 | 2, in this walk | cycle of length 5 - 2 = 3 |
| 1 | 1:5 | 3 | 2, older than 5 | no new cycle |
| 2, 3, 4 | already visited | | | nothing |

Node 0 was numbered in the first walk but is not in the cycle. The subtraction starts at node 3, so the tail is not counted.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int longestCycle(vector<int>& edges) {
        int n = edges.size();
        vector<int> seenAt(n, 0);  // step number of the first visit, 0 means never
        int step = 1, best = -1;
        for (int start = 0; start < n; start++) {
            int walkStart = step;
            int u = start;
            while (u != -1 && seenAt[u] == 0) {
                seenAt[u] = step++;
                u = edges[u];
            }
            // A node numbered before walkStart was handled by an earlier walk.
            if (u != -1 && seenAt[u] >= walkStart) best = max(best, step - seenAt[u]);
        }
        return best;
    }
};

int main() {
    Solution solution;
    auto solve = [&](vector<int> edges) { return solution.longestCycle(edges); };
    assert(solve({3, 3, 4, 2, 3}) == 3);
    assert(solve({2, -1, 3, 1}) == -1);   // one path, no cycle
    assert(solve({1, 0, 3, 4, 2}) == 3);  // two cycles, of length 2 and 3
    assert(solve({1, 0, 0}) == 2);        // node 2 walks into an old cycle
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because every node gets a number once and each walk takes one extra look. O(n) space for the numbers.

**Edge cases:** all `-1`; a tail that enters a cycle found earlier; one cycle that uses all nodes.

**Follow-up:** "Could Tarjan solve it?" Yes. The answer is the size of the largest SCC with at least 2 nodes, or -1 if there is none (there are no self-loops here). With one outgoing edge per node, such an SCC is exactly one cycle. This fails in general graphs.

### P4. Minimum edges to add to make a graph strongly connected (Classic, Hard)

**Problem:** Given a directed graph with `n >= 1` nodes, return the smallest number of directed edges you must add so that every node can reach every other node.

**Example:** G needs `2` new edges, for example `5->6` and `5->0`. Then the sink `{5}` leads back to both sources.

**Pattern:** Strongly connected components

**How to recognize it:** "Fewest links to add" plus "everyone reaches everyone" on one-way links. Inside an SCC nothing is missing, so only the condensation matters.

**Brute force:** Try every set of 1 new edge, then of 2, and so on, and test each result with two searches. There are at most V^(2k) sets of k edges, and each test costs O(V + E + k).

**Key idea:** If there is one SCC, the answer is 0. Otherwise let `s` be the number of sources and `t` the number of sinks in the condensation. The answer is `max(s, t)`.

**Why at least `max(s, t)`:** every source needs a new incoming edge, and one edge enters only one SCC. So you need `s` edges or more. In the same way every sink needs a new outgoing edge, so you need `t` or more.

**Why `max(s, t)` edges are enough:**

1. While `s >= 2` and `t >= 2`, add one edge from a sink `x` to a source `b` that lowers both counts by one. If some `b` cannot reach some `x`, take that pair. No new cycle appears, `x` stops being a sink and `b` stops being a source.
2. Otherwise every source reaches every sink. Take any pair. The edge creates a cycle that merges into one SCC `M`. Another source still leads into `M`, and `M` still leads to another sink. So `M` is neither a source nor a sink.
3. Now `s = 1` or `t = 1`. If `s = 1`, add an edge from every sink to the source. Every node reaches some sink, so it reaches the source, which reaches everything. The case `t = 1` is the mirror image.

Each step in 1 or 2 uses one edge for one source and one sink. The total is `max(s, t)`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minEdgesToAdd(int n, const vector<vector<int>>& edges) {
        vector<vector<int>> graph(n);
        for (const auto& e : edges) graph[e[0]].push_back(e[1]);
        vector<int> disc(n, -1), low(n, 0), comp(n, -1), open;
        int timer = 0, count = 0;
        function<void(int)> dfs = [&](int u) {  // Tarjan, as in P2
            disc[u] = low[u] = timer++;
            open.push_back(u);
            for (int v : graph[u]) {
                if (disc[v] == -1) {
                    dfs(v);
                    low[u] = min(low[u], low[v]);
                } else if (comp[v] == -1) {
                    low[u] = min(low[u], disc[v]);
                }
            }
            if (low[u] != disc[u]) return;
            int w;
            do {
                w = open.back();
                open.pop_back();
                comp[w] = count;
            } while (w != u);
            count++;
        };
        for (int u = 0; u < n; u++)
            if (disc[u] == -1) dfs(u);
        if (count == 1) return 0;  // the lone SCC looks like a source and a sink, but needs nothing

        vector<bool> hasIn(count, false), hasOut(count, false);
        for (const auto& e : edges) {
            int from = comp[e[0]], to = comp[e[1]];
            if (from != to) hasOut[from] = hasIn[to] = true;  // inner edges do not count
        }
        int sources = std::count(hasIn.begin(), hasIn.end(), false);
        int sinks = std::count(hasOut.begin(), hasOut.end(), false);
        return max(sources, sinks);
    }
};

int main() {
    Solution solution;
    vector<vector<int>> g = {{0,1},{1,2},{1,3},{2,0},{3,4},{4,3},{4,5},{6,4}};
    assert(solution.minEdgesToAdd(7, g) == 2);
    g.push_back({5,6});
    g.push_back({5,0});
    assert(solution.minEdgesToAdd(7, g) == 0);
    assert(solution.minEdgesToAdd(1, {}) == 0);                 // one node
    assert(solution.minEdgesToAdd(3, {}) == 3);                 // three lone nodes form a ring
    assert(solution.minEdgesToAdd(4, {{0,1},{0,2}}) == 3);      // sources {0,3}, sinks {1,2,3}
    cout << "All tests passed\n";
}
```

**Complexity:** O(V + E) time for Tarjan plus one pass over the edges. O(V + E) space.

**Edge cases:** one SCC (return 0, not 1); an isolated node, which is both a source and a sink.

**Follow-up:** "A message spreads along the arrows. How few people must you tell so that all hear it?" Tell one person in each source SCC: the answer is `s`. Nothing else reaches a source, and the sources reach all.

### P5. Maximum Employees to Be Invited to a Meeting ([LeetCode 2127](https://leetcode.com/problems/maximum-employees-to-be-invited-to-a-meeting/), Hard)

**Problem:** Employee `i` has one favorite `favorite[i]` (never themself). An invited employee comes only if they sit next to their favorite at one round table. Return the most employees you can invite.

**Example:** `favorite = [1, 0, 0, 2, 1, 1, 7, 6]` gives `7`. Seat them in the order `3 2 0 1 4 6 7` around the table. Employee 5 stays home.

**Pattern:** Functional graph

**How to recognize it:** One favorite per person is one outgoing edge per node. "Sit next to your favorite" at a round table asks which cycles, and chains into them, fit in one circle.

**Brute force:** Try every subset and seating order: factorial time.

**Key idea:** Each guest's favorite is also a guest. So following favorites stays at the table and reaches a cycle. There are two very different kinds.

- **A cycle of 3 or more.** Its members must sit in cycle order, and that closes the circle by itself. Nobody else fits. So this table is one cycle.
- **A cycle of 2** (`a` and `b` like each other). They sit together, and each has one free side. Someone who likes `a` can sit there, then someone who likes that person, and so on. This gives the longest chain into `a`, then `a b`, then the longest chain into `b`. A person has only one free side, so a chain cannot branch. Both ends of this line are happy, so **all such lines can share one table**.

Answer: the larger of (longest cycle of 3 or more) and (sum of the lines of all 2-cycles).

To measure chains, repeatedly remove nodes that nobody left points to. Let `depth[v]` be the longest chain that ends just before `v`. When you remove `u`, update `depth[favorite[u]]` with `depth[u] + 1`. The nodes never removed are exactly the cycle nodes.

**Dry run:** on the example. At first nobody points to 3, 4 or 5.

| Removed u | favorite[u] | New depth of favorite[u] | Becomes removable |
|---|---|---|---|
| 3 | 2 | 1 | 2 |
| 4 | 1 | 1 | |
| 5 | 1 | 1 (a tie, so 4 or 5 sits, not both) | |
| 2 | 0 | 2 | |

Nodes 0, 1, 6 and 7 remain. The pair `(0, 1)` gives 2 + 2 + 1 = 5. The pair `(6, 7)` gives 2 + 0 + 0 = 2. The sum is 7, and there is no cycle of 3 or more.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maximumInvitations(vector<int>& favorite) {
        int n = favorite.size();
        vector<int> incoming(n, 0), depth(n, 0);
        for (int f : favorite) incoming[f]++;
        queue<int> ready;
        for (int u = 0; u < n; u++)
            if (incoming[u] == 0) ready.push(u);
        while (!ready.empty()) {
            int u = ready.front();
            ready.pop();
            int v = favorite[u];
            depth[v] = max(depth[v], depth[u] + 1);  // keep only the longest chain into v
            if (--incoming[v] == 0) ready.push(v);
        }

        int longestRing = 0, pairTotal = 0;
        for (int start = 0; start < n; start++) {
            // Only unhandled cycle nodes still have incoming > 0.
            int length = 0;
            for (int u = start; incoming[u] > 0; u = favorite[u]) {
                incoming[u] = 0;
                length++;
            }
            if (length == 2) pairTotal += 2 + depth[start] + depth[favorite[start]];
            else longestRing = max(longestRing, length);
        }
        return max(longestRing, pairTotal);
    }
};

int main() {
    Solution solution;
    auto solve = [&](vector<int> favorite) { return solution.maximumInvitations(favorite); };
    assert(solve({1, 0, 0, 2, 1, 1, 7, 6}) == 7);
    assert(solve({2, 2, 1, 2}) == 3);
    assert(solve({1, 2, 0}) == 3);               // a ring of 3
    assert(solve({3, 0, 1, 4, 1}) == 4);         // a ring of 4 with one person left out
    assert(solve({1, 0}) == 2);                  // smallest input
    assert(solve({1, 2, 0, 4, 3, 6, 5}) == 4);   // two pairs together beat the ring of 3
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because every node is removed once or walked once in its cycle. O(n) space for the counts, depths and queue.

**Edge cases:** several 2-cycles (add them, do not take the maximum); chains into a large cycle (useless).

## Common pitfalls

1. **Wrong order in Kosaraju.** Adding a node on entry, or reading the list from the front, can merge SCCs. Add on finish and read from the end.
2. **Second pass on the original graph.** The DFS walks out of the source SCC and swallows others. Use the reversed graph.
3. **Using any visited node for `low` in Tarjan.** `if (visited[v]) low[u] = min(low[u], disc[v])` also takes edges into closed SCCs. Update only if `v` is still on the stack.
4. **Starting the DFS only from node 0.** Some nodes may never get a label. Loop over all nodes.
5. **Counting inner edges in the condensation.** An edge inside an SCC does not make it "have an incoming edge". Check `comp[u] != comp[v]` first.
6. **Treating the largest SCC as the longest cycle.** Two rings that share one node form one SCC, but no simple cycle covers both. The shortcut in P3 needs one outgoing edge per node.
7. **Counting an old cycle in a functional graph walk.** With only a `visited` flag, a tail that hits an old cycle looks like a new one. Compare with the step number where this walk began.
8. **Deep recursion.** A long chain can overflow the call stack. Be ready to use your own stack (see the P2 follow-up).

## Practice list

- [ ] [Array Nesting](https://leetcode.com/problems/array-nesting/) (LeetCode 565, Medium): a permutation, so measure each cycle once.
- [ ] [Circular Array Loop](https://leetcode.com/problems/circular-array-loop/) (LeetCode 457, Medium): a functional graph where a valid cycle has one direction and length above 1.
- [ ] [Find Closest Node to Given Two Nodes](https://leetcode.com/problems/find-closest-node-to-given-two-nodes/) (LeetCode 2359, Medium): walk from both starts and store the distances.
- [ ] [Find Eventual Safe States](https://leetcode.com/problems/find-eventual-safe-states/) (LeetCode 802, Medium): find the nodes that cannot reach any cycle.
- [ ] [Detonate the Maximum Bombs](https://leetcode.com/problems/detonate-the-maximum-bombs/) (LeetCode 2101, Medium): n is small, so search from every bomb.
- [ ] [Count Visited Nodes in a Directed Graph](https://leetcode.com/problems/count-visited-nodes-in-a-directed-graph/) (LeetCode 2876, Hard): a cycle node answers the cycle length, a tail node answers 1 plus its target.
- [ ] [Largest Color Value in a Directed Graph](https://leetcode.com/problems/largest-color-value-in-a-directed-graph/) (LeetCode 1857, Hard): detect a cycle, else DP on the DAG for each color.
- [ ] [Maximize Value of Function in a Ball Passing Game](https://leetcode.com/problems/maximize-value-of-function-in-a-ball-passing-game/) (LeetCode 2836, Hard): binary lifting on a functional graph.

## Interview questions

<details>
<summary><strong>Q1. What is an SCC? What is it in an undirected graph?</strong></summary>

It is a largest set of nodes in a directed graph where all reach each other. In an undirected graph that is just a connected component, so DFS or Union-Find is enough.

</details>

<details>
<summary><strong>Q2. Why does Kosaraju use the reversed graph?</strong></summary>

The node that finishes last lies in a source SCC. A DFS from a source on the original graph can leak into other SCCs. After reversing, that SCC has no way out, so the DFS collects exactly its nodes.

</details>

<details>
<summary><strong>Q3. What does low[u] mean, and why must v be on the stack?</strong></summary>

It is the smallest of `disc[u]` and the visit numbers of stack nodes that the DFS subtree of `u` has an edge to. A node that has left the stack is in a finished SCC. It has no path back to `u`, or `u` would be in that SCC. So that edge must not lower `low[u]`.

</details>

<details>
<summary><strong>Q4. Why can the condensation not contain a cycle?</strong></summary>

A cycle would let its SCCs reach each other. Then they would be one SCC.

</details>
