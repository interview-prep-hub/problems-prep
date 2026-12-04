# Edge Cases and Testing Checklist

> **Level:** Beginner · **Priority:** T1 · **Time:** 30 min · **Read first:** [How to Solve Any Problem](../00-start-here/05-how-to-solve-any-problem.md) · **Next:** [Common Bugs and How to Find Them](06-common-bugs-in-cpp.md)

An **edge case** is an input that is allowed but sits at a border: the smallest, the largest, or a special shape. This guide lists edge cases by input type. Then it shows how to write tests fast, how to trace your own code, and how to find a hidden bug with a slow second solution.

## Quick revision

- Read the limits first. Each limit gives you tests: the smallest allowed value and the largest one.
- If the statement promises `n >= 1`, an empty input is not a test. Say that you rely on the promise.
- In an interview, run four tests: the given example, the smallest input, an input that attacks your code, and one special shape (no answer, all equal, all negative).
- Work out the expected answer by hand, from the statement, **before** you trace.
- Trace what you wrote, not what you meant. Make one column for each variable that changes.
- Numbers: check sums and products against the `int` limit of about 2.1 * 10^9.
- Containers: `v.size() - 1` on an empty vector is a huge number, because `size()` is unsigned.
- Linked lists: no node, one node, two nodes, a change at the head.
- Trees: empty, one node, a long chain, a node with only one child.
- Graphs and grids: several separate parts, an unreachable target, a start that is also the target.
- Intervals: ask whether two intervals that only touch count as overlapping.
- **Stress test:** run a brute force and your fast solution on many small random inputs. Stop at the first different answer.
- Passing tests do not prove that code is correct. You still need a reason why it works.

## 1. How to find edge cases

You do not need to remember every list. Ask three sources.

**The limits.** For each input, take the smallest and the largest allowed value. For `1 <= n <= 10^5` and `-10^9 <= nums[i] <= 10^9`, you get: one element, 100,000 elements, a negative value, and a sum that does not fit in `int`.

**The answer.** What if there is no answer? What if there are many? What if it sits at the very start, at the very end, or covers the whole input?

**Your own code.** Each risky line points to a test.

| If your code has | Test this |
|---|---|
| `nums[0]` or `nums.back()` | An empty input |
| `i + 1` or `i - 1` | The first and the last index |
| `/` or `%` | A divisor of 0, and negative numbers |
| `+` or `*` on values | The largest allowed values |
| `best = 0` | An input where every value is negative |
| `while (left < right)` | One element, then two elements |
| Work that runs when a group ends | A last group that ends where the input ends |
| `sort` | Equal items, and ties in the sort key |
| Recursion | An empty input, and the deepest possible chain |
| A parameter `k` | `k = 0`, `1`, `n` and `n + 1`, if the limits allow them |
| A member or global variable | Two calls, one after the other, on the same object |

## 2. Edge cases by input type

Use the table for your input. Pick the rows that can break **your** code. Under each table are the questions to ask when the statement does not answer them.

### 2.1 Arrays

