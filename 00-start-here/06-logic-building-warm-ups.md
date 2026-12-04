# Logic Building Warm-Ups

> **Level:** Beginner · **Priority:** T1 · **Time:** 180 min · **Read first:** [C++ and the STL for Problem Solving](04-cpp-stl-for-problem-solving.md) · **Next:** [Amortized Analysis](07-amortized-analysis.md)

This chapter covers the small tasks that software houses and campus tests use as an entry filter: patterns, numbers, arrays, strings and matrices. Each task is short, and each one trains the skill that every later chapter needs: writing a loop and tracing it by hand.

## Quick revision

- **Trace a loop** with a table: one column for each variable that changes, one row for each pass. Then check one edge case.
- **Patterns:** the outer loop picks the row. For each row, work out how many spaces and how many symbols it has.
- **Pyramid** with `n` rows: row `i` (from 1) has `n - i` spaces and `2 * i - 1` stars.
- **Floyd triangle:** one counter that never resets. Row `i` has `i` numbers and ends at `i * (i + 1) / 2`.
- **Digit loop:** `n % 10` is the last digit, and `n / 10` removes it. Cost: one pass for each digit.
- **Reverse a number:** `reversed = reversed * 10 + n % 10`. The result may not fit in `int`.
- **Palindrome number:** negative numbers are not palindromes. For the rest, reverse and compare.
- **Armstrong number:** the sum of each digit raised to the number of digits equals the number. `153 = 1 + 125 + 27`.
- **Divisors come in pairs** `d` and `n / d`, so loop only while `d <= n / d`. That is O(sqrt n).
- **Perfect number:** the sum of its divisors, without itself, equals it. `6 = 1 + 2 + 3`.
- **Prime:** greater than 1, with no divisor from 2 up to the square root. For all primes up to `n`, use a **sieve**.
- **Overflow limits:** the largest factorial that fits is 12! in `int` and 20! in `long long`. The largest Fibonacci term is F(46) in `int` and F(92) in `long long`.
- **Largest value:** start `best` from the first element, never from 0.
- **Strings:** to count words, count the places where a word starts. To count lowercase letters, use 26 counters and the index `c - 'a'`.
- **In-place reverse and transpose:** visit each pair once. If you visit it twice, you swap it back.

## How to recognize it

A warm-up task tells you exactly what to produce. The only hard part is turning it into a loop. Ask these four questions. If all four answers are yes, it is a warm-up.

1. Does the task say exactly what to compute or print, with no choice to optimize?
2. Is the input one number, one list, one string or one grid?
3. Can you do it by hand on a small example without any clever idea?
4. Is a plain loop (or two nested loops) fast enough for the limits?

Then find the family. The words in the task tell you which one.

