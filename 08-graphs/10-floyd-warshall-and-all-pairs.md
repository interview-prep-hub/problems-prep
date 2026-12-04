# Floyd-Warshall and All-Pairs Paths

> **Level:** Intermediate · **Priority:** T1 · **Time:** 210 min · **Read first:** [Dijkstra's algorithm](08-dijkstra.md), [Bellman-Ford and SPFA](09-bellman-ford-and-spfa.md) · **Next:** [Minimum spanning trees](11-minimum-spanning-tree.md)

Floyd-Warshall finds the shortest path between **every pair** of nodes with three short loops. This chapter also shows the same loops answering "can I reach it?", and helps you pick the right shortest path algorithm for any problem.

## Quick revision

- **All pairs** means one answer for every pair (start, end). Store it in a table `dist[i][j]` with n rows and n columns, where n is the number of nodes.
- **Start:** `dist[i][i] = 0`, `dist[u][v]` = the cheapest direct edge, everything else infinity.
- **Loop:** `for k`, `for i`, `for j`: `dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j])`.
- **Meaning:** after the round for node k, `dist[i][j]` is the best path whose middle stops are only nodes handled so far.
- **`k` must be the outer loop.** With `i, j, k` order some answers stay too large.
- Time O(n^3), space O(n^2). It fits n up to a few hundred.
- Negative edges are fine. A **negative cycle** (a loop with a total below zero) exists exactly when some `dist[i][i] < 0` at the end.
- Never add to infinity: check both halves first.
- **Transitive closure** (who can reach whom): use `reach[i][j] |= reach[i][k] && reach[k][j]`.
- **Path:** keep `nxt[i][j]`, the node after i. When k improves a pair, copy `nxt[i][j] = nxt[i][k]`.
- **Johnson:** for all pairs on a sparse graph (few edges) with negative edges. One Bellman-Ford run gives each node a number `h`. The new weight `w + h[u] - h[v]` is never negative, so run Dijkstra from every node, then undo the shift.
- **Min-plus squaring** is a slower O(n^3 log n) method. Unlike Floyd-Warshall, it can limit the number of edges.

## How to recognize it

Ask these four questions. If all four answers are yes, use Floyd-Warshall.

1. Can you see the problem as nodes joined by edges? Nodes may be cities, letters, courses or currencies.
2. Do you need answers for **many different pairs**, not for one start?
3. Is the number of **nodes** small, up to a few hundred?
4. Can you glue two paths? The value from i through k to j must come from the value of i to k and the value of k to j.

| Words or shape in the problem | What they tell you |
|---|---|
| `n <= 100` nodes, with weighted edges | O(n^3) is about one million steps, so all pairs is cheap |
| "for each city, count the cities within distance t" | You need every pair |
| "answer queries `[u, v]`", many queries on one small graph | Build the table once, then each query is O(1) |
| "directly or indirectly", "is a a prerequisite of b" | Transitive closure |
| "change x into y at cost z, any number of times", with 26 letters | Letters are the nodes. The string may be long, but the graph is tiny |
| "replace substrings", ranges identical or disjoint | Rule strings are nodes, then DP (P6) |
| "smallest possible largest step between every two places" | Same loops with `max` in place of `+` |
| "negative values", with all pairs | Floyd-Warshall, or Johnson when edges are few |
| "stops open one by one, report distances after each" | Each new stop is one round of the `k` loop |
| "a new road is added, update the distances" | O(n^2) update for each new edge, see section 6 |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| One start, no negative edges | [Dijkstra](08-dijkstra.md) | You need one row of the table, not all of it. |
| One start, negative edges, or "at most k stops" | [Bellman-Ford](09-bellman-ford-and-spfa.md) | The `k` in Floyd-Warshall is a node number. It does not limit the number of stops. |
| All edges cost the same, and few edges | [BFS](04-bfs-shortest-path-patterns.md) from every node | O(n(n + E)) beats O(n^3) when E, the number of edges, is far below n^2. |
| Thousands of nodes or more, no negative edges | [Dijkstra](08-dijkstra.md) from the few nodes you need | n^3 is too slow, and for very large n even the table does not fit in memory. |
| Only "are u and v connected?", edges have no direction | [Union-Find](07-union-find.md) | Groups answer this almost for free. |
| "give any valid order of the courses" | [Topological sort](06-topological-sort.md) | You want an order, not a table of pairs. |
| Distances in a tree | [LCA and binary lifting](../12-advanced-data-structures/09-lca-and-binary-lifting.md) | A tree has exactly one path between two nodes, so there is nothing to minimize. LCA means lowest common ancestor. |
| Connect all nodes at the least total cost | [Minimum spanning tree](11-minimum-spanning-tree.md) | You choose a set of edges, not paths. |
| Longest path that never repeats a node | [Bitmask DP](../09-dynamic-programming/12-bitmask-dp.md) for tiny n | Gluing two best halves may repeat a node. |

## 1. The idea in plain English

Think of flights between a few airports. At first you may only fly direct. Then airport 0 opens for changing planes. Some trips get cheaper, because you can now go `i -> 0 -> j`. Then airport 1 opens too, and so on. When every airport is open for changes, your price table is final.

A tiny example with one-way flights:

```text
0 -> 1 costs 4
1 -> 2 costs 1
0 -> 2 costs 9

Only direct flights:     best 0 -> 2 is 9
Open 1 for changing:     0 -> 1 -> 2 costs 4 + 1 = 5, which is better
```

To open airport k, you ask one question for every pair `(i, j)`: is going through k cheaper than what I have now?

```text
dist[i][j] = min( dist[i][j],  dist[i][k] + dist[k][j] )
               keep the old     go to k, then from k
```

That one line, inside three loops, is the whole Floyd-Warshall algorithm.

## 2. The DP on intermediate nodes

An **intermediate node** is a node on a path that is not one of its two ends. In the path `3 -> 0 -> 1`, only 0 is intermediate.

**DP** (dynamic programming) means solving small versions of a question first, and building bigger answers from them. Here the version is limited by which intermediate nodes are allowed. The nodes are numbered 0 to n - 1.

**Definition:** `best(k, i, j)` is the cost of the cheapest path from i to j whose intermediate nodes are all smaller than k.

- **Base:** `best(0, i, j)` allows no intermediate node. It is the direct edge, or 0 when i = j, or infinity.
- **Step:** now node k becomes allowed too. The cheapest path either does not use k, or it does.
  - Without k: the cost is `best(k, i, j)`.
  - With k: assume there is no negative cycle. Then some cheapest path visits no node twice, so it passes k once. It splits into `i -> k` and `k -> j`. Neither half has k inside, so the cost is `best(k, i, k) + best(k, k, j)`.
- **Answer:** `best(n, i, j)` allows every node.

**Why one 2D table is enough.** A direct translation needs a 3D table. But the round for k only reads row k and column k, apart from the cell it updates. With no negative cycle, those do not change during that round, because going to k "through k" adds `dist[k][k] = 0`:

```text
dist[i][k] = min(dist[i][k], dist[i][k] + dist[k][k]) = dist[i][k]
```

So reading the old value and reading the new value give the same number. You can update the table in place.

## 3. A table for each k

Here is a graph with four nodes and one-way edges.

```mermaid
graph LR
    N0(("0")) -->|3| N1(("1"))
    N0 -->|7| N3(("3"))
    N1 -->|8| N0
    N1 -->|2| N2(("2"))
    N2 -->|5| N0
    N2 -->|1| N3
    N3 -->|2| N0
```

Rows are the start, columns are the end. A star marks a cell that changed in that round.

```text
start (direct edges)        0     1     2     3
                      0     0     3   inf     7
                      1     8     0     2   inf
                      2     5   inf     0     1
                      3     2   inf   inf     0

after k = 0                 0     1     2     3
                      0     0     3   inf     7
                      1     8     0     2   15*
                      2     5    8*     0     1
                      3     2    5*   inf     0

after k = 1                 0     1     2     3
                      0     0     3    5*     7
                      1     8     0     2    15
                      2     5     8     0     1
                      3     2     5    7*     0

after k = 2                 0     1     2     3
                      0     0     3     5    6*
                      1    7*     0     2    3*
                      2     5     8     0     1
                      3     2     5     7     0

after k = 3 (final)         0     1     2     3
                      0     0     3     5     6
                      1    5*     0     2     3
                      2    3*    6*     0     1
                      3     2     5     7     0
```

Every change, with the sum that caused it:

| k | Cell | Old | New | From |
|---|---|---|---|---|
| 0 | `[1][3]` | inf | 15 | `[1][0] + [0][3]` = 8 + 7 |
| 0 | `[2][1]` | inf | 8 | `[2][0] + [0][1]` = 5 + 3 |
| 0 | `[3][1]` | inf | 5 | `[3][0] + [0][1]` = 2 + 3 |
| 1 | `[0][2]` | inf | 5 | `[0][1] + [1][2]` = 3 + 2 |
| 1 | `[3][2]` | inf | 7 | `[3][1] + [1][2]` = 5 + 2 |
| 2 | `[0][3]` | 7 | 6 | `[0][2] + [2][3]` = 5 + 1 |
| 2 | `[1][0]` | 8 | 7 | `[1][2] + [2][0]` = 2 + 5 |
| 2 | `[1][3]` | 15 | 3 | `[1][2] + [2][3]` = 2 + 1 |
| 3 | `[1][0]` | 7 | 5 | `[1][3] + [3][0]` = 3 + 2 |
| 3 | `[2][0]` | 5 | 3 | `[2][3] + [3][0]` = 1 + 2 |
| 3 | `[2][1]` | 8 | 6 | `[2][3] + [3][1]` = 1 + 5 |

Look at the last row. It uses `[3][1] = 5`, which was itself built in round 0. Long paths grow out of shorter ones.

### The template

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

using Matrix = vector<vector<long long>>;
const long long INF = 1000000000000000000LL;  // 1e18: adding two of these still fits

// Directed edges {from, to, weight}. For a two-way road, add both directions.
Matrix buildMatrix(int n, const vector<array<int, 3>>& edges) {
    Matrix dist(n, vector<long long>(n, INF));
    for (int i = 0; i < n; i++) dist[i][i] = 0;
    for (auto [u, v, w] : edges) dist[u][v] = min(dist[u][v], (long long)w);  // cheapest of repeated edges
    return dist;
}

void floydWarshall(Matrix& dist) {
    int n = dist.size();
    for (int k = 0; k < n; k++) {          // the newly allowed intermediate node
        for (int i = 0; i < n; i++) {
            if (dist[i][k] == INF) continue;
            for (int j = 0; j < n; j++) {
                if (dist[k][j] == INF) continue;  // INF plus a negative number is not a path
                // max() only matters with a negative cycle: it stops values from overflowing.
                dist[i][j] = min(dist[i][j], max(-INF, dist[i][k] + dist[k][j]));
            }
        }
    }
}

int main() {
    Matrix dist = buildMatrix(4, {{0, 1, 3}, {0, 3, 7}, {1, 0, 8}, {1, 2, 2},
                                  {2, 0, 5}, {2, 3, 1}, {3, 0, 2}});
    floydWarshall(dist);
    assert((dist == Matrix{{0, 3, 5, 6}, {5, 0, 2, 3}, {3, 6, 0, 1}, {2, 5, 7, 0}}));

    Matrix one = buildMatrix(1, {});
    floydWarshall(one);
    assert(one[0][0] == 0);

    Matrix cut = buildMatrix(3, {{1, 2, -5}, {0, 1, 9}, {0, 1, 4}});
    floydWarshall(cut);
    assert(cut[0][2] == -1 && cut[2][0] == INF);  // 4 - 5, using the cheaper parallel edge
    // Node 0 cannot reach node 1, so the negative edge 1 -> 2 must not create a path from 0.
    Matrix apart = buildMatrix(3, {{1, 2, -5}});
    floydWarshall(apart);
    assert(apart[0][2] == INF);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^3) time, because of the three nested loops. O(n^2) space for the table. The number of edges only matters while you build the table, which costs O(E).

## 4. Why k must be the outer loop

The order `i, j, k` looks natural: "for each pair, try every middle node". It is wrong. Each pair is then finished in one visit, while the halves it needs may not be ready.

```text
edges:  0 -> 2 (1)    2 -> 3 (1)    3 -> 1 (1)    0 -> 1 (10)
best path from 0 to 1:  0 -> 2 -> 3 -> 1, cost 3
```

With `i, j, k`, the pair `(0, 1)` comes very early:

| Visit | What is known | Result |
|---|---|---|
| i = 0, j = 1 | `[2][1]` is still inf, and `[0][3]` is still inf | `[0][1]` stays 10 |
| i = 0, j = 3 | through 2: 1 + 1 | `[0][3]` = 2, too late for `(0, 1)` |
| i = 2, j = 1 | through 3: 1 + 1 | `[2][1]` = 2, too late for `(0, 1)` |

The loop never returns to `(0, 1)`. With `k` outside, round 2 builds `[0][3] = 2`, and round 3 then builds `[0][1] = 2 + 1 = 3`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

using Matrix = vector<vector<long long>>;
const long long INF = 1000000000000000000LL;

// "Relax" (i, j): try to make it cheaper by going through k.
void relax(Matrix& d, int i, int j, int k) {
    if (d[i][k] < INF && d[k][j] < INF) d[i][j] = min(d[i][j], d[i][k] + d[k][j]);
}

long long answer(bool kOutside) {
    Matrix d(4, vector<long long>(4, INF));
    for (int i = 0; i < 4; i++) d[i][i] = 0;
    d[0][2] = d[2][3] = d[3][1] = 1;
    d[0][1] = 10;
    for (int a = 0; a < 4; a++)
        for (int b = 0; b < 4; b++)
            for (int c = 0; c < 4; c++) {
                if (kOutside) relax(d, b, c, a);  // a plays the role of k
                else relax(d, a, b, c);           // c plays the role of k: wrong
            }
    return d[0][1];
}

int main() {
    assert(answer(true) == 3);
    assert(answer(false) == 10);
    cout << "All tests passed\n";
}
```

**A useful side effect.** The rounds for `k` may run in **any order of nodes**. After some rounds, the table holds the best paths that use only those nodes as intermediate nodes. So if towns open one at a time, run one O(n^2) round for each newly opened town and answer questions in between.

## 5. Negative edges and the diagonal check

Floyd-Warshall handles negative edges. It cannot give a meaningful answer for a pair whose route can use a **negative cycle**, because each extra trip around the loop lowers the cost again.

The table tells you whether such a loop exists. `dist[i][i]` starts at 0. **There is a negative cycle exactly when some `dist[i][i] < 0` at the end.**

- **If a diagonal value is negative,** the algorithm has found a real walk from i back to i with a negative total. So a negative cycle exists.
- **If a negative cycle exists,** take one that visits no node twice. Let k be its largest node and i any other node on it. (If the cycle is one self-loop, the diagonal is negative from the start.) Just before round k, `dist[i][k]` and `dist[k][i]` are at most the costs of the two halves of the cycle, because those halves only use smaller nodes inside. So round k makes `dist[i][i]` negative.

```text
edges:  0 -> 1 (1)    1 -> 2 (-3)    2 -> 1 (1)    2 -> 3 (2)
cycle 1 -> 2 -> 1 costs -2

diagonal at the start    0   0   0   0
diagonal at the end      0  <0  <0   0
```

A pair `(i, j)` has no shortest path when some node k with `dist[k][k] < 0` is on a route: i reaches k, and k reaches j.

```cpp snippet
for (int k = 0; k < n; k++) {
    if (dist[k][k] >= 0) continue;  // k is not known to be on a bad loop
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++)
            if (dist[i][k] < INF && dist[k][j] < INF) bad[i][j] = true;  // unbounded
}
```

In the example, `(0, 3)` is unbounded, but `(0, 0)` is not, because no road from the cycle leads back to 0.

**Overflow warning.** With a negative cycle, the values can grow exponentially from round to round. That is why the template cuts them off at `-INF`.

**Two-way edges:** if an edge without direction has a negative weight, going over it and back is already a negative cycle.

## 6. The same loops, other questions

The loop shape stays. You change how two halves are **glued** and which route you **keep**.

| Question | Glue `a` and `b` | Keep | `d[i][i]` | No edge |
|---|---|---|---|---|
| Shortest path | `a + b` | smaller | 0 | inf |
| Can i reach j? | `a && b` | `a \|\| b` | true | false |
| Make the largest edge on the path small (weights 0 or more) | `max(a, b)` | smaller | 0 | inf |
| Make the smallest edge on the path large (capacities above 0) | `min(a, b)` | larger | inf | 0 |
| Most reliable path (each edge is a probability, 0 to 1) | `a * b` | larger | 1 | 0 |

This works when going around a loop can never make a path better. Counting paths does not fit this table, because it adds up routes instead of keeping one.

The second row is called the **transitive closure**: a table that says for every pair whether any path exists, direct or through other nodes. P1 solves it.

Two more tricks:

- **Cheapest cycle** (directed edges, no negative cycle): start `d[i][i]` at infinity instead of 0. At the end, `d[i][i]` is the cheapest way to leave i and come back. This fails for two-way edges, because "go and return on the same edge" would count.
- **One new edge** `u -> v` with cost w: a pair can only improve by using it once. Check all pairs in O(n^2) instead of running everything again. For a two-way road, do it once for each direction.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

using Matrix = vector<vector<long long>>;
const long long INF = 1000000000000000000LL;

// d must already hold all shortest distances. Returns false if the edge creates a negative cycle.
bool addEdge(Matrix& d, int u, int v, long long w) {
    int n = d.size();
    if (d[v][u] < INF && d[v][u] + w < 0) return false;  // table is left unchanged
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++)
            if (d[i][u] < INF && d[v][j] < INF) d[i][j] = min(d[i][j], d[i][u] + w + d[v][j]);
    return true;
}

// Minimax: d[i][j] becomes the smallest possible "largest edge" from i to j.
void minimax(Matrix& d) {
    int n = d.size();
    for (int k = 0; k < n; k++)
        for (int i = 0; i < n; i++)
            for (int j = 0; j < n; j++) d[i][j] = min(d[i][j], max(d[i][k], d[k][j]));
}

int main() {
    Matrix d = {{0, INF, INF}, {INF, 0, INF}, {INF, INF, 0}};
    assert(addEdge(d, 0, 1, 5));
    assert(addEdge(d, 1, 2, 3));
    assert(d[0][2] == 8 && d[2][0] == INF);
    assert(addEdge(d, 0, 2, 10) && d[0][2] == 8);  // a useless edge changes nothing
    assert(!addEdge(d, 2, 0, -9));                 // 8 - 9 < 0

    Matrix m = {{0, 4, 9}, {INF, 0, 6}, {INF, INF, 0}};
    minimax(m);
    assert(m[0][2] == 6);  // 0 -> 1 -> 2 has largest step 6, the direct edge has 9
    assert(m[2][0] == INF);
    cout << "All tests passed\n";
}
```

