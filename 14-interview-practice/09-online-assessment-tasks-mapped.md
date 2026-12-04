# Online Assessment Tasks Mapped

> **Level:** Intermediate · **Priority:** T1 · **Time:** 30 min to read · **Read first:** [Online Assessment Playbook](03-online-assessment-playbook.md) · **Next:** [Main page](../README.md)

This page maps three groups of tasks to this guide: the warm-up tasks used as filters, the Codility lessons, and the HackerRank Interview Preparation Kit. For each task you get one hint and the place that teaches the technique or a close relative.

**About these lists.** The Codility and HackerRank lists were written from memory and were not checked against the live sites. Both sites change their names, lessons, tasks and limits over time. Before you code, read the statement and the limits on the site. If they differ from the short description here, trust the site. The warm-up list is a collection of common entry tasks. It is not a record of any company's test.

## How to use this page

1. **Cover the Hint column.** Read the task on the site and try it for 20 to 30 minutes.
2. **Name the technique first.** In sections 2 and 3, each group starts with a **Signal** line: the words or shapes that point to its tools.
3. **Then compare.** Read the hint, open the link, and write the code again without looking.
4. **Check [the traps](#4-traps-that-repeat)** before you submit.

**Short of time?** Do the warm-ups first, then the 24 tasks marked ★.

**About the links.** "LeetCode N" means a related solved problem. Its input or output may differ from the task here, so read both statements before you reuse its code.

| Section | What is in it |
|---|---|
| [1](#1-warm-up-filter-tasks) | Warm-up filter tasks |
| [2](#2-codility-lessons) | Codility lessons 1 to 17 |
| [3](#3-hackerrank-interview-preparation-kit) | HackerRank Interview Preparation Kit |
| [4](#4-traps-that-repeat) | Traps that repeat |

## 1. Warm-up filter tasks

**Signal:** the task says exactly what to compute or print, and a simple method is fast enough. What counts is clean code and correct edge cases. Start with [Logic Building Warm-Ups](../00-start-here/06-logic-building-warm-ups.md).

### Numbers and patterns

| Task | Hint | Read |
|---|---|---|
| Print a triangle or pyramid of stars | For each row, find a formula for the spaces and one for the stars | [Pyramid](../00-start-here/06-logic-building-warm-ups.md#pyramid) |
| Print a diamond | A pyramid, then the same rows in reverse without the widest row | [Diamond](../00-start-here/06-logic-building-warm-ups.md#diamond) |
| Floyd triangle | One counter that never resets between rows | [Floyd triangle](../00-start-here/06-logic-building-warm-ups.md#floyd-triangle) |
| FizzBuzz | Test "divisible by 15" before 3 and before 5 | [LeetCode 412](../11-math-geometry-games/01-number-basics.md#p1-fizz-buzz-leetcode-412-easy) |
| Count or add the digits | `n % 10` reads the last digit, `n / 10` removes it. 0 has one digit | [Count the digits](../00-start-here/06-logic-building-warm-ups.md#count-the-digits) |
| Reverse a number, palindrome number | `r = r * 10 + n % 10`. The result may not fit in `int` | [Reverse and palindrome](../00-start-here/06-logic-building-warm-ups.md#reverse-a-number-and-check-for-a-palindrome) |
| Armstrong number | Add each digit raised to the number of digits | [Armstrong numbers](../00-start-here/06-logic-building-warm-ups.md#armstrong-numbers) |
| List all factors (divisors) | Loop while `d <= n / d` and take both `d` and `n / d`, once if they are equal | [All divisors](../00-start-here/06-logic-building-warm-ups.md#all-divisors-in-osqrt-n) |
| Perfect number | Add the divisors smaller than n and compare the sum with n. 1 is not perfect | [Perfect numbers](../00-start-here/06-logic-building-warm-ups.md#perfect-numbers) |
| Prime check | 0 and 1 are not prime. Test divisors up to the square root | [Prime check](../00-start-here/06-logic-building-warm-ups.md#prime-check) |
| All primes up to n | Sieve: cross out the multiples of each prime | [Primes up to n](../00-start-here/06-logic-building-warm-ups.md#all-primes-up-to-n) |
| Factorial | A running product that starts at 1. `long long` holds up to 20! | [Factorial](../00-start-here/06-logic-building-warm-ups.md#factorial) |
| Fibonacci | Keep only the last two terms | [Fibonacci](../00-start-here/06-logic-building-warm-ups.md#fibonacci) |
| Sum of a series | Build each term from the one before. Use `1.0 / k`, not `1 / k`, for fractions | [Sum of a series](../00-start-here/06-logic-building-warm-ups.md#sum-of-a-series) |
| GCD and LCM | Euclid for the GCD. LCM of positive numbers is `a / gcd * b` | [GCD and LCM](../11-math-geometry-games/01-number-basics.md#4-gcd-and-lcm) |
| Decimal to binary | Collect `n % 2` while halving `n`, then reverse. Handle 0 | [Base conversion](../11-math-geometry-games/01-number-basics.md#p8-base-conversion-classic-easy) |
| Swap without a third variable | Three XOR steps. They give 0 if both names refer to the same variable | [XOR swap](../05-core-patterns/17-bit-manipulation.md#swap-without-a-temporary) |
| Leap year | Divisible by 4 and not by 100, or divisible by 400 | [Date arithmetic](../02-arrays-strings-hashing/07-string-parsing-and-log-processing.md#4-date-arithmetic) |

### Arrays, strings, matrices and basic structures

| Task | Hint | Read |
|---|---|---|
| Largest, smallest, sum, count of even and odd | One pass. Start largest and smallest from the first value, not from 0 | [One pass](../00-start-here/06-logic-building-warm-ups.md#max-min-sum-even-and-odd-in-one-pass) |
| Largest and second largest | Ask whether a repeated maximum counts as second | [Second largest](../00-start-here/06-logic-building-warm-ups.md#second-largest) |
| Reverse an array or string | Swap from both ends and stop in the middle | [Reverse an array](../00-start-here/06-logic-building-warm-ups.md#reverse-an-array) |
| Rotate an array right by k | Take `k % n`, then use three reversals | [LeetCode 189](../02-arrays-strings-hashing/01-arrays-from-zero.md#p7-rotate-array-leetcode-189-medium) |
| Move zeros to the end | A write index for the next non-zero value | [LeetCode 283](../05-core-patterns/02-two-pointers-same-direction.md#p2-move-zeroes-leetcode-283-easy) |
| Remove duplicates from a sorted array | Write a value only when it differs from the last one written | [LeetCode 26](../05-core-patterns/02-two-pointers-same-direction.md#p3-remove-duplicates-from-sorted-array-leetcode-26-easy) |
| Find the missing number | Compare the expected sum with the real sum, or use XOR | [LeetCode 268](../05-core-patterns/10-cyclic-sort.md#p1-missing-number-leetcode-268-easy) |
| Find whether a value repeats | Put each value in a set. Stop at the first one that is already there | [LeetCode 217](../02-arrays-strings-hashing/04-hashing-patterns.md#p1-contains-duplicate-leetcode-217-easy) |
| Merge two sorted arrays | Take the smaller front value each time. To merge in place, fill from the back | [LeetCode 88](../02-arrays-strings-hashing/01-arrays-from-zero.md#p4-merge-sorted-array-leetcode-88-easy) |
| Two numbers that add to a target | Look up `target - x` in a hash map of earlier values | [LeetCode 1](../00-start-here/05-how-to-solve-any-problem.md#p1-two-sum-leetcode-1-easy) |
| Bubble sort | Stop early when one full pass makes no swap | [Bubble sort](../04-sorting-searching/01-elementary-sorts.md#3-bubble-sort) |
| Selection sort, insertion sort | Selection picks the smallest remaining value. Insertion grows a sorted left part | [Selection and insertion sort](../04-sorting-searching/01-elementary-sorts.md#4-selection-sort) |
| Binary search | The data must be sorted. Check that every pass shrinks the range | [LeetCode 704](../04-sorting-searching/06-binary-search-basics.md#p1-binary-search-leetcode-704-easy) |
| Count vowels or words | One pass. A word starts at a non-space after a space or at index 0 | [String tasks](../00-start-here/06-logic-building-warm-ups.md#5-string-tasks) |
| Count how often each character occurs | An array of counters indexed by the character. Ask about case and spaces | [Character frequency](../00-start-here/06-logic-building-warm-ups.md#character-frequency) |
| Reverse the words of a sentence | Ask first: reverse the order of the words, or the letters inside each word | [Reverse the words](../00-start-here/06-logic-building-warm-ups.md#reverse-the-words) |
| Palindrome string | Two indexes move inward. Ask about case and symbols | [LeetCode 125](../05-core-patterns/01-two-pointers-opposite-ends.md#p1-valid-palindrome-leetcode-125-easy) |
| Anagram check | Count letters up for one string and down for the other | [LeetCode 242](../02-arrays-strings-hashing/02-strings-from-zero.md#p2-valid-anagram-leetcode-242-easy) |
| First non-repeating character | Count everything, then scan again | [LeetCode 387](../02-arrays-strings-hashing/02-strings-from-zero.md#p3-first-unique-character-in-a-string-leetcode-387-easy) |
| Sum of each row and column | Reset the total before each new row or column | [Row sums](../00-start-here/06-logic-building-warm-ups.md#sum-of-each-row-and-column) |
| Transpose a matrix | `t[c][r] = m[r][c]`. The two sizes swap | [Transpose](../00-start-here/06-logic-building-warm-ups.md#transpose) |
| Multiply two matrices | Cell (i, j) is row i of A times column j of B | [Matrix multiplication](../11-math-geometry-games/05-matrix-exponentiation.md#2-matrix-multiplication-from-zero) |
| Reverse a linked list | Save `next`, turn the link back, move on | [LeetCode 206](../05-core-patterns/11-in-place-linked-list-reversal.md#p1-reverse-linked-list-leetcode-206-easy) |
| Middle of a linked list | Move one pointer 1 step and another 2 steps. Ask which of two middles to return | [LeetCode 876](../05-core-patterns/03-fast-and-slow-pointers.md#p1-middle-of-the-linked-list-leetcode-876-easy) |
| Balanced brackets | Push openers. Each closer must match the top. End with an empty stack | [LeetCode 20](../03-linked-lists-stacks-queues/05-stack-from-zero.md#p1-valid-parentheses-leetcode-20-easy) |

## 2. Codility lessons

In many Codility tasks the obvious double loop gives correct answers but is too slow for large inputs. So read the limits and aim for the cost they allow, often O(N) or O(N log N). `N` is the input size, except in the number tasks, where it is the given number.

### Lesson 1: Iterations

**Signal:** a question about the bits or digits of one number.

| Task | You must | Hint | Read |
|---|---|---|---|
| BinaryGap | Find the longest run of zeros with a 1 on both sides, in binary | Count zeros bit by bit, only after the first 1. Save the count when a 1 closes the run | [One bit at a time](../05-core-patterns/17-bit-manipulation.md#3-one-bit-at-a-time) |

### Lesson 2: Arrays

**Signal:** values move to new positions, or all values except one come in pairs.

| Task | You must | Hint | Read |
|---|---|---|---|
| CyclicRotation | Rotate an array to the right K times | The value at `i` goes to `(i + K) % N`. Handle `N = 0` first | [LeetCode 189](../02-arrays-strings-hashing/01-arrays-from-zero.md#p7-rotate-array-leetcode-189-medium) |
| OddOccurrencesInArray | Find the value with no partner | XOR of all values. Pairs cancel | [LeetCode 136](../05-core-patterns/17-bit-manipulation.md#p1-single-number-leetcode-136-easy) |

### Lesson 3: Time Complexity

**Signal:** a loop is easy to write but may be too slow. Use a formula or a running total.

| Task | You must | Hint | Read |
|---|---|---|---|
| FrogJmp | Count jumps of length D to get from X to at least Y | Divide the distance by D and round up. A distance of 0 needs 0 jumps | [Rounding up](../11-math-geometry-games/01-number-basics.md#6-arithmetic-series-tricks) |
| PermMissingElem | N different values from 1 to N + 1: find the missing one | Sum in `long long`, or XOR | [LeetCode 268](../05-core-patterns/10-cyclic-sort.md#p1-missing-number-leetcode-268-easy) |
| TapeEquilibrium | Cut into two non-empty parts with the closest sums | Keep the left sum. The right sum is total minus left | [LeetCode 724](../05-core-patterns/06-prefix-sums.md#p3-find-pivot-index-leetcode-724-easy) |

### Lesson 4: Counting Elements

**Signal:** only values in a small range matter, such as 1 to N. Use them as array indexes.

| Task | You must | Hint | Read |
|---|---|---|---|
| FrogRiverOne | Find the first time when all positions 1 to X have a leaf | Mark each new position and count them. Stop when the count is X | [Hashing basics](../02-arrays-strings-hashing/04-hashing-patterns.md#2-the-four-core-uses) |
| PermCheck | Is the array a permutation of 1 to N? | Reject a value above N or a value seen before | [Index as hash](../05-core-patterns/10-cyclic-sort.md#3-index-as-hash-negative-marking) |
| MaxCounters ★ | Apply "add 1 to one counter" and "set all counters to the maximum" | Do "set all" lazily: store a `floor`. Lift a counter to it before adding, and lift all at the end | [Lazy updates](../13-design-problems/02-stack-and-queue-design.md#3-lazy-updates) |
| MissingInteger ★ | Find the smallest positive integer that is absent | The answer is at most N + 1. Mark the values 1 to N that appear | [LeetCode 41](../05-core-patterns/10-cyclic-sort.md#p7-first-missing-positive-leetcode-41-hard) |

### Lesson 5: Prefix Sums

**Signal:** totals over ranges or prefixes, or "count pairs where one comes before the other".

| Task | You must | Hint | Read |
|---|---|---|---|
| PassingCars | Count pairs with a 0 before a 1. Return -1 above 1,000,000,000 | At each 1, add the number of zeros seen so far | [Counting pairs](../02-arrays-strings-hashing/04-hashing-patterns.md#5-counting-pairs-in-one-pass) |
| CountDiv | Count multiples of K in [A, B], with `A >= 0` | `B / K - A / K`, plus 1 if A itself is divisible | [Counting multiples](../11-math-geometry-games/04-combinatorics.md#p3-inclusion-exclusion-count-numbers-divisible-by-a-or-b-classic-easy) |
| GenomicRangeQuery ★ | For each range of a DNA string, find the smallest letter value (A, C, G, T are 1 to 4) | One prefix count for each letter. Test A, then C, then G | [LeetCode 2559](../05-core-patterns/06-prefix-sums.md#p4-count-vowel-strings-in-ranges-leetcode-2559-medium) |
| MinAvgTwoSlice | Find the start of the slice (length 2 or more) with the smallest average | Only lengths 2 and 3 need checking | [Min Avg Two Slice](../05-core-patterns/06-prefix-sums.md#p13-min-avg-two-slice-classic-medium) |

A **slice** is Codility's word for a contiguous part of an array.

### Lesson 6: Sorting

**Signal:** the answer becomes easy to see once the values are in order.

| Task | You must | Hint | Read |
|---|---|---|---|
| Distinct | Count the different values | Sort and count the changes, or use a set | [Sort, then scan](../04-sorting-searching/05-custom-sorting.md#6-sort-then-scan) |
| MaxProductOfThree | Find the largest product of three elements | After sorting: the three largest, or the two smallest times the largest | [Sort, then scan](../04-sorting-searching/05-custom-sorting.md#6-sort-then-scan) |
| Triangle | Do any three elements form a triangle? | Sort. Check only neighbors `a, b, c`: is `(long long)a + b > c`? | [LeetCode 611](../05-core-patterns/01-two-pointers-opposite-ends.md#p7-valid-triangle-number-leetcode-611-medium) |
| NumberOfDiscIntersections ★ | Count pairs of discs that touch or overlap. Return -1 above 10,000,000 | Disc `i` with radius `r` is the interval `[i - r, i + r]`, in `long long`. Sweep the sorted ends | [Disc Intersections](../05-core-patterns/07-difference-array-and-sweep-line.md#p10-number-of-disc-intersections-classic-medium) |

### Lesson 7: Stacks and Queues

**Signal:** nesting, or each new item removes some of the most recent items.

| Task | You must | Hint | Read |
|---|---|---|---|
| Brackets | Is a string of `()[]{}` properly nested? | A stack of open brackets. The empty string is valid | [LeetCode 20](../03-linked-lists-stacks-queues/05-stack-from-zero.md#p1-valid-parentheses-leetcode-20-easy) |
| Fish ★ | Fish swim both ways, and the bigger one eats the other when they meet. Count survivors | Stack the downstream fish. An upstream fish removes smaller ones from the top until it dies or the stack is empty | [LeetCode 735](../03-linked-lists-stacks-queues/05-stack-from-zero.md#p13-asteroid-collision-leetcode-735-medium) |
| Nesting | The same check with only `(` and `)` | A counter is enough: never below 0, and 0 at the end | [LeetCode 20](../03-linked-lists-stacks-queues/05-stack-from-zero.md#p1-valid-parentheses-leetcode-20-easy) |
| StoneWall ★ | Build a wall of given heights with the fewest rectangular blocks | Keep rising heights on a stack. Pop taller ones. If the top is not the current height, or the stack is empty, count a block and push | [Monotonic stack](../05-core-patterns/12-monotonic-stack.md#2-next-greater-element-step-by-step) |

### Lesson 8: Leader

**Signal:** "occurs in more than half of the elements".

| Task | You must | Hint | Read |
|---|---|---|---|
| Dominator | Return any index of the majority value, or -1 | Boyer-Moore voting, then count the candidate to verify it | [Boyer-Moore voting](../02-arrays-strings-hashing/01-arrays-from-zero.md#9-boyer-moore-voting) |
| EquiLeader ★ | Count cuts where both sides have the same majority value | It must be the majority of the whole array. Count its copies on the left at each cut | [LeetCode 169](../02-arrays-strings-hashing/01-arrays-from-zero.md#p6-majority-element-leetcode-169-easy) |

### Lesson 9: Maximum Slice Problem

**Signal:** "largest sum of a contiguous part", or the best difference with the smaller value first.

| Task | You must | Hint | Read |
|---|---|---|---|
| MaxProfit | At most one buy, then one sell. Return 0 if no profit exists | Keep the lowest price so far | [LeetCode 121](../02-arrays-strings-hashing/01-arrays-from-zero.md#p5-best-time-to-buy-and-sell-stock-leetcode-121-easy) |
| MaxSliceSum | Largest sum of a non-empty slice | Kadane. All values may be negative | [LeetCode 53](../05-core-patterns/08-kadane-and-subarray-dp.md#p1-maximum-subarray-leetcode-53-medium) |
| MaxDoubleSliceSum ★ | Choose `X < Y < Z`. Maximize the sum strictly between X and Z, without `A[Y]` | For each Y add the best sum ending at `Y - 1` and the best starting at `Y + 1`. Each may be empty (0). Neither uses the first or last element | [Fix the middle](../05-core-patterns/22-left-and-right-scans.md#32-fix-the-middle) |

### Lesson 10: Prime and Composite Numbers

**Signal:** divisors of one number, ways to split N into equal parts, or peaks (this lesson also holds two peak tasks).

| Task | You must | Hint | Read |
|---|---|---|---|
| CountFactors | Count the divisors of N | Loop while `d <= N / d`. Count a square root once | [All divisors](../00-start-here/06-logic-building-warm-ups.md#all-divisors-in-osqrt-n) |
| MinPerimeterRectangle | Smallest perimeter of a rectangle with area N and integer sides | Use the largest divisor that is at most the square root | [All divisors](../00-start-here/06-logic-building-warm-ups.md#all-divisors-in-osqrt-n) |
| Flags | Take K flags and put all of them on peaks, at least K apart. Maximize K | If K works, K - 1 works, so binary search on K. For one K, greedily take the next peak far enough away | [Binary search on answer](../04-sorting-searching/07-binary-search-on-answer.md#1-the-idea-in-plain-english) |
| Peaks ★ | Cut into the most equal blocks, each containing a peak | Try only block counts that divide N. Prefix counts of peaks test each block | [Prefix sums](../05-core-patterns/06-prefix-sums.md#2-the-off-by-one-use-size-n--1) |

### Lesson 11: Sieve of Eratosthenes

**Signal:** many questions about primes or divisors, with values small enough for a table.

| Task | You must | Hint | Read |
|---|---|---|---|
| CountNonDivisible | For each element, count the elements that do not divide it | For each present value, add its count to all its multiples. A value's answer is N minus what it received | [Harmonic loop](../11-math-geometry-games/02-primes-and-sieve.md#6-the-harmonic-loop-divisors-and-multiples-of-every-number) |
| CountSemiprimes | Count products of two primes in each range | With `p` the smallest prime factor of `x`, test that `x / p` is prime. Then use prefix counts | [Smallest prime factor](../11-math-geometry-games/02-primes-and-sieve.md#4-smallest-prime-factor-sieve-fast-factorization) |

### Lesson 12: Euclidean Algorithm

**Signal:** repeated steps around a circle, or "the same prime divisors".

| Task | You must | Hint | Read |
|---|---|---|---|
| ChocolatesByNumbers | Eat every M-th of N chocolates in a circle until you reach an eaten one. Count them | The answer is `N / gcd(N, M)` | [GCD and LCM](../11-math-geometry-games/01-number-basics.md#4-gcd-and-lcm) |
| CommonPrimeDivisors | Count pairs (a, b) with the same set of prime divisors | Let `g = gcd(a, b)`. While `gcd(a, g)` is above 1, divide `a` by it. `a` must end at 1. Repeat for `b` | [GCD and LCM](../11-math-geometry-games/01-number-basics.md#4-gcd-and-lcm) |

### Lesson 13: Fibonacci Numbers

**Signal:** jump lengths are Fibonacci numbers, or each count is the sum of the two before it.

| Task | You must | Hint | Read |
|---|---|---|---|
| FibFrog | Cross a river on leaves with the fewest jumps of Fibonacci length | BFS over positions. Each Fibonacci length gives an edge | [BFS template](../08-graphs/04-bfs-shortest-path-patterns.md#3-the-template) |
| Ladder | For each query, count ways to climb A rungs in steps of 1 or 2, modulo 2^B | Precompute once modulo 2^30. Then keep the low B bits | [LeetCode 70](../09-dynamic-programming/02-one-dimensional-dp.md#p1-climbing-stairs-leetcode-70-easy) |

### Lesson 14: Binary Search Algorithm

**Signal:** "the smallest limit that works" or "the first moment when everything is done".

| Task | You must | Hint | Read |
|---|---|---|---|
| MinMaxDivision ★ | Split into K blocks and minimize the largest block sum | Binary search the limit. Greedy counts the blocks it needs | [LeetCode 410](../04-sorting-searching/07-binary-search-on-answer.md#p11-split-array-largest-sum-leetcode-410-hard) |
| NailingPlanks | Find how few nails, used in the given order, nail every plank | Binary search that number. Prefix counts of nail positions test each plank | [LeetCode 1482](../04-sorting-searching/07-binary-search-on-answer.md#p7-minimum-number-of-days-to-make-m-bouquets-leetcode-1482-medium) |

### Lesson 15: Caterpillar Method

**Signal:** two indexes that only move forward, or that move toward each other on sorted data. "Caterpillar method" is Codility's name for this. It covers the sliding window and two pointers.

| Task | You must | Hint | Read |
|---|---|---|---|
| AbsDistinct | Count different absolute values in a sorted array | Walk from both ends, or use a set. Convert to `long long` before negating | [LeetCode 977](../05-core-patterns/01-two-pointers-opposite-ends.md#p2-squares-of-a-sorted-array-leetcode-977-easy) |
| CountDistinctSlices ★ | Count slices with no repeated value. Cap the answer at 1,000,000,000 | For each right end, add the length of the longest valid window | [LeetCode 3](../05-core-patterns/05-sliding-window-variable.md#p3-longest-substring-without-repeating-characters-leetcode-3-medium) |
| CountTriangles | Count index triples that form a triangle | Sort, fix the largest side, and move two pointers | [LeetCode 611](../05-core-patterns/01-two-pointers-opposite-ends.md#p7-valid-triangle-number-leetcode-611-medium) |
| MinAbsSumOfTwo | Minimize `abs(A[P] + A[Q])`. P may equal Q | Sort. Start at both ends and continue while `l <= r` | [LeetCode 167](../05-core-patterns/01-two-pointers-opposite-ends.md#p3-two-sum-ii---input-array-is-sorted-leetcode-167-medium) |

### Lesson 16: Greedy Algorithms

**Signal:** "choose as many as possible", and one choice is safe to make at once.

| Task | You must | Hint | Read |
|---|---|---|---|
| MaxNonoverlappingSegments | Choose the most segments with no common point. They come sorted by end | Take a segment if it starts strictly after the last taken end | [Activity selection](../06-recursion-backtracking-greedy/07-greedy-classics.md#p1-activity-selection-classic-easy) |
| TieRopes | Tie neighbor ropes. Maximize the number of ropes of length at least K | Add lengths until the sum reaches K. Count one rope and reset | [LeetCode 763](../06-recursion-backtracking-greedy/06-greedy-foundations.md#p9-partition-labels-leetcode-763-medium) |

### Lesson 17: Dynamic Programming

**Signal:** many combinations of choices, but a small state: a sum, or the last few positions.

| Task | You must | Hint | Read |
|---|---|---|---|
| MinAbsSum | Give each element a sign so that the absolute value of the total is smallest | Find the subset sum of absolute values closest to half. Values are small and repeat: bundle the copies (bounded knapsack) and use a bitset | [Bounded knapsack](../09-dynamic-programming/05-unbounded-knapsack.md#5-bounded-knapsack-a-limited-number-of-copies) |
| NumberSolitaire ★ | Move from the first cell to the last by die rolls. Maximize the sum of visited cells | `dp[i] = A[i] + max(dp[i-6] ... dp[i-1])`, using indexes that exist | [LeetCode 1696](../05-core-patterns/13-monotonic-queue.md#p3-jump-game-vi-leetcode-1696-medium) |

## 3. HackerRank Interview Preparation Kit

### Warm-up Challenges

**Signal:** follow the story with a few variables.

| Task | You must | Hint | Read |
|---|---|---|---|
| Sales by Match | Count pairs of equal colors | Add `count / 2` over all colors | [Frequency counting](../02-arrays-strings-hashing/04-hashing-patterns.md#2-the-four-core-uses) |
| Counting Valleys | Count the valleys in a walk of up and down steps from sea level | Track the height. A valley ends when an up step reaches 0 | [Simulation](../02-arrays-strings-hashing/06-simulation-and-enumeration.md#2-simulation-model-the-state) |
| Jumping on the Clouds | Fewest jumps of 1 or 2 that avoid bad clouds (the end is reachable) | Jump 2 whenever that cloud is safe | [LeetCode 45](../06-recursion-backtracking-greedy/06-greedy-foundations.md#p7-jump-game-ii-leetcode-45-medium) |
| Repeated String | Count `a` in the first n characters of a string repeated forever | Full copies times the count in one copy, plus the count in the remainder | [Skipping cycles](../02-arrays-strings-hashing/06-simulation-and-enumeration.md#4-finding-a-cycle-and-skipping-ahead) |

### Arrays

**Signal:** positions, swaps, or many updates on ranges.

| Task | You must | Hint | Read |
|---|---|---|---|
| 2D Array - DS | Largest "hourglass" sum in a 6 x 6 grid | Try all 16 top-left corners. Sums can be negative, so do not start the best at 0 | [Cell offsets](../02-arrays-strings-hashing/05-matrix-problems.md#3-direction-arrays) |
| Arrays: Left Rotation | Rotate left by d | The new value at `i` is the old one at `(i + d) % n` | [LeetCode 189](../02-arrays-strings-hashing/01-arrays-from-zero.md#p7-rotate-array-leetcode-189-medium) |
| New Year Chaos ★ | Count bribes (adjacent swaps), at most 2 by each person | First reject anyone who moved forward more than 2. Then count larger people ahead in a short range | [New Year Chaos](../04-sorting-searching/02-merge-sort.md#p4-new-year-chaos-minimum-adjacent-swaps-with-a-limit-per-person-classic-medium) |
| Minimum Swaps 2 | Fewest swaps that sort a permutation | n minus the number of cycles | [Minimum swaps](../05-core-patterns/10-cyclic-sort.md#p5-minimum-swaps-to-sort-an-array-classic-medium) |
| Array Manipulation ★ | Apply many "add k to a range" updates and find the maximum | Difference array, then one running sum in `long long` | [LeetCode 1109](../05-core-patterns/07-difference-array-and-sweep-line.md#p4-corporate-flight-bookings-leetcode-1109-medium) |

### Dictionaries and Hashmaps

**Signal:** "how many times", "have I seen it", or counting groups of equal things.

| Task | You must | Hint | Read |
|---|---|---|---|
| Hash Tables: Ransom Note | Can the note be built from whole magazine words? | Count the words. Case matters | [LeetCode 383](../02-arrays-strings-hashing/04-hashing-patterns.md#p3-ransom-note-leetcode-383-easy) |
| Two Strings | Do two strings share a substring? | A shared substring contains a shared letter, so test letters only | [Hashing basics](../02-arrays-strings-hashing/04-hashing-patterns.md#2-the-four-core-uses) |
| Sherlock and Anagrams | Count pairs of substrings that are anagrams | Key each substring by its sorted letters. Add the earlier count of that key | [LeetCode 49](../02-arrays-strings-hashing/04-hashing-patterns.md#p9-group-anagrams-leetcode-49-medium) |
| Count Triplets ★ | Count `i < j < k` that form a geometric progression with ratio r | Fix the middle. Keep one count map for each side | [Count Triplets](../02-arrays-strings-hashing/06-simulation-and-enumeration.md#p13-count-triplets-geometric-progression-with-ratio-r-classic-medium) |
| Frequency Queries ★ | Insert, delete, and ask "does any value occur exactly z times?" | Two maps: value to count, and count to number of values | [Frequency of frequencies](../02-arrays-strings-hashing/04-hashing-patterns.md#6-frequency-of-frequencies) |

### Sorting

**Signal:** the answer needs an order, a rank or a median.

| Task | You must | Hint | Read |
|---|---|---|---|
| Sorting: Bubble Sort | Report the number of swaps, then the first and last value after sorting | The limits are small: run bubble sort and count | [Bubble sort](../04-sorting-searching/01-elementary-sorts.md#3-bubble-sort) |
| Mark and Toys | Buy the most toys within a budget | Sort the prices and buy the cheapest first | [Sort, then greedy](../04-sorting-searching/05-custom-sorting.md#7-sort-then-greedy) |
| Sorting: Comparator | Order players by score (high first), then by name | A comparator with two keys | [Multiple keys](../04-sorting-searching/05-custom-sorting.md#4-sort-by-multiple-keys) |
| Fraudulent Activity Notifications ★ | Count days that spend at least twice the median of the previous d days | Values are small: keep a count array for the window. Work with twice the median, so you need no fractions | [Counting sort](../04-sorting-searching/04-non-comparison-sorts.md#3-counting-sort) |
| Merge Sort: Counting Inversions | Count the shifts that insertion sort would make | This is the number of inversions (pairs where the larger value comes first). Count during merge sort | [Count inversions](../04-sorting-searching/02-merge-sort.md#p3-count-inversions-in-an-array-classic-medium) |

### String Manipulation

**Signal:** letter counts, runs of equal letters, or two strings compared as subsequences.

| Task | You must | Hint | Read |
|---|---|---|---|
| Strings: Making Anagrams | Fewest deletions that make two strings anagrams | Add the absolute differences of the 26 counts | [LeetCode 242](../02-arrays-strings-hashing/02-strings-from-zero.md#p2-valid-anagram-leetcode-242-easy) |
| Alternating Characters | Fewest deletions so that no two neighbors are equal | Count positions equal to the one before | [Run-length grouping](../05-core-patterns/02-two-pointers-same-direction.md#5-run-length-grouping) |
| Sherlock and the Valid String ★ | Can all letter counts become equal by removing at most one character? | Check as is. Then try removing one copy of each letter in turn. Ignore counts of 0 | [Frequency of frequencies](../02-arrays-strings-hashing/04-hashing-patterns.md#6-frequency-of-frequencies) |
| Special String Again | Count substrings with all letters equal, or all equal except the middle one | Group into runs. A run of length L gives `L(L+1)/2`. A run of length 1 between two runs of the same letter adds the shorter of those two lengths | [Run-length grouping](../05-core-patterns/02-two-pointers-same-direction.md#5-run-length-grouping) |
| Common Child | Length of the longest common subsequence of two strings | The LCS table. Two rows save memory | [LeetCode 1143](../09-dynamic-programming/07-lcs-and-edit-distance.md#p1-longest-common-subsequence-leetcode-1143-medium) |

### Greedy Algorithms

**Signal:** after sorting, an obvious best choice appears. Say why it is safe.

| Task | You must | Hint | Read |
|---|---|---|---|
| Minimum Absolute Difference in an Array | Smallest difference between any two elements | Sort and compare neighbors | [Sort, then scan](../04-sorting-searching/05-custom-sorting.md#6-sort-then-scan) |
| Luck Balance | Lose at most k important contests, and any others, to maximize luck | Lose every unimportant one and the k important ones with the most luck. Win the rest | [Sort, then greedy](../04-sorting-searching/05-custom-sorting.md#7-sort-then-greedy) |
| Greedy Florist | k friends buy all flowers. Each earlier purchase raises a buyer's price | Sort high to low. Flower `i` (from 0) costs `(i / k + 1)` times its price | [Sort, then greedy](../04-sorting-searching/05-custom-sorting.md#7-sort-then-greedy) |
| Max Min | Choose k values with the smallest `max - min` | Sort. A best group is k neighbors | [Fixed window](../05-core-patterns/04-sliding-window-fixed.md#1-the-idea-in-plain-english) |
| Reverse Shuffle Merge | `s` merges the reverse of A with a shuffle of A. Find the smallest A | Reverse `s`. Build the smallest subsequence that takes half of each letter's copies, with a monotonic stack | [Smallest string by removal](../05-core-patterns/12-monotonic-stack.md#8-removing-items-to-build-the-smallest-string) |

### Search

**Signal:** find partners for a value, or search for the best number.

| Task | You must | Hint | Read |
|---|---|---|---|
| Hash Tables: Ice Cream Parlor | Find two prices that add to the money. Print their positions, counted from 1 | Two Sum with a hash map | [LeetCode 1](../00-start-here/05-how-to-solve-any-problem.md#p1-two-sum-leetcode-1-easy) |
| Swap Nodes [Algo] | For each query k, swap the children at depths k, 2k and so on, then record the inorder walk | Walk the tree and pass the depth down. Swaps stay for the next query | [Inorder traversal](../07-trees/02-tree-traversals.md#2-one-walk-three-moments) |
| Pairs | Count pairs of distinct integers with difference k | For each x, look up `x + k` in a set | [Counting pairs](../02-arrays-strings-hashing/04-hashing-patterns.md#5-counting-pairs-in-one-pass) |
| Triple sum | Count distinct triples `(p, q, r)` from arrays a, b, c with `p <= q` and `r <= q` | Sort and remove duplicates. For each q, multiply the number of values at most q in a and in c | [upper_bound](../04-sorting-searching/06-binary-search-basics.md#5-lower_bound-and-upper_bound-in-c) |
| Minimum Time Required ★ | Fewest days for all machines together to make the target | Binary search the days. In d days a machine makes `d / time` items. Stop adding once the target is reached | [LeetCode 2187](../04-sorting-searching/07-binary-search-on-answer.md#p4-minimum-time-to-complete-trips-leetcode-2187-medium) |
| Maximum Subarray Sum | Largest (subarray sum modulo m). Values are positive | With prefix remainder `cur`, the candidates are `cur`, and `cur - t + m` for the smallest earlier remainder `t` above `cur` | [Nearest value in a set](../05-core-patterns/19-ordered-set-patterns.md#3-nearest-value-above-or-below) |
| Making Candies | Fewest passes to make n candies when you can buy machines and workers | At each step note the finish time with no more buying. Then wait until you can buy, buy all you can, keep both counts balanced. Guard `m * w` against overflow | [Greedy foundations](../06-recursion-backtracking-greedy/06-greedy-foundations.md) |

### Dynamic Programming

**Signal:** take or skip with a rule between neighbors, two strings matched prefix by prefix, or counting to find the x-th item.

| Task | You must | Hint | Read |
|---|---|---|---|
| Max Array Sum ★ | Largest sum of a subset with no two neighbors | Take or skip. Values can be negative, so check whether choosing nothing is allowed | [LeetCode 198](../09-dynamic-programming/02-one-dimensional-dp.md#p4-house-robber-leetcode-198-medium) |
| Abbreviation | Can string a become b (all capitals) by capitalizing some lowercase letters and deleting all other lowercase ones? | `dp[i][j]`: can the first i letters become the first j? Only a lowercase letter may be deleted | [Prefix tables](../09-dynamic-programming/07-lcs-and-edit-distance.md#1-the-idea-in-plain-english) |
| Candies | Fewest candies when a higher rating than a neighbor must get more, and everyone gets one | One pass from each side. Sum in `long long` | [LeetCode 135](../06-recursion-backtracking-greedy/06-greedy-foundations.md#p14-candy-leetcode-135-hard) |
| Decibinary Numbers | Digits are 0 to 9 and places are worth 1, 2, 4 and so on. Order numbers by value, then by their digits read as a number. Find the x-th | Count the numbers of each value with DP. Prefix sums find the value. Then fix digits from the left using counts | [Build the k-th answer](../11-math-geometry-games/04-combinatorics.md#p9-kth-smallest-instructions-leetcode-1643-hard) |

### Stacks and Queues

**Signal:** matching pairs, the nearest smaller item, or fewest moves on a grid.

| Task | You must | Hint | Read |
|---|---|---|---|
| Balanced Brackets ★ | Check that brackets match | A stack of open brackets | [LeetCode 20](../03-linked-lists-stacks-queues/05-stack-from-zero.md#p1-valid-parentheses-leetcode-20-easy) |
| Queues: A Tale of Two Stacks | Build a queue from two stacks | Move items to the output stack only when it is empty | [LeetCode 232](../03-linked-lists-stacks-queues/07-queue-from-zero.md#p4-implement-queue-using-stacks-leetcode-232-easy) |
| Largest Rectangle ★ | Largest rectangle under a row of buildings | A monotonic stack finds how far each height reaches | [LeetCode 84](../05-core-patterns/12-monotonic-stack.md#p15-largest-rectangle-in-histogram-leetcode-84-hard) |
| Min Max Riddle | For every window size, find the largest of the window minimums | Find the widest window where each value is the minimum. Then fill from large sizes down | [LeetCode 1950](../05-core-patterns/12-monotonic-stack.md#p14-maximum-of-minimum-values-in-all-subarrays-leetcode-1950-medium-premium) |
| Poisonous Plants | Each day, plants with more poison than their left neighbor die. Count the days until no more die | Stack of (poison, death day). Set d = 0. Pop plants with poison not smaller than yours, keeping their largest day in d. If a plant is left, your day is d + 1, else 0 (never). Answer: the largest day | [Monotonic stack](../05-core-patterns/12-monotonic-stack.md#4-the-four-variants) |
| Castle on the Grid | Fewest moves, where one move slides any distance in a straight line | BFS. Slide until a wall or the edge. A visited cell does not end the slide: cells behind it may still be new | [BFS template](../08-graphs/04-bfs-shortest-path-patterns.md#3-the-template) |

### Graphs

**Signal:** connections, regions, or the fewest edges.

| Task | You must | Hint | Read |
|---|---|---|---|
| Roads and Libraries ★ | Cheapest way to give every city access to a library | If a library costs no more than a road, build one in every city. Else each component of size s costs one library and `s - 1` roads | [Components](../08-graphs/02-bfs-and-dfs.md#7-connected-components) |
| Find the nearest clone | Shortest path between two different nodes of a given color | BFS from all of them at once and remember each node's origin. An edge joining two origins gives `d[u] + d[v] + 1`. Take the smallest | [Multi-source BFS](../08-graphs/04-bfs-shortest-path-patterns.md#4-multi-source-bfs) |
| BFS: Shortest Reach in a Graph ★ | Distances from a start node, each edge of length 6 | BFS, multiply by 6, print -1 for unreachable nodes and skip the start | [BFS](../08-graphs/02-bfs-and-dfs.md#2-bfs-with-a-queue) |
| DFS: Connected Cell in a Grid | Largest region of filled cells, diagonals included | Flood fill with 8 directions | [LeetCode 695](../08-graphs/03-grid-graphs.md#p4-max-area-of-island-leetcode-695-medium) |
| Matrix | Cut tree edges at the least total cost so that no two machine nodes stay connected | Add edges from most to least expensive with Union-Find. If both groups hold a machine, do not join them: pay that edge | [Union-Find](../08-graphs/07-union-find.md#4-the-full-class) |

### Trees

**Signal:** an answer built from the answers of the subtrees, a walk from the root, or the BST order.

| Task | You must | Hint | Read |
|---|---|---|---|
| Tree: Height of a Binary Tree | Number of edges on the longest path down from the root | One node has height 0. LeetCode 104 counts nodes instead | [LeetCode 104](../07-trees/03-tree-dfs-problems.md#p1-maximum-depth-of-binary-tree-leetcode-104-easy) |
| Binary Search Tree: Lowest Common Ancestor | Lowest node that is above both of two values (a node counts as above itself) | Walk down until the two values split, or you reach one of them | [LeetCode 235](../07-trees/06-bst-from-zero.md#p9-lowest-common-ancestor-of-a-binary-search-tree-leetcode-235-medium) |
| Trees: Is This a Binary Search Tree? | Check the BST order | Pass down a lower and an upper bound. Checking only the two children is wrong | [LeetCode 98](../07-trees/06-bst-from-zero.md#p6-validate-binary-search-tree-leetcode-98-medium) |
| Tree: Huffman Decoding | Decode a bit string with a given Huffman tree | Go left on 0 and right on 1. At a leaf, output and return to the root | [Huffman decode](../10-string-algorithms/09-data-compression.md#p2-huffman-encode-and-decode-classic-medium) |
| Balanced Forest | Add one node and cut two edges to get three trees of equal sum, with the smallest added value, else -1 | Two of the three parts need the same sum x, and the third at most x (it is 0 if one cut leaves two equal halves). The cost is `3x - total`. Search for such x with subtree sums and sets | [Tree DFS](../07-trees/03-tree-dfs-problems.md#1-the-idea-in-plain-english) |

### Linked Lists

**Signal:** change links, or move two pointers along the list.

| Task | You must | Hint | Read |
|---|---|---|---|
| Insert a Node at a Specific Position in a Linked List | Insert at a given index | Stop at the node before that index. Treat position 0 apart | [Linked list class](../03-linked-lists-stacks-queues/01-singly-linked-list.md#4-the-full-class) |
| Find Merge Point of Two Lists | Find the first shared node | Two pointers. At the end of its list, each jumps to the other head | [LeetCode 160](../03-linked-lists-stacks-queues/01-singly-linked-list.md#p5-intersection-of-two-linked-lists-leetcode-160-easy) |
| Inserting a Node Into a Sorted Doubly Linked List | Insert and keep the order | Fix up to four links. Check a new head and a new tail | [Insert between nodes](../03-linked-lists-stacks-queues/02-doubly-linked-list.md#insert-between-two-nodes) |
| Reverse a Doubly Linked List | Reverse it in place | Swap `prev` and `next` in every node. Return the new head | [Reverse](../03-linked-lists-stacks-queues/02-doubly-linked-list.md#p1-reverse-a-doubly-linked-list-classic-easy) |
| Linked Lists: Detect a Cycle | Does the list loop? | If it does, a slow and a fast pointer meet | [LeetCode 141](../05-core-patterns/03-fast-and-slow-pointers.md#p2-linked-list-cycle-leetcode-141-easy) |

### Recursion and Backtracking

**Signal:** a problem that contains a smaller copy of itself, or "try a choice, then undo it".

| Task | You must | Hint | Read |
|---|---|---|---|
| Recursion: Fibonacci Numbers | Return the n-th term with recursion | Add a memo, or say why plain recursion is exponential | [LeetCode 509](../06-recursion-backtracking-greedy/01-recursion-from-zero.md#p6-fibonacci-number-leetcode-509-easy) |
| Recursion: Davis' Staircase | Ways to climb with steps of 1, 2 or 3 | Add the last three counts. Apply the modulus from the statement | [LeetCode 1137](../09-dynamic-programming/02-one-dimensional-dp.md#p2-n-th-tribonacci-number-leetcode-1137-easy) |
| Crossword Puzzle | Fill the empty slots with the given words | Place a word that fits, recurse, then undo only the letters you wrote | [Backtracking template](../06-recursion-backtracking-greedy/04-backtracking-constraint-search.md#2-the-template-check-choose-explore-undo) |
| Recursive Digit Sum | Repeat the digit sum until one digit remains, for a long number written k times | Sum the digits once, multiply by k in `long long`, then repeat | [LeetCode 258](../11-math-geometry-games/01-number-basics.md#p3-add-digits-leetcode-258-easy) |

### Miscellaneous

**Signal:** one basic tool: primes, bits, a trie or Union-Find.

| Task | You must | Hint | Read |
|---|---|---|---|
| Time Complexity: Primality | Test several numbers for primality | Trial division up to the square root. 1 is not prime | [Trial division](../11-math-geometry-games/02-primes-and-sieve.md#2-trial-division-one-number) |
| Flipping bits | Flip all 32 bits of a number | Use `~x` on a 32-bit unsigned value | [Bit operators](../05-core-patterns/17-bit-manipulation.md#2-the-operators) |
| Maximum Xor | For each query, find the largest XOR with an array element | A binary trie. At each bit, prefer the opposite one | [LeetCode 421](../07-trees/13-trie.md#p7-maximum-xor-of-two-numbers-in-an-array-leetcode-421-medium) |
| Friend Circle Queries | After each friendship, print the largest circle size | Union-Find with sizes. Map the large IDs. The maximum never goes down | [Union-Find](../08-graphs/07-union-find.md#4-the-full-class) |

## 4. Traps that repeat

| Trap | What goes wrong | Fix |
|---|---|---|
| Caps | Some Codility tasks, such as PassingCars, ask for a special value above a limit | Count in `long long` and compare with the limit |
| 64-bit results | In Array Manipulation, Count Triplets, Counting Inversions, Triple sum, Repeated String, Special String Again, Candies, Roads and Libraries, Minimum Time Required, Maximum Subarray Sum and Making Candies, values can pass the `int` range | Use `long long` for sums, products and counts of pairs |
| The width of `long` | HackerRank C++ stubs often use `long`. It is usually 64 bits on 64-bit Linux, but 32 bits on Windows | When you test on Windows, use `long long` |
| Empty and smallest input | Some limits allow an empty array or string | Read the limits and test the smallest size |
| Index base | A statement may count positions from 0 or from 1 | Check one example by hand, and convert once |
| Exact output | `Yes` and `YES` can be different answers | Copy the words from the statement |
| Slow input and output | Reading or printing large data takes too long | Use [fast input and output](../00-start-here/04-cpp-stl-for-problem-solving.md#13-fast-input-and-output), and print `'\n'` instead of `endl` |

If a task on the site does not match the description here, work from the statement and use [How to Recognize Any Problem](../01-pattern-recognition/01-how-to-recognize-any-problem.md).
