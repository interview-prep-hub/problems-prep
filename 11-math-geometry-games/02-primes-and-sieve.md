# Primes and the Sieve

> **Level:** Intermediate · **Priority:** T1 · **Time:** 180 min · **Read first:** [Number basics](01-number-basics.md), [Big-O from zero](../00-start-here/03-big-o-from-zero.md) · **Next:** [Modular arithmetic](03-modular-arithmetic.md)

This chapter teaches how to test for primes, how to break a number into prime factors, and how to prepare this information for millions of numbers at once. Many problems about "common factors" become short once you think in primes.

## Quick revision

- A **prime** is an integer greater than 1 whose only positive divisors are 1 and itself. 0 and 1 are not prime. 2 is the only even prime.
- Divisors come in pairs `d` and `n / d`. The smaller one is at most the square root of n. So you test one number in O(sqrt(n)).
- **Trial division** also factorizes one number in O(sqrt(n)). If something greater than 1 is left at the end, it is a prime.
- **Sieve of Eratosthenes** finds all primes up to n: for each prime `p`, cross out its multiples from `p * p`. Only primes with `p * p <= n` have work to do. O(n log log n) time.
- **Smallest prime factor (SPF) sieve:** store the smallest prime of every number. Then factorize any `x` in O(log x).
- **Linear sieve:** writes every composite exactly once, so it is O(n).
- **Harmonic loop:** for every `d`, visit all multiples of `d`. The total is n/1 + n/2 + ... + n/n, which is O(n log n).
- **Number of divisors:** if n = p^a * q^b * ..., the count is (a + 1) * (b + 1) * ...
- **Euler's totient** `phi(n)` counts the numbers from 1 to n that share no factor greater than 1 with n. For each distinct prime `p` of n, do `result -= result / p`, starting from `result = n`.
- **Segmented sieve:** for primes in `[low, high]` with a huge `high` and a short range, sieve up to sqrt(high), then cross out inside the range only.
- **Miller-Rabin** tests one huge number quickly. With the first 12 primes as bases, the answer is exact for every 64-bit number.
- The primes of a product are exactly the primes of its factors. Never multiply a whole array to study its factors.
- Two numbers share a factor greater than 1 exactly when they share a prime. So connect numbers to primes, not to each other.
- `p * p` can overflow `int`. Write `p <= n / p`, or use `long long`.

## How to recognize it

Ask these questions. If the first answer is yes, this chapter probably applies. The other questions pick the tool.

1. Does the problem talk about **primes, factors, divisors, multiples** or a **shared factor**?
2. Do you need this information for **many numbers**, and is the largest value small enough for a table (up to about 10^7)? Then use a sieve.
3. Do you need it for only **one or a few numbers** up to about 10^12? Then use trial division.
4. Is a number even bigger, up to about 10^18, and you only ask "is it prime"? Then use Miller-Rabin.

| What you need | Rough limits | Tool | Time |
|---|---|---|---|
| Is one number prime? | n up to 10^12 | Trial division | O(sqrt(n)) |
| Is one number prime? | n up to 10^18 | Miller-Rabin | O(log n) multiplications for each base |
| All primes up to n | n up to 10^7 | Sieve of Eratosthenes | O(n log log n) |
| Factorize many numbers | values up to 10^7 | SPF sieve | O(log x) each, after building |
| Divisors or multiples of every value | values up to 10^6 | Harmonic loop | O(n log n) |
| `phi` of every number | n up to 10^7 | Totient sieve or linear sieve | O(n log log n) or O(n) |
| Primes in `[low, high]` | high up to 10^12, range up to 10^6 | Segmented sieve | close to the range length plus sqrt(high) |

| Words in the problem | What they tell you |
|---|---|
| "count the primes less than n" | Sieve |
| "primes in the range [left, right]" | Sieve up to `right`, or a segmented sieve if `right` is huge |
| "prime factors", "distinct prime factors" | Factorize: trial division for few numbers, SPF for many |
| Many queries about the factors of values up to 10^6 | Build an SPF table once |
| "the product of all elements" with a divisibility question | Add up prime exponents. Do not build the product |
| "connected" by a "common factor greater than 1" | [Union-Find](../08-graphs/07-union-find.md) between numbers and their primes |
| "number of divisors", "exactly k divisors" | The exponent formula, or a harmonic loop for all numbers |
| "for every i, count the elements divisible by i" | Harmonic loop over the multiples of `i` |
| "relatively prime", "coprime" (the GCD is 1), "irreducible fractions" counted for n | Euler's totient |
| "perfect square", "square-free" (no prime appears twice) | Look at the prime exponents: all even, or all equal to 1 |
| "prime" with a value up to 10^18 | Miller-Rabin |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| GCD or LCM of a few given numbers | [Number basics](01-number-basics.md) | Euclid's algorithm finds the GCD without any factorization. |
| "Return the answer modulo 1000000007" | [Modular arithmetic](03-modular-arithmetic.md) | The prime is only a modulus. You do not search for primes. |
| "Number of ways to choose or arrange" | [Combinatorics](04-combinatorics.md) | The question is about counting arrangements, not divisibility. |
| "Count pairs or subsequences whose GCD is exactly g" for every g | [GCD counting and Mobius inversion](11-gcd-counting-and-mobius.md) | The multiples loop is the start, but you must also remove the counts of larger GCDs. |
| You need the actual factors of a number near 10^18 | [Advanced number theory](12-advanced-number-theory.md) | Trial division is too slow there, and Miller-Rabin only answers yes or no. |
| "The k-th number divisible by a, b or c" with a huge answer | [Binary search on the answer](../04-sorting-searching/07-binary-search-on-answer.md) | The answer is too large for a table. You count with LCMs instead. |

## 1. The idea in plain English

Think of primes as the basic bricks of numbers. Every integer greater than 1 is built by multiplying primes, and there is only one set of bricks for each number (the order does not matter).

```text
 60 = 2 * 2 * 3 * 5
 84 = 2 * 2 * 3 * 7
 13 = 13
```

The words you need:

- `d` is a **divisor** (or **factor**) of `n` if `n % d == 0`. Then `n` is a **multiple** of `d`.
- A **prime** is an integer greater than 1 with no positive divisors except 1 and itself: 2, 3, 5, 7, 11, 13, ...
- A **composite** is an integer greater than 1 that is not prime: 4, 6, 8, 9, 10, ...
- The **prime factorization** of 60 is 2^2 * 3 * 5. Here `^` means "to the power of", and 2 is the **exponent** of the prime 2.
- Two numbers are **coprime** if their greatest common divisor (GCD) is 1. For example, 8 and 15.

One fact is used everywhere. Divisors come in pairs:

