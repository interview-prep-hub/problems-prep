# Merge Intervals

> **Level:** Intermediate · **Priority:** T1 · **Time:** 240 min · **Read first:** [Sorting with a custom order](../04-sorting-searching/05-custom-sorting.md), [C++ and the STL](../00-start-here/04-cpp-stl-for-problem-solving.md) · **Next:** [Cyclic sort](10-cyclic-sort.md)

An **interval** is a range with a start and an end, such as a meeting from 2 to 5. This chapter teaches how to join, cut, cross, choose and count intervals. Almost every solution begins by putting them in the right order.

## Quick revision

- An interval `[start, end]` is **closed** if both ends belong to it. It is **half-open**, written `[start, end)`, if the end does not belong to it.
- Closed intervals A and B overlap exactly when `A.start <= B.end && B.start <= A.end`.
- For non-empty half-open intervals, use `<` in both places. Then `[1, 3)` and `[3, 5)` only touch.
- The common part of A and B starts at the **larger start** and ends at the **smaller end**.
- **Join into blocks:** sort by start. Each interval joins the last block or opens a new one.
- When you join, the new end is `max(oldEnd, end)`, because the new interval may sit inside the block.
- **Keep the most intervals with no overlap:** sort by **end**, and take each one that fits.
- Fewest removals = `n - mostKept`.
- **Fewest points that touch every closed interval:** sort by end, and put a point at the end of each interval that has none.
- **Covered intervals:** sort by start up, then end down. An interval is covered if its end is not past the largest end so far.
- **Two sorted disjoint lists** (no overlaps inside a list): one index in each, then move the one whose interval ends first.
- **Fewest rooms:** sort by start, and keep a min-heap of end times.
- **Intervals that arrive one at a time:** keep disjoint blocks in a `std::map`, and look only at the neighbours.
- **Queries about points:** if you know all queries first, sort them and answer from left to right with a heap.

## How to recognize it

Ask these four questions.

1. Is each item a range with a start and an end? Or can you turn it into one, for example the first and last position of each letter?
2. Is the question about how ranges meet: join them, cut them, find common parts, find gaps, or choose some of them?
3. If you sort by one end, can you decide each range from a small memory, such as one end value or one heap?
4. Do you know all ranges in advance? If not, replace sorting with an ordered map (`std::map`, which keeps its keys sorted).

If the first three answers are yes, use an interval technique. Then the goal picks the sort order.

