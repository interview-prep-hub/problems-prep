# 2-SAT

> **Level:** Expert · **Priority:** T3 · **Time:** 180 min · **Read first:** [Strongly connected components](12-strongly-connected-components.md), [BFS and DFS](02-bfs-and-dfs.md) · **Next:** [Graph modeling tricks](18-graph-modeling-tricks.md)

2-SAT answers this question: many items each have two options, and rules connect them in pairs. Can you choose one option for every item without breaking a rule? You turn the rules into a directed graph, and strongly connected components give the answer in linear time.

## Quick revision

- A **variable** is true or false. A **literal** is a variable or its opposite: `x` or `!x`.
- A **clause** is an "or" of literals. In **2-SAT**, each clause has at most two literals, and **all** clauses must be true.
- The clause `a or b` gives **two edges**: `!a -> b` and `!b -> a`.
- An edge `u -> v` means "if u is true, then v must be true".
- To force a literal `a` to be true, add `a or a`. It gives the single idea `!a -> a`.
- Node numbers: variable `i` true is `2*i`, false is `2*i+1`. The opposite of literal `u` is `u ^ 1`.
- There is **no answer exactly when** some variable `x` has `x` and `!x` in the same strongly connected component.
- Otherwise, make true the literal whose component comes **later** in topological order than its opposite.
- **Tarjan** ids run in reverse topological order: `x` is true when `comp[x] < comp[!x]`.
- **Kosaraju** ids run in topological order: `x` is true when `comp[x] > comp[!x]`.
- To model any rule on two items, list the **forbidden pairs of choices**. Each one is one clause.
- Cost: O(n + m) time and space for n variables and m clauses.
- With three literals in a clause (3-SAT), the problem is NP-complete, so no polynomial-time algorithm is known.

## How to recognize it

Ask these four questions. If all four answers are yes, think of 2-SAT.

1. Does each item have **exactly two** options (on or off, left or right, slot A or slot B)?
2. Must you choose one option for **every** item?
3. Can each rule be written as rules on **at most two** items each?
4. Must **all** rules hold, and does the question ask "is it possible?" or "give any valid choice"?

A strong hint is the size. With 20 items you can try all 2^20 choices. With 100,000 items you cannot, and 2-SAT still works.

