# GCD Counting and Mobius Inversion

> **Level:** Expert · **Priority:** T3 · **Time:** 180 min · **Read first:** [Number basics](01-number-basics.md), [Primes and the sieve](02-primes-and-sieve.md) · **Next:** [Advanced number theory](12-advanced-number-theory.md)

This chapter teaches how to count things by their greatest common divisor without checking every pair. The same few loops solve a whole family of Hard problems about divisors, multiples and coprime numbers.

## Quick revision

- The **GCD** (greatest common divisor) of some numbers is the largest number that divides all of them. Two numbers are **coprime** when their GCD is 1.
- To visit the multiples of every `d` up to `V`: `for d in 1..V`, `for m = d, 2d, 3d, ... <= V`. The total is about `V ln V` steps, so O(V log V).
- Count by value first: `cnt[v]` is how many times `v` appears. Then `c(d)`, the number of elements divisible by `d`, is the sum of `cnt` over the multiples of `d`.
- "d divides the GCD" is easy to count: `f(d) = c(d) * (c(d) - 1) / 2` pairs.
- "GCD is exactly d" comes from subtraction: `exact(d) = f(d) - exact(2d) - exact(3d) - ...`, with `d` going **downwards**.
- `x` is the GCD of some non-empty subset exactly when the GCD of **all** present multiples of `x` equals `x`.
- `floor(n / i)` takes at most about `2 * sqrt(n)` different values.
- The block that starts at `l` ends at `r = n / (n / l)` (integer division). Jump from block to block in O(sqrt n).
- A **multiplicative** function has `f(a * b) = f(a) * f(b)` whenever `a` and `b` are coprime.
- **Mobius function:** `mu(1) = 1`. `mu(n) = 0` if a prime square divides `n`. Otherwise `mu(n)` is `+1` for an even number of primes and `-1` for an odd number.
- The key fact: the sum of `mu(d)` over all divisors `d` of `n` is 1 if `n = 1`, and 0 otherwise.
- Coprime pairs = sum over `d` of `mu(d) * f(d)`.
- Use `long long` for pair counts: 100,000 equal values already give about 5 billion pairs.

## How to recognize it

Ask these four questions. If the first three answers are yes, walk the multiples. If the fourth is also yes, add Mobius inversion. A sum with `n / i` and a huge `n` is a separate signal for floor blocks.

1. Is the question about **GCD, divisors, multiples or coprime numbers** over many pairs, subsets or values?
2. Are the **values small** (about 10^6 or less), so that you can make an array indexed by value?
3. Can you settle one `d` by looking only at its multiples (and results for larger `d`)?
4. Do you need only the **coprime** count, or answers for **many queries** over ranges `1..n` and `1..m`?

| Words or shape in the problem | What they tell you |
|---|---|
| "number of pairs with gcd equal to k" | Count pairs divisible by each multiple of k, then subtract |
| "for every g from 1 to max, how many pairs have gcd g" | Exact-GCD table, computed from large `d` to small `d` |
| "how many **different** GCDs over all subsequences" | Try every candidate value and walk its multiples |
| "coprime pairs", "gcd equal to 1" | Mobius inversion, or `exact(1)` from the subtraction table |
| `nums[i] <= 2 * 10^5` with `n <= 10^5` | The values can index an array. A loop over all multiples fits |
| "sum of floor(n / i)", "total number of divisors of 1..n", `n <= 10^12` | Floor blocks in O(sqrt n) |
| "pairs (a, b) with a <= n and b <= m and gcd(a, b) = k", many queries | Mobius prefix sums plus floor blocks |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| The GCD of two numbers, or of one whole array | Euclid's algorithm, see [Number basics](01-number-basics.md) | There is nothing to count. |
| "GCD of a **subarray**" (no gaps) | Keep the distinct GCDs of subarrays that end at each index, or use a [sparse table](../12-advanced-data-structures/04-sparse-table-and-rmq.md) | Order matters. A count by value loses the positions. |
| Values up to 10^9 and only a few hundred of them | Check pairs directly, or factorize each value | You cannot make an array of size 10^9. |
| "connected if two numbers share a factor" | [Union-Find](../08-graphs/07-union-find.md) over factors or multiples | The question is about groups, not about how many pairs. |
| "divisible by at least one of a, b, c" with a huge n | Inclusion-exclusion, see [Combinatorics](04-combinatorics.md) | Only a few divisors matter. Add and subtract their subsets. |
| Choose elements with pairwise coprime values, values at most about 30 | [Bitmask DP](../09-dynamic-programming/12-bitmask-dp.md) over the primes | You build a set under a rule. A pair count is not enough. |

