# Combinatorics

> **Level:** Intermediate · **Priority:** T1 · **Time:** 240 min · **Read first:** [Modular arithmetic](03-modular-arithmetic.md), [Dynamic programming from zero](../09-dynamic-programming/01-dp-from-zero.md) · **Next:** [Matrix exponentiation](05-matrix-exponentiation.md)

Combinatorics is the art of counting things without listing them. This chapter teaches the counting rules, the famous number sequences, and how to see which one a problem needs.

## Quick revision

- **And** means multiply. **Or** (cases that cannot both happen) means add.
- A **permutation** is a selection where order matters: `n! / (n - r)!`. (`n!` is `n * (n-1) * ... * 1`, and `0! = 1`.)
- A **combination** is a selection where order does not matter: `C(n, r) = n! / (r! * (n - r)!)`.
- **Pascal's rule:** `C(n, r) = C(n-1, r-1) + C(n-1, r)`. It uses no division, so it works with any modulus.
- **Prime modulus p, with n < p:** precompute factorials and inverse factorials. Each `C(n, r)` is then O(1).
- **Stars and bars:** n identical items into k different boxes: `C(n+k-1, k-1)`. With at least one in each box: `C(n-1, k-1)`.
- **Inclusion-exclusion:** `|A or B| = |A| + |B| - |A and B|`. For more sets, the signs alternate.
- **Complement:** "at least one" is often easier as total minus "none".
- **Catalan:** 1, 1, 2, 5, 14, 42. `Cat(n) = C(2n, n) / (n+1)`. Balanced parentheses and binary tree shapes.
- **Derangements** (nothing stays in place): 1, 0, 1, 2, 9, 44. `D(n) = (n-1) * (D(n-1) + D(n-2))`.
- **Pigeonhole:** more items than boxes means some box has two items.
- **Lucas:** for a small prime p, write n and r in base p and multiply the `C` of each digit pair.
- **Multinomial:** arrangements of a word with repeats: `n! / (c1! * c2! * ...)`.
- **Linearity of expectation:** the average of a sum is the sum of the averages, even when the parts depend on each other.
- Always check a formula on n = 1, 2, 3 by hand or with brute force.

## How to recognize it

Ask these five questions. Yes to all five means you can usually multiply simple choices into a formula.

1. Does the problem ask **how many** arrangements, selections, paths or shapes exist (or which one is the k-th)?
2. Are there too many to list? "Modulo 1e9+7" and large n are the usual signs.
3. Can you build one object by a few choices, such as "pick the positions of the V letters"?
4. Is the **number** of options at each step the same, whatever you picked before?
5. Can you make sure that each object is counted exactly once (or exactly the same number of times)?

A "no" on question 4 does not always mean DP. First try to describe the objects differently, or use inclusion-exclusion or a known sequence such as Catalan. If nothing fits, use DP.

### Which selection formula

When you pick r things from n kinds, ask two questions: does **order** matter, and may you **repeat**?

| | Repeats allowed | No repeats |
|---|---|---|
| **Order matters** | `n^r` (a 4-digit PIN) | `n! / (n-r)!` (gold, silver, bronze) |
| **Order does not matter** | `C(n+r-1, r)` (r scoops from n flavors) | `C(n, r)` (a team of r people) |

### Signal table

| Words or shape in the problem | What they tell you |
|---|---|
| "how many ways to choose", "number of teams, pairs, handshakes" | `C(n, r)` |
| "arrangements", "orderings", "different strings using these letters" | Factorials, or multinomial if letters repeat |
| "paths that only go right or down", no obstacles | With d down and h right moves, choose which are down: `C(d+h, d)` |
| "sorted string", "non-decreasing array", "identical items into boxes" | Stars and bars |
| "divisible by a or b or c", "at least one of these properties" | Inclusion-exclusion |
| "balanced parentheses", "number of BST shapes", "never goes below zero", "chords that do not cross" | Catalan |
| "no one gets their own", "no element stays at its index" | Derangements |
| "prove that two must be equal", "a duplicate must exist" | Pigeonhole |
| "binomial modulo a small prime", "huge n" | Lucas theorem |
| "split n different items into k non-empty groups" | Stirling numbers, second kind |
| Different items, and "every box or color is used at least once" | Surjections |
| "permutations with k cycles" or "k visible from the left" | Stirling numbers, first kind |
| "two necklaces are the same if one is a rotation of the other" | Burnside lemma |
| "expected number of" things that happen | Linearity of expectation |
| "k-th smallest arrangement" | Count the size of each block, then skip whole blocks |

### What the limits tell you

| Limits | Likely method |
|---|---|
| n up to about 10, "return all of them" | List them with [backtracking](../06-recursion-backtracking-greedy/03-backtracking-permutations-combinations.md) |
| Up to about 20 conditions | Inclusion-exclusion over all `2^m` subsets of conditions |
| No modulus, n up to about 60 | Exact `C(n, r)` in `long long` |
| n up to a few thousand, any modulus | Pascal's triangle, O(n^2) |
| n up to about 10^7, prime modulus larger than n | Factorial tables, O(n) |
| n huge (like 10^18), small prime modulus | Lucas theorem |

### Recognize a sequence from small cases

If you cannot find the formula, count n = 0, 1, 2, 3, 4 by hand and compare.

| Values from n = 0 | Name |
|---|---|
| 1, 2, 4, 8, 16 | `2^n`: subsets |
| 0, 0, 1, 3, 6 | `C(n, 2)`: pairs |
| 1, 1, 2, 6, 24 | `n!`: permutations |
| 1, 1, 2, 5, 14, 42 | Catalan |
| 1, 0, 1, 2, 9, 44 | Derangements |
| 1, 1, 2, 5, 15, 52 | Bell: all ways to split n items into groups |
| 1, 1, 2, 3, 5, 8 | Fibonacci: [1D DP](../09-dynamic-programming/02-one-dimensional-dp.md) |

### Not this pattern if

| You see | Use instead | Why |
|---|---|---|
| "return **all** permutations or combinations" | [Backtracking](../06-recursion-backtracking-greedy/03-backtracking-permutations-combinations.md) | You must build every object, so a count does not help. |
| Paths on a grid **with obstacles** | [Grid DP](../09-dynamic-programming/03-grid-dp.md) | Blocked cells break the simple formula. |
| The options depend on the previous choice, such as "no two equal vowels in a row" with many rules | [Counting DP](../09-dynamic-programming/14-counting-and-probability-dp.md) | One product cannot describe it. A DP state remembers what matters. |
| Subsets with a given **sum** | [0/1 knapsack](../09-dynamic-programming/04-zero-one-knapsack.md) | The answer depends on the actual values, not only on how many there are. |
| Numbers up to N with a rule about their **digits** | [Digit DP](../09-dynamic-programming/13-digit-dp.md) | The upper limit N cuts the choices in an uneven way. |
| A fixed linear recurrence with n like 10^18 | [Matrix exponentiation](05-matrix-exponentiation.md) | O(n) is too slow. |
| Pairs of **equal values** in a given array | [Hashing patterns](../02-arrays-strings-hashing/04-hashing-patterns.md) | First count frequencies. Then `C(f, 2)` is only the last step. |
| A **sum** over all subarrays or subsequences | [Contribution technique](../05-core-patterns/18-contribution-technique.md) | Count how often each element appears. This uses combinatorics, but the idea comes first. |
| "pairs whose GCD is exactly k" | [GCD counting](11-gcd-counting-and-mobius.md) | The subtraction runs over multiples. |

## 1. The idea in plain English

You own 3 shirts and 2 pairs of trousers. How many outfits are there? You do not need to try them on. Each shirt goes with 2 trousers, so there are `3 * 2 = 6`.

```text
shirt 1: (1, a) (1, b)
shirt 2: (2, a) (2, b)      3 rows of 2 = 6 outfits
shirt 3: (3, a) (3, b)
```

