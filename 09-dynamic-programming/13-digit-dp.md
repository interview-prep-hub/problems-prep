# Digit DP

> **Level:** Advanced · **Priority:** T2 · **Time:** 210 min · **Read first:** [DP from zero](01-dp-from-zero.md), [Bit manipulation](../05-core-patterns/17-bit-manipulation.md) · **Next:** [Counting and probability DP](14-counting-and-probability-dp.md)

Digit DP counts the numbers in a huge range that obey a rule about their digits. You do not visit them. You build them digit by digit and reuse the work for prefixes that behave the same way.

## Quick revision

- **Use it** to count (or add up something over) the integers in `[L, R]`, when the rule is about their digits and `R` is too big to loop over.
- Write `f(N)` = how many numbers in `[0, N]` obey the rule. Then the answer is `f(R) - f(L - 1)`, and `f(-1) = 0`.
- Fill digits from **left to right**: `solve(position, state, tight)`.
- **Tight** means: every digit so far equals the digit of `N`. Then the next digit is at most the digit of `N`. Otherwise it is at most 9.
- `nextTight = tight && digit == limit`. Once a digit is below the limit, the rest is free for good.
- **State** summarizes the prefix: digit sum, remainder, previous digit, mask of used digits.
- **Memo only the non-tight calls.** A tight call must not read it. There is only one tight prefix at each position, so storing it is useless.
- **Leading zeros** are padding. If the rule would notice them, track whether the number has "started".
- Time is about `positions * states * 10`, and space `positions * states`. A number up to 10^18 has only 19 digits.
- If every free block has a **formula** (such as `D^m`), skip the memo and walk the digits of `N`.
- For a bound given as a long string, use `f(R) - f(L) + (1 if L itself is good)`.
- With a modulus, a difference can be negative: add `MOD` before the last `%`.

## How to recognize it

Ask these four questions. If all four answers are yes, use digit DP.

1. Does the problem ask you to **count** integers (or add up something over them) in a range?
2. Is the range too big to loop over, such as up to 10^9, 10^18, or a bound given as a 100-digit string?
3. Is the rule about how each number is **written**, in base 10, base 2 or another base?
4. Can you check the rule by reading the digits left to right, while remembering only a **small summary**?