## 1. The idea in plain English

Think of a school that asks: "How many pairs of students share the club level **exactly** Silver?" Each student has a badge. It is hard to ask this directly. It is easy to ask "how many have Silver **or better**", and then remove the pairs that share something better.

Numbers work the same way. "Better" means "a larger multiple".

```text
nums = [2, 4, 6, 8]      question: how many pairs have gcd exactly 2?
```

Step 1. All four numbers are divisible by 2. So there are `4 * 3 / 2 = 6` pairs whose GCD is a **multiple** of 2.

Step 2. Some of those pairs have a larger GCD: 4, 6 or 8.

- Divisible by 4: `4, 8`. That is 1 pair, and its GCD is 4.
- Divisible by 6: only `6`. No pair.
- Divisible by 8: only `8`. No pair.

Step 3. `6 - 1 = 5` pairs have GCD exactly 2.

You never computed a GCD. You only counted multiples.

## 2. Walking the multiples

Let `V` be the largest value. For each `d`, visit `d, 2d, 3d, ...` up to `V`.

```text
V = 8
d = 1:  1 2 3 4 5 6 7 8     8 steps
d = 2:  2 4 6 8             4 steps
d = 3:  3 6                 2 steps
d = 4:  4 8                 2 steps
d = 5 to 8: only d itself   4 steps
                           20 steps in total
```

**Why it is O(V log V).** The value `d` has `floor(V / d)` multiples. The total is at most `V * (1 + 1/2 + 1/3 + ... + 1/V)`. The sum in brackets is the **harmonic sum**. It is at most `1 + ln V`. For `V = 10^6` that is less than 15, so there are fewer than 15 million steps. This loop shape is called **harmonic enumeration**.

The loop can **collect** from multiples (`total[d] += value[m]`) or **push** to them (`result[m] += value[d]`).

## 3. Exact GCD by subtracting multiples

Define two numbers for each `d`:

- `f(d)`: pairs where `d` divides **both** values. This is easy: `c(d) * (c(d) - 1) / 2`, where `c(d)` counts the elements divisible by `d`.
- `exact(d)`: pairs whose GCD is **exactly** `d`. This is what you want.

`d` divides both values exactly when `d` divides their GCD. So the GCD is `d`, or `2d`, or `3d`, and so on. Each pair has exactly one GCD, so nothing is counted twice:

```text
f(d)     = exact(d) + exact(2d) + exact(3d) + ...
exact(d) = f(d)     - exact(2d) - exact(3d) - ...
```

**Compute `d` from large to small.** Then `exact(2d)`, `exact(3d)` and the rest are already known. The largest `d` has no multiples to subtract, so `exact(d) = f(d)` there. P1 traces the whole table.

The same trick works for other things. Only the formula for `f(d)` changes:

| You count | `f(d)`, where `c = c(d)` |
|---|---|
| Pairs of elements | `c * (c - 1) / 2` |
| Triples of elements | `c * (c - 1) * (c - 2) / 6` |
| Non-empty subsets | `2^c - 1`, usually modulo a prime |

## 4. Floor blocks

Here `n / i` means integer division, which rounds down for positive numbers. This is `floor(n / i)`.

Look at `floor(10 / i)`:

```text
i          1   2   3   4   5   6   7   8   9  10
10 / i    10   5   3   2   2   1   1   1   1   1
blocks   [1] [2] [3] [ 4-5 ] [        6 - 10      ]
```

Equal quotients sit next to each other. A **block** is a run of indexes `i` with the same quotient. You can handle a whole block with one multiplication.

**How many blocks?** At most about `2 * sqrt(n)`. For `i <= sqrt(n)` there are at most `sqrt(n)` different indexes. For `i > sqrt(n)` the quotient is below `sqrt(n)`, so there are at most `sqrt(n)` different quotients.

**Where does a block end?** Let the block start at `l`, and let `q = n / l`. The end is `r = n / q`. The reason:

- For a whole number `i`, `floor(n / i) >= q` holds exactly when `q * i <= n`, which means exactly when `i <= floor(n / q)`.
- So `r = floor(n / q)` is the last index whose quotient is at least `q`.
- Every `i >= l` has a quotient of at most `q`, because the quotient never rises.
- So all indexes from `l` to `r` have quotient exactly `q`, and `r + 1` has a smaller one.

P2 shows this loop as a complete program.

```cpp snippet
for (long long l = 1, r; l <= n; l = r + 1) {
    long long q = n / l;  // the shared quotient, at least 1 because l <= n
    r = n / q;            // last index with this quotient
    total += q * (r - l + 1);
}
```

With **two** limits, such as `floor(n / i) * floor(m / i)`, a block must keep both quotients fixed. It ends at the nearer end: `r = min(n / (n / l), m / (m / l))`, for `l <= min(n, m)`.

## 5. Multiplicative functions

A function `f` on positive integers is **multiplicative** when `f(1) = 1` and `f(a * b) = f(a) * f(b)` for all **coprime** `a` and `b`.

Count divisors, for example. `12` has the divisors 1, 2, 3, 4, 6 and 12, so there are 6. Also `12 = 4 * 3`, and 4 and 3 are coprime: `3 divisors * 2 divisors = 6`. The rule needs coprime parts: 4 has 3 divisors, but `2 * 2` would give 4.

So a multiplicative function is fully known from its values on **prime powers** `p^k` (with `k >= 1`):

