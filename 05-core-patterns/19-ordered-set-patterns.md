# Ordered Set Patterns

> **Level:** Intermediate · **Priority:** T1 · **Time:** 180 min · **Read first:** [C++ and the STL](../00-start-here/04-cpp-stl-for-problem-solving.md), [Binary search basics](../04-sorting-searching/06-binary-search-basics.md), [Heaps from zero](../07-trees/11-heap-from-zero.md) · **Next:** [Offline query processing](20-offline-query-processing.md)

An ordered set is a container that stays sorted while you add and remove items. This chapter teaches how to use `std::set`, `std::multiset` and `std::map` to answer "what is the closest value", "what is the smallest now" and "which item is free next".

## Quick revision

- `set` keeps unique values in sorted order. `multiset` allows copies. `map` keeps keys in sorted order, each with a value.
- Insert, erase and search cost O(log n). Reading the smallest (`*s.begin()`) or the largest (`*s.rbegin()`) costs O(1).
- First value `>= x`: `s.lower_bound(x)`. First value `> x`: `s.upper_bound(x)`.
- Last value `<= x`: step back once from `upper_bound(x)`. Last value `< x`: step back once from `lower_bound(x)`.
- Check `it != s.end()` before you read, and `it != s.begin()` before you step back.
- Call the member function `s.lower_bound(x)`. `std::lower_bound(s.begin(), s.end(), x)` costs O(n) on a set.
- In a `multiset`, `erase(value)` removes **all** copies. `erase(s.find(value))` removes one copy, and the value must be present.
- **Sliding window:** insert the new value, erase one copy of the value that leaves.
- **Next free item:** keep the free ids in a set. Use `lower_bound(p)`, and go back to `begin()` if you reach `end()`.
- **Intervals:** keep disjoint intervals in a `map` from start to end. Only the intervals near your new one can touch it.
- **MEX** (smallest missing value): keep a set of the missing values. The answer is its first element.
- **Two multisets** can hold the k smallest values and the rest, with a running sum of the first part.
- A heap is enough when you only need one end. A sorted vector is enough when the data stops changing.
- A plain set cannot give the k-th smallest value, or the count of smaller values, in O(log n).

## How to recognize it

Ask these four questions. If all four answers are yes, use an ordered set or map.

1. Does the collection **change** while you ask questions about it?
2. Does the answer depend on **order**: the nearest value, the smallest, the largest, or the first free item at or after a position?
3. Do you need that answer after many of the changes, so that sorting again each time is too slow?
4. Is a heap not enough, because you need a **neighbour of a given value**, **both ends**, or the **removal of any item**?

| Words in the problem | What they tell you |
|---|---|
| "closest value", "minimum absolute difference" against earlier items | Keep the earlier items in a set. Check `lower_bound(x)` and the value before it |
| "the smallest value greater than or equal to" | `lower_bound` |
| "indices at least x apart" | Delay each insert until its index is far enough behind |
| "indices at most k apart", plus a rule about values | Keep a window of the last k items in a set |
| "update or remove a record, then report the highest and lowest" | A `multiset` of values, or a `set` of (value, id) pairs |
| "assign the lowest numbered free one", "the next available one, wrapping around" | A set of free ids |
| "the smallest room or slot that is big enough" | A `multiset` of free sizes and `lower_bound(need)` |
| "book", "add a range", "remove a range", "keep the intervals disjoint" | A `map` from start to end |
| "smallest missing number" while the data changes | A set of missing values |
| "sum of the k smallest", "drop the largest and smallest k", with changes | Two or three multisets that split the data |

One pair of lookalikes causes most mistakes. Take `arr = [5, 9, 6]` and stand at the `5`.

| Question | Answer | Tool |
|---|---|---|
| What is the **first** value to the right that is at least 5? | 9, the nearest by **position** | [Monotonic stack](12-monotonic-stack.md) |
| What is the **smallest** value to the right that is at least 5? | 6, the nearest by **value** | Ordered set |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| You only insert, and remove the smallest (or the largest) | [Heap](14-top-k-and-heaps.md) | A heap does this with less memory and less work per step. |
| All data arrives first, then you only search | Sort once and [binary search](../04-sorting-searching/06-binary-search-basics.md) | Nothing changes, so a tree gives no benefit. |
| "Have I seen exactly this value?" | [Hash set](../02-arrays-strings-hashing/04-hashing-patterns.md) | O(1) on average. You do not need order. |
| Only the max or min of each sliding window | [Monotonic queue](13-monotonic-queue.md) | O(n) in total, against O(n log k) with a set. |
| The next greater element by position | [Monotonic stack](12-monotonic-stack.md) | The question is about the nearest index, not the nearest value. |
| "How many values are smaller than x", or "the k-th smallest", with changes | [Fenwick tree](../12-advanced-data-structures/03-fenwick-tree.md) or [order statistics tree](../12-advanced-data-structures/07-order-statistics-and-pbds.md) | A set does not store subtree sizes, so it cannot count quickly. |
| Sum or minimum over a range of **indices**, with updates | [Segment tree](../12-advanced-data-structures/01-segment-tree.md) | A set is ordered by value, not by position in the array. |
| All intervals are given at once | [Merge intervals](09-merge-intervals.md) | Sorting once is simpler. |

## 1. The idea in plain English

Think of a bookshelf where the books always stand in order of height. You can push a new book into its correct place. You can pull any book out. You can quickly find "the first book that is at least 20 cm tall". The books next to it are the nearest in height.

Here is a tiny problem. Prices arrive one at a time. For each price, find the closest **earlier** price.

```text
prices = [50, 80, 55, 78]
```

In a sorted collection, the closest value to `x` is one of only two neighbours: the first value that is at least `x`, or the value just before it. Every other value is farther away.

| New price | Earlier prices, sorted | First `>=` price | Value before it | Closest (distance) |
|---|---|---|---|---|
| 50 | `{}` | none | none | none |
| 80 | `{50}` | none | 50 | 50 (30) |
| 55 | `{50, 80}` | 80 | 50 | 50 (5) |
| 78 | `{50, 55, 80}` | 80 | 55 | 80 (2) |

Why not use another container?

- An unsorted array finds the neighbours only by reading everything: O(n) for each price.
- A sorted array finds them with binary search, but each insert must shift elements: O(n).
- A hash set is fast, but it has no order. It cannot say what is "just above 55".
- An ordered set does both the insert and the search in O(log n).

Common C++ libraries build `std::set` as a balanced [binary search tree](../07-trees/06-bst-from-zero.md). Balanced means that its height stays O(log n). You do not have to write it.