## 7. Path reconstruction

The distance table says how much, not which way. Keep a second table:

`nxt[i][j]` = the node that comes right after i on the best known path to j.

- For a direct edge `u -> v`: `nxt[u][v] = v`.
- When going through k improves `(i, j)`: the new path starts like the path to k, so `nxt[i][j] = nxt[i][k]`.
- To print a path, start at i and keep stepping `i = nxt[i][j]` until i equals j. Do this only if a shortest path exists.

On the graph of section 3, follow the pair `(1, 0)`:

| Moment | `dist[1][0]` | `nxt[1][0]` | Why |
|---|---|---|---|
| start | 8 | 0 | direct edge |
| k = 2 | 7 | 2 | copied from `nxt[1][2]` |
| k = 3 | 5 | 2 | copied from `nxt[1][3]`, which became 2 in round 2 |

Now walk to node 0. `nxt[1][0] = 2`. Then `nxt[2][0] = 3`, set in round 3. Then `nxt[3][0] = 0`, a direct edge. The path is `1 -> 2 -> 3 -> 0`, with cost 2 + 1 + 2 = 5. P5 has the full code.

## 8. Johnson's algorithm: the idea

Say you need all pairs, the graph is **sparse** (few edges), and some edges are negative. Floyd-Warshall costs O(V^3) however few edges there are. (V is the number of nodes, E the number of edges.) Dijkstra from every node would be faster, but [it fails with negative edges](08-dijkstra.md).

