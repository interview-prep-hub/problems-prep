# Advanced Number Theory

> **Level:** Expert · **Priority:** T3 · **Time:** 150 min · **Read first:** [Modular arithmetic](03-modular-arithmetic.md), [Number basics](01-number-basics.md) · **Next:** [Segment tree](../12-advanced-data-structures/01-segment-tree.md)

This chapter teaches how to solve equations with remainders, how RSA encryption works, how to factor a number near 10^18, and how to find an unknown exponent. They are rare in interviews.

## Quick revision

- `a = b (mod m)` means that `a` and `b` leave the same remainder when you divide them by `m`.
- **Linear congruence** `a * x = b (mod m)`: let `g = gcd(a, m)`. A solution exists exactly when `g` divides `b`.
- Then there are exactly `g` solutions from 0 to `m - 1`, `m / g` apart.
- Solve it with **extended Euclid**, which finds `t` with `a * t = g (mod m)`. Then `x = t * (b / g)`, taken modulo `m / g`.
- The **inverse** of `a` (the `t` with `a * t = 1 (mod m)`) exists exactly when `gcd(a, m) = 1`.
- **RSA:** `n = p * q`, `phi = (p - 1) * (q - 1)`, pick `e` with `gcd(e, phi) = 1`, and `d` is the inverse of `e` modulo `phi`. Encrypt: `m^e mod n`. Decrypt: `c^d mod n`.
- **Discrete logarithm:** find `x` with `a^x = b (mod m)`. **Baby-step giant-step** needs `gcd(a, m) = 1`. It writes `x = i * s + j` with `s` about `sqrt(m)`, in about `sqrt(m)` time and space.
- **Pollard rho:** walk `x -> x^2 + c (mod n)` with a slow and a fast pointer, and take `gcd(|x - y|, n)`. It finds a factor in about `n^(1/4)` steps in practice.
- Test primality (Miller-Rabin) first: Pollard rho never splits a prime.
- The **order** of `a` is the smallest `k >= 1` with `a^k = 1 (mod m)`. It needs `gcd(a, m) = 1`. A **primitive root** of a prime `p` has order `p - 1`.
- If `p` does not divide `g`: `g` is a primitive root exactly when `g^((p-1)/q) != 1` for every prime `q` dividing `p - 1`.
- **Legendre formula:** the exponent of a prime `p` in `n!` is `n/p + n/p^2 + n/p^3 + ...` (integer division).
- A product of two numbers near `10^18` does not fit in `long long`. Multiply in `__int128`.

## How to recognize it

Ask these three questions.

1. Does the problem talk about **remainders**, **repeating cycles** of numbers, or **prime factors**?
2. Is there an unknown that no direct formula gives you: a **multiplier**, an **exponent**, or the **factors** of a number?
3. Is it too slow to try every value, because a modulus or a number is around `10^9` to `10^18`?

If all three are yes, match the wording. Legendre problems may fail 2 and 3 but still fit.

| Words in the problem | What they tell you |
|---|---|
| "find x such that a * x leaves remainder b" | Linear congruence |
| "inverse", and the modulus may not be prime | Extended Euclid. Fermat's method needs a prime modulus |
| "jump a places on a circle of m places, when do you land on b" | Linear congruence: `a * x = b (mod m)` |
| "smallest number of multiplications by a until the remainder is b" | Discrete logarithm |
| "public key", "private key", "encrypt with e and n" | RSA |
| "find the prime factors", one number up to `10^18` | Pollard rho |
| "generator", "all powers are different", "cycle of length p - 1" | Order and primitive roots |
| "trailing zeros of n!", "largest k such that p^k divides n!" | Legendre formula |

The limits choose the method:

| Task | Size | Use |
|---|---|---|
| Factorize many numbers | each up to about `10^7` | A [smallest prime factor sieve](02-primes-and-sieve.md) |
| Factorize a few numbers | up to about `10^12` | Trial division, about `10^6` steps each |
| Factorize a few numbers | up to about `10^18` | Miller-Rabin and Pollard rho |
| Discrete logarithm | `m` up to about `10^7` | A plain loop |
| Discrete logarithm | `m` up to about `10^12` | Baby-step giant-step |

**Not this chapter if:**

| You see | Use instead | Why |
|---|---|---|
| Compute `a^x mod m` and `x` is given | [Fast exponentiation](03-modular-arithmetic.md) | Nothing is unknown. It takes O(log x) steps. |
| Several rules "x leaves remainder r_i modulo m_i" | [Chinese remainder theorem](03-modular-arithmetic.md) | There are many moduli and the multiplier of `x` is 1. |
| Only "is n prime?" | [Primality tests](02-primes-and-sieve.md) | You do not need the factors. |
| "How many pairs have GCD k?" | [GCD counting](11-gcd-counting-and-mobius.md) | You count over many numbers. You do not solve for one unknown. |
| `a^x = b` with no modulus and `a >= 2` | A simple loop | The power at least doubles, so about 60 steps pass the 64-bit limit. |

