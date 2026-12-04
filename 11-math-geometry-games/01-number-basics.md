# Number Basics

> **Level:** Beginner · **Priority:** T1 · **Time:** 270 min · **Read first:** [Big-O From Zero](../00-start-here/03-big-o-from-zero.md) · **Next:** [Primes and the sieve](02-primes-and-sieve.md)

This chapter teaches the small number tools that interviews use again and again: reading digits, avoiding overflow, GCD, base conversion and a few formulas. Each tool is short. The hard part is seeing which one a question needs.

## Quick revision

- `n % 10` is the last digit of `n`. `n / 10` removes the last digit.
- To build a number from digits, from left to right: `value = value * base + digit`.
- To write a number in a base: take `n % base`, then `n /= base`, until `n` is 0. Then reverse the digits. Use `do ... while`, so that 0 gives `"0"`.
- In C++, `/` drops the fraction (rounds toward zero), and `%` keeps the sign of the left side: `-7 % 3` is `-1`.
- A 32-bit `int` holds `-2147483648` to `2147483647`. Check for overflow **before** the operation.
- Euclid: `gcd(a, b) = gcd(b, a % b)`, and `gcd(a, 0) = a`. It takes O(log min(a, b)) steps.
- `lcm(a, b) = a / gcd(a, b) * b`. Divide first, and use `long long`.
- `a*x + b*y = c` has integer solutions exactly when `gcd(a, b)` divides `c` (for `a`, `b` not both 0). Extended Euclid finds `x` and `y`.
- Excel columns are base 26 with digits 1 to 26 and no zero. Subtract 1 before each `%`.
- Trailing zeros of `n!` = `n/5 + n/25 + n/125 + ...`.
- `1 + 2 + ... + n = n(n+1)/2`. Any evenly spaced sum is `(first + last) * count / 2`.
- Newton square root, for `n >= 1`: start at `x = n`, then repeat `x = (x + n/x) / 2` while `x > n/x`.
- In long division, a repeated **remainder** means the decimal digits repeat.
- For a positive number, repeating the digit sum until one digit is left gives `1 + (n - 1) % 9`.
- A palindrome is fixed by its first half. For the closest one, try the half and the half plus or minus 1, then `99...9` and `100...001`.

## How to recognize it

Ask these three questions. If all three answers are yes, one of the tools in this chapter probably solves the problem.

1. Is the main input just a few numbers, or strings that stand for numbers, and not a collection you must search?
2. Does the question ask about the number itself: its digits, its divisors, another way to write it, or a total with a regular step?
3. Is there a way to make the number much smaller at each step (`/ 10`, `/ base`, `%`), or a formula that needs no loop?

Then pick the tool:

```mermaid
flowchart TD
    A["A question about numbers"] --> B{"What does it ask about?"}
    B -->|"single digits"| C["% 10 and / 10 loop"]
    B -->|"another writing system"| D["base conversion"]
    B -->|"sharing, equal pieces, meeting again"| E["GCD or LCM"]
    B -->|"factors inside a product"| F["count each factor"]
    B -->|"evenly spaced total"| G["series formula"]
    B -->|"square root, no library"| H["Newton or binary search"]
```

| Words in the problem | What they tell you |
|---|---|
| "sum of the digits", "reverse the digits", "without converting to a string" | A digit loop with `% 10` and `/ 10` |
| "32-bit signed integer range", "return 0 if it overflows" | Check before you multiply or add |
| "repeat until the result has one digit" | Digit root: the remainder after dividing by 9 |
| "largest size that divides both", "split into equal groups with nothing left" | GCD |
| "smallest number divisible by both", "when do they meet again" | LCM |
| "measure exactly t", steps of size x and y that you can add **and** subtract | `t` must be a multiple of `gcd(x, y)`. Check size limits too |
| "find integers x and y with ax + by = c" | Extended Euclid |
| "base k", "binary string", "A, B, ..., Z, AA, AB" | Base conversion |
| "all digits are 1 in base k" | The sum `1 + k + k^2 + ...`: try each length, binary search `k` |
| "closest palindrome" to a huge number | Mirror the first half and its two neighbours |
| "trailing zeroes" of a product or factorial | Count the factors 2 and 5 |
| "only prime factors 2, 3 and 5" | Divide each factor out until you cannot |
| "decimal form", "repeating part" | Long division, and remember each remainder |
| "integer square root", "do not use a built-in function" | Newton's method or binary search |
| "sum of 1 to n", "sum of all multiples of k", "staircase rows" | Arithmetic series formula |
| `n` up to 10^9 or more | A loop over all values up to `n` is risky. Aim for O(log n), O(sqrt n) or a formula |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| All primes up to n, or many numbers to factorize | [Primes and the sieve](02-primes-and-sieve.md) | A sieve shares the work between all the numbers. |
| "answer modulo 10^9 + 7", huge powers | [Modular arithmetic](03-modular-arithmetic.md) | The true value does not fit in any normal type. You work with remainders. |
| Add or multiply numbers with hundreds of digits | [Strings from zero](../02-arrays-strings-hashing/02-strings-from-zero.md) | No integer type holds them. You work column by column on the text. |
| "count the numbers in [1, n] whose digits ...", n huge | [Digit DP](../09-dynamic-programming/13-digit-dp.md) | One digit loop describes one number. Here you must count many numbers at once. |
| "how many ways to choose or arrange" | [Combinatorics](04-combinatorics.md) | You count selections, not digits or divisors. |
| Make a total with coins that you can only **add** | [Unbounded knapsack](../09-dynamic-programming/05-unbounded-knapsack.md) | With coins 3 and 5 you cannot make 4, although `gcd(3, 5) = 1` divides 4. The GCD test needs subtraction too. |
| "k-th number divisible by a or b", k up to 10^9 | [Binary search on the answer](../04-sorting-searching/07-binary-search-on-answer.md) | You use LCM to count, but binary search finds the number. |
| A digit rule that may loop forever | [Fast and slow pointers](../05-core-patterns/03-fast-and-slow-pointers.md) | The real task is to detect a cycle. |
| "set bits", "XOR", "power of two" | [Bit manipulation](../05-core-patterns/17-bit-manipulation.md) | Base 2 has faster special tools. |

## 1. The idea in plain English

Think of the distance counter in a car. It is a row of wheels, and each wheel shows one digit. You can read the wheel on the far right, then cover it and read the next one.

In code, `% 10` reads the right wheel. `/ 10` covers it. Here is `n = 4726`:

| Step | n before | digit = n % 10 | n after n / 10 |
|---|---|---|---|
| 1 | 4726 | 6 | 472 |
| 2 | 472 | 2 | 47 |
| 3 | 47 | 7 | 4 |
| 4 | 4 | 4 | 0 |

The digits come out **from right to left**. The loop runs once for each digit. A number `n` has about log10(n) digits, so the loop costs O(log n).

## 2. Working with digits

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int digitSum(long long n) {  // needs n >= 0
    int sum = 0;
    while (n > 0) {
        sum += n % 10;
        n /= 10;
    }
    return sum;
}

int digitCount(long long n) {  // needs n >= 0
    int count = 0;
    do {  // the body runs at least once, because 0 has one digit
        count++;
        n /= 10;
    } while (n > 0);
    return count;
}

