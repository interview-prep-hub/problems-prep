# Matrix Problems

> **Level:** Beginner · **Priority:** T1 · **Time:** 300 min · **Read first:** [Arrays from zero](01-arrays-from-zero.md) · **Next:** [Simulation, enumeration and brainteasers](06-simulation-and-enumeration.md)

A **matrix** is a table of values with rows and columns. This chapter teaches the position math, walking orders and memory tricks that matrix questions need.

## Quick revision

- `matrix[r][c]` means row `r`, column `c`. With m rows and n columns, `m = matrix.size()` and `n = matrix[0].size()` (needs `m >= 1`).
- Flatten a cell to one number with `id = r * n + c`. Go back with `r = id / n` and `c = id % n`.
- **Direction arrays** let one loop handle all neighbors. Check the bounds before you read.
- A **layer** is one ring of cells. A spiral peels the layers from outside to inside.
- **Spiral order:** keep four borders (`top`, `bottom`, `left`, `right`), or walk and turn right when blocked.
- **Rotate 90 degrees clockwise:** transpose, then reverse every row.
- **Rotate 90 degrees counterclockwise:** transpose, then reverse the order of the rows.
- Cells on one **diagonal** (top-left to bottom-right) share `r - c`.
- Cells on one **anti-diagonal** (top-right to bottom-left) share `r + c`.
- **The whole matrix is one sorted list:** binary search on `id`. O(log(m * n)).
- **Only rows and columns are sorted:** staircase search from the top-right corner. O(m + n).
- **O(1) extra space for row and column marks:** store the marks in the first row and the first column.
- **All cells change at the same time:** keep the old and the new value in the same cell, in different bits.
- **Sparse matrix** (mostly zeros): store only the non-zero values, as triplets or in compressed sparse row form.
- **Swaps of whole rows and columns** keep the cells of a line together. Look for what they can never change.

## How to recognize it

Ask these four questions. If all four answers are yes, the tools in this chapter are enough.

1. Is the input a grid, where the position of a value matters?
2. Do you know the order of visiting before you start? Or, in a sorted matrix, can one comparison remove many cells, such as half of them or a whole row?
3. Does each result depend only on a fixed set of cells, such as a row, a column, a diagonal or the direct neighbors? (For a search, skip this.)
4. Can you solve it without choosing between many paths and without finding connected regions?

| Words in the problem | What they tell you |
|---|---|
| "transpose", "flip", "mirror" | A formula maps each old position to a new one |
| "reshape", "shift every element by k", "read the grid row by row" | Work with the flat index `r * n + c` |
| "spiral order" | Four borders, or turn right when blocked |
| "ring", "layer", "border" | Loop over layers, one ring at a time |
| "rotate by 90 degrees, in place" | Transpose, then reverse |
| "diagonal from top-left to bottom-right" | Group or compare by `r - c` |
| "anti-diagonal", "diagonal order", zigzag pictures | Group by `r + c` |
| "adjacent", "the 8 surrounding cells" | Direction arrays with a bounds check |
| "if a cell is 0, clear its whole row and column" | Mark rows and columns first, change cells later |
| "all cells update at the same time" plus "in place" | Encode the old and the new state in one cell |
| "each row is sorted, and each row starts after the previous row ends" | Binary search on the flat index |
| "rows are sorted and columns are sorted" | Staircase search |
| "sparse", "most elements are zero" | Store and visit only the non-zero values |
| A grid far too big to build, few filled cells, "same row, column or diagonal" | Count per line: `r`, `c`, `r - c`, `r + c` (P15) |
| "swap any two rows or any two columns" | Find what swaps cannot change, then handle rows and columns separately (P16) |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "number of islands", "connected cells", "fill a region" | [Grid graphs](../08-graphs/03-grid-graphs.md) | You do not know the visiting order. The cells decide it, so you need DFS or BFS. |
| "fewest steps through a maze" | [BFS shortest path patterns](../08-graphs/04-bfs-shortest-path-patterns.md) | You must try paths level by level. |
| "number of paths" or "cheapest path", moving only right or down | [Grid DP](../09-dynamic-programming/03-grid-dp.md) | Each cell's answer is built from the answers of earlier cells. |
| Many questions about the sum of a rectangle | [Prefix sums](../05-core-patterns/06-prefix-sums.md) | 2D prefix sums answer each question in O(1). |
| Many updates that add to a whole rectangle | [Difference arrays](../05-core-patterns/07-difference-array-and-sweep-line.md) | You change a few corners for each update, not every cell. |
| "find a word by walking cells", "place queens" | [Backtracking: constraint search](../06-recursion-backtracking-greedy/04-backtracking-constraint-search.md) | You make choices and undo them. |
| "k-th smallest" in a sorted matrix | [K-way merge](../05-core-patterns/16-k-way-merge.md) or [binary search on the answer](../04-sorting-searching/07-binary-search-on-answer.md) | You search for a rank, not for a known value. |

## 1. The idea in plain English

Think of the seats in a cinema. Each seat has a row number and a seat number in that row. The two numbers together name exactly one seat. A matrix works the same way.

```text
          c=0  c=1  c=2  c=3
    r=0    1    2    3    4
    r=1    5    6    7    8       3 rows and 4 columns: a 3 x 4 matrix
    r=2    9   10   11   12       matrix[1][2] is 7
```

In C++ you usually get a `vector<vector<int>>`. The outer vector holds the rows. Visiting every cell takes two nested loops and O(m * n) time. If you must look at every cell, you cannot do better. So the questions are usually about visiting **in the right order**, working **in place** (inside the input, with little extra memory), or **skipping cells** because the matrix is sorted or mostly zero.

## 2. Row and column math

### The flat index

Read the matrix above row by row, and number the cells from 0. Every full row above row `r` holds `n` cells. So the number of cell `(r, c)` is:

```text
id = r * n + c          cell (1, 2):  1 * 4 + 2 = 6
r  = id / n             id 6:         6 / 4 = 1
c  = id % n             id 6:         6 % 4 = 2
```

All three lines use `n`, the number of **columns**.

### Moving a cell to a new position

The table says where the value at `(r, c)` of an m x n matrix lands.

| Operation | (r, c) goes to | New shape |
|---|---|---|
| Transpose (rows become columns) | (c, r) | n x m |
| Mirror left to right | (r, n - 1 - c) | m x n |
| Flip top to bottom | (m - 1 - r, c) | m x n |
| Rotate 90 degrees clockwise | (c, m - 1 - r) | n x m |
| Rotate 90 degrees counterclockwise | (n - 1 - c, r) | n x m |
| Rotate 180 degrees | (m - 1 - r, n - 1 - c) | m x n |

Check a formula on one corner of a small matrix.

Two more formulas:

- A cell is on the **border** if `r == 0`, `r == m - 1`, `c == 0` or `c == n - 1`.
- In a 9 x 9 Sudoku board, the 3 x 3 box of a cell is `(r / 3) * 3 + c / 3`.

## 3. Direction arrays

A cell has up to 4 neighbors that share a side, and up to 8 if you count the corners.

Store each move as a change in the row and a change in the column. Then one loop handles every direction, with no copied `if` blocks.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

bool inside(const vector<vector<int>>& grid, int r, int c) {
    return r >= 0 && r < (int)grid.size() && c >= 0 && c < (int)grid[0].size();
}

// Sum of the neighbors that share a side with (r, c).
long long sideSum(const vector<vector<int>>& grid, int r, int c) {
    const int dr[4] = {0, 1, 0, -1};  // right, down, left, up: clockwise order
    const int dc[4] = {1, 0, -1, 0};
    long long total = 0;
    for (int d = 0; d < 4; d++) {
        int nr = r + dr[d], nc = c + dc[d];
        if (inside(grid, nr, nc)) total += grid[nr][nc];  // check first, read second
    }
    return total;
}

