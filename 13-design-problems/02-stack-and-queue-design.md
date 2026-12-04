# Stack and Queue Design Problems

> **Level:** Intermediate · **Priority:** T1 · **Time:** 180 min · **Read first:** [Stack from zero](../03-linked-lists-stacks-queues/05-stack-from-zero.md), [Queue from zero](../03-linked-lists-stacks-queues/07-queue-from-zero.md) · **Next:** [Iterators](03-iterators.md)

A design problem asks you to write a class, and every method of the class must be fast. This chapter starts from a stack or a queue and adds operations that they cannot do alone, such as "pop the largest item" or "add 5 to the bottom three items".

## Quick revision

- In a **design problem**, first write down every operation and how fast it must be. Then pick structures.
- A plain stack or queue is fast only at its ends. Every extra operation needs extra data.
- **Store the answer with each level:** sum, minimum or maximum "of everything from the bottom up to here". It works while items leave only from the top.
- **Lazy update:** do not change many items now. Write the change in one place, and apply it when an item is read or removed.
- **Add to all items:** keep one shared `offset`. **Add to the bottom k items:** keep one tag at position k - 1, and pass it down on pop.
- **Lazy deletion:** do not dig for an item in the middle. Mark it dead, and skip it when it reaches the top or the front.
- **Two structures in sync:** each one answers one question. Every operation must update both, or mark what is stale (out of date).
- **Remove from the middle in O(1):** use `std::list` and save an iterator (a handle that points at one node).
- **Max stack:** a list for the order, plus an ordered map from each value to the positions of its copies.
- **Frequency stack:** one stack for each count. Pop from the stack of the highest count.
- **Smallest number still available:** a boundary `nextFresh`, plus an ordered set of numbers that came back.
- **Leftmost place with room:** an ordered set of the indexes that have room.
- A call that contains a loop can still be cheap **on average over all calls**. This is called [amortized](../00-start-here/07-amortized-analysis.md) cost.
- With lazy deletion, the container's `size()` counts dead items too. Keep your own count of live ones.

## How to recognize it

Ask these four questions. If all four answers are yes, use the tools in this chapter.

1. Do you have to build a **class with several operations**, and not compute one answer?
2. Is at least one operation about **which item is next in line**: the newest or oldest item, the top or the front, or the smallest free number or place?
3. Is there an **extra operation** that a plain stack or queue cannot do quickly?
4. Must each call be faster than a scan of all items? Large limits tell you this (with 100,000 calls, a full scan in each call can mean billions of steps), and so does an interviewer who asks for O(1) or O(log n).

Then find the extra operation in this picture.

```mermaid
flowchart TD
    A["Which extra operation do you need?"] --> B["Min, max or sum of the whole stack"]
    A --> C["Change many items at once"]
    A --> D["Remove an item that is not at an end"]
    A --> E["Take the most frequent item"]
    A --> F["Find the smallest free number or place"]
    B --> B1["Store the answer with each level"]
    C --> C1["Lazy update"]
    D --> D1["Linked list with saved iterators, or lazy deletion"]
    E --> E1["One stack for each count"]
    F --> F1["Ordered set or min-heap of candidates"]
```

| Words in the problem | What they tell you |
|---|---|
| "design a stack that supports..." | The base is a stack. Find the one operation that is not a normal stack operation |
| "retrieve the minimum / maximum in constant time" | Store the minimum or maximum with each level |
| "increment the bottom k elements", "add val to every element" | Lazy update |
| "remove the maximum", "popMax" | Removal from the middle: list plus ordered map, or heap plus lazy deletion |
| "pop the most frequent element" | Group by frequency |
| "if there is a tie, the one closest to the top" | Each group must itself be a stack |
| "smallest number that is available", "add back" | Ordered set or min-heap of the returned numbers |
| "infinite", "all positive integers" | You cannot store everything. Store a boundary and the exceptions |
| "leftmost stack that is not full" | Ordered set of the indexes that have room |
| "an element may leave the line early", "cancel" | Lazy deletion |
| "O(log n) for each other call" | An ordered map, an ordered set or a heap is expected |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "next greater element", "how many days until a warmer one" | [Monotonic stack](../05-core-patterns/12-monotonic-stack.md) | The stack is a tool inside one algorithm. No class has to support extra operations. |
| Maximum of a queue, or of each window | [Monotonic queue](../05-core-patterns/13-monotonic-queue.md) | Items leave in arrival order, so a deque of useful candidates is enough. |
| "evict the least recently used" or "least frequently used" | [LRU and LFU cache](01-lru-and-lfu-cache.md) | You find an item by its key and move it. The order is about use, not about push and pop. |
| Matching brackets, nested text, undo | [Stack from zero](../03-linked-lists-stacks-queues/05-stack-from-zero.md) | A normal stack already does everything. |
| "return a random element" | [Hashing and randomized design](04-hashing-and-randomized-design.md) | You need access by random index, not by order of arrival. |
| `next()` and `hasNext()` over some data | [Iterators](03-iterators.md) | The task is to produce items one at a time. |
| Add to any range, then ask about any range | [Segment tree with lazy propagation](../12-advanced-data-structures/02-segment-tree-lazy-propagation.md) | One tag per position works only when you read at one end. |
| "median" of the items | [Two heaps](../05-core-patterns/15-two-heaps.md) | You need the middle of the sorted order. |

## 1. The idea in plain English

Think of a pile of boxes in a shop. You can only touch the top box. Your manager keeps asking, "what is the total weight of the pile?" You do not want to lift every box each time. So you write on each box the total weight from the floor up to that box. The answer is always written on the top box.

That is the whole idea of this chapter: **keep a little extra information, so that the answer is ready before the question comes.**

A stack that can also report its sum:

```text
operation     levels as (value, total up to here)    sum
push(3)       (3,3)                                    3
push(5)       (3,3) (5,8)                              8
push(-2)      (3,3) (5,8) (-2,6)                       6
pop() -> -2   (3,3) (5,8)                              8
```

After `pop`, nothing has to be computed again. The level that is now on top already holds the correct total. (In code, use `long long` for the total.)

The same trick works for the minimum, the maximum and the greatest common divisor: anything you can compute from "the answer below" and "the new item". [Min Stack](../03-linked-lists-stacks-queues/05-stack-from-zero.md) is the classic example.

It stops working when an item can leave from the **middle**. Then the totals stored above that item still count it, so they are wrong. The rest of this chapter is about such harder operations.

## 2. The method: list the operations, then pick structures

Use these five steps in the interview, and say them aloud.

1. **List every operation** with its inputs, its output and what happens on empty input.
2. **Write the plain solution** with a `vector`. Find which operations are slow.
3. **Ask what fact would make the slow operation easy.** For example: "if I knew where the largest item is".
4. **Pick a structure that keeps that fact.** Use the table below.
5. **State the invariant** (a sentence that is true before and after every call). Check that each operation keeps it.

| Structure | Fast at | Weak at |
|---|---|---|
| `vector` used as a stack | push, pop, top: O(1) amortized. Read by index: O(1) | Removing from the middle: O(n) |
| `queue`, `deque` | Both ends: O(1) | Removing from the middle: O(n) |
| `list` plus a saved iterator | Removing that node: O(1) | Finding a value: O(n) |
| `set`, `map` | Smallest, largest, find, erase: O(log n) or better | No order of arrival, unless the key holds it |
| `priority_queue` | Reading the top: O(1). Push and pop: O(log n) | Cannot remove an item that is not on top |
| `unordered_map`, `unordered_set` | Find by key: O(1) on average, O(n) in the worst case | Keeps no order |

## 3. Lazy updates

**Lazy** means: do the work later, and only for the items that you really touch. There are two common forms.

### Add to everyone: one shared offset

A queue of scores gets a new operation, `addAll(v)`, which adds `v` to every score in the queue. Changing each score costs O(n). Instead, keep one number, `offset`, that counts everything added so far.

A new score must not receive old additions. So you **store** `score - offset`. You **read** `stored + offset`.

```text
operation       stored      offset    real scores (front first)
push(10)        [10]          0       [10]
addAll(5)       [10]          5       [15]
push(20)        [10, 15]      5       [15, 20]
addAll(-3)      [10, 15]      2       [12, 17]
pop()           [15]          2       [17]
```

### Remove from the middle: lazy deletion

People stand in a line, and anyone may give up and leave. A `queue` cannot remove from the middle. So do not remove. Keep a set of the ticket numbers that are **still waiting**. When a ticket reaches the front and is not in the set, throw it away.

```text
operation        line         still waiting
join(1,2,3)      [1, 2, 3]    {1, 2, 3}
leave(2)         [1, 2, 3]    {1, 3}
serve() -> 1     [2, 3]       {3}
serve() -> 3     []           {}          2 was skipped and dropped
serve() -> -1    []           {}
```

Both ideas in code:

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class ScoreQueue {
    queue<long long> stored;  // each entry is: real score - offset at the time of push
    long long offset = 0;     // total of all addAll calls

public:
    void push(long long score) { stored.push(score - offset); }
    void addAll(long long v) { offset += v; }
    bool empty() const { return stored.empty(); }
    long long front() const { return stored.front() + offset; }  // queue must not be empty
    void pop() { stored.pop(); }                                 // queue must not be empty
};

// Limit: a ticket number is never used twice.
class TicketLine {
    queue<int> line;             // may still hold tickets that have left
    unordered_set<int> waiting;  // the live tickets

public:
    void join(int ticket) {
        line.push(ticket);
        waiting.insert(ticket);
    }
    void leave(int ticket) { waiting.erase(ticket); }  // harmless if the ticket is not here
    int size() const { return (int)waiting.size(); }   // not line.size()
    int serve() {                                      // returns -1 if nobody waits
        while (!line.empty()) {
            int ticket = line.front();
            line.pop();
            if (waiting.erase(ticket)) return ticket;  // erase returns 0 for a dead ticket
        }
        return -1;
    }
};

int main() {
    ScoreQueue scores;
    scores.push(10);
    scores.addAll(5);
    assert(scores.front() == 15);
    scores.push(20);
    scores.addAll(-3);
    assert(scores.front() == 12);
    scores.pop();
    assert(scores.front() == 17);
    scores.pop();
    assert(scores.empty());
    scores.push(4);  // old additions must not touch a new score
    assert(scores.front() == 4);

    TicketLine line;
    assert(line.serve() == -1);
    line.join(1);
    line.join(2);
    line.join(3);
    line.leave(2);
    line.leave(99);
    assert(line.size() == 2);
    assert(line.serve() == 1);
    assert(line.serve() == 3);
    assert(line.serve() == -1);
    line.join(4);
    line.leave(4);
    assert(line.size() == 0 && line.serve() == -1);
    cout << "All tests passed\n";
}
```

`serve` has a loop, so one call can take O(n) time. But each ticket enters `line` once and leaves it once. So after n joins, all calls together have done O(n) queue steps, and each operation is **amortized O(1)** on average, because of the hash set.

| Change you want | Where to write it | When it takes effect |
|---|---|---|
| Add `v` to every item | One `offset` for the whole structure | When an item is read |
| Add `v` to the bottom k items of a stack | One tag at position k - 1 ([P1](#p1-design-a-stack-with-increment-operation-leetcode-1381-medium)) | When that position is popped. Then the tag moves down |
| Remove an item from the middle | A mark: a set of live or dead ids | When the item reaches an end |
| Reverse a deque | One `reversed` flag | While the flag is true, every push and pop uses the opposite end |

## 4. Two structures that stay in sync

Often one structure cannot answer both questions. Then use two, and let each answer one.

| Problem | Structure 1 answers | Structure 2 answers | What links them |
|---|---|---|---|
| Ticket line above | Who came first? (queue) | Who is still here? (set) | The ticket number |
| [Max Stack](#p4-max-stack-leetcode-716-hard-premium) | What is on top? (list) | What is largest? (ordered map) | A list iterator |
| [LRU cache](01-lru-and-lfu-cache.md) | Who is oldest? (list) | Where is this key? (hash map) | A list iterator |
| [Dinner Plate Stacks](#p5-dinner-plate-stacks-leetcode-1172-hard) | What is in each stack? (vector of stacks) | Which stacks have room? (ordered set) | The stack index |

There are two ways to keep them in sync.

| | Remove from both at once | Remove from one, mark for the other (lazy) |
|---|---|---|
| You need | A way to jump to the item in both: an iterator, or erase by key | A unique id for each item, and a set of marks |
| Dead items | None | They use memory until they reach an end |
| Cost | Usually the same bound in every call | Often amortized: one call may clean many items |
| Natural with | `list`, `set`, `map` | `priority_queue`, `stack`, `queue` |

## 5. Grouping by frequency

Sometimes the question is "which item has the highest count?". (The **frequency** of a value is how many copies of it you hold.) Sorting by count after every change is wasteful. A count changes by only 1 at a time, so keep one group for each count.

```text
items pushed: a b a c a b

