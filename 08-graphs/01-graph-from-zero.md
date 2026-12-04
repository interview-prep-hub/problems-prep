# Graphs From Zero

> **Level:** Beginner · **Priority:** T1 · **Time:** 150 min · **Read first:** [Big-O from zero](../00-start-here/03-big-o-from-zero.md), [C++ and the STL](../00-start-here/04-cpp-stl-for-problem-solving.md) · **Next:** [BFS and DFS](02-bfs-and-dfs.md)

A graph is a set of things plus a set of connections between pairs of them. This chapter teaches the words, the ways to store a graph in C++, and how to see a graph inside a problem that never says "graph".

## Quick revision

- A graph has **vertices** (also called nodes) and **edges**. An edge joins two vertices. `V` is the number of vertices and `E` is the number of edges.
- **Undirected** edge: a two-way street. **Directed** edge: a one-way street. **Weighted** edge: it carries a number, such as a length or a cost.
- **Simple graph:** no edge from a vertex to itself, and no two copies of the same edge.
- **Degree:** the number of edge ends at a vertex. In a directed graph, **in-degree** counts arrows coming in and **out-degree** counts arrows going out.
- The degrees of an undirected graph add up to `2E`. In a directed graph, the in-degrees add up to `E`, and so do the out-degrees.
- A **tree** is a connected undirected graph with no cycle. It has exactly `V - 1` edges.
- A **DAG** is a directed graph with no directed cycle.
- A simple undirected graph has at most `V(V-1)/2` edges. A simple directed graph has at most `V(V-1)`.
- **Adjacency list:** for each vertex, a list of its neighbors. `O(V + E)` space. This is your default.
- **Adjacency matrix:** a `V x V` table. `O(V^2)` space, `O(1)` edge check. Use it when `V` is small or the graph is dense.
- **Edge list:** just the list of edges. Good when you process all edges, for example sorted by weight.
- For an undirected edge `u-v`, add `v` to the list of `u` **and** `u` to the list of `v`.
- Many problems need no search at all. **Counting degrees** is enough.
- To find a hidden graph, ask: what is a node, when is there an edge, has the edge a direction, has it a weight?

## How to recognize it

Ask these questions about a new problem.

1. Are there **items**: cities, people, courses, words, cells, numbers, states?
2. Is there a **relation between two items**: a road, trust, "must come before", "differs by one letter", "one move away"?
3. Does the answer depend on those relations: how many each item has, what you can reach, how far away it is, or what order is allowed?

Three answers of yes mean you can model the problem as a graph. Then ask one more question, because it decides the tool:

4. Can you answer by looking only at **how many edges each item has**? If yes, count degrees and stop. If you must follow a chain of edges, you need a traversal or a graph algorithm. (A **traversal** is a walk that visits vertices by following edges.)

### Signal table

| Words in the problem | What they tell you |
|---|---|
| "n cities and roads", "connections", "friendships" | A graph. Check whether the relation works both ways |
| "bidirectional", "between a and b" | Undirected edge |
| "from a to b", "a trusts b", "a follows b", "prerequisite" | Directed edge. Write down which way the arrow points |
| "distance", "time", "cost" given for each connection | Weighted edge |
| "directly connected", "number of neighbors", "most connections" | Degree. No traversal needed |
| "everyone trusts", "nobody points to", "has no incoming edge" | In-degree and out-degree |
| "each node has exactly one outgoing edge" | An array `next[i]` is the whole graph |
| `isConnected[i][j]`, an `n x n` table of 0 and 1 | You are given an adjacency matrix |
| "n nodes and n - 1 edges, connected" | It is a tree |
| "directed acyclic graph", "no circular dependency" | DAG |
| "change one letter", "one move", "turn one wheel" | A hidden graph: each configuration is a node |
| a grid where you move up, down, left or right | A hidden graph: each cell is a node |

### Which operation do you need to be fast?

A graph can be stored in several ways. Pick by the operation that your solution repeats most.

| You mostly need to | Store it as | Why |
|---|---|---|
| Visit the neighbors of a vertex | Adjacency list | It touches only the real neighbors |
| Ask "is there an edge from u to v?" many times, with small `V` | Adjacency matrix | One array read |
| Look at every edge, or sort edges by weight | Edge list | The edges are already in one array |
| Ask both of the first two, with large `V` | A list of sets, one set for each vertex | Neighbors stay cheap, and a check is `O(log deg)` with `set` |

Here `deg` means the degree of the vertex you ask about.

**Not this pattern if** (counting and storing are not enough):

| You see | Use instead | Why |
|---|---|---|
| "is there a path", "how many groups" | [BFS and DFS](02-bfs-and-dfs.md) | A degree only describes direct edges. A path can be long |
| A grid of cells, "islands", "flood" | [Grid graphs](03-grid-graphs.md) | The neighbors come from direction arrays, so you build no lists |
| "minimum number of steps or moves" | [BFS shortest path patterns](04-bfs-shortest-path-patterns.md) | All edges cost 1, and BFS finds the fewest edges |
| "cheapest route", edges with different positive costs | [Dijkstra](08-dijkstra.md) | The fewest edges is not always the lowest cost |
| "order the tasks", "can you finish all courses" | [Topological sort](06-topological-sort.md) | One in-degree count gives only the first tasks |
| Groups that merge while edges arrive | [Union-Find](07-union-find.md) | It answers "same group?" without walking the graph again |
| "contains a cycle", "split into two teams" | [Cycle detection and bipartite graphs](05-cycle-detection-and-bipartite.md) | The property depends on whole paths |
| "connect all points at minimum total cost" | [Minimum spanning tree](11-minimum-spanning-tree.md) | You choose which edges to keep |
| Input is a `TreeNode* root` | [Binary trees from zero](../07-trees/01-binary-tree-from-zero.md) | The shape is already built, with a parent and children |

## 1. The idea in plain English

Look at a road map. There are cities, and there are roads between some pairs of cities. The map does not care how a road bends. It only matters **which cities each road joins**. That is a graph.

- A city is a **vertex** (plural: vertices). People also say **node**. Both words mean the same here.
- A road is an **edge**.
- Two vertices joined by an edge are **neighbors**. We also say they are **adjacent**.

Here is the graph that this chapter uses again and again. Call it **G**. It has 5 vertices and 5 edges.

```text
    0 ----- 1 ----- 3 ----- 4
     \     /
      \   /
        2
```

- The vertices are `0, 1, 2, 3, 4`, so `V = 5`.
- The edges are `0-1, 0-2, 1-2, 1-3, 3-4`, so `E = 5`.
- The neighbors of vertex 1 are `0, 2` and `3`.

A **path** is a walk from vertex to vertex along edges. `0 - 1 - 3 - 4` is a path from city 0 to city 4. Its **length** is 3, because it uses 3 edges. `0 - 2 - 1 - 3 - 4` is another path, of length 4. A path is **simple** if it never visits a vertex twice. Both paths here are simple.

A **cycle** is a path of at least one edge that ends where it started, without using an edge twice and without repeating any other vertex. `0 - 1 - 2 - 0` is a cycle. `0 - 1 - 0` is not a cycle in this graph, because it uses the same road twice.

## 2. Kinds of graphs

### Undirected and directed

In an **undirected** graph, an edge works both ways. In a **directed** graph, each edge has an arrow, and you may follow it only in that direction.

```text
Undirected: two-way streets          Directed: one-way streets

    A ----- B                            A ----> B
    |       |                            ^       |
    |       |                            |       v
    C ----- D                            C <---- D
```

