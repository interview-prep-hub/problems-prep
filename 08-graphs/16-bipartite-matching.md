# Bipartite Matching

> **Level:** Expert · **Priority:** T3 · **Time:** 240 min · **Read first:** [BFS and DFS](02-bfs-and-dfs.md), [Cycle detection and bipartite graphs](05-cycle-detection-and-bipartite.md) · **Next:** [2-SAT](17-two-sat.md)

Bipartite matching pairs items from two groups, such as workers and jobs, so that nobody is used twice. You learn to find the most pairs and the cheapest pairs, and to spot matching in problems that never use the word.

## Quick revision

- A graph is **bipartite** if its nodes split into two sides and every edge joins one side to the other.
- A **matching** is a set of edges where no two share a node. Nodes on them are **matched**, others are **free**.
- An **augmenting path** starts and ends at free nodes, and its edges alternate: not matched, matched, ..., not matched. Swapping the two kinds adds one pair.
- A matching is maximum **exactly when** it has no augmenting path (Berge's theorem).
- **Kuhn:** for each left node, one DFS for an augmenting path, with a fresh `visited` array. O(L * (R + E)) for L left nodes, R right nodes and E edges.
- **Hopcroft-Karp:** BFS builds layers, then DFS takes many shortest paths in one phase. O((E + V) * sqrt(V)) for V nodes.
- **Konig** (bipartite only): minimum vertex cover = maximum matching, so maximum independent set = V - matching.
- **Minimum path cover of a DAG** (paths share no node) = n - maximum matching of the "out copy to in copy" graph.
- **Dilworth:** largest set of nodes that cannot reach each other = fewest chains. Use the same formula after adding an edge for every reachable pair.
- **Hall:** all left nodes can be matched together exactly when every set of k left nodes has at least k different neighbours.
- **Cheapest assignment:** bitmask DP in O(m * 2^m) for tiny m, Hungarian algorithm in O(n^2 * m) for n rows and m >= n columns.
- **Stable matching** (Gale-Shapley): one side proposes, the other keeps the best offer so far. O(n^2).

## How to recognize it

Ask these questions. If all answers are yes, think of matching.

1. Are there two sides, and does every allowed pair take one item from each? (If you only get a graph, can you color it with two colors?)
2. May each item be used **at most once**?
3. Do you want the **most pairs**, the **best total** over the pairs, or something that turns into this (a cover, a conflict-free group, a path cover)?
4. Can an early choice block a better later one, with no sorting rule that prevents it?

| Words in the problem | What they tell you |
|---|---|
| "maximum number of pairs", "each worker does at most one job" | Maximum matching |
| "place the most dominoes on a grid with broken cells" | Color the grid like a chessboard. A domino is a pair (black, white) |
| "fewest rows and columns that cover all marked cells" | Rows and columns are the sides, a marked cell is an edge. Konig: answer = maximum matching |
| "largest group with no conflicting pair", conflicts only between two sides | Maximum independent set = V - matching |
| "fewest paths that visit every node of a DAG exactly once" | n - matching |
| "largest set where no item can come before another" | Dilworth |
| "can everyone get a different item?" | Is the matching size equal to the number of people? |
| "assign each ... to a different ...", minimize or maximize the sum, n about 20 or less | Bitmask DP |
| The same, with hundreds of rows | Hungarian algorithm |
| "ranked preference lists", "no two would both rather be together" | Stable matching |

For the most pairs, Kuhn is enough for a few hundred nodes per side. Use Hopcroft-Karp for much larger graphs.

The hardest step is often finding the two sides. Try: people and things, rows and columns, black and white cells, odd and even columns, or two copies of every node ("leaving" and "arriving").

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| One sorted order decides who fits what (cookie size and child greed) | [Greedy](../06-recursion-backtracking-greedy/06-greedy-foundations.md) | The smallest item that fits is safe. |
| Only "can we split everyone into two teams?" | [Bipartite check](05-cycle-detection-and-bipartite.md) | You build no pairs. |
| Pairs inside one group, and the graph has odd cycles | [General matching](19-cuts-and-general-matching.md) | The simple search can miss paths there. |
| A worker takes many jobs, with limits on both sides | [Network flow](15-network-flow.md) | Matching is the special case where every limit is 1. |
| Pairs must keep their order (lines may not cross) | [LCS style DP](../09-dynamic-programming/07-lcs-and-edit-distance.md) | The order gives a DP over two prefixes. |
| Groups of any size, n about 16 | [Bitmask DP](../09-dynamic-programming/12-bitmask-dp.md) over subsets | These are groups, not pairs. |

## 1. The idea in plain English

You manage three workers and three jobs. A line means "this worker can do this job".

```mermaid
graph LR
  W0 --- J0
  W0 --- J1
  W1 --- J0
  W2 --- J1
  W2 --- J2
```

Give jobs greedily. W0 takes J0. W1 can only do J0, so W1 gets nothing. W2 takes J1. That is 2 pairs.

A good manager acts at W1's turn, when J1 is still free. W0 moves to J1, so W1 gets J0. Then W2 takes J2: 3 pairs.

- A **matching** is a set of pairs in which no node appears twice. A node in a pair is **matched**. Other nodes are **free**.
- A **maximum** matching has the most pairs possible.
- A **maximal** matching only means that no pair can be added directly. It can be smaller than a maximum one.
- A **perfect** matching leaves no node free.

## 2. Augmenting paths

The manager's question is a path in the graph. Here `===` is a current pair and `...` is an unused edge.

```text
before:  W1 ... J0 === W0 ... J1      1 pair
after:   W1 === J0 ... W0 === J1      2 pairs
```

An **alternating path** switches between unused and used edges (used = in the matching). An **augmenting path** is an alternating path from a free node to another free node. If you swap its used and unused edges ("flip the path"), you gain exactly one pair.

**Berge's theorem:** a matching M is maximum exactly when it has no augmenting path.

- If there is an augmenting path, flipping it gives a bigger matching. So M was not maximum.
- If M is not maximum, take a bigger matching B. Look only at edges that are in M or in B, but not in both. Each node touches at most one such edge from M and one from B. So these edges form paths and cycles that alternate between M and B. A cycle has equally many of each. B has more edges, so some path has more B edges than M edges. It starts and ends with B edges, its end nodes are free in M, and so it is an augmenting path for M.

So the algorithm is: flip augmenting paths until none exists.

## 3. Konig's theorem: vertex cover and independent set

- A **vertex cover** is a set of nodes that touches every edge.
- An **independent set** is a set of nodes with no edge between any two of them.
- The nodes outside a vertex cover are independent, and the reverse. So in any graph, largest independent set = V - smallest cover.

**Konig's theorem:** in a bipartite graph, smallest vertex cover = maximum matching.

No cover can be smaller than a matching: matched edges share no node, so each needs its own cover node. To build a cover of exactly that size:

1. Find a maximum matching.
2. Let Z be the free left nodes, plus everything reachable from them by alternating paths (left to right on unused edges, right to left on used edges).
3. From each matched edge, take one end into the cover: **the right end if it is in Z, otherwise the left end**.

```text
edges:             L0-R0,  L1-R0,  L2-R0,  L2-R1,  L2-R2
maximum matching:  L0-R0,  L2-R1                     size 2
free left node:    L1
Z:                 L1, then R0, then L0 (the partner of R0)
cover:             {L2} and {R0}                     size 2
independent set:   {L0, L1, R1, R2}                  size 6 - 2 = 4
```

Why it works: the size is one node per matched edge. The chosen nodes include every right node in Z (it is matched, or you found an augmenting path) and every left node outside Z (it is matched, and its partner is outside Z too). So a missed edge would have its left end `u` in Z and its right end `v` outside Z. If the edge is unused, you can walk from `u` to `v`. If it is used, `u` is not free, so you reached `u` through `v`. Both are impossible.

Konig needs two sides. A triangle has maximum matching 1, but its smallest cover has 2 nodes. In general graphs, smallest vertex cover is [NP-hard](../06-recursion-backtracking-greedy/09-np-hard-and-approximation.md).

## 4. Path cover, Dilworth and Hall

### Minimum path cover in a DAG

A **DAG** is a directed graph with no cycle. Find the fewest paths such that every node lies on exactly one path. One node alone is a path.

Start with n one-node paths. Using an edge `u -> v` glues two paths into one. Each node may get at most one next node and at most one previous node. That is a matching between "u leaving" (left copy) and "v arriving" (right copy). A matching of size k gives n - k paths, because a DAG cannot glue a path into a cycle. And any cover with p paths uses n - p edges that form a matching. So:

**minimum path cover = n - maximum matching**

If paths **may share nodes**, first add an edge `u -> v` whenever v is reachable from u (the **transitive closure**).

### Dilworth's theorem

Two nodes are **comparable** if one can reach the other. A **chain** is a set where every two nodes are comparable. An **antichain** is a set where no two are.

**Dilworth:** largest antichain = fewest chains that cover all nodes.

```text
edges: 0->2, 1->2, 2->3, 2->4
paths may not share nodes:  0-2-3, 1, 4       3 paths
after the closure:          0-2-3, 1-4        2 chains (1 reaches 4)
largest antichain:          {0, 1}            size 2
```

Why they are equal: one chain holds at most one antichain node, so you need at least as many chains. For the other direction, take a maximum matching of size k in the closure, which gives n - k chains. By Konig, k nodes of the two-copy graph cover all its edges. At least n - k original nodes have neither copy in that cover. No two of them are comparable, because the edge between them would be uncovered.

In an array, say item i comes before item j if `i < j` and `a[i] < a[j]`. Then the fewest strictly increasing subsequences that cover the array equal the length of its longest non-increasing subsequence. See [longest increasing subsequence](../09-dynamic-programming/06-longest-increasing-subsequence.md).

### Hall's theorem

**Hall:** every left node can be matched at the same time exactly when every set S of left nodes has at least |S| different neighbours. If three workers can only do jobs J0 and J1, then S has 3 workers and 2 neighbours, so someone stays without a job.

- If all left nodes are matched, the partners of S are |S| different neighbours.
- If a maximum matching leaves `u` free, let S be `u` and the left nodes reachable from it by alternating paths. Every neighbour of S is matched (a free one would give an augmenting path), and its partner is in S but is not `u`. So S has at most |S| - 1 neighbours.

### Code for Konig and path cover

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;
using Lists = vector<vector<int>>;  // neighbours of each left node

bool augment(int u, const Lists& adj, vector<int>& owner, vector<char>& visited) {
    for (int v : adj[u]) {
        if (visited[v]) continue;
        visited[v] = true;
        if (owner[v] == -1 || augment(owner[v], adj, owner, visited)) {
            owner[v] = u;
            return true;
        }
    }
    return false;
}

int maximumMatching(const Lists& adj, vector<int>& owner) {
    int pairs = 0;
    for (int u = 0; u < (int)adj.size(); u++) {
        vector<char> visited(owner.size(), false);
        pairs += augment(u, adj, owner, visited);
    }
    return pairs;
}

// Returns {left, right} nodes of one smallest vertex cover.
pair<vector<int>, vector<int>> minVertexCover(const Lists& adj, int rightCount) {
    vector<int> owner(rightCount, -1);
    maximumMatching(adj, owner);
    vector<char> matched(adj.size(), false), inZ(rightCount, false);
    for (int u : owner)
        if (u != -1) matched[u] = true;
    for (int u = 0; u < (int)adj.size(); u++)
        if (!matched[u]) augment(u, adj, owner, inZ);  // always fails, and marks Z
    pair<vector<int>, vector<int>> cover;
    for (int v = 0; v < rightCount; v++) {
        if (owner[v] == -1) continue;
        if (inZ[v]) cover.second.push_back(v);
        else cover.first.push_back(owner[v]);
    }
    return cover;
}

// adj is a DAG on nodes 0..n-1. Paths share no node.
int minPathCover(const Lists& adj) {
    vector<int> owner(adj.size(), -1);
    return (int)adj.size() - maximumMatching(adj, owner);
}

int main() {
    auto cover = minVertexCover({{0}, {0}, {0, 1, 2}}, 3);
    assert(cover.first == vector<int>{2} && cover.second == vector<int>{0});

    Lists dag = {{2}, {2}, {3, 4}, {}, {}};
    assert(minPathCover(dag) == 3);
    Lists closed = {{2, 3, 4}, {2, 3, 4}, {3, 4}, {}, {}};  // every reachable pair
    assert(minPathCover(closed) == 2);  // the largest antichain
    assert(minPathCover({{}, {}, {}}) == 3);  // no edges
    cout << "All tests passed\n";
}
```

The path cover is one Kuhn run: O(n * (n + E)) time and O(n + E) space. For Dilworth, build the closed lists (one DFS per node) and pass them in. They can hold about n^2 / 2 edges: O(n^3) time, O(n^2) space.

## 5. The assignment problem: pairs with a cost

Now every pair has a cost. Give each of n rows (workers) its own column (job), with n <= m, so that the total cost is smallest.

```text
          J0  J1  J2
    W0     4   1   3      greedy row by row: 1 + 2 + 6 = 9
    W1     2   0   5      best:              3 + 0 + 3 = 6
    W2     3   2   6      (W0-J2, W1-J1, W2-J0)
```

Trying all assignments grows factorially. Two better tools:

- **Bitmask DP.** Serve the rows in order. The future depends only on **which** columns are used, not on who took them. A **bitmask** stores that set: bit j is 1 if column j is used. The number of 1 bits tells you the next row. See [P3](#p3-maximum-compatibility-score-sum-leetcode-1947-medium) and [bitmask DP](../09-dynamic-programming/12-bitmask-dp.md).
- **Hungarian algorithm.** Polynomial, for large inputs. See [P7](#p7-hungarian-algorithm-classic-advanced).

To maximize, negate every value.

## 6. Stable matching in brief

Here both sides rank each other, and there is no total. A **blocking pair** is one item from each side, where both prefer each other over their current partners. A matching with no blocking pair is **stable**.

```text
students A and B both prefer company X over Y. Company X prefers B over A.
A-X, B-Y   unstable: B and X both want to switch to each other
B-X, A-Y   stable
```

The basic version has two sides of equal size. [P5](#p5-stable-marriage-with-gale-shapley-classic-medium) shows how to find one.

## 7. Solved problems

### P1. Kuhn's algorithm (Classic, Medium)

**Problem:** For each of L left nodes you get the list of right nodes it may pair with. Find a maximum matching.

**Example:** `adj = {{0,1}, {0}, {1,2}}` (the picture in section 1) gives `3` pairs.

**Pattern:** Bipartite matching

**How to recognize it:** Two sides, a list of allowed pairs, each node used at most once, and you want the most pairs.

**Brute force:** Let every left node try each free neighbour, or stay alone. That is up to (R + 1)^L choices for R right nodes.

**Key idea:** Search from each left node `u` with a DFS. For a neighbour `v`: if `v` is free, take it. If `v` has an **owner** (the left node matched to it), ask the owner to find another right node, using the same function. If the owner succeeds, take `v`. The calls that return `true` flip the augmenting path. `visited` makes sure that each right node is tried only once in one search. Some sites call this the "Hungarian algorithm". P7 is the one with costs.

One search per left node is enough. If a search from `u` fails, the left nodes it reached have neighbours only among the right nodes it reached, and those are owned inside this group. A later path that enters the group cannot leave it to reach a free node, so `u` never gets a path.

**Dry run:**

| Search from | What happens | Owners of J0, J1, J2 |
|---|---|---|
| W0 | J0 is free | W0, none, none |
| W1 | J0 belongs to W0. W0 moves to J1, which is free | W1, W0, none |
| W2 | J1 belongs to W0. W0 asks W1 for J0, but W1 has no other job. So W0 cannot move. W2 tries J2: free | W1, W0, W2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

bool augment(int u, const vector<vector<int>>& adj, vector<int>& owner, vector<char>& visited) {
    for (int v : adj[u]) {
        if (visited[v]) continue;  // already tried in this search
        visited[v] = true;
        if (owner[v] == -1 || augment(owner[v], adj, owner, visited)) {
            owner[v] = u;  // flip this part of the path
            return true;
        }
    }
    return false;
}

// owner[v] is the left node matched to right node v, or -1.
vector<int> kuhn(const vector<vector<int>>& adj, int rightCount) {
    vector<int> owner(rightCount, -1);
    for (int u = 0; u < (int)adj.size(); u++) {
        vector<char> visited(rightCount, false);  // fresh: the matching has changed
        augment(u, adj, owner, visited);
    }
    return owner;
}

int main() {
    assert((kuhn({{0, 1}, {0}, {1, 2}}, 3) == vector<int>{1, 0, 2}));
    assert(kuhn({}, 0).empty());  // empty graph
    assert((kuhn({{0}, {0}, {0}}, 1) == vector<int>{0}));  // only one can win
    assert((kuhn({{0, 1}, {0, 2}, {0}}, 3) == vector<int>{2, 0, 1}));  // two nodes move
    cout << "All tests passed\n";
}
```

**Complexity:** O(L * (R + E)) time: L searches, each clears `visited` and looks at each edge at most once. O(L + R + E) space, including the graph and the recursion stack.

### P2. Maximum Number of Accepted Invitations ([LeetCode 1820](https://leetcode.com/problems/maximum-number-of-accepted-invitations/), Medium, Premium)

**Problem:** `grid[i][j] = 1` means boy `i` may invite girl `j`. A boy invites at most one girl, and a girl accepts at most one boy. Return the most accepted invitations. There are at most 200 of each.

**Example:** `grid = [[1,1,1],[1,0,1],[0,0,1]]` gives `3`: boys 0, 1, 2 invite girls 1, 0, 2.

**Pattern:** Bipartite matching

**How to recognize it:** Boys and girls are two sides. "At most one" on both sides is the matching rule, and you want the maximum. A side of 200 is far too big for a bitmask.

**Brute force:** (n + 1)^m choices.

**Key idea:** This is Kuhn's algorithm from P1. The grid row of a boy is his neighbour list.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maximumInvitations(vector<vector<int>>& grid) {
        vector<int> boyOf(grid[0].size(), -1);
        int accepted = 0;
        for (int boy = 0; boy < (int)grid.size(); boy++) {
            vector<char> visited(grid[0].size(), false);
            if (invite(boy, grid, boyOf, visited)) accepted++;
        }
        return accepted;
    }