## 1. The idea in plain English

Think of a clock with 10 hours, numbered 0 to 9. Every number wraps around. 24 lands on hour 4, because 24 = 2 * 10 + 4. This is arithmetic **modulo** 10.

On the clock you cannot solve `6 * x = 4` by dividing by 6. Here is every possible `x`:

```text
x           0  1  2  3  4  5  6  7  8  9
6x mod 10   0  6  2  8  4  0  6  2  8  4
                        ^              ^
                      x = 4          x = 9
```

There are **two** answers, 4 and 9. And `6 * x = 3` has **no** answer, because the second row never shows 3. You will learn to predict this, even for `10^18` hours.

## 2. Linear congruences

A **linear congruence** is an equation `a * x = b (mod m)`, where `x` is unknown.

The **gcd** (greatest common divisor) of two numbers is the largest number that divides both. In the clock example, `g = gcd(6, 10) = 2`. Every value in the second row is a multiple of 2. That is why 3 never appears.

**The rule:** a solution exists exactly when `g` divides `b`. Both directions:

- **A solution means g divides b.** If `x` is a solution, then `a * x - b = k * m` for some integer `k`. So `b = a * x - k * m`. Both terms on the right are multiples of `g`, so `b` is too.
- **g divides b means a solution exists.** Extended Euclid finds `t` with `a * t = g (mod m)`. Multiply both sides by the whole number `b / g`. You get `a * (t * b / g) = b (mod m)`.

**How many solutions?** Take any two solutions `x1` and `x2`. Then `m` divides `a * (x1 - x2)`. Divide everything by `g`: `m/g` divides `(a/g) * (x1 - x2)`. Now `a/g` and `m/g` are **coprime** (their gcd is 1), so `m/g` must divide `x1 - x2`. The steps also work backwards. So the solutions are exactly `x0`, `x0 + m/g`, `x0 + 2m/g` and so on. From 0 to `m - 1` there are exactly `g` of them.

For `6 * x = 4 (mod 10)`: `g = 2` divides 4, the step is `10 / 2 = 5`, and the answers are 4 and 9.

