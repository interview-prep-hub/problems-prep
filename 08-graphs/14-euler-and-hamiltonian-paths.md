# Euler and Hamiltonian Paths

> **Level:** Advanced · **Priority:** T2 · **Time:** 200 min · **Read first:** [Graphs from zero](01-graph-from-zero.md), [BFS and DFS](02-bfs-and-dfs.md) · **Next:** [Network flow](15-network-flow.md)

An Euler path uses every **edge** exactly once. A Hamiltonian path visits every **vertex** exactly once. The names sound alike, but only the first has a known fast algorithm. Learn to tell them apart and to code both.

## Quick revision

- **Euler path:** uses every edge exactly once. Vertices may repeat. An **Euler circuit** also ends where it started.
- **Hamiltonian path:** visits every vertex exactly once. A **Hamiltonian cycle** also has an edge from the last vertex back to the first.
- Euler walks need all edges in **one connected piece**. Vertices with no edges do not matter.
- **Undirected:** circuit when 0 vertices have an odd degree. Path when 0 or 2 do. With 2, they are the two ends.
- **Directed:** circuit when `out == in` at every vertex. Path also allows one vertex with `out - in = 1` (the start) and one with `in - out = 1` (the end).
- **Hierholzer:** walk along unused edges. Write a vertex into the answer only when it has **no unused edge left**. Reverse the answer. O(V + E).
- Check the degrees **before** Hierholzer. Check that the answer has `E + 1` vertices **after** it.
- **Items are edges** when "the end of one item must equal the start of the next": tickets, pairs, dominoes, words chained by letters.
- **Hamiltonian** problems are NP-complete in general. With n up to about 20, use **bitmask DP**: state = (set of visited vertices, last vertex).
- Path DP costs O(2^n * n^2), or O(2^n * n) for the yes or no version with bit operations.
- **Travelling salesman (TSP):** the cheapest Hamiltonian cycle. Fix the start at vertex 0.
- **De Bruijn sequence:** a shortest string holding every length-n string over k symbols. Build it as an Euler circuit.
- **Chinese postman:** the shortest closed walk that uses every edge **at least** once. Pair up the odd vertices.

## How to recognize it

First ask: **what must be used exactly once, the connections or the places?**

For an Euler path, ask these four questions. If all answers are yes, use Hierholzer.

1. Can each item be an **edge** from one thing (its start) to another (its end)?
2. Must **every** item be used **exactly once**, in one chain?
3. Can item B follow item A exactly when the end of A equals the start of B?
4. Is any valid order enough (or the first in dictionary order), with no cost to minimize?

For a Hamiltonian path, ask: must every **vertex** be taken exactly once, and is n tiny (about 20 or less)?

| Words in the problem | What they tell you |
|---|---|
| "use all the tickets exactly once" | Each ticket is a directed edge: Euler path |
| "arrange the pairs so that each end equals the next start" | Pairs are edges: Euler path |
| "draw the figure without lifting the pen", "cross every bridge once" | Undirected Euler path |
| "chain all the words, the last letter matches the next first letter" | **Letters** are vertices and **words** are edges |
| "shortest string that contains every code of length n" | De Bruijn sequence: Euler circuit |
| "visit every city exactly once", n up to about 20 | Hamiltonian path: bitmask DP |
| "cheapest round trip through all cities" | Travelling salesman: bitmask DP |
| "shortest string that contains all these words", about 12 words | Words are vertices. Find the Hamiltonian path with the most overlap |
| "count the orders where each neighbor pair is allowed", small n | Count Hamiltonian paths with bitmask DP |
| "walk every street at least once and return, as short as possible" | Chinese postman |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "visit all nodes", but you **may revisit**, shortest walk | [BFS over (node, mask)](04-bfs-shortest-path-patterns.md) | Nothing is "exactly once". The state needs the current node and the visited set. |
| "walk over every free cell exactly once" on a tiny grid | [Backtracking](../06-recursion-backtracking-greedy/04-backtracking-constraint-search.md) | It is a Hamiltonian path, and pruned search is fast enough. |
| "order the tasks so that prerequisites come first" | [Topological sort](06-topological-sort.md) | Edges are rules about order. You do not have to walk along them. |
| "connect all points at the lowest cost" | [Minimum spanning tree](11-minimum-spanning-tree.md) | The answer is a tree, not one walk. |
| "give n workers n jobs", the cost depends on the worker and the job only | [Bitmask DP](../09-dynamic-programming/12-bitmask-dp.md) | The previous choice does not change the cost, so no "last vertex" is needed. |

Compare two word puzzles. To chain `eat`, `tea`, `ant` by first and last letter, use the edges `e->t`, `t->a`, `a->t`. That is Euler, fine for 100,000 words. In "shortest superstring", each pair of words has its own overlap, so words are vertices. That is Hamiltonian, for about 20 words at most.

## 1. The idea in plain English

The city of Konigsberg had four pieces of land, joined by seven bridges. Can you take a walk that crosses **every bridge exactly once**? In 1736, Leonhard Euler proved that you cannot.

Draw each piece of land as a vertex and each bridge as an edge. Here `N` is the north bank, `S` is the south bank, `I` is the island and `E` is the land to the east.

```mermaid
graph LR
    N((N)) --- I((I))
    N --- I
    S((S)) --- I
    S --- I
    I --- E((E))
    N --- E
    S --- E
```