## 2. The three containers

| Operation | `set<int>` | `multiset<int>` | `map<int, V>` | Cost |
|---|---|---|---|---|
| Add | `s.insert(x)`, ignored if present | `s.insert(x)`, keeps a copy | `m[key] = value`, replaces | O(log n) |
| Search | `s.find(x)`, `s.count(x)` | `s.find(x)`, one of the copies | `m.find(key)` | O(log n) |
| Nearest | `lower_bound`, `upper_bound` | same | same, by key | O(log n) |
| Remove by value | `s.erase(x)` | `s.erase(x)`, all copies | `m.erase(key)` | O(log n), plus 1 for each removed copy |
| Remove by iterator | `s.erase(it)` | one copy | one entry | O(1) amortized |
| Smallest, largest | `*s.begin()`, `*s.rbegin()` | same | `m.begin()->first` | O(1) |

An **iterator** is a marker that points at one element. `end()` is a marker one place after the last element, so you must never read it. "Amortized" means the average cost over a long run of operations.

Watch the contents after every operation.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

template <class Container>
void show(const string& action, const Container& items) {
    cout << action << " ->";
    for (int value : items) cout << ' ' << value;
    cout << '\n';
}

int main() {
    set<int> unique;
    for (int value : {30, 10, 20, 20}) {
        unique.insert(value);
        show("set insert " + to_string(value), unique);
    }
    unique.erase(10);
    show("set erase 10", unique);

    multiset<int> copies = {10, 20, 20, 20, 30};
    copies.erase(copies.find(20));  // one copy
    show("multiset erase one 20", copies);
    copies.erase(20);               // every copy
    show("multiset erase all 20", copies);

    map<int, string> seats = {{7, "Ana"}, {2, "Bo"}};
    seats[5] = "Cy";   // new key
    seats[7] = "Dee";  // existing key: the value is replaced
    cout << "map ->";
    for (const auto& [seat, name] : seats) cout << ' ' << seat << ':' << name;
    cout << '\n';
}
```

```text output
set insert 30 -> 30
set insert 10 -> 10 30
set insert 20 -> 10 20 30
set insert 20 -> 10 20 30
set erase 10 -> 20 30
multiset erase one 20 -> 10 20 20 30
multiset erase all 20 -> 10 30
map -> 2:Bo 5:Cy 7:Dee
```

Two rules about changes:

- You cannot edit a value inside a set, because that could break the order. Erase it and insert the new value.
- Erasing an element breaks only the iterators to that element. Inserting breaks none.

## 3. Nearest value above or below

There are four "nearest value" questions. Two member functions answer all of them:

- `s.lower_bound(x)` points at the first value that is **at least** `x`.
- `s.upper_bound(x)` points at the first value that is **greater than** `x`.

```text
s:        10      20      30      40      end()
                          ^       ^
          lower_bound(30) +       + upper_bound(30)

the value before lower_bound(30) is 20, the last value <  30
the value before upper_bound(30) is 30, the last value <= 30
```

| You want | Iterator | No answer when |
|---|---|---|
| Smallest value `>= x` | `s.lower_bound(x)` | it equals `end()` |
| Smallest value `> x` | `s.upper_bound(x)` | it equals `end()` |
| Largest value `<= x` | `prev(s.upper_bound(x))` | `upper_bound(x)` equals `begin()` |
| Largest value `< x` | `prev(s.lower_bound(x))` | `lower_bound(x)` equals `begin()` |

Why does stepping back work? `upper_bound(x)` is the first value that is too big for "at most x". Everything before it is `<= x`, and the nearest of those is directly before it.

`prev(it)` returns the iterator one place earlier. It must never be called on `begin()`, because nothing is there. Doing it is **undefined behaviour**: C++ makes no promise about what happens next. The program may crash, or go on with a wrong value.

In the code below, `optional<int>` holds either a number or `nullopt`, which here means "no such value".

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

optional<int> atLeast(const set<int>& s, int x) {
    auto it = s.lower_bound(x);
    if (it == s.end()) return nullopt;
    return *it;
}

optional<int> above(const set<int>& s, int x) {
    auto it = s.upper_bound(x);
    if (it == s.end()) return nullopt;
    return *it;
}

optional<int> atMost(const set<int>& s, int x) {
    auto it = s.upper_bound(x);
    if (it == s.begin()) return nullopt;  // every value is greater than x
    return *prev(it);
}

optional<int> below(const set<int>& s, int x) {
    auto it = s.lower_bound(x);
    if (it == s.begin()) return nullopt;  // no value is smaller than x
    return *prev(it);
}

int main() {
    set<int> s = {10, 20, 30, 40};
    assert(atLeast(s, 30) == 30 && above(s, 30) == 40);
    assert(atMost(s, 30) == 30 && below(s, 30) == 20);
    assert(atLeast(s, 25) == 30 && atMost(s, 25) == 20);  // x itself is missing
    assert(!above(s, 40) && !below(s, 10));               // off both ends
    assert(!atLeast({}, 5) && !atMost({}, 5));            // empty set
    cout << "All tests passed\n";
}
```

Two variations come up often:

- **Pairs.** In a `set<pair<int, int>>`, `lower_bound({v, INT_MIN})` is the first pair whose first part is at least `v`.
- **Reverse order.** In a `set<int, greater<int>>` the largest value comes first. There, `lower_bound(x)` is the first value that is **at most** `x`.

## 4. The erase-one-from-multiset trap

A `multiset` has two erase calls that look alike and do different things.

```text
s = {5, 5, 5, 8}

s.erase(5)            ->  {8}          every copy of 5 is gone
s.erase(s.find(5))    ->  {5, 5, 8}    one copy is gone
s.erase(s.find(7))    ->  undefined behaviour: find returned end()
```

`erase(value)` means "remove this value". `erase(iterator)` means "remove this one element". When one copy leaves a window or a group, you want the second form.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Removes one copy. Returns false if the value is not there.
bool eraseOne(multiset<int>& s, int value) {
    auto it = s.find(value);
    if (it == s.end()) return false;  // erasing end() is not allowed
    s.erase(it);
    return true;
}

