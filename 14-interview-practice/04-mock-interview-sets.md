# Mock Interview Sets

> **Level:** Intermediate · **Priority:** T1 · **Time:** 45 to 75 min per set · **Read first:** [How to Solve Any Problem](../00-start-here/05-how-to-solve-any-problem.md) · **Next:** [Edge Cases and Testing Checklist](05-edge-cases-and-testing-checklist.md)

A mock interview is a practice interview with a timer. Here are 30 sets with 69 different problems, all free on LeetCode, and a rubric (a scoring table) to judge your work.

Jump to: [how to run a mock](#1-how-to-run-a-mock), [scoring](#2-scoring-rubric), [screening sets 1 to 10](#3-screening-sets-1-to-10), [on-site Medium sets 11 to 20](#4-on-site-medium-sets-11-to-20), [on-site Hard sets 21 to 30](#5-on-site-hard-sets-21-to-30).

## 1. How to run a mock

1. **Pick the next set.** Read only its table. Keep the answer box closed, and do not open the solution chapter, because its name gives the technique away.
2. **Use a plain editor** with no autocomplete and no outside help. Do not run the code until you have tested it by hand.
3. **Start a timer** for problem A. Talk aloud the whole time. Follow [the ten steps](../00-start-here/05-how-to-solve-any-problem.md#the-ten-steps-at-a-glance).
4. **Start coding when about 40% of the problem's minutes are gone.** If you have no better idea by then, code the brute force.
5. **Stop when the minutes end.** Write down where you were. You may move unused minutes to the next problem.
6. **After the set**, submit each solution on LeetCode and note the first result. Then open the answer box and score yourself.

The set time covers thinking, talking, coding and testing. It does not cover introductions or scoring.

**With a partner.** The partner reads the answer box first, gives you the problems in order, and asks the follow-up after the marked problem. **Alone**, record your voice. After the set, find the follow-up at the bottom of the box, read only the question, and answer it aloud before you read the answer under it.

A follow-up is a short talk without code. Stop the timer for it. It has no points of its own.

**Hints.** When you are stuck, take one hint at a time, in this order. Alone, keep the answer box closed. Find the problem number in [the index by LeetCode number](../index/by-leetcode-number.md) and read only what the hint table names. The problem title there links to the solved problem.

| Hint | What the partner says | What you read when alone | Highest Approach score after it |
|---|---|---|---|
| 1. Nudge | A question about the waste: "What does your inner loop search for?" | Nothing. Walk down [the stuck list](../00-start-here/05-how-to-solve-any-problem.md#what-to-do-when-stuck) yourself | 3 after a partner's nudge. No limit when alone |
| 2. Direction | The name of the tool: "Think about a hash map." | The "Pattern" column of the index | 2 |
| 3. Solution | The key idea | The "Key idea" part of the solved problem. Cover the lines around it | 1 |

## 2. Scoring rubric

Score **each problem** in five categories, from 0 to 4. A score of 3 is between the 4 and 2 columns. A score of 1 is between 2 and 0.

| Category | 4 points | 2 points | 0 points |
|---|---|---|---|
| Understanding | Restated the problem, asked about the limits and special cases that matter, made an example | Missed one important rule or limit and found out late | Solved a different problem |
| Approach | Gave the brute force and its cost, reached the solution in the answer box (or one as good) alone, said why it is correct | A correct but slower method, or a good method that you could not justify | No working method |
| Code | Finished in time, correct on the first submit, easy to read | One or two real bugs, or a small part missing | Little or no useful code |
| Testing | Traced an example and an edge case before saying "done", and fixed what you found | Only looked over the code, or traced only the easy example | No test at all |
| Complexity and talking | Correct time and space with reasons, without being asked. A listener could always follow | Partly correct, or only after a question. Some long silences | Wrong or missing, and mostly silent |

Two limits apply:

- A hint caps the Approach score, as in the hint table.
- If the code is not finished when the minutes end, Code is at most 2.

**Set result.** Add the points of all problems. Divide by 20 times the number of problems. Take the first row that fits, from the top.

| Result | Condition | What to do |
|---|---|---|
| Strong pass | 80% or more, no category scored 0, and the last problem has at least 10 of 20 | Take the next set |
| Pass | 65% or more, no 0 in Approach or Code, and the last problem has at least 10 of 20 | Fix your weakest category |
| Borderline | 50% or more | Redo the weak problem later |
| Not yet | Below 50% | Study those topics again before the next set |

These categories and limits are a practice tool of this guide. Real companies use their own forms and their own bar.

Example, with the categories in the order of the rubric: problem A scores 4 + 4 + 3 + 3 + 4 = 18. Problem B needed a direction hint and scores 3 + 2 + 3 + 2 + 3 = 13. The set result is 31 of 40, which is 77.5%. No category is 0 and B has at least 10, so it is a pass.

Copy this score sheet for each set:

```text
Set: ___    Date: ______    Mode: alone / partner

Problem                         A      B      C
Minutes used                  ____   ____   ____
Highest hint (0 = none, 1-3)  ____   ____   ____
First submit result           ____   ____   ____
Understanding (0-4)           ____   ____   ____
Approach (0-4)                ____   ____   ____
Code (0-4)                    ____   ____   ____
Testing (0-4)                 ____   ____   ____
Complexity and talking (0-4)  ____   ____   ____
Total (of 20)                 ____   ____   ____

Set result: ____ %   Verdict: ______________
One thing to fix next time: _______________________________
```

As a rule of thumb, start the next group when you pass 3 of your last 4 sets in the current one.

## 3. Screening sets (1 to 10)

A screening is a first, shorter technical round. These sets use Easy and Medium problems. Each takes 45 minutes.

### Set 1 (45 minutes)

| | Problem | Level | Minutes |
|---|---|---|---|
| A | [Valid Parentheses](https://leetcode.com/problems/valid-parentheses/) (LeetCode 20) | Easy | 15 |
| B | [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) (LeetCode 3) | Medium | 30 |

<details>
<summary><strong>Set 1: answers and follow-up</strong></summary>

- **A.** [Solution: Valid Parentheses](../03-linked-lists-stacks-queues/05-stack-from-zero.md#p1-valid-parentheses-leetcode-20-easy). *Stack simulation.* Push every opener. A closer must match the top of the stack. The stack must be empty at the end. O(n) time and O(n) space.
- **B.** [Solution: Longest Substring Without Repeating Characters](../05-core-patterns/05-sliding-window-variable.md#p3-longest-substring-without-repeating-characters-leetcode-3-medium). *Variable sliding window.* Remember the last index of each character and jump `left` past a repeat. `left` never moves back. O(n) time. O(1) space for a fixed table of 256 characters.
- **Follow-up after B:** "Return the substring itself, not only its length."
  - *Answer:* Save the start index each time the best length improves. Return `s.substr(bestStart, best)` at the end.

</details>

### Set 2 (45 minutes)

| | Problem | Level | Minutes |
|---|---|---|---|
| A | [Two Sum](https://leetcode.com/problems/two-sum/) (LeetCode 1) | Easy | 15 |
| B | [Number of Islands](https://leetcode.com/problems/number-of-islands/) (LeetCode 200) | Medium | 30 |

<details>
<summary><strong>Set 2: answers and follow-up</strong></summary>

- **A.** [Solution: Two Sum](../00-start-here/05-how-to-solve-any-problem.md#p1-two-sum-leetcode-1-easy). *Hash map lookup.* For each value, look for `target - value` among the values seen before, then store the value. O(n) time on average, O(n) space.
- **B.** [Solution: Number of Islands](../08-graphs/03-grid-graphs.md#p3-number-of-islands-leetcode-200-medium). *Grid DFS or BFS.* Each land cell that you have not visited starts a new island. Count it and visit the whole island. O(rows x cols) time and space.
- **Follow-up after B:** "The grid is very large. What can go wrong with recursion?"
  - *Answer:* The recursion can go as deep as the number of cells and overflow the call stack. Use BFS with a queue, or DFS with your own stack.

</details>

### Set 3 (45 minutes)

| | Problem | Level | Minutes |
|---|---|---|---|
| A | [Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) (LeetCode 121) | Easy | 10 |
| B | [Diameter of Binary Tree](https://leetcode.com/problems/diameter-of-binary-tree/) (LeetCode 543) | Easy | 12 |
| C | [Merge Intervals](https://leetcode.com/problems/merge-intervals/) (LeetCode 56) | Medium | 23 |

<details>
<summary><strong>Set 3: answers and follow-up</strong></summary>

- **A.** [Solution: Best Time to Buy and Sell Stock](../02-arrays-strings-hashing/01-arrays-from-zero.md#p5-best-time-to-buy-and-sell-stock-leetcode-121-easy). *Prefix and suffix scan.* Keep the lowest price so far. Treat each day as the selling day. O(n) time, O(1) space.
- **B.** [Solution: Diameter of Binary Tree](../07-trees/03-tree-dfs-problems.md#p11-diameter-of-binary-tree-leetcode-543-easy). *Tree DFS.* Return the height from each call. At each node, left height plus right height is a candidate, counted in edges. O(n) time, O(h) space for a tree of height h.
- **C.** [Solution: Merge Intervals](../05-core-patterns/09-merge-intervals.md#p2-merge-intervals-leetcode-56-medium). *Merge intervals.* Sort by start. Each interval joins the last block or opens a new one. O(n log n) time, O(n) space for the output.
- **Follow-up after C:** "The intervals are whole days, so `[1,2]` and `[3,4]` must become `[1,4]`."
  - *Answer:* Join when `start <= blockEnd + 1`. Compute that sum in `long long` if an end can be the largest `int`.

</details>

### Set 4 (45 minutes)

| | Problem | Level | Minutes |
|---|---|---|---|
| A | [Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/) (LeetCode 206) | Easy | 15 |
| B | [Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) (LeetCode 215) | Medium | 30 |

<details>
<summary><strong>Set 4: answers and follow-up</strong></summary>

- **A.** [Solution: Reverse Linked List](../05-core-patterns/11-in-place-linked-list-reversal.md#p1-reverse-linked-list-leetcode-206-easy). *In-place linked list reversal.* Save the next node, point the current node back, then step forward. The loop is O(n) time and O(1) space.
- **B.** [Solution: Kth Largest Element in an Array](../04-sorting-searching/03-quick-sort-and-quickselect.md#p4-kth-largest-element-in-an-array-leetcode-215-medium). *Top K with heap, or Quickselect.* A min-heap of size k takes O(n log k) time and O(k) space. Quickselect with a random pivot and a three-way split takes O(n) expected time, O(n^2) in the worst case, and O(1) extra space.
- **Follow-up after B:** "The numbers now arrive as a stream."
  - *Answer:* Keep a min-heap of the k largest values. Each number costs O(log k). Once k numbers have arrived, the top is the k-th largest.

</details>

### Set 5 (45 minutes)

| | Problem | Level | Minutes |
|---|---|---|---|
| A | [Binary Search](https://leetcode.com/problems/binary-search/) (LeetCode 704) | Easy | 10 |
| B | [Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) (LeetCode 53) | Medium | 15 |
| C | [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/) (LeetCode 238) | Medium | 20 |

<details>
<summary><strong>Set 5: answers and follow-up</strong></summary>

- **A.** [Solution: Binary Search](../04-sorting-searching/06-binary-search-basics.md#p1-binary-search-leetcode-704-easy). *Binary search on index.* Compare the middle value and drop the half that cannot hold the target. O(log n) time, O(1) space.
- **B.** [Solution: Maximum Subarray](../05-core-patterns/08-kadane-and-subarray-dp.md#p1-maximum-subarray-leetcode-53-medium). *Kadane.* The best sum ending here either extends the previous one or starts here. O(n) time, O(1) space.
- **C.** [Solution: Product of Array Except Self](../02-arrays-strings-hashing/01-arrays-from-zero.md#p8-product-of-array-except-self-leetcode-238-medium). *Prefix and suffix scan.* Fill the answer with the product of everything on the left. Then walk from the right with the product of everything on the right. O(n) time, O(1) space besides the output.
- **Follow-up after C:** "Division is now allowed. What must you still handle?"
  - *Answer:* Zeros. With exactly one zero, only that position can get a non-zero answer. With two or more zeros, every answer is 0.

</details>

### Set 6 (45 minutes)

| | Problem | Level | Minutes |
|---|---|---|---|
| A | [Valid Anagram](https://leetcode.com/problems/valid-anagram/) (LeetCode 242) | Easy | 15 |
| B | [Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/) (LeetCode 33) | Medium | 30 |

<details>
<summary><strong>Set 6: answers and follow-up</strong></summary>

- **A.** [Solution: Valid Anagram](../02-arrays-strings-hashing/02-strings-from-zero.md#p2-valid-anagram-leetcode-242-easy). *Frequency counting.* Add 1 for each letter of `s` and subtract 1 for each letter of `t`. All 26 counts must end at 0. O(n) time, O(1) space.
- **B.** [Solution: Search in Rotated Sorted Array](../04-sorting-searching/06-binary-search-basics.md#p13-search-in-rotated-sorted-array-leetcode-33-medium). *Binary search on index.* At least one half around the middle is sorted. Check whether the target lies inside that half. O(log n) time, O(1) space.
- **Follow-up after B:** "What changes if values can repeat?"
  - *Answer:* When the low, middle and high values are equal, you may be unable to tell which half is sorted. If the middle is not the target, drop both ends. The worst case becomes O(n). See [LeetCode 81](../04-sorting-searching/06-binary-search-basics.md#p16-search-in-rotated-sorted-array-ii-leetcode-81-medium).

</details>

### Set 7 (45 minutes)

| | Problem | Level | Minutes |
|---|---|---|---|
| A | [Valid Palindrome](https://leetcode.com/problems/valid-palindrome/) (LeetCode 125) | Easy | 10 |
| B | [Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/) (LeetCode 141) | Easy | 10 |
| C | [Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/) (LeetCode 102) | Medium | 25 |

<details>
<summary><strong>Set 7: answers and follow-up</strong></summary>

- **A.** [Solution: Valid Palindrome](../05-core-patterns/01-two-pointers-opposite-ends.md#p1-valid-palindrome-leetcode-125-easy). *Two pointers: opposite ends.* Move two pointers inward, skip characters that are not letters or digits, and compare in lower case. O(n) time, O(1) extra space inside the function.
- **B.** [Solution: Linked List Cycle](../05-core-patterns/03-fast-and-slow-pointers.md#p2-linked-list-cycle-leetcode-141-easy). *Fast and slow pointers.* One pointer moves 1 step and the other 2. They meet exactly when there is a cycle. O(n) time, O(1) space.
- **C.** [Solution: Binary Tree Level Order Traversal](../07-trees/04-tree-bfs-problems.md#p2-binary-tree-level-order-traversal-leetcode-102-medium). *Tree BFS.* Use a queue. At the start of a round, its size is the number of nodes in this level. O(n) time, O(w) queue space for a widest level of w nodes.
- **Follow-up after C:** "Return only the nodes you see from the right side."
  - *Answer:* Keep the last value of each round. See [LeetCode 199](../07-trees/04-tree-bfs-problems.md#p5-binary-tree-right-side-view-leetcode-199-medium).

</details>

### Set 8 (45 minutes)

| | Problem | Level | Minutes |
|---|---|---|---|
| A | [Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/) (LeetCode 21) | Easy | 15 |
| B | [House Robber](https://leetcode.com/problems/house-robber/) (LeetCode 198) | Medium | 30 |

<details>
<summary><strong>Set 8: answers and follow-up</strong></summary>

- **A.** [Solution: Merge Two Sorted Lists](../03-linked-lists-stacks-queues/01-singly-linked-list.md#p4-merge-two-sorted-lists-leetcode-21-easy). *Linked list manipulation.* Use a dummy node and a tail. Attach the smaller front node. Attach the rest when one list ends. O(n + m) time, O(1) extra space.
- **B.** [Solution: House Robber](../09-dynamic-programming/02-one-dimensional-dp.md#p4-house-robber-leetcode-198-medium). *1D DP.* For each house, take the better of "skip it" and "rob it plus the best up to two houses back". O(n) time, O(1) space.
- **Follow-up after B:** "The houses now stand in a circle."
  - *Answer:* Solve the line twice: once without the first house and once without the last. Take the larger result. Handle a single house on its own. See [LeetCode 213](../09-dynamic-programming/02-one-dimensional-dp.md#p5-house-robber-ii-leetcode-213-medium).

</details>

### Set 9 (45 minutes)

| | Problem | Level | Minutes |
|---|---|---|---|
| A | [Climbing Stairs](https://leetcode.com/problems/climbing-stairs/) (LeetCode 70) | Easy | 15 |
| B | [Rotting Oranges](https://leetcode.com/problems/rotting-oranges/) (LeetCode 994) | Medium | 30 |

<details>
<summary><strong>Set 9: answers and follow-up</strong></summary>

- **A.** [Solution: Climbing Stairs](../09-dynamic-programming/02-one-dimensional-dp.md#p1-climbing-stairs-leetcode-70-easy). *1D DP.* The last move is 1 or 2 steps, so `ways(i) = ways(i-1) + ways(i-2)`. O(n) time, O(1) space.
- **B.** [Solution: Rotting Oranges](../08-graphs/04-bfs-shortest-path-patterns.md#p2-rotting-oranges-leetcode-994-medium). *Multi-source BFS.* Put all rotten oranges in the queue first. One level is one minute. Count the fresh oranges to detect the -1 case. O(mn) time and space.
- **Follow-up after B:** "Why not run one BFS from each rotten orange?"
  - *Answer:* With all sources in one queue, each cell is reached first from its nearest source, in one O(mn) pass. A separate search from each source can cost O((mn)^2) in total.

</details>

### Set 10 (45 minutes)

| | Problem | Level | Minutes |
|---|---|---|---|
| A | [Move Zeroes](https://leetcode.com/problems/move-zeroes/) (LeetCode 283) | Easy | 10 |
| B | [Min Stack](https://leetcode.com/problems/min-stack/) (LeetCode 155) | Medium | 10 |
| C | [Course Schedule](https://leetcode.com/problems/course-schedule/) (LeetCode 207) | Medium | 25 |

<details>
<summary><strong>Set 10: answers and follow-up</strong></summary>

- **A.** [Solution: Move Zeroes](../05-core-patterns/02-two-pointers-same-direction.md#p2-move-zeroes-leetcode-283-easy). *Two pointers: same direction.* A `write` pointer marks where the next non-zero value goes. Swap it into place. O(n) time, O(1) space.
- **B.** [Solution: Min Stack](../03-linked-lists-stacks-queues/05-stack-from-zero.md#p10-min-stack-leetcode-155-medium). *Design: data structure.* Store with each item the minimum of the stack up to that item. Every operation is O(1) time (amortized for `push` on a `vector`). O(n) space.
- **C.** [Solution: Course Schedule](../08-graphs/06-topological-sort.md#p1-course-schedule-leetcode-207-medium). *Topological sort.* Remove courses with no unmet prerequisite, one by one. All can be finished exactly when all get removed. O(V + E) time and space.
- **Follow-up after C:** "Solve it with DFS instead."
  - *Answer:* Give each node one of three states: not visited, on the current path, done. There is a cycle exactly when some edge leads to a node on the current path.

</details>

## 4. On-site Medium sets (11 to 20)

"On-site" means the later rounds, in an office or on a video call. All problems here are Medium. Each set takes 45 or 60 minutes.

### Set 11 (45 minutes)

| | Problem | Level | Minutes |
|---|---|---|---|
| A | [Group Anagrams](https://leetcode.com/problems/group-anagrams/) (LeetCode 49) | Medium | 15 |
| B | [LRU Cache](https://leetcode.com/problems/lru-cache/) (LeetCode 146) | Medium | 30 |

<details>
<summary><strong>Set 11: answers and follow-up</strong></summary>

- **A.** [Solution: Group Anagrams](../02-arrays-strings-hashing/04-hashing-patterns.md#p9-group-anagrams-leetcode-49-medium). *Group by key.* Use the sorted word as the map key. For n words of length at most L: O(n * L log L) time on average, O(n * L) space.
- **B.** [Solution: LRU Cache](../13-design-problems/01-lru-and-lfu-cache.md#p1-lru-cache-leetcode-146-medium). *Design: hash map plus linked list.* The map finds a node. The doubly linked list keeps the order of use. `get` and `put` are O(1) on average. O(capacity) space.
- **Follow-up after B:** "Make the cache safe for many threads."
  - *Answer:* Protect `get` and `put` with one mutex (a lock that one thread at a time can hold). A lock that lets many readers in together is wrong for `get`, because `get` also changes the list. To reduce waiting, split the keys into several caches with their own locks. The use order then holds only inside each part.

</details>

### Set 12 (45 minutes)

| | Problem | Level | Minutes |
|---|---|---|---|
| A | [Lowest Common Ancestor of a Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/) (LeetCode 236) | Medium | 20 |
| B | [3Sum](https://leetcode.com/problems/3sum/) (LeetCode 15) | Medium | 25 |

<details>
<summary><strong>Set 12: answers and follow-up</strong></summary>

- **A.** [Solution: Lowest Common Ancestor of a Binary Tree](../07-trees/03-tree-dfs-problems.md#p19-lowest-common-ancestor-of-a-binary-tree-leetcode-236-medium). *Tree DFS, Lowest common ancestor.* Each call returns what it found in its subtree. A node that is `p` or `q` returns itself. A node that gets a result from both sides is the answer. O(n) time, O(h) space.
- **B.** [Solution: 3Sum](../05-core-patterns/01-two-pointers-opposite-ends.md#p4-3sum-leetcode-15-medium). *Two pointers: opposite ends.* Sort, fix one value, and search for the pair with two pointers. Skip repeated values. O(n^2) time, plus the space of the sort and the output.
- **Follow-up after B:** "Find the triple with the sum closest to a target."
  - *Answer:* Use the same loops. Compare each sum with the best so far. Then move the left pointer if the sum is too small and the right one if it is too large. Still O(n^2). See [LeetCode 16](../05-core-patterns/01-two-pointers-opposite-ends.md#p5-3sum-closest-leetcode-16-medium).

</details>

### Set 13 (60 minutes)

| | Problem | Level | Minutes |
|---|---|---|---|
| A | [Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) (LeetCode 739) | Medium | 15 |
| B | [Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree/) (LeetCode 98) | Medium | 20 |
| C | [Koko Eating Bananas](https://leetcode.com/problems/koko-eating-bananas/) (LeetCode 875) | Medium | 25 |

<details>
<summary><strong>Set 13: answers and follow-up</strong></summary>

- **A.** [Solution: Daily Temperatures](../05-core-patterns/12-monotonic-stack.md#p3-daily-temperatures-leetcode-739-medium). *Monotonic stack.* The stack holds the indexes of days that still wait. A warmer day pops them, and the answer is the index difference. O(n) time, O(n) space.
- **B.** [Solution: Validate Binary Search Tree](../07-trees/06-bst-from-zero.md#p6-validate-binary-search-tree-leetcode-98-medium). *BST property.* Pass down an open range of allowed values. Values can be any `int`, so use a wider type or pointers for the limits. O(n) time, O(h) space.
- **C.** [Solution: Koko Eating Bananas](../04-sorting-searching/07-binary-search-on-answer.md#p1-koko-eating-bananas-leetcode-875-medium). *Binary search on answer.* Search the speed from 1 to the largest pile. Sum the rounded-up hours in `long long`. O(n log M) time for largest pile M, O(1) space.
- **Follow-up after C:** "Why is binary search allowed here?"
  - *Answer:* If a speed is fast enough, every higher speed is also fast enough. So the speeds look like "no, no, yes, yes", and you search for the first "yes".

</details>

### Set 14 (45 minutes)

| | Problem | Level | Minutes |
|---|---|---|---|
| A | [Subsets](https://leetcode.com/problems/subsets/) (LeetCode 78) | Medium | 15 |
| B | [Coin Change](https://leetcode.com/problems/coin-change/) (LeetCode 322) | Medium | 30 |

<details>
<summary><strong>Set 14: answers and follow-up</strong></summary>

- **A.** [Solution: Subsets](../06-recursion-backtracking-greedy/02-backtracking-subsets.md#p2-subsets-leetcode-78-medium). *Backtracking: subsets.* Record the current subset at every call, then extend it with each later item. O(n * 2^n) time, O(n) extra space besides the output.
- **B.** [Solution: Coin Change](../09-dynamic-programming/05-unbounded-knapsack.md#p3-coin-change-leetcode-322-medium). *Unbounded knapsack.* The best count for amount `a` is 1 plus the smallest count for `a - c`, over all coins c. Mark amounts that cannot be made. O(k * amount) time for k coins, O(amount) space.
- **Follow-up after B:** "Why does taking the largest coin first fail?"
  - *Answer:* With coins 1, 3, 4 and amount 6, it takes 4, 1, 1, which is three coins. Two coins of 3 are better.

</details>

### Set 15 (60 minutes)

| | Problem | Level | Minutes |
|---|---|---|---|
| A | [Container With Most Water](https://leetcode.com/problems/container-with-most-water/) (LeetCode 11) | Medium | 15 |
| B | [Implement Trie (Prefix Tree)](https://leetcode.com/problems/implement-trie-prefix-tree/) (LeetCode 208) | Medium | 20 |
| C | [Network Delay Time](https://leetcode.com/problems/network-delay-time/) (LeetCode 743) | Medium | 25 |

<details>
<summary><strong>Set 15: answers and follow-up</strong></summary>

- **A.** [Solution: Container With Most Water](../05-core-patterns/01-two-pointers-opposite-ends.md#p10-container-with-most-water-leetcode-11-medium). *Two pointers: opposite ends.* Start with the widest pair and move the shorter line, because no narrower pair that uses it can be better. O(n) time, O(1) space.
- **B.** [Solution: Implement Trie (Prefix Tree)](../07-trees/13-trie.md#p1-implement-trie-prefix-tree-leetcode-208-medium). *Trie.* Each node has up to 26 children and an end mark. `search` checks the mark and `startsWith` does not. O(L) time per call for a word of length L. O(26 S) space for S inserted letters.
- **C.** [Solution: Network Delay Time](../08-graphs/08-dijkstra.md#p1-network-delay-time-leetcode-743-medium). *Dijkstra.* Find the shortest time to every node. The answer is the largest one, or -1 if a node is unreachable. O(E log V) time, O(V + E) space.
- **Follow-up after C:** "Why is plain BFS not enough? What about negative times?"
  - *Answer:* BFS counts edges, so it does not handle different edge costs. With negative weights Dijkstra can give wrong answers, so use Bellman-Ford.

</details>

### Set 16 (45 minutes)

| | Problem | Level | Minutes |
|---|---|---|---|
| A | [Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) (LeetCode 560) | Medium | 20 |
| B | [Course Schedule II](https://leetcode.com/problems/course-schedule-ii/) (LeetCode 210) | Medium | 25 |

<details>
<summary><strong>Set 16: answers and follow-up</strong></summary>

- **A.** [Solution: Subarray Sum Equals K](../00-start-here/05-how-to-solve-any-problem.md#p2-subarray-sum-equals-k-leetcode-560-medium). *Prefix sum with hash map.* Count how often each prefix sum has appeared, starting with sum 0 once. At each position, add the count of `current - k`. O(n) time on average, O(n) space.
- **B.** [Solution: Course Schedule II](../08-graphs/06-topological-sort.md#p2-course-schedule-ii-leetcode-210-medium). *Topological sort.* Kahn's algorithm gives the order. If it contains fewer than all courses, there is a cycle, so return an empty list. O(V + E) time and space. The code in the linked solution shows the DFS method instead.
- **Follow-up after B:** "There is no cycle. How can you tell whether the order is the only one?"
  - *Answer:* The order is unique exactly when the Kahn queue never holds two courses at once. Two waiting courses can be taken in either order. One waiting course at every step leaves no choice.

</details>

### Set 17 (45 minutes)

| | Problem | Level | Minutes |
|---|---|---|---|
| A | [Decode String](https://leetcode.com/problems/decode-string/) (LeetCode 394) | Medium | 20 |
| B | [Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence/) (LeetCode 300) | Medium | 25 |

<details>
<summary><strong>Set 17: answers and follow-up</strong></summary>

- **A.** [Solution: Decode String](../03-linked-lists-stacks-queues/05-stack-from-zero.md#p14-decode-string-leetcode-394-medium). *Stack simulation.* On `[`, save the outer text and the count. On `]`, append the inner text that many times to the outer text. For input length n, output length L and nesting depth d, with no empty brackets: O(n + L * (d + 1)) time and O(n + L) space.
- **B.** [Solution: Longest Increasing Subsequence](../09-dynamic-programming/06-longest-increasing-subsequence.md#p1-longest-increasing-subsequence-leetcode-300-medium). *LIS DP.* For each chain length, keep the smallest possible last value, and place each item with `lower_bound`. O(n log n) time, O(n) space. This list of last values is not always a real subsequence.
- **Follow-up after B:** "Now equal neighbors are allowed (non-decreasing)."
  - *Answer:* Use `upper_bound` instead of `lower_bound`, so that an equal value can extend a chain.

</details>

### Set 18 (45 minutes)

| | Problem | Level | Minutes |
|---|---|---|---|
| A | [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) (LeetCode 347) | Medium | 20 |
| B | [Construct Binary Tree from Preorder and Inorder Traversal](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/) (LeetCode 105) | Medium | 25 |

<details>
<summary><strong>Set 18: answers and follow-up</strong></summary>

- **A.** [Solution: Top K Frequent Elements](../05-core-patterns/14-top-k-and-heaps.md#p4-top-k-frequent-elements-leetcode-347-medium). *Top K with heap, or Counting or bucket sort.* Count the values. Then use buckets indexed by count, O(n) time on average, or a min-heap of size k, O(n + m log k) time on average for m different values. Both need O(n) space at most.
- **B.** [Solution: Construct Binary Tree from Preorder and Inorder Traversal](../07-trees/05-tree-construction-and-serialization.md#p3-construct-binary-tree-from-preorder-and-inorder-traversal-leetcode-105-medium). *Tree construction.* Preorder gives the next root. Its place in inorder splits left from right. With a map from value to index: O(n) time on average, O(n) space.
- **Follow-up after B:** "Can you rebuild the tree from preorder and postorder?"
  - *Answer:* Not always in only one way. When a node has one child, these two orders do not say whether it is the left or the right child.

</details>

### Set 19 (60 minutes)

| | Problem | Level | Minutes |
|---|---|---|---|
| A | [Jump Game](https://leetcode.com/problems/jump-game/) (LeetCode 55) | Medium | 15 |
| B | [Insert Delete GetRandom O(1)](https://leetcode.com/problems/insert-delete-getrandom-o1/) (LeetCode 380) | Medium | 20 |
| C | [Cheapest Flights Within K Stops](https://leetcode.com/problems/cheapest-flights-within-k-stops/) (LeetCode 787) | Medium | 25 |

<details>
<summary><strong>Set 19: answers and follow-up</strong></summary>

- **A.** [Solution: Jump Game](../06-recursion-backtracking-greedy/06-greedy-foundations.md#p6-jump-game-leetcode-55-medium). *Greedy reach extension.* Keep the farthest index you can reach. Fail if the current index is beyond it. O(n) time, O(1) space.
- **B.** [Solution: Insert Delete GetRandom O(1)](../13-design-problems/04-hashing-and-randomized-design.md#p7-insert-delete-getrandom-o1-leetcode-380-medium). *Design: data structure.* A vector holds the values and a map holds their positions. To remove, move the last value into the hole. O(1) time on average per operation (amortized for `insert`). O(n) space.
- **C.** [Solution: Cheapest Flights Within K Stops](../08-graphs/09-bellman-ford-and-spfa.md#p2-cheapest-flights-within-k-stops-leetcode-787-medium). *Bellman-Ford.* Run k + 1 rounds. Each round reads from a copy of the previous one, so a route gains at most one flight per round. O((k + 1) * (n + E)) time, O(n) space.
- **Follow-up after C:** "Why does Dijkstra with one distance per city fail here?"
  - *Answer:* The cheapest way to reach a city may use too many flights, while a more expensive way with fewer flights can still reach the target. The state must include the number of flights.

</details>

### Set 20 (45 minutes)

| | Problem | Level | Minutes |
|---|---|---|---|
| A | [Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/) (LeetCode 424) | Medium | 22 |
| B | [Word Search](https://leetcode.com/problems/word-search/) (LeetCode 79) | Medium | 23 |

<details>
<summary><strong>Set 20: answers and follow-up</strong></summary>

- **A.** [Solution: Longest Repeating Character Replacement](../05-core-patterns/05-sliding-window-variable.md#p6-longest-repeating-character-replacement-leetcode-424-medium). *Variable sliding window.* A window works when its length minus the count of its most common letter is at most k. O(n) time, O(1) space for 26 counts.
- **B.** [Solution: Word Search](../06-recursion-backtracking-greedy/04-backtracking-constraint-search.md#p2-word-search-leetcode-79-medium). *Backtracking: constraint search.* Start a DFS at each cell, mark the cells on the current path, and restore them on return. O(m * n * 3^L) time for word length L, O(L) space.
- **Follow-up after B:** "Why do you restore a cell after the recursive calls?"
  - *Answer:* The mark means "used on the current path". After you leave the cell, a different path may use it.

</details>

## 5. On-site Hard sets (21 to 30)

Each set starts with a Medium problem and then has at least one Hard problem. Each takes 60 or 75 minutes.

### Set 21 (60 minutes)

| | Problem | Level | Minutes |
|---|---|---|---|
| A | [Non-overlapping Intervals](https://leetcode.com/problems/non-overlapping-intervals/) (LeetCode 435) | Medium | 20 |
| B | [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/) (LeetCode 42) | Hard | 40 |

<details>
<summary><strong>Set 21: answers and follow-up</strong></summary>

- **A.** [Solution: Non-overlapping Intervals](../05-core-patterns/09-merge-intervals.md#p6-non-overlapping-intervals-leetcode-435-medium). *Interval scheduling.* Sort by end. Keep each interval that starts at or after the last kept end. Remove the rest. O(n log n) time, plus the space of the sort.
- **B.** [Solution: Trapping Rain Water](../05-core-patterns/01-two-pointers-opposite-ends.md#p13-trapping-rain-water-leetcode-42-hard). *Two pointers: opposite ends.* Keep the highest bar seen from each side. Handle the side with the lower current bar, because the maximum on that side decides its water. O(n) time, O(1) space.
- **Follow-up after B:** "Can a stack solve it too?"
  - *Answer:* Yes. A monotonic stack adds the water in horizontal layers, in O(n) time and O(n) space.

</details>

### Set 22 (60 minutes)

| | Problem | Level | Minutes |
|---|---|---|---|
| A | [Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring/) (LeetCode 5) | Medium | 25 |
| B | [Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/) (LeetCode 295) | Hard | 35 |

<details>
<summary><strong>Set 22: answers and follow-up</strong></summary>

- **A.** [Solution: Longest Palindromic Substring](../10-string-algorithms/01-palindromes-and-manacher.md#p3-longest-palindromic-substring-leetcode-5-medium). *Expand around center.* Grow a palindrome from each of the 2n - 1 centers (letters and gaps). O(n^2) time, O(1) extra space besides the result.
- **B.** [Solution: Find Median from Data Stream](../05-core-patterns/15-two-heaps.md#p1-find-median-from-data-stream-leetcode-295-hard). *Two heaps.* A max-heap holds the smaller half and a min-heap the larger half. Keep the sizes balanced. Adding is O(log n) time and reading the median is O(1). O(n) space.
- **Follow-up after B:** "All numbers are between 0 and 100. Can you do better?"
  - *Answer:* Keep 101 counts. Adding is O(1). To find the median, walk the counts to the middle position, or to both middle positions. That is at most 101 steps.

</details>

### Set 23 (60 minutes)

| | Problem | Level | Minutes |
|---|---|---|---|
| A | [Time Based Key-Value Store](https://leetcode.com/problems/time-based-key-value-store/) (LeetCode 981) | Medium | 25 |
| B | [Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) (LeetCode 23) | Hard | 35 |

<details>
<summary><strong>Set 23: answers and follow-up</strong></summary>

- **A.** [Solution: Time Based Key-Value Store](../13-design-problems/04-hashing-and-randomized-design.md#p6-time-based-key-value-store-leetcode-981-medium). *Design: data structure, Binary search on index.* Map each key to a list of (time, value) pairs, already sorted because times grow. Take the entry just before `upper_bound` of the asked time. If there is no such entry, return an empty string. `get` makes O(log m) comparisons for m entries of that key, plus the cost of hashing (on average) and copying strings. The space is the total length of everything stored.
- **B.** [Solution: Merge k Sorted Lists](../05-core-patterns/16-k-way-merge.md#p1-merge-k-sorted-lists-leetcode-23-hard). *K-way merge.* A min-heap holds the front node of each list. For N nodes in k lists: O(k + N log k) time, O(k) space.
- **Follow-up after B:** "Do it without a heap."
  - *Answer:* Merge the lists in pairs, round after round. There are about log k rounds, so the time bound stays the same. Done with a loop, it needs O(1) extra space.

</details>

### Set 24 (60 minutes)

| | Problem | Level | Minutes |
|---|---|---|---|
| A | [Combination Sum](https://leetcode.com/problems/combination-sum/) (LeetCode 39) | Medium | 20 |
| B | [Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram/) (LeetCode 84) | Hard | 40 |

<details>
<summary><strong>Set 24: answers and follow-up</strong></summary>

- **A.** [Solution: Combination Sum](../06-recursion-backtracking-greedy/03-backtracking-permutations-combinations.md#p5-combination-sum-leetcode-39-medium). *Backtracking: combinations.* Pass the same index again to allow reuse. Sort first, and stop the loop when a value is larger than what remains. The time is exponential. The depth is at most the target divided by the smallest value, so the extra space besides the output grows with that depth.
- **B.** [Solution: Largest Rectangle in Histogram](../05-core-patterns/12-monotonic-stack.md#p15-largest-rectangle-in-histogram-leetcode-84-hard). *Monotonic stack.* Keep a stack of bars with rising heights. A popped bar has its right wall at the current index and its left wall just below it in the stack (or the start of the array, if the stack is empty). At the end, pop everything, as if a bar of height 0 followed. O(n) time, O(n) space.
- **Follow-up after B:** "How does this help find the largest rectangle of ones in a grid?"
  - *Answer:* For each row, build the heights of consecutive ones that end in that row, and solve that histogram. O(rows x cols) time. See [LeetCode 85](../05-core-patterns/12-monotonic-stack.md#p16-maximal-rectangle-leetcode-85-hard).

</details>

### Set 25 (60 minutes)

| | Problem | Level | Minutes |
|---|---|---|---|
| A | [Word Break](https://leetcode.com/problems/word-break/) (LeetCode 139) | Medium | 25 |
| B | [Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/) (LeetCode 124) | Hard | 35 |

<details>
<summary><strong>Set 25: answers and follow-up</strong></summary>

- **A.** [Solution: Word Break](../09-dynamic-programming/02-one-dimensional-dp.md#p10-word-break-leetcode-139-medium). *1D DP.* A prefix can be split if a shorter splittable prefix is followed by a dictionary word. Limit that word to the longest word length L. The main loop is O(n * L^2) time on average, after building the word set. O(n + D) space for D letters in the dictionary.
- **B.** [Solution: Binary Tree Maximum Path Sum](../07-trees/03-tree-dfs-problems.md#p26-binary-tree-maximum-path-sum-leetcode-124-hard). *Tree DFS.* Each call returns the best downward path from its node, and drops negative child gains. The path that bends at the node updates a global best, which starts very low. O(n) time, O(h) space.
- **Follow-up after B:** "Return the nodes of the best path."
  - *Answer:* Store the gain of every node and remember where the best path bends. From there, take each child whose gain is positive. Below such a child, keep stepping into the child with the larger gain, while that gain is positive.

</details>

### Set 26 (60 minutes)

| | Problem | Level | Minutes |
|---|---|---|---|
| A | [Accounts Merge](https://leetcode.com/problems/accounts-merge/) (LeetCode 721) | Medium | 30 |
| B | [Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/) (LeetCode 239) | Hard | 30 |

<details>
<summary><strong>Set 26: answers and follow-up</strong></summary>

- **A.** [Solution: Accounts Merge](../08-graphs/07-union-find.md#p5-accounts-merge-leetcode-721-medium). *Union-Find.* Unite account indexes that share an email, using a map from email to the first account that had it. Then collect and sort the emails of each group, and put the name first. For n accounts, E emails and strings of length at most L: sorting takes O(E log E * L) time, hashing O(E * L) on average, and Union-Find O((n + E) log n) at most. O((n + E) * L) space.
- **B.** [Solution: Sliding Window Maximum](../05-core-patterns/13-monotonic-queue.md#p1-sliding-window-maximum-leetcode-239-hard). *Monotonic queue.* A deque holds indexes with falling values. Drop values that are not bigger than the new one at the back, and expired indexes at the front. The front is then the maximum. O(n) time, O(k) space besides the output.
- **Follow-up after B:** "There is a `while` loop inside the `for` loop. Why is it O(n)?"
  - *Answer:* Each index enters the deque once and leaves it at most once, so all loops inside together remove at most n indexes.

</details>

### Set 27 (60 minutes)

| | Problem | Level | Minutes |
|---|---|---|---|
| A | [Maximum Product Subarray](https://leetcode.com/problems/maximum-product-subarray/) (LeetCode 152) | Medium | 25 |
| B | [Word Ladder](https://leetcode.com/problems/word-ladder/) (LeetCode 127) | Hard | 35 |

<details>
<summary><strong>Set 27: answers and follow-up</strong></summary>

- **A.** [Solution: Maximum Product Subarray](../05-core-patterns/08-kadane-and-subarray-dp.md#p4-maximum-product-subarray-leetcode-152-medium). *Kadane.* Keep both the largest and the smallest product ending here, because a negative value can swap their roles. O(n) time, O(1) space.
- **B.** [Solution: Word Ladder](../08-graphs/04-bfs-shortest-path-patterns.md#p10-word-ladder-leetcode-127-hard). *Bidirectional BFS.* Try all 26 letters at each position. Search from both ends and grow the smaller side. The answer counts the words in the chain, not the changes. Return 0 if no chain exists, for example when the end word is not in the list. For N words of length L: O(26 * N * L^2) time on average, O(N * L) space.
- **Follow-up after B:** "Why search from both ends?"
  - *Answer:* Each side only needs to go about half the distance, so usually far fewer words are expanded. The worst-case bound does not improve.

</details>

### Set 28 (60 minutes)

| | Problem | Level | Minutes |
|---|---|---|---|
| A | [Longest Common Subsequence](https://leetcode.com/problems/longest-common-subsequence/) (LeetCode 1143) | Medium | 20 |
| B | [Split Array Largest Sum](https://leetcode.com/problems/split-array-largest-sum/) (LeetCode 410) | Hard | 40 |

<details>
<summary><strong>Set 28: answers and follow-up</strong></summary>

- **A.** [Solution: Longest Common Subsequence](../09-dynamic-programming/07-lcs-and-edit-distance.md#p1-longest-common-subsequence-leetcode-1143-medium). *LCS DP.* If the last characters match, add 1 to the diagonal cell. Otherwise take the better result of dropping the last character of one string or the other. O(n * m) time and space, and one row of memory is possible.
- **B.** [Solution: Split Array Largest Sum](../04-sorting-searching/07-binary-search-on-answer.md#p11-split-array-largest-sum-leetcode-410-hard). *Binary search on answer.* Search the largest allowed part sum, from the largest item to the total. A greedy pass counts the fewest parts needed, and a limit works when that count is at most k. O(n log S) time for total S, O(1) space.
- **Follow-up after B:** "What if numbers can be negative?"
  - *Answer:* The greedy check fails, because a sum that is too large can become small again. Use DP over (position, number of parts) in O(n^2 * k) time.

</details>

### Set 29 (75 minutes)

| | Problem | Level | Minutes |
|---|---|---|---|
| A | [Path With Minimum Effort](https://leetcode.com/problems/path-with-minimum-effort/) (LeetCode 1631) | Medium | 20 |
| B | [Serialize and Deserialize Binary Tree](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/) (LeetCode 297) | Hard | 25 |
| C | [Maximum Profit in Job Scheduling](https://leetcode.com/problems/maximum-profit-in-job-scheduling/) (LeetCode 1235) | Hard | 30 |

<details>
<summary><strong>Set 29: answers and follow-up</strong></summary>

- **A.** [Solution: Path With Minimum Effort](../08-graphs/08-dijkstra.md#p5-path-with-minimum-effort-leetcode-1631-medium). *Dijkstra.* The cost of a path is its largest step, so the new cost of a neighbor is `max(current, step)`. For a grid of mn cells: O(mn log(mn)) time, O(mn) space.
- **B.** [Solution: Serialize and Deserialize Binary Tree](../07-trees/05-tree-construction-and-serialization.md#p11-serialize-and-deserialize-binary-tree-leetcode-297-hard). *Tree construction.* Write preorder with a marker for each missing child. One recursive reader rebuilds the tree. O(n) time each way, O(n) space.
- **C.** [Solution: Maximum Profit in Job Scheduling](../09-dynamic-programming/02-one-dimensional-dp.md#p15-maximum-profit-in-job-scheduling-leetcode-1235-hard). *1D DP.* Sort by end time. For each job, either skip it or add its profit to the best of the jobs that end by its start, found by binary search. O(n log n) time, O(n) space.
- **Follow-up after C:** "You may take at most k jobs."
  - *Answer:* Add the number of jobs to the state. The time becomes O(n log n + n * k).

</details>

### Set 30 (75 minutes)

| | Problem | Level | Minutes |
|---|---|---|---|
| A | [Rotate Image](https://leetcode.com/problems/rotate-image/) (LeetCode 48) | Medium | 15 |
| B | [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/) (LeetCode 76) | Hard | 25 |
| C | [Word Search II](https://leetcode.com/problems/word-search-ii/) (LeetCode 212) | Hard | 35 |

<details>
<summary><strong>Set 30: answers and follow-up</strong></summary>

- **A.** [Solution: Rotate Image](../02-arrays-strings-hashing/05-matrix-problems.md#p7-rotate-image-leetcode-48-medium). *In-place array manipulation.* For a clockwise turn, transpose the matrix (swap each pair across the main diagonal once), then reverse every row. O(n^2) time, O(1) space.
- **B.** [Solution: Minimum Window Substring](../05-core-patterns/05-sliding-window-variable.md#p7-minimum-window-substring-leetcode-76-hard). *Variable sliding window.* Keep how many of each character are still needed, and one total. Grow until nothing is needed, then shrink while that stays true. O(m + n) time for string lengths m and n, O(1) space for a fixed character table.
- **C.** [Solution: Word Search II](../07-trees/13-trie.md#p9-word-search-ii-leetcode-212-hard). *Trie, Backtracking: constraint search.* Put all words in a trie and walk the grid and the trie together. Cut a branch as soon as no word continues. With word length at most L: at most O(mn * 4 * 3^(L-1)) search steps, plus building the trie. O(26 S + L) space for S letters in all words.
- **Follow-up after C:** "How do you avoid reporting one word twice?"
  - *Answer:* When you report a word, erase its end mark in the trie. Keep walking, because a longer word may continue from there.

</details>

## 6. After each mock

Spend 15 minutes on review. Pick your **weakest category** and do the matching action.

| Weakest category | Action |
|---|---|
| Understanding | Practice [restating](../00-start-here/05-how-to-solve-any-problem.md#step-1-understand-and-restate) and [asking questions](../00-start-here/05-how-to-solve-any-problem.md#step-2-ask-clarifying-questions) |
| Approach | Read [Lookalike Patterns](../01-pattern-recognition/07-lookalike-patterns.md), then do 10 [recognition drills](../01-pattern-recognition/10-recognition-drills-medium.md) |
| Code | Write the failed code again from memory. See [Common Bugs](06-common-bugs-in-cpp.md) and the [Template Cheat Sheet](07-template-cheat-sheet.md) |
| Testing | Use the [Edge Cases and Testing Checklist](05-edge-cases-and-testing-checklist.md) |
| Complexity and talking | Review [Big-O From Zero](../00-start-here/03-big-o-from-zero.md) and say [these phrases](../00-start-here/05-how-to-solve-any-problem.md#exact-phrases-to-say-out-loud) aloud |

Then keep a redo list. Put every problem that scored below 14 of 20 on it. Solve it again after about three days, from an empty file. Remove it when you solve it in time without hints.

If you already know a problem in a new set, still run it to practice speaking. Its Approach score then tells you little.