private:
    bool invite(int boy, const vector<vector<int>>& grid, vector<int>& boyOf, vector<char>& visited) {
        for (int girl = 0; girl < (int)boyOf.size(); girl++) {
            if (!grid[boy][girl] || visited[girl]) continue;
            visited[girl] = true;
            if (boyOf[girl] == -1 || invite(boyOf[girl], grid, boyOf, visited)) {
                boyOf[girl] = boy;
                return true;
            }
        }
        return false;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<vector<int>> grid) { return solution.maximumInvitations(grid); };
    assert(run({{1, 1, 1}, {1, 0, 1}, {0, 0, 1}}) == 3);
    assert(run({{1, 0, 1, 0}, {1, 0, 0, 0}, {0, 0, 1, 0}, {1, 1, 1, 0}}) == 3);
    assert(run({{0}}) == 0);  // nobody can invite
    assert(run({{1, 1}, {1, 0}}) == 2);  // the first boy must move
    cout << "All tests passed\n";
}
```

**Complexity:** O(m * min(m, n) * n) time: each of m searches enters at most min(m, n + 1) boys, and each scans n cells. O(n) extra space, including the recursion stack.

### P3. Maximum Compatibility Score Sum ([LeetCode 1947](https://leetcode.com/problems/maximum-compatibility-score-sum/), Medium)

**Problem:** m students and m mentors answered the same n yes/no questions (m and n are at most 8). A pair scores one point for each equal answer. Pair them one to one with the largest total score.

**Example:** `students = [[1,1,0],[1,0,1],[0,0,1]]`, `mentors = [[1,0,0],[0,0,1],[1,1,0]]` gives `8` (3 + 2 + 3).

**Pattern:** Bitmask DP

**How to recognize it:** One-to-one assignment, and the goal is the best **sum**, not the number of pairs. The limit of 8 invites an exponential method.

**Brute force:** All m! pairings: 40320 for m = 8. It grows fast.

**Key idea:** `best[mask]` is the largest total when the mentors in `mask` are used by the first k students, where k is the number of 1 bits. Student k then takes any unused mentor.

**Dry run:** the score rows for students 0, 1, 2 (one value per mentor) are `[2,0,3]`, `[2,2,1]`, `[1,3,0]`.

| Mentors used | Ways to get there | best |
|---|---|---|
| none | start | 0 |
| {0}, {1}, {2} | student 0 scores 2, 0, 3 | 2, 0, 3 |
| {0,1} | 2 + 2, or 0 + 2 | 4 |
| {0,2} | 2 + 1, or 3 + 2 | 5 |
| {1,2} | 0 + 1, or 3 + 2 | 5 |
| {0,1,2} | 4 + 0, or 5 + 3, or 5 + 1 | 8 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxCompatibilitySum(vector<vector<int>>& students, vector<vector<int>>& mentors) {
        int m = students.size(), n = students[0].size();
        vector<vector<int>> score(m, vector<int>(m, 0));
        for (int s = 0; s < m; s++)
            for (int t = 0; t < m; t++)
                for (int q = 0; q < n; q++)
                    score[s][t] += students[s][q] == mentors[t][q];

        vector<int> best(1 << m, 0);  // all scores are >= 0, so 0 is a safe start
        // Masks only grow, so best[mask] is final here.
        for (int mask = 0; mask < (1 << m) - 1; mask++) {
            int student = __builtin_popcount(mask);  // how many students are placed
            for (int mentor = 0; mentor < m; mentor++) {
                if (mask & (1 << mentor)) continue;
                int next = mask | (1 << mentor);
                best[next] = max(best[next], best[mask] + score[student][mentor]);
            }
        }
        return best.back();
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<vector<int>> s, vector<vector<int>> t) { return solution.maxCompatibilitySum(s, t); };
    assert(run({{1, 1, 0}, {1, 0, 1}, {0, 0, 1}}, {{1, 0, 0}, {0, 0, 1}, {1, 1, 0}}) == 8);
    assert(run({{0, 0}, {0, 0}, {0, 0}}, {{1, 1}, {1, 1}, {1, 1}}) == 0);
    assert(run({{1}}, {{1}}) == 1);  // one pair
    assert(run({{1, 0}, {1, 1}}, {{1, 1}, {0, 0}}) == 3);  // student 0 must not take mentor 0
    cout << "All tests passed\n";
}
```

