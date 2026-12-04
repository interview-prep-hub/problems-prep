# Bit Manipulation

> **Level:** Intermediate · **Priority:** T1 · **Time:** 330 min · **Read first:** [Arrays from zero](../02-arrays-strings-hashing/01-arrays-from-zero.md), [Prefix sums](06-prefix-sums.md) · **Next:** [Contribution technique](18-contribution-technique.md)

Bit manipulation means working directly with the 0s and 1s inside a number. It turns some problems that seem to need a hash map into a few lines with O(1) memory, and it lets one `int` hold a whole small set.

## Quick revision

- A **bit** is a 0 or a 1. Bit `i`, counted from the right starting at 0, is worth `2^i`. An `int` has 32 bits and a `long long` has 64.
- `&` is 1 when both bits are 1. `|` is 1 when at least one is 1. `^` (XOR) is 1 when they differ. `~` flips every bit.
- `x << k` multiplies by `2^k` (if the result fits). `x >> k` divides by `2^k` and rounds down (for `x >= 0`).
- Check bit `i`: `(x >> i) & 1`. Set: `x | (1 << i)`. Clear: `x & ~(1 << i)`. Toggle: `x ^ (1 << i)`.
- `x & (x - 1)` removes the lowest 1 bit. `x & -x` keeps only the lowest 1 bit.
- `x` is a power of two exactly when `x > 0` and `(x & (x - 1)) == 0`.
- `a ^ a = 0` and `a ^ 0 = a`, in any order. So XOR cancels everything that appears an even number of times.
- XOR of `1..n` depends on `n % 4`: for remainders 0, 1, 2, 3 it is `n`, `1`, `n + 1`, `0`. XOR of `L..R` is `f(R) ^ f(L - 1)`.
- **Two's complement:** `-x` equals `~x + 1`, and `-1` is all 1 bits.
- A **bitmask** is a number used as a set: bit `i` is 1 when item `i` is in the set. All subsets of `n` items are `0` to `(1 << n) - 1`.
- All submasks of `mask`: start at `sub = mask`, then `sub = (sub - 1) & mask`, until you have handled 0.
- When bits do not affect each other, **solve each bit position alone**. With `c` ones among `n` numbers, `c * (n - c)` pairs differ in that bit.
- Subarrays that end at one index have only about `log V` distinct ORs, ANDs or GCDs (`V` is the largest value).
- To build the best answer, **decide its bits from high to low**.
- Put parentheses around bit operations. Write `1LL << i` for large `i`, and use `unsigned` when bit 31 matters.

## How to recognize it

Bit manipulation is a toolbox more than one pattern. Ask these questions. One yes is a good reason to think in bits.

1. Does the statement talk about bits, binary form, XOR, AND, OR or powers of two?
2. Does every value appear a fixed number of times except one or two, and must you use O(1) extra memory?
3. Can you answer the question for one bit position without looking at the other positions?
4. Is there a tiny set, such as 26 letters or at most about 20 items, that one number could hold?
5. Are you asked about the OR, AND or GCD of many subarrays (parts of an array with no gaps)?

| Words in the problem | What they tell you |
|---|---|
| "every element appears twice except one" | XOR everything: pairs cancel |
| "two elements appear only once" | XOR everything, then split the numbers by one bit |
| "appears three times except one" | Count each bit position and take the count modulo 3 |
| "one extra letter", "one missing number" | XOR the two collections together |
| "number of set bits", "Hamming weight" | `x & (x - 1)` or `__builtin_popcount` |
| "power of two" | A single 1 bit |
| "sum over all pairs" of XOR or Hamming distance | Count the ones in each bit position |
| "XOR of the elements from l to r", many queries | Prefix XOR |
| "no common letters", "all characters unique" | One 26-bit mask per word or window |
| "n <= 20", "try every subset" | Loop over bitmasks |
| "without using `+`" or "without `*` and `/`" | Rebuild the operation with bit operators and shifts |
| "bitwise OR / AND / GCD of subarrays" | Keep the few distinct values that end at each index |
| "even number of times", "can form a palindrome" | A parity mask (bit = odd or even count) with prefix XOR |
| "maximize" or "minimize" a number under a bit rule | Decide bits from high to low |
| "AND of all numbers in a range" | The common binary prefix of the two ends |
| "differ in exactly one bit" | Gray code, or a graph where you flip one bit per step |
| "flip bit `i` only if the lower bits match a rule", fewest operations | Draw the moves as a graph. It may be one path in Gray code order (P20) |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Two numbers with a given **sum** | [Hashing patterns](../02-arrays-strings-hashing/04-hashing-patterns.md) | Addition carries from one bit to the next. XOR does not undo it. |
| "find a duplicate", with unknown repeat counts | A hash set, [cyclic sort](10-cyclic-sort.md) or [fast and slow pointers](03-fast-and-slow-pointers.md) | XOR only tells you something when you know how often values repeat. |
| Count subarrays whose XOR equals k | [Prefix sums](06-prefix-sums.md) with a hash map | You use prefix XOR, but the real tool is the map of earlier prefixes. |
| Largest XOR of **two** numbers from a big array | [Trie](../07-trees/13-trie.md) over the bits | You must choose a partner. XOR of everything does not choose. |
| Largest XOR of **any subset** | [XOR basis](../11-math-geometry-games/09-gaussian-elimination-and-xor-basis.md) | There are `2^n` subsets. You need linear algebra on bits. |
| Small `n`, but you need the best order or assignment | [Bitmask DP](../09-dynamic-programming/12-bitmask-dp.md) | The mask is only the DP state. The method is DP. |
| Range OR or AND queries on a fixed array | [Sparse table](../12-advanced-data-structures/04-sparse-table-and-rmq.md) | OR and AND cannot be undone, so prefix values do not subtract. |
| Range sums with updates | [Fenwick tree](../12-advanced-data-structures/03-fenwick-tree.md) | It uses `x & -x` inside, but the problem is a data structure problem. |

## 1. The idea in plain English: binary from zero

You write numbers in base 10. Each place is worth 10 times the place to its right. Binary is base 2, so each place is worth **2 times** the place to its right.

Think of a row of light switches. Each switch has a fixed value: 1, 2, 4, 8 and so on. The number is the sum of the switches that are on.

```text
bit position:   3   2   1   0
value:          8   4   2   1
13 in binary:   1   1   0   1      8 + 4 + 0 + 1 = 13
```

To convert by hand, divide by 2 again and again and keep the remainders. For 13 the remainders are 1, 0, 1, 1. Read them from last to first: `1101`.

Terms used in this chapter:

- A **set bit** is a bit equal to 1.
- The **lowest** bit is bit 0, on the right. It is 1 exactly when the number is odd.
- The **highest** bit is on the left. In an `int`, bit 31 tells you the sign (section 5).

In C++, `0b1101` is a binary literal equal to 13, and `bitset<8>(13).to_string()` gives `"00001101"`.

## 2. The operators

The first four operators work **bit by bit**. Each result bit depends only on the two input bits in the same position.

| a | b | `a & b` (AND) | `a \| b` (OR) | `a ^ b` (XOR) | `~a` (NOT) |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 1 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 |

```text
  1100  (12)        1100  (12)        1100  (12)
& 1010  (10)      | 1010  (10)      ^ 1010  (10)
  ----              ----              ----
  1000  (8)         1110  (14)        0110  (6)
```

**Shifts** slide all the bits sideways.

```text
 5      = 00000101
 5 << 1 = 00001010 = 10     zeros enter on the right
13      = 00001101
13 >> 2 = 00000011 = 3      the two lowest bits fall off
```

Three C++ rules save you from silent bugs:

- A shift count must be at least 0 and smaller than the width of the type. `1 << 32` on an `int` is **undefined behaviour**, which means the program may do anything.
- `1` is an `int`. For bit 31 and above, write `1LL << i` (or `1u << 31` for an unsigned 32-bit value).
- Right shift of a negative number depends on the compiler before C++20. Mainstream compilers copy the sign bit, so `-5 >> 1` is `-3`, while `-5 / 2` is `-2`.

## 3. One bit at a time

A **mask** is a number you build to pick out certain bits. `1 << i` is a mask with only bit `i` set.

| Goal | Code | On `x = 1010` (10) | Why it works |
|---|---|---|---|
| Check bit 1 | `(x >> i) & 1` | `1` | The shift brings bit `i` to position 0 |
| Set bit 0 | `x \| (1 << i)` | `1011` (11) | OR with 1 forces a 1 |
| Clear bit 3 | `x & ~(1 << i)` | `0010` (2) | The mask is 0 only at `i`, and AND with 0 forces a 0 |
| Toggle bit 2 | `x ^ (1 << i)` | `1110` (14) | XOR with 1 flips |
| Keep the lowest 3 bits | `x & ((1 << k) - 1)` | `010` (2) | `(1 << 3) - 1` is `111` |

The version below uses `unsigned long long`, so every bit from 0 to 63 is safe.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

using u64 = unsigned long long;

bool checkBit(u64 x, int i) { return (x >> i) & 1ULL; }
u64 setBit(u64 x, int i) { return x | (1ULL << i); }
u64 clearBit(u64 x, int i) { return x & ~(1ULL << i); }
u64 toggleBit(u64 x, int i) { return x ^ (1ULL << i); }
u64 lowBits(u64 x, int k) { return k >= 64 ? x : x & ((1ULL << k) - 1); }  // a shift by 64 is undefined

int main() {
    assert(checkBit(10, 1) && !checkBit(10, 0));
    assert(setBit(10, 0) == 11);
    assert(setBit(10, 1) == 10);     // already set: nothing changes
    assert(clearBit(10, 3) == 2);
    assert(clearBit(10, 0) == 10);   // already clear
    assert(toggleBit(10, 2) == 14);
    assert(toggleBit(14, 2) == 10);  // toggling twice restores
    assert(lowBits(10, 3) == 2);
    assert(lowBits(10, 64) == 10);
    assert(setBit(0, 40) == 1099511627776ULL);  // 2^40 does not fit in 32 bits
    cout << "All tests passed\n";
}
```

## 4. Two tricks on the lowest set bit

**Trick 1: `x & (x - 1)` removes the lowest set bit.**

```text
x           = 101100   (44)
x - 1       = 101011   (43)
x & (x - 1) = 101000   (40)
                 ^ the lowest set bit of 44 is gone
