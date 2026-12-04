# BFS Shortest Path Patterns

> **Level:** Intermediate · **Priority:** T1 · **Time:** 360 min · **Read first:** [BFS and DFS](02-bfs-and-dfs.md), [Grid graphs](03-grid-graphs.md) · **Next:** [Cycle detection and bipartite graphs](05-cycle-detection-and-bipartite.md)

BFS (breadth-first search) visits a graph in rings: first everything 1 step away, then everything 2 steps away. So it finds the fewest steps. The hard part in interviews is seeing the graph, and deciding what one node of that graph is.

## Quick revision

- **BFS gives the shortest path when every edge costs the same**, because it handles nodes in order of distance.
- Mark a node visited **when you push it**, not when you pop it.
- To count levels, read `q.size()` before the inner loop, or store `dist` for each node.
- Plain BFS costs **O(V + E)**: V is the number of nodes (vertices), E the number of edges.
- **Multi-source BFS:** push every source at distance 0, then run one normal BFS. Use it for "distance to the nearest X".
- **State-space BFS:** a node is a **state**, which is everything that decides your next moves: `(cell, keys)`, `(node, color)`, a whole string.
- Count the states before you code: positions times extra information.
- **0-1 BFS:** edges cost 0 or 1. Use a deque. Cost 0 goes to the front, cost 1 goes to the back.
- In 0-1 BFS, improve a distance when you find a smaller one. A first visit is not final.
- **Bidirectional BFS:** search from the start and from the target, always grow the smaller side by one whole level, and stop when they touch.
- **Keys (at most about 20):** store the set you hold as the bits of one number, a **bitmask**.
- **Edges to a whole range:** keep the unvisited nodes in a `set`, and erase each node when you reach it.
- **Edges inside a group** (same value, same bus): expand the group once, then never again.
- Different positive weights break BFS. Use [Dijkstra](08-dijkstra.md).

## How to recognize it

Ask these four questions. If all four answers are yes, use one of the BFS patterns.

1. Can you describe the problem as **moving from one situation to another** in single moves?
2. Does every move cost the same? (Or does every move cost only 0 or 1?)
3. Does the problem ask for the **fewest** moves, the **minimum** time, or the **nearest** something?
4. Is the number of different situations small enough to visit each one (up to a few million)?

| Words in the problem | What they tell you |
|---|---|
| "minimum number of moves", "fewest steps", "shortest path" with equal steps | BFS from the start |
| "distance to the nearest 0", "closest gate", for every cell | Multi-source BFS from all the targets at once |
| "every minute, all neighbors get infected, burn or rot" | Multi-source BFS, one level for each minute |
| "change one letter at a time", "turn one wheel one slot" | The graph is hidden: each string is a node |
| "you may remove at most k walls", "colors must alternate" | State-space BFS: add `k` left or the last color to the state |
| "collect all keys", "visit all nodes", with about 20 items or fewer | State is `(position, bitmask)` |
| "minimum number of signs to change", "walls to remove" | Some moves are free, others cost 1: 0-1 BFS |
| Start and target both given, many moves from each state | Bidirectional BFS can save much work |
| "jump to any cell in this range" | BFS with a set of unvisited nodes |
| "jump to any index with the same value", "minimum number of buses" | BFS that expands each group only once |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Edges with different positive weights | [Dijkstra](08-dijkstra.md) | Fewer edges no longer means lower cost. |
| Negative weights | [Bellman-Ford](09-bellman-ford-and-spfa.md) | A longer path can become cheaper later. |
| "make the largest step on the path as small as possible" | [Dijkstra](08-dijkstra.md), or [binary search on the answer](../04-sorting-searching/07-binary-search-on-answer.md) plus BFS | The path cost is a maximum, not a count of steps. |
| Only "can you reach it?" or "how many groups?" | [BFS and DFS](02-bfs-and-dfs.md) or [Union-Find](07-union-find.md) | No distance is needed. |
| "list all paths", "longest simple path" | [Backtracking](../06-recursion-backtracking-greedy/04-backtracking-constraint-search.md) | BFS visits each state once, so it does not try all paths. |
| A grid where you move only right or down, and add up values | [Grid DP](../09-dynamic-programming/03-grid-dp.md) | There are no cycles, so a simple fill order works. |
| Shortest paths between all pairs, small graph with weights | [Floyd-Warshall](10-floyd-warshall-and-all-pairs.md) | One table answers every pair. |
| Visit all nodes, with weighted edges | [Bitmask DP](../09-dynamic-programming/12-bitmask-dp.md) | The state is the same, but BFS levels no longer equal cost. |

To choose the variant:

```mermaid
flowchart TD
    A["Fewest moves or lowest cost"] --> B{"What does a move cost?"}
    B -->|"always 1"| G{"Does the position decide all future moves?"}
    B -->|"0 or 1"| D["0-1 BFS with a deque"]
    B -->|"other values"| E["Dijkstra or Bellman-Ford"]
    G -->|"no"| H["State-space BFS: add keys, budget or color to the node"]
    G -->|"yes"| C{"How many starting nodes?"}
    H --> C
    C -->|"many"| F["Multi-source BFS"]
    C -->|"one"| I["One-source BFS. Target known and many moves: try bidirectional"]
```

## 1. The idea in plain English

Drop a stone into a pond. The ripple reaches everything near the stone first, then things farther away. BFS is that ripple. A **queue** (first in, first out) keeps the order.

```mermaid
graph LR
    0 --- 1
    0 --- 2
    1 --- 3
    2 --- 3
    3 --- 4
```

Find the distance from node 0 to every node. The **distance** is the smallest number of edges on a path.

| Pop | Its distance | New nodes (distance) | Queue after |
|---|---|---|---|
| 0 | 0 | 1 (1), 2 (1) | `[1, 2]` |
| 1 | 1 | 3 (2) | `[2, 3]` |
| 2 | 1 | none, 3 is already marked | `[3]` |
| 3 | 2 | 4 (3) | `[4]` |
| 4 | 3 | none | `[]` |

## 2. Why BFS gives the shortest path

**The queue stays sorted.** At any moment it holds nodes with distance `d`, followed by nodes with distance `d + 1`, and nothing else. This is true at the start. It stays true, because you pop a node with distance `d` from the front and push only distance `d + 1` to the back. So nodes leave the queue in order of distance.

**So the first visit is the best one.** Suppose all nodes up to true distance `d` get the correct label. Take a node `v` with true distance `d + 1`. It has a neighbor `u` with true distance `d`. Node `v` is discovered either by `u` or by a node popped before `u`. In both cases the discoverer's label is at most `d`, so `v` gets at most `d + 1`. It cannot get less, because every label is the length of a real path.

**Weights break it.** BFS counts edges, not cost:

```text
S --5--> T          BFS reaches T over 1 edge, with cost 5
S --1--> A --1--> T     the cheapest path has 2 edges, with cost 2
```

**DFS does not work either.** DFS follows one path as deep as it can, so the first path it finds to a node may be very long.

## 3. The template

This function accepts a **list** of sources. With one source it is plain BFS. It also fills `parent`: to rebuild a path, start at a reached target, follow `parent` until -1, and reverse.

```cpp compile
// Returns the distance to every node, -1 if unreachable. parent must be filled with -1.
vector<int> bfs(const vector<vector<int>>& graph, const vector<int>& sources, vector<int>& parent) {
    vector<int> dist(graph.size(), -1);
    queue<int> q;
    for (int source : sources) {
        dist[source] = 0;
        q.push(source);
    }
    while (!q.empty()) {
        int node = q.front();
        q.pop();
        for (int next : graph[node]) {
            if (dist[next] != -1) continue;  // an earlier visit is never longer
            dist[next] = dist[node] + 1;
            parent[next] = node;
            q.push(next);  // marked before pushing, so it enters the queue once
        }
    }
    return dist;
}
```