## 2. The basic counting rules

| Rule | When | Tiny example |
|---|---|---|
| **Product** | Make choice A **and then** choice B | 3 shirts and 2 trousers: `3 * 2 = 6` |
| **Sum** | Pick case A **or** case B, never both | 3 buses or 2 trains: `3 + 2 = 5` |
| **Complement** | The opposite is easier to count | 3-bit strings with at least one 1: `8 - 1 = 7` |
| **Division** | Every object was counted exactly t times | 4 people, 12 ordered pairs, each pair twice: `12 / 2 = 6` |

## 3. Permutations and combinations

Take the letters A, B, C and pick 2.

```text
order matters,  no repeats   AB AC BA BC CA CB            6 = 3 * 2
order ignored,  no repeats   AB AC BC                     3 = 6 / 2
order matters,  repeats      AA AB AC BA BB BC CA CB CC   9 = 3^2
order ignored,  repeats      AA AB AC BB BC CC            6 = C(4, 2)
```

**Permutations.** For r places there are n options for the first, then n-1, and so on: `n * (n-1) * ... * (n-r+1) = n! / (n-r)!`.

**Combinations.** Every group of r items appears `r!` times among the permutations, once for each order. So divide:

```text
C(n, r) = n! / (r! * (n - r)!)
```

Read `C(n, r)` as "n choose r". These numbers are called **binomial coefficients**, or binomials. `C(n, r)` is 0 when `r < 0` or `r > n`. Two facts save work:

- `C(n, r) = C(n, n-r)`: choosing who is in is the same as choosing who is out.
- `C(n, 2) = n * (n-1) / 2`: the number of pairs.

To compute one exact value, do not compute `n!` first, because `21!` does not fit in `long long`. Multiply and divide in turns:

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Exact C(n, r). Safe for n <= 61. For larger n an intermediate product can overflow.
long long choose(int n, int r) {
    if (r < 0 || r > n) return 0;
    r = min(r, n - r);  // fewer steps and smaller numbers
    long long result = 1;
    for (int i = 1; i <= r; i++) {
        // Multiply first. After this line result is exactly C(n - r + i, i).
        result = result * (n - r + i) / i;
    }
    return result;
}

int main() {
    assert(choose(3, 2) == 3);
    assert(choose(5, 0) == 1 && choose(5, 5) == 1);
    assert(choose(5, 6) == 0 && choose(5, -1) == 0);
    assert(choose(52, 5) == 2598960);  // poker hands
    assert(choose(61, 30) == 232714176627630544LL);
    cout << "All tests passed\n";
}
```

To **list** them for a small input, use `next_permutation` on a sorted string, or [backtracking](../06-recursion-backtracking-greedy/03-backtracking-permutations-combinations.md).

## 4. Pascal's triangle

Row n holds `C(n, 0)` to `C(n, n)`. Each inner number is the sum of the two above it.

```text
n = 0                 1
n = 1               1   1
n = 2             1   2   1
n = 3           1   3   3   1
n = 4         1   4   6   4   1
n = 5       1   5  10  10   5   1
```

**Why the rule is true.** Choose r people from n. Look at the last person. Either she is in the team, and you choose `r-1` from the other `n-1`. Or she is out, and you choose `r` from the other `n-1`. The two cases never overlap, so you add:

```text
C(n, r) = C(n-1, r-1) + C(n-1, r)
```

| Fact | Example | Reason |
|---|---|---|
| Row n adds up to `2^n` | `1+4+6+4+1 = 16` | Every subset has exactly one size. |
| Rows are symmetric | `5, 10, 10, 5` | In and out are mirror choices. |
| **Hockey stick:** `C(r,r) + C(r+1,r) + ... + C(n,r) = C(n+1,r+1)` | `1+3+6 = 10` (r = 2, n = 4) | Group the choices of r+1 items by the largest item chosen. |
| `C(33, 16)` fits in `int`, `C(34, 17)` does not | about 1.17 and 2.33 billion | Use `long long` after row 33. Row 66 is the last that fits in `long long`. |

## 5. How to compute C(n, r)

| Method | Cost | Use it when |
|---|---|---|
| Multiply and divide (section 3) | O(r) per value | One or a few exact values, n up to 61 |
| Pascal table | O(n^2) once, then O(1) | n up to a few thousand. Any modulus. |
| Factorials and inverses ([P5](#p5-ncr-modulo-a-prime-classic-medium)) | O(n) once, then O(1) | Large n, prime modulus larger than n |
| Lucas theorem (section 11) | O(p) per base-p digit | Huge n, small prime p |

**Why you cannot just divide under a modulus.** `C(4, 2) = 24 / 4 = 6`. With modulus 7, `24` becomes `3`, and `3 / 4` is not a whole number. Instead you multiply by the **modular inverse** of 4: the number that gives 1 when multiplied by 4. Modulo 7 it is 2, because `4 * 2 = 8 = 1`. So `3 * 2 = 6`. It is correct.

For a prime p and a value a that p does not divide, **Fermat's little theorem** says the inverse is `a^(p-2) mod p`. See [modular arithmetic](03-modular-arithmetic.md).

## 6. Stars and bars

**How many ways can you give 4 identical candies to 3 children?** A child may get nothing. Draw each candy as a star, and use 2 bars to cut the row into 3 parts.

```text
**|*|*      child 1 gets 2, child 2 gets 1, child 3 gets 1
|****|      child 1 gets 0, child 2 gets 4, child 3 gets 0
```

Every row of 4 stars and 2 bars is exactly one way to share. So you only choose which 2 of the 6 places hold bars: `C(6, 2) = 15`.

With n identical items and k different boxes:

| Version | Formula | How you get it |
|---|---|---|
| Boxes may be empty | `C(n+k-1, k-1)` | n stars and k-1 bars |
| Each box gets at least 1 | `C(n-1, k-1)` | Give 1 to each box first. n-k items remain. |
| Box i gets at least `m_i` | use `n - (m_1 + ... + m_k)` as n | Hand out the minimums first. A negative n means 0 ways. |
| Total **at most** n | `C(n+k, k)` | Add one more box that holds the leftovers. |
| Each box gets at most m | inclusion-exclusion | Subtract the ways that break a limit. |

**An upper limit.** Share 5 candies among 3 children, at most 3 each. All ways: `C(7, 2) = 21`. Suppose child 1 breaks the limit. Give her 4 at once, then share the last 1 freely: `C(3, 2) = 3`. There are 3 children, so 9 bad ways. Two children cannot both get 4, because that needs 8 candies. Answer: `21 - 9 = 12`.

The same formula counts **sorted sequences**. A non-decreasing sequence of length n over k values is fixed by how many times each value appears. [P4](#p4-count-sorted-vowel-strings-leetcode-1641-medium) uses this.

## 7. Inclusion-exclusion

12 people like tea, 9 like coffee, and 4 like both. How many like at least one? `12 + 9` counts the 4 "both" people twice, so the answer is `12 + 9 - 4 = 17`.

```text
two sets:    |A or B| = |A| + |B| - |A and B|

three sets:  |A or B or C| =   |A| + |B| + |C|
                             - |A and B| - |A and C| - |B and C|
                             + |A and B and C|
