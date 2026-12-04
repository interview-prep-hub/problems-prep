# Graph Modeling Tricks

> **Level:** Advanced · **Priority:** T1 · **Time:** 210 min · **Read first:** [BFS shortest path patterns](04-bfs-shortest-path-patterns.md), [Dijkstra's algorithm](08-dijkstra.md) · **Next:** [Cuts, general matching and graph theory](19-cuts-and-general-matching.md)

Many interview problems are graph problems in which nobody gives you a graph. This chapter teaches how to build the right one, so that an algorithm you already know solves the problem.

## Quick revision

- To **model** a problem as a graph, answer five questions: what is a node, what is a move, what does a move cost, where do you start, and where may you stop.
- **State graph:** a node is a place plus extra information, such as `(cell, direction)`. Add information when two visits to the same place can have different futures.
- **Layered graph:** make one copy of the graph for each value of a small budget, such as "free moves used so far". Using the budget moves you to the next copy.
- **Virtual node:** a fake node that you add yourself. A **super source** starts a search from many places at once. A **hub** replaces the many edges inside a group by two edges per member.
- **Reverse the edges** when many nodes ask about the same destination. One run from the destination answers all of them.
- **Implicit graph:** never store the edges. Compute the neighbors of a state when you need them. Find a **bound** that keeps the search finite.
- **Two best per node:** keep two answers at each node when you need the second best, or the best from two different sources.
- **Meeting point:** run a search from each start (and from the destination on the reversed graph), then try every node as the place where the paths join.
- With positive costs and a reachable `t`, edge `u -> v` of cost `w` is on **some** shortest path from `s` to `t` exactly when `fromS[u] + w + toT[v] == fromS[t]`.
- **Water trapped on a height map:** treat "outside the grid" as one virtual source and run a minimax search (keep the highest block on a route as low as possible) inward from the border.
- **A small graph that only gains edges:** keep an all-pairs table, at O(n^2) per new edge.

## How to recognize it

Ask these five questions. If the first four answers are yes, build a graph. The fifth tells you what the node is.

1. Does the problem describe **moves**, **steps** or **changes** from one situation to another?
2. Can you describe one situation with a small amount of data, and list every move that leaves it?
3. Does the problem ask for the **fewest**, the **cheapest**, or **whether you can reach** something?
4. Is the number of situations small enough to visit? As a rule of thumb, a few million is fine and a few billion is not.
5. If you come back to the same place, can your future be different? If yes, the thing that differs belongs in the node.

| Words in the problem | The trick |
|---|---|
| "at most k stops", "up to k free moves", "you may remove at most k walls" | Layered graph: one layer for each amount used |
| "you cannot move the same way twice in a row", "colors must alternate", "turning costs extra" | State graph: remember the last move or the direction |
| "after an even number of steps", "the signal changes every t seconds" | State graph: remember the step count modulo a small number |
| "teleport between any two cells with the same letter", "all members of a group are connected" | Virtual hub node, one for each group |
| "nearest of several", "starting from any of these", "each start has its own delay" | Super source |
| "for every node, the distance **to** node t", "which nodes can reach t" | Reverse the edges and search from t |
| "turn number X into number Y with these operations", "fewest button presses" | Implicit graph with BFS, or Dijkstra if presses have costs |
| "second shortest", "second minimum time" | Keep two distances per node |
| "the two closest shops of different brands" | Keep two (distance, source) pairs per node |
| "two people travel and may share a road", "pick a meeting place" | One run per person, then try every meeting node |
| "which roads lie on a shortest route", "which closed road makes the trip longer" | Distances from both ends, then test every edge |
| "water", "leak out of the map", "escape over the border" | Search inward from every border cell |
| "many distance queries", "roads are added over time", at most a few hundred nodes | All-pairs table, updated for each new edge |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| The budget k can be huge, and you count walks of exactly k steps in a tiny graph | [Matrix exponentiation](../11-math-geometry-games/05-matrix-exponentiation.md) | You cannot build k layers when k is a billion. |
| Some costs are negative | [Bellman-Ford](09-bellman-ford-and-spfa.md) | Dijkstra and 0-1 BFS need costs of zero or more. |
| "Connect everything as cheaply as possible" | [Minimum spanning tree](11-minimum-spanning-tree.md) | You choose a set of edges, not one path. A virtual node can still help there. |
| Moves can never return to an old state | [Dynamic programming](../09-dynamic-programming/01-dp-from-zero.md) | The state graph has no cycle, so you can fill states in order. |
| "At most m paths may use an edge", "assign workers to jobs" | [Network flow](15-network-flow.md) or [bipartite matching](16-bipartite-matching.md) | Paths compete with each other. A single search cannot see that. |

## 1. The idea in plain English

Think of a map app with a new rule: your car holds fuel for only 3 roads. "I am in town B" no longer says enough. "I am in town B with 1 road of fuel left" does. That sentence is a node in a bigger map that nobody printed. You draw it yourself.

That is **graph modeling**. A **node** (a dot) is one possible situation. An **edge** (an arrow) is one legal move to another situation. After you have these, the problem becomes "find a path", which you already know how to do.

### A tiny example

You have a calculator that shows 2. One button doubles the number. The other button subtracts 1. What is the fewest presses to show 5?

Each number is a node and each button press is an arrow. BFS finds new numbers one press at a time:

```text
presses 0:  2
presses 1:  4, 1
presses 2:  8, 3, 0
presses 3:  16, 7, 6, -1
presses 4:  32, 15, 14, 12, 5, -2
```

The path `2 -> 4 -> 3 -> 6 -> 5` uses 4 presses, and no shorter path exists.

### The five modeling questions

Write these down before you write any code.

| Question | Calculator answer |
|---|---|
| 1. What is a node? | The number on the screen |
| 2. What are the moves? | Double, or subtract 1 |
| 3. What does a move cost? | 1 press |
| 4. Where do you start? | At 2 |
| 5. Where may you stop? | At 5 |

Then the costs choose the algorithm.

| Costs of the moves | Algorithm |
|---|---|
| All equal | [BFS](04-bfs-shortest-path-patterns.md) |
| Only 0 or 1 | [0-1 BFS](04-bfs-shortest-path-patterns.md) with a deque |
| Any value of zero or more | [Dijkstra](08-dijkstra.md) |
| Some negative | [Bellman-Ford](09-bellman-ford-and-spfa.md) |
| The moves never form a cycle | DP in [topological order](06-topological-sort.md) |

## 2. State graphs: a node is a place plus extra information

A **state** is everything you need to know to decide what can happen next, and what it will cost.

### A tiny example that fails without it

A robot starts at `S` and must reach `G`. It may start facing any direction. Moving one cell forward is free. Changing direction costs 1. Find the fewest changes of direction.

```text
     col 0  col 1  col 2
row 0  S      .      #
row 1  .      .      #
row 2  #      G      #
```

Look at the middle cell, row 1 and column 1. Call it `C`. There are two ways to reach it with 1 turn.

| Way to C | Turns so far | Facing at C | Extra turns to go down to G | Total |
|---|---|---|---|---|
| right, then down | 1 | down | 0 | 1 |
| down, then right | 1 | right | 1 | 2 |

Suppose you store only one number per cell. Both ways give `C` the number 1. If the "facing right" arrival is stored first, the "facing down" arrival is not better, so you drop it. Then you report 2, and that is wrong.

The fix is to make the direction part of the node. `(C, down)` and `(C, right)` are two different nodes.

So there are 4 nodes per open cell. Moving forward keeps the direction and costs 0. Turning stays in the cell and costs 1. All 4 directions at `S` are starts with cost 0, and `G` in any direction is a goal.

The costs are only 0 and 1, so use 0-1 BFS: a free move goes to the front of the deque, and a move of cost 1 goes to the back.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// grid has one 'S', one 'G', open cells '.' and walls '#'. Returns -1 if G cannot be reached.
int fewestTurns(const vector<string>& grid) {
    int rows = grid.size(), cols = grid[0].size();
    const int dr[4] = {-1, 0, 1, 0};
    const int dc[4] = {0, 1, 0, -1};
    vector<int> dist(rows * cols * 4, INT_MAX);  // one entry per (row, column, direction)
    deque<int> pending;
    for (int r = 0; r < rows; r++) {
        for (int c = 0; c < cols; c++) {
            if (grid[r][c] != 'S') continue;
            for (int dir = 0; dir < 4; dir++) {  // the first direction is free
                int state = (r * cols + c) * 4 + dir;
                dist[state] = 0;
                pending.push_back(state);
            }
        }
    }
    while (!pending.empty()) {
        int state = pending.front();
        pending.pop_front();
        int dir = state % 4;
        int r = state / 4 / cols, c = state / 4 % cols;
        if (grid[r][c] == 'G') return dist[state];  // states leave the deque cheapest first

        auto relax = [&](int next, int cost) {
            if (dist[state] + cost >= dist[next]) return;
            dist[next] = dist[state] + cost;
            if (cost == 0) pending.push_front(next);
            else pending.push_back(next);
        };
        int nr = r + dr[dir], nc = c + dc[dir];
        if (nr >= 0 && nr < rows && nc >= 0 && nc < cols && grid[nr][nc] != '#') {
            relax((nr * cols + nc) * 4 + dir, 0);  // forward is free
        }
        for (int other = 0; other < 4; other++) {
            if (other != dir) relax(state - dir + other, 1);  // same cell, new direction
        }
    }
    return -1;
}

int main() {
    assert(fewestTurns({"S.#", "..#", "#G#"}) == 1);  // the example above
    assert(fewestTurns({"S..G"}) == 0);               // a straight line
    assert(fewestTurns({"S#G"}) == -1);               // blocked
    assert(fewestTurns({"S.##", "#..#", "##.G"}) == 4);  // a staircase: turn at every inner cell
    cout << "All tests passed\n";
}
```

The time and space are O(rows * columns) with a constant of 4 directions, because each state has at most 4 moves.

### What to put into the state

Add the smallest piece of history that changes the future: the direction, the last move or color, the set of keys held (as bits), a lever position, the time modulo T when something repeats every T steps, or the budget used. The number of nodes is the number of places times the number of values of each added piece.

**Leave out what you can compute.** On a grid, every step changes `row + column` by 1. So `r + c` tells you whether the number of steps from (0, 0) to `(r, c)` is even or odd. In LeetCode 2577 you must move every second, and a cell opens only at a given time. You waste time by stepping back and forth, 2 seconds at once, so odd or even matters. The cell already fixes it, and the node stays just the cell. [Dijkstra's algorithm](08-dijkstra.md) solves it in full.

## 3. Layered graphs: one copy for each amount of budget

A **budget** is something limited that you may spend: free rides, walls you may break, rules you may ignore. When the budget is a small number k, copy the whole graph k + 1 times. Copy number `used` is a **layer**. A normal move stays in its layer. A move that spends budget goes one layer down.

### A tiny example

Roads are one-way. You may drive the wrong way on at most `k` of them. Find the cheapest trip from town 0 to town 3.

```text
0 -> 1   cost 1
2 -> 1   cost 1
2 -> 3   cost 1
0 -> 3   cost 10
```

With `k = 0`, the only trip is the direct road, with cost 10. With `k = 1`, you can drive `0 -> 1`, then drive `2 -> 1` backwards, then drive `2 -> 3`. The cost is 3.

Each road `u -> v` of cost `w` becomes these edges:

```text
(u, used) -> (v, used)       cost w    the legal direction
(v, used) -> (u, used + 1)   cost w    the wrong direction, only if used < k
```

You do not build the copies in memory. You store each road twice in the adjacency list, with a flag that says how many layers it goes down.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// edges are {from, to, cost}, one-way, cost >= 0. At most k of them may be driven backwards.
long long cheapestWithWrongWay(int n, const vector<array<int, 3>>& edges,
                               int source, int target, int k) {
    vector<vector<array<int, 3>>> moves(n);  // {next town, cost, layers to go down}
    for (auto [from, to, cost] : edges) {
        moves[from].push_back({to, cost, 0});
        moves[to].push_back({from, cost, 1});
    }
    int layers = k + 1;
    vector<long long> dist((size_t)n * layers, LLONG_MAX);  // state = town * layers + used
    priority_queue<pair<long long, int>, vector<pair<long long, int>>, greater<>> heap;
    dist[source * layers] = 0;
    heap.push({0, source * layers});
    while (!heap.empty()) {
        auto [d, state] = heap.top();
        heap.pop();
        if (d > dist[state]) continue;
        int town = state / layers, used = state % layers;
        if (town == target) return d;  // the first layer to arrive is the cheapest of all layers
        for (auto [next, cost, down] : moves[town]) {
            if (used + down > k) continue;  // the budget is spent
            int to = next * layers + used + down;
            if (d + cost < dist[to]) {
                dist[to] = d + cost;
                heap.push({dist[to], to});
            }
        }
    }
    return -1;
}

int main() {
    vector<array<int, 3>> roads = {{0, 1, 1}, {2, 1, 1}, {2, 3, 1}, {0, 3, 10}};
    assert(cheapestWithWrongWay(4, roads, 0, 3, 0) == 10);
    assert(cheapestWithWrongWay(4, roads, 0, 3, 1) == 3);
    assert(cheapestWithWrongWay(4, roads, 0, 3, 5) == 3);  // extra budget changes nothing
    assert(cheapestWithWrongWay(4, roads, 2, 2, 0) == 0);  // already there

    vector<array<int, 3>> backwards = {{1, 0, 4}, {2, 1, 5}};
    assert(cheapestWithWrongWay(3, backwards, 0, 2, 1) == -1);  // needs two wrong moves
    assert(cheapestWithWrongWay(3, backwards, 0, 2, 2) == 9);
    cout << "All tests passed\n";
}
```

With V towns and E roads, the layered graph has V * (k + 1) nodes and at most 2E * (k + 1) edges. So Dijkstra takes O((V + E) * (k + 1) * log((V + E) * (k + 1))) time and O((V + E) * (k + 1)) space, counting the heap.

### How to read the answer

| Rule | Layers | Where the answer is |
|---|---|---|
| At most k special moves | `used` from 0 to k | The best over all layers |
| Exactly k special moves | the same | Only layer k |
| At least one special move | 0 = not yet, 1 = done | Only layer 1. A special move in layer 1 stays in layer 1 |
| Visit checkpoint A, and later B | how many checkpoints are done | Only the last layer |
| Moves must alternate between two kinds | which kind comes next | The best over both layers |
| A tank of fuel, refilled at stations | fuel left | The best over all layers |

**A useful pruning** for "at most k" rules: pops come from cheapest to most expensive. So skip a state if its town was already expanded with the same or a smaller `used`.

**When every move goes down one layer,** as in "exactly one flight per step", the layered graph has no cycles. Then you can fill it layer by layer without a heap. That is DP, and it is also [Bellman-Ford with k rounds](09-bellman-ford-and-spfa.md).

[Dijkstra's algorithm](08-dijkstra.md) solves LeetCode 1928 in full. Its modeling idea is the same: the node is `(city, time used)`.

## 4. Virtual nodes: one fake node for a whole group

A **virtual node** is a node that is not in the story. You add it because it makes the graph smaller or the search simpler.

### A hub for a group

Four stations belong to one group. You may jump between any two of them for cost 3. You could add an edge for every pair. A better way is one **hub** node: entering the hub costs 3, and leaving it is free.

```mermaid
graph LR
    A((A)) -->|3| H(("hub"))
    B((B)) -->|3| H
    C((C)) -->|3| H
    D((D)) -->|3| H
    H -->|0| A
    H -->|0| B
    H -->|0| C
    H -->|0| D
```

The path `A -> hub -> C` costs 3 + 0 = 3, which is exactly one jump. Every visit to the hub is "in, then out", so every visit pays for exactly one jump. No shortest distance between real nodes changes.

For a group of g members, the pairs need g * (g - 1) one-way edges. The hub needs 2g. For g = 100,000, that is about 10 billion edges against 200,000. The code is at the end of section 5.

**When one hub is not enough.** The hub works when the cost of jumping from `a` to `b` is "a price to leave `a`" plus "a price to enter `b`". Put the first price on the edge into the hub and the second on the edge out. If the cost depends on the pair in another way, one hub cannot express it. For example, with cost `|height[a] - height[b]|`, sort the members by height and join only neighbors in that order. The costs along the chain add up to exactly the difference.

### A super source

You want the distance from the **nearest** of several starts. Add a fake node with an edge of cost 0 to each start, and search from it. In code you do not even create the node. You put every start into the queue at distance 0. This is [multi-source BFS](04-bfs-shortest-path-patterns.md) or multi-source Dijkstra.

The fake edges may also have different costs. "Shop `s` can send a courier only after `delay[s]` minutes" is an edge of cost `delay[s]` from the fake node.

A **super sink** is the mirror image: a fake end node behind every acceptable target. "Reach any exit" becomes "reach one node".

## 5. Reversing edges: many-to-one questions

**The question:** every node asks "how far am I from node t?"

The slow way runs one search from each of the V nodes. Instead, turn every arrow around and run **one** search from `t`.

```text
original:   A --2--> B --3--> t        A reaches t with cost 5
reversed:   A <--2-- B <--3-- t        t reaches A with cost 5
```

This is correct because a path from `u` to `t` in the original graph is the same list of edges, read backwards, as a path from `t` to `u` in the reversed graph. The paths match one to one, and each pair has the same total cost. So the cheapest ones match too.

### Reversing and a super source together

Streets are one-way. Some houses are hospitals, and each hospital has a waiting time. For **every** house, find the fastest time until a patient is treated: the drive plus the wait.

The patient drives **to** a hospital, so reverse the streets. There are several hospitals, so use a super source. The fake edge to a hospital costs its waiting time.

```text
streets:    0 -> 1 (2),  1 -> 2 (3),  2 -> 0 (4),  3 -> 2 (1)
hospitals:  house 2 with wait 5,  house 1 with wait 10
answer:     [10, 8, 5, 6]
```

House 1 is a hospital itself, with a wait of 10. It is faster to drive 3 minutes to house 2 and wait 5, for a total of 8.

The program below covers this and the hub from section 4.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

using Graph = vector<vector<pair<int, int>>>;  // graph[u] = list of {v, cost}, cost >= 0

// starts are {node, starting cost}: the edges that leave the fake super source.
vector<long long> dijkstra(const Graph& graph, const vector<pair<int, int>>& starts) {
    vector<long long> dist(graph.size(), LLONG_MAX);  // LLONG_MAX means unreachable
    priority_queue<pair<long long, int>, vector<pair<long long, int>>, greater<>> heap;
    for (auto [node, cost] : starts) {
        dist[node] = min(dist[node], (long long)cost);
        heap.push({dist[node], node});
    }
    while (!heap.empty()) {
        auto [d, u] = heap.top();
        heap.pop();
        if (d > dist[u]) continue;
        for (auto [v, cost] : graph[u]) {
            if (d + cost < dist[v]) {
                dist[v] = d + cost;
                heap.push({dist[v], v});
            }
        }
    }
    return dist;
}

// streets are one-way {from, to, minutes}. hospitals are {house, waiting minutes}.
vector<long long> timeToTreatment(int n, const vector<array<int, 3>>& streets,
                                  const vector<pair<int, int>>& hospitals) {
    Graph reversed(n);
    for (auto [from, to, minutes] : streets) {
        reversed[to].push_back({from, minutes});  // the cost stays with its street
    }
    return dijkstra(reversed, hospitals);
}

// roads are two-way {a, b, cost}. Two members of one group may jump to each other for jumpCost.
vector<long long> distancesWithJumps(int n, const vector<array<int, 3>>& roads,
                                     const vector<vector<int>>& groups, int jumpCost, int source) {
    Graph graph(n + groups.size());  // nodes n, n + 1, ... are the hubs
    for (auto [a, b, cost] : roads) {
        graph[a].push_back({b, cost});
        graph[b].push_back({a, cost});
    }
    for (int g = 0; g < (int)groups.size(); g++) {
        int hub = n + g;  // each group needs its own hub, or the groups would merge
        for (int member : groups[g]) {
            graph[member].push_back({hub, jumpCost});  // pay once, on the way in
            graph[hub].push_back({member, 0});
        }
    }
    vector<long long> dist = dijkstra(graph, {{source, 0}});
    dist.resize(n);  // nobody asked about the hubs
    return dist;
}

int main() {
    vector<array<int, 3>> streets = {{0, 1, 2}, {1, 2, 3}, {2, 0, 4}, {3, 2, 1}};
    assert(timeToTreatment(4, streets, {{2, 5}, {1, 10}}) == vector<long long>({10, 8, 5, 6}));
    // No street leads into house 3, so only house 3 can use a hospital there.
    assert(timeToTreatment(4, streets, {{3, 0}}) ==
           vector<long long>({LLONG_MAX, LLONG_MAX, LLONG_MAX, 0}));
    // The same house listed twice: the shorter wait counts.
    assert(timeToTreatment(1, {}, {{0, 7}, {0, 2}}) == vector<long long>({2}));

    // Six stations in a line, each road costs 4. Stations 0, 3 and 5 form one group.
    vector<array<int, 3>> line = {{0, 1, 4}, {1, 2, 4}, {2, 3, 4}, {3, 4, 4}, {4, 5, 4}};
    assert(distancesWithJumps(6, line, {{0, 3, 5}}, 3, 0) ==
           vector<long long>({0, 4, 7, 3, 7, 3}));
    // Two groups must not mix: from 0 you can jump to 1, but not to 2 or 3.
    assert(distancesWithJumps(4, {}, {{0, 1}, {2, 3}}, 3, 0) ==
           vector<long long>({0, 3, LLONG_MAX, LLONG_MAX}));
    cout << "All tests passed\n";
}
```

Reversing helps beyond distances too. To find every node that can **reach** `t`, run a DFS from `t` on the reversed graph. [Grid graphs](03-grid-graphs.md) uses this to find the cells whose water reaches the ocean.

## 6. Implicit graphs: build the neighbors when you need them

An **implicit graph** is a graph that you never store. You have a rule that takes a state and lists its neighbors. The search calls the rule only for states that it really reaches.

Use one when the full graph is large and its edges follow a rule. [BFS shortest path patterns](04-bfs-shortest-path-patterns.md) solves word ladders, a lock and a sliding puzzle this way.

### Find a bound first

The calculator from section 1 has no largest number. A DFS could double forever, and a visited array needs a size. Before you code, find a limit and a reason for it.

Turn `x` into `y`, both positive, with "double" and "minus 1".

- **If `x >= y`,** the answer is `x - y`. Only "minus 1" moves down, and it moves by 1.
- **If `x < y`,** never double a value `v` that is above `y`. From `v`, you can reach `y` with `v - y` subtractions. After doubling you stand at `2v`. Every press lowers the value by at most 1, so you still need at least `2v - y` presses, which is more.
- **So** a shortest answer doubles only values of at most `y`. It never goes above `2y`.
- **Values below 1** are useless. Doubling 0 or a negative number never makes it positive.

Every state is now between 1 and `2y`, so a plain array can record the visited states.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Fewest presses of "double" and "minus 1" that turn x into y. 1 <= x, y <= 1,000,000.
int fewestPresses(int x, int y) {
    if (x >= y) return x - y;
    int limit = 2 * y;  // a shortest answer never goes higher
    vector<int> dist(limit + 1, -1);
    queue<int> pending;
    dist[x] = 0;
    pending.push(x);
    while (!pending.empty()) {
        int value = pending.front();
        pending.pop();
        if (value == y) return dist[value];
        for (int next : {value * 2, value - 1}) {  // neighbors are computed, never stored
            if (next < 1 || next > limit || dist[next] != -1) continue;
            dist[next] = dist[value] + 1;
            pending.push(next);
        }
    }
    return -1;  // never happens: y can always be reached
}

int main() {
    assert(fewestPresses(2, 5) == 4);   // 2 4 3 6 5
    assert(fewestPresses(7, 7) == 0);
    assert(fewestPresses(10, 4) == 6);  // only subtractions help
    assert(fewestPresses(1, 8) == 3);   // 1 2 4 8
    cout << "All tests passed\n";
}
```

BFS visits each of the at most `2y` values once and tries 2 moves, so it takes O(max(x, y)) time and space.

### Turning a state into a key

Your `visited` structure needs one key for each state. Pack small parts into one number: `(r * cols + c) * 4 + dir` for a cell and a direction, or `node * (k + 1) + used` for a budget from 0 to k. Use `/` and `%` to get the parts back, and use an array. When the state is a string or a whole board, or only a tiny part of a huge range is reached, use a hash set. Hash operations are O(1) on average.

## 7. Keeping the two best distances per node

Plain Dijkstra remembers one number for each node. Sometimes one is not enough. Then you let each node accept **two** answers.

You must say exactly what "second" means. Take this undirected triangle: `0-1` cost 1, `1-2` cost 1, `0-2` cost 2. Look at the walks from 0 to 2. (A **walk** is a path that may repeat nodes.)

| What "two best" means | Values at node 2 | Rule for accepting a new value |
|---|---|---|
| Two cheapest walks, a tie counts | 2 and 2 | The node accepts its first two pops |
| Best and **strictly** second value | 2 and 4 | Skip a value equal to one you already have |
| Best from two **different sources** | depends on the sources | Skip a source that the node already has |

[Dijkstra's algorithm](08-dijkstra.md) solves the strict version, LeetCode 2045, in full. Here is the third version.

### The two nearest different shops

Each shop belongs to its own company. For every town, find the two closest **different** shops. Roads are two-way.

```text
0 --2-- 1 --2-- 2 --1-- 3        shops at towns 0 and 3
        |
        7
        |
        4
```

A heap entry is `(distance, shop, town)`. A town accepts an entry if it has fewer than two answers and none from that shop. Only an accepted entry spreads to the neighbors.

The table lists the accepted entries. The pops `(2, 3, 3)`, `(4, 0, 0)` and `(5, 3, 2)` are rejected, because that town already has the shop or is full.

| Pop (distance, shop, town) | Result | Answers at that town |
|---|---|---|
| (0, 0, 0) | accept, spread | town 0: shop 0 at 0 |
| (0, 3, 3) | accept, spread | town 3: shop 3 at 0 |
| (1, 3, 2) | accept, spread | town 2: shop 3 at 1 |
| (2, 0, 1) | accept, spread | town 1: shop 0 at 2 |
| (3, 3, 1) | accept, spread | town 1: shop 0 at 2, shop 3 at 3 |
| (4, 0, 2) | accept, spread | town 2: shop 3 at 1, shop 0 at 4 |
| (5, 0, 3) | accept, spread | town 3: shop 3 at 0, shop 0 at 5 |
| (5, 3, 0) | accept, spread | town 0: shop 0 at 0, shop 3 at 5 |
| (9, 0, 4) | accept, spread | town 4: shop 0 at 9 |
| (10, 3, 4) | accept, spread | town 4: shop 0 at 9, shop 3 at 10 |

**Why is it safe to forward only two?** Say town `u` has two shops that are at least as close to it as shop `s`. Take any route that continues from `u` to town `v`. Those two shops can use the same route. So at `v` they are also at least as close as `s` through `u`. Shop `s` never needs to pass through `u`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

using Graph = vector<vector<pair<int, int>>>;  // graph[u] = list of {v, cost}, cost >= 0
using Found = vector<pair<long long, int>>;    // up to two {distance, shop}

vector<Found> twoNearestShops(const Graph& graph, const vector<int>& shops) {
    vector<Found> best(graph.size());
    using Entry = tuple<long long, int, int>;  // distance, shop, town
    priority_queue<Entry, vector<Entry>, greater<Entry>> heap;
    for (int shop : shops) heap.push({0, shop, shop});
    while (!heap.empty()) {
        auto [d, shop, town] = heap.top();
        heap.pop();
        Found& found = best[town];
        if (found.size() == 2) continue;
        if (found.size() == 1 && found[0].second == shop) continue;  // must be a different shop
        found.push_back({d, shop});
        for (auto [next, cost] : graph[town]) {
            if (best[next].size() < 2) heap.push({d + cost, shop, next});
        }
    }
    return best;
}

void addRoad(Graph& graph, int a, int b, int cost) {
    graph[a].push_back({b, cost});
    graph[b].push_back({a, cost});
}

int main() {
    Graph towns(5);
    addRoad(towns, 0, 1, 2);
    addRoad(towns, 1, 2, 2);
    addRoad(towns, 2, 3, 1);
    addRoad(towns, 1, 4, 7);
    vector<Found> best = twoNearestShops(towns, {0, 3});
    assert(best[0] == Found({{0, 0}, {5, 3}}));
    assert(best[1] == Found({{2, 0}, {3, 3}}));
    assert(best[4] == Found({{9, 0}, {10, 3}}));
    assert(twoNearestShops(towns, {3})[0] == Found({{5, 3}}));  // only one shop exists
    assert(twoNearestShops(Graph(2), {0})[1].empty());          // cannot be reached
    cout << "All tests passed\n";
}
```

With V towns, E roads and S shops, each town spreads at most twice. So there are at most S + 4E pushes. The time is O((S + E) log(S + E) + V) and the space is O(V + S + E).

## 8. Several searches and a meeting point

When two or three journeys join somewhere, you often do not know **where**. So you try every node as the meeting place.

### A tiny example

Roads are two-way. Two friends live at `A` and `B`. Both must get to the town `T`. A road driven together is paid only once.

```text
A-M 2     B-M 3     M-T 4     A-T 5     B-T 8
```

Alone, `A` pays 5 and `B` pays 7, for a total of 12. Try every town `x` as the place where they meet and continue in one car. The cost is `fromA[x] + fromB[x] + fromT[x]`.

| Meet at x | fromA[x] | fromB[x] | fromT[x] | Total |
|---|---|---|---|---|
| A | 0 | 5 | 5 | 10 |
| B | 5 | 0 | 7 | 12 |
| M | 2 | 3 | 4 | **9** |
| T | 5 | 7 | 0 | 12 |

Three runs of Dijkstra fill the three columns. The loop over `x` is O(V), so the total is the cost of three runs.

**Why trying every x is correct.**

- **No row is below the optimum.** The three shortest paths of a row form a real plan. It costs at most the row total, and less if two of them share a road.
- **Some row is not above the optimum.** In a cheapest plan, let `x` be the first town on A's route that B's route also visits. From `x`, both can follow B's route. The plan then has three pieces that share no road: `A` to `x`, `B` to `x` and `x` to `T`. Each costs at least its shortest distance.

On a **one-way** map, `fromT` must come from a run on the reversed graph, because you need the distance from `x` **to** `T`. [Dijkstra's algorithm](08-dijkstra.md) solves exactly that problem, LeetCode 2203, in full.

### Changing the story

| Story | Value of meeting node x |
|---|---|
| Two travelers share the rest of the road | `fromA[x] + fromB[x] + toT[x]` |
| k friends gather: least total walking | sum of `from_i[x]` |
| k friends gather: everyone arrives as early as possible | largest `from_i[x]` |

With k friends this takes k runs. A single multi-source run cannot replace them, because it keeps only the **nearest** source, and here you need all k distances.

## 9. Finding the edges on a shortest path

**The question:** which edges are used by at least one shortest path from `s` to `t`?

Run Dijkstra from `s` to get `fromS`. Run it from `t` on the reversed graph to get `toT`. Let `D = fromS[t]`. If `t` is reachable and all costs are positive, an edge `u -> v` of cost `w` is on some shortest path exactly when:

```text
fromS[u] + w + toT[v] == D
```

- **If the equation holds,** join a shortest path `s -> u`, this edge, and a shortest path `v -> t`. The total is `D`, so this is a shortest route that uses the edge.
- **If the edge is on a shortest path,** the part before it must be a shortest path to `u`. Otherwise you could swap in a cheaper part and beat `D`. The same holds for the part after it. So the equation holds.

For an undirected edge, test both directions.

### A tiny example

Find the shortest paths from 0 to 4 in this undirected graph.

```text
e0: 0-1 (2)   e1: 1-3 (2)   e2: 0-2 (1)   e3: 2-3 (3)
e4: 3-4 (1)   e5: 0-4 (9)   e6: 1-2 (5)
```

`fromS = [0, 2, 1, 4, 5]` and `toT = [5, 3, 4, 1, 0]`, so `D = 5`. For `e3`: `fromS[2] + 3 + toT[3] = 1 + 3 + 1 = 5`, so it is useful. For `e5`: `0 + 9 + 0 = 9`, so it is not. The two shortest paths are `0, 1, 3, 4` and `0, 2, 3, 4`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

const long long INF = 1000000000000000000LL;  // a sum of two INF and one cost still fits

vector<long long> dijkstra(int n, const vector<array<int, 3>>& edges, int source) {
    vector<vector<pair<int, int>>> graph(n);
    for (auto [a, b, cost] : edges) {
        graph[a].push_back({b, cost});
        graph[b].push_back({a, cost});
    }
    vector<long long> dist(n, INF);
    priority_queue<pair<long long, int>, vector<pair<long long, int>>, greater<>> heap;
    dist[source] = 0;
    heap.push({0, source});
    while (!heap.empty()) {
        auto [d, u] = heap.top();
        heap.pop();
        if (d > dist[u]) continue;
        for (auto [v, cost] : graph[u]) {
            if (d + cost < dist[v]) {
                dist[v] = d + cost;
                heap.push({dist[v], v});
            }
        }
    }
    return dist;
}

// edges are two-way {a, b, cost} with cost >= 1.
vector<bool> onShortestPath(int n, const vector<array<int, 3>>& edges, int s, int t) {
    vector<long long> fromS = dijkstra(n, edges, s), toT = dijkstra(n, edges, t);
    vector<bool> useful(edges.size(), false);
    if (fromS[t] == INF) return useful;  // there is no path at all
    for (int i = 0; i < (int)edges.size(); i++) {
        auto [a, b, cost] = edges[i];
        useful[i] = fromS[a] + cost + toT[b] == fromS[t] ||  // used from a to b
                    fromS[b] + cost + toT[a] == fromS[t];    // used from b to a
    }
    return useful;
}

int main() {
    vector<array<int, 3>> edges = {{0, 1, 2}, {1, 3, 2}, {0, 2, 1}, {2, 3, 3},
                                   {3, 4, 1}, {0, 4, 9}, {1, 2, 5}};
    assert(onShortestPath(5, edges, 0, 4) == vector<bool>({1, 1, 1, 1, 1, 0, 0}));
    assert(onShortestPath(2, {{0, 1, 3}, {0, 1, 3}}, 0, 1) == vector<bool>({1, 1}));  // twins
    assert(onShortestPath(3, {{0, 1, 3}}, 0, 2) == vector<bool>({0}));  // t is unreachable
    assert(onShortestPath(3, {{2, 1, 4}, {1, 0, 4}}, 0, 2) == vector<bool>({1, 1}));
    cout << "All tests passed\n";
}
```

It takes O((V + E) log(V + E)) time and O(V + E) space.

With positive costs, the useful edges, pointed away from `s`, form a graph with no cycle: the **shortest path DAG**. You can count paths on it or run DP over it.

### Which edges are on every shortest path?

With positive costs, give each useful edge the interval from `fromS[u]` to `fromS[v]`. Here `e0` covers 0 to 2, `e1` 2 to 4, `e2` 0 to 1, `e3` 1 to 4 and `e4` 4 to 5. Every shortest path covers the stretch from 0 to `D` with its edges, one after another. So an edge is on **every** shortest path exactly when no other useful edge overlaps its interval (touching at an end is fine). If none overlaps, there is no other way across that stretch. If edge `f` overlaps, a path through `f` is on `f` at the shared part, so it avoids `e`. Here only `e4` is alone. To code it, sort by start. An interval is alone when all earlier ones end by its start (keep the largest end so far) and the next one starts at its end or later.

## 10. Solved problems

### P1. Design Graph With Shortest Path Calculator ([LeetCode 2642](https://leetcode.com/problems/design-graph-with-shortest-path-calculator/), Hard)

**Problem:** Build a class for a one-way graph with positive edge costs and at most 100 nodes. `addEdge` adds an edge between a pair that has none in that direction. `shortestPath(a, b)` returns the cheapest cost from `a` to `b`, or -1. Each of the two methods is called at most 100 times.

**Example:** With 4 nodes and edges `0->1` (5), `1->2` (4), `2->3` (1), `shortestPath(0, 3)` is `10`. After `addEdge({0, 2, 3})` it is `4`, by the route `0, 2, 3`.

**Pattern:** Design: data structure, Floyd-Warshall

**How to recognize it:** Queries ask about **any** pair of nodes, and they are mixed with updates. The node count is tiny (100), so a table with one cell per pair is cheap. Edges are only **added**, so distances only go down.

**Brute force:** Store the edges and run Dijkstra for every query. One query costs O(E log V), where E can be about 10,000. This is fast enough here, so it is a fair first answer, but it repeats work between queries.

**Key idea:** Keep `dist[i][j]` for all pairs. Build it once with [Floyd-Warshall](10-floyd-warshall-and-all-pairs.md). A new edge `u -> v` of cost `w` creates only one new kind of route:

```text
i  ~~~ old best ~~~>  u  --w-->  v  ~~~ old best ~~~>  j
```

So `dist[i][j] = min(dist[i][j], dist[i][u] + w + dist[v][j])`. A cheapest route never needs the new edge twice, because the part between the two uses is a loop, and you can cut it out. So its two other parts avoid the new edge, and the old table has their costs. The formula also never goes too low, because it is the cost of a real route.

**Dry run:** on the example. A dash means "no route".

| Table | from 0 to 0, 1, 2, 3 | from 1 | from 2 | from 3 |
|---|---|---|---|---|
| after the constructor | 0, 5, 9, 10 | -, 0, 4, 5 | -, -, 0, 1 | -, -, -, 0 |
| after `addEdge({0, 2, 3})` | 0, 5, **3**, **4** | -, 0, 4, 5 | -, -, 0, 1 | -, -, -, 0 |
| after `addEdge({3, 0, 2})` | 0, 5, 3, 4 | **7**, 0, 4, 5 | **3**, **8**, 0, 1 | **2**, **7**, **5**, 0 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Graph {
    static constexpr long long NONE = 1000000000000LL;  // larger than any real path cost
    int n;
    vector<vector<long long>> dist;

public:
    Graph(int n, vector<vector<int>>& edges) : n(n), dist(n, vector<long long>(n, NONE)) {
        for (int i = 0; i < n; i++) dist[i][i] = 0;
        for (const vector<int>& e : edges) dist[e[0]][e[1]] = e[2];
        for (int k = 0; k < n; k++) {  // the middle node must be the outer loop
            for (int i = 0; i < n; i++) {
                for (int j = 0; j < n; j++) dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j]);
            }
        }
    }

    void addEdge(vector<int> edge) {
        int u = edge[0], v = edge[1], w = edge[2];
        // Updating in place is safe: a route to u or from v never gets cheaper by using u -> v.
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) dist[i][j] = min(dist[i][j], dist[i][u] + w + dist[v][j]);
        }
    }

    int shortestPath(int node1, int node2) {
        return dist[node1][node2] >= NONE ? -1 : (int)dist[node1][node2];
    }
};

