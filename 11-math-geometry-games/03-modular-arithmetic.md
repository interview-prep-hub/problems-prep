# Modular Arithmetic

> **Level:** Intermediate · **Priority:** T1 · **Time:** 210 min · **Read first:** [Number basics](01-number-basics.md) · **Next:** [Combinatorics](04-combinatorics.md)

Modular arithmetic means calculating with remainders. It lets you work with answers that have millions of digits, using only normal 64-bit integers. You need it in counting problems, hashing, big powers and number puzzles.

## Quick revision

- `a % m` is the remainder of `a` divided by `m`. The number `m` is the **modulus**.
- `a = b (mod m)` means that `a` and `b` leave the same remainder, so `m` divides `a - b`.
- You may reduce after every `+`, `-` and `*`. The final remainder does not change.
- You may **not** reduce before `/`, before a comparison, or inside an exponent.
- `1,000,000,007` is prime. The sum of two remainders fits in `int`, and their product fits in `long long`.
- C++ `%` can return a negative value. Fix it with `((a % m) + m) % m`.
- Cast before you multiply: `(long long)a * b % m`.
- **Fast power:** read the bits of the exponent and square the base at each step. It takes O(log e) time.
- The **inverse** of `a` is the `x` with `a * x = 1 (mod m)`. It exists exactly when `gcd(a, m) = 1`.
- **Fermat:** if `p` is prime and does not divide `a`, the inverse is `a^(p-2) mod p`.
- **Extended Euclid** finds the inverse for any modulus, as long as `gcd(a, m) = 1`.
- **Division:** `a / b` becomes `a * inverse(b)`.
- **Exponents:** for a prime `p` that does not divide `a`, you may reduce the exponent modulo `p - 1`, not modulo `p`.
- **Chinese remainder theorem (CRT):** remainders modulo pairwise coprime numbers fix exactly one number modulo their product.
- A huge number given as digits needs only its remainder: `r = (r * 10 + digit) % m`.

## How to recognize it

Ask these three questions. If all three answers are yes, calculate with remainders.

1. Can the answer, or a value on the way to it, be too big for `long long`?
2. Does the problem need only a remainder, or only "is it divisible by m"?
3. Is the value built with `+`, `-` and `*`, where any division is by a number that has an inverse?

Then the wording picks the tool.

| Words in the problem | What they tell you |
|---|---|
| "return the answer modulo 10^9 + 7" | The true answer is huge. Reduce after every `+`, `-` and `*` |
| "n up to 10^9" or "10^15", and each step multiplies by the same number | Fast power |
| "x to the power n", "a^b mod m" | Fast power |
| "the exponent is given as an array of digits" | Process the exponent digit by digit |
| "the number may not fit in 64 bits", "divisible by k" | Keep only the remainder modulo k |
| "a number made of the digit 1 repeated" | Build the remainder one digit at a time |
| "total ways minus the bad ways", with a modulus | Subtract, then fix a possible negative result |
| a formula with a division, "modulo a prime" | Modular inverse |
| "each item needs its one parent built first", "count the orders" | `n!` divided by all subtree sizes, with one modular inverse (P8) |
| "find x such that a * x leaves remainder 1" | Modular inverse |
| "leaves remainder r1 when divided by m1, r2 when divided by m2" | Chinese remainder theorem |
| "events repeat every m1 and m2 days, starting on different days, when do they first meet" | Chinese remainder theorem (with the same start day, it is only the least common multiple) |
| "rotate k times", "after k seconds", on a cycle of length n, with huge k | Use `k % n` |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "maximize the value, then return it modulo 10^9 + 7" | A [greedy](../06-recursion-backtracking-greedy/06-greedy-foundations.md) or [DP](../09-dynamic-programming/01-dp-from-zero.md) argument on the true values, and reduce only at the end | Remainders lose the order. A bigger number can have a smaller remainder. |
| "count the subarrays whose sum is divisible by k" | [Prefix sums](../05-core-patterns/06-prefix-sums.md) with a table of remainders | The remainder is only the key. The real work is matching two prefixes. |
| A recurrence such as Fibonacci with n up to 10^18 | [Matrix exponentiation](05-matrix-exponentiation.md) | Several values depend on each other, so one number is not enough. |
| "number of ways to choose" | [Combinatorics](04-combinatorics.md) | The modulus is a detail. First you need the counting formula. |
| "find the exponent x with a^x = b (mod m)" | [Advanced number theory](12-advanced-number-theory.md) | The unknown is the exponent. Fast power only computes a known one. |
| "greatest common divisor", "least common multiple" | [Number basics](01-number-basics.md) | You need Euclid's method, not a fixed modulus. |
| "find all primes up to n" | [Primes and the sieve](02-primes-and-sieve.md) | The question is about divisors of many numbers. |

The words "modulo 10^9 + 7" alone do not tell you the algorithm. They only say that the answer is big. Most such problems are really [counting DP](../09-dynamic-programming/14-counting-and-probability-dp.md) or [combinatorics](04-combinatorics.md).

## 1. The idea in plain English

Think of a clock. It is 10 o'clock and you add 5 hours. The clock shows 3, not 15. The clock keeps only the remainder after dividing by 12.

You already use remainders in another way. What is the last digit of `47 * 36 + 25`? You do not need the full number. Use only the last digits:

```text
full:         47 * 36 + 25 = 1717    last digit 7
last digits:   7 *  6 +  5 =   47    last digit 7
```

The last digit is the remainder modulo 10. The small calculation gives the same remainder as the big one. This is the whole idea: **throw away multiples of m early, and the numbers stay small.**

Some words used in this chapter:

| Word | Meaning | Example |
|---|---|---|
| Modulus `m` | The number you divide by | 12 on a clock |
| Residue | A remainder from `0` to `m - 1` | `15 mod 12` is `3` |
| `a = b (mod m)` | Same remainder. In other words, `m` divides `a - b` | `15 = 3 (mod 12)` |
| Prime | A number above 1 whose only divisors are 1 and itself | 2, 3, 5, 7 |
| `gcd(a, b)` | The greatest common divisor | `gcd(12, 18) = 6` |
| Coprime | Two numbers whose gcd is 1 | 8 and 15 |

## 2. Why 1,000,000,007

The number of subsets of 100 items is `2^100`. It has 31 digits. A `long long` holds about 19 digits. So the problem asks for the answer **modulo** some number, which means "return only the remainder". Then every language can solve it with normal integers.

The usual modulus is `M = 1,000,000,007` (written `1e9 + 7`). It is chosen for these reasons.

