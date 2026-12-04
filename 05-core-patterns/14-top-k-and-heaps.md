# Top K With Heaps

> **Level:** Intermediate · **Priority:** T1 · **Time:** 240 min · **Read first:** [Heaps and priority queues from zero](../07-trees/11-heap-from-zero.md) · **Next:** [Two heaps](15-two-heaps.md)

A heap hands you the smallest or largest item of a changing group, fast. This chapter shows the problem shapes built on that one skill: keep the k best, repeatedly take the best, and schedule tasks.

## Quick revision

- A **heap** (in C++, `priority_queue`) reads the top in O(1), and pushes or pops in O(log n).
- **k largest:** keep a **min-heap** of size k. Its top is the weakest kept item, the one to throw out.
- **k smallest or k closest:** keep a **max-heap** of size k.
- The loop is: push the new item, then pop if the size is more than k.
- The top of the size-k min-heap is the **k-th largest**.
- Size-k heap: O(n log k) time, O(k) space, and it works on a stream.
- `priority_queue` is a **max-heap** by default. `greater<T>` makes a min-heap.
- A comparator `cmp(a, b)` returns true when `a` must come out **after** `b`.
- Pass "a is better than b" as the comparator, and the **worst** item is on top.
- **Top k frequent:** count first. Then use a heap of size k, or buckets indexed by count for O(n).
- **Simulation:** pop the best, change it, push it back.
- **Cooldown:** a max-heap of ready items plus a queue of resting items.
- **Tasks that arrive over time:** sort by arrival, keep the ready ones in a heap.
- **Pick k, score = sum of a times min of b:** sort by b descending, keep the k largest a in a min-heap.
- **Take now, undo later:** accept every item, and when a limit breaks, drop the worst accepted one from a heap.

## How to recognize it

Ask these three questions. If all three answers are yes, use a heap.

1. Do you need the **smallest or largest** item, judged by one clear rule?
2. Do you need it **more than once**: k times, or after every step?
3. Is one full sort **not enough** (the group changes while you work), or **wasteful** (only k items matter)?

| Words in the problem | What they tell you |
|---|---|
| "k largest", "k-th largest", "top k" | Min-heap of size k |
| "k smallest", "k closest" | Max-heap of size k |
| "k-th largest after each new number", "stream" | Keep the size-k heap alive between calls |
| "k most frequent" | Count first, then a heap of size k or buckets |
| "each turn, take the two heaviest", "choose the largest pile" | Heap simulation: pop, change, push back |
| "apply the operation exactly k times, minimize the total" | Greedy with a max-heap, if taking the best now is safe |
| "no two adjacent characters are equal", "at least distance k apart" | Max-heap of remaining counts, plus a waiting queue |
| "tasks arrive at time t", "the CPU picks the shortest available" | Sort by arrival, heap of the ready tasks |
| "sum of the chosen speeds times the minimum efficiency" | Sort by the "minimum" value, heap on the "sum" value |
| "you have a few ladders (or refuels) to use as late as you like" | Take now, undo the worst choice later |
| "each element is at most k places from its sorted place" | Min-heap of size k + 1 |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| The k-th largest of a fixed array, asked once, and O(n) average time is wanted | [Quickselect](../04-sorting-searching/03-quick-sort-and-quickselect.md) | It splits the array around pivots and never builds a heap. |
| All items are known, and you process each once in sorted order | [Sorting](../04-sorting-searching/05-custom-sorting.md) | Nothing new arrives, so one sort is simpler. |
| The keys are small whole numbers, such as counts from 1 to n | [Counting or bucket sort](../04-sorting-searching/04-non-comparison-sorts.md) | The key can be an array index, so no comparing is needed. |
| The maximum of every sliding window | [Monotonic queue](13-monotonic-queue.md) | O(n) in total. A heap needs O(n log n). |
| The **median** of a stream | [Two heaps](15-two-heaps.md) | The median is in the middle, so you need one heap for each half. |
| Merge k sorted lists, or the k-th smallest pair sum | [K-way merge](16-k-way-merge.md) | The input is already sorted in pieces. Only the front of each piece goes in the heap. |
| Delete any item, or find the next value above x | [Ordered set](19-ordered-set-patterns.md) | A heap only knows its top. |
| Taking the best item now can give a wrong total | [Dynamic programming](../09-dynamic-programming/01-dp-from-zero.md) | A heap only speeds up a greedy choice. It cannot make a wrong greedy right. |
| The next greater element to the right of each item | [Monotonic stack](12-monotonic-stack.md) | The question depends on position, not on a global best. |

### Which heap shape is it?

```mermaid
flowchart TD
A["You need the best item many times"] --> B{"Do you only keep k items?"}
B -- "yes" --> C["Size-k heap, worst kept item on top"]
B -- "no" --> D{"Does an item come back after you take it?"}
D -- "yes, at once" --> E["Simulation: pop, change, push"]
D -- "yes, after a rest" --> F["Heap plus waiting queue"]
D -- "no" --> G{"What else shapes the choice?"}
G -- "items arrive over time" --> H["Sort by arrival, heap of ready items"]
G -- "a second value, such as a minimum" --> I["Sort by one key, heap on the other"]
G -- "a limit that your choices can break" --> J["Take now, undo the worst later"]
```

## 1. The idea in plain English

Think of a leaderboard with room for only 3 players. A new player arrives. You do not need to rank everyone who ever played. You need one question: **who is the weakest of the 3 on the board?** If the newcomer is better, that player leaves.

A **min-heap** is a heap with the smallest item on top. A **max-heap** has the largest item on top. A **stream** is data that arrives one item at a time.

Find the **3 largest** numbers in this stream:

```text
numbers: 5, 1, 8, 3, 9, 2
```

The rule: push the new number. If the heap now holds 4 numbers, pop the smallest.

| New number | Heap after push | Popped | Heap kept (smallest first) | Top = 3rd largest so far |
|---|---|---|---|---|
| 5 | {5} | none | {5} | not yet 3 numbers |
| 1 | {1, 5} | none | {1, 5} | not yet 3 numbers |
| 8 | {1, 5, 8} | none | {1, 5, 8} | 1 |
| 3 | {1, 3, 5, 8} | 1 | {3, 5, 8} | 3 |
| 9 | {3, 5, 8, 9} | 3 | {5, 8, 9} | 5 |
| 2 | {2, 5, 8, 9} | 2 | {5, 8, 9} | 5 |

(The braces list what is inside. A real heap does not keep this order in its array.)

The 3 largest are 5, 8 and 9. The 3rd largest is 5, and it sits on top. You never stored more than 4 numbers.

## 2. Why a min-heap for the k largest

This feels backwards. You want large numbers, so why a heap that shows the smallest?

Because the question you ask again and again is not "who is the best?". It is **"who do I throw out?"**. Among the kept numbers, you throw out the smallest. A min-heap puts exactly that one on top.

