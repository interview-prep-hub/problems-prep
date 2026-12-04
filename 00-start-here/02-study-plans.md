# Study Plans

> **Level:** Beginner · **Priority:** T1 · **Time:** 20 min · **Read first:** [How to Use This Guide](01-how-to-use-this-guide.md) · **Next:** [Big-O From Zero](03-big-o-from-zero.md)

This page tells you what to study on each day. Pick one plan by the time you have, then follow its table.

## Quick revision

- Choose by **weeks left** and **hours you can really give**. There are plans for 2 weeks, 6 weeks, 12 weeks and 6 months.
- `T1` means asked often, `T2` asked sometimes, `T3` asked rarely. When time is short, study `T1` first.
- Every week has study days and a review day.
- Start each study day with the reviews that are due. Then learn new things.
- Before you open a solution, say the pattern and the words that gave it away.
- Code from an empty file. Reading a solution is not solving it.
- Behind schedule? Cut problems: from the end of a day in the 2 week plan, from the end of each chapter's list in the 6 and 12 week plans. Keep the review days.
- Stop new topics on the last day.

## 1. Choose your plan

| Time left | Study time this plan needs | What it covers | Problems listed to code | Go to |
|---|---|---|---|---|
| 2 weeks | 4 to 5 hours a day | The core patterns only | 76 | [Two weeks](#5-two-week-plan) |
| 6 weeks | 4 to 5 hours on each of 6 days, plus a review day | The main `T1` topics | 194 | [Six weeks](#6-six-week-plan) |
| 12 weeks | 4 to 5 hours on each of 6 days, plus a review day | Every `T1` chapter in parts 02 to 13 | 324 | [Twelve weeks](#7-twelve-week-plan) |
| 6 months | About 4 hours on each of 5 days, plus a review day | Every `T1` and `T2` chapter | About half of each chapter's solved problems | [Six months](#8-six-month-plan) |

The hours are estimates, partly based on the **Time** line at the top of each chapter. Your speed will be different. After the first week, compare the plan with what you really did, and adjust.

**You have fewer hours.** Use one of these fixes. Do not just read faster.

| Your case | Fix |
|---|---|
| About half the hours, 2 week plan | Do only the first half of the problems in each row |
| About half the hours, 6 week plan | Do only the first half of the problems listed for each chapter |
| About half the hours, but twice the weeks | Spread each study day over two days |
| About 15 hours a week for 6 months | Use the [six-month table](#8-six-month-plan) and skip the `T2` chapters |
| Only one or two days | Read [Pattern Cards](../01-pattern-recognition/06-pattern-cards.md) and [Last-Night Revision](../14-interview-practice/08-last-night-revision.md) |
| Your first round is an online test | Add [Online Assessment Playbook](../14-interview-practice/03-online-assessment-playbook.md) in the first week |
| You cannot yet write simple loops with ease | Do [Logic Building Warm-Ups](06-logic-building-warm-ups.md) before day 1 |

If you already know the basics and want one ranked list instead of a calendar, use [The Must-Do 100](../14-interview-practice/01-must-do-100.md).

## 2. Daily routine

### A normal study day (about 4 hours 40 minutes)

| Order | Block | Minutes | What you do |
|---|---|---|---|
| 1 | Review | 30 | Redo the old problems that are due today |
| 2 | Learn | 75 | Read `Quick revision`, `How to recognize it` and the main idea. Trace one dry run on paper |
| 3 | Solve | 150 | Work through the day's problems, in order. Move unfinished ones to the review day |
| 4 | Recognize | 15 | Name the pattern for a few drills, without code: [Easy](../01-pattern-recognition/09-recognition-drills-easy.md), then [Medium](../01-pattern-recognition/10-recognition-drills-medium.md), then [Hard](../01-pattern-recognition/11-recognition-drills-hard.md) |
| 5 | Log | 10 | Write one line for each problem: pattern, clue, mistake, next review date |

Take short breaks between the blocks. With only 2 hours, use 15, 30, 70, 0 and 5 minutes, and solve fewer problems.

### One problem

1. Read only the **Problem** and **Example** parts. Cover the rest.
2. Say the brute force (the plain way that tries everything). Then say your pattern and the words that point to it.
3. Set a timer: 15 minutes for Easy, 30 for Medium, 45 for Hard.
4. Stuck? Open one hint at a time: `Pattern` and `How to recognize it`, then `Key idea`, then the dry run if there is one, then the code. Try again after each.
5. If you read the code, close it. Write it again from an empty file and test it.
6. Say the time and space complexity aloud, with the reason.

### Reviews

Review each problem again and again, with growing gaps of 1, 3, 7, 14 and 30 days. If you fail a review, go back to a gap of 1 day. In a short plan you will not reach the long gaps, and that is fine. [How to Use This Guide](01-how-to-use-this-guide.md) explains the method with an example.

### The review day

1. Solve again, from an empty file, the problems you failed this week.
2. Read the `Quick revision` of this week's chapters.
3. Do the drills or the timed set that your plan lists. Speak aloud as in a real interview.

A timed set may use a topic you have not studied yet. Try it anyway, because real problems also arrive without warning.

## 3. What to skip when time is short

Skip from the top of this list. Stop when the plan fits your time.

| Skip order | What to skip | Why it is safe, and the exception |
|---|---|---|
| 1 | `T3` chapters | Asked rarely. Exception: your target company is known to ask them |
| 2 | The `Practice list` of each chapter | The solved problems teach the pattern first |
| 3 | `T2` chapters | Asked less often than `T1`. If you expect very hard rounds, keep Segment Tree, Fenwick Tree, Tree DP and Bitmask DP |
| 4 | The `Hard` problems late in a chapter | Learn the Easy and Medium forms first |
| 5 | Long background sections | [Big-O From Zero](03-big-o-from-zero.md) and [How to Solve Any Problem](05-how-to-solve-any-problem.md) start with a "Short of time?" line. Follow it |

**Never skip these:**

- `How to recognize it` in every chapter you open. Choosing the tool is the first thing you must do.
- Writing code yourself.
- Review days.
- [How to Solve Any Problem](05-how-to-solve-any-problem.md), because it covers what to say and do in the interview.

## 4. Which parts are T1 only

For a `T1`-only path, study every chapter except the ones in the last column. Hours are the sum of the **Time** lines, rounded for each part. This page is not counted.

| Part | T1 chapters, hours | Not T1: skip these on a T1-only path |
|---|---|---|
| 00 Start here | 5 of 6, about 12 h | **T2:** [Amortized Analysis](07-amortized-analysis.md) |
| 01 Pattern recognition | 12 of 13, about 30 h | **T2:** [When to Use Advanced Structures](../01-pattern-recognition/13-when-to-use-advanced-structures.md) |
| 02 Arrays, strings, hashing | 6 of 8, about 27 h | **T2:** [Simulation, Enumeration and Brainteasers](../02-arrays-strings-hashing/06-simulation-and-enumeration.md). **T3:** [Advanced Hashing](../02-arrays-strings-hashing/08-advanced-hashing.md) |
| 03 Linked lists, stacks, queues | 8 of 10, about 26 h | **T2:** [Circular Linked Lists](../03-linked-lists-stacks-queues/03-circular-linked-lists.md). **T3:** [Array-Based Lists and Memory](../03-linked-lists-stacks-queues/10-array-based-lists-and-memory.md) |
| 04 Sorting and searching | 5 of 9, about 22 h | **T2:** [Elementary Sorts](../04-sorting-searching/01-elementary-sorts.md), [Counting, Radix and Bucket Sort](../04-sorting-searching/04-non-comparison-sorts.md). **T3:** [Other Searching Algorithms](../04-sorting-searching/08-other-searches.md), [External Sorting and Sorting Networks](../04-sorting-searching/09-external-sorting-and-sorting-networks.md) |
| 05 Core patterns | 19 of 23, about 69 h | **T2:** [Contribution Technique](../05-core-patterns/18-contribution-technique.md), [Offline Query Processing](../05-core-patterns/20-offline-query-processing.md), [Transform the Input](../05-core-patterns/21-transform-the-input.md), [Interactive Problems](../05-core-patterns/23-interactive-problems.md) |
| 06 Recursion, backtracking, greedy | 6 of 9, about 26 h | **T2:** [Divide and Conquer](../06-recursion-backtracking-greedy/05-divide-and-conquer.md), [Meet in the Middle](../06-recursion-backtracking-greedy/08-meet-in-the-middle.md). **T3:** [NP-Hard Problems and Approximation](../06-recursion-backtracking-greedy/09-np-hard-and-approximation.md) |
| 07 Trees | 9 of 15, about 40 h | **T2:** [Red-Black Trees](../07-trees/08-red-black-tree.md), [B-Trees and B+ Trees](../07-trees/10-b-tree-and-b-plus-tree.md), [N-ary and General Trees](../07-trees/14-n-ary-trees.md). **T3:** [Splay Trees and Treaps](../07-trees/09-splay-tree-and-treap.md), [Advanced Heaps](../07-trees/12-advanced-heaps.md), [More Tree Types](../07-trees/15-more-tree-types.md) |
| 08 Graphs | 12 of 19, about 48 h | **T2:** [Strongly Connected Components](../08-graphs/12-strongly-connected-components.md), [Bridges and Articulation Points](../08-graphs/13-bridges-and-articulation-points.md), [Euler and Hamiltonian Paths](../08-graphs/14-euler-and-hamiltonian-paths.md). **T3:** [Network Flow](../08-graphs/15-network-flow.md), [Bipartite Matching](../08-graphs/16-bipartite-matching.md), [2-SAT](../08-graphs/17-two-sat.md), [Cuts, General Matching and Graph Theory](../08-graphs/19-cuts-and-general-matching.md) |
| 09 Dynamic programming | 9 of 16, about 40 h | **T2:** [Interval DP](../09-dynamic-programming/09-interval-dp.md), [Tree DP](../09-dynamic-programming/11-tree-dp.md), [Bitmask DP](../09-dynamic-programming/12-bitmask-dp.md), [Digit DP](../09-dynamic-programming/13-digit-dp.md), [Counting and Probability DP](../09-dynamic-programming/14-counting-and-probability-dp.md), [DP State Design Tricks](../09-dynamic-programming/16-dp-state-design-tricks.md). **T3:** [DP Optimizations](../09-dynamic-programming/15-dp-optimizations.md) |
| 10 String algorithms | 3 of 9, about 10 h | **T2:** [Z-Algorithm](../10-string-algorithms/03-z-algorithm.md). **T3:** [Aho-Corasick](../10-string-algorithms/05-aho-corasick.md), [Suffix Arrays and LCP](../10-string-algorithms/06-suffix-arrays-and-lcp.md), [Suffix Automaton and Suffix Tree](../10-string-algorithms/07-suffix-automaton-and-suffix-tree.md), [Finite Automata and Regex](../10-string-algorithms/08-finite-automata-and-regex.md), [Data Compression](../10-string-algorithms/09-data-compression.md) |
| 11 Math, geometry, games | 4 of 12, about 15 h | **T2:** [Matrix Exponentiation](../11-math-geometry-games/05-matrix-exponentiation.md), [Randomized Algorithms](../11-math-geometry-games/06-randomized-algorithms.md), [Computational Geometry](../11-math-geometry-games/07-computational-geometry.md), [Game Theory](../11-math-geometry-games/08-game-theory.md). **T3:** [Gaussian Elimination and XOR Basis](../11-math-geometry-games/09-gaussian-elimination-and-xor-basis.md), [FFT and NTT](../11-math-geometry-games/10-fft-and-ntt.md), [GCD Counting and Mobius Inversion](../11-math-geometry-games/11-gcd-counting-and-mobius.md), [Advanced Number Theory](../11-math-geometry-games/12-advanced-number-theory.md) |
| 12 Advanced data structures | None of 12 | **T2:** [Segment Tree](../12-advanced-data-structures/01-segment-tree.md), [Segment Tree With Lazy Propagation](../12-advanced-data-structures/02-segment-tree-lazy-propagation.md), [Fenwick Tree (Binary Indexed Tree)](../12-advanced-data-structures/03-fenwick-tree.md), [Sparse Table and Range Minimum Queries](../12-advanced-data-structures/04-sparse-table-and-rmq.md), [Skip List](../12-advanced-data-structures/08-skip-list.md), [LCA and Binary Lifting](../12-advanced-data-structures/09-lca-and-binary-lifting.md). **T3:** [Sqrt Decomposition and Mo's Algorithm](../12-advanced-data-structures/05-sqrt-decomposition-and-mos-algorithm.md), [Persistent Data Structures](../12-advanced-data-structures/06-persistent-data-structures.md), [Order Statistics and Policy-Based Trees](../12-advanced-data-structures/07-order-statistics-and-pbds.md), [Heavy-Light and Centroid Decomposition](../12-advanced-data-structures/10-heavy-light-and-centroid-decomposition.md), [Probabilistic Data Structures](../12-advanced-data-structures/11-probabilistic-data-structures.md), [Spatial Data Structures](../12-advanced-data-structures/12-spatial-data-structures.md) |
| 13 Design problems | 4 of 6, about 14 h | **T2:** [System-Style Design Problems](../13-design-problems/05-system-style-design.md), [Concurrency Basics](../13-design-problems/06-concurrency-basics.md) |
| 14 Interview practice | All chapters are T1 | Nothing |

In total, parts 00 to 13 have about 376 hours of `T1` reading and practice, about 121 hours of `T2` and about 84 hours of `T3`. Part 14 is practice material, so its time is not in these sums. The 2 and 6 week plans cover only a part of the `T1` hours. The 12 week plan opens every `T1` chapter in parts 02 to 13, but asks you to code only some of the problems.

## 5. Two-week plan

For each day, **skim** the listed chapters in the order shown: `Quick revision`, `How to recognize it` and the main template. Then solve the problems from left to right. The most important ones come first. All of them are free on LeetCode.

Some chapters lean on earlier ones that this plan skips. If something is unclear, read the `Quick revision` of the chapter named in its `Read first` line.

| Day | Topic | Skim these chapters | Solve, most important first |
|---|---|---|---|
| 1 | Method, arrays, hashing | [How to Solve Any Problem](05-how-to-solve-any-problem.md), [Constraints Tell You the Algorithm](../01-pattern-recognition/02-constraints-tell-you-the-algorithm.md), [Arrays From Zero](../02-arrays-strings-hashing/01-arrays-from-zero.md), [Hashing Patterns](../02-arrays-strings-hashing/04-hashing-patterns.md) | [Two Sum](05-how-to-solve-any-problem.md#p1-two-sum-leetcode-1-easy), [Contains Duplicate](../02-arrays-strings-hashing/04-hashing-patterns.md#p1-contains-duplicate-leetcode-217-easy), [Group Anagrams](../02-arrays-strings-hashing/04-hashing-patterns.md#p9-group-anagrams-leetcode-49-medium), [Longest Consecutive Sequence](../02-arrays-strings-hashing/04-hashing-patterns.md#p10-longest-consecutive-sequence-leetcode-128-medium), [Best Time to Buy and Sell Stock](../02-arrays-strings-hashing/01-arrays-from-zero.md#p5-best-time-to-buy-and-sell-stock-leetcode-121-easy), [Product of Array Except Self](../02-arrays-strings-hashing/01-arrays-from-zero.md#p8-product-of-array-except-self-leetcode-238-medium) |
| 2 | Two pointers | [Two Pointers: Opposite Ends](../05-core-patterns/01-two-pointers-opposite-ends.md), [Two Pointers: Same Direction](../05-core-patterns/02-two-pointers-same-direction.md) | [Valid Palindrome](../05-core-patterns/01-two-pointers-opposite-ends.md#p1-valid-palindrome-leetcode-125-easy), [Two Sum II - Input Array Is Sorted](../05-core-patterns/01-two-pointers-opposite-ends.md#p3-two-sum-ii---input-array-is-sorted-leetcode-167-medium), [3Sum](../05-core-patterns/01-two-pointers-opposite-ends.md#p4-3sum-leetcode-15-medium), [Container With Most Water](../05-core-patterns/01-two-pointers-opposite-ends.md#p10-container-with-most-water-leetcode-11-medium), [Move Zeroes](../05-core-patterns/02-two-pointers-same-direction.md#p2-move-zeroes-leetcode-283-easy), [Remove Duplicates from Sorted Array](../05-core-patterns/02-two-pointers-same-direction.md#p3-remove-duplicates-from-sorted-array-leetcode-26-easy) |
| 3 | Sliding window | [Sliding Window: Fixed Size](../05-core-patterns/04-sliding-window-fixed.md), [Sliding Window: Variable Size](../05-core-patterns/05-sliding-window-variable.md) | [Longest Substring Without Repeating Characters](../05-core-patterns/05-sliding-window-variable.md#p3-longest-substring-without-repeating-characters-leetcode-3-medium), [Minimum Size Subarray Sum](../05-core-patterns/05-sliding-window-variable.md#p2-minimum-size-subarray-sum-leetcode-209-medium), [Maximum Number of Vowels in a Substring of Given Length](../05-core-patterns/04-sliding-window-fixed.md#p5-maximum-number-of-vowels-in-a-substring-of-given-length-leetcode-1456-medium), [Find All Anagrams in a String](../05-core-patterns/04-sliding-window-fixed.md#p12-find-all-anagrams-in-a-string-leetcode-438-medium), [Max Consecutive Ones III](../05-core-patterns/05-sliding-window-variable.md#p4-max-consecutive-ones-iii-leetcode-1004-medium), [Minimum Window Substring](../05-core-patterns/05-sliding-window-variable.md#p7-minimum-window-substring-leetcode-76-hard) |
| 4 | Prefix sums, Kadane | [Prefix Sums](../05-core-patterns/06-prefix-sums.md), [How to Solve Any Problem](05-how-to-solve-any-problem.md), [Kadane's Algorithm](../05-core-patterns/08-kadane-and-subarray-dp.md) | [Subarray Sum Equals K](05-how-to-solve-any-problem.md#p2-subarray-sum-equals-k-leetcode-560-medium), [Range Sum Query - Immutable](../05-core-patterns/06-prefix-sums.md#p1-range-sum-query---immutable-leetcode-303-easy), [Find Pivot Index](../05-core-patterns/06-prefix-sums.md#p3-find-pivot-index-leetcode-724-easy), [Maximum Subarray](../05-core-patterns/08-kadane-and-subarray-dp.md#p1-maximum-subarray-leetcode-53-medium), [Contiguous Array](../05-core-patterns/06-prefix-sums.md#p8-contiguous-array-leetcode-525-medium), [Maximum Product Subarray](../05-core-patterns/08-kadane-and-subarray-dp.md#p4-maximum-product-subarray-leetcode-152-medium) |
| 5 | Binary search | [Binary Search Basics](../04-sorting-searching/06-binary-search-basics.md), [Binary Search on the Answer](../04-sorting-searching/07-binary-search-on-answer.md) | [Binary Search](../04-sorting-searching/06-binary-search-basics.md#p1-binary-search-leetcode-704-easy), [Find First and Last Position of Element in Sorted Array](../04-sorting-searching/06-binary-search-basics.md#p9-find-first-and-last-position-of-element-in-sorted-array-leetcode-34-medium), [Search in Rotated Sorted Array](../04-sorting-searching/06-binary-search-basics.md#p13-search-in-rotated-sorted-array-leetcode-33-medium), [Koko Eating Bananas](../04-sorting-searching/07-binary-search-on-answer.md#p1-koko-eating-bananas-leetcode-875-medium), [Find Minimum in Rotated Sorted Array](../04-sorting-searching/06-binary-search-basics.md#p12-find-minimum-in-rotated-sorted-array-leetcode-153-medium), [Capacity To Ship Packages Within D Days](../04-sorting-searching/07-binary-search-on-answer.md#p8-capacity-to-ship-packages-within-d-days-leetcode-1011-medium) |
| 6 | Linked lists | [Singly Linked List](../03-linked-lists-stacks-queues/01-singly-linked-list.md), [In-Place Linked List Reversal](../05-core-patterns/11-in-place-linked-list-reversal.md), [Fast and Slow Pointers](../05-core-patterns/03-fast-and-slow-pointers.md) | [Reverse Linked List](../05-core-patterns/11-in-place-linked-list-reversal.md#p1-reverse-linked-list-leetcode-206-easy), [Linked List Cycle](../05-core-patterns/03-fast-and-slow-pointers.md#p2-linked-list-cycle-leetcode-141-easy), [Merge Two Sorted Lists](../03-linked-lists-stacks-queues/01-singly-linked-list.md#p4-merge-two-sorted-lists-leetcode-21-easy), [Remove Nth Node From End of List](../03-linked-lists-stacks-queues/01-singly-linked-list.md#p9-remove-nth-node-from-end-of-list-leetcode-19-medium), [Reverse Linked List II](../05-core-patterns/11-in-place-linked-list-reversal.md#p3-reverse-linked-list-ii-leetcode-92-medium), [Linked List Cycle II](../05-core-patterns/03-fast-and-slow-pointers.md#p6-linked-list-cycle-ii-leetcode-142-medium) |
| 7 | Review | [Recognition Drills: Easy](../01-pattern-recognition/09-recognition-drills-easy.md) (set 1) | Solve again every problem you missed in days 1 to 6. Then one timed set from [Mock Interview Sets](../14-interview-practice/04-mock-interview-sets.md) |
| 8 | Stacks and heaps | [Stack From Zero](../03-linked-lists-stacks-queues/05-stack-from-zero.md), [Monotonic Stack](../05-core-patterns/12-monotonic-stack.md), [Heaps and Priority Queues From Zero](../07-trees/11-heap-from-zero.md), [Top K With Heaps](../05-core-patterns/14-top-k-and-heaps.md) | [Valid Parentheses](../03-linked-lists-stacks-queues/05-stack-from-zero.md#p1-valid-parentheses-leetcode-20-easy), [Daily Temperatures](../05-core-patterns/12-monotonic-stack.md#p3-daily-temperatures-leetcode-739-medium), [Top K Frequent Elements](../05-core-patterns/14-top-k-and-heaps.md#p4-top-k-frequent-elements-leetcode-347-medium), [Min Stack](../03-linked-lists-stacks-queues/05-stack-from-zero.md#p10-min-stack-leetcode-155-medium), [K Closest Points to Origin](../05-core-patterns/14-top-k-and-heaps.md#p5-k-closest-points-to-origin-leetcode-973-medium), [Largest Rectangle in Histogram](../05-core-patterns/12-monotonic-stack.md#p15-largest-rectangle-in-histogram-leetcode-84-hard) |
| 9 | Trees | [Tree Traversals](../07-trees/02-tree-traversals.md), [Tree DFS Problems](../07-trees/03-tree-dfs-problems.md), [Tree BFS Problems](../07-trees/04-tree-bfs-problems.md), [Binary Search Trees From Zero](../07-trees/06-bst-from-zero.md) | [Maximum Depth of Binary Tree](../07-trees/03-tree-dfs-problems.md#p1-maximum-depth-of-binary-tree-leetcode-104-easy), [Binary Tree Level Order Traversal](../07-trees/04-tree-bfs-problems.md#p2-binary-tree-level-order-traversal-leetcode-102-medium), [Validate Binary Search Tree](../07-trees/06-bst-from-zero.md#p6-validate-binary-search-tree-leetcode-98-medium), [Diameter of Binary Tree](../07-trees/03-tree-dfs-problems.md#p11-diameter-of-binary-tree-leetcode-543-easy), [Lowest Common Ancestor of a Binary Tree](../07-trees/03-tree-dfs-problems.md#p19-lowest-common-ancestor-of-a-binary-tree-leetcode-236-medium), [Binary Tree Right Side View](../07-trees/04-tree-bfs-problems.md#p5-binary-tree-right-side-view-leetcode-199-medium), [Invert Binary Tree](../07-trees/03-tree-dfs-problems.md#p3-invert-binary-tree-leetcode-226-easy), [Kth Smallest Element in a BST](../07-trees/06-bst-from-zero.md#p7-kth-smallest-element-in-a-bst-leetcode-230-medium) |
| 10 | Intervals, backtracking | [Recursion From Zero](../06-recursion-backtracking-greedy/01-recursion-from-zero.md), [Merge Intervals](../05-core-patterns/09-merge-intervals.md), [Backtracking: Subsets](../06-recursion-backtracking-greedy/02-backtracking-subsets.md), [Backtracking: Permutations and Combinations](../06-recursion-backtracking-greedy/03-backtracking-permutations-combinations.md), [Backtracking: Constraint Search](../06-recursion-backtracking-greedy/04-backtracking-constraint-search.md) | [Merge Intervals](../05-core-patterns/09-merge-intervals.md#p2-merge-intervals-leetcode-56-medium), [Subsets](../06-recursion-backtracking-greedy/02-backtracking-subsets.md#p2-subsets-leetcode-78-medium), [Permutations](../06-recursion-backtracking-greedy/03-backtracking-permutations-combinations.md#p2-permutations-leetcode-46-medium), [Insert Interval](../05-core-patterns/09-merge-intervals.md#p3-insert-interval-leetcode-57-medium), [Combination Sum](../06-recursion-backtracking-greedy/03-backtracking-permutations-combinations.md#p5-combination-sum-leetcode-39-medium), [Generate Parentheses](../06-recursion-backtracking-greedy/03-backtracking-permutations-combinations.md#p8-generate-parentheses-leetcode-22-medium), [Word Search](../06-recursion-backtracking-greedy/04-backtracking-constraint-search.md#p2-word-search-leetcode-79-medium) |
| 11 | Graphs | [Graphs From Zero](../08-graphs/01-graph-from-zero.md), [BFS and DFS](../08-graphs/02-bfs-and-dfs.md), [Grid Graphs](../08-graphs/03-grid-graphs.md), [BFS Shortest Path Patterns](../08-graphs/04-bfs-shortest-path-patterns.md), [Cycle Detection and Bipartite Graphs](../08-graphs/05-cycle-detection-and-bipartite.md), [Topological Sort](../08-graphs/06-topological-sort.md), [Dijkstra's Algorithm](../08-graphs/08-dijkstra.md) | [Number of Islands](../08-graphs/03-grid-graphs.md#p3-number-of-islands-leetcode-200-medium), [Course Schedule](../08-graphs/06-topological-sort.md#p1-course-schedule-leetcode-207-medium), [Clone Graph](../08-graphs/02-bfs-and-dfs.md#p5-clone-graph-leetcode-133-medium), [Rotting Oranges](../08-graphs/04-bfs-shortest-path-patterns.md#p2-rotting-oranges-leetcode-994-medium), [Number of Provinces](../08-graphs/02-bfs-and-dfs.md#p3-number-of-provinces-leetcode-547-medium), [Redundant Connection](../08-graphs/05-cycle-detection-and-bipartite.md#p3-redundant-connection-leetcode-684-medium), [Network Delay Time](../08-graphs/08-dijkstra.md#p1-network-delay-time-leetcode-743-medium) |
| 12 | Dynamic programming 1 | [Dynamic Programming From Zero](../09-dynamic-programming/01-dp-from-zero.md), [1D Dynamic Programming](../09-dynamic-programming/02-one-dimensional-dp.md), [Grid DP](../09-dynamic-programming/03-grid-dp.md) | [Climbing Stairs](../09-dynamic-programming/02-one-dimensional-dp.md#p1-climbing-stairs-leetcode-70-easy), [House Robber](../09-dynamic-programming/02-one-dimensional-dp.md#p4-house-robber-leetcode-198-medium), [Unique Paths](../09-dynamic-programming/03-grid-dp.md#p1-unique-paths-leetcode-62-medium), [Word Break](../09-dynamic-programming/02-one-dimensional-dp.md#p10-word-break-leetcode-139-medium), [Minimum Path Sum](../09-dynamic-programming/03-grid-dp.md#p3-minimum-path-sum-leetcode-64-medium), [Decode Ways](../09-dynamic-programming/02-one-dimensional-dp.md#p7-decode-ways-leetcode-91-medium) |
| 13 | DP 2, trie, design | [0/1 Knapsack](../09-dynamic-programming/04-zero-one-knapsack.md), [Unbounded Knapsack](../09-dynamic-programming/05-unbounded-knapsack.md), [Longest Increasing Subsequence](../09-dynamic-programming/06-longest-increasing-subsequence.md), [LCS and Edit Distance](../09-dynamic-programming/07-lcs-and-edit-distance.md), [Trie (Prefix Tree)](../07-trees/13-trie.md), [LRU and LFU Cache](../13-design-problems/01-lru-and-lfu-cache.md) | [Coin Change](../09-dynamic-programming/05-unbounded-knapsack.md#p3-coin-change-leetcode-322-medium), [LRU Cache](../13-design-problems/01-lru-and-lfu-cache.md#p1-lru-cache-leetcode-146-medium), [Longest Common Subsequence](../09-dynamic-programming/07-lcs-and-edit-distance.md#p1-longest-common-subsequence-leetcode-1143-medium), [Longest Increasing Subsequence](../09-dynamic-programming/06-longest-increasing-subsequence.md#p1-longest-increasing-subsequence-leetcode-300-medium), [Implement Trie (Prefix Tree)](../07-trees/13-trie.md#p1-implement-trie-prefix-tree-leetcode-208-medium), [Partition Equal Subset Sum](../09-dynamic-programming/04-zero-one-knapsack.md#p4-partition-equal-subset-sum-leetcode-416-medium) |
| 14 | Last day | [Last-Night Revision](../14-interview-practice/08-last-night-revision.md) | No new topics. Redo 4 problems you missed. Do one timed set from [Mock Interview Sets](../14-interview-practice/04-mock-interview-sets.md) |

**Left out on purpose:** many `T1` chapters have no day here. Examples are the chapters on strings, matrices, sorting, bit manipulation, math, greedy, Union-Find and most design topics. If you finish a day early, try [Jump Game](../06-recursion-backtracking-greedy/06-greedy-foundations.md#p6-jump-game-leetcode-55-medium), [Accounts Merge](../08-graphs/07-union-find.md#p5-accounts-merge-leetcode-721-medium), [Single Number](../05-core-patterns/17-bit-manipulation.md#p1-single-number-leetcode-136-easy), [Spiral Matrix](../02-arrays-strings-hashing/05-matrix-problems.md#p5-spiral-matrix-leetcode-54-medium) and [Longest Palindromic Substring](../10-string-algorithms/01-palindromes-and-manacher.md#p3-longest-palindromic-substring-leetcode-5-medium).

## 6. Six-week plan

`P4` means the solved problem numbered P4 in that chapter. For every chapter in a row, first read its `Quick revision`, `How to recognize it` and the sections your problems need. A few rows also name chapters after the word "Read". For those, the `Quick revision` is the minimum. As in the two-week plan, use a `Read first` chapter when something is unclear.

Days 1 and 2 have a lot of reading. In [Big-O From Zero](03-big-o-from-zero.md) and [How to Solve Any Problem](05-how-to-solve-any-problem.md), follow the "Short of time?" line. In the C++ chapter, read only what is new to you.

### Week 1: method, arrays, hashing, pointers

| Day | Chapters, and the problems to solve in each |
|---|---|
| 1 | Read [How to Use This Guide](01-how-to-use-this-guide.md), [Big-O From Zero](03-big-o-from-zero.md), [C++ and the STL for Problem Solving](04-cpp-stl-for-problem-solving.md). Solve: [Arrays From Zero](../02-arrays-strings-hashing/01-arrays-from-zero.md): P1, P5 |
| 2 | Read [How to Solve Any Problem](05-how-to-solve-any-problem.md), [How to Recognize Any Problem](../01-pattern-recognition/01-how-to-recognize-any-problem.md), [Constraints Tell You the Algorithm](../01-pattern-recognition/02-constraints-tell-you-the-algorithm.md). Solve: [How to Solve Any Problem](05-how-to-solve-any-problem.md): P1; [Arrays From Zero](../02-arrays-strings-hashing/01-arrays-from-zero.md): P6, P8 |
| 3 | [Strings From Zero](../02-arrays-strings-hashing/02-strings-from-zero.md): P2, P4, P9; [Hash Tables From Zero](../02-arrays-strings-hashing/03-hash-tables-from-zero.md): P2 |
| 4 | [Hashing Patterns](../02-arrays-strings-hashing/04-hashing-patterns.md): P1, P9, P10, P11 |
| 5 | [Two Pointers: Opposite Ends](../05-core-patterns/01-two-pointers-opposite-ends.md): P1, P3, P4, P10, P13 |
| 6 | [Two Pointers: Same Direction](../05-core-patterns/02-two-pointers-same-direction.md): P2, P3, P4; [Sliding Window: Fixed Size](../05-core-patterns/04-sliding-window-fixed.md): P5, P11, P12 |
| 7 | Review. [Recognition Drills: Easy](../01-pattern-recognition/09-recognition-drills-easy.md): sets 1 and 2 |

### Week 2: windows, sums, binary search, lists

| Day | Chapters, and the problems to solve in each |
|---|---|
| 8 | [Sliding Window: Variable Size](../05-core-patterns/05-sliding-window-variable.md): P2, P3, P4, P5, P6 |
| 9 | [Sliding Window: Variable Size](../05-core-patterns/05-sliding-window-variable.md): P7, P8; [Matrix Problems](../02-arrays-strings-hashing/05-matrix-problems.md): P5, P7, P8 |
| 10 | [Prefix Sums](../05-core-patterns/06-prefix-sums.md): P1, P3, P8, P9; [How to Solve Any Problem](05-how-to-solve-any-problem.md): P2; [Kadane's Algorithm](../05-core-patterns/08-kadane-and-subarray-dp.md): P1, P4, P5 |
| 11 | [Binary Search Basics](../04-sorting-searching/06-binary-search-basics.md): P1, P3, P9, P11, P12, P13 |
| 12 | [Binary Search on the Answer](../04-sorting-searching/07-binary-search-on-answer.md): P1, P6, P8, P11; [Binary Search Basics](../04-sorting-searching/06-binary-search-basics.md): P20 |
| 13 | [Singly Linked List](../03-linked-lists-stacks-queues/01-singly-linked-list.md): P4, P9, P12; [Fast and Slow Pointers](../05-core-patterns/03-fast-and-slow-pointers.md): P1, P2, P6, P11 |
| 14 | Review. [Recognition Drills: Easy](../01-pattern-recognition/09-recognition-drills-easy.md): sets 3 to 5. One screening set from [Mock Interview Sets](../14-interview-practice/04-mock-interview-sets.md) |

### Week 3: stacks, recursion, sorting, intervals, backtracking

| Day | Chapters, and the problems to solve in each |
|---|---|
| 15 | [Stack From Zero](../03-linked-lists-stacks-queues/05-stack-from-zero.md): P1, P10, P13, P14; [Monotonic Stack](../05-core-patterns/12-monotonic-stack.md): P2, P3 |
| 16 | [Recursion From Zero](../06-recursion-backtracking-greedy/01-recursion-from-zero.md): P6, P8; [In-Place Linked List Reversal](../05-core-patterns/11-in-place-linked-list-reversal.md): P1, P2, P3, P5 |
| 17 | Read [Queue From Zero](../03-linked-lists-stacks-queues/07-queue-from-zero.md), [Deque: Double-Ended Queue](../03-linked-lists-stacks-queues/09-deque.md). Solve: [Monotonic Stack](../05-core-patterns/12-monotonic-stack.md): P12, P15; [Stacks for Expressions and Parentheses](../03-linked-lists-stacks-queues/06-stack-expressions-and-parentheses.md): P8, P13; [Monotonic Queue](../05-core-patterns/13-monotonic-queue.md): P1 |
| 18 | [Sorting With a Custom Order](../04-sorting-searching/05-custom-sorting.md): P5, P6; [Merge Intervals](../05-core-patterns/09-merge-intervals.md): P2, P3, P6; [Difference Arrays and Sweep Line](../05-core-patterns/07-difference-array-and-sweep-line.md): P4, P5, P9 |
| 19 | Read [Elementary Sorts](../04-sorting-searching/01-elementary-sorts.md). Solve: [Merge Sort](../04-sorting-searching/02-merge-sort.md): P1, P3; [Backtracking: Subsets](../06-recursion-backtracking-greedy/02-backtracking-subsets.md): P2, P4; [Backtracking: Permutations and Combinations](../06-recursion-backtracking-greedy/03-backtracking-permutations-combinations.md): P1, P2 |
| 20 | [Backtracking: Permutations and Combinations](../06-recursion-backtracking-greedy/03-backtracking-permutations-combinations.md): P5, P6, P8; [Backtracking: Constraint Search](../06-recursion-backtracking-greedy/04-backtracking-constraint-search.md): P2, P3, P9; [Cyclic Sort and Index as Hash](../05-core-patterns/10-cyclic-sort.md): P1, P4, P7 |
| 21 | Review. [Recognition Drills: Medium](../01-pattern-recognition/10-recognition-drills-medium.md): set 1. One screening set |

### Week 4: trees, heaps, tries

| Day | Chapters, and the problems to solve in each |
|---|---|
| 22 | Read [Binary Trees From Zero](../07-trees/01-binary-tree-from-zero.md). Solve: [Tree Traversals](../07-trees/02-tree-traversals.md): P1, P2, P3; [Tree DFS Problems](../07-trees/03-tree-dfs-problems.md): P1, P3, P4, P7 |
| 23 | [Tree DFS Problems](../07-trees/03-tree-dfs-problems.md): P11, P12, P19, P25, P26 |
| 24 | [Tree BFS Problems](../07-trees/04-tree-bfs-problems.md): P2, P5, P7, P12; [Tree Construction and Serialization](../07-trees/05-tree-construction-and-serialization.md): P3, P11 |
| 25 | [Binary Search Trees From Zero](../07-trees/06-bst-from-zero.md): P1, P6, P7, P9, P10 |
| 26 | [Heaps and Priority Queues From Zero](../07-trees/11-heap-from-zero.md): P3, P4; [Top K With Heaps](../05-core-patterns/14-top-k-and-heaps.md): P1, P4, P5; [Quick Sort and Quickselect](../04-sorting-searching/03-quick-sort-and-quickselect.md): P4 |
| 27 | [Two Heaps](../05-core-patterns/15-two-heaps.md): P1; [K-Way Merge](../05-core-patterns/16-k-way-merge.md): P1, P2; [Trie (Prefix Tree)](../07-trees/13-trie.md): P1, P5, P9 |
| 28 | Review. [Recognition Drills: Medium](../01-pattern-recognition/10-recognition-drills-medium.md): set 2. One set from the on-site Medium group |

### Week 5: graphs and greedy

| Day | Chapters, and the problems to solve in each |
|---|---|
| 29 | Read [Graphs From Zero](../08-graphs/01-graph-from-zero.md). Solve: [BFS and DFS](../08-graphs/02-bfs-and-dfs.md): P1, P3, P5; [Grid Graphs](../08-graphs/03-grid-graphs.md): P1, P3, P4 |
| 30 | [Grid Graphs](../08-graphs/03-grid-graphs.md): P8, P9; [BFS Shortest Path Patterns](../08-graphs/04-bfs-shortest-path-patterns.md): P1, P2, P10 |
| 31 | [Cycle Detection and Bipartite Graphs](../08-graphs/05-cycle-detection-and-bipartite.md): P3, P4; [Topological Sort](../08-graphs/06-topological-sort.md): P1, P2, P4 |
| 32 | [Union-Find (Disjoint Set Union)](../08-graphs/07-union-find.md): P2, P5, P8; [Minimum Spanning Trees](../08-graphs/11-minimum-spanning-tree.md): P1, P4 |
| 33 | [Dijkstra's Algorithm](../08-graphs/08-dijkstra.md): P1, P5, P9; [Bellman-Ford and SPFA](../08-graphs/09-bellman-ford-and-spfa.md): P2 |
| 34 | [Greedy Foundations](../06-recursion-backtracking-greedy/06-greedy-foundations.md): P6, P7, P8, P9; [Classic Greedy Algorithms](../06-recursion-backtracking-greedy/07-greedy-classics.md): P7; [Bit Manipulation](../05-core-patterns/17-bit-manipulation.md): P1, P5 |
| 35 | Review. [Recognition Drills: Medium](../01-pattern-recognition/10-recognition-drills-medium.md): set 3. Read [Lookalike Patterns: How to Tell Them Apart](../01-pattern-recognition/07-lookalike-patterns.md) |

### Week 6: dynamic programming, design, final practice

| Day | Chapters, and the problems to solve in each |
|---|---|
| 36 | [Dynamic Programming From Zero](../09-dynamic-programming/01-dp-from-zero.md): P1; [1D Dynamic Programming](../09-dynamic-programming/02-one-dimensional-dp.md): P1, P4, P5, P7, P10 |
| 37 | [Grid DP](../09-dynamic-programming/03-grid-dp.md): P1, P3, P6; [0/1 Knapsack](../09-dynamic-programming/04-zero-one-knapsack.md): P4, P6 |
| 38 | [Unbounded Knapsack](../09-dynamic-programming/05-unbounded-knapsack.md): P3, P4; [Longest Increasing Subsequence](../09-dynamic-programming/06-longest-increasing-subsequence.md): P1, P12; [State Machine DP](../09-dynamic-programming/10-state-machine-dp.md): P1, P2 |
| 39 | [LCS and Edit Distance](../09-dynamic-programming/07-lcs-and-edit-distance.md): P1, P7; [Palindromes and Manacher's Algorithm](../10-string-algorithms/01-palindromes-and-manacher.md): P3, P4; [KMP String Matching](../10-string-algorithms/02-kmp.md): P1 |
| 40 | Read [Doubly Linked List](../03-linked-lists-stacks-queues/02-doubly-linked-list.md), [Number Basics](../11-math-geometry-games/01-number-basics.md). Solve: [LRU and LFU Cache](../13-design-problems/01-lru-and-lfu-cache.md): P1; [Hashing and Randomized Design](../13-design-problems/04-hashing-and-randomized-design.md): P6, P7; [Primes and the Sieve](../11-math-geometry-games/02-primes-and-sieve.md): P1; [Modular Arithmetic](../11-math-geometry-games/03-modular-arithmetic.md): P1 |
| 41 | Redo the problems you failed. One set from the on-site Medium group of [Mock Interview Sets](../14-interview-practice/04-mock-interview-sets.md) |
| 42 | [Last-Night Revision](../14-interview-practice/08-last-night-revision.md). No new topics |

## 7. Twelve-week plan

This plan visits every `T1` chapter in parts 02 to 13. Study the numbered sections too, not only the summary. Code the listed problems. Read the other solved problems if time remains.

- Some days hold a long chapter. Read first what the listed problems need.
- Keep the [Keyword Dictionary](../01-pattern-recognition/05-keyword-dictionary.md) and the decision trees ([by input](../01-pattern-recognition/03-decision-tree-by-input-type.md), [by goal](../01-pattern-recognition/04-decision-tree-by-question-goal.md)) open while you work.
- Merge Sort lists [Elementary Sorts](../04-sorting-searching/01-elementary-sorts.md), a `T2` chapter, as earlier reading. Skim its `Quick revision`.
- Ahead of schedule? Add [Segment Tree](../12-advanced-data-structures/01-segment-tree.md), [Tree DP](../09-dynamic-programming/11-tree-dp.md) and [Bitmask DP](../09-dynamic-programming/12-bitmask-dp.md).

### Week 1 of 12

| Day | Chapter: problems to solve |
|---|---|
| 1 | [How to Use This Guide](01-how-to-use-this-guide.md): read; [Big-O From Zero](03-big-o-from-zero.md): read |
| 2 | [C++ and the STL for Problem Solving](04-cpp-stl-for-problem-solving.md): read; [How to Solve Any Problem](05-how-to-solve-any-problem.md): P1, P2; [How to Recognize Any Problem](../01-pattern-recognition/01-how-to-recognize-any-problem.md): read |
| 3 | [Constraints Tell You the Algorithm](../01-pattern-recognition/02-constraints-tell-you-the-algorithm.md): read; [Arrays From Zero](../02-arrays-strings-hashing/01-arrays-from-zero.md): P1, P5, P6, P7, P8 |
| 4 | [Strings From Zero](../02-arrays-strings-hashing/02-strings-from-zero.md): P2, P4, P9, P11 |
| 5 | [Hash Tables From Zero](../02-arrays-strings-hashing/03-hash-tables-from-zero.md): P1, P2 |
| 6 | [Hashing Patterns](../02-arrays-strings-hashing/04-hashing-patterns.md): P1, P9, P10, P11, P12 |
| 7 | Review. [Pattern Cards](../01-pattern-recognition/06-pattern-cards.md), first half |

### Week 2 of 12

| Day | Chapter: problems to solve |
|---|---|
| 8 | [Matrix Problems](../02-arrays-strings-hashing/05-matrix-problems.md): P5, P7, P8, P11, P13 |
| 9 | [String Parsing and Log Processing](../02-arrays-strings-hashing/07-string-parsing-and-log-processing.md): P3, P6, P8, P9; [Two Pointers: Opposite Ends](../05-core-patterns/01-two-pointers-opposite-ends.md): P1, P3, P4, P10, P13 |
| 10 | [Two Pointers: Same Direction](../05-core-patterns/02-two-pointers-same-direction.md): P2, P3, P4, P8; [Sliding Window: Fixed Size](../05-core-patterns/04-sliding-window-fixed.md): P1, P5, P11, P12 |
| 11 | [Sliding Window: Variable Size](../05-core-patterns/05-sliding-window-variable.md): P2, P3, P4, P6, P7, P8 |
| 12 | [Prefix Sums](../05-core-patterns/06-prefix-sums.md): P1, P3, P8, P9, P10 |
| 13 | [Kadane's Algorithm](../05-core-patterns/08-kadane-and-subarray-dp.md): P1, P4, P5, P6 |
| 14 | Review. [Recognition Drills: Easy](../01-pattern-recognition/09-recognition-drills-easy.md): sets 1 and 2 |

### Week 3 of 12

| Day | Chapter: problems to solve |
|---|---|
| 15 | [Binary Search Basics](../04-sorting-searching/06-binary-search-basics.md): P1, P9, P11, P12, P13, P20 |
| 16 | [Binary Search on the Answer](../04-sorting-searching/07-binary-search-on-answer.md): P1, P6, P8, P11 |
| 17 | [Singly Linked List](../03-linked-lists-stacks-queues/01-singly-linked-list.md): P2, P4, P9, P10, P12 |
| 18 | [Fast and Slow Pointers](../05-core-patterns/03-fast-and-slow-pointers.md): P1, P2, P6, P9, P11; [Doubly Linked List](../03-linked-lists-stacks-queues/02-doubly-linked-list.md): P1, P4, P5 |
| 19 | [Linked List Problems](../03-linked-lists-stacks-queues/04-linked-list-problems.md): P7, P9, P11 |
| 20 | [Stack From Zero](../03-linked-lists-stacks-queues/05-stack-from-zero.md): P1, P10, P11, P13, P14 |
| 21 | Review. [Recognition Drills: Easy](../01-pattern-recognition/09-recognition-drills-easy.md): sets 3 to 5 |

### Week 4 of 12

| Day | Chapter: problems to solve |
|---|---|
| 22 | [Stacks for Expressions and Parentheses](../03-linked-lists-stacks-queues/06-stack-expressions-and-parentheses.md): P8, P9, P13, P16 |
| 23 | [Queue From Zero](../03-linked-lists-stacks-queues/07-queue-from-zero.md): P1, P4, P5, P12; [Circular Queue and Ring Buffer](../03-linked-lists-stacks-queues/08-circular-queue.md): P7, P9 |
| 24 | [Deque: Double-Ended Queue](../03-linked-lists-stacks-queues/09-deque.md): P3, P4; [Recursion From Zero](../06-recursion-backtracking-greedy/01-recursion-from-zero.md): P6, P8, P9, P10 |
| 25 | [In-Place Linked List Reversal](../05-core-patterns/11-in-place-linked-list-reversal.md): P1, P2, P3, P5; [Monotonic Stack](../05-core-patterns/12-monotonic-stack.md): P2, P3, P5, P8, P12, P15 |
| 26 | [Monotonic Queue](../05-core-patterns/13-monotonic-queue.md): P1, P2, P3 |
| 27 | [Merge Sort](../04-sorting-searching/02-merge-sort.md): P1, P3, P5 |
| 28 | Review. [Lookalike Patterns: How to Tell Them Apart](../01-pattern-recognition/07-lookalike-patterns.md). One screening set from [Mock Interview Sets](../14-interview-practice/04-mock-interview-sets.md) |

### Week 5 of 12

| Day | Chapter: problems to solve |
|---|---|
| 29 | [Quick Sort and Quickselect](../04-sorting-searching/03-quick-sort-and-quickselect.md): P2, P4, P6 |
| 30 | [Sorting With a Custom Order](../04-sorting-searching/05-custom-sorting.md): P2, P5, P6, P7 |
| 31 | [Merge Intervals](../05-core-patterns/09-merge-intervals.md): P2, P3, P4, P6, P7 |
| 32 | [Difference Arrays and Sweep Line](../05-core-patterns/07-difference-array-and-sweep-line.md): P4, P5, P9, P11 |
| 33 | [Cyclic Sort and Index as Hash](../05-core-patterns/10-cyclic-sort.md): P1, P2, P4, P7; [Left and Right Scans](../05-core-patterns/22-left-and-right-scans.md): P1, P2, P4 |
| 34 | [Bit Manipulation](../05-core-patterns/17-bit-manipulation.md): P1, P2, P5, P10, P12 |
| 35 | Review. [Recognition Drills: Medium](../01-pattern-recognition/10-recognition-drills-medium.md): sets 1 and 2. One screening set |

### Week 6 of 12

| Day | Chapter: problems to solve |
|---|---|
| 36 | [Backtracking: Subsets](../06-recursion-backtracking-greedy/02-backtracking-subsets.md): P2, P3, P4, P6 |
| 37 | [Backtracking: Permutations and Combinations](../06-recursion-backtracking-greedy/03-backtracking-permutations-combinations.md): P1, P2, P3, P5, P6, P8 |
| 38 | [Backtracking: Constraint Search](../06-recursion-backtracking-greedy/04-backtracking-constraint-search.md): P2, P3, P7, P9 |
| 39 | [Binary Trees From Zero](../07-trees/01-binary-tree-from-zero.md): P2, P3, P5 |
| 40 | [Tree Traversals](../07-trees/02-tree-traversals.md): P1, P2, P3, P9 |
| 41 | [Tree DFS Problems](../07-trees/03-tree-dfs-problems.md): P1, P4, P11, P12, P19, P25, P26 |
| 42 | Review. [Recognition Drills: Medium](../01-pattern-recognition/10-recognition-drills-medium.md): sets 3 and 4. One screening set |

### Week 7 of 12

| Day | Chapter: problems to solve |
|---|---|
| 43 | [Tree BFS Problems](../07-trees/04-tree-bfs-problems.md): P2, P5, P7, P12, P13 |
| 44 | [Tree Construction and Serialization](../07-trees/05-tree-construction-and-serialization.md): P1, P3, P11 |
| 45 | [Binary Search Trees From Zero](../07-trees/06-bst-from-zero.md): P1, P6, P7, P9, P10 |
| 46 | [AVL Trees](../07-trees/07-avl-tree.md): P3, P4 |
| 47 | [Heaps and Priority Queues From Zero](../07-trees/11-heap-from-zero.md): P3, P4, P6 |
| 48 | [Top K With Heaps](../05-core-patterns/14-top-k-and-heaps.md): P1, P4, P5, P9 |
| 49 | Review. [Worked Recognition Walkthroughs](../01-pattern-recognition/08-worked-recognition-walkthroughs.md). One on-site Medium set |

### Week 8 of 12

| Day | Chapter: problems to solve |
|---|---|
| 50 | [Two Heaps](../05-core-patterns/15-two-heaps.md): P1, P2; [K-Way Merge](../05-core-patterns/16-k-way-merge.md): P1, P2, P7 |
| 51 | [Greedy Foundations](../06-recursion-backtracking-greedy/06-greedy-foundations.md): P6, P7, P8, P9, P14 |
| 52 | [Classic Greedy Algorithms](../06-recursion-backtracking-greedy/07-greedy-classics.md): P1, P7, P8 |
| 53 | [Ordered Set Patterns](../05-core-patterns/19-ordered-set-patterns.md): P1, P2 |
| 54 | [Trie (Prefix Tree)](../07-trees/13-trie.md): P1, P5, P7, P9 |
| 55 | [Graphs From Zero](../08-graphs/01-graph-from-zero.md): P1, P2, P5; [BFS and DFS](../08-graphs/02-bfs-and-dfs.md): P1, P2, P3, P5, P6 |
| 56 | Review. [Recognition Drills: Medium](../01-pattern-recognition/10-recognition-drills-medium.md): sets 5 and 6. One on-site Medium set |

### Week 9 of 12

| Day | Chapter: problems to solve |
|---|---|
| 57 | [Grid Graphs](../08-graphs/03-grid-graphs.md): P1, P3, P4, P8, P9 |
| 58 | [BFS Shortest Path Patterns](../08-graphs/04-bfs-shortest-path-patterns.md): P1, P2, P3, P6, P10 |
| 59 | [Cycle Detection and Bipartite Graphs](../08-graphs/05-cycle-detection-and-bipartite.md): P3, P4, P5, P6 |
| 60 | [Topological Sort](../08-graphs/06-topological-sort.md): P1, P2, P4, P5, P8 |
| 61 | [Union-Find (Disjoint Set Union)](../08-graphs/07-union-find.md): P1, P2, P5, P8 |
| 62 | [Dijkstra's Algorithm](../08-graphs/08-dijkstra.md): P1, P5, P7, P9 |
| 63 | Review. [When You Do Not Recognize the Problem](../01-pattern-recognition/12-when-you-do-not-recognize-it.md). One on-site Medium set |

### Week 10 of 12

| Day | Chapter: problems to solve |
|---|---|
| 64 | [Bellman-Ford and SPFA](../08-graphs/09-bellman-ford-and-spfa.md): P1, P2; [Floyd-Warshall and All-Pairs Paths](../08-graphs/10-floyd-warshall-and-all-pairs.md): P2, P3 |
| 65 | [Minimum Spanning Trees](../08-graphs/11-minimum-spanning-tree.md): P1, P2, P4 |
| 66 | [Graph Modeling Tricks](../08-graphs/18-graph-modeling-tricks.md): P2 |
| 67 | [Dynamic Programming From Zero](../09-dynamic-programming/01-dp-from-zero.md): P1, P2, P3 |
| 68 | [1D Dynamic Programming](../09-dynamic-programming/02-one-dimensional-dp.md): P1, P4, P5, P7, P10, P15 |
| 69 | [Grid DP](../09-dynamic-programming/03-grid-dp.md): P1, P2, P3, P6 |
| 70 | Review. [Recognition Drills: Hard](../01-pattern-recognition/11-recognition-drills-hard.md): rounds 1 and 2. One on-site Medium set |

### Week 11 of 12

| Day | Chapter: problems to solve |
|---|---|
| 71 | [0/1 Knapsack](../09-dynamic-programming/04-zero-one-knapsack.md): P1, P4, P6, P9; [Unbounded Knapsack](../09-dynamic-programming/05-unbounded-knapsack.md): P3, P4, P5, P6 |
| 72 | [Longest Increasing Subsequence](../09-dynamic-programming/06-longest-increasing-subsequence.md): P1, P5, P9, P12 |
| 73 | [LCS and Edit Distance](../09-dynamic-programming/07-lcs-and-edit-distance.md): P1, P4, P7, P8 |
| 74 | [Palindrome DP](../09-dynamic-programming/08-palindrome-dp.md): P1, P3 |
| 75 | [State Machine DP](../09-dynamic-programming/10-state-machine-dp.md): P1, P2, P5 |
| 76 | [Palindromes and Manacher's Algorithm](../10-string-algorithms/01-palindromes-and-manacher.md): P3, P4, P5 |
| 77 | Review. [Recognition Drills: Hard](../01-pattern-recognition/11-recognition-drills-hard.md): rounds 3 and 4. [Pattern Cards](../01-pattern-recognition/06-pattern-cards.md), second half. One on-site Medium set |

### Week 12 of 12

| Day | Chapter: problems to solve |
|---|---|
| 78 | [KMP String Matching](../10-string-algorithms/02-kmp.md): P1, P3, P6; [Rabin-Karp and Rolling Hash](../10-string-algorithms/04-rabin-karp-and-rolling-hash.md): P1, P2, P4 |
| 79 | [Number Basics](../11-math-geometry-games/01-number-basics.md): P8, P9, P10, P12 |
| 80 | [Primes and the Sieve](../11-math-geometry-games/02-primes-and-sieve.md): P1, P3; [Modular Arithmetic](../11-math-geometry-games/03-modular-arithmetic.md): P1, P2, P6 |
| 81 | [Combinatorics](../11-math-geometry-games/04-combinatorics.md): P1, P5, P6 |
| 82 | [LRU and LFU Cache](../13-design-problems/01-lru-and-lfu-cache.md): P1, P2; [Stack and Queue Design Problems](../13-design-problems/02-stack-and-queue-design.md): P1, P3 |
| 83 | [Iterators](../13-design-problems/03-iterators.md): P1, P5, P6; [Hashing and Randomized Design](../13-design-problems/04-hashing-and-randomized-design.md): P4, P6, P7, P8 |
| 84 | Review. Two sets from [Mock Interview Sets](../14-interview-practice/04-mock-interview-sets.md), then [Last-Night Revision](../14-interview-practice/08-last-night-revision.md) |

## 8. Six-month plan

This plan covers every `T1` and `T2` chapter. Each week has:

| Day | Work |
|---|---|
| 1 to 5 | The chapters in the table, following the [daily routine](#2-daily-routine) |
| 6 | Review day. From week 8, also do one set from [Mock Interview Sets](../14-interview-practice/04-mock-interview-sets.md) every second week |
| 7 | Rest, or finish what slipped |

**Which problems:** code about half of the solved problems of each day yourself. Start with the ones that the [twelve-week plan](#7-twelve-week-plan) lists for that chapter. If they are less than half, add others, lower P numbers first, because they are usually easier. If the twelve-week plan does not list the chapter, only the second rule applies. For the rest, read `Problem`, `How to recognize it` and `Key idea`, and put the interesting ones in your review log. "Part 1" and "part 2" mean the first and second half of a long chapter.

In weeks 10 to 24, spend ten minutes of each review day on [Lookalike Patterns](../01-pattern-recognition/07-lookalike-patterns.md) or on drills you missed.

| Week | Day 1 | Day 2 | Day 3 | Day 4 | Day 5 |
|---|---|---|---|---|---|
| 1 | [How to Use This Guide](01-how-to-use-this-guide.md) + [Big-O From Zero](03-big-o-from-zero.md) | [C++ and the STL for Problem Solving](04-cpp-stl-for-problem-solving.md) | [Logic Building Warm-Ups](06-logic-building-warm-ups.md) | [How to Solve Any Problem](05-how-to-solve-any-problem.md) + [How to Recognize Any Problem](../01-pattern-recognition/01-how-to-recognize-any-problem.md) + [Constraints Tell You the Algorithm](../01-pattern-recognition/02-constraints-tell-you-the-algorithm.md) | [Arrays From Zero](../02-arrays-strings-hashing/01-arrays-from-zero.md) |
| 2 | [Strings From Zero](../02-arrays-strings-hashing/02-strings-from-zero.md) | [Hash Tables From Zero](../02-arrays-strings-hashing/03-hash-tables-from-zero.md) | [Hashing Patterns](../02-arrays-strings-hashing/04-hashing-patterns.md) | [Matrix Problems](../02-arrays-strings-hashing/05-matrix-problems.md) | [Simulation, Enumeration and Brainteasers](../02-arrays-strings-hashing/06-simulation-and-enumeration.md) |
| 3 | [String Parsing and Log Processing](../02-arrays-strings-hashing/07-string-parsing-and-log-processing.md) | [Two Pointers: Opposite Ends](../05-core-patterns/01-two-pointers-opposite-ends.md) | [Two Pointers: Same Direction](../05-core-patterns/02-two-pointers-same-direction.md) + [Sliding Window: Fixed Size](../05-core-patterns/04-sliding-window-fixed.md) | [Sliding Window: Variable Size](../05-core-patterns/05-sliding-window-variable.md) | [Prefix Sums](../05-core-patterns/06-prefix-sums.md) |
| 4 | [Kadane's Algorithm](../05-core-patterns/08-kadane-and-subarray-dp.md) + [Elementary Sorts](../04-sorting-searching/01-elementary-sorts.md) | [Binary Search Basics](../04-sorting-searching/06-binary-search-basics.md) | [Binary Search on the Answer](../04-sorting-searching/07-binary-search-on-answer.md) | [Singly Linked List](../03-linked-lists-stacks-queues/01-singly-linked-list.md) | [Fast and Slow Pointers](../05-core-patterns/03-fast-and-slow-pointers.md) |
| 5 | [Doubly Linked List](../03-linked-lists-stacks-queues/02-doubly-linked-list.md) + [Circular Linked Lists](../03-linked-lists-stacks-queues/03-circular-linked-lists.md) | [Linked List Problems](../03-linked-lists-stacks-queues/04-linked-list-problems.md) | [Stack From Zero](../03-linked-lists-stacks-queues/05-stack-from-zero.md) + [Stacks for Expressions and Parentheses](../03-linked-lists-stacks-queues/06-stack-expressions-and-parentheses.md) (part 1) | [Stacks for Expressions and Parentheses](../03-linked-lists-stacks-queues/06-stack-expressions-and-parentheses.md) (part 2) + [Queue From Zero](../03-linked-lists-stacks-queues/07-queue-from-zero.md) | [Circular Queue and Ring Buffer](../03-linked-lists-stacks-queues/08-circular-queue.md) + [Deque: Double-Ended Queue](../03-linked-lists-stacks-queues/09-deque.md) |
| 6 | [Recursion From Zero](../06-recursion-backtracking-greedy/01-recursion-from-zero.md) + [In-Place Linked List Reversal](../05-core-patterns/11-in-place-linked-list-reversal.md) | [Monotonic Stack](../05-core-patterns/12-monotonic-stack.md) | [Monotonic Queue](../05-core-patterns/13-monotonic-queue.md) | [Amortized Analysis](07-amortized-analysis.md) | [Merge Sort](../04-sorting-searching/02-merge-sort.md) |
| 7 | [Quick Sort and Quickselect](../04-sorting-searching/03-quick-sort-and-quickselect.md) | [Counting, Radix and Bucket Sort](../04-sorting-searching/04-non-comparison-sorts.md) + [Sorting With a Custom Order](../04-sorting-searching/05-custom-sorting.md) | [Merge Intervals](../05-core-patterns/09-merge-intervals.md) | [Difference Arrays and Sweep Line](../05-core-patterns/07-difference-array-and-sweep-line.md) | [Cyclic Sort and Index as Hash](../05-core-patterns/10-cyclic-sort.md) + [Left and Right Scans](../05-core-patterns/22-left-and-right-scans.md) |
| 8 | [Transform the Input](../05-core-patterns/21-transform-the-input.md) + [Interactive Problems](../05-core-patterns/23-interactive-problems.md) | [Bit Manipulation](../05-core-patterns/17-bit-manipulation.md) | [Contribution Technique](../05-core-patterns/18-contribution-technique.md) | [Decision Tree by Input Type](../01-pattern-recognition/03-decision-tree-by-input-type.md) + [Decision Tree by Question Goal](../01-pattern-recognition/04-decision-tree-by-question-goal.md) | [Keyword Dictionary](../01-pattern-recognition/05-keyword-dictionary.md) + [Pattern Cards](../01-pattern-recognition/06-pattern-cards.md) |
| 9 | [Lookalike Patterns: How to Tell Them Apart](../01-pattern-recognition/07-lookalike-patterns.md) | [Recognition Drills: Easy](../01-pattern-recognition/09-recognition-drills-easy.md) + [When You Do Not Recognize the Problem](../01-pattern-recognition/12-when-you-do-not-recognize-it.md) | [Backtracking: Subsets](../06-recursion-backtracking-greedy/02-backtracking-subsets.md) | [Backtracking: Permutations and Combinations](../06-recursion-backtracking-greedy/03-backtracking-permutations-combinations.md) | [Backtracking: Constraint Search](../06-recursion-backtracking-greedy/04-backtracking-constraint-search.md) (part 1) |
| 10 | [Backtracking: Constraint Search](../06-recursion-backtracking-greedy/04-backtracking-constraint-search.md) (part 2) | [Divide and Conquer](../06-recursion-backtracking-greedy/05-divide-and-conquer.md) | [Binary Trees From Zero](../07-trees/01-binary-tree-from-zero.md) | [Tree Traversals](../07-trees/02-tree-traversals.md) | [Tree DFS Problems](../07-trees/03-tree-dfs-problems.md) (part 1) |
| 11 | [Tree DFS Problems](../07-trees/03-tree-dfs-problems.md) (part 2) | [Tree BFS Problems](../07-trees/04-tree-bfs-problems.md) | [Tree Construction and Serialization](../07-trees/05-tree-construction-and-serialization.md) | [Binary Search Trees From Zero](../07-trees/06-bst-from-zero.md) | [AVL Trees](../07-trees/07-avl-tree.md) |
| 12 | [Heaps and Priority Queues From Zero](../07-trees/11-heap-from-zero.md) | [Top K With Heaps](../05-core-patterns/14-top-k-and-heaps.md) | [Two Heaps](../05-core-patterns/15-two-heaps.md) | [K-Way Merge](../05-core-patterns/16-k-way-merge.md) | [Ordered Set Patterns](../05-core-patterns/19-ordered-set-patterns.md) |
| 13 | [Greedy Foundations](../06-recursion-backtracking-greedy/06-greedy-foundations.md) | [Classic Greedy Algorithms](../06-recursion-backtracking-greedy/07-greedy-classics.md) | [Meet in the Middle](../06-recursion-backtracking-greedy/08-meet-in-the-middle.md) + [Red-Black Trees](../07-trees/08-red-black-tree.md) | [B-Trees and B+ Trees](../07-trees/10-b-tree-and-b-plus-tree.md) | [Trie (Prefix Tree)](../07-trees/13-trie.md) |
| 14 | [N-ary and General Trees](../07-trees/14-n-ary-trees.md) + [Graphs From Zero](../08-graphs/01-graph-from-zero.md) | [BFS and DFS](../08-graphs/02-bfs-and-dfs.md) | [Grid Graphs](../08-graphs/03-grid-graphs.md) | [BFS Shortest Path Patterns](../08-graphs/04-bfs-shortest-path-patterns.md) (part 1) | [BFS Shortest Path Patterns](../08-graphs/04-bfs-shortest-path-patterns.md) (part 2) |
| 15 | [Cycle Detection and Bipartite Graphs](../08-graphs/05-cycle-detection-and-bipartite.md) | [Topological Sort](../08-graphs/06-topological-sort.md) | [Union-Find (Disjoint Set Union)](../08-graphs/07-union-find.md) | [Dijkstra's Algorithm](../08-graphs/08-dijkstra.md) | [Bellman-Ford and SPFA](../08-graphs/09-bellman-ford-and-spfa.md) |
| 16 | [Floyd-Warshall and All-Pairs Paths](../08-graphs/10-floyd-warshall-and-all-pairs.md) | [Minimum Spanning Trees](../08-graphs/11-minimum-spanning-tree.md) | [Strongly Connected Components](../08-graphs/12-strongly-connected-components.md) | [Bridges and Articulation Points](../08-graphs/13-bridges-and-articulation-points.md) | [Euler and Hamiltonian Paths](../08-graphs/14-euler-and-hamiltonian-paths.md) |
| 17 | [Graph Modeling Tricks](../08-graphs/18-graph-modeling-tricks.md) | [Recognition Drills: Medium](../01-pattern-recognition/10-recognition-drills-medium.md) | [Worked Recognition Walkthroughs](../01-pattern-recognition/08-worked-recognition-walkthroughs.md) | [Dynamic Programming From Zero](../09-dynamic-programming/01-dp-from-zero.md) | [1D Dynamic Programming](../09-dynamic-programming/02-one-dimensional-dp.md) (part 1) |
| 18 | [1D Dynamic Programming](../09-dynamic-programming/02-one-dimensional-dp.md) (part 2) | [Grid DP](../09-dynamic-programming/03-grid-dp.md) | [0/1 Knapsack](../09-dynamic-programming/04-zero-one-knapsack.md) | [Unbounded Knapsack](../09-dynamic-programming/05-unbounded-knapsack.md) | [Longest Increasing Subsequence](../09-dynamic-programming/06-longest-increasing-subsequence.md) |
| 19 | [LCS and Edit Distance](../09-dynamic-programming/07-lcs-and-edit-distance.md) | [Palindrome DP](../09-dynamic-programming/08-palindrome-dp.md) | [Interval DP](../09-dynamic-programming/09-interval-dp.md) | [State Machine DP](../09-dynamic-programming/10-state-machine-dp.md) | [Tree DP](../09-dynamic-programming/11-tree-dp.md) |
| 20 | [Bitmask DP](../09-dynamic-programming/12-bitmask-dp.md) | [Digit DP](../09-dynamic-programming/13-digit-dp.md) | [Palindromes and Manacher's Algorithm](../10-string-algorithms/01-palindromes-and-manacher.md) | [KMP String Matching](../10-string-algorithms/02-kmp.md) + [Z-Algorithm](../10-string-algorithms/03-z-algorithm.md) | [Rabin-Karp and Rolling Hash](../10-string-algorithms/04-rabin-karp-and-rolling-hash.md) |
| 21 | [Number Basics](../11-math-geometry-games/01-number-basics.md) | [Primes and the Sieve](../11-math-geometry-games/02-primes-and-sieve.md) | [Modular Arithmetic](../11-math-geometry-games/03-modular-arithmetic.md) | [Combinatorics](../11-math-geometry-games/04-combinatorics.md) | [Counting and Probability DP](../09-dynamic-programming/14-counting-and-probability-dp.md) |
| 22 | [Matrix Exponentiation](../11-math-geometry-games/05-matrix-exponentiation.md) + [Randomized Algorithms](../11-math-geometry-games/06-randomized-algorithms.md) | [Computational Geometry](../11-math-geometry-games/07-computational-geometry.md) | [Game Theory](../11-math-geometry-games/08-game-theory.md) | [DP State Design Tricks](../09-dynamic-programming/16-dp-state-design-tricks.md) | [Segment Tree](../12-advanced-data-structures/01-segment-tree.md) |
| 23 | [Segment Tree With Lazy Propagation](../12-advanced-data-structures/02-segment-tree-lazy-propagation.md) | [Fenwick Tree (Binary Indexed Tree)](../12-advanced-data-structures/03-fenwick-tree.md) + [Sparse Table and Range Minimum Queries](../12-advanced-data-structures/04-sparse-table-and-rmq.md) | [Skip List](../12-advanced-data-structures/08-skip-list.md) + [LCA and Binary Lifting](../12-advanced-data-structures/09-lca-and-binary-lifting.md) | [Offline Query Processing](../05-core-patterns/20-offline-query-processing.md) | [LRU and LFU Cache](../13-design-problems/01-lru-and-lfu-cache.md) |
| 24 | [Stack and Queue Design Problems](../13-design-problems/02-stack-and-queue-design.md) + [Iterators](../13-design-problems/03-iterators.md) | [Hashing and Randomized Design](../13-design-problems/04-hashing-and-randomized-design.md) | [System-Style Design Problems](../13-design-problems/05-system-style-design.md) | [Concurrency Basics](../13-design-problems/06-concurrency-basics.md) + [When to Use Advanced Structures](../01-pattern-recognition/13-when-to-use-advanced-structures.md) | [Recognition Drills: Hard](../01-pattern-recognition/11-recognition-drills-hard.md) |
| 25 | [The Must-Do 100](../14-interview-practice/01-must-do-100.md): unsolved problems | [The Must-Do 100](../14-interview-practice/01-must-do-100.md): unsolved problems | [Famous Problem Lists Mapped to This Guide](../14-interview-practice/02-famous-lists-mapped.md) | [Online Assessment Playbook](../14-interview-practice/03-online-assessment-playbook.md) | [Online Assessment Tasks Mapped](../14-interview-practice/09-online-assessment-tasks-mapped.md) |
| 26 | [Edge Cases and Testing Checklist](../14-interview-practice/05-edge-cases-and-testing-checklist.md) + [Common Bugs and How to Find Them](../14-interview-practice/06-common-bugs-in-cpp.md) | One set from [Mock Interview Sets](../14-interview-practice/04-mock-interview-sets.md) | One set from [Mock Interview Sets](../14-interview-practice/04-mock-interview-sets.md) | [Template Cheat Sheet](../14-interview-practice/07-template-cheat-sheet.md) | [Last-Night Revision](../14-interview-practice/08-last-night-revision.md) |

`T3` chapters are not in the table. Add one only when its week is finished early and your `T1` reviews pass.

## Common pitfalls

1. **Picking the plan you wish you could follow.** A 12-week table does not fit into 6 weeks of evenings. Count your real hours first.
2. **Doubling up after a missed day.** You rush both days. Cut problems as the [Quick revision](#quick-revision) says, and move on.
3. **Skipping review days to learn new topics.** Old topics fade. A problem you cannot redo is not learned.
4. **Practising only inside chapters.** The chapter title gives the pattern away. Drills and timed sets hide it.
5. **Reading the solution when the timer starts to feel long.** Take one hint, then try again.
6. **Learning a new hard topic the night before.** Use [Last-Night Revision](../14-interview-practice/08-last-night-revision.md) and sleep.