**Complexity:** O(m^2 * n + m * 2^m) time: m^2 scores over n questions, then 2^m masks with m choices. O(m^2 + 2^m) space.

### P4. Campus Bikes II ([LeetCode 1066](https://leetcode.com/problems/campus-bikes-ii/), Medium, Premium)

**Problem:** n workers and m bikes are points on a grid, with n <= m <= 10. Give every worker a different bike so that the total Manhattan distance, `|x1 - x2| + |y1 - y2|`, is smallest.

**Example:** `workers = [[0,0],[2,1]]`, `bikes = [[1,2],[3,3]]` gives `6` (3 + 3).

**Pattern:** Bitmask DP

**How to recognize it:** "A different bike for each worker" plus "smallest sum" is the assignment problem. The limit of 10 points to a bitmask over bikes.

**Brute force:** Try all m! / (m - n)! ordered choices of bikes.

**Key idea:** Taking the closest pair first fails here: worker 1 with bike 0 costs 2, then worker 0 pays 6, for a total of 8. Use the DP of P3. The difference: some bikes stay unused, so the answer is the best mask with exactly n bits, not only the full mask.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int assignBikes(vector<vector<int>>& workers, vector<vector<int>>& bikes) {
        int n = workers.size(), m = bikes.size();
        vector<int> best(1 << m, INT_MAX);
        best[0] = 0;
        int answer = INT_MAX;
        for (int mask = 0; mask < (1 << m); mask++) {
            if (best[mask] == INT_MAX) continue;  // more bits than workers
            int worker = __builtin_popcount(mask);
            if (worker == n) {
                answer = min(answer, best[mask]);
                continue;
            }
            for (int bike = 0; bike < m; bike++) {
                if (mask & (1 << bike)) continue;
                int distance = abs(workers[worker][0] - bikes[bike][0]) +
                               abs(workers[worker][1] - bikes[bike][1]);
                int next = mask | (1 << bike);
                best[next] = min(best[next], best[mask] + distance);
            }
        }
        return answer;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<vector<int>> w, vector<vector<int>> b) { return solution.assignBikes(w, b); };
    assert(run({{0, 0}, {2, 1}}, {{1, 2}, {3, 3}}) == 6);  // closest pair first gives 8
    assert(run({{0, 0}, {1, 1}, {2, 0}}, {{1, 0}, {2, 2}, {2, 1}}) == 4);
    assert(run({{0, 0}}, {{5, 5}, {1, 0}}) == 1);  // a bike stays unused
    cout << "All tests passed\n";
}
```

**Complexity:** O(m * 2^m) time, with m choices for each mask. O(2^m) space.

### P5. Stable marriage with Gale-Shapley (Classic, Medium)

**Problem:** n proposers and n receivers (n >= 1) each rank everyone on the other side. Find a stable matching.

**Example:** `proposers = {{0,1,2},{0,2,1},{1,0,2}}`, `receivers = {{1,0,2},{0,2,1},{0,1,2}}` (best first) gives `{1,0,2}`: proposer 0 gets receiver 1, proposer 1 gets receiver 0, and proposer 2 gets receiver 2.

**Pattern:** Stable matching

**How to recognize it:** Both sides send ranked lists. The demand is "no two would both rather be together", and there is no sum to optimize.

**Brute force:** Check all n! matchings for a blocking pair, at O(n^2) each.

**Key idea:** A free proposer asks the best receiver he has not asked yet. The receiver keeps the better of this offer and the one she holds, and the loser becomes free again. Store each receiver's ranks in a table, so that one comparison is O(1).

**Dry run:**

| Offer | R already holds | Decision | R0, R1, R2 hold |
|---|---|---|---|
| P0 to R0 | nobody | keep P0 | P0, -, - |
| P1 to R0 | P0 | prefers P1, P0 is free | P1, -, - |
| P2 to R1 | nobody | keep P2 | P1, P2, - |
| P0 to R1 | P2 | prefers P0, P2 is free | P1, P0, - |
| P2 to R0 | P1 | keeps P1 | P1, P0, - |
| P2 to R2 | nobody | keep P2 | P1, P0, P2 |

Why it is correct:

- **It ends:** nobody asks the same receiver twice, so there are at most n^2 offers.
- **Everyone is matched:** a receiver with an offer is never free again. If all n rejected one proposer, all n would hold someone, but only n - 1 others exist.
- **It is stable:** if `p` prefers `r` to his final partner, he asked `r` and lost to someone she prefers. Her partner only improves, so she does not want `p`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Both inputs are n lists of 0..n-1, best first. Returns the receiver of each proposer.
vector<int> galeShapley(const vector<vector<int>>& proposers, const vector<vector<int>>& receivers) {
    int n = proposers.size();
    vector<vector<int>> rankOf(n, vector<int>(n));  // smaller is better
    for (int r = 0; r < n; r++)
        for (int k = 0; k < n; k++) rankOf[r][receivers[r][k]] = k;

    vector<int> holds(n, -1), nextChoice(n, 0);
    queue<int> freeProposers;
    for (int p = 0; p < n; p++) freeProposers.push(p);
    while (!freeProposers.empty()) {
        int p = freeProposers.front();
        freeProposers.pop();
        int r = proposers[p][nextChoice[p]++];
        if (holds[r] == -1) {
            holds[r] = p;
        } else if (rankOf[r][p] < rankOf[r][holds[r]]) {
            freeProposers.push(holds[r]);
            holds[r] = p;
        } else {
            freeProposers.push(p);  // rejected: he tries his next choice later
        }
    }
    vector<int> partner(n);
    for (int r = 0; r < n; r++) partner[holds[r]] = r;
    return partner;
}

int main() {
    assert((galeShapley({{0, 1, 2}, {0, 2, 1}, {1, 0, 2}}, {{1, 0, 2}, {0, 2, 1}, {0, 1, 2}}) ==
            vector<int>{1, 0, 2}));
    assert(galeShapley({{0}}, {{0}}) == vector<int>{0});
    // Two stable matchings: proposers get their better one.
    vector<vector<int>> first = {{0, 1}, {1, 0}}, second = {{1, 0}, {0, 1}};
    assert((galeShapley(first, second) == vector<int>{0, 1}));
    assert((galeShapley(second, first) == vector<int>{1, 0}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time, for the rank table and at most n^2 offers. O(n^2) space for the table.

### P6. Hopcroft-Karp (Classic, Hard)

**Problem:** Find the size of a maximum matching in a large bipartite graph, say 50,000 nodes per side and 200,000 edges.

**Example:** `adj = {{0,1}, {0}, {1,2}, {2,3}}` with 4 right nodes gives `4`.

**Pattern:** Bipartite matching

**How to recognize it:** A plain "most pairs" question, but Kuhn's worst case (about 10^10 steps) is too slow.

**Brute force:** Kuhn: O(L * (R + E)).

**Key idea:** Work in **phases** (one BFS, then many DFS calls). Each phase flips many shortest augmenting paths.

1. A BFS starts from **all** free left nodes at layer 0. From a left node, go to a right neighbour and then to its owner, one layer deeper. `limit` is the first layer that sees a free right node.
2. A DFS from each free left node moves only one layer deeper, and ends only at a free right node from layer `limit`. Each left node is tried once per phase, so the paths share no node.

Each phase makes the shortest augmenting path longer. After about sqrt(V) phases, every remaining path uses more than sqrt(V) nodes. The missing pairs have separate paths, so fewer than sqrt(V) pairs are missing, and each later phase adds at least one.

**Dry run:**

| Phase | BFS layers | Paths flipped | Pairs |
|---|---|---|---|
| 1 | L0 to L3 are free, all layer 0. limit 0 | L0-R0, L2-R1, L3-R2 | 3 |
| 2 | L1: 0, L0: 1, L2: 2, L3: 3. limit 3 (R3) | L1-R0-L0-R1-L2-R2-L3-R3 | 4 |
| 3 | no free left node | none, stop | 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class HopcroftKarp {
public:
    HopcroftKarp(const vector<vector<int>>& graph, int rightCount)
        : adj(graph), mate(graph.size(), -1), owner(rightCount, -1), layer(graph.size()) {}

    int maxMatching() {  // call once
        int pairs = 0;
        while (buildLayers())
            for (int u = 0; u < (int)adj.size(); u++)
                if (mate[u] == -1 && augment(u)) pairs++;
        return pairs;
    }

private:
    vector<vector<int>> adj;
    vector<int> mate, owner, layer;  // partner of a left node, of a right node, BFS layer
    int limit = 0;

    bool buildLayers() {
        queue<int> pending;
        for (int u = 0; u < (int)adj.size(); u++) {
            layer[u] = mate[u] == -1 ? 0 : INT_MAX;
            if (mate[u] == -1) pending.push(u);
        }
        limit = INT_MAX;
        while (!pending.empty()) {
            int u = pending.front();
            pending.pop();
            for (int v : adj[u]) {
                int w = owner[v];
                if (w == -1) {
                    limit = min(limit, layer[u]);
                } else if (layer[w] == INT_MAX && layer[u] < limit) {
                    layer[w] = layer[u] + 1;
                    pending.push(w);
                }
            }
        }
        return limit != INT_MAX;  // false: no augmenting path is left
    }

    bool augment(int u) {
        int depth = layer[u];
        layer[u] = INT_MAX;  // never enter u again in this phase
        for (int v : adj[u]) {
            int w = owner[v];
            bool found = w == -1 ? depth == limit : layer[w] == depth + 1 && augment(w);
            if (found) {
                owner[v] = u;
                mate[u] = v;
                return true;
            }
        }
        return false;
    }
};

int main() {
    assert(HopcroftKarp({{0, 1}, {0}, {1, 2}, {2, 3}}, 4).maxMatching() == 4);
    assert(HopcroftKarp({{}, {}}, 2).maxMatching() == 0);  // no edges

    int n = 1000;  // the last node forces one path through every other node
    vector<vector<int>> chain(n);
    for (int u = 0; u + 1 < n; u++) chain[u] = {u, u + 1};
    chain[n - 1] = {0};
    assert(HopcroftKarp(chain, n).maxMatching() == n);
    cout << "All tests passed\n";
}
```