```

Why? Subtracting 1 turns the lowest 1 into 0 and every 0 below it into 1. The bits above do not change. The AND keeps the top part and wipes the rest.

**Trick 2: `x & -x` keeps only the lowest set bit.**

```text
x      = 00101100   (44)
-x     = 11010100   (-44, shown with 8 bits)
x & -x = 00000100   (4)
```

Why? `-x` is `~x + 1` (next section). Flipping turns the zeros below the lowest 1 into ones. Adding 1 carries through them and stops exactly at the position of that lowest 1. Above that position, `-x` is the opposite of `x`, so the AND gives 0 there.

| You want to | Use |
|---|---|
| Count the set bits | Repeat `x &= x - 1` until `x` is 0 |
| Test for a power of two | `x > 0 && (x & (x - 1)) == 0` |
| Visit only the set bits | Take `x & -x`, then do `x &= x - 1` |
| Split numbers by one bit where they differ | `bit = d & -d`, where `d = a ^ b` |

If a signed value can be `INT_MIN`, copy it into `unsigned` before these tricks (see pitfall 3).

## 5. Two's complement: how negative numbers look

A car's distance counter with three digits shows 999 when you turn it back by one from 000. Binary numbers with a fixed width wrap around in the same way. So "all ones" is the natural pattern for -1.

This system is called **two's complement**. The highest bit has a **negative** value. With 8 bits it is worth -128, and the other bits keep their normal values.

| Bits | Value |
|---|---|
| `00000000` | 0 |
| `00000101` | 5 |
| `01111111` | 127, the largest |
| `10000000` | -128, the smallest |
| `11111011` | -128 + 123 = -5 |
| `11111111` | -1 |

To negate a number, flip every bit and add 1:

```text
 5          = 00000101
~5          = 11111010
~5 + 1      = 11111011   = -5
 5 + (-5)   = 1 00000000   the ninth bit does not fit, so the result is 0
```

What follows from this:

- `~x` equals `-x - 1`. So `~12` is `-13`.
- An `int` runs from `-2^31` to `2^31 - 1`. There is one more negative value than positive, so `-INT_MIN` does not fit. Computing it is undefined behaviour.
- `unsigned` addition and subtraction wrap around modulo `2^32`. That is defined behaviour. For bit work on any `int`, convert to `unsigned` first. The bits stay the same.

Every mainstream machine uses two's complement, and C++20 requires it.

## 6. XOR facts

XOR behaves like a light switch. Press it twice and the light is back where it started.

| Fact | Meaning |
|---|---|
| `a ^ a = 0` | A value cancels itself |
| `a ^ 0 = a` | Zero changes nothing |
| `a ^ b = b ^ a`, and `(a ^ b) ^ c = a ^ (b ^ c)` | Order and grouping do not matter |
| `(a ^ b) ^ b = a` | XOR undoes itself, so prefix XOR works |
| `a ^ b = 0` exactly when `a == b` | The result has a 1 wherever they differ |

So for a list of numbers, **bit `i` of the total XOR is 1 exactly when an odd number of the values have bit `i` set**. XOR is also binary addition that throws away every carry.

### Swap without a temporary

Start with `a = 5` and `b = 9`.

| Step | `a` | `b` |
|---|---|---|
| start | 5 | 9 |
| `a ^= b` | 12 (`5 ^ 9`) | 9 |
| `b ^= a` | 12 | 5 (`9 ^ 12`) |
| `a ^= b` | 9 (`12 ^ 5`) | 5 |

It breaks when both names refer to the **same** variable: the first step turns it into 0, and the value is lost. Interviewers ask this as a puzzle. In real code, use `std::swap`.

### XOR of 1 to n, and of L to R

Write the running XOR `f(n) = 1 ^ 2 ^ ... ^ n` and a pattern appears.

| n | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| f(n) | 1 | 3 | 0 | 4 | 1 | 7 | 0 | 8 |
| n % 4 | 1 | 2 | 3 | 0 | 1 | 2 | 3 | 0 |

So `f(n)` is `n`, `1`, `n + 1` or `0` when `n % 4` is 0, 1, 2 or 3.

Why? An even number and the next number differ only in bit 0, so `2k ^ (2k + 1) = 1`. The pairs `(0, 1)` and `(2, 3)` give `1 ^ 1 = 0`. So every block of four numbers that starts at a multiple of 4 cancels. Only the numbers after the last full block remain.

For a range, remove the front part with a second XOR: `L ^ ... ^ R = f(R) ^ f(L - 1)`. For `3 ^ 4 ^ 5` that is `f(5) ^ f(2) = 1 ^ 3 = 2`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// XOR of 0..n for n >= 0. Adding 0 to the list changes nothing.
long long xorUpTo(long long n) {
    switch (n % 4) {
        case 0: return n;
        case 1: return 1;
        case 2: return n + 1;
        default: return 0;
    }
}

// XOR of every integer from low to high, with 0 <= low <= high.
long long xorRange(long long low, long long high) {
    return xorUpTo(high) ^ (low > 0 ? xorUpTo(low - 1) : 0);
}

int main() {
    assert(xorRange(3, 5) == 2);
    assert(xorRange(0, 0) == 0);
    assert(xorRange(7, 7) == 7);
    long long running = 0;
    for (int n = 0; n <= 1000; n++) {
        running ^= n;
        assert(xorUpTo(n) == running);
    }
    int a = 5, b = 9;
    a ^= b;
    b ^= a;
    a ^= b;
    assert(a == 9 && b == 5);
    cout << "All tests passed\n";
}
```

Both functions are O(1) time and space. To find the one number missing from `0..n`, XOR `xorUpTo(n)` with every array element.

## 7. Bitmasks as sets

Picture a form with checkboxes. Item `i` is ticked when bit `i` is 1. With items 0 to 4, the set `{0, 2, 3}` is `01101`, which is 13. One `int` holds a whole set, and most set operations become one short expression.

| Set operation | Code |
|---|---|
| Empty set | `0` |
| All of `n` items | `(1 << n) - 1`, for `n <= 30` in an `int` |
| Add item `i` / remove item `i` | `s \| (1 << i)` / `s & ~(1 << i)` |
| Is `i` in the set? | `(s >> i) & 1` |
| Union / intersection | `a \| b` / `a & b` |
| In `a` but not in `b` | `a & ~b` |
| In exactly one of the two | `a ^ b` |
| Complement among `n` items | `a ^ ((1 << n) - 1)` |
| Is `a` a subset of `b`? | `(a & b) == a` |
| Are they disjoint (no shared item)? | `(a & b) == 0` |
| Size of the set | `__builtin_popcount(s)` |

### All subsets of n items

Counting from `0` to `(1 << n) - 1` visits every subset exactly once, because every pattern of `n` bits is one subset. For `n = 3` the masks `000`, `001`, `010`, `011`, ... mean `{}`, `{0}`, `{1}`, `{0, 1}`, and so on. [Backtracking: subsets](../06-recursion-backtracking-greedy/02-backtracking-subsets.md) does the same job with recursion.

### All subsets of a given mask

A **submask** of `mask` uses only bits that are set in `mask`. For `mask = 1011`:

```text
sub:   1011 -> 1010 -> 1001 -> 1000 -> 0011 -> 0010 -> 0001 -> 0000
value:  11      10      9       8       3       2       1       0
```

The step is `sub = (sub - 1) & mask`. Subtracting 1 gives the next smaller number. The AND throws away bits that are not allowed. The result is the largest submask below `sub`, so none is skipped. You see all `2^k` submasks, where `k` is the number of set bits.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Sum of every subset of nums. nums.size() must be small, about 20 or less.
vector<long long> allSubsetSums(const vector<int>& nums) {
    int n = nums.size();
    vector<long long> sums(1 << n, 0);
    for (int mask = 0; mask < (1 << n); mask++) {
        for (int i = 0; i < n; i++) {
            if ((mask >> i) & 1) sums[mask] += nums[i];
        }
    }
    return sums;
}

// All submasks of mask, from the largest down to 0.
vector<int> submasks(int mask) {
    vector<int> result;
    for (int sub = mask;; sub = (sub - 1) & mask) {
        result.push_back(sub);
        if (sub == 0) break;  // test after using sub, so that 0 is included
    }
    return result;
}

int main() {
    assert((allSubsetSums({5, 2, 9}) == vector<long long>{0, 5, 2, 7, 9, 14, 11, 16}));
    assert((allSubsetSums({}) == vector<long long>{0}));
    assert((submasks(11) == vector<int>{11, 10, 9, 8, 3, 2, 1, 0}));
    assert((submasks(0) == vector<int>{0}));

    // Over all masks of n items, the submask loop runs 3^n times in total.
    long long total = 0;
    for (int mask = 0; mask < (1 << 5); mask++) total += submasks(mask).size();
    assert(total == 243);
    cout << "All tests passed\n";
}
```

Costs: all subsets with an inner loop over items is O(n * 2^n). Looping over every submask of every mask is O(3^n), because each item has three states: outside the mask, in the mask only, or in both. This loop is common in [bitmask DP](../09-dynamic-programming/12-bitmask-dp.md).

## 8. Counting bits per position

The bit operators never carry from one position to another. So you can often write the numbers under each other and solve **one column at a time**.

```text
            bit2 bit1 bit0
 3 =          0    1    1
 5 =          1    0    1
 6 =          1    1    0
 ones (c):    2    2    2       n = 3
```

Take one column with `c` ones among `n` numbers. Count the pairs of numbers:

| Question about a pair | Pairs that have a 1 in this bit |
|---|---|
| `x & y` | `c * (c - 1) / 2` (both are 1) |
| `x ^ y` | `c * (n - c)` (one is 1, one is 0) |
| `x \| y` | all pairs minus `(n - c) * (n - c - 1) / 2` (not both 0) |

Multiply each count by the bit's value `2^i` and add over all bits. In the example, each bit has 2 pairs that differ. So the sum of XOR over all pairs is `2*4 + 2*2 + 2*1 = 14`. Check: `3^5 = 6`, `3^6 = 5`, `5^6 = 3`, and `6 + 5 + 3 = 14`.

This idea, adding up what each part contributes, is the [contribution technique](18-contribution-technique.md).

### Counting set bits from 1 to n

How many 1 bits are written in all the numbers from 1 to `n`? Counting from 0 changes nothing. In column `i`, the bits repeat in blocks of length `2^(i+1)`: first `2^i` zeros, then `2^i` ones. Count the full blocks, then the ones in the last partial block. For `n = 5` the columns give `3 + 2 + 2 = 7`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Total number of set bits in all of 1..n, for 0 <= n <= 10^15.
long long totalSetBits(long long n) {
    long long count = n + 1, total = 0;  // the numbers 0..n
    for (long long half = 1; half <= n; half *= 2) {
        long long block = 2 * half;
        total += count / block * half;                // full blocks
        total += max(0LL, count % block - half);      // ones in the partial block
    }
    return total;
}

int main() {
    assert(totalSetBits(5) == 7);
    assert(totalSetBits(0) == 0);
    assert(totalSetBits(7) == 12);  // three columns with four ones each
    long long running = 0;
    for (int n = 1; n <= 2000; n++) {
        running += __builtin_popcount(n);
        assert(totalSetBits(n) == running);
    }
    cout << "All tests passed\n";
}
```

