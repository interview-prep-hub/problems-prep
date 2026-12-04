# Segment Tree

> **Level:** Advanced · **Priority:** T2 · **Time:** 180 min · **Read first:** [Prefix sums](../05-core-patterns/06-prefix-sums.md), [Recursion from zero](../06-recursion-backtracking-greedy/01-recursion-from-zero.md) · **Next:** [Segment tree with lazy propagation](02-segment-tree-lazy-propagation.md)

A segment tree answers questions about any range of an array, such as its sum or minimum, while the array keeps changing. Both a change and a question cost O(log n).

## Quick revision

- Each node stores a **summary** of one range of positions. The root covers the whole array, a leaf covers one position, and two children split their parent.
- **Build** is O(n). **Point update** (change one position) and **range query** are O(log n). Space is O(n).
- A query meets a node **outside** the range (ignore), **inside** it (use the summary) or **partly inside** (ask both children).
- An update changes one leaf, then recomputes the nodes above it.
- The **combine** rule builds a parent from two children. The **identity** changes nothing: 0 for sum and gcd, a huge number for min.
- If order matters, combine **left part, then right part**.
- Recursive: root 1, children `2i` and `2i + 1`, size `4n`. Bottom-up: leaves at `n` to `2n - 1`, size `2n`.
- **Descending** from the root finds the first position with a property, or the k-th smallest value.
- A **tree on values** uses the value as the position and stores counts.
- **Coordinate compression** replaces huge values by their ranks.
- Only sums with updates? A [Fenwick tree](03-fenwick-tree.md) is shorter. No updates? Use [prefix sums](../05-core-patterns/06-prefix-sums.md) or a [sparse table](04-sparse-table-and-rmq.md).

## How to recognize it

Ask these four questions. If all four answers are yes, think of a segment tree.

1. Do you answer many questions about **ranges** of positions or of values?
2. Do the values **change** between questions, or do you need a search that simpler tools cannot do, such as "first position with a value of at least x"?
3. Can you build the answer for a range from small summaries of its two halves?
4. Are there so many operations (say 100,000 on 100,000 elements) that O(n) for each one is too slow?