```text
kept = {5, 8, 9}, a new 7 arrives

min-heap: top is 5.  7 beats 5, so 5 leaves.        kept = {7, 8, 9}   correct
max-heap: top is 9.  It cannot show you the 5.      no cheap way to evict
```

**Why no answer is lost:** a number is popped only when k other kept numbers are at least as large. Later numbers cannot change that. So it can never be needed among the k largest.

The mirror rule: for the **k smallest**, keep a **max-heap** of size k, because the largest kept number is the first to go.

## 3. Comparators in `priority_queue`

A **comparator** is a function that decides the order of two items. The full type is `priority_queue<Type, vector<Type>, Compare>`.

The rule to remember: `cmp(a, b) == true` means **`a` comes out after `b`**.

| You write | `cmp(a, b)` means | On top |
|---|---|---|
| nothing (`less<int>`) | a < b | the largest |
| `greater<int>` | a > b | the smallest |
| your own "a is better than b" | a ranks before b | the **worst** |
| your own "a is worse than b" | a ranks after b | the **best** |

The third row is what a size-k heap needs. Write the order you want in the answer, give it to the heap, and the item to evict is on top.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Returns the k best items, best first. better(a, b) means "a ranks before b".
template <class T, class Better>
vector<T> bestK(const vector<T>& items, int k, Better better) {
    priority_queue<T, vector<T>, Better> kept(better);  // top = worst kept item
    for (const T& item : items) {
        kept.push(item);
        if ((int)kept.size() > k) kept.pop();
    }
    vector<T> result;
    while (!kept.empty()) {
        result.push_back(kept.top());
        kept.pop();
    }
    reverse(result.begin(), result.end());  // they came out worst first
    return result;
}

int main() {
    vector<int> numbers = {5, 1, 8, 3, 9, 2};
    assert(bestK(numbers, 3, greater<int>()) == (vector<int>{9, 8, 5}));  // 3 largest
    assert(bestK(numbers, 2, less<int>()) == (vector<int>{1, 2}));        // 2 smallest
    assert(bestK(numbers, 0, less<int>()).empty());
    assert(bestK(numbers, 10, less<int>()).size() == 6);  // k larger than n

    // Two rules: higher score first, then the smaller name.
    using Player = pair<int, string>;
    auto better = [](const Player& a, const Player& b) {
        if (a.first != b.first) return a.first > b.first;
        return a.second < b.second;  // never use <= : equal items must give false
    };
    vector<Player> players = {{70, "ana"}, {90, "raj"}, {70, "bo"}, {90, "li"}};
    assert(bestK(players, 3, better) == (vector<Player>{{90, "li"}, {90, "raj"}, {70, "ana"}}));
    cout << "All tests passed\n";
}
```

A shortcut you will see often: pairs compare by the first value, then the second. So `priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>>` is a min-heap by `(time, index)` with no custom comparator.

## 4. Heap, sort, quickselect or buckets

n is the number of items.

| Method | Time | Extra space | Choose it when |
|---|---|---|---|
| Sort everything | O(n log n) | depends on the sort | The data is fixed and you want it all in order, or n is small |
| Size-k heap | O(n log k) | O(k) | k is much smaller than n, or data arrives as a stream |
| Heapify all into a max-heap, pop k largest | O(n + k log n) | O(n), or O(1) if you may reorder the input | All data is in memory |
| [Quickselect](../04-sorting-searching/03-quick-sort-and-quickselect.md) | O(n) average, O(n^2) worst | O(1) with a loop | One query, fixed data, you may reorder it |
| Buckets | O(n + range) | O(n + range) | Keys are whole numbers in a small range |

(**Heapify** means turning an unordered array into a heap, which costs O(n).)

For n = 1,000,000 and k = 10, `log2 k` is about 3 and `log2 n` is about 20. The size-k heap also holds at most 11 items. When k is close to n, it has no advantage over sorting.

**A heap beats sorting** when the group changes between questions. Sorting again after every new item costs O(n log n) each time, or O(n) if you insert into a sorted array. A heap costs O(log n).

## 5. Greedy with a heap

A **greedy** method takes the choice that looks best now and never goes back. When "best" changes after each choice, a heap finds it:

```text
repeat k times:
    x = pop the best item
    use x
    if something is left of x: push it back
```

**You must have a reason why this is safe.** Take piles `[9, 5]` and `k = 2` operations. One operation removes half of a pile, rounded down. List what each pile can give, one operation after another:

```text
pile 9 can give: 4, 2, 1, 1, 0 ...      the gains of one pile never grow
pile 5 can give: 2, 1, 1, 0 ...
greedy takes 4, then the best of {2, 2}:    total 6, the largest possible
```

Each pile offers a list of gains that never increases. Taking the largest gain on offer, k times, collects the k largest gains of all lists. No other choice can total more.

Now coins `{1, 3, 4}` and amount 6. Greedy takes 4, 1, 1 (three coins). The best is 3 and 3. Here an early choice damages the later ones, so greedy fails and you need DP. See [Greedy foundations](../06-recursion-backtracking-greedy/06-greedy-foundations.md) for exchange arguments.

**Take now, undo later** (often called **regret greedy**) is a second form, and it needs a reason too. You accept items as you meet them. When a limit breaks, you give back the accepted item that hurts most, and a heap finds it. [P10](#p10-furthest-building-you-can-reach-leetcode-1642-medium) uses it.

## 6. Task scheduling with a heap

Scheduling questions ask "what runs next?". First find out why a task may be **unavailable**.

| Why a task cannot run yet | Structure | Example |
|---|---|---|
| It has not arrived | Array sorted by arrival time, plus a heap of ready tasks | [P9](#p9-single-threaded-cpu-leetcode-1834-medium) |
| The same type ran too recently (a **cooldown**) | Max-heap of remaining counts, plus a queue of resting types | [P8](#p8-reorganize-string-leetcode-767-medium), [P12](#p12-rearrange-string-k-distance-apart-leetcode-358-hard-premium) |
| Nothing blocks it, but deadlines may be missed | Accept in deadline order, drop the worst from a heap | [Classic greedy algorithms](../06-recursion-backtracking-greedy/07-greedy-classics.md) |

The cooldown cycle looks like this:

```mermaid
flowchart LR
A["ready: max-heap by count"] -- "pop and run" --> B["running"]
B -- "copies left" --> C["resting: FIFO queue"]
C -- "rest is over" --> A
```

A plain queue is enough for the resting tasks. They all rest equally long, so they finish resting in the order they started. (**FIFO** means first in, first out.)

If idle slots are allowed and you only need the **length** of the schedule, there is a counting formula. See Task Scheduler in [Classic greedy algorithms](../06-recursion-backtracking-greedy/07-greedy-classics.md).

## 7. Solved problems

### P1. Kth Largest Element in a Stream ([LeetCode 703](https://leetcode.com/problems/kth-largest-element-in-a-stream/), Easy)

**Problem:** Design a class that starts with `k` and some numbers. Each call `add(val)` adds a number and returns the k-th largest of all numbers so far.

**Example:** `k = 3`, start `[4, 5, 8, 2]`. `add(3)` returns `4`, because the sorted list is `8, 5, 4, 3, 2`.

**Pattern:** Top K with heap

**How to recognize it:** "k-th largest", asked again after every new number. The group keeps growing, and only the top k matter.

**Brute force:** Keep all numbers and sort on every call: O(n log n) per call.

**Key idea:** Keep a min-heap with only the k largest numbers. Its top is the k-th largest.

**Dry run:** `k = 3`, start `[4, 5, 8, 2]`. The constructor feeds the numbers in one by one, and ends with `{4, 5, 8}`.

| Call | After push | Popped | Heap kept | Returns |
|---|---|---|---|---|
| add(3) | {3, 4, 5, 8} | 3 | {4, 5, 8} | 4 |
| add(5) | {4, 5, 5, 8} | 4 | {5, 5, 8} | 5 |
| add(10) | {5, 5, 8, 10} | 5 | {5, 8, 10} | 5 |
| add(9) | {5, 8, 9, 10} | 5 | {8, 9, 10} | 8 |
| add(4) | {4, 8, 9, 10} | 4 | {8, 9, 10} | 8 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class KthLargest {
    priority_queue<int, vector<int>, greater<int>> kept;  // the k largest, smallest on top
    int k;

public:
    KthLargest(int k, vector<int>& nums) : k(k) {
        for (int x : nums) add(x);
    }

    int add(int val) {
        kept.push(val);
        if ((int)kept.size() > k) kept.pop();  // k numbers beat it, so it is never needed again
        return kept.top();
    }
};

int main() {
    vector<int> start = {4, 5, 8, 2};
    KthLargest scores(3, start);
    assert(scores.add(3) == 4);
    assert(scores.add(5) == 5);
    assert(scores.add(10) == 5);
    assert(scores.add(9) == 8);
    assert(scores.add(4) == 8);

    vector<int> none;
    KthLargest first(1, none);  // starts empty
    assert(first.add(-3) == -3);
    assert(first.add(-7) == -3);

    vector<int> same = {7, 7};
    KthLargest repeats(3, same);  // one number short until the first add
    assert(repeats.add(7) == 7);
    cout << "All tests passed\n";
}
```