**Complexity:** O((E + V) * sqrt(V)) time: O(sqrt(V)) phases, each one BFS and one set of DFS calls in O(E + V). O(E + V) space, including the recursion stack.

### P7. Hungarian algorithm (Classic, Advanced)

**Problem:** Given an n x m cost matrix with 1 <= n <= m, where n and m can be in the hundreds, give every row a different column with the smallest total cost.

**Example:** `{{4,1,3},{2,0,5},{3,2,6}}` gives `6`, with columns 2, 1, 0.

**Pattern:** Bipartite matching

**How to recognize it:** "Every row gets a different column" plus "smallest total" is an assignment. Hundreds of columns rule out a bitmask.

**Brute force:** m! / (m - n)! assignments, or the bitmask DP in O(m * 2^m).

**Key idea:** Keep a number (a **potential**) `u` for each row and `v` for each column. The **reduced cost** is `cost - u - v`. Keep it >= 0 for all rows added so far, and equal to 0 (**tight**) on matched pairs. Real columns start at `v = 0`, only go down, and stay 0 while free.

**Why that is optimal:** any assignment costs its reduced costs (>= 0), plus all `u`, plus `v` of the columns it uses. No `v` is positive, so this is at least (sum of all `u`) + (sum of all `v`). Your matching costs exactly that.