int main() {
    vector<vector<int>> grid = {{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};
    assert(sideSum(grid, 1, 1) == 20);  // 2 + 4 + 6 + 8
    assert(sideSum(grid, 0, 0) == 6);   // corner: only 2 and 4
    assert(sideSum({{7}}, 0, 0) == 0);  // no neighbors at all
    cout << "All tests passed\n";
}
```

For 8 directions, add the four diagonal moves, or loop over both steps from -1 to 1 and skip `(0, 0)`. The order "right, down, left, up" is useful: `d = (d + 1) % 4` means "turn right", which is what a spiral walk does.

## 4. Walking in layers

A **layer** is one ring of cells around the matrix. Peel the outer ring, and a smaller matrix is left.

```text
    0 0 0 0 0         the numbers show the layer of each cell
    0 1 1 1 0
    0 1 2 1 0         layer k has: top = k, bottom = m - 1 - k,
    0 1 1 1 0                      left = k, right  = n - 1 - k
    0 0 0 0 0
```

There are `(min(m, n) + 1) / 2` layers. The last layer may be a single row, a single column or a single cell. These thin layers cause many spiral bugs, because "the top side" and "the bottom side" are then the same cells.

## 5. Transpose and reverse for rotation

To **transpose** is to turn rows into columns: the value at `(r, c)` moves to `(c, r)`. A rotation is a transpose followed by a simple reverse.

```text
    original       transpose      then reverse every row    (90 clockwise)
    1 2 3          1 4 7          7 4 1
    4 5 6    ->    2 5 8    ->    8 5 2
    7 8 9          3 6 9          9 6 3
```

| Rotation | Step 1 | Step 2 |
|---|---|---|
| 90 clockwise | Transpose | Reverse every row |
| 90 counterclockwise | Transpose | Reverse the order of the rows |
| 180 | Reverse the order of the rows | Reverse every row |

Why does the first line work? Transpose sends `(r, c)` to `(c, r)`. Reversing the row then sends it to `(c, n - 1 - r)`. That is the clockwise formula in section 2.

For a square matrix, every step only swaps pairs of cells, so it needs O(1) extra memory.

## 6. Diagonals: r + c and r - c

Write `r - c` and `r + c` into each cell of a 3 x 4 matrix:

```text
        r - c                      r + c
     0  -1  -2  -3               0  1  2  3
     1   0  -1  -2               1  2  3  4
     2   1   0  -1               2  3  4  5
```

- Two cells are on the same top-left to bottom-right diagonal **exactly when** they have the same `r - c`. One step down and right adds 1 to both `r` and `c`, so the difference stays. In the other direction, if the differences are equal, then the row gap equals the column gap. So you can walk diagonally from one cell to the other.
- In the same way, cells on one top-right to bottom-left anti-diagonal share `r + c`.
- An m x n matrix has `m + n - 1` diagonals of each kind.
- `r - c` can be negative. To use it as an array index, use `r - c + n - 1`, which goes from 0 to `m + n - 2`.
- In a square matrix, the **main diagonal** is `r == c`. The **secondary diagonal** is `r + c == n - 1`.

## 7. Searching a sorted matrix

First read exactly what is sorted. It decides the method.

| What the problem promises | Method | Time |
|---|---|---|
| Rows sorted, and each row starts after the previous row ends | Binary search on the flat index (P11) | O(log(m * n)) |
| Rows sorted and columns sorted, nothing more | Staircase search (P12) | O(m + n) |
| Only the rows are sorted | Binary search in each row | O(m log n) |
| Nothing is sorted | Look at every cell | O(m * n) |

**Staircase search** starts at the top-right corner. That value is the largest in its row and the smallest in its column. So one comparison removes a whole column (the value is too big) or a whole row (it is too small). The path goes only left and down.

## 8. Using the matrix as its own memory

Some problems forbid a second matrix. Then you must find free space inside the input.

**First row and first column as markers.** If you need one yes or no flag for every row and every column, you need `m + n` flags. The first column has one cell per row, and the first row has one cell per column. Use those cells. You must first save what you need from them (P8).

**In-place state encoding.** Suppose each cell is 0 or 1, and every new value depends on the **old** values of its neighbors. If you overwrite a cell, its neighbors read the wrong value. An `int` has many bits, so store both: bit 0 is the old value and bit 1 is the new one. (See [bit manipulation](../05-core-patterns/17-bit-manipulation.md) for `&`, `|` and `>>`.)

So a stored 1 (binary 01) means "was 1, will be 0", and a stored 2 (binary 10) means "was 0, will be 1". Read the old value with `x & 1`. After all cells are decided, one more pass does `x >>= 1`, which keeps only the new value (P13).

## 9. Sparse matrix forms

A matrix is **sparse** when most of its values are zero. Think of a table of 10,000 users and 10,000 films, where each user rated two films. The full (**dense**) table has 100,000,000 cells. Only 20,000 of them hold information. Sparse forms store only those.

### Triplet form

Keep a list of `(row, column, value)`, one entry for each non-zero value.

```text
dense 3 x 4          triplets (row, col, value)
0 0 5 0              (0, 2, 5)
8 0 0 3              (1, 0, 8)
0 0 0 0              (1, 3, 3)
```

It is easy to build: append entries in any order, then sort them once. But to find row `r`, you must search the list.

### Compressed sparse row (CSR)

In a list sorted by row, the row number repeats. CSR replaces the row numbers with one start position for each row.

```text
position    0  1  2
values   = [5, 8, 3]          the non-zero values, row by row
colIndex = [2, 0, 3]          the column of each value
rowStart = [0, 1, 3, 3]       m + 1 numbers

row r owns the positions rowStart[r] to rowStart[r + 1] - 1
so row 1 owns positions 1 and 2, and row 2 owns nothing
```

| With k non-zeros in an m x n matrix | Sorted triplets | CSR |
|---|---|---|
| Numbers stored (dense form: m * n) | 3k | 2k + m + 1 |
| Read one cell | O(log k) | O(log of the entries in that row) |
| Find the start of a row | O(log k) | O(1) |
| Insert or remove an entry | O(k) | O(k + m) |
| Multiply by a vector | O(k + m) | O(k + m) |

Use triplets while you collect data. Use CSR when the matrix rarely changes and you read it often. Its column version is called **compressed sparse column**.

### Full implementation and state after each operation

Start with the 3 x 4 matrix above.

```text
operation                rowStart       colIndex       values
fromDense                [0,1,3,3]      [2,0,3]        [5,8,3]
set(2, 1, 7)   insert    [0,1,3,4]      [2,0,3,1]      [5,8,3,7]
set(0, 0, 4)   insert    [0,2,4,5]      [0,2,0,3,1]    [4,5,8,3,7]
set(1, 3, 9)   update    [0,2,4,5]      [0,2,0,3,1]    [4,5,8,9,7]
set(0, 2, 0)   remove    [0,1,3,4]      [0,0,3,1]      [4,8,9,7]
get(1, 3) -> 9           unchanged
get(2, 2) -> 0           not stored, so it is zero
multiply([1,2,3,4])      returns [4, 44, 14]
toTriplets()             returns (0,0,4) (1,0,8) (1,3,9) (2,1,7)
transpose()    new 4 x 3 [0,2,3,3,4]    [0,1,2,1]      [4,8,7,9]
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Triplet {
    int row, col, value;
};

// Compressed sparse row. Every r and c passed in must be inside the matrix.
struct SparseMatrix {
    int rows, cols;
    vector<int> rowStart, colIndex, values;

    // entries: sorted by (row, col), no position twice, no zero value
    SparseMatrix(int m, int n, const vector<Triplet>& entries) : rows(m), cols(n), rowStart(m + 1, 0) {
        for (const Triplet& t : entries) {
            rowStart[t.row + 1]++;  // first count the entries of each row
            colIndex.push_back(t.col);
            values.push_back(t.value);
        }
        for (int r = 0; r < m; r++) rowStart[r + 1] += rowStart[r];  // counts become starts
    }

    static SparseMatrix fromDense(const vector<vector<int>>& dense) {
        int m = dense.size(), n = m == 0 ? 0 : dense[0].size();
        vector<Triplet> entries;
        for (int r = 0; r < m; r++)
            for (int c = 0; c < n; c++)
                if (dense[r][c] != 0) entries.push_back({r, c, dense[r][c]});
        return SparseMatrix(m, n, entries);
    }

    // First position in row r whose column is c or larger.
    int find(int r, int c) const {
        auto first = colIndex.begin() + rowStart[r];
        auto last = colIndex.begin() + rowStart[r + 1];
        return lower_bound(first, last, c) - colIndex.begin();
    }

    int get(int r, int c) const {
        int pos = find(r, c);
        return pos < rowStart[r + 1] && colIndex[pos] == c ? values[pos] : 0;
    }

    void set(int r, int c, int value) {
        int pos = find(r, c);
        bool stored = pos < rowStart[r + 1] && colIndex[pos] == c;
        if (stored && value != 0) {  // update: the shape does not change
            values[pos] = value;
            return;
        }
        if (!stored && value == 0) return;
        if (stored) {  // the new value is 0, so remove the entry
            colIndex.erase(colIndex.begin() + pos);
            values.erase(values.begin() + pos);
        } else {
            colIndex.insert(colIndex.begin() + pos, c);
            values.insert(values.begin() + pos, value);
        }
        for (int i = r + 1; i <= rows; i++) rowStart[i] += stored ? -1 : 1;  // later rows shift
    }

    vector<long long> multiply(const vector<int>& x) const {  // x has cols numbers
        vector<long long> result(rows, 0);
        for (int r = 0; r < rows; r++)
            for (int p = rowStart[r]; p < rowStart[r + 1]; p++)
                result[r] += (long long)values[p] * x[colIndex[p]];
        return result;
    }

    vector<Triplet> toTriplets() const {
        vector<Triplet> entries;
        for (int r = 0; r < rows; r++)
            for (int p = rowStart[r]; p < rowStart[r + 1]; p++)
                entries.push_back({r, colIndex[p], values[p]});
        return entries;
    }

    SparseMatrix transpose() const {
        vector<vector<Triplet>> byColumn(cols);
        for (const Triplet& t : toTriplets()) byColumn[t.col].push_back({t.col, t.row, t.value});
        vector<Triplet> entries;  // now sorted by new row, then by new column
        for (const auto& group : byColumn) entries.insert(entries.end(), group.begin(), group.end());
        return SparseMatrix(cols, rows, entries);
    }
};

void checkInvariants(const SparseMatrix& s) {
    assert(s.rowStart.front() == 0 && s.rowStart.back() == (int)s.values.size());
    assert(s.colIndex.size() == s.values.size());
    for (int r = 0; r < s.rows; r++) {
        assert(s.rowStart[r] <= s.rowStart[r + 1]);
        for (int p = s.rowStart[r]; p < s.rowStart[r + 1]; p++) {
            assert(s.values[p] != 0);
            if (p > s.rowStart[r]) assert(s.colIndex[p - 1] < s.colIndex[p]);
        }
    }
}

int main() {
    using V = vector<int>;
    SparseMatrix s = SparseMatrix::fromDense({{0, 0, 5, 0}, {8, 0, 0, 3}, {0, 0, 0, 0}});
    assert((s.rowStart == V{0, 1, 3, 3} && s.colIndex == V{2, 0, 3} && s.values == V{5, 8, 3}));
    s.set(2, 1, 7);
    assert((s.rowStart == V{0, 1, 3, 4} && s.values == V{5, 8, 3, 7}));
    s.set(0, 0, 4);
    assert((s.rowStart == V{0, 2, 4, 5} && s.colIndex == V{0, 2, 0, 3, 1}));
    s.set(1, 3, 9);
    assert((s.values == V{4, 5, 8, 9, 7}));
    s.set(0, 2, 0);
    assert((s.rowStart == V{0, 1, 3, 4} && s.colIndex == V{0, 0, 3, 1} && s.values == V{4, 8, 9, 7}));
    assert(s.get(1, 3) == 9 && s.get(2, 2) == 0);
    assert((s.multiply({1, 2, 3, 4}) == vector<long long>{4, 44, 14}));
    vector<Triplet> t = s.toTriplets();
    assert(t.size() == 4 && t[2].row == 1 && t[2].col == 3 && t[2].value == 9);
    SparseMatrix flipped = s.transpose();
    assert((flipped.rowStart == V{0, 2, 3, 3, 4} && flipped.colIndex == V{0, 1, 2, 1}));
    assert((flipped.values == V{4, 8, 7, 9}));

    // Removing a missing entry does nothing.
    SparseMatrix empty(2, 2, {});
    empty.set(1, 1, 0);
    assert(empty.values.empty() && empty.get(1, 1) == 0);

    // Random test against a plain dense matrix.
    mt19937 random(7);
    vector<vector<int>> model(4, V(5, 0));
    SparseMatrix sparse = SparseMatrix::fromDense(model);
    for (int step = 0; step < 2000; step++) {
        int r = random() % 4, c = random() % 5, value = (int)(random() % 5) - 2;
        model[r][c] = value;
        sparse.set(r, c, value);
        checkInvariants(sparse);
        SparseMatrix other = sparse.transpose();
        checkInvariants(other);
        for (int i = 0; i < 4; i++)
            for (int j = 0; j < 5; j++)
                assert(sparse.get(i, j) == model[i][j] && other.get(j, i) == model[i][j]);
    }
    cout << "All tests passed\n";
}
```

`fromDense` costs O(m * n), because it reads every cell. `transpose` costs O(k + m + n). Multiplying two sparse matrices is P14.

## 10. Solved problems

### P1. Transpose Matrix ([LeetCode 867](https://leetcode.com/problems/transpose-matrix/), Easy)

**Problem:** Return the transpose of an m x n matrix: its rows become the columns of the result.

**Example:** `[[1,2,3],[4,5,6]]` gives `[[1,4],[2,5],[3,6]]`. The first row `1 2 3` is now the first column.

**Pattern:** Matrix traversal

**How to recognize it:** The statement tells you where each value goes, so you only need the position formula.

**Key idea:** `result[c][r] = matrix[r][c]`. The result has the **opposite shape**: n rows and m columns.

**Dry run:**

| Read (r, c) | (0,0) | (0,1) | (0,2) | (1,0) | (1,1) | (1,2) |
|---|---|---|---|---|---|---|
| Value | 1 | 2 | 3 | 4 | 5 | 6 |
| Write to (c, r) | (0,0) | (1,0) | (2,0) | (0,1) | (1,1) | (2,1) |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<vector<int>> transpose(vector<vector<int>>& matrix) {
        int m = matrix.size(), n = matrix[0].size();
        vector<vector<int>> result(n, vector<int>(m));  // n rows, m columns
        for (int r = 0; r < m; r++)
            for (int c = 0; c < n; c++)
                result[c][r] = matrix[r][c];
        return result;
    }
};

int main() {
    Solution solution;
    using M = vector<vector<int>>;
    M wide = {{1, 2, 3}, {4, 5, 6}};
    assert((solution.transpose(wide) == M{{1, 4}, {2, 5}, {3, 6}}));
    M single = {{9}};
    assert((solution.transpose(single) == M{{9}}));
    M oneRow = {{1, 2, 3}};  // one row becomes one column
    assert((solution.transpose(oneRow) == M{{1}, {2}, {3}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(m * n) time, because each cell is copied once. O(1) extra space besides the m * n output.

**Follow-up:** "Do it in place." For a square matrix, swap `matrix[r][c]` with `matrix[c][r]` for every `c > r`.

### P2. Reshape the Matrix ([LeetCode 566](https://leetcode.com/problems/reshape-the-matrix/), Easy)

**Problem:** Rebuild an m x n matrix as an r x c matrix, keeping the row-by-row reading order. If the cell counts differ, return the original.

**Example:** `[[1,2],[3,4]]` with `r = 1, c = 4` gives `[[1,2,3,4]]`. With `r = 3, c = 2` nothing changes, because 4 values cannot fill 6 cells.

**Pattern:** Matrix traversal

**How to recognize it:** "Same row-by-row order, new shape." Both matrices are two views of one flat list.

**Key idea:** Walk the flat index `id` from 0 to m * n - 1. Cell `id` is at `(id / n, id % n)` in the old matrix and at `(id / c, id % c)` in the new one. Each side divides by **its own** number of columns.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<vector<int>> matrixReshape(vector<vector<int>>& mat, int r, int c) {
        int m = mat.size(), n = mat[0].size();
        if (m * n != r * c) return mat;
        vector<vector<int>> result(r, vector<int>(c));
        for (int id = 0; id < m * n; id++) {
            result[id / c][id % c] = mat[id / n][id % n];
        }
        return result;
    }
};

int main() {
    Solution solution;
    using M = vector<vector<int>>;
    M square = {{1, 2}, {3, 4}};
    assert((solution.matrixReshape(square, 1, 4) == M{{1, 2, 3, 4}}));
    assert((solution.matrixReshape(square, 3, 2) == square));  // impossible shape
    M wide = {{1, 2, 3}, {4, 5, 6}};  // old and new column counts differ
    assert((solution.matrixReshape(wide, 3, 2) == M{{1, 2}, {3, 4}, {5, 6}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(m * n) time, one step per cell. O(1) extra space besides the output.

### P3. Matrix Diagonal Sum ([LeetCode 1572](https://leetcode.com/problems/matrix-diagonal-sum/), Easy)

**Problem:** In a square matrix, add the values on both diagonals. A cell that is on both counts once.

**Example:** `[[1,2,3],[4,5,6],[7,8,9]]` gives `25`: the main diagonal `1+5+9` and the other cells `3+7`.

**Pattern:** Matrix traversal

**How to recognize it:** The diagonals of a square matrix are fixed positions, so you can compute them.

**Brute force:** Test `r == c || r + c == n - 1` on all cells: O(n^2) for about 2n useful cells.

**Key idea:** Row `i` holds the two diagonal cells `(i, i)` and `(i, n - 1 - i)`. When n is odd, they are the same cell in the middle row, so subtract it once.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int diagonalSum(vector<vector<int>>& mat) {
        int n = mat.size();
        int total = 0;  // safe: n <= 100 and values <= 100
        for (int i = 0; i < n; i++) total += mat[i][i] + mat[i][n - 1 - i];
        if (n % 2 == 1) total -= mat[n / 2][n / 2];  // the center was added twice
        return total;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> odd = {{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};
    assert(solution.diagonalSum(odd) == 25);
    vector<vector<int>> single = {{5}};
    assert(solution.diagonalSum(single) == 5);
    vector<vector<int>> even = {{1, 2}, {3, 4}};  // no shared center
    assert(solution.diagonalSum(even) == 10);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, two cells per row. O(1) space.

### P4. Toeplitz Matrix ([LeetCode 766](https://leetcode.com/problems/toeplitz-matrix/), Easy)

**Problem:** Return true if every top-left to bottom-right diagonal holds one single value.

**Example:** `[[1,2,3],[4,1,2],[5,4,1]]` is true. The diagonals are `5`, `4 4`, `1 1 1`, `2 2` and `3`.

**Pattern:** Matrix traversal

**How to recognize it:** A rule about "every diagonal" is a rule about cells with the same `r - c`.

**Key idea:** Compare each cell with its upper-left neighbor `(r - 1, c - 1)`. If every diagonal is constant, all these pairs are equal. If all these pairs are equal, each diagonal is a chain of equal values. So the two statements mean the same.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool isToeplitzMatrix(vector<vector<int>>& matrix) {
        for (int r = 1; r < (int)matrix.size(); r++) {         // row 0 has nothing above
            for (int c = 1; c < (int)matrix[0].size(); c++) {  // column 0 has nothing left
                if (matrix[r][c] != matrix[r - 1][c - 1]) return false;
            }
        }
        return true;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> good = {{1, 2, 3}, {4, 1, 2}, {5, 4, 1}};
    assert(solution.isToeplitzMatrix(good));
    vector<vector<int>> oneRow = {{1, 2, 3}};  // every diagonal has one cell
    assert(solution.isToeplitzMatrix(oneRow));
    vector<vector<int>> bad = {{1, 2}, {2, 2}};  // diagonal 1, 2
    assert(!solution.isToeplitzMatrix(bad));
    cout << "All tests passed\n";
}
```

**Complexity:** O(m * n) time, one comparison per cell. O(1) space.

**Follow-up:** "Only one row fits in memory." Keep one saved row, and read the next row one value at a time. New value `c` must equal old saved value `c - 1`. One extra variable keeps that old value while you overwrite the row.

### P5. Spiral Matrix ([LeetCode 54](https://leetcode.com/problems/spiral-matrix/), Medium)

**Problem:** Return all values of an m x n matrix in clockwise spiral order, starting at the top-left.

**Example:** `[[1,2,3,4],[5,6,7,8],[9,10,11,12]]` gives `[1,2,3,4,8,12,11,10,9,5,6,7]`.

**Pattern:** Matrix traversal

**How to recognize it:** "Spiral order" means: walk one ring, then the ring inside it. The order is fixed before you see any value.

**Key idea:** Keep four borders around the unread part. Read the top row, then move `top` down. Do the same for the right, bottom and left sides. Before the bottom and left sides, check that something is still unread. Otherwise a single row or column is read twice.

**Dry run:**

| Side | Borders before (top, bottom, left, right) | Reads | Border that moves |
|---|---|---|---|
| top | 0, 2, 0, 3 | 1 2 3 4 | top = 1 |
| right | 1, 2, 0, 3 | 8 12 | right = 2 |
| bottom | 1, 2, 0, 2 | 11 10 9 | bottom = 1 |
| left | 1, 1, 0, 2 | 5 | left = 1 |
| top | 1, 1, 1, 2 | 6 7 | top = 2 |
| right | 2, 1, 1, 2 | nothing | right = 1 |
| bottom | 2 > 1 | skipped | none |
| left | 2, 1, 1, 1 | nothing | left = 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> spiralOrder(vector<vector<int>>& matrix) {
        int top = 0, bottom = (int)matrix.size() - 1;
        int left = 0, right = (int)matrix[0].size() - 1;
        vector<int> order;
        while (top <= bottom && left <= right) {
            for (int c = left; c <= right; c++) order.push_back(matrix[top][c]);
            top++;
            for (int r = top; r <= bottom; r++) order.push_back(matrix[r][right]);
            right--;
            if (top <= bottom) {  // a row is left that the top side did not read
                for (int c = right; c >= left; c--) order.push_back(matrix[bottom][c]);
                bottom--;
            }
            if (left <= right) {  // a column is left that the right side did not read
                for (int r = bottom; r >= top; r--) order.push_back(matrix[r][left]);
                left++;
            }
        }
        return order;
    }
};

