# BFS and DFS

> **Level:** Beginner · **Priority:** T1 · **Time:** 300 min · **Read first:** [Graphs from zero](01-graph-from-zero.md), [Queue from zero](../03-linked-lists-stacks-queues/07-queue-from-zero.md), [Stack from zero](../03-linked-lists-stacks-queues/05-stack-from-zero.md), [Recursion from zero](../06-recursion-backtracking-greedy/01-recursion-from-zero.md) · **Next:** [Grid graphs](03-grid-graphs.md)

BFS (breadth-first search) and DFS (depth-first search) are the two basic ways to walk through a graph. A graph is a set of **nodes** (also called vertices) joined by **edges**. Almost every graph algorithm is one of these two walks with a little extra work, so learn them until you can write both from memory.

## Quick revision

- **BFS** uses a **queue** (first in, first out). It visits the start, then all nodes 1 edge away, then all nodes 2 edges away, and so on.
- **DFS** uses **recursion** or a **stack** (last in, first out). It follows one path as far as it can, then steps back and tries the next one.
- A **visited** set remembers which nodes you have already found. Without it, a **cycle** (a path back to where it began) makes you walk forever.
- **BFS:** mark a node **when you push it** into the queue. **Recursive DFS:** mark it when you enter it. **Stack DFS** that pushes all neighbors at once, in true DFS order: mark on **pop**, and skip marked nodes.
- Both take **O(V + E)** time with an adjacency list. V is the number of nodes and E is the number of edges. With an adjacency matrix they take O(V^2).
- BFS finds the path with the **fewest edges**. DFS does not.
- A **connected component** is a group of nodes that can all reach each other, with no other node attached. This word is for undirected graphs.
- **Count components:** loop over all nodes. Each time you meet an unvisited node, add 1 and search from it.
- **Reachability** (can I get from a to b?) works with either search.
- **Clone a graph:** keep a map from each old node to its copy. The map is also the visited set. Put the copy in the map **before** you visit the neighbors.
- **Tree** (connected, undirected, no cycle): if you never walk back to the parent, you need no visited set.
- Deep recursion can overflow the call stack. For long chains, use your own stack.
- **Entry and exit times** of two nodes in a DFS are either nested or fully separate. Nested means ancestor and descendant.
- **Directed DFS edge types:** tree, back, forward, cross. A directed graph has a cycle exactly when DFS finds a **back** edge.

## How to recognize it

Ask these four questions. If all four answers are yes, plain BFS or DFS is enough.

1. Can you see **things** (nodes) and **links** between them (edges)? Cities and roads, rooms and keys, people and managers.
2. Is the question about **reaching**, **grouping**, **visiting**, **copying** or **counting steps**?
3. Are costs simple? Either edges have no cost, or all cost the same, or there is only one path to each node (a tree).
4. Is it enough to handle each node **once**? This is true when what you can do from a node does not depend on how you got there.

| Words in the problem | What they tell you |
|---|---|
| "is there a path", "can you reach", "is it possible to get to" | Search from the start. Check if the target was visited |
| "can you visit all ...", "unlock", "spreads to" | Search from the start. Count the visited nodes |
| "number of groups", "provinces", "networks", "clusters" | Count connected components |
| "directly or indirectly connected", "friend of a friend" | Components |
| `isConnected[i][j]` | The graph is an adjacency matrix: to find the neighbors, scan a row |
| "deep copy", "clone", objects that point to each other | A search with an old-to-new map |
| "manager", "subordinates", "parent array", "inform all" | A tree. Build child lists and walk down from the root |
| "total", "maximum" or "count" over everything below a node | DFS. A child returns its result to its parent |
| "reorient roads", a directed graph that you must walk both ways | Store both directions, each with a flag |
| "remove one infected node" so that the final spread is smallest | Components: the size of each, and how many infected nodes are inside |
| links that exist only at a **time**, and passing on is instant | One time at a time: search its links from everyone who already has it |
| "minimum number of moves" or "fewest edges", every step costs the same | BFS |
| "nodes at distance k", "level by level", "nearest" | BFS |
| "list **all** paths from a to b" | DFS with [backtracking](../06-recursion-backtracking-greedy/02-backtracking-subsets.md): unmark a node when you leave it |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Edges with different costs, "cheapest path" | [Dijkstra](08-dijkstra.md) | BFS counts edges. It does not add costs |
| Negative edge costs | [Bellman-Ford](09-bellman-ford-and-spfa.md) | Neither plain search nor Dijkstra is safe here |
| Edges are added one by one, with "are they connected now?" in between | [Union-Find](07-union-find.md) | A new search after every new edge repeats too much work |
| "prerequisites", "a valid order of tasks" | [Topological sort](06-topological-sort.md) | You need an order that respects every arrow |
| "is there a cycle", "can the graph be split into two teams" | [Cycle detection and bipartite graphs](05-cycle-detection-and-bipartite.md) | These need more than a yes or no visited mark: a parent check, three colors or two colors |
| "every node can reach every other" in a **directed** graph | [Strongly connected components](12-strongly-connected-components.md) | One search only tells you what the start can reach |
| "which road, if removed, cuts the network" | [Bridges and articulation points](13-bridges-and-articulation-points.md) | Removing each road and searching again is too slow for large graphs |
| A grid of cells | [Grid graphs](03-grid-graphs.md) | Same searches, but you compute the neighbors and do not store them |
| The same node must be visited again with a different key set or budget | [BFS shortest path patterns](04-bfs-shortest-path-patterns.md) | The node is not enough: the state must include the extra information |

### BFS or DFS?

```mermaid
flowchart TD
    A["Do you need the fewest edges, the nearest node, or levels?"] -->|yes| B["BFS"]
    A -->|no| C["Does a node need results from the nodes below it, or entry and exit order?"]
    C -->|yes| D["DFS"]
    C -->|no| E["Reachability or grouping: both work. Pick the one you write faster"]
```

## 1. The idea in plain English

Imagine you are looking for a friend in a large building.

- **BFS** is like a ripple in water. You check every room next to you first. Then every room next to those. You move outward in rings.
- **DFS** is like exploring a maze with a ball of string. You walk forward as far as you can. At a dead end, you follow the string back to the last corner that still has an unexplored way.

Both must remember which rooms they have already seen. That memory is the **visited set**.

Sections 2 to 6 use this one graph. It has 6 nodes and 6 undirected edges. (Undirected means you can walk an edge both ways.)

```text
        0
       / \
      1   2
       \ / \
        3   4
        |
        5
```

We store it as an **adjacency list**: for every node, the list of its **neighbors** (the nodes one edge away). We keep each list sorted, so that the traces are predictable.

```text
0: 1, 2
1: 0, 3
2: 0, 3, 4
3: 1, 2, 5
4: 2
5: 3
```

## 2. BFS with a queue

The rules are short:

1. Mark the start as visited and put it in the queue.
2. Take the node at the **front** of the queue.
3. For each neighbor that is not visited: mark it and add it to the **back**.
4. Repeat until the queue is empty.

Trace from node 0. The front of the queue is on the left.

| Step | Take out | New neighbors | Queue after | Visited after |
|---|---|---|---|---|
| start | - | - | `[0]` | {0} |
| 1 | 0 | 1, 2 | `[1, 2]` | {0,1,2} |
| 2 | 1 | 3 | `[2, 3]` | {0,1,2,3} |
| 3 | 2 | 4 (3 is already marked) | `[3, 4]` | {0,1,2,3,4} |
| 4 | 3 | 5 | `[4, 5]` | {0,1,2,3,4,5} |
| 5 | 4 | none | `[5]` | {0,1,2,3,4,5} |
| 6 | 5 | none | `[]` | {0,1,2,3,4,5} |

The visit order is `0 1 2 3 4 5`. Notice the **levels**:

```text
distance 0:  0
distance 1:  1 2
distance 2:  3 4
distance 3:  5
```

**Why BFS finds the fewest edges.** Nodes leave the queue in order of distance. All nodes at distance 1 are added before any node at distance 2, and a queue keeps that order. So the first time you find a node, no shorter way to it exists. [BFS shortest path patterns](04-bfs-shortest-path-patterns.md) builds on this fact.

In code, one array does two jobs: `dist[v] == -1` means "not visited yet".

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct BfsResult {
    vector<int> order;  // nodes in the order they leave the queue
    vector<int> dist;   // fewest edges from the start, -1 if unreachable
};

