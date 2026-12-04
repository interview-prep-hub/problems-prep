# Cycle Detection and Bipartite Graphs

> **Level:** Intermediate · **Priority:** T1 · **Time:** 210 min · **Read first:** [BFS and DFS](02-bfs-and-dfs.md) · **Next:** [Topological sort](06-topological-sort.md)

This chapter answers two questions about a graph. Does it contain a loop? Can you split its nodes into two groups so that no edge stays inside a group? Both are answered with one DFS or BFS and a little extra memory for each node.

## Quick revision

- A **cycle** is a route that starts and ends at the same node and uses no edge twice. Its length is its number of edges.
- **Undirected cycle, DFS:** a visited neighbor that is **not your parent** means there is a cycle.
- **Undirected cycle, Union-Find:** an edge whose two ends are **already in the same group** closes a cycle.
- A **tree** is a connected graph with no cycle. Check two things: exactly n - 1 edges, and no cycle (or: connected).
- **Directed cycle, three colors:** white (not started), gray (on the current path), black (finished). An edge to a **gray** node means a cycle.
- **Two colors are wrong** for directed graphs. "Visited before" does not mean "on my current path".
- A node is **safe** when no path from it can reach a cycle. In the three-color DFS, safe nodes become black and unsafe nodes stay gray.
- A graph is **bipartite** when two colors are enough and every edge joins different colors.
- A graph is bipartite **exactly when it has no cycle of odd length**.
- Bipartite check: color a start node, give each neighbor the opposite color, and fail on an edge with equal colors.
- **Greedy coloring:** if every node has fewer than k neighbors, k colors always work. Give each node any color its neighbors do not use.
- Greedy coloring does **not** always use the fewest colors.
- The **girth** is the length of the shortest cycle. Run BFS from every node. For a visited non-parent neighbor, `dist[u] + dist[v] + 1` is a candidate.
- Always start a search from **every unvisited node**, because a graph may have several separate parts.
- One DFS or BFS costs O(V + E), where V is the number of nodes and E is the number of edges.

## How to recognize it

Ask these questions. If all three answers are yes, this chapter applies.

1. Can you name **nodes** (things) and **edges** (relations between two things)?
2. Is the question about a **loop** (a circular dependency, an extra connection, a walk that never ends) or about **two sides or colors** ("these two must differ")?
3. Does only the shape of the graph matter, with no weights to add up?

Then check two details. Do the edges have a **direction**? Do you need **yes or no**, the **shortest** cycle, or the affected **nodes**?

```mermaid
flowchart TD
    A["What does the problem ask?"] --> B{"Loop or colors?"}
    B -->|"2 colors or groups"| C["Bipartite check"]
    B -->|"3 or more colors"| K["Greedy if degrees are small, else search"]
    B -->|"Loop"| F{"Need the shortest loop?"}
    F -->|"Yes"| G["BFS from every node"]
    F -->|"No"| D{"Do edges have a direction?"}
    D -->|"Yes"| E["Three-color DFS, or topological sort"]
    D -->|"No"| H{"Do edges arrive one by one?"}
    H -->|"Yes"| I["Union-Find"]
    H -->|"No"| J["DFS with a parent check"]
```

| Words in the problem | What they tell you |
|---|---|
| "is this a valid tree" | Undirected: n - 1 edges and no cycle |
| "redundant connection", "one edge too many", "which edge creates a loop" | Union-Find, and stop at the first edge that joins one group to itself |
| "can you finish all courses", "circular dependency", "deadlock" | Directed cycle: three colors or [topological sort](06-topological-sort.md) |
| "eventually reaches an end", "safe states", "every path terminates" | A node is good when it cannot reach a cycle |
| "all paths from source end at destination" | Three colors, plus a rule for dead ends |
| "split into two groups", "two teams", "people who dislike each other" | Bipartite check |
| "colors must alternate along every edge", with 2 colors | Bipartite check |
| "no two neighbors alike", 4 colors, "each node has at most 3 neighbors" | Greedy coloring |
| "length of the shortest cycle", "girth" | BFS from every node |
| "joined nodes sit in groups exactly 1 apart", "maximum number of groups" | Bipartite check, then the most BFS layers in each part |
| n is very small (about 20 or less) and 3 or more colors | Search over choices: the problem is hard in general |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| A loop in a linked list, or each item has exactly one "next" and O(1) space is wanted | [Fast and slow pointers](../05-core-patterns/03-fast-and-slow-pointers.md) | With one way out of each node, two pointers find the loop without a visited array. |
| "return a valid order of the tasks" | [Topological sort](06-topological-sort.md) | It detects the cycle and also builds the order. |
| Only "are these connected?" while groups keep merging | [Union-Find](07-union-find.md) | No coloring or path is needed. |
| "find every group of nodes that can all reach each other" | [Strongly connected components](12-strongly-connected-components.md) | One cycle test does not split the graph into groups. |
| "which edge, if removed, disconnects the network" | [Bridges and articulation points](13-bridges-and-articulation-points.md) | You need the edges that lie on **no** cycle, all of them. |
| "two groups with equal sums" | [0/1 knapsack](../09-dynamic-programming/04-zero-one-knapsack.md) | No pair is forbidden. Only totals matter. |
| "match as many workers to jobs as possible" | [Bipartite matching](16-bipartite-matching.md) | The two groups are already known. The task is to pair them. |
| "is there a cycle with negative total weight" | [Bellman-Ford](09-bellman-ford-and-spfa.md) | Weights matter, and colors ignore them. |
| 3 or more colors and no degree limit | [Constraint search](../06-recursion-backtracking-greedy/04-backtracking-constraint-search.md) | Greedy can fail, so you must try choices and undo them. |

## 1. The idea in plain English

Think of a town. Squares are nodes and streets are edges. You take a walk. A **cycle** means you can return to your starting square without walking along any street twice.

```text
No cycle (a tree)        Has a cycle

0 --- 1 --- 2            0 --- 1
      |                        | \
      3                        |  \
                               2 --- 3     cycle: 1 - 2 - 3 - 1
```

Streets can be **one-way**. Then the graph is **directed**, and a cycle must follow the arrows.

```text
0 -> 1 -> 2              0 -> 1
     ^    |              |    |
     |    v              v    v
     +--- 3              2 -> 3
cycle: 1 -> 2 -> 3 -> 1  no cycle: you can never get back
```

The second question is about **two teams**. Each edge joins two rivals. Can you give every player a red or a blue shirt so that rivals never wear the same color?

```text
square: possible         triangle: impossible

R --- B                       R
|     |                      / \
B --- R                     B---?     "?" touches both R and B
```

A graph where this is possible is called **bipartite** ("two parts").

## 2. Undirected cycles: DFS with a parent check

DFS (depth-first search) walks as far as it can, then steps back. Take the graph with edges `0-1`, `1-2`, `1-3`, `2-3`.

The **parent** of a node is the node you came from. In an undirected graph, the edge to your parent is the street you just walked. Seeing your parent again is normal. Seeing **any other** visited node is not.

