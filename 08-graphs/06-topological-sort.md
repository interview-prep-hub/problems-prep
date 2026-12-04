# Topological Sort

> **Level:** Intermediate · **Priority:** T1 · **Time:** 270 min · **Read first:** [Graphs from zero](01-graph-from-zero.md), [BFS and DFS](02-bfs-and-dfs.md) · **Next:** [Union-Find](07-union-find.md)

A topological sort puts tasks in an order where every task comes after the tasks it depends on. Interviews ask it often, as course schedules, build orders and recipes, and it also lets you run dynamic programming on a graph with no cycles.

## Quick revision

- An edge `u -> v` means "**u must come before v**". Decide this before you write code.
- A **DAG** is a directed graph with no cycle. A **topological order** lists all nodes so that every edge points forward. It exists **exactly when** the graph is a DAG.
- The **in-degree** of a node is the number of edges that point into it.
- **Kahn:** queue every node with in-degree 0. Pop one, output it, lower the in-degree of its out-neighbors, and queue those that reach 0.
- **Cycle test:** Kahn outputs fewer than V nodes.
- **DFS method:** add a node to a list when it **finishes**, then reverse the list. Three states catch cycles.
- Both take **O(V + E)** time (V nodes, E edges).
- **Smallest order:** use a min-heap. O(V log V + E).
- **Unique order:** at every step of Kahn, exactly one node is ready, and all nodes come out.
- **Layers:** process one full queue level at a time. The number of levels is the fewest rounds.
- **DP on a DAG:** walk in topological order. When you reach a node, its value is final.
- Shortest and longest paths in a DAG work this way, **even with negative edges**.
- **Critical path:** `finish[v] = time[v] + max(finish of prerequisites)`. The answer is the largest finish.
- **Slack** is how long a task may be delayed without delaying the project. Critical tasks have slack 0.

## How to recognize it

Ask these four questions. If the answers to 1, 2 and 3 are yes, think of topological sort. Question 4 tells you which version.

1. Are there **items**, and rules of the form "A must happen before B" (or "A needs B", "A is smaller than B")?
2. Do the rules have a **direction**? "A and B are connected" has none.
3. Do you need a valid order, to know whether one exists, or a value that builds up along the arrows?
4. What exactly is asked?

| The question | The version |
|---|---|
| Can everything be done? | Kahn, then compare the count with V |
| Give any valid order | Kahn or DFS |
| Give the smallest valid order | Kahn with a min-heap |
| Is the order forced, with only one choice? | Kahn, and the queue must never hold 2 nodes |
| Fewest rounds, if any number of tasks fit in one round | Kahn level by level |
| Total time, if each task has its own duration and tasks run in parallel | Critical path |
| Best, longest or number of paths in a DAG | DP in topological order |

| Words in the problem | What they tell you |
|---|---|
| "prerequisite", "depends on", "must be taken before" | Each pair is a directed edge |
| "return an order in which you can finish" | Topological order, empty if there is a cycle |
| "you can make X if you have all its ingredients" | A node becomes ready when its in-degree reaches 0 |
| "sorted by the rules of an unknown alphabet" | Hidden edges: compare neighbor words |
| "is this the only sequence that fits" | Check that the order is unique |
| "above", "left of", "before it in the list" | Each condition is an edge |
| "minimum number of semesters", "any number at the same time" | Levels, or the critical path if durations differ |
| "strictly increasing path" | The values give the edge directions, so there is no cycle |
| "remove all leaves, then repeat" | Kahn's idea on a tree |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Undirected "connected" pairs, "how many groups" | [Union-Find](07-union-find.md) or [BFS and DFS](02-bfs-and-dfs.md) | There is no "before", so there is nothing to order |
| Cycles in an **undirected** graph, or "which nodes can never get stuck in a cycle" | [Cycle detection](05-cycle-detection-and-bipartite.md) | In-degrees need directions. Safe states are solved there (Kahn on reversed edges also works) |
| Cycles are allowed, and a whole cycle counts as one unit | [Strongly connected components](12-strongly-connected-components.md) | Shrink each cycle group to one node. The result is a DAG |
| Cheapest path in a graph that may have cycles | [Dijkstra](08-dijkstra.md) or [Bellman-Ford](09-bellman-ford-and-spfa.md) | No topological order exists |
| Only `k` tasks per round, with small n | [Bitmask DP](../09-dynamic-programming/12-bitmask-dp.md) | Which ready tasks you pick now changes the later rounds |
| One list of numbers and a comparison rule that covers every pair | [Custom sorting](../04-sorting-searching/05-custom-sorting.md) | A normal sort is enough. Topological sort is for rules on only some pairs |

## 1. The idea in plain English

Think about getting dressed. You put on socks before shoes, and a shirt before the belt that holds it in. Shirt first or socks first does not matter.

Draw each item as a node. Draw an arrow from A to B when A must come before B.

```mermaid
flowchart LR
    U["0 underwear"] --> T["1 trousers"]
    T --> B["2 belt"]
    S["3 shirt"] --> B
    T --> H["5 shoes"]
    K["4 socks"] --> H
```

A **topological order** is a list of all the nodes in which every arrow points from an earlier item to a later one. Here is one:

```text
underwear, shirt, socks, trousers, belt, shoes
```

There are usually many valid orders. This graph has 30.

### When does an order exist?

It exists **exactly when** the graph has no cycle.

- **A cycle means no order.** Say A needs B, B needs C, and C needs A. Whichever of the three you list first, the one it needs is not before it.
- **No cycle means there is an order.** Some node has no incoming edge. If every node had one, you could walk backwards along edges forever. With a finite number of nodes you would repeat a node, and that is a cycle. So take a node with no incoming edge, put it first, and delete it. What is left still has no cycle, so repeat.

## 2. Kahn's algorithm

You do not really delete nodes. You keep a count for each node: the **in-degree**, which is the number of edges pointing into it. In the picture, it counts the arrows into an item: the belt has 2.

1. Count the in-degree of every node.
2. Put every node with in-degree 0 into a queue. These nodes are **ready**.
3. Pop a ready node and add it to the order.
4. For each edge from it, lower the in-degree of the target by 1. If it becomes 0, push the target.
5. Repeat until the queue is empty.

### Dry run

At the start, underwear (0), shirt (3) and socks (4) have in-degree 0. Trousers has 1. Belt and shoes have 2.

| Step | Pop | In-degree changes | Queue after | Order length |
|---|---|---|---|---|
| 1 | underwear | trousers 1 to 0 | shirt, socks, trousers | 1 |
| 2 | shirt | belt 2 to 1 | socks, trousers | 2 |
| 3 | socks | shoes 2 to 1 | trousers | 3 |
| 4 | trousers | belt 1 to 0, shoes 1 to 0 | belt, shoes | 4 |
| 5 | belt | none | shoes | 5 |
| 6 | shoes | none | empty | 6 |

All 6 nodes came out, so the order is complete.