On the right you can go from A to B in one step. To go from B back to A you need `B -> D -> C -> A`. Friendship is usually undirected. "Follows" on a social network is directed.

### Weighted and unweighted

In a **weighted** graph, each edge carries a number, called its **weight**. It can be a distance, a time or a price. In an **unweighted** graph, all edges are equal.

```text
          7
      A ----- B
      |       |
    2 |       | 1
      |       |
      C ----- D
          3
```

The direct edge from A to B costs 7. The path `A - C - D - B` uses three edges but costs `2 + 3 + 1 = 6`. The path with the fewest edges is not always the cheapest.

### Simple graphs

A **self-loop** is an edge from a vertex to itself. **Parallel edges** are two or more edges that join the same pair of vertices (in a directed graph, in the same direction). A **simple graph** has neither.

```text
simple                self-loop on A          parallel edges

  A ----- B             +---+                   +-------+
   \     /              |   |                   |       |
    \   /               +-- A ----- B           A       B
      C                                         |       |
                                                +-------+
```

Most interview problems give simple graphs. Read the constraints to be sure.

### Connected graphs

An undirected graph is **connected** if there is a path between every pair of vertices. If it is not connected, it splits into **connected components**: groups that are connected inside, with no edge between two groups.

```text
connected                      not connected: 2 components

  0 ----- 1 ----- 2              0 ----- 1        3 ----- 4
          |                              |
          3                              2
```

A directed graph has two versions of this word.

- **Strongly connected:** you can get from every vertex to every other vertex by following the arrows.
- **Weakly connected:** the graph is connected if you ignore the arrows.

`A -> B -> C` is weakly connected only, because nothing leads from C back to A.

### Cyclic and acyclic graphs

A graph is **cyclic** if it has at least one cycle, and **acyclic** if it has none.

```text
cyclic                 acyclic

  0 ----- 1              0 ----- 1
  |      /               |
  |    /                 |
  2 --                   2
```

In a directed graph, a cycle must follow the arrows.

### DAG: directed acyclic graph

A **DAG** is a directed graph with no directed cycle. Course prerequisites form a DAG when it is possible to finish every course.

```text
a DAG                          not a DAG

       +--> 1 --+                  0 ----> 1
       |        v                  ^       |
       0        3 ----> 4          |       v
       |        ^                  +------ 2
       +--> 2 --+
```

Look at the left graph. If you ignore the arrows, `0, 1, 3, 2` forms a loop. It is still a DAG, because you cannot walk around that loop by following the arrows.

Every DAG with at least one vertex has a vertex with no incoming edge. Walk backwards along arrows: you can never repeat a vertex, so the walk must stop.

### Trees

A **tree** is a connected undirected graph with no cycle.

```text
a tree: 5 vertices, 4 edges       not a tree: also 5 vertices and 4 edges

          0                         0 ----- 1        3 ----- 4
        /   \                        \     /
       1     2                        \   /
      / \                               2
     3   4
```

For an undirected graph with `n >= 1` vertices, look at three facts: it is connected, it has no cycle, and it has exactly `n - 1` edges. **Any two of these facts give you the third.** One fact alone is not enough. The right graph has `n - 1` edges, but it is not connected and it has a cycle.

In a tree there is exactly one simple path between any two vertices. A graph with no cycle that may be in several pieces is a **forest**. A forest with `n` vertices and `c` components has `n - c` edges.

### Sparse and dense graphs

A **sparse** graph has few edges compared with the maximum possible. A **dense** graph has a large share of the maximum. There is no exact border between them.

```text
sparse: 6 vertices, 5 edges          dense: 4 vertices, 6 of 6 edges

  0 -- 1 -- 2 -- 3 -- 4 -- 5           0 ------- 1
                                       | \     / |
                                       |   \ /   |
                                       |   / \   |
                                       | /     \ |
                                       2 ------- 3
```

| Kind of simple graph | Maximum number of edges | With `V = 100000` |
|---|---|---|
| Undirected | `V(V-1)/2` | about 5 billion |
| Directed | `V(V-1)` | about 10 billion |

Interview graphs with `V = 100000` are sparse: `E` is usually at most a few hundred thousand.

## 3. Degree, in-degree and out-degree

The **degree** of a vertex is the number of edge ends at that vertex. In a simple graph this is the number of neighbors.

```text
    0 ----- 1 ----- 3 ----- 4          vertex:  0  1  2  3  4
     \     /                           degree:  2  3  2  2  1
      \   /
        2
```

Add the degrees: `2 + 3 + 2 + 2 + 1 = 10`. The graph has 5 edges, and `10 = 2 * 5`. This is always true, because every edge has two ends and so adds 1 to two degrees. It is called the **handshake lemma**. One result: the number of vertices with an odd degree is always even. A self-loop adds 2 to the degree of its vertex, so the rule still holds.

In a **directed** graph, count the two directions separately. The **in-degree** is the number of arrows that end at the vertex. The **out-degree** is the number that start there. Give G these arrows: `0->1, 0->2, 2->1, 1->3, 3->4`.

| Vertex | 0 | 1 | 2 | 3 | 4 | Total |
|---|---|---|---|---|---|---|
| In-degree | 0 | 2 | 1 | 1 | 1 | 5 |
| Out-degree | 2 | 1 | 1 | 1 | 0 | 5 |

Each arrow adds 1 to one out-degree and 1 to one in-degree. So both totals equal `E`.

- A **source** has in-degree 0. Here it is vertex 0.
- A **sink** has out-degree 0. Here it is vertex 4.
- An **isolated** vertex has no edges at all.

## 4. Three ways to store a graph

A computer cannot store a drawing. You store which pairs are joined. The input usually gives you `n` and a list of edges, with vertices numbered `0` to `n - 1`.

### Edge list

Keep the pairs as they are.

```text
edges = [ (0,1), (0,2), (1,2), (1,3), (3,4) ]
```

### Adjacency matrix

Make a `V x V` table. Cell `[u][v]` is 1 if there is an edge from `u` to `v`, and 0 if not.

```text
      0  1  2  3  4
  0 [ 0  1  1  0  0 ]
  1 [ 1  0  1  1  0 ]
  2 [ 1  1  0  0  0 ]
  3 [ 0  1  0  0  1 ]
  4 [ 0  0  0  1  0 ]
```

For an undirected graph the table is **symmetric**: `[u][v]` equals `[v][u]`. The sum of row `u` is the degree of `u`. In a directed graph, the row sum is the out-degree and the column sum is the in-degree.

For a weighted graph, store the weight in the cell. Mark "no edge" with a value that can never be a weight. Do not use 0 for that if an edge may cost 0.

### Adjacency list

For each vertex, keep a list of its neighbors. In a directed graph, the list of `u` holds only the vertices that `u` points to.

```text
0: 1, 2
1: 0, 2, 3
2: 0, 1
3: 1, 4
4: 3
```

Each undirected edge appears **twice**, so the lists hold `2E` entries in total. For a weighted graph, each entry is a pair: `(neighbor, weight)`.

### Building all three in C++

This program gives the edges of G the weights 4, 1, 2, 5 and 3, in edge order.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

const int NO_EDGE = INT_MIN;  // a value that is never used as a weight here

// Each edge is {u, v, weight}.
vector<vector<int>> buildMatrix(int n, const vector<array<int, 3>>& edges, bool directed) {
    vector<vector<int>> matrix(n, vector<int>(n, NO_EDGE));
    for (auto [u, v, w] : edges) {
        matrix[u][v] = w;
        if (!directed) matrix[v][u] = w;
    }
    return matrix;
}