// start must be a valid node index.
BfsResult bfs(const vector<vector<int>>& graph, int start) {
    BfsResult result;
    result.dist.assign(graph.size(), -1);
    queue<int> frontier;
    result.dist[start] = 0;  // mark when pushed, so that nobody pushes it again
    frontier.push(start);
    while (!frontier.empty()) {
        int node = frontier.front();
        frontier.pop();
        result.order.push_back(node);
        for (int next : graph[node]) {
            if (result.dist[next] != -1) continue;
            result.dist[next] = result.dist[node] + 1;
            frontier.push(next);
        }
    }
    return result;
}

int main() {
    vector<vector<int>> graph = {{1, 2}, {0, 3}, {0, 3, 4}, {1, 2, 5}, {2}, {3}};
    BfsResult result = bfs(graph, 0);
    assert((result.order == vector<int>{0, 1, 2, 3, 4, 5}));
    assert((result.dist == vector<int>{0, 1, 1, 2, 2, 3}));

    assert((bfs({{1}, {0}, {}}, 0).dist == vector<int>{0, 1, -1}));  // node 2 has no edges
    assert((bfs({{}}, 0).order == vector<int>{0}));                 // one node
    cout << "All tests passed\n";
}
```

## 3. DFS with recursion

DFS has a shorter rule: **to visit a node, mark it, then visit each unvisited neighbor, one at a time.** "Visit" is the same function again, so recursion fits perfectly. The computer keeps the **call stack** for you: the list of calls that have started and not finished.

Trace from node 0, taking neighbors in list order. The call stack grows to the right.

| Step | What happens | Call stack after | Visited after |
|---|---|---|---|
| 1 | enter 0 | `0` | {0} |
| 2 | from 0, enter 1 | `0 1` | {0,1} |
| 3 | from 1, skip 0, enter 3 | `0 1 3` | {0,1,3} |
| 4 | from 3, skip 1, enter 2 | `0 1 3 2` | {0,1,2,3} |
| 5 | from 2, skip 0 and 3, enter 4 | `0 1 3 2 4` | {0,1,2,3,4} |
| 6 | 4 has nothing new, leave 4 | `0 1 3 2` | {0,1,2,3,4} |
| 7 | leave 2 | `0 1 3` | {0,1,2,3,4} |
| 8 | from 3, enter 5 | `0 1 3 5` | {0,1,2,3,4,5} |
| 9 | leave 5 | `0 1 3` | all |
| 10 | leave 3 | `0 1` | all |
| 11 | leave 1 | `0` | all |
| 12 | from 0, skip 2, leave 0 | empty | all |

The visit order is `0 1 3 2 4 5`. Compare it with BFS (`0 1 2 3 4 5`). DFS reached node 2 by the long way `0 - 1 - 3 - 2` (3 edges), although a direct edge `0 - 2` exists. **So DFS does not find shortest paths.**

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

void dfs(const vector<vector<int>>& graph, int node, vector<bool>& visited,
         vector<int>& entered, vector<int>& left) {
    visited[node] = true;
    entered.push_back(node);  // work done on the way down (preorder)
    for (int next : graph[node]) {
        if (!visited[next]) dfs(graph, next, visited, entered, left);
    }
    left.push_back(node);     // work done on the way back up (postorder)
}

int main() {
    vector<vector<int>> graph = {{1, 2}, {0, 3}, {0, 3, 4}, {1, 2, 5}, {2}, {3}};
    vector<bool> visited(graph.size(), false);
    vector<int> entered, left;
    dfs(graph, 0, visited, entered, left);
    assert((entered == vector<int>{0, 1, 3, 2, 4, 5}));
    assert((left == vector<int>{4, 2, 5, 3, 1, 0}));

    vector<bool> seen(3, false);  // node 2 has no edges, so it is never reached from 0
    vector<int> in, out;
    dfs({{1}, {0}, {}}, 0, seen, in, out);
    assert((in == vector<int>{0, 1}));
    assert(!seen[2]);
    cout << "All tests passed\n";
}
```

**Preorder** is the order in which nodes are entered. **Postorder** is the order in which they are left. A node is left only after every node first reached through it has been left. That is why you compute things like "size of the part below me" on the way back up.

## 4. DFS with your own stack

Every recursive call uses some memory on the call stack. A chain of 100,000 nodes means 100,000 nested calls, and that can crash the program. The limit depends on the system. The cure is to keep the stack yourself.

### Version A: push nodes, mark on pop

1. Push the start.
2. Pop a node. If it is already visited, skip it.
3. Mark it. Push its unvisited neighbors in **reverse** order, so that the first neighbor ends up on top.

Trace from node 0. The top of the stack is on the right.

| Step | Pop | Action | Stack after | Visited after |
|---|---|---|---|---|
| start | - | - | `[0]` | {} |
| 1 | 0 | mark, push 2, 1 | `[2, 1]` | {0} |
| 2 | 1 | mark, push 3 | `[2, 3]` | {0,1} |
| 3 | 3 | mark, push 5, 2 | `[2, 5, 2]` | {0,1,3} |
| 4 | 2 | mark, push 4 | `[2, 5, 4]` | {0,1,2,3} |
| 5 | 4 | mark, nothing new | `[2, 5]` | {0,1,2,3,4} |
| 6 | 5 | mark, nothing new | `[2]` | {0,1,2,3,4,5} |
| 7 | 2 | already visited, skip | `[]` | {0,1,2,3,4,5} |

The visit order is `0 1 3 2 4 5`, exactly like recursion. Node 2 was in the stack twice. That is allowed here: the **latest** copy wins, because it is nearer the top, and it is the one that matches the deepest path.

### Version B: a stack of frames

Version A has no moment when you "leave" a node. If you need that moment, copy recursion exactly. Each entry on the stack is a **frame**: a node, plus the position of the next neighbor to try.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Version A: same preorder as recursion.
vector<int> dfsStack(const vector<vector<int>>& graph, int start) {
    vector<bool> visited(graph.size(), false);
    vector<int> order, pending = {start};
    while (!pending.empty()) {
        int node = pending.back();
        pending.pop_back();
        if (visited[node]) continue;  // an older copy of a node we already handled
        visited[node] = true;
        order.push_back(node);
        // Reverse order, so that the first neighbor is popped first.
        for (int i = (int)graph[node].size() - 1; i >= 0; i--) {
            if (!visited[graph[node][i]]) pending.push_back(graph[node][i]);
        }
    }
    return order;
}

// Version B: returns the postorder, the order in which nodes are left.
vector<int> postorderWithFrames(const vector<vector<int>>& graph, int start) {
    vector<bool> visited(graph.size(), false);
    vector<int> left;
    vector<pair<int, int>> frames = {{start, 0}};  // (node, next neighbor position)
    visited[start] = true;
    while (!frames.empty()) {
        int node = frames.back().first;
        int position = frames.back().second;
        if (position == (int)graph[node].size()) {  // nothing left to try
            left.push_back(node);
            frames.pop_back();
            continue;
        }
        frames.back().second++;  // move on before push_back can move the memory
        int next = graph[node][position];
        if (!visited[next]) {
            visited[next] = true;
            frames.push_back({next, 0});
        }
    }
    return left;
}

int main() {
    vector<vector<int>> graph = {{1, 2}, {0, 3}, {0, 3, 4}, {1, 2, 5}, {2}, {3}};
    assert((dfsStack(graph, 0) == vector<int>{0, 1, 3, 2, 4, 5}));
    assert((postorderWithFrames(graph, 0) == vector<int>{4, 2, 5, 3, 1, 0}));

    assert((dfsStack({{}}, 0) == vector<int>{0}));  // one node
    assert((postorderWithFrames({{}}, 0) == vector<int>{0}));

    int n = 200000;  // a long chain: no recursion, so no deep call stack
    vector<vector<int>> chain(n);
    for (int i = 0; i + 1 < n; i++) chain[i].push_back(i + 1);
    assert((int)dfsStack(chain, 0).size() == n);
    assert(postorderWithFrames(chain, 0).front() == n - 1);
    cout << "All tests passed\n";
}
```

## 5. When to mark visited

### BFS: mark when you push

Suppose you mark a node only when it leaves the queue. Then a node can enter the queue several times before it is marked.

```text
pop 0           queue: 1 2
pop 1           queue: 2 3
pop 2           queue: 3 3 4      <- node 3 is in the queue twice
```

If you also forget to skip marked nodes after popping, node 3 is expanded twice. That pushes 5 twice. The pop order becomes `0 1 2 3 3 4 5 5`.

Without that skip, the waste can explode. Look at a chain of diamonds:

```text
    B0      B1      B2
   /  \    /  \    /  \
 A0    A1      A2      A3
   \  /    \  /    \  /
    C0      C1      C2