group 1 (reached count 1):  a b c
group 2 (reached count 2):  a b
group 3 (reached count 3):  a          <- the highest group holds the most frequent items
```

A push adds one entry to the next group of that value. A pop removes one entry from the highest group. No search and no sorting. [P3](#p3-maximum-frequency-stack-leetcode-895-hard) turns this into code.

## 6. Remembering the free places

Some problems ask for the **smallest free number** or the **leftmost place with room**. Scanning from the start costs O(n) for each call. Keep the candidates in a structure that gives the smallest one quickly. Two structures do this: `set`, which keeps its values sorted, and a **min-heap**, a `priority_queue` set up so that the smallest value is on top.

| Structure | Smallest candidate | Add | Remove any candidate | Same value added twice |
|---|---|---|---|---|
| `set` | O(1) with `begin()` | O(log n) | O(log n) | Stored once |
| Min-heap | O(1) with `top()` | O(log n) | Only the top. Others need lazy deletion | Stored twice |

When the candidates go on forever, such as all positive integers, do not store them. Store a **boundary**: "every number from `nextFresh` upward is free". Then store only the free numbers below the boundary. [P2](#p2-smallest-number-in-infinite-set-leetcode-2336-medium) does exactly this.

## 7. Solved problems

The classes below use the exact LeetCode names and method signatures.

### P1. Design a Stack With Increment Operation ([LeetCode 1381](https://leetcode.com/problems/design-a-stack-with-increment-operation/), Medium)

**Problem:** Build a stack that holds at most `maxSize` items. `push(x)` does nothing when the stack is full. `pop()` returns the top, or -1 if the stack is empty. `increment(k, val)` adds `val` to the bottom `k` items, or to all items if there are fewer than `k`.

**Example:** with the items `1, 2, 3` (bottom first), `increment(2, 100)` gives `101, 102, 3`.

**Pattern:** Design: data structure

**How to recognize it:** It is a stack plus one operation that changes **many items at once**. Items are only read when they are popped, so the change can wait until then.

**Brute force:** Loop over the bottom `k` items and add `val` to each. `increment` then costs O(k), which can be the whole stack.

**Key idea:** Keep a second array, `pending`. `pending[i]` means "add this to every item at positions 0 to i". So `increment` changes one number, at position `min(k, size) - 1`. When you pop position `i`, you add `pending[i]` to the result. The items below still need it, so you move it down to `pending[i - 1]`.

The invariant: **the real value of item i is `values[i]` plus the sum of `pending[j]` for all `j` from `i` to the top.** Moving the top tag down by one keeps that sum the same for every item that stays.

**Dry run:** on a stack with `maxSize = 3`. Arrays show the bottom first.

| Operation | values | pending | Real stack | Returns |
|---|---|---|---|---|
| `push(1)` | [1] | [0] | [1] | |
| `push(2)` | [1,2] | [0,0] | [1,2] | |
| `pop()` | [1] | [0] | [1] | 2 |
| `push(2)` | [1,2] | [0,0] | [1,2] | |
| `push(3)` | [1,2,3] | [0,0,0] | [1,2,3] | |
| `push(4)` | [1,2,3] | [0,0,0] | [1,2,3] | full, ignored |
| `increment(5,100)` | [1,2,3] | [0,0,100] | [101,102,103] | |
| `increment(2,100)` | [1,2,3] | [0,100,100] | [201,202,103] | |
| `pop()` | [1,2] | [0,200] | [201,202] | 103 |
| `pop()` | [1] | [200] | [201] | 202 |
| `pop()` | [] | [] | [] | 201 |
| `pop()` | [] | [] | [] | -1 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class CustomStack {
    int capacity;
    vector<int> values;
    vector<int> pending;  // pending[i]: still to be added to every item at positions 0..i

public:
    CustomStack(int maxSize) : capacity(maxSize) {}

    void push(int x) {
        if ((int)values.size() == capacity) return;
        values.push_back(x);
        pending.push_back(0);  // earlier increments must not touch a new item
    }

    int pop() {
        if (values.empty()) return -1;
        int carried = pending.back();
        int result = values.back() + carried;
        values.pop_back();
        pending.pop_back();
        if (!pending.empty()) pending.back() += carried;  // the items below still need it
        return result;
    }

    void increment(int k, int val) {
        int highest = min(k, (int)values.size()) - 1;  // -1 when the stack is empty
        if (highest >= 0) pending[highest] += val;
    }
};

int main() {
    CustomStack stack(3);
    stack.push(1);
    stack.push(2);
    assert(stack.pop() == 2);
    stack.push(2);
    stack.push(3);
    stack.push(4);  // ignored: full
    stack.increment(5, 100);
    stack.increment(2, 100);
    assert(stack.pop() == 103);
    assert(stack.pop() == 202);
    assert(stack.pop() == 201);
    assert(stack.pop() == -1);

    CustomStack small(2);
    small.increment(4, 9);  // empty: nothing happens
    small.push(5);
    small.increment(2, 10);
    small.push(6);  // must not receive the +10
    assert(small.pop() == 6);
    assert(small.pop() == 15);
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time for every operation, because each one touches at most two positions. O(`maxSize`) space for the two arrays. Within the LeetCode limits the values stay small, so `int` is enough.

**Edge cases:** `increment` on an empty stack; `k` larger than the size; a push right after an increment; a push on a full stack.

**Follow-up:** "Add an operation that adds `val` to **all** items." Call `increment` with `k` equal to the current size, so the tag goes on the top position. One shared offset, as in section 3, also works.

### P2. Smallest Number in Infinite Set ([LeetCode 2336](https://leetcode.com/problems/smallest-number-in-infinite-set/), Medium)

**Problem:** A set starts with every positive integer. `popSmallest()` removes and returns the smallest number in it. `addBack(num)` puts the positive number `num` back, if it is not already there.

**Example:** `popSmallest()` gives 1, then 2. After `addBack(1)`, the next calls give 1, then 3.

**Pattern:** Design: data structure, Ordered set

**How to recognize it:** "Infinite" means you cannot store the contents. "Smallest" plus "add back" means you need an ordered collection of the returned numbers.

**Brute force:** Keep a true or false flag for each number up to a fixed limit, and scan from 1 on every pop. Each pop costs O(limit), and a truly infinite set has no limit.

**Key idea:** At any moment the set has two parts. One part is **every number from `nextFresh` upward**, which one integer describes. The other part is a few smaller numbers that were added back, kept in a `set`. Every number in the `set` is smaller than `nextFresh`, so if the `set` is not empty, its first element is the answer.

**Dry run:**

| Operation | returned (the set) | nextFresh | Returns |
|---|---|---|---|
| start | {} | 1 | |
| `addBack(2)` | {} | 1 | 2 is already there |
| `popSmallest()` | {} | 2 | 1 |
| `popSmallest()` | {} | 3 | 2 |
| `popSmallest()` | {} | 4 | 3 |
| `addBack(1)` | {1} | 4 | |
| `popSmallest()` | {} | 4 | 1 |
| `popSmallest()` | {} | 5 | 4 |
| `popSmallest()` | {} | 6 | 5 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class SmallestInfiniteSet {
    int nextFresh = 1;  // every number >= nextFresh is in the set
    set<int> returned;  // numbers < nextFresh that were added back

public:
    SmallestInfiniteSet() {}

    int popSmallest() {
        if (returned.empty()) return nextFresh++;
        int smallest = *returned.begin();  // smaller than every fresh number
        returned.erase(returned.begin());
        return smallest;
    }

    void addBack(int num) {
        // A number >= nextFresh was never removed. A set ignores a second copy.
        if (num < nextFresh) returned.insert(num);
    }
};

int main() {
    SmallestInfiniteSet numbers;
    numbers.addBack(2);
    assert(numbers.popSmallest() == 1);
    assert(numbers.popSmallest() == 2);
    assert(numbers.popSmallest() == 3);
    numbers.addBack(1);
    assert(numbers.popSmallest() == 1);
    assert(numbers.popSmallest() == 4);
    assert(numbers.popSmallest() == 5);

    numbers.addBack(3);
    numbers.addBack(3);   // twice: must come out only once
    numbers.addBack(2);
    numbers.addBack(50);  // never removed: nothing to do
    assert(numbers.popSmallest() == 2);
    assert(numbers.popSmallest() == 3);
    assert(numbers.popSmallest() == 6);
    cout << "All tests passed\n";
}
```