It takes O(log n) time and O(1) space.

## 9. Builtin functions

GCC and Clang give you these. The names ending in `ll` take 64-bit values.

| Function | Returns | For 40 (`101000`) |
|---|---|---|
| `__builtin_popcount(x)`, `__builtin_popcountll(x)` | Number of set bits | 2 |
| `__builtin_ctz(x)`, `__builtin_ctzll(x)` | Count of trailing zeros, which is the index of the lowest set bit | 3 |
| `__builtin_clz(x)`, `__builtin_clzll(x)` | Count of leading zeros | 26 (in 32 bits) |
| `__builtin_parity(x)` | 1 if the number of set bits is odd | 0 |
| `31 - __builtin_clz(x)` | Index of the highest set bit, `floor(log2 x)` | 5 |

**The results of `ctz` and `clz` are undefined for 0.** Check for 0 first. `popcount` of a `long long` needs the `ll` version, or the upper 32 bits are lost.

When you need more than 64 bits, use `bitset<N>`, where `N` is fixed at compile time. It supports `&`, `|`, `^`, shifts, `count()` and `test(i)`. C++20 adds standard versions such as `std::popcount`, but they are not part of C++17.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int main() {
    assert(__builtin_popcount(40) == 2);
    assert(__builtin_ctz(40) == 3);
    assert(__builtin_clz(40) == 26);
    assert(__builtin_parity(40) == 0);
    assert(31 - __builtin_clz(40) == 5);
    assert(__builtin_popcountll((1LL << 40) | 1) == 2);

    bitset<100> reachable;
    reachable[0] = 1;
    for (int weight : {3, 5, 90}) reachable |= reachable << weight;  // every subset sum
    assert(reachable.test(8) && reachable.test(98) && !reachable.test(4));
    assert(reachable.count() == 8);  // 0, 3, 5, 8, 90, 93, 95, 98
    assert(bitset<8>(40).to_string() == "00101000");
    cout << "All tests passed\n";
}
```

## 10. Subarray OR, AND and GCD: few distinct values

An array of length `n` has about `n^2 / 2` subarrays (parts with no gaps). Fix the **right end** and move the left end backwards, one step at a time. Watch the OR:

- OR can only **gain** bits. For values below `2^30`, it can change at most 30 times.
- AND can only **lose** bits. The same limit holds.
- GCD (greatest common divisor) of positive values can only move to a divisor of itself. A smaller divisor is at most half. So it changes at most about 30 times too.

So at each right end there are at most about `log V` **distinct** values, where `V` is the largest value. You can keep all of them, each with the number of left ends that produce it. When you add a new element `x`:

1. Start a new list with `x` itself (the subarray of length 1).
2. Combine every old value with `x`.
3. Merge equal neighbours and add their counts.

Here is OR on `[4, 1, 2, 1]`. Each pair is (value, number of left ends).

| New element | Values of subarrays ending here, shortest first |
|---|---|
| 4 | (4, 1) |
| 1 | (1, 1), (5, 1) |
| 2 | (2, 1), (3, 1), (7, 1) |
| 1 | (1, 1), (3, 2), (7, 1) |

Equal values are always neighbours. Going from short to long, the OR values only gain bits, and combining all of them with `x` keeps that order.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Counts subarrays whose combined value equals target. op must be OR, AND, or GCD on positive values.
template <class Op>
long long countSubarrays(const vector<int>& nums, int target, Op op) {
    long long total = 0;
    vector<pair<int, long long>> current, next;  // (value, number of left ends)
    for (int x : nums) {
        next.assign(1, {x, 1});
        for (auto [value, starts] : current) {
            int combined = op(value, x);
            if (next.back().first == combined) next.back().second += starts;
            else next.push_back({combined, starts});
        }
        current.swap(next);
        for (auto [value, starts] : current) {
            if (value == target) total += starts;
        }
    }
    return total;
}

int main() {
    auto orOp = [](int a, int b) { return a | b; };
    auto andOp = [](int a, int b) { return a & b; };
    auto gcdOp = [](int a, int b) { return gcd(a, b); };
    assert(countSubarrays({4, 1, 2, 1}, 3, orOp) == 3);  // [1,2], [1,2,1], [2,1]
    assert(countSubarrays({5, 7, 6}, 4, andOp) == 1);    // only the whole array
    assert(countSubarrays({6, 12, 3}, 3, gcdOp) == 3);   // every subarray that holds the 3
    assert(countSubarrays({}, 1, orOp) == 0);

    mt19937 rng(7);
    for (int round = 0; round < 300; round++) {
        vector<int> nums(1 + rng() % 8);
        for (int& x : nums) x = 1 + rng() % 12;
        int target = 1 + rng() % 12;
        long long slowOr = 0, slowGcd = 0;
        for (int left = 0; left < (int)nums.size(); left++) {
            int o = 0, g = 0;
            for (int right = left; right < (int)nums.size(); right++) {
                o |= nums[right];
                g = gcd(g, nums[right]);
                slowOr += o == target;
                slowGcd += g == target;
            }
        }
        assert(countSubarrays(nums, target, orOp) == slowOr);
        assert(countSubarrays(nums, target, gcdOp) == slowGcd);
    }
    cout << "All tests passed\n";
}
```

The method makes O(n log V) calls to `op` and uses O(log V) extra space. Each GCD call costs up to O(log V) itself.

## 11. Decide the answer from the high bit down

Bit `i` is worth `2^i`. All the lower bits together are worth only `2^i - 1`. So when you build the smallest or largest number, **the highest bit matters most**. Settle it first, then the next one.

Example: [Minimize XOR](https://leetcode.com/problems/minimize-xor/) (LeetCode 2429, Medium). Find `x` with the same number of set bits as `num2`, such that `x ^ num1` is as small as possible.

With `num1 = 10` (`1010`) and one set bit to place, `x = 1000` cancels the highest bit of `num1`. The XOR is 2. So first cancel the 1s of `num1` from the top. If you still have bits left, put them in the **lowest** free positions, where they cost least.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minimizeXor(int num1, int num2) {
        int ones = __builtin_popcount(num2), x = 0;
        for (int i = 30; i >= 0 && ones > 0; i--) {  // cancel the expensive bits of num1
            if ((num1 >> i) & 1) {
                x |= 1 << i;
                ones--;
            }
        }
        for (int i = 0; ones > 0; i++) {             // the rest must cost something: pay little
            if (!((num1 >> i) & 1)) {
                x |= 1 << i;
                ones--;
            }
        }
        return x;
    }
};

int main() {
    Solution solution;
    assert(solution.minimizeXor(10, 1) == 8);
    assert(solution.minimizeXor(3, 5) == 3);
    assert(solution.minimizeXor(1, 12) == 3);  // one bit more than num1 has
    cout << "All tests passed\n";
}
```

It runs in O(1) time and space, because there are about 30 positions. The same "high bit first" order finds the largest XOR of two numbers with a [trie](../07-trees/13-trie.md).

## 12. Solved problems

The problems go from easiest to hardest. "Bit `i`" always counts from the right, starting at 0.

### P1. Single Number ([LeetCode 136](https://leetcode.com/problems/single-number/), Easy)

**Problem:** Every value in a non-empty array appears exactly twice, except one value that appears once. Find it in O(n) time and O(1) extra space.

**Example:** `nums = [4, 1, 2, 1, 2]` gives `4`, the only value without a partner.

**Pattern:** Bit manipulation

**How to recognize it:** "Every element appears twice except one" together with "constant extra space". Pairs that must disappear call for XOR.

**Brute force:** For each element, scan the array for its partner: O(n^2) time. A hash set is O(n) time on average, but it needs O(n) space.

**Key idea:** XOR all the values. Order does not matter, so you may imagine the pairs standing next to each other. Each pair becomes 0, and the single value remains.

**Dry run:** on `[4, 1, 2, 1, 2]`.

| Value | Value in binary | Running XOR |
|---|---|---|
| 4 | 100 | 100 (4) |
| 1 | 001 | 101 (5) |
| 2 | 010 | 111 (7) |
| 1 | 001 | 110 (6) |
| 2 | 010 | 100 (4) |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int singleNumber(vector<int>& nums) {
        int result = 0;
        for (int x : nums) result ^= x;  // the second copy of a value erases the first
        return result;
    }
};

int main() {
    Solution solution;
    vector<int> a = {4, 1, 2, 1, 2}, b = {7}, c = {-3, 0, -3}, d = {-5, 9, 9};
    assert(solution.singleNumber(a) == 4);
    assert(solution.singleNumber(b) == 7);   // one element
    assert(solution.singleNumber(c) == 0);   // the answer is zero
    assert(solution.singleNumber(d) == -5);  // negative values work too
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time for one pass. O(1) space for one variable.

**Follow-up:** "What if the others appear three times?" XOR no longer cancels them. See P11.

### P2. Number of 1 Bits ([LeetCode 191](https://leetcode.com/problems/number-of-1-bits/), Easy)

**Problem:** Given a positive integer `n`, return the number of set bits in its binary form.

**Example:** `n = 11` is `1011`, so the answer is `3`.

**Pattern:** Bit manipulation

**How to recognize it:** The question is about the bits themselves. The names "population count" and "Hamming weight" mean the same thing.

**Brute force:** Test all 32 positions one by one. It is correct and fast enough, but it also visits every 0.

**Key idea:** `n & (n - 1)` removes exactly one set bit. Count how many removals it takes to reach 0.

**Dry run:** on `n = 11`.

| `n` | `n - 1` | `n & (n - 1)` | Count |
|---|---|---|---|
| 1011 | 1010 | 1010 | 1 |
| 1010 | 1001 | 1000 | 2 |
| 1000 | 0111 | 0000 | 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int hammingWeight(int n) {
        unsigned bits = n;  // unsigned, so that bits - 1 can never overflow
        int count = 0;
        while (bits != 0) {
            bits &= bits - 1;  // drop the lowest set bit
            count++;
        }
        return count;
    }
};

int main() {
    Solution solution;
    assert(solution.hammingWeight(11) == 3);
    assert(solution.hammingWeight(128) == 1);
    assert(solution.hammingWeight(0) == 0);
    assert(solution.hammingWeight(INT_MAX) == 31);
    assert(solution.hammingWeight(-1) == 32);  // all ones
    cout << "All tests passed\n";
}
```

**Complexity:** O(k) time, where `k` is the number of set bits, at most 32. O(1) space.

**Follow-up:** "What would you use in real code?" `__builtin_popcount(n)`. Say that you know it, then show the loop.