Johnson's idea: **change the weights so that none is negative, without changing which path is shortest.**

Give every node a number `h`. Replace each weight:

```text
new weight of u -> v  =  w + h[u] - h[v]
```

Add this along a path `a -> b -> c`:

```text
(w1 + h[a] - h[b]) + (w2 + h[b] - h[c])  =  w1 + w2 + h[a] - h[c]
```

The middle `h` values cancel. So **every** path from a to c changes by the same amount, `h[a] - h[c]`. The cheapest one stays the cheapest.

Which `h` makes all weights non-negative? Shortest distances do. Add an imaginary extra node with a free edge to every node, and let `h[v]` be the shortest distance from it to v. A shortest distance can never be beaten by one more edge, so `h[v] <= h[u] + w`. That is the same as `w + h[u] - h[v] >= 0`. [Bellman-Ford](09-bellman-ford-and-spfa.md) computes `h`, because it accepts negative edges. Start every `h` at 0, which is the free edge. Each round tries to improve `h[v]` through every real edge. If something still changes in round V, there is a negative cycle.

Example: edges `0->1 (-2)`, `1->2 (-1)`, `2->0 (4)`, `0->2 (2)`. The distances from the extra node are `h = [0, -2, -3]`.

| Edge | w | `h[u] - h[v]` | New weight |
|---|---|---|---|
| 0 -> 1 | -2 | 0 - (-2) = 2 | 0 |
| 1 -> 2 | -1 | -2 - (-3) = 1 | 0 |
| 2 -> 0 | 4 | -3 - 0 = -3 | 1 |
| 0 -> 2 | 2 | 0 - (-3) = 3 | 5 |

Dijkstra from node 0 on the new weights gives 0 to reach node 2. Undo the shift: `real = new - h[0] + h[2]` = 0 - 0 + (-3) = -3. That is the route `0 -> 1 -> 2`, with -2 + (-1) = -3.

## 9. Min-plus matrix squaring (briefly)

**What it is.** Multiply two distance tables like matrices, but use `min` in place of the sum, and `+` in place of the product:

```text
C[i][j] = min over all k of ( A[i][k] + B[k][j] )
```

If A holds the best costs with at most a edges, and B with at most b edges, then C holds the best costs with at most a + b edges. A **walk** is a route that may repeat nodes and edges.

**Tiny example** on the graph of section 3. The direct table allows 1 edge. Squared once, it allows 2 edges, and `[1][0]` is 7 (`1->2->0`). Squared again, it allows 4 edges, and `[1][0]` is 5 (`1->2->3->0`).

**When it applies.** For plain all pairs it costs O(n^3 log n), so Floyd-Warshall is better. It is useful when the **number of edges matters**: "the cheapest walk with exactly k edges" takes O(n^3 log k) with [fast matrix powers](../11-math-geometry-games/05-matrix-exponentiation.md). For exactly k edges, the diagonal of the edge table must start at infinity, not 0, so that waiting in place is not free.

**Negative cycles.** With 0 on the diagonal, square until the table allows at least n edges. Then some diagonal value is negative exactly when a negative cycle exists. Allowing n - 1 edges is enough for distances, but a cycle may need n.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