**Complexity:** Let m be the size of `returned`. Both operations take O(log m) time or less. Space is O(m), and m is at most the number of `addBack` calls.

**Edge cases:** `addBack` before any pop; the same number added back twice; adding back a number that was never popped.

**Follow-up:** "Can you use a heap?" Yes: a min-heap of returned numbers, plus a hash set that blocks a second copy. You only ever remove the smallest, which a heap does well.

### P3. Maximum Frequency Stack ([LeetCode 895](https://leetcode.com/problems/maximum-frequency-stack/), Hard)

**Problem:** `push(val)` adds a value. `pop()` removes and returns the most frequent value. On a tie, it returns the tied value that is closest to the top. `pop` is never called on an empty stack.

**Example:** after pushing `5, 7, 5, 7, 4, 5`, four pops return `5, 7, 5, 4`. The first is 5 (three copies). Then 5 and 7 both have two copies, and a 7 is closer to the top.

**Pattern:** Design: data structure, Frequency counting

**How to recognize it:** "Most frequent" asks for grouping by count. "Closest to the top" on a tie says that each group must remember arrival order, so each group is a stack.

**Brute force:** Keep a plain `vector`. On each pop, count every value, scan down from the top for a value with the highest count, and erase it. Each pop costs O(n) on average if you count with a hash map.

**Key idea:** Keep `frequency[val]`, and one stack for each count. When a value reaches count f, push it on group f. Do **not** remove it from the lower groups. Those entries stand for its lower copies, which are still in the stack.