### P3. Power of Two ([LeetCode 231](https://leetcode.com/problems/power-of-two/), Easy)

**Problem:** Return true if the integer `n` equals `2^x` for some integer `x >= 0`.

**Example:** `16` gives `true`. `12` gives `false`, because `1100` has two set bits.

**Pattern:** Bit manipulation

**How to recognize it:** "Power of two" means "exactly one set bit" in binary.

**Brute force:** Reject `n <= 0` (a loop would never end on 0). Divide by 2 while the number is even, then check for 1. That is O(log n) time.

**Key idea:** Remove the lowest set bit. If nothing is left, there was only one. A power of two is positive, so reject `n <= 0` first.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool isPowerOfTwo(int n) {
        // n > 0 comes first: it rejects 0, and INT_MIN - 1 is never computed.
        return n > 0 && (n & (n - 1)) == 0;
    }
};

int main() {
    Solution solution;
    assert(solution.isPowerOfTwo(16));
    assert(!solution.isPowerOfTwo(12));
    assert(solution.isPowerOfTwo(1));  // 2^0
    assert(!solution.isPowerOfTwo(0));
    assert(!solution.isPowerOfTwo(-16));
    assert(!solution.isPowerOfTwo(INT_MIN));
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time and space.

**Follow-up:** "Power of four?" It must be a power of two with its bit at an even position: also require `(n & 0x55555555) != 0`.

### P4. Find the Difference ([LeetCode 389](https://leetcode.com/problems/find-the-difference/), Easy)

**Problem:** String `t` is a shuffle of string `s` with one extra lowercase letter added. Return that letter.

**Example:** `s = "abcd"`, `t = "cabed"` gives `'e'`.

**Pattern:** Bit manipulation

**How to recognize it:** Two collections are the same except for one item. Put them together, and every item has a partner except the extra one.

**Brute force:** Sort both strings and compare them position by position: O(n log n) time. Counting 26 letters is also a good O(n) answer.

**Key idea:** A `char` is a small number, so you can XOR characters. XOR all of `s` and all of `t`. Matching letters cancel, even when a letter occurs many times.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    char findTheDifference(string s, string t) {
        char result = 0;
        for (char c : s) result ^= c;
        for (char c : t) result ^= c;
        return result;
    }
};

int main() {
    Solution solution;
    assert(solution.findTheDifference("abcd", "cabed") == 'e');
    assert(solution.findTheDifference("", "y") == 'y');
    assert(solution.findTheDifference("aab", "abaa") == 'a');  // the extra letter was already there
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time for both strings. O(1) extra space. (The signature takes the strings by value, so the copies cost O(n).)

**Edge cases:** an empty `s`; an extra letter that is already present.

### P5. Counting Bits ([LeetCode 338](https://leetcode.com/problems/counting-bits/), Easy)

**Problem:** Given `n >= 0`, return an array of length `n + 1` whose entry `i` is the number of set bits of `i`.

**Example:** `n = 5` gives `[0, 1, 1, 2, 1, 2]`.

**Pattern:** 1D DP

**How to recognize it:** You need the bit count of **every** number up to `n`. Each number is a smaller number plus one more bit, so earlier answers can be reused.

**Brute force:** Count each number separately, bit by bit: O(n log n) time.

**Key idea:** `i >> 1` is `i` without its last bit, and it is smaller than `i`, so its answer is ready. Add the last bit, `i & 1`.

**Dry run:** for `n = 5`.

| `i` | Binary | `i >> 1` | `ans[i >> 1]` | `i & 1` | `ans[i]` |
|---|---|---|---|---|---|
| 1 | 1 | 0 | 0 | 1 | 1 |
| 2 | 10 | 1 | 1 | 0 | 1 |
| 3 | 11 | 1 | 1 | 1 | 2 |
| 4 | 100 | 2 | 1 | 0 | 1 |
| 5 | 101 | 2 | 1 | 1 | 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> countBits(int n) {
        vector<int> ans(n + 1, 0);  // ans[0] = 0
        for (int i = 1; i <= n; i++) ans[i] = ans[i >> 1] + (i & 1);
        return ans;
    }
};

int main() {
    Solution solution;
    assert((solution.countBits(5) == vector<int>{0, 1, 1, 2, 1, 2}));
    assert((solution.countBits(0) == vector<int>{0}));
    vector<int> big = solution.countBits(1024);
    assert(big[1023] == 10 && big[1024] == 1);  // the jump at a power of two
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, with O(1) work per number. O(n) space for the answer.

**Follow-up:** "Another recurrence?" `ans[i] = ans[i & (i - 1)] + 1`: remove the lowest set bit, then count it.

### P6. Reverse Bits ([LeetCode 190](https://leetcode.com/problems/reverse-bits/), Easy)

**Problem:** Reverse the order of all 32 bits of an integer: bit 0 swaps with bit 31, bit 1 with bit 30, and so on. The input is even and not negative, so the result fits in an `int`.

**Example:** `n = 6` (bits 1 and 2 set) gives `1610612736`, which has bits 30 and 29 set.

**Pattern:** Bit manipulation

**How to recognize it:** The task moves bits to new positions in a fixed 32-bit word.

**Key idea:** Take bits from the **right** end of `n` and push them into the right end of `result`. The first bit taken gets pushed left the most. Always do all 32 steps, because zeros also take a position.

**Dry run:** on `n = 6`.

| Step | Bit taken from `n` | `result` in binary | `n` after |
|---|---|---|---|
| 1 | 0 | 0 | 11 |
| 2 | 1 | 1 | 1 |
| 3 | 1 | 11 | 0 |
| 4 to 32 | 0 each time | 11 followed by 29 zeros | 0 |

The final value is `3 << 29 = 1610612736`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int reverseBits(int n) {
        uint32_t value = n, result = 0;
        for (int i = 0; i < 32; i++) {
            result = (result << 1) | (value & 1u);
            value >>= 1;
        }
        return static_cast<int>(result);
    }
};

// The same job in five rounds: swap neighbours, then pairs, nibbles (4 bits), bytes and halves.
uint32_t reverseByMasks(uint32_t v) {
    v = ((v >> 1) & 0x55555555u) | ((v & 0x55555555u) << 1);
    v = ((v >> 2) & 0x33333333u) | ((v & 0x33333333u) << 2);
    v = ((v >> 4) & 0x0F0F0F0Fu) | ((v & 0x0F0F0F0Fu) << 4);
    v = ((v >> 8) & 0x00FF00FFu) | ((v & 0x00FF00FFu) << 8);
    return (v >> 16) | (v << 16);
}

int main() {
    Solution solution;
    assert(solution.reverseBits(6) == 1610612736);
    assert(solution.reverseBits(0) == 0);
    assert(solution.reverseBits(43261596) == 964176192);
    assert(solution.reverseBits(2147483644) == 1073741822);
    assert(reverseByMasks(1u) == 0x80000000u);  // the lowest bit becomes the highest
    assert(reverseByMasks(6u) == 1610612736u);
    assert(reverseByMasks(43261596u) == 964176192u);
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time and space, because the width is fixed at 32.

**Follow-up:** "The function is called millions of times." Build a table with the reverse of every byte (256 entries) once. Then each call looks up 4 bytes and places them in reverse order.

### P7. Minimum Flips to Make a OR b Equal to c ([LeetCode 1318](https://leetcode.com/problems/minimum-flips-to-make-a-or-b-equal-to-c/), Medium)

**Problem:** Given positive integers `a`, `b` and `c`, one flip changes one bit of `a` or of `b`. Return the fewest flips that make `a | b` equal to `c`.

**Example:** `a = 2`, `b = 6`, `c = 5` needs `3` flips. One result is `a = 1`, `b = 4`.

**Pattern:** Bit manipulation

**How to recognize it:** The rule uses only OR. A flip in one position changes nothing in any other position, so each column is its own small problem.

**Key idea:** Look at one column. If `c` has 1 there and both `a` and `b` have 0, flip one of them. If `c` has 0, flip **every** 1 in that column, which costs 1 or 2.

**Dry run:** on `a = 010`, `b = 110`, `c = 101`.

| Bit | `a` | `b` | `c` | Flips | Total |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 1 | 1 | 1 |
| 1 | 1 | 1 | 0 | 2 | 3 |
| 2 | 0 | 1 | 1 | 0 | 3 |

With whole numbers: `(a | b) ^ c` marks the wrong columns, and each costs 1. A wrong column where both `a` and `b` are 1 costs one more. Those columns are `a & b & ~c`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minFlips(int a, int b, int c) {
        int wrong = (a | b) ^ c;
        int doubleCost = a & b & ~c;  // both ones must go
        return __builtin_popcount(wrong) + __builtin_popcount(doubleCost);
    }
};

int main() {
    Solution solution;
    assert(solution.minFlips(2, 6, 5) == 3);
    assert(solution.minFlips(4, 2, 7) == 1);
    assert(solution.minFlips(1, 2, 3) == 0);  // already correct
    assert(solution.minFlips(7, 7, 0) == 6);  // every column costs two
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time and space, because an `int` has 32 columns.

**Follow-up:** "The target is `(a & b) == c`?" Mirror the rule. If `c` has 0 and both have 1, flip one. If `c` has 1, flip every 0.

### P8. XOR Queries of a Subarray ([LeetCode 1310](https://leetcode.com/problems/xor-queries-of-a-subarray/), Medium)

**Problem:** For each query `[l, r]`, return the XOR of `arr[l]` through `arr[r]`. There can be 30,000 elements and 30,000 queries.

**Example:** `arr = [1, 3, 4, 8]` with queries `[0,1]`, `[1,2]`, `[0,3]`, `[3,3]` gives `[2, 7, 14, 8]`.

**Pattern:** Prefix sum

**How to recognize it:** Many range queries, an array that never changes, and an operation that can be undone. That is the [prefix](06-prefix-sums.md) idea, with XOR in place of addition.

**Brute force:** Loop over each range: O(n * q) time for `q` queries. With both at 30,000, that is up to 900 million steps.

**Key idea:** Let `p[i]` be the XOR of the first `i` elements. Then `p[r + 1] ^ p[l]` contains the first `l` elements twice, so they cancel and only `l..r` remains.

**Dry run:** `p = [0, 1, 2, 6, 14]`.

| Query | Calculation | Answer |
|---|---|---|
| [0, 1] | `p[2] ^ p[0] = 2 ^ 0` | 2 |
| [1, 2] | `p[3] ^ p[1] = 6 ^ 1` | 7 |
| [0, 3] | `p[4] ^ p[0] = 14 ^ 0` | 14 |
| [3, 3] | `p[4] ^ p[3] = 14 ^ 6` | 8 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> xorQueries(vector<int>& arr, vector<vector<int>>& queries) {
        vector<int> prefix(arr.size() + 1, 0);
        for (int i = 0; i < (int)arr.size(); i++) prefix[i + 1] = prefix[i] ^ arr[i];
        vector<int> answer;
        for (const auto& q : queries) answer.push_back(prefix[q[1] + 1] ^ prefix[q[0]]);
        return answer;
    }
};