// adj[u] holds pairs {neighbor, weight}.
vector<vector<pair<int, int>>> buildList(int n, const vector<array<int, 3>>& edges, bool directed) {
    vector<vector<pair<int, int>>> adj(n);  // size n, so isolated vertices exist too
    for (auto [u, v, w] : edges) {
        adj[u].push_back({v, w});
        if (!directed) adj[v].push_back({u, w});  // the two-way street needs both entries
    }
    return adj;
}

int main() {
    // The edge list of G.
    vector<array<int, 3>> edges = {{0, 1, 4}, {0, 2, 1}, {1, 2, 2}, {1, 3, 5}, {3, 4, 3}};

    auto matrix = buildMatrix(5, edges, false);
    assert(matrix[1][3] == 5 && matrix[3][1] == 5);
    assert(matrix[0][3] == NO_EDGE);

    auto adj = buildList(5, edges, false);
    assert((adj[1] == vector<pair<int, int>>{{0, 4}, {2, 2}, {3, 5}}));
    int degreeSum = 0;
    for (const auto& list : adj) degreeSum += (int)list.size();
    assert(degreeSum == 10);  // handshake lemma: 2 * E

    // Directed version with the arrows 0->1, 0->2, 2->1, 1->3, 3->4.
    vector<array<int, 3>> arrows = {{0, 1, 4}, {0, 2, 1}, {2, 1, 2}, {1, 3, 5}, {3, 4, 3}};
    auto out = buildList(5, arrows, true);
    vector<int> inDegree(5, 0);
    for (const auto& list : out) {
        for (auto [v, w] : list) inDegree[v]++;
    }
    assert((inDegree == vector<int>{0, 2, 1, 1, 1}));
    assert(buildMatrix(5, arrows, true)[1][0] == NO_EDGE);  // one direction only
    assert(buildList(3, {}, false)[2].empty());             // a graph with no edges
    cout << "All tests passed\n";
}
```

For an unweighted graph the list is simply `vector<vector<int>> adj(n)`. This is the line you will type most often.

### Cost table

`deg(u)` is the number of entries in the list of `u` (the out-degree in a directed graph). **Amortized** means averaged over many calls: one `push_back` may copy the whole vector, but most do not.

| Operation | Edge list | Adjacency matrix | Adjacency list (vectors) |
|---|---|---|---|
| Space | `O(E)` | `O(V^2)` | `O(V + E)` |
| Build from `E` edges | `O(E)` | `O(V^2 + E)` | `O(V + E)` |
| Add an edge (no duplicate check) | `O(1)` amortized | `O(1)` | `O(1)` amortized |
| Is there an edge `u` to `v`? | `O(E)` | `O(1)` | `O(deg(u))` |
| List the neighbors of `u` | `O(E)` | `O(V)` | `O(deg(u))` |
| Remove an undirected edge `u-v` | `O(E)` | `O(1)` | `O(deg(u) + deg(v))` |
| Visit every edge once or twice | `O(E)` | `O(V^2)` | `O(V + E)` |

A matrix for `V = 100000` needs 10 billion cells, so the adjacency list is the default.

## 5. Full implementation: adjacency list graph

Most interview solutions only build `adj` and read it. This class supports every basic operation on a simple weighted graph.

It makes three choices:

- Each vertex keeps a `map` from neighbor to weight. So an edge check is `O(log deg)` and the neighbors come out sorted.
- A directed graph also keeps the incoming edges in `in`. Without it, finding who points to `u` means scanning the whole graph.
- A removed vertex keeps its label as a dead slot. No other vertex has to be renamed.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// A simple weighted graph, directed or undirected, stored as adjacency lists.
class Graph {
public:
    Graph(int vertexCount, bool isDirected)
        : directed(isDirected), out(vertexCount), in(vertexCount),
          alive(vertexCount, true), liveVertices(vertexCount) {}

    int addVertex() {
        out.emplace_back();
        in.emplace_back();
        alive.push_back(true);
        liveVertices++;
        return (int)alive.size() - 1;  // the label of the new vertex
    }

    bool addEdge(int u, int v, int weight = 1) {
        if (!isVertex(u) || !isVertex(v) || u == v || hasEdge(u, v)) return false;  // stay simple
        out[u][v] = weight;
        if (directed) in[v][u] = weight;
        else out[v][u] = weight;
        edges++;
        return true;
    }

    bool removeEdge(int u, int v) {
        if (!hasEdge(u, v)) return false;
        out[u].erase(v);
        if (directed) in[v].erase(u);
        else out[v].erase(u);
        edges--;
        return true;
    }

    bool removeVertex(int u) {
        if (!isVertex(u)) return false;
        // neighbors() returns a copy, so it is safe to remove edges inside these loops.
        for (int v : neighbors(u)) removeEdge(u, v);
        for (int w : inNeighbors(u)) removeEdge(w, u);
        alive[u] = false;  // the label is not reused, so all other labels stay valid
        liveVertices--;
        return true;
    }

    bool isVertex(int u) const { return u >= 0 && u < (int)alive.size() && alive[u]; }
    bool hasEdge(int u, int v) const { return isVertex(u) && out[u].count(v) > 0; }
    int weightOf(int u, int v) const {
        assert(hasEdge(u, v));  // the caller must check first
        return out[u].at(v);
    }

    vector<int> neighbors(int u) const { return isVertex(u) ? keys(out[u]) : vector<int>{}; }
    vector<int> inNeighbors(int u) const {
        if (!isVertex(u)) return {};
        return keys(directed ? in[u] : out[u]);
    }

    int outDegree(int u) const { return isVertex(u) ? (int)out[u].size() : 0; }
    int inDegree(int u) const {
        if (!isVertex(u)) return 0;
        return (int)(directed ? in[u].size() : out[u].size());
    }
    int degree(int u) const { return directed ? inDegree(u) + outDegree(u) : outDegree(u); }

    int vertexCount() const { return liveVertices; }
    int edgeCount() const { return edges; }

    // For printing: each vertex with its list of neighbor(weight).
    string describe() const {
        string text;
        for (int u = 0; u < (int)alive.size(); u++) {
            if (!alive[u]) continue;
            text += " " + to_string(u) + ":[";
            for (auto [v, w] : out[u]) {
                if (text.back() != '[') text += ",";
                text += to_string(v) + "(" + to_string(w) + ")";
            }
            text += "]";
        }
        return text;
    }

private:
    static vector<int> keys(const map<int, int>& table) {
        vector<int> result;
        for (auto [v, w] : table) result.push_back(v);
        return result;
    }

    bool directed;
    vector<map<int, int>> out;  // out[u][v] = weight of the edge from u to v
    vector<map<int, int>> in;   // used only when directed: in[v][u] = weight
    vector<bool> alive;
    int liveVertices;
    int edges = 0;
};

int main() {
    Graph graph(3, false);
    auto show = [&](const string& operation) { cout << left << setw(18) << operation << graph.describe() << "\n"; };
    show("start");
    graph.addEdge(0, 1, 4);
    show("addEdge(0,1,4)");
    graph.addEdge(0, 2, 1);
    show("addEdge(0,2,1)");
    graph.addEdge(1, 2, 2);
    show("addEdge(1,2,2)");
    graph.addVertex();
    show("addVertex()");
    graph.addEdge(1, 3, 5);
    show("addEdge(1,3,5)");
    cout << "hasEdge(2,1) -> " << graph.hasEdge(2, 1) << ", degree(1) -> " << graph.degree(1) << "\n";
    graph.removeEdge(0, 1);
    show("removeEdge(0,1)");
    graph.removeVertex(2);
    show("removeVertex(2)");
    cout << "vertices " << graph.vertexCount() << ", edges " << graph.edgeCount() << "\n";

    Graph arrows(2, true);
    assert(arrows.addEdge(0, 1, 7));
    assert(arrows.hasEdge(0, 1) && !arrows.hasEdge(1, 0));  // one way only
    assert(arrows.inDegree(1) == 1 && arrows.outDegree(1) == 0);
    assert(!arrows.addEdge(0, 0) && !arrows.addEdge(0, 1) && !arrows.addEdge(0, 5));
    assert(arrows.addEdge(1, 0) && arrows.degree(0) == 2);  // the opposite arrow is a new edge

    Graph empty(0, false);
    assert(empty.vertexCount() == 0 && empty.neighbors(0).empty() && !empty.removeVertex(0));
    Graph one(1, false);
    assert(one.removeVertex(0) && one.vertexCount() == 0 && !one.removeEdge(0, 0));

    cout << "All tests passed\n";
}
```

