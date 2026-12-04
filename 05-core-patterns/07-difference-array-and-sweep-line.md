# Difference Arrays and Sweep Line

> **Level:** Intermediate · **Priority:** T1 · **Time:** 240 min · **Read first:** [Prefix sums](06-prefix-sums.md), [Sorting with a custom order](../04-sorting-searching/05-custom-sorting.md) · **Next:** [Kadane's algorithm](08-kadane-and-subarray-dp.md)

This chapter handles problems with many ranges: bookings, trips, meetings and buildings. The trick is to record only where something **changes**, and then to walk through those changes once, in order.

## Quick revision

- A **difference array** stores the change at each position. A running total of the changes (a prefix sum) gives the real values.
- Add `v` to positions `l` to `r`: `diff[l] += v` and `diff[r + 1] -= v`. That is O(1).
- Give `diff` one extra slot, so that `r + 1` is always a valid index.
- n positions and q updates cost O(n + q) in total, not O(nq).
- Read the values only after all updates. If reads and updates are mixed, use a Fenwick tree or a segment tree.
- A **sweep line** walks along a line (often time) and handles **events** in sorted order: `+1` where an interval starts, `-1` where it ends.
- Half-open interval `[s, e)`: at the same position, handle ends **first**. Closed interval `[s, e]`: handle starts **first**, or use `e + 1` for integers.
- The minimum number of rooms (or groups) equals the largest number of intervals active at one moment.
- Huge coordinates: sort the events, or use a `map<position, change>`.
- "How many intervals contain time t" = (starts `<= t`) minus (ends `< t`), for closed intervals.
- A rectangle update on a grid changes four corners of a **2D difference array**.
- **Forced greedy:** the leftmost wrong position can be fixed in only one way. A difference array remembers which operations still cover the current position.
- Adding `v` to a subarray changes at most **two adjacent differences** of the array.
- Skyline: sweep the x coordinates and keep the active heights in a `multiset`.

## How to recognize it

Ask these four questions. If all four answers are yes, use a difference array or a sweep line.

1. Does each item or operation cover a **whole range** of positions or times (a trip, a booking, a meeting)?
2. Do you need results only **after all ranges are in**, or only the largest value over all positions?
3. Do overlapping ranges **combine by adding**: counts, sums or flips? (One exception: a maximum, as in the skyline, needs a sweep with a multiset.)
4. Can you visit positions in order, in a small array or by sorting the endpoints?

```mermaid
flowchart TD
    A["Many ranges or intervals"] --> B{"Positions small enough for an array?"}
    B -->|yes| C["Difference array"]
    B -->|no| D{"All ranges known before you answer?"}
    D -->|yes| E["Sort the events and sweep"]
    D -->|"no, they arrive one by one"| F["A map from position to change"]
```

| Words in the problem | What they tell you |
|---|---|
| "increment every element from index l to r", then "return the array" | Difference array |
| "booking for flights first through last", "passengers from km a to km b" | Difference array over positions |
| "in which year", "at any point", with small coordinates | Difference array, then take the maximum |
| "minimum number of rooms, platforms or groups" | Peak number of overlapping intervals |
| "triple booking", "k-booking", events added one by one | A map used as a sparse difference array |
| "how many intervals contain t", for many values of t | Sorted starts and sorted ends, with binary search |
| "how many pairs of intervals intersect" | Sweep the starts and count the intervals still open |
| "outline", "silhouette", "tallest at each x" | Sweep with a multiset of active heights |
| "add 1 to every cell of a submatrix" | 2D difference array |
| "flip k consecutive", "decrease k consecutive until all are zero" | Forced greedy with a difference array |
| "minimum operations, each adds 1 to any subarray" | Look at adjacent differences |
| "make all pairs reach the same sum", choose the best target | Difference array over the possible answers |
| "many paths in a tree, how often is each node used" | Differences on the tree |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Many range **sum queries**, and the array never changes | [Prefix sums](06-prefix-sums.md) | This is the opposite direction: reads on ranges, no updates. |
| Range updates **mixed with** queries | [Fenwick tree](../12-advanced-data-structures/03-fenwick-tree.md) or [lazy segment tree](../12-advanced-data-structures/02-segment-tree-lazy-propagation.md) | A difference array needs O(n) to rebuild the values. |
| An update **sets** a range to a value | [Lazy segment tree](../12-advanced-data-structures/02-segment-tree-lazy-propagation.md) | "Set" does not add up, and the order of the updates matters. |
| "merge overlapping intervals", "insert an interval" | [Merge intervals](09-merge-intervals.md) | You need the merged pieces, not a count at each point. |
| "remove the fewest intervals so that none overlap" | [Merge intervals](09-merge-intervals.md) (greedy by end) | You choose which intervals to keep. A sweep only measures them. |
| Each meeting must get a specific room by given rules | [Merge intervals](09-merge-intervals.md) (heap of end times) | You need to know which room is free, not only how many are busy. |
| Area covered by many rectangles, large coordinates | [Lazy segment tree](../12-advanced-data-structures/02-segment-tree-lazy-propagation.md) | The sweep must track which lengths are covered, and a tree makes that fast. |
| Maximum of every window of size k | [Monotonic queue](13-monotonic-queue.md) | A maximum cannot be undone by subtracting. |
| Segments or polygons in a plane | [Computational geometry](../11-math-geometry-games/07-computational-geometry.md) | The sweep needs geometric tests, not only counts. |

Keep these two apart: "minimum rooms to hold **all** meetings" is a peak count. "Maximum meetings **one** room can hold" is greedy interval scheduling.

## 1. The idea in plain English

Think of a bus. To know how many people are on board between each pair of stops, you do not follow every passenger. You write "+3" at the stop where 3 people get on, and "-3" at the stop where they get off. Then you drive the route once and keep a running total.

Here is a tiny example. Six positions start at 0. Add 3 to positions 1 to 3. Then add 2 to positions 2 to 5.

- The first update writes `+3` at position 1 and `-3` at position 4 (the first position **after** the range).
- The second writes `+2` at position 2 and `-2` at position 6, which is past the end.

| Position | 0 | 1 | 2 | 3 | 4 | 5 | 6 (extra) |
|---|---|---|---|---|---|---|---|
| Change | 0 | +3 | +2 | 0 | -3 | 0 | -2 |
| Running total | 0 | 3 | 5 | 5 | 2 | 2 | 0 |

Each update touched two cells, however long its range was.

## 2. Difference array: the inverse of a prefix sum

The **difference array** `d` of an array `a` stores how much each element differs from the one before it: `d[0] = a[0]`, and `d[i] = a[i] - a[i-1]`.

The [prefix sum](06-prefix-sums.md) of `d` gives `a` back, because `a[0] + (a[1] - a[0]) + ... + (a[i] - a[i-1])` leaves only `a[i]`. So the two operations undo each other.

```text
index                 0     1     2     3
a                     5     5     7     4
d                     5     0     2    -3

add 10 to a[1..2]

a                     5    15    17     4
d                     5    10     2   -13
                           +10         -10
```

**Why only two cells change:** inside the range, both neighbors grow by 10, so their difference stays the same. Only the two borders of the range see a change.

### The complete template, with the state after each operation

Start with five zeros. The sixth cell of `diff`, after the bar, is the extra slot.

```text
operation       diff                       values after build()
start           [0,  0, 0, 0,  0 |  0]     [0, 0, 0, 0, 0]
add(1, 3, 2)    [0,  2, 0, 0, -2 |  0]     [0, 2, 2, 2, 0]
add(2, 4, 3)    [0,  2, 3, 0, -2 | -3]     [0, 2, 5, 5, 3]
add(0, 0, 7)    [7, -5, 3, 0, -2 | -3]     [7, 2, 5, 5, 3]
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class DifferenceArray {
    vector<long long> diff;  // one extra slot, so that right + 1 is always valid
public:
    explicit DifferenceArray(int n) : diff(n + 1, 0) {}

    // Adds value to every position in [left, right]. Needs 0 <= left <= right < n.
    void add(int left, int right, long long value) {
        diff[left] += value;
        diff[right + 1] -= value;  // the effect stops after right
    }

    // The real values: the running total of the changes.
    vector<long long> build() const {
        vector<long long> values(diff.size() - 1);
        long long running = 0;
        for (int i = 0; i < (int)values.size(); i++) {
            running += diff[i];
            values[i] = running;
        }
        return values;
    }
};

int main() {
    DifferenceArray array(5);
    assert((array.build() == vector<long long>{0, 0, 0, 0, 0}));
    array.add(1, 3, 2);
    assert((array.build() == vector<long long>{0, 2, 2, 2, 0}));
    array.add(2, 4, 3);
    assert((array.build() == vector<long long>{0, 2, 5, 5, 3}));
    array.add(0, 0, 7);  // loads one existing value
    assert((array.build() == vector<long long>{7, 2, 5, 5, 3}));

    DifferenceArray one(1);
    one.add(0, 0, 3000000000LL);
    assert(one.build()[0] == 3000000000LL);  // too large for int
    cout << "All tests passed\n";
}
```

| Method | Each update | Reading all values | Total for q updates |
|---|---|---|---|
| Change every element | O(n) | O(n) | O(nq + n) |
| Difference array | O(1) | O(n) | O(n + q) |

## 3. Sweep line: events in sorted order

An **interval** is a stretch from a start to an end. An **event** is a point where something changes: here, a start (`+1`) or an end (`-1`). A **sweep line** is an imaginary pointer that moves from left to right and handles the events one by one.

Think of a guard at a door with a counter. Every entry adds 1 and every exit subtracts 1.

```text
time   1  2  3  4  5  6  7  8
A      [--------)
B            [--------)
C                     [-----)
```

`[1, 4)` means that time 1 is included and time 4 is not. This is called **half-open**.

| Event (time, change) | (1, +1) | (3, +1) | (4, -1) | (6, -1) | (6, +1) | (8, -1) |
|---|---|---|---|---|---|---|
| Active after it | 1 | 2 | 1 | 0 | 1 | 0 |

The highest count is 2. Between two events the count does not change, so you only need to look at the event points.

### Ties: which event comes first?

Take two intervals from 1 to 3 and from 3 to 5. Do they overlap at 3? Only the problem statement can tell you.

| Meaning | Peak for the pair above | At the same position | How to code it |
|---|---|---|---|
| Half-open `[s, e)`: already gone at `e` | 1 | Ends first | Events `(s, +1)` and `(e, -1)`. Sorting pairs puts `-1` before `+1`. |
| Closed `[s, e]`: still present at `e` | 2 | Starts first | With integers, use `(e + 1, -1)` and keep ends first. |

For closed intervals with real numbers there is no "next value", so give a start the type 0 and an end the type 1, and sort by (position, type).

### Sweep template: counting overlaps

During one sweep you can read the peak count, and also the total length covered by at least one interval: if something is active, the gap since the previous event is covered.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct SweepResult {
    int peak;           // most intervals active at one moment
    long long covered;  // total length covered by at least one interval
};

// Intervals are half-open [start, end) with start < end.
SweepResult sweep(const vector<pair<long long, long long>>& intervals) {
    vector<pair<long long, int>> events;
    for (auto [start, end] : intervals) {
        events.push_back({start, +1});
        events.push_back({end, -1});
    }
    sort(events.begin(), events.end());  // at the same position, -1 sorts before +1

    int active = 0, peak = 0;
    long long covered = 0, previous = 0;
    for (auto [position, change] : events) {
        if (active > 0) covered += position - previous;  // the gap behind us was covered
        active += change;
        peak = max(peak, active);
        previous = position;
    }
    return {peak, covered};
}

int main() {
    SweepResult result = sweep({{1, 4}, {3, 6}, {6, 8}});
    assert(result.peak == 2 && result.covered == 7);  // 1 to 8 with no hole
    assert(sweep({}).peak == 0 && sweep({}).covered == 0);
    assert(sweep({{1, 3}, {3, 5}}).peak == 1);  // they only touch
    assert(sweep({{-5, -2}, {10, 12}}).covered == 5);  // a hole, and negative positions
    assert(sweep({{0, 9}, {2, 4}, {3, 5}}).peak == 3);  // nested and crossing
    cout << "All tests passed\n";
}
```

O(n log n) time for the sort, and O(n) space for the events.

## 4. A map as a sparse difference array

If times go up to a billion, an array with one cell per time is too big. But with n intervals, at most 2n positions ever change. Store only those, in a `map`, which keeps its keys sorted.

```text
add [10, 20)    {10: +1, 20: -1}
add [15, 30)    {10: +1, 15: +1, 20: -1, 30: -1}
walk in order   running total: 1, 2, 1, 0
```

| Situation | Tool | Cost |
|---|---|---|
| Positions up to about a few million | Plain array | O(1) per update, one O(size) pass |
| Huge positions, all intervals known | Sorted vector of events | O(n log n) |
| Huge positions, intervals arrive one by one | `map` of changes | O(log n) per update, O(n) per walk |
| Many questions "how many contain t" | Sorted starts and ends | O(log n) per question after sorting |

See [P11](#p11-my-calendar-ii-leetcode-731-medium) and [P12](#p12-my-calendar-iii-leetcode-732-hard).

## 5. 2D difference arrays

Now the update is a rectangle: add `v` to every cell from row `r1` to `r2` and from column `c1` to `c2`. You mark four cells, and later take a [2D prefix sum](06-prefix-sums.md). A mark at `(r, c)` then spreads to every cell whose row is at least `r` and whose column is at least `c`.

| Mark | Why |
|---|---|
| `+v` at `(r1, c1)` | Starts adding at the top left corner. It spreads too far, right and down. |
| `-v` at `(r1, c2 + 1)` | Cancels the part to the right of the rectangle. |
| `-v` at `(r2 + 1, c1)` | Cancels the part below the rectangle. |
| `+v` at `(r2 + 1, c2 + 1)` | The area below and to the right was canceled twice, so add it back once. |

Add 1 to rows 1 to 2 and columns 1 to 2 of a 4 x 4 grid:

```text
the four marks      prefix along rows    then prefix down columns
 0  0  0  0          0  0  0  0           0  0  0  0
 0 +1  0 -1          0  1  1  0           0  1  1  0
 0  0  0  0          0  0  0  0           0  1  1  0
 0 -1  0 +1          0 -1 -1  0           0  0  0  0
```

Each update is O(1). Building an m x n grid is O(mn). Give the mark grid one extra row and one extra column. [P7](#p7-increment-submatrices-by-one-leetcode-2536-medium) has the code.

## 6. Forced greedy: the leftmost wrong position decides

Some problems give you an operation on `k` consecutive positions and ask you to fix a whole array. Walk from left to right, and look at a position that is still wrong. The operations that start further left were already decided by earlier positions. So only operations that start **here** can still fix it, and you are forced to use them.

You do not apply an operation to all k elements. A difference array remembers where it **expires**, and a counter `open` holds how many operations still cover the current position.

Tiny example: each operation subtracts 1 from `k = 2` consecutive elements, and the goal is all zeros. Start with `nums = [2, 3, 1]`.

| i | Operations that expire here | open before | Value now (`nums[i] - open`) | New operations here | open after |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 2 | 2 (they expire at index 2) | 2 |
| 1 | 0 | 2 | 1 | 1 (it expires at index 3) | 3 |
| 2 | 2 | 1 | 0 | 0 | 1 |

The answer is 3 operations. It is impossible in two cases: the value now is negative (earlier forced operations already took too much), or it is positive but `i + k > n` (no operation fits).

Every choice was forced, so no other set of operation starts works. That is why the count is also the minimum. [P14](#p14-minimum-number-of-k-consecutive-bit-flips-leetcode-995-hard) is the classic version.

## 7. Reading an array as adjacent differences

Sometimes the array itself is easier to read as differences. Take [LeetCode 1526](https://leetcode.com/problems/minimum-number-of-increments-on-subarrays-to-form-a-target-array/): start with zeros, one operation adds 1 to any subarray (a part with no gaps), and you want the fewest operations to reach `target`.

```text
target                 3    1    5    4    2    (then 0)
difference from left  +3   -2   +4   -1   -2    -2
```

One operation does `+1` to one difference and `-1` to a later one (possibly the one after the last element). So you need at least as many operations as the sum of the **positive** differences: here 3 + 4 = 7.

That many is also enough. Every running total of the differences is a target value, so it is never negative. Therefore each `-1` can be paired with an earlier unused `+1`, and the final drop to 0 uses up the rest. Each pair is one operation.

**When it applies:** one operation adds the same amount to a contiguous range, and you count operations or compare two arrays.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minNumberOperations(vector<int>& target) {
        int operations = 0, previous = 0;
        for (int value : target) {
            operations += max(0, value - previous);  // only a rise needs new operations
            previous = value;
        }
        return operations;
    }
};

int main() {
    Solution solution;
    vector<int> a = {3, 1, 5, 4, 2}, b = {1, 2, 3, 2, 1}, c = {4};
    assert(solution.minNumberOperations(a) == 7);
    assert(solution.minNumberOperations(b) == 3);
    assert(solution.minNumberOperations(c) == 4);
    cout << "All tests passed\n";
}
```

O(n) time for one pass, and O(1) extra space.

## 8. A difference array over possible answers

The positions of a difference array do not have to be array indexes. They can be **candidate answers**. For every item, ask: "for which range of answers does this item cost 0, 1 or 2?" Add that cost to the range. Then read off the cheapest answer.

[LeetCode 1674](https://leetcode.com/problems/minimum-moves-to-make-array-complementary/): one move changes one number to any value from 1 to `limit`. The length n is even, and every mirrored pair `nums[i]`, `nums[n-1-i]` must reach the same sum. For a pair with `a <= b`, and a chosen sum `S` from 2 to `2 * limit`:

| Chosen sum S | Moves for this pair | Reason |
|---|---|---|
| `S = a + b` | 0 | Nothing to change |
| other S in `[a + 1, b + limit]` | 1 | Keep `a` to get `a + 1` to `a + limit`, or keep `b` to get `b + 1` to `b + limit`. These two ranges overlap or touch. |
| everything else | 2 | Both numbers must change |

So add 2 everywhere, subtract 1 on `[a + 1, b + limit]`, and subtract 1 more at `a + b`. For `nums = [1, 2, 4, 3]` and `limit = 4` the pairs are (1, 3) and (2, 4):

| S | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|
| Pair (1, 3) | 1 | 1 | 0 | 1 | 1 | 1 | 2 |
| Pair (2, 4) | 2 | 1 | 1 | 1 | 0 | 1 | 1 |
| Total | 3 | 2 | 1 | 2 | 1 | 2 | 3 |

**When it applies:** the answer is one number from a modest range, and each item's cost is constant on a few ranges of that number.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minMoves(vector<int>& nums, int limit) {
        int n = nums.size();
        vector<int> change(2 * limit + 2, 0);  // index = chosen sum
        auto add = [&](int from, int to, int value) {
            change[from] += value;
            change[to + 1] -= value;
        };
        for (int i = 0; i < n / 2; i++) {
            int low = min(nums[i], nums[n - 1 - i]), high = max(nums[i], nums[n - 1 - i]);
            add(2, 2 * limit, 2);
            add(low + 1, high + limit, -1);
            add(low + high, low + high, -1);
        }
        int moves = 0, best = n;  // n moves always suffice
        for (int sum = 2; sum <= 2 * limit; sum++) {
            moves += change[sum];
            best = min(best, moves);
        }
        return best;
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 2, 4, 3}, b = {1, 2, 2, 1}, c = {1, 2, 1, 2};
    assert(solution.minMoves(a, 4) == 1);
    assert(solution.minMoves(b, 2) == 2);
    assert(solution.minMoves(c, 2) == 0);
    cout << "All tests passed\n";
}
```

O(n + limit) time (pairs, then sums), and O(limit) space.

## 9. Differences on tree paths

Now take many paths on a tree. How many pass through each node? An **ancestor** of a node is the node itself or any node above it. The **LCA** (lowest common ancestor) of `u` and `v` is the deepest node that is an ancestor of both.

For one path from `u` to `v` with LCA `w`:

- `+1` at `u` and `+1` at `v`
- `-1` at `w`
- `-1` at the parent of `w`, if `w` is not the root

Then the count of a node is the sum of the marks in its **subtree** (the node and everything below it). This is the tree version of a running total.

```text
        0            path 3 to 4, the LCA is 1
       / \           marks: node 3: +1, node 4: +1, node 1: -1, node 0: -1
      1   2
     / \             subtree sums: node 3: 1, node 4: 1, node 2: 0
    3   4                          node 1: 1 + 1 - 1 = 1, node 0: 1 - 1 + 0 = 0