The **degree** of a vertex is the number of edge ends that touch it. Here `I` has degree 5, and `N`, `S` and `E` have degree 3.

Think about a vertex in the middle of your walk. Each time you come in by a bridge, you leave by another one. So its bridges are used in **pairs**, and its degree must be even. Only the first and the last vertex of the walk can have an odd degree. Konigsberg has **four** odd vertices. A walk has only two ends. So no walk exists.

Can you instead **visit every piece of land exactly once**? That is a Hamiltonian path, easy to see here: `N, I, S, E`. In large graphs it is hard.

## 2. When an Euler path or circuit exists

A **walk** is a sequence of vertices where each step follows an edge. In a directed graph, each step follows the arrow. The **in-degree** of a vertex counts the arrows into it, and the **out-degree** counts the arrows out of it.

| Graph | Euler circuit exists exactly when | Euler path that is not a circuit exists exactly when |
|---|---|---|
| Undirected | all edges are connected, and every degree is even | all edges are connected, and exactly 2 degrees are odd |
| Directed | all edges are connected, and `out == in` everywhere | all edges are connected, one vertex has `out - in = 1`, one has `in - out = 1`, and the rest are equal |

"All edges are connected" means: if you ignore arrow directions and isolated vertices (vertices with no edge), the graph is one piece. A **self-loop** (an edge from a vertex to itself) adds 2 to its degree.

```text
square plus a diagonal   two triangles          directed fork

0 --- 1                   0       3             0 --> 1
| \   |                  / \     / \            |
|   \ |                 1 - 2   4 - 5           v
3 --- 2                                         2
degrees 3, 2, 3, 2       all degrees are 2      out - in at 0 is 2
path from 0 to 2         no: two pieces         no: wrong balances
```

**Why the conditions are needed.** A walk keeps its edges in one piece. Each pass through a middle vertex uses one edge in and one out, so only the two ends can be unbalanced. A circuit joins the ends too.

**Why they are enough:** section 3 builds the walk whenever they hold. The number of odd vertices is always even, because the degrees add up to 2E. The values `out - in` add up to 0.

## 3. Hierholzer's algorithm, step by step

In this directed graph, every vertex has `out == in`, so a circuit exists.

```mermaid
graph LR
    0((0)) --> 1((1))
    1 --> 2((2))
    2 --> 0
    1 --> 3((3))
    3 --> 4((4))
    4 --> 1
```

**Just walking is not enough.** Start at 0 and follow unused edges: `0 -> 1 -> 2 -> 0`. Now you are stuck, and three edges are unused. They form a side loop at vertex 1.

```text
main loop:   0 -> 1 -> 2 -> 0
side loop:        1 -> 3 -> 4 -> 1
splice:      0 -> 1 -> 3 -> 4 -> 1 -> 2 -> 0     all 6 edges, each once
```

**Why splicing always works.** Say `out == in` everywhere. Walk from `v` and never reuse an edge. On entering any other vertex, you have used one more edge into it than out of it, so an edge out is free. You can only get stuck at `v`: your walk is a closed loop. If edges remain, connectivity gives a loop vertex that has one. The unused edges are still balanced, so walk a new loop there and splice it in. Repeat until no edge remains. Even degrees work the same way in an undirected graph. For a **path**, add a fake edge from the end to the start, build the circuit, and cut that edge out.

**The stack does the splicing for you.** Keep a stack, which is the walk in progress. Look at the top vertex:

- If it has an unused edge, use it and push the other end.
- If it has none, pop it and append it to `route`.

Here vertex 1 tries `1 -> 2` before `1 -> 3`.

| Step | Action | Stack after | route after |
|---|---|---|---|
| 1 | use 0 -> 1 | 0 1 | |
| 2 | use 1 -> 2 | 0 1 2 | |
| 3 | use 2 -> 0 | 0 1 2 0 | |
| 4 | 0 is finished: pop | 0 1 2 | 0 |
| 5 | 2 is finished: pop | 0 1 | 0 2 |
| 6 | use 1 -> 3 | 0 1 3 | 0 2 |
| 7 | use 3 -> 4 | 0 1 3 4 | 0 2 |
| 8 | use 4 -> 1 | 0 1 3 4 1 | 0 2 |
| 9 to 13 | nothing is unused: pop 1, 4, 3, 1, 0 | empty | 0 2 1 4 3 1 0 |

Reverse `route`: `0 1 3 4 1 2 0`. That is the spliced walk.

**Why record a vertex when you leave it?** The first vertex that runs out of edges is where the whole walk must **end**. So `route` is filled from the back (this is **post-order**), and a side loop found later lands in the right place.

