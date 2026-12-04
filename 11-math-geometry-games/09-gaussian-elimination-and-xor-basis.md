# Gaussian Elimination and XOR Basis

> **Level:** Expert · **Priority:** T3 · **Time:** 150 min · **Read first:** [Bit manipulation](../05-core-patterns/17-bit-manipulation.md), [Modular arithmetic](03-modular-arithmetic.md) · **Next:** [FFT and NTT](10-fft-and-ntt.md)

Gaussian elimination solves many linear equations by removing one unknown at a time. The XOR basis is the same idea applied to the bits of numbers, and it answers questions about the XOR of any subset.

## Quick revision

- A **linear equation** adds unknowns multiplied by known numbers, such as `2x + 3y = 7`.
- Three **row operations** keep the solutions: swap two rows, multiply a row by a nonzero number, add a multiple of one row to another.
- A **pivot** is the nonzero entry that you use to clear its column. If the entry in its place is 0, swap in a lower row. If no row works, that unknown is **free** (it may take any value).
- The **rank** is the number of pivots.
- A row `0 0 0 | nonzero` means **no solution**. Otherwise, rank equal to the number of unknowns means **one** solution, and a smaller rank means **many**.
- Cost: O(n^3) for n equations and n unknowns.
- With doubles, pick the entry with the **largest absolute value** as the pivot, and treat tiny values as 0.
- **Modulo a prime p**, dividing means multiplying by the modular inverse. A solvable system has `p^(unknowns - rank)` solutions.
- **Modulo 2**, adding a row is XOR. A `bitset` row handles many columns in one machine operation.
- **XOR basis:** keep at most one number for each highest bit. To insert `x`, XOR it with the stored numbers from the top bit down.
- **Largest subset XOR:** from the top bit down, XOR a stored number into the answer if that makes the answer bigger.
- A basis of size r builds exactly `2^r` different values, counting 0 from the empty subset.
- **k-th smallest XOR:** first make each highest bit appear in only one stored number. Then the bits of `k` say which numbers to XOR.
- **Lights out:** each button is pressed 0 or 1 times. Each lamp gives one equation modulo 2.

## How to recognize it

Ask these five questions.

1. Are there unknown choices or values, and is each condition a **sum or XOR** of them times known numbers?
2. Must every condition hold **exactly**? Inequalities such as "at most" are not enough.
3. May each unknown take **any value** (a real number, a remainder modulo p, a bit under XOR)? "Use each item at most once" with an ordinary sum fails this.
4. For XOR questions: may you choose **any subset**, not only a pair and not only a contiguous part?
5. Do the limits fit? Think of a few hundred unknowns for O(n^3), a few thousand modulo 2 with bitsets, or numbers below `2^60` for a XOR basis, even with 100,000 of them.

Yes to 1, 2, 3 and 5 means elimination. For a question about XOR values of subsets, yes to 4 and 5 means a XOR basis.

| Words or shape in the problem | What they tell you |
|---|---|
| "find x1..xn that satisfy all these equations" | Gaussian elimination |
| "answer modulo a prime", with equations | Elimination with modular inverses |
| "pressing a switch toggles these lamps", "turn all lights off" | A system modulo 2 |
| "maximum XOR of any subset", "of any subsequence" | XOR basis, greedy from the top bit |
| "can X be written as the XOR of some elements" | Insert all, then reduce X |
| "how many different XOR values" | `2^rank` |
| "how many subsets have XOR equal to X" | `2^(n - rank)` if X can be built, else 0 |
| "k-th smallest XOR value" | Reduced XOR basis |
| "product of the chosen numbers is a perfect square" | Each number becomes a vector of prime exponents modulo 2. The XOR must be 0. |
| "walk from u to v, edges may repeat, maximize the XOR of the weights" (undirected, connected) | XOR of one path, improved by a basis of all cycle XORs |
| "expected number of steps", where states can repeat | One linear equation per state, solved with doubles |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Largest XOR of **two** numbers | [Binary trie](../07-trees/13-trie.md) | A basis cannot force the subset size to be two. |
| XOR of a **subarray** | [Prefix sums](../05-core-patterns/06-prefix-sums.md) with XOR, plus a hash map or trie | A basis forgets positions and skips items freely. |
| A subset with a given **ordinary sum** | [0/1 knapsack](../09-dynamic-programming/04-zero-one-knapsack.md) | Ordinary addition has carries, and each item is used 0 or 1 times, not any real amount. |
| Largest **OR** or **AND** of a subset | [Bit manipulation](../05-core-patterns/17-bit-manipulation.md) | OR and AND cannot be undone, so nothing can be eliminated. |
| Flip **k neighbors in a line** | [Difference arrays](../05-core-patterns/07-difference-array-and-sweep-line.md) with a greedy | The leftmost wrong item forces the next flip. |
| Each equation links **two** variables, such as `a / b = 2` | [Graph search](../08-graphs/02-bfs-and-dfs.md) or [union-find](../08-graphs/07-union-find.md) | Follow a path between the two variables. |
| Inequalities such as `x - y <= 3` | [Bellman-Ford](../08-graphs/09-bellman-ford-and-spfa.md) | Elimination needs equalities. |

## 1. The idea in plain English

You buy fruit twice. The first bill says 1 apple and 1 banana cost 5. The second says 1 apple and 3 bananas cost 11. The difference between the bills is 2 extra bananas for 6 extra coins. So a banana costs 3, and an apple costs 2.

