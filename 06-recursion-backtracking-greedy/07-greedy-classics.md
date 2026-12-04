# Classic Greedy Algorithms

> **Level:** Intermediate · **Priority:** T1 · **Time:** 240 min · **Read first:** [Greedy foundations](06-greedy-foundations.md), [Heaps from zero](../07-trees/11-heap-from-zero.md) · **Next:** [Meet in the middle](08-meet-in-the-middle.md)

A **greedy** algorithm makes the best choice it can see now. Many interview problems are one of these classics with a new story.

## Quick revision

- **Greedy** works only with a proof. The usual proof is an **exchange argument**: change a best answer into the greedy answer, one choice at a time, without making it worse.
- **Activity selection** (most activities that do not overlap): sort by **end** time. Take an activity if it starts at or after the last taken end.
- **Fractional knapsack** (you may cut items): take items by highest `value / weight`. Compare ratios by cross-multiplying. The **0/1** version (no cutting) needs DP.
- **Minimum platforms:** the answer is the largest number of trains in the station at the same moment.
- **Merging with cost = sum** (sticks, files, ropes): always merge the **two smallest**. Use a min-heap.
- **Huffman coding** is that same merge. Rare symbols end up deep and get long codes.
- **Job sequencing** (each job takes 1 unit): take jobs by highest profit. Give each the **latest free slot** up to its deadline.
- **Task scheduler:** `max(number of tasks, (f - 1) * (n + 1) + m)`. Here `f` is the highest frequency and `m` is how many letters have it.
- **One event per day:** walk through the days. Attend the open event that **ends first**.
- **Duration and deadline** (most courses): sort by deadline, take each one. If you are late, drop the **longest** taken course.
- **Refueling:** drive past stations. When you cannot go on, use the **largest** fuel you passed.
- **Belady's rule** (offline caching): evict the page whose next use is **farthest** away.

## How to recognize it

Ask these four questions. If all four answers are yes, try a classic greedy.

1. Do you choose items, or an order of items, to get the **most** or pay the **least**?
2. Is each item described by only one or two numbers, such as an end time, a deadline, a size or a profit?
3. Is there one clear order, or one clear "best item right now"?
4. Did you try small inputs, including ties, and fail to break your rule?

| Words in the problem | What they tell you |
|---|---|
| "maximum number of non-overlapping", "most meetings in one room" | Activity selection: sort by end (P1) |
| "you may take part of an item", "any amount" | Fractional knapsack: sort by ratio (P2) |
| "minimum number of platforms, rooms or machines" | The largest overlap (P3) |
| "combine two into one, the cost is their sum" | Merge the two smallest (P4) |
| "prefix code", "shortest encoding for these frequencies" | Huffman coding (P5) |
| "each job takes one unit", "deadline" and "profit" | Latest free slot, or a min-heap of profits (P6) |
| "identical tasks need a gap of n" | Count around the most frequent task (P7) |
| "attend on any day from start to end, one per day" | Walk the days, min-heap of end days (P8) |
| "cache", and the whole request list is given | Belady's rule (P9) |
| "each has a duration and a last day, take as many as possible" | Sort by deadline, max-heap of durations (P10) |
| "minimum number of stops, refills or boosts to get there" | Delay the choice, then use the biggest one (P11) |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Items taken whole, with a capacity | [0/1 knapsack](../09-dynamic-programming/04-zero-one-knapsack.md) | A high ratio item can waste room. |
| Fixed time ranges with different profits, no overlap, most total profit | [1D DP](../09-dynamic-programming/02-one-dimensional-dp.md) with binary search | One valuable long job can beat many short ones. Ending first says nothing about profit. |
| Only **neighbouring** piles may be merged | [Interval DP](../09-dynamic-programming/09-interval-dp.md) | You cannot pick the two smallest if they are not neighbours. |
| Merge, insert or intersect intervals | [Merge intervals](../05-core-patterns/09-merge-intervals.md) | The task is about the shape of the intervals. |
| A cache that must decide without knowing the future | [LRU and LFU cache](../13-design-problems/01-lru-and-lfu-cache.md) | Belady's rule needs the future requests. |
| Choices that affect each other in many ways, and n is about 20 | [Bitmask DP](../09-dynamic-programming/12-bitmask-dp.md) | No single order is safe. |
| "minimize the largest part", and checking a given limit is easy | [Binary search on the answer](../04-sorting-searching/07-binary-search-on-answer.md) | You search for the limit. The greedy is only the check. |

## 1. The idea in plain English

You manage one meeting room. Many teams ask for it. You want to accept as **many** meetings as possible.

A good rule is: accept the meeting that **frees the room first**. Then look at what still fits, and repeat. Why? The earlier the room is free, the more meetings can come after.

```text
time  0  1  2  3  4  5  6  7  8  9  10
A        |-----|
B           |--------|
C                 |--------|
D        |--------------------|
E                    |-----------|
F                             |-----|
```

`A` ends first, so take it. `B` overlaps `A`. `C` is the next one to end that fits, so take it. `D` and `E` overlap `C`. `F` fits. You accept 3 meetings: `A`, `C`, `F`.

No choice was ever changed. That makes it fast: one sort and one pass.

## 2. How to trust a greedy rule

First attack the rule with small inputs. One counter-example is enough to reject it. Then prove it with an **exchange argument**:

1. Take any best answer.
2. Find the first place where it differs from the greedy answer.
3. Swap in the greedy choice. Show that the answer stays valid and does not get worse.
4. Repeat. The best answer turns into the greedy answer, so the greedy answer is also best.

[Greedy foundations](06-greedy-foundations.md) explains proofs and counter-examples in detail.

## 3. Scheduling with a heap

Sorting once is enough when all items are available from the start. A **heap** (priority queue) is needed when the set of choices changes while you work. A heap gives you the smallest or largest item in O(1), and adds an item or removes that one in O(log n).

**Shape 1: serve the most urgent of what is available now.**

```text
sort the items by the time they become available
for each moment:
    push every item that is now available into the heap
    remove the items that have expired
    pop the best item and serve it
```

**Shape 2: take first, regret later.** "Regret greedy" means that you accept every item, and cancel the worst accepted one when a limit breaks.