| Words in the problem | What they tell you |
|---|---|
| "update the value at index i" and "sum of elements between left and right" | Sum tree with point updates |
| "minimum", "maximum" or "gcd" of a range, with changes | The same tree with another combine rule |
| "longest run", "best subarray" inside a queried range, with changes | Each node stores a small struct |
| "the first (leftmost) shelf, row or server that can hold x" | Max tree, then descend |
| "how many earlier elements are smaller" | Tree on values that stores counts |
| "k-th smallest of the numbers seen so far" | Tree on values, then descend by counts |
| values or positions "up to 10^9", but only about 10^5 of them | Coordinate compression first |
| "longest increasing subsequence where neighbors differ by at most k" | Tree on values that stores the best length |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Range sums and the array never changes | [Prefix sums](../05-core-patterns/06-prefix-sums.md) | O(1) for each query with much less code. |
| Range min, max or gcd and no changes | [Sparse table](04-sparse-table-and-rmq.md) | One combine for each query, after an O(n log n) build. |
| Only point updates and range sums or counts | [Fenwick tree](03-fenwick-tree.md) | Same O(log n), less memory, a few lines of code. |
| All range changes come first, all reading comes after | [Difference array](../05-core-patterns/07-difference-array-and-sweep-line.md) | No query happens between the changes. |
| "add v to every element from l to r", mixed with queries | [Lazy propagation](02-segment-tree-lazy-propagation.md) | One point update for each element is too slow. |
| Maximum of every window of fixed size | [Monotonic queue](../05-core-patterns/13-monotonic-queue.md) | The ranges only slide forward, so O(n) in total is possible. |
| "number of distinct values" or "most frequent value" in any range | [Mo's algorithm](05-sqrt-decomposition-and-mos-algorithm.md), if all queries are known in advance | Two small child summaries cannot be combined into the answer. |

## 1. The idea in plain English

Two kinds of request arrive in any order.

```text
index   0  1  2  3  4
a     = 5  2  8  6  3

sum(1, 3)   -> 2 + 8 + 6 = 16
set(2, 1)   -> a becomes 5 2 1 6 3
sum(1, 3)   -> 2 + 1 + 6 = 9
```

**Why prefix sums fail here.** Entry `i` of the prefix array `[0, 5, 7, 15, 21, 24]` is the sum of the first `i` values. It answers a sum with one subtraction. But `set(2, 1)` changes every prefix value after index 2. One update costs O(n). A plain array has the opposite problem: the update is O(1), but a sum is O(n).

| Method | Update one value | Sum of a range |
|---|---|---|
| Plain array | O(1) | O(n) |
| Prefix sums | O(n) | O(1) |
| Segment tree | O(log n) | O(log n) |

**The analogy.** In a company, each team lead keeps the sales total of the team, and each manager keeps the total of the teams. When one sale changes, only the people **above** that salesperson update. For a big total, you ask a few leads, not everyone.

## 2. The tree of ranges

The root covers `[0..4]`. Every node with two or more positions splits at `mid = (low + high) / 2`. The left child gets `[low..mid]` and the right child gets `[mid+1..high]`.

```text
                      1: [0..4] = 24
                    /                \
          2: [0..2] = 15           3: [3..4] = 9
          /            \             /          \
   4: [0..1] = 7   5: [2] = 8   6: [3] = 6   7: [4] = 3
    /        \
8: [0] = 5  9: [1] = 2
```

The number before the colon is the **node number**. The root is 1. The children of node `i` are `2i` and `2i + 1`. So the tree is a plain array, with no pointers.

- A tree over n positions has n leaves, n - 1 other nodes and about log2(n) levels.
- Node numbers can have gaps. For n = 6, numbers 10 and 11 are never used. An array of `4n` slots is always enough.

## 3. Build, query and update by hand

**Build.** Fill the leaves from the array. Then each parent is the sum of its two children. The recursion fills nodes in the order 8, 9, 4 (5 + 2 = 7), 5, 2 (7 + 8 = 15), 6, 7, 3 (6 + 3 = 9), 1 (15 + 9 = 24). Each node is computed once, so the build is O(n).

**Query `sum(1, 3)`.** Start at the root and compare each node's range with `[1..3]`. A node that is partly inside asks both children.

| Step | Node | Range | Compared with [1..3] | Gives |
|---|---|---|---|---|
| 1 | 1 | [0..4] | partly inside | |
| 2 | 2 | [0..2] | partly inside | |
| 3 | 4 | [0..1] | partly inside | |
| 4 | 8 | [0] | outside | 0 |
| 5 | 9 | [1] | inside | 2 |
| 6 | 5 | [2] | inside | 8 |
| 7 | 3 | [3..4] | partly inside | |
| 8 | 6 | [3] | inside | 6 |
| 9 | 7 | [4] | outside | 0 |

The total is 2 + 8 + 6 = 16.

**Why a query is O(log n).** A node is partly inside only if one of the two ends of the query cuts through its range. Nodes on one level do not overlap. So each level has at most 2 such nodes. Only they call their children, so at most 4 nodes are visited on each level.

**Update `set(2, 1)`.** Only the nodes whose range contains index 2 can change. They form one path.

| Step | Node | Range | Old | New | Reason |
|---|---|---|---|---|---|
| 1 | 5 | [2] | 8 | 1 | the leaf itself |
| 2 | 2 | [0..2] | 15 | 8 | node 4 + node 5 = 7 + 1 |
| 3 | 1 | [0..4] | 24 | 17 | node 2 + node 3 = 8 + 9 |

## 4. Full implementation: recursive

The recursion is O(log n) deep. The program prints nodes 1 to 9.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class SegmentTree {
    int n;
    vector<long long> tree;  // tree[node] = sum of the range that the node covers

    void build(const vector<int>& a, int node, int low, int high) {
        if (low == high) { tree[node] = a[low]; return; }
        int mid = low + (high - low) / 2;
        build(a, 2 * node, low, mid);
        build(a, 2 * node + 1, mid + 1, high);
        tree[node] = tree[2 * node] + tree[2 * node + 1];
    }

    void update(int node, int low, int high, int index, int value) {
        if (low == high) { tree[node] = value; return; }
        int mid = low + (high - low) / 2;
        if (index <= mid) update(2 * node, low, mid, index, value);  // only one side holds index
        else update(2 * node + 1, mid + 1, high, index, value);
        tree[node] = tree[2 * node] + tree[2 * node + 1];  // repair on the way back up
    }

    long long query(int node, int low, int high, int l, int r) const {
        if (r < low || high < l) return 0;            // outside: add nothing
        if (l <= low && high <= r) return tree[node];  // inside: no need to go deeper
        int mid = low + (high - low) / 2;
        return query(2 * node, low, mid, l, r) + query(2 * node + 1, mid + 1, high, l, r);
    }

public:
    SegmentTree(const vector<int>& a) : n(a.size()), tree(4 * a.size(), 0) {
        if (n > 0) build(a, 1, 0, n - 1);
    }

    void set(int index, int value) {  // needs 0 <= index < n
        assert(0 <= index && index < n);
        update(1, 0, n - 1, index, value);
    }

    long long sum(int l, int r) const {  // needs 0 <= l <= r < n, or an empty tree
        if (n == 0) return 0;
        return query(1, 0, n - 1, l, r);
    }

    string show(int lastNode) const {
        string out;
        for (int node = 1; node <= lastNode; node++) out += " " + to_string(tree[node]);
        return out;
    }
};

int main() {
    SegmentTree t({5, 2, 8, 6, 3});
    cout << "build     :" << t.show(9) << "\n";
    cout << "sum(1, 3) : " << t.sum(1, 3) << "\n";
    t.set(2, 1);
    cout << "set(2, 1) :" << t.show(9) << "\n";
    cout << "sum(1, 3) : " << t.sum(1, 3) << "\n";

    SegmentTree empty({}), one({7});
    assert(empty.sum(0, 0) == 0);
    one.set(0, -4);
    assert(one.sum(0, 0) == -4);

    mt19937 rng(1);  // fixed seed
    for (int round = 0; round < 300; round++) {
        int n = rng() % 12 + 1;
        vector<int> a(n, 3);
        SegmentTree seg(a);
        for (int step = 0; step < 40; step++) {
            int i = rng() % n, j = rng() % n;
            a[i] = (int)(rng() % 21) - 10;
            seg.set(i, a[i]);
            int l = min(i, j), r = max(i, j);
            assert(seg.sum(l, r) == accumulate(a.begin() + l, a.begin() + r + 1, 0LL));
            assert(seg.show(4 * n - 1) == SegmentTree(a).show(4 * n - 1));  // every node is right
        }
    }
    cout << "All tests passed\n";
}
```

```text output
build     : 24 15 9 7 8 6 3 5 2
sum(1, 3) : 16
set(2, 1) : 17 8 9 7 1 6 3 5 2
sum(1, 3) : 9
All tests passed
```

## 5. The iterative version

Without recursion, put the n leaves at indexes `n` to `2n - 1`. Node `i` is still the sum of nodes `2i` and `2i + 1`.

```text
index    1   2   3   4   5   6   7   8   9
tree    24  14  10   9   5   2   8   6   3
holds                   a0  a1  a2  a3  a4
```

Node 2 is nodes 4 + 5, which holds a3, a4 and a0. Those are not next to each other, because 5 is not a power of two. Queries are still correct: they only use nodes that lie inside the asked range.

**Query `sum(1, 3)`.** Start at the leaves with `l = 1 + n = 6` and `r = 3 + n + 1 = 9`. Here `r` is one **past** the last leaf. Then climb.

- If `l` is odd, node `l` is a right child. Its parent also covers positions left of your range, so you cannot use the parent. Take node `l` now and move `l` one step right.
- If `r` is odd, node `r - 1` is a left child, and its parent reaches past your range on the right. Move `r` one step left and take that node.
- Halve both. Stop when `l >= r`.

| Round | l, r | l odd? | r odd? | Sum so far | After halving |
|---|---|---|---|---|---|
| 1 | 6, 9 | no | yes, take node 8 (6) | 6 | 3, 4 |
| 2 | 3, 4 | yes, take node 3 (10), l = 4 | no | 16 | 2, 2 |

**Update `set(2, 1)`.** Write leaf `2 + 5 = 7`, then recompute each parent: 7, 3, 1.

Nodes 1 to 9 change from `24 14 10 9 5 2 8 6 3` to `17 14 3 9 5 2 1 6 3`.

The code is in [P1](#p1-range-sum-query---mutable-leetcode-307-medium).

The bottom-up version is shorter. Prefer the recursive one to descend or to update whole ranges.

## 6. What a node can store

To store something else, change only the **combine** rule and the **identity**.

| Range question | A node stores | Combine | Identity |
|---|---|---|---|
| Sum | sum | `a + b` | 0 |
| Minimum | minimum | `min(a, b)` | a huge value, such as `INT_MAX` |
| Maximum | maximum | `max(a, b)` | a tiny value, such as `INT_MIN` |
| Greatest common divisor (gcd) | gcd | `gcd(a, b)` | 0, because `gcd(0, x)` is x for x >= 0 |
| Best subarray sum | four numbers, see [P3](#p3-maximum-subarray-sum-in-a-range-with-updates-classic-hard) | left then right | not needed in P3 |

Two rules decide whether something fits in a node:

1. **Combine must be associative:** `combine(combine(x, y), z)` equals `combine(x, combine(y, z))`, because a query may group its pieces in different ways. Subtraction fails. (P5 is a special case: its results differ, but each is valid.)
2. **The summary must be small and enough.** Two child averages are not enough (store sum and length). Two child medians cannot give the median.

## 7. Descending: find the first position

**Question:** which is the first index whose value is at least 6? Build a **max** tree over `[5, 2, 8, 6, 3]`, with the shape of section 2. Nodes 1 to 9 hold `8, 8, 6, 5, 8, 6, 3, 5, 2`.

A node holds a value of at least 6 **exactly when** its maximum is at least 6: the maximum is one of its values, and none is larger. So you always know which child to enter. Prefer the left one, because you want the first index.

| Step | Node | Max | Decision |
|---|---|---|---|
| 1 | 1 | 8 | at least 6, try the left child |
| 2 | 2 | 8 | at least 6, try the left child |
| 3 | 4 | 5 | too small, nothing here |
| 4 | 5 | 8 | a leaf that works: answer 2 |

This walks down one path and checks at most two children on each level, so it is O(log n).

A variant asks for the first index **at or after** `from`. Skip nodes that end before `from`. Only a node cut by `from` can be entered and then fail, so the cost stays O(log n).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class MaxTree {
    int n;
    vector<int> mx;

    void set(int node, int low, int high, int index, int value) {
        if (low == high) { mx[node] = value; return; }
        int mid = low + (high - low) / 2;
        if (index <= mid) set(2 * node, low, mid, index, value);
        else set(2 * node + 1, mid + 1, high, index, value);
        mx[node] = max(mx[2 * node], mx[2 * node + 1]);
    }

    int find(int node, int low, int high, int from, int x) const {
        if (high < from || mx[node] < x) return -1;  // nothing useful in this node
        if (low == high) return low;
        int mid = low + (high - low) / 2;
        int found = find(2 * node, low, mid, from, x);  // left first: we want the smallest index
        return found != -1 ? found : find(2 * node + 1, mid + 1, high, from, x);
    }

public:
    explicit MaxTree(const vector<int>& a) : n(a.size()), mx(4 * a.size(), INT_MIN) {
        for (int i = 0; i < n; i++) set(i, a[i]);  // O(n log n) build
    }
    void set(int index, int value) { set(1, 0, n - 1, index, value); }
    int firstAtLeast(int x, int from = 0) const {  // -1 if there is no such index
        return n == 0 ? -1 : find(1, 0, n - 1, from, x);
    }
};

int main() {
    MaxTree t({5, 2, 8, 6, 3});
    assert(t.firstAtLeast(6) == 2);
    assert(t.firstAtLeast(6, 3) == 3);
    assert(t.firstAtLeast(9) == -1);
    t.set(2, 1);                      // 5 2 1 6 3
    assert(t.firstAtLeast(6) == 3);
    assert(MaxTree({}).firstAtLeast(0) == -1);

    mt19937 rng(2);
    for (int round = 0; round < 300; round++) {
        int n = rng() % 12 + 1;
        vector<int> a(n);
        for (int& v : a) v = rng() % 20;
        MaxTree seg(a);
        for (int step = 0; step < 40; step++) {
            int i = rng() % n, value = rng() % 20, from = rng() % n, x = rng() % 22;
            a[i] = value;
            seg.set(i, value);
            int expected = -1;
            for (int k = n - 1; k >= from; k--)
                if (a[k] >= x) expected = k;
            assert(seg.firstAtLeast(x, from) == expected);
        }
    }
    cout << "All tests passed\n";
}
```

## 8. Segment tree on values and coordinate compression

So far the leaves were array **positions**. In a **segment tree on values**, leaf `v` stands for the value `v`, and it stores how many times `v` has appeared. Then "how many numbers are smaller than x" is a range sum.

The problem: values can be -7 or 1,000,000,000. You cannot make a leaf for every possible value. **Coordinate compression** fixes this. Sort the distinct values and use each value's **rank** (its position in that sorted list) as the leaf.

```text
stream          50, 1000000000, -7, 50
sorted distinct [-7, 50, 1000000000]
ranks             0   1            2
```

| Insert | Rank | Smaller values already inside | Counts of ranks 0, 1, 2 afterwards |
|---|---|---|---|
| 50 | 1 | 0 | 0, 1, 0 |
| 1000000000 | 2 | 1 | 0, 1, 1 |
| -7 | 0 | 0 | 1, 1, 1 |
| 50 | 1 | 1 | 1, 2, 1 |

**Find the 3rd smallest (k = 3) by descending.** Pad to 4 leaves, a power of two. The root counts 4. Its left child (ranks 0 and 1) counts 3. That is at least k, so go left. There the left leaf counts only 1, less than k. Skip it: k becomes 3 - 1 = 2, and go right. You reach rank 1, which is the value 50.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class ValueTree {
    vector<int> xs;     // sorted distinct values: rank -> value
    int size = 1;       // number of leaves, a power of two so that descending works
    vector<int> count;  // count[node] = how many stored numbers fall in this node

    int rankOf(int value) const {  // number of listed values smaller than value
        return lower_bound(xs.begin(), xs.end(), value) - xs.begin();
    }
    void change(int value, int delta) {
        for (int i = size + rankOf(value); i >= 1; i /= 2) count[i] += delta;
    }

public:
    explicit ValueTree(vector<int> allValues) : xs(allValues) {
        sort(xs.begin(), xs.end());
        xs.erase(unique(xs.begin(), xs.end()), xs.end());
        while (size < (int)xs.size()) size *= 2;
        count.assign(2 * size, 0);
    }
    void insert(int value) { change(value, +1); }  // value must be in the list given at the start
    void erase(int value) { change(value, -1); }   // needs a stored copy of value

    int countLess(int value) const {  // works for any value, listed or not
        int total = 0;
        for (int l = size, r = size + rankOf(value); l < r; l /= 2, r /= 2) {
            if (l & 1) total += count[l++];
            if (r & 1) total += count[--r];
        }
        return total;
    }
    int kth(int k) const {  // needs 1 <= k <= number of stored values
        assert(1 <= k && k <= count[1]);
        int node = 1;
        while (node < size) {
            node *= 2;
            if (count[node] < k) k -= count[node++];  // skip the whole left child
        }
        return xs[node - size];
    }
};

int main() {
    ValueTree t({50, 1000000000, -7, 50});
    vector<int> smaller;
    for (int v : {50, 1000000000, -7, 50}) {
        smaller.push_back(t.countLess(v));
        t.insert(v);
    }
    assert((smaller == vector<int>{0, 1, 0, 1}));
    assert(t.kth(1) == -7 && t.kth(3) == 50 && t.kth(4) == 1000000000);
    assert(t.countLess(51) == 3);  // 51 is not in the list
    t.erase(50);
    assert(t.kth(3) == 1000000000);
    t.erase(50);  // the last copy of 50
    assert(t.countLess(2000000000) == 2 && t.kth(2) == 1000000000);
    assert(ValueTree({}).countLess(5) == 0);
    cout << "All tests passed\n";
}
```

Sorting m values costs O(m log m), and each operation O(log m). You must know all values **before** you start. If you do not, use a [dynamic segment tree](02-segment-tree-lazy-propagation.md), which creates nodes only when needed.

## 9. Solved problems

### P1. Range Sum Query - Mutable ([LeetCode 307](https://leetcode.com/problems/range-sum-query-mutable/), Medium)

**Problem:** Build an object from an integer array. It must change the value at one index, and return the sum between `left` and `right`, both included.

**Example:** For `[1, 3, 5]`, `sumRange(0, 2)` is `9`. After `update(1, 2)`, it is `8`.

**Pattern:** Segment tree

**How to recognize it:** "Update" and "range sum" calls are mixed.

**Brute force:** A plain array or prefix sums: one of the two operations costs O(n).

**Key idea:** Use the bottom-up tree of section 5.

**Dry run:** `n = 3`. The leaves are nodes 3, 4, 5.

| Operation | Nodes 1 to 5 afterwards | Work |
|---|---|---|
| build | 9, 8, 1, 3, 5 | node 2 = 3 + 5, node 1 = 8 + 1 |
| `sumRange(0, 2)` is 9 | unchanged | takes node 3 (1), then node 2 (8) |
| `update(1, 2)` | 8, 7, 1, 2, 5 | writes node 4, repairs nodes 2 and 1 |
| `sumRange(0, 2)` is 8 | unchanged | takes node 3 (1), then node 2 (7) |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class NumArray {
    int n;
    vector<int> tree;  // leaves at n .. 2n-1, node i = node 2i + node 2i+1

public:
    NumArray(vector<int>& nums) : n(nums.size()), tree(2 * nums.size(), 0) {
        for (int i = 0; i < n; i++) tree[n + i] = nums[i];
        for (int i = n - 1; i >= 1; i--) tree[i] = tree[2 * i] + tree[2 * i + 1];
    }

    void update(int index, int val) {
        int i = index + n;
        tree[i] = val;
        for (i /= 2; i >= 1; i /= 2) tree[i] = tree[2 * i] + tree[2 * i + 1];
    }

    int sumRange(int left, int right) {
        int total = 0;
        // r is one past the last wanted leaf
        for (int l = left + n, r = right + n + 1; l < r; l /= 2, r /= 2) {
            if (l & 1) total += tree[l++];
            if (r & 1) total += tree[--r];
        }
        return total;  // int is enough for the LeetCode limits
    }
};

int main() {
    vector<int> nums = {1, 3, 5};
    NumArray a(nums);
    assert(a.sumRange(0, 2) == 9);
    a.update(1, 2);
    assert(a.sumRange(0, 2) == 8);

    vector<int> single = {-100};
    NumArray b(single);
    assert(b.sumRange(0, 0) == -100);

    a.update(0, -9);  // -9 2 5
    assert(a.sumRange(0, 1) == -7 && a.sumRange(2, 2) == 5);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) to build. O(log n) for each update and query, because each loop halves the indexes. O(n) space.

### P2. Range minimum query with point updates (Classic, Medium)

**Problem:** Support two operations on an array: set one element, and return the minimum of `a[l..r]`.

**Example:** For `[5, 2, 8, 6, 3]`, `query(1, 3)` is `2`. After `set(1, 9)`, it is `6`.

**Pattern:** Segment tree

**How to recognize it:** "Minimum of a range" plus changes. A basic Fenwick tree cannot raise a value in a prefix minimum, and a sparse table cannot handle changes cheaply.

**Key idea:** Take the tree of P1 and replace `+` with `min`. The template receives the rule as `Op`. It keeps a left and a right answer apart, so it also works when order matters.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct MinOp {
    using T = int;
    static T identity() { return INT_MAX; }
    static T combine(T a, T b) { return min(a, b); }
};
struct GcdOp {
    using T = int;
    static T identity() { return 0; }
    static T combine(T a, T b) { return std::gcd(a, b); }
};

template <class Op>
class SegTree {
    using T = typename Op::T;
    int n;
    vector<T> tree;

public:
    explicit SegTree(const vector<T>& a) : n(a.size()), tree(2 * a.size(), Op::identity()) {
        for (int i = 0; i < n; i++) tree[n + i] = a[i];
        for (int i = n - 1; i >= 1; i--) tree[i] = Op::combine(tree[2 * i], tree[2 * i + 1]);
    }
    void set(int index, T value) {
        int i = index + n;
        tree[i] = value;
        for (i /= 2; i >= 1; i /= 2) tree[i] = Op::combine(tree[2 * i], tree[2 * i + 1]);
    }
    T query(int l, int r) const {  // l..r included; an empty range gives the identity
        T fromLeft = Op::identity(), fromRight = Op::identity();
        for (l += n, r += n + 1; l < r; l /= 2, r /= 2) {
            if (l & 1) fromLeft = Op::combine(fromLeft, tree[l++]);
            if (r & 1) fromRight = Op::combine(tree[--r], fromRight);  // new piece goes in front
        }
        return Op::combine(fromLeft, fromRight);
    }
};

int main() {
    SegTree<MinOp> low({5, 2, 8, 6, 3});
    assert(low.query(1, 3) == 2);
    low.set(1, 9);  // the old minimum gets larger
    assert(low.query(1, 3) == 6);
    assert(low.query(0, 4) == 3 && low.query(2, 2) == 8);
    assert(SegTree<MinOp>({}).query(0, -1) == INT_MAX);

    SegTree<GcdOp> g({12, 18, 30, 8});
    assert(g.query(0, 2) == 6 && g.query(0, 3) == 2);
    g.set(3, 60);
    assert(g.query(0, 3) == 6 && g.query(3, 3) == 60);

    mt19937 rng(5);
    for (int round = 0; round < 300; round++) {
        int n = rng() % 12 + 1;
        vector<int> a(n, 50);
        SegTree<MinOp> t(a);
        for (int step = 0; step < 40; step++) {
            int i = rng() % n, j = rng() % n;
            a[i] = rng() % 100;
            t.set(i, a[i]);
            int l = min(i, j), r = max(i, j);
            assert(t.query(l, r) == *min_element(a.begin() + l, a.begin() + r + 1));
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) build, O(log n) for each operation and O(n) space, when one combine is O(1). A gcd combine costs O(log V) for values up to V.

### P3. Maximum subarray sum in a range with updates (Classic, Hard)

**Problem:** Set single elements of an array. Also answer: what is the largest sum of a non-empty subarray that lies inside `[l..r]`? (A subarray is a part with no gaps.) The array is not empty and `l <= r`.

**Example:** For `[3, -4, 2, 5]`, the answer for the whole array is `7`, from `[2, 5]`.

**Pattern:** Segment tree

**How to recognize it:** This is [Kadane's problem](../05-core-patterns/08-kadane-and-subarray-dp.md), but asked many times, on ranges, with changes.

**Brute force:** Run Kadane on the range for each query: O(n) each.

**Key idea:** The best subarray of a parent is in the left child, in the right child, or **crosses the middle**. A crossing one is the best **suffix** (ending part) of the left child plus the best **prefix** (starting part) of the right child. So each node stores four numbers:

- `total` = L.total + R.total
- `prefix` = max(L.prefix, L.total + R.prefix)
- `suffix` = max(R.suffix, R.total + L.suffix)
- `best` = max(L.best, R.best, L.suffix + R.prefix)

**Dry run:** each entry is `total, prefix, suffix, best`.

| Node | At the start | After `set(1, -1)` |
|---|---|---|
| leaf 1 (a leaf repeats its value) | -4, -4, -4, -4 | -1, -1, -1, -1 |
| `[0..1]` | -1, 3, -1, 3 | 2, 3, 2, 3 |
| `[2..3]` | 7, 7, 7, 7 | 7, 7, 7, 7 |
| `[0..3]` | 6, 6, 7, 7 | 9, 9, 9, 9 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class MaxSubarrayTree {  // the array must not be empty
    struct Node { long long total, prefix, suffix, best; };
    int n;
    vector<Node> tree;

    static Node leaf(long long v) { return {v, v, v, v}; }
    static Node combine(const Node& a, const Node& b) {  // a is on the left of b
        return {a.total + b.total,
                max(a.prefix, a.total + b.prefix),
                max(b.suffix, b.total + a.suffix),
                max({a.best, b.best, a.suffix + b.prefix})};
    }
    void set(int node, int low, int high, int index, int value) {
        if (low == high) { tree[node] = leaf(value); return; }
        int mid = low + (high - low) / 2;
        if (index <= mid) set(2 * node, low, mid, index, value);
        else set(2 * node + 1, mid + 1, high, index, value);
        tree[node] = combine(tree[2 * node], tree[2 * node + 1]);
    }
    Node query(int node, int low, int high, int l, int r) const {  // [l..r] touches the node
        if (l <= low && high <= r) return tree[node];
        int mid = low + (high - low) / 2;
        if (r <= mid) return query(2 * node, low, mid, l, r);
        if (l > mid) return query(2 * node + 1, mid + 1, high, l, r);
        return combine(query(2 * node, low, mid, l, r), query(2 * node + 1, mid + 1, high, l, r));
    }

public:
    explicit MaxSubarrayTree(const vector<int>& a) : n(a.size()), tree(4 * a.size()) {
        for (int i = 0; i < n; i++) set(i, a[i]);
    }
    void set(int index, int value) { set(1, 0, n - 1, index, value); }
    long long best(int l, int r) const { return query(1, 0, n - 1, l, r).best; }
};

int main() {
    MaxSubarrayTree t({3, -4, 2, 5});
    assert(t.best(0, 3) == 7 && t.best(1, 3) == 7 && t.best(0, 1) == 3);
    assert(t.best(1, 1) == -4);  // non-empty, so the answer can be negative
    t.set(1, -1);
    assert(t.best(0, 3) == 9);
    assert(MaxSubarrayTree({-8}).best(0, 0) == -8);

    mt19937 rng(6);
    for (int round = 0; round < 300; round++) {
        int n = rng() % 10 + 1;
        vector<int> a(n, 0);
        MaxSubarrayTree seg(a);
        for (int step = 0; step < 40; step++) {
            int i = rng() % n, j = rng() % n;
            a[i] = (int)(rng() % 21) - 10;
            seg.set(i, a[i]);
            int l = min(i, j), r = max(i, j);
            long long expected = LLONG_MIN;
            for (int from = l; from <= r; from++) {
                long long sum = 0;
                for (int to = from; to <= r; to++) expected = max(expected, sum += a[to]);
            }
            assert(seg.best(l, r) == expected);
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) for this short build, and O(log n) for each set and query, because combine is O(1). O(n) space.

### P4. Falling Squares ([LeetCode 699](https://leetcode.com/problems/falling-squares/), Hard)

**Problem:** Squares drop one by one onto a line. Each is given as `[left, side]`. It falls until it rests on the line or on top of an earlier square. Touching only at a side does not count. After each drop, report the greatest height so far.

**Example:** `[[1,2],[2,3],[6,1]]` gives `[2, 5, 5]`. The second square lands on the first one.

**Pattern:** Segment tree

**How to recognize it:** Each drop asks "what is the **maximum** height on this range of x?" and then **raises** that whole range. The left edges reach 100 million, but there are at most 1000 squares.

**Brute force:** Compare each new square with all earlier ones. O(n^2) passes for n = 1000. Say this first, then offer the tree.

**Key idea:** Compress all left and right edges. Leaf `i` is the strip from `xs[i]` to `xs[i+1]`. A square stops **before** the strip that starts at its right edge, so squares that only touch do not stack.

The new top is above everything in the range, so painting the range only raises it. A node can keep a value `cover` for its whole range and never pass it down. A query reads the `cover` values on its way. General range updates need [lazy propagation](02-segment-tree-lazy-propagation.md).

**Dry run:** `xs = [1, 2, 3, 5, 6, 7]`.

| Square | Strips | Highest below | New top | Heights of strips 0 to 4 | Answer |
|---|---|---|---|---|---|
| [1, 2] | 0 to 1 | 0 | 2 | 2, 2, 0, 0, 0 | 2 |
| [2, 3] | 1 to 2 | 2 | 5 | 2, 5, 5, 0, 0 | 5 |
| [6, 1] | 4 | 0 | 1 | 2, 5, 5, 0, 1 | 5 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class HeightTree {
    vector<int> mx;     // highest point inside the node, ignoring covers of its ancestors
    vector<int> cover;  // every strip of the node is at least this high

public:
    explicit HeightTree(int n) : mx(4 * n, 0), cover(4 * n, 0) {}

    void raise(int node, int low, int high, int l, int r, int h) {
        if (r < low || high < l) return;
        mx[node] = max(mx[node], h);  // at least one strip below this node reaches h
        if (l <= low && high <= r) { cover[node] = max(cover[node], h); return; }
        int mid = low + (high - low) / 2;
        raise(2 * node, low, mid, l, r, h);
        raise(2 * node + 1, mid + 1, high, l, r, h);
    }

    int query(int node, int low, int high, int l, int r) const {
        if (r < low || high < l) return 0;
        if (l <= low && high <= r) return mx[node];
        int mid = low + (high - low) / 2;
        return max({cover[node], query(2 * node, low, mid, l, r),
                    query(2 * node + 1, mid + 1, high, l, r)});
    }
};

class Solution {
public:
    vector<int> fallingSquares(vector<vector<int>>& positions) {
        vector<int> xs;
        for (auto& p : positions) {
            xs.push_back(p[0]);
            xs.push_back(p[0] + p[1]);
        }
        sort(xs.begin(), xs.end());
        xs.erase(unique(xs.begin(), xs.end()), xs.end());
        auto rankOf = [&](int x) { return (int)(lower_bound(xs.begin(), xs.end(), x) - xs.begin()); };

        int n = xs.size(), tallest = 0;
        HeightTree tree(n);
        vector<int> answer;
        for (auto& p : positions) {
            int l = rankOf(p[0]), r = rankOf(p[0] + p[1]) - 1;  // the right edge is not covered
            int top = tree.query(1, 0, n - 1, l, r) + p[1];
            tree.raise(1, 0, n - 1, l, r, top);
            tallest = max(tallest, top);
            answer.push_back(tallest);
        }
        return answer;
    }
};

int main() {
    Solution s;
    auto run = [&](vector<vector<int>> p) { return s.fallingSquares(p); };
    assert((run({{1, 2}, {2, 3}, {6, 1}}) == vector<int>{2, 5, 5}));
    assert((run({{100, 100}, {200, 100}}) == vector<int>{100, 100}));  // they only touch
    assert((run({{5, 7}}) == vector<int>{7}));
    assert((run({{1, 10}, {3, 2}, {20, 1}, {2, 2}}) == vector<int>{10, 12, 12, 14}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time, for sorting plus one query and one update for each square. O(n) space.

### P5. Online Majority Element In Subarray ([LeetCode 1157](https://leetcode.com/problems/online-majority-element-in-subarray/), Hard)

**Problem:** A fixed, non-empty array of positive values (at most 20,000) receives queries `(left, right, threshold)`. Return a value that appears at least `threshold` times in that range, or -1. The threshold is always more than half the range length, and never more than the length.

**Example:** For `[1, 1, 2, 2, 1, 1]`, `query(0, 5, 4)` is `1`, `query(0, 3, 3)` is `-1` and `query(2, 3, 2)` is `2`.

**Pattern:** Segment tree

**How to recognize it:** Many range queries about a **majority**. "More than half" means at most one value can qualify, and [Boyer-Moore voting](../02-arrays-strings-hashing/01-arrays-from-zero.md) finds the only possible one. Its state is tiny and two states can be merged.

**Brute force:** Count the values of the range for each query: O(n) each.

**Key idea:** A node stores a vote `(candidate, leftover)`. It means: you can cancel pairs of **different** values in the range until only `leftover` copies of `candidate` remain. To merge two votes, add the leftovers if the candidates match. Otherwise cancel them against each other.

If a value fills more than half of a range of length m, it **must** be the final candidate. There are at most m / 2 cancelled pairs, and each removes at most one copy of it. So a copy survives, and only the candidate survives. The reverse is false: a candidate may be no majority. So count the candidate for real, with two binary searches in the sorted positions of that value.

Different groupings can give different votes, so this combine is not strictly associative. Every grouping still gives a **valid** vote, and that is enough here.

**Dry run:** `query(0, 5, 4)`, with one possible grouping.

| Part | Merge | Vote |
|---|---|---|
| `[1, 1]` | (1,1) + (1,1) | (1,2) |
| `[1, 1, 2]` | (1,2) + (2,1) | (1,1) |
| `[2, 1]` | (2,1) + (1,1) | (2,0) |
| `[2, 1, 1]` | (2,0) + (1,1) | (1,1) |
| all six | (1,1) + (1,1) | (1,2) |

The leftover 2 is **not** the count. Value 1 sits at positions `0, 1, 4, 5`: a count of 4.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class MajorityChecker {
    using Vote = pair<int, int>;  // candidate, leftover
    int n;
    vector<Vote> tree;
    vector<vector<int>> where;  // where[v] = sorted indexes that hold v

    static Vote combine(Vote a, Vote b) {
        if (a.first == b.first) return {a.first, a.second + b.second};
        if (a.second >= b.second) return {a.first, a.second - b.second};
        return {b.first, b.second - a.second};
    }

public:
    MajorityChecker(vector<int>& arr) : n(arr.size()), tree(2 * arr.size()) {
        where.resize(*max_element(arr.begin(), arr.end()) + 1);
        for (int i = 0; i < n; i++) {
            tree[n + i] = {arr[i], 1};
            where[arr[i]].push_back(i);
        }
        for (int i = n - 1; i >= 1; i--) tree[i] = combine(tree[2 * i], tree[2 * i + 1]);
    }

    int query(int left, int right, int threshold) {
        Vote vote = {0, 0};  // an empty vote changes nothing
        for (int l = left + n, r = right + n + 1; l < r; l /= 2, r /= 2) {
            if (l & 1) vote = combine(vote, tree[l++]);
            if (r & 1) vote = combine(vote, tree[--r]);  // any order gives a valid vote
        }
        const vector<int>& at = where[vote.first];
        int found = upper_bound(at.begin(), at.end(), right) - lower_bound(at.begin(), at.end(), left);
        return found >= threshold ? vote.first : -1;
    }
};

int main() {
    vector<int> arr = {1, 1, 2, 2, 1, 1};
    MajorityChecker c(arr);
    assert(c.query(0, 5, 4) == 1);
    assert(c.query(0, 3, 3) == -1);  // two of each
    assert(c.query(2, 3, 2) == 2);
    vector<int> single = {9}, mixed = {1, 2, 3};
    assert(MajorityChecker(single).query(0, 0, 1) == 9);
    assert(MajorityChecker(mixed).query(0, 2, 2) == -1);  // a candidate that is no majority
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + V) to build, where V is the largest value. O(log n) for each query: the vote loop plus two binary searches. O(n + V) space.

## Common pitfalls

1. **Wrong identity.** In a min tree, an outside node that returns 0 can spoil it. Return the identity.
2. **"Set" confused with "add".** LeetCode 307 sets the value. For "add", write `tree[leaf] += v`.
3. **Overflow.** 100,000 values of size 10^9 can sum to 10^14. Use `long long`.
4. **Lost order.** One accumulator in the bottom-up query mixes the pieces. Keep a left and a right result.
5. **Array too small.** The recursive numbering can pass `2n`. Allocate `4n`.
6. **Descending a bottom-up tree of any size.** Some nodes may mix both ends of the array. Pad to a power of two first.
7. **Wrong right end.** In P4, the last covered strip is `rank(right edge) - 1`. One strip too many makes touching squares stack.

## Practice list

- [ ] [Fruits Into Baskets III](https://leetcode.com/problems/fruits-into-baskets-iii/) (LeetCode 3479, Medium): descend a max tree, then disable that leaf.
- [ ] [Count of Smaller Numbers After Self](https://leetcode.com/problems/count-of-smaller-numbers-after-self/) (LeetCode 315, Hard): scan from the right with a tree on values.
- [ ] [Longest Increasing Subsequence II](https://leetcode.com/problems/longest-increasing-subsequence-ii/) (LeetCode 2407, Hard): a max tree on values.
- [ ] [Longest Substring of One Repeating Character](https://leetcode.com/problems/longest-substring-of-one-repeating-character/) (LeetCode 2213, Hard): prefix, suffix and best runs, as in P3.
- [ ] [Find Building Where Alice and Bob Can Meet](https://leetcode.com/problems/find-building-where-alice-and-bob-can-meet/) (LeetCode 2940, Hard): descend with a `from` position.

## Interview questions

<details>
<summary><strong>Q1. A query can go into both children. Why is it still O(log n)?</strong></summary>

Only partly inside nodes call their children. Each level has at most two of them, one at each end of the query. So at most four nodes are visited per level.

</details>

<details>
<summary><strong>Q2. Prefix sums, sparse table, Fenwick tree or segment tree?</strong></summary>

With no updates, I use prefix sums for sums and a sparse table for min, max or gcd. With point updates and sums or counts, a Fenwick tree is shortest. I take a segment tree when a combine cannot be undone by subtraction, a node needs a struct, or I must descend or update whole ranges.

</details>

<details>
<summary><strong>Q3. What can a segment tree node store?</strong></summary>

Any small summary that the parent can compute from its two children, for any grouping of pieces. A median does not work.

</details>

<details>
<summary><strong>Q4. The values go up to a billion. How do you build a tree on values?</strong></summary>

If I know all values in advance, I sort them, remove duplicates and use each rank as a leaf. Otherwise I create nodes only when needed.

</details>
