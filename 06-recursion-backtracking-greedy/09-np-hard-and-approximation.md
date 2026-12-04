# NP-Hard Problems and Approximation

> **Level:** Advanced · **Priority:** T3 · **Time:** 180 min · **Read first:** [Constraints tell you the algorithm](../01-pattern-recognition/02-constraints-tell-you-the-algorithm.md), [Meet in the middle](08-meet-in-the-middle.md) · **Next:** [Binary trees from zero](../07-trees/01-binary-tree-from-zero.md)

Some problems have no known fast exact algorithm. This chapter teaches you to spot them, to say so with the right words, and to choose what to do next.

## Quick revision

- A **polynomial** time algorithm runs in O(n^c) for a fixed number c. O(n log n) and O(n^3) count. O(2^n) and O(n!) do not.
- **P:** yes or no questions that you can **solve** in polynomial time.
- **NP:** yes or no questions where a "yes" answer comes with a proof that you can **check** in polynomial time. NP does not mean "not polynomial".
- **NP-hard:** at least as hard as every problem in NP. **NP-complete:** NP-hard and also in NP.
- If one NP-complete problem has a polynomial algorithm, then P = NP. Nobody knows if P = NP. Most experts believe it is not.
- To prove that your problem X is hard, reduce a **known hard problem to X**, not X to the known problem.
- Four ways to attack: **exact search** (tiny n), **pseudo-polynomial DP** (small numbers), **approximation** (a proven bound), **heuristic** (no bound). Check for **special structure** first.
- O(nW) knapsack is **pseudo-polynomial**: it is polynomial in the value W, not in the number of digits of W.
- **Vertex cover:** take both ends of every uncovered edge. At most 2 times the optimum.
- **Set cover:** take the set that covers the most new elements. At most about ln n times the optimum.
- **Metric TSP:** build an MST, visit in preorder. At most 2 times the optimum. It needs the triangle inequality.
- **Bin packing:** sort from large to small, use the first bin with room. At most 11/9 * optimum + 6/9 bins.
- **Ski rental:** with price B and rent 1, rent for B - 1 days and buy on day B. At most 2 - 1/B times the best cost in hindsight.
- On LeetCode, an approximation gets "Wrong Answer". Small limits there ask for **exact** exponential search.

## How to recognize it

Ask these questions before you search for a clever fast algorithm.

1. Must you pick the best **subset, order or grouping** out of exponentially many?
2. Does every greedy rule you try have a small counter-example?
3. Does it match a famous hard problem in the table below?
4. Is the special structure that would make it easy **missing**? (The input is not a tree, a DAG, a bipartite graph or a line of intervals, and the group size is not 1 or 2.)
5. Are some limits suspiciously small, such as `n <= 16`, or are the numbers small?