| Step | At node | Parent | Looks at | Result |
|---|---|---|---|---|
| 1 | 0 | none | 1 | new, go to 1 |
| 2 | 1 | 0 | 0 | parent, ignore |
| 3 | 1 | 0 | 2 | new, go to 2 |
| 4 | 2 | 1 | 1 | parent, ignore |
| 5 | 2 | 1 | 3 | new, go to 3 |
| 6 | 3 | 2 | 1 | visited and not the parent: **cycle** |

**Why the rule is right, in both directions.**

- If you see a visited non-parent `v` from `u`: the DFS already holds a route between `u` and `v` through the edges it walked. The edge `u-v` is not part of that route. The route plus this edge is a cycle.
- If you never see one: every edge in the graph is an edge that DFS walked to reach a new node. Those edges form trees, and a tree has no cycle.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

bool dfsFindsCycle(int u, int parent, const vector<vector<int>>& adj, vector<bool>& visited) {
    visited[u] = true;
    for (int v : adj[u]) {
        if (!visited[v]) {
            if (dfsFindsCycle(v, u, adj, visited)) return true;
        } else if (v != parent) {
            return true;  // a second route to v exists
        }
    }
    return false;
}

// Nodes are 0..n-1. At most one edge joins any pair, and no edge joins a node to itself.
bool hasCycle(int n, const vector<pair<int, int>>& edges) {
    vector<vector<int>> adj(n);
    for (auto [a, b] : edges) {
        adj[a].push_back(b);
        adj[b].push_back(a);
    }
    vector<bool> visited(n, false);
    for (int start = 0; start < n; start++) {  // the graph may have several separate parts
        if (!visited[start] && dfsFindsCycle(start, -1, adj, visited)) return true;
    }
    return false;
}

int main() {
    assert(hasCycle(4, {{0, 1}, {1, 2}, {1, 3}, {2, 3}}));       // the example
    assert(!hasCycle(4, {{0, 1}, {1, 2}, {1, 3}}));              // a tree
    assert(!hasCycle(1, {}));                                    // one node
    assert(!hasCycle(2, {{0, 1}}));                              // one edge is not a cycle
    assert(hasCycle(6, {{0, 1}, {2, 3}, {3, 4}, {4, 2}}));       // cycle in the second part
    cout << "All tests passed\n";
}
```

It runs in O(V + E) time. It uses O(V + E) space for the lists, the visited array and the recursion stack.

**Parallel edges.** If two separate edges join `a` and `b`, they form a cycle of length 2. The code above would miss it, because it ignores every copy of the parent. In that case, pass down the **index of the edge** you used, and skip only that one edge.

**BFS works too**, with a queue, a `parent` array and the same test.

## 3. Undirected cycles: Union-Find

**Union-Find** keeps nodes in groups. `find(x)` returns the leader of x's group. `union` merges two groups. The full structure is in [Union-Find](07-union-find.md).

Add the edges one at a time. Here, a group means "nodes already connected to each other".

| Edge | Same group before? | Groups after |
|---|---|---|
| start | | `{0} {1} {2} {3}` |
| 0-1 | no, merge | `{0,1} {2} {3}` |
| 1-2 | no, merge | `{0,1,2} {3}` |
| 1-3 | no, merge | `{0,1,2,3}` |
| 2-3 | **yes: cycle** | unchanged |

**Why, in both directions.** If the two ends are already in one group, a route joins them through earlier edges, so the new edge closes a cycle. If every edge joins two different groups, no edge ever gets a second route between its ends, so no cycle appears.

Choose Union-Find when edges arrive one at a time, or when you want the first edge that creates a cycle. Choose DFS when you need the nodes on the cycle. Do not use this rule on directed edges, because groups forget direction. P2 and P3 use it.

## 4. Directed cycles: three colors

### Why the undirected tests fail

Look at this graph. It has no cycle.

```text
0 -> 1 -> 3
|         ^
v         |
2 --------+
```

DFS goes `0, 1, 3`, steps back, then goes to `2`. Node 2 points at node 3, which is already visited and is not the parent of 2. But you cannot walk from 3 back to 2. "I have seen this node" proves nothing when edges are one-way.

The opposite mistake also exists. In `0 -> 1`, `1 -> 0`, the node 0 is the parent of 1, yet these two edges are a real cycle. So do not skip the parent in a directed graph.

### The three colors

| Color | Meaning |
|---|---|
| White (0) | DFS has not reached the node yet. |
| Gray (1) | DFS entered the node and has not left it. It is on the **current path**. |
| Black (2) | DFS finished the node and everything reachable from it. |

The rule has one line: **an edge to a gray node means a cycle.** An edge to a black node is harmless.

Dry run on the edges `0->1`, `0->2`, `1->3`, `2->3`, `2->4`, `4->0`. Each node tries its neighbors in this order.

| Step | Action | Gray (current path) | Black |
|---|---|---|---|
| 1 | enter 0 | 0 | |
| 2 | 0 sees 1, white, enter | 0, 1 | |
| 3 | 1 sees 3, white, enter | 0, 1, 3 | |
| 4 | 3 has no edges, finish | 0, 1 | 3 |
| 5 | 1 is done, finish | 0 | 1, 3 |
| 6 | 0 sees 2, white, enter | 0, 2 | 1, 3 |
| 7 | 2 sees 3, **black, fine** | 0, 2 | 1, 3 |
| 8 | 2 sees 4, white, enter | 0, 2, 4 | 1, 3 |
| 9 | 4 sees 0, **gray: cycle** | 0, 2, 4 | 1, 3 |

The cycle is the current path from 0 onward: `0 -> 2 -> 4 -> 0`.

**Why the rule is right, in both directions.**

- An edge `u -> v` with `v` gray: `v` is on the current path, so a path leads from `v` down to `u`. The edge closes it into a cycle.
- If a cycle can be reached: let `v` be the first node of that cycle that turns gray. The other cycle nodes are still white, and they are reachable from `v`. So DFS visits them before `v` turns black. That includes the node just before `v` on the cycle, and its edge to `v` finds `v` gray.

### Why two colors are wrong

There are two ways to use only two states, and both fail.

| Attempt | What goes wrong |
|---|---|
| Mark "visited" and never unmark. Report a cycle on any visited neighbor. | **Wrong answer.** On the first picture of this section it reports a cycle, but there is none. |
| Mark "on path" and unmark when you leave. | **Right answer, can be very slow.** A finished node looks new again, so DFS explores it once for every path that reaches it. |

To see how slow the second one gets, chain many copies of a diamond (two routes from one node to another). Each diamond doubles the number of paths, so 30 diamonds give about a billion paths. The black color remembers "already checked, no cycle below".

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class CycleFinder {
public:
    // Returns the nodes of one directed cycle in order, or an empty list if there is none.
    vector<int> findCycle(const vector<vector<int>>& adj) {
        color.assign(adj.size(), 0);  // 0 white, 1 gray, 2 black
        path.clear();
        cycle.clear();
        for (int start = 0; start < (int)adj.size(); start++) {
            if (color[start] == 0 && dfs(start, adj)) break;
        }
        return cycle;
    }

private:
    vector<int> color, path, cycle;

    bool dfs(int u, const vector<vector<int>>& adj) {
        color[u] = 1;
        path.push_back(u);
        for (int v : adj[u]) {
            if (color[v] == 1) {  // v is on the current path, so the path from v to u loops back
                cycle.assign(find(path.begin(), path.end(), v), path.end());
                return true;
            }
            if (color[v] == 0 && dfs(v, adj)) return true;
        }
        color[u] = 2;  // no cycle can be reached from u
        path.pop_back();
        return false;
    }
};

int main() {
    CycleFinder finder;
    assert((finder.findCycle({{1, 2}, {3}, {3, 4}, {}, {0}}) == vector<int>{0, 2, 4}));
    assert(finder.findCycle({{1, 2}, {3}, {3}, {}}).empty());          // diamond, no cycle
    assert((finder.findCycle({{1}, {0}}) == vector<int>{0, 1}));       // two opposite edges
    assert((finder.findCycle({{0}}) == vector<int>{0}));               // self-loop
    assert((finder.findCycle({{1}, {2}, {3}, {1}}) == vector<int>{1, 2, 3}));  // tail, then loop
    assert(finder.findCycle({}).empty());
    cout << "All tests passed\n";
}
```