```

A node between an endpoint and `w` sees one `+1`. Node `w` sees `+1 +1 -1 = 1`. A node above `w` sees `+1 +1 -1 -1 = 0`. Any other node sees no marks.

**When it applies:** all paths are known first, and you need totals per node afterwards. [LeetCode 2646](https://leetcode.com/problems/minimize-the-total-price-of-the-trips/) uses these counts to find the total cost of each node, then runs [tree DP](../09-dynamic-programming/11-tree-dp.md) to choose which prices to halve. For edge counts, put `-2` at `w` instead; the sum at a node then counts the edge to its parent.

The code below finds the LCA by climbing one parent at a time. [Binary lifting](../12-advanced-data-structures/09-lca-and-binary-lifting.md) does it faster. It takes a parent array in which every parent has a smaller number than its child.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// parent[0] = -1 for the root, and parent[i] < i for every other node.
vector<int> pathsThroughEachNode(const vector<int>& parent, const vector<pair<int, int>>& paths) {
    int n = parent.size();
    vector<int> marks(n, 0);
    for (auto [u, v] : paths) {
        int a = u, b = v;
        while (a != b) {  // a larger number is never an ancestor of a smaller one
            if (a < b) swap(a, b);
            a = parent[a];
        }
        marks[u]++;
        marks[v]++;
        marks[a]--;
        if (parent[a] != -1) marks[parent[a]]--;
    }
    for (int i = n - 1; i > 0; i--) marks[parent[i]] += marks[i];  // children before parents
    return marks;
}

int main() {
    vector<int> tree = {-1, 0, 0, 1, 1};  // the tree drawn above
    assert((pathsThroughEachNode(tree, {{3, 4}}) == vector<int>{0, 1, 0, 1, 1}));
    assert((pathsThroughEachNode(tree, {{3, 4}, {4, 2}}) == vector<int>{1, 2, 1, 1, 2}));
    assert((pathsThroughEachNode(tree, {{3, 3}}) == vector<int>{0, 0, 0, 1, 0}));  // one node
    assert((pathsThroughEachNode({-1}, {{0, 0}}) == vector<int>{1}));
    cout << "All tests passed\n";
}
```