int main() {
    vector<vector<int>> edges = {{0, 1, 5}, {1, 2, 4}, {2, 3, 1}};
    Graph graph(4, edges);
    assert(graph.shortestPath(0, 3) == 10);
    assert(graph.shortestPath(3, 0) == -1);
    graph.addEdge({0, 2, 3});
    assert(graph.shortestPath(0, 3) == 4);
    graph.addEdge({3, 0, 2});              // closes a cycle
    assert(graph.shortestPath(2, 1) == 8);  // 2 3 0 1: 1 + 2 + 5
    assert(graph.shortestPath(1, 0) == 7);  // 1 2 3 0: 4 + 1 + 2

    vector<vector<int>> none;
    Graph lonely(2, none);
    assert(lonely.shortestPath(1, 1) == 0);
    assert(lonely.shortestPath(0, 1) == -1);
    cout << "All tests passed\n";
}
```

**Complexity:** The constructor takes O(n^3 + E) time. `addEdge` takes O(n^2), one check per pair. `shortestPath` takes O(1). The space is O(n^2).

**Edge cases:** a query from a node to itself (0); no edges at all; a new edge that connects two parts that were apart.

**Follow-up:** "What if edges can also be removed, or become more expensive?" The one-line update no longer works, because the table does not remember which routes used that edge. Rebuild the table in O(n^3), or switch to Dijkstra per query. A cost that goes **down** is handled by the same `addEdge` code.

### P2. Trapping Rain Water II ([LeetCode 407](https://leetcode.com/problems/trapping-rain-water-ii/), Hard)

**Problem:** A grid gives the height of each block of a landscape. Return the volume of water that stays on top of the blocks after rain. Water moves between cells that share a side, and it runs off the edge of the grid.

**Example:** The grid below gives `3`. The three inner cells of height 1 fill up to level 2. The way out is through the border cell of height 2 at the bottom.

```text
9 9 9 9
9 1 1 9
9 9 1 9
9 9 2 9
```

**Pattern:** Dijkstra, Virtual node

**How to recognize it:** "Water" that "runs off the edge" is a question about escape routes. For one cell, every route to the outside has a highest block, and water rises to the **lowest** of those. "Minimize the maximum along a path" is the minimax form of [Dijkstra](08-dijkstra.md), and "the outside" is one virtual source.

**Brute force:** Run a separate minimax search from every inner cell. With N = rows * columns cells, that is O(N^2 log N), too slow for 40,000 cells. Applying the [1D two pointer method](../05-core-patterns/01-two-pointers-opposite-ends.md) to rows and columns is not slow but **wrong**. For the cell in row 1, column 1, every straight line meets a 9. Yet its water leaves by a bent route.

**Key idea:** Define `level` of a cell as the height of the water surface or of the block, whichever is higher. It equals the smallest possible "highest block" on a route from the cell to the outside, counting the cell itself. The water on the cell is `level - height`. Any water above that value would flow out along that route. Water up to that value is held, because every route has a block at least that high.

All routes end at the outside, so search the other way: from the outside inward. Joining a virtual "outside" node to every border cell means that all border cells start in the heap, each with its own height. Pop the lowest level. For each new neighbor:

```text
level of neighbor = max(its height, popped level)
```

**Why a cell is final when first seen.** Levels leave the heap in non-decreasing order. So the first popped neighbor of a cell has the lowest level among all its neighbors that will ever be popped. No later neighbor can give a better value. This lets you mark a cell when you **push** it. Plain Dijkstra cannot do that, because there each edge has its own cost.

**Dry run:** on the example. All border cells start in the heap. The only low one is (3, 2), with height 2. Cells are written as (row, column).

| Pop (level, cell) | New neighbors (height, level, water) | Total |
|---|---|---|
| (2, (3,2)) | (2,2): height 1, level 2, water 1 | 1 |
| (2, (2,2)) | (1,2): height 1, level 2, water 1. (2,1): height 9, level 9, water 0 | 2 |
| (2, (1,2)) | (1,1): height 1, level 2, water 1 | 3 |
| (2, (1,1)) | none | 3 |
| the rest, all at level 9 | none | 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int trapRainWater(vector<vector<int>>& heightMap) {
        int rows = heightMap.size(), cols = heightMap[0].size();
        using Cell = array<int, 3>;  // level, row, column
        priority_queue<Cell, vector<Cell>, greater<Cell>> heap;
        vector<vector<bool>> seen(rows, vector<bool>(cols, false));
        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (r > 0 && r < rows - 1 && c > 0 && c < cols - 1) continue;
                seen[r][c] = true;  // a border cell touches the outside and holds no water
                heap.push({heightMap[r][c], r, c});
            }
        }
        const int dr[4] = {1, -1, 0, 0};
        const int dc[4] = {0, 0, 1, -1};
        int water = 0;  // at most 40,000 cells * 20,000 each, which fits in int
        while (!heap.empty()) {
            auto [level, r, c] = heap.top();
            heap.pop();
            for (int d = 0; d < 4; d++) {
                int nr = r + dr[d], nc = c + dc[d];
                if (nr < 0 || nr >= rows || nc < 0 || nc >= cols || seen[nr][nc]) continue;
                seen[nr][nc] = true;
                water += max(0, level - heightMap[nr][nc]);
                heap.push({max(level, heightMap[nr][nc]), nr, nc});
            }
        }
        return water;
    }
};

int main() {
    Solution solution;
    auto trap = [&](vector<vector<int>> grid) { return solution.trapRainWater(grid); };
    assert(trap({{9, 9, 9, 9}, {9, 1, 1, 9}, {9, 9, 1, 9}, {9, 9, 2, 9}}) == 3);
    assert(trap({{5}}) == 0);                              // one cell
    assert(trap({{3, 0, 3}, {3, 0, 3}}) == 0);             // every cell is on the border
    assert(trap({{5, 5, 5}, {5, 0, 5}, {5, 5, 5}}) == 5);  // a closed bowl
    assert(trap({{5, 1, 5}, {5, 0, 5}, {5, 5, 5}}) == 1);  // the same bowl with a gap
    cout << "All tests passed\n";
}
```