**Counting levels.** A **level** is all the nodes with the same distance. If you only need that number (minutes or moves), you can drop `dist`: read `q.size()` once, pop exactly that many nodes, then add 1 to a counter. [P2](#p2-rotting-oranges-leetcode-994-medium) does this.

On a grid, the edges come from a list of directions, as in [Grid graphs](03-grid-graphs.md).

## 4. Multi-source BFS

Fire stations sit on a straight road. How far is each house from its **nearest** station? Put **all** stations in the queue at distance 0. Then run a normal BFS.

```text
index:      0  1  2  3  4  5  6
station:    S  .  .  .  .  S  .
distance:   0  1  2  2  1  0  1

queue:      [0, 5]  ->  [1, 4, 6]  ->  [2, 3]  ->  []
```

**Why it is correct:** imagine one extra node with an edge to every station. A BFS from that node reaches all stations after 1 step, and then continues exactly like ours. So each house gets the distance to the closest station.

**Why it is fast:** it is one BFS, O(V + E). One BFS from each of s stations costs O(s * (V + E)).

When the question is "for every cell, find the nearest X", start **from the X cells**, not from every cell.

## 5. State-space BFS: the state is more than a cell

A **state** is a full description of your situation: everything that decides which moves are allowed next. The states are the nodes of a graph that nobody gave you. You create neighbors when you need them. This is called an **implicit graph**.

To find the state, ask: **"if I stand on the same spot twice, can my future be different?"** If yes, add the thing that differs to the state.

| Problem | State | Number of states |
|---|---|---|
| Lock with 4 wheels | the 4 digits | 10,000 |
| 2 x 3 sliding puzzle | the whole board | 720 |
| Edge colors must alternate | (node, color of last edge) | 2 n |
| Remove at most k walls | (row, column, removals left) | m n (k + 1) |
| Collect k keys | (row, column, keys held) | m n 2^k |
| Visit all n nodes | (node, nodes visited) | n 2^n |

Then decide five things:

1. **State:** what is inside it.
2. **Starts:** one state, or many.
3. **Goal:** how a finished state looks.
4. **Moves:** how to list the neighbors of a state.
5. **Visited:** an array if you can number the states, a hash set if not.

The number of steps is **not** part of the state. It is the BFS distance.

## 6. 0-1 BFS with a deque

Now each edge costs **0 or 1**. A **deque** (double-ended queue) can push and pop at both ends.

- A cost 0 edge: the neighbor has the same distance as you. Push it to the **front**.
- A cost 1 edge: the neighbor is one more. Push it to the **back**.

```mermaid
graph LR
    S -->|1| A
    S -->|0| B
    B -->|0| A
    A -->|1| T
```

```text
step       deque after, front on the left    dist S A B T   what happened
start      [S:0]                                  0 - - -
pop S:0    [B:0, A:1]                             0 1 0 -   A to the back, B to the front
pop B:0    [A:0, A:1]                             0 0 0 -   A improves from 1 to 0
pop A:0    [A:1, T:1]                             0 0 0 1   T to the back
pop A:1    [T:1]                                  0 0 0 1   old copy: nothing improves
pop T:1    []                                     0 0 0 1
```

The deque holds distances `d` at the front and `d + 1` at the back, so nodes still leave in order of distance. Therefore a node's distance is final when you first **pop** it, but not when you first push it.

The core step looks like this. [P15](#p15-minimum-obstacle-removal-to-reach-corner-leetcode-2290-hard) has the full program.

```cpp snippet
if (candidate >= removed[next]) continue;   // not an improvement
removed[next] = candidate;
if (grid[r][c] == 0) dq.push_front(next);   // cost 0: same distance
else dq.push_back(next);                    // cost 1: one more
```

It costs O(V + E): a node enters the deque at most twice, first with `d + 1` and perhaps again with `d`.

## 7. Bidirectional BFS

Say every state has about 10 neighbors, the answer is 6, and states rarely repeat. One BFS creates about 10^6 = 1,000,000 states in its last ring. Two searches of depth 3, one from each end, create about 2 * 10^3 = 2,000.

```text
one side:     S ) ) ) ) ) )     T      radius 6
two sides:    S ) ) )     ( ( ( T      radius 3 + 3
```

You need a **known target**, and you must be able to follow edges backwards (easy when every move can be undone).

1. Keep two **frontiers**: the outer ring of each search.
2. Each round, take the **smaller** frontier and build its whole next ring.
3. If a new neighbor is in the other frontier, the searches have met. Return.

**Why the first meeting is shortest.** Let frontier A be `a` moves from its end, and frontier B be `b` moves from the other end. Suppose every path is longer than `a + b`. This is true at the start, when `a = b = 0` and the two ends differ. Now you expand A. If a new neighbor is in B, you found a path of length `a + b + 1`, which is the best still possible. And if a path of that length exists, its state `a + 1` moves from A's end lies in B, so you cannot miss it. So when you find no meeting, every path is longer than `a + 1 + b`. The statement stays true for the next round.

[P10](#p10-word-ladder-leetcode-127-hard) shows the code and a trace.

## 8. BFS with a bitmask of keys

A **bitmask** is a number whose bits record yes or no facts. Bit 0 says whether you hold key `a`, bit 1 key `b`, and so on. So `101` in binary means "I hold `a` and `c`". See [Bit manipulation](../05-core-patterns/17-bit-manipulation.md).

```text
pick up key i:      mask | (1 << i)
do I hold key i:    mask & (1 << i)
all k keys:         mask == (1 << k) - 1
```

In this corridor, `@` is you, `a` and `b` are keys, and `A` and `B` are their locks.

```text
cell:   0  1  2  3  4  5
        a  .  @  A  b  B
```

| Step | Cell | Mask (bits b a) | Note |
|---|---|---|---|
| 0 | 2 | 00 | lock `A` at cell 3 is closed |
| 1 | 1 | 00 | |
| 2 | 0 | 01 | picked up `a` |
| 3 | 1 | 01 | cell 1 again, with a new mask |
| 4 | 2 | 01 | |
| 5 | 3 | 01 | `A` opens |
| 6 | 4 | 11 | all keys: answer 6 |

A visited array with only the cell would forbid the walk back, and report that no path exists.

## 9. BFS with a set of unvisited nodes

Sometimes one node has edges to a **whole range**. From position `i` you may jump to any `j` with `i < j <= i + reach[i]`. There can be about n^2 / 2 edges, so you cannot afford to look at each one.

But BFS only cares about nodes that are **not yet visited**. Keep them in a `std::set`. For each popped node, walk through the unvisited nodes in its range, and erase them.

With `reach = [3, 3, 1, 1, 1, 0]`:

| Pop | Range | Found | Unvisited after | Distance of found |
|---|---|---|---|---|
| 0 | 1 to 3 | 1, 2, 3 | `{4, 5}` | 1 |
| 1 | 2 to 4 | 4 | `{5}` | 2 |
| 2 | 3 to 3 | none | `{5}` | |
| 3 | 4 to 4 | none | `{5}` | |
| 4 | 5 to 5 | 5 | `{}` | 3 |

```cpp snippet
auto it = inRow[r].upper_bound(c);               // first unvisited column after c
while (it != inRow[r].end() && *it <= c + reach) {
    int k = *it;                                 // visit column k here
    it = inRow[r].erase(it);                     // erase returns the next element
}
```

Each node is erased once, so the total is O(n log n). [Union-Find](07-union-find.md) used as a "next free position" pointer is another way.

Two related cases:

- **Edges to every node except a listed few:** walk the unvisited set and keep the listed ones. Each kept node is paid for by one listed pair, so the cost is O((V + E) log V), where E counts the listed pairs.
- **Edges between all members of a group:** expand the group once, then clear it, as in [P12](#p12-jump-game-iv-leetcode-1345-hard).

## 10. Solved problems

### P1. Shortest Path in Binary Matrix ([LeetCode 1091](https://leetcode.com/problems/shortest-path-in-binary-matrix/), Medium)

**Problem:** In an `n x n` grid of 0s and 1s, walk from the top-left cell to the bottom-right cell using only 0 cells. You may step in 8 directions. Return the number of cells on the shortest such path, or -1.

**Example:** `[[0,0,0],[1,1,0],[1,1,0]]` gives `4`: cells (0,0), (0,1), (1,2), (2,2).

**Pattern:** BFS shortest path

**How to recognize it:** "Shortest path" in a grid, and every step costs the same.

**Brute force:** Try every simple path with DFS. The number of paths grows exponentially with the number of cells.

**Key idea:** Plain BFS with 8 directions. The answer counts **cells**, so the start has distance 1.

**Dry run:** on the example. The loop stops when (2,2) is popped.

| Pop | Distance | Newly marked (distance) | Queue after |
|---|---|---|---|
| (0,0) | 1 | (0,1) (2) | (0,1) |
| (0,1) | 2 | (0,2) (3), (1,2) (3) | (0,2), (1,2) |
| (0,2) | 3 | none | (1,2) |
| (1,2) | 3 | (2,2) (4) | (2,2) |
| (2,2) | 4 | target: return 4 | |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int shortestPathBinaryMatrix(vector<vector<int>>& grid) {
        int n = grid.size();
        if (grid[0][0] == 1 || grid[n - 1][n - 1] == 1) return -1;
        vector<vector<int>> dist(n, vector<int>(n, 0));  // 0 means not visited
        dist[0][0] = 1;
        queue<pair<int, int>> q;
        q.push({0, 0});
        while (!q.empty()) {
            auto [row, col] = q.front();
            q.pop();
            if (row == n - 1 && col == n - 1) return dist[row][col];
            for (int dr = -1; dr <= 1; dr++) {
                for (int dc = -1; dc <= 1; dc++) {  // (0, 0) is harmless: already visited
                    int r = row + dr, c = col + dc;
                    if (r < 0 || r >= n || c < 0 || c >= n) continue;
                    if (grid[r][c] == 1 || dist[r][c] != 0) continue;
                    dist[r][c] = dist[row][col] + 1;
                    q.push({r, c});
                }
            }
        }
        return -1;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> example = {{0, 0, 0}, {1, 1, 0}, {1, 1, 0}};
    assert(solution.shortestPathBinaryMatrix(example) == 4);
    vector<vector<int>> single = {{0}};
    assert(solution.shortestPathBinaryMatrix(single) == 1);
    vector<vector<int>> diagonal = {{0, 1}, {1, 0}};  // a diagonal step passes between two walls
    assert(solution.shortestPathBinaryMatrix(diagonal) == 2);
    vector<vector<int>> blocked = {{1, 0}, {0, 0}};
    assert(solution.shortestPathBinaryMatrix(blocked) == -1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time, because each cell is popped once and checks 9 offsets. O(n^2) space.

**Edge cases:** a blocked start or end; `n = 1`, where the answer is 1.

**Follow-up:** "Print the path." Store a parent for each cell and walk back from the end.

### P2. Rotting Oranges ([LeetCode 994](https://leetcode.com/problems/rotting-oranges/), Medium)

**Problem:** A grid holds empty cells (0), fresh oranges (1) and rotten ones (2). Each minute, rot spreads to fresh oranges that share a side with a rotten one. Return the minutes until no fresh orange is left, or -1.

**Example:** `[[2,1,1],[1,1,0],[0,1,1]]` gives `4`.

**Pattern:** Multi-source BFS

**How to recognize it:** Something spreads from **several** places **at the same time**, one step per minute.

**Brute force:** Scan the whole grid once per minute. With V cells that is up to V minutes of V work, O(V^2).

**Key idea:** Put every rotten orange in the queue first. One BFS level is one minute. Count the fresh oranges, so that you know when to stop.

**Dry run:** on the example. It starts with 6 fresh oranges.

| Minute | Oranges that rot | Fresh left |
|---|---|---|
| 0 | start: (0,0) is rotten | 6 |
| 1 | (0,1), (1,0) | 4 |
| 2 | (0,2), (1,1) | 2 |
| 3 | (2,1) | 1 |
| 4 | (2,2) | 0 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int orangesRotting(vector<vector<int>>& grid) {
        int rows = grid.size(), cols = grid[0].size(), fresh = 0, minutes = 0;
        queue<pair<int, int>> q;
        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (grid[r][c] == 2) q.push({r, c});  // every source starts at minute 0
                if (grid[r][c] == 1) fresh++;
            }
        }
        int dirs[5] = {-1, 0, 1, 0, -1};  // neighboring pairs give the 4 directions
        while (fresh > 0 && !q.empty()) {  // stop early, or one extra minute is counted
            minutes++;
            for (int left = q.size(); left > 0; left--) {  // size is read once: one level
                auto [row, col] = q.front();
                q.pop();
                for (int d = 0; d < 4; d++) {
                    int r = row + dirs[d], c = col + dirs[d + 1];
                    if (r < 0 || r >= rows || c < 0 || c >= cols || grid[r][c] != 1) continue;
                    grid[r][c] = 2;  // marks it as visited
                    fresh--;
                    q.push({r, c});
                }
            }
        }
        return fresh == 0 ? minutes : -1;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> example = {{2, 1, 1}, {1, 1, 0}, {0, 1, 1}};
    assert(solution.orangesRotting(example) == 4);
    vector<vector<int>> unreachable = {{2, 1, 1}, {0, 1, 1}, {1, 0, 1}};
    assert(solution.orangesRotting(unreachable) == -1);
    vector<vector<int>> nothingFresh = {{0, 2}};
    assert(solution.orangesRotting(nothingFresh) == 0);
    vector<vector<int>> twoSources = {{2, 1, 1, 1, 2}};  // the two waves meet in the middle
    assert(solution.orangesRotting(twoSources) == 2);
    cout << "All tests passed\n";
}
```

**Complexity:** O(m n) time, because each cell enters the queue at most once. O(m n) space for the queue.

**Edge cases:** no fresh orange (answer 0); fresh oranges but no rotten one (-1).

### P3. 01 Matrix ([LeetCode 542](https://leetcode.com/problems/01-matrix/), Medium)

**Problem:** In a grid of 0s and 1s with at least one 0, return for each cell the distance to the nearest 0, moving up, down, left or right.

**Example:** `[[0,0,0],[0,1,0],[1,1,1]]` gives `[[0,0,0],[0,1,0],[1,2,1]]`.

**Pattern:** Multi-source BFS

**How to recognize it:** "Distance to the **nearest** ..." for **every** cell.

**Brute force:** One BFS from each 1 cell. O((m n)^2).

**Key idea:** Reverse the question. Start from all the 0 cells at once, and let the distances flow outward.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<vector<int>> updateMatrix(vector<vector<int>>& mat) {
        int rows = mat.size(), cols = mat[0].size();
        vector<vector<int>> dist(rows, vector<int>(cols, -1));  // -1 means not visited
        queue<pair<int, int>> q;
        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (mat[r][c] == 0) {
                    dist[r][c] = 0;
                    q.push({r, c});
                }
            }
        }
        int dirs[5] = {-1, 0, 1, 0, -1};
        while (!q.empty()) {
            auto [row, col] = q.front();
            q.pop();
            for (int d = 0; d < 4; d++) {
                int r = row + dirs[d], c = col + dirs[d + 1];
                if (r < 0 || r >= rows || c < 0 || c >= cols || dist[r][c] != -1) continue;
                dist[r][c] = dist[row][col] + 1;
                q.push({r, c});
            }
        }
        return dist;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> example = {{0, 0, 0}, {0, 1, 0}, {1, 1, 1}};
    assert((solution.updateMatrix(example) == vector<vector<int>>{{0, 0, 0}, {0, 1, 0}, {1, 2, 1}}));
    vector<vector<int>> zero = {{0}};  // smallest input
    assert(solution.updateMatrix(zero)[0][0] == 0);
    vector<vector<int>> farZero = {{1, 1, 1, 0}};
    assert((solution.updateMatrix(farZero) == vector<vector<int>>{{3, 2, 1, 0}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(m n) time and space, because each cell is pushed once.

**Follow-up:** "Without a queue?" Use two DP passes: one from the top-left taking the upper and left neighbors, then one from the bottom-right taking the lower and right neighbors.

### P4. Minimum Genetic Mutation ([LeetCode 433](https://leetcode.com/problems/minimum-genetic-mutation/), Medium)

**Problem:** Change `startGene` into `endGene` (8 letters each) one letter at a time. Every gene you create must be in `bank`. Return the fewest changes, or -1.

**Example:** from `"AACCGGTT"` to `"AAACGGTA"` with bank `["AACCGGTA","AACCGCTA","AAACGGTA"]` gives `2`, through `"AACCGGTA"`.

**Pattern:** BFS shortest path

**How to recognize it:** "Minimum number of changes", where each change is one move to another valid string. Genes are nodes. Genes that differ in one letter share an edge.

**Key idea:** BFS over the strings. The bank has at most 10 genes, so find neighbors by comparing with each of them.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    bool oneApart(const string& a, const string& b) {
        int differences = 0;
        for (int i = 0; i < (int)a.size(); i++) differences += a[i] != b[i];
        return differences == 1;
    }

public:
    int minMutation(string startGene, string endGene, vector<string>& bank) {
        vector<bool> used(bank.size(), false);
        queue<string> q;
        q.push(startGene);
        for (int steps = 0; !q.empty(); steps++) {
            for (int left = q.size(); left > 0; left--) {
                string gene = q.front();
                q.pop();
                if (gene == endGene) return steps;
                for (int i = 0; i < (int)bank.size(); i++) {
                    if (used[i] || !oneApart(gene, bank[i])) continue;
                    used[i] = true;
                    q.push(bank[i]);
                }
            }
        }
        return -1;
    }
};

int main() {
    Solution solution;
    vector<string> bank = {"AACCGGTA", "AACCGCTA", "AAACGGTA"};
    assert(solution.minMutation("AACCGGTT", "AAACGGTA", bank) == 2);
    vector<string> empty;
    assert(solution.minMutation("AACCGGTT", "AACCGGTA", empty) == -1);
    vector<string> tooFar = {"CCAAAAAA"};  // two letters differ and there is no middle gene
    assert(solution.minMutation("AAAAAAAA", "CCAAAAAA", tooFar) == -1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(B^2 L) time for B bank genes of length L, because each popped gene is compared with all of them. O(B L) space.

**Follow-up:** "The bank is huge." Generate the neighbors instead: 8 positions times 3 other letters, then look each one up in a hash set.

### P5. Snakes and Ladders ([LeetCode 909](https://leetcode.com/problems/snakes-and-ladders/), Medium)

**Problem:** Squares of an `n x n` board are numbered from 1 at the bottom left, changing direction on each row. From square `s` you roll to any square from `s + 1` to `s + 6` (not past `n^2`). If it has a snake or ladder (`board` value is not -1), you jump to that value, once only. Return the fewest rolls to reach `n^2`, or -1.

**Example:** `[[-1,-1],[-1,3]]` gives `1`: roll 3 goes from square 1 to square 4.

**Pattern:** BFS shortest path

**How to recognize it:** "Least number of dice rolls", and you choose each roll. Squares are nodes, and each has up to 6 one-way edges.

**Key idea:** BFS on square numbers. Convert a number to a row and column only to read the board. Mark the square where you **land** after any jump.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int snakesAndLadders(vector<vector<int>>& board) {
        int n = board.size(), last = n * n;
        vector<int> rolls(last + 1, -1);
        rolls[1] = 0;
        queue<int> q;
        q.push(1);
        while (!q.empty()) {
            int square = q.front();
            q.pop();
            for (int next = square + 1; next <= min(square + 6, last); next++) {
                int fromBottom = (next - 1) / n, offset = (next - 1) % n;
                int row = n - 1 - fromBottom;
                int col = fromBottom % 2 == 0 ? offset : n - 1 - offset;  // zigzag rows
                int land = board[row][col] == -1 ? next : board[row][col];
                if (rolls[land] != -1) continue;
                rolls[land] = rolls[square] + 1;
                q.push(land);
            }
        }
        return rolls[last];
    }
};

int main() {
    Solution solution;
    vector<vector<int>> small = {{-1, -1}, {-1, 3}};
    assert(solution.snakesAndLadders(small) == 1);
    vector<vector<int>> plain(3, vector<int>(3, -1));  // 8 squares to go, at most 6 per roll
    assert(solution.snakesAndLadders(plain) == 2);
    vector<vector<int>> trap = {{1, -1, -1}, {1, 1, 1}, {-1, 1, 1}};  // squares 2..7 lead to 1
    assert(solution.snakesAndLadders(trap) == -1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time, because each square is popped once and tries 6 rolls. O(n^2) space.

**Edge cases:** a ladder that leads to another ladder (do not follow the second); a snake you cannot avoid.

### P6. Open the Lock ([LeetCode 752](https://leetcode.com/problems/open-the-lock/), Medium)

**Problem:** A lock with 4 wheels (digits 0 to 9, wrapping around) starts at `"0000"`. One move turns one wheel one step. You may never show a code from `deadends`. Return the fewest moves to reach `target`, or -1.

**Example:** `deadends = ["0001"]`, `target = "0002"` gives `4`, for example through `0010`, `0011`, `0012`.

**Pattern:** State-space BFS, Implicit graph

**How to recognize it:** "Minimum number of turns". No graph is given, but each code has exactly 8 neighbors that you can compute.

**Key idea:** The state is the 4 digit string, so there are only 10,000 nodes. Put the dead ends into the visited set before you start.

**Dry run:** on the example.

| Moves | Some codes first seen here | Note |
|---|---|---|
| 0 | 0000 | start |
| 1 | 0010, 0090, 0009 (7 codes) | 0001 is dead |
| 2 | 0011, 0091, 0008 | |
| 3 | 0012, 1002, 0007 | |
| 4 | 0002 | answer 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int openLock(vector<string>& deadends, string target) {
        unordered_set<string> seen(deadends.begin(), deadends.end());  // never enter these
        if (seen.count("0000")) return -1;  // stuck before the first move
        seen.insert("0000");
        queue<string> q;
        q.push("0000");
        for (int turns = 0; !q.empty(); turns++) {
            for (int left = q.size(); left > 0; left--) {
                string code = q.front();
                q.pop();
                if (code == target) return turns;
                for (int wheel = 0; wheel < 4; wheel++) {
                    for (int step : {1, 9}) {  // 9 steps forward is 1 step back
                        string next = code;
                        next[wheel] = static_cast<char>('0' + (code[wheel] - '0' + step) % 10);
                        if (seen.insert(next).second) q.push(next);
                    }
                }
            }
        }
        return -1;
    }
};

int main() {
    Solution solution;
    vector<string> one = {"0001"};
    assert(solution.openLock(one, "0002") == 4);
    assert(solution.openLock(one, "0000") == 0);
    assert(solution.openLock(one, "0009") == 1);  // turning backwards wraps from 0 to 9
    vector<string> startDead = {"0000"};
    assert(solution.openLock(startDead, "8888") == -1);
    vector<string> wall = {"8887", "8889", "8878", "8898", "8788", "8988", "7888", "9888"};
    assert(solution.openLock(wall, "8888") == -1);  // all 8 neighbors of the target are dead
    cout << "All tests passed\n";
}
```

**Complexity:** at most 10,000 states with 8 moves each, so the work is bounded by a constant. In general, with w wheels it is O(10^w * w^2) on average: each state builds 2 w strings of length w. Space is O(10^w * w), plus the dead ends.

**Edge cases:** `"0000"` is a dead end; the target is `"0000"`.

**Follow-up:** "Make it faster." Use bidirectional BFS: both ends are known and every move can be undone.

### P7. Shortest Path with Alternating Colors ([LeetCode 1129](https://leetcode.com/problems/shortest-path-with-alternating-colors/), Medium)

**Problem:** A directed graph with `n` nodes has red edges and blue edges. For each node, return the length of the shortest path from node 0 whose edge colors alternate, or -1.

**Example:** `n = 3`, red edges `0->1` and `1->2`, blue edge `1->1`, gives `[0,1,3]`.

**Pattern:** State-space BFS

**How to recognize it:** The edge colors must "alternate". So which edges you may take depends on **how you arrived**.

**Key idea:** The state is `(node, color of the last edge)`. Start in both `(0, red)` and `(0, blue)`, so that either color can go first.

**Dry run:** on the example.

| Pop (node, last color) | Distance | May use | Pushes |
|---|---|---|---|
| (0, red) | 0 | blue | none |
| (0, blue) | 0 | red | (1, red) |
| (1, red) | 1 | blue | (1, blue), through the self loop |
| (1, blue) | 2 | red | (2, red) |
| (2, red) | 3 | blue | none |

Node 1 is visited twice. A visited array with only nodes would never reach node 2.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> shortestAlternatingPaths(int n, vector<vector<int>>& redEdges,
                                         vector<vector<int>>& blueEdges) {
        vector<vector<int>> graph[2] = {vector<vector<int>>(n), vector<vector<int>>(n)};
        for (auto& edge : redEdges) graph[0][edge[0]].push_back(edge[1]);
        for (auto& edge : blueEdges) graph[1][edge[0]].push_back(edge[1]);
        vector<array<int, 2>> dist(n, {-1, -1});  // dist[node][color of last edge]
        dist[0] = {0, 0};
        queue<pair<int, int>> q;
        q.push({0, 0});
        q.push({0, 1});
        vector<int> answer(n, -1);
        while (!q.empty()) {
            auto [node, color] = q.front();
            q.pop();
            if (answer[node] == -1) answer[node] = dist[node][color];  // first pop is shortest
            int other = 1 - color;
            for (int next : graph[other][node]) {
                if (dist[next][other] != -1) continue;
                dist[next][other] = dist[node][color] + 1;
                q.push({next, other});
            }
        }
        return answer;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> red = {{0, 1}, {1, 2}}, blue = {{1, 1}}, none;
    assert((solution.shortestAlternatingPaths(3, red, blue) == vector<int>{0, 1, 3}));
    assert((solution.shortestAlternatingPaths(3, red, none) == vector<int>{0, 1, -1}));
    assert((solution.shortestAlternatingPaths(1, none, none) == vector<int>{0}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + E) time, where E counts all edges, because there are 2 n states and each edge is followed from one state only. O(n + E) space.

### P8. Shortest Bridge ([LeetCode 934](https://leetcode.com/problems/shortest-bridge/), Medium)

**Problem:** A square grid of 0s (water) and 1s (land) has exactly two islands. An island is a group of land cells connected by their sides, not only by corners. Return the fewest water cells you must turn into land to join them.

**Example:** `[[0,1,0],[0,0,0],[0,0,1]]` gives `2`.

**Pattern:** Grid DFS or BFS, Multi-source BFS

**How to recognize it:** A shortest distance between two **groups** of cells, not between two cells.

**Brute force:** Compare all pairs of land cells from the two islands. O(n^4).

**Key idea:** First find one whole island with DFS. Then run a multi-source BFS from **all** its cells through the water. The ring number when you touch other land is the number of flips.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    // DFS: mark one island with 2 and collect its cells as BFS sources.
    void paint(vector<vector<int>>& grid, int row, int col, queue<pair<int, int>>& q) {
        int n = grid.size();
        if (row < 0 || row >= n || col < 0 || col >= n || grid[row][col] != 1) return;
        grid[row][col] = 2;
        q.push({row, col});
        paint(grid, row - 1, col, q);
        paint(grid, row + 1, col, q);
        paint(grid, row, col - 1, q);
        paint(grid, row, col + 1, q);
    }

public:
    int shortestBridge(vector<vector<int>>& grid) {
        int n = grid.size();
        queue<pair<int, int>> q;
        for (int r = 0; r < n && q.empty(); r++) {
            for (int c = 0; c < n && q.empty(); c++) paint(grid, r, c, q);  // first island only
        }
        int dirs[5] = {-1, 0, 1, 0, -1};
        for (int flips = 0; !q.empty(); flips++) {
            for (int left = q.size(); left > 0; left--) {
                auto [row, col] = q.front();
                q.pop();
                for (int d = 0; d < 4; d++) {
                    int r = row + dirs[d], c = col + dirs[d + 1];
                    if (r < 0 || r >= n || c < 0 || c >= n || grid[r][c] == 2) continue;
                    if (grid[r][c] == 1) return flips;  // reached the second island
                    grid[r][c] = 2;
                    q.push({r, c});
                }
            }
        }
        return -1;  // not reached when there are two islands
    }
};

int main() {
    Solution solution;
    vector<vector<int>> example = {{0, 1, 0}, {0, 0, 0}, {0, 0, 1}};
    assert(solution.shortestBridge(example) == 2);
    vector<vector<int>> tiny = {{0, 1}, {1, 0}};  // touching at a corner is not connected
    assert(solution.shortestBridge(tiny) == 1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time, because DFS and BFS each handle a cell at most once. O(n^2) space, including the recursion stack.

### P9. Minimum Knight Moves ([LeetCode 1197](https://leetcode.com/problems/minimum-knight-moves/), Medium, Premium)

**Problem:** A chess knight starts at `(0, 0)` on an endless board. Return the fewest moves to reach `(x, y)`, where `|x| + |y| <= 300`.

**Example:** `(5, 5)` gives `4`, through (2,1), (4,2) and (3,4).

**Pattern:** BFS shortest path, Implicit graph

**How to recognize it:** "Minimum number of moves" with a fixed move set, on a board too large to be given.

**Brute force:** BFS on the whole plane. It works, but it explores all four quarters.

**Key idea:** The 8 moves look the same in a mirror. So replace the target, and every square you reach, by `(|a|, |b|)`. A mirrored path has the same length, so no distance changes. A hash set avoids guessing a board size.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minKnightMoves(int x, int y) {
        x = abs(x);
        y = abs(y);
        int moves[8][2] = {{1, 2}, {2, 1}, {2, -1}, {1, -2}, {-1, -2}, {-2, -1}, {-2, 1}, {-1, 2}};
        auto key = [](int a, int b) { return a * 100000LL + b; };
        unordered_set<long long> seen = {key(0, 0)};
        queue<pair<int, int>> q;
        q.push({0, 0});
        for (int steps = 0; !q.empty(); steps++) {
            for (int left = q.size(); left > 0; left--) {
                auto [a, b] = q.front();
                q.pop();
                if (a == x && b == y) return steps;
                for (auto& move : moves) {
                    int r = abs(a + move[0]), c = abs(b + move[1]);  // fold with a mirror
                    if (seen.insert(key(r, c)).second) q.push({r, c});
                }
            }
        }
        return -1;  // not reached: a knight can get to every square
    }
};

int main() {
    Solution solution;
    assert(solution.minKnightMoves(5, 5) == 4);
    assert(solution.minKnightMoves(0, 0) == 0);
    assert(solution.minKnightMoves(1, 0) == 3);    // the neighbor square is not close
    assert(solution.minKnightMoves(-1, -1) == 2);
    assert(solution.minKnightMoves(-300, 0) == 150);  // each move gains at most 2
    cout << "All tests passed\n";
}
```

**Complexity:** if the answer is d, BFS reaches O(d^2) squares, so time and space are O(d^2) on average (hash set).

**Follow-up:** "Do better." Bidirectional BFS explores two small areas. [A* search](08-dijkstra.md) with a distance estimate is another choice.

### P10. Word Ladder ([LeetCode 127](https://leetcode.com/problems/word-ladder/), Hard)

**Problem:** Go from `beginWord` to `endWord`, changing one letter at a time. Every new word must be in `wordList`. Return the number of **words** in the shortest such chain, or 0.

**Example:** `"hit"` to `"cog"` with `["hot","dot","dog","lot","log","cog"]` gives `5`: hit, hot, dot, dog, cog.

**Pattern:** Bidirectional BFS

**How to recognize it:** Fewest one-letter changes. Both ends are known, and a change can be undone.

**Brute force:** Compare every pair of words to build all edges: O(N^2 L) for N words of length L.

**Key idea:** Make neighbors by trying 26 letters at each position. Search from both ends, always growing the smaller frontier. `unused` holds the words that neither side has reached.

**Dry run:** on the example.

| Round | Frontier expanded | Other frontier | Result | Words |
|---|---|---|---|---|
| 1 | {hit} | {cog} | new {hot} | 2 |
| 2 | {hot} | {cog} | new {dot, lot} | 3 |
| 3 | {cog}, now the smaller | {dot, lot} | new {dog, log} | 4 |
| 4 | {dog, log} | {dot, lot} | dog reaches dot: meet | 5 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int ladderLength(string beginWord, string endWord, vector<string>& wordList) {
        unordered_set<string> unused(wordList.begin(), wordList.end());
        if (!unused.count(endWord)) return 0;
        unused.erase(beginWord);
        unused.erase(endWord);
        unordered_set<string> front = {beginWord}, back = {endWord};
        for (int words = 2; !front.empty(); words++) {
            if (front.size() > back.size()) swap(front, back);  // grow the smaller side
            unordered_set<string> next;
            for (const string& word : front) {
                string candidate = word;
                for (int i = 0; i < (int)word.size(); i++) {
                    for (char letter = 'a'; letter <= 'z'; letter++) {
                        candidate[i] = letter;
                        if (back.count(candidate)) return words;  // the two searches meet
                        if (unused.erase(candidate)) next.insert(candidate);
                    }
                    candidate[i] = word[i];
                }
            }
            front = move(next);  // empty means this side is cut off
        }
        return 0;
    }
};

int main() {
    Solution solution;
    vector<string> words = {"hot", "dot", "dog", "lot", "log", "cog"};
    assert(solution.ladderLength("hit", "cog", words) == 5);
    vector<string> noEnd = {"hot", "dot", "dog", "lot", "log"};
    assert(solution.ladderLength("hit", "cog", noEnd) == 0);
    vector<string> alone = {"cog"};  // end word exists, but nothing connects it
    assert(solution.ladderLength("hit", "cog", alone) == 0);
    vector<string> letters = {"a", "b", "c"};
    assert(solution.ladderLength("a", "c", letters) == 2);
    cout << "All tests passed\n";
}
```

**Complexity:** O(26 N L^2) time on average, because each word is expanded once, tries 26 L candidates, and each costs O(L) to hash. O(N L) space.

**Edge cases:** `endWord` missing from the list; `beginWord` not in the list (that is allowed).

### P11. Sliding Puzzle ([LeetCode 773](https://leetcode.com/problems/sliding-puzzle/), Hard)

**Problem:** A 2 x 3 board holds tiles 1 to 5 and a blank (0). A move swaps the blank with a tile next to it. Return the fewest moves to reach `[[1,2,3],[4,5,0]]`, or -1.

**Example:** `[[1,2,3],[4,0,5]]` gives `1`: swap the blank and 5.

**Pattern:** State-space BFS

**How to recognize it:** A tiny puzzle and "least number of moves". The whole board is the state.

**Key idea:** Write the board as a 6 character string. There are only 6! = 720 strings. A fixed table says which indexes touch each index.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int slidingPuzzle(vector<vector<int>>& board) {
        string start;
        for (auto& row : board) {
            for (int tile : row) start += static_cast<char>('0' + tile);
        }
        vector<vector<int>> touching = {{1, 3}, {0, 2, 4}, {1, 5}, {0, 4}, {1, 3, 5}, {2, 4}};
        unordered_set<string> seen = {start};
        queue<string> q;
        q.push(start);
        for (int moves = 0; !q.empty(); moves++) {
            for (int left = q.size(); left > 0; left--) {
                string state = q.front();
                q.pop();
                if (state == "123450") return moves;
                int blank = state.find('0');
                for (int other : touching[blank]) {
                    string next = state;
                    swap(next[blank], next[other]);
                    if (seen.insert(next).second) q.push(next);
                }
            }
        }
        return -1;  // every reachable board was tried
    }
};

int main() {
    Solution solution;
    vector<vector<int>> one = {{1, 2, 3}, {4, 0, 5}};
    assert(solution.slidingPuzzle(one) == 1);
    vector<vector<int>> solved = {{1, 2, 3}, {4, 5, 0}};
    assert(solution.slidingPuzzle(solved) == 0);
    vector<vector<int>> impossible = {{1, 2, 3}, {5, 4, 0}};
    assert(solution.slidingPuzzle(impossible) == -1);
    vector<vector<int>> longer = {{4, 1, 2}, {5, 0, 3}};
    assert(solution.slidingPuzzle(longer) == 5);
    cout << "All tests passed\n";
}
```

**Complexity:** constant for this board: at most 720 states. For an r x c board it is up to (r c)! states, each costing O(r c) to copy.

**Follow-up:** "Can you say -1 without searching?" For width 3, count the pairs of tiles (blank ignored) that are in the wrong order. A board is solvable exactly when this count is even. A sideways move keeps the order, and an up or down move changes the count by an even number. That proves "only if". The "if" direction is a known theorem.

### P12. Jump Game IV ([LeetCode 1345](https://leetcode.com/problems/jump-game-iv/), Hard)

**Problem:** From index `i` of an array you may jump to `i - 1`, to `i + 1`, or to any index with the same value. Return the fewest jumps from index 0 to the last index.

**Example:** `[7,6,9,6,9,6,9,7]` gives `1`: both ends hold 7.

**Pattern:** BFS shortest path

**How to recognize it:** "Minimum number of steps", plus edges between all members of a group.

**Brute force:** Plain BFS that rescans the group on every visit. With n equal values that is O(n^2).

**Key idea:** Expand a group **once**, then clear it. The first time you pop a value at distance `d`, every index with that value gets at most `d + 1`. Later pops cannot improve that.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minJumps(vector<int>& arr) {
        int n = arr.size();
        unordered_map<int, vector<int>> groups;
        for (int i = 0; i < n; i++) groups[arr[i]].push_back(i);
        vector<int> dist(n, -1);
        dist[0] = 0;
        queue<int> q;
        q.push(0);
        while (!q.empty()) {
            int index = q.front();
            q.pop();
            auto visit = [&](int next) {
                if (next < 0 || next >= n || dist[next] != -1) return;
                dist[next] = dist[index] + 1;
                q.push(next);
            };
            visit(index - 1);
            visit(index + 1);
            for (int same : groups[arr[index]]) visit(same);
            groups[arr[index]].clear();  // this group can never help again
        }
        return dist[n - 1];
    }
};

int main() {
    Solution solution;
    vector<int> ends = {7, 6, 9, 6, 9, 6, 9, 7};
    assert(solution.minJumps(ends) == 1);
    vector<int> single = {7};
    assert(solution.minJumps(single) == 0);
    vector<int> mixed = {100, -23, -23, 404, 100, 23, 23, 23, 3, 404};
    assert(solution.minJumps(mixed) == 3);  // indexes 0, 4, 3, 9
    vector<int> allEqual(50000, 5);         // too slow unless the group is cleared
    assert(solution.minJumps(allEqual) == 1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time on average (hash map), because each index is popped once and each group is read once. O(n) space.

### P13. Bus Routes ([LeetCode 815](https://leetcode.com/problems/bus-routes/), Hard)

**Problem:** `routes[i]` lists the stops that bus `i` visits in an endless loop. Return the fewest buses needed to travel from stop `source` to stop `target`, or -1.

**Example:** `routes = [[1,2,7],[3,6,7]]`, from 1 to 6, gives `2`: change at stop 7.

**Pattern:** BFS shortest path, Implicit graph

**How to recognize it:** The thing you count is **buses**, not stops. So one BFS level must be one boarding.

**Brute force:** Join every pair of stops on a route with an edge. A route with s stops creates about s^2 / 2 edges.

**Key idea:** BFS over stops. At a stop, board each **unused** bus there, and add all its stops to the next level. Each bus is expanded once.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int numBusesToDestination(vector<vector<int>>& routes, int source, int target) {
        unordered_map<int, vector<int>> busesAt;  // stop -> buses that visit it
        for (int bus = 0; bus < (int)routes.size(); bus++) {
            for (int stop : routes[bus]) busesAt[stop].push_back(bus);
        }
        vector<bool> used(routes.size(), false);
        unordered_set<int> seen = {source};
        queue<int> q;
        q.push(source);
        for (int buses = 0; !q.empty(); buses++) {
            for (int left = q.size(); left > 0; left--) {
                int stop = q.front();
                q.pop();
                if (stop == target) return buses;
                for (int bus : busesAt[stop]) {
                    if (used[bus]) continue;
                    used[bus] = true;
                    for (int next : routes[bus]) {
                        if (seen.insert(next).second) q.push(next);
                    }
                }
            }
        }
        return -1;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> routes = {{1, 2, 7}, {3, 6, 7}};
    assert(solution.numBusesToDestination(routes, 1, 6) == 2);
    assert(solution.numBusesToDestination(routes, 3, 3) == 0);  // no bus needed
    assert(solution.numBusesToDestination(routes, 99, 6) == -1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(S) time on average and O(S) space, where S is the total length of all routes. Each route is built into the map once and expanded at most once.

### P14. Shortest Path in a Grid with Obstacles Elimination ([LeetCode 1293](https://leetcode.com/problems/shortest-path-in-a-grid-with-obstacles-elimination/), Hard)

**Problem:** Walk from the top-left to the bottom-right cell of a grid, in 4 directions. You may remove at most `k` obstacles (1s) on the way. Return the fewest steps, or -1.

**Example:** `[[0,1,1,0],[0,0,1,0]]` with `k = 1` gives `4`: go down, right, break the wall at (1,2), right.

**Pattern:** State-space BFS

**How to recognize it:** A shortest path with a **budget** you spend on the way.

**Key idea:** The state is `(cell, removals left)`. Reaching a cell again is useful only if you arrive with **more** removals left, because the earlier arrival was not later. So store the best remaining number for each cell. Also, if `k >= m + n - 3`, answer `m + n - 2` at once: a path that only goes right and down has just `m + n - 3` cells between its ends.

**Dry run:** on the example. A state is (row, column, left).

| Pop | Steps | Pushes |
|---|---|---|
| (0,0,1) | 0 | (0,1,0), (1,0,1) |
| (0,1,0) | 1 | (1,1,0) |
| (1,0,1) | 1 | (1,1,1): same cell, but more left |
| (1,1,0) | 2 | none, it cannot break (1,2) |
| (1,1,1) | 2 | (1,2,0) |
| (1,2,0) | 3 | (1,3,0) |
| (1,3,0) | 4 | target: return 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int shortestPath(vector<vector<int>>& grid, int k) {
        int rows = grid.size(), cols = grid[0].size();
        if (k >= rows + cols - 3) return rows + cols - 2;
        vector<vector<int>> best(rows, vector<int>(cols, -1));  // most removals left so far
        best[0][0] = k;
        queue<array<int, 3>> q;
        q.push({0, 0, k});
        int dirs[5] = {-1, 0, 1, 0, -1};
        for (int steps = 0; !q.empty(); steps++) {
            for (int left = q.size(); left > 0; left--) {
                auto [row, col, removals] = q.front();
                q.pop();
                if (row == rows - 1 && col == cols - 1) return steps;
                for (int d = 0; d < 4; d++) {
                    int r = row + dirs[d], c = col + dirs[d + 1];
                    if (r < 0 || r >= rows || c < 0 || c >= cols) continue;
                    int remaining = removals - grid[r][c];
                    if (remaining <= best[r][c]) continue;  // also rejects -1: no budget
                    best[r][c] = remaining;
                    q.push({r, c, remaining});
                }
            }
        }
        return -1;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> trick = {{0, 1, 1, 0}, {0, 0, 1, 0}};  // cell (1,1) is needed twice
    assert(solution.shortestPath(trick, 1) == 4);
    vector<vector<int>> example = {{0, 0, 0}, {1, 1, 0}, {0, 0, 0}, {0, 1, 1}, {0, 0, 0}};
    assert(solution.shortestPath(example, 1) == 6);
    vector<vector<int>> single = {{0}};
    assert(solution.shortestPath(single, 1) == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** O(m n k) time and space, because each cell is pushed at most k + 1 times, each time with a larger remaining value.

### P15. Minimum Obstacle Removal to Reach Corner ([LeetCode 2290](https://leetcode.com/problems/minimum-obstacle-removal-to-reach-corner/), Hard)

**Problem:** In a grid of empty cells (0) and obstacles (1), return the fewest obstacles to remove so that you can walk from the top-left to the bottom-right cell.

**Example:** `[[0,1,0],[0,1,0]]` gives `1`: the middle column blocks both rows.

**Pattern:** 0-1 BFS

**How to recognize it:** You minimize **removals**, not steps. Walking into a 0 is free. Walking into a 1 costs 1.

**Key idea:** The weight of an edge is the value of the cell you **enter**. Run 0-1 BFS.

**Dry run:** on the example. Each pair is a cell.

| Pop (removals) | Improves | Deque after, front first |
|---|---|---|
| (0,0) (0) | (0,1) to 1, (1,0) to 0 | (1,0), (0,1) |
| (1,0) (0) | (1,1) to 1 | (0,1), (1,1) |
| (0,1) (1) | (0,2) to 1, free move | (0,2), (1,1) |
| (0,2) (1) | (1,2) to 1, the target | (1,2), (1,1) |
| (1,2), then (1,1) | nothing | empty: answer 1 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minimumObstacles(vector<vector<int>>& grid) {
        int rows = grid.size(), cols = grid[0].size();
        vector<int> removed(rows * cols, INT_MAX);  // cell (r, c) has number r * cols + c
        removed[0] = 0;
        deque<int> dq = {0};
        int dirs[5] = {-1, 0, 1, 0, -1};
        while (!dq.empty()) {
            int cell = dq.front();
            dq.pop_front();
            for (int d = 0; d < 4; d++) {
                int r = cell / cols + dirs[d], c = cell % cols + dirs[d + 1];
                if (r < 0 || r >= rows || c < 0 || c >= cols) continue;
                int next = r * cols + c, candidate = removed[cell] + grid[r][c];
                if (candidate >= removed[next]) continue;
                removed[next] = candidate;
                if (grid[r][c] == 0) dq.push_front(next);
                else dq.push_back(next);
            }
        }
        return removed.back();
    }
};

int main() {
    Solution solution;
    vector<vector<int>> wall = {{0, 1, 0}, {0, 1, 0}};
    assert(solution.minimumObstacles(wall) == 1);
    vector<vector<int>> dense = {{0, 1, 1}, {1, 1, 0}, {1, 1, 0}};
    assert(solution.minimumObstacles(dense) == 2);
    vector<vector<int>> detour = {{0, 1, 0, 0, 0}, {0, 1, 0, 1, 0}, {0, 0, 0, 1, 0}};
    assert(solution.minimumObstacles(detour) == 0);  // a long free path beats a short one
    vector<vector<int>> open = {{0, 0}};  // smallest size
    assert(solution.minimumObstacles(open) == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** O(m n) time and space, because each cell enters the deque at most twice.

**Follow-up:** "Would Dijkstra work?" Yes, in O(m n log(m n)). The deque removes the log.

### P16. Minimum Cost to Make at Least One Valid Path in a Grid ([LeetCode 1368](https://leetcode.com/problems/minimum-cost-to-make-at-least-one-valid-path-in-a-grid/), Hard)

**Problem:** Each cell has an arrow: 1 right, 2 left, 3 down, 4 up. Changing one arrow costs 1. Return the minimum cost so that following arrows from the top-left cell can reach the bottom-right cell.

**Example:** `[[1,2],[4,3]]` gives `1`: go right, then turn the arrow at (0,1) downward.

**Pattern:** 0-1 BFS

**How to recognize it:** "Minimum number of changes". Following the arrow is free, and any other direction costs 1.

**Key idea:** From each cell there are 4 edges. The edge along the arrow has weight 0, the other three weight 1. A cheapest path never needs to visit a cell twice, so no arrow must be changed in two ways.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minCost(vector<vector<int>>& grid) {
        int rows = grid.size(), cols = grid[0].size();
        vector<int> cost(rows * cols, INT_MAX);
        cost[0] = 0;
        deque<int> dq = {0};
        int moves[4][2] = {{0, 1}, {0, -1}, {1, 0}, {-1, 0}};  // arrows 1, 2, 3, 4
        while (!dq.empty()) {
            int row = dq.front() / cols, col = dq.front() % cols;
            dq.pop_front();
            for (int arrow = 1; arrow <= 4; arrow++) {
                int r = row + moves[arrow - 1][0], c = col + moves[arrow - 1][1];
                if (r < 0 || r >= rows || c < 0 || c >= cols) continue;
                int weight = grid[row][col] == arrow ? 0 : 1;
                int next = r * cols + c, candidate = cost[row * cols + col] + weight;
                if (candidate >= cost[next]) continue;
                cost[next] = candidate;
                if (weight == 0) dq.push_front(next);
                else dq.push_back(next);
            }
        }
        return cost.back();
    }
};

int main() {
    Solution solution;
    vector<vector<int>> small = {{1, 2}, {4, 3}};
    assert(solution.minCost(small) == 1);
    vector<vector<int>> snake = {{1, 1, 1, 1}, {2, 2, 2, 2}, {1, 1, 1, 1}, {2, 2, 2, 2}};
    assert(solution.minCost(snake) == 3);
    vector<vector<int>> backwards = {{2, 2, 2}};  // two arrows point the wrong way
    assert(solution.minCost(backwards) == 2);
    cout << "All tests passed\n";
}
```

**Complexity:** O(m n) time and space, because each cell enters the deque at most twice and has at most 4 edges.

### P17. Shortest Path Visiting All Nodes ([LeetCode 847](https://leetcode.com/problems/shortest-path-visiting-all-nodes/), Hard)

**Problem:** In a connected undirected graph with at most 12 nodes, return the fewest edges in a walk that visits every node. You may start anywhere and repeat nodes and edges.

**Example:** `graph = [[1],[0,2],[1]]` (a line 0-1-2) gives `2`.

**Pattern:** State-space BFS, Multi-source BFS

**How to recognize it:** "Visit **all** nodes" with `n <= 12`. A tiny limit like this asks for a bitmask.

**Brute force:** Try every order of the nodes: n! orders.

**Key idea:** The state is `(node, mask of visited nodes)`. Any node may be the start, so push all `(i, only i)` at distance 0.

**Dry run:** on the example. In a mask, the bits stand for nodes 2 1 0.

| Distance | States (node, mask), in queue order |
|---|---|
| 0 | (0,001), (1,010), (2,100) |
| 1 | (1,011), (0,011), (2,110), (1,110) |
| 2 | (2,111) comes from (1,011): mask is full, answer 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int shortestPathLength(vector<vector<int>>& graph) {
        int n = graph.size(), all = (1 << n) - 1;
        vector<vector<bool>> seen(n, vector<bool>(1 << n, false));
        queue<pair<int, int>> q;
        for (int node = 0; node < n; node++) {
            seen[node][1 << node] = true;
            q.push({node, 1 << node});
        }
        for (int steps = 0; !q.empty(); steps++) {
            for (int left = q.size(); left > 0; left--) {
                auto [node, mask] = q.front();
                q.pop();
                if (mask == all) return steps;
                for (int next : graph[node]) {
                    int grown = mask | (1 << next);
                    if (seen[next][grown]) continue;
                    seen[next][grown] = true;
                    q.push({next, grown});
                }
            }
        }
        return -1;  // not reached when the graph is connected
    }
};

int main() {
    Solution solution;
    vector<vector<int>> line = {{1}, {0, 2}, {1}};
    assert(solution.shortestPathLength(line) == 2);
    vector<vector<int>> single = {{}};
    assert(solution.shortestPathLength(single) == 0);
    vector<vector<int>> star = {{1, 2, 3, 4}, {0}, {0}, {0}, {0}};  // must keep returning
    assert(solution.shortestPathLength(star) == 6);
    cout << "All tests passed\n";
}
```

**Complexity:** O(2^n (n + E)) time, because for each of the 2^n masks every node and its edges are handled at most once. O(n 2^n) space.

### P18. Shortest Path to Get All Keys ([LeetCode 864](https://leetcode.com/problems/shortest-path-to-get-all-keys/), Hard)

**Problem:** In a grid, `@` is the start, `#` a wall, lowercase letters are keys (at most 6) and uppercase letters their locks. A lock cell is open only if you hold its key. Return the fewest moves to collect all keys, or -1.

**Example:** `["@.a..","###.#","b.A.B"]` gives `8`.

**Pattern:** State-space BFS

**How to recognize it:** What you carry changes which cells are open, and there are very few keys.

**Key idea:** The state is `(cell, mask of keys)`, as in [section 8](#8-bfs-with-a-bitmask-of-keys). Locks are not goals. They only block.

**Dry run:** the winning chain in the example, as cell and mask (bits `b a`): (0,0) 00, (0,1) 00, (0,2) 01 takes `a`, then (0,3), (1,3), (2,3) with 01, (2,2) where lock `A` is now open, (2,1) 01, (2,0) 11 takes `b`. That is 8 moves.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int shortestPathAllKeys(vector<string>& grid) {
        int rows = grid.size(), cols = grid[0].size(), all = 0;
        queue<array<int, 3>> q;  // row, column, keys held
        vector<array<bool, 64>> seen(rows * cols);  // 64 = 2^6 possible masks
        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                char cell = grid[r][c];
                if (cell >= 'a' && cell <= 'f') all |= 1 << (cell - 'a');
                if (cell == '@') {
                    q.push({r, c, 0});
                    seen[r * cols + c][0] = true;
                }
            }
        }
        int dirs[5] = {-1, 0, 1, 0, -1};
        for (int steps = 0; !q.empty(); steps++) {
            for (int left = q.size(); left > 0; left--) {
                auto [row, col, mask] = q.front();
                q.pop();
                if (mask == all) return steps;
                for (int d = 0; d < 4; d++) {
                    int r = row + dirs[d], c = col + dirs[d + 1];
                    if (r < 0 || r >= rows || c < 0 || c >= cols || grid[r][c] == '#') continue;
                    char cell = grid[r][c];
                    if (cell >= 'A' && cell <= 'F' && !(mask >> (cell - 'A') & 1)) continue;
                    int held = mask;
                    if (cell >= 'a' && cell <= 'f') held |= 1 << (cell - 'a');
                    if (seen[r * cols + c][held]) continue;
                    seen[r * cols + c][held] = true;
                    q.push({r, c, held});
                }
            }
        }
        return -1;
    }
};

int main() {
    Solution solution;
    vector<string> example = {"@.a..", "###.#", "b.A.B"};
    assert(solution.shortestPathAllKeys(example) == 8);
    vector<string> corridor = {"a.@AbB"};  // must walk back over visited cells
    assert(solution.shortestPathAllKeys(corridor) == 6);
    vector<string> locked = {"@Aa"};
    assert(solution.shortestPathAllKeys(locked) == -1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(m n 2^k) time and space, because that is the number of states and each has 4 moves.

### P19. Word Ladder II ([LeetCode 126](https://leetcode.com/problems/word-ladder-ii/), Hard)

**Problem:** As in [P10](#p10-word-ladder-leetcode-127-hard), but return **every** shortest chain from `beginWord` to `endWord`, or an empty list. There are at most 500 words of at most 5 letters, and the answer is promised to be small enough to list.

**Example:** `"hit"` to `"cog"` with `["hot","dot","dog","lot","log","cog"]` gives two chains: through `dot, dog` and through `lot, log`.

**Pattern:** BFS shortest path, Graph DFS

**How to recognize it:** "Return **all** shortest paths." BFS finds the length, and then you must list the paths.

**Brute force:** Put whole paths in the queue. Many paths share their beginnings, so memory explodes.

**Key idea:** BFS from the start and record, for each word, **all** previous words that are exactly one level closer. Then run DFS **backwards** from the end word. Walking backwards never meets a dead end, because every recorded chain leads to the start.

**Dry run:** on the example.

| Level | Words (their previous words) |
|---|---|
| 0 | hit |
| 1 | hot (hit) |
| 2 | dot (hot), lot (hot) |
| 3 | dog (dot), log (lot) |
| 4 | cog (dog, log) |

`dot` and `lot` differ in one letter, but they are on the same level. So neither is a previous word of the other.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    unordered_map<string, vector<string>> previous;
    vector<vector<string>> result;
    vector<string> path;  // from the end word back toward the start

    void walkBack(const string& word, const string& beginWord) {
        path.push_back(word);
        if (word == beginWord) result.emplace_back(path.rbegin(), path.rend());
        else for (const string& earlier : previous[word]) walkBack(earlier, beginWord);
        path.pop_back();
    }

public:
    vector<vector<string>> findLadders(string beginWord, string endWord, vector<string>& wordList) {
        previous.clear();
        result.clear();
        unordered_set<string> words(wordList.begin(), wordList.end());
        unordered_map<string, int> level = {{beginWord, 0}};
        queue<string> q;
        q.push(beginWord);
        while (!q.empty()) {
            string word = q.front();
            q.pop();
            int depth = level[word];
            // From here on, no word can be a previous word of the end word.
            if (level.count(endWord) && depth >= level[endWord]) break;
            string next = word;
            for (int i = 0; i < (int)word.size(); i++) {
                for (char letter = 'a'; letter <= 'z'; letter++) {
                    next[i] = letter;
                    if (next == word || !words.count(next)) continue;
                    if (!level.count(next)) {
                        level[next] = depth + 1;
                        q.push(next);
                    }
                    if (level[next] == depth + 1) previous[next].push_back(word);
                }
                next[i] = word[i];
            }
        }
        if (level.count(endWord)) walkBack(endWord, beginWord);
        return result;
    }
};

int main() {
    Solution solution;
    vector<string> words = {"hot", "dot", "dog", "lot", "log", "cog"};
    auto chains = solution.findLadders("hit", "cog", words);
    sort(chains.begin(), chains.end());
    assert((chains == vector<vector<string>>{{"hit", "hot", "dot", "dog", "cog"},
                                             {"hit", "hot", "lot", "log", "cog"}}));
    vector<string> noEnd = {"hot"};
    assert(solution.findLadders("hit", "cog", noEnd).empty());
    vector<string> letters = {"a", "b", "c"};  // the direct step beats the route through b
    assert((solution.findLadders("a", "c", letters) == vector<vector<string>>{{"a", "c"}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(26 N L^2) time on average for the BFS, plus O(P D L) to write P chains of D words of length L. The previous lists take O(26 N L^2) space at most, plus the output.

**Follow-up:** "Only count the chains." Add up counts level by level: a word's count is the sum of the counts of its previous words. Use a big enough type.

### P20. Minimum Number of Visited Cells in a Grid ([LeetCode 2617](https://leetcode.com/problems/minimum-number-of-visited-cells-in-a-grid/), Hard)

**Problem:** From cell `(i, j)` you may jump right up to `grid[i][j]` columns, or down up to `grid[i][j]` rows. Return the fewest cells on a path from the top-left to the bottom-right cell, both included, or -1. The grid has at most 100,000 cells.

**Example:** `[[3,4,2,1],[4,2,1,1],[2,1,1,0],[3,4,1,0]]` gives `3`: (0,0), (3,0), (3,3).

**Pattern:** BFS shortest path, Ordered set

**How to recognize it:** Fewest jumps, and one jump may land anywhere in a **range**. The range can be as long as a row.

**Brute force:** BFS that checks every cell in each range: O(m n (m + n)).

**Key idea:** Keep the unvisited columns of each row, and the unvisited rows of each column, in sets. A visited cell is erased from both.

**Dry run:** on the example.

| Pop (value) | Cells on path | Newly found |
|---|---|---|
| (0,0) (3) | 1 | (0,1), (0,2), (0,3), (1,0), (2,0), (3,0) |
| (0,1) (4) | 2 | (1,1), (2,1), (3,1) |
| (0,2) (2) | 2 | (1,2), (2,2) |
| (0,3) (1) | 2 | (1,3) |
| (1,0) (4), (2,0) (2) | 2 | none, their ranges are used up |
| (3,0) (3) | 2 | (3,2), (3,3): the target has 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minimumVisitedCells(vector<vector<int>>& grid) {
        int rows = grid.size(), cols = grid[0].size();
        vector<set<int>> inRow(rows), inCol(cols);  // unvisited columns per row, rows per column
        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (r == 0 && c == 0) continue;
                inRow[r].insert(c);
                inCol[c].insert(r);
            }
        }
        vector<int> cells(rows * cols, -1);
        cells[0] = 1;
        queue<pair<int, int>> q;
        q.push({0, 0});
        while (!q.empty()) {
            auto [r, c] = q.front();
            q.pop();
            int reach = grid[r][c], count = cells[r * cols + c] + 1;
            auto it = inRow[r].upper_bound(c);  // first unvisited column after c
            while (it != inRow[r].end() && *it <= c + reach) {
                int k = *it;
                cells[r * cols + k] = count;
                q.push({r, k});
                inCol[k].erase(r);
                it = inRow[r].erase(it);  // erase returns the next element
            }
            auto jt = inCol[c].upper_bound(r);
            while (jt != inCol[c].end() && *jt <= r + reach) {
                int k = *jt;
                cells[k * cols + c] = count;
                q.push({k, c});
                inRow[k].erase(c);
                jt = inCol[c].erase(jt);
            }
        }
        return cells.back();
    }
};

int main() {
    Solution solution;
    vector<vector<int>> three = {{3, 4, 2, 1}, {4, 2, 1, 1}, {2, 1, 1, 0}, {3, 4, 1, 0}};
    assert(solution.minimumVisitedCells(three) == 3);
    vector<vector<int>> stuck = {{2, 1, 0}, {1, 0, 0}};
    assert(solution.minimumVisitedCells(stuck) == -1);
    vector<vector<int>> single = {{0}};
    assert(solution.minimumVisitedCells(single) == 1);
    vector<vector<int>> longRow(1, vector<int>(100000, 99999));  // about 5 billion edges
    longRow[0].back() = 0;  // the target value is always 0
    assert(solution.minimumVisitedCells(longRow) == 2);
    cout << "All tests passed\n";
}
```

**Complexity:** O(m n log(m n)) time, because each cell is inserted and erased once per set, and each pop does two searches. O(m n) space.

## Common pitfalls

1. **Marking visited when you pop.** The queue then fills with copies of the same node. If you also forget to skip them, the work can grow exponentially. Mark when you push.
2. **Reading `q.size()` in the loop condition.** `for (int i = 0; i < q.size(); i++)` is wrong while you push inside, because levels mix. Use `for (int left = q.size(); left > 0; left--)`.
3. **Visited by position when the state is bigger.** In [P14](#p14-shortest-path-in-a-grid-with-obstacles-elimination-leetcode-1293-hard), one flag per cell can block the only good path. Index visited by the whole state.
4. **Marking visited on the first push in 0-1 BFS.** A later cost 0 edge may give a smaller distance. Compare distances instead.
5. **Forgetting the start.** It may be blocked, a dead end, or already the goal. Test these first.
6. **Stopping bidirectional BFS carelessly.** "One node was visited by both sides" is not enough if you expand single nodes in any order. Expand whole levels, as in [section 7](#7-bidirectional-bfs).
7. **BFS on other weights.** With costs 1 and 5, BFS is wrong. Use [Dijkstra](08-dijkstra.md). A cost 2 edge can also be split into two cost 1 edges through a new node.

## Practice list

- [ ] [Nearest Exit from Entrance in Maze](https://leetcode.com/problems/nearest-exit-from-entrance-in-maze/) (LeetCode 1926, Medium): plain grid BFS, the entrance is not an exit.
- [ ] [As Far from Land as Possible](https://leetcode.com/problems/as-far-from-land-as-possible/) (LeetCode 1162, Medium): all land cells are sources.
- [ ] [Minimum Jumps to Reach Home](https://leetcode.com/problems/minimum-jumps-to-reach-home/) (LeetCode 1654, Medium): the state includes whether you just jumped back.
- [ ] [K-Similar Strings](https://leetcode.com/problems/k-similar-strings/) (LeetCode 854, Hard): only try swaps that fix the first wrong letter.
- [ ] [Minimum Number of Flips to Convert Binary Matrix to Zero Matrix](https://leetcode.com/problems/minimum-number-of-flips-to-convert-binary-matrix-to-zero-matrix/) (LeetCode 1284, Hard): the whole matrix is one bitmask.
- [ ] [Minimum Reverse Operations](https://leetcode.com/problems/minimum-reverse-operations/) (LeetCode 2612, Hard): unvisited positions in two sets, split by odd and even.
- [ ] [Minimum Moves to Move a Box to Their Target Location](https://leetcode.com/problems/minimum-moves-to-move-a-box-to-their-target-location/) (LeetCode 1263, Hard): the state is box plus player, and only pushes cost 1.
- [ ] [Escape a Large Maze](https://leetcode.com/problems/escape-a-large-maze/) (LeetCode 1036, Hard): BFS from each end, until it has seen more cells than the walls could fence in.

## Interview questions

<details>
<summary><strong>Q1. Why does BFS find the shortest path, and DFS does not?</strong></summary>

The BFS queue holds only distances `d` and `d + 1`, in that order, so nodes leave it by distance. The first time a node is reached is therefore along a shortest path. DFS goes deep along one branch first, so its first path to a node can be far longer. This holds only when all edges cost the same.

</details>

<details>
<summary><strong>Q2. How do you decide what goes into the state?</strong></summary>

I ask whether two visits to the same position can have different futures. If so, the thing that differs (keys, budget, last color) joins the state. The step count stays out, because it is the BFS distance. Then I check that the number of states is small enough.

</details>

<details>
<summary><strong>Q3. Why is 0-1 BFS correct, and what does it save?</strong></summary>

A cost 0 neighbor goes to the front and a cost 1 neighbor to the back, so the deque stays sorted by distance. That is the property Dijkstra gets from a priority queue. It costs O(V + E) instead of O(E log V). A likely follow-up is weights from 0 to a small C: use an array of C + 1 queues used in a circle, called a bucket queue.

</details>

<details>
<summary><strong>Q4. When does bidirectional BFS help?</strong></summary>

It helps when I know the target, can search backwards from it, and the frontier grows fast. It does not improve the worst-case bound, and it gains little on a long thin graph.

</details>