```text
a +  b =  5
a + 3b = 11     subtract the first row:   2b = 6,  so b = 3
                put b back in the first:  a = 5 - 3 = 2
```

You removed `a`, solved the smaller problem, and put the result back. Gaussian elimination does this in a fixed order.

## 2. Elimination by hand on a 3 by 3 system

```text
 x +  y +  z =  6
2x + 2y +  z =  9
 x + 3y + 2z = 13
```

Write only the numbers. This table is the **augmented matrix**: one row per equation, one column per unknown, and a last column for the right side.

```text
start               R1 = R1 - 2*R0       swap R1 and R2
                    R2 = R2 - R0

[ 1  1  1 |  6 ]    [ 1  1  1 |  6 ]     [ 1  1  1 |  6 ]
[ 2  2  1 |  9 ]    [ 0  0 -1 | -3 ]     [ 0  2  1 |  7 ]
[ 1  3  2 | 13 ]    [ 0  2  1 |  7 ]     [ 0  0 -1 | -3 ]
```

1. **Column x.** The pivot is the 1 in row 0. Subtract multiples of row 0 so that rows 1 and 2 get 0 in this column.
2. **Column y.** Row 1 has 0 here, so it cannot be the pivot. Row 2 has 2. Swap them. The row below already has 0.
3. **Column z.** The pivot is -1. There is nothing below.

The matrix is now a staircase, called **row echelon form**. Solve from the bottom up. This is **back substitution**.

```text
-z = -3                 z = 3
2y + z = 7              2y = 4,    y = 2
 x + y + z = 6           x = 6 - 5, x = 1
```

**Gauss-Jordan** is a variant: scale each pivot to 1 and clear the column **above and below** it. Then the last column is the answer. The code uses it.

### Why row operations are safe

A solution of the old rows also satisfies the new rows, because each new row is built from old rows. Every operation can also be undone by an operation of the same kind. So the old rows are built from the new rows too. Both systems have exactly the same solutions.

### One solution, none, or many

```text
x +  y = 2        [1 1 | 2]          x +  y = 2        [1 1 | 2]
2x + 2y = 4  -->  [0 0 | 0]          2x + 2y = 5  -->  [0 0 | 1]
many: y is free, x = 2 - y           none: 0 = 1 is false
```

After elimination, look in this order:

1. A row with all coefficients 0 and a nonzero right side means **no solution**.
2. Otherwise a solution exists. Choose any values for the free unknowns, and each pivot row then fixes its own unknown.
3. So it is **unique** exactly when there are no free unknowns, which means the rank equals the number of unknowns.

### The algorithm

```text
rank = 0
for each column of unknowns:
    find a row at position rank or lower with a nonzero entry here
    if there is none: this unknown is free, go to the next column
    swap that row into position rank
    divide it by the pivot, so the pivot becomes 1
    subtract multiples of it from every other row
    rank = rank + 1
```

With m equations and n unknowns there are at most min(m, n) pivots. Each pivot updates m rows of n + 1 entries. That is O(m * n * min(m, n)), or O(n^3) for a square system.

### Doubles need a careful pivot

Computers round decimal numbers. Below, the true answer is very close to x = 1, y = 1.

```text
0.00000000000000001 x + y = 1        (the first coefficient is 1e-17)
                    x + y = 2
```

If you use `1e-17` as the pivot, you must subtract the first row times `1e17` from the second. The numbers 1 and 2 in that row are too small to survive next to `1e17`. With `double`, you get y = 1 and then **x = 0**, which is wrong.

**Partial pivoting** fixes this case: in each column, among the rows not yet used, choose the entry with the largest absolute value as the pivot. It does not remove every rounding problem. Also, never test `value == 0` on doubles. A value that should be 0 may be left as a tiny number, so compare with a small limit `EPS`. A fixed limit such as `1e-9` suits inputs of ordinary size, not very large or very small ones.

## 3. Elimination modulo a prime

Many problems want answers modulo a prime p. The algorithm stays the same, with two changes.

- **No division.** To make a pivot 1, multiply the row by the **modular inverse** of the pivot: the number that gives 1 when multiplied by it. For a prime p, the inverse of `a` is `a^(p-2) mod p`. [Modular arithmetic](03-modular-arithmetic.md) explains why.
- **No rounding.** Any nonzero entry is a good pivot, and testing for 0 is exact.

A tiny example modulo 7:

```text
2x +  y = 5        [2 1 | 5]   multiply R0 by 4 (the inverse of 2)    [1 4 | 6]
 x + 3y = 4        [1 3 | 4]   R1 = R1 - R0                           [0 6 | 5]
                               multiply R1 by 6 (the inverse of 6)    [0 1 | 2]
                               R0 = R0 - 4 * R1                       [1 0 | 5]
```

So x = 5 and y = 2. Check: 2 * 5 + 2 = 12, which is 5 modulo 7.

Free unknowns can take any of the p values. So a solvable system has exactly `p^(unknowns - rank)` solutions.

The modulus must be prime. Modulo 4, the number 2 has no inverse, because `2 * k` is never 1. A composite modulus needs a different method, which this chapter does not cover.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long power(long long base, long long exponent, long long mod) {
    long long result = 1;
    while (exponent > 0) {
        if (exponent & 1) result = result * base % mod;
        base = base * base % mod;
        exponent >>= 1;
    }
    return result;
}