```text
36 =  1 * 36
      2 * 18
      3 * 12
      4 *  9
      6 *  6      6 is the square root of 36
      9 *  4      from here the same pairs repeat, turned around
```

In every pair, the smaller number is at most the square root of `n`. If both were larger, their product would be larger than `n`. A composite `n` has a pair that does not use 1. Any prime that divides the smaller number also divides `n`. So **a composite number always has a prime divisor that is at most its square root**.

## 2. Trial division: one number

**Trial division** means: try the possible divisors one by one.

- **Primality test:** if `n >= 2` and no `d` from 2 to sqrt(n) divides `n`, then `n` is prime.
- **Factorization:** divide out each `d` as many times as it fits.
- **All divisors:** every `d` up to sqrt(n) that divides `n` gives the divisors `d` and `n / d` (the same number if `d * d = n`).

Trace the factorization of 360:

| d | Is `d * d <= n`? | Times `d` divides | n after |
|---|---|---|---|
| 2 | 4 <= 360, yes | 3 | 45 |
| 3 | 9 <= 45, yes | 2 | 5 |
| 4 | 16 <= 5, no, stop | | 5 |

The 5 that is left is a prime. So 360 = 2^3 * 3^2 * 5.

Why is every `d` that divides here a prime? You remove all smaller primes first. So when you reach `d = 4`, no factor 2 is left, and 4 cannot divide. Why is the leftover prime? It has no divisor from 2 up to its square root, because you removed them all.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

bool isPrime(long long n) {
    if (n < 2) return false;
    if (n % 2 == 0) return n == 2;
    // "d <= n / d" means "d * d <= n", but it cannot overflow.
    for (long long d = 3; d <= n / d; d += 2) {
        if (n % d == 0) return false;
    }
    return true;
}

vector<pair<long long, int>> factorize(long long n) {  // {prime, exponent}, needs n >= 1
    vector<pair<long long, int>> factors;
    for (long long p = 2; p <= n / p; p++) {  // n shrinks, so the limit shrinks too
        int exponent = 0;
        while (n % p == 0) {
            n /= p;
            exponent++;
        }
        if (exponent > 0) factors.push_back({p, exponent});
    }
    if (n > 1) factors.push_back({n, 1});  // the leftover is a prime
    return factors;
}

vector<long long> divisorsOf(long long n) {  // needs n >= 1, returns them sorted
    vector<long long> small, large;
    for (long long d = 1; d <= n / d; d++) {
        if (n % d != 0) continue;
        small.push_back(d);
        if (d != n / d) large.push_back(n / d);  // do not add the square root twice
    }
    small.insert(small.end(), large.rbegin(), large.rend());
    return small;
}

int main() {
    assert(isPrime(2) && isPrime(97));
    assert(!isPrime(0) && !isPrime(1) && !isPrime(91));  // 91 = 7 * 13
    assert(!isPrime(49));                                // a square of a prime
    assert((factorize(360) == vector<pair<long long, int>>{{2, 3}, {3, 2}, {5, 1}}));
    assert(factorize(1).empty());
    assert((factorize(14) == vector<pair<long long, int>>{{2, 1}, {7, 1}}));  // 7 is left over
    assert((divisorsOf(36) == vector<long long>{1, 2, 3, 4, 6, 9, 12, 18, 36}));
    assert((divisorsOf(1) == vector<long long>{1}));
    cout << "All tests passed\n";
}
```

All three functions take O(sqrt(n)) time in the worst case. For `n` near 10^12 that is about a million steps, which is fine for a few numbers but too slow for 100,000 of them. When many values are small enough for a table, use a sieve.

## 3. The Sieve of Eratosthenes: all primes up to n

A sieve is a kitchen tool that lets small things fall through and keeps the rest. Here you write down all the numbers and remove the composites. The primes stay.

The method goes from 2 upward. If a number is not crossed out when you reach it, it is prime. Then you cross out its multiples. Here it is for the numbers up to 30. Each row shows all crosses so far.

```text
number   2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30
p = 2    .  .  x  .  x  .  x  .  x  .  x  .  x  .  x  .  x  .  x  .  x  .  x  .  x  .  x  .  x
p = 3    .  .  x  .  x  .  x  x  x  .  x  .  x  x  x  .  x  .  x  x  x  .  x  .  x  x  x  .  x
p = 5    .  .  x  .  x  .  x  x  x  .  x  .  x  x  x  .  x  .  x  x  x  .  x  x  x  x  x  .  x
primes   2  3     5     7          11    13          17    19          23                29
```

The loop skips `p = 4`, which is already crossed. Row `p = 3` starts at 9 and row `p = 5` at 25. At `p = 6` it stops, because 36 > 30.

The core of the code is short. [P4](#p4-closest-prime-numbers-in-range-leetcode-2523-medium) uses exactly this loop, and [P1](#p1-count-primes-leetcode-204-medium) uses a close variant.

```cpp snippet
vector<char> composite(n + 1, 0);
for (int p = 2; p <= n / p; p++) {
    if (composite[p]) continue;       // p is not prime: its multiples are already crossed
    for (int m = p * p; m <= n; m += p) {
        composite[m] = 1;
    }
}
```

**Why start at `p * p`?** A smaller multiple is `k * p` with `1 < k < p`. This `k` has a prime divisor smaller than `p`. That smaller prime already crossed out `k * p`.

**Why stop when `p * p > n`?** Every composite up to `n` has a prime divisor at most sqrt(n). So all composites are already crossed.

### Why it is O(n log log n)

For each prime `p`, the inner loop makes at most `n / p` steps. So the total is at most:

```text
n/2 + n/3 + n/5 + n/7 + n/11 + ...  =  n * (1/2 + 1/3 + 1/5 + 1/7 + 1/11 + ...)
                                            only primes, up to sqrt(n)