int main() {
    Solution solution;
    vector<int> arr = {1, 3, 4, 8};
    vector<vector<int>> queries = {{0, 1}, {1, 2}, {0, 3}, {3, 3}};
    assert((solution.xorQueries(arr, queries) == vector<int>{2, 7, 14, 8}));
    vector<int> one = {5};
    vector<vector<int>> same = {{0, 0}, {0, 0}};
    assert((solution.xorQueries(one, same) == vector<int>{5, 5}));
    vector<int> twins = {9, 9, 9};
    vector<vector<int>> spans = {{0, 1}, {0, 2}};
    assert((solution.xorQueries(twins, spans) == vector<int>{0, 9}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + q) time: one pass to build, then O(1) per query. O(n) space for the prefix array, plus the answer.

**Follow-up:** "Elements can change between queries?" Use a [Fenwick tree](../12-advanced-data-structures/03-fenwick-tree.md) with XOR: O(log n) per update and query.

### P9. Total Hamming Distance ([LeetCode 477](https://leetcode.com/problems/total-hamming-distance/), Medium)

**Problem:** The Hamming distance of two integers is the number of bit positions where they differ. Return the sum of it over all pairs of a non-negative integer array.

**Example:** `nums = [4, 14, 2]` gives `6`: each of the three pairs differs in 2 positions.

**Pattern:** Contribution technique

**How to recognize it:** "Sum over all pairs" of something that is counted bit by bit. Do not walk over pairs. Ask what each bit position adds.

**Brute force:** XOR every pair and count the set bits: O(n^2 * 32) time. With `n = 10,000` that is about 50 million pairs.

**Key idea:** In one column, a pair differs when one number has 1 and the other has 0. With `c` ones among `n` numbers, there are `c * (n - c)` such pairs.

**Dry run:** `4 = 0100`, `14 = 1110`, `2 = 0010`.

| Bit | Ones `c` | `c * (3 - c)` | Total |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 1 | 2 | 2 | 2 |
| 2 | 2 | 2 | 4 |
| 3 | 1 | 2 | 6 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int totalHammingDistance(vector<int>& nums) {
        long long total = 0, n = nums.size();
        for (int bit = 0; bit < 31; bit++) {  // values are not negative, so bit 31 is always 0
            long long ones = 0;
            for (int x : nums) ones += (x >> bit) & 1;
            total += ones * (n - ones);
        }
        return static_cast<int>(total);  // the problem promises that the answer fits
    }
};

int main() {
    Solution solution;
    vector<int> a = {4, 14, 2}, b = {4, 14, 4}, c = {7}, d = {0, 1000000000};
    assert(solution.totalHammingDistance(a) == 6);
    assert(solution.totalHammingDistance(b) == 4);   // equal values add nothing between them
    assert(solution.totalHammingDistance(c) == 0);   // no pairs
    assert(solution.totalHammingDistance(d) == 13);  // 10^9 has 13 set bits
    cout << "All tests passed\n";
}
```

**Complexity:** O(31 * n) = O(n) time. O(1) space.

**Follow-up:** "Sum of XOR over all pairs?" Same loop, but add `ones * (n - ones) * (1LL << bit)`.

### P10. Single Number III ([LeetCode 260](https://leetcode.com/problems/single-number-iii/), Medium)

**Problem:** In an integer array, exactly two values appear once and every other value appears twice. Return those two values in any order, using O(1) extra space.

**Example:** `nums = [1, 2, 1, 3, 2, 5]` gives `[3, 5]`.

**Pattern:** Bit manipulation

**How to recognize it:** It looks like P1, but there are **two** loners. XOR of everything gives only `a ^ b`, so you need a way to put `a` and `b` into different groups.

**Brute force:** Count with a hash map: O(n) time on average, but O(n) space.

**Key idea:** `a != b`, so `d = a ^ b` is not 0. Take one set bit of `d`, for example `d & -d`. There, `a` and `b` differ. Split all numbers by that bit. Equal twins always land in the same group and cancel. Each group is now a copy of P1.

**Dry run:** `d` is the XOR of all values: `3 ^ 5 = 110`. Its lowest set bit is `010`.

| Value | Binary | Has the bit? | Group "yes" | Group "no" |
|---|---|---|---|---|
| 1 | 001 | no | 0 | 1 |
| 2 | 010 | yes | 2 | 1 |
| 1 | 001 | no | 2 | 0 |
| 3 | 011 | yes | 1 | 0 |
| 2 | 010 | yes | 3 | 0 |
| 5 | 101 | no | 3 | 5 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> singleNumber(vector<int>& nums) {
        unsigned d = 0;
        for (int x : nums) d ^= x;
        unsigned bit = d & (0u - d);  // unsigned: d may be the pattern of INT_MIN
        int first = 0, second = 0;
        for (int x : nums) {
            if (x & bit) first ^= x;
            else second ^= x;
        }
        return {first, second};
    }
};

vector<int> sortedAnswer(vector<int> nums) {
    vector<int> result = Solution().singleNumber(nums);
    sort(result.begin(), result.end());
    return result;
}

int main() {
    assert((sortedAnswer({1, 2, 1, 3, 2, 5}) == vector<int>{3, 5}));
    assert((sortedAnswer({-1, 0}) == vector<int>{-1, 0}));
    assert((sortedAnswer({INT_MIN, 7, 0, 7}) == vector<int>{INT_MIN, 0}));  // d is only bit 31
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time for two passes. O(1) space.

**Edge cases:** negative values, and a pair such as `INT_MIN` and `0`, where `-d` on an `int` would overflow.

### P11. Single Number II ([LeetCode 137](https://leetcode.com/problems/single-number-ii/), Medium)

**Problem:** Every value in an integer array appears three times, except one that appears once. Find it in O(n) time and O(1) extra space.

**Example:** `nums = [2, 2, 3, 2]` gives `3`.

**Pattern:** Bit manipulation

**How to recognize it:** "Appears three times". XOR keeps a value that appears three times, so plain XOR fails. You need to count modulo 3.

**Brute force:** A hash map of counts: O(n) time on average and O(n) space.

**Key idea:** In each column, the triples add a multiple of 3 ones. So `ones % 3` is the bit of the single value.

**Dry run:** on `[2, 2, 3, 2]`, that is `10, 10, 11, 10`.

| Bit | Ones in the column | `ones % 3` | Bit of the answer |
|---|---|---|---|
| 0 | 1 (only from 3) | 1 | 1 |
| 1 | 4 | 1 | 1 |

The answer is `11`, which is 3.

**A one-pass version.** Keep two masks. For each column, the pair `(bit of ones, bit of twos)` is a counter modulo 3. When the new bit is 1, it moves `(0,0)` to `(1,0)` to `(0,1)` and back to `(0,0)`. When the new bit is 0, it stays.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int singleNumber(vector<int>& nums) {
        uint32_t result = 0;
        for (int bit = 0; bit < 32; bit++) {
            int count = 0;
            for (int x : nums) count += (static_cast<uint32_t>(x) >> bit) & 1u;
            if (count % 3 != 0) result |= 1u << bit;
        }
        return static_cast<int>(result);  // bit 31 turns the value negative again
    }
};

int onePass(const vector<int>& nums) {
    int ones = 0, twos = 0;  // columns seen 1 or 2 times, modulo 3
    for (int x : nums) {
        ones = (ones ^ x) & ~twos;
        twos = (twos ^ x) & ~ones;  // uses the new value of ones
    }
    return ones;
}

int main() {
    Solution solution;
    vector<vector<int>> inputs = {{2, 2, 3, 2}, {0, 1, 0, 1, 0, 1, 99}, {42}, {-2, -2, -7, -2}, {5, INT_MIN, 5, 5}};
    vector<int> expected = {3, 99, 42, -7, INT_MIN};
    for (int i = 0; i < (int)inputs.size(); i++) {
        assert(solution.singleNumber(inputs[i]) == expected[i]);
        assert(onePass(inputs[i]) == expected[i]);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** The counting version is O(32 * n) = O(n) time. The one-pass version is O(n) with a smaller constant. Both use O(1) space.

**Follow-up:** "Others appear `k` times, and the single one appears fewer times, not a multiple of `k`?" Count each column modulo `k`. A column with a non-zero remainder is set in the answer.

### P12. Bitwise AND of Numbers Range ([LeetCode 201](https://leetcode.com/problems/bitwise-and-of-numbers-range/), Medium)

**Problem:** Return the AND of every integer from `left` to `right`, where `0 <= left <= right <= 2^31 - 1`.

**Example:** `left = 5`, `right = 7` gives `101 & 110 & 111 = 100`, which is `4`.

**Pattern:** Bit manipulation

**How to recognize it:** AND over a **range of consecutive integers**, and the range can hold billions of numbers. A loop is impossible, so look at what stays the same in binary.

**Brute force:** AND all the numbers: O(right - left) time, up to about 2 billion steps.

**Key idea:** The answer is the common binary prefix of `left` and `right`, followed by zeros. Every number in the range has that prefix. If the ends differ, look at the first bit after the prefix: `left` has 0 there and `right` has 1. So the range contains both `prefix 0111...1` and `prefix 1000...0`, and their AND clears everything below the prefix.

To find it, remove the lowest set bit of `right` until `right <= left`. This is safe: if `right > left`, then `right - 1` is also in the range, so the removed bit cannot survive. When the loop stops, the value left is the original `right` with some low bits cleared, and it is at most `left`. Every number between that value and the original `right` starts with the same upper bits. So the whole range has all the bits that remain, and what remains is the answer.

**Dry run:** on `left = 5` (`101`).

| `right` | `right > left`? | Action |
|---|---|---|
| 111 (7) | yes | `7 & 6 = 110` |
| 110 (6) | yes | `6 & 5 = 100` |
| 100 (4) | no | return 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int rangeBitwiseAnd(int left, int right) {
        while (right > left) right &= right - 1;  // right > left >= 0, so right is positive
        return right;
    }
};

int main() {
    Solution solution;
    assert(solution.rangeBitwiseAnd(5, 7) == 4);
    assert(solution.rangeBitwiseAnd(0, 0) == 0);
    assert(solution.rangeBitwiseAnd(13, 13) == 13);  // one number
    assert(solution.rangeBitwiseAnd(7, 8) == 0);     // crosses a power of two
    assert(solution.rangeBitwiseAnd(1, INT_MAX) == 0);
    assert(solution.rangeBitwiseAnd(INT_MAX - 1, INT_MAX) == INT_MAX - 1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time, at most 31 removals. O(1) space.

**Follow-up:** "Another way?" Shift both ends right until they are equal, counting the shifts, then shift the value back.

### P13. Maximum Product of Word Lengths ([LeetCode 318](https://leetcode.com/problems/maximum-product-of-word-lengths/), Medium)

**Problem:** Given words of lowercase letters, return the largest `length(u) * length(v)` over two words that share no letter, or 0 if there is no such pair. There are up to 1000 words of up to 1000 letters each.

**Example:** `["abcw", "baz", "foo", "bar", "xtfn", "abcdef"]` gives `16`, from `"abcw"` and `"xtfn"`.

**Pattern:** Bit manipulation

**How to recognize it:** "Share no common letter", and there are only 26 letters. A word's set of letters fits in one `int`.

**Brute force:** For every pair of words, compare every letter with every letter. With word length `L`, that is O(n^2 * L^2) time.

**Key idea:** Build one 26-bit mask per word. Two words share nothing exactly when `maskA & maskB == 0`. The pair test is now a single AND.

```text
          ...fedcba   (letters a to f shown)
"baz"  -> ...000011   plus the z bit
"foo"  -> ...100000   plus the o bit
AND    -> ...000000   no shared letter: 3 * 3 = 9
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxProduct(vector<string>& words) {
        vector<int> masks;
        int best = 0;
        for (int i = 0; i < (int)words.size(); i++) {
            int mask = 0;
            for (char c : words[i]) mask |= 1 << (c - 'a');  // repeats change nothing
            for (int j = 0; j < i; j++) {
                if ((mask & masks[j]) == 0) {
                    best = max(best, (int)(words[i].size() * words[j].size()));
                }
            }
            masks.push_back(mask);
        }
        return best;
    }
};

