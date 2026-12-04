# Bellman-Ford and SPFA

> **Level:** Intermediate · **Priority:** T1 · **Time:** 180 min · **Read first:** [Graphs from zero](01-graph-from-zero.md), [Dijkstra's algorithm](08-dijkstra.md) · **Next:** [Floyd-Warshall and all-pairs paths](10-floyd-warshall-and-all-pairs.md)

Bellman-Ford finds cheapest paths from one start node, even when some edges have negative costs. It can also tell you that no cheapest path exists, limit the number of edges in a path, and solve systems of inequalities.

## Quick revision

- Use it when weights can be **negative**, when a path may use **at most k edges**, when you must find a **negative cycle**, or for inequalities like `x - y <= c`.
- **Relax** the edge `u -> v` with weight `w`: if `dist[u] + w < dist[v]`, set `dist[v] = dist[u] + w`.
- **Bellman-Ford:** relax every edge, and repeat this round `n - 1` times (`n` is the number of nodes).
- **Why n - 1:** a cheapest path never needs to repeat a node, so it has at most `n - 1` edges. After round `i`, every cheapest path of `i` edges is found.
- **Early stop:** if a round changes nothing, you are done.
- **Cost:** O(V * E) time and O(V) extra space (V nodes, E edges).
- **Negative cycle:** a loop whose weights add up to less than 0. If round number `n` can still improve something, there is one that the start can reach.
- **A negative cycle anywhere:** start with every `dist` equal to 0.
- **Find the cycle:** keep `parent`, take a node improved in round `n`, walk back `n` steps, then follow parents until you return.
- **At most k edges:** run exactly `k` rounds, and read from a **copy** of the previous round. "At most k stops" means `k + 1` edges.
- **SPFA:** keep a queue of nodes whose distance dropped, and relax only their edges. Often fast, but the worst case is still O(V * E).
- **Arbitrage:** use weight `-log(rate)`. A product above 1 becomes a negative cycle.
- **Difference constraints:** `x - y <= c` becomes the edge `y -> x` with weight `c`. A negative cycle means no solution.
- Never relax from a node whose distance is still "infinity", and use `long long`.

## How to recognize it

Ask these questions. If question 1 is yes, and at least one of questions 2 to 5 is yes, think of Bellman-Ford.

1. Can you see the problem as nodes joined by directed edges with a number on each edge? Or as a list of inequalities between two variables?
2. Can an edge be **negative** (a refund, a gain, a drop in height), while you want the cheapest path?
3. Is there a **limit on the number of edges**, such as "at most k stops"?
4. Do you need to know whether **a loop keeps gaining forever**?
5. Is every rule of the form "this value minus that value is at most (or at least) c"?

Then check the size. V * E (or k * E) basic steps must fit. About 10^7 is comfortable, and 10^9 is too slow.

| Words in the problem | What they tell you |
|---|---|
| "weights may be negative", "some roads pay you" | Bellman-Ford, because Dijkstra can be wrong |
| "detect a negative cycle", "can the cost drop without limit" | Run one extra round |
| "print the loop", "which trades make the profit" | Parent array, then walk back to the cycle |
| "at most k stops", "no more than k flights", "within k moves", with costs | k rounds with a copy |
| "exactly k edges" | k rounds, and each round starts from all infinity |
| "exchange rates", "arbitrage", "end with more money than you started with" | Weight `-log(rate)`, then look for a negative cycle |
| "B starts at least 3 days after A", "at most 5 apart" | Difference constraints |
| "is there a timetable that satisfies all the rules" | Difference constraints. No solution exactly when there is a negative cycle |
| "each interval [l, r] must contain at least c chosen points" | Difference constraints on prefix counts |
| "smallest average cost per step of a repeating loop" | [Minimum mean cycle](#8-advanced-note-karps-minimum-mean-cycle) |

```mermaid
flowchart TD
    A["Cheapest path in a weighted graph"] --> B{"Limit on the number of edges?"}
    B -->|"Yes"| C["Bellman-Ford with k rounds"]
    B -->|"No"| D{"Any negative weight?"}
    D -->|"No"| E["BFS, 0-1 BFS or Dijkstra"]
    D -->|"Yes"| F{"Is the graph a DAG (no directed cycle)?"}
    F -->|"Yes"| G["DP in topological order"]
    F -->|"No"| H{"All pairs, with a small number of nodes?"}
    H -->|"Yes"| I["Floyd-Warshall"]
    H -->|"No"| J["Bellman-Ford or SPFA"]
```

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| No negative weight and no edge limit | [Dijkstra](08-dijkstra.md) | O(E log V) is much faster than O(V * E). |
| Every edge costs the same, or only 0 and 1 | [BFS or 0-1 BFS](04-bfs-shortest-path-patterns.md) | A queue or a deque already gives O(V + E). |
| Negative weights, but no directed cycle | DP in [topological order](06-topological-sort.md) | Each edge is relaxed once, in O(V + E). |
| Distances between **all pairs**, about 400 nodes or fewer | [Floyd-Warshall](10-floyd-warshall-and-all-pairs.md) | Three short loops in O(V^3). |
| **Longest** path with no repeated node, in a graph with cycles | [Bitmask DP](../09-dynamic-programming/12-bitmask-dp.md) for tiny V | This is NP-hard (no fast algorithm is known). Flipping the signs makes negative cycles, and Bellman-Ford cannot forbid repeated nodes. |
| Connect all nodes at the smallest total cost | [Minimum spanning tree](11-minimum-spanning-tree.md) | You want a cheap set of edges, not paths from a start. |
| Rules are only "A before B", with no numbers | [Topological sort](06-topological-sort.md) | Order is enough. There is nothing to add up. |
| Ratios that never contradict each other: "a / b = 2, what is a / c?" | [DFS](02-bfs-and-dfs.md) or [union-find](07-union-find.md) | Every path gives the same ratio, so any path will do. |
| Rules with three variables, such as `x - y + z <= c` | Another idea (greedy, DP or linear programming) | One edge can only link two variables. |

## 1. The idea in plain English

Think of friends who pass on travel prices. Each friend writes down the best price they know for reaching their own town. One tells you: "I can reach my town for 40, and the bus from my town to yours costs 5." You check whether 45 beats your number. If it does, you replace it. Nobody needs a plan about who speaks first. If everyone keeps talking for enough rounds, every number becomes the best one.

That single check is called **relaxing** an edge. For an edge from `u` to `v` with weight `w`:

```cpp snippet
if (dist[u] != INF && dist[u] + w < dist[v]) {
    dist[v] = dist[u] + w;  // going through u is cheaper than anything seen before
    parent[v] = u;          // only needed if you want the path itself
}
```

`dist[v]` is the best cost found **so far** from the start to `v`. It begins at infinity (here `INF`, a huge number), except `dist[start] = 0`. It only goes down. It is always the cost of a real route, so it never goes below the true answer (when a true answer exists).

A tiny example:

```text
        4            -3           2
   0 --------> 1 --------> 2 --------> 3
    \                      ^
     \_________5__________/
```

Say `dist[1]` is 4 and `dist[2]` is 5, from the two edges out of node 0. Relaxing `1 -> 2` offers `4 + (-3) = 1`. That is below 5, so `dist[2]` becomes 1.

Dijkstra and Bellman-Ford both relax edges. They differ in the **order**. [Dijkstra](08-dijkstra.md) picks the closest node and treats it as final, which is only safe with no negative weights. Bellman-Ford trusts nothing early. It relaxes **every** edge, again and again.

## 2. Bellman-Ford: relax everything, n - 1 times

Here is the graph above, with its edges stored in an unlucky order:

```text
e1: 2 -> 3 (2)     e2: 1 -> 2 (-3)     e3: 0 -> 1 (4)     e4: 0 -> 2 (5)
```

One **round** relaxes e1, e2, e3, e4, once each. The start is node 0, and `-` means infinity.

| After | dist[0] | dist[1] | dist[2] | dist[3] | What changed |
|---|---|---|---|---|---|
| start | 0 | - | - | - | |
| round 1 | 0 | 4 | 5 | - | e3 sets node 1, e4 sets node 2. e1 and e2 came too early. |
| round 2 | 0 | 4 | 1 | 7 | e1: 5 + 2 = 7. Then e2: 4 - 3 = 1 |
| round 3 | 0 | 4 | 1 | 3 | e1: 1 + 2 = 3 |

There are 4 nodes, and we needed 3 rounds. The cheapest path to node 3 is 0, 1, 2, 3. It has 3 edges, and the unlucky order revealed one of them per round.

### Why n - 1 rounds are enough

Suppose no negative cycle can be reached from the start.

1. **A cheapest path needs no repeated node.** If a route visits a node twice, the part in between is a loop with total 0 or more. Cutting it out does not make the route more expensive.
2. So some cheapest path to every reachable node has at most `n - 1` edges.
3. **After round `i`, `dist[v]` is at most the cost of every route to `v` with `i` edges or fewer.** This is true for `i = 0`. Say it is true after round `i - 1`. Take a route with at most `i` edges that ends with the edge `u -> v`. Before round `i`, `dist[u]` is already at most the cost of the route up to `u`. Round `i` relaxes `u -> v`, so `dist[v]` becomes at most the whole cost.
4. So after round `n - 1`, every `dist[v]` is the true cheapest cost.

A good edge order can finish much sooner. If a whole round changes nothing, the next round would see the same numbers, so you can **stop early**.

**Cost:** at most `n - 1` rounds of E edges, so O(V * E) time. The extra space is O(V) for `dist`, on top of the edge list.

The simplest input is a plain edge list. You do not need an adjacency list (a list of neighbours for each node). The full program is [P1](#p1-bellman-ford-with-negative-cycle-detection-classic-medium).

## 3. Negative edges and negative cycles

A **negative edge** is fine for Bellman-Ford. It only [breaks Dijkstra](08-dijkstra.md), which finishes nodes too early.

A **negative cycle** is a loop whose weights add up to less than 0:

```text
   S ----> A ---- 2 ----> B
           ^              |
           |              | -4
           |              v
           +----- 1 ----- C          one lap: 2 - 4 + 1 = -1
```

Every lap makes the cost 1 smaller. So A, B, C and everything after them have **no cheapest cost**. The code must report this.

### Detecting it: one more round

Run the `n - 1` rounds. Then check every edge once more. **Some edge can still be relaxed exactly when the start can reach a negative cycle.**

- **If an edge can still be relaxed, there is a negative cycle.** Without one, section 2 shows that all distances are already final, so nothing could improve.
- **If there is a reachable negative cycle, some edge on it can still be relaxed.** Suppose none can. After `n - 1` rounds every node of the cycle has a real distance, because the start can reach it by at most `n - 1` edges. So `dist[v] <= dist[u] + w` for every edge of the cycle. Add these lines up. Each node of the cycle appears once on the left and once on the right, so the `dist` values cancel. What remains is `0 <= sum of the weights`. That contradicts the negative sum.

### Which nodes lose their answer?

Take the end `v` of every edge `u -> v` that can still be relaxed. Then walk (with BFS or DFS) to everything reachable from those ends. These are exactly the nodes with cost "minus infinity".

- Such a `v` can be reached cheaper than by any route of `n - 1` edges or fewer. So that cheaper route repeats a node, and one of its loops is negative (if no loop were, cutting them all out would leave a short route that costs no more). You can lap that loop forever and then continue to `v`.
- Every reachable negative cycle contains such an edge (shown above). So the walk covers everything after every negative cycle.

### Reachable from the start, or anywhere?

The test above only sees cycles that the start can reach, because you never relax an edge that leaves a node at infinity. To search the **whole graph**, start with `dist[v] = 0` for every node. This is the same as adding an extra **virtual node** with a 0-cost edge to everyone. Run `n` rounds. If round `n` still changes something, there is a negative cycle somewhere.

One warning. In an **undirected** graph, one negative edge is already a negative cycle: walk along it and back, again and again.

## 4. At most k edges: k rounds and a copy

"Find the cheapest route that uses at most k edges." Bellman-Ford fits well, because round `i` is about routes of `i` edges. But there is a trap.

```text
        1            1            1
   0 --------> 1 --------> 2 --------> 3
    \                                  ^
     \_______________9________________/
```

With at most 1 edge, the cost from 0 to 3 is 9. Now run **one** round the normal way, with the edges in the order 0->1, 1->2, 2->3, 0->3. `dist[1]` becomes 1. The next edge reads that new value, so `dist[2]` becomes 2. Then `dist[3]` becomes 3. One round just used a route of three edges.

The fix: each round **reads from the previous round** (`dist`) and **writes into a copy** (`next`). Then one round can add only one edge.

| After | dist[0] | dist[1] | dist[2] | dist[3] | Meaning |
|---|---|---|---|---|---|
| start | 0 | - | - | - | 0 edges |
| round 1 | 0 | 1 | - | 9 | at most 1 edge |
| round 2 | 0 | 1 | 2 | 9 | at most 2 edges |
| round 3 | 0 | 1 | 2 | 3 | at most 3 edges |

```cpp snippet
for (int round = 0; round < k; round++) {
    vector<long long> next = dist;  // "use fewer edges" stays allowed
    for (auto [u, v, w] : edges) {
        if (dist[u] != INF) next[v] = min(next[v], dist[u] + w);  // read old, write new
    }
    dist = next;
}
```

After `k` rounds, `dist[v]` is **exactly** the cheapest cost with at most `k` edges. A route of at most `i` edges is either a route of at most `i - 1` edges, or one such route plus a last edge. The code takes the minimum of these two cases. This is DP on the number of edges.

- **Exactly k edges:** start `next` as all infinity, not as a copy.
- **Negative cycles are harmless here**, because the edge limit stops the laps.
- **Cost:** O(k * (V + E)) time, because each round copies the array and scans the edges. O(V) extra space for two arrays.

## 5. SPFA: relax only what changed

Bellman-Ford wastes work. If `dist[u]` has not changed since you last relaxed its edges, relaxing them again does nothing.

**SPFA** (Shortest Path Faster Algorithm) is Bellman-Ford with a queue of nodes whose edges need another look.

1. Put the start in a queue.
2. Pop a node `u` and relax all edges out of `u`.
3. When `dist[v]` drops and `v` is not in the queue, push `v`.
4. Stop when the queue is empty. Then no edge can be relaxed.

On the graph of section 2:

| Pop | What happens | dist | Queue after |
|---|---|---|---|
| start | | `[0, -, -, -]` | `[0]` |
| 0 | node 1 gets 4, node 2 gets 5 | `[0, 4, 5, -]` | `[1, 2]` |
| 1 | node 2 drops to 1. It is already waiting | `[0, 4, 1, -]` | `[2]` |
| 2 | node 3 gets 3 | `[0, 4, 1, 3]` | `[3]` |
| 3 | no outgoing edges | `[0, 4, 1, 3]` | `[]` |

Four edge checks did the whole job. Three rounds of Bellman-Ford made twelve.

### The worst case is still O(V * E)

SPFA is often fast, but nothing guarantees it. Here is a bad graph. Node 0 has an edge to each node `i` with weight `2 * i`, listed from the largest `i` down. There is also a chain `i -> i + 1` with weight 1.

```text
0 -> 4 (8),  0 -> 3 (6),  0 -> 2 (4),  0 -> 1 (2)
1 -> 2 (1),  2 -> 3 (1),  3 -> 4 (1)

pops in order:   0 | 4 3 2 1 | 4 3 2 | 4 3 | 4        11 pops for 5 nodes
```

Each wave improves the far nodes by only 1, so they enter the queue again and again. With `n` nodes this graph causes `1 + n(n - 1) / 2` pops. It has only `2n - 3` edges, so the work grows like V * E. People try other queue orders, such as putting a promising node at the front of a deque. That helps on many inputs, but it gives no better guarantee. Some of these orders even have an exponential worst case, so use the plain queue unless you can prove more.

So in an interview, say: "SPFA is a practical speed-up of Bellman-Ford with the same worst case." If no weight is negative, use Dijkstra.

### Negative cycles in SPFA

With a negative cycle, the plain queue never empties. Keep `edgeCount[v]`: the number of edges on the route that gave the current `dist[v]`. **Report a negative cycle when `edgeCount[v]` reaches `n`.**

- A route with `n` edges repeats a node. Each relaxation is a strict improvement, so coming back to a node with a lower value means that the loop in between is negative.
- If a reachable negative cycle exists, the values keep falling forever. Only finitely many routes have fewer than `n` edges, so the count must reach `n`.

To search the whole graph, push **all** nodes at the start, each with distance 0.

## 6. Currency arbitrage: turning products into sums

**Arbitrage** means trading in a loop and ending with more money than you started with.

```text
USD -> EUR  rate 0.9       100 USD  ->  90 EUR
EUR -> GBP  rate 0.9        90 EUR  ->  81 GBP
GBP -> USD  rate 1.3        81 GBP  -> 105.3 USD      profit
```

You want a loop whose rates **multiply** to more than 1. Bellman-Ford **adds**. A logarithm turns one into the other, because `log(a * b) = log(a) + log(b)`.

```text
r1 * r2 * r3 > 1
log(r1) + log(r2) + log(r3) > 0
(-log(r1)) + (-log(r2)) + (-log(r3)) < 0
```

So give each edge the weight `-log(rate)`. Then **a profitable loop is exactly a negative cycle.**

| Edge | Rate | Weight `-ln(rate)` |
|---|---|---|
| USD -> EUR | 0.9 | 0.105 |
| EUR -> GBP | 0.9 | 0.105 |
| GBP -> USD | 1.3 | -0.262 |
| whole loop | 1.053 | -0.052 |

- **Floating point:** a loop that breaks even may add up to a tiny negative number instead of 0. Count an improvement only if it is larger than a small amount such as `1e-12`. A real gain that is about that small is then ignored too.
- **Without logs:** keep `best[v]`, start every value at 1, and relax with `best[u] * rate > best[v] * (1 + 1e-12)` (the same small margin). If round `n` still improves, there is arbitrage. It is the same algorithm with "multiply and maximize".
- **If no rate is above 1,** as with probabilities, `-log` is never negative. Then [Dijkstra](08-dijkstra.md) finds the best product.

The program is [P4](#p4-currency-arbitrage-detection-classic-medium).

## 7. Difference constraints

A **difference constraint** is a rule of the form `x - y <= c`: one variable is at most `c` more than another. For example, "task x starts at most 3 days after task y".

Look at the distances after Bellman-Ford finishes. No edge `u -> v` can be relaxed, so:

```text
dist[v] <= dist[u] + w        which is        dist[v] - dist[u] <= w
```

That has exactly the shape of a rule. So work backwards: **turn each rule `x - y <= c` into an edge `y -> x` with weight `c`.** The distances then obey all the rules.

| Rule | Same as | Edge or edges |
|---|---|---|
| `x - y <= c` | | `y -> x`, weight `c` |
| `x - y >= c` | `y - x <= -c` | `x -> y`, weight `-c` |
| `x - y = c` | both rules above | both edges |
| `x <= y` | `x - y <= 0` | `y -> x`, weight 0 |
| `x - y < c`, whole numbers | `x - y <= c - 1` | `y -> x`, weight `c - 1` |
| `x <= c` | `x - z <= c`, where `z` is a new "zero" variable | `z -> x`, weight `c`. Read the answer as `x - z` |

Solve it like this. Start every `dist` at 0 (the virtual node of section 3) and run `n` rounds, where `n` counts the variables.

- **Round `n` still changes something: there is no solution.** Add up the rules around the negative cycle. On the left every variable cancels. On the right is the negative sum. So the rules demand `0 <= a negative number`.
- **Otherwise `dist` is a solution,** because no edge can be relaxed.

A tiny example:

```text
x1 - x0 <= 3       edge 0 -> 1 (3)
x2 - x1 <= -2      edge 1 -> 2 (-2)
x0 - x2 <= 1       edge 2 -> 0 (1)

start           x = [ 0, 0,  0]
edge 1 -> 2     x = [ 0, 0, -2]
edge 2 -> 0     x = [-1, 0, -2]       every rule now holds
```

If the third rule were `x0 - x2 <= -2`, the loop would add up to `3 - 2 - 2 = -1`, and no values could satisfy all three.

**There are many solutions.** Adding 5 to every variable keeps all differences. Shortest and longest paths pick special ones:

- **Shortest paths** give the **largest** values. With the virtual node, they are the largest solution in which no value is above 0. The reason: adding the rules along any path shows that no valid solution can go higher.
- **Longest paths** give the **smallest** values. Write the rules as `x[v] >= x[u] + w`, relax with `max`, and start at 0. This gives the smallest solution with no value below 0. Now a **positive** cycle means "no solution".

**Prefix counts** are a common hidden form. Let `P[i]` be how many of the positions 1 to `i` you choose. "At least 2 chosen in positions l to r" is `P[r] - P[l-1] >= 2`. "Each position is chosen at most once" is `0 <= P[i] - P[i-1] <= 1`. [P7](#p7-minimum-time-to-complete-all-tasks-leetcode-2589-hard) uses exactly this.

## 8. Advanced note: Karp's minimum mean cycle

The **mean** of a cycle is its total weight divided by its number of edges. The task is to find the smallest mean over all cycles. Look for words such as "smallest average cost per step of a loop that repeats forever".

```text
0 -> 1 (2),  1 -> 0 (4)                 total 6, 2 edges, mean 3
1 -> 2 (1),  2 -> 3 (2),  3 -> 1 (3)    total 6, 3 edges, mean 2   <- smallest
```

There are two ways to find it.

- **Binary search on the mean `m`.** Subtract `m` from every weight. A cycle with mean below `m` exists exactly when this new graph has a negative cycle. See [binary search on the answer](../04-sorting-searching/07-binary-search-on-answer.md).
- **Karp's algorithm.** Let `d[k][v]` be the cheapest walk with exactly `k` edges that ends at `v`, starting anywhere. (A walk is a route that may repeat nodes.) With `n` nodes, the answer is the minimum, over `v`, of the maximum, over `k < n`, of `(d[n][v] - d[k][v]) / (n - k)`. Skip any `d` that is infinity. It takes O(V * (V + E)) time (fill the table, then compare its rows) and O(V^2) space.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// edges are {from, to, weight}. Returns +infinity when the graph has no cycle.
double minimumMeanCycle(int n, const vector<array<int, 3>>& edges) {
    const long long INF = LLONG_MAX / 4;
    vector<vector<long long>> d(n + 1, vector<long long>(n, INF));
    d[0].assign(n, 0);  // a walk with no edges may start at any node
    for (int k = 1; k <= n; k++) {
        for (auto [u, v, w] : edges) {
            if (d[k - 1][u] != INF) d[k][v] = min(d[k][v], d[k - 1][u] + w);
        }
    }
    double answer = numeric_limits<double>::infinity();
    for (int v = 0; v < n; v++) {
        if (d[n][v] == INF) continue;
        double worst = -numeric_limits<double>::infinity();
        for (int k = 0; k < n; k++) {
            if (d[k][v] != INF) worst = max(worst, double(d[n][v] - d[k][v]) / (n - k));
        }
        answer = min(answer, worst);
    }
    return answer;
}

int main() {
    assert(fabs(minimumMeanCycle(4, {{0, 1, 2}, {1, 0, 4}, {1, 2, 1}, {2, 3, 2}, {3, 1, 3}}) - 2.0) < 1e-9);
    assert(isinf(minimumMeanCycle(3, {{0, 1, 5}, {1, 2, 5}})));        // no cycle
    assert(fabs(minimumMeanCycle(2, {{1, 1, -3}}) - (-3.0)) < 1e-9);   // negative self-loop
    // two separate cycles with means 1.5 and 5
    assert(fabs(minimumMeanCycle(4, {{0, 1, 1}, {1, 0, 2}, {2, 3, 5}, {3, 2, 5}}) - 1.5) < 1e-9);
    cout << "All tests passed\n";
}
```

## 9. Solved problems

In dry runs, `-` means infinity (not reached yet).

### P1. Bellman-Ford With Negative Cycle Detection (Classic, Medium)

**Problem:** You get `n` nodes, directed edges with weights that may be negative, and a start node. Return the cheapest cost to every node. Mark the nodes that cannot be reached, and the nodes whose cost can drop without limit.

**Example:** with 5 nodes and the edges `2->3 (2)`, `1->2 (-3)`, `0->1 (4)`, `0->2 (5)`, the answer from node 0 is `[0, 4, 1, 3, unreachable]`. Add the edge `3->1 (-1)`. Now the loop 1, 2, 3 adds up to -2, so nodes 1, 2 and 3 have no minimum.

**Pattern:** Bellman-Ford

**How to recognize it:** There are negative weights, and the task asks you to report a cost that "can be made as small as you like". Dijkstra cannot do either.

**Brute force:** Try every route with no repeated node. The number of routes grows exponentially, and this still misses what the loops do.

**Key idea:** Run `n - 1` rounds. Then every edge that can still be relaxed points into trouble. Everything reachable from its end has no minimum.

**Dry run:** with the extra edge `3->1 (-1)`, taken last in each round.

| After | dist[0] | dist[1] | dist[2] | dist[3] | dist[4] |
|---|---|---|---|---|---|
| start | 0 | - | - | - | - |
| round 1 | 0 | 4 | 5 | - | - |
| round 2 | 0 | 4 | 1 | 7 | - |
| round 3 | 0 | 2 | 1 | 3 | - |
| round 4 | 0 | 2 | -1 | 3 | - |

The check finds that `2->3` can still be relaxed: -1 + 2 = 1 is below 3. So node 3 is marked. The walk from node 3 then marks nodes 1 and 2.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Edge { int from, to; long long weight; };
const long long UNREACHABLE = LLONG_MAX;
const long long NO_MINIMUM = LLONG_MIN;

// Assumes that n * (number of edges) * |weight| fits in long long.
vector<long long> bellmanFord(int n, const vector<Edge>& edges, int start) {
    vector<long long> dist(n, UNREACHABLE);
    dist[start] = 0;
    auto canRelax = [&](const Edge& e) {
        // the first test stops "infinity plus a negative number" from looking like a real route
        return dist[e.from] != UNREACHABLE && dist[e.from] + e.weight < dist[e.to];
    };
    for (int round = 1; round < n; round++) {
        bool changed = false;
        for (const Edge& e : edges) {
            if (canRelax(e)) {
                dist[e.to] = dist[e.from] + e.weight;
                changed = true;
            }
        }
        if (!changed) break;  // a later round would see the same numbers
    }

    vector<vector<int>> graph(n);
    vector<char> marked(n, 0);
    queue<int> todo;
    auto mark = [&](int v) {
        if (!marked[v]) { marked[v] = 1; todo.push(v); }
    };
    for (const Edge& e : edges) {
        graph[e.from].push_back(e.to);
        if (canRelax(e)) mark(e.to);  // test only, dist must not change any more
    }
    while (!todo.empty()) {
        int u = todo.front();
        todo.pop();
        for (int v : graph[u]) mark(v);
    }
    for (int v = 0; v < n; v++) {
        if (marked[v]) dist[v] = NO_MINIMUM;
    }
    return dist;
}

int main() {
    const long long U = UNREACHABLE, M = NO_MINIMUM;
    vector<Edge> edges = {{2, 3, 2}, {1, 2, -3}, {0, 1, 4}, {0, 2, 5}};
    assert((bellmanFord(5, edges, 0) == vector<long long>{0, 4, 1, 3, U}));
    edges.push_back({3, 1, -1});
    assert((bellmanFord(5, edges, 0) == vector<long long>{0, M, M, M, U}));
    assert((bellmanFord(1, {}, 0) == vector<long long>{0}));
    assert((bellmanFord(1, {{0, 0, -1}}, 0) == vector<long long>{M}));  // negative self-loop
    // a negative loop that the start cannot reach changes nothing
    assert((bellmanFord(3, {{1, 2, -5}, {2, 1, 1}}, 0) == vector<long long>{0, U, U}));
    // node 2 is not on the loop at node 1, but it comes after it
    assert((bellmanFord(3, {{0, 1, 1}, {1, 1, -1}, {1, 2, 7}}, 0) == vector<long long>{0, M, M}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(V * E) time for at most `V - 1` rounds over all edges, plus O(V + E) for the walk. O(V + E) space, because the walk builds a neighbour list and a queue.

**Edge cases:** one node; unreachable nodes; a negative self-loop; a negative loop that the start cannot reach.

**Follow-up:** "I only need yes or no." Stop after the check: any edge that can still be relaxed means yes.

### P2. Cheapest Flights Within K Stops ([LeetCode 787](https://leetcode.com/problems/cheapest-flights-within-k-stops/), Medium)

**Problem:** Cities `0` to `n - 1` are joined by one-way flights `[from, to, price]` with positive prices. Return the cheapest price from `src` to `dst` with at most `k` stops in between, or -1.

**Example:** `flights = [[0,1,100],[1,2,100],[2,3,100],[0,2,500]]`, `src = 0`, `dst = 3`, `k = 1` gives `600`, by the route 0, 2, 3. The route 0, 1, 2, 3 costs 300 but has two stops.

**Pattern:** Bellman-Ford

**How to recognize it:** "Cheapest" plus "at most k stops". The second limit counts edges. At most `k` stops means at most `k + 1` flights.

**Brute force:** DFS over all routes of at most `k + 1` flights. With many flights it walks up to about n^(k+1) routes.

**Key idea:** Run exactly `k + 1` rounds, and read from the previous round only ([section 4](#4-at-most-k-edges-k-rounds-and-a-copy)).

**Dry run:** the example, with `k = 1`, so 2 rounds.

| After | city 0 | city 1 | city 2 | city 3 |
|---|---|---|---|---|
| start | 0 | - | - | - |
| round 1 | 0 | 100 | 500 | - |
| round 2 | 0 | 100 | 200 | 600 |

In round 2, city 3 reads the **old** price of city 2, which is 500. The new price 200 already uses two flights.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int findCheapestPrice(int n, vector<vector<int>>& flights, int src, int dst, int k) {
        vector<int> dist(n, INT_MAX);
        dist[src] = 0;
        for (int round = 0; round <= k; round++) {  // k stops means k + 1 flights
            vector<int> next = dist;
            for (const vector<int>& f : flights) {
                if (dist[f[0]] != INT_MAX) next[f[1]] = min(next[f[1]], dist[f[0]] + f[2]);
            }
            dist = next;
        }
        return dist[dst] == INT_MAX ? -1 : dist[dst];
    }
};

int main() {
    Solution solution;
    vector<vector<int>> flights = {{0, 1, 100}, {1, 2, 100}, {2, 3, 100}, {0, 2, 500}};
    assert(solution.findCheapestPrice(4, flights, 0, 3, 1) == 600);  // in place would say 300
    assert(solution.findCheapestPrice(4, flights, 0, 3, 2) == 300);
    assert(solution.findCheapestPrice(4, flights, 0, 3, 0) == -1);   // no direct flight
    vector<vector<int>> none;
    assert(solution.findCheapestPrice(2, none, 0, 1, 1) == -1);
    cout << "All tests passed\n";
}
```

**Complexity:** O((k + 1) * (n + E)) time, one copy and one scan of the flights per round. O(n) space for two arrays. `int` is enough here: LeetCode has `n <= 100`, `k < n` and prices up to 10,000.

**Edge cases:** `k = 0` allows only a direct flight; no flights at all; a cheaper route with too many stops.

**Follow-up:** "Can Dijkstra do it?" Not with one number per city, because the cheapest way to reach a city may use too many flights. Keep the state (city, flights used), as in [Dijkstra with extra state](08-dijkstra.md).

### P3. SPFA (Classic, Medium)

**Problem:** Compute cheapest costs from a start node, with negative weights allowed, using a queue. Return false if the start can reach a negative cycle.

**Example:** the graph `0->1 (4)`, `0->2 (5)`, `1->2 (-3)`, `2->3 (2)` gives `[0, 4, 1, 3]`. The dry run is in [section 5](#5-spfa-relax-only-what-changed).

**Pattern:** Bellman-Ford

**How to recognize it:** "Negative weights allowed" rules out Dijkstra, and there is no limit on the number of edges. "Using a queue" asks for the version that skips edges whose start node did not change.

**Brute force:** Plain Bellman-Ford. It costs O(V * E) and scans every edge in every round.

**Key idea:** Only a node whose distance dropped can improve its neighbours. Queue those nodes, and never queue a node twice at the same time. Count the edges of each route to catch negative cycles.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

using Graph = vector<vector<pair<int, int>>>;  // graph[u] holds {neighbour, weight}

// false: the start reaches a negative cycle. true: dist holds the cheapest costs.
bool spfa(const Graph& graph, int start, vector<long long>& dist) {
    int n = (int)graph.size();
    dist.assign(n, LLONG_MAX);
    vector<int> edgeCount(n, 0);
    vector<char> inQueue(n, 0);
    queue<int> waiting;
    dist[start] = 0;
    waiting.push(start);
    inQueue[start] = 1;
    while (!waiting.empty()) {
        int u = waiting.front();
        waiting.pop();
        inQueue[u] = 0;  // if dist[u] drops later, u must be able to enter again
        for (auto [v, w] : graph[u]) {
            if (dist[u] + w >= dist[v]) continue;
            dist[v] = dist[u] + w;
            edgeCount[v] = edgeCount[u] + 1;
            if (edgeCount[v] >= n) return false;  // n edges must repeat a node
            if (!inQueue[v]) {
                waiting.push(v);
                inQueue[v] = 1;
            }
        }
    }
    return true;
}

// The slow and simple model for the random test.
bool slowBellmanFord(const Graph& graph, int start, vector<long long>& dist) {
    int n = (int)graph.size();
    dist.assign(n, LLONG_MAX);
    dist[start] = 0;
    bool changed = true;
    for (int round = 0; round < n && changed; round++) {
        changed = false;
        for (int u = 0; u < n; u++) {
            for (auto [v, w] : graph[u]) {
                if (dist[u] != LLONG_MAX && dist[u] + w < dist[v]) {
                    dist[v] = dist[u] + w;
                    changed = true;
                }
            }
        }
    }
    return !changed;  // still changing in round n means a negative cycle
}

int main() {
    vector<long long> dist;
    Graph graph = {{{1, 4}, {2, 5}}, {{2, -3}}, {{3, 2}}, {}};
    assert(spfa(graph, 0, dist));
    assert((dist == vector<long long>{0, 4, 1, 3}));
    assert(spfa(Graph(1), 0, dist) && dist[0] == 0);
    assert(!spfa(Graph{{{0, -1}}}, 0, dist));                  // negative self-loop
    assert(spfa(Graph{{{1, 2}}, {{0, -2}}}, 0, dist));         // a loop of total 0 is fine
    assert(!spfa(Graph{{{1, 2}}, {{2, 1}}, {{1, -2}}}, 0, dist));

    mt19937 random(7);
    for (int test = 0; test < 3000; test++) {
        int n = 1 + random() % 6;
        Graph g(n);
        int m = random() % 10;
        for (int i = 0; i < m; i++) {
            int u = random() % n, v = random() % n;
            g[u].push_back({v, (int)(random() % 12) - 3});
        }
        vector<long long> fast, slow;
        bool ok = spfa(g, 0, fast);
        assert(ok == slowBellmanFord(g, 0, slow));
        if (ok) assert(fast == slow);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(V * E) time in the worst case, as [section 5](#5-spfa-relax-only-what-changed) shows. It is often much faster. O(V) extra space for the arrays and the queue.

**Edge cases:** one node; a negative self-loop; a loop of total exactly 0, which is not a negative cycle.

**Follow-up:** "Why is `dist[u]` never infinity inside the loop?" A node enters the queue only after it gets a real distance.

### P4. Currency Arbitrage Detection (Classic, Medium)

**Problem:** There are `n >= 1` currencies and a list of one-way rates: 1 unit of `from` buys `rate > 0` units of `to`. Is there a loop of trades that ends with more money than it started with?

**Example:** rates `0->1 (0.9)`, `1->2 (0.9)`, `2->0 (1.3)` give true, because 0.9 * 0.9 * 1.3 = 1.053. With 1.2 as the last rate, the product is 0.972, so false.

**Pattern:** Bellman-Ford

**How to recognize it:** "Exchange rates", a loop, and a gain. The values multiply along a route, and you ask whether a loop can grow forever.

**Brute force:** Multiply the rates around every simple cycle (a loop with no repeated node). The number of cycles grows exponentially.

**Key idea:** Use the weight `-log(rate)` and search the whole graph for a negative cycle.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Rate { int from, to; double rate; };

bool hasArbitrage(int n, const vector<Rate>& rates) {
    const double EPS = 1e-12;      // ignore "gains" that are only rounding noise
    vector<double> dist(n, 0.0);   // all zeros: a loop in any part of the graph counts
    for (int round = 0; round < n; round++) {
        bool changed = false;
        for (const Rate& r : rates) {
            double candidate = dist[r.from] - log(r.rate);
            if (candidate < dist[r.to] - EPS) {
                dist[r.to] = candidate;
                changed = true;
            }
        }
        if (!changed) return false;
    }
    return true;  // round n still improved something
}

int main() {
    assert(hasArbitrage(3, {{0, 1, 0.9}, {1, 2, 0.9}, {2, 0, 1.3}}));
    assert(!hasArbitrage(3, {{0, 1, 0.9}, {1, 2, 0.9}, {2, 0, 1.2}}));
    assert(!hasArbitrage(1, {}));
    assert(!hasArbitrage(2, {{0, 1, 3.0}, {1, 0, 1.0 / 3.0}}));     // breaks even
    assert(hasArbitrage(4, {{0, 1, 0.5}, {2, 3, 2.0}, {3, 2, 0.6}}));  // loop away from node 0
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * E) time for at most `n` rounds over E rates. O(n) extra space.

**Edge cases:** a loop that breaks even; a profitable loop that currency 0 cannot reach; no rates at all.

**Follow-up:** "Show me the trades." Keep a parent for each currency and recover the loop, as in P5.

### P5. Find the Negative Cycle Itself (Classic, Hard)

**Problem:** Given a directed weighted graph with at least one node, return the nodes of any one negative cycle, in travel order. Return an empty list if there is none.

**Example:** the edges `0->1 (1)`, `1->2 (2)`, `2->3 (-4)`, `3->1 (1)`, `3->4 (5)` give `[3, 1, 2]`, which means 3, 1, 2 and back to 3. The total is 1 + 2 - 4 = -1. Any rotation names the same loop.

**Pattern:** Bellman-Ford, Cycle detection

**How to recognize it:** The task does not stop at "is there a negative cycle". It asks which nodes form it, such as which trades make the profit.

**Brute force:** List all simple cycles and add up each one. Exponential.

**Key idea:** Start every distance at 0 and keep `parent`. Take a node improved in round `n`. Walk back `n` parent steps, which puts you on a loop. Then follow parents until you return.

**Dry run:** the example. Each row shows `dist` after one full round.

| After | dist[0] | dist[1] | dist[2] | dist[3] | dist[4] |
|---|---|---|---|---|---|
| start | 0 | 0 | 0 | 0 | 0 |
| round 1 | 0 | -3 | 0 | -4 | 0 |
| round 2 | 0 | -4 | -1 | -5 | 0 |
| round 3 | 0 | -5 | -2 | -6 | -1 |
| round 4 | 0 | -6 | -3 | -7 | -2 |
| round 5 | 0 | -7 | -4 | -8 | -3 |

Round 5 is round `n`, and the last node it improves is 4. The parents are `1 <- 3`, `2 <- 1`, `3 <- 2`, `4 <- 3`. Node 4 is **not** on the loop. Five steps back from 4 visit 3, 2, 1, 3, 2. From node 2 the parents give 2, 1, 3. Reversed, that is `[3, 1, 2]`.

**Why it works:**

1. **The parent chain of that node never ends.** If it ended, it would be a simple route (no repeated node) of at most `n - 1` edges. Its first node still has 0, and every later node has at least its parent's `dist` plus the edge weight. So `dist` of the node would be at least the cost of the route. But after `n - 1` rounds, `dist` was already no higher than every such route, and round `n` lowered it more. So the chain runs into a loop, and `n` steps are enough to be inside it.
2. **A loop of parents is always negative.** Look at the loop edge that was set last. Just before, it was a strict improvement: `dist[v] > dist[u] + w`. The other loop edges had `dist[v] >= dist[u] + w`. Adding all lines cancels the distances and leaves `0 > total weight`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Edge { int from, to; long long weight; };

vector<int> findNegativeCycle(int n, const vector<Edge>& edges) {
    vector<long long> dist(n, 0);  // zeros: every node is a start
    vector<int> parent(n, -1);
    int improved = -1;
    for (int round = 0; round < n; round++) {
        improved = -1;
        for (const Edge& e : edges) {
            if (dist[e.from] + e.weight < dist[e.to]) {
                dist[e.to] = dist[e.from] + e.weight;
                parent[e.to] = e.from;
                improved = e.to;
            }
        }
        if (improved == -1) return {};
    }
    // the improved node may only hang behind the loop, so walk back into it
    for (int step = 0; step < n; step++) improved = parent[improved];
    vector<int> cycle = {improved};
    for (int v = parent[improved]; v != improved; v = parent[v]) cycle.push_back(v);
    reverse(cycle.begin(), cycle.end());  // parents point backwards
    return cycle;
}

// True if the list is a real loop in the graph with a negative total.
bool isNegativeCycle(const vector<int>& cycle, const vector<Edge>& edges) {
    long long total = 0;
    for (int i = 0; i < (int)cycle.size(); i++) {
        int u = cycle[i], v = cycle[(i + 1) % cycle.size()];
        long long cheapest = LLONG_MAX;
        for (const Edge& e : edges) {
            if (e.from == u && e.to == v) cheapest = min(cheapest, e.weight);
        }
        if (cheapest == LLONG_MAX) return false;
        total += cheapest;
    }
    return !cycle.empty() && total < 0;
}

int main() {
    vector<Edge> edges = {{0, 1, 1}, {1, 2, 2}, {2, 3, -4}, {3, 1, 1}, {3, 4, 5}};
    assert((findNegativeCycle(5, edges) == vector<int>{3, 1, 2}));
    assert(findNegativeCycle(2, {{0, 1, -5}, {1, 0, 5}}).empty());   // total 0
    assert((findNegativeCycle(1, {{0, 0, -2}}) == vector<int>{0}));  // self-loop
    assert(findNegativeCycle(3, {}).empty());
    vector<Edge> far = {{0, 1, 3}, {2, 3, 1}, {3, 2, -2}};           // not reachable from node 0
    assert(isNegativeCycle(findNegativeCycle(4, far), far));
    cout << "All tests passed\n";
}
```

**Complexity:** O(V * E) time for `n` rounds, plus O(V) to walk the parents. O(V) extra space.

**Edge cases:** a self-loop; a loop of total 0; a loop in a part of the graph that node 0 cannot reach.

**Follow-up:** "Only loops that the start can reach?" Start with infinity everywhere except the start, and skip edges from infinite nodes.

### P6. System of Difference Constraints (Classic, Hard)

**Problem:** There are `n >= 1` variables and rules `{a, b, c}`, each meaning `x[a] - x[b] <= c`. Return values that satisfy all rules, or report that none exist.

**Example:** three tasks have start days. Task 1 starts at least 2 days after task 0. Task 2 starts at least 3 days after task 1, and at most 7 days after task 0. One answer is days `0, 2, 5`.

**Pattern:** Difference constraints

**How to recognize it:** Every rule compares **two** unknowns by their difference: "at least", "at most", "exactly" so many apart. You want any valid assignment, or proof that there is none.

**Brute force:** Try every combination of values from a range of size R. That is R^n combinations, each checked against all the rules.

**Key idea:** Each rule is an edge `b -> a` with weight `c`. Shortest distances from a virtual start (all zeros) satisfy every rule. A negative cycle means the rules contradict each other.

**Dry run:** rewrite the rules as `x0 - x1 <= -2`, `x1 - x2 <= -3` and `x2 - x0 <= 7`.

| After | x0 | x1 | x2 | Note |
|---|---|---|---|---|
| start | 0 | 0 | 0 | |
| round 1 | -2 | -3 | 0 | edge 0 -> 2 offers -2 + 7 = 5, no gain |
| round 2 | -5 | -3 | 0 | x0 = x1 - 2 |
| round 3 | -5 | -3 | 0 | nothing changed, stop |

Adding 5 to all three gives `0, 2, 5`. If task 2 had to start at most 4 days after task 0, the loop would be `-2 - 3 + 4 = -1`: no solution.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Rule { int a, b; long long c; };  // x[a] - x[b] <= c

bool solveConstraints(int n, const vector<Rule>& rules, vector<long long>& x) {
    x.assign(n, 0);
    for (int round = 0; round < n; round++) {
        bool changed = false;
        for (const Rule& r : rules) {
            if (x[r.b] + r.c < x[r.a]) {  // edge b -> a: lower x[a] until the rule holds
                x[r.a] = x[r.b] + r.c;
                changed = true;
            }
        }
        if (!changed) return true;
    }
    return false;  // negative cycle
}

bool satisfies(const vector<long long>& x, const vector<Rule>& rules) {
    for (const Rule& r : rules) {
        if (x[r.a] - x[r.b] > r.c) return false;
    }
    return true;
}

int main() {
    vector<long long> x;
    vector<Rule> rules = {{0, 1, -2}, {1, 2, -3}, {2, 0, 7}};
    assert(solveConstraints(3, rules, x) && satisfies(x, rules));
    assert((x == vector<long long>{-5, -3, 0}));
    rules[2].c = 4;
    assert(!solveConstraints(3, rules, x));
    assert(solveConstraints(1, {}, x) && x[0] == 0);
    assert(!solveConstraints(1, {{0, 0, -1}}, x));  // x0 - x0 <= -1 is impossible
    vector<Rule> equal = {{0, 1, 4}, {1, 0, -4}};   // x0 - x1 = 4
    assert(solveConstraints(2, equal, x) && x[0] - x[1] == 4);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * m) time for `m` rules, at most `n` rounds. O(n) extra space.

**Edge cases:** no rules; equality, which is two rules; a variable that appears in no rule; a rule of a variable against itself.

**Follow-up:** "Give the earliest non-negative start days." Use `>=` rules, start at 0 and take longest paths, as in [section 7](#7-difference-constraints).

### P7. Minimum Time to Complete All Tasks ([LeetCode 2589](https://leetcode.com/problems/minimum-time-to-complete-all-tasks/), Hard)

**Problem:** Task `[start, end, duration]` must run for `duration` seconds, not necessarily in a row, between seconds `start` and `end` inclusive. A computer can run any number of tasks at once. Return the fewest seconds it must be on. There are at most 2000 tasks, `1 <= start <= end <= 2000`, and `1 <= duration <= end - start + 1`.

**Example:** `[[1,3,2],[3,5,3]]` gives `4`. The second task needs seconds 3, 4 and 5. The first can share second 3 and needs one more.

**Pattern:** Difference constraints

**How to recognize it:** "At least `duration` chosen seconds inside each interval, and as few chosen seconds as possible." That is a prefix count rule, and the times are small (2000).

**Brute force:** Try every set of "on" seconds and check each task against it: 2^2000 sets.

**Key idea:** Let `P[t]` be the number of "on" seconds among 1 to `t`. The rules are:

- `P[t] >= P[t-1]`: a count never falls.
- `P[t-1] >= P[t] - 1`: one second adds at most 1.
- `P[end] >= P[start-1] + duration`: the task gets its seconds.

These are `>=` rules, so take **longest paths** from all zeros. That gives the smallest valid value of every `P`, so `P[last]` is the answer. A solution always exists (stay on all the time), so there is no positive cycle. `P[0]` stays 0, because some valid solution has `P[0] = 0` and no value below 0.

**Dry run:** the example. Each round goes forward over the count rules, then the tasks, then backward over the "at most 1" rules.

| After | P0 | P1 | P2 | P3 | P4 | P5 |
|---|---|---|---|---|---|---|
| start | 0 | 0 | 0 | 0 | 0 | 0 |
| round 1, tasks | 0 | 0 | 0 | 2 | 0 | 3 |
| round 1, backward | 0 | 0 | 1 | 2 | 2 | 3 |
| round 2, tasks | 0 | 0 | 1 | 2 | 2 | 4 |
| round 2, backward | 0 | 0 | 1 | 2 | 3 | 4 |

Round 3 changes nothing. The backward rule raised `P[2]` to 1, which then forced `P[5]` up to `1 + 3 = 4`. `P` rises at seconds 2, 3, 4 and 5.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int findMinimumTime(vector<vector<int>>& tasks) {
        int last = 0;
        for (const vector<int>& task : tasks) last = max(last, task[1]);
        vector<array<int, 3>> edges;  // {u, v, w} means P[v] >= P[u] + w
        // the order of the edges only changes how many rounds are needed
        for (int t = 1; t <= last; t++) edges.push_back({t - 1, t, 0});
        for (const vector<int>& task : tasks) edges.push_back({task[0] - 1, task[1], task[2]});
        for (int t = last; t >= 1; t--) edges.push_back({t, t - 1, -1});

        vector<int> p(last + 1, 0);
        bool changed = true;
        while (changed) {  // ends, because these rules always have a solution
            changed = false;
            for (auto [u, v, w] : edges) {
                if (p[u] + w > p[v]) {
                    p[v] = p[u] + w;
                    changed = true;
                }
            }
        }
        return p[last];
    }
};

int main() {
    Solution solution;
    vector<vector<int>> example = {{1, 3, 2}, {3, 5, 3}};
    assert(solution.findMinimumTime(example) == 4);
    vector<vector<int>> one = {{1, 1, 1}};
    assert(solution.findMinimumTime(one) == 1);
    vector<vector<int>> shared = {{2, 3, 1}, {4, 5, 1}, {1, 5, 2}};  // the long task reuses both
    assert(solution.findMinimumTime(shared) == 2);
    vector<vector<int>> apart = {{1, 2, 2}, {8, 9, 1}};
    assert(solution.findMinimumTime(apart) == 3);
    cout << "All tests passed\n";
}
```

**Complexity:** Let T be the last end time and n the number of tasks. There are T + 1 nodes and 2T + n edges. Bellman-Ford costs O(T * (T + n)) time in the worst case and O(T + n) space.

**Edge cases:** one task of one second; a task that needs its whole interval; tasks far apart.

**Follow-up:** "Is there a simpler way?" Yes, a [greedy](../06-recursion-backtracking-greedy/06-greedy-foundations.md) that most people code. Sort tasks by `end`. For each, count the seconds already on in its interval. Turn on the missing ones from `end` backwards, because late seconds help later tasks most. It costs O(n log n + n * T). The constraint method is worth knowing because it still works when you add rules such as "at most 5 on-seconds in this range". Such a rule can make the task impossible, so then you must also limit the rounds.

## Common pitfalls

1. **Relaxing from infinity.** `INF + (-5)` is below `INF`, so an unreachable node seems to be reached. Check `dist[u] != INF` first.
2. **`int` overflow.** `INT_MAX + w` overflows, and a negative cycle drives values far down. Use `long long` unless the limits prove that `int` is enough.
3. **Updating in place with an edge limit.** One round then uses many edges. Read from the old array and write into a copy.
4. **Mixing up stops and edges.** At most `k` stops means `k + 1` rounds.
5. **Missing a cycle that the start cannot reach.** To search the whole graph, start every distance at 0.
6. **A negative edge in an undirected graph.** It already forms a negative cycle, so "shortest walk" has no answer.
7. **Comparing doubles with no margin.** In arbitrage, rounding noise can look like a profit. Require an improvement larger than a small amount.
8. **Reversing a constraint edge.** `x - y <= c` is the edge from `y` to `x`. Check it against `dist[x] <= dist[y] + c`.

## Practice list

- [ ] [Network Delay Time](https://leetcode.com/problems/network-delay-time/) (LeetCode 743, Medium): solve it with Bellman-Ford and with SPFA, then compare with Dijkstra.
- [ ] [Find the City With the Smallest Number of Neighbors at a Threshold Distance](https://leetcode.com/problems/find-the-city-with-the-smallest-number-of-neighbors-at-a-threshold-distance/) (LeetCode 1334, Medium): run SPFA from every city and count the close ones.
- [ ] [Path with Maximum Probability](https://leetcode.com/problems/path-with-maximum-probability/) (LeetCode 1514, Medium): Bellman-Ford that multiplies and takes the maximum.
- [ ] [Evaluate Division](https://leetcode.com/problems/evaluate-division/) (LeetCode 399, Medium): looks like exchange rates, but the ratios never conflict, so one DFS is enough.
- [ ] [Minimum Cost to Reach City With Discounts](https://leetcode.com/problems/minimum-cost-to-reach-city-with-discounts/) (LeetCode 2093, Medium, Premium): the state is (city, discounts used).
- [ ] [Minimum Cost to Reach Destination in Time](https://leetcode.com/problems/minimum-cost-to-reach-destination-in-time/) (LeetCode 1928, Hard): rounds over the time used, much like rounds over edges.
- [ ] [Set Intersection Size At Least Two](https://leetcode.com/problems/set-intersection-size-at-least-two/) (LeetCode 757, Hard): write prefix count constraints on the interval endpoints only (coordinates reach 10^8), then look for the greedy.

## Interview questions

<details>
<summary><strong>Q1. Why does Bellman-Ford need n - 1 rounds?</strong></summary>

Without a negative cycle, some cheapest path repeats no node, so it has at most n - 1 edges. After round i, every distance is at most the cost of any path with up to i edges. So after n - 1 rounds all of them are final. If a round changes nothing, I can stop earlier.

</details>

<details>
<summary><strong>Q2. How do you detect a negative cycle, and why does that work?</strong></summary>

I check all edges once more after n - 1 rounds. If one can still be relaxed, distances are not final, which is only possible with a negative cycle. In the other direction, if no edge of a cycle could be relaxed, adding up those inequalities would show that its total is at least 0. So a reachable negative cycle always leaves such an edge.

</details>

<details>
<summary><strong>Q3. In "cheapest flights within k stops", why do you copy the array?</strong></summary>

Round i must mean "at most i flights". If I update in place, an edge can read a value that was written in the same round, so one round chains several flights. Reading from the previous round and writing into a copy adds at most one flight per round.

</details>

<details>
<summary><strong>Q4. Compare Dijkstra, Bellman-Ford and SPFA.</strong></summary>

Dijkstra is O((V + E) log V) but needs non-negative weights. Bellman-Ford is O(V * E), handles negative weights and reports negative cycles. SPFA is Bellman-Ford with a queue of changed nodes. It is often much faster, but its worst case is still O(V * E), so I would not promise more.

</details>

<details>
<summary><strong>Q5. How does a rule like x - y <= c become a graph problem?</strong></summary>

Shortest distances always satisfy dist[v] - dist[u] <= w for every edge u to v. So I add the edge y to x with weight c, and run Bellman-Ford with all distances starting at 0. The distances are a solution. If there is a negative cycle, adding its rules gives 0 <= a negative number, so no solution exists.

</details>

<details>
<summary><strong>Q6. Why use logarithms for arbitrage?</strong></summary>

A trade loop multiplies rates, but shortest paths add weights. The logarithm of a product is the sum of the logarithms. With weight -log(rate), a product above 1 becomes a total below 0, which is a negative cycle. I compare with a small margin because floating point numbers are not exact.

</details>