int main() {
    assert(digitSum(4726) == 19);
    assert(digitSum(0) == 0);
    assert(digitSum(999999999999LL) == 108);  // twelve nines
    assert(digitCount(4726) == 4);
    assert(digitCount(0) == 1);
    assert(digitCount(1000) == 4);  // zeros inside a number are digits too

    // C++ rounds division toward zero, and % keeps the sign of the left side.
    assert(-123 / 10 == -12);
    assert(-123 % 10 == -3);
    assert(-7 % 3 == -1);
    assert(((-7 % 3) + 3) % 3 == 2);  // the usual fix when you need 0, 1 or 2
    cout << "All tests passed\n";
}
```

## 3. Integer overflow

**Overflow** means that a result is too big or too small for its type.

| Type | Range on common systems | Roughly |
|---|---|---|
| `int` (32 bits) | -2147483648 to 2147483647 | plus or minus 2 * 10^9 |
| `unsigned int` (32 bits) | 0 to 4294967295 | 4 * 10^9 |
| `long long` (64 bits) | -9223372036854775808 to 9223372036854775807 | plus or minus 9 * 10^18 |

Overflow of a signed type is **undefined behaviour**: the C++ standard promises nothing about the result. Unsigned types wrap around instead: one more than the largest value is 0. For scale, `12!` is the largest factorial that fits in `int`, and `20!` is the largest that fits in `long long`.

You have two safe choices:

1. Compute in a bigger type, then compare with the limits.
2. If no bigger type is allowed, **rearrange the test** so that nothing overflows. Instead of `a + b > INT_MAX`, write `a > INT_MAX - b`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// All three need a >= 0 and b >= 0.
bool addOverflows(int a, int b) { return a > INT_MAX - b; }
bool multiplyOverflows(int a, int b) { return b != 0 && a > INT_MAX / b; }
bool appendDigitOverflows(int value, int digit) {  // value * 10 + digit, digit 0 to 9
    return value > INT_MAX / 10 || (value == INT_MAX / 10 && digit > INT_MAX % 10);
}

int main() {
    assert(!addOverflows(INT_MAX - 1, 1));
    assert(addOverflows(INT_MAX, 1));
    assert(!multiplyOverflows(46340, 46340));  // 2147395600 fits
    assert(multiplyOverflows(46341, 46341));   // 2147488281 does not
    assert(!multiplyOverflows(INT_MAX, 0));
    assert(!appendDigitOverflows(214748364, 7));  // exactly INT_MAX
    assert(appendDigitOverflows(214748364, 8));
    assert(appendDigitOverflows(214748365, 0));

    long long product = 100000LL * 100000;  // LL makes the multiplication itself 64-bit
    assert(product == 10000000000LL);
    cout << "All tests passed\n";
}
```

Three traps hide here:

- `long long p = a * b;` with two `int` values still multiplies in `int`. Write `(long long)a * b`.
- `-INT_MIN`, `abs(INT_MIN)` and `INT_MIN / -1` all overflow, because `+2147483648` does not fit.
- A middle point is safer as `lo + (hi - lo) / 2` than as `(lo + hi) / 2`, for `0 <= lo <= hi`.

## 4. GCD and LCM

The **greatest common divisor** (GCD) of two numbers is the largest number that divides both with no remainder. For 48 and 18 it is 6.

### Euclid's algorithm

Picture a floor of size 48 by 18. You want the largest square tile that covers it with no cutting. Cut off the biggest squares you can, again and again:

```text
+------------------+------------------+------------+
|                  |                  |            |
|                  |                  |  12 x 12   |
|     18 x 18      |     18 x 18      |            |
|                  |                  +------+-----+
|                  |                  | 6x6  | 6x6 |
+------------------+------------------+------+-----+
```

The last square size, 6, fits all the earlier pieces. Each cut is one `%` operation:

| Step | a | b | a % b | In the picture |
|---|---|---|---|---|
| 1 | 48 | 18 | 12 | two 18 x 18 squares, a strip 12 wide remains |
| 2 | 18 | 12 | 6 | one 12 x 12 square, a strip 6 high remains |
| 3 | 12 | 6 | 0 | two 6 x 6 squares fill it exactly |
| stop | 6 | 0 | | the GCD is 6 |

If you start with `a < b`, as in `gcd(18, 48)`, the first step only swaps them: `18 % 48 = 18`.

**Why it works.** Write `a = q * b + r`, where `r = a % b`.

- If `d` divides `a` and `b`, then `d` divides `r = a - q * b`.
- If `d` divides `b` and `r`, then `d` divides `a = q * b + r`.

So the pairs `(a, b)` and `(b, r)` have exactly the same common divisors. Their greatest one is the same.

**Why it is fast.** When `a >= b > 0`, the remainder `a % b` is less than half of `a`. If `b` is at most `a / 2`, the remainder is smaller than `b`. If `b` is larger, the remainder is `a - b`, also less than `a / 2`. So every two steps at least halve the numbers, and the cost is O(log min(a, b)).

### LCM

The **least common multiple** (LCM) is the smallest positive number that both numbers divide. For 4 and 6 it is 12. For two positive numbers, `gcd * lcm = a * b`. So:

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long gcdOf(long long a, long long b) {  // needs a >= 0 and b >= 0
    while (b != 0) {
        long long remainder = a % b;
        a = b;
        b = remainder;
    }
    return a;
}

long long lcmOf(long long a, long long b) {  // needs a >= 0 and b >= 0
    if (a == 0 || b == 0) return 0;          // also avoids dividing by gcd(0, 0) = 0
    return a / gcdOf(a, b) * b;              // divide first, so the middle value stays small
}

long long gcdOfAll(const vector<int>& nums) {  // needs values >= 0
    long long result = 0;                      // gcd(0, x) = x, so 0 is a safe start
    for (int value : nums) result = gcdOf(result, value);
    return result;
}

int main() {
    assert(gcdOf(48, 18) == 6);
    assert(gcdOf(18, 48) == 6);
    assert(gcdOf(7, 0) == 7);
    assert(gcdOf(13, 8) == 1);  // 1 means the two numbers are "coprime"
    assert(lcmOf(4, 6) == 12);
    assert(lcmOf(0, 5) == 0);
    assert(lcmOf(100000, 99999) == 9999900000LL);  // does not fit in int
    assert(gcdOfAll({12, 18, 30}) == 6);
    assert(gcd(48, 18) == 6 && lcm(4, 6) == 12);   // the C++17 library versions
    cout << "All tests passed\n";
}
```

C++17 gives you `std::gcd` and `std::lcm` in `<numeric>`. Use them, but be ready to write the loop by hand.

For three or more numbers, combine them two at a time: `lcm(lcm(a, b), c)`. The formula `a * b * c / gcd` is wrong. For 2, 4 and 8 it gives 32, but the LCM is 8.

## 5. Writing numbers in other bases

In **base** `b`, each position is worth `b` times the position to its right. The digits run from 0 to `b - 1`. Above base 10, the letters `A`, `B`, ... stand for 10, 11, ...

```text
base 10:   305 = 3*100 + 0*10 + 5*1             = 305
base  2:  1101 = 1*8 + 1*4 + 0*2 + 1*1          = 13
base 16:    2A = 2*16 + 10*1                    = 42
```

There are two directions:

| Direction | Rule | On the number 13 and base 2 |
|---|---|---|
| Text to value | Read left to right: `value = value * b + digit` | `1101`: 0, 1, 3, 6, 13 |
| Value to text | Take `n % b`, then `n /= b`. Reverse at the end | remainders 1, 0, 1, 1, reversed `1101` |

[P8](#p8-base-conversion-classic-easy) has the full code.

## 6. Arithmetic series tricks

An **arithmetic series** is a sum of numbers with the same step between neighbours. Pair the first with the last, the second with the second last, and so on. Every pair has the same total.

```text
 1 +  2 +  3 + ... + 98 + 99 + 100
 1 + 100 = 101,  2 + 99 = 101,  ...  50 pairs, so 50 * 101 = 5050
```

| You want | Formula | Example |
|---|---|---|
| `1 + 2 + ... + n` | `n * (n + 1) / 2` | n = 100 gives 5050 |
| First `n` odd numbers | `n * n` | 1 + 3 + 5 + 7 = 16 |
| Any evenly spaced sum | `(first + last) * count / 2` | 3 + 7 + 11 + 15 = 18 * 4 / 2 = 36 |
| Sum of multiples of `k` up to `n` | `k * m * (m + 1) / 2`, with `m = n / k` | k = 3, n = 10 gives 3 + 6 + 9 = 18 |
| Count of multiples of `k` in `[lo, hi]`, `lo >= 1` | `hi / k - (lo - 1) / k` | k = 3 in [4, 13]: 4 - 1 = 3 |
| `a / b` rounded up, `a >= 0`, `b > 0` | `a / b + (a % b != 0)` | 7 / 3 rounds up to 3 |

To sum the multiples of 3 **or** 5, add both sums and subtract the multiples of 15, because you counted them twice. A sum also finds one missing value: if an array holds `n` different numbers from `0..n`, the missing one is `n(n+1)/2` minus the array sum.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long sumTo(long long n) { return n * (n + 1) / 2; }  // needs 0 <= n <= 3 * 10^9
long long sumOfMultiples(long long n, long long k) { return k * sumTo(n / k); }  // k >= 1
long long sumOfThreeOrFive(long long n) {
    return sumOfMultiples(n, 3) + sumOfMultiples(n, 5) - sumOfMultiples(n, 15);
}

int main() {
    assert(sumTo(100) == 5050);
    assert(sumTo(0) == 0);
    assert(sumTo(1000000000) == 500000000500000000LL);
    assert(sumOfMultiples(10, 3) == 18);
    assert(sumOfThreeOrFive(15) == 60);  // 3+5+6+9+10+12+15, with 15 counted once
    assert(sumOfThreeOrFive(2) == 0);
    cout << "All tests passed\n";
}
```