```text output
start              0:[] 1:[] 2:[]
addEdge(0,1,4)     0:[1(4)] 1:[0(4)] 2:[]
addEdge(0,2,1)     0:[1(4),2(1)] 1:[0(4)] 2:[0(1)]
addEdge(1,2,2)     0:[1(4),2(1)] 1:[0(4),2(2)] 2:[0(1),1(2)]
addVertex()        0:[1(4),2(1)] 1:[0(4),2(2)] 2:[0(1),1(2)] 3:[]
addEdge(1,3,5)     0:[1(4),2(1)] 1:[0(4),2(2),3(5)] 2:[0(1),1(2)] 3:[1(5)]
hasEdge(2,1) -> 1, degree(1) -> 3
removeEdge(0,1)    0:[2(1)] 1:[2(2),3(5)] 2:[0(1),1(2)] 3:[1(5)]
removeVertex(2)    0:[] 1:[3(5)] 3:[1(5)]
vertices 3, edges 1
All tests passed
```

| Operation | Time | Reason |
|---|---|---|
| `addVertex` | `O(1)` amortized | Push one empty entry |
| `addEdge`, `removeEdge`, `hasEdge`, `weightOf` | `O(log V)` | A few `map` operations, and a vertex has fewer than `V` neighbors |
| `neighbors`, `inNeighbors` | `O(deg)` | Copy one map |
| `inDegree`, `outDegree`, `degree`, `vertexCount`, `edgeCount` | `O(1)` | A stored size or counter |
| `removeVertex` | `O(deg * log V)` | Copy its neighbors, then remove each of its edges |

The space is `O(V + E)`, where `V` counts dead slots too. No `new` is used, so no destructor is needed.

## 6. Full implementation: adjacency matrix and edge list

Both classes below are unweighted, so that the table is easy to read. Removing a vertex works differently from section 5: the row and the column are deleted, so **every larger label moves down by one**.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// A simple unweighted graph as a table. Labels are always 0 to size() - 1.
class MatrixGraph {
public:
    MatrixGraph(int n, bool isDirected) : directed(isDirected), cell(n, vector<char>(n, 0)) {}

    int size() const { return (int)cell.size(); }
    void addVertex() {
        for (auto& row : cell) row.push_back(0);        // one new column
        cell.push_back(vector<char>(cell.size() + 1, 0));  // one new row
    }
    bool addEdge(int u, int v) {
        if (!valid(u) || !valid(v) || u == v || cell[u][v]) return false;
        write(u, v, 1);
        return true;
    }
    bool removeEdge(int u, int v) {
        if (!hasEdge(u, v)) return false;
        write(u, v, 0);
        return true;
    }
    bool removeVertex(int u) {
        if (!valid(u)) return false;
        cell.erase(cell.begin() + u);
        for (auto& row : cell) row.erase(row.begin() + u);  // larger labels move down by one
        return true;
    }
    bool hasEdge(int u, int v) const { return valid(u) && valid(v) && cell[u][v]; }
    vector<int> neighbors(int u) const {
        vector<int> result;
        for (int v = 0; v < size(); v++) {
            if (hasEdge(u, v)) result.push_back(v);
        }
        return result;
    }
    int outDegree(int u) const { return (int)neighbors(u).size(); }
    int inDegree(int v) const {
        int count = 0;
        for (int u = 0; u < size(); u++) count += hasEdge(u, v);
        return count;
    }
    string describe() const {
        string text;
        for (const auto& row : cell) {
            if (!text.empty()) text += "/";  // rows are separated by a slash
            for (char value : row) text += value ? '1' : '0';
        }
        return text;
    }

private:
    bool valid(int u) const { return u >= 0 && u < size(); }
    void write(int u, int v, char value) {
        cell[u][v] = value;
        if (!directed) cell[v][u] = value;
    }
    bool directed;
    vector<vector<char>> cell;
};

// The same graph as a plain list of edges.
class EdgeListGraph {
public:
    EdgeListGraph(int n, bool isDirected) : count(n), directed(isDirected) {}

    int size() const { return count; }
    void addVertex() { count++; }
    bool addEdge(int u, int v) {
        if (!valid(u) || !valid(v) || u == v || find(u, v) >= 0) return false;
        edges.push_back({u, v});
        return true;
    }
    bool removeEdge(int u, int v) {
        int index = find(u, v);
        if (index < 0) return false;
        edges[index] = edges.back();  // order does not matter, so fill the hole with the last edge
        edges.pop_back();
        return true;
    }
    bool removeVertex(int u) {
        if (!valid(u)) return false;
        vector<pair<int, int>> kept;
        for (auto [a, b] : edges) {
            if (a != u && b != u) kept.push_back({a - (a > u), b - (b > u)});  // same renumbering
        }
        edges = kept;
        count--;
        return true;
    }
    bool hasEdge(int u, int v) const { return find(u, v) >= 0; }
    vector<int> neighbors(int u) const {
        vector<int> result;
        for (auto [a, b] : edges) {
            if (a == u) result.push_back(b);
            else if (!directed && b == u) result.push_back(a);
        }
        sort(result.begin(), result.end());
        return result;
    }
    int outDegree(int u) const { return (int)neighbors(u).size(); }
    int inDegree(int v) const {
        if (!directed) return outDegree(v);
        int total = 0;
        for (auto [a, b] : edges) total += (b == v);
        return total;
    }
    string describe() const {
        string text;
        for (auto [a, b] : edges) text += "(" + to_string(a) + "," + to_string(b) + ")";
        return text;
    }

private:
    bool valid(int u) const { return u >= 0 && u < count; }
    int find(int u, int v) const {
        for (int i = 0; i < (int)edges.size(); i++) {
            auto [a, b] = edges[i];
            if ((a == u && b == v) || (!directed && a == v && b == u)) return i;
        }
        return -1;
    }
    int count;
    bool directed;
    vector<pair<int, int>> edges;
};