**Adding a row:** search for an augmenting path as in Kuhn, on tight edges only. The **tree** is everything the search has reached. In each round, let `delta` be the smallest reduced cost from a tree row to a column outside (0 if a tight edge already leaves the tree). Add `delta` to `u` of tree rows and subtract it from `v` of tree columns. Tree edges stay tight, and a new edge becomes tight. Reduced costs that were >= 0 stay so. A new row has `u = 0`: with negative costs, its first `delta` is negative and lifts its reduced costs to >= 0.

**Dry run:** on the example, one row per round.

| Adding | Tree rows | delta | u (W0, W1, W2) | v (J0, J1, J2) | Newly reached column |
|---|---|---|---|---|---|
| W0 | W0 | 1 | 1, 0, 0 | 0, 0, 0 | J1, free: W0 takes it |
| W1 | W1 | 0 | 1, 0, 0 | 0, 0, 0 | J1, held by W0 |
| W1 | W1, W0 | 2 | 3, 2, 0 | 0, -2, 0 | J0, free: W1 takes it |
| W2 | W2 | 3 | 3, 2, 3 | 0, -2, 0 | J0, held by W1 |
| W2 | W2, W1 | 0 | 3, 2, 3 | 0, -2, 0 | J1, held by W0 |
| W2 | W2, W1, W0 | 0 | 3, 2, 3 | 0, -2, 0 | J2, free: flip |