- The highest frequency M is simply the number of groups.
- A value is in group M exactly when it has M copies now. Its entry there stands for its top-most copy.
- Entries in a group are in push order. So the last entry of group M is the tied copy closest to the top.
- A value in group f is also in groups 1 to f - 1. So no group below the highest one is ever empty.

**Dry run:**

| Operation | Group 1 | Group 2 | Group 3 | Returns |
|---|---|---|---|---|
| `push(5)` | 5 | | | |
| `push(7)` | 5 7 | | | |
| `push(5)` | 5 7 | 5 | | |
| `push(7)` | 5 7 | 5 7 | | |
| `push(4)` | 5 7 4 | 5 7 | | |
| `push(5)` | 5 7 4 | 5 7 | 5 | |
| `pop()` | 5 7 4 | 5 7 | | 5 |
| `pop()` | 5 7 4 | 5 | | 7 |
| `pop()` | 5 7 4 | | | 5 |
| `pop()` | 5 7 | | | 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class FreqStack {
    unordered_map<int, int> frequency;
    vector<vector<int>> groups;  // groups[f - 1]: values that reached count f, in push order

public:
    FreqStack() {}

    void push(int val) {
        int f = ++frequency[val];
        if (f > (int)groups.size()) groups.push_back({});  // a new highest count
        groups[f - 1].push_back(val);
    }

    int pop() {
        int val = groups.back().back();
        groups.back().pop_back();
        if (groups.back().empty()) groups.pop_back();  // the highest count drops by one
        if (--frequency[val] == 0) frequency.erase(val);
        return val;
    }
};

// The simple model: one vector, scanned on every pop. The vector must not be empty.
int slowPop(vector<int>& items) {
    map<int, int> count;
    int best = 0;
    for (int v : items) best = max(best, ++count[v]);
    int i = (int)items.size() - 1;
    while (count[items[i]] != best) i--;
    int val = items[i];
    items.erase(items.begin() + i);
    return val;
}