| The goal | Sort by | What you remember | See |
|---|---|---|---|
| Is there any conflict? | start | the previous end | P1 |
| Join overlapping ranges | start | the last block | P2, P3 |
| Common parts of two lists | each list by start | one index for each list | P4 |
| Drop ranges inside other ranges | start up, end down | the largest end so far | P5 |
| Keep the most, remove the fewest | end | the end of the last kept one | P6 |
| Fewest points that hit all ranges | end | the last point | P7 |
| Accept or reject new bookings | ordered map | the two neighbours | P8 |
| Gaps that nobody covers | start | the largest end so far | P9 |
| Numbers arriving one at a time | ordered map | disjoint blocks | P10 |
| Best range around each query point | ranges and queries | a heap of started ranges | P11 |
| Fewest rooms | start | a min-heap of ends | [Section 6](#6-the-heap-of-end-times) |
| Which room takes each meeting | start | two heaps | P12 |

### Signal words

**Greedy** means: take the choice that looks best now, and never undo it.

| Words in the problem | What they tell you |
|---|---|
| "merge all overlapping intervals" | Sort by start and build blocks |
| "total time covered", "days with at least one event" | Build blocks, then add their lengths |
| "insert a new interval" into a sorted, disjoint list | Three phases: before, overlapping, after |
| "intersection of two lists", "both are free" | Two indexes, one for each list |
| "remove the minimum number so that none overlap" | Greedy by end |
| "maximum number of events / meetings you can attend" in full | Greedy by end |
| "minimum arrows / points / checks to hit every range" | Greedy by end, one point for each group |
| "minimum number of rooms / groups" | Heap of end times, or a sweep line |
| "lowest numbered free room", "delayed until a room is free" | One heap of free rooms and one heap of busy rooms |
| "book", "add", then answer at once | Ordered map of disjoint ranges |

### Not this pattern if

| You see | Use instead | Why |
|---|---|---|
| "How many are active at each moment", with weights such as passengers | [Difference array or sweep line](07-difference-array-and-sweep-line.md) | Merging joins ranges and loses the count. |
| Each interval has a **profit**, and you maximize the total | [Dynamic programming](../09-dynamic-programming/02-one-dimensional-dp.md) with binary search | Ending first is not enough. One long, rich interval can beat many short ones. |
| Cover a whole target range with the **fewest** intervals | [Greedy reach extension](../06-recursion-backtracking-greedy/06-greedy-foundations.md) | You pick the interval that reaches furthest, not the one that ends first. |
| One event per day, any day inside its range | [Greedy with a heap](../06-recursion-backtracking-greedy/07-greedy-classics.md) | An event uses one day, not its whole range. |
| Merging neighbouring items has a **cost** that depends on the order | [Interval DP](../09-dynamic-programming/09-interval-dp.md) | "Interval" there means a piece of an array that you split in many ways. |
| Many range updates and range queries, mixed | [Segment tree with lazy propagation](../12-advanced-data-structures/02-segment-tree-lazy-propagation.md) | The values change between queries, so one sorted pass cannot work. |

## 1. The idea in plain English

You look at the bookings of one meeting room and want to know when it is busy. You do not care who booked it. If two bookings overlap, they form one busy block.

```text
bookings:  [8, 10]  [1, 5]  [4, 7]
```

In this order you must compare everything with everything. Now sort by start time.

```text
time   1  2  3  4  5  6  7  8  9  10
       [===========]
                [========]
                            [=====]
busy   [=================]  [=====]
```

- `[1, 5]` opens the first block.
- `[4, 7]` starts at 4, and the block ends at 5. They overlap, so the block grows to `[1, 7]`.
- `[8, 10]` starts after 7. It opens a new block.

After sorting, every later interval starts at the same place or further right. So only the **last** block can still grow. That is the whole trick: sorting turns "compare with everything" into "compare with one thing".

Intervals are **disjoint** if no two of them overlap. A **block** is one interval of the merged result.

## 2. The overlap test: six cases

Keep A still and slide B from left to right. There are six positions.

```text
                              0  1  2  3  4  5  6  7  8  9  10 11 12 13
A = [4, 9]                                [==============]

1. B before A                 [=====]                                     no overlap
2. B crosses the start of A         [===========]                         overlap [4, 6]
3. B inside A                                [========]                   overlap [5, 8]
4. B contains A                     [==========================]          overlap [4, 9]
5. B crosses the end of A                          [===========]          overlap [7, 9]
6. B after A                                                   [=====]    no overlap
```

Do not write four tests for the four overlaps. Test the opposite. Two intervals **miss** each other exactly when one ends before the other starts (cases 1 and 6).

- If one ends before the other starts, no point can be in both.
- If neither ends before the other starts, then both starts are at or before both ends. So the larger start is a point inside both.

Turn "neither ends before the other starts" into code. When they overlap, the common part runs from the larger start to the smaller end.

```cpp compile
bool overlapClosed(pair<int, int> a, pair<int, int> b) {    // [start, end], start <= end
    return a.first <= b.second && b.first <= a.second;
}

bool overlapHalfOpen(pair<int, int> a, pair<int, int> b) {  // [start, end), start < end
    return a.first < b.second && b.first < a.second;
}
```

**Touching** means that one interval ends exactly where the other starts, such as 1 to 4 and 4 to 9. Closed intervals that touch share a point, so they overlap. Half-open ones do not, because `[1, 4)` stops just before 4. The half-open test needs `start < end`, since an empty interval overlaps nothing.

Before you write any code, ask the interviewer: **"Do two intervals that only touch count as overlapping?"** The answer decides every `<` and `<=`.

## 3. Sort by start or sort by end?

```text
time   1  2  3  4  5  6  7  8  9  10
A      [==========================]
B         [==]
C                  [==]

by start:  A, B, C        by end:  B, C, A
```

**Sort by start** when you build blocks or look for gaps. You need to know that nothing later can begin further left. In the picture, A comes first and sets the block `[1, 10]`. B and C fall inside it.

**Sort by end** when you choose which intervals to keep. The interval that ends first leaves the most room. By end, you keep B and then C: two intervals. By start, you would keep A and nothing else.

## 4. The two templates

**Template 1: merge (sort by start).** The full program is in P2.

```cpp snippet
// intervals are sorted by start, blocks is empty
for (const vector<int>& current : intervals) {
    if (blocks.empty() || blocks.back()[1] < current[0]) {
        blocks.push_back(current);                             // a real gap: new block
    } else {
        blocks.back()[1] = max(blocks.back()[1], current[1]);  // grow the last block
    }
}
```

Why is it enough to look at the last block? An earlier block ends before the next block starts. The current interval starts at or after that next start, because of the sort. So it cannot reach any earlier block.

**Template 2: greedy interval scheduling (sort by end).** Interval scheduling means: choose as many intervals as possible with no two overlapping. The full program is in P6.

```cpp snippet
// intervals are sorted by end, kept = 0, lastEnd = INT_MIN
for (const vector<int>& current : intervals) {
    if (current[0] >= lastEnd) {  // if touching is overlap: use >, and lastEnd as in P7
        kept++;
        lastEnd = current[1];
    }
}
```

This is the classic **activity selection** problem: one room, many requests, accept as many as you can. [Classic greedy algorithms](../06-recursion-backtracking-greedy/07-greedy-classics.md) solves it in full, with a proof and with counter-examples to other sort orders. The proof in short: in any best answer, replace its first interval with the one that ends first overall. It ends no later, so it overlaps none of the others.

## 5. Merge, insert, remove, intersect

These four operations treat intervals as **sets of points**.

| Operation | Meaning | Input | Cost | Code |
|---|---|---|---|---|
| Merge | union of many intervals | any list | O(n log n) | P2 |
| Insert | add one interval and keep the list clean | sorted, disjoint | O(n) | P3 |
| Intersect | points that are in both lists | two sorted, disjoint lists | O(m + n) | P4 |
| Remove | cut one range out of the list | sorted, disjoint | O(n) | below |

To **remove** a range, look at each interval. If it misses the range, keep it. If not, keep only the part left of the range and the part right of it. Either part may be empty.

```text
list           [1, 4)   [6, 9)   [11, 15)       remove [3, 12)

[1, 4)    left part [1, 3), no right part       result: [1, 3)
[6, 9)    fully inside the range                result: [1, 3)
[11, 15)  no left part, right part [12, 15)     result: [1, 3) [12, 15)
```

One interval can even become two.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// list: sorted, disjoint, half-open intervals. Removes every point of [from, to).
vector<pair<int, int>> removeRange(const vector<pair<int, int>>& list, int from, int to) {
    if (from >= to) return list;  // nothing to remove
    vector<pair<int, int>> result;
    for (auto [start, end] : list) {
        if (end <= from || start >= to) {
            result.push_back({start, end});  // no common point
            continue;
        }
        if (start < from) result.push_back({start, from});  // left part survives
        if (end > to) result.push_back({to, end});          // right part survives
    }
    return result;
}

int main() {
    using List = vector<pair<int, int>>;
    assert((removeRange({{1, 4}, {6, 9}, {11, 15}}, 3, 12) == List{{1, 3}, {12, 15}}));
    assert((removeRange({{1, 8}}, 3, 5) == List{{1, 3}, {5, 8}}));  // one becomes two
    assert((removeRange({{1, 3}}, 3, 5) == List{{1, 3}}));          // touching: unchanged
    assert(removeRange({{3, 5}}, 3, 5).empty());                    // exact match
    assert((removeRange({{1, 8}}, 4, 4) == List{{1, 8}}));          // empty range
    cout << "All tests passed\n";
}
```

For closed integer intervals and a range `[from, to]`, the pieces are `[start, from - 1]` and `[to + 1, end]`, if not empty.

## 6. The heap of end times

**Question:** each meeting needs a room from `start` up to, but not including, `end`. How many rooms do you need?

Take meetings in order of start. For each one, ask: is any room free? The best room to check is the one that becomes free **earliest**. A **min-heap** (a priority queue that keeps the smallest value on top) gives you that end time.

Dry run on `[0, 30] [5, 10] [15, 20]`:

| Meeting | Smallest end in the heap | Free? | Action | Heap after |
|---|---|---|---|---|
| [0, 30] | none | no | open a room | {30} |
| [5, 10] | 30 | no, 30 > 5 | open a room | {10, 30} |
| [15, 20] | 10 | yes, 10 <= 15 | reuse it: pop 10, push 20 | {20, 30} |

The heap holds one end time for each room. Its size at the end is the answer, **2**.

Why can no solution use fewer? You open room number k only when all k - 1 rooms end after the current start. Their last meetings started at or before this moment. So k meetings are running at the same time, and they need k rooms.

```cpp compile
// Half-open meetings {start, end} with start < end.
int minRooms(vector<pair<int, int>> meetings) {
    sort(meetings.begin(), meetings.end());
    priority_queue<int, vector<int>, greater<int>> ends;  // one end time for each room
    for (auto [start, end] : meetings) {
        if (!ends.empty() && ends.top() <= start) ends.pop();  // reuse that room
        ends.push(end);
    }
    return (int)ends.size();
}
```

This costs O(n log n) time and O(n) space. [Difference arrays and sweep line](07-difference-array-and-sweep-line.md) solves this question, Meeting Rooms II (LeetCode 253), in another way. Use the heap when you also need to know **which** room each meeting gets: store `{end, room}` pairs.

## 7. Solved problems

### P1. Meeting Rooms ([LeetCode 252](https://leetcode.com/problems/meeting-rooms/), Easy, Premium)

**Problem:** Given meetings `[start, end]` with `start < end`, decide whether one person can attend all of them. A meeting may start exactly when another ends.

**Example:** `[[0,30],[5,10],[15,20]]` gives `false`, because `[5,10]` happens during `[0,30]`. `[[7,10],[2,4]]` gives `true`.

**Pattern:** Merge intervals

**How to recognize it:** "Can attend all" asks whether **any** two intervals overlap. You need no count and no merged list.

**Brute force:** Check every pair. O(n^2) time.

**Key idea:** After sorting by start, compare only neighbours. If a neighbour pair overlaps, the answer is false. If none does, each meeting ends at or before the next start. Then ends only grow along the list, so no meeting reaches any later one.

**Dry run:**

| Input | Sorted | Neighbours checked | Result |
|---|---|---|---|
| `[[0,30],[5,10],[15,20]]` | `[0,30] [5,10] [15,20]` | 5 < 30, overlap | false |
| `[[7,10],[2,4]]` | `[2,4] [7,10]` | 7 < 4 is false | true |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool canAttendMeetings(vector<vector<int>>& intervals) {
        sort(intervals.begin(), intervals.end());
        for (int i = 1; i < (int)intervals.size(); i++) {
            if (intervals[i][0] < intervals[i - 1][1]) return false;  // starts too early
        }
        return true;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> a{{0, 30}, {5, 10}, {15, 20}}, b{{7, 10}, {2, 4}};
    vector<vector<int>> empty, touching{{5, 9}, {1, 5}};
    assert(!solution.canAttendMeetings(a));
    assert(solution.canAttendMeetings(b));
    assert(solution.canAttendMeetings(empty));
    assert(solution.canAttendMeetings(touching));  // they only touch
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for the sort, then one pass. O(log n) extra space for the call stack of the sort.

### P2. Merge Intervals ([LeetCode 56](https://leetcode.com/problems/merge-intervals/), Medium)

**Problem:** Merge all overlapping closed intervals, and return the disjoint intervals that cover the same points. There is at least one interval.

**Example:** `[[8,10],[1,5],[2,3],[4,7]]` gives `[[1,7],[8,10]]`.

**Pattern:** Merge intervals

**How to recognize it:** The words "merge" and "overlapping". The output is new, bigger ranges, not a choice among the old ones.

**Brute force:** Find any overlapping pair, join it, and start again. One search is O(n^2) and there can be n - 1 joins, so O(n^3).

**Key idea:** Sort by start. Then each interval either joins the last block or opens a new one (Template 1).

**Dry run:** sorted: `[1,5] [2,3] [4,7] [8,10]`.

| Interval | Last block end | start <= end? | Blocks after |
|---|---|---|---|
| [1,5] | none | - | [1,5] |
| [2,3] | 5 | yes, end stays max(5, 3) = 5 | [1,5] |
| [4,7] | 5 | yes, end becomes 7 | [1,7] |
| [8,10] | 7 | no | [1,7] [8,10] |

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

int main() {
    Solution solution;
    using List = vector<vector<int>>;
    List a{{8, 10}, {1, 5}, {2, 3}, {4, 7}};
    assert((solution.merge(a) == List{{1, 7}, {8, 10}}));
    List one{{4, 4}};
    assert((solution.merge(one) == List{{4, 4}}));
    List touching{{4, 5}, {1, 4}};
    assert((solution.merge(touching) == List{{1, 5}}));
    List nested{{1, 9}, {2, 3}, {5, 6}};
    assert((solution.merge(nested) == List{{1, 9}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for the sort. O(n) space for the output.

**Follow-up:** "Whole days: `[1,2]` and `[3,4]` should become `[1,4]`." Join when `start <= blockEnd + 1`. Use `long long` if the end can be the largest `int`.

### P3. Insert Interval ([LeetCode 57](https://leetcode.com/problems/insert-interval/), Medium)

**Problem:** A list of closed intervals is sorted by start and disjoint. Insert one new interval, merging where needed.

**Example:** list `[[1,2],[3,5],[6,7],[9,12]]` and new `[4,6]` give `[[1,2],[3,7],[9,12]]`.

**Pattern:** Merge intervals

**How to recognize it:** The list is **already** sorted and disjoint, and only one interval changes. That is a hint to avoid sorting again.

**Brute force:** Append the new interval and run P2. O(n log n), which wastes the given order.

**Key idea:** The list has three parts: intervals that end before the new one starts, intervals that overlap it, and intervals that start after it ends. Copy the first part, swallow the second into the new interval, then copy the rest.

**Dry run:** new = `[4,6]`.

| Interval | Part | New interval after | Output so far |
|---|---|---|---|
| [1,2] | before: 2 < 4 | [4,6] | [1,2] |
| [3,5] | overlaps: 3 <= 6 | [3,6] | [1,2] |
| [6,7] | overlaps: 6 <= 6 | [3,7] | [1,2] |
| [9,12] | after: 9 > 7 | [3,7] | [1,2] [3,7] [9,12] |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<vector<int>> insert(vector<vector<int>>& intervals, vector<int>& newInterval) {
        vector<vector<int>> result;
        int i = 0, n = intervals.size();
        int start = newInterval[0], end = newInterval[1];
        while (i < n && intervals[i][1] < start) result.push_back(intervals[i++]);
        while (i < n && intervals[i][0] <= end) {  // overlaps the growing interval
            start = min(start, intervals[i][0]);
            end = max(end, intervals[i][1]);
            i++;
        }
        result.push_back({start, end});
        while (i < n) result.push_back(intervals[i++]);
        return result;
    }
};

int main() {
    Solution solution;
    using List = vector<vector<int>>;
    auto run = [&](List list, vector<int> added) { return solution.insert(list, added); };
    assert((run({{1, 2}, {3, 5}, {6, 7}, {9, 12}}, {4, 6}) == List{{1, 2}, {3, 7}, {9, 12}}));
    assert((run({}, {4, 6}) == List{{4, 6}}));
    assert((run({{5, 6}}, {1, 2}) == List{{1, 2}, {5, 6}}));  // goes in front
    assert((run({{1, 2}, {5, 6}}, {2, 5}) == List{{1, 6}}));  // touches both sides
    assert((run({{1, 10}}, {3, 4}) == List{{1, 10}}));        // swallowed
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because `i` visits each interval once. O(n) space for the output.

### P4. Interval List Intersections ([LeetCode 986](https://leetcode.com/problems/interval-list-intersections/), Medium)

**Problem:** Two lists of closed intervals are each sorted and disjoint. Return all the parts that belong to both lists.

**Example:** `A = [[0,4],[6,9]]` and `B = [[2,7],[8,8],[9,12]]` give `[[2,4],[6,7],[8,8],[9,9]]`.

**Pattern:** Merge intervals, Monotonic pointers

**How to recognize it:** **Two** lists, both sorted, and you want what they share.

**Brute force:** Intersect every pair. O(m * n) time.

**Key idea:** Look at one interval from each list. Record their common part, if any. Then drop the one that **ends first**. Everything later in the other list starts after the other current interval ends, so it cannot reach the dropped one.

**Dry run:**

| A | B | From max start to min end | Output | Move |
|---|---|---|---|---|
| [0,4] | [2,7] | 2 to 4 | [2,4] | A ends first |
| [6,9] | [2,7] | 6 to 7 | [6,7] | B ends first |
| [6,9] | [8,8] | 8 to 8 | [8,8] | B ends first |
| [6,9] | [9,12] | 9 to 9 | [9,9] | A ends first, A is finished |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<vector<int>> intervalIntersection(vector<vector<int>>& firstList,
                                             vector<vector<int>>& secondList) {
        vector<vector<int>> result;
        int i = 0, j = 0;
        while (i < (int)firstList.size() && j < (int)secondList.size()) {
            int from = max(firstList[i][0], secondList[j][0]);
            int to = min(firstList[i][1], secondList[j][1]);
            if (from <= to) result.push_back({from, to});  // one point counts
            if (firstList[i][1] < secondList[j][1]) i++;   // it cannot meet anything else
            else j++;
        }
        return result;
    }
};

int main() {
    Solution solution;
    using List = vector<vector<int>>;
    auto run = [&](List a, List b) { return solution.intervalIntersection(a, b); };
    assert((run({{0, 4}, {6, 9}}, {{2, 7}, {8, 8}, {9, 12}}) ==
            List{{2, 4}, {6, 7}, {8, 8}, {9, 9}}));
    assert(run({{1, 3}}, {}).empty());
    assert(run({{1, 2}}, {{3, 4}}).empty());
    assert((run({{0, 10}}, {{1, 2}, {4, 5}, {9, 12}}) == List{{1, 2}, {4, 5}, {9, 10}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(m + n) time, because every step moves one index forward. O(1) extra space, plus O(m + n) for the output.

### P5. Remove Covered Intervals ([LeetCode 1288](https://leetcode.com/problems/remove-covered-intervals/), Medium)

**Problem:** Interval `[a, b)` is **covered** by `[c, d)` if `c <= a` and `b <= d`. All intervals are different and non-empty. Remove the covered ones and count the rest.

**Example:** `[[1,4],[1,6],[2,5],[5,8]]` gives `2`. `[1,6]` covers `[1,4]` and `[2,5]`.

**Pattern:** Merge intervals, Sorting with custom order

**How to recognize it:** "Covered" or "contained inside another". It is a question about two ends at once, so sort by one and track the other.

**Brute force:** Test each interval against all others. O(n^2) time.

**Key idea:** Sort by start up, and for equal starts by end **down**. Now every interval that could cover the current one comes before it, and all earlier ones start early enough. So the current one is covered exactly when the **largest earlier end** reaches its end.

**Dry run:** sorted: `[1,6] [1,4] [2,5] [5,8]`.

| Interval | Largest end before | Covered? | Kept |
|---|---|---|---|
| [1,6] | none | no | 1 |
| [1,4] | 6 | yes, 4 <= 6 | 1 |
| [2,5] | 6 | yes, 5 <= 6 | 1 |
| [5,8] | 6 | no, 8 > 6 | 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int removeCoveredIntervals(vector<vector<int>>& intervals) {
        sort(intervals.begin(), intervals.end(), [](const vector<int>& a, const vector<int>& b) {
            if (a[0] != b[0]) return a[0] < b[0];
            return a[1] > b[1];  // the longer one first, so that it can cover the shorter
        });
        int kept = 0, maxEnd = -1;  // all ends are positive
        for (const vector<int>& current : intervals) {
            if (current[1] > maxEnd) {
                kept++;
                maxEnd = current[1];
            }
        }
        return kept;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<vector<int>> list) { return solution.removeCoveredIntervals(list); };
    assert(run({{1, 4}, {1, 6}, {2, 5}, {5, 8}}) == 2);
    assert(run({{1, 2}, {1, 4}}) == 1);          // same start
    assert(run({{1, 5}, {3, 5}}) == 1);          // same end
    assert(run({{1, 10}, {2, 3}, {4, 5}}) == 1); // [4,5] is not covered by its neighbour
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for the sort. O(log n) extra space for the sort.

### P6. Non-overlapping Intervals ([LeetCode 435](https://leetcode.com/problems/non-overlapping-intervals/), Medium)

**Problem:** Return the fewest intervals you must remove so that the rest do not overlap. Each has `start < end`. Touching is allowed.

**Example:** `[[1,6],[2,3],[3,5],[4,7],[7,9]]` gives `2`. You can keep `[2,3]`, `[3,5]` and `[7,9]`.

**Pattern:** Interval scheduling

**How to recognize it:** "Remove the minimum number" is the same as "keep the maximum number". All intervals count the same, so it is activity selection.

**Brute force:** Check all 2^n subsets. A DP over intervals sorted by start, like the longest increasing subsequence, takes O(n^2). With n up to 100,000 both are too slow.

**Key idea:** Keep the interval that ends first, skip everything that overlaps it, and repeat (Template 2). The answer is `n - kept`.

**Dry run:** sorted by end: `[2,3] [3,5] [1,6] [4,7] [7,9]`.

| Interval | Last kept end | Fits? | Kept |
|---|---|---|---|
| [2,3] | none | yes | 1 |
| [3,5] | 3 | yes, 3 >= 3 | 2 |
| [1,6] | 5 | no | 2 |
| [4,7] | 5 | no | 2 |
| [7,9] | 5 | yes | 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int eraseOverlapIntervals(vector<vector<int>>& intervals) {
        sort(intervals.begin(), intervals.end(),
             [](const vector<int>& a, const vector<int>& b) { return a[1] < b[1]; });
        int kept = 0, lastEnd = INT_MIN;
        for (const vector<int>& current : intervals) {
            if (current[0] >= lastEnd) {
                kept++;
                lastEnd = current[1];
            }
        }
        return (int)intervals.size() - kept;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<vector<int>> list) { return solution.eraseOverlapIntervals(list); };
    assert(run({{1, 6}, {2, 3}, {3, 5}, {4, 7}, {7, 9}}) == 2);
    assert(run({{1, 2}, {2, 3}}) == 0);          // touching is fine
    assert(run({{1, 2}, {1, 2}, {1, 2}}) == 2);  // identical intervals
    assert(run({{1, 10}, {2, 3}, {4, 5}}) == 1); // the long one must go
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for the sort. O(log n) extra space for the sort.

**Follow-up:** "Each interval has a value, and you want the largest total." The greedy fails. Use DP with binary search, as in [1D dynamic programming](../09-dynamic-programming/02-one-dimensional-dp.md).

### P7. Minimum Number of Arrows to Burst Balloons ([LeetCode 452](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/), Medium)

**Problem:** Each balloon covers a closed range `[start, end]` on the x axis. An arrow shot at position x bursts every balloon whose range contains x. Return the fewest arrows that burst all balloons.

**Example:** `[[7,10],[1,5],[4,8],[9,12],[2,3]]` gives `3`, for example arrows at 3, 8 and 12.

**Pattern:** Interval scheduling

**How to recognize it:** You choose **points** so that every interval contains at least one. "Minimum arrows" or "minimum checks" is the usual wording.

**Brute force:** Some best answer uses only end points, so try every subset of the n ends. There are 2^n subsets, which is far too many.

**Key idea:** Sort by end. The balloon that ends first needs an arrow, and its **end** is the best place. No waiting balloon ends earlier, so any balloon that a position further left would hit also contains this end. Skip every balloon that the arrow hits.

Why is the count smallest? Each balloon that forced a new arrow starts after the previous arrow. So k such balloons are pairwise disjoint and need k arrows. The greedy uses exactly k, and every skipped balloon is hit.

On the example, sorted by end: `[2,3]` shoots at 3 and `[1,5]` is hit. `[4,8]` shoots at 8 and `[7,10]` is hit. `[9,12]` shoots at 12.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int findMinArrowShots(vector<vector<int>>& points) {
        // subtracting two ends could overflow int
        sort(points.begin(), points.end(),
             [](const vector<int>& a, const vector<int>& b) { return a[1] < b[1]; });
        int arrows = 0;
        long long lastArrow = LLONG_MIN;  // below every possible int
        for (const vector<int>& balloon : points) {
            if (balloon[0] > lastArrow) {  // closed ranges: equal means hit
                arrows++;
                lastArrow = balloon[1];
            }
        }
        return arrows;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<vector<int>> list) { return solution.findMinArrowShots(list); };
    assert(run({{7, 10}, {1, 5}, {4, 8}, {9, 12}, {2, 3}}) == 3);
    assert(run({{1, 2}}) == 1);
    assert(run({{1, 2}, {2, 3}}) == 1);  // one arrow at 2
    assert(run({{INT_MIN, INT_MIN + 1}, {INT_MAX - 1, INT_MAX}}) == 2);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for the sort. O(log n) extra space for the sort.

### P8. My Calendar I ([LeetCode 729](https://leetcode.com/problems/my-calendar-i/), Medium)

**Problem:** Build a calendar. `book(startTime, endTime)` adds the half-open event and returns `true` if it overlaps no stored event. If not, it returns `false` and stores nothing.

**Example:** `book(10,20)` is `true`, `book(15,25)` is `false`, `book(20,30)` is `true`.

**Pattern:** Ordered set, Design: data structure

**How to recognize it:** Intervals arrive **one at a time**, and each needs an answer immediately. You cannot sort in advance, so you need a structure that stays sorted.

**Brute force:** Compare with every stored event. O(n) for each call, O(n^2) in total. It passes for 1,000 calls. Mention it, then improve.

**Key idea:** Stored events never overlap, so sorting them by start also sorts them by end. So check two: the first event that starts **at or after** the new start (earliest start on that side), and the one just **before** it (latest end on that side). A `std::map` finds both in O(log n).

**Dry run:**

| Call | Neighbour before | Neighbour at or after | Result | Map `start:end` |
|---|---|---|---|---|
| book(10,20) | none | none | true | {10:20} |
| book(15,25) | 10:20, ends 20 > 15 | none | false | {10:20} |
| book(20,30) | 10:20, ends 20 <= 20 | none | true | {10:20, 20:30} |
| book(5,10) | none | 10:20, starts 10 >= 10 | true | {5:10, 10:20, 20:30} |
| book(8,12) | 5:10, ends 10 > 8 | 10:20 | false | unchanged |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class MyCalendar {
    map<int, int> events;  // start -> end, no two overlap
public:
    MyCalendar() {}

    bool book(int startTime, int endTime) {
        auto after = events.lower_bound(startTime);  // first start >= startTime
        if (after != events.end() && after->first < endTime) return false;
        if (after != events.begin() && prev(after)->second > startTime) return false;
        events[startTime] = endTime;
        return true;
    }
};

int main() {
    MyCalendar calendar;
    assert(calendar.book(10, 20));
    assert(!calendar.book(15, 25));
    assert(calendar.book(20, 30));
    assert(calendar.book(5, 10));   // touches on the right
    assert(!calendar.book(8, 12));
    assert(!calendar.book(0, 100)); // contains stored events
    cout << "All tests passed\n";
}
```

**Complexity:** O(log n) time for each call, with n stored events. O(n) space.

**Follow-up:** "Allow double bookings but not triple ones." That is My Calendar II, a counting question, solved in [Difference arrays and sweep line](07-difference-array-and-sweep-line.md).

### P9. Employee Free Time ([LeetCode 759](https://leetcode.com/problems/employee-free-time/), Hard, Premium)

**Problem:** Each employee has a sorted list of disjoint working intervals. Return, in order, the finite intervals of positive length when **nobody** works.

**Example:** `[[[1,3],[8,9]], [[2,4]], [[6,7]]]` gives `[[4,6],[7,8]]`.

**Pattern:** Merge intervals

**How to recognize it:** "Common free time" is the gap in the union of all busy times. Who works does not matter, so put all intervals in one pile.

**Brute force:** Test each unit of time against all intervals. The time values reach 10^8, so this is far too slow.

**Key idea:** Sort all intervals by start and remember how far the busy time reaches. If the next one starts **after** that point, you found a gap.

**Dry run:** sorted: `[1,3] [2,4] [6,7] [8,9]`.

| Interval | Busy until, before | Gap found | Busy until, after |
|---|---|---|---|
| [1,3] | 1 (first start) | none | 3 |
| [2,4] | 3 | none | 4 |
| [6,7] | 4 | [4,6] | 7 |
| [8,9] | 7 | [7,8] | 9 |

LeetCode defines the `Interval` class for you.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Interval {
public:
    int start, end;
    Interval(int s, int e) : start(s), end(e) {}
};

class Solution {
public:
    vector<Interval> employeeFreeTime(vector<vector<Interval>> schedule) {
        vector<Interval> all;
        for (const auto& person : schedule) all.insert(all.end(), person.begin(), person.end());
        sort(all.begin(), all.end(),
             [](const Interval& a, const Interval& b) { return a.start < b.start; });
        vector<Interval> gaps;
        int busyUntil = all[0].start;  // there is at least one interval
        for (const Interval& work : all) {
            if (work.start > busyUntil) gaps.push_back(Interval(busyUntil, work.start));
            busyUntil = max(busyUntil, work.end);
        }
        return gaps;
    }
};

vector<pair<int, int>> run(const vector<vector<Interval>>& schedule) {
    vector<pair<int, int>> result;
    for (const Interval& gap : Solution().employeeFreeTime(schedule))
        result.push_back({gap.start, gap.end});
    return result;
}

int main() {
    using List = vector<pair<int, int>>;
    assert((run({{{1, 3}, {8, 9}}, {{2, 4}}, {{6, 7}}}) == List{{4, 6}, {7, 8}}));
    assert(run({{{1, 2}}}).empty());
    assert(run({{{1, 2}}, {{2, 3}}}).empty());             // a gap of length 0 does not count
    assert(run({{{1, 10}}, {{2, 3}, {5, 6}}}).empty());    // [1,10] hides the gap from 3 to 5
    cout << "All tests passed\n";
}
```

**Complexity:** O(N log N) time for N intervals in total. O(N) space for the combined list.

**Follow-up:** "Use the fact that each list is already sorted." Merge the k lists with a heap in O(N log k), as in [K-way merge](16-k-way-merge.md).

### P10. Data Stream as Disjoint Intervals ([LeetCode 352](https://leetcode.com/problems/data-stream-as-disjoint-intervals/), Hard)

**Problem:** Non-negative integers arrive one at a time. At any moment, return the numbers seen so far as sorted disjoint intervals of consecutive values.

**Example:** after adding `1, 3, 7, 2, 6` the answer is `[[1,3],[6,7]]`.

**Pattern:** Ordered set, Design: data structure

**How to recognize it:** A **stream** (values keep coming) and a summary made of **ranges**. A new value can only change the blocks next to it.

**Brute force:** Keep all values in a sorted set. Rebuild the blocks on every request. Each request costs O(m) for m different values, even if there are only a few blocks.

**Key idea:** Keep the blocks themselves in a map from start to end. For a new value, look at the block on each side. There are five cases: already covered, joins both sides, extends the left block, extends the right block, or stands alone.

**Dry run:**

| Add | Case | Blocks after |
|---|---|---|
| 1 | alone | [1,1] |
| 3 | alone | [1,1] [3,3] |
| 7 | alone | [1,1] [3,3] [7,7] |
| 2 | joins both | [1,3] [7,7] |
| 6 | extends the right block | [1,3] [6,7] |
| 5 | extends the right block | [1,3] [5,7] |
| 4 | joins both | [1,7] |
| 2 | already covered | [1,7] |
| 8 | extends the left block | [1,8] |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class SummaryRanges {
    map<int, int> blocks;  // start -> end, both inside the block
public:
    SummaryRanges() {}

    void addNum(int value) {
        auto right = blocks.upper_bound(value);  // first block that starts after value
        auto left = right == blocks.begin() ? blocks.end() : prev(right);
        bool hasLeft = left != blocks.end();
        if (hasLeft && left->second >= value) return;  // already covered
        bool joinsLeft = hasLeft && left->second + 1 == value;
        bool joinsRight = right != blocks.end() && right->first == value + 1;
        if (joinsLeft && joinsRight) {
            left->second = right->second;
            blocks.erase(right);
        } else if (joinsLeft) {
            left->second = value;
        } else if (joinsRight) {
            int end = right->second;  // a map key cannot change, so replace the entry
            blocks.erase(right);
            blocks[value] = end;
        } else {
            blocks[value] = value;
        }
    }

    vector<vector<int>> getIntervals() {
        vector<vector<int>> result;
        for (auto [start, end] : blocks) result.push_back({start, end});
        return result;
    }
};

int main() {
    using List = vector<vector<int>>;
    SummaryRanges ranges;
    assert(ranges.getIntervals().empty());
    for (int value : {1, 3, 7, 2, 6}) ranges.addNum(value);
    assert((ranges.getIntervals() == List{{1, 3}, {6, 7}}));
    for (int value : {5, 4, 2}) ranges.addNum(value);
    assert((ranges.getIntervals() == List{{1, 7}}));

    mt19937 random(11);  // compare with a set of all values
    for (int round = 0; round < 200; round++) {
        SummaryRanges tested;
        set<int> model;
        for (int step = 0; step < 40; step++) {
            int value = random() % 30;
            tested.addNum(value);
            model.insert(value);
            List expected;
            for (int v : model) {
                if (!expected.empty() && expected.back()[1] + 1 == v) expected.back()[1] = v;
                else expected.push_back({v, v});
            }
            assert(tested.getIntervals() == expected);
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** `addNum` is O(log k) time for k blocks. `getIntervals` is O(k) time. O(k) space.

### P11. Minimum Interval to Include Each Query ([LeetCode 1851](https://leetcode.com/problems/minimum-interval-to-include-each-query/), Hard)

**Problem:** Intervals `[left, right]` are closed, and the size of one is `right - left + 1`. For each query point, return the size of the smallest interval that contains it, or `-1`.

**Example:** intervals `[[1,4],[2,4],[3,6],[4,4]]` and queries `[5,2,4,8]` give `[4,3,1,-1]`.

**Pattern:** Offline query processing, Heap simulation

**How to recognize it:** Many point queries over fixed intervals, and **all queries are given at once**. So you may answer them in any order. (This is called working **offline**.)

**Brute force:** Scan every interval for every query. O(n * q), which is 10^10 when both are 100,000.

**Key idea:** Answer the queries from left to right. Before query x, push every interval that starts at or before x into a min-heap ordered by size. Then pop the top while it ends before x. An interval popped like this can never help a later query, because later queries are even further right. Expired intervals lower in the heap do no harm until they reach the top.

**Dry run:** heap entries are `(size, right)`. Queries in order 2, 4, 5, 8.

| Query | Pushed | Popped as expired | Top | Answer |
|---|---|---|---|---|
| 2 | (4,4) (3,4) | none | (3,4) | 3 |
| 4 | (4,6) (1,4) | none | (1,4) | 1 |
| 5 | none | (1,4) (3,4) (4,4) | (4,6) | 4 |
| 8 | none | (4,6) | empty | -1 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> minInterval(vector<vector<int>>& intervals, vector<int>& queries) {
        sort(intervals.begin(), intervals.end());
        vector<int> order(queries.size());  // query indices, smallest query first
        iota(order.begin(), order.end(), 0);
        sort(order.begin(), order.end(), [&](int a, int b) { return queries[a] < queries[b]; });

        priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> heap;
        vector<int> answer(queries.size(), -1);
        int next = 0;  // first interval not yet pushed
        for (int index : order) {
            int x = queries[index];
            while (next < (int)intervals.size() && intervals[next][0] <= x) {
                int left = intervals[next][0], right = intervals[next][1];
                heap.push({right - left + 1, right});
                next++;
            }
            while (!heap.empty() && heap.top().second < x) heap.pop();
            if (!heap.empty()) answer[index] = heap.top().first;
        }
        return answer;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<vector<int>> list, vector<int> queries) {
        return solution.minInterval(list, queries);
    };
    assert((run({{1, 4}, {2, 4}, {3, 6}, {4, 4}}, {5, 2, 4, 8}) == vector<int>{4, 3, 1, -1}));
    assert((run({{5, 6}}, {1}) == vector<int>{-1}));              // before every interval
    assert((run({{1, 1}, {1, 10}}, {5, 5}) == vector<int>{10, 10}));  // the small one expired
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n + q log q) time: two sorts, each interval is pushed and popped at most once, and each query reads the top once. O(n + q) space.

### P12. Meeting Rooms III ([LeetCode 2402](https://leetcode.com/problems/meeting-rooms-iii/), Hard)

**Problem:** There are `n` rooms, numbered from 0. Meetings `[start, end)` have different starts. Each takes the free room with the lowest number. If none is free, it waits for one and keeps its length. Waiting meetings go in order of original start. Return the room that held the most meetings (lowest number on a tie).

**Example:** `n = 2`, `[[0,10],[1,5],[2,7],[3,4]]` gives `0`. Each room holds two meetings.

**Pattern:** Heap simulation

**How to recognize it:** Rooms have **numbers**, and the rules say which one is picked. A count of rooms is not enough, so you must simulate, and each rule is a "smallest of a changing set".

**Brute force:** For each meeting, scan all n rooms. O(m log m + m * n) for m meetings. It passes with n up to 100, and heaps remove the factor n.

**Key idea:** Process meetings by original start, with two min-heaps: **free** rooms by number, and **busy** rooms by `(end time, number)`. First move every room that has ended by now to the free heap. If a room is free, take the smallest. If not, take the top of the busy heap, and start when it ends. Going by original start serves waiting meetings in the required order. Delays add up, so end times need `long long`.

**Dry run:** `busy` entries are `(end, room)`.

| Meeting | Free before | Choice | busy after | Count (room 0, room 1) |
|---|---|---|---|---|
| [0,10] | 0, 1 | free room 0 | (10,0) | 1, 0 |
| [1,5] | 1 | free room 1 | (5,1) (10,0) | 1, 1 |
| [2,7] | none | wait for (5,1), runs 5 to 10 | (10,0) (10,1) | 1, 2 |
| [3,4] | none | wait for (10,0), runs 10 to 11 | (10,1) (11,0) | 2, 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int mostBooked(int n, vector<vector<int>>& meetings) {
        sort(meetings.begin(), meetings.end());
        priority_queue<int, vector<int>, greater<int>> freeRooms;
        for (int room = 0; room < n; room++) freeRooms.push(room);
        using Busy = pair<long long, int>;  // {end time, room}
        priority_queue<Busy, vector<Busy>, greater<Busy>> busy;
        vector<int> used(n, 0);
        for (const vector<int>& meeting : meetings) {
            while (!busy.empty() && busy.top().first <= meeting[0]) {
                freeRooms.push(busy.top().second);
                busy.pop();
            }
            long long begin = meeting[0];
            int room;
            if (!freeRooms.empty()) {
                room = freeRooms.top();
                freeRooms.pop();
            } else {
                begin = busy.top().first;  // delayed until the earliest end
                room = busy.top().second;
                busy.pop();
            }
            busy.push({begin + (meeting[1] - meeting[0]), room});
            used[room]++;
        }
        return max_element(used.begin(), used.end()) - used.begin();  // first maximum
    }
};

int main() {
    Solution solution;
    auto run = [&](int n, vector<vector<int>> list) { return solution.mostBooked(n, list); };
    assert(run(2, {{0, 10}, {1, 5}, {2, 7}, {3, 4}}) == 0);
    assert(run(3, {{1, 20}, {2, 10}, {3, 5}, {4, 9}, {6, 8}}) == 1);
    assert(run(1, {{0, 5}}) == 0);
    assert(run(3, {{0, 2}, {5, 6}, {9, 12}}) == 0);  // room 0 is always free again

    // Long delays: the rooms take turns, and the end times pass the int limit.
    vector<vector<int>> many;
    for (int i = 0; i <= 20000; i++) many.push_back({i, i + 400000});
    assert(run(2, many) == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** For m meetings, the sort is O(m log m), filling the free heap is O(n log n), and the heap work is O(m log n), because each meeting adds one busy entry. O(n) space for the heaps and counts, plus O(log m) for the sort.

## Common pitfalls

1. **Wrong end after a merge.** `blocks.back()[1] = current[1]` shrinks the block when the current interval is nested, as `[2,3]` inside `[1,9]`. Use `max`.
2. **Guessing about touching.** LeetCode 56 merges `[1,4]` and `[4,5]`. LeetCode 435 lets `[1,2]` and `[2,3]` both stay. Read the statement, then choose `<` or `<=`.
3. **Sorting by start for scheduling.** On `[1,10] [2,3] [4,5]` it keeps only the long one. Sort by end.
4. **Comparing with the previous interval only.** In `[1,10] [2,3] [4,5]`, the last one is inside the first, not inside its neighbour. Track the **largest** end seen.
5. **A comparator that subtracts**, such as `a[1] - b[1] < 0`. It overflows on large values of opposite sign. Write `a[1] < b[1]`.
6. **Forgetting a neighbour in an ordered map.** `lower_bound` finds only blocks that start at or after your value. The block before it may also reach you.
7. **`int` for delayed times.** In P12 the end times grow far past the input limits.

## Practice list

- [ ] [Remove Interval](https://leetcode.com/problems/remove-interval/) (LeetCode 1272, Medium, Premium): keep the left and right pieces, as in section 5.
- [ ] [Count Days Without Meetings](https://leetcode.com/problems/count-days-without-meetings/) (LeetCode 3169, Medium): merge, then count what is left.
- [ ] [Count Ways to Group Overlapping Ranges](https://leetcode.com/problems/count-ways-to-group-overlapping-ranges/) (LeetCode 2580, Medium): each merged block chooses one of two groups.
- [ ] [Check if Grid can be Cut into Sections](https://leetcode.com/problems/check-if-grid-can-be-cut-into-sections/) (LeetCode 3394, Medium): merge along each axis and look for three blocks.
- [ ] [Find Right Interval](https://leetcode.com/problems/find-right-interval/) (LeetCode 436, Medium): sort the starts and binary search.
- [ ] [Video Stitching](https://leetcode.com/problems/video-stitching/) (LeetCode 1024, Medium): cover a range, extend the reach as far as possible.
- [ ] [Two Best Non-Overlapping Events](https://leetcode.com/problems/two-best-non-overlapping-events/) (LeetCode 2054, Medium): sort, then keep the best value after each point.
- [ ] [Set Intersection Size At Least Two](https://leetcode.com/problems/set-intersection-size-at-least-two/) (LeetCode 757, Hard): the arrows idea with two points for each interval.
- [ ] [Maximum Number of Events That Can Be Attended II](https://leetcode.com/problems/maximum-number-of-events-that-can-be-attended-ii/) (LeetCode 1751, Hard): values and a limit of k, so DP.
- [ ] [Count Integers in Intervals](https://leetcode.com/problems/count-integers-in-intervals/) (LeetCode 2276, Hard): disjoint blocks in a map, plus a running total.

## Interview questions

<details>
<summary><strong>Q1. How do you test whether two intervals overlap?</strong></summary>

I test when they miss: one ends before the other starts. So closed intervals overlap exactly when each one starts at or before the other one ends. For half-open intervals I use a strict less-than, and I first ask whether touching counts.

</details>

<details>
<summary><strong>Q2. Why sort by start to merge, but by end to schedule?</strong></summary>

When merging, sorting by start means that nothing later can begin further left, so only the last block can grow. When scheduling, the interval that ends first is safe: it ends no later than the first interval of any best answer, so I can swap it in without losing count.

</details>

<details>
<summary><strong>Q3. How many meeting rooms are needed, and why is your number minimal?</strong></summary>

I sort by start and keep a min-heap of end times, one for each room. If the earliest end is at or before the new start, I reuse that room. If not, all rooms are busy at that moment, so no plan can avoid opening one.

</details>

<details>
<summary><strong>Q4. What changes if intervals arrive one at a time?</strong></summary>

I cannot sort once at the end, so I keep disjoint intervals in a balanced tree such as `std::map`, keyed by start. A new interval is compared only with its neighbours, so a booking check is O(log n). A merge may erase many blocks, but each is erased only once, so the cost averaged over all calls stays O(log n).

</details>