int main() {
    multiset<int> s = {5, 5, 5, 8};
    assert(eraseOne(s, 5) && s.count(5) == 2);
    assert(!eraseOne(s, 7) && s.size() == 3);  // missing value: nothing happens
    assert(s.erase(5) == 2);                   // returns how many copies it removed
    assert(s.size() == 1 && *s.begin() == 8);
    cout << "All tests passed\n";
}
```

`s.count(value)` costs O(log n + c), where `c` is the number of copies. To ask only "is it there", use `s.find(value) != s.end()`.

## 5. Keeping a sliding window in a set

A **window** is a block of neighbouring elements. When it slides one step, one value enters and one value leaves. A `multiset` handles both in O(log k), where `k` is the window size, and it keeps the window sorted.

Example: for each window of size 3, find the largest value minus the smallest.

```text
nums = [8, 3, 5, 9, 4]
```

| i | Enters | Leaves | Window, sorted | Largest - smallest |
|---|---|---|---|---|
| 0 | 8 | none | `{8}` | window not full |
| 1 | 3 | none | `{3, 8}` | window not full |
| 2 | 5 | none | `{3, 5, 8}` | 8 - 3 = 5 |
| 3 | 9 | 8 | `{3, 5, 9}` | 9 - 3 = 6 |
| 4 | 4 | 3 | `{4, 5, 9}` | 9 - 4 = 5 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Needs 1 <= k <= nums.size().
vector<long long> windowSpreads(const vector<int>& nums, int k) {
    multiset<int> window;  // a set would lose repeated values
    vector<long long> spreads;
    for (int i = 0; i < (int)nums.size(); i++) {
        window.insert(nums[i]);
        if (i >= k) window.erase(window.find(nums[i - k]));  // one copy only
        if (i >= k - 1) spreads.push_back((long long)*window.rbegin() - *window.begin());
    }
    return spreads;
}

int main() {
    assert((windowSpreads({8, 3, 5, 9, 4}, 3) == vector<long long>{5, 6, 5}));
    assert((windowSpreads({7}, 1) == vector<long long>{0}));
    assert((windowSpreads({4, 4, 1}, 2) == vector<long long>{0, 3}));  // a copy of 4 stays
    assert((windowSpreads({INT_MIN, INT_MAX}, 2) == vector<long long>{4294967295LL}));
    cout << "All tests passed\n";
}
```

This costs O(n log k) time. It uses O(k) space, not counting the list of results. For only the max and min, a [monotonic queue](13-monotonic-queue.md) is faster: O(n). The set is worth its extra cost when the question needs more than the two ends, such as "is there a value in the window within `t` of the new one?". That is Contains Duplicate III, solved in full in [AVL trees](../07-trees/07-avl-tree.md).

The window may also have a variable size. Insert at `right`, and erase one copy of `nums[left]` each time `left` moves.

## 6. The minimum and maximum of a changing group

Some problems change records by id: "player 2 now has score 40", "player 1 left". Then they ask who is lowest and highest. You need two structures that you always change together:

- A hash map from id to current score, so that you can find the **old** entry.
- A `set` of `(score, id)` pairs, so that both ends are ready. The id makes each pair unique, so a `set` is enough.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class ScoreBoard {
    unordered_map<int, int> scoreOf;  // id -> score
    set<pair<int, int>> ranked;       // (score, id)

public:
    void remove(int id) {
        auto it = scoreOf.find(id);
        if (it == scoreOf.end()) return;
        ranked.erase({it->second, id});  // the old score tells us which pair to erase
        scoreOf.erase(it);
    }
    void setScore(int id, int score) {
        remove(id);  // never leave the old pair behind
        scoreOf[id] = score;
        ranked.insert({score, id});
    }
    bool empty() const { return ranked.empty(); }
    // Both need a non-empty board. Each returns (score, id).
    pair<int, int> lowest() const { return *ranked.begin(); }
    pair<int, int> highest() const { return *ranked.rbegin(); }

    void print(const string& action) const {
        cout << action << " ->";
        for (auto [score, id] : ranked) cout << " (" << score << ',' << id << ')';
        cout << '\n';
    }
};

int main() {
    ScoreBoard board;
    board.setScore(1, 50);  board.print("set 1 to 50");
    board.setScore(2, 70);  board.print("set 2 to 70");
    board.setScore(3, 50);  board.print("set 3 to 50");
    board.setScore(2, 40);  board.print("set 2 to 40");
    board.remove(1);        board.print("remove 1");
    board.remove(9);        board.print("remove 9");
    auto [lowScore, lowId] = board.lowest();
    auto [highScore, highId] = board.highest();
    cout << "lowest: player " << lowId << " with " << lowScore << '\n';
    cout << "highest: player " << highId << " with " << highScore << '\n';
}
```

```text output
set 1 to 50 -> (50,1)
set 2 to 70 -> (50,1) (70,2)
set 3 to 50 -> (50,1) (50,3) (70,2)
set 2 to 40 -> (40,2) (50,1) (50,3)
remove 1 -> (40,2) (50,3)
remove 9 -> (40,2) (50,3)
lowest: player 2 with 40
highest: player 3 with 50
```

Pairs compare by the first part, then by the second. So among equal scores, `highest()` returns the largest id. If the problem wants the smallest id there, store `(score, -id)`.

Each change costs O(log n) for the set, plus a hash map step that is O(1) on average. The same pairing fits [Stock Price Fluctuation](../13-design-problems/04-hashing-and-randomized-design.md) and [Design a Food Rating System](../13-design-problems/05-system-style-design.md).

## 7. Picking the next free item

Seats, servers, rooms and chairs follow one shape. Keep the ids of the **free** items in a set. Taking an item erases it. Releasing it inserts it again.

```text
seat      0   1   2   3   4
state     X   .   X   .   X          X = taken, . = free,  free = {1, 3}