```text
sort the items by deadline
for each item:
    take it, and push it into the heap
    if the limit is now broken:
        pop the worst taken item and cancel it
```

| Problem | The heap holds | On top |
|---|---|---|
| P3, which platform | Departure time of each platform | Earliest: first to be free |
| P8, events | End days of open events | Earliest: fewest chances left |
| P10, courses | Durations of taken courses | Longest: frees the most time |
| P11, refueling | Fuel of passed stations | Largest: gains the most miles |

## 4. Solved problems

### P1. Activity selection (Classic, Easy)

**Problem:** Each activity uses one room from `start` up to, but not including, `end`, with `start < end`. Choose as many activities as possible so that no two overlap. One may start exactly when another ends.

**Example:** the six activities of section 1, `A(1,3) B(2,5) C(4,7) D(1,8) E(5,9) F(8,10)`, give `3`: `A`, `C` and `F`.

**Pattern:** Interval scheduling

**How to recognize it:** There is one resource, each item is a time range, and every item is worth the same. You only count how many you take.

**Brute force:** Try all 2^n subsets and check each one for overlaps. With the sorting done first, that is O(n * 2^n).

**Key idea:** Take the activity that ends first. Here is the exchange argument. Let `g` be the activity with the earliest end. Take any best answer, and let `x` be its first activity in time. `g` ends no later than `x`. So if you replace `x` by `g`, nothing after it starts to overlap. The count stays the same. Therefore some best answer starts with `g`. Then the same argument works on the activities that start at or after the end of `g`.

Other rules look reasonable and fail:

| Rule | Counter-example | Rule gets | Best |
|---|---|---|---|
| Earliest start | `(0,10) (1,2) (3,4)` | 1 | 2 |
| Shortest first | `(0,5) (4,7) (6,11)` | 1 | 2 |

**Dry run:** in order of end time.

| Activity | Start, end | Last taken end | Start >= last end? | Taken so far |
|---|---|---|---|---|
| A | 1, 3 | none | yes | A |
| B | 2, 5 | 3 | no | A |
| C | 4, 7 | 3 | yes | A C |
| D | 1, 8 | 7 | no | A C |
| E | 5, 9 | 7 | no | A C |
| F | 8, 10 | 7 | yes | A C F |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Each activity is {start, end} with start < end. Returns the indices of the chosen ones.
vector<int> selectActivities(const vector<pair<int, int>>& activities) {
    vector<int> order(activities.size());
    iota(order.begin(), order.end(), 0);  // fills 0, 1, 2, ...
    sort(order.begin(), order.end(), [&](int a, int b) {
        return activities[a].second < activities[b].second;  // earliest end first
    });
    vector<int> chosen;
    int lastEnd = INT_MIN;
    for (int i : order) {
        if (activities[i].first >= lastEnd) {  // the room is free again
            chosen.push_back(i);
            lastEnd = activities[i].second;
        }
    }
    return chosen;
}

