# Hashing and Randomized Design

> **Level:** Intermediate · **Priority:** T1 · **Time:** 240 min · **Read first:** [Hash tables from zero](../02-arrays-strings-hashing/03-hash-tables-from-zero.md), [Binary search basics](../04-sorting-searching/06-binary-search-basics.md) · **Next:** [System-style design problems](05-system-style-design.md)

A design problem asks you to write a class whose methods are called many times, in any order. This chapter covers the ones built on hash maps: random picks, values that change over time, rate limiting, hit counting and event tracking.

## Quick revision

- **Design method:** list the methods, ask what each must find or change, then pick a structure for each need.
- A **hash map** finds, adds and deletes by key in O(1) **on average**. It keeps no order, and it cannot pick a random key quickly.
- **O(1) random pick:** keep the items in a `vector` with no holes, and pick a random index.
- **O(1) delete from that vector:** move the last item into the hole, then `pop_back()`. The order of items is lost.
- Add a map from **value to index**, so that you can find the hole. Update the index of the moved item.
- **With duplicates:** map each value to a **set of indexes**.
- **Latest value at or before time t:** keep a sorted history for each key. Binary search for the first time greater than t, then step back one.
- **Cooldown** ("once every 10 seconds"): map each key to the next time it is allowed.
- **Events in the last W seconds:** a queue of times, or W buckets reused in a circle.
- A window of 300 seconds that ends at t covers `t - 299` to `t`.
- **Start and end events:** one map for events that are still open, one map for totals (sum and count).
- **Min or max of values that get corrected:** an ordered `multiset`, or heaps with **lazy deletion** (throw away an old entry only when it reaches the top).
- Use `find` to look something up. `m[key]` creates the key if it is missing.
- Sums of many times or prices often need `long long`.

## How to recognize it

Ask these four questions.

1. Must you build a **class** with several methods that are called in any order, mixing reads and writes?
2. Does some method need to find a thing **by a key**: an id, a name, a value or a point?
3. Is there a limit such as "O(1) on average", or so many calls that scanning all the data on each call is too slow?
4. Can you name, for every method, one structure that does its job fast?

If the answers are yes, the solution is usually a hash map plus, when needed, one more structure that gives what the map cannot.

| Words in the problem | What they tell you |
|---|---|
| "insert, remove and getRandom in O(1)" | `vector` plus a map from value to index, delete by swap with last |
| "duplicates allowed", "probability linear in the number of copies" | `vector` holds every copy, the map holds a set of indexes |
| "return the value set at the largest time at or before t" | A sorted history per key, binary search |
| "timestamps are strictly increasing" | Appending keeps the history sorted for free |
| "at most once every 10 seconds", "cooldown" | Map from key to the next allowed time |
| "in the past 300 seconds", "the last 5 minutes" | Queue that drops old events, or a ring of time buckets |
| "chronological order" and "the past W seconds" | Events older than the window can be thrown away forever |
| "check in and check out", "average time between" | A map of open events and a map of totals |
| "records arrive out of order", "a later record corrects an earlier one" | Map from time to value, plus an ordered set or heaps for min and max |
| "the cheapest 5", while items are rented and returned | One ordered set for each group, plus a map from item to its price |
| "encode and decode", "shorten and restore" | Hash maps for both directions |
| "stream of points, count the shapes" | Count of each point. Loop over one corner and calculate the others |
| "mostly zero", "sparse" | Store only the non-zero entries, with their indexes |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| A fixed capacity, "evict the least recently used" | [LRU and LFU cache](01-lru-and-lfu-cache.md) | You must reorder keys on every use. |
| A stack or a queue that also reports its min or max | [Stack and queue design](02-stack-and-queue-design.md) | Items leave in a fixed order, so no search by key is needed. |
| Random pick with weights, a shuffle, or a sample from a long stream | [Randomized algorithms](../11-math-geometry-games/06-randomized-algorithms.md) | The hard part is the probability, not insert and delete. |
| "The median of all numbers so far" | [Two heaps](../05-core-patterns/15-two-heaps.md) | You need the middle of the order. |
| "The k-th smallest" or "rank of x", with updates | [Order statistics trees](../12-advanced-data-structures/07-order-statistics-and-pbds.md) | A hash map has no order, and `std::set` cannot count ranks quickly. |
| Sum over any range of times, while old values change | [Fenwick tree](../12-advanced-data-structures/03-fenwick-tree.md) | An array of running totals must be rebuilt after each change. |
| "All words that start with a prefix" | [Trie](../07-trees/13-trie.md) | A hash map matches whole keys only. |

## 1. The idea in plain English

Think of a library with a shelf sorted by title and a card box sorted by author. Each answers a different question, and a new book must go into **both**. Designs work the same way: you combine structures, and every write keeps all of them correct.

A tiny example: a class with `add(name)`, `has(name)` and `removeOldest()`. A hash set handles `add` and `has`, but it has no order. A queue remembers the order, but searching it is O(n). Use both.

| Structure (C++) | Fast at | Cannot do quickly |
|---|---|---|
| `unordered_map`, `unordered_set` | Find, insert, erase by key: O(1) on average, O(n) worst case | Order, min, "nearest key", random pick |
| `vector` | Read by index, add or remove at the end: O(1) (adding is amortized, which means averaged over many calls) | Search by value, delete in the middle and keep the order |
| `map`, `set`, `multiset` (a set that allows equal values) | Find, insert, erase, nearest key: O(log n). Smallest and largest: O(1) | Read by index |
| `priority_queue` (heap) | See the top: O(1). Push and pop: O(log n) | Find or delete any other item |
| `queue`, `deque` | Add and remove at the ends: O(1) | Search by value |

To find the design, take each method, say what it must **find** and **change**, and pick a structure for that. If one method is still slow, add a structure for it. Then check that every write updates every structure.

## 2. Random pick in O(1): a vector plus an index map

You need three methods: `insert`, `remove` and `getRandom`, where every stored value is equally likely.

- A hash set inserts and removes fast. But it has no positions. To reach "item number 5" you must walk to it, which is O(n).
- A `vector` picks fast: choose a random index. But removing from the middle shifts everything after it, which is O(n).

The trick: **the order of a set does not matter**. So do not shift. Move the last item into the hole.

```text
remove(20):

index     0    1    2    3
values  [10] [20] [30] [40]     the hole is at index 1
values  [10] [40] [30] [40]     copy the last value into the hole
values  [10] [40] [30]          drop the last slot
```

To find the hole without searching, keep a map from each value to its index. Here is the state after every operation. `{10:0}` means "value 10 is at index 0".

```text
operation     values          index map              note
insert(10)    [10]            {10:0}
insert(20)    [10, 20]        {10:0, 20:1}
insert(30)    [10, 20, 30]    {10:0, 20:1, 30:2}
remove(10)    [30, 20]        {30:0, 20:1}           30 moved from index 2 to 0
getRandom()   [30, 20]        {30:0, 20:1}           pick index 0 or 1, each 1/2
remove(20)    [30]            {30:0}                 20 was last, it "moved" onto itself
remove(30)    []              {}
```