smallest free seat           -> 1    *free.begin()
first free seat at or after 2 -> 3   free.lower_bound(2)
first free seat at or after 4 -> 1   lower_bound(4) is end(), so wrap to begin()
```

A second shape picks by size: "give me the smallest free block that is big enough". Keep the sizes in a `multiset` and call `lower_bound(need)`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class FreeSeats {
    set<int> freeIds;

public:
    explicit FreeSeats(int count) {
        for (int id = 0; id < count; id++) freeIds.insert(id);
    }
    // Takes the first free seat at or after `from`, wrapping around. -1 if full.
    int takeFrom(int from) {
        if (freeIds.empty()) return -1;
        auto it = freeIds.lower_bound(from);
        if (it == freeIds.end()) it = freeIds.begin();  // wrap around
        int id = *it;
        freeIds.erase(it);
        return id;
    }
    int takeSmallest() { return takeFrom(0); }
    void release(int id) { freeIds.insert(id); }  // id must be a real seat
};

// Removes and returns the smallest size that is at least `need`, or -1.
int takeBestFit(multiset<int>& sizes, int need) {
    auto it = sizes.lower_bound(need);
    if (it == sizes.end()) return -1;
    int size = *it;
    sizes.erase(it);  // one block, even if others have the same size
    return size;
}

int main() {
    FreeSeats seats(5);                // free {0,1,2,3,4}
    assert(seats.takeSmallest() == 0); // free {1,2,3,4}
    assert(seats.takeFrom(2) == 2);    // free {1,3,4}
    assert(seats.takeFrom(4) == 4);    // free {1,3}
    assert(seats.takeFrom(4) == 1);    // wraps, free {3}
    seats.release(0);                  // free {0,3}
    assert(seats.takeSmallest() == 0); // free {3}
    assert(seats.takeSmallest() == 3); // free {}
    assert(seats.takeSmallest() == -1);

    multiset<int> blocks = {4, 8, 8, 16};
    assert(takeBestFit(blocks, 5) == 8 && blocks.count(8) == 1);
    assert(takeBestFit(blocks, 4) == 4);
    assert(takeBestFit(blocks, 20) == -1 && blocks.size() == 2);
    cout << "All tests passed\n";
}
```

If you only ever take the **smallest** free id, a min-heap is enough, as in [Seat Reservation Manager](../07-trees/11-heap-from-zero.md). You need the set when the search starts at a given position or size.

The same idea speeds up searches. Suppose that many searches ask you to visit every unvisited position from `lo` to `hi`. Keep the positions that are **not visited yet** in a set. Begin at `lower_bound(lo)`. Visit and erase one position after another, until you reach `end()` or a position greater than `hi`. Each position is erased only once. So `q` searches over `n` positions cost O((n + q) log n) in total.

## 8. Interval bookkeeping in a map

You have a changing collection of covered ranges. New ranges arrive, old ones are removed, and you ask what is covered.

Keep only **disjoint** intervals (no two overlap) in a `map` from start to end. Write each one as `[start, end)`: `start` is inside and `end` is not. Intervals that touch are merged.

```text
number line   0  1  2  3  4  5  6  7  8  9  10 11 12
covered          [=====)        [=====)     [=====)
map              {1:3,           6:8,        10:12}

add [3, 6): it touches both neighbours, so the map becomes {1:8, 10:12}
```

Because the intervals are disjoint, sorting by start also sorts them by end. So only one interval to the left of the new one can reach into it: the one just before it. All others that it meets start inside it, and they follow in order.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class IntervalSet {
    map<int, int> parts;    // start -> end, each part is [start, end)
    long long covered = 0;  // total length of all parts

    void put(int start, int end) {
        parts[start] = end;
        covered += (long long)end - start;
    }
    map<int, int>::iterator drop(map<int, int>::iterator it) {
        covered -= (long long)it->second - it->first;
        return parts.erase(it);  // the next entry
    }

public:
    void add(int left, int right) {  // needs left < right
        auto it = parts.upper_bound(left);
        if (it != parts.begin() && prev(it)->second >= left) --it;  // >= also merges touching
        while (it != parts.end() && it->first <= right) {
            left = min(left, it->first);
            right = max(right, it->second);
            it = drop(it);
        }
        put(left, right);
    }
    void remove(int left, int right) {  // needs left < right
        auto it = parts.upper_bound(left);
        if (it != parts.begin() && prev(it)->second > left) --it;  // touching is not overlap
        while (it != parts.end() && it->first < right) {
            auto [start, end] = *it;
            it = drop(it);
            if (start < left) put(start, left);   // a piece survives on the left
            if (end > right) put(right, end);     // a piece survives on the right
        }
    }
    bool overlaps(int left, int right) const {  // needs left < right
        auto it = parts.lower_bound(right);     // from here on, parts start too late
        return it != parts.begin() && prev(it)->second > left;
    }
    bool contains(int point) const {
        auto it = parts.upper_bound(point);
        return it != parts.begin() && prev(it)->second > point;
    }
    long long length() const { return covered; }

    bool valid() const {  // parts are non-empty, in order, and never touch
        long long total = 0, lastEnd = LLONG_MIN;
        for (auto [start, end] : parts) {
            if (start >= end || start <= lastEnd) return false;
            lastEnd = end;
            total += (long long)end - start;
        }
        return total == covered;
    }
    void print(const string& action) const {
        cout << action << " ->";
        for (auto [start, end] : parts) cout << " [" << start << ',' << end << ')';
        cout << ", length " << covered << '\n';
    }
};

void randomTest() {
    mt19937 random(7);
    IntervalSet intervals;
    vector<bool> model(40, false);  // model[x] says whether [x, x+1) is covered
    for (int step = 0; step < 3000; step++) {
        int left = random() % 40, right = left + 1 + random() % (40 - left);
        if (step % 2 == 0 && random() % 2 == 0) right = left + 1;  // many short ones
        bool any = false;
        for (int x = left; x < right; x++) any = any || model[x];
        assert(intervals.overlaps(left, right) == any);
        bool adding = random() % 2 == 0;
        if (adding) intervals.add(left, right);
        else intervals.remove(left, right);
        for (int x = left; x < right; x++) model[x] = adding;
        for (int x = 0; x < 40; x++) assert(intervals.contains(x) == model[x]);
        assert(intervals.length() == count(model.begin(), model.end(), true));
        assert(intervals.valid());
    }
}