**Complexity:** O(log k) per `add`, and O(n log k) for the constructor. O(k) space.

**Edge cases:** fewer than `k` numbers at the start. LeetCode allows only one number short, so the first `add` fills the heap before it returns. Equal numbers count separately.

**Follow-up:** "Can you also remove a number?" This heap cannot refill, because it threw the smaller numbers away. Keep them all, for example in two `multiset`s (see [ordered sets](19-ordered-set-patterns.md)): the top `k` and the rest.

### P2. Last Stone Weight ([LeetCode 1046](https://leetcode.com/problems/last-stone-weight/), Easy)

**Problem:** Repeatedly smash the two heaviest stones. Equal stones both vanish. Otherwise one stone with the difference remains. Return the last weight, or 0 if none is left.

**Example:** `[2, 7, 4, 1, 8, 1]` gives `1`. First 8 and 7 become 1, then 4 and 2 become 2, then 2 and 1 become 1, then 1 and 1 vanish. One stone of weight 1 remains.

**Pattern:** Heap simulation

**How to recognize it:** "Each turn, choose the two heaviest", and the result goes back into the pile.

**Brute force:** Sort before every turn: O(n^2 log n).

**Key idea:** A max-heap gives the two heaviest by popping twice. Push the difference back.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int lastStoneWeight(vector<int>& stones) {
        priority_queue<int> heap(stones.begin(), stones.end());  // O(n) build
        while (heap.size() > 1) {
            int heavy = heap.top();
            heap.pop();
            int second = heap.top();
            heap.pop();
            if (heavy != second) heap.push(heavy - second);
        }
        return heap.empty() ? 0 : heap.top();
    }
};

