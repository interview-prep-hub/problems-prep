# Monotonic Stack

> **Level:** Intermediate · **Priority:** T1 · **Time:** 240 min · **Read first:** [Stack from zero](../03-linked-lists-stacks-queues/05-stack-from-zero.md) · **Next:** [Monotonic queue](13-monotonic-queue.md)

A monotonic stack is a normal stack whose items you keep in sorted order. It answers "what is the nearest bigger (or smaller) item?" for every position in O(n) total time. The same loop solves histogram areas, sums over all subarrays and "smallest string" problems.

## Quick revision

- **Monotonic** means the values in the stack only go one way from bottom to top: they never rise, or they never fall.
- The stack holds items that are **still waiting** for an answer, or that can still be an answer later.
- **Next greater:** for each new item, pop every top that is smaller than it. The new item is their answer. Then push it.
- **Previous greater:** pop every top that is smaller than or equal to the new item. The top that is left is its answer. Then push it.
- For "smaller" instead of "greater", flip the comparison.
- **Strict or not** (`<` or `<=`) decides what happens to equal values. Choose it on purpose.
- Store **indexes**. An index gives you the value, the position and the distance.
- It is **O(n)**: each index is pushed once and popped at most once.
- Items still in the stack at the end have no answer on the right. Give them a default, or add one extra final step that pops everything.
- **Histogram:** when a bar is popped, the current index is its right wall and the new top is its left wall. Width is `right - left - 1`.
- **Sum of subarray minimums:** element `i` is the minimum of `(i - left) * (right - i)` subarrays. Use strictly smaller on one side and smaller or equal on the other.
- **Smallest string:** while the top is larger than the new character and you are still allowed to remove it, pop it.
- **Circular array:** loop `2n` times and use `i % n`.
- Use `long long` for areas and sums over many subarrays.

## How to recognize it

Ask these four questions. If all four answers are yes, think of a monotonic stack.

1. Is the input a sequence whose **order is fixed**, so that you cannot sort it first?
2. For each item, do you need the **nearest** item on one side that is greater or smaller? The question may hide this as "how far can it stretch" or "who blocks whom".
3. Can a new item make some older items **useless for ever**?
4. Do the useless items always sit at the **newest** end, so that nothing has to leave because it is too old?