Here is the **undirected** version. Each edge appears in two adjacency lists, so give it an id and mark the id as used.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Vertices are 0..n-1 and n >= 1. Returns E + 1 vertices, or {} if there is no Euler path.
vector<int> eulerRoute(int n, const vector<pair<int, int>>& edges) {
    int m = edges.size();
    vector<vector<pair<int, int>>> adj(n);  // (neighbor, edge id)
    for (int id = 0; id < m; id++) {
        auto [u, v] = edges[id];
        adj[u].push_back({v, id});
        adj[v].push_back({u, id});
    }
    int start = m > 0 ? edges[0].first : 0, oddCount = 0;
    for (int v = 0; v < n; v++) {
        if (adj[v].size() % 2 == 1) {
            oddCount++;
            start = v;  // with two odd vertices, the walk must start at one of them
        }
    }
    if (oddCount != 0 && oddCount != 2) return {};

    vector<bool> used(m, false);
    vector<int> nextIndex(n, 0), walk = {start}, route;
    while (!walk.empty()) {
        int v = walk.back();
        // The pointer never moves back, so each list is read only once.
        while (nextIndex[v] < (int)adj[v].size() && used[adj[v][nextIndex[v]].second]) nextIndex[v]++;
        if (nextIndex[v] == (int)adj[v].size()) {
            route.push_back(v);  // no unused edge: v is fixed in the answer
            walk.pop_back();
        } else {
            auto [to, id] = adj[v][nextIndex[v]];
            used[id] = true;  // blocks the same edge in the other list too
            walk.push_back(to);
        }
    }
    if ((int)route.size() != m + 1) return {};  // some edges are in another piece
    reverse(route.begin(), route.end());
    return route;
}

int main() {
    vector<pair<int, int>> square = {{0, 1}, {1, 2}, {2, 3}, {3, 0}, {0, 2}};
    // Starts at 2, the last odd vertex, and ends at 0.
    assert((eulerRoute(4, square) == vector<int>{2, 1, 0, 3, 2, 0}));

    vector<pair<int, int>> bridges = {{0, 1}, {0, 1}, {0, 2}, {0, 2}, {0, 3}, {1, 3}, {2, 3}};
    assert(eulerRoute(4, bridges).empty());  // Konigsberg: four odd vertices
    vector<pair<int, int>> triangles = {{0, 1}, {1, 2}, {2, 0}, {3, 4}, {4, 5}, {5, 3}};
    assert(eulerRoute(6, triangles).empty());  // even degrees, but two pieces
    vector<pair<int, int>> loop = {{0, 0}, {0, 1}};
    assert((eulerRoute(2, loop) == vector<int>{1, 0, 0}));  // a self-loop
    assert(eulerRoute(1, {}) == vector<int>{0});            // no edges
    cout << "All tests passed\n";
}
```

**Complexity:** O(V + E) time, because each edge is walked once and each list pointer only moves forward. O(V + E) space for the lists and the stack.

## 4. Why Hamiltonian paths are much harder

For Hamiltonian paths, **no simple test like the degree rules is known**. Deciding whether a graph has one is **NP-complete**. A proposed path is quick to check. But a fast (polynomial time) way to decide would also solve every other problem whose answers are quick to check, and nobody knows such a way. See [NP-hard problems](../06-recursion-backtracking-greedy/09-np-hard-and-approximation.md).

- **Dirac's theorem:** if an undirected graph with n >= 3 vertices, no self-loops and no repeated edges has every degree at least n / 2, it has a Hamiltonian cycle. The reverse is false: in a ring of 100 vertices every degree is 2.
- **A DAG** (directed graph with no cycle) is easy. It has a Hamiltonian path exactly when each pair of neighbors in a [topological order](06-topological-sort.md) is joined by an edge. If they are, the order is the path. If a path exists, it is the only topological order.

## 5. Bitmask DP for Hamiltonian paths and TSP

For n = 20, there are about 2.4 * 10^18 orders of the vertices, too many to try.

**The insight:** the partial paths `0 -> 1 -> 2 -> 3` and `0 -> 2 -> 1 -> 3` visited the same set and both stand at 3. Their futures are identical. So store only one result per **(visited set, last vertex)**.

A **bitmask** stores a set in one integer: bit `v` is 1 when vertex `v` is in the set. For example, `1011` in binary is the set {0, 1, 3}. `mask >> v & 1` tests for `v`, and `mask | (1 << v)` adds it.

**The step:** from a reached state `dp[mask][v]`, try every edge `v -> to` with `to` not in `mask`, and update `dp[mask | (1 << to)][to]`. With 2^n sets, n last vertices and n next steps, this is O(2^n * n^2) time and O(2^n * n) space. Only the stored value changes:

| Question | `dp[mask][v]` stores | Start states | Final answer |
|---|---|---|---|
| Is there a Hamiltonian path? | true or false | true for each `dp[{v}][v]` | any `dp[full][v]` |
| How many Hamiltonian paths? | a count (`long long`) | 1 for each v | sum over v |
| Cheapest path, any start | lowest cost | 0 for each v | minimum over v |
| Travelling salesman | lowest cost from vertex 0 | only `dp[{0}][0] = 0` | minimum of `dp[full][v] + cost[v][0]` |

Here `{v}` is the set with only `v`, `full` holds all vertices, and `cost[v][to]` is the price of an edge. The update sets true, adds `dp[mask][v]`, or takes the minimum with `dp[mask][v] + cost[v][to]`. In an undirected graph with n >= 2, each path is counted from both ends, so halve the count.

The **travelling salesman problem (TSP)** asks for the cheapest round trip that visits every city once. A round trip passes through city 0, so you may start there:

```text
cities 0..3: costs 0-1: 10, 0-2: 15, 0-3: 20, 1-2: 35, 1-3: 25, 2-3: 30
dp[{0,1}][1] = 10
dp[{0,1,3}][3] = 10 + 25 = 35
dp[{0,1,2,3}][2] = min(0-1-3-2: 65, 0-3-1-2: 80) = 65
best tour: 0 -> 1 -> 3 -> 2 -> 0 = 65 + 15 = 80
```

[Bitmask DP](../09-dynamic-programming/12-bitmask-dp.md) solves TSP in full. [P6](#p6-find-the-shortest-superstring-leetcode-943-hard) rebuilds a path.

## 6. De Bruijn sequences

A lock with keys 0 and 1 opens when the **last 3** presses match its code. Typing all 8 codes one by one takes 24 presses, but codes can **overlap**:

```text
0 0 0 1 0 1 1 1 0 0        10 presses
windows: 000 001 010 101 011 111 110 100     all 8 codes, each once
```

A **de Bruijn sequence** is a circle of k^n symbols (from an alphabet of k) in which every string of length n appears exactly once. Here the circle is `00010111`. To write it as a line, copy its first n - 1 symbols to the end. No shorter line exists, because length L gives only L - n + 1 windows.

**Two ways to draw it.** You could make every **code** a vertex and look for a Hamiltonian path. Instead, make the vertices the strings of length **n - 1**, and let each code be an **edge** from its first n - 1 symbols to its last n - 1. Now you need an Euler circuit, which is fast.

```mermaid
graph LR
    A(("00")) -->|"000"| A
    A -->|"001"| B(("01"))
    B -->|"010"| C(("10"))
    B -->|"011"| D(("11"))
    C -->|"100"| A
    C -->|"101"| B
    D -->|"110"| C
    D -->|"111"| D