// a is the augmented matrix: at least one row, each with the coefficients and then the right side.
// p must be a prime below 3 * 10^9, so that a product of two residues fits in long long.
// Returns the rank, or -1 if there is no solution. x gets one solution (free unknowns are 0).
int solveModPrime(vector<vector<long long>> a, long long p, vector<long long>& x) {
    int rows = a.size(), vars = a[0].size() - 1, rank = 0;
    for (auto& row : a)
        for (long long& value : row) value = (value % p + p) % p;  // % can give a negative result
    vector<int> pivotRow(vars, -1);
    for (int col = 0; col < vars && rank < rows; col++) {
        int found = rank;
        while (found < rows && a[found][col] == 0) found++;
        if (found == rows) continue;  // free unknown
        swap(a[found], a[rank]);
        long long inverse = power(a[rank][col], p - 2, p);
        for (long long& value : a[rank]) value = value * inverse % p;
        for (int r = 0; r < rows; r++) {
            if (r == rank || a[r][col] == 0) continue;
            long long factor = a[r][col];
            for (int c = col; c <= vars; c++)
                a[r][c] = (a[r][c] - factor * a[rank][c] % p + p) % p;
        }
        pivotRow[col] = rank++;
    }
    for (int r = rank; r < rows; r++)
        if (a[r][vars] != 0) return -1;  // 0 = nonzero
    x.assign(vars, 0);
    for (int col = 0; col < vars; col++)
        if (pivotRow[col] != -1) x[col] = a[pivotRow[col]][vars];
    return rank;
}

int main() {
    vector<long long> x;
    assert(solveModPrime({{2, 1, 5}, {1, 3, 4}}, 7, x) == 2);
    assert((x == vector<long long>{5, 2}));
    assert(solveModPrime({{1, 1, 2}, {2, 2, 4}}, 5, x) == 1);  // y is free: 5 solutions
    assert(solveModPrime({{1, 1, 2}, {2, 2, 0}}, 5, x) == -1);  // 0 = 1
    assert(solveModPrime({{0, 0}}, 5, x) == 0);  // 0 * x = 0, any x works
    assert(solveModPrime({{-1, 2}}, 5, x) == 1);  // -x = 2
    assert((x == vector<long long>{3}));
    cout << "All tests passed\n";
}
```

The cost is as before, plus O(log p) for the inverse at each pivot.

## 4. Elimination modulo 2 with bitsets

Modulo 2, every number is 0 or 1. Addition and subtraction are both **XOR** (1 when the two bits differ). The only possible pivot is 1, so no inverse is needed. One row operation is "XOR the pivot row into this row".

```text
x0 + x1      = 1       [1 1 0 | 1]    R2 ^= R0    [1 1 0 | 1]    R2 ^= R1    [1 1 0 | 1]
     x1 + x2 = 1       [0 1 1 | 1]                [0 1 1 | 1]                [0 1 1 | 1]