Some uses do not ask for a nearest item, so question 2 does not fit them: [building the smallest string](#8-removing-items-to-build-the-smallest-string), the widest pair in [P10](#p10-maximum-width-ramp-leetcode-962-medium) and the triple in [P11](#p11-132-pattern-leetcode-456-medium). The signal table below lists them.

The slow solution often looks like this: "for each `i`, walk right (or left) until you find something". That is O(n^2). If `n` is 100,000, you need the stack.

| Words in the problem | What they tell you |
|---|---|
| "next greater", "first warmer day", "first lower price after" | Next greater or next smaller |
| "previous smaller", "span", "consecutive days going back with price at most today" | Previous smaller or previous greater |
| "circular array" with "next greater" | The same loop, run twice around |
| "can see", "view", "blocked by a taller one" | Taller items hide shorter ones, so pop the shorter ones |
| "largest rectangle", "histogram", "all ones rectangle" | For each bar, find the nearest shorter bar on both sides |
| "sum of the minimum (or maximum) of every subarray" | [Count the subarrays each element wins](#7-counting-the-subarrays-an-element-wins) |
| "for every window size k, the best minimum" | Find the widest range where each element is the minimum |
| "remove k digits to make the smallest number" | Greedy removal with a stack |
| "smallest subsequence", "lexicographically smallest, keep the order" | Greedy removal with a rule for when popping is allowed |
| "largest j - i with nums[i] <= nums[j]" | A stack of left candidates, then a scan from the right |
| "132 pattern": `i < j < k` with the largest value in the middle position | Scan from one end and let the stack keep the best candidate |

(**Lexicographically smallest** means first in dictionary order.)

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Maximum or minimum of every window of size k | [Monotonic queue](13-monotonic-queue.md) | Old items also leave because of their age. A stack cannot remove from the old end. |
| Always take the largest of all items so far, and remove it | [Heap](14-top-k-and-heaps.md) | You need the global extreme, not the nearest one by position. |
| The smallest value that is greater than x, among items already seen | [Ordered set](19-ordered-set-patterns.md) | That is nearest by **value**. The stack finds nearest by **position**. |
| Many questions "minimum of `nums[l..r]`" with any l and r | [Sparse table](../12-advanced-data-structures/04-sparse-table-and-rmq.md) | The questions are arbitrary ranges, not one nearest neighbor per item. |
| Brackets, undo, nesting | [Plain stack](../03-linked-lists-stacks-queues/05-stack-from-zero.md) | The newest item matters, but the values need no order. |
| Subarray with a given **sum** | [Prefix sums](06-prefix-sums.md) | A sum depends on every element, not on one smallest or largest element. |
| Longest increasing **subsequence** | [LIS DP](../09-dynamic-programming/06-longest-increasing-subsequence.md) | A popped item may still belong to the best subsequence, so you cannot throw it away. |

## 1. The idea in plain English

Imagine that each day you write the temperature on a paper note. Every note asks one question: "when does a warmer day come?" You keep the open notes in a pile.

A new day arrives. You look at the top note. If today is warmer, that note has its answer, so you remove it. You repeat this until the top note is at least as warm as today. Then you put today's note on top.

Here it is on `[2, 1, 3]`:

```text
read 2    nobody is waiting        stack: 2
read 1    1 is not greater than 2  stack: 2 1
read 3    3 > 1, so 1 -> 3         stack: 2
          3 > 2, so 2 -> 3         stack: (empty)
          push 3                   stack: 3
end       3 never got an answer    3 -> -1
```

The pile is always sorted: the warmest note is at the bottom. You never put a note on top of a colder one, because the new warmer day removes all colder notes first. That sorted order is the word **monotonic**.

## 2. Next greater element, step by step

**Task:** for each element, find the first element to its right that is strictly greater. Use -1 if there is none. On `[4, 2, 1, 5, 3]`:

| i | nums[i] | Popped, and their answer | Stack after, bottom to top (values) |
|---|---|---|---|
| 0 | 4 | none | 4 |
| 1 | 2 | none | 4 2 |
| 2 | 1 | none | 4 2 1 |
| 3 | 5 | 1 -> 5, then 2 -> 5, then 4 -> 5 | 5 |
| 4 | 3 | none | 5 3 |
| end | | 5 and 3 stay: -1 | |

The answer is `[5, 5, 5, -1, -1]`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<int> nextGreaterValues(const vector<int>& nums) {
    int n = nums.size();
    vector<int> answer(n, -1);
    vector<int> waiting;  // indexes with no answer yet; their values never rise from bottom to top
    for (int i = 0; i < n; i++) {
        while (!waiting.empty() && nums[waiting.back()] < nums[i]) {
            answer[waiting.back()] = nums[i];  // the first greater value that top has met
            waiting.pop_back();
        }
        waiting.push_back(i);
    }
    return answer;
}

int main() {
    assert((nextGreaterValues({4, 2, 1, 5, 3}) == vector<int>{5, 5, 5, -1, -1}));
    assert((nextGreaterValues({2, 1, 3}) == vector<int>{3, 3, -1}));
    assert((nextGreaterValues({}) == vector<int>{}));
    assert((nextGreaterValues({7, 7, 8}) == vector<int>{8, 8, -1}));  // equal is not greater
    cout << "All tests passed\n";
}
```

A `vector` works as the stack: `back`, `push_back` and `pop_back`.

## 3. Why it is correct and why it is O(n)

**The stack never rises from bottom to top.** Before you push `nums[i]`, you pop every smaller value.

**The popped answer is the first greater one.** Say index `i` pops index `t`. So `nums[i] > nums[t]`. Could some `m` between `t` and `i` also be greater than `nums[t]`? When `m` arrived, `t` was in the stack. Everything above `t` was at most `nums[t]`, so `m` would have popped all of it, and then `t`. But `t` survived. So no such `m` exists.

**An item left at the end has no answer.** Any greater element on its right would have popped it by the same argument.

**Stopping early is safe.** When the top is not smaller than `nums[i]`, everything below it is at least as large as the top. None of them is smaller than `nums[i]` either.

**It is O(n).** There is a `while` inside a `for`, but count the work per index. Each index is pushed exactly once. It can be popped at most once, because it never comes back. So all the `while` loops together pop at most n times. One `i` may pop many items, but then those items cost nothing later. This is [amortized analysis](../00-start-here/07-amortized-analysis.md): count the total over all steps, not the worst single step.

## 4. The four variants

There are two directions (next, previous) and two orders (greater, smaller). One loop shape gives all four.

| You want, for each `i` | Pop while | When you record the answer |
|---|---|---|
| next strictly greater | `nums[top] < nums[i]` | at the pop: the answer for `top` is `i` |
| next strictly smaller | `nums[top] > nums[i]` | at the pop: the answer for `top` is `i` |
| previous strictly greater | `nums[top] <= nums[i]` | after popping: the answer for `i` is `top` |
| previous strictly smaller | `nums[top] >= nums[i]` | after popping: the answer for `i` is `top` |

How to remember it:

- **Next:** you pop the items that have just **found** their answer.
- **Previous:** you pop the items that **cannot be** the answer for `i`. They cannot help anyone later either. `nums[i]` is closer to every later item, and it is at least as good.

If the problem says "greater **or equal**", move the `=` to the other side. For next greater or equal, pop while `nums[top] <= nums[i]`. For previous greater or equal, pop while `nums[top] < nums[i]`.

On `nums = [3, 1, 4, 1, 5]`, the answers as indexes (-1 means none) are:

| Variant | i=0 | i=1 | i=2 | i=3 | i=4 |
|---|---|---|---|---|---|
| next greater | 2 | 2 | 4 | 4 | -1 |
| next smaller | 1 | -1 | 3 | -1 | -1 |
| previous greater | -1 | 0 | -1 | 2 | -1 |
| previous smaller | -1 | -1 | 1 | -1 | 3 |

The program below writes the loop once. You pass the comparison: `answers(candidate, value)` is true when `candidate` is a valid answer for `value`. It also checks all variants against a slow version on random arrays.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

template <class Compare>
vector<int> nextIndex(const vector<int>& nums, Compare answers) {
    int n = nums.size();
    vector<int> result(n, -1), st;
    for (int i = 0; i < n; i++) {
        while (!st.empty() && answers(nums[i], nums[st.back()])) {
            result[st.back()] = i;  // the top has found its answer
            st.pop_back();
        }
        st.push_back(i);
    }
    return result;
}

template <class Compare>
vector<int> previousIndex(const vector<int>& nums, Compare answers) {
    int n = nums.size();
    vector<int> result(n, -1), st;
    for (int i = 0; i < n; i++) {
        while (!st.empty() && !answers(nums[st.back()], nums[i])) st.pop_back();  // useless
        if (!st.empty()) result[i] = st.back();
        st.push_back(i);
    }
    return result;
}

template <class Compare>
vector<int> slow(const vector<int>& nums, Compare answers, int step) {
    int n = nums.size();
    vector<int> result(n, -1);
    for (int i = 0; i < n; i++)
        for (int j = i + step; j >= 0 && j < n; j += step)
            if (answers(nums[j], nums[i])) { result[i] = j; break; }
    return result;
}

int main() {
    vector<int> nums = {3, 1, 4, 1, 5};
    assert((nextIndex(nums, greater<int>()) == vector<int>{2, 2, 4, 4, -1}));
    assert((nextIndex(nums, less<int>()) == vector<int>{1, -1, 3, -1, -1}));
    assert((previousIndex(nums, greater<int>()) == vector<int>{-1, 0, -1, 2, -1}));
    assert((previousIndex(nums, less<int>()) == vector<int>{-1, -1, 1, -1, 3}));
    assert(nextIndex(vector<int>{}, less<int>()).empty());

    mt19937 rng(7);
    for (int round = 0; round < 2000; round++) {
        vector<int> a(rng() % 9);
        for (int& x : a) x = rng() % 4;  // few distinct values, so ties are common
        auto check = [&](auto answers) {
            assert(nextIndex(a, answers) == slow(a, answers, 1));
            assert(previousIndex(a, answers) == slow(a, answers, -1));
        };
        check(greater<int>());
        check(less<int>());
        check(greater_equal<int>());
        check(less_equal<int>());
    }
    cout << "All tests passed\n";
}
```

You can also find a "next" answer by scanning from right to left. Then it is a "previous" problem in the direction you walk. Both ways are correct.

## 5. Indexes or values

| Store | When | Example |
|---|---|---|
| Indexes (the default) | You need a distance or a width, or must write into `answer[top]` | "how many days until warmer" |
| Values | Only the value matters, or you are building the result | smallest string after removals |
| Pairs of (value, count) | Items arrive one at a time and you do not keep the whole input | stock span |

If you are unsure, store indexes. From an index you get the value with `nums[i]`. You cannot get the index back from a value, especially when values repeat.

## 6. Both walls at once: the histogram

A **histogram** is a row of bars of width 1. You want the largest rectangle that fits inside the bars.

```text
heights = [2, 1, 5, 6, 2, 3]

                   #
                #  #
                #  #
                #  #     #
          #     #  #  #  #
          #  #  #  #  #  #
index     0  1  2  3  4  5
```

A rectangle is limited by its shortest bar. So ask for each bar `i`: "if this bar is the shortest one, how wide can I go?" You can go left and right until you hit a **strictly shorter** bar. Call those two walls `left` and `right`. If there is no shorter bar, use `left = -1` or `right = n`.

The width is `right - left - 1`, because the two walls are not part of the rectangle.

| i | Height | left | right | Width | Area |
|---|---|---|---|---|---|
| 0 | 2 | -1 | 1 | 1 | 2 |
| 1 | 1 | -1 | 6 | 6 | 6 |
| 2 | 5 | 1 | 4 | 2 | 10 |
| 3 | 6 | 2 | 4 | 1 | 6 |
| 4 | 2 | 1 | 6 | 4 | 8 |
| 5 | 3 | 4 | 6 | 1 | 3 |

The largest area is 10.

`left` is the previous smaller index and `right` is the next smaller index. You could compute them with two passes. You can also get both in **one** pass. Keep a stack whose heights rise from bottom to top. When bar `i` pops bar `t`:

- `i` is the first bar on the right that is not taller than `t`: the right wall. If it has the same height, `t` gets a width that is too small. The last of these equal bars (with no shorter bar between them) gets the full width, so the maximum is still right.
- The item now on top is the nearest strictly shorter bar on the left of `t`: the left wall. This holds when equal heights are popped too.

[P15](#p15-largest-rectangle-in-histogram-leetcode-84-hard) writes this loop.

## 7. Counting the subarrays an element wins

**Task:** add up the minimum of every subarray. (A **subarray** is a part of an array with no gaps.) There are about n^2 / 2 subarrays, so do not list them. Ask instead: "for how many subarrays is `arr[i]` the minimum?" Then add `arr[i]` times that count. This is the [contribution technique](18-contribution-technique.md).

Element `i` stays the minimum while the subarray does not reach a smaller value. So its walls `left` and `right` are the indexes of the nearest smaller value on each side (-1 or `n` if there is none):

```text
arr = [3, 1, 2, 4]       take i = 1, value 1:  left = -1, right = 4

start can be  0 or 1          i - left  = 2 choices
end can be    1, 2 or 3       right - i = 3 choices
subarrays                     2 * 3     = 6
```

| i | Value | left | right | Count `(i - left) * (right - i)` | Value * count |
|---|---|---|---|---|---|
| 0 | 3 | -1 | 1 | 1 | 3 |
| 1 | 1 | -1 | 4 | 6 | 6 |
| 2 | 2 | 1 | 4 | 2 | 4 |
| 3 | 4 | 2 | 4 | 1 | 4 |

The counts add to 10, which is every subarray of 4 elements. The sum is 3 + 6 + 4 + 4 = 17.

### Ties: one side strict, the other not

Equal values need care. `[2, 2]` has 3 subarrays, and each must be counted exactly once.

| A wall is | Index 0 counts | Index 1 counts | Total | Result |
|---|---|---|---|---|
| only a strictly smaller value, on both sides | 2 | 2 | 4 | `[2, 2]` counted twice |
| a smaller or equal value, on both sides | 1 | 1 | 2 | `[2, 2]` never counted |
| strictly smaller on the left, smaller or equal on the right | 1 | 2 | 3 | correct |

The third rule gives every subarray exactly one owner: the **last** copy of its minimum. The last copy has no equal value to its right inside the subarray, so the subarray stays between its walls. Every earlier copy has an equal value to its right. That value is its right wall, so the subarray crosses the wall. The mirror rule (the first copy owns) also works.

The one-pass loop gives the third rule for free, if you pop while `arr[top] >= arr[i]`:

```cpp snippet
while (!st.empty() && (i == n || arr[st.back()] >= arr[i])) {
    int mid = st.back();
    st.pop_back();
    int left = st.empty() ? -1 : st.back();  // strictly smaller
    // i is the right wall of mid: the first value on the right that is smaller or equal
    total += (long long)arr[mid] * (mid - left) * (i - mid);
}
```

The extra step `i == n` pops everything that is still waiting.

## 8. Removing items to build the smallest string

**Task:** remove one digit from `1352` so that the number is as small as possible.

All results have three digits, so the leftmost digit that differs decides which one is smaller. Walk from the left. At `1 3 5` the digits only rise. At `2` you see a fall: `5 > 2`. Remove the `5`, so that `2` moves into its place. The result is `132`.

This is a **greedy** method: you make the best choice for the front first, and you never undo it. What stays is a **subsequence**: the original characters with some deleted, in the same order.

With k removals, do the same with a stack. Read the next digit. While you still have removals and the top is **larger**, pop it. Then push the digit. The stack is the best prefix you can build so far.

Why popping is right: the answer has `n - k` digits. Its first digit must come from the first `k + 1` digits, because enough digits must remain after it. The best choice is the smallest of them, and the leftmost copy if it repeats. The stack does exactly this: that digit pops every larger digit before it. No later digit among those `k + 1` is smaller, and a digit after them would need more than `k` removals to reach it. The same argument then applies to the second digit, and so on.

The main difference between these problems is **when popping is allowed**:

| Problem | You may pop the top when |
|---|---|
| Remove k digits | removals are left |
| Remove duplicate letters | the same letter appears again later |
| Best subsequence of length m | enough characters remain to still reach length m |

## 9. Solved problems

### P1. Final Prices With a Special Discount in a Shop ([LeetCode 1475](https://leetcode.com/problems/final-prices-with-a-special-discount-in-a-shop/), Easy)

**Problem:** Item `i` gets a discount equal to the price of the first later item `j` with `prices[j] <= prices[i]`. If there is no such item, it gets no discount. Return all final prices.

**Example:** `[8, 4, 6, 2, 3]` gives `[4, 2, 4, 2, 3]`. The first item costs 8 - 4.

**Pattern:** Monotonic stack

**How to recognize it:** "The smallest index `j > i` with `prices[j] <= prices[i]`" is the definition of next smaller or equal.

**Brute force:** For each item, walk right until a price is low enough. O(n^2) time.

**Key idea:** Keep the items that still wait for a discount. A new price pops every waiting price that is greater than or equal to it.

**Dry run:**

| i | Price | Popped, and its final price | Waiting prices after |
|---|---|---|---|
| 0 | 8 | none | 8 |
| 1 | 4 | 8 -> 4 | 4 |
| 2 | 6 | none | 4 6 |
| 3 | 2 | 6 -> 4, then 4 -> 2 | 2 |
| 4 | 3 | none | 2 3 |

The items priced 2 and 3 keep their full price.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> finalPrices(vector<int>& prices) {
        vector<int> answer = prices;  // default: no discount
        vector<int> waiting;
        for (int i = 0; i < (int)prices.size(); i++) {
            while (!waiting.empty() && prices[waiting.back()] >= prices[i]) {
                answer[waiting.back()] -= prices[i];
                waiting.pop_back();
            }
            waiting.push_back(i);
        }
        return answer;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> p) { return solution.finalPrices(p); };
    assert((run({8, 4, 6, 2, 3}) == vector<int>{4, 2, 4, 2, 3}));
    assert((run({1, 2, 3}) == vector<int>{1, 2, 3}));            // never a discount
    assert((run({10, 1, 1, 6}) == vector<int>{9, 0, 1, 6}));     // an equal price counts
    assert((run({5}) == vector<int>{5}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each index is pushed once and popped at most once. O(n) space for the stack and the answer.

### P2. Next Greater Element I ([LeetCode 496](https://leetcode.com/problems/next-greater-element-i/), Easy)

**Problem:** `nums2` has distinct values, and `nums1` is a subset of it. For each value of `nums1`, find the first greater value to its right in `nums2`, or -1.

**Example:** `nums1 = [4, 1, 2]`, `nums2 = [1, 3, 4, 2]` gives `[-1, 3, -1]`. In `nums2`, the first value after 1 that beats it is 3.

**Pattern:** Monotonic stack, Hash map lookup

**How to recognize it:** "Next greater" is in the title. Values are distinct, so a value alone identifies a position.

**Brute force:** For each query, find the value in `nums2` and walk right. O(n * m) time for n queries and m values.

**Key idea:** Solve all of `nums2` once with a stack of values. Save each answer in a hash map. Then every query is one lookup.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> nextGreaterElement(vector<int>& nums1, vector<int>& nums2) {
        unordered_map<int, int> nextGreater;
        vector<int> waiting;  // values, because they are distinct
        for (int value : nums2) {
            while (!waiting.empty() && waiting.back() < value) {
                nextGreater[waiting.back()] = value;
                waiting.pop_back();
            }
            waiting.push_back(value);
        }
        vector<int> answer;
        for (int value : nums1) {
            auto found = nextGreater.find(value);
            answer.push_back(found == nextGreater.end() ? -1 : found->second);
        }
        return answer;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> a, vector<int> b) { return solution.nextGreaterElement(a, b); };
    assert((run({4, 1, 2}, {1, 3, 4, 2}) == vector<int>{-1, 3, -1}));
    assert((run({2, 4}, {1, 2, 3, 4}) == vector<int>{3, -1}));
    assert((run({5}, {5}) == vector<int>{-1}));
    assert((run({1, 3}, {3, 2, 1, 4}) == vector<int>{4, 4}));  // far away answers
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + m) time on average, because of the hash map. O(m) extra space for the stack and the map.

### P3. Daily Temperatures ([LeetCode 739](https://leetcode.com/problems/daily-temperatures/), Medium)

**Problem:** For each day, find how many days you wait for a strictly warmer temperature. Write 0 if it never comes.

**Example:** `[73, 74, 75, 71, 69, 72, 76, 73]` gives `[1, 1, 4, 2, 1, 1, 0, 0]`. Day 2 (75) waits until day 6 (76).

**Pattern:** Monotonic stack

**How to recognize it:** "Wait for a warmer day" is next greater. The answer is a distance, so the stack must hold indexes.

**Brute force:** Walk forward from every day. O(n^2) time, and `n` can be 100,000.

**Key idea:** When day `i` pops day `t`, the wait of day `t` is `i - t`.

**Dry run:**

| i | Temp | Popped days, with waits | Stack after (day:temp) |
|---|---|---|---|
| 0 | 73 | none | 0:73 |
| 1 | 74 | day 0: 1 | 1:74 |
| 2 | 75 | day 1: 1 | 2:75 |
| 3 | 71 | none | 2:75 3:71 |
| 4 | 69 | none | 2:75 3:71 4:69 |
| 5 | 72 | day 4: 1, day 3: 2 | 2:75 5:72 |
| 6 | 76 | day 5: 1, day 2: 4 | 6:76 |
| 7 | 73 | none | 6:76 7:73 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> dailyTemperatures(vector<int>& temperatures) {
        int n = temperatures.size();
        vector<int> wait(n, 0);  // 0 stays for days that are never beaten
        vector<int> st;
        for (int i = 0; i < n; i++) {
            while (!st.empty() && temperatures[st.back()] < temperatures[i]) {
                wait[st.back()] = i - st.back();
                st.pop_back();
            }
            st.push_back(i);
        }
        return wait;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> t) { return solution.dailyTemperatures(t); };
    assert((run({73, 74, 75, 71, 69, 72, 76, 73}) == vector<int>{1, 1, 4, 2, 1, 1, 0, 0}));
    assert((run({90, 60, 30}) == vector<int>{0, 0, 0}));
    assert((run({50, 50, 51}) == vector<int>{2, 1, 0}));  // equal is not warmer
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, since each day is pushed and popped at most once. O(n) space.

**Follow-up:** "Can you use only O(1) extra space besides the answer?" Fill the answer from right to left. The last day stays 0. For each earlier day `i`, start at `j = i + 1`. While day `j` is not warmer than day `i`, jump to `j + wait[j]`. If `wait[j]` is 0, there is no warmer day. The jumps skip the same days that the stack would pop.

### P4. Next Greater Node In Linked List ([LeetCode 1019](https://leetcode.com/problems/next-greater-node-in-linked-list/), Medium)

**Problem:** For each node of a linked list, find the value of the first later node that is strictly larger, or 0. Return the answers as an array.

**Example:** `2 -> 7 -> 4 -> 3 -> 5` gives `[7, 0, 5, 5, 0]`. Both 4 and 3 wait for the 5.

**Pattern:** Monotonic stack, Linked list manipulation

**How to recognize it:** Next greater again. A list gives you no indexes and no length, only one walk forward.

**Brute force:** From every node, walk to the end. O(n^2) time.

**Key idea:** Build the indexes yourself. As you walk, save each value in an array and add a default answer of 0. Then the usual loop works.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;
    ListNode(int x) : val(x), next(nullptr) {}
};

class Solution {
public:
    vector<int> nextLargerNodes(ListNode* head) {
        vector<int> values, answer, st;
        for (ListNode* node = head; node != nullptr; node = node->next) {
            while (!st.empty() && values[st.back()] < node->val) {
                answer[st.back()] = node->val;
                st.pop_back();
            }
            st.push_back(values.size());  // the index this node is about to get
            values.push_back(node->val);
            answer.push_back(0);
        }
        return answer;
    }
};

vector<int> run(const vector<int>& values) {
    vector<ListNode> nodes(values.begin(), values.end());  // the vector owns the nodes
    for (int i = 0; i + 1 < (int)nodes.size(); i++) nodes[i].next = &nodes[i + 1];
    return Solution().nextLargerNodes(nodes.empty() ? nullptr : &nodes[0]);
}

int main() {
    assert((run({2, 7, 4, 3, 5}) == vector<int>{7, 0, 5, 5, 0}));
    assert((run({2, 1, 5}) == vector<int>{5, 5, 0}));
    assert((run({4}) == vector<int>{0}));
    assert((run({3, 3}) == vector<int>{0, 0}));  // equal is not larger
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time for one walk with amortized O(1) work per node. O(n) space.

### P5. Next Greater Element II ([LeetCode 503](https://leetcode.com/problems/next-greater-element-ii/), Medium)

**Problem:** The array is circular: after the last element comes the first. For each element, find the first greater value going forward, or -1.

**Example:** `[1, 2, 1]` gives `[2, -1, 2]`. The last 1 wraps around and finds the 2.

**Pattern:** Monotonic stack, Circular array by doubling

**How to recognize it:** "Circular" together with "next greater".

**Brute force:** From each element, walk up to `n - 1` steps around the circle. O(n^2) time.

**Key idea:** Walk `2n` steps and read `nums[i % n]`. Push indexes only in the first round. The second round only gives waiting items a chance to see the elements before them. Two rounds are enough, because each element has only `n - 1` others after it on the circle.

**Dry run:**

| i | i % n | Value | Action | Stack after (indexes) | Answer |
|---|---|---|---|---|---|
| 0 | 0 | 1 | push 0 | 0 | `[-1, -1, -1]` |
| 1 | 1 | 2 | pop 0, push 1 | 1 | `[2, -1, -1]` |
| 2 | 2 | 1 | push 2 | 1 2 | `[2, -1, -1]` |
| 3 | 0 | 1 | nothing to pop | 1 2 | `[2, -1, -1]` |
| 4 | 1 | 2 | pop 2 | 1 | `[2, -1, 2]` |
| 5 | 2 | 1 | nothing to pop | 1 | `[2, -1, 2]` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> nextGreaterElements(vector<int>& nums) {
        int n = nums.size();
        vector<int> answer(n, -1), st;
        for (int i = 0; i < 2 * n; i++) {
            int value = nums[i % n];
            while (!st.empty() && nums[st.back()] < value) {
                answer[st.back()] = value;
                st.pop_back();
            }
            if (i < n) st.push_back(i);  // every index waits only once
        }
        return answer;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> a) { return solution.nextGreaterElements(a); };
    assert((run({1, 2, 1}) == vector<int>{2, -1, 2}));
    assert((run({1, 2, 3, 4, 3}) == vector<int>{2, 3, 4, -1, 4}));
    assert((run({5, 5}) == vector<int>{-1, -1}));        // every copy of the maximum
    assert((run({3, 1, 2}) == vector<int>{-1, 2, 3}));   // the 2 wraps around to 3
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, with `2n` steps and at most `n` pushes and pops. O(n) space.

### P6. Buildings With an Ocean View ([LeetCode 1762](https://leetcode.com/problems/buildings-with-an-ocean-view/), Medium, Premium)

**Problem:** Buildings stand in a line, and the ocean is on the right. A building sees it if all buildings to its right are strictly shorter. Return the indexes of those buildings in increasing order.

**Example:** `[4, 2, 3, 1]` gives `[0, 2, 3]`. Building 1 is hidden behind the building of height 3.

**Pattern:** Monotonic stack

**How to recognize it:** "Has a view" means no later item is greater or equal. Taller items hide shorter ones.

**Brute force:** For each building, check every building to its right. O(n^2) time.

**Key idea:** A new building pops every building that is not taller than it, because it blocks their view. The ones that survive to the end are the answer, already in index order.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> findBuildings(vector<int>& heights) {
        vector<int> st;  // indexes that still see the ocean, heights strictly falling
        for (int i = 0; i < (int)heights.size(); i++) {
            while (!st.empty() && heights[st.back()] <= heights[i]) st.pop_back();
            st.push_back(i);
        }
        return st;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> h) { return solution.findBuildings(h); };
    assert((run({4, 2, 3, 1}) == vector<int>{0, 2, 3}));
    assert((run({4, 3, 2, 1}) == vector<int>{0, 1, 2, 3}));
    assert((run({1, 3, 2, 4}) == vector<int>{3}));
    assert((run({2, 2, 2}) == vector<int>{2}));  // an equal height blocks the view
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each index is pushed and popped at most once. O(n) space, and the stack itself is the answer.

**Follow-up:** "Can you do it without popping?" Scan from the right and keep the tallest height so far. Take a building if it beats that height, then reverse the list. If buildings arrive one at a time from the left, you need the stack version.

### P7. Online Stock Span ([LeetCode 901](https://leetcode.com/problems/online-stock-span/), Medium)

**Problem:** Prices arrive one day at a time. `next(price)` returns the **span**: the number of days in a row, ending today, with a price at most today's price.

**Example:** the prices `100, 80, 60, 70, 60, 75, 85` give the spans `1, 1, 1, 2, 1, 4, 6`.

**Pattern:** Monotonic stack, Design: data structure

**How to recognize it:** The span reaches back to the **previous strictly greater** price. The input is a stream, so you cannot look ahead.

**Brute force:** Store all prices and walk back on every call. O(n) per call, O(n^2) in total.

**Key idea:** Store pairs of (price, span). If today's price is at least the top price, today's span swallows the whole span of the top. Those days can never stop a later walk, because today is at least as high.

**Dry run:**

| Price | Popped (price, span) | Span returned | Stack after |
|---|---|---|---|
| 100 | none | 1 | (100,1) |
| 80 | none | 1 | (100,1) (80,1) |
| 60 | none | 1 | (100,1) (80,1) (60,1) |
| 70 | (60,1) | 2 | (100,1) (80,1) (70,2) |
| 60 | none | 1 | (100,1) (80,1) (70,2) (60,1) |
| 75 | (60,1), (70,2) | 4 | (100,1) (80,1) (75,4) |
| 85 | (75,4), (80,1) | 6 | (100,1) (85,6) |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class StockSpanner {
    vector<pair<int, int>> st;  // (price, span), prices strictly falling
public:
    StockSpanner() {}

    int next(int price) {
        int span = 1;
        while (!st.empty() && st.back().first <= price) {
            span += st.back().second;  // all those days are also at most today's price
            st.pop_back();
        }
        st.push_back({price, span});
        return span;
    }
};

int main() {
    StockSpanner spanner;
    vector<int> prices = {100, 80, 60, 70, 60, 75, 85};
    vector<int> spans = {1, 1, 1, 2, 1, 4, 6};
    for (int i = 0; i < (int)prices.size(); i++) assert(spanner.next(prices[i]) == spans[i]);

    StockSpanner flat;
    assert(flat.next(5) == 1);
    assert(flat.next(5) == 2);  // equal prices count
    assert(flat.next(4) == 1);
    assert(flat.next(9) == 4);
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) amortized time per call. One call can pop many pairs, but each pair is popped only once. O(n) space after n calls.

### P8. Remove K Digits ([LeetCode 402](https://leetcode.com/problems/remove-k-digits/), Medium)

**Problem:** `num` is a non-negative integer written as a string. Remove exactly `k` digits (`1 <= k <= length`) so that the remaining number is as small as possible.

**Example:** `num = "1432219"`, `k = 3` gives `"1219"`.

**Pattern:** Monotonic stack, Greedy

**How to recognize it:** "Remove k", "smallest", and the remaining digits keep their order.

**Brute force:** Try every choice of `k` digits to remove. When `k` is near half the length, the number of choices grows exponentially.

**Key idea:** Use the rule from [section 8](#8-removing-items-to-build-the-smallest-string): pop a larger top while removals are left. Then clean up. If removals remain, cut from the end, where the largest digits are. Drop leading zeros. An empty result is `"0"`.

**Dry run:**

| Digit | Popped | k left | Stack after |
|---|---|---|---|
| 1 | none | 3 | `1` |
| 4 | none | 3 | `14` |
| 3 | 4 | 2 | `13` |
| 2 | 3 | 1 | `12` |
| 2 | none, 2 is not larger than 2 | 1 | `122` |
| 1 | 2 | 0 | `121` |
| 9 | none | 0 | `1219` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    string removeKdigits(string num, int k) {
        string kept;  // a string works as a stack of characters
        for (char digit : num) {
            while (k > 0 && !kept.empty() && kept.back() > digit) {
                kept.pop_back();
                k--;
            }
            kept.push_back(digit);
        }
        kept.resize(kept.size() - k);  // kept never falls now, so the end is the worst
        size_t start = kept.find_first_not_of('0');
        return start == string::npos ? "0" : kept.substr(start);
    }
};

int main() {
    Solution solution;
    assert(solution.removeKdigits("1432219", 3) == "1219");
    assert(solution.removeKdigits("10200", 1) == "200");  // leading zero disappears
    assert(solution.removeKdigits("10", 2) == "0");       // nothing left
    assert(solution.removeKdigits("12345", 2) == "123");  // rising digits: cut the end
    assert(solution.removeKdigits("112", 1) == "11");
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, since each digit is pushed and popped at most once. O(n) space.

**Edge cases:** `k` equal to the length, zeros after the first removal, and a string that never falls, such as `"1111"`.

### P9. Remove Duplicate Letters ([LeetCode 316](https://leetcode.com/problems/remove-duplicate-letters/), Medium)

**Problem:** Delete letters from `s` so that every different letter stays exactly once. Return the lexicographically smallest result. The kept letters stay in their original order.

**Example:** `"cbacdcbc"` gives `"acdb"`.

**Pattern:** Monotonic stack, Greedy

**How to recognize it:** "Smallest", "keep the relative order", and a rule about what must remain.

**Brute force:** Try every subsequence that has each letter once. Exponential time.

**Key idea:** Pop a larger top only if that letter **appears again later**. So record the last index of each letter. Also, if the current letter is already in the stack, skip it. If a letter sits just above the old copy, it is larger (otherwise it would have popped the old copy). Moving to the new copy would put that larger letter earlier.

**Dry run:** last indexes: `a` = 2, `b` = 6, `c` = 7, `d` = 4.

| i | Letter | Action | Stack after |
|---|---|---|---|
| 0 | c | push | `c` |
| 1 | b | pop c (comes again at 7), push | `b` |
| 2 | a | pop b (comes again at 6), push | `a` |
| 3 | c | push | `ac` |
| 4 | d | push | `acd` |
| 5 | c | already in the stack, skip | `acd` |
| 6 | b | d is larger, but its last index 4 has passed. Push | `acdb` |
| 7 | c | already in the stack, skip | `acdb` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    string removeDuplicateLetters(string s) {
        vector<int> last(26, -1);
        for (int i = 0; i < (int)s.size(); i++) last[s[i] - 'a'] = i;
        vector<bool> used(26, false);  // is the letter in the stack now?
        string st;
        for (int i = 0; i < (int)s.size(); i++) {
            char c = s[i];
            if (used[c - 'a']) continue;
            while (!st.empty() && st.back() > c && last[st.back() - 'a'] > i) {
                used[st.back() - 'a'] = false;  // safe: we can take it again later
                st.pop_back();
            }
            st.push_back(c);
            used[c - 'a'] = true;
        }
        return st;
    }
};

int main() {
    Solution solution;
    assert(solution.removeDuplicateLetters("cbacdcbc") == "acdb");
    assert(solution.removeDuplicateLetters("bcabc") == "abc");
    assert(solution.removeDuplicateLetters("a") == "a");
    assert(solution.removeDuplicateLetters("ceac") == "cea");    // e cannot be popped
    assert(solution.removeDuplicateLetters("bbcaac") == "bac");  // b cannot move after a
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each index is pushed and popped at most once. O(1) extra space, because the stack holds at most 26 letters.

### P10. Maximum Width Ramp ([LeetCode 962](https://leetcode.com/problems/maximum-width-ramp/), Medium)

**Problem:** A ramp is a pair `i < j` with `nums[i] <= nums[j]`. Return the largest width `j - i`, or 0 if there is no ramp.

**Example:** `[6, 0, 8, 2, 1, 5]` gives `4`, from `i = 1` (value 0) and `j = 5` (value 5).

**Pattern:** Monotonic stack

**How to recognize it:** A pair with an order between the values, and you want them **far** apart. This is not "nearest", so the stack is used in a new way.

**Brute force:** Check every pair. O(n^2) time.

**Key idea:** Index `i` is a useful left end only if `nums[i]` is smaller than everything before it. Otherwise an earlier index works for the same `j` and is wider. Push those indexes, so their values fall. Then scan `j` from the right. While `nums[top] <= nums[j]`, record `j - top` and pop. A later step has a smaller `j`, so it cannot give that `top` a wider ramp. Stop when the top is larger than `nums[j]`, because everything below it is even larger.

**Dry run:** the first pass leaves the stack with indexes 0 (value 6) and 1 (value 0).

| j | nums[j] | Popped, with width | Best | Stack after |
|---|---|---|---|---|
| 5 | 5 | index 1: 4 | 4 | 0 |
| 4 | 1 | none | 4 | 0 |
| 3 | 2 | none | 4 | 0 |
| 2 | 8 | index 0: 2 | 4 | empty |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxWidthRamp(vector<int>& nums) {
        int n = nums.size();
        vector<int> st;  // possible left ends, values strictly falling
        for (int i = 0; i < n; i++)
            if (st.empty() || nums[i] < nums[st.back()]) st.push_back(i);
        int best = 0;
        for (int j = n - 1; j >= 0; j--) {
            while (!st.empty() && nums[st.back()] <= nums[j]) {
                best = max(best, j - st.back());  // the widest ramp for this left end
                st.pop_back();
            }
        }
        return best;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> a) { return solution.maxWidthRamp(a); };
    assert(run({6, 0, 8, 2, 1, 5}) == 4);
    assert(run({9, 8, 1, 0, 1, 9, 4, 0, 4, 1}) == 7);
    assert(run({3, 2, 1}) == 0);  // no ramp
    assert(run({1, 1}) == 1);     // equal values form a ramp
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time for two passes. Each index is pushed and popped at most once. O(n) space.

### P11. 132 Pattern ([LeetCode 456](https://leetcode.com/problems/132-pattern/), Medium)

**Problem:** Return true if there are indexes `i < j < k` with `nums[i] < nums[k] < nums[j]`.

**Example:** `[3, 5, 0, 3, 4]` gives `true`, from the values 3, 5, 4.

**Pattern:** Monotonic stack

**How to recognize it:** Three positions in a fixed order, with a fixed order between their values. Only yes or no is asked.

**Brute force:** Try all triples. O(n^3) time. Tracking the smallest value on the left gives O(n^2), still slow for 200,000 elements.

**Key idea:** Scan from the right. Keep `third`: the best `nums[k]` found so far, meaning the largest scanned value that has a larger scanned value to its left. A larger `third` is easier for `nums[i]` to stay under. The stack holds candidates. When `nums[i]` pops a smaller value, that value becomes `third`, and `nums[i]` plays `nums[j]`. So a later `nums[i] < third` is a real triple.

**Dry run:**

| i | nums[i] | nums[i] < third? | Popped | third | Stack after |
|---|---|---|---|---|---|
| 4 | 4 | no third yet | none | none | 4 |
| 3 | 3 | no third yet | none | none | 4 3 |
| 2 | 0 | no third yet | none | none | 4 3 0 |
| 1 | 5 | no third yet | 0, 3, 4 | 4 | 5 |
| 0 | 3 | yes, 3 < 4 | | | return true |

**Why nothing is missed:** suppose a triple `i, j, k` exists. When the scan handles `j`, either `nums[k]` was popped already, or `nums[j]` pops it now, because everything above it is not larger than it. And `third` never falls: after it is set, a value below it returns true before it is pushed. So at index `i`, `third >= nums[k] > nums[i]`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool find132pattern(vector<int>& nums) {
        int third = INT_MIN;  // no value is below this, so it means "none yet"
        vector<int> st;
        for (int i = (int)nums.size() - 1; i >= 0; i--) {
            if (nums[i] < third) return true;
            while (!st.empty() && st.back() < nums[i]) {
                third = st.back();  // nums[i] is the larger value before it
                st.pop_back();
            }
            st.push_back(nums[i]);
        }
        return false;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> a) { return solution.find132pattern(a); };
    assert(run({3, 5, 0, 3, 4}));
    assert(run({3, 1, 4, 2}));
    assert(run({-1, 3, 2, 0}));
    assert(!run({1, 2, 3, 4}));
    assert(!run({1, 3, 3}));  // the inequalities are strict
    assert(!run({7}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each element is pushed and popped at most once. O(n) space.

### P12. Sum of Subarray Minimums ([LeetCode 907](https://leetcode.com/problems/sum-of-subarray-minimums/), Medium)

**Problem:** Add up the minimum of every subarray of `arr`. Return the sum modulo 10^9 + 7.

**Example:** `[2, 1, 3, 1]` gives `13`. Only `[2]` and `[3]` have a minimum above 1. The other eight subarrays give 1 each, so the sum is 2 + 3 + 8.

**Pattern:** Contribution technique, Monotonic stack

**How to recognize it:** "The sum of the minimum over all subarrays." One total over about n^2 / 2 groups.

**Brute force:** Fix each start, extend to the right and keep a running minimum. O(n^2) time, which is slow for long arrays.

**Key idea:** Use [section 7](#7-counting-the-subarrays-an-element-wins). Pop while the top is greater than or equal to the current value. At that moment you know both walls of the popped element.

**Dry run:**

| i | Popped index (value) | left | right | Count | Adds | Total |
|---|---|---|---|---|---|---|
| 1 | 0 (2) | -1 | 1 | 1 | 2 | 2 |
| 3 | 2 (3) | 1 | 3 | 1 | 3 | 5 |
| 3 | 1 (1) | -1 | 3 | 4 | 4 | 9 |
| 4, the end | 3 (1) | -1 | 4 | 4 | 4 | 13 |

The two 1s split the subarrays between them, 4 and 4, with no double count.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int sumSubarrayMins(vector<int>& arr) {
        int n = arr.size();
        long long total = 0;
        vector<int> st;
        for (int i = 0; i <= n; i++) {  // i == n is the extra step that empties the stack
            while (!st.empty() && (i == n || arr[st.back()] >= arr[i])) {
                int mid = st.back();
                st.pop_back();
                int left = st.empty() ? -1 : st.back();
                total += (long long)arr[mid] * (mid - left) * (i - mid);
            }
            st.push_back(i);
        }
        return total % 1000000007;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> a) { return solution.sumSubarrayMins(a); };
    assert(run({2, 1, 3, 1}) == 13);
    assert(run({3, 1, 2, 4}) == 17);
    assert(run({11, 81, 94, 43, 3}) == 444);
    assert(run({2, 2}) == 6);  // three subarrays, each counted once
    assert(run(vector<int>(30000, 30000)) == 449905500);  // 13,500,450,000,000 before the modulo
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, since each index is pushed and popped at most once. O(n) space. With the LeetCode limits (30,000 elements, values up to 30,000), the total fits in `long long`, so one modulo at the end is enough.

**Follow-up:** "Can you see it as DP?" Let `dp[i]` be the sum of minimums of the subarrays ending at `i`. With `p` the previous smaller or equal index, `dp[i] = dp[p] + arr[i] * (i - p)`, where `dp[-1] = 0`.

### P13. Sum of Subarray Ranges ([LeetCode 2104](https://leetcode.com/problems/sum-of-subarray-ranges/), Medium)

**Problem:** The **range** of a subarray is its largest value minus its smallest. Add up the ranges of all subarrays.

**Example:** `[1, 3, 3]` gives `4`. The maximums add to 16 and the minimums add to 12.

**Pattern:** Contribution technique, Monotonic stack

**How to recognize it:** A sum over all subarrays of an expression made from the maximum and the minimum.

**Brute force:** Extend each start and keep both extremes. O(n^2) time. It passes at the limit of 1,000 elements, but the follow-up asks for O(n).

**Key idea:** The sum of `max - min` equals the sum of all maximums minus the sum of all minimums. So solve them separately. You do not even need a second loop: if you negate every value, the maximum becomes the minimum with a minus sign. So `sumOfMax(nums) = -sumOfMin(negated)`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    long long sumOfMinimums(const vector<int>& a) {
        int n = a.size();
        long long total = 0;
        vector<int> st;
        for (int i = 0; i <= n; i++) {
            while (!st.empty() && (i == n || a[st.back()] >= a[i])) {
                int mid = st.back();
                st.pop_back();
                int left = st.empty() ? -1 : st.back();
                total += (long long)a[mid] * (mid - left) * (i - mid);
            }
            st.push_back(i);
        }
        return total;
    }

public:
    long long subArrayRanges(vector<int>& nums) {
        vector<int> negated;
        for (int x : nums) negated.push_back(-x);  // safe: values are within 10^9
        return -sumOfMinimums(negated) - sumOfMinimums(nums);
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> a) { return solution.subArrayRanges(a); };
    assert(run({1, 3, 3}) == 4);
    assert(run({1, 2, 3}) == 4);
    assert(run({4, -2, -3, 4, 1}) == 59);
    assert(run({7}) == 0);
    assert(run({-1000000000, 1000000000}) == 2000000000LL);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time for two linear passes. O(n) space.

### P14. Maximum of Minimum Values in All Subarrays ([LeetCode 1950](https://leetcode.com/problems/maximum-of-minimum-values-in-all-subarrays/), Medium, Premium)

**Problem:** For every size `k` from 1 to `n`, take the minimum of each subarray of size `k`, and report the largest of those minimums. Values are 0 or more.

**Example:** `[4, 5, 1, 3, 2]` gives `[5, 4, 1, 1, 1]`. For size 2, the best subarray is `[4, 5]` with minimum 4.

**Pattern:** Monotonic stack

**How to recognize it:** Minimums of subarrays, asked for **all** sizes. A [monotonic queue](13-monotonic-queue.md) handles one size in O(n), so all sizes would cost O(n^2).

**Brute force:** Check every subarray with a running minimum. O(n^2) time, and `n` can be 100,000.

**Key idea:** Flip the question. Each element is the minimum of a widest range of length `right - left - 1`. So size `length` can reach at least that value. Smaller sizes can too, because you can shrink the range around the element. So record at the exact length, then carry values from large sizes down to small ones. Nothing better is missed: the minimum of the best window of size `k` has a widest range that contains that window, so its length is at least `k`.

**Dry run:**

| Value | Widest range where it is a minimum | Length |
|---|---|---|
| 4 | `[4, 5]` | 2 |
| 5 | `[5]` | 1 |
| 1 | the whole array | 5 |
| 3 | `[3]` | 1 |
| 2 | `[3, 2]` | 2 |

Best per exact length 1 to 5: `[5, 4, 0, 0, 1]`. After carrying down: `[5, 4, 1, 1, 1]`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> findMaximums(vector<int>& nums) {
        int n = nums.size();
        vector<int> best(n, 0), st;  // best[k - 1] is the answer for size k
        for (int i = 0; i <= n; i++) {
            while (!st.empty() && (i == n || nums[st.back()] >= nums[i])) {
                int mid = st.back();
                st.pop_back();
                int left = st.empty() ? -1 : st.back();
                int length = i - left - 1;
                best[length - 1] = max(best[length - 1], nums[mid]);
            }
            st.push_back(i);
        }
        for (int k = n - 2; k >= 0; k--) best[k] = max(best[k], best[k + 1]);
        return best;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> a) { return solution.findMaximums(a); };
    assert((run({4, 5, 1, 3, 2}) == vector<int>{5, 4, 1, 1, 1}));
    assert((run({0, 1, 2, 4}) == vector<int>{4, 2, 1, 0}));
    assert((run({10, 20, 50, 10}) == vector<int>{50, 20, 10, 10}));  // equal values
    assert((run({7}) == vector<int>{7}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time for the stack pass and the carry pass. O(n) space.

**Edge cases:** equal values. An earlier copy gets a range that is too short, but the last copy gets the full one, and `max` keeps the right result.

### P15. Largest Rectangle in Histogram ([LeetCode 84](https://leetcode.com/problems/largest-rectangle-in-histogram/), Hard)

**Problem:** Given the heights of bars of width 1, return the area of the largest rectangle inside the histogram.

**Example:** `[2, 1, 5, 6, 2, 3]` gives `10`, from height 5 over the bars at indexes 2 and 3.

**Pattern:** Monotonic stack

**How to recognize it:** A rectangle is limited by its shortest bar, so every bar needs the nearest shorter bar on both sides.

**Brute force:** Try every pair of ends and keep the running minimum height. O(n^2) time.

**Key idea:** Use [section 6](#6-both-walls-at-once-the-histogram). A popped bar has its right wall at `i` and its left wall just below it in the stack. At the end, a step with `i == n` acts as a wall that pops everything.

**Dry run:**

| i (height) | Popped index (height) | left | Width | Area | Best | Stack after (indexes) |
|---|---|---|---|---|---|---|
| 0 (2) | none | | | | 0 | 0 |
| 1 (1) | 0 (2) | -1 | 1 | 2 | 2 | 1 |
| 2 (5) | none | | | | 2 | 1 2 |
| 3 (6) | none | | | | 2 | 1 2 3 |
| 4 (2) | 3 (6), then 2 (5) | 2, then 1 | 1, then 2 | 6, then 10 | 10 | 1 4 |
| 5 (3) | none | | | | 10 | 1 4 5 |
| 6 (end) | 5, 4, 1 | 4, 1, -1 | 1, 4, 6 | 3, 8, 6 | 10 | 6 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int largestRectangleArea(vector<int>& heights) {
        int n = heights.size(), best = 0;
        vector<int> st;  // indexes, heights rising from bottom to top
        for (int i = 0; i <= n; i++) {
            while (!st.empty() && (i == n || heights[st.back()] >= heights[i])) {
                int height = heights[st.back()];
                st.pop_back();
                int left = st.empty() ? -1 : st.back();
                best = max(best, height * (i - left - 1));
            }
            st.push_back(i);
        }
        return best;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> h) { return solution.largestRectangleArea(h); };
    assert(run({2, 1, 5, 6, 2, 3}) == 10);
    assert(run({2, 4}) == 4);
    assert(run({0}) == 0);
    assert(run({3, 3, 3}) == 9);     // equal bars: the last copy sees the full width
    assert(run({5, 4, 1, 2}) == 8);  // 4 * 2
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each bar is pushed and popped once. O(n) space. With heights up to 10^4 and at most 10^5 bars, the area is at most 10^9, so `int` is enough. For larger limits use `long long`.

### P16. Maximal Rectangle ([LeetCode 85](https://leetcode.com/problems/maximal-rectangle/), Hard)

**Problem:** In a grid of the characters `'0'` and `'1'`, find the area of the largest rectangle that contains only ones.

**Example:** this grid gives `6`, from the last three cells of rows 1 and 2 (counting from 0).

```text
1 0 1 0 0
1 0 1 1 1
1 1 1 1 1
1 0 0 1 0
```

**Pattern:** Monotonic stack

**How to recognize it:** "Largest rectangle of ones". Each row can be the floor of a histogram.

**Brute force:** Try every pair of corners and test the area with 2D prefix sums. O(R^2 * C^2) time for R rows and C columns.

**Key idea:** `height[c]` is the number of ones in a row, going up from the current row in column `c`. A `'0'` resets it to 0. Every rectangle has a bottom row, so run the histogram solution after each row.

**Dry run:**

| Row | Heights | Best in this row | Best so far |
|---|---|---|---|
| 0 | `1 0 1 0 0` | 1 | 1 |
| 1 | `2 0 2 1 1` | 3 | 3 |
| 2 | `3 1 3 2 2` | 6 | 6 |
| 3 | `4 0 0 3 0` | 4 | 6 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    int largestInHistogram(const vector<int>& heights) {
        int n = heights.size(), best = 0;
        vector<int> st;
        for (int i = 0; i <= n; i++) {
            while (!st.empty() && (i == n || heights[st.back()] >= heights[i])) {
                int height = heights[st.back()];
                st.pop_back();
                int left = st.empty() ? -1 : st.back();
                best = max(best, height * (i - left - 1));
            }
            st.push_back(i);
        }
        return best;
    }

public:
    int maximalRectangle(vector<vector<char>>& matrix) {
        if (matrix.empty()) return 0;
        vector<int> height(matrix[0].size(), 0);
        int best = 0;
        for (const auto& row : matrix) {
            for (int c = 0; c < (int)row.size(); c++)
                height[c] = row[c] == '1' ? height[c] + 1 : 0;
            best = max(best, largestInHistogram(height));
        }
        return best;
    }
};

int run(const vector<string>& rows) {
    vector<vector<char>> grid;
    for (const string& row : rows) grid.push_back(vector<char>(row.begin(), row.end()));
    return Solution().maximalRectangle(grid);
}

int main() {
    assert(run({"10100", "10111", "11111", "10010"}) == 6);
    assert(run({"0"}) == 0);
    assert(run({"1"}) == 1);
    assert(run({"111", "111"}) == 6);
    assert(run({"101", "010", "101"}) == 1);  // ones that touch only at corners
    cout << "All tests passed\n";
}
```

**Complexity:** O(R * C) time, because each row costs O(C). O(C) extra space.

**Follow-up:** "What if you need a square?" A simpler [grid DP](../09-dynamic-programming/03-grid-dp.md) works.

### P17. Number of Visible People in a Queue ([LeetCode 1944](https://leetcode.com/problems/number-of-visible-people-in-a-queue/), Hard)

**Problem:** People with different heights stand in a line. Person `i` sees a person `j` to the right if everyone between them is shorter than both. Count how many people each person sees.

**Example:** `[10, 6, 8, 5, 11, 9]` gives `[3, 1, 2, 1, 1, 0]`. The first person sees the heights 6, 8 and 11.

**Pattern:** Monotonic stack

**How to recognize it:** "See", and "everyone between is shorter". Tall items block short ones, and each person needs **all** visible items, not only the nearest bigger one.

**Brute force:** From each person walk right, keeping the tallest seen so far. O(n^2) time.

**Key idea:** Walk from the right. The stack holds the people who are taller than everyone between the current position and themselves, with the shortest on top. For person `i`:

- Every shorter person `j` popped by `i` is visible to `i`. Nobody between them is taller than `j`, or `j` would have been popped earlier. Nobody between them is taller than `i`, or that person would sit above `j` and stop the popping. After that, `i` hides `j` from everyone further left.
- If someone is still in the stack, that person is taller than `i`. `i` sees this one too, and nobody beyond.

**Dry run:**

| i | Height | Popped | Taller one left? | Count | Stack after, bottom to top |
|---|---|---|---|---|---|
| 5 | 9 | none | no | 0 | 9 |
| 4 | 11 | 9 | no | 1 | 11 |
| 3 | 5 | none | yes, 11 | 1 | 11 5 |
| 2 | 8 | 5 | yes, 11 | 2 | 11 8 |
| 1 | 6 | none | yes, 8 | 1 | 11 8 6 |
| 0 | 10 | 6, 8 | yes, 11 | 3 | 11 10 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> canSeePersonsCount(vector<int>& heights) {
        int n = heights.size();
        vector<int> answer(n, 0), st;  // heights, the shortest on top
        for (int i = n - 1; i >= 0; i--) {
            while (!st.empty() && st.back() < heights[i]) {
                answer[i]++;  // visible, and from now on hidden behind person i
                st.pop_back();
            }
            if (!st.empty()) answer[i]++;  // the first taller person
            st.push_back(heights[i]);
        }
        return answer;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> h) { return solution.canSeePersonsCount(h); };
    assert((run({10, 6, 8, 5, 11, 9}) == vector<int>{3, 1, 2, 1, 1, 0}));
    assert((run({5, 1, 2, 3, 10}) == vector<int>{4, 1, 1, 1, 0}));
    assert((run({7}) == vector<int>{0}));
    assert((run({3, 2, 1}) == vector<int>{1, 1, 0}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each person is pushed once and popped at most once. O(n) space.

**Follow-up:** "What if heights can repeat?" A person sees an equal person but nobody beyond. After counting, also pop the equal height without counting it again, because person `i` now hides it.

## Common pitfalls

1. **Storing values when you need distances.** A stack of temperatures cannot say how many days passed. Push indexes.
2. **The wrong choice between `<` and `<=`.** For "next strictly greater", popping while `nums[top] <= nums[i]` is wrong: in `[7, 7, 8]` the first 7 gets the second 7. Pop with `<`, and test with equal values.
3. **The same strictness on both walls in a counting problem.** Subarrays with a repeated minimum are counted twice or never. Use strict on one side only.
4. **Forgetting the items left in the stack.** In the histogram, `[1, 2, 3]` never pops during the main loop. Add the `i == n` step, or set correct default answers.
5. **Wrong width.** `i - popped` ignores the bars to the left of the popped bar that are at least as tall. The width is `i - left - 1`, where `left` is the new top after the pop, or -1.
6. **Overflow.** `arr[mid] * (mid - left) * (i - mid)` in `int` can pass 2 billion. Cast the first factor to `long long`.
7. **Greedy removal without the clean-up.** After the loop, `k` may still be positive. The result may be empty or start with zeros.
8. **One round in a circular array.** A loop of `n` steps never lets the last items see the first ones. Loop `2n` times, and push only in the first round.

## Practice list

- [ ] [Remove Nodes From Linked List](https://leetcode.com/problems/remove-nodes-from-linked-list/) (LeetCode 2487, Medium): keep a stack of nodes whose values never rise.
- [ ] [Max Chunks To Make Sorted](https://leetcode.com/problems/max-chunks-to-make-sorted/) (LeetCode 769, Medium): keep one maximum per chunk, and merge chunks when a smaller value arrives.
- [ ] [Smallest Subsequence of Distinct Characters](https://leetcode.com/problems/smallest-subsequence-of-distinct-characters/) (LeetCode 1081, Medium): the same task as P9.
- [ ] [Find the Most Competitive Subsequence](https://leetcode.com/problems/find-the-most-competitive-subsequence/) (LeetCode 1673, Medium): P8 with `n - k` removals.
- [ ] [Maximum Subarray Min-Product](https://leetcode.com/problems/maximum-subarray-min-product/) (LeetCode 1856, Medium): widest range per minimum, plus prefix sums. Take the modulo only at the end.
- [ ] [Steps to Make Array Non-decreasing](https://leetcode.com/problems/steps-to-make-array-non-decreasing/) (LeetCode 2289, Medium): store with each item the step at which it is removed.
- [ ] [Count Submatrices With All Ones](https://leetcode.com/problems/count-submatrices-with-all-ones/) (LeetCode 1504, Medium): column heights, then count the rectangles ending at each column.
- [ ] [Longest Well-Performing Interval](https://leetcode.com/problems/longest-well-performing-interval/) (LeetCode 1124, Medium): prefix sums of +1 and -1, then the idea of P10 with a strict rise.
- [ ] [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/) (LeetCode 42, Hard): solve it again with a stack, adding water in horizontal layers.
- [ ] [Maximum Score of a Good Subarray](https://leetcode.com/problems/maximum-score-of-a-good-subarray/) (LeetCode 1793, Hard): a histogram rectangle that must cover index k.
- [ ] [Sum of Total Strength of Wizards](https://leetcode.com/problems/sum-of-total-strength-of-wizards/) (LeetCode 2281, Hard): solved in [Contribution technique](18-contribution-technique.md). Try it first.
- [ ] [Max Chunks To Make Sorted II](https://leetcode.com/problems/max-chunks-to-make-sorted-ii/) (LeetCode 768, Hard): the chunk stack of LeetCode 769 also handles repeats.
- [ ] [Create Maximum Number](https://leetcode.com/problems/create-maximum-number/) (LeetCode 321, Hard): greedy removal on each array, then merge the two results.

## Interview questions

<details>
<summary><strong>Q1. There is a loop inside a loop. Why is it O(n)?</strong></summary>

I count the work per element and not per step. Each index is pushed exactly once and popped at most once. So all runs of the inner loop together do at most n pops. The total is O(n), with O(n) space for the stack.

</details>

<details>
<summary><strong>Q2. How do you decide whether the stack rises or falls?</strong></summary>

I ask which items become useless when a new one arrives. For next greater, the smaller tops have just found their answer, so I pop them and the stack never rises. For next smaller, I pop the larger tops, so the stack never falls. The order is a result of the popping rule, not something I choose separately.

</details>

<details>
<summary><strong>Q3. In sum of subarray minimums, why is one side strict and the other not?</strong></summary>

With repeated values, a subarray has several copies of its minimum, and exactly one copy must own it. If both walls are strict, every copy claims it. If neither is strict, no copy claims a subarray that holds two copies. With one strict side, only the last copy (or only the first) owns it.

</details>

<details>
<summary><strong>Q4. When is a monotonic stack not enough, and you need a deque?</strong></summary>

When items must also leave because they are too old, as in the maximum of every window of size k. The new items still remove weaker ones at the back, like a stack. The old ones leave at the front, so the structure becomes a monotonic queue.

</details>

<details>
<summary><strong>Q5. Why is greedy popping correct in Remove K Digits?</strong></summary>

All results have the same length, so the leftmost differing digit decides. The first digit of the answer must be the smallest among the first k + 1 digits. The stack pops every larger digit before that one, and no later digit can remove it with the removals that are left. The same argument repeats for each later digit.

</details>