## 7. Square root with Newton's method

You want the **integer square root** of `n`: the largest `r` with `r * r <= n`.

Think of a rectangle with area `n`. If one side is `x`, the other side is `n / x`. If `x` is too long, then `n / x` is too short, and the true square side lies between them. So take the average: `x = (x + n / x) / 2`.

For `n = 26`, starting at `x = n`:

| x | n / x | x > n / x? | new x |
|---|---|---|---|
| 26 | 1 | yes | 13 |
| 13 | 2 | yes | 7 |
| 7 | 3 | yes | 5 |
| 5 | 5 | no, stop | |

The answer is 5, because `25 <= 26 < 36`.

**Why it stops at the right value.** Let `r` be the true answer and `x` be positive.

- `x > n / x` (integer division) is true exactly when `x * x > n`, which means `x > r`. In that case the new `x` is smaller than the old one.
- The new `x` is never below `r`. The real average of `x` and `n / x` is at least the square root of `n`, and dropping the fraction cannot take it below `r`.

So `x` falls, never passes `r`, and the loop ends exactly at `r`. Far from the answer, `x` shrinks by a constant factor each step. Near the answer, the number of correct digits roughly doubles each step. The total is at most O(log n) steps.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int integerSqrt(int n) {  // needs n >= 0
    if (n < 2) return n;  // also avoids dividing by zero when n = 0
    long long x = n;      // x + n / x can be INT_MAX + 1 in the first step
    while (x > n / x) x = (x + n / x) / 2;
    return (int)x;
}

double realSqrt(double a) {  // for 0 <= a <= 10^12
    double x = max(a, 1.0);
    // A fixed number of steps. Waiting for x * x == a may never end with doubles.
    for (int step = 0; step < 100; step++) x = (x + a / x) / 2;
    return x;
}

int main() {
    assert(integerSqrt(26) == 5);
    assert(integerSqrt(0) == 0);
    assert(integerSqrt(3) == 1);
    assert(integerSqrt(2147395600) == 46340);  // 46340 * 46340 exactly
    assert(integerSqrt(2147395599) == 46339);
    assert(integerSqrt(INT_MAX) == 46340);
    for (long long n = 0; n <= 100000; n++) {
        long long r = integerSqrt((int)n);
        assert(r * r <= n && (r + 1) * (r + 1) > n);
    }
    assert(fabs(realSqrt(2.0) - 1.41421356237) < 1e-9);
    assert(fabs(realSqrt(0.25) - 0.5) < 1e-9);
    assert(realSqrt(0.0) < 1e-9);
    cout << "All tests passed\n";
}
```

[Binary search basics](../04-sorting-searching/06-binary-search-basics.md) solves the same task with binary search.

## 8. Solved problems

### P1. Fizz Buzz ([LeetCode 412](https://leetcode.com/problems/fizz-buzz/), Easy)

**Problem:** For each number from 1 to `n`, output `"Fizz"` if 3 divides it, `"Buzz"` if 5 divides it, `"FizzBuzz"` if both do, and otherwise the number as text.

**Example:** `n = 5` gives `["1", "2", "Fizz", "4", "Buzz"]`. With `n = 15`, the last word is `"FizzBuzz"`.

**Pattern:** Simulation

**How to recognize it:** The statement gives you the rules directly. There is nothing to optimize. "Divisible by" means `%`.

**Key idea:** Build the word piece by piece. Add `"Fizz"` for 3, then `"Buzz"` for 5. The number 15 gets both with no special case. If the word is still empty, use the number.

**Dry run:** some steps for `n = 15`.

| i | i % 3 == 0 | i % 5 == 0 | Output |
|---|---|---|---|
| 3 | yes | no | `Fizz` |
| 5 | no | yes | `Buzz` |
| 7 | no | no | `7` |
| 15 | yes | yes | `FizzBuzz` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<string> fizzBuzz(int n) {
        vector<string> answer;
        for (int i = 1; i <= n; i++) {
            string word;
            if (i % 3 == 0) word += "Fizz";
            if (i % 5 == 0) word += "Buzz";
            if (word.empty()) word = to_string(i);
            answer.push_back(word);
        }
        return answer;
    }
};

int main() {
    Solution solution;
    assert((solution.fizzBuzz(5) == vector<string>{"1", "2", "Fizz", "4", "Buzz"}));
    assert((solution.fizzBuzz(1) == vector<string>{"1"}));
    vector<string> result = solution.fizzBuzz(30);
    assert(result[14] == "FizzBuzz" && result[29] == "FizzBuzz" && result[8] == "Fizz");
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one short step per number. O(1) extra space, not counting the output.

**Follow-up:** "Add `Bazz` for 7." One more `if` line is enough. With many rules, keep a list of (divisor, word) pairs and loop over it.

### P2. Palindrome Number ([LeetCode 9](https://leetcode.com/problems/palindrome-number/), Easy)

**Problem:** Decide whether the integer `x` reads the same from left to right and from right to left.

**Example:** `121` gives `true`. `-121` gives `false`, because the minus sign is only on the left.

**Pattern:** Number theory

**How to recognize it:** The question is about the digits of one number. A common follow-up bans converting it to a string.

**Brute force:** Convert to a string and compare it with its reverse. O(d) time and O(d) space for `d` digits.

**Key idea:** Reverse only the **right half**. Move digits from `x` into `half` until `half >= x`. A half-length number cannot overflow. For an even number of digits, a palindrome ends with `x == half`. For an odd number, `half` also holds the middle digit, so compare `x == half / 10`.

Reject first: negative numbers, and numbers that end in 0 (except 0 itself). Without the second check, `10` ends with `x = 0` and `half = 1`, and `half / 10` equals `x`.

**Dry run:** `x = 12321`.

| Step | half | x | half >= x? |
|---|---|---|---|
| start | 0 | 12321 | no |
| 1 | 1 | 1232 | no |
| 2 | 12 | 123 | no |
| 3 | 123 | 12 | yes, stop |

`x == half / 10` is `12 == 12`, so the answer is `true`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool isPalindrome(int x) {
        // A final 0 would need a leading 0, which only the number 0 has.
        if (x < 0 || (x != 0 && x % 10 == 0)) return false;
        int half = 0;
        while (x > half) {
            half = half * 10 + x % 10;
            x /= 10;
        }
        return x == half || x == half / 10;  // even length, or odd length
    }
};

int main() {
    Solution solution;
    assert(solution.isPalindrome(121));
    assert(!solution.isPalindrome(-121));
    assert(!solution.isPalindrome(10));
    assert(solution.isPalindrome(0));
    assert(solution.isPalindrome(1221));
    assert(solution.isPalindrome(2147447412));  // large, near the int limit
    assert(!solution.isPalindrome(INT_MAX));
    cout << "All tests passed\n";
}
```

**Complexity:** O(log x) time, because the loop handles about half of the digits. O(1) space.

### P3. Add Digits ([LeetCode 258](https://leetcode.com/problems/add-digits/), Easy)

**Problem:** Replace a non-negative integer by the sum of its digits, again and again, until one digit is left. Return that digit.

**Example:** `38` gives `2`, because 3 + 8 = 11 and 1 + 1 = 2.

**Pattern:** Number theory

**How to recognize it:** "Add the digits until one remains" is called the **digit root**. A follow-up that asks for O(1) time tells you there is a formula.

**Brute force:** Run the two loops as written. Each round makes the number much smaller, so this is already fast.

**Key idea:** A number and its digit sum leave the same remainder when divided by 9. The reason: `10`, `100`, `1000` are each 1 more than a multiple of 9. So `38 = 3 * (9 + 1) + 8`, which is a multiple of 9 plus `3 + 8`. The final digit of a positive number is therefore the value from 1 to 9 with the same remainder: `1 + (num - 1) % 9`. Zero stays zero.

**Dry run:**

| Value | Digit sum | Value % 9 |
|---|---|---|
| 38 | 11 | 2 |
| 11 | 2 | 2 |
| 2 | one digit, stop | 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int addDigits(int num) {
        if (num == 0) return 0;
        return 1 + (num - 1) % 9;  // maps multiples of 9 to 9, not to 0
    }
};