**Complexity:** With N = rows * columns, it takes O(N log N) time, because each cell enters the heap once. The space is O(N).

**Edge cases:** fewer than 3 rows or columns (always 0); a flat grid; an inner cell higher than everything around it.

**Follow-up:** "Some inner cells are drains." A drain is one more connection to the outside. Put each drain into the heap at the start with its own height, and mark it as seen. To report the water on each cell, store `level - height` instead of adding it up.

## Common pitfalls

1. **A state that forgets something.** One `dist[node]` with a budget or a direction gives wrong answers on some inputs. Ask whether two arrivals have the same future. If not, widen the state.
2. **A state that holds too much.** Storing the whole path makes almost every state new. Keep only what changes future moves or costs.
3. **One hub for all groups.** `hub = n` for every letter lets you jump from an `A` cell to a `B` cell. Give each group its own hub.
4. **Paying twice at a hub.** With cost `c` on both the way in and the way out, one jump costs `2c`. Charge one direction only, or give each half `c / 2` and make sure that `c` is even.
5. **Reversing the arrow but not the meaning of the cost.** When the cost belongs to the cell you enter, it belongs to the cell you leave in the reversed search. Build the reversed edges from the original edges, and copy each cost with its edge.
6. **A key that collides.** `node * k + used` is wrong when `used` runs from 0 to k, because there are `k + 1` values. Multiply by the number of values.
7. **Adding to infinity.** `fromS[u] + w + toT[v]` overflows if the infinity is `LLONG_MAX`. Use a smaller infinity, such as 10^18, or skip unreachable nodes first.