int main() {
    IntervalSet s;
    s.add(1, 3);     s.print("add [1,3)");
    s.add(6, 8);     s.print("add [6,8)");
    s.add(10, 12);   s.print("add [10,12)");
    s.add(3, 6);     s.print("add [3,6)");
    s.remove(2, 4);  s.print("remove [2,4)");
    s.remove(7, 11); s.print("remove [7,11)");
    assert(s.contains(4) && !s.contains(2) && !s.contains(7));
    assert(!s.overlaps(7, 11) && s.overlaps(6, 8));
    s.add(0, 20);    s.print("add [0,20)");
    s.remove(0, 20); s.print("remove [0,20)");
    randomTest();
}
```

```text output
add [1,3) -> [1,3), length 2
add [6,8) -> [1,3) [6,8), length 4
add [10,12) -> [1,3) [6,8) [10,12), length 6
add [3,6) -> [1,8) [10,12), length 9
remove [2,4) -> [1,2) [4,8) [10,12), length 7
remove [7,11) -> [1,2) [4,7) [11,12), length 5
add [0,20) -> [0,20), length 20
remove [0,20) ->, length 0
```

**Cost:** `overlaps` and `contains` are O(log n). One `add` or `remove` may erase many intervals. But an interval can be erased only once, and each call creates at most two. So the average over many calls is O(log n) per call.

For a booking system that only **rejects** clashes, you need just `overlaps` and an insert. That problem is [My Calendar I](09-merge-intervals.md). [Data Stream as Disjoint Intervals](09-merge-intervals.md) adds single points and merges them.

## 9. Set, heap or sorted vector?

| Need | `set` / `multiset` | `priority_queue` (heap) | Sorted `vector` |
|---|---|---|---|
| Insert | O(log n) | O(log n) | O(n), elements shift |
| Read the smallest | O(1) | O(1), one end only | O(1) |
| Read the other end | O(1) | not supported | O(1) |
| Remove any value | O(log n) per copy | not supported directly | O(n) |
| First value `>= x` | O(log n) | not supported | O(log n) |
| k-th smallest | O(k) steps | pop k times | O(1) |
| Memory | one node for each value, with pointers | one array | one array |

How to choose:

- **Heap:** you add things and take the best one. It is the simplest and cheapest choice for that job. To remove other items, you can use **lazy deletion**: leave the item inside, and throw it away when it reaches the top. See [two heaps](15-two-heaps.md).
- **Sorted vector:** the data is built once, or changes rarely, and you search it often or read it by position. It is also fine when n is small.
- **Set:** inserts, removals and neighbour searches are all mixed together.

Even where the table shows the same cost, a set is usually slower in practice than a heap or a sorted vector, because its nodes are spread around memory. When a heap can do the job, prefer the heap.

## 10. Two smaller tools

### The MEX with a set of missing values

The **MEX** (minimum excluded value) of a group is the smallest number `0, 1, 2, ...` that is not in it. The MEX of `{0, 1, 3}` is 2.

If the group never holds more than `c` values, they cannot cover all of the `c + 1` numbers `0..c`. So the MEX is always in that range. Keep a count for each of those numbers, and a set of the numbers whose count is zero. Use it when additions, removals and MEX questions are mixed.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class MexTracker {
    vector<int> count;
    set<int> missing;

public:
    // The group may hold at most `capacity` values at any time.
    explicit MexTracker(int capacity) : count(capacity + 1, 0) {
        for (int v = 0; v <= capacity; v++) missing.insert(v);
    }
    void add(int v) {
        if (v < 0 || v >= (int)count.size()) return;  // too big to change the answer
        if (count[v]++ == 0) missing.erase(v);
    }
    void remove(int v) {  // v must be in the group
        if (v < 0 || v >= (int)count.size()) return;
        if (--count[v] == 0) missing.insert(v);
    }
    int mex() const { return *missing.begin(); }
};

int main() {
    MexTracker group(5);
    assert(group.mex() == 0);                  // {}
    group.add(0);    assert(group.mex() == 1); // {0}
    group.add(1);    assert(group.mex() == 2); // {0,1}
    group.add(3);    assert(group.mex() == 2); // {0,1,3}
    group.add(2);    assert(group.mex() == 4); // {0,1,2,3}
    group.add(1);    assert(group.mex() == 4); // {0,1,1,2,3}
    group.remove(1); assert(group.mex() == 4); // one copy of 1 remains
    group.remove(1); assert(group.mex() == 1); // {0,2,3}
    group.add(99);   assert(group.mex() == 1); // ignored
    cout << "All tests passed\n";
}
```

Building the tracker costs O(c log c) time. After that, `add` and `remove` are O(log c), and `mex` is O(1). The space is O(c).

For a fixed array with no changes, [cyclic sort](10-cyclic-sort.md) finds the missing value without a set.

### Two multisets that split a stream

To keep the sum of the `k` smallest values while values come and go, split the data into two multisets:

- `low` holds the k smallest values (all of them, if there are fewer than k). `lowSum` is their sum.
- `high` holds the rest. No value in `low` is larger than a value in `high`.

Only the border between them ever needs repair, and at most one value crosses it per operation. With k = 2:

| Operation | `low` | `high` | `lowSum` |
|---|---|---|---|
| add 7 | `{7}` | `{}` | 7 |
| add 3 | `{3, 7}` | `{}` | 10 |
| add 9 | `{3, 7}` | `{9}` | 10 |
| add 1 | `{1, 3}` | `{7, 9}` | 4 |
| remove 3 | `{1, 7}` | `{9}` | 8 |
| remove 9 | `{1, 7}` | `{}` | 8 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class SmallestK {
    int k;
    multiset<int> low, high;
    long long lowSum = 0;

public:
    explicit SmallestK(int k) : k(k) {}  // needs k >= 0

    void add(int value) {
        low.insert(value);
        lowSum += value;
        if ((int)low.size() > k) {  // push the largest of low across the border
            auto largest = prev(low.end());
            lowSum -= *largest;
            high.insert(*largest);
            low.erase(largest);
        }
    }
    bool remove(int value) {
        auto it = high.find(value);
        if (it != high.end()) {  // equal copies are interchangeable
            high.erase(it);
            return true;
        }
        it = low.find(value);
        if (it == low.end()) return false;
        low.erase(it);
        lowSum -= value;
        if (!high.empty()) {  // refill low with the smallest of high
            lowSum += *high.begin();
            low.insert(*high.begin());
            high.erase(high.begin());
        }
        return true;
    }
    long long sum() const { return lowSum; }
};