| Function | Meaning | Value at `p^k` |
|---|---|---|
| `d(n)` | Number of divisors | `k + 1` |
| `sigma(n)` | Sum of divisors | `1 + p + ... + p^k` |
| `phi(n)` (Euler's totient) | How many of `1..n` are coprime to `n` | `p^k - p^(k-1)` |
| `mu(n)` (Mobius) | Used for inversion | `-1` if `k = 1`, `0` if `k >= 2` |

| `n` | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `d(n)` | 1 | 2 | 2 | 3 | 2 | 4 | 2 | 4 | 3 | 4 | 2 | 6 |
| `phi(n)` | 1 | 1 | 2 | 2 | 4 | 2 | 6 | 4 | 6 | 4 | 10 | 4 |
| `mu(n)` | 1 | -1 | -1 | 0 | -1 | 1 | -1 | 0 | 0 | 1 | -1 | 0 |

A **linear sieve** fills such tables in O(V). It builds every composite number exactly once, as `i * p`, where `p` is its smallest prime.

- If `p` does not divide `i`, the two are coprime, so you multiply: `f(i * p) = f(i) * f(p)`.
- If `p` divides `i`, they are not coprime. For `mu` the result is 0, because `p * p` divides `i * p`. For `phi` the result is `phi(i) * p`, because the set of primes does not change.

To fill the tables, add these rules to the linear sieve of [Primes and the sieve](02-primes-and-sieve.md).

## 6. Mobius inversion

**The key fact.** Add `mu(d)` over all divisors `d` of `n`. The sum is **1 if n = 1, and 0 otherwise**.

```text
n = 6:   mu(1) + mu(2) + mu(3) + mu(6)                      = 1 - 1 - 1 + 1         = 0
n = 12:  mu(1) + mu(2) + mu(3) + mu(4) + mu(6) + mu(12)     = 1 - 1 - 1 + 0 + 1 + 0 = 0
```

**Why.** Only divisors without a repeated prime have `mu` different from 0. Let `n > 1` have `k` different primes. Such a divisor is a choice of `j` of them, and its `mu` is `(-1)^j`. The sum of `C(k, j) * (-1)^j` over all `j` is `(1 - 1)^k`, which is 0. (`C(k, j)` is the number of ways to choose `j` items from `k`.)

**It works as a yes-or-no test.** Use `n = gcd(a, b)`. Then "the sum of `mu(d)` over all `d` that divide both `a` and `b`" is 1 for a coprime pair and 0 for any other pair. Add this over all pairs, and group by `d` instead of by pair:

```text
coprime pairs = sum over d of  mu(d) * f(d)       f(d) = pairs where d divides both
```

This is inclusion-exclusion over the primes. Start with all pairs (`d = 1`). Remove the pairs that share 2, then those that share 3, then 5. A pair that shares both 2 and 3 was removed twice, so `d = 6` adds it back. `d = 4` has `mu = 0`, because `d = 2` already handled those pairs.

**The two forms of the inversion.** Here `F` is the easy total and `g` is the exact value you want.

| You can compute | Then you get |
|---|---|
| `F(n)` = sum of `g(d)` over the **divisors** `d` of `n` | `g(n)` = sum of `mu(d) * F(n / d)` over the divisors `d` of `n` |
| `F(d)` = sum of `g(m)` over the **multiples** `m` of `d` up to `V` | `g(d)` = sum of `mu(j) * F(j * d)` for `j * d <= V` |

Divisor form, example: the values `phi(d)` over the divisors of `n` add up to `n`. So `phi(12) = 12 - 6 - 4 + 0 + 2 + 0 = 4`.

Proof of the multiples form, which is the one for GCD counting: replace each `F(j * d)` by the sum of `g(i * j * d)` over `i`. Group the terms by `t = i * j`. The term `g(t * d)` is multiplied by the total of `mu(j)` over the divisors `j` of `t`. By the key fact, that total is 0 unless `t = 1`. Only `g(d)` remains.

**A short way to compute mu.** By the key fact, for `m > 1`, `mu(m)` is minus the sum of `mu` over the smaller divisors of `m`. So set `mu(1) = 1`. Then, for each `i` in increasing order, subtract `mu(i)` from every larger multiple of `i`. It costs O(V log V) and needs no primes.

**Subtraction or Mobius?** The loop of section 3 gives `exact(d)` for every `d` and needs no `mu`. The Mobius sum gives **one** `exact(d)` in about `V / d` steps, once `mu` and `F` are ready. It is also the form that combines with floor blocks.

## 7. Mobius with floor blocks

Count the ordered pairs `(a, b)` with `1 <= a <= n`, `1 <= b <= m` and `gcd(a, b) = k`.

1. Write `a = k * x` and `b = k * y`. Now `x` and `y` must be coprime, with `x <= N = n / k` and `y <= M = m / k`.
2. The number of pairs `(x, y)` where `d` divides both is `(N / d) * (M / d)`.
3. So the answer is the sum of `mu(d) * (N / d) * (M / d)` for `d` from 1 to `min(N, M)`.

Example: `n = 6, m = 4, k = 2` gives `N = 3, M = 2`. The terms are `+3 * 2` for `d = 1` and `-1 * 1` for `d = 2`, so the answer is 5.

Both quotients stay fixed inside a floor block. So you only need the **sum of mu** over the block, which a [prefix sum](../05-core-patterns/06-prefix-sums.md) gives in O(1).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class CoprimeCounter {
    vector<int> prefixMu;  // prefixMu[i] = mu(1) + ... + mu(i)
public:
    // Needs limit >= 1.
    explicit CoprimeCounter(int limit) : prefixMu(limit + 1, 0) {
        vector<int> mu(limit + 1, 0);
        mu[1] = 1;
        for (int i = 1; i <= limit; i++) {
            for (int m = 2 * i; m <= limit; m += i) mu[m] -= mu[i];
            prefixMu[i] = prefixMu[i - 1] + mu[i];  // mu[i] is final here
        }
    }
    // Ordered pairs (a, b), a <= n, b <= m, gcd(a, b) = k. Needs k >= 1 and 0 <= n, m <= limit.
    long long count(int n, int m, int k) const {
        int bigN = n / k, bigM = m / k;
        long long total = 0;
        for (int l = 1, r; l <= min(bigN, bigM); l = r + 1) {
            int qn = bigN / l, qm = bigM / l;
            r = min(bigN / qn, bigM / qm);  // the nearer of the two block ends
            total += (long long)(prefixMu[r] - prefixMu[l - 1]) * qn * qm;
        }
        return total;
    }
};

int main() {
    CoprimeCounter counter(100);
    assert(counter.count(4, 4, 1) == 11);  // 16 pairs minus (2,2) (2,4) (4,2) (4,4) (3,3)
    assert(counter.count(6, 4, 2) == 5);
    assert(counter.count(3, 10, 5) == 0);  // k is larger than n
    assert(counter.count(0, 10, 1) == 0);
    for (int n = 0; n <= 40; n++)
        for (int m = 0; m <= 40; m++)
            for (int k = 1; k <= 5; k++) {
                long long slow = 0;
                for (int a = 1; a <= n; a++)
                    for (int b = 1; b <= m; b++) slow += (gcd(a, b) == k);
                assert(counter.count(n, m, k) == slow);
            }
    cout << "All tests passed\n";
}
```

Building the table costs O(limit log limit), or O(limit) with the linear sieve. Each query then costs O(sqrt(N) + sqrt(M)).

## 8. Solved problems

### P1. Count pairs with GCD equal to k (Classic, Medium)

**Problem:** Given an array of positive integers and `k >= 1`, count the index pairs `i < j` with `gcd(nums[i], nums[j]) = k`. Values are small enough to index an array, for example at most 10^6.

**Example:** `nums = [1, 2, 3, 6, 6]`, `k = 1` gives `5`. With `k = 2` it gives `2`: each 6 pairs with the 2.

**Pattern:** Harmonic enumeration

**How to recognize it:** The question counts pairs by their GCD, and the values can index an array. "Divisible by k" is easy to count, but "exactly k" is not.

**Brute force:** Compute the GCD of every pair. O(n^2 log V) time. For n = 10^5 that is about 5 billion GCD calls.

**Key idea:** Compute `exact(d)` for the multiples of `k` only, from large to small. Write `d = i * k`. Then `i` runs from `V / k` down to 1, and the answer is the value for `i = 1`.

**Dry run:** on `nums = [1, 2, 3, 6, 6]` with `k = 1`, so `d = i`.

| `d` | Divisible by `d` | `c` | `f(d)` | Subtract `exact` of larger multiples | `exact(d)` |
|---|---|---|---|---|---|
| 6 | 6, 6 | 2 | 1 | nothing | 1 |
| 5 | none | 0 | 0 | nothing | 0 |
| 4 | none | 0 | 0 | nothing | 0 |
| 3 | 3, 6, 6 | 3 | 3 | `d=6`: 1 | 2 |
| 2 | 2, 6, 6 | 3 | 3 | `d=4`: 0, `d=6`: 1 | 2 |
| 1 | all | 5 | 10 | `d=2..6`: 2 + 2 + 0 + 0 + 1 | 5 |

The row `d = 2` is also the answer for `k = 2`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long countPairsWithGcd(const vector<int>& nums, int k) {
    int maxValue = 0;
    for (int x : nums) maxValue = max(maxValue, x);
    int top = maxValue / k;  // only k, 2k, ..., top * k matter
    if (top == 0) return 0;
    vector<int> cnt(maxValue + 1, 0);
    for (int x : nums) cnt[x]++;
    vector<long long> exact(top + 1, 0);  // exact[i] = pairs with gcd exactly i * k
    for (int i = top; i >= 1; i--) {
        long long divisible = 0, larger = 0;
        for (int j = i; j <= top; j += i) {
            divisible += cnt[j * k];
            if (j > i) larger += exact[j];  // already final, because j > i
        }
        exact[i] = divisible * (divisible - 1) / 2 - larger;
    }
    return exact[1];
}

int main() {
    assert(countPairsWithGcd({1, 2, 3, 6, 6}, 1) == 5);
    assert(countPairsWithGcd({1, 2, 3, 6, 6}, 2) == 2);
    assert(countPairsWithGcd({1, 2, 3}, 7) == 0);  // k is above every value
    assert(countPairsWithGcd({}, 1) == 0);
    assert(countPairsWithGcd({4, 4, 4}, 2) == 0);  // all divisible by 2, but the gcd is 4
    assert(countPairsWithGcd({4, 4, 4}, 4) == 3);
    assert(countPairsWithGcd(vector<int>(100000, 7), 7) == 4999950000LL);  // too big for int
    mt19937 rng(1);
    for (int test = 0; test < 300; test++) {
        vector<int> nums(rng() % 12);
        for (int& x : nums) x = 1 + rng() % 40;
        int k = 1 + rng() % 6;
        long long slow = 0;
        for (int i = 0; i < (int)nums.size(); i++)
            for (int j = i + 1; j < (int)nums.size(); j++) slow += (gcd(nums[i], nums[j]) == k);
        assert(countPairsWithGcd(nums, k) == slow);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + V + W log W) time, where `W = V / k`: reading the array, building the count table, then the harmonic loop. O(V) space for the two tables.

**Follow-up:** "Answer for every k at once." Run the same loop with `k = 1` and return the whole `exact` table.

### P2. Sum of floor(n / i) with floor blocks (Classic, Medium)

**Problem:** Given `0 <= n <= 10^12`, return the sum of `floor(n / i)` for `i` from 1 to `n`.

**Example:** `n = 10` gives `27`, from `10 + 5 + 3 + 2 + 2 + 1 + 1 + 1 + 1 + 1`.

**Pattern:** Number theory

**How to recognize it:** A sum with `n / i` inside, and `n` far too large for one step per `i`. The same sum is the total number of divisors of all numbers from 1 to `n`, because `i` divides `floor(n / i)` of them.

**Brute force:** One division per `i`. O(n) time, which is 10^12 steps at the limit.

**Key idea:** The quotient stays the same on a whole block. Add `q * (block length)` and jump past the block.

**Dry run:** `n = 10`.

| `l` | `q = 10 / l` | `r = 10 / q` | Adds `q * (r - l + 1)` | Total |
|---|---|---|---|---|
| 1 | 10 | 1 | 10 | 10 |
| 2 | 5 | 2 | 5 | 15 |
| 3 | 3 | 3 | 3 | 18 |
| 4 | 2 | 5 | 4 | 22 |
| 6 | 1 | 10 | 5 | 27 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long sumFloor(long long n) {
    long long total = 0;
    for (long long l = 1, r; l <= n; l = r + 1) {
        long long q = n / l;  // the shared quotient
        r = n / q;            // last index with this quotient
        total += q * (r - l + 1);
    }
    return total;
}

int main() {
    assert(sumFloor(10) == 27);
    assert(sumFloor(0) == 0);
    assert(sumFloor(1) == 1);
    assert(sumFloor(6) == 14);     // 6 + 3 + 2 + 1 + 1 + 1
    assert(sumFloor(100) == 482);  // 2 * (sum for i = 1..10, which is 291) - 10 * 10
    for (long long n = 1; n <= 1000; n++) {
        long long slow = 0;
        for (long long i = 1; i <= n; i++) slow += n / i;
        assert(sumFloor(n) == slow);
    }
    long long big = 1000000000000LL, s = 1000000, half = 0;
    for (long long i = 1; i <= s; i++) half += big / i;  // s = sqrt(big)
    assert(sumFloor(big) == 2 * half - s * s);           // count pairs a * b <= big another way
    cout << "All tests passed\n";
}
```

**Complexity:** O(sqrt n) time, because there are at most about `2 * sqrt(n)` blocks. O(1) space.

**Follow-up:** "Sum the divisors of all numbers from 1 to n." That is the sum of `i * floor(n / i)`. A block adds `q * (l + r) * (r - l + 1) / 2`. For large `n` this passes the range of `long long`, so problems usually ask for it modulo a number.

### P3. Number of Different Subsequences GCDs ([LeetCode 1819](https://leetcode.com/problems/number-of-different-subsequences-gcds/), Hard)

**Problem:** Given up to 10^5 positive integers, each at most 2 * 10^5, count how many different values appear as the GCD of some non-empty subsequence (any selection of elements).

**Example:** `nums = [6, 10, 3]` gives `5`. The GCDs are 6, 10, 3, `gcd(6, 10) = 2` and `gcd(3, 10) = 1`.

**Pattern:** Harmonic enumeration

**How to recognize it:** There are `2^n` subsequences, so you cannot list them. But the **answers** are limited: every GCD is at most 2 * 10^5. Turn the question around and test each possible answer.

**Brute force:** Compute the GCD of every subsequence. O(2^n * (n + log V)) time, impossible for n = 10^5.

**Key idea:** `x` is a subsequence GCD exactly when the GCD of **all** multiples of `x` in `nums` is `x`.

- If that GCD is `x`, those multiples are a subsequence with GCD `x`.
- If some subsequence has GCD `x`, all its elements are multiples of `x`. Adding the other multiples gives a GCD that divides `x`. It is also a multiple of `x`. So it equals `x`.

**Dry run:** `nums = [6, 10, 3]`, so `V = 10`.

| `x` | Present multiples | Running GCD | Count it? |
|---|---|---|---|
| 1 | 3, 6, 10 | 3, 3, 1 | yes |
| 2 | 6, 10 | 6, 2 | yes |
| 3 | 3, 6 | 3, stop early | yes |
| 5 | 10 | 10 | no |
| 6 | 6 | 6 | yes |
| 10 | 10 | 10 | yes |
| 4, 7, 8, 9 | none | 0 | no |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int countDifferentSubsequenceGCDs(vector<int>& nums) {
        int maxValue = *max_element(nums.begin(), nums.end());
        vector<bool> present(maxValue + 1, false);
        for (int x : nums) present[x] = true;
        int answer = 0;
        for (int x = 1; x <= maxValue; x++) {
            int g = 0;  // gcd(0, m) = m
            for (int m = x; m <= maxValue; m += x) {
                if (!present[m]) continue;
                g = gcd(g, m);
                if (g == x) {  // it cannot drop below x
                    answer++;
                    break;
                }
            }
        }
        return answer;
    }
};