int main() {
    assert((selectActivities({{1, 3}, {2, 5}, {4, 7}, {1, 8}, {5, 9}, {8, 10}}) == vector<int>{0, 2, 5}));
    assert(selectActivities({}).empty());
    assert(selectActivities({{0, 10}, {1, 2}, {3, 4}}).size() == 2);  // earliest start would give 1
    assert(selectActivities({{0, 5}, {4, 7}, {6, 11}}).size() == 2);  // shortest first would give 1
    assert(selectActivities({{2, 3}, {1, 2}}).size() == 2);           // touching is allowed
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for the sort, then one O(n) pass. O(n) space for the order and the answer.

**Follow-up:** "Remove the fewest intervals so that none overlap." That is `n` minus this answer. It is solved in [Merge intervals](../05-core-patterns/09-merge-intervals.md). If each activity has a **value**, this greedy is wrong and you need DP.

### P2. Fractional knapsack (Classic, Easy)

**Problem:** Each item has a value and a positive weight. Your bag holds at most `capacity` weight. You may take any fraction of an item and get the same fraction of its value. Find the largest total value. Values and capacity are not negative.

**Example:** items `(value 60, weight 10)`, `(100, 20)`, `(120, 30)` with capacity `50` give `240`: the first two whole, and two thirds of the third.

**Pattern:** Greedy, Sorting with custom order

**How to recognize it:** There is a capacity, each item has a value and a weight, and you **may cut** items. Think of gold dust, rice or liquid.

**Brute force:** Try every order of filling the bag. That is O(n! * n).

**Key idea:** Every unit of weight in the bag should earn as much as possible. So fill with the highest `value / weight` first. Exchange argument: if the bag holds some weight of a low ratio item while a higher ratio item is left outside, swap the same weight. The value goes up.

**Dry run:**

| Item | Ratio | Room before | Weight taken | Value added | Total |
|---|---|---|---|---|---|
| (60, 10) | 6 | 50 | 10 | 60 | 60 |
| (100, 20) | 5 | 40 | 20 | 100 | 160 |
| (120, 30) | 4 | 20 | 20 of 30 | 80 | 240 |

Without cutting, the same greedy gets only 160, because the third item does not fit. The best whole choice is the second and third items, worth 220. This is why 0/1 knapsack needs [DP](../09-dynamic-programming/04-zero-one-knapsack.md).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Item {
    int value;
    int weight;  // must be positive
};

double fractionalKnapsack(vector<Item> items, int capacity) {
    sort(items.begin(), items.end(), [](const Item& a, const Item& b) {
        // Same as a.value / a.weight > b.value / b.weight, with no division and no rounding.
        return (long long)a.value * b.weight > (long long)b.value * a.weight;
    });
    double total = 0;
    int room = capacity;
    for (const Item& item : items) {
        int used = min(room, item.weight);
        total += (double)item.value * used / item.weight;
        room -= used;
    }
    return total;
}

int main() {
    auto close = [](double a, double b) { return fabs(a - b) < 1e-9; };
    assert(close(fractionalKnapsack({{60, 10}, {100, 20}, {120, 30}}, 50), 240.0));
    assert(close(fractionalKnapsack({{60, 10}}, 0), 0.0));     // no room
    assert(close(fractionalKnapsack({{10, 4}}, 100), 10.0));   // everything fits
    assert(close(fractionalKnapsack({{7, 3}, {5, 2}}, 2), 5.0));  // 5/2 beats 7/3
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for the sort. O(n) space for the copy of the items.

**Follow-up:** "Can you do it without sorting everything?" Yes. Choose a pivot ratio, split the items as in [quickselect](../04-sorting-searching/03-quick-sort-and-quickselect.md), and continue only on the side where the bag becomes full. This is O(n) on average with random pivots.

### P3. Minimum platforms (Classic, Medium)

**Problem:** Train `i` is in the station from `arrive[i]` to `depart[i]`, both moments included, with `arrive[i] <= depart[i]`. Find the smallest number of platforms so that no train waits.

**Example:** trains `(1,5) (2,3) (4,8) (6,9) (7,10)` need `3` platforms. At time 7, the trains `(4,8)`, `(6,9)` and `(7,10)` are all there.

**Pattern:** Sweep line, Heap simulation

**How to recognize it:** "Minimum number of platforms / rooms / machines" for fixed time ranges. You cannot reject or move any of them.

**Brute force:** For each arrival, count the trains present at that moment. O(n^2) time.

**Key idea:** Call the largest number of trains present at once the **peak**. You need at least `peak` platforms. You also never need more: when a train arrives, at most `peak - 1` others are there, so one of `peak` platforms is free. So the answer is exactly the peak.

To count it, sort arrivals and departures **separately**. You only need to know how many have arrived and how many have left, not which ones.

**Dry run:** `arrive = [1,2,4,6,7]`, and sorted `depart = [3,5,8,9,10]`. `gone` counts departures that happened strictly before the current arrival.

| i | Arrival | Departures before it | gone | Present = i - gone + 1 | Peak |
|---|---|---|---|---|---|
| 0 | 1 | none | 0 | 1 | 1 |
| 1 | 2 | none | 0 | 2 | 2 |
| 2 | 4 | 3 | 1 | 2 | 2 |
| 3 | 6 | 3, 5 | 2 | 2 | 2 |
| 4 | 7 | 3, 5 | 2 | 3 | 3 |

If the interviewer asks **which** platform each train gets, use a min-heap of departure times. Take the trains by arrival. If the platform that frees first is already free, reuse it. If not, open a new one.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int minPlatforms(vector<int> arrive, vector<int> depart) {
    sort(arrive.begin(), arrive.end());
    sort(depart.begin(), depart.end());
    int gone = 0, peak = 0;
    for (int i = 0; i < (int)arrive.size(); i++) {
        // Strictly before: a train leaving now still blocks its platform.
        // gone never passes i, because a train that has left must have arrived earlier.
        while (depart[gone] < arrive[i]) gone++;
        peak = max(peak, i - gone + 1);
    }
    return peak;
}

// trains[i] = {arrive, depart}. Returns the platform number of each train.
vector<int> assignPlatforms(const vector<pair<int, int>>& trains) {
    vector<int> order(trains.size()), platform(trains.size());
    iota(order.begin(), order.end(), 0);
    sort(order.begin(), order.end(), [&](int a, int b) { return trains[a] < trains[b]; });
    priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> busy;  // {depart, platform}
    for (int i : order) {
        int chosen = busy.size();  // a new platform, unless one is free
        if (!busy.empty() && busy.top().first < trains[i].first) {
            chosen = busy.top().second;
            busy.pop();
        }
        platform[i] = chosen;
        busy.push({trains[i].second, chosen});
    }
    return platform;
}

int main() {
    assert(minPlatforms({1, 2, 4, 6, 7}, {5, 3, 8, 9, 10}) == 3);
    assert((assignPlatforms({{1, 5}, {2, 3}, {4, 8}, {6, 9}, {7, 10}}) == vector<int>{0, 1, 1, 0, 2}));
    assert(minPlatforms({}, {}) == 0);
    assert(minPlatforms({1, 4}, {4, 6}) == 2);  // leaving and arriving at the same moment
    assert((assignPlatforms({{4, 6}, {1, 4}}) == vector<int>{1, 0}));
    cout << "All tests passed\n";
}
```

**Complexity:** both functions are O(n log n) time, because of the sort and the heap. O(n) space.

**Follow-up:** "What if the room is free at the exact end time?" Then change `<` to `<=` in both places, with `arrive[i] < depart[i]`. That is [LeetCode 253](https://leetcode.com/problems/meeting-rooms-ii/) (Premium), solved in [Difference arrays and sweep line](../05-core-patterns/07-difference-array-and-sweep-line.md).

### P4. Minimum Cost to Connect Sticks ([LeetCode 1167](https://leetcode.com/problems/minimum-cost-to-connect-sticks/), Medium, Premium)

**Problem:** You join two sticks of lengths `x` and `y` into one, at a cost of `x + y`. You start with 1 to 10^4 sticks, each of length 1 to 10^4. Find the smallest total cost to end with one stick.

**Example:** `sticks = [1,8,3,5]` gives `30`.

**Pattern:** Greedy, Heap simulation

**How to recognize it:** "Combine two into one, the cost is their sum, minimize the total." The new item goes back into the pool and may be combined again. You may pick **any** two.

**Brute force:** Try every pair at every step. With `k` sticks left there are `k(k-1)/2` pairs, so `n` sticks give `n! (n-1)! / 2^(n-1)` merge orders.

**Key idea:** A stick's length is paid once for every merge it takes part in. So long sticks should join few merges, and short sticks may join many. Always merge the two shortest. P5 gives the proof, because this is the Huffman merge.

Sorting once is not enough, because a merged stick can be longer than others. For `[2,2,3,3]`, adding in sorted order into one growing stick costs `4 + 7 + 10 = 21`. Merging the two shortest costs `4 + 6 + 10 = 20`.

**Dry run:**

| Heap before | Merge | Cost | Total |
|---|---|---|---|
| 1 3 5 8 | 1 + 3 | 4 | 4 |
| 4 5 8 | 4 + 5 | 9 | 13 |
| 8 9 | 8 + 9 | 17 | 30 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int connectSticks(vector<int>& sticks) {
        priority_queue<int, vector<int>, greater<int>> lengths(sticks.begin(), sticks.end());
        int total = 0;  // fits: at most about 1.34 billion within the given limits
        while (lengths.size() > 1) {
            int first = lengths.top();
            lengths.pop();
            int second = lengths.top();
            lengths.pop();
            total += first + second;
            lengths.push(first + second);  // the new stick competes with the others
        }
        return total;
    }
};

int main() {
    Solution solution;
    vector<int> example = {1, 8, 3, 5}, one = {5}, equal = {2, 2, 3, 3};
    assert(solution.connectSticks(example) == 30);
    assert(solution.connectSticks(one) == 0);     // nothing to join
    assert(solution.connectSticks(equal) == 20);  // not 21
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time: n - 1 merges, each with O(log n) heap work. O(n) space for the heap.

**Edge cases:** one stick costs 0. With larger limits, `total` must be `long long`.

**Follow-up:** "What if only neighbours may be merged?" Then the greedy fails: for `[3,2,2,3]` it pays `4 + 7 + 10 = 21`, and the best is `5 + 5 + 10 = 20`. Use [interval DP](../09-dynamic-programming/09-interval-dp.md).

### P5. Huffman coding (Classic, Medium)

**Problem:** You know how often each symbol appears in a text. Give each symbol a code made of 0s and 1s so that the whole encoded text is as short as possible. No code may be the start of another code.

A set of codes with that last rule is a **prefix code**. With `A = 0` and `B = 01`, a reader who sees `0` cannot tell whether `A` is complete. A prefix code never has this doubt.

**Example:** counts `A:15, B:7, C:6, D:5, E:3` give a total of `78` bits. Fixed 3-bit codes need `36 * 3 = 108` bits.

**Pattern:** Greedy, Data compression

**How to recognize it:** "Variable length codes", "prefix free", "compress with these frequencies". Also any tree where the cost is the sum of `weight * depth` of the leaves, and you may place the leaves in any order.

**Brute force:** Build every binary tree over the symbols and measure each one. The number of trees grows faster than `n!`.

**Key idea:** Draw the code as a binary tree: left means 0, right means 1, and symbols sit on the leaves. A symbol's code length is its depth. Merge the **two rarest** nodes into a new node whose count is their sum. Repeat until one node is left.

Why is it safe? In a best tree, every inner node has two children, or you could shorten a code. So two sibling leaves sit at the deepest level. Swap the two rarest symbols into those places. A rarer symbol moves down and a more frequent one moves up, so the total cannot grow. Now treat the two siblings as one symbol with the summed count. This is the same problem with one symbol less, so repeat the argument.

**Dry run (the full build by hand):** keep the nodes sorted by count. At each merge, the first node taken goes left.

| Merge | Take | New node | Nodes left, smallest first | Total cost |
|---|---|---|---|---|
| start | | | E3, D5, C6, B7, A15 | 0 |
| 1 | E3, D5 | ED8 | C6, B7, ED8, A15 | 8 |
| 2 | C6, B7 | CB13 | ED8, CB13, A15 | 21 |
| 3 | ED8, CB13 | EDCB21 | A15, EDCB21 | 42 |
| 4 | A15, EDCB21 | root36 | root36 | 78 |

```text
          (36)
        0/    \1
       A15    (21)
            0/    \1
          (8)      (13)
        0/  \1   0/   \1
       E3   D5  C6    B7
```

Read each code on the path from the root: `A = 0`, `E = 100`, `D = 101`, `C = 110`, `B = 111`. The bits are `15*1 + (3+5+6+7)*3 = 78`. This equals the sum of the new nodes, `8 + 13 + 21 + 36`, because each merge adds one bit to every symbol under it.

To decode `01001110`, read bits until they match a code: `0`, `100`, `111`, `0` is `AEBA`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Symbols must differ from each other. Counts must be positive.
map<char, string> huffmanCodes(const vector<pair<char, long long>>& counts) {
    using Group = pair<long long, string>;  // {total count, the symbols under this node}
    priority_queue<Group, vector<Group>, greater<Group>> waiting;
    map<char, string> codes;
    for (const auto& [symbol, count] : counts) waiting.push({count, string(1, symbol)});
    while (waiting.size() > 1) {
        Group first = waiting.top();
        waiting.pop();
        Group second = waiting.top();
        waiting.pop();
        // We build the tree from the bottom, so each code is written backwards.
        for (char symbol : first.second) codes[symbol] += '0';
        for (char symbol : second.second) codes[symbol] += '1';
        waiting.push({first.first + second.first, first.second + second.second});
    }
    for (auto& [symbol, code] : codes) reverse(code.begin(), code.end());
    if (counts.size() == 1) codes[counts[0].first] = "0";  // a lone symbol still needs a bit
    return codes;
}

string encode(const map<char, string>& codes, const string& text) {
    string bits;
    for (char symbol : text) bits += codes.at(symbol);
    return bits;
}

string decode(const map<char, string>& codes, const string& bits) {
    map<string, char> symbolOf;
    for (const auto& [symbol, code] : codes) symbolOf[code] = symbol;
    string text, current;
    for (char bit : bits) {
        current += bit;
        auto found = symbolOf.find(current);
        if (found != symbolOf.end()) {  // prefix code: no longer code can start like this
            text += found->second;
            current.clear();
        }
    }
    return text;
}

int main() {
    auto codes = huffmanCodes({{'A', 15}, {'B', 7}, {'C', 6}, {'D', 5}, {'E', 3}});
    assert((codes == map<char, string>{{'A', "0"}, {'B', "111"}, {'C', "110"}, {'D', "101"}, {'E', "100"}}));
    assert(encode(codes, "AEBA") == "01001110");
    assert(decode(codes, "01001110") == "AEBA");

    auto lone = huffmanCodes({{'x', 9}});  // only one symbol
    assert(encode(lone, "xxx") == "000" && decode(lone, "000") == "xxx");
    assert(huffmanCodes({}).empty());

    auto chain = huffmanCodes({{'a', 1}, {'b', 1}, {'c', 2}, {'d', 3}, {'e', 5}});
    assert(chain['a'].size() == 4 && chain['e'].size() == 1);  // a chain-shaped tree
    assert(decode(chain, encode(chain, "deadbeec")) == "deadbeec");
    cout << "All tests passed\n";
}
```

**Complexity:** for `s` symbols, the heap work is O(s log s). Building the symbol lists and code strings costs up to O(s^2) in time and space, for a chain-shaped tree. With at most 256 characters this is tiny. Decoding does one map lookup per bit, each up to O(d log s) for a code of length d. For huge alphabets, walk tree nodes: O(1) per bit.

**Edge cases:** one symbol; equal counts, where several best trees give different codes with the same total.

**Follow-up:** "The counts arrive already sorted. Can you do O(s)?" Yes. Keep the leaves in one queue and the merged nodes in a second queue. Merged counts are created in non-decreasing order, so both queues stay sorted. Each time, take the smaller front. See also [Data compression](../10-string-algorithms/09-data-compression.md).

### P6. Job sequencing with deadlines (Classic, Medium)

**Problem:** Each job takes exactly one time slot. Slots are numbered 1, 2, 3 and so on. A job pays its positive `profit` only if it runs in a slot numbered at most its `deadline` (at least 1). Find the largest total profit, and how many jobs that schedule runs.

**Example:** jobs as `(deadline, profit)`: `J1(2,50) J2(1,40) J3(2,30) J4(3,20) J5(3,10)` give `3` jobs with profit `110`.

**Pattern:** Greedy, Union-Find

**How to recognize it:** All jobs have the **same length**, each has a deadline and a profit, and a late job pays nothing.

**Brute force:** Try all 2^n subsets. A subset fits if, after sorting by deadline, the k-th job has deadline at least k. O(2^n * n log n).

**Key idea:** Take jobs from the highest profit down. Put each one in the **latest free slot** that is not after its deadline. Early slots stay open for jobs with early deadlines. If no slot is free, skip the job. Exchange argument: a best schedule that leaves out the most profitable job `J` can run `J` in that latest slot, in place of the job there (if any). It loses at most as much as it gains. If it runs `J` in another slot, swap the two slots; every job still meets its deadline. Then that slot is settled, and the same argument works on the rest.

**Dry run:**

| Job | Latest free slot | Slots 1, 2, 3 after | Profit |
|---|---|---|---|
| J1 (2, 50) | 2 | `-, J1, -` | 50 |
| J2 (1, 40) | 1 | `J2, J1, -` | 90 |
| J3 (2, 30) | none | `J2, J1, -` | 90 |
| J4 (3, 20) | 3 | `J2, J1, J4` | 110 |
| J5 (3, 10) | none | `J2, J1, J4` | 110 |

If `J1` had taken slot 1, `J2` would be lost.

Scanning backwards for a free slot is O(n) per job. [Union-Find](../08-graphs/07-union-find.md) does it faster: `parent[t]` leads to the latest free slot at or before `t`, and 0 means none. A second solution is regret greedy (shape 2 of section 3): sort by deadline, take every job, and when you hold more jobs than the current deadline, drop the cheapest.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Job {
    int deadline;  // at least 1
    int profit;    // positive
};

// Returns {number of jobs run, total profit}.
pair<int, long long> sequenceJobs(vector<Job> jobs) {
    stable_sort(jobs.begin(), jobs.end(), [](const Job& a, const Job& b) { return a.profit > b.profit; });
    int n = jobs.size(), done = 0;
    long long total = 0;
    vector<int> parent(n + 1);  // n jobs never need a slot after n
    iota(parent.begin(), parent.end(), 0);
    auto latestFree = [&](int slot) {
        while (parent[slot] != slot) {
            parent[slot] = parent[parent[slot]];  // shorten the path for next time
            slot = parent[slot];
        }
        return slot;
    };
    for (const Job& job : jobs) {
        int slot = latestFree(min(job.deadline, n));
        if (slot == 0) continue;
        parent[slot] = slot - 1;  // this slot is now used: look further left
        done++;
        total += job.profit;
    }
    return {done, total};
}

int main() {
    vector<Job> example = {{2, 50}, {1, 40}, {2, 30}, {3, 20}, {3, 10}};
    assert((sequenceJobs(example) == pair<int, long long>{3, 110}));
    assert((sequenceJobs({}) == pair<int, long long>{0, 0}));
    assert((sequenceJobs({{1000000000, 5}}) == pair<int, long long>{1, 5}));  // huge deadline
    vector<Job> sameDeadline = {{1, 3}, {1, 9}, {1, 4}};  // only one can run
    assert((sequenceJobs(sameDeadline) == pair<int, long long>{1, 9}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for the sort. With this path shortening, a Union-Find search costs at most O(log n), averaged over all searches. O(n) space.

**Edge cases:** deadlines far larger than n (never size an array by the biggest deadline); totals above the `int` range.

**Follow-up:** "What if jobs have different lengths?" With equal value per job, see P10. With different profits too, it becomes a knapsack style DP.

### P7. Task Scheduler ([LeetCode 621](https://leetcode.com/problems/task-scheduler/), Medium)

**Problem:** Each task is an uppercase letter and takes one time unit. Two tasks with the same letter need at least `n` units between them. There is at least one task, and `n >= 0`. You may reorder tasks and leave units idle. Find the shortest total time.

**Example:** `tasks = AAABBB`, `n = 2` gives `8`: `A B _ A B _ A B`.

**Pattern:** Greedy, Frequency counting

**How to recognize it:** "Same type needs a gap of n", the order is free, and only the **length** is asked. All tasks take the same time.

**Brute force:** Try every task or an idle unit at each time step. This is exponential.

**Key idea:** The most frequent letter sets the shape. Let `f` be the highest frequency and `m` the number of letters that occur `f` times. Make `f` rows. Every row starts with those `m` letters. Each of the first `f - 1` rows must be at least `n + 1` wide.

```text
AAABBBCC, n = 3:       row 1:  A B C _
                       row 2:  A B C _
                       row 3:  A B            length = (3-1)*(3+1) + 2 = 10
```

- **No schedule is shorter than `max(L, (f - 1) * (n + 1) + m)`.** With `L` tasks, it needs at least `L` units. Count time units from 0. The copies of a top letter are at least `n + 1` apart, so its last copy is at unit `(f - 1) * (n + 1)` or later. All `m` top letters need a different unit from there on. So the length is at least `(f - 1) * (n + 1) + m`.
- **That length is reachable.** Deal the other letters one column at a time into rows 1 to `f - 1`, keeping equal letters together. Deal the letters with `f - 1` copies first, so each fills one whole column. No row gets a letter twice, and copies stay at least `n + 1` apart. If no row grows past `n + 1`, pad with idle units: the answer is `(f - 1) * (n + 1) + m`. If a row grows past it, no idle unit is needed: the answer is `L`.

For `AAABBBCC` with `n = 1`, row length 2 overflows: `ABC ABC AB`, so the answer is `L = 8`, not `2*2 + 2 = 6`.

If the interviewer wants the **schedule itself**, simulate with a max-heap. In each round of `n + 1` units, run different letters, those with the most copies left first.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int leastInterval(vector<char>& tasks, int n) {
        array<int, 26> frequency{};
        for (char task : tasks) frequency[task - 'A']++;
        int highest = *max_element(frequency.begin(), frequency.end());
        int tied = count(frequency.begin(), frequency.end(), highest);
        int framed = (highest - 1) * (n + 1) + tied;
        return max((int)tasks.size(), framed);  // enough other tasks leave no idle unit
    }
};

string buildSchedule(const vector<char>& tasks, int n) {  // '_' is an idle unit
    array<int, 26> frequency{};
    for (char task : tasks) frequency[task - 'A']++;
    priority_queue<pair<int, char>> ready;  // {copies left, letter}
    for (int i = 0; i < 26; i++) {
        if (frequency[i] > 0) ready.push({frequency[i], (char)('A' + i)});
    }
    string timeline;
    while (!ready.empty()) {
        vector<pair<int, char>> later;  // used in this round, so blocked until the next
        int used = 0;
        for (; used <= n && !ready.empty(); used++) {
            auto [left, letter] = ready.top();
            ready.pop();
            timeline += letter;
            if (left > 1) later.push_back({left - 1, letter});
        }
        for (const auto& task : later) ready.push(task);
        if (!ready.empty()) timeline.append(n + 1 - used, '_');  // no padding after the last round
    }
    return timeline;
}

int main() {
    Solution solution;
    vector<char> example = {'A', 'A', 'A', 'B', 'B', 'B'};
    assert(solution.leastInterval(example, 2) == 8);
    assert(buildSchedule(example, 2) == "BA_BA_BA");  // ties: the larger letter first
    assert(solution.leastInterval(example, 0) == 6);  // no gap needed
    vector<char> crowded = {'A', 'A', 'A', 'B', 'B', 'B', 'C', 'C'};
    assert(solution.leastInterval(crowded, 1) == 8);  // the formula term alone says 6
    assert(solution.leastInterval(crowded, 3) == 10);
    assert(buildSchedule(crowded, 3).size() == 10);
    vector<char> one = {'Z'};
    assert(solution.leastInterval(one, 100) == 1);
    cout << "All tests passed\n";
}
```

**Complexity:** the formula is O(L) time for `L` tasks and O(1) space (26 counters). The simulation pops the heap once per task, so it takes O(L log 26) plus the length of the output, and its space is the output.

**Follow-up:** "The tasks must run in the given order." Then there is nothing to choose: remember the last time of each type and jump forward when needed ([LeetCode 2365](https://leetcode.com/problems/task-scheduler-ii/)).

### P8. Maximum Number of Events That Can Be Attended ([LeetCode 1353](https://leetcode.com/problems/maximum-number-of-events-that-can-be-attended/), Medium)

**Problem:** Event `i` is open on the days from `startDay` to `endDay`. You attend it on any **one** of those days, and you attend at most one event per day. Find the most events you can attend.

**Example:** `events = [[1,2],[2,3],[3,4],[1,2]]` gives `4`, one event on each of the days 1 to 4.

**Pattern:** Greedy, Heap simulation

**How to recognize it:** Each item has a time window but needs only one unit inside it. The set of open items changes from day to day. This is not activity selection, where an event fills its whole range.

**Brute force:** For each event try every day in its window, or skip it. Exponential.

**Key idea:** On each day, among the open events, attend the one that **ends first**. The others can still wait. Exchange argument: let `x` be that event. If a best plan attends nothing today, move `x` to today (or add it). If it attends `y` instead, give today to `x`. If the plan used `x` on a later day, give that day to `y`. It is still inside `y`'s window, because `y` ends no earlier than `x`.

Days with no open event are skipped by jumping to the next start.

**Dry run:** sorted events: `[1,2] [1,2] [2,3] [3,4]`. The heap holds end days.

| Day | Added ends | Heap before attending | Attend end | Attended | Heap after |
|---|---|---|---|---|---|
| 1 | 2, 2 | 2 2 | 2 | 1 | 2 |
| 2 | 3 | 2 3 | 2 | 2 | 3 |
| 3 | 4 | 3 4 | 3 | 3 | 4 |
| 4 | none | 4 | 4 | 4 | empty |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxEvents(vector<vector<int>>& events) {
        sort(events.begin(), events.end());  // by start day
        priority_queue<int, vector<int>, greater<int>> openEnds;  // earliest end on top
        int n = events.size(), added = 0, day = 0, attended = 0;
        while (added < n || !openEnds.empty()) {
            if (openEnds.empty()) day = events[added][0];  // jump over empty days
            while (added < n && events[added][0] <= day) openEnds.push(events[added++][1]);
            openEnds.pop();  // attend the most urgent event today
            attended++;
            day++;
            while (!openEnds.empty() && openEnds.top() < day) openEnds.pop();  // missed
        }
        return attended;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> example = {{1, 2}, {2, 3}, {3, 4}, {1, 2}};
    assert(solution.maxEvents(example) == 4);
    vector<vector<int>> one = {{5, 5}};
    assert(solution.maxEvents(one) == 1);
    vector<vector<int>> urgent = {{1, 2}, {1, 1}};  // the shorter window must go first
    assert(solution.maxEvents(urgent) == 2);
    vector<vector<int>> expired = {{1, 1}, {1, 1}, {1, 1}, {100, 100}};
    assert(solution.maxEvents(expired) == 2);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time. Every pass of the outer loop attends one event, and every event enters and leaves the heap once. O(n) space.

**Follow-up:** "Each event has a value, and you may attend at most k events completely." That is [LeetCode 1751](https://leetcode.com/problems/maximum-number-of-events-that-can-be-attended-ii/), a DP problem.

### P9. Offline caching with Belady's rule (Classic, Hard)

**Problem:** A cache holds at most `capacity` pages (at least 1). You get the whole list of page requests in advance (this is called **offline**). A request for a page outside the cache is a **miss**: you must load it, and if the cache is full you must remove (**evict**) another page. Find the fewest possible misses.

**Example:** `requests = [1,2,3,1,2,3]` with capacity 2 gives `4` misses.

**Pattern:** Greedy, Ordered set

**How to recognize it:** There is a limited number of places (cache lines, registers, desk space), the **future is known**, and you count how often you must fetch.

**Brute force:** At every miss on a full cache, try each page as the victim. That is up to capacity^n different runs.

**Key idea:** Evict the page whose next request is **farthest in the future**, or that is never requested again. The other pages are all needed sooner.

Proof sketch (exchange argument): say a best plan keeps `f`, the farthest page, and evicts `g`. Build a plan that evicts `f` and then copies the best plan. The two caches differ in one page. `g` is requested before `f` (or neither is requested again). At that point at the latest, the new plan can make the caches equal again, and it has loaded no more pages than the best plan. (This may load `f` before it is requested. Waiting until the request never costs more.)

**Dry run:** each cached page is shown as `page@next`, where `next` is the index of its next request. Index 6 means never.

| i | Request | Hit? | Evict | Cache after | Misses |
|---|---|---|---|---|---|
| 0 | 1 | no | none | 1@3 | 1 |
| 1 | 2 | no | none | 1@3, 2@4 | 2 |
| 2 | 3 | no | 2@4 | 1@3, 3@5 | 3 |
| 3 | 1 | yes | none | 3@5, 1@6 | 3 |
| 4 | 2 | no | 1@6 | 3@5, 2@6 | 4 |
| 5 | 3 | yes | none | 2@6, 3@6 | 4 |

**LRU** (least recently used) evicts the page used longest ago. On this input it misses all 6 times.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int beladyMisses(const vector<int>& requests, int capacity) {  // capacity >= 1
    int n = requests.size();
    vector<int> nextUse(n, n);  // n means "never again"
    unordered_map<int, int> later;  // page -> its closest index to the right
    for (int i = n - 1; i >= 0; i--) {
        if (later.count(requests[i])) nextUse[i] = later[requests[i]];
        later[requests[i]] = i;
    }
    set<pair<int, int>> cache;  // {next request index, page}
    int misses = 0;
    for (int i = 0; i < n; i++) {
        // A cached page is stored under the index of its next request. For a hit that is i.
        if (cache.erase({i, requests[i]}) == 0) {
            misses++;
            if ((int)cache.size() == capacity) cache.erase(prev(cache.end()));  // farthest
        }
        cache.insert({nextUse[i], requests[i]});
    }
    return misses;
}

int main() {
    assert(beladyMisses({1, 2, 3, 1, 2, 3}, 2) == 4);
    assert(beladyMisses({}, 3) == 0);
    assert(beladyMisses({7, 7, 7}, 1) == 1);
    assert(beladyMisses({1, 2, 1, 2}, 1) == 4);     // one place: every change is a miss
    assert(beladyMisses({4, 5, 6, 4, 5, 6}, 3) == 3);  // everything fits
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log capacity) time on average: the backward pass uses a hash map, and each request does a constant number of set operations. O(n) space.

**Follow-up:** "A real cache does not know the future. Why learn this?" It gives the lowest possible miss count, so you can measure how far [LRU or LFU](../13-design-problems/01-lru-and-lfu-cache.md) are from the best.

### P10. Course Schedule III ([LeetCode 630](https://leetcode.com/problems/course-schedule-iii/), Hard)

**Problem:** Course `i` is `[duration, lastDay]`. You start on day 1 and take one course at a time, without breaks inside it. It must finish on or before `lastDay`. Find the most courses you can take.

**Example:** `courses = [[5,5],[4,6],[2,6]]` gives `2`: the courses of 4 and 2 days finish on day 6.

**Pattern:** Regret greedy

**How to recognize it:** Each item has a **duration and a deadline**, all items have the same value, and you want the most items. The durations differ, so one long item can block several short ones.

**Brute force:** Try all 2^n subsets, each in deadline order. O(n * 2^n) after sorting.

**Key idea:** Two facts. First, if a set of courses can be finished at all, it can be finished in order of last day: swapping two neighbours that are in the wrong order breaks nothing. So sort by `lastDay`. Second, take every course. If you are now late, **drop the longest taken course**, which may be the new one.

Why is that right? The dropped course is at least as long as the new one. So the total is no more than before the new course, and all kept courses still fit. The count did not fall, and fewer used days can only help later courses. A **stays-ahead** proof ([Greedy foundations](06-greedy-foundations.md)), by induction, shows that after each step, the kept set has the largest possible count, with the smallest total for that count.

**Dry run:**

| Course | Total after taking | Late? | Drop | Kept durations | Total |
|---|---|---|---|---|---|
| [5,5] | 5 | no | none | 5 | 5 |
| [4,6] | 9 | yes, 9 > 6 | 5 | 4 | 4 |
| [2,6] | 6 | no | none | 4, 2 | 6 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int scheduleCourse(vector<vector<int>>& courses) {
        sort(courses.begin(), courses.end(), [](const vector<int>& a, const vector<int>& b) {
            return a[1] < b[1];  // earliest last day first
        });
        priority_queue<int> kept;  // durations of the kept courses, longest on top
        int total = 0;             // days used by them
        for (const auto& course : courses) {
            kept.push(course[0]);
            total += course[0];
            if (total > course[1]) {  // one drop is enough: it removes at least what was added
                total -= kept.top();
                kept.pop();
            }
        }
        return kept.size();
    }
};

int main() {
    Solution solution;
    vector<vector<int>> example = {{5, 5}, {4, 6}, {2, 6}};
    assert(solution.scheduleCourse(example) == 2);
    vector<vector<int>> longer = {{100, 200}, {200, 1300}, {1000, 1250}, {2000, 3200}};
    assert(solution.scheduleCourse(longer) == 3);
    vector<vector<int>> impossible = {{3, 2}, {4, 3}};
    assert(solution.scheduleCourse(impossible) == 0);
    vector<vector<int>> blocker = {{9, 10}, {3, 11}, {3, 11}, {3, 11}};  // drop the 9
    assert(solution.scheduleCourse(blocker) == 3);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for the sort and the heap work. O(n) space.

### P11. Minimum Number of Refueling Stops ([LeetCode 871](https://leetcode.com/problems/minimum-number-of-refueling-stops/), Hard)

**Problem:** A car must drive `target` miles and starts with `startFuel` liters. It burns one liter per mile, and its tank has no limit. `stations[i] = [position, fuel]`, sorted by position, all before the target. Stopping at a station takes all its fuel. Arriving with 0 liters still counts. Find the fewest stops, or `-1`.

**Example:** `target = 60, startFuel = 15, stations = [[5,10],[10,25],[30,15],[40,5]]` gives `3`.

**Pattern:** Regret greedy

**How to recognize it:** "Minimum number of stops to reach", each possible stop adds a different amount, and what you pass can be used to explain how you got further.

**Brute force:** Try all 2^n sets of stations. A DP, where `best[k]` is the farthest mile with `k` stops, takes O(n^2).

**Key idea:** Do not decide at a station. Drive past and remember its fuel. Only when you cannot go on, say "I did stop at the best station behind me": take the **largest** remembered fuel. This is allowed, because the tank has no limit and the station was within reach. After any number of stops, this reaches at least as far as every other choice of that many stations.

**Dry run:** `reach` is the farthest mile you can get to.

| Reach | Newly passed fuel | Heap | Take | New reach | Stops |
|---|---|---|---|---|---|
| 15 | 10, 25 | 25, 10 | 25 | 40 | 1 |
| 40 | 15, 5 | 15, 10, 5 | 15 | 55 | 2 |
| 55 | none | 10, 5 | 10 | 65 | 3 |

`65 >= 60`, so the answer is 3. The third stop is at mile 5, decided long after passing it.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minRefuelStops(int target, int startFuel, vector<vector<int>>& stations) {
        priority_queue<int> passed;  // fuel of stations behind us that we have not used
        long long reach = startFuel;
        int ahead = 0, stops = 0;
        while (reach < target) {
            while (ahead < (int)stations.size() && stations[ahead][0] <= reach) {
                passed.push(stations[ahead++][1]);
            }
            if (passed.empty()) return -1;  // nothing left that could extend the reach
            reach += passed.top();
            passed.pop();
            stops++;
        }
        return stops;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> example = {{5, 10}, {10, 25}, {30, 15}, {40, 5}};
    assert(solution.minRefuelStops(60, 15, example) == 3);
    vector<vector<int>> none;
    assert(solution.minRefuelStops(1, 1, none) == 0);
    vector<vector<int>> tooFar = {{10, 100}};
    assert(solution.minRefuelStops(100, 1, tooFar) == -1);
    vector<vector<int>> onEmpty = {{10, 10}};  // reached with 0 liters left
    assert(solution.minRefuelStops(20, 10, onEmpty) == 1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time, because each station is pushed and popped at most once. O(n) space.

**Follow-up:** "The tank has a limit." Then fuel taken late is not the same as fuel taken at the station, so this heap does not apply directly.

## Common pitfalls

1. **Sorting activities by start or by length.** Both have counter-examples (P1). Sort by end.
2. **Integer division in ratios.** `7 / 3` and `5 / 2` are both `2`. Compare `a.value * b.weight` with `b.value * a.weight` in `long long`.
3. **Wrong tie rule.** `<` and `<=` give different answers when one range ends as another starts. Decide with the problem statement, then test `(1,4) (4,6)`.
4. **A max-heap where you need a min-heap.** `priority_queue<int>` puts the **largest** on top. Add `greater<int>` for the smallest.
5. **Sorting once when new items appear.** In P4 and P5, a merged item must go back into the heap.
6. **Forgetting expired items.** In P8, remove events whose end day has passed before you attend one.

## Practice list

- [ ] [Maximum Units on a Truck](https://leetcode.com/problems/maximum-units-on-a-truck/) (LeetCode 1710, Easy): take the box types with the most units first.
- [ ] [Maximum Bags With Full Capacity of Rocks](https://leetcode.com/problems/maximum-bags-with-full-capacity-of-rocks/) (LeetCode 2279, Medium): fill the bags that miss the fewest rocks.
- [ ] [Maximum Number of Weeks for Which You Can Work](https://leetcode.com/problems/maximum-number-of-weeks-for-which-you-can-work/) (LeetCode 1953, Medium): the largest project against all the others.
- [ ] [Maximum Number of Eaten Apples](https://leetcode.com/problems/maximum-number-of-eaten-apples/) (LeetCode 1705, Medium): walk the days, eat the apple that rots first.
- [ ] [Minimum Time to Build Blocks](https://leetcode.com/problems/minimum-time-to-build-blocks/) (LeetCode 1199, Hard, Premium): merge the two quickest, as in Huffman; the cost is the split time plus the slower one.
- [ ] [Earliest Possible Day of Full Bloom](https://leetcode.com/problems/earliest-possible-day-of-full-bloom/) (LeetCode 2136, Hard): plant the seed that grows longest first.

## Interview questions

<details>
<summary><strong>Q1. How do you prove that "earliest end first" is right?</strong></summary>

I use an exchange argument. I take any best answer and replace its first activity with the one that ends earliest. That one ends no later, so nothing starts to overlap and the count is the same. Repeating this on the remaining activities turns the best answer into the greedy answer.

</details>

<details>
<summary><strong>Q2. Why does the ratio greedy work for the fractional knapsack but not for 0/1?</strong></summary>

With cutting, the bag is filled completely (or holds every item), so I only care how much each unit of weight earns. Without cutting, a high ratio item can leave empty room that nothing fits. Then a lower ratio combination that fills the bag can be worth more, so I need DP.

</details>

<details>
<summary><strong>Q3. When do you need a heap in a greedy, and when is sorting enough?</strong></summary>

Sorting is enough when all choices are known at the start and their order never changes. I need a heap when new choices appear while I work, or when I may cancel the worst earlier choice.

</details>

<details>
<summary><strong>Q4. In Course Schedule III, what changes if each course has a value?</strong></summary>

Dropping the longest course is no longer safe. I still sort by last day, then run a 0/1 knapsack over the days used, in O(n * D) for the largest last day D.

</details>