x0      + x2 = 0       [1 0 1 | 0]                [0 1 1 | 1]                [0 0 0 | 0]
```

The rank is 2 and `x2` is free, so there are `2^1 = 2` solutions:

- `x2 = 0` gives `x1 = 1` and `x0 = 0`.
- `x2 = 1` gives `x1 = 0` and `x0 = 1`.

A `bitset` packs a row into machine words of w bits (32 or 64). So `rows[r] ^= rows[rank]` handles w columns at once, and about n^3 bit operations become n^3 / w word operations. Its size is fixed, so use the largest allowed. Full program: [P3](#p3-lights-out-with-gaussian-elimination-modulo-2-classic-advanced).

## 5. XOR linear basis

Think of paint: a color that you can already mix adds nothing to your shelf. A **XOR basis** is a small shelf of numbers that mixes (by XOR) exactly what the original numbers can.

A number is **buildable** if it is the XOR of some chosen subset. The empty subset builds 0. In `[6, 5, 3, 9]`, the number 3 adds nothing new, because `3 = 6 ^ 5`. A basis is elimination modulo 2: each number is a row, and each bit is a column.

### Insert

Keep one slot for each bit position. `slot[b]` is empty (0) or holds a number whose **highest** 1 bit is `b`. To insert `x`, look at its bits from high to low. At a 1 bit `b`:

- If `slot[b]` is empty, store `x` there and stop.
- If not, replace `x` with `x ^ slot[b]`. Bit `b` becomes 0, and higher bits do not change.

If `x` becomes 0, it was already buildable. Replacing `x` loses nothing: XOR with `slot[b]` again gives the old `x` back.

| Insert | What happens | slot[3] | slot[2] | slot[1] | slot[0] | Rank |
|---|---|---|---|---|---|---|
| 6 = 0110 | bit 2: slot empty, store 6 | - | 6 | - | - | 1 |
| 5 = 0101 | bit 2: 5 ^ 6 = 3. Bit 1: slot empty, store 3 | - | 6 | 3 | - | 2 |
| 3 = 0011 | bit 1: 3 ^ 3 = 0. Nothing to store | - | 6 | 3 | - | 2 |
| 9 = 1001 | bit 3: slot empty, store 9 | 9 | 6 | 3 | - | 3 |

The **rank** is the number of filled slots. The stored numbers are also called **vectors**. No group of them XORs to 0, because the highest bit in the group appears only once. So no two of their `2^rank` subsets build the same value. The table gives 8 values from 16 subsets. In general, each buildable value comes from exactly `2^(n - rank)` of the `2^n` subsets. The reason: "which numbers do I take" is a system modulo 2 with n unknowns and this rank.

### Queries

**Contains x, and minimum of x ^ v** (v is any buildable value). From the top bit down, XOR `slot[b]` into `x` whenever `x` has bit `b`. The result has 0 in every filled position. Any other choice differs from it by a nonzero buildable value, whose highest bit is a filled position. The other choice has a 1 there, so it is larger. `x` is buildable exactly when the minimum is 0.

**Maximum.** Start with 0. From the top bit down, XOR `slot[b]` in if the result grows. Only `slot[b]` can still change bit `b`, because lower slots have no bit there. And bit `b` is worth more than all lower bits together.

| b | slot[b] | answer before | answer ^ slot[b] | Take it? | answer after |
|---|---|---|---|---|---|
| 3 | 9 | 0 | 9 | yes | 9 |
| 2 | 6 | 9 | 15 | yes | 15 |
| 1 | 3 | 15 | 12 | no | 15 |

**k-th smallest.** First **reduce** the basis: make each slot's highest bit 0 in every other slot. Here 6 = 0110 contains bit 1, so replace it with 6 ^ 3 = 5.

```text
slots:     9 = 1001    6 = 0110    3 = 0011
reduced:   9 = 1001    5 = 0101    3 = 0011       sorted: v0 = 3, v1 = 5, v2 = 9
```

Now the bits of `k` say which vectors to XOR, counting `k` from 0:

| k | 000 | 001 | 010 | 011 | 100 | 101 | 110 | 111 |
|---|---|---|---|---|---|---|---|---|
| Value | 0 | 3 | 5 | 3^5 = 6 | 9 | 9^3 = 10 | 9^5 = 12 | 9^5^3 = 15 |

The values come out sorted. Take two values of `k` whose highest differing bit is i, so only the larger one uses `v_i`. Look at the leading bit of `v_i`. In a reduced basis, no other vector has it. So the larger value has 1 there and the smaller has 0. All higher bits are equal, because `v_i` and the vectors below it have no bits that high. Without reducing, `k = 2` would give 6 and `k = 3` would give 5, out of order.

**Watch the 0.** The list above includes 0 from the empty subset. If the problem requires a **non-empty** subset, 0 counts only when some inserted number was rejected (rank < n), because only then does a non-empty subset XOR to 0.

### Full implementation

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class XorBasis {  // for values from 0 to 2^63 - 1
    static const int BITS = 63;
    array<unsigned long long, BITS> slot{};  // slot[b] is 0, or its highest 1 bit is b
    int filled = 0;
    long long inserted = 0;

public:
    bool insert(unsigned long long x) {  // false: x was already buildable
        inserted++;
        for (int b = BITS - 1; b >= 0; b--) {
            if (!((x >> b) & 1)) continue;
            if (slot[b] == 0) {
                slot[b] = x;
                filled++;
                return true;
            }
            x ^= slot[b];
        }
        return false;
    }
    unsigned long long minXor(unsigned long long x) const {  // smallest x ^ buildable
        for (int b = BITS - 1; b >= 0; b--)
            if ((x >> b) & 1) x ^= slot[b];  // XOR with an empty slot changes nothing
        return x;
    }
    bool contains(unsigned long long x) const { return minXor(x) == 0; }
    unsigned long long maxXor(unsigned long long x = 0) const {  // largest x ^ buildable
        for (int b = BITS - 1; b >= 0; b--) x = max(x, x ^ slot[b]);
        return x;
    }
    int rank() const { return filled; }
    unsigned long long countValues() const { return 1ULL << filled; }  // includes 0

    // k-th smallest buildable value, k from 0 (which is the value 0). Needs k < countValues().
    unsigned long long kth(unsigned long long k) const {
        assert(k < countValues());
        auto reduced = slot;
        for (int b = 0; b < BITS; b++)
            for (int high = b + 1; high < BITS; high++)
                if (reduced[b] != 0 && ((reduced[high] >> b) & 1)) reduced[high] ^= reduced[b];
        unsigned long long result = 0;
        for (int b = 0, index = 0; b < BITS; b++) {
            if (reduced[b] == 0) continue;
            if ((k >> index) & 1) result ^= reduced[b];
            index++;
        }
        return result;
    }
    // k-th smallest value of a NON-EMPTY subset, k from 1. Returns false if there are fewer.
    bool kthNonEmpty(unsigned long long k, unsigned long long& value) const {
        bool zeroCounts = inserted > filled;  // some non-empty subset XORs to 0
        unsigned long long index = zeroCounts ? k - 1 : k;
        if (k == 0 || index >= countValues()) return false;
        value = kth(index);
        return true;
    }
    bool valid() const {  // every filled slot has the right highest bit
        int count = 0;
        for (int b = 0; b < BITS; b++) {
            if (slot[b] != 0 && (slot[b] >> b) != 1) return false;
            count += slot[b] != 0;
        }
        return count == filled;
    }
};

int main() {
    XorBasis basis;
    unsigned long long value = 0;
    assert(basis.maxXor() == 0 && basis.countValues() == 1 && !basis.kthNonEmpty(1, value));
    assert(basis.insert(6) && basis.insert(5));
    assert(!basis.insert(3));  // 3 = 6 ^ 5
    assert(basis.insert(9) && basis.rank() == 3);
    assert(basis.maxXor() == 15 && basis.maxXor(4) == 14);  // 4 ^ 10
    assert(basis.contains(12) && !basis.contains(4) && basis.minXor(4) == 1);  // 4 ^ 5
    assert(basis.kth(0) == 0 && basis.kth(2) == 5 && basis.kth(3) == 6 && basis.kth(7) == 15);
    assert(basis.kthNonEmpty(1, value) && value == 0);  // 6 ^ 5 ^ 3 is a non-empty subset

    mt19937 rng(11);
    for (int test = 0; test < 1000; test++) {  // compare with the set of all subset XORs
        XorBasis mixed;
        set<unsigned long long> all = {0}, nonEmpty;
        int n = rng() % 9;
        for (int i = 0; i < n; i++) {
            unsigned long long x = rng() % 64;
            assert(mixed.insert(x) == !all.count(x));
            set<unsigned long long> added = {x};
            for (auto v : nonEmpty) added.insert(v ^ x);
            nonEmpty.insert(added.begin(), added.end());
            all.insert(added.begin(), added.end());
        }
        vector<unsigned long long> sorted(all.begin(), all.end()), real(nonEmpty.begin(), nonEmpty.end());
        unsigned long long q = rng() % 64, low = ULLONG_MAX, high = 0;
        for (auto v : all) low = min(low, q ^ v), high = max(high, q ^ v);
        assert(mixed.valid() && mixed.countValues() == sorted.size());
        assert(mixed.minXor(q) == low && mixed.maxXor(q) == high);
        for (int k = 0; k < (int)sorted.size(); k++) assert(mixed.kth(k) == sorted[k]);
        for (int k = 1; k <= (int)real.size(); k++)
            assert(mixed.kthNonEmpty(k, value) && value == real[k - 1]);
        assert(!mixed.kthNonEmpty(real.size() + 1, value));
    }
    cout << "All tests passed\n";
}
```