```

A circuit **always** exists. Every vertex has k edges out and k edges in, and you can reach any vertex by typing its n - 1 symbols. [P4](#p4-cracking-the-safe-leetcode-753-hard) codes it.

## 7. A short note on the Chinese Postman problem

A postman must walk **every street at least once** and return to the start, with the shortest total length. The graph is undirected, connected, and no length is negative.

- If every degree is even, an Euler circuit exists. The answer is the sum of all lengths.
- Otherwise some streets must be walked twice. Take the odd vertices (there is an even number of them). Split them into pairs, so that the sum of the shortest path distances inside the pairs is as small as possible. Add that sum to the total.

For example, take the square `0-1-2-3-0` plus the diagonal `0-2`, every length 1. The total is 5. Vertices 0 and 2 are odd, 1 apart, so the answer is 6.

**Why.** The repeated streets of any closed walk must make the odd vertices even. So they contain paths that join those vertices in pairs. Repeating the cheapest such paths is enough.

To code it, use [Dijkstra](08-dijkstra.md) for the distances and bitmask DP to pair a few odd vertices.

## 8. Solved problems

### P1. Check for an Euler path or circuit (Classic, Medium)

**Problem:** Given vertices `0..n-1` and a list of edges, say whether the graph has an Euler circuit (return 2), only an Euler path (return 1), or neither (return 0). Handle undirected and directed edges.

**Example:** undirected edges `0-1, 1-2, 2-3, 3-0, 0-2` give `1`. Vertices 0 and 2 are odd. As directed edges, `0->1, 1->2` also give `1`.

**Pattern:** Euler path, Union-Find

**How to recognize it:** The question is only **whether** one walk can use every edge once, so counting is enough.

**Brute force:** Try every order of the edges: O(E! * E) time.

**Key idea:** Test two things separately: the degrees (or balances), and that all edges are in one piece. [Union-Find](07-union-find.md) answers the second.

**Dry run:** on the undirected example.

| Vertex | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| Degree | 3 | 2 | 3 | 2 |

All edges are in one piece and 2 vertices (0 and 2) are odd, so the answer is 1.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// True if all edges are in one piece. Directions and isolated vertices are ignored.
bool onePiece(int n, const vector<pair<int, int>>& edges) {
    vector<int> parent(n);
    iota(parent.begin(), parent.end(), 0);
    auto root = [&](int v) {
        while (parent[v] != v) {
            parent[v] = parent[parent[v]];  // shorten the chain for later calls
            v = parent[v];
        }
        return v;
    };
    for (auto [u, v] : edges) parent[root(u)] = root(v);
    for (auto [u, v] : edges) {
        if (root(u) != root(edges[0].first)) return false;
    }
    return true;
}

int classifyUndirected(int n, const vector<pair<int, int>>& edges) {
    vector<int> degree(n, 0);
    for (auto [u, v] : edges) {
        degree[u]++;
        degree[v]++;
    }
    int odd = 0;
    for (int d : degree) odd += d % 2;
    if (odd > 2 || !onePiece(n, edges)) return 0;  // odd can never be 1
    return odd == 0 ? 2 : 1;
}

int classifyDirected(int n, const vector<pair<int, int>>& edges) {
    vector<int> balance(n, 0);  // out - in
    for (auto [u, v] : edges) {
        balance[u]++;
        balance[v]--;
    }
    int starts = 0;
    for (int b : balance) {
        if (abs(b) > 1) return 0;
        if (b == 1) starts++;
    }
    // The balances add up to 0, so there are as many -1 values as +1 values.
    if (starts > 1 || !onePiece(n, edges)) return 0;
    return starts == 0 ? 2 : 1;
}

int main() {
    assert(classifyUndirected(4, {{0, 1}, {1, 2}, {2, 3}, {3, 0}, {0, 2}}) == 1);
    assert(classifyUndirected(5, {{0, 1}, {1, 2}, {2, 0}}) == 2);  // 3 and 4 are isolated
    assert(classifyUndirected(6, {{0, 1}, {1, 2}, {2, 0}, {3, 4}, {4, 5}, {5, 3}}) == 0);
    assert(classifyUndirected(1, {}) == 2);  // the empty walk
    assert(classifyDirected(3, {{0, 1}, {1, 2}}) == 1);
    assert(classifyDirected(3, {{0, 2}, {1, 2}}) == 0);  // balances 1, 1, -2
    assert(classifyDirected(4, {{0, 1}, {1, 0}, {2, 3}, {3, 2}}) == 0);  // balanced, two pieces
    cout << "All tests passed\n";
}
```

