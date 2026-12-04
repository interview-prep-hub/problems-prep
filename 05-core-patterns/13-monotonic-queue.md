# Monotonic Queue

> **Level:** Advanced · **Priority:** T1 · **Time:** 210 min · **Read first:** [Sliding window: variable size](05-sliding-window-variable.md), [Deque](../03-linked-lists-stacks-queues/09-deque.md), [Prefix sums](06-prefix-sums.md) · **Next:** [Top K with heaps](14-top-k-and-heaps.md)

A monotonic queue gives you the largest or smallest value among the items that are still allowed, while old items leave. It turns many O(nk) loops into one O(n) pass, for window problems, some prefix sum problems and some dynamic programming problems.

## Quick revision

- A **deque** (double-ended queue) lets you add and remove at both ends in O(1). In C++ it is `std::deque`.
- A **monotonic queue** is a deque whose values only go one way from front to back. For a maximum they fall. For a minimum they rise.
- It holds only **useful candidates**: items that can still be the answer now or later.
- **Window maximum, 4 steps:** remove the front if it left the window, pop smaller or equal values from the back, push the new index, read the front.
- A newer item that is at least as big beats an older one **forever**, because the newer one also leaves later.
- Store **indexes**, not values. The index tells you when the front is too old.
- It is O(n) in total, because each index is pushed once and popped at most once.
- **Max minus min at most a limit:** keep two queues, one for the max and one for the min, inside a variable window.
- **Shortest subarray with sum at least k, with negative values:** use prefix sums and a rising queue. Pop from the front when the sum is large enough. Pop from the back when the new prefix is smaller or equal.
- **DP** (dynamic programming): if `dp[i]` needs the best `dp[j]` among the last k positions, the queue gives it in O(1) amortized time (averaged over the run).
- **Pairs:** if the score of a pair splits into `f(i) + g(j)`, keep the best `f(i)` in the queue.
- Read the queue **before** you push the current item when the current item must not pair with itself.
- **OR, AND and GCD** (greatest common divisor) of a window: you cannot "subtract" the value that leaves, and the result is often not one of the values. Use a window built from two stacks.

## How to recognize it

Ask these four questions. If all four answers are yes, use a monotonic queue.

1. Do candidates arrive one by one, in order (by index, by time or by sorted x)?
2. At each step, do you need the **largest** or **smallest** candidate that is still allowed?
3. Do candidates stop being allowed **in the order they arrived**? In other words, the left edge never moves back.
4. Does each candidate have **one score** that is the same for every later step that asks?

When 1 to 4 hold, a newer candidate with an equal or better score makes the older one useless. That is the whole trick.

```mermaid
flowchart TD
    A{"What do you need from a moving window?"} -->|"Sum or count"| B["One running number or a frequency table"]
    A -->|"Max or min"| C["Monotonic queue"]
    A -->|"OR, AND or GCD"| D["Two-stack window"]
    A -->|"Median or k-th value"| E["Two heaps or an ordered set"]
```