int main() {
    MatrixGraph matrix(3, false);
    EdgeListGraph list(3, false);
    auto show = [&](const string& operation) {
        cout << left << setw(17) << operation << setw(21) << matrix.describe() << list.describe() << "\n";
    };
    auto add = [&](int u, int v) {
        matrix.addEdge(u, v);
        list.addEdge(u, v);
        show("addEdge(" + to_string(u) + "," + to_string(v) + ")");
    };
    show("start");
    add(0, 1);
    add(0, 2);
    add(1, 2);
    matrix.addVertex();
    list.addVertex();
    show("addVertex()");
    add(2, 3);
    cout << "hasEdge(3,2) -> " << matrix.hasEdge(3, 2) << ", degree(2) -> " << matrix.outDegree(2) << "\n";
    matrix.removeEdge(0, 2);
    list.removeEdge(0, 2);
    show("removeEdge(0,2)");
    matrix.removeVertex(1);
    list.removeVertex(1);
    show("removeVertex(1)");

    MatrixGraph empty(0, true);
    assert(!empty.addEdge(0, 0) && !empty.removeVertex(0) && empty.neighbors(0).empty());
    EdgeListGraph one(1, true);
    assert(!one.addEdge(0, 0) && one.removeVertex(0) && one.size() == 0);
    cout << "All tests passed\n";
}
```

```text output
start            000/000/000          
addEdge(0,1)     010/100/000          (0,1)
addEdge(0,2)     011/100/100          (0,1)(0,2)
addEdge(1,2)     011/101/110          (0,1)(0,2)(1,2)
addVertex()      0110/1010/1100/0000  (0,1)(0,2)(1,2)
addEdge(2,3)     0110/1010/1101/0010  (0,1)(0,2)(1,2)(2,3)
hasEdge(3,2) -> 1, degree(2) -> 3
removeEdge(0,2)  0100/1010/0101/0010  (0,1)(2,3)(1,2)
removeVertex(1)  000/001/010          (1,2)
All tests passed
```

In the last line of the output, old vertices `2` and `3` are now called `1` and `2`.

Here `addEdge` checks for a duplicate, so it costs `O(E)` in the edge list. `addVertex` is `O(V)` amortized for the matrix and `O(1)` for the edge list. `removeVertex` is `O(V^2)` and `O(E)`.

## 7. How to see a graph when the problem does not say graph

Many graph problems talk about words, courses, locks or numbers. Answer four questions on paper.

1. **What is one node?** It is one item, or one situation you can be in.
2. **When is there an edge between two nodes?** A relation in the story, or one allowed move.
3. **Does the edge work both ways?** Can you always undo the move?
4. **Does the edge carry a number?** A cost, a distance, a ratio.

Then say the question again in graph words: "count the components", "find the shortest path", "find an order", "count the in-degrees".

| Story | Node | Edge | Question in graph words |
|---|---|---|---|
| Courses with prerequisites | A course | Prerequisite `->` course | Is it a DAG? Give an order |
| Accounts that share an email belong to one person | An account | Two accounts share an email | Connected components |
| `a / b = 2.0`, find `x / y` | A variable | `a -> b` with weight 2, `b -> a` with weight 0.5 | Multiply the weights along a path |
| A lock with wheels, some codes are forbidden | The code shown now | One turn of one wheel | Shortest path that avoids some nodes |
| From index `i` you jump to `next[i]` | An index | `i -> next[i]` | Which cycle do the arrows lead into? |

### A graph that nobody gives you

**Start at 3. In one move you may add 1 or multiply by 2. What is the fewest moves to reach 10?**

Each number is a node. Each move is a directed edge.

```text
              3
          /       \
        4           6
      /   \       /   \
    5       8    7     12
    |
   10
```

No node on the second or third row is 10, and `3 -> 4 -> 5 -> 10` takes three moves. So the answer is 3. You never store this graph. When you stand on `x`, you compute its neighbors `x + 1` and `2x`. A graph like this is called an **implicit graph**.

### Building the lists yourself

Sometimes the nodes are words or names. Give each one a number from 0 (an `unordered_map<string, int>` can remember the numbers), then build `adj` as usual. In this program two words are joined if they differ in exactly one position.

```text
hit ----- hot ----- dot ----- dog
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// All words have the same length. Node i is words[i].
vector<vector<int>> wordGraph(const vector<string>& words) {
    int n = words.size();
    vector<vector<int>> adj(n);
    for (int i = 0; i < n; i++) {
        for (int j = i + 1; j < n; j++) {  // each pair once
            int different = 0;
            for (int k = 0; k < (int)words[i].size(); k++) different += words[i][k] != words[j][k];
            if (different == 1) {
                adj[i].push_back(j);
                adj[j].push_back(i);
            }
        }
    }
    return adj;
}

int main() {
    auto adj = wordGraph({"hit", "hot", "dot", "dog"});
    assert((adj == vector<vector<int>>{{1}, {0, 2}, {1, 3}, {2}}));
    assert(wordGraph({"abc"})[0].empty());          // one word, no edges
    assert(wordGraph({"hot", "dog"})[0].empty());   // two letters differ
    cout << "All tests passed\n";
}
```

Comparing every pair costs `O(n^2 * L)` time for `n` words of length `L`. [BFS shortest path patterns](04-bfs-shortest-path-patterns.md) covers searching such graphs.

## 8. Three more ways to store a graph

You will rarely need these in an interview. Know what each one is.

### Incidence matrix

A table with one **row for each vertex** and one **column for each edge**. Cell `[v][e]` is 1 if edge `e` touches vertex `v`. For G:

```text
        0-1  0-2  1-2  1-3  3-4
  v0 [   1    1    0    0    0 ]
  v1 [   1    0    1    1    0 ]
  v2 [   0    1    1    0    0 ]
  v3 [   0    0    0    1    1 ]
  v4 [   0    0    0    0    1 ]
```

Every column has exactly two 1s, and a row adds up to the degree. For a directed graph, a column holds `-1` at one end and `+1` at the other (books differ on which end gets which). It appears more in theory than in code.

### Forward star

Sort the edges by their start vertex and put the end vertices in one array `to`. A second array `start` says where each vertex begins. This layout is also called **compressed sparse row**. For the arrows `0->1, 0->2, 2->1, 1->3, 3->4`:

```text
index:   0  1  2  3  4
to:      1  2  3  1  4
owner:   0  0  1  2  3