When `g = 1` and `b = 1`, the answer is the **inverse** of `a`. [P1](#p1-solve-a-linear-congruence-classic-medium) shows the code.

## 3. RSA

RSA is a **public key** system. Think of an open padlock that you give to everyone. Anyone can close it on a box. Only you have the key that opens it.

**Key generation:**

1. Pick two different primes `p` and `q`.
2. Compute `n = p * q`.
3. Compute `phi = (p - 1) * (q - 1)`. This is **Euler's totient** of `n`: the count of numbers from 1 to `n` that are coprime with `n`.
4. Pick `e` with `1 < e < phi` and `gcd(e, phi) = 1`.
5. Compute `d`, the inverse of `e` modulo `phi`. So `e * d = 1 (mod phi)`.

The **public key** is `(n, e)`. The **private key** is `d`. A message is a number `m` with `0 <= m < n`.

- **Encrypt:** `c = m^e mod n`.
- **Decrypt:** `m = c^d mod n`.

**Why decryption gives m back.** Because `e * d = 1 (mod phi)`, you can write `e * d = 1 + k * (p - 1) * (q - 1)` for some integer `k`. So `c^d = m^(e*d)`. Look at it modulo `p`:

- If `p` divides `m`, then `m^(e*d)` and `m` are both 0 modulo `p`.
- If not, **Fermat's little theorem** says `m^(p-1) = 1 (mod p)`. Then `m^(e*d) = m * (m^(p-1))^(k*(q-1)) = m (mod p)`.

So `p` divides `m^(e*d) - m`, and so does `q`. `p` and `q` are different primes, so `n = p * q` divides it too. That means `m^(e*d) = m (mod n)`.

**Why it is hard to break.** Factoring `n` gives `phi` and then `d`. No fast method is known on ordinary computers to factor a large enough `n`, or to get `d` another way. Small primes give no protection.

**This is "textbook RSA", which is not safe for real use.** The same message always gives the same cipher text. Real systems add random **padding** (extra bytes mixed into the message) and use keys of at least 2048 bits. Use a well-tested library.

## 4. Discrete logarithms: baby-step giant-step

The **discrete logarithm** problem is: find the smallest `x >= 0` with `a^x = b (mod m)`.

The values `a^0, a^1, a^2, ...` jump around with no visible order, so you cannot binary search on them. A loop needs up to `m` steps. For `m = 10^12` that is too slow.

**Baby-step giant-step** moves through the exponents in large jumps, with a table for the small steps.

Pick a block size `s`, with `s * s >= m`. Every `x` below `s * s` can be written as

```text
x = i * s + j        where 0 <= i < s and 0 <= j < s
```

Now `a^(i*s + j) = b`. Move the `i` part to the right side:

```text
a^j = b * (a^(-s))^i       (mod m)
```

Here `a^(-s)` is the inverse of `a^s`. It exists when `gcd(a, m) = 1`.

- **Baby steps:** compute `a^j` for all `j < s` and store them in a hash map.
- **Giant steps:** start with `b` and look it up in the map. Then multiply by `a^(-s)` and look up again, and so on.

You do about `s` baby steps and at most `s` giant steps, in place of `s * s` single steps. This is the [meet in the middle](../06-recursion-backtracking-greedy/08-meet-in-the-middle.md) idea.

**Why s blocks are enough.** When `gcd(a, m) = 1`, the powers of `a` repeat in a cycle that starts at `a^0 = 1`. The cycle has at most `m` different values. So if any `x` works, the smallest one is below `m`, and `m <= s * s`.

## 5. Pollard rho: finding a factor

Take `n = 8051 = 83 * 97`, and pretend you do not know the factors. Make a sequence: start with `x0 = 2`, then repeat `x -> x^2 + 1 (mod 8051)`.

```text
index        0   1    2     3     4     5     6
x mod 8051   2   5   26   677  7474  2839   871
x mod 97     2   5   26    95     5    26    95
```

Because 97 divides `n`, the second row follows the same rule modulo 97. There are only 97 possible values, so it must repeat. Here it enters a cycle of length 3. Its shape, like the Greek letter rho, named the method:

```text
2 --> 5 --> 26
      ^      |
      |      v
      +---- 95
```

You cannot see the second row, because you do not know 97. But two indexes with the same value modulo 97 give two numbers whose difference is a multiple of 97. Index 3 and index 6 give `871 - 677 = 194 = 2 * 97`. So `gcd(194, 8051) = 97`, and you have found a factor.

**The general idea.** Let `p` be an unknown prime factor of `n`. If `x = y (mod p)` but `x != y (mod n)`, then `gcd(|x - y|, n)` is a factor of `n` strictly between 1 and `n`.

**Finding the repeat.** Use [Floyd's fast and slow pointers](../05-core-patterns/03-fast-and-slow-pointers.md): `x` takes one step, `y` takes two, and you compute the gcd after every move.

**Why it is fast.** By the **birthday paradox**, random picks from `p` values repeat after about `sqrt(p)` picks. The smallest prime factor of a **composite** (not prime) `n > 1` is at most `sqrt(n)`. So you expect about `n^(1/4)` steps. This assumes that `x^2 + c` behaves like a random function. It works very well in practice, but it is not a proof.

## 6. Order and primitive roots

Let `p` be a prime and `a` a number that `p` does not divide. The **order** of `a` is the smallest `k >= 1` with `a^k = 1 (mod p)`. Here are all the powers modulo 7:

```text
a                    1    2        3                  4        5                  6
a^1, a^2, ... to 1   1    2 4 1    3 2 6 4 5 1        4 2 1    5 4 6 2 3 1        6 1
order                1    3        6                  3        6                  2
```

The powers of 3 and 5 visit every number from 1 to 6. They are **primitive roots** of 7: their order is `p - 1`. Every prime has at least one primitive root.

**Why it matters.** With a primitive root `g`, every non-zero value is `g^k` for one `k` from 0 to `p - 2`. So multiplying values becomes adding exponents. [NTT](10-fft-and-ntt.md) uses the primitive root 3 of 998244353.

**The order divides p - 1.** Fermat says `a^(p-1) = 1`. Divide `p - 1` by the order `k` with remainder `r < k`. Then `a^r = 1`, so `r` must be 0, because `k` is the smallest positive such exponent.

**The test.** Take `g` that `p` does not divide. It is a primitive root exactly when `g^((p-1)/q) != 1` for every prime `q` that divides `p - 1`.

- If `g` is a primitive root, its order is `p - 1`. No smaller positive power is 1.
- If `g` is not, its order `k` is smaller than `p - 1` and divides it. Take a prime `q` that divides `(p-1)/k`. Then `k` divides `(p-1)/q`, so `g^((p-1)/q) = 1`.

**Check by hand for p = 7.** Here `p - 1 = 6 = 2 * 3`, so test the exponents `6/2 = 3` and `6/3 = 2`. For `g = 3`: `3^3 = 27 = 6` and `3^2 = 9 = 2`. Neither is 1, so 3 is a primitive root. For `g = 2`: `2^3 = 8 = 1`, so 2 is not.

**In code:** factorize `p - 1`, try `g = 1, 2, ..., p - 1` with this test.

For any modulus `m`, a primitive root is a number whose order equals the totient of `m`. They exist for the moduli 1, 2, 4, `p^k` and `2 * p^k` (`p` an odd prime, `k >= 1`), and for no others. For example, 8 has none: 3, 5 and 7 all have order 2.

## 7. The Legendre formula

The exponent of a prime `p` in `n!` (the product `1 * 2 * ... * n`) is:

```text
n/p + n/p^2 + n/p^3 + ...        (integer division, until the term is 0)
```

**Tiny example:** how many times does 2 divide `10!`?

```text
10/2 = 5    (2, 4, 6, 8, 10 each give one factor 2)
10/4 = 2    (4 and 8 give one more)
10/8 = 1    (8 gives a third)
total = 8
```

A number with `k` factors of `p` is counted once in each of the first `k` terms, so exactly `k` times.

**When it applies:**

- Trailing zeros of `n!` in base 10: the exponent of 5, because 2 appears at least as often.
- Trailing zeros in base 12 = `2^2 * 3`: with `e2` and `e3` the exponents of 2 and 3, the minimum of `e2 / 2` and `e3`.
- Is `C(n, k) = n! / (k! * (n-k)!)` divisible by `p`? Subtract the exponents of `k!` and `(n-k)!` from that of `n!`. The result is above 0 exactly when the answer is yes.

In code: `while (n > 0) { n /= p; count += n; }`.

## 8. Solved problems

### P1. Solve a linear congruence (Classic, Medium)

**Problem:** Given integers `a` and `b` and a modulus `1 <= m <= 10^18`, find every `x` with `0 <= x < m` and `a * x = b (mod m)`. Return the first solution, the gap between solutions, and their number.

**Example:** `14 * x = 30 (mod 100)` has the solutions 45 and 95. Check: `14 * 45 = 630`, which ends in 30.

**Pattern:** Modular arithmetic

**How to recognize it:** The unknown is a multiplier inside a remainder equation. The modulus 100 is not prime, so Fermat's inverse does not work.

**Brute force:** Try every `x` from 0 to `m - 1`. O(m) time, which is hopeless for `m = 10^18`.

**Key idea:** Extended Euclid runs the normal Euclid steps on `m` and `a`. Next to each remainder `r` it keeps a number `t` with `a * t = r (mod m)`. When the remainder reaches `g`, its `t` is what you need. [Number basics](01-number-basics.md) teaches extended Euclid. This version keeps only the coefficient of `a`.

**Dry run:** `g = gcd(14, 100) = 2` divides 30. To keep the numbers small, trace the divided equation `7 * x = 15 (mod 50)`.

| Row | Quotient q | Remainder r | Coefficient t | Check: 7 * t mod 50 |
|---|---|---|---|---|
| start | | 50 | 0 | 0, the same as 50 |
| start | | 7 | 1 | 7 |
| 1 | 50 / 7 = 7 | 50 - 7 * 7 = 1 | 0 - 7 * 1 = -7 | -49, which is 1 |
| 2 | 7 / 1 = 7 | 7 - 7 * 1 = 0 | 1 - 7 * (-7) = 50 | 350, which is 0 |

The last remainder that is not 0 is 1, with `t = -7`, which is 43 modulo 50. So `x = 43 * 15 = 645 = 45 (mod 50)`. The solutions below 100 are 45 and 95. The code uses 14 and 100 directly and reaches the same `t`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Returns {g, t} with g = gcd(a, m) and a * t = g (mod m). Needs a >= 0 and m >= 1.
pair<long long, long long> gcdWithCoefficient(long long a, long long m) {
    long long oldR = m, oldT = 0;  // in both rows: a * t = r (mod m)
    long long r = a, t = 1;
    while (r != 0) {
        long long q = oldR / r;
        oldR -= q * r;
        oldT -= q * t;
        swap(oldR, r);
        swap(oldT, t);
    }
    return {oldR, oldT};
}

struct Solutions {
    long long first, step, count;  // count == 0 means there is no solution
};

Solutions solveCongruence(long long a, long long b, long long m) {
    a = (a % m + m) % m;  // % can give a negative result in C++
    b = (b % m + m) % m;
    auto [g, t] = gcdWithCoefficient(a, m);
    if (b % g != 0) return {0, 0, 0};
    long long step = m / g;
    long long first = (long long)((__int128)t * (b / g) % step);  // the product can pass 64 bits
    if (first < 0) first += step;
    return {first, step, g};
}

int main() {
    Solutions s = solveCongruence(14, 30, 100);
    assert(s.first == 45 && s.step == 50 && s.count == 2);
    assert(solveCongruence(6, 3, 10).count == 0);   // 2 does not divide 3
    assert(solveCongruence(-3, 2, 7).first == 4);   // -3 is 4, and 4 * 4 = 16 = 2
    assert(solveCongruence(0, 0, 5).count == 5);    // every x works
    assert(solveCongruence(7, 3, 1).count == 1);    // modulo 1 the only value is 0
    // compare with brute force on every small input
    for (long long m = 1; m <= 30; m++)
        for (long long a = -m; a <= m; a++)
            for (long long b = -m; b <= m; b++) {
                vector<long long> expected, actual;
                for (long long x = 0; x < m; x++)
                    if (((a * x - b) % m + m) % m == 0) expected.push_back(x);
                Solutions got = solveCongruence(a, b, m);
                for (long long k = 0; k < got.count; k++) actual.push_back(got.first + k * got.step);
                assert(actual == expected);
            }
    cout << "All tests passed\n";
}
```

**Complexity:** O(log m) time, because Euclid's remainders at least halve every two steps. O(1) space.

**Edge cases:** negative `a` or `b`; `a = 0`; `m = 1`; and a huge number of solutions, which is why the function returns a step and a count instead of a list.

**Follow-up:** "Solve `a * x + b * y = c` in integers." It is the same problem: `a * x = c (mod b)` for `b > 0`. Find `x`, then `y = (c - a * x) / b`.

### P2. RSA on small primes (Classic, Medium)

**Problem:** Given two different primes `p, q < 10^9` and a public exponent `1 < e < phi`, build the keys, or report that `e` is not allowed. Encrypt and decrypt a message `0 <= m < n`.

**Example:** `p = 5`, `q = 11`, `e = 3` give `n = 55` and `d = 27`. The message 9 encrypts to 14, and 14 decrypts to 9.

**Pattern:** Modular arithmetic

**How to recognize it:** Two primes, a public exponent and encryption: a modular inverse plus fast powers.

**Brute force:** Find `d` by trying 1, 2, 3 and so on until `e * d = 1 (mod phi)`. O(phi) time, up to about `10^18` steps.

**Key idea:** `d` solves the linear congruence `e * d = 1 (mod phi)`, so extended Euclid gives it. `phi` is normally not prime, so Fermat's method fails. Everything else is [fast exponentiation](03-modular-arithmetic.md).

**Dry run:** `phi = 4 * 10 = 40`, and `d = 27` because `3 * 27 = 81 = 1 (mod 40)`. Encrypt: `9^3 = 729 = 14 (mod 55)`. Decrypt `14^27` with `27 = 16 + 8 + 2 + 1`:

| Power of 14 | 1 | 2 | 4 | 8 | 16 |
|---|---|---|---|---|---|
| Value mod 55 | 14 | 31 | 26 | 16 | 36 |
| Used, because the bit of 27 is 1? | yes | yes | no | yes | yes |
| Result so far | 14 | 49 | 49 | 14 | 9 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long powMod(long long base, long long exp, long long mod) {
    long long result = 1 % mod;
    base %= mod;
    while (exp > 0) {
        if (exp & 1) result = (long long)((__int128)result * base % mod);
        base = (long long)((__int128)base * base % mod);
        exp >>= 1;
    }
    return result;
}

struct RsaKey {
    long long n, e, d;  // (n, e) is public, d is private
};

optional<RsaKey> makeKey(long long p, long long q, long long e) {
    long long phi = (p - 1) * (q - 1);
    long long oldR = phi, oldT = 0, r = e % phi, t = 1;  // e * t = r (mod phi)
    while (r != 0) {
        long long quotient = oldR / r;
        oldR -= quotient * r;
        oldT -= quotient * t;
        swap(oldR, r);
        swap(oldT, t);
    }
    if (oldR != 1) return nullopt;  // gcd(e, phi) > 1: e has no inverse
    return RsaKey{p * q, e, (oldT % phi + phi) % phi};
}

long long encryptRsa(long long m, const RsaKey& key) { return powMod(m, key.e, key.n); }
long long decryptRsa(long long c, const RsaKey& key) { return powMod(c, key.d, key.n); }

int main() {
    RsaKey tiny = *makeKey(5, 11, 3);
    assert(tiny.n == 55 && tiny.d == 27);
    assert(encryptRsa(9, tiny) == 14 && decryptRsa(14, tiny) == 9);
    // every message returns, including 0 and the multiples of 5 and 11
    for (long long m = 0; m < 55; m++) assert(decryptRsa(encryptRsa(m, tiny), tiny) == m);
    assert(!makeKey(5, 11, 5).has_value());  // gcd(5, 40) = 5

    RsaKey book = *makeKey(61, 53, 17);
    assert(book.d == 2753);  // 17 * 2753 = 15 * 3120 + 1
    assert(encryptRsa(65, book) == 2790 && decryptRsa(2790, book) == 65);

    RsaKey large = *makeKey(999999937, 1000000007, 65537);  // n is near 10^18
    assert(decryptRsa(encryptRsa(123456789, large), large) == 123456789);
    cout << "All tests passed\n";
}
```

**Complexity:** O(log phi) time for key generation, and O(log e) or O(log d) multiplications for each message. O(1) space.

**Edge cases:** messages 0 and 1 encrypt to themselves; a message `m >= n` cannot be recovered; `p = q` breaks the formula for `phi`.

**Follow-up:** "How do you sign a message?" The owner computes `s = m^d mod n`, and anyone checks `s^e mod n = m`. Real signatures also hash and pad the message.

### P3. Baby-step giant-step (Classic, Hard)

**Problem:** Given `a, b >= 0` and `1 <= m <= 10^12` with `gcd(a, m) = 1`, return the smallest `x >= 0` with `a^x = b (mod m)`, or -1 if there is none.

**Example:** `a = 2`, `b = 3`, `m = 11` gives 8, because `2^8 = 256 = 3 (mod 11)`.

**Pattern:** Meet in the middle

**How to recognize it:** The unknown is in the exponent, there is a modulus, and `m` is too large for a loop but `sqrt(m)` is about a million or less.

**Brute force:** Multiply by `a` until you see `b`. O(m) time.

**Key idea:** `x = i * s + j`, as in [section 4](#4-discrete-logarithms-baby-step-giant-step). Store `a^j`, then try `i = 0, 1, 2, ...`. The first hit is the smallest `x`, because the blocks of exponents do not overlap and come in increasing order. Inside a block, the map keeps the smallest `j`.

**Dry run:** `s = 4`, the smallest `s` with `s * s >= 11`. Baby steps:

| j | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| 2^j mod 11 | 1 | 2 | 4 | 8 |

`2^4 = 5 (mod 11)`, and the inverse of 5 is 9, because `5 * 9 = 45 = 1`. So each giant step multiplies by 9.

| i | Current value | In the table? | Next value |
|---|---|---|---|
| 0 | 3 | no | 3 * 9 = 27 = 5 |
| 1 | 5 | no | 5 * 9 = 45 = 1 |
| 2 | 1 | yes, j = 0 | stop: x = 2 * 4 + 0 = 8 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long mulMod(long long a, long long b, long long m) { return (long long)((__int128)a * b % m); }

long long inverseMod(long long a, long long m) {  // needs gcd(a, m) = 1 and 0 <= a
    long long oldR = m, oldT = 0, r = a, t = 1;
    while (r != 0) {
        long long q = oldR / r;
        oldR -= q * r;
        oldT -= q * t;
        swap(oldR, r);
        swap(oldT, t);
    }
    assert(oldR == 1);
    return (oldT % m + m) % m;
}

long long discreteLog(long long a, long long b, long long m) {
    a %= m;
    b %= m;
    long long s = 1;
    while (s * s < m) s++;

    unordered_map<long long, long long> baby;  // value a^j -> smallest j
    long long power = 1 % m;
    for (long long j = 0; j < s; j++) {
        baby.emplace(power, j);  // emplace never overwrites, so the smallest j stays
        power = mulMod(power, a, m);
    }
    long long giant = inverseMod(power, m);  // power is a^s here

    long long current = b;  // b * a^(-s*i)
    for (long long i = 0; i < s; i++) {
        auto it = baby.find(current);
        if (it != baby.end()) return i * s + it->second;
        current = mulMod(current, giant, m);
    }
    return -1;
}

int main() {
    assert(discreteLog(2, 3, 11) == 8);
    assert(discreteLog(2, 1, 11) == 0);  // x = 0, not the order 10
    assert(discreteLog(2, 3, 7) == -1);  // the powers of 2 are only 1, 2, 4
    assert(discreteLog(3, 7, 10) == 3);  // composite modulus: 27 ends in 7
    assert(discreteLog(5, 0, 1) == 0);   // modulo 1 everything is equal
    // compare with brute force on every small input
    for (long long m = 1; m <= 60; m++)
        for (long long a = 0; a < m; a++) {
            if (std::gcd(a, m) != 1) continue;
            for (long long b = 0; b < m; b++) {
                long long expected = -1, value = 1 % m;
                for (long long x = 0; x < m && expected < 0; x++) {
                    if (value == b) expected = x;
                    value = value * a % m;
                }
                assert(discreteLog(a, b, m) == expected);
            }
        }
    cout << "All tests passed\n";
}
```

**Complexity:** O(sqrt m) time on average, because there are at most `s` insertions and `s` lookups in a hash map, plus O(log m) for the inverse. O(sqrt m) space for the map.

**Edge cases:** `b = 1` gives 0; no solution; `m = 1`.

**Follow-up:** "What if `gcd(a, m) > 1`?" Use **extended baby-step giant-step**: check small `x` directly, and divide common factors out of the equation until `a` and the modulus are coprime.

### P4. Pollard rho factorization (Classic, Advanced)

**Problem:** Return the prime factors of `n`, where `1 <= n <= 10^18`, in increasing order and with repeats.

**Example:** `n = 8051` gives `[83, 97]`.

**Pattern:** Randomized algorithm

**How to recognize it:** You must factor a few numbers that are too large for trial division. A limit such as `10^18` with the words "prime factors" or "divisors" is the clue.

**Brute force:** Trial division up to `sqrt(n)`. O(sqrt n) time, up to `10^9` divisions for one number.

**Key idea:** Three parts. Miller-Rabin tells whether a number is prime. With the first 12 primes as bases it is always correct for 64-bit numbers. [Primes and the sieve](02-primes-and-sieve.md) explains the test. If the number is composite, Pollard rho finds one factor `d`. Then you factor `d` and `n / d` in the same way. If the gcd equals `n`, the difference is a multiple of `n` and shows nothing, so you try the next `c`.

**Dry run:** `n = 8051`, `c = 1`, both pointers start at 2.

| Move | x (one step) | y (two steps) | Difference | gcd with 8051 |
|---|---|---|---|---|
| 1 | 5 | 26 | 21 | 1 |
| 2 | 26 | 7474 | 7448 | 1 |
| 3 | 677 | 871 | 194 | 97 |

The factors are 97 and `8051 / 97 = 83`. Both pass the primality test.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long mulMod(long long a, long long b, long long m) { return (long long)((__int128)a * b % m); }

bool isPrime(long long n) {  // Miller-Rabin, exact for every long long
    if (n < 2) return false;
    const int bases[] = {2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37};
    for (int p : bases)
        if (n % p == 0) return n == p;
    long long odd = n - 1;
    int twos = 0;
    while (odd % 2 == 0) { odd /= 2; twos++; }
    for (int base : bases) {
        long long x = 1, power = base;
        for (long long e = odd; e > 0; e >>= 1) {  // x = base^odd mod n
            if (e & 1) x = mulMod(x, power, n);
            power = mulMod(power, power, n);
        }
        bool passes = (x == 1 || x == n - 1);
        for (int i = 1; i < twos && !passes; i++) {
            x = mulMod(x, x, n);
            passes = (x == n - 1);
        }
        if (!passes) return false;
    }
    return true;
}

long long findFactor(long long n) {  // n must be composite
    if (n % 2 == 0) return 2;
    for (long long c = 1;; c++) {
        auto next = [&](long long v) { return (mulMod(v, v, n) + c) % n; };
        long long x = 2, y = 2, d = 1;
        while (d == 1) {
            x = next(x);
            y = next(next(y));
            d = std::gcd(abs(x - y), n);
        }
        if (d != n) return d;  // d == n means this c failed
    }
}

void factorInto(long long n, vector<long long>& out) {
    if (n == 1) return;
    if (isPrime(n)) { out.push_back(n); return; }  // rho would never stop with success
    long long d = findFactor(n);
    factorInto(d, out);
    factorInto(n / d, out);
}

vector<long long> primeFactors(long long n) {
    vector<long long> out;
    factorInto(n, out);
    sort(out.begin(), out.end());
    return out;
}

int main() {
    using V = vector<long long>;
    assert(primeFactors(8051) == (V{83, 97}));
    assert(primeFactors(1).empty());
    assert(primeFactors(25) == (V{5, 5}));         // c = 1 fails here, c = 2 works
    assert(primeFactors(1024) == V(10, 2));
    assert(primeFactors(561) == (V{3, 11, 17}));   // a number that fools the simple Fermat test
    assert(primeFactors(600851475143LL) == (V{71, 839, 1471, 6857}));
    assert(primeFactors(999999943999999559LL) == (V{999999937, 1000000007}));
    // compare with trial division
    for (long long n = 2; n <= 20000; n++) {
        V expected;
        long long rest = n;
        for (long long p = 2; p * p <= rest; p++)
            while (rest % p == 0) { expected.push_back(p); rest /= p; }
        if (rest > 1) expected.push_back(rest);
        assert(primeFactors(n) == expected);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** About O(n^(1/4)) expected moves to split a number, under the random-function assumption (not a proven bound). Each move costs a gcd, O(log n). Miller-Rabin costs O(log n) multiplications for each base. Space is O(log n) for the factor list and the recursion.

**Edge cases:** `n = 1`; a prime `n`; even numbers; squares of primes; and overflow in `v * v`, which needs `__int128`.

**Follow-up:** "How can you make it faster?" Use **Brent's variant** of cycle finding, and multiply many differences modulo `n`, so that one gcd covers a whole batch.

## Common pitfalls

1. **Multiplying in `long long`.** `a * b % m` overflows when `m` is above about `3 * 10^9`. Use `(__int128)a * b % m`.
2. **Dividing both sides of a congruence.** From `6x = 4 (mod 10)` you may not write `3x = 2 (mod 10)`. Divide the modulus too: `3x = 2 (mod 5)`.
3. **Returning one solution when there are `g`.** After solving modulo `m / g`, add `m / g` again and again to get the others.
4. **Fermat's inverse with a composite modulus.** The formula `a^(m-2)` needs a prime `m`. For other moduli, use extended Euclid.
5. **Pollard rho on a prime, or giving up too early.** An odd prime cannot be split, so the loop over `c` never ends: test primality first. A gcd equal to `n` does not prove that `n` is prime: try another `c`.
6. **Overwriting baby steps.** `baby[value] = j` keeps the largest `j` when a value repeats, so the answer may not be the smallest. Use `emplace`.
7. **Baby-step giant-step with `gcd(a, m) > 1`.** The inverse of `a^s` does not exist. Use the extended version.

## Practice list

- [ ] [Factorial Trailing Zeroes](https://leetcode.com/problems/factorial-trailing-zeroes/) (LeetCode 172, Medium): the Legendre formula for 5.
- [ ] [Smallest Integer Divisible by K](https://leetcode.com/problems/smallest-integer-divisible-by-k/) (LeetCode 1015, Medium): follow the remainder of 1, 11, 111 and stop after `k` steps.
- [ ] [Check If It Is a Good Array](https://leetcode.com/problems/check-if-it-is-a-good-array/) (LeetCode 1250, Hard): the gcd of the whole array must be 1.
- [ ] [Preimage Size of Factorial Zeroes Function](https://leetcode.com/problems/preimage-size-of-factorial-zeroes-function/) (LeetCode 793, Hard): binary search on the Legendre count.
- [ ] [Abbreviating the Product of a Range](https://leetcode.com/problems/abbreviating-the-product-of-a-range/) (LeetCode 2117, Hard): count the factors 2 and 5 first.
- [ ] [Count Ways to Make Array With Product](https://leetcode.com/problems/count-ways-to-make-array-with-product/) (LeetCode 1735, Hard): factorize `k`, then place each prime's exponent with stars and bars.

## Interview questions

<details>
<summary><strong>Q1. When does a * x = b (mod m) have a solution, and how many?</strong></summary>

Let `g = gcd(a, m)`. A solution exists exactly when `g` divides `b`: every value `a * x - k * m` is a multiple of `g`, and extended Euclid produces `g` itself. Then exactly `g` solutions lie from 0 to `m - 1`, `m / g` apart.

</details>

<details>
<summary><strong>Q2. What makes RSA hard to break, and is the textbook version safe?</strong></summary>

An attacker who factors `n` gets `phi` and `d`, and no fast way to do that is known for a large `n`. The textbook version is not safe, because it is deterministic: equal messages give equal cipher texts. Real systems add random padding and use a tested library.

</details>

<details>
<summary><strong>Q3. Why does a gcd reveal a factor in Pollard rho?</strong></summary>

Modulo a hidden prime factor `p`, the sequence has only `p` values, so it repeats quickly. Then the difference of two terms is a multiple of `p`, and its gcd with `n` is at least `p`. Unless that gcd is `n` itself, it is a proper factor.

</details>

<details>
<summary><strong>Q4. How do you check that g is a primitive root of a prime p?</strong></summary>

I factorize `p - 1`. For `g` not divisible by `p`, and each distinct prime `q` in `p - 1`, I check that `g^((p-1)/q)` is not 1. The order of `g` divides `p - 1`, and if it were smaller, it would divide one of these exponents.

</details>
