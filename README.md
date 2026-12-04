# Problem-Solving Interview Prep

A complete guide to the problem-solving round of a software engineer interview, in C++17. It covers every data structure and algorithm from the basics to expert level. Its main goal is to teach you to look at a problem you have never seen and know which technique to use.

<!-- stats:start -->
**177 chapters · 1308 solved problems (1011 from LeetCode, 297 classics) · 1768 tested C++ programs**
<!-- stats:end -->

## Start here

1. **[How to Recognize Any Problem](01-pattern-recognition/01-how-to-recognize-any-problem.md):** the six-step procedure that the whole guide is built around.
2. **[How to Solve Any Problem](00-start-here/05-how-to-solve-any-problem.md):** what to do and say in a live interview.
3. **[C++ and the STL for Problem Solving](00-start-here/04-cpp-stl-for-problem-solving.md):** the language tools you need.
4. **[Big-O From Zero](00-start-here/03-big-o-from-zero.md):** how to work out what is fast enough.

Then study the topics in order, using the checklist below, and do the recognition drills along the way.

## The recognition guide

Part 01 answers the question "which technique does this problem need?".

| When you want to | Read |
|---|---|
| Learn the method | [How to Recognize Any Problem](01-pattern-recognition/01-how-to-recognize-any-problem.md) |
| Use the input size as a clue | [Constraints Tell You the Algorithm](01-pattern-recognition/02-constraints-tell-you-the-algorithm.md) |
| Decide from the input | [Decision Tree by Input Type](01-pattern-recognition/03-decision-tree-by-input-type.md) |
| Decide from the question | [Decision Tree by Question Goal](01-pattern-recognition/04-decision-tree-by-question-goal.md) |
| Look up a phrase | [Keyword Dictionary](01-pattern-recognition/05-keyword-dictionary.md) |
| Revise one pattern fast | [Pattern Cards](01-pattern-recognition/06-pattern-cards.md) |
| Separate two similar patterns | [Lookalike Patterns](01-pattern-recognition/07-lookalike-patterns.md) |
| See an expert think | [Worked Recognition Walkthroughs](01-pattern-recognition/08-worked-recognition-walkthroughs.md) |
| Test yourself | Drills: [Easy](01-pattern-recognition/09-recognition-drills-easy.md), [Medium](01-pattern-recognition/10-recognition-drills-medium.md), [Hard](01-pattern-recognition/11-recognition-drills-hard.md) |
| Get unstuck | [When You Do Not Recognize the Problem](01-pattern-recognition/12-when-you-do-not-recognize-it.md) |
| Know when simple tools are not enough | [When to Use Advanced Structures](01-pattern-recognition/13-when-to-use-advanced-structures.md) |

## How every chapter works

| Section | Use it to |
|---|---|
| `Quick revision` | Re-read in the last few minutes before an interview |
| `How to recognize it` | Learn the signals, and the lookalikes that need a different tool |
| Numbered sections | Learn the idea from zero, with small examples traced by hand |
| `Solved problems` | Follow problems from easy to hard, each with its clue, key idea and tested code |
| `Common pitfalls` | Avoid the mistakes that cost points |
| `Practice list` | Try more problems alone, with a one-line hint |
| `Interview questions` | Say the answers out loud, then open them to compare |

## Priority tiers

Short on time? Study `T1` first.

| Tier | Meaning |
|---|---|
| `T1` | Asked often. Know it cold: write the code from memory and handle follow-ups. |
| `T2` | Asked sometimes. Understand it and code it with a little thought. |
| `T3` | Asked rarely, or only at the hardest companies. Know what it is and when it applies. |

## Find a problem

- [Problems by pattern](index/by-pattern.md): practice one pattern at a time.
- [Problems by difficulty](index/by-difficulty.md).
- [Problems by LeetCode number](index/by-leetcode-number.md): check whether a problem is solved here.

## Run the code

Each ` ```cpp ` block is a complete program with its own tests. Paste it into a file, then compile and run it:

```bash
g++ -std=c++17 -Wall -Wextra solution.cpp -o solution
```

```bash
./solution
```

Every program uses `#include <bits/stdc++.h>`, which needs GCC. On GCC 16 it no longer includes `assert`, so the programs also have `#include <cassert>`.