O(n + pn) time in the worst case for p paths, because one climb can take up to n steps. With a balanced tree a climb is short. O(n) space.

## 10. Solved problems

### P1. Maximum Population Year ([LeetCode 1854](https://leetcode.com/problems/maximum-population-year/), Easy)

**Problem:** Each person is given as `[birth, death]`, with years from 1950 to 2050. A person is alive from the birth year up to the year before death. Return the earliest year with the most people alive.

**Example:** `[[1950,1953],[1952,1955],[1952,1954]]` gives `1952`, because all three are alive then.

**Pattern:** Difference array

**How to recognize it:** Each person covers a range of years. You need the count in every year, after all people are known. The years fit in an array of 101 cells.

**Brute force:** For each year, count the people alive. O(years * n): fine here, too slow for large limits.

**Key idea:** `+1` at the birth year and `-1` at the death year. The death year gets the `-1` directly, because that year is already not counted.

**Dry run:** on the example.

| Year | Change | Alive | Best count | Best year |
|---|---|---|---|---|
| 1950 | +1 | 1 | 1 | 1950 |
| 1951 | 0 | 1 | 1 | 1950 |
| 1952 | +2 | 3 | 3 | 1952 |
| 1953 | -1 | 2 | 3 | 1952 |
| 1954 | -1 | 1 | 3 | 1952 |
| 1955 | -1 | 0 | 3 | 1952 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maximumPopulation(vector<vector<int>>& logs) {
        const int firstYear = 1950;
        vector<int> change(101, 0);  // years 1950 to 2050
        for (const auto& person : logs) {
            change[person[0] - firstYear]++;
            change[person[1] - firstYear]--;  // not counted in the death year
        }
        int alive = 0, best = 0, bestYear = firstYear;
        for (int i = 0; i < 101; i++) {
            alive += change[i];
            if (alive > best) {  // ">" and not ">=" keeps the earliest year on a tie
                best = alive;
                bestYear = firstYear + i;
            }
        }
        return bestYear;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> a = {{1950, 1953}, {1952, 1955}, {1952, 1954}};
    assert(solution.maximumPopulation(a) == 1952);
    vector<vector<int>> last = {{2049, 2050}};
    assert(solution.maximumPopulation(last) == 2049);
    vector<vector<int>> tie = {{1950, 1961}, {1960, 1971}, {1970, 1981}};
    assert(solution.maximumPopulation(tie) == 1960);  // 1960 and 1970 both have 2
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + Y) time for n people and Y = 101 years. O(Y) space.

