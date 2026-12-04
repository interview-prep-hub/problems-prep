# Union-Find (Disjoint Set Union)

> **Level:** Intermediate · **Priority:** T1 · **Time:** 300 min · **Read first:** [BFS and DFS](02-bfs-and-dfs.md) · **Next:** [Dijkstra's algorithm](08-dijkstra.md)

Union-Find keeps items in groups, merges groups, and tells you quickly whether two items are in the same group. It is also called **Disjoint Set Union (DSU)**. "Disjoint" means that no item is in two groups.

## Quick revision

- Two operations: **find(x)** returns the **root** (the leader) of x's group. **union(a, b)** merges the groups of a and b.
- Store one array, `parent`. A root is its own parent. Each group is a tree that points upward.
- a and b are in the same group exactly when `find(a) == find(b)`.
- **union** links the **root** of one group under the **root** of the other.
- **Union by size** (or by rank): hang the smaller tree under the bigger one.
- **Path compression:** after a find, point the walked nodes straight at the root.
- With both, an operation costs O(alpha(n)) **amortized** (averaged over a long run of operations). alpha(n) is at most 4 for any size you will ever meet.
- **Count groups:** start at n. Subtract 1 only when a union really merges two groups.
- If union finds that both ends already share a root, that edge **closes a cycle** (undirected graphs only).
- Items need numbers. Grid cell: `r * cols + c`. String: a hash map to an id.
- **Weighted Union-Find** also stores each node's difference or ratio to its parent.
- **Rollback:** use union by size, no path compression, and a stack of changes.
- **Offline by sorting:** sort edges and queries by weight, and add edges as the limit grows.
- **Deletions:** Union-Find cannot split. If all deletions are known, process them **backwards** as additions.
- It does not work for direction ("can a reach b one way?") and it does not give you a path.

## How to recognize it

Ask these questions. If the first three answers are yes, Union-Find fits.

1. Are there items that form **groups**, where membership spreads through chains? (a with b, and b with c, puts all three together.)
2. Do links **only get added**? Or can you reorder the work so that they only get added?
3. Do you only need **who is together** (plus group sizes, maximums, or differences inside a group), and never the route between two items?
4. Bonus: do questions arrive **between** the links, or must you add the links in a chosen order? Then Union-Find clearly beats a new search each time.

| Words in the problem | What they tell you |
|---|---|
| "connected", "same network", "provinces", "groups" | Count or compare groups |
| "redundant edge", "which edge creates a cycle" | Stop at the union that merges nothing |
| "equal", "similar", "equivalent", "share an email" | A relation that chains: merge the pairs |
| "you may swap these pairs any number of times" | Each group of positions can be rearranged freely |
| "land is added one cell at a time, report after each" | Groups only grow |
| "is there a path using only edges below a limit", many queries | Sort edges and queries by weight |
| "earliest time when everyone is connected" | Add links in time order until one group is left |
| "after each removal, how many ..." with all removals given | Process in reverse |
| "a / b = 2.0", "x is 3 more than y", "same or different team" | Weighted Union-Find |
| "take the next free seat, slot or day" | Union-Find as a pointer that skips used places |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "shortest path", or you must print the route | [BFS](04-bfs-shortest-path-patterns.md) | The parent tree is not made of real edges, and it has no distances |
| One fixed graph, one question | [DFS or BFS](02-bfs-and-dfs.md) work as well | Nothing changes, so one walk is enough |
| Directed edges: order, dependencies, one-way reach | [Topological sort](06-topological-sort.md) or [strongly connected components](12-strongly-connected-components.md) | Union-Find forgets direction |
| Links are removed **and** you must answer before you see the future | A new search per query if the input is small, or a much heavier structure | Union-Find cannot split a group |
| "minimum total cost to connect everything" | [Minimum spanning tree](11-minimum-spanning-tree.md) | Kruskal uses Union-Find, but the main idea is the order by cost |
| "split into two sides so that each listed pair is separated" | [Bipartite check](05-cycle-detection-and-bipartite.md), or the parity version in section 6 | Never unite such a pair directly: an enemy of my enemy is not my enemy |

## 1. The idea in plain English

Think of a school. At first every child is alone. Then you hear: "Ana and Ben are friends". Friend circles merge. Later someone asks: "Are Ana and Dan in the same circle?"

Each circle picks one **leader**. Two children are in the same circle exactly when they have the same leader. To find your leader, you ask the person above you, who asks the person above them, until someone says "I am the leader".

Number the children 0 to 3. `parent[x]` is the person above x. A **root** is a node with `parent[x] == x`. The root is the leader.

```text
start          union(0,1)     union(2,3)     union(1,3)

0  1  2  3     0     2  3     0     2        0
               |              |     |       / \
               1              1     3      1   2
                                               |
                                               3

parent
[0,1,2,3]      [0,0,2,3]      [0,0,2,2]      [0,0,0,2]
```

Look at `union(1,3)`. You do not link 1 to 3. You find both roots (0 and 2) and link root 2 under root 0. The whole group moves with its root.

## 2. Two first attempts: quick-find and quick-union

**Quick-find** stores the group label of every item. `find` reads one cell, so it is O(1). But a union must relabel a whole group, so it scans all n cells. n unions cost O(n^2).

**Quick-union** stores parents, as in the drawing. A union changes only one pointer after two finds. But the tree can become a long chain. Suppose a union always links the first root under the second. Then `union(0,1)`, `union(0,2)`, `union(0,3)` build `0 -> 1 -> 2 -> 3`, and `find` is O(n). (In code, `union` is usually called `unite`, because `union` is a reserved word in C++.)

## 3. Two fixes that make it fast

### Union by size (or rank)

Keep the size of each group at its root. Hang the **smaller** tree under the **bigger** root.

Why this limits the height: a node gets one step deeper only when its tree is the smaller one (or equal). So its group at least doubles. A group can double at most log2(n) times, so no node is deeper than log2(n).

**Union by rank** stores a **rank** instead: an upper limit on the height. Hang the lower rank under the higher rank. If the ranks are equal, the new root's rank grows by 1. Both rules give O(log n). Size is often more useful, because problems ask for group sizes.

### Path compression

A find walks a path to the root. Do not waste that walk. Point every node on the path **straight at the root**.

```text
before find(3)        after find(3)

0                        0
|                      / | \
1                     1  2  3
|
2
|
3
```

### How fast

| Version | Cost of find or union |
|---|---|
| Quick-find | find O(1), union O(n) |
| Quick-union | O(n) worst case |
| Union by size or rank only | O(log n) worst case |
| Path compression only | O(log n) amortized |
| **Both** | **O(alpha(n)) amortized** |

**alpha** is the **inverse Ackermann function**. It grows so slowly that it is at most 4 for any n you could store in a real computer. So people say "almost O(1)". Do not say "O(1)": the true bound is O((n + m) * alpha(n)) in total for m operations on n items, including the setup. One single find can still take O(log n).

## 4. The full class

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class UnionFind {
public:
    vector<int> parent;
    vector<int> sizeOf;  // correct only at roots
    int count;           // number of groups

    UnionFind(int n) : parent(n), sizeOf(n, 1), count(n) {
        iota(parent.begin(), parent.end(), 0);  // everyone is their own root
    }
    int find(int x) {
        if (parent[x] != x) parent[x] = find(parent[x]);  // path compression
        return parent[x];
    }
    bool unite(int a, int b) {  // false means they were already together
        a = find(a);
        b = find(b);
        if (a == b) return false;
        if (sizeOf[a] < sizeOf[b]) swap(a, b);  // a is now the bigger root
        parent[b] = a;
        sizeOf[a] += sizeOf[b];
        count--;
        return true;
    }
    bool connected(int a, int b) { return find(a) == find(b); }
    int groupSize(int x) { return sizeOf[find(x)]; }
};

// Compare with the simplest possible model: one label for each item.
void randomTest() {
    mt19937 rng(7);
    for (int round = 0; round < 200; round++) {
        int n = 1 + rng() % 30;
        UnionFind fast(n);
        vector<int> label(n);
        iota(label.begin(), label.end(), 0);
        for (int step = 0; step < 60; step++) {
            int a = rng() % n, b = rng() % n;
            if (rng() % 2) {
                int from = label[a], to = label[b];
                assert(fast.unite(a, b) == (from != to));
                for (int& value : label)
                    if (value == from) value = to;
            }
            assert(fast.connected(a, b) == (label[a] == label[b]));
            assert(fast.groupSize(a) == std::count(label.begin(), label.end(), label[a]));
            assert(fast.count == (int)set(label.begin(), label.end()).size());
        }
        for (int x = 0; x < n; x++) {  // invariant: no node is deeper than log2(n)
            int depth = 0;
            for (int y = x; fast.parent[y] != y; y = fast.parent[y]) depth++;
            assert((1 << depth) <= n);
        }
    }
}

int main() {
    UnionFind groups(6);
    assert(groups.unite(0, 1) && groups.unite(2, 3) && groups.unite(1, 3));
    assert((groups.parent == vector<int>{0, 0, 0, 2, 4, 5}));
    assert(groups.find(3) == 0);
    assert(groups.unite(4, 5) && groups.unite(5, 0));
    assert((groups.parent == vector<int>{0, 0, 0, 0, 0, 4}));
    assert(!groups.unite(2, 5));  // already together
    assert((groups.parent == vector<int>{0, 0, 0, 0, 0, 0}));
    assert(groups.connected(1, 5) && groups.groupSize(3) == 6 && groups.count == 1);
    UnionFind single(1);
    assert(single.find(0) == 0 && !single.unite(0, 0) && single.count == 1);
    randomTest();
    cout << "All tests passed\n";
}
```

The state after each operation, for `UnionFind groups(6)`:

```text
operation        parent           size of each root    count
start            [0,1,2,3,4,5]    0:1 1:1 2:1 3:1 4:1 5:1   6
unite(0,1)       [0,0,2,3,4,5]    0:2 2:1 3:1 4:1 5:1       5
unite(2,3)       [0,0,2,2,4,5]    0:2 2:2 4:1 5:1           4
unite(1,3)       [0,0,0,2,4,5]    0:4 4:1 5:1               3
find(3) -> 0     [0,0,0,0,4,5]    0:4 4:1 5:1               3
unite(4,5)       [0,0,0,0,4,4]    0:4 4:2                   2
unite(5,0)       [0,0,0,0,0,4]    0:6                       1
unite(2,5) no    [0,0,0,0,0,0]    0:6                       1
connected(1,5) -> true          groupSize(3) -> 6
```

A **connected component** is one such group: items joined by chains of links. **Counting components** means reading `count`. In `unite(2,5)` nothing merges, but `find(5)` still flattens the path `5 -> 4 -> 0`.

Most solved problems use a loop for `find`, called **path halving**: each visited node is pointed at its grandparent. It needs no recursion and has the same speed bounds.

## 5. What is a node? Grids, strings, values

The class only knows the numbers 0 to n - 1. Your main design step is to decide **what gets a number** and **what gets merged**.

| Input | Node id | Merge |
|---|---|---|
| Grid with `rows` x `cols` | `r * cols + c` | neighbor cells that belong together |
| Grid border or roof | one extra id, `rows * cols` | every cell on that border |
| Strings (names, emails) | `unordered_map<string, int>` | strings that appear together |
| Values in an array | the index, plus a map from value to index | value v with v + 1, or numbers that share a factor |
| Points on a plane | one id per row and one per column | the row and the column of each point |

An extra node such as a "roof" is a **virtual node**. It answers "does this cell reach the border?" with one comparison.

## 6. Weighted Union-Find

Sometimes a link carries a number: "a is 3 cm taller than b". Then you want to ask "how much taller is x than y?".

Store one more value per node: `diff[x] = height[x] - height[parent[x]]`. A root has `diff = 0`. When path compression moves x under the root, add up the differences on the way. Then `diff[x]` is measured from the root. For two nodes in one group, `height[a] - height[b] = diff[a] - diff[b]`.

To merge with `height[a] - height[b] = d`, hang root `ra` under root `rb`. The new edge needs `height[ra] - height[rb]`. Since `height[ra] = height[a] - diff[a]`, and the same holds for b, the value is `d - diff[a] + diff[b]`.

```text
unite(0,1,3)     unite(2,3,1)     unite(1,3,2)     after find(0)

 1                3                   3                 3
 | +3             | +1            +2 / \ +1        +5 / |+2 \ +1
 0                2                 1   2            0  1    2
                                    |
                                    | +3
                                    0
```

Now `height[0] - height[2] = 5 - 1 = 4`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class WeightedDSU {
    vector<int> parent, sizeOf;
    vector<long long> diff;  // value[x] - value[parent[x]]
public:
    WeightedDSU(int n) : parent(n), sizeOf(n, 1), diff(n, 0) {
        iota(parent.begin(), parent.end(), 0);
    }
    int find(int x) {
        if (parent[x] == x) return x;
        int root = find(parent[x]);   // first fix the parent
        diff[x] += diff[parent[x]];   // zero if the parent is the root
        if (parent[x] != root) parent[x] = root;
        return root;
    }
    // States value[a] - value[b] = d. Returns false if it contradicts earlier facts.
    bool unite(int a, int b, long long d) {
        int ra = find(a), rb = find(b);
        if (ra == rb) return diff[a] - diff[b] == d;
        long long edge = d - diff[a] + diff[b];  // value[ra] - value[rb]
        if (sizeOf[ra] > sizeOf[rb]) {
            swap(ra, rb);
            edge = -edge;  // the direction of the link flipped
        }
        parent[ra] = rb;
        diff[ra] = edge;
        sizeOf[rb] += sizeOf[ra];
        return true;
    }
    optional<long long> difference(int a, int b) {  // empty if not related yet
        if (find(a) != find(b)) return nullopt;
        return diff[a] - diff[b];
    }
};

int main() {
    WeightedDSU heights(4);
    assert(heights.unite(0, 1, 3) && heights.unite(2, 3, 1));
    assert(!heights.difference(0, 2));  // not related yet
    assert(heights.unite(1, 3, 2) && heights.difference(0, 2) == 4);
    assert(heights.unite(0, 3, 5));   // agrees: 3 + 2
    assert(!heights.unite(0, 3, 6));  // contradicts
    cout << "All tests passed\n";
}
```

**Same or different team** is the same structure with `d` equal to 0 (same) or 1 (different), and all sums and differences taken modulo 2. A contradiction means a cycle of facts with an odd number of "different" links. If every fact is "different", that is an odd cycle, so the graph is not [bipartite](05-cycle-detection-and-bipartite.md). Ratios work too: multiply instead of adding ([P8](#p8-evaluate-division-leetcode-399-medium)).

## 7. Union-Find with rollback

**Rollback** means undoing the latest unions, newest first. A successful union changes only one parent pointer, one size and the count. So write each change on a stack and reverse it later.

**Do not use path compression here.** It changes many pointers, and its amortized bound fails when an undo can bring back the same expensive tree. Union by size alone keeps find at O(log n), and each undone union costs O(1).

```text
operation          parent       history (roots that were hung)
start              [0,1,2,3]    []
unite(0,1)         [0,0,2,3]    [1]
mark = snapshot()  -> 1
unite(2,3)         [0,0,2,2]    [1,3]
unite(1,3)         [0,0,0,2]    [1,3,2]
rollback(mark)     [0,0,2,3]    [1]
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class RollbackDSU {
public:
    vector<int> parent, sizeOf, history;
    int count;
    RollbackDSU(int n) : parent(n), sizeOf(n, 1), count(n) {
        iota(parent.begin(), parent.end(), 0);
    }
    int find(int x) const {
        while (parent[x] != x) x = parent[x];  // no compression
        return x;
    }
    bool unite(int a, int b) {
        a = find(a);
        b = find(b);
        if (a == b) return false;  // nothing changes, so nothing is recorded
        if (sizeOf[a] < sizeOf[b]) swap(a, b);
        parent[b] = a;
        sizeOf[a] += sizeOf[b];
        count--;
        history.push_back(b);
        return true;
    }
    int snapshot() const { return history.size(); }
    void rollback(int mark) {
        while ((int)history.size() > mark) {
            int b = history.back();
            history.pop_back();
            sizeOf[parent[b]] -= sizeOf[b];
            parent[b] = b;
            count++;
        }
    }
};

int main() {
    RollbackDSU dsu(4);
    dsu.unite(0, 1);
    int mark = dsu.snapshot();
    dsu.unite(2, 3);
    dsu.unite(1, 3);
    assert((dsu.parent == vector<int>{0, 0, 0, 2}) && dsu.count == 1);
    dsu.rollback(mark);
    assert((dsu.parent == vector<int>{0, 0, 2, 3}) && dsu.count == 3);
    dsu.rollback(0);
    assert(dsu.count == 4 && dsu.history.empty());
    cout << "All tests passed\n";
}
```

The main use is **offline dynamic connectivity**: links appear and disappear, and you know the whole timeline. A [segment tree](../12-advanced-data-structures/01-segment-tree.md) over time stores when each link is alive. A DFS of that tree unites on the way down and rolls back on the way up.

## 8. Offline processing by sorting edges

**Offline** means that you know all the questions before you answer the first one. Then you may answer them in any order.

Take questions of the form "can u reach v using only edges lighter than L?". Sort the questions by L and the edges by weight. As L grows, edges are only added.

Edges: `1-2` weight 1, `0-1` weight 4, `2-3` weight 6.

| Limit L | Edges added now | Question | Answer |
|---|---|---|---|
| 2 | `1-2` | 0 and 2? | no |
| 5 | `0-1` | 0 and 2? | yes |
| 7 | `2-3` | 0 and 3? | yes |

Store each answer at the question's **original** position. Joining the cheapest edges first is also Kruskal's algorithm for the [minimum spanning tree](11-minimum-spanning-tree.md). See [P10](#p10-checking-existence-of-edge-length-limited-paths-leetcode-1697-hard) and [offline query processing](../05-core-patterns/20-offline-query-processing.md).

## 9. Reverse thinking for deletions

Union-Find cannot split a group. But read a list of deletions **backwards**, and every deletion becomes an addition.

The graph is the chain `0-1-2-3`. Delete `1-2`, then delete `0-1`. Report the number of groups after each deletion.

| Backward step | Edges present | Groups | This is the answer after |
|---|---|---|---|
| build the final graph | `2-3` | 3 | deletion 2 |
| add back `0-1` | `0-1`, `2-3` | 2 | deletion 1 |
| add back `1-2` | all | 1 | no deletion (the start) |

The recipe: apply **all** deletions first, build Union-Find on what is left, then undo the deletions from last to first. It needs the whole list in advance. [P13](#p13-bricks-falling-when-hit-leetcode-803-hard) is the classic Hard problem.

## 10. Other uses, briefly

### 10.1 A "next free position" pointer

Slots 0 to n - 1 start free. Each request takes the first free slot at or after x. With n = 5, asking from 2 twice gives 2, then 3. Let `find(x)` return exactly that slot. When you take slot s, set `parent[s] = s + 1`: "s is used, look further right". Index n is a sentinel (a fake last item) that means "none".

Do not swap roots by size here: the root must be the rightmost slot. So the cost is O(log n) amortized. To search to the **left**, point s at s - 1, as in the job scheduling of [greedy classics](../06-recursion-backtracking-greedy/07-greedy-classics.md).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct NextFree {
    vector<int> parent;
    NextFree(int n) : parent(n + 1) { iota(parent.begin(), parent.end(), 0); }
    int find(int x) {  // a loop: a chain of used slots can be n long
        while (parent[x] != x) x = parent[x] = parent[parent[x]];
        return x;
    }
    int take(int x) {  // returns n when no slot is free
        int slot = find(x);
        if (slot + 1 < (int)parent.size()) parent[slot] = slot + 1;
        return slot;
    }
};

int main() {
    NextFree slots(5);
    assert(slots.take(2) == 2 && slots.take(2) == 3 && slots.take(0) == 0);
    assert(slots.take(2) == 4 && slots.take(2) == 5 && slots.take(2) == 5);
    assert(NextFree(0).take(0) == 0);  // no slots at all
    cout << "All tests passed\n";
}
```

**Offline minimum** uses the same pointer. The numbers 1 to n are each inserted at most once, mixed with "extract minimum" calls, and you know the whole sequence. Number the extracts from 0. For each inserted value from small to large, call `take(b)`, where b is the number of extracts before its insert. The result is the extract that returns this value (none if it equals the number of extracts).

```text
insert 4, insert 3, extract#0, insert 2, extract#1, insert 1, extract#2
value 1: take(2) -> 2     value 2: take(1) -> 1     value 3: take(0) -> 0     value 4: take(0) -> 3 (none)
extracts return 3, 2, 1
```

### 10.2 Maze generation

Start with a grid where every cell is closed by walls. Shuffle the inner walls. Go through them, and remove a wall only if its two cells are in **different** groups, then unite them. You remove exactly `cells - 1` walls. All cells are connected and there is no cycle, so there is exactly one route between any two cells. This is Kruskal with random order.

### 10.3 Tarjan's offline LCA

The **lowest common ancestor (LCA)** of two nodes is the deepest node that is above both (a node counts as above itself). If all pairs are known in advance, one DFS answers them. After the DFS of a child ends, unite the child **into** its parent. Then for a finished node v, `find(v)` is the lowest node on the current DFS path that is above v. That is the LCA of v and the node you are at.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Node 0 is the root. Returns the LCA of each question.
vector<int> offlineLca(const vector<vector<int>>& children, const vector<pair<int, int>>& questions) {
    int n = children.size();
    vector<vector<pair<int, int>>> asks(n);  // {other node, question index}
    for (int i = 0; i < (int)questions.size(); i++) {
        auto [u, v] = questions[i];
        asks[u].push_back({v, i});
        asks[v].push_back({u, i});
    }
    vector<int> parent(n), answer(questions.size());
    iota(parent.begin(), parent.end(), 0);
    vector<bool> visited(n, false);
    function<int(int)> find = [&](int x) { return parent[x] == x ? x : parent[x] = find(parent[x]); };
    function<void(int)> dfs = [&](int node) {
        visited[node] = true;
        for (int child : children[node]) {
            dfs(child);
            parent[child] = node;  // not by size: node must stay the root
        }
        for (auto [other, index] : asks[node])
            if (visited[other]) answer[index] = find(other);
    };
    dfs(0);
    return answer;
}

int main() {
    vector<vector<int>> tree = {{1, 2}, {3, 4}, {}, {}, {}};
    assert((offlineLca(tree, {{3, 4}, {3, 2}, {1, 3}, {4, 4}}) == vector<int>{1, 0, 1, 4}));
    cout << "All tests passed\n";
}
```

The cost is at most O((n + q) log n) for n nodes and q questions, since only path compression is used. For questions that arrive one at a time, use [binary lifting](../12-advanced-data-structures/09-lca-and-binary-lifting.md).

## 11. Solved problems

### P1. Satisfiability of Equality Equations ([LeetCode 990](https://leetcode.com/problems/satisfiability-of-equality-equations/), Medium)

**Problem:** You get strings such as `"a==b"` or `"b!=c"` over one-letter variables. Can you give every variable a number so that all of them are true?

**Example:** `["a==b", "b!=c", "c==a"]` gives `false`. The two `==` facts force `b` and `c` to be equal.

**Pattern:** Union-Find

**How to recognize it:** "Equal" chains: a = b and b = c force a = c. "Not equal" does not chain.

**Brute force:** For each `!=`, run a DFS over the `==` links. O(q^2) for q equations.

**Key idea:** First unite **all** equalities. Then an inequality fails exactly when its two letters share a root. If none fails, give each group its own number, and every equation is true.

**Dry run:**

| Pass | Equation | Action | Groups with 2+ letters |
|---|---|---|---|
| 1 | `a==b` | unite | `{a,b}` |
| 1 | `c==a` | unite | `{a,b,c}` |
| 2 | `b!=c` | same root: contradiction | return false |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool equationsPossible(vector<string>& equations) {
        vector<int> parent(26);
        iota(parent.begin(), parent.end(), 0);
        auto find = [&](int x) {
            while (parent[x] != x) x = parent[x] = parent[parent[x]];  // path halving
            return x;
        };
        for (const string& e : equations)
            if (e[1] == '=') {
                int a = find(e[0] - 'a'), b = find(e[3] - 'a');
                parent[a] = b;
            }
        for (const string& e : equations)  // only now are the groups final
            if (e[1] == '!' && find(e[0] - 'a') == find(e[3] - 'a')) return false;
        return true;
    }
};

bool solve(vector<string> equations) { return Solution().equationsPossible(equations); }

int main() {
    assert(!solve({"a==b", "b!=c", "c==a"}));
    assert(solve({"b==a", "a==b"}));
    assert(!solve({"a!=a"}));                  // a letter always equals itself
    assert(!solve({"a!=c", "a==b", "b==c"}));  // the inequality comes first
    cout << "All tests passed\n";
}
```

**Complexity:** O(q) time for q equations, because the alphabet has only 26 letters. O(1) space.

### P2. Number of Operations to Make Network Connected ([LeetCode 1319](https://leetcode.com/problems/number-of-operations-to-make-network-connected/), Medium)

**Problem:** n computers are joined by cables. In one move you unplug a cable and put it between two other computers. Find the fewest moves that connect everything, or -1.

**Example:** `n = 4`, cables `[0,1], [0,2], [1,2]` gives `1`. Computer 3 is alone, and the triangle has one spare cable.

**Pattern:** Union-Find

**How to recognize it:** "Make everything connected" by moving links. Only the number of groups and spare cables matter.

**Key idea:** Connecting n computers needs at least n - 1 cables, so with fewer the answer is -1. Otherwise let c be the number of groups. One move lowers the group count by at most 1, so you need at least c - 1 moves. You can reach that: a cable that merged nothing is spare. There are `cables - (n - c)` of them, which is at least c - 1 when `cables >= n - 1`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int makeConnected(int n, vector<vector<int>>& connections) {
        if ((int)connections.size() < n - 1) return -1;
        vector<int> parent(n);
        iota(parent.begin(), parent.end(), 0);
        auto find = [&](int x) {
            while (parent[x] != x) x = parent[x] = parent[parent[x]];
            return x;
        };
        int groups = n;
        for (const auto& cable : connections) {
            int a = find(cable[0]), b = find(cable[1]);
            if (a == b) continue;  // a spare cable
            parent[a] = b;
            groups--;
        }
        return groups - 1;
    }
};

int solve(int n, vector<vector<int>> cables) { return Solution().makeConnected(n, cables); }

int main() {
    assert(solve(4, {{0, 1}, {0, 2}, {1, 2}}) == 1);
    assert(solve(6, {{0, 1}, {0, 2}, {0, 3}, {1, 2}, {1, 3}}) == 2);
    assert(solve(6, {{0, 1}, {0, 2}, {0, 3}, {1, 2}}) == -1);  // only 4 cables
    assert(solve(1, {}) == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + m log n) amortized at most for m cables, since only path halving is used. O(n) space.

### P3. Most Stones Removed with Same Row or Column ([LeetCode 947](https://leetcode.com/problems/most-stones-removed-with-same-row-or-column/), Medium)

**Problem:** Stones lie on grid points. You may remove a stone if another remaining stone shares its row or column. Find the largest number of removals.

**Example:** `[[0,0],[0,1],[1,0],[1,2],[2,1],[2,2]]` gives `5`: all six are linked, so one stays.

**Pattern:** Union-Find

**How to recognize it:** "Shares a row or column" is a link, and links chain. The question counts removals, not their order.

**Brute force:** Try every removal order. That is factorial time.

**Key idea:** The answer is `stones - groups`. A group never loses its last stone, because a removal needs a partner from the same group. And you can get down to one stone per group: take a spanning tree of the group (a tree of links that touches every stone) and remove leaves first. Each leaf still sees its tree neighbor.

For speed, do not compare stones in pairs. Make **rows and columns** the nodes. A stone is an edge that unites its row with its column.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int removeStones(vector<vector<int>>& stones) {
        const int OFFSET = 10001;  // coordinates are 0 to 10^4: columns come after rows
        vector<int> parent(2 * OFFSET);
        iota(parent.begin(), parent.end(), 0);
        auto find = [&](int x) {
            while (parent[x] != x) x = parent[x] = parent[parent[x]];
            return x;
        };
        for (const auto& s : stones) {
            int row = find(s[0]), column = find(s[1] + OFFSET);
            parent[row] = column;
        }
        unordered_set<int> roots;  // only groups that hold a stone
        for (const auto& s : stones) roots.insert(find(s[0]));
        return stones.size() - roots.size();
    }
};

int solve(vector<vector<int>> stones) { return Solution().removeStones(stones); }

int main() {
    assert(solve({{0, 0}, {0, 1}, {1, 0}, {1, 2}, {2, 1}, {2, 2}}) == 5);
    assert(solve({{0, 0}, {0, 2}, {1, 1}, {2, 0}, {2, 2}}) == 3);
    assert(solve({{0, 0}}) == 0);
    assert(solve({{0, 1}, {1, 0}}) == 0);  // row 0 is not column 0
    cout << "All tests passed\n";
}
```

**Complexity:** O(C + k log C) time at most for k stones and C = 20002 row and column nodes. Set operations are O(1) on average. O(C + k) space.

### P4. Smallest String With Swaps ([LeetCode 1202](https://leetcode.com/problems/smallest-string-with-swaps/), Medium)

**Problem:** You may swap the characters at the listed index pairs, as often as you like. Return the smallest string in dictionary order.

**Example:** `s = "dcab"`, pairs `[0,3], [1,2]` gives `"bacd"`.

**Pattern:** Union-Find

**How to recognize it:** "Any number of times" with listed pairs. Swaps chain: with pairs (0,1) and (1,2) you can also exchange 0 and 2.

**Brute force:** BFS over all reachable strings. There can be n! of them.

**Key idea:** Inside one connected group of indexes, the characters can be put in **any** order. (Take a spanning tree. Move the right character to a leaf along tree links, then forget that leaf and repeat.) Characters never leave their group. So sort each group's characters and hand them to its indexes from left to right.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    string smallestStringWithSwaps(string s, vector<vector<int>>& pairs) {
        int n = s.size();
        vector<int> parent(n);
        iota(parent.begin(), parent.end(), 0);
        auto find = [&](int x) {
            while (parent[x] != x) x = parent[x] = parent[parent[x]];
            return x;
        };
        for (const auto& p : pairs) {
            int a = find(p[0]), b = find(p[1]);
            parent[a] = b;  // harmless when a == b
        }
        vector<string> bag(n);  // characters of each group, stored at its root
        for (int i = 0; i < n; i++) bag[find(i)] += s[i];
        for (string& chars : bag) sort(chars.rbegin(), chars.rend());  // smallest at the back
        for (int i = 0; i < n; i++) {
            string& chars = bag[find(i)];
            s[i] = chars.back();
            chars.pop_back();
        }
        return s;
    }
};

string solve(string s, vector<vector<int>> pairs) { return Solution().smallestStringWithSwaps(s, pairs); }

int main() {
    assert(solve("dcab", {{0, 3}, {1, 2}}) == "bacd");
    assert(solve("dcab", {{0, 3}, {1, 2}, {0, 2}}) == "abcd");  // one big group
    assert(solve("cba", {}) == "cba");
    assert(solve("cba", {{0, 1}, {1, 2}}) == "abc");            // 0 and 2 through 1
    cout << "All tests passed\n";
}
```

**Complexity:** O((n + m) log n) time at most for m pairs, counting both the finds and the sorting. O(n) space.

### P5. Accounts Merge ([LeetCode 721](https://leetcode.com/problems/accounts-merge/), Medium)

**Problem:** Each account is a name followed by emails. Accounts that share an email belong to one person. Merge them, with each person's emails sorted.

**Example:**

```text
0: Ann a@x b@x     1: Bob c@x     2: Ann d@x b@x     3: Ann e@x
result: [Ann a@x b@x d@x]   [Bob c@x]   [Ann e@x]
```

Accounts 0 and 2 share `b@x`. Account 3 has the same name but shares nothing.

**Pattern:** Union-Find

**How to recognize it:** "Merge records that share something". Sharing chains from record to record.

**Brute force:** Compare every pair of accounts, merge those that share an email, and repeat until nothing changes. One round has O(n^2) pairs, and there can be many rounds.

**Key idea:** Unite **account indexes**. A hash map remembers which account showed each email first. When you see the email again, unite the two accounts. Names are only labels.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<vector<string>> accountsMerge(vector<vector<string>>& accounts) {
        int n = accounts.size();
        vector<int> parent(n);
        iota(parent.begin(), parent.end(), 0);
        auto find = [&](int x) {
            while (parent[x] != x) x = parent[x] = parent[parent[x]];
            return x;
        };
        unordered_map<string, int> owner;  // email -> first account that had it
        for (int i = 0; i < n; i++)
            for (int j = 1; j < (int)accounts[i].size(); j++) {
                auto [it, isNew] = owner.emplace(accounts[i][j], i);
                if (!isNew) {
                    int a = find(i), b = find(it->second);
                    parent[a] = b;
                }
            }
        vector<vector<string>> emails(n);  // collected at each root
        for (const auto& [email, account] : owner) emails[find(account)].push_back(email);
        vector<vector<string>> result;
        for (int i = 0; i < n; i++) {
            if (emails[i].empty()) continue;  // not a root
            sort(emails[i].begin(), emails[i].end());
            emails[i].insert(emails[i].begin(), accounts[i][0]);
            result.push_back(emails[i]);
        }
        return result;
    }
};

vector<vector<string>> solve(vector<vector<string>> accounts) {
    auto result = Solution().accountsMerge(accounts);
    sort(result.begin(), result.end());  // any order of accounts is accepted
    return result;
}

int main() {
    using Table = vector<vector<string>>;
    assert((solve({{"Ann", "a@x", "b@x"}, {"Bob", "c@x"}, {"Ann", "d@x", "b@x"}, {"Ann", "e@x"}}) ==
            Table{{"Ann", "a@x", "b@x", "d@x"}, {"Ann", "e@x"}, {"Bob", "c@x"}}));
    assert((solve({{"Z", "q@x", "q@x"}}) == Table{{"Z", "q@x"}}));  // repeated email
    assert((solve({{"K", "a@x"}, {"K", "b@x"}, {"K", "b@x", "a@x"}}) ==
            Table{{"K", "a@x", "b@x"}}));  // the last account joins the first two
    cout << "All tests passed\n";
}
```

**Complexity:** Let E be the total number of emails, n the number of accounts and L the longest string. Hashing is O(E * L) on average. Sorting is O(E log E * L). Union-Find adds O((n + E) log n) at most. Space is O((n + E) * L).

### P6. Regions Cut By Slashes ([LeetCode 959](https://leetcode.com/problems/regions-cut-by-slashes/), Medium)

**Problem:** An n x n grid has `/`, `\` or a blank in each square. Count the regions that the lines create.

**Example:** `[" /", "/ "]` gives `2`: the two slashes form one long diagonal.

**Pattern:** Union-Find

**How to recognize it:** "Count regions" is counting components. The trouble is that one square can touch two regions, so a square is too big to be a node.

**Key idea:** Cut every square into 4 triangles. Each triangle is a node.

```text
+-------+
| \ 0 / |     blank: unite 0, 1, 2, 3
| 3 X 1 |     '/'  : unite 0 with 3, and 1 with 2
| / 2 \ |     '\'  : unite 0 with 1, and 2 with 3
+-------+
```

Across borders, triangle 1 always touches triangle 3 of the right neighbor. Triangle 2 always touches triangle 0 of the square below.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int regionsBySlashes(vector<string>& grid) {
        int n = grid.size(), regions = 4 * n * n;
        vector<int> parent(regions);
        iota(parent.begin(), parent.end(), 0);
        auto find = [&](int x) {
            while (parent[x] != x) x = parent[x] = parent[parent[x]];
            return x;
        };
        auto unite = [&](int a, int b) {
            a = find(a);
            b = find(b);
            if (a != b) parent[a] = b, regions--;
        };
        for (int r = 0; r < n; r++)
            for (int c = 0; c < n; c++) {
                int top = 4 * (r * n + c), right = top + 1, bottom = top + 2, left = top + 3;
                if (grid[r][c] != '\\') unite(top, left), unite(right, bottom);  // blank or '/'
                if (grid[r][c] != '/') unite(top, right), unite(bottom, left);   // blank or '\'
                if (c + 1 < n) unite(right, left + 4);
                if (r + 1 < n) unite(bottom, top + 4 * n);
            }
        return regions;
    }
};

int solve(vector<string> grid) { return Solution().regionsBySlashes(grid); }

int main() {
    assert(solve({" /", "/ "}) == 2);
    assert(solve({" /", "  "}) == 1);
    assert(solve({"/"}) == 2);
    assert(solve({"/\\", "\\/"}) == 5);  // in C++ source, "\\" is one backslash
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2 log n) time at most, since only path halving is used. O(n^2) space.

### P7. Similar String Groups ([LeetCode 839](https://leetcode.com/problems/similar-string-groups/), Hard)

**Problem:** All strings are anagrams (the same letters, maybe in another order). Two are **similar** if they are equal, or one swap of two letters turns one into the other. Count the groups formed by chains of similar strings.

**Example:** `["tars","rats","arts","star"]` gives `2`. `tars`-`rats`-`arts` is a chain, although `tars` and `arts` are not similar. `star` is alone.

**Pattern:** Union-Find

**How to recognize it:** "Groups" under a pairwise rule that chains. With at most 300 strings of length 300, testing every pair is cheap enough.

**Key idea:** For anagrams, "similar" means the strings differ in at most 2 positions. (They cannot differ in exactly 1. With exactly 2 different positions and the same letters, swapping those two fixes both.) Test each pair and unite the similar ones.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int numSimilarGroups(vector<string>& strs) {
        int n = strs.size(), groups = n;
        vector<int> parent(n);
        iota(parent.begin(), parent.end(), 0);
        auto find = [&](int x) {
            while (parent[x] != x) x = parent[x] = parent[parent[x]];
            return x;
        };
        for (int i = 0; i < n; i++)
            for (int j = 0; j < i; j++) {
                int a = find(i), b = find(j);
                if (a == b || !similar(strs[i], strs[j])) continue;  // cheap test first
                parent[a] = b;
                groups--;
            }
        return groups;
    }

private:
    bool similar(const string& x, const string& y) {
        int different = 0;
        for (int k = 0; k < (int)x.size() && different <= 2; k++) different += x[k] != y[k];
        return different <= 2;
    }
};

int solve(vector<string> strs) { return Solution().numSimilarGroups(strs); }

int main() {
    assert(solve({"tars", "rats", "arts", "star"}) == 2);
    assert(solve({"omv", "ovm"}) == 1);
    assert(solve({"abc"}) == 1);
    assert(solve({"abc", "abc", "bca"}) == 2);  // equal strings are similar; 3 differences are not
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2 * L) time for the comparisons, where L is the length, plus O(n^2 log n) at most for the finds. O(n) space.

### P8. Evaluate Division ([LeetCode 399](https://leetcode.com/problems/evaluate-division/), Medium)

**Problem:** You get facts such as `a / b = 2.0`. Answer queries `x / y`, or -1.0 if the facts do not decide it (also when x or y is in no fact).

**Example:** `a/b = 2`, `b/c = 3` gives `a/c = 6`, `b/a = 0.5`, and `a/e = -1`.

**Pattern:** Union-Find

**How to recognize it:** Facts relate **pairs**, they chain, and each carries a number. That is weighted Union-Find.

**Brute force:** One DFS per query that multiplies ratios along a route: O(q * (v + e)) for q queries, v variables and e facts. This is fine for the real limits, and a good answer too.

**Key idea:** Store `ratio[x] = x / parent[x]`. After find, it means x / root. Two variables in one group give `x / y = ratio[x] / ratio[y]`. To add `a / b = v`, link root `ra` under root `rb` with `ra / rb = v * ratio[b] / ratio[a]`.

For `a/b = 2` and `b/c = 3`, link a under b (ratio 2), then b under c (ratio 3). A query on a moves it under c with ratio 2 * 3 = 6.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    struct RatioDSU {
        unordered_map<string, string> parent;
        unordered_map<string, double> ratio;  // x / parent[x]
        void add(const string& x) {
            if (parent.emplace(x, x).second) ratio[x] = 1.0;
        }
        string find(const string& x) {
            if (parent[x] == x) return x;
            string root = find(parent[x]);
            if (parent[x] != root) ratio[x] *= ratio[parent[x]];
            return parent[x] = root;
        }
    };

public:
    vector<double> calcEquation(vector<vector<string>>& equations, vector<double>& values,
                                vector<vector<string>>& queries) {
        RatioDSU dsu;
        for (int i = 0; i < (int)equations.size(); i++) {
            const string &a = equations[i][0], &b = equations[i][1];
            dsu.add(a);
            dsu.add(b);
            string ra = dsu.find(a), rb = dsu.find(b);
            if (ra == rb) continue;  // already known
            dsu.parent[ra] = rb;
            dsu.ratio[ra] = values[i] * dsu.ratio[b] / dsu.ratio[a];
        }
        vector<double> answers;
        for (const auto& q : queries) {
            bool known = dsu.parent.count(q[0]) && dsu.parent.count(q[1]) &&
                         dsu.find(q[0]) == dsu.find(q[1]);
            answers.push_back(known ? dsu.ratio[q[0]] / dsu.ratio[q[1]] : -1.0);
        }
        return answers;
    }
};

bool check(vector<vector<string>> eq, vector<double> val, vector<vector<string>> q, vector<double> want) {
    vector<double> got = Solution().calcEquation(eq, val, q);
    for (int i = 0; i < (int)want.size(); i++)
        if (fabs(got[i] - want[i]) > 1e-9) return false;
    return got.size() == want.size();
}

int main() {
    assert(check({{"a", "b"}, {"b", "c"}}, {2, 3},
                 {{"a", "c"}, {"b", "a"}, {"a", "e"}, {"a", "a"}, {"x", "x"}},
                 {6, 0.5, -1, 1, -1}));  // x never appeared, so even x / x is unknown
    assert(check({{"a", "b"}, {"c", "d"}}, {4, 5}, {{"a", "d"}}, {-1}));  // two groups
    // a/d = 2 * 3 = 6 and c/d = 4, so a/c = 1.5
    assert(check({{"a", "b"}, {"c", "d"}, {"b", "d"}}, {2, 4, 3}, {{"a", "c"}}, {1.5}));
    cout << "All tests passed\n";
}
```

**Complexity:** O((e + q) log v) map operations at most, amortized, since only path compression is used. Hashing is O(1) on average for these short names. O(v) space, including the recursion stack.

### P9. Remove Max Number of Edges to Keep Graph Fully Traversable ([LeetCode 1579](https://leetcode.com/problems/remove-max-number-of-edges-to-keep-graph-fully-traversable/), Hard)

**Problem:** Each undirected edge `[type, u, v]` on nodes 1 to n is for Alice only (type 1), Bob only (type 2) or both (type 3). Remove as many as possible so that each of them can still reach all nodes. Return -1 if that is impossible even now.

**Example:** `n = 4`, edges `[3,1,2], [3,2,3], [1,1,3], [1,2,4], [1,1,2], [2,3,4]` gives `2`.

**Pattern:** Union-Find

**How to recognize it:** "Remove the most edges, stay connected" means keep only edges that merge two groups. Two people means two Union-Find structures.

**Key idea:** Take the **shared** edges first. One useful shared edge does the work of two private edges. Then add Alice's edges to her structure and Bob's to his. Every edge that merges nothing can go.

Why this is optimal: each person needs n - 1 useful edges, so you keep 2(n - 1) minus the number of shared edges that serve both. Taking shared edges first gets the largest possible number of them that has no cycle.

In the example, both shared edges are kept. Alice then needs only `[1,2,4]` and Bob only `[2,3,4]`. So 4 edges are kept and 6 - 4 = 2 are removed.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    struct DSU {
        vector<int> parent;
        int groups;
        DSU(int n) : parent(n + 1), groups(n) { iota(parent.begin(), parent.end(), 0); }
        int find(int x) {
            while (parent[x] != x) x = parent[x] = parent[parent[x]];
            return x;
        }
        bool unite(int a, int b) {
            a = find(a);
            b = find(b);
            if (a == b) return false;
            parent[a] = b;
            groups--;
            return true;
        }
    };

public:
    int maxNumEdgesToRemove(int n, vector<vector<int>>& edges) {
        DSU alice(n), bob(n);
        int kept = 0;
        for (const auto& e : edges)
            if (e[0] == 3) {
                bool useful = alice.unite(e[1], e[2]);
                bob.unite(e[1], e[2]);  // same history so far, so the same result
                kept += useful;
            }
        for (const auto& e : edges) {
            if (e[0] == 1) kept += alice.unite(e[1], e[2]);
            if (e[0] == 2) kept += bob.unite(e[1], e[2]);
        }
        if (alice.groups > 1 || bob.groups > 1) return -1;
        return edges.size() - kept;
    }
};

int solve(int n, vector<vector<int>> edges) { return Solution().maxNumEdgesToRemove(n, edges); }

int main() {
    assert(solve(4, {{3, 1, 2}, {3, 2, 3}, {1, 1, 3}, {1, 2, 4}, {1, 1, 2}, {2, 3, 4}}) == 2);
    assert(solve(4, {{3, 1, 2}, {3, 2, 3}, {1, 1, 4}, {2, 1, 4}}) == 0);
    assert(solve(4, {{3, 2, 3}, {1, 1, 2}, {2, 3, 4}}) == -1);
    assert(solve(2, {{1, 1, 2}, {2, 1, 2}, {3, 1, 2}}) == 2);  // the shared edge is listed last
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + m log n) time at most for m edges. O(n) space.

### P10. Checking Existence of Edge Length Limited Paths ([LeetCode 1697](https://leetcode.com/problems/checking-existence-of-edge-length-limited-paths/), Hard)

**Problem:** For each query `[p, q, limit]`, is there a path from p to q whose edges are all **strictly** shorter than `limit`?

**Example:** `n = 3`, edges `[0,1,2], [1,2,4], [2,0,8], [1,0,16]`, queries `[0,1,2], [0,2,5]` gives `[false, true]`.

**Pattern:** Union-Find

**How to recognize it:** Many connectivity queries, each with a threshold, and all of them given at once.

**Brute force:** One BFS per query using only short edges: O(q * (n + m)). With n, m and q near 10^5, that is too slow.

**Key idea:** Answer the queries by rising limit. Before each one, unite all edges shorter than its limit. A pointer walks the sorted edges, so each edge is added once.

In the example, limit 2 adds no edge (2 is not below 2), so the answer is no. Limit 5 adds `0-1` and `1-2`, so 0 reaches 2.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<bool> distanceLimitedPathsExist(int n, vector<vector<int>>& edgeList,
                                           vector<vector<int>>& queries) {
        vector<int> parent(n), sizeOf(n, 1), order(queries.size());
        iota(parent.begin(), parent.end(), 0);
        iota(order.begin(), order.end(), 0);  // sort indexes, to keep the original positions
        sort(order.begin(), order.end(), [&](int a, int b) { return queries[a][2] < queries[b][2]; });
        sort(edgeList.begin(), edgeList.end(), [](const auto& a, const auto& b) { return a[2] < b[2]; });
        auto find = [&](int x) {
            while (parent[x] != x) x = parent[x] = parent[parent[x]];
            return x;
        };
        vector<bool> answer(queries.size());
        int next = 0;
        for (int i : order) {
            for (; next < (int)edgeList.size() && edgeList[next][2] < queries[i][2]; next++) {
                int a = find(edgeList[next][0]), b = find(edgeList[next][1]);
                if (a == b) continue;
                if (sizeOf[a] < sizeOf[b]) swap(a, b);
                parent[b] = a;
                sizeOf[a] += sizeOf[b];
            }
            answer[i] = find(queries[i][0]) == find(queries[i][1]);
        }
        return answer;
    }
};