## Practice list

- [ ] [As Far from Land as Possible](https://leetcode.com/problems/as-far-from-land-as-possible/) (LeetCode 1162, Medium): all land cells form a super source.
- [ ] [Minimum Jumps to Reach Home](https://leetcode.com/problems/minimum-jumps-to-reach-home/) (LeetCode 1654, Medium): the state includes "was the last jump backward", and you need a bound.
- [ ] [Find Minimum Time to Reach Last Room II](https://leetcode.com/problems/find-minimum-time-to-reach-last-room-ii/) (LeetCode 3342, Medium): the cell already tells you whether the next move takes 1 or 2.
- [ ] [Grid Teleportation Traversal](https://leetcode.com/problems/grid-teleportation-traversal/) (LeetCode 3552, Medium): treat each letter as a hub, and open it only once.
- [ ] [Minimum Jumps to Reach End via Prime Teleportation](https://leetcode.com/problems/minimum-jumps-to-reach-end-via-prime-teleportation/) (LeetCode 3629, Medium): one hub for each prime.
- [ ] [Minimum Cost to Reach City With Discounts](https://leetcode.com/problems/minimum-cost-to-reach-city-with-discounts/) (LeetCode 2093, Medium, Premium): one layer for each number of discounts used.
- [ ] [Find Edges in Shortest Paths](https://leetcode.com/problems/find-edges-in-shortest-paths/) (LeetCode 3123, Hard): two runs and the equation from section 9.
- [ ] [Shortest Distance from All Buildings](https://leetcode.com/problems/shortest-distance-from-all-buildings/) (LeetCode 317, Hard, Premium): one BFS per building, then try every empty cell as the meeting point.

## Interview questions

<details>
<summary><strong>Q1. How do you decide what goes into a state?</strong></summary>

I ask whether two visits to the same place can have different futures. Whatever causes the difference goes into the state, such as a budget, a direction or a set of keys. Then I multiply the sizes of the parts to check that the number of states is small enough.

</details>

<details>
<summary><strong>Q2. Why does a hub node not change the answers? When can you not use it?</strong></summary>

A path through the hub goes in from one member and out to another, and the two costs add up to exactly one direct jump. So paths with and without the hub match at the same cost. One hub fails when the jump cost is not a price to leave plus a price to enter.

</details>

<details>
<summary><strong>Q3. In Trapping Rain Water II, why can you mark a cell as visited when you push it?</strong></summary>

A neighbor's level is the larger of its own height and the level of the cell that found it. Levels are popped in non-decreasing order, so the first cell that finds it offers the smallest level it can ever get. In ordinary Dijkstra, a later node may reach the same neighbor over a much cheaper edge, so the first push is not final.

</details>

<details>
<summary><strong>Q4. How do you tell whether closing one road makes the shortest trip longer?</strong></summary>

With positive costs, it does exactly when the road is on every shortest path. I run Dijkstra from both ends and keep the roads where distance from the start, plus road cost, plus distance to the target equals the shortest total. Each kept road covers an interval of distance from the start. It is on every shortest path exactly when no other kept road overlaps that interval.

</details>