using Matrix = vector<vector<long long>>;
const long long INF = 1000000000000000000LL;

// Assumes that every walk cost stays far below INF.
Matrix multiply(const Matrix& a, const Matrix& b) {
    int n = a.size();
    Matrix c(n, vector<long long>(n, INF));
    for (int i = 0; i < n; i++)
        for (int k = 0; k < n; k++) {
            if (a[i][k] == INF) continue;
            for (int j = 0; j < n; j++)
                if (b[k][j] < INF) c[i][j] = min(c[i][j], a[i][k] + b[k][j]);
        }
    return c;
}

// Cheapest walks with exactly `edges` edges. `step` holds INF where there is no edge.
Matrix exactly(Matrix step, int edges) {
    int n = step.size();
    Matrix result(n, vector<long long>(n, INF));
    for (int i = 0; i < n; i++) result[i][i] = 0;  // zero edges: stay where you are
    while (edges > 0) {
        if (edges & 1) result = multiply(result, step);
        edges >>= 1;
        if (edges > 0) step = multiply(step, step);
    }
    return result;
}

int main() {
    Matrix step = {{INF, 3, INF, 7}, {8, INF, 2, INF}, {5, INF, INF, 1}, {2, INF, INF, INF}};
    assert(exactly(step, 0)[1][1] == 0 && exactly(step, 0)[1][0] == INF);
    assert(exactly(step, 2)[1][0] == 7);  // 1 -> 2 -> 0
    assert(exactly(step, 2)[0][0] == 9);  // 0 -> 3 -> 0 beats 0 -> 1 -> 0 (11)
    assert(exactly(step, 3)[1][0] == 5);  // 1 -> 2 -> 3 -> 0
    assert(exactly(step, 3)[0][0] == 10); // 0 -> 1 -> 2 -> 0

    // With 0 on the diagonal the meaning becomes "at most", so squaring finds all pairs.
    Matrix atMost = step;
    for (int i = 0; i < 4; i++) atMost[i][i] = 0;
    for (int covered = 1; covered < 3; covered *= 2) atMost = multiply(atMost, atMost);
    assert((atMost == Matrix{{0, 3, 5, 6}, {5, 0, 2, 3}, {3, 6, 0, 1}, {2, 5, 7, 0}}));
    cout << "All tests passed\n";
}
```

## 10. Which shortest path algorithm?

V is the number of nodes and E is the number of edges. "Negative" means negative edge weights are allowed.

| Algorithm | Answers | Negative? | Finds negative cycles? | Time | Choose it when |
|---|---|---|---|---|---|
| [BFS](04-bfs-shortest-path-patterns.md) | one start | no | not needed | O(V + E) | all edges cost the same |
| [0-1 BFS](04-bfs-shortest-path-patterns.md) | one start | no | not needed | O(V + E) | every cost is 0 or 1 |
| [DP in topological order](06-topological-sort.md) | one start | yes | none can exist | O(V + E) | the graph is directed with no cycles (a DAG) |
| [Dijkstra, heap](08-dijkstra.md) | one start | no | not needed | O((V + E) log V) | the usual weighted case |
| [Dijkstra, array](08-dijkstra.md) | one start | no | not needed | O(V^2 + E) | dense graph: E close to V^2 |
| [A*](08-dijkstra.md) | one start, one target | no | not needed | like Dijkstra, if the estimate is consistent | you can estimate the cost left |
| [Bellman-Ford](09-bellman-ford-and-spfa.md) | one start | yes | yes, those the start reaches | O(V * E) | negative edges |
| [Bellman-Ford, k rounds](09-bellman-ford-and-spfa.md) | one start, at most k edges | yes | not needed, k limits the walk | O(k * (V + E)) | "at most k stops" |
| [SPFA](09-bellman-ford-and-spfa.md) | one start | yes | yes, with a counter | O(V * E) worst case | Bellman-Ford that is often faster in practice |
| BFS from every node | all pairs | no | not needed | O(V * (V + E)) | equal costs, sparse graph |
| Dijkstra from every node | all pairs | no | not needed | O(V * (V + E) log V) | non-negative costs, sparse graph |
| Floyd-Warshall | all pairs | yes | yes, all | O(V^3) | V up to a few hundred, dense graph, or you want short code |
| Johnson | all pairs | yes | yes, all | O(V * E + V * (V + E) log V) | negative edges, sparse graph |
| Min-plus squaring | all pairs, can limit edges | yes | yes, on the diagonal | O(V^3 log V) | the number of edges matters |

For all pairs, ask these in order:

1. **Only yes or no?** Use the transitive closure, or a search from every node if edges are few.
2. **Small V (a few hundred)?** Use Floyd-Warshall. Stop here in most interviews.
3. **Equal costs?** BFS from every node.
4. **No negative edge?** Dijkstra from every node.
5. **Negative edges?** Johnson.

A table of all pairs has V^2 cells. For V = 100,000 that is 10 billion cells, far beyond a normal memory limit. Look for what the question really needs: a few starts, a tree, or groups.

## 11. Solved problems

### P1. Transitive closure (Classic, Easy)

**Problem:** Given n nodes and one-way edges, build a table where `reach[i][j]` is true if you can get from i to j. Every node reaches itself.

**Example:** `n = 4`, edges `0->1`, `1->2`, `3->1`. Node 0 reaches {0, 1, 2}, node 1 reaches {1, 2}, node 2 reaches {2}, and node 3 reaches {1, 2, 3}.

**Pattern:** Floyd-Warshall

**How to recognize it:** the answer is yes or no, for **every pair**, and indirect connections count. This loop on true and false values is also called Warshall's algorithm.

**Brute force:** a separate search for each pair, O(n^2 * (n + E)). One search from each node, O(n * (n + E)), is already a good answer when edges are few.

**Key idea:** if i reaches k, then i also reaches everything that k reaches. So add row k to row i. A `bitset` (a fixed-size row of bits) does that for many bits at once.

**Dry run:** row i lists what i reaches.

| Round | Rows that contain k | Row k | What changes |
|---|---|---|---|
| start | | | 0:{0,1} 1:{1,2} 2:{2} 3:{1,3} |
| k = 0 | 0 | {0,1} | nothing |
| k = 1 | 0, 1, 3 | {1,2} | rows 0 and 3 gain 2 |
| k = 2 | 0, 1, 2, 3 | {2} | nothing |
| k = 3 | 3 | {1,2,3} | nothing |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

const int LIMIT = 500;  // this version needs n <= LIMIT

vector<bitset<LIMIT>> transitiveClosure(int n, const vector<pair<int, int>>& edges) {
    vector<bitset<LIMIT>> reach(n);
    for (int i = 0; i < n; i++) reach[i][i] = true;
    for (auto [u, v] : edges) reach[u][v] = true;
    for (int k = 0; k < n; k++)
        for (int i = 0; i < n; i++)
            if (reach[i][k]) reach[i] |= reach[k];  // replaces the whole j loop
    return reach;
}

int main() {
    auto reach = transitiveClosure(4, {{0, 1}, {1, 2}, {3, 1}});
    assert(reach[0].to_ulong() == 0b0111);  // bit j of row i means "i reaches j"
    assert(reach[1].to_ulong() == 0b0110);
    assert(reach[2].to_ulong() == 0b0100);
    assert(reach[3].to_ulong() == 0b1110);

    assert(transitiveClosure(1, {})[0][0]);
    // A cycle whose numbers are out of order: everyone reaches everyone.
    auto loop = transitiveClosure(4, {{0, 3}, {3, 1}, {1, 2}, {2, 0}});
    for (int i = 0; i < 4; i++) assert(loop[i].count() == 4);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2 * L / w + E) time, where L is the bitset size (`LIMIT`) and w is the number of bits handled in one machine step (often 64). With a plain `j` loop it is O(n^3 + E). The table has n * L bits.

**Edge cases:** cycles, one node, repeated edges.

**Follow-up:** *Which nodes lie on a cycle?* Do not set `reach[i][i]` at the start. At the end it is true exactly when i can leave and come back.

### P2. Course Schedule IV ([LeetCode 1462](https://leetcode.com/problems/course-schedule-iv/), Medium)

**Problem:** A pair `[a, b]` says course a must be taken before course b. For each query `[u, v]`, say whether u is a direct or indirect prerequisite of v. There are at most 100 courses, up to 10,000 queries, and no cycles.

**Example:** `numCourses = 4`, `prerequisites = [[3,1],[1,0],[0,2]]`, `queries = [[3,2],[2,3],[1,2]]` gives `[true, false, true]`, because the courses form the chain `3 -> 1 -> 0 -> 2`.

**Pattern:** Floyd-Warshall

**How to recognize it:** "directly or indirectly" means reachability. Many queries on at most 100 nodes means: build the whole table once.

**Brute force:** one DFS (depth-first search) per query, O(q * (n + E)) for q queries. It searches the same parts of the graph again and again.

**Key idea:** this is P1. After the closure, a query is one table read.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<bool> checkIfPrerequisite(int numCourses, vector<vector<int>>& prerequisites,
                                     vector<vector<int>>& queries) {
        int n = numCourses;
        vector<vector<bool>> before(n, vector<bool>(n, false));
        for (auto& p : prerequisites) before[p[0]][p[1]] = true;
        for (int k = 0; k < n; k++)
            for (int i = 0; i < n; i++) {
                if (!before[i][k]) continue;  // nothing can pass from i through k
                for (int j = 0; j < n; j++)
                    if (before[k][j]) before[i][j] = true;
            }
        vector<bool> answer;
        for (auto& q : queries) answer.push_back(before[q[0]][q[1]]);
        return answer;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> pre = {{3, 1}, {1, 0}, {0, 2}};
    vector<vector<int>> queries = {{3, 2}, {2, 3}, {1, 2}};
    assert((solution.checkIfPrerequisite(4, pre, queries) == vector<bool>{true, false, true}));

    vector<vector<int>> none, swapped = {{1, 0}, {0, 1}};
    assert((solution.checkIfPrerequisite(2, none, swapped) == vector<bool>{false, false}));

    // Two branches that meet: 0 and 1 are both before 2, but not before each other.
    vector<vector<int>> meet = {{0, 2}, {1, 2}};
    assert((solution.checkIfPrerequisite(3, meet, swapped) == vector<bool>{false, false}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^3 + E + q) time, where E is the number of prerequisite pairs. O(n^2) space for the table, plus the answer.

**Edge cases:** no prerequisites; the reversed query, which must be false.

**Follow-up:** *What if there are a few thousand courses?* The graph has no cycles, so visit it in reverse [topological order](06-topological-sort.md). The row of a course is the OR of the bitset rows of the courses right after it. That is one row operation per edge, instead of up to n^2 of them in P1.

### P3. Find the City With the Smallest Number of Neighbors at a Threshold Distance ([LeetCode 1334](https://leetcode.com/problems/find-the-city-with-the-smallest-number-of-neighbors-at-a-threshold-distance/), Medium)

**Problem:** Cities are joined by two-way roads with positive lengths. For each city, count the other cities whose shortest distance is at most `distanceThreshold`. Return the city with the smallest count. On a tie, return the largest city number. There are at most 100 cities.

**Example:** `n = 4`, `edges = [[0,1,3],[1,2,1],[1,3,4],[2,3,1]]`, threshold 4, gives `3`. Cities 0 and 3 both reach two others, and 3 is larger.

**Pattern:** Floyd-Warshall

**How to recognize it:** "for each city" needs distances from every city. "At most 100 cities" makes O(n^3) cheap.

**Brute force:** listing all paths is exponential. The real alternative is [Dijkstra](08-dijkstra.md) from every city, O(n * E log n). With up to about n^2 / 2 roads, that is O(n^3 log n), with more code.

**Key idea:** build the full distance table, then count each row. Walk the cities from 0 upward and replace the best on `<=`, so ties go to the larger number.

**Dry run:**

| Round | Distances that change | Reason |
|---|---|---|
| k = 0 | none | city 0 has only one road |
| k = 1 | (0,2) = 4, (0,3) = 7 | 3 + 1 and 3 + 4 |
| k = 2 | (0,3) = 5, (1,3) = 2 | 4 + 1 and 1 + 1 |
| k = 3 | none | no route through 3 is shorter |

| City | Distances to the others | Within 4 |
|---|---|---|
| 0 | 3, 4, 5 | 2 |
| 1 | 3, 1, 2 | 3 |
| 2 | 4, 1, 1 | 3 |
| 3 | 5, 2, 1 | 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int findTheCity(int n, vector<vector<int>>& edges, int distanceThreshold) {
        const int INF = 1000000000;  // all weights are positive, and INF + INF fits in int
        vector<vector<int>> dist(n, vector<int>(n, INF));
        for (int i = 0; i < n; i++) dist[i][i] = 0;
        for (auto& e : edges) dist[e[0]][e[1]] = dist[e[1]][e[0]] = e[2];  // pairs are unique
        for (int k = 0; k < n; k++)
            for (int i = 0; i < n; i++)
                for (int j = 0; j < n; j++) dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j]);
        int bestCity = 0, bestCount = n;
        for (int i = 0; i < n; i++) {
            int count = 0;
            for (int j = 0; j < n; j++)
                if (j != i && dist[i][j] <= distanceThreshold) count++;
            if (count <= bestCount) {  // <= keeps the larger city on a tie
                bestCount = count;
                bestCity = i;
            }
        }
        return bestCity;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> a = {{0, 1, 3}, {1, 2, 1}, {1, 3, 4}, {2, 3, 1}};
    assert(solution.findTheCity(4, a, 4) == 3);
    vector<vector<int>> b = {{0, 1, 2}, {0, 4, 8}, {1, 2, 3}, {1, 4, 2}, {2, 3, 1}, {3, 4, 1}};
    assert(solution.findTheCity(5, b, 2) == 0);
    vector<vector<int>> far = {{0, 1, 5}};
    assert(solution.findTheCity(2, far, 4) == 1);  // both counts are 0
    vector<vector<int>> detour = {{0, 1, 10}, {0, 2, 1}, {1, 2, 1}};
    assert(solution.findTheCity(3, detour, 1) == 1);  // counts 1, 1, 2
    assert(solution.findTheCity(3, detour, 2) == 2);  // 0 reaches 1 through 2: counts 2, 2, 2
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^3 + E) time and O(n^2) space.

**Edge cases:** nobody within reach; a direct road longer than a detour; every count equal.

**Follow-up:** *And with 10,000 cities and few roads?* Run Dijkstra from each city, drop paths longer than the threshold, and keep only the count. No n by n table is needed.

### P4. Minimum Cost to Convert String I ([LeetCode 2976](https://leetcode.com/problems/minimum-cost-to-convert-string-i/), Medium)

**Problem:** Turn `source` into `target`, two lowercase strings of equal length up to 100,000. Rule i changes the letter `original[i]` into `changed[i]` for `cost[i]`. Rules can be used any number of times. Return the smallest total cost, or -1.

**Example:** `source = "abc"`, `target = "cca"`, rules `a->b` 1, `b->c` 2, `a->c` 5, `c->a` 4 give `9`.

**Pattern:** Floyd-Warshall

**How to recognize it:** "any number of times" means a chain of rules, which is a path. The nodes are the **letters**, so there are only 26, even though the strings are long.

**Brute force:** run a shortest path search for every position. That repeats the same searches up to 100,000 times.

**Key idea:** positions do not affect each other. Compute the 26 by 26 table once, then add one lookup per position.

**Dry run:** the letter table, then the positions.

| Round | Change |
|---|---|
| k = a | `c->b` = 4 + 1 = 5 |
| k = b | `a->c` = 1 + 2 = 3, better than 5 |
| k = c | `b->a` = 2 + 4 = 6 |

| Position | Needs | Cost | Total |
|---|---|---|---|
| 0 | a to c | 3 | 3 |
| 1 | b to c | 2 | 5 |
| 2 | c to a | 4 | 9 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    long long minimumCost(string source, string target, vector<char>& original,
                          vector<char>& changed, vector<int>& cost) {
        const long long INF = LLONG_MAX / 4;
        vector<vector<long long>> d(26, vector<long long>(26, INF));
        for (int i = 0; i < 26; i++) d[i][i] = 0;
        for (int r = 0; r < (int)cost.size(); r++) {
            long long& cell = d[original[r] - 'a'][changed[r] - 'a'];
            cell = min(cell, (long long)cost[r]);  // the same rule may appear twice
        }
        for (int k = 0; k < 26; k++)
            for (int i = 0; i < 26; i++)
                for (int j = 0; j < 26; j++) d[i][j] = min(d[i][j], d[i][k] + d[k][j]);
        long long total = 0;  // up to 100,000 positions times millions each
        for (int p = 0; p < (int)source.size(); p++) {
            long long step = d[source[p] - 'a'][target[p] - 'a'];
            if (step == INF) return -1;
            total += step;
        }
        return total;
    }
};

int main() {
    Solution solution;
    vector<char> from = {'a', 'b', 'a', 'c'}, to = {'b', 'c', 'c', 'a'};
    vector<int> cost = {1, 2, 5, 4};
    assert(solution.minimumCost("abc", "cca", from, to, cost) == 9);
    assert(solution.minimumCost("abc", "abc", from, to, cost) == 0);   // nothing to change
    assert(solution.minimumCost("abc", "abd", from, to, cost) == -1);  // no rule makes d

    vector<char> twice = {'a', 'a'}, same = {'b', 'b'};
    vector<int> prices = {1000000, 999999};
    assert(solution.minimumCost("a", "b", twice, same, prices) == 999999);
    assert(solution.minimumCost("b", "a", twice, same, prices) == -1);  // rules are one-way
    string many(100000, 'a'), goal(100000, 'b');
    assert(solution.minimumCost(many, goal, twice, same, prices) == 99999900000LL);
    cout << "All tests passed\n";
}
```