int main() {
    Solution solution;
    vector<string> a = {"abcw", "baz", "foo", "bar", "xtfn", "abcdef"};
    vector<string> b = {"a", "ab", "abc", "d", "cd", "bcd", "abcd"};
    vector<string> c = {"a", "aa", "aaa"};
    vector<string> d = {"aaaa", "bb"};
    assert(solution.maxProduct(a) == 16);
    assert(solution.maxProduct(b) == 4);
    assert(solution.maxProduct(c) == 0);  // every pair shares a letter
    assert(solution.maxProduct(d) == 8);  // length counts repeats, the mask does not
    cout << "All tests passed\n";
}
```

**Complexity:** O(S + n^2) time, where `S` is the total number of characters. O(n) space for the masks.

**Follow-up:** "Many words have the same letters?" Store only the longest length for each mask in a hash map, then compare the distinct masks.

### P14. Gray Code ([LeetCode 89](https://leetcode.com/problems/gray-code/), Medium)

**Problem:** For `1 <= n <= 16`, list all integers from `0` to `2^n - 1`, starting with 0, so that neighbors differ in exactly one bit. The last and the first must also differ in one bit.

**Example:** `n = 3` can give `[0, 1, 3, 2, 6, 7, 5, 4]`. Other valid orders exist.

**Pattern:** Bit manipulation

**How to recognize it:** "Differ in exactly one bit" for a sequence of all `n`-bit numbers is the definition of a Gray code.

**Brute force:** Backtrack: from the last number, try flipping each bit, skip used numbers, and check the wrap at the end. It works, but it needs more code and memory, and a wrong choice must be undone.

**Key idea:** Entry number `i` is `i ^ (i >> 1)`.

**Dry run:** for `n = 3`.

| `i` | `i` in binary | `i >> 1` | XOR | Value |
|---|---|---|---|---|
| 0 | 000 | 000 | 000 | 0 |
| 1 | 001 | 000 | 001 | 1 |
| 2 | 010 | 001 | 011 | 3 |
| 3 | 011 | 001 | 010 | 2 |
| 4 | 100 | 010 | 110 | 6 |
| 5 | 101 | 010 | 111 | 7 |
| 6 | 110 | 011 | 101 | 5 |
| 7 | 111 | 011 | 100 | 4 |

**Why it works:**

- **One bit between neighbors.** Going from `i` to `i + 1` flips a block of the lowest bits, so `d = i ^ (i + 1)` looks like `00111`. A shift of an XOR equals the XOR of the shifts. So the two outputs differ by `d ^ (d >> 1)`, which is `00100`: one bit.
- **No repeats.** You can rebuild `i` from the value. The top bit is the same, and each next bit of `i` is that bit of the value XOR the bit of `i` above it.
- **The wrap.** The last value is only the top bit, and the first is 0.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> grayCode(int n) {
        vector<int> result;
        for (int i = 0; i < (1 << n); i++) result.push_back(i ^ (i >> 1));
        return result;
    }
};

int main() {
    Solution solution;
    assert((solution.grayCode(3) == vector<int>{0, 1, 3, 2, 6, 7, 5, 4}));
    assert((solution.grayCode(1) == vector<int>{0, 1}));
    for (int n = 1; n <= 16; n++) {
        vector<int> code = solution.grayCode(n);
        assert((int)set<int>(code.begin(), code.end()).size() == (1 << n));
        for (int i = 0; i < (int)code.size(); i++) {
            int next = code[(i + 1) % code.size()];  // includes the wrap
            assert(__builtin_popcount(code[i] ^ next) == 1);
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(2^n) time, with O(1) per entry. O(2^n) space for the output.

**Follow-up:** "Build it without the formula?" Take the list for `n - 1` bits. Append the same list in reverse order, with bit `n - 1` set.

### P15. Longest Nice Subarray ([LeetCode 2401](https://leetcode.com/problems/longest-nice-subarray/), Medium)

**Problem:** A subarray of positive integers is nice when every two of its elements (at different positions) have AND equal to 0. Return the length of the longest nice subarray.

**Example:** `[1, 3, 8, 48, 10]` gives `3`, from `[3, 8, 48]`.

**Pattern:** Variable sliding window

**How to recognize it:** "Longest subarray" with the rule "no two elements share a bit". If a window breaks the rule, a bigger window breaks it too. That is a [variable window](05-sliding-window-variable.md).

**Brute force:** Test every pair inside every subarray: O(n^4) time. A running OR from each start is far better. It stops after about 31 steps, because positive elements that share no bit run out of bits.

**Key idea:** Keep `mask`, the OR of the window. A new `x` fits when `mask & x == 0`. Normally you cannot undo an OR. Here no two elements share a bit, so `mask ^= nums[left]` removes exactly that element.

**Dry run:** on `[1, 3, 8, 48, 10]`.

| right | `x` in binary | Removed first | `mask` after adding | Window | Best |
|---|---|---|---|---|---|
| 0 | 000001 | none | 000001 | `[1]` | 1 |
| 1 | 000011 | 1 | 000011 | `[3]` | 1 |
| 2 | 001000 | none | 001011 | `[3, 8]` | 2 |
| 3 | 110000 | none | 111011 | `[3, 8, 48]` | 3 |
| 4 | 001010 | 3, then 8 | 111010 | `[48, 10]` | 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int longestNiceSubarray(vector<int>& nums) {
        int left = 0, mask = 0, best = 0;
        for (int right = 0; right < (int)nums.size(); right++) {
            while (mask & nums[right]) mask ^= nums[left++];  // safe: window bits are disjoint
            mask |= nums[right];
            best = max(best, right - left + 1);
        }
        return best;
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 3, 8, 48, 10}, b = {3, 1, 5, 11, 13}, c = {7}, d = {1, 2, 4, 8}, e = {5, 5};
    assert(solution.longestNiceSubarray(a) == 3);
    assert(solution.longestNiceSubarray(b) == 1);
    assert(solution.longestNiceSubarray(c) == 1);
    assert(solution.longestNiceSubarray(d) == 4);  // the whole array
    assert(solution.longestNiceSubarray(e) == 1);  // equal values share all their bits
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each element enters and leaves the window at most once. O(1) space.

**Follow-up:** "How long can the answer be?" At most about 30 for values up to `10^9`, because each positive element needs a bit of its own.

### P16. Sum of Two Integers ([LeetCode 371](https://leetcode.com/problems/sum-of-two-integers/), Medium)

**Problem:** Return `a + b` without using the operators `+` and `-`. Both are between -1000 and 1000.

**Example:** `a = 5`, `b = 3` gives `8`.

**Pattern:** Bit manipulation

**How to recognize it:** Arithmetic is forbidden, so you must build an adder from bit operators.

**Key idea:** Add each column without caring about carries: that is `a ^ b`. A carry appears where both bits are 1, and it belongs one column to the left: `(a & b) << 1`. The true sum equals these two numbers added. Repeat with them until the carry is 0.

The loop ends because every round pushes the lowest 1 of the carry at least one position left. After at most 32 rounds the carry is gone.

**Dry run:** on `5 + 3`.

| Round | `x` | `carry` | New `x = x ^ carry` | New `carry = (x & carry) << 1` |
|---|---|---|---|---|
| 1 | 101 | 011 | 110 | 010 |
| 2 | 110 | 010 | 100 | 100 |
| 3 | 100 | 100 | 000 | 1000 |
| 4 | 000 | 1000 | 1000 | 0 |

The result is `1000`, which is 8.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int getSum(int a, int b) {
        unsigned x = a, carry = b;  // unsigned: shifting a negative int left is undefined in C++17
        while (carry != 0) {
            unsigned nextCarry = (x & carry) << 1;
            x ^= carry;
            carry = nextCarry;
        }
        return static_cast<int>(x);
    }
};

int main() {
    Solution solution;
    assert(solution.getSum(5, 3) == 8);
    assert(solution.getSum(0, 0) == 0);
    assert(solution.getSum(-1, 1) == 0);  // the carry runs off the top
    assert(solution.getSum(-5, -7) == -12);
    assert(solution.getSum(-1000, 999) == -1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time, at most 32 rounds. O(1) space.

**Follow-up:** "Subtract without `-`?" `a - b` is `a + (~b + 1)`. Compute it with two calls: `getSum(a, getSum(~b, 1))`.

### P17. Divide Two Integers ([LeetCode 29](https://leetcode.com/problems/divide-two-integers/), Medium)

**Problem:** Return the quotient of two 32-bit integers (divisor not 0), rounded toward zero, without `*`, `/` or `%`. If the true quotient is above `2^31 - 1`, return `2^31 - 1`.

**Example:** `100` divided by `7` gives `14`. `7` divided by `-3` gives `-2`.

**Pattern:** Bit manipulation

**How to recognize it:** Multiplication and division are forbidden. Shifts still multiply and divide by powers of two.

**Brute force:** Subtract the divisor again and again. `2^31` divided by 1 needs about 2 billion subtractions.

**Key idea:** Do long division in binary. The quotient is a sum of powers of two. Try them from `2^31` down. If `divisor * 2^shift` still fits into what is left, subtract it and set that bit of the quotient. Test it as `(a >> shift) >= b`, which cannot overflow.

Handle signs separately: divide the absolute values as `unsigned`, which can hold `2^31`.

**Dry run:** `100 / 7`. For shifts 31 down to 4, `100 >> shift` is below 7, so nothing happens.

| shift | `a` before | `a >> shift` | At least 7? | `a` after | Quotient |
|---|---|---|---|---|---|
| 3 | 100 | 12 | yes, subtract 56 | 44 | 8 |
| 2 | 44 | 11 | yes, subtract 28 | 16 | 12 |
| 1 | 16 | 8 | yes, subtract 14 | 2 | 14 |
| 0 | 2 | 2 | no | 2 | 14 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int divide(int dividend, int divisor) {
        bool negative = (dividend < 0) != (divisor < 0);
        unsigned a = dividend, b = divisor;
        if (dividend < 0) a = 0u - a;  // absolute value, correct even for INT_MIN
        if (divisor < 0) b = 0u - b;
        unsigned quotient = 0;
        for (int shift = 31; shift >= 0; shift--) {
            if ((a >> shift) >= b) {  // so b << shift is at most a
                a -= b << shift;
                quotient |= 1u << shift;
            }
        }
        if (negative) return static_cast<int>(0u - quotient);
        if (quotient > static_cast<unsigned>(INT_MAX)) return INT_MAX;  // only INT_MIN / -1
        return static_cast<int>(quotient);
    }
};

int main() {
    Solution solution;
    assert(solution.divide(100, 7) == 14);
    assert(solution.divide(7, -3) == -2);
    assert(solution.divide(0, 5) == 0);
    assert(solution.divide(INT_MIN, -1) == INT_MAX);
    assert(solution.divide(INT_MIN, 1) == INT_MIN);
    assert(solution.divide(INT_MIN, INT_MIN) == 1);
    assert(solution.divide(INT_MAX, INT_MIN) == 0);
    assert(solution.divide(INT_MIN, 2) == -1073741824);
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time, with 32 rounds. O(1) space.

**Follow-up:** "And the remainder?" It is what remains in `a`. Give it the sign of the dividend, as C++ does for `%`.

### P18. Bitwise ORs of Subarrays ([LeetCode 898](https://leetcode.com/problems/bitwise-ors-of-subarrays/), Medium)

**Problem:** Return how many **different** values you get by taking the OR of every non-empty subarray. The array has up to 50,000 integers, each from 0 to `10^9`.

**Example:** `[1, 1, 2]` gives `3`. The different ORs are 1, 2 and 3.

**Pattern:** Subarray bitwise states

**How to recognize it:** The OR of **all** subarrays, with `n` up to 50,000. There are too many subarrays, but OR only gains bits, so few results are different.

**Brute force:** Extend every start to the right and insert each running OR into a set: O(n^2) insertions, about 1.25 billion.

**Key idea:** Keep only the distinct ORs of the subarrays that end at the current index (section 10). Combine them with the next element, and collect everything in one big set.

**Dry run:** on `[1, 1, 2]`.

| Element | ORs ending here | All values seen |
|---|---|---|
| 1 | 1 | {1} |
| 1 | 1 (the two equal results merge) | {1} |
| 2 | 2, 3 | {1, 2, 3} |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int subarrayBitwiseORs(vector<int>& arr) {
        unordered_set<int> seen;
        vector<int> current, next;  // distinct ORs of subarrays ending here, shortest first
        for (int x : arr) {
            next.assign(1, x);
            for (int value : current) {
                if ((value | x) != next.back()) next.push_back(value | x);  // equals are neighbors
            }
            current.swap(next);
            seen.insert(current.begin(), current.end());
        }
        return seen.size();
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 1, 2}, b = {0}, c = {1, 2, 4}, d = {0, 0, 0};
    assert(solution.subarrayBitwiseORs(a) == 3);
    assert(solution.subarrayBitwiseORs(b) == 1);
    assert(solution.subarrayBitwiseORs(c) == 6);  // 1, 2, 4, 3, 6, 7
    assert(solution.subarrayBitwiseORs(d) == 1);

    mt19937 rng(11);
    for (int round = 0; round < 300; round++) {
        vector<int> arr(1 + rng() % 9);
        for (int& x : arr) x = rng() % 64;
        set<int> slow;
        for (int left = 0; left < (int)arr.size(); left++) {
            int value = 0;
            for (int right = left; right < (int)arr.size(); right++) slow.insert(value |= arr[right]);
        }
        assert(solution.subarrayBitwiseORs(arr) == (int)slow.size());
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log V) time on average, because each index handles at most about 31 values and each hash insert is O(1) on average. O(n log V) space for the set.

**Follow-up:** "Find the subarray whose OR is closest to `k`." Use the same loop and compare each value in `current` with `k`.

### P19. Find Longest Awesome Substring ([LeetCode 1542](https://leetcode.com/problems/find-longest-awesome-substring/), Hard)

**Problem:** A string `s` has from 1 to `10^5` digits. A substring (a part with no gaps) is awesome if you can swap its characters, any number of times, to make a palindrome. Return the length of the longest awesome substring.

**Example:** `s = "3242415"` gives `5`. The substring `"24241"` can be rearranged into `"24142"`.

**Pattern:** Prefix sum with hash map

**How to recognize it:** "Longest substring" plus "any number of swaps" means that the order inside the substring does not matter. "Palindrome" means that you only care whether each count is odd or even. "Only digits" means only ten odd-or-even facts, which fit in a 10-bit mask (section 7). The method builds on the prefix XOR of P8: XOR two prefix masks, and you get the mask of the part between them.

**Brute force:** From every start, extend to the right. Toggle one bit per digit, and check that the mask has at most one set bit. This is O(n^2) time and O(1) extra space. For `n = 10^5` that is about 5 billion substrings.

**Key idea:** You can build a palindrome exactly when **at most one digit has an odd count**. In a palindrome, every position has a mirror partner with the same digit, except a possible middle one. In the other direction, group equal digits into pairs. At most one digit is left over. Put the two digits of each pair in mirror positions, and the left-over digit, if any, in the middle.

In a **prefix mask**, bit `d` is 1 when digit `d` appeared an odd number of times so far. XOR the mask just before a substring with the mask at its end: the result is the mask of the substring alone. So a substring is awesome exactly when these two masks differ in at most one bit. At each end, look for an earlier prefix with:

- the same mask (every count is even), or
- the mask with one of the 10 bits flipped (only that digit has an odd count).

You want the longest substring, so store only the **first** prefix length of each mask. The masks are below 1024, so a plain array works as the map.

**Dry run:** on `"3242415"`. The empty prefix has length 0 and no odd digits. Each row shows the matching prefix that gives the longest substring.

| Prefix length | New digit | Odd digits now | Matching earlier prefix: length (odd digits) | Substring | `best` |
|---|---|---|---|---|---|
| 1 | 3 | {3} | 0 (none) | `3` | 1 |
| 2 | 2 | {2, 3} | 1 ({3}) | `2` | 1 |
| 3 | 4 | {2, 3, 4} | 2 ({2, 3}) | `4` | 1 |
| 4 | 2 | {3, 4} | 1 ({3}) | `242` | 3 |
| 5 | 4 | {3} | 0 (none) | `32424` | 5 |
| 6 | 1 | {1, 3} | 1 ({3}) | `24241` | 5 |
| 7 | 5 | {1, 3, 5} | 6 ({1, 3}) | `5` | 5 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int longestAwesome(string s) {
        vector<int> firstLength(1 << 10, -1);  // shortest prefix with each mask, -1 if none
        firstLength[0] = 0;                    // the empty prefix: substrings may start at index 0
        int mask = 0, best = 0;
        for (int length = 1; length <= (int)s.size(); length++) {
            mask ^= 1 << (s[length - 1] - '0');
            if (firstLength[mask] == -1) firstLength[mask] = length;
            best = max(best, length - firstLength[mask]);  // every digit even
            for (int digit = 0; digit < 10; digit++) {
                int earlier = firstLength[mask ^ (1 << digit)];
                if (earlier != -1) best = max(best, length - earlier);  // only this count is odd
            }
        }
        return best;
    }
};

int main() {
    Solution solution;
    assert(solution.longestAwesome("3242415") == 5);
    assert(solution.longestAwesome("7") == 1);         // one character is a palindrome
    assert(solution.longestAwesome("12345678") == 1);  // no digit repeats
    assert(solution.longestAwesome("213123") == 6);    // the whole string, all counts even
    assert(solution.longestAwesome("5100") == 3);      // "100": digit 0 has a bit too
    assert(solution.longestAwesome(string(100000, '9')) == 100000);
    cout << "All tests passed\n";
}
```

