# Segment Tree With Lazy Propagation

> **Level:** Advanced · **Priority:** T2 · **Time:** 180 min · **Read first:** [Segment tree](01-segment-tree.md) · **Next:** [Fenwick tree](03-fenwick-tree.md)

A plain segment tree changes one element at a time. Lazy propagation lets it change a whole range in O(log n) time.

## Quick revision

- A **range update** changes every element in `[l, r]`. A **lazy tag** is a note on a node: "my children still need this change".
- When an update covers a node fully, change the node's value, write the tag and **stop**.
- **Push down** before you step into the children: give them the tag and clear it.
- **Pull up** after updating the children: rebuild the parent.
- Range update and range query each cost O(log n).
- A tag works when a node's new value follows from its old value and length, and two tags combine into one.
- Add tags accumulate. An assign tag replaces the old one.
- For range add with sums, use `long long` and add `value * length` to a node.
- A **dynamic** segment tree creates nodes only when touched. Use it for huge coordinates that arrive **online** (you answer each call before you see the next).
- A **merge sort tree** stores a sorted list in every node. It counts values `<= x` in a range in O(log^2 n), with no updates.
- **Union area of rectangles:** sweep along x, and keep a cover count and a covered length in a tree over y.
- If all updates come before all queries, use a [difference array](../05-core-patterns/07-difference-array-and-sweep-line.md) instead.

## How to recognize it

Ask these questions. If the first four answers are yes, you want a segment tree with lazy propagation.