start = [0, 2, 3, 4, 5, 5]      neighbors of u are to[start[u]] ... to[start[u+1] - 1]
```

It is compact and fast to read, but adding one edge means rebuilding it. Use it for a large graph that never changes.

The **linked forward star** allows adding. Each vertex has a linked list of its edges, kept in three arrays: `head[u]` is the newest edge of `u`, `to[e]` is where edge `e` goes, and `nxt[e]` is the next older edge of the same vertex. `-1` ends a list. You will see it in competitive programming.

### Adjacency multilist

This is for undirected graphs. Each edge is **one record** that sits in two linked lists, one for each of its ends. The record stores both ends `u` and `v`, the next record for `u`, and the next record for `v`. To delete an edge you mark that single record, and both vertices see it. Use it when edges are marked or removed as you walk them. In an adjacency list you would have to mark two separate copies.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct ForwardStar {
    vector<int> start, to;
    ForwardStar(int n, const vector<pair<int, int>>& arrows) : start(n + 1, 0), to(arrows.size()) {
        for (auto [u, v] : arrows) start[u + 1]++;  // count the edges of each vertex
        for (int u = 0; u < n; u++) start[u + 1] += start[u];
        vector<int> position = start;
        for (auto [u, v] : arrows) to[position[u]++] = v;
    }
};

struct LinkedForwardStar {
    vector<int> head, to, nxt;
    explicit LinkedForwardStar(int n) : head(n, -1) {}
    void addArrow(int u, int v) {
        to.push_back(v);
        nxt.push_back(head[u]);  // the new edge goes in front of the old list
        head[u] = (int)to.size() - 1;
    }
    vector<int> neighbors(int u) const {
        vector<int> result;
        for (int e = head[u]; e != -1; e = nxt[e]) result.push_back(to[e]);
        return result;
    }
};

struct Multilist {
    struct Record {
        int u, v, nextU, nextV;
        bool removed;
    };
    vector<int> head;
    vector<Record> records;
    explicit Multilist(int n) : head(n, -1) {}
    int addEdge(int u, int v) {  // u != v
        int id = records.size();
        records.push_back({u, v, head[u], head[v], false});
        head[u] = head[v] = id;
        return id;
    }
    void removeEdge(int id) { records[id].removed = true; }  // one mark serves both ends
    vector<int> neighbors(int x) const {
        vector<int> result;
        for (int e = head[x]; e != -1;) {
            const Record& r = records[e];
            bool atU = (r.u == x);  // which of the two lists are we following?
            if (!r.removed) result.push_back(atU ? r.v : r.u);
            e = atU ? r.nextU : r.nextV;
        }
        return result;
    }
};

int main() {
    vector<pair<int, int>> arrows = {{0, 1}, {0, 2}, {2, 1}, {1, 3}, {3, 4}};
    ForwardStar star(5, arrows);
    assert((star.start == vector<int>{0, 2, 3, 4, 5, 5}));
    assert((star.to == vector<int>{1, 2, 3, 1, 4}));

    LinkedForwardStar linked(5);
    for (auto [u, v] : arrows) linked.addArrow(u, v);
    assert((linked.neighbors(0) == vector<int>{2, 1}));  // newest first
    assert(linked.neighbors(4).empty());                 // a vertex with no outgoing edge

    Multilist multi(5);
    vector<pair<int, int>> edges = {{0, 1}, {0, 2}, {1, 2}, {1, 3}, {3, 4}};
    for (auto [u, v] : edges) multi.addEdge(u, v);
    assert((multi.neighbors(1) == vector<int>{3, 2, 0}));
    multi.removeEdge(2);  // the edge 1-2
    assert((multi.neighbors(1) == vector<int>{3, 0}));
    assert((multi.neighbors(2) == vector<int>{0}));
    assert(Multilist(1).neighbors(0).empty());
    cout << "All tests passed\n";
}
```

| Storage | Space | Add an edge | Neighbors of `u` | Is there an edge `u-v`? |
|---|---|---|---|---|
| Incidence matrix | `O(V * E)` | `O(V)` amortized, one new column | `O(E + V * deg(u))` | `O(E)` |
| Forward star | `O(V + E)` | `O(V + E)`, rebuild | `O(deg(u))` | `O(deg(u))` |
| Linked forward star | `O(V + E)` | `O(1)` amortized | `O(deg(u))` | `O(deg(u))` |
| Adjacency multilist | `O(V + E)` | `O(1)` amortized | `O(deg(u))`, plus removed records | `O(deg(u))`, plus removed records |

## 9. Four more kinds of graphs

**Multigraph.** Parallel edges are allowed. Example: two different flights join the same two cities. Some books also allow self-loops here. It matters when the input does not promise unique edges. An adjacency list keeps both copies. A `0/1` matrix loses one.

**Complete graph.** Every pair of different vertices is joined. It is written `K_n`. `K_4` is the dense picture in section 2. It has `n(n-1)/2` edges, and every degree is `n - 1`. A problem that gives points and lets you connect any two is working on a complete graph.

**Regular graph.** Every vertex has the same degree `k`. A square `0-1-2-3-0` is 2-regular. Since the degrees add up to `n * k = 2E`, you need `n * k` to be even. So no graph with 5 vertices can have all degrees equal to 3. Every complete graph is regular.

**Hypergraph.** One edge may join **any number** of vertices. Example: a group chat joins all its members at once. Store a list of members for each edge, and a list of edges for each vertex. You can also turn it into a normal graph: add one new node for each group, and join it to every member.

For chats `A = {0, 1, 2}` and `B = {2, 3}`, node `A` joins 0, 1 and 2, and node `B` joins 2 and 3. That saves space for large groups. A group of `k` members needs `k` edges, not the `k(k-1)/2` that join every pair of members.

## 10. Solved problems

None of these needs a traversal. Each one is solved by looking at degrees or at single edges.

### P1. Find Center of Star Graph ([LeetCode 1791](https://leetcode.com/problems/find-center-of-star-graph/), Easy)

**Problem:** A **star graph** with `n >= 3` nodes, labeled `1` to `n`, has one center joined to every other node, and no other edges. Given the `n - 1` edges of a valid star, return the center.

**Example:** `edges = [[1,2],[2,3],[4,2]]` gives `2`, because node 2 is in every edge.

**Pattern:** Candidate elimination

**How to recognize it:** The graph has a promised shape. One node touches **all** edges, so you can learn a lot from very few of them.

**Brute force:** Count every degree and return the node with degree `n - 1`. That is `O(n)` time and `O(n)` space. It reads far more than needed.

**Key idea:** The center is in the first edge and in the second edge. Two different edges of a simple graph cannot share both ends. So the one node they share is the center.

**Dry run:** on the example.

| Step | What you know | Result |
|---|---|---|
| 1 | First edge is `1-2` | Candidates: 1 and 2 |
| 2 | Is 1 in the second edge `2-3`? | No, so 1 is out |
| 3 | One candidate is left | Answer 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int findCenter(vector<vector<int>>& edges) {
        int a = edges[0][0], b = edges[0][1];
        // The center is a or b. If a is missing from the second edge, it must be b.
        bool aAgain = (a == edges[1][0] || a == edges[1][1]);
        return aAgain ? a : b;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> example = {{1, 2}, {2, 3}, {4, 2}};
    assert(solution.findCenter(example) == 2);
    vector<vector<int>> smallest = {{3, 1}, {2, 3}};  // n = 3
    assert(solution.findCenter(smallest) == 3);
    vector<vector<int>> mixed = {{1, 2}, {5, 1}, {1, 3}, {1, 4}};  // center changes position
    assert(solution.findCenter(mixed) == 1);
    cout << "All tests passed\n";
}
```

**Complexity:** `O(1)` time and `O(1)` space, because only two edges are read.

**Follow-up:** "How do you check that a simple graph is a star?" Check that there are `n - 1` edges and that one node has degree `n - 1`. That node then uses all the edges, so no other edge can exist.

### P2. Find the Town Judge ([LeetCode 997](https://leetcode.com/problems/find-the-town-judge/), Easy)

**Problem:** There are `n` people, `1` to `n`. A pair `[a, b]` means that `a` trusts `b`. The pairs are unique and nobody trusts themselves. The judge trusts nobody and is trusted by all `n - 1` others. Return the judge, or `-1`.

**Example:** `n = 3, trust = [[1,3],[2,3]]` gives `3`. Both others trust 3, and 3 trusts nobody.

**Pattern:** Frequency counting

**How to recognize it:** "`a` trusts `b`" is a directed edge. "Trusts nobody" means out-degree 0. "Everybody else trusts him" means in-degree `n - 1`.

**Brute force:** For each person, scan all `m` pairs. That is `O(n * m)` time, because the same list is read again and again.

**Key idea:** Keep one score for each person: in-degree minus out-degree. The judge is **exactly** the person with score `n - 1`.

- A judge has in-degree `n - 1` and out-degree 0, so the score is `n - 1`.
- In the other direction, in-degree is at most `n - 1`. So a score of `n - 1` forces in-degree `n - 1` and out-degree 0.

**Dry run:** on the example, then with one extra pair, `3` trusts `1`.

| Pair | score of 1 | score of 2 | score of 3 |
|---|---|---|---|
| start | 0 | 0 | 0 |
| 1 trusts 3 | -1 | 0 | 1 |
| 2 trusts 3 | -1 | -1 | 2 |
| extra: 3 trusts 1 | 0 | -1 | 1 |

After two pairs, person 3 has score `2 = n - 1`: the judge. With the extra pair nobody has it, so the answer is `-1`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int findJudge(int n, vector<vector<int>>& trust) {
        vector<int> score(n + 1, 0);  // labels start at 1, so slot 0 is unused
        for (const auto& pair : trust) {
            score[pair[0]]--;  // trusting anyone rules a person out
            score[pair[1]]++;
        }
        for (int person = 1; person <= n; person++) {
            if (score[person] == n - 1) return person;
        }
        return -1;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> example = {{1, 3}, {2, 3}};
    assert(solution.findJudge(3, example) == 3);
    vector<vector<int>> nobody;
    assert(solution.findJudge(1, nobody) == 1);   // alone: both rules hold
    assert(solution.findJudge(2, nobody) == -1);
    vector<vector<int>> judgeTrusts = {{1, 3}, {2, 3}, {3, 1}};
    assert(solution.findJudge(3, judgeTrusts) == -1);
    cout << "All tests passed\n";
}
```