**Complexity:** O(26^3 + R + L) time for R rules and strings of length L. O(26^2) space.

**Edge cases:** repeated rules; a letter that already matches costs 0; a total too big for `int`.

**Follow-up:** *What if rules replace whole substrings?* That is LeetCode 2977, solved in P6.

### P5. Floyd-Warshall with path reconstruction (Classic, Medium)

**Problem:** For a directed weighted graph that may have negative edges, answer the distance **and one shortest path** for any pair. Report pairs with no route, and pairs with no shortest path because of a negative cycle.

**Example:** on the graph of section 3, the pair `(1, 0)` has distance 5 and path `1, 2, 3, 0`.

**Pattern:** Floyd-Warshall

**How to recognize it:** "any pair" means all pairs. "One shortest path" means distances alone are not enough: you must also save how each one was built. Negative edges rule out plain Dijkstra.

**Brute force:** list every path between the pair and keep the cheapest. The number of paths grows exponentially.

**Key idea:** keep the `nxt` table from [section 7](#7-path-reconstruction), where the dry run is. Change it only when the new route is **strictly** cheaper. With `<=`, the case `k == i` would overwrite a good entry with `nxt[i][i]`, which leads nowhere.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class AllPairs {
    static constexpr long long INF = 1000000000000000000LL;
    vector<vector<long long>> dist;
    vector<vector<int>> nxt;
    vector<vector<bool>> bad;  // true: a negative cycle lies on some route

public:
    AllPairs(int n, const vector<array<int, 3>>& edges)
        : dist(n, vector<long long>(n, INF)), nxt(n, vector<int>(n, -1)),
          bad(n, vector<bool>(n, false)) {
        for (int i = 0; i < n; i++) dist[i][i] = 0;
        for (auto [u, v, w] : edges)
            if (w < dist[u][v]) {
                dist[u][v] = w;
                nxt[u][v] = v;
            }
        for (int k = 0; k < n; k++)
            for (int i = 0; i < n; i++)
                for (int j = 0; j < n; j++) {
                    if (dist[i][k] == INF || dist[k][j] == INF) continue;
                    long long through = max(-INF, dist[i][k] + dist[k][j]);
                    if (through < dist[i][j]) {
                        dist[i][j] = through;
                        nxt[i][j] = nxt[i][k];  // start the same way as the path to k
                    }
                }
        for (int k = 0; k < n; k++) {
            if (dist[k][k] >= 0) continue;
            for (int i = 0; i < n; i++)
                for (int j = 0; j < n; j++)
                    if (dist[i][k] < INF && dist[k][j] < INF) bad[i][j] = true;
        }
    }
    bool reachable(int u, int v) const { return dist[u][v] < INF; }
    bool unbounded(int u, int v) const { return bad[u][v]; }
    // Meaningful only when the pair is reachable and not unbounded.
    long long cost(int u, int v) const { return dist[u][v]; }
    vector<int> path(int u, int v) const {
        if (!reachable(u, v) || unbounded(u, v)) return {};
        vector<int> route = {u};
        while (u != v) {
            u = nxt[u][v];
            route.push_back(u);
        }
        return route;
    }
};

