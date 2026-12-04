# Two Heaps

> **Level:** Advanced · **Priority:** T1 · **Time:** 180 min · **Read first:** [Heaps and priority queues from zero](../07-trees/11-heap-from-zero.md), [Top K with heaps](14-top-k-and-heaps.md) · **Next:** [K-way merge](16-k-way-merge.md)

This chapter teaches how to use two heaps together. One heap watches each side of a dividing line, so you can read the median of a growing list, or the best item you can use right now, without sorting again.

## Quick revision

- A **max-heap** gives you its largest value fast. A **min-heap** gives you its smallest value fast. In C++, `priority_queue<int>` is a max-heap, and `priority_queue<int, vector<int>, greater<int>>` is a min-heap.
- The **median** is the middle value in sorted order. With an even count, it is the average of the two middle values.
- Split the values into `low` (the smaller half, a max-heap) and `high` (the larger half, a min-heap).
- **Order rule:** every value in `low` is at most every value in `high`.
- **Size rule:** `low` has the same count as `high`, or one more.
- **Median:** `low.top()` if `low` is bigger. Otherwise the average of `low.top()` and `high.top()`.
- **Add in three moves:** push into `low`, pass the top of `low` to `high`, then pass one back if `high` is bigger.
- Adding costs O(log n). Reading the median costs O(1).
- Add two numbers as `double` or `long long` before you divide. An `int` sum can overflow.
- **Waiting and ready:** one heap orders items by when they become allowed. A second heap orders the allowed items by how good they are. [IPO](#p2-ipo-leetcode-502-hard) works this way.
- A heap can remove only its top. **Lazy deletion** notes that a value is dead, and throws it away later, when it reaches the top.
- With lazy deletion, `heap.size()` counts dead items too. Keep your own count of live items.
- For a sliding window median, two **multisets** (sorted containers that allow duplicates) are the easiest choice. They can erase any value in O(log k).
- `multiset.erase(value)` removes **all** copies. Use `erase(find(value))` to remove one.

## How to recognize it

Two heaps have two common shapes. Check both.

**Shape A: a dividing line in sorted order.** If all four answers are yes, use two heaps or two multisets.

1. Do values arrive, or leave, one at a time?
2. Must you answer questions **between** the changes, and not only at the end?
3. Does each answer need only the values next to one line in sorted order (such as the middle, or the boundary of the best i items), or a running total of one side of that line?
4. Does that line move by only a few places after each change?

**Shape B: waiting and ready.** If all three answers are yes, use a waiting heap (or a sorted array) and a ready heap.

1. Is every item locked until a number, such as time or money, reaches the item's threshold?
2. Does that number only go up, so that an unlocked item stays unlocked?
3. At each step, do you take the **best** unlocked item?

Sometimes items also **expire**, so the answer to question 2 is no. The two heaps can still work. You then throw away an expired item when it reaches the top of the ready heap (see [lazy deletion](#5-removing-from-a-heap-lazy-deletion)).

| Words in the problem | What they tell you |
|---|---|
| "median of a data stream", "running median" | Shape A with the line in the middle |
| "median of each window of size k" | Shape A with removals: two multisets, or heaps with lazy deletion |
| "the i-th best, where i grows with each query" | Shape A with a line that moves one place for each query |
| "sum of the smallest k values", while values change | Shape A with the line after place k. Also keep the sum of one side |
| "split into a smaller half and a larger half" | Shape A |
| "you need at least c to start", "you gain p after finishing" | Shape B: wait by c, choose by p |
| "tasks arrive at time t", "pick the shortest available task" | Shape B: wait by arrival time, choose by length |
| "free servers" and "busy servers", "rooms become free" | Two heaps: busy ordered by the time it ends, free ordered by preference |
| "at most k times, choose the most profitable one you can afford" | Shape B |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| All values are known, and you need one median or one k-th value | [Quickselect or sorting](../04-sorting-searching/03-quick-sort-and-quickselect.md) | Nothing changes between questions, so there is nothing to maintain. Quickselect is O(n) on average. |
| The k-th largest, with a fixed k, and values only arrive | [One min-heap of size k](14-top-k-and-heaps.md) | Values outside the top k can never come back, so you can throw them away. One heap is enough. |
| The maximum or minimum of each window | [Monotonic queue](13-monotonic-queue.md) | You need the extreme value, not the middle. The deque does it in O(n) total. |
| Any rank may be asked at any time | [Order statistics trees](../12-advanced-data-structures/07-order-statistics-and-pbds.md) or a [Fenwick tree](../12-advanced-data-structures/03-fenwick-tree.md) over the values | The line would have to jump far. Moving it one value at a time is too slow. |
| "the closest value above or below x" | [Ordered set patterns](19-ordered-set-patterns.md) | A heap cannot search. A sorted set can. |
| The median of two arrays that are already sorted | [Binary search](../04-sorting-searching/06-binary-search-basics.md) | The data is sorted and fixed. Searching for the split is O(log n). |
| Merge many sorted lists | [K-way merge](16-k-way-merge.md) | One heap holds the front of each list. There is no dividing line. |
| Starting an item **spends** money from a fixed budget, and you choose the best set of items | [0/1 knapsack](../09-dynamic-programming/04-zero-one-knapsack.md) | The money goes down, so taking the best item first is not safe. |

## 1. The idea in plain English

A **stream** is a sequence of values that arrive one at a time. To follow the median of a stream, think of a school photo. The shorter half of the class stands on the left of a door, and the taller half stands on the right. To find the middle height, you do not need to sort everyone. You only need two students: the **tallest** on the left and the **shortest** on the right. They stand next to the door.

```text
      smaller half              larger half
   (we want its largest)     (we want its smallest)

        1    2    3     |     5    8    9
                  ^     |     ^
              low.top() |  high.top()

   median of all six values = (3 + 5) / 2 = 4
```

A **heap** is a container that gives you its best value fast, and lets you add a value or remove the best one in O(log n). See [Heaps from zero](../07-trees/11-heap-from-zero.md) if you forgot how it works inside.

- `low` is a **max-heap**, because the value you want from the smaller half is its largest.
- `high` is a **min-heap**, because the value you want from the larger half is its smallest.

Inside each half, the other values are in no useful order. That is fine. You never ask about them. This is why two heaps are cheaper than keeping a fully sorted list: a sorted array needs O(n) time to insert in the middle, because it must shift elements.

## 2. Balance rules, drawn step by step

An **invariant** is a statement that is true after every operation. Two heaps need two of them.

| Rule | Statement | Why you need it |
|---|---|---|
| Order | Every value in `low` is at most every value in `high` | So that the two tops are the values next to the line |
| Size | `low.size()` equals `high.size()`, or `high.size() + 1` | So that the line is in the middle |

To check the order rule when both heaps have values, you only compare the tops: `low.top() <= high.top()`. The top of `low` is its largest value, and the top of `high` is its smallest.

When both rules hold, the median is easy:

- **Odd count:** `low` has one extra value. The median is `low.top()`.
- **Even count:** the median is the average of `low.top()` and `high.top()`.

### How to add a value

Use three moves. You never need to ask which side the new value belongs to.

1. Push the new value into `low`.
2. Move the top of `low` to `high`.
3. If `high` now has more values than `low`, move the top of `high` back to `low`.

Here is `add(8)` when `low` holds 2 and `high` holds 5. Inside the brackets, values are written in sorted order to help you read. A real heap does not store them fully sorted.

```text
start                       low [2]      high [5]
1. push 8 into low          low [2 8]    high [5]
2. pass the top of low      low [2]      high [5 8]
3. high is bigger, pass     low [2 5]    high [8]
```

Now the full stream `5, 2, 8, 1, 9, 3`. The top of `low` is its right end. The top of `high` is its left end.

```text
              low (max-heap)    high (min-heap)
add 5         [5]            |  []               median = 5
add 2         [2]            |  [5]              median = (2 + 5) / 2 = 3.5
add 8         [2 5]          |  [8]              median = 5
add 1         [1 2]          |  [5 8]            median = (2 + 5) / 2 = 3.5
add 9         [1 2 5]        |  [8 9]            median = 5
add 3         [1 2 3]        |  [5 8 9]          median = (3 + 5) / 2 = 4
```

### Why the three moves keep both rules

**Order.** Before the add, the rule holds. After move 1, only the new value can be in the wrong half. Move 2 takes the largest value `m` of `low`. Everything left in `low` is at most `m`. If `m` is the new value, the values left in `low` are old ones, which were already at most everything in `high`. If `m` is an old value, then `m` was at most everything in `high`, and the new value is at most `m`. In both cases the rule holds again. Move 3 takes the smallest value of `high`, which is at least everything in `low`, so it can safely join `low`.

**Size.** Moves 1 and 2 leave the size of `low` unchanged and add one to `high`. If the sizes were equal before, `high` is now one bigger, and move 3 fixes it. If `low` had one extra before, the sizes are now equal, and nothing more is needed.

Another correct way is to compare the new value with `low.top()`, push it into the matching side, and then move one top across if a size rule is broken. It does fewer heap operations. It has more branches, so it is easier to get wrong. You will need it for removals, in [P4](#p4-sliding-window-median-leetcode-480-hard).

## 3. Other places for the line

The line does not have to be in the middle. Only the size rule changes.

| You want | Size rule for `low` | The answer |
|---|---|---|
| The median | half of the values, rounded up | the tops |
| The k-th smallest, where k goes up or down by one | exactly k values (needs `1 <= k <= n`) | `low.top()` |
| The value one third of the way up | `n / 3` values, rounded up | `low.top()` |
| The i-th best, where i grows by one per query | one value for each query so far | the value that has just crossed the line |
| The sum of the smallest k values | exactly `min(k, n)` values | a running `long long` sum that you update on every move |

For example, take the values `7, 2, 9, 4` and `k = 3`. `low` holds `{2, 4, 7}` and `high` holds `{9}`. The 3rd smallest is `low.top() = 7`, and the sum of the 3 smallest is 13. If `k` drops to 2, you move one value, the 7, to `high`. Now `low.top() = 4` and the sum is 6.

## 4. The second shape: waiting and ready

Here the two heaps do not hold two halves of sorted order. They hold two **groups**:

- **Waiting:** items you cannot use yet. Order them by their threshold, smallest first.
- **Ready:** items you can use now. Order them by quality, best first.

Think of a restaurant. Orders that are booked for later wait in time order. When the clock reaches a booking, it moves to the kitchen's ready list. The chef picks the most urgent ready order.

```mermaid
flowchart LR
  W["Waiting heap: smallest threshold on top"] -->|"threshold reached"| R["Ready heap: best item on top"]
  R -->|"take the top"| U["Use it. The money or the clock goes up"]
  U -->|"check the waiting heap again"| W
```

Each item moves from waiting to ready at most once, and leaves ready at most once. So n items cost O(n log n) in total, however the unlocks are spread over the steps.

If all items are known at the start, a sorted array with an index can replace the waiting heap. If new items arrive while you work, keep the heap.

## 5. Removing from a heap: lazy deletion

`priority_queue` can remove only its top. Sometimes you must remove a value that is buried deeper, for example a value that has just left a sliding window.

**Lazy deletion** means: do not remove it now. Write a note that it is dead. When a dead value reaches the top, throw it away then. A value that has not been erased is **live**.

Think of a stack of mail. One letter in the middle is cancelled. You do not dig for it. You remember it, and you bin it when it comes to the top.

Three rules make this safe:

1. **The top is always live.** After every operation, pop dead values until the top is a live one. Then `top()` can be trusted.
2. **Count live values yourself.** `heap.size()` includes the dead ones.
3. **Erase only values that are really inside.** A note for a missing value would later kill a good one, and the count would be wrong.

### State after each operation

This is a max-heap. The "stored" column lists everything physically inside, largest first.

| Operation | Stored | Notes (value: copies to drop) | Live count | `top()` |
|---|---|---|---|---|
| `push(5)` | 5 | none | 1 | 5 |
| `push(8)` | 8 5 | none | 2 | 8 |
| `push(3)` | 8 5 3 | none | 3 | 8 |
| `push(8)` | 8 8 5 3 | none | 4 | 8 |
| `erase(5)` | 8 8 5 3 | 5: 1 | 3 | 8 (5 is buried, so it stays) |
| `erase(8)` | 8 5 3 | 5: 1 | 2 | 8 (one 8 was on top, so it left at once) |
| `pop()` | 3 | none | 1 | 3 (the dead 5 reached the top and left too) |
| `pop()` | empty | none | 0 | not allowed |

Two copies of the same value are equal in every way. So it does not matter which copy of 8 you throw away.

A new `push` never puts a dead value on top. A pushed value `x` becomes the new top only if it beats the old top. Then no copy of `x` was stored before, so no note for `x` can exist. This is why `push` does not need to clean.

### Full implementation

A **comparator** is the rule that tells a heap how to order two values. The class takes it as a template argument (a type written inside `< >`), so one class serves both heaps. `less<int>` gives a max-heap, and `greater<int>` gives a min-heap.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

template <class Compare>
class LazyHeap {
    priority_queue<int, vector<int>, Compare> heap;
    unordered_map<int, int> dead;  // value -> copies that must still be thrown away
    int liveCount = 0;

    // Restores the main promise: the top of the heap is a live value.
    void clean() {
        while (!heap.empty()) {
            auto note = dead.find(heap.top());
            if (note == dead.end()) return;
            if (--note->second == 0) dead.erase(note);
            heap.pop();
        }
    }

public:
    int size() const { return liveCount; }
    bool empty() const { return liveCount == 0; }
    int top() const {
        assert(!empty());
        return heap.top();
    }
    void push(int x) {
        heap.push(x);
        liveCount++;
    }
    // x must be inside the heap and alive.
    void erase(int x) {
        dead[x]++;
        liveCount--;
        clean();
    }
    void pop() {
        assert(!empty());
        heap.pop();
        liveCount--;
        clean();  // a dead value may have been right below
    }
};

int main() {
    LazyHeap<less<int>> maxHeap;
    maxHeap.push(5);
    maxHeap.push(8);
    maxHeap.push(3);
    maxHeap.push(8);
    assert(maxHeap.top() == 8 && maxHeap.size() == 4);
    maxHeap.erase(5);
    assert(maxHeap.top() == 8 && maxHeap.size() == 3);
    maxHeap.erase(8);
    assert(maxHeap.top() == 8 && maxHeap.size() == 2);
    maxHeap.pop();
    assert(maxHeap.top() == 3 && maxHeap.size() == 1);
    maxHeap.pop();
    assert(maxHeap.empty());
    maxHeap.push(5);  // the old notes must be gone
    assert(maxHeap.top() == 5);

    // Random test against multiset, with small values so that duplicates are common.
    mt19937 random(7);
    LazyHeap<greater<int>> minHeap;
    multiset<int> model;
    for (int step = 0; step < 20000; step++) {
        int action = random() % 4;
        if (action <= 1 || model.empty()) {
            int x = random() % 20;
            minHeap.push(x);
            model.insert(x);
        } else if (action == 2) {
            auto victim = next(model.begin(), random() % model.size());
            minHeap.erase(*victim);
            model.erase(victim);
        } else {
            minHeap.pop();
            model.erase(model.begin());
        }
        assert(minHeap.size() == (int)model.size());
        if (!model.empty()) assert(minHeap.top() == *model.begin());
    }
    cout << "All tests passed\n";
}
```

### Cost

Every stored value is popped at most once. So all the cleaning together costs no more than all the pushes. `push` is O(log m), where m is the number of values **stored**, dead ones included. `erase` and `pop` are O(log m) amortized, which means averaged over the whole run. The map operations are O(1) on average.

The weak point is memory. A dead value that never reaches the top stays forever. In the worst case, m grows to the total number of pushes. If that matters, rebuild the heap from its live values when the dead ones outnumber them, or use a `multiset`.

### Another way: store the owner with the value

Sometimes each value has an owner, such as an array index or a stock time. Then push the pair `(value, owner)`. When the top comes up, ask: "is this pair still true?" If the index has left the window, or the price at that time was changed, pop it and look again. You need no map of notes.

## 6. Which tool to use

| Tool | Add | Remove any value | Read the middle | Use it when |
|---|---|---|---|---|
| Sorted `vector` | O(n) | O(n) | O(1) | n is small |
| Two heaps | O(log n) | not possible | O(1) | values only arrive |
| Two heaps with lazy deletion | O(log m) | O(log m) amortized | O(1) | values leave, and you want heaps |
| Two `multiset`s | O(log n) | O(log n) | O(1) | values leave. The easiest to write correctly |
| [Order statistics tree](../12-advanced-data-structures/07-order-statistics-and-pbds.md) | O(log n) | O(log n) | O(log n) | any rank may be asked |
| Array of counts | O(1) | O(1) | O(V) | values are whole numbers in a small range of size V |

Here n is the number of live values, and m is the number of stored values.

A `multiset` keeps all values sorted and allows duplicates. Inserting, finding and erasing cost O(log n). `*s.begin()` is its smallest value and `*s.rbegin()` is its largest. So one multiset can play the role of either heap.

## 7. Solved problems

### P1. Find Median from Data Stream ([LeetCode 295](https://leetcode.com/problems/find-median-from-data-stream/), Hard)

**Problem:** Build a class with two operations. `addNum` adds an integer. `findMedian` returns the median of all integers added so far. It is called only after at least one add.

**Example:** add 1, add 2, then `findMedian` gives `1.5`. Add 3, then it gives `2.0`, the middle of `[1, 2, 3]`.

**Pattern:** Two heaps

**How to recognize it:** Numbers arrive one at a time ("data stream"). Questions come between the adds. Each question needs only the middle of the sorted order. The middle moves by at most one place per add. That is shape A.

**Brute force:** Keep all numbers and sort them for each question: O(n log n) per question. Or keep a sorted vector and insert in place: O(n) per add, because elements must shift.

**Key idea:** You never need the full order. Keep the smaller half in a max-heap and the larger half in a min-heap. The median is at the tops. Use the [three moves](#how-to-add-a-value) to add.

**Dry run:** adding `5, 2, 8, 1`. Heap contents are written in sorted order.

| add | After move 1, `low` | After move 2, `low` and `high` | Move 3? | Final `low` and `high` | Median |
|---|---|---|---|---|---|
| 5 | [5] | [] and [5] | yes | [5] and [] | 5 |
| 2 | [2 5] | [2] and [5] | no | [2] and [5] | 3.5 |
| 8 | [2 8] | [2] and [5 8] | yes | [2 5] and [8] | 5 |
| 1 | [1 2 5] | [1 2] and [5 8] | no | [1 2] and [5 8] | 3.5 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class MedianFinder {
    priority_queue<int> low;                              // smaller half, largest on top
    priority_queue<int, vector<int>, greater<int>> high;  // larger half, smallest on top

public:
    MedianFinder() {}

    void addNum(int num) {
        low.push(num);
        high.push(low.top());  // passing the largest across keeps the order rule
        low.pop();
        if (high.size() > low.size()) {  // low may never be the smaller one
            low.push(high.top());
            high.pop();
        }
    }

    double findMedian() {
        if (low.size() > high.size()) return low.top();
        // Convert before adding, so that the sum cannot overflow an int.
        return (static_cast<double>(low.top()) + high.top()) / 2.0;
    }
};

int main() {
    MedianFinder finder;
    finder.addNum(1);
    finder.addNum(2);
    assert(finder.findMedian() == 1.5);
    finder.addNum(3);
    assert(finder.findMedian() == 2.0);

    MedianFinder one;
    one.addNum(-7);  // a single negative value
    assert(one.findMedian() == -7.0);

    MedianFinder large;
    large.addNum(INT_MAX);
    large.addNum(INT_MAX);  // an int sum would overflow here
    assert(large.findMedian() == static_cast<double>(INT_MAX));

    // Random test against a sorted vector.
    mt19937 random(11);
    MedianFinder tested;
    vector<int> sortedValues;
    for (int step = 0; step < 2000; step++) {
        int x = static_cast<int>(random() % 41) - 20;
        tested.addNum(x);
        sortedValues.insert(upper_bound(sortedValues.begin(), sortedValues.end(), x), x);
        int n = sortedValues.size();
        double expected = (sortedValues[(n - 1) / 2] + sortedValues[n / 2]) / 2.0;
        assert(tested.findMedian() == expected);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** `addNum` is O(log n), because it does a fixed number of heap operations. `findMedian` is O(1), because it reads at most two tops. Space is O(n) for all the numbers.

**Edge cases:** one value only; many equal values; negative values; an increasing or decreasing stream, where every new value is a new largest or a new smallest.

**Follow-up:** "All numbers are between 0 and 100. Can you do better?" Keep an array of 101 counts. `addNum` adds one to a count, which is O(1). `findMedian` walks the counts until it passes the middle position, which takes at most 101 steps. For an even count, find both middle positions. "99% are in that range?" Keep the counts for the range. If the 99% is true for the values added so far, both middle positions are inside the range, because at most 1% of the values are outside it. So you also keep one counter for the values below 0, and you subtract it from the middle position before you walk the counts. If the promise may be false at some moments, also store the outside values in two `multiset`s (below 0 and above 100), and walk the matching one when a middle position falls there.

### P2. IPO ([LeetCode 502](https://leetcode.com/problems/ipo/), Hard)

**Problem:** You start with capital `w`. Project `i` needs at least `capital[i]` to start, and finishing it adds `profits[i]` (never negative) to your capital. You do not spend the required capital. Do at most `k` different projects and return the largest final capital.

**Example:** `k = 3`, `w = 0`, `profits = [1, 4, 2, 3]`, `capital = [0, 1, 1, 5]` gives `8`. You take profit 1, then 4, then 3.

**Pattern:** Two heaps

**How to recognize it:** Each project has a "minimum capital" that you need to start it, so it is **locked** until your capital reaches that threshold. Profits are never negative and you spend nothing, so capital only goes up and a project stays unlocked. You do "at most k" projects, one at a time, and each time you want the most profitable unlocked one. That is shape B: waiting and ready.

**Brute force:** For each of the k rounds, scan all n projects and pick the most profitable one that you can afford and have not done. O(kn) time. With k and n both up to 100,000, that is about 10 billion checks.

**Key idea:** Put all projects in a waiting heap ordered by required capital, smallest on top. Before each round, move every affordable project into a ready heap ordered by profit, largest on top. Take the top of the ready heap.

**Why the greedy choice is safe:** A **greedy** choice takes what looks best right now and never changes it later. Here you must show that this loses nothing. Let `g` be the most profitable project you can afford now. A **plan** is a list of at most k projects in the order you do them, each affordable at its turn. Take any best plan.

- If the plan does `g` later, move `g` to the front. You can afford it now. Every project that used to come before `g` now has at least as much capital as before.
- If the plan never does `g`, replace its first project with `g`. You can afford that first project now, so its profit is at most the profit of `g`. So every later project is still affordable, and the final capital is not smaller.
- If the plan is empty, add `g`. Capital cannot go down.

In each case there is a best plan that starts with `g`. The same argument applies to every later round.

**Dry run:** on the example. The ready heap shows profits.

| Round | Capital before | Moved to ready | Ready heap | Take | Capital after |
|---|---|---|---|---|---|
| 1 | 0 | profit 1 (needs 0) | {1} | 1 | 1 |
| 2 | 1 | profits 4 and 2 (need 1) | {4, 2} | 4 | 5 |
| 3 | 5 | profit 3 (needs 5) | {3, 2} | 3 | 8 |

The project with profit 2 was never chosen. It stayed in the ready heap and competed in each later round.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int findMaximizedCapital(int k, int w, vector<int>& profits, vector<int>& capital) {
        // Waiting: (required capital, profit), cheapest requirement on top.
        priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> waiting;
        for (int i = 0; i < (int)profits.size(); i++) waiting.push({capital[i], profits[i]});

        priority_queue<int> ready;  // profits of the affordable projects, largest on top
        for (int round = 0; round < k; round++) {
            // w has grown since the last round, so more projects may be affordable now.
            while (!waiting.empty() && waiting.top().first <= w) {
                ready.push(waiting.top().second);
                waiting.pop();
            }
            if (ready.empty()) break;  // nothing affordable, and w can no longer grow
            w += ready.top();          // the problem promises that the answer fits in int
            ready.pop();
        }
        return w;
    }
};

int main() {
    Solution solution;
    vector<int> profits = {1, 4, 2, 3}, capital = {0, 1, 1, 5};
    assert(solution.findMaximizedCapital(3, 0, profits, capital) == 8);
    assert(solution.findMaximizedCapital(10, 0, profits, capital) == 10);  // k larger than n

    vector<int> p2 = {1, 2, 3}, c2 = {1, 1, 2};
    assert(solution.findMaximizedCapital(2, 0, p2, c2) == 0);  // nothing is affordable

    vector<int> p3 = {0, 5}, c3 = {0, 0};
    assert(solution.findMaximizedCapital(1, 0, p3, c3) == 5);  // profit decides, not order
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time. Each project enters and leaves each heap at most once, and the loop takes at most `min(k, n)` projects. O(n) space for the two heaps.

**Edge cases:** no project is affordable at the start; `k` is larger than `n`; profits of zero.

**Follow-up:** "Can you avoid the waiting heap?" Yes. All projects are known at the start, so sort them by required capital and keep an index of the next locked one. The ready heap stays. "What if starting a project **spends** its capital?" Then your money can go down, unlocked projects can become locked again, and this greedy proof no longer works.

### P3. Sequentially Ordinal Rank Tracker ([LeetCode 2102](https://leetcode.com/problems/sequentially-ordinal-rank-tracker/), Hard)

**Problem:** You add places, each with a unique name and a score. A higher score is better. With equal scores, the name that is smaller in dictionary order is better. The i-th call to `get` must return the name of the i-th best place added so far. At every moment, the number of `get` calls is at most the number of `add` calls.

**Example:** add `("bradford", 2)` and `("branford", 3)`. The first `get` returns `"branford"`. Add `("alps", 2)`. The second `get` returns `"alps"`, because the order is now branford, alps, bradford.

**Pattern:** Two heaps

**How to recognize it:** Places arrive one at a time. Queries come between the adds. The rank you are asked for goes up by exactly one per query. So there is a dividing line in sorted order, and it moves one place at a time. That is shape A with a moving line.

**Brute force:** Keep a sorted vector. `add` is O(n) because of shifting, and `get` is O(1). Or sort inside every `get`: O(n log n) per call.

**Key idea:** After q calls to `get`, keep the q best places in a heap `taken`, with the **worst** of them on top. Keep all others in a heap `waiting`, with the **best** of them on top.

- `add`: push into `taken`, then pass the worst of `taken` to `waiting`. `taken` keeps exactly q places.
- `get`: move the best of `waiting` into `taken` and return it. It is the next in rank.

Store each place as the pair `(-score, name)`. A **smaller** pair is then a better place: a higher score gives a smaller `-score`, and equal scores are decided by the smaller name. So you need no custom comparator.

**Dry run:** each list is written from best to worst.

| Call | `taken` | `waiting` | Returns |
|---|---|---|---|
| `add(bradford, 2)` | empty | bradford | |
| `add(branford, 3)` | empty | branford, bradford | |
| `get()` | branford | bradford | branford |
| `add(alps, 2)` | branford | alps, bradford | |
| `get()` | branford, alps | bradford | alps |
| `add(orland, 2)` | branford, alps | bradford, orland | |
| `get()` | branford, alps, bradford | orland | bradford |
| `add(orlando, 3)` | branford, orlando, alps | bradford, orland | |
| `get()` | branford, orlando, alps, bradford | orland | bradford |

In the second last row, `orlando` is good enough to enter the top three. So `bradford`, the worst of the four, is pushed back to `waiting`. The next `get` returns it again, now as the 4th best.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class SORTracker {
    using Place = pair<int, string>;  // (-score, name): a smaller pair is a better place

    priority_queue<Place> taken;                                     // worst on top
    priority_queue<Place, vector<Place>, greater<Place>> waiting;    // best on top

public:
    SORTracker() {}

    void add(string name, int score) {
        taken.push({-score, name});
        waiting.push(taken.top());  // taken must keep one place per get() so far
        taken.pop();
    }

    string get() {
        Place next = waiting.top();
        waiting.pop();
        taken.push(next);
        return next.second;
    }
};

int main() {
    SORTracker tracker;
    tracker.add("bradford", 2);
    tracker.add("branford", 3);
    assert(tracker.get() == "branford");
    tracker.add("alps", 2);
    assert(tracker.get() == "alps");
    tracker.add("orland", 2);
    assert(tracker.get() == "bradford");
    tracker.add("orlando", 3);
    assert(tracker.get() == "bradford");
    tracker.add("alpine", 2);
    assert(tracker.get() == "bradford");  // alpine also entered above the line
    assert(tracker.get() == "orland");

    SORTracker ties;  // equal scores, and a name that is a prefix of another
    ties.add("ab", 1);
    ties.add("a", 1);
    assert(ties.get() == "a");
    assert(ties.get() == "ab");

    SORTracker one;
    one.add("solo", 100000);
    assert(one.get() == "solo");
    cout << "All tests passed\n";
}
```

**Complexity:** Each call is O(log n), where n is the number of places added, because it does a fixed number of heap operations. Names have at most 10 letters, so comparing or copying one costs O(1). Space is O(n).

**Edge cases:** all scores equal; a new place that is better than everything already returned; a name that is the start of another name.

**Follow-up:** "Can you do it with one container?" Yes: a `set` of pairs and one iterator that points to the next answer. Put one extra pair in the set at the start that is worse than every real place, and point the iterator at it. When an inserted pair is smaller than the pair under the iterator, step the iterator back by one. `get` returns the pair under the iterator and steps forward. Iterators of a `set` stay valid after inserts.

### P4. Sliding Window Median ([LeetCode 480](https://leetcode.com/problems/sliding-window-median/), Hard)

**Problem:** A window of size `k` slides over `nums`, one position at a time. Return the median of every window. Here `1 <= k <= nums.size()`, and the values can be any `int`.

**Example:** `nums = [1, 3, -1, -3, 5, 3, 6, 7]`, `k = 3` gives `[1, -1, -1, 3, 5, 6]`. The first window `[1, 3, -1]` sorts to `[-1, 1, 3]`, so its median is 1.

**Pattern:** Two heaps

**How to recognize it:** "Median" asks for the line in the middle. "Sliding window" means that a value **leaves** at every step, as well as a value arriving. So you need the two halves of P1, plus removal of any value.

**Brute force:** Copy and sort every window. There are `n - k + 1` windows and each sort is O(k log k). The total is O((n - k + 1) k log k). A sorted vector that you update in place is better, O(nk) in the worst case, but each step still shifts up to k elements.

**Key idea:** Use two multisets as `low` and `high`, with the same order and size rules. For each step:

1. **Insert** the new value: into `low` if it is at most the largest value of `low`, otherwise into `high`.
2. **Erase** one copy of the leaving value. If `low` contains that value, erase it there. Otherwise it is in `high`. Equal copies are interchangeable.
3. **Fix the sizes** by moving values across the line.

Steps 1 and 2 keep the order rule. Inserting on the correct side keeps it, and erasing can never break it. Only the size rule can be broken.

**Dry run:** on the example. The sets are shown after the sizes are fixed.

| i | Enters | Leaves | `low` | `high` | Median |
|---|---|---|---|---|---|
| 0 | 1 | | {1} | {} | window not full |
| 1 | 3 | | {1} | {3} | window not full |
| 2 | -1 | | {-1, 1} | {3} | 1 |
| 3 | -3 | 1 | {-3, -1} | {3} | -1 |
| 4 | 5 | 3 | {-3, -1} | {5} | -1 |
| 5 | 3 | -1 | {-3, 3} | {5} | 3 |
| 6 | 6 | -3 | {3, 5} | {6} | 5 |
| 7 | 7 | 5 | {3, 6} | {7} | 6 |

At `i = 5`, after the insert and the erase, `low` is `{-3}` and `high` is `{3, 5}`. `low` is too small, so the 3 moves across.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<double> medianSlidingWindow(vector<int>& nums, int k) {
        multiset<int> low, high;  // smaller half and larger half of the window
        vector<double> medians;
        for (int i = 0; i < (int)nums.size(); i++) {
            if (low.empty() || nums[i] <= *low.rbegin()) low.insert(nums[i]);
            else high.insert(nums[i]);

            if (i >= k) {  // nums[i - k] has left the window
                auto it = low.find(nums[i - k]);
                // erase by iterator removes one copy, not all of them
                if (it != low.end()) low.erase(it);
                else high.erase(high.find(nums[i - k]));
            }

            while (low.size() > high.size() + 1) {
                auto largest = prev(low.end());
                high.insert(*largest);
                low.erase(largest);
            }
            while (low.size() < high.size()) {
                low.insert(*high.begin());
                high.erase(high.begin());
            }

            if (i >= k - 1) {
                // double holds every int exactly, and the sum of two cannot overflow it
                double middle = *low.rbegin();
                if (k % 2 == 0) middle = (middle + *high.begin()) / 2.0;
                medians.push_back(middle);
            }
        }
        return medians;
    }
};

int main() {
    Solution solution;
    vector<int> nums = {1, 3, -1, -3, 5, 3, 6, 7};
    assert((solution.medianSlidingWindow(nums, 3) == vector<double>{1, -1, -1, 3, 5, 6}));

    vector<int> single = {4, 2};
    assert((solution.medianSlidingWindow(single, 1) == vector<double>{4, 2}));

    vector<int> equal = {2, 2, 2, 2};  // erasing must remove only one copy
    assert((solution.medianSlidingWindow(equal, 2) == vector<double>{2, 2, 2}));

    vector<int> extreme = {INT_MAX, INT_MAX, INT_MIN};
    assert((solution.medianSlidingWindow(extreme, 2) ==
            vector<double>{static_cast<double>(INT_MAX), -0.5}));

    // Random test against sorting every window.
    mt19937 random(5);
    for (int test = 0; test < 500; test++) {
        int n = 1 + random() % 12;
        int k = 1 + random() % n;
        vector<int> values(n);
        for (int& x : values) x = static_cast<int>(random() % 9) - 4;
        vector<double> expected;
        for (int start = 0; start + k <= n; start++) {
            vector<int> window(values.begin() + start, values.begin() + start + k);
            sort(window.begin(), window.end());
            expected.push_back((window[(k - 1) / 2] + window[k / 2]) / 2.0);
        }
        assert(solution.medianSlidingWindow(values, k) == expected);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log k) time, because each step does a fixed number of multiset operations on at most k + 1 values. O(k) extra space for the two sets, not counting the output.

**Edge cases:** `k = 1`; `k` equal to the length; many equal values; values near `INT_MIN` and `INT_MAX`.

**Follow-up:** "Do it with heaps." Use two lazy heaps. The one new question is: which heap holds the leaving value? A heap cannot search, but the order rule answers it. If the value is at most `low.top()`, `low` has a live copy of it. (Smaller values cannot be in `high`, and an equal value is the top of `low` itself.) If it is larger than `low.top()`, it must be in `high`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

template <class Compare>
class LazyHeap {  // explained in section 5
    priority_queue<int, vector<int>, Compare> heap;
    unordered_map<int, int> dead;
    int liveCount = 0;
    void clean() {
        while (!heap.empty()) {
            auto note = dead.find(heap.top());
            if (note == dead.end()) return;
            if (--note->second == 0) dead.erase(note);
            heap.pop();
        }
    }

public:
    int size() const { return liveCount; }
    int top() const { return heap.top(); }  // only when size() > 0
    void push(int x) { heap.push(x); liveCount++; }
    void erase(int x) { dead[x]++; liveCount--; clean(); }
    void pop() { heap.pop(); liveCount--; clean(); }
};

class Solution {
public:
    vector<double> medianSlidingWindow(vector<int>& nums, int k) {
        LazyHeap<less<int>> low;
        LazyHeap<greater<int>> high;
        vector<double> medians;
        for (int i = 0; i < (int)nums.size(); i++) {
            if (low.size() == 0 || nums[i] <= low.top()) low.push(nums[i]);
            else high.push(nums[i]);

            if (i >= k) {
                int leaving = nums[i - k];
                if (leaving <= low.top()) low.erase(leaving);
                else high.erase(leaving);
            }

            // size() counts live values only
            while (low.size() > high.size() + 1) { high.push(low.top()); low.pop(); }
            while (low.size() < high.size()) { low.push(high.top()); high.pop(); }

            if (i >= k - 1) {
                double middle = low.top();
                if (k % 2 == 0) middle = (middle + high.top()) / 2.0;
                medians.push_back(middle);
            }
        }
        return medians;
    }
};

int main() {
    Solution solution;
    vector<int> nums = {1, 3, -1, -3, 5, 3, 6, 7};
    assert((solution.medianSlidingWindow(nums, 3) == vector<double>{1, -1, -1, 3, 5, 6}));

    vector<int> single = {9, -9};
    assert((solution.medianSlidingWindow(single, 1) == vector<double>{9, -9}));

    mt19937 random(23);
    for (int test = 0; test < 500; test++) {
        int n = 1 + random() % 30;
        int k = 1 + random() % n;
        vector<int> values(n);
        for (int& x : values) x = random() % 6;  // many duplicates
        vector<double> expected;
        for (int start = 0; start + k <= n; start++) {
            vector<int> window(values.begin() + start, values.begin() + start + k);
            sort(window.begin(), window.end());
            expected.push_back((window[(k - 1) / 2] + window[k / 2]) / 2.0);
        }
        assert(solution.medianSlidingWindow(values, k) == expected);
    }
    cout << "All tests passed\n";
}
```

This version is O(n log n) time, with map operations O(1) on average, and O(n) space in the worst case. It is not O(n log k) and O(k), because dead values can stay buried. For an increasing array, the old small values sink to the bottom of `low` and never come up again.

## Common pitfalls

1. **Swapped heap types.** `priority_queue<int> high;` is a max-heap, so `high.top()` is the wrong end. Write `priority_queue<int, vector<int>, greater<int>> high;`.
2. **Keeping the size rule but not the order rule.** Say `low = {2}` and `high = {5}`. Pushing 8 straight into `low` makes the "median" 8. The correct median is 5. Use the three moves, or compare with `low.top()` first.
3. **Integer arithmetic for the average.** `(low.top() + high.top()) / 2` drops the `.5`, and the sum can overflow. Convert one value to `double` before adding.
4. **Unsigned subtraction.** `low.size() - high.size() > 1` is true when `low` is smaller, because the result wraps around to a huge number. Write `low.size() > high.size() + 1`.
5. **`multiset.erase(value)`.** It removes every copy. Write `s.erase(s.find(value))`, and only when the value is really there, because `erase(s.end())` is undefined behaviour.
6. **Using `heap.size()` with lazy deletion.** It counts dead values, so the halves look balanced when they are not. Keep a live count. Also clean the top before you read it.
7. **Unlocking only once.** In shape B, the loop that moves items from waiting to ready must run again in **every** round, because the capital or the clock has changed.
8. **Reading an empty heap.** `top()` on an empty `priority_queue` is undefined behaviour. Check `ready.empty()` first, and decide what it means: stop, or jump the clock forward to the next arrival.

## Practice list

- [ ] [Smallest Number in Infinite Set](https://leetcode.com/problems/smallest-number-in-infinite-set/) (LeetCode 2336, Medium): a counter for untouched numbers, plus a min-heap and a set for returned ones.
- [ ] [The Number of the Smallest Unoccupied Chair](https://leetcode.com/problems/the-number-of-the-smallest-unoccupied-chair/) (LeetCode 1942, Medium): busy chairs ordered by leaving time, free chairs ordered by number.
- [ ] [Process Tasks Using Servers](https://leetcode.com/problems/process-tasks-using-servers/) (LeetCode 1882, Medium): busy servers by free time, free servers by weight and index.
- [ ] [Total Cost to Hire K Workers](https://leetcode.com/problems/total-cost-to-hire-k-workers/) (LeetCode 2462, Medium): one heap for each end of the array. Never let the two ends share a worker.
- [ ] [Maximum Number of Events That Can Be Attended](https://leetcode.com/problems/maximum-number-of-events-that-can-be-attended/) (LeetCode 1353, Medium): events wait by start day, and the open event that ends first goes next.
- [ ] [Stock Price Fluctuation](https://leetcode.com/problems/stock-price-fluctuation/) (LeetCode 2034, Medium): a max-heap and a min-heap of (price, time), and discard pairs that are out of date.
- [ ] [Design a Food Rating System](https://leetcode.com/problems/design-a-food-rating-system/) (LeetCode 2353, Medium): one heap per cuisine with lazy deletion of old ratings.
- [ ] [Minimum Number of Refueling Stops](https://leetcode.com/problems/minimum-number-of-refueling-stops/) (LeetCode 871, Hard): stations you can reach become ready, and you take the most fuel only when you must.
- [ ] [Meeting Rooms III](https://leetcode.com/problems/meeting-rooms-iii/) (LeetCode 2402, Hard): free rooms by number, busy rooms by end time and number.
- [ ] [Finding MK Average](https://leetcode.com/problems/finding-mk-average/) (LeetCode 1825, Hard): three multisets with two dividing lines, and a running sum of the middle one.
- [ ] [Divide an Array Into Subarrays With Minimum Cost II](https://leetcode.com/problems/divide-an-array-into-subarrays-with-minimum-cost-ii/) (LeetCode 3013, Hard): keep the sum of the smallest values in a sliding window with two multisets.
- [ ] [Find X-Sum of All K-Long Subarrays II](https://leetcode.com/problems/find-x-sum-of-all-k-long-subarrays-ii/) (LeetCode 3321, Hard): two sets ordered by (count, value), with the line after the x best.

## Interview questions

<details>
<summary><strong>Q1. Why two heaps and not a sorted array or one heap?</strong></summary>

A sorted array gives the median in O(1), but each insert shifts elements and costs O(n). One heap shows only one end of the data, so reaching the middle means popping half of it. Two heaps keep the two values next to the middle on top, so an add is O(log n) and a median is O(1).

</details>

<details>
<summary><strong>Q2. How do you know both halves are correct if the heaps are not sorted inside?</strong></summary>

I keep two rules. Every value in the lower heap is at most every value in the upper heap, and the lower heap has the same size or one more. To check the first rule it is enough to compare the two tops. The order inside each half never affects the median.

</details>

<details>
<summary><strong>Q3. A priority queue cannot remove an arbitrary value. What do you do?</strong></summary>

I either use two multisets, which erase any value in O(log n), or I use lazy deletion. With lazy deletion I record that the value is dead and pop it when it reaches the top, and I keep my own count of live values. Each value is popped at most once, so the cost is amortized O(log m), where m counts the stored values. The price is that dead values use memory until they surface.

</details>

<details>
<summary><strong>Q4. In IPO, why is it right to take the most profitable affordable project?</strong></summary>

Profits are never negative and starting a project does not spend capital, so capital never goes down. Take any best plan. If it uses the greedy project later, I can move it to the front, and if it never uses it, I can swap it for the plan's first project. Neither change makes any later project unaffordable or lowers the final capital.

</details>

<details>
<summary><strong>Q5. The stream is huge and does not fit in memory. Can you still give the median?</strong></summary>

An exact median of arbitrary values in one pass needs memory that grows with the stream, so I would ask about the data first. If the values are whole numbers in a small range, an array of counts is exact and has a fixed size. If an estimate is enough, I can keep a random sample, or use a quantile sketch, which is a small summary that gives an approximate answer. Both give up some accuracy to save memory.

</details>