| Words in the problem | What they tell you |
|---|---|
| "each ... can be placed in one of two ways" | One variable for each item |
| "either ... or ..." between two choices | A clause |
| "if A is chosen, then B must be chosen" | The edge `A -> B`, and its mirror `!B -> !A` |
| "A and B cannot both be chosen", "these two clash" | The clause `!A or !B` |
| "at least one of the two" | The clause `A or B` |
| "exactly one of the two", "they must differ" | Two clauses: `A or B` and `!A or !B` |
| "every person has two wishes, satisfy at least one of each" | One clause for each person |
| "pick one point from each pair, no two picked points too close" | A variable for each pair, a clause for each two points that are too close |
| "make the smallest distance as large as possible", two options each | [Binary search on the answer](../04-sorting-searching/07-binary-search-on-answer.md), with 2-SAT as the check |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| The only rules are "these two must differ" | [Bipartite check](05-cycle-detection-and-bipartite.md) | This is 2-coloring. A plain BFS or DFS is enough. |
| The only rules are "same" or "different" | [Union-Find](07-union-find.md) | Each rule works in both directions, so merging groups is enough (with a "same" and an "opposite" node per item). |
| Rules of the form "A before B" | [Topological sort](06-topological-sort.md) | You need an order, not a choice between two options. |
| Three or more options for each item | [Backtracking](../06-recursion-backtracking-greedy/04-backtracking-constraint-search.md) or [bitmask DP](../09-dynamic-programming/12-bitmask-dp.md) | If any two options may clash, the problem includes 3-coloring (neighbours get different colors out of three). So it is NP-hard: at least as hard as 3-SAT. |
| "at least one of these **three**" | Backtracking for small inputs, see [NP-hard problems](../06-recursion-backtracking-greedy/09-np-hard-and-approximation.md) | This is 3-SAT. |
| "choose as **few** true items as possible" | Small n search, or a special structure | With clauses `u or v` for graph edges, this is minimum vertex cover, which is NP-hard. |
| "satisfy as **many** rules as possible" | Small n search or approximation | This is MAX-2-SAT, which is NP-hard. |
| "**count** the valid choices" | DP, if the rules form a line or a tree, or n is small | Counting 2-SAT answers is hard in general (#P-complete). |
| A cost for each option, plus a non-negative penalty when two linked items differ | [Minimum cut](15-network-flow.md) | Nothing is forbidden. You pay for choices, and a cut finds the cheapest. |
| Two options for each position, rules only between neighbours, minimize a cost | [State machine DP](../09-dynamic-programming/10-state-machine-dp.md) | The rules form a line, so DP over the last choice works and can optimize. |

## 1. The idea in plain English

You order one pizza for your friends. Each topping is either **on** or **off**. There are three toppings: mushroom `m`, olive `o` and ham `h`. Each friend gives one rule with an "or" in it. The mark `!` means "not".

| Friend | Wish | Rule |
|---|---|---|
| Ana | "Give me mushroom or olive." | `m or o` |
| Ben | "No mushroom, or else add olive too." | `!m or o` |
| Cara | "Leave out the olive, or leave out the ham." | `!o or !h` |

Can you make everyone happy? Look at Ana's rule. **If** there is no mushroom, **then** there must be olive. That "if, then" step is the whole trick. Follow such steps and see where they lead:

- Suppose olive is off. Ana forces mushroom on. Ben then forces olive on. That is a contradiction, so **olive must be on**.
- Olive is on, so Cara forces **ham off**.
- Mushroom can be on or off.

So "olive only" and "mushroom and olive" are the two valid pizzas. 2-SAT does this chain of "if, then" steps for all variables at once.

### The words

- A **boolean variable** has the value true or false. Here: `m`, `o`, `h`.
- A **literal** is a variable or its opposite: `m`, `!m`.
- A **clause** is a group of literals joined by "or". It is true when at least one of them is true.
- A **formula** here is a list of clauses joined by "and". All of them must be true.
- An **assignment** gives a value to every variable. It **satisfies** the formula when every clause is true. A formula with such an assignment is **satisfiable**.
- **SAT** is short for satisfiability. The **2** means at most two literals in each clause.

The slow way tries all 2^n assignments and checks all m clauses for each (n variables, m clauses). That is O(2^n * m) time, which only works for small n.

## 2. The implication graph

The clause `a or b` says that `a` and `b` cannot both be false. So it gives two "if, then" facts:

```text
a or b      =      if !a then b      and      if !b then a
edges:             !a -> b                    !b -> a
```

An **implication** is such an "if, then" fact. The **implication graph** has one node for each literal, so 2n nodes, and two edges for each clause. You need **both** edges, because you do not know in advance which side will fail first.

| Clause | Edge 1 | Edge 2 |
|---|---|---|
| `m or o` | `!m -> o` | `!o -> m` |
| `!m or o` | `m -> o` | `!o -> !m` |
| `!o or !h` | `o -> !h` | `h -> !o` |

```mermaid
flowchart LR
    H["h"] --> NOL["!o"]
    NOL --> M["m"]
    NOL --> NM["!m"]
    M --> OL["o"]
    NM --> OL
    OL --> NH["!h"]
```

Read the graph like this: if you make a literal true, **every literal you can reach from it** must also be true.

- From `!o` you can reach `o`. So `!o` cannot be true, and olive is on.
- From `h` you can reach `!h`. So ham is off.
- From `m` or `!m` you cannot reach its opposite. Mushroom is free.

The graph also has a **mirror** property. Each clause adds `u -> v` together with `!v -> !u`. So if there is a path from `u` to `v`, there is also a path from `!v` to `!u`.

## 3. Solving with strongly connected components

A **strongly connected component** (SCC) is a group of nodes in a directed graph where every node can reach every other node, and no more nodes can join. [Strongly connected components](12-strongly-connected-components.md) teaches how to find them. Inside one SCC, all literals must have the **same** value, because each one forces all the others.

Now add a fourth friend to the pizza: "I want ham", which is the clause `h or h`. It adds the edge `!h -> h`. The graph already has a path `h -> ... -> !h`. So `h` and `!h` reach each other. They are in one SCC, they must be equal, and that is impossible. No pizza works.

**The rule:** a 2-SAT formula is satisfiable **exactly when** no variable `x` has `x` and `!x` in the same SCC.

**Direction 1: same SCC means no answer.** There are paths from `x` to `!x` and from `!x` to `x`. In a satisfying assignment, a true literal can only point to a true literal, because each edge comes from a clause that must hold. If `x` is true, the first path makes `!x` true. If `x` is false, the second path makes `x` true. Both are contradictions.

**Direction 2: different SCCs means there is an answer.** We prove it by building one.

### Recovering an assignment

Shrink each SCC to one node. The result has no cycles (it is called the **condensation**), so its nodes have a **topological order**: every edge goes from an earlier component to a later one, or stays inside one component. Let `pos(u)` be the position of the component of literal `u`.

**Make `u` true when `pos(u) > pos(!u)`.** In words: of the two opposite literals, pick the one that comes later. The positions differ, so exactly one of the two is picked.

Why the later one? If `x` can reach `!x` and not back, then `x` is earlier, and the rule correctly picks `!x`.

**Proof that no clause breaks.** A broken clause would give an edge `u -> v` with `u` true and `v` false. Its mirror edge `!v -> !u` exists too. Then:

```text
pos(u) <= pos(v)      edge u -> v
pos(v) <  pos(!v)     v is false
pos(!v) <= pos(!u)    edge !v -> !u
pos(!u) <  pos(u)     u is true
so pos(u) < pos(u)    impossible
```

On the pizza graph, one topological order is:

```text
position:   1     2     3     4     5     6
literal:    h     !o    m     !m    o     !h
```

| Variable | pos(true) | pos(false) | Value |
|---|---|---|---|
| m | 3 | 4 | false, because `m` comes first |
| o | 5 | 2 | true |
| h | 1 | 6 | false |

The answer is "olive only". Another valid order puts `!m` before `m`, and gives "mushroom and olive".

**The id direction depends on your SCC algorithm.**

| Algorithm | First component it numbers | Make `x` true when |
|---|---|---|
| Tarjan (used in P1) | a **sink** (last in topological order) | `comp[x] < comp[!x]` |
| Kosaraju (used in P2) | a **source** (first in topological order) | `comp[x] > comp[!x]` |

## 4. Modeling: turning rules into clauses

This is the real skill. The solver never changes. Only the clauses change.

**Step 1: pick the variables.** Find the items with two options. The options need not be "yes" and "no". For example, `x` true can mean "team x plays early", and `x` false "team x plays late".

**Step 2: write each rule as clauses.**

| Rule in words | Clauses |
|---|---|
| At least one of a, b | `a or b` |
| a must be true | `a or a` |
| a must be false | `!a or !a` |
| If a, then b | `!a or b` |
| Not both | `!a or !b` |
| Exactly one (they differ) | `a or b`, `!a or !b` |
| Both the same | `!a or b`, `a or !b` |
| At least two of a, b, c | `a or b`, `a or c`, `b or c` |

**When a rule is not in the table,** list the combinations of values that are **forbidden**. Each forbidden combination becomes one clause that says "a differs from that, or b differs from that". For example, forbidding "a true and b false" gives `!a or b`.

### At most one of k items

"At most one of a, b, c" is `!a or !b`, `!a or !c`, `!b or !c`. For k items this is k * (k - 1) / 2 clauses, which is too many when k is 100,000.

The fix is to add helper variables `p1 ... pk`. Each `pi` is a flag that must be on when one of the first i items is true. Let `xi` be item i.

```text
xi -> pi            for i = 1..k   using item i turns the flag on
p(i-1) -> pi        for i = 2..k   the flag stays on
p(i-1) -> !xi       for i = 2..k   once it is on, you cannot use item i
```

If two items `i < j` are both true, then the flag goes from `pi` up to `p(j-1)`, which forbids `xj`. If at most one item is true, set each flag to "is one of the first i items true?", and every rule holds. This uses about 3k implications. Add each one as a clause (`u -> v` is `!u or v`).

## 5. Solved problems

### P1. 2-SAT with Tarjan or Kosaraju (Classic, Hard)

**Problem:** You get n boolean variables and m clauses, each an "or" of two literals. Return false if no assignment satisfies every clause. Otherwise return true and one such assignment.

**Example:** For `(x0 or x1)`, `(!x0 or !x1)`, `(!x1 or x2)`, `(x1 or x2)`, one answer is `x0 = true, x1 = false, x2 = true`. The first two clauses say that `x0` and `x1` differ. The last two force `x2`, because one of `x1` and `!x1` is false.

**Pattern:** 2-SAT, Strongly connected components

**How to recognize it:** Every variable has two values, every clause has two literals, all clauses must hold, and any valid answer is accepted.

**Brute force:** Try all 2^n assignments and check every clause. O(2^n * m) time.

**Key idea:** Find the SCCs of the implication graph with Tarjan. Equal ids for `x` and `!x` mean no answer. Otherwise the literal with the smaller id is later in topological order, so it is true.

**Dry run:** each clause `a or b` adds the edge `!a -> b` and then `!b -> a`. The lists of outgoing edges are:

```text
x0  : !x1            !x0 : x1
x1  : !x0, x2        !x1 : x0, x2
x2  : (none)         !x2 : !x1, x1
```

Tarjan gives each node a discovery number `disc`. `low` is the smallest `disc` it finds of a node that is still on the stack. A node with `low = disc` closes a component.

| Step | What happens | Stack after | Component closed |
|---|---|---|---|
| 1 | Visit `x0` (disc 0), then `!x1` (disc 1) | `x0 !x1` | |
| 2 | `!x1 -> x0`, which is on the stack: low of `!x1` is 0 | `x0 !x1` | |
| 3 | `!x1 -> x2` (disc 2). `x2` has no edges, so low = disc = 2 | `x0 !x1` | 0: `{x2}` |
| 4 | `!x1` ends with low 0. `x0` has low 0 = disc 0 | empty | 1: `{x0, !x1}` |
| 5 | Visit `!x0` (disc 3), then `x1` (disc 4) | `!x0 x1` | |
| 6 | `x1 -> !x0`, which is on the stack: low of `x1` is 3. `x2` is closed: ignore | `!x0 x1` | |
| 7 | `!x0` has low 3 = disc 3 | empty | 2: `{!x0, x1}` |
| 8 | Visit `!x2` (disc 5). Both its edges go to closed components | empty | 3: `{!x2}` |

| Variable | comp of true | comp of false | `comp[true] < comp[false]`? |
|---|---|---|---|
| x0 | 1 | 2 | yes, so true |
| x1 | 2 | 1 | no, so false |
| x2 | 0 | 3 | yes, so true |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// A literal is a node number: variable i is node 2*i when true and node 2*i+1 when false.
class TwoSat {
public:
    explicit TwoSat(int variables) : n(variables), graph(2 * variables) {}

    static int isTrue(int i) { return 2 * i; }
    static int isFalse(int i) { return 2 * i + 1; }

    // Adds the clause (a or b). a and b are literals, and u ^ 1 is the opposite of u.
    void addOr(int a, int b) {
        graph[a ^ 1].push_back(b);  // if a fails, b must hold
        graph[b ^ 1].push_back(a);  // if b fails, a must hold
    }

    // Returns false if there is no answer. Only after true does value hold an answer.
    bool solve(vector<bool>& value) {
        disc.assign(2 * n, -1);
        low.assign(2 * n, 0);
        comp.assign(2 * n, -1);
        open.clear();
        timer = components = 0;
        for (int u = 0; u < 2 * n; u++)
            if (disc[u] == -1) tarjan(u);

        value.assign(n, false);
        for (int i = 0; i < n; i++) {
            int t = comp[isTrue(i)], f = comp[isFalse(i)];
            if (t == f) return false;  // x forces !x, and !x forces x
            value[i] = t < f;          // Tarjan numbers sinks first: smaller id means later
        }
        return true;
    }

private:
    void tarjan(int u) {
        disc[u] = low[u] = timer++;
        open.push_back(u);
        for (int v : graph[u]) {
            if (disc[v] == -1) {
                tarjan(v);
                low[u] = min(low[u], low[v]);
            } else if (comp[v] == -1) {  // seen but not closed, so v is still on the stack
                low[u] = min(low[u], disc[v]);
            }
        }
        if (low[u] != disc[u]) return;  // u reaches an older open node, so they share an SCC
        int v;
        do {
            v = open.back();
            open.pop_back();
            comp[v] = components;
        } while (v != u);
        components++;
    }

    int n;
    vector<vector<int>> graph;
    vector<int> disc, low, comp, open;
    int timer = 0, components = 0;
};

using Clause = array<int, 2>;

bool satisfies(const vector<Clause>& clauses, const vector<bool>& value) {
    auto holds = [&](int u) { return value[u / 2] == (u % 2 == 0); };
    for (const Clause& c : clauses)
        if (!holds(c[0]) && !holds(c[1])) return false;
    return true;
}

bool run(int n, const vector<Clause>& clauses, vector<bool>& value) {
    TwoSat solver(n);
    for (const Clause& c : clauses) solver.addOr(c[0], c[1]);
    return solver.solve(value);
}

bool bruteForce(int n, const vector<Clause>& clauses) {
    for (int mask = 0; mask < (1 << n); mask++) {
        vector<bool> value(n);
        for (int i = 0; i < n; i++) value[i] = (mask >> i) & 1;
        if (satisfies(clauses, value)) return true;
    }
    return false;
}

int main() {
    auto T = TwoSat::isTrue;
    auto F = TwoSat::isFalse;
    vector<bool> value;

    vector<Clause> example = {{T(0), T(1)}, {F(0), F(1)}, {F(1), T(2)}, {T(1), T(2)}};
    assert(run(3, example, value));
    assert((value == vector<bool>{true, false, true}));  // the answer from the dry run

    assert(run(0, {}, value) && value.empty());             // nothing to choose
    assert(run(1, {{F(0), F(0)}}, value) && !value[0]);     // x0 forced to false
    assert(!run(1, {{T(0), T(0)}, {F(0), F(0)}}, value));   // forced both ways

    // All four value pairs of x0, x1 are forbidden.
    assert(!run(2, {{T(0), T(1)}, {T(0), F(1)}, {F(0), T(1)}, {F(0), F(1)}}, value));

    // Tricky: x0 leads to !x0, but not back. That only means x0 is false.
    assert(run(2, {{F(0), T(1)}, {F(0), F(1)}}, value) && !value[0]);

    // Random formulas against brute force.
    mt19937 rng(12345);
    int solvable = 0, impossible = 0;
    for (int round = 0; round < 3000; round++) {
        int n = 1 + rng() % 6;
        vector<Clause> clauses(rng() % 15);
        for (Clause& c : clauses) c = {int(rng() % (2 * n)), int(rng() % (2 * n))};
        bool found = run(n, clauses, value);
        assert(found == bruteForce(n, clauses));
        if (found) assert(satisfies(clauses, value));
        (found ? solvable : impossible)++;
    }
    assert(solvable > 0 && impossible > 0);  // the test reached both outcomes
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + m) time. The graph has 2n nodes and at most 2m edges, and Tarjan touches each node and edge once. O(n + m) space for the graph, the arrays and a recursion stack up to 2n deep.

**Edge cases:** no clauses; a clause with the same literal twice (a forced value); `x or !x` (always true, it only adds self-loops); duplicate clauses.

**Follow-up:** "What if n is one million?" A long chain of implications can overflow the recursion stack. Use an SCC pass with your own stack, like the Kosaraju code in P2, with its `>` rule.

### P2. Assign a binary choice to each team with conflicts (Classic, Hard)

**Problem:** There is one playing field. Each of n teams offers two time slots `[start, end)` with `start < end`, and you must give every team one of its two slots. No two chosen slots may overlap (touching ends are fine). Return the choices, or report that it is impossible.

**Example:** The answer for these teams is `{1, 0, 1}`: the second slot, the first, then the second.

| Team | Slot 0 | Slot 1 |
|---|---|---|
| 0 | `[1, 4)` | `[6, 9)` |
| 1 | `[3, 5)` | `[8, 10)` |
| 2 | `[2, 7)` | `[9, 11)` |

**Pattern:** 2-SAT, Strongly connected components

**How to recognize it:** "Each team has two options" gives one variable per team. "These two cannot both happen" is a clash between two literals. Every team needs a slot, and any valid schedule is accepted.

**Brute force:** Try all 2^n choices and compare all pairs of chosen slots. O(2^n * n^2) time.

**Key idea:** Call the literal "team i uses slot p" node `2*i + p`. Its opposite, "team i uses the other slot", is `(2*i + p) ^ 1`. Compare every slot of one team with every slot of another. If slot p of team i overlaps slot q of team j, add the clause "not both": taking p forces j to its other slot, and taking q forces i to its other slot.

**Dry run:** write `2A` for "team 2 uses slot 0" and `2B` for "team 2 uses slot 1".

| Overlapping pair | Edges added |
|---|---|
| 0A, 1A | `0A -> 1B`, `1A -> 0B` |
| 0B, 1B | `0B -> 1A`, `1B -> 0A` |
| 0A, 2A | `0A -> 2B`, `2A -> 0B` |
| 0B, 2A | `0B -> 2B`, `2A -> 0A` |
| 1A, 2A | `1A -> 2B`, `2A -> 1B` |
| 1B, 2B | `1B -> 2A`, `2B -> 1A` |

There is a path `2A -> 0B -> 2B`, so team 2 cannot use slot 0. The graph has two SCCs, with edges only from the first to the second:

```text
{ 0A, 1B, 2A }  ----->  { 0B, 1A, 2B }
earlier: all false      later: all true
```

So team 0 takes slot 1, team 1 takes slot 0, and team 2 takes slot 1.

This solution uses **Kosaraju** with explicit stacks, so deep graphs are safe. The first pass lists nodes in the order they finish. The second pass walks the reversed graph, starting from the node that finished last.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Slot {
    int start, end;  // half open [start, end), with start < end
};

bool overlap(const Slot& a, const Slot& b) { return a.start < b.end && b.start < a.end; }

// Iterative Kosaraju. Component ids follow topological order: a source gets id 0.
vector<int> componentIds(const vector<vector<int>>& graph) {
    int n = (int)graph.size();
    vector<vector<int>> backward(n);
    for (int u = 0; u < n; u++)
        for (int v : graph[u]) backward[v].push_back(u);

    vector<int> order;
    vector<bool> seen(n, false);
    vector<pair<int, int>> frames;  // (node, index of its next edge)
    for (int s = 0; s < n; s++) {
        if (seen[s]) continue;
        seen[s] = true;
        frames.push_back({s, 0});
        while (!frames.empty()) {
            int u = frames.back().first;
            int edge = frames.back().second++;
            if (edge == (int)graph[u].size()) {
                order.push_back(u);  // all edges of u are done, so u finishes now
                frames.pop_back();
            } else if (!seen[graph[u][edge]]) {
                seen[graph[u][edge]] = true;
                frames.push_back({graph[u][edge], 0});
            }
        }
    }

    vector<int> comp(n, -1);
    int count = 0;
    for (int k = n - 1; k >= 0; k--) {
        if (comp[order[k]] != -1) continue;
        vector<int> todo = {order[k]};
        comp[order[k]] = count;
        while (!todo.empty()) {
            int u = todo.back();
            todo.pop_back();
            for (int v : backward[u])
                if (comp[v] == -1) {
                    comp[v] = count;
                    todo.push_back(v);
                }
        }
        count++;
    }
    return comp;
}

// Node 2*i+p means "team i uses slot p". Node (2*i+p)^1 means "team i uses the other slot".
bool chooseSlots(const vector<array<Slot, 2>>& teams, vector<int>& choice) {
    int n = (int)teams.size();
    vector<vector<int>> graph(2 * n);
    for (int i = 0; i < n; i++)
        for (int j = i + 1; j < n; j++)
            for (int p = 0; p < 2; p++)
                for (int q = 0; q < 2; q++) {
                    if (!overlap(teams[i][p], teams[j][q])) continue;
                    int a = 2 * i + p, b = 2 * j + q;
                    graph[a].push_back(b ^ 1);  // i takes p, so j must switch
                    graph[b].push_back(a ^ 1);  // j takes q, so i must switch
                }

    vector<int> comp = componentIds(graph);
    choice.assign(n, 0);
    for (int i = 0; i < n; i++) {
        if (comp[2 * i] == comp[2 * i + 1]) return false;
        choice[i] = comp[2 * i] > comp[2 * i + 1] ? 0 : 1;  // Kosaraju: larger id means later
    }
    return true;
}

bool isValid(const vector<array<Slot, 2>>& teams, const vector<int>& choice) {
    for (int i = 0; i < (int)teams.size(); i++)
        for (int j = i + 1; j < (int)teams.size(); j++)
            if (overlap(teams[i][choice[i]], teams[j][choice[j]])) return false;
    return true;
}

int main() {
    vector<int> choice;
    vector<array<Slot, 2>> example = {{{{1, 4}, {6, 9}}}, {{{3, 5}, {8, 10}}}, {{{2, 7}, {9, 11}}}};
    assert(chooseSlots(example, choice));
    assert((choice == vector<int>{1, 0, 1}));

    assert(chooseSlots({}, choice) && choice.empty());  // no teams

    // Touching ends do not overlap.
    assert(chooseSlots({{{{0, 2}, {0, 2}}}, {{{2, 4}, {2, 4}}}}, choice));

    // Tricky: any two of these teams fit, but three teams cannot share two slots.
    array<Slot, 2> same = {{{0, 1}, {2, 3}}};
    assert(chooseSlots({same, same}, choice) && choice[0] != choice[1]);
    assert(!chooseSlots({same, same, same}, choice));

    mt19937 rng(7);
    for (int round = 0; round < 3000; round++) {
        int n = 1 + rng() % 6;
        vector<array<Slot, 2>> teams(n);
        for (auto& team : teams)
            for (Slot& slot : team) {
                slot.start = rng() % 12;
                slot.end = slot.start + 1 + rng() % 4;
            }
        bool possible = false;
        for (int mask = 0; mask < (1 << n); mask++) {
            vector<int> attempt(n);
            for (int i = 0; i < n; i++) attempt[i] = (mask >> i) & 1;
            possible = possible || isValid(teams, attempt);
        }
        assert(chooseSlots(teams, choice) == possible);
        if (possible) assert(isValid(teams, choice));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time. There are about n^2 / 2 pairs of teams with 4 slot pairs each, so up to O(n^2) edges, and Kosaraju is linear in nodes plus edges. O(n^2) space for the two graphs.

**Edge cases:** a team whose two slots are equal; slots that only touch; the two slots of one team overlapping each other, which is fine because only one is used.

**Follow-up:** "What if each team offers three slots?" The method breaks: "not this slot" no longer says which slot to take. And if clashes are listed freely instead of coming from times, three options include 3-coloring, which is NP-hard.

## Common pitfalls

1. **Only one edge per clause.** Adding `!a -> b` without `!b -> a` loses facts and breaks the assignment rule. Always add both.
2. **Reading "x reaches !x" as impossible.** It only means `x` is false. There is no answer only when the paths go **both** ways.
3. **Flipping the assignment rule.** Tarjan uses `comp[x] < comp[!x]`, Kosaraju uses `comp[x] > comp[!x]`. Check your answer against all clauses in a test.
4. **Forcing a value the wrong way.** "a must be true" is `addOr(a, a)`, which gives `!a -> a`. The edge `a -> !a` forces the opposite.
5. **Broken node numbers.** `u ^ 1` gives the opposite only when variable `i` uses `2*i` and `2*i+1`. With 1-based input, subtract 1 first.
6. **Setting values one by one and ignoring the edges.** Making `x` true also makes everything reachable from it true. Use the component rule.
7. **Too many clauses.** All pairs in a group of 100,000 items is about 5 billion clauses. Use the helper variables from section 4.

## Practice list

These train the pieces around 2-SAT: two-sided choices, clashes and cycles.

- [ ] [Is Graph Bipartite](https://leetcode.com/problems/is-graph-bipartite/) (LeetCode 785, Medium): every edge means "these two differ".
- [ ] [Possible Bipartition](https://leetcode.com/problems/possible-bipartition/) (LeetCode 886, Medium): two groups, dislikes are clashes.
- [ ] [Satisfiability of Equality Equations](https://leetcode.com/problems/satisfiability-of-equality-equations/) (LeetCode 990, Medium): merge the equal pairs, then check the unequal ones.
- [ ] [Find Eventual Safe States](https://leetcode.com/problems/find-eventual-safe-states/) (LeetCode 802, Medium): a node is unsafe when it can reach a cycle.
- [ ] [Minimum Swaps To Make Sequences Increasing](https://leetcode.com/problems/minimum-swaps-to-make-sequences-increasing/) (LeetCode 801, Hard): a lookalike: binary choices in a line with a cost, so use DP.
- [ ] [Longest Cycle in a Graph](https://leetcode.com/problems/longest-cycle-in-a-graph/) (LeetCode 2360, Hard): one out-edge at most, so each SCC of two or more nodes is one cycle.

## Interview questions

<details>
<summary><strong>Q1. Why does one clause become two edges?</strong></summary>

`a or b` fails only when both are false. So if `a` is false, `b` must be true, and if `b` is false, `a` must be true. These are the edges `!a -> b` and `!b -> a`.

</details>

<details>
<summary><strong>Q2. When is there no answer, and why?</strong></summary>

Exactly when some `x` and `!x` are in one SCC. Then each forces the other, so neither value works. If no variable is like that, picking the literal that is later in topological order satisfies every clause.

</details>

<details>
<summary><strong>Q3. Why is 2-SAT easy when 3-SAT is hard?</strong></summary>

In a clause of two, one false literal forces the other, so the consequences form a simple graph. In a clause of three, one false literal still leaves a choice of two, so there is no single edge to follow. 3-SAT is NP-complete.

</details>

<details>
<summary><strong>Q4. How do you get the lexicographically smallest answer, with false before true?</strong></summary>

Fix the variables in order. Try false, and follow all edges from that literal with a DFS, respecting the values already fixed. If no variable is forced both ways, keep those values; otherwise do the same with true. If both fail, there is no answer. A successful step never needs undoing, because every clause that touches a fixed variable is already satisfied. The total time is O(n * (n + m)).

</details>