int addDigitsByLoop(int num) {
    while (num >= 10) {
        int sum = 0;
        for (; num > 0; num /= 10) sum += num % 10;
        num = sum;
    }
    return num;
}

int main() {
    Solution solution;
    assert(solution.addDigits(38) == 2);
    assert(solution.addDigits(0) == 0);
    assert(solution.addDigits(18) == 9);      // a multiple of 9
    assert(solution.addDigits(INT_MAX) == 1); // digit sum 46, then 10, then 1
    for (int num = 0; num <= 5000; num++) assert(solution.addDigits(num) == addDigitsByLoop(num));
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time and space with the formula. The loop version takes O(log num) time.

### P4. Excel Sheet Column Number ([LeetCode 171](https://leetcode.com/problems/excel-sheet-column-number/), Easy)

**Problem:** Spreadsheet columns are named `A` to `Z`, then `AA`, `AB` and so on. Given a name, return its column number, where `A` is 1.

**Example:** `"ZY"` gives `701`, because `Z` is 26, `Y` is 25, and 26 * 26 + 25 = 701.

**Pattern:** Number theory

**How to recognize it:** Letters that continue `Z`, `AA`, `AB` are a number written in base 26. You are asked for its value.

**Key idea:** Read left to right: `value = value * 26 + digit`, where `A` is 1 and `Z` is 26.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int titleToNumber(string columnTitle) {
        int value = 0;  // the problem guarantees that the answer fits in int
        for (char letter : columnTitle) value = value * 26 + (letter - 'A' + 1);
        return value;
    }
};

int main() {
    Solution solution;
    assert(solution.titleToNumber("A") == 1);
    assert(solution.titleToNumber("AB") == 28);
    assert(solution.titleToNumber("ZY") == 701);
    assert(solution.titleToNumber("Z") == 26);
    assert(solution.titleToNumber("AA") == 27);
    assert(solution.titleToNumber("FXSHRXW") == INT_MAX);  // the largest allowed name
    cout << "All tests passed\n";
}
```

**Complexity:** O(L) time for a name of length L. O(1) space.

### P5. Excel Sheet Column Title ([LeetCode 168](https://leetcode.com/problems/excel-sheet-column-title/), Easy)

**Problem:** The reverse of P4: given a column number (at least 1), return its name.

**Example:** `28` gives `"AB"`.

**Pattern:** Number theory

**How to recognize it:** Writing a number with letters is base conversion. The special point is that there is **no zero digit**.

**Key idea:** Normal base 26 uses digits 0 to 25. Here the digits are 1 to 26. Subtract 1 before taking the remainder. Then 0 to 25 maps to `A` to `Z`: if `n = 26q + d` with `d` from 1 to 26, then `n - 1 = 26q + (d - 1)`.

**Dry run:** `n = 701`.

| n | n - 1 | (n - 1) % 26 | Letter | new n = (n - 1) / 26 |
|---|---|---|---|---|
| 701 | 700 | 24 | `Y` | 26 |
| 26 | 25 | 25 | `Z` | 0 |

The letters came out right to left, so reverse `YZ` to get `ZY`. Without the `- 1`, `n = 26` would give remainder 0, which has no letter.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    string convertToTitle(int columnNumber) {
        string title;
        while (columnNumber > 0) {
            columnNumber--;  // shift the digits from 1..26 to 0..25
            title += char('A' + columnNumber % 26);
            columnNumber /= 26;
        }
        reverse(title.begin(), title.end());
        return title;
    }
};

int main() {
    Solution solution;
    assert(solution.convertToTitle(28) == "AB");
    assert(solution.convertToTitle(1) == "A");
    assert(solution.convertToTitle(26) == "Z");
    assert(solution.convertToTitle(52) == "AZ");
    assert(solution.convertToTitle(701) == "ZY");
    assert(solution.convertToTitle(703) == "AAA");  // the first three-letter name
    assert(solution.convertToTitle(INT_MAX) == "FXSHRXW");
    cout << "All tests passed\n";
}
```

**Complexity:** O(log n) time, one step per letter. O(log n) space for the name.

### P6. Ugly Number ([LeetCode 263](https://leetcode.com/problems/ugly-number/), Easy)

**Problem:** A positive integer is **ugly** if it has no prime factor other than 2, 3 and 5. Decide whether `n` is ugly.

**Example:** `60 = 2 * 2 * 3 * 5` is ugly. `14 = 2 * 7` is not. `1` is ugly, because it has no prime factors.

**Pattern:** Number theory

**How to recognize it:** A **prime** is a number above 1 that only 1 and itself divide. The question limits which **prime factors** (divisors that are primes) a number may have, and the list is tiny. You can remove them one by one.

**Brute force:** Test every divisor up to `n` and check that each prime one is 2, 3 or 5. That is far too slow near 2 billion.

**Key idea:** Divide by 2 while possible, then by 3, then by 5. If only 1 is left, nothing else was inside.

**Dry run:** `n = 60`: dividing by 2 gives 30, then 15. Dividing by 3 gives 5. Dividing by 5 gives 1. The answer is `true`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool isUgly(int n) {
        if (n <= 0) return false;  // 0 % 2 == 0 forever, so this check also stops a hang
        for (int factor : {2, 3, 5}) {
            while (n % factor == 0) n /= factor;
        }
        return n == 1;
    }
};