```

If the sum in brackets took **every** integer, it would grow like log n. It takes only primes, which are far apart. A classic theorem (by Mertens) says that this sum grows like log(log n). That value grows extremely slowly: for n = 10^7, the natural log of the natural log is less than 3. So the sieve is close to linear.

`vector<char>` uses one byte per number. `vector<bool>` usually uses one bit, so about 8 times less memory.

## 4. Smallest prime factor sieve: fast factorization

Instead of a yes or no mark, store for each number its **smallest prime factor**, called `spf`.

```text
x        2  3  4  5  6  7  8  9 10 11 12
spf[x]   2  3  2  5  2  7  2  3  2 11  2
```

A number `x >= 2` is prime exactly when `spf[x] == x`.

Now you can factorize without any searching. Read `spf[x]`, divide, and repeat:

```text
360 --/2--> 180 --/2--> 90 --/2--> 45 --/3--> 15 --/3--> 5 --/5--> 1
```

Every step divides by at least 2. So there are at most log2(x) steps, which is fewer than 24 for any `x` up to 10^7. The full class is in [P3](#p3-prime-factorization-with-a-smallest-prime-factor-sieve-classic-medium).

## 5. The linear sieve

In the normal sieve, 30 is crossed out three times: by 2, by 3 and by 5. The **linear sieve** writes each composite exactly once.

The idea: every composite `c` can be written in one way as `p * i`, where `p = spf[c]`. So loop over `i`, and combine it with each prime `p` that is **not larger than `spf[i]`**. Then `p` is the smallest prime of `p * i`.

| i | spf[i] | Primes known | Writes (value = p * i) |
|---|---|---|---|
| 2 | 2, new prime | 2 | 4 = 2 * 2 |
| 3 | 3, new prime | 2, 3 | 6 = 2 * 3, 9 = 3 * 3 |
| 4 | 2 | 2, 3 | 8 = 2 * 4. Stop: 3 > spf[4] |
| 5 | 5, new prime | 2, 3, 5 | 10 = 2 * 5. Stop: 3 * 5 > 12 |
| 6 | 2 | 2, 3, 5 | 12 = 2 * 6. Stop: 3 > spf[6] |
| 7 to 12 | | adds 7 and 11 | nothing: 2 * i > 12 |

The composites up to 12 are 4, 6, 8, 9, 10 and 12. Each one appears once.

**Why exactly once?** Take a composite `c`, let `p = spf[c]` and `i = c / p`. Every prime of `i` is also a prime of `c`, so `p <= spf[i]`. This means the pair (`i`, `p`) is visited. In the other direction, any visited pair has `p <= spf[i]`, so `p` is the smallest prime of `p * i`. So no other pair can produce `c`.

The same loop can fill `phi` (Euler's totient, defined in [section 7](#7-number-of-divisors-and-eulers-totient)). If `p` divides `i`, then `phi[p * i] = phi[i] * p`. If not, then `phi[p * i] = phi[i] * (p - 1)`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct LinearSieve {
    vector<int> spf, phi, primes;

    explicit LinearSieve(int n) : spf(n + 1, 0), phi(n + 1, 0) {  // needs n >= 1
        phi[1] = 1;
        for (int i = 2; i <= n; i++) {
            if (spf[i] == 0) {  // nobody wrote it, so it is prime
                spf[i] = i;
                phi[i] = i - 1;
                primes.push_back(i);
            }
            for (int p : primes) {
                if (p > spf[i] || p > n / i) break;
                spf[p * i] = p;
                phi[p * i] = (i % p == 0) ? phi[i] * p : phi[i] * (p - 1);
            }
        }
    }
};

int main() {
    LinearSieve small(12);
    assert((small.primes == vector<int>{2, 3, 5, 7, 11}));
    assert((small.spf == vector<int>{0, 0, 2, 3, 2, 5, 2, 7, 2, 3, 2, 11, 2}));
    assert(small.phi[9] == 6 && small.phi[12] == 4);
    assert(LinearSieve(1).primes.empty());  // edge: no primes

    LinearSieve big(100000);
    assert(big.primes.size() == 9592);
    assert(big.spf[97 * 101] == 97);
    assert(big.phi[100000] == 40000);  // 100000 * 1/2 * 4/5
    cout << "All tests passed\n";
}
```

Use it when you want `spf`, the prime list and `phi` in one O(n) pass.

## 6. The harmonic loop: divisors and multiples of every number

Sometimes you need the divisors of **every** number up to n. Testing each number separately costs about n * sqrt(n). Turn the question around: instead of asking each number for its divisors, let each `d` visit its multiples.

```text
n = 12
d = 1    1 2 3 4 5 6 7 8 9 10 11 12     12 visits
d = 2      2   4   6   8   10    12      6 visits
d = 3        3     6     9       12      4 visits
d = 4          4       8         12      3 visits
d = 5            5          10           2 visits
d = 6              6             12      2 visits
d = 7 to 12      only d itself           1 visit each
```

The number 12 appears in the rows 1, 2, 3, 4, 6 and 12. Those are its divisors.

The total number of visits is at most n/1 + n/2 + n/3 + ... + n/n. The sum 1 + 1/2 + ... + 1/n is called the **harmonic sum**. It is at most 1 + ln n. So the whole loop is **O(n log n)**.

The sieve is the same loop, but it uses only prime `d`. That is why it is even cheaper.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<vector<int>> allDivisors(int n) {  // result[x] = divisors of x, sorted
    vector<vector<int>> divisors(n + 1);
    for (int d = 1; d <= n; d++) {
        for (int m = d; m <= n; m += d) divisors[m].push_back(d);
    }
    return divisors;
}

// result[d] = how many elements of nums are divisible by d. All values are in [1, maxValue].
vector<int> countDivisible(const vector<int>& nums, int maxValue) {
    vector<int> frequency(maxValue + 1, 0), result(maxValue + 1, 0);
    for (int value : nums) frequency[value]++;
    for (int d = 1; d <= maxValue; d++) {
        for (int m = d; m <= maxValue; m += d) result[d] += frequency[m];
    }
    return result;
}

int main() {
    auto divisors = allDivisors(12);
    assert((divisors[12] == vector<int>{1, 2, 3, 4, 6, 12}));
    assert((divisors[1] == vector<int>{1}));
    assert((divisors[11] == vector<int>{1, 11}));

    auto result = countDivisible({2, 3, 4, 6, 12}, 12);
    assert(result[1] == 5 && result[2] == 4 && result[3] == 3);
    assert(result[4] == 2 && result[6] == 2 && result[5] == 0);
    assert(countDivisible({7, 7}, 7)[7] == 2);  // repeated values count twice
    cout << "All tests passed\n";
}
```

`countDivisible` takes O(n + V log V) time for n elements with values up to V. Comparing every `d` with every element would take O(n * V).

## 7. Number of divisors and Euler's totient

### Number of divisors

Take 12 = 2^2 * 3. A divisor of 12 picks a power of 2 (from 0 to 2) and a power of 3 (from 0 to 1):

```text
         3^0   3^1