The pick is fair because the vector has no holes. With n values there are n indexes, and each is chosen with probability 1/n. The full class is [P7](#p7-insert-delete-getrandom-o1-leetcode-380-medium).

For the random index, use `mt19937` with `uniform_int_distribution`. Avoid `rand() % n`. It can favor some results, and the largest value of `rand()` may be as small as 32767, so large indexes might never be picked.

## 3. Values that change over time

Suppose a price is set at time 1, again at time 4 and again at time 7. What was it at time 5?

```text
time:    1    2    3    4    5    6    7    8
set:     a              b              c
asked:                       ^  answer b: the last set at or before 5
```

Do not store a value for every second. Store only the **changes**, as a list of `(time, value)` pairs sorted by time. The question becomes: find the last entry with `time <= t`. Binary search does that in O(log n).

| Question | On a sorted list of times |
|---|---|
| Last time at or before t | `upper_bound(t)`, then step back one. If it was already at the start, there is none |
| First time at or after t | `lower_bound(t)` |
| How many times are in `[from, to]` | `upper_bound(to) - lower_bound(from)` |

(`lower_bound(x)` is the first position with a value of at least x. `upper_bound(x)` is the first position with a value greater than x.)

If new times always grow, a `vector` with `push_back` stays sorted, and [P6](#p6-time-based-key-value-store-leetcode-981-medium) uses it. If times arrive in any order, inserting into a vector costs O(n). Use a `map` then: call `history.upper_bound(t)`. If the result is `begin()`, there is no value. Otherwise the answer is the entry before it.

## 4. Rate limiting and hit counting

A **rate limiter** decides if an action is allowed now, based on how often it happened before. A **hit counter** reports how many events happened recently.

| Rule or question | What to keep for each key | Where |
|---|---|---|
| "At most once every W seconds" | One number: the next allowed time | [P1](#p1-logger-rate-limiter-leetcode-359-easy-premium) |
| "How many events in the last W seconds?" | A queue of times, or W buckets | [P5](#p5-design-hit-counter-leetcode-362-medium-premium) |
| "At most K in each clock window" (fixed window) | The window number and a count | below |
| "At most K in **any** W seconds" (sliding window log) | A queue of up to K accepted times | [System-style design](05-system-style-design.md) |
| "Allow short bursts, limit the long-run rate" (token bucket) | A token count and the last refill time | [System-style design](05-system-style-design.md) |

A **fixed window counter** cuts time into blocks: 0 to 9, 10 to 19, and so on. Each block allows K actions. It is cheap, but it has a weakness at the border. With K = 2 and W = 10:

```text
block 0 (times 0..9)  |  block 1 (times 10..19)
              8    9  |  10   11
             ok   ok  |  ok   ok        4 actions pass within 4 seconds
```

If the rule says "never more than K in any W seconds", this is not enough. Use the sliding window log.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// At most `limit` actions per user in each block of `window` seconds. Needs time >= 0, window > 0.
class FixedWindowLimiter {
    int limit, window;
    unordered_map<string, pair<int, int>> state;  // user -> (block number, actions used)
public:
    FixedWindowLimiter(int limit, int window) : limit(limit), window(window) {}

    bool allow(const string& user, int time) {
        int block = time / window;
        auto& [savedBlock, used] = state[user];  // a new user starts as (0, 0)
        if (savedBlock != block) {               // a new block: forget the old count
            savedBlock = block;
            used = 0;
        }
        if (used >= limit) return false;
        used++;
        return true;
    }
};

int main() {
    FixedWindowLimiter limiter(2, 10);
    assert(limiter.allow("ann", 8));    // ann: (0, 1)
    assert(limiter.allow("ann", 9));    // ann: (0, 2)
    assert(!limiter.allow("ann", 9));   // block 0 is full
    assert(limiter.allow("bob", 9));    // each user has a separate count
    assert(limiter.allow("ann", 10));   // ann: (1, 1)
    assert(limiter.allow("ann", 11));   // ann: (1, 2), the border burst
    assert(!limiter.allow("ann", 19));
    assert(!FixedWindowLimiter(0, 10).allow("ann", 0));  // a limit of zero allows nothing
    cout << "All tests passed\n";
}
```

## 5. Event tracking with maps

Many problems feed your class a stream of events and then ask about them. Do not store every event and recount. Store **exactly what the questions need**, and update it as each event arrives.

| The question | Keep |
|---|---|
| Has this been seen? How many times? | A set, or a map from key to count |
| Average of finished events | Sum and count for each key |
| A start event, later matched by an end event | A map of open events, erased at the end event |
| Min or max, while old records are corrected | Map from id to current value, plus a `multiset` or two heaps |

**Compound keys** are keys made of two parts, such as (from station, to station). With `map` you can use a `pair` directly. With `unordered_map` you can join two strings with a separator that never appears inside them. Without a separator, `"ab" + "c"` and `"a" + "bc"` become the same key. [Hash tables from zero](../02-arrays-strings-hashing/03-hash-tables-from-zero.md) shows how to hash a pair.

## 6. Solved problems

### P1. Logger Rate Limiter ([LeetCode 359](https://leetcode.com/problems/logger-rate-limiter/), Easy, Premium)

**Problem:** Decide whether to print a message at a given time. After a message is printed at time t, the same text is blocked until time `t + 10`. Times never decrease.

**Example:** `(1, "a")` prints. `(3, "a")` is blocked. `(11, "a")` prints, because `11 >= 1 + 10`.

**Pattern:** Design: data structure, Hash map lookup

**How to recognize it:** "At most once every 10 seconds, for each message" is a cooldown per key. The only question about a key is "when may it appear again?".

**Brute force:** Keep a list of all printed messages with their times, and scan it on each call. Each call costs O(n) comparisons, and n grows forever.

**Key idea:** Map each message to the next time it is allowed. Change that number only when you print. A blocked call must not extend the block.

**Dry run:**

| Call | Next allowed before | Result | Map after |
|---|---|---|---|
| `(1, "a")` | none | print | `a:11` |
| `(2, "b")` | none | print | `a:11, b:12` |
| `(3, "a")` | 11 | block | `a:11, b:12` |
| `(11, "a")` | 11 | print | `a:21, b:12` |
| `(11, "b")` | 12 | block | `a:21, b:12` |
| `(12, "b")` | 12 | print | `a:21, b:22` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Logger {
    unordered_map<string, int> nextAllowed;  // message -> first time it may print again
public:
    bool shouldPrintMessage(int timestamp, string message) {
        auto it = nextAllowed.find(message);
        if (it != nextAllowed.end() && timestamp < it->second) return false;
        nextAllowed[message] = timestamp + 10;  // only a printed message starts a new block
        return true;
    }
};

int main() {
    Logger logger;
    assert(logger.shouldPrintMessage(1, "a"));
    assert(logger.shouldPrintMessage(2, "b"));
    assert(!logger.shouldPrintMessage(3, "a"));
    assert(logger.shouldPrintMessage(11, "a"));  // exactly 10 later is allowed
    assert(!logger.shouldPrintMessage(11, "b"));
    assert(logger.shouldPrintMessage(12, "b"));
    assert(!logger.shouldPrintMessage(12, "b"));  // twice at the same time
    cout << "All tests passed\n";
}
```

**Complexity:** O(L) average time per call, where L is the message length, because the string is hashed and compared. L is at most 30 here, so this is O(1). Space O(m * L) for m different messages.

**Follow-up:** "The map grows forever." Also keep a queue of `(time, message)` for printed messages. On each call, pop entries that are at least 10 old and erase them from the map. Each entry enters and leaves once, so the cost stays O(1) amortized and on average.

### P2. Dot Product of Two Sparse Vectors ([LeetCode 1570](https://leetcode.com/problems/dot-product-of-two-sparse-vectors/), Medium, Premium)

**Problem:** Build a class for a vector that is mostly zeros. It must compute the dot product with another such vector: multiply the values at equal indexes and add the results. The length is at most 100,000, and values are 0 to 100.

**Example:** `[2,0,0,3,0,4]` and `[0,5,0,6,0,7]` give `3*6 + 4*7 = 46`.

**Pattern:** Design: data structure, Two pointers: same direction

**How to recognize it:** "Sparse" means most entries are zero. A zero adds nothing to the sum, so you should neither store it nor visit it.

**Brute force:** Keep both full arrays and loop over all n indexes. O(n) time and space, even if only two entries are not zero.

**Key idea:** Store the non-zero entries as `(index, value)` pairs. They are already sorted by index. Walk through both lists together. Move the pointer with the smaller index, and multiply when the indexes match.

**Dry run:** `A = (0,2) (3,3) (5,4)` and `B = (1,5) (3,6) (5,7)`.

| A entry | B entry | Action | Sum |
|---|---|---|---|
| (0,2) | (1,5) | 0 < 1, advance A | 0 |
| (3,3) | (1,5) | 1 < 3, advance B | 0 |
| (3,3) | (3,6) | match, add 18, advance both | 18 |
| (5,4) | (5,7) | match, add 28, advance both | 46 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class SparseVector {
    vector<pair<int, int>> entries;  // (index, value) for non-zero values, sorted by index
public:
    SparseVector(vector<int>& nums) {
        for (int i = 0; i < (int)nums.size(); i++)
            if (nums[i] != 0) entries.push_back({i, nums[i]});
    }

    int dotProduct(SparseVector& vec) {
        int i = 0, j = 0;
        int sum = 0;  // at most 10^5 * 100 * 100 = 10^9
        while (i < (int)entries.size() && j < (int)vec.entries.size()) {
            if (entries[i].first < vec.entries[j].first) i++;  // no partner on the other side
            else if (entries[i].first > vec.entries[j].first) j++;
            else sum += entries[i++].second * vec.entries[j++].second;
        }
        return sum;
    }
};

int main() {
    vector<int> a = {2, 0, 0, 3, 0, 4}, b = {0, 5, 0, 6, 0, 7};
    vector<int> zeros = {0, 0, 0, 0, 0, 0}, other = {9, 0, 0, 0, 0, 0};
    SparseVector va(a), vb(b), vz(zeros), vo(other);
    assert(va.dotProduct(vb) == 46);
    assert(va.dotProduct(vz) == 0);   // nothing stored on one side
    assert(va.dotProduct(vo) == 18);  // only index 0 matches
    assert(vb.dotProduct(vo) == 0);   // no index in common
    cout << "All tests passed\n";
}
```

**Complexity:** Building is O(n). A product is O(a + b), where a and b are the counts of non-zero entries. Space O(a) for each vector.

**Follow-up:** "What if one vector has far fewer entries?" Loop over the short list and binary search each index in the long one: O(a log b). A hash map from index to value gives O(a) on average, but uses more memory per entry.

### P3. Encode and Decode TinyURL ([LeetCode 535](https://leetcode.com/problems/encode-and-decode-tinyurl/), Medium)

**Problem:** Write `encode`, which turns a long URL into a short one, and `decode`, which gives the long URL back. You choose the method.

**Example:** `encode("https://site.com/a/very/long/page")` may return `"http://tinyurl.com/0"`. Decoding that returns the long URL.

**Pattern:** Design: data structure, Hashing

**How to recognize it:** "Shorten and restore" needs a lookup in both directions. A long text cannot be packed into a few characters in general, so the short form is only a **ticket**. You must store the original.

**Key idea:** Give each new URL the next number from a counter, and write the number in **base 62** (digits, small letters, capital letters) to keep it short. Map code to URL for `decode`. Map URL to code, so that the same URL does not get two codes.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    unordered_map<string, string> codeToLong, longToCode;
    long long counter = 0;
    const string prefix = "http://tinyurl.com/";

    static string toBase62(long long number) {
        const string digits = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ";
        string code;
        do {  // do-while, so that the number 0 still produces one character
            code += digits[number % 62];
            number /= 62;
        } while (number > 0);
        reverse(code.begin(), code.end());
        return code;
    }

public:
    string encode(string longUrl) {
        auto it = longToCode.find(longUrl);
        if (it == longToCode.end()) {
            it = longToCode.emplace(longUrl, toBase62(counter++)).first;
            codeToLong[it->second] = longUrl;
        }
        return prefix + it->second;
    }

    string decode(string shortUrl) {
        return codeToLong[shortUrl.substr(prefix.size())];  // shortUrl came from encode
    }
};

int main() {
    Solution solution;
    string url = "https://site.com/a/very/long/page";
    assert(solution.encode(url) == "http://tinyurl.com/0");
    assert(solution.decode("http://tinyurl.com/0") == url);
    assert(solution.encode(url) == "http://tinyurl.com/0");  // same URL, same code
    string last;
    for (int i = 1; i <= 62; i++) last = solution.encode("u" + to_string(i));
    assert(last == "http://tinyurl.com/10");  // counter value 62 needs two characters
    assert(solution.decode(last) == "u62");
    cout << "All tests passed\n";
}
```

**Complexity:** O(L) average time for each call, where L is the length of the long URL. Space O(total length of the stored URLs).

**Follow-up:** "Counter codes are easy to guess." Pick 6 random base-62 characters instead, and pick again while the code is already taken. There are 62^6, about 57 billion, such codes, so repeats are rare while few are used. "What about several servers with counters?" Give each its own range.

### P4. Design Underground System ([LeetCode 1396](https://leetcode.com/problems/design-underground-system/), Medium)

**Problem:** Travellers check in at one station and later check out at another. Report the average travel time from a given start station to a given end station.

**Example:** One trip from A to B takes 7 and another takes 11. `getAverageTime("A", "B")` is 9.

**Pattern:** Design: data structure, Group by key

**How to recognize it:** There are matching start and end events with an id, and a question about an average per pair of stations. That is the open-events map plus the totals map.

**Brute force:** Store every finished trip and scan them all for each average. O(number of trips) for each query.

**Key idea:** `open` maps a traveller id to `(start station, start time)`. At check out, compute the duration, add it to the totals of the route, and erase the open entry. An average needs only the sum and the count.

**Dry run:**

| Call | open | totals as (sum, count) |
|---|---|---|
| `checkIn(1, "A", 3)` | `1:(A,3)` | empty |
| `checkIn(2, "A", 5)` | `1:(A,3), 2:(A,5)` | empty |
| `checkOut(1, "B", 10)` | `2:(A,5)` | `A>B:(7,1)` |
| `checkOut(2, "B", 16)` | empty | `A>B:(18,2)` |
| `getAverageTime("A", "B")` | empty | returns 18 / 2 = 9 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class UndergroundSystem {
    unordered_map<int, pair<string, int>> open;           // id -> (start station, start time)
    unordered_map<string, pair<long long, int>> totals;  // route -> (sum of times, trips)
public:
    void checkIn(int id, string stationName, int t) {
        open[id] = {stationName, t};
    }

    void checkOut(int id, string stationName, int t) {
        auto [start, startTime] = open[id];  // a copy, so erasing below is safe
        open.erase(id);
        auto& [sum, trips] = totals[start + ">" + stationName];  // names never contain '>'
        sum += t - startTime;  // long long: 10000 trips of 10^6 each pass the int limit
        trips++;
    }

    double getAverageTime(string startStation, string endStation) {
        auto [sum, trips] = totals[startStation + ">" + endStation];  // at least one trip exists
        return (double)sum / trips;
    }
};

int main() {
    UndergroundSystem system;
    system.checkIn(1, "A", 3);
    system.checkIn(2, "A", 5);
    system.checkOut(1, "B", 10);
    system.checkOut(2, "B", 16);
    assert(system.getAverageTime("A", "B") == 9.0);
    system.checkIn(1, "B", 20);  // the same traveller again, the other direction
    system.checkOut(1, "A", 25);
    assert(system.getAverageTime("B", "A") == 5.0);
    assert(system.getAverageTime("A", "B") == 9.0);
    system.checkIn(3, "ab", 30);
    system.checkOut(3, "c", 31);
    system.checkIn(4, "a", 40);
    system.checkOut(4, "bc", 50);
    assert(system.getAverageTime("ab", "c") == 1.0);  // the separator keeps routes apart
    assert(system.getAverageTime("a", "bc") == 10.0);
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) average time per call, because station names have at most 10 characters. Space O(open trips + different routes).

### P5. Design Hit Counter ([LeetCode 362](https://leetcode.com/problems/design-hit-counter/), Medium, Premium)

**Problem:** Record hits at given times (in seconds), and return the number of hits in the past 300 seconds. Times in the calls never decrease.

**Example:** Hits at 1, 1 and 2. `getHits(300)` is 3. `getHits(301)` is 1, because time 1 is now outside the window `2..301`.

**Pattern:** Design: data structure, Queue simulation, Circular buffer

**How to recognize it:** "In the past 300 seconds" is a time window that only moves forward. What falls out never comes back.

**Brute force:** Keep every hit and count the recent ones on each query. O(total hits) per query.

**Key idea:** Keep a queue of `(time, hits at that time)` and a running total. Before using the total, pop entries with `time <= now - 300`. They are at the front, because times arrive in order.

**Dry run:**

| Call | Queue after, front first | Result or total |
|---|---|---|
| `hit(1)` | `(1,1)` | total 1 |
| `hit(1)` | `(1,2)` | total 2 |
| `hit(2)` | `(1,2) (2,1)` | total 3 |
| `getHits(300)` | `(1,2) (2,1)`, since `1 > 0` | 3 |
| `getHits(301)` | `(2,1)`, since `1 <= 1` | 1 |
| `hit(302)` | `(302,1)`, since `2 <= 2` | total 1 |
| `getHits(602)` | empty, since `302 <= 302` | 0 |

The program also has a second version, a **ring of 300 buckets**. Time t uses slot `t % 300`. If the slot holds another time, that time differs by a multiple of 300, so it is too old and can be overwritten.

For example, `hit(1)`, `hit(1)` and `hit(2)` leave slot 1 as `(time 1, count 2)` and slot 2 as `(2, 1)`. Later `hit(302)` also maps to slot 2, and overwrites it with `(302, 1)`. `getHits(302)` then skips slot 1, which is too old, and returns 1.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class HitCounter {
    deque<pair<int, int>> recent;  // (time, hits at that time), oldest first
    int total = 0;

    void expire(int now) {
        while (!recent.empty() && recent.front().first <= now - 300) {
            total -= recent.front().second;
            recent.pop_front();
        }
    }

public:
    void hit(int timestamp) {
        expire(timestamp);
        if (!recent.empty() && recent.back().first == timestamp) recent.back().second++;
        else recent.push_back({timestamp, 1});
        total++;
    }

    int getHits(int timestamp) {
        expire(timestamp);
        return total;
    }
};

class RingHitCounter {
    array<int, 300> times{}, counts{};  // all zero at the start
public:
    void hit(int timestamp) {
        int slot = timestamp % 300;
        if (times[slot] != timestamp) {  // the slot holds an expired time
            times[slot] = timestamp;
            counts[slot] = 0;
        }
        counts[slot]++;
    }

    int getHits(int timestamp) {
        int total = 0;
        for (int slot = 0; slot < 300; slot++)
            if (timestamp - times[slot] < 300) total += counts[slot];
        return total;
    }
};

int main() {
    HitCounter counter;
    assert(counter.getHits(1) == 0);  // nothing yet
    counter.hit(1);
    counter.hit(1);
    counter.hit(2);
    assert(counter.getHits(300) == 3);
    assert(counter.getHits(301) == 1);
    counter.hit(302);
    assert(counter.getHits(302) == 1);
    assert(counter.getHits(602) == 0);

    // Random test of both versions against a list of every hit.
    mt19937 rng(7);
    HitCounter queueVersion;
    RingHitCounter ringVersion;
    vector<int> all;
    int now = 1;
    for (int step = 0; step < 3000; step++) {
        now += rng() % 4 == 0 ? (int)(rng() % 200) : 0;  // often many calls at one time
        if (rng() % 2) {
            queueVersion.hit(now);
            ringVersion.hit(now);
            all.push_back(now);
        } else {
            int expected = 0;
            for (int t : all) expected += t > now - 300;
            assert(queueVersion.getHits(now) == expected);
            assert(ringVersion.getHits(now) == expected);
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** Queue version: O(1) amortized per call, because each entry is pushed once and popped once. Space O(different times in the window), at most 300 with whole seconds. Ring version: `hit` is O(1), `getHits` is O(300), and space is always 300 slots.

**Follow-up:** "What if there are millions of hits per second?" Both versions store one count per second, so memory does not grow with the hits. Use `long long` for the counts.

### P6. Time Based Key-Value Store ([LeetCode 981](https://leetcode.com/problems/time-based-key-value-store/), Medium)

**Problem:** `set(key, value, time)` stores a value. `get(key, time)` returns the value of the key with the largest stored time that is not after `time`, or `""`. The times given to `set` strictly increase.

**Example:** Set `k = "a"` at 1 and `k = "b"` at 4. `get("k", 3)` is `"a"`, and `get("k", 0)` is `""`.

**Pattern:** Design: data structure, Binary search on index

**How to recognize it:** There are two searches: an exact one (the key) and a "latest at or before" one (the time). The first calls for a hash map. The second calls for binary search on sorted data.

**Brute force:** Scan the history of the key on each `get`. O(n) per call, and there are up to 200,000 calls.

**Key idea:** Map each key to a vector of `(time, value)`. It is sorted, because times only grow. Binary search for the first time **greater** than the one asked. The answer is just before it.

**Dry run:** history `(1,a) (4,b) (7,c)`, asked time 5. The search range is `[low, high)`.

| low | high | mid | time at mid | Move |
|---|---|---|---|---|
| 0 | 3 | 1 | 4 <= 5 | `low = 2` |
| 2 | 3 | 2 | 7 > 5 | `high = 2` |

`low = 2` is the first later entry, so the answer is index 1, value `b`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class TimeMap {
    unordered_map<string, vector<pair<int, string>>> history;  // sorted by time
public:
    void set(string key, string value, int timestamp) {
        history[key].push_back({timestamp, value});
    }

    string get(string key, int timestamp) {
        auto it = history.find(key);  // find, so that a miss does not create the key
        if (it == history.end()) return "";
        const auto& entries = it->second;
        int low = 0, high = (int)entries.size();
        while (low < high) {  // find the first entry later than timestamp
            int mid = low + (high - low) / 2;
            if (entries[mid].first <= timestamp) low = mid + 1;
            else high = mid;
        }
        return low == 0 ? "" : entries[low - 1].second;
    }
};

int main() {
    TimeMap store;
    assert(store.get("k", 5) == "");  // unknown key
    store.set("k", "a", 1);
    store.set("k", "b", 4);
    store.set("k", "c", 7);
    assert(store.get("k", 5) == "b");
    assert(store.get("k", 4) == "b");  // exact time
    assert(store.get("k", 0) == "");   // before the first entry
    assert(store.get("k", 99) == "c");
    assert(store.get("k", 3) == "a");
    cout << "All tests passed\n";
}
```

**Complexity:** `set` is O(L) amortized on average, and `get` is O(L + log n) on average, where L is the length of the strings and n is the number of entries of that key. Hashing and copying strings cost O(L). Space is O(total length of everything stored).

### P7. Insert Delete GetRandom O(1) ([LeetCode 380](https://leetcode.com/problems/insert-delete-getrandom-o1/), Medium)

**Problem:** Build a set with `insert`, `remove` and `getRandom`, each in O(1) on average. `insert` and `remove` return `false` when nothing changes. Every value must be equally likely, and `getRandom` is never called on an empty set.

**Example:** Insert 1 and 2, then remove 1. `getRandom` must now return 2.

**Pattern:** Design: data structure, Randomized algorithm, Hash map lookup

**How to recognize it:** "getRandom" with equal probability needs positions with no holes, so an array. "O(1) remove by value" needs a map from the value to its position.

**Brute force:** Use only a vector. Finding a value to remove it is O(n).

**Key idea:** The vector plus index map of [section 2](#2-random-pick-in-o1-a-vector-plus-an-index-map). To remove, move the last value into the hole.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class RandomizedSet {
    vector<int> values;                // the set, with no holes
    unordered_map<int, int> indexOf;   // value -> its index in values
    mt19937 rng{12345};                // fixed seed: repeatable. random_device{}() varies it
public:
    bool insert(int val) {
        if (indexOf.count(val)) return false;
        indexOf[val] = (int)values.size();
        values.push_back(val);
        return true;
    }

    bool remove(int val) {
        auto it = indexOf.find(val);
        if (it == indexOf.end()) return false;
        int hole = it->second;
        int last = values.back();
        values[hole] = last;
        indexOf[last] = hole;  // update first: when last == val, the next lines still remove it
        values.pop_back();
        indexOf.erase(val);
        return true;
    }

    int getRandom() {
        uniform_int_distribution<int> pick(0, (int)values.size() - 1);
        return values[pick(rng)];
    }

    bool isConsistent() const {  // for the tests only
        for (int i = 0; i < (int)values.size(); i++)
            if (indexOf.at(values[i]) != i) return false;
        return indexOf.size() == values.size();
    }
};

int main() {
    RandomizedSet mySet;
    assert(mySet.insert(1));
    assert(!mySet.remove(2));  // missing value
    assert(mySet.insert(2));
    assert(mySet.remove(1));
    assert(!mySet.insert(2));  // already there
    assert(mySet.getRandom() == 2);
    assert(mySet.remove(2) && mySet.isConsistent());  // remove the only value

    mt19937 rng(1);
    set<int> model;
    for (int step = 0; step < 5000; step++) {
        int value = (int)(rng() % 11) - 5;  // few values, so repeats and misses are common
        if (rng() % 2) assert(mySet.insert(value) == model.insert(value).second);
        else assert(mySet.remove(value) == (model.erase(value) == 1));
        assert(mySet.isConsistent());
        if (!model.empty()) assert(model.count(mySet.getRandom()));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) on average for each operation (amortized for `insert`, because the vector sometimes grows). O(n) space.

### P8. Detect Squares ([LeetCode 2013](https://leetcode.com/problems/detect-squares/), Medium)

**Problem:** Points arrive one at a time, and duplicates count separately. For a query point, count the ways to choose three stored points that form with it a square with sides parallel to the axes and area above zero. Coordinates are 0 to 1000, with at most 3000 calls.

**Example:** Store `(1,1)`, `(3,1)` and `(1,3)`. `count((3,3))` is 1. Add `(1,1)` again, and it is 2.

**Pattern:** Design: data structure, Frequency counting, Enumeration

**How to recognize it:** It is a stream of points with a "how many ways" query. Duplicates multiply the number of ways, so keep a **count** for each point. One chosen corner and the query point fix the whole square.

**Brute force:** Try every group of three stored points. O(n^3) per query.

**Key idea:** Call the query point Q. Choose a second corner P in the **same column** as Q, at a different height. The signed side is `d = P.y - Qy`. The other two corners are in column `Qx + d` (one square) or `Qx - d` (the other). Multiply the counts of the three corners. Each square has one such P, so none is counted twice.

```text
d = -2, left, (1,1) twice: ways = 1 * 1 * 2 = 2

y=3   (1,3) *-------* Q = (3,3)
            |       |
y=1   (1,1) *-------* P = (3,1)
           x=1     x=3
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class DetectSquares {
    unordered_map<int, unordered_map<int, int>> columns;  // x -> (y -> number of copies)

    int copies(int x, int y) const {  // a lookup that never inserts
        auto column = columns.find(x);
        if (column == columns.end()) return 0;
        auto cell = column->second.find(y);
        return cell == column->second.end() ? 0 : cell->second;
    }

public:
    void add(vector<int> point) {
        columns[point[0]][point[1]]++;
    }

    int count(vector<int> point) {
        int qx = point[0], qy = point[1];
        auto column = columns.find(qx);
        if (column == columns.end()) return 0;
        int ways = 0;  // at most 3000 points: int is enough
        for (auto [y, sameColumn] : column->second) {
            int d = y - qy;
            if (d == 0) continue;  // zero area
            for (int x : {qx + d, qx - d})
                ways += sameColumn * copies(x, qy) * copies(x, y);
        }
        return ways;
    }
};

int main() {
    DetectSquares squares;
    assert(squares.count({3, 3}) == 0);  // empty
    squares.add({1, 1});
    squares.add({3, 1});
    squares.add({1, 3});
    assert(squares.count({3, 3}) == 1);
    squares.add({1, 1});
    assert(squares.count({3, 3}) == 2);  // a duplicate gives another choice
    squares.add({5, 1});
    squares.add({5, 3});
    assert(squares.count({3, 3}) == 3);  // plus one square on the right
    assert(squares.count({3, 5}) == 0);  // no complete square
    squares.add({3, 3});
    assert(squares.count({3, 3}) == 3);  // a copy of Q itself is never a corner
    cout << "All tests passed\n";
}
```

**Complexity:** `add` is O(1) on average. `count` is O(k) on average, where k is the number of different y values in column Qx, at most 1001. Space O(different points).

### P9. Stock Price Fluctuation ([LeetCode 2034](https://leetcode.com/problems/stock-price-fluctuation/), Medium)

**Problem:** Records `(time, price)` arrive in any order, and a later record for the same time replaces the price. Return the price at the latest time, the maximum price and the minimum price. Queries come only after at least one update.

**Example:** `update(1,10)`, `update(2,5)`: current 5, maximum 10. Then `update(1,3)`: maximum 5, minimum 3.

**Pattern:** Design: data structure, Ordered set, Lazy deletion

**How to recognize it:** "A later record corrects an earlier one" means you must **remove** an old price while still knowing the maximum and minimum. One variable for the maximum cannot do that.

**Brute force:** Keep only a map from time to price, and scan it for each maximum or minimum. O(n) per query.

**Key idea:** A hash map gives the old price of a time. An ordered `multiset` holds all current prices, because two times may share a price. One variable holds the latest time.

**Dry run:**

| Call | price by time | multiset | latest | current, max, min |
|---|---|---|---|---|
| `update(1,10)` | `1:10` | `{10}` | 1 | 10, 10, 10 |
| `update(2,5)` | `1:10, 2:5` | `{5,10}` | 2 | 5, 10, 5 |
| `update(1,3)` | `1:3, 2:5` | `{3,5}` | 2 | 5, 5, 3 |
| `update(4,3)` | `1:3, 2:5, 4:3` | `{3,3,5}` | 4 | 3, 5, 3 |
| `update(1,8)` | `1:8, 2:5, 4:3` | `{3,5,8}` | 4 | 3, 8, 3 |

The second class uses **heaps with lazy deletion**. A heap cannot delete from its middle, so a corrected record simply stays inside. When an entry reaches the top, compare it with the map. If the price differs, the entry is **stale** (out of date): pop it.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class StockPrice {
    unordered_map<int, int> priceAt;
    multiset<int> prices;
    int latest = 0;
public:
    void update(int timestamp, int price) {
        auto it = priceAt.find(timestamp);
        if (it != priceAt.end()) prices.erase(prices.find(it->second));  // one copy only
        priceAt[timestamp] = price;
        prices.insert(price);
        latest = max(latest, timestamp);
    }
    int current() { return priceAt[latest]; }
    int maximum() { return *prices.rbegin(); }
    int minimum() { return *prices.begin(); }
};

class StockPriceHeaps {
    using Entry = pair<int, int>;  // (price, time)
    unordered_map<int, int> priceAt;
    priority_queue<Entry> high;
    priority_queue<Entry, vector<Entry>, greater<Entry>> low;
    int latest = 0;

    template <class Heap>
    int freshTop(Heap& heap) {
        while (priceAt[heap.top().second] != heap.top().first) heap.pop();  // stale entry
        return heap.top().first;
    }

public:
    void update(int timestamp, int price) {
        priceAt[timestamp] = price;
        high.push({price, timestamp});
        low.push({price, timestamp});
        latest = max(latest, timestamp);
    }
    int current() { return priceAt[latest]; }
    int maximum() { return freshTop(high); }
    int minimum() { return freshTop(low); }
};

int main() {
    StockPrice stock;
    stock.update(1, 10);
    assert(stock.current() == 10 && stock.maximum() == 10 && stock.minimum() == 10);
    stock.update(2, 5);
    stock.update(1, 3);
    assert(stock.current() == 5 && stock.maximum() == 5 && stock.minimum() == 3);
    stock.update(4, 3);
    stock.update(1, 8);  // the other 3 must survive
    assert(stock.current() == 3 && stock.maximum() == 8 && stock.minimum() == 3);

    mt19937 rng(5);
    StockPrice a;
    StockPriceHeaps b;
    map<int, int> model;
    for (int step = 0; step < 2000; step++) {
        int time = 1 + rng() % 20, price = 1 + rng() % 10;
        a.update(time, price);
        b.update(time, price);
        model[time] = price;
        int low = INT_MAX, high = 0;
        for (auto [t, p] : model) low = min(low, p), high = max(high, p);
        assert(a.current() == model.rbegin()->second && b.current() == a.current());
        assert(a.minimum() == low && b.minimum() == low);
        assert(a.maximum() == high && b.maximum() == high);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** With the multiset, `update` is O(log n) on average, where n is the number of different times. The queries are O(1), on average for `current`. Space O(n). With heaps, u updates give O(log u) per `update`, amortized O(log u) for `maximum` and `minimum` (each entry is popped at most once), and O(u) space.

### P10. Insert Delete GetRandom O(1) - Duplicates allowed ([LeetCode 381](https://leetcode.com/problems/insert-delete-getrandom-o1-duplicates-allowed/), Hard)

**Problem:** The same as P7, but equal values may be stored many times. `insert` returns `true` if the value was absent before. `remove` deletes one copy and returns `false` if there is none. A value with more copies must be proportionally more likely.

**Example:** Insert 1, 1 and 2. `getRandom` returns 1 with probability 2/3.

**Pattern:** Design: data structure, Randomized algorithm, Hash map lookup

**How to recognize it:** It is P7 with "duplicates". One value now has many positions, so the map must hold a **set of indexes**.

**Brute force:** Keep a vector and search it on `remove`. O(n) per removal.

**Key idea:** The vector holds every copy, so a uniform index gives the right probabilities. To remove, take **any** index of the value as the hole and move the last item there. Update the index set of the moved value: **add the hole first, then erase the old last index**. In that order, the code also works when the two indexes are equal, or the two values are equal.

**Dry run:** `begin()` of an unordered set may give any index. This trace takes 0 first.

| Operation | values | index sets | Note |
|---|---|---|---|
| `insert(1)` | `[1]` | `1:{0}` | returns true |
| `insert(1)` | `[1,1]` | `1:{0,1}` | returns false |
| `insert(2)` | `[1,1,2]` | `1:{0,1} 2:{2}` | returns true |
| `remove(1)` | `[2,1]` | `1:{1} 2:{0}` | hole 0, the 2 moves into it |
| `remove(1)` | `[2]` | `2:{0}` | hole 1 is the last slot, key 1 is erased |
| `remove(2)` | `[]` | empty | |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class RandomizedCollection {
    vector<int> values;                              // every copy, with no holes
    unordered_map<int, unordered_set<int>> indexes;  // value -> where its copies are
    mt19937 rng{12345};
public:
    bool insert(int val) {
        unordered_set<int>& own = indexes[val];
        bool wasAbsent = own.empty();
        own.insert((int)values.size());
        values.push_back(val);
        return wasAbsent;
    }

    bool remove(int val) {
        auto it = indexes.find(val);
        if (it == indexes.end()) return false;
        int hole = *it->second.begin();
        int lastIndex = (int)values.size() - 1;
        int last = values[lastIndex];
        it->second.erase(hole);
        indexes[last].insert(hole);      // add first ...
        indexes[last].erase(lastIndex);  // ... then erase: correct even if hole == lastIndex
        values[hole] = last;
        values.pop_back();
        if (indexes[val].empty()) indexes.erase(val);  // keep "a key exists" == "a copy exists"
        return true;
    }

    int getRandom() {
        uniform_int_distribution<int> pick(0, (int)values.size() - 1);
        return values[pick(rng)];
    }

    int copies(int val) const { return indexes.count(val) ? (int)indexes.at(val).size() : 0; }

    bool isConsistent() const {  // for the tests only
        size_t stored = 0;
        for (const auto& [value, own] : indexes) {
            if (own.empty()) return false;
            for (int i : own)
                if (i >= (int)values.size() || values[i] != value) return false;
            stored += own.size();
        }
        return stored == values.size();
    }
};

int main() {
    RandomizedCollection bag;
    assert(bag.insert(1));
    assert(!bag.insert(1));
    assert(bag.insert(2));
    int ones = 0;
    for (int i = 0; i < 3000; i++) ones += bag.getRandom() == 1;
    assert(ones > 1800 && ones < 2200);  // about 2/3
    assert(bag.remove(1) && bag.remove(1) && !bag.remove(1));
    assert(bag.getRandom() == 2);
    assert(bag.remove(2) && bag.isConsistent());  // now empty

    mt19937 rng(3);
    multiset<int> model;
    for (int step = 0; step < 5000; step++) {
        int value = rng() % 5;
        if (rng() % 2) {
            assert(bag.insert(value) == (model.count(value) == 0));
            model.insert(value);
        } else {
            auto it = model.find(value);
            assert(bag.remove(value) == (it != model.end()));
            if (it != model.end()) model.erase(it);
        }
        assert(bag.copies(value) == (int)model.count(value) && bag.isConsistent());
        if (!model.empty()) assert(model.count(bag.getRandom()));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) on average for each operation (amortized for `insert`). O(n) space for n stored copies.

**Follow-up:** "Why a set of indexes and not a vector?" When a value moves, you must delete one **particular** index, the old last one. A set does that in O(1) on average. A plain vector would need a search.

### P11. Design Movie Rental System ([LeetCode 1912](https://leetcode.com/problems/design-movie-rental-system/), Hard)

**Problem:** Each entry `[shop, movie, price]` is one copy of a movie, and a shop has at most one copy of each movie. `search(movie)` returns the 5 cheapest shops with an unrented copy (all, if fewer), ordered by price, then shop. `rent(shop, movie)` and `drop(shop, movie)` rent and return a copy, and `report()` returns the 5 cheapest rented copies (all, if fewer) as `[shop, movie]`, ordered by price, then shop, then movie.

Limits: up to 300,000 shops and 100,000 entries, movie ids and prices from 1 to 10,000, and at most 100,000 calls. `rent` gets only an unrented copy, and `drop` only a rented one.

**Example:** Entries `[0,1,5]`, `[1,1,4]`, `[2,1,5]`, `[1,2,5]`. `search(1)` is `[1,0,2]`: shop 1 is cheapest, and shops 0 and 2 tie on price. After `rent(2,1)`, `rent(0,1)` and `rent(1,2)`, `report()` is `[[0,1],[1,2],[2,1]]`: all cost 5, so shops decide.

**Pattern:** Design: data structure, Ordered set, Hash map lookup

**How to recognize it:** Look for four clues.

- "The cheapest 5", asked often, with fixed tie rules: keep copies **already sorted**.
- `rent` and `drop` move a copy between two groups, from any position. An ordered set can erase any item quickly, but a heap cannot.
- `search` looks at one movie, but `report` looks at all movies: one set per movie, and one global set.
- `rent` and `drop` do not give the price: a hash map must find it.

**Brute force:** Give each copy a "rented" flag. For each query, scan all m entries, sort the matching copies and take 5. That is O(m log m) per query, too slow for 100,000 calls.

**Key idea:** Keep three structures.

- `priceOf`: (shop, movie) to price.
- `unrented[movie]`: a set of `(price, shop)`.
- `rented`: one set of `(price, shop, movie)`.

Every copy is either in its movie's set or in `rented`. `rent` looks up the price to know the exact item to erase, and moves it to `rented`. `drop` moves it back. A set compares tuples field by field, here in tie-rule order, so a query only reads from the front.

**Dry run:** the example, then one `drop`.

| Call | `unrented[1]` | `unrented[2]` | `rented` | Returns |
|---|---|---|---|---|
| start | `(4,1) (5,0) (5,2)` | `(5,1)` | empty | |
| `search(1)` | same | same | empty | `[1,0,2]` |
| `rent(2,1)` | `(4,1) (5,0)` | `(5,1)` | `(5,2,1)` | |
| `rent(0,1)` | `(4,1)` | `(5,1)` | `(5,0,1) (5,2,1)` | |
| `rent(1,2)` | `(4,1)` | empty | `(5,0,1) (5,1,2) (5,2,1)` | |
| `report()` | same | same | same | `[[0,1],[1,2],[2,1]]` |
| `drop(0,1)` | `(4,1) (5,0)` | empty | `(5,1,2) (5,2,1)` | |
| `search(1)` | same | same | same | `[1,0]` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class MovieRentingSystem {
    unordered_map<long long, int> priceOf;             // copy key -> price
    unordered_map<int, set<pair<int, int>>> unrented;  // movie -> (price, shop)
    set<tuple<int, int, int>> rented;                  // (price, shop, movie)

    static long long key(int shop, int movie) {
        return shop * 10001LL + movie;  // unique, and too big for int
    }

public:
    MovieRentingSystem(int /* n */, vector<vector<int>>& entries) {
        for (const vector<int>& entry : entries) {
            int shop = entry[0], movie = entry[1], price = entry[2];
            priceOf[key(shop, movie)] = price;
            unrented[movie].insert({price, shop});
        }
    }

    vector<int> search(int movie) {
        vector<int> shops;
        auto found = unrented.find(movie);
        if (found == unrented.end()) return shops;  // unknown movie
        for (auto [price, shop] : found->second) {
            shops.push_back(shop);
            if (shops.size() == 5) break;
        }
        return shops;
    }

    void rent(int shop, int movie) {
        int price = priceOf.at(key(shop, movie));
        unrented[movie].erase({price, shop});
        rented.insert({price, shop, movie});
    }

    void drop(int shop, int movie) {
        int price = priceOf.at(key(shop, movie));
        rented.erase({price, shop, movie});
        unrented[movie].insert({price, shop});
    }

    vector<vector<int>> report() {
        vector<vector<int>> rows;
        for (auto [price, shop, movie] : rented) {
            rows.push_back({shop, movie});
            if (rows.size() == 5) break;
        }
        return rows;
    }
};

int main() {
    using Rows = vector<vector<int>>;
    Rows entries = {{0, 1, 5}, {1, 1, 4}, {2, 1, 5}, {1, 2, 5}};
    MovieRentingSystem system(3, entries);
    assert(system.search(1) == vector<int>({1, 0, 2}));
    system.rent(2, 1);
    system.rent(0, 1);
    system.rent(1, 2);
    assert(system.report() == Rows({{0, 1}, {1, 2}, {2, 1}}));  // equal prices: by shop
    system.drop(0, 1);
    assert(system.search(1) == vector<int>({1, 0}));
    assert(system.report() == Rows({{1, 2}, {2, 1}}));
    assert(system.search(2).empty() && system.search(9).empty());  // all rented, unknown

    Rows many;
    for (int movie = 6; movie >= 1; movie--) many.push_back({299999, movie, 8});
    for (int shop = 0; shop < 6; shop++) many.push_back({shop, 10000, 9 - shop});
    MovieRentingSystem large(300000, many);
    assert(large.report().empty());
    assert(large.search(10000) == vector<int>({5, 4, 3, 2, 1}));  // only 5 of 6 shops
    for (int movie = 6; movie >= 1; movie--) large.rent(299999, movie);
    Rows rows = large.report();          // same price and shop: by movie
    assert(rows.size() == 5 && rows[0][1] == 1 && rows[4][1] == 5);
    cout << "All tests passed\n";
}
```

**Complexity:** Building takes O(m log m) on average for m entries. `rent` and `drop` take O(1) average hash lookups and O(log m) set work. `search` and `report` read at most 5 items from the front of a set: O(log m) at most, after an O(1) average lookup in `search`. Space O(m).

**Follow-up:** "A shop changes a price." Erase the old tuple from `unrented[movie]`. If nothing was erased, the copy is rented, so erase it from `rented`. Insert the new tuple into the same set and update `priceOf`. This costs O(log m) after O(1) average lookups.

## Common pitfalls

1. **Erasing from the map in the wrong order.** In P7, `indexOf.erase(val)` followed by `indexOf[last] = hole` brings `val` back when `last == val`. Update the moved item first, then erase.
2. **`rand() % size`.** Biased: see [section 2](#2-random-pick-in-o1-a-vector-plus-an-index-map). Use `mt19937` with `uniform_int_distribution`.
3. **`m[key]` for a lookup.** It inserts a missing key, so queries make the map grow. Use `find`.
4. **`prices.erase(price)` on a multiset.** It removes every copy. Write `prices.erase(prices.find(price))`, and only when you know the price is there.
5. **Window borders.** The last 300 seconds at time t are `t - 299` to `t`, so expire `time <= t - 300`. Test both sides of the border.
6. **Restarting a cooldown on a blocked call.** In P1, if blocked calls also write `t + 10`, a message sent every second prints only once. Write only when you print.
7. **Joining key parts with no separator.** Different pairs become one key.

## Practice list

- [ ] [Frequency Tracker](https://leetcode.com/problems/frequency-tracker/) (LeetCode 2671, Medium): count each number, and count how many numbers have each frequency.
- [ ] [Finding Pairs With a Certain Sum](https://leetcode.com/problems/finding-pairs-with-a-certain-sum/) (LeetCode 1865, Medium): a frequency map of the large array, loop over the small one.
- [ ] [Product of the Last K Numbers](https://leetcode.com/problems/product-of-the-last-k-numbers/) (LeetCode 1352, Medium): prefix products, restarted after a zero.
- [ ] [Design a Number Container System](https://leetcode.com/problems/design-a-number-container-system/) (LeetCode 2349, Medium): index to number, and number to an ordered set of indexes.
- [ ] [Implement Router](https://leetcode.com/problems/implement-router/) (LeetCode 3508, Medium): a queue, a set against duplicates, and sorted times per destination.

## Interview questions

<details>
<summary><strong>Q1. Why not use only a std::set for getRandom?</strong></summary>

A `std::set` can insert and remove in O(log n), but it cannot jump to the item at position k. You must step through it, which is O(n). A vector reads any position in O(1).

</details>

<details>
<summary><strong>Q2. Swap with last changes the order. Is the pick still fair?</strong></summary>

Yes. Each stored copy still has exactly one index, and there are no holes. So a uniform index gives each copy probability 1/n.

</details>

<details>
<summary><strong>Q3. Are your operations really O(1)?</strong></summary>

They are O(1) on average. A hash map takes O(n) in the worst case, when many keys fall into one bucket, and a rehash or a vector growth makes a single call slow. If the worst case matters, an ordered `map` guarantees O(log n) for lookups.

</details>

<details>
<summary><strong>Q4. Your hit counter now runs on many servers. What changes?</strong></summary>

Each server can keep its own counts per second, and a query adds them up. I would ask how fresh the answer must be, because a slightly old total is much cheaper.

</details>