1. Is there a line of positions (an array, a number line, seats, time)?
2. Does at least one update change a **whole range** of positions?
3. Are updates and range questions **mixed**, so that you must answer before you see the later updates?
4. Are n and q large, such as 100,000, so that O(n) for each operation is too slow?
5. Can you answer the three design questions in [section 3](#3-what-a-tag-must-be-able-to-do)? If not, plain lazy propagation is not enough.

| Words in the problem | What they tell you |
|---|---|
| "add v to every element from l to r", then "sum / min / max of l to r" | Add tag |
| "set", "replace", "paint", "overwrite" every position in a range | Assign tag |
| "flip", "toggle", "invert" the bits in a range, then count ones | Flip tag: `ones = length - ones` |
| "add a range, remove a range, is it covered" | Assign tag on a covered flag, or an ordered set of intervals |
| "after each booking, report the largest number of overlaps" | Add tag, keep the maximum |
| Coordinates up to 10^9, and you must answer after each call | Dynamic segment tree |
| Coordinates up to 10^9, but the whole input is given at once | Compress them (replace each by its rank in sorted order), then use an array tree |
| "how many elements in `[l, r]` are at most x", array never changes | Merge sort tree |
| "total area covered by rectangles" | Sweep line plus a tree with cover counts |
| "sum of a sub-rectangle", cells change | 2D segment tree or 2D Fenwick tree |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| All range updates first, all questions after | [Difference array](../05-core-patterns/07-difference-array-and-sweep-line.md) | O(1) per update, then one pass. |
| No updates, range sums | [Prefix sums](../05-core-patterns/06-prefix-sums.md) | O(1) per query. |
| No updates, range minimum or gcd | [Sparse table](04-sparse-table-and-rmq.md) | O(1) per query after the build. |
| Only single elements change | [Plain segment tree](01-segment-tree.md) or [Fenwick tree](03-fenwick-tree.md) | There is no range to be lazy about. |
| Range add and range sum only | [Fenwick tree](03-fenwick-tree.md) with two arrays also works | Less code. It does not extend easily to assign or to range add with range minimum. |
| "replace each x in the range by its square root, rounded down" (x >= 0) | A tree that walks down to the leaves and skips segments whose maximum is at most 1 | The new sum cannot be computed from the old sum, so there is no useful tag. |
| Static array, "values at most x in a range", all queries known | [Offline processing](../05-core-patterns/20-offline-query-processing.md) with a Fenwick tree | Faster and uses O(n) tree memory. |

## 1. The idea in plain English

A manager gives everyone in a department a bonus of 5. She visits no desks. She pins a note on the door, and updates the department total at once, because she knows how many people sit inside. The note is read only when someone goes through that door.

In a segment tree, a node is the door, its segment is the department, and the note is the **lazy tag**. Here is the tree for `nums = [2, 1, 3, 4]`. Each node shows `segment sum/add`, where `add` is the tag.

```text
               [0..3] 10/0
              /           \
     [0..1] 3/0            [2..3] 7/0
     /       \             /        \
[0] 2/0    [1] 1/0    [2] 3/0     [3] 4/0
```

Now **add 5 to positions 0 to 2**. The segment `[0..1]` is completely inside the range. Its sum grows by `5 * 2`, it gets the tag 5, and you do not go below it. Position 2 is reached separately. The nodes above recompute their sums.

```text
               [0..3] 25/0
              /           \
     [0..1] 13/5           [2..3] 12/0
     /       \             /        \
[0] 2/0    [1] 1/0    [2] 8/5     [3] 4/0
```

The two leaves under `[0..1]` are out of date. A later operation on position 1 alone must pass through `[0..1]`, and then the tag moves down:

```text
     [0..1] 13/0
     /        \
[0] 7/5     [1] 6/5
```

### Why lazy tags are correct

Keep this rule true at all times:

> A node's `sum` already includes its own tag and every change made below it. Its children do not yet include that tag.

You reach a node by walking down from the root, and you push before every step down. So when you arrive, no ancestor still holds a tag, and the node's `sum` is the true sum. Also, a tag is always newer than any tag below it, which matters for assign.

### Why it is O(log n)

Only nodes that are **partly** inside the range send you to their children. Such a node must contain one of the two ends of the range. The nodes on one level do not overlap, so at most 2 nodes on a level are partly covered. So you visit at most 4 nodes on each level, and there are about log2(n) levels.

## 2. The push-down step

Three small functions do all the lazy work. [P1](#p1-range-add-and-range-sum-classic-medium) shows them in code.

- `apply(node, len, value)`: correct the node's own sum (`value * len`) and record the tag.
- `push(node)`: apply the node's tag to both children, then clear it. The debt is paid.
- `pull(node)`: set the parent's sum to the sum of its two children.

Every recursive operation has the same shape:

1. No overlap: return.
2. Full cover: `apply` (for an update) or return the stored value (for a query), then stop.
3. Partial cover: `push`, visit both children, then `pull` (updates only).

A leaf never calls `push`, because a leaf is never partly covered. Its tag may grow, but nobody reads it.

## 3. What a tag must be able to do

For a new problem, answer three questions.

1. **What does a node store**, so that two children can be combined into the parent?
2. **How does an update change that stored value**, knowing only the old value and the segment length?
3. **How do an old tag and a new tag become one tag?**

| Update and question | Node stores | Apply to a node of length `len` | Combine with the old tag |
|---|---|---|---|
| add v, sum | sum | `sum += v * len` | `add += v` |
| add v, min or max | best | `best += v` | `add += v` |
| assign v, sum | sum | `sum = v * len` | `tag = v` |
| assign v, min or max | best | `best = v` | `tag = v` |
| flip bits, count ones | ones | `ones = len - ones` | `flipped ^= 1` |
| multiply by m, in a tree that also adds (sum, modulo a number) | sum | `sum *= m` | tag means `x * mul + add`: `mul *= m`, `add *= m` |

"No tag" must not be confused with a real change. For add, 0 works, because adding 0 changes nothing. For multiply and add, it is `mul = 1, add = 0`. For assign, 0 is a real value, so use a separate flag.

### Assign and add together

Order now matters: "assign 5, then add 2" gives 7, but "add 2, then assign 5" gives 5. Give a stored tag one meaning: **first assign (if any), then add**. A new assign clears the add. A new add only increases the add. Push down the assign first, then the add.

## 4. Dynamic segment tree: create nodes on demand

Suppose positions go up to 10^9. An array tree needs billions of nodes, but a few thousand operations touch only a small part. So you start with one root and **create children only when you must step into them**.

Here the positions are 0 to 7, and one update covers positions 2 to 3:

```text
            [0..7]          partly covered: create both children
           /      \
      [0..3]      [4..7]    [0..3] is partly covered: create its children
      /    \
 [0..1]    [2..3]           [2..3] is fully covered: tag it and stop

5 nodes exist. A full tree over 0..7 has 15.
```

Compared with the array version:

- A node stores the indexes of its children, instead of using `2 * node`.
- `push` creates the children if they are missing, then passes the tag down.
- A missing child has the default value, apart from tags waiting above it. There is no `build`.
- One range update creates at most 4 new nodes per level (2 partly covered nodes, 2 children each). With 30 levels below the root, that is at most 120 nodes.

[P5](#p5-range-module-leetcode-715-hard) implements it.

## 5. The 2D segment tree idea

Cells of a grid change, and you want the sum of any sub-rectangle. Build a segment tree over the **rows**. Each node holds a segment tree over the **columns**, with the column sums of its rows.

```text
grid 2 x 2       row node        its column tree stores
[4 0]            rows 0..1       columns [4, 7], total 11
[0 7]            row 0           columns [4, 0], total 4
                 row 1           columns [0, 7], total 7

set cell (1, 1) to 2:  row 1 becomes [0, 2], then rows 0..1 become [4, 2]
```

- **Query:** the row range splits into O(log R) row nodes. Each one answers the column range in O(log C).
- **Point update:** change one row leaf's column tree. Then repair the same columns in every row ancestor.
- **Cost:** O(log R * log C) for both, and O(R * C) memory.
- **Rectangle updates** are much harder: a row tag would have to reach into whole column trees. A 2D Fenwick tree can do rectangle add and sum.

## 6. Solved problems

### P1. Range add and range sum (Classic, Medium)

**Problem:** Support two operations on an array: add `v` to every element in `[l, r]`, and return the sum of `[l, r]`. Indexes start at 0, both ends are included, and `0 <= l <= r < n`.

**Example:** `[2, 1, 3, 4]`: after adding 5 to `[0, 2]`, the sum of `[1, 3]` is `6 + 8 + 4 = 18`.

**Pattern:** Lazy segment tree

**How to recognize it:** Both the update and the question cover a range, and they come mixed in any order.

**Brute force:** Loop over the range: O(n * q) for q operations.

**Key idea:** Stop at fully covered nodes. Correct their sums at once, and leave a tag for the children.

**Dry run:** the state after each operation, as `sum/add`.

| Operation | [0..3] | [0..1] | [2..3] | [0] | [1] | [2] | [3] | Returns |
|---|---|---|---|---|---|---|---|---|
| build | 10/0 | 3/0 | 7/0 | 2/0 | 1/0 | 3/0 | 4/0 | |
| add 5 to [0, 2] | 25/0 | 13/5 | 12/0 | 2/0 | 1/0 | 8/5 | 4/0 | |
| sum [1, 3] | 25/0 | 13/0 | 12/0 | 7/5 | 6/5 | 8/5 | 4/0 | 18 |
| add 1 to [0, 3] | 29/1 | 13/0 | 12/0 | 7/5 | 6/5 | 8/5 | 4/0 | |
| sum [2, 2] | 29/0 | 15/1 | 14/0 | 7/5 | 6/5 | 9/6 | 5/1 | 9 |

In the last row, the tags on the root and then `[2..3]` move down. The tag on `[0..1]` stays: the query never goes there.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class LazySumTree {
    int n;
    vector<long long> sum, add;

    void apply(int node, int len, long long value) {
        sum[node] += value * len;  // the node's own sum is corrected at once
        add[node] += value;        // the children are corrected later
    }
    void push(int node, int lo, int hi) {
        if (add[node] == 0) return;
        int mid = lo + (hi - lo) / 2;
        apply(2 * node, mid - lo + 1, add[node]);
        apply(2 * node + 1, hi - mid, add[node]);
        add[node] = 0;  // the debt is paid
    }
    void pull(int node) { sum[node] = sum[2 * node] + sum[2 * node + 1]; }
    void build(const vector<int>& a, int node, int lo, int hi) {
        if (lo == hi) { sum[node] = a[lo]; return; }
        int mid = lo + (hi - lo) / 2;
        build(a, 2 * node, lo, mid);
        build(a, 2 * node + 1, mid + 1, hi);
        pull(node);
    }
    void update(int node, int lo, int hi, int l, int r, long long value) {
        if (r < lo || hi < l) return;
        if (l <= lo && hi <= r) { apply(node, hi - lo + 1, value); return; }
        push(node, lo, hi);
        int mid = lo + (hi - lo) / 2;
        update(2 * node, lo, mid, l, r, value);
        update(2 * node + 1, mid + 1, hi, l, r, value);
        pull(node);
    }
    long long query(int node, int lo, int hi, int l, int r) {
        if (r < lo || hi < l) return 0;
        if (l <= lo && hi <= r) return sum[node];
        push(node, lo, hi);
        int mid = lo + (hi - lo) / 2;
        return query(2 * node, lo, mid, l, r) + query(2 * node + 1, mid + 1, hi, l, r);
    }
    bool valid(int node, int lo, int hi) const {
        if (lo == hi) return true;
        int mid = lo + (hi - lo) / 2;
        // The parent already includes its tag. The children do not.
        if (sum[node] != sum[2 * node] + sum[2 * node + 1] + add[node] * (hi - lo + 1)) return false;
        return valid(2 * node, lo, mid) && valid(2 * node + 1, mid + 1, hi);
    }
public:
    explicit LazySumTree(const vector<int>& a) : n(a.size()), sum(4 * a.size()), add(4 * a.size()) {
        if (n > 0) build(a, 1, 0, n - 1);
    }
    void rangeAdd(int l, int r, long long value) { update(1, 0, n - 1, l, r, value); }
    long long rangeSum(int l, int r) { return query(1, 0, n - 1, l, r); }
    bool checkInvariant() const { return n == 0 || valid(1, 0, n - 1); }
};

int main() {
    LazySumTree tree({2, 1, 3, 4});
    tree.rangeAdd(0, 2, 5);
    assert(tree.rangeSum(1, 3) == 18);
    tree.rangeAdd(0, 3, 1);
    assert(tree.rangeSum(2, 2) == 9);   // 3 + 5 + 1
    assert(tree.rangeSum(0, 3) == 29);  // 10 + 15 + 4

    LazySumTree empty({});
    assert(empty.checkInvariant());
    LazySumTree one({1000000000});
    for (int i = 0; i < 3; i++) one.rangeAdd(0, 0, 1000000000);
    assert(one.rangeSum(0, 0) == 4000000000LL);  // does not fit in int

    mt19937 rng(1);
    for (int round = 0; round < 300; round++) {
        int n = rng() % 20 + 1;
        vector<int> start(n);
        for (int& x : start) x = (int)(rng() % 21) - 10;
        LazySumTree t(start);
        vector<long long> model(start.begin(), start.end());
        for (int step = 0; step < 60; step++) {
            int l = rng() % n, r = rng() % n;
            if (l > r) swap(l, r);
            if (rng() % 2) {
                int v = (int)(rng() % 21) - 10;
                t.rangeAdd(l, r, v);
                for (int i = l; i <= r; i++) model[i] += v;
            } else {
                assert(t.rangeSum(l, r) == accumulate(model.begin() + l, model.begin() + r + 1, 0LL));
            }
            assert(t.checkInvariant());
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) to build, because each of the fewer than 2n nodes is computed once. O(log n) for each operation, as shown in section 1. O(n) space: 4n array slots, plus O(log n) recursion depth.

**Edge cases:** one element; negative values; sums beyond `int`. With `n = 0` there is no valid range.

**Follow-up:** "Return the maximum too." Store it per node. `apply` adds `value` to it (no length), and `pull` takes the larger child.

### P2. Range assign and range minimum (Classic, Medium)

**Problem:** Support two operations: set every element in `[l, r]` to `v`, and return the minimum of `[l, r]`. The ends are included and `0 <= l <= r < n`.

**Example:** `[5, 2, 8, 6]`: after setting `[1, 2]` to 7, the minimum of `[0, 3]` is 5.

**Pattern:** Lazy segment tree

**How to recognize it:** "Set all of them to v" is an assignment: old values and old tags no longer matter.

**Brute force:** Write and scan the array, O(n) per operation.

**Key idea:** A node that is fully assigned has minimum `v`. The new tag replaces any old tag. Use a flag for "has a tag", because every number can be a real value.

**Dry run:** nodes show `min/tag`, and `-` means no tag.

| Operation | [0..3] | [0..1] | [2..3] | [0] | [1] | [2] | [3] | Returns |
|---|---|---|---|---|---|---|---|---|
| build | 2/- | 2/- | 6/- | 5/- | 2/- | 8/- | 6/- | |
| set [1, 2] to 7 | 5/- | 5/- | 6/- | 5/- | 7/7 | 7/7 | 6/- | |
| set [0, 1] to 9 | 6/- | 9/9 | 6/- | 5/- | 7/7 | 7/7 | 6/- | |
| min [1, 2] | 6/- | 9/- | 6/- | 9/9 | 9/9 | 7/7 | 6/- | 7 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class AssignMinTree {
    int n;
    vector<int> best, tag;
    vector<char> hasTag;

    void apply(int node, int value) {
        best[node] = value;  // every element is value, so the minimum is value
        tag[node] = value;   // replaces an older tag
        hasTag[node] = 1;
    }
    void push(int node) {
        if (!hasTag[node]) return;
        apply(2 * node, tag[node]);
        apply(2 * node + 1, tag[node]);
        hasTag[node] = 0;
    }
    void pull(int node) { best[node] = min(best[2 * node], best[2 * node + 1]); }
    void build(const vector<int>& a, int node, int lo, int hi) {
        if (lo == hi) { best[node] = a[lo]; return; }
        int mid = lo + (hi - lo) / 2;
        build(a, 2 * node, lo, mid);
        build(a, 2 * node + 1, mid + 1, hi);
        pull(node);
    }
    void update(int node, int lo, int hi, int l, int r, int value) {
        if (r < lo || hi < l) return;
        if (l <= lo && hi <= r) { apply(node, value); return; }
        push(node);
        int mid = lo + (hi - lo) / 2;
        update(2 * node, lo, mid, l, r, value);
        update(2 * node + 1, mid + 1, hi, l, r, value);
        pull(node);
    }
    int query(int node, int lo, int hi, int l, int r) {
        if (r < lo || hi < l) return INT_MAX;  // does not change a minimum
        if (l <= lo && hi <= r) return best[node];
        push(node);
        int mid = lo + (hi - lo) / 2;
        return min(query(2 * node, lo, mid, l, r), query(2 * node + 1, mid + 1, hi, l, r));
    }
    bool valid(int node, int lo, int hi) const {
        if (lo == hi) return true;
        int mid = lo + (hi - lo) / 2;
        int expected = hasTag[node] ? tag[node] : min(best[2 * node], best[2 * node + 1]);
        return best[node] == expected && valid(2 * node, lo, mid) && valid(2 * node + 1, mid + 1, hi);
    }
public:
    explicit AssignMinTree(const vector<int>& a)
        : n(a.size()), best(4 * a.size()), tag(4 * a.size()), hasTag(4 * a.size(), 0) {
        if (n > 0) build(a, 1, 0, n - 1);
    }
    void rangeAssign(int l, int r, int value) { update(1, 0, n - 1, l, r, value); }
    int rangeMin(int l, int r) { return query(1, 0, n - 1, l, r); }
    bool checkInvariant() const { return n == 0 || valid(1, 0, n - 1); }
};

int main() {
    AssignMinTree tree({5, 2, 8, 6});
    tree.rangeAssign(1, 2, 7);
    assert(tree.rangeMin(0, 3) == 5);
    tree.rangeAssign(0, 1, 9);
    assert(tree.rangeMin(1, 2) == 7);
    tree.rangeAssign(0, 3, 0);  // 0 is a real value, not "no tag"
    assert(tree.rangeMin(2, 2) == 0);

    AssignMinTree empty({}), one({4});
    one.rangeAssign(0, 0, -4);
    assert(one.rangeMin(0, 0) == -4);

    mt19937 rng(2);
    for (int round = 0; round < 300; round++) {
        int n = rng() % 20 + 1;
        vector<int> model(n);
        for (int& x : model) x = rng() % 10;
        AssignMinTree t(model);
        for (int step = 0; step < 60; step++) {
            int l = rng() % n, r = rng() % n;
            if (l > r) swap(l, r);
            if (rng() % 2) {
                int v = (int)(rng() % 21) - 10;
                t.rangeAssign(l, r, v);
                fill(model.begin() + l, model.begin() + r + 1, v);
            } else {
                assert(t.rangeMin(l, r) == *min_element(model.begin() + l, model.begin() + r + 1));
            }
            assert(t.checkInvariant());
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) build and O(log n) per operation, with the same walk as P1. O(n) space.

**Follow-up:** "Also support range add." Use the combined tag from [section 3](#assign-and-add-together).

### P3. Merge sort tree: count values at most x in a range (Classic, Medium)

**Problem:** The array never changes. Each query gives `l`, `r` and `x`: how many elements in `[l, r]` are at most `x`? The ends are included and `0 <= l <= r < n`.

**Example:** `[5, 1, 4, 2, 3]` with `l = 1`, `r = 4`, `x = 3` gives `3`: the values 1, 2 and 3.

**Pattern:** Segment tree

**How to recognize it:** The question has two limits at once, on **position** (`l` to `r`) and on **value** (at most `x`). There are no updates.

**Brute force:** Scan the range, O(n) per query.

**Key idea:** Let every node keep a **sorted copy** of its segment. The query range splits into O(log n) nodes, and in each one a binary search counts the values. It is called a merge sort tree because each list is the merge of the two child lists, as in [merge sort](../04-sorting-searching/02-merge-sort.md).

```text
                    [0..4] {1,2,3,4,5}
                   /                  \
         [0..2] {1,4,5}             [3..4] {2,3}
         /           \              /          \
  [0..1] {1,5}     [2] {4}      [3] {2}      [4] {3}
   /        \
[0] {5}    [1] {1}
```

**Dry run:** `count(1, 4, 3)` uses three nodes inside `[1, 4]`: `[1] {1}` counts 1, `[2] {4}` counts 0, `[3..4] {2,3}` counts 2. Total 3.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class MergeSortTree {
    int n;
    vector<vector<int>> sorted;

    void build(const vector<int>& a, int node, int lo, int hi) {
        if (lo == hi) { sorted[node] = {a[lo]}; return; }
        int mid = lo + (hi - lo) / 2;
        build(a, 2 * node, lo, mid);
        build(a, 2 * node + 1, mid + 1, hi);
        const vector<int>& left = sorted[2 * node];
        const vector<int>& right = sorted[2 * node + 1];
        merge(left.begin(), left.end(), right.begin(), right.end(), back_inserter(sorted[node]));
    }
    int query(int node, int lo, int hi, int l, int r, int x) const {
        if (r < lo || hi < l) return 0;
        if (l <= lo && hi <= r)
            return upper_bound(sorted[node].begin(), sorted[node].end(), x) - sorted[node].begin();
        int mid = lo + (hi - lo) / 2;
        return query(2 * node, lo, mid, l, r, x) + query(2 * node + 1, mid + 1, hi, l, r, x);
    }
public:
    explicit MergeSortTree(const vector<int>& a) : n(a.size()), sorted(4 * a.size()) {
        if (n > 0) build(a, 1, 0, n - 1);
    }
    int countAtMost(int l, int r, int x) const { return query(1, 0, n - 1, l, r, x); }
};

int main() {
    MergeSortTree tree({5, 1, 4, 2, 3});
    assert(tree.countAtMost(1, 4, 3) == 3);
    assert(tree.countAtMost(0, 4, 0) == 0);  // x below every value
    assert(tree.countAtMost(0, 0, 5) == 1);

    MergeSortTree same({7, 7, 7});
    assert(same.countAtMost(0, 2, 7) == 3);  // upper_bound counts all equal values
    assert(same.countAtMost(0, 2, 6) == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) build time and space, because each level of the tree stores at most n values, and merging them is linear. O(log^2 n) per query: O(log n) nodes, each with one binary search.

**Follow-up:** "Find the k-th smallest value in `[l, r]`." For `1 <= k <= r - l + 1`, binary search a sorted copy of the array for the first `x` with `countAtMost(l, r, x) >= k`: O(log^3 n). A [persistent segment tree](06-persistent-data-structures.md) is faster.

### P4. Handling Sum Queries After Update ([LeetCode 2569](https://leetcode.com/problems/handling-sum-queries-after-update/), Hard)

**Problem:** `nums1` holds only 0s and 1s, and `nums2` has the same length. Query `[1, l, r]` flips the bits of `nums1` in `[l, r]`. Query `[2, p, 0]` adds `nums1[i] * p` to every `nums2[i]`. Query `[3, 0, 0]` asks for the sum of `nums2`. Return those sums. Here `p <= 10^6` and `nums2[i] <= 10^9`.

**Example:** `nums1 = [1,0,1]`, `nums2 = [0,0,0]`, queries `[[1,1,1],[2,1,0],[3,0,0]]` give `[3]`: after the flip, all three bits are 1.

**Pattern:** Lazy segment tree

**How to recognize it:** "Flip from `l` to `r`" is a range update, and n and the number of queries both reach 100,000. Only the **total** of `nums2` is ever asked.

**Brute force:** Flip and add element by element. O(n * q), about 10^10 steps.

**Key idea:** Do not store `nums2` at all, only its total. Query 2 adds `p * (number of ones in nums1)`. So you need a tree that flips ranges and knows the total count of ones, which sits at the root. A flip turns `ones` into `length - ones`, and two flips cancel.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class FlipTree {
    vector<int> ones;
    vector<char> flipped;
    void apply(int node, int len) {
        ones[node] = len - ones[node];
        flipped[node] ^= 1;  // a second flip cancels the first
    }
    void push(int node, int lo, int hi) {
        if (!flipped[node]) return;
        int mid = lo + (hi - lo) / 2;
        apply(2 * node, mid - lo + 1);
        apply(2 * node + 1, hi - mid);
        flipped[node] = 0;
    }
public:
    explicit FlipTree(int n) : ones(4 * n, 0), flipped(4 * n, 0) {}
    void build(const vector<int>& bits, int node, int lo, int hi) {
        if (lo == hi) { ones[node] = bits[lo]; return; }
        int mid = lo + (hi - lo) / 2;
        build(bits, 2 * node, lo, mid);
        build(bits, 2 * node + 1, mid + 1, hi);
        ones[node] = ones[2 * node] + ones[2 * node + 1];
    }
    void flip(int node, int lo, int hi, int l, int r) {
        if (r < lo || hi < l) return;
        if (l <= lo && hi <= r) { apply(node, hi - lo + 1); return; }
        push(node, lo, hi);
        int mid = lo + (hi - lo) / 2;
        flip(2 * node, lo, mid, l, r);
        flip(2 * node + 1, mid + 1, hi, l, r);
        ones[node] = ones[2 * node] + ones[2 * node + 1];
    }
    int total() const { return ones[1]; }
};

class Solution {
public:
    vector<long long> handleQuery(vector<int>& nums1, vector<int>& nums2, vector<vector<int>>& queries) {
        int n = nums1.size();  // at least 1
        FlipTree tree(n);
        tree.build(nums1, 1, 0, n - 1);
        long long sum = accumulate(nums2.begin(), nums2.end(), 0LL);
        vector<long long> answers;
        for (const vector<int>& q : queries) {
            if (q[0] == 1) tree.flip(1, 0, n - 1, q[1], q[2]);
            else if (q[0] == 2) sum += (long long)q[1] * tree.total();
            else answers.push_back(sum);
        }
        return answers;
    }
};

vector<long long> solve(vector<int> a, vector<int> b, vector<vector<int>> queries) {
    return Solution().handleQuery(a, b, queries);
}

int main() {
    assert((solve({1, 0, 1}, {0, 0, 0}, {{1, 1, 1}, {2, 1, 0}, {3, 0, 0}}) == vector<long long>{3}));
    assert((solve({1}, {5}, {{2, 0, 0}, {3, 0, 0}}) == vector<long long>{5}));  // one element, p = 0
    // Two equal flips cancel. The sum 3 * 10^9 + 3 * 10^6 does not fit in int.
    assert((solve({1, 1, 1}, {1000000000, 1000000000, 1000000000},
                  {{1, 0, 2}, {1, 0, 2}, {2, 1000000, 0}, {3, 0, 0}}) == vector<long long>{3003000000LL}));

    cout << "All tests passed\n";
}
```

**Complexity:** O(n + q log n) time: one build, O(log n) per flip, and O(1) for the other queries. O(n) space for the tree, not counting the answers.

### P5. Range Module ([LeetCode 715](https://leetcode.com/problems/range-module/), Hard)

**Problem:** Track a set of numbers on the line. Support adding a half-open range `[left, right)` (it includes `left` but not `right`), removing one, and asking whether a whole range is tracked. `1 <= left < right <= 10^9`, with at most 10,000 calls.

**Example:** add `[10,20)`, remove `[14,16)`. Then `[10,14)` is tracked (true), `[13,15)` is not (false), and `[16,17)` is (true).

**Pattern:** Lazy segment tree, Design: data structure

**How to recognize it:** Add and remove are range **assignments** (tracked or not). Coordinates reach 10^9, and each answer is needed before the next call arrives.

**Brute force:** Keep an unsorted list of intervals that never overlap or touch. Every call scans all of it: O(m) for m intervals.

**Key idea:** Let position `i` stand for the unit piece `[i, i+1)`. Then `[left, right)` is the positions `left` to `right - 1`. Use a dynamic segment tree with an assign tag. A node is `full` when every unit under it is tracked.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class RangeModule {
    struct Node {
        int left = 0, right = 0;  // indexes in pool, 0 means "no child yet"
        int tag = -1;             // -1 none, else the value (0 or 1) owed to the children
        bool full = false;        // is every unit of this segment tracked?
    };
    static constexpr int LOW = 1, HIGH = 1000000000;
    vector<Node> pool = vector<Node>(2);  // 0 is unused, 1 is the root

    void apply(int node, int value) {
        pool[node].full = value;
        pool[node].tag = value;
    }
    void push(int node) {
        if (pool[node].left == 0) {
            int first = pool.size();
            pool.resize(first + 2);  // may move the vector: keep indexes, never references
            pool[node].left = first;
            pool[node].right = first + 1;
        }
        if (pool[node].tag != -1) {
            apply(pool[node].left, pool[node].tag);
            apply(pool[node].right, pool[node].tag);
            pool[node].tag = -1;
        }
    }
    void assign(int node, int lo, int hi, int l, int r, int value) {
        if (r < lo || hi < l) return;
        if (l <= lo && hi <= r) { apply(node, value); return; }
        push(node);
        int mid = lo + (hi - lo) / 2;
        assign(pool[node].left, lo, mid, l, r, value);
        assign(pool[node].right, mid + 1, hi, l, r, value);
        pool[node].full = pool[pool[node].left].full && pool[pool[node].right].full;
    }
    bool query(int node, int lo, int hi, int l, int r) const {
        if (r < lo || hi < l) return true;  // nothing to check here
        const Node& current = pool[node];
        // A tagged node, or one without children, is the same everywhere.
        if ((l <= lo && hi <= r) || current.tag != -1 || current.left == 0) return current.full;
        int mid = lo + (hi - lo) / 2;
        return query(current.left, lo, mid, l, r) && query(current.right, mid + 1, hi, l, r);
    }
public:
    void addRange(int left, int right) { assign(1, LOW, HIGH, left, right - 1, 1); }
    bool queryRange(int left, int right) { return query(1, LOW, HIGH, left, right - 1); }
    void removeRange(int left, int right) { assign(1, LOW, HIGH, left, right - 1, 0); }
};

int main() {
    RangeModule module;
    assert(!module.queryRange(1, 2));  // empty module
    module.addRange(10, 20);
    module.removeRange(14, 16);
    assert(module.queryRange(10, 14));
    assert(!module.queryRange(13, 15));
    assert(module.queryRange(16, 17));
    module.addRange(14, 16);           // fills the hole: the two pieces join
    assert(module.queryRange(10, 20));
    assert(!module.queryRange(10, 21));

    RangeModule wide;
    wide.addRange(1, 1000000000);
    wide.removeRange(999999999, 1000000000);
    assert(wide.queryRange(1, 999999999));
    assert(!wide.queryRange(1, 1000000000));

    mt19937 rng(5);
    for (int round = 0; round < 200; round++) {
        RangeModule m;
        int base = round % 2 ? 1 : 999999960;  // test both ends of the line
        vector<bool> model(40, false);
        for (int step = 0; step < 60; step++) {
            int l = rng() % 40, r = rng() % 40, type = rng() % 3;
            if (l > r) swap(l, r);
            auto first = model.begin() + l, last = model.begin() + r + 1;
            if (type == 2) {
                assert(m.queryRange(base + l, base + r + 1) == (count(first, last, false) == 0));
                continue;
            }
            if (type == 0) m.addRange(base + l, base + r + 1);
            else m.removeRange(base + l, base + r + 1);
            fill(first, last, type == 0);
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** Let `U = 10^9` and q be the number of calls. Each call is O(log U) time (growing the vector is amortized constant per node). Only updates create nodes, O(log U) each, so space is O(q log U).

**Follow-up:** "Can you do it without a tree?" Keep disjoint intervals in a `std::map` from start to end. Query: the last interval starting at or before `left` must end at or after `right`. Add: merge all intervals that overlap or touch. Remove: cut the overlapping ones. Each call inserts at most two intervals, so updates are O(log q) amortized.

### P6. Rectangle Area II ([LeetCode 850](https://leetcode.com/problems/rectangle-area-ii/), Hard)

**Problem:** Given 1 to 200 rectangles `[x1, y1, x2, y2]` (bottom-left and top-right corners, sides parallel to the axes) with non-zero area and coordinates from 0 to 10^9, find the area of their union modulo 10^9 + 7. Overlaps count once.

**Example:** `[[0,0,2,2],[1,0,2,3],[1,0,3,1]]` gives `6`.

**Pattern:** Sweep line, Segment tree, Coordinate compression

**How to recognize it:** "Total area covered" by many rectangles. Between two neighboring x edges, the set of active rectangles does not change. You only need the **covered length on the y axis**, while ranges are added and removed.

**Brute force:** Compress both axes and mark every grid cell for every rectangle: O(n^3). Fine for 200 rectangles, too slow for 100,000.

**Key idea:** Sweep a vertical line from left to right. A left edge adds its y range, and a right edge removes it. Leaf `i` of the tree is the gap `[ys[i], ys[i+1]]` between sorted y values. Each node keeps `covers`, the number of ranges placed exactly on it, and `covered`, the covered length:

- if `covers > 0`, the whole segment is covered;
- otherwise `covered` is the sum of the children (0 for a leaf).

**No push-down is needed.** Every removal has the same y range as an earlier addition, so it lands on the same nodes. And the only question is the root's covered length.

**Dry run:**

| x, change | Area added first (covered * width) | Area | Covered after |
|---|---|---|---|
| 0, add y [0, 2] | 0 | 0 | 2 |
| 1, add y [0, 1] | 2 * 1 | 2 | 2 |
| 1, add y [0, 3] | 2 * 0 | 2 | 3 |
| 2, remove y [0, 2] | 3 * 1 | 5 | 3 |
| 2, remove y [0, 3] | 3 * 0 | 5 | 1 |
| 3, remove y [0, 1] | 1 * 1 | 6 | 0 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class CoverTree {
    const vector<int>& ys;
    vector<int> covers, covered;
public:
    explicit CoverTree(const vector<int>& values) : ys(values), covers(4 * values.size()), covered(4 * values.size()) {}
    // The node holds gaps lo..hi. Gap i is the piece from ys[i] to ys[i + 1].
    void update(int node, int lo, int hi, int l, int r, int delta) {
        if (r < lo || hi < l) return;
        int mid = lo + (hi - lo) / 2;
        if (l <= lo && hi <= r) {
            covers[node] += delta;
        } else {
            update(2 * node, lo, mid, l, r, delta);
            update(2 * node + 1, mid + 1, hi, l, r, delta);
        }
        if (covers[node] > 0) covered[node] = ys[hi + 1] - ys[lo];
        else if (lo == hi) covered[node] = 0;
        else covered[node] = covered[2 * node] + covered[2 * node + 1];
    }
    int length() const { return covered[1]; }
};

class Solution {
public:
    int rectangleArea(vector<vector<int>>& rectangles) {
        vector<int> ys;
        vector<array<int, 4>> events;  // x, +1 or -1, y1, y2
        for (const vector<int>& r : rectangles) {
            ys.push_back(r[1]);
            ys.push_back(r[3]);
            events.push_back({r[0], 1, r[1], r[3]});
            events.push_back({r[2], -1, r[1], r[3]});
        }
        sort(ys.begin(), ys.end());
        ys.erase(unique(ys.begin(), ys.end()), ys.end());
        sort(events.begin(), events.end());

        int gaps = ys.size() - 1;
        CoverTree tree(ys);
        long long area = 0;  // the true area is at most 10^18
        int previousX = events[0][0];
        for (const auto& [x, delta, y1, y2] : events) {
            area += (long long)tree.length() * (x - previousX);
            previousX = x;
            int first = lower_bound(ys.begin(), ys.end(), y1) - ys.begin();
            int end = lower_bound(ys.begin(), ys.end(), y2) - ys.begin();
            tree.update(1, 0, gaps - 1, first, end - 1, delta);
        }
        return area % 1000000007;
    }
};

int solve(vector<vector<int>> rectangles) { return Solution().rectangleArea(rectangles); }

int main() {
    assert(solve({{0, 0, 2, 2}, {1, 0, 2, 3}, {1, 0, 3, 1}}) == 6);
    assert(solve({{0, 0, 1000000000, 1000000000}}) == 49);  // 10^18 mod (10^9 + 7)
    assert(solve({{0, 0, 2, 2}, {0, 0, 2, 2}}) == 4);       // twice the same: counted once
    assert(solve({{0, 0, 1, 1}, {5, 5, 6, 7}}) == 3);       // a gap between them
    assert(solve({{0, 0, 2, 2}, {2, 0, 4, 2}}) == 8);       // they only touch
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time: sorting, then 2n events at O(log n) each. O(n) space.

## Common pitfalls

1. **Going down without a push.** The children are out of date. Call `push` before every step into them, in queries too.
2. **Forgetting `pull` after an update.** The parent keeps its old value, and a later full-cover query returns it.
3. **`sum += value` for a node.** A node covers `len` elements: `sum += value * len`. For minimum or maximum, do not multiply.
4. **Using 0 as "no assign tag".** Assigning 0 is a real update. Keep a flag, or a value that cannot occur.
5. **`int` sums.** 100,000 elements of size 10^9 give 10^14. Use `long long` for the sum and the add tag.
6. **Holding a reference into a growing node pool.** `Node& cur = pool[node];` may become invalid when `push` adds nodes. Read `pool[node]` again after creating.
7. **Mixing points and pieces.** `[left, right)` is units `left` to `right - 1`. In P6 a leaf is a gap between two y values, not a point.

## Practice list

- [ ] [My Calendar I](https://leetcode.com/problems/my-calendar-i/) (LeetCode 729, Medium): store "is anything booked" per node, then assign. Times start at 0.
- [ ] [My Calendar III](https://leetcode.com/problems/my-calendar-iii/) (LeetCode 732, Hard): dynamic tree with add tags, read the maximum at the root.
- [ ] [Falling Squares](https://leetcode.com/problems/falling-squares/) (LeetCode 699, Hard): redo the [Segment tree](01-segment-tree.md) solution with range assign.
- [ ] [Count Integers in Intervals](https://leetcode.com/problems/count-integers-in-intervals/) (LeetCode 2276, Hard): dynamic tree or a map of intervals.
- [ ] [Fancy Sequence](https://leetcode.com/problems/fancy-sequence/) (LeetCode 1622, Hard): combine multiply and add tags.
- [ ] [Separate Squares II](https://leetcode.com/problems/separate-squares-ii/) (LeetCode 3454, Hard): the cover tree of P6.

## Interview questions

<details>
<summary><strong>Q1. Why is a range update O(log n) when the range may hold n elements?</strong></summary>

It opens only partly covered nodes, at most 2 per level, so it visits at most 4 per level, each in O(1).

</details>

<details>
<summary><strong>Q2. What must be true for lazy propagation to work?</strong></summary>

I must be able to update a node from its old value, the tag and its length, and to merge two tags into one of fixed size. Add, assign and flip satisfy this. Replacing each element by its square root does not, because the new sum depends on the individual values.

</details>

<details>
<summary><strong>Q3. When do you use a dynamic segment tree, and when coordinate compression?</strong></summary>

If I know every coordinate in advance, I compress them and use a smaller array tree. If they arrive online and are huge, I create nodes on demand, O(log U) per update when there are U possible coordinates.

</details>

<details>
<summary><strong>Q4. Why does the rectangle union tree never push a tag down?</strong></summary>

Each removal hits the same nodes as its addition, so no count has to move down. And we only read the root. A sub-range query would also need the ancestors' counts.

</details>