| Words in the task | What to do | Section |
|---|---|---|
| "print the following pattern", "for n rows" | Nested loops. Find a formula for each row | [Patterns](#2-patterns-rows-and-columns) |
| "digits", "reverse the number", "sum of digits" | Digit loop with `% 10` and `/ 10` | [Number tasks](#3-number-tasks) |
| "palindrome number" | Digit loop: reverse, then compare | [Reverse and palindrome](#reverse-a-number-and-check-for-a-palindrome) |
| "Armstrong", "narcissistic" | Count the digits, then add their powers | [Armstrong numbers](#armstrong-numbers) |
| "factors", "divisors", "perfect number" | Loop to the square root and take pairs | [All divisors](#all-divisors-in-osqrt-n) |
| "is it prime" (one number) | Trial division to the square root | [Prime check](#prime-check) |
| "all primes up to n", many prime questions | Sieve of Eratosthenes | [Primes up to n](#all-primes-up-to-n) |
| "factorial", "n!", "product of 1 to n" | One running product that starts at 1 | [Factorial](#factorial) |
| "Fibonacci", "each term is the sum of the two before it" | Keep only the last two terms | [Fibonacci](#fibonacci) |
| "n-th term", "sum of the series" | Keep a running term and a running sum, or use a formula | [Sum of a series](#sum-of-a-series) |
| "largest", "smallest", "total", "how many are even" | One pass with one variable for each answer | [Array tasks](#4-array-tasks) |
| "second largest" | One pass that keeps the best two | [Second largest](#second-largest) |
| "reverse the array" | Two indexes that move toward each other | [Reverse an array](#reverse-an-array) |
| "vowels", "how many times each letter" | One pass with a counter or a count table | [String tasks](#5-string-tasks) |
| "words separated by spaces" | Detect where a word starts, or use `stringstream` | [Count words](#count-words) |
| "reverse the words", "reverse each word" | Split into words, or reverse each piece between spaces | [Reverse the words](#reverse-the-words) |
| "each row", "each column", "transpose" | Two nested loops over the row and column indexes | [Matrix tasks](#6-matrix-tasks) |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "contiguous subarray" with a longest, shortest or count question | [Variable sliding window](../05-core-patterns/05-sliding-window-variable.md) or [prefix sums](../05-core-patterns/06-prefix-sums.md) | Trying every subarray is too slow for large input. |
| Many "sum from index l to r" questions on one array | [Prefix sums](../05-core-patterns/06-prefix-sums.md) | One loop for each question repeats the same additions. |
| "the k-th largest", for any `k` | [Top K With Heaps](../05-core-patterns/14-top-k-and-heaps.md) or [Quickselect](../04-sorting-searching/03-quick-sort-and-quickselect.md) | One variable for each place stops working when `k` is large. |
| "find two numbers that add up to a target" | [Hashing patterns](../02-arrays-strings-hashing/04-hashing-patterns.md) or [two pointers](../05-core-patterns/01-two-pointers-opposite-ends.md) | Trying all pairs costs O(n^2). |
| A number with more than 18 digits | [Strings From Zero](../02-arrays-strings-hashing/02-strings-from-zero.md) | It may not fit in `long long`, so you store it as text. |
| "spiral order", "rotate the image" | [Matrix Problems](../02-arrays-strings-hashing/05-matrix-problems.md) | The order of the visits is the hard part and needs its own method. |
| The n-th Fibonacci number for `n` near 10^18, "modulo" a number | [Matrix Exponentiation](../11-math-geometry-games/05-matrix-exponentiation.md) | A loop with 10^18 passes never finishes. |
| Many questions about primes or factors of numbers up to millions | [Primes and the Sieve](../11-math-geometry-games/02-primes-and-sieve.md) | Prepare a table once instead of testing each number again. |

## 1. How to trace a loop by hand

Think of a shopkeeper who counts the money in a drawer. The shopkeeper takes one note at a time and keeps a running total on paper. A loop works the same way: it takes one item at a time and updates a few variables. One run of the loop body is called a **pass**.

Here is a tiny task: **add the even numbers in `[3, 4, 7, 6]`.**

| Pass | Value | Is it even? | total after the pass |
|---|---|---|---|
| start | | | 0 |
| 1 | 3 | no | 0 |
| 2 | 4 | yes | 4 |
| 3 | 7 | no | 4 |
| 4 | 6 | yes | 10 |

The answer is 10. The table has everything the loop has: a start value, one row for each pass, and the final value.

The code below keeps the total in `long long`, because every number type has limits. An `int` usually holds values up to about 2.1 billion (`INT_MAX`). A `long long` holds values up to about 9.2 * 10^18. A result outside the limits of its type is called **overflow**. For signed types such as these two, C++ calls it **undefined behaviour**: the language promises nothing about what the program does next. So you must prevent it.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long sumOfEvens(const vector<int>& nums) {
    long long total = 0;  // the sum of no numbers is 0
    for (int value : nums) {
        if (value % 2 == 0) total += value;
    }
    return total;
}

int main() {
    assert(sumOfEvens({3, 4, 7, 6}) == 10);
    assert(sumOfEvens({}) == 0);           // no items
    assert(sumOfEvens({-4, -3, 2}) == -2); // negative values can be even too
    cout << "All tests passed\n";
}
```

### Five questions that build the logic

When you do not know how to start, answer these in order.

1. **What would you do by hand?** Solve a small example on paper.
2. **What did you have to remember?** Each thing you remember becomes a variable.
3. **What is its value before you look at anything?** That is the start value.
4. **How does one new item change it?** That is the body of the loop.
5. **When do you stop?** That is the loop condition.

Then trace your code, not your idea. After that, try the smallest input: 0, an empty list, an empty string or one element.

## 2. Patterns: rows and columns

A pattern is printed line by line. So the **outer loop** picks the row, and the work inside it builds that one row.

To solve a pattern you have never seen, make a small table before you write code:

1. Draw the pattern for `n = 4`.
2. Number the rows from 1.
3. For each row, count the leading spaces and the symbols.
4. Find a formula for each count, using the row number `i` and `n`.

All four programs below build the rows as strings, so that they can be tested. In C++, `string(3, '*')` makes the string `***`. If your test does not allow it, use an inner loop that prints one character at a time.

The number of symbols in these patterns with `n` rows grows like `n` times `n`, so building the first three costs O(n^2) time. Floyd triangle writes about `n * n / 2` numbers, and each one has up to O(log n) digits, so it costs O(n^2 log n) time. These programs store all the rows, so their space grows like their time. If you print each row as soon as it is ready, you only keep one row.

### Right triangle

Row `i` has `i` stars.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<string> rightTriangle(int n) {
    vector<string> rows;
    for (int row = 1; row <= n; row++) {
        string line;
        for (int column = 1; column <= row; column++) line += '*';  // as many stars as the row number
        rows.push_back(line);
    }
    return rows;
}

int main() {
    for (const string& line : rightTriangle(4)) cout << line << "\n";
    assert(rightTriangle(0).empty());                 // no rows
    assert(rightTriangle(1) == vector<string>{"*"});  // one row
    assert(rightTriangle(7).back() == "*******");     // the last row has n stars
    cout << "All tests passed\n";
}
```

```text output
*
**
***
****
All tests passed
```

**Number versions** use the same two loops. Only the character that you add changes. Here `row` and `column` both start at 1.

| Rows for n = 4 | Add this at each position |
|---|---|
| `1`, `12`, `123`, `1234` | `column` |
| `1`, `22`, `333`, `4444` | `row` |
| `1`, `01`, `101`, `0101` | 1 if `row + column` is even, else 0 |
| `A`, `AB`, `ABC`, `ABCD` | the letter `'A' + column - 1` |

For the digit rows, write `line += to_string(column)`. The statement `line += column` would add the character whose code is `column`, not the digit. For the letters, write `line += (char)('A' + column - 1)`.

### Pyramid

Draw it for `n = 4` and count:

```text
   *
  ***
 *****
*******
```

| Row i | Spaces | Stars |
|---|---|---|
| 1 | 3 | 1 |
| 2 | 2 | 3 |
| 3 | 1 | 5 |
| 4 | 0 | 7 |

The spaces fall by 1 and start at `n - 1`, so they are `n - i`. The stars rise by 2 and start at 1, so they are `2 * i - 1`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<string> pyramid(int n) {
    vector<string> rows;
    for (int row = 1; row <= n; row++) {
        string spaces(n - row, ' ');
        string stars(2 * row - 1, '*');
        rows.push_back(spaces + stars);
    }
    return rows;
}

int main() {
    for (const string& line : pyramid(4)) cout << line << "\n";
    assert(pyramid(0).empty());
    assert(pyramid(1) == vector<string>{"*"});  // no spaces at all
    assert(pyramid(3).front() == "  *");        // n - 1 spaces on the first row
    cout << "All tests passed\n";
}
```

```text output
   *
  ***
 *****
*******
All tests passed
```

For an **upside-down pyramid**, run the row loop from `n` down to 1. The formulas stay the same.

### Diamond

A diamond is a pyramid, followed by the same rows going back up. The middle row appears only once. So the second loop starts at `n - 1`, and the diamond has `2 * n - 1` rows.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

string pyramidRow(int n, int row) {
    return string(n - row, ' ') + string(2 * row - 1, '*');
}

vector<string> diamond(int n) {
    vector<string> rows;
    for (int row = 1; row <= n; row++) rows.push_back(pyramidRow(n, row));
    // Start at n - 1, so that the widest row is not printed twice.
    for (int row = n - 1; row >= 1; row--) rows.push_back(pyramidRow(n, row));
    return rows;
}

int main() {
    for (const string& line : diamond(4)) cout << line << "\n";
    assert(diamond(0).empty());
    assert(diamond(1) == vector<string>{"*"});  // the second loop does not run
    assert((int)diamond(5).size() == 9);        // 2 * n - 1 rows
    cout << "All tests passed\n";
}
```

```text output
   *
  ***
 *****
*******
 *****
  ***
   *
All tests passed
```

### Floyd triangle

Floyd triangle is a right triangle filled with 1, 2, 3 and so on. Row `i` holds `i` numbers.

The trick is where you declare the counter. Declare `next` **before** the outer loop. If you declare it inside, every row starts at 1 again.

| Row | Numbers written | next after the row |
|---|---|---|
| 1 | 1 | 2 |
| 2 | 2 3 | 4 |
| 3 | 4 5 6 | 7 |
| 4 | 7 8 9 10 | 11 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<string> floydTriangle(int n) {
    vector<string> rows;
    int next = 1;  // outside the row loop, so it never resets
    for (int row = 1; row <= n; row++) {
        string line;
        for (int column = 1; column <= row; column++) {
            if (column > 1) line += ' ';  // spaces go between numbers, not after the last one
            line += to_string(next);
            next++;
        }
        rows.push_back(line);
    }
    return rows;
}

int main() {
    for (const string& line : floydTriangle(4)) cout << line << "\n";
    assert(floydTriangle(0).empty());
    assert(floydTriangle(1) == vector<string>{"1"});
    assert(floydTriangle(5).back() == "11 12 13 14 15");  // row 5 ends at 5 * 6 / 2
    cout << "All tests passed\n";
}
```

```text output
1
2 3
4 5 6
7 8 9 10
All tests passed
```

Row `i` ends at `1 + 2 + ... + i`, which is `i * (i + 1) / 2`. This lets you jump to any row without printing the rows before it.

**Hollow shapes** add one `if` inside the inner loop. For a hollow rectangle, print `*` only on the first row, the last row, the first column or the last column. Print a space everywhere else.

## 3. Number tasks

### Count the digits

Two operations take a number apart. For `n = 4075`:

- `n % 10` is the **remainder** after dividing by 10. It is the last digit, 5.
- `n / 10` is **integer division**. It drops the fraction, so it removes the last digit and leaves 407.

This is the **digit loop**. To count the digits, remove one digit at a time until nothing is left.

| Pass | n before | Digit removed | n after | count |
|---|---|---|---|---|
| 1 | 4075 | 5 | 407 | 1 |
| 2 | 407 | 7 | 40 | 2 |
| 3 | 40 | 0 | 4 | 3 |
| 4 | 4 | 4 | 0 | 4 |

The number 0 has one digit. A `while (n != 0)` loop would answer 0 for it. A `do ... while` loop runs its body at least once, which fixes this.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int countDigits(long long n) {
    int count = 0;
    do {
        count++;
        n /= 10;  // C++ rounds toward zero, so this also ends for negative numbers
    } while (n != 0);
    return count;
}

int sumOfDigits(int n) {  // n >= 0
    int sum = 0;
    while (n != 0) {
        sum += n % 10;
        n /= 10;
    }
    return sum;
}

int main() {
    assert(countDigits(4075) == 4);
    assert(countDigits(0) == 1);    // the special case
    assert(countDigits(-45) == 2);  // the sign is not a digit
    assert(countDigits(1000000000000LL) == 13);
    assert(sumOfDigits(4075) == 16);
    assert(sumOfDigits(0) == 0);
    assert(sumOfDigits(1000) == 1);  // zeros add nothing
    cout << "All tests passed\n";
}
```

**Complexity:** O(d) time for a number with `d` digits, which is O(log n), because each pass divides `n` by 10. O(1) space.

### Reverse a number, and check for a palindrome

Take the digits from the end of `n`, and push each one onto the end of the answer. Multiplying the answer by 10 makes room for the new digit.

Trace `n = 1203`:

| Pass | Digit (`n % 10`) | reversed = reversed * 10 + digit | n after |
|---|---|---|---|
| 1 | 3 | 3 | 120 |
| 2 | 0 | 30 | 12 |
| 3 | 2 | 302 | 1 |
| 4 | 1 | 3021 | 0 |

A **palindrome number** reads the same from both sides, such as 121 or 1221. So reverse it and compare. A negative number is not a palindrome, because `-121` read backwards is `121-`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long reverseNumber(int n) {
    long long reversed = 0;  // the reverse of a large int may not fit in int
    while (n != 0) {
        reversed = reversed * 10 + n % 10;  // for negative n, the digit is negative too
        n /= 10;
    }
    return reversed;
}

bool isPalindrome(int n) {
    if (n < 0) return false;  // without this line, -121 would pass
    return reverseNumber(n) == n;
}

// Same loop with int only. Returns 0 if the reverse does not fit in int.
int reverseOrZero(int n) {
    int reversed = 0;
    while (n != 0) {
        // Check before you multiply. After an overflow it is too late.
        if (reversed > INT_MAX / 10 || reversed < INT_MIN / 10) return 0;
        reversed = reversed * 10 + n % 10;
        n /= 10;
    }
    return reversed;
}

int main() {
    assert(reverseNumber(1203) == 3021);
    assert(reverseNumber(1200) == 21);  // leading zeros disappear
    assert(reverseNumber(-45) == -54);
    assert(reverseNumber(0) == 0);
    assert(reverseNumber(1999999999) == 9999999991LL);  // too big for int

    assert(isPalindrome(121));
    assert(isPalindrome(0));
    assert(!isPalindrome(123));
    assert(!isPalindrome(10));
    assert(!isPalindrome(-121));

    assert(reverseOrZero(-120) == -21);
    assert(reverseOrZero(1463847412) == 2147483641);  // just fits
    assert(reverseOrZero(1534236469) == 0);           // does not fit
    assert(reverseOrZero(INT_MIN) == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** O(log n) time, one pass for each digit. O(1) space.

`reverseOrZero` solves the follow-up "do it without a 64-bit type". The check only compares with `INT_MAX / 10` and ignores the new digit. That is enough: if `reversed` already equals 214748364, the input has 10 digits. The digit still to come is its first digit, which is 1 or 2, so the result still fits. The negative side works the same way.

### Armstrong numbers

An **Armstrong number** equals the sum of its digits, where each digit is raised to the number of digits. 153 has 3 digits:

```text
1^3 + 5^3 + 3^3 = 1 + 125 + 27 = 153
```

(Here `^` means "to the power of". In C++ code, `^` is a different operator, called XOR.)

So you need two digit loops. The first counts the digits. The second adds the powers.

| Pass | Digit | digit^3 | sum |
|---|---|---|---|
| 1 | 3 | 27 | 27 |
| 2 | 5 | 125 | 152 |
| 3 | 1 | 1 | 153 |

Some courses define Armstrong numbers with cubes only, for 3-digit numbers. Ask which meaning the test wants. The general rule above also covers that case.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

bool isArmstrong(int n) {  // n >= 0
    int digits = 0;
    int rest = n;  // work on a copy, because n is needed at the end
    do {
        digits++;
        rest /= 10;
    } while (rest != 0);

    long long sum = 0;  // even a single 9^10 is too big for int
    for (rest = n; rest != 0; rest /= 10) {
        long long power = 1;  // integer math, so there is no rounding as with pow()
        for (int i = 0; i < digits; i++) power *= rest % 10;
        sum += power;
    }
    return sum == n;
}

int main() {
    assert(isArmstrong(153));
    assert(isArmstrong(9474));  // four digits, so fourth powers
    assert(!isArmstrong(154));  // 1 + 125 + 64 = 190
    assert(!isArmstrong(100));
    assert(isArmstrong(0));
    assert(isArmstrong(7));     // every single digit is an Armstrong number

    vector<int> threeDigit;
    for (int n = 100; n <= 999; n++) {
        if (isArmstrong(n)) threeDigit.push_back(n);
    }
    assert(threeDigit == (vector<int>{153, 370, 371, 407}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(d^2) time for `d` digits, because each of the `d` digits is multiplied `d` times. `d` is at most 10 for an `int`. O(1) space.

### All divisors in O(sqrt n)

A **divisor** (or factor) of `n` is a number that divides `n` with no remainder. The slow way tests every `d` from 1 to `n`. That costs O(n), which is too slow when `n` is 10^12.

**Key idea:** divisors come in pairs. If `d` divides `n`, then `n / d` divides it too. In each pair, at least one number is not larger than the square root of `n`. Two numbers that are both larger would multiply to more than `n`. So you only test small `d`, and each hit gives you both partners.

Trace `n = 36`. The loop runs while `d <= n / d`, which means `d * d <= n`.

| d | 36 / d | d <= 36 / d? | 36 % d | Found |
|---|---|---|---|---|
| 1 | 36 | yes | 0 | 1 and 36 |
| 2 | 18 | yes | 0 | 2 and 18 |
| 3 | 12 | yes | 0 | 3 and 12 |
| 4 | 9 | yes | 0 | 4 and 9 |
| 5 | 7 | yes | 1 | nothing |
| 6 | 6 | yes | 0 | 6 only once |
| 7 | 5 | no | | stop |

In the pair `6 * 6`, both partners are the same number, so add it once. This happens only for a perfect square, such as 36. Every other pair gives two different divisors. So a perfect square has an odd number of divisors, and every other number has an even number.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<long long> divisors(long long n) {  // n >= 1, returns them in increasing order
    vector<long long> small, large;
    // d <= n / d means d * d <= n, but it can never overflow.
    for (long long d = 1; d <= n / d; d++) {
        if (n % d != 0) continue;
        small.push_back(d);
        if (d != n / d) large.push_back(n / d);  // do not add a square root twice
    }
    // The large partners were found from biggest to smallest, so append them backwards.
    small.insert(small.end(), large.rbegin(), large.rend());
    return small;
}

int main() {
    assert(divisors(36) == (vector<long long>{1, 2, 3, 4, 6, 9, 12, 18, 36}));
    assert(divisors(1) == (vector<long long>{1}));
    assert(divisors(13) == (vector<long long>{1, 13}));  // a prime

    vector<long long> many = divisors(1000000000000LL);  // 2^12 * 5^12
    assert((int)many.size() == 13 * 13);
    assert(many.front() == 1 && many.back() == 1000000000000LL);
    cout << "All tests passed\n";
}
```

**Complexity:** O(sqrt n) time, because `d` stops at the square root. The extra space is the list of divisors itself.

### Perfect numbers

A **perfect number** equals the sum of its divisors, not counting itself. For 6 that sum is `1 + 2 + 3 = 6`. The next one is 28.

Use the same pair loop and add as you go. Start `sum` at 1 and `d` at 2. This skips the pair `1` and `n`, so you never add `n` itself. Trace `n = 28`:

| d | Does d divide 28? | Added | sum |
|---|---|---|---|
| start | | | 1 |
| 2 | yes | 2 and 14 | 17 |
| 3 | no | | 17 |
| 4 | yes | 4 and 7 | 28 |
| 5 | no | | 28 |

The loop stops at `d = 6`, because 6 * 6 is more than 28.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

bool isPerfect(int n) {
    if (n <= 1) return false;  // 1 has no divisor other than itself
    long long sum = 1;         // 1 divides everything
    for (int d = 2; d <= n / d; d++) {
        if (n % d != 0) continue;
        sum += d;
        if (d != n / d) sum += n / d;
    }
    return sum == n;
}

int main() {
    assert(isPerfect(6));
    assert(isPerfect(28));
    assert(isPerfect(8128));
    assert(isPerfect(33550336));
    assert(!isPerfect(12));  // 1 + 2 + 3 + 4 + 6 = 16
    assert(!isPerfect(16));  // 4 counts once: 1 + 2 + 4 + 8 = 15
    assert(!isPerfect(1));
    assert(!isPerfect(0));
    cout << "All tests passed\n";
}
```

**Complexity:** O(sqrt n) time. O(1) space.

### Prime check

A **prime** is a whole number greater than 1 whose only divisors are 1 and itself. So 2, 3, 5 and 7 are primes. 1 is not a prime. A number greater than 1 that is not prime is called **composite**.

By the pair rule, `n` is composite exactly when some `d` with `2 <= d` and `d * d <= n` divides it. If such a `d` exists, `n` has an extra divisor. In the other direction, a composite `n` is `a * b` with `2 <= a <= b`, and then `a * a <= n`.

Trace `n = 29`:

| d | 29 / d | d <= 29 / d? | 29 % d |
|---|---|---|---|
| 2 | 14 | yes | 1 |
| 3 | 9 | yes | 2 |
| 4 | 7 | yes | 1 |
| 5 | 5 | yes | 4 |
| 6 | 4 | no, stop | |

No remainder was 0, so 29 is prime.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

bool isPrime(int n) {
    if (n < 2) return false;  // covers 1, 0 and negative numbers
    for (int d = 2; d <= n / d; d++) {
        if (n % d == 0) return false;  // one extra divisor is enough
    }
    return true;
}

int main() {
    assert(isPrime(29));
    assert(isPrime(2));  // the only even prime
    assert(!isPrime(1));
    assert(!isPrime(0));
    assert(!isPrime(-7));
    assert(!isPrime(49));        // the only extra divisor is the square root
    assert(isPrime(2147483647));  // the largest int, no overflow in the loop
    cout << "All tests passed\n";
}
```

**Complexity:** O(sqrt n) time in the worst case, which is when `n` is prime. O(1) space.

### All primes up to n

Calling `isPrime` for every number costs up to O(n sqrt n). The **sieve of Eratosthenes** is much faster. Think of a list of all numbers from 2 to `n`. Take the first number that is not crossed out: it is a prime. Keep it, and cross out all its larger multiples. Then move to the next number that is not crossed out, and do the same.

For `n = 30`:

| p | Is p crossed out? | Cross out | Why start there |
|---|---|---|---|
| 2 | no, prime | 4, 6, 8, ..., 30 | 4 = 2 * 2 |
| 3 | no, prime | 9, 12, 15, ..., 30 | 6 was crossed out by 2 |
| 4 | yes | nothing | its multiples are multiples of 2 |
| 5 | no, prime | 25, 30 | 10, 15 and 20 are done |
| 7 and larger | | nothing new | `p * p` is more than 30 |

What is left: 2, 3, 5, 7, 11, 13, 17, 19, 23, 29.

You can start at `p * p`. A smaller multiple `p * k`, with `1 < k < p`, has a prime factor smaller than `p`. That prime has already crossed it out.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<int> primesUpTo(int n) {  // meant for n up to about 10^7: the table has an entry per number
    vector<int> primes;
    if (n < 2) return primes;
    vector<bool> crossed(n + 1, false);
    for (int p = 2; p <= n; p++) {
        if (crossed[p]) continue;
        primes.push_back(p);
        // long long, because p * p can be larger than an int.
        for (long long m = (long long)p * p; m <= n; m += p) crossed[m] = true;
    }
    return primes;
}

int main() {
    assert(primesUpTo(30) == (vector<int>{2, 3, 5, 7, 11, 13, 17, 19, 23, 29}));
    assert(primesUpTo(1).empty());
    assert(primesUpTo(-5).empty());
    assert(primesUpTo(2) == (vector<int>{2}));  // n itself is included
    assert(primesUpTo(25).back() == 23);        // 25 is a square and must be crossed out
    assert((int)primesUpTo(100).size() == 25);
    assert(primesUpTo(100000).back() == 99991);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log log n) time, a standard result for this sieve. `log log n` grows so slowly that the sieve is close to linear. O(n) space for the table. More uses of the sieve are in [Primes and the Sieve](../11-math-geometry-games/02-primes-and-sieve.md).

### Factorial

The **factorial** of `n`, written `n!`, is `1 * 2 * ... * n`. By definition `0! = 1`. Keep a running product that starts at 1.

```text
4!:  start 1  ->  *2 = 2  ->  *3 = 6  ->  *4 = 24
```

Factorials grow very fast, so know the limits. 12! is the largest that fits in `int`. 20! is the largest that fits in `long long`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long factorial(int n) {  // 0 <= n <= 20, larger values overflow
    long long result = 1;     // start at 1: a product that starts at 0 stays 0
    for (int i = 2; i <= n; i++) result *= i;
    return result;
}

int main() {
    assert(factorial(4) == 24);
    assert(factorial(0) == 1);
    assert(factorial(1) == 1);
    assert(factorial(13) == 6227020800LL);  // already too big for int
    assert(factorial(20) == 2432902008176640000LL);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one multiplication for each number. O(1) space. A recursive version also works, but its call stack uses O(n) space. See [Recursion From Zero](../06-recursion-backtracking-greedy/01-recursion-from-zero.md).

### Fibonacci

In the **Fibonacci** sequence, each term is the sum of the two terms before it. It starts with 0 and 1:

```text
index:  0  1  2  3  4  5  6  7
value:  0  1  1  2  3  5  8  13
```

You only need the last two terms, so you only need two variables. Trace `n = 6`:

| i | next = previous + current | previous after | current after |
|---|---|---|---|
| start | | 0 | 1 |
| 2 | 1 | 1 | 1 |
| 3 | 2 | 1 | 2 |
| 4 | 3 | 2 | 3 |
| 5 | 5 | 3 | 5 |
| 6 | 8 | 5 | 8 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long fibonacci(int n) {  // 0 <= n <= 92, larger values overflow
    if (n == 0) return 0;
    long long previous = 0, current = 1;  // F(0) and F(1)
    for (int i = 2; i <= n; i++) {
        long long next = previous + current;  // never computes a term past F(n)
        previous = current;                   // move this before current changes
        current = next;
    }
    return current;
}

int main() {
    assert(fibonacci(6) == 8);
    assert(fibonacci(0) == 0);
    assert(fibonacci(1) == 1);
    assert(fibonacci(2) == 1);
    assert(fibonacci(46) == 1836311903);    // the largest that fits in int
    assert(fibonacci(47) == 2971215073LL);  // needs long long
    assert(fibonacci(92) == 7540113804746346429LL);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time and O(1) space. The plain recursive version `F(n - 1) + F(n - 2)` takes exponential time, because it computes the same terms again and again. [Dynamic Programming From Zero](../09-dynamic-programming/01-dp-from-zero.md) shows how to fix that.

### Sum of a series

A **series** is a sum of terms that follow a rule. Most series tasks fit one loop with two variables: the **term** and the **sum**. In each pass, build the term, then add it.

| Series | How to build term k |
|---|---|
| `1 + 2 + ... + n` | `k` |
| `1 + 4 + 9 + ... + n*n` | `k * k` |
| `1 - 2 + 3 - 4 + ...` | `k`, with a sign that flips each pass |
| `1 + 1/2 + ... + 1/n` | `1.0 / k` |
| `1 + 1/1! + 1/2! + ... + 1/n!` | the previous term divided by `k` |

The last row shows an important habit. Do not compute each factorial from the start. Build each term from the previous one. Trace it for `n = 4`:

| k | term = term / k | sum |
|---|---|---|
| start | 1 | 1 |
| 1 | 1 | 2 |
| 2 | 0.5 | 2.5 |
| 3 | 0.1667 | 2.6667 |
| 4 | 0.0417 | 2.7083 |

Some sums also have a formula that costs O(1):

- `1 + 2 + ... + n = n * (n + 1) / 2`
- `1 + 4 + ... + n*n = n * (n + 1) * (2n + 1) / 6`

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long sumByLoop(int n) {
    long long sum = 0;
    for (long long k = 1; k <= n; k++) sum += k;
    return sum;
}

long long sumByFormula(int n) {  // n >= 0
    return (long long)n * ((long long)n + 1) / 2;
}

long long sumOfSquares(int n) {  // 0 <= n <= 10^6, so the product fits
    return (long long)n * (n + 1) * (2LL * n + 1) / 6;
}

long long alternatingSum(int n) {  // 1 - 2 + 3 - 4 + ...
    long long sum = 0;
    int sign = 1;
    for (int k = 1; k <= n; k++) {
        sum += (long long)sign * k;
        sign = -sign;
    }
    return sum;
}

double harmonicSum(int n) {
    double sum = 0.0;
    for (int k = 1; k <= n; k++) sum += 1.0 / k;  // 1 / k would be integer division
    return sum;
}

double factorialSeries(int n) {  // 1 + 1/1! + ... + 1/n!
    double term = 1.0, sum = 1.0;
    for (int k = 1; k <= n; k++) {
        term /= k;  // 1/(k-1)! becomes 1/k!
        sum += term;
    }
    return sum;
}

bool close(double a, double b) {  // never compare computed doubles with ==
    return fabs(a - b) < 1e-9;
}

int main() {
    assert(sumByLoop(4) == 10 && sumByFormula(4) == 10);
    assert(sumByLoop(0) == 0 && sumByFormula(0) == 0);
    assert(sumByLoop(100000) == 5000050000LL);  // too big for int
    assert(sumByFormula(100000) == 5000050000LL);

    assert(sumOfSquares(4) == 30);
    assert(sumOfSquares(1000000) == 333333833333500000LL);

    assert(alternatingSum(4) == -2);
    assert(alternatingSum(5) == 3);

    assert(close(harmonicSum(1), 1.0));
    assert(close(harmonicSum(4), 25.0 / 12));

    assert(close(factorialSeries(0), 1.0));
    assert(close(factorialSeries(4), 65.0 / 24));
    assert(close(factorialSeries(15), 2.718281828459045));  // it approaches the number e
    cout << "All tests passed\n";
}
```

**Complexity:** each loop is O(n) time and O(1) space. Each formula is O(1).

## 4. Array tasks

### Max, min, sum, even and odd in one pass

All of these ask for one summary of the whole list. Keep one variable for each answer, and update all of them as you visit each value.

Trace `[4, -3, 7, 2, -8]`:

| Value | largest | smallest | sum | even | odd |
|---|---|---|---|---|---|
| start (from 4, not yet counted) | 4 | 4 | 0 | 0 | 0 |
| 4 | 4 | 4 | 4 | 1 | 0 |
| -3 | 4 | -3 | 1 | 1 | 1 |
| 7 | 7 | -3 | 8 | 1 | 2 |
| 2 | 7 | -3 | 10 | 2 | 2 |
| -8 | 7 | -8 | 2 | 3 | 2 |

`largest` and `smallest` start at the first value. A start value of 0 would give a wrong `largest` when every value is negative, and a wrong `smallest` when every value is positive. Because the code reads the first value, the array must not be empty.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Summary {
    int largest;
    int smallest;
    long long sum;  // many large ints do not fit in int
    int evens;
    int odds;
};

Summary summarize(const vector<int>& nums) {  // nums must not be empty
    Summary result{nums[0], nums[0], 0, 0, 0};
    for (int value : nums) {
        result.largest = max(result.largest, value);
        result.smallest = min(result.smallest, value);
        result.sum += value;
        if (value % 2 == 0) result.evens++;
        else result.odds++;  // -3 % 2 is -1, so do not test for "== 1"
    }
    return result;
}

int main() {
    Summary a = summarize({4, -3, 7, 2, -8});
    assert(a.largest == 7 && a.smallest == -8 && a.sum == 2);
    assert(a.evens == 3 && a.odds == 2);

    Summary one = summarize({-5});
    assert(one.largest == -5 && one.smallest == -5 && one.sum == -5);
    assert(one.evens == 0 && one.odds == 1);

    Summary big = summarize({2000000000, 2000000000});
    assert(big.sum == 4000000000LL);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one pass. O(1) space.

### Second largest

First ask what "second" means. In `[5, 9, 9, 3]`, is the answer 5 (the second largest **different value**) or 9 (the second item after sorting from largest to smallest)? The code below finds the second different value.

Keep two variables: `first` for the best value and `second` for the next best. A new value can do one of three things:

- It beats `first`. Then the old `first` moves down to `second`.
- It is smaller than `first` but beats `second`. Then it replaces `second`.
- Anything else changes nothing. This includes a value equal to `first`.

Trace `[5, 9, 9, 3, 7]`:

| Value | What happens | first | second |
|---|---|---|---|
| start | | none | none |
| 5 | beats first | 5 | none |
| 9 | beats first, 5 moves down | 9 | 5 |
| 9 | equal to first, nothing | 9 | 5 |
| 3 | does not beat second | 9 | 5 |
| 7 | between them | 9 | 7 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

const long long NONE = LLONG_MIN;  // no int has this value, so it can mean "not found"

long long secondLargest(const vector<int>& nums) {
    long long first = NONE, second = NONE;
    for (int value : nums) {
        if (value > first) {
            second = first;  // save the old best before you replace it
            first = value;
        } else if (value < first && value > second) {
            second = value;  // "value < first" keeps duplicates of the best out
        }
    }
    return second;
}

int main() {
    assert(secondLargest({5, 9, 9, 3, 7}) == 7);
    assert(secondLargest({5, 9, 9, 3}) == 5);
    assert(secondLargest({9, 5}) == 5);        // the largest comes first
    assert(secondLargest({-1, -2}) == -2);
    assert(secondLargest({7, 7, 7}) == NONE);  // only one different value
    assert(secondLargest({4}) == NONE);
    assert(secondLargest({}) == NONE);
    assert(secondLargest({INT_MIN, 5}) == INT_MIN);  // a real answer, not NONE
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time and O(1) space. Sorting also works, but it costs O(n log n).

### Reverse an array

Put one index at each end. Swap the two values, then move both indexes toward the middle. Trace `[1, 2, 3, 4, 5]`:

| left | right | Action | Array after |
|---|---|---|---|
| 0 | 4 | swap 1 and 5 | `[5, 2, 3, 4, 1]` |
| 1 | 3 | swap 2 and 4 | `[5, 4, 3, 2, 1]` |
| 2 | 2 | stop, `left < right` is false | `[5, 4, 3, 2, 1]` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

void reverseArray(vector<int>& nums) {
    int left = 0;
    int right = (int)nums.size() - 1;  // -1 for an empty array, so the loop does not run
    while (left < right) {             // stop in the middle, or you swap everything back
        swap(nums[left], nums[right]);
        left++;
        right--;
    }
}

int main() {
    vector<int> odd{1, 2, 3, 4, 5};
    reverseArray(odd);
    assert(odd == (vector<int>{5, 4, 3, 2, 1}));

    vector<int> even{1, 2, 3, 4};
    reverseArray(even);
    assert(even == (vector<int>{4, 3, 2, 1}));  // the indexes cross without meeting

    vector<int> empty;
    reverseArray(empty);
    assert(empty.empty());

    vector<int> one{7};
    reverseArray(one);
    assert(one == (vector<int>{7}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, with n / 2 swaps. O(1) space. The library call `reverse(nums.begin(), nums.end())` does the same job, but a test may ask you to write it yourself. This is your first use of [two pointers from both ends](../05-core-patterns/01-two-pointers-opposite-ends.md).

## 5. String tasks

A string is a list of characters, so the same one-pass loops work. More about strings is in [Strings From Zero](../02-arrays-strings-hashing/02-strings-from-zero.md).

### Count vowels

The vowels are `a`, `e`, `i`, `o` and `u`. Turn each character into lower case first, so that you compare with only five letters. In `"Hello World"` the vowels are `e`, `o` and `o`, so the answer is 3. Whether `y` counts depends on the task, so ask.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int countVowels(const string& s) {
    int count = 0;
    for (unsigned char c : s) {  // tolower needs a value that is not negative
        char lower = (char)tolower(c);
        if (lower == 'a' || lower == 'e' || lower == 'i' || lower == 'o' || lower == 'u') count++;
    }
    return count;
}

int main() {
    assert(countVowels("Hello World") == 3);
    assert(countVowels("") == 0);
    assert(countVowels("AEIOUaeiou") == 10);  // both cases
    assert(countVowels("rhythm 123") == 0);   // spaces and digits are not vowels
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time and O(1) space.

### Count words

Here a **word** is a run of characters with no space inside. The trap is that there may be several spaces together, or spaces at the ends. So do not count spaces. Count the places where a word **starts**: a character that is not a space, at index 0 or right after a space.

```text
index:  0  1  2  3  4  5  6  7
char:   _  t  o  _  _  b  e  _        ( _ means a space )
starts:    ^           ^              2 words
```

The second way uses `stringstream`. The statement `in >> word` skips the spaces and reads the next word.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int countWords(const string& s) {
    int words = 0;
    for (int i = 0; i < (int)s.size(); i++) {
        // i == 0 is checked first, so s[i - 1] is never read at index -1.
        bool startsWord = s[i] != ' ' && (i == 0 || s[i - 1] == ' ');
        if (startsWord) words++;
    }
    return words;
}

int countWordsWithStream(const string& s) {
    stringstream in(s);
    string word;
    int words = 0;
    while (in >> word) words++;  // false when there is nothing left to read
    return words;
}

int main() {
    vector<pair<string, int>> cases{
        {" to  be ", 2}, {"", 0}, {"    ", 0}, {"one", 1}, {"a b c", 3}};
    for (const auto& [text, expected] : cases) {
        assert(countWords(text) == expected);
        assert(countWordsWithStream(text) == expected);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time for both. The first uses O(1) space. The stream copies the string, so it uses O(n) space.

The two ways differ on tabs and line breaks. `stringstream` treats them as separators, but the first loop only knows the space character.

### Character frequency

A **frequency** is the number of times something appears. For lowercase letters, use a table of 26 counters. The expression `c - 'a'` turns `'a'` into 0, `'b'` into 1, and `'z'` into 25.

Trace `"banana"`:

| Character read | a | b | n |
|---|---|---|---|
| b | 0 | 1 | 0 |
| a | 1 | 1 | 0 |
| n | 1 | 1 | 1 |
| a | 2 | 1 | 1 |
| n | 2 | 1 | 2 |
| a | 3 | 1 | 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Counts the lowercase letters and skips every other character.
array<int, 26> letterCounts(const string& s) {
    array<int, 26> count{};  // the braces set all 26 counters to 0
    for (char c : s) {
        if (c >= 'a' && c <= 'z') count[c - 'a']++;  // the check keeps the index in range
    }
    return count;
}

string describe(const string& s) {
    array<int, 26> count = letterCounts(s);
    string result;
    for (int i = 0; i < 26; i++) {
        if (count[i] == 0) continue;
        if (!result.empty()) result += ' ';
        result += (char)('a' + i);
        result += "=" + to_string(count[i]);
    }
    return result;
}

int main() {
    assert(describe("banana") == "a=3 b=1 n=2");
    assert(describe("") == "");
    assert(describe("Zz z!") == "z=2");  // capital Z and ! are skipped
    assert(letterCounts("zzz")[25] == 3);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time. O(1) space, because the table always has 26 entries.

If the string can hold any 8-bit character, use a table of size 256 and read each character as `unsigned char`. If the keys are words or large numbers, use a [hash table](../02-arrays-strings-hashing/03-hash-tables-from-zero.md).

### Reverse the words

"Reverse the words" can mean two things. Ask which one.

| Input | Reverse the order of the words | Reverse the letters inside each word |
|---|---|---|
| `the sky` | `sky the` | `eht yks` |

For the first meaning, read all words into a list, then join them from last to first. For the second, find where each word ends and reverse that piece.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Returns the words in reverse order, with exactly one space between them.
string reverseWordOrder(const string& s) {
    stringstream in(s);
    vector<string> words;
    string word;
    while (in >> word) words.push_back(word);

    string result;
    for (int i = (int)words.size() - 1; i >= 0; i--) {
        if (!result.empty()) result += ' ';
        result += words[i];
    }
    return result;
}

// Keeps every space where it was and turns each word around.
string reverseEachWord(string s) {
    int start = 0;  // first index of the current word
    for (int i = 0; i <= (int)s.size(); i++) {
        // The end of the string also ends a word, so i goes up to size().
        if (i == (int)s.size() || s[i] == ' ') {
            reverse(s.begin() + start, s.begin() + i);
            start = i + 1;
        }
    }
    return s;
}

int main() {
    assert(reverseWordOrder("the sky is blue") == "blue is sky the");
    assert(reverseWordOrder("  hello   world ") == "world hello");  // extra spaces go away
    assert(reverseWordOrder("") == "");

    assert(reverseEachWord("the sky") == "eht yks");
    assert(reverseEachWord(" ab  cd ") == " ba  dc ");  // spaces stay
    assert(reverseEachWord("") == "");
    cout << "All tests passed\n";
}
```

**Complexity:** `reverseWordOrder` takes O(n) time and O(n) space for the word list. `reverseEachWord` takes O(n) time. It needs O(1) extra space besides its own copy of the string.

## 6. Matrix tasks

A **matrix** is a grid of numbers with rows and columns. In C++ you can store it as `vector<vector<int>>`, and `grid[r][c]` is the value in row `r`, column `c`. All rows must have the same length here.

### Sum of each row (and column)

```text
         c=0 c=1 c=2    row sum
  r=0  [  1   2   3 ]      6
  r=1  [  4   5   6 ]     15
col sum   5   7   9
```

For row sums, the outer loop picks a row and the inner loop walks along it. `total` is declared **inside** the outer loop, so each row starts again at 0.

| r | total at the start | after c=0 | after c=1 | after c=2 |
|---|---|---|---|---|
| 0 | 0 | 1 | 3 | 6 |
| 1 | 0 | 4 | 9 | 15 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<long long> rowSums(const vector<vector<int>>& grid) {
    vector<long long> sums;
    for (const vector<int>& row : grid) {
        long long total = 0;  // a new total for each row
        for (int value : row) total += value;
        sums.push_back(total);
    }
    return sums;
}

vector<long long> columnSums(const vector<vector<int>>& grid) {
    if (grid.empty()) return {};  // grid[0] does not exist
    vector<long long> sums(grid[0].size(), 0);
    for (int r = 0; r < (int)grid.size(); r++) {
        for (int c = 0; c < (int)grid[r].size(); c++) sums[c] += grid[r][c];
    }
    return sums;
}

int main() {
    vector<vector<int>> grid{{1, 2, 3}, {4, 5, 6}};
    assert(rowSums(grid) == (vector<long long>{6, 15}));
    assert(columnSums(grid) == (vector<long long>{5, 7, 9}));
    assert(rowSums({}).empty());
    assert(columnSums({}).empty());
    assert(rowSums({{-5}}) == (vector<long long>{-5}));
    assert(columnSums({{2000000000}, {2000000000}}) == (vector<long long>{4000000000LL}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(rows * cols) time, because each cell is read once. The answer itself takes one number for each row or column.

### Transpose

The **transpose** turns rows into columns. The value at row `r`, column `c` moves to row `c`, column `r`. So a 2 by 3 grid becomes a 3 by 2 grid.

```text
1 2 3          1 4
4 5 6    ->    2 5
               3 6
```

For a **square** grid you can do it in place. Swap each cell above the main diagonal with its mirror below. (The main diagonal holds the cells where `r == c`.) So the inner loop starts at `c = r + 1`. If it started at 0, each pair would be swapped twice and nothing would change.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<vector<int>> transpose(const vector<vector<int>>& grid) {
    if (grid.empty()) return {};
    int rows = grid.size(), cols = grid[0].size();
    vector<vector<int>> result(cols, vector<int>(rows));  // the sizes are swapped
    for (int r = 0; r < rows; r++) {
        for (int c = 0; c < cols; c++) result[c][r] = grid[r][c];
    }
    return result;
}

void transposeSquare(vector<vector<int>>& grid) {  // rows must equal columns
    int n = grid.size();
    for (int r = 0; r < n; r++) {
        for (int c = r + 1; c < n; c++) swap(grid[r][c], grid[c][r]);  // each pair once
    }
}

int main() {
    vector<vector<int>> wide{{1, 2, 3}, {4, 5, 6}};
    assert(transpose(wide) == (vector<vector<int>>{{1, 4}, {2, 5}, {3, 6}}));
    assert(transpose(transpose(wide)) == wide);  // twice gives the original
    assert(transpose({{1, 2, 3}}) == (vector<vector<int>>{{1}, {2}, {3}}));
    assert(transpose({}).empty());

    vector<vector<int>> square{{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};
    transposeSquare(square);
    assert(square == (vector<vector<int>>{{1, 4, 7}, {2, 5, 8}, {3, 6, 9}}));

    vector<vector<int>> one{{5}};
    transposeSquare(one);
    assert(one == (vector<vector<int>>{{5}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(rows * cols) time. `transpose` needs O(rows * cols) space for the new grid. `transposeSquare` needs O(1) extra space.

## Common pitfalls

1. **Starting the largest value at 0.** With `best = 0`, the list `[-3, -1]` answers 0, which is not even in the list. Start from the first element.
2. **Testing for odd with `x % 2 == 1`.** For a negative odd number, C++ gives -1. Use `x % 2 != 0`.
3. **Overflow.** `13!`, the sum of two numbers near 2 billion, and `d * d` for large `d` do not fit in `int`. Use `long long`, or write the loop condition as `d <= n / d`.
4. **Integer division in a series.** `1 / k` is 0 for every `k` above 1. Write `1.0 / k`.
5. **Using `n` after the digit loop has destroyed it.** The loop ends with `n == 0`, so comparing the result with `n` is wrong. Run the loop on a copy.
6. **A variable in the wrong place.** A row total declared outside the row loop keeps growing across rows. A Floyd counter declared inside it restarts at 1.
7. **Visiting each pair twice.** Reversing with `i` from 0 to the end, or transposing with `c` from 0, swaps everything back. Stop at the middle or at the diagonal.
8. **Forgetting the small inputs.** 0 has one digit. 1 is not prime and not perfect. `0!` is 1. An empty list has no largest value.

## Practice list

Ordered from easier to harder inside each group. Write the code, then trace one small input by hand.

Numbers:

- [ ] [Fizz Buzz](https://leetcode.com/problems/fizz-buzz/) (LeetCode 412, Easy): test "divisible by both" before the single cases.
- [ ] [Subtract the Product and Sum of Digits of an Integer](https://leetcode.com/problems/subtract-the-product-and-sum-of-digits-of-an-integer/) (LeetCode 1281, Easy): one digit loop with two variables.
- [ ] [Palindrome Number](https://leetcode.com/problems/palindrome-number/) (LeetCode 9, Easy): handle negative numbers first.
- [ ] [Add Digits](https://leetcode.com/problems/add-digits/) (LeetCode 258, Easy): a digit loop inside an outer loop.
- [ ] [Self Dividing Numbers](https://leetcode.com/problems/self-dividing-numbers/) (LeetCode 728, Easy): check for a zero digit before you divide by it.
- [ ] [Count Odd Numbers in an Interval Range](https://leetcode.com/problems/count-odd-numbers-in-an-interval-range/) (LeetCode 1523, Easy): find a formula instead of a loop.
- [ ] [Perfect Number](https://leetcode.com/problems/perfect-number/) (LeetCode 507, Easy): add divisors in pairs.
- [ ] [Three Divisors](https://leetcode.com/problems/three-divisors/) (LeetCode 1952, Easy): count the divisors.
- [ ] [N-th Tribonacci Number](https://leetcode.com/problems/n-th-tribonacci-number/) (LeetCode 1137, Easy): Fibonacci with three variables.
- [ ] [The kth Factor of n](https://leetcode.com/problems/the-kth-factor-of-n/) (LeetCode 1492, Medium): list the divisors in order.
- [ ] [Reverse Integer](https://leetcode.com/problems/reverse-integer/) (LeetCode 7, Medium): check for overflow before you multiply by 10.
- [ ] [Count Primes](https://leetcode.com/problems/count-primes/) (LeetCode 204, Medium): use a sieve, and note that it counts primes strictly below `n`.
- [ ] [Factorial Trailing Zeroes](https://leetcode.com/problems/factorial-trailing-zeroes/) (LeetCode 172, Medium): count the factors of 5, and never compute the factorial.

Patterns, arrays, strings and matrices:

- [ ] [Pascal's Triangle](https://leetcode.com/problems/pascals-triangle/) (LeetCode 118, Easy): each inner value is the sum of the two above it.
- [ ] [Max Consecutive Ones](https://leetcode.com/problems/max-consecutive-ones/) (LeetCode 485, Easy): a current run and a best run.
- [ ] [Third Maximum Number](https://leetcode.com/problems/third-maximum-number/) (LeetCode 414, Easy): keep the best three different values.
- [ ] [Reverse String](https://leetcode.com/problems/reverse-string/) (LeetCode 344, Easy): two indexes from both ends.
- [ ] [Determine if String Halves Are Alike](https://leetcode.com/problems/determine-if-string-halves-are-alike/) (LeetCode 1704, Easy): count the vowels in each half.
- [ ] [Number of Segments in a String](https://leetcode.com/problems/number-of-segments-in-a-string/) (LeetCode 434, Easy): count where each word starts.
- [ ] [Length of Last Word](https://leetcode.com/problems/length-of-last-word/) (LeetCode 58, Easy): scan from the end.
- [ ] [Reverse Words in a String III](https://leetcode.com/problems/reverse-words-in-a-string-iii/) (LeetCode 557, Easy): turn each word around and keep the spaces.
- [ ] [First Unique Character in a String](https://leetcode.com/problems/first-unique-character-in-a-string/) (LeetCode 387, Easy): count first, then scan again.
- [ ] [Richest Customer Wealth](https://leetcode.com/problems/richest-customer-wealth/) (LeetCode 1672, Easy): the largest row sum.
- [ ] [Matrix Diagonal Sum](https://leetcode.com/problems/matrix-diagonal-sum/) (LeetCode 1572, Easy): do not count the center twice.
- [ ] [Transpose Matrix](https://leetcode.com/problems/transpose-matrix/) (LeetCode 867, Easy): the new grid has its sizes swapped.
- [ ] [Reverse Words in a String](https://leetcode.com/problems/reverse-words-in-a-string/) (LeetCode 151, Medium): read the words, then join them from last to first.

## Interview questions

<details>
<summary><strong>Q1. How do you solve a pattern you have never seen?</strong></summary>

I draw it for a small `n` and number the rows. For each row I count the spaces and the symbols, and I find a formula for each count from the row number. The outer loop then goes over the rows, and the inner work builds one row. I check the formulas on the first and the last row.

</details>

<details>
<summary><strong>Q2. Why is it enough to test divisors up to the square root?</strong></summary>

Divisors come in pairs `d` and `n / d`. Both cannot be larger than the square root, because their product would then be larger than `n`. So every pair has a member that is at most the square root. Testing those members finds every pair, in O(sqrt n) time.

</details>

<details>
<summary><strong>Q3. Reverse a 32-bit integer without using a 64-bit type. How do you detect overflow?</strong></summary>

I check before the step `reversed = reversed * 10 + digit`. If `reversed` is already above `INT_MAX / 10` or below `INT_MIN / 10`, the multiplication would overflow, so I return the value the task asks for. When it equals the limit, the next digit is the first digit of a 10-digit input, which is only 1 or 2 in size, so it still fits. I must not check after the step, because signed overflow is undefined behaviour in C++.

</details>

<details>
<summary><strong>Q4. Find the second largest value in one pass. What about duplicates?</strong></summary>

I keep the best value and the second best. A new value above the best pushes the old best down. A value strictly between the two replaces the second best. The word "strictly" keeps a copy of the best out of second place, and I ask first whether the interviewer wants the second different value.

</details>

<details>
<summary><strong>Q5. You can sum 1 to n with a loop or with a formula. Which do you use?</strong></summary>

The formula `n * (n + 1) / 2` takes O(1) time and the loop takes O(n). I use the formula, with a 64-bit type for the product. The loop is still useful when the terms follow a rule with no simple formula.

</details>

<details>
<summary><strong>Q6. Why is the plain recursive Fibonacci slow, and how do you fix it?</strong></summary>

Each call makes two more calls, and the same terms are computed again and again, so the time grows exponentially with `n`. A loop that keeps only the last two terms takes O(n) time and O(1) space. Storing each computed term, called memoization, also gives O(n) time. A likely follow-up is the limit: F(92) is the last term that fits in a signed 64-bit integer.

</details>