| Words in the problem | What they tell you |
|---|---|
| "how many integers in the range [low, high] ..." | Count with `f(high) - f(low - 1)` |
| "<= 10^18", "given as a numeric string" | Looping is impossible, but a number has few digits |
| "sum of digits is ...", "digit sum between a and b" | State: the sum so far |
| "unique digits", "repeated digit", "all digits distinct" | State: a bit mask of used digits |
| "adjacent digits differ by ...", "digits never decrease", "no consecutive ones" | State: the previous digit |
| a digit rule **and** "divisible by k" | Add the value modulo k to the state |
| "does not contain 13" | State: how much of the forbidden text the last digits match |
| "using only these digits" | Tight walk plus powers ([P3](#p3-numbers-at-most-n-given-digit-set-leetcode-902-hard)) |
| "total number of digit d in all numbers up to n" | A sum over numbers, not a count of numbers ([P5](#p5-number-of-digit-one-leetcode-233-hard)) |
| "binary representation" | Base 2: each position is a bit |
| "find the k-th number whose digits ..." | [Binary search](../04-sorting-searching/07-binary-search-on-answer.md) on x, using `f(x)` as the check |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| A small range, such as n <= 10^5 | [A plain loop](../02-arrays-strings-hashing/06-simulation-and-enumeration.md) | Checking every number is fast enough and has fewer bugs. |
| Very few numbers can match, such as "digits 1, 2, 3 in a row" | [Generate them all](../02-arrays-strings-hashing/06-simulation-and-enumeration.md), then filter | A short list needs no DP. |
| Only "divisible by k" in `[L, R]`, with L >= 1 | [Arithmetic](../11-math-geometry-games/01-number-basics.md): `R / k - (L - 1) / k` | The digits do not matter. |
| "divisible by a or b or c" | [Inclusion-exclusion](../11-math-geometry-games/04-combinatorics.md) | The rule is about the value, not the writing. |
| Count strings of length n with a rule, and no upper bound | [1D DP](02-one-dimensional-dp.md) or [counting DP](14-counting-and-probability-dp.md) | There is no `N`, so there is no tight flag. |
| The same, but the length n is up to 10^18 | [Matrix exponentiation](../11-math-geometry-games/05-matrix-exponentiation.md) | You cannot walk 10^18 positions one by one. |
| "remove k digits to make the smallest number" | [Monotonic stack](../05-core-patterns/12-monotonic-stack.md) | You change one number. You do not count many numbers. |
| Assign about 20 **items**, each once | [Bitmask DP](12-bitmask-dp.md) | There are no digits and no bound. |

## 1. The idea in plain English

Think of a number lock with three wheels, set from left to right. The other two wheels often behave the same way, whatever you put on the first. So you count the endings once and reuse that count.

Here is a tiny problem: **how many numbers from 0 to 325 do not use the digit 4?**

Write every number with three digits, so 7 is `007`. Choose the digits from left to right, and count whole **blocks**. A block is all the numbers that start with the same digits. The block `100` to `199` is below 325, so it holds 9 * 9 = 81 good numbers.

## 2. The tight flag, drawn digit by digit

```text
N = 325, rule: no digit 4.   T = tight, F = free

start (T)
 |
 +-- 0, 1, 2 ---> (F)  two positions left: 9 * 9 = 81 each        243
 |
 +-- 3 ---------> (T)
                   |
                   +-- 0, 1 ---> (F)  one position left: 9 each    18
                   |
                   +-- 2 ------> (T)
                                  |
                                  +-- 0, 1, 2, 3, 5                 5
                                      (4 is banned, 6 to 9 pass N)
                                                          total   266
```

You covered 326 numbers with a few multiplications.

`N` is the upper **bound**, and a **prefix** is the digits chosen so far. A prefix is **tight** if it equals the prefix of `N` of the same length. It is **free** if it is already smaller.

- Tight: the next digit may be `0` to `N[position]`. A bigger digit would make the number bigger than `N`.
- Free: the next digit may be `0` to `9`. Whatever you add, the number stays below `N`.
- Tight stays tight only if you choose the limit digit itself. Free never becomes tight again.

In code:

```cpp snippet
int limit = tight ? digits[pos] - '0' : 9;
for (int d = 0; d <= limit; d++) {
    bool nextTight = tight && d == limit;
```

## 3. Memo states: what to remember

For "no digit 4", the past does not matter at all. For most rules, it matters a little. Take the rule "the digit sum is 10", with `N = 9999`. The prefixes `14` and `23` both have sum 5, both are free, and both have two positions left. So they have exactly the same number of good endings. Compute it once and store it.

The **state** must hold everything about the prefix that can change the answer for the ending, and nothing more.

| Rule about the number | State to keep | Number of states |
|---|---|---|
| Digit sum equals s | sum so far | at most 9 * length + 1 |
| Digit sum divisible by k | sum % k | k |
| The number itself divisible by k | value so far % k | k |
| No two equal neighbors | previous digit, or "not started" | 11 |
| All digits different | mask of used digits | 1024 |
| No `11` in binary | previous bit | 2 |
| Does not contain `13` | was the previous digit a 1 | 2 |

For longer forbidden words, the state comes from a [matching automaton](../10-string-algorithms/08-finite-automata-and-regex.md): how much of the word the latest digits match.

To combine two rules, keep both summaries. The numbers of states multiply.

**Why only free calls use the memo.** A tight call may have a smaller limit than a free one. If it **reads** a stored free count, it counts numbers above `N`. Storing its own result is useless: the diagram shows only **one** tight prefix at each depth, the one that spells `N`.

**Cost.** There are `positions * states` stored calls, and each tries at most 10 digits.

## 4. Leading zeros, and the template

When `N = 105`, there are three positions, so the number 7 is built as `007`. For "no digit 4" or "digit sum", the extra zeros change nothing. For other rules they do.

Take the rule "no two neighboring digits are equal". The number 7 is good. But `007` has two equal zeros, so a careless solution rejects it.

The fix is to know whether the number has **started**, which means that a nonzero digit has been placed. Before that, a 0 is only padding. Here the state is the previous digit, and the extra value `10` means "not started".

Trace for `N = 105`:

| First digit | State after | Tight after | Endings | Count |
|---|---|---|---|---|
| 0 | not started | no | the numbers 0 to 99: ten with one digit, 81 good ones with two digits | 91 |
| 1 | previous = 1 | yes | second digit must be 0 (the limit), then third digit 1 to 5 | 5 |

The total is 96. Without the "not started" state, all of 0 to 9 are lost, because each is padded as `00x`. That solution answers 86.

This is the template. For a new problem, change the state, the rejected digits and the value at the end.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

const int NONE = 10;  // previous digit when the number has not started yet

// Number of good ways to fill the positions from pos to the end.
long long countFrom(int pos, int previous, bool tight, const string& digits,
                    vector<array<long long, 11>>& memo) {
    if (pos == (int)digits.size()) return 1;  // one complete good number
    if (!tight && memo[pos][previous] != -1) return memo[pos][previous];

    int limit = tight ? digits[pos] - '0' : 9;
    long long total = 0;
    for (int d = 0; d <= limit; d++) {
        if (d == previous) continue;  // NONE is 10, so it never equals a digit
        bool stillNotStarted = previous == NONE && d == 0;
        int next = stillNotStarted ? NONE : d;  // padding zeros are not remembered
        bool nextTight = tight && d == limit;
        total += countFrom(pos + 1, next, nextTight, digits, memo);
    }
    if (!tight) memo[pos][previous] = total;  // tight answers depend on N, do not share them
    return total;
}

// How many x in [0, n] have no two equal neighboring digits.
long long countUpTo(long long n) {
    if (n < 0) return 0;
    string digits = to_string(n);
    array<long long, 11> unknown;
    unknown.fill(-1);
    vector<array<long long, 11>> memo(digits.size(), unknown);
    return countFrom(0, NONE, true, digits, memo);
}

bool isGood(int x) {
    string s = to_string(x);
    for (int i = 1; i < (int)s.size(); i++) {
        if (s[i] == s[i - 1]) return false;
    }
    return true;
}

int main() {
    assert(countUpTo(105) == 96);
    assert(countUpTo(0) == 1);    // only the number 0
    assert(countUpTo(11) == 11);  // 0 to 10 are good, 11 is not

    int running = 0;  // compare with the plain loop
    for (int x = 0; x <= 3000; x++) {
        running += isGood(x);
        assert(countUpTo(x) == running);
    }
    cout << "All tests passed\n";
}
```

## 5. Ranges, and a version without memo

The DP handles one upper bound well. A lower bound as well would need a second tight flag. Subtraction avoids it:

```text
0 ............. L-1 | L ................. R
\____ f(L - 1) ____/
\_________________ f(R) __________________/

count in [L, R] = f(R) - f(L - 1)
```

This works because each number is good or bad on its own. Watch three details:

- **L = 0.** Define `f(-1) = 0`.
- **L is a long string.** Subtracting 1 from a string is easy to get wrong. Use `f(R) - f(L)`, then add 1 if `L` itself is good.
- **Modulus.** Write `(a - b + MOD) % MOD`.

The memo recursion is the safe default. When every free block has a formula, you can instead **walk along `N`**: at each position, add the blocks below the limit digit, then fix that digit and move on.

## 6. Solved problems

### P1. Count Numbers with Unique Digits ([LeetCode 357](https://leetcode.com/problems/count-numbers-with-unique-digits/), Medium)

**Problem:** Given `n` from 0 to 8, count the integers `x` with `0 <= x < 10^n` whose digits are all different.

**Example:** `n = 3` gives `739`. Of the 1000 numbers from 0 to 999, 261 repeat a digit.

**Pattern:** Combinatorics

**How to recognize it:** You count numbers by a rule about their digits. The bound is `10^n`, so every number with at most `n` digits is allowed. There is no tight flag: all positions are free.

**Brute force:** Check the digits of all `10^n` numbers. That is O(n * 10^n) time: 100 million numbers when n = 8.

**Key idea:** Count each length separately. The first digit has 9 choices (not 0). The second also has 9 (0 returns, the first digit is gone). Then 8, 7 and so on.

**Dry run:** on `n = 3`.

| Length | Choices per position | Numbers of this length | Total |
|---|---|---|---|
| 1 (includes 0) | 10 | 10 | 10 |
| 2 | 9 * 9 | 81 | 91 |
| 3 | 9 * 9 * 8 | 648 | 739 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int countNumbersWithUniqueDigits(int n) {
        if (n == 0) return 1;  // only the number 0
        int total = 10;        // 0 to 9
        int ofThisLength = 9;  // 1 to 9
        for (int length = 2; length <= n; length++) {
            ofThisLength *= 11 - length;  // length - 1 of the 10 digits are already used
            total += ofThisLength;
        }
        return total;
    }
};

int main() {
    Solution solution;
    assert(solution.countNumbersWithUniqueDigits(2) == 91);
    assert(solution.countNumbersWithUniqueDigits(0) == 1);
    assert(solution.countNumbersWithUniqueDigits(3) == 739);
    assert(solution.countNumbersWithUniqueDigits(8) == 2345851);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one multiplication per length. O(1) space.

**Edge cases:** `n = 0` gives 1. For length 2, the second factor is 9, not 8.

### P2. Count numbers in a range whose digit sum is divisible by k (Classic, Medium)

**Problem:** Given `0 <= L <= R <= 10^18` and `1 <= k <= 100`, count the integers in `[L, R]` whose digit sum is divisible by `k`.

**Example:** `L = 5, R = 23, k = 5` gives `4`: the numbers 5, 14, 19 and 23.

**Pattern:** Digit DP

**How to recognize it:** "Count in a range", a bound of 10^18, and a rule about the digit sum. Only `sum % k` of the prefix matters.

**Brute force:** Add the digits of every number in the range: O((R - L + 1) * 19), hopeless for 10^18 numbers.

**Key idea:** State = digit sum modulo `k`. A complete number is good when the state is 0. The answer is `f(R) - f(L - 1)`. Leading zeros add nothing to a sum, so no "started" flag is needed.

**Dry run:** `f(23)` with `k = 5`.

| First digit | Tight after? | Sum % 5 | Allowed second digits | Good second digits | Count |
|---|---|---|---|---|---|
| 0 | no | 0 | 0 to 9 | 0, 5 | 2 |
| 1 | no | 1 | 0 to 9 | 4, 9 | 2 |
| 2 | yes | 2 | 0 to 3 | 3 | 1 |

So `f(23) = 5` and `f(4) = 1` (only 0). The answer is 5 - 1 = 4.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    long long countFrom(int pos, int remainder, bool tight, const string& digits, int k,
                        vector<vector<long long>>& memo) {
        if (pos == (int)digits.size()) return remainder == 0 ? 1 : 0;
        if (!tight && memo[pos][remainder] != -1) return memo[pos][remainder];
        int limit = tight ? digits[pos] - '0' : 9;
        long long total = 0;
        for (int d = 0; d <= limit; d++) {
            total += countFrom(pos + 1, (remainder + d) % k, tight && d == limit,
                               digits, k, memo);
        }
        if (!tight) memo[pos][remainder] = total;
        return total;
    }

    long long countUpTo(long long n, int k) {
        if (n < 0) return 0;  // happens when the lower bound is 0
        string digits = to_string(n);
        vector<vector<long long>> memo(digits.size(), vector<long long>(k, -1));
        return countFrom(0, 0, true, digits, k, memo);
    }

public:
    long long countInRange(long long left, long long right, int k) {
        return countUpTo(right, k) - countUpTo(left - 1, k);
    }
};

int main() {
    Solution solution;
    assert(solution.countInRange(5, 23, 5) == 4);
    assert(solution.countInRange(0, 0, 3) == 1);  // 0 has digit sum 0
    assert(solution.countInRange(10, 1000000000000000000LL, 1) == 999999999999999991LL);

    for (int k : {3, 7, 40}) {  // compare with the plain loop
        long long expected = 0;
        for (int x = 37; x <= 1500; x++) {
            int sum = 0;
            for (int rest = x; rest > 0; rest /= 10) sum += rest % 10;
            expected += sum % k == 0;
            assert(solution.countInRange(37, x, k) == expected);
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** with `m <= 19` digits, O(m * k * 10) time: `m * k` states with 10 digits each. O(m * k) space for the memo, plus O(m) recursion.

**Edge cases:** `L = 0`; `k = 1` (every number counts).

**Follow-up:** "The number itself must also be divisible by m." Add `value % m` to the state: `next = (value * 10 + d) % m`. The state count becomes `k * m`.

### P3. Numbers At Most N Given Digit Set ([LeetCode 902](https://leetcode.com/problems/numbers-at-most-n-given-digit-set/), Hard)

**Problem:** You have a sorted list of distinct digits from `'1'` to `'9'`. Each may be used any number of times. Count the positive integers you can write that are at most `n` (`n <= 10^9`).

**Example:** `digits = ["1","3","5"], n = 352` gives `28`.

**Pattern:** Digit DP

**How to recognize it:** "Count the numbers at most n" that are built from allowed digits. The rule has no memory, so every free ending has a formula.

**Brute force:** Check the digits of every number up to `n`. For n = 10^9 that can be billions of digit checks.

**Key idea:** Let `D` be the number of allowed digits and `m` the length of `n`.

- Shorter numbers are all below `n`. There are `D^length` of each length from 1 to `m - 1`.
- For length `m`, walk along `n`. Every allowed digit **below** the digit of `n` frees the rest: `D^(positions left)`.
- To stay tight, the digit of `n` itself must be allowed. If it is not, stop.
- If you reach the end, `n` itself counts.

**Dry run:** shorter lengths give 3 + 9 = 12. Then walk `352`.

| Position | Digit of n | Allowed digits below it | Adds | Digit of n allowed? | Total |
|---|---|---|---|---|---|
| 0 | 3 | 1 | 1 * 9 | yes | 21 |
| 1 | 5 | 1, 3 | 2 * 3 | yes | 27 |
| 2 | 2 | 1 | 1 * 1 | no, stop | 28 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int atMostNGivenDigitSet(vector<string>& digits, int n) {
        string bound = to_string(n);
        int length = bound.size(), choices = digits.size();
        vector<int> power(length, 1);  // power[i] = choices^i
        for (int i = 1; i < length; i++) power[i] = power[i - 1] * choices;

        int total = 0;
        for (int shorter = 1; shorter < length; shorter++) total += power[shorter];

        for (int pos = 0; pos < length; pos++) {
            bool canStayTight = false;
            for (const string& digit : digits) {
                if (digit[0] < bound[pos]) total += power[length - pos - 1];
                if (digit[0] == bound[pos]) canStayTight = true;
            }
            if (!canStayTight) return total;  // no number can keep this prefix of n
        }
        return total + 1;  // n itself uses only allowed digits
    }
};

int main() {
    Solution solution;
    vector<string> three = {"1", "3", "5"};
    assert(solution.atMostNGivenDigitSet(three, 352) == 28);
    vector<string> other = {"1", "4", "9"};
    assert(solution.atMostNGivenDigitSet(other, 1000000000) == 29523);  // 3 + 9 + ... + 3^9
    assert(solution.atMostNGivenDigitSet(other, 3) == 1);  // only the number 1
    vector<string> two = {"3", "5"};
    assert(solution.atMostNGivenDigitSet(two, 35) == 4);  // n itself counts
    cout << "All tests passed\n";
}
```

**Complexity:** with `m` digits in `n`, O(m * D) time: each position looks at each allowed digit once. O(m) space.

**Edge cases:** `n` itself is buildable (the `+ 1`); `n = 10^9`, where no 10-digit number fits.

**Follow-up:** "What if 0 is in the set?" No positive number starts with 0. So the first position has one choice fewer, both for the shorter lengths and on the tight walk.

### P4. Non-negative Integers without Consecutive Ones ([LeetCode 600](https://leetcode.com/problems/non-negative-integers-without-consecutive-ones/), Hard)

**Problem:** Given `n` (from 1 to 10^9), count the integers in `[0, n]` whose binary form never has two 1s next to each other.

**Example:** `n = 22` gives `13`: the good numbers are 0, 1, 2, 4, 5, 8, 9, 10, 16, 17, 18, 20 and 21.

**Pattern:** Digit DP

**How to recognize it:** "Integers in `[0, n]`" and a rule about the **binary** digits. The only memory needed is the previous bit.

**Brute force:** Test each `x` with `(x & (x >> 1)) == 0`. That is O(n) time, up to 10^9 tests.

**Key idea:** Let `freeCount[m]` be the number of good bit strings of length `m`. Such a string is `0` plus a good string of length `m - 1`, or `10` plus one of length `m - 2`. So `freeCount[m] = freeCount[m-1] + freeCount[m-2]`: 1, 2, 3, 5, 8, ... Now walk the bits of `n` from the top. At each 1 bit, you may put 0 there instead, and the `i` lower bits are free. Then keep the 1. If the bit before it was also 1, the prefix of `n` is already bad, so stop.

**Dry run:** `n = 22`, in binary `10110`. Here `i` is the bit position, counted from 0 at the right.

| i | Bit of n | Previous bit | Adds `freeCount[i]` | Total | Stop? |
|---|---|---|---|---|---|
| 4 | 1 | 0 | 8 | 8 | no |
| 3 | 0 | 1 | nothing | 8 | no |
| 2 | 1 | 0 | 3 | 11 | no |
| 1 | 1 | 1 | 2 | 13 | yes, `n` starts with `1011` |

The answer is 13.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int findIntegers(int n) {
        vector<int> freeCount(31, 0);  // good bit strings of each length
        freeCount[0] = 1;
        freeCount[1] = 2;
        for (int m = 2; m <= 30; m++) freeCount[m] = freeCount[m - 1] + freeCount[m - 2];

        int count = 0, previous = 0;
        for (int i = 30; i >= 0; i--) {  // n <= 10^9 fits in 30 bits, higher bits are 0
            int bit = (n >> i) & 1;
            if (bit == 1) {
                count += freeCount[i];  // numbers that put 0 here and are then free
                if (previous == 1) return count;  // nothing can follow this prefix of n
            }
            previous = bit;
        }
        return count + 1;  // n itself is good
    }
};

int main() {
    Solution solution;
    assert(solution.findIntegers(5) == 5);
    assert(solution.findIntegers(22) == 13);
    assert(solution.findIntegers(3) == 3);  // n itself is bad
    int expected = 1;                       // the number 0
    for (int n = 1; n <= 4000; n++) {
        expected += (n & (n >> 1)) == 0;
        assert(solution.findIntegers(n) == expected);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(b) time and space, where `b` is the number of bits (31 here), which is O(log n).

### P5. Number of Digit One ([LeetCode 233](https://leetcode.com/problems/number-of-digit-one/), Hard)

**Problem:** Given `n` (from 0 to 10^9), count how many times the digit 1 is written in all the integers from 0 to `n`.

**Example:** `n = 13` gives `6`: one each in 1, 10, 12 and 13, and two in 11.

**Pattern:** Digit DP

**How to recognize it:** The range is `[0, n]` and you add up a digit property over all numbers. The number 11 counts twice, so this is a **sum**, not a count of good numbers.

**Brute force:** Count the ones in every number. O(n * log n) time, too slow for 10^9.

**Key idea:** The state is the number of ones so far. A complete number returns that count instead of `1`, so the calls add up the ones.

**Dry run:** `n = 13`.

| First digit | Tight after? | Second digits | Ones in those numbers | Sum |
|---|---|---|---|---|
| 0 | no | 0 to 9 | only `01` has one | 1 |
| 1 | yes | 0 to 3 | `10`: 1, `11`: 2, `12`: 1, `13`: 1 | 5 |

The total is 6.

**A second way: count by place.** Take the place with value `p` (1, 10, 100, ...). Let `higher` and `lower` be the parts of `n` to its left and right. Each full block of `10 * p` numbers shows a 1 there `p` times, which gives `higher * p`. The last, partial block adds `p` if the current digit is above 1, `lower + 1` if it is 1, and nothing if it is 0. For `n = 13`: place 1 gives 1 * 1 + 1 = 2, and place 10 gives 0 + (3 + 1) = 4.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    // Total ones in all complete numbers that continue this prefix.
    int totalOnes(int pos, int ones, bool tight, const string& digits,
                  vector<vector<int>>& memo) {
        if (pos == (int)digits.size()) return ones;  // the ones of this single number
        if (!tight && memo[pos][ones] != -1) return memo[pos][ones];
        int limit = tight ? digits[pos] - '0' : 9;
        int total = 0;
        for (int d = 0; d <= limit; d++) {
            total += totalOnes(pos + 1, ones + (d == 1), tight && d == limit, digits, memo);
        }
        if (!tight) memo[pos][ones] = total;
        return total;
    }

public:
    int countDigitOne(int n) {
        string digits = to_string(n);
        int length = digits.size();
        vector<vector<int>> memo(length, vector<int>(length + 1, -1));
        return totalOnes(0, 0, true, digits, memo);
    }
};

long long countByPlace(long long n) {
    long long total = 0;
    for (long long p = 1; p <= n; p *= 10) {  // long long: p * 10 can pass the int range
        long long higher = n / (p * 10), current = n / p % 10, lower = n % p;
        total += higher * p;
        if (current > 1) total += p;
        else if (current == 1) total += lower + 1;
    }
    return total;
}

int main() {
    Solution solution;
    assert(solution.countDigitOne(13) == 6);
    assert(solution.countDigitOne(0) == 0);
    assert(solution.countDigitOne(100) == 21);  // 20 below 100, and one in 100
    assert(solution.countDigitOne(1000000000) == 900000001);
    assert(countByPlace(1000000000) == 900000001);
    int expected = 0;
    for (int n = 0; n <= 3000; n++) {
        for (char c : to_string(n)) expected += c == '1';
        assert(solution.countDigitOne(n) == expected && countByPlace(n) == expected);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** the DP takes O(m^2 * 10) time and O(m^2) space for `m` digits: `m` positions times at most `m + 1` counts. Counting by place takes O(m) time and O(1) space.

**Follow-up:** "Count another digit." For 2 to 9, compare with that digit instead of 1, in both methods. Digit 0 needs extra care, because leading zeros must not be counted: in the DP, add a 0 only after the number has started. The number 0 itself is written with one zero.

### P6. Count Special Integers ([LeetCode 2376](https://leetcode.com/problems/count-special-integers/), Hard)

**Problem:** A positive integer is special if all its digits are different. Count the special integers in `[1, n]`, where `n <= 2 * 10^9`.

**Example:** `n = 20` gives `19`. Only 11 is not special.

**Pattern:** Digit DP

**How to recognize it:** A huge range, and "all digits distinct". The prefix matters only through the **set** of digits it used.

**Brute force:** Check every number up to `n`. O(n * log n) time, which is billions of digit checks.

**Key idea:** The state is a 10-bit mask: bit `d` is 1 when digit `d` is used. Padding zeros must not set bit 0, or 70, built as `070`, would be rejected. A started number always has a nonzero mask, so `mask == 0` means "not started".

**Dry run:** `n = 20`.

| First digit | Mask after | Tight after? | Good second digits | Count |
|---|---|---|---|---|
| 0 (padding) | empty | no | 1 to 9 (`00` is the number 0, not counted) | 9 |
| 1 | {1} | no | all except 1 | 9 |
| 2 | {2} | yes | only 0, the limit | 1 |

The total is 19.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    int countFrom(int pos, int used, bool tight, const string& digits,
                  vector<vector<int>>& memo) {
        if (pos == (int)digits.size()) return used != 0;  // used == 0 is the number 0
        if (!tight && memo[pos][used] != -1) return memo[pos][used];
        int limit = tight ? digits[pos] - '0' : 9;
        int total = 0;
        for (int d = 0; d <= limit; d++) {
            if (used >> d & 1) continue;  // this digit is already in the number
            bool stillNotStarted = used == 0 && d == 0;
            int nextUsed = stillNotStarted ? 0 : used | (1 << d);
            total += countFrom(pos + 1, nextUsed, tight && d == limit, digits, memo);
        }
        if (!tight) memo[pos][used] = total;
        return total;
    }

public:
    int countSpecialNumbers(int n) {
        string digits = to_string(n);
        vector<vector<int>> memo(digits.size(), vector<int>(1 << 10, -1));
        return countFrom(0, 0, true, digits, memo);
    }
};

int main() {
    Solution solution;
    assert(solution.countSpecialNumbers(20) == 19);
    assert(solution.countSpecialNumbers(135) == 110);
    assert(solution.countSpecialNumbers(100) == 90);  // 9 + 81, and 100 repeats 0
    // 5611770 with up to 9 digits, plus 9! = 362880 that start with 1 and have 10.
    assert(solution.countSpecialNumbers(2000000000) == 5974650);
    int expected = 0;
    for (int n = 1; n <= 1500; n++) {
        string s = to_string(n);
        expected += set<char>(s.begin(), s.end()).size() == s.size();
        assert(solution.countSpecialNumbers(n) == expected);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** with `m` digits, O(m * 1024 * 10) time and O(m * 1024) space.

**Edge cases:** the number 0; a 0 after the start, as in 102.

### P7. Numbers With Repeated Digits ([LeetCode 1012](https://leetcode.com/problems/numbers-with-repeated-digits/), Hard)

**Problem:** Count the integers in `[1, n]` that use at least one digit twice or more (`n <= 10^9`).

**Example:** `n = 135` gives `25`, such as 11, 100 and 121.

**Pattern:** Digit DP

**How to recognize it:** "At least one repeated digit" is the opposite of "all digits distinct". The opposite is much easier to count.

**Brute force:** Check every number up to `n`. O(n * log n) time.

**Key idea:** The answer is `n - special`, where `special` is the answer of P6. Here is the other style, a walk with no memo. After `pos + 1` different digits, `9 - pos` digits are unused. So the number of ways to fill the rest is a product: `9 - pos`, times one less, and so on.

**Dry run:** `n = 135`. Shorter lengths give 9 + 81 = 90 special numbers. Then walk the three positions.

- Position 0, digit 1: no digit can go below it, because 0 cannot lead.
- Position 1, digit 3: the unused digits below are 0 and 2, with 8 ways each. Total 106.
- Position 2, digit 5: the unused digits below are 0, 2 and 4, with 1 way each. Total 109.

`n` itself is special, so there are 110. The answer is 135 - 110 = 25.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    // Ways to fill `slots` positions with different digits out of `available` digits.
    int arrangements(int available, int slots) {
        int ways = 1;
        for (int i = 0; i < slots; i++) ways *= available - i;
        return ways;
    }

public:
    int numDupDigitsAtMostN(int n) {
        string digits = to_string(n);
        int length = digits.size();
        int special = 0;
        for (int shorter = 1; shorter < length; shorter++) {
            special += 9 * arrangements(9, shorter - 1);  // the first digit is not 0
        }
        vector<bool> used(10, false);
        bool boundIsSpecial = true;
        for (int pos = 0; pos < length; pos++) {
            int limit = digits[pos] - '0';
            for (int d = (pos == 0 ? 1 : 0); d < limit; d++) {
                if (!used[d]) special += arrangements(9 - pos, length - pos - 1);
            }
            if (used[limit]) {  // every longer tight prefix would repeat this digit
                boundIsSpecial = false;
                break;
            }
            used[limit] = true;
        }
        if (boundIsSpecial) special++;
        return n - special;
    }
};

int main() {
    Solution solution;
    assert(solution.numDupDigitsAtMostN(100) == 10);
    assert(solution.numDupDigitsAtMostN(135) == 25);
    assert(solution.numDupDigitsAtMostN(1000) == 262);
    assert(solution.numDupDigitsAtMostN(1000000000) == 994388230);  // 10^9 - 5611770
    int expected = 0;
    for (int n = 1; n <= 3000; n++) {
        string s = to_string(n);
        expected += set<char>(s.begin(), s.end()).size() < s.size();
        assert(solution.numDupDigitsAtMostN(n) == expected);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** with `m` digits, O(m * 10 * m) time: at most 10 digits per position, each with a product of fewer than `m` terms. O(m) space for the string.

**Edge cases:** `n < 11` gives 0.

### P8. Count of Integers ([LeetCode 2719](https://leetcode.com/problems/count-of-integers/), Hard)

**Problem:** Count the integers `x` with `num1 <= x <= num2` whose digit sum is between `min_sum` and `max_sum`. The bounds are numeric strings, `1 <= num1 <= num2 <= 10^22`, and `1 <= min_sum <= max_sum <= 400`. Return the count modulo 10^9 + 7.

**Example:** `num1 = "1", num2 = "12", min_sum = 1, max_sum = 8` gives `11`: all of 1 to 12 except 9 (sum 9) is good.

**Pattern:** Digit DP

**How to recognize it:** Two bounds given as **strings** (too big for 64-bit integers), a digit sum rule, and a modulus.

**Brute force:** Loop over the range. It can hold about 10^22 numbers.

**Key idea:** State = digit sum so far. The sum never falls, so stop as soon as it would pass `max_sum`. At the end, check `sum >= min_sum`. Compute `f(num2) - f(num1)`, then add 1 if `num1` is good. A number with at most 23 digits has a digit sum of at most 207, so cap the table there.

**Dry run:** the example, with good sums 1 to 8.

| Call | Free branch | Tight branch | Result |
|---|---|---|---|
| `f("12")` | `00` to `09`: sums 1 to 8 are good, 8 numbers | `10`, `11`, `12`: 3 numbers | 11 |
| `f("1")` | `0`: sum 0, not good | `1`: good | 1 |

`num1 = "1"` is good, so the answer is 11 - 1 + 1 = 11.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    static const int MOD = 1000000007;

    int countFrom(int pos, int sum, bool tight, const string& digits, int minSum, int maxSum,
                  vector<vector<int>>& memo) {
        if (pos == (int)digits.size()) return sum >= minSum;
        if (!tight && memo[pos][sum] != -1) return memo[pos][sum];
        int limit = tight ? digits[pos] - '0' : 9;
        long long total = 0;
        for (int d = 0; d <= limit && sum + d <= maxSum; d++) {
            total += countFrom(pos + 1, sum + d, tight && d == limit, digits,
                               minSum, maxSum, memo);
        }
        int result = total % MOD;
        if (!tight) memo[pos][sum] = result;
        return result;
    }

    int countUpTo(const string& digits, int minSum, int maxSum) {
        int largest = min(maxSum, 9 * (int)digits.size());  // the largest sum we can reach
        vector<vector<int>> memo(digits.size(), vector<int>(largest + 1, -1));
        return countFrom(0, 0, true, digits, minSum, maxSum, memo);
    }

public:
    int count(string num1, string num2, int min_sum, int max_sum) {
        int lowSum = 0;
        for (char c : num1) lowSum += c - '0';
        int lowIsGood = lowSum >= min_sum && lowSum <= max_sum;
        long long answer = (long long)countUpTo(num2, min_sum, max_sum)
                           - countUpTo(num1, min_sum, max_sum) + lowIsGood;
        return (answer + MOD) % MOD;  // the difference of two remainders can be negative
    }
};

int main() {
    Solution solution;
    assert(solution.count("1", "12", 1, 8) == 11);
    assert(solution.count("9", "9", 1, 8) == 0);  // one number, and it is bad
    assert(solution.count("1", "100", 300, 400) == 0);
    // All 10^22 positive numbers qualify. 10^9 = -7 (mod p), so 10^22 = 49 * 10^4.
    assert(solution.count("1", "1" + string(22, '0'), 1, 400) == 490000);
    mt19937 rng(7);
    for (int test = 0; test < 100; test++) {
        int low = rng() % 2000 + 1, high = low + rng() % 1000;
        int minSum = rng() % 20 + 1, maxSum = minSum + rng() % 8;
        int expected = 0;
        for (int x = low; x <= high; x++) {
            int sum = 0;
            for (char c : to_string(x)) sum += c - '0';
            expected += sum >= minSum && sum <= maxSum;
        }
        assert(solution.count(to_string(low), to_string(high), minSum, maxSum) == expected);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** with `m` digits and `S = min(max_sum, 9m)`, O(m * S * 10) time and O(m * S) space, plus O(m) recursion depth.

**Edge cases:** `num1 = num2`; `min_sum` larger than any possible sum.

## Common pitfalls

1. **Sharing the memo between tight and free calls.** Without a `!tight` test, a tight call reads a free count, which includes numbers above the bound. Test `!tight` before reading and storing, or make `tight` part of the key.
2. **Wrong new flag.** `nextTight = (d == digits[pos] - '0')` lets a free prefix become tight again. Write `tight && d == limit`.
3. **Treating padding as digits.** With a mask or a previous digit, `007` looks like it repeats 0. Do not record zeros before the number starts.
4. **Using plain `f(R) - f(L)`.** That drops `L` itself. Use `f(L - 1)`, and handle `L = 0`.
5. **Reusing the memo for a bound of another length.** `memo[pos]` counts from the left, so it now means something else. Make a new memo for each bound.
6. **`int` for big counts.** A range up to 10^18 needs `long long`. With a modulus, add as `long long` before `% MOD`.

## Practice list

- [ ] [Rotated Digits](https://leetcode.com/problems/rotated-digits/) (LeetCode 788, Medium): reject some digits, and remember whether a digit that changes has appeared.
- [ ] [Maximum Number That Sum of the Prices Is Less Than or Equal to K](https://leetcode.com/problems/maximum-number-that-sum-of-the-prices-is-less-than-or-equal-to-k/) (LeetCode 3007, Medium): count the 1 bits at positions x, 2x, ... by place, then binary search.
- [ ] [Count Stepping Numbers in Range](https://leetcode.com/problems/count-stepping-numbers-in-range/) (LeetCode 2801, Hard): previous digit as the state, string bounds, modulus.
- [ ] [Number of Beautiful Integers in the Range](https://leetcode.com/problems/number-of-beautiful-integers-in-the-range/) (LeetCode 2827, Hard): state is evens minus odds and value modulo k. Padding zeros do not count as even digits.
- [ ] [Count the Number of Powerful Integers](https://leetcode.com/problems/count-the-number-of-powerful-integers/) (LeetCode 2999, Hard): only the digits in front of the fixed suffix are free.
- [ ] [Find All Good Strings](https://leetcode.com/problems/find-all-good-strings/) (LeetCode 1397, Hard): two tight flags, and the [KMP](../10-string-algorithms/02-kmp.md) match length as the state.

## Interview questions

<details>
<summary><strong>Q1. What does the tight flag mean, and why do you not memoize tight calls?</strong></summary>

Tight means the prefix equals the prefix of the bound, so the bound limits the next digit. It must not read a free result. There is only one tight prefix at each position, so storing its result would never save any work.

</details>

<details>
<summary><strong>Q2. How do you choose the state?</strong></summary>

I ask what I must know about the prefix to decide which endings are valid and what they are worth. Two prefixes may share a state if their endings behave the same. Then I check that states times positions is small.

</details>

<details>
<summary><strong>Q3. When do leading zeros matter?</strong></summary>

They matter when the rule would see a difference between 7 and 007, such as distinct digits, equal neighbors or counting zeros. Then I keep a "started" flag or fold it into the state. For a digit sum, the extra zeros change nothing.

</details>

<details>
<summary><strong>Q4. How would you find the k-th smallest number with a digit property?</strong></summary>

Let `f(x)` be the count of good numbers in `[0, x]`. It never decreases as x grows. So, given an upper limit, I binary search for the smallest x with `f(x) >= k`. A likely follow-up is to build the answer digit by digit instead, skipping whole blocks of endings.

</details>