int main() {
    Solution solution;
    assert(solution.isUgly(60));
    assert(solution.isUgly(1));
    assert(!solution.isUgly(14));
    assert(!solution.isUgly(0));
    assert(!solution.isUgly(-6));
    assert(!solution.isUgly(INT_MIN));
    assert(solution.isUgly(1 << 30));
    assert(solution.isUgly(1000000000));  // 2^9 * 5^9
    cout << "All tests passed\n";
}
```

**Complexity:** O(log n) time, because each division at least halves `n`. O(1) space.

**Follow-up:** "Find the n-th ugly number." That is a different technique, solved in [K-way merge](../05-core-patterns/16-k-way-merge.md).

### P7. Greatest Common Divisor of Strings ([LeetCode 1071](https://leetcode.com/problems/greatest-common-divisor-of-strings/), Easy)

**Problem:** String `t` **divides** string `s` if `s` is `t` written one or more times. Return the longest string that divides both `str1` and `str2`, or `""`.

**Example:** `"ABABAB"` and `"ABAB"` give `"AB"`.

**Pattern:** Number theory, String manipulation

**How to recognize it:** "Divides" and "greatest common divisor" appear for strings. The lengths behave like numbers.

**Brute force:** Try every prefix length from long to short, and rebuild both strings from the prefix. With lengths `n` and `m`, that is O(min(n, m) * (n + m)).

**Key idea:** A common divisor exists **exactly when** `str1 + str2 == str2 + str1`. If it exists, its longest length is `gcd(n, m)`.

- If some `x` divides both, both orders are just many copies of `x`, so they are equal.
- If the two orders are equal, suppose `n > m`. Then `str1` starts with `str2`, so write `str1 = str2 + rest`. Cancel the leading `str2` on both sides: `rest + str2 = str2 + rest`. This is the same condition on shorter strings, with lengths `n - m` and `m`. This is Euclid with subtraction. It ends at equal lengths, where equal orders mean equal strings. Their length is `gcd(n, m)`, and they build both inputs.

No longer divisor can exist, because its length must divide both `n` and `m`.

**Dry run:** both orders of `"ABABAB"` and `"ABAB"` give `"ABABABABAB"`. `gcd(6, 4) = 2`, so the answer is `"AB"`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    string gcdOfStrings(string str1, string str2) {
        if (str1 + str2 != str2 + str1) return "";  // no common building block at all
        return str1.substr(0, gcd(str1.size(), str2.size()));
    }
};

int main() {
    Solution solution;
    assert(solution.gcdOfStrings("ABABAB", "ABAB") == "AB");
    assert(solution.gcdOfStrings("ABCABC", "ABC") == "ABC");
    assert(solution.gcdOfStrings("LEET", "CODE") == "");
    assert(solution.gcdOfStrings("A", "A") == "A");
    assert(solution.gcdOfStrings("AAAAAA", "AAAA") == "AA");  // the longest one, not "A"
    assert(solution.gcdOfStrings("AAAAAB", "AAA") == "");     // lengths agree, letters do not
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + m) time and space to build and compare the joined strings. The GCD of the lengths adds only O(log) time.

### P8. Base conversion (Classic, Easy)

**Problem:** A non-negative number is written as text in base `from`. Write it in base `to`. Both bases are from 2 to 36, digits are `0-9` then `A-Z`, the input is valid, and the value fits in `long long`.

**Example:** `"2A"` from base 16 to base 5 gives `"132"`. The value is 42, which is 1 * 25 + 3 * 5 + 2.

**Pattern:** Number theory

**How to recognize it:** "Base k", "binary form", "hexadecimal". Any pair of bases goes through the plain value in the middle.

**Key idea:** Parse with `value = value * from + digit`. Then collect `value % to` and divide until 0. The remainders arrive from right to left.

**Dry run:** parsing `"2A"` gives `2`, then `2 * 16 + 10 = 42`. Writing 42 in base 5:

| value | value % 5 | value / 5 |
|---|---|---|
| 42 | 2 | 8 |
| 8 | 3 | 1 |
| 1 | 1 | 0 |

Read the remainders from bottom to top: `132`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long parseInBase(const string& text, int base) {
    long long value = 0;
    for (char c : text) {
        int digit = isdigit((unsigned char)c) ? c - '0' : c - 'A' + 10;
        value = value * base + digit;  // never larger than the final value
    }
    return value;
}

string writeInBase(long long value, int base) {  // needs value >= 0
    const string symbols = "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ";
    string text;
    do {  // runs once even for 0, so 0 becomes "0" and not ""
        text += symbols[value % base];
        value /= base;
    } while (value > 0);
    reverse(text.begin(), text.end());
    return text;
}

string convertBase(const string& text, int from, int to) {
    return writeInBase(parseInBase(text, from), to);
}

int main() {
    assert(convertBase("2A", 16, 5) == "132");
    assert(convertBase("0", 10, 2) == "0");
    assert(convertBase("FF", 16, 2) == "11111111");
    assert(convertBase("11111111", 2, 16) == "FF");
    assert(convertBase("10", 36, 10) == "36");
    assert(convertBase("9223372036854775807", 10, 16) == "7FFFFFFFFFFFFFFF");  // LLONG_MAX
    for (int base = 2; base <= 36; base++) {
        for (long long value = 0; value <= 2000; value++) {
            assert(parseInBase(writeInBase(value, base), base) == value);
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(L + K) time, for input length L and output length K. O(K) space for the output.

**Follow-up:** "What if the value does not fit in 64 bits?" Keep the number as an array of digits. Divide the whole array by `to`, column by column, to get one output digit. Repeat until the array is zero. That costs O(L * K).

### P9. Reverse Integer ([LeetCode 7](https://leetcode.com/problems/reverse-integer/), Medium)

**Problem:** Reverse the digits of a 32-bit signed integer and keep the sign. Return 0 if the result does not fit in 32 bits. You may not use a 64-bit type.

**Example:** `-123` gives `-321`. `120` gives `21`. `1534236469` gives `0`, because 9646324351 is too big.

**Pattern:** Number theory

**How to recognize it:** "Reverse the digits" is the digit loop. "32-bit range" and "no 64-bit integers" mean the real test is the overflow check.

**Brute force:** Reverse the text of the number, or use `long long`. Both avoid the point, and the second breaks the rule.

**Key idea:** The step is `result = result * 10 + digit`. Check **before** it. If `result > INT_MAX / 10`, which is 214748364, the multiplication overflows. If `result` equals it, the digit must be at most 7. The negative side mirrors this with `-8`. C++ gives negative digits for negative `x`, so one loop handles both signs.

**Dry run:** `x = -123`.

| x before | digit = x % 10 | result | x after |
|---|---|---|---|
| -123 | -3 | -3 | -12 |
| -12 | -2 | -32 | -1 |
| -1 | -1 | -321 | 0 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int reverse(int x) {
        int result = 0;
        while (x != 0) {  // not x > 0, because x may be negative
            int digit = x % 10;
            x /= 10;
            if (result > INT_MAX / 10 || (result == INT_MAX / 10 && digit > 7)) return 0;
            if (result < INT_MIN / 10 || (result == INT_MIN / 10 && digit < -8)) return 0;
            result = result * 10 + digit;
        }
        return result;
    }
};

int main() {
    Solution solution;
    assert(solution.reverse(123) == 321);
    assert(solution.reverse(-123) == -321);
    assert(solution.reverse(120) == 21);
    assert(solution.reverse(0) == 0);
    assert(solution.reverse(1534236469) == 0);
    assert(solution.reverse(INT_MIN) == 0);
    assert(solution.reverse(1463847412) == 2147483641);  // just fits
    assert(solution.reverse(-1463847412) == -2147483641);
    assert(solution.reverse(1563847412) == 0);           // just too big
    cout << "All tests passed\n";
}
```

**Complexity:** O(log |x|) time, one step per digit. O(1) space.

**Follow-up:** "Can the `digit > 7` case really happen here?" No. When `result` is already 214748364, the next digit is the first digit of a 10-digit `int`, so it is at most 2. Say this, and keep the full check if you reuse the code on other input.

### P10. Factorial Trailing Zeroes ([LeetCode 172](https://leetcode.com/problems/factorial-trailing-zeroes/), Medium)

**Problem:** Count the zeros at the end of `n!`, which is `1 * 2 * ... * n` (and `0! = 1`). Here `0 <= n <= 10^4`, and a follow-up asks for logarithmic time.

**Example:** `5! = 120` has 1 trailing zero.

**Pattern:** Number theory

**How to recognize it:** "Trailing zeros of a product" asks how many times 10 divides it. The product is far too large to compute, so count its factors.

**Brute force:** Compute `n!`. It overflows `long long` after `20!`. Counting the factors of 5 in each number from 1 to `n` works, in O(n) time.

**Key idea:** Each zero needs one factor `10 = 2 * 5`. There are at least as many 2s as 5s, so count only the 5s. Multiples of 5 give one each: `n / 5`. Multiples of 25 give a second one: `n / 25`. Then 125, and so on. The 2s count is `n/2 + n/4 + ...`, and each term is at least as big as the matching term for 5.

**Dry run:** `n = 130`.

| n before | n / 5 | zeros so far | What these are |
|---|---|---|---|
| 130 | 26 | 26 | multiples of 5 |
| 26 | 5 | 31 | multiples of 25 |
| 5 | 1 | 32 | multiples of 125 |
| 1 | 0 | 32 | stop |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int trailingZeroes(int n) {
        int zeros = 0;
        // Dividing n avoids building 5, 25, 125, ... which could overflow for a huge n.
        while (n > 0) {
            n /= 5;
            zeros += n;
        }
        return zeros;
    }
};