vector<bool> solve(int n, vector<vector<int>> edges, vector<vector<int>> queries) {
    return Solution().distanceLimitedPathsExist(n, edges, queries);
}

int main() {
    vector<vector<int>> edges = {{0, 1, 2}, {1, 2, 4}, {2, 0, 8}, {1, 0, 16}};
    assert((solve(3, edges, {{0, 1, 2}, {0, 2, 5}}) == vector<bool>{false, true}));
    assert((solve(3, edges, {{0, 2, 5}, {0, 2, 4}, {0, 1, 3}}) == vector<bool>{true, false, true}));
    assert((solve(3, {{0, 1, 1}}, {{0, 2, 100}}) == vector<bool>{false}));  // 2 is isolated
    cout << "All tests passed\n";
}
```

**Complexity:** O(m log m + q log q) to sort m edges and q queries, plus O(n + (m + q) * alpha(n)) for Union-Find. O(n + q) space, plus the sorting stack.

**Follow-up:** "Queries arrive one at a time." Build the minimum spanning forest (one minimum spanning tree per component) once. The answer is yes when p and q are in one tree and the largest edge on their tree path is below the limit. Find that maximum with [binary lifting](../12-advanced-data-structures/09-lca-and-binary-lifting.md).

### P11. Redundant Connection II ([LeetCode 685](https://leetcode.com/problems/redundant-connection-ii/), Hard)

**Problem:** A rooted tree (one root, every other node has one parent, all reachable from the root) on nodes 1 to n got one extra parent-to-child edge. Return an edge whose removal restores a rooted tree. If several work, return the one that comes last in the input.

**Example:** `[[2,1],[3,1],[4,2],[1,4]]` gives `[2,1]`.

**Pattern:** Union-Find

**How to recognize it:** "One extra edge in a tree" points to Union-Find. The new difficulty is direction: in a rooted tree every node except the root has exactly one parent.

**Brute force:** Remove each edge in turn, from last to first, and test for a rooted tree: O(n^2). It passes for n = 1000, but an interviewer wants better.

**Key idea:** There are only two situations.

1. **Some node has two parents.** One of its two incoming edges must go. Call them `first` and `second`, in input order.
2. **No node has two parents.** Then the extra edge points into the root and closes a directed cycle.

Run Union-Find on all edges **except `second`** (if there is no two-parent node, nothing is skipped).

| Cycle found? | Two-parent node? | Answer | Why |
|---|---|---|---|
| no | yes | `second` | n - 1 edges, no cycle, at most one parent each: a rooted tree |
| yes | yes | `first` | removing `second` did not break the cycle |
| yes | no | the edge that closed the cycle | any cycle edge works, and this one is the last of them |

In the example, node 1 has parents 2 and 3, so `second = [3,1]` is skipped. `[2,1]` and `[4,2]` merge groups. Then `[1,4]` finds 1 and 4 already together, so the answer is `first = [2,1]`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> findRedundantDirectedConnection(vector<vector<int>>& edges) {
        int n = edges.size();
        vector<int> parentOf(n + 1, 0), first, second;
        for (const auto& e : edges) {
            if (parentOf[e[1]] != 0) {
                first = {parentOf[e[1]], e[1]};
                second = e;
            }
            parentOf[e[1]] = e[0];
        }
        vector<int> parent(n + 1);
        iota(parent.begin(), parent.end(), 0);
        auto find = [&](int x) {
            while (parent[x] != x) x = parent[x] = parent[parent[x]];
            return x;
        };
        for (const auto& e : edges) {
            if (e == second) continue;
            int a = find(e[0]), b = find(e[1]);
            if (a == b) return first.empty() ? e : first;
            parent[a] = b;
        }
        return second;
    }
};

vector<int> solve(vector<vector<int>> edges) { return Solution().findRedundantDirectedConnection(edges); }

int main() {
    assert((solve({{2, 1}, {3, 1}, {4, 2}, {1, 4}}) == vector<int>{2, 1}));  // first is on the cycle
    assert((solve({{3, 1}, {2, 1}, {4, 2}, {1, 4}}) == vector<int>{2, 1}));  // second is on the cycle
    assert((solve({{1, 2}, {1, 3}, {2, 3}}) == vector<int>{2, 3}));          // no cycle
    assert((solve({{1, 2}, {2, 3}, {3, 4}, {4, 1}, {1, 5}}) == vector<int>{4, 1}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time at most. O(n) space.

### P12. Number of Good Paths ([LeetCode 2421](https://leetcode.com/problems/number-of-good-paths/), Hard)

**Problem:** Each node of a tree has a value. A **good path** starts and ends at nodes with the same value, and no node on it is larger. Count the good paths. A single node counts, and a path and its reverse count once.

**Example:** `vals = [1,3,2,1,3]`, edges `[0,1], [0,2], [2,3], [2,4]` gives `6`: five single nodes, plus the path from node 1 to node 4.

**Pattern:** Union-Find

**How to recognize it:** The rule is about the **maximum on a path**. Add edges from small values to large. Then a group holds nodes that reach each other without passing a larger value.

**Brute force:** A DFS from every node, going only through values not above the start: O(n^2).

**Key idea:** Give each edge the weight w, the larger of its two end values, and add edges by rising w. Then both groups that an edge joins hold only values up to w, and every new path crosses that edge. So a new good path must start and end at value w. Each root stores its group's largest value `top` and how many nodes have it. If the two tops are **equal** (both are then w), add `count1 * count2`. If they differ, one side has no node of value w, so there is no new path. Each pair is counted once: two tree nodes become connected exactly once, when the last edge of their path is added.

**Dry run:** start with 5 paths. A group is written `{nodes}`, then `top x count`. Edges of equal weight may come in any order.

| Edge (weight) | Group A | Group B | New paths | Merged top x count |
|---|---|---|---|---|
| 0-2 (2) | `{0}` 1 x 1 | `{2}` 2 x 1 | 0 | 2 x 1 |
| 2-3 (2) | `{0,2}` 2 x 1 | `{3}` 1 x 1 | 0 | 2 x 1 |
| 0-1 (3) | `{0,2,3}` 2 x 1 | `{1}` 3 x 1 | 0 | 3 x 1 |
| 2-4 (3) | `{0,1,2,3}` 3 x 1 | `{4}` 3 x 1 | 1 | 3 x 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int numberOfGoodPaths(vector<int>& vals, vector<vector<int>>& edges) {
        int n = vals.size();
        vector<int> parent(n), sizeOf(n, 1), top = vals;
        vector<long long> topCount(n, 1);
        iota(parent.begin(), parent.end(), 0);
        auto find = [&](int x) {
            while (parent[x] != x) x = parent[x] = parent[parent[x]];
            return x;
        };
        auto weight = [&](const vector<int>& e) { return max(vals[e[0]], vals[e[1]]); };
        sort(edges.begin(), edges.end(),
             [&](const auto& a, const auto& b) { return weight(a) < weight(b); });
        long long paths = n;  // single nodes
        for (const auto& e : edges) {
            int a = find(e[0]), b = find(e[1]);  // always different in a tree
            if (sizeOf[a] < sizeOf[b]) swap(a, b);
            if (top[a] == top[b]) {
                paths += topCount[a] * topCount[b];
                topCount[a] += topCount[b];
            } else if (top[b] > top[a]) {
                top[a] = top[b];
                topCount[a] = topCount[b];
            }
            parent[b] = a;
            sizeOf[a] += sizeOf[b];
        }
        return paths;
    }
};

int solve(vector<int> vals, vector<vector<int>> edges) { return Solution().numberOfGoodPaths(vals, edges); }

int main() {
    assert(solve({1, 3, 2, 1, 3}, {{0, 1}, {0, 2}, {2, 3}, {2, 4}}) == 6);
    assert(solve({1, 1, 2, 2, 3}, {{0, 1}, {1, 2}, {2, 3}, {2, 4}}) == 7);
    assert(solve({1}, {}) == 1);
    assert(solve({5, 5, 5}, {{0, 1}, {1, 2}}) == 6);  // every pair is good
    assert(solve({2, 3, 2}, {{0, 1}, {1, 2}}) == 3);  // the 3 blocks the two 2s
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for sorting and Union-Find. O(n) space.

### P13. Bricks Falling When Hit ([LeetCode 803](https://leetcode.com/problems/bricks-falling-when-hit/), Hard)

**Problem:** A brick is stable if it is in the top row or touches (up, down, left, right) a stable brick. Each hit erases one cell, and bricks that lose stability fall. For each hit, count the fallen bricks, not counting the erased one. All hit positions are different.

**Example:** `grid = [[1,0],[1,1]]`, hits `[[1,1],[0,0]]` gives `[0,1]`. After the first hit, `(1,0)` still hangs from `(0,0)`. The second hit drops it.

**Pattern:** Union-Find

**How to recognize it:** "Stable" means connected to the top. Bricks are only **removed**, and every hit is known in advance. So reverse time.

**Brute force:** After each hit, search from the top row again: O(h * R * C) for h hits on an R x C grid. With 40,000 hits and 40,000 cells that is too slow.

**Key idea:** Remove all hit bricks first. Join the remaining bricks, and join the top row to a virtual **roof** node. Then restore the hits from last to first. You may ignore the falling, because a fallen brick has no path to the top and so supports nothing. The roof group grows. Its growth, minus 1 for the restored brick, is the number that fell at that hit. If the group does not grow, the answer is 0, so take `max(0, growth - 1)`.

**Dry run:** after removing both hits, only `(1,0)` remains, and it does not reach the roof.

| Restore | Roof group size before | After | Fell at that hit |
|---|---|---|---|
| `(0,0)`, hit 1 | 1 (the roof) | 3: roof, `(0,0)`, `(1,0)` | 3 - 1 - 1 = 1 |
| `(1,1)`, hit 0 | 3 | 4 | 4 - 3 - 1 = 0 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> hitBricks(vector<vector<int>>& grid, vector<vector<int>>& hits) {
        int rows = grid.size(), cols = grid[0].size(), roof = rows * cols;
        vector<int> parent(roof + 1), sizeOf(roof + 1, 1);
        iota(parent.begin(), parent.end(), 0);
        auto find = [&](int x) {
            while (parent[x] != x) x = parent[x] = parent[parent[x]];
            return x;
        };
        auto unite = [&](int a, int b) {
            a = find(a);
            b = find(b);
            if (a == b) return;
            if (sizeOf[a] < sizeOf[b]) swap(a, b);
            parent[b] = a;
            sizeOf[a] += sizeOf[b];
        };
        auto join = [&](int r, int c) {  // link one brick to the roof and its neighbors
            const int moves[5] = {1, 0, -1, 0, 1};
            if (r == 0) unite(c, roof);
            for (int d = 0; d < 4; d++) {
                int nr = r + moves[d], nc = c + moves[d + 1];
                if (nr >= 0 && nr < rows && nc >= 0 && nc < cols && grid[nr][nc] == 1)
                    unite(r * cols + c, nr * cols + nc);
            }
        };
        for (const auto& h : hits) grid[h[0]][h[1]]--;  // hit brick: 0, hit on empty: -1
        for (int r = 0; r < rows; r++)
            for (int c = 0; c < cols; c++)
                if (grid[r][c] == 1) join(r, c);
        vector<int> fallen(hits.size(), 0);
        for (int i = (int)hits.size() - 1; i >= 0; i--) {
            int r = hits[i][0], c = hits[i][1];
            if (++grid[r][c] != 1) continue;  // there was no brick: nothing to restore
            int before = sizeOf[find(roof)];
            join(r, c);
            fallen[i] = max(0, sizeOf[find(roof)] - before - 1);
        }
        return fallen;
    }
};

vector<int> solve(vector<vector<int>> grid, vector<vector<int>> hits) {
    return Solution().hitBricks(grid, hits);
}

int main() {
    assert((solve({{1, 0}, {1, 1}}, {{1, 1}, {0, 0}}) == vector<int>{0, 1}));
    assert((solve({{1, 0, 0, 0}, {1, 1, 1, 0}}, {{1, 0}}) == vector<int>{2}));
    assert((solve({{1, 0, 0, 0}, {1, 1, 0, 0}}, {{1, 1}, {1, 0}}) == vector<int>{0, 0}));
    assert((solve({{0}}, {{0, 0}}) == vector<int>{0}));  // hit on an empty cell
    assert((solve({{1}, {1}, {1}}, {{0, 0}, {2, 0}}) == vector<int>{2, 0}));  // (2,0) already fell
    cout << "All tests passed\n";
}
```