int main() {
    SmallestK s(2);
    s.add(7); s.add(3); s.add(9); s.add(1);
    assert(s.sum() == 4);                      // 1 + 3
    assert(s.remove(3) && s.sum() == 8);       // 1 + 7
    assert(s.remove(9) && !s.remove(100));

    mt19937 random(11);
    for (int k = 0; k <= 4; k++) {
        SmallestK tested(k);
        vector<int> model;
        for (int step = 0; step < 600; step++) {
            int value = (int)(random() % 15) - 5;
            auto it = find(model.begin(), model.end(), value);
            if (random() % 2 == 0) {
                tested.add(value);
                model.push_back(value);
            } else {
                assert(tested.remove(value) == (it != model.end()));
                if (it != model.end()) model.erase(it);
            }
            vector<int> sorted = model;
            sort(sorted.begin(), sorted.end());
            int take = min(k, (int)sorted.size());
            assert(tested.sum() == accumulate(sorted.begin(), sorted.begin() + take, 0LL));
        }
    }
    cout << "All tests passed\n";
}
```

Each operation is O(log n). The same split, with the border in the middle, keeps a median: see [two heaps](15-two-heaps.md).

## 11. Solved problems

### P1. Minimum Absolute Difference Between Elements With Constraint ([LeetCode 2817](https://leetcode.com/problems/minimum-absolute-difference-between-elements-with-constraint/), Medium)

**Problem:** Find the smallest `|nums[i] - nums[j]|` over all pairs of indices that are at least `x` apart. Here `0 <= x < n`, so at least one such pair exists.

**Example:** `nums = [9, 4, 12, 8, 5]`, `x = 2` gives `1`. The values 9 and 8 are 3 indices apart, and they differ by 1.

**Pattern:** Ordered set

**How to recognize it:** You want the **closest value**, but only among indices that are far enough away. So the group of allowed partners grows as you scan, and you search it by value.

**Brute force:** Try every allowed pair. That is O(n^2): billions of pairs when n = 100,000.

**Key idea:** Let `j` be the right index of the pair. Its allowed partners are the indices `0..j - x`. When you move to the next `j`, exactly one new index becomes allowed: insert `nums[j - x]`. Then check the two neighbours of `nums[j]` in the set.

**Dry run:** `nums = [9, 4, 12, 8, 5]`, `x = 2`.

| j | Insert | Set | `nums[j]` | First `>=` | Value before it | Best |
|---|---|---|---|---|---|---|
| 2 | 9 | `{9}` | 12 | none | 9 (3) | 3 |
| 3 | 4 | `{4, 9}` | 8 | 9 (1) | 4 (4) | 1 |
| 4 | 12 | `{4, 9, 12}` | 5 | 9 (4) | 4 (1) | 1 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minAbsoluteDifference(vector<int>& nums, int x) {
        set<int> allowed;  // nothing is ever removed, so copies add nothing
        int best = INT_MAX;
        for (int j = x; j < (int)nums.size(); j++) {
            allowed.insert(nums[j - x]);
            auto it = allowed.lower_bound(nums[j]);
            if (it != allowed.end()) best = min(best, *it - nums[j]);
            if (it != allowed.begin()) best = min(best, nums[j] - *prev(it));
        }
        return best;
    }
};

int run(vector<int> nums, int x) { return Solution().minAbsoluteDifference(nums, x); }

int main() {
    assert(run({9, 4, 12, 8, 5}, 2) == 1);
    assert(run({4, 3, 2, 4}, 2) == 0);       // equal values, far enough apart
    assert(run({10, 11, 20, 30}, 2) == 10);  // 10 and 11 are too close in index
    assert(run({7}, 0) == 0);                // x = 0 lets an index pair with itself
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time, because each step does one insert and one search. O(n) space for the set.

**Edge cases:** `x = 0` gives 0. An array with `x = n - 1` has only one allowed pair.

**Follow-up:** "What if the indices must be **at most** k apart?" Then old values must leave the set. That is the window of section 5.

### P2. Minimize Deviation in Array ([LeetCode 1675](https://leetcode.com/problems/minimize-deviation-in-array/), Hard)

**Problem:** The array holds positive integers. Any number of times, you may halve an element that is even, or double an element that is odd. The **deviation** is the largest element minus the smallest. Return the smallest deviation you can reach.

**Example:** `nums = [3, 5, 8]` gives `2`. Change 8 to 4, and the array `[3, 5, 4]` has deviation 2.

**Pattern:** Ordered set

**How to recognize it:** The answer is "largest minus smallest", so you care about both ends of the group. You may change elements "any number of times", but each element can reach only a short list of values. After the first step of the key idea, you change only the largest value, and then you need the new largest and the new smallest.

**Brute force:** Each element has up to about 30 possible values. Trying all combinations is exponential in n.

**Key idea:**

1. An odd number can be doubled once. After that it is even, and can only be halved back. So double every odd number at the start. Now every element is at its **highest** value, and the only move left is halving.
2. Repeatedly halve the largest value. Stop when the largest value is odd. Record the deviation at every state.

Why can this not miss the best answer? Take a best final array, with largest value `T` and smallest value `t`. Call each element's value there its **target**. At the start, no element is below its target. While our largest value is above `T`, that element is above its target. A target below it can only be reached by halving, so the value is even and we may halve it. It does not drop below its target. So we reach a state where every value is at most `T`, and still no value is below its target, so none is below `t`. That state is at least as good as the best one. Also, every state we record is reachable, so we never report less than the best.

**Dry run:** `[3, 5, 8]` starts as `{6, 8, 10}` after doubling 3 and 5.

| Set | Largest - smallest | Best | Largest is |
|---|---|---|---|
| `{6, 8, 10}` | 4 | 4 | even: 10 becomes 5 |
| `{5, 6, 8}` | 3 | 3 | even: 8 becomes 4 |
| `{4, 5, 6}` | 2 | 2 | even: 6 becomes 3 |
| `{3, 4, 5}` | 2 | 2 | odd: stop |

A `set` is enough, even though it drops copies. Two equal values have the same moves, and the largest value falls only when all its copies are halved.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minimumDeviation(vector<int>& nums) {
        set<int> values;
        for (int v : nums) values.insert(v % 2 == 1 ? v * 2 : v);  // at most 2e9 - 2
        int best = *values.rbegin() - *values.begin();
        while (*values.rbegin() % 2 == 0) {
            int largest = *values.rbegin();
            values.erase(largest);
            values.insert(largest / 2);
            best = min(best, *values.rbegin() - *values.begin());
        }
        return best;
    }
};

int run(vector<int> nums) { return Solution().minimumDeviation(nums); }

int main() {
    assert(run({3, 5, 8}) == 2);
    assert(run({4, 1, 5, 20, 3}) == 3);
    assert(run({7, 7}) == 0);                       // equal from the start
    assert(run({999999999, 1}) == 999999997);       // large odd values, no overflow
    cout << "All tests passed\n";
}
```

**Complexity:** let `M` be the largest value after doubling. Each element is halved at most log M times, and each step costs O(log n). So the time is O(n log M log n). Space is O(n).

**Edge cases:** all elements equal; all elements odd; values near 10^9, which still fit in `int` after doubling.

**Follow-up:** "Can you use a heap?" Yes. Here you only remove the largest value. The smallest can only fall, when the new half is smaller, so one variable tracks it. A max-heap plus that variable has the same time bound, and it is usually faster in practice.

### P3. Find Servers That Handled Most Number of Requests ([LeetCode 1606](https://leetcode.com/problems/find-servers-that-handled-most-number-of-requests/), Hard)