| Operation | Time | Reason |
|---|---|---|
| `insert`, `contains`, `minXor`, `maxXor` | O(B) | one pass over the B bit positions |
| `kth`, `kthNonEmpty` | O(B^2) | reducing the basis. Reduce once and save it if there are many queries. |

Space is O(B), however many numbers you insert. To **merge** two bases, insert the filled slots of one into the other, in O(B^2). A plain basis has no **delete**, because a stored slot may be a mix of several inserted numbers.

## 6. Lights-out problems

**Lights out** is a grid of lamps. Pressing a cell toggles that lamp and the lamps that share a side with it. You want every lamp off.

Two facts turn the game into equations.

- **The order of presses does not matter.** A lamp only cares how many times it was toggled.
- **Pressing a cell twice does nothing.** So each cell is pressed 0 or 1 times.

Let `xi` be 1 if you press cell i. Each lamp gives one equation modulo 2: the XOR of `x` over the buttons that touch it equals its starting state. Take one row of three lamps, `1 1 0`:

```text
lamp 0:  x0 + x1      = 1       press x0 only:   1 1 0  ->  0 0 0
lamp 1:  x0 + x1 + x2 = 1
lamp 2:       x1 + x2 = 0
```

With two lamps in a row, both buttons toggle both lamps. So `1 0` can never be solved: `x0 + x1` would have to be 1 and 0 at once.

On the classic 5 by 5 board, the rank is 23, not 25. So 2 unknowns are free, only 1 starting board in 4 is solvable, and a solvable board has 4 press sets.

**Chasing the lights** is a simpler method for narrow grids. Choose the presses of the first row. Then, row by row, press exactly under each lamp that is still on above. At the end, check the last row. With c columns this costs O(2^c * r * c).

Other switch puzzles differ in which lamps each button touches. If a lamp has k states and a press adds 1, work modulo k. The right side is then `(k - state) % k`, the presses still needed. Use section 3 when k is prime.

## 7. Determinant, inverse and LU decomposition

### Determinant

One number for a square matrix. For `[[a, b], [c, d]]` it is `ad - bc`. It is 0 exactly when the rank is below n, so the system has no unique solution.

To compute it in O(n^3), eliminate without scaling rows, multiply the pivots, and flip the sign for each swap. If some column has no pivot, return 0. Adding a multiple of one row to another does not change it. In section 2 the pivots were 1, 2 and -1 with one swap, so the determinant is 2.

A known use: counting the **spanning trees** of a simple undirected graph. Take one row and column per vertex. Put degrees on the diagonal, -1 at `(u, v)` and `(v, u)` for each edge, and 0 elsewhere. Delete one row and the same column. The determinant is the count. A triangle leaves `[[2, -1], [-1, 2]]`, with determinant 3.

### Matrix inverse

The matrix `B` with `A * B = I`, where I has 1 on the diagonal and 0 elsewhere. It exists exactly when the determinant is not 0. Run Gauss-Jordan on `[A | I]`, and the right half becomes `B`. For example, the inverse of `[[0, 2], [1, 1]]` is `[[-0.5, 1], [0.5, 0]]`. Build it only when the matrix itself is needed. To solve a system, eliminate directly.

### LU decomposition with pivoting

Elimination can be saved as `P * A = L * U`. `U` is the staircase. `L` is lower triangular (only 0 above the diagonal), with 1 on its diagonal. It holds each multiplier `m` used in "row = row - m * pivot row". `P` records the row swaps.

