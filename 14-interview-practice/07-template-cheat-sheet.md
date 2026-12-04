# Template Cheat Sheet

> **Level:** Intermediate · **Priority:** T1 · **Time:** 120 min · **Read first:** [Pattern cards](../01-pattern-recognition/06-pattern-cards.md) · **Next:** [Last-night revision](08-last-night-revision.md)

This file holds the core templates of the guide in one place. A **template** is a short piece of tested code that you learn by heart and then change to fit a problem. Learn each idea in its own chapter first, and use this file to practise and to revise.

## How to use this sheet

1. Read **Use it when** and say the clue in your own words.
2. Close the file and type the functions from memory.
3. Copy the `main()` tests under your code and run them.
4. Say the time and space cost aloud, with the reason.

Every C++ block is a complete program. In an interview you write only the code above `main()`.

Check these five things each time you reuse a template:

- Do the node numbers or positions start at 0 or at 1?
- Can a sum, a product or a count pass about 2 billion? Then use `long long`.
- What happens on empty input and on one element?
- Is the graph directed? For an undirected graph, add every edge in both directions.
- Does the input meet the **precondition** (a condition that must be true before the call)? The comments state them.

## Which template do I need?

| The problem says | Template | Time |
|---|---|---|
| "sorted", "first position where" | [Binary search](#1-binary-search) | O(log n) |
| "smallest speed or capacity that works" | [Binary search on the answer](#1-binary-search) | O(log range) checks |
| "longest, shortest or count of subarrays or substrings" with a rule | [Sliding window](#2-sliding-window) | O(n) |
| "fewest moves", "nearest", every step costs the same | [BFS](#3-bfs) | O(V + E) |
| "connected groups", "area of a region", "is there a cycle", answers from subtrees | [DFS](#4-dfs) | O(V + E) |
| "cheapest path", weights that are zero or positive | [Dijkstra](#5-dijkstra) | O((V + E) log V) |
| "merge groups", "are they connected now" while edges arrive | [Union-Find](#6-union-find) | almost O(1) per operation, amortized |
| "prerequisites", "build order" | [Topological sort](#7-topological-sort) | O(V + E) |
| "many words", "starts with" | [Trie](#8-trie) | O(word length) per call |
| "change one value, then ask about a range" | [Segment tree](#9-segment-tree) | O(log n) per call |
| "add to a value, ask for a prefix sum", "how many smaller" | [Fenwick tree](#10-fenwick-tree) | O(log n) per call |
| "find the pattern in the text", "repeated block" | [KMP](#11-kmp-string-matching) | O(n + m) |
| "number of ways", "best total", choices that repeat subproblems | [DP skeletons](#12-dp-skeletons) | states times work per state |
| "huge exponent", "a power modulo 10^9 + 7" | [Fast power](#13-fast-power) | O(log exponent) |
| "all primes up to n", "factorize many numbers" | [Sieve](#14-sieve) | O(n log log n) |

**V** is the number of nodes and **E** is the number of edges. **Amortized** means averaged over a long run of operations. If no row fits, use [How to recognize any problem](../01-pattern-recognition/01-how-to-recognize-any-problem.md) and [Constraints tell you the algorithm](../01-pattern-recognition/02-constraints-tell-you-the-algorithm.md).

## 1. Binary search

**Use it when:** one check at `mid` tells you which side to drop. A test is **monotonic** when its answers flip at most once as `x` grows, such as `no no yes yes`.

- **Smallest x that works:** `firstTrue`. **Largest x that works:** `lastTrue`.
- **Lower bound** is the first index with `a[i] >= x`. **Upper bound** is the first index with `a[i] > x`. Their difference is the count of `x`.

Chapters: [basics](../04-sorting-searching/06-binary-search-basics.md), [on the answer](../04-sorting-searching/07-binary-search-on-answer.md).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// The test reads false..false true..true. Returns the first true x in [low, high),
// or high if there is none. test(high) is never called. high - low must fit in long long.
template <class Test>
long long firstTrue(long long low, long long high, Test test) {
    while (low < high) {
        long long mid = low + (high - low) / 2;      // rounds down, so mid < high
        if (test(mid)) high = mid;
        else low = mid + 1;
    }
    return low;
}

// The test reads true..true false..false. Returns the last true x in [low, high].
// test(low) is never called, so you must know that low is a safe answer.
template <class Test>
long long lastTrue(long long low, long long high, Test test) {
    while (low < high) {
        long long mid = low + (high - low + 1) / 2;  // rounds up, because of "low = mid"
        if (test(mid)) low = mid;
        else high = mid - 1;
    }
    return low;
}

// An index of target in a sorted array, or -1.
int exactSearch(const vector<int>& a, int target) {
    int low = 0, high = (int)a.size() - 1;
    while (low <= high) {                            // one candidate must still be checked
        int mid = low + (high - low) / 2;
        if (a[mid] == target) return mid;
        if (a[mid] < target) low = mid + 1;
        else high = mid - 1;
    }
    return -1;
}

int lowerBound(const vector<int>& a, int x) {
    return (int)firstTrue(0, a.size(), [&](long long i) { return a[i] >= x; });
}

int upperBound(const vector<int>& a, int x) {
    return (int)firstTrue(0, a.size(), [&](long long i) { return a[i] > x; });
}

// Search on the answer: the smallest eating speed that finishes all piles in the given hours.
// Piles are positive, there is at least one, and hours >= number of piles.
int minSpeed(const vector<int>& piles, int hours) {
    int largest = *max_element(piles.begin(), piles.end());
    return (int)firstTrue(1, largest, [&](long long speed) {
        long long needed = 0;
        for (int pile : piles) needed += (pile - 1) / speed + 1;  // rounds up
        return needed <= hours;
    });
}

// Real numbers: a fixed number of rounds, and no +1 or -1. Needs 0 <= x <= 10^18.
double squareRoot(double x) {
    double low = 0, high = max(1.0, x);
    for (int round = 0; round < 100; round++) {
        double mid = (low + high) / 2;
        if (mid * mid >= x) high = mid;
        else low = mid;
    }
    return low;
}

int main() {
    vector<int> a = {1, 3, 3, 3, 5, 7};
    assert(lowerBound(a, 3) == 1 && upperBound(a, 3) == 4);
    assert(lowerBound(a, 9) == 6 && upperBound(a, 0) == 0);
    assert(exactSearch(a, 5) == 4 && exactSearch(a, 4) == -1);
    assert(exactSearch({}, 1) == -1 && lowerBound({}, 1) == 0);

    assert(lastTrue(0, 100, [](long long x) { return x * x <= 50; }) == 7);
    assert(firstTrue(0, 5, [](long long x) { return x > 9; }) == 5);  // nothing works

    assert(minSpeed({3, 6, 7, 11}, 8) == 4);
    assert(minSpeed({30, 11, 23, 4, 20}, 5) == 30);  // one hour for each pile
    assert(minSpeed({1000000000}, 2) == 500000000);
    assert(fabs(squareRoot(2) - 1.41421356237) < 1e-9);
    assert(fabs(squareRoot(0.25) - 0.5) < 1e-9);     // the root is larger than x
    cout << "All tests passed\n";
}
```

**Cost:** each search on the array is O(log n). `minSpeed` is O(n log M) for n piles with largest pile M, because each of about log M checks reads all piles. All use O(1) extra space.

**Watch out:**

- `(low + high) / 2` can overflow. Write `low + (high - low) / 2`.
- With `low = mid`, round `mid` up. If not, the loop can run forever.
- In `minSpeed` the largest pile always works, so it is a safe `high`. When no value is surely valid, pass one value past the range to `firstTrue`.

**Practice:**

- [Binary Search](../04-sorting-searching/06-binary-search-basics.md#p1-binary-search-leetcode-704-easy) (LeetCode 704, Easy)
- [Find First and Last Position of Element in Sorted Array](../04-sorting-searching/06-binary-search-basics.md#p9-find-first-and-last-position-of-element-in-sorted-array-leetcode-34-medium) (LeetCode 34, Medium)
- [Koko Eating Bananas](../04-sorting-searching/07-binary-search-on-answer.md#p1-koko-eating-bananas-leetcode-875-medium) (LeetCode 875, Medium)

## 2. Sliding window

**Use it when:** the problem asks about a **subarray** or **substring** (a part with no gaps), and you can update the window quickly when one item enters or leaves.

| Question | Move | Record |
|---|---|---|
| Fixed size k | add the right item, remove the one k places back | when the window is full |
| Longest valid | shrink while **broken** | after the shrink loop |
| Shortest good | shrink while **good** | inside the shrink loop |
| Count, "at most" rule | shrink while broken | add `right - left + 1` |
| Count, "at least" rule | shrink while good | add `left` |
| Count, "exactly k" | run "at most" twice | `atMost(k) - atMost(k - 1)` |

A variable window needs a rule that moves in one direction: a part of a valid window stays valid, or a window that contains a good window stays good. A sum rule loses this when numbers can be negative. Then use [prefix sums](../05-core-patterns/06-prefix-sums.md).

Chapters: [fixed size](../05-core-patterns/04-sliding-window-fixed.md), [variable size](../05-core-patterns/05-sliding-window-variable.md).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Fixed size. Needs 1 <= k <= a.size().
long long maxWindowSum(const vector<int>& a, int k) {
    long long sum = 0, best = LLONG_MIN;             // not 0: every sum may be negative
    for (int right = 0; right < (int)a.size(); right++) {
        sum += a[right];
        if (right >= k) sum -= a[right - k];
        if (right >= k - 1) best = max(best, sum);
    }
    return best;
}

// Shortest subarray with sum >= target, or 0. All values and the target are positive.
int shortestWithSumAtLeast(const vector<int>& a, long long target) {
    int left = 0, best = INT_MAX;
    long long sum = 0;
    for (int right = 0; right < (int)a.size(); right++) {
        sum += a[right];
        while (sum >= target) {                      // shrink while good
            best = min(best, right - left + 1);
            sum -= a[left++];
        }
    }
    return best == INT_MAX ? 0 : best;
}

// Count subarrays with sum >= target. All values and the target are positive.
long long countWithSumAtLeast(const vector<int>& a, long long target) {
    int left = 0;
    long long sum = 0, total = 0;
    for (int right = 0; right < (int)a.size(); right++) {
        sum += a[right];
        while (sum >= target) sum -= a[left++];
        total += left;                               // the starts 0 .. left-1 are good
    }
    return total;
}

struct AtMost {
    int longest;      // longest subarray with at most k distinct values
    long long count;  // number of such subarrays
};

AtMost atMostDistinct(const vector<int>& a, int k) {  // needs k >= 0
    unordered_map<int, int> copies;                  // value -> copies inside the window
    AtMost result = {0, 0};
    int left = 0;
    for (int right = 0; right < (int)a.size(); right++) {
        copies[a[right]]++;
        while ((int)copies.size() > k) {             // shrink while broken
            if (--copies[a[left]] == 0) copies.erase(a[left]);
            left++;
        }
        result.longest = max(result.longest, right - left + 1);
        result.count += right - left + 1;            // all valid windows that end at right
    }
    return result;
}

long long exactlyDistinct(const vector<int>& a, int k) {  // needs k >= 1
    return atMostDistinct(a, k).count - atMostDistinct(a, k - 1).count;
}

int main() {
    assert(maxWindowSum({2, 1, 5, 1, 3, 2}, 3) == 9);
    assert(maxWindowSum({-4, -2, -7}, 2) == -6);
    assert(maxWindowSum({2000000000, 2000000000}, 2) == 4000000000LL);

    assert(shortestWithSumAtLeast({2, 3, 1, 2, 4, 3}, 7) == 2);
    assert(shortestWithSumAtLeast({1, 1}, 5) == 0);
    assert(countWithSumAtLeast({1, 2, 1, 1}, 3) == 5);
    assert(countWithSumAtLeast({}, 1) == 0);

    assert(atMostDistinct({1, 2, 1, 2, 3}, 2).longest == 4);
    assert(exactlyDistinct({1, 2, 1, 2, 3}, 2) == 7);
    assert(exactlyDistinct({7, 7, 7}, 1) == 6);
    assert(atMostDistinct({1, 2}, 0).longest == 0);
    cout << "All tests passed\n";
}
```

**Cost:** O(n), because `left` and `right` only move forward. With a hash map it is O(n) on average, and the map uses extra space for at most k + 1 keys.

**Watch out:** erase a key when its count reaches 0, because `size()` counts keys. A shrink loop must stop on the empty window.

**Practice:**

- [Maximum Average Subarray I](../05-core-patterns/04-sliding-window-fixed.md#p1-maximum-average-subarray-i-leetcode-643-easy) (LeetCode 643, Easy)
- [Minimum Size Subarray Sum](../05-core-patterns/05-sliding-window-variable.md#p2-minimum-size-subarray-sum-leetcode-209-medium) (LeetCode 209, Medium)
- [Subarrays with K Different Integers](../05-core-patterns/05-sliding-window-variable.md#p9-subarrays-with-k-different-integers-leetcode-992-hard) (LeetCode 992, Hard)

## 3. BFS

**Use it when:** you need the fewest edges or moves, and every move costs the same. **BFS** (breadth-first search) uses a queue, so it visits nodes in order of distance.

- Several starting points ("nearest gate", "all rotten oranges"): put them **all** in the queue at distance 0.
- Moves that depend on more than the position (keys, walls left): put that information in the **state**, and mark states as visited.
- Edge costs of only 0 or 1: use [0-1 BFS](../08-graphs/04-bfs-shortest-path-patterns.md#6-0-1-bfs-with-a-deque). Other costs: use [Dijkstra](#5-dijkstra).

Chapters: [BFS and DFS](../08-graphs/02-bfs-and-dfs.md), [BFS shortest paths](../08-graphs/04-bfs-shortest-path-patterns.md).

The program shows a graph version with distances and a path, and a grid version that counts **levels** (all cells at the same distance).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Fewest edges from the nearest source, -1 if unreachable. parent[v] is the node before v.
vector<int> bfs(const vector<vector<int>>& graph, const vector<int>& sources, vector<int>& parent) {
    vector<int> dist(graph.size(), -1);
    parent.assign(graph.size(), -1);
    queue<int> frontier;
    for (int source : sources) {
        dist[source] = 0;
        frontier.push(source);
    }
    while (!frontier.empty()) {
        int node = frontier.front();
        frontier.pop();
        for (int next : graph[node]) {
            if (dist[next] != -1) continue;
            dist[next] = dist[node] + 1;
            parent[next] = node;
            frontier.push(next);                     // marked at push, so it enters once
        }
    }
    return dist;
}

vector<int> pathTo(const vector<int>& parent, int target) {  // target must be reachable
    vector<int> path;
    for (int node = target; node != -1; node = parent[node]) path.push_back(node);
    reverse(path.begin(), path.end());
    return path;
}

// Fewest 4-way moves from the top left to the bottom right through '.', or -1.
// The grid is not empty and all rows have the same length.
int gridSteps(vector<string> grid) {                 // a copy: we mark cells in it
    int rows = grid.size(), cols = grid[0].size();
    if (grid[0][0] != '.') return -1;
    const int dr[4] = {-1, 1, 0, 0}, dc[4] = {0, 0, -1, 1};
    queue<pair<int, int>> frontier;
    frontier.push({0, 0});
    grid[0][0] = 'x';
    for (int steps = 0; !frontier.empty(); steps++) {
        for (int left = frontier.size(); left > 0; left--) {  // exactly one level
            auto [r, c] = frontier.front();
            frontier.pop();
            if (r == rows - 1 && c == cols - 1) return steps;
            for (int d = 0; d < 4; d++) {
                int nr = r + dr[d], nc = c + dc[d];
                if (nr < 0 || nr >= rows || nc < 0 || nc >= cols || grid[nr][nc] != '.') continue;
                grid[nr][nc] = 'x';
                frontier.push({nr, nc});
            }
        }
    }
    return -1;
}

int main() {
    vector<vector<int>> graph = {{1, 2}, {0, 3}, {0, 3, 4}, {1, 2, 5}, {2}, {3}};
    vector<int> parent;
    assert((bfs(graph, {0}, parent) == vector<int>{0, 1, 1, 2, 2, 3}));
    assert((pathTo(parent, 5) == vector<int>{0, 1, 3, 5}));
    assert((bfs(graph, {4, 5}, parent) == vector<int>{2, 2, 1, 1, 0, 0}));  // two sources
    assert((bfs({{1}, {0}, {}}, {0}, parent) == vector<int>{0, 1, -1}));

    assert(gridSteps({"..#", ".#.", "..."}) == 4);
    assert(gridSteps({"."}) == 0);                   // start is the goal
    assert(gridSteps({".#", "#."}) == -1);           // diagonal moves are not allowed
    assert(gridSteps({"#"}) == -1);
    cout << "All tests passed\n";
}
```

**Cost:** O(V + E) time and O(V) extra space for a graph. A grid has `rows * cols` nodes, so it is O(rows * cols).

**Watch out:** mark a node when you **push** it, not when you pop it. Check the bounds **before** you read a grid cell.

**Practice:**

- [Shortest Path in Binary Matrix](../08-graphs/04-bfs-shortest-path-patterns.md#p1-shortest-path-in-binary-matrix-leetcode-1091-medium) (LeetCode 1091, Medium): 8 directions, and the answer counts cells
- [Rotting Oranges](../08-graphs/04-bfs-shortest-path-patterns.md#p2-rotting-oranges-leetcode-994-medium) (LeetCode 994, Medium)

## 4. DFS

**Use it when:** you need to visit everything that is connected, find a cycle, or build an answer from the answers below a node. **DFS** (depth-first search) follows one path as far as it can, then steps back.

DFS does **not** give shortest paths. A **component** of an undirected graph is a group of nodes that can all reach each other, with no edge to a node outside the group.

Chapters: [BFS and DFS](../08-graphs/02-bfs-and-dfs.md), [grid graphs](../08-graphs/03-grid-graphs.md), [tree DFS](../07-trees/03-tree-dfs-problems.md), [cycle detection](../08-graphs/05-cycle-detection-and-bipartite.md).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Components of an undirected graph. Own stack, so a very long chain cannot overflow.
int countComponents(const vector<vector<int>>& graph) {
    vector<char> visited(graph.size(), 0);
    int components = 0;
    for (int start = 0; start < (int)graph.size(); start++) {
        if (visited[start]) continue;
        components++;
        visited[start] = 1;
        vector<int> pending = {start};
        while (!pending.empty()) {
            int node = pending.back();
            pending.pop_back();
            for (int next : graph[node]) {
                if (visited[next]) continue;
                visited[next] = 1;                   // fine here: only the visited set matters
                pending.push_back(next);
            }
        }
    }
    return components;
}

// Grid flood fill: counts the 1s connected to (r, c), and turns them into 0.
int fillArea(vector<vector<int>>& grid, int r, int c) {
    if (r < 0 || r >= (int)grid.size() || c < 0 || c >= (int)grid[0].size() || grid[r][c] != 1) return 0;
    grid[r][c] = 0;                                  // mark before the recursive calls
    return 1 + fillArea(grid, r - 1, c) + fillArea(grid, r + 1, c) +
           fillArea(grid, r, c - 1) + fillArea(grid, r, c + 1);
}

int largestArea(vector<vector<int>> grid) {
    int best = 0;
    for (int r = 0; r < (int)grid.size(); r++)
        for (int c = 0; c < (int)grid[0].size(); c++) best = max(best, fillArea(grid, r, c));
    return best;
}

// Directed cycle. State: 0 = new, 1 = on the current path, 2 = finished.
bool cycleFrom(const vector<vector<int>>& graph, int node, vector<int>& state) {
    state[node] = 1;
    for (int next : graph[node]) {
        if (state[next] == 1) return true;           // an edge back into the current path
        if (state[next] == 0 && cycleFrom(graph, next, state)) return true;
    }
    state[node] = 2;
    return false;
}

bool hasCycle(const vector<vector<int>>& graph) {
    vector<int> state(graph.size(), 0);
    for (int node = 0; node < (int)graph.size(); node++)
        if (state[node] == 0 && cycleFrom(graph, node, state)) return true;
    return false;
}

// Tree DFS: return one thing to the parent, and update the global best on the way.
struct TreeNode {
    TreeNode* left = nullptr;
    TreeNode* right = nullptr;
};

int height(const TreeNode* node, int& longestPath) {  // height counted in nodes
    if (!node) return 0;
    int left = height(node->left, longestPath), right = height(node->right, longestPath);
    longestPath = max(longestPath, left + right);    // the path that turns here, in edges
    return 1 + max(left, right);                     // the parent can use only one side
}

int diameter(const TreeNode* root) {
    int longestPath = 0;
    height(root, longestPath);
    return longestPath;
}

int main() {
    assert(countComponents({{1}, {0, 2}, {1}, {4}, {3}, {6}, {5}, {}}) == 4);
    assert(countComponents({}) == 0);
    vector<vector<int>> chain(200000);
    for (int i = 0; i + 1 < 200000; i++) {
        chain[i].push_back(i + 1);
        chain[i + 1].push_back(i);
    }
    assert(countComponents(chain) == 1);

    assert(largestArea({{1, 1, 0}, {0, 1, 0}, {1, 0, 1}}) == 3);
    assert(largestArea({{1, 0}, {0, 1}}) == 1);      // diagonals do not connect
    assert(largestArea({{0}}) == 0);

    assert(hasCycle({{1}, {2}, {0}}));
    assert(!hasCycle({{1, 2}, {3}, {3}, {}}));       // two ways to node 3 are not a cycle
    assert(hasCycle({{0}}) && !hasCycle({}));

    vector<TreeNode> t(6);                           // t[0] is the root
    t[0].left = &t[1];
    t[0].right = &t[2];
    t[1].left = &t[3];
    t[1].right = &t[4];
    assert(diameter(&t[0]) == 3);                    // t3, t1, t0, t2
    vector<TreeNode> u(6);                           // the longest path avoids the root
    u[0].left = &u[1];
    u[1].left = &u[2];
    u[2].left = &u[3];
    u[1].right = &u[4];
    u[4].right = &u[5];
    assert(diameter(&u[0]) == 4);                    // u3, u2, u1, u4, u5
    assert(diameter(nullptr) == 0);
    cout << "All tests passed\n";
}
```

**Cost:** the time is O(V + E) on a graph, O(rows * cols) on a grid and O(n) on a tree. The extra space is O(V) on a graph and O(rows * cols) on a grid. On a tree it is the recursion stack, as deep as the tree.

**Watch out:**

- A very deep recursion can crash the program.
- In a **directed** graph, a plain "visited" mark cannot tell a cycle from a second way to the same node. So `hasCycle` uses three states.
- `hasCycle` is wrong for an **undirected** graph: it takes the way back along the same edge for a cycle. There, give each edge once to [Union-Find](#6-union-find): `unite` returns false for an edge that closes a cycle.

**Practice:**

- [Max Area of Island](../08-graphs/03-grid-graphs.md#p4-max-area-of-island-leetcode-695-medium) (LeetCode 695, Medium)
- [Number of Provinces](../08-graphs/02-bfs-and-dfs.md#p3-number-of-provinces-leetcode-547-medium) (LeetCode 547, Medium)
- [Diameter of Binary Tree](../07-trees/03-tree-dfs-problems.md#p11-diameter-of-binary-tree-leetcode-543-easy) (LeetCode 543, Easy)

## 5. Dijkstra

**Use it when:** edges have different costs, **no cost is negative**, and you need the cheapest path. With a negative edge, use [Bellman-Ford](../08-graphs/09-bellman-ford-and-spfa.md).

**To relax** an edge `u -> v` means: if the way through `u` is cheaper, keep it. A heap pair is **stale** when a cheaper way to its node was found after it was pushed.

Chapter: [Dijkstra's algorithm](../08-graphs/08-dijkstra.md).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

using Graph = vector<vector<pair<int, int>>>;        // graph[u] holds (neighbor, weight)

// Cheapest cost from start to every node, LLONG_MAX if unreachable. Weights are >= 0.
vector<long long> dijkstra(const Graph& graph, int start, vector<int>& parent) {
    vector<long long> dist(graph.size(), LLONG_MAX);
    parent.assign(graph.size(), -1);
    priority_queue<pair<long long, int>, vector<pair<long long, int>>, greater<>> heap;
    dist[start] = 0;
    heap.push({0, start});                           // distance first, so the heap sorts by it
    while (!heap.empty()) {
        auto [d, u] = heap.top();                    // copies, because pop() destroys the top
        heap.pop();
        if (d > dist[u]) continue;                   // stale pair
        for (auto [v, weight] : graph[u]) {
            if (d + weight >= dist[v]) continue;
            dist[v] = d + weight;
            parent[v] = u;
            heap.push({dist[v], v});
        }
    }
    return dist;
}

int main() {
    Graph graph(5);
    auto addRoad = [&](int a, int b, int weight) {
        graph[a].push_back({b, weight});
        graph[b].push_back({a, weight});
    };
    addRoad(0, 1, 4);
    addRoad(0, 2, 1);
    addRoad(2, 1, 2);
    addRoad(1, 3, 5);
    addRoad(2, 3, 8);
    addRoad(3, 4, 3);
    vector<int> parent;
    assert((dijkstra(graph, 0, parent) == vector<long long>{0, 3, 1, 8, 11}));
    assert((parent == vector<int>{-1, 2, 0, 1, 3}));  // node 1 is cheaper through node 2

    assert((dijkstra(Graph(2), 0, parent) == vector<long long>{0, LLONG_MAX}));
    Graph big = {{{1, 2000000000}}, {{2, 2000000000}}, {}};
    assert(dijkstra(big, 0, parent)[2] == 4000000000LL);
    cout << "All tests passed\n";
}
```

**Cost:** O((V + E) log V) time and O(V + E) space.

| You need | Change |
|---|---|
| One target only | return when the target is popped and not stale |
| Smallest "worst edge" on the path | new value `max(d, weight)` |
| Largest probability (each `p` from 0 to 1) | max-heap, new value `d * p`, start value 1, other values 0 |
| Number of cheapest paths (all weights positive) | `ways[start] = 1`; if the new cost is lower, set `ways[v] = ways[u]`; if it is equal, add `ways[u]` (test this before the `continue`) |
| A second limit, such as coupons left | the state is `(node, extra)` |

**Watch out:** `priority_queue` is a max-heap unless you pass `greater<>`. Do not mark a node as final when you push it.

**Practice:**

- [Network Delay Time](../08-graphs/08-dijkstra.md#p1-network-delay-time-leetcode-743-medium) (LeetCode 743, Medium)
- [Path With Minimum Effort](../08-graphs/08-dijkstra.md#p5-path-with-minimum-effort-leetcode-1631-medium) (LeetCode 1631, Medium)
- [Number of Ways to Arrive at Destination](../08-graphs/08-dijkstra.md#p7-number-of-ways-to-arrive-at-destination-leetcode-1976-medium) (LeetCode 1976, Medium)

## 6. Union-Find

**Use it when:** groups only **merge**, and you ask "same group?" or "how many groups?". It is also called **DSU** (disjoint set union). It cannot split a group, and it does not follow edge directions.

Chapter: [Union-Find](../08-graphs/07-union-find.md).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class UnionFind {
    vector<int> parent, sizeOf;                      // sizeOf is correct only at a root

public:
    int groups;

    explicit UnionFind(int n) : parent(n), sizeOf(n, 1), groups(n) {
        iota(parent.begin(), parent.end(), 0);       // everyone is a root
    }
    int find(int x) {
        while (parent[x] != x) {
            parent[x] = parent[parent[x]];           // path halving keeps the trees low
            x = parent[x];
        }
        return x;
    }
    bool unite(int a, int b) {                       // false: they were already together
        a = find(a);
        b = find(b);
        if (a == b) return false;
        if (sizeOf[a] < sizeOf[b]) swap(a, b);       // hang the smaller tree under the bigger
        parent[b] = a;
        sizeOf[a] += sizeOf[b];
        groups--;
        return true;
    }
    int groupSize(int x) { return sizeOf[find(x)]; }
};

int main() {
    UnionFind triangle(4);                           // nodes 1 to 3, slot 0 is not used
    assert(triangle.unite(1, 2) && triangle.unite(1, 3));
    assert(!triangle.unite(2, 3));                   // this edge closes a cycle
    assert(triangle.groupSize(3) == 3);

    UnionFind one(1);
    assert(one.find(0) == 0 && !one.unite(0, 0) && one.groups == 1);

    mt19937 rng(7);
    for (int round = 0; round < 200; round++) {
        int n = 1 + rng() % 20;
        UnionFind fast(n);
        vector<int> label(n);                        // simple model: one group label each
        iota(label.begin(), label.end(), 0);
        for (int step = 0; step < 40; step++) {
            int a = rng() % n, b = rng() % n;
            int from = label[a], to = label[b];
            assert(fast.unite(a, b) == (from != to));
            for (int& value : label)
                if (value == from) value = to;
            int c = rng() % n, d = rng() % n;
            assert((fast.find(c) == fast.find(d)) == (label[c] == label[d]));
            assert(fast.groupSize(c) == count(label.begin(), label.end(), label[c]));
            assert(fast.groups == (int)set<int>(label.begin(), label.end()).size());
        }
    }
    cout << "All tests passed\n";
}
```

**Cost:** almost O(1) per operation, amortized. The exact bound uses the inverse Ackermann function, which stays at most 4 for any real input size. Setup and space are O(n).

**Watch out:** link the **roots**, not `a` and `b` themselves. Lower the group count only when two groups really merge. For a grid cell use the number `r * cols + c`.

**Practice:**

- [Satisfiability of Equality Equations](../08-graphs/07-union-find.md#p1-satisfiability-of-equality-equations-leetcode-990-medium) (LeetCode 990, Medium)
- [Number of Operations to Make Network Connected](../08-graphs/07-union-find.md#p2-number-of-operations-to-make-network-connected-leetcode-1319-medium) (LeetCode 1319, Medium)
- [Redundant Connection](../08-graphs/05-cycle-detection-and-bipartite.md#p3-redundant-connection-leetcode-684-medium) (LeetCode 684, Medium)

## 7. Topological sort

**Use it when:** some tasks must come before others. A **topological order** lists the nodes so that every edge points forward. It exists exactly when the directed graph has no cycle.

**Kahn's algorithm** again and again takes a node that waits for nothing: its **in-degree** (number of incoming edges that are left) is 0. Then it removes the edges that leave this node.

Chapter: [Topological sort](../08-graphs/06-topological-sort.md).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// after[u] lists the nodes that must come after u.
// The result is shorter than the number of nodes exactly when there is a cycle.
vector<int> topologicalOrder(const vector<vector<int>>& after) {
    int n = after.size();
    vector<int> inDegree(n, 0), order;
    for (int u = 0; u < n; u++)
        for (int v : after[u]) inDegree[v]++;
    for (int u = 0; u < n; u++)
        if (inDegree[u] == 0) order.push_back(u);
    for (int head = 0; head < (int)order.size(); head++)  // the output is also the queue
        for (int v : after[order[head]])
            if (--inDegree[v] == 0) order.push_back(v);   // its last prerequisite is done
    return order;
}

int main() {
    vector<vector<int>> dressing = {{1}, {2, 5}, {}, {2}, {5}, {}};
    assert((topologicalOrder(dressing) == vector<int>{0, 3, 4, 1, 2, 5}));
    assert(topologicalOrder({}).empty());
    assert((topologicalOrder({{1}, {0}}).empty()));
    // 1 and 2 form a cycle. Only 0 and 3 come out.
    assert((topologicalOrder({{1}, {2}, {1}, {}}) == vector<int>{0, 3}));
    cout << "All tests passed\n";
}
```

**Cost:** O(V + E) time and O(V) extra space.

**Watch out:** write down what an edge means before you build the graph. In LeetCode 207, the pair `[a, b]` means "take `b` before `a`", so the edge is `b -> a`. For the lexicographically smallest order (the smallest free node always goes next), use a min-heap as the queue, and append each popped node to `order`. For the longest path in a graph with no cycle, process the nodes in this order ([DP on a DAG](../08-graphs/06-topological-sort.md#7-dp-on-a-dag), where DAG means directed acyclic graph).

**Practice:**

- [Course Schedule](../08-graphs/06-topological-sort.md#p1-course-schedule-leetcode-207-medium) (LeetCode 207, Medium)
- [Course Schedule II](../08-graphs/06-topological-sort.md#p2-course-schedule-ii-leetcode-210-medium) (LeetCode 210, Medium)

## 8. Trie

**Use it when:** you store many words and ask about **prefixes** (the starts of words). A **trie** is a tree where each edge is one letter, so words with the same start share a path.

If you only ask "is this exact word stored?", a hash set is simpler.

Chapter: [Trie](../07-trees/13-trie.md), which also has delete, wildcards and the trie of bits for maximum XOR.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Trie {                                         // letters 'a' to 'z' only
    struct Node {
        array<int, 26> next{};                       // child index, 0 means no child
        int pass = 0, ends = 0;                      // words through here, words ending here
    };
    vector<Node> nodes = vector<Node>(1);            // node 0 is the root

    int walk(const string& s) const {                // node that spells s, or -1
        int node = 0;
        for (char c : s) {
            node = nodes[node].next[c - 'a'];
            if (node == 0) return -1;
        }
        return node;
    }

public:
    void insert(const string& word) {
        int node = 0;
        nodes[0].pass++;
        for (char c : word) {
            if (nodes[node].next[c - 'a'] == 0) {
                nodes[node].next[c - 'a'] = nodes.size();
                nodes.emplace_back();                // may move the nodes: keep indexes only
            }
            node = nodes[node].next[c - 'a'];
            nodes[node].pass++;
        }
        nodes[node].ends++;
    }
    bool search(const string& word) const {
        int node = walk(word);
        return node != -1 && nodes[node].ends > 0;   // a mere prefix is not a word
    }
    int countStartingWith(const string& prefix) const {
        int node = walk(prefix);
        return node == -1 ? 0 : nodes[node].pass;
    }
    bool startsWith(const string& prefix) const { return countStartingWith(prefix) > 0; }
};

int main() {
    Trie trie;
    assert(!trie.startsWith("") && !trie.search("a"));
    trie.insert("apple");
    assert(trie.search("apple") && !trie.search("app") && trie.startsWith("app"));
    trie.insert("app");
    trie.insert("app");                              // a second copy
    assert(trie.search("app") && trie.countStartingWith("app") == 3);
    assert(trie.countStartingWith("apples") == 0);

    mt19937 rng(3);
    Trie random;
    vector<string> model;
    auto word = [&]() {
        string w(1 + rng() % 4, 'a');
        for (char& c : w) c += rng() % 3;
        return w;
    };
    for (int step = 0; step < 600; step++) {
        string added = word(), asked = word();
        random.insert(added);
        model.push_back(added);
        int starting = 0;
        for (const string& s : model) starting += s.compare(0, asked.size(), asked) == 0;
        assert(random.countStartingWith(asked) == starting);
        assert(random.search(asked) == (find(model.begin(), model.end(), asked) != model.end()));
    }
    cout << "All tests passed\n";
}
```

**Cost:** `insert` and each question take O(L) time for a string of length L (for `insert` this is amortized, because the vector grows). The space is O(26 N) for N nodes, and N is at most the total length of all words plus 1.

**Practice:**

- [Implement Trie (Prefix Tree)](../07-trees/13-trie.md#p1-implement-trie-prefix-tree-leetcode-208-medium) (LeetCode 208, Medium)
- [Design Add and Search Words Data Structure](../07-trees/13-trie.md#p5-design-add-and-search-words-data-structure-leetcode-211-medium) (LeetCode 211, Medium)

## 9. Segment tree

**Use it when:** values change, and you ask for the sum, minimum, maximum or another summary of a **range**. This short **bottom-up** form (no recursion) changes one position at a time.

- The leaves are at indexes `n` to `2n - 1`. Node `i` combines nodes `2i` and `2i + 1`.
- To change the question, edit `identity` and `combine`. The **identity** is the value that changes nothing: 0 for a sum, `LLONG_MAX` for a minimum, `LLONG_MIN` for a maximum.
- `combine` must be **associative**: how you group the parts does not change the result.
- No updates at all? Use [prefix sums](../05-core-patterns/06-prefix-sums.md) for sums, or a [sparse table](../12-advanced-data-structures/04-sparse-table-and-rmq.md) for minimums.
- Updates on a whole range? Use [lazy propagation](../12-advanced-data-structures/02-segment-tree-lazy-propagation.md).

Chapter: [Segment tree](../12-advanced-data-structures/01-segment-tree.md).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class SegmentTree {
    static constexpr long long identity = 0;                              // for min: LLONG_MAX
    static long long combine(long long a, long long b) { return a + b; }  // for min: min(a, b)
    int n;
    vector<long long> tree;

public:
    explicit SegmentTree(const vector<int>& a) : n(a.size()), tree(2 * a.size(), identity) {
        for (int i = 0; i < n; i++) tree[n + i] = a[i];
        for (int i = n - 1; i >= 1; i--) tree[i] = combine(tree[2 * i], tree[2 * i + 1]);
    }
    void set(int index, long long value) {           // needs 0 <= index < n
        int i = index + n;
        tree[i] = value;
        for (i /= 2; i >= 1; i /= 2) tree[i] = combine(tree[2 * i], tree[2 * i + 1]);
    }
    long long query(int left, int right) const {     // both included, 0 <= left <= right < n
        long long leftPart = identity, rightPart = identity;  // keeps the left to right order
        for (int l = left + n, r = right + n + 1; l < r; l /= 2, r /= 2) {
            if (l & 1) leftPart = combine(leftPart, tree[l++]);
            if (r & 1) rightPart = combine(tree[--r], rightPart);
        }
        return combine(leftPart, rightPart);
    }
};

int main() {
    SegmentTree t({5, 2, 8, 6, 3});
    assert(t.query(1, 3) == 16);
    t.set(2, 1);
    assert(t.query(1, 3) == 9 && t.query(0, 4) == 17);
    SegmentTree one({-4});
    assert(one.query(0, 0) == -4);
    assert(SegmentTree({2000000000, 2000000000}).query(0, 1) == 4000000000LL);

    mt19937 rng(1);
    for (int round = 0; round < 300; round++) {
        int n = 1 + rng() % 13;                      // includes sizes that are not powers of 2
        vector<int> a(n, 3);
        SegmentTree seg(a);
        for (int step = 0; step < 40; step++) {
            int i = rng() % n, j = rng() % n;
            a[i] = (int)(rng() % 21) - 10;
            seg.set(i, a[i]);
            int l = min(i, j), r = max(i, j);
            assert(seg.query(l, r) == accumulate(a.begin() + l, a.begin() + r + 1, 0LL));
        }
    }
    cout << "All tests passed\n";
}
```

**Cost:** O(n) to build, O(log n) for each update and query, O(n) space.

**Watch out:** in `query`, `r` starts one **past** the leaf of `right`. For "first position with a value at least x", the [recursive tree](../12-advanced-data-structures/01-segment-tree.md#7-descending-find-the-first-position) is easier.

**Practice:**

- [Range Sum Query - Mutable](../12-advanced-data-structures/01-segment-tree.md#p1-range-sum-query---mutable-leetcode-307-medium) (LeetCode 307, Medium)

## 10. Fenwick tree

**Use it when:** you **add** to single positions and ask for prefix sums or counts. A **Fenwick tree** (binary indexed tree) is shorter than a segment tree. It does not handle a general range minimum.

- Positions start at **1**. `i & -i` is the value of the lowest 1 bit of `i`.
- To count values, use the value as the position. Replace large or negative values by their **rank** (place in the sorted list of distinct values). This is **coordinate compression**.

Chapter: [Fenwick tree](../12-advanced-data-structures/03-fenwick-tree.md), which also has the O(n) build, range updates and 2D.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Fenwick {
    int n;
    vector<long long> tree;                          // tree[0] is not used

public:
    explicit Fenwick(int size) : n(size), tree(size + 1, 0) {}
    void add(int i, long long delta) {               // needs i >= 1, because i = 0 never ends
        for (; i <= n; i += i & -i) tree[i] += delta;
    }
    long long prefixSum(int i) const {               // positions 1 .. i, and 0 gives 0
        long long sum = 0;
        for (; i > 0; i -= i & -i) sum += tree[i];
        return sum;
    }
    long long rangeSum(int l, int r) const { return prefixSum(r) - prefixSum(l - 1); }
    // First position whose prefix sum reaches k. No value is negative, 1 <= k <= total.
    int findKth(long long k) const {
        int pos = 0, step = 1;
        while (step * 2 <= n) step *= 2;
        for (; step > 0; step /= 2) {
            if (pos + step <= n && tree[pos + step] < k) {
                pos += step;
                k -= tree[pos];
            }
        }
        return pos + 1;
    }
};

// For each element, how many smaller elements stand to its right.
vector<int> countSmallerToRight(const vector<int>& a) {
    vector<int> sorted = a;
    sort(sorted.begin(), sorted.end());
    sorted.erase(unique(sorted.begin(), sorted.end()), sorted.end());
    Fenwick seen(sorted.size());
    vector<int> result(a.size());
    for (int i = (int)a.size() - 1; i >= 0; i--) {   // right to left: ask first, then insert
        int rank = lower_bound(sorted.begin(), sorted.end(), a[i]) - sorted.begin() + 1;
        result[i] = seen.prefixSum(rank - 1);
        seen.add(rank, 1);
    }
    return result;
}

int main() {
    Fenwick f(8);
    vector<int> values = {3, 2, 5, 1, 4, 6, 2, 7};
    for (int i = 0; i < 8; i++) f.add(i + 1, values[i]);
    assert(f.prefixSum(7) == 23 && f.rangeSum(3, 6) == 16);
    f.add(3, 4);                                     // add takes a change, not a new value
    assert(f.prefixSum(7) == 27 && f.rangeSum(3, 6) == 20);
    assert(f.findKth(3) == 1 && f.findKth(4) == 2 && f.findKth(6) == 3 && f.findKth(34) == 8);

    assert((countSmallerToRight({5, 2, 6, 1}) == vector<int>{2, 1, 1, 0}));
    assert((countSmallerToRight({-1, -1}) == vector<int>{0, 0}));  // equal is not smaller
    assert(countSmallerToRight({}).empty());

    mt19937 rng(5);
    for (int round = 0; round < 300; round++) {
        int n = 1 + rng() % 20;
        Fenwick tree(n);
        vector<long long> model(n, 0);
        for (int step = 0; step < 40; step++) {
            int i = rng() % n, delta = rng() % 5;    // never negative, for findKth
            tree.add(i + 1, delta);
            model[i] += delta;
            int r = rng() % (n + 1);
            assert(tree.prefixSum(r) == accumulate(model.begin(), model.begin() + r, 0LL));
            long long total = accumulate(model.begin(), model.end(), 0LL);
            if (total == 0) continue;
            long long k = 1 + rng() % total, running = 0;
            int expected = 0;
            while (running < k) running += model[expected++];
            assert(tree.findKth(k) == expected);
        }
    }
    cout << "All tests passed\n";
}
```

**Cost:** O(log n) for each call and O(n) space. Filling it with n calls of `add` costs O(n log n).

**Practice:**

- [Create Sorted Array through Instructions](../12-advanced-data-structures/03-fenwick-tree.md#p4-create-sorted-array-through-instructions-leetcode-1649-hard) (LeetCode 1649, Hard)

The `countSmallerToRight` problem is [LeetCode 315](../04-sorting-searching/02-merge-sort.md#p5-count-of-smaller-numbers-after-self-leetcode-315-hard), solved there with merge sort.

## 11. KMP string matching

**Use it when:** you search for a pattern in a text in O(n + m) time, or you study how a string repeats itself.

A **border** is a prefix that is also a suffix and is shorter than the string. `pi[i]` is the length of the longest border of `pattern[0..i]`. After a mismatch, KMP falls back to the next shorter border. It never moves back in the text.

- Smallest **period** (shift after which the string agrees with itself): `p = n - pi[n-1]`, for `n >= 1`.
- The string is one block repeated two or more times exactly when `p < n` and `n % p == 0`.

Chapter: [KMP](../10-string-algorithms/02-kmp.md). For related tools see [Z-algorithm](../10-string-algorithms/03-z-algorithm.md) and [rolling hash](../10-string-algorithms/04-rabin-karp-and-rolling-hash.md).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<int> prefixFunction(const string& p) {
    vector<int> pi(p.size(), 0);
    for (int i = 1; i < (int)p.size(); i++) {
        int k = pi[i - 1];
        while (k > 0 && p[i] != p[k]) k = pi[k - 1];  // next shorter border, never k - 1
        if (p[i] == p[k]) k++;
        pi[i] = k;
    }
    return pi;
}

// Start indexes of all matches. The pattern must not be empty.
vector<int> findAll(const string& text, const string& pattern) {
    vector<int> pi = prefixFunction(pattern), starts;
    int m = pattern.size(), matched = 0;
    for (int i = 0; i < (int)text.size(); i++) {
        while (matched > 0 && pattern[matched] != text[i]) matched = pi[matched - 1];
        if (pattern[matched] == text[i]) matched++;
        if (matched == m) {
            starts.push_back(i - m + 1);
            matched = pi[m - 1];                     // matches may overlap
        }
    }
    return starts;
}

bool isRepeatedBlock(const string& s) {              // needs a non-empty string
    int n = s.size();
    int period = n - prefixFunction(s)[n - 1];
    return period < n && n % period == 0;
}

int main() {
    assert((prefixFunction("aabaaab") == vector<int>{0, 1, 0, 1, 2, 2, 3}));
    assert((findAll("abacabab", "abab") == vector<int>{4}));
    assert((findAll("aaaa", "aa") == vector<int>{0, 1, 2}));
    assert(findAll("ab", "abc").empty() && findAll("", "a").empty());
    assert(isRepeatedBlock("abcabc") && !isRepeatedBlock("abcabcab"));
    assert(!isRepeatedBlock("a") && !isRepeatedBlock("aba"));
    cout << "All tests passed\n";
}
```

**Cost:** O(n + m) time for a text of length n and a pattern of length m, and O(m) extra space, not counting the list of matches. The `while` loop is cheap in total, because `matched` rises at most once for each text character and every fallback lowers it.

**Practice:**

- [Find the Index of the First Occurrence in a String](../10-string-algorithms/02-kmp.md#p1-find-the-index-of-the-first-occurrence-in-a-string-leetcode-28-easy) (LeetCode 28, Easy)
- [Repeated Substring Pattern](../10-string-algorithms/02-kmp.md#p3-repeated-substring-pattern-leetcode-459-easy) (LeetCode 459, Easy)

## 12. DP skeletons

**Use it when:** the problem asks for a best value, a number of ways or yes or no, and the same smaller question comes back many times. **DP** (dynamic programming) solves each smaller question once and saves the answer.

Write these five things before any code:

| Step | Question |
|---|---|
| State | What does `dp[...]` mean, as a full sentence? |
| Transition | Which smaller states build it? |
| Base case | Which states do you know at once? |
| Order | Is every state filled before it is read? |
| Answer | Which state, or which maximum, do you return? |

**Memoization** is recursion that saves answers. **Tabulation** fills a table with loops. Start with [DP from zero](../09-dynamic-programming/01-dp-from-zero.md).

| The state is about | Skeleton | Chapter |
|---|---|---|
| a line of items: a prefix, or a piece that ends at `i` | take or skip, Kadane | [1D DP](../09-dynamic-programming/02-one-dimensional-dp.md), [Kadane](../05-core-patterns/08-kadane-and-subarray-dp.md) |
| a grid cell, moves right and down | grid | [Grid DP](../09-dynamic-programming/03-grid-dp.md) |
| items and a capacity, each item once | capacity loop goes **down** | [0/1 knapsack](../09-dynamic-programming/04-zero-one-knapsack.md) |
| a total, unlimited copies | capacity loop goes **up** | [Unbounded knapsack](../09-dynamic-programming/05-unbounded-knapsack.md) |
| increasing subsequence | smallest tails | [LIS](../09-dynamic-programming/06-longest-increasing-subsequence.md) |
| prefixes of two strings | 2D table | [LCS and edit distance](../09-dynamic-programming/07-lcs-and-edit-distance.md) |
| a piece `[l, r]` | fill by length | [Interval DP](../09-dynamic-programming/09-interval-dp.md) |
| a position and a mode | one variable for each mode | [State machine DP](../09-dynamic-programming/10-state-machine-dp.md) |
| a set of at most about 20 items | the set is a **mask** (bit `i` is item `i`) | [Bitmask DP](../09-dynamic-programming/12-bitmask-dp.md) |

For other shapes see [palindrome DP](../09-dynamic-programming/08-palindrome-dp.md), [tree DP](../09-dynamic-programming/11-tree-dp.md) (the `diameter` function in [DFS](#4-dfs) is the idea) and [digit DP](../09-dynamic-programming/13-digit-dp.md).

### Lines, grids and knapsacks

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Memoization. Ways to climb n steps, 1 or 2 at a time. memo has n + 1 entries of -1.
long long climbWays(int n, vector<long long>& memo) {  // 0 <= n <= 90
    if (n <= 1) return 1;
    if (memo[n] != -1) return memo[n];
    return memo[n] = climbWays(n - 1, memo) + climbWays(n - 2, memo);
}

// Take or skip: best sum when no two neighbors are both taken.
long long bestNoNeighbors(const vector<int>& value) {
    long long twoBack = 0, oneBack = 0;
    for (int x : value) {
        long long current = max(oneBack, twoBack + x);
        twoBack = oneBack;
        oneBack = current;
    }
    return oneBack;
}

long long maxSubarray(const vector<int>& a) {        // Kadane. a is not empty.
    long long endingHere = a[0], best = a[0];
    for (int i = 1; i < (int)a.size(); i++) {
        endingHere = max<long long>(a[i], endingHere + a[i]);  // start again, or extend
        best = max(best, endingHere);
    }
    return best;
}

// Cheapest path, moving right or down. The grid is not empty. One row of memory.
long long minPathSum(const vector<vector<int>>& grid) {
    vector<long long> row(grid[0].size(), LLONG_MAX);
    row[0] = 0;
    for (const auto& line : grid) {
        for (int c = 0; c < (int)row.size(); c++) {
            long long before = row[c];               // the cell above
            if (c > 0) before = min(before, row[c - 1]);  // the cell to the left
            row[c] = before + line[c];
        }
    }
    return row.back();
}

// 0/1 knapsack. Weights and capacity are >= 0.
long long knapsack(const vector<int>& weight, const vector<int>& value, int capacity) {
    vector<long long> dp(capacity + 1, 0);           // best value with weight at most c
    for (int i = 0; i < (int)weight.size(); i++)
        for (int c = capacity; c >= weight[i]; c--)  // down: each item at most once
            dp[c] = max(dp[c], dp[c - weight[i]] + value[i]);
    return dp[capacity];
}

int fewestCoins(const vector<int>& coins, int amount) {  // coins > 0, unlimited copies
    vector<int> dp(amount + 1, INT_MAX);
    dp[0] = 0;
    for (int coin : coins)
        for (int total = coin; total <= amount; total++)  // up: the coin may repeat
            if (dp[total - coin] != INT_MAX) dp[total] = min(dp[total], dp[total - coin] + 1);
    return dp[amount] == INT_MAX ? -1 : dp[amount];
}

const long long MOD = 1000000007;                    // counts grow fast
// Both counting functions need coins > 0, all different, and amount >= 0.

long long countCombinations(const vector<int>& coins, int amount) {  // 1+2 equals 2+1
    vector<long long> ways(amount + 1, 0);
    ways[0] = 1;
    for (int coin : coins)                           // items outside
        for (int total = coin; total <= amount; total++)
            ways[total] = (ways[total] + ways[total - coin]) % MOD;
    return ways[amount];
}

long long countSequences(const vector<int>& coins, int amount) {  // 1+2 differs from 2+1
    vector<long long> ways(amount + 1, 0);
    ways[0] = 1;
    for (int total = 1; total <= amount; total++)    // total outside
        for (int coin : coins)
            if (coin <= total) ways[total] = (ways[total] + ways[total - coin]) % MOD;
    return ways[amount];
}

int main() {
    vector<long long> memo(91, -1);
    assert(climbWays(0, memo) == 1 && climbWays(3, memo) == 3 && climbWays(5, memo) == 8);
    assert(climbWays(80, memo) == 37889062373143906LL);

    assert(bestNoNeighbors({2, 7, 9, 3, 1}) == 12);  // 2 + 9 + 1
    assert(bestNoNeighbors({}) == 0);
    assert(maxSubarray({-2, 1, -3, 4, -1, 2, 1, -5, 4}) == 6);
    assert(maxSubarray({-3, -1, -2}) == -1);         // all negative

    assert(minPathSum({{1, 3, 1}, {1, 5, 1}, {4, 2, 1}}) == 7);
    assert(minPathSum({{5}}) == 5);

    assert(knapsack({1, 3, 4, 5}, {1, 4, 5, 7}, 7) == 9);  // weights 3 and 4
    assert(knapsack({2}, {3}, 10) == 3 && knapsack({2}, {3}, 0) == 0);

    assert(fewestCoins({1, 3, 4}, 6) == 2);          // 3 + 3; greedy by largest coin gives 3
    assert(fewestCoins({2}, 3) == -1 && fewestCoins({2}, 0) == 0);
    assert(countCombinations({1, 2, 5}, 5) == 4);
    assert(countSequences({1, 2, 3}, 4) == 7);
    assert(countCombinations({2}, 3) == 0 && countSequences({2}, 0) == 1);
    cout << "All tests passed\n";
}
```

**Cost:** the line problems are O(n) time. `climbWays` and `bestNoNeighbors` are the shortest examples of the two styles: a memo table with O(n) space, and two variables with O(1) space. The grid is O(rows * cols) time and O(cols) space. Each knapsack is O(items * capacity) time and O(capacity) space.

### Sequences, strings, intervals, sets and modes

A **subsequence** keeps the order but may skip items.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Longest strictly increasing subsequence. tails[k] = smallest end of one with length k + 1.
int lisLength(const vector<int>& a) {
    vector<int> tails;
    for (int x : a) {
        auto it = lower_bound(tails.begin(), tails.end(), x);  // upper_bound: equals allowed
        if (it == tails.end()) tails.push_back(x);
        else *it = x;
    }
    return tails.size();
}

int lcsLength(const string& a, const string& b) {    // longest common subsequence
    int n = a.size(), m = b.size();
    vector<vector<int>> dp(n + 1, vector<int>(m + 1, 0));  // first i and first j letters
    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= m; j++)
            dp[i][j] = a[i - 1] == b[j - 1] ? dp[i - 1][j - 1] + 1
                                            : max(dp[i - 1][j], dp[i][j - 1]);
    return dp[n][m];
}

int editDistance(const string& a, const string& b) {  // insert, delete or replace
    int n = a.size(), m = b.size();
    vector<vector<int>> dp(n + 1, vector<int>(m + 1, 0));
    for (int i = 0; i <= n; i++) dp[i][0] = i;       // delete everything
    for (int j = 0; j <= m; j++) dp[0][j] = j;       // insert everything
    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= m; j++)
            dp[i][j] = a[i - 1] == b[j - 1]
                           ? dp[i - 1][j - 1]
                           : 1 + min({dp[i - 1][j - 1], dp[i - 1][j], dp[i][j - 1]});
    return dp[n][m];
}

// Interval DP. Merge two neighbor piles until one is left. A merge costs the new pile size.
long long mergeCost(const vector<int>& pile) {
    int n = pile.size();
    if (n == 0) return 0;
    vector<long long> prefix(n + 1, 0);
    for (int i = 0; i < n; i++) prefix[i + 1] = prefix[i] + pile[i];
    vector<vector<long long>> dp(n, vector<long long>(n, 0));
    for (int length = 2; length <= n; length++) {    // shorter pieces first
        for (int l = 0; l + length <= n; l++) {
            int r = l + length - 1;
            long long best = LLONG_MAX;
            for (int k = l; k < r; k++) best = min(best, dp[l][k] + dp[k + 1][r]);
            dp[l][r] = best + prefix[r + 1] - prefix[l];
        }
    }
    return dp[0][n - 1];
}

// Bitmask DP. n people, n jobs, cost[person][job], one different job each. n at most about 20.
long long cheapestAssignment(const vector<vector<int>>& cost) {
    int n = cost.size();
    vector<long long> dp(1 << n, LLONG_MAX);         // mask = jobs already given
    dp[0] = 0;
    for (int mask = 0; mask < (1 << n); mask++) {
        int person = __builtin_popcount(mask);       // the next person without a job
        for (int job = 0; job < n; job++) {
            if (mask & (1 << job)) continue;
            int next = mask | (1 << job);
            dp[next] = min(dp[next], dp[mask] + cost[person][job]);
        }
    }
    return dp.back();
}

// State machine. Buy and sell one share many times, paying the fee once per sale.
// Prices and the fee are >= 0.
long long bestProfit(const vector<int>& prices, int fee) {
    long long cash = 0, holding = LLONG_MIN / 4;     // holding is impossible at the start
    for (int price : prices) {
        long long newCash = max(cash, holding + price - fee);  // rest, or sell
        holding = max(holding, cash - price);                  // rest, or buy
        cash = newCash;
    }
    return cash;
}

int main() {
    assert(lisLength({10, 9, 2, 5, 3, 7, 101, 18}) == 4);
    assert(lisLength({7, 7, 7}) == 1 && lisLength({}) == 0);
    assert(lcsLength("abcde", "ace") == 3);
    assert(lcsLength("abc", "def") == 0 && lcsLength("", "a") == 0);
    assert(editDistance("horse", "ros") == 3);
    assert(editDistance("", "abc") == 3 && editDistance("intention", "execution") == 5);

    assert(mergeCost({4, 1, 1, 4}) == 18);           // 2, then 6, then 10
    assert(mergeCost({1, 2, 3}) == 9);
    assert(mergeCost({7}) == 0 && mergeCost({}) == 0);

    assert(cheapestAssignment({{9, 2, 7}, {6, 4, 3}, {5, 8, 1}}) == 9);  // 2 + 6 + 1
    assert(cheapestAssignment({{5}}) == 5 && cheapestAssignment({}) == 0);

    assert(bestProfit({1, 3, 2, 8, 4, 9}, 2) == 8);
    assert(bestProfit({5, 4, 3}, 0) == 0 && bestProfit({}, 1) == 0);
    cout << "All tests passed\n";
}
```

| Function | Time | Space |
|---|---|---|
| `lisLength` | O(n log n) | O(n) |
| `lcsLength`, `editDistance` | O(n * m) | O(n * m), or one row if you need only the number |
| `mergeCost` | O(n^3) | O(n^2) |
| `cheapestAssignment` | O(n * 2^n) | O(2^n) |
| `bestProfit` | O(n) | O(1) |

**Watch out:** never add to `LLONG_MAX` or `INT_MAX` as an "impossible" value. Check for it first, or use a smaller marker that cannot overflow, such as `LLONG_MIN / 4` in `bestProfit`. In knapsack, the loop direction decides whether an item may repeat.

**Practice:**

- [House Robber](../09-dynamic-programming/02-one-dimensional-dp.md#p4-house-robber-leetcode-198-medium) (LeetCode 198, Medium)
- [Partition Equal Subset Sum](../09-dynamic-programming/04-zero-one-knapsack.md#p4-partition-equal-subset-sum-leetcode-416-medium) (LeetCode 416, Medium)
- [Coin Change](../09-dynamic-programming/05-unbounded-knapsack.md#p3-coin-change-leetcode-322-medium) (LeetCode 322, Medium)
- [Longest Increasing Subsequence](../09-dynamic-programming/06-longest-increasing-subsequence.md#p1-longest-increasing-subsequence-leetcode-300-medium) (LeetCode 300, Medium)
- [Edit Distance](../09-dynamic-programming/07-lcs-and-edit-distance.md#p7-edit-distance-leetcode-72-medium) (LeetCode 72, Medium)
- [Burst Balloons](../09-dynamic-programming/09-interval-dp.md#p7-burst-balloons-leetcode-312-hard) (LeetCode 312, Hard)
- [Best Time to Buy and Sell Stock with Transaction Fee](../09-dynamic-programming/10-state-machine-dp.md#p1-best-time-to-buy-and-sell-stock-with-transaction-fee-leetcode-714-medium) (LeetCode 714, Medium)

## 13. Fast power

**Use it when:** an exponent is huge, or you must divide under a prime modulus. Square the base again and again, and multiply in the squares that match the 1 bits of the exponent.

The **modular inverse** of `a` is the number `x` with `a * x = 1 (mod p)`. When `p` is prime and does not divide `a`, it is `a^(p - 2) mod p`. For other moduli see [Modular arithmetic](../11-math-geometry-games/03-modular-arithmetic.md). The same loop works for matrices: [Matrix exponentiation](../11-math-geometry-games/05-matrix-exponentiation.md).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// base^exponent modulo mod. exponent >= 0 and 1 <= mod <= 3 * 10^9, so products fit.
long long powMod(long long base, long long exponent, long long mod) {
    long long result = 1 % mod;                      // gives 0 when mod is 1
    base %= mod;
    if (base < 0) base += mod;                       // C++ % can be negative
    while (exponent > 0) {
        if (exponent & 1) result = result * base % mod;
        base = base * base % mod;
        exponent >>= 1;
    }
    return result;
}

long long inverseModPrime(long long a, long long p) {  // p prime, p does not divide a
    return powMod(a, p - 2, p);
}

double power(double x, int n) {                      // x is not 0 when n is negative
    long long exponent = n;                          // -INT_MIN does not fit in int
    if (exponent < 0) {
        x = 1 / x;
        exponent = -exponent;
    }
    double result = 1;
    for (; exponent > 0; exponent >>= 1) {
        if (exponent & 1) result *= x;
        x *= x;
    }
    return result;
}

int main() {
    const long long mod = 1000000007;
    assert(powMod(3, 13, mod) == 1594323);
    assert(powMod(5, 0, mod) == 1 && powMod(5, 3, 1) == 0);
    assert(powMod(-2, 3, 7) == 6);                   // -8 and 6 differ by 14
    assert(powMod(2, mod - 1, mod) == 1);            // Fermat's little theorem
    assert(inverseModPrime(3, 7) == 5);              // 3 * 5 = 15, which is 1 modulo 7
    assert(inverseModPrime(2, mod) == 500000004);

    assert(power(2, 10) == 1024 && power(2, -2) == 0.25);
    assert(power(1, INT_MIN) == 1);
    cout << "All tests passed\n";
}
```

**Cost:** O(log exponent) multiplications and O(1) space.

**Watch out:** do not use `pow` from `<cmath>` for remainders, because it returns a `double`. Do not reduce the exponent with the same modulus as the base.

**Practice:**

- [Pow(x, n)](../06-recursion-backtracking-greedy/01-recursion-from-zero.md#p8-powx-n-leetcode-50-medium) (LeetCode 50, Medium)
- [Count Good Numbers](../11-math-geometry-games/03-modular-arithmetic.md#p2-count-good-numbers-leetcode-1922-medium) (LeetCode 1922, Medium)

## 14. Sieve

**Use it when:** you need all primes up to n, or you factorize many numbers up to n. A **prime** is an integer above 1 whose only positive divisors are 1 and itself. For one large number, [trial division](../11-math-geometry-games/02-primes-and-sieve.md#2-trial-division-one-number) is enough.

The **smallest prime factor** table (`spf`) stores, for each number, the smallest prime that divides it.

Chapter: [Primes and the sieve](../11-math-geometry-games/02-primes-and-sieve.md).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<int> primesUpTo(int n) {                      // all primes <= n
    vector<int> primes;
    if (n < 2) return primes;
    vector<char> composite(n + 1, 0);
    for (int p = 2; p <= n; p++) {
        if (composite[p]) continue;
        primes.push_back(p);
        if (p > n / p) continue;                     // p * p is past n, and might overflow
        for (int multiple = p * p; multiple <= n; multiple += p) composite[multiple] = 1;
    }
    return primes;
}

vector<int> smallestPrimeFactors(int n) {            // n >= 1
    vector<int> spf(n + 1, 0);
    for (int p = 2; p <= n; p++) {
        if (spf[p] != 0) continue;                   // p is not prime
        for (int multiple = p; multiple <= n; multiple += p)
            if (spf[multiple] == 0) spf[multiple] = p;  // the first prime to arrive is smallest
    }
    return spf;
}

vector<int> factorize(int x, const vector<int>& spf) {  // 1 <= x < spf.size()
    vector<int> factors;
    for (; x > 1; x /= spf[x]) factors.push_back(spf[x]);
    return factors;
}

int main() {
    assert((primesUpTo(30) == vector<int>{2, 3, 5, 7, 11, 13, 17, 19, 23, 29}));
    assert(primesUpTo(1).empty() && primesUpTo(0).empty());
    assert((primesUpTo(2) == vector<int>{2}));
    assert(primesUpTo(49).back() == 47);             // 49 = 7 * 7 must be crossed out
    assert(primesUpTo(100000).size() == 9592);

    vector<int> spf = smallestPrimeFactors(1000);
    assert((factorize(360, spf) == vector<int>{2, 2, 2, 3, 3, 5}));
    assert((factorize(97, spf) == vector<int>{97}));
    assert(factorize(1, spf).empty());
    for (int x = 2; x <= 1000; x++) {                // compare with the definition
        int smallest = 2;
        while (x % smallest != 0) smallest++;
        assert(spf[x] == smallest);
    }
    cout << "All tests passed\n";
}
```

**Cost:** both tables take O(n log log n) time and O(n) space. One `factorize` call is O(log x), because each step at least halves `x`.

**Watch out:** 0 and 1 are not prime. [LeetCode 204](../11-math-geometry-games/02-primes-and-sieve.md#p1-count-primes-leetcode-204-medium) counts primes **strictly less than** n, so call `primesUpTo(n - 1)`.

**Practice:**

- [Count Primes](../11-math-geometry-games/02-primes-and-sieve.md#p1-count-primes-leetcode-204-medium) (LeetCode 204, Medium)
- [Closest Prime Numbers in Range](../11-math-geometry-games/02-primes-and-sieve.md#p4-closest-prime-numbers-in-range-leetcode-2523-medium) (LeetCode 2523, Medium)

For gcd, C++17 has `std::gcd` ([Number basics](../11-math-geometry-games/01-number-basics.md)).

## Templates that live in their own chapters

These are also common. Learn them from the chapter, which explains the idea and the traps.

| The clue | Chapter |
|---|---|
| pair or triple in sorted data | [Two pointers: opposite ends](../05-core-patterns/01-two-pointers-opposite-ends.md) |
| filter or compact an array in place | [Two pointers: same direction](../05-core-patterns/02-two-pointers-same-direction.md) |
| cycle or middle of a linked list | [Fast and slow pointers](../05-core-patterns/03-fast-and-slow-pointers.md) |
| reverse part of a linked list | [In-place linked list reversal](../05-core-patterns/11-in-place-linked-list-reversal.md) |
| range sums, subarray sum equals k | [Prefix sums](../05-core-patterns/06-prefix-sums.md) |
| overlapping intervals | [Merge intervals](../05-core-patterns/09-merge-intervals.md) |
| next greater or smaller element | [Monotonic stack](../05-core-patterns/12-monotonic-stack.md) |
| maximum of every window | [Monotonic queue](../05-core-patterns/13-monotonic-queue.md) |
| k largest, k most frequent | [Top K with heaps](../05-core-patterns/14-top-k-and-heaps.md) |
| median of a stream | [Two heaps](../05-core-patterns/15-two-heaps.md) |
| all subsets, orders or arrangements | [Subsets](../06-recursion-backtracking-greedy/02-backtracking-subsets.md), [permutations and combinations](../06-recursion-backtracking-greedy/03-backtracking-permutations-combinations.md) |
| negative edge weights | [Bellman-Ford](../08-graphs/09-bellman-ford-and-spfa.md) |
| cheapest paths between all pairs | [Floyd-Warshall](../08-graphs/10-floyd-warshall-and-all-pairs.md) |
| connect all nodes at the lowest cost | [Minimum spanning tree](../08-graphs/11-minimum-spanning-tree.md) |
| lowest common ancestor, many queries | [LCA and binary lifting](../12-advanced-data-structures/09-lca-and-binary-lifting.md) |
| LRU cache | [LRU and LFU cache](../13-design-problems/01-lru-and-lfu-cache.md) |

When a template compiles but gives a wrong answer, read [Common bugs and how to find them](06-common-bugs-in-cpp.md).