**Complexity:** O(V + E log V) time, because a Union-Find call with this path shortening costs O(log V) averaged over all calls. O(V) space.

### P2. Reconstruct Itinerary ([LeetCode 332](https://leetcode.com/problems/reconstruct-itinerary/), Hard)

**Problem:** Each ticket is a one-way flight `[from, to]`. Use every ticket exactly once, starting at `"JFK"`. If several routes work, return the smallest in dictionary order. At least one route is guaranteed.

**Example:** tickets `JFK->KUL, JFK->NRT, NRT->JFK` give `JFK, NRT, JFK, KUL`. `KUL` is smaller than `NRT`, but flying there first strands you with two unused tickets.

**Pattern:** Euler path

**How to recognize it:** "Use all the tickets exactly once" is "use every edge exactly once". Airports repeat, so this is not about vertices.

**Brute force:** Backtrack in sorted order until the first full route: exponential time.

**Key idea:** Run Hierholzer and always take the **smallest** unused destination first. A choice that leads into a dead end is not a mistake: post-order moves that branch to the back. So the route takes the smallest next airport that still lets you use every ticket.

**Dry run:** on the example.

| Step | Action | Stack after | route after |
|---|---|---|---|
| 1 | fly JFK -> KUL | JFK KUL | |
| 2 | KUL has no ticket: pop | JFK | KUL |
| 3 | fly JFK -> NRT | JFK NRT | KUL |
| 4 | fly NRT -> JFK | JFK NRT JFK | KUL |
| 5 | pop three times | empty | KUL JFK NRT JFK |

Reversed: `JFK NRT JFK KUL`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<string> findItinerary(vector<vector<string>>& tickets) {
        // Largest first, so that back() of each list is the smallest destination.
        sort(tickets.rbegin(), tickets.rend());
        unordered_map<string, vector<string>> flights;
        for (auto& t : tickets) flights[t[0]].push_back(t[1]);

        vector<string> walk = {"JFK"}, route;
        while (!walk.empty()) {
            vector<string>& next = flights[walk.back()];
            if (next.empty()) {
                route.push_back(walk.back());
                walk.pop_back();
            } else {
                walk.push_back(next.back());
                next.pop_back();  // the ticket is used up
            }
        }
        reverse(route.begin(), route.end());
        return route;
    }
};

vector<string> run(vector<vector<string>> tickets) {
    return Solution().findItinerary(tickets);
}