int main() {
    AllPairs graph(4, {{0, 1, 3}, {0, 3, 7}, {1, 0, 8}, {1, 2, 2}, {2, 0, 5}, {2, 3, 1}, {3, 0, 2}});
    assert(graph.cost(1, 0) == 5);
    assert((graph.path(1, 0) == vector<int>{1, 2, 3, 0}));
    assert((graph.path(2, 2) == vector<int>{2}));

    AllPairs bad(5, {{0, 1, 1}, {1, 2, -3}, {2, 1, 1}, {2, 3, 2}});
    assert(bad.unbounded(0, 3) && bad.path(0, 3).empty());
    assert(!bad.unbounded(0, 0) && bad.cost(0, 0) == 0);
    assert(!bad.reachable(0, 4) && bad.path(0, 4).empty());

    // A cycle of total 0 must not trap the walk.
    AllPairs zero(3, {{0, 1, 0}, {1, 0, 0}, {1, 2, 5}});
    assert((zero.path(0, 2) == vector<int>{0, 1, 2}));

    // Random graphs: every returned path must use real edges and add up to the distance.
    mt19937 random(7);
    for (int round = 0; round < 2000; round++) {
        int n = 1 + random() % 6;
        vector<array<int, 3>> edges;
        map<pair<int, int>, int> cheapest;
        for (int e = random() % 12; e > 0; e--) {
            int u = random() % n, v = random() % n, w = (int)(random() % 12) - 2;
            edges.push_back({u, v, w});
            if (!cheapest.count({u, v}) || w < cheapest[{u, v}]) cheapest[{u, v}] = w;
        }
        AllPairs g(n, edges);
        for (int u = 0; u < n; u++)
            for (int v = 0; v < n; v++) {
                if (!g.reachable(u, v) || g.unbounded(u, v)) continue;
                vector<int> route = g.path(u, v);
                assert(route.front() == u && route.back() == v && (int)route.size() <= n);
                long long total = 0;
                for (int s = 0; s + 1 < (int)route.size(); s++) {
                    assert(cheapest.count({route[s], route[s + 1]}));
                    total += cheapest[{route[s], route[s + 1]}];
                }
                assert(total == g.cost(u, v));
            }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^3 + E) time to build. One path query takes O(n), because a path visits each node at most once. O(n^2) space.

**Edge cases:** `u == v`; no route; a zero-cost cycle; a negative cycle that only some pairs can use.

**Follow-up:** *Is there another way to store paths?* Save `mid[i][j] = k` at each improvement. Then build the path recursively: the path to `mid`, followed by the path from `mid`.

### P6. Minimum Cost to Convert String II ([LeetCode 2977](https://leetcode.com/problems/minimum-cost-to-convert-string-ii/), Hard)

**Problem:** Turn `source` into `target`, lowercase strings of equal length n <= 1000. Each of m <= 100 rules replaces a substring `original[r]` with `changed[r]`, of the same length, for `cost[r]` (1 to 1,000,000), any number of times. Two replacements must use exactly the same positions, or share none. Return the smallest total cost, or -1.

**Example:** `source = "abcd"`, `target = "xycd"`, rules `ab->mn` 2, `mn->xy` 3, `ab->xy` 9, `a->x` 4, `b->y` 4 give `5`: the chain `ab->mn->xy` beats `ab->xy` (9) and two single letters (8).

**Pattern:** Floyd-Warshall, Trie, 1D DP

**How to recognize it:**

- "Rules, any number of times" means paths. This is P4 with **whole strings** as nodes.
- At most 100 rules means at most 200 strings, so O(nodes^3) is cheap.
- "Same positions or none shared": pick blocks from left to right, a [DP over positions](../09-dynamic-programming/02-one-dimensional-dp.md).

**Brute force:** try all 2^(n-1) cuts, with a shortest path search per block: O(2^n * n * m^2), hopeless for n = 1000.

**Key idea:** all operations on one range form a chain of rules from its `source` piece to its `target` piece: a path between strings. Different ranges share no position, so they are independent. Untouched letters must already match. So:

1. Number the different rule strings. Floyd-Warshall gives `d[x][y]`, the cheapest chain from string x to string y.
2. Let `best[i]` be the cheapest cost to fix the first i letters. From i, keep one letter that already matches, or pick an end j and pay `d[x][y]`, where x and y are the pieces of `source` and `target` on positions i to j.
3. Find x and y in a [trie](../07-trees/13-trie.md) (a tree of letters whose paths from the root spell word beginnings). Walk it with `source` and `target` side by side, one step per new j. If a walk falls off, no longer piece can work, so stop.

**Dry run:** only the round for `mn` changes the string table: `d[ab][xy]` drops from 9 to 2 + 3 = 5. Then the positions:

| i | `best[i]` | Choices from i | Updates |
|---|---|---|---|
| 0 | 0 | `a->x` costs 4, `ab->xy` costs 5 | `best[1]` = 4, `best[2]` = 5 |
| 1 | 4 | `b->y`: 4 + 4 = 8, not below 5 | none |
| 2 | 5 | keep `c` | `best[3]` = 5 |
| 3 | 5 | keep `d` | `best[4]` = 5 |

Greedily taking `a->x` first ends at 8.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    long long minimumCost(string source, string target, vector<string>& original,
                          vector<string>& changed, vector<int>& cost) {
        vector<array<int, 26>> child(1);  // trie: node 0 is the root, child 0 means none
        vector<int> id = {-1};  // string number at each node, or -1
        int strings = 0;
        auto add = [&](const string& word) {
            int node = 0;
            for (char c : word) {
                if (child[node][c - 'a'] == 0) {
                    child[node][c - 'a'] = child.size();
                    child.push_back({});
                    id.push_back(-1);
                }
                node = child[node][c - 'a'];
            }
            if (id[node] < 0) id[node] = strings++;
            return id[node];
        };
        vector<array<int, 3>> edges;
        for (int r = 0; r < (int)cost.size(); r++)
            edges.push_back({add(original[r]), add(changed[r]), cost[r]});

        const long long INF = LLONG_MAX / 4;
        vector<vector<long long>> d(strings, vector<long long>(strings, INF));
        for (int i = 0; i < strings; i++) d[i][i] = 0;
        for (auto [u, v, w] : edges) d[u][v] = min(d[u][v], (long long)w);
        for (int k = 0; k < strings; k++)
            for (int i = 0; i < strings; i++)
                for (int j = 0; j < strings; j++) d[i][j] = min(d[i][j], d[i][k] + d[k][j]);

        int n = source.size();
        vector<long long> best(n + 1, INF);
        best[0] = 0;
        for (int i = 0; i < n; i++) {
            if (best[i] == INF) continue;  // the first i letters cannot be fixed
            if (source[i] == target[i]) best[i + 1] = min(best[i + 1], best[i]);
            int a = 0, b = 0;  // trie nodes of the two pieces from i
            for (int j = i; j < n; j++) {
                a = child[a][source[j] - 'a'];
                b = child[b][target[j] - 'a'];
                if (a == 0 || b == 0) break;
                if (id[a] >= 0 && id[b] >= 0)  // a sum with d = INF never wins
                    best[j + 1] = min(best[j + 1], best[i] + d[id[a]][id[b]]);
            }
        }
        return best[n] == INF ? -1 : best[n];
    }
};