```

Here `|A|` means the number of items in set A. For m sets: take every non-empty group of sets and count the items that are in **all** of them. **Add** if the group has an odd size, **subtract** if even.

Why it works: take one item that is in exactly t sets, with t at least 1. It is counted `C(t,1) - C(t,2) + C(t,3) - ...` times. That sum equals 1 for every `t >= 1`, because `(1 - 1)^t = 0`.

Use it when "in all of these sets" is easy to count but "in at least one" is hard. The cost is `2^m` terms, so m must be small, unless many terms are equal. Then group them and multiply by `C(m, i)`, as in [derangements (P7)](#p7-derangements-classic-medium).

## 8. Catalan numbers

How many balanced strings use 3 pairs of parentheses?

```text
((()))   (()())   (())()   ()(())   ()()()        5 strings
```

The counts for n = 0, 1, 2, ... are the **Catalan numbers**: 1, 1, 2, 5, 14, 42, 132, 429, 1430, 4862.

```text
Cat(n) = C(2n, n) / (n+1) = C(2n, n) - C(2n, n+1)
Cat(n) = Cat(0)*Cat(n-1) + Cat(1)*Cat(n-2) + ... + Cat(n-1)*Cat(0)      (n >= 1, Cat(0) = 1)
```

| Where they appear | What n is | The two independent parts |
|---|---|---|
| Balanced parentheses | pairs | Inside the first pair, and after it |
| Binary search tree shapes | nodes | Left subtree and right subtree |
| Full binary trees (each node has 0 or 2 children) | inner nodes (n+1 leaves) | Left subtree and right subtree |
| Handshakes across a round table with no crossing | pairs (2n people) | The two sides of person 1's handshake |
| Cutting a convex polygon into triangles | triangles (n+2 corners) | The two polygons beside one fixed side's triangle |
| Paths of n right and n up steps that never go above the diagonal | n | Before and after the first return |
| Possible pop orders of a stack when 1..n are pushed in order | n | Items popped before item 1, and after it |

The sign to look for: **one choice splits the problem into two independent smaller problems of the same kind**, with sizes that add up to n-1.

## 9. The reflection principle

This counts paths that must never cross a line. It also proves the Catalan formula.

Write `(` as a step up and `)` as a step down. A string with n of each is **bad** if the height reaches -1. Count all strings, then subtract the bad ones.

Take a bad string. Find the **first** step that reaches -1. Flip every character after it.

```text
n = 2     bad string   ) ( ( )        first reaches -1 at the first character
          flipped      ) ) ) (        1 "(" and 3 ")"
```

The new string always has `n-1` opens and `n+1` closes. In the other direction, every string with those counts ends at height -2, so it reaches -1, and the same flip turns it back. The two groups match one to one. So there are `C(2n, n+1)` bad strings:

```text
Cat(n) = C(2n, n) - C(2n, n+1)          n = 3:  20 - 15 = 5
```

**Ballot version:** with a opens and b closes, `a >= b`, never below zero: `C(a+b, b) - C(a+b, b-1)`. For a = 2, b = 1: `3 - 1 = 2`, the strings `(()` and `()(`.

## 10. The pigeonhole principle

If you put more pigeons than holes, some hole gets two pigeons. Among 13 people, two share a birth month. In general, n items in m boxes force some box to hold at least `n / m` rounded up.

It **proves that something must exist**, and often shows how to find it.

**Classic use:** in any array of n integers, some non-empty subarray (a part with no gaps) has a sum divisible by n. There are n+1 prefix sums (counting the empty one) but only n remainders. So two prefix sums share a remainder, and the part between them is divisible by n.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// For a non-empty array, returns {start, end} (both included) of a subarray
// whose sum is divisible by the array length.
pair<int, int> divisibleSubarray(const vector<int>& nums) {
    int n = nums.size();
    vector<int> firstLength(n, -1);  // shortest prefix length with each remainder
    firstLength[0] = 0;
    long long sum = 0;
    for (int i = 0; i < n; i++) {
        sum += nums[i];
        int rest = (int)((sum % n + n) % n);  // % can be negative in C++
        if (firstLength[rest] != -1) return {firstLength[rest], i};
        firstLength[rest] = i + 1;
    }
    return {-1, -1};  // never reached, by the pigeonhole principle
}

int main() {
    assert((divisibleSubarray({3, 1, 4, 2}) == pair<int, int>{0, 1}));  // 3 + 1 = 4
    assert((divisibleSubarray({7}) == pair<int, int>{0, 0}));
    assert((divisibleSubarray({1, -3, 3}) == pair<int, int>{1, 1}));    // -3
    cout << "All tests passed\n";
}
```

## 11. Lucas theorem

You need `C(12, 7)` modulo 5. Factorials fail here, because `12!` is 0 modulo 5. **Lucas theorem** says: write both numbers in base p, then multiply the small values digit by digit.

```text
12 in base 5 = (2, 2)        because 12 = 2*5 + 2
 7 in base 5 = (1, 2)        because  7 = 1*5 + 2

C(12, 7) = C(2, 1) * C(2, 2) = 2 * 1 = 2   (mod 5)        check: 792 mod 5 = 2
```

- p must be **prime**.
- If any digit of r is larger than the matching digit of n, the result is 0.
- For `p = 2`: `C(n, r)` is odd exactly when every 1 bit of r is also a 1 bit of n, that is `(n & r) == r`.

The code is in [P8](#p8-find-triangular-sum-of-an-array-leetcode-2221-medium).

## 12. Multinomial coefficients

How many different strings can you make from the letters of `AAB`? Three: `AAB`, `ABA`, `BAA`. With all letters different there would be `3! = 6`, but swapping the two A letters changes nothing, so divide by `2!`.

```text
arrangements = n! / (c1! * c2! * ... * ck!)       ci = copies of letter i

MISSISSIPPI: 11! / (1! * 4! * 4! * 2!) = 34650
```

It also equals a product of ordinary choices: pick the places for the first letter, then for the second among the rest, and so on. Use it for words with repeated letters, and for splitting people into teams of fixed sizes **with names**. If equal-sized teams have no names, also divide by the number of ways to reorder those teams.

## 13. Stirling numbers and surjections

**Second kind, `S(n, k)`:** ways to split n different items into k non-empty groups that have no names. `S(4, 2) = 7`:

```text
1|234   2|134   3|124   4|123   12|34   13|24   14|23
```

Item n is either alone in its group, or it joins one of the k groups made by the others:

```text
S(n, k) = S(n-1, k-1) + k * S(n-1, k)          S(0, 0) = 1, S(n, 0) = 0 for n >= 1
```

The sum of row n is the **Bell number**: the ways to split into any number of groups.

**Surjections.** A surjection puts n different items into k **named** boxes with no box empty. Group first, then name the groups: `k! * S(n, k)`. Inclusion-exclusion gives a direct formula, where i is the number of boxes forced to stay empty:

```text
surjections = k^n - C(k,1)*(k-1)^n + C(k,2)*(k-2)^n - ...      n = 4, k = 2:  16 - 2 = 14 = 2 * 7
```

**First kind, `c(n, k)`:** permutations of n items with exactly k cycles. (A cycle is a closed loop: item 1 goes to the place of item 3, item 3 to the place of item 1.) The rule is `c(n, k) = c(n-1, k-1) + (n-1) * c(n-1, k)`, with `c(0, 0) = 1`: item n is a cycle alone, or it is inserted right after one of the other n-1 items in its cycle. [P10](#p10-number-of-ways-to-rearrange-sticks-with-k-sticks-visible-leetcode-1866-hard) derives the same rule for visible sticks.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// S(n, k) for n <= 25 (larger values can overflow), one row at a time.
long long stirlingSecond(int n, int k) {
    if (k < 0 || k > n) return 0;
    vector<long long> row(n + 1, 0);
    row[0] = 1;  // S(0, 0)
    for (int items = 1; items <= n; items++) {
        for (int g = items; g >= 1; g--) row[g] = row[g - 1] + g * row[g];
        row[0] = 0;
    }
    return row[k];
}

// Brute force: try every way to put n items into k boxes and keep those with no empty box.
long long surjectionsByHand(int n, int k) {
    long long total = 1, count = 0;
    for (int i = 0; i < n; i++) total *= k;
    for (long long code = 0; code < total; code++) {
        int used = 0;
        long long rest = code;
        for (int i = 0; i < n; i++, rest /= k) used |= 1 << (rest % k);
        if (used == (1 << k) - 1) count++;
    }
    return count;
}

int main() {
    assert(stirlingSecond(4, 2) == 7 && stirlingSecond(4, 3) == 6);
    assert(stirlingSecond(0, 0) == 1 && stirlingSecond(5, 0) == 0);
    assert(surjectionsByHand(4, 2) == 14);
    assert(surjectionsByHand(4, 3) == 36);   // 81 - 3*16 + 3*1
    assert(surjectionsByHand(6, 3) == 6 * stirlingSecond(6, 3));
    assert(surjectionsByHand(2, 3) == 0);    // too few items
    cout << "All tests passed\n";
}
```

## 14. Burnside lemma (a short note)

Use it to count colorings when rotations or flips make two of them "the same". **The number of different colorings equals the average, over all moves, of the number of colorings that the move leaves unchanged.** The list of moves must include "do nothing", and one move followed by another must also be in the list.

Necklaces with 4 beads, 2 colors, rotation allowed:

| Rotate by | Colorings left unchanged | Why |
|---|---|---|
| 0 | 16 | Every coloring |
| 1 | 2 | All beads must match |
| 2 | 4 | Beads 0 and 2 match, beads 1 and 3 match |
| 3 | 2 | All beads must match |

Average: `(16 + 2 + 4 + 2) / 4 = 6`. For n beads and k colors, rotation by i leaves `k^gcd(i, n)` colorings unchanged, so the answer is the sum of `k^gcd(i, n)` for i = 0..n-1, divided by n. If flips are also allowed, add the flip moves to the average.

## 15. Linearity of expectation

The **expected value** is the long-run average. Linearity says `E[X + Y] = E[X] + E[Y]`, **even when X and Y depend on each other**.

n people throw their hats in a pile, and each takes one at random. How many get their own hat on average? Let `X_i` be 1 if person i does, else 0. Its average is the chance `1/n`. Add n of them: `n * 1/n = 1`. For n = 3, the six permutations have 3, 1, 1, 0, 0 and 1 matches. The total is 6, so the average is 1.

The method: **split the count into many yes or no parts, find the chance of each, and add.** Another example: in a random order of sticks, the stick at position i is visible from the left when it is the tallest of the first i, with chance `1/i`. So the expected number visible is `1 + 1/2 + ... + 1/n`. When the states form a chain that you must walk through, use [probability DP](../09-dynamic-programming/14-counting-and-probability-dp.md).

## 16. Solved problems

### P1. Pascal's Triangle ([LeetCode 118](https://leetcode.com/problems/pascals-triangle/), Easy)

**Problem:** Return the first `numRows` rows of Pascal's triangle (1 to 30 rows).

**Example:** `numRows = 4` gives `[[1], [1,1], [1,2,1], [1,3,3,1]]`.

**Pattern:** Combinatorics

**How to recognize it:** The problem names the triangle. Each row depends only on the row above.

**Key idea:** Start each row as all ones. Fill each inner place with Pascal's rule.

**Dry run:** building the last row of the example.

```text
row index 2:    1   2   1
row index 3:  1   1+2   2+1   1   =   1 3 3 1
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<vector<int>> generate(int numRows) {
        vector<vector<int>> triangle;
        for (int n = 0; n < numRows; n++) {
            vector<int> row(n + 1, 1);  // both ends stay 1
            for (int r = 1; r < n; r++) row[r] = triangle[n - 1][r - 1] + triangle[n - 1][r];
            triangle.push_back(row);
        }
        return triangle;
    }
};

int main() {
    Solution solution;
    assert((solution.generate(4) == vector<vector<int>>{{1}, {1, 1}, {1, 2, 1}, {1, 3, 3, 1}}));
    assert((solution.generate(1) == vector<vector<int>>{{1}}));
    auto big = solution.generate(30);
    assert(big.size() == 30 && big[29][14] == 77558760);  // C(29, 14)
    cout << "All tests passed\n";
}
```

**Complexity:** O(numRows^2) time and space, because the output has about `numRows^2 / 2` numbers and each takes O(1).

### P2. Pascal's Triangle II ([LeetCode 119](https://leetcode.com/problems/pascals-triangle-ii/), Easy)

**Problem:** Return only row `rowIndex` of the triangle, counting from 0 (`rowIndex` is 0 to 33).

**Example:** `rowIndex = 3` gives `[1,3,3,1]`.

**Pattern:** Combinatorics

**How to recognize it:** You need one row, and the follow-up asks for O(rowIndex) extra space. So reuse one array.

**Brute force:** Build the whole triangle as in P1. O(rowIndex^2) space.

**Key idea:** Update the row in place, **from right to left**. Then `row[r-1]` still holds the old value when you read it.

**Dry run:** `rowIndex = 4`.

| After row | Array | Updates, in order |
|---|---|---|
| 0 | `1 0 0 0 0` | start |
| 1 | `1 1 0 0 0` | r=1 |
| 2 | `1 2 1 0 0` | r=2, then r=1 |
| 3 | `1 3 3 1 0` | r=3, 2, 1 |
| 4 | `1 4 6 4 1` | r=4, 3, 2, 1 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> getRow(int rowIndex) {
        vector<int> row(rowIndex + 1, 0);
        row[0] = 1;
        for (int n = 1; n <= rowIndex; n++) {
            // Right to left: going left to right would add an already updated value.
            for (int r = n; r >= 1; r--) row[r] += row[r - 1];
        }
        return row;
    }
};

int main() {
    Solution solution;
    assert((solution.getRow(3) == vector<int>{1, 3, 3, 1}));
    assert((solution.getRow(0) == vector<int>{1}));
    vector<int> last = solution.getRow(33);
    assert(last[16] == 1166803110);  // largest value, still fits in int
    assert(accumulate(last.begin(), last.end(), 0LL) == (1LL << 33));
    cout << "All tests passed\n";
}
```

**Complexity:** O(rowIndex^2) time for the two loops. O(1) extra space besides the returned row.

**Follow-up:** "Can you do O(rowIndex) time?" Yes: `row[r] = row[r-1] * (n - r + 1) / r`, with the multiplication in `long long`.

### P3. Inclusion-exclusion: count numbers divisible by a or b (Classic, Easy)

**Problem:** Count the numbers from 1 to n that are divisible by `a` or `b`. The code accepts up to 10 divisors, each from 1 to 10^9, with n from 0 to 10^15.

**Example:** `n = 20`, divisors 4 and 6, gives `7`: 4, 6, 8, 12, 16, 18, 20.

**Pattern:** Inclusion-exclusion, Number theory

**How to recognize it:** "Divisible by a **or** b" is a union of sets. n is far too large to test every number.

**Brute force:** Test each number from 1 to n. O(n * m) for m divisors.

**Key idea:** `n / d` numbers are divisible by d. Numbers divisible by **both** a and b are the multiples of `lcm(a, b)`, the least common multiple, not of `a * b`. Each non-empty group of divisors is one term.

**Dry run:** `n = 20`.

| Group | lcm | n / lcm | Sign | Total |
|---|---|---|---|---|
| {4} | 4 | 5 | + | 5 |
| {6} | 6 | 3 | + | 8 |
| {4, 6} | 12 | 1 | - | 7 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long countDivisible(long long n, const vector<long long>& divisors) {
    int m = divisors.size();
    long long total = 0;
    for (int mask = 1; mask < (1 << m); mask++) {  // every non-empty group
        long long common = 1;                      // lcm of the group
        int size = 0;
        bool tooBig = false;
        for (int i = 0; i < m && !tooBig; i++) {
            if (!(mask >> i & 1)) continue;
            size++;
            long long part = common / gcd(common, divisors[i]);
            // Check before multiplying: an lcm above n counts nothing and could overflow.
            if (part > n / divisors[i]) tooBig = true;
            else common = part * divisors[i];
        }
        if (!tooBig) total += (size % 2 == 1 ? 1 : -1) * (n / common);
    }
    return total;
}

int main() {
    assert(countDivisible(20, {4, 6}) == 7);
    assert(countDivisible(0, {3}) == 0);
    assert(countDivisible(10, {1, 7}) == 10);
    assert(countDivisible(1000000000000000LL, {1000000000, 999999999}) == 2000000);  // huge lcm
    for (int n = 0; n <= 300; n++) {  // compare with testing every number
        long long expected = 0;
        for (int x = 1; x <= n; x++) expected += (x % 4 == 0 || x % 6 == 0 || x % 10 == 0);
        assert(countDivisible(n, {4, 6, 10}) == expected);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(2^m * m * log V) time, where V is the largest divisor: there are `2^m` groups, and each does up to m gcd calls of O(log V). O(1) extra space.

**Follow-up:** "Find the k-th such number." The count never falls as n grows, so [binary search on the answer](../04-sorting-searching/07-binary-search-on-answer.md).

### P4. Count Sorted Vowel Strings ([LeetCode 1641](https://leetcode.com/problems/count-sorted-vowel-strings/), Medium)

**Problem:** Count the strings of length n (1 to 50) made of `a e i o u`, with the letters in non-decreasing order.

**Example:** `n = 2` gives `15`: aa, ae, ..., ou, uu.

**Pattern:** Combinatorics

**How to recognize it:** "Sorted" means the order is forced. A string is fixed by **how many** of each vowel it has.

**Brute force:** Build every sorted string with backtracking. O(C(n+4, 4) * n) time.

**Key idea:** n stars (letters) go into 5 boxes (vowels). By stars and bars the answer is `C(n+4, 4)`.

**Dry run:** `n = 2`: 2 stars and 4 bars give `C(6, 4) = 15`.

```text
"ae"  =  *|*|||        "ii"  =  ||**||        "uu"  =  ||||**
```

A DP also works. Count the strings **ending** in each vowel. Each new length is a running sum, which is Pascal's triangle again:

| Length | a e i o u | Total |
|---|---|---|
| 1 | 1 1 1 1 1 | 5 |
| 2 | 1 2 3 4 5 | 15 |
| 3 | 1 3 6 10 15 | 35 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int countVowelStrings(int n) {
        long long result = 1;
        for (int i = 1; i <= 4; i++) result = result * (n + i) / i;  // now C(n + i, i)
        return (int)result;
    }
};

int byRunningSums(int n) {
    array<int, 5> ending = {1, 1, 1, 1, 1};
    for (int length = 2; length <= n; length++) partial_sum(ending.begin(), ending.end(), ending.begin());
    return accumulate(ending.begin(), ending.end(), 0);
}

int main() {
    Solution solution;
    assert(solution.countVowelStrings(1) == 5);
    assert(solution.countVowelStrings(2) == 15);
    assert(solution.countVowelStrings(33) == 66045);
    assert(solution.countVowelStrings(50) == 316251);  // C(54, 4), the largest input
    for (int n = 1; n <= 50; n++) assert(solution.countVowelStrings(n) == byRunningSums(n));
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time and space, because the loop always runs 4 times.

**Follow-up:** "k letters instead of 5?" `C(n+k-1, k-1)`.

### P5. nCr modulo a prime (Classic, Medium)

**Problem:** Answer many queries for `C(n, r)` modulo 1000000007, with n up to about 10^6.

**Example:** `C(5, 2) = 10`. `C(40, 20) = 137846528820`, which is `846527861` after the modulus.

**Pattern:** Combinatorics, Modular arithmetic

**How to recognize it:** A counting formula with many binomials, large n, and "modulo 1e9+7".

**Brute force:** A Pascal table needs about `5 * 10^11` cells for n = 10^6. Too large.

**Key idea:** Precompute `fact[i] = i!` and `invFact[i]`, the inverse of `i!`. Use Fermat once, for the largest i. Then walk down with `invFact[i-1] = invFact[i] * i`, because `1/(i-1)! = i / i!`.

**Dry run:** modulus 13, limit 5.

| i | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| fact | 1 | 1 | 2 | 6 | 11 | 3 |
| invFact (filled right to left) | 1 | 1 | 7 | 11 | 6 | 9 |

`C(5, 2) = fact[5] * invFact[2] * invFact[3] = 3 * 7 * 11 = 231 = 10 (mod 13)`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Binomials {
    long long mod;
    vector<long long> fact, invFact;

    static long long power(long long base, long long exponent, long long modulus) {
        long long result = 1;
        for (; exponent > 0; exponent /= 2) {
            if (exponent % 2 == 1) result = result * base % modulus;
            base = base * base % modulus;
        }
        return result;
    }

public:
    // The modulus must be a prime below about 3 * 10^9, and limit must be smaller than it.
    Binomials(int limit, long long modulus = 1000000007)
        : mod(modulus), fact(limit + 1, 1), invFact(limit + 1, 1) {
        for (int i = 1; i <= limit; i++) fact[i] = fact[i - 1] * i % mod;
        invFact[limit] = power(fact[limit], mod - 2, mod);  // Fermat
        for (int i = limit; i > 0; i--) invFact[i - 1] = invFact[i] * i % mod;
    }

    long long choose(int n, int r) const {  // n must not exceed limit
        if (r < 0 || r > n) return 0;
        return fact[n] * invFact[r] % mod * invFact[n - r] % mod;
    }
};

int main() {
    assert(Binomials(5, 13).choose(5, 2) == 10);
    Binomials table(100000);
    assert(table.choose(40, 20) == 846527861);
    assert(table.choose(100000, 2) == 999949972);  // 4999950000 after the modulus
    assert(table.choose(0, 0) == 1 && table.choose(5, 6) == 0 && table.choose(5, -1) == 0);
    vector<long long> row = {1};  // check against Pascal's rule
    for (int n = 0; n <= 200; n++) {
        for (int r = 0; r <= n; r++) assert(table.choose(n, r) == row[r]);
        row.push_back(0);
        for (int r = n + 1; r > 0; r--) row[r] = (row[r] + row[r - 1]) % 1000000007;
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(limit + log p) setup: two loops and one fast power. O(1) per query. O(limit) space.

**Edge cases:** `r < 0` or `r > n`; `n = 0`. If n can reach the prime p, `p!` is 0 and this method fails. Use Lucas.

### P6. Catalan numbers (Classic, Medium)

**Problem:** Count the balanced parentheses strings with n pairs (n from 0 to 1000), modulo 1000000007.

**Example:** `n = 3` gives `5`.

**Pattern:** Counting DP, Combinatorics

**How to recognize it:** "Balanced" means a running count that never goes below zero and ends at zero. The string also splits into two smaller balanced strings.

**Brute force:** Check all `2^(2n)` strings. O(4^n * n).

**Key idea:** The first `(` matches exactly one `)`. So every non-empty string is `(A)B` in one way. If A has i pairs, B has `n-1-i`. Multiply their counts, and add over all i.

**Dry run:**

| n | Sum of Cat(i) * Cat(n-1-i) | Cat(n) |
|---|---|---|
| 0 | empty string | 1 |
| 1 | 1*1 | 1 |
| 2 | 1*1 + 1*1 | 2 |
| 3 | 1*2 + 1*1 + 2*1 | 5 |
| 4 | 1*5 + 1*2 + 2*1 + 5*1 | 14 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

const long long MOD = 1000000007;

long long catalanByDp(int n) {  // no division, so it works with any modulus
    vector<long long> cat(n + 1, 0);
    cat[0] = 1;
    for (int size = 1; size <= n; size++)
        for (int i = 0; i < size; i++) cat[size] = (cat[size] + cat[i] * cat[size - 1 - i]) % MOD;
    return cat[n];
}

long long inverse(long long value) {  // Fermat, MOD is prime
    long long result = 1;
    for (long long e = MOD - 2; e > 0; e /= 2, value = value * value % MOD)
        if (e % 2 == 1) result = result * value % MOD;
    return result;
}

long long catalanByRatio(int n) {  // Cat(k+1) = Cat(k) * 2(2k+1) / (k+2)
    long long result = 1;
    for (int k = 0; k < n; k++) result = result * 2 * (2 * k + 1) % MOD * inverse(k + 2) % MOD;
    return result;
}

int countByHand(int n) {  // bit 1 means "(", bit 0 means ")"
    int count = 0;
    for (int mask = 0; mask < (1 << (2 * n)); mask++) {
        int height = 0;
        for (int i = 0; i < 2 * n && height >= 0; i++) height += (mask >> i & 1) ? 1 : -1;
        count += (height == 0);
    }
    return count;
}

int main() {
    assert(catalanByDp(3) == 5);
    assert(catalanByDp(0) == 1);
    assert(catalanByDp(10) == 16796);
    assert(catalanByDp(19) == 767263183);  // 1767263190 after the modulus
    for (int n = 0; n <= 8; n++) assert(catalanByDp(n) == countByHand(n));
    for (int n = 0; n <= 200; n++) assert(catalanByDp(n) == catalanByRatio(n));
    cout << "All tests passed\n";
}
```

**Complexity:** the DP is O(n^2) time and O(n) space. The ratio form is O(n log p) time and O(1) space, because each step finds one inverse.

**Follow-up:** "Print all the strings." That needs backtracking: [Generate Parentheses](https://leetcode.com/problems/generate-parentheses/).

### P7. Derangements (Classic, Medium)

**Problem:** n people each bring one gift. Count the ways to hand them out so that nobody gets their own, modulo 1000000007 (n from 0 to 10^6).

**Example:** `n = 3` gives `2`. Persons 1, 2, 3 can receive gifts `2, 3, 1` or `3, 1, 2`.

**Pattern:** Counting DP, Inclusion-exclusion

**How to recognize it:** "Nobody gets their own", "no element stays at its index": a permutation with one forbidden place for each item.

**Brute force:** Check all `n!` permutations. O(n! * n).

**Key idea:** Item 1 goes to some other place k. There are `n-1` choices for k. Now look at item k:

- It goes to place 1. Items 1 and k have swapped. The other `n-2` items form a smaller derangement.
- It does not go to place 1. Treat place 1 as the forbidden place of item k. Now `n-1` items each have one forbidden place: `D(n-1)`.

So `D(n) = (n-1) * (D(n-1) + D(n-2))`, with `D(0) = 1` and `D(1) = 0`.

**Dry run:**

| n | Calculation | D(n) |
|---|---|---|
| 2 | 1 * (0 + 1) | 1 |
| 3 | 2 * (1 + 0) | 2 |
| 4 | 3 * (2 + 1) | 9 |
| 5 | 4 * (9 + 2) | 44 |

Inclusion-exclusion gives the same. Force i chosen items to stay: `C(n, i) * (n-i)!` ways. For n = 4: `24 - 24 + 12 - 4 + 1 = 9`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long derangements(int n) {
    const long long MOD = 1000000007;
    if (n == 0) return 1;                // the empty arrangement
    long long twoBack = 1, oneBack = 0;  // D(0), D(1)
    for (int i = 2; i <= n; i++) {
        long long current = (i - 1) * (oneBack + twoBack) % MOD;
        twoBack = oneBack;
        oneBack = current;
    }
    return oneBack;
}

int countByHand(int n) {
    vector<int> order(n);
    iota(order.begin(), order.end(), 0);
    int count = 0;
    do {
        bool good = true;
        for (int i = 0; i < n; i++) good = good && order[i] != i;
        count += good;
    } while (next_permutation(order.begin(), order.end()));
    return count;
}

int main() {
    assert(derangements(3) == 2 && derangements(5) == 44);
    assert(derangements(0) == 1 && derangements(1) == 0);
    assert(derangements(10) == 1334961);
    assert(derangements(13) == 290792918);  // 2290792932 after the modulus
    for (int n = 0; n <= 8; n++) assert(derangements(n) == countByHand(n));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time with one loop, O(1) space because only two earlier values are kept.

**Follow-up:** "Exactly k people get their own gift?" Choose them, then derange the rest: `C(n, k) * D(n-k)`.

### P8. Find Triangular Sum of an Array ([LeetCode 2221](https://leetcode.com/problems/find-triangular-sum-of-an-array/), Medium)

**Problem:** Replace an array of digits by the sums of neighbors modulo 10, again and again, until one digit is left. Return it (length 1 to 1000).

**Example:** `[1,2,3,4,5]` becomes `[3,5,7,9]`, `[8,2,6]`, `[0,8]`, then `8`.

**Pattern:** Combinatorics, Array simulation

**How to recognize it:** Adding neighbors again and again is Pascal's triangle upside down. `nums[i]` reaches the bottom by `C(n-1, i)` different routes.

**Brute force:** Simulate the rows. O(n^2) time, O(1) extra space in place. It passes here. The method below still works for n = 100000.

**Key idea:** The answer is the sum of `C(n-1, i) * nums[i]`, modulo 10. But 10 is not prime, so inverses can fail. Use **Lucas theorem** modulo 2 and modulo 5. If the weight is `a` modulo 2 and `b` modulo 5, then modulo 10 it is `(5a + 6b) % 10`. Check: 5 is odd and divisible by 5, and 6 is even and leaves 1 modulo 5.

**Dry run:** `[1,2,3,4,5]`, so the weights are row 4.

| i | C(4, i) | mod 2 | mod 5 | (5a + 6b) % 10 | weight * nums[i] |
|---|---|---|---|---|---|
| 0 | 1 | 1 | 1 | 1 | 1 |
| 1 | 4 | 0 | 4 | 4 | 8 |
| 2 | 6 | 0 | 1 | 6 | 18 |
| 3 | 4 | 0 | 4 | 4 | 16 |
| 4 | 1 | 1 | 1 | 1 | 5 |

The sum is 48, so the digit is 8.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// C(n, r) mod p for a small prime p (here 2 or 5) and 0 <= r <= n.
int lucas(int n, int r, int p) {
    int result = 1;
    while (r > 0) {  // when r runs out, every factor left is C(digit, 0) = 1
        int a = n % p, b = r % p;
        if (b > a) return 0;
        int small = 1;
        for (int i = 1; i <= b; i++) small = small * (a - b + i) / i;  // exact C(a, b)
        result = result * small % p;
        n /= p;
        r /= p;
    }
    return result;
}

class Solution {
public:
    int triangularSum(vector<int>& nums) {
        int last = nums.size() - 1, total = 0;
        for (int i = 0; i <= last; i++) {
            int weight = (5 * lucas(last, i, 2) + 6 * lucas(last, i, 5)) % 10;
            total = (total + weight * nums[i]) % 10;
        }
        return total;
    }
};

int main() {
    Solution solution;
    vector<int> example = {1, 2, 3, 4, 5}, one = {5}, zeroWeight = {0, 0, 7, 0, 0, 0};
    assert(solution.triangularSum(example) == 8);
    assert(solution.triangularSum(one) == 5);
    assert(solution.triangularSum(zeroWeight) == 0);  // C(5, 2) = 10
    assert(lucas(12, 7, 5) == 2);
    mt19937 random(7);  // compare with plain simulation
    for (int length = 1; length <= 200; length++) {
        vector<int> nums(length);
        for (int& x : nums) x = random() % 10;
        vector<int> row = nums;
        for (int size = length - 1; size > 0; size--)
            for (int i = 0; i < size; i++) row[i] = (row[i] + row[i + 1]) % 10;
        assert(solution.triangularSum(nums) == row[0]);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time, because each of the n weights takes one step per digit of n in base 2 and base 5, and each step does a constant amount of work. O(1) extra space.

### P9. Kth Smallest Instructions ([LeetCode 1643](https://leetcode.com/problems/kth-smallest-instructions/), Hard)

**Problem:** To reach `destination = [row, column]` you move `H` (right) `column` times and `V` (down) `row` times. Return the k-th smallest such string in dictionary order, counting from 1. Both values are 1 to 15, and k is valid.

**Example:** `destination = [2,3]`, `k = 5` gives `"HVHVH"`. The first five are HHHVV, HHVHV, HHVVH, HVHHV, HVHVH.

**Pattern:** K-th by counting, Combinatorics

**How to recognize it:** "k-th smallest" in a huge set (up to `C(30, 15)`, about 155 million), and the number of strings with a given start is a binomial.

**Brute force:** Call `next_permutation` k-1 times. O(k * (row + column)).

**Key idea:** All strings starting with `H` come before all strings starting with `V`. With h letters H and v letters V left, `C(h-1+v, v)` strings start with `H`. If k is within that block, write `H`. Otherwise skip the block: subtract it from k and write `V`.

**Dry run:** `[2,3]`, `k = 5`.

| V left, H left | Strings starting with H | k | Write |
|---|---|---|---|
| 2, 3 | C(4, 2) = 6 | 5 | H, since 5 <= 6 |
| 2, 2 | C(3, 2) = 3 | 5 | V, then k = 2 |
| 1, 2 | C(2, 1) = 2 | 2 | H |
| 1, 1 | C(1, 1) = 1 | 2 | V, then k = 1 |
| 0, 1 | C(0, 0) = 1 | 1 | H |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    string kthSmallestPath(vector<int>& destination, int k) {
        int down = destination[0], right = destination[1];
        int length = down + right;
        vector<vector<int>> c(length + 1, vector<int>(length + 1, 0));
        for (int n = 0; n <= length; n++) {
            c[n][0] = 1;
            for (int r = 1; r <= n; r++) c[n][r] = c[n - 1][r - 1] + c[n - 1][r];
        }
        string path;
        while (down + right > 0) {
            if (right > 0) {
                int startingWithH = c[down + right - 1][down];
                if (k <= startingWithH) {
                    path += 'H';
                    right--;
                    continue;
                }
                k -= startingWithH;  // skip that whole block
            }
            path += 'V';
            down--;
        }
        return path;
    }
};

int main() {
    Solution solution;
    vector<int> small = {2, 3}, tiny = {1, 1}, large = {15, 15};
    assert(solution.kthSmallestPath(small, 5) == "HVHVH");
    assert(solution.kthSmallestPath(tiny, 2) == "VH");
    assert(solution.kthSmallestPath(large, 155117520) == string(15, 'V') + string(15, 'H'));  // last
    vector<int> medium = {3, 4};
    string expected = "HHHHVVV";
    int k = 1;
    do {
        assert(solution.kthSmallestPath(medium, k++) == expected);
    } while (next_permutation(expected.begin(), expected.end()));
    assert(k == 36);  // C(7, 3) = 35 strings
    cout << "All tests passed\n";
}
```

**Complexity:** O((row + column)^2) time and space for the table. The walk itself is O(row + column).

**Follow-up:** "Given a string, find its rank." Walk it the same way. Each time you see `V` while `H` letters remain, add the size of the skipped `H` block. The rank is that sum plus 1.

### P10. Number of Ways to Rearrange Sticks With K Sticks Visible ([LeetCode 1866](https://leetcode.com/problems/number-of-ways-to-rearrange-sticks-with-k-sticks-visible/), Hard)

**Problem:** Sticks have lengths 1 to n. A stick is visible from the left if no longer stick is before it. Count the orders with exactly k visible sticks, modulo 1000000007 (1 <= k <= n <= 1000).

**Example:** `n = 3, k = 2` gives `3`: `[1,3,2]`, `[2,1,3]`, `[2,3,1]`.

**Pattern:** Counting DP, Combinatorics

**How to recognize it:** Count permutations with exactly k "new maximums", and n, k up to 1000 allow an O(n * k) table.

**Brute force:** Try all `n!` orders. O(n! * n).

**Key idea:** Think about the **shortest** stick. It hides nothing, so removing it changes no other stick. Build orders of n sticks by inserting it into an order of the other `n-1`:

- At the front: it is visible. 1 way.
- In any of the other `n-1` places: it is hidden. `n-1` ways.

```text
ways(n, k) = ways(n-1, k-1) + (n-1) * ways(n-1, k)
```

These are the Stirling numbers of the first kind.

**Dry run:**

| n | k=0 | k=1 | k=2 | k=3 | k=4 |
|---|---|---|---|---|---|
| 0 | 1 | 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 | 0 | 0 |
| 2 | 0 | 1 | 1 | 0 | 0 |
| 3 | 0 | 2 | 3 | 1 | 0 |
| 4 | 0 | 6 | 11 | 6 | 1 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int rearrangeSticks(int n, int k) {
        const long long MOD = 1000000007;
        vector<long long> ways(k + 1, 0);
        ways[0] = 1;
        for (int sticks = 1; sticks <= n; sticks++) {
            // Right to left, so that ways[j - 1] still belongs to the previous row.
            for (int j = k; j >= 1; j--) ways[j] = (ways[j - 1] + (sticks - 1) * ways[j]) % MOD;
            ways[0] = 0;  // at least one stick is always visible
        }
        return ways[k];
    }
};

int main() {
    Solution solution;
    assert(solution.rearrangeSticks(3, 2) == 3);
    assert(solution.rearrangeSticks(1, 1) == 1 && solution.rearrangeSticks(5, 5) == 1);
    assert(solution.rearrangeSticks(20, 11) == 647427950);  // needs the modulus
    for (int n = 1; n <= 7; n++) {
        vector<int> order(n), count(n + 1, 0);
        iota(order.begin(), order.end(), 1);
        do {
            int tallest = 0, visible = 0;
            for (int length : order)
                if (length > tallest) tallest = length, visible++;
            count[visible]++;
        } while (next_permutation(order.begin(), order.end()));
        for (int k = 1; k <= n; k++) assert(solution.rearrangeSticks(n, k) == count[k]);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * k) time for the two loops, O(k) space for one row.

**Follow-up:** "Exactly L visible from the left and R from the right?" The tallest stick is visible from both sides. The others form `L+R-2` blocks, each led by a visible stick. Choose which blocks go left: `ways(n-1, L+R-2) * C(L+R-2, L-1)`.

### P11. Number of Ways to Reorder Array to Get Same BST ([LeetCode 1569](https://leetcode.com/problems/number-of-ways-to-reorder-array-to-get-same-bst/), Hard)

**Problem:** `nums` is a permutation of 1 to n (n up to 1000), inserted in order into an empty [binary search tree](../07-trees/06-bst-from-zero.md). Count the **other** orders that build the same tree, modulo 1000000007.

**Example:** `[3,4,5,1,2]` gives `5`. One of them is `[3,1,2,4,5]`.

**Pattern:** Combinatorics, Divide and conquer

**How to recognize it:** "How many orders give the same tree." The root must come first. The left and right subtrees never compare with each other, so their orders mix freely.

**Brute force:** Build a tree for all `n!` orders. O(n! * n^2) in the worst case.

**Key idea:** With L values on the left and R on the right, choose which of the `L+R` later positions belong to the left: `C(L+R, L)`. Each side keeps its own valid orders:

```text
f(tree) = C(L+R, L) * f(left) * f(right)          answer = f(whole tree) - 1
```

**Dry run:** `[3,4,5,1,2]`, from the bottom up.

| Sublist | Root | Left | Right | f |
|---|---|---|---|---|
| `[4,5]` | 4 | `[]` | `[5]` | C(1, 0) * 1 * 1 = 1 |
| `[1,2]` | 1 | `[]` | `[2]` | C(1, 0) * 1 * 1 = 1 |
| `[3,4,5,1,2]` | 3 | `[1,2]` | `[4,5]` | C(4, 2) * 1 * 1 = 6 |

The answer is `6 - 1 = 5`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    static const long long MOD = 1000000007;

    long long count(const vector<int>& order, const vector<vector<long long>>& c) {
        if (order.size() <= 1) return 1;
        vector<int> smaller, larger;  // each keeps the original relative order
        for (int i = 1; i < (int)order.size(); i++)
            (order[i] < order[0] ? smaller : larger).push_back(order[i]);
        long long ways = c[order.size() - 1][smaller.size()];
        ways = ways * count(smaller, c) % MOD;
        return ways * count(larger, c) % MOD;
    }

public:
    int numOfWays(vector<int>& nums) {
        int n = nums.size();
        vector<vector<long long>> c(n, vector<long long>(n, 0));
        for (int i = 0; i < n; i++) {
            c[i][0] = 1;
            for (int j = 1; j <= i; j++) c[i][j] = (c[i - 1][j - 1] + c[i - 1][j]) % MOD;
        }
        return (int)((count(nums, c) - 1 + MOD) % MOD);  // + MOD: the count may be 0 after %
    }
};

// Brute-force helper: the left and right child of every value after inserting in order.
vector<int> shapeOf(const vector<int>& order) {
    vector<int> child(2 * (order.size() + 1), 0);
    for (int i = 1; i < (int)order.size(); i++) {
        int node = order[0];
        while (true) {
            int& next = child[2 * node + (order[i] > node)];
            if (next == 0) {
                next = order[i];
                break;
            }
            node = next;
        }
    }
    child.push_back(order[0]);  // the root is part of the shape
    return child;
}

int main() {
    Solution solution;
    vector<int> example = {3, 4, 5, 1, 2}, chain = {1, 2, 3}, one = {1};
    vector<int> full = {4, 2, 6, 1, 3, 5, 7};
    assert(solution.numOfWays(example) == 5);
    assert(solution.numOfWays(chain) == 0 && solution.numOfWays(one) == 0);
    assert(solution.numOfWays(full) == 79);  // C(6, 3) * 2 * 2 - 1
    for (int n = 1; n <= 6; n++) {
        vector<int> order(n);
        iota(order.begin(), order.end(), 1);
        map<vector<int>, int> sameShape;
        do sameShape[shapeOf(order)]++;
        while (next_permutation(order.begin(), order.end()));
        do assert(solution.numOfWays(order) == sameShape[shapeOf(order)] - 1);
        while (next_permutation(order.begin(), order.end()));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time: the table has `n^2 / 2` entries, and each recursive call scans its own sublist, whose sizes add up to O(n^2) for a chain. O(n^2) space for the table and the sublists, plus O(n) recursion depth.

**Edge cases:** one element or sorted input. Only one order works, so the answer is 0.

**Follow-up:** "Count the orders for any rooted tree where a parent comes first." That is `n!` divided by the product of all subtree sizes, as in [LeetCode 1916](https://leetcode.com/problems/count-ways-to-build-rooms-in-an-ant-colony/).

## Common pitfalls

1. **Factorials overflow early.** `13!` does not fit in `int`, and `21!` does not fit in `long long`. Keep products modulo p, or use the loop of section 3.
2. **Dividing under a modulus.** `fact[n] / fact[r] % MOD` is wrong. Multiply by the inverse.
3. **Wrong order in exact C(n, r).** `result * ((n - r + i) / i)` throws away remainders. Write `result * (n - r + i) / i`.
4. **Fermat in the wrong place.** It needs a prime modulus, and a value that the prime does not divide. For `n >= p` use Lucas. For a composite modulus use a Pascal table.
5. **Missing range checks.** `C(n, r)` is 0 for `r < 0` or `r > n`. Without the check you read outside the array.
6. **Counting an unordered thing in order.** Two teams of 2 from 4 people: `C(4,2) * C(2,2) = 6` counts "team 1, team 2". Without team names the answer is 3.
7. **Stars and bars on different items.** It is only for identical items. n **different** balls into k boxes give `k^n`.
8. **Negative results after subtraction.** In inclusion-exclusion write `(a - b + MOD) % MOD`.

## Practice list

- [ ] [Number of Good Pairs](https://leetcode.com/problems/number-of-good-pairs/) (LeetCode 1512, Easy): add `C(f, 2)` for each value that appears f times.
- [ ] [Sum of All Subset XOR Totals](https://leetcode.com/problems/sum-of-all-subset-xor-totals/) (LeetCode 1863, Easy): a bit present in any number is set in half of the subsets.
- [ ] [Unique Paths](https://leetcode.com/problems/unique-paths/) (LeetCode 62, Medium): solve it with one binomial.
- [ ] [Unique Binary Search Trees](https://leetcode.com/problems/unique-binary-search-trees/) (LeetCode 96, Medium): Catalan.
- [ ] [Distribute Candies Among Children II](https://leetcode.com/problems/distribute-candies-among-children-ii/) (LeetCode 2929, Medium): stars and bars minus the broken limits.
- [ ] [Ugly Number III](https://leetcode.com/problems/ugly-number-iii/) (LeetCode 1201, Medium): inclusion-exclusion inside a binary search.
- [ ] [Handshakes That Don't Cross](https://leetcode.com/problems/handshakes-that-dont-cross/) (LeetCode 1259, Hard, Premium): Catalan of half the people.
- [ ] [Count All Valid Pickup and Delivery Options](https://leetcode.com/problems/count-all-valid-pickup-and-delivery-options/) (LeetCode 1359, Hard): insert one pair at a time.
- [ ] [Count Anagrams](https://leetcode.com/problems/count-anagrams/) (LeetCode 2514, Hard): one multinomial per word.
- [ ] [Count the Number of Arrays with K Matching Adjacent Elements](https://leetcode.com/problems/count-the-number-of-arrays-with-k-matching-adjacent-elements/) (LeetCode 3405, Hard): choose which neighbor pairs match.
- [ ] [Minimum Number of Operations to Make String Sorted](https://leetcode.com/problems/minimum-number-of-operations-to-make-string-sorted/) (LeetCode 1830, Hard): the rank of a string with repeated letters.
- [ ] [Number of Music Playlists](https://leetcode.com/problems/number-of-music-playlists/) (LeetCode 920, Hard): DP on length and number of different songs.
- [ ] [Check If Digits Are Equal in String After Operations II](https://leetcode.com/problems/check-if-digits-are-equal-in-string-after-operations-ii/) (LeetCode 3463, Hard): P8 on two shifted ranges.

## Interview questions

<details>
<summary><strong>Q1. How do you compute C(n, r) modulo 1000000007 for many queries?</strong></summary>

I precompute factorials up to the largest n. The modulus is prime, so I find the inverse of the last factorial with Fermat's little theorem, and get the other inverse factorials by walking down. Setup is O(n + log p), and each query is two multiplications. If the modulus were not prime, I would use Pascal's triangle for small n.

</details>

<details>
<summary><strong>Q2. Why do parentheses and binary search trees have the same count?</strong></summary>

Both split in the same way. A balanced string is "(A)B", where the pairs in A and B add up to n-1. A tree is a root with two subtrees whose sizes add up to n-1. The same recurrence with the same start value gives the same numbers, the Catalan numbers.

</details>

<details>
<summary><strong>Q3. Explain stars and bars. What changes if every box needs at least one item?</strong></summary>

I write n identical items as stars and separate k boxes with k-1 bars. Each arrangement is one distribution, so there are C(n+k-1, k-1). If every box needs one, I hand those out first, and the answer becomes C(n-1, k-1) for n at least k. Upper limits need inclusion-exclusion.

</details>

<details>
<summary><strong>Q4. How do you find the k-th smallest arrangement without listing them?</strong></summary>

I build it one character at a time. For each candidate character, smallest first, I count how many arrangements start that way. If k is larger than that count, I subtract it and try the next character. Otherwise I fix the character and continue.

</details>