The flip gives W0 J2, W1 J1 and W2 J0. The total 3 + 0 + 3 = 6 equals 8 (all `u`) - 2 (all `v`).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Needs 1 <= rows <= columns. Returns the smallest total and fills columnOf.
long long hungarian(const vector<vector<int>>& cost, vector<int>& columnOf) {
    int n = cost.size(), m = cost[0].size();
    const long long INF = LLONG_MAX / 4;
    // Rows and columns count from 1. Column 0 is fake: it holds the row being added.
    vector<long long> u(n + 1, 0), v(m + 1, 0);
    vector<int> rowOf(m + 1, 0), cameFrom(m + 1, 0);  // rowOf[j] = 0 means column j is free
    for (int newRow = 1; newRow <= n; newRow++) {
        rowOf[0] = newRow;
        vector<long long> slack(m + 1, INF);  // smallest reduced cost from the tree to column j
        vector<char> inTree(m + 1, false);
        int col = 0;
        while (rowOf[col] != 0) {  // stop at a free column
            inTree[col] = true;
            int row = rowOf[col], nextCol = 0;
            long long delta = INF;
            for (int j = 1; j <= m; j++) {
                if (inTree[j]) continue;
                long long reduced = cost[row - 1][j - 1] - u[row] - v[j];
                if (reduced < slack[j]) {
                    slack[j] = reduced;
                    cameFrom[j] = col;
                }
                if (slack[j] < delta) {
                    delta = slack[j];
                    nextCol = j;
                }
            }
            for (int j = 0; j <= m; j++) {
                if (inTree[j]) {
                    u[rowOf[j]] += delta;
                    v[j] -= delta;
                } else {
                    slack[j] -= delta;
                }
            }
            col = nextCol;  // its slack is now 0: a tight edge reaches it
        }
        while (col != 0) {  // flip the augmenting path
            rowOf[col] = rowOf[cameFrom[col]];
            col = cameFrom[col];
        }
    }
    columnOf.assign(n, -1);
    long long total = 0;
    for (int j = 1; j <= m; j++) {
        if (rowOf[j] == 0) continue;
        columnOf[rowOf[j] - 1] = j - 1;
        total += cost[rowOf[j] - 1][j - 1];
    }
    return total;
}