### Template

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// after[u] lists the nodes that must come after u.
// Returns a topological order, or a shorter list if the graph has a cycle.
vector<int> topologicalOrder(const vector<vector<int>>& after) {
    int n = after.size();
    vector<int> inDegree(n, 0);
    for (int u = 0; u < n; u++)
        for (int v : after[u]) inDegree[v]++;

    queue<int> ready;
    for (int u = 0; u < n; u++)
        if (inDegree[u] == 0) ready.push(u);

    vector<int> order;
    while (!ready.empty()) {
        int u = ready.front();
        ready.pop();
        order.push_back(u);
        for (int v : after[u])
            if (--inDegree[v] == 0) ready.push(v);  // its last prerequisite is done
    }
    return order;
}

int main() {
    // 0 underwear, 1 trousers, 2 belt, 3 shirt, 4 socks, 5 shoes
    vector<vector<int>> dressing = {{1}, {2, 5}, {}, {2}, {5}, {}};
    assert((topologicalOrder(dressing) == vector<int>{0, 3, 4, 1, 2, 5}));
    assert(topologicalOrder({}).empty());                       // no nodes
    assert(topologicalOrder({{1}, {2}, {1}, {}}).size() == 2);  // only 0 and 3 come out
    cout << "All tests passed\n";
}
```

O(V + E) time: each node is pushed and popped at most once, and each edge is looked at once to count and at most once to lower a count. O(V) extra space for the counts, the queue and the output, on top of the O(V + E) graph.

### The count detects cycles

Kahn outputs all V nodes **exactly when** there is no cycle.

- **If there is a cycle,** no node on it ever reaches in-degree 0. The first one to reach 0 would need the node before it on the cycle to be popped even earlier.
- **If some nodes are left over,** each of them still waits for another left-over node. Walk backwards along those edges. You must repeat a node, so there is a cycle.

Be careful: a left-over node is not always **on** a cycle. It may only come after one.

## 3. Reading edges from the clue

The usual mistake is in building the graph. Write one sentence for your problem, "an edge u -> v means ...", and keep to it.

| The clue | Edge |
|---|---|
| `[a, b]` means "to take a, first take b" (LeetCode 207 and 210) | `b -> a` |
| `[prev, next]` means "prev comes before next" (LeetCode 1136 and 2050) | `prev -> next` |
| "recipe R needs ingredient x" | `x -> R` |
| "word1 comes before word2 in the alien dictionary" | first differing letter of word1 -> that of word2 |
| a known subsequence `[5, 2, 8]` of the answer | `5 -> 2`, `2 -> 8` |
| "cell values must strictly increase along the path" | smaller cell -> larger neighbor |

## 4. The DFS method

A node **finishes** when DFS has followed all its out-edges and returns from it. Write down each node at the moment it finishes. Then reverse the list.

On the same picture, start a DFS from nodes 0, 1, 2 and so on, skipping nodes already visited. Follow edges in the order 1 -> 2, then 1 -> 5.

| Event | Finish list |
|---|---|
| 0 calls 1, 1 calls 2. Belt (2) has no out-edges and finishes | 2 |
| 1 calls 5. Shoes (5) finishes | 2, 5 |
| 1 finishes, then 0 finishes | 2, 5, 1, 0 |
| Start at 3. Its neighbor 2 is done. 3 finishes | 2, 5, 1, 0, 3 |
| Start at 4. Its neighbor 5 is done. 4 finishes | 2, 5, 1, 0, 3, 4 |

Reversed: `4, 3, 0, 1, 5, 2`, which is socks, shirt, underwear, trousers, shoes, belt. It differs from Kahn's answer, and both are valid.

### Why it works, and the three states

Each node is in one of three states: **new** (not visited), **active** (on the current DFS path) or **done** (finished). Look at the moment when DFS at `u` examines an edge `u -> v`.

| State of v | Meaning | Who finishes first |
|---|---|---|
| new | DFS enters v now | v finishes before u returns |
| done | v finished earlier | v |
| active | There is a path from v down to u, plus the edge back to v | This is a **cycle** |

So without a cycle, `v` always finishes before `u`. After reversing, `u` comes before `v`, which is what the edge asks.

DFS also never misses a cycle. Take the first node of a cycle that DFS enters. The search from it reaches the rest of the cycle before it finishes, so the edge that closes the cycle points to an active node.

[P2](#p2-course-schedule-ii-leetcode-210-medium) has the code.

| | Kahn | DFS |
|---|---|---|
| How it detects a cycle | Output is shorter than V | It meets an active node |
| Smallest order, levels, unique order | Easy | Not natural |
| Recursion depth | None | Up to V, so very long chains can overflow the call stack |

## 5. Smallest order and unique order

At any moment, Kahn's queue holds all the ready nodes. **Any** of them may go next.

- For the **lexicographically smallest** order (compare two orders at the first position where they differ, and the smaller node wins), always take the smallest ready node. Use a min-heap. This is safe because, with no cycle, any ready node can go next and the rest can still be finished. It takes O(V log V + E) time.
- With no cycle, the order is **unique** exactly when there is never a choice. If two nodes are ready together, either may go first, so there are two orders. If only one is ever ready, every order is forced to take it. [P6](#p6-sequence-reconstruction-leetcode-444-medium-premium) has the code for this check.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<int> smallestOrder(const vector<vector<int>>& after) {
    vector<int> inDegree(after.size(), 0), order;
    for (const auto& list : after)
        for (int v : list) inDegree[v]++;
    priority_queue<int, vector<int>, greater<int>> ready;  // min-heap
    for (int u = 0; u < (int)after.size(); u++)
        if (inDegree[u] == 0) ready.push(u);
    while (!ready.empty()) {
        int u = ready.top();
        ready.pop();
        order.push_back(u);
        for (int v : after[u])
            if (--inDegree[v] == 0) ready.push(v);
    }
    return order;  // shorter than n if there is a cycle
}

int main() {
    assert((smallestOrder({{1}, {2, 5}, {}, {2}, {5}, {}}) == vector<int>{0, 1, 3, 2, 4, 5}));
    assert(smallestOrder({{1}, {0}}).empty());
    assert((smallestOrder({{}, {}, {}, {1}}) == vector<int>{0, 2, 3, 1}));  // 1 waits for 3
    cout << "All tests passed\n";
}
```

A trap: "smallest order" does not mean "node 1 as early as possible". With the edge `3 -> 1` and a free node 2, the smallest order is `2, 3, 1`, but `3, 1, 2` places node 1 earlier. To place node 1 as early as possible, then node 2, and so on, reverse all edges, always take the **largest** ready node, and reverse the result.

## 6. Layers: tasks in rounds

Suppose you can do **any number** of ready tasks in one round. How many rounds do you need?

Take everything that is ready now as round 1. What becomes ready because of round 1 is round 2.

Round 1 is underwear, shirt and socks. Round 2 is trousers. Round 3 is belt and shoes.

In code, read `ready.size()` before each round and pop exactly that many nodes. This is the level-by-level loop of [BFS](02-bfs-and-dfs.md).