int main() {
    Solution solution;
    vector<int> a = {6, 10, 3}, b = {5, 15, 40, 5, 6}, c = {7}, d = {6, 10};
    assert(solution.countDifferentSubsequenceGCDs(a) == 5);
    assert(solution.countDifferentSubsequenceGCDs(b) == 7);  // 1, 2, 3, 5, 6, 15, 40
    assert(solution.countDifferentSubsequenceGCDs(c) == 1);
    assert(solution.countDifferentSubsequenceGCDs(d) == 3);  // 2 is not in the array
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) to mark the values, then at most O(V log V) loop steps, each with one GCD of O(log V). So O(n + V log^2 V) time is a safe upper bound. O(V) space.

### P4. Count coprime pairs with Mobius inversion (Classic, Advanced)

**Problem:** Given an array of positive integers, each small enough to index an array, count the index pairs `i < j` whose GCD is 1.

**Example:** `nums = [1, 2, 3, 6, 6]` gives `5`: the 1 pairs with the four others, and (2, 3) is the fifth pair.

**Pattern:** Mobius inversion

**How to recognize it:** "Coprime pairs" over many values. A pair is coprime when **no** prime divides both, which is an inclusion-exclusion question over primes.

**Brute force:** Test every pair with `gcd`. O(n^2 log V) time.