int main() {
    Solution solution;
    using V = vector<int>;
    vector<vector<int>> wide = {{1, 2, 3, 4}, {5, 6, 7, 8}, {9, 10, 11, 12}};
    assert((solution.spiralOrder(wide) == V{1, 2, 3, 4, 8, 12, 11, 10, 9, 5, 6, 7}));
    vector<vector<int>> oneRow = {{1, 2, 3}};  // must not walk back along the row
    assert((solution.spiralOrder(oneRow) == V{1, 2, 3}));
    vector<vector<int>> oneColumn = {{1}, {2}, {3}};
    assert((solution.spiralOrder(oneColumn) == V{1, 2, 3}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(m * n) time, because each cell is read once. O(1) extra space besides the output.

### P6. Spiral Matrix II ([LeetCode 59](https://leetcode.com/problems/spiral-matrix-ii/), Medium)

**Problem:** Build an n x n matrix that holds 1 to n^2 in clockwise spiral order.

**Example:** `n = 3` gives `[[1,2,3],[8,9,4],[7,6,5]]`.

**Pattern:** Matrix traversal, Array simulation

**How to recognize it:** Again a spiral, but now you **write**. Empty cells are 0, so the matrix itself shows where you have been.

**Key idea:** The borders of P5 work here too. A second method: walk straight, and **turn right when blocked**. Blocked means the next cell is outside or already filled. Until the matrix is full, one turn always finds a free cell.

**Dry run:** `n = 3`.

```text
right: 1 2 3     then column 3 is outside, turn
down:  4 5       then row 3 is outside, turn
left:  6 7       then column -1 is outside, turn
up:    8         then (0,0) is filled, turn
right: 9         at (1,1), finished
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<vector<int>> generateMatrix(int n) {
        vector<vector<int>> grid(n, vector<int>(n, 0));  // 0 means "not filled yet"
        const int dr[4] = {0, 1, 0, -1};
        const int dc[4] = {1, 0, -1, 0};
        int r = 0, c = 0, d = 0;
        for (int value = 1; value <= n * n; value++) {
            grid[r][c] = value;
            int nr = r + dr[d], nc = c + dc[d];
            if (nr < 0 || nr >= n || nc < 0 || nc >= n || grid[nr][nc] != 0) {
                d = (d + 1) % 4;  // blocked: turn right
                nr = r + dr[d];
                nc = c + dc[d];
            }
            r = nr;  // after the last value this may be a bad cell, but it is never used
            c = nc;
        }
        return grid;
    }
};

int main() {
    Solution solution;
    using M = vector<vector<int>>;
    assert((solution.generateMatrix(3) == M{{1, 2, 3}, {8, 9, 4}, {7, 6, 5}}));
    assert((solution.generateMatrix(1) == M{{1}}));
    // Even n has no single center cell.
    assert((solution.generateMatrix(4) ==
            M{{1, 2, 3, 4}, {12, 13, 14, 5}, {11, 16, 15, 6}, {10, 9, 8, 7}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time, one step per cell. O(1) extra space besides the output.

### P7. Rotate Image ([LeetCode 48](https://leetcode.com/problems/rotate-image/), Medium)

**Problem:** Rotate an n x n matrix 90 degrees clockwise, in place.

**Example:** `[[1,2,3],[4,5,6],[7,8,9]]` becomes `[[7,4,1],[8,5,2],[9,6,3]]`.

**Pattern:** In-place array manipulation

**How to recognize it:** "Rotate" plus "in place" plus a square matrix. No second matrix is allowed, so you must move values by swapping.

**Brute force:** Write `(r, c)` to `(c, n - 1 - r)` of a new matrix. That uses O(n^2) space, which is forbidden.

**Key idea:** Transpose, then reverse every row ([section 5](#5-transpose-and-reverse-for-rotation) shows the picture). In the transpose, visit only `c > r`. If you visit every cell, each pair is swapped twice and nothing changes.

**Another way:** `rotateByLayers` moves four cells at a time around each ring. Its indexes are easier to get wrong.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    void rotate(vector<vector<int>>& matrix) {
        transpose(matrix);
        for (auto& row : matrix) reverse(row.begin(), row.end());
    }

    void rotateByLayers(vector<vector<int>>& m) {
        int n = m.size();
        for (int first = 0; first < n / 2; first++) {
            int last = n - 1 - first;
            for (int i = first; i < last; i++) {  // stop before last: that corner already moved
                int offset = i - first;
                int top = m[first][i];
                m[first][i] = m[last - offset][first];             // left goes to top
                m[last - offset][first] = m[last][last - offset];  // bottom goes to left
                m[last][last - offset] = m[i][last];               // right goes to bottom
                m[i][last] = top;                                  // top goes to right
            }
        }
    }

private:
    void transpose(vector<vector<int>>& matrix) {
        for (int r = 0; r < (int)matrix.size(); r++)
            for (int c = r + 1; c < (int)matrix.size(); c++)  // only above the main diagonal
                swap(matrix[r][c], matrix[c][r]);
    }
};

int main() {
    Solution solution;
    using M = vector<vector<int>>;
    M a = {{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};
    M b = a;
    solution.rotate(a);
    assert((a == M{{7, 4, 1}, {8, 5, 2}, {9, 6, 3}}));
    solution.rotateByLayers(b);
    assert(b == a);
    M single = {{1}};
    solution.rotate(single);
    assert((single == M{{1}}));
    M even = {{1, 2, 3, 4}, {5, 6, 7, 8}, {9, 10, 11, 12}, {13, 14, 15, 16}};  // two layers
    M evenByLayers = even;
    M expected = {{13, 9, 5, 1}, {14, 10, 6, 2}, {15, 11, 7, 3}, {16, 12, 8, 4}};
    solution.rotate(even);
    solution.rotateByLayers(evenByLayers);
    assert(even == expected && evenByLayers == expected);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time, because each cell is moved a constant number of times. O(1) space.

### P8. Set Matrix Zeroes ([LeetCode 73](https://leetcode.com/problems/set-matrix-zeroes/), Medium)

**Problem:** For every cell that is 0 at the start, set its whole row and whole column to 0, in place.

**Example:** in the first grid of the dry run below, the zeros at (1,2) and (2,0) clear rows 1 and 2 and columns 2 and 0. The last grid is the output.

**Pattern:** In-place array manipulation

**How to recognize it:** One cell affects a whole row and column, and the change must be in place. A zero that you write must not be mistaken for an original zero.

**Brute force:** For each zero in a copy, clear its row and column in the original: O(m * n * (m + n)) time, O(m * n) space. Flag arrays need only O(m + n). The follow-up asks for O(1).

**Key idea:** Use the first column as the row flags and the first row as the column flags. They are real data too, so first save two facts: did the first row have a zero, and did the first column? Then work in this order:

1. Save the two facts.
2. For each zero at `r >= 1, c >= 1`, set `matrix[r][0] = 0` and `matrix[0][c] = 0`.
3. Clear the inner cells whose row flag or column flag is 0.
4. Clear the first row and the first column if the saved facts say so. This is last, because step 3 reads them.

**Dry run:** here the first row has no zero, and the first column has one.

```text
input            after step 2     after step 3     after step 4
 1  2  3  4       1  2  0  4       1  2  0  4       0  2  0  4
 5  6  0  8       0  6  0  8       0  0  0  0       0  0  0  0
 0 10 11 12       0 10 11 12       0  0  0  0       0  0  0  0
13 14 15 16      13 14 15 16      13 14  0 16       0 14  0 16
```

You cannot use a special number such as -1 to mean "clear me later": every `int` value is allowed in the input.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    void setZeroes(vector<vector<int>>& matrix) {
        int m = matrix.size(), n = matrix[0].size();
        bool clearFirstRow = false, clearFirstColumn = false;
        for (int c = 0; c < n; c++) if (matrix[0][c] == 0) clearFirstRow = true;
        for (int r = 0; r < m; r++) if (matrix[r][0] == 0) clearFirstColumn = true;

        for (int r = 1; r < m; r++)
            for (int c = 1; c < n; c++)
                if (matrix[r][c] == 0) matrix[r][0] = matrix[0][c] = 0;  // leave a mark

        for (int r = 1; r < m; r++)
            for (int c = 1; c < n; c++)
                if (matrix[r][0] == 0 || matrix[0][c] == 0) matrix[r][c] = 0;

        // The marks are no longer needed, so the first row and column may change now.
        if (clearFirstRow) for (int c = 0; c < n; c++) matrix[0][c] = 0;
        if (clearFirstColumn) for (int r = 0; r < m; r++) matrix[r][0] = 0;
    }
};

int main() {
    Solution solution;
    using M = vector<vector<int>>;
    M a = {{1, 2, 3, 4}, {5, 6, 0, 8}, {0, 10, 11, 12}, {13, 14, 15, 16}};
    solution.setZeroes(a);
    assert((a == M{{0, 2, 0, 4}, {0, 0, 0, 0}, {0, 0, 0, 0}, {0, 14, 0, 16}}));
    M single = {{0}};
    solution.setZeroes(single);
    assert((single == M{{0}}));
    M firstRow = {{1, 0, 3}, {4, 5, 6}};  // zero in the first row only: column 0 survives
    solution.setZeroes(firstRow);
    assert((firstRow == M{{0, 0, 0}, {4, 0, 6}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(m * n) time, with a few passes over the cells. O(1) extra space.

### P9. Diagonal Traverse ([LeetCode 498](https://leetcode.com/problems/diagonal-traverse/), Medium)

**Problem:** Return all values anti-diagonal by anti-diagonal, starting at the top-left. The direction alternates: up and right first, then down and left.

**Example:** `[[1,2,3],[4,5,6]]` gives `[1,2,4,5,3,6]`.

**Pattern:** Matrix traversal

**How to recognize it:** The zigzag picture moves along anti-diagonals. Each anti-diagonal is one value of `r + c`.

**Key idea:** Loop over `s = r + c` from 0 to `m + n - 2`. The rows on diagonal `s` run from `max(0, s - n + 1)` to `min(m - 1, s)`, because `c = s - r` must stay between 0 and n - 1. When `s` is even, go up (the row number gets smaller). When `s` is odd, go down (it gets bigger).

**Dry run:** m = 2, n = 3.

| s | Lowest row | Highest row | Direction | Values |
|---|---|---|---|---|
| 0 | 0 | 0 | up | 1 |
| 1 | 0 | 1 | down | 2, 4 |
| 2 | 0 | 1 | up | 5, 3 |
| 3 | 1 | 1 | down | 6 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> findDiagonalOrder(vector<vector<int>>& mat) {
        int m = mat.size(), n = mat[0].size();
        vector<int> order;
        for (int s = 0; s <= m + n - 2; s++) {
            int low = max(0, s - n + 1), high = min(m - 1, s);  // rows on this diagonal
            if (s % 2 == 0) {
                for (int r = high; r >= low; r--) order.push_back(mat[r][s - r]);
            } else {
                for (int r = low; r <= high; r++) order.push_back(mat[r][s - r]);
            }
        }
        return order;
    }
};

int main() {
    Solution solution;
    using V = vector<int>;
    vector<vector<int>> wide = {{1, 2, 3}, {4, 5, 6}};
    assert((solution.findDiagonalOrder(wide) == V{1, 2, 4, 5, 3, 6}));
    vector<vector<int>> oneColumn = {{1}, {2}, {3}};
    assert((solution.findDiagonalOrder(oneColumn) == V{1, 2, 3}));
    vector<vector<int>> square = {{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};
    assert((solution.findDiagonalOrder(square) == V{1, 2, 4, 7, 5, 3, 6, 8, 9}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(m * n) time, because each cell belongs to exactly one diagonal. O(1) extra space besides the output.

### P10. Diagonal Traverse II ([LeetCode 1424](https://leetcode.com/problems/diagonal-traverse-ii/), Medium)

**Problem:** The rows may have different lengths. Return all values ordered by `r + c`, and inside one diagonal from the bottom row to the top row.

**Example:** `[[1,2,3],[4],[5,6,7]]` gives `[1,4,2,5,3,6,7]`.

**Pattern:** Group by key

**How to recognize it:** Still anti-diagonals, but the input is jagged (rows of unequal length). Most of the surrounding rectangle may not exist.

**Brute force:** For each `s`, try every row and check whether column `s - r` exists. With R rows and a longest row of length L, that is O(R * (R + L)). R and L can both be about 50,000, which is too slow.

**Key idea:** Make one bucket (a list) for each value of `r + c`. Read the rows **from the bottom up** and drop each value into its bucket. Each bucket then already has the right order.

**Dry run:**

| Row read | Values and their r + c | Buckets 0 to 4 afterwards |
|---|---|---|
| 2 | 5 to 2, 6 to 3, 7 to 4 | `[] [] [5] [6] [7]` |
| 1 | 4 to 1 | `[] [4] [5] [6] [7]` |
| 0 | 1 to 0, 2 to 1, 3 to 2 | `[1] [4,2] [5,3] [6] [7]` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> findDiagonalOrder(vector<vector<int>>& nums) {
        vector<vector<int>> buckets;  // buckets[s] holds the values with r + c == s
        for (int r = (int)nums.size() - 1; r >= 0; r--) {  // bottom row first
            for (int c = 0; c < (int)nums[r].size(); c++) {
                if (r + c >= (int)buckets.size()) buckets.resize(r + c + 1);
                buckets[r + c].push_back(nums[r][c]);
            }
        }
        vector<int> order;
        for (const auto& bucket : buckets) order.insert(order.end(), bucket.begin(), bucket.end());
        return order;
    }
};

int main() {
    Solution solution;
    using V = vector<int>;
    vector<vector<int>> jagged = {{1, 2, 3}, {4}, {5, 6, 7}};
    assert((solution.findDiagonalOrder(jagged) == V{1, 4, 2, 5, 3, 6, 7}));
    vector<vector<int>> single = {{9}};
    assert((solution.findDiagonalOrder(single) == V{9}));
    vector<vector<int>> longTail = {{1}, {2, 3, 4, 5}};  // later diagonals hold one value
    assert((solution.findDiagonalOrder(longTail) == V{1, 2, 3, 4, 5}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(N) time and O(N) space, where N is the number of values. Every value is stored and copied once. There are at most N buckets, because every row has at least one value.

**Follow-up:** "Use a queue." Run a [BFS](../08-graphs/02-bfs-and-dfs.md) from `(0, 0)`. From `(r, c)`, add `(r + 1, c)` only when `c == 0`, then add `(r, c + 1)`, each only if it exists.

### P11. Search a 2D Matrix ([LeetCode 74](https://leetcode.com/problems/search-a-2d-matrix/), Medium)

**Problem:** Each row is sorted, and each row starts with a value larger than the last value of the row above. Is `target` in the matrix?

**Example:** in `[[1,3,5,7],[10,11,16,20],[23,30,34,60]]`, target `16` is found and `13` is not.

**Pattern:** Binary search on index

**How to recognize it:** The two promises together mean that reading row by row gives **one sorted list**. The required O(log(m * n)) also says binary search.

**Brute force:** Check every cell: O(m * n).

**Key idea:** [Binary search](../04-sorting-searching/06-binary-search-basics.md) on `id` from 0 to m * n - 1. Read the value at `(id / n, id % n)`.

**Dry run:** target `16`, n = 4.

| low | high | mid | Cell | Value | Decision |
|---|---|---|---|---|---|
| 0 | 11 | 5 | (1,1) | 11 | too small, low = 6 |
| 6 | 11 | 8 | (2,0) | 23 | too big, high = 7 |
| 6 | 7 | 6 | (1,2) | 16 | found |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool searchMatrix(vector<vector<int>>& matrix, int target) {
        int n = matrix[0].size();
        int low = 0, high = (int)matrix.size() * n - 1;
        while (low <= high) {
            int mid = low + (high - low) / 2;
            int value = matrix[mid / n][mid % n];
            if (value == target) return true;
            if (value < target) low = mid + 1;
            else high = mid - 1;
        }
        return false;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> a = {{1, 3, 5, 7}, {10, 11, 16, 20}, {23, 30, 34, 60}};
    assert(solution.searchMatrix(a, 16));
    assert(!solution.searchMatrix(a, 13));
    assert(solution.searchMatrix(a, 1) && solution.searchMatrix(a, 60));  // both ends
    assert(!solution.searchMatrix(a, 0) && !solution.searchMatrix(a, 61));
    vector<vector<int>> single = {{5}};
    assert(solution.searchMatrix(single, 5) && !solution.searchMatrix(single, 4));
    cout << "All tests passed\n";
}
```

**Complexity:** O(log(m * n)) time, because each step halves the range. O(1) space.

### P12. Search a 2D Matrix II ([LeetCode 240](https://leetcode.com/problems/search-a-2d-matrix-ii/), Medium)

**Problem:** Each row is sorted from left to right, and each column from top to bottom. Is `target` in the matrix?

**Example:** in the matrix below, target `6` is found and `15` is not.

```text
 1   4   7  11
 2   5   8  12
 3   6   9  16
10  13  14  17
```

**Pattern:** Candidate elimination

**How to recognize it:** Rows and columns are sorted, but a row may start below the end of the row above (here 2 is less than 11). So the flat list is **not** sorted, and P11 does not work.

**Brute force:** Check every cell: O(m * n). Binary search in every row is O(m log n).

**Key idea:** [Staircase search](#7-searching-a-sorted-matrix) from the top-right. If that value is bigger than the target, remove its column. If it is smaller, remove its row. Nothing removed can equal the target. The top-left corner fails, because values grow both rightwards and downwards.

**Dry run:** target `15`.

| Cell | Value | Compared with 15 | Remove |
|---|---|---|---|
| (0,3) | 11 | smaller | row 0 |
| (1,3) | 12 | smaller | row 1 |
| (2,3) | 16 | bigger | column 3 |
| (2,2) | 9 | smaller | row 2 |
| (3,2) | 14 | smaller | row 3 |

No rows are left, so the answer is false.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool searchMatrix(vector<vector<int>>& matrix, int target) {
        int r = 0, c = (int)matrix[0].size() - 1;  // top-right corner
        while (r < (int)matrix.size() && c >= 0) {
            if (matrix[r][c] == target) return true;
            if (matrix[r][c] > target) c--;  // the rest of this column is even bigger
            else r++;                        // the rest of this row is even smaller
        }
        return false;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> a = {{1, 4, 7, 11}, {2, 5, 8, 12}, {3, 6, 9, 16}, {10, 13, 14, 17}};
    assert(solution.searchMatrix(a, 6));
    assert(!solution.searchMatrix(a, 15));
    assert(solution.searchMatrix(a, 10) && solution.searchMatrix(a, 11));  // far corners
    vector<vector<int>> single = {{-5}};
    assert(solution.searchMatrix(single, -5) && !solution.searchMatrix(single, 0));
    cout << "All tests passed\n";
}
```

**Complexity:** O(m + n) time, because each step removes one row or one column. O(1) space.

**Follow-up:** "Count the values that are at most x." Start at the bottom-left. If the value is at most x, add `r + 1` (the cells from here up) and move right. Otherwise move up. O(m + n).

### P13. Game of Life ([LeetCode 289](https://leetcode.com/problems/game-of-life/), Medium)

**Problem:** Each cell is alive (1) or dead (0). Compute the next generation in place. A live cell stays alive with 2 or 3 live neighbors (of 8). A dead cell becomes alive with exactly 3. All other cells are dead.

**Example:** a line of three turns from flat to upright:

```text
0 0 0          0 1 0
1 1 1    ->    0 1 0
0 0 0          0 1 0
```

**Pattern:** In-place array manipulation, Grid simulation

**How to recognize it:** All cells change **at the same time**, each depends on its neighbors, and the follow-up asks for no second board.

**Brute force:** Copy the board, read the copy and write the original. O(m * n) time and O(m * n) space.

**Key idea:** Keep the old value in bit 0 and put the new value in bit 1 ([section 8](#8-using-the-matrix-as-its-own-memory)). Neighbors read only `board[r][c] & 1`, so an already processed cell still shows its old value. At the end, shift every cell right by one bit.

**Dry run:** some cells of the example, in reading order.

| Cell | Old | Live neighbors | New | Stored |
|---|---|---|---|---|
| (0,0) | 0 | 2 | 0 | 0 |
| (0,1) | 0 | 3 | 1 | 2 |
| (1,0) | 1 | 1 | 0 | 1 |
| (1,1) | 1 | 2 | 1 | 3 |
| (2,1) | 0 | 3 | 1 | 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    void gameOfLife(vector<vector<int>>& board) {
        int m = board.size(), n = board[0].size();
        for (int r = 0; r < m; r++) {
            for (int c = 0; c < n; c++) {
                int live = 0;
                for (int nr = max(0, r - 1); nr <= min(m - 1, r + 1); nr++)
                    for (int nc = max(0, c - 1); nc <= min(n - 1, c + 1); nc++)
                        if (nr != r || nc != c) live += board[nr][nc] & 1;  // old value only
                bool alive = board[r][c] & 1;
                if (live == 3 || (alive && live == 2)) board[r][c] |= 2;  // alive next
            }
        }
        for (auto& row : board)
            for (int& cell : row) cell >>= 1;  // keep only the new value
    }
};

int main() {
    Solution solution;
    using M = vector<vector<int>>;
    M line = {{0, 0, 0}, {1, 1, 1}, {0, 0, 0}};
    solution.gameOfLife(line);
    assert((line == M{{0, 1, 0}, {0, 1, 0}, {0, 1, 0}}));
    M single = {{1}};  // no neighbors, so it dies
    solution.gameOfLife(single);
    assert((single == M{{0}}));
    M block = {{1, 1}, {1, 1}};  // every cell has 3 neighbors and survives
    solution.gameOfLife(block);
    assert((block == M{{1, 1}, {1, 1}}));
    M glider = {{0, 1, 0}, {0, 0, 1}, {1, 1, 1}, {0, 0, 0}};
    solution.gameOfLife(glider);
    assert((glider == M{{0, 0, 0}, {1, 0, 1}, {0, 1, 1}, {0, 1, 0}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(m * n) time, because each cell looks at no more than 8 neighbors. O(1) extra space.

**Follow-up:** "The board is infinite, with few live cells." Store only the live positions in a set. For each one, add 1 to a neighbor count, kept in a map, for its 8 neighbors. A position is alive next if its count is 3, or its count is 2 and it is alive now.

### P14. Sparse Matrix Multiplication ([LeetCode 311](https://leetcode.com/problems/sparse-matrix-multiplication/), Medium, Premium)

**Problem:** Multiply an m x k matrix `A` by a k x n matrix `B`. Both are mostly zeros.

**Example:** `A = [[1,0,0],[-1,0,3]]`, `B = [[7,0,0],[0,0,0],[0,0,1]]` gives `[[7,0,0],[-7,0,3]]`.

**Pattern:** Matrix traversal

**How to recognize it:** The word "sparse". A product with a zero adds nothing, so the goal is to never touch it.

**Brute force:** `result[i][j]` is the sum over `t` of `A[i][t] * B[t][j]`. Three loops cost O(m * n * k), even when almost every term is zero.

**Key idea:** Turn the loops around. Take each non-zero `A[i][t]`. It only ever meets row `t` of `B`, and it adds to row `i` of the result. So first store the non-zero entries of each row of `B` as (column, value) pairs.

**Dry run:**

| Non-zero of A | Row of B used | Non-zeros there | Adds |
|---|---|---|---|
| A[0][0] = 1 | row 0 | (col 0, 7) | result[0][0] += 7 |
| A[1][0] = -1 | row 0 | (col 0, 7) | result[1][0] += -7 |
| A[1][2] = 3 | row 2 | (col 2, 1) | result[1][2] += 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<vector<int>> multiply(vector<vector<int>>& mat1, vector<vector<int>>& mat2) {
        int m = mat1.size(), k = mat2.size(), n = mat2[0].size();
        vector<vector<pair<int, int>>> rowsOfB(k);  // (column, value), zeros skipped
        for (int t = 0; t < k; t++)
            for (int j = 0; j < n; j++)
                if (mat2[t][j] != 0) rowsOfB[t].push_back({j, mat2[t][j]});

        // int is safe here: at most 100 terms, each at most 100 * 100
        vector<vector<int>> result(m, vector<int>(n, 0));
        for (int i = 0; i < m; i++) {
            for (int t = 0; t < k; t++) {
                if (mat1[i][t] == 0) continue;  // skips a whole row of B
                for (auto [j, value] : rowsOfB[t]) result[i][j] += mat1[i][t] * value;
            }
        }
        return result;
    }
};

int main() {
    Solution solution;
    using M = vector<vector<int>>;
    M a = {{1, 0, 0}, {-1, 0, 3}};
    M b = {{7, 0, 0}, {0, 0, 0}, {0, 0, 1}};
    assert((solution.multiply(a, b) == M{{7, 0, 0}, {-7, 0, 3}}));
    M zero = {{0}};
    assert(solution.multiply(zero, zero) == zero);
    M row = {{1, 1}};
    M column = {{5}, {-5}};  // the two terms cancel each other
    assert((solution.multiply(row, column) == M{{0}}));
    assert((solution.multiply(column, row) == M{{5, 5}, {-5, -5}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(m * k + k * n + m * n + P) time: reading `A` and `B`, creating the result, and P products of non-zero pairs (at most m * k * n). Extra space is O(k + z), where z counts the non-zeros of `B`.

**Follow-up:** "The input is in CSR form." For each entry of a row of `A`, walk one row of `B`.

### P15. Grid Illumination ([LeetCode 1001](https://leetcode.com/problems/grid-illumination/), Hard)

**Problem:** Some lamps in an n x n grid are on (a position listed twice is still one lamp). A lamp lights its whole row, column and both diagonals. For each query cell, in order, answer 1 if it is lit and 0 if not, and then turn off any lamp on that cell or on its 8 neighbors. Limits: `1 <= n <= 10^9`, at most 20,000 lamps and 20,000 queries.

**Example:** n = 5, lamps `(0,0)` and `(0,4)`, queries `(0,4)`, `(0,1)`, `(1,4)` give `[1,1,0]`. The first query turns off `(0,4)`, the second turns off `(0,0)`, and then nothing is lit.

**Pattern:** Hash map lookup, Frequency counting

**How to recognize it:** `n` can be 10^9, so you cannot build the grid, but there are few lamps. "Same row, column or diagonal" names four lines through a cell, and [section 6](#6-diagonals-r--c-and-r---c) gives each diagonal a number: `r - c` or `r + c`. As in the [sparse forms](#9-sparse-matrix-forms), you store only what exists.

**Brute force:** Remove repeated lamps. For each query, scan all L lamps that are left to test the four lines, and scan them again to turn off the near ones. That is O(L log L) to remove repeats plus O(L * Q) for the scans: hundreds of millions of lamp visits at the limits. Painting the lit cells is worse, because one row alone can have 10^9 cells.

**Key idea:** You never need to know which lamp lights a cell, only **whether some lamp is on one of its four lines**.

- Keep four hash maps that count the lamps per `r`, per `c`, per `r - c` and per `r + c`. A cell is lit exactly when one of its four counts is above 0.
- Use counts, not true or false: a row with two lamps stays lit after you turn one off.
- Keep a set of the lamps that are on, stored as flat indexes `r * n + c` (up to about 10^18, so `long long`). To turn off, look up only 9 cells. For each lamp found, erase it and subtract 1 from its four counts.

**Dry run:** the example. Each count is read before the turn-off.

| Query | Row count | Column count | `r - c` count | `r + c` count | Answer | Turned off |
|---|---|---|---|---|---|---|
| (0,4) | 2 | 1 | 1 | 1 | 1 | (0,4) |
| (0,1) | 1 | 0 | 0 | 0 | 1 | (0,0) |
| (1,4) | 0 | 0 | 0 | 0 | 0 | none |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> gridIllumination(int n, vector<vector<int>>& lamps, vector<vector<int>>& queries) {
        unordered_set<long long> on;                       // flat index of each lamp that is on
        unordered_map<int, int> row, col, diagonal, anti;  // number of lamps on each line

        auto change = [&](int r, int c, int delta) {
            row[r] += delta;
            col[c] += delta;
            diagonal[r - c] += delta;
            anti[r + c] += delta;  // at most 2 * 10^9 - 2, so it fits in int
        };

        for (auto& lamp : lamps) {
            long long id = (long long)lamp[0] * n + lamp[1];
            if (on.insert(id).second) change(lamp[0], lamp[1], 1);  // a repeat counts once
        }

        vector<int> answer;
        for (auto& query : queries) {
            int r = query[0], c = query[1];
            bool lit = row[r] > 0 || col[c] > 0 || diagonal[r - c] > 0 || anti[r + c] > 0;
            answer.push_back(lit ? 1 : 0);
            // Stay inside the grid: (r, n) has the same flat index as the real cell (r + 1, 0).
            for (int nr = max(0, r - 1); nr <= min(n - 1, r + 1); nr++)
                for (int nc = max(0, c - 1); nc <= min(n - 1, c + 1); nc++)
                    if (on.erase((long long)nr * n + nc)) change(nr, nc, -1);  // it was on
        }
        return answer;
    }
};

int main() {
    Solution solution;
    using M = vector<vector<int>>;
    auto run = [&](int n, M lamps, M queries) { return solution.gridIllumination(n, lamps, queries); };
    using V = vector<int>;
    assert((run(5, {{0, 0}, {0, 4}}, {{0, 4}, {0, 1}, {1, 4}}) == V{1, 1, 0}));
    assert((run(1, {}, {{0, 0}}) == V{0}));                          // no lamps
    assert((run(5, {{2, 2}, {2, 2}}, {{2, 3}, {2, 2}}) == V{1, 0}));  // repeated lamp
    assert((run(5, {{2, 0}}, {{1, 4}, {2, 0}}) == V{0, 1}));          // needs the bounds check
    int last = 999999999;  // the largest grid: same diagonal, then same row
    assert((run(1000000000, {{last, last}}, {{0, 0}, {last, 0}}) == V{1, 1}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(L + Q) time on average for L lamps and Q queries, because each lamp and each query needs a fixed number of hash operations. O(L + Q) space: the set and the maps, where reading a missing line with `[]` also adds an entry.

**Edge cases:** repeated lamps; the same query twice; queries on the border; `n = 1`.

### P16. Transform to Chessboard ([LeetCode 782](https://leetcode.com/problems/transform-to-chessboard/), Hard)

**Problem:** An n x n board holds 0s and 1s (`2 <= n <= 30`). One move swaps any two rows or any two columns. Return the fewest moves that make a chessboard (cells that share a side always differ), or -1 if you cannot.

**Example:** the answer for the left board is 2: swap columns 0 and 1, then rows 1 and 2.

```text
0 1 1 0          1 0 1 0
0 1 1 0    ->    0 1 0 1
1 0 0 1          1 0 1 0
1 0 0 1          0 1 0 1
```

**Pattern:** Invariants and parity

**How to recognize it:** The only moves swap **whole** rows or columns, and you want the fewest. Cells that share a row or a column stay together, so first ask what no swap can change (an **invariant**).

**Brute force:** A [BFS](../08-graphs/02-bfs-and-dfs.md) over boards: try all boards one move away, then two moves away, and so on. Row orders times column orders give up to (n!)^2 boards. Each has n * (n - 1) moves, and each move costs O(n^2) on average to copy the board and look it up in a hash set: O((n!)^2 * n^4) time. Already 30! has more than 30 digits.

**Key idea:** Three steps. `^` is XOR, which on bits gives 1 when they differ.

1. **The invariant.** Take any two rows and two columns, and XOR the four cells where they cross. In a chessboard the result is always 0, because the two chosen cells of one row differ exactly when those of the other row differ. A swap only moves these rectangles to new places, and each keeps its result. So a solvable board must already give 0 for every rectangle. For every cell, test the rectangle with row 0 and column 0: `board[r][c] ^ board[r][0] ^ board[0][c] ^ board[0][0] == 0`.
2. **Split.** That test says `board[r][c] = board[r][0] ^ board[0][c] ^ board[0][0]`. So every row equals row 0 or its **opposite** (every bit flipped). Also, two vertical neighbors differ exactly when their rows differ in column 0. Horizontal neighbors work the same way with row 0. So a board that passes the test is a chessboard exactly when its first column and its first row both **alternate** (0 and 1 take turns). A row swap reorders the first column. It may also turn the first row into its opposite, which changes neither whether that row alternates nor its swap cost. Column swaps work the same way. So each move does useful work on one of these two lines only: solve them separately and add.
3. **One line of bits.** The target `1010...` needs `(n + 1) / 2` ones, and `0101...` needs `n / 2` ones (integer division). A swap cannot change the number of ones, so if neither number matches, the answer is -1. For a target with the right number, each 1 on a wrong index pairs with a 0 on a wrong index. One swap fixes one such pair, and never two pairs. So the cost is the number of ones on wrong indexes. For even n both targets fit, so take the cheaper one.

**Dry run:** the left board passes the test of step 1 (each row equals row 0 or its opposite). n = 4, so each line needs 2 ones.

| Line | Bits | Ones | To `1010`: ones at odd indexes | To `0101`: ones at even indexes | Swaps |
|---|---|---|---|---|---|
| First column (row swaps) | 0 0 1 1 | 2 | 1 | 1 | 1 |
| First row (column swaps) | 0 1 1 0 | 2 | 1 | 1 | 1 |

The total is 1 + 1 = 2.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int movesToChessboard(vector<vector<int>>& board) {
        int n = board.size();
        for (int r = 1; r < n; r++)
            for (int c = 1; c < n; c++)
                if (board[r][c] ^ board[r][0] ^ board[0][c] ^ board[0][0]) return -1;

        vector<int> firstColumn(n);
        for (int r = 0; r < n; r++) firstColumn[r] = board[r][0];
        int rowMoves = swapsToAlternate(firstColumn);
        int columnMoves = swapsToAlternate(board[0]);
        if (rowMoves < 0 || columnMoves < 0) return -1;
        return rowMoves + columnMoves;
    }

private:
    // Fewest swaps that make the bits alternate, or -1.
    int swapsToAlternate(const vector<int>& bits) {
        int n = bits.size(), ones = 0, onesAtOdd = 0;
        for (int i = 0; i < n; i++) {
            ones += bits[i];
            if (i % 2 == 1) onesAtOdd += bits[i];
        }
        int best = -1;
        if (ones == (n + 1) / 2) best = onesAtOdd;  // 1010...: odd indexes are wrong for a 1
        if (ones == n / 2) {                        // 0101...: even indexes are wrong for a 1
            int onesAtEven = ones - onesAtOdd;
            if (best < 0 || onesAtEven < best) best = onesAtEven;
        }
        return best;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<vector<int>> board) { return solution.movesToChessboard(board); };
    assert(run({{0, 1, 1, 0}, {0, 1, 1, 0}, {1, 0, 0, 1}, {1, 0, 0, 1}}) == 2);
    assert(run({{0, 1}, {1, 0}}) == 0);                   // smallest size, already done
    assert(run({{1, 0}, {1, 0}}) == -1);                  // first column has two ones
    assert(run({{0, 1}, {1, 1}}) == -1);                  // both lines look fine, the test fails
    assert(run({{1, 1, 0}, {0, 0, 1}, {1, 1, 0}}) == 1);  // odd n: only one target per line
    assert(run({{0, 0, 1}, {0, 0, 1}, {1, 1, 0}}) == 2);  // one row swap and one column swap
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time, because the test does a fixed amount of work for each cell and each line takes O(n). O(n) extra space for the copy of the first column.

**Follow-up:** "Only neighboring rows or columns may be swapped." Steps 1 and 2 stay. In a line, a useful swap moves one 1 by one place, and the ones never need to pass each other. So match the k-th 1 with the k-th place that needs a 1, and add the distances. For even n, keep the cheaper target.

## Common pitfalls

1. **Mixing up m and n.** `matrix.size()` as the column limit passes square tests only. Fix: name `m` and `n` once, and test a 2 x 3 matrix.
2. **Reading before the bounds check.** `grid[nr][nc] == 0 && nr < m` reads outside first. Fix: put the bounds check left of `&&`.
3. **Transposing every pair twice.** Looping `c` from 0 swaps each pair and swaps it back. Fix: start at `c = r + 1`.
4. **Spiral without the two inner checks.** A single leftover row or column is read twice. Fix: check `top <= bottom` and `left <= right`.
5. **Reading cells that you already changed.** Zeros written during the first scan spread everywhere. Fix: mark first and change later, or keep both values in one cell.
6. **Binary search when only rows and columns are sorted.** The flat list is not sorted, so the search can miss the target. Fix: use the staircase search.

## Practice list

- [ ] [Determine Whether Matrix Can Be Obtained By Rotation](https://leetcode.com/problems/determine-whether-matrix-can-be-obtained-by-rotation/) (LeetCode 1886, Easy): rotate up to four times and compare.
- [ ] [Shift 2D Grid](https://leetcode.com/problems/shift-2d-grid/) (LeetCode 1260, Easy): move each flat index by k, modulo the cell count.
- [ ] [Count Negative Numbers in a Sorted Matrix](https://leetcode.com/problems/count-negative-numbers-in-a-sorted-matrix/) (LeetCode 1351, Easy): walk a staircase.
- [ ] [Valid Sudoku](https://leetcode.com/problems/valid-sudoku/) (LeetCode 36, Medium): remember the digits of each row, column and box.
- [ ] [Sort the Matrix Diagonally](https://leetcode.com/problems/sort-the-matrix-diagonally/) (LeetCode 1329, Medium): group the values by `r - c`.
- [ ] [Cyclically Rotating a Grid](https://leetcode.com/problems/cyclically-rotating-a-grid/) (LeetCode 1914, Medium): shift each layer as a list.
- [ ] [Dot Product of Two Sparse Vectors](https://leetcode.com/problems/dot-product-of-two-sparse-vectors/) (LeetCode 1570, Medium, Premium): keep (index, value) pairs and use two pointers.
- [ ] [Kth Smallest Element in a Sorted Matrix](https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix/) (LeetCode 378, Medium): binary search on the value and count with a staircase.

## Interview questions

<details>
<summary><strong>Q1. How do you store a 2D matrix in a 1D array?</strong></summary>

Put the rows one after another. With n columns, cell `(r, c)` goes to index `r * n + c`, because `r` full rows come before it. The row is `index / n` and the column is `index % n`.

</details>

<details>
<summary><strong>Q2. Why does staircase search start at the top-right corner?</strong></summary>

That value is the largest in its row and the smallest in its column. So a bigger value than the target rules out the column, and a smaller one rules out the row. The bottom-left corner works for the same reason. The other two corners are the smallest or the largest of both, so one comparison cannot always remove something.

</details>

<details>
<summary><strong>Q3. When would you use a sparse format, and which one?</strong></summary>

When most values are zero. I collect the entries as triplets, because adding one is cheap. Then I convert to CSR, which finds any row directly. If the matrix is not sparse enough, the extra indexes cost more than a dense table.

</details>

<details>
<summary><strong>Q4. Can you search a row-and-column sorted n x n matrix faster than O(n)?</strong></summary>

Not in the worst case. Give the cells above the anti-diagonal small values and the cells below it large values, all in sorted order. The n cells on the anti-diagonal do not limit each other, so the target can hide in any one of them. A search may have to read all n.

</details>