**Complexity:** O(11 * n) = O(n) time, because each digit needs 11 lookups. O(2^10) = O(1) extra space, because the table size does not depend on `n`.

**Follow-up:** "Count these substrings." Store how many prefixes had each mask, not the first length. At each end, add the counts of the same 11 masks into a `long long`. [Number of Wonderful Substrings](https://leetcode.com/problems/number-of-wonderful-substrings/) (LeetCode 1915, Medium) asks this for the letters `a` to `j`.

### P20. Minimum One Bit Operations to Make Integers Zero ([LeetCode 1611](https://leetcode.com/problems/minimum-one-bit-operations-to-make-integers-zero/), Hard)

**Problem:** Turn an integer `n`, with `0 <= n <= 10^9`, into 0. **Operation 1** flips bit 0. **Operation 2** flips a bit `i >= 1`, but only if bit `i - 1` is 1 and all bits below `i - 1` are 0. Return the minimum number of operations.

**Example:** `n = 6` gives `4`: `110 -> 010 -> 011 -> 001 -> 000`.

**Pattern:** Bit manipulation

**How to recognize it:** Each operation changes **exactly one bit**, under a strict rule. That points to the Gray code of P14, where neighbors differ in one bit. Small cases add a clue: `n = 1, 2, 4, 8` need `1, 3, 7, 15` operations. The limit `10^9` says that you need a pattern, not a search.

**Brute force:** [BFS](../08-graphs/02-bfs-and-dfs.md) (breadth-first search) from `n`: visit all numbers 1 operation away, then 2 away, and so on. Remember the visited numbers, and stop at 0. Time and memory grow with the answer. For `n = 2^29` the answer is `2^30 - 1`, more than a billion.

**Key idea:** Think of the numbers as places and the operations as roads.

1. **No branches.** Operation 2 has only one possible bit: the one just above the lowest set bit. So a number has at most two moves, and 0 has only one. Each operation can be undone by doing it again, because it does not change the lower bits that the rule reads. So a walk from 0 never has a choice, except to turn back. It also cannot loop to an earlier number, whose roads are all in use. The numbers you can reach from 0 form one single path.
2. **The path is the Gray code.** Let `g(k) = k ^ (k >> 1)`. By P14, `g(k)` and `g(k + 1)` differ in one bit. If `k` is even, that is bit 0: operation 1. If `k` is odd, let `k` end in `t` ones with a 0 above them. Adding 1 flips bits 0 to `t`, so by P14 the flipped bit of the code is bit `t`. Bit `j` of `g(k)` is bit `j` of `k` XOR bit `j + 1` of `k`. So bit `t - 1` is 1 (from `1 ^ 0`) and every lower bit is 0 (from `1 ^ 1`). Operation 2 is allowed.
3. **No shortcut.** For `k >= 1`, point 2 and undoing give moves from `g(k)` to `g(k - 1)` and to `g(k + 1)`. These two numbers differ, because `g` never repeats (P14). A number has at most two moves, so there is no other one. Each move changes `k` by exactly 1. So the shortest way from `g(k)` to 0 takes exactly `k` moves.

The answer is the `k` with `g(k) = n`. It always exists: for `k` below `2^m`, the values `g(k)` are also below `2^m` and never repeat (P14), so they cover every number below `2^m`. To rebuild `k`, use P14 again: bit `j` of `k` is the XOR of bit `j` of `n` and all bits above it. So `k = n ^ (n >> 1) ^ (n >> 2) ^ ...` until the shifted value is 0.

**Dry run:** for `n = 6`. First, the path from 0:

| `k` | `g(k)` | Move to `g(k + 1)` |
|---|---|---|
| 0 | 000 | operation 1 |
| 1 | 001 | operation 2 |
| 2 | 011 | operation 1 |
| 3 | 010 | operation 2 |
| 4 | 110 (this is 6) | |

Then the code, which finds `k = 4` without walking:

| Round | `n` | `steps` before | `steps` after `^= n` |
|---|---|---|---|
| 1 | 110 | 000 | 110 |
| 2 | 011 | 110 | 101 |
| 3 | 001 | 101 | 100 = 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minimumOneBitOperations(int n) {
        int steps = 0;
        while (n > 0) {
            steps ^= n;  // in the end, bit j of steps is the XOR of bits j and above of the starting n
            n >>= 1;
        }
        return steps;
    }
};