The number of rounds equals the number of nodes on the **longest path**. You cannot do better, because the nodes of a path need different rounds. Kahn needs no more, because a node runs in the round right after its latest prerequisite. [P3](#p3-parallel-courses-leetcode-1136-medium-premium) has the code.

## 7. DP on a DAG

Dynamic programming (DP) builds the answer for a state from other answers, which must be ready first. A topological order guarantees that.

```text
edges with weights:   0 -> 1 (5)    0 -> 2 (2)    1 -> 2 (-4)    1 -> 3 (3)    2 -> 3 (6)
topological order:    0, 1, 2, 3
```

**To relax** an edge `u -> v` means: check whether going through `u` gives `v` a better value, and keep it if so. Find the shortest distance from node 0:

| Process node | Its final distance | dist[0..3] after relaxing its edges |
|---|---|---|
| start | | 0, inf, inf, inf |
| 0 | 0 | 0, 5, 2, inf |
| 1 | 5 | 0, 5, 1, 8 |
| 2 | 1 | 0, 5, 1, 7 |
| 3 | 7 | no edges |

When you process a node, every edge into it was already relaxed, because its start comes earlier in the order. So its value is final. This argument never uses the sign of a weight. [Dijkstra](08-dijkstra.md) does need non-negative weights. Here a Dijkstra that finalizes each node once would finalize node 2 with distance 2, before it finds the cheaper way through node 1.

The same loop finds **longest** paths (use `max`, with `LLONG_MIN` for unreachable) and **counts** paths (`ways[v] += ways[u]`, starting with 1 at the source). Counts can overflow, so problems often ask for them modulo a number. In a general graph, the longest path that repeats no node is NP-hard: no polynomial-time algorithm is known.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// graph[u] holds {v, weight}. The graph must be a DAG. LLONG_MAX means unreachable.
vector<long long> shortestInDag(const vector<vector<pair<int, int>>>& graph, int source) {
    int n = graph.size();
    vector<int> inDegree(n, 0), order;
    for (const auto& edges : graph)
        for (auto [v, w] : edges) inDegree[v]++;
    for (int u = 0; u < n; u++)
        if (inDegree[u] == 0) order.push_back(u);
    for (int head = 0; head < (int)order.size(); head++)  // the output vector is also the queue
        for (auto [v, w] : graph[order[head]])
            if (--inDegree[v] == 0) order.push_back(v);

    vector<long long> dist(n, LLONG_MAX);
    dist[source] = 0;
    for (int u : order) {
        if (dist[u] == LLONG_MAX) continue;  // adding a weight to "unreachable" would overflow
        for (auto [v, w] : graph[u]) dist[v] = min(dist[v], dist[u] + w);
    }
    return dist;
}

int main() {
    vector<vector<pair<int, int>>> graph = {{{1, 5}, {2, 2}}, {{2, -4}, {3, 3}}, {{3, 6}}, {}};
    assert((shortestInDag(graph, 0) == vector<long long>{0, 5, 1, 7}));
    auto fromTwo = shortestInDag(graph, 2);  // edges cannot be walked backwards
    assert(fromTwo[0] == LLONG_MAX && fromTwo[1] == LLONG_MAX && fromTwo[3] == 6);
    cout << "All tests passed\n";
}
```

O(V + E) time and O(V) extra space.

## 8. Critical path and slack

Now each task has a **duration**, any number of tasks may run at the same time, and a task starts only after all its prerequisites finish. The graph has weights on the **nodes**.

```text
A (3) ---> C (4) ---> E (2)
          ^          ^
B (2) ----+          |
  \                  |
   +-----> D (3) ----+
```

**Forward pass,** in topological order: `earliestStart = max(earliestFinish of prerequisites)`, or 0 with none. `earliestFinish = earliestStart + duration`. The project takes as long as the largest earliest finish.

**Backward pass,** in reverse order: `latestFinish = min(latestStart of the tasks that wait for it)`, or the project length with none. `latestStart = latestFinish - duration`.

**Slack** is `latestStart - earliestStart`: how long this task can be delayed without delaying the project.

| Task | Duration | Earliest start, finish | Latest start, finish | Slack |
|---|---|---|---|---|
| A | 3 | 0, 3 | 0, 3 | 0 |
| B | 2 | 0, 2 | 1, 3 | 1 |
| C | 4 | 3, 7 | 3, 7 | 0 |
| D | 3 | 2, 5 | 4, 7 | 2 |
| E | 2 | 7, 9 | 7, 9 | 0 |

The **critical path** is the longest path measured by node durations: here `A, C, E`, with 3 + 4 + 2 = 9. Its tasks have slack 0. A delay on any of them delays the whole project.

Slack is shared along a chain. If B starts 1 late, D starts at 3, and D's slack drops from 2 to 1.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Schedule {
    long long length = 0;
    vector<long long> earliestStart, slack;
};

// after[u] lists the tasks that wait for u. Every v in it must be larger than u, so
// 0, 1, 2, ... is a topological order. Otherwise, sort first with Kahn.
Schedule analyze(const vector<long long>& duration, const vector<vector<int>>& after) {
    int n = duration.size();
    Schedule result;
    result.earliestStart.assign(n, 0);
    for (int u = 0; u < n; u++) {
        long long finish = result.earliestStart[u] + duration[u];
        result.length = max(result.length, finish);
        for (int v : after[u]) result.earliestStart[v] = max(result.earliestStart[v], finish);
    }

    vector<long long> latestStart(n, 0);
    result.slack.assign(n, 0);
    for (int u = n - 1; u >= 0; u--) {  // all successors are already known
        long long latestFinish = result.length;
        for (int v : after[u]) latestFinish = min(latestFinish, latestStart[v]);
        latestStart[u] = latestFinish - duration[u];
        result.slack[u] = latestStart[u] - result.earliestStart[u];
    }
    return result;
}

int main() {
    // A=0, B=1, C=2, D=3, E=4
    Schedule s = analyze({3, 2, 4, 3, 2}, {{2}, {2, 3}, {4}, {4}, {}});
    assert(s.length == 9);
    assert((s.earliestStart == vector<long long>{0, 0, 3, 2, 7}));
    assert((s.slack == vector<long long>{0, 1, 0, 2, 0}));
    Schedule apart = analyze({5, 1}, {{}, {}});  // two unrelated tasks
    assert(apart.length == 5 && (apart.slack == vector<long long>{0, 4}));
    cout << "All tests passed\n";
}
```

O(V + E) time and O(V) extra space.

## 9. Listing all topological orders

Sometimes you need **every** valid order. Use [backtracking](../06-recursion-backtracking-greedy/02-backtracking-subsets.md): try each ready node as the next one, recurse, then undo. For edges `0 -> 2`, `1 -> 2` and `1 -> 3` the orders are `0123`, `0132`, `1023`, `1032` and `1302`.

This only works for very small graphs, because n unrelated nodes have n! orders.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<vector<int>> allOrders(const vector<vector<int>>& after) {
    int n = after.size();
    vector<int> inDegree(n, 0), order;
    for (const auto& list : after)
        for (int v : list) inDegree[v]++;
    vector<bool> used(n, false);
    vector<vector<int>> results;
    function<void()> extend = [&]() {
        if ((int)order.size() == n) results.push_back(order);
        for (int u = 0; u < n; u++) {
            if (used[u] || inDegree[u] != 0) continue;  // not ready
            used[u] = true;
            order.push_back(u);
            for (int v : after[u]) inDegree[v]--;
            extend();
            for (int v : after[u]) inDegree[v]++;  // undo
            order.pop_back();
            used[u] = false;
        }
    };
    extend();
    return results;
}

int main() {
    vector<vector<int>> expected = {{0, 1, 2, 3}, {0, 1, 3, 2}, {1, 0, 2, 3}, {1, 0, 3, 2}, {1, 3, 0, 2}};
    assert(allOrders({{2}, {2, 3}, {}, {}}) == expected);
    assert(allOrders({{1}, {0}}).empty());                            // a cycle
    assert(allOrders({{1}, {2, 5}, {}, {2}, {5}, {}}).size() == 30);  // getting dressed
    cout << "All tests passed\n";
}
```

In a DAG there are no dead ends. For K orders the time is O(K * (V^2 + E)): each order is built by about V calls that each scan V nodes. Extra space is O(V), not counting the graph and the output.

## 10. Solved problems

### P1. Course Schedule ([LeetCode 207](https://leetcode.com/problems/course-schedule/), Medium)

**Problem:** There are `numCourses` courses, numbered from 0. A pair `[a, b]` means you must take course `b` before course `a`. Can you finish all courses?

**Example:** 2 courses with `[[1,0]]` gives `true`. With `[[1,0],[0,1]]` it gives `false`, because each course waits for the other.

**Pattern:** Topological sort

**How to recognize it:** "Prerequisites" are directed edges. "Can you finish all" asks whether a topological order exists, so it asks whether there is no cycle.

**Brute force:** Repeatedly scan for a course that can be taken now. O(V * (V + E)).

**Key idea:** Run Kahn's algorithm with the edge `b -> a`. Count the courses that come out. You can finish exactly when the count is `numCourses`.

**Dry run:** 4 courses, edges `0 -> 1`, `1 -> 2`, `2 -> 3`, `3 -> 1`.

| Step | Queue | In-degree of 0, 1, 2, 3 | Taken |
|---|---|---|---|
| start | 0 | 0, 2, 1, 1 | 0 |
| pop 0 | empty | 0, 1, 1, 1 | 1 |

The queue is empty with 1 of 4 taken. Courses 1, 2 and 3 wait for each other.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool canFinish(int numCourses, vector<vector<int>>& prerequisites) {
        vector<vector<int>> after(numCourses);
        vector<int> inDegree(numCourses, 0);
        for (const auto& p : prerequisites) {
            after[p[1]].push_back(p[0]);  // p[1] comes first
            inDegree[p[0]]++;
        }
        queue<int> ready;
        for (int course = 0; course < numCourses; course++)
            if (inDegree[course] == 0) ready.push(course);
        int taken = 0;
        while (!ready.empty()) {
            int course = ready.front();
            ready.pop();
            taken++;
            for (int next : after[course])
                if (--inDegree[next] == 0) ready.push(next);
        }
        return taken == numCourses;
    }
};

bool run(int n, vector<vector<int>> pairs) { return Solution().canFinish(n, pairs); }

int main() {
    assert(run(2, {{1, 0}}));
    assert(!run(2, {{1, 0}, {0, 1}}));
    assert(!run(4, {{1, 0}, {2, 1}, {3, 2}, {1, 3}}));  // the dry run
    assert(run(3, {}));
    assert(run(4, {{1, 0}, {2, 0}, {3, 1}, {3, 2}}));   // two paths to 3 are not a cycle
    cout << "All tests passed\n";
}
```

**Complexity:** O(V + E) time, because each course and each pair is handled a constant number of times. O(V + E) space for the graph, the counts and the queue.

### P2. Course Schedule II ([LeetCode 210](https://leetcode.com/problems/course-schedule-ii/), Medium)

**Problem:** The same input as P1. Return any order in which you can take all courses, or an empty list if there is none.

**Example:** 4 courses with `[[1,0],[2,0],[3,1],[3,2]]` can give `[0,1,2,3]` or `[0,2,1,3]`.

**Pattern:** Topological sort

**How to recognize it:** "Return an order" with prerequisites is the definition of topological sort.

**Key idea:** Kahn works: return its order if the size is `numCourses`. Here is the DFS method, so that you have both. A course finishes after everything that depends on it, so reverse the finish list.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    // state: 0 new, 1 active (on the current path), 2 done
    bool visit(int u, const vector<vector<int>>& after, vector<int>& state, vector<int>& finished) {
        state[u] = 1;
        for (int v : after[u]) {
            if (state[v] == 1) return false;  // an edge back into the current path: cycle
            if (state[v] == 0 && !visit(v, after, state, finished)) return false;
        }
        state[u] = 2;
        finished.push_back(u);  // everything that must follow u is already in the list
        return true;
    }

public:
    vector<int> findOrder(int numCourses, vector<vector<int>>& prerequisites) {
        vector<vector<int>> after(numCourses);
        for (const auto& p : prerequisites) after[p[1]].push_back(p[0]);
        vector<int> state(numCourses, 0), finished;
        for (int u = 0; u < numCourses; u++)
            if (state[u] == 0 && !visit(u, after, state, finished)) return {};
        reverse(finished.begin(), finished.end());
        return finished;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> diamond = {{1, 0}, {2, 0}, {3, 1}, {3, 2}};
    assert((solution.findOrder(4, diamond) == vector<int>{0, 2, 1, 3}));  // finish order: 3, 1, 2, 0
    vector<vector<int>> loop = {{1, 0}, {0, 1}};
    assert(solution.findOrder(2, loop).empty());
    vector<vector<int>> late = {{0, 1}, {1, 2}};  // the first node DFS starts from must come last
    assert((solution.findOrder(3, late) == vector<int>{2, 1, 0}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(V + E) time, because each course is visited once and each edge is examined once. O(V + E) space, including a recursion stack of up to V calls.

**Follow-up:** "Is `a` a prerequisite of `b`, for many pairs?" (LeetCode 1462.) Collect each node's ancestors in topological order.

### P3. Parallel Courses ([LeetCode 1136](https://leetcode.com/problems/parallel-courses/), Medium, Premium)

**Problem:** Courses are numbered 1 to `n`, and `[prev, next]` means `prev` comes first. In one semester you may take any number of courses whose prerequisites were finished in earlier semesters. Return the fewest semesters, or -1 if you cannot finish.

**Example:** `n = 3`, `[[1,3],[2,3]]` gives `2`: courses 1 and 2, then course 3.

**Pattern:** Topological sort

**How to recognize it:** "Minimum number of semesters" with unlimited courses per semester means layers.

**Key idea:** Process the queue one level at a time. Each level is one semester.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minimumSemesters(int n, vector<vector<int>>& relations) {
        vector<vector<int>> after(n + 1);
        vector<int> inDegree(n + 1, 0);
        for (const auto& r : relations) {
            after[r[0]].push_back(r[1]);
            inDegree[r[1]]++;
        }
        queue<int> ready;
        for (int course = 1; course <= n; course++)
            if (inDegree[course] == 0) ready.push(course);
        int semesters = 0, taken = 0;
        while (!ready.empty()) {
            semesters++;
            // fix the size now: new pushes belong to the next semester
            for (int left = ready.size(); left > 0; left--) {
                int course = ready.front();
                ready.pop();
                taken++;
                for (int next : after[course])
                    if (--inDegree[next] == 0) ready.push(next);
            }
        }
        return taken == n ? semesters : -1;
    }
};

int run(int n, vector<vector<int>> pairs) { return Solution().minimumSemesters(n, pairs); }

int main() {
    assert(run(3, {{1, 3}, {2, 3}}) == 2);
    assert(run(4, {{1, 2}, {2, 3}, {4, 3}}) == 3);
    assert(run(3, {{1, 2}, {2, 3}, {3, 1}}) == -1);
    assert(run(3, {{1, 2}, {2, 3}, {1, 3}}) == 3);  // the longest chain counts, not the shortcut
    assert(run(1, {}) == 1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(V + E) time and space, the same as Kahn.

**Follow-up:** "At most k courses per semester?" (LeetCode 1494.) The choice of courses now matters. With its small n, use [bitmask DP](../09-dynamic-programming/12-bitmask-dp.md).

### P4. Find All Possible Recipes from Given Supplies ([LeetCode 2115](https://leetcode.com/problems/find-all-possible-recipes-from-given-supplies/), Medium)

**Problem:** Each recipe has a name and a list of ingredients, and a recipe can be an ingredient of another. You have an unlimited amount of every item in `supplies`. Recipe names and supplies are all different. Return all recipes you can make, in any order.

**Example:** `bread` needs `yeast, flour`. `sandwich` needs `bread, meat`. With supplies `yeast, flour, meat` you can make both.

**Pattern:** Topological sort

**How to recognize it:** "You can make X when you have all its ingredients" is "ready when the in-degree reaches 0". Recipes that need each other form a cycle and can never be made.

**Brute force:** Repeat full passes over all recipes until nothing new appears. That can take one pass per recipe: O(n * L) on average for n recipes and L ingredient entries.

**Key idea:** The nodes are names. The edge is `ingredient -> recipe`. Count **all** ingredients of a recipe. Start the queue with the supplies, not with the nodes of in-degree 0, because an ingredient that nobody supplies must stay unavailable.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<string> findAllRecipes(vector<string>& recipes, vector<vector<string>>& ingredients,
                                  vector<string>& supplies) {
        unordered_map<string, vector<int>> neededBy;  // item -> recipes that use it
        vector<int> missing(recipes.size());
        for (int i = 0; i < (int)recipes.size(); i++) {
            missing[i] = ingredients[i].size();
            for (const string& item : ingredients[i]) neededBy[item].push_back(i);
        }
        queue<string> available;
        for (const string& item : supplies) available.push(item);
        vector<string> made;
        while (!available.empty()) {
            string item = available.front();
            available.pop();
            for (int i : neededBy[item]) {
                if (--missing[i] == 0) {
                    made.push_back(recipes[i]);
                    available.push(recipes[i]);  // a finished recipe is a new ingredient
                }
            }
        }
        return made;
    }
};

vector<string> run(vector<string> recipes, vector<vector<string>> ingredients, vector<string> supplies) {
    vector<string> made = Solution().findAllRecipes(recipes, ingredients, supplies);
    sort(made.begin(), made.end());
    return made;
}

int main() {
    assert((run({"bread", "sandwich"}, {{"yeast", "flour"}, {"bread", "meat"}},
                {"yeast", "flour", "meat"}) == vector<string>{"bread", "sandwich"}));
    assert(run({"a", "b"}, {{"b", "x"}, {"a", "x"}}, {"x"}).empty());  // a and b need each other
    assert((run({"soup", "stew"}, {{"water"}, {"soup", "beef"}}, {"water"}) == vector<string>{"soup"}));
    cout << "All tests passed\n";
}
```

**Complexity:** let T be the number of supplies plus ingredient entries. Names have at most 10 letters, so the time is O(T) on average (hashing), and the space is O(T).

### P5. Minimum Height Trees ([LeetCode 310](https://leetcode.com/problems/minimum-height-trees/), Medium)

**Problem:** You get an undirected tree with nodes 0 to `n - 1`. The height of a root is the number of edges to the farthest node. Return all roots that give the smallest height.

**Example:** `n = 6`, edges `[[3,0],[3,1],[3,2],[3,4],[5,4]]` gives `[3,4]`. Both have height 2.

**Pattern:** Topological sort

**How to recognize it:** The roots with the **smallest height** are in the **middle** of the tree. "Middle" suggests peeling from the outside, which is Kahn's loop with degree 1 in place of in-degree 0.

**Brute force:** Run a BFS from every node: O(n^2).

**Key idea:** While more than 2 nodes remain, remove all current leaves (nodes of **degree** 1: just one edge) at once. The 1 or 2 nodes left are the answer. Why: in a tree with more than 2 nodes, a leaf is never best, because its neighbor is 1 closer to every other node. The farthest node from a non-leaf is always a leaf. So removing all leaves lowers the height of **every** remaining root by exactly 1, and the best roots stay the best.

**Dry run:** on the example, round 1 removes the leaves 0, 1, 2 and 5. The degree of node 3 drops from 4 to 1, and of node 4 from 2 to 1. Only 2 nodes remain, 3 and 4.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> findMinHeightTrees(int n, vector<vector<int>>& edges) {
        if (n == 1) return {0};  // a single node has degree 0, so it is never a "leaf" below
        vector<vector<int>> neighbors(n);
        for (const auto& e : edges) {
            neighbors[e[0]].push_back(e[1]);
            neighbors[e[1]].push_back(e[0]);
        }
        vector<int> degree(n), leaves;
        for (int u = 0; u < n; u++) {
            degree[u] = neighbors[u].size();
            if (degree[u] == 1) leaves.push_back(u);
        }
        int remaining = n;
        while (remaining > 2) {
            remaining -= leaves.size();
            vector<int> nextLeaves;
            for (int leaf : leaves)
                for (int v : neighbors[leaf])
                    if (--degree[v] == 1) nextLeaves.push_back(v);
            leaves = nextLeaves;
        }
        return leaves;
    }
};

vector<int> run(int n, vector<vector<int>> edges) {
    vector<int> roots = Solution().findMinHeightTrees(n, edges);
    sort(roots.begin(), roots.end());
    return roots;
}

int main() {
    assert((run(6, {{3, 0}, {3, 1}, {3, 2}, {3, 4}, {5, 4}}) == vector<int>{3, 4}));
    assert((run(1, {}) == vector<int>{0}));
    assert((run(2, {{0, 1}}) == vector<int>{0, 1}));
    assert((run(5, {{0, 1}, {1, 2}, {2, 3}, {3, 4}}) == vector<int>{2}));  // middle of a path
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each node is removed at most once and the tree has n - 1 edges. O(n) space.

### P6. Sequence Reconstruction ([LeetCode 444](https://leetcode.com/problems/sequence-reconstruction/), Medium, Premium)

**Problem:** `nums` is a permutation of 1 to n. Each list in `sequences` is a subsequence of `nums` (its items in the same order, possibly with some skipped). Is `nums` the only shortest sequence that contains all of them as subsequences?

**Example:** `nums = [1,2,3]` with `[[1,2],[1,3]]` gives `false`, because `[1,3,2]` also works. Adding `[2,3]` gives `true`.

**Pattern:** Topological sort

**How to recognize it:** "The **only** sequence that fits" asks whether the topological order is unique.

**Key idea:** Add an edge between neighbors in each sequence. That is enough, because the other pairs follow from a chain of neighbors. Run Kahn. At each step exactly one node must be ready, and it must match `nums`. A number that appears in no sequence becomes an extra ready node (for n of 2 or more), so the answer is `false`.

**Dry run:** on `[[1,2],[1,3]]`. First only 1 is ready. After popping 1, both 2 and 3 are ready. Two choices, so `false`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool sequenceReconstruction(vector<int>& nums, vector<vector<int>>& sequences) {
        int n = nums.size();
        vector<vector<int>> after(n + 1);
        vector<int> inDegree(n + 1, 0);
        for (const auto& seq : sequences)
            for (int i = 1; i < (int)seq.size(); i++) {
                after[seq[i - 1]].push_back(seq[i]);
                inDegree[seq[i]]++;  // a repeated edge is counted and later removed twice
            }
        queue<int> ready;
        for (int v = 1; v <= n; v++)
            if (inDegree[v] == 0) ready.push(v);
        int index = 0;
        while (!ready.empty()) {
            if (ready.size() > 1) return false;
            int u = ready.front();
            ready.pop();
            if (u != nums[index++]) return false;
            for (int v : after[u])
                if (--inDegree[v] == 0) ready.push(v);
        }
        return index == n;
    }
};

bool run(vector<int> nums, vector<vector<int>> sequences) {
    return Solution().sequenceReconstruction(nums, sequences);
}

int main() {
    assert(!run({1, 2, 3}, {{1, 2}, {1, 3}}));
    assert(run({1, 2, 3}, {{1, 2}, {1, 3}, {2, 3}}));
    assert(!run({1, 2, 3}, {{1, 2}}));          // 3 is never mentioned
    assert(run({1}, {{1}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + L) time and space, where L is the total length of all sequences.

**Follow-up:** "Without a queue?" Check that every pair `nums[i], nums[i+1]` is adjacent in some sequence. If one is not, you may swap the two. If all are, they force the whole order.

### P7. Alien Dictionary ([LeetCode 269](https://leetcode.com/problems/alien-dictionary/), Hard, Premium)

**Problem:** `words` is claimed to be sorted by the alphabet of an unknown language that uses lowercase English letters. Return the letters that appear in `words`, in a possible alphabet order, or `""` if the claim is impossible.

**Example:** `["wrt","wrf","er","ett","rftt"]` gives `"wertf"`.

**Pattern:** Topological sort

**How to recognize it:** You must recover an **order** from pieces of evidence. The edges are hidden in the sorted list.

**Brute force:** Try all 26! alphabets.

**Key idea:** Compare only **neighbor** words: if every neighbor pair is in order, the whole list is. In a pair, the first position where they differ gives one edge. Later letters say nothing. If there is no differing position, the shorter word must come first. So `"abc"` before `"ab"` is invalid.

**Dry run:**

| Neighbor words | First difference | Edge |
|---|---|---|
| wrt, wrf | t and f | t -> f |
| wrf, er | w and e | w -> e |
| er, ett | r and t | r -> t |
| ett, rftt | e and r | e -> r |

The edges form one chain `w -> e -> r -> t -> f`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    string alienOrder(vector<string>& words) {
        vector<vector<int>> after(26);
        vector<int> inDegree(26, 0);
        vector<bool> present(26, false);
        for (const string& word : words)
            for (char c : word) present[c - 'a'] = true;  // letters with no rule count too
        for (int i = 0; i + 1 < (int)words.size(); i++) {
            const string &a = words[i], &b = words[i + 1];
            int j = 0, shorter = min(a.size(), b.size());
            while (j < shorter && a[j] == b[j]) j++;
            if (j == shorter) {
                if (a.size() > b.size()) return "";  // a word cannot come after a longer word that starts with it
                continue;
            }
            after[a[j] - 'a'].push_back(b[j] - 'a');
            inDegree[b[j] - 'a']++;
        }
        queue<int> ready;
        for (int c = 0; c < 26; c++)
            if (present[c] && inDegree[c] == 0) ready.push(c);
        string order;
        while (!ready.empty()) {
            int c = ready.front();
            ready.pop();
            order += char('a' + c);
            for (int d : after[c])
                if (--inDegree[d] == 0) ready.push(d);
        }
        return (int)order.size() == count(present.begin(), present.end(), true) ? order : "";
    }
};

string run(vector<string> words) { return Solution().alienOrder(words); }

int main() {
    assert(run({"wrt", "wrf", "er", "ett", "rftt"}) == "wertf");
    assert(run({"z", "x", "z"}) == "");  // z -> x -> z
    assert(run({"abc", "ab"}) == "");    // bad prefix
    string free = run({"ab", "abc"});    // no rules at all: any order of the 3 letters
    sort(free.begin(), free.end());
    assert(free == "abc");
    cout << "All tests passed\n";
}
```

**Complexity:** let C be the total number of characters. O(C) time, plus a constant for 26 letters. The extra space is one edge per neighbor pair plus 26-slot tables.

### P8. Parallel Courses III ([LeetCode 2050](https://leetcode.com/problems/parallel-courses-iii/), Hard)

**Problem:** Courses are numbered 1 to `n`, `[prev, next]` means `prev` first, and `time[i]` is the number of months for course `i + 1`. Any number of courses may run at once. The graph has no cycle. Return the fewest months needed to finish all.

**Example:** `n = 5`, relations `[[1,5],[2,5],[3,5],[3,4],[4,5]]`, `time = [1,2,3,4,5]` gives `12`.

**Pattern:** DP on a DAG

**How to recognize it:** Tasks have **durations**, run in parallel, and have prerequisites. That is the critical path. Counting semesters is not enough, because courses take different times.

**Brute force:** Try every path. Their number can grow exponentially.

**Key idea:** `start[course]` is the largest finish among its prerequisites, and `finish = start + time`. In topological order, every prerequisite is done first.

**Dry run:** on the example, `finish` of courses 1 to 5 is 1, 2, 3, 7, 12. Course 4 starts at 3. Course 5 starts at max(1, 2, 3, 7) = 7.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minimumTime(int n, vector<vector<int>>& relations, vector<int>& time) {
        vector<vector<int>> after(n);
        vector<int> inDegree(n, 0), start(n, 0);
        for (const auto& r : relations) {
            after[r[0] - 1].push_back(r[1] - 1);
            inDegree[r[1] - 1]++;
        }
        queue<int> ready;
        for (int u = 0; u < n; u++)
            if (inDegree[u] == 0) ready.push(u);
        int total = 0;  // at most 50,000 * 10,000 = 500 million, so int is enough
        while (!ready.empty()) {
            int u = ready.front();
            ready.pop();
            int finish = start[u] + time[u];
            total = max(total, finish);
            for (int v : after[u]) {
                start[v] = max(start[v], finish);  // v waits for its slowest prerequisite
                if (--inDegree[v] == 0) ready.push(v);
            }
        }
        return total;
    }
};

int run(int n, vector<vector<int>> relations, vector<int> time) {
    return Solution().minimumTime(n, relations, time);
}

int main() {
    assert(run(3, {{1, 3}, {2, 3}}, {3, 2, 5}) == 8);
    assert(run(5, {{1, 5}, {2, 5}, {3, 5}, {3, 4}, {4, 5}}, {1, 2, 3, 4, 5}) == 12);
    assert(run(2, {}, {4, 9}) == 9);                                    // independent courses
    assert(run(4, {{1, 4}, {2, 3}, {3, 4}}, {10, 1, 1, 1}) == 11);      // short but slow path wins
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + E) time and space, where E is the number of relations.

**Follow-up:** "Which courses form the longest path?" Remember who set each start, and walk back from the largest finish.

### P9. Longest Increasing Path in a Matrix ([LeetCode 329](https://leetcode.com/problems/longest-increasing-path-in-a-matrix/), Hard)

**Problem:** Find the length of the longest path in a grid that moves up, down, left or right, with strictly increasing values.

**Example:** `[[9,9,4],[6,6,8],[2,1,1]]` gives `4`, from the path `1, 2, 6, 9`.

**Pattern:** DP on a DAG

**How to recognize it:** "Strictly increasing" means you can never return to a cell. So the arrows from smaller to larger neighbors form a DAG, and you want its longest path.

**Brute force:** DFS from every cell without saving results: exponential time.

**Key idea:** `best[cell] = 1 + max(best[larger neighbor])`, or 1 if there is none. A DFS with memoization (saving each result) computes the neighbors first, so it follows a reverse topological order without building one. No visited marks are needed, because there is no cycle.

**Dry run:** the `best` values for the example.

```text
values     best
9 9 4      1 1 2
6 6 8      2 2 1
2 1 1      3 4 2
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    int longestFrom(const vector<vector<int>>& matrix, vector<vector<int>>& best, int r, int c) {
        if (best[r][c] != 0) return best[r][c];  // 0 means not computed yet
        int length = 1;
        const int dr[] = {1, -1, 0, 0}, dc[] = {0, 0, 1, -1};
        for (int d = 0; d < 4; d++) {
            int nr = r + dr[d], nc = c + dc[d];
            if (nr < 0 || nc < 0 || nr >= (int)matrix.size() || nc >= (int)matrix[0].size()) continue;
            if (matrix[nr][nc] <= matrix[r][c]) continue;  // not an edge
            length = max(length, 1 + longestFrom(matrix, best, nr, nc));
        }
        return best[r][c] = length;
    }

public:
    int longestIncreasingPath(vector<vector<int>>& matrix) {
        int rows = matrix.size(), cols = matrix[0].size(), answer = 0;
        vector<vector<int>> best(rows, vector<int>(cols, 0));
        for (int r = 0; r < rows; r++)
            for (int c = 0; c < cols; c++) answer = max(answer, longestFrom(matrix, best, r, c));
        return answer;
    }
};

int run(vector<vector<int>> matrix) { return Solution().longestIncreasingPath(matrix); }

int main() {
    assert(run({{9, 9, 4}, {6, 6, 8}, {2, 1, 1}}) == 4);
    assert(run({{5}}) == 1);
    assert(run({{7, 7}, {7, 7}}) == 1);                     // equal values give no edge
    assert(run({{1, 2, 3}, {6, 5, 4}, {7, 8, 9}}) == 9);    // a snake through every cell
    cout << "All tests passed\n";
}
```

**Complexity:** O(R * C) time for R rows and C columns, because each cell is computed once and looks at 4 neighbors. O(R * C) space for the table and the recursion stack.

**Follow-up:** "No recursion?" The in-degree of a cell is its number of smaller neighbors. Run Kahn and count the levels.

### P10. Build a Matrix With Conditions ([LeetCode 2392](https://leetcode.com/problems/build-a-matrix-with-conditions/), Hard)

**Problem:** Place each number 1 to `k` once in a `k x k` matrix, with 0 elsewhere. `[a, b]` in `rowConditions` means `a` is in a row above `b`. In `colConditions` it means `a` is in a column left of `b`. Return such a matrix, or an empty one.

**Example:** `k = 3`, rows `[[1,2],[3,2]]`, columns `[[2,1],[3,2]]` allows `[[0,0,1],[3,0,0],[0,2,0]]`.

**Pattern:** Topological sort

**How to recognize it:** "Above" and "left of" are ordering rules. Rows only care about row rules, and columns only about column rules.

**Key idea:** Sort twice. Give the i-th number of the row order row i, and the j-th number of the column order column j. Each number gets its own row and column, so all rules hold and no cell is shared. A cycle in either graph makes the task impossible.

**Dry run:** the row order is `1, 3, 2` and the column order is `3, 2, 1`. So number 1 goes to row 0, column 2.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    // Order of the numbers 1..k. Shorter than k if there is a cycle.
    vector<int> sortNumbers(int k, const vector<vector<int>>& conditions) {
        vector<vector<int>> after(k + 1);
        vector<int> inDegree(k + 1, 0), order;
        for (const auto& c : conditions) {
            after[c[0]].push_back(c[1]);
            inDegree[c[1]]++;
        }
        for (int v = 1; v <= k; v++)
            if (inDegree[v] == 0) order.push_back(v);
        for (int head = 0; head < (int)order.size(); head++)
            for (int v : after[order[head]])
                if (--inDegree[v] == 0) order.push_back(v);
        return order;
    }

public:
    vector<vector<int>> buildMatrix(int k, vector<vector<int>>& rowConditions,
                                    vector<vector<int>>& colConditions) {
        vector<int> rowOrder = sortNumbers(k, rowConditions), colOrder = sortNumbers(k, colConditions);
        if ((int)rowOrder.size() < k || (int)colOrder.size() < k) return {};
        vector<int> column(k + 1);
        for (int j = 0; j < k; j++) column[colOrder[j]] = j;
        vector<vector<int>> matrix(k, vector<int>(k, 0));
        for (int i = 0; i < k; i++) matrix[i][column[rowOrder[i]]] = rowOrder[i];
        return matrix;
    }
};

vector<vector<int>> run(int k, vector<vector<int>> rows, vector<vector<int>> cols) {
    return Solution().buildMatrix(k, rows, cols);
}

int main() {
    assert((run(3, {{1, 2}, {3, 2}}, {{2, 1}, {3, 2}}) ==
            vector<vector<int>>{{0, 0, 1}, {3, 0, 0}, {0, 2, 0}}));
    assert(run(3, {{1, 2}, {2, 3}, {3, 1}, {2, 3}}, {{2, 1}}).empty());  // row cycle
    assert(run(2, {{1, 2}}, {{1, 2}, {2, 1}}).empty());                  // column cycle only
    assert((run(2, {{2, 1}, {2, 1}}, {{1, 2}}) == vector<vector<int>>{{0, 2}, {1, 0}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(k^2 + n + m) time, for n row rules and m column rules. The k^2 is the output matrix. O(k^2 + n + m) space.

### P11. Sort Items by Groups Respecting Dependencies ([LeetCode 1203](https://leetcode.com/problems/sort-items-by-groups-respecting-dependencies/), Hard)

**Problem:** There are `n` items. `group[i]` is the group of item `i` (0 to `m - 1`), or -1 for no group. `beforeItems[i]` lists the items that must come before `i`. Return an order that obeys this and keeps each group next to each other, or an empty list.

**Example:** `group = [0,0,1,1,-1]`, `beforeItems = [[2],[],[],[4],[]]` allows `[4,2,3,1,0]`.

**Pattern:** Topological sort

**How to recognize it:** Ordering rules plus "members of a group stay together" means two levels of ordering: the groups among themselves, and the items inside each group.

**Key idea:** Give every item without a group its own new group. Build two graphs: one on items, and one on groups with an edge for each rule that crosses two groups. Sort both. Then deal the items, in item order, into one bucket per group, and print the buckets in group order. If a valid answer exists, both graphs are acyclic, because the answer itself orders them. If both are acyclic, the construction obeys every rule.

**Dry run:** item 4 gets new group 2. The item edges are `2 -> 0` and `4 -> 3`, so the group edges are `1 -> 0` and `2 -> 1`. The item order is `1, 2, 4, 0, 3`. The group order is `2, 1, 0`. The buckets are group 0: `1, 0`, group 1: `2, 3`, group 2: `4`. In group order that reads `4, 2, 3, 1, 0`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    vector<int> topoSort(const vector<vector<int>>& after, vector<int> inDegree) {
        vector<int> order;
        for (int u = 0; u < (int)after.size(); u++)
            if (inDegree[u] == 0) order.push_back(u);
        for (int head = 0; head < (int)order.size(); head++)
            for (int v : after[order[head]])
                if (--inDegree[v] == 0) order.push_back(v);
        return order;
    }

public:
    vector<int> sortItems(int n, int m, vector<int>& group, vector<vector<int>>& beforeItems) {
        vector<int> owner = group;
        int groups = m;
        for (int& g : owner)
            if (g == -1) g = groups++;  // a lone item must not be glued to other lone items
        vector<vector<int>> itemAfter(n), groupAfter(groups);
        vector<int> itemIn(n, 0), groupIn(groups, 0);
        for (int i = 0; i < n; i++)
            for (int b : beforeItems[i]) {
                itemAfter[b].push_back(i);
                itemIn[i]++;
                if (owner[b] != owner[i]) {  // a rule inside a group is not a group edge
                    groupAfter[owner[b]].push_back(owner[i]);
                    groupIn[owner[i]]++;
                }
            }
        vector<int> items = topoSort(itemAfter, itemIn), groupOrder = topoSort(groupAfter, groupIn);
        if ((int)items.size() < n || (int)groupOrder.size() < groups) return {};
        vector<vector<int>> bucket(groups);
        for (int item : items) bucket[owner[item]].push_back(item);
        vector<int> answer;
        for (int g : groupOrder) answer.insert(answer.end(), bucket[g].begin(), bucket[g].end());
        return answer;
    }
};

int main() {
    Solution solution;
    vector<int> group = {0, 0, 1, 1, -1};
    vector<vector<int>> before = {{2}, {}, {}, {4}, {}};
    assert((solution.sortItems(5, 2, group, before) == vector<int>{4, 2, 3, 1, 0}));
    // Items allow 0, 1, 2, but group 0 = {0, 2} would have to be both before and after item 1.
    vector<int> split = {0, 1, 0};
    vector<vector<int>> chain = {{}, {0}, {1}};
    assert(solution.sortItems(3, 2, split, chain).empty());
    vector<int> lone = {-1};
    vector<vector<int>> nothing = {{}};
    assert((solution.sortItems(1, 1, lone, nothing) == vector<int>{0}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + m + E) time and space, where E is the total number of entries in `beforeItems`. There are at most m + n groups.

## Common pitfalls

1. **Reversed edges.** In LeetCode 207, `[a, b]` means `b -> a`. A yes or no cycle test hides the mistake, but the returned order comes out backwards.
2. **DFS with only `visited`.** Meeting a visited node is not a cycle: two paths may reach the same node. Only an **active** node means a cycle.
3. **Not checking the count.** On a cycle, Kahn returns a partial order. Compare its size with V.
4. **Missing nodes.** Create a node for every item, even one that no rule mentions.
5. **Repeated edges counted unevenly.** If you store the edges in a set but raise the in-degree for every pair, the count never returns to 0. Raise it only when the insert is new.
6. **Layers without fixing the size.** A loop that rereads `ready.size()` also eats the next round. Read the size once per round.

## Practice list

- [ ] [Minimum Number of Vertices to Reach All Nodes](https://leetcode.com/problems/minimum-number-of-vertices-to-reach-all-nodes/) (LeetCode 1557, Medium): the nodes with in-degree 0.
- [ ] [All Paths From Source to Target](https://leetcode.com/problems/all-paths-from-source-to-target/) (LeetCode 797, Medium): backtracking, no visited marks.
- [ ] [Loud and Rich](https://leetcode.com/problems/loud-and-rich/) (LeetCode 851, Medium): pass the best value from richer to poorer.
- [ ] [All Ancestors of a Node in a Directed Acyclic Graph](https://leetcode.com/problems/all-ancestors-of-a-node-in-a-directed-acyclic-graph/) (LeetCode 2192, Medium): merge ancestor sets, or search from every node.
- [ ] [Largest Color Value in a Directed Graph](https://leetcode.com/problems/largest-color-value-in-a-directed-graph/) (LeetCode 1857, Hard): DP with one count per node and color.
- [ ] [Number of Increasing Paths in a Grid](https://leetcode.com/problems/number-of-increasing-paths-in-a-grid/) (LeetCode 2328, Hard): P9, but add path counts.
- [ ] [Longest Cycle in a Graph](https://leetcode.com/problems/longest-cycle-in-a-graph/) (LeetCode 2360, Hard): each node has at most one out-edge, so Kahn leaves only the cycles.

## Interview questions

<details>
<summary><strong>Q1. Why does Kahn's algorithm detect cycles?</strong></summary>

No node on a cycle can go first, so none of them is output. Left-over nodes each wait for another left-over node, so walking backwards finds a cycle.

</details>

<details>
<summary><strong>Q2. How do you check that only one order exists?</strong></summary>

I run Kahn and check that the queue never holds two nodes, and that all nodes come out. Two ready nodes give two different orders. Equivalently, every pair of neighbors in the order is joined by an edge.

</details>

<details>
<summary><strong>Q3. Why can you find longest paths in a DAG but not easily in a general graph?</strong></summary>

In a DAG, a topological order finishes a value before it is used, even with negative weights. With cycles there is no such order, and the path must also avoid repeating nodes. That problem is NP-hard.

</details>

<details>
<summary><strong>Q4. Can you topologically sort an undirected graph?</strong></summary>

No. An undirected edge does not say which end comes first.

</details>