```

`A1` is pushed twice, once from `B0` and once from `C0`. Each copy of `A1` pushes `B1` and `C1`, so `A2` is pushed 4 times, then `A3` 8 times. With k diamonds, the last node is pushed 2^k times.

If you mark on pop but **do** skip marked nodes, the answer is correct and the time is still O(V + E). But the queue can hold up to about E entries. Marking on push keeps it at V entries or fewer, and it is the habit to learn.

### DFS: it depends on what you need

| Style | Mark when | Result |
|---|---|---|
| Recursion | entering the node | True DFS |
| Stack, version A | popping, and skip if marked | True DFS order. The stack can hold O(E) entries |
| Stack, mark on push | pushing | Visits the right set of nodes, each once. It is **not** a true DFS |

Why is the last one not a true DFS? On our graph, popping 0 marks both 2 and 1. So node 2 belongs to node 0 forever, even though the search later walks through 3, a neighbor of 2, before it handles 2. For reachability and counting groups this does not matter. For entry and exit times, edge types, directed cycle detection or bridges, it gives wrong results.

Version B also marks on push. It pushes only the node it enters now, so it is true DFS.

## 6. Why the time is O(V + E)

The code has a loop inside a loop, but do not multiply. Count the total work.

- Each node is marked once, so it is **expanded** (its neighbor list is read) once. That is V expansions.
- Reading all the lists once costs the total length of all lists. In an undirected graph every edge appears in two lists, so the total is 2E. In a directed graph it is E.

On our graph the lists have lengths 2, 2, 3, 3, 1, 1. Their sum is 12, which is 2 times 6 edges.

The total is O(V + E). Why keep both letters? A graph with many nodes and no edges still costs V. A dense graph (one with many edges) costs mostly E.

| Storage | Time of BFS or DFS | Why |
|---|---|---|
| Adjacency list | O(V + E) | Each list is read once |
| Adjacency matrix | O(V^2) | Finding the neighbors of one node means reading a whole row of V cells |
| Edge list, scanned for every node | O(V * E) | Build an adjacency list first, which costs only O(V + E) |

**Extra space**, not counting the graph: O(V) for the visited array, plus the queue or the stack. The BFS queue and the recursion stack hold at most V entries. Stack version A can hold O(E) entries.

## 7. Connected components

In an undirected graph, a **connected component** is a group of nodes where every node can reach every other node, and no edge leaves the group.

```text
  0 - 1        3 - 4        5 - 6        7
      |
      2
```

This graph has 4 components: {0,1,2}, {3,4}, {5,6} and {7}. A node with no edges is a component of its own.

One search from a node visits exactly its component. So loop over all nodes, and start a new search whenever you meet an unvisited one.

| Node in the outer loop | Visited already? | Search marks | Components so far |
|---|---|---|---|
| 0 | no | 0, 1, 2 | 1 |
| 1, 2 | yes | - | 1 |
| 3 | no | 3, 4 | 2 |
| 4 | yes | - | 2 |
| 5 | no | 5, 6 | 3 |
| 6 | yes | - | 3 |
| 7 | no | 7 | 4 |

Storing the component number of each node is often more useful than the count. Afterwards, "are `a` and `b` connected?" is one comparison.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Returns the component number of every node: 0, 1, 2, ...
vector<int> labelComponents(const vector<vector<int>>& graph) {
    vector<int> label(graph.size(), -1);  // -1 means not visited
    int count = 0;
    for (int start = 0; start < (int)graph.size(); start++) {
        if (label[start] != -1) continue;  // belongs to an earlier component
        label[start] = count;
        vector<int> pending = {start};
        while (!pending.empty()) {
            int node = pending.back();
            pending.pop_back();
            for (int next : graph[node]) {
                if (label[next] != -1) continue;
                label[next] = count;  // mark on push: fine, only the set matters here
                pending.push_back(next);
            }
        }
        count++;
    }
    return label;
}

int main() {
    vector<vector<int>> graph = {{1}, {0, 2}, {1}, {4}, {3}, {6}, {5}, {}};
    assert((labelComponents(graph) == vector<int>{0, 0, 0, 1, 1, 2, 2, 3}));
    assert(labelComponents({}).empty());                          // no nodes
    assert((labelComponents({{}, {}}) == vector<int>{0, 1}));     // no edges
    assert((labelComponents({{2}, {}, {0}}) == vector<int>{0, 1, 0}));  // 0 - 2, and 1 alone
    cout << "All tests passed\n";
}
```

The total time is still O(V + E), because the visited marks are shared by all the searches.

In a **directed** graph, "a reaches b" does not mean "b reaches a", so this loop does not count groups there. If the question is about groups that ignore the arrows, add every edge in both directions first. If it is about mutual reachability, you need [strongly connected components](12-strongly-connected-components.md).

## 8. BFS vs DFS

| Question | BFS | DFS |
|---|---|---|
| Data structure | Queue | Recursion or stack |
| Shape of the walk | Level by level | One path to the end, then back |
| Fewest edges from the start | Yes | No |
| Memory is large when | A level is very wide | A path is very long |
| Risk | The queue grows on wide graphs | Recursion overflows on long paths |
| Reachability and components | Yes | Yes |
| Combining results from below | Awkward | Natural: use the return value |
| Often used for | Nearest target, levels, spreading over time | Trees, cycles, ordering, trying all paths |
| Time | O(V + E) | O(V + E) |

Trees have their own chapters for these two walks: [tree DFS problems](../07-trees/03-tree-dfs-problems.md) and [tree BFS problems](../07-trees/04-tree-bfs-problems.md).

## 9. Entry times, exit times and edge types

### Entry and exit times