int main() {
    Solution solution;
    vector<string> from = {"ab", "mn", "ab", "a", "b"}, to = {"mn", "xy", "xy", "x", "y"};
    vector<int> cost = {2, 3, 9, 4, 4};
    assert(solution.minimumCost("abcd", "xycd", from, to, cost) == 5);
    assert(solution.minimumCost("zz", "zz", from, to, cost) == 0);   // nothing to change

    vector<string> left = {"bcd", "defgh"}, right = {"ddd", "ddddd"};
    vector<int> prices = {100, 1578};  // the two rules would have to share position 3
    assert(solution.minimumCost("abcdefgh", "addddddd", left, right, prices) == -1);

    vector<string> p = {"a", "c", "d"}, q = {"c", "d", "b"};
    vector<int> high(3, 1000000);  // 1000 letters, 3 rules each: too big for int
    assert(solution.minimumCost(string(1000, 'a'), string(1000, 'b'), p, q, high) == 3000000000LL);
    cout << "All tests passed\n";
}
```

**Complexity:** for rule strings of total length S, O(26 * S + m^3 + n^2) time: 26 child slots per trie node, Floyd-Warshall on at most 2m strings, one walk step per pair (i, j). O(26 * S + m^2 + n) space: trie, table, `best`.

**Follow-up:** *Can you skip the trie?* Yes: hash the rule strings, and at each i try only their lengths. That costs O(n * S) on average.

### P7. Johnson's algorithm (Classic, Advanced)

**Problem:** Find all-pairs shortest distances in a sparse directed graph with negative edges, or report that it has a negative cycle. The graph has at least one node.

**Example:** edges `0->1 (-2)`, `1->2 (-1)`, `2->0 (4)`, `0->2 (2)` give the rows `[0, -2, -3]`, `[3, 0, -1]` and `[4, 2, 0]`.

**Pattern:** Virtual node, Bellman-Ford, Dijkstra

**How to recognize it:** all pairs, negative edges, and thousands of nodes with only a few edges each. n^3 is too slow, and plain Dijkstra is not allowed.

**Brute force:** Bellman-Ford from every node, O(V^2 * E).

**Key idea:** use [section 8](#8-johnsons-algorithm-the-idea). Starting every `h` at 0 is the same as having already used the free edges from the extra node, so you never build that node.

**Dry run:** one Bellman-Ford round takes `h` from `[0,0,0]` to `[0,-2,-3]`, and the next round changes nothing. Then:

| Start s | New distances to 0, 1, 2 | Real: `new - h[s] + h[t]` |
|---|---|---|
| 0 | 0, 0, 0 | 0, -2, -3 |
| 1 | 1, 0, 0 | 3, 0, -1 |
| 2 | 1, 1, 0 | 4, 2, 0 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

using Matrix = vector<vector<long long>>;
const long long INF = 1000000000000000000LL;

// Returns nothing when the graph has a negative cycle. Needs n >= 1.
optional<Matrix> johnson(int n, const vector<array<int, 3>>& edges) {
    vector<long long> h(n, 0);
    bool changed = true;
    for (int round = 0; round < n && changed; round++) {
        changed = false;
        for (auto [u, v, w] : edges)
            if (h[u] + w < h[v]) {
                h[v] = h[u] + w;
                changed = true;
            }
    }
    if (changed) return nullopt;  // still improving in round n

    vector<vector<pair<int, long long>>> graph(n);
    for (auto [u, v, w] : edges) graph[u].push_back({v, w + h[u] - h[v]});  // never negative

    Matrix result(n, vector<long long>(n, INF));
    for (int s = 0; s < n; s++) {
        vector<long long>& dist = result[s];
        priority_queue<pair<long long, int>, vector<pair<long long, int>>, greater<>> heap;
        dist[s] = 0;
        heap.push({0, s});
        while (!heap.empty()) {
            auto [d, u] = heap.top();
            heap.pop();
            if (d > dist[u]) continue;  // stale pair
            for (auto [v, w] : graph[u])
                if (d + w < dist[v]) {
                    dist[v] = d + w;
                    heap.push({dist[v], v});
                }
        }
        for (int t = 0; t < n; t++)
            if (dist[t] < INF) dist[t] += h[t] - h[s];  // unreachable stays INF
    }
    return result;
}

int main() {
    auto result = johnson(3, {{0, 1, -2}, {1, 2, -1}, {2, 0, 4}, {0, 2, 2}});
    assert(result && (*result == Matrix{{0, -2, -3}, {3, 0, -1}, {4, 2, 0}}));
    assert((*johnson(2, {{1, 0, -5}}) == Matrix{{0, INF}, {-5, 0}}));
    assert(!johnson(1, {{0, 0, -1}}));  // negative self-loop

    // Random graphs, compared with Floyd-Warshall.
    mt19937 random(11);
    for (int round = 0; round < 3000; round++) {
        int n = 1 + random() % 6;
        vector<array<int, 3>> edges;
        Matrix model(n, vector<long long>(n, INF));
        for (int i = 0; i < n; i++) model[i][i] = 0;
        for (int e = random() % 12; e > 0; e--) {
            int u = random() % n, v = random() % n, w = (int)(random() % 14) - 3;
            edges.push_back({u, v, w});
            model[u][v] = min(model[u][v], (long long)w);
        }
        for (int k = 0; k < n; k++)
            for (int i = 0; i < n; i++)
                for (int j = 0; j < n; j++)
                    if (model[i][k] < INF && model[k][j] < INF)
                        model[i][j] = min(model[i][j], model[i][k] + model[k][j]);
        bool negativeCycle = false;
        for (int i = 0; i < n; i++) negativeCycle = negativeCycle || model[i][i] < 0;
        auto got = johnson(n, edges);
        assert(got.has_value() != negativeCycle);
        if (got) assert(*got == model);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(V * E) for Bellman-Ford, plus V runs of Dijkstra, each O((V + E) log V). Space is O(V^2) for the result and O(V + E) for the graph and heap.

**Edge cases:** a negative cycle anywhere stops the whole algorithm; unreachable pairs must not be shifted.

**Follow-up:** *Why not add one large constant to every edge?* A path with more edges would gain more, so [the winner can change](08-dijkstra.md). The `h` shift depends only on the two ends.

## Common pitfalls

1. **`k` as an inner loop.** `for i, for j, for k` finishes a pair before its halves are ready. Fix: `k` goes outside ([section 4](#4-why-k-must-be-the-outer-loop)).
2. **`INT_MAX` as infinity.** `INT_MAX + INT_MAX` overflows. Fix: use a sentinel (a large stand-in value) whose double still fits, or check both halves before you add.
3. **Infinity plus a negative edge.** `INF + (-5) < INF`, so a pair with no route gets a fake distance. Fix: skip when `dist[i][k]` or `dist[k][j]` is `INF`.
4. **Overwriting parallel edges.** Parallel edges join the same two nodes in the same direction. `dist[u][v] = w` keeps the last one, not the cheapest. Fix: take the `min`, unless the problem says pairs are unique.
5. **One direction for a two-way road.** Fix: set both `[u][v]` and `[v][u]`.
6. **Reading `k` as a number of edges.** After round k, a path may already have many edges. For "at most k stops", use [Bellman-Ford](09-bellman-ford-and-spfa.md).
7. **Trusting distances next to a negative cycle.** The numbers there mean nothing. Fix: check the diagonal first.

## Practice list

- [ ] [Detonate the Maximum Bombs](https://leetcode.com/problems/detonate-the-maximum-bombs/) (LeetCode 2101, Medium): one-way edge if a bomb reaches another, then find the fullest row of the closure.
- [ ] [Network Delay Time](https://leetcode.com/problems/network-delay-time/) (LeetCode 743, Medium): at most 100 nodes, so build the table and read one row.
- [ ] [Evaluate Division](https://leetcode.com/problems/evaluate-division/) (LeetCode 399, Medium): variables are nodes, and gluing two ratios means multiplying them.
- [ ] [Maximize Amount After Two Days of Conversions](https://leetcode.com/problems/maximize-amount-after-two-days-of-conversions/) (LeetCode 3387, Medium): find the best product of rates on each day, then try every middle currency.
- [ ] [Design Graph With Shortest Path Calculator](https://leetcode.com/problems/design-graph-with-shortest-path-calculator/) (LeetCode 2642, Hard): keep the table, and spend O(n^2) on each added edge.
- [ ] [Count Subtrees With Max Distance Between Cities](https://leetcode.com/problems/count-subtrees-with-max-distance-between-cities/) (LeetCode 1617, Hard): get all tree distances, then test every set of cities.
- [ ] [Number of Possible Sets of Closing Branches](https://leetcode.com/problems/number-of-possible-sets-of-closing-branches/) (LeetCode 2959, Hard): at most 10 nodes, so run Floyd-Warshall for every subset.
- [ ] [Shortest Path Visiting All Nodes](https://leetcode.com/problems/shortest-path-visiting-all-nodes/) (LeetCode 847, Hard): all distances first, then DP over the set of visited nodes.

## Interview questions

<details>
<summary><strong>Q1. Why must k be the outermost loop?</strong></summary>

The algorithm is a DP over which nodes may be intermediate. Round k needs the answers that use only earlier nodes, for all pairs, so each round must finish before the next starts. If k is innermost, a pair is computed once, while the two halves it needs may still be unknown.

</details>

<details>
<summary><strong>Q2. Why can you update one 2D table in place?</strong></summary>

Round k reads row k and column k, apart from the cell being updated. With no negative cycle, `dist[k][k]` is 0, so that row and column cannot change during the round. Old and new values are therefore the same.

</details>

<details>
<summary><strong>Q3. How do you detect a negative cycle?</strong></summary>

After the loops, I check the diagonal. A negative `dist[i][i]` is a real walk from i to i with a negative total. In the other direction, take a negative cycle with no repeated node. The round of its largest node makes the diagonal negative for the other nodes on it. So the test is exact.

</details>

<details>
<summary><strong>Q4. Floyd-Warshall or Dijkstra from every node?</strong></summary>

With non-negative weights, Dijkstra from every node costs O(V * (V + E) log V). On a sparse graph that is much better than O(V^3). On a dense graph it is O(V^3 log V), so Floyd-Warshall wins. It also handles negative edges and is shorter to write.

</details>

<details>
<summary><strong>Q5. How does Johnson's algorithm keep the same shortest paths?</strong></summary>

It adds `h[u] - h[v]` to the weight of each edge `u -> v`. Along a path the middle terms cancel, so every path from a to b changes by `h[a] - h[b]`. Choosing h as shortest distances from an extra node makes every new weight at least 0.

</details>

<details>
<summary><strong>Q6. An edge is added to the graph. Do you run everything again? What if one is removed?</strong></summary>

For an added edge `u -> v`, I first check that it creates no negative cycle. Then I try `dist[i][u] + w + dist[v][j]` for every pair, in O(n^2). A removed edge is harder, because the table keeps only the best value, not the second best. The simple answer is to recompute, or, if all removals are known in advance, process them backwards as additions.

</details>