**Complexity:** `O(n + m)` time: one pass over the pairs and one over the people. `O(n)` space for the scores.

**Edge cases:** `n = 1` with no pairs returns `1`. Two people who trust each other give `-1`.

**Follow-up:** "What if you cannot see the list, and can only ask `knows(a, b)`?" That is [Find the Celebrity](https://leetcode.com/problems/find-the-celebrity/) (LeetCode 277, Medium, Premium). If `a` knows `b`, drop `a`, otherwise drop `b`. Then verify the last candidate with `O(n)` questions.

### P3. Minimum Number of Vertices to Reach All Nodes ([LeetCode 1557](https://leetcode.com/problems/minimum-number-of-vertices-to-reach-all-nodes/), Medium)

**Problem:** Given a directed acyclic graph with nodes `0` to `n - 1`, find the smallest set of start nodes from which every node can be reached by following arrows.

**Example:** `n = 6, edges = [[0,1],[0,2],[2,5],[3,4],[4,2]]` gives `[0,3]`.

```text
0 ----> 1
|
v
2 ----> 5
^
|
4 <---- 3
```

From 0 you reach 1, 2 and 5. From 3 you reach 4, 2 and 5. Together that is everything.

**Pattern:** Frequency counting

**How to recognize it:** The graph is a **DAG**, and the question is about covering everything with few starting points. Think about which nodes nobody else can reach.

**Brute force:** Try every set of start nodes and search from each set. There are `2^n` sets, and each search costs `O(n + E)`.

**Key idea:** The answer is all nodes with **in-degree 0**.

- Such a node is needed: no arrow leads to it, so only starting there reaches it.
- Such nodes are enough: take any other node and walk backwards along incoming arrows. In a DAG the walk never repeats a node, so it must stop. It can only stop at a node with in-degree 0. So that node reaches yours.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> findSmallestSetOfVertices(int n, vector<vector<int>>& edges) {
        vector<bool> hasIncoming(n, false);  // only "zero or not" matters, so no counting
        for (const auto& edge : edges) hasIncoming[edge[1]] = true;
        vector<int> starts;
        for (int node = 0; node < n; node++) {
            if (!hasIncoming[node]) starts.push_back(node);
        }
        return starts;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> example = {{0, 1}, {0, 2}, {2, 5}, {3, 4}, {4, 2}};
    assert((solution.findSmallestSetOfVertices(6, example) == vector<int>{0, 3}));
    vector<vector<int>> chain = {{2, 1}, {1, 0}};  // the only source has the largest label
    assert((solution.findSmallestSetOfVertices(3, chain) == vector<int>{2}));
    vector<vector<int>> lonely = {{0, 1}};  // node 2 has no edges but must still be reached
    assert((solution.findSmallestSetOfVertices(3, lonely) == vector<int>{0, 2}));
    cout << "All tests passed\n";
}
```

**Complexity:** `O(n + E)` time: one pass over the edges and one over the nodes. `O(n)` space.

**Edge cases:** an isolated node belongs to the answer. A node with many incoming arrows never does.

**Follow-up:** "What if the graph has cycles?" The rule breaks: in `0 -> 1 -> 0` no node has in-degree 0. Shrink each [strongly connected component](12-strongly-connected-components.md) (a largest group where every node reaches every other) into one node. The result is a DAG. Then pick any one node from each component with no incoming edge.

### P4. Node With Highest Edge Score ([LeetCode 2374](https://leetcode.com/problems/node-with-highest-edge-score/), Medium)

**Problem:** A directed graph has `n >= 2` nodes, and node `i` has exactly one outgoing edge, to `edges[i] != i`. The score of a node is the sum of the **labels** of the nodes that point to it. Return the node with the highest score, and the smallest label on a tie.

**Example:** `edges = [2,0,0,2]` gives `0`. Node 0 scores `1 + 2 = 3` and node 2 scores `0 + 3 = 3`. The smaller label wins the tie.

**Pattern:** Frequency counting

**How to recognize it:** "Exactly one outgoing edge" means the array is the whole graph. The score looks only at direct incoming edges, so it is a weighted in-degree.

**Brute force:** For each node, scan the array for the nodes that point to it. That is `O(n^2)`, about `10^10` checks for `n = 10^5`.

**Key idea:** Turn the loop around. Each edge `i -> edges[i]` adds `i` to exactly one score. Visit every edge once.

**Dry run:** on the example.

| i | Points to | Add | Scores of nodes 0 to 3 |
|---|---|---|---|
| 0 | 2 | 0 | `[0, 0, 0, 0]` |
| 1 | 0 | 1 | `[1, 0, 0, 0]` |
| 2 | 0 | 2 | `[3, 0, 0, 0]` |
| 3 | 2 | 3 | `[3, 0, 3, 0]` |

Nodes 0 and 2 both have 3. The answer is 0.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int edgeScore(vector<int>& edges) {
        int n = edges.size();
        vector<long long> score(n, 0);  // a sum of up to 100000 labels can pass the int limit
        for (int i = 0; i < n; i++) score[edges[i]] += i;
        int best = 0;
        for (int node = 1; node < n; node++) {
            if (score[node] > score[best]) best = node;  // strictly greater keeps the smaller label
        }
        return best;
    }
};

int main() {
    Solution solution;
    vector<int> example = {2, 0, 0, 2};  // a tie
    assert(solution.edgeScore(example) == 0);
    vector<int> larger = {1, 0, 0, 0, 0, 7, 7, 5};
    assert(solution.edgeScore(larger) == 7);
    vector<int> pairOnly = {1, 0};  // node 0 scores 1, node 1 scores 0
    assert(solution.edgeScore(pairOnly) == 0);
    vector<int> huge(100000, 0);  // node 0 collects 4999950000
    huge[0] = 1;
    assert(solution.edgeScore(huge) == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** `O(n)` time with two single passes. `O(n)` space for the scores.

**Edge cases:** ties, and large sums that overflow `int`.

**Follow-up:** "What is such a graph called?" A **functional graph**. Following the arrows from any node must end in a cycle, because the nodes run out. [Strongly connected components](12-strongly-connected-components.md) shows how to find those cycles.

### P5. Maximal Network Rank ([LeetCode 1615](https://leetcode.com/problems/maximal-network-rank/), Medium)

**Problem:** There are `n` cities (`2 <= n <= 100`) and two-way roads, at most one for each pair. The **rank** of two different cities is the number of roads that touch at least one of them. Return the largest rank.

**Example:** `n = 4, roads = [[0,1],[0,3],[1,2],[1,3]]` gives `4`. Cities 0 and 1 have degrees 2 and 3, and they share one road: `2 + 3 - 1 = 4`.

**Pattern:** Enumeration, Frequency counting

**How to recognize it:** "Directly connected roads" is the degree. "A road to both is counted once" asks whether the two cities are neighbors. With `n <= 100`, you can try every pair.

**Brute force:** For each pair, scan all roads and count those that touch it. With up to about `n^2 / 2` roads this grows as `n^4`.

**Key idea:** `rank(a, b) = degree[a] + degree[b]`, minus 1 if there is a road `a-b`. Degrees are counted once, and a matrix answers "is there a road?" in `O(1)`.

**Dry run:** on the example, the degrees of cities 0 to 3 are `2, 3, 1, 2`.

| Pair | Degree sum | Joined? | Rank | Best |
|---|---|---|---|---|
| 0, 1 | 5 | yes | 4 | 4 |
| 0, 2 | 3 | no | 3 | 4 |
| 0, 3 | 4 | yes | 3 | 4 |
| 1, 2 | 4 | yes | 3 | 4 |
| 1, 3 | 5 | yes | 4 | 4 |
| 2, 3 | 3 | no | 3 | 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maximalNetworkRank(int n, vector<vector<int>>& roads) {
        vector<int> degree(n, 0);
        vector<vector<bool>> joined(n, vector<bool>(n, false));
        for (const auto& road : roads) {
            degree[road[0]]++;
            degree[road[1]]++;
            joined[road[0]][road[1]] = joined[road[1]][road[0]] = true;
        }
        int best = 0;
        for (int a = 0; a < n; a++) {
            for (int b = a + 1; b < n; b++) {  // two different cities, each pair once
                best = max(best, degree[a] + degree[b] - (joined[a][b] ? 1 : 0));
            }
        }
        return best;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> example = {{0, 1}, {0, 3}, {1, 2}, {1, 3}};
    assert(solution.maximalNetworkRank(4, example) == 4);
    vector<vector<int>> none;
    assert(solution.maximalNetworkRank(2, none) == 0);
    vector<vector<int>> split = {{0, 1}, {1, 2}, {2, 3}, {2, 4}, {5, 6}, {5, 7}};
    assert(solution.maximalNetworkRank(8, split) == 5);  // cities 2 and 5, not joined
    vector<vector<int>> triangle = {{0, 1}, {1, 2}, {0, 2}};
    assert(solution.maximalNetworkRank(3, triangle) == 3);  // every pair is joined: 2 + 2 - 1
    cout << "All tests passed\n";
}
```

**Complexity:** `O(n^2 + E)` time and `O(n^2)` space, for building the matrix, reading the roads and trying all pairs.

**Edge cases:** no roads gives 0. The best two cities need not be joined, or even connected by any path.

**Follow-up:** "What if `n` is 100,000?" You cannot try all pairs. Only the highest degrees can win. Let `first` be the largest degree and `second` the next different value.

- If two or more cities have degree `first`, the candidate pairs are pairs of these cities.
- If only one city has it, the candidates pair that city with the cities of degree `second`.
- Let `target` be the degree sum of a candidate pair. If at least one candidate pair has no road, the answer is `target`. Otherwise it is `target - 1`. No other pair can have a larger degree sum than `target - 1`.

To learn whether some candidate pair has no road, compare the number of candidate pairs with the number of roads among them. Fewer roads than pairs means that some pair is not joined. This takes `O(n + E)` time. In the example, `first = 3` (city 1) and `second = 2` (cities 0 and 3). Both candidate pairs are joined, so the answer is `3 + 2 - 1 = 4`.

## Common pitfalls

1. **Adding only one direction.** For an undirected edge, `adj[u].push_back(v)` alone makes the graph directed. Add `adj[v].push_back(u)` too.
2. **Labels that start at 1.** `vector<vector<int>> adj(n)` has no slot `n`, so the access is out of bounds. Use size `n + 1`, or subtract 1 from every label.
3. **Counting vertices from the edges.** A vertex with no edge never appears in the edge list. Always use the `n` from the input.
4. **A matrix for a large graph.** `vector<vector<int>> m(n, vector<int>(n))` with `n = 100000` asks for `10^10` cells. Use an adjacency list.
5. **Trusting that the graph is connected or simple.** Unless the problem promises it, expect several components, self-loops and parallel edges. A second copy of an edge raises both degrees.
6. **Pointing the arrow the wrong way.** "`[a, b]` means you must take `b` before `a`" is the edge `b -> a`. Write one example pair on paper before you code.
7. **`int` overflow in sums and pair counts.** `n * (n - 1) / 2` with `n = 100000` is about 5 billion. Use `long long`, and cast before you multiply.

## Practice list

- [ ] [Find the Degree of Each Vertex](https://leetcode.com/problems/find-the-degree-of-each-vertex/) (LeetCode 3898, Easy): add up each row of the matrix.
- [ ] [Find if Path Exists in Graph](https://leetcode.com/problems/find-if-path-exists-in-graph/) (LeetCode 1971, Easy): build the lists, then try it after the BFS and DFS chapter.
- [ ] [Find Champion II](https://leetcode.com/problems/find-champion-ii/) (LeetCode 2924, Medium): return the only node with in-degree 0, or -1.
- [ ] [Maximum Total Importance of Roads](https://leetcode.com/problems/maximum-total-importance-of-roads/) (LeetCode 2285, Medium): give the largest values to the highest degrees.
- [ ] [Number of Provinces](https://leetcode.com/problems/number-of-provinces/) (LeetCode 547, Medium): the input is an adjacency matrix, and you count components.
- [ ] [Minimum Degree of a Connected Trio in a Graph](https://leetcode.com/problems/minimum-degree-of-a-connected-trio-in-a-graph/) (LeetCode 1761, Hard): use a matrix for edge checks, and degrees for the count.
- [ ] [Add Edges to Make Degrees of All Nodes Even](https://leetcode.com/problems/add-edges-to-make-degrees-of-all-nodes-even/) (LeetCode 2508, Hard): only the odd-degree nodes matter, and you check a few cases.

## Interview questions

<details>
<summary><strong>Q1. When would you use an adjacency matrix instead of a list?</strong></summary>

When the number of vertices is small, or the graph is dense, and I often ask whether two vertices are joined. The matrix answers that in constant time. It costs `V^2` space, and listing the neighbors costs `V` even for a vertex with one edge. For large sparse graphs I use a list.

</details>

<details>
<summary><strong>Q2. How do you check that an undirected graph is a tree?</strong></summary>

I check that it has exactly `n - 1` edges and that it is connected, using one traversal. The edge count alone is not enough: a triangle plus a separate edge has 5 vertices and 4 edges. With both facts true, there can be no cycle.

</details>

<details>
<summary><strong>Q3. Can a simple undirected graph have exactly one vertex with an odd degree?</strong></summary>

No. The degrees add up to twice the number of edges, which is even. If exactly one degree were odd, the sum would be odd. So the number of odd-degree vertices is always even, and this also holds for multigraphs.

</details>

<details>
<summary><strong>Q4. How do you notice a graph problem that never mentions a graph?</strong></summary>

I look for items and a relation between pairs of them, or situations with allowed moves between them. Then I name the node and the edge, and decide on direction and weight. After that the question usually becomes a known one, such as reachability, components, shortest path or ordering.

</details>
