# Cuts, General Matching and Graph Theory

> **Level:** Expert · **Priority:** T3 · **Time:** 180 min · **Read first:** [Network flow](15-network-flow.md), [Bipartite matching](16-bipartite-matching.md) · **Next:** [Dynamic programming from zero](../09-dynamic-programming/01-dp-from-zero.md)

This chapter collects rare graph tools: global minimum cut, matching in any graph, tree shapes, counting spanning trees and a few classic theorems. They rarely appear in interviews. Learn to name the right tool, and study code only if you have time.

## Quick revision

- **Global minimum cut:** split all vertices into two non-empty groups with the smallest total weight of crossing edges. No source or sink is given.
- **Stoer-Wagner:** O(V^3), undirected, no negative weights. Repeat: order vertices by strongest link to the chosen set, record the cut around the last one, merge the last two.
- **Karger:** contract random edges until two groups remain. One run finds a given minimum cut with probability at least 2/(n(n-1)), so repeat many times.
- **Push-relabel:** max flow without paths. Push extra flow downhill, and raise a vertex that is stuck.
- **Blossom (Edmonds):** maximum matching in any graph. It shrinks odd cycles into one vertex. If n is about 20 or less, use bitmask DP instead.
- **Tree isomorphism:** give every subtree an id built from the **sorted** ids of its children. Root unrooted trees at their **centers** (1 or 2 of them).
- **Kirchhoff:** the number of spanning trees is the determinant of the Laplacian after you delete one row and the same column.
- **Cayley:** n labeled vertices have n^(n-2) possible trees. A **Prufer code** of length n-2 names each one.
- **Minimum arborescence** (cheapest directed spanning tree): Chu-Liu/Edmonds. Prim and Kruskal are wrong on directed graphs.
- **Dominator:** d dominates v if every path from the start to v passes through d.
- **Menger:** the most s-t paths that share no edge equals the fewest edges whose removal cuts s from t.
- **Lower bounds on flow:** force the minimum onto each edge, then repair the balance with a new source and sink.
- **Havel-Hakimi** tests a degree list. **Bron-Kerbosch** lists maximal cliques. A **planar** simple graph with V >= 3 has E <= 3V - 6.

## How to recognize it

Ask these questions. If all answers are yes, look for your tool in this chapter.

1. Does the question ask about the **structure** of a graph: how to cut it, pair its vertices, study its routes, compare its shape, count its trees, check its degrees or draw it?
2. Does a common tool fall short? For example, no source and sink are given, pairs are not limited to two sides, edges have directions, or each edge has a required minimum.
3. Do the limits fit? The heavy tools here cost about V^3, so V is a few hundred. Listing cliques is exponential, so V is far smaller.

| Words in the problem | What they point to |
|---|---|
| "split the network into two parts, cut the least capacity", no two special vertices | Global minimum cut: Stoer-Wagner |
| "small cut", "answer may fail with tiny probability" | Karger's random contraction |
| "pair up people", anyone may pair with anyone, odd cycles allowed | General matching: Blossom, or bitmask DP for tiny n |
| "same shape", "equal after renaming the nodes", "children in any order" | Canonical ids for trees |
| "how many ways to keep exactly n - 1 cables so that all stay connected" | Kirchhoff's theorem |
| "how many labeled trees", "node i must have degree d_i" | Cayley's formula and Prufer codes |
| "one-way links, every node reachable from the root, least cost" | Minimum arborescence |
| "which node must every route from the start pass through" | Dominators |
| "each pipe must carry at least x" | Flow with lower bounds |
| "most routes that share no road", "fewest roads to block" between A and B | Menger: max flow with capacity 1 |
| "list all groups where everyone knows everyone", n small | Bron-Kerbosch |
| "does a graph with these friend counts exist" | Havel-Hakimi |
| "can be drawn with no crossing lines", "how many regions" | Planarity and Euler's formula |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Separate a given s from a given t | [Max flow, min cut](15-network-flow.md) | One flow run answers it. A global cut may leave s and t together. |
| "which single edge or vertex disconnects the graph" | [Bridges and articulation points](13-bridges-and-articulation-points.md) | O(V + E). You only ask for cuts of size one. |
| Pairs only between two groups (workers and jobs) | [Bipartite matching](16-bipartite-matching.md) | There are no odd cycles, so simple augmenting paths are enough. |
| Best pairing with n about 20 or less, maybe with scores | [Bitmask DP](../09-dynamic-programming/12-bitmask-dp.md) | Much shorter to write, and scores are easy to add. |
| Cheapest way to connect everything, undirected | [Minimum spanning tree](11-minimum-spanning-tree.md) | Direction is what makes arborescence hard. |
| Left and right children must stay in place | [Tree construction and serialization](../07-trees/05-tree-construction-and-serialization.md) | Order matters, so you do not sort the children. |
| "largest group of friends" with large n | [NP-hard problems](../06-recursion-backtracking-greedy/09-np-hard-and-approximation.md) | Maximum clique is NP-hard. Look for a special graph in the statement. |
| Pairing problem on a tree | [Tree DP](../09-dynamic-programming/11-tree-dp.md) or greedy from the leaves | A tree has no cycles at all. |

## 1. The idea in plain English

Think of a city's road map. A flood planner asks for the cheapest set of roads whose closing breaks the city in two (a cut). A dance teacher asks how many pairs can form if only friends dance together (a matching). A collector asks if two maps are the same shape with other street names (isomorphism).

A tiny example of a cut. A **cut** splits the vertices into two non-empty groups. Its **weight** is the total weight of the edges with one end in each group.

```text
0 ---3--- 1 ---1--- 3
 \       /          |
  2     3           4
   \   /            |
     2 ------1----- 4
```

Cutting off one vertex costs 5, 7, 6, 5 or 5 (vertices 0 to 4). But the split `{0, 1, 2}` and `{3, 4}` crosses only the edges 1-3 and 2-4. It costs 1 + 1 = 2. So the best cut is not always around the weakest single vertex.

**In an interview** you will most likely never code these. A good answer names the problem, names the algorithm, states its cost and offers a simpler method for small limits.

## 2. Global minimum cut: Stoer-Wagner and Karger

The slow way tries all 2^(n-1) - 1 splits. A better way uses [max flow](15-network-flow.md): fix vertex 0, and compute the minimum cut between 0 and every other vertex t. Every split separates 0 from some t, so the smallest of these n - 1 results is the answer.