2^0       1     3
2^1       2     6        3 rows * 2 columns = 6 divisors
2^2       4    12
```

In general, if n = p1^a1 * p2^a2 * ..., the number of divisors is **(a1 + 1) * (a2 + 1) * ...** For 360 = 2^3 * 3^2 * 5 it is 4 * 3 * 2 = 24.

A number has an **odd** number of divisors exactly when all exponents are even, which means it is a perfect square. A number has **exactly 3** divisors exactly when it is the square of a prime.

### Euler's totient

`phi(n)` is the number of integers from 1 to n that are coprime with n. For example, `phi(12) = 4`, because only 1, 5, 7 and 11 are coprime with 12.

A number is coprime with 12 if it is not divisible by 2 and not divisible by 3. Remove the multiples of each prime in turn:

```text
start                          12 numbers
remove 1/2 (multiples of 2)     6 left
remove 1/3 (multiples of 3)     4 left
```

So `phi(n) = n * (1 - 1/p1) * (1 - 1/p2) * ...`, with one bracket for each **distinct** prime. The exponents do not matter.

Why may you multiply the fractions? Count with inclusion-exclusion: start with n, subtract n/p for each prime, add back n/(p * q) for each pair, and so on. All these divisions are exact, because the primes divide n. The result is the expanded form of the product above.

Facts worth knowing:

- `phi(1) = 1`, and `phi(p) = p - 1` for a prime `p`.
- The sum of `phi(d)` over all divisors `d` of n equals n. For 12: 1 + 1 + 2 + 2 + 2 + 4 = 12.

## 8. Very large numbers: two more ideas

A table up to 10^12 does not fit in memory. Two tools work around this.

**Segmented sieve.** You need the primes only in a short range `[low, high]` far from zero. Every composite there has a prime divisor at most sqrt(high). So you need two small arrays:

```text
1 ........ sqrt(high)                          low ................ high
[ normal sieve: base primes ]  -- cross out --> [ one mark for each number ]
```

For `high` = 10^12, the first array has about a million entries. The code is in [P6](#p6-segmented-sieve-classic-hard).

**Miller-Rabin.** You have one huge number and want to know if it is prime. Trial division needs about 10^9 steps for a number near 10^18. Miller-Rabin does not search for divisors. It checks two things that **every prime** obeys. Here `x mod n` is the remainder of `x` divided by `n`, and `a` is a number called the **base**, not divisible by `n`.

1. **Fermat's little theorem:** if `n` is prime, then `a^(n-1) mod n = 1`.
2. **Square roots of 1:** if `n` is prime and `x * x mod n = 1`, then `x mod n` is 1 or `n - 1`. This is because `n` divides `(x - 1) * (x + 1)`, so a prime `n` must divide one of the two.

Write `n - 1 = d * 2^s` with `d` odd. Compute `a^d`, then square it `s` times. The last value is `a^(n-1)`. For a prime it must be 1 (fact 1). So either the first value is already 1, or the value just before the first 1 is `n - 1` (fact 2). If neither happens, `n` is **certainly composite**.

The other direction is weaker. A composite number can pass for some bases, so you test several. For an odd composite, at most a quarter of all bases pass. The code and a trace are in [P8](#p8-miller-rabin-primality-test-classic-advanced).

## 9. Solved problems

### P1. Count Primes ([LeetCode 204](https://leetcode.com/problems/count-primes/), Medium)

**Problem:** Given `n`, count the primes that are strictly less than `n`. The limits are `0 <= n <= 5 * 10^6`.

**Example:** `n = 20` gives `8`: the primes are 2, 3, 5, 7, 11, 13, 17 and 19.

**Pattern:** Number theory

**How to recognize it:** You need a yes or no answer for **every** number below `n`, and `n` is small enough for a table. That is the sieve.

**Brute force:** Test each number by trial division. That is O(n * sqrt(n)) in total in the worst case, and it repeats the same divisions again and again.

**Key idea:** Do not test numbers. Let each prime remove its own multiples.

**Dry run:** on `n = 20`. The table covers indexes 0 to 19.

| p | Crossed already? | Count | Crosses (from p * p, below 20) |
|---|---|---|---|
| 2 | no | 1 | 4, 6, 8, 10, 12, 14, 16, 18 |
| 3 | no | 2 | 9, 12, 15, 18 |
| 4 | yes | 2 | |
| 5 | no | 3 | none, 25 is outside |
| 7 | no | 4 | none |
| 11, 13, 17, 19 | no | 8 | none |

The other numbers from 6 to 18 are crossed when the loop reaches them, so they add nothing.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int countPrimes(int n) {
        if (n <= 2) return 0;  // there is no prime below 2
        vector<char> composite(n, 0);
        int count = 0;
        for (int p = 2; p < n; p++) {
            if (composite[p]) continue;
            count++;
            // long long, because p * p overflows int for large p.
            for (long long m = (long long)p * p; m < n; m += p) {
                composite[m] = 1;
            }
        }
        return count;
    }
};

int main() {
    Solution solution;
    assert(solution.countPrimes(20) == 8);
    assert(solution.countPrimes(0) == 0);
    assert(solution.countPrimes(2) == 0);   // 2 itself is not "less than 2"
    assert(solution.countPrimes(3) == 1);
    assert(solution.countPrimes(10) == 4);  // 9 must be crossed out
    assert(solution.countPrimes(5000000) == 348513);  // the largest allowed n
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log log n) time, because each prime `p` does about `n / p` steps. O(n) space for the marks.

**Follow-up:** "Use less memory." Skip the even numbers: store only odd numbers and count 2 separately. That halves the table. A [segmented sieve](#p6-segmented-sieve-classic-hard) goes much further.

### P2. Distinct Prime Factors of Product of Array ([LeetCode 2521](https://leetcode.com/problems/distinct-prime-factors-of-product-of-array/), Medium)

**Problem:** Count the different primes that divide the product of all elements of `nums`. The array has up to 10^4 elements, and `2 <= nums[i] <= 1000`.

**Example:** `nums = [2, 4, 3, 7, 10, 6]` gives `4`: the primes are 2, 3, 5 and 7.

**Pattern:** Number theory

**How to recognize it:** The problem asks about a **product**, but only about which primes are in it. The product itself can have thousands of digits, so there must be a way to avoid it.

**Brute force:** Multiply everything, then factorize. The product does not fit in any built-in integer type.

**Key idea:** A prime divides a product exactly when it divides at least one of the factors. So factorize each element alone and collect the primes in one set.

**Dry run:** the set grows as {2}, {2}, {2, 3}, {2, 3, 7}, then 10 adds 5. The last element, 6, adds nothing.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int distinctPrimeFactors(vector<int>& nums) {
        set<int> primes;
        for (int value : nums) {
            for (int p = 2; p * p <= value; p++) {  // value <= 1000, so no overflow
                if (value % p != 0) continue;
                primes.insert(p);
                while (value % p == 0) value /= p;
            }
            if (value > 1) primes.insert(value);  // the leftover is a prime
        }
        return primes.size();
    }
};

int main() {
    Solution solution;
    vector<int> a = {2, 4, 3, 7, 10, 6};
    assert(solution.distinctPrimeFactors(a) == 4);
    vector<int> b = {2};
    assert(solution.distinctPrimeFactors(b) == 1);
    vector<int> c = {2, 4, 8, 16};  // only the prime 2
    assert(solution.distinctPrimeFactors(c) == 1);
    vector<int> d = {997, 994};     // 997 is prime, 994 = 2 * 7 * 71
    assert(solution.distinctPrimeFactors(d) == 4);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * sqrt(V)) time for n elements with values up to V. Each element inserts at most log2(V) primes at O(log V) each, which does not change the bound. The set holds only primes up to V: O(V) space at most.

**Follow-up:** "The array has 10^6 elements and values up to 10^6." Build an SPF table once, as in P3, and factorize each element in O(log V).

### P3. Prime factorization with a smallest prime factor sieve (Classic, Medium)

**Problem:** You get a limit up to 10^7 and then many queries. For each `x` with `1 <= x <= limit`, return its prime factorization and its number of divisors.

**Example:** `x = 360` gives `(2,3), (3,2), (5,1)` and `24` divisors.

**Pattern:** Number theory

**How to recognize it:** "Many queries", each about the factors of a number, with values small enough for a table. Preparing once is cheaper than searching every time.

**Brute force:** Trial division for each query: O(sqrt(x)) each. With 10^6 queries near 10^7, that is about 3 * 10^9 steps.

**Key idea:** The sieve already meets every composite from its smallest prime. Save that prime. Then a query is a chain of divisions.

**Dry run:** on `x = 360`.

| x | spf[x] | Times it divides | x after | Divisor count so far |
|---|---|---|---|---|
| 360 | 2 | 3 | 45 | 1 * (3 + 1) = 4 |
| 45 | 3 | 2 | 5 | 4 * (2 + 1) = 12 |
| 5 | 5 | 1 | 1 | 12 * (1 + 1) = 24 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class SpfSieve {
    vector<int> spf;

public:
    explicit SpfSieve(int limit) : spf(limit + 1, 0) {  // needs limit >= 1
        for (int p = 2; p <= limit; p++) {
            if (spf[p] != 0) continue;  // already has a smaller prime
            spf[p] = p;
            for (long long m = (long long)p * p; m <= limit; m += p) {
                if (spf[m] == 0) spf[m] = p;  // keep the first, which is the smallest
            }
        }
    }

    vector<pair<int, int>> factorize(int x) const {  // {prime, exponent}, 1 <= x <= limit
        vector<pair<int, int>> factors;
        while (x > 1) {
            int p = spf[x], exponent = 0;
            while (x % p == 0) {
                x /= p;
                exponent++;
            }
            factors.push_back({p, exponent});
        }
        return factors;
    }

    int countDivisors(int x) const {
        int count = 1;
        for (auto [p, exponent] : factorize(x)) count *= exponent + 1;
        return count;
    }
};

int main() {
    SpfSieve sieve(5000);
    assert((sieve.factorize(360) == vector<pair<int, int>>{{2, 3}, {3, 2}, {5, 1}}));
    assert(sieve.countDivisors(360) == 24);
    assert(sieve.factorize(1).empty() && sieve.countDivisors(1) == 1);  // edge
    assert((sieve.factorize(4999) == vector<pair<int, int>>{{4999, 1}}));  // a prime
    assert((sieve.factorize(4096) == vector<pair<int, int>>{{2, 12}}));
    assert(sieve.countDivisors(49) == 3);  // square of a prime

    for (int x = 1; x <= 5000; x++) {  // compare with counting divisors one by one
        int slow = 0;
        for (int d = 1; d <= x; d++) slow += (x % d == 0);
        assert(sieve.countDivisors(x) == slow);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** Building is O(n log log n) time and O(n) space for limit n. Each query is O(log x), because every division at least halves `x`.

**Follow-up:** "Sum of the divisors?" Multiply `1 + p + p^2 + ... + p^a` for each prime. For 12 that is (1 + 2 + 4) * (1 + 3) = 28.

### P4. Closest Prime Numbers in Range ([LeetCode 2523](https://leetcode.com/problems/closest-prime-numbers-in-range/), Medium)

**Problem:** Find two primes `num1 < num2` in `[left, right]` with the smallest difference. On a tie, take the smallest `num1`. Return `[-1, -1]` if the range has fewer than two primes. Here `1 <= left <= right <= 10^6`.

**Example:** `left = 10, right = 19` gives `[11, 13]`. The pair `[17, 19]` has the same gap, but it starts later.

**Pattern:** Number theory

**How to recognize it:** "Primes in a range" with `right` up to 10^6. You need all of them, so sieve up to `right`.

**Brute force:** Test each number in the range by trial division: O(w * sqrt(right)) for a range of w numbers in the worst case.

**Key idea:** The closest two primes are always **neighbors** in the sorted list of primes. If another prime sat between them, it would make a smaller gap. So one pass over the primes is enough.

**Dry run:** on `left = 10, right = 19`.

| Prime | Previous | Gap | Best pair after |
|---|---|---|---|
| 11 | none | | [-1, -1] |
| 13 | 11 | 2 | [11, 13] |
| 17 | 13 | 4 | [11, 13] |
| 19 | 17 | 2, not smaller | [11, 13] |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> closestPrimes(int left, int right) {
        vector<char> composite(right + 1, 0);
        for (int p = 2; p <= right / p; p++) {
            if (composite[p]) continue;
            for (int m = p * p; m <= right; m += p) composite[m] = 1;
        }
        vector<int> best = {-1, -1};
        int previous = -1;
        for (int x = max(left, 2); x <= right; x++) {  // 0 and 1 are not prime
            if (composite[x]) continue;
            // "<" and not "<=", so that a tie keeps the earlier pair.
            if (previous != -1 && (best[0] == -1 || x - previous < best[1] - best[0])) {
                best = {previous, x};
            }
            previous = x;
        }
        return best;
    }
};

int main() {
    Solution solution;
    assert((solution.closestPrimes(10, 19) == vector<int>{11, 13}));
    assert((solution.closestPrimes(4, 6) == vector<int>{-1, -1}));   // only 5
    assert((solution.closestPrimes(1, 1) == vector<int>{-1, -1}));
    assert((solution.closestPrimes(1, 1000000) == vector<int>{2, 3}));  // the only gap of 1
    assert((solution.closestPrimes(19, 31) == vector<int>{29, 31}));    // the best pair is last
    assert((solution.closestPrimes(89, 97) == vector<int>{89, 97}));    // both ends are prime
    cout << "All tests passed\n";
}
```