**Problem:** There are `k` servers, numbered 0 to `k - 1`. Request `i` arrives at `arrival[i]` (strictly increasing) and takes `load[i]` time. It goes to the first free server in the order `i % k`, `i % k + 1`, and so on, wrapping around. If none is free, it is dropped. Return the servers that handled the most requests.

**Example:** `k = 3`, `arrival = [1,2,3,4,5]`, `load = [5,2,3,3,3]` gives `[1]`. Server 1 handles two requests, the others one each.

**Pattern:** Ordered set

**How to recognize it:** "The next available server, wrapping around" means: first free id at or after a position. Servers also become free again by time.

**Brute force:** For each request, try servers one by one. That is O(n * k), where n is the number of requests: up to 10^10 steps.

**Key idea:** Use two containers.

- `freeIds`, a set: `lower_bound(i % k)` finds the server, and `begin()` handles the wrap.
- `busy`, a min-heap of `(finish time, server)`: only the earliest finish matters, so a heap is enough.

Before each request, move every server with `finish <= arrival[i]` back to `freeIds`.

**Dry run:** the example above.

| i | Time | Freed now | `freeIds` | Wants | Gets | Busy until |
|---|---|---|---|---|---|---|
| 0 | 1 | none | `{0,1,2}` | 0 | 0 | 6 |
| 1 | 2 | none | `{1,2}` | 1 | 1 | 4 |
| 2 | 3 | none | `{2}` | 2 | 2 | 6 |
| 3 | 4 | 1 | `{1}` | 0 | 1 | 7 |
| 4 | 5 | none | `{}` | 1 | dropped | |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> busiestServers(int k, vector<int>& arrival, vector<int>& load) {
        set<int> freeIds;
        for (int id = 0; id < k; id++) freeIds.insert(id);
        using Job = pair<long long, int>;  // (finish time, server)
        priority_queue<Job, vector<Job>, greater<Job>> busy;
        vector<int> handled(k, 0);

        for (int i = 0; i < (int)arrival.size(); i++) {
            while (!busy.empty() && busy.top().first <= arrival[i]) {
                freeIds.insert(busy.top().second);
                busy.pop();
            }
            if (freeIds.empty()) continue;  // the request is dropped
            auto it = freeIds.lower_bound(i % k);
            if (it == freeIds.end()) it = freeIds.begin();  // wrap around
            int server = *it;
            freeIds.erase(it);
            handled[server]++;
            busy.push({(long long)arrival[i] + load[i], server});
        }

        int most = *max_element(handled.begin(), handled.end());
        vector<int> result;
        for (int id = 0; id < k; id++)
            if (handled[id] == most) result.push_back(id);
        return result;
    }
};

vector<int> run(int k, vector<int> arrival, vector<int> load) {
    return Solution().busiestServers(k, arrival, load);
}