## Tools

These scripts need only Node.js and g++.

| Command | What it does |
|---|---|
| `node tools/verify.mjs` | Lints every note, then compiles and runs every C++ block |
| `node tools/verify.mjs --allow-planned` | The same, but links to chapters that are not written yet are not errors |
| `node tools/build-index.mjs` | Rebuilds the checklist below and the `index/` files |
| `node tools/lc.mjs 3 76` | Looks up LeetCode problems by number |
| `node tools/lc.mjs --tag "Trie" --free` | Lists real problems for a topic |

`tools/data/curriculum.json` is the plan for the whole guide, and `tools/chapter-style-guide.md` holds the rules for writing a chapter. LeetCode titles, numbers and Premium flags come from a public table of problems, so a Premium flag can be out of date.

## Full checklist

Tick a chapter when you can solve its problems and answer its questions without looking.

<!-- index:start -->
### Start here

How to use this guide, study plans, Big-O, C++ for problem solving, and a method for solving any problem.

- [ ] [How to Use This Guide](00-start-here/01-how-to-use-this-guide.md) `T1`
- [ ] [Study Plans](00-start-here/02-study-plans.md) `T1`
- [ ] [Big-O From Zero](00-start-here/03-big-o-from-zero.md) `T1`
- [ ] [C++ and the STL for Problem Solving](00-start-here/04-cpp-stl-for-problem-solving.md) `T1`
- [ ] [How to Solve Any Problem](00-start-here/05-how-to-solve-any-problem.md) `T1` · 2 problems
- [ ] [Logic Building Warm-Ups](00-start-here/06-logic-building-warm-ups.md) `T1`
- [ ] [Amortized Analysis](00-start-here/07-amortized-analysis.md) `T2`

### Pattern recognition

The heart of this guide: how to read a problem and know which technique to use.

- [ ] [How to Recognize Any Problem](01-pattern-recognition/01-how-to-recognize-any-problem.md) `T1`
- [ ] [Constraints Tell You the Algorithm](01-pattern-recognition/02-constraints-tell-you-the-algorithm.md) `T1`
- [ ] [Decision Tree by Input Type](01-pattern-recognition/03-decision-tree-by-input-type.md) `T1`
- [ ] [Decision Tree by Question Goal](01-pattern-recognition/04-decision-tree-by-question-goal.md) `T1`
- [ ] [Keyword Dictionary](01-pattern-recognition/05-keyword-dictionary.md) `T1`
- [ ] [Pattern Cards](01-pattern-recognition/06-pattern-cards.md) `T1`
- [ ] [Lookalike Patterns: How to Tell Them Apart](01-pattern-recognition/07-lookalike-patterns.md) `T1`
- [ ] [Worked Recognition Walkthroughs](01-pattern-recognition/08-worked-recognition-walkthroughs.md) `T1`
- [ ] [Recognition Drills: Easy](01-pattern-recognition/09-recognition-drills-easy.md) `T1`
- [ ] [Recognition Drills: Medium](01-pattern-recognition/10-recognition-drills-medium.md) `T1`
- [ ] [Recognition Drills: Hard](01-pattern-recognition/11-recognition-drills-hard.md) `T1`
- [ ] [When You Do Not Recognize the Problem](01-pattern-recognition/12-when-you-do-not-recognize-it.md) `T1`
- [ ] [When to Use Advanced Structures](01-pattern-recognition/13-when-to-use-advanced-structures.md) `T2`

### Arrays, strings and hashing

The building blocks that appear in almost every problem.