**Key idea:** The answer is the sum of `mu(d) * f(d)`. One loop over multiples can count `c(d)` and finish the `mu` table together.

**Dry run:** `nums = [1, 2, 3, 6, 6]`.

| `d` | `mu(d)` | `c(d)` | `f(d)` | `mu(d) * f(d)` | Total |
|---|---|---|---|---|---|
| 1 | 1 | 5 | 10 | 10 | 10 |
| 2 | -1 | 3 | 3 | -3 | 7 |
| 3 | -1 | 3 | 3 | -3 | 4 |
| 4 | 0 | 0 | 0 | 0 | 4 |
| 5 | -1 | 0 | 0 | 0 | 4 |
| 6 | 1 | 2 | 1 | 1 | 5 |

At `d = 6` the pair (6, 6) is added back, because `d = 2` and `d = 3` both removed it.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long countCoprimePairs(const vector<int>& nums) {
    if (nums.empty()) return 0;
    int maxValue = *max_element(nums.begin(), nums.end());
    vector<int> cnt(maxValue + 1, 0), mu(maxValue + 1, 0);
    for (int x : nums) cnt[x]++;
    mu[1] = 1;
    long long answer = 0;
    for (int d = 1; d <= maxValue; d++) {  // mu[d] is final: all smaller divisors are done
        long long divisible = 0;
        for (int m = d; m <= maxValue; m += d) {
            divisible += cnt[m];
            if (m > d) mu[m] -= mu[d];
        }
        answer += mu[d] * (divisible * (divisible - 1) / 2);
    }
    return answer;
}