### 2.1 Stoer-Wagner

Stoer-Wagner needs no flow. It runs in **phases**.

1. Start a set A with any one vertex.
2. Again and again, add the outside vertex with the **largest total edge weight into A**.
3. Call the last two vertices added s (second to last) and t (last).
4. The **cut of the phase** puts t alone on one side. Record it.
5. **Merge** s and t into one vertex, adding up their edge weights. Start the next phase.

Stop when one vertex is left. The answer is the smallest cut of any phase.

The theorem behind it: the cut of the phase is a **minimum cut between s and t**. You can quote this fact, and you are unlikely to be asked to prove it. The rest follows in two cases. If the global minimum cut separates s and t, it cannot be cheaper than the best s-t cut, so this phase has found it. If it keeps s and t together, merging them does not destroy it. [P3](#p3-stoer-wagner-global-minimum-cut-classic-advanced) traces and codes this.

### 2.2 Karger's random contraction

To **contract** an edge means to merge its two ends into one vertex. Parallel edges stay, and edges that become loops are dropped. Karger's idea: contract random edges until two vertices remain. The edges between them form a cut.

Why does this find the minimum cut often enough? Let the minimum cut have k edges and let n vertices remain. Every vertex, merged or not, has at least k edges. Cutting it off is also a cut of the original graph. So there are at least nk/2 edges. A random edge belongs to the cut with probability at most 2/n. The cut survives all steps with probability at least:

```text
(1 - 2/n) * (1 - 2/(n-1)) * ... * (1 - 2/3)  =  2 / (n(n-1))
```

With about (n(n-1)/2) * ln n independent runs, the chance of missing it is at most 1/n. The **Karger-Stein** version shares the early, safe contractions between runs and takes about O(n^2 log^3 n) time in total.

Shuffling the edges once and joining them in that order with [union-find](07-union-find.md) gives the same random choices. The code below is for a connected graph with unit weights (repeat an edge to give it more weight).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Needs n >= 2 and a connected graph. The result can be too large, never too small.
int kargerMinCut(int n, vector<pair<int, int>> edges, int trials, mt19937& rng) {
    int best = INT_MAX;
    for (int trial = 0; trial < trials; trial++) {
        shuffle(edges.begin(), edges.end(), rng);
        vector<int> parent(n);
        iota(parent.begin(), parent.end(), 0);
        auto root = [&](int x) {
            while (parent[x] != x) x = parent[x] = parent[parent[x]];
            return x;
        };
        int groups = n;
        for (auto [u, v] : edges) {
            if (groups == 2) break;
            if (root(u) != root(v)) {  // skip loops of the contracted graph
                parent[root(u)] = root(v);
                groups--;
            }
        }
        int crossing = 0;
        for (auto [u, v] : edges) crossing += root(u) != root(v);
        best = min(best, crossing);
    }
    return best;
}

int main() {
    mt19937 rng(7);
    // Two fully linked groups of 4, joined by the edge 3-4.
    vector<pair<int, int>> edges = {{3, 4}};
    for (int base : {0, 4})
        for (int i = 0; i < 4; i++)
            for (int j = i + 1; j < 4; j++) edges.push_back({base + i, base + j});
    assert(kargerMinCut(8, edges, 300, rng) == 1);
    assert(kargerMinCut(2, {{0, 1}, {0, 1}}, 1, rng) == 2);          // two parallel edges
    assert(kargerMinCut(3, {{0, 1}, {1, 2}, {2, 0}}, 5, rng) == 2);  // every cut of a triangle
    cout << "All tests passed\n";
}
```

## 3. Push-relabel: the idea

[Augmenting path methods](15-network-flow.md) always keep a legal flow. **Push-relabel** breaks that rule for a while. A vertex may receive more than it sends. The extra amount is its **excess**.

Picture water. Every vertex has a **height**. Water moves only one step downhill.

- Start: the source has height n, all others 0. Fill every edge that leaves the source.
- **Push:** a vertex with excess sends flow along a **residual edge** to a neighbor exactly one level lower. A residual edge can still take flow: it has unused capacity, or it can undo flow sent the other way.
- **Relabel:** if there is no such neighbor, raise the vertex to 1 + the lowest neighbor it has spare capacity to.
- Stop when no vertex other than the source and the sink has excess.

Tiny example: `s -> a` with capacity 5, and `a -> t` with capacity 3. So n = 3.

| Step | Action | Height of a | Excess at a | Excess at t |
|---|---|---|---|---|
| 1 | fill `s -> a` | 0 | 5 | 0 |
| 2 | `a` is stuck: t is level with it. Relabel to 0 + 1 | 1 | 5 | 0 |
| 3 | push 3 from a to t, the edge is now full | 1 | 2 | 3 |
| 4 | only the way back to s (height 3) is left. Relabel to 3 + 1 | 4 | 2 | 3 |
| 5 | push 2 back to s | 4 | 0 | 3 |

The maximum flow is 3.

**Why the result is maximum.** The rules keep this true: along any residual edge, the height drops by at most 1. A path from s (height n) to t (height 0) has at most n - 1 edges, so it cannot drop n. Therefore no augmenting path ever exists. When the excess is gone, we have a legal flow with no augmenting path.

The general method is O(V^2 E). Serving active vertices in queue order (FIFO), as below, gives O(V^3). Always picking the highest one gives O(V^2 sqrt(E)).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// residual[u][v] starts as the capacity of u -> v. Needs s != t and no self-loops.
long long pushRelabel(vector<vector<long long>> residual, int s, int t) {
    int n = residual.size();
    vector<int> height(n, 0);
    vector<long long> excess(n, 0);
    queue<int> active;
    vector<int> current(n, 0);  // the next neighbor each vertex will try
    auto push = [&](int u, int v, long long amount) {
        residual[u][v] -= amount;
        residual[v][u] += amount;
        excess[u] -= amount;
        if (excess[v] == 0 && v != s && v != t) active.push(v);  // v becomes active now
        excess[v] += amount;
    };
    height[s] = n;
    for (int v = 0; v < n; v++)
        if (residual[s][v] > 0) push(s, v, residual[s][v]);
    while (!active.empty()) {
        int u = active.front();
        active.pop();
        while (excess[u] > 0) {
            int v = current[u];
            if (v == n) {  // every neighbor was tried and u is still loaded, so u must rise
                int lowest = INT_MAX;
                for (int w = 0; w < n; w++)
                    if (residual[u][w] > 0) lowest = min(lowest, height[w]);
                height[u] = lowest + 1;
                current[u] = 0;
            } else if (residual[u][v] > 0 && height[u] == height[v] + 1) {
                push(u, v, min(excess[u], residual[u][v]));
            } else {
                current[u]++;  // v cannot become useful again before u rises
            }
        }
    }
    return excess[t];
}

long long solve(int n, const vector<array<int, 3>>& edges, int s, int t) {
    vector<vector<long long>> capacity(n, vector<long long>(n, 0));
    for (auto [u, v, c] : edges) capacity[u][v] += c;
    return pushRelabel(capacity, s, t);
}

int main() {
    assert(solve(3, {{0, 1, 5}, {1, 2, 3}}, 0, 2) == 3);  // the traced example
    assert(solve(3, {{0, 1, 5}}, 0, 2) == 0);  // sink cannot be reached
    // The flow must undo a bad first choice through the middle edge 1 -> 2.
    assert(solve(4, {{0, 1, 1}, {0, 2, 1}, {1, 2, 1}, {1, 3, 1}, {2, 3, 1}}, 0, 3) == 2);
    cout << "All tests passed\n";
}
```

## 4. Matching in any graph: the Blossom idea

A **matching** is a set of edges where no two share a vertex. Think of pairing students into roommates. We want the most pairs.

The words match [bipartite matching](16-bipartite-matching.md):

- A vertex is **free** if no matching edge touches it. Otherwise its partner is its **mate**.
- An **augmenting path** starts and ends at free vertices. Its edges alternate: not matched, matched, not matched, and so on.
- Flip every edge on such a path and the matching grows by 1.
- **Berge's theorem:** a matching is maximum exactly when there is no augmenting path. A path lets you grow it. And if a larger matching exists, the edges that differ between the two contain such a path.

### 4.1 Why odd cycles break the simple search

Here `===` and `||` are matched edges. Vertices 0 and 5 are free.

```text
                3 --- 5
              / ||
0 --- 1 === 2   ||
              \ ||
                4
```

The path `0 - 1 === 2 - 4 === 3 - 5` is augmenting. A search from 0 labels a vertex **even** (it will try new edges) or **odd** (it only follows its matched edge). From 2, say it tries 3 first. Then 3 becomes odd and 4 becomes even. Vertex 3 is never expanded as even, so the edge 3-5 is never tried. So a search that labels each vertex only once can miss the path.

### 4.2 The fix

An edge between two even vertices of the same search closes an odd cycle. Edmonds called it a **blossom**. Every vertex in it can be reached as even, by going around the cycle one way or the other. So **shrink the blossom into one vertex**, mark all of it even and continue. Edmonds proved that the graph has an augmenting path exactly when the shrunk graph has one.

| Search step | What happens | Even vertices |
|---|---|---|
| start at 0 | 0 is the free root | 0 |
| edge 0-1 | 1 is odd, its mate 2 is even | 0, 2 |
| edge 2-3 | 3 is odd, its mate 4 is even | 0, 2, 4 |
| edge 2-4 | both ends are even: blossom {2, 3, 4} with base 2 | 0, 2, 4, 3 |
| edge 3-5 | 5 is free: augmenting path found | 0, 2, 4, 3 |

After flipping, the pairs are 0-1, 2-4 and 3-5.

The **base** of a blossom is its vertex closest to the root (the code also calls it the stem). The code builds no new graph. It stores `base[v]`, the base of the blossom that holds v. It runs in O(V^3).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Maximum matching in an undirected graph given as adjacency lists.
class Blossom {
    const vector<vector<int>>& graph;
    int n;
    vector<int> mate, parent, base;
    vector<char> even;
    queue<int> frontier;

    // The first blossom base that lies on both paths from a and b up to the root.
    int commonBase(int a, int b) {
        vector<char> onPath(n, 0);
        for (a = base[a];; a = base[parent[mate[a]]]) {
            onPath[a] = 1;
            if (mate[a] == -1) break;  // reached the free root
        }
        for (b = base[b]; !onPath[b]; b = base[parent[mate[b]]]) {}
        return b;
    }

    // Walks from v down to the stem, and sets parents so that the path can go either way round.
    void markPath(int v, int stem, int child, vector<char>& inside) {
        while (base[v] != stem) {
            inside[base[v]] = inside[base[mate[v]]] = 1;
            parent[v] = child;
            child = mate[v];
            v = parent[mate[v]];
        }
    }

    void shrink(int v, int u) {
        int stem = commonBase(v, u);
        vector<char> inside(n, 0);
        markPath(v, stem, u, inside);
        markPath(u, stem, v, inside);
        for (int i = 0; i < n; i++) {
            if (!inside[base[i]]) continue;
            base[i] = stem;
            if (!even[i]) { even[i] = 1; frontier.push(i); }  // old odd vertices turn even
        }
    }

    int findPath(int root) {  // returns the free end of an augmenting path, or -1
        parent.assign(n, -1);
        even.assign(n, 0);
        iota(base.begin(), base.end(), 0);
        frontier = queue<int>();
        frontier.push(root);
        even[root] = 1;
        while (!frontier.empty()) {
            int v = frontier.front();
            frontier.pop();
            for (int u : graph[v]) {
                if (base[v] == base[u] || mate[v] == u) continue;
                if (u == root || (mate[u] != -1 && parent[mate[u]] != -1)) {
                    shrink(v, u);  // u is even too, so this edge closes an odd cycle
                } else if (parent[u] == -1) {
                    parent[u] = v;  // u becomes odd
                    if (mate[u] == -1) return u;
                    even[mate[u]] = 1;
                    frontier.push(mate[u]);
                }
            }
        }
        return -1;
    }

public:
    explicit Blossom(const vector<vector<int>>& g) : graph(g), n(g.size()), mate(n, -1), base(n) {}

    vector<int> solve() {  // result[v] is the partner of v, or -1
        for (int root = 0; root < n; root++) {
            if (mate[root] != -1) continue;
            for (int end = findPath(root); end != -1;) {  // flip the path, from end to root
                int before = parent[end], next = mate[before];
                mate[end] = before;
                mate[before] = end;
                end = next;
            }
        }
        return mate;
    }
};

// Simple model for small n: pair the lowest unused vertex with someone, or skip it.
int slowMatching(const vector<vector<int>>& g, int used, vector<int>& memo) {
    int n = g.size(), v = 0;
    while (v < n && (used >> v & 1)) v++;
    if (v == n) return 0;
    if (memo[used] != -1) return memo[used];
    int best = slowMatching(g, used | 1 << v, memo);
    for (int u : g[v])
        if (!(used >> u & 1)) best = max(best, 1 + slowMatching(g, used | 1 << v | 1 << u, memo));
    return memo[used] = best;
}

int matchingSize(const vector<vector<int>>& g) {
    vector<int> mate = Blossom(g).solve();
    int matched = 0;
    for (int v = 0; v < (int)g.size(); v++) {
        if (mate[v] == -1) continue;
        assert(mate[mate[v]] == v);                                     // partners agree
        assert(find(g[v].begin(), g[v].end(), mate[v]) != g[v].end());  // and are neighbors
        matched++;
    }
    return matched / 2;
}

int main() {
    assert(matchingSize({{1}, {0, 2}, {1, 3, 4}, {2, 4, 5}, {2, 3}, {3}}) == 3);  // the picture
    assert(matchingSize({{1, 2}, {0, 2}, {0, 1}}) == 1);  // a triangle leaves one vertex free
    assert(matchingSize({}) == 0);
    mt19937 rng(11);
    for (int round = 0; round < 400; round++) {
        int n = 2 + rng() % 9;
        vector<vector<int>> g(n);
        for (int i = 0; i < n; i++)
            for (int j = i + 1; j < n; j++)
                if (rng() % 3 == 0) { g[i].push_back(j); g[j].push_back(i); }
        vector<int> memo(1 << n, -1);
        assert(matchingSize(g) == slowMatching(g, 0, memo));
    }
    cout << "All tests passed\n";
}
```

`slowMatching` is also your interview answer for tiny graphs: [bitmask DP](../09-dynamic-programming/12-bitmask-dp.md) in O(2^n * n). With edge **weights**, name the weighted blossom algorithm and stop there.

## 5. Two directed-graph ideas

### 5.1 Minimum arborescence

An **arborescence** rooted at r is a directed spanning tree: every other vertex has exactly one incoming edge, and r can reach all of them. We want the cheapest one.

```text
edges:  0->1 (5)    0->2 (6)    1->2 (3)    2->1 (1)    root = 0
```

Growing from the root like Prim takes `0->1` and then `1->2`, for a cost of 8. The best answer is `0->2` and `2->1`, for 7.

**Chu-Liu/Edmonds** does this:

1. Every vertex except the root picks its cheapest incoming edge. Here 1 picks `2->1` (1) and 2 picks `1->2` (3).
2. If the picked edges have no cycle, they are the answer.
3. Otherwise pay for the cycle (1 + 3 = 4) and **contract** it into one vertex.
4. An edge entering the cycle at v would replace the picked edge of v. So its new weight is its old weight minus that picked weight. `0->1` becomes 5 - 1 = 4. `0->2` becomes 6 - 3 = 3.
5. Edges inside the cycle disappear, and other edges keep their weight. Repeat on the smaller graph. It picks the weight 3, for a total of 4 + 3 = 7.

To expand, keep `0->2`, drop the cycle edge into 2, and keep `2->1`. The simple version is O(VE). Faster versions use mergeable heaps and take O(E log V). If some vertex cannot be reached from the root, no answer exists.

### 5.2 Dominator trees

In a directed graph with a start vertex r, vertex d **dominates** v if every path from r to v goes through d.

```text
0 -> 1 -> 3 -> 4
0 -> 2 -> 3
```

Vertex 3 dominates 4. Neither 1 nor 2 dominates 3, because the other path avoids it. Linking every vertex to its closest dominator (other than itself) gives a tree: 1, 2 and 3 hang under 0, and 4 under 3.

- **Small graphs:** delete d and run [DFS](02-bfs-and-dfs.md) from r. The reachable vertices that are now lost are the ones d dominates. All pairs take O(V(V + E)).
- **A DAG** (directed graph with no cycle): go in [topological order](06-topological-sort.md). The parent of v is the [lowest common ancestor](../12-advanced-data-structures/09-lca-and-binary-lifting.md), in the tree built so far, of all vertices reachable from r that have an edge into v.
- **General graphs:** the Lengauer-Tarjan algorithm runs in near-linear time. Compilers and memory profilers use dominators.

## 6. Shorter topics

### 6.1 Flow with lower bounds and circulations

Now each edge has a range: its flow must be at least `low` and at most `high`. A **circulation** is a flow with no source or sink: every vertex receives exactly what it sends. Use it for "each pipe must carry at least x".

```text
a->b [2,5]    b->c [1,3]    c->a [0,4]
```

1. Force `low` onto every edge. The edge keeps capacity `high - low`.
2. Let balance(v) = forced inflow - forced outflow. Here a is -2, b is +1, c is +1.
3. Add a new source S and sink T. If balance is positive, add `S -> v` with that capacity. If negative, add `v -> T` with its size.
4. A valid circulation exists **exactly when** the max flow from S to T fills all edges out of S. This works both ways: such a flow plus the forced amounts is a valid circulation, and a valid circulation minus them gives such a flow.

Here the max flow is 2, which fills `S -> b` and `S -> c`. It uses 1 unit on `b -> c` and 2 on `c -> a`. Adding the forced amounts gives 2 on every edge.

With a real source s and sink t, first add the edge `t -> s` with unlimited capacity, then check as above. The flow on that edge is the value of one valid s-t flow. Remove it, S and T. In the remaining residual graph, extra flow from s to t raises the value to the maximum. Flow from t to s lowers it to the minimum (do not go below value 0).

### 6.2 Menger's theorem

- **Edges:** the largest number of s-t paths that share no edge equals the fewest edges you must remove to cut s off from t.
- **Vertices** (s and t not adjacent): the largest number of paths that share no middle vertex equals the fewest other vertices you must remove.

In a square with paths `0-1-3` and `0-2-3`, there are 2 disjoint paths, and you must remove both 1 and 2. This is max-flow min-cut with capacities of 1. For the vertex version, split each v other than s and t into `v_in -> v_out` with capacity 1, as in [network flow](15-network-flow.md).

### 6.3 Bron-Kerbosch: all maximal cliques

A **clique** is a set of vertices that are all linked to each other. It is **maximal** when no other vertex can be added. With edges 0-1, 0-2, 1-2 and 2-3, the maximal cliques are `{0,1,2}` and `{2,3}`.

The recursion keeps three sets: R (the current clique), P (vertices that may still join) and X (vertices that could join but were already tried). Report R when P and X are both empty. A **pivot** u saves work: skip the neighbors of u in this loop, because every maximal clique here contains u or some non-neighbor of u.

There can be as many as about 3^(n/3) maximal cliques, and the pivot version runs in O(3^(n/3)). Use it only for small n, such as 40.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

using Mask = unsigned long long;  // a set of at most 64 vertices

void bronKerbosch(const vector<Mask>& near, Mask r, Mask p, Mask x, vector<Mask>& found) {
    if (p == 0 && x == 0) { found.push_back(r); return; }
    int pivot = __builtin_ctzll(p | x);
    for (Mask rest = p | x; rest; rest &= rest - 1) {
        int u = __builtin_ctzll(rest);
        if (__builtin_popcountll(p & near[u]) > __builtin_popcountll(p & near[pivot])) pivot = u;
    }
    for (Mask todo = p & ~near[pivot]; todo; todo &= todo - 1) {
        int v = __builtin_ctzll(todo);
        Mask bit = 1ULL << v;
        bronKerbosch(near, r | bit, p & near[v], x & near[v], found);
        p &= ~bit;  // all cliques with v are done
        x |= bit;
    }
}

vector<Mask> maximalCliques(int n, const vector<pair<int, int>>& edges) {  // 1 <= n <= 63, no loops
    vector<Mask> near(n, 0), found;
    for (auto [u, v] : edges) { near[u] |= 1ULL << v; near[v] |= 1ULL << u; }
    bronKerbosch(near, 0, (1ULL << n) - 1, 0, found);
    sort(found.begin(), found.end());
    return found;
}

int main() {
    // {0,1,2} is the mask 7, and {2,3} is the mask 12.
    assert((maximalCliques(4, {{0, 1}, {0, 2}, {1, 2}, {2, 3}}) == vector<Mask>{7, 12}));
    assert((maximalCliques(3, {}) == vector<Mask>{1, 2, 4}));  // lone vertices
    vector<pair<int, int>> twoSides;
    for (int u = 0; u < 3; u++)
        for (int v = 3; v < 6; v++) twoSides.push_back({u, v});
    assert(maximalCliques(6, twoSides).size() == 9);  // no triangles: each edge is maximal
    cout << "All tests passed\n";
}
```

### 6.4 Prufer codes and Cayley's formula

In a **labeled** tree the vertices are numbered, so two trees differ if their edge sets differ. A **Prufer code** writes such a tree on n >= 2 vertices as n - 2 numbers. Repeat until two vertices remain: remove the **smallest leaf** and write down its neighbor.

```text
edges 0-3, 1-3, 2-4, 3-4
remove 0, write 3;  remove 1, write 3;  remove 2, write 4   ->   code [3, 3, 4]
```

To decode, give each label a degree of 1 plus its count in the code. For each number x in order, link x to the smallest leaf and lower both degrees. Link the last two leaves. This takes O(n log n) with a [heap](../07-trees/11-heap-from-zero.md).

Every code of length n - 2 over n labels gives exactly one tree, and the reverse. So there are **n^(n-2)** labeled trees (**Cayley's formula**): 16 for n = 4.

A vertex appears in the code (degree - 1) times. So the number of trees where vertex i has degree d_i is `(n-2)! / ((d_0-1)! * (d_1-1)! * ...)`, when the degrees are at least 1 and sum to 2n - 2.

### 6.5 Havel-Hakimi: can these degrees exist?

Given a list of degrees, is there a **simple** graph (no loops, no repeated edges) that has them? Take the largest degree d, remove it, and subtract 1 from the next d largest. Repeat. If you run out of entries or go below zero, the answer is no.

```text
[3,3,2,2,2] -> [2,1,1,2] -> sorted [2,2,1,1] -> [1,0,1] -> sorted [1,1,0] -> [0,0]    yes
[3,3,1,1]   -> [2,0,0]   -> [-1,-1]                                                   no
```

It works because if any graph exists, you can swap edges until the largest vertex is linked to the next d largest. The reverse is easy: add that vertex back. An even sum is needed but is not enough, as `[3,3,1,1]` shows. The code below takes O(n^2 log n).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

bool isGraphical(vector<int> degree) {  // degrees are not negative
    while (!degree.empty()) {
        sort(degree.rbegin(), degree.rend());
        int d = degree[0];
        degree.erase(degree.begin());
        if (d > (int)degree.size()) return false;
        for (int i = 0; i < d; i++)
            if (--degree[i] < 0) return false;
    }
    return true;
}

int main() {
    assert(isGraphical({3, 3, 2, 2, 2}));
    assert(!isGraphical({3, 3, 1, 1}));  // even sum, still impossible
    assert(isGraphical({0}) && !isGraphical({1}));
    cout << "All tests passed\n";
}
```

### 6.6 Planarity and Euler's formula

A graph is **planar** if you can draw it on paper with no edges crossing. For such a drawing of a connected graph, **V - E + F = 2**. F counts the faces (regions), including the outside one. With C connected parts, V - E + F = 1 + C.

A square with one diagonal has V = 4 and E = 5, so F = 3: two triangles and the outside.

Take a connected simple planar graph with V >= 3. Each face has at least 3 edge sides, and each edge has 2. So 3F <= 2E. With Euler's formula this gives **E <= 3V - 6**. Adding edges can connect any graph, so this bound needs no "connected". Without triangles, E <= 2V - 4.

- Five vertices all linked (K5): 10 > 9, so not planar.
- Three houses each linked to three wells (K3,3): no triangles, and 9 > 8, so not planar.
- Passing the test proves nothing. K5 plus many lone vertices passes it.

Kuratowski's theorem: a graph is planar exactly when no part of it is K5 or K3,3, where each of their edges may be stretched into a path through extra vertices.

## 7. Solved problems

### P1. Tree isomorphism with canonical hashing (Classic, Medium)

**Problem:** You get two trees, each as a list of n - 1 edges on vertices 0 to n - 1. Decide whether you can rename the vertices of one tree to get the other.

**Example:** These two trees are the same shape, so the answer is `true`. In each, one vertex has two leaf neighbors and a path of length 2.

```text
A:  0 - 1 - 2 - 3          B:  0 - 3 - 4 - 2
        |                          |
        4                          1
```

**Pattern:** Tree DFS, Hashing

**How to recognize it:** the question is whether renaming vertices turns one tree into the other. Similar wordings are "same shape" and "children in any order".

**Brute force:** Try all n! renamings and check every edge, for O(n! * n) time. Comparing the sorted degree lists is fast but wrong: two different trees can share them.

**Key idea:** First take **rooted** trees. Two subtrees have the same shape exactly when their children can be matched into pairs of the same shape. So describe a vertex by the **sorted list of its children's ids**. A map gives each new list the next free number. Equal lists get equal ids, with no collisions.

Our trees have no root. A **center** is what remains after you peel off all current leaves, round after round, until at most 2 vertices are left. Renaming keeps centers as centers. So root A at one of its centers, and try each center of B. If some pair of ids is equal, the rooted trees match, so the trees match. If the trees match, A's center maps to a center of B, so some pair is equal.

**Dry run:** The centers are {2, 1} for A and {3, 4} for B. Both trees share one map.

| Rooted at | Vertices, in the order they finish | Child list of each | Ids | Root id |
|---|---|---|---|---|
| A at 2 | 0, 4, 1, 3, 2 | [], [], [0,0], [], [0,1] | 0, 0, 1, 0, 2 | 2 (target) |
| B at 3 | 0, 1, 2, 4, 3 | [], [], [], [0], [0,0,3] | 0, 0, 0, 3, 4 | 4, no match |
| B at 4 | 0, 1, 3, 2, 4 | [], [], [0,0], [], [0,1] | 0, 0, 1, 0, 2 | 2, match |

The first center of B fails. You must try both.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    using Tree = vector<vector<int>>;

    Tree build(const vector<pair<int, int>>& edges) {
        Tree tree(edges.size() + 1);
        for (auto [u, v] : edges) { tree[u].push_back(v); tree[v].push_back(u); }
        return tree;
    }

    vector<int> centers(const Tree& tree) {
        int n = tree.size(), remaining = n;
        vector<int> degree(n), layer;
        for (int v = 0; v < n; v++) {
            degree[v] = tree[v].size();
            if (degree[v] <= 1) layer.push_back(v);
        }
        while (remaining > 2) {  // peel one layer of leaves
            remaining -= layer.size();
            vector<int> next;
            for (int v : layer)
                for (int u : tree[v])
                    if (--degree[u] == 1) next.push_back(u);
            layer = next;
        }
        return layer;
    }

    int encode(const Tree& tree, int v, int parent, map<vector<int>, int>& ids) {
        vector<int> children;
        for (int u : tree[v])
            if (u != parent) children.push_back(encode(tree, u, v, ids));
        sort(children.begin(), children.end());  // child order must not matter
        // emplace keeps the old id if this list was seen before
        return ids.emplace(children, (int)ids.size()).first->second;
    }

public:
    bool isIsomorphic(const vector<pair<int, int>>& first, const vector<pair<int, int>>& second) {
        if (first.size() != second.size()) return false;
        Tree a = build(first), b = build(second);
        map<vector<int>, int> ids;  // shared, so that ids can be compared
        int target = encode(a, centers(a)[0], -1, ids);
        for (int c : centers(b))
            if (encode(b, c, -1, ids) == target) return true;
        return false;
    }
};

int main() {
    Solution solution;
    assert(solution.isIsomorphic({{0, 1}, {1, 2}, {2, 3}, {1, 4}}, {{3, 0}, {3, 1}, {3, 4}, {4, 2}}));
    assert(solution.isIsomorphic({}, {}));  // one vertex each
    // Same degrees, different shape: arms of length 1, 2, 3 against 2, 2, 2.
    assert(!solution.isIsomorphic({{0, 1}, {0, 2}, {2, 3}, {0, 4}, {4, 5}, {5, 6}},
                                  {{0, 1}, {1, 2}, {0, 3}, {3, 4}, {0, 5}, {5, 6}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time. All child lists together hold fewer than n ids, so sorting them and looking them up in the map each cost O(n log n) in total. O(n) space for the trees, the map and the recursion stack.

**Edge cases:** one vertex; two vertices; different sizes. A very long path can overflow the recursion stack, so then process the vertices in reverse BFS order.

**Follow-up:** "Can you do it with numbers only?" Set `hash(v)` to the sum of `mix(hash(child))`, where `mix` is a well-scrambling function with a random seed. It is fast, but different shapes can collide with a small chance.

### P2. Count spanning trees with Kirchhoff's theorem (Classic, Hard)

**Problem:** Count the spanning trees of an undirected graph with n vertices (1 <= n <= 500), modulo 1,000,000,007. A **spanning tree** is a set of n - 1 edges that connects all vertices. Repeated edges count as different edges.

**Example:** a square 0-1-2-3 with the diagonal 0-2 has `8`. There are 10 ways to pick 3 of its 5 edges, and 2 of them form a triangle.

**Pattern:** Gaussian elimination, Combinatorics

**How to recognize it:** "In how many ways can you keep just enough links so that everything stays connected?" The graph is arbitrary, and n <= 500 suits O(n^3).

**Brute force:** Try every set of n - 1 edges and test it with union-find. There are C(m, n - 1) sets of about n steps each, which is exponential.

**Key idea:** Build the **Laplacian** matrix: entry (v, v) is the degree of v, and entry (u, v) is minus the number of edges between u and v. **Kirchhoff's theorem:** delete any one row and the same column. The determinant of what is left is the number of spanning trees. A **determinant** is one number computed from a square matrix. Get it with [Gaussian elimination](../11-math-geometry-games/09-gaussian-elimination-and-xor-basis.md): adding a multiple of one row to another keeps it. Once all entries below the diagonal are 0, it is the product of the diagonal.

**Dry run:** The full matrix for the example, and the part left after deleting row 0 and column 0:

```text
 3 -1 -1 -1
-1  2 -1  0              2 -1  0
-1 -1  3 -1     ->      -1  3 -1
-1  0 -1  2              0 -1  2
```

| Column | Pivot | Row operation | Changed row | Product of pivots |
|---|---|---|---|---|
| 1 | 2 | row 2 + (1/2) row 1 | `0, 5/2, -1` | 2 |
| 2 | 5/2 | row 3 + (2/5) row 2 | `0, 0, 8/5` | 5 |
| 3 | 8/5 | none | none | 8 |

The code works modulo a prime, where dividing means multiplying by the [modular inverse](../11-math-geometry-games/03-modular-arithmetic.md). Swapping two rows flips the sign.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    static constexpr long long MOD = 1000000007;

    long long power(long long base, long long exponent) {
        long long result = 1;
        for (; exponent > 0; exponent /= 2, base = base * base % MOD)
            if (exponent % 2) result = result * base % MOD;
        return result;
    }

public:
    int countSpanningTrees(int n, const vector<pair<int, int>>& edges) {
        vector<vector<long long>> lap(n, vector<long long>(n, 0));
        for (auto [u, v] : edges) {
            if (u == v) continue;  // a loop is never part of a tree
            lap[u][u]++; lap[v][v]++;
            lap[u][v]--; lap[v][u]--;
        }
        for (auto& row : lap)
            for (long long& x : row) x = (x % MOD + MOD) % MOD;
        long long det = 1;
        for (int col = 1; col < n; col++) {  // starting at 1 deletes row 0 and column 0
            int pivot = col;
            while (pivot < n && lap[pivot][col] == 0) pivot++;
            if (pivot == n) return 0;
            if (pivot != col) { swap(lap[pivot], lap[col]); det = (MOD - det) % MOD; }
            det = det * lap[col][col] % MOD;
            long long inverse = power(lap[col][col], MOD - 2);
            for (int row = col + 1; row < n; row++) {
                long long factor = lap[row][col] * inverse % MOD;
                for (int k = col; k < n; k++)
                    lap[row][k] = (lap[row][k] - factor * lap[col][k] % MOD + MOD) % MOD;
            }
        }
        return det;
    }
};

int slowCount(int n, const vector<pair<int, int>>& edges) {
    int m = edges.size(), total = 0;
    for (int mask = 0; mask < (1 << m); mask++) {
        if (__builtin_popcount(mask) != n - 1) continue;
        vector<int> parent(n);
        iota(parent.begin(), parent.end(), 0);
        auto root = [&](int x) { while (parent[x] != x) x = parent[x]; return x; };
        bool acyclic = true;
        for (int i = 0; i < m && acyclic; i++) {
            if (!(mask >> i & 1)) continue;
            int a = root(edges[i].first), b = root(edges[i].second);
            if (a == b) acyclic = false;
            else parent[a] = b;
        }
        total += acyclic;  // n - 1 edges and no cycle means a spanning tree
    }
    return total;
}

int main() {
    Solution solution;
    assert(solution.countSpanningTrees(4, {{0, 1}, {1, 2}, {2, 3}, {3, 0}, {0, 2}}) == 8);
    assert(solution.countSpanningTrees(1, {}) == 1);
    assert(solution.countSpanningTrees(3, {{0, 1}}) == 0);                  // not connected
    assert(solution.countSpanningTrees(2, {{0, 1}, {0, 1}, {0, 1}, {1, 1}}) == 3);
    vector<pair<int, int>> complete;
    for (int u = 0; u < 6; u++)
        for (int v = u + 1; v < 6; v++) complete.push_back({u, v});
    assert(solution.countSpanningTrees(6, complete) == 1296);  // Cayley: 6^4
    mt19937 rng(5);
    for (int round = 0; round < 400; round++) {
        int n = 1 + rng() % 5, m = rng() % 9;
        vector<pair<int, int>> edges;
        for (int i = 0; i < m; i++) edges.push_back({(int)(rng() % n), (int)(rng() % n)});
        assert(solution.countSpanningTrees(n, edges) == slowCount(n, edges));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^3 + m + n log MOD) time: m edges fill the matrix, elimination is cubic, and each column needs one inverse. O(n^2) space for the matrix.

**Edge cases:** n = 1 (the answer is 1); a disconnected graph (0); loops (ignore). A true count that is a multiple of the modulus also gives 0.

**Follow-up:** "And for a directed graph?" To count trees whose edges point away from root r, put the **in-degree** on the diagonal, subtract 1 at (u, v) for each edge u -> v, and delete row r and column r.

### P3. Stoer-Wagner global minimum cut (Classic, Advanced)

**Problem:** An undirected graph has n vertices (2 <= n <= 500) and edges with non-negative weights. Find the smallest total weight whose removal splits the vertices into two non-empty groups, and return one group.

**Example:** For the graph in [section 1](#1-the-idea-in-plain-english) the answer is weight `2` with group `{3, 4}`, because only the edges 1-3 and 2-4 leave that group.

**Pattern:** Global min cut

**How to recognize it:** "Break the network into two parts as cheaply as possible", with no source or sink named. Weights are not negative, edges have no direction, and n is a few hundred.

**Brute force:** Try all 2^(n-1) - 1 splits and add up the crossing edges of each, for O(2^n * m) time.

**Key idea:** The vertex added last in a phase gives a minimum cut between it and the one before. Record that cut, merge the two and repeat, as in [section 2.1](#21-stoer-wagner).

**Dry run:** Ties go to the smaller vertex. A number in parentheses is the total weight into A at the moment of adding.

| Phase | Order of adding | s, t | Cut of the phase | Best | New merged vertex |
|---|---|---|---|---|---|
| 1 | 0, 1 (3), 2 (5), 3 (1), 4 (5) | 3, 4 | 5 | 5 | {3,4} |
| 2 | 0, 1 (3), 2 (5), {3,4} (2) | 2, {3,4} | 2 | 2 | {2,3,4} |
| 3 | 0, 1 (3), {2,3,4} (6) | 1, {2,3,4} | 6 | 2 | {1,2,3,4} |
| 4 | 0, {1,2,3,4} (5) | 0, {1,2,3,4} | 5 | 2 | done |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    // Each edge is {u, v, weight}. Returns the cut weight and the vertices on one side.
    pair<long long, vector<int>> globalMinCut(int n, const vector<array<int, 3>>& edges) {
        vector<vector<long long>> w(n, vector<long long>(n, 0));
        for (auto [u, v, weight] : edges) {
            if (u == v) continue;
            w[u][v] += weight;
            w[v][u] += weight;
        }
        vector<vector<int>> members(n);  // original vertices inside each merged vertex
        vector<int> alive(n), side;
        for (int v = 0; v < n; v++) { members[v] = {v}; alive[v] = v; }
        long long best = LLONG_MAX;
        while (alive.size() > 1) {
            vector<long long> link(n, 0);  // total weight from each vertex into A
            vector<char> inA(n, 0);
            int s = -1, t = -1;
            for (int step = 0; step < (int)alive.size(); step++) {
                int pick = -1;
                for (int v : alive)
                    if (!inA[v] && (pick == -1 || link[v] > link[pick])) pick = v;
                inA[pick] = 1;
                s = t;
                t = pick;
                for (int v : alive)
                    if (!inA[v]) link[v] += w[pick][v];  // link[t] freezes once t is in A
            }
            if (link[t] < best) { best = link[t]; side = members[t]; }
            for (int v : alive) {  // merge t into s
                if (v == s || v == t) continue;
                w[s][v] += w[t][v];
                w[v][s] = w[s][v];
            }
            members[s].insert(members[s].end(), members[t].begin(), members[t].end());
            alive.erase(find(alive.begin(), alive.end(), t));
        }
        return {best, side};
    }
};

long long cutWeight(const vector<array<int, 3>>& edges, int mask) {
    long long total = 0;
    for (auto [u, v, weight] : edges)
        if ((mask >> u & 1) != (mask >> v & 1)) total += weight;
    return total;
}

int main() {
    Solution solution;
    vector<array<int, 3>> example = {{0, 1, 3}, {0, 2, 2}, {1, 2, 3}, {1, 3, 1}, {2, 4, 1}, {3, 4, 4}};
    auto [weight, side] = solution.globalMinCut(5, example);
    assert(weight == 2 && (side == vector<int>{3, 4}));
    assert(solution.globalMinCut(2, {}).first == 0);  // already split
    assert(solution.globalMinCut(2, {{0, 1, 2000000000}, {1, 0, 2000000000}}).first == 4000000000LL);
    mt19937 rng(9);
    for (int round = 0; round < 500; round++) {
        int n = 2 + rng() % 6;
        vector<array<int, 3>> edges;
        for (int i = rng() % 14; i > 0; i--)
            edges.push_back({(int)(rng() % n), (int)(rng() % n), (int)(rng() % 10)});
        long long slow = LLONG_MAX;
        for (int mask = 1; mask + 1 < (1 << n); mask++) slow = min(slow, cutWeight(edges, mask));
        auto result = solution.globalMinCut(n, edges);
        int mask = 0;
        for (int v : result.second) mask |= 1 << v;
        assert(result.first == slow);
        assert(mask > 0 && mask + 1 < (1 << n) && cutWeight(edges, mask) == slow);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^3 + m) time: m edges fill the matrix, there are n - 1 phases, and each picks up to n vertices with O(n) work per pick. O(n^2 + m) space including the input.

**Edge cases:** a disconnected graph (answer 0); parallel edges (add their weights); large weights (use `long long`).

**Follow-up:** "What if the edges have directions?" Stoer-Wagner no longer works. Fix vertex 0, and run max flow from 0 to every t and from every t to 0. Take the smallest of these 2(n - 1) values.

## Common pitfalls

1. **Checking only single vertices for a global cut.** In the section 1 graph every single vertex costs at least 5, but the answer is 2.
2. **Using Stoer-Wagner with directions or negative weights.** The phase theorem holds only for undirected edges with weights of 0 or more. With negative weights the problem contains maximum cut, which is NP-hard. With directions, use max flow (the P3 follow-up).
3. **Running the bipartite matching search on a general graph.** An odd cycle can hide an augmenting path. Use Blossom, or bitmask DP for small n.
4. **Comparing tree codes without sorting the children**, or rooting both trees at vertex 0. Neither choice survives renaming. Sort, and root at centers.
5. **Hashing a tree as `1 + sum of child hashes`.** That is only the subtree size. Scramble each child hash before adding.
6. **Taking the determinant of the whole Laplacian.** It is always 0, because every row sums to 0. Delete one row and the same column, and flip the sign on each row swap.
7. **Reading E <= 3V - 6 as proof of planarity.** It can only prove that a graph is **not** planar. To prove planarity, draw it or run a planarity test.

## Practice list

- [ ] [Minimum Height Trees](https://leetcode.com/problems/minimum-height-trees/) (LeetCode 310, Medium): peel leaves to find the centers.
- [ ] [Flip Equivalent Binary Trees](https://leetcode.com/problems/flip-equivalent-binary-trees/) (LeetCode 951, Medium): children may swap places.
- [ ] [Find Duplicate Subtrees](https://leetcode.com/problems/find-duplicate-subtrees/) (LeetCode 652, Medium): give each subtree an id, keeping left and right apart.
- [ ] [Regions Cut By Slashes](https://leetcode.com/problems/regions-cut-by-slashes/) (LeetCode 959, Medium): count faces or use union-find.
- [ ] [Maximum Compatibility Score Sum](https://leetcode.com/problems/maximum-compatibility-score-sum/) (LeetCode 1947, Medium): pair two small groups with a bitmask.
- [ ] [Minimum Number of Days to Disconnect Island](https://leetcode.com/problems/minimum-number-of-days-to-disconnect-island/) (LeetCode 1568, Hard): the answer is at most 2, so look for articulation points.
- [ ] [Delete Duplicate Folders in System](https://leetcode.com/problems/delete-duplicate-folders-in-system/) (LeetCode 1948, Hard): canonical ids for folder subtrees.

## Interview questions

<details>
<summary><strong>Q1. How would you find the minimum cut of a network when no source or sink is given?</strong></summary>

For an undirected graph, fix one vertex and run max flow to each of the others, because every cut separates it from someone. If weights are not negative, Stoer-Wagner does it in O(V^3) without flow code.

</details>

<details>
<summary><strong>Q2. Why is matching harder in a general graph than in a bipartite graph?</strong></summary>

A general graph has odd cycles. A search that gives each vertex one label, even or odd, can then miss an augmenting path. Edmonds' Blossom algorithm shrinks such a cycle into one vertex and continues, in O(V^3) for the usual version.

</details>

<details>
<summary><strong>Q3. You must pair 18 people for the highest total score, and anyone can pair with anyone. What do you write?</strong></summary>

Bitmask DP, where the state is the set of people already handled. I take the lowest free person and try every partner. This is O(2^n * n), a few million steps, and much safer than coding a weighted blossom.

</details>

<details>
<summary><strong>Q4. How many spanning trees does a graph have?</strong></summary>

I use Kirchhoff's theorem: build the Laplacian, delete one row and the same column, and take the determinant in O(n^3). For a complete graph on n >= 2 labeled vertices the answer is n^(n-2), which is Cayley's formula.

</details>