int main() {
    assert((run({{"JFK", "KUL"}, {"JFK", "NRT"}, {"NRT", "JFK"}}) ==
            vector<string>{"JFK", "NRT", "JFK", "KUL"}));
    assert((run({{"JFK", "AAA"}}) == vector<string>{"JFK", "AAA"}));
    // The same ticket twice: both copies must be used.
    assert((run({{"JFK", "ATL"}, {"ATL", "JFK"}, {"JFK", "ATL"}}) ==
            vector<string>{"JFK", "ATL", "JFK", "ATL"}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(E log E) time, because of the sort. The walk is O(E) on average with a hash map, since codes have only 3 letters. O(E) space.

### P3. Valid Arrangement of Pairs ([LeetCode 2097](https://leetcode.com/problems/valid-arrangement-of-pairs/), Hard)

**Problem:** Reorder the pairs `[start, end]` so that each pair's end equals the next pair's start. An order is guaranteed to exist. There are up to 100,000 pairs and values up to 10^9.

**Example:** `[[7,9],[7,8],[8,7]]` gives `[[7,8],[8,7],[7,9]]`.

**Pattern:** Euler path

**How to recognize it:** "End equals next start" is the definition of a walk, and each pair is used once. So pairs are directed edges.

**Brute force:** Backtrack over orders of the pairs: exponential time.

**Key idea:** Two things differ from P2. The start is not given: it is the vertex with `out - in = 1`, or any vertex if none exists. And no dictionary order is asked, so nothing is sorted. Keep the explicit stack, because a recursion could go 100,000 calls deep. Hash maps handle the large values.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<vector<int>> validArrangement(vector<vector<int>>& pairs) {
        unordered_map<int, vector<int>> adj;
        unordered_map<int, int> balance;  // out - in
        for (auto& p : pairs) {
            adj[p[0]].push_back(p[1]);
            balance[p[0]]++;
            balance[p[1]]--;
        }
        int start = pairs[0][0];  // good enough for a circuit
        for (auto [v, b] : balance) {
            if (b == 1) start = v;  // a path has exactly one such vertex
        }
        vector<int> walk = {start}, route;
        while (!walk.empty()) {
            vector<int>& next = adj[walk.back()];
            if (next.empty()) {
                route.push_back(walk.back());
                walk.pop_back();
            } else {
                walk.push_back(next.back());
                next.pop_back();
            }
        }
        reverse(route.begin(), route.end());
        vector<vector<int>> result;
        for (int i = 1; i < (int)route.size(); i++) result.push_back({route[i - 1], route[i]});
        return result;
    }
};

bool isValid(vector<vector<int>> input) {
    vector<vector<int>> out = Solution().validArrangement(input);
    for (int i = 1; i < (int)out.size(); i++) {
        if (out[i - 1][1] != out[i][0]) return false;
    }
    sort(input.begin(), input.end());
    sort(out.begin(), out.end());
    return input == out;  // same pairs, each used once
}

int main() {
    vector<vector<int>> pairs = {{7, 9}, {7, 8}, {8, 7}};
    assert((Solution().validArrangement(pairs) == vector<vector<int>>{{7, 8}, {8, 7}, {7, 9}}));
    assert(isValid({{1, 2}}));                          // one pair
    assert(isValid({{1, 3}, {3, 2}, {2, 1}}));          // a circuit
    vector<vector<int>> chain;
    for (int i = 0; i < 100000; i++) chain.push_back({i, i + 1});
    assert(isValid(chain));  // a very deep walk
    cout << "All tests passed\n";
}
```

**Complexity:** O(E) time on average, because of the hash maps. O(E) space.

**Follow-up:** "What if an order may not exist?" Check the balances first, then check that the result has as many pairs as the input.

### P4. Cracking the Safe ([LeetCode 753](https://leetcode.com/problems/cracking-the-safe/), Hard)

**Problem:** A password has `n` digits, each from `0` to `k - 1`. The safe opens when the last `n` digits typed match it. Return a shortest string that is sure to open it. Here `k^n <= 4096`.

**Example:** `n = 2, k = 2` can give `"00110"`. It contains `00`, `01`, `11` and `10`.

**Pattern:** Euler path

**How to recognize it:** "Shortest string that contains **every** string of length n" is a de Bruijn sequence. Neighbor windows share n - 1 digits.

**Brute force:** Search for an order of all k^n codes where each overlaps the next by n - 1 digits. That is a Hamiltonian path search, with exponential time.

**Key idea:** Turn it around, as in [section 6](#6-de-bruijn-sequences). A vertex is the last n - 1 digits, stored as a number in base k. Typing digit `d` is an edge to `(node * k + d) % k^(n-1)`. Find an Euler circuit from vertex 0. The recursion goes at most 4097 calls deep, so it is safe.

**Dry run:** `n = 2, k = 2`. The vertices are `0` and `1`. Digits are tried in the order 0, 1.

| Step | Event | digits |
|---|---|---|
| 1 | at 0, use code 00, go to 0 | |
| 2 | at 0, use code 01, go to 1 | |
| 3 | at 1, use code 10, go to 0 | |
| 4 | 0 has no edge left: back out of 10 | 0 |
| 5 | at 1, use code 11, go to 1 | 0 |
| 6 | 1 has no edge left: back out of 11 | 01 |
| 7 | back out of 01 | 011 |
| 8 | back out of 00 | 0110 |

Reverse (still `0110`) and put the start vertex `0` in front: `00110`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    string crackSafe(int n, int k) {
        int nodeCount = 1;
        for (int i = 1; i < n; i++) nodeCount *= k;  // k^(n-1)
        vector<int> nextDigit(nodeCount, 0);
        string digits;
        visit(0, k, nextDigit, digits);
        reverse(digits.begin(), digits.end());
        return string(n - 1, '0') + digits;  // the start vertex, then one digit per edge
    }

private:
    void visit(int node, int k, vector<int>& nextDigit, string& digits) {
        while (nextDigit[node] < k) {
            int d = nextDigit[node]++;  // this edge is now used
            visit((node * k + d) % (int)nextDigit.size(), k, nextDigit, digits);
            digits.push_back(char('0' + d));  // post-order: after everything beyond the edge
        }
    }
};

// True if the answer has the shortest length and holds codes different windows.
bool opensAll(int n, int k, int codes) {
    string s = Solution().crackSafe(n, k);
    if ((int)s.size() != codes + n - 1) return false;
    if (*max_element(s.begin(), s.end()) >= '0' + k) return false;
    set<string> seen;
    for (int i = 0; i < codes; i++) seen.insert(s.substr(i, n));
    return (int)seen.size() == codes;
}

int main() {
    assert(Solution().crackSafe(2, 2) == "00110");
    assert(Solution().crackSafe(1, 1) == "0");  // one code
    assert(opensAll(1, 10, 10));  // n = 1: one vertex with 10 self-loops
    assert(opensAll(4, 8, 4096));
    cout << "All tests passed\n";
}
```

**Complexity:** O(k^n) time, because each edge is used once. O(k^n) space for the string, the pointers and the call stack.

### P5. Hamiltonian path with bitmask DP (Classic, Hard)

**Problem:** Given a directed graph with `1 <= n <= 20` vertices, return a path that visits every vertex exactly once, or an empty list.

**Example:** `n = 4`, edges `0->1, 0->2, 2->1, 1->3` give `[0, 2, 1, 3]`. Starting `0 -> 1 -> 3` leaves vertex 2 out.

**Pattern:** Bitmask DP

**How to recognize it:** "Every **vertex** exactly once" and n at most 20.

**Brute force:** Try all n! orders and check each in O(n): O(n! * n).

**Key idea:** For each set `mask`, store `ends[mask]`: the vertices where a path through exactly this set can end. It is a bitmask too. Vertex `v` of the set can be the end when some end of "`mask` without `v`" has an edge to `v`. If `into[v]` holds the vertices with an edge into `v`, that test is one AND.

**Dry run:** on the example. Sets that are not listed have no path.

| Set | mask (bits 3 2 1 0) | ends | Why |
|---|---|---|---|
| each single vertex | one bit | itself | |
| {0,1} | 0011 | 1 | 0 -> 1 |
| {0,2} | 0101 | 2 | 0 -> 2 |
| {1,2} | 0110 | 1 | 2 -> 1 |
| {1,3} | 1010 | 3 | 1 -> 3 |
| {0,1,2} | 0111 | 1 | 2 -> 1 |
| {0,1,3} | 1011 | 3 | 1 -> 3 |
| {1,2,3} | 1110 | 3 | 1 -> 3 |
| {0,1,2,3} | 1111 | 3 | 1 -> 3 |

Rebuild backwards: end at 3. Before it comes an end of {0,1,2} with an edge into 3: vertex 1. Then an end of {0,2} with an edge into 1: vertex 2. Then 0.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<int> hamiltonianPath(int n, const vector<pair<int, int>>& edges) {
    vector<int> into(n, 0);  // bit u of into[v] is set if u -> v
    for (auto [u, v] : edges) into[v] |= 1 << u;
    vector<int> ends(1 << n, 0);
    for (int mask = 1; mask < (1 << n); mask++) {
        for (int v = 0; v < n; v++) {
            if (!(mask >> v & 1)) continue;
            int before = mask ^ (1 << v);
            if (before == 0 || (ends[before] & into[v]) != 0) ends[mask] |= 1 << v;
        }
    }
    int mask = (1 << n) - 1, candidates = ends[mask];
    vector<int> path;
    while (candidates != 0) {
        int v = __builtin_ctz(candidates);  // index of the lowest set bit
        path.push_back(v);
        mask ^= 1 << v;
        candidates = ends[mask] & into[v];  // who can stand just before v
    }
    reverse(path.begin(), path.end());
    return path;
}

int main() {
    assert((hamiltonianPath(4, {{0, 1}, {0, 2}, {2, 1}, {1, 3}}) == vector<int>{0, 2, 1, 3}));
    assert(hamiltonianPath(1, {}) == vector<int>{0});
    assert(hamiltonianPath(3, {{0, 1}, {0, 2}}).empty());  // a fork
    assert((hamiltonianPath(3, {{2, 1}, {1, 0}, {0, 2}}).size() == 3));  // a ring
    cout << "All tests passed\n";
}
```

**Complexity:** O(2^n * n + E) time, because each set checks n vertices with one AND each. O(2^n + n) space.

**Follow-up:** "And a Hamiltonian **cycle**?" Allow only vertex 0 as a one-vertex start. At the end, test `ends[full] & into[0]`.

### P6. Find the Shortest Superstring ([LeetCode 943](https://leetcode.com/problems/find-the-shortest-superstring/), Hard)

**Problem:** Given at most 12 different words, each at most 20 letters, return a shortest string that contains all of them as substrings. No word is a substring of another.

**Example:** `["cabab", "baba", "ababc"]` gives `"cabababc"`, of length 8.

**Pattern:** Bitmask DP

**How to recognize it:** Every word must appear once, the **order** is free, and there are only 12. Each pair of words has its own overlap, which is a weight on a directed edge.

**Brute force:** Try all n! orders: 12! is about 479 million, each with string work.

**Key idea:** Let `overlap[i][j]` be the longest end of word i that is also a start of word j. Merging the words in some order gives length = total length - sum of neighbor overlaps. A shortest superstring is such a merge: sort the words by where they start in it. As no word contains another, they end in the same order, and neighbors cannot share more than their `overlap`. So find the Hamiltonian path with the **largest** total overlap.

Greedy (always merge the pair with the most overlap) fails here. It joins `cabab` and `ababc` first (4), then `baba` fits nowhere: length 10.

**Dry run:** the words are numbers 0, 1, 2. The overlaps are: 0->1 is 3, 0->2 is 4, 1->0 is 0, 1->2 is 3, 2->0 is 1, 2->1 is 0. A cell is the best total overlap of a path through the set that ends at that word.

| Set | ends at 0 | ends at 1 | ends at 2 |
|---|---|---|---|
| one word | 0 | 0 | 0 |
| {0,1} | 0 | 3 | |
| {0,2} | 1 | | 4 |
| {1,2} | | 0 | 3 |
| {0,1,2} | 4 | 4 | 6 |

The best is 6, ending at word 2, reached through word 1 and then word 0. Order 0, 1, 2 has length 14 - 6 = 8.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    string shortestSuperstring(vector<string>& words) {
        int n = words.size();
        vector<vector<int>> overlap(n, vector<int>(n, 0));
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                int len = min(words[i].size(), words[j].size());
                while (len > 0 && words[i].compare(words[i].size() - len, len, words[j], 0, len) != 0) len--;
                overlap[i][j] = len;
            }
        }
        vector<vector<int>> best(1 << n, vector<int>(n, -1)), parent = best;  // -1: no path
        for (int i = 0; i < n; i++) best[1 << i][i] = 0;
        for (int mask = 1; mask < (1 << n); mask++) {
            for (int v = 0; v < n; v++) {
                if (best[mask][v] < 0) continue;
                for (int to = 0; to < n; to++) {
                    if (mask >> to & 1) continue;
                    int bigger = mask | (1 << to), total = best[mask][v] + overlap[v][to];
                    if (total > best[bigger][to]) {
                        best[bigger][to] = total;
                        parent[bigger][to] = v;
                    }
                }
            }
        }
        int mask = (1 << n) - 1;
        int last = max_element(best[mask].begin(), best[mask].end()) - best[mask].begin();
        vector<int> order;
        while (last >= 0) {  // follow the parents
            order.push_back(last);
            int previous = parent[mask][last];
            mask ^= 1 << last;
            last = previous;
        }
        reverse(order.begin(), order.end());
        string result = words[order[0]];
        for (int i = 1; i < n; i++) result += words[order[i]].substr(overlap[order[i - 1]][order[i]]);
        return result;
    }
};

string solve(vector<string> words) {
    string s = Solution().shortestSuperstring(words);
    for (const string& w : words) assert(s.find(w) != string::npos);
    return s;
}

int main() {
    assert(solve({"cabab", "baba", "ababc"}) == "cabababc");
    assert(solve({"abc"}) == "abc");             // one word
    assert(solve({"ab", "cd"}).size() == 4);     // no overlap at all
    assert(solve({"catg", "ctaagt", "gcta", "ttca", "atgcatc"}).size() == 16);  // 25 - 9
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2 * L^2 + 2^n * n^2) time for words of length L: up to L overlap lengths per pair, each compared in O(L), then the DP. O(2^n * n + n * L) space.

## Common pitfalls

1. **Checking degrees only.** Two separate triangles have even degrees and no Euler circuit. Check connectivity too.
2. **Trusting the route length without the degree check.** On edges `0->1, 0->2`, a Hierholzer run that tries `0->1` first outputs `0 2 1`. That is E + 1 vertices, but `2->1` is not an edge.
3. **Adding a vertex when you enter it.** On the P2 example this gives `JFK KUL NRT JFK`, and no ticket goes `KUL->NRT`. Add it when you **leave**.
4. **A `visited` array on vertices.** In an Euler walk vertices repeat. Mark or remove **edges**.
5. **Undirected edges marked on one side only.** The walk then uses the edge twice. Give each edge an id.
6. **Bit test precedence.** `mask & 1 << v == 0` means `mask & ((1 << v) == 0)`. Write `(mask & (1 << v)) == 0`.

## Practice list

- [ ] [Gray Code](https://leetcode.com/problems/gray-code/) (LeetCode 89, Medium): a Hamiltonian cycle on bit strings, `i ^ (i >> 1)`.
- [ ] [Unique Paths III](https://leetcode.com/problems/unique-paths-iii/) (LeetCode 980, Hard): Hamiltonian paths on a tiny grid.
- [ ] [Shortest Path Visiting All Nodes](https://leetcode.com/problems/shortest-path-visiting-all-nodes/) (LeetCode 847, Hard): BFS over (node, mask).
- [ ] [Number of Squareful Arrays](https://leetcode.com/problems/number-of-squareful-arrays/) (LeetCode 996, Hard): count Hamiltonian paths, counting equal values once.
- [ ] [Add Edges to Make Degrees of All Nodes Even](https://leetcode.com/problems/add-edges-to-make-degrees-of-all-nodes-even/) (LeetCode 2508, Hard): case analysis on the odd vertices.
- [ ] [Find the Minimum Cost Array Permutation](https://leetcode.com/problems/find-the-minimum-cost-array-permutation/) (LeetCode 3149, Hard): a TSP cycle, then rebuild the smallest order.

## Interview questions

<details>
<summary><strong>Q1. What is the difference between an Euler path and a Hamiltonian path?</strong></summary>

An Euler path uses every edge once, and a Hamiltonian path visits every vertex once. Degrees and connectivity decide the first, and Hierholzer builds it in O(V + E). The second is NP-complete, so for small n I use bitmask DP.

</details>

<details>
<summary><strong>Q2. In a directed graph where in equals out everywhere, why is it enough to check connectivity while ignoring directions?</strong></summary>

Take an edge from u to v, and let R be everything reachable from v. No edge leaves R. The vertices of R are balanced, so the number of edges entering R equals the number leaving it, which is zero. So u is already in R. Every edge has a way back, so the arrows alone lead from any vertex that has edges to any other.

</details>

<details>
<summary><strong>Q3. Why does the bitmask state need the last vertex?</strong></summary>

The next edge and its cost depend on where you stand. Paths with the same set and the same end have the same futures, so you keep only the best. That turns n! orders into 2^n * n states.

</details>

<details>
<summary><strong>Q4. You are asked for a Hamiltonian path with n = 100,000. What do you do?</strong></summary>

No fast exact method is known, so I look for structure. In a DAG I check that neighbors in a topological order are joined. Or I remodel the items as edges, which gives an Euler problem. Otherwise I ask whether an approximation is acceptable.

</details>