**Complexity:** O(right log log right) time for the sieve, plus one pass over the range. O(right) space.

**Follow-up:** "Can you stop early?" Yes, at the first gap of 1 or 2. A gap of 1 happens only for (2, 3), which would be the first pair.

### P5. Euler's totient (Classic, Medium)

**Problem:** Compute `phi(n)` for one `n` with `1 <= n <= 10^12`. Also compute `phi(x)` for every `x` from 1 to `limit <= 10^7`.

**Example:** `phi(12) = 4` (the numbers 1, 5, 7, 11). The table up to 10 is `1, 1, 2, 2, 4, 2, 6, 4, 6, 4`.

**Pattern:** Number theory

**How to recognize it:** The problem **counts** the numbers coprime with `n`, or the fractions that cannot be reduced. Testing each GCD is too slow when `n` is large.

**Brute force:** Compute `gcd(k, n)` for every `k` from 1 to `n`: O(n log n) for one value.

**Key idea:** Only the distinct primes matter. For each one, remove a `1/p` share: `result -= result / p`. For one number, find the primes by trial division. For all numbers, let each prime visit its multiples, as a sieve does.

**Dry run:** the table method up to 10. Start with `phi[x] = x`. A number that still has `phi[p] == p` is prime, because no smaller prime has changed it.