Keep a clock. Add 1 to it each time DFS enters or leaves a node. We use this **directed** graph (an edge can be walked only in the arrow's direction):

```mermaid
flowchart LR
    0 --> 1
    0 --> 2
    0 --> 3
    1 --> 2
    2 --> 0
    3 --> 1
```

DFS from 0, with neighbors in increasing order:

| Clock | Event | Edge looked at next | Edge type |
|---|---|---|---|
| 1 | enter 0 | `0 -> 1` | tree |
| 2 | enter 1 | `1 -> 2` | tree |
| 3 | enter 2 | `2 -> 0`, 0 is still open | back |
| 4 | exit 2 | | |
| 5 | exit 1 | `0 -> 2`, 2 is finished, entered after 0 | forward |
| - | (still in 0) | `0 -> 3` | tree |
| 6 | enter 3 | `3 -> 1`, 1 is finished, entered before 3 | cross |
| 7 | exit 3 | | |
| 8 | exit 0 | | |

Each node now has an interval: 0 is [1, 8], 1 is [2, 5], 2 is [3, 4] and 3 is [6, 7].

### The four edge types

The **tree edges** are the edges that DFS used to enter a new node. Together they form the **DFS forest** (one tree for each start). A node v is a **descendant** of u if you can go down tree edges from u to v. Then u is an **ancestor** of v.

During DFS every node is in one of three states: **white** (not entered), **gray** (entered, not left) or **black** (left). When DFS looks at the edge `u -> v`:

| State of v | Type | Meaning |
|---|---|---|
| white | **tree** | v becomes a child of u |
| gray | **back** | v is u itself or an ancestor of u |
| black, entered after u | **forward** | v is a descendant of u, already reached by another path |
| black, entered before u | **cross** | neither one is an ancestor of the other |

In an **undirected** graph there are only tree edges and back edges, if you classify each edge the first time you walk it.

### The parenthesis property

Write `(u` when you enter u and `u)` when you leave it. The result is always a correctly nested bracket string:

```text
(0 (1 (2 2) 1) (3 3) 0)
```

So for any two nodes, the intervals are **nested** or **disjoint** (no shared time). They never overlap only in part. The reason is the call stack: the call that started last must finish first. This gives a fast test:

> v is u or a descendant of u **exactly when** `entry[u] <= entry[v]` and `exit[v] <= exit[u]`.

If v is below u, its call starts and ends inside the call of u. In the other direction, if v's call starts inside u's call, then v was reached from u through a chain of nested calls, so it is below u.

### The white-path property

> v is a descendant of u (or u itself) **exactly when**, at the moment DFS enters u, there is a path from u to v made only of white nodes.

- If v is a descendant, the tree path from u to v was still white when u was entered, because those nodes were entered later.
- In the other direction, suppose a white path exists, and let w be the first node on it that does not become a descendant of u. The node before w is u or a descendant, so it looks at the edge to w before u is left. So w, which was white when u was entered, is entered during u's call. That makes it a descendant, a contradiction.

### Why a back edge means a cycle

In a directed graph, **there is a cycle exactly when a DFS of all nodes finds a back edge.**

- A back edge `u -> v` closes a cycle, because the tree path already goes from v down to u.
- If there is a cycle, let v be the first node of it that DFS enters. The rest of the cycle is white then. By the white-path property, the node before v on the cycle becomes a descendant of v. Its edge to v is a back edge.

[Cycle detection](05-cycle-detection-and-bipartite.md) turns this into code with three colors. [Topological sort](06-topological-sort.md) uses exit times: in a graph with no cycle, sorting nodes by exit time from latest to earliest puts every arrow forward.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct DfsTimes {
    vector<int> entry, leave;   // 0 means "not yet"
    vector<string> edgeTypes;   // in the order DFS looks at the edges
    int clock = 0;
};

void visit(const vector<vector<int>>& graph, int node, DfsTimes& times) {
    times.entry[node] = ++times.clock;
    for (int next : graph[node]) {
        if (times.entry[next] == 0) {                       // white
            times.edgeTypes.push_back("tree");
            visit(graph, next, times);
        } else if (times.leave[next] == 0) {                // gray
            times.edgeTypes.push_back("back");
        } else if (times.entry[next] > times.entry[node]) {  // black, newer
            times.edgeTypes.push_back("forward");
        } else {                                            // black, older
            times.edgeTypes.push_back("cross");
        }
    }
    times.leave[node] = ++times.clock;
}

// For a directed graph. For an undirected one, also skip every edge already walked.
DfsTimes dfsAll(const vector<vector<int>>& graph) {
    DfsTimes times;
    times.entry.assign(graph.size(), 0);
    times.leave.assign(graph.size(), 0);
    for (int start = 0; start < (int)graph.size(); start++) {
        if (times.entry[start] == 0) visit(graph, start, times);
    }
    return times;
}

int main() {
    DfsTimes t = dfsAll({{1, 2, 3}, {2}, {0}, {1}});
    assert((t.entry == vector<int>{1, 2, 3, 6}));
    assert((t.leave == vector<int>{8, 5, 4, 7}));
    assert((t.edgeTypes == vector<string>{"tree", "tree", "back", "forward", "tree", "cross"}));

    DfsTimes loop = dfsAll({{0}});  // an edge from a node to itself is a back edge
    assert((loop.edgeTypes == vector<string>{"back"}));

    DfsTimes two = dfsAll({{}, {0}});  // the second start finds an old, finished node
    assert((two.edgeTypes == vector<string>{"cross"}));
    assert((two.entry == vector<int>{1, 3}));
    cout << "All tests passed\n";
}
```

## 10. Solved problems

### P1. Find if Path Exists in Graph ([LeetCode 1971](https://leetcode.com/problems/find-if-path-exists-in-graph/), Easy)

**Problem:** An undirected graph has `n` nodes, numbered from 0, and a list of edges. Is there a path from `source` to `destination`?

**Example:** `n = 6`, `edges = [[0,1],[0,2],[3,5],[5,4],[4,3]]`, `source = 0`, `destination = 5` gives `false`. Nodes 0, 1, 2 are one group and 3, 4, 5 are another.

**Pattern:** Graph BFS

**How to recognize it:** "Is there a path" is pure reachability. There are no costs and no need for the shortest path, so any search works. We use BFS, which has no recursion, because `n` can be 200,000.

**Brute force:** Keep a set of reached nodes. Scan the whole edge list again and again, adding the other end of any edge that touches the set, until nothing changes. This is O(V * E).

**Key idea:** Build an adjacency list once. Then one search from `source` visits exactly the nodes that `source` can reach.

**Dry run:** on the example.

| Take out | Neighbors | Newly marked | Queue after |
|---|---|---|---|
| start | - | 0 | `[0]` |
| 0 | 1, 2 | 1, 2 | `[1, 2]` |
| 1 | 0 | none | `[2]` |
| 2 | 0 | none | `[]` |

The queue is empty and node 5 was never marked, so the answer is `false`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool validPath(int n, vector<vector<int>>& edges, int source, int destination) {
        vector<vector<int>> graph(n);
        for (const auto& edge : edges) {
            graph[edge[0]].push_back(edge[1]);
            graph[edge[1]].push_back(edge[0]);  // undirected: store both directions
        }
        vector<bool> visited(n, false);
        queue<int> frontier;
        visited[source] = true;
        frontier.push(source);
        while (!frontier.empty()) {
            int node = frontier.front();
            frontier.pop();
            if (node == destination) return true;
            for (int next : graph[node]) {
                if (visited[next]) continue;
                visited[next] = true;
                frontier.push(next);
            }
        }
        return false;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> two = {{0, 1}, {0, 2}, {3, 5}, {5, 4}, {4, 3}};
    assert(!solution.validPath(6, two, 0, 5));
    assert(solution.validPath(6, two, 4, 3));
    vector<vector<int>> triangle = {{0, 1}, {1, 2}, {2, 0}};
    assert(solution.validPath(3, triangle, 0, 2));
    vector<vector<int>> none;
    assert(solution.validPath(1, none, 0, 0));   // source is the destination
    assert(!solution.validPath(2, none, 0, 1));  // no edges at all
    // Tricky: edges written "backwards", from the larger node to the smaller one.
    vector<vector<int>> backwards = {{2, 1}, {1, 0}};
    assert(solution.validPath(3, backwards, 0, 2));
    cout << "All tests passed\n";
}
```

**Complexity:** O(V + E) time: building the list is O(V + E), and the search reads each list at most once. O(V + E) space for the graph, the visited array and the queue.

**Edge cases:** `source == destination`; no edges; a destination with no edges.

**Follow-up:** "Many questions about the same graph?" Label the components once (section 7). Each question then costs O(1). If edges keep arriving between questions, use [Union-Find](07-union-find.md).

### P2. Keys and Rooms ([LeetCode 841](https://leetcode.com/problems/keys-and-rooms/), Medium)

**Problem:** There are `n` rooms. Only room 0 is open. `rooms[i]` lists the keys lying in room `i`, and key `k` opens room `k`. Can you visit every room?

**Example:** `rooms = [[1,3],[3,0,1],[2],[0]]` gives `false`. The only key for room 2 is inside room 2.

**Pattern:** Graph DFS

**How to recognize it:** A key in room `i` for room `k` is a **directed** edge `i -> k`. "Can you visit all rooms" means "can node 0 reach every node". The input is already an adjacency list.

**Brute force:** Go through all rooms again and again, opening anything for which an opened room holds a key. In the worst case each pass opens one room, so it is O(n * (n + K)) for K keys in total.

**Key idea:** Search from room 0 and count the rooms you mark. The answer is `true` when the count is `n`.

**Dry run:** on the example, with a stack. We mark on push here, which is fine because only the set of rooms matters.

| Pop room | Keys inside | Newly opened | Stack after | Opened count |
|---|---|---|---|---|
| start | - | 0 | `[0]` | 1 |
| 0 | 1, 3 | 1, 3 | `[1, 3]` | 3 |
| 3 | 0 | none | `[1]` | 3 |
| 1 | 3, 0, 1 | none | `[]` | 3 |

Only 3 of 4 rooms were opened.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool canVisitAllRooms(vector<vector<int>>& rooms) {
        vector<bool> opened(rooms.size(), false);
        vector<int> pending = {0};
        opened[0] = true;
        int count = 1;
        while (!pending.empty()) {
            int room = pending.back();
            pending.pop_back();
            for (int key : rooms[room]) {
                if (opened[key]) continue;
                opened[key] = true;
                count++;
                pending.push_back(key);
            }
        }
        return count == (int)rooms.size();
    }
};

int main() {
    Solution solution;
    vector<vector<int>> locked = {{1, 3}, {3, 0, 1}, {2}, {0}};
    assert(!solution.canVisitAllRooms(locked));
    vector<vector<int>> line = {{1}, {2}, {3}, {}};
    assert(solution.canVisitAllRooms(line));
    vector<vector<int>> oneWay = {{}, {0}};  // tricky: the arrow points the wrong way
    assert(!solution.canVisitAllRooms(oneWay));
    vector<vector<int>> selfKey = {{0}, {1}};  // keys to their own rooms
    assert(!solution.canVisitAllRooms(selfKey));
    vector<vector<int>> single = {{}};
    assert(solution.canVisitAllRooms(single));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + K) time, because each room is popped at most once and each key is read at most once. O(n) space for the marks and the stack.