It runs in O(V + E) time, because each node turns gray once and each edge is checked at most once. Cutting the cycle out of `path` adds O(V), one time. Extra space is O(V).

## 5. Safe states

A node with no outgoing edge is a **terminal** node. A **walk** follows edges and may repeat nodes. A node is **safe** if every walk from it, extended as long as possible, ends at a terminal node.

```text
edges: 0->1, 0->3, 1->2, 2->1, 4->3

0 ---> 1 <--> 2       3 is terminal
|                     1 and 2 are unsafe: you can go 1, 2, 1, 2, ...
v                     4 is safe: its only walk is 4 -> 3
3 <--- 4              0 is unsafe, although its walk 0 -> 3 ends well
```

**A node is safe exactly when it cannot reach a cycle.** If it can reach one, walk there and go around forever. If it cannot, no walk can visit a node twice. So every walk has fewer than V edges and can only stop at a terminal node.

The three-color DFS answers this for free. A node turns black only after all its neighbors turned black. When DFS meets a gray node, it gives up and leaves the whole path gray. So **black means safe**, and [P6](#p6-find-eventual-safe-states-leetcode-802-medium) is a few lines.

**The same answer without recursion: peel from the end.** Terminal nodes are safe. Remove them. A node that has now lost all its outgoing edges is safe too. Repeat. This is [topological sort](06-topological-sort.md) on the reversed edges, in O(V + E) time and space. In the graph above, remove 3, then 4. Every other node keeps an edge, so only 3 and 4 are safe.

```cpp compile
vector<int> safeByPeeling(const vector<vector<int>>& graph) {
    int n = graph.size();
    vector<vector<int>> reversedGraph(n);
    vector<int> edgesLeft(n, 0);
    queue<int> ready;
    for (int u = 0; u < n; u++) {
        for (int v : graph[u]) reversedGraph[v].push_back(u);
        edgesLeft[u] = graph[u].size();
        if (edgesLeft[u] == 0) ready.push(u);
    }
    vector<bool> safe(n, false);
    while (!ready.empty()) {
        int v = ready.front();
        ready.pop();
        safe[v] = true;
        for (int u : reversedGraph[v]) {
            if (--edgesLeft[u] == 0) ready.push(u);  // every edge of u leads to a safe node
        }
    }
    vector<int> result;
    for (int u = 0; u < n; u++) {
        if (safe[u]) result.push_back(u);
    }
    return result;
}
```

## 6. Bipartite graphs and odd cycles

A graph is **bipartite** if you can split its nodes into two groups so that every edge goes from one group to the other. Edges have no direction here. "Two groups" and "two colors" mean the same thing.

### The check: you never have a choice

Take any node and paint it red. All its neighbors **must** be blue. All their neighbors must be red. Inside one connected part, the first color decides everything. Starting with blue only swaps the two names.

So you never guess or undo:

1. For every node that has no color yet, give it color 0 and search from it.
2. Give each uncolored neighbor the opposite color.
3. If an edge joins two nodes of the same color, the answer is no.

BFS and DFS both work. Test **every** edge, including edges to nodes that already have a color. [P4](#p4-is-graph-bipartite-leetcode-785-medium) uses BFS, and [P5](#p5-possible-bipartition-leetcode-886-medium) uses DFS.

### The odd cycle theorem

**A graph is bipartite exactly when it has no cycle of odd length.**

- **Odd cycle means not bipartite.** Walk around the cycle. The color flips at every edge. To arrive back with the starting color, you need an even number of flips.
- **Not bipartite means odd cycle.** The search must then fail, on an edge `u-v` with equal colors. The search itself joins `u` and `v` by a route in its tree, and colors alternate along that route. Equal colors at both ends mean the route has an even number of edges. Add the edge `u-v`, and you have a cycle of odd length.

```text
        w          w: the last node that both search routes share
       / \
      a   b        route u - a - w - b - v has 4 edges (even)
      |   |
      u---v        plus the edge u - v: a cycle of 5 edges (odd)
```

### What this tells you

| Fact | Why it helps |
|---|---|
| A tree is always bipartite. | It has no cycle at all. |
| An even cycle is harmless. | Only odd cycles break two colors. |
| A grid with up, down, left and right moves is bipartite. | Color a cell by `(row + col) % 2`, like a chessboard. |
| In a bipartite graph, all walks between two fixed nodes have lengths of the same parity (all even or all odd). | "Can you arrive in exactly k steps?" is impossible when k has the wrong parity. |

Sometimes edges arrive one by one. Then use Union-Find with **two copies** of each node. `x` means "x is in group A", and `x + n` means "x is in group B". For an edge `a-b`, merge `a` with `b + n`, and `a + n` with `b`. The graph stops being bipartite when `a` and `a + n` land in the same set.

## 7. Greedy graph coloring

**Coloring** a graph means giving each node a color so that neighbors differ. Two colors are easy to test, as you just saw. For three or more colors, deciding whether k colors are enough is [NP-complete](../06-recursion-backtracking-greedy/09-np-hard-and-approximation.md) in general. No fast (polynomial time) algorithm is known for it.

One case is easy. The **degree** of a node is its number of edges.

> If every node has a degree **below k**, then k colors are always enough.

**Greedy method:** visit the nodes in any order. Give each one a color that none of its neighbors has now. **Why it never gets stuck:** a node has at most k - 1 neighbors. They block at most k - 1 different colors, so at least one of the k colors is free.

This rule works in one direction only. A larger degree does **not** mean that k colors are too few. A star whose center has 100 neighbors needs only 2 colors.

Also, greedy does not promise the **fewest** colors. The order matters. Take the path below, visit the nodes as 0, 1, 2, 3, and always take the first free letter.

```text
0 --- 2 --- 3 --- 1
```

| Node | Colors on its neighbors now | It takes |
|---|---|---|
| 0 | none | A |
| 1 | none (3 has no color yet) | A |
| 2 | A (from 0) | B |
| 3 | B (from 2), A (from 1) | C |

Greedy used 3 colors. Two are enough: A, B, A, B along the path. To find out whether 2 colors are enough, use the bipartite check, not greedy. [P1](#p1-flower-planting-with-no-adjacent-leetcode-1042-medium) is the easy case: degree at most 3, and 4 colors.

## 8. Girth: the shortest cycle

The **girth** of a graph is the length of its shortest cycle. This section is about undirected graphs with no parallel edges and no self-loops.

DFS is the wrong tool, because a DFS route is not a shortest route. It can walk the long way around and report a big cycle. You need BFS, which finds shortest distances when every edge counts 1.

### Method 1: remove one edge at a time

A cycle through the edge `u-v` is that edge plus another route from `u` to `v`. So remove the edge, find the shortest distance from `u` to `v` with BFS, and add 1. Take the minimum over all edges. It costs O(E * (V + E)).

### Method 2: BFS from every node

Run BFS from a start node `s`. Keep `dist` (distance from `s`) and `parent`. The edges from each parent to its child form the **BFS tree**. Sometimes node `u` sees a neighbor `v` that is already found and is not the parent of `u`. Then record the candidate `dist[u] + dist[v] + 1`. Keep the smallest candidate over **all** start nodes. It costs O(V * (V + E)).

**One start is not enough.** Here the only cycle is the triangle 1, 2, 3.

```text
0 --- 1 --- 2
        \   |
         \  |
            3
```

From start 0, nodes 2 and 3 are both at distance 2. The edge `2-3` gives 2 + 2 + 1 = 5. That is too big, because it counts the tail `0-1` twice. From start 1, both are at distance 1, and the candidate is 3.

**Why the answer is exact.**

- **No candidate is too small.** It is the length of a closed walk: `s` to `u`, the edge `u-v`, then `v` back to `s`. The edge `u-v` is not in the BFS tree. So it forms a cycle with the tree route between `u` and `v`, and that cycle is no longer than the walk.
- **Some candidate is small enough.** Take a shortest cycle of length L and start at a node `s` on it. The BFS tree has no cycle, so some edge `x-y` of this cycle is not a tree edge. BFS records a candidate for it. Both `dist[x]` and `dist[y]` are at most the distances going around the cycle without using `x-y`. Those two distances add up to at most L - 1. So the candidate is at most L.

For a **directed** graph, run BFS from every node `s`. The first edge `u -> s` that you meet closes the shortest cycle through `s`, of length `dist[u] + 1`. Take the minimum over all `s`.

## 9. Solved problems

### P1. Flower Planting With No Adjacent ([LeetCode 1042](https://leetcode.com/problems/flower-planting-with-no-adjacent/), Medium)

**Problem:** There are n gardens, labeled 1 to n, joined by two-way paths. No garden has more than 3 paths. Give each garden a flower type from 1 to 4 so that joined gardens differ. Any valid answer is accepted.

**Example:** `n = 4, paths = [[1,2],[2,3],[3,1],[3,4]]`. One answer is `[1,2,3,1]`. Gardens 1, 2 and 3 form a triangle, so they need three types.

**Pattern:** Graph coloring

**How to recognize it:** "Joined things must differ" is coloring. Then compare two numbers: at most 3 neighbors, but 4 types. There is always one type left over.

**Brute force:** Try all 4^n ways to plant and check every path for each. That is O(4^n * (n + m)) for m paths.

**Key idea:** Go through the gardens once. Mark the types the neighbors already use. Take the first unused type. At most 3 types are blocked, so the choice never fails.

**Dry run:**

| Garden | Neighbors and their types (0 = empty) | Chosen type |
|---|---|---|
| 1 | 2:0, 3:0 | 1 |
| 2 | 1:1, 3:0 | 2 |
| 3 | 2:2, 1:1, 4:0 | 3 |
| 4 | 3:3 | 1 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> gardenNoAdj(int n, vector<vector<int>>& paths) {
        vector<vector<int>> adj(n);
        for (const auto& p : paths) {
            adj[p[0] - 1].push_back(p[1] - 1);
            adj[p[1] - 1].push_back(p[0] - 1);
        }
        vector<int> flower(n, 0);  // 0 means not planted yet
        for (int garden = 0; garden < n; garden++) {
            bool used[5] = {};
            for (int other : adj[garden]) used[flower[other]] = true;
            int type = 1;
            while (used[type]) type++;  // at most 3 neighbors, so one of 1..4 is free
            flower[garden] = type;
        }
        return flower;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> paths = {{1, 2}, {2, 3}, {3, 1}, {3, 4}};
    assert((solution.gardenNoAdj(4, paths) == vector<int>{1, 2, 3, 1}));
    vector<vector<int>> none;
    assert((solution.gardenNoAdj(1, none) == vector<int>{1}));
    // every pair is joined, so all four types are needed
    vector<vector<int>> full = {{1, 2}, {2, 3}, {3, 4}, {4, 1}, {1, 3}, {2, 4}};
    assert((solution.gardenNoAdj(4, full) == vector<int>{1, 2, 3, 4}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + m) time for m paths, because each path is stored twice and read twice. O(n + m) space for the adjacency lists.

**Follow-up:** "What if a garden can have d paths?" Use d + 1 types, by the same argument. With only 3 types, it may be impossible: take 4 gardens that are all joined to each other.

### P2. Graph Valid Tree ([LeetCode 261](https://leetcode.com/problems/graph-valid-tree/), Medium, Premium)

**Problem:** You get n nodes, labeled 0 to n - 1, and a list of undirected edges with no repeats and no self-loops. Return true if they form a tree.

**Example:** `n = 5, edges = [[0,1],[1,2],[2,0],[3,4]]` gives `false`. It has the right number of edges, but 0, 1, 2 form a cycle and 3, 4 are cut off. The edges `[[0,1],[0,2],[0,3],[1,4]]` give `true`.

**Pattern:** Cycle detection

**How to recognize it:** "Is it a tree" means two things: connected, and no cycle.

**Key idea:** A tree on n nodes has exactly n - 1 edges. So reject any other count first. Then only check for a cycle. If n - 1 edges create no cycle, each edge merges two groups. We start with n groups, so one group remains, which means connected.

**Dry run:** `parent[x]` points toward the leader of x's group. A leader points at itself. The count check passes, because there are 4 edges.

| Edge | Leaders | Action | parent |
|---|---|---|---|
| start | | | `[0,1,2,3,4]` |
| 0-1 | 0 and 1 | merge | `[1,1,2,3,4]` |
| 1-2 | 1 and 2 | merge | `[1,2,2,3,4]` |
| 2-0 | 2 and 2 | same leader: return false | `[2,2,2,3,4]` |

In the last row, looking up the leader of 0 also shortened its route to 2.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool validTree(int n, vector<vector<int>>& edges) {
        if ((int)edges.size() != n - 1) return false;
        vector<int> parent(n);
        iota(parent.begin(), parent.end(), 0);
        for (const auto& e : edges) {
            int a = leader(parent, e[0]), b = leader(parent, e[1]);
            if (a == b) return false;  // already connected, so this edge closes a cycle
            parent[a] = b;
        }
        return true;
    }

private:
    int leader(vector<int>& parent, int x) {
        while (parent[x] != x) {
            parent[x] = parent[parent[x]];  // shorten the route for later calls
            x = parent[x];
        }
        return x;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> cycleAndGap = {{0, 1}, {1, 2}, {2, 0}, {3, 4}};
    assert(!solution.validTree(5, cycleAndGap));
    vector<vector<int>> tree = {{0, 1}, {0, 2}, {0, 3}, {1, 4}};
    assert(solution.validTree(5, tree));
    vector<vector<int>> none;
    assert(solution.validTree(1, none));   // one node is a tree
    assert(!solution.validTree(2, none));  // two separate nodes
    cout << "All tests passed\n";
}
```

**Complexity:** After the count check there are n - 1 edges. Each leader lookup costs O(log n) amortized (averaged over all calls) with this shortcut, so the time is O(n log n). Space is O(n).

**Follow-up:** "Solve it with DFS." Keep the count check. Then run one DFS from node 0 and check that it visits all n nodes. A connected graph with n - 1 edges cannot have a cycle, so you need no parent check.

### P3. Redundant Connection ([LeetCode 684](https://leetcode.com/problems/redundant-connection/), Medium)

**Problem:** A tree on nodes 1 to n got one extra edge, giving n edges. Return an edge whose removal leaves a tree. If several work, return the one that appears last in the input.

**Example:** `edges = [[1,2],[2,3],[3,4],[1,4],[1,5]]` gives `[1,4]`. The cycle is 1, 2, 3, 4, and `[1,4]` is its last edge in the list. `[1,5]` is not on the cycle.

**Pattern:** Union-Find

**How to recognize it:** "A tree plus one edge" means exactly one cycle. You must find the edge that closes it, while reading the edges in order.

**Brute force:** From the last edge backwards, remove it and check with DFS whether the rest is still connected. O(n^2) time.

**Key idea:** Merge the ends of each edge in order. A merge fails only when earlier edges already connect the two ends, so the edge is the **last** edge of a cycle. There is only one cycle, so exactly one merge fails, at the cycle edge that appears last.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> findRedundantConnection(vector<vector<int>>& edges) {
        vector<int> parent(edges.size() + 1);  // labels run from 1 to n
        iota(parent.begin(), parent.end(), 0);
        for (const auto& e : edges) {
            int a = leader(parent, e[0]), b = leader(parent, e[1]);
            if (a == b) return e;  // its ends were already connected
            parent[a] = b;
        }
        return {};  // not reached for valid input
    }

private:
    int leader(vector<int>& parent, int x) {
        while (parent[x] != x) {
            parent[x] = parent[parent[x]];
            x = parent[x];
        }
        return x;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> example = {{1, 2}, {2, 3}, {3, 4}, {1, 4}, {1, 5}};
    assert((solution.findRedundantConnection(example) == vector<int>{1, 4}));
    vector<vector<int>> triangle = {{1, 2}, {1, 3}, {2, 3}};  // smallest input
    assert((solution.findRedundantConnection(triangle) == vector<int>{2, 3}));
    vector<vector<int>> early = {{1, 4}, {3, 4}, {1, 3}, {1, 2}, {4, 5}};  // cycle comes first
    assert((solution.findRedundantConnection(early) == vector<int>{1, 3}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time, because there are n edges and each lookup costs O(log n) amortized. O(n) space.

**Follow-up:** "Return every edge of the cycle." Repeatedly remove nodes that have only one edge left. What remains is the cycle. For the directed version, see [Union-Find](07-union-find.md).

### P4. Is Graph Bipartite ([LeetCode 785](https://leetcode.com/problems/is-graph-bipartite/), Medium)

**Problem:** `graph[u]` lists the neighbors of node u in an undirected graph, which may not be connected. Return true if the graph is bipartite.

**Example:** `graph = [[1,2,3],[0,2],[0,1,3],[0,2]]` gives `false`, because 0, 1, 2 form a triangle. `[[1,3],[0,2],[1,3],[0,2]]` is a square and gives `true`.

```text
0 --- 1
| \   |
|  \  |
3 --- 2
```

**Pattern:** Bipartite check

**How to recognize it:** The word "bipartite", or any split into two sets where every edge crosses between them.

**Brute force:** Try all 2^n ways to split the nodes and check every edge. O(2^n * (V + E)).

**Key idea:** The first color of each part forces all the others. Color with BFS and look for a clash.

**Dry run:** on the triangle example.

| Pop | Its color | Neighbor checks | Queue after |
|---|---|---|---|
| start | | color node 0 with 0 | `[0]` |
| 0 | 0 | 1, 2, 3 are new, color each 1 | `[1,2,3]` |
| 1 | 1 | 0 has color 0, fine. 2 has color 1: **clash** | return false |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool isBipartite(vector<vector<int>>& graph) {
        int n = graph.size();
        vector<int> color(n, -1);  // -1 means no color yet
        for (int start = 0; start < n; start++) {
            if (color[start] != -1) continue;
            color[start] = 0;
            queue<int> pending;
            pending.push(start);
            while (!pending.empty()) {
                int u = pending.front();
                pending.pop();
                for (int v : graph[u]) {
                    if (color[v] == -1) {
                        color[v] = 1 - color[u];  // color on discovery, so v enters the queue once
                        pending.push(v);
                    } else if (color[v] == color[u]) {
                        return false;
                    }
                }
            }
        }
        return true;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> triangle = {{1, 2, 3}, {0, 2}, {0, 1, 3}, {0, 2}};
    assert(!solution.isBipartite(triangle));
    vector<vector<int>> square = {{1, 3}, {0, 2}, {1, 3}, {0, 2}};
    assert(solution.isBipartite(square));
    vector<vector<int>> alone = {{}};
    assert(solution.isBipartite(alone));
    vector<vector<int>> secondPartBad = {{1}, {0}, {3, 4}, {2, 4}, {2, 3}};
    assert(!solution.isBipartite(secondPartBad));  // the triangle is not connected to node 0
    vector<vector<int>> fiveRing = {{1, 4}, {0, 2}, {1, 3}, {2, 4}, {3, 0}};
    assert(!solution.isBipartite(fiveRing));  // odd cycle with no triangle
    cout << "All tests passed\n";
}
```

**Complexity:** O(V + E) time, because each node is queued once and each neighbor list is read once. O(V) extra space for colors and the queue.

**Follow-up:** "Show an odd cycle when the answer is false." Store each node's BFS parent. From the two clashing nodes, walk up until the routes meet. The two routes plus the clashing edge are the cycle.

### P5. Possible Bipartition ([LeetCode 886](https://leetcode.com/problems/possible-bipartition/), Medium)

**Problem:** There are n people, labeled 1 to n, and a list of pairs who dislike each other. Can you split everyone into two groups so that no such pair shares a group?

**Example:** `n = 4, dislikes = [[1,2],[1,3],[2,4]]` gives `true`: groups {1,4} and {2,3}. `n = 3, dislikes = [[1,2],[1,3],[2,3]]` gives `false`.

**Pattern:** Bipartite check

**How to recognize it:** "Two groups" and "these two must be apart". The word graph never appears. People are nodes and each dislike is an edge.

**Brute force:** Try all 2^n splits and check all m pairs each time. O(2^n * (n + m)).

**Key idea:** This is a bipartite check. Give a person side 1, give everyone they dislike side -1, and continue with DFS.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool possibleBipartition(int n, vector<vector<int>>& dislikes) {
        vector<vector<int>> adj(n + 1);
        for (const auto& d : dislikes) {
            adj[d[0]].push_back(d[1]);
            adj[d[1]].push_back(d[0]);
        }
        vector<int> side(n + 1, 0);  // 0 unassigned, otherwise 1 or -1
        for (int person = 1; person <= n; person++) {
            if (side[person] == 0 && !assign(person, 1, adj, side)) return false;
        }
        return true;
    }

private:
    bool assign(int person, int mySide, const vector<vector<int>>& adj, vector<int>& side) {
        side[person] = mySide;
        for (int other : adj[person]) {
            if (side[other] == mySide) return false;
            if (side[other] == 0 && !assign(other, -mySide, adj, side)) return false;
        }
        return true;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> yes = {{1, 2}, {1, 3}, {2, 4}};
    assert(solution.possibleBipartition(4, yes));
    vector<vector<int>> no = {{1, 2}, {1, 3}, {2, 3}};
    assert(!solution.possibleBipartition(3, no));
    vector<vector<int>> none;
    assert(solution.possibleBipartition(1, none));
    vector<vector<int>> later = {{1, 2}, {3, 4}, {4, 5}, {3, 5}};  // second part is a triangle
    assert(!solution.possibleBipartition(5, later));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + m) time, because each person is assigned once and each pair is looked at twice. O(n + m) space for the lists and the recursion stack.

**Follow-up:** "What about three groups?" There is no forced choice any more. Deciding it is NP-complete in general, so you search with undo, which is fine only for small n.

### P6. Find Eventual Safe States ([LeetCode 802](https://leetcode.com/problems/find-eventual-safe-states/), Medium)

**Problem:** `graph[i]` lists the nodes that node i points to. A node is safe if every path from it ends at a node with no outgoing edges. Return all safe nodes in increasing order.

**Example:** `graph = [[1,2],[2,3],[5],[0],[5],[],[]]` gives `[2,4,5,6]`. Nodes 0, 1 and 3 can go around `0 -> 1 -> 3 -> 0`.

**Pattern:** Cycle detection

**How to recognize it:** Directed edges, and "**every** path ends". A path fails to end only by running into a cycle.

**Brute force:** A separate search for a reachable cycle from each node. O(V * (V + E)).

**Key idea:** Three colors, and keep them between starts. Black means safe. A gray node found again is either on the current path (a cycle) or was left gray by an earlier failure. Both mean "not safe".

**Dry run:**

| Start | What happens | Black (safe) | Gray (unsafe) |
|---|---|---|---|
| 0 | path 0, 1, 2, 5. Nodes 5 and 2 finish. Then 1 goes to 3, and 3 sees gray 0. | 2, 5 | 0, 1, 3 |
| 1, 2, 3 | already colored: nothing to explore | 2, 5 | 0, 1, 3 |
| 4 | goes to black 5, so 4 finishes | 2, 4, 5 | 0, 1, 3 |
| 5 | already colored | 2, 4, 5 | 0, 1, 3 |
| 6 | no edges, finishes | 2, 4, 5, 6 | 0, 1, 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> eventualSafeNodes(vector<vector<int>>& graph) {
        vector<int> color(graph.size(), 0);  // 0 white, 1 gray, 2 black
        vector<int> safe;
        for (int u = 0; u < (int)graph.size(); u++) {
            if (isSafe(u, graph, color)) safe.push_back(u);
        }
        return safe;
    }

private:
    bool isSafe(int u, const vector<vector<int>>& graph, vector<int>& color) {
        if (color[u] != 0) return color[u] == 2;
        color[u] = 1;
        for (int v : graph[u]) {
            if (!isSafe(v, graph, color)) return false;  // u stays gray: proven unsafe
        }
        color[u] = 2;
        return true;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> example = {{1, 2}, {2, 3}, {5}, {0}, {5}, {}, {}};
    assert((solution.eventualSafeNodes(example) == vector<int>{2, 4, 5, 6}));
    vector<vector<int>> single = {{}};
    assert((solution.eventualSafeNodes(single) == vector<int>{0}));
    vector<vector<int>> selfLoop = {{0}, {}};
    assert((solution.eventualSafeNodes(selfLoop) == vector<int>{1}));
    vector<vector<int>> oneBadRoute = {{1, 2}, {}, {2}};  // 0 has a good path and a bad one
    assert((solution.eventualSafeNodes(oneBadRoute) == vector<int>{1}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(V + E) time, because each node is explored once. O(V) extra space for colors, recursion stack and result.

**Follow-up:** "Avoid recursion." Use the peeling method from [section 5](#5-safe-states).

### P7. All Paths from Source Lead to Destination ([LeetCode 1059](https://leetcode.com/problems/all-paths-from-source-lead-to-destination/), Medium, Premium)

**Problem:** In a directed graph (self-loops and repeats allowed), decide whether every path from `source`, followed as far as it goes, ends at `destination`. So no path may get stuck elsewhere or run forever.

**Example:** `n = 4, edges = [[0,1],[0,3],[1,2],[2,1]], source = 0, destination = 3` gives `false`, because you can loop between 1 and 2.

**Pattern:** Cycle detection

**How to recognize it:** "All paths" plus "end at". Two things can ruin a path: a **wrong dead end** or a **cycle**.

**Brute force:** Follow every path. Their number can grow exponentially.

**Key idea:** Three-color DFS from the source only. A node with no outgoing edges is good only if it is the destination. A gray neighbor is a cycle. You need no separate test for "the destination is reachable". Without cycles, every walk must stop at a dead end, and the only allowed dead end is the destination.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool leadsToDestination(int n, vector<vector<int>>& edges, int source, int destination) {
        vector<vector<int>> adj(n);
        for (const auto& e : edges) adj[e[0]].push_back(e[1]);
        vector<int> color(n, 0);  // 0 white, 1 gray, 2 black
        return allEndWell(source, destination, adj, color);
    }

private:
    bool allEndWell(int u, int destination, const vector<vector<int>>& adj, vector<int>& color) {
        if (adj[u].empty()) return u == destination;
        if (color[u] != 0) return color[u] == 2;  // gray here means a cycle
        color[u] = 1;
        for (int v : adj[u]) {
            if (!allEndWell(v, destination, adj, color)) return false;
        }
        color[u] = 2;
        return true;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> loop = {{0, 1}, {0, 3}, {1, 2}, {2, 1}};
    assert(!solution.leadsToDestination(4, loop, 0, 3));
    vector<vector<int>> diamond = {{0, 1}, {0, 2}, {1, 3}, {2, 3}};
    assert(solution.leadsToDestination(4, diamond, 0, 3));
    vector<vector<int>> split = {{0, 1}, {0, 2}};  // node 1 is a wrong dead end
    assert(!solution.leadsToDestination(3, split, 0, 2));
    vector<vector<int>> none;
    assert(solution.leadsToDestination(1, none, 0, 0));
    vector<vector<int>> selfLoop = {{0, 1}, {1, 1}};  // the destination itself loops
    assert(!solution.leadsToDestination(2, selfLoop, 0, 1));
    vector<vector<int>> twice = {{0, 1}, {0, 1}};  // parallel directed edges are not a cycle
    assert(solution.leadsToDestination(2, twice, 0, 1));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + m) time and space for m edges, because each node is explored at most once.

### P8. Shortest Cycle in a Graph ([LeetCode 2608](https://leetcode.com/problems/shortest-cycle-in-a-graph/), Hard)

**Problem:** Given an undirected graph with no repeated edges and no self-loops, return the length of its shortest cycle, or -1 if it has none. There are at most 1000 nodes and 1000 edges.

**Example:** `n = 4, edges = [[0,1],[1,2],[1,3],[2,3]]` gives `3`, the triangle 1, 2, 3.

**Pattern:** Graph BFS

**How to recognize it:** "**Shortest** cycle" with unweighted edges. "Shortest" and "unweighted" point to BFS, and the small limits allow one BFS per node.

**Brute force:** Listing every cycle can take exponential time. Method 1 of [section 8](#8-girth-the-shortest-cycle) is already fast enough here and is a good first answer.

**Key idea:** Method 2: BFS from every node, and record `dist[u] + dist[v] + 1` at every visited non-parent neighbor.

**Dry run:** the first two start nodes of the example. Each edge outside the BFS tree is seen from both of its ends.

| Start | Distances of nodes 0, 1, 2, 3 | Edge outside the tree | Candidate | Best |
|---|---|---|---|---|
| 0 | 0, 1, 2, 2 | 2-3 | 2 + 2 + 1 = 5 | 5 |
| 1 | 1, 0, 1, 1 | 2-3 | 1 + 1 + 1 = 3 | 3 |

Starts 2 and 3 cannot go below 3.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int findShortestCycle(int n, vector<vector<int>>& edges) {
        vector<vector<int>> adj(n);
        for (const auto& e : edges) {
            adj[e[0]].push_back(e[1]);
            adj[e[1]].push_back(e[0]);
        }
        int best = INT_MAX;
        for (int start = 0; start < n; start++) {
            vector<int> dist(n, -1), parent(n, -1);
            queue<int> pending;
            dist[start] = 0;
            pending.push(start);
            while (!pending.empty()) {
                int u = pending.front();
                pending.pop();
                for (int v : adj[u]) {
                    if (dist[v] == -1) {
                        dist[v] = dist[u] + 1;
                        parent[v] = u;
                        pending.push(v);
                    } else if (v != parent[u]) {
                        best = min(best, dist[u] + dist[v] + 1);  // a second route closes a loop
                    }
                }
            }
        }
        return best == INT_MAX ? -1 : best;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> example = {{0, 1}, {1, 2}, {1, 3}, {2, 3}};
    assert(solution.findShortestCycle(4, example) == 3);
    vector<vector<int>> tree = {{0, 1}, {0, 2}};
    assert(solution.findShortestCycle(4, tree) == -1);
    vector<vector<int>> square = {{0, 1}, {1, 2}, {2, 3}, {3, 0}};
    assert(solution.findShortestCycle(4, square) == 4);
    vector<vector<int>> farAway = {{0, 1}, {1, 2}, {2, 3}, {3, 0}, {4, 5}, {5, 6}, {6, 4}};
    assert(solution.findShortestCycle(7, farAway) == 3);  // the shorter cycle is found later
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * (n + m)) time for m edges, because there are n searches and each costs O(n + m). O(n + m) space.

**Follow-up:** "Shortest cycle through one given edge?" That is one BFS: Method 1 for that edge only. "With positive weights?" Use [Dijkstra](08-dijkstra.md) in Method 1.

### P9. Divide Nodes Into the Maximum Number of Groups ([LeetCode 2493](https://leetcode.com/problems/divide-nodes-into-the-maximum-number-of-groups/), Hard)

**Problem:** An undirected graph has nodes 1 to n and may have several separate parts. Put each node into one of the groups 1 to m, with no group empty, so that the two ends of every edge get group numbers that differ by exactly 1. Return the largest possible m, or -1 if no grouping exists (n is at most 500, with at most 10^4 edges, no repeats and no self-loops).

**Example:** `n = 7, edges = [[1,2],[2,3],[3,4],[4,1],[4,5],[6,7]]` gives `6`. Groups 1 to 6 can be {5}, {4}, {1,3}, {2}, {6}, {7}. A triangle gives `-1`.

```text
5 --- 4 --- 1        6 --- 7
      |     |
      3 --- 2
```

**Pattern:** Bipartite check

**How to recognize it:**

- Group numbers on an edge differ by **exactly 1**. So every edge joins an odd group and an even group. That is two colors, and it builds on the [bipartite check](#6-bipartite-graphs-and-odd-cycles) used in P4.
- You want the **maximum** number of groups. So you want to stretch each part into many layers, and BFS builds layers.
- n is only 500. You can afford one BFS from every node, as in [P8](#p8-shortest-cycle-in-a-graph-leetcode-2608-hard).

**Brute force:** Try every way to give each node a group from 1 to n. For each way, check all m edges and look for empty groups below the highest used one. That is O(n^n * (n + m)), hopeless for n = 500.

**Key idea:** A **BFS layer** is the set of nodes at one distance from the start. Call the start's layer group 1, the next layer group 2, and so on. Four facts finish the problem.

1. **An odd cycle means -1.** Each edge switches the group number between odd and even. After an odd number of switches, you cannot be back at the starting number.
2. **Otherwise, BFS layers are a valid grouping.** The ends of an edge are at most one layer apart. An edge inside one layer would close an odd cycle (two equal colors, [section 6](#6-bipartite-graphs-and-odd-cycles)). So the ends are exactly one layer apart, and the same BFS does the bipartite check.
3. **No grouping of one part beats its best start.** In any valid grouping, let `s` be a node in the part's lowest group, and `t` one in its highest. On a shortest path from `s` to `t`, each edge raises the number by at most 1. So the part fills at most `distance(s, t) + 1` groups. BFS from `s` has at least that many layers.
4. **Parts add up.** No edge joins two parts. So each part can start right after the previous one ends. You cannot get more than that sum, because every group holds a node of some part.

So for each part, find the most layers over all its start nodes. Then add these numbers.

**Dry run:** each row is one BFS on the example. Part A is nodes 1 to 5. Part B is 6 and 7.

| Start | Layers in order | Count | Best of A | Best of B | Sum |
|---|---|---|---|---|---|
| 1 | {1} {2,4} {3,5} | 3 | 3 | none | 3 |
| 2 | {2} {1,3} {4} {5} | 4 | 4 | none | 4 |
| 3 | {3} {2,4} {1,5} | 3 | 4 | none | 4 |
| 4 | {4} {1,3,5} {2} | 3 | 4 | none | 4 |
| 5 | {5} {4} {1,3} {2} | 4 | 4 | none | 4 |
| 6 | {6} {7} | 2 | 4 | 2 | 6 |
| 7 | {7} {6} | 2 | 4 | 2 | 6 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int magnificentSets(int n, vector<vector<int>>& edges) {
        vector<vector<int>> adj(n);
        for (const auto& e : edges) {
            adj[e[0] - 1].push_back(e[1] - 1);
            adj[e[1] - 1].push_back(e[0] - 1);
        }
        vector<int> part(n, -1);  // which separate part each node belongs to
        vector<int> best;         // best[p] is the most layers found so far in part p
        for (int start = 0; start < n; start++) {
            vector<int> layer(n, 0);      // 0 means not reached, otherwise the group number
            vector<int> order = {start};  // the BFS queue, which also keeps every node reached
            layer[start] = 1;
            for (int head = 0; head < (int)order.size(); head++) {
                int u = order[head];
                for (int v : adj[u]) {
                    if (layer[v] == 0) {
                        layer[v] = layer[u] + 1;
                        order.push_back(v);
                    } else if (layer[v] == layer[u]) {
                        return -1;  // an edge inside one layer closes an odd cycle
                    }
                }
            }
            if (part[start] == -1) {  // the first start inside this part
                for (int u : order) part[u] = (int)best.size();
                best.push_back(0);
            }
            int p = part[start];
            best[p] = max(best[p], layer[order.back()]);  // the last node reached is the deepest
        }
        return accumulate(best.begin(), best.end(), 0);
    }
};

int main() {
    Solution solution;
    vector<vector<int>> example = {{1, 2}, {2, 3}, {3, 4}, {4, 1}, {4, 5}, {6, 7}};
    assert(solution.magnificentSets(7, example) == 6);  // 4 from part A, 2 from part B
    vector<vector<int>> triangle = {{1, 2}, {2, 3}, {3, 1}};
    assert(solution.magnificentSets(3, triangle) == -1);
    vector<vector<int>> lonely = {{1, 2}};
    assert(solution.magnificentSets(3, lonely) == 3);  // node 3 fills a group of its own
    vector<vector<int>> middleFirst = {{1, 2}, {1, 3}};
    assert(solution.magnificentSets(3, middleFirst) == 3);  // node 1 is a bad start
    vector<vector<int>> laterOdd = {{1, 2}, {3, 4}, {4, 5}, {5, 3}};
    assert(solution.magnificentSets(5, laterOdd) == -1);  // the odd cycle is in the second part
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * (n + m)) time, because there are n searches. Each one creates an array of size n and reads every neighbor list at most once. O(n + m) space.

**Edge cases:** A node with no edges is its own part and adds 1. One odd cycle anywhere gives -1. Even cycles are fine.

**Follow-up:** "Every part is a tree. Can you be faster?" Yes. In each part, run BFS from any node. Then run it again from a node in the last layer. In a tree, that node is an end of a longest path, so the second run has the most layers. The total is O(n + m). This shortcut can fail when there are cycles.

## Common pitfalls

1. **The parent rule on a directed graph.** In `0->1`, `1->0` it skips a real cycle. In directed graphs, skip nothing and use colors.
2. **A plain visited array on a directed graph.** Two routes to one node look like a cycle. You need to know whether the node is still on the path.
3. **Marking a failed node black.** In safe states, an early `return false` must not mark the node finished and good. Leave it gray.
4. **Searching only from node 0.** A cycle or an odd cycle may sit in another part. Loop over all nodes.
5. **Half a tree check.** n - 1 edges alone is not enough, and "no cycle" alone is not enough. Check two of: n - 1 edges, connected, no cycle.
6. **Labels from 1 to n with an array of size n.** Use size n + 1, or subtract 1 from every label.
7. **Comparing colors only for new neighbors.** The clash always appears on an edge to a node that **already** has a color. Check that case.
8. **DFS for the shortest cycle.** DFS routes can be long. Use BFS, and start it from every node.

Very deep recursion can also overflow the call stack. Then use BFS, Union-Find or peeling.

## Practice list

- [ ] [Course Schedule](https://leetcode.com/problems/course-schedule/) (LeetCode 207, Medium): the answer is true when the directed graph has no cycle.
- [ ] [Validate Binary Tree Nodes](https://leetcode.com/problems/validate-binary-tree-nodes/) (LeetCode 1361, Medium): one root, one parent for everyone else, all reachable from the root.
- [ ] [Detect Cycles in 2D Grid](https://leetcode.com/problems/detect-cycles-in-2d-grid/) (LeetCode 1559, Medium): the parent check, moving only between equal letters.
- [ ] [Array Nesting](https://leetcode.com/problems/array-nesting/) (LeetCode 565, Medium): the links `i -> nums[i]` form separate cycles, so find the longest.
- [ ] [Circular Array Loop](https://leetcode.com/problems/circular-array-loop/) (LeetCode 457, Medium): colors on jumps; a loop needs one jump direction and 2 or more nodes.
- [ ] [Longest Cycle in a Graph](https://leetcode.com/problems/longest-cycle-in-a-graph/) (LeetCode 2360, Hard): at most one edge out of each node, so remember the step number of each visit.
- [ ] [Redundant Connection II](https://leetcode.com/problems/redundant-connection-ii/) (LeetCode 685, Hard): handle a node with two parents, then look for the cycle.

## Interview questions

<details>
<summary><strong>Q1. How does cycle detection differ between directed and undirected graphs?</strong></summary>

In an undirected graph, any visited neighbor other than the parent proves a cycle. In a directed graph, a visited node may just be reachable by two routes. There only an edge back to a node on the current path proves a cycle, so I use three colors.

</details>

<details>
<summary><strong>Q2. Why is a graph with no odd cycle bipartite?</strong></summary>

Color it with DFS or BFS, giving each new node the opposite color. If some edge joins two equal colors, the search route between its ends has an even number of edges. With that edge it makes an odd cycle. So without odd cycles, the coloring never fails.

</details>

<details>
<summary><strong>Q3. Why do you start the BFS from every node to find the shortest cycle?</strong></summary>

One BFS can overestimate, because a start far from the cycle counts the way to it twice. A start that lies on a shortest cycle gives its exact length. I do not know which nodes those are, so I try them all, in O(V * (V + E)).

</details>

<details>
<summary><strong>Q4. Can greedy coloring give the minimum number of colors?</strong></summary>

Not in general, because the result depends on the order of the nodes. It does promise that k colors are enough when every degree is below k. Finding the true minimum is NP-hard, although testing for 2 colors is easy.

</details>