```text
A = [2 1]      swap rows:    [4 5]  =  [1    0] * [4    5]
    [4 5]                    [2 1]     [0.5  1]   [0 -1.5]

solve A x = (3, 9):   swap b to (9, 3)
                      L y = (9, 3)   gives y = (9, -1.5)
                      U x = y        gives x = (1, 1)
```

With many right sides, factor once in O(n^3), then solve each in O(n^2).

## 8. Solved problems

### P1. Maximum subset XOR with a linear basis (Classic, Medium)

**Problem:** You get n integers from 0 to `2^63 - 1`. Choose any subset, possibly empty, so that the XOR of the chosen numbers is as large as possible.

**Example:** `[12, 10, 6, 3]` gives `15`, from `12 ^ 3`.

**Pattern:** XOR basis

**How to recognize it:** "Any subset" and "maximum XOR". With n up to 100,000 you cannot try subsets, but each number has at most 63 bits.

**Brute force:** XOR every one of the `2^n` subsets. That is O(n * 2^n). A greedy over the original numbers is wrong: on `[12, 10, 5]` it keeps 12, because adding 10 or 5 to it makes it smaller. The best is `10 ^ 5 = 15`.

**Key idea:** Replace the list by a basis, which builds the same values and has at most one vector per highest bit. On that basis the greedy is right.

**Dry run:** on `[12, 10, 6, 3]`, first the inserts, then the greedy.

| Step | Work | slots 3, 2, 1, 0 | best |
|---|---|---|---|
| insert 12 = 1100 | slot 3 is empty | 12, -, -, - | |
| insert 10 = 1010 | 10 ^ 12 = 6, slot 2 is empty | 12, 6, -, - | |
| insert 6 = 0110 | 6 ^ 6 = 0, rejected | 12, 6, -, - | |
| insert 3 = 0011 | slot 1 is empty | 12, 6, 3, - | |
| bit 3 | 0 ^ 12 = 12 is bigger | | 12 |
| bit 2 | 12 ^ 6 = 10 is smaller | | 12 |
| bit 1 | 12 ^ 3 = 15 is bigger | | 15 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long maxSubsetXor(const vector<long long>& nums) {  // every number is non-negative
    long long slot[63] = {};
    for (long long x : nums) {
        for (int b = 62; b >= 0; b--) {
            if (!((x >> b) & 1)) continue;
            if (slot[b] == 0) {
                slot[b] = x;
                break;
            }
            x ^= slot[b];
        }
    }
    long long best = 0;
    for (int b = 62; b >= 0; b--) best = max(best, best ^ slot[b]);
    return best;
}

int main() {
    assert(maxSubsetXor({12, 10, 6, 3}) == 15);
    assert(maxSubsetXor({}) == 0);
    assert(maxSubsetXor({8, 8}) == 8);  // taking both gives 0
    assert(maxSubsetXor({12, 10, 5}) == 15);  // greedy on the raw numbers gets 12
    assert(maxSubsetXor({1LL << 62, (1LL << 62) - 1}) == LLONG_MAX);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * B) time with B = 63, because each insert and the final greedy pass the bit positions once. O(B) extra space for the slots.

**Edge cases:** an empty list; all zeros; duplicates; bit 62, where the shift must be done on a 64-bit type.

**Follow-up:** "Answer many queries on a range `[l, r]`." Process r from left to right. In each slot, keep the vector with the **latest** position: when a newer vector meets an older one, swap them and continue with the older. After inserting position r, answer the queries that end at r, using only slots with position at least l.

### P2. Gaussian elimination (Classic, Hard)

**Problem:** You get m linear equations in n unknowns, as an augmented matrix of decimals. Say whether there is no solution, one, or infinitely many, and return a solution if one exists.

**Example:** the system of section 2, `[[1,1,1,6], [2,2,1,9], [1,3,2,13]]`, has one solution `(1, 2, 3)`.

**Pattern:** Gaussian elimination

**How to recognize it:** Several exact equalities, unknown real numbers, and no unknown multiplied by another. It often hides in "expected number of steps" when you can return to an earlier state, so that plain DP has no order to fill in.

**Brute force:** Cramer's rule with determinants expanded along a row costs over n! operations, and covers only square systems with one solution.

**Key idea:** One pivot per column. Take the largest absolute value, clear that column in all other rows, and read the answer from the last column.

**Dry run:** see section 2. The code takes the largest pivot, so it swaps differently, with the same answer.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

enum class Status { None, Unique, Infinite };
struct Result {
    Status status;
    vector<double> x;  // one solution, empty if there is none
};

// a has at least one row, each with n >= 1 coefficients and then the right side.
Result gaussianElimination(vector<vector<double>> a) {
    const double EPS = 1e-9;  // suits numbers of ordinary size
    int rows = a.size(), vars = a[0].size() - 1, rank = 0;
    vector<int> pivotRow(vars, -1);
    for (int col = 0; col < vars && rank < rows; col++) {
        int best = rank;
        for (int r = rank + 1; r < rows; r++)
            if (fabs(a[r][col]) > fabs(a[best][col])) best = r;
        if (fabs(a[best][col]) < EPS) continue;  // free unknown, rank stays
        swap(a[best], a[rank]);
        for (int c = vars; c >= col; c--) a[rank][c] /= a[rank][col];  // pivot is divided last
        for (int r = 0; r < rows; r++) {
            if (r == rank) continue;
            double factor = a[r][col];  // save it: the loop overwrites a[r][col]
            for (int c = col; c <= vars; c++) a[r][c] -= factor * a[rank][c];
        }
        pivotRow[col] = rank++;
    }
    for (int r = rank; r < rows; r++)
        if (fabs(a[r][vars]) > EPS) return {Status::None, {}};
    vector<double> x(vars, 0.0);  // free unknowns stay 0
    for (int col = 0; col < vars; col++)
        if (pivotRow[col] != -1) x[col] = a[pivotRow[col]][vars];
    return {rank == vars ? Status::Unique : Status::Infinite, x};
}

