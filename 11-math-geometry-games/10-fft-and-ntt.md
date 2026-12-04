# FFT and NTT

> **Level:** Expert · **Priority:** T3 · **Time:** 150 min · **Read first:** [Modular arithmetic](03-modular-arithmetic.md), [Divide and conquer](../06-recursion-backtracking-greedy/05-divide-and-conquer.md) · **Next:** [GCD counting and Mobius inversion](11-gcd-counting-and-mobius.md)

The Fast Fourier Transform (FFT) multiplies two polynomials in O(n log n) time instead of O(n^2). The Number Theoretic Transform (NTT) is the same algorithm with whole numbers. Interviews rarely ask for the code, but you should recognize the problems.

## Quick revision

- A **polynomial** is a sum such as `3 + 2x + 5x^2`. The numbers 3, 2 and 5 are its **coefficients**. Store it as the array `[3, 2, 5]`.
- Multiplying A and B: `c[k]` is the sum of `a[i] * b[k - i]`. This operation is called a **convolution**.
- The double loop is O(n * m). FFT is O(L log L), where L is the length of the result. Plan: coefficients to values (FFT), multiply the values one by one, values back to coefficients (inverse FFT).
- The evaluation points are the **n-th roots of unity**: n evenly spaced points on a circle.
- Split A into even and odd positions, `A(x) = E(x^2) + x * O(x^2)`. Then the **butterfly** is `A(w^k) = E + w^k * O` and `A(w^(k + n/2)) = E - w^k * O`.
- n must be a **power of two** and at least `len(A) + len(B) - 1`.
- Inverse FFT: use `w^-1` instead of `w`, then divide every entry by n.
- The iterative version first puts the input in **bit-reversed order**, then merges blocks of size 2, 4, 8 and so on.
- FFT uses `double`, so round with `llround`. NTT works modulo **998244353** = `119 * 2^23 + 1` with primitive root **3**.
- **Counting sums:** put the frequency of value v at position v. The product then counts the pairs for every sum.
- **Differences and sliding dot products:** reverse one array first.

## How to recognize it

Ask these five questions. If all the answers are yes, think of FFT or NTT.

1. Is every result built from **pairs**, one item from list A and one from list B?
2. Does the pair `(i, j)` land in slot `i + j`? (A difference or a shift also works, after you reverse one list.)
3. Do you need **every** slot, not only one target?
4. Do the contributions to a slot get **added**? (Counting is adding ones. Taking a maximum is not adding.)
5. Is the double loop too slow, while the largest slot index still fits in an array (up to a few million)?