- [ ] [Arrays From Zero](02-arrays-strings-hashing/01-arrays-from-zero.md) `T1` · 11 problems
- [ ] [Strings From Zero](02-arrays-strings-hashing/02-strings-from-zero.md) `T1` · 17 problems
- [ ] [Hash Tables From Zero](02-arrays-strings-hashing/03-hash-tables-from-zero.md) `T1` · 2 problems
- [ ] [Hashing Patterns](02-arrays-strings-hashing/04-hashing-patterns.md) `T1` · 18 problems
- [ ] [Matrix Problems](02-arrays-strings-hashing/05-matrix-problems.md) `T1` · 16 problems
- [ ] [Simulation, Enumeration and Brainteasers](02-arrays-strings-hashing/06-simulation-and-enumeration.md) `T2` · 15 problems
- [ ] [String Parsing and Log Processing](02-arrays-strings-hashing/07-string-parsing-and-log-processing.md) `T1` · 13 problems
- [ ] [Advanced Hashing](02-arrays-strings-hashing/08-advanced-hashing.md) `T3` · 3 problems

### Linked lists, stacks and queues

Every type: singly, doubly and circular lists; array and linked stacks; linear, circular and double-ended queues.

- [ ] [Singly Linked List](03-linked-lists-stacks-queues/01-singly-linked-list.md) `T1` · 13 problems
- [ ] [Doubly Linked List](03-linked-lists-stacks-queues/02-doubly-linked-list.md) `T1` · 7 problems
- [ ] [Circular Linked Lists](03-linked-lists-stacks-queues/03-circular-linked-lists.md) `T2` · 6 problems
- [ ] [Linked List Problems](03-linked-lists-stacks-queues/04-linked-list-problems.md) `T1` · 16 problems
- [ ] [Stack From Zero](03-linked-lists-stacks-queues/05-stack-from-zero.md) `T1` · 18 problems
- [ ] [Stacks for Expressions and Parentheses](03-linked-lists-stacks-queues/06-stack-expressions-and-parentheses.md) `T1` · 19 problems
- [ ] [Queue From Zero](03-linked-lists-stacks-queues/07-queue-from-zero.md) `T1` · 13 problems
- [ ] [Circular Queue and Ring Buffer](03-linked-lists-stacks-queues/08-circular-queue.md) `T1` · 11 problems
- [ ] [Deque: Double-Ended Queue](03-linked-lists-stacks-queues/09-deque.md) `T1` · 4 problems
- [ ] [Array-Based Lists and Memory](03-linked-lists-stacks-queues/10-array-based-lists-and-memory.md) `T3` · 2 problems

### Sorting and searching

All the sorting algorithms, every kind of binary search, and how sorting unlocks other techniques.

- [ ] [Elementary Sorts](04-sorting-searching/01-elementary-sorts.md) `T2` · 4 problems
- [ ] [Merge Sort](04-sorting-searching/02-merge-sort.md) `T1` · 7 problems
- [ ] [Quick Sort and Quickselect](04-sorting-searching/03-quick-sort-and-quickselect.md) `T1` · 6 problems
- [ ] [Counting, Radix and Bucket Sort](04-sorting-searching/04-non-comparison-sorts.md) `T2` · 4 problems
- [ ] [Sorting With a Custom Order](04-sorting-searching/05-custom-sorting.md) `T1` · 9 problems
- [ ] [Binary Search Basics](04-sorting-searching/06-binary-search-basics.md) `T1` · 20 problems
- [ ] [Binary Search on the Answer](04-sorting-searching/07-binary-search-on-answer.md) `T1` · 16 problems
- [ ] [Other Searching Algorithms](04-sorting-searching/08-other-searches.md) `T3` · 7 problems
- [ ] [External Sorting and Sorting Networks](04-sorting-searching/09-external-sorting-and-sorting-networks.md) `T3` · 5 problems

### Core patterns

The patterns that solve most interview problems: two pointers, sliding window, fast and slow pointers, prefix sums, monotonic structures, heaps and more.

