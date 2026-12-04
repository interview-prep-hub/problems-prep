# The Must-Do 100

> **Level:** Intermediate · **Priority:** T1 · **Time:** 3030 min for first attempts · **Read first:** [How to Recognize Any Problem](../01-pattern-recognition/01-how-to-recognize-any-problem.md) · **Next:** [Famous Problem Lists Mapped](02-famous-lists-mapped.md)

These are 100 problems to solve before your interview, in a suggested order. There are 13 Easy, 72 Medium and 15 Hard problems. They cover the main interview patterns, but not every pattern in this guide.

This list is a choice made for this guide. It is not an official list, and no list can tell you what you will be asked.

## How to use this list

1. **Open the LeetCode link, not the solution.** The Pattern and Key idea columns give the answer away, so cover them.
2. **Name the pattern first.** Say which words or limits in the problem point to it. If you cannot, use [When You Do Not Recognize the Problem](../01-pattern-recognition/12-when-you-do-not-recognize-it.md).
3. **Code it with a timer.** Good limits are 15 minutes for Easy, 30 for Medium and 45 for Hard. The time at the top of this page is the sum of these limits. Reading and review take extra time.
4. **Compare with the solution** when you finish or when the timer ends. The problem title links to it. Check your complexity and your edge cases.
5. **Mark the result:** solved alone, needed help, or failed. Solve the last two kinds again from an empty file after one day, and again after one week.

**Short of time?** Do the 40 problems marked ★ first, in the same order. Their time limits add up to 1110 minutes.

**LeetCode Premium:** only number 46 in this list (Meeting Rooms II, LeetCode 253) needs a paid account. Its solution here states the problem, so you can still practice it.

## Stage 1: Arrays, hashing and matrices (1 to 9)

**Recognize it:** The question asks "have I seen this before?", "how many of each?" or "which items belong together?". A hash map or set answers these fast. When each position needs something about all the items before it or after it, scan once and keep a running value. Grid questions with no search ask for a careful walk over rows and columns. When the answer depends on which of the values 1 to n are present, you may change the array, and extra memory is not allowed, the array itself can work as the hash table.

**Read:** [Arrays From Zero](../02-arrays-strings-hashing/01-arrays-from-zero.md), [Strings From Zero](../02-arrays-strings-hashing/02-strings-from-zero.md), [Hash Tables From Zero](../02-arrays-strings-hashing/03-hash-tables-from-zero.md), [Hashing Patterns](../02-arrays-strings-hashing/04-hashing-patterns.md), [Matrix Problems](../02-arrays-strings-hashing/05-matrix-problems.md), [Cyclic Sort and Index as Hash](../05-core-patterns/10-cyclic-sort.md).