If the answers are mostly yes, stop looking for O(n log n). Go to [section 3](#3-what-to-do-when-you-meet-one).

These questions give you a strong suspicion, not a proof. A proof needs a reduction (section 2).

| Words or limits in the problem | The hard problem behind them | Try |
|---|---|---|
| "split into two equal teams", "a subset with sum T" | Partition, subset sum (hard when the numbers are huge) | [LeetCode 416](https://leetcode.com/problems/partition-equal-subset-sum/) |
| "best profit within a budget" | 0/1 knapsack | [0/1 knapsack](../09-dynamic-programming/04-zero-one-knapsack.md) |
| "fewest boxes or sessions, each with a capacity" | Bin packing | [LeetCode 1986](https://leetcode.com/problems/minimum-number-of-work-sessions-to-finish-the-tasks/) |
| "give jobs to k workers, minimize the largest load" | Scheduling on k machines | [LeetCode 2305](https://leetcode.com/problems/fair-distribution-of-cookies/) |
| "each order comes from **one** value or supplier", at most 10 orders | Bin packing with unequal bins | P6 |
| "smallest team with all the skills" | Set cover | [LeetCode 1125](https://leetcode.com/problems/smallest-sufficient-team/) |
| "fewest guards to watch every corridor" | Vertex cover | P2 |
| "largest group of friends", "most guests with no feuding pair" | Maximum clique, maximum independent set | [Backtracking](04-backtracking-constraint-search.md) |
| "fewest exam slots", "enemies apart in 3 or more teams" | Graph coloring | [Backtracking](04-backtracking-constraint-search.md) |
| "shortest walk that sees every room", "cheapest round trip" | Hamiltonian path, travelling salesman (TSP) | [LeetCode 847](https://leetcode.com/problems/shortest-path-visiting-all-nodes/) |
| "shortest string that contains all the words" | Shortest superstring: words are cities, and `abc` then `bcd` costs 1 new letter | [LeetCode 943](https://leetcode.com/problems/find-the-shortest-superstring/) |
| `n` at most about 20, or about 40 | Exponential exact search is intended | [Section 3](#3-what-to-do-when-you-meet-one) |
| `n <= 100`, `target <= 10^4` | The numbers are small | Pseudo-polynomial DP |
| "an answer within 2 times the best is accepted" | Approximation algorithm | P2, P3, P5 |
| "you do not know the future", "decide now, no undo" | Online algorithm | P1 |

**Not this pattern if** you have the **easy twin** of a hard problem. A small change of wording moves a problem from P to NP-hard, so this table is worth memorizing.

| You see (easy) | Use instead | Why it is easy | Its hard twin |
|---|---|---|---|
| Shortest path, non-negative weights | [Dijkstra](../08-graphs/08-dijkstra.md) | A shortest path is built from shortest paths | Longest path with no repeated vertex |
| Use every **edge** exactly once | [Euler paths](../08-graphs/14-euler-and-hamiltonian-paths.md) | Degrees and connectivity decide it | Visit every **vertex** exactly once |
| Split into **2** groups with enemies apart | [Bipartite check](../08-graphs/05-cycle-detection-and-bipartite.md) | The first color forces all the others | **3** or more groups |
| Logic clauses with at most **2** items | [2-SAT](../08-graphs/17-two-sat.md) | Each choice forces other choices, as edges of a graph | 3 items per clause |
| Connect all cities with the least cable | [Minimum spanning tree](../08-graphs/11-minimum-spanning-tree.md) | The cheapest edge between two parts is always safe | One round trip (TSP) |
| One worker per job | [Bipartite matching](../08-graphs/16-bipartite-matching.md) | Augmenting paths find the optimum | Matching **triples** from three groups |
| At most **2** items in each boat | [Two pointers](../05-core-patterns/01-two-pointers-opposite-ends.md) | Try the heaviest with the lightest | Any number per boat (bin packing) |
| Split an array into k **contiguous** parts | [Binary search on the answer](../04-sorting-searching/07-binary-search-on-answer.md) | The order is fixed, so a greedy can check a limit | Any item may join any part |
| You may take **fractions** of items | [Greedy classics](07-greedy-classics.md) | Take the best value per weight first | Whole items only (0/1 knapsack) |
| The smallest cut of a graph | [Network flow](../08-graphs/15-network-flow.md) | It equals the maximum flow | The **largest** cut |
| Best set with no two adjacent, on a **tree** | [Tree DP](../09-dynamic-programming/11-tree-dp.md) | Subtrees do not affect each other | The same on a general graph |

## 1. The idea in plain English

Think of a large jigsaw puzzle. Someone shows you the finished picture. You can **check** it in a minute. **Solving** it from a pile of pieces may take days.

Here is the same gap with numbers. This problem is **subset sum**: does some group of these numbers add up to 9?

```text
nums = [3, 34, 4, 12, 5, 2]    target = 9
answer: yes, because 4 + 5 = 9
```

Checking the answer `{4, 5}` is one addition. Finding it by brute force means trying up to 2^6 = 64 subsets. With 100 numbers there are 2^100 subsets, far too many for any computer.

### The four words

An algorithm is **polynomial** when its time is O(n^c) for a fixed c, where n is the size of the input. By tradition, polynomial means "efficient". A **decision problem** is a problem whose answer is yes or no.

| Class | Plain meaning | Examples |
|---|---|---|
| **P** | Decision problems that can be **solved** in polynomial time | "Is there a path from a to b with at most L edges?" |
| **NP** | Decision problems where every "yes" has a proof that can be **checked** in polynomial time | Subset sum, and also everything in P |
| **NP-hard** | At least as hard as **every** problem in NP | Subset sum, TSP, the halting problem |
| **NP-complete** | NP-hard **and** inside NP: the hardest problems in NP | Subset sum, the yes or no form of TSP |

This picture assumes that P and NP are different, which is not proven:

```text
easier ------------------------------------------------------> harder

|<------------------- NP ------------------->|
|<--- P --->|           |<-- NP-complete --->|
                        |<------------------ NP-hard ---------------->
```

Three facts to say correctly:

- NP stands for "nondeterministic polynomial". It does **not** stand for "not polynomial". Every problem in P is also in NP.
- NP-hard is about the **worst case**. Many single inputs of a hard problem are easy.
- Nobody has proved that NP-complete problems need exponential time. We only know that one polynomial algorithm for one NP-complete problem would solve all of NP.

### Certificates and co-NP

A **certificate** is the proof for a "yes" answer. For subset sum it is the subset. For "is there a tour of length at most L?" it is the order of the cities.

**co-NP** is the mirror class: every "**no**" answer has a certificate that is quick to check. "Is this formula false for **every** input?" is in co-NP, because one input that makes it true proves "no". Nobody knows a short proof for its "yes" answers. Most experts believe that NP and co-NP are different.

### Decision and optimization

Take vertex cover, a set of vertices that touches every edge. The **decision** form asks: is there a cover with at most k vertices? The **optimization** form asks for the size of the smallest one.

The classes P, NP and NP-complete contain decision problems only. So an optimization problem is called **NP-hard**, not NP-complete. The two forms are close. If you can answer the decision form fast, [binary search on k](../04-sorting-searching/07-binary-search-on-answer.md) gives you the optimum with few calls.

### Cook-Levin: the first hard problem

**SAT** asks: can you set true or false variables so that a given logic formula becomes true? The **Cook-Levin theorem** says that SAT is NP-complete. You can quote it without proof. Reductions then prove that other problems are hard.

### The halting problem

Can one program decide, for **every** program and input, whether it will stop? No. Suppose that `halts(p, x)` existed. Write a program `trap(p)` that loops forever if `halts(p, p)` is true, and stops otherwise. Now run `trap(trap)`. If `halts` says it stops, it loops. If `halts` says it loops, it stops. Both are wrong, so `halts` cannot exist.

This problem is **undecidable**: no algorithm solves it, however slow. NP problems can all be solved, by trying every certificate.

## 2. Reductions

A **reduction** from problem A to problem B is a fast (polynomial) way to turn any input of A into an input of B with the same yes or no answer. Then a fast solver for B gives a fast solver for A. So **B is at least as hard as A**.

Think of translation. If you can translate every French question into English, an English expert can answer French questions.

### One small example: independent set and vertex cover

An **independent set** is a set of vertices with no edge between any two of them.

```text
0 --- 1
|     |
2 --- 3 --- 4 --- 5

vertex cover:     {0, 3, 4}   every edge touches one of these
independent set:  {1, 2, 5}   exactly the other vertices
```

A set S is independent **exactly when** no edge has both ends in S. That is the same as saying that every edge has an end outside S. And that says the vertices outside S form a vertex cover. Each step works in both directions.

So a graph with n vertices has an independent set of size at least k **exactly when** it has a vertex cover of size at most n - k. The reduction is one line: keep the graph and replace k with n - k.

### The classic chain

To prove that your problem X is NP-hard, start from a known hard problem and reduce it **to X**.

```mermaid
flowchart LR
    SAT["SAT"] --> S3["3-SAT"] --> CL["Clique"] --> IS["Independent set"] --> VC["Vertex cover"] --> HC["Hamiltonian cycle"] --> TSP["TSP"]
```

| Step | The new problem | Idea of the reduction |
|---|---|---|
| Start | **SAT:** a formula that is an AND of clauses. A clause is an OR of variables or their negations | Cook-Levin: NP-complete |
| SAT to 3-SAT | **3-SAT:** at most 3 items per clause | Split a long clause with a new variable t: `(a or b or c or d)` becomes `(a or b or t) and (not t or c or d)` |
| 3-SAT to clique | **Clique:** k vertices that are all connected to each other | One vertex for each item in each clause. Connect two from different clauses unless one is x and the other is not x. Ask for k = number of clauses |
| Clique to independent set | No two chosen vertices connected | Take the **complement graph**: it has an edge exactly where the old graph has none |
| Independent set to vertex cover | Touch every edge | Shown above: take the other vertices |
| Vertex cover to Hamiltonian cycle | A cycle through every vertex exactly once | Replace each edge with a small fixed subgraph, and add k "selector" vertices |
| Hamiltonian cycle to TSP | Cheapest round trip through all cities | Give each real edge cost 1 and each missing edge cost 2. A tour of cost n exists exactly when there is a Hamiltonian cycle |

A tiny case of the clique step: take `(x or y) and (not x or y)`. The `x` of clause 1 and the `not x` of clause 2 are not connected. The two `y` vertices are connected. That is a clique of size 2, and it says: set y to true.

The last step uses only the costs 1 and 2. Such costs obey the triangle inequality (a detour is never shorter than the direct step), so even **metric** TSP (see P5) is NP-hard.

## 3. What to do when you meet one

```mermaid
flowchart TD
    A["The problem looks NP-hard"] --> B{"Does a special structure make it easy: tree, DAG, bipartite, intervals?"}
    B -- yes --> C["Use the polynomial algorithm for that structure"]
    B -- no --> D{"Is n tiny?"}
    D -- yes --> E["Exact search"]
    D -- no --> F{"Small numbers, and only weakly NP-hard?"}
    F -- yes --> G["Pseudo-polynomial DP"]
    F -- no --> H{"Do you need a proven bound?"}
    H -- yes --> I["Approximation algorithm"]
    H -- no --> J["Heuristic"]
```

Check that the structure really helps. Hamiltonian cycle stays NP-hard on bipartite graphs.

### Exact search for small n

| Method | Time | Usual limit |
|---|---|---|
| Try every order | O(n! * n) | n about 10 |
| Try every subset | O(2^n * n) | n about 20 |
| TSP with [bitmask DP](../09-dynamic-programming/12-bitmask-dp.md) | O(2^n * n^2) | n about 18 |
| Every subset of every subset | O(3^n) | n about 15 |
| [Meet in the middle](08-meet-in-the-middle.md) | O(2^(n/2) * n) | n about 40 |

[Backtracking](04-backtracking-constraint-search.md) with pruning often goes much further than these limits suggest. **Branch and bound** is backtracking that drops a branch when even its most hopeful result cannot beat the best answer found so far.

Sometimes the **answer** is small, even when n is large. To find a vertex cover of size at most k, pick an uncovered edge and try each of its two ends. That is O(2^k * E) for E edges. The test code of [P2](#p2-vertex-cover-2-approximation-classic-medium) does this.

### Pseudo-polynomial DP for small numbers

For subset sum, a [knapsack table](../09-dynamic-programming/04-zero-one-knapsack.md) answers "which sums can I reach?" in O(n * T) time, where T is the target. Knapsack with capacity W takes O(n * W). Is that polynomial? No. The input does not contain W items. It contains the **digits** of W.

| W | Bits needed to write W | Table cells for each item |
|---|---|---|
| about 1,000 | 10 | about 1,000 |
| about 1,000,000 | 20 | about 1,000,000 |
| about 10^12 | 40 | about 10^12, too many |

Each extra bit adds one symbol to the input and **doubles** the work. That is exponential in the input length. A running time that is polynomial in the **values** is called **pseudo-polynomial**.

- **Weakly** NP-hard problems have such an algorithm: subset sum, partition, knapsack.
- **Strongly** NP-hard problems stay hard even when all numbers are small: TSP, bin packing when the number of bins is part of the input. They have no pseudo-polynomial algorithm unless P = NP.

### Approximation or heuristic

An **approximation algorithm** is fast and comes with a proof such as "never worse than 2 times the optimum". A **heuristic** is a rule that often works well but promises nothing.

Common heuristics are a plain greedy, **local search** (make small changes while they improve the answer, as in 2-opt in P5), random restarts and simulated annealing, which sometimes accepts a worse step to escape a dead end. See [randomized algorithms](../11-math-geometry-games/06-randomized-algorithms.md).

**What to say in an interview:** "This contains set cover, which is NP-hard, so I do not expect a polynomial exact algorithm. There are at most 16 skills, so I can do an exact DP over subsets of skills. If the input were large, I would use the greedy rule and accept a ln n factor."

## 4. Approximation ratio and FPTAS

An algorithm for a **minimization** problem has **approximation ratio** r if, on **every** input, its answer is at most r times the optimum. For maximization, its answer is at least 1/r of the optimum. Ratio 1 means exact.

You rarely know the optimum. So the proof compares both sides with something you can compute, a **bound**. For a minimization:

```text
lower bound  <=  optimum  <=  your answer  <=  r * lower bound
```

| Problem | What a polynomial algorithm can promise |
|---|---|
| Vertex cover | 2. Nobody knows a better constant |
| Set cover | about ln n, and doing much better is NP-hard |
| Metric TSP | 2 with an MST, 1.5 with Christofides |
| TSP with any distances | no constant ratio, unless P = NP |
| Bin packing | no ratio below 3/2 without an added constant, unless P = NP |
| 0/1 knapsack | as close to 1 as you like (FPTAS) |

A **PTAS** is a family of algorithms: for every error eps > 0 it gets within a factor of 1 + eps of the optimum, in time polynomial in n for that fixed eps. A time like O(n^(1/eps)) is allowed. An **FPTAS** (fully polynomial) must be polynomial in both n and 1/eps.

### FPTAS for knapsack

The knapsack table can also be indexed by **value**: "what is the smallest weight that reaches value s?". It is slow when values are huge. So measure values in coarse units: `unit = eps * maxValue / n`, and round every value down.

Example with `eps = 0.5`, values `[79, 59, 120]`, weights `[1, 1, 2]` and capacity 2. The unit is 20, so the rounded values are `[3, 2, 6]`. The rounded table prefers 6 to 3 + 2 and returns 120. The true best is 79 + 59 = 138. The answer is worse, but well above half of 138.

Why the bound holds: each item loses less than one unit, so a set loses less than n * unit = eps * maxValue. The optimum is at least maxValue, because one item that fits is a valid choice. So the loss is less than eps * optimum. Each rounded value is at most n / eps, so the table has at most about n^2 / eps entries, and the time is O(n^3 / eps). (Drop items that do not fit before you take maxValue. If the unit comes out below 1, use 1, which means no rounding.)

## 5. Two graph examples

### K-centers: a 2-approximation

Choose k of the points as centers, say for k fire stations, so that the **farthest** point from its nearest center is as close as possible. This is NP-hard. The greedy: take any point, then keep adding the point that is **farthest** from all current centers, until you have k.

```text
points on a line:  0 1 2 . . . . . 8 9 10      k = 2
greedy:   centers 0 and 10, the worst point is 2 or 8, radius 2
optimum:  centers 1 and 9, radius 1
```

Why at most 2 times, for distances that obey the triangle inequality: let r be the greedy radius and p a point at distance r. The k centers plus p are k + 1 points, and every two of them are at least r apart, because each center was the farthest point when it was picked, and that farthest distance only shrinks. The optimum has only k centers, so two of these points share one. If the optimal radius is R, those two are at most 2R apart. So r <= 2R. The method takes O(n * k) time if each new center updates every point's nearest distance.

### Two cliques: a bipartite check in disguise

Can all vertices be split into **two** cliques? A clique is a group where every pair is connected. Two vertices that are **not** connected must go to different groups. So build the **complement graph** and check that it is [bipartite](../08-graphs/05-cycle-detection-and-bipartite.md), in O(n^2) time.

```text
graph: the path 0 - 1 - 2 - 3
complement edges: 0-2, 0-3, 1-3
2-coloring of the complement: {0, 1} and {2, 3}, and both are cliques in the graph
```

The test is right for both yes and no, because a valid split and a 2-coloring of the complement are the same thing. With three cliques it becomes 3-coloring, which is NP-hard.

## 6. Linear programming and duality

A **linear program** (LP) asks for the largest or smallest value of a linear formula, under linear limits, with variables that may be fractions. LPs can be solved in polynomial time. If the variables must be whole numbers (**integer** programming), the problem is NP-hard.

Vertex cover as an integer program: give each vertex x = 1 (taken) or 0. Minimize the sum of x, with x(u) + x(v) >= 1 for every edge.

**LP relaxation** means: allow any x from 0 to 1. On a triangle, x = 0.5 everywhere costs 1.5, while a real cover needs 2 vertices. The relaxed optimum is never above the real one, so it is a free **lower bound**. **Rounding** then gives an algorithm: take every vertex with x >= 0.5. Each edge has such an end, and the cost at most doubles. So this is another 2-approximation, and it also works with vertex weights.

**Duality:** every LP has a partner LP that bounds it from the other side. Here the partner puts a weight y >= 0 on each **edge**, allows a total of at most 1 at each vertex, and maximizes the sum of y.

- **Weak duality:** the total of any allowed y is at most the total of any allowed x. Each edge has y <= y * (x(u) + x(v)). Adding up, each x(v) is counted with at most 1 unit of y.
- **Strong duality:** the two best values are equal. On the triangle, y = 0.5 on each edge also gives 1.5.

A **matching** (edges that share no vertex) is an allowed y with values 0 and 1. So it is a lower bound for vertex cover, which P2 uses. [Max flow and min cut](../08-graphs/15-network-flow.md) are another famous dual pair. In interviews you almost never solve an LP in code.

## 7. Online algorithms

An **online** algorithm gets the input piece by piece and must decide **before** it sees the rest. An **offline** algorithm sees everything first. An online algorithm is **c-competitive** if on every input its cost is at most c times the best offline cost, plus a fixed constant. P1, ski rental, is the standard example.

### Paging

A cache holds k pages. A request for a page outside the cache is a **miss**, and you must choose a page to throw out. With k = 2:

| Request | 1 | 2 | 3 | 1 | 2 | 3 | Misses |
|---|---|---|---|---|---|---|---|
| LRU cache after it | 1 | 1 2 | 2 3 | 1 3 | 1 2 | 2 3 | 6 |
| Best offline cache after it | 1 | 1 2 | 1 3 | 1 3 | 2 3 | 2 3 | 4 |

**LRU** throws out the page used least recently ([LRU cache design](../13-design-problems/01-lru-and-lfu-cache.md)). The best offline rule, **Belady's**, throws out the page needed farthest in the future ([greedy classics](07-greedy-classics.md)). LRU and FIFO are k-competitive, and no rule without randomness is better: with k + 1 pages, an opponent always asks for the one you lack, while Belady misses at most once in k requests. Random choices can do much better, about log k.

### The secretary problem

Candidates arrive in **random** order. You hire or reject each one at once, and you want the single best. With 4 candidates, hiring the first wins 6 of the 24 orders. Rejecting the first, then hiring the first one better than all seen, wins 11 of 24. For large n: **reject the first n/e (about 37%), then take the next one who beats all before**. You win with probability about 1/e, or 37%.

### Move-to-front

A linked list charges i steps to reach the item at position i. **Move-to-front** moves each requested item to the head. For the list `A B C` and the requests `C C C`, a fixed list costs 3 + 3 + 3 = 9, and move-to-front costs 3 + 1 + 1 = 5. In the standard model, where this move is free, move-to-front is 2-competitive. It fits when recent items are likely to return.

## 8. Solved problems

### P1. Ski rental (Classic, Easy)

**Problem:** Renting skis costs 1 per day. Buying them costs `B`, a whole number of at least 1. You learn each morning whether you ski today, but never how many days are left. Decide when to buy.

**Example:** with `B = 4` and 6 days of skiing, the rule below pays `7`. Someone who knew the 6 days in advance would pay `4`.

**Pattern:** Approximation algorithm

**How to recognize it:** A repeated choice between a small cost every time and one large cost once. The number of repeats is unknown. The same shape appears in "keep paying or buy a license" and "keep waiting or give up".

**Brute force:** There is nothing to search, because the input is unknown. "Buy on day 1" pays B when you ski once: B times too much. "Never buy" has no limit at all.

**Key idea:** Rent while your total rent stays below B. On the day when one more rent would reach B, buy instead. That means: rent for B - 1 days and buy on day B. If you stop early, you paid the best possible. If you reach day B, you pay 2B - 1, and the best is B.

**Dry run:** `B = 4`. The last column assumes that the season stops on that day.

| Day | Action | Paid so far | Best offline, min(day, 4) | Ratio |
|---|---|---|---|---|
| 1 | rent | 1 | 1 | 1 |
| 2 | rent | 2 | 2 | 1 |
| 3 | rent | 3 | 3 | 1 |
| 4 | buy | 7 | 4 | 1.75 |
| 5 | own | 7 | 4 | 1.75 |
| 6 | own | 7 | 4 | 1.75 |

The worst ratio is (2B - 1) / B = **2 - 1/B**.

**No fixed rule does better.** Say a rule buys on day t, and the season stops that same day. It pays t - 1 + B. If t <= B, the best cost is t, and (t - 1 + B) / t = 1 + (B - 1) / t, which is at least 2 - 1/B. If t > B, the best cost is B, and the rule pays at least 2B. A rule that never buys is worse still.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class SkiRental {
    long long price;
    long long rentedDays = 0;
    bool owned = false;

public:
    explicit SkiRental(long long price) : price(price) {}

    // Called on each skiing day. Returns what you pay today. It never looks ahead.
    long long payForToday() {
        if (owned) return 0;
        if (rentedDays + 1 < price) {
            rentedDays++;
            return 1;
        }
        owned = true;
        return price;
    }
};

long long onlineCost(int days, long long price) {
    SkiRental rule(price);
    long long total = 0;
    for (int day = 0; day < days; day++) total += rule.payForToday();
    return total;
}

long long offlineCost(long long days, long long price) { return min(days, price); }

int main() {
    assert(onlineCost(6, 4) == 7);
    assert(offlineCost(6, 4) == 4);
    assert(onlineCost(3, 4) == 3);  // stopped before buying: optimal
    assert(onlineCost(0, 4) == 0);  // never skied
    assert(onlineCost(9, 1) == 1);  // price 1: buy at once
    // the bound online <= (2 - 1/price) * offline, kept in whole numbers
    for (long long price = 1; price <= 20; price++)
        for (int days = 0; days <= 60; days++)
            assert(onlineCost(days, price) * price <= (2 * price - 1) * offlineCost(days, price));
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time per day and O(1) space, because the rule keeps one counter and one flag. The test helper takes O(days).

**Edge cases:** `B = 1`, where buying at once is optimal; zero days.

**Follow-up:** "Can randomness help?" Yes. Pick the buying day at random from a suitable distribution. The expected ratio is then at most e / (e - 1), about 1.58, if the opponent does not see your random choice.

### P2. Vertex cover 2-approximation (Classic, Medium)

**Problem:** In an undirected graph, find a small set of vertices such that every edge has at least one end in the set. It must be at most twice the smallest size.

**Example:** the edges `0-1, 0-2, 1-3, 2-3, 3-4, 4-5` (the picture in section 2) have a best cover `{0, 3, 4}` of size 3. The algorithm returns all 6 vertices, which is exactly twice as large.

**Pattern:** Approximation algorithm, Greedy

**How to recognize it:** "Fewest points that touch every connection", on a general graph, with n too large for exact search. A bound of 2 is acceptable.

**Brute force:** Try all 2^n vertex sets and check all E edges for each: O(2^n * E).

**Key idea:** Look at an edge that is not covered yet. Any cover must contain at least one of its two ends. You do not know which, so **take both**.

**Dry run:** edges in the order of the example.

| Edge | Already covered? | Action | Chosen |
|---|---|---|---|
| 0-1 | no | take 0, 1 | {0, 1} |
| 0-2 | yes, by 0 | skip | {0, 1} |
| 1-3 | yes, by 1 | skip | {0, 1} |
| 2-3 | no | take 2, 3 | {0, 1, 2, 3} |
| 3-4 | yes, by 3 | skip | {0, 1, 2, 3} |
| 4-5 | no | take 4, 5 | {0, 1, 2, 3, 4, 5} |

**Why at most 2 times:** the edges that made you take vertices (0-1, 2-3, 4-5) share no vertex, so they form a matching M. A cover needs a different vertex for each of them, so optimum >= |M|. You returned 2 * |M| vertices. And every edge is covered, because each was either covered already or got both ends.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Vertices are 0..n-1. Returns a cover of at most twice the smallest size.
vector<int> approxVertexCover(int n, const vector<pair<int, int>>& edges) {
    vector<bool> chosen(n, false);
    for (auto [u, v] : edges) {
        if (chosen[u] || chosen[v]) continue;  // already covered
        chosen[u] = chosen[v] = true;          // one of them is needed, so take both
    }
    vector<int> cover;
    for (int u = 0; u < n; u++)
        if (chosen[u]) cover.push_back(u);
    return cover;
}

// Exact test: can at most k more vertices cover everything? O(2^k * E) time.
bool coverExists(const vector<pair<int, int>>& edges, vector<bool>& chosen, int k) {
    for (auto [u, v] : edges) {
        if (chosen[u] || chosen[v]) continue;
        if (k == 0) return false;
        for (int pick : {u, v}) {  // one of the two ends must be in the cover
            chosen[pick] = true;
            bool found = coverExists(edges, chosen, k - 1);
            chosen[pick] = false;
            if (found) return true;
        }
        return false;
    }
    return true;  // no uncovered edge is left
}

int smallestCoverSize(int n, const vector<pair<int, int>>& edges) {
    vector<bool> chosen(n, false);
    int k = 0;
    while (!coverExists(edges, chosen, k)) k++;
    return k;
}

int main() {
    vector<pair<int, int>> edges = {{0, 1}, {0, 2}, {1, 3}, {2, 3}, {3, 4}, {4, 5}};
    assert((approxVertexCover(6, edges) == vector<int>{0, 1, 2, 3, 4, 5}));
    assert(smallestCoverSize(6, edges) == 3);
    assert(approxVertexCover(3, {}).empty());  // no edges
    vector<pair<int, int>> star = {{0, 1}, {0, 2}, {0, 3}, {0, 4}};
    assert(approxVertexCover(5, star).size() == 2);  // the best is 1
    assert(smallestCoverSize(5, star) == 1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + E) time and O(n) extra space: one look at each edge and one flag per vertex.

**Edge cases:** no edges; isolated vertices; a star, where the result is twice the best.

**Follow-up:** "Why not take the vertex with the most edges each time?" It is a good heuristic, but it has no factor 2: on some graphs it is worse by a factor that grows like ln n. "On a tree?" Use [tree DP](../09-dynamic-programming/11-tree-dp.md) for the exact answer. "On a bipartite graph?" Konig's theorem: the smallest cover has the size of a [maximum matching](../08-graphs/16-bipartite-matching.md).

### P3. First-fit decreasing bin packing (Classic, Medium)

**Problem:** Pack items into as few bins as possible. Every bin holds `capacity`, and every item size is between 1 and `capacity`.

**Example:** `sizes = [5, 4, 4, 3, 2, 2]`, `capacity = 10`. First-fit decreasing uses `3` bins. The best is `2`: `{5, 3, 2}` and `{4, 4, 2}`.

**Pattern:** Approximation algorithm, Greedy, Sorting

**How to recognize it:** "Fewest containers, each with a limit", any number of items in a container, and every item must go somewhere. With about 15 items or fewer, an exact answer is expected.

**Brute force:** Try every bin for every item. With up to n bins that is n^n assignments, and checking one costs O(n).

**Key idea:** Big items are the hard ones to place, so place them first. Small items then fill the gaps. Put each item into the **first** bin with room, and open a new bin only if none has room.

**Dry run:**

| Item | Free space before | Goes to | Bins after |
|---|---|---|---|
| 5 | none | new bin 1 | [5] |
| 4 | 5 | bin 1 | [5,4] |
| 4 | 1 | new bin 2 | [5,4] [4] |
| 3 | 1, 6 | bin 2 | [5,4] [4,3] |
| 2 | 1, 3 | bin 2 | [5,4] [4,3,2] |
| 2 | 1, 1 | new bin 3 | [5,4] [4,3,2] [2] |

**Why under 2 times:** suppose it uses m >= 2 bins. The first item of a later bin did not fit into an earlier one, so any two bins together hold more than one capacity. Add this over the pairs (1,2), (2,3), ..., (m,1). Each bin is counted twice, so the total size is more than m * capacity / 2. The optimum needs more than m / 2 bins. The sharper known bound for this sorted version is 11/9 * optimum + 6/9. Quote it, do not prove it.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<vector<int>> firstFitDecreasing(vector<int> sizes, int capacity) {
    sort(sizes.rbegin(), sizes.rend());  // large items first
    vector<vector<int>> bins;
    vector<int> room;  // free space of each bin
    for (int size : sizes) {
        int b = 0;
        while (b < (int)bins.size() && room[b] < size) b++;
        if (b == (int)bins.size()) {
            bins.push_back({});
            room.push_back(capacity);
        }
        bins[b].push_back(size);
        room[b] -= size;
    }
    return bins;
}

int main() {
    vector<int> sizes = {5, 4, 4, 3, 2, 2};
    assert((firstFitDecreasing(sizes, 10) == vector<vector<int>>{{5, 4}, {4, 3, 2}, {2}}));
    assert(firstFitDecreasing({}, 10).empty());
    assert(firstFitDecreasing({7, 3}, 10).size() == 1);     // an exact fill
    assert(firstFitDecreasing({6, 6, 6}, 10).size() == 3);  // no two fit together
    cout << "All tests passed\n";
}
```

**Complexity:** the greedy takes O(n^2) time in the worst case, because each item may scan every bin, and O(n) space. A [segment tree](../12-advanced-data-structures/01-segment-tree.md) over the free space makes it O(n log n).

**Edge cases:** no items; every item above half the capacity; sizes that fill bins exactly.

**Follow-up:** "Why not an exact greedy?" Deciding whether 2 bins are enough already solves partition, which is NP-hard. "What if items arrive one at a time?" You cannot sort. Plain first-fit still stays under 2 times, by the same proof.

### P4. Greedy set cover (Classic, Medium)

**Problem:** You have the elements `0..n-1` and a list of sets of them, with no repeats inside a set. Choose few sets whose union holds every element.

**Example:** `n = 6`, sets `A = {0,1,2,3}`, `B = {0,1,4}`, `C = {2,3,5}`. Greedy picks `A, B, C`. The best is `B, C`.

**Pattern:** Approximation algorithm, Greedy

**How to recognize it:** "Fewest teams, stations or documents so that every skill, town or word is covered", where each choice covers its own group and groups overlap.

**Brute force:** Try all 2^m choices of the m sets and take the union of each: O(2^m * S), where S is the total size of the sets.

**Key idea:** Take the set that covers the **most elements that are still uncovered**. Count again after every choice, because earlier choices lower the value of the other sets.

**Dry run:**

| Round | Uncovered | New elements: A, B, C | Pick |
|---|---|---|---|
| 1 | {0,1,2,3,4,5} | 4, 3, 3 | A |
| 2 | {4,5} | 0, 1, 1 | B (first of the tie) |
| 3 | {5} | 0, 0, 1 | C |

**Why about ln n:** say the optimum uses k sets. Those k sets cover whatever is still uncovered, so one of them covers at least a 1/k share of it. Greedy does at least as well. After t rounds at most n * (1 - 1/k)^t elements remain, and that is at most n * e^(-t/k). Once t passes k * ln n, this bound is below 1, so nothing remains. Greedy uses at most about k * ln n + 1 sets.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Each set lists an element at most once. Returns false if some element is in no set.
bool greedySetCover(int n, const vector<vector<int>>& sets, vector<int>& chosen) {
    vector<bool> covered(n, false);
    chosen.clear();
    int remaining = n;
    while (remaining > 0) {
        int bestSet = -1, bestGain = 0;
        for (int s = 0; s < (int)sets.size(); s++) {
            int gain = 0;
            for (int element : sets[s]) gain += !covered[element];  // only new ones count
            if (gain > bestGain) {
                bestGain = gain;
                bestSet = s;
            }
        }
        if (bestSet == -1) return false;
        for (int element : sets[bestSet]) covered[element] = true;
        chosen.push_back(bestSet);
        remaining -= bestGain;
    }
    return true;
}

int main() {
    vector<vector<int>> sets = {{0, 1, 2, 3}, {0, 1, 4}, {2, 3, 5}};
    vector<int> chosen;
    assert(greedySetCover(6, sets, chosen) && (chosen == vector<int>{0, 1, 2}));
    assert(greedySetCover(6, {sets[1], sets[2]}, chosen) && chosen.size() == 2);  // B, C suffice
    assert(greedySetCover(0, {}, chosen) && chosen.empty());  // nothing to cover
    assert(!greedySetCover(3, {{0, 1}}, chosen));             // element 2 is in no set
    cout << "All tests passed\n";
}
```

**Complexity:** O(r * (m + S)) time, where r <= min(n, m) is the number of rounds, because each round scans all m sets and their S members. O(n) extra space, plus the chosen list of at most min(n, m) entries.

**Edge cases:** `n = 0`; an element that no set holds; ties.

**Follow-up:** "Sets have prices." Take the set with the lowest price per new element. The same ln n kind of bound holds. "I need the exact minimum and n <= 16." Use [bitmask DP](../09-dynamic-programming/12-bitmask-dp.md) over covered elements in O(2^n * m), as in [LeetCode 1125](https://leetcode.com/problems/smallest-sufficient-team/).

### P5. Metric TSP with an MST (Classic, Hard)

**Problem:** Given distances between n >= 1 cities, find a short round trip that visits every city once. The distances are symmetric, not negative, and obey the **triangle inequality**: `d(a, c) <= d(a, b) + d(b, c)`. Such distances are called a **metric**. The trip must be at most twice the shortest.

**Example:** cities with Manhattan distance (horizontal gap plus vertical gap): `A(1,0), B(0,1), C(4,3), D(4,0), E(0,3)`. The method builds a tour of length `20`. The shortest is `14`.

```text
y=3   E . . . C
y=2   . . . . .
y=1   B . . . .
y=0   . A . . D
```

**Pattern:** Approximation algorithm, Minimum spanning tree

**How to recognize it:** "Visit all and come back, as cheaply as possible", the distances come from geometry or from shortest paths (so the triangle inequality holds), and n is too large for O(2^n * n^2).

**Brute force:** Try all (n-1)! orders and add up each: O(n!) time.

**Key idea:** A [minimum spanning tree](../08-graphs/11-minimum-spanning-tree.md) is a cheap skeleton that touches all cities. Walk around it, and skip cities that you have already seen. The order of first visits is the **preorder** of the tree.

**Dry run:** Prim's algorithm from A.

| Step | Cheapest links to the cities outside | Added | Tree edge |
|---|---|---|---|
| 1 | B 2, C 6, D 3, E 4 | B | A-B (2) |
| 2 | C 6, D 3, E 2 | E | B-E (2) |
| 3 | C 4, D 3 | D | A-D (3) |
| 4 | C 3 | C | D-C (3) |

```text
      A
     / \
    B   D        preorder: A B E D C, then back to A
    |   |        legs:     2 + 2 + 7 + 3 + 6 = 20
    E   C        MST:      2 + 2 + 3 + 3     = 10
```

**Why at most 2 times,** in three steps:

1. Delete one edge from the shortest tour. What remains is a spanning tree. So MST <= optimum.
2. A walk around the MST (A B E B A D C D A) uses every edge twice. Its length is 2 * MST.
3. The tour jumps over repeated cities, for example E to D directly. By the triangle inequality, a jump is never longer than the path it replaces.

So tour <= 2 * MST <= 2 * optimum.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// dist must be a metric on n >= 1 cities. Returns a visiting order that starts at city 0.
vector<int> approxTour(const vector<vector<int>>& dist) {
    int n = dist.size();
    vector<int> cheapest(n, INT_MAX), parent(n, -1);
    vector<bool> inTree(n, false);
    vector<vector<int>> children(n);
    cheapest[0] = 0;
    for (int added = 0; added < n; added++) {  // Prim for a dense graph
        int u = -1;
        for (int v = 0; v < n; v++)
            if (!inTree[v] && (u == -1 || cheapest[v] < cheapest[u])) u = v;
        inTree[u] = true;
        if (parent[u] != -1) children[parent[u]].push_back(u);
        for (int v = 0; v < n; v++)
            if (!inTree[v] && dist[u][v] < cheapest[v]) {
                cheapest[v] = dist[u][v];
                parent[v] = u;
            }
    }
    vector<int> tour, todo = {0};
    while (!todo.empty()) {  // preorder with our own stack
        int u = todo.back();
        todo.pop_back();
        tour.push_back(u);
        todo.insert(todo.end(), children[u].rbegin(), children[u].rend());
    }
    return tour;
}

long long tourLength(const vector<vector<int>>& dist, const vector<int>& tour) {
    long long total = 0;
    for (int i = 0; i < (int)tour.size(); i++) total += dist[tour[i]][tour[(i + 1) % tour.size()]];
    return total;
}

// 2-opt heuristic: reverse a piece of the tour while that makes the tour shorter.
void twoOpt(const vector<vector<int>>& dist, vector<int>& tour) {
    for (bool improved = true; improved;) {
        improved = false;
        for (int i = 1; i < (int)tour.size(); i++)
            for (int j = i + 1; j < (int)tour.size(); j++) {
                long long before = tourLength(dist, tour);
                reverse(tour.begin() + i, tour.begin() + j + 1);
                if (tourLength(dist, tour) < before) improved = true;
                else reverse(tour.begin() + i, tour.begin() + j + 1);  // undo
            }
    }
}

vector<vector<int>> manhattan(const vector<pair<int, int>>& points) {
    int n = points.size();
    vector<vector<int>> dist(n, vector<int>(n));
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++)
            dist[i][j] = abs(points[i].first - points[j].first) + abs(points[i].second - points[j].second);
    return dist;
}

int main() {
    auto dist = manhattan({{1, 0}, {0, 1}, {4, 3}, {4, 0}, {0, 3}});  // A B C D E
    vector<int> tour = approxTour(dist);
    assert((tour == vector<int>{0, 1, 4, 3, 2}));  // A B E D C
    assert(tourLength(dist, tour) == 20);
    twoOpt(dist, tour);
    assert(tourLength(dist, tour) == 14);  // reversing D C gives the shortest tour
    assert((approxTour(manhattan({{5, 5}})) == vector<int>{0}));  // one city
    auto same = manhattan({{1, 1}, {1, 1}, {1, 1}});              // equal points
    assert(tourLength(same, approxTour(same)) == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** `approxTour` takes O(n^2) time and O(n) extra space beside the distance table. The simple `twoOpt` shown here recomputes the length, so one pass is O(n^3). It may need many passes and promises no ratio of its own.

**Edge cases:** one city; two cities (the tour goes there and back); equal points.

**Follow-up:** "Can you do better than 2?" **Christofides** gets 1.5: add to the MST a cheapest perfect matching of its odd-degree vertices, take an [Euler cycle](../08-graphs/14-euler-and-hamiltonian-paths.md), and skip repeats. "Without the triangle inequality?" No constant ratio r is possible unless P = NP. Give real edges cost 1 and missing edges cost r * n + 1. An r-approximation would then reveal whether a Hamiltonian cycle exists.

### P6. Distribute Repeating Integers ([LeetCode 1655](https://leetcode.com/problems/distribute-repeating-integers/), Hard)

**Problem:** You have `n <= 10^5` integers `nums`, each from 1 to 1000, with at most 50 different values. Customer `i` wants exactly `quantity[i]` numbers (1 to 10^5), all **equal** to each other. There are 1 to 10 customers. Each number can be given out once. Can you serve everybody?

**Example:** `nums = [7,7,7,7,7,8,8,8,8]`, `quantity = [2,3,4]` gives `true`. The five 7s serve the orders 2 and 3, and the four 8s serve the order 4.

**Pattern:** Bitmask DP, Frequency counting

**How to recognize it:** "All equal" means that one order comes from **one** value. So each value is a bin whose size is its number of copies, and each order is an item: bin packing with unequal bins. At most **10** customers, but `n` up to 10^5, says that time exponential in the customers is intended. This is the "every subset of every subset" method of [section 3](#3-what-to-do-when-you-meet-one).

**Brute force:** Try each of the k different values for each of the m customers, and subtract the order from its copies: O(n + k^m) time with the counting. With k = 50 and m = 10, that is about 10^17 choices.

**Key idea:** Only the **number of copies** of each value matters. Add the values one at a time. `mask` is a number whose bit `i` says whether customer `i` is in the set ([bitmask DP](../09-dynamic-programming/12-bitmask-dp.md)). `served[mask]` says whether the values added so far can serve all customers of that set. A new value with `stock` copies takes some part `sub` of `mask`. That works when the orders in `sub` add up to at most `stock`, and the earlier values could serve the rest, `mask ^ sub`. If the new value takes nobody, the old answer stays.

- Start with `sub = mask` and repeat `sub = (sub - 1) & mask` until 0. This visits every non-empty subset of `mask`.
- `mask` goes from large to small. So `served[mask ^ sub]`, a smaller mask, does not include the current value yet. This is the one-row trick of [0/1 knapsack](../09-dynamic-programming/04-zero-one-knapsack.md).

**Dry run:** the customers are A = 2, B = 3 and C = 4. The stocks are 5 (value 7) and 4 (value 8). Giving the largest order to the largest stock fails here: C takes 4 of the five 7s, B takes 3 of the 8s, and no value has 2 left.

| Set | Total order | At the start | After stock 5 | After stock 4 |
|---|---|---|---|---|
| {} | 0 | yes | yes | yes |
| {A} | 2 | no | yes | yes |
| {B} | 3 | no | yes | yes |
| {A,B} | 5 | no | yes | yes |
| {C} | 4 | no | yes | yes |
| {A,C} | 6 | no | no | yes: stock 4 takes C, A was served |
| {B,C} | 7 | no | no | yes: stock 4 takes C, B was served |
| {A,B,C} | 9 | no | no | yes: stock 4 takes C, {A,B} was served |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool canDistribute(vector<int>& nums, vector<int>& quantity) {
        vector<int> copies(1001, 0);  // 1 <= nums[i] <= 1000
        for (int x : nums) copies[x]++;

        int full = (1 << quantity.size()) - 1;
        vector<int> need(full + 1, 0);  // total order of each set of customers
        for (int mask = 1; mask <= full; mask++)  // lowest customer of mask + all the others
            need[mask] = need[mask & (mask - 1)] + quantity[__builtin_ctz(mask)];

        vector<bool> served(full + 1, false);
        served[0] = true;  // nobody to serve
        for (int stock : copies) {
            if (stock == 0) continue;
            // large to small: smaller masks still hold the answers without this value
            for (int mask = full; mask > 0; mask--)
                for (int sub = mask; sub > 0 && !served[mask]; sub = (sub - 1) & mask)
                    if (need[sub] <= stock && served[mask ^ sub]) served[mask] = true;
        }
        return served[full];
    }
};

int main() {
    Solution solution;
    auto can = [&](vector<int> nums, vector<int> quantity) {
        return solution.canDistribute(nums, quantity);
    };
    assert(can({7, 7, 7, 7, 7, 8, 8, 8, 8}, {2, 3, 4}));  // 2 + 3 from the 7s, 4 from the 8s
    assert(can({5}, {1}));                                // smallest input
    assert(!can({1, 2, 3, 4}, {2}));                      // no value has two copies
    assert(!can({1, 1, 1, 2, 2, 2}, {2, 2, 2}));          // 6 numbers, but each value serves one order
    vector<int> big;
    for (int i = 0; i < 100000; i++) big.push_back(i % 50 + 1);  // 50 values, 2000 copies each
    assert(can(big, vector<int>(10, 2000)));
    assert(!can(big, vector<int>(10, 2001)));  // every order is too large
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + 1000 + k * 3^m) time, where k <= 50 is the number of different values. For one value, each customer is outside `mask`, inside `sub`, or in `mask` but not in `sub`, so there are at most 3^m pairs. O(1000 + 2^m) extra space for the counts and the two tables.

**Edge cases:** more customers than values; one order larger than every stock; numbers that nobody gets.

**Follow-up:** "Is it really NP-hard?" Yes, when values and customers have no limit. To ask whether some items fit into b bins of size S, write b different values S times each, and use the item sizes as `quantity`. Bin packing is strongly NP-hard: it stays hard when S is only polynomial in the number of items. So writing out these numbers is still a polynomial reduction. "What if there are 10^5 different values?" Keep the m largest stocks. At most m values are used, so if a smaller one is used, one of those m is unused and at least as large, so those customers can move to it.

## Common pitfalls

1. **Reducing in the wrong direction.** "My problem can be turned into SAT, so it is hard" is wrong, because easy problems can be turned into SAT too. Fix: turn a **known hard** problem into **yours**.
2. **Calling a problem hard too early.** It looks like TSP or coloring, but the input is a tree, the groups are contiguous, or there are only 2 groups. Fix: check the "Not this pattern if" table and the limits first.
3. **Calling O(n * W) polynomial.** It depends on the value of W. Fix: say "pseudo-polynomial", and drop the table when W is around 10^12.
4. **Submitting an approximation to an exact judge.** Greedy set cover and first-fit decreasing return wrong answers on some small inputs. Fix: with small limits, write exact search.
5. **Taking only one end of an uncovered edge in vertex cover.** On a star you may pick every leaf: n - 1 vertices instead of 1. Fix: take both ends.
6. **Carrying a ratio across a reduction.** The other vertices of a vertex cover form an independent set, but a 2-approximate cover may be **all** vertices, which leaves an empty set. Fix: a reduction for exact answers need not keep ratios.
7. **Using the MST tour without the triangle inequality.** A jump over a visited city can then be very expensive. Fix: check that the distances are a metric, or first replace them with shortest path distances, if your tour may revisit cities.

## Practice list

LeetCode wants **exact** answers.

- [ ] [Possible Bipartition](https://leetcode.com/problems/possible-bipartition/) (LeetCode 886, Medium): two groups only, so 2-color the dislike graph.
- [ ] [Boats to Save People](https://leetcode.com/problems/boats-to-save-people/) (LeetCode 881, Medium): the easy twin of bin packing, at most 2 per boat.
- [ ] [Partition Equal Subset Sum](https://leetcode.com/problems/partition-equal-subset-sum/) (LeetCode 416, Medium): pseudo-polynomial subset sum.
- [ ] [Minimum Number of Work Sessions to Finish the Tasks](https://leetcode.com/problems/minimum-number-of-work-sessions-to-finish-the-tasks/) (LeetCode 1986, Medium): exact bin packing over masks.
- [ ] [Find Minimum Time to Finish All Jobs](https://leetcode.com/problems/find-minimum-time-to-finish-all-jobs/) (LeetCode 1723, Hard): binary search the limit, then backtrack with pruning.
- [ ] [Smallest Sufficient Team](https://leetcode.com/problems/smallest-sufficient-team/) (LeetCode 1125, Hard): exact set cover over skill masks.
- [ ] [Shortest Path Visiting All Nodes](https://leetcode.com/problems/shortest-path-visiting-all-nodes/) (LeetCode 847, Hard): BFS where the state is (node, visited mask).
- [ ] [Find the Shortest Superstring](https://leetcode.com/problems/find-the-shortest-superstring/) (LeetCode 943, Hard): TSP over words, with overlaps as savings.

## Interview questions

<details>
<summary><strong>Q1. What is the difference between NP, NP-complete and NP-hard?</strong></summary>

NP holds the yes or no problems whose "yes" answers can be checked in polynomial time. NP-hard problems are at least as hard as everything in NP, and they do not have to be in NP. NP-complete problems are both. So the halting problem is NP-hard but not NP-complete.

</details>

<details>
<summary><strong>Q2. How would you show that a new problem is NP-hard?</strong></summary>

I pick a known NP-hard problem that looks close. I give a polynomial way to turn any input of it into an input of mine. Then I prove both directions: a "yes" for the old input gives a "yes" for the new one, and the reverse. To show NP-completeness, I also show that a "yes" answer can be checked in polynomial time.

</details>

<details>
<summary><strong>Q3. Knapsack has an O(n * W) algorithm. Why does that not prove P = NP?</strong></summary>

The input size is the number of bits, and W needs only about log W bits. So O(n * W) can be exponential in the input length. It is pseudo-polynomial. It is fast only when W is a small number.

</details>

<details>
<summary><strong>Q4. How can you prove a factor of 2 when you do not know the optimum?</strong></summary>

I find a lower bound that I can compare both sides with. For vertex cover it is a maximal matching (no further edge fits into it): any cover needs one vertex per matching edge, and I take two. For metric TSP it is the MST: it costs no more than the optimal tour, and my tour costs at most twice the MST.

</details>