- [ ] [Two Pointers: Opposite Ends](05-core-patterns/01-two-pointers-opposite-ends.md) `T1` · 14 problems
- [ ] [Two Pointers: Same Direction](05-core-patterns/02-two-pointers-same-direction.md) `T1` · 12 problems
- [ ] [Fast and Slow Pointers](05-core-patterns/03-fast-and-slow-pointers.md) `T1` · 15 problems
- [ ] [Sliding Window: Fixed Size](05-core-patterns/04-sliding-window-fixed.md) `T1` · 14 problems
- [ ] [Sliding Window: Variable Size](05-core-patterns/05-sliding-window-variable.md) `T1` · 21 problems
- [ ] [Prefix Sums](05-core-patterns/06-prefix-sums.md) `T1` · 15 problems
- [ ] [Difference Arrays and Sweep Line](05-core-patterns/07-difference-array-and-sweep-line.md) `T1` · 16 problems
- [ ] [Kadane's Algorithm](05-core-patterns/08-kadane-and-subarray-dp.md) `T1` · 9 problems
- [ ] [Merge Intervals](05-core-patterns/09-merge-intervals.md) `T1` · 12 problems
- [ ] [Cyclic Sort and Index as Hash](05-core-patterns/10-cyclic-sort.md) `T1` · 8 problems
- [ ] [In-Place Linked List Reversal](05-core-patterns/11-in-place-linked-list-reversal.md) `T1` · 6 problems
- [ ] [Monotonic Stack](05-core-patterns/12-monotonic-stack.md) `T1` · 17 problems
- [ ] [Monotonic Queue](05-core-patterns/13-monotonic-queue.md) `T1` · 6 problems
- [ ] [Top K With Heaps](05-core-patterns/14-top-k-and-heaps.md) `T1` · 13 problems
- [ ] [Two Heaps](05-core-patterns/15-two-heaps.md) `T1` · 4 problems
- [ ] [K-Way Merge](05-core-patterns/16-k-way-merge.md) `T1` · 8 problems
- [ ] [Bit Manipulation](05-core-patterns/17-bit-manipulation.md) `T1` · 20 problems
- [ ] [Contribution Technique](05-core-patterns/18-contribution-technique.md) `T2` · 7 problems
- [ ] [Ordered Set Patterns](05-core-patterns/19-ordered-set-patterns.md) `T1` · 4 problems
- [ ] [Offline Query Processing](05-core-patterns/20-offline-query-processing.md) `T2` · 5 problems
- [ ] [Transform the Input](05-core-patterns/21-transform-the-input.md) `T2` · 6 problems
- [ ] [Left and Right Scans](05-core-patterns/22-left-and-right-scans.md) `T1` · 6 problems
- [ ] [Interactive Problems](05-core-patterns/23-interactive-problems.md) `T2` · 4 problems

### Recursion, backtracking, divide and conquer, greedy

How to think recursively, how to search all choices, and when a simple choice is enough.

- [ ] [Recursion From Zero](06-recursion-backtracking-greedy/01-recursion-from-zero.md) `T1` · 10 problems
- [ ] [Backtracking: Subsets](06-recursion-backtracking-greedy/02-backtracking-subsets.md) `T1` · 8 problems
- [ ] [Backtracking: Permutations and Combinations](06-recursion-backtracking-greedy/03-backtracking-permutations-combinations.md) `T1` · 10 problems
- [ ] [Backtracking: Constraint Search](06-recursion-backtracking-greedy/04-backtracking-constraint-search.md) `T1` · 15 problems
- [ ] [Divide and Conquer](06-recursion-backtracking-greedy/05-divide-and-conquer.md) `T2` · 7 problems
- [ ] [Greedy Foundations](06-recursion-backtracking-greedy/06-greedy-foundations.md) `T1` · 16 problems
- [ ] [Classic Greedy Algorithms](06-recursion-backtracking-greedy/07-greedy-classics.md) `T1` · 11 problems
- [ ] [Meet in the Middle](06-recursion-backtracking-greedy/08-meet-in-the-middle.md) `T2` · 5 problems
- [ ] [NP-Hard Problems and Approximation](06-recursion-backtracking-greedy/09-np-hard-and-approximation.md) `T3` · 6 problems

### Trees

Binary trees, BSTs, AVL, red-black, splay, treap, B-trees, heaps and tries.

- [ ] [Binary Trees From Zero](07-trees/01-binary-tree-from-zero.md) `T1` · 5 problems
- [ ] [Tree Traversals](07-trees/02-tree-traversals.md) `T1` · 12 problems
- [ ] [Tree DFS Problems](07-trees/03-tree-dfs-problems.md) `T1` · 27 problems
- [ ] [Tree BFS Problems](07-trees/04-tree-bfs-problems.md) `T1` · 16 problems
- [ ] [Tree Construction and Serialization](07-trees/05-tree-construction-and-serialization.md) `T1` · 12 problems
- [ ] [Binary Search Trees From Zero](07-trees/06-bst-from-zero.md) `T1` · 16 problems
- [ ] [AVL Trees](07-trees/07-avl-tree.md) `T1` · 10 problems
- [ ] [Red-Black Trees](07-trees/08-red-black-tree.md) `T2` · 2 problems
- [ ] [Splay Trees and Treaps](07-trees/09-splay-tree-and-treap.md) `T3` · 4 problems
- [ ] [B-Trees and B+ Trees](07-trees/10-b-tree-and-b-plus-tree.md) `T2` · 3 problems
- [ ] [Heaps and Priority Queues From Zero](07-trees/11-heap-from-zero.md) `T1` · 9 problems
- [ ] [Advanced Heaps](07-trees/12-advanced-heaps.md) `T3` · 4 problems
- [ ] [Trie (Prefix Tree)](07-trees/13-trie.md) `T1` · 13 problems
- [ ] [N-ary and General Trees](07-trees/14-n-ary-trees.md) `T2` · 8 problems
- [ ] [More Tree Types](07-trees/15-more-tree-types.md) `T3` · 3 problems

### Graphs

From what a graph is to shortest paths, spanning trees, strong components, flows and matching.

- [ ] [Graphs From Zero](08-graphs/01-graph-from-zero.md) `T1` · 5 problems
- [ ] [BFS and DFS](08-graphs/02-bfs-and-dfs.md) `T1` · 9 problems
- [ ] [Grid Graphs](08-graphs/03-grid-graphs.md) `T1` · 13 problems
- [ ] [BFS Shortest Path Patterns](08-graphs/04-bfs-shortest-path-patterns.md) `T1` · 20 problems
- [ ] [Cycle Detection and Bipartite Graphs](08-graphs/05-cycle-detection-and-bipartite.md) `T1` · 9 problems
- [ ] [Topological Sort](08-graphs/06-topological-sort.md) `T1` · 11 problems
- [ ] [Union-Find (Disjoint Set Union)](08-graphs/07-union-find.md) `T1` · 13 problems
- [ ] [Dijkstra's Algorithm](08-graphs/08-dijkstra.md) `T1` · 14 problems
- [ ] [Bellman-Ford and SPFA](08-graphs/09-bellman-ford-and-spfa.md) `T1` · 7 problems
- [ ] [Floyd-Warshall and All-Pairs Paths](08-graphs/10-floyd-warshall-and-all-pairs.md) `T1` · 7 problems
- [ ] [Minimum Spanning Trees](08-graphs/11-minimum-spanning-tree.md) `T1` · 7 problems
- [ ] [Strongly Connected Components](08-graphs/12-strongly-connected-components.md) `T2` · 5 problems
- [ ] [Bridges and Articulation Points](08-graphs/13-bridges-and-articulation-points.md) `T2` · 4 problems
- [ ] [Euler and Hamiltonian Paths](08-graphs/14-euler-and-hamiltonian-paths.md) `T2` · 6 problems
- [ ] [Network Flow](08-graphs/15-network-flow.md) `T3` · 6 problems
- [ ] [Bipartite Matching](08-graphs/16-bipartite-matching.md) `T3` · 7 problems
- [ ] [2-SAT](08-graphs/17-two-sat.md) `T3` · 2 problems
- [ ] [Graph Modeling Tricks](08-graphs/18-graph-modeling-tricks.md) `T1` · 2 problems
- [ ] [Cuts, General Matching and Graph Theory](08-graphs/19-cuts-and-general-matching.md) `T3` · 3 problems

### Dynamic programming

From Fibonacci to digit DP and advanced optimizations, with a method for finding the state.

- [ ] [Dynamic Programming From Zero](09-dynamic-programming/01-dp-from-zero.md) `T1` · 5 problems
- [ ] [1D Dynamic Programming](09-dynamic-programming/02-one-dimensional-dp.md) `T1` · 18 problems
- [ ] [Grid DP](09-dynamic-programming/03-grid-dp.md) `T1` · 11 problems
- [ ] [0/1 Knapsack](09-dynamic-programming/04-zero-one-knapsack.md) `T1` · 15 problems
- [ ] [Unbounded Knapsack](09-dynamic-programming/05-unbounded-knapsack.md) `T1` · 9 problems
- [ ] [Longest Increasing Subsequence](09-dynamic-programming/06-longest-increasing-subsequence.md) `T1` · 13 problems
- [ ] [LCS and Edit Distance](09-dynamic-programming/07-lcs-and-edit-distance.md) `T1` · 12 problems
- [ ] [Palindrome DP](09-dynamic-programming/08-palindrome-dp.md) `T1` · 5 problems
- [ ] [Interval DP](09-dynamic-programming/09-interval-dp.md) `T2` · 11 problems
- [ ] [State Machine DP](09-dynamic-programming/10-state-machine-dp.md) `T1` · 8 problems
- [ ] [Tree DP](09-dynamic-programming/11-tree-dp.md) `T2` · 7 problems
- [ ] [Bitmask DP](09-dynamic-programming/12-bitmask-dp.md) `T2` · 11 problems
- [ ] [Digit DP](09-dynamic-programming/13-digit-dp.md) `T2` · 8 problems
- [ ] [Counting and Probability DP](09-dynamic-programming/14-counting-and-probability-dp.md) `T2` · 10 problems
- [ ] [DP Optimizations](09-dynamic-programming/15-dp-optimizations.md) `T3` · 8 problems
- [ ] [DP State Design Tricks](09-dynamic-programming/16-dp-state-design-tricks.md) `T2` · 4 problems

### String algorithms

Fast pattern matching, palindromes, rolling hashes and suffix structures.

- [ ] [Palindromes and Manacher's Algorithm](10-string-algorithms/01-palindromes-and-manacher.md) `T1` · 7 problems
- [ ] [KMP String Matching](10-string-algorithms/02-kmp.md) `T1` · 7 problems
- [ ] [Z-Algorithm](10-string-algorithms/03-z-algorithm.md) `T2` · 4 problems
- [ ] [Rabin-Karp and Rolling Hash](10-string-algorithms/04-rabin-karp-and-rolling-hash.md) `T1` · 5 problems
- [ ] [Aho-Corasick](10-string-algorithms/05-aho-corasick.md) `T3` · 4 problems
- [ ] [Suffix Arrays and LCP](10-string-algorithms/06-suffix-arrays-and-lcp.md) `T3` · 7 problems
- [ ] [Suffix Automaton and Suffix Tree](10-string-algorithms/07-suffix-automaton-and-suffix-tree.md) `T3` · 4 problems
- [ ] [Finite Automata and Regex](10-string-algorithms/08-finite-automata-and-regex.md) `T3` · 4 problems
- [ ] [Data Compression](10-string-algorithms/09-data-compression.md) `T3` · 4 problems

### Math, geometry and game theory

The maths you need for problems: number theory, modular arithmetic, combinatorics, randomness, geometry and games.

- [ ] [Number Basics](11-math-geometry-games/01-number-basics.md) `T1` · 15 problems
- [ ] [Primes and the Sieve](11-math-geometry-games/02-primes-and-sieve.md) `T1` · 8 problems
- [ ] [Modular Arithmetic](11-math-geometry-games/03-modular-arithmetic.md) `T1` · 8 problems
- [ ] [Combinatorics](11-math-geometry-games/04-combinatorics.md) `T1` · 11 problems
- [ ] [Matrix Exponentiation](11-math-geometry-games/05-matrix-exponentiation.md) `T2` · 5 problems
- [ ] [Randomized Algorithms](11-math-geometry-games/06-randomized-algorithms.md) `T2` · 8 problems
- [ ] [Computational Geometry](11-math-geometry-games/07-computational-geometry.md) `T2` · 13 problems
- [ ] [Game Theory](11-math-geometry-games/08-game-theory.md) `T2` · 11 problems
- [ ] [Gaussian Elimination and XOR Basis](11-math-geometry-games/09-gaussian-elimination-and-xor-basis.md) `T3` · 3 problems
- [ ] [FFT and NTT](11-math-geometry-games/10-fft-and-ntt.md) `T3` · 3 problems
- [ ] [GCD Counting and Mobius Inversion](11-math-geometry-games/11-gcd-counting-and-mobius.md) `T3` · 4 problems
- [ ] [Advanced Number Theory](11-math-geometry-games/12-advanced-number-theory.md) `T3` · 4 problems

### Advanced data structures

Range queries, order statistics, tree queries and the probabilistic structures used at scale.

- [ ] [Segment Tree](12-advanced-data-structures/01-segment-tree.md) `T2` · 5 problems
- [ ] [Segment Tree With Lazy Propagation](12-advanced-data-structures/02-segment-tree-lazy-propagation.md) `T2` · 6 problems
- [ ] [Fenwick Tree (Binary Indexed Tree)](12-advanced-data-structures/03-fenwick-tree.md) `T2` · 6 problems
- [ ] [Sparse Table and Range Minimum Queries](12-advanced-data-structures/04-sparse-table-and-rmq.md) `T2` · 4 problems
- [ ] [Sqrt Decomposition and Mo's Algorithm](12-advanced-data-structures/05-sqrt-decomposition-and-mos-algorithm.md) `T3` · 2 problems
- [ ] [Persistent Data Structures](12-advanced-data-structures/06-persistent-data-structures.md) `T3` · 4 problems
- [ ] [Order Statistics and Policy-Based Trees](12-advanced-data-structures/07-order-statistics-and-pbds.md) `T3` · 4 problems
- [ ] [Skip List](12-advanced-data-structures/08-skip-list.md) `T2` · 1 problems
- [ ] [LCA and Binary Lifting](12-advanced-data-structures/09-lca-and-binary-lifting.md) `T2` · 8 problems
- [ ] [Heavy-Light and Centroid Decomposition](12-advanced-data-structures/10-heavy-light-and-centroid-decomposition.md) `T3` · 3 problems
- [ ] [Probabilistic Data Structures](12-advanced-data-structures/11-probabilistic-data-structures.md) `T3` · 4 problems
- [ ] [Spatial Data Structures](12-advanced-data-structures/12-spatial-data-structures.md) `T3` · 4 problems

### Design problems

Problems that ask you to build a class: caches, iterators, schedulers, and small systems.

- [ ] [LRU and LFU Cache](13-design-problems/01-lru-and-lfu-cache.md) `T1` · 3 problems
- [ ] [Stack and Queue Design Problems](13-design-problems/02-stack-and-queue-design.md) `T1` · 5 problems
- [ ] [Iterators](13-design-problems/03-iterators.md) `T1` · 9 problems
- [ ] [Hashing and Randomized Design](13-design-problems/04-hashing-and-randomized-design.md) `T1` · 11 problems
- [ ] [System-Style Design Problems](13-design-problems/05-system-style-design.md) `T2` · 14 problems
- [ ] [Concurrency Basics](13-design-problems/06-concurrency-basics.md) `T2` · 11 problems

### Interview practice

Ranked problem lists, timed mock sets and last-minute revision.

- [ ] [The Must-Do 100](14-interview-practice/01-must-do-100.md) `T1`
- [ ] [Famous Problem Lists Mapped to This Guide](14-interview-practice/02-famous-lists-mapped.md) `T1`
- [ ] [Online Assessment Playbook](14-interview-practice/03-online-assessment-playbook.md) `T1` · 2 problems
- [ ] [Mock Interview Sets](14-interview-practice/04-mock-interview-sets.md) `T1`
- [ ] [Edge Cases and Testing Checklist](14-interview-practice/05-edge-cases-and-testing-checklist.md) `T1`
- [ ] [Common Bugs and How to Find Them](14-interview-practice/06-common-bugs-in-cpp.md) `T1`
- [ ] [Template Cheat Sheet](14-interview-practice/07-template-cheat-sheet.md) `T1`
- [ ] [Last-Night Revision](14-interview-practice/08-last-night-revision.md) `T1`
- [ ] [Online Assessment Tasks Mapped](14-interview-practice/09-online-assessment-tasks-mapped.md) `T1`
<!-- index:end -->