| # | Problem and solution | LeetCode | Level | Pattern | Key idea |
|---|---|---|---|---|---|
| 1 ★ | [Two Sum](../00-start-here/05-how-to-solve-any-problem.md#p1-two-sum-leetcode-1-easy) | [1](https://leetcode.com/problems/two-sum/) | Easy | Hash map lookup | For each value x, look up `target - x` among the earlier values in a hash map. Then store x. |
| 2 | [Valid Anagram](../02-arrays-strings-hashing/02-strings-from-zero.md#p2-valid-anagram-leetcode-242-easy) | [242](https://leetcode.com/problems/valid-anagram/) | Easy | Frequency counting | Count letters up for one string and down for the other. Every count must end at 0. |
| 3 ★ | [Group Anagrams](../02-arrays-strings-hashing/04-hashing-patterns.md#p9-group-anagrams-leetcode-49-medium) | [49](https://leetcode.com/problems/group-anagrams/) | Medium | Group by key | Use the sorted word as the key. Words with the same key are one group. |
| 4 | [Best Time to Buy and Sell Stock](../02-arrays-strings-hashing/01-arrays-from-zero.md#p5-best-time-to-buy-and-sell-stock-leetcode-121-easy) | [121](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) | Easy | Prefix and suffix scan | Keep the lowest price so far. Treat today as the selling day. |
| 5 ★ | [Product of Array Except Self](../02-arrays-strings-hashing/01-arrays-from-zero.md#p8-product-of-array-except-self-leetcode-238-medium) | [238](https://leetcode.com/problems/product-of-array-except-self/) | Medium | Prefix and suffix scan | Store the product of everything to the left. Then multiply in a running product from the right. |
| 6 | [Longest Consecutive Sequence](../02-arrays-strings-hashing/04-hashing-patterns.md#p10-longest-consecutive-sequence-leetcode-128-medium) | [128](https://leetcode.com/problems/longest-consecutive-sequence/) | Medium | Hash map lookup | Put all values in a set. Start counting only at an x where `x - 1` is missing. |
| 7 | [Spiral Matrix](../02-arrays-strings-hashing/05-matrix-problems.md#p5-spiral-matrix-leetcode-54-medium) | [54](https://leetcode.com/problems/spiral-matrix/) | Medium | Matrix traversal | Keep four borders around the unread part. Check that something is left before the bottom row and the left column. |
| 8 | [Rotate Image](../02-arrays-strings-hashing/05-matrix-problems.md#p7-rotate-image-leetcode-48-medium) | [48](https://leetcode.com/problems/rotate-image/) | Medium | In-place array manipulation | Transpose the matrix, then reverse every row. |
| 9 | [First Missing Positive](../05-core-patterns/10-cyclic-sort.md#p7-first-missing-positive-leetcode-41-hard) | [41](https://leetcode.com/problems/first-missing-positive/) | Hard | Cyclic sort | Swap each value v from 1 to n into index v - 1, unless that slot already holds v. The first index i without i + 1 gives the answer i + 1, else n + 1. |

## Stage 2: Two pointers (10 to 14)

**Recognize it:** The array is sorted (or you may sort it) and you need a pair or a triple. Or you must compare two ends, or rearrange items in place.

**Read:** [Two Pointers: Opposite Ends](../05-core-patterns/01-two-pointers-opposite-ends.md), [Two Pointers: Same Direction](../05-core-patterns/02-two-pointers-same-direction.md), [Quick Sort and Quickselect](../04-sorting-searching/03-quick-sort-and-quickselect.md) (splitting an array into three groups).

| # | Problem and solution | LeetCode | Level | Pattern | Key idea |
|---|---|---|---|---|---|
| 10 | [Two Sum II - Input Array Is Sorted](../05-core-patterns/01-two-pointers-opposite-ends.md#p3-two-sum-ii---input-array-is-sorted-leetcode-167-medium) | [167](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) | Medium | Two pointers: opposite ends | If the sum is too small, move `left` up. If it is too big, move `right` down. |
| 11 ★ | [3Sum](../05-core-patterns/01-two-pointers-opposite-ends.md#p4-3sum-leetcode-15-medium) | [15](https://leetcode.com/problems/3sum/) | Medium | Two pointers: opposite ends | Sort. Fix one value, then run a pair search to its right. Skip repeated values. |
| 12 | [Sort Colors](../04-sorting-searching/03-quick-sort-and-quickselect.md#p2-sort-colors-leetcode-75-medium) | [75](https://leetcode.com/problems/sort-colors/) | Medium | In-place array manipulation | Scan with `mid`. `low` is the next place for a 0, `high` for a 2. After a swap with `high`, do not move `mid`. |
| 13 ★ | [Container With Most Water](../05-core-patterns/01-two-pointers-opposite-ends.md#p10-container-with-most-water-leetcode-11-medium) | [11](https://leetcode.com/problems/container-with-most-water/) | Medium | Two pointers: opposite ends | Start with the widest pair. Move the shorter line inward, because no narrower container that uses it can be better. |
| 14 | [Trapping Rain Water](../05-core-patterns/01-two-pointers-opposite-ends.md#p13-trapping-rain-water-leetcode-42-hard) | [42](https://leetcode.com/problems/trapping-rain-water/) | Hard | Two pointers: opposite ends | Handle the side with the lower bar. The water above it is that side's highest bar so far minus its own height. |

## Stage 3: Sliding window (15 to 19)

**Recognize it:** You need the longest, shortest or matching **contiguous** part of an array or string (no gaps). A rule tells you when to grow or shrink this window, and neither edge ever has to move back.

**Read:** [Sliding Window: Fixed Size](../05-core-patterns/04-sliding-window-fixed.md), [Sliding Window: Variable Size](../05-core-patterns/05-sliding-window-variable.md).

| # | Problem and solution | LeetCode | Level | Pattern | Key idea |
|---|---|---|---|---|---|
| 15 ★ | [Longest Substring Without Repeating Characters](../05-core-patterns/05-sliding-window-variable.md#p3-longest-substring-without-repeating-characters-leetcode-3-medium) | [3](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | Medium | Variable sliding window | Remember the last index of each character. Jump `left` past a repeat, and never move it back. |
| 16 | [Minimum Size Subarray Sum](../05-core-patterns/05-sliding-window-variable.md#p2-minimum-size-subarray-sum-leetcode-209-medium) | [209](https://leetcode.com/problems/minimum-size-subarray-sum/) | Medium | Variable sliding window | All values are positive. Grow to the right. While the sum reaches the target, record the length and shrink. |
| 17 | [Permutation in String](../05-core-patterns/04-sliding-window-fixed.md#p11-permutation-in-string-leetcode-567-medium) | [567](https://leetcode.com/problems/permutation-in-string/) | Medium | Fixed sliding window, Frequency counting | Slide a window as long as the first string over the second. Keep the letter counts and how many letters match. |
| 18 | [Longest Repeating Character Replacement](../05-core-patterns/05-sliding-window-variable.md#p6-longest-repeating-character-replacement-leetcode-424-medium) | [424](https://leetcode.com/problems/longest-repeating-character-replacement/) | Medium | Variable sliding window | A window works if its length minus its top letter count is at most k. Keep the highest count seen so far. You never need to lower it. |
| 19 ★ | [Minimum Window Substring](../05-core-patterns/05-sliding-window-variable.md#p7-minimum-window-substring-leetcode-76-hard) | [76](https://leetcode.com/problems/minimum-window-substring/) | Hard | Variable sliding window | Count how many characters are still missing. While none are missing, record the window and shrink from the left. |

## Stage 4: Subarrays: Kadane and prefix sums (20 to 22)

**Recognize it:** You need the best or the count of contiguous parts, and negative numbers can appear. A plain window fails then, because growing it does not move the sum in one direction.

**Read:** [Kadane's Algorithm](../05-core-patterns/08-kadane-and-subarray-dp.md), [Prefix Sums](../05-core-patterns/06-prefix-sums.md).

| # | Problem and solution | LeetCode | Level | Pattern | Key idea |
|---|---|---|---|---|---|
| 20 ★ | [Maximum Subarray](../05-core-patterns/08-kadane-and-subarray-dp.md#p1-maximum-subarray-leetcode-53-medium) | [53](https://leetcode.com/problems/maximum-subarray/) | Medium | Kadane | The best sum ending here is the larger of x alone and x plus the best sum ending just before. |
| 21 ★ | [Subarray Sum Equals K](../00-start-here/05-how-to-solve-any-problem.md#p2-subarray-sum-equals-k-leetcode-560-medium) | [560](https://leetcode.com/problems/subarray-sum-equals-k/) | Medium | Prefix sum with hash map | Count earlier prefix sums equal to `current - k` in a hash map. Start the map with prefix sum 0 seen once. |
| 22 | [Maximum Product Subarray](../05-core-patterns/08-kadane-and-subarray-dp.md#p4-maximum-product-subarray-leetcode-152-medium) | [152](https://leetcode.com/problems/maximum-product-subarray/) | Medium | Kadane | Keep both the largest and the smallest product ending here, because a negative value swaps them. |

## Stage 5: Binary search (23 to 28)

**Recognize it:** The input is sorted (even if it was then rotated), or the required time is O(log n). Or the question asks for the smallest value that works, and every larger value works too.

**Read:** [Binary Search Basics](../04-sorting-searching/06-binary-search-basics.md), [Binary Search on the Answer](../04-sorting-searching/07-binary-search-on-answer.md).

| # | Problem and solution | LeetCode | Level | Pattern | Key idea |
|---|---|---|---|---|---|
| 23 ★ | [Binary Search](../04-sorting-searching/06-binary-search-basics.md#p1-binary-search-leetcode-704-easy) | [704](https://leetcode.com/problems/binary-search/) | Easy | Binary search on index | Compare the middle value with the target and drop the half that cannot hold it. |
| 24 | [Find First and Last Position of Element in Sorted Array](../04-sorting-searching/06-binary-search-basics.md#p9-find-first-and-last-position-of-element-in-sorted-array-leetcode-34-medium) | [34](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/) | Medium | Binary search on index | Find the first index with a value `>= target`, and the first with a value `>= target + 1`. The last position is one before the second. Check that the target is really there. |
| 25 | [Find Minimum in Rotated Sorted Array](../04-sorting-searching/06-binary-search-basics.md#p12-find-minimum-in-rotated-sorted-array-leetcode-153-medium) | [153](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) | Medium | Binary search on index | Compare `nums[mid]` with `nums[high]` to see on which side the drop is. |
| 26 ★ | [Search in Rotated Sorted Array](../04-sorting-searching/06-binary-search-basics.md#p13-search-in-rotated-sorted-array-leetcode-33-medium) | [33](https://leetcode.com/problems/search-in-rotated-sorted-array/) | Medium | Binary search on index | One side of `mid` is always sorted. Its two ends tell you if the target is inside it. |
| 27 ★ | [Koko Eating Bananas](../04-sorting-searching/07-binary-search-on-answer.md#p1-koko-eating-bananas-leetcode-875-medium) | [875](https://leetcode.com/problems/koko-eating-bananas/) | Medium | Binary search on answer | Search for the smallest speed that works. A speed works if the total of `ceil(pile / speed)` hours is at most h. |
| 28 | [Median of Two Sorted Arrays](../04-sorting-searching/06-binary-search-basics.md#p20-median-of-two-sorted-arrays-leetcode-4-hard) | [4](https://leetcode.com/problems/median-of-two-sorted-arrays/) | Hard | Binary search on index | Binary search how many items of the shorter array belong to the left half of the merged order. |

## Stage 6: Linked lists (29 to 36)

**Recognize it:** The input is a list of nodes. For a middle, a cycle or "k-th from the end", use two pointers. For a new order with little memory, change the links. Number 32 gives you an array, but you can read it as a list: each value tells you the next index.

**Read:** [Singly Linked List](../03-linked-lists-stacks-queues/01-singly-linked-list.md), [Linked List Problems](../03-linked-lists-stacks-queues/04-linked-list-problems.md), [Fast and Slow Pointers](../05-core-patterns/03-fast-and-slow-pointers.md), [In-Place Linked List Reversal](../05-core-patterns/11-in-place-linked-list-reversal.md).

| # | Problem and solution | LeetCode | Level | Pattern | Key idea |
|---|---|---|---|---|---|
| 29 ★ | [Reverse Linked List](../05-core-patterns/11-in-place-linked-list-reversal.md#p1-reverse-linked-list-leetcode-206-easy) | [206](https://leetcode.com/problems/reverse-linked-list/) | Easy | In-place linked list reversal | Save the next node, point the current node backwards, then step forward. |
| 30 ★ | [Merge Two Sorted Lists](../03-linked-lists-stacks-queues/01-singly-linked-list.md#p4-merge-two-sorted-lists-leetcode-21-easy) | [21](https://leetcode.com/problems/merge-two-sorted-lists/) | Easy | Linked list manipulation | Use a dummy node. Attach the smaller front node each time, then attach the rest. |
| 31 ★ | [Linked List Cycle](../05-core-patterns/03-fast-and-slow-pointers.md#p2-linked-list-cycle-leetcode-141-easy) | [141](https://leetcode.com/problems/linked-list-cycle/) | Easy | Fast and slow pointers | Move one pointer by 1 and one by 2. They meet exactly when there is a cycle. |
| 32 | [Find the Duplicate Number](../05-core-patterns/03-fast-and-slow-pointers.md#p11-find-the-duplicate-number-leetcode-287-medium) | [287](https://leetcode.com/problems/find-the-duplicate-number/) | Medium | Fast and slow pointers | Read each `i -> nums[i]` as a link. The repeated number is where the cycle starts. |
| 33 | [Remove Nth Node From End of List](../03-linked-lists-stacks-queues/01-singly-linked-list.md#p9-remove-nth-node-from-end-of-list-leetcode-19-medium) | [19](https://leetcode.com/problems/remove-nth-node-from-end-of-list/) | Medium | Two pointers: same direction | From a dummy node, move `fast` n + 1 steps ahead. Then move both until `fast` is null. Now `slow` is just before the node to remove. |
| 34 | [Reorder List](../05-core-patterns/03-fast-and-slow-pointers.md#p9-reorder-list-leetcode-143-medium) | [143](https://leetcode.com/problems/reorder-list/) | Medium | Fast and slow pointers, In-place linked list reversal | Find the middle, reverse the second half, then weave the two halves. |
| 35 | [Copy List with Random Pointer](../03-linked-lists-stacks-queues/04-linked-list-problems.md#p9-copy-list-with-random-pointer-leetcode-138-medium) | [138](https://leetcode.com/problems/copy-list-with-random-pointer/) | Medium | Hash map lookup, Linked list manipulation | Map each original node to its copy, then set `next` and `random` through the map. |
| 36 | [Reverse Nodes in k-Group](../05-core-patterns/11-in-place-linked-list-reversal.md#p5-reverse-nodes-in-k-group-leetcode-25-hard) | [25](https://leetcode.com/problems/reverse-nodes-in-k-group/) | Hard | In-place linked list reversal | Check that k nodes remain, reverse that group and reconnect it. Leave a short last group as it is. |

## Stage 7: Stacks and monotonic structures (37 to 43)

**Recognize it:** The newest open item must be handled first: brackets, nesting, expressions. "Next greater" or "next smaller" points to a monotonic stack (a stack that stays in sorted order). "Maximum of every window" points to a monotonic queue.

**Read:** [Stack From Zero](../03-linked-lists-stacks-queues/05-stack-from-zero.md), [Stacks for Expressions and Parentheses](../03-linked-lists-stacks-queues/06-stack-expressions-and-parentheses.md), [Monotonic Stack](../05-core-patterns/12-monotonic-stack.md), [Monotonic Queue](../05-core-patterns/13-monotonic-queue.md).

| # | Problem and solution | LeetCode | Level | Pattern | Key idea |
|---|---|---|---|---|---|
| 37 ★ | [Valid Parentheses](../03-linked-lists-stacks-queues/05-stack-from-zero.md#p1-valid-parentheses-leetcode-20-easy) | [20](https://leetcode.com/problems/valid-parentheses/) | Easy | Stack simulation | Push each opening bracket. A closing bracket must match the top. The stack must end empty. |
| 38 | [Min Stack](../03-linked-lists-stacks-queues/05-stack-from-zero.md#p10-min-stack-leetcode-155-medium) | [155](https://leetcode.com/problems/min-stack/) | Medium | Design: data structure | With each item, also store the minimum of everything at or below it. |
| 39 | [Decode String](../03-linked-lists-stacks-queues/05-stack-from-zero.md#p14-decode-string-leetcode-394-medium) | [394](https://leetcode.com/problems/decode-string/) | Medium | Stack simulation | At `[`, save the current text and number. At `]`, repeat the inner text and join it to the saved text. |
| 40 | [Basic Calculator II](../03-linked-lists-stacks-queues/06-stack-expressions-and-parentheses.md#p13-basic-calculator-ii-leetcode-227-medium) | [227](https://leetcode.com/problems/basic-calculator-ii/) | Medium | Expression parsing | Keep a finished total and the last term. `*` and `/` change only the last term. |
| 41 ★ | [Daily Temperatures](../05-core-patterns/12-monotonic-stack.md#p3-daily-temperatures-leetcode-739-medium) | [739](https://leetcode.com/problems/daily-temperatures/) | Medium | Monotonic stack | Keep the days that still wait on a stack. A warmer day pops them, and the wait is the index difference. |
| 42 | [Largest Rectangle in Histogram](../05-core-patterns/12-monotonic-stack.md#p15-largest-rectangle-in-histogram-leetcode-84-hard) | [84](https://leetcode.com/problems/largest-rectangle-in-histogram/) | Hard | Monotonic stack | Keep bar heights increasing on a stack. When a bar is popped, you know both walls of its widest rectangle. |
| 43 | [Sliding Window Maximum](../05-core-patterns/13-monotonic-queue.md#p1-sliding-window-maximum-leetcode-239-hard) | [239](https://leetcode.com/problems/sliding-window-maximum/) | Hard | Monotonic queue, Fixed sliding window | Keep a deque of indexes with decreasing values. Drop values that are not bigger than the new one at the back, and old indexes at the front. |

## Stage 8: Intervals and greedy (44 to 49)

**Recognize it:** You get start and end pairs: sort them first. For greedy, one local choice must be safe, and you must be able to say why.

**Read:** [Merge Intervals](../05-core-patterns/09-merge-intervals.md), [Difference Arrays and Sweep Line](../05-core-patterns/07-difference-array-and-sweep-line.md), [Greedy Foundations](../06-recursion-backtracking-greedy/06-greedy-foundations.md), [Classic Greedy Algorithms](../06-recursion-backtracking-greedy/07-greedy-classics.md).

| # | Problem and solution | LeetCode | Level | Pattern | Key idea |
|---|---|---|---|---|---|
| 44 ★ | [Merge Intervals](../05-core-patterns/09-merge-intervals.md#p2-merge-intervals-leetcode-56-medium) | [56](https://leetcode.com/problems/merge-intervals/) | Medium | Merge intervals | Sort by start. Join the last block if the new start is at most its end. Otherwise open a new block. |
| 45 | [Non-overlapping Intervals](../05-core-patterns/09-merge-intervals.md#p6-non-overlapping-intervals-leetcode-435-medium) | [435](https://leetcode.com/problems/non-overlapping-intervals/) | Medium | Interval scheduling | Sort by end. Keep each interval that does not overlap the last kept one. Count the others as removed. |
| 46 | [Meeting Rooms II](../05-core-patterns/07-difference-array-and-sweep-line.md#p8-meeting-rooms-ii-leetcode-253-medium-premium) | [253](https://leetcode.com/problems/meeting-rooms-ii/) | Medium, Premium | Sweep line | Sort `+1` start events and `-1` end events, ends first at equal times. The peak running count is the answer. |
| 47 ★ | [Jump Game](../06-recursion-backtracking-greedy/06-greedy-foundations.md#p6-jump-game-leetcode-55-medium) | [55](https://leetcode.com/problems/jump-game/) | Medium | Greedy reach extension | Keep the farthest index you can reach. You fail if the scan passes it. |
| 48 | [Gas Station](../06-recursion-backtracking-greedy/06-greedy-foundations.md#p8-gas-station-leetcode-134-medium) | [134](https://leetcode.com/problems/gas-station/) | Medium | Greedy | If total gas is less than total cost, return -1. Otherwise, when the tank drops below 0 at station i, restart at i + 1. |
| 49 | [Task Scheduler](../06-recursion-backtracking-greedy/07-greedy-classics.md#p7-task-scheduler-leetcode-621-medium) | [621](https://leetcode.com/problems/task-scheduler/) | Medium | Greedy, Frequency counting | Let L be the number of tasks, n the gap, f the top frequency and m the number of letters with it. The answer is `max(L, (f - 1) * (n + 1) + m)`. |

## Stage 9: Recursion and backtracking (50 to 55)

**Recognize it:** The question asks for **all** subsets, orders or valid arrangements, or it needs you to try a choice and undo it. The limits are small.

**Read:** [Recursion From Zero](../06-recursion-backtracking-greedy/01-recursion-from-zero.md), [Backtracking: Subsets](../06-recursion-backtracking-greedy/02-backtracking-subsets.md), [Backtracking: Permutations and Combinations](../06-recursion-backtracking-greedy/03-backtracking-permutations-combinations.md), [Backtracking: Constraint Search](../06-recursion-backtracking-greedy/04-backtracking-constraint-search.md).

| # | Problem and solution | LeetCode | Level | Pattern | Key idea |
|---|---|---|---|---|---|
| 50 ★ | [Subsets](../06-recursion-backtracking-greedy/02-backtracking-subsets.md#p2-subsets-leetcode-78-medium) | [78](https://leetcode.com/problems/subsets/) | Medium | Backtracking: subsets | Record the path in every call. Then extend it with later items only. |
| 51 ★ | [Permutations](../06-recursion-backtracking-greedy/03-backtracking-permutations-combinations.md#p2-permutations-leetcode-46-medium) | [46](https://leetcode.com/problems/permutations/) | Medium | Backtracking: permutations | At each depth, pick any item that is not used yet. Undo the pick after the call. |
| 52 ★ | [Combination Sum](../06-recursion-backtracking-greedy/03-backtracking-permutations-combinations.md#p5-combination-sum-leetcode-39-medium) | [39](https://leetcode.com/problems/combination-sum/) | Medium | Backtracking: combinations | Sort. Recurse with the same index to allow reuse. Stop the loop when a value is too large. |
| 53 | [Generate Parentheses](../06-recursion-backtracking-greedy/03-backtracking-permutations-combinations.md#p8-generate-parentheses-leetcode-22-medium) | [22](https://leetcode.com/problems/generate-parentheses/) | Medium | Backtracking: constraint search | Add `(` while fewer than n are used. Add `)` only while some `(` is still open. |
| 54 | [Word Search](../06-recursion-backtracking-greedy/04-backtracking-constraint-search.md#p2-word-search-leetcode-79-medium) | [79](https://leetcode.com/problems/word-search/) | Medium | Backtracking: constraint search | Start a DFS at every cell. Mark a cell while you use it, and restore it afterwards. |
| 55 | [N-Queens](../06-recursion-backtracking-greedy/04-backtracking-constraint-search.md#p9-n-queens-leetcode-51-hard) | [51](https://leetcode.com/problems/n-queens/) | Hard | Backtracking: constraint search | Place one queen in each row. Keep flags for columns and for both diagonal directions. |

## Stage 10: Trees and binary search trees (56 to 65)

**Recognize it:** Ask what each subtree must return to its parent (DFS), or whether the answer is grouped by depth (BFS). In a binary search tree, use the order: left is smaller, right is larger.

**Read:** [Tree DFS Problems](../07-trees/03-tree-dfs-problems.md), [Tree BFS Problems](../07-trees/04-tree-bfs-problems.md), [Binary Search Trees From Zero](../07-trees/06-bst-from-zero.md), [Tree Construction and Serialization](../07-trees/05-tree-construction-and-serialization.md).

| # | Problem and solution | LeetCode | Level | Pattern | Key idea |
|---|---|---|---|---|---|
| 56 ★ | [Maximum Depth of Binary Tree](../07-trees/03-tree-dfs-problems.md#p1-maximum-depth-of-binary-tree-leetcode-104-easy) | [104](https://leetcode.com/problems/maximum-depth-of-binary-tree/) | Easy | Tree DFS | Depth is 1 plus the larger child depth. An empty tree has depth 0. |
| 57 | [Invert Binary Tree](../07-trees/03-tree-dfs-problems.md#p3-invert-binary-tree-leetcode-226-easy) | [226](https://leetcode.com/problems/invert-binary-tree/) | Easy | Tree DFS | Swap the two children of every node. |
| 58 | [Diameter of Binary Tree](../07-trees/03-tree-dfs-problems.md#p11-diameter-of-binary-tree-leetcode-543-easy) | [543](https://leetcode.com/problems/diameter-of-binary-tree/) | Easy | Tree DFS | Return the height. At each node, also try left height plus right height as the best path. |
| 59 ★ | [Binary Tree Level Order Traversal](../07-trees/04-tree-bfs-problems.md#p2-binary-tree-level-order-traversal-leetcode-102-medium) | [102](https://leetcode.com/problems/binary-tree-level-order-traversal/) | Medium | Tree BFS | Use a queue. In each round, take exactly the nodes that were in the queue when the round began. |
| 60 ★ | [Validate Binary Search Tree](../07-trees/06-bst-from-zero.md#p6-validate-binary-search-tree-leetcode-98-medium) | [98](https://leetcode.com/problems/validate-binary-search-tree/) | Medium | BST property | Pass down an open range (low, high) that each node must be inside. |
| 61 | [Kth Smallest Element in a BST](../07-trees/06-bst-from-zero.md#p7-kth-smallest-element-in-a-bst-leetcode-230-medium) | [230](https://leetcode.com/problems/kth-smallest-element-in-a-bst/) | Medium | BST property, Stack simulation | Walk in inorder (left, node, right) with your own stack, and stop at the k-th value. |
| 62 ★ | [Lowest Common Ancestor of a Binary Tree](../07-trees/03-tree-dfs-problems.md#p19-lowest-common-ancestor-of-a-binary-tree-leetcode-236-medium) | [236](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/) | Medium | Tree DFS, Lowest common ancestor | Each call reports what it found. If both sides report a target, this node is the answer. |
| 63 | [Construct Binary Tree from Preorder and Inorder Traversal](../07-trees/05-tree-construction-and-serialization.md#p3-construct-binary-tree-from-preorder-and-inorder-traversal-leetcode-105-medium) | [105](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/) | Medium | Tree construction, Divide and conquer | The first preorder value is the root. Its place in inorder splits the left and right subtrees. |
| 64 | [Binary Tree Maximum Path Sum](../07-trees/03-tree-dfs-problems.md#p26-binary-tree-maximum-path-sum-leetcode-124-hard) | [124](https://leetcode.com/problems/binary-tree-maximum-path-sum/) | Hard | Tree DFS | Return the best downward path, ignoring negative children. At each node, also try the path that uses both sides. |
| 65 | [Serialize and Deserialize Binary Tree](../07-trees/05-tree-construction-and-serialization.md#p11-serialize-and-deserialize-binary-tree-leetcode-297-hard) | [297](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/) | Hard | Tree construction, Design: data structure | Write the tree in preorder with a marker for each empty child. Read it back with the same recursion. |

## Stage 11: Selection, heaps and tries (66 to 71)

**Recognize it:** "K-th largest", "k most frequent" or "the smallest of a changing set" points to selection or a heap. To merge many sorted lists, keep the front item of each list in a heap. For the median of a growing stream, use two heaps. Many words that share prefixes point to a trie (a tree with one letter on each edge).

**Read:** [Quick Sort and Quickselect](../04-sorting-searching/03-quick-sort-and-quickselect.md), [Heaps and Priority Queues From Zero](../07-trees/11-heap-from-zero.md), [Top K With Heaps](../05-core-patterns/14-top-k-and-heaps.md), [Two Heaps](../05-core-patterns/15-two-heaps.md), [K-Way Merge](../05-core-patterns/16-k-way-merge.md), [Trie](../07-trees/13-trie.md).

| # | Problem and solution | LeetCode | Level | Pattern | Key idea |
|---|---|---|---|---|---|
| 66 ★ | [Kth Largest Element in an Array](../04-sorting-searching/03-quick-sort-and-quickselect.md#p4-kth-largest-element-in-an-array-leetcode-215-medium) | [215](https://leetcode.com/problems/kth-largest-element-in-an-array/) | Medium | Quickselect | Quickselect index `n - k` with a random pivot and three groups. O(n) expected, O(n^2) worst case. |
| 67 ★ | [Top K Frequent Elements](../05-core-patterns/14-top-k-and-heaps.md#p4-top-k-frequent-elements-leetcode-347-medium) | [347](https://leetcode.com/problems/top-k-frequent-elements/) | Medium | Top K with heap, Counting or bucket sort | Count the values. Then put them in buckets by count, or keep a min-heap of size k. |
| 68 ★ | [Merge k Sorted Lists](../05-core-patterns/16-k-way-merge.md#p1-merge-k-sorted-lists-leetcode-23-hard) | [23](https://leetcode.com/problems/merge-k-sorted-lists/) | Hard | K-way merge | Keep the k front nodes in a min-heap. Take the smallest, then push the node behind it. |
| 69 | [Find Median from Data Stream](../05-core-patterns/15-two-heaps.md#p1-find-median-from-data-stream-leetcode-295-hard) | [295](https://leetcode.com/problems/find-median-from-data-stream/) | Hard | Two heaps | A max-heap holds the smaller half and a min-heap the larger half. Their sizes differ by at most 1. |
| 70 ★ | [Implement Trie (Prefix Tree)](../07-trees/13-trie.md#p1-implement-trie-prefix-tree-leetcode-208-medium) | [208](https://leetcode.com/problems/implement-trie-prefix-tree/) | Medium | Trie, Data structure implementation | Each node is a prefix. A flag marks where a whole word ends. |
| 71 | [Word Search II](../07-trees/13-trie.md#p9-word-search-ii-leetcode-212-hard) | [212](https://leetcode.com/problems/word-search-ii/) | Hard | Trie, Backtracking: constraint search | Put all words in one trie. Walk the grid and the trie together, and cut branches with no words left. |

## Stage 12: Graphs (72 to 82)

**Recognize it:** You see a grid, a network or "A depends on B". Count or copy connected parts: DFS or BFS. Fewest steps with equal costs: BFS. Cheapest path with different non-negative costs: Dijkstra. The same with a limit on the number of edges: Bellman-Ford rounds. Prerequisites: topological sort. Split into two sides with no edge inside a side: bipartite check. Groups that merge: Union-Find. Connect everything at the lowest total cost: minimum spanning tree.

**Read:** [BFS and DFS](../08-graphs/02-bfs-and-dfs.md), [Grid Graphs](../08-graphs/03-grid-graphs.md), [BFS Shortest Path Patterns](../08-graphs/04-bfs-shortest-path-patterns.md), [Cycle Detection and Bipartite Graphs](../08-graphs/05-cycle-detection-and-bipartite.md), [Topological Sort](../08-graphs/06-topological-sort.md), [Union-Find](../08-graphs/07-union-find.md), [Dijkstra's Algorithm](../08-graphs/08-dijkstra.md), [Bellman-Ford and SPFA](../08-graphs/09-bellman-ford-and-spfa.md), [Minimum Spanning Trees](../08-graphs/11-minimum-spanning-tree.md).

| # | Problem and solution | LeetCode | Level | Pattern | Key idea |
|---|---|---|---|---|---|
| 72 ★ | [Number of Islands](../08-graphs/03-grid-graphs.md#p3-number-of-islands-leetcode-200-medium) | [200](https://leetcode.com/problems/number-of-islands/) | Medium | Grid DFS or BFS | Each unvisited land cell starts a new island. Visit the whole island so it is not counted again. |
| 73 ★ | [Rotting Oranges](../08-graphs/04-bfs-shortest-path-patterns.md#p2-rotting-oranges-leetcode-994-medium) | [994](https://leetcode.com/problems/rotting-oranges/) | Medium | Multi-source BFS | Start one BFS from all rotten oranges at once. One level is one minute. If a fresh orange remains, return -1. |
| 74 | [Clone Graph](../08-graphs/02-bfs-and-dfs.md#p5-clone-graph-leetcode-133-medium) | [133](https://leetcode.com/problems/clone-graph/) | Medium | Graph DFS, Hash map lookup | Map each original node to its copy. Add the copy to the map before you visit the neighbors. |
| 75 | [Is Graph Bipartite](../08-graphs/05-cycle-detection-and-bipartite.md#p4-is-graph-bipartite-leetcode-785-medium) | [785](https://leetcode.com/problems/is-graph-bipartite/) | Medium | Bipartite check | Give neighbors opposite colors, starting again in every uncolored part. A clash means no. |
| 76 ★ | [Course Schedule](../08-graphs/06-topological-sort.md#p1-course-schedule-leetcode-207-medium) | [207](https://leetcode.com/problems/course-schedule/) | Medium | Topological sort | Keep taking a course with no unmet prerequisite. You can finish exactly when all courses come out. |
| 77 | [Course Schedule II](../08-graphs/06-topological-sort.md#p2-course-schedule-ii-leetcode-210-medium) | [210](https://leetcode.com/problems/course-schedule-ii/) | Medium | Topological sort | Same graph, but return the order. Return an empty list if there is a cycle. |
| 78 | [Redundant Connection](../08-graphs/05-cycle-detection-and-bipartite.md#p3-redundant-connection-leetcode-684-medium) | [684](https://leetcode.com/problems/redundant-connection/) | Medium | Union-Find | Join the ends of each edge in order. The edge whose ends are already joined is the extra one. |
| 79 | [Word Ladder](../08-graphs/04-bfs-shortest-path-patterns.md#p10-word-ladder-leetcode-127-hard) | [127](https://leetcode.com/problems/word-ladder/) | Hard | Bidirectional BFS | BFS over words that differ in one letter. Search from both ends and grow the smaller side. |
| 80 ★ | [Network Delay Time](../08-graphs/08-dijkstra.md#p1-network-delay-time-leetcode-743-medium) | [743](https://leetcode.com/problems/network-delay-time/) | Medium | Dijkstra | Run Dijkstra. The answer is the largest distance, or -1 if a node is never reached. |
| 81 | [Cheapest Flights Within K Stops](../08-graphs/09-bellman-ford-and-spfa.md#p2-cheapest-flights-within-k-stops-leetcode-787-medium) | [787](https://leetcode.com/problems/cheapest-flights-within-k-stops/) | Medium | Bellman-Ford | Run k + 1 rounds of Bellman-Ford. Each round reads only the distances of the round before. |
| 82 | [Min Cost to Connect All Points](../08-graphs/11-minimum-spanning-tree.md#p4-min-cost-to-connect-all-points-leetcode-1584-medium) | [1584](https://leetcode.com/problems/min-cost-to-connect-all-points/) | Medium | Minimum spanning tree | Prim: add the outside point that is cheapest to connect, then update the cost of the others. |

## Stage 13: Dynamic programming (83 to 95)

**Recognize it:** The question asks for a number of ways, a best value or yes or no. You make a series of choices, and the same smaller question comes back many times. Say what `dp[i]` means before you write code.

**Read:** [Dynamic Programming From Zero](../09-dynamic-programming/01-dp-from-zero.md), [1D Dynamic Programming](../09-dynamic-programming/02-one-dimensional-dp.md), [Grid DP](../09-dynamic-programming/03-grid-dp.md), [0/1 Knapsack](../09-dynamic-programming/04-zero-one-knapsack.md), [Unbounded Knapsack](../09-dynamic-programming/05-unbounded-knapsack.md), [Longest Increasing Subsequence](../09-dynamic-programming/06-longest-increasing-subsequence.md), [LCS and Edit Distance](../09-dynamic-programming/07-lcs-and-edit-distance.md), [Interval DP](../09-dynamic-programming/09-interval-dp.md), [State Machine DP](../09-dynamic-programming/10-state-machine-dp.md), [Palindromes and Manacher's Algorithm](../10-string-algorithms/01-palindromes-and-manacher.md), [DP State Design Tricks](../09-dynamic-programming/16-dp-state-design-tricks.md).

| # | Problem and solution | LeetCode | Level | Pattern | Key idea |
|---|---|---|---|---|---|
| 83 ★ | [Climbing Stairs](../09-dynamic-programming/02-one-dimensional-dp.md#p1-climbing-stairs-leetcode-70-easy) | [70](https://leetcode.com/problems/climbing-stairs/) | Easy | 1D DP | The last move is 1 or 2 steps, so `dp[i] = dp[i-1] + dp[i-2]`. |
| 84 ★ | [House Robber](../09-dynamic-programming/02-one-dimensional-dp.md#p4-house-robber-leetcode-198-medium) | [198](https://leetcode.com/problems/house-robber/) | Medium | 1D DP | For each house, keep the better of "skip it" and "rob it plus the best from two houses back". |
| 85 | [Word Break](../09-dynamic-programming/02-one-dimensional-dp.md#p10-word-break-leetcode-139-medium) | [139](https://leetcode.com/problems/word-break/) | Medium | 1D DP | `dp[i]` says if the first i letters can be split. It is true if some `dp[j]` is true and letters j to i - 1 form a word. |
| 86 | [Unique Paths](../09-dynamic-programming/03-grid-dp.md#p1-unique-paths-leetcode-62-medium) | [62](https://leetcode.com/problems/unique-paths/) | Medium | Grid DP | Paths into a cell are the paths from above plus the paths from the left. |
| 87 ★ | [Coin Change](../09-dynamic-programming/05-unbounded-knapsack.md#p3-coin-change-leetcode-322-medium) | [322](https://leetcode.com/problems/coin-change/) | Medium | Unbounded knapsack | `dp[a]` is 1 plus the smallest `dp[a - coin]`. Unreachable amounts stay at "infinity". |
| 88 | [Coin Change II](../09-dynamic-programming/05-unbounded-knapsack.md#p4-coin-change-ii-leetcode-518-medium) | [518](https://leetcode.com/problems/coin-change-ii/) | Medium | Unbounded knapsack | Loop over coins outside and amounts upward inside. Then each combination is counted once. |
| 89 | [Partition Equal Subset Sum](../09-dynamic-programming/04-zero-one-knapsack.md#p4-partition-equal-subset-sum-leetcode-416-medium) | [416](https://leetcode.com/problems/partition-equal-subset-sum/) | Medium | 0/1 knapsack | Ask for a subset with sum total / 2. An odd total means no. Loop the sums downward, so each number is used once. |
| 90 ★ | [Longest Increasing Subsequence](../09-dynamic-programming/06-longest-increasing-subsequence.md#p1-longest-increasing-subsequence-leetcode-300-medium) | [300](https://leetcode.com/problems/longest-increasing-subsequence/) | Medium | LIS DP | For each length, keep the smallest last value of an increasing chain. Binary search that array. |
| 91 ★ | [Longest Common Subsequence](../09-dynamic-programming/07-lcs-and-edit-distance.md#p1-longest-common-subsequence-leetcode-1143-medium) | [1143](https://leetcode.com/problems/longest-common-subsequence/) | Medium | LCS DP | If the last characters match, add 1 to the diagonal. Otherwise drop one of the two and keep the better result. |
| 92 | [Edit Distance](../09-dynamic-programming/07-lcs-and-edit-distance.md#p7-edit-distance-leetcode-72-medium) | [72](https://leetcode.com/problems/edit-distance/) | Medium | LCS DP | Matching last characters are free. Otherwise add 1 to the best of insert, delete and replace. |
| 93 | [Longest Palindromic Substring](../10-string-algorithms/01-palindromes-and-manacher.md#p3-longest-palindromic-substring-leetcode-5-medium) | [5](https://leetcode.com/problems/longest-palindromic-substring/) | Medium | Expand around center | No table is needed: grow a palindrome around each of the `2n - 1` centers. |
| 94 | [Best Time to Buy and Sell Stock with Cooldown](../09-dynamic-programming/10-state-machine-dp.md#p2-best-time-to-buy-and-sell-stock-with-cooldown-leetcode-309-medium) | [309](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/) | Medium | State machine DP | Track three states for each day: holding a share, sold today, free to buy. |
| 95 | [Burst Balloons](../09-dynamic-programming/09-interval-dp.md#p7-burst-balloons-leetcode-312-hard) | [312](https://leetcode.com/problems/burst-balloons/) | Hard | Interval DP | In an interval, choose the balloon that bursts **last**. Then the two sides are independent. |

## Stage 14: Bits, design and range queries (96 to 100)

**Recognize it:** "Every value appears twice except one" points to XOR. "Each operation in O(1)" often means that you combine two structures. "The latest value at or before time t" points to binary search in a time-ordered list. Updates mixed with range sums point to a segment tree or a Fenwick tree.

**Read:** [Bit Manipulation](../05-core-patterns/17-bit-manipulation.md), [LRU and LFU Cache](../13-design-problems/01-lru-and-lfu-cache.md), [Hashing and Randomized Design](../13-design-problems/04-hashing-and-randomized-design.md), [Segment Tree](../12-advanced-data-structures/01-segment-tree.md), [Fenwick Tree](../12-advanced-data-structures/03-fenwick-tree.md).

| # | Problem and solution | LeetCode | Level | Pattern | Key idea |
|---|---|---|---|---|---|
| 96 | [Single Number](../05-core-patterns/17-bit-manipulation.md#p1-single-number-leetcode-136-easy) | [136](https://leetcode.com/problems/single-number/) | Easy | Bit manipulation | XOR all values. Equal pairs cancel to 0. |
| 97 ★ | [LRU Cache](../13-design-problems/01-lru-and-lfu-cache.md#p1-lru-cache-leetcode-146-medium) | [146](https://leetcode.com/problems/lru-cache/) | Medium | Design: hash map plus linked list | A hash map finds the node. A doubly linked list keeps the order of use. |
| 98 | [Insert Delete GetRandom O(1)](../13-design-problems/04-hashing-and-randomized-design.md#p7-insert-delete-getrandom-o1-leetcode-380-medium) | [380](https://leetcode.com/problems/insert-delete-getrandom-o1/) | Medium | Design: data structure, Randomized algorithm, Hash map lookup | Keep a vector of values and a map from value to index. To remove, move the last value into the hole. |
| 99 | [Time Based Key-Value Store](../13-design-problems/04-hashing-and-randomized-design.md#p6-time-based-key-value-store-leetcode-981-medium) | [981](https://leetcode.com/problems/time-based-key-value-store/) | Medium | Design: data structure, Binary search on index | Keep a time-ordered list for each key. Binary search the last time that is not after the query. |
| 100 | [Range Sum Query - Mutable](../12-advanced-data-structures/01-segment-tree.md#p1-range-sum-query---mutable-leetcode-307-medium) | [307](https://leetcode.com/problems/range-sum-query-mutable/) | Medium | Segment tree | A segment tree gives O(log n) for both an update and a range sum. |

## Pairs to compare when you finish

These problems look alike but need different tools. Say the difference out loud. The numbers here are from the # column of this list, not LeetCode numbers.

| Problems | What changes the tool |
|---|---|
| 1 Two Sum and 10 Two Sum II | Unsorted input where you return the original indexes: hash map. Already sorted input: two pointers with O(1) extra space. |
| 16 Minimum Size Subarray Sum and 21 Subarray Sum Equals K | All values positive: sliding window. Negative values allowed and an exact sum: prefix sums with a hash map. |
| 44, 45 and 46 (intervals) | Join overlaps: sort by start. Keep the most intervals without overlap: sort by end. Find the most overlaps at one moment: sweep line. |
| 87 Coin Change and 88 Coin Change II | Fewest coins: take a minimum. Number of combinations: add, with the coin loop outside. |
| 54 Word Search and 71 Word Search II | One word: backtracking on the grid. Many words: backtracking with a trie. |
| 76 Course Schedule and 78 Redundant Connection | A cycle in a directed graph: topological sort. A cycle in an undirected graph that is built edge by edge: Union-Find. |
| 80, 81 and 82 (weighted graphs) | Cheapest paths from one node with no negative weights: Dijkstra. A limit on the number of edges: Bellman-Ford rounds. Connect all points as cheaply as possible: minimum spanning tree. |
| 90 Longest Increasing Subsequence and 91 Longest Common Subsequence | One sequence with an order rule: LIS. Two sequences matched against each other: LCS. |

For more pairs like these, read [Lookalike Patterns](../01-pattern-recognition/07-lookalike-patterns.md).

## After the 100

- Take the problems you marked "needed help" or "failed", and solve them in random order. In the interview, nobody tells you the stage.
- Time yourself with the [Mock Interview Sets](04-mock-interview-sets.md).
- Check any other problem in the [index by LeetCode number](../index/by-leetcode-number.md), or practice one pattern from the [index by pattern](../index/by-pattern.md).