int main() {
    Solution solution;
    assert(solution.trailingZeroes(3) == 0);
    assert(solution.trailingZeroes(5) == 1);
    assert(solution.trailingZeroes(0) == 0);
    assert(solution.trailingZeroes(24) == 4);
    assert(solution.trailingZeroes(25) == 6);  // 25 gives two fives
    assert(solution.trailingZeroes(130) == 32);
    assert(solution.trailingZeroes(10000) == 2499);  // 2000 + 400 + 80 + 16 + 3
    int fives = 0;
    for (int n = 1; n <= 700; n++) {
        for (int value = n; value % 5 == 0; value /= 5) fives++;
        assert(solution.trailingZeroes(n) == fives);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(log n) time, with base 5. O(1) space.

**Follow-up:** "Trailing zeros in base 12?" Since `12 = 2^2 * 3`, count the 2s and the 3s in `n!`. The answer is `min(twos / 2, threes)`.

### P11. Fraction to Recurring Decimal ([LeetCode 166](https://leetcode.com/problems/fraction-to-recurring-decimal/), Medium)

**Problem:** Write `numerator / denominator` (32-bit integers, denominator not 0) as a decimal string. Put a repeating part inside parentheses. The answer is shorter than 10^4 characters.

**Example:** `4 / 333` gives `"0.(012)"`, which means 0.012012012...

**Pattern:** Simulation, Hash map lookup

**How to recognize it:** "Repeating part" of a division. A `double` keeps only about 15 to 17 correct digits, so you must do long division yourself.

**Brute force:** Produce many digits and search the text for a repeating block. You cannot tell how many digits are enough.

**Key idea:** In long division, the next digit and the next remainder depend only on the current remainder. So when a remainder comes back, the digits repeat from where you first saw it. Store each remainder with its position in the string. There are only `|denominator|` possible remainders, so the division must reach remainder 0 or repeat.

**Dry run:** `4 / 333`. The integer part is 0 and the remainder is 4. The text so far is `0.`.

| Remainder | First seen? | Position | remainder * 10 | Digit | New remainder |
|---|---|---|---|---|---|
| 4 | yes | 2 | 40 | 0 | 40 |
| 40 | yes | 3 | 400 | 1 | 67 |
| 67 | yes | 4 | 670 | 2 | 4 |
| 4 | no, seen at 2 | | | | stop |

Insert `(` at position 2 of `0.012` and add `)`. The result is `0.(012)`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    string fractionToDecimal(int numerator, int denominator) {
        if (numerator == 0) return "0";  // avoids "-0"
        string answer;
        if ((numerator < 0) != (denominator < 0)) answer += '-';
        long long top = llabs((long long)numerator);  // widen first: -INT_MIN overflows int
        long long bottom = llabs((long long)denominator);
        answer += to_string(top / bottom);
        long long remainder = top % bottom;
        if (remainder == 0) return answer;
        answer += '.';
        unordered_map<long long, int> position;  // remainder -> where its digit starts
        while (remainder != 0) {
            auto found = position.find(remainder);
            if (found != position.end()) {
                answer.insert(found->second, "(");
                answer += ')';
                break;
            }
            position[remainder] = (int)answer.size();
            remainder *= 10;
            answer += char('0' + remainder / bottom);
            remainder %= bottom;
        }
        return answer;
    }
};

int main() {
    Solution solution;
    assert(solution.fractionToDecimal(4, 333) == "0.(012)");
    assert(solution.fractionToDecimal(1, 2) == "0.5");
    assert(solution.fractionToDecimal(2, 1) == "2");
    assert(solution.fractionToDecimal(1, 6) == "0.1(6)");  // repeat starts later
    assert(solution.fractionToDecimal(7, -12) == "-0.58(3)");
    assert(solution.fractionToDecimal(0, -5) == "0");
    assert(solution.fractionToDecimal(-50, 8) == "-6.25");
    assert(solution.fractionToDecimal(INT_MIN, -1) == "2147483648");
    assert(solution.fractionToDecimal(-1, INT_MIN) == "0.0000000004656612873077392578125");
    cout << "All tests passed\n";
}
```

**Complexity:** O(L) time on average for an answer of length L, with one hash lookup per decimal digit. O(L) space.

**Edge cases:** exactly one negative input; zero numerator; `INT_MIN`; a repeat that does not start right after the point.

### P12. Extended Euclid (Classic, Medium)

**Problem:** For non-negative `a` and `b`, not both 0, find `g = gcd(a, b)` and integers `x` and `y` with `a * x + b * y = g`.

**Example:** `a = 48`, `b = 18` gives `g = 6`, `x = -1`, `y = 3`, because -48 + 54 = 6. Other pairs also work.

**Pattern:** Number theory

**How to recognize it:** You need the **coefficients**, not only the GCD: "solve ax + by = c", "find the inverse of `a` modulo `m`" (an `x` where `a * x` leaves remainder 1 after dividing by `m`), or "how many of each step".

**Brute force:** Try many values of `x` and check whether `g - a * x` divides by `b`. That can take O(b) steps.

**Key idea:** Solve the smaller pair first. Suppose `b * x1 + r * y1 = g`, where `r = a - q * b` and `q = a / b`. Replace `r` and group the terms: `a * y1 + b * (x1 - q * y1) = g`. So `x = y1` and `y = x1 - q * y1`. At the bottom, `b = 0`, and `a * 1 + 0 * 0 = a`.

**Dry run:** the calls go down as in Euclid. The answers are built on the way back up.

| Call (a, b) | q | x | y | Check |
|---|---|---|---|---|
| (6, 0) | | 1 | 0 | 6 = 6 |
| (12, 6) | 2 | 0 | 1 - 2 * 0 = 1 | 0 + 6 = 6 |
| (18, 12) | 1 | 1 | 0 - 1 * 1 = -1 | 18 - 12 = 6 |
| (48, 18) | 2 | -1 | 1 - 2 * (-1) = 3 | -48 + 54 = 6 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Needs a >= 0 and b >= 0. Returns gcd(a, b) and sets x, y so that a*x + b*y = gcd.
long long extendedGcd(long long a, long long b, long long& x, long long& y) {
    if (b == 0) {
        x = 1;
        y = 0;
        return a;
    }
    long long x1 = 0, y1 = 0;
    long long g = extendedGcd(b, a % b, x1, y1);
    x = y1;
    y = x1 - (a / b) * y1;
    return g;
}

// One solution of a*x + b*y = c. Needs a, b from 0 to 10^9, not both 0, and |c| <= 10^9.
bool solveLinear(long long a, long long b, long long c, long long& x, long long& y) {
    long long g = extendedGcd(a, b, x, y);
    if (c % g != 0) return false;  // the left side is always a multiple of g
    x *= c / g;
    y *= c / g;
    return true;
}

int main() {
    long long x = 0, y = 0;
    assert(extendedGcd(48, 18, x, y) == 6 && x == -1 && y == 3);
    assert(extendedGcd(0, 5, x, y) == 5 && x == 0 && y == 1);
    assert(extendedGcd(3, 11, x, y) == 1);
    assert((x % 11 + 11) % 11 == 4);  // 3 * 4 = 12, which leaves 1 modulo 11
    assert(solveLinear(6, 15, 9, x, y) && 6 * x + 15 * y == 9);
    assert(!solveLinear(6, 15, 10, x, y));  // 3 does not divide 10
    for (long long a = 0; a <= 60; a++) {
        for (long long b = 0; b <= 60; b++) {
            long long g = extendedGcd(a, b, x, y);
            assert(g == gcd(a, b) && a * x + b * y == g);
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(log min(a, b)) time, as in Euclid. The same space for the recursion stack.

**Follow-up:** "Give all solutions of `a*x + b*y = c`." Take one solution. Then add `k * (b / g)` to `x` and subtract `k * (a / g)` from `y`, for any integer `k`. When `gcd(a, m) = 1`, the inverse of `a` modulo `m` is the `x` in `a*x + m*y = 1`, as [Modular arithmetic](03-modular-arithmetic.md) shows.

### P13. Water and Jug Problem ([LeetCode 365](https://leetcode.com/problems/water-and-jug-problem/), Medium)

**Problem:** You have jugs of `x` and `y` liters and endless water. You may fill a jug, empty a jug, or pour one into the other until the source is empty or the receiving jug is full. Can the **total** in both jugs be exactly `target`? All three numbers are from 1 to 1000.

**Example:** `x = 3, y = 5, target = 4` gives `true`. `x = 2, y = 6, target = 5` gives `false`.

**Pattern:** Number theory

**How to recognize it:** Two fixed amounts that you can add **and** remove as often as you like, and the question is only yes or no. That points to the GCD.

**Brute force:** Breadth-first search (BFS) over all states (water in jug 1, water in jug 2). There are up to (x + 1)(y + 1) states. It is fast enough for these limits, but not for huge jugs.

**Key idea:** The answer is yes exactly when `target <= x + y` and `gcd(x, y)` divides `target`. Call the GCD `g`.

- **Needed:** each jug always holds a multiple of `g`. Filling gives `x` or `y` and emptying gives 0. A pour moves all of one jug or the free space of the other, both multiples of `g`.
- **Enough:** let `x <= y` and let `T` be the total. If `T <= y`, move all water into the big jug and fill the small one: `T + x`. If `T > y`, fill the big jug from the small one and empty the big jug: `T - y`. Repeat from `T = 0`. Removing `y` keeps the remainder modulo `y`. So after `k` additions of `x`, `T` has the same remainder as `k * x`. By extended Euclid, some `k >= 0` gives the remainder of any chosen multiple of `g`. So every multiple of `g` up to `y` appears as a total. For a target above `y`, first make `target - y`, hold it in the small jug, and fill the big one.

**Dry run:** `x = 3, y = 5, target = 4`.

| T | Rule | New T |
|---|---|---|
| 0 | T <= 5, add 3 | 3 |
| 3 | T <= 5, add 3 | 6 |
| 6 | T > 5, remove 5 | 1 |
| 1 | T <= 5, add 3 | 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool canMeasureWater(int x, int y, int target) {
        if (target > x + y) return false;  // the jugs cannot hold that much
        return target % gcd(x, y) == 0;
    }
};

bool canByBfs(int x, int y, int target) {  // slow model, used only to test the formula
    set<pair<int, int>> seen{{0, 0}};
    queue<pair<int, int>> pending;
    pending.push({0, 0});
    while (!pending.empty()) {
        auto [a, b] = pending.front();
        pending.pop();
        if (a + b == target) return true;
        int toB = min(a, y - b), toA = min(b, x - a);
        vector<pair<int, int>> moves{{x, b}, {a, y}, {0, b}, {a, 0}, {a - toB, b + toB}, {a + toA, b - toA}};
        for (auto next : moves) {
            if (seen.insert(next).second) pending.push(next);
        }
    }
    return false;
}

int main() {
    Solution solution;
    assert(solution.canMeasureWater(3, 5, 4));
    assert(!solution.canMeasureWater(2, 6, 5));
    assert(solution.canMeasureWater(1, 2, 3));    // both jugs full
    assert(!solution.canMeasureWater(3, 5, 9));   // more than they hold
    assert(solution.canMeasureWater(1000, 1000, 2000));
    for (int x = 1; x <= 12; x++) {
        for (int y = 1; y <= 12; y++) {
            for (int target = 1; target <= 25; target++) {
                assert(solution.canMeasureWater(x, y, target) == canByBfs(x, y, target));
            }
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(log min(x, y)) time for the GCD. O(1) space.

**Follow-up:** "Print the fewest steps." The formula cannot do that. Run [BFS](../08-graphs/02-bfs-and-dfs.md) over the states and remember each state's parent.

### P14. Smallest Good Base ([LeetCode 483](https://leetcode.com/problems/smallest-good-base/), Hard)

**Problem:** A base `k >= 2` is **good** for `n` if every digit of `n` in base `k` is 1. Given `n` as a string, with `3 <= n <= 10^18`, return the smallest good base, also as a string.

**Example:** `"13"` gives `"3"`, because 13 = 9 + 3 + 1 is `111` in base 3.

**Pattern:** Number theory, Binary search on answer

**How to recognize it:** "All digits are 1 in base `k`" fixes the shape of the number: it is `1 + k + k^2 + ...`, a base conversion with every digit known. "Smallest base" with `n` up to 10^18 rules out trying the bases one by one.

**Brute force:** Try `k = 2, 3, ...` and write `n` in base `k`, as in P8, until all digits are 1. That is up to `n - 1` bases with O(log n) digits each, so O(n log n). It is far too slow for 10^18.

**Key idea:** Search by the **number of ones**, not by the base.

- `L` ones in base `k` are worth `1 + k + ... + k^(L-1)`.
- There are few lengths. Even in base 2, 60 ones are worth `2^60 - 1`, which is above 10^18.
- For a fixed `L >= 2`, the value grows when `k` grows. So binary search finds the base, if one exists.
- A longer string of ones needs a smaller base. With the same or a larger base, it would be worth more than the shorter one. So try long lengths first. The first hit is the answer.
- Two ones always work: `n` is `11` in base `n - 1`.

To get the value, start at 1 and repeat `sum = sum * k + 1`. Stop before a step that would pass `n`, which is exactly when `sum > (n - 1) / k`. So nothing overflows.

**Dry run:** `n = 13`. The code stops adding once the value passes 13. The table shows full values.

| Ones | Range for k | mid | Value in base mid | Decision |
|---|---|---|---|---|
| 60 down to 5 | 2 to 12 | | 31 or more, even in base 2 | no base |
| 4 | 2 to 12 | 7, then 4, then 2 | 400, 85, 15 | all too big, no base |
| 3 | 2 to 12 | 7 | 57 | too big, go left |
| 3 | 2 to 6 | 4 | 21 | too big, go left |
| 3 | 2 to 3 | 2 | 7 | too small, go right |
| 3 | 3 to 3 | 3 | 13 | found, return 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    // Compares 1 + k + ... + k^(length-1) with target: -1 smaller, 0 equal, 1 bigger.
    int compareOnes(long long k, int length, long long target) {
        long long sum = 1;  // the value of "1"
        for (int i = 1; i < length; i++) {
            if (sum > (target - 1) / k) return 1;  // the next step would pass target
            sum = sum * k + 1;                     // append one more digit 1
        }
        return sum == target ? 0 : -1;
    }

public:
    string smallestGoodBase(string n) {
        long long target = stoll(n);
        // Longest first, because more ones means a smaller base.
        for (int length = 60; length >= 3; length--) {
            long long lo = 2, hi = target - 1;
            while (lo <= hi) {
                long long mid = lo + (hi - lo) / 2;
                int order = compareOnes(mid, length, target);
                if (order == 0) return to_string(mid);
                if (order < 0) lo = mid + 1;
                else hi = mid - 1;
            }
        }
        return to_string(target - 1);  // two ones: "11" in base target - 1
    }
};

int main() {
    Solution solution;
    assert(solution.smallestGoodBase("13") == "3");
    assert(solution.smallestGoodBase("3") == "2");   // the smallest input, "11"
    assert(solution.smallestGoodBase("31") == "2");  // 11111 in base 2 beats 111 in base 5
    assert(solution.smallestGoodBase("4681") == "8");
    assert(solution.smallestGoodBase("576460752303423487") == "2");  // 2^59 - 1
    // 1 + k + k*k with k = 999999999
    assert(solution.smallestGoodBase("999999999000000001") == "999999999");
    assert(solution.smallestGoodBase("1000000000000000000") == "999999999999999999");
    cout << "All tests passed\n";
}
```

**Complexity:** O(log^3 n) time: O(log n) lengths, O(log n) binary search steps for each, and O(log n) additions in each step, because the sum more than doubles each time. O(1) extra space.

**Edge cases:** only two ones fit, so the answer is `n - 1`; several good bases, as for 31; values near 10^18, where an unchecked power overflows.

**Follow-up:** "Can you drop the binary search?" Yes. Let `m = L - 1 >= 2`. Then `k^m < 1 + k + ... + k^m < (k + 1)^m`. So the only possible `k` is the `m`-th root of `n`, rounded down. A floating point root can be slightly wrong, so check its neighbours with integers.

### P15. Find the Closest Palindrome ([LeetCode 564](https://leetcode.com/problems/find-the-closest-palindrome/), Hard)

**Problem:** `n` is a string of 1 to 18 digits with no leading zero, and its value is at least 1. Return the palindrome closest to it, **not counting `n` itself**. On a tie, return the smaller one.

**Example:** `"1000"` gives `"999"`. Both 999 and 1001 are at distance 1, and 999 is smaller.

**Pattern:** Number theory, Enumeration

**How to recognize it:** "Closest palindrome" asks you to build a number, and 18 digits are too many to walk through. As in P2, half of the digits matter: in a palindrome, the first half decides everything. So change the half, and only a little.

**Brute force:** Test `n - 1`, `n + 1`, `n - 2`, `n + 2` and so on. Neighbouring 18-digit palindromes can be 1.1 * 10^9 apart, so this can take hundreds of millions of steps.

**Key idea:** Let `L` be the length and `half` the first `(L + 1) / 2` digits. **Mirroring** a half means writing its digits again after it, in reverse order (for odd `L`, the middle digit is not repeated). So the half `12` gives `1221` when `L = 4`, and `121` when `L = 3`. Only five candidates are needed:

- the mirrors of `half - 1`, `half` and `half + 1`;
- `99...9` with `L - 1` digits (this is 0 when `L = 1`), and `100...001` with `L + 1` digits.

Why this is enough: the answer is the nearest palindrome below `n` or the nearest one above it. Among palindromes of length `L`, a larger half means a larger number. A half smaller than `half` always gives a number below `n`, and a larger half gives one above `n`. So the nearest one below `n` uses `half`, or else `half - 1`. The nearest one above uses `half`, or else `half + 1`. If `half - 1` or `half + 1` no longer has the same number of digits, the neighbour has another length: it is `99...9` or `100...001`. An extra candidate does no harm, because every candidate is a palindrome.

**Dry run:** `n = "1000"`, so `L = 4` and `half = 10`.

| Source | Candidate | Distance to 1000 | Best so far |
|---|---|---|---|
| shorter, `99...9` | 999 | 1 | 999 |
| longer, `100...001` | 10001 | 9001 | 999 |
| mirror of 9 | 99 | 901 | 999 |
| mirror of 10 | 1001 | 1 | 999 (tie, smaller wins) |
| mirror of 11 | 1111 | 111 | 999 |

Mirroring only `half` would give 1001, which is wrong.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    long long mirror(long long half, bool oddLength) {
        long long result = half;
        // For an odd length, the middle digit is not written twice.
        for (long long tail = oddLength ? half / 10 : half; tail > 0; tail /= 10) {
            result = result * 10 + tail % 10;
        }
        return result;
    }

public:
    string nearestPalindromic(string n) {
        int length = n.size();
        int halfLength = (length + 1) / 2;
        long long value = stoll(n);
        long long half = stoll(n.substr(0, halfLength));
        long long power = 1;  // becomes 10^(length-1)
        for (int i = 1; i < length; i++) power *= 10;
        vector<long long> candidates = {power - 1, power * 10 + 1};
        for (long long next = half - 1; next <= half + 1; next++) {
            // 100...001 covers a half that gains a digit. Mirroring it can also overflow.
            if ((int)to_string(next).size() > halfLength) continue;
            candidates.push_back(mirror(next, length % 2 == 1));
        }
        long long best = -1;
        for (long long c : candidates) {
            if (c == value) continue;  // the answer must differ from n
            // Pairs compare the distance first, then the number, so a tie takes the smaller.
            if (best < 0 || make_pair(llabs(c - value), c) < make_pair(llabs(best - value), best)) {
                best = c;
            }
        }
        return to_string(best);
    }
};