int main() {
    vector<int> columnOf;
    assert(hungarian({{4, 1, 3}, {2, 0, 5}, {3, 2, 6}}, columnOf) == 6);
    assert((columnOf == vector<int>{2, 1, 0}));
    assert(hungarian({{5, 2, 9}}, columnOf) == 2 && columnOf[0] == 1);  // more columns than rows
    // P3 scores, negated.
    assert(hungarian({{-2, 0, -3}, {-2, -2, -1}, {-1, -3, 0}}, columnOf) == -8);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2 * m) time: each of n rows needs at most n rounds, because the tree gains one column per round, and a round costs O(m). O(n + m) extra space.

**Edge cases:** give a forbidden pair a huge cost (for costs >= 0, above n times the largest real cost). If the answer uses it, no valid assignment exists.

## Common pitfalls

1. **One `visited` array for the whole run.** Marks from an old search hide paths that exist now. Clear it before each search from a left node, and never inside the recursion.
2. **Greedy pairing only.** Without augmenting paths you can stop below the maximum. Greedy still reaches at least half of it.
3. **Sides mixed up.** With one shared numbering for all nodes, color the graph first and search from one color only. Otherwise you may count a pair twice.
4. **Konig on a general graph.** "Cover = matching" and "independent set = V - matching" need a bipartite graph.
5. **Path cover without the closure.** The plain formula is for paths that share no node. If they may overlap, or for Dilworth, add all reachable pairs first.
6. **Hungarian with more rows than columns.** The search runs out of columns. Transpose the matrix.