| Case | Tiny test | What often goes wrong |
|---|---|---|
| Empty | `[]` | `nums[0]` is out of bounds. `nums.size() - 1` is a huge number. |
| One element | `[5]` | A loop from index 1 never runs. A question about pairs has no pair. |
| Two elements | `[1,2]`, `[2,1]` | The smallest case where order matters. A [binary search whose range does not shrink](../04-sorting-searching/06-binary-search-basics.md#4-midpoint-termination-and-off-by-one-rules) can loop forever on two sorted items. |
| All equal | `[7,7,7]` | Skipping duplicates goes wrong. Some quick sort partitions take [O(n^2) time](../04-sorting-searching/03-quick-sort-and-quickselect.md#5-why-the-pivot-choice-matters). |
| Half of the target | `[3,2,4]`, find two items with sum 6 | The answer is indexes 1 and 2. Careless code uses the single 3 twice. |
| Sorted, or sorted in reverse | `[1,2,3]`, `[3,2,1]` | A fixed last pivot makes quick sort slow. A monotonic stack pops all the time on one order and never on the other. Check what happens to the items left on it. |
| All negative | `[-3,-1,-2]` | A best that starts at 0 returns a sum that no non-empty subarray has. |
| Zeros | `[0,4,0]` | A zero makes a whole product 0, and you cannot divide by it. |
| Answer at an end | The target is first, or last | A loop limit that is off by one skips it. |
| No answer | The target is missing | Return exactly what the statement says: -1, an empty list, 0 or `false`. |
| Largest values | 100,000 copies of 10^9 | The sum is 10^14. Use `long long`. |
| `k` at the limits | Rotate `[1,2,3]` by 0, 3 and 4 | You forget `k %= n`. With `n = 0`, `k % n` is invalid. |

Ask: Can it be empty? Are there duplicates or negative values? Is it sorted? May I change it?

### 2.2 Strings

| Case | Tiny test | What often goes wrong |
|---|---|---|
| Empty | `""` | `s[0]` is not a real character. `s.size() - 1` is a huge number. |
| One character | `"a"` | It is a palindrome, and it has no pair of positions. |
| All the same | `"aaaa"` | Many overlapping matches. A naive search for `"aaab"` in a long run of `a` is O(n * m). |
| All different | `"abcd"` | A "no repeats" window never shrinks. Check that the answer is still recorded. |
| Odd and even length | `"aba"`, `"abba"` | An even palindrome has its center between two characters. |
| A repeat far back | `"abba"` | An old position, outside the window, pulls `left` backwards. |
| Upper and lower case | `"Aa"` | The statement decides whether they are equal. |
| Digits and punctuation | `"0P"` | The codes of `0` and `P` differ by 32, like `a` and `A`. A homemade case rule calls them equal. |
| Extra spaces | `"  a  b "` | Splitting at every single space produces empty words. |
| Nothing useful | `",. "` | After you remove the ignored characters, nothing is left. |
| Pattern longer than text | `"ab"` in `"a"` | `text.size() - pattern.size()` is a huge number. |
| Outside your table | `"a Z9"` | `c - 'a'` is negative for a space, `Z` and `9`. A plain `char` may also be negative for bytes above 127. |
| Number as text | `"-0012"`, `"+"`, `"99999999999"` | Sign, leading zeros, no digits at all, and a value too big for `int`. |

Ask: Which characters can appear? Does case matter? Do spaces count?

### 2.3 Numbers

| Case | Try | What often goes wrong |
|---|---|---|
| Zero | `n = 0` | `while (n > 0)` never runs, so counting digits gives 0, not 1. `while (n % 2 == 0) n /= 2;` never ends. |
| One | `n = 1` | 1 is not a prime. It is often a base case. |
| Small squares | `4`, `9` | A prime test with `i * i < n` calls them prime. Use `<=`. |
| Negative | `-7` | In C++, `-7 / 2` is -3 and `-7 % 2` is -1. So `n % 2 == 1` misses negative odd numbers. |
| Smallest `int` | `-2147483648` | `-x`, `abs(x)` and `x / -1` overflow. |
| Largest `int` | `2147483647` | `x + 1` overflows. An `int` loop `i <= x` cannot stop without overflowing. |
| Midpoint | Both ends near 2 * 10^9 | `(low + high) / 2` overflows. Use `low + (high - low) / 2`, for `0 <= low <= high`. |
| Product | `100000 * 100000` | The result is 10^10. Cast before you multiply: `(long long)a * b`. |
| Shift | `1 << 40` | `1` is an `int`. Write `1LL << 40`. |
| Power of two | `0` | `(n & (n - 1)) == 0` is also true for 0. Add `n > 0`. |
| Answer "modulo M" | `a - b` with `a < b` | `(a - b) % M` can be negative. Add `M`, then take `% M` again. |
| Decimals | `0.1 + 0.2` | It is not exactly `0.3`. Compare with a small tolerance, or work in integers. |

Ask: What is the range? Can values be negative? Does the answer fit in `int`? [Number Basics](../11-math-geometry-games/01-number-basics.md#3-integer-overflow) shows how to test for overflow safely.

### 2.4 Linked lists

| Case | Tiny test | What often goes wrong |
|---|---|---|
| No node | `head = nullptr` | Reading `head->next` crashes. |
| One node | `[1]` | Removing it must return an empty list. |
| Two nodes | `[1,2]` | The smallest case that rewires a link between real nodes. |
| Odd and even length | `[1,2,3]`, `[1,2,3,4]` | An even length has two middle nodes. Which one is asked for? |
| Change at the head | Remove the 2nd node from the end of `[1,2]` | The head changes. A dummy node avoids special code. |
| Change at the tail | Remove the last node | The node before it must now point to `nullptr`. |
| Every node matches | Remove all 7s from `[7,7,7]` | Removals in a row, and an empty result. |
| Two lists | Add `[9,9]` and `[1]`, lowest digit first | Different lengths, and a final carry. The answer is `[0,0,1]`. |
| Cycle | The tail points to the head, or to itself | A walk to `nullptr` never ends. |
| Old links | After you reverse or split | A new last node still points to an old neighbor. The list is then too long, or has a cycle. |

Ask: Can the list be empty? Can it have a cycle? May I change the nodes, or only the values?

### 2.5 Trees

Tests are often written level by level, with `null` for a missing child. This one catches a common bug in "is it a binary search tree (BST)?":

```text
[5,4,6,null,null,3,7]       5
                           / \
                          4   6        every parent and child pair looks fine,
                             / \       but 3 is in the right subtree of 5
                            3   7
```

| Case | Tiny test | What often goes wrong |
|---|---|---|
| Empty | `root = nullptr` | In [Path Sum](../07-trees/03-tree-dfs-problems.md#p7-path-sum-leetcode-112-easy), an empty tree with target 0 is `false`. |
| One node | `[5]` | The root is also a leaf. |
| Only one child | `[1,2]` | The [minimum depth](../07-trees/03-tree-dfs-problems.md#p5-minimum-depth-of-binary-tree-leetcode-111-easy) is 2, not 1. The root is not a leaf. |
| Chain | Every node has only a left child, or only a right child | The height is about n, not about log n. [Deep recursion](../06-recursion-backtracking-greedy/01-recursion-from-zero.md#8-stack-overflow-and-limits) can crash, and O(h) becomes O(n). |
| Negative values | `[-3]`, best path sum | The path needs at least one node, so the answer is -3, not 0. |
| Answer away from the root | A longest path inside one subtree | Code that checks only paths through the root misses it. |
| BST rule broken deep down | The picture above | Comparing a node with its children only is not enough. |
| Values at the `int` limits | A node holds the largest `int` | Using that value as "no limit" fails. |
| Equal values | `[1,1]` as a BST | The statement decides whether it is valid. |

Ask: Is it a BST or any binary tree? Can values repeat? How many nodes can there be?

### 2.6 Graphs

| Case | Tiny test | What often goes wrong |
|---|---|---|
| One node | `n = 1`, no edges | It is one component. The distance to itself is 0. |
| Nodes without edges | `n = 3`, no edges | If you collect nodes from the edge list, you find none. There are 3 components. |
| Separate parts | Edges `0-1`, `2-3` | One search from node 0 sees only half. |
| Unreachable target | From 0 to 3 in the graph above | Return the promised value. Adding a weight to a distance of `INT_MAX` overflows. |
| Start is the target | `source == target` | The answer is 0 steps. Code that checks only new neighbors misses it. |
| Directed cycle | `0->1->2->0` | Without a visited mark, the search never ends. |
| Directed diamond | `0->1`, `0->2`, `1->3`, `2->3` | There is **no** cycle. A [single visited mark](../08-graphs/05-cycle-detection-and-bipartite.md#4-directed-cycles-three-colors) reports one. |
| One undirected edge | `0-1` | Walking back to the [parent](../08-graphs/05-cycle-detection-and-bipartite.md#2-undirected-cycles-dfs-with-a-parent-check) is not a cycle. |
| Self-loop, repeated edge | `0-0`, or `0-1` twice | In an undirected graph both are cycles. A check that skips the parent node misses the repeated edge. |
| Labels from 1 | Nodes `1..n` | The lists need size `n + 1`. |
| Weights | 0, negative, very large | [Dijkstra](../08-graphs/08-dijkstra.md#4-why-negative-edges-break-it) needs weights of 0 or more. Long paths may need `long long`. |
| Long chain | 100,000 nodes in a line | A recursive DFS goes 100,000 calls deep. |

Ask: Directed or undirected? Is it connected? Are self-loops or repeated edges possible? Can a weight be negative?

### 2.7 Grids

| Case | Tiny test | What often goes wrong |
|---|---|---|
| One cell | `[[0]]`, `[[1]]` | The start is also the end. |
| One row or one column | 1 x 4, 4 x 1 | A careless spiral walk reads the same cells twice. |
| Not square | 2 x 3 | Mixed up rows and columns stay hidden on square grids. |
| All one kind | All water, or all land | A count of 0 or 1. All land also gives the deepest recursion in a DFS. |
| Diagonal contact | `[[1,0],[0,1]]` | 2 islands with 4 directions, 1 island with 8. |
| Blocked start or end | A wall on the first or last cell | The search starts anyway. Check these cells first. |
| Nothing to do | [Rotting Oranges](../08-graphs/04-bfs-shortest-path-patterns.md#p2-rotting-oranges-leetcode-994-medium) on `[[0,2]]` | No fresh orange, so the answer is 0 minutes. |
| Cannot be reached | The same problem on `[[2,0,1]]` | The empty cell blocks the way, so the answer is -1. |
| Several starting points | Two rotten oranges | All of them must be in the queue before the BFS begins. |

Ask: 4 directions or 8? May I change the grid? Are the cells characters or numbers? (`'1'` is not `1`.)

### 2.8 Intervals

| Case | Tiny test | What often goes wrong |
|---|---|---|
| None, or one | `[]`, `[[4,4]]` | `intervals[0]` on an empty list. A start that equals the end. |
| Touching | `[1,4]`, `[4,5]` | `<` and `<=` give different answers. |
| Nested | `[1,9]`, `[2,3]` | The merged end must be the **larger** end, 9. |
| Identical | `[1,2]` three times | All three overlap. |
| Unsorted | `[8,9]`, `[1,2]` | Code assumes an order that nobody promised. |
| All apart | `[1,2]`, `[5,6]` | Nothing merges. |
| A chain | `[1,3]`, `[2,5]`, `[4,7]` | The first and last do not overlap, but all three form one block. |
| Huge ends | Ends near both `int` limits | A comparator that subtracts overflows. So can `end + 1`. |

"Touching" has no fixed meaning. Four problems from this guide show it:

| Problem | Input | Answer | Touching counts as overlap? |
|---|---|---|---|
| [Merge Intervals](../05-core-patterns/09-merge-intervals.md#p2-merge-intervals-leetcode-56-medium) | `[1,4]`, `[4,5]` | `[1,5]` | Yes |
| [Meeting Rooms II](../05-core-patterns/07-difference-array-and-sweep-line.md#p8-meeting-rooms-ii-leetcode-253-medium-premium) | `[1,5]`, `[5,10]` | 1 room | No |
| [Non-overlapping Intervals](../05-core-patterns/09-merge-intervals.md#p6-non-overlapping-intervals-leetcode-435-medium) | `[1,2]`, `[2,3]` | remove 0 | No |
| [Minimum Number of Arrows to Burst Balloons](../05-core-patterns/09-merge-intervals.md#p7-minimum-number-of-arrows-to-burst-balloons-leetcode-452-medium) | `[1,2]`, `[2,3]` | 1 arrow | Yes |

Ask: Do touching intervals overlap? Can start equal end? Is the list sorted?

## 3. How to write test cases fast

In an interview you have a few minutes, so pick four tests, one for each job.

| Test | Job | Example for "largest sum of a non-empty subarray" |
|---|---|---|
| 1. The given example | Checks the main path | `[-2,1,-3,4,-1,2,1,-5]` gives 6 |
| 2. The smallest input | Checks the borders | `[7]` gives 7 |
| 3. An attack on your code | Checks the line you trust least | `[5,-9,6]` gives 6: the old sum must be dropped |
| 4. A special shape | Checks an assumption | `[-3,-1,-2]` gives -1 |

Then talk about the largest input. Do not type it. Say what the running time is at that size, and whether any sum overflows.

Rules that make tests quick and useful:

- **Keep them tiny.** 3 to 6 elements are enough to trace by hand.
- **Give each test one job.** When it fails, you know where to look.
- **Decide the expected answer first.** If you run the code first, you tend to believe what it prints.
- **Test both kinds of answer.** A function that always returns `false` passes every test that expects `false`.
- **For many valid answers, check the rules.** Do not compare with one fixed answer.

When you can run code, put the tests in a list. A new test is then one line. Here the code under test is the solution of [Merge Intervals](../05-core-patterns/09-merge-intervals.md#p2-merge-intervals-leetcode-56-medium). The tests obey the limits of that problem: 1 to 10,000 intervals, and ends from 0 to 10,000. So there is no empty case and no negative end.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<vector<int>> merge(vector<vector<int>>& intervals) {
        sort(intervals.begin(), intervals.end());
        vector<vector<int>> blocks;
        for (const vector<int>& current : intervals) {
            if (blocks.empty() || blocks.back()[1] < current[0]) {
                blocks.push_back(current);
            } else {
                blocks.back()[1] = max(blocks.back()[1], current[1]);  // may be nested
            }
        }
        return blocks;
    }
};

struct Case {
    string name;
    vector<vector<int>> input, expected;
};

int main() {
    Solution solution;
    vector<Case> cases = {
        {"example", {{8, 10}, {1, 5}, {2, 3}, {4, 7}}, {{1, 7}, {8, 10}}},
        {"one", {{4, 4}}, {{4, 4}}},
        {"touching", {{4, 5}, {1, 4}}, {{1, 5}}},
        {"nested", {{1, 9}, {2, 3}}, {{1, 9}}},
        {"identical", {{1, 2}, {1, 2}, {1, 2}}, {{1, 2}}},
        {"apart", {{5, 6}, {1, 2}}, {{1, 2}, {5, 6}}},
        {"chain", {{1, 3}, {2, 5}, {4, 7}}, {{1, 7}}},
        {"smallest and largest ends", {{10000, 10000}, {0, 0}}, {{0, 0}, {10000, 10000}}},
    };
    for (Case test : cases) {  // a copy, because merge() reorders its input
        bool passed = solution.merge(test.input) == test.expected;
        if (!passed) cout << "Failed: " << test.name << "\n";
        assert(passed);
    }

    // The largest input: build it with a loop. Each interval touches the next one.
    vector<vector<int>> longRun;
    for (int i = 0; i < 10000; i++) longRun.push_back({i, i + 1});
    assert((solution.merge(longRun) == vector<vector<int>>{{0, 10000}}));
    cout << "All tests passed\n";
}
```

## 4. How to dry run your own code

A **dry run** means that you execute the code by hand and write down every value.

1. Pick a small input that is not too regular. It should make each `if` go both ways.
2. Write one column for each variable that changes.
3. Run the lines exactly as written, as if someone else wrote them.
4. When a value surprises you, stop. Either the line is wrong, or your idea of it is.
5. After a fix, trace the same input again. Then trace one edge case.

Here is an example. The task is to find the longest run of 1s in an array of 0s and 1s ([Max Consecutive Ones](https://leetcode.com/problems/max-consecutive-ones/), LeetCode 485). For `[1,0,1,1]` the answer is 2. This code has a bug:

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int longestRunWrong(const vector<int>& nums) {
    int run = 0, best = 0;
    for (int value : nums) {
        if (value == 1) {
            run++;
        } else {
            best = max(best, run);  // a run is saved only when a 0 ends it
            run = 0;
        }
    }
    return best;
}

int longestRunFixed(const vector<int>& nums) {
    int run = 0, best = 0;
    for (int value : nums) {
        run = (value == 1) ? run + 1 : 0;
        best = max(best, run);  // saved on every step, so the last run counts too
    }
    return best;
}

int main() {
    assert(longestRunWrong({1, 0, 1, 1, 0, 1}) == 2);  // right by luck: a 0 ends the longest run
    assert(longestRunWrong({1, 0, 1, 1}) == 1);        // wrong: the last run is lost
    assert(longestRunFixed({1, 0, 1, 1}) == 2);
    assert(longestRunFixed({1, 0, 1, 1, 0, 1}) == 2);
    assert(longestRunFixed({1, 1, 0, 1, 1, 1}) == 3);
    assert(longestRunFixed({}) == 0);
    assert(longestRunFixed({0, 0}) == 0);
    assert(longestRunFixed({1}) == 1);
    cout << "All tests passed\n";
}
```

The dry run of `longestRunWrong` on `[1,0,1,1]`:

| Step | value | run after | best after |
|---|---|---|---|
| start | | 0 | 0 |
| index 0 | 1 | 1 | 0 |
| index 1 | 0 | 0 | 1 |
| index 2 | 1 | 1 | 1 |
| index 3 | 1 | 2 | 1 |
| return | | 2 | **1**, but 2 is expected |

The last row shows the cause: `run` holds the answer, and nobody copies it into `best`.

What to write down for other kinds of code:

| Code | What to write |
|---|---|
| Two pointers, sliding window | The array with indexes, then `left`, `right` and the window data on each step |
| Binary search | `low`, `high`, `mid` and the test result. Also try a range of two items |
| Linked list | Boxes and arrows. Redraw the arrow after **each** pointer assignment |
| Recursion | The call tree, with the returned value next to each call |
| BFS, stack, heap | The content of the container after each step |
| DP | The first rows of the table, checked against the meaning of the state |

If time is short, trace at least the first pass of the loop, the last pass, and the lines after the loop. Say it out loud: "I will trace `[1,0,1,1]`. I expect 2."

## 5. How to stress test with a brute force

A **stress test** runs two solutions on many random inputs and compares their answers. You need four parts:

1. A **brute force**: slow, but so simple that you trust it. Check it on the examples.
2. Your **fast solution**.
3. A **random generator** for inputs that obey the limits.
4. A **loop** that stops at the first input where the answers differ, and prints it.

Use it when you practice, or when a judge says "Wrong Answer" and hides the input. In an online assessment, check that the rules and the editor allow your own test code. In a live interview there is rarely time to write it, but you can describe it.

### A bug that random tests find

The task is the [Longest Substring Without Repeating Characters](../05-core-patterns/05-sliding-window-variable.md#p3-longest-substring-without-repeating-characters-leetcode-3-medium). The wrong version below moves `left` to just after the old position of the character. It forgets that this position may already be left of the window. It still passes `"abcabcbb"`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Brute force: try every start, and stop at the first repeat.
int bruteForce(const string& s) {
    int best = 0;
    for (int start = 0; start < (int)s.size(); start++) {
        set<char> seen;
        for (int end = start; end < (int)s.size(); end++) {
            if (!seen.insert(s[end]).second) break;  // every longer substring repeats it too
            best = max(best, (int)seen.size());
        }
    }
    return best;
}

int fastWrong(const string& s) {
    vector<int> lastSeen(256, -1);
    int left = 0, best = 0;
    for (int right = 0; right < (int)s.size(); right++) {
        unsigned char c = s[right];
        if (lastSeen[c] >= 0) left = lastSeen[c] + 1;  // bug: left can move backwards
        lastSeen[c] = right;
        best = max(best, right - left + 1);
    }
    return best;
}

int fastFixed(const string& s) {
    vector<int> lastSeen(256, -1);
    int left = 0, best = 0;
    for (int right = 0; right < (int)s.size(); right++) {
        unsigned char c = s[right];
        left = max(left, lastSeen[c] + 1);
        lastSeen[c] = right;
        best = max(best, right - left + 1);
    }
    return best;
}

// A number from low to high. Needs low <= high, and a range that fits in int.
int pick(mt19937& rng, int low, int high) {
    return low + (int)(rng() % (high - low + 1));
}

// Returns true and fills `failing` when the two answers differ on some input.
bool findFailure(function<int(const string&)> fast, string& failing) {
    mt19937 rng(12345);  // fixed seed: every run makes the same inputs
    for (int length = 0; length <= 8; length++) {  // short inputs first
        for (int attempt = 0; attempt < 500; attempt++) {
            string s;
            for (int i = 0; i < length; i++) s += "abc"[pick(rng, 0, 2)];  // few letters, many repeats
            if (fast(s) != bruteForce(s)) {
                failing = s;
                return true;
            }
        }
    }
    return false;
}

int main() {
    assert(bruteForce("abcabcbb") == 3);  // test the judge first
    assert(bruteForce("bbbbb") == 1);
    assert(bruteForce("") == 0);
    assert(fastWrong("abcabcbb") == 3);   // the example does not show the bug

    string failing;
    bool found = findFailure(fastWrong, failing);
    assert(found);
    cout << "Fails on " << failing << ": got " << fastWrong(failing)
         << ", expected " << bruteForce(failing) << "\n";
    // The shortest failing inputs have the shape "xyyx".
    assert(failing.size() == 4 && failing[0] != failing[1]);
    assert(failing[0] == failing[3] && failing[1] == failing[2]);
    assert(fastWrong("abba") == 3 && bruteForce("abba") == 2);

    bool stillFails = findFailure(fastFixed, failing);
    assert(!stillFails);
    cout << "All tests passed\n";
}
```

Now dry run the wrong version on `"abba"`, which has that shape:

| right | Char | Last seen at | left after | Length | Best |
|---|---|---|---|---|---|
| 0 | a | never | 0 | 1 | 1 |
| 1 | b | never | 0 | 2 | 2 |
| 2 | b | 1 | 2 | 1 | 2 |
| 3 | a | 0 | **1**, moved backwards | 3 | **3**, but 2 is expected |

### Rules for a useful stress test

- **Small sizes, smallest first.** The first failure is then short enough to trace.
- **Few different values.** Duplicates and ties then happen all the time. Add negative values and zero if the limits allow them.
- **Fixed seed.** The same failure comes back while you fix it.
- **A crash or an endless loop?** The program never reaches your comparison. Print each input with `cerr` before the call. The last one printed is the failing input.
- **Legal inputs only.** A failure on a forbidden input tells you nothing.
- **A different method for the brute force.** If both solutions share an idea, they can share its bug.
- **Several valid answers?** Replace the comparison with a checker. For a topological order, check that every node appears once and every edge points forward. If the answer must also be the best one, compare its value with the brute force.
- **A data structure?** Apply random operations to your structure and to a simple model, such as `std::set` or a `vector`. Compare after every operation.
- **A judge you must question?** Write a [mock judge](../05-core-patterns/23-interactive-problems.md#6-testing-with-a-mock).

Small random tests say nothing about speed. For speed, build inputs of the largest size with bad shapes: all equal, sorted, reversed, a long chain, a grid of all land. [Constraints Tell You the Algorithm](../01-pattern-recognition/02-constraints-tell-you-the-algorithm.md) tells you which running time fits a size.

### Random generators for each input type

Copy the ones you need. For a linked list, make a random array and build the list from it. Random inputs rarely produce a long chain or a long sorted array, so write those shapes yourself.

Two generators have a hidden order:

- In `randomTree` and `randomBinaryTree`, a parent always has a smaller number than its child. If your code must not rely on that, rename the nodes in a random order.
- `randomGraph` puts the smaller node first. Read as directed edges, such a graph never has a cycle. For a directed graph, swap the two ends of each edge at random.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// A number from low to high. Needs low <= high, and a range that fits in int.
int pick(mt19937& rng, int low, int high) {
    return low + (int)(rng() % (high - low + 1));
}

vector<int> randomArray(mt19937& rng, int n, int low, int high) {
    vector<int> values(n);
    for (int& value : values) value = pick(rng, low, high);
    return values;
}

string randomString(mt19937& rng, int n, const string& alphabet) {  // alphabet is not empty
    string s;
    for (int i = 0; i < n; i++) s += alphabet[pick(rng, 0, (int)alphabet.size() - 1)];
    return s;
}

vector<int> randomPermutation(mt19937& rng, int n) {  // the values 1..n, each once
    vector<int> values(n);
    iota(values.begin(), values.end(), 1);
    shuffle(values.begin(), values.end(), rng);
    return values;
}

vector<string> randomGrid(mt19937& rng, int rows, int cols) {  // cells '0' and '1'
    vector<string> grid;
    for (int r = 0; r < rows; r++) grid.push_back(randomString(rng, cols, "01"));
    return grid;
}

vector<vector<int>> randomIntervals(mt19937& rng, int n, int maxStart, int maxLength) {
    vector<vector<int>> intervals;
    for (int i = 0; i < n; i++) {
        int start = pick(rng, 0, maxStart);
        intervals.push_back({start, start + pick(rng, 0, maxLength)});  // start <= end
    }
    return intervals;
}

// Edges (parent, child) of a tree on nodes 0..n-1.
vector<pair<int, int>> randomTree(mt19937& rng, int n) {
    vector<pair<int, int>> edges;
    // each new node hangs under an earlier one, so there is no cycle and nothing is cut off
    for (int child = 1; child < n; child++) edges.push_back({pick(rng, 0, child - 1), child});
    return edges;
}

// m different undirected edges, no self-loops. Needs 0 <= m <= n * (n - 1) / 2, n small.
vector<pair<int, int>> randomGraph(mt19937& rng, int n, int m) {
    set<pair<int, int>> edges;
    while ((int)edges.size() < m) {
        int a = pick(rng, 0, n - 1), b = pick(rng, 0, n - 1);
        if (a != b) edges.insert({min(a, b), max(a, b)});
    }
    return vector<pair<int, int>>(edges.begin(), edges.end());
}

// children[i] = left and right child of node i, or -1. Node 0 is the root. Needs n >= 1.
vector<array<int, 2>> randomBinaryTree(mt19937& rng, int n) {
    vector<array<int, 2>> children(n, {-1, -1});
    vector<pair<int, int>> freePlaces = {{0, 0}, {0, 1}};  // (node, side)
    for (int node = 1; node < n; node++) {
        int chosen = pick(rng, 0, (int)freePlaces.size() - 1);
        auto [parent, side] = freePlaces[chosen];
        freePlaces[chosen] = freePlaces.back();  // this place is now taken
        freePlaces.pop_back();
        children[parent][side] = node;
        freePlaces.push_back({node, 0});
        freePlaces.push_back({node, 1});
    }
    return children;
}

int main() {
    mt19937 rng(7);
    assert(randomArray(rng, 0, 1, 1).empty());
    assert(randomTree(rng, 1).empty());
    assert(randomGraph(rng, 4, 6).size() == 6);  // all 6 pairs of 4 nodes
    for (int round = 0; round < 200; round++) {
        int n = pick(rng, 1, 7);

        vector<int> values = randomArray(rng, n, -3, 3);
        assert((int)values.size() == n);
        for (int value : values) assert(value >= -3 && value <= 3);

        vector<int> order = randomPermutation(rng, n);
        sort(order.begin(), order.end());
        for (int i = 0; i < n; i++) assert(order[i] == i + 1);

        vector<string> grid = randomGrid(rng, 2, n);
        assert(grid.size() == 2 && (int)grid[1].size() == n);
        assert(grid[1].find_first_not_of("01") == string::npos);

        for (const vector<int>& interval : randomIntervals(rng, n, 9, 3)) {
            assert(interval[0] <= interval[1] && interval[1] <= 12);
        }

        vector<pair<int, int>> tree = randomTree(rng, n);
        assert((int)tree.size() == n - 1);
        for (int i = 0; i < n - 1; i++) assert(tree[i].second == i + 1 && tree[i].first <= i);

        int m = pick(rng, 0, n * (n - 1) / 2);
        vector<pair<int, int>> graph = randomGraph(rng, n, m);
        assert((int)graph.size() == m);
        set<pair<int, int>> different(graph.begin(), graph.end());
        assert((int)different.size() == m);
        for (auto [a, b] : graph) assert(0 <= a && a < b && b < n);

        vector<array<int, 2>> children = randomBinaryTree(rng, n);
        vector<int> parents(n, 0);
        for (int node = 0; node < n; node++) {
            for (int child : children[node]) {
                if (child == -1) continue;
                assert(child > node && child < n);
                parents[child]++;
            }
        }
        for (int node = 0; node < n; node++) assert(parents[node] == (node == 0 ? 0 : 1));
    }
    cout << "All tests passed\n";
}
```

## Common pitfalls

1. **Testing only the given example.** It often passes with a bug inside, as `"abcabcbb"` did above. Add the smallest input and one input that attacks your code.
2. **Taking the expected value from the output.** Then the test can never fail. Work it out from the statement.
3. **Tracing what you meant.** You skip the wrong line without seeing it. Read each condition and each index as written.
4. **Testing inputs that the problem forbids.** It costs time. State the promise you rely on, and move on.
5. **Large random inputs first.** The failure is too long to trace, and with a wide value range ties are rare. Start small.
6. **Only one call per object.** Data left in a member or global variable shows up only on the second call. Call your function twice.
7. **Patching the failing input.** A special `if` for `n = 2` hides the cause. Find the wrong rule and fix it.

## Interview questions

<details>
<summary><strong>Q1. How would you test this solution?</strong></summary>

First I trace the given example through the code as written. Then I try the smallest allowed input, an input aimed at the line I trust least, and a special shape such as all equal values or no answer. For the largest input I check the running time and whether any sum or product overflows.

</details>

<details>
<summary><strong>Q2. Which edge cases do you check for an array problem?</strong></summary>

One element, two elements, and an empty array if the limits allow it. Then duplicates, negative values, zeros, sorted and reversed order, and an answer at either end or no answer at all. With the largest values I check whether a sum needs `long long`.

</details>

<details>
<summary><strong>Q3. Your solution gets "Wrong Answer" on a hidden test. What do you do?</strong></summary>

I read the limits again and try the borders by hand. I also check my assumptions, such as sorted input, positive values or a connected graph. If I can run code, I write a brute force and compare both on many small random inputs until one differs. Then I trace that input and fix the cause.

</details>

<details>
<summary><strong>Q4. All your tests pass. Is the code correct?</strong></summary>

Not for certain, because tests cover only some inputs. I also give a reason: for a loop, a fact that stays true on every pass, and for recursion, why the answer is right if the smaller calls are right. The tests then guard against typing mistakes and cases that my reason missed.

</details>

<details>
<summary><strong>Q5. How do you test a function that has many correct answers?</strong></summary>

I write a checker that tests the rules of a valid answer, not one fixed output. For two indices with a target sum, I check that they differ, are in range and add up to the target. When the checker accepts "no answer", I also confirm with a brute force that none exists.

</details>