### P2. Check if All the Integers in a Range Are Covered ([LeetCode 1893](https://leetcode.com/problems/check-if-all-the-integers-in-a-range-are-covered/), Easy)

**Problem:** Given inclusive ranges, with all numbers from 1 to 50, check that every integer from `left` to `right` lies in at least one range.

**Example:** `ranges = [[1,2],[3,4],[5,6]]`, `left = 2`, `right = 5` gives `true`.

**Pattern:** Difference array

**How to recognize it:** Many ranges, and a question about every point in a stretch: is its cover count above zero?

**Brute force:** For each integer, try all ranges. O((right - left + 1) * n), which is fine here and slow for large limits.

**Key idea:** The ranges are **inclusive**, so the `-1` goes at `end + 1`. Start the running total at the first position, not at `left`, because a range may begin before `left`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool isCovered(vector<vector<int>>& ranges, int left, int right) {
        vector<int> change(52, 0);  // index 51 is needed for end = 50
        for (const auto& range : ranges) {
            change[range[0]]++;
            change[range[1] + 1]--;  // end is still covered
        }
        int covering = 0;
        for (int x = 1; x <= right; x++) {  // from 1, to collect ranges that start early
            covering += change[x];
            if (x >= left && covering == 0) return false;
        }
        return true;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> a = {{1, 2}, {3, 4}, {5, 6}};
    assert(solution.isCovered(a, 2, 5));
    vector<vector<int>> b = {{1, 10}, {10, 20}};
    assert(!solution.isCovered(b, 21, 21));
    vector<vector<int>> gap = {{1, 2}, {4, 5}};
    assert(!solution.isCovered(gap, 1, 5));  // 3 is missing
    vector<vector<int>> wide = {{1, 50}};
    assert(solution.isCovered(wide, 25, 50));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + M) time, where M = 50 is the largest value. O(M) space.

### P3. Range Addition ([LeetCode 370](https://leetcode.com/problems/range-addition/), Medium, Premium)

**Problem:** Start with `length` zeros. Each update `[start, end, inc]` adds `inc` to all elements from `start` to `end`. Return the final array.

**Example:** `length = 5`, `updates = [[1,3,2],[2,4,3],[0,2,-2]]` gives `[-2,0,3,5,3]`.

**Pattern:** Difference array

**How to recognize it:** This is the pure form: many range additions, one read at the end.

**Brute force:** Add to every element of every range. O(q * length) for q updates, up to 10^9 steps at the limits.

**Key idea:** Two marks per update, then one running total.

**Dry run:** the sixth cell is the extra slot.