int main() {
    assert(countCoprimePairs({1, 2, 3, 6, 6}) == 5);
    assert(countCoprimePairs({}) == 0);
    assert(countCoprimePairs({1, 1, 1}) == 3);    // 1 is coprime to itself
    assert(countCoprimePairs({2, 2, 2}) == 0);
    assert(countCoprimePairs({6, 10, 15}) == 0);  // gcd of all three is 1, but no pair is coprime
    mt19937 rng(2);
    for (int test = 0; test < 300; test++) {
        vector<int> nums(rng() % 12);
        for (int& x : nums) x = 1 + rng() % 60;
        long long slow = 0;
        for (int i = 0; i < (int)nums.size(); i++)
            for (int j = i + 1; j < (int)nums.size(); j++) slow += (gcd(nums[i], nums[j]) == 1);
        assert(countCoprimePairs(nums) == slow);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + V log V) time: reading the array, then the harmonic loop. O(V) space.

**Follow-up:** "Count triples whose GCD is 1." Keep `mu` and replace `f(d)` with `c * (c - 1) * (c - 2) / 6`. For non-empty subsets use `2^c - 1`, modulo a prime, and make a negative remainder positive.

## Common pitfalls

1. **Computing `exact(d)` from small to large.** `exact(2d)` is not ready when `d` needs it. Loop `d` downwards.
2. **Subtracting `f(2d), f(3d), ...` instead of `exact(2d), exact(3d), ...`.** For `nums = [4, 4]`, `f(1) = f(2) = f(4) = 1`, so `f(1) - f(2) - f(4) = -1`. A pair with GCD 4 is removed twice.
3. **`int` for pair counts.** The product `c * (c - 1)` passes the `int` range when `c` is above about 46,000. Make `c` a `long long`.
4. **Running the two-limit block loop past `min(n, m)`.** One quotient becomes 0, and `n / (n / l)` divides by zero.
5. **Giving `mu` a sign when a square divides `n`.** `mu(4) = 0` and `mu(12) = 0`. The sign rule is only for numbers with no repeated prime.
6. **Mixing "GCD of all is 1" with "pairwise coprime".** In `[6, 10, 15]` the three numbers have GCD 1, but every pair shares a prime. The triple formula in P4 counts the first meaning.

## Practice list

- [ ] [Number of Subarrays With GCD Equal to K](https://leetcode.com/problems/number-of-subarrays-with-gcd-equal-to-k/) (LeetCode 2447, Medium): contiguous, so extend each start and keep a running GCD.
- [ ] [Graph Connectivity With Threshold](https://leetcode.com/problems/graph-connectivity-with-threshold/) (LeetCode 1627, Hard): union every `d` above the threshold with its multiples.
- [ ] [Count Array Pairs Divisible by K](https://leetcode.com/problems/count-array-pairs-divisible-by-k/) (LeetCode 2183, Hard): only `gcd(x, k)` matters for each element.
- [ ] [Maximum Element-Sum of a Complete Subset of Indices](https://leetcode.com/problems/maximum-element-sum-of-a-complete-subset-of-indices/) (LeetCode 2862, Hard): for each square-free `k`, add indices `k, 4k, 9k, ...`.
- [ ] [The Number of Good Subsets](https://leetcode.com/problems/the-number-of-good-subsets/) (LeetCode 1994, Hard): only values with `mu != 0`; bitmask of primes, count 1s separately.
- [ ] [Sorted GCD Pair Queries](https://leetcode.com/problems/sorted-gcd-pair-queries/) (LeetCode 3312, Hard): the `exact` table, prefix sums, then binary search.
- [ ] [Find the Number of Subsequences With Equal GCD](https://leetcode.com/problems/find-the-number-of-subsequences-with-equal-gcd/) (LeetCode 3336, Hard): DP over the two current GCDs.

## Interview questions

<details>
<summary><strong>Q1. A loop over d with a loop over its multiples is nested. Why is it not O(V^2)?</strong></summary>

The inner loop jumps by `d`, so it runs about `V / d` times. The harmonic sum `1 + 1/2 + ... + 1/V` is at most `1 + ln V`, so the total is O(V log V).

</details>

<details>
<summary><strong>Q2. How do you count pairs whose GCD is exactly d?</strong></summary>

First I count the elements divisible by `d`, which gives the pairs whose GCD is a multiple of `d`. Then I subtract the exact counts for `2d`, `3d` and so on. I process `d` from large to small, so those counts are ready.

</details>

<details>
<summary><strong>Q3. What is the Mobius function, and why does it count coprime pairs?</strong></summary>

`mu(n)` is 0 if a prime square divides `n`, and otherwise `+1` for an even number of primes and `-1` for an odd number. Its sum over the divisors of `n` is 1 only when `n = 1`. Applied to the GCD of a pair, that sum is a test for "coprime". Swapping the two sums gives `mu(d)` times the number of pairs divisible by `d`.

</details>

<details>
<summary><strong>Q4. Why does floor(n / i) have only O(sqrt n) different values?</strong></summary>

There are only `sqrt(n)` indexes up to `sqrt(n)`. Above that, the quotients are below `sqrt(n)`. A block that starts at `l` ends at `n / (n / l)`.

</details>