| Words in the problem | What they tell you |
|---|---|
| "multiply two polynomials", "coefficients of the product" | Convolution, directly |
| "multiply two numbers with 100,000 digits" | Digits are coefficients. Convolve, then carry |
| "for every s, count the pairs with `a[i] + b[j] = s`" | Convolve the two frequency arrays |
| "for every difference d, count the pairs" | Reverse one frequency array, then convolve |
| "for every shift, the dot product of pattern and text" | Reverse the pattern, then convolve |
| "number of ways to get each total", with large tables | Multiply the polynomials of the independent parts |
| "modulo 998244353" | A strong hint that NTT is expected |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Find pairs with **one** target sum | [A hash map](../02-arrays-strings-hashing/04-hashing-patterns.md) | One slot costs O(n) on average. FFT computes all slots for nothing. |
| Values up to about 100, long arrays | A double loop over the **values**, as for [3Sum With Multiplicity](https://leetcode.com/problems/3sum-with-multiplicity/) | About 10,000 steps. FFT adds only code. |
| Numbers of a few hundred digits | [School multiplication](../02-arrays-strings-hashing/02-strings-from-zero.md) | Fast enough, far shorter. |
| "Which totals are possible?" with items chosen one by one | [Knapsack](../09-dynamic-programming/04-zero-one-knapsack.md), often with a `bitset` | Adding one item is a cheap shift. |
| "**Best** value for every total" | Knapsack or another DP | FFT can add contributions. It cannot take their maximum. |
| Subarrays with **one** target sum | [Prefix sums](../05-core-patterns/06-prefix-sums.md) | One pass will do. For **every** sum above 0, without negatives, count prefix-sum differences by FFT. |
| Slot is `a XOR b`, not `a + b` | A different transform, called Walsh-Hadamard | XOR does not add exponents. |

## 1. The idea in plain English

You have two boxes of cards. Box A holds the cards `1, 2, 2`. Box B holds `1, 3`. You take one card from each box. **For every possible sum, how many ways give it?**

Write each box as a polynomial. The **power** of x is the card value. The **coefficient** is how many such cards there are.

```text
A(x) = x + 2x^2          one card "1", two cards "2"
B(x) = x + x^3           one card "1", one card "3"

A(x) * B(x) = x^2 + 2x^3 + x^4 + 2x^5
```

Read the result: sum 2 happens once, sum 3 twice, sum 4 once and sum 5 twice. This works because `x^i * x^j = x^(i+j)`. **Multiplying polynomials adds the exponents, so it counts sums.**

The usual way to multiply takes every term of A times every term of B, and adds `a[i] * b[j]` into `c[i + j]`. With 100,000 terms on each side, that is 10 billion multiplications.

## 2. The plan: switch to values

You can describe a straight line in two ways: by its two coefficients, or by two points on it. In the same way, a polynomial with n coefficients is fixed by its values at n different points. (If two agreed at all n points, their difference would be 0 there. A nonzero polynomial with highest power below n has fewer than n such zeros.)

Multiplication is easy with values, because `C(x) = A(x) * B(x)` at every single x:

| x | 0 | 1 | 2 |
|---|---|---|---|
| `A(x) = 1 + 2x` | 1 | 3 | 5 |
| `B(x) = 3 + 4x` | 3 | 7 | 11 |
| `C(x)` | 3 | 21 | 55 |

C has three coefficients, so three points are enough. Indeed `C(x) = 3 + 10x + 8x^2`.

```mermaid
flowchart LR
    P["Coefficients of A and B"] -->|"FFT: O(n log n)"| V["Values at n points"]
    V -->|"multiply: O(n)"| W["Values of C"]
    W -->|"inverse FFT: O(n log n)"| C["Coefficients of C"]
```

The problem is speed. One by one, each value costs O(n), so n values cost O(n^2). The trick is to **choose the points cleverly**.

## 3. Roots of unity without heavy maths

A **complex number** `x + yi` is a point `(x, y)` on a flat sheet. Here i is a number with `i * i = -1`. You need one fact: for points on the circle of radius 1, **multiplying them adds their angles**.

So i, at 90 degrees, is a quarter turn. Doing it twice is a half turn, which is -1.

The **n-th roots of unity** are n evenly spaced points on this circle, starting at 1. Call the first step `w`. It is a turn of `360 / n` degrees, and the points are `1, w, w^2, ..., w^(n-1)`. Think of a clock hand that jumps by equal steps.

```text
n = 4, w = i                  n = 8, w is a 45 degree turn

           i = w
             |
 -1 = w^2 ---+--- 1 = w^0     8 points: the 4 of n = 4,
             |                plus the 4 halfway between them
          -i = w^3
```

Three facts make these points special. Here n is a power of two, at least 2.

| Fact | Meaning | Example with n = 4 |
|---|---|---|
| `w^n = 1` | n steps make a full turn | `i^4 = 1` |
| `w^(k + n/2) = -w^k` | opposite points differ only in sign | `i^3 = -i` |
| Squaring all n points gives the n/2 roots, each twice | the problem shrinks by half | squares of `1, i, -1, -i` are `1, -1, 1, -1` |

## 4. The split: even and odd positions

Take `A(x) = 1 + 2x + 3x^2 + 4x^3` and split it by even and odd positions:

```text
A(x) = (1 + 3x^2) + x * (2 + 4x^2)
A(x) = E(x^2)     + x * O(x^2)        with E(y) = 1 + 3y and O(y) = 2 + 4y
```

We want A at the four points `1, i, -1, -i`. Their squares are only `1` and `-1`. So E and O are needed at just two points: `E(1) = 4`, `E(-1) = -2`, `O(1) = 6`, `O(-1) = -2`.

| Point | Formula | Value |
|---|---|---|
| `1` | `E(1) + 1 * O(1)` | `4 + 6 = 10` |
| `-1` | `E(1) - 1 * O(1)` | `4 - 6 = -2` |
| `i` | `E(-1) + i * O(-1)` | `-2 - 2i` |
| `-i` | `E(-1) - i * O(-1)` | `-2 + 2i` |

Each computation of E and O is used **twice**, once with plus and once with minus. This pair of formulas is called a **butterfly**:

```text
A(w^k)       = E(w^(2k)) + w^k * O(w^(2k))
A(w^(k+n/2)) = E(w^(2k)) - w^k * O(w^(2k))      for k = 0 .. n/2 - 1
```

E and O are the same problem at half the size. So `T(n) = 2 T(n/2) + O(n)`, which is O(n log n), exactly as in merge sort.

## 5. Going back: the inverse FFT

The inverse is the same algorithm with two changes: **use `w^-1` (turn the other way), and divide every result by n.**

The reason is one fact. Take a number `r` with `r^n = 1`, and let `S = 1 + r + ... + r^(n-1)`.

- If `r = 1`, then S = n.
- If `r` is not 1, then `r * S` is the same list of terms shifted by one place, so `r * S = S`. Then `(r - 1) * S = 0`, so S = 0.

Now let `V[j] = C(w^j)`, and compute `sum over j of V[j] * w^(-jk)`. The coefficient `c[t]` gets multiplied by the sum S with `r = w^(t-k)`. That sum is n when `t = k`, and 0 otherwise. So only `n * c[k]` survives.

## 6. The iterative FFT and bit reversal

Recursion creates new arrays. The iterative version works inside one array. Watch where the recursive splits send the positions when n = 8:

```text
[0 1 2 3 4 5 6 7]
[0 2 4 6] [1 3 5 7]            even positions, then odd positions
[0 4] [2 6] [1 5] [3 7]        split again

final order:      0    4    2    6    1    5    3    7
in binary:      000  100  010  110  001  101  011  111
0..7 in binary: 000  001  010  011  100  101  110  111
```

The element at position i moves to the position whose bits are i **written backwards**. This is the **bit-reversal permutation**. After it, every block that must be merged lies side by side. You merge blocks of length 2, then 4, then 8.

Trace for `[1, 2, 3, 4]`. Bit reversal gives `[1, 3, 2, 4]`.

| Block length | w for this length | Butterflies | Array after |
|---|---|---|---|
| 2 | -1 | `1 +- 3`, then `2 +- 4` | `[4, -2, 6, -2]` |
| 4 | i | `4 +- 1*6`, then `-2 +- i*(-2)` | `[10, -2-2i, -2, -2+2i]` |

(`u +- v` means: write `u + v` in the first slot and `u - v` in the second.) The result matches the table in section 4.

## 7. NTT: the same algorithm with whole numbers

FFT computes with `double`, so tiny rounding errors appear. NTT removes them. It works with remainders modulo a prime p, and looks for a whole number that behaves like `w`.

Try p = 17 and n = 4. The number 4 works: its powers are `1, 4, 16, 13`, and `4^4 = 256` leaves remainder 1. Also 16 is the same as -1 modulo 17. So **4 plays the role of i**.

Multiply `(1 + 2x)` by `(3 + 4x)`, all modulo 17:

| Point x | 1 | 4 | 16 | 13 |
|---|---|---|---|---|
| `A(x) = 1 + 2x` | 3 | 9 | 16 | 10 |
| `B(x) = 3 + 4x` | 7 | 2 | 16 | 4 |
| `A(x) * B(x)` | 4 | 1 | 1 | 6 |

The inverse transform of `[4, 1, 1, 6]` uses `4^-1 = 13` as the step and multiplies by `n^-1 = 13` at the end. It returns `[3, 10, 8, 0]`, which is `3 + 10x + 8x^2`.

For real use, the prime is **p = 998244353**.

- `p - 1 = 119 * 2^23`, so it has an n-th root of unity for every power of two n up to `2^23 = 8388608`.
- 3 is a **primitive root** of p: its powers produce every remainder from 1 to p - 1.
- So `w = 3^((p - 1) / n)` repeats after exactly n steps.
- Division means multiplying by the inverse, `x^(p-2)` (Fermat, see [Modular arithmetic](03-modular-arithmetic.md)).

| | FFT | NTT |
|---|---|---|
| Numbers | complex `double` | integers modulo p |
| Errors | rounding | none |
| Result is correct when | the rounding error stays below 0.5 | you want it modulo p, or every true value is from 0 to p - 1 |

**How safe is `double`?** A rough rule of thumb, not a proof: it is safe while `max|a| * max|b| * length` is below about `10^14`. Beyond that, split each coefficient into a high and a low part, or run NTT with three primes and combine the results with the Chinese remainder theorem (see [Modular arithmetic](03-modular-arithmetic.md)).

## 8. Other questions that are convolutions

| Question | How to turn it into a product |
|---|---|
| Count pairs with `a[i] - b[j] = d` | Put value v of B at position `maxB - v`. Slot s then means `d = s - maxB`. |
| Values can be negative | Add an offset to make them non-negative. Subtract both offsets from the slot. |
| Dot product of a pattern (length m) at every shift of a text | Reverse the pattern. Shift s is at slot `s + m - 1`. |

A tiny sliding dot product: text `[1, 2, 3, 4]`, pattern `[5, 6]`. Reverse the pattern to `[6, 5]` and multiply. The product is `[6, 17, 28, 39, 20]`. Slots 1 to 3 hold the three shifts: `1*5 + 2*6 = 17`, then 28, then 39.

## 9. Solved problems

### P1. Multiply two polynomials with FFT (Classic, Hard)

**Problem:** Two non-empty integer arrays hold polynomial coefficients, where index i belongs to `x^i`. Return the coefficients of the product. Each array has at most 50,000 values, each from -1000 to 1000. ([LeetCode 3549](https://leetcode.com/problems/multiply-two-polynomials/), Hard, Premium, asks the same, and this class uses its signature.)

**Example:** `[1, 2]` and `[3, 4]` give `[3, 10, 8]`, because `(1 + 2x)(3 + 4x) = 3 + 10x + 8x^2`.

**Pattern:** FFT

**How to recognize it:** The statement says "product of polynomials". Every `a[i] * b[j]` is added into slot `i + j`, and all slots are needed.

**Brute force:** The double loop from section 1. O(n * m) time, up to 2.5 billion multiplications here.

**Key idea:** Evaluate both polynomials at the roots of unity, multiply the values, and transform back. The result has `len(A) + len(B) - 1` coefficients, so n must be at least that.

**Dry run:** the result has 3 coefficients, so n = 4.

| Point x | `A(x) = 1 + 2x` | `B(x) = 3 + 4x` | `C(x) = A(x) * B(x)` |
|---|---|---|---|
| `1` | `3` | `7` | `21` |
| `i` | `1 + 2i` | `3 + 4i` | `-5 + 10i` |
| `-1` | `-1` | `-1` | `1` |
| `-i` | `1 - 2i` | `3 - 4i` | `-5 - 10i` |

The inverse FFT of the last column is `[3, 10, 8, 0]`. For example, `c[0] = (21 + (-5 + 10i) + 1 + (-5 - 10i)) / 4 = 12 / 4 = 3`. Keep the first 3 entries.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

using Complex = complex<double>;

// Replaces a[k] by A(w^k). The size of a must be a power of two.
void fft(vector<Complex>& a, bool inverse) {
    int n = a.size();
    for (int i = 1, j = 0; i < n; i++) {  // j is always i with its bits reversed
        int bit = n >> 1;
        for (; j & bit; bit >>= 1) j ^= bit;  // add 1 to j, carrying from the top bit down
        j ^= bit;
        if (i < j) swap(a[i], a[j]);  // swap each pair only once
    }
    const double pi = acos(-1.0);
    for (int len = 2; len <= n; len *= 2) {
        double angle = (inverse ? -2 : 2) * pi / len;
        vector<Complex> roots(len / 2);
        // roots come from their angles: errors do not pile up
        for (int k = 0; k < len / 2; k++) roots[k] = polar(1.0, angle * k);
        for (int start = 0; start < n; start += len) {
            for (int k = 0; k < len / 2; k++) {
                Complex even = a[start + k];
                Complex odd = a[start + k + len / 2] * roots[k];
                a[start + k] = even + odd;  // the butterfly
                a[start + k + len / 2] = even - odd;
            }
        }
    }
    if (inverse)
        for (Complex& value : a) value /= (double)n;
}

class Solution {
public:
    vector<long long> multiply(vector<int>& poly1, vector<int>& poly2) {
        int resultSize = poly1.size() + poly2.size() - 1;
        int n = 1;
        while (n < resultSize) n *= 2;  // a smaller n would wrap high powers onto low ones
        vector<Complex> a(poly1.begin(), poly1.end()), b(poly2.begin(), poly2.end());
        a.resize(n);
        b.resize(n);
        fft(a, false);
        fft(b, false);
        for (int i = 0; i < n; i++) a[i] *= b[i];
        fft(a, true);
        vector<long long> result(resultSize);
        for (int i = 0; i < resultSize; i++) result[i] = llround(a[i].real());  // round, never truncate
        return result;
    }
};

vector<long long> schoolMultiply(const vector<int>& a, const vector<int>& b) {
    vector<long long> c(a.size() + b.size() - 1, 0);
    for (int i = 0; i < (int)a.size(); i++)
        for (int j = 0; j < (int)b.size(); j++) c[i + j] += (long long)a[i] * b[j];
    return c;
}

int main() {
    auto run = [](vector<int> a, vector<int> b) { return Solution().multiply(a, b); };
    assert(run({1, 2}, {3, 4}) == (vector<long long>{3, 10, 8}));
    assert(run({-7}, {6}) == (vector<long long>{-42}));             // n = 1
    assert(run({1, -1}, {1, 1}) == (vector<long long>{1, 0, -1}));  // terms cancel
    assert(run({1, 2, 3, 4}, {6, 5}) == (vector<long long>{6, 17, 28, 39, 20}));

    // Largest input: slot k receives min(k + 1, 99999 - k) pairs, each worth a million.
    vector<long long> big = run(vector<int>(50000, 1000), vector<int>(50000, 1000));
    assert(big.size() == 99999);
    for (int k = 0; k < 99999; k++) assert(big[k] == min(k + 1, 99999 - k) * 1000000LL);

    mt19937 random(1);
    for (int test = 0; test < 200; test++) {
        vector<int> a(1 + random() % 40), b(1 + random() % 40);
        for (int& v : a) v = (int)(random() % 2001) - 1000;
        for (int& v : b) v = (int)(random() % 2001) - 1000;
        assert(run(a, b) == schoolMultiply(a, b));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(L log L) time, where L is the result length. There are three transforms, each with log n rounds of n/2 butterflies. Computing the roots adds only O(n) per transform. O(n) space.

**Edge cases:** length 1; negative coefficients (`llround` handles them); trailing zeros stay in the result.

### P2. Multiply two big numbers (Classic, Hard)

**Problem:** Two non-negative integers are given as strings of 1 to 100,000 digits, with no leading zeros (except the number "0"). Return their product as a string. Big integer types are not allowed.

**Example:** `"47"` and `"36"` give `"1692"`.

**Pattern:** FFT

**How to recognize it:** A number is a polynomial evaluated at x = 10: `47 = 7 + 4 * 10`. The length of 100,000 digits rules out the school method.

**Brute force:** School multiplication, every digit with every digit. O(n * m) time, up to `10^10` digit pairs. With at most 200 digits, as in LeetCode 43, it is the right answer: see [Strings from zero](../02-arrays-strings-hashing/02-strings-from-zero.md).

**Key idea:** Store the digits **lowest first**, so index i means `10^i`. Convolve with FFT. A slot may now hold more than 9, so finish with one carry pass.

**Dry run:** `47 * 36`, so the digits are `[7, 4]` and `[6, 3]`.

| Slot | Convolution | Plus carry | Digit | New carry |
|---|---|---|---|---|
| 0 | `7*6 = 42` | 42 | 2 | 4 |
| 1 | `7*3 + 4*6 = 45` | 49 | 9 | 4 |
| 2 | `4*3 = 12` | 16 | 6 | 1 |
| 3 | (carry only) | 1 | 1 | 0 |

Read the digits from bottom to top: `1692`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

using Complex = complex<double>;

void fft(vector<Complex>& a, bool inverse) {
    int n = a.size();
    for (int i = 1, j = 0; i < n; i++) {
        int bit = n >> 1;
        for (; j & bit; bit >>= 1) j ^= bit;
        j ^= bit;
        if (i < j) swap(a[i], a[j]);
    }
    for (int len = 2; len <= n; len *= 2) {
        double angle = (inverse ? -2 : 2) * acos(-1.0) / len;
        vector<Complex> roots(len / 2);
        for (int k = 0; k < len / 2; k++) roots[k] = polar(1.0, angle * k);
        for (int start = 0; start < n; start += len)
            for (int k = 0; k < len / 2; k++) {
                Complex even = a[start + k], odd = a[start + k + len / 2] * roots[k];
                a[start + k] = even + odd;
                a[start + k + len / 2] = even - odd;
            }
    }
    if (inverse)
        for (Complex& value : a) value /= (double)n;
}

string multiply(const string& num1, const string& num2) {
    int resultSize = num1.size() + num2.size() - 1;
    int n = 1;
    while (n < resultSize) n *= 2;
    vector<Complex> a(n), b(n);
    // index i must hold the digit for 10^i, so read each string from its end
    for (int i = 0; i < (int)num1.size(); i++) a[i] = num1[num1.size() - 1 - i] - '0';
    for (int i = 0; i < (int)num2.size(); i++) b[i] = num2[num2.size() - 1 - i] - '0';
    fft(a, false);
    fft(b, false);
    for (int i = 0; i < n; i++) a[i] *= b[i];
    fft(a, true);

    string digits;  // lowest digit first
    long long carry = 0;
    for (int i = 0; i < resultSize || carry > 0; i++) {
        if (i < resultSize) carry += llround(a[i].real());
        digits += char('0' + carry % 10);
        carry /= 10;
    }
    while (digits.size() > 1 && digits.back() == '0') digits.pop_back();  // "0" times anything
    reverse(digits.begin(), digits.end());
    return digits;
}

int main() {
    assert(multiply("47", "36") == "1692");
    assert(multiply("0", "987654321") == "0");  // no leading zeros in the answer
    assert(multiply("5", "2") == "10");  // longer than the slots

    // All nines give the largest slots and carries: 99 * 99 = 9801, 999 * 999 = 998001.
    int k = 100000;
    string nines(k, '9');
    assert(multiply(nines, nines) == string(k - 1, '9') + "8" + string(k - 1, '0') + "1");

    mt19937 random(2);
    for (int test = 0; test < 300; test++) {
        long long x = random() % 1000000000, y = random() % 1000000000;  // product fits in long long
        assert(multiply(to_string(x), to_string(y)) == to_string(x * y));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** with L = total number of digits, O(L log L) time for the transforms and O(L) for the carry pass. O(L) space.

**Edge cases:** one factor is `"0"`; very unequal lengths; the final carry adds a digit.

**Follow-up:** "Can it be faster?" Put 3 digits in each slot (base 1000). The arrays become three times shorter. Slots stay below about `3.4 * 10^10`, still safe for `double`.

### P3. Count pairs with each possible sum using NTT (Classic, Advanced)

**Problem:** Given arrays `a` and `b` of non-negative integers, return for every s from 0 to `max(a) + max(b)` the number of index pairs `(i, j)` with `a[i] + b[j] = s`, modulo 998244353. Each array has 1 to 100,000 values, each at most 100,000.

**Example:** `a = [1, 2, 2]` and `b = [1, 3]` give `[0, 0, 1, 2, 1, 2]`. Sum 3 happens twice, because each of the two 2s pairs with the 1.

**Pattern:** FFT, Pair counting

**How to recognize it:** "For **each** possible sum, count the pairs". Lengths and values are both large, so even a double loop over distinct values is too slow. The modulus points to NTT.

**Brute force:** Try every pair: O(n * m), up to `10^10`.

**Key idea:** Build `freqA[v]` = how many times v appears in `a`, and the same for `b`. A pair of values u and v gives `freqA[u] * freqB[v]` pairs, all with sum `u + v`. So the answer is the convolution of the two frequency arrays.

**Dry run:** `freqA = [0, 1, 2]` and `freqB = [0, 1, 0, 1]`. The convolution adds up these non-zero products:

```text
u = 1, v = 1:  1 * 1 = 1 pair  into slot 2
u = 1, v = 3:  1 * 1 = 1 pair  into slot 4
u = 2, v = 1:  2 * 1 = 2 pairs into slot 3
u = 2, v = 3:  2 * 1 = 2 pairs into slot 5
```

The result has `3 + 4 - 1 = 6` slots, so NTT uses n = 8.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

const long long MOD = 998244353;  // 119 * 2^23 + 1, a prime with primitive root 3

long long power(long long base, long long exponent) {
    long long result = 1;
    for (; exponent > 0; exponent /= 2) {
        if (exponent % 2 == 1) result = result * base % MOD;
        base = base * base % MOD;
    }
    return result;
}

// The size of a must be a power of two, at most 2^23. Entries are in [0, MOD).
void ntt(vector<long long>& a, bool inverse) {
    int n = a.size();
    for (int i = 1, j = 0; i < n; i++) {  // bit-reversal order, as in the FFT
        int bit = n >> 1;
        for (; j & bit; bit >>= 1) j ^= bit;
        j ^= bit;
        if (i < j) swap(a[i], a[j]);
    }
    for (int len = 2; len <= n; len *= 2) {
        long long step = power(3, (MOD - 1) / len);  // plays the role of w
        if (inverse) step = power(step, MOD - 2);
        for (int start = 0; start < n; start += len) {
            long long root = 1;
            for (int k = 0; k < len / 2; k++) {
                long long even = a[start + k], odd = a[start + k + len / 2] * root % MOD;
                a[start + k] = (even + odd) % MOD;
                a[start + k + len / 2] = (even - odd + MOD) % MOD;  // never negative
                root = root * step % MOD;  // exact, so repeated multiplication is fine
            }
        }
    }
    if (inverse) {
        long long nInverse = power(n, MOD - 2);
        for (long long& value : a) value = value * nInverse % MOD;
    }
}

// a and b are non-empty, with a.size() + b.size() - 1 <= 2^23.
vector<long long> convolve(vector<long long> a, vector<long long> b) {
    int resultSize = a.size() + b.size() - 1;
    int n = 1;
    while (n < resultSize) n *= 2;
    a.resize(n);
    b.resize(n);
    ntt(a, false);
    ntt(b, false);
    for (int i = 0; i < n; i++) a[i] = a[i] * b[i] % MOD;
    ntt(a, true);
    a.resize(resultSize);
    return a;
}

vector<long long> frequencies(const vector<int>& values) {
    vector<long long> freq(*max_element(values.begin(), values.end()) + 1, 0);
    for (int v : values) freq[v]++;
    return freq;
}

// Both arrays are non-empty and hold non-negative values.
vector<long long> pairSums(const vector<int>& a, const vector<int>& b) {
    return convolve(frequencies(a), frequencies(b));
}

// One array, and each pair of indexes i < j counted once.
vector<long long> unorderedPairSums(const vector<int>& a) {
    vector<long long> freq = frequencies(a);
    vector<long long> count = convolve(freq, freq);
    for (int v = 0; v < (int)freq.size(); v++)
        count[2 * v] = (count[2 * v] - freq[v] + MOD) % MOD;  // remove i == j
    for (long long& value : count) value = value * ((MOD + 1) / 2) % MOD;  // halve: (i,j) and (j,i)
    return count;
}

int main() {
    assert(pairSums({1, 2, 2}, {1, 3}) == (vector<long long>{0, 0, 1, 2, 1, 2}));
    assert(pairSums({0}, {0}) == (vector<long long>{1}));
    // Pairs i < j: sums 3, 3, 4, 4, 5, 5. The single 3 cannot pair with itself.
    assert(unorderedPairSums({1, 2, 2, 3}) == (vector<long long>{0, 0, 0, 2, 2, 2, 0}));

    // The true count is 10^10, so we get 10^10 - 10 * MOD.
    vector<int> fives(100000, 5);
    assert(pairSums(fives, fives)[10] == 17556470);

    mt19937 random(3);
    for (int test = 0; test < 200; test++) {
        vector<int> a(1 + random() % 40), b(1 + random() % 40);
        for (int& v : a) v = random() % 30;
        for (int& v : b) v = random() % 30;
        int maxA = *max_element(a.begin(), a.end()), maxB = *max_element(b.begin(), b.end());
        vector<long long> both(maxA + maxB + 1, 0), single(2 * maxA + 1, 0);
        for (int x : a)
            for (int y : b) both[x + y]++;
        assert(pairSums(a, b) == both);
        for (int i = 0; i < (int)a.size(); i++)
            for (int j = i + 1; j < (int)a.size(); j++) single[a[i] + a[j]]++;
        assert(unorderedPairSums(a) == single);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** with V = the largest value, O(n + m + V log V) time: O(n + m) to count, then three transforms of size O(V). O(V) space.

**Edge cases:** the value 0; true counts above the modulus (if `n * m < 998244353`, every count is exact); pairs inside one array, where `i = j` must be removed.

**Follow-up:** "Count triples with `a[i] + b[j] + c[k] = s`." Convolve a second time with the frequencies of `c`.

## Common pitfalls

1. **Size too small.** With n = 2, `(1 + 2x)(3 + 4x)` gives `[11, 10]`: the `x^2` term wraps around to slot 0. Use a power of two that is at least `len(A) + len(B) - 1`.
2. **Truncating the result.** `(long long)a[i].real()` turns 2.9999999 into 2. Use `llround`.
3. **Forgetting to divide by n** after the inverse transform. Every answer is then n times too big.
4. **Building roots by repeated `w *= step`** in a large FFT. Rounding errors add up. Compute each root from its angle.
5. **Reading NTT output as an exact count** when the true value can reach 998244353. You only have the remainder.
6. **Using NTT code with modulus `10^9 + 7`.** `10^9 + 6` contains only one factor of 2, so the needed roots do not exist.
7. **Negative numbers in NTT.** Add MOD to negative inputs and after every subtraction. To read a small negative answer, subtract MOD from results above MOD / 2.

## Practice list

- [ ] [Pairs of Songs With Total Durations Divisible by 60](https://leetcode.com/problems/pairs-of-songs-with-total-durations-divisible-by-60/) (LeetCode 1010, Medium): count remainders. No transform needed.
- [ ] [Multiply Strings](https://leetcode.com/problems/multiply-strings/) (LeetCode 43, Medium): try your FFT, then compare it with the school method.
- [ ] [Number of Dice Rolls With Target Sum](https://leetcode.com/problems/number-of-dice-rolls-with-target-sum/) (LeetCode 1155, Medium): each die is a polynomial. Compare with the DP.
- [ ] [Number of Excellent Pairs](https://leetcode.com/problems/number-of-excellent-pairs/) (LeetCode 2354, Hard): drop duplicates, count numbers by set bits, then use two tiny loops.

## Interview questions

<details>
<summary><strong>Q1. How does FFT multiply two polynomials in O(n log n)?</strong></summary>

It evaluates both polynomials at n roots of unity, multiplies the values point by point, and applies the inverse transform. Evaluation is fast because A splits into even and odd parts, which are needed at only n/2 points. That gives `T(n) = 2 T(n/2) + O(n)`.

</details>

<details>
<summary><strong>Q2. Why roots of unity and not the points 1, 2, 3?</strong></summary>

We need points whose squares give half as many points, again at every level. The n-th roots of unity, for n a power of two, do that. Small integers do not, and their powers grow huge.

</details>

<details>
<summary><strong>Q3. When do you choose NTT over FFT?</strong></summary>

I choose NTT when the answer is wanted modulo an NTT-friendly prime such as 998244353, or when exact results matter and they stay below it. FFT takes signed numbers directly, but rounding errors limit the size of the results.

</details>

<details>
<summary><strong>Q4. The answer is needed modulo 10^9 + 7. What now?</strong></summary>

That prime does not have the roots NTT needs. One option is NTT with three friendly primes (such as 998244353, 167772161 and 469762049), then the Chinese remainder theorem to rebuild the true value before reducing it. Another is FFT with each coefficient split into a high and a low half, which keeps the numbers small enough for `double`.

</details>