| Property | Why it helps |
|---|---|
| It is **prime** | Every value from `1` to `M - 1` has an inverse, so you can divide ([section 6](#6-modular-inverse)). |
| It is less than the `int` limit, 2,147,483,647 | A residue fits in `int`. |
| `(M - 1) + (M - 1) = 2,000,000,012` | The sum of **two** residues still fits in `int`. Three may not. |
| `(M - 1) * (M - 1)` is about `10^18` | The product of two residues fits in `long long`, whose limit is about `9.2 * 10^18`. |
| It is large | Two different true answers rarely share a remainder, so a wrong program is unlikely to pass by luck. |

Another common modulus is `998,244,353`. It is also prime. Its special form, `119 * 2^23 + 1`, is useful for [FFT and NTT](10-fft-and-ntt.md). Always copy the modulus from the problem. Some problems use one that is not prime, and then division needs more care.

## 3. Add, subtract, multiply

Take `m = 7`, `a = 12`, `b = 10`. Their residues are `5` and `3`.

| Operation | Full calculation | With residues |
|---|---|---|
| Add | `(12 + 10) % 7 = 22 % 7 = 1` | `(5 + 3) % 7 = 1` |
| Multiply | `(12 * 10) % 7 = 120 % 7 = 1` | `(5 * 3) % 7 = 1` |
| Subtract (`b - a`) | `10 - 12 = -2`, which is residue `5` | `(3 - 5 + 7) % 7 = 5` |

The rules, for non-negative `a` and `b`:

```text
(a + b) % m = ((a % m) + (b % m)) % m
(a * b) % m = ((a % m) * (b % m)) % m
(a - b) mod m = ((a % m) - (b % m) + m) % m
```

**Why they work.** Write `a = q1 * m + r1` and `b = q2 * m + r2`. Then `a * b = (q1 * q2 * m + q1 * r2 + q2 * r1) * m + r1 * r2`. The first part is a multiple of `m`, so it does not change the remainder. Only `r1 * r2` matters. The proofs for `+` and `-` are shorter versions of this.

Two operations are **not** on the list:

- **Division.** `12 / 2 = 6`. But `12 % 7 = 5`, and `5 / 2` is not 6. See [section 7](#7-modular-division).
- **Exponents.** `2^7 = 128`, and `128 % 7 = 2`. If you reduce the exponent, you get `2^(7 % 7) = 2^0 = 1`. That is wrong.

Here are the safe helpers. For a modulus above about `3 * 10^9`, the product of two residues can pass the `long long` limit. Then multiply in `__int128`, a 128-bit integer type that GCC and Clang offer.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Any value, also a negative one, to the range [0, m). Needs m >= 1.
long long normalize(long long a, long long m) {
    a %= m;
    return a < 0 ? a + m : a;
}

// The three helpers below need a and b already in [0, m).
long long addMod(long long a, long long b, long long m) {
    return (a + b) % m;  // safe while m <= 4 * 10^18
}

long long subMod(long long a, long long b, long long m) {
    return (a - b + m) % m;  // + m keeps the value from going below zero
}

long long mulMod(long long a, long long b, long long m) {
    return (long long)((__int128)a * b % m);  // the product never overflows 128 bits
}

int main() {
    assert(addMod(5, 3, 7) == 1);
    assert(subMod(3, 5, 7) == 5);
    assert(mulMod(5, 3, 7) == 1);
    assert(normalize(-2, 7) == 5);
    assert(normalize(-14, 7) == 0);  // an exact multiple must give 0, not 7
    assert(normalize(5, 1) == 0);    // everything is 0 modulo 1
    long long big = 1000000000000000000LL;
    assert(mulMod(big - 1, big - 1, big) == 1);  // (-1) * (-1) = 1
    cout << "All tests passed\n";
}
```

In most problems `m` is about `10^9`, so plain `a * b % m` in `long long` is enough.

## 4. Negative results

In mathematics, `-7 mod 5` is `3`, because `-7 = -2 * 5 + 3`. In C++, `-7 % 5` is `-2`.

The reason is that C++ division rounds toward zero. `-7 / 5` is `-1`, and the remainder is what is left: `-7 - (-1 * 5) = -2`. So the result of `%` has the sign of the **left** number.

| Expression | `/` in C++ | `%` in C++ | Residue you want |
|---|---|---|---|
| `7 % 5` | 1 | 2 | 2 |
| `-7 % 5` | -1 | -2 | 3 |
| `-10 % 5` | -2 | 0 | 0 |

The fix, for `m > 0`:

```cpp snippet
long long r = ((a % m) + m) % m;  // a % m is in (-m, m), so adding m makes it positive
```

Negative values appear in three places: after a subtraction of residues, when the input has negative numbers, and in a circular index such as `(i - k) % n`.

## 5. Fast power

You want `3^13`. The slow way multiplies by 3 thirteen times. With an exponent of `10^15`, that is far too slow.

**Square instead.** Each squaring doubles the exponent: `3^1`, `3^2`, `3^4`, `3^8`. Now write 13 in binary. Its bits tell you which of these powers to multiply.

```text
13 in binary:     1       1       0       1
power of 3:      3^8     3^4     3^2     3^1
value:          6561      81       9       3
use it?          yes     yes      no     yes

3^13 = 6561 * 81 * 3 = 1594323          because 8 + 4 + 1 = 13
```

The loop reads the bits from the right, one at a time:

1. If the lowest bit of the exponent is 1, multiply `result` by `base`.
2. Square `base`.
3. Drop the lowest bit of the exponent.

In C++, `exp & 1` reads the lowest bit, and `exp >>= 1` drops it.

**Why it is correct.** The value `result * base^exp` never changes. If `exp` is even, `base^exp` equals `(base * base)^(exp / 2)`. If `exp` is odd, you first move one `base` into `result`, and the rest is even. At the end `exp` is 0, so `result` alone is the answer.

An exponent of `10^18` has 60 bits, so the loop runs only 60 times. The code and a dry run are in P1. The recursive form of the same idea is in [Recursion from zero](../06-recursion-backtracking-greedy/01-recursion-from-zero.md). The same loop also works when `base` is a [matrix](05-matrix-exponentiation.md).

## 6. Modular inverse

Normal division by 3 is the same as multiplication by `1/3`, because `3 * 1/3 = 1`. With remainders there are no fractions. But there can be a whole number that does the same job.

The **inverse** of `a` modulo `m` is a number `x` with `a * x = 1 (mod m)`. Here are all the inverses modulo 7:

```text
a          1    2    3    4    5    6
inverse    1    4    5    2    3    6
a * inv    1    8   15    8   15   36
% 7        1    1    1    1    1    1
```

Modulo 6, the number 2 has no inverse. `2 * x` is always even, so its remainder modulo 6 is 0, 2 or 4. It is never 1.

### When does the inverse exist?

**It exists exactly when `gcd(a, m) = 1`.**

- **If the inverse exists, the gcd is 1.** `a * x = 1 (mod m)` means `a * x - k * m = 1` for some whole number `k`. A number that divides both `a` and `m` also divides the left side. So it divides 1.
- **If the gcd is 1, the inverse exists.** Extended Euclid (below) finds whole numbers `x` and `y` with `a * x + m * y = gcd(a, m) = 1`. Modulo `m`, the term `m * y` disappears, so `a * x = 1`.

When `m` is prime, every `a` from 1 to `m - 1` is coprime with `m`. So every non-zero residue has an inverse.

### Method 1: Fermat's little theorem (prime modulus)

**If `p` is prime and does not divide `a`, then `a^(p-1) = 1 (mod p)`.** Split off one `a`: `a * a^(p-2) = 1`. So:

```text
inverse of a = a^(p-2) mod p
```

For `a = 3` and `p = 7`: `3^5 = 243`, and `243 % 7 = 5`. The table above agrees.

**Why the theorem is true.** Here `n!` (n factorial) means `1 * 2 * ... * n`. Multiply `1, 2, ..., 6` by 3 and reduce modulo 7:

```text
k            1    2    3    4    5    6
3 * k % 7    3    6    2    5    1    4
```

The results are the same six numbers in a new order. This always happens. No result is 0, because `p` divides neither `a` nor `k`. No result appears twice: if `a * i = a * j (mod p)`, then `p` divides `a * (i - j)`, so `p` divides `i - j`, so `i = j`. Now multiply each row together. The top gives `(p-1)!`. The bottom gives `a^(p-1) * (p-1)!`. They are equal modulo `p`, so `p` divides `(a^(p-1) - 1) * (p-1)!`. The prime `p` does not divide `(p-1)!`. So it divides `a^(p-1) - 1`.

**Shrinking an exponent.** Take `3^100 mod 7`. Because `3^6 = 1 (mod 7)`, every block of 6 threes can be removed. `100 % 6 = 4`, so `3^100 = 3^4 = 81 = 4 (mod 7)`. In general, if the prime `p` does not divide `a`, then `a^e = a^(e % (p-1)) (mod p)`. The exponent is reduced modulo `p - 1`, not modulo `p`.

### Method 2: extended Euclid (any modulus)

Euclid's method finds a gcd by taking remainders again and again (see [Number basics](01-number-basics.md)). The extended form also remembers, for each remainder `r`, a number `s` with:

```text
r = s * a   (mod m)
```

It starts with two easy pairs: `r = m, s = 0` and `r = a, s = 1`. Each step computes `q = oldR / r`. The new remainder is `oldR - q * r`, and the new `s` is `oldS - q * s`. Doing the same subtraction on both keeps the rule true. When the remainder becomes 0, the pair before it holds `gcd(a, m)` and its `s`. If the gcd is 1, then `1 = s * a`, so `s` is the inverse.

Find the inverse of `a = 7` modulo `m = 26`. Note that 26 is not prime.

| Step | q | Remainder r | s | Check: `7 * s` mod 26 |
|---|---|---|---|---|
| start | | 26 | 0 | 0 |
| start | | 7 | 1 | 7 |
| 1 | 3 | 26 - 3 * 7 = 5 | 0 - 3 * 1 = -3 | 5 |
| 2 | 1 | 7 - 1 * 5 = 2 | 1 - 1 * (-3) = 4 | 2 |
| 3 | 2 | 5 - 2 * 2 = 1 | -3 - 2 * 4 = -11 | 1 |
| 4 | 2 | 2 - 2 * 1 = 0 | 4 - 2 * (-11) = 26 | 0 |

The gcd is 1 and its `s` is `-11`. Add 26 to make it positive: the inverse is **15**. Check: `7 * 15 = 105 = 4 * 26 + 1`.

### Which method?

| | Fermat | Extended Euclid |
|---|---|---|
| Works when | `m` is prime and does not divide `a` | `gcd(a, m) = 1`, any `m` |
| Time | O(log m) | O(log m) |
| Code | Reuses fast power | A short loop |
| Tells you "no inverse" | No. It returns a wrong number silently | Yes, the gcd is not 1 |

With the modulus `1e9 + 7`, most people use Fermat, because fast power is already written. Both are solved in full in P6.

## 7. Modular division

To compute `a / b` modulo `m`, multiply by the inverse of `b`:

```text
(a / b) mod m = (a mod m) * inverse(b) mod m
```

Example: `12 / 4 = 3`. Modulo 7, the residue of 12 is 5, and the inverse of 4 is 2. Then `5 * 2 = 10`, and `10 % 7 = 3`. Correct.

This needs two facts:

- **The true division is exact.** In `12 / 4` it is. The result then matches the true quotient modulo `m`. This is the normal case in counting formulas such as `n! / (k! * (n-k)!)`.
- **`gcd(b, m) = 1`.** Otherwise no inverse exists, and the residues have lost information. For example, `6 / 2 = 3`, but modulo 4 the equation `2 * x = 6` has two solutions, `x = 1` and `x = 3`.

With a prime modulus `p`, the only bad `b` is a multiple of `p`. Each inverse costs O(log p) time, so avoid computing the same one again and again. [Combinatorics](04-combinatorics.md) shows this with factorials.

## 8. Chinese remainder theorem

Some soldiers stand in rows of 3, and 2 are left over. In rows of 5, 3 are left over. In rows of 7, 2 are left over. How many soldiers are there?

```text
x = 2 (mod 3)
x = 3 (mod 5)
x = 2 (mod 7)        answer: 23, then 128, 233, ... (every 3 * 5 * 7 = 105)
```

**The theorem.** Suppose the moduli are **pairwise coprime** (every two of them have gcd 1), and `M` is their product. Then, for any choice of remainders, exactly one `x` from `0` to `M - 1` obeys all the rules.

Here is every number from 0 to 14, placed by its remainders modulo 3 and modulo 5. Each cell gets exactly one number.

```text
              x % 5 =   0    1    2    3    4
x % 3 = 0               0    6   12    3    9
x % 3 = 1              10    1    7   13    4
x % 3 = 2               5   11    2    8   14
```

**Why.** Say two numbers `x` and `y` below `M` have the same remainders. Then every modulus divides `x - y`. The moduli are pairwise coprime, so `M` divides `x - y`. Both are below `M`, so `x = y`. This gives "at most one". There are `M` numbers and exactly `M` possible lists of remainders. No two numbers share a list, so every list is used once. This gives "at least one".

### How to build the answer: merge two rules at a time

Take `x = r (mod m)` and a new rule `x = r2 (mod m2)`.

1. Every solution of the first rule is `x = r + m * t`.
2. Put it into the second rule: `m * t = r2 - r (mod m2)`.
3. Solve for `t` with the inverse: `t = (r2 - r) * inverse(m) mod m2`.
4. The two rules become one rule: `x = r + m * t (mod m * m2)`.

On the soldiers:

| Rule added | Equation for t | t | New x | New modulus |
|---|---|---|---|---|
| `2 (mod 3)` | (first rule) | | 2 | 3 |
| `3 (mod 5)` | `3t = 3 - 2 = 1 (mod 5)`, inverse of 3 is 2 | 2 | 2 + 3 * 2 = 8 | 15 |
| `2 (mod 7)` | `15t = 2 - 8 = -6 (mod 7)`, so `t = 1` | 1 | 8 + 15 * 1 = 23 | 105 |

### Moduli that share a factor

The **least common multiple** (lcm) of two numbers is the smallest positive number that both divide. For 4 and 6 it is 12.

Let `g = gcd(m, m2)`. The left side of `m * t = r2 - r (mod m2)` is always a multiple of `g` modulo `m2`. So a solution exists **only if** `g` divides `r2 - r`. It also exists **if** `g` divides it: divide everything by `g`. Then `m / g` and `m2 / g` are coprime, so the inverse exists: `t = ((r2 - r) / g) * inverse(m / g) mod (m2 / g)`. The new `x` is still `r + m * t`. The combined modulus is the lcm, `m / g * m2`.

For example, `x = 1 (mod 4)` and `x = 2 (mod 6)` is impossible. The first rule says `x` is odd, and the second says `x` is even.

CRT applies when you have several remainder rules, or when you compute an answer modulo several coprime numbers and then combine them. For example, `1337 = 7 * 191`. The code is P7.

## 9. Solved problems

### P1. Fast modular exponentiation (Classic, Easy)

**Problem:** Compute `base^exp mod m`. Here `exp` is from 0 to about `10^18`, and `m` is from 1 to `3 * 10^9`.

**Example:** `base = 3`, `exp = 13`, `m = 100` gives `23`, because `3^13 = 1594323`.

**Pattern:** Modular arithmetic

**How to recognize it:** A power with a huge exponent, and only a remainder is asked.

**Brute force:** Multiply `exp` times. That is O(exp), which is hopeless for `10^18`.

**Key idea:** Square the base at each step, and multiply it into the result when the current bit of the exponent is 1 ([section 5](#5-fast-power)).

**Dry run:** `base = 3`, `exp = 13`, `m = 100`.

| Step | exp in binary | Lowest bit | result after | base after squaring (mod 100) | exp after |
|---|---|---|---|---|---|
| start | 1101 | | 1 | 3 | 13 |
| 1 | 1101 | 1 | 1 * 3 = 3 | 9 | 6 |
| 2 | 110 | 0 | 3 | 81 | 3 |
| 3 | 11 | 1 | 3 * 81 = 243, so 43 | 6561, so 61 | 1 |
| 4 | 1 | 1 | 43 * 61 = 2623, so 23 | 3721, so 21 | 0 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// base^exp mod m. Needs exp >= 0 and 1 <= m <= 3 * 10^9.
long long powMod(long long base, long long exp, long long m) {
    base %= m;
    if (base < 0) base += m;
    long long result = 1 % m;  // 1 % 1 is 0, which matters when m == 1
    while (exp > 0) {
        if (exp & 1) result = result * base % m;  // this bit is part of the exponent
        base = base * base % m;                   // the power that the next bit stands for
        exp >>= 1;
    }
    return result;
}

int main() {
    assert(powMod(3, 13, 100) == 23);
    assert(powMod(2, 10, 1000000007) == 1024);
    assert(powMod(5, 0, 7) == 1);   // empty product
    assert(powMod(5, 0, 1) == 0);   // everything is 0 modulo 1
    assert(powMod(-2, 3, 7) == 6);  // -8 = 6 (mod 7)
    assert(powMod(2, 1000000006, 1000000007) == 1);        // Fermat
    assert(powMod(2, 1000000000000000000LL, 3) == 1);      // 2 = -1, and the exponent is even
    for (long long m = 1; m <= 20; m++) {
        for (long long base = 0; base <= 20; base++) {
            long long slow = 1 % m;
            for (long long exp = 0; exp <= 20; exp++) {
                assert(powMod(base, exp, m) == slow);
                slow = slow * base % m;
            }
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(log exp) time, because each step removes one bit. O(1) space.

**Edge cases:** `exp = 0`; `m = 1`; a negative base; a base much larger than `m`.

**Follow-up:** "What if `m` is up to `10^18`?" The loop stays the same. Do both multiplications in `__int128`.

### P2. Count Good Numbers ([LeetCode 1922](https://leetcode.com/problems/count-good-numbers/), Medium)

**Problem:** A digit string is good if every even index (counting from 0) holds an even digit, and every odd index holds a prime digit (2, 3, 5 or 7). Count the good strings of length `n` (1 to `10^15`), modulo `10^9 + 7`. Leading zeros are allowed.

**Example:** `n = 4` gives `400`.

```text
index      0      1      2      3
choices    5      4      5      4        5 * 4 * 5 * 4 = 400
```

**Pattern:** Modular arithmetic

**How to recognize it:** "Count", "modulo 10^9 + 7" and `n` up to `10^15`. The positions do not affect each other, so you multiply the choices. A limit of `10^15` rules out any loop over the positions.

**Brute force:** Try all `10^n` strings. Even one multiplication per position is O(n), too slow for `10^15`.

**Key idea:** There are `(n + 1) / 2` even indexes with 5 choices each, and `n / 2` odd indexes with 4 choices each. The answer is two fast powers.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    static constexpr long long MOD = 1000000007;

    long long powMod(long long base, long long exp) {  // exp must be long long here
        long long result = 1;
        while (exp > 0) {
            if (exp & 1) result = result * base % MOD;
            base = base * base % MOD;
            exp >>= 1;
        }
        return result;
    }

public:
    int countGoodNumbers(long long n) {
        long long evenIndexes = (n + 1) / 2;  // indexes 0, 2, 4, ... : one more when n is odd
        long long oddIndexes = n / 2;
        return (int)(powMod(5, evenIndexes) * powMod(4, oddIndexes) % MOD);
    }
};

int bruteForce(int n) {
    int limit = 1, count = 0;
    for (int i = 0; i < n; i++) limit *= 10;
    for (int value = 0; value < limit; value++) {
        string s = to_string(value);
        s = string(n - s.size(), '0') + s;  // keep the leading zeros
        bool good = true;
        for (int i = 0; i < n; i++) {
            string allowed = (i % 2 == 0) ? "02468" : "2357";
            if (allowed.find(s[i]) == string::npos) good = false;
        }
        count += good;
    }
    return count;
}

int main() {
    Solution solution;
    assert(solution.countGoodNumbers(1) == 5);
    assert(solution.countGoodNumbers(4) == 400);
    assert(solution.countGoodNumbers(50) == 564908303);
    for (int n = 1; n <= 5; n++) assert(solution.countGoodNumbers(n) == bruteForce(n));
    long long n = 999999999999998LL;  // two more positions multiply the count by 5 * 4
    assert(solution.countGoodNumbers(n + 2) == solution.countGoodNumbers(n) * 20LL % 1000000007);
    cout << "All tests passed\n";
}
```

**Complexity:** O(log n) time, from two fast powers. O(1) space.

**Edge cases:** `n = 1`; an odd `n`; passing `10^15` into an `int` parameter, which silently changes the value.

**Follow-up:** "Can you use one fast power?" Yes. It is `20^(n/2)`, times 5 when `n` is odd.

### P3. Count Collisions of Monkeys on a Polygon ([LeetCode 2550](https://leetcode.com/problems/count-collisions-of-monkeys-on-a-polygon/), Medium)

**Problem:** A regular polygon has `n` corners (3 to `10^9`), with one monkey on each. All monkeys move at the same time to a neighbor corner. A collision means that two monkeys land on the same corner, or cross on an edge. Count the ways to move with at least one collision, modulo `10^9 + 7`.

**Example:** `n = 3` gives `6`. There are `2 * 2 * 2 = 8` ways. Only "all clockwise" and "all counterclockwise" are safe.

**Pattern:** Modular arithmetic

**How to recognize it:** "At least one" suggests counting the total and subtracting the opposite. `n` up to `10^9` and a modulus point to fast power.

**Brute force:** Simulate all `2^n` ways and check each one in O(n). That is O(n * 2^n), hopeless for `n` up to `10^9`.

**Key idea:** The answer is `2^n - 2`. There is no collision **exactly when** all monkeys move the same way:

- If all move the same way, the whole group rotates. Everyone lands on a different corner, and no two cross.
- If the directions are mixed, then somewhere on the circle a clockwise monkey has a counterclockwise monkey as its next clockwise neighbor. These two cross on the edge between them.

The trap is in the subtraction. The value `2^n mod M` can be smaller than 2, so add `M` before the final `%`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int monkeyMove(int n) {
        const long long MOD = 1000000007;
        long long result = 1, base = 2;
        for (int exp = n; exp > 0; exp >>= 1) {
            if (exp & 1) result = result * base % MOD;
            base = base * base % MOD;
        }
        return (int)((result - 2 + MOD) % MOD);  // result may be 0 or 1
    }
};

int main() {
    Solution solution;
    assert(solution.monkeyMove(3) == 6);
    assert(solution.monkeyMove(4) == 14);
    // 2^(M-1) = 1 by Fermat, so 2^1000000000 is the inverse of 2^6 = 64, which is 140625001.
    assert(solution.monkeyMove(1000000000) == 140624999);
    // Here 2^n mod M is exactly 1. n is (M-1)/2, and some x has x * x = 2 (mod M),
    // so 2^((M-1)/2) = x^(M-1) = 1 by Fermat.
    assert(solution.monkeyMove(500000003) == 1000000006);
    cout << "All tests passed\n";
}
```

**Complexity:** O(log n) time. O(1) space.

**Edge cases:** the largest `n`; a power whose remainder is below 2.

### P4. Smallest Integer Divisible by K ([LeetCode 1015](https://leetcode.com/problems/smallest-integer-divisible-by-k/), Medium)

**Problem:** Given `k` (1 to `10^5`), find the length of the smallest positive number that is written only with the digit 1 and is divisible by `k`. Return -1 if there is none.

**Example:** `k = 7` gives `6`, because `111111 = 7 * 15873`, and no shorter one works.

**Pattern:** Modular arithmetic, Pigeonhole principle

**How to recognize it:** The number can be extremely long, so you cannot store it. You only ask about divisibility by `k`. The number grows by a fixed rule: `next = current * 10 + 1`.

**Brute force:** Build 1, 11, 111 and test each. A `long long` overflows after 19 digits. Big-integer arithmetic works but is slow.

**Key idea:** Keep only the remainder: `r = (r * 10 + 1) % k`. Stop after `k` steps. The next remainder depends only on the current one, and there are `k` possible remainders. If none of the first `k` is 0, they use at most `k - 1` values, so one repeats (the **pigeonhole principle**). From there the same non-zero remainders cycle forever.

**Dry run:** `k = 7`.

| Length | Number (not stored) | `r * 10 + 1` | New r |
|---|---|---|---|
| 1 | 1 | 1 | 1 |
| 2 | 11 | 11 | 4 |
| 3 | 111 | 41 | 6 |
| 4 | 1111 | 61 | 5 |
| 5 | 11111 | 51 | 2 |
| 6 | 111111 | 21 | 0 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int smallestRepunitDivByK(int k) {
        int remainder = 0;
        for (int length = 1; length <= k; length++) {  // after k steps it can only cycle
            remainder = (remainder * 10 + 1) % k;      // below 10^6, so int is enough
            if (remainder == 0) return length;
        }
        return -1;
    }
};

int main() {
    Solution solution;
    assert(solution.smallestRepunitDivByK(7) == 6);
    assert(solution.smallestRepunitDivByK(1) == 1);       // 1 itself
    assert(solution.smallestRepunitDivByK(2) == -1);      // the number always ends in 1
    assert(solution.smallestRepunitDivByK(10) == -1);
    assert(solution.smallestRepunitDivByK(3) == 3);       // 111 = 3 * 37
    assert(solution.smallestRepunitDivByK(41) == 5);      // 11111 = 41 * 271
    assert(solution.smallestRepunitDivByK(99999) == 45);  // far more digits than long long holds
    cout << "All tests passed\n";
}
```

**Complexity:** O(k) time, because the loop runs at most `k` times. O(1) space.

**Edge cases:** `k = 1`; `k` even or a multiple of 5.

**Follow-up:** "For which `k` is the answer -1?" Exactly when `k` is divisible by 2 or 5. If it is, no number ending in 1 is divisible by `k`. If it is not, suppose no remainder among the first `k` lengths is 0. Then two lengths `i < j` share a remainder. Their difference is `j - i` ones followed by `i` zeros, and `k` divides it. Since `gcd(k, 10) = 1`, `k` divides the `j - i` ones. That is a shorter length with remainder 0, a contradiction.

### P5. Super Pow ([LeetCode 372](https://leetcode.com/problems/super-pow/), Medium)

**Problem:** Compute `a^b mod 1337`. Here `a` is from 1 to `2^31 - 1`, and the positive exponent `b` is given as an array of up to 2000 digits, without leading zeros.

**Example:** `a = 2`, `b = [1, 2, 3]` means `2^123`. The result is `1191`.

**Pattern:** Modular arithmetic

**How to recognize it:** The exponent is far too large for any integer type, so it comes as digits. Only a remainder is asked.

**Brute force:** Multiply `a` by itself `b` times. `b` can have 2000 digits, so this never ends.

**Key idea:** Read the exponent from left to right. When you append a digit `d` to an exponent `e`, the new exponent is `10 * e + d`. And:

```text
a^(10 * e + d) = (a^e)^10 * a^d
```

So the new result is `result^10 * a^d`. You never build the exponent itself.

**Dry run:** `a = 2`, `b = [1, 2, 3]`, all modulo 1337.

| Digit | Old result^10 | a^digit | New result | Exponent so far |
|---|---|---|---|---|
| 1 | 1 | 2 | 2 | 1 |
| 2 | 2^10 = 1024 | 4 | 4096, so 85 | 12 |
| 3 | 85^10, so 316 | 8 | 2528, so 1191 | 123 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    static constexpr int MOD = 1337;

    int powMod(int base, int exp) {
        int result = 1;
        base %= MOD;  // a can be about 2 * 10^9, so reduce before the first product
        while (exp > 0) {
            if (exp & 1) result = result * base % MOD;  // below 1337^2, so int is enough
            base = base * base % MOD;
            exp >>= 1;
        }
        return result;
    }

public:
    int superPow(int a, vector<int>& b) {
        int result = 1;  // a^0
        for (int digit : b) result = powMod(result, 10) * powMod(a, digit) % MOD;
        return result;
    }
};

int main() {
    Solution solution;
    auto run = [&](int a, vector<int> b) { return solution.superPow(a, b); };
    assert(run(2, {3}) == 8);
    assert(run(2, {1, 0}) == 1024);
    assert(run(2, {1, 2, 3}) == 1191);
    assert(run(1337, {5}) == 0);          // a is a multiple of the modulus
    assert(run(2147483647, {1}) == 932);  // largest a
    assert(run(7, {1, 1, 4, 0}) == 574);  // 0 mod 7 and 1 mod 191, so not 7^0 = 1
    cout << "All tests passed\n";
}
```

**Complexity:** O(L) time for `L` digits, because each digit costs two fast powers with an exponent of at most 10. O(1) extra space.

**Edge cases:** `a` larger than 1337; `a` that shares a factor with 1337 (note that `1337 = 7 * 191`).

**Follow-up:** "Can you reduce the exponent instead?" Yes, with care. **Euler's theorem** says `a^phi(m) = 1 (mod m)` when `gcd(a, m) = 1`. Here `phi(m)` counts the numbers from 1 to `m` that are coprime with `m`, and `phi(1337) = 6 * 190 = 1140`. For `a = 7` the condition fails: exponent 1140 would become 0 and give 1, but the true value is 574. Because 1337 has no repeated prime factor, the exponent `(b mod 1140) + 1140` is safe for every `a`. Check it modulo `p = 7` and `p = 191`. If `p` divides `a`, both the old and the new power are 0, because both exponents are at least 1. If not, Fermat applies, and `p - 1` divides 1140. [Primes and the sieve](02-primes-and-sieve.md) covers `phi`.

### P6. Modular inverse (Classic, Medium)

**Problem:** Given `a` and `m` (`2 <= m <= 10^18`), return the `x` from 1 to `m - 1` with `a * x = 1 (mod m)`, or -1 if there is none.

**Example:** `a = 7`, `m = 26` gives `15`. `a = 2`, `m = 6` gives `-1`.

**Pattern:** Modular arithmetic

**How to recognize it:** A formula under a modulus needs a division, or the problem asks which multiplier turns `a` into remainder 1.

**Brute force:** Try every `x` from 1 to `m - 1`. That is O(m), too slow for `m = 10^9`.

**Key idea:** Use extended Euclid for any modulus ([section 6](#6-modular-inverse) traces `a = 7`, `m = 26`). Use `a^(m-2)` only when `m` is prime.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Extended Euclid. Any m from 2 to 10^18. Returns -1 when there is no inverse.
long long inverseEuclid(long long a, long long m) {
    long long oldR = m, r = (a % m + m) % m;
    long long oldS = 0, s = 1;  // always: oldR = oldS * a and r = s * a (mod m)
    while (r != 0) {
        long long q = oldR / r;
        oldR -= q * r;
        swap(oldR, r);
        oldS -= q * s;
        swap(oldS, s);
    }
    if (oldR != 1) return -1;  // oldR is gcd(a, m)
    return oldS < 0 ? oldS + m : oldS;
}

// Fermat. p must be a prime up to 3 * 10^9.
long long inverseFermat(long long a, long long p) {
    long long base = (a % p + p) % p;
    if (base == 0) return -1;
    long long result = 1;
    for (long long exp = p - 2; exp > 0; exp >>= 1) {
        if (exp & 1) result = result * base % p;
        base = base * base % p;
    }
    return result;
}

// Inverses of 1..n at once in O(n). p must be prime, p <= 3 * 10^9, 1 <= n < p.
vector<long long> inversesUpTo(int n, long long p) {
    vector<long long> inv(n + 1, 1);  // inv[0] is unused
    for (int i = 2; i <= n; i++) inv[i] = (p - (p / i) * inv[p % i] % p) % p;
    return inv;
}

int main() {
    assert(inverseEuclid(7, 26) == 15);
    assert(inverseEuclid(2, 6) == -1);
    assert(inverseEuclid(0, 7) == -1);
    assert(inverseEuclid(1, 2) == 1);
    assert(inverseEuclid(-3, 7) == 2);  // -3 = 4, and 4 * 2 = 8 = 1
    long long odd = 999999999999999999LL;
    assert(inverseEuclid(2, odd) == 500000000000000000LL);  // 2 * x = odd + 1

    const long long MOD = 1000000007;
    assert(inverseFermat(2, MOD) == 500000004);
    assert(inverseFermat(64, MOD) == 140625001);
    assert(720 * inverseFermat(6, MOD) % MOD == 120);  // 720 / 6

    for (long long m = 2; m <= 60; m++) {
        for (long long a = 0; a < m; a++) {
            long long expected = -1;
            for (long long x = 1; x < m; x++) {
                if (a * x % m == 1) expected = x;
            }
            assert(inverseEuclid(a, m) == expected);
        }
    }
    vector<long long> expectedMod7 = {1, 1, 4, 5, 2, 3, 6};
    assert(inversesUpTo(6, 7) == expectedMod7);
    vector<long long> inv = inversesUpTo(1000, MOD);
    for (int i = 1; i <= 1000; i++) assert(inv[i] == inverseFermat(i, MOD));
    cout << "All tests passed\n";
}
```

**Complexity:** both single inverses take O(log m) time and O(1) space. `inversesUpTo` takes O(n) time and space.

**Edge cases:** `a = 0`; `a` negative or larger than `m`; `a` and `m` sharing a factor.

**Follow-up:** "You need the inverses of all numbers from 1 to `n`." Write `p = q * i + r`, with `q = p / i` and `r = p % i`. So `q * i + r = 0 (mod p)`. Multiply by `inv(i) * inv(r)`: `q * inv(r) + inv(i) = 0`. So `inv(i) = -q * inv(r)`, and `r < i` is already known. This is `inversesUpTo`.

### P7. Chinese remainder theorem (Classic, Hard)

**Problem:** Given remainders `r[i]` and moduli `m[i] >= 1`, find the smallest `x >= 0` with `x = r[i] (mod m[i])` for every `i`, or return -1. The moduli may share factors. Their least common multiple is at most `10^18`.

**Example:** `x = 3 (mod 4)` and `x = 5 (mod 6)` gives `11`, because `11 % 4 = 3` and `11 % 6 = 5`.

**Pattern:** Modular arithmetic

**How to recognize it:** Several "leaves remainder" rules about **one** unknown number, or several cycles that must line up.

**Brute force:** Test `x = 0, 1, 2, ...` against all rules. It may need as many steps as the least common multiple, here `10^18`.

**Key idea:** Merge the rules one at a time ([section 8](#8-chinese-remainder-theorem)). Keep `x` and `M`, which mean "all rules so far say `x (mod M)`".

**Dry run:** the rules `3 (mod 4)` and `5 (mod 6)`.

| Rule | g = gcd(M, m) | r - x | Reduced equation | t | New x | New M |
|---|---|---|---|---|---|---|
| start | | | | | 0 | 1 |
| 3 (mod 4) | 1 | 3 | `1t = 3 (mod 4)` | 3 | 3 | 4 |
| 5 (mod 6) | 2 | 2 | `2t = 1 (mod 3)` | 2 | 3 + 4 * 2 = 11 | 4 * 3 = 12 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Returns {g, s} with g = gcd(a, m) and a * s = g (mod m). Needs a >= 0 and m >= 1.
pair<long long, long long> extendedGcd(long long a, long long m) {
    long long oldR = m, r = a, oldS = 0, s = 1;
    while (r != 0) {
        long long q = oldR / r;
        oldR -= q * r;
        swap(oldR, r);
        oldS -= q * s;
        swap(oldS, s);
    }
    return {oldR, oldS};
}

// Smallest x >= 0 that obeys every rule, or -1. The lcm of the moduli must be <= 10^18.
long long chineseRemainder(const vector<long long>& remainders, const vector<long long>& moduli) {
    long long x = 0, M = 1;  // "x = 0 (mod 1)" is true for every number
    for (int i = 0; i < (int)moduli.size(); i++) {
        long long m = moduli[i];
        long long r = (remainders[i] % m + m) % m;
        auto [g, s] = extendedGcd(M % m, m);
        long long diff = r - x;
        if (diff % g != 0) return -1;  // the two rules contradict each other
        long long reduced = m / g;
        long long t = (long long)((__int128)(diff / g) * s % reduced);  // s inverts M/g
        if (t < 0) t += reduced;
        x += M * t;    // still below the new M
        M *= reduced;  // the lcm of the old M and m
    }
    return x;
}

long long bruteForce(const vector<long long>& remainders, const vector<long long>& moduli) {
    long long period = 1;
    for (long long m : moduli) period = lcm(period, m);
    for (long long x = 0; x < period; x++) {
        bool good = true;
        for (int i = 0; i < (int)moduli.size(); i++) {
            if ((x - remainders[i]) % moduli[i] != 0) good = false;
        }
        if (good) return x;
    }
    return -1;
}

int main() {
    assert(chineseRemainder({2, 3, 2}, {3, 5, 7}) == 23);
    assert(chineseRemainder({3, 5}, {4, 6}) == 11);
    assert(chineseRemainder({1, 2}, {4, 6}) == -1);  // odd and even at once
    assert(chineseRemainder({}, {}) == 0);           // no rules
    assert(chineseRemainder({5}, {1}) == 0);
    assert(chineseRemainder({2, 2}, {5, 5}) == 2);   // the same rule twice
    assert(chineseRemainder({2, 3}, {5, 5}) == -1);
    assert(chineseRemainder({-1}, {5}) == 4);        // negative remainder

    long long secret = 123456789012345678LL, p = 1000000007, q = 998244353;
    assert(chineseRemainder({secret % p, secret % q}, {p, q}) == secret);  // secret < p * q

    mt19937 rng(12345);
    for (int trial = 0; trial < 2000; trial++) {
        int count = rng() % 5;
        vector<long long> remainders, moduli;
        for (int i = 0; i < count; i++) {
            moduli.push_back(rng() % 12 + 1);
            remainders.push_back((long long)(rng() % 41) - 20);
        }
        assert(chineseRemainder(remainders, moduli) == bruteForce(remainders, moduli));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(k log L) time for `k` rules, where `L` is the largest modulus, because each rule runs one extended Euclid. O(1) extra space.

**Edge cases:** contradicting rules; a modulus of 1; repeated moduli; a least common multiple too big for `long long`, which needs big integers.

**Follow-up:** "Is there a direct formula?" For pairwise coprime moduli, let `M` be their product and `Mi = M / mi`. Then `x` is the sum of `ri * Mi * inverse(Mi mod mi)`, taken modulo `M`. For the soldiers: `2*35*2 + 3*21*1 + 2*15*1 = 233`, and `233 mod 105 = 23`.

### P8. Count Ways to Build Rooms in an Ant Colony ([LeetCode 1916](https://leetcode.com/problems/count-ways-to-build-rooms-in-an-ant-colony/), Hard)

**Problem:** There are `n` rooms (2 to `10^5`), numbered from 0. Room `i > 0` can be built only after room `prevRoom[i]`, `prevRoom[0]` is -1, and all rooms connect to room 0. You build one room at a time, and room 0 is already built. Count the possible building orders, modulo `10^9 + 7`.

**Example:** `prevRoom = [-1,0,0,1,2]` gives `6`.

```text
        0
       / \       after room 0, the branch (1, 3) and the branch (2, 4) can mix
      1   2      each branch keeps its own order
      |   |      choose 2 of the 4 later turns for (1, 3): 6 ways
      3   4
```

**Pattern:** Modular arithmetic, Combinatorics, Tree DP

**How to recognize it:** Every room except 0 has exactly one room that must come first, and all connect to room 0. So the input is a **tree** with root 0, where `prevRoom[i]` is the **parent** of its **child** `i`. You count the orders with every parent before its children. The formula has a division, and the answer is modulo a prime: [modular division](#7-modular-division) with a Fermat inverse.

**Brute force:** Try all `(n-1)!` orders of the other rooms, and check each in O(n): O(n!) time. A DP over the set of built rooms still has `2^(n-1)` sets when all rooms hang on room 0.

**Key idea:** The **subtree** of room `v` is `v` and all rooms below it. Let `s` be its size, and `orders(v)` the number of ways to build it. Room `v` comes first. Its children have subtrees of sizes `s1, ..., sk`, which share the other `s - 1` turns (building steps). No rule links two children. So choose which turns each child gets, then let each child use any of its own orders. There are `(s-1)! / (s1! * ... * sk!)` ways to choose the turns (a [multinomial coefficient](04-combinatorics.md); for room 0 above, `4! / (2! * 2!) = 6`). So:

```text
orders(v) = (s-1)! / (s1! * ... * sk!) * orders(child 1) * ... * orders(child k)
```

**Claim:** `orders(v) = s! / (product of the subtree sizes of all rooms in the subtree of v)`. A **leaf** (a room with no children) gives `1! / 1 = 1`. Now suppose the claim holds for every child. Then `orders(child i)` is `si!` divided by the sizes inside that child. Every `si!` cancels. What remains is `(s-1)!` divided by all sizes below `v`. Since `(s-1)! = s! / s`, the missing size of `v` appears too.

For the whole tree the answer is `n! / P`, where `P` is the product of all `n` subtree sizes. Under the modulus, multiply `n!` by the inverse of `P`. The inverse exists: every size is from 1 to `n`, so the prime `10^9 + 7` divides none of them. You need only **one** inverse.

To get the sizes, list the rooms level by level from room 0 ([BFS](../08-graphs/02-bfs-and-dfs.md)). Walk the list backwards. Then each room is finished before its parent, with no deep recursion.

**Dry run:** `[-1,0,0,1,2]`. The list is `0, 1, 2, 3, 4`, and every size starts at 1.

| Room (backwards) | Its final size | Parent's size becomes | `P` so far | Factorial so far |
|---|---|---|---|---|
| 4 | 1 | room 2: 2 | 1 | 5 |
| 3 | 1 | room 1: 2 | 1 | 5 * 4 = 20 |
| 2 | 2 | room 0: 3 | 2 | 20 * 3 = 60 |
| 1 | 2 | room 0: 5 | 4 | 60 * 2 = 120 |
| 0 | 5 | no parent | 20 | 120 * 1 = 120 |

The inverse of 20 is `850000006`, and `120 * 850000006` leaves remainder `6`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    static constexpr long long MOD = 1000000007;

    long long powMod(long long base, long long exp) {
        long long result = 1;
        for (; exp > 0; exp >>= 1) {
            if (exp & 1) result = result * base % MOD;
            base = base * base % MOD;
        }
        return result;
    }

public:
    int waysToBuildRooms(vector<int>& prevRoom) {
        int n = prevRoom.size();
        vector<vector<int>> children(n);
        for (int room = 1; room < n; room++) children[prevRoom[room]].push_back(room);

        vector<int> order = {0};  // BFS list: parents come first
        for (int i = 0; i < (int)order.size(); i++) {
            for (int child : children[order[i]]) order.push_back(child);
        }

        vector<int> subtreeSize(n, 1);
        long long factorial = 1, product = 1;
        for (int i = n - 1; i >= 0; i--) {
            int room = order[i];  // all its children are already added to it
            factorial = factorial * (i + 1) % MOD;  // i + 1 takes the values n down to 1
            product = product * subtreeSize[room] % MOD;
            if (room != 0) subtreeSize[prevRoom[room]] += subtreeSize[room];
        }
        return (int)(factorial * powMod(product, MOD - 2) % MOD);  // n! / P
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> prevRoom) { return solution.waysToBuildRooms(prevRoom); };
    assert(run({-1, 0, 0, 1, 2}) == 6);
    assert(run({-1, 0}) == 1);           // smallest n
    assert(run({-1, 0, 0, 0}) == 6);     // three leaves in any order: 3!
    assert(run({-1, 3, 3, 0, 0}) == 8);  // a parent with a larger number

    const int n = 100000;
    vector<int> chain(n, 0), star(n, 0);
    chain[0] = star[0] = -1;
    for (int room = 1; room + 1 < n; room++) chain[room] = room + 1;  // 0, n-1, n-2, ..., 1
    assert(run(chain) == 1);
    long long expected = 1;
    for (int i = 2; i < n; i++) expected = expected * i % 1000000007;  // (n-1)!
    assert(run(star) == expected);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + log M) time with `M = 10^9 + 7`: each room is listed and processed once, plus one fast power. O(n) space for the child lists, the BFS list and the sizes.

**Edge cases:** `prevRoom[i]` larger than `i`, so a plain loop from `n - 1` down gives wrong sizes; a chain (answer 1); all rooms on room 0 (answer `(n-1)!`).

**Follow-up:** "What if the modulus is not prime?" `P` may then have no inverse. Do not divide. For each prime `q` up to `n`, count the factors `q` in `n!` and subtract those in all the sizes. Then multiply the prime powers. This works because `n! / P` is a whole number.

## Common pitfalls

1. **Overflow before `%`.** With `int a, b`, the code `long long c = a * b % MOD;` multiplies in `int` first. Fix: `(long long)a * b % MOD`. With three factors, reduce after the first two.
2. **A negative result.** `(a - b) % MOD` is negative when `a < b`. Fix: `(a - b + MOD) % MOD`, for `a` and `b` already reduced.
3. **Dividing remainders.** `total % MOD / 2` is wrong. Fix: `(total % MOD) * 500000004 % MOD`, where 500000004 is the inverse of 2 modulo `1e9 + 7`.
4. **Reducing the exponent with the same modulus.** `powMod(a, n % MOD)` is wrong. For a prime `MOD` that does not divide `a`, the exponent may be reduced modulo `MOD - 1`.
5. **Fermat with a modulus that is not prime.** `7^24 mod 26` is 1, but 1 is not the inverse of 7 (it is 15). Use extended Euclid.
6. **Comparing remainders.** `best = max(best, ways % MOD)` keeps the largest remainder, not the largest value. Choose with true values, and reduce at the end.
7. **A small type for a big exponent.** Passing `10^15` into an `int exp` parameter changes the value without an error. Use `long long`.
8. **Using `pow` from `<cmath>`.** It returns a `double`, which keeps only about 15 to 17 digits. The remainder of a large power then comes out wrong. Write `powMod`.

## Practice list

Try these alone, in this order.

- [ ] [Binary Prefix Divisible By 5](https://leetcode.com/problems/binary-prefix-divisible-by-5/) (LeetCode 1018, Easy): keep only the remainder; each new bit gives `r = (2r + bit) % 5`.
- [ ] [Find the Divisibility Array of a String](https://leetcode.com/problems/find-the-divisibility-array-of-a-string/) (LeetCode 2575, Medium): the same idea with digits; use `long long`.
- [ ] [Double Modular Exponentiation](https://leetcode.com/problems/double-modular-exponentiation/) (LeetCode 2961, Medium): two fast powers with two different moduli.
- [ ] [Pow(x, n)](https://leetcode.com/problems/powx-n/) (LeetCode 50, Medium): the same loop on `double`; watch the smallest `int` as `n`.
- [ ] [Number of Subsequences That Satisfy the Given Sum Condition](https://leetcode.com/problems/number-of-subsequences-that-satisfy-the-given-sum-condition/) (LeetCode 1498, Medium): sort, use two pointers, and precompute powers of 2.
- [ ] [Subarray Sums Divisible by K](https://leetcode.com/problems/subarray-sums-divisible-by-k/) (LeetCode 974, Medium): count equal prefix remainders, and fix the negative ones.
- [ ] [Minimum Non-Zero Product of the Array Elements](https://leetcode.com/problems/minimum-non-zero-product-of-the-array-elements/) (LeetCode 1969, Medium): find the pairing pattern; reduce the base, not the exponent.
- [ ] [Maximize Number of Nice Divisors](https://leetcode.com/problems/maximize-number-of-nice-divisors/) (LeetCode 1808, Hard): split the number into 3s on true values, then use fast power.
- [ ] [Fancy Sequence](https://leetcode.com/problems/fancy-sequence/) (LeetCode 1622, Hard): keep one global `a * x + b`, and undo it with a modular inverse when you append.

## Interview questions

<details>
<summary><strong>Q1. Why do so many problems use 10^9 + 7?</strong></summary>

It is a large prime, so every non-zero remainder has an inverse and division is possible. A remainder fits in a 32-bit `int`, and so does the sum of two. The product of two remainders fits in a 64-bit integer. So you can solve the problem without big integers.

</details>

<details>
<summary><strong>Q2. Which operations can you do on remainders, and which not?</strong></summary>

Addition, subtraction and multiplication give the same final remainder if you reduce early. Division does not, so I multiply by the modular inverse instead. Comparisons are lost completely, because a larger number can have a smaller remainder. Exponents follow a different modulus.

</details>

<details>
<summary><strong>Q3. Explain fast exponentiation and its cost.</strong></summary>

I read the exponent bit by bit. The base is squared at every step, so it stands for `a`, `a^2`, `a^4` and so on. When the current bit is 1, I multiply the base into the result. The number of steps is the number of bits, so it is O(log e).

</details>

<details>
<summary><strong>Q4. How do you find a modular inverse, and when is there none?</strong></summary>

An inverse exists exactly when `gcd(a, m) = 1`. If `m` is prime, I compute `a^(m-2)` by Fermat's little theorem. For any other modulus I use extended Euclid, which also tells me the gcd. Both take O(log m) time.

</details>

<details>
<summary><strong>Q5. You need a remainder modulo 1337 = 7 * 191. Fermat needs a prime. What can you do?</strong></summary>

For plain powers nothing special is needed, because fast exponentiation works with any modulus. For a division, extended Euclid works if the divisor is coprime with 1337. I can also work modulo 7 and modulo 191 separately, where Fermat applies, and combine the two answers with the Chinese remainder theorem. This does not rescue a divisor that is a multiple of 7 or 191, because it still has no inverse there.

</details>
