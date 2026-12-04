# Last-Night Revision

> **Level:** Beginner · **Priority:** T1 · **Time:** 30 min · **Read first:** [How to Solve Any Problem](../00-start-here/05-how-to-solve-any-problem.md) · **Next:** [Online Assessment Tasks Mapped](09-online-assessment-tasks-mapped.md)

Read this the evening before your interview. It brings back what you already studied: how to recognize a technique, what things cost, 20 tricks, what to say, and how to stay calm. If a line feels unclear, open its link for ten minutes at most, then come back. If it is a topic you never studied, skip it tonight.

| Minutes | Section |
|---|---|
| 8 | [1. The recognition checklist](#1-the-recognition-checklist) |
| 4 | [2. Key complexity facts](#2-key-complexity-facts) |
| 9 | [3. The top 20 tricks](#3-the-top-20-tricks) |
| 3 | [4. Lines to write from memory](#4-lines-to-write-from-memory) |
| 4 | [5. What to say at each step](#5-what-to-say-at-each-step) and [6. Before you say done](#6-before-you-say-done) |
| 2 | [7. When you are stuck](#7-when-you-are-stuck) and [8. How to stay calm](#8-how-to-stay-calm) |

## 1. The recognition checklist

Ask these six questions, in this order, for every new problem.

1. **How big is the input?** The limit tells you which costs fit.
2. **What is the data, really?** Array, string, list, tree, graph, grid, intervals, a stream?
3. **What must I return?** One best value, a count, a full list, yes or no, an order?
4. **Which words give it away?** Use the tables below.
5. **Which 2 or 3 techniques could fit?** Always include the brute force (the plain way that tries everything).
6. **Which one passes its test?** Try to break it with a tiny input before you code.

### The limit

Plan with about 10^8 simple steps per second. This is a rough number, not a promise.

| Largest n | Cost that fits | Think of |
|---|---|---|
| about 10 | O(n!) | try every order |
| about 20 | O(2^n * n) | every subset, bitmask DP |
| 30 to 40 | O(2^(n/2) * n) | meet in the middle (split the input in two halves) |
| 100 to 500 | O(n^3) | interval DP, Floyd-Warshall |
| 1,000 to 5,000 | O(n^2) | all pairs, DP with two indexes |
| about 10^4 | O(n^2), at the edge | simple code only |
| 10^5 to 10^6 | O(n log n) or O(n) | sorting, heap, hashing, window, prefix sums |
| 10^7 to 10^8 | O(n) | one tight loop, a sieve |
| 10^9 to 10^12 | O(sqrt n) or better | loop up to the square root |
| up to 10^18 | O(log n) or O(1) | binary search, fast power, a formula |

Also look for a **second, small number**: k, a small target sum, 26 letters. It is often the real size. "Answer modulo 10^9 + 7" means the answer is huge: usually you count with DP or math. More in [Constraints Tell You the Algorithm](../01-pattern-recognition/02-constraints-tell-you-the-algorithm.md).

### Arrays, strings and numbers

Cover the middle column with your hand and guess it.

| If you see | Think of | Check before you use it |
|---|---|---|
| "seen before", "count of each", "group the ones that" | [Hash map](../02-arrays-strings-hashing/04-hashing-patterns.md) | Do you know the exact key to look up? |
| Sorted array, a pair or triple with a sum | [Two pointers from both ends](../05-core-patterns/01-two-pointers-opposite-ends.md) | If you sort first, you lose the original indexes. |
| "Remove or move items in place" | [Two pointers, same direction](../05-core-patterns/02-two-pointers-same-direction.md) | May you change the input? |
| Every window of size k | [Fixed window](../05-core-patterns/04-sliding-window-fixed.md), or a [monotonic queue](../05-core-patterns/13-monotonic-queue.md) for each window's max | Is k the exact length? |
| Longest, shortest or count of **subarrays** with a rule | [Variable window](../05-core-patterns/05-sliding-window-variable.md) | When it grows, does a broken window stay broken (longest, "at most"), or a good one stay good (shortest, "at least")? Negative numbers break sum rules. |
| "Subarray sum equals k", "divisible by k" | [Prefix sum with hash map](../05-core-patterns/06-prefix-sums.md) | Negative numbers are fine here. |
| "Maximum subarray sum" | [Kadane](../05-core-patterns/08-kadane-and-subarray-dp.md) (best sum ending here) | No other rule on the piece? |
| Many "add v to a range", read at the end | [Difference array](../05-core-patterns/07-difference-array-and-sweep-line.md) | Are all updates before all reads? |
| Meetings, overlaps, rooms | [Merge intervals](../05-core-patterns/09-merge-intervals.md), [sweep line](../05-core-patterns/07-difference-array-and-sweep-line.md) | Do touching ends overlap? |
| Sorted data, "first position of" | [Binary search](../04-sorting-searching/06-binary-search-basics.md) | Can one check drop half of the range? |
| "Minimum speed so that", "minimize the maximum" | [Binary search on the answer](../04-sorting-searching/07-binary-search-on-answer.md) | If x works, do all larger x work (or all smaller)? |
| "Next greater", "days until warmer" | [Monotonic stack](../05-core-patterns/12-monotonic-stack.md) (a stack kept in sorted order) | Do you want the **nearest** such item? |
| Brackets, nesting, "undo the last one" | [Stack](../03-linked-lists-stacks-queues/06-stack-expressions-and-parentheses.md) | Is the newest item handled first? |
| "Top k", "k-th largest", k sorted lists | [Heap](../05-core-patterns/14-top-k-and-heaps.md), [quickselect](../04-sorting-searching/03-quick-sort-and-quickselect.md), [K-way merge](../05-core-patterns/16-k-way-merge.md) | If the data never changes, one sort also works. |
| Values 1 to n, O(1) extra space | [Cyclic sort](../05-core-patterns/10-cyclic-sort.md) | May you write into the array? |
| Linked list: cycle, middle | [Fast and slow pointers](../05-core-patterns/03-fast-and-slow-pointers.md) | Each node has only one next node. |
| "Palindrome" | [Expand around the center](../10-string-algorithms/01-palindromes-and-manacher.md), [palindrome DP](../09-dynamic-programming/08-palindrome-dp.md) | A substring (no gaps) or a subsequence (gaps allowed)? |

### Trees, graphs, choices and queries

| If you see | Think of | Check before you use it |
|---|---|---|
| A question about each subtree or path in a tree | [Tree DFS](../07-trees/03-tree-dfs-problems.md) | What must a child return? |
| "Level by level", "nearest leaf" | [Tree BFS](../07-trees/04-tree-bfs-problems.md) | Do you need the level number? |
| Binary search tree | [BST property](../07-trees/06-bst-from-zero.md) | Do you use the order? An inorder walk gives sorted values. |
| "Words with this prefix" | [Trie](../07-trees/13-trie.md) (a tree of letters) | For whole words only, a hash set is enough. |
| "Islands", "regions" in a grid | [Grid DFS or BFS](../08-graphs/03-grid-graphs.md) | 4 or 8 directions? |
| "Fewest moves", each move costs the same | [BFS](../08-graphs/04-bfs-shortest-path-patterns.md) | Different costs need another tool. |
| Cheapest path with costs | [Dijkstra](../08-graphs/08-dijkstra.md) | No negative costs. |
| Negative costs, or "at most k edges" | [Bellman-Ford](../08-graphs/09-bellman-ford-and-spfa.md) | Is O(V * E) fast enough? |
| Shortest path between **all** pairs, few nodes | [Floyd-Warshall](../08-graphs/10-floyd-warshall-and-all-pairs.md) | O(V^3). |
| "Prerequisites", "must come before" | [Topological sort](../08-graphs/06-topological-sort.md) | A cycle means no order exists. |
| Groups that merge, "are they connected?" | [Union-Find](../08-graphs/07-union-find.md) | It cannot split a group or give a path. |
| "Connect all points with the least cost" | [Minimum spanning tree](../08-graphs/11-minimum-spanning-tree.md) | Undirected graph? |
| "List all subsets, permutations, boards" | Backtracking: [subsets](../06-recursion-backtracking-greedy/02-backtracking-subsets.md), [permutations](../06-recursion-backtracking-greedy/03-backtracking-permutations-combinations.md), [boards](../06-recursion-backtracking-greedy/04-backtracking-constraint-search.md) | Is n small? |
| "Number of ways", "minimum cost", "can you reach" | [DP](../09-dynamic-programming/01-dp-from-zero.md) | Do smaller problems repeat? |
| One local choice always looks best | [Greedy](../06-recursion-backtracking-greedy/06-greedy-foundations.md) | Can you say why it never hurts later? |
| Range sums **with updates** | [Fenwick tree](../12-advanced-data-structures/03-fenwick-tree.md), [segment tree](../12-advanced-data-structures/01-segment-tree.md) | With no updates, prefix sums are enough. |
| Find a pattern inside a long text | [KMP](../10-string-algorithms/02-kmp.md), [rolling hash](../10-string-algorithms/04-rabin-karp-and-rolling-hash.md) | Equal hashes can still be different strings. |
| "Design a class where each operation is fast" | [LRU and LFU](../13-design-problems/01-lru-and-lfu-cache.md), [randomized design](../13-design-problems/04-hashing-and-randomized-design.md) | List the operations and their target costs first. |

### Words that separate lookalikes

- **Subarray or substring:** no gaps. **Subsequence:** gaps allowed, same order. **Subset:** order does not matter.
- **"List all"** means backtracking. **"Count"** or **"best"** often means DP.
- **One item used once** ([0/1 knapsack](../09-dynamic-programming/04-zero-one-knapsack.md)) or **many times** ([unbounded knapsack](../09-dynamic-programming/05-unbounded-knapsack.md))?
- **One sequence** ([increasing subsequence](../09-dynamic-programming/06-longest-increasing-subsequence.md)) or **two** ([common subsequence, edit distance](../09-dynamic-programming/07-lcs-and-edit-distance.md))?

No match? See [Lookalike Patterns](../01-pattern-recognition/07-lookalike-patterns.md) and [When You Do Not Recognize the Problem](../01-pattern-recognition/12-when-you-do-not-recognize-it.md).

## 2. Key complexity facts

### C++ containers

| Operation | Cost |
|---|---|
| `vector`: read by index / `push_back` | O(1) / amortized O(1): cheap over a long run, but one push can cost O(n) |
| `vector`: insert or erase at the front or middle | O(n) |
| `deque`: add or remove at both ends | O(1) |
| `unordered_map`, `unordered_set`: insert, find, erase one key | O(1) on average, O(n) worst case |
| `map`, `set`: insert, find, erase one key, `lower_bound` | O(log n) |
| `priority_queue`: `top` / `push`, `pop` / build from a range | O(1) / O(log n) / O(n) |
| `sort` | O(n log n) |
| `nth_element` (k-th smallest) | O(n) on average |
| `s += c` / `s = s + c` / `s.substr(i, k)` | amortized O(1) / O(n) / O(k) |

### Algorithms

V is the number of nodes, E the number of edges.

| Algorithm | Time | Note |
|---|---|---|
| Binary search | O(log n) | |
| Binary search on the answer | O(cost of one check * log range) | |
| Two pointers, sliding window, monotonic stack | O(n) total, plus any sort | a pointer never moves back, an index is pushed once |
| Heap of size k over n items | O(n log k) | O(k) space |
| Merge sort | O(n log n) | O(n) extra space |
| Quick sort / quickselect | O(n log n) / O(n) on average | both O(n^2) worst case |
| BFS, DFS, topological sort | O(V + E) | adjacency list; a grid costs O(rows * columns) |
| Dijkstra with a heap | O((V + E) log V) | no negative edges |
| Bellman-Ford | O(V * E) | |
| Floyd-Warshall | O(V^3) | O(V^2) space |
| Union-Find, path compression and union by size | almost O(1) amortized | |
| Kruskal | O(E log E) | |
| Tree DFS | O(n) | O(h) stack, h is the height, up to n |
| Balanced BST / unbalanced BST, one operation | O(log n) / O(n) worst case | |
| Trie, one word of length L | O(L) | |
| Segment tree | build O(n), update and query O(log n) | |
| Fenwick tree | update and query O(log n) | |
| Sparse table, range minimum | build O(n log n), query O(1) | no updates |
| KMP | O(n + m) | text plus pattern |
| Sieve of Eratosthenes / test one number for primality | O(n log log n) / O(sqrt n) | |
| Fast power / gcd | O(log of the exponent) / O(log of the smaller number) | |
| All subsets / all permutations | O(n * 2^n) / O(n * n!) | |
| DP | number of states * work per state | |

### Numbers and habits

- `int` goes up to about 2.1 * 10^9. `long long` goes up to about 9.2 * 10^18.
- 2^10 is about 10^3, and 2^20 about 10^6. log2(10^5) is about 17, and log2(10^9) about 30.
- Say **"on average"** for hash operations. Hashing a string of length L costs O(L).
- Count the **recursion stack** as space.
- Use two letters for two inputs: O(n + m).
- `priority_queue<int>` gives the **largest** first. For the smallest first, write `priority_queue<int, vector<int>, greater<int>>`.
- On a `set` or `map`, call `s.lower_bound(x)`. The free function `lower_bound(s.begin(), s.end(), x)` costs O(n) there.
- Count hidden loops: `substr`, passing a vector by value, `find` or `max_element` inside a loop.

## 3. The top 20 tricks

1. **Sort first** when the input order does not matter. In `[8, 1, 5]`, sort to `[1, 5, 8]`, and the closest two values must be neighbours.
2. **Fix one thing, search the rest.** For a triple with sum 0 in the sorted array `[-4, 1, 2, 3]`, fix -4 and use two pointers to find a pair with sum 4. The total is O(n^2). [Two Pointers: Opposite Ends, section 4](../05-core-patterns/01-two-pointers-opposite-ends.md).
3. **Remember what you saw.** In a pair-sum pass, look up the partner first, then store the current value. So an item never pairs with itself. In `[3, 2, 4]` with target 6, the 3 finds nothing, and later the 4 finds the 2. [Two Sum, P1](../00-start-here/05-how-to-solve-any-problem.md).
4. **Prefix sum plus map** counts subarrays with sum k. At each step, count the earlier prefixes equal to `current - k`. Start the map with `{0: 1}`. `[1, 2, 3]` with `k = 3` gives 2. [Prefix Sums, section 3](../05-core-patterns/06-prefix-sums.md).
5. **Exactly k = atMost(k) - atMost(k - 1).** In each `atMost`, add `right - left + 1` for the windows that end at `right`. `[1, 2, 1]` has 6 - 3 = 3 subarrays with exactly 2 distinct values. For sums, the values must not be negative, and a limit below 0 must return 0. [Variable window, Template 3](../05-core-patterns/05-sliding-window-variable.md).
6. **Guess the answer and check it.** You have banana piles `[3, 6, 7, 11]` and 8 hours. Each hour you eat up to k bananas from one pile. Speed 4 needs 8 hours, and speed 3 needs 10. Every faster speed than a working one also works, so binary search for the first speed that works. [Koko Eating Bananas, P1](../04-sorting-searching/07-binary-search-on-answer.md).
7. **Learn one binary search well: the first index with `a[i] >= x`.** In a sorted array of integers, the count of x is `first(x + 1) - first(x)`. In `[1, 3, 3, 5]` that is 3 - 1 = 2. (`x + 1` overflows if x is the largest `int`.) [Binary Search Basics, Template 2](../04-sorting-searching/06-binary-search-basics.md).
8. **Monotonic stack:** keep the indexes that still wait for an answer. In `[2, 1, 3]`, the value 3 answers both 1 and 2. [Monotonic Stack, section 2](../05-core-patterns/12-monotonic-stack.md).
9. **Heaps:** for the k **largest**, keep a **min**-heap of size k, so the weakest kept item is on top (in C++, a min-heap needs `greater<int>`). For a running median, use [two heaps](../05-core-patterns/15-two-heaps.md): the lower half and the upper half.
10. **Intervals:** sort by **start** to merge. Sort by **end** to keep the most intervals with no overlap. In `[1, 10], [2, 3], [4, 5]`, taking by start keeps one, and taking by end keeps two. [Merge Intervals, section 3](../05-core-patterns/09-merge-intervals.md).
11. **Difference array:** to add v to positions l to r, do `diff[l] += v` and `diff[r + 1] -= v`. A running total gives the final values. Give `diff` size n + 1. Adding 2 to positions 1 to 3 of five zeros ends as `[0, 2, 2, 2, 0]`.
12. **Linked lists:** a **dummy node** before the head removes the special case for the first node. **Fast and slow** pointers find the middle in one pass: in `1 -> 2 -> 3 -> 4 -> 5`, slow stops at 3. [Linked List Problems, Recipe 1](../03-linked-lists-stacks-queues/04-linked-list-problems.md), [Fast and Slow Pointers](../05-core-patterns/03-fast-and-slow-pointers.md).
13. **Values 1 to n:** the array can be its own hash set. To mark "I saw v", make `nums[v - 1]` negative, and read values with `abs`. In `[3, 1, 3]`, the second 3 finds its mark already there, and 2 is never marked. [Cyclic Sort, section 3](../05-core-patterns/10-cyclic-sort.md).
14. **XOR cancels pairs,** because `a ^ a = 0`. The XOR of `[4, 1, 2, 1, 2]` is 4. [Bit Manipulation, section 6](../05-core-patterns/17-bit-manipulation.md).
15. **Count what each item adds.** Index i is inside `(i + 1) * (n - i)` subarrays. For `[1, 2, 3]`, the sum of all subarray sums is 1*3 + 2*4 + 3*3 = 20. [Contribution technique](../05-core-patterns/18-contribution-technique.md).
16. **Turn the question around.** Count "subarrays with at least one zero" as all subarrays minus those with no zero: `[1, 0, 1]` has 6 - 2 = 4. Turn deletions into additions by reading them backwards. [Transform the input](../05-core-patterns/21-transform-the-input.md).
17. **BFS:** mark a node as visited when you **push** it, so it enters the queue once. For "distance to the nearest X", push **all** sources at the start. Being on a cell with a key is not the same as being there without it, so store the key in the state. [BFS Shortest Path Patterns, section 5](../08-graphs/04-bfs-shortest-path-patterns.md).
18. **Trees: return one thing, record another.** For the longest path (diameter), count height in nodes, with 0 for an empty tree. A node records `leftHeight + rightHeight` as a path length in edges, and returns `1 + max(leftHeight, rightHeight)`. [Tree DFS Problems, section 4](../07-trees/03-tree-dfs-problems.md).
19. **DP:** write the brute force recursion first. The values that change what can happen next are the **state**. Then save each answer. When you climb stairs by 1 or 2 steps, the state is only the current stair. [DP From Zero, section 6](../09-dynamic-programming/01-dp-from-zero.md).
20. **Knapsack loops:** with one array, loop the capacity **down** to use each item once, and **up** to reuse it. To count coin sets, put coins in the outer loop. To count ordered sequences, put the total in the outer loop. [Unbounded Knapsack, section 4](../09-dynamic-programming/05-unbounded-knapsack.md).

## 4. Lines to write from memory

These are small, and one wrong character breaks them. Read the comments, close the file, and write one or two on paper. For more templates, see the [Template Cheat Sheet](07-template-cheat-sheet.md).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Trick 7. First index with a[i] >= x in a sorted array, or a.size() if none.
int firstAtLeast(const vector<int>& a, int x) {
    int low = 0, high = (int)a.size();      // the answer can be n
    while (low < high) {
        int mid = low + (high - low) / 2;   // low + high could overflow
        if (a[mid] < x) low = mid + 1;
        else high = mid;
    }
    return low;
}

// Trick 4. Number of subarrays with sum k.
long long countSumK(const vector<int>& nums, long long k) {
    unordered_map<long long, int> seen{{0, 1}};  // the empty prefix
    long long prefix = 0, total = 0;
    for (int value : nums) {
        prefix += value;
        auto it = seen.find(prefix - k);    // look up first, then store
        if (it != seen.end()) total += it->second;
        seen[prefix]++;
    }
    return total;
}

// Trick 5. Number of subarrays with at most k distinct values (k >= 0).
long long atMostDistinct(const vector<int>& nums, int k) {
    unordered_map<int, int> count;
    int left = 0;
    long long total = 0;
    for (int right = 0; right < (int)nums.size(); right++) {
        count[nums[right]]++;
        while ((int)count.size() > k) {
            if (--count[nums[left]] == 0) count.erase(nums[left]);  // size() must stay true
            left++;
        }
        total += right - left + 1;
    }
    return total;
}

// Trick 8. Index of the next strictly greater item, or -1.
vector<int> nextGreater(const vector<int>& nums) {
    vector<int> answer(nums.size(), -1), waiting;  // waiting is used as a stack
    for (int i = 0; i < (int)nums.size(); i++) {
        while (!waiting.empty() && nums[waiting.back()] < nums[i]) {
            answer[waiting.back()] = i;
            waiting.pop_back();
        }
        waiting.push_back(i);
    }
    return answer;
}

// Trick 20. Each item once: can some of the positive items add up to target >= 0?
bool subsetSum(const vector<int>& items, int target) {
    vector<bool> can(target + 1, false);
    can[0] = true;
    for (int item : items)
        for (int sum = target; sum >= item; sum--)  // down: old values are still there
            if (can[sum - item]) can[sum] = true;
    return can[target];
}

// Trick 20. Unlimited coins with different positive values, amount >= 0. 1+2 and 2+1 are one way.
// The count for every sum up to amount must fit in long long. For huge counts, use the modulus.
long long countCoinSets(const vector<int>& coins, int amount) {
    vector<long long> ways(amount + 1, 0);
    ways[0] = 1;
    for (int coin : coins)                              // coins outside
        for (int sum = coin; sum <= amount; sum++)      // up: the coin can repeat
            ways[sum] += ways[sum - coin];
    return ways[amount];
}

int main() {
    assert(firstAtLeast({1, 3, 3, 5}, 3) == 1);
    assert(firstAtLeast({1, 3, 3, 5}, 4) - firstAtLeast({1, 3, 3, 5}, 3) == 2);  // two 3s
    assert(firstAtLeast({1, 3, 3, 5}, 9) == 4);   // no such item
    assert(firstAtLeast({}, 1) == 0);

    assert(countSumK({1, 2, 3}, 3) == 2);         // [1,2] and [3]
    assert(countSumK({1, -1, 0}, 0) == 3);        // negative values
    assert(countSumK({}, 0) == 0);                // the empty subarray does not count

    assert(atMostDistinct({1, 2, 1}, 2) - atMostDistinct({1, 2, 1}, 1) == 3);
    assert(atMostDistinct({5}, 0) == 0);
    assert(atMostDistinct({1, 1, 1}, 1) == 6);    // every subarray

    assert((nextGreater({2, 1, 3}) == vector<int>{2, 2, -1}));
    assert((nextGreater({3, 3}) == vector<int>{-1, -1}));  // equal is not greater
    assert(nextGreater({}).empty());

    assert(subsetSum({3, 4, 5}, 9));              // 4 + 5
    assert(!subsetSum({3}, 6));                   // 3 may be used only once
    assert(subsetSum({}, 0));

    assert(countCoinSets({1, 2}, 3) == 2);        // 1+1+1 and 1+2
    assert(countCoinSets({2}, 3) == 0);
    assert(countCoinSets({2}, 0) == 1);           // take nothing
    cout << "All tests passed\n";
}
```

## 5. What to say at each step

| Step | Say this |
|---|---|
| 1. Restate | "Let me say it back to check that I understood." |
| 2. Ask | "Can the values be negative? That decides which approach works." |
| 3. Example | "Let me try a small example by hand." |
| 4. Brute force | "The simple way tries every pair. That is O(n^2) time and O(1) space." |
| 5. Find the waste | "The inner loop only searches for one value. That is what I can speed up." |
| 6. Pick a tool | "A window will not work, because negative numbers can lower the sum. I will use prefix sums." |
| 7. Plan | "Here is my plan. Does this sound good before I code?" |
| 8. Code | "I look up before I store, so that an item cannot pair with itself." (Say why, not what.) |
| 9. Test | "Now let me trace my code on the example." |
| 10. Complexity | "O(n) time on average, because each item does O(1) hash work. O(n) space for the map." |

**Questions to ask in step 2,** only those that can change your solution: How large is the input? Negative values or zeros? Duplicates? Sorted? Can it be empty? What do I return if there is no answer? May I change the input? For graphs: directed, weighted, connected?

**A 45-minute round with one problem:** start coding by about minute 20. If you still have no better idea at minute 25, say so and code the brute force. Keep time at the end to test. The full method is in [How to Solve Any Problem](../00-start-here/05-how-to-solve-any-problem.md).

## 6. Before you say done

Trace the code **as you wrote it**, not as you meant it. Then try the cases that fit your input:

- **Sizes:** empty, one item, two items, `k = 0`, `k = n`, `k > n`.
- **Values:** all equal, duplicates, negative, zero, very large.
- **Answer:** at the first position, at the last, missing.
- **Shapes:** a tree with only left children, a disconnected graph, a cycle, a matrix with one row.

Then check the common C++ bugs:

- [ ] Sums and products use `long long`. Write `(long long)a * b`, not `(long long)(a * b)`.
- [ ] `v.size() - 1` is dangerous when `v` is empty, because the size is unsigned. Write `(int)v.size() - 1`.
- [ ] `top()`, `front()` and `back()` are called only on non-empty containers.
- [ ] Every variable has a start value.
- [ ] Large containers are passed by reference.
- [ ] `m[key]` inserts a missing key. Use `find` or `count` to only look.
- [ ] A sort comparator returns false for two equal items: use `<`, never `<=`.
- [ ] A remainder can be negative: use `((x % k) + k) % k`.
- [ ] `multiset.erase(value)` removes all copies. `s.erase(s.find(value))` removes one. Use it only when the value is there.
- [ ] Adding to an "infinity" such as `INT_MAX` overflows. Check for it before you add.
- [ ] You do not add to or erase from a container inside a range-based `for` over it.
- [ ] Very deep recursion (a chain of about 10^5 nodes or more) may overflow the stack. Mention it, or use your own stack.

More in [Edge Cases and Testing Checklist](05-edge-cases-and-testing-checklist.md) and [Common Bugs and How to Find Them](06-common-bugs-in-cpp.md).

## 7. When you are stuck

Do not go silent. Walk down this list and speak.

1. Say what you know: the brute force, its cost, and the slow part.
2. Solve 4 values by hand and watch what you do.
3. Solve an easier version: sorted input, no duplicates, only two items.
4. Sort the input, if the order does not matter.
5. Name tools one by one: hash map, two pointers, window, prefix sum, stack, heap, binary search, graph search, DP.
6. Work backwards from the end or from the answer.
7. At about half of your time, code the brute force.
8. Ask for a hint with a clear question: "I tried a window, but negative numbers break it. Should I think about prefixes?"

## 8. How to stay calm

### The evening before

- Stop learning new topics. One more topic adds little tonight, and it can shake your confidence.
- Check the setup: time and time zone, link, internet, microphone, camera, charger, editor, paper and pen.
- Prepare a one-minute introduction and one project you can explain well.
- Go to sleep on time. A rested mind is worth more than two extra problems.

### On the day

- Warm up with one Easy problem that you already know. Do not start a Hard one.
- Eat something and keep water near you. Be ready ten minutes early.
- For an online test, read every problem first, then start with the one you can solve. See the [Online Assessment Playbook](03-online-assessment-playbook.md).

### In the room

| If this happens | Do this |
|---|---|
| Your mind goes blank | Breathe out slowly. Say "Let me think for a moment." Write a small example. |
| The problem is new to you | That is normal. Start with step 1. You can score points before you see the answer. |
| You already know the problem | Say so honestly. Do not pretend that it is new to you. |
| You find a bug | Say what causes it, change that line, trace again. Do not apologize at length. |
| The interviewer gives a hint | Take it as help: "Good point. Let me use that." |
| Time is almost over | Say in words what is left, and how you would finish it. |
| One question goes badly | Let it go. The next one is a new start. |

### If you remember only five lines

1. Restate, ask, make an example. No code yet.
2. Say the brute force, with its cost.
3. Read the limit, name the waste, pick the tool, and try to break it.
4. Get a yes on the plan, then code and talk.
5. Test by hand, then state time and space.