**Edge cases:** a key to its own room; a room with no keys; a key that points back to room 0.

**Follow-up:** "May you start in any one room?" Trying every room is O(n * (n + K)). A faster way shrinks each [strongly connected component](12-strongly-connected-components.md) to one node. The answer is yes exactly when only one of these nodes has no incoming edge. Two such nodes cannot reach each other. If there is only one, walking arrows backwards from any node ends there, so it reaches everything.

### P3. Number of Provinces ([LeetCode 547](https://leetcode.com/problems/number-of-provinces/), Medium)

**Problem:** `isConnected` is an `n` x `n` matrix with 1 where two cities have a direct road. A province is a group of cities connected directly or through other cities. Count the provinces.

**Example:** `[[1,1,0],[1,1,0],[0,0,1]]` gives `2`: cities 0 and 1 form one province, and city 2 is alone.

**Pattern:** Graph DFS

**How to recognize it:** "Connected directly or indirectly" and "count the groups" means connected components. The matrix is symmetric, so the graph is undirected.

**Brute force:** Compute for every pair whether a path exists, with the [Floyd-Warshall](10-floyd-warshall-and-all-pairs.md) triple loop, then group. It costs O(n^3), far more than needed.

**Key idea:** Loop over the cities. Each unvisited city starts a new province, and a DFS marks all its cities. The neighbors of a city are the 1s in its row.

**Dry run:** on the example.

| Outer city | Visited already? | DFS marks | Provinces |
|---|---|---|---|
| 0 | no | 0, then 1 | 1 |
| 1 | yes | - | 1 |
| 2 | no | 2 | 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int findCircleNum(vector<vector<int>>& isConnected) {
        int n = isConnected.size(), provinces = 0;
        vector<bool> visited(n, false);
        for (int city = 0; city < n; city++) {
            if (visited[city]) continue;
            provinces++;  // nobody before could reach this city
            dfs(isConnected, city, visited);
        }
        return provinces;
    }

private:
    void dfs(const vector<vector<int>>& matrix, int city, vector<bool>& visited) {
        visited[city] = true;
        for (int other = 0; other < (int)matrix.size(); other++) {
            if (matrix[city][other] == 1 && !visited[other]) dfs(matrix, other, visited);
        }
    }
};