int main() {
    Solution solution;
    vector<int> a = {2, 7, 4, 1, 8, 1}, one = {1}, pair = {2, 2}, b = {10, 4, 2, 10};
    assert(solution.lastStoneWeight(a) == 1);
    assert(solution.lastStoneWeight(one) == 1);
    assert(solution.lastStoneWeight(pair) == 0);  // nothing left
    assert(solution.lastStoneWeight(b) == 2);     // the 10s vanish, then 4 - 2
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time, because each turn removes at least one stone and costs O(log n). O(n) space.

**Edge cases:** one stone; all stones cancel.

### P3. Sort a nearly sorted array (Classic, Medium)

**Problem:** Every element is at most `k` positions away from its place in the sorted array. Sort the array.

**Example:** `a = [2, 6, 3, 12, 56, 8]`, `k = 2` gives `[2, 3, 6, 8, 12, 56]`.

**Pattern:** Top K with heap

**How to recognize it:** "At most k positions away" means the next sorted value is always within a short distance.

**Brute force:** Sort normally in O(n log n). It ignores the promise.

**Key idea:** The value for sorted position `i` is now at index `i + k` or earlier. So once you have read up to `i + k`, the smallest unwritten value you hold is the right one. Keep those values in a min-heap.

**Dry run:** `k = 2`. As soon as the heap holds 3 values, write out the smallest.

| Read | Heap after push | Written | Heap after |
|---|---|---|---|
| 2 | {2} | none | {2} |
| 6 | {2, 6} | none | {2, 6} |
| 3 | {2, 3, 6} | 2 | {3, 6} |
| 12 | {3, 6, 12} | 3 | {6, 12} |
| 56 | {6, 12, 56} | 6 | {12, 56} |
| 8 | {8, 12, 56} | 8 | {12, 56} |
| end | | 12, then 56 | {} |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

void sortNearlySorted(vector<int>& a, int k) {  // k >= 0, and the promise must hold
    priority_queue<int, vector<int>, greater<int>> window;
    int write = 0;  // write never passes the read position, so no unread value is lost
    for (int x : a) {
        window.push(x);
        if ((int)window.size() > k) {
            a[write++] = window.top();
            window.pop();
        }
    }
    while (!window.empty()) {
        a[write++] = window.top();
        window.pop();
    }
}

int main() {
    vector<int> a = {2, 6, 3, 12, 56, 8};
    sortNearlySorted(a, 2);
    assert(a == (vector<int>{2, 3, 6, 8, 12, 56}));

    vector<int> empty;
    sortNearlySorted(empty, 3);
    assert(empty.empty());

    vector<int> sorted = {1, 2, 3};
    sortNearlySorted(sorted, 0);  // k = 0 means already sorted
    assert(sorted == (vector<int>{1, 2, 3}));

    vector<int> far = {3, 3, 1, 4};  // the 1 moves the full distance, with duplicates
    sortNearlySorted(far, 2);
    assert(far == (vector<int>{1, 3, 3, 4}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log k) time for `k >= 2`, because the heap never holds more than `k + 1` values. For smaller `k` it is O(n). O(k) extra space.

**Follow-up:** "Why not insertion sort?" It costs O(n * k), fine only for tiny `k`.

### P4. Top K Frequent Elements ([LeetCode 347](https://leetcode.com/problems/top-k-frequent-elements/), Medium)

**Problem:** Return the `k` values that appear most often, in any order. The answer is guaranteed to be unique.

**Example:** `nums = [1,1,1,2,2,3]`, `k = 2` gives `[1, 2]`, with 3 and 2 copies.

**Pattern:** Top K with heap, Counting or bucket sort

**How to recognize it:** "k most frequent" is top k where the key is a count. So count first.

**Brute force:** Count, then sort all `m` distinct values by count: O(n + m log m). The problem asks for better than O(n log n), and `m` can equal `n`.

**Key idea:** There are two good ways. With a **heap**, keep a min-heap of `(count, value)` with size `k`. With **buckets**, use the fact that a count is a whole number from 1 to `n`. Make a list for each count, and read the lists from `n` downwards.

```text
nums = [1,1,1,2,2,3]
bucket index (count):   1     2     3     4   5   6
values:                [3]   [2]   [1]   []  []  []
read from 6 down:  take 1, take 2, now we have k = 2
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {  // buckets
public:
    vector<int> topKFrequent(vector<int>& nums, int k) {
        unordered_map<int, int> count;
        for (int x : nums) count[x]++;
        vector<vector<int>> buckets(nums.size() + 1);  // index = how many copies
        for (auto& [value, c] : count) buckets[c].push_back(value);
        vector<int> result;
        for (int c = (int)nums.size(); c >= 1; c--) {
            for (int value : buckets[c]) {
                if ((int)result.size() < k) result.push_back(value);
            }
        }
        return result;
    }
};

class HeapSolution {
public:
    vector<int> topKFrequent(vector<int>& nums, int k) {
        unordered_map<int, int> count;
        for (int x : nums) count[x]++;
        priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> kept;
        for (auto& [value, c] : count) {
            kept.push({c, value});  // count first, so the rarest kept value is on top
            if ((int)kept.size() > k) kept.pop();
        }
        vector<int> result;
        while (!kept.empty()) {
            result.push_back(kept.top().second);
            kept.pop();
        }
        return result;
    }
};

template <class S>
vector<int> run(vector<int> nums, int k) {
    vector<int> result = S().topKFrequent(nums, k);
    sort(result.begin(), result.end());  // any order is allowed
    return result;
}

int main() {
    assert(run<Solution>({1, 1, 1, 2, 2, 3}, 2) == (vector<int>{1, 2}));
    assert(run<HeapSolution>({1, 1, 1, 2, 2, 3}, 2) == (vector<int>{1, 2}));
    assert(run<Solution>({1}, 1) == (vector<int>{1}));
    assert(run<HeapSolution>({5, 6}, 2) == (vector<int>{5, 6}));  // k = all distinct values
    assert(run<Solution>({4, 4, -1, -1, -1, 9}, 1) == (vector<int>{-1}));
    assert(run<HeapSolution>({4, 4, -1, -1, -1, 9}, 1) == (vector<int>{-1}));
    cout << "All tests passed\n";
}
```

**Complexity:** Buckets: O(n) time on average (the hash map) and O(n) space. Heap: O(n + m log k) time on average, O(m + k) space.

**Follow-up:** "The numbers arrive forever." Bucket sort would rebuild each time. Keep the counts in a map and an ordered set of `(count, value)`, and update both for each number.

### P5. K Closest Points to Origin ([LeetCode 973](https://leetcode.com/problems/k-closest-points-to-origin/), Medium)

**Problem:** Given points on a plane, return the `k` points closest to `(0, 0)`, in any order.

**Example:** `[[3,3],[5,-1],[-2,4]]`, `k = 2` gives `[[3,3],[-2,4]]`. The squared distances are 18, 26 and 20.

**Pattern:** Top K with heap

**How to recognize it:** "k closest" is "k smallest", with distance as the key.

**Brute force:** Sort all points by distance: O(n log n).

**Key idea:** Keep a **max-heap** of size `k`, so the farthest kept point is on top. Compare squared distances `x*x + y*y`. A square root does not change the order, and it brings in decimals.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<vector<int>> kClosest(vector<vector<int>>& points, int k) {
        priority_queue<pair<int, int>> kept;  // (squared distance, index), farthest on top
        for (int i = 0; i < (int)points.size(); i++) {
            int x = points[i][0], y = points[i][1];
            kept.push({x * x + y * y, i});  // at most 2 * 10^8, fits in int
            if ((int)kept.size() > k) kept.pop();
        }
        vector<vector<int>> result;
        while (!kept.empty()) {
            result.push_back(points[kept.top().second]);
            kept.pop();
        }
        return result;
    }
};

vector<vector<int>> closest(vector<vector<int>> points, int k) {
    vector<vector<int>> result = Solution().kClosest(points, k);
    sort(result.begin(), result.end());
    return result;
}

int main() {
    using Points = vector<vector<int>>;
    assert(closest({{3, 3}, {5, -1}, {-2, 4}}, 2) == (Points{{-2, 4}, {3, 3}}));
    assert(closest({{1, 3}, {-2, 2}}, 1) == (Points{{-2, 2}}));
    assert(closest({{1, 1}}, 1) == (Points{{1, 1}}));
    assert(closest({{10000, 10000}, {-10000, -10000}, {0, 0}}, 1) == (Points{{0, 0}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log k) time. O(k) space besides the output.

**Follow-up:** "Can you do O(n) on average?" Yes, with [quickselect](../04-sorting-searching/03-quick-sort-and-quickselect.md) on the squared distances. It needs all points in memory. The heap also works on a stream.

### P6. Top K Frequent Words ([LeetCode 692](https://leetcode.com/problems/top-k-frequent-words/), Medium)

**Problem:** Return the `k` most frequent words, most frequent first. Words with equal counts go in alphabetical order.

**Example:** `["i","love","leetcode","i","love","coding"]`, `k = 2` gives `["i","love"]`.

**Pattern:** Top K with heap

**How to recognize it:** "k most frequent" plus a tie rule and a required output order. The work is in the comparator.

**Brute force:** Sort all `m` distinct words with that comparator: O(m log m) comparisons.

**Key idea:** Define `better(a, b)`: a higher count, or an equal count and a smaller word. Give it to a heap of size `k`. The worst kept word is on top. Words pop out worst first, so reverse.

**Dry run:** counts are `i` 2, `love` 2, `leetcode` 1, `coding` 1. Say the map gives them in the order below.

| Push | Kept after push | Worst, popped | Kept |
|---|---|---|---|
| leetcode (1) | leetcode | none | leetcode |
| love (2) | leetcode, love | none | leetcode, love |
| coding (1) | leetcode, love, coding | leetcode (ties coding, later in the alphabet) | love, coding |
| i (2) | love, coding, i | coding (lowest count) | love, i |

Popping gives `love`, then `i`. Reversed: `i`, `love`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<string> topKFrequent(vector<string>& words, int k) {
        unordered_map<string, int> count;
        for (const string& w : words) count[w]++;
        using Entry = pair<int, string>;  // (count, word)
        auto better = [](const Entry& a, const Entry& b) {
            if (a.first != b.first) return a.first > b.first;
            return a.second < b.second;
        };
        priority_queue<Entry, vector<Entry>, decltype(better)> kept(better);
        for (const auto& [word, c] : count) {
            kept.push({c, word});
            if ((int)kept.size() > k) kept.pop();
        }
        vector<string> result;
        while (!kept.empty()) {
            result.push_back(kept.top().second);
            kept.pop();
        }
        reverse(result.begin(), result.end());
        return result;
    }
};

int main() {
    Solution solution;
    vector<string> a = {"i", "love", "leetcode", "i", "love", "coding"};
    assert(solution.topKFrequent(a, 2) == (vector<string>{"i", "love"}));
    vector<string> b = {"the", "day", "is", "sunny", "the", "the", "the", "sunny", "is", "is"};
    assert(solution.topKFrequent(b, 4) == (vector<string>{"the", "is", "sunny", "day"}));
    vector<string> tie = {"b", "aa", "a"};
    assert(solution.topKFrequent(tie, 2) == (vector<string>{"a", "aa"}));  // a prefix comes first
    vector<string> one = {"x"};
    assert(solution.topKFrequent(one, 1) == (vector<string>{"x"}));
    cout << "All tests passed\n";
}
```

**Complexity:** With word length at most `L`: O(n * L) on average to count, then O(m * L * log k) for the heap. O(m * L) space.

**Edge cases:** all counts equal, so only the alphabet decides.

### P7. Remove Stones to Minimize the Total ([LeetCode 1962](https://leetcode.com/problems/remove-stones-to-minimize-the-total/), Medium)

**Problem:** Exactly `k` times, choose a pile with `x` stones and remove `x / 2` of them, rounded down. Return the smallest possible total left.

**Example:** `piles = [5,4,9]`, `k = 2` gives `12`. Halve 9 to 5, then halve a 5 to 3. The piles are 3, 4 and 5.

**Pattern:** Greedy, Heap simulation

**How to recognize it:** An operation repeated `k` times, a total to minimize, and a changed pile that can be chosen again.

**Brute force:** Scan for the largest pile each time: O(n * k), up to 10^10 steps at the limits.

**Key idea:** Always halve the largest pile. The gains of one pile never grow, so [section 5](#5-greedy-with-a-heap) shows that this is safe.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minStoneSum(vector<int>& piles, int k) {
        priority_queue<int> heap(piles.begin(), piles.end());
        int total = accumulate(piles.begin(), piles.end(), 0);  // at most 10^9, fits in int
        while (k-- > 0) {
            int x = heap.top();
            heap.pop();
            total -= x / 2;
            heap.push(x - x / 2);
        }
        return total;
    }
};

int main() {
    Solution solution;
    vector<int> a = {5, 4, 9}, b = {4, 3, 6, 7}, one = {1}, big = {10000};
    assert(solution.minStoneSum(a, 2) == 12);
    assert(solution.minStoneSum(b, 3) == 12);       // removes 3, 3 and 2 from 20
    assert(solution.minStoneSum(one, 5) == 1);      // half of 1 rounds down to 0
    assert(solution.minStoneSum(big, 100000) == 1);  // stuck at 1
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + k log n) time. O(n) space.

**Follow-up:** "Stop early?" When the top is 1, nothing can change, so you may break.

### P8. Reorganize String ([LeetCode 767](https://leetcode.com/problems/reorganize-string/), Medium)

**Problem:** Reorder the letters of `s` so that no two neighbors are equal. Return `""` if it cannot be done.

**Example:** `"aab"` gives `"aba"`. `"aaab"` gives `""`.

**Pattern:** Greedy, Heap simulation

**How to recognize it:** "Rearrange so that equal items do not touch." The letter with the most copies left is the hardest to place.

**Brute force:** Try all orderings: O(n!).

**Key idea:** Pop the letter with the most copies left and write it. Hold it back for one turn, so it cannot be chosen twice in a row. If the heap runs empty while the held letter still has copies, return `""`.

**Why it never gets stuck by mistake:** with `r` places left, keep two limits. No letter has more than `r / 2` copies rounded up. The held letter has at most `r / 2` rounded down. Both hold at the start if any answer exists (see the follow-up), and they mean a free letter remains. Write the largest free letter, with `c` copies. It becomes held with `c - 1`, which fits the new lower limit. Any other free letter has at most `c` copies, and the two together have at most `r`, so it has at most `r / 2`. The old held letter already did. So both limits stay true.

**Dry run:** `s = "aaabbc"`. Ties go to the larger letter, because that is how pairs compare.

| Heap before | Written | Returns to heap | Now held | Result |
|---|---|---|---|---|
| a3, b2, c1 | a | none | a2 | `a` |
| b2, c1 | b | a2 | b1 | `ab` |
| a2, c1 | a | b1 | a1 | `aba` |
| c1, b1 | c | a1 | c0 | `abac` |
| b1, a1 | b | none | b0 | `abacb` |
| a1 | a | none | a0 | `abacba` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    string reorganizeString(string s) {
        vector<int> count(26, 0);
        for (char c : s) count[c - 'a']++;
        priority_queue<pair<int, char>> ready;  // (copies left, letter)
        for (int i = 0; i < 26; i++) {
            if (count[i] > 0) ready.push({count[i], char('a' + i)});
        }
        pair<int, char> held{0, 'a'};  // the letter just written
        string result;
        while (!ready.empty()) {
            auto [left, letter] = ready.top();
            ready.pop();
            result += letter;
            if (held.first > 0) ready.push(held);  // it has rested for one turn
            held = {left - 1, letter};
        }
        return result.size() == s.size() ? result : "";
    }
};

bool valid(const string& s, const string& result) {
    for (int i = 1; i < (int)result.size(); i++) {
        if (result[i] == result[i - 1]) return false;
    }
    return is_permutation(s.begin(), s.end(), result.begin(), result.end());
}

int main() {
    Solution solution;
    assert(solution.reorganizeString("aab") == "aba");
    assert(solution.reorganizeString("aaab") == "");
    assert(solution.reorganizeString("z") == "z");
    assert(valid("aaabbc", solution.reorganizeString("aaabbc")));
    assert(valid("aaabb", solution.reorganizeString("aaabb")));  // exactly at the limit
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because the heap holds at most 26 letters, so each step is constant work. For an alphabet of size `A` it is O(n log A). O(1) space besides the output.

**Follow-up:** "When is it possible?" Exactly when the highest count is at most `(n + 1) / 2`, rounded down. It is needed, because copies of one letter cannot touch, so they can fill at most every second place. It is enough: write all letters in one line, with equal letters side by side and the most frequent letter first. Put that line into places 0, 2, 4, ... and then 1, 3, 5, .... This also gives a solution with no heap.

### P9. Single-Threaded CPU ([LeetCode 1834](https://leetcode.com/problems/single-threaded-cpu/), Medium)

**Problem:** Each task has an arrival time and a duration. A free CPU takes the arrived task with the shortest duration (ties: smaller index) and runs it to the end. Return the order of the indexes.

**Example:** `[[1,2],[2,4],[3,2],[4,1]]` gives `[0,2,3,1]`.

**Pattern:** Heap simulation, Sorting

**How to recognize it:** Tasks become available over time, and each choice picks the best among the available ones.

**Brute force:** For each choice, scan all tasks: O(n^2).

**Key idea:** Sort the indexes by arrival. Move every arrived task into a min-heap of `(duration, index)`. If the heap is empty, jump the clock to the next arrival.

**Dry run:**

| Clock | Newly ready as (duration, index) | Chosen | Clock after |
|---|---|---|---|
| 0, idle, jump to 1 | (2,0) | task 0 | 3 |
| 3 | (4,1), (2,2) | task 2 | 5 |
| 5 | (1,3) | task 3 | 6 |
| 6 | none | task 1 | 10 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> getOrder(vector<vector<int>>& tasks) {
        int n = tasks.size();
        vector<int> byArrival(n);
        iota(byArrival.begin(), byArrival.end(), 0);
        sort(byArrival.begin(), byArrival.end(),
             [&](int a, int b) { return tasks[a][0] < tasks[b][0]; });
        priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> ready;
        vector<int> order;
        long long clock = 0;  // can reach about 10^14
        int next = 0;
        while ((int)order.size() < n) {
            // Nothing can run, so skip the idle time in one step.
            if (ready.empty()) clock = max(clock, (long long)tasks[byArrival[next]][0]);
            while (next < n && tasks[byArrival[next]][0] <= clock) {
                int i = byArrival[next++];
                ready.push({tasks[i][1], i});
            }
            auto [duration, i] = ready.top();
            ready.pop();
            order.push_back(i);
            clock += duration;
        }
        return order;
    }
};

vector<int> orderOf(vector<vector<int>> tasks) { return Solution().getOrder(tasks); }

int main() {
    assert(orderOf({{1, 2}, {2, 4}, {3, 2}, {4, 1}}) == (vector<int>{0, 2, 3, 1}));
    assert(orderOf({{7, 10}, {7, 12}, {7, 5}, {7, 4}, {7, 2}}) == (vector<int>{4, 3, 2, 0, 1}));
    assert(orderOf({{5, 1}, {1, 1}}) == (vector<int>{1, 0}));  // idle gap, unsorted input
    int big = 1000000000;
    assert(orderOf({{big, big}, {big, big}, {big, big}}) == (vector<int>{0, 1, 2}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for the sort and the heap. O(n) space.

**Edge cases:** gaps with no task; many tasks arriving together; a clock too large for `int`.

### P10. Furthest Building You Can Reach ([LeetCode 1642](https://leetcode.com/problems/furthest-building-you-can-reach/), Medium)

**Problem:** You walk along buildings from left to right. A climb needs either bricks equal to the height difference, or one ladder of any length. Going down is free. Return the furthest index you can reach.

**Example:** `heights = [4,2,7,6,9,14,12]`, `bricks = 5`, `ladders = 1` gives `4`.

**Pattern:** Regret greedy, Top K with heap

**How to recognize it:** A few "free passes" must cover the biggest costs, but you meet the costs one at a time and do not know which will be biggest.

**Brute force:** Try bricks or ladder for every climb: O(2^n).

**Key idea:** Give every climb a ladder first. When you use one ladder too many, take back the ladder from the **smallest** climb and pay it with bricks. So the ladders always cover the largest climbs seen, which spends the fewest bricks possible. If even that is more than you have, nobody can reach this building.

**Dry run:**

| Move | Climb | Heap of climbs on ladders | Bricks left |
|---|---|---|---|
| 0 to 1 | down | {} | 5 |
| 1 to 2 | 5 | {5} | 5 |
| 2 to 3 | down | {5} | 5 |
| 3 to 4 | 3 | {3, 5}, give back 3: {5} | 2 |
| 4 to 5 | 5 | {5, 5}, give back 5: {5} | -3, so stop at 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int furthestBuilding(vector<int>& heights, int bricks, int ladders) {
        priority_queue<int, vector<int>, greater<int>> onLadders;  // smallest climb on top
        for (int i = 0; i + 1 < (int)heights.size(); i++) {
            int climb = heights[i + 1] - heights[i];
            if (climb <= 0) continue;
            onLadders.push(climb);
            if ((int)onLadders.size() > ladders) {
                bricks -= onLadders.top();  // cheapest climb to pay by hand
                onLadders.pop();
                if (bricks < 0) return i;
            }
        }
        return (int)heights.size() - 1;
    }
};

int reach(vector<int> h, int bricks, int ladders) {
    return Solution().furthestBuilding(h, bricks, ladders);
}

int main() {
    assert(reach({4, 2, 7, 6, 9, 14, 12}, 5, 1) == 4);
    assert(reach({4, 12, 2, 7, 3, 18, 20, 3, 19}, 10, 2) == 7);
    assert(reach({14, 3, 19, 3}, 17, 0) == 3);
    assert(reach({7}, 0, 0) == 0);          // one building
    assert(reach({1, 2, 100}, 1, 1) == 2);  // the ladder moves to the later, bigger climb
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log(L + 1)) time and O(L) space, where `L` is the smaller of `ladders` and the number of climbs.

**Follow-up:** "Can you spend bricks first?" Yes, if you can undo. Keep the climbs paid with bricks in a max-heap. When bricks go below zero, put a ladder on the largest one and take its bricks back. With no ladder left, stop.

### P11. Maximum Subsequence Score ([LeetCode 2542](https://leetcode.com/problems/maximum-subsequence-score/), Medium)

**Problem:** From two arrays of length `n`, choose `k` indexes. The score is the sum of their `nums1` values times the minimum of their `nums2` values. Return the largest score.

**Example:** `nums1 = [1,3,3,2]`, `nums2 = [2,1,3,4]`, `k = 3` gives `12`: indexes 0, 2, 3 give `(1+3+2) * 2`.

**Pattern:** Sorting, Top K with heap

**How to recognize it:** Choose `k` items. The score mixes a **sum** of one property with the **minimum** of another.

**Brute force:** Try all groups of size `k`, at O(k) each: exponential.

**Key idea:** Sort the pairs by `nums2`, largest first. Say the current pair sets the minimum. Its partners must come from the pairs seen so far, and you want the largest `nums1` among them. That is a size-k min-heap with a running sum.

**Why it is exact:** the heap may have just dropped the current pair. Then its `k` pairs all have a `nums2` at least as large, so `sum * current` is **not more** than their real score. And for the best group, at its smallest `nums2`, the heap's sum is **at least** that group's sum. So the largest value computed is exactly the answer.

**Dry run:** pairs sorted as `(nums2, nums1)`, `k = 3`.

| Pair | Heap of nums1 | Sum | Score | Best |
|---|---|---|---|---|
| (4, 2) | {2} | 2 | not yet 3 | 0 |
| (3, 3) | {2, 3} | 5 | not yet 3 | 0 |
| (2, 1) | {1, 2, 3} | 6 | 6 * 2 = 12 | 12 |
| (1, 3) | push 3, drop 1: {2, 3, 3} | 8 | 8 * 1 = 8 | 12 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    long long maxScore(vector<int>& nums1, vector<int>& nums2, int k) {
        vector<pair<int, int>> items;  // (nums2, nums1)
        for (int i = 0; i < (int)nums1.size(); i++) items.push_back({nums2[i], nums1[i]});
        sort(items.rbegin(), items.rend());  // largest nums2 first
        priority_queue<int, vector<int>, greater<int>> kept;
        long long sum = 0, best = 0;
        for (auto [low, value] : items) {
            kept.push(value);
            sum += value;
            if ((int)kept.size() > k) {
                sum -= kept.top();
                kept.pop();
            }
            if ((int)kept.size() == k) best = max(best, sum * low);
        }
        return best;
    }
};

long long score(vector<int> a, vector<int> b, int k) { return Solution().maxScore(a, b, k); }

int main() {
    assert(score({1, 3, 3, 2}, {2, 1, 3, 4}, 3) == 12);
    assert(score({4, 2, 3, 1, 1}, {7, 5, 10, 9, 6}, 1) == 30);
    assert(score({0}, {5}, 1) == 0);
    assert(score({100000, 100000}, {100000, 100000}, 2) == 20000000000LL);  // needs long long
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for the sort, plus O(n log k) for the heap. O(n) space.

**Edge cases:** `k = 1` (the best single product); `k = n` (no choice at all); equal `nums2` values.

### P12. Rearrange String k Distance Apart ([LeetCode 358](https://leetcode.com/problems/rearrange-string-k-distance-apart/), Hard, Premium)

**Problem:** Reorder the letters of `s` so that equal letters are at least `k` positions apart. Return `""` if impossible.

**Example:** `s = "aabbcc"`, `k = 3` can give `"abcabc"`. `s = "aaabc"`, `k = 3` gives `""`.

**Pattern:** Greedy, Heap simulation

**How to recognize it:** "Equal letters at least `k` apart" is a cooldown: a written letter must rest. It is [P8](#p8-reorganize-string-leetcode-767-medium) with a longer rest (P8 is `k = 2`).

**Brute force:** Try all orderings: O(n!).

**Key idea:** Write the ready letter with the most copies left, because it needs the most room. Then it joins a FIFO queue. When the queue holds `k` entries, release the front one. A letter written at position `p` is then usable again at `p + k`. This greedy finds an answer whenever one exists. The full proof is long, so in an interview explain the idea and state the condition in the follow-up.

**Dry run:** `"aabbcc"`, `k = 3`. The first three picks are `c`, `b`, `a`, and the queue becomes `c1, b1, a1`. It has 3 entries, so `c1` returns. Next `c` is written, `b1` returns, and so on. The result is `"cbacba"`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    string rearrangeString(string s, int k) {
        vector<int> count(26, 0);
        for (char c : s) count[c - 'a']++;
        priority_queue<pair<int, char>> ready;
        for (int i = 0; i < 26; i++) {
            if (count[i] > 0) ready.push({count[i], char('a' + i)});
        }
        queue<pair<int, char>> resting;
        string result;
        while (!ready.empty()) {
            auto [left, letter] = ready.top();
            ready.pop();
            result += letter;
            resting.push({left - 1, letter});  // even with 0 left, it marks a position
            if ((int)resting.size() >= k) {    // with k = 0 or 1 it returns at once
                if (resting.front().first > 0) ready.push(resting.front());
                resting.pop();
            }
        }
        return result.size() == s.size() ? result : "";
    }
};

bool valid(const string& s, const string& result, int k) {
    vector<int> last(26, -1000000);
    for (int i = 0; i < (int)result.size(); i++) {
        if (i - last[result[i] - 'a'] < k) return false;
        last[result[i] - 'a'] = i;
    }
    return is_permutation(s.begin(), s.end(), result.begin(), result.end());
}

int main() {
    Solution solution;
    assert(solution.rearrangeString("aabbcc", 3) == "cbacba");
    assert(solution.rearrangeString("aaabc", 3) == "");
    assert(valid("aaadbbcc", solution.rearrangeString("aaadbbcc", 2), 2));
    assert(solution.rearrangeString("aaa", 0) == "aaa");  // no rule at all
    assert(valid("aaabbbcd", solution.rearrangeString("aaabbbcd", 3), 3));  // exactly fits
    assert(solution.rearrangeString("aaabbbc", 3) == "");  // one letter short
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log A) time for an alphabet of size `A = 26`, so O(n). O(A) space besides the output.

**Follow-up:** "When does an answer exist?" Let `m` be the highest count and `t` the number of letters with that count. An answer exists exactly when `(m - 1) * k + t <= n`.

- **Needed:** the `t` letters start at different places, so one of them starts at index `t - 1` or later. Its last copy is at least `(m - 1) * k` further on, and that index must be below `n`.
- **Enough:** make `m` blocks and put each of the `t` letters once in each, in the same order. Deal the other letters, most frequent first, one copy at a time, to the first `m - 1` blocks in turn. Join the blocks. Each of those `m - 1` blocks gets at least `k` letters. A letter with `m - 1` copies fills exactly one round, and a shorter letter that wraps around skips a block, so equal letters stay `k` apart.

For `"aaabbbcd"` and `k = 3`, the blocks are `abc`, `abd` and `ab`, which join to `abcabdab`.

### P13. Maximum Performance of a Team ([LeetCode 1383](https://leetcode.com/problems/maximum-performance-of-a-team/), Hard)

**Problem:** Choose **at most** `k` of `n` engineers. A team's performance is the sum of its speeds times its lowest efficiency. Return the maximum, modulo `10^9 + 7`.

**Example:** `speed = [2,10,3,1,5,8]`, `efficiency = [5,4,3,9,7,2]`, `k = 2` gives `60`: `(10 + 5) * 4`.

**Pattern:** Sorting, Top K with heap

**How to recognize it:** You pick up to `k` engineers, and the score is the **sum** of their speeds times the **lowest** efficiency. It is the "sum times minimum" shape of [P11](#p11-maximum-subsequence-score-leetcode-2542-medium).

**Brute force:** Try every team of up to `k` engineers: exponential.

**Key idea:** As in P11: sort by efficiency, largest first, and keep the largest speeds in a min-heap. Two things differ. A smaller team is allowed, so score after **every** engineer. And apply the modulo only to the **final** answer, because a remainder does not keep the order of numbers.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxPerformance(int n, vector<int>& speed, vector<int>& efficiency, int k) {
        vector<pair<int, int>> team;  // (efficiency, speed)
        for (int i = 0; i < n; i++) team.push_back({efficiency[i], speed[i]});
        sort(team.rbegin(), team.rend());
        priority_queue<int, vector<int>, greater<int>> kept;
        long long sum = 0, best = 0;
        for (auto [low, fast] : team) {
            kept.push(fast);
            sum += fast;
            if ((int)kept.size() > k) {
                sum -= kept.top();
                kept.pop();
            }
            best = max(best, sum * low);  // sum <= 10^10, so the product is at most 10^18
        }
        return best % 1000000007;
    }
};

int perform(vector<int> s, vector<int> e, int k) {
    return Solution().maxPerformance(s.size(), s, e, k);
}

int main() {
    vector<int> s = {2, 10, 3, 1, 5, 8}, e = {5, 4, 3, 9, 7, 2};
    assert(perform(s, e, 2) == 60);
    assert(perform(s, e, 3) == 68);
    assert(perform(s, e, 4) == 72);
    assert(perform(s, e, 1) == 40);               // best single engineer: 10 * 4
    assert(perform({1, 100}, {100, 1}, 2) == 101);  // (1 + 100) * 1 beats 1 * 100
    // 2 * 10^13 modulo 10^9 + 7
    assert(perform({100000, 100000}, {100000000, 100000000}, 2) == 999860007);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time. O(n) space.

## Common pitfalls

1. **Wrong heap for the job.** A max-heap of size `k` for the "k largest" pops your best item every time it overflows. Fix: keep the **worst** kept item on top.
2. **Pop before comparing.** "If the heap is full, pop, then push the new item" removes a kept item even when the new one is worse than all of them. Fix: push first, then pop.
3. **Comparator backwards, or with `<=`.** `cmp(a, b)` true means `a` comes out **later**. Equal items must give false. With `<=` the behavior is undefined.
4. **Reading an empty heap.** `top()` and `pop()` on an empty `priority_queue` are undefined behavior. Check `empty()` or `size()`, above all before a second pop.
5. **A reference kept across `pop`.** In `const auto& x = heap.top(); heap.pop();`, `x` refers to a place inside the heap. After the pop, that place holds another item or nothing valid. Copy first: `auto x = heap.top();`.
6. **Changing a priority behind the heap's back.** If the comparator reads an outside array such as `count[letter]`, and you change it while the letter is inside, the heap order breaks silently. Store the priority in the item. Pop, change, push.
7. **`int` for clocks, sums and products.** The CPU clock in P9 and the scores in P11 and P13 pass 2 billion. Use `long long`.

## Practice list

- [ ] [The K Weakest Rows in a Matrix](https://leetcode.com/problems/the-k-weakest-rows-in-a-matrix/) (LeetCode 1337, Easy): size-k max-heap of (soldiers, row).
- [ ] [Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) (LeetCode 215, Medium): size-k min-heap, then compare with quickselect.
- [ ] [Minimum Operations to Halve Array Sum](https://leetcode.com/problems/minimum-operations-to-halve-array-sum/) (LeetCode 2208, Medium): always halve the largest.
- [ ] [Distant Barcodes](https://leetcode.com/problems/distant-barcodes/) (LeetCode 1054, Medium): P8 with numbers.
- [ ] [Longest Happy String](https://leetcode.com/problems/longest-happy-string/) (LeetCode 1405, Medium): take the most frequent letter that is allowed now.
- [ ] [Total Cost to Hire K Workers](https://leetcode.com/problems/total-cost-to-hire-k-workers/) (LeetCode 2462, Medium): a heap for each end of the line.
- [ ] [Process Tasks Using Servers](https://leetcode.com/problems/process-tasks-using-servers/) (LeetCode 1882, Medium): one heap of free servers, one of busy servers.
- [ ] [Maximum Number of Events That Can Be Attended](https://leetcode.com/problems/maximum-number-of-events-that-can-be-attended/) (LeetCode 1353, Medium): each day, take the open event that ends first.
- [ ] [Course Schedule III](https://leetcode.com/problems/course-schedule-iii/) (LeetCode 630, Hard): take courses by deadline, drop the longest when late.
- [ ] [Minimum Number of Refueling Stops](https://leetcode.com/problems/minimum-number-of-refueling-stops/) (LeetCode 871, Hard): when stuck, use the biggest station already passed.
- [ ] [Minimum Cost to Hire K Workers](https://leetcode.com/problems/minimum-cost-to-hire-k-workers/) (LeetCode 857, Hard): sort by wage per quality, keep the smallest qualities.
- [ ] [Meeting Rooms III](https://leetcode.com/problems/meeting-rooms-iii/) (LeetCode 2402, Hard): free rooms by number, busy rooms by end time.

## Interview questions

<details>
<summary><strong>Q1. Why do you use a min-heap to find the k largest?</strong></summary>

Each new item asks one thing: does it beat the weakest of the k kept items? A min-heap keeps that item on top, so I can remove it in O(log k). A max-heap would show the strongest instead.

</details>

<details>
<summary><strong>Q2. For the k-th largest, would you sort, use a heap or use quickselect?</strong></summary>

Sorting is the simplest, at O(n log n). A size-k heap is O(n log k) with O(k) memory, and it works on a stream. Quickselect is O(n) on average, O(n^2) at worst, and needs the whole array. I would ask if the data is fixed and how large k is.

</details>

<details>
<summary><strong>Q3. A file holds a billion numbers and does not fit in memory. How do you find the 100 largest?</strong></summary>

I read the file once with a min-heap. I push each number and pop the smallest when the size reaches 101. Memory stays tiny and the time is O(n log 100). If the file is split across machines, each finds its own 100 largest, and I take the 100 largest of those lists.

</details>

<details>
<summary><strong>Q4. How do you know that always taking the top of the heap is correct?</strong></summary>

The heap only makes a greedy choice fast, so I need a separate argument. A common one is the exchange argument: take a best answer that skips my choice, swap my choice in, and show it gets no worse. I also search for small counter-examples. If I find one, I switch to dynamic programming.

</details>

<details>
<summary><strong>Q5. `priority_queue` cannot remove or update an item. What do you do?</strong></summary>

I often use lazy deletion: push the new version, and when an outdated entry reaches the top, throw it away. The heap may grow with old entries. If I need real removal, I use a `std::set` of (priority, id) pairs, so equal priorities can live together. Or I use an indexed heap that remembers each item's position. Both remove in O(log n).

</details>