**Complexity:** O((R * C + h) * alpha(R * C)) time. O(R * C) space, plus O(h) for the result.

## Common pitfalls

1. **Linking the items, not the roots.** `parent[a] = b` can tear a away from its old group. Write `parent[find(a)] = find(b)`.
2. **Comparing parents.** `parent[a] == parent[b]` can be false inside one group. Compare `find(a) == find(b)`.
3. **Reading the size of a non-root.** Those entries are stale. Use `sizeOf[find(x)]`.
4. **Counting every union.** Lower the group count only when the two roots differ. Otherwise a cycle edge makes the count too small.
5. **Wrong ids.** A cell is `r * cols + c`, not `r * rows + c`. Row and column nodes need an offset.
6. **Rollback with path compression.** Undoing the union does not undo the pointers that find moved. Use union by size only.
7. **Losing the query order.** For offline queries, sort an index array and write each answer to its original position.

## Practice list

- [ ] [Redundant Connection](https://leetcode.com/problems/redundant-connection/) (LeetCode 684, Medium): the first union that merges nothing.
- [ ] [Lexicographically Smallest Equivalent String](https://leetcode.com/problems/lexicographically-smallest-equivalent-string/) (LeetCode 1061, Medium): keep the smallest letter as the root.
- [ ] [Number of Islands II](https://leetcode.com/problems/number-of-islands-ii/) (LeetCode 305, Hard, Premium): add land and merge with four neighbors.
- [ ] [Last Day Where You Can Still Cross](https://leetcode.com/problems/last-day-where-you-can-still-cross/) (LeetCode 1970, Hard): reverse the flooding, with two virtual nodes.
- [ ] [Largest Component Size by Common Factor](https://leetcode.com/problems/largest-component-size-by-common-factor/) (LeetCode 952, Hard): unite each number with its prime factors.

## Interview questions

<details>
<summary><strong>Q1. Why use union by size and path compression together?</strong></summary>

Union by size keeps every tree at height O(log n). Path compression flattens the paths that are really used. Together an operation costs O(alpha(n)) amortized, where alpha is the inverse Ackermann function. It is at most 4 in practice, but it is not a true constant.

</details>

<details>
<summary><strong>Q2. When do you choose Union-Find over DFS or BFS?</strong></summary>

When edges arrive over time and I must answer between them, because a new search after each edge repeats work. For one fixed graph, DFS is just as good, and it can also give me a route.

</details>

<details>
<summary><strong>Q3. Can Union-Find delete an edge?</strong></summary>

Not in general. If all deletions are known in advance, I process them in reverse as additions. To undo only the most recent unions, I use rollback.

</details>

<details>
<summary><strong>Q4. How do you detect a cycle with it, and does that work for directed graphs?</strong></summary>

In an undirected graph, an edge whose two ends already have the same root closes a cycle. Direction breaks this: edges 0 to 1, 0 to 2 and 1 to 2 form no directed cycle, but the third union finds one group. For directed graphs I use DFS with three colors or a topological sort.

</details>