int main() {
    Solution solution;
    vector<vector<int>> example = {{1, 1, 0}, {1, 1, 0}, {0, 0, 1}};
    assert(solution.findCircleNum(example) == 2);
    vector<vector<int>> alone = {{1, 0, 0}, {0, 1, 0}, {0, 0, 1}};
    assert(solution.findCircleNum(alone) == 3);
    vector<vector<int>> single = {{1}};
    assert(solution.findCircleNum(single) == 1);
    // Tricky: 0 and 1 have no direct road, but both connect to 2.
    vector<vector<int>> indirect = {{1, 0, 1}, {0, 1, 1}, {1, 1, 1}};
    assert(solution.findCircleNum(indirect) == 1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time, because each of the n cities reads its row of n cells once. O(n) space for the visited array and the recursion stack.

**Edge cases:** one city; no roads; all cities connected. The diagonal is always 1, and the visited check ignores it.

**Follow-up:** "Can you beat O(n^2)?" Not with this input. Think of a matrix with no roads: to be sure of the answer n, you must check every pair, because any unchecked pair could be a road that joins two provinces.

### P4. Number of Connected Components in an Undirected Graph ([LeetCode 323](https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph/), Medium, Premium)

**Problem:** Given `n` nodes, numbered from 0, and a list of undirected edges, count the connected components.

**Example:** `n = 5`, `edges = [[0,1],[1,2],[3,4]]` gives `2`: {0,1,2} and {3,4}.

**Pattern:** Graph BFS

**How to recognize it:** The question names components. It is P3 with an edge list as input, so you build the adjacency list yourself. A node with no edges appears in no pair, but it still counts. So loop over `0` to `n - 1`, not over the edges.

**Brute force:** Give every node its own label. Pass over the edges again and again, giving both ends the smaller label, until nothing changes. Then count the different labels. This can need V passes, so it is O(V * E).

**Key idea:** The number of searches you must start equals the number of components.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int countComponents(int n, vector<vector<int>>& edges) {
        vector<vector<int>> graph(n);
        for (const auto& edge : edges) {
            graph[edge[0]].push_back(edge[1]);
            graph[edge[1]].push_back(edge[0]);
        }
        vector<bool> visited(n, false);
        int components = 0;
        for (int start = 0; start < n; start++) {
            if (visited[start]) continue;
            components++;
            visited[start] = true;
            queue<int> frontier;
            frontier.push(start);
            while (!frontier.empty()) {
                int node = frontier.front();
                frontier.pop();
                for (int next : graph[node]) {
                    if (visited[next]) continue;
                    visited[next] = true;
                    frontier.push(next);
                }
            }
        }
        return components;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> example = {{0, 1}, {1, 2}, {3, 4}};
    assert(solution.countComponents(5, example) == 2);
    vector<vector<int>> path = {{0, 1}, {1, 2}, {2, 3}, {3, 4}};
    assert(solution.countComponents(5, path) == 1);
    vector<vector<int>> none;
    assert(solution.countComponents(1, none) == 1);
    // Tricky: a cycle, so "n minus the number of edges" (here 1) is wrong. Node 3 is alone.
    vector<vector<int>> cycle = {{0, 1}, {1, 2}, {2, 0}};
    assert(solution.countComponents(4, cycle) == 2);
    cout << "All tests passed\n";
}
```

**Complexity:** O(V + E) time, because each node is queued once and each list is read once. O(V + E) space for the graph.

**Edge cases:** no edges (the answer is `n`); a cycle.

**Follow-up:** "The edges arrive one at a time. Report the count after each." Use [Union-Find](07-union-find.md): start with `n`, and subtract 1 each time an edge joins two different groups.

### P5. Clone Graph ([LeetCode 133](https://leetcode.com/problems/clone-graph/), Medium)

**Problem:** You get one node of a connected undirected graph. Each node has a value and a list of neighbor pointers. Return a **deep copy**: all new nodes, joined in the same way. The input may be empty (`nullptr`).

**Example:** The square `1 - 2 - 3 - 4 - 1`, given as node 1, must produce four new nodes `1' 2' 3' 4'` with the same four edges.

**Pattern:** Graph DFS, Hash map lookup

**How to recognize it:** "Deep copy" of objects that point to each other. To copy all of them you must walk the graph. Cycles mean you will meet the same node again, so you must remember it.

**Brute force:** Not meaningful. Copying neighbors recursively with no memory never ends on a cycle: 1 copies 2, which copies 1, which copies 2.

**Key idea:** Keep a map from each **original** node to its **copy**. It answers two questions at once: "have I seen this node?" and "which copy must I link to?" Put a copy into the map **before** you visit its neighbors.

**Dry run:** DFS on the square. The neighbor lists are 1: [2,4], 2: [1,3], 3: [2,4], 4: [1,3].

| Call | Already in the map? | What happens | Map keys after |
|---|---|---|---|
| clone(1) | no | make 1' | {1} |
| clone(2), from 1 | no | make 2' | {1,2} |
| clone(1), from 2 | yes | link 2' to 1' | {1,2} |
| clone(3), from 2 | no | make 3' | {1,2,3} |
| clone(2), from 3 | yes | link 3' to 2' | {1,2,3} |
| clone(4), from 3 | no | make 4' | {1,2,3,4} |
| clone(1), clone(3), from 4 | yes | link 4' to 1' and 3' | {1,2,3,4} |
| clone(4), from 1 | yes | link 1' to 4' | {1,2,3,4} |

Links to new nodes are added when their call returns: 3' gets 4', 2' gets 3', and 1' gets 2'.

The code also has `cloneGraphBfs`, a BFS version.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Node {  // LeetCode defines this class for you
public:
    int val;
    vector<Node*> neighbors;
    Node() : val(0) {}
    Node(int _val) : val(_val) {}
    Node(int _val, vector<Node*> _neighbors) : val(_val), neighbors(_neighbors) {}
};

class Solution {
public:
    Node* cloneGraph(Node* node) {  // DFS
        unordered_map<Node*, Node*> copies;
        return clone(node, copies);
    }

    Node* cloneGraphBfs(Node* node) {
        if (node == nullptr) return nullptr;
        unordered_map<Node*, Node*> copies = {{node, new Node(node->val)}};
        queue<Node*> frontier;
        frontier.push(node);
        while (!frontier.empty()) {
            Node* original = frontier.front();
            frontier.pop();
            for (Node* next : original->neighbors) {
                if (copies.count(next) == 0) {  // first time: create and schedule
                    copies[next] = new Node(next->val);
                    frontier.push(next);
                }
                copies[original]->neighbors.push_back(copies[next]);
            }
        }
        return copies[node];
    }

private:
    Node* clone(Node* original, unordered_map<Node*, Node*>& copies) {
        if (original == nullptr) return nullptr;
        auto found = copies.find(original);
        if (found != copies.end()) return found->second;
        Node* copy = new Node(original->val);
        copies[original] = copy;  // before the recursion, so that a cycle finds it
        for (Node* next : original->neighbors) copy->neighbors.push_back(clone(next, copies));
        return copy;
    }
};

// Test helpers. All nodes reachable from start, ordered by value (values are 1..n).
vector<Node*> allNodes(Node* start) {
    if (start == nullptr) return {};
    map<int, Node*> found = {{start->val, start}};
    vector<Node*> pending = {start};
    while (!pending.empty()) {
        Node* node = pending.back();
        pending.pop_back();
        for (Node* next : node->neighbors) {
            if (found.insert({next->val, next}).second) pending.push_back(next);
        }
    }
    vector<Node*> nodes;
    for (const auto& entry : found) nodes.push_back(entry.second);
    return nodes;
}

vector<vector<int>> describe(Node* start) {
    vector<vector<int>> lists;
    for (Node* node : allNodes(start)) {
        lists.push_back({});
        for (Node* next : node->neighbors) lists.back().push_back(next->val);
    }
    return lists;
}

Node* build(const vector<vector<int>>& lists) {
    vector<Node*> nodes;
    for (int i = 0; i < (int)lists.size(); i++) nodes.push_back(new Node(i + 1));
    for (int i = 0; i < (int)lists.size(); i++) {
        for (int value : lists[i]) nodes[i]->neighbors.push_back(nodes[value - 1]);
    }
    return nodes.empty() ? nullptr : nodes[0];
}

void destroy(Node* start) {
    for (Node* node : allNodes(start)) delete node;
}

void check(const vector<vector<int>>& lists) {
    Solution solution;
    Node* original = build(lists);
    for (Node* copy : {solution.cloneGraph(original), solution.cloneGraphBfs(original)}) {
        assert(describe(copy) == lists);  // same shape and same neighbor order
        vector<Node*> old = allNodes(original);
        for (Node* node : allNodes(copy)) assert(find(old.begin(), old.end(), node) == old.end());
        destroy(copy);
    }
    destroy(original);
}

int main() {
    check({{2, 4}, {1, 3}, {2, 4}, {1, 3}});  // the square
    check({});                                // empty graph
    check({{}});                              // one node, no edges
    check({{2}, {1}});                        // the smallest cycle of pointers
    check({{2, 3}, {1, 3}, {1, 2}});          // triangle: each node is shared by two others
    cout << "All tests passed\n";
}
```

**Complexity:** O(V + E) time on average, because each node is copied once and each neighbor entry costs one hash lookup, which is O(1) on average. O(V) extra space for the map and the queue or recursion stack. The copy itself takes O(V + E).

**Edge cases:** `nullptr`; one node with no neighbors; two nodes that point to each other.

**Follow-up:** "Where else does this map work?" In any deep copy of linked objects, such as [a list with random pointers](https://leetcode.com/problems/copy-list-with-random-pointer/).

### P6. Time Needed to Inform All Employees ([LeetCode 1376](https://leetcode.com/problems/time-needed-to-inform-all-employees/), Medium)

**Problem:** `n` employees form a tree. `manager[i]` is the manager of employee `i`, and it is -1 for the head. Employee `i` needs `informTime[i]` minutes to tell all direct reports at once. The head starts at minute 0. When does the last employee hear the news?

**Example:** `n = 7`, `headID = 0`, `manager = [-1,0,0,1,1,2,2]`, `informTime = [4,2,6,0,0,0,0]` gives `10`.

```text
        0 (4 min)
       /          \
  1 (2 min)    2 (6 min)
    /   \        /   \
   3     4      5     6
```

**Pattern:** Tree DFS

**How to recognize it:** Every person has exactly one manager and everyone is below the head: that is a tree, given as a parent array. A value (the arrival time) builds up from the root downward. Teams talk **at the same time**, so you want the largest root-to-node sum, not the total of all times.

**Brute force:** For every employee, walk up the manager chain and add the times. On one long chain that is O(n^2), too slow for n = 100,000.

**Key idea:** An employee's arrival time is the manager's arrival time plus the manager's `informTime`. Walk down from the head, carry the time with you, and keep the maximum.

**Dry run:** on the example, with a stack of (employee, arrival time).

| Pop | Pushes | Best after |
|---|---|---|
| (0, 0) | (1, 4), (2, 4) | 0 |
| (2, 4) | (5, 10), (6, 10) | 4 |
| (6, 10) | none | 10 |
| (5, 10) | none | 10 |
| (1, 4) | (3, 6), (4, 6) | 10 |
| (4, 6) | none | 10 |
| (3, 6) | none | 10 |

No visited array is needed. We only walk from a manager down to a report, and each report has one manager, so nobody is reached twice.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int numOfMinutes(int n, int headID, vector<int>& manager, vector<int>& informTime) {
        vector<vector<int>> reports(n);
        for (int i = 0; i < n; i++) {
            if (manager[i] != -1) reports[manager[i]].push_back(i);
        }
        // At most 100,000 people times 1,000 minutes, so int is enough.
        int latest = 0;
        vector<pair<int, int>> pending = {{headID, 0}};  // own stack: the tree may be a long chain
        while (!pending.empty()) {
            auto [person, arrival] = pending.back();
            pending.pop_back();
            latest = max(latest, arrival);
            for (int report : reports[person]) {
                pending.push_back({report, arrival + informTime[person]});
            }
        }
        return latest;
    }
};

int main() {
    Solution solution;
    vector<int> manager = {-1, 0, 0, 1, 1, 2, 2}, times = {4, 2, 6, 0, 0, 0, 0};
    assert(solution.numOfMinutes(7, 0, manager, times) == 10);  // the sum of all times is 12
    vector<int> star = {2, 2, -1, 2, 2, 2}, starTimes = {0, 0, 1, 0, 0, 0};
    assert(solution.numOfMinutes(6, 2, star, starTimes) == 1);
    vector<int> alone = {-1}, aloneTimes = {0};
    assert(solution.numOfMinutes(1, 0, alone, aloneTimes) == 0);

    int n = 100000;  // a chain: 99,999 people pass the news on
    vector<int> chain(n), chainTimes(n, 1000);
    for (int i = 0; i < n; i++) chain[i] = i - 1;
    chainTimes[n - 1] = 0;
    assert(solution.numOfMinutes(n, 0, chain, chainTimes) == 99999000);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each employee is pushed once. O(n) space for the report lists and the stack.

**Edge cases:** one employee; a chain of 100,000; a head whose ID is not 0.

**Follow-up:** "Do it without building the report lists." Compute each arrival time by walking **up** to the manager, and save every result so that no chain is walked twice (memoization). It is still O(n).

### P7. Reorder Routes to Make All Paths Lead to the City Zero ([LeetCode 1466](https://leetcode.com/problems/reorder-routes-to-make-all-paths-lead-to-the-city-zero/), Medium)

**Problem:** `n` cities are joined by `n - 1` one-way roads. If you ignore the directions, the roads form a tree. Find the smallest number of roads to reverse so that every city can drive to city 0.

**Example:** `n = 6`, `connections = [[0,1],[1,3],[2,3],[4,0],[4,5]]` gives `3`. This tree happens to be a line:

```text
2 -> 3 <- 1 <- 0 <- 4 -> 5
```

**Pattern:** Graph DFS

**How to recognize it:** `n - 1` roads with one route between any two cities means a tree. The roads are directed, but you must walk the whole tree starting at 0, so you need to cross roads in both directions while remembering each real direction.

**Brute force:** Try all 2^(n-1) choices of roads to reverse and test each one. This is exponential.

**Key idea:** In a tree, a city has only one route to 0. So **every** road must point toward 0, and when all of them do, every city can drive there. Walk outward from 0. A road whose real arrow points the same way as your walk points **away** from 0, so it must be reversed. For each road `a -> b`, store `b` in the list of `a` with cost 1, and `a` in the list of `b` with cost 0. The answer is the sum of the costs you walk.

**Dry run:** on the example.

| From city | To new city | Real road | Reverse it? | Count |
|---|---|---|---|---|
| 0 | 1 | `0 -> 1` | yes | 1 |
| 0 | 4 | `4 -> 0` | no | 1 |
| 4 | 5 | `4 -> 5` | yes | 2 |
| 1 | 3 | `1 -> 3` | yes | 3 |
| 3 | 2 | `2 -> 3` | no | 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minReorder(int n, vector<vector<int>>& connections) {
        vector<vector<pair<int, int>>> graph(n);  // (neighbor, cost of walking there)
        for (const auto& road : connections) {
            graph[road[0]].push_back({road[1], 1});  // walking along the real arrow
            graph[road[1]].push_back({road[0], 0});  // walking against it
        }
        int reversals = 0;
        vector<pair<int, int>> pending = {{0, -1}};  // (city, the city we came from)
        while (!pending.empty()) {
            auto [city, parent] = pending.back();
            pending.pop_back();
            for (auto [next, cost] : graph[city]) {
                if (next == parent) continue;  // enough in a tree, not in a general graph
                reversals += cost;
                pending.push_back({next, city});
            }
        }
        return reversals;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> line = {{0, 1}, {1, 3}, {2, 3}, {4, 0}, {4, 5}};
    assert(solution.minReorder(6, line) == 3);
    vector<vector<int>> zigzag = {{1, 0}, {1, 2}, {3, 2}, {3, 4}};
    assert(solution.minReorder(5, zigzag) == 2);
    vector<vector<int>> done = {{1, 0}, {2, 0}};
    assert(solution.minReorder(3, done) == 0);
    vector<vector<int>> one = {{0, 1}};
    assert(solution.minReorder(2, one) == 1);
    vector<vector<int>> away = {{2, 3}, {0, 1}, {1, 2}};  // tricky: roads in any order, all wrong
    assert(solution.minReorder(4, away) == 3);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each road is stored twice and read twice. O(n) space for the lists and the stack.

**Follow-up:** "Give the answer for **every** city as the capital." Compute it for city 0. Then move the capital from a city `u` to its neighbor `v`. Only the road between them changes its status: if its real arrow is `u -> v`, the count drops by 1, and otherwise it grows by 1. This technique is called [rerooting](../09-dynamic-programming/11-tree-dp.md).

### P8. Minimize Malware Spread ([LeetCode 924](https://leetcode.com/problems/minimize-malware-spread/), Hard)

**Problem:** In a network, the `n` x `n` matrix `graph` has 1 where two nodes are linked (2 <= n <= 300). The distinct nodes in `initial` (at least one) are infected, and malware spreads over every direct link until it cannot go further. Remove exactly one node **from the list** `initial` (it stays in the network) so that the final number of infected nodes is smallest. Return that node. On a tie, return the smallest index.

**Example:** `n = 7`, direct links `0-1`, `1-2`, `3-4`, `5-6`, and `initial = [0,1,4]` give `4`. Without 4, only 3 nodes get infected. Without 0 or 1, 5 nodes do.

```text
  0* - 1* - 2        3 - 4*        5 - 6        * = in initial
```

**Pattern:** Graph DFS

**How to recognize it:** Malware crosses any link, in both directions, as far as it can. So one infected node infects its whole **connected component** (section 7). "Remove one node from `initial`" changes only where the spread starts, never the links. So label the components once, then ask two things about each: how big is it, and how many nodes of `initial` are inside?

**Brute force:** For each candidate, search from all the other nodes of `initial` and count what is reached. With n candidates and O(n^2) per search on a matrix, that is O(n^3). That passes for n = 300, but it repeats almost the same search each time.

**Key idea:** Removing `x` can only change the component of `x`. With another infected node in it, you save 0. If `x` is the only one, you save the whole component. Pick the candidate that saves the most.

**Dry run:** on the example. First label the components.

| Component | Nodes | Size | Nodes of `initial` inside |
|---|---|---|---|
| A | 0, 1, 2 | 3 | 2 |
| B | 3, 4 | 2 | 1 |
| C | 5, 6 | 2 | 0 |

Then try each candidate.

| Candidate | Component | Saves | Answer so far |
|---|---|---|---|
| 0 | A | 0 | 0 |
| 1 | A | 0 | 0 (a tie, and 1 is not smaller) |
| 4 | B | 2 | 4 |

A is the biggest component, but removing one of its two infected nodes saves nothing.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minMalwareSpread(vector<vector<int>>& graph, vector<int>& initial) {
        int n = graph.size();
        vector<int> label(n, -1), nodeCount;  // component of each node, size of each component
        for (int start = 0; start < n; start++) {
            if (label[start] != -1) continue;
            nodeCount.push_back(0);
            dfs(graph, start, (int)nodeCount.size() - 1, label, nodeCount);
        }
        vector<int> sources(nodeCount.size(), 0);  // nodes of initial in each component
        for (int node : initial) sources[label[node]]++;

        int answer = -1, bestSaved = -1;  // so the first candidate is always taken
        for (int node : initial) {
            int component = label[node];
            // With a second infected node here, the component is infected anyway.
            int saved = sources[component] == 1 ? nodeCount[component] : 0;
            if (saved > bestSaved || (saved == bestSaved && node < answer)) {
                answer = node;
                bestSaved = saved;
            }
        }
        return answer;
    }

private:
    void dfs(const vector<vector<int>>& graph, int node, int component,
             vector<int>& label, vector<int>& nodeCount) {
        label[node] = component;
        nodeCount[component]++;
        for (int next = 0; next < (int)graph.size(); next++) {
            if (graph[node][next] == 1 && label[next] == -1) {
                dfs(graph, next, component, label, nodeCount);
            }
        }
    }
};

// Test helper: builds the matrix from a list of direct links.
vector<vector<int>> matrixOf(int n, const vector<pair<int, int>>& links) {
    vector<vector<int>> graph(n, vector<int>(n, 0));
    for (int i = 0; i < n; i++) graph[i][i] = 1;
    for (auto [a, b] : links) graph[a][b] = graph[b][a] = 1;
    return graph;
}

int main() {
    Solution solution;
    vector<vector<int>> example = matrixOf(7, {{0, 1}, {1, 2}, {3, 4}, {5, 6}});
    vector<int> initial = {0, 1, 4};
    assert(solution.minMalwareSpread(example, initial) == 4);

    vector<vector<int>> apart = matrixOf(2, {});
    vector<int> one = {1};
    assert(solution.minMalwareSpread(apart, one) == 1);  // the only choice

    // Tricky: no removal helps, so take the smallest index. initial is not sorted.
    vector<vector<int>> triangle = matrixOf(3, {{0, 1}, {1, 2}, {0, 2}});
    vector<int> two = {2, 1};
    assert(solution.minMalwareSpread(triangle, two) == 1);

    vector<vector<int>> couples = matrixOf(4, {{0, 1}, {2, 3}});
    vector<int> tie = {3, 0};  // each removal saves 2
    assert(solution.minMalwareSpread(couples, tie) == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time, because the DFS reads each of the n rows once, and the loop over `initial` is only O(n). O(n) space for the labels, the counts and the recursion stack.

**Edge cases:** no removal saves anything (return the smallest node **of `initial`**); `initial` is not sorted; ties.

**Follow-up:** "What if the removed node is deleted from the network, with its links?" That is [LeetCode 928](https://leetcode.com/problems/minimize-malware-spread-ii/). Label the components of only the nodes outside `initial`. Deleting `x` saves such a component exactly when `x` is the only node of `initial` with a link into it. Add these sizes per candidate and take the largest (same tie rule).

### P9. Find All People With Secret ([LeetCode 2092](https://leetcode.com/problems/find-all-people-with-secret/), Hard)

**Problem:** There are `n` people (2 <= n <= 100,000). At time 0, person 0 tells a secret to `firstPerson` (not 0). Each of the 1 to 100,000 `meetings[i] = [x, y, time]` joins two different people at a time from 1 to 100,000. If one of them knows the secret, both know it afterwards. It travels instantly, so it can pass through several meetings of the same time. Return everyone who knows it at the end, in any order.

**Example:** `n = 6`, `meetings = [[3,5,4],[2,3,2],[3,4,1],[1,2,2]]`, `firstPerson = 1` gives `[0,1,2,3,5]`. At time 2 the secret goes from 1 to 2 to 3. Person 4 met 3 at time 1, which was too early.

**Pattern:** Graph BFS, Sorting

**How to recognize it:** Each meeting is an undirected link **with a time**. "Travels instantly" means that within one time it is plain reachability, so BFS (section 2). Old links do not carry it later. So sort by time and search one small graph per time. Several people may already know, so all of them start in the queue. This is called [multi-source BFS](04-bfs-shortest-path-patterns.md).

**Brute force:** Take the times in order. Scan the meetings of one time again and again, passing the secret on, until a scan changes nothing. If all M meetings have the same time and form a chain listed backwards, that is about M scans of M meetings: O(M^2), too slow for M = 100,000. One pass is wrong: it may read `[2,3,2]` before person 2 knows.

**Key idea:** For one time, build a graph from only that time's meetings. Everyone connected there to a person who knows will know. BFS finds them in time proportional to the number of those meetings. Then throw the links away.

**Dry run:** on the example. Before the meetings, 0 and 1 know.

| Time | Links now | Start queue | Passed on | Know afterwards |
|---|---|---|---|---|
| 1 | 3-4 | empty | nothing | 0, 1 |
| 2 | 2-3, 1-2 | 1 | 1 to 2, then 2 to 3 | 0, 1, 2, 3 |
| 4 | 3-5 | 3 | 3 to 5 | 0, 1, 2, 3, 5 |

Two details keep it fast. Create the array of lists only once, because a new one for every time could cost O(n * M). A person with d meetings at one time can enter the start queue d times. Reading d entries d times is O(d^2), so the code empties a list once read.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> findAllPeople(int n, vector<vector<int>>& meetings, int firstPerson) {
        sort(meetings.begin(), meetings.end(),
             [](const vector<int>& a, const vector<int>& b) { return a[2] < b[2]; });
        vector<bool> knows(n, false);
        knows[0] = knows[firstPerson] = true;
        vector<vector<int>> graph(n);  // holds the meetings of one time only
        int total = meetings.size();
        for (int first = 0, last = 0; first < total; first = last) {
            while (last < total && meetings[last][2] == meetings[first][2]) {
                int x = meetings[last][0], y = meetings[last][1];
                graph[x].push_back(y);
                graph[y].push_back(x);
                last++;
            }
            queue<int> frontier;  // starts with everyone here who already knows
            for (int i = first; i < last; i++) {
                for (int side = 0; side < 2; side++) {
                    if (knows[meetings[i][side]]) frontier.push(meetings[i][side]);
                }
            }
            while (!frontier.empty()) {
                int person = frontier.front();
                frontier.pop();
                for (int other : graph[person]) {
                    if (knows[other]) continue;
                    knows[other] = true;
                    frontier.push(other);
                }
                graph[person].clear();  // a person may be queued twice: read the list once
            }
            for (int i = first; i < last; i++) {  // these links end with this time
                graph[meetings[i][0]].clear();
                graph[meetings[i][1]].clear();
            }
        }
        vector<int> result;
        for (int person = 0; person < n; person++) {
            if (knows[person]) result.push_back(person);
        }
        return result;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> example = {{3, 5, 4}, {2, 3, 2}, {3, 4, 1}, {1, 2, 2}};
    assert((solution.findAllPeople(6, example, 1) == vector<int>{0, 1, 2, 3, 5}));

    vector<vector<int>> useless = {{1, 2, 7}};  // neither of the two knows
    assert((solution.findAllPeople(4, useless, 3) == vector<int>{0, 3}));

    // Tricky: the links of time 1 must not still exist at time 2.
    vector<vector<int>> expired = {{2, 3, 1}, {1, 2, 2}};
    assert((solution.findAllPeople(4, expired, 1) == vector<int>{0, 1, 2}));

    // Large: person 0 is in 99,999 meetings at the same time.
    int n = 100000;
    vector<vector<int>> busy;
    for (int i = 1; i < n; i++) busy.push_back({0, i, 5});
    assert((int)solution.findAllPeople(n, busy, 1).size() == n);
    cout << "All tests passed\n";
}
```

**Complexity:** O(M log M + n) time for M meetings: sorting, then work proportional to each time group, plus O(n) for setup and the answer. O(n + M) space for the marks, the lists, the queue and the sorting stack.

**Edge cases:** all meetings at one time; a chain listed in the wrong order; a meeting where nobody knows yet.

**Follow-up:** "Can you use [Union-Find](07-union-find.md)?" Yes. Join 0 with `firstPerson`. For each time, join the pairs of its meetings. Then reset every person at those meetings who is not in the group of 0 back to a group of one, because those links expire.

## Common pitfalls

1. **Marking on pop in BFS.** The same node enters the queue many times. If you also expand every copy, the time can grow exponentially. Mark when you push.

2. **Storing an undirected edge once.** `graph[a].push_back(b)` alone makes a one-way street. Also add `graph[b].push_back(a)`.

3. **Searching only from node 0.** The graph may not be connected. If every node must be handled, loop over all nodes and start a search at each unvisited one.

4. **Using DFS for the fewest edges.** The first path DFS finds can be long, as `0 - 1 - 3 - 2` was. A visited mark then blocks the shorter way. Use BFS.

5. **Passing by value.** `void dfs(vector<vector<int>> graph, ...)` copies the whole graph at every call. A `visited` vector passed by value loses the marks made deeper down. Pass both by reference.

6. **Using only a parent check on a general graph.** `if (next != parent)` is enough in a tree. With a cycle, the walk goes round forever. Keep a visited set.

7. **Saving the copy too late in a clone.** `Node* copy = ...;`, then the recursive calls, then `copies[original] = copy;` recurses forever on a cycle. Save it first.

8. **Deep recursion.** Recursive DFS on a chain of 100,000 or more nodes can overflow the call stack. Use your own stack (section 4).

## Practice list

- [ ] [Employee Importance](https://leetcode.com/problems/employee-importance/) (LeetCode 690, Medium): map each id to its record, then add up everything below the given id.
- [ ] [Jump Game III](https://leetcode.com/problems/jump-game-iii/) (LeetCode 1306, Medium): each index has at most two outgoing edges.
- [ ] [Reachable Nodes With Restrictions](https://leetcode.com/problems/reachable-nodes-with-restrictions/) (LeetCode 2368, Medium): mark the banned nodes as visited before you start.
- [ ] [All Paths From Source to Target](https://leetcode.com/problems/all-paths-from-source-to-target/) (LeetCode 797, Medium): DFS that keeps the current path and removes the last node on the way back.
- [ ] [Count the Number of Complete Components](https://leetcode.com/problems/count-the-number-of-complete-components/) (LeetCode 2685, Medium): for each component, count its nodes and the sum of their degrees.
- [ ] [Count Unreachable Pairs of Nodes in an Undirected Graph](https://leetcode.com/problems/count-unreachable-pairs-of-nodes-in-an-undirected-graph/) (LeetCode 2316, Medium): use component sizes, and count in `long long`.
- [ ] [Minimum Score of a Path Between Two Cities](https://leetcode.com/problems/minimum-score-of-a-path-between-two-cities/) (LeetCode 2492, Medium): a path may reuse roads, so look at every edge in the component of city 1.
- [ ] [Minimum Time to Collect All Apples in a Tree](https://leetcode.com/problems/minimum-time-to-collect-all-apples-in-a-tree/) (LeetCode 1443, Medium): a child edge costs 2 only if the child or a node below it has an apple.

## Interview questions

<details>
<summary><strong>Q1. When do you choose BFS, and when DFS?</strong></summary>

I choose BFS when I need the fewest edges, the nearest target or a level by level order. I choose DFS when a node needs results from the nodes below it, or when I need entry and exit order, for example to find cycles. For plain reachability or counting components, both work in O(V + E). Their memory differs: BFS grows with the width of the graph and DFS with the length of a path.

</details>

<details>
<summary><strong>Q2. There is a loop inside a loop. Why is the time O(V + E) and not O(V * E)?</strong></summary>

The visited mark makes sure that each node is expanded only once. When a node is expanded, the inner loop reads only that node's own list. So over the whole run the inner loop reads each list once. The lengths add up to 2E in an undirected graph and E in a directed one.

</details>

<details>
<summary><strong>Q3. Why does BFS give the shortest path, and when does it stop being true?</strong></summary>

The queue releases nodes in order of their distance from the start, so a node is first found through a path with the fewest edges. This needs every edge to cost the same. With different costs, fewer edges can be more expensive, so I use Dijkstra when no cost is negative. To return the path itself, I save the parent of each node when I mark it, then walk back from the target.

</details>

<details>
<summary><strong>Q4. What is a back edge, and what does it tell you?</strong></summary>

It is an edge from the current node to itself or to an ancestor that is still open in the DFS. A directed graph has a cycle exactly when DFS finds such an edge. In an undirected graph I must not count the edge I just came by as a back edge.

</details>
