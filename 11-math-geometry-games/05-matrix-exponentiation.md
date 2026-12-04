# Matrix Exponentiation

> **Level:** Advanced · **Priority:** T2 · **Time:** 150 min · **Read first:** [Modular arithmetic](03-modular-arithmetic.md), [1D dynamic programming](../09-dynamic-programming/02-one-dimensional-dp.md) · **Next:** [Randomized algorithms](06-randomized-algorithms.md)

Some problems repeat the same small calculation a huge number of times, for example 10^18 times. Matrix exponentiation jumps over those repeats, so that you need only about 60 doublings.

## Quick revision

- A **matrix** is a grid of numbers. A **vector** here is a matrix with one column.
- If one step is `new state = M * old state`, then n steps are `M^n * start state`.
- This works when every new value is a **sum of old values times fixed numbers**. Such a rule is called **linear**.
- **Fast power:** read n in binary. Square the matrix again and again, and multiply in the squares that match the 1 bits.
- It works because matrix multiplication is **associative**: `(A * B) * C = A * (B * C)`. It is **not commutative**: `A * B` and `B * A` can differ.
- Cost: **O(k^3 log n)** time and O(k^2) space, where k is the size of the state.
- Start the result as the **identity matrix** (1 on the diagonal, 0 elsewhere).
- Fibonacci: `[[1,1],[1,0]]^n = [[F(n+1), F(n)], [F(n), F(n-1)]]` for n >= 1.
- **Building the matrix:** row i says how new value i is made from the old values.
- A constant term needs an extra state value that is always 1. A running sum needs its own state value.
- **Graph walks:** `A^k[u][v]` is the number of walks with exactly k edges from u to v, where A is the adjacency matrix.
- **Automaton states:** to count strings of length n that obey a rule, make a small machine, then count walks in it.
- **Shrink the state** when several states behave the same way. Half the states means about 8 times less work.
- Use `long long`, and take `% MOD` after every multiply and add.

## How to recognize it

Ask these four questions. If all four answers are yes, use matrix exponentiation.

1. Does one step turn a short list of numbers (the **state**) into the next list?
2. Is every new number a sum of old numbers, each times a fixed number? There is no `max`, no `min`, and no product of two state values. (Extra terms such as `+ 3` are fine, see section 5.)
3. Is the rule the same at every step?
4. Is the number of steps too large for a loop (such as 10^9 or 10^18), while the state is small (about 100 values or fewer)?

The limits are your strongest clue. A tiny state and a giant step count almost always point here, or to a closed formula.