int main() {
    assert((run(3, {1, 2, 3, 4, 5}, {5, 2, 3, 3, 3}) == vector<int>{1}));
    assert((run(1, {1, 2, 3}, {5, 1, 1}) == vector<int>{0}));        // later requests dropped
    assert((run(3, {1, 2, 3}, {10, 12, 11}) == vector<int>{0, 1, 2}));
    // the last request wants server 1, finds only 0 free, and must wrap
    assert((run(3, {1, 2, 3, 4, 5}, {1, 100, 100, 1, 1}) == vector<int>{0}));
    cout << "All tests passed\n";
}
```

**Complexity:** O((k + n) log k) time: k inserts at the start, then each request does a constant number of set and heap operations, counted over the whole run. O(k) space.

**Edge cases:** a server that finishes exactly at the next arrival time is free; `k` larger than the number of requests.

**Follow-up:** "Choose the free server with the smallest weight instead." If the order does not depend on `i`, a second min-heap replaces the set.

### P4. Odd Even Jump ([LeetCode 975](https://leetcode.com/problems/odd-even-jump/), Hard)

**Problem:** From index `i` you jump forward only. Jumps 1, 3, 5, ... go to the **smallest** value that is `>= arr[i]`. Jumps 2, 4, 6, ... go to the **largest** value that is `<= arr[i]`. Among equal values, take the smallest index. Count the starting indices from which you can reach the last index.

**Example:** `arr = [2, 3, 1, 1, 4]` gives `3`. Indices 1, 3 and 4 work.

**Pattern:** Ordered set

**How to recognize it:** "Smallest value that is at least `arr[i]`, to the right of `i`" is a nearest-**value** search in a growing group. Scan from the right, so that the group holds exactly the later indices.

**Brute force:** Find each jump by scanning everything to the right. That alone is O(n^2).

**Key idea:**

1. Go from right to left. Keep a `map` from value to the smallest index with that value seen so far. A newer index is further left, so it overwrites the old one.
2. `lower_bound(arr[i])` gives the odd jump. The entry before `upper_bound(arr[i])` gives the even jump.
3. Let `odd` mean "from here, with an odd jump next, I can reach the end", and `even` the same for an even jump. After an odd jump comes an even one, so `odd[i] = even[target]`, and `even[i] = odd[target]`. With no target, the answer is false. The last index is true for both.

**Dry run:** `arr = [2, 3, 1, 1, 4]`. Map entries are `value:index`. The two target columns hold indices.

| i | Value | Map before | Odd target | Even target | `odd[i]` | `even[i]` |
|---|---|---|---|---|---|---|
| 4 | 4 | empty | | | true | true |
| 3 | 1 | `4:4` | 4 | none | true | false |
| 2 | 1 | `1:3, 4:4` | 3 | 3 | false | true |
| 1 | 3 | `1:2, 4:4` | 4 | 2 | true | false |
| 0 | 2 | `1:2, 3:1, 4:4` | 1 | 2 | false | false |

The first jump is odd, so count the true values of `odd`: indices 4, 3 and 1.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int oddEvenJumps(vector<int>& arr) {
        int n = arr.size();
        vector<char> odd(n, false), even(n, false);
        odd[n - 1] = even[n - 1] = true;
        map<int, int> nearest;  // value -> smallest index to the right
        nearest[arr[n - 1]] = n - 1;
        int good = 1;           // the last index
        for (int i = n - 2; i >= 0; i--) {
            auto up = nearest.lower_bound(arr[i]);
            if (up != nearest.end()) odd[i] = even[up->second];
            auto down = nearest.upper_bound(arr[i]);
            if (down != nearest.begin()) even[i] = odd[prev(down)->second];
            if (odd[i]) good++;
            nearest[arr[i]] = i;  // insert after the searches: no jump to itself
        }
        return good;
    }
};

int run(vector<int> arr) { return Solution().oddEvenJumps(arr); }

int main() {
    assert(run({2, 3, 1, 1, 4}) == 3);
    assert(run({10, 13, 12, 14, 15}) == 2);
    assert(run({7}) == 1);        // already at the end
    assert(run({5, 5, 5}) == 3);  // equal values: always the next index
    assert(run({1, 2, 3}) == 2);  // from 0: up to index 1, then no way down
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time, with a constant number of map operations for each index. O(n) space.

**Edge cases:** one element; many equal values; a value with no allowed jump in one direction.

**Follow-up:** "Do it without a map." Sort the indices by value, with smaller index first among equals. The odd target of `i` is the next index in that order that is larger than `i`, which a [monotonic stack](12-monotonic-stack.md) finds. For the even targets, sort by value from large to small, again with the smaller index first among equals.

## Common pitfalls

1. **Removing every copy.** Wrong: `window.erase(nums[left])` on a `multiset`. If the value appears three times, all three go. Fix: `window.erase(window.find(nums[left]))`, when you know the value is there.

2. **Reading past an end.** Wrong: `*s.lower_bound(x)` with no check, or `prev(s.lower_bound(x))` when that is `begin()`. Both are undefined behaviour, and so are `*s.begin()` and `*s.rbegin()` on an empty set. Fix: compare with `end()` or `begin()` first.

3. **The slow `lower_bound`.** Wrong: `std::lower_bound(s.begin(), s.end(), x)`. It cannot jump inside a set, so it moves one element at a time: O(n). Fix: `s.lower_bound(x)`.

4. **A comparator that loses items.** A comparator is the function that tells a set which of two items comes first. Wrong: a comparator for `(score, id)` that compares only the score. A set treats two items as the same when neither comes before the other, so the second player with that score is not inserted. Fix: break ties with the id.

5. **Changing what the order depends on.** Wrong: the comparator reads `score[id]`, and you change `score[id]` while `id` is inside the set. The tree is now in the wrong order. Fix: erase, change, insert again.

6. **Erasing inside a loop.** Wrong: `s.erase(it); ++it;`. The iterator is dead after the erase. Fix: `it = s.erase(it);`, and use `++it` only when you keep the element.

7. **A set where copies matter.** Wrong: a `set` for a sliding window. Two equal values become one, and removing one removes both. Fix: use a `multiset`, or a set of `(value, index)` pairs.

8. **Reading a map with `[]`.** `if (m[key] > 0)` **inserts** `key` with value 0 when it is missing. Then `m.size()` and `m.begin()` change. Fix: use `m.find(key)` to look without inserting.

## Practice list

- [ ] [Merge Similar Items](https://leetcode.com/problems/merge-similar-items/) (LeetCode 2363, Easy): a map from value to total weight is already sorted.
- [ ] [Continuous Subarrays](https://leetcode.com/problems/continuous-subarrays/) (LeetCode 2762, Medium): a variable window in a multiset, shrunk while max - min is too large.
- [ ] [Minimum Absolute Sum Difference](https://leetcode.com/problems/minimum-absolute-sum-difference/) (LeetCode 1818, Medium): for each position, find the value of `nums1` closest to `nums2[i]`.
- [ ] [Design a Number Container System](https://leetcode.com/problems/design-a-number-container-system/) (LeetCode 2349, Medium): map each number to a set of its indices.
- [ ] [The Number of the Smallest Unoccupied Chair](https://leetcode.com/problems/the-number-of-the-smallest-unoccupied-chair/) (LeetCode 1942, Medium): free chairs, plus a heap of leaving times.
- [ ] [Avoid Flood in The City](https://leetcode.com/problems/avoid-flood-in-the-city/) (LeetCode 1488, Medium): keep the dry days in a set, and take the first one after the lake last filled.
- [ ] [Exam Room](https://leetcode.com/problems/exam-room/) (LeetCode 855, Medium): keep taken seats in a set and compare the gaps between neighbours.
- [ ] [Closest Room](https://leetcode.com/problems/closest-room/) (LeetCode 1847, Hard): handle queries from the largest size down, then search room ids near the preferred one.
- [ ] [Count Integers in Intervals](https://leetcode.com/problems/count-integers-in-intervals/) (LeetCode 2276, Hard): the interval map of section 8, with closed integer ranges.
- [ ] [Minimum Reverse Operations](https://leetcode.com/problems/minimum-reverse-operations/) (LeetCode 2612, Hard): breadth-first search, with unvisited positions in sets.
- [ ] [Divide an Array Into Subarrays With Minimum Cost II](https://leetcode.com/problems/divide-an-array-into-subarrays-with-minimum-cost-ii/) (LeetCode 3013, Hard): two multisets keep the sum of the smallest values in a window.

## Interview questions

<details>
<summary><strong>Q1. When do you use a set, and when a heap?</strong></summary>

I use a heap when I only add items and take the best one, because it is lighter. I use a set when I must remove any item, read both the smallest and the largest, or find the neighbour of a given value. A heap can handle removal with lazy deletion, but it cannot search for a neighbour quickly.

</details>

<details>
<summary><strong>Q2. How do you find the value closest to x in a set?</strong></summary>

I call `lower_bound(x)`, which gives the first value that is at least x. Then I also look at the value just before it, which is the largest value below x. The closest value is one of these two. I check for `end()` and `begin()` first, and the whole search is O(log n).

</details>

<details>
<summary><strong>Q3. Can a set give you the k-th smallest value quickly?</strong></summary>

No. It does not store how many nodes each subtree has, so I would have to step k times from `begin()`. If k is fixed, I keep two multisets with the k smallest in the first one. If k changes, I use a Fenwick tree over the values, or an order statistics tree. A follow-up is how to do the median, which is the same two-sided split.

</details>

<details>
<summary><strong>Q4. Adding one interval may erase many. Why is it still fast?</strong></summary>

Each erased interval was inserted earlier, and it can be erased only once. One add inserts one interval, so over m adds there are at most m erases in total. The average cost of an add is therefore O(log m). One single call can still take O(m), when it swallows every interval.

</details>

<details>
<summary><strong>Q5. In Odd Even Jump, why is one index per value enough?</strong></summary>

Among equal values, a jump always goes to the smallest index. I scan from right to left, so the index I am adding is smaller than every index already stored. Every later step of the scan is further left, so it can reach both indices, and it always prefers the new one. So I can overwrite the old index.

</details>
