# Fenwick Tree (Binary Indexed Tree)

> **Level:** Advanced · **Priority:** T2 · **Time:** 180 min · **Read first:** [Prefix sums](../05-core-patterns/06-prefix-sums.md), [Bit manipulation](../05-core-patterns/17-bit-manipulation.md) · **Next:** [Sparse table and range minimum queries](04-sparse-table-and-rmq.md)

A Fenwick tree lets you change values and ask for **prefix sums** (totals from position 1 up to some position) in any order, both in O(log n). It is short to code, and it solves many "count the smaller elements" problems.

## Quick revision

- A **Fenwick tree**, or **binary indexed tree (BIT)**, is an array of n + 1 cells for positions 1 to n.
- `lowbit(i) = i & -i` is the value of the lowest 1 bit of `i`. For 12 (binary `1100`) it is 4.
- `tree[i]` holds the sum of `lowbit(i)` values that **end at** position `i`.
- **Prefix sum:** add `tree[i]`, then `i -= i & -i`, while `i > 0`.
- **Point update:** add `delta` to `tree[i]`, then `i += i & -i`, while `i <= n`.
- **Range sum:** `prefix(r) - prefix(l - 1)`. It works for sum, count and XOR, which can be undone.
- `add` takes a **change**, not a new value. To set a value, add `new - old`.
- Build from an array in O(n): each cell passes its total to cell `i + lowbit(i)`.
- **Range add, point read:** store the differences between neighbors.
- **Range add, range sum:** use two trees, one for `d[j]` and one for `d[j] * j`.
- **2D:** two nested loops, O(log m * log n). A rectangle needs four prefix sums.
- **Counting:** the position is a value or its rank. "How many smaller?" is a prefix sum.
- **k-th smallest:** walk down by powers of two in O(log n). Counts must not be negative.
- Prefix maximum works only if values never decrease. For general range min or max, use a segment tree.

## How to recognize it

If all four answers are yes, a Fenwick tree fits.

1. Can you number the things from 1 to n? They may be array indexes, or values after sorting them.
2. Are changes and questions **mixed**, so that one precomputed table would go out of date?
3. Is every question a prefix total, a difference of two totals, "where does the total reach k?", or a prefix maximum?
4. Is every change an add or a set at one position, or an add on a range? (For a maximum, values may only grow.)

| Words in the problem | What they tell you |
|---|---|
| "update the value at index" and "sum of a range", many times | The basic Fenwick tree |
| "add v to every element from l to r", then "what is element i?" | A tree over the differences |
| "add v to every element from l to r" and "sum of a range" | Two trees |
| "update a cell" and "sum of a rectangle" | 2D Fenwick tree |
| "count smaller (or greater) elements before or after each element" | Tree indexed by value |
| "number of pairs `i < j` with `nums[i] > nums[j]`" | Insert one by one and count |
| "count increasing triplets" | Fix the middle element and count both sides |
| "cost of inserting into a sorted list" | The cost is a count of smaller or greater values |
| "find the k-th smallest while values are added and removed", bounded values | Binary descent on a tree of counts |
| elements are removed: "how many remain before position p?", "which is the k-th remaining?" | Tree of 0 and 1 marks |

Many problems never say "range sum". Ask three questions:

| Problem shape | What is a position? | What does it hold? | What do you ask? |
|---|---|---|---|
| Count smaller elements seen so far | A value or its rank | How many copies | Prefix of ranks below `x` |
| Range additions | An array index | Difference from the left neighbor | A prefix gives one element |
| Deletions from a line | An original index | 1 if still there, else 0 | A range count |
| Best earlier result with a smaller value | A value or its rank | Largest result | A prefix maximum |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Range sums, and the array never changes | [Prefix sums](../05-core-patterns/06-prefix-sums.md) | O(1) for each query, with simpler code. |
| All range additions come before all reads | [Difference array](../05-core-patterns/07-difference-array-and-sweep-line.md) | O(1) for each update, then one O(n) pass. |
| Range minimum or maximum, and values change both ways | [Segment tree](01-segment-tree.md) | You cannot subtract one minimum from another. |
| "set every element in a range to v", or range add with range minimum | [Lazy segment tree](02-segment-tree-lazy-propagation.md) | Two Fenwick trees handle only add with sum. |
| Range minimum on an array that never changes | [Sparse table](04-sparse-table-and-rmq.md) | O(1) for each query. |
| Count pairs once, with nothing added or removed later | [Merge sort](../04-sorting-searching/02-merge-sort.md) works too | Both are O(n log n). Choose the one you can write correctly. |
| "next greater element" | [Monotonic stack](../05-core-patterns/12-monotonic-stack.md) | Nearest, not count. O(n). |
| Only the smallest or largest of a changing collection | [Heap](../07-trees/11-heap-from-zero.md) | A heap needs no numbering of the values. |
| k-th smallest, but new values are huge and not known in advance | [Order statistics tree](07-order-statistics-and-pbds.md) | The array needs a cell for every value that may come. |

## 1. The idea in plain English

Eight students in a line pay money. Helpers note the totals of groups of 1, 2, 4 or 8 students. To total the first 7 students, you ask only 3 helpers. When one student pays more, only the helpers whose group contains that student change their notes.

A Fenwick tree is those notes:

| Method | Change one value | Sum of the first i values |
|---|---|---|
| Plain array | O(1) | O(n) |
| Prefix sum array | O(n), because every later total changes | O(1) |
| Fenwick tree | O(log n) | O(log n) |