int main() {
    Solution solution;
    assert(solution.nearestPalindromic("1000") == "999");
    assert(solution.nearestPalindromic("123") == "121");
    assert(solution.nearestPalindromic("1") == "0");     // 0 and 2 tie
    assert(solution.nearestPalindromic("121") == "111");  // not itself; 111 and 131 tie
    assert(solution.nearestPalindromic("11") == "9");
    assert(solution.nearestPalindromic("99") == "101");
    assert(solution.nearestPalindromic("1213") == "1221");
    assert(solution.nearestPalindromic("100000000000000000") == "99999999999999999");
    assert(solution.nearestPalindromic("999999999999999999") == "1000000000000000001");
    cout << "All tests passed\n";
}
```

**Complexity:** O(L) time and space: at most five candidates, each built and compared in O(L) or less.

**Edge cases:** `n` is already a palindrome; one digit; `10`, `99`, `1000`, where the length changes; 18 nines, where mirroring `half + 1 = 10^9` would overflow `long long`.

**Follow-up:** "What if `n` has thousands of digits?" Keep the same five candidates as strings. Add, subtract and compare them digit by digit. The time stays O(L).

## Common pitfalls

1. **Losing the number 0.** `while (n > 0)` runs zero times for `n = 0`, so a conversion returns `""`. Use `do ... while`, or handle 0 first.
2. **Checking overflow too late.** `result = result * 10 + digit; if (result > INT_MAX)` can never help: the damage is done, and an `int` is never above `INT_MAX`. Compare with `INT_MAX / 10` before the step.
3. **Negating `INT_MIN`.** `abs(numerator)` overflows for `INT_MIN`. Convert to `long long` first, then call `llabs`.
4. **Expecting a positive remainder.** `n % 2 == 1` is false for `n = -3`, because the remainder is -1. Test `n % 2 != 0`.
5. **LCM written as `a * b / gcd(a, b)`.** The product overflows first. Write `a / gcd(a, b) * b` in `long long`, and handle `a = b = 0`.
6. **Dividing out factors from 0.** `while (n % 2 == 0) n /= 2;` never ends when `n = 0`.
7. **Excel title without `n--`.** The tempting `'A' + n % 26 - 1` fails when the remainder is 0. Do `n--` first, and test 26, 52 and 702.
8. **Floating point for exact answers.** `(int)(log(1000) / log(10))` can give 2, if the division lands just below 3. Count with an integer loop. After `sqrt` on a large `long long`, adjust `r` with divisions, because `(r + 1) * (r + 1)` can overflow: lower `r` while `r > n / r`, raise it while `r + 1 <= n / (r + 1)`.

## Practice list

- [ ] [Subtract the Product and Sum of Digits of an Integer](https://leetcode.com/problems/subtract-the-product-and-sum-of-digits-of-an-integer/) (LeetCode 1281, Easy): one digit loop, two totals.
- [ ] [Find Greatest Common Divisor of Array](https://leetcode.com/problems/find-greatest-common-divisor-of-array/) (LeetCode 1979, Easy): GCD of the smallest and largest value.
- [ ] [Base 7](https://leetcode.com/problems/base-7/) (LeetCode 504, Easy): handle the sign and 0 separately.
- [ ] [Convert a Number to Hexadecimal](https://leetcode.com/problems/convert-a-number-to-hexadecimal/) (LeetCode 405, Easy): cast negative values to `unsigned`.
- [ ] [Arranging Coins](https://leetcode.com/problems/arranging-coins/) (LeetCode 441, Easy): largest `k` with `k(k+1)/2 <= n`.
- [ ] [X of a Kind in a Deck of Cards](https://leetcode.com/problems/x-of-a-kind-in-a-deck-of-cards/) (LeetCode 914, Easy): the GCD of all the counts must be at least 2.
- [ ] [Nth Digit](https://leetcode.com/problems/nth-digit/) (LeetCode 400, Medium): skip all 1-digit numbers, then all 2-digit ones.
- [ ] [Fraction Addition and Subtraction](https://leetcode.com/problems/fraction-addition-and-subtraction/) (LeetCode 592, Medium): reduce with the GCD.
- [ ] [Convert to Base -2](https://leetcode.com/problems/convert-to-base-2/) (LeetCode 1017, Medium): keep every remainder 0 or 1.
- [ ] [Mirror Reflection](https://leetcode.com/problems/mirror-reflection/) (LeetCode 858, Medium): unfold the room and use the LCM.
- [ ] [Number of Subarrays With GCD Equal to K](https://leetcode.com/problems/number-of-subarrays-with-gcd-equal-to-k/) (LeetCode 2447, Medium): fix the start and keep a running GCD.
- [ ] [Ugly Number III](https://leetcode.com/problems/ugly-number-iii/) (LeetCode 1201, Medium): binary search, and count with LCMs.
- [ ] [Consecutive Numbers Sum](https://leetcode.com/problems/consecutive-numbers-sum/) (LeetCode 829, Hard): try every length with the series formula.
- [ ] [Preimage Size of Factorial Zeroes Function](https://leetcode.com/problems/preimage-size-of-factorial-zeroes-function/) (LeetCode 793, Hard): binary search on `x`, comparing the zero count of `x!` with `k`.

## Interview questions

<details>
<summary><strong>Q1. Why does Euclid's algorithm work, and how fast is it?</strong></summary>

The pairs `(a, b)` and `(b, a % b)` have the same common divisors, because `a` equals a multiple of `b` plus the remainder. So the GCD does not change. When `a >= b`, the remainder is less than half of `a`, so the numbers shrink quickly. The time is O(log min(a, b)).

</details>

<details>
<summary><strong>Q2. How do you detect overflow without a bigger type?</strong></summary>

I test before the operation and move the arithmetic to the safe side. For addition of non-negative values I check `a > INT_MAX - b`. For multiplication with `b > 0` I check `a > INT_MAX / b`. Checking after is wrong, because signed overflow is undefined behaviour.

</details>

<details>
<summary><strong>Q3. Why do you count only the factors of 5 for trailing zeros?</strong></summary>

A trailing zero is one factor of 10, which needs one 2 and one 5. A factorial has at least as many 2s as 5s, so the 5s set the limit. I add `n / 5`, `n / 25` and so on, because 25 holds two 5s and 125 holds three.

</details>

<details>
<summary><strong>Q4. Why must a fraction's decimal form either end or repeat?</strong></summary>

In long division the remainder is always smaller than the absolute value of the denominator. So there are only that many different remainders. Either the remainder becomes 0 and the decimal ends, or some remainder comes back and the digits repeat from there. A likely follow-up is the longest possible repeat: it is less than the denominator.

</details>

<details>
<summary><strong>Q5. Newton's method or binary search for an integer square root?</strong></summary>

Both take O(log n) steps at most. Binary search is easy to prove and works whenever the yes or no test flips only once. Newton usually needs fewer steps, because near the answer it gains digits very fast. With either one I avoid computing `x * x` in `int`.

</details>