int main() {
    Solution solution;
    assert(solution.minimumOneBitOperations(6) == 4);
    assert(solution.minimumOneBitOperations(3) == 2);
    assert(solution.minimumOneBitOperations(0) == 0);  // nothing to do
    assert(solution.minimumOneBitOperations(8) == 15);  // one set bit, but a long way
    assert(solution.minimumOneBitOperations(1 << 29) == (1 << 30) - 1);

    // Walk away from 0. The two operations must take turns, or you step back.
    int value = 0;
    for (int steps = 1; steps <= 1000; steps++) {
        if (steps % 2 == 1) value ^= 1;        // operation 1
        else value ^= (value & -value) << 1;   // operation 2: just above the lowest set bit
        assert(solution.minimumOneBitOperations(value) == steps);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(log n) time, one round per bit, so at most 30 rounds. O(1) space.

**Edge cases:** `n = 0` gives 0. A smaller number can need more operations: 4 needs 7, but 7 needs 5. For `n <= 10^9` every answer is below `2^30`, so it fits in an `int`.

**Follow-up:** "How many operations turn `a` into `b`?" Let `f(n)` be the answer of this problem for `n`. Both numbers are on the same path, so you need `|f(a) - f(b)|` operations. "Can you write `f` as a recursion?" Let bit `h` be the highest set bit of `n`. Then `f(n) = (2^(h+1) - 1) - f(n - 2^h)`, with `f(0) = 0`. For 6 that is `7 - f(2) = 7 - 3 = 4`. Why: the XOR formula can treat bit `h` and the other bits separately, so `f(n) = f(2^h) ^ f(n - 2^h)`. Here `f(2^h)` is all ones from bit `h` down, and XOR of a smaller number with all ones is a subtraction.

## Common pitfalls

1. **Missing parentheses.** `x & 1 == 0` means `x & (1 == 0)`, which is always 0, because `==` binds tighter than `&`. Also, `1 << n - 1` means `1 << (n - 1)`. **Fix:** write `(x & 1) == 0` and `(1 << n) - 1`.
2. **Shifting an `int` too far.** `long long mask = 1 << 40;` is wrong, because `1 << 40` is computed as an `int` first. **Fix:** `1LL << 40`.
3. **Overflow at `INT_MIN`.** `x & -x`, `abs(x)` and `x - 1` are all undefined behaviour when `x` is `INT_MIN`. **Fix:** copy into an `unsigned` and use `u & (0u - u)`.
4. **Looping on a negative number.** `while (n != 0) n >>= 1;` never ends for `n = -1` on mainstream compilers, because the sign bit is copied in. **Fix:** use an `unsigned` copy.
5. **Testing odd with `x % 2 == 1`.** For `x = -3` the remainder is `-1`. **Fix:** `(x & 1) != 0`.
6. **Wrong builtin.** `__builtin_popcount` on a `long long` drops the upper 32 bits. `__builtin_ctz(0)` and `__builtin_clz(0)` are undefined. **Fix:** use the `ll` versions and check for 0.
7. **XOR without exact counts.** "Appears **at least** twice" is not "appears twice": three copies do not cancel. **Fix:** read the counts again, and use a hash set if they are unknown.
8. **A broken submask loop.** `for (sub = mask; sub > 0; ...)` skips the empty set. `sub >= 0` never ends, because `(0 - 1) & mask` gives `mask` again. **Fix:** break after handling 0, as in section 7.

## Practice list

- [ ] [Hamming Distance](https://leetcode.com/problems/hamming-distance/) (LeetCode 461, Easy): count the bits of `a ^ b`.
- [ ] [Missing Number](https://leetcode.com/problems/missing-number/) (LeetCode 268, Easy): XOR all indices from 0 to n with all values.
- [ ] [Number Complement](https://leetcode.com/problems/number-complement/) (LeetCode 476, Easy): XOR with a mask of ones of the same length.
- [ ] [Binary Number with Alternating Bits](https://leetcode.com/problems/binary-number-with-alternating-bits/) (LeetCode 693, Easy): `n ^ (n >> 1)` must be all ones.
- [ ] [Subsets](https://leetcode.com/problems/subsets/) (LeetCode 78, Medium): one mask per subset.
- [ ] [Find The Original Array of Prefix Xor](https://leetcode.com/problems/find-the-original-array-of-prefix-xor/) (LeetCode 2433, Medium): XOR neighboring prefix values.
- [ ] [Largest Combination With Bitwise AND Greater Than Zero](https://leetcode.com/problems/largest-combination-with-bitwise-and-greater-than-zero/) (LeetCode 2275, Medium): find the fullest bit column.
- [ ] [Maximum XOR After Operations](https://leetcode.com/problems/maximum-xor-after-operations/) (LeetCode 2317, Medium): ask which columns can be made odd.
- [ ] [Maximum Length of a Concatenated String with Unique Characters](https://leetcode.com/problems/maximum-length-of-a-concatenated-string-with-unique-characters/) (LeetCode 1239, Medium): letter masks plus backtracking.
- [ ] [Can Make Palindrome from Substring](https://leetcode.com/problems/can-make-palindrome-from-substring/) (LeetCode 1177, Medium): prefix masks of letter parity.
- [ ] [Shortest Subarray With OR at Least K II](https://leetcode.com/problems/shortest-subarray-with-or-at-least-k-ii/) (LeetCode 3097, Medium): a window with one counter per bit.
- [ ] [Maximum XOR of Two Numbers in an Array](https://leetcode.com/problems/maximum-xor-of-two-numbers-in-an-array/) (LeetCode 421, Medium): decide bits from high to low.
- [ ] [Find Subarray With Bitwise OR Closest to K](https://leetcode.com/problems/find-subarray-with-bitwise-or-closest-to-k/) (LeetCode 3171, Hard): the distinct ORs at each right end.
- [ ] [Number of Valid Words for Each Puzzle](https://leetcode.com/problems/number-of-valid-words-for-each-puzzle/) (LeetCode 1178, Hard): count word masks, then try submasks of each puzzle.
- [ ] [Triples with Bitwise AND Equal To Zero](https://leetcode.com/problems/triples-with-bitwise-and-equal-to-zero/) (LeetCode 982, Hard): count the ANDs of pairs first.

## Interview questions

<details>
<summary><strong>Q1. Why does x & (x - 1) remove the lowest set bit?</strong></summary>

Subtracting 1 turns the lowest 1 into 0 and turns all the zeros below it into ones. The bits above stay the same. So the AND keeps the upper part and gives 0 from that position down. A follow-up is the power of two test: a positive number with nothing left after this step had exactly one set bit.

</details>

<details>
<summary><strong>Q2. Why does XOR find the single number, and when does it stop working?</strong></summary>

XOR can be done in any order, a value XOR itself is 0, and XOR with 0 changes nothing. So every pair disappears and the single value remains. It stops working when other values appear an odd number of times, such as three. Then I count each bit position modulo that number.

</details>

<details>
<summary><strong>Q3. How are negative integers stored, and what is special about INT_MIN?</strong></summary>

They use two's complement: to negate, flip all bits and add 1, so -1 is all ones. The highest bit has a negative weight. There is one more negative value than positive, so the negation of `INT_MIN` does not fit in an `int`. In C++ that overflow is undefined behaviour, so I switch to `unsigned` or `long long`.

</details>

<details>
<summary><strong>Q4. Why are there only about 31 distinct ORs among the subarrays that end at one index?</strong></summary>

As the left end moves back, the subarray only grows, so the OR can only turn bits on. Each new value has at least one more set bit than the one before. For non-negative `int` values there are at most 31 bits to turn on. AND works the same way in reverse, and a GCD of positive values at least halves each time it changes.

</details>

<details>
<summary><strong>Q5. Why can a prefix array answer range XOR queries but not range OR queries?</strong></summary>

XOR undoes itself, so XOR of two prefixes removes the shared front part. OR loses information: once a bit is 1, I cannot tell how many elements set it. For OR on a fixed array I can use a sparse table, or one prefix count per bit.

</details>

<details>
<summary><strong>Q6. When would you use a bitmask in place of a hash set or a bool array?</strong></summary>

When the items are few and numbered, such as 26 letters. Then the whole set fits in one integer, copying it is free of allocation, and union or intersection is one instruction. It can also be an array index or a hash key. For more items with a known limit, I use a `bitset`. When the range is huge or unknown, I use a hash set.

</details>