int main() {
    FreqStack stack;
    for (int v : {5, 7, 5, 7, 4, 5}) stack.push(v);
    for (int expected : {5, 7, 5, 4}) assert(stack.pop() == expected);

    FreqStack single;
    single.push(0);
    assert(single.pop() == 0);
    single.push(1);  // reusable after it becomes empty
    single.push(2);
    assert(single.pop() == 2 && single.pop() == 1);

    mt19937 rng(12345);
    FreqStack fast;
    vector<int> model;
    for (int step = 0; step < 3000; step++) {
        if (model.empty() || rng() % 100 < 55) {
            int v = rng() % 5;
            fast.push(v);
            model.push_back(v);
        } else {
            int expected = slowPop(model);
            assert(fast.pop() == expected);
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** `push` and `pop` take O(1) amortized time on average, because of the hash map and the vector growth. Space is O(n) for n items now in the stack, since each item has one entry in one group.

**Edge cases:** all values different (one group, so it acts as a normal stack); all values equal (every group holds one entry); push again after the stack becomes empty.

**Follow-up:** "Can you do it with a heap?" Yes. Push the triple (count, push time, value) into a max-heap, and keep the count map. The largest triple is the answer, at O(log n) for each operation. The groups are better because counts change only by 1.

### P4. Max Stack ([LeetCode 716](https://leetcode.com/problems/max-stack/), Hard, Premium)

**Problem:** Build a stack with `push`, `pop`, `top`, `peekMax` (read the largest value) and `popMax` (remove and return the largest value; with several copies, remove the one closest to the top). `top` must be O(1) and the others O(log n). The stack is not empty when you read or remove.

**Example:** push `5, 1, 5`. `popMax()` returns 5 and leaves `5, 1`. Now `top()` is 1 and `peekMax()` is 5.

**Pattern:** Design: data structure, Ordered set, Lazy deletion

**How to recognize it:** Two orders are needed at once: arrival order (`top`, `pop`) and value order (`peekMax`, `popMax`). `popMax` removes from the **middle** of the stack.

**Brute force:** Use a `vector`. `peekMax` and `popMax` scan every item, so they cost O(n). Storing "maximum so far" with each level makes `peekMax` fast, but after `popMax` you must rebuild every level above the removed item. That is still O(n).

**Key idea:** Keep two structures, one for each order. Design A updates both at once.

- `order`: a `std::list` (a doubly linked list) with the top at the back. Erasing one node costs O(1), and iterators to the **other** nodes stay valid. In a `vector`, items would shift.
- `positions`: a `map` from each value to the iterators of its copies, oldest first.

```text
order (bottom to top):  5(a) <-> 1(b) <-> 5(c)      a, b, c name the nodes

positions:   1 -> [b]
             5 -> [a, c]      the largest key; its last entry c is the top-most 5
```

`pop` and `popMax` do the same job: "remove the top-most copy of value x". For `pop`, x is the back of the list. For `popMax`, x is the largest key. In both cases the node is the last iterator stored under x.

**Dry run:**

| Operation | order (bottom first) | positions | Returns |
|---|---|---|---|
| `push(5)` | 5a | 5:[a] | |
| `push(1)` | 5a 1b | 1:[b] 5:[a] | |
| `push(5)` | 5a 1b 5c | 1:[b] 5:[a,c] | |
| `top()` | 5a 1b 5c | no change | 5 |
| `popMax()` | 5a 1b | 1:[b] 5:[a] | 5 |
| `top()` | 5a 1b | no change | 1 |
| `peekMax()` | 5a 1b | no change | 5 |
| `pop()` | 5a | 5:[a] | 1 |
| `top()` | 5a | no change | 5 |

**Design B (lazy):** Use a `vector` as the stack and a max-heap, and give each push a new id. The heap holds (value, id) pairs, so among equal values the larger id, which is the top-most copy, comes first. A removal takes the item out of **one** structure and writes its id in `removed`. The other structure drops it when it reaches the top. After every removal, clean both tops, so `top` and `peekMax` always read a live item.

```text
operation        stack (value#id)   heap holds     removed
push(5)          5#0                5#0            {}
push(1)          5#0 1#1            5#0 1#1        {}
popMax() -> 5    5#0 1#1            1#1            {0}     5#0 is dead but buried
pop() -> 1       empty              empty          {}      both dead entries surfaced
```

One set serves both sides, because an id is in `removed` only while exactly one structure still holds it.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Design A: both structures are updated at once.
class MaxStack {
    list<int> order;  // back = top of the stack
    map<int, vector<list<int>::iterator>> positions;  // value -> its nodes, oldest first

    void removeTopCopy(int value) {
        auto entry = positions.find(value);
        order.erase(entry->second.back());
        entry->second.pop_back();
        if (entry->second.empty()) positions.erase(entry);  // or peekMax would report it
    }

public:
    MaxStack() {}

    void push(int x) {
        order.push_back(x);
        positions[x].push_back(prev(order.end()));
    }
    int pop() {
        int x = order.back();
        removeTopCopy(x);
        return x;
    }
    int top() { return order.back(); }
    int peekMax() { return positions.rbegin()->first; }
    int popMax() {
        int x = peekMax();
        removeTopCopy(x);
        return x;
    }
};

// Design B: remove from one structure, and mark the id for the other.
class LazyMaxStack {
    vector<pair<int, int>> items;        // (value, id), back = top
    priority_queue<pair<int, int>> heap; // (value, id), largest first
    unordered_set<int> removed;          // ids that one structure still has to drop
    int nextId = 0;

    // After this, both tops are live.
    void clean() {
        while (!items.empty() && removed.erase(items.back().second)) items.pop_back();
        while (!heap.empty() && removed.erase(heap.top().second)) heap.pop();
    }

public:
    void push(int x) {
        items.push_back({x, nextId});
        heap.push({x, nextId});
        nextId++;
    }
    int pop() {
        auto [value, id] = items.back();
        items.pop_back();
        removed.insert(id);  // the heap still holds it
        clean();
        return value;
    }
    int top() { return items.back().first; }
    int peekMax() { return heap.top().first; }
    int popMax() {
        auto [value, id] = heap.top();
        heap.pop();
        removed.insert(id);  // the stack still holds it
        clean();
        return value;
    }
};

template <class Stack>
void test() {
    Stack stack;
    stack.push(5);
    stack.push(1);
    stack.push(5);
    assert(stack.top() == 5);
    assert(stack.popMax() == 5);
    assert(stack.top() == 1);  // the top-most 5 left, not the bottom one
    assert(stack.peekMax() == 5);
    assert(stack.pop() == 1);
    assert(stack.top() == 5);
    assert(stack.popMax() == 5);  // now empty
    stack.push(-7);
    assert(stack.top() == -7 && stack.peekMax() == -7);

    // Random calls, compared with a plain vector.
    mt19937 rng(7);
    Stack fast;
    vector<int> model;
    for (int step = 0; step < 4000; step++) {
        int choice = rng() % 6;
        if (model.empty() || choice <= 1) {
            int x = (int)(rng() % 7) - 3;
            fast.push(x);
            model.push_back(x);
        } else if (choice == 2) {
            assert(fast.pop() == model.back());
            model.pop_back();
        } else if (choice == 3) {
            assert(fast.top() == model.back());
        } else if (choice == 4) {
            assert(fast.peekMax() == *max_element(model.begin(), model.end()));
        } else {
            auto it = max_element(model.rbegin(), model.rend());  // top-most maximum
            assert(fast.popMax() == *it);
            model.erase(next(it).base());
        }
    }
}

int main() {
    test<MaxStack>();
    test<LazyMaxStack>();
    cout << "All tests passed\n";
}
```

**Complexity:** Space is O(n) in design A. In design A, `top` and `peekMax` are O(1), and `push`, `pop` and `popMax` are O(log n). In design B, `top` and `peekMax` are O(1), `push` is O(log m) and the two removals are amortized O(log m) on average (it uses a hash set). Here m is the number of entries stored, dead ones included, so memory can grow with the total number of pushes. Design A meets the required bounds in every call (apart from rare vector growth). Design B meets them only as amortized bounds, so say this in the interview.

**Edge cases:** several copies of the maximum; the maximum is on top; removing the only copy of a value; negative values.

**Follow-up:** "Add `popMin`." In design A, nothing new is stored: the smallest key is `positions.begin()`. Design B needs a second heap, and each removal must then be marked for two structures, so erasing an id at the first cleanup is wrong. Keep one set of marks for each structure.

### P5. Dinner Plate Stacks ([LeetCode 1172](https://leetcode.com/problems/dinner-plate-stacks/), Hard)

**Problem:** Stacks stand in a row, numbered from 0, and each holds at most `capacity` values. `push(val)` uses the leftmost stack with room. `pop()` takes from the rightmost non-empty stack. `popAtStack(index)` takes from one chosen stack. Both pops return -1 if there is nothing to take.

**Example:** with `capacity = 2`, pushing `1, 2, 3, 4, 5` gives `[1,2] [3,4] [5]`. `popAtStack(0)` returns 2, and the next push goes into stack 0.

**Pattern:** Design: data structure, Ordered set

**How to recognize it:** "Leftmost stack with room" is a smallest-free-place question. `popAtStack` creates holes anywhere in the row, so one "current stack" pointer is not enough.

**Brute force:** Keep a `vector` of stacks. `push` scans from the left for room, and `pop` scans from the right for a value. With s stacks, each call can cost O(s).

**Key idea:** Answer each question with its own tool.

- Leftmost stack with room: an ordered set `notFull` of the indexes of existing stacks that have room. If it is empty, create a new stack at the right end.
- Rightmost non-empty stack: keep the rule that **the last stack in the vector is never empty**. After a pop, delete empty stacks from the right end, and delete their indexes from `notFull`. Then `pop()` is just `popAtStack(last index)`.

**Dry run:** `capacity = 2`. Each stack shows its bottom first.

| Operation | Stacks | notFull | Returns |
|---|---|---|---|
| `push(1)` | [1] | {0} | |
| `push(2)` | [1,2] | {} | |
| `push(3)` | [1,2] [3] | {1} | |
| `push(4)` | [1,2] [3,4] | {} | |
| `push(5)` | [1,2] [3,4] [5] | {2} | |
| `popAtStack(0)` | [1] [3,4] [5] | {0,2} | 2 |
| `push(20)` | [1,20] [3,4] [5] | {2} | |
| `push(21)` | [1,20] [3,4] [5,21] | {} | |
| `popAtStack(0)` | [1] [3,4] [5,21] | {0} | 20 |
| `popAtStack(2)` | [1] [3,4] [5] | {0,2} | 21 |
| `pop()` | [1] [3,4] | {0} | 5, stack 2 is deleted |
| `pop()` | [1] [3] | {0,1} | 4 |
| `pop()` | [1] | {0} | 3, stack 1 is deleted |
| `pop()` | none | {} | 1 |
| `pop()` | none | {} | -1 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class DinnerPlates {
    int capacity;
    vector<vector<int>> stacks;  // the last one is never empty between calls
    set<int> notFull;            // indexes of existing stacks that have room

public:
    DinnerPlates(int capacity) : capacity(capacity) {}

    void push(int val) {
        if (notFull.empty()) {
            notFull.insert((int)stacks.size());
            stacks.push_back({});
        }
        int index = *notFull.begin();
        stacks[index].push_back(val);
        if ((int)stacks[index].size() == capacity) notFull.erase(notFull.begin());
    }

    int pop() { return popAtStack((int)stacks.size() - 1); }  // index -1 when no stacks

    int popAtStack(int index) {
        if (index < 0 || index >= (int)stacks.size() || stacks[index].empty()) return -1;
        int val = stacks[index].back();
        stacks[index].pop_back();
        notFull.insert(index);
        while (!stacks.empty() && stacks.back().empty()) {
            notFull.erase((int)stacks.size() - 1);  // this index no longer exists
            stacks.pop_back();
        }
        return val;
    }
};

// Random calls, compared with a model that scans and never deletes a stack.
void randomTest(int capacity) {
    mt19937 rng(capacity);
    DinnerPlates fast(capacity);
    vector<vector<int>> model;
    auto takeFrom = [&](int index) {
        if (index < 0 || index >= (int)model.size() || model[index].empty()) return -1;
        int val = model[index].back();
        model[index].pop_back();
        return val;
    };
    for (int step = 0; step < 3000; step++) {
        int choice = rng() % 10;
        if (choice < 5) {
            int val = 1 + rng() % 100;
            size_t i = 0;
            while (i < model.size() && (int)model[i].size() == capacity) i++;
            if (i == model.size()) model.push_back({});
            model[i].push_back(val);
            fast.push(val);
        } else if (choice < 7) {
            int last = (int)model.size() - 1;
            while (last >= 0 && model[last].empty()) last--;
            assert(fast.pop() == takeFrom(last));
        } else {
            int index = rng() % (model.size() + 1);
            assert(fast.popAtStack(index) == takeFrom(index));
        }
    }
}

int main() {
    DinnerPlates plates(2);
    for (int v : {1, 2, 3, 4, 5}) plates.push(v);
    assert(plates.popAtStack(0) == 2);
    plates.push(20);
    plates.push(21);
    assert(plates.popAtStack(0) == 20);
    assert(plates.popAtStack(2) == 21);
    for (int expected : {5, 4, 3, 1, -1}) assert(plates.pop() == expected);

    DinnerPlates single(1);
    assert(single.pop() == -1 && single.popAtStack(100000) == -1);
    for (int v : {1, 2, 3}) single.push(v);
    assert(single.popAtStack(1) == 2);
    assert(single.popAtStack(1) == -1);  // an empty stack in the middle
    assert(single.pop() == 3);           // deletes two stacks at once
    single.push(4);
    assert(single.popAtStack(1) == 4);
    assert(single.pop() == 1);

    for (int capacity = 1; capacity <= 3; capacity++) randomTest(capacity);
    cout << "All tests passed\n";
}
```

**Complexity:** With s stacks in the row, `push` is O(log s) amortized. `pop` and `popAtStack` are also amortized O(log s): one call may delete many empty stacks, but each deleted stack was created by one earlier push, and it is deleted only once. Space is O(n + s) for n stored values.

**Edge cases:** `capacity = 1`; an index far past the last stack; popping an empty stack in the middle; one pop that deletes several empty stacks.

**Follow-up:** "Can a min-heap replace the set?" Yes, but a heap cannot delete an index from its middle, so the index of a removed stack stays there. Add an index only for a new stack, or when a full stack gets room. When the top index is past the end of the vector, all the others are too, so clear the heap before you create a new stack. The set is easier to get right.

## Common pitfalls

1. **Losing the lazy tag on pop.** Wrong: `pending.pop_back();` and nothing else. The items below lose their increment. Fix: add the removed tag to the new top tag.

2. **Tagging an empty stack.** Wrong: `pending[min(k, size) - 1] += val;` without a check. With size 0 the index is -1. Fix: update only if the index is at least 0.

3. **Handing out one number twice.** In the infinite set, `returned.insert(num)` without the test `num < nextFresh` stores a number that is still fresh. It comes out too early, before smaller numbers, and then again when `nextFresh` reaches it. A `priority_queue` has the same problem when a number is added back twice. Fix: keep the test, and block second copies with a set.

4. **Moving a value between frequency groups.** Wrong: when a value goes from group 1 to group 2, erase it from group 1. Its lower copy is still in the stack, and the arrival order of that copy is lost. Fix: only add to the higher group. Remove only from the highest group, on pop.

5. **Marking a value as dead, not an item.** Wrong: `removed.insert(value)`. With two equal values, you cannot tell which one left. Fix: give each push a unique id, and mark ids.

6. **Using `size()` with lazy deletion.** `line.size()` and `heap.size()` include dead entries. Fix: keep a count or a set of live items. Also clean the top before you read it.

7. **Saving positions inside a `vector` that loses middle items.** After an `erase`, later items shift, so saved indexes point to the wrong items, and saved iterators from that point on are invalid. Fix: use `std::list`, or never erase and use lazy deletion.

8. **Deleting an empty stack but keeping its index.** In Dinner Plate Stacks, a deleted index left in `notFull` can make a later `push` write past the end of the vector. Fix: every change to `stacks` must be matched in `notFull`.

## Practice list

- [ ] [Build an Array With Stack Operations](https://leetcode.com/problems/build-an-array-with-stack-operations/) (LeetCode 1441, Medium): push each number in turn, and pop it at once if the target skips it.
- [ ] [Design Browser History](https://leetcode.com/problems/design-browser-history/) (LeetCode 1472, Medium): a vector, a current index and an end boundary. Forward history is dropped by moving the boundary.
- [ ] [Seat Reservation Manager](https://leetcode.com/problems/seat-reservation-manager/) (LeetCode 1845, Medium): the same boundary plus returned numbers as P2.
- [ ] [Design Circular Queue](https://leetcode.com/problems/design-circular-queue/) (LeetCode 622, Medium): a fixed array, a front index and a count.
- [ ] [Product of the Last K Numbers](https://leetcode.com/problems/product-of-the-last-k-numbers/) (LeetCode 1352, Medium): store the product up to each level and divide two of them. Start again after a zero.
- [ ] [Design Bitset](https://leetcode.com/problems/design-bitset/) (LeetCode 2166, Medium): a lazy `flipped` flag and a count of ones.
- [ ] [Online Stock Span](https://leetcode.com/problems/online-stock-span/) (LeetCode 901, Medium): a monotonic stack that stores a span with each price.
- [ ] [Design a Number Container System](https://leetcode.com/problems/design-a-number-container-system/) (LeetCode 2349, Medium): two maps in sync, one from index to number and one from number to its indexes.
- [ ] [Design Front Middle Back Queue](https://leetcode.com/problems/design-front-middle-back-queue/) (LeetCode 1670, Medium): two deques that you rebalance after every call.
- [ ] [Design Task Manager](https://leetcode.com/problems/design-task-manager/) (LeetCode 3408, Medium): a map by task id, plus an ordered set or a lazy max-heap by priority.
- [ ] [Implement Router](https://leetcode.com/problems/implement-router/) (LeetCode 3508, Medium): a queue, a set against duplicates, and sorted times for each destination.
- [ ] [Sequentially Ordinal Rank Tracker](https://leetcode.com/problems/sequentially-ordinal-rank-tracker/) (LeetCode 2102, Hard): two heaps around the boundary of the next query.
- [ ] [Finding MK Average](https://leetcode.com/problems/finding-mk-average/) (LeetCode 1825, Hard): a queue of the last m values, and three multisets that stay in sync with it.

## Interview questions

<details>
<summary><strong>Q1. In the increment stack, why is it enough to move a tag down by one position?</strong></summary>

A tag at position i means "add this to all items from 0 to i". When item i is popped, the items that still need the tag are 0 to i - 1. That is exactly what the same tag means at position i - 1, so I add it there. One addition replaces a loop over all those items.

</details>

<details>
<summary><strong>Q2. Why does Max Stack use <code>std::list</code> and not <code>std::vector</code>?</strong></summary>

`popMax` removes an item from the middle. In a list that costs O(1) once I have the iterator, and iterators to other nodes stay valid, so I can keep them in the map. In a vector the later items shift, which costs O(n) and makes saved positions wrong. The price of a list is an extra allocation for each node and poor memory locality (the nodes are scattered in memory).

</details>

<details>
<summary><strong>Q3. When do you choose lazy deletion over removing at once?</strong></summary>

I choose it when a structure cannot remove from the middle, such as a heap or a queue, or when I want simple code. I mark the item by a unique id and drop it when it reaches the top. The cost becomes amortized, and dead items use memory until they surface. If memory must follow the number of live items, I remove at once with a list or an ordered set, or I rebuild the structure when too many entries are dead.

</details>

<details>
<summary><strong>Q4. In the frequency stack, why do you not need to search for the new highest frequency after a pop?</strong></summary>

A value in group f also has entries in all the groups below f. So the groups from 1 to the highest are all non-empty. When the highest group becomes empty, the new highest is the one directly below it. With the groups in a vector, I only drop the last element.

</details>

<details>
<summary><strong>Q5. <code>serve</code> has a loop. How can you call it O(1)?</strong></summary>

One call can skip many dead tickets, so its worst case is O(n). But each ticket enters the queue once and leaves it once. Over any sequence of calls, the total number of loop steps is at most the number of joins. So the amortized cost is O(1), on average because of the hash set.

</details>

<details>
<summary><strong>Q6. How would you make one of these classes safe to use from several threads?</strong></summary>

The simplest correct way is one mutex (a lock that only one thread can hold at a time) that every public method locks for its whole body, because the two structures must change together. A read method that also cleans dead entries changes data, so it needs the same exclusive lock. Finer locks are possible, but I would first measure whether the single lock is a real problem. See [concurrency basics](06-concurrency-basics.md).

</details>