| After prime | phi[1..10] |
|---|---|
| start | 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 |
| 2 | 1, 1, 3, 2, 5, 3, 7, 4, 9, 5 |
| 3 | 1, 1, 2, 2, 5, 2, 7, 4, 6, 5 |
| 5 | 1, 1, 2, 2, 4, 2, 7, 4, 6, 4 |
| 7 | 1, 1, 2, 2, 4, 2, 6, 4, 6, 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long phi(long long n) {  // needs n >= 1
    long long result = n;
    for (long long p = 2; p <= n / p; p++) {
        if (n % p != 0) continue;
        while (n % p == 0) n /= p;  // each distinct prime counts once
        result -= result / p;
    }
    if (n > 1) result -= result / n;  // the leftover prime
    return result;
}

vector<int> phiUpTo(int limit) {  // needs limit >= 1, index 0 is unused
    vector<int> table(limit + 1);
    iota(table.begin(), table.end(), 0);
    for (int p = 2; p <= limit; p++) {
        if (table[p] != p) continue;  // already changed, so not prime
        for (int m = p; m <= limit; m += p) table[m] -= table[m] / p;
    }
    return table;
}

int main() {
    assert(phi(12) == 4);
    assert(phi(1) == 1);
    assert(phi(360) == 96);                           // 360 * 1/2 * 2/3 * 4/5
    assert(phi(49) == 42);                            // 49 - 7 multiples of 7
    assert(phi(1000000000000LL) == 400000000000LL);   // only the primes 2 and 5
    assert((phiUpTo(10) == vector<int>{0, 1, 1, 2, 2, 4, 2, 6, 4, 6, 4}));

    vector<int> table = phiUpTo(1000);
    for (int n = 1; n <= 1000; n++) {  // both methods must match the definition
        int slow = 0;
        for (int k = 1; k <= n; k++) slow += (__gcd(k, n) == 1);
        assert(table[n] == slow && phi(n) == slow);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** One value takes O(sqrt(n)) time and O(1) space. The table takes O(limit log log limit) time, like the sieve, and O(limit) space.

**Follow-up:** "How many reduced fractions strictly between 0 and 1 have a denominator of at most n?" For denominator `d >= 2` there are `phi(d)` numerators. Add `phi(2) + ... + phi(n)`.

### P6. Segmented sieve (Classic, Hard)

**Problem:** List all primes in `[low, high]`, where `1 <= low <= high <= 10^12` and `high - low <= 10^6`.

**Example:** `low = 30, high = 50` gives `31, 37, 41, 43, 47`.

**Pattern:** Number theory

**How to recognize it:** The values are far too large for a table, but the **range is short**. That pair of limits is the signature of this method.

**Brute force:** Trial division on each number: O(w * sqrt(high)) for a range of w numbers, about 10^12 steps in the worst case.

**Key idea:** Sieve the base primes up to sqrt(high). For each one, cross out its multiples inside the range. Index `x - low` stands for the number `x`. Start each prime at the larger of:

- `p * p`, so that `p` itself is never crossed out;
- the first multiple of `p` that is at least `low`, which is `(low + p - 1) / p * p`.

**Dry run:** on `[30, 50]`. sqrt(50) is about 7.07, so the base primes are 2, 3, 5 and 7.

| p | p * p | First multiple >= 30 | Start | Crosses |
|---|---|---|---|---|
| 2 | 4 | 30 | 30 | 30, 32, 34, ..., 50 |
| 3 | 9 | 30 | 30 | 30, 33, 36, 39, 42, 45, 48 |
| 5 | 25 | 30 | 30 | 30, 35, 40, 45, 50 |
| 7 | 49 | 35 | 49 | 49 |

Left unmarked: 31, 37, 41, 43, 47.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<long long> segmentedSieve(long long low, long long high) {
    long long root = sqrt((double)high);
    while (root * root > high) root--;  // repair any rounding of sqrt
    while ((root + 1) * (root + 1) <= high) root++;

    vector<char> smallComposite(root + 1, 0), composite(high - low + 1, 0);
    for (long long p = 2; p <= root; p++) {
        if (smallComposite[p]) continue;  // p is a base prime if we pass this line
        for (long long m = p * p; m <= root; m += p) smallComposite[m] = 1;
        long long start = max(p * p, (low + p - 1) / p * p);
        for (long long m = start; m <= high; m += p) composite[m - low] = 1;
    }
    vector<long long> primes;
    for (long long x = max(low, 2LL); x <= high; x++) {  // 1 is never crossed, so skip it here
        if (!composite[x - low]) primes.push_back(x);
    }
    return primes;
}

bool slowIsPrime(long long n) {
    if (n < 2) return false;
    for (long long d = 2; d <= n / d; d++) {
        if (n % d == 0) return false;
    }
    return true;
}

int main() {
    assert((segmentedSieve(30, 50) == vector<long long>{31, 37, 41, 43, 47}));
    assert((segmentedSieve(1, 10) == vector<long long>{2, 3, 5, 7}));  // base primes in range
    assert(segmentedSieve(1, 1).empty());
    assert((segmentedSieve(2, 2) == vector<long long>{2}));
    assert(segmentedSieve(24, 28).empty());  // 25 is a square of a base prime

    long long top = 1000000000000LL;
    vector<long long> expected;
    for (long long x = top - 40; x <= top; x++) {
        if (slowIsPrime(x)) expected.push_back(x);
    }
    assert(segmentedSieve(top - 40, top) == expected);
    assert(expected.back() == 999999999989LL);  // the largest prime below 10^12
    cout << "All tests passed\n";
}
```

**Complexity:** For a range of w numbers and r = sqrt(high): O((r + w) log log high) time. The base sieve costs about r log log r. Each base prime then costs one start plus about `w / p` crosses. Space is O(r + w).

**Follow-up:** "Count all primes up to 10^9 with little memory." Cut `[1, 10^9]` into blocks of about 10^5 or 10^6 numbers. Sieve one block at a time with the same base primes, and add up the counts. Memory is one block plus the base primes.

### P7. Largest Component Size by Common Factor ([LeetCode 952](https://leetcode.com/problems/largest-component-size-by-common-factor/), Hard)

**Problem:** `nums` holds distinct positive integers. Two of them are connected if they share a factor greater than 1. Return the size of the largest connected group. There are up to 2 * 10^4 numbers, each at most 10^5.

**Example:** `nums = [4, 6, 15, 35]` gives `4`. The chain is 4 - 6 (share 2), 6 - 15 (share 3), 15 - 35 (share 5).

**Pattern:** Number theory, Union-Find

**How to recognize it:** "Connected" and "largest component" point to [Union-Find](../08-graphs/07-union-find.md). "Common factor greater than 1" means "common prime". The size, 2 * 10^4, makes comparing all pairs wasteful.

**Brute force:** Compute the GCD of every pair and connect those above 1: O(n^2 log V), which is about 2 * 10^8 GCD calls.

**Key idea:** Do not connect numbers to each other. Connect each number to **each of its primes**. Two numbers that share a prime then meet in the same group. And groups merge only through shared primes, so no false connection appears.

**Dry run:** on `[4, 6, 15, 35]`. Each group below lists numbers and primes together.

| Number | Its primes | Groups after |
|---|---|---|
| 4 | 2 | {4, 2} |
| 6 | 2, 3 | {4, 2, 6, 3} |
| 15 | 3, 5 | {4, 2, 6, 3, 15, 5} |
| 35 | 5, 7 | {4, 2, 6, 3, 15, 5, 35, 7} |

At the end, count only the **input numbers** in each group, not the primes. Here the count is 4.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    int find(vector<int>& parent, int x) {
        while (parent[x] != x) {
            parent[x] = parent[parent[x]];  // path halving keeps the trees flat
            x = parent[x];
        }
        return x;
    }

public:
    int largestComponentSize(vector<int>& nums) {
        int limit = *max_element(nums.begin(), nums.end());
        vector<int> spf(limit + 1, 0);
        for (int p = 2; p <= limit; p++) {
            if (spf[p] != 0) continue;
            for (int m = p; m <= limit; m += p) {
                if (spf[m] == 0) spf[m] = p;
            }
        }
        vector<int> parent(limit + 1), groupSize(limit + 1, 1);
        iota(parent.begin(), parent.end(), 0);  // node x stands for the value x
        for (int value : nums) {
            int rest = value;
            while (rest > 1) {
                int p = spf[rest];
                while (rest % p == 0) rest /= p;
                int a = find(parent, value), b = find(parent, p);
                if (a == b) continue;
                if (groupSize[a] < groupSize[b]) swap(a, b);
                parent[b] = a;  // hang the smaller tree under the larger one
                groupSize[a] += groupSize[b];
            }
        }
        vector<int> numbersIn(limit + 1, 0);  // counts input numbers only
        int best = 0;
        for (int value : nums) best = max(best, ++numbersIn[find(parent, value)]);
        return best;
    }
};

int main() {
    Solution solution;
    vector<int> a = {4, 6, 15, 35};
    assert(solution.largestComponentSize(a) == 4);
    vector<int> b = {20, 50, 9, 63};  // {20, 50} and {9, 63}
    assert(solution.largestComponentSize(b) == 2);
    vector<int> c = {1};              // 1 has no primes, it stays alone
    assert(solution.largestComponentSize(c) == 1);
    vector<int> d = {1, 7, 11, 13};   // nothing is shared
    assert(solution.largestComponentSize(d) == 1);
    vector<int> e = {2, 3, 6, 7, 4, 12, 21, 39};  // 6 joins 2 and 3, 21 joins 7, 39 = 3 * 13
    assert(solution.largestComponentSize(e) == 8);
    cout << "All tests passed\n";
}
```

**Complexity:** For n numbers with maximum V: the SPF table costs O(V log log V). Each number has at most log2(V) distinct primes, so there are O(n log V) union steps. With path halving and union by size, each step is almost constant (amortized). Space is O(V).

**Follow-up:** "Are indexes 0 and n - 1 connected?" ([LeetCode 2709](https://leetcode.com/problems/greatest-common-divisor-traversal/) asks this for all pairs.) Build the same groups and compare roots. A 1 connects to nothing: with two or more elements it makes the 2709 answer false, but `[1]` alone is true.

### P8. Miller-Rabin primality test (Classic, Advanced)

**Problem:** Decide whether `n` is prime, for any `n` that fits in an unsigned 64-bit integer (below about 1.8 * 10^19).

**Example:** `561` gives `false` (it is 3 * 11 * 17). `999999999999999989` gives `true`.

**Pattern:** Number theory

**How to recognize it:** One huge value, up to about 10^18, and a yes or no question about primality. A table is impossible and trial division is too slow.

**Brute force:** Trial division: O(sqrt(n)), up to billions of steps.

**Key idea:** Check the two facts from [section 8](#8-very-large-numbers-two-more-ideas) for fixed bases. Published computer searches show that the **first 12 primes**, 2 to 37, are enough: no composite below 2^64 passes all of them. So this version is not random. It is exact.

**Dry run:** on `n = 561` with base 2. Here `n - 1 = 560 = 35 * 2^4`.

| Exponent e | 2^e mod 561 | Note |
|---|---|---|
| 35 | 263 | not 1, not 560 |
| 70 | 166 | not 560 |
| 140 | 67 | not 560 |
| 280 | 1 | the value before was 67: a prime cannot do this |
| 560 | 1 | Fermat's test alone would be fooled |

So 561 is composite. For comparison, take `n = 13`, where `12 = 3 * 2^2`. The values are `2^3 = 8`, then `8 * 8 mod 13 = 12`. That is `n - 1`, so 13 passes.

The product of two 64-bit numbers needs up to 128 bits. The type `unsigned __int128`, a GCC and Clang extension, holds it.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;
using u64 = unsigned long long;

u64 mulMod(u64 a, u64 b, u64 m) {
    return (u64)((unsigned __int128)a * b % m);  // a plain product would wrap around
}

u64 powMod(u64 base, u64 exponent, u64 m) {
    u64 result = 1;
    while (exponent > 0) {
        if (exponent & 1) result = mulMod(result, base, m);
        base = mulMod(base, base, m);
        exponent >>= 1;
    }
    return result;
}

// True if base a cannot prove that n is composite. n - 1 = d * 2^s with d odd.
bool passes(u64 n, u64 a, u64 d, int s) {
    u64 x = powMod(a, d, n);
    if (x == 1 || x == n - 1) return true;
    for (int i = 1; i < s; i++) {
        x = mulMod(x, x, n);
        if (x == n - 1) return true;
    }
    return false;
}

bool isPrime(u64 n) {
    const array<u64, 12> bases = {2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37};
    if (n < 2) return false;
    for (u64 p : bases) {
        if (n % p == 0) return n == p;  // also guarantees that no base is a multiple of n
    }
    u64 d = n - 1;
    int s = 0;
    while (d % 2 == 0) {
        d /= 2;
        s++;
    }
    for (u64 a : bases) {
        if (!passes(n, a, d, s)) return false;
    }
    return true;
}

int main() {
    assert(!isPrime(561));                        // 3 * 11 * 17
    assert(isPrime(999999999999999989ULL));
    assert(!isPrime(0) && !isPrime(1) && isPrime(2) && isPrime(37) && isPrime(41));
    assert(isPrime(18446744073709551557ULL));     // the largest 64-bit prime
    assert(!isPrime(1000000007ULL * 998244353ULL));

    // 3215031751 = 151 * 751 * 28351 fools bases 2, 3, 5 and 7, but not all 12.
    u64 liar = 3215031751ULL;
    for (u64 a : {2, 3, 5, 7}) assert(passes(liar, a, (liar - 1) / 2, 1));
    assert(!isPrime(liar));

    for (u64 n = 0; n <= 20000; n++) {  // compare with trial division
        bool slow = n >= 2;
        for (u64 d = 2; d * d <= n; d++) {
            if (n % d == 0) slow = false;
        }
        assert(isPrime(n) == slow);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** For each base, O(log n) modular multiplications: the fast power plus at most log2(n) squarings. With k bases it is O(k log n). Space is O(1).

**Follow-up:** "What if you choose random bases?" Then an odd composite passes one round with probability at most 1/4. So it fools all k independent rounds with probability at most 4^(-k). A prime always passes.

## Common pitfalls

1. **Treating 0 and 1 as prime.** A loop that finds no divisor says "prime" for 1. Return `false` for every `n < 2`.
2. **Overflow in `p * p`.** In a loop over all `p` up to 5 * 10^6, an `int` product `p * p` overflows. Use `(long long)p * p`. Stop at `p <= n / p` only if the loop does not also count primes.
3. **Forgetting the leftover prime.** After trial division of 14, the value 7 remains. Add `if (n > 1)`.
4. **Mixing up "less than n" and "up to n".** `countPrimes(7)` is 3, but there are 4 primes up to 7. Check the table size and the loop end.
5. **Wrong start in a segmented sieve.** With `low = 2`, starting `p = 2` at the first multiple crosses out 2 itself. Start at `max(p * p, first multiple)`, and skip the number 1.
6. **Overflow in modular multiplication.** For `n` near 10^18, `a * b % n` is wrong in 64 bits. Use a 128-bit product.
7. **Using Fermat's test alone.** `2^560 mod 561 = 1`, yet 561 is composite. Miller-Rabin also checks the square roots of 1.

## Practice list

- [ ] [Prime Number of Set Bits in Binary Representation](https://leetcode.com/problems/prime-number-of-set-bits-in-binary-representation/) (LeetCode 762, Easy): the bit counts are tiny, so a short list of primes is enough.
- [ ] [Three Divisors](https://leetcode.com/problems/three-divisors/) (LeetCode 1952, Easy): only squares of primes qualify.
- [ ] [The kth Factor of n](https://leetcode.com/problems/the-kth-factor-of-n/) (LeetCode 1492, Medium): walk the divisor pairs up to the square root.
- [ ] [Four Divisors](https://leetcode.com/problems/four-divisors/) (LeetCode 1390, Medium): stop early when a number has too many divisors.
- [ ] [Prime Pairs With Target Sum](https://leetcode.com/problems/prime-pairs-with-target-sum/) (LeetCode 2761, Medium): sieve, then check `x` and `n - x`.
- [ ] [Smallest Value After Replacing With Sum of Prime Factors](https://leetcode.com/problems/smallest-value-after-replacing-with-sum-of-prime-factors/) (LeetCode 2507, Medium): factorize until the value stops changing.
- [ ] [Prime Subtraction Operation](https://leetcode.com/problems/prime-subtraction-operation/) (LeetCode 2601, Medium): go left to right and subtract the largest prime that keeps the order.
- [ ] [Greatest Common Divisor Traversal](https://leetcode.com/problems/greatest-common-divisor-traversal/) (LeetCode 2709, Hard): P7 with a connectivity question.
- [ ] [Graph Connectivity With Threshold](https://leetcode.com/problems/graph-connectivity-with-threshold/) (LeetCode 1627, Hard): harmonic loop over divisors above the threshold, plus Union-Find.
- [ ] [GCD Sort of an Array](https://leetcode.com/problems/gcd-sort-of-an-array/) (LeetCode 1998, Hard): each value and its target must be in one prime group.

## Interview questions

<details>
<summary><strong>Q1. Why is it enough to test divisors up to the square root?</strong></summary>

Divisors come in pairs whose product is n. If both numbers of a pair were larger than sqrt(n), the product would be larger than n. So a composite n always has a divisor between 2 and sqrt(n).

</details>

<details>
<summary><strong>Q2. Why is the sieve O(n log log n) and not O(n log n)?</strong></summary>

Only primes cross out multiples, and a prime p costs about n / p steps. If every integer did this, the sum would be the harmonic sum, about n log n. The sum of 1/p over primes only grows like log log n, which is a classic theorem.

</details>

<details>
<summary><strong>Q3. You must factorize 10^5 numbers, each up to 10^6. What do you do?</strong></summary>

I build a smallest prime factor table up to 10^6 once. Then I factorize each number by dividing by its stored prime until it becomes 1, which takes O(log x) steps. Trial division would cost up to about 1000 steps per number instead of about 20.

</details>

<details>
<summary><strong>Q4. Numbers are connected if they share a factor. How do you avoid comparing all pairs?</strong></summary>

Sharing a factor greater than 1 is the same as sharing a prime. So I use Union-Find and join each number with each of its distinct primes. A number below 2^31 has at most 9 distinct primes, so each number needs at most 9 unions.

</details>
