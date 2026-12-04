# Sparse Table and Range Minimum Queries

> **Level:** Advanced · **Priority:** T2 · **Time:** 150 min · **Read first:** [Prefix sums](../05-core-patterns/06-prefix-sums.md), [Bit manipulation](../05-core-patterns/17-bit-manipulation.md) · **Next:** [Sqrt decomposition and Mo's algorithm](05-sqrt-decomposition-and-mos-algorithm.md)

A sparse table answers questions such as "what is the smallest value between index `left` and index `right`?" in O(1) time, on an array that never changes. It is short to write, and the same idea appears inside harder topics such as the lowest common ancestor in a tree.

## Quick revision

- A **range query** asks one question about a contiguous part `[left, right]` of an array. **RMQ** means range minimum query.
- A sparse table is for a **static** array: the values never change after you build it.
- `table[k][i]` is the answer for the block of length `2^k` that starts at index `i`.
- Build: `table[k][i] = op(table[k-1][i], table[k-1][i + 2^(k-1)])`. A block is two halves.
- Build costs O(n log n) time and space.
- Query: let `k` be the largest value with `2^k <= length`. Return `op(table[k][left], table[k][right - 2^k + 1])`.
- The two blocks may **overlap**. That is safe when `op` is associative and **idempotent**, meaning `op(x, x) = x`.
- Safe: min, max, gcd (greatest common divisor), bitwise AND, bitwise OR. Not safe: sum, product, XOR.
- For a sum you can use blocks that do not overlap, in O(log n). In practice you use [prefix sums](../05-core-patterns/06-prefix-sums.md).
- A **disjoint sparse table** gives O(1) queries for any associative operation. Its level is the highest bit of `left ^ right`.
- Precompute logarithms: `lg[1] = 0` and `lg[i] = lg[i / 2] + 1`.
- If the array changes, use a [segment tree](01-segment-tree.md) or a [Fenwick tree](03-fenwick-tree.md).
- A sparse table often works with binary search or a sliding window, which asks it for many ranges.

## How to recognize it

Ask these four questions. If all four answers are yes, a sparse table fits.

1. Does the problem ask about **contiguous ranges** of an array, many times?
2. Does the array **stay the same** during all those questions?
3. Is the operation **associative and idempotent**: min, max, gcd, AND or OR? (An average is idempotent but not associative.)
4. Is memory for about `n * log2(n)` numbers acceptable? For n = 100,000 that is about 1.6 million numbers. For n = 1,000,000 it is about 19 million, or about 76 MB of `int`.

The queries may also come from your own algorithm, such as a binary search that checks many ranges.

| Words or shapes in the problem | What they tell you |
|---|---|
| "the array does not change", "immutable", many queries `[l, r]` | Preprocess once, then answer each query fast |
| "minimum of the subarray", "maximum between l and r" | Range min or max: the classic use |
| "GCD of the subarray" | gcd is idempotent, so a sparse table works |
| "bitwise AND of the subarray", "bitwise OR from l to r" | AND and OR are idempotent |
| "first index after i whose value is greater than x", asked many times | Binary search on the right end, using a range max table |
| "longest subarray where max minus min is at most limit" | A max table and a min table, with a sliding window or binary search |
| "AND (or OR) of a subarray closest to target" | For a fixed left end the value moves one way, so binary search the right end |
| "lowest common ancestor", many queries on a fixed tree | It can be turned into a range minimum, see [LCA and binary lifting](09-lca-and-binary-lifting.md) |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Values change between queries | [Segment tree](01-segment-tree.md), or [Fenwick tree](03-fenwick-tree.md) for sums | One change can make O(n) table entries wrong. |
| A whole range changes at once, between queries | [Lazy segment tree](02-segment-tree-lazy-propagation.md) | It delays the work of a range update. |
| Range **sum** or range **XOR** on a fixed array | [Prefix sums](../05-core-patterns/06-prefix-sums.md) | Subtraction (or XOR) removes the extra part. It needs only O(n) memory. |
| Max or min of a window whose two ends only move forward | [Monotonic queue](../05-core-patterns/13-monotonic-queue.md) | It costs O(n) in total, with no big table. |
| "next greater element" for every index | [Monotonic stack](../05-core-patterns/12-monotonic-stack.md) | One pass answers all of them. |
| "number of distinct values in the range" | [Mo's algorithm](05-sqrt-decomposition-and-mos-algorithm.md) or [offline queries](../05-core-patterns/20-offline-query-processing.md) | You cannot build the answer from the answers of two halves. |
| "k-th smallest value in the range" | [Persistent segment tree](06-persistent-data-structures.md) | The two halves do not keep enough information. |
| "k-th ancestor", or k steps along a chain of pointers | [Binary lifting](09-lca-and-binary-lifting.md) | The table also stores jumps of length `2^k`, but you must make the jumps one after another. |

## 1. The idea in plain English

Eight students stand in a row. A teacher will ask many times: "Who is the shortest between position 0 and position 6?" Walking along the row every time is slow.

So you prepare notes. For every student, you write down the shortest height among the next 1 student, the next 2, the next 4 and the next 8. The lengths are **powers of two**: 1, 2, 4, 8, 16 and so on.

Now take any range. Pick the longest note that fits inside it. Use one such note from the left end and one from the right end. Together they cover the whole range. Some students are in both notes. That does no harm, because seeing the shortest student twice does not change who is shortest.

```text
nums = [5, 2, 7, 3, 6, 1, 8, 4]

Question: the minimum of indexes 0..6 (length 7)
The largest power of two that fits in 7 is 4.

index    0   1   2   3   4   5   6   7
nums     5   2   7   3   6   1   8   4
first   [-------------]                    min of 0..3 = 2
second              [-------------]        min of 3..6 = 1
answer   min(2, 1) = 1
```

Index 3 is inside both blocks. The answer is still correct.

## 2. Blocks whose lengths are powers of two

The table has one row for each power of two. The entry `table[k][i]` describes the block that **starts** at `i` and has length `2^k`. So it covers the indexes `i` to `i + 2^k - 1`.

```text
index        0   1   2   3   4   5   6   7
nums         5   2   7   3   6   1   8   4

k=0, len 1   5   2   7   3   6   1   8   4
k=1, len 2   2   2   3   3   1   1   4
k=2, len 4   2   2   1   1   1
k=3, len 8   1
```

Read one entry: `table[2][3] = 1` is the minimum of the 4 values that start at index 3, which are `3, 6, 1, 8`.

Longer blocks have fewer start positions, because the block must end inside the array. Row `k` has `n - 2^k + 1` entries. There is a row for every `k` with `2^k <= n`, so there are about `log2(n) + 1` rows. That is why the memory is O(n log n).

Why only powers of two? Storing the answer for **every** range needs about `n * n / 2` entries. Powers of two keep only about `log2(n)` entries per start, and they are still enough to cover any range with two blocks.

## 3. Building the table

A block of length 4 is two blocks of length 2, side by side. You already know both answers, so one operation gives the new answer.

```text
index            2   3   4   5
nums             7   3   6   1
table[2][2]     [-------------]     length 4
table[1][2]     [-----]             min = 3
table[1][4]             [-----]     min = 1
table[2][2] = min(3, 1) = 1
```

The rule is:

```text
half = 2^(k-1)
table[k][i] = op(table[k-1][i], table[k-1][i + half])
```

Row `k = 2` of the example is built from row `k = 1`, which is `[2, 2, 3, 3, 1, 1, 4]`.

| i | Covers | Left half `table[1][i]` | Right half `table[1][i+2]` | `table[2][i]` |
|---|---|---|---|---|
| 0 | 0..3 | 2 | 3 | 2 |
| 1 | 1..4 | 2 | 3 | 2 |
| 2 | 2..5 | 3 | 1 | 1 |
| 3 | 3..6 | 3 | 1 | 1 |
| 4 | 4..7 | 1 | 4 | 1 |

Row `k = 3` has one entry: `min(table[2][0], table[2][4]) = min(2, 1) = 1`.

Rows must be built from small `k` to large `k`, because each row reads the row before it. Each entry costs one operation, so the whole build is O(n log n).

## 4. Answering a query in O(1)

For the range `[left, right]`:

1. `length = right - left + 1`.
2. Let `k` be the largest value with `2^k <= length`.
3. The first block starts at `left`. The second block **ends** at `right`, so it starts at `right - 2^k + 1`.
4. Return `op(table[k][left], table[k][right - 2^k + 1])`.

Why do the two blocks cover the range exactly?

- **Nothing outside:** each block has length `2^k <= length`. One starts at `left` and the other ends at `right`, so both stay inside.
- **No gap:** `k` is the largest possible, so `2^(k+1) > length`. The two block lengths add up to more than the range, so the blocks meet or overlap.

| Query | Length | k | First block | Second block | Minimum |
|---|---|---|---|---|---|
| `[0, 6]` | 7 | 2 | 0..3, value 2 | 3..6, value 1 | 1 |
| `[0, 4]` | 5 | 2 | 0..3, value 2 | 1..4, value 2 | 2 |
| `[2, 4]` | 3 | 1 | 2..3, value 3 | 3..4, value 3 | 3 |
| `[4, 7]` | 4 | 2 | 4..7, value 1 | 4..7, value 1 | 1 |

To find `k` in O(1), fill a small array once: `lg[1] = 0`, then `lg[i] = lg[i / 2] + 1`. So `lg[2] = lg[3] = 1`, `lg[4]` to `lg[7]` are 2, and `lg[8] = 3`. It uses only integers, so no rounding can go wrong.

## 5. Idempotent operations, and why sum is different

An operation is **idempotent** when combining a value with itself changes nothing: `op(x, x) = x`. It is **associative** when the grouping does not matter: `op(op(a, b), c) = op(a, op(b, c))`.

With both, the O(1) query is correct. Call the part before the overlap A, the overlap B, and the part after it C. The query computes `A, B, B, C` in that order. Associativity lets you group the two copies of B together. Idempotence turns them back into one B. What is left is `A, B, C`, which is the range.

| Operation | `op(x, x)` | O(1) query with overlap? |
|---|---|---|
| min, max | x | Yes |
| gcd | x (for x of 0 or more) | Yes |
| bitwise AND, bitwise OR | x | Yes |
| sum | 2x | No |
| product | x * x | No |
| XOR | 0 | No |

Try the sum of `[0, 4]` on the example to see the failure:

```text
nums            5   2   7   3   6
block 0..3     [-------------]         5 + 2 + 7 + 3 = 17
block 1..4         [-------------]     2 + 7 + 3 + 6 = 18
17 + 18 = 35, but the real sum is 23. The overlap 2 + 7 + 3 = 12 was counted twice.
```

The table itself is still correct for sums. Only the overlapping query is wrong. You can cut the range into blocks that **do not overlap** instead. A length of 5 is `4 + 1`:

```text
sum of 0..4 = table[2][0] + table[0][4] = 17 + 6 = 23
```

Every length is a sum of different powers of two (its binary form), so this needs at most about `log2(n)` blocks. The cost is O(log n) per query, and it works for any associative operation.

## 6. Full implementation

The class below takes the operation as a tiny type with `operator()`.

| Method | What it does | Which operations | Cost |
|---|---|---|---|
| constructor | Builds all the rows | any associative | O(n log n) |
| `query(left, right)` | Two blocks that may overlap | associative and idempotent | O(1) |
| `queryDisjoint(left, right)` | Blocks that do not overlap | any associative | O(log n) |

There is no `update`. Changing `nums[i]` can spoil every entry whose block contains `i`. For an index in the middle, the number of such entries grows in proportion to `n`.

On the example, a min table holds the four rows of [section 2](#2-blocks-whose-lengths-are-powers-of-two). Queries never change them.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct MinOp { long long operator()(long long a, long long b) const { return min(a, b); } };
struct MaxOp { long long operator()(long long a, long long b) const { return max(a, b); } };
struct GcdOp { long long operator()(long long a, long long b) const { return gcd(a, b); } };
struct SumOp { long long operator()(long long a, long long b) const { return a + b; } };

// Works on positions instead of values. On a tie it keeps the first (leftmost) position.
struct ArgMinOp {
    const vector<long long>* values;
    long long operator()(long long i, long long j) const {
        return (*values)[j] < (*values)[i] ? j : i;
    }
};

template <class Op>
class SparseTable {
    Op op;
    vector<int> lg;                   // lg[len] = largest k with 2^k <= len
    vector<vector<long long>> table;  // table[k][i] covers [i, i + 2^k - 1]

public:
    explicit SparseTable(const vector<long long>& nums, Op operation = Op())
        : op(operation), lg(nums.size() + 1, 0) {
        int n = (int)nums.size();
        for (int len = 2; len <= n; len++) lg[len] = lg[len / 2] + 1;
        table.push_back(nums);
        for (int k = 1; (1 << k) <= n; k++) {
            int half = 1 << (k - 1);
            table.emplace_back(n - (1 << k) + 1);
            for (int i = 0; i + (1 << k) <= n; i++)
                table[k][i] = op(table[k - 1][i], table[k - 1][i + half]);
        }
    }

    int size() const { return (int)table[0].size(); }
    const vector<vector<long long>>& rows() const { return table; }

    long long query(int left, int right) const {
        assert(0 <= left && left <= right && right < size());  // an empty range has no answer
        int k = lg[right - left + 1];
        return op(table[k][left], table[k][right - (1 << k) + 1]);
    }

    long long queryDisjoint(int left, int right) const {
        assert(0 <= left && left <= right && right < size());
        int k = lg[right - left + 1];
        long long result = table[k][left];
        left += 1 << k;
        // Fewer than 2^k items remain, so each smaller power is used at most once.
        for (int j = k - 1; j >= 0; j--) {
            if (left + (1 << j) - 1 <= right) {
                result = op(result, table[j][left]);  // keep left-to-right order
                left += 1 << j;
            }
        }
        return result;
    }
};

int main() {
    vector<long long> nums = {5, 2, 7, 3, 6, 1, 8, 4};
    SparseTable<MinOp> mins(nums);
    assert((mins.rows()[1] == vector<long long>{2, 2, 3, 3, 1, 1, 4}));
    assert((mins.rows()[2] == vector<long long>{2, 2, 1, 1, 1}));
    assert((mins.rows()[3] == vector<long long>{1}));
    assert(mins.query(0, 6) == 1);
    assert(mins.query(0, 4) == 2);
    assert(mins.query(6, 6) == 8);

    SparseTable<SumOp> sums(nums);
    assert(sums.queryDisjoint(0, 4) == 23);
    assert(sums.query(0, 4) == 35);  // wrong on purpose: the overlap is counted twice

    SparseTable<MinOp> empty({});
    assert(empty.size() == 0);
    SparseTable<MaxOp> one({-7});
    assert(one.query(0, 0) == -7);

    // Random test against a plain loop, with a fixed seed.
    mt19937 rng(12345);
    for (int trial = 0; trial < 200; trial++) {
        int n = 1 + rng() % 40;
        vector<long long> a(n), positions(n);
        for (long long& x : a) x = rng() % 30;
        iota(positions.begin(), positions.end(), 0LL);
        SparseTable<MinOp> lo(a);
        SparseTable<MaxOp> hi(a);
        SparseTable<GcdOp> g(a);
        SparseTable<SumOp> total(a);
        SparseTable<ArgMinOp> where(positions, ArgMinOp{&a});

        // Invariant: row k has n - 2^k + 1 entries, and there is a row for every 2^k <= n.
        int rowCount = (int)lo.rows().size();
        assert((1 << (rowCount - 1)) <= n && n < (1 << rowCount));
        for (int k = 0; k < rowCount; k++) assert((int)lo.rows()[k].size() == n - (1 << k) + 1);

        for (int left = 0; left < n; left++) {
            long long mn = a[left], mx = a[left], d = 0, s = 0;
            int at = left;
            for (int right = left; right < n; right++) {
                if (a[right] < mn) { mn = a[right]; at = right; }
                mx = max(mx, a[right]);
                d = gcd(d, a[right]);
                s += a[right];
                assert(lo.query(left, right) == mn && lo.queryDisjoint(left, right) == mn);
                assert(hi.query(left, right) == mx);
                assert(g.query(left, right) == d);
                assert(total.queryDisjoint(left, right) == s);
                assert(where.query(left, right) == at);
            }
        }
    }
    cout << "All tests passed\n";
}
```

`ArgMinOp` is a useful variation: the table stores **positions**, so you learn where the minimum is.

## 7. Disjoint sparse table: O(1) for any associative operation

A normal sparse table needs idempotence only because its two blocks overlap. A **disjoint sparse table** stores different blocks, so that every query is two pieces with **no overlap**.

At level `k`, cut the array into blocks of length `2^(k+1)`. Each block has a middle. For every position, store the result from that position **to the middle**:

- in the left half: the result of `nums[i .. middle-1]`;
- in the right half: the result of `nums[middle .. i]`.

Sums for the example:

```text
index          0    1    2    3  |  4    5    6    7
nums           5    2    7    3  |  6    1    8    4

k=0 (blocks of 2): every half has one item, so the row equals nums
               5    2    7    3  |  6    1    8    4

k=1 (blocks of 4, middles at 2 and 6)
               7    2    7   10  |  7    1    8   12

k=2 (block of 8, middle at 4)
              17   12   10    3  |  6    7   15   19
```

**Which level answers `[left, right]` with `left < right`?** Take the highest bit where the binary forms of `left` and `right` differ. Call it bit `k`, where bit 0 is the rightmost. (`left ^ right`, the XOR, has a 1 exactly where they differ.) All higher bits are equal, so both are in the same block of length `2^(k+1)`. At bit `k`, `left` has 0 and `right` has 1. So `left` is in the left half and `right` is in the right half. The two stored values meet exactly at the middle.

```text
sum of 2..5:  2 = 010, 5 = 101, 2 ^ 5 = 111, highest bit 2
              row2[2] + row2[5] = 10 + 7 = 17     (7 + 3 + 6 + 1)

sum of 4..6:  4 = 100, 6 = 110, 4 ^ 6 = 010, highest bit 1
              row1[4] + row1[6] = 7 + 8 = 15      (6 + 1 + 8)
```

When `left == right` there is no differing bit, so return `nums[left]` directly.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct SumOp { long long operator()(long long a, long long b) const { return a + b; } };

// A number m * 1000 + c stands for the function x -> (m * x + c) mod 1000.
// op(f, g) means "first f, then g". It is associative, but the order matters.
struct ChainOp {
    long long operator()(long long f, long long g) const {
        long long m = (f / 1000) * (g / 1000) % 1000;
        long long c = ((g / 1000) * (f % 1000) + g % 1000) % 1000;
        return m * 1000 + c;
    }
};

template <class Op>
class DisjointSparseTable {
    Op op;
    vector<long long> nums;
    vector<int> lg;                   // lg[x] = position of the highest 1 bit of x
    vector<vector<long long>> table;

public:
    explicit DisjointSparseTable(const vector<long long>& values, Op operation = Op())
        : op(operation), nums(values) {
        int n = (int)nums.size();
        int levels = 1;
        while ((1 << levels) < n) levels++;
        lg.assign(1 << levels, 0);
        for (int x = 2; x < (1 << levels); x++) lg[x] = lg[x / 2] + 1;
        table.assign(levels, nums);  // the two items next to each middle are already right
        for (int k = 0; k < levels; k++) {
            int half = 1 << k;
            for (int start = 0; start < n; start += 2 * half) {
                int middle = min(start + half, n);  // the last block may be cut short
                int end = min(start + 2 * half, n);
                for (int i = middle - 2; i >= start; i--) table[k][i] = op(nums[i], table[k][i + 1]);
                for (int i = middle + 1; i < end; i++) table[k][i] = op(table[k][i - 1], nums[i]);
            }
        }
    }

    long long query(int left, int right) const {
        assert(0 <= left && left <= right && right < (int)nums.size());
        if (left == right) return nums[left];
        int k = lg[left ^ right];
        return op(table[k][left], table[k][right]);
    }

    const vector<long long>& row(int k) const { return table[k]; }
};

int main() {
    DisjointSparseTable<SumOp> sums({5, 2, 7, 3, 6, 1, 8, 4});
    assert((sums.row(1) == vector<long long>{7, 2, 7, 10, 7, 1, 8, 12}));
    assert((sums.row(2) == vector<long long>{17, 12, 10, 3, 6, 7, 15, 19}));
    assert(sums.query(2, 5) == 17);
    assert(sums.query(4, 6) == 15);
    assert(sums.query(3, 3) == 3);
    DisjointSparseTable<SumOp> one({9});
    assert(one.query(0, 0) == 9);

    mt19937 rng(777);
    for (int trial = 0; trial < 300; trial++) {
        int n = 1 + rng() % 40;
        vector<long long> a(n);
        for (long long& x : a) x = rng() % 1000000;  // also a valid packed function
        DisjointSparseTable<SumOp> s(a);
        DisjointSparseTable<ChainOp> chain(a);
        for (int left = 0; left < n; left++) {
            long long total = 0, combined = a[left];
            for (int right = left; right < n; right++) {
                total += a[right];
                if (right > left) combined = ChainOp()(combined, a[right]);
                assert(s.query(left, right) == total);
                assert(chain.query(left, right) == combined);
            }
        }
    }
    cout << "All tests passed\n";
}
```

It costs O(n log n) time and space to build, and O(1) operations per query. Use it for a fixed array, very many queries and an operation that does not allow overlap, such as a product modulo a number. It is rare in interviews.

## 8. Choosing the right structure

| Structure | Build | Query | Change one value | Space | Operations |
|---|---|---|---|---|---|
| [Prefix sums](../05-core-patterns/06-prefix-sums.md) | O(n) | O(1) | O(n) | O(n) | Ones you can undo: sum, XOR, counts |
| Sparse table | O(n log n) | O(1) if idempotent, else O(log n) | O(n) | O(n log n) | Any associative: min, max, gcd, AND, OR |
| Disjoint sparse table | O(n log n) | O(1) | O(n) | O(n log n) | Any associative |
| [Fenwick tree](03-fenwick-tree.md) | O(n) or O(n log n) | O(log n) | O(log n) | O(n) | Best for sum and XOR. Max works only in limited forms, such as prefix max with values that only rise |
| [Segment tree](01-segment-tree.md) | O(n) | O(log n) | O(log n) | O(n) | Any associative. Range changes need [lazy propagation](02-segment-tree-lazy-propagation.md) |

These costs count one operation as O(1). A gcd costs more. An update recomputes only the affected entries.

```mermaid
flowchart TD
    A["Many range queries"] --> B{"Do values change?"}
    B -- "Yes" --> C{"Only sum or XOR, one value at a time?"}
    C -- "Yes" --> D["Fenwick tree"]
    C -- "No" --> E["Segment tree"]
    B -- "No" --> F{"Can you undo the operation, like sum?"}
    F -- "Yes" --> G["Prefix sums"]
    F -- "No" --> H{"Is it idempotent, like min or gcd?"}
    H -- "Yes" --> I["Sparse table"]
    H -- "No" --> J["Disjoint sparse table or segment tree"]
```

If you are not sure that the array stays fixed, ask the interviewer. A segment tree can handle every case in this chart, with O(log n) queries.

## 9. Briefly: O(n) build and O(1) query (Farach-Colton and Bender)

**What it is.** A method for range **minimum** that needs only O(n) preprocessing and memory, and still answers in O(1). You are unlikely to be asked to code it.

**The idea, in three steps.**

1. Build the **Cartesian tree** of the array: the root is the minimum, and the parts to its left and right become its two subtrees in the same way. A stack can build it in O(n). The minimum of `left..right` is then the **lowest common ancestor** (the deepest shared ancestor) of those two nodes.
2. Walk around the tree depth first and write down the depth every time you stand on a node (an **Euler tour**). Finding that ancestor becomes finding the smallest depth between a visit to one node and a visit to the other. Neighbors in the list differ by **exactly 1**.
3. Solve this special "plus or minus 1" problem. Let `m` be the length of the list. Cut it into blocks of length about `log2(m) / 2`. Put a sparse table over the **block minima**. There are only about `2m / log2(m)` blocks, so this table has O(m) entries. For ranges inside one block, use ready-made answers.

**Why ready-made answers are cheap.** Where the minimum sits in a block depends only on its pattern of ups and downs.

```text
block A:  5  6  7  6      steps: up, up, down
block B:  2  3  4  3      steps: up, up, down
```

For every range inside the block, A and B have their minimum at the same position. For indexes 2..3 it is position 3 in both. A block of length `b` has only `2^(b-1)` patterns, at most about the square root of `m`. So you can precompute all ranges of all patterns, and this extra work grows more slowly than `m`.

**A query** takes the minimum of at most three parts: the end of the first block, the full blocks in the middle (sparse table) and the start of the last block.

**When it applies.** When O(n log n) memory is too much and queries must be O(1). Otherwise a sparse table or a segment tree is shorter to code. Steps 1 and 2 are also useful alone: [LCA](09-lca-and-binary-lifting.md) can be solved with an Euler tour and a sparse table.

## 10. Solved problems

### P1. Range Minimum Query With a Sparse Table (Classic, Easy)

**Problem:** You get an array that never changes and a list of queries `(left, right)` with `0 <= left <= right < n`. For each query, return the minimum of `nums[left..right]`.

**Example:** `nums = [5, 2, 7, 3, 6, 1, 8, 4]` with queries `(0,6), (0,4), (2,4)` gives `[1, 2, 3]`. The last range holds `7, 3, 6`.

**Pattern:** Sparse table

**How to recognize it:** All values are known before the first query and never change. There are many queries. The question is a minimum, so overlapping blocks are allowed.

**Brute force:** Scan each range. That is O(n) per query and O(n * q) for `q` queries. With n and q both 100,000, that grows to billions of steps.

**Key idea:** Precompute the minimum of every block whose length is a power of two. Any range is covered by two such blocks.

**Dry run:** the tables are the ones from [section 2](#2-blocks-whose-lengths-are-powers-of-two).

| Query | Length | k | `table[k][left]` | `table[k][right - 2^k + 1]` | Answer |
|---|---|---|---|---|---|
| `(0,6)` | 7 | 2 | `table[2][0] = 2` | `table[2][3] = 1` | 1 |
| `(0,4)` | 5 | 2 | `table[2][0] = 2` | `table[2][1] = 2` | 2 |
| `(2,4)` | 3 | 1 | `table[1][2] = 3` | `table[1][3] = 3` | 3 |

This is the short version that you can write from memory.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<int> rangeMinimums(const vector<int>& nums, const vector<pair<int, int>>& queries) {
    int n = (int)nums.size();
    vector<int> lg(n + 1, 0);
    for (int len = 2; len <= n; len++) lg[len] = lg[len / 2] + 1;

    vector<vector<int>> table = {nums};
    for (int k = 1; (1 << k) <= n; k++) {
        vector<int> row(n - (1 << k) + 1);
        for (int i = 0; i < (int)row.size(); i++)
            row[i] = min(table[k - 1][i], table[k - 1][i + (1 << (k - 1))]);
        table.push_back(row);
    }

    vector<int> answers;
    for (auto [left, right] : queries) {
        int k = lg[right - left + 1];
        // The second block ends exactly at right, hence the + 1.
        answers.push_back(min(table[k][left], table[k][right - (1 << k) + 1]));
    }
    return answers;
}

int main() {
    vector<int> nums = {5, 2, 7, 3, 6, 1, 8, 4};
    assert((rangeMinimums(nums, {{0, 6}, {0, 4}, {2, 4}}) == vector<int>{1, 2, 3}));
    assert((rangeMinimums(nums, {{0, 7}, {6, 7}, {6, 6}}) == vector<int>{1, 4, 8}));  // whole array
    assert((rangeMinimums({-3}, {{0, 0}}) == vector<int>{-3}));                       // one element
    assert((rangeMinimums({4, 4, 4}, {{0, 2}}) == vector<int>{4}));                   // equal values
    assert(rangeMinimums({}, {}).empty());
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n + q) time: O(n log n) to build, then O(1) for each of the `q` queries. O(n log n) space for the table, plus O(q) for the answers.

**Edge cases:** `left == right` (then `k = 0` and both blocks are the same item); a length that is exactly a power of two (both blocks are the whole range); negative values.

**Follow-up:** "Now some values change between queries." The table no longer fits. A [segment tree](01-segment-tree.md) gives O(log n) for both a change and a query.

### P2. Range GCD With a Sparse Table (Classic, Medium)

**Problem:** An array of non-negative integers never changes. Answer many queries with `0 <= left <= right < n`: what is the greatest common divisor (gcd) of `nums[left..right]`? The gcd is the largest number that divides all of them. Here `gcd(0, x) = x`, and a range of only zeros has gcd 0.

**Example:** `nums = [12, 18, 24, 9, 15]`. Query `(0, 2)` gives 6, and query `(2, 4)` gives 3.

**Pattern:** Sparse table, Number theory

**How to recognize it:** Many range queries on a fixed array, and the operation is gcd. You cannot undo a gcd, so prefix values cannot be "subtracted". But `gcd(x, x) = x`, so overlap is safe.

**Brute force:** Fold the gcd over the range for each query. That is up to n gcd calls per query, so O(n * q * log V) at most.

**Key idea:** Build the same table with `gcd` in place of `min`.

**Dry run:**

```text
row0   12  18  24   9  15
row1    6   6   3   3          gcd of neighbors
row2    3   3                  gcd(6, 3), gcd(6, 3)

(0,2): length 3, k=1: gcd(row1[0], row1[1]) = gcd(6, 6) = 6
(2,4): length 3, k=1: gcd(row1[2], row1[3]) = gcd(3, 3) = 3
(0,4): length 5, k=2: gcd(row2[0], row2[1]) = gcd(3, 3) = 3
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class RangeGcd {
    vector<int> lg;
    vector<vector<int>> table;

public:
    explicit RangeGcd(const vector<int>& nums) : lg(nums.size() + 1, 0), table{nums} {
        int n = (int)nums.size();
        for (int len = 2; len <= n; len++) lg[len] = lg[len / 2] + 1;
        for (int k = 1; (1 << k) <= n; k++) {
            table.emplace_back(n - (1 << k) + 1);
            for (int i = 0; i < (int)table[k].size(); i++)
                table[k][i] = gcd(table[k - 1][i], table[k - 1][i + (1 << (k - 1))]);
        }
    }

    int query(int left, int right) const {
        int k = lg[right - left + 1];
        return gcd(table[k][left], table[k][right - (1 << k) + 1]);
    }
};

int main() {
    RangeGcd g({12, 18, 24, 9, 15});
    assert(g.query(0, 2) == 6);
    assert(g.query(2, 4) == 3);
    assert(g.query(0, 4) == 3);
    assert(g.query(1, 1) == 18);

    RangeGcd zeros({0, 0, 7});
    assert(zeros.query(0, 1) == 0);
    assert(zeros.query(0, 2) == 7);

    RangeGcd pairs({6, 10, 15});  // every pair shares a factor, all three do not
    assert(pairs.query(0, 1) == 2 && pairs.query(1, 2) == 5 && pairs.query(0, 2) == 1);
    cout << "All tests passed\n";
}
```

**Complexity:** Let V be the largest value. One gcd takes O(log V) time. The build is O(n log n log V) at most. A query is one gcd, so O(log V). Space is O(n log n).

**Edge cases:** zeros; a single element.

**Follow-up:** "Count the subarrays whose gcd equals k." For a fixed `left`, the gcd can only stay or fall as `right` grows. So the ends with gcd exactly `k` form one block, and two binary searches on the table find it. Total O(n log n) range queries.

### P3. Longest Subarray Whose GCD Is Greater Than 1 (Classic, Medium)

**Problem:** Given an array of positive integers, return the length of the longest subarray whose gcd is greater than 1. Return 0 if there is none.

**Example:** `nums = [6, 10, 15, 4, 8, 12]` gives 3, from `[4, 8, 12]` with gcd 4. `[6, 10, 15]` does not count, because its gcd is 1.

**Pattern:** Sparse table, Variable sliding window

**How to recognize it:** "Longest subarray" with a rule. Adding a number makes the new gcd a divisor of the old one, so once the gcd is 1 it stays 1. That makes a [sliding window](../05-core-patterns/05-sliding-window-variable.md) correct. The hard part is removing `nums[left]`: you cannot get the new gcd from the old one. So you ask a sparse table for the gcd of the current window.

**Brute force:** For every start, extend to the right and keep a running gcd. O(n^2) gcd calls, so O(n^2 log V) time.

**Key idea:** Move `right` forward. While the window's gcd is 1, move `left` forward. Each window gcd comes from the table.

**Dry run:** on the example.

| right | Added | gcd before shrinking | left after | gcd after | Length | Best |
|---|---|---|---|---|---|---|
| 0 | 6 | 6 | 0 | 6 | 1 | 1 |
| 1 | 10 | 2 | 0 | 2 | 2 | 2 |
| 2 | 15 | 1 | 1 | gcd(10, 15) = 5 | 2 | 2 |
| 3 | 4 | 1 | 3 | 4 (1..3 and 2..3 have gcd 1) | 1 | 2 |
| 4 | 8 | 4 | 3 | 4 | 2 | 2 |
| 5 | 12 | 4 | 3 | 4 | 3 | 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int longestGcdAboveOne(const vector<int>& nums) {
    int n = (int)nums.size();
    vector<int> lg(n + 1, 0);
    for (int len = 2; len <= n; len++) lg[len] = lg[len / 2] + 1;
    vector<vector<int>> table = {nums};
    for (int k = 1; (1 << k) <= n; k++) {
        table.emplace_back(n - (1 << k) + 1);
        for (int i = 0; i < (int)table[k].size(); i++)
            table[k][i] = gcd(table[k - 1][i], table[k - 1][i + (1 << (k - 1))]);
    }
    auto rangeGcd = [&](int left, int right) {
        int k = lg[right - left + 1];
        return gcd(table[k][left], table[k][right - (1 << k) + 1]);
    };

    int left = 0, best = 0;
    for (int right = 0; right < n; right++) {
        // Test left <= right first: an element equal to 1 empties the window.
        while (left <= right && rangeGcd(left, right) == 1) left++;
        best = max(best, right - left + 1);
    }
    return best;
}

int main() {
    assert(longestGcdAboveOne({6, 10, 15, 4, 8, 12}) == 3);
    assert(longestGcdAboveOne({}) == 0);
    assert(longestGcdAboveOne({1}) == 0);
    assert(longestGcdAboveOne({7}) == 1);
    assert(longestGcdAboveOne({6, 10, 15}) == 2);       // pairs share a factor, all three do not
    assert(longestGcdAboveOne({2, 4, 1, 6, 3, 9}) == 3);  // [6, 3, 9], after the 1
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n log V) time to build. The window loop makes at most 2n table queries, because every query is followed by a step of `left` or of `right`. That adds O(n log V). Space is O(n log n).

**Edge cases:** the value 1, which belongs to no good subarray; every element equal; one element.

**Follow-up:** "Can you do it without a table?" The gcd of a subarray is greater than 1 **exactly when** some prime divides all its elements. If the gcd is above 1, any prime factor of it divides every element. If a prime divides every element, the gcd is at least that prime. So factor each number, and for each prime track the current run of neighbors that it divides. The answer is the longest run. With trial division this is O(n * sqrt(V)) time.

### P4. Find a Value of a Mysterious Function Closest to Target ([LeetCode 1521](https://leetcode.com/problems/find-a-value-of-a-mysterious-function-closest-to-target/), Hard)

**Problem:** Here `func(arr, l, r)` is the bitwise AND of `arr[l..r]`. Choose `l <= r` to make `|func(arr, l, r) - target|` as small as possible, and return that smallest difference. The limits are n up to 100,000, values from 1 to 1,000,000, and `target` from 0 to 10,000,000.

**Example:** `arr = [9, 12, 3, 7, 15]`, `target = 5` gives 2. Some subarray has AND 3 and some has AND 7, and none has AND 4, 5 or 6.

**Pattern:** Sparse table, Binary search on index, Subarray bitwise states

**How to recognize it:** "AND of a subarray" and "closest to target". AND is idempotent, so a sparse table gives any subarray's AND. AND can only turn bits off as the subarray grows, so for a fixed `l` the values never rise. Sorted values mean binary search.

**Brute force:** Compute the AND of all pairs `(l, r)` while extending `r`. O(n^2) time, about 5 billion pairs for n = 100,000.

**Key idea:** For each `l`, binary search the first `r` where `AND(l..r) <= target`. The closest value is there, or one step before it. Before that point all values are above the target, and the last of them is the smallest. From that point on all values are at most the target, and the first of them is the largest.

**Dry run:** the second column shows all values for `r = l..4`. The code reads only the ones that the binary search visits.

| l | AND for r = l..4 | First r with AND <= 5 | Values compared | Best |
|---|---|---|---|---|
| 0 | 9, 8, 0, 0, 0 | 2 | 0 and 8 | 3 |
| 1 | 12, 0, 0, 0 | 2 | 0 and 12 | 3 |
| 2 | 3, 3, 3 | 2 | 3 only (nothing before `r = l`) | 2 |
| 3 | 7, 7 | none | 7 (the last one) | 2 |
| 4 | 15 | none | 15 | 2 |

The follow-up explains `closestBySets`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int closestToTarget(vector<int>& arr, int target) {
        int n = (int)arr.size();
        vector<int> lg(n + 1, 0);
        for (int len = 2; len <= n; len++) lg[len] = lg[len / 2] + 1;
        vector<vector<int>> table = {arr};
        for (int k = 1; (1 << k) <= n; k++) {
            table.emplace_back(n - (1 << k) + 1);
            for (int i = 0; i < (int)table[k].size(); i++)
                table[k][i] = table[k - 1][i] & table[k - 1][i + (1 << (k - 1))];
        }
        auto rangeAnd = [&](int left, int right) {
            int k = lg[right - left + 1];
            return table[k][left] & table[k][right - (1 << k) + 1];
        };

        int best = INT_MAX;
        for (int left = 0; left < n; left++) {
            int low = left, high = n;  // high = n means "no end is small enough"
            while (low < high) {
                int mid = low + (high - low) / 2;
                if (rangeAnd(left, mid) <= target) high = mid;
                else low = mid + 1;
            }
            if (low < n) best = min(best, abs(rangeAnd(left, low) - target));
            if (low > left) best = min(best, abs(rangeAnd(left, low - 1) - target));
        }
        return best;
    }
};

int closestBySets(const vector<int>& arr, int target) {
    int best = INT_MAX;
    vector<int> ending, next;  // distinct AND values of the subarrays that end here
    for (int x : arr) {
        next = {x};
        for (int value : ending)
            if ((value & x) != next.back()) next.push_back(value & x);  // equal values are neighbors
        for (int value : next) best = min(best, abs(value - target));
        ending = next;
    }
    return best;
}

int main() {
    Solution solution;
    vector<int> a = {9, 12, 3, 7, 15};
    assert(solution.closestToTarget(a, 5) == 2);
    vector<int> same = {1000000, 1000000, 1000000};
    assert(solution.closestToTarget(same, 1) == 999999);
    vector<int> one = {5};
    assert(solution.closestToTarget(one, 10000000) == 9999995);  // target above every value
    vector<int> bits = {1, 2, 4, 8, 16};
    assert(solution.closestToTarget(bits, 0) == 0);

    mt19937 rng(2024);
    for (int trial = 0; trial < 500; trial++) {
        vector<int> r(1 + rng() % 12);
        for (int& x : r) x = 1 + rng() % 63;
        int target = rng() % 70;
        int expected = INT_MAX;
        for (int i = 0; i < (int)r.size(); i++)
            for (int j = i, value = r[i]; j < (int)r.size(); j++) {
                value &= r[j];
                expected = min(expected, abs(value - target));
            }
        assert(solution.closestToTarget(r, target) == expected);
        assert(closestBySets(r, target) == expected);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** The sparse table solution takes O(n log n) time: the build, then n binary searches with O(1) queries. Space is O(n log n).

**Edge cases:** one element; a target above every value or equal to 0; all values equal.

**Follow-up:** "Use less memory." Keep the set of distinct AND values of the subarrays that end at the current index (`closestBySets`). Each time the value changes as the start moves left, at least one of the 1 bits of `arr[r]` is lost. Values up to 1,000,000 have at most 20 bits, so the set has at most 21 values. That is O(20 n) time and O(21) extra space. It is the stronger answer for this problem. The table is more general, because it answers any given range.

## Common pitfalls

1. **Using the overlapping query for sum or XOR.** The overlap is counted twice (or cancels itself in XOR). Use prefix sums, or blocks that do not overlap.
2. **Wrong start of the second block.** `right - (1 << k)` starts one position too early and misses `nums[right]`. The correct start is `right - (1 << k) + 1`.
3. **Wrong loop bound in the build.** The last block starts at `i = n - 2^k`, so the condition is `i + (1 << k) <= n`. With `<` you lose that entry.
4. **Querying an empty range.** With `left > right` the length is 0 or less, and no `k` exists. Check `left <= right` first, as P3 does. If the two ends can come in any order, swap them.
5. **Using the table after the array changed.** The table keeps the old values and gives old answers without any error. Rebuild, or use a segment tree.
6. **Forgetting the memory.** The table holds about `n log2 n` values. For 10 million `int` values that is roughly 900 MB. Think about the limit before you build.

## Practice list

- [ ] [Range Sum Query - Immutable](https://leetcode.com/problems/range-sum-query-immutable/) (LeetCode 303, Easy): notice that prefix sums beat a sparse table here.
- [ ] [XOR Queries of a Subarray](https://leetcode.com/problems/xor-queries-of-a-subarray/) (LeetCode 1310, Medium): XOR is not idempotent, but it can be undone.
- [ ] [Longest Continuous Subarray With Absolute Diff Less Than or Equal to Limit](https://leetcode.com/problems/longest-continuous-subarray-with-absolute-diff-less-than-or-equal-to-limit/) (LeetCode 1438, Medium): a sliding window with a max table and a min table.
- [ ] [Smallest Subarrays With Maximum Bitwise OR](https://leetcode.com/problems/smallest-subarrays-with-maximum-bitwise-or/) (LeetCode 2411, Medium): for each start, binary search the first end that reaches the best OR.
- [ ] [Number of Subarrays With GCD Equal to K](https://leetcode.com/problems/number-of-subarrays-with-gcd-equal-to-k/) (LeetCode 2447, Medium): for a fixed start, the gcd only falls.
- [ ] [Shortest Subarray With OR at Least K II](https://leetcode.com/problems/shortest-subarray-with-or-at-least-k-ii/) (LeetCode 3097, Medium): a sliding window that reads the OR from a table.
- [ ] [Maximum Number of Robots Within Budget](https://leetcode.com/problems/maximum-number-of-robots-within-budget/) (LeetCode 2398, Hard): window maximum plus window sum.
- [ ] [Find Building Where Alice and Bob Can Meet](https://leetcode.com/problems/find-building-where-alice-and-bob-can-meet/) (LeetCode 2940, Hard): handle the easy cases, then binary search for the first taller building with a max table.
- [ ] [Find Subarray With Bitwise OR Closest to K](https://leetcode.com/problems/find-subarray-with-bitwise-or-closest-to-k/) (LeetCode 3171, Hard): P4 with OR, so the values rise.
- [ ] [Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram/) (LeetCode 84, Hard): split at the position of the minimum, then compare with the stack solution.

## Interview questions

<details>
<summary><strong>Q1. Why may the two blocks overlap for a minimum but not for a sum?</strong></summary>

Minimum is idempotent: seeing the same value twice does not change the result. A sum adds the shared elements twice. More exactly, the query is safe when the operation is associative and `op(x, x) = x`, which holds for min, max, gcd, AND and OR.

</details>

<details>
<summary><strong>Q2. Sparse table or segment tree: how do you choose?</strong></summary>

If the array never changes and the operation is idempotent, a sparse table answers in O(1) with very short code. It costs O(n log n) memory and has no cheap update. A segment tree uses O(n) memory, supports changes, and answers in O(log n). If changes are possible, I choose the segment tree.

</details>

<details>
<summary><strong>Q3. Can you get O(1) queries for an operation that is not idempotent?</strong></summary>

Yes. If the operation can be undone, like sum, prefix values are enough. For any associative operation, a disjoint sparse table stores results from the middle of each block outwards. The highest differing bit of `left` and `right` picks the level, and two pieces that do not overlap give the answer.

</details>

<details>
<summary><strong>Q4. How would you return the position of the minimum, and where is that useful?</strong></summary>

Store positions, and let the operation keep the position with the smaller value, or the left one on a tie. It helps to split a problem at the minimum, as in the largest rectangle in a histogram. It also finds the lowest common ancestor through an Euler tour.

</details>