| Words or shapes in the problem | What they tell you |
|---|---|
| "n-th term", with `n <= 10^18` | A linear recurrence. A **recurrence** is a rule that builds each term from earlier terms |
| "exactly k moves", "exactly k steps", with huge k | One move is one multiplication by the same matrix |
| "number of walks of length k", at most about 100 nodes | Power of the adjacency matrix |
| "number of strings of length n" with rules about neighbor letters | Automaton states: one state for each thing you must remember |
| "grid with n rows and 3 columns", n huge | The states are the valid rows. The matrix says which row may follow which |
| "after t transformations, how long is the string", huge t | Count each letter. One transformation is one matrix |
| "return the answer modulo 10^9 + 7" and a huge n | The answer grows very fast, and you need counting plus fast power |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| n is only about 10^5 or 10^6 | [1D DP](../09-dynamic-programming/02-one-dimensional-dp.md) or [state machine DP](../09-dynamic-programming/10-state-machine-dp.md) | A plain loop is fast enough, shorter and safer. |
| The rule uses `max` or `min` | [DP](../09-dynamic-programming/02-one-dimensional-dp.md) | Normal matrix multiplication only adds and multiplies. (A changed version exists, see the follow-up in [P2](#p2-count-paths-of-length-k-in-a-graph-classic-medium).) |
| The multipliers change with the step, such as `f(n) = n * f(n-1)` | [DP](../09-dynamic-programming/02-one-dimensional-dp.md) or [combinatorics](04-combinatorics.md) | There is no single matrix to raise to a power. |
| Only one number is multiplied again and again | [Fast power](03-modular-arithmetic.md) | That is the 1 by 1 case. No matrix is needed. |
| Each state has exactly one next state, and you want where you are after k steps | [Binary lifting](../12-advanced-data-structures/09-lca-and-binary-lifting.md) | The same doubling idea costs only O(states) per level. |
| "paths that never visit a node twice" | [Bitmask DP](../09-dynamic-programming/12-bitmask-dp.md) or [backtracking](../06-recursion-backtracking-greedy/04-backtracking-constraint-search.md) | A matrix power counts walks, which may repeat nodes. |
| Shortest path with any number of edges | [BFS](../08-graphs/04-bfs-shortest-path-patterns.md) or [Dijkstra](../08-graphs/08-dijkstra.md) | The number of steps is not fixed, and you do not count ways. |
| The state has thousands of values | DP with a loop, or math that is special to the problem | k^3 is too large. |

## 1. The idea in plain English

Think of a recipe that turns "today" into "tomorrow". Join it with itself, and you get one recipe that jumps 2 days. Join that with itself to jump 4 days, then 8, then 16. Ten joins reach day 1024, without visiting the days in between one by one. A matrix is such a recipe, and you can join two of them.

Here is the tiny example. The **Fibonacci numbers** start with F(0) = 0 and F(1) = 1. After that, each number is the sum of the two before it: 0, 1, 1, 2, 3, 5, 8, 13.

To make the next number you need the last two. So the state is the pair `(F(n+1), F(n))`. One step does this:

```text
new first  = old first + old second
new second = old first
```

| Steps done | State (F(n+1), F(n)) |
|---|---|
| 0 | (1, 0) |
| 1 | (1, 1) |
| 2 | (2, 1) |
| 3 | (3, 2) |
| 4 | (5, 3) |
| 5 | (8, 5) |

The step never changes. It only adds old values. So you can write it as one fixed grid of numbers, and then take a power of that grid.

## 2. Matrix multiplication from zero

A matrix with 2 rows and 2 columns looks like `[[a, b], [c, d]]`. The first row is `a b`.

To get cell (row i, column j) of `A * B`, walk along **row i of A** and **column j of B** together. Multiply the pairs and add them.

```text
A = [1 2]     B = [5 6]
    [3 4]         [7 8]

A * B = [1*5 + 2*7   1*6 + 2*8]  =  [19 22]
        [3*5 + 4*7   3*6 + 4*8]     [43 50]

B * A = [5*1 + 6*3   5*2 + 6*4]  =  [23 34]
        [7*1 + 8*3   7*2 + 8*4]     [31 46]
```

Facts you need:

- **Shapes:** an `r x m` matrix times an `m x c` matrix gives an `r x c` matrix. The two middle sizes must match.
- **Order matters.** `A * B` and `B * A` are different above.
- **Grouping does not matter.** `(A * B) * C = A * (B * C)`. This is the associative law, and fast power depends on it.
- **The identity matrix** `I` changes nothing: `I * A = A * I = A`. It plays the role of the number 1.
- **A power** `A^n` means n copies of A multiplied together. `A^0` is `I`.

## 3. Why a recurrence is a matrix power

Write the Fibonacci step as a matrix times a column vector.

```text
[F(n+2)]   [1 1]   [F(n+1)]       row 0: 1 * F(n+1) + 1 * F(n)
[F(n+1)] = [1 0] * [F(n)  ]       row 1: 1 * F(n+1) + 0 * F(n)
```

Call the grid `M` and the state after n steps `v(n)`. Then `v(n) = M * v(n-1)`. Now replace the right side again and again:

```text
v(3) = M * v(2)
     = M * (M * v(1))
     = M * (M * (M * v(0)))
     = (M * M * M) * v(0)         grouping does not matter
     = M^3 * v(0)
```

So `v(n) = M^n * v(0)`. The slow part, "repeat the step n times", became "compute one power".

## 4. Fast power of a matrix

You can compute `M^13` with few multiplications, because 13 = 8 + 4 + 1 (in binary, 1101):

| Bit of 13, from the low end | Square you have | Is the bit 1? | Result so far |
|---|---|---|---|
| 1 | M^1 | yes | M^1 |
| 0 | M^2 | no | M^1 |
| 1 | M^4 | yes | M^5 |
| 1 | M^8 | yes | M^13 |

Each new square is the previous square times itself. This is the same [fast power](03-modular-arithmetic.md) you use for numbers. Only the multiplication changed.

Here is a general template. It also multiplies a matrix by a column vector, because a vector is just a matrix with one column.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

using Matrix = vector<vector<long long>>;
const long long MOD = 1'000'000'007;

// Needs a.columns == b.rows, and every entry already between 0 and MOD - 1.
Matrix multiply(const Matrix& a, const Matrix& b) {
    int rows = (int)a.size(), inner = (int)b.size(), cols = (int)b[0].size();
    Matrix c(rows, vector<long long>(cols, 0));
    for (int i = 0; i < rows; i++)
        for (int m = 0; m < inner; m++) {
            if (a[i][m] == 0) continue;  // adds nothing, and many transition matrices are mostly zeros
            for (int j = 0; j < cols; j++)
                c[i][j] = (c[i][j] + a[i][m] * b[m][j]) % MOD;
        }
    return c;
}

Matrix identity(int size) {
    Matrix result(size, vector<long long>(size, 0));
    for (int i = 0; i < size; i++) result[i][i] = 1;
    return result;
}

Matrix power(Matrix base, long long exponent) {  // base must be square, exponent >= 0
    Matrix result = identity((int)base.size());
    while (exponent > 0) {
        if (exponent & 1) result = multiply(result, base);
        base = multiply(base, base);
        exponent >>= 1;
    }
    return result;
}

int main() {
    Matrix fib = {{1, 1}, {1, 0}};
    assert((power(fib, 0) == identity(2)));
    assert((power(fib, 5) == Matrix{{8, 5}, {5, 3}}));
    Matrix start = {{1}, {0}};  // column vector (F(1), F(0))
    assert((multiply(power(fib, 5), start) == Matrix{{8}, {5}}));
    cout << "All tests passed\n";
}
```

**Cost.** One multiplication of two k by k matrices takes about k^3 basic steps: k^2 cells, and k terms for each cell. Fast power needs at most about 2 * log2(n) multiplications: one squaring for each bit of n, and one more for each 1 bit. So the total is **O(k^3 log n)** time. The space is O(k^2), because you keep only a few matrices.

For n = 10^18 there are 60 bits. So you need at most about 120 multiplications. With k = 2 that is nothing. With k = 100 it is about 120 million basic steps, which is usually still fine. With k = 500 it is about 15 billion, which is too slow.

## 5. Building the matrix

Use this recipe.

1. **Write the rule** for one step, with small values you can check by hand.
2. **Choose the state:** every old value that the next step needs.
3. **Fill the rows.** Row i says how to make new value i. Column j holds the multiplier of old value j.
4. **Write the start state,** and decide how many steps to take.
5. **Check n = 0, 1 and 2** by hand. Most bugs show up here.

A rule that uses the last k values has k rows. The multipliers go in the top row. The other rows only move values down, with a 1 just left of the diagonal. For `f(n) = f(n-1) + f(n-2) + f(n-3)`:

```text
[new f(n)  ]   [1 1 1]   [f(n-1)]
[new f(n-1)] = [1 0 0] * [f(n-2)]      row 1: copy f(n-1)
[new f(n-2)]   [0 1 0]   [f(n-3)]      row 2: copy f(n-2)
```

If the start state is `(f(2), f(1), f(0))`, then after n steps the **bottom** value is `f(n)`. Reading the bottom value means you never need a negative exponent for small n.

### Constants and running sums

Take this rule, and also ask for the sum of all terms so far:

```text
g(0) = 0,  g(1) = 1
g(n) = 2 * g(n-1) + g(n-2) + 3
S(n) = g(0) + g(1) + ... + g(n)
```

The `+ 3` is not an old value. So add a state value that is always 1, and use the multiplier 3 on it. The sum needs its own value too. The state after n steps is `(g(n+1), g(n), S(n), 1)`.

```text
          g(n+1)  g(n)  S(n)  1
new g(n+2)   2      1     0   3     2 * g(n+1) + g(n) + 3
new g(n+1)   1      0     0   0     copy
new S(n+1)   1      0     1   0     S(n) + g(n+1)
new 1        0      0     0   1     the constant stays 1
```

| Steps | g(n+1) | g(n) | S(n) | 1 |
|---|---|---|---|---|
| 0 | 1 | 0 | 0 | 1 |
| 1 | 5 | 1 | 1 | 1 |
| 2 | 14 | 5 | 6 | 1 |
| 3 | 36 | 14 | 20 | 1 |
| 4 | 89 | 36 | 56 | 1 |

So g(4) = 36 and S(4) = 0 + 1 + 5 + 14 + 36 = 56.

### What to add to the state

| The rule also uses | Add to the state | How it changes in one step |
|---|---|---|
| A constant, `+ c` | `1` | stays `1` |
| The step number, `+ n` | `n` and `1` | `n` becomes `n + 1` |
| A power, `+ 2^n` | `p = 2^n` | `p` becomes `2 * p` |
| A running sum | `S` | `S` plus the next term |
| A second sequence that uses the first | its values too | one row for each |

If the rule differs on odd and even steps, with matrix `A` on steps 1, 3, 5 and `B` on steps 2, 4, 6, then one pair of steps is `B * A`. The step that happens first stands on the **right**. Raise `B * A` to the power n / 2, and apply `A` once more at the end if n is odd.

## 6. Counting walks in a graph

A **walk** follows edges one after another. It may visit the same node or edge many times. (A **path** usually means that no node repeats.)

The **adjacency matrix** A has `A[u][v] = 1` if there is an edge from u to v, and 0 if not.

```mermaid
graph LR
    0 --> 1
    0 --> 2
    1 --> 2
    2 --> 0
```

```text
A =     to 0  1  2          A * A =     to 0  1  2
from 0     0  1  1          from 0         1  0  1
from 1     0  0  1          from 1         1  0  0
from 2     1  0  0          from 2         0  1  1
```

Why does `A * A` count walks of 2 edges? Its cell is `sum over w of A[u][w] * A[w][v]`. Here w is the middle node. The product is 1 only when both edges exist. So the sum counts the good middle nodes. For example, `(A * A)[0][2] = 1`, for the walk 0, 1, 2.

For any length, suppose `A^i` and `A^j` already count walks of i and j edges. Every walk of `i + j` edges is at exactly one node w after i edges. So the number of such walks is `sum over w of A^i[u][w] * A^j[w][v]`. That is cell `[u][v]` of `A^i * A^j = A^(i+j)`. Therefore **`A^k[u][v]` is the number of walks with exactly k edges from u to v.**

Watch the direction of your matrix:

| Style | Meaning of a cell | One step |
|---|---|---|
| Recurrence, column vector | `M[new][old]` | `newState = M * state` |
| Adjacency matrix, row vector | `A[from][to]` | `newRow = row * A` |

Both are correct. One is the other turned over its diagonal (the **transpose**). Pick one style and keep it.

## 7. Automaton states

An **automaton** is a small machine. It is always in one of a few **states**, and each input letter moves it to another state. Counting strings of length n is then the same as counting walks of n edges in the machine.

**Example:** count strings of the letters `a` and `b`, of length n, that never contain `bbb`.

Ask: "What must I remember about the past, to know whether the next letter is allowed?" Only how many `b`s are at the end: 0, 1 or 2.

```mermaid
graph LR
    s0["0 trailing b"] -- "a" --> s0
    s0 -- "b" --> s1["1 trailing b"]
    s1 -- "a" --> s0
    s1 -- "b" --> s2["2 trailing b"]
    s2 -- "a" --> s0
```

State 2 has no arrow for `b`, because that letter would complete `bbb`. A missing arrow is how you forbid something.

| Length | In state 0 | In state 1 | In state 2 | Total |
|---|---|---|---|---|
| 0 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 0 | 2 |
| 2 | 2 | 1 | 1 | 4 |
| 3 | 4 | 2 | 1 | 7 |
| 4 | 7 | 4 | 2 | 13 |

The new state 0 is the sum of all three old states. The new state 1 is the old state 0. The new state 2 is the old state 1. So the matrix is the three-term matrix from section 5.

For any forbidden word, let the state be the length of the longest end of your string that is also a start of the word. This is the idea behind [KMP](../10-string-algorithms/02-kmp.md). For several forbidden words, use [Aho-Corasick](../10-string-algorithms/05-aho-corasick.md). For automata in general, see [finite automata](../10-string-algorithms/08-finite-automata-and-regex.md).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

using Matrix = vector<vector<long long>>;
const long long MOD = 1'000'000'007;

Matrix multiply(const Matrix& a, const Matrix& b) {
    Matrix c(a.size(), vector<long long>(b[0].size(), 0));
    for (size_t i = 0; i < a.size(); i++)
        for (size_t m = 0; m < b.size(); m++)
            for (size_t j = 0; j < b[0].size(); j++)
                c[i][j] = (c[i][j] + a[i][m] * b[m][j]) % MOD;
    return c;
}

// Strings of length n over the first `letters` lowercase letters that never contain `word`.
// word must not be empty.
long long countAvoiding(long long n, const string& word, int letters) {
    int states = (int)word.size();  // matched length 0 .. size-1. A full match is forbidden
    Matrix step(states, vector<long long>(states, 0));
    for (int from = 0; from < states; from++)
        for (int k = 0; k < letters; k++) {
            string seen = word.substr(0, from) + char('a' + k);
            int to = (int)seen.size();
            // Shrink until the end of `seen` is a start of `word`. Length 0 always works.
            while (seen.compare(seen.size() - to, to, word, 0, to) != 0) to--;
            if (to < states) step[to][from]++;
        }
    Matrix state(states, vector<long long>(1, 0));
    state[0][0] = 1;  // the empty string has matched nothing
    while (n > 0) {
        if (n & 1) state = multiply(step, state);
        step = multiply(step, step);
        n >>= 1;
    }
    long long total = 0;
    for (auto& row : state) total = (total + row[0]) % MOD;
    return total;
}

int main() {
    assert(countAvoiding(4, "bbb", 2) == 13);
    assert(countAvoiding(0, "bbb", 2) == 1);   // only the empty string
    assert(countAvoiding(5, "ab", 2) == 6);    // some b's, then some a's
    assert(countAvoiding(3, "a", 3) == 8);     // only b and c remain
    assert(countAvoiding(3, "aba", 2) == 7);   // 8 strings, only "aba" is bad
    assert(countAvoiding(5, "aa", 2) == 13);
    cout << "All tests passed\n";
}
```

## 8. Solved problems

### P1. n-th Fibonacci Number in O(log n) (Classic, Medium)

**Problem:** Return F(n) modulo 10^9 + 7, where `0 <= n <= 10^18`, F(0) = 0 and F(1) = 1.

**Example:** `n = 10` gives `55`.

**Pattern:** Matrix exponentiation

**How to recognize it:** A fixed linear rule with two old values, and an n far too large for a loop.

**Brute force:** Loop from 2 to n. O(n) time, which means up to 10^18 steps. Recursion without memory is far worse, because it is exponential.

**Key idea:** `M^n = [[F(n+1), F(n)], [F(n), F(n-1)]]`. So compute `M^n` and read the top right cell.

**Dry run:** `n = 10`, which is 1010 in binary. Read the bits from the low end.

| Bit | Square you have | Result after this bit |
|---|---|---|
| 0 | M^1 = [[1,1],[1,0]] | identity |
| 1 | M^2 = [[2,1],[1,1]] | M^2 = [[2,1],[1,1]] |
| 0 | M^4 = [[5,3],[3,2]] | unchanged |
| 1 | M^8 = [[34,21],[21,13]] | M^10 = [[89,55],[55,34]] |

The top right cell of M^10 is 55.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

const long long MOD = 1'000'000'007;
using Matrix2 = array<array<long long, 2>, 2>;

Matrix2 multiply(const Matrix2& a, const Matrix2& b) {
    Matrix2 c{};  // all zeros
    for (int i = 0; i < 2; i++)
        for (int m = 0; m < 2; m++)
            for (int j = 0; j < 2; j++)
                c[i][j] = (c[i][j] + a[i][m] * b[m][j]) % MOD;
    return c;
}

long long fibonacci(long long n) {
    Matrix2 result = {{{1, 0}, {0, 1}}};  // identity
    Matrix2 base = {{{1, 1}, {1, 0}}};
    while (n > 0) {
        if (n & 1) result = multiply(result, base);
        base = multiply(base, base);
        n >>= 1;
    }
    return result[0][1];
}

// Returns {F(n), F(n+1)}. The same doubling, written without a matrix.
pair<long long, long long> fastDoubling(long long n) {
    if (n == 0) return {0, 1};
    auto [a, b] = fastDoubling(n / 2);                // F(k), F(k+1) with k = n / 2
    long long even = a * ((2 * b - a + MOD) % MOD) % MOD;  // F(2k). + MOD avoids a negative value
    long long odd = (a * a + b * b) % MOD;            // F(2k+1)
    if (n % 2 == 0) return {even, odd};
    return {odd, (even + odd) % MOD};
}

int main() {
    assert(fibonacci(10) == 55);
    assert(fibonacci(0) == 0);
    assert(fibonacci(1) == 1);
    assert(fibonacci(2) == 1);
    assert(fibonacci(50) == 586268941);  // F(50) = 12586269025, minus 12 * MOD
    long long huge = 1'000'000'000'000'000'000LL;
    assert(fibonacci(huge) == fastDoubling(huge).first);
    for (int n = 0; n <= 300; n++) assert(fibonacci(n) == fastDoubling(n).first);
    cout << "All tests passed\n";
}
```

**Complexity:** O(log n) time, because there is one round for each bit of n and each round does at most two 2 by 2 multiplications. O(1) space for the matrix version. The recursive fast doubling uses O(log n) stack.

**Edge cases:** n = 0 (the result stays the identity, and its top right cell is 0); an n that does not fit in `int`.

**Follow-up:** "Can you avoid the matrix?" Yes, with fast doubling, shown above: `F(2k) = F(k) * (2*F(k+1) - F(k))` and `F(2k+1) = F(k)^2 + F(k+1)^2`. It has the same O(log n) cost with fewer multiplications.

### P2. Count Paths of Length k in a Graph (Classic, Medium)

**Problem:** A directed graph has n nodes (`1 <= n <= 100`). Count the walks from node s to node t with exactly k edges (`0 <= k <= 10^9`), modulo 10^9 + 7. Nodes and edges may repeat.

**Example:** With the graph of section 6, `s = 0`, `t = 2`, `k = 4` gives `2`: the walks `0-1-2-0-2` and `0-2-0-1-2`.

**Pattern:** Matrix exponentiation

**How to recognize it:** "Exactly k edges", a huge k and a small number of nodes. You count walks, and repeats are allowed.

**Brute force:** DP: for each of the k steps, push every count along every edge. O(k * (n + edges)) time. Good for small k, too slow for k = 10^9.

**Key idea:** The answer is `A^k[s][t]`.

**Dry run:** start at node 0. Row 0 of `A^i` holds the number of walks of i edges from node 0 to each node.

| i | to 0 | to 1 | to 2 | How |
|---|---|---|---|---|
| 0 | 1 | 0 | 0 | stand still |
| 1 | 0 | 1 | 1 | edges 0-1 and 0-2 |
| 2 | 1 | 0 | 1 | to 0 comes from 2. To 2 comes from 0 and 1 |
| 3 | 1 | 1 | 1 | same rule |
| 4 | 1 | 1 | 2 | to 2 = old "to 0" + old "to 1" = 1 + 1 |

The code reaches `A^4` by squaring twice. The value is the same.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

using Matrix = vector<vector<long long>>;
const long long MOD = 1'000'000'007;

Matrix multiply(const Matrix& a, const Matrix& b) {
    int n = (int)a.size();
    Matrix c(n, vector<long long>(n, 0));
    for (int i = 0; i < n; i++)
        for (int m = 0; m < n; m++) {
            if (a[i][m] == 0) continue;
            for (int j = 0; j < n; j++) c[i][j] = (c[i][j] + a[i][m] * b[m][j]) % MOD;
        }
    return c;
}

long long countWalks(int n, const vector<pair<int, int>>& edges, int s, int t, long long k) {
    Matrix base(n, vector<long long>(n, 0)), result = base;
    for (auto [from, to] : edges) base[from][to]++;  // ++ counts parallel edges separately
    for (int i = 0; i < n; i++) result[i][i] = 1;
    while (k > 0) {
        if (k & 1) result = multiply(result, base);
        base = multiply(base, base);
        k >>= 1;
    }
    return result[s][t];
}

int main() {
    vector<pair<int, int>> edges = {{0, 1}, {1, 2}, {2, 0}, {0, 2}};
    assert(countWalks(3, edges, 0, 2, 4) == 2);
    assert(countWalks(3, edges, 1, 1, 0) == 1);   // zero edges: stay where you are
    assert(countWalks(3, edges, 0, 1, 0) == 0);
    assert(countWalks(1, {{0, 0}, {0, 0}}, 0, 0, 40) == 511620083);  // 2^40 mod MOD
    assert(countWalks(2, {{0, 1}}, 0, 1, 2) == 0);  // dead end
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^3 log k) time, because there are about log k squarings and each costs n^3. O(n^2) space.

**Edge cases:** k = 0; a node with no outgoing edge; self loops; two edges between the same pair; an undirected graph (add both directions).

**Follow-up:** "Count walks with **at most** k edges." Add one extra node z, with an edge t to z and a loop z to z. Walks from s to z with exactly k + 1 edges match walks from s to t with 0 to k edges, one for one. "What about the **cheapest** walk with exactly k edges?" Replace multiply with add, and replace add with `min`: `C[i][j] = min over w of (A[i][w] + B[w][j])`. A missing edge is infinity (skip such terms to avoid overflow). The identity has 0 on the diagonal and infinity elsewhere. This operation is also associative, so fast power still works.

### P3. Knight Dialer ([LeetCode 935](https://leetcode.com/problems/knight-dialer/), Medium)

**Problem:** A chess knight stands on a phone keypad and only uses the digit keys. Count the different numbers of length n (`1 <= n <= 5000`) that it can dial with n - 1 knight jumps, from any starting digit, modulo 10^9 + 7.

**Example:** `n = 1` gives `10`, one for each digit. `n = 2` gives `20`, because there are 20 possible jumps.

```text
1 2 3        jumps:  0: 4 6     1: 6 8     2: 7 9     3: 4 8     4: 0 3 9
4 5 6                5: none    6: 0 1 7   7: 2 6     8: 1 3     9: 2 4
7 8 9
  0
```

**Pattern:** Matrix exponentiation, Counting DP

**How to recognize it:** "Count sequences of length n", where only the last item decides what may come next. The keypad is a graph with 10 nodes, and you count all walks of n - 1 edges.

**Brute force:** Follow every possible number one jump at a time. The count grows exponentially with n.

**Key idea:** The answer is the sum of **all** cells of `A^(n-1)`, because you may start and end anywhere. A DP loop, O(20n), is enough for n <= 5000. Say that first. The matrix power is what still works for n = 10^18.

**Dry run:** `count[d]` is the number of dialled numbers of this length that end at digit d.

| Length | d = 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | Total |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 10 |
| 2 | 2 | 2 | 2 | 2 | 3 | 0 | 3 | 2 | 2 | 2 | 20 |
| 3 | 6 | 5 | 4 | 5 | 6 | 0 | 6 | 5 | 4 | 5 | 46 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    using Matrix = vector<vector<long long>>;
    static constexpr long long MOD = 1'000'000'007;

    static Matrix multiply(const Matrix& a, const Matrix& b) {
        Matrix c(10, vector<long long>(10, 0));
        for (int i = 0; i < 10; i++)
            for (int m = 0; m < 10; m++) {
                if (a[i][m] == 0) continue;
                for (int j = 0; j < 10; j++) c[i][j] = (c[i][j] + a[i][m] * b[m][j]) % MOD;
            }
        return c;
    }

public:
    int knightDialer(int n) {
        const vector<vector<int>> jumps = {{4, 6}, {6, 8}, {7, 9}, {4, 8}, {0, 3, 9},
                                           {}, {0, 1, 7}, {2, 6}, {1, 3}, {2, 4}};
        Matrix base(10, vector<long long>(10, 0)), result = base;
        for (int d = 0; d < 10; d++) {
            for (int next : jumps[d]) base[d][next] = 1;
            result[d][d] = 1;
        }
        for (int steps = n - 1; steps > 0; steps >>= 1) {  // n digits need n - 1 jumps
            if (steps & 1) result = multiply(result, base);
            base = multiply(base, base);
        }
        long long total = 0;
        for (auto& row : result)
            for (long long x : row) total = (total + x) % MOD;
        return (int)total;
    }
};

int main() {
    Solution solution;
    assert(solution.knightDialer(1) == 10);  // digit 5 counts here
    assert(solution.knightDialer(2) == 20);
    assert(solution.knightDialer(3) == 46);
    assert(solution.knightDialer(4) == 104);
    assert(solution.knightDialer(3131) == 136006598);  // large n, needs the modulo
    cout << "All tests passed\n";
}
```

**Complexity:** O(log n) time: about log n rounds, each with at most two multiplications of 10^3 steps. O(1) space, since the size is fixed.

**Edge cases:** n = 1 (power 0 gives the identity, so the sum is 10); digit 5, which has no jumps.

**Follow-up:** "Make the matrix smaller." Digits that behave the same way can share a state. Let `a`, `b`, `c`, `d` be the count for **one** digit of each group: corners {1,3,7,9}, {2,8}, {4,6} and {0}. Then `a' = b + c`, `b' = 2a`, `c' = 2a + d` and `d' = 2c`. For n >= 2 the total is `4a + 2b + 2c + d`. A 4 by 4 matrix needs 64 steps for each multiplication, not 1000.

### P4. Number of Ways to Paint N × 3 Grid ([LeetCode 1411](https://leetcode.com/problems/number-of-ways-to-paint-n-3-grid/), Hard)

**Problem:** Paint a grid with n rows and 3 columns (`1 <= n <= 5000`) using 3 colors, so that cells sharing a side differ. Count the ways modulo 10^9 + 7.

**Example:** `n = 1` gives `12`: 3 choices for the first cell, then 2, then 2.

**Pattern:** Matrix exponentiation, Counting DP

**How to recognize it:** The width is tiny and fixed, and the height is large. Whether a new row is legal depends only on the row above it. So a row is a state.

**Brute force:** Try all 3^(3n) paintings. Exponential. A DP over the 12 legal rows costs O(144n), which already passes.

**Key idea:** The 12 rows have only two shapes: **ABA** (first and last colors equal, 6 rows) and **ABC** (all different, 6 rows). Under an ABA row such as `RGR`, the legal rows are `GRG`, `GYG`, `YRY` (3 of shape ABA) and `GRY`, `YRG` (2 of shape ABC). Under an ABC row such as `RGY`, they are `GRG`, `GYG` (2 ABA) and `GYR`, `YRG` (2 ABC). Renaming colors shows that every row of a shape behaves the same. So:

```text
newAba = 3 * aba + 2 * abc
newAbc = 2 * aba + 2 * abc
```

**Dry run:**

| Rows | aba | abc | Total |
|---|---|---|---|
| 1 | 6 | 6 | 12 |
| 2 | 30 | 24 | 54 |
| 3 | 138 | 108 | 246 |
| 4 | 630 | 492 | 1122 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    using Matrix = array<array<long long, 2>, 2>;
    static constexpr long long MOD = 1'000'000'007;

    static Matrix multiply(const Matrix& a, const Matrix& b) {
        Matrix c{};
        for (int i = 0; i < 2; i++)
            for (int m = 0; m < 2; m++)
                for (int j = 0; j < 2; j++) c[i][j] = (c[i][j] + a[i][m] * b[m][j]) % MOD;
        return c;
    }

public:
    int numOfWays(int n) {
        Matrix result = {{{1, 0}, {0, 1}}};
        Matrix base = {{{3, 2}, {2, 2}}};
        for (int steps = n - 1; steps > 0; steps >>= 1) {  // the first row is the start state
            if (steps & 1) result = multiply(result, base);
            base = multiply(base, base);
        }
        long long aba = (result[0][0] + result[0][1]) * 6 % MOD;  // start state is (6, 6)
        long long abc = (result[1][0] + result[1][1]) * 6 % MOD;
        return (int)((aba + abc) % MOD);
    }
};

int main() {
    Solution solution;
    assert(solution.numOfWays(1) == 12);
    assert(solution.numOfWays(4) == 1122);
    assert(solution.numOfWays(5000) == 30228214);  // large n, needs the modulo
    assert(solution.numOfWays(2) == 54);
    cout << "All tests passed\n";
}
```

**Complexity:** O(log n) time, because the matrix is always 2 by 2. O(1) space.

**Edge cases:** n = 1, where no multiplication happens.

**Follow-up:** "What if the width is m, up to 5, and n is 10^9?" Generate every legal row. There are `3 * 2^(m-1)` of them, which is 48 for m = 5. Put a 1 in `T[a][b]` when rows a and b differ in every column. Then take `T^(n-1)` and add all cells.

### P5. String Transformation ([LeetCode 2851](https://leetcode.com/problems/string-transformation/), Hard)

**Problem:** Strings s and t have the same length n (`2 <= n <= 5 * 10^5`). One operation cuts off a suffix of s of length `0 < L < n` and puts it in front. Count the ways to turn s into t with exactly k operations (`1 <= k <= 10^15`), modulo 10^9 + 7. Two ways differ if they pick a different L at some step.

**Example:** `s = "abcd"`, `t = "cdab"`, `k = 2` gives `2`: the lengths (1, 1) and (3, 3).

**Pattern:** Matrix exponentiation, KMP

**How to recognize it:** "Exactly k operations" with k up to 10^15. The operation is a **rotation** (letters move from the end to the front), so there are at most n different strings.

**Brute force:** DP over the n rotations for k steps. Even with a clever sum it is O(n * k), which is hopeless.

**Key idea:**

1. Describe the current string by its total rotation p, from 0 to n - 1. One operation adds L = 1 to n - 1, modulo n. So from p you can reach **every other** rotation, each in exactly one way, and never p itself.
2. So all rotations except 0 are alike. Let `x` be the number of ways to be at rotation 0, and `y` the number of ways to be at **one given** other rotation. Then `x' = (n-1) * y` and `y' = x + (n-2) * y`. The matrix is 2 by 2, not n by n.
3. Which rotations equal t? Search for t inside `s + s` without its last letter, with [KMP](../10-string-algorithms/02-kmp.md). A match at index i is the rotation p = (n - i) mod n. So index 0 is rotation 0, and every other match is another rotation.

**Dry run:** `s = "abcd"`, `t = "cdab"`. The text is `"abcdabc"`, and t appears only at index 2. So rotation 0 is not a target, and one other rotation is.

| k | x (rotation 0) | y (each other one) | x + 3y = 3^k |
|---|---|---|---|
| 0 | 1 | 0 | 1 |
| 1 | 0 | 1 | 3 |
| 2 | 3 | 2 | 9 |

The answer is `1 * y = 2`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    using Matrix = array<array<long long, 2>, 2>;
    static constexpr long long MOD = 1'000'000'007;

    static Matrix multiply(const Matrix& a, const Matrix& b) {
        Matrix c{};
        for (int i = 0; i < 2; i++)
            for (int m = 0; m < 2; m++)
                for (int j = 0; j < 2; j++) c[i][j] = (c[i][j] + a[i][m] * b[m][j]) % MOD;
        return c;
    }

public:
    int numberOfWays(string s, string t, long long k) {
        int n = (int)s.size();
        vector<int> fail(n, 0);  // KMP failure table of t
        for (int i = 1, len = 0; i < n; i++) {
            while (len > 0 && t[i] != t[len]) len = fail[len - 1];
            if (t[i] == t[len]) len++;
            fail[i] = len;
        }

        Matrix result = {{{1, 0}, {0, 1}}};
        Matrix base = {{{0, n - 1}, {1, n - 2}}};
        for (; k > 0; k >>= 1) {
            if (k & 1) result = multiply(result, base);
            base = multiply(base, base);
        }
        long long x = result[0][0], y = result[1][0];  // the start state is (1, 0)

        long long answer = 0;
        for (int i = 0, len = 0; i < 2 * n - 1; i++) {  // 2n - 1: index n would repeat rotation 0
            char c = s[i % n];
            while (len > 0 && c != t[len]) len = fail[len - 1];
            if (c == t[len]) len++;
            if (len == n) {
                int start = i - n + 1;
                answer = (answer + (start == 0 ? x : y)) % MOD;
                len = fail[len - 1];
            }
        }
        return (int)answer;
    }
};

int main() {
    Solution solution;
    assert(solution.numberOfWays("abcd", "cdab", 2) == 2);
    assert(solution.numberOfWays("ababab", "ababab", 1) == 2);  // several rotations match
    assert(solution.numberOfWays("ab", "ab", 1) == 0);          // the string must change
    assert(solution.numberOfWays("abc", "abd", 5) == 0);        // t is not a rotation
    assert(solution.numberOfWays("aaaa", "aaaa", 3) == 27);     // every sequence works: 3^3
    assert(solution.numberOfWays("ab", "ba", 1'000'000'000'000'001LL) == 1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + log k) time: KMP is linear, and each of the log k rounds is a 2 by 2 multiplication. O(n) space for the failure table.

**Edge cases:** s equal to t; a periodic string such as `"ababab"`, where many rotations match; t that is not a rotation of s.

**Follow-up:** "Can you drop the matrix?" Yes. `x + (n-1) * y = (n-1)^k` and `x - y = (-1)^k`. So `y = ((n-1)^k - (-1)^k) / n`, and `x = y + (-1)^k`. The division needs a [modular inverse](03-modular-arithmetic.md) of n.

## Common pitfalls

1. **Overflow.** Two values below 10^9 + 7 multiply to about 10^18. Use `long long`, and reduce after **every** addition. Adding ten such products before reducing already overflows.
2. **Wrong exponent.** A number of length n needs n - 1 jumps. A start state that already holds F(1) changes the count too. Check the two smallest inputs by hand.
3. **Starting the result at zero.** The result must start as the identity matrix. A zero matrix stays zero forever.
4. **Wrong multiplication order.** For a vector v, `M * v` and `v * M` can differ if M is not symmetric. Decide whether a cell means `[new][old]` or `[from][to]`.
5. **Negative values.** In C++, `-3 % 5` is `-3`. After a subtraction, add MOD before you take `% MOD`.
6. **Storing a huge n in an `int`.** If k can be 10^15, the parameter and the loop variable must be `long long`.
7. **Calling walks "paths".** `A^k` allows repeated nodes and edges. It cannot count paths that never repeat a node.
8. **A state that forgets something, or merges too much.** Group totals stay correct if all states in a group have the same number of moves into each group. To read one state of a group, its states must also have equal counts. Compare with a slow DP for small n.

## Practice list

- [ ] [Fibonacci Number](https://leetcode.com/problems/fibonacci-number/) (LeetCode 509, Easy): solve it again with a 2 by 2 matrix.
- [ ] [Climbing Stairs](https://leetcode.com/problems/climbing-stairs/) (LeetCode 70, Easy): the Fibonacci matrix with a different start.
- [ ] [N-th Tribonacci Number](https://leetcode.com/problems/n-th-tribonacci-number/) (LeetCode 1137, Easy): a 3 by 3 matrix.
- [ ] [Domino and Tromino Tiling](https://leetcode.com/problems/domino-and-tromino-tiling/) (LeetCode 790, Medium): first find `f(n) = 2 * f(n-1) + f(n-3)`.
- [ ] [Out of Boundary Paths](https://leetcode.com/problems/out-of-boundary-paths/) (LeetCode 576, Medium): walk counting where "outside" ends the walk. The limits are small, so use DP.
- [ ] [Total Characters in String After Transformations I](https://leetcode.com/problems/total-characters-in-string-after-transformations-i/) (LeetCode 3335, Medium): keep 26 letter counts. A loop is enough here.
- [ ] [Count Vowels Permutation](https://leetcode.com/problems/count-vowels-permutation/) (LeetCode 1220, Hard): five states, one for the last vowel.
- [ ] [Student Attendance Record II](https://leetcode.com/problems/student-attendance-record-ii/) (LeetCode 552, Hard): the state is (absences so far, late days at the end).
- [ ] [Painting a Grid With Three Different Colors](https://leetcode.com/problems/painting-a-grid-with-three-different-colors/) (LeetCode 1931, Hard): each legal line of m cells is a state.
- [ ] [Total Characters in String After Transformations II](https://leetcode.com/problems/total-characters-in-string-after-transformations-ii/) (LeetCode 3337, Hard): the same counts as in I, now as a 26 by 26 matrix.
- [ ] [Number of ZigZag Arrays II](https://leetcode.com/problems/number-of-zigzag-arrays-ii/) (LeetCode 3700, Hard): the state is the last value and the direction. Mirror symmetry halves it.

## Interview questions

<details>
<summary><strong>Q1. Matrix multiplication is not commutative. Why does fast power still work?</strong></summary>

Fast power only needs to change the grouping, and matrix multiplication is associative. All the factors are the same matrix, so every factor is a power of M, and powers of one matrix commute with each other. Where the order does matter is between different matrices, or between a matrix and a vector.

</details>

<details>
<summary><strong>Q2. When is a matrix power better than a DP loop?</strong></summary>

A loop costs about n times the number of transitions. The matrix power costs about k^3 times log n. So the matrix wins when n is huge and the state size k is small. For a small n or a large k, I use the loop.

</details>

<details>
<summary><strong>Q3. How do you handle f(n) = f(n-1) + f(n-2) + n?</strong></summary>

The extra `n` is not an old term, so I add `n` and the constant 1 to the state: `(f(n+1), f(n), n, 1)`. The new first value is `f(n+1) + f(n) + n + 2`, so its row is `1 1 1 2`. The other rows are `1 0 0 0`, `0 0 1 1` and `0 0 0 1`.

</details>

<details>
<summary><strong>Q4. Why not use the closed formula with the square root of 5 for Fibonacci?</strong></summary>

In floating point it keeps only a limited number of digits, so large terms come out wrong. It also cannot give the exact remainder modulo 10^9 + 7 that way. The matrix power and fast doubling use only exact integer arithmetic.

</details>

<details>
<summary><strong>Q5. Can a linear recurrence of order k be solved faster than O(k^3 log n)?</strong></summary>

Yes. Kitamasa's method works with polynomials instead of matrices and costs O(k^2 log n) in its simple form. It is rare in interviews. I would name it, and write the matrix version.

</details>