## 2. What each cell stores

Take `a = [3, 2, 5, 1, 4, 6, 2, 7]` with positions 1 to 8. Each cell `tree[i]` covers a block of positions that ends at `i`. The length of the block is the lowest 1 bit of `i`.

```text
position         1     2     3     4     5     6     7     8
a                3     2     5     1     4     6     2     7

tree[8] = 1000 [-------------------- 30 ---------------------]
tree[4] = 0100 [-------- 11 ---------]
tree[2] = 0010 [--- 5 ---]
tree[6] = 0110                         [--- 10 --]
tree[1] = 0001 [ 3 ]
tree[3] = 0011             [ 5 ]
tree[5] = 0101                         [ 4 ]
tree[7] = 0111                                     [ 2 ]
```

For example, 6 is `0110`. Its lowest 1 bit is worth 2, so `tree[6]` covers 2 positions, 5 and 6.

Two blocks are either separate or one is inside the other, so they nest like a tree.

## 3. The trick: i & -i

Computers store `-i` as "flip every bit of `i`, then add 1" (this is called two's complement). Try it with `i = 12`, using 8 bits.

```text
 i       0000 1100
 flip    1111 0011
 -i      1111 0100      (flip, then add 1)
 i & -i  0000 0100  =  4
```

The carry from adding 1 stops exactly at the lowest 1 bit of `i`. Above that bit, `i` and `-i` are opposite. Below it, both are 0. So only that bit survives `&`.

So `tree[i]` covers the positions from `i - (i & -i) + 1` to `i`.

## 4. Prefix query and update, by hand

### Prefix query: jump left over whole blocks

To get the sum of positions 1 to 7, take the block that ends at 7. Then jump to the position just before that block, and repeat.

| i | Binary | Block taken | Add | Total | Next i = i - (i & -i) |
|---|---|---|---|---|---|
| 7 | `0111` | 7 | 2 | 2 | 6 |
| 6 | `0110` | 5 to 6 | 10 | 12 | 4 |
| 4 | `0100` | 1 to 4 | 11 | 23 | 0, stop |

Check: `3+2+5+1+4+6+2 = 23`. Each step removes one 1 bit from `i`, so there are at most log2(n) + 1 steps.

### Point update: visit every block that contains the position

Add 4 to position 3. Every cell whose block contains position 3 must grow by 4.

| i | Binary | Block | Old | New | Next i = i + (i & -i) |
|---|---|---|---|---|---|
| 3 | `0011` | 3 | 5 | 9 | 4 |
| 4 | `0100` | 1 to 4 | 11 | 15 | 8 |
| 8 | `1000` | 1 to 8 | 30 | 34 | 16, past n = 8, stop |

**Why the next cell is `i + (i & -i)`.** Call `L = i & -i`.

- A cell `j` strictly between `i` and `i + L` has a lowest bit of at most `j - i`. So its block starts after `i`. It holds no position up to `i`, so not the updated one.
- The cell `i + L` has a lowest bit of at least `2L`. So its block reaches back over the whole block of `i`.

So the loop visits every cell that contains the position, and no other cell. The lowest bit at least doubles at each step, so the update is also O(log n).

## 5. The complete structure

Every operation after construction takes O(log n). Both constructors take O(n).

**The O(n) build.** Calling `add` n times costs O(n log n). Instead, go from left to right. When you reach cell `i`, every smaller block inside it has already passed its total up, so `tree[i]` is complete. Pass it to the next bigger block, `i + (i & -i)`.

Positions are 1-based, from 1 to n, and `l <= r`. The program prints the state after each change.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class FenwickTree {
    int n;
    vector<long long> tree;  // 1-based, tree[0] is never used

public:
    explicit FenwickTree(int size) : n(size), tree(size + 1, 0) {}

    explicit FenwickTree(const vector<long long>& values) : FenwickTree((int)values.size()) {
        for (int i = 1; i <= n; i++) {
            tree[i] += values[i - 1];
            int parent = i + (i & -i);
            if (parent <= n) tree[parent] += tree[i];  // tree[i] is complete by now
        }
    }

    int size() const { return n; }
    long long cell(int i) const { return tree[i]; }  // for printing and testing

    void add(int i, long long delta) {  // i = 0 would loop forever, so i >= 1
        for (; i <= n; i += i & -i) tree[i] += delta;
    }
    long long prefixSum(int i) const {
        long long sum = 0;
        for (; i > 0; i -= i & -i) sum += tree[i];
        return sum;
    }
    long long rangeSum(int l, int r) const { return prefixSum(r) - prefixSum(l - 1); }
    long long get(int i) const { return rangeSum(i, i); }
    void set(int i, long long value) { add(i, value - get(i)); }
};

void show(const string& label, const FenwickTree& fenwick) {
    cout << label << " | a:";
    for (int i = 1; i <= fenwick.size(); i++) cout << ' ' << fenwick.get(i);
    cout << " | tree:";
    for (int i = 1; i <= fenwick.size(); i++) cout << ' ' << fenwick.cell(i);
    cout << '\n';
}

void randomTest() {
    mt19937 random(7);
    for (int round = 0; round < 300; round++) {
        int n = random() % 33;  // includes the empty tree and one element
        vector<long long> model(n);
        for (auto& value : model) value = (int)(random() % 41) - 20;
        FenwickTree fenwick(model);
        for (int step = 0; step < 40; step++) {
            if (n > 0) {
                int i = random() % n + 1;
                long long value = (int)(random() % 41) - 20;
                if (random() % 2) { fenwick.add(i, value); model[i - 1] += value; }
                else { fenwick.set(i, value); model[i - 1] = value; }
            }
            for (int i = 1; i <= n; i++) {  // invariant: each cell is the sum of its block
                auto first = model.begin() + (i - (i & -i));
                assert(fenwick.cell(i) == accumulate(first, model.begin() + i, 0LL));
                assert(fenwick.get(i) == model[i - 1]);
            }
            int r = random() % (n + 1);
            assert(fenwick.prefixSum(r) == accumulate(model.begin(), model.begin() + r, 0LL));
        }
    }
}

int main() {
    FenwickTree fenwick(vector<long long>{3, 2, 5, 1, 4, 6, 2, 7});
    show("build    ", fenwick);
    fenwick.add(3, 4);
    show("add(3, 4)", fenwick);
    fenwick.set(6, 1);
    show("set(6, 1)", fenwick);
    cout << "prefixSum(7) = " << fenwick.prefixSum(7) << '\n';
    cout << "rangeSum(3, 6) = " << fenwick.rangeSum(3, 6) << '\n';
    cout << "get(3) = " << fenwick.get(3) << '\n';

    FenwickTree empty(0);
    assert(empty.prefixSum(0) == 0);
    FenwickTree one(1);
    one.add(1, 3000000000LL);  // totals need long long
    assert(one.rangeSum(1, 1) == 3000000000LL);
    randomTest();
    cout << "All tests passed\n";
}
```

```text output
build     | a: 3 2 5 1 4 6 2 7 | tree: 3 5 5 11 4 10 2 30
add(3, 4) | a: 3 2 9 1 4 6 2 7 | tree: 3 5 9 15 4 10 2 34
set(6, 1) | a: 3 2 9 1 4 1 2 7 | tree: 3 5 9 15 4 5 2 29
prefixSum(7) = 22
rangeSum(3, 6) = 15
get(3) = 9
All tests passed
```

## 6. Range update with point query

Now the change covers a whole range: "add `v` to every element from `l` to `r`". Then you read one element.

Store the **differences** `d[i] = a[i] - a[i-1]`, with `a[0] = 0`. Adding `v` to `a[l..r]` changes only two differences: `d[l]` grows by `v`, and `d[r+1]` shrinks by `v`. And `a[i] = d[1] + ... + d[i]`, which is a prefix sum. So keep a Fenwick tree over `d`.

Start with eight zeros:

```text
                 d (what the tree stores)    a (the real values)
start            0 0 0 0 0  0 0 0            0 0 0 0 0 0 0 0
add 3 to 2..5    0 3 0 0 0 -3 0 0            0 3 3 3 3 0 0 0
add 2 to 4..8    0 3 0 2 0 -3 0 0            0 3 3 5 5 2 2 2
```

In the last step `r + 1 = 9` is past the end. The `add` loop then does nothing, as it should.

In code this is `diff.add(l, v)` and `diff.add(r + 1, -v)`. Then `diff.prefixSum(i)` is `a[i]`.

## 7. Range update with range query: two trees

Now you need the **sum** of `a[1..x]` after range additions. Look at one difference `d[j]` with `j <= x`. It is part of `a[j]`, `a[j+1]`, ..., `a[x]`. That is `x - j + 1` elements.

```text
a[1] + ... + a[x] = sum over j <= x of d[j] * (x - j + 1)
                  = (x + 1) * (sum of d[j])  -  (sum of d[j] * j)
```

The query value `x` is now outside both sums. So each sum can live in its own Fenwick tree:

- `diff` holds `d[j]`.
- `weighted` holds `d[j] * j`.

A range addition changes `d` at `l` and at `r + 1`. So it changes `weighted` at `l` by `v * l`, and at `r + 1` by `-v * (r + 1)`. [P2](#p2-range-update-and-range-query-with-two-fenwick-trees-classic-medium) traces it and gives the code.

## 8. The 2D Fenwick tree

For a grid, use the same idea in both directions. `tree[r][c]` holds the sum of a rectangle: the rows of the block that ends at `r`, and the columns of the block that ends at `c`.

```text
grid          tree
1 2 3          1  3  3
4 5 6          5 12  9
7 8 9          7 15  9

tree[2][2] = rows 1..2, columns 1..2 = 1 + 2 + 4 + 5 = 12
tree[3][2] = row 3,     columns 1..2 = 7 + 8         = 15
```

Both the update and the prefix query become two nested loops, so each costs O(log m * log n). A rectangle comes from four prefix rectangles, exactly as in [2D prefix sums](../05-core-patterns/06-prefix-sums.md). [P1](#p1-range-sum-query-2d---mutable-leetcode-308-medium-premium) is the full program.

## 9. Order statistics: counting smaller values

Here the tree is **indexed by value**. Cell position `v` counts how many copies of `v` you have inserted. Then:

- values smaller than `x`: `prefixSum(x - 1)`
- values greater than `x`: `total - prefixSum(x)`

Example: for each element of `[5, 2, 6, 1]`, count the smaller elements to its right. Walk from right to left. First ask, then insert.

For huge or negative values, replace each value by its **rank** in the sorted list of distinct values. This is [coordinate compression](../05-core-patterns/21-transform-the-input.md). Here 1, 2, 5, 6 get ranks 1, 2, 3, 4.

| Element | Rank | Ask | Smaller to the right | Counts of ranks 1..4 after insert |
|---|---|---|---|---|
| 1 | 1 | `prefixSum(0)` | 0 | `1 0 0 0` |
| 6 | 4 | `prefixSum(3)` | 1 | `1 0 0 1` |
| 2 | 2 | `prefixSum(1)` | 1 | `1 1 0 1` |
| 5 | 3 | `prefixSum(2)` | 2 | `1 1 1 1` |

In the original order, the answer is `[2, 1, 1, 0]`. This is LeetCode 315, solved in the [merge sort chapter](../04-sorting-searching/02-merge-sort.md).

## 10. Finding the k-th by binary descent

With a tree of counts, "what is the k-th smallest value?" means: find the first position where the prefix count reaches `k`.

A binary search that calls `prefixSum` costs O(log^2 n). One pass costs O(log n), because the cells are already the halves it needs.

Keep `pos`, a position whose prefix count is still **below** `k`. Try to move it right by 8, then 4, then 2, then 1 (the powers of two up to n).

- When you try `step`, `pos` is 0 or a sum of bigger powers of two. So the lowest bit of `pos + step` is `step`.
- Therefore `tree[pos + step]` is exactly the sum of positions `pos + 1` to `pos + step`.
- If that sum is smaller than what you still need, jump: add `step` to `pos`, and subtract the sum from `k`.
- Otherwise the answer is inside this block, so try a smaller step.

At the end, `pos` is the **last** position with a prefix below `k`, so the answer is `pos + 1`. This is correct only if no count is negative, because then prefix sums never decrease. The code is in [P3](#p3-k-th-smallest-with-binary-descent-classic-medium).

## 11. Fenwick tree or segment tree?

| Need | Fenwick tree | [Segment tree](01-segment-tree.md) |
|---|---|---|
| Memory | n + 1 cells | About 2n to 4n cells |
| Range min or max, any updates | No | Yes |
| Prefix max, values only increase | Yes | Yes |
| Range add and range sum | Yes, two trees | Yes, [lazy](02-segment-tree-lazy-propagation.md) |
| Range assign | Not with this method | Yes, lazy |
| First position where a prefix sum reaches k | Yes, no negative values | Yes |
| A custom summary in each node, such as the best subarray | No | Yes |

**Rule:** for additions with sums or counts, write a Fenwick tree, because it is shorter.

A **max Fenwick tree** handles one more case. `add` becomes `tree[i] = max(tree[i], value)`, and the query takes the maximum of the same cells. It answers only **prefix** maximums, and stored values can only go up.

## 12. Solved problems

### P1. Range Sum Query 2D - Mutable ([LeetCode 308](https://leetcode.com/problems/range-sum-query-2d-mutable/), Medium, Premium)

**Problem:** Design a class for a grid of integers. It must change the value of one cell, and return the sum of any rectangle, given by its top-left and bottom-right cells (0-based, inclusive). Each side is from 1 to 200, and values are from -1000 to 1000, so `int` sums fit.

**Example:** For the grid `[[1,2,3],[4,5,6],[7,8,9]]`, `sumRegion(1,1,2,2)` is `5+6+8+9 = 28`. After `update(1,1,0)` it is `23`.

**Pattern:** Fenwick tree, Design: data structure

**How to recognize it:** Rectangle sums plus cell updates, mixed. Without updates, 2D prefix sums would be enough.

**Brute force:** Add up the rectangle for each query: O(mn). A 2D prefix table gives O(1) queries, but one update costs O(mn).

**Key idea:** Use a 2D Fenwick tree. `update` receives a new value, so keep a copy of the grid and add `new - old`.

**Dry run:** uses the `tree` grid of section 8. In the code, `prefix(r, c)` is the sum of the first `r` rows and `c` columns.

| Step | Cells read or changed | Result |
|---|---|---|
| `prefix(3,3)` | `[3][3] + [3][2] + [2][3] + [2][2]` = 9 + 15 + 9 + 12 | 45 |
| `prefix(1,3)` | `[1][3] + [1][2]` = 3 + 3 | 6 |
| `prefix(3,1)` | `[3][1] + [2][1]` = 7 + 5 | 12 |
| `prefix(1,1)` | `[1][1]` | 1 |
| `sumRegion(1,1,2,2)` | 45 - 6 - 12 + 1 | 28 |
| `update(1,1,0)` | delta is -5; only `[2][2]` contains this cell, 12 becomes 7 | |
| `sumRegion(1,1,2,2)` | 40 - 6 - 12 + 1 | 23 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class NumMatrix {
    int rows, cols;
    vector<vector<int>> values, tree;

    void add(int row, int col, int delta) {  // row and col are 1-based
        for (int r = row; r <= rows; r += r & -r)
            for (int c = col; c <= cols; c += c & -c) tree[r][c] += delta;
    }
    int prefix(int row, int col) const {  // sum of the first row rows and col columns
        int sum = 0;
        for (int r = row; r > 0; r -= r & -r)
            for (int c = col; c > 0; c -= c & -c) sum += tree[r][c];
        return sum;
    }

public:
    NumMatrix(vector<vector<int>>& matrix)
        : rows(matrix.size()), cols(matrix[0].size()),
          values(rows, vector<int>(cols, 0)), tree(rows + 1, vector<int>(cols + 1, 0)) {
        for (int r = 0; r < rows; r++)
            for (int c = 0; c < cols; c++) update(r, c, matrix[r][c]);
    }
    void update(int row, int col, int val) {
        add(row + 1, col + 1, val - values[row][col]);
        values[row][col] = val;
    }
    int sumRegion(int row1, int col1, int row2, int col2) {
        // the top-left part is subtracted twice, so add it back once
        return prefix(row2 + 1, col2 + 1) - prefix(row1, col2 + 1)
             - prefix(row2 + 1, col1) + prefix(row1, col1);
    }
};

int main() {
    vector<vector<int>> small = {{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};
    NumMatrix grid(small);
    assert(grid.sumRegion(1, 1, 2, 2) == 28);
    grid.update(1, 1, 0);
    assert(grid.sumRegion(1, 1, 2, 2) == 23);
    grid.update(1, 1, 0);  // same value again: no change
    assert(grid.sumRegion(0, 0, 2, 2) == 40);

    vector<vector<int>> single = {{-5}};
    NumMatrix one(single);
    one.update(0, 0, 7);
    assert(one.sumRegion(0, 0, 0, 0) == 7);
    cout << "All tests passed\n";
}
```

**Complexity:** O(log m * log n) for `update` and `sumRegion`. The constructor does mn updates, so O(mn log m log n). O(mn) space.

### P2. Range update and range query with two Fenwick trees (Classic, Medium)

**Problem:** There are `n` values, all zero at the start. Support "add `v` to every value from `l` to `r`" and "return the sum from `l` to `r`". Positions are 1-based, with `1 <= l <= r <= n`.

**Example:** `n = 5`. Add 3 to positions 2..4, then 2 to positions 1..3. The values are `[2,5,5,3,0]`, so the sum from 2 to 5 is `13`.

**Pattern:** Fenwick tree, Difference array

**How to recognize it:** Both the change and the question cover a **range**, they are mixed, and both are about addition and sums.

**Brute force:** Change each element of the range, and add up each range: O(n) per operation.

**Key idea:** Use the formula of section 7: `prefix(x) = (x + 1) * diff.prefixSum(x) - weighted.prefixSum(x)`.

**Dry run:** the table shows the stored differences, not the tree cells.

| Operation | d[1..5] | d[j] * j | Real values |
|---|---|---|---|
| start | `0 0 0 0 0` | `0 0 0 0 0` | `0 0 0 0 0` |
| `rangeAdd(2,4,3)` | `0 3 0 0 -3` | `0 6 0 0 -15` | `0 3 3 3 0` |
| `rangeAdd(1,3,2)` | `2 3 0 -2 -3` | `2 6 0 -8 -15` | `2 5 5 3 0` |

For `rangeSum(2,5)`: `prefix(5) = 6 * 0 - (-15) = 15` and `prefix(1) = 2 * 2 - 2 = 2`. The difference is 13.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Fenwick {
    vector<long long> tree;
    explicit Fenwick(int n) : tree(n + 1, 0) {}
    void add(int i, long long delta) {  // does nothing when i = n + 1
        for (; i < (int)tree.size(); i += i & -i) tree[i] += delta;
    }
    long long prefixSum(int i) const {
        long long sum = 0;
        for (; i > 0; i -= i & -i) sum += tree[i];
        return sum;
    }
};

class RangeFenwick {
    Fenwick diff, weighted;  // d[j] and d[j] * j
    long long prefix(int x) const { return (x + 1) * diff.prefixSum(x) - weighted.prefixSum(x); }

public:
    explicit RangeFenwick(int n) : diff(n), weighted(n) {}
    void rangeAdd(int l, int r, long long v) {
        diff.add(l, v);
        diff.add(r + 1, -v);
        weighted.add(l, v * l);
        weighted.add(r + 1, -v * (r + 1));  // r + 1, because that is where d changes
    }
    long long rangeSum(int l, int r) const { return prefix(r) - prefix(l - 1); }
    long long get(int i) const { return diff.prefixSum(i); }
};

int main() {
    RangeFenwick values(5);
    values.rangeAdd(2, 4, 3);
    values.rangeAdd(1, 3, 2);
    assert(values.rangeSum(2, 5) == 13);
    assert(values.rangeSum(3, 4) == 8 && values.get(4) == 3 && values.get(5) == 0);

    RangeFenwick one(1);
    one.rangeAdd(1, 1, -2000000000LL);
    one.rangeAdd(1, 1, -2000000000LL);
    assert(one.rangeSum(1, 1) == -4000000000LL);

    mt19937 random(11);
    for (int round = 0; round < 300; round++) {
        int n = random() % 20 + 1;
        RangeFenwick fenwick(n);
        vector<long long> model(n + 1, 0);
        for (int step = 0; step < 50; step++) {
            int l = random() % n + 1, r = random() % n + 1;
            if (l > r) swap(l, r);
            if (random() % 2) {
                int v = (int)(random() % 41) - 20;
                fenwick.rangeAdd(l, r, v);
                for (int i = l; i <= r; i++) model[i] += v;
            }
            assert(fenwick.rangeSum(l, r) == accumulate(model.begin() + l, model.begin() + r + 1, 0LL));
            assert(fenwick.get(l) == model[l]);
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(log n) for each operation, because each does a constant number of tree walks. O(n) space.

**Follow-up:** "The array does not start at zero." Keep a normal prefix sum array of the start values, and add its range sum to the answer.

### P3. k-th smallest with binary descent (Classic, Medium)

**Problem:** Keep a collection of integers from 1 to `m` (`m >= 1`), with copies allowed. Support insert, erase one copy, "how many are smaller than `v`", and "what is the k-th smallest", where `1 <= k <= size`.

**Example:** With `m = 8`, insert 2, 2, 5, 7, 7, 7. The 4th smallest is `7` and the 3rd is `5`. After erasing 5, the 3rd is `7`.

**Pattern:** Fenwick tree, K-th by counting

**How to recognize it:** A collection that changes, questions about **rank** (k-th, median), and values from a small or known range.

**Brute force:** Keep a sorted vector. The k-th is O(1), but each insert or erase moves O(n) elements.

**Key idea:** Count the copies of each value in a Fenwick tree, and walk down it as in section 10.

**Dry run:** `kth(4)`, with `m = 8`. The counts of values 1..8 are `0 2 0 0 1 0 3 0`, so the tree is `0 2 0 2 1 1 3 6`.

| step | Cell `pos + step` | Its sum | Still need | Jump? | pos, need after |
|---|---|---|---|---|---|
| 8 | 8 | 6 | 4 | no, 6 is not below 4 | 0, 4 |
| 4 | 4 | 2 | 4 | yes | 4, 2 |
| 2 | 6 | 1 | 2 | yes | 6, 1 |
| 1 | 7 | 3 | 1 | no | 6, 1 |

The answer is `pos + 1 = 7`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class OrderedCounter {
    int m, total = 0, topStep = 1;
    vector<int> tree, copies;

    void add(int v, int delta) {
        copies[v] += delta;
        total += delta;
        for (; v <= m; v += v & -v) tree[v] += delta;
    }

public:
    explicit OrderedCounter(int maxValue) : m(maxValue), tree(m + 1, 0), copies(m + 1, 0) {
        while (topStep * 2 <= m) topStep *= 2;
    }
    void insert(int v) { add(v, 1); }
    bool erase(int v) {  // removes one copy; a negative count would break kth
        if (copies[v] == 0) return false;
        add(v, -1);
        return true;
    }
    int size() const { return total; }
    int countLess(int v) const {
        int sum = 0;
        for (int i = v - 1; i > 0; i -= i & -i) sum += tree[i];
        return sum;
    }
    int kth(int k) const {
        int pos = 0;  // the prefix count up to pos is always below the original k
        for (int step = topStep; step > 0; step /= 2) {
            if (pos + step <= m && tree[pos + step] < k) {
                pos += step;
                k -= tree[pos];  // these copies are all smaller than the answer
            }
        }
        return pos + 1;
    }
};

int main() {
    OrderedCounter bag(8);
    for (int v : {2, 2, 5, 7, 7, 7}) bag.insert(v);
    assert(bag.kth(4) == 7 && bag.kth(3) == 5 && bag.countLess(7) == 3);
    assert(bag.erase(5) && !bag.erase(5));
    assert(bag.kth(3) == 7 && bag.size() == 5);

    OrderedCounter tiny(1);
    tiny.insert(1);
    assert(tiny.kth(1) == 1 && tiny.countLess(1) == 0);

    mt19937 random(5);
    for (int round = 0; round < 300; round++) {
        int m = random() % 20 + 1;
        OrderedCounter counter(m);
        multiset<int> model;
        for (int step = 0; step < 60; step++) {
            int v = random() % m + 1;
            if (random() % 3) {
                counter.insert(v);
                model.insert(v);
            } else {
                auto found = model.find(v);
                assert(counter.erase(v) == (found != model.end()));
                if (found != model.end()) model.erase(found);
            }
            assert(counter.size() == (int)model.size());
            assert(counter.countLess(v) == distance(model.begin(), model.lower_bound(v)));
            int k = 0;
            for (int expected : model) assert(counter.kth(++k) == expected);
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(log m) for `insert`, `erase`, `countLess` and `kth`. O(m) space.

**Follow-up:** "What is the median?" Call `kth((size() + 1) / 2)` for the lower median. "Values up to 10^9?" Compress them if all are known in advance, else use an [order statistics tree](07-order-statistics-and-pbds.md).

### P4. Create Sorted Array through Instructions ([LeetCode 1649](https://leetcode.com/problems/create-sorted-array-through-instructions/), Hard)

**Problem:** Insert the numbers one by one into a sorted list. The cost of one insert is the smaller of two counts: the elements already there that are strictly less, and those strictly greater. Return the total cost modulo 10^9 + 7. There are 1 to 10^5 numbers, each from 1 to 10^5.

**Example:** `[2,5,5,1,4,3]` gives `4`. Only inserting 4 and 3 costs anything, 2 each.

**Pattern:** Fenwick tree

**How to recognize it:** For each element you need how many **earlier** elements are smaller and greater. Values are small enough to be positions.

**Brute force:** Scan all earlier elements: O(n^2), too slow for n = 10^5.

**Key idea:** A tree of counts. Before inserting `x` as element number `i` (0-based), `smaller = prefix(x - 1)` and `greater = i - prefix(x)`. Equal values are in neither count.

**Dry run:**

| i | x | smaller = prefix(x - 1) | prefix(x) | greater = i - prefix(x) | Cost | Total |
|---|---|---|---|---|---|---|
| 0 | 2 | 0 | 0 | 0 | 0 | 0 |
| 1 | 5 | 1 | 1 | 0 | 0 | 0 |
| 2 | 5 | 1 | 2 | 0 | 0 | 0 |
| 3 | 1 | 0 | 0 | 3 | 0 | 0 |
| 4 | 4 | 2 | 2 | 2 | 2 | 2 |
| 5 | 3 | 2 | 2 | 3 | 2 | 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int createSortedArray(vector<int>& instructions) {
        int m = *max_element(instructions.begin(), instructions.end());
        vector<int> tree(m + 1, 0);
        auto prefix = [&](int i) {
            int sum = 0;
            for (; i > 0; i -= i & -i) sum += tree[i];
            return sum;
        };
        long long total = 0;  // can reach about n * n / 4
        for (int i = 0; i < (int)instructions.size(); i++) {
            int x = instructions[i];
            total += min(prefix(x - 1), i - prefix(x));  // ask before inserting
            for (int p = x; p <= m; p += p & -p) tree[p]++;
        }
        return total % 1000000007;
    }
};

int run(vector<int> instructions) { return Solution().createSortedArray(instructions); }

int main() {
    assert(run({2, 5, 5, 1, 4, 3}) == 4);
    assert(run({1, 3, 3, 3, 2, 4, 2, 1, 2}) == 4);
    assert(run({7}) == 0);
    assert(run({4, 4, 4}) == 0);  // equal values cost nothing
    // 1, 100000, 2, 99999, ...: element i costs i / 2. Total 49999 * 50000 = 2499950000.
    vector<int> zigzag;
    for (int low = 1, high = 100000; low < high; low++, high--) {
        zigzag.push_back(low);
        zigzag.push_back(high);
    }
    assert(run(zigzag) == 499949986);
    cout << "All tests passed\n";
}
```

**Complexity:** O(m + n log m) time: build the tree, then two queries and one update for each element. O(m) space, where `m` is the largest value.

**Follow-up:** "Values up to 10^9?" Compress them first. The costs depend only on the order of the values.

### P5. Count Good Triplets in an Array ([LeetCode 2179](https://leetcode.com/problems/count-good-triplets-in-an-array/), Hard)

**Problem:** `nums1` and `nums2` are two orderings of the numbers 0 to n - 1, with `3 <= n <= 10^5`. Count the sets of three values that appear in the same left to right order in both arrays.

**Example:** `nums1 = [4,0,1,3,2]` and `nums2 = [4,1,0,2,3]` give `4`: (4,0,3), (4,0,2), (4,1,3) and (4,1,2).

**Pattern:** Fenwick tree, Contribution technique

**How to recognize it:** "Same order in both arrays" is two conditions. Relabeling removes one of them. Then it is "count increasing triplets", and `n` up to 10^5 rules out checking every pair.

**Brute force:** Try every triple of positions: O(n^3).

**Key idea:** Replace each value in `nums1` by its position in `nums2`. Call the new array `b`. You now count `i < j < k` with `b[i] < b[j] < b[k]`. Fix the **middle** element, with value `v = b[j]`:

- `left` = earlier values below `v`, from the tree.
- Earlier values above `v` number `j - left`.
- `b` holds each of 0 to n - 1 once, so `n - 1 - v` values are above `v` in total. Therefore `right = (n - 1 - v) - (j - left)`.

The element `b[j]` is the middle of `left * right` triplets.

**Dry run:** here `b = [0,2,1,4,3]`.

| j | v | left | Earlier above v | right | left * right |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 4 | 0 |
| 1 | 2 | 1 | 0 | 2 | 2 |
| 2 | 1 | 1 | 1 | 2 | 2 |
| 3 | 4 | 3 | 0 | 0 | 0 |
| 4 | 3 | 3 | 1 | 0 | 0 |

The total is 4.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    long long goodTriplets(vector<int>& nums1, vector<int>& nums2) {
        int n = nums1.size();
        vector<int> position(n), tree(n + 1, 0);  // value v is stored at tree position v + 1
        for (int i = 0; i < n; i++) position[nums2[i]] = i;
        long long total = 0;
        for (int j = 0; j < n; j++) {
            int v = position[nums1[j]];
            int left = 0;
            for (int i = v; i > 0; i -= i & -i) left += tree[i];  // earlier values 0..v-1
            int right = (n - 1 - v) - (j - left);
            total += (long long)left * right;
            for (int i = v + 1; i <= n; i += i & -i) tree[i]++;
        }
        return total;
    }
};

long long run(vector<int> a, vector<int> b) { return Solution().goodTriplets(a, b); }

int main() {
    assert(run({4, 0, 1, 3, 2}, {4, 1, 0, 2, 3}) == 4);
    assert(run({2, 0, 1, 3}, {0, 1, 2, 3}) == 1);
    assert(run({0, 1, 2}, {2, 1, 0}) == 0);  // opposite orders
    vector<int> same(100000);
    iota(same.begin(), same.end(), 0);
    assert(run(same, same) == 166661666700000LL);  // every triple: n(n-1)(n-2)/6
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time, with one query and one update for each element. O(n) space.

### P6. Make Array Empty ([LeetCode 2659](https://leetcode.com/problems/make-array-empty/), Hard)

**Problem:** The array holds 1 to 10^5 distinct integers. In one operation, you remove the first element if it is the smallest one left. Otherwise you move it to the end. Count the operations until the array is empty.

**Example:** `[5,1,4,2,3]` takes `8` operations: 5 removals and 3 moves to the end.

**Pattern:** Fenwick tree, Sorting

**How to recognize it:** A simulation of removals that is too slow to run. The removal order is known (sorted order). You only need to count the **surviving** elements between two removals.

**Brute force:** Simulate with a queue: O(n^2) operations in the worst case.

**Key idea:** See the array as a circle with a pointer that skips removed elements. From the previous removal to the next target, each living element that the pointer reaches costs one operation, the target included. Keep 1 for living and 0 for removed in a Fenwick tree.

- Target `q` after `previous`: count the living positions in `(previous, q]`.
- Target before `previous`: the pointer wraps. Count all living positions, minus those in `(q, previous]`.

**Dry run:** on `[5,1,4,2,3]`, with 1-based positions. `previous` starts at 0.

| Target value | Position q | previous | Living positions reached | Operations | Total |
|---|---|---|---|---|---|
| 1 | 2 | 0 | 1, 2 | 2 | 2 |
| 2 | 4 | 2 | 3, 4 | 2 | 4 |
| 3 | 5 | 4 | 5 | 1 | 5 |
| 4 | 3 | 5 | wraps: 1, 3 | 2 | 7 |
| 5 | 1 | 3 | wraps: 1 | 1 | 8 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    long long countOperationsToEmptyArray(vector<int>& nums) {
        int n = nums.size();
        vector<int> order(n), tree(n + 1);
        iota(order.begin(), order.end(), 1);  // positions 1..n
        sort(order.begin(), order.end(), [&](int a, int b) { return nums[a - 1] < nums[b - 1]; });
        for (int i = 1; i <= n; i++) tree[i] = i & -i;  // all living: a cell equals its block size
        auto prefix = [&](int i) {
            int sum = 0;
            for (; i > 0; i -= i & -i) sum += tree[i];
            return sum;
        };
        long long total = 0;
        int previous = 0, alive = n;
        for (int q : order) {
            if (q > previous) total += prefix(q) - prefix(previous);
            else total += alive - (prefix(previous) - prefix(q));
            for (int i = q; i <= n; i += i & -i) tree[i]--;
            alive--;
            previous = q;
        }
        return total;
    }
};

long long run(vector<int> nums) { return Solution().countOperationsToEmptyArray(nums); }

int main() {
    assert(run({5, 1, 4, 2, 3}) == 8);
    assert(run({3, 4, -1}) == 5);
    assert(run({7}) == 1);
    vector<int> falling(100000);
    for (int i = 0; i < 100000; i++) falling[i] = -i;
    assert(run(falling) == 5000050000LL);  // n + (n-1) + ... + 1
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time, for the sort and n rounds of tree walks. O(n) space.

**Follow-up:** "Can you drop the tree?" Yes. Start with `n` and list the positions in sorted value order. A smaller position than the one before starts a new lap, which moves every living element once more. So add `n - k`, where `k` are already removed.

## Common pitfalls

1. **Using index 0.** `add(0, v)` never ends, because `0 & -0` is 0. Shift 0-based indexes by 1.
2. **Passing a new value to `add`.** `add(i, val)` increases the element. To set it, keep the old values and call `add(i, val - old[i])`.
3. **`int` overflow.** Sums, `v * l` and `left * right` can pass about 2 billion. Use `long long`.
4. **Wrong size.** A tree indexed by value needs the largest value (or the number of ranks) as its size, not the array length.
5. **`total - prefix(x - 1)` for "greater".** It also counts the copies equal to `x`. Use `total - prefix(x)`.
6. **`<=` in the descent.** With `tree[pos + step] <= k` you can jump past the k-th item. Jump only when the sum is **below** `k`.

## Practice list

- [ ] [Range Sum Query - Mutable](https://leetcode.com/problems/range-sum-query-mutable/) (LeetCode 307, Medium): the basic tree.
- [ ] [Queries on a Permutation With Key](https://leetcode.com/problems/queries-on-a-permutation-with-key/) (LeetCode 1409, Medium): leave empty slots in front, and mark the used ones.
- [ ] [Count Number of Teams](https://leetcode.com/problems/count-number-of-teams/) (LeetCode 1395, Medium): fix the middle one, count both sides.
- [ ] [Queue Reconstruction by Height](https://leetcode.com/problems/queue-reconstruction-by-height/) (LeetCode 406, Medium): shortest first (ties: larger k first), each takes empty slot number k + 1.
- [ ] [Count of Smaller Numbers After Self](https://leetcode.com/problems/count-of-smaller-numbers-after-self/) (LeetCode 315, Hard): code the table of section 9.
- [ ] [Number of Pairs Satisfying Inequality](https://leetcode.com/problems/number-of-pairs-satisfying-inequality/) (LeetCode 2426, Hard): subtract the arrays, then count earlier values up to a limit.

## Interview questions

<details>
<summary><strong>Q1. What does tree[i] store, and why are both operations O(log n)?</strong></summary>

The sum of a block that ends at `i`. Its length is the lowest 1 bit of `i`. A query removes one 1 bit at each step. In an update, the lowest bit at least doubles at each step.

</details>

<details>
<summary><strong>Q2. When do you choose a Fenwick tree over a segment tree?</strong></summary>

For point changes with sums or counts, because the code is short. I switch to a segment tree for range minimum with arbitrary updates, range assignment, or a custom summary in each node.

</details>

<details>
<summary><strong>Q3. How do you support range addition and range sum?</strong></summary>

With differences `d`, a prefix sum is `(x + 1)` times the sum of `d[j]`, minus the sum of `d[j] * j`. I keep one tree for each sum.

</details>

<details>
<summary><strong>Q4. How do you find the k-th smallest in O(log n)?</strong></summary>

I keep counts indexed by value and try jumps of decreasing powers of two. Each cell I test is exactly the block of that jump. I jump only if the count stays below k.

</details>