## Practice list

- [ ] [Assign Cookies](https://leetcode.com/problems/assign-cookies/) (LeetCode 455, Easy): looks like matching, but sorting is enough.
- [ ] [Minimum XOR Sum of Two Arrays](https://leetcode.com/problems/minimum-xor-sum-of-two-arrays/) (LeetCode 1879, Hard): P3 with a minimum.
- [ ] [Minimum Cost to Connect Two Groups of Points](https://leetcode.com/problems/minimum-cost-to-connect-two-groups-of-points/) (LeetCode 1595, Hard): a node may have several edges, so mask the smaller group.
- [ ] [Maximum Students Taking Exam](https://leetcode.com/problems/maximum-students-taking-exam/) (LeetCode 1349, Hard): conflicts join odd and even columns, so answer = good seats - matching.
- [ ] [Russian Doll Envelopes](https://leetcode.com/problems/russian-doll-envelopes/) (LeetCode 354, Hard): a longest chain, solved as LIS.

## Interview questions

<details>
<summary><strong>Q1. How is bipartite matching a max flow problem?</strong></summary>

Add a source with an edge to every left node and a sink with an edge from every right node. Direct the middle edges left to right, all with capacity 1. The maximum flow equals the maximum matching.

</details>

<details>
<summary><strong>Q2. On a grid with blocked cells, what is the largest set of open cells with no two side by side?</strong></summary>

Color the cells like a chessboard, so the grid graph is bipartite. The answer is a maximum independent set: the number of open cells minus the maximum matching.

</details>

<details>
<summary><strong>Q3. When would you use Hopcroft-Karp instead of Kuhn?</strong></summary>

On large graphs. Kuhn's worst case is about O(V * E), against O(E * sqrt(V)) for Hopcroft-Karp.

</details>

<details>
<summary><strong>Q4. Does Gale-Shapley treat both sides equally?</strong></summary>

No. Each proposer gets the best partner possible in any stable matching, and each receiver gets the worst. To favour the other side, let it propose.

</details>