| Update | diff after it |
|---|---|
| start | `[0, 0, 0, 0, 0, 0]` |
| add 2 to 1..3 | `[0, 2, 0, 0, -2, 0]` |
| add 3 to 2..4 | `[0, 2, 3, 0, -2, -3]` |
| add -2 to 0..2 | `[-2, 2, 3, 2, -2, -3]` |
| running total of the first 5 | `[-2, 0, 3, 5, 3]` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> getModifiedArray(int length, vector<vector<int>>& updates) {
        vector<int> result(length + 1, 0);  // holds differences first
        for (const auto& update : updates) {
            result[update[0]] += update[2];
            result[update[1] + 1] -= update[2];
        }
        for (int i = 1; i < length; i++) result[i] += result[i - 1];  // now real values
        result.pop_back();                                            // drop the extra slot
        return result;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> a = {{1, 3, 2}, {2, 4, 3}, {0, 2, -2}};
    assert((solution.getModifiedArray(5, a) == vector<int>{-2, 0, 3, 5, 3}));
    vector<vector<int>> none;
    assert((solution.getModifiedArray(3, none) == vector<int>{0, 0, 0}));
    vector<vector<int>> single = {{0, 0, -5}};
    assert((solution.getModifiedArray(1, single) == vector<int>{-5}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(length + q) time. O(1) extra space beyond the output.

### P4. Corporate Flight Bookings ([LeetCode 1109](https://leetcode.com/problems/corporate-flight-bookings/), Medium)

**Problem:** Flights are numbered 1 to n. Each booking `[first, last, seats]` reserves `seats` on every flight from `first` to `last`. Return the total seats for each flight.

**Example:** `[[1,2,10],[2,3,20],[2,5,25]]`, `n = 5` gives `[10,55,45,25,25]`.

**Pattern:** Difference array

**How to recognize it:** It is P3 in a story. "Flights first through last" is an inclusive range, and the labels start at 1.

**Key idea:** In 0-based indexes the range is `first - 1` to `last - 1`. So the marks go to `first - 1` and `last`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> corpFlightBookings(vector<vector<int>>& bookings, int n) {
        vector<int> seats(n + 1, 0);
        for (const auto& booking : bookings) {
            seats[booking[0] - 1] += booking[2];  // flight "first" is index first - 1
            seats[booking[1]] -= booking[2];      // index last is the first one after
        }
        for (int i = 1; i < n; i++) seats[i] += seats[i - 1];
        seats.pop_back();
        return seats;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> a = {{1, 2, 10}, {2, 3, 20}, {2, 5, 25}};
    assert((solution.corpFlightBookings(a, 5) == vector<int>{10, 55, 45, 25, 25}));
    vector<vector<int>> one = {{1, 1, 5}, {1, 1, 7}};
    assert((solution.corpFlightBookings(one, 1) == vector<int>{12}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + q) time for q bookings. O(1) extra space beyond the output. `int` is enough: at most 20,000 bookings of 10,000 seats is 2 * 10^8.

**Follow-up:** "Now someone asks for one flight's total between bookings." Use a [Fenwick tree](../12-advanced-data-structures/03-fenwick-tree.md) over the differences: both operations become O(log n).

### P5. Car Pooling ([LeetCode 1094](https://leetcode.com/problems/car-pooling/), Medium)

**Problem:** A car drives only forward. Each trip `[passengers, from, to]` picks people up at km `from` and drops them at km `to` (0 to 1000). Can the car do all trips without ever holding more than `capacity`?

**Example:** `trips = [[2,1,5],[3,3,7]]`, `capacity = 4` gives `false`: from km 3 there are 5 people.

**Pattern:** Difference array, Sweep line

**How to recognize it:** Each trip loads a stretch of road, loads add up, and you check the peak against a limit.

**Brute force:** For each km, add up all trips that cover it. O(km * trips).

**Key idea:** Each trip is **half-open** `[from, to)`: the people are gone at `to`. So the `-passengers` goes at `to`. Leaving and boarding at the same km land in the same cell, so they cancel before you check the limit.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool carPooling(vector<vector<int>>& trips, int capacity) {
        vector<int> change(1001, 0);  // one cell for each km
        for (const auto& trip : trips) {
            change[trip[1]] += trip[0];
            change[trip[2]] -= trip[0];
        }
        int onBoard = 0;
        for (int delta : change) {
            onBoard += delta;
            if (onBoard > capacity) return false;
        }
        return true;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> a = {{2, 1, 5}, {3, 3, 7}};
    assert(!solution.carPooling(a, 4));
    assert(solution.carPooling(a, 5));
    vector<vector<int>> swapAtStop = {{3, 2, 7}, {3, 7, 9}};
    assert(solution.carPooling(swapAtStop, 3));  // drop off, then pick up
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + L) time for n trips and L = 1001 positions. O(L) space.

**Follow-up:** "Positions go up to 10^9." Sort `(position, change)` events, or use a map.

### P6. Shifting Letters II ([LeetCode 2381](https://leetcode.com/problems/shifting-letters-ii/), Medium)

**Problem:** Each shift `[start, end, direction]` moves every letter of the lowercase string `s` from `start` to `end` one step forward (`direction = 1`) or backward (`0`) in the alphabet, wrapping around. Return the final string.

**Example:** `s = "abc"`, `shifts = [[0,1,0],[1,2,1],[0,2,1]]` gives `"ace"`.

**Pattern:** Difference array

**How to recognize it:** Range operations that **add**: forward is `+1` and backward is `-1`. Their order does not matter, and you read the string once.

**Brute force:** Apply each shift letter by letter. O(n * q), up to 2.5 * 10^9.

**Key idea:** Compute the net shift of every position, then apply it once modulo 26. In C++ the remainder of a negative number can be negative, so add 26 and take the remainder again.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    string shiftingLetters(string s, vector<vector<int>>& shifts) {
        int n = s.size();
        vector<int> change(n + 1, 0);
        for (const auto& shift : shifts) {
            int step = shift[2] == 1 ? 1 : -1;
            change[shift[0]] += step;
            change[shift[1] + 1] -= step;
        }
        int total = 0;
        for (int i = 0; i < n; i++) {
            total += change[i];
            int letter = ((s[i] - 'a' + total) % 26 + 26) % 26;  // never negative
            s[i] = static_cast<char>('a' + letter);
        }
        return s;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> a = {{0, 1, 0}, {1, 2, 1}, {0, 2, 1}};
    assert(solution.shiftingLetters("abc", a) == "ace");
    vector<vector<int>> back = {{0, 0, 0}};
    assert(solution.shiftingLetters("a", back) == "z");
    vector<vector<int>> many(53, vector<int>{0, 0, 0});
    assert(solution.shiftingLetters("a", many) == "z");  // 53 back is the same as 1 back
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + q) time. O(n) space for the differences.

### P7. Increment Submatrices by One ([LeetCode 2536](https://leetcode.com/problems/increment-submatrices-by-one/), Medium)

**Problem:** Start with an n x n grid of zeros. Each query `[row1, col1, row2, col2]` adds 1 to every cell of that rectangle. Return the grid.

**Example:** `n = 3`, `queries = [[1,1,2,2],[0,0,1,1]]` gives `[[1,1,0],[1,2,1],[0,1,1]]`.

**Pattern:** 2D difference array

**How to recognize it:** Range additions on a grid, and the grid is read only at the end.

**Brute force:** Increment every cell of every rectangle. O(q * n^2), about 2.5 * 10^9. Doing a 1D difference array in each row gives O(qn + n^2).

**Key idea:** Four corner marks per query (section 5). Then a running total along every row, and after that down every column.

**Dry run:** on the example. The grid of marks is 4 x 4.

```text
marks after both     after the row pass     after the column pass
 1  0 -1  0           1  1  0  0             1  1  0  0
 0  1  0 -1           0  1  1  0             1  2  1  0
-1  0  1  0          -1 -1  0  0             0  1  1  0
 0 -1  0  1           0 -1 -1  0             0  0  0  0
```

The top left 3 x 3 part of the last grid is the answer.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<vector<int>> rangeAddQueries(int n, vector<vector<int>>& queries) {
        vector<vector<int>> grid(n + 1, vector<int>(n + 1, 0));
        for (const auto& q : queries) {
            grid[q[0]][q[1]]++;
            grid[q[0]][q[3] + 1]--;
            grid[q[2] + 1][q[1]]--;
            grid[q[2] + 1][q[3] + 1]++;
        }
        for (int r = 0; r < n; r++)
            for (int c = 1; c < n; c++) grid[r][c] += grid[r][c - 1];  // along rows
        for (int r = 1; r < n; r++)
            for (int c = 0; c < n; c++) grid[r][c] += grid[r - 1][c];  // down columns
        grid.pop_back();
        for (auto& row : grid) row.pop_back();
        return grid;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> a = {{1, 1, 2, 2}, {0, 0, 1, 1}};
    assert((solution.rangeAddQueries(3, a) == vector<vector<int>>{{1, 1, 0}, {1, 2, 1}, {0, 1, 1}}));
    vector<vector<int>> one = {{0, 0, 0, 0}, {0, 0, 0, 0}};
    assert((solution.rangeAddQueries(1, one) == vector<vector<int>>{{2}}));
    vector<vector<int>> corner = {{1, 1, 1, 1}};
    assert((solution.rangeAddQueries(2, corner) == vector<vector<int>>{{0, 0}, {0, 1}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(q + n^2) time. O(n) extra space besides the n x n result, for the extra row and column.

### P8. Meeting Rooms II ([LeetCode 253](https://leetcode.com/problems/meeting-rooms-ii/), Medium, Premium)

**Problem:** Given meetings `[start, end]` with `start < end`, return the fewest rooms that can hold them all. A meeting that ends at time t frees its room for one that starts at t.

**Example:** `[[0,30],[5,10],[15,20]]` gives `2`: the long meeting overlaps each short one.

**Pattern:** Sweep line

**How to recognize it:** Intervals on a time line, and "minimum number of rooms" asks how many things happen **at once**. Times go up to 10^6, and only the endpoints matter.

**Brute force:** For each start time, count the meetings running then. O(n^2).

**Key idea:** The answer is the **peak** number of running meetings. You need at least that many, because at the peak moment each meeting needs its own room. That many is enough: give rooms out in start order. When a meeting finds all k rooms busy, k + 1 meetings are running, so the peak is at least k + 1.

**Dry run:** on the example, with events sorted.

| Event | (0, +1) | (5, +1) | (10, -1) | (15, +1) | (20, -1) | (30, -1) |
|---|---|---|---|---|---|---|
| Running | 1 | 2 | 1 | 2 | 1 | 0 |
| Peak | 1 | 2 | 2 | 2 | 2 | 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minMeetingRooms(vector<vector<int>>& intervals) {
        vector<pair<int, int>> events;
        for (const auto& meeting : intervals) {
            events.push_back({meeting[0], +1});
            events.push_back({meeting[1], -1});
        }
        sort(events.begin(), events.end());  // at equal times the end (-1) comes first
        int running = 0, rooms = 0;
        for (auto [time, change] : events) {
            running += change;
            rooms = max(rooms, running);
        }
        return rooms;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> a = {{0, 30}, {5, 10}, {15, 20}};
    assert(solution.minMeetingRooms(a) == 2);
    vector<vector<int>> apart = {{7, 10}, {2, 4}};
    assert(solution.minMeetingRooms(apart) == 1);
    vector<vector<int>> touch = {{1, 5}, {5, 10}};
    assert(solution.minMeetingRooms(touch) == 1);
    vector<vector<int>> same = {{1, 2}, {1, 2}, {1, 2}};
    assert(solution.minMeetingRooms(same) == 3);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for the sort. O(n) space for the events.

**Follow-up:** "Say which room each meeting gets." Sort by start and keep a min-heap of `(end time, room)`. Reuse the room on top if its end is `<=` the new start. Otherwise open a new room.

### P9. Divide Intervals Into Minimum Number of Groups ([LeetCode 2406](https://leetcode.com/problems/divide-intervals-into-minimum-number-of-groups/), Medium)

**Problem:** Split inclusive intervals into the fewest groups so that no two intervals in a group share a number.

**Example:** `[[5,10],[6,8],[1,5],[2,3],[1,10]]` gives `3`.

**Pattern:** Sweep line, Sorting

**How to recognize it:** A "group" is a room from P8, so the answer is the peak overlap. The change: intervals are **closed**, so `[1,5]` and `[5,8]` intersect.

**Brute force:** Put each interval, in start order, into the first group that fits, checking every member. O(n^2).

**Key idea:** Sort the starts and the ends **separately**. Walk the starts. `ends[freed]` is the earliest end not used yet. If it is **strictly** smaller than the start, one group is free: reuse it. Otherwise open a group. An end that is not used yet stays available, because later starts are never smaller.

**Dry run:** starts `1,1,2,5,6` and ends `3,5,8,10,10`.

| Start | `ends[freed]` | Smaller than start? | Groups |
|---|---|---|---|
| 1 | 3 | no, open | 1 |
| 1 | 3 | no, open | 2 |
| 2 | 3 | no, open | 3 |
| 5 | 3 | yes, reuse | 3 |
| 6 | 5 | yes, reuse | 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minGroups(vector<vector<int>>& intervals) {
        vector<int> starts, ends;
        for (const auto& interval : intervals) {
            starts.push_back(interval[0]);
            ends.push_back(interval[1]);
        }
        sort(starts.begin(), starts.end());
        sort(ends.begin(), ends.end());
        int groups = 0, freed = 0;
        for (int start : starts) {
            if (ends[freed] < start) freed++;  // "<": touching intervals still intersect
            else groups++;
        }
        return groups;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> a = {{5, 10}, {6, 8}, {1, 5}, {2, 3}, {1, 10}};
    assert(solution.minGroups(a) == 3);
    vector<vector<int>> apart = {{1, 3}, {5, 6}, {8, 10}, {11, 13}};
    assert(solution.minGroups(apart) == 1);
    vector<vector<int>> touch = {{1, 5}, {5, 8}};
    assert(solution.minGroups(touch) == 2);
    vector<vector<int>> point = {{4, 4}};
    assert(solution.minGroups(point) == 1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for the two sorts. O(n) space.

### P10. Number of Disc Intersections (Classic, Medium)

**Problem:** Disc i has its center at point i on a line and radius `radius[i] >= 0`. Count the pairs of discs that intersect or touch.

**Example:** `radius = [1,5,2,1,4,0]` gives `11`.

**Pattern:** Sweep line, Pair counting

**How to recognize it:** On a line, disc i is the closed interval `[i - radius[i], i + radius[i]]`. You must count **intersecting pairs**, not the peak.

**Brute force:** Test every pair. O(n^2).

**Key idea:** Count each pair when the interval that starts later (in sorted order) begins. It meets every earlier interval that has not ended. If i intervals started before it and `finished` of them ended **before** its start, it adds `i - finished` pairs. An interval that ended before this start also started before it, so the subtraction is right.

**Dry run:** the intervals are `[-1,1]`, `[-4,6]`, `[0,4]`, `[2,4]`, `[0,8]`, `[5,5]`. Sorted starts: `-4,-1,0,0,2,5`. Sorted ends: `1,4,4,5,6,8`.

| i | Start | Ends before it (`finished`) | Adds `i - finished` | Total |
|---|---|---|---|---|
| 0 | -4 | 0 | 0 | 0 |
| 1 | -1 | 0 | 1 | 1 |
| 2 | 0 | 0 | 2 | 3 |
| 3 | 0 | 0 | 3 | 6 |
| 4 | 2 | 1 | 3 | 9 |
| 5 | 5 | 3 | 2 | 11 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long countDiscIntersections(const vector<int>& radius) {
    int n = radius.size();
    vector<long long> starts(n), ends(n);  // i + radius[i] can pass the int limit
    for (int i = 0; i < n; i++) {
        starts[i] = (long long)i - radius[i];
        ends[i] = (long long)i + radius[i];
    }
    sort(starts.begin(), starts.end());
    sort(ends.begin(), ends.end());
    long long pairCount = 0;
    int finished = 0;
    for (int i = 0; i < n; i++) {
        // At most i ends are below starts[i], so finished never passes i.
        while (ends[finished] < starts[i]) finished++;
        pairCount += i - finished;
    }
    return pairCount;
}

int main() {
    assert(countDiscIntersections({1, 5, 2, 1, 4, 0}) == 11);
    assert(countDiscIntersections({}) == 0);
    assert(countDiscIntersections({1, 0}) == 1);  // touching counts
    assert(countDiscIntersections({0, 0}) == 0);
    assert(countDiscIntersections({INT_MAX, INT_MAX, INT_MAX}) == 3);
    // all discs meet: more pairs than an int holds
    assert(countDiscIntersections(vector<int>(70000, 100000)) == 2449965000LL);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for the sorts, then O(n) for the walk. O(n) space.

### P11. My Calendar II ([LeetCode 731](https://leetcode.com/problems/my-calendar-ii/), Medium)

**Problem:** Design `book(start, end)` for half-open events `[start, end)`. Accept the event unless some moment would then be inside **three** events. A rejected event is not added. Times go up to 10^9, with at most 1000 calls.

**Example:** `book(10,20)`, `(50,60)`, `(10,40)`, `(5,15)`, `(5,10)`, `(25,55)` give `true, true, true, false, true, true`.

**Pattern:** Sweep line, Design: data structure

**How to recognize it:** Intervals arrive one by one, times are huge, and the rule limits how many overlap.

**Brute force:** For every pair of booked events that overlap, check whether the new event meets their common part. O(n^2) per call.

**Key idea:** A `map` from time to change. Add the event, walk the map, and **undo** the two marks if the running total reaches 3.

**Dry run:** the map after each call.

| Call | Map that is tested | Highest total | Result |
|---|---|---|---|
| (10,20) | `10:+1 20:-1` | 1 | true |
| (50,60) | `10:+1 20:-1 50:+1 60:-1` | 1 | true |
| (10,40) | `10:+2 20:-1 40:-1 50:+1 60:-1` | 2 | true |
| (5,15) | `5:+1 10:+2 15:-1 20:-1 40:-1 50:+1 60:-1` | 3 | false, undo |
| (5,10) | `5:+1 10:+1 20:-1 40:-1 50:+1 60:-1` | 2 | true |
| (25,55) | `5:+1 10:+1 20:-1 25:+1 40:-1 50:+1 55:-1 60:-1` | 2 | true |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class MyCalendarTwo {
    map<int, int> change;  // time -> change in the number of events

    void mark(int time, int delta) {
        if ((change[time] += delta) == 0) change.erase(time);  // keep the map small
    }
    bool hasTriple() const {
        int active = 0;
        for (auto [time, delta] : change) {
            active += delta;
            if (active >= 3) return true;
        }
        return false;
    }
public:
    bool book(int startTime, int endTime) {
        mark(startTime, +1);
        mark(endTime, -1);
        if (!hasTriple()) return true;
        mark(startTime, -1);  // a rejected event must leave no trace
        mark(endTime, +1);
        return false;
    }
};

int main() {
    MyCalendarTwo calendar;
    assert(calendar.book(10, 20));
    assert(calendar.book(50, 60));
    assert(calendar.book(10, 40));
    assert(!calendar.book(5, 15));
    assert(calendar.book(5, 10));  // time 10 itself is not included
    assert(calendar.book(25, 55));

    MyCalendarTwo touching;
    assert(touching.book(1, 2) && touching.book(1, 2));
    assert(!touching.book(1, 2));
    assert(touching.book(2, 3) && touching.book(0, 1));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time per call, because the walk visits at most 2n keys, so O(n^2) for n calls. O(n) space.

### P12. My Calendar III ([LeetCode 732](https://leetcode.com/problems/my-calendar-iii/), Hard)

**Problem:** Each `book(start, end)` adds a half-open event, always. Return the largest number of events that share a moment so far. At most 400 calls.

**Example:** `(10,20)`, `(50,60)`, `(10,40)`, `(5,15)`, `(5,10)`, `(25,55)` return `1, 1, 2, 3, 3, 3`.

**Pattern:** Sweep line, Design: data structure

**How to recognize it:** "Maximum k-booking" is the peak overlap of P8, asked again after every insertion.

**Brute force:** After each call, test every start time against every event. O(n^2) per call.

**Key idea:** The same map as P11, without the undo. The answer is the highest running total of one walk.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class MyCalendarThree {
    map<int, int> change;
public:
    int book(int startTime, int endTime) {
        change[startTime]++;
        change[endTime]--;
        int active = 0, peak = 0;
        for (auto [time, delta] : change) {
            active += delta;
            peak = max(peak, active);
        }
        return peak;
    }
};

int main() {
    MyCalendarThree calendar;
    assert(calendar.book(10, 20) == 1);
    assert(calendar.book(50, 60) == 1);
    assert(calendar.book(10, 40) == 2);
    assert(calendar.book(5, 15) == 3);
    assert(calendar.book(5, 10) == 3);
    assert(calendar.book(25, 55) == 3);
    MyCalendarThree touching;
    assert(touching.book(0, 1000000000) == 1);
    assert(touching.book(1000000000, 1000000001) == 1);  // they only touch
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time per call and O(n^2) in total, which is small for 400 calls. O(n) space.

**Follow-up:** "There are 10^5 calls." Use a [lazy segment tree](../12-advanced-data-structures/02-segment-tree-lazy-propagation.md) that creates nodes on demand, with range add and global maximum. Each call is then O(log C), where C is the range of times.

### P13. Number of Flowers in Full Bloom ([LeetCode 2251](https://leetcode.com/problems/number-of-flowers-in-full-bloom/), Hard)

**Problem:** Flower i blooms from `start` to `end`, both included. For each arrival time in `people`, return how many flowers are in bloom. Times go up to 10^9.

**Example:** `flowers = [[1,6],[3,7],[9,12],[4,13]]`, `people = [2,3,7,11]` gives `[1,2,2,2]`.

**Pattern:** Sweep line, Binary search on index

**How to recognize it:** "How many intervals contain t", for many values of t. The times are too large for an array.

**Brute force:** For each person, test every flower. O(nm) for n flowers and m people, up to 2.5 * 10^9.

**Key idea:** In bloom at t = (flowers that **started**, `start <= t`) minus (flowers that **finished**, `end < t`). Every finished flower has also started, so the subtraction is exact. Each number is a binary search in a sorted array. You never need to know which start belongs to which end.

**Dry run:** starts `1,3,4,9` and ends `6,7,12,13`.

| t | Starts `<= t` | Ends `< t` | In bloom |
|---|---|---|---|
| 2 | 1 | 0 | 1 |
| 3 | 2 | 0 | 2 |
| 7 | 3 | 1 | 2 |
| 11 | 4 | 2 | 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> fullBloomFlowers(vector<vector<int>>& flowers, vector<int>& people) {
        vector<int> starts, ends;
        for (const auto& flower : flowers) {
            starts.push_back(flower[0]);
            ends.push_back(flower[1]);
        }
        sort(starts.begin(), starts.end());
        sort(ends.begin(), ends.end());
        vector<int> answer;
        for (int time : people) {
            int started = upper_bound(starts.begin(), starts.end(), time) - starts.begin();  // <=
            int finished = lower_bound(ends.begin(), ends.end(), time) - ends.begin();       // <
            answer.push_back(started - finished);
        }
        return answer;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> a = {{1, 6}, {3, 7}, {9, 12}, {4, 13}};
    vector<int> arrivals = {2, 3, 7, 11};
    assert((solution.fullBloomFlowers(a, arrivals) == vector<int>{1, 2, 2, 2}));
    vector<vector<int>> point = {{5, 5}};
    vector<int> around = {4, 5, 6};
    assert((solution.fullBloomFlowers(point, around) == vector<int>{0, 1, 0}));
    vector<vector<int>> b = {{1, 10}, {3, 3}};
    vector<int> unsorted = {3, 3, 2};  // answers keep the order of people
    assert((solution.fullBloomFlowers(b, unsorted) == vector<int>{2, 2, 1}));
    cout << "All tests passed\n";
}
```

**Complexity:** O((n + m) log n) time: sorting, then two searches per person. O(n) space besides the answer.

**Follow-up:** "Do it with one sweep." Sort the people too, move two pointers through starts and ends, and write each answer at the person's original index. This is [offline query processing](20-offline-query-processing.md).

### P14. Minimum Number of K Consecutive Bit Flips ([LeetCode 995](https://leetcode.com/problems/minimum-number-of-k-consecutive-bit-flips/), Hard)

**Problem:** One flip inverts all bits of a subarray of length exactly `k`. Return the fewest flips that make every bit of `nums` a 1, or -1 if it is impossible.

**Example:** `nums = [0,0,0,1,0,1,1,0]`, `k = 3` gives `3`: flip the subarrays that start at 0, 4 and 5.

**Pattern:** Greedy, Difference array

**How to recognize it:** An operation on **k consecutive** items, the whole array must reach one target, and you want the **minimum**. The order of flips does not matter, and doing the same flip twice cancels. So you only choose a set of start positions.

**Brute force:** Scan left to right and, at each 0, invert k bits one by one. O(nk), up to about 2.5 * 10^9 when k is near n / 2.

**Key idea:** The leftmost 0 can only be fixed by a flip that **starts** there, so every choice is forced (section 6). Instead of inverting k bits, count the flips that still cover position i. Its current bit is `(nums[i] + active) % 2`.

**Dry run:** on the example.

| i | `nums[i]` | Flips that expire here | active before | Current bit | Action | active after |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | flip, ends at 3 | 1 |
| 1 | 0 | 0 | 1 | 1 | none | 1 |
| 2 | 0 | 0 | 1 | 1 | none | 1 |
| 3 | 1 | 1 | 0 | 1 | none | 0 |
| 4 | 0 | 0 | 0 | 0 | flip, ends at 7 | 1 |
| 5 | 1 | 0 | 1 | 0 | flip, ends at 8 | 2 |
| 6 | 1 | 0 | 2 | 1 | none | 2 |
| 7 | 0 | 1 | 1 | 1 | none | 1 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minKBitFlips(vector<int>& nums, int k) {
        int n = nums.size();
        vector<int> expires(n + 1, 0);  // flips that stop covering at this index
        int active = 0, flips = 0;
        for (int i = 0; i < n; i++) {
            active -= expires[i];
            if ((nums[i] + active) % 2 == 0) {  // the bit is 0 right now
                if (i + k > n) return -1;       // no flip can start here
                active++;
                expires[i + k]++;
                flips++;
            }
        }
        return flips;
    }
};

int main() {
    Solution solution;
    vector<int> a = {0, 0, 0, 1, 0, 1, 1, 0};
    assert(solution.minKBitFlips(a, 3) == 3);
    vector<int> b = {0, 1, 0};
    assert(solution.minKBitFlips(b, 1) == 2);
    vector<int> impossible = {1, 1, 0};
    assert(solution.minKBitFlips(impossible, 2) == -1);
    vector<int> whole = {0, 0, 0};
    assert(solution.minKBitFlips(whole, 3) == 1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one step of constant work per index. O(n) space.

**Follow-up:** "Use O(1) extra space." Add 2 to `nums[i]` to record that a flip started there. At index i, if `i >= k` and `nums[i - k] > 1`, one flip expires. This changes the input, so ask first.

### P15. The Skyline Problem ([LeetCode 218](https://leetcode.com/problems/the-skyline-problem/), Hard)

**Problem:** Each building is `[left, right, height]` with `left < right` and `height >= 1`. Return the outline as points `[x, y]`, from left to right, where the height of the outline **changes** to y.

**Example:** `[[1,5,3],[2,4,6],[4,7,3]]` gives `[[1,3],[2,6],[4,3],[7,0]]`.

```text
6 |     ########
5 |     ########
4 |     ########
3 | ########################
2 | ########################
1 | ########################
  +--------------------------
    1   2   3   4   5   6   7
```

**Pattern:** Sweep line, Ordered set

**How to recognize it:** "Outline" or "tallest at each x" over many intervals. The outline changes only at building edges. A maximum cannot be undone by subtracting, so a counter is not enough.

**Brute force:** For each edge x, scan all buildings for the tallest one covering it. O(n^2).

**Key idea:** Sweep the x coordinates and keep the heights of the active buildings in a `multiset` (a sorted collection that allows equal values). A left edge inserts a height, and a right edge removes **one copy** of it. After **all** events at the same x, read the largest height. If it differs from the previous one, record a point.

**Dry run:** the set starts as `{0}`, which is the ground.

| x | Events | Heights after | Tallest | Point added |
|---|---|---|---|---|
| 1 | add 3 | `{0, 3}` | 3 | `[1,3]` |
| 2 | add 6 | `{0, 3, 6}` | 6 | `[2,6]` |
| 4 | remove 6, add 3 | `{0, 3, 3}` | 3 | `[4,3]` |
| 5 | remove 3 | `{0, 3}` | 3 | none |
| 7 | remove 3 | `{0}` | 0 | `[7,0]` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<vector<int>> getSkyline(vector<vector<int>>& buildings) {
        vector<pair<int, int>> events;  // (x, +height) at a left edge, (x, -height) at a right edge
        for (const auto& b : buildings) {
            events.push_back({b[0], b[2]});
            events.push_back({b[1], -b[2]});
        }
        sort(events.begin(), events.end());

        multiset<int> heights = {0};  // the ground never leaves
        vector<vector<int>> points;
        int previous = 0, i = 0, count = events.size();
        while (i < count) {
            int x = events[i].first;
            for (; i < count && events[i].first == x; i++) {  // the whole batch at this x
                int h = events[i].second;
                if (h > 0) heights.insert(h);
                else heights.erase(heights.find(-h));  // erase(-h) would remove every copy
            }
            int tallest = *heights.rbegin();
            if (tallest != previous) {
                points.push_back({x, tallest});
                previous = tallest;
            }
        }
        return points;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> a = {{1, 5, 3}, {2, 4, 6}, {4, 7, 3}};
    assert((solution.getSkyline(a) == vector<vector<int>>{{1, 3}, {2, 6}, {4, 3}, {7, 0}}));
    vector<vector<int>> touching = {{0, 2, 3}, {2, 5, 3}};
    assert((solution.getSkyline(touching) == vector<vector<int>>{{0, 3}, {5, 0}}));
    vector<vector<int>> twins = {{1, 3, 4}, {1, 3, 4}};
    assert((solution.getSkyline(twins) == vector<vector<int>>{{1, 4}, {3, 0}}));
    vector<vector<int>> huge = {{0, INT_MAX, INT_MAX}};
    assert((solution.getSkyline(huge) == vector<vector<int>>{{0, INT_MAX}, {INT_MAX, 0}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time: 2n events are sorted, and each does O(log n) work in the set. O(n) space.

**Follow-up:** "Use a `priority_queue` instead." It cannot remove from the middle. Push `(height, right)`, and pop the top while its `right <= x`. This is called **lazy deletion**.

### P16. Stamping the Grid ([LeetCode 2132](https://leetcode.com/problems/stamping-the-grid/), Hard)

**Problem:** In a grid, 0 is empty and 1 is occupied. Stamps of a fixed height and width may overlap, but must stay inside the grid, never cover an occupied cell, and may not rotate. Can they cover every empty cell?

**Example:** `grid = [[0,0,0,1],[0,0,0,0],[1,0,0,0]]` with a 2 x 2 stamp gives `true`.

**Pattern:** 2D difference array, Prefix sum

**How to recognize it:** Two questions on rectangles. "Is this rectangle free?" is a rectangle **sum**. "Which cells get covered?" is many rectangle **updates**. The limit is on `m * n` (2 * 10^5), so you need about linear time.

**Brute force:** For every position, check and paint the whole stamp. O(mn * h * w).

**Key idea:** Overlap is free, so place a stamp **everywhere it fits**. An empty cell that stays uncovered cannot be covered by any choice. Use a 2D prefix sum to test a position in O(1), and a 2D difference array to paint it in O(1).

**Dry run:** `#` is occupied. The stamp fits with its top left corner at (0,0), (0,1), (1,1) and (1,2).

```text
grid          stamps over each cell
. . . #        1 2 1 0
. . . .        1 3 3 1
# . . .        0 1 2 1
```

Every empty cell has a count above 0.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool possibleToStamp(vector<vector<int>>& grid, int stampHeight, int stampWidth) {
        int rows = grid.size(), cols = grid[0].size();
        // filled[r][c] = occupied cells in the first r rows and first c columns
        vector<vector<int>> filled(rows + 1, vector<int>(cols + 1, 0));
        for (int r = 0; r < rows; r++)
            for (int c = 0; c < cols; c++)
                filled[r + 1][c + 1] = filled[r][c + 1] + filled[r + 1][c] - filled[r][c] + grid[r][c];

        vector<vector<int>> cover(rows + 1, vector<int>(cols + 1, 0));  // difference array
        for (int top = 0; top + stampHeight <= rows; top++) {
            for (int left = 0; left + stampWidth <= cols; left++) {
                int bottom = top + stampHeight, right = left + stampWidth;  // one past the stamp
                int occupied = filled[bottom][right] - filled[top][right]
                             - filled[bottom][left] + filled[top][left];
                if (occupied != 0) continue;
                cover[top][left]++;
                cover[top][right]--;
                cover[bottom][left]--;
                cover[bottom][right]++;
            }
        }
        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {  // marks become counts, in reading order
                if (r > 0) cover[r][c] += cover[r - 1][c];
                if (c > 0) cover[r][c] += cover[r][c - 1];
                if (r > 0 && c > 0) cover[r][c] -= cover[r - 1][c - 1];
                if (grid[r][c] == 0 && cover[r][c] == 0) return false;
            }
        }
        return true;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> a = {{0, 0, 0, 1}, {0, 0, 0, 0}, {1, 0, 0, 0}};
    assert(solution.possibleToStamp(a, 2, 2));
    vector<vector<int>> diagonal = {{1, 0, 0, 0}, {0, 1, 0, 0}, {0, 0, 1, 0}, {0, 0, 0, 1}};
    assert(!solution.possibleToStamp(diagonal, 2, 2));
    vector<vector<int>> full = {{1}}, empty = {{0}};
    assert(solution.possibleToStamp(full, 5, 5));  // nothing needs to be covered
    assert(!solution.possibleToStamp(empty, 2, 2));  // the stamp does not fit
    cout << "All tests passed\n";
}
```

**Complexity:** O(mn) time, with a constant amount of work per cell and per stamp position. O(mn + m + n) space for the two helper grids.

## Common pitfalls

1. **The end mark in the wrong cell.** `diff[r] -= v` stops the effect one position early when `r` is included. For `[l, r]` use `diff[r + 1]`. For half-open `[l, r)` use `diff[r]`.
2. **No extra slot.** With `vector<int> diff(n)`, the write to `diff[n]` is outside the array. Use size `n + 1`.
3. **Wrong tie order.** For closed intervals, sorting `(end, -1)` before `(start, +1)` at the same point misses the overlap. Use `end + 1`, or put starts first.
4. **Overflow.** Many large updates pass the `int` limit, and so can `end + 1` or `i + radius`. Convert to `long long` **before** the addition: `(long long)i + radius[i]`.
5. **`multiset::erase(value)`.** It removes every copy. Use `erase(find(value))`.
6. **Reading in the middle of a batch.** In the skyline, reading the maximum before all events at x are handled creates extra points. Handle the batch, then read once.
7. **A missing corner in 2D.** Without `+v` at `(r2 + 1, c2 + 1)`, the area below and to the right ends at `-v`.

## Practice list

- [ ] [Shifting Letters](https://leetcode.com/problems/shifting-letters/) (LeetCode 848, Medium): every shift is a prefix, so one pass from the right is enough.
- [ ] [Zero Array Transformation I](https://leetcode.com/problems/zero-array-transformation-i/) (LeetCode 3355, Medium): compare the cover count of each index with its value.
- [ ] [Maximum Sum Obtained of Any Permutation](https://leetcode.com/problems/maximum-sum-obtained-of-any-permutation/) (LeetCode 1589, Medium): give the largest numbers to the most requested indexes.
- [ ] [Minimum Moves to Make Array Complementary](https://leetcode.com/problems/minimum-moves-to-make-array-complementary/) (LeetCode 1674, Medium): section 8, now without looking.
- [ ] [Describe the Painting](https://leetcode.com/problems/describe-the-painting/) (LeetCode 1943, Medium): a map of changes, and cut at every endpoint.
- [ ] [Apply Operations to Make All Array Elements Equal to Zero](https://leetcode.com/problems/apply-operations-to-make-all-array-elements-equal-to-zero/) (LeetCode 2772, Medium): the forced greedy of section 6.
- [ ] [Jump Game VII](https://leetcode.com/problems/jump-game-vii/) (LeetCode 1871, Medium): each reachable index adds 1 to a range of later indexes.
- [ ] [Zero Array Transformation II](https://leetcode.com/problems/zero-array-transformation-ii/) (LeetCode 3356, Medium): binary search how many queries you need.
- [ ] [Minimum Number of Increments on Subarrays to Form a Target Array](https://leetcode.com/problems/minimum-number-of-increments-on-subarrays-to-form-a-target-array/) (LeetCode 1526, Hard): add up the rises.
- [ ] [Smallest Rotation with Highest Score](https://leetcode.com/problems/smallest-rotation-with-highest-score/) (LeetCode 798, Hard): for each element, find the range of rotations where it scores.
- [ ] [Maximize the Minimum Powered City](https://leetcode.com/problems/maximize-the-minimum-powered-city/) (LeetCode 2528, Hard): binary search the answer, then place stations greedily.
- [ ] [Minimize the Total Price of the Trips](https://leetcode.com/problems/minimize-the-total-price-of-the-trips/) (LeetCode 2646, Hard): count node visits, then use tree DP to pick the halved nodes.

## Interview questions

<details>
<summary><strong>Q1. What is a difference array, and what do you give up with it?</strong></summary>

It stores the change from each position to the next, so a prefix sum gives the real values back. A range addition changes only two cells, so it costs O(1). The price is that reading a value needs a running total, which is O(n). It fits when all updates come before the reads.

</details>

<details>
<summary><strong>Q2. A start and an end have the same coordinate. Which do you process first?</strong></summary>

It depends on whether the two intervals overlap at that point. With half-open intervals they do not, so I process the end first. With closed intervals they do, so I process the start first, or for integers I move the end to `end + 1`. I would confirm this with the interviewer before coding.

</details>

<details>
<summary><strong>Q3. Why does the number of rooms equal the peak overlap?</strong></summary>

At the peak moment all those meetings need different rooms, so no fewer rooms can work. And if I assign rooms in start order, I open a new room only when every room is busy at that start time. Then that many meetings plus the new one are running together, so the room count never passes the peak.

</details>

<details>
<summary><strong>Q4. Updates and queries arrive mixed. What changes?</strong></summary>

A plain difference array would need an O(n) rebuild per query. A Fenwick tree over the differences does a range addition and a point query in O(log n) each. For range sums too, two Fenwick trees work. For range maximums, I would use a lazy segment tree.

</details>

<details>
<summary><strong>Q5. In the k-flips problem, why is the greedy answer the minimum?</strong></summary>

Flips can be done in any order, and doing one twice cancels, so a solution is a set of start positions. Position 0 is covered only by the flip that starts at 0, so that choice is forced. After that, position 1 has only one undecided flip, and so on. So at most one set works, and the greedy finds it.

</details>