int main() {
    auto close = [](const vector<double>& a, const vector<double>& b) {
        if (a.size() != b.size()) return false;
        for (int i = 0; i < (int)a.size(); i++)
            if (fabs(a[i] - b[i]) > 1e-6) return false;
        return true;
    };
    Result result = gaussianElimination({{1, 1, 1, 6}, {2, 2, 1, 9}, {1, 3, 2, 13}});
    assert(result.status == Status::Unique && close(result.x, {1, 2, 3}));
    result = gaussianElimination({{1, 1, 2}, {2, 2, 4}});
    assert(result.status == Status::Infinite && close(result.x, {2, 0}));
    assert(gaussianElimination({{1, 1, 2}, {2, 2, 5}}).status == Status::None);
    assert(gaussianElimination({{0, 0}}).status == Status::Infinite);
    result = gaussianElimination({{1e-17, 1, 1}, {1, 1, 2}});  // tiny first entry
    assert(result.status == Status::Unique && close(result.x, {1, 1}));
    // A random walk on the path 0 - 1 - 2. Expected steps from 0 and 1 to reach 2:
    // E0 = 1 + E1 and E1 = 1 + (E0 + 0) / 2.
    result = gaussianElimination({{1, -1, 1}, {-0.5, 1, 1}});
    assert(close(result.x, {4, 3}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(m * n * min(m, n)) time, because there are at most min(m, n) pivots and each updates m rows of length n + 1. O(m * n) space for the copy of the matrix.

**Follow-up:** "The answer must be exact." Use fractions, or work modulo a prime if the problem allows it.

### P3. Lights out with Gaussian elimination modulo 2 (Classic, Advanced)

**Problem:** A grid has at most 400 lamps, each on (`1`) or off (`0`). Pressing a cell toggles it and its side neighbors. Return a set of presses of **smallest size** that turns all lamps off, or report that none exists.

**Example:** the single row `110` gives presses `100`: press the left cell only.

**Pattern:** Gaussian elimination, Bitset speed-up

**How to recognize it:** Toggling is addition modulo 2, order does not matter, and pressing twice cancels.

**Brute force:** Try all `2^cells` press sets, which is hopeless for 400 lamps.

**Key idea:** The XOR of two solutions is a "silent" press set: it changes no lamp. So all solutions are one solution XOR the silent sets. With f free buttons there are `2^f` silent sets, built from one basic set per free button. A silent set is fixed by its first row, because each unchanged lamp decides the press below it. So `f <= width`, and by columns `f <= height`. With 400 cells, f is at most 20: try all `2^f` solutions.

**Dry run:** on `110`. Each row is `x0 x1 x2 : lamp`.

| Column | Operation | Row 0 | Row 1 | Row 2 |
|---|---|---|---|---|
| start | | `110:1` | `111:1` | `011:0` |
| 0 | row 1 ^= row 0 | `110:1` | `001:0` | `011:0` |
| 1 | swap rows 1 and 2, row 0 ^= row 1 | `101:1` | `011:0` | `001:0` |
| 2 | row 0 ^= row 2, row 1 ^= row 2 | `100:1` | `010:0` | `001:0` |

No button is free, so `100` is the only solution.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

const int MAX_CELLS = 400;
using Row = bitset<MAX_CELLS + 1>;  // one bit per button, then the right side

// grid: at least one lamp, rows of equal length, at most 400 cells, characters '0' and '1'.
// Returns the presses ('1' = press) with the fewest presses, or an empty vector if impossible.
vector<string> solveLights(const vector<string>& grid) {
    int height = grid.size(), width = grid[0].size(), cells = height * width;
    vector<Row> rows(cells);
    int dr[] = {0, 1, -1, 0, 0}, dc[] = {0, 0, 0, 1, -1};
    for (int r = 0; r < height; r++)
        for (int c = 0; c < width; c++) {
            Row& equation = rows[r * width + c];
            for (int d = 0; d < 5; d++) {
                int nr = r + dr[d], nc = c + dc[d];
                if (nr >= 0 && nr < height && nc >= 0 && nc < width) equation[nr * width + nc] = 1;
            }
            equation[cells] = grid[r][c] == '1';
        }
    vector<int> pivotColumn, freeColumns;  // pivotColumn[r] belongs to row r
    int rank = 0;
    for (int col = 0; col < cells; col++) {
        int found = rank;
        while (found < cells && !rows[found][col]) found++;
        if (found == cells) {
            freeColumns.push_back(col);
            continue;
        }
        swap(rows[found], rows[rank]);
        for (int r = 0; r < cells; r++)
            if (r != rank && rows[r][col]) rows[r] ^= rows[rank];
        pivotColumn.push_back(col);
        rank++;
    }
    for (int r = rank; r < cells; r++)
        if (rows[r][cells]) return {};  // 0 = 1
    Row press;  // particular solution: no free button is pressed
    for (int r = 0; r < rank; r++) press[pivotColumn[r]] = rows[r][cells];
    vector<Row> silent;  // one free button, plus the pivot buttons that undo its effect
    for (int f : freeColumns) {
        Row change;
        change[f] = 1;
        for (int r = 0; r < rank; r++) change[pivotColumn[r]] = rows[r][f];
        silent.push_back(change);
    }
    Row best = press;
    for (long long step = 1; step < (1LL << silent.size()); step++) {
        press ^= silent[__builtin_ctzll(step)];  // Gray code order visits every combination once
        if (press.count() < best.count()) best = press;
    }
    vector<string> answer(height, string(width, '0'));
    for (int i = 0; i < cells; i++)
        if (best[i]) answer[i / width][i % width] = '1';
    return answer;
}

int main() {
    assert((solveLights({"110"}) == vector<string>{"100"}));
    assert((solveLights({"1"}) == vector<string>{"1"}));
    assert(solveLights({"10"}).empty());  // both buttons toggle both lamps
    assert((solveLights({"111", "111", "111"}) == vector<string>{"101", "010", "101"}));
    vector<string> dark(4, "0000");  // has free buttons, yet the best is to press nothing
    assert(solveLights(dark) == dark);
    // Pressing 0, 1 and 3 also works here, but the silent set 11011 turns it into one press.
    assert((solveLights({"00011"}) == vector<string>{"00001"}));
    cout << "All tests passed\n";
}
```

**Complexity:** with N cells, w bits per word and f free buttons, time is O(N^3 / w) to eliminate plus O(2^f * (1 + N / w)) to try the solutions. Space is O(N^2 / w) for the rows.

**Follow-up:** "Find the fewest presses for **any** system modulo 2." That is NP-hard in general. This solution is fast only because the number of free buttons is small.

## Common pitfalls

1. **A column without a pivot means "no solution".** Wrong: `if (found == rows) return false;`. That unknown is only free. Continue, and look for `0 = nonzero` at the end.
2. **Using the column number as the row number.** After the first free unknown they differ. Keep a separate `rank`.
3. **Testing doubles with `== 0`, or taking any nonzero pivot.** Rounding leaves tiny leftovers, and a tiny pivot destroys accuracy. Use `EPS` and the largest pivot.
4. **`1 << b` for large b.** `1` is an `int`. Write `1ULL << b`, or test with `(x >> b) & 1`.
5. **Wrong greedy for the maximum.** `best ^= slot[b]` for every slot can turn a 1 off. Write `best = max(best, best ^ slot[b])`.
6. **k-th smallest on an unreduced basis** gives values out of order, so reduce first. For non-empty subsets, 0 counts only if rank < n.

## Practice list

- [ ] [Sum of All Subset XOR Totals](https://leetcode.com/problems/sum-of-all-subset-xor-totals/) (LeetCode 1863, Easy): a bit that some number has is set in half of the subset XORs.
- [ ] [Maximum XOR of Two Numbers in an Array](https://leetcode.com/problems/maximum-xor-of-two-numbers-in-an-array/) (LeetCode 421, Medium): lookalike. Exactly two numbers, so use a trie.
- [ ] [Minimum Number of K Consecutive Bit Flips](https://leetcode.com/problems/minimum-number-of-k-consecutive-bit-flips/) (LeetCode 995, Hard): the leftmost 0 forces each flip.
- [ ] [Minimum Number of Flips to Convert Binary Matrix to Zero Matrix](https://leetcode.com/problems/minimum-number-of-flips-to-convert-binary-matrix-to-zero-matrix/) (LeetCode 1284, Hard): lights out on at most 3 by 3.
- [ ] [Maximum XOR of Subsequences](https://leetcode.com/problems/maximum-xor-of-subsequences/) (LeetCode 3681, Hard): the XOR of two subsequences is the XOR of one subset.
- [ ] [Partition Array for Maximum XOR and AND](https://leetcode.com/problems/partition-array-for-maximum-xor-and-and/) (LeetCode 3630, Hard): try every AND group, then use a basis on the bits where the total XOR of the rest is 0.

## Interview questions

<details>
<summary><strong>Q1. How do you know whether a linear system has zero, one or many solutions?</strong></summary>

I eliminate first. A row with all coefficients 0 and a nonzero right side means no solution. Otherwise the solution is unique exactly when every unknown has a pivot. Modulo a prime p with f free unknowns, there are p^f solutions.

</details>

<details>
<summary><strong>Q2. Why is the greedy correct for the maximum XOR on a basis?</strong></summary>

At bit b, only slot b can change that bit without touching higher ones. A 1 there is worth more than all lower bits together, so I take the vector exactly when it turns the bit on.

</details>

<details>
<summary><strong>Q3. When do you use a XOR basis and when a binary trie?</strong></summary>

A basis answers questions about any subset, in space that depends only on the number of bits. A trie keeps every number, so it can find the best partner for each one.

</details>

<details>
<summary><strong>Q4. How many subsets have XOR equal to a target t?</strong></summary>

I build a basis of the n numbers and get rank r. If t cannot be reduced to 0, the answer is 0. Otherwise it is 2^(n - r), counting the empty subset when t is 0.

</details>