| Words in the problem | What they tell you |
|---|---|
| "maximum of every window of size k" | The basic template (P1) |
| "absolute difference between any two elements at most limit", "max minus min" | A variable window with two queues (P2) |
| "you can jump at most k steps", "chosen indexes differ by at most k", with a best score | DP, and the queue holds the best earlier states (P3) |
| "consecutive", "within budget", and the cost uses the **max** of the piece | A variable window with a max queue (P4) |
| "pairs with `x[j] - x[i] <= k`, maximize ..." | Split the score into an `i` part and a `j` part (P5) |
| "shortest subarray with sum at least k" and values may be negative | Prefix sums with a rising queue (P6) |
| "largest sum of a subarray with length at most k" | Prefix sums, and a queue for the smallest recent prefix |
| "bitwise OR (or AND) of the subarray", "subarray with GCD equal to 1" | A window that must combine values without an inverse: the two-stack window ([section 9](#9-the-two-stack-window-for-or-gcd-and-similar)) |
| "n up to 100000", "k up to n" | O(nk) is too slow. You need about O(n) or O(n log n) |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Only the sum or a count of each window | [Fixed sliding window](04-sliding-window-fixed.md) | You can subtract the item that leaves. One number is enough. |
| "shortest subarray with sum at least k", all values positive | [Variable sliding window](05-sliding-window-variable.md) | A good window stays good as it grows, so two pointers are enough. |
| "subarray sum equals k" with negative values | [Prefix sums and a hash map](06-prefix-sums.md) | You look up one exact value. You do not need a largest or smallest one. |
| "next greater element", "how far until a bigger value" | [Monotonic stack](12-monotonic-stack.md) | Nothing expires by age. You only work at one end. |
| Median or k-th largest of each window | [Two heaps](15-two-heaps.md) or [ordered set patterns](19-ordered-set-patterns.md) | A dropped item can still become the median. No item is safe to throw away. |
| "k largest elements" of the whole input | [Top K with heaps](14-top-k-and-heaps.md) | You need many winners, and nothing leaves by age. |
| Max of many ranges given in any order, no updates | [Sparse table](../12-advanced-data-structures/04-sparse-table-and-rmq.md) | The left edge jumps back and forth, so a dropped item may be needed again. |
| Range max with updates to the array | [Segment tree](../12-advanced-data-structures/01-segment-tree.md) | A queue cannot change an item in the middle. |
| The score of a pair cannot be split, such as `dp[j] + (i - j) * (i - j)` | [DP optimizations](../09-dynamic-programming/15-dp-optimizations.md) | The best `j` for one `i` may not be the best for another. |

## 1. The idea in plain English

Think of a basketball coach who always wants to know the tallest player in the squad. Players join one at a time. Each player leaves after exactly two years, so they leave in the order they joined.

A new player joins who is taller than some older players. Can any of those shorter, older players ever be the tallest again? No. The new player is taller, and also stays longer. So the coach crosses them off the list for good.

The list that remains runs from tallest to shortest. The first name is the tallest right now. When that player leaves, the next name is ready.

Here it is with numbers. A **subarray** is a part of an array with no gaps. A **window** is a subarray whose two ends move from left to right. You want the maximum of each window of size 3.

```text
nums = [4, 2, 3, ...]

window [4, 2, 3]
  2 can never be a maximum again: 3 is bigger, and 3 leaves later.
  4 is the maximum now.
  3 is the "next in line" for when 4 leaves.

candidates (front to back): 4, 3
```

One variable cannot do this. If you only remember "the maximum is 4", you have nothing to say when 4 leaves.

## 2. Why a heap is not needed

There are three common ways to get the maximum of every window of size k.

| Method | How it removes the leaving item | Time | Extra space |
|---|---|---|---|
| Scan every window | Nothing to remove | O((n - k + 1) * k) | O(1) |
| Max-heap of `(value, index)` with lazy deletion | Cannot remove it directly. Drops it later, if it reaches the top | O(n log n) | O(n) |
| `std::multiset` | Finds and erases it | O(n log k) | O(k) |
| Monotonic queue | Removes it at the front, if it is still there | O(n) | O(k) |

**Lazy deletion** means you leave old items inside the heap. You throw one away only when it comes to the top and you see that its index is too old.

The cost of that is easy to see on a rising array:

```text
nums = [1, 2, 3, 4, 5], k = 2

The top is always the newest value. It is always inside the window.
So nothing is ever thrown away, and the heap grows to all 5 items.
```

A heap keeps **every** item in a partial order, because any of them might be needed. A window maximum does not need that. Many items can be thrown away the moment a bigger one arrives. A heap has no cheap way to find them. A deque finds them at its back.

A heap is still a correct answer in an interview. Say it first if it is what you see, then improve it. Heaps are explained in [Heaps from zero](../07-trees/11-heap-from-zero.md).

## 3. The deque of useful candidates

For each new index `i`, with window size k:

1. **Remove from the front** the index that left the window: index `i - k`, if it is still there.
2. **Pop from the back** every index whose value is **smaller than or equal to** `nums[i]`. They are older and not bigger, so they can never win.
3. **Push** `i` at the back.
4. **Read the front.** Once `i >= k - 1`, it is the maximum of the window.

### Dry run, drawn step by step

`nums = [5, 3, 4, 1, 2, 1]` and `k = 3`. Each entry is written as `index:value`.

```text
i=0  value 5                      deque: [0:5]
i=1  value 3   3 < 5, just push   deque: [0:5, 1:3]
i=2  value 4   pop 1:3 (3 <= 4)   deque: [0:5, 2:4]        window [5,3,4]  max 5
i=3  value 1   index 0 is too old deque: [2:4]
               push               deque: [2:4, 3:1]        window [3,4,1]  max 4
i=4  value 2   pop 3:1 (1 <= 2)   deque: [2:4, 4:2]        window [4,1,2]  max 4
i=5  value 1   index 2 is too old deque: [4:2]
               push               deque: [4:2, 5:1]        window [1,2,1]  max 2
```

The answer is `[5, 4, 4, 2]`. Look at the values in the deque. From front to back they always fall. That is the **monotonic** part.

Items leave for two different reasons:

```text
          leaves here: too old                 leaves here: beaten by a newer value
                 <---   [ 2:4 , 4:2 ]   <--->   new indexes enter here
                        front     back
```

### Why the front is the maximum

An index `j` of the current window stays in the deque **exactly when** every later value in the window is strictly smaller than `nums[j]`.

- If some later value is as big or bigger, step 2 popped `j` when that value arrived.
- If all later values are smaller, none of them popped `j`. And `j` is still inside the window, so step 1 did not remove it.

Now take the largest value in the window. If it appears more than once, take its rightmost copy. Every value after it is strictly smaller, so it is in the deque. The deque values fall from front to back. So the largest one is at the front.

## 4. Why it is O(n)

There is a `while` loop inside the `for` loop. It still costs O(n) in total.

- Each index is pushed **exactly once**.
- Each index can be popped **at most once**, from the front or from the back. After that it is gone.

So over the whole run there are at most n pushes and n pops. One step can pop many items, but only items that earlier steps pushed. The cost per step is O(1) **amortized**, which means averaged over the whole run. See [Amortized analysis](../00-start-here/07-amortized-analysis.md).

The deque holds only indexes of the current window, so it never holds more than k of them. The extra space is O(k), not counting the output.

## 5. A reusable max queue

In an interview you usually write the deque inline. Still, it helps to see it once as a small data structure with three operations.

| Operation | What it does | Cost |
|---|---|---|
| `push(index, value)` | Pops beaten values from the back, then adds the new item | O(1) amortized |
| `dropBefore(left)` | Removes every item with an index smaller than `left` | O(1) amortized |
| `maximum()` | Returns the front value. The queue must not be empty | O(1) |

Indexes must be pushed in increasing order, and `left` must only grow.

```text
push(0, 5)      [0:5]              maximum 5
push(1, 3)      [0:5, 1:3]         maximum 5
push(2, 4)      [0:5, 2:4]         maximum 5     1:3 was popped
dropBefore(1)   [2:4]              maximum 4     0:5 expired
push(3, 4)      [3:4]              maximum 4     the older 4 was popped
push(4, 1)      [3:4, 4:1]         maximum 4
dropBefore(4)   [4:1]              maximum 1
dropBefore(5)   []                 empty
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class MaxQueue {
    deque<pair<int, int>> items;  // (index, value), values fall from front to back

public:
    void push(int index, int value) {
        // an older item that is not bigger can never be the maximum again
        while (!items.empty() && items.back().second <= value) items.pop_back();
        items.push_back({index, value});
    }
    void dropBefore(int left) {
        while (!items.empty() && items.front().first < left) items.pop_front();
    }
    bool empty() const { return items.empty(); }
    int maximum() const {
        assert(!items.empty());
        return items.front().second;
    }
};

int main() {
    MaxQueue window;
    assert(window.empty());
    window.push(0, 5);
    window.push(1, 3);
    assert(window.maximum() == 5);
    window.push(2, 4);
    window.dropBefore(1);
    assert(window.maximum() == 4);
    window.push(3, 4);
    window.push(4, 1);
    assert(window.maximum() == 4);
    window.dropBefore(4);
    assert(window.maximum() == 1);
    window.dropBefore(5);
    assert(window.empty());

    // random windows, compared with a plain scan
    mt19937 rng(7);
    for (int round = 0; round < 200; round++) {
        MaxQueue queue;
        vector<int> values;
        int left = 0;
        for (int step = 0; step < 60; step++) {
            values.push_back((int)(rng() % 10));
            queue.push((int)values.size() - 1, values.back());
            left += (int)(rng() % 3);
            left = min(left, (int)values.size() - 1);  // keep at least the newest item
            queue.dropBefore(left);
            assert(queue.maximum() == *max_element(values.begin() + left, values.end()));
        }
    }
    cout << "All tests passed\n";
}
```

### The choices you make

| Decision | Choices |
|---|---|
| What to pop from the back | For a **max**: values `<=` the new one. For a **min**: values `>=` the new one |
| When to remove from the front | Fixed window: index `<= i - k`. Variable window: index `< left` |
| What to store | Indexes. You can always read the value from the array |
| When to read the front | After the push, if the current item belongs to the window. Before the push, if it must not |

`<=` or `<` at the back? With indexes, both give the right maximum. `<=` keeps only the newest of equal values, so the deque is shorter. If you store **values** instead of indexes, you must use `<` and keep the equal copies. Pitfall 1 shows why.

## 6. Min and max queues together

Some rules need both ends of the range. For example: "the largest value minus the smallest value is at most `limit`".

You keep two deques over the same window:

```text
window = [4, 9, 6, 7]          (indexes 0 to 3)

max deque (values fall):  1:9, 3:7              front = largest  = 9
min deque (values rise):  0:4, 2:6, 3:7         front = smallest = 4

range = 9 - 4 = 5
```

Each deque has its own back pops. They share the same `left`. When `left` passes the index at a front, you remove that front.

This rule works with a [variable sliding window](05-sliding-window-variable.md). Adding an item can raise the largest value or lower the smallest one. It can never make the range smaller. So a broken window stays broken until `left` moves. [P2](#p2-longest-continuous-subarray-with-absolute-diff-less-than-or-equal-to-limit-leetcode-1438-medium) solves it in full.

## 7. Prefix sums plus a monotonic queue

### Why the window fails with negative values

Find the **shortest** subarray with sum at least 5 in `nums = [4, -3, 5]`. The answer is 1, because `[5]` alone is enough.

The usual window shrinks while the sum is at least 5. At the end it holds `[4, -3, 5]` with sum 6, so it records length 3. It removes the 4, gets sum 2, and stops. It never removes the `-3`, so it never sees `[5]`.

### Switch to prefix sums

`P[i]` is the sum of the first `i` values, and `P[0] = 0`. The sum of `nums[i..j-1]` is `P[j] - P[i]`. See [Prefix sums](06-prefix-sums.md).

```text
nums =      4    -3     5
P    =   0     4     1     6
index    0     1     2     3
```

Now the question is: for each end `j`, find the **latest** start `i < j` with `P[j] - P[i] >= k`. The deque holds possible starts, with prefix values that **rise** from front to back.

| Remove from | When | Why it is safe |
|---|---|---|
| Front | `P[j] - P[front] >= k` | Record `j - front`. A later end with this start only gives a longer subarray. So this start is finished. |
| Back | `P[back] >= P[j]` | `j` is a later start, so its subarrays are shorter. Its prefix is not bigger, so its sums are not smaller. It beats `back` for every later end. |

Be careful: here the front does **not** leave because of age. It leaves because it has already given its best answer. [P6](#p6-shortest-subarray-with-sum-at-least-k-leetcode-862-hard) solves this in full.

### Variant: largest sum with length at most k

For each end `j` you want the **smallest** `P[i]` with `j - k <= i <= j - 1`. That is a plain window minimum on the prefix array.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Largest sum of a non-empty subarray with at most k values. Needs: nums not empty, k >= 1.
long long maxSumAtMostK(const vector<int>& nums, int k) {
    int n = (int)nums.size();
    vector<long long> prefix(n + 1, 0);
    for (int i = 0; i < n; i++) prefix[i + 1] = prefix[i] + nums[i];

    deque<int> starts;  // prefix indexes, prefix values rise from front to back
    long long best = LLONG_MIN;
    for (int j = 1; j <= n; j++) {
        // j - 1 becomes a legal start now, so add it before reading
        while (!starts.empty() && prefix[starts.back()] >= prefix[j - 1]) starts.pop_back();
        starts.push_back(j - 1);
        if (starts.front() < j - k) starts.pop_front();  // this subarray would be longer than k
        best = max(best, prefix[j] - prefix[starts.front()]);
    }
    return best;
}

int main() {
    assert(maxSumAtMostK({4, -1, 3, -5, 2}, 2) == 4);   // [4] alone
    assert(maxSumAtMostK({4, -1, 3, -5, 2}, 3) == 6);   // [4, -1, 3]
    assert(maxSumAtMostK({-3, -1, -2}, 2) == -1);       // all negative: take one value
    assert(maxSumAtMostK({7}, 1) == 7);
    assert(maxSumAtMostK({2000000000, 2000000000}, 2) == 4000000000LL);  // needs long long
    cout << "All tests passed\n";
}
```

## 8. Using it to speed up DP

**Dynamic programming** (DP) solves a problem by saving the answers of smaller subproblems. Each saved answer, such as `dp[i]`, is called a **state**. See [Dynamic programming from zero](../09-dynamic-programming/01-dp-from-zero.md).

Many DP rules look like this:

```text
dp[i] = gain[i] + max( dp[j] )     for i - k <= j <= i - 1
```

Computed directly, each state looks back at k states. That is O(nk) in total. But the range of `j` is a window that slides by one each step. So a max queue over `dp` gives the best `j` in O(1) amortized.

```text
dp:    [ . . . . . ][ ? ]
           \___/     ^
        window of    i reads the front,
        k states     then dp[i] joins the back
```

Follow these steps:

1. Write the slow DP first. Find which `j` values each `i` may use.
2. Check that both ends of that range only move forward.
3. Check that the value you maximize depends **only on `j`**. A part that depends only on `i` can be added afterwards. For example, `dp[j] - 2 * j + 5 * i` is fine: queue `dp[j] - 2 * j`.
4. For each `i`: remove expired states, read the front, compute `dp[i]`, push `i`.

If the pair term mixes `i` and `j` and cannot be split, such as `(i - j) * (i - j)`, the queue is not enough. See [DP optimizations](../09-dynamic-programming/15-dp-optimizations.md).

## 9. The two-stack window for OR, GCD and similar

**What it is.** A queue that always knows the combined result of everything inside it, for any **associative** operation. Associative means that grouping does not matter: `(a op b) op c` equals `a op (b op c)`. OR, AND, GCD (greatest common divisor), max and matrix multiplication are all associative.

**When you need it.** A sum has an inverse: you subtract the value that leaves. OR and GCD have no inverse. If the OR of a window is 7 and the value 4 leaves, you cannot know the new OR from 7 and 4. A monotonic queue does not help either, because the OR is usually not one of the values.

**Idea.** Build the queue from two stacks, as in [Queue from zero](../03-linked-lists-stacks-queues/07-queue-from-zero.md). Next to each value, store the combined result from that value down to the bottom of its stack.

- `back` receives new items.
- `front` gives up the oldest item. When it is empty, pour all of `back` into it, which reverses the order.
- The answer for the whole queue combines the two top results.

Here is the state for OR. Each entry is `(value, combined)`. The top of a stack is on the right.

```text
              front (top = oldest)      back (top = newest)       query
push(1)       []                        [(1,1)]                     1
push(2)       []                        [(1,1), (2,3)]              3
push(4)       []                        [(1,1), (2,3), (4,7)]       7
pop()  pour   [(4,4), (2,6), (1,7)]     []                          7
       drop   [(4,4), (2,6)]            []                          6
push(1)       [(4,4), (2,6)]            [(1,1)]                     7
pop()         [(4,4)]                   [(1,1)]                     5
pop()         []                        [(1,1)]                     1
pop()  pour   [(1,1)]                   []                          1
       drop   []                        []                          0
```

The code below uses it to find the shortest subarray whose GCD is 1. The rule is monotonic: adding a value can only keep the GCD or replace it with a smaller divisor.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

template <class T, class Op>
class TwoStackQueue {
    vector<pair<T, T>> front_, back_;  // (value, combined result down to the bottom)
    T emptyAnswer;
    Op op;

public:
    TwoStackQueue(T answerWhenEmpty, Op operation) : emptyAnswer(answerWhenEmpty), op(operation) {}

    int size() const { return (int)(front_.size() + back_.size()); }

    void push(const T& value) {
        // older items stay on the left side of the operation
        T combined = back_.empty() ? value : op(back_.back().second, value);
        back_.push_back({value, combined});
    }

    bool pop() {  // removes the oldest item, returns false if there is none
        if (front_.empty()) {
            while (!back_.empty()) {
                T value = back_.back().first;
                back_.pop_back();
                // this value is older than everything already moved
                T combined = front_.empty() ? value : op(value, front_.back().second);
                front_.push_back({value, combined});
            }
        }
        if (front_.empty()) return false;
        front_.pop_back();
        return true;
    }

    T query() const {  // all items combined, oldest first
        if (front_.empty()) return back_.empty() ? emptyAnswer : back_.back().second;
        if (back_.empty()) return front_.back().second;
        return op(front_.back().second, back_.back().second);
    }
};

// Length of the shortest subarray with GCD 1, or -1. Needs: positive values.
int shortestGcdOne(const vector<int>& nums) {
    TwoStackQueue window(0, [](int a, int b) { return std::gcd(a, b); });
    int best = INT_MAX;
    for (int value : nums) {
        window.push(value);
        while (window.size() > 0 && window.query() == 1) {  // good: record, then shrink
            best = min(best, window.size());
            window.pop();
        }
    }
    return best == INT_MAX ? -1 : best;
}

int main() {
    TwoStackQueue orQueue(0, bit_or<int>());
    assert(!orQueue.pop() && orQueue.query() == 0);  // empty queue
    for (int value : {1, 2, 4}) orQueue.push(value);
    assert(orQueue.query() == 7);
    assert(orQueue.pop() && orQueue.query() == 6);
    orQueue.push(1);
    assert(orQueue.query() == 7);
    assert(orQueue.pop() && orQueue.query() == 5);
    assert(orQueue.pop() && orQueue.query() == 1);
    assert(orQueue.pop() && orQueue.query() == 0);

    assert(shortestGcdOne({6, 10, 15, 7}) == 2);  // [15, 7]
    assert(shortestGcdOne({6, 10, 15}) == 3);
    assert(shortestGcdOne({4, 6, 8}) == -1);
    assert(shortestGcdOne({1}) == 1);

    // string joining is associative but order matters: a good test of the two sides
    TwoStackQueue text(string(""), plus<string>());
    deque<char> model;
    mt19937 rng(11);
    for (int step = 0; step < 2000; step++) {
        if (rng() % 5 < 3 && (int)model.size() < 12) {
            char c = (char)('a' + rng() % 26);
            text.push(string(1, c));
            model.push_back(c);
        } else {
            assert(text.pop() == !model.empty());
            if (!model.empty()) model.pop_front();
        }
        assert(text.size() == (int)model.size());
        assert(text.query() == string(model.begin(), model.end()));
    }
    cout << "All tests passed\n";
}
```

**Cost.** Each item is pushed onto `back` once, moved to `front` at most once, and removed once. So push and pop use O(1) calls of the operation, amortized. A query uses at most one call. The space is O(k) for a window of k items. For GCD, one call costs O(log V), where V is the largest value.

**Other tools for the same job.** For OR and AND you can also count each bit, as the [variable sliding window](05-sliding-window-variable.md) chapter shows. A [sparse table](../12-advanced-data-structures/04-sparse-table-and-rmq.md) answers GCD for any range of a fixed array, but it needs O(n log n) memory.

## 10. Solved problems

### P1. Sliding Window Maximum ([LeetCode 239](https://leetcode.com/problems/sliding-window-maximum/), Hard)

**Problem:** A window of size `k` moves over an array one step at a time. Return the maximum of each window. You may assume `1 <= k <= nums.length`.

**Example:** `nums = [1,3,-1,-3,5,3,6,7]`, `k = 3` gives `[3,3,5,5,6,7]`. The first window `[1,3,-1]` has maximum 3.

**Pattern:** Monotonic queue, Fixed sliding window

**How to recognize it:** The words are "each window of size k" and "maximum". The maximum has no inverse: when it leaves, you need the next largest. Both `n` and `k` can be large (up to 100,000), so scanning each window is too slow.

**Brute force:** Scan all k values of every window. O((n - k + 1) * k) time, which is about n squared / 4 when k is half of n.

**Key idea:** Keep only the values that can still become a maximum. A new value removes every older value that is not bigger than it.

**Dry run:** on the example. Entries are `index:value`.

| i | Value | Expired at front | Popped from back | Deque | Output |
|---|---|---|---|---|---|
| 0 | 1 | none | none | `0:1` | window not full |
| 1 | 3 | none | `0:1` | `1:3` | window not full |
| 2 | -1 | none | none | `1:3, 2:-1` | 3 |
| 3 | -3 | none | none | `1:3, 2:-1, 3:-3` | 3 |
| 4 | 5 | `1:3` | `3:-3`, `2:-1` | `4:5` | 5 |
| 5 | 3 | none | none | `4:5, 5:3` | 5 |
| 6 | 6 | none | `5:3`, `4:5` | `6:6` | 6 |
| 7 | 7 | none | `6:6` | `7:7` | 7 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> maxSlidingWindow(vector<int>& nums, int k) {
        deque<int> candidates;  // indexes, their values fall from front to back
        vector<int> result;
        for (int i = 0; i < (int)nums.size(); i++) {
            // only index i - k leaves on this step, so one check is enough
            if (!candidates.empty() && candidates.front() <= i - k) candidates.pop_front();
            // an older value that is not bigger can never be a maximum again
            while (!candidates.empty() && nums[candidates.back()] <= nums[i]) candidates.pop_back();
            candidates.push_back(i);
            if (i >= k - 1) result.push_back(nums[candidates.front()]);
        }
        return result;
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 3, -1, -3, 5, 3, 6, 7};
    assert((solution.maxSlidingWindow(a, 3) == vector<int>{3, 3, 5, 5, 6, 7}));
    assert(solution.maxSlidingWindow(a, 1) == a);            // every value is its own window
    assert((solution.maxSlidingWindow(a, 8) == vector<int>{7}));  // one window
    vector<int> b = {4, 4, 4};
    assert((solution.maxSlidingWindow(b, 2) == vector<int>{4, 4}));  // equal values
    vector<int> c = {5, 3, 4, 1, 2, 1};
    assert((solution.maxSlidingWindow(c, 3) == vector<int>{5, 4, 4, 2}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each index is pushed once and popped at most once. O(k) extra space for the deque, plus O(n - k + 1) for the output.

**Edge cases:** `k = 1`; `k` equal to the length; all values equal; a falling array, where nothing is popped from the back, and after the first full window the front expires on every step.

**Follow-up:** "Can you get O(n) without a deque?" Yes. Cut the array into blocks of size k. For each index, store the maximum from the start of its block up to it, and from it up to the end of its block. A window `[i, i + k - 1]` covers the end of one block and the start of the next, or exactly one whole block. In both cases its maximum is `max(fromHereToBlockEnd[i], fromBlockStartToHere[i + k - 1])`. It uses O(n) extra space and needs the whole array in advance.

### P2. Longest Continuous Subarray With Absolute Diff Less Than or Equal to Limit ([LeetCode 1438](https://leetcode.com/problems/longest-continuous-subarray-with-absolute-diff-less-than-or-equal-to-limit/), Medium)

**Problem:** Find the length of the longest subarray in which any two values differ by at most `limit`, where `limit` is 0 or more.

**Example:** `nums = [10,1,2,4,7,2]`, `limit = 5` gives `4`, from `[2,4,7,2]`: the largest is 7 and the smallest is 2.

**Pattern:** Monotonic queue, Variable sliding window

**How to recognize it:** "Longest subarray" suggests a window. "Any two values differ by at most limit" is the same as "max minus min is at most limit". The window length is not fixed, and you need both extremes after removals.

**Brute force:** For every start, extend to the right and keep the running max and min. O(n^2) time, about 5 billion pairs of start and end for n = 100,000.

**Key idea:** Use a variable window. A max queue and a min queue give its range in O(1). While the range is too wide, move `left`.

**Dry run:** on the example. The two deques are shown as values, after any shrinking.

| right | Value | Range after adding | Action | left | Max deque | Min deque | Best |
|---|---|---|---|---|---|---|---|
| 0 | 10 | 0 | keep | 0 | `10` | `10` | 1 |
| 1 | 1 | 10 - 1 = 9 | too wide, drop the 10 | 1 | `1` | `1` | 1 |
| 2 | 2 | 2 - 1 = 1 | keep | 1 | `2` | `1, 2` | 2 |
| 3 | 4 | 4 - 1 = 3 | keep | 1 | `4` | `1, 2, 4` | 3 |
| 4 | 7 | 7 - 1 = 6 | too wide, drop the 1 | 2 | `7` | `2, 4, 7` | 3 |
| 5 | 2 | 7 - 2 = 5 | keep | 2 | `7, 2` | `2` | 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int longestSubarray(vector<int>& nums, int limit) {
        deque<int> maxIds, minIds;  // indexes: values fall in maxIds and rise in minIds
        int left = 0, best = 0;
        for (int right = 0; right < (int)nums.size(); right++) {
            while (!maxIds.empty() && nums[maxIds.back()] <= nums[right]) maxIds.pop_back();
            maxIds.push_back(right);
            while (!minIds.empty() && nums[minIds.back()] >= nums[right]) minIds.pop_back();
            minIds.push_back(right);

            // one value alone has range 0, so this stops before the window is empty
            while (nums[maxIds.front()] - nums[minIds.front()] > limit) {
                if (maxIds.front() == left) maxIds.pop_front();
                if (minIds.front() == left) minIds.pop_front();
                left++;
            }
            best = max(best, right - left + 1);
        }
        return best;
    }
};

int main() {
    Solution solution;
    vector<int> a = {10, 1, 2, 4, 7, 2};
    assert(solution.longestSubarray(a, 5) == 4);
    vector<int> b = {8, 2, 4, 7};
    assert(solution.longestSubarray(b, 4) == 2);  // [2,4] or [4,7]
    vector<int> c = {4, 2, 2, 2, 4, 4, 2, 2};
    assert(solution.longestSubarray(c, 0) == 3);  // only equal neighbours
    vector<int> d = {5};
    assert(solution.longestSubarray(d, 0) == 1);
    vector<int> e = {1, 1000000000};
    assert(solution.longestSubarray(e, 1000000000) == 2);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each index enters and leaves each deque at most once, and `left` only moves forward. O(n) space, for the two deques in the worst case.

**Edge cases:** `limit = 0`; one element; a rising array, where the min deque holds the whole window.

**Follow-up:** "Would an ordered set work?" Yes. A `std::multiset` gives the smallest and largest value of the window, and you erase one copy of `nums[left]` when you shrink. It is O(n log n) and shorter to write. "Count all valid subarrays instead." After shrinking, add `right - left + 1` to a `long long` counter.

### P3. Jump Game VI ([LeetCode 1696](https://leetcode.com/problems/jump-game-vi/), Medium)

**Problem:** You start at index 0 and must reach the last index. From index `i` you may jump forward by 1 to `k` steps. Your score is the sum of the values you land on, including the start. Return the largest score.

**Example:** `nums = [1,-1,-2,4,-7,3]`, `k = 2` gives `7`. Visit the values 1, -1, 4 and 3.

**Pattern:** Monotonic queue, DP optimization

**How to recognize it:** "Maximum score" over a chain of choices is DP. "At most k steps" means each state looks at the k states before it. That is a window over the DP array, and you want its maximum.

**Brute force:** Compute each `dp[i]` by looping over the k states before it. O(nk) time. With n = 100,000 and k close to n, that is about 5 billion steps, because state `i` has only `i` states before it.

**Key idea:** `dp[i]` is the best score of a path that ends at `i`. Then `dp[i] = nums[i] + max(dp[i-k..i-1])`. A max queue over `dp` gives that maximum.

**Dry run:** on the example. Entries are `index:dp`.

| i | Value | Expired | Best earlier state | dp[i] | Popped from back | Deque after push |
|---|---|---|---|---|---|---|
| 0 | 1 | none | none (start) | 1 | none | `0:1` |
| 1 | -1 | none | `0:1` | 0 | none | `0:1, 1:0` |
| 2 | -2 | none | `0:1` | -1 | none | `0:1, 1:0, 2:-1` |
| 3 | 4 | `0:1` | `1:0` | 4 | `2:-1`, `1:0` | `3:4` |
| 4 | -7 | none | `3:4` | -3 | none | `3:4, 4:-3` |
| 5 | 3 | none | `3:4` | 7 | `4:-3`, `3:4` | `5:7` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxResult(vector<int>& nums, int k) {
        int n = (int)nums.size();
        vector<int> dp(n);  // |dp| is at most 100000 * 10000, which fits in int
        dp[0] = nums[0];
        deque<int> candidates = {0};  // indexes, their dp values fall from front to back
        for (int i = 1; i < n; i++) {
            // the legal sources are i-k .. i-1, so index i-k is still allowed
            if (candidates.front() < i - k) candidates.pop_front();
            dp[i] = nums[i] + dp[candidates.front()];  // read before i joins the queue
            while (!candidates.empty() && dp[candidates.back()] <= dp[i]) candidates.pop_back();
            candidates.push_back(i);
        }
        return dp[n - 1];
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, -1, -2, 4, -7, 3};
    assert(solution.maxResult(a, 2) == 7);
    vector<int> b = {10, -5, -2, 4, 0, 3};
    assert(solution.maxResult(b, 3) == 17);
    vector<int> c = {1, -5, -20, 4, -1, 3, -6, -3};
    assert(solution.maxResult(c, 2) == 0);
    vector<int> d = {-4};
    assert(solution.maxResult(d, 1) == -4);  // already at the end
    vector<int> e = {-1, -2, -3};
    assert(solution.maxResult(e, 5) == -4);  // jump straight over the -2
    assert(solution.maxResult(e, 1) == -6);  // forced to visit everything
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each index enters and leaves the deque at most once. O(n) space for `dp`.

**Edge cases:** one element; `k` larger than the array; all negative values, where you still must land on the last index.

**Follow-up:** "Return the path too." When you compute `dp[i]`, store the front index as `parent[i]`. Then walk back from `n - 1`. "Use O(k) extra space." Keep pairs of `(index, dp)` in the deque and drop the array.

### P4. Maximum Number of Robots Within Budget ([LeetCode 2398](https://leetcode.com/problems/maximum-number-of-robots-within-budget/), Hard)

**Problem:** Robot `i` has a charge time and a running cost, both positive. Running a group of `m` robots costs `max(chargeTimes) + m * sum(runningCosts)` over the group. Find the largest number of **consecutive** robots whose cost is at most `budget`.

**Example:** `chargeTimes = [3,6,1,3,4]`, `runningCosts = [2,1,3,4,5]`, `budget = 25` gives `3`. The first three robots cost `6 + 3 * 6 = 24`.

**Pattern:** Monotonic queue, Variable sliding window

**How to recognize it:** "Consecutive" and "maximum number" mean a longest window. The cost has three parts: a max, a length and a sum. All three can only grow when the window grows, so the rule is monotonic. The max is the part that needs a queue.

**Brute force:** For every start, extend the end and keep the running max and sum. O(n^2) time, about 1.25 billion windows for n = 50,000.

**Key idea:** Keep a running sum for the running costs and a max queue for the charge times. Shrink while the cost is over the budget.

**Dry run:** on the example. The columns after "Cost" show the window after shrinking.

| right | Added (charge, run) | Cost after adding | Robots dropped | left | Max charge | Run sum | Length | Best |
|---|---|---|---|---|---|---|---|---|
| 0 | (3, 2) | 3 + 1 * 2 = 5 | none | 0 | 3 | 2 | 1 | 1 |
| 1 | (6, 1) | 6 + 2 * 3 = 12 | none | 0 | 6 | 3 | 2 | 2 |
| 2 | (1, 3) | 6 + 3 * 6 = 24 | none | 0 | 6 | 6 | 3 | 3 |
| 3 | (3, 4) | 6 + 4 * 10 = 46 | 0, then 1 | 2 | 3 | 7 | 2 | 3 |
| 4 | (4, 5) | 4 + 3 * 12 = 40 | 2 | 3 | 4 | 9 | 2 | 3 |

At `right = 3`, dropping robot 0 still leaves a cost of `6 + 3 * 8 = 30`. So robot 1 goes too.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maximumRobots(vector<int>& chargeTimes, vector<int>& runningCosts, long long budget) {
        deque<int> maxIds;  // indexes, charge times fall from front to back
        long long runSum = 0;
        int left = 0, best = 0;
        for (int right = 0; right < (int)chargeTimes.size(); right++) {
            while (!maxIds.empty() && chargeTimes[maxIds.back()] <= chargeTimes[right]) maxIds.pop_back();
            maxIds.push_back(right);
            runSum += runningCosts[right];

            // left <= right comes first: an empty window has an empty queue
            while (left <= right &&
                   chargeTimes[maxIds.front()] + (right - left + 1) * runSum > budget) {
                if (maxIds.front() == left) maxIds.pop_front();
                runSum -= runningCosts[left];
                left++;
            }
            best = max(best, right - left + 1);  // 0 when the window is empty
        }
        return best;
    }
};

int main() {
    Solution solution;
    vector<int> charge = {3, 6, 1, 3, 4}, run = {2, 1, 3, 4, 5};
    assert(solution.maximumRobots(charge, run, 25) == 3);
    vector<int> c2 = {11, 12, 19}, r2 = {10, 8, 7};
    assert(solution.maximumRobots(c2, r2, 19) == 0);  // no single robot fits
    vector<int> one = {1};
    assert(solution.maximumRobots(one, one, 2) == 1);  // cost equal to budget is allowed
    vector<int> c3 = {1, 100, 1, 1}, r3 = {1, 1, 1, 1};
    assert(solution.maximumRobots(c3, r3, 10) == 2);  // the window empties at the 100
    vector<int> big(50000, 100000);
    assert(solution.maximumRobots(big, big, 1000000000000000LL) == 50000);  // needs long long
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because `right` and `left` each move at most n times, and each index leaves the deque at most once. O(n) space for the deque.

**Edge cases:** no robot fits, so the answer is 0; a very expensive robot in the middle; a huge budget. `(right - left + 1) * runSum` can pass the `int` range, so `runSum` is a `long long`.

**Follow-up:** "The tags say binary search. How?" If some group of size m fits, a group of size m - 1 inside it also fits. So binary search on m, and check each m with a fixed window and a max queue. That is O(n log n). The variable window removes the log factor.

### P5. Max Value of Equation ([LeetCode 1499](https://leetcode.com/problems/max-value-of-equation/), Hard)

**Problem:** You get points `(x, y)` sorted by strictly increasing `x`, and a number `k`. Find the largest value of `y_i + y_j + |x_i - x_j|` over pairs `i < j` with `|x_i - x_j| <= k`. At least one such pair exists.

**Example:** `points = [[0,4],[1,6],[2,3],[3,5],[7,2],[8,1]]`, `k = 3` gives `13`. The points `(1,6)` and `(3,5)` give `6 + 5 + 2 = 13`.

**Pattern:** Monotonic queue, Separate the variables

**How to recognize it:** It asks for the best **pair**. Partners must be close: `x_j - x_i <= k`. The points are sorted by `x`, so old partners expire in order. The absolute value disappears because `x_j > x_i`.

**Brute force:** Try every pair. O(n^2) time, about 5 billion pairs for n = 100,000.

**Key idea:** Rewrite the formula so that each point stands alone:

```text
y_i + y_j + (x_j - x_i)  =  (y_i - x_i)  +  (x_j + y_j)
                             depends on i     depends on j
```

For each `j`, you only need the largest `y_i - x_i` among the points close enough. That is a window maximum, where the window is measured by distance in `x` and not by a count of points.

**Dry run:** on the example. Queue entries are `index:(y - x)`.

| j | Point | Expired | Front value + (x + y) | Popped from back | Queue after push | Best |
|---|---|---|---|---|---|---|
| 0 | (0,4) | none | queue empty | none | `0:4` | none |
| 1 | (1,6) | none | 4 + 7 = 11 | `0:4` | `1:5` | 11 |
| 2 | (2,3) | none | 5 + 5 = 10 | none | `1:5, 2:1` | 11 |
| 3 | (3,5) | none | 5 + 8 = 13 | `2:1` | `1:5, 3:2` | 13 |
| 4 | (7,2) | `1:5`, `3:2` | queue empty | none | `4:-5` | 13 |
| 5 | (8,1) | none | -5 + 9 = 4 | none | `4:-5, 5:-7` | 13 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int findMaxValueOfEquation(vector<vector<int>>& points, int k) {
        auto score = [&](int i) { return points[i][1] - points[i][0]; };  // y - x
        deque<int> candidates;  // indexes, y - x falls from front to back
        int best = INT_MIN;     // the answer can be negative
        for (int j = 0; j < (int)points.size(); j++) {
            int x = points[j][0], y = points[j][1];
            // several points can fall out of reach at once, so use while
            while (!candidates.empty() && x - points[candidates.front()][0] > k) candidates.pop_front();
            // read before pushing j: a point must not pair with itself
            if (!candidates.empty()) best = max(best, score(candidates.front()) + x + y);
            while (!candidates.empty() && score(candidates.back()) <= y - x) candidates.pop_back();
            candidates.push_back(j);
        }
        return best;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> a = {{0, 4}, {1, 6}, {2, 3}, {3, 5}, {7, 2}, {8, 1}};
    assert(solution.findMaxValueOfEquation(a, 3) == 13);
    vector<vector<int>> b = {{1, 3}, {2, 0}, {5, 10}, {6, -10}};
    assert(solution.findMaxValueOfEquation(b, 1) == 4);
    vector<vector<int>> c = {{0, 0}, {3, 0}, {9, 2}};
    assert(solution.findMaxValueOfEquation(c, 3) == 3);  // distance exactly k is allowed
    vector<vector<int>> d = {{0, -5}, {1, -7}};
    assert(solution.findMaxValueOfEquation(d, 1) == -11);  // negative answer
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each point enters and leaves the deque at most once. O(n) space for the deque. All results fit in `int`: with coordinates up to 100 million in size and `x_j - x_i <= k <= 200 million`, the value of a legal pair is at most 400 million in size.

**Edge cases:** a negative answer, so do not start `best` at 0; a point with no partner in reach; pairs at distance exactly `k`, which are allowed.

**Follow-up:** "What if the points are not sorted?" Sort them by `x` first, which makes the total O(n log n). "Could a heap work?" Yes, a max-heap of `(y - x, x)` with lazy deletion. A point that is too far for this `j` is too far for every later `j`, so you may pop it. That is O(n log n).

### P6. Shortest Subarray with Sum at Least K ([LeetCode 862](https://leetcode.com/problems/shortest-subarray-with-sum-at-least-k/), Hard)

**Problem:** Return the length of the shortest non-empty subarray whose sum is at least `k`, or -1 if there is none. Values may be negative, and `k` is at least 1.

**Example:** `nums = [3,-2,5,-6,4,3]`, `k = 6` gives `2`, from `[4,3]`. No single value reaches 6.

**Pattern:** Monotonic queue, Prefix sum

**How to recognize it:** "Shortest subarray with sum at least k" looks like a sliding window. But the limits allow **negative** values, so a longer window can have a smaller sum. "At least" is not one exact value, so a hash map of prefix sums does not help either.

**Brute force:** For every start, extend the end and keep the sum. O(n^2) time, about 5 billion subarrays for n = 100,000.

**Key idea:** Work on prefix sums, with the two removal rules of [section 7](#7-prefix-sums-plus-a-monotonic-queue). Why is the best pair `(i, j)` never lost? Suppose `i` left the deque before step `j` could use it.

- It was popped from the **back** by some `i'`, with `i < i' < j` and `P[i'] <= P[i]`. Then `(i', j)` also reaches k and is shorter.
- It was popped from the **front** at an earlier end `j'`. Then `(i, j')` reaches k and is shorter than `(i, j)`.

Both cases contradict "best pair". So `i` is still there at step `j`. The prefix values in front of it are smaller, so they pop first, and then `i` is recorded.

**Dry run:** on the example. The prefix sums are `P = [0,3,1,6,0,4,7]`. Entries are `index:P`.

| j | P[j] | Popped from front (length) | Popped from back | Deque after push | Best |
|---|---|---|---|---|---|
| 0 | 0 | none | none | `0:0` | none |
| 1 | 3 | none | none | `0:0, 1:3` | none |
| 2 | 1 | none | `1:3` | `0:0, 2:1` | none |
| 3 | 6 | `0:0` (3) | none | `2:1, 3:6` | 3 |
| 4 | 0 | none | `3:6`, `2:1` | `4:0` | 3 |
| 5 | 4 | none | none | `4:0, 5:4` | 3 |
| 6 | 7 | `4:0` (2) | none | `5:4, 6:7` | 2 |

The usual sliding window answers 3 on this input. It stops shrinking while the `-2` is still inside its window.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int shortestSubarray(vector<int>& nums, int k) {
        int n = (int)nums.size();
        vector<long long> prefix(n + 1, 0);  // sums can reach 10^10
        for (int i = 0; i < n; i++) prefix[i + 1] = prefix[i] + nums[i];

        deque<int> starts;  // prefix indexes, prefix values rise from front to back
        int best = n + 1;
        for (int j = 0; j <= n; j++) {  // j = 0 puts the empty prefix into the deque
            while (!starts.empty() && prefix[j] - prefix[starts.front()] >= k) {
                best = min(best, j - starts.front());
                starts.pop_front();  // a later end would only be longer for this start
            }
            while (!starts.empty() && prefix[starts.back()] >= prefix[j]) {
                starts.pop_back();  // j is later and not bigger, so it is always better
            }
            starts.push_back(j);
        }
        return best == n + 1 ? -1 : best;
    }
};

int bruteForce(const vector<int>& nums, int k) {
    int n = (int)nums.size(), best = n + 1;
    for (int i = 0; i < n; i++) {
        long long sum = 0;
        for (int j = i; j < n; j++) {
            sum += nums[j];
            if (sum >= k) best = min(best, j - i + 1);
        }
    }
    return best == n + 1 ? -1 : best;
}

int main() {
    Solution solution;
    vector<int> a = {3, -2, 5, -6, 4, 3};
    assert(solution.shortestSubarray(a, 6) == 2);
    vector<int> b = {2, -1, 2};
    assert(solution.shortestSubarray(b, 3) == 3);
    vector<int> c = {1, 2};
    assert(solution.shortestSubarray(c, 4) == -1);
    vector<int> d = {4, -3, 5};
    assert(solution.shortestSubarray(d, 5) == 1);  // the usual window says 3
    vector<int> big(100000, 100000);
    assert(solution.shortestSubarray(big, 1000000000) == 10000);

    mt19937 rng(5);
    for (int round = 0; round < 2000; round++) {
        vector<int> nums(1 + rng() % 8);
        for (int& value : nums) value = (int)(rng() % 11) - 5;
        int k = 1 + (int)(rng() % 10);
        assert(solution.shortestSubarray(nums, k) == bruteForce(nums, k));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each of the n + 1 prefix indexes is pushed once and popped at most once. O(n) space for the prefix array and the deque.

**Edge cases:** the answer starts at index 0, which needs `P[0]` in the deque; all values negative, so the answer is -1; sums larger than the `int` range.

**Follow-up:** "What if all values are positive?" The usual [variable window](05-sliding-window-variable.md) works, with O(1) extra space. "Can you solve it with a heap?" Keep a min-heap of `(P[i], i)`. While `P[j] - top >= k`, record the length and pop. That is O(n log n).

## Common pitfalls

1. **Storing values and popping equal ones.** With a deque of values, `while (back <= x)` loses copies. On `[4, 4, 1]` with k = 2, only one 4 stays. When the first 4 leaves, you remove that one, and the window `[4, 1]` reports 1. Fix: store indexes, or pop only values strictly smaller than `x`.
2. **Wrong expiry boundary.** In a fixed window `[i - k + 1, i]`, remove the front if it is `<= i - k`. In a DP that reads `[i - k, i - 1]`, remove it only if it is `< i - k`. Write the legal range down first.
3. **Pushing before reading.** In P3 and P5 the current item must not use itself. Read the front first, then push.
4. **Using `if` where you need `while`.** Back pops are always a `while`. Front removal can be an `if` only when at most one index expires per step. In P5 many points can fall out of reach at once.
5. **Reading the front of an empty deque.** It is undefined behaviour. In P4 the window can become empty, so `left <= right` is checked first. In P5 there may be no partner in reach.
6. **A sliding window on negative values.** For "sum at least k" with negatives, move to prefix sums (P6).
7. **Forgetting `P[0]`.** Without the empty prefix in the deque, you miss every subarray that starts at index 0.
8. **`int` for sums.** Prefix sums and `length * sum` pass the `int` range easily. Use `long long`.

## Practice list

- [ ] [Number of Recent Calls](https://leetcode.com/problems/number-of-recent-calls/) (LeetCode 933, Easy): a plain queue, where old times expire at the front.
- [ ] [Continuous Subarrays](https://leetcode.com/problems/continuous-subarrays/) (LeetCode 2762, Medium): the two queues of P2, then add the window length to the count.
- [ ] [Shortest Subarray With OR at Least K II](https://leetcode.com/problems/shortest-subarray-with-or-at-least-k-ii/) (LeetCode 3097, Medium): the two-stack window with OR. The one-counter-per-bit way is solved in [Variable sliding window](05-sliding-window-variable.md).
- [ ] [Maximum Sum Circular Subarray](https://leetcode.com/problems/maximum-sum-circular-subarray/) (LeetCode 918, Medium): prefix sums over the array written twice, length at most n.
- [ ] [Count Partitions With Max-Min Difference at Most K](https://leetcode.com/problems/count-partitions-with-max-min-difference-at-most-k/) (LeetCode 3578, Medium): two queues find the legal starts of the last part, and prefix sums add their DP values.
- [ ] [Constrained Subsequence Sum](https://leetcode.com/problems/constrained-subsequence-sum/) (LeetCode 1425, Hard): like P3, but you may start fresh at any index. Solved in [DP optimizations](../09-dynamic-programming/15-dp-optimizations.md).
- [ ] [Delivering Boxes from Storage to Ports](https://leetcode.com/problems/delivering-boxes-from-storage-to-ports/) (LeetCode 1687, Hard): DP where the legal previous cuts form a sliding window.
- [ ] [Maximum Number of Tasks You Can Assign](https://leetcode.com/problems/maximum-number-of-tasks-you-can-assign/) (LeetCode 2071, Hard): binary search the number of tasks, then keep the tasks a worker can reach in a deque.

## Interview questions

<details>
<summary><strong>Q1. There is a while loop inside the for loop. Why is it O(n)?</strong></summary>

Count the work per index, not per step. Each index is pushed once, and it can be popped at most once. So all the while loops together run at most n times. One step may be expensive, but the amortized cost is O(1).

</details>

<details>
<summary><strong>Q2. Why is it safe to throw away a smaller, older value?</strong></summary>

The newer value is at least as big. It is also later, so it stays in the window at least as long. Every window that still contains the old value also contains the new one. So the old value can never be the only maximum.

</details>

<details>
<summary><strong>Q3. Compare a heap, a multiset and a monotonic queue for window maximum.</strong></summary>

A heap with lazy deletion is O(n log n), and old items can pile up inside it. A multiset removes the leaving value exactly, in O(n log k). The monotonic queue is O(n), but it needs removals to happen in arrival order. If any item could be removed at any time, I would use the multiset.

</details>

<details>
<summary><strong>Q4. Why do you store indexes and not values?</strong></summary>

The index tells me when the front is too old, and it gives me the length of a subarray. I can always read the value from the array. With values only, I must keep equal copies, or I may remove a maximum that is still in the window.

</details>

<details>
<summary><strong>Q5. How would you keep the GCD or the OR of a sliding window?</strong></summary>

Neither has an inverse, and the result is usually not one of the values, so a monotonic queue does not apply. I build the window from two stacks, where each entry stores the combined value down to the bottom. Push and pop are O(1) amortized calls of the operation, and a query combines the two tops. It works for any associative operation. A likely follow-up is order: for matrices, the older side must stay on the left.

</details>
