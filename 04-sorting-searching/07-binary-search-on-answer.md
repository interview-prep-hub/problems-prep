# Binary Search on the Answer

> **Level:** Intermediate · **Priority:** T1 · **Time:** 300 min · **Read first:** [Binary search basics](06-binary-search-basics.md) · **Next:** [Other searching algorithms](08-other-searches.md)

Some problems ask for the smallest or largest number that "works". This chapter teaches you to guess that number, test the guess, and throw away half of all guesses each time. It turns many hard-looking problems into one short loop and one simple check.

## Quick revision

- **Binary search on the answer** searches a range of possible answers, not the positions of an array.
- You need three things: a range `[lo, hi]` that holds the answer, a check `can(x)`, and monotonic answers.
- **Monotonic** here means the checks look like `no no no yes yes yes` (or the reverse) as x grows. They flip at most once.
- **Smallest x that works:** `mid = lo + (hi - lo) / 2`. If `can(mid)`, then `hi = mid`, else `lo = mid + 1`.
- **Largest x that works:** `mid = lo + (hi - lo + 1) / 2`. If `can(mid)`, then `lo = mid`, else `hi = mid - 1`.
- Both loops are `while (lo < hi)`, and the answer is `lo`.
- **Minimize the maximum:** ask "can every part stay **at most** x?" and find the smallest such x.
- **Maximize the minimum:** ask "can every part be **at least** x?" and find the largest such x.
- `can(x)` is usually one pass: add up a cost, or place things greedily.
- **k-th smallest:** find the smallest x with `count(x) >= k`, where `count(x)` is the number of values `<= x`. Use `>=`, never `==`.
- **Floating point:** keep `lo = mid` or `hi = mid`, and run a fixed number of rounds, such as 100.
- Total cost is (cost of one check) times log2(`hi - lo`). A range of 10^9 needs about 30 checks.
- Round up for positive a and x with `(a - 1) / x + 1`.
- Sums inside `can(x)` often pass 2 billion. Use `long long`.

## How to recognize it

Ask these questions. If all answers are yes, binary search on the answer.

1. Does the problem ask for **one number**: a smallest speed, size, time or limit, a largest distance or share, or a k-th smallest value?
2. If someone **gives you** a candidate x, can you check it quickly, usually in O(n) or O(n log n)?
3. If x works, does every larger x also work? (Or does every smaller x work?)
4. Can you name a range `[lo, hi]` that must contain the answer?

A good test is to say this sentence: "Finding the best value is hard, but **checking** a given value is easy."

| Words in the problem | What they tell you |
|---|---|
| "minimum speed / capacity / size such that you finish within h" | Smallest x that works. Check: cost at x is at most h |
| "minimum time / day when at least k things are done" | Smallest x that works. Check: output at x is at least k |
| "minimize the maximum", "minimize the largest sum" | Smallest cap x that you can respect |
| "maximize the minimum", "as far apart as possible" | Largest floor x that you can guarantee |
| "maximum amount each of k people can get" | Largest share x that still serves k people |
| "k-th smallest" among all pairs, products or cells | Too many values to list. Count the values `<= x` |
| "answers within 10^-6 are accepted" | Often a binary search on a real number |
| Values up to 10^9 or 10^14, but n only about 10^5 | A loop over all answers is too slow. A loop over log(answers) is fine |
| "it is guaranteed that an answer exists" with a threshold | The largest x worth trying always passes. That is your `hi` |

See [constraints tell you the algorithm](../01-pattern-recognition/02-constraints-tell-you-the-algorithm.md) for more on reading limits.

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| A sorted array is given and you look for a value or a position | [Binary search basics](06-binary-search-basics.md) | You search indexes. There is no check function to invent. |
| The checks look like `no yes no yes` | Another idea, often [DP](../09-dynamic-programming/01-dp-from-zero.md) | Halving is only safe when the answers flip once. "Exactly k" rules often fail this way. |
| A cost goes down, then up, and you want the bottom | [Ternary search](08-other-searches.md) | The cost is not a yes or no line. |
| Split into groups and minimize the **sum** of group costs | [Dynamic programming](../09-dynamic-programming/01-dp-from-zero.md) | A limit on the total does not tell you where to cut. A limit on **each** group does. |
| Longest or shortest subarray (a part with no gaps), such as a sum limit on positive numbers | [Variable sliding window](../05-core-patterns/05-sliding-window-variable.md) | When growing a window can only push the rule one way, a window solves it in O(n). Searching the length adds a log factor. |
| The k-th smallest and k is small | [Heaps](../05-core-patterns/14-top-k-and-heaps.md) or [k-way merge](../05-core-patterns/16-k-way-merge.md) | Taking k items one by one is simple and fast. |
| The k-th smallest of one unsorted array | [Quickselect](03-quick-sort-and-quickselect.md) | The values are already listed. |
| "Minimize the largest edge on a path" in a graph | A small change to [Dijkstra](../08-graphs/08-dijkstra.md) solves it directly | No guessing is needed. Binary search plus BFS also works, in O((V + E) log W) time for V nodes, E edges and largest weight W. |
| Minimize the maximum, but any item may go to any group, n is about 15 | [Bitmask DP](../09-dynamic-programming/12-bitmask-dp.md) | You may still search the answer, but the check itself needs a search. |

## 1. The idea in plain English

You must fill a 23 litre tank with a jug. You have time for **at most 5 trips**. A small jug is easy to carry. What is the smallest jug size, in whole litres, that is enough?

You do not need a clever formula. Take any size and count the trips.

| Jug size | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| Trips | 23 | 12 | 8 | 6 | 5 | 4 | 4 | 3 |
| At most 5 trips? | no | no | no | no | **yes** | yes | yes | yes |

Look at the last row. It is all `no`, then all `yes`. This must happen, because a bigger jug never needs more trips. The answer is the **first yes**: size 5.

```text
size:    1    2    3    4    5    6    7    8   ...  23
check:   no   no   no   no   yes  yes  yes  yes ...  yes
                             ^
                             the answer is this border
```

Sizes go up to 23. Instead of trying them one by one, try the middle:

| Step | lo | hi | mid | Trips | At most 5? | What you learn |
|---|---|---|---|---|---|---|
| 1 | 1 | 23 | 12 | 2 | yes | The answer is 12 or less |
| 2 | 1 | 12 | 6 | 4 | yes | The answer is 6 or less |
| 3 | 1 | 6 | 3 | 8 | no | The answer is 4 or more |
| 4 | 4 | 6 | 5 | 5 | yes | The answer is 5 or less |
| 5 | 4 | 5 | 4 | 6 | no | The answer is 5 or more |

Now `lo = hi = 5`. Five checks were enough.

This is the whole technique. The "array" you search is the list of possible answers. You never build it. You compute one entry only when you look at it.

## 2. The two templates

You need two loops: one for the **first yes** and one for the **last yes**.

```text
first yes (smallest x that works):   no  no  no  YES yes yes
last yes  (largest x that works):    yes yes YES no  no  no
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Smallest x in [lo, hi] with can(x) true. Returns hi if nothing below hi works.
template <typename Check>
long long firstTrue(long long lo, long long hi, Check can) {
    while (lo < hi) {
        long long mid = lo + (hi - lo) / 2;      // rounds down, so mid < hi
        if (can(mid)) hi = mid;                  // mid works, so it may be the answer
        else lo = mid + 1;                       // mid and everything below it fail
    }
    return lo;
}

// Largest x in [lo, hi] with can(x) true. Returns lo if nothing above lo works.
template <typename Check>
long long lastTrue(long long lo, long long hi, Check can) {
    while (lo < hi) {
        long long mid = lo + (hi - lo + 1) / 2;  // rounds up, so mid > lo
        if (can(mid)) lo = mid;                  // mid works, so it may be the answer
        else hi = mid - 1;                       // mid and everything above it fail
    }
    return lo;
}

int main() {
    // smallest jug that fills 23 litres in at most 5 trips
    assert(firstTrue(1, 23, [](long long size) { return (23 - 1) / size + 1 <= 5; }) == 5);
    // largest jug that can be filled completely at least 5 times from 23 litres
    assert(lastTrue(0, 23, [](long long size) { return 23 / size >= 5; }) == 4);
    // nothing works: the loop returns the far end, so pass one value past the real range
    assert(firstTrue(1, 11, [](long long x) { return x > 100; }) == 11);
    assert(lastTrue(0, 10, [](long long x) { return x < 0; }) == 0);
    cout << "All tests passed\n";
}
```

**Why `firstTrue` is correct.** One statement stays true the whole time: the answer is inside `[lo, hi]`. If `can(mid)` is true, the first yes is at `mid` or before it, so `hi = mid` keeps it inside. If `can(mid)` is false, then everything up to `mid` is false, so the first yes is after `mid`. The range shrinks in every round, so the loop ends with one value. `lastTrue` is the mirror image.

**Why the two `mid` formulas differ.** Say `lo = 3` and `hi = 4` in `lastTrue`. Rounding down gives `mid = 3`. If `can(3)` is true, you set `lo = 3`, nothing changes, and the loop runs forever. Rounding up gives `mid = 4`, so the range always shrinks.

**A useful detail.** `firstTrue` never calls `can(hi)`, and `lastTrue` never calls `can(lo)`. So `lo = 0` is safe in the second test above, although `23 / 0` would crash.

## 3. A first example: the integer N-th root

**What it is.** Given `0 <= x <= 10^18` and `n >= 1`, find the largest whole number r with r^n <= x. For `x = 30` and `n = 3` the answer is `3`, because 3^3 = 27 and 4^3 = 64.

**When it applies.** There is no array at all. You only know that if `r^n <= x`, every smaller r passes too. That is a "last yes" search. [Sqrt(x)](06-binary-search-basics.md) is the case n = 2.

| lo | hi | mid | mid^3 | At most 30? | New range |
|---|---|---|---|---|---|
| 0 | 30 | 15 | 3375 | no | [0, 14] |
| 0 | 14 | 7 | 343 | no | [0, 6] |
| 0 | 6 | 3 | 27 | yes | [3, 6] |
| 3 | 6 | 5 | 125 | no | [3, 4] |
| 3 | 4 | 4 | 64 | no | [3, 3] |

The only trap is overflow, because mid^n can be huge. Check **before** each multiplication.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Is base^n <= limit? Needs base >= 1. Never computes a number above limit.
bool powerAtMost(long long base, int n, long long limit) {
    long long result = 1;
    for (int i = 0; i < n; i++) {
        if (result > limit / base) return false;  // result * base would pass limit
        result *= base;
    }
    return result <= limit;
}

long long nthRoot(long long x, int n) {
    long long lo = 0, hi = x;
    while (lo < hi) {
        long long mid = lo + (hi - lo + 1) / 2;   // at least 1, so the division is safe
        if (powerAtMost(mid, n, x)) lo = mid;
        else hi = mid - 1;
    }
    return lo;
}

int main() {
    assert(nthRoot(30, 3) == 3);
    assert(nthRoot(27, 3) == 3);       // exact cube
    assert(nthRoot(26, 3) == 2);       // one below an exact cube
    assert(nthRoot(0, 2) == 0);
    assert(nthRoot(10, 1) == 10);
    assert(nthRoot(1000000000000000000LL, 2) == 1000000000);
    assert(nthRoot(1000000000000000000LL, 60) == 1);  // 2^60 is above 10^18
    cout << "All tests passed\n";
}
```

The cost is O(n log x) time and O(1) space. Do not use `pow()` here: it works with floating point numbers and can be off by one near exact powers.

## 4. How to write can(x)

Follow five steps.

1. **Name x.** It is almost always the thing the question asks for: the speed, the capacity, the day.
2. **Write a yes or no sentence** with "at most" or "at least": "With speed x, can I finish in **at most** h hours?"
3. **Fix x and solve the easier problem.** With the speed fixed, the hours are plain arithmetic.
4. **Prove that it is monotonic.** The usual proof is one line: "A plan that works with x also works with x + 1."
5. **Check the types.** Totals in `can(x)` can be far bigger than the input values.

Step 2 needs care. Say the tank is 23 litres and you ask "can I do it in **exactly** 5 trips?" The answer is yes only for size 5, so the line is `no ... no yes no ... no`. It flips twice. After a "no" you cannot tell which side to keep. "At most" gives a clean border.

Here `ceil(a / x)` means `a / x` rounded up, and `floor` means rounded down. Most checks have one of these shapes:

| Shape of can(x) | Example question | Problems |
|---|---|---|
| Add up a cost, compare with a limit | Is the sum of `ceil(a / x)` at most h? | P1, P2, P5, P6, P16 |
| Add up an output, compare with a goal | Is the sum of `floor(a / x)` at least k? | P3, P4 |
| Walk left to right and cut greedily | How many groups can I cut under the rule for x? | P7, P8, P11, P12 |
| Place things as early as possible | How many balls fit with gaps of at least x? | P9 |
| Count the values up to x | Are at least k values `<= x`? | P10, P13, P14, P15 |

A check may also be a graph search, for example "can I reach the target using only edges of weight at most x?"

## 5. Minimize the maximum, maximize the minimum

These two phrases are the strongest signals. Translate them like this:

| Question | can(x) asks | Line of answers | Template |
|---|---|---|---|
| Make the **largest** part as small as possible | Can every part be **at most** x? | no, then yes | first yes |
| Make the **smallest** part as large as possible | Can every part be **at least** x? | yes, then no | last yes |

Why does this help? "Make the largest part small" ties all parts together. "Keep every part at most x" is a fixed rule that you can follow part by part, with a **greedy** pass: take the best step now and never go back.

Take `[4, 3, 2, 5]`, cut into **contiguous** groups (neighbors stay together, with no gaps).

```text
cap: every group has sum <= 7      add items while they fit
  [4, 3] [2, 5]        2 groups    (fewest groups possible)

floor: every group has sum >= 4    close a group as soon as it reaches 4
  [4] [3, 2] [5]       3 groups    (most groups possible)
```

- With a **cap**, you want the **fewest** groups. Make each group as long as it can be.
- With a **floor**, you want the **most** groups. Make each group as short as it can be.

## 6. Choosing the bounds

The rule: the answer must be inside `[lo, hi]`, and `can(x)` must be safe for every x that the loop tests.

| Problem shape | lo | hi | Why |
|---|---|---|---|
| Speed or divisor | 1 | largest element | Going faster than the largest element changes nothing |
| Capacity for contiguous groups | largest element | total sum | One item must fit alone. One group can hold everything |
| Time with many workers | 1 | time of the fastest worker doing it all | That time always works |
| Share per person | 0 | largest pile | 0 stands for "impossible" |
| Smallest gap between chosen points | 1 | (last - first) / (m - 1) | m points make m - 1 gaps |

Wide bounds are cheap: 10^9 needs about 30 checks and 10^18 about 60. So when you are unsure, make `hi` bigger. But check two things. Can `can(x)` overflow for a large x? Is `lo` too low for your greedy? A bound that is too **tight** gives a wrong answer without any error.

If you cannot guess `hi`, start with 1 and double it until it works. This is [exponential search](08-other-searches.md).

## 7. The k-th smallest with a count function

Sometimes the answer is the k-th smallest value of a set that is too big to build. Flip the question. Do not ask "which value is at position k?" Ask "how many values are `<= x`?"

```text
values (sorted): 1  2  2  4  7          find the 3rd smallest (k = 3)

x:          0   1   2   3   4   5   6   7
count(x):   0   1   3   3   4   4   4   5
>= k = 3?   no  no  YES yes yes yes yes yes
```

The answer is the **smallest x with `count(x) >= k`**, which is 2.

`count(x)` never goes down when x grows, so the check is monotonic. Two points show that the first yes is exactly the k-th smallest value v:

- `count(v) >= k`, because the first k values in sorted order are all `<= v`.
- For every `x < v`, `count(x) <= k - 1`, because only values before position k can be that small.

So the loop lands on a value that **is really in the set**, even though it tests numbers that are not. Notice that `count(x) == k` is the wrong test. Take k = 2: the count jumps from 1 to 3, so no x has a count of exactly 2. Yet the 2nd smallest value is 2.

Your only job is a fast `count(x)`:

| The set | How to count values up to x |
|---|---|
| Matrix with sorted rows | `upper_bound` in each row |
| Multiplication table | row i holds `min(x / i, n)` of them |
| All pair differences | sort, then two pointers |
| Multiples of a or b | `x / a + x / b - x / lcm(a, b)`, where lcm is the least common multiple |
| Matrix with sorted rows and columns | start bottom left: if the cell is `<= x`, count its column from there up and go right, else go up |

## 8. Floating point answers

When the answer is a real number, there is no "next number", so you do not write `mid + 1`. You keep `lo = mid` or `hi = mid`. For the square root of 2:

| lo | hi | mid | mid * mid | Move |
|---|---|---|---|---|
| 0 | 2 | 1 | 1 | too small, lo = 1 |
| 1 | 2 | 1.5 | 2.25 | big enough, hi = 1.5 |
| 1 | 1.5 | 1.25 | 1.5625 | too small, lo = 1.25 |
| 1.25 | 1.5 | 1.375 | 1.890625 | too small, lo = 1.375 |

Each round halves the width. In exact math, 100 rounds divide the start width by 2^100 (about 10^30). A `double` has limited precision, so the width stops shrinking when `lo` and `hi` are neighbouring values. For the ranges in interview problems, 100 rounds are more than enough.

**Use a fixed number of rounds.** A loop such as `while (hi - lo > 1e-12)` can run forever for large values. Near 10^8, two neighbouring `double` values are about 0.000000015 apart. The width can never drop below that gap.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

double squareRoot(double x) {                // x >= 0
    double lo = 0, hi = max(1.0, x);         // for x < 1 the root is bigger than x
    for (int round = 0; round < 100; round++) {
        double mid = (lo + hi) / 2;
        if (mid * mid >= x) hi = mid;        // no "- 1" or "+ 1" with real numbers
        else lo = mid;
    }
    return lo;
}

int main() {
    assert(fabs(squareRoot(2) - 1.41421356237) < 1e-9);
    assert(fabs(squareRoot(0.25) - 0.5) < 1e-9);  // the root is above x
    assert(fabs(squareRoot(0)) < 1e-9);
    assert(fabs(squareRoot(1e16) - 1e8) < 1e-6);  // large values still stop
    cout << "All tests passed\n";
}
```

Compare floating point results with a tolerance (a small allowed error), as the asserts do, and never with `==`.

## 9. Solved problems

P1 to P10 are Medium. P11 to P16 are the Hard ones.

### P1. Koko Eating Bananas ([LeetCode 875](https://leetcode.com/problems/koko-eating-bananas/), Medium)

**Problem:** There are piles of bananas and `h` hours, with `h` at least the number of piles. Each hour Koko eats up to k bananas from one pile only. Find the smallest speed k that finishes all piles in time.

**Example:** `piles = [3, 6, 7, 11]`, `h = 8` gives `4`. Speed 4 needs 1 + 2 + 2 + 3 = 8 hours. Speed 3 needs 10.

**Pattern:** Binary search on answer

**How to recognize it:** "Minimum speed such that you finish within h hours." A given speed is easy to check, and a faster speed never needs more hours.

**Brute force:** Try speeds 1, 2, 3 and so on. With n piles and largest pile M, this is O(n * M). M can be 10^9.

**Key idea:** At speed k, a pile of p bananas takes `ceil(p / k)` hours. Find the first speed whose total is at most h. The largest pile is a safe `hi`, because then every pile takes one hour.

**Dry run:** on the example.

| lo | hi | mid | Hours per pile | Total | At most 8? |
|---|---|---|---|---|---|
| 1 | 11 | 6 | 1, 1, 2, 2 | 6 | yes, hi = 6 |
| 1 | 6 | 3 | 1, 2, 3, 4 | 10 | no, lo = 4 |
| 4 | 6 | 5 | 1, 2, 2, 3 | 8 | yes, hi = 5 |
| 4 | 5 | 4 | 1, 2, 2, 3 | 8 | yes, hi = 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minEatingSpeed(vector<int>& piles, int h) {
        int lo = 1, hi = *max_element(piles.begin(), piles.end());
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            long long hours = 0;                     // can reach 10^13
            for (int pile : piles) hours += (pile - 1) / mid + 1;  // ceil, no overflow
            if (hours <= h) hi = mid;
            else lo = mid + 1;
        }
        return lo;
    }
};

int main() {
    Solution solution;
    vector<int> piles = {3, 6, 7, 11}, one = {1}, huge(3, 1000000000);
    assert(solution.minEatingSpeed(piles, 8) == 4);
    assert(solution.minEatingSpeed(piles, 4) == 11);        // one hour for each pile
    assert(solution.minEatingSpeed(one, 1000000000) == 1);  // plenty of time
    assert(solution.minEatingSpeed(huge, 3) == 1000000000); // large values
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log M) time: about log2(M) checks, each reading n piles. O(1) extra space.

**Edge cases:** `h` equal to the number of piles, so the answer is the largest pile. An `int` total of hours overflows at small speeds.

### P2. Find the Smallest Divisor Given a Threshold ([LeetCode 1283](https://leetcode.com/problems/find-the-smallest-divisor-given-a-threshold/), Medium)

**Problem:** Divide every number in a list of positive integers by the same positive divisor, round each result up, and add them. Find the smallest divisor with a sum of at most `threshold`. The threshold is at least the array length.

**Example:** `nums = [1, 2, 5, 9]`, `threshold = 6` gives `5`, with sum 1 + 1 + 1 + 2 = 5. Divisor 4 gives 1 + 1 + 2 + 3 = 7.

**Pattern:** Binary search on answer

**How to recognize it:** "Smallest divisor such that the sum is at most a threshold." A bigger divisor never makes the sum bigger.

**Key idea:** This is Koko with other words. The divisor is the speed and the threshold is the hours. Seeing that two stories are the same problem is the real skill.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int smallestDivisor(vector<int>& nums, int threshold) {
        int lo = 1, hi = *max_element(nums.begin(), nums.end());
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            long long sum = 0;                       // up to 5 * 10^10 for divisor 1
            for (int x : nums) sum += (x - 1) / mid + 1;
            if (sum <= threshold) hi = mid;
            else lo = mid + 1;
        }
        return lo;
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 2, 5, 9}, b = {44, 22, 33, 11, 1}, c = {7};
    assert(solution.smallestDivisor(a, 6) == 5);
    assert(solution.smallestDivisor(a, 17) == 1);  // no rounding needed at all
    assert(solution.smallestDivisor(b, 5) == 44);  // every result must be 1
    assert(solution.smallestDivisor(c, 2) == 4);   // ceil(7 / 4) = 2, ceil(7 / 3) = 3
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log M) time, where M is the largest number. O(1) extra space.

**Edge cases:** the threshold equals the length, so the answer is the largest number. The numbers are all positive, so `(x - 1) / mid + 1` is safe.

### P3. Maximum Candies Allocated to K Children ([LeetCode 2226](https://leetcode.com/problems/maximum-candies-allocated-to-k-children/), Medium)

**Problem:** You may split candy piles but never join them. Give k children the same number of candies, each child from one pile. Candies may be left over. Return the largest possible number per child, or 0.

**Example:** `candies = [5, 8, 6]`, `k = 3` gives `5`: each pile serves one child. With 6 each, only the piles of 8 and 6 can serve.

**Pattern:** Binary search on answer

**How to recognize it:** "Maximum amount each child can get." If you can give x to everyone, you can also give x - 1. So the line is yes, then no.

**Key idea:** With a share of x, a pile of c candies serves `c / x` children (rounded down). Find the last x that serves at least k children.

**Dry run:** `lo = 0` means "nobody gets anything".

| lo | hi | mid (rounds up) | Children per pile | Total | At least 3? |
|---|---|---|---|---|---|
| 0 | 8 | 4 | 1, 2, 1 | 4 | yes, lo = 4 |
| 4 | 8 | 6 | 0, 1, 1 | 2 | no, hi = 5 |
| 4 | 5 | 5 | 1, 1, 1 | 3 | yes, lo = 5 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maximumCandies(vector<int>& candies, long long k) {
        int lo = 0, hi = *max_element(candies.begin(), candies.end());
        while (lo < hi) {
            int mid = lo + (hi - lo + 1) / 2;  // at least 1, so no division by zero
            long long children = 0;            // up to 10^12
            for (int pile : candies) children += pile / mid;
            if (children >= k) lo = mid;
            else hi = mid - 1;
        }
        return lo;
    }
};

int main() {
    Solution solution;
    vector<int> a = {5, 8, 6}, b = {2, 5}, c = {10000000};
    assert(solution.maximumCandies(a, 3) == 5);
    assert(solution.maximumCandies(b, 11) == 0);  // only 7 candies for 11 children
    assert(solution.maximumCandies(b, 7) == 1);   // exactly enough
    assert(solution.maximumCandies(c, 3) == 3333333);
    assert(solution.maximumCandies(c, 1000000000000LL) == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log M) time, where M is the largest pile. O(1) extra space.

**Edge cases:** fewer candies than children gives 0. `k` can be 10^12, so it does not fit in `int`.

### P4. Minimum Time to Complete Trips ([LeetCode 2187](https://leetcode.com/problems/minimum-time-to-complete-trips/), Medium)

**Problem:** Bus i needs `time[i]` units for one trip and repeats trips without rest. All buses run at the same time. Find the smallest time at which they have completed at least `totalTrips` trips in total.

**Example:** `time = [1, 2, 3]`, `totalTrips = 5` gives `3`. By time 3 the buses made 3 + 1 + 1 = 5 trips. By time 2 only 3.

**Pattern:** Binary search on answer

**How to recognize it:** "Minimum time to get at least k things done" with workers who run in parallel. More time never means fewer trips.

**Brute force:** Move time forward one unit at a time. The answer can be about 10^14.

**Key idea:** In T units, bus i makes `T / time[i]` trips. For `hi`, let only the fastest bus work: `fastest * totalTrips` always succeeds.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    long long minimumTime(vector<int>& time, int totalTrips) {
        long long lo = 1;
        long long hi = (long long)*min_element(time.begin(), time.end()) * totalTrips;
        while (lo < hi) {
            long long mid = lo + (hi - lo) / 2;
            long long trips = 0;
            for (int t : time) {
                trips += mid / t;
                if (trips >= totalTrips) break;  // enough, and the sum stays small
            }
            if (trips >= totalTrips) hi = mid;
            else lo = mid + 1;
        }
        return lo;
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 2, 3}, b = {2}, c = {5, 10, 10}, d = {10000000};
    assert(solution.minimumTime(a, 5) == 3);
    assert(solution.minimumTime(b, 1) == 2);
    assert(solution.minimumTime(c, 9) == 25);  // 5 + 2 + 2 = 9, but at 24 it is 4 + 2 + 2
    assert(solution.minimumTime(d, 10000000) == 100000000000000LL);  // needs long long
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log(F * t)) time, where F is the fastest bus time and t is `totalTrips`. O(1) extra space.

**Edge cases:** the product `fastest * totalTrips` overflows `int` unless you cast **before** you multiply. With a very loose `hi`, the trip total could overflow even `long long`, which the early `break` prevents.

### P5. Minimized Maximum of Products Distributed to Any Store ([LeetCode 2064](https://leetcode.com/problems/minimized-maximum-of-products-distributed-to-any-store/), Medium)

**Problem:** Hand out all products to `n` stores. A store takes at most one product type, in any amount. There are at least as many stores as types. Make the largest amount in one store as small as possible.

**Example:** `n = 6`, `quantities = [11, 6]` gives `3`: 11 uses 4 stores (3, 3, 3, 2) and 6 uses 2 stores.

**Pattern:** Binary search on answer

**How to recognize it:** "Minimize the maximum" almost names the technique. With a cap of x per store, counting the stores you need is simple.

**Key idea:** With cap x, a type with q products needs `ceil(q / x)` stores. The cap works if the total is at most n.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minimizedMaximum(int n, vector<int>& quantities) {
        int lo = 1, hi = *max_element(quantities.begin(), quantities.end());
        while (lo < hi) {
            int cap = lo + (hi - lo) / 2;
            long long stores = 0;                    // up to 10^10 when cap is 1
            for (int q : quantities) stores += (q - 1) / cap + 1;
            if (stores <= n) hi = cap;
            else lo = cap + 1;
        }
        return lo;
    }
};

int main() {
    Solution solution;
    vector<int> a = {11, 6}, b = {15, 10, 10}, c = {100000};
    assert(solution.minimizedMaximum(6, a) == 3);
    assert(solution.minimizedMaximum(7, b) == 5);   // 3 + 2 + 2 stores
    assert(solution.minimizedMaximum(1, c) == 100000);
    assert(solution.minimizedMaximum(100000, c) == 1);
    assert(solution.minimizedMaximum(2, a) == 11);  // one store for each type
    cout << "All tests passed\n";
}
```

**Complexity:** O(m log M) time for m product types with largest amount M. O(1) extra space.

**Follow-up:** "Can a heap do it?" Yes. Give each type one store, then give each spare store to the type with the largest load. That is O(m + n log m). Binary search is faster when n is huge.

### P6. Minimum Limit of Balls in a Bag ([LeetCode 1760](https://leetcode.com/problems/minimum-limit-of-balls-in-a-bag/), Medium)

**Problem:** In one operation you split a bag of balls into two non-empty bags. With at most `maxOperations` splits, make the largest bag as small as possible.

**Example:** `nums = [9]`, `maxOperations = 2` gives `3`: split into 3 and 6, then split 6 into 3 and 3.

**Pattern:** Binary search on answer

**How to recognize it:** Again "minimize the maximum" with a limited budget. Deciding **where** to split is hard. Counting the splits for a fixed limit is easy.

**Brute force:** Try every possible split sequence. The number of choices explodes.

**Key idea:** A bag of a balls must become `ceil(a / x)` bags of at most x. That takes one split fewer: `(a - 1) / x` with integer division.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minimumSize(vector<int>& nums, int maxOperations) {
        int lo = 1, hi = *max_element(nums.begin(), nums.end());
        while (lo < hi) {
            int limit = lo + (hi - lo) / 2;
            long long splits = 0;                    // up to 10^14
            for (int balls : nums) splits += (balls - 1) / limit;
            if (splits <= maxOperations) hi = limit;
            else lo = limit + 1;
        }
        return lo;
    }
};

int main() {
    Solution solution;
    vector<int> a = {9}, b = {2, 4, 8, 2}, c = {1000000000};
    assert(solution.minimumSize(a, 2) == 3);
    assert(solution.minimumSize(b, 4) == 2);           // 0 + 1 + 3 + 0 splits
    assert(solution.minimumSize(c, 1) == 500000000);
    assert(solution.minimumSize(c, 1000000000) == 1);  // more splits than needed
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log M) time, where M is the largest bag. O(1) extra space.

**Follow-up:** "Why not always halve the largest bag?" On `[9]` with 2 splits, halving gives 4 and 5, then splits 5 into 2 and 3. The largest bag is 4, but 3 is possible.

### P7. Minimum Number of Days to Make m Bouquets ([LeetCode 1482](https://leetcode.com/problems/minimum-number-of-days-to-make-m-bouquets/), Medium)

**Problem:** Flower i blooms on day `bloomDay[i]`. A bouquet uses k **adjacent** bloomed flowers, and each flower is used once. Find the first day on which you can make m bouquets, or return -1.

**Example:** `bloomDay = [7, 7, 7, 7, 12, 7, 7]`, `m = 2`, `k = 3` gives `12`.

```text
day 7:   x x x x _ x x    only 1 bouquet: the gap leaves a run of 2
day 12:  x x x x x x x    2 bouquets
```

**Pattern:** Binary search on answer

**How to recognize it:** "Minimum number of days." Waiting longer never closes a flower, so once m bouquets are possible they stay possible.

**Brute force:** Try each distinct bloom day in increasing order and scan the garden. O(n^2) time.

**Key idea:** For a fixed day, walk the garden and count the current run of bloomed flowers. When the run reaches k, take a bouquet and restart. Taking it at once is safe: a bouquet that ends later only leaves fewer flowers for the next one. If `m * k > n`, there are too few flowers on any day.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    int bouquetsOn(const vector<int>& bloomDay, int day, int k) {
        int run = 0, bouquets = 0;
        for (int bloom : bloomDay) {
            run = bloom <= day ? run + 1 : 0;  // a closed flower breaks adjacency
            if (run == k) {
                bouquets++;
                run = 0;                       // each flower is used only once
            }
        }
        return bouquets;
    }

public:
    int minDays(vector<int>& bloomDay, int m, int k) {
        if ((long long)m * k > (long long)bloomDay.size()) return -1;
        int lo = 1, hi = *max_element(bloomDay.begin(), bloomDay.end());
        while (lo < hi) {
            int day = lo + (hi - lo) / 2;
            if (bouquetsOn(bloomDay, day, k) >= m) hi = day;
            else lo = day + 1;
        }
        return lo;
    }
};

int main() {
    Solution solution;
    vector<int> a = {7, 7, 7, 7, 12, 7, 7}, b = {1, 10, 3, 10, 2}, c = {1000000000};
    assert(solution.minDays(a, 2, 3) == 12);
    assert(solution.minDays(b, 3, 1) == 3);
    assert(solution.minDays(b, 3, 2) == -1);  // needs 6 flowers, there are 5
    assert(solution.minDays(c, 1, 1) == 1000000000);
    assert(solution.minDays(b, 1000000, 5) == -1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log D) time, where D is the latest bloom day. O(1) extra space.

**Edge cases:** the impossible case; `m * k` up to 10^11, which needs `long long`; k = 1, where adjacency does not matter.

### P8. Capacity To Ship Packages Within D Days ([LeetCode 1011](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/), Medium)

**Problem:** Packages must be shipped **in the given order**. Each day the ship takes the next packages up to its capacity. Find the smallest capacity that ships everything within `days` days.

**Example:** `weights = [3, 2, 2, 4, 1, 4]`, `days = 3` gives `6`: `[3, 2]`, `[2, 4]`, `[1, 4]`.

**Pattern:** Binary search on answer, Greedy

**How to recognize it:** "Least capacity within D days", and the order is fixed, so each day is a contiguous group. This is "minimize the largest group sum".

**Brute force:** Try every way to cut the list into at most `days` groups. The number of ways grows exponentially.

**Key idea:** For a fixed capacity, load each day as full as possible. This greedy never needs more days than any other plan: after each day, it has shipped at least as many packages. `lo` is the heaviest package, and `hi` is the total weight.

**Dry run:** `lo = 4`, `hi = 16`.

| lo | hi | Capacity | Days used by the greedy | At most 3? |
|---|---|---|---|---|
| 4 | 16 | 10 | [3,2,2] [4,1,4] = 2 | yes, hi = 10 |
| 4 | 10 | 7 | [3,2,2] [4,1] [4] = 3 | yes, hi = 7 |
| 4 | 7 | 5 | [3,2] [2] [4,1] [4] = 4 | no, lo = 6 |
| 6 | 7 | 6 | [3,2] [2,4] [1,4] = 3 | yes, hi = 6 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    int daysNeeded(const vector<int>& weights, int capacity) {
        int days = 1, load = 0;
        for (int w : weights) {
            if (load + w > capacity) {  // w does not fit, so it opens the next day
                days++;
                load = 0;
            }
            load += w;                  // safe only because capacity >= every weight
        }
        return days;
    }

public:
    int shipWithinDays(vector<int>& weights, int days) {
        int lo = *max_element(weights.begin(), weights.end());
        int hi = accumulate(weights.begin(), weights.end(), 0);  // at most 2.5 * 10^7
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            if (daysNeeded(weights, mid) <= days) hi = mid;
            else lo = mid + 1;
        }
        return lo;
    }
};

int main() {
    Solution solution;
    vector<int> a = {3, 2, 2, 4, 1, 4}, b = {1, 2, 3, 1, 1}, c = {10, 1, 1};
    assert(solution.shipWithinDays(a, 3) == 6);
    assert(solution.shipWithinDays(b, 4) == 3);
    assert(solution.shipWithinDays(b, 1) == 8);   // everything in one day
    assert(solution.shipWithinDays(c, 3) == 10);  // the heaviest package decides
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log S) time, where S is the total weight. O(1) extra space.

**Edge cases:** one day gives the total. As many days as packages gives the heaviest package. A `lo` below the heaviest weight lets this greedy accept an impossible capacity.

### P9. Magnetic Force Between Two Balls ([LeetCode 1552](https://leetcode.com/problems/magnetic-force-between-two-balls/), Medium)

**Problem:** Put m balls (at least 2) into baskets at distinct positions, at most one per basket. Make the smallest distance between any two balls as large as possible.

**Example:** `position = [1, 2, 3, 4, 7]`, `m = 3` gives `3`, using positions 1, 4 and 7.

**Pattern:** Binary search on answer, Greedy

**How to recognize it:** "Maximize the minimum distance." If balls can stay at least d apart, they can also stay at least d - 1 apart.

**Brute force:** Try every way to choose m of the n baskets. The number of ways grows exponentially.

**Key idea:** Sort. The largest possible gap is last minus first, so use it as `hi` (the tighter bound in section 6 also works). For a fixed gap d, put a ball in the first basket. Then put the next ball in the first basket at least d further. Choosing the leftmost basket leaves the most room for the rest.

**Dry run:** `lo = 1`, `hi = 7 - 1 = 6`.

| lo | hi | Gap (rounds up) | Greedy places balls at | At least 3 balls? |
|---|---|---|---|---|
| 1 | 6 | 4 | 1, 7 | no, hi = 3 |
| 1 | 3 | 2 | 1, 3, 7 | yes, lo = 2 |
| 2 | 3 | 3 | 1, 4, 7 | yes, lo = 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxDistance(vector<int>& position, int m) {
        sort(position.begin(), position.end());
        int lo = 1, hi = position.back() - position.front();  // gap 1 always works
        while (lo < hi) {
            int gap = lo + (hi - lo + 1) / 2;
            int balls = 1, last = position[0];
            for (int p : position) {
                if (p - last >= gap) {
                    balls++;
                    last = p;
                }
            }
            if (balls >= m) lo = gap;   // extra balls can simply be removed
            else hi = gap - 1;
        }
        return lo;
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 2, 3, 4, 7}, b = {7, 1, 4, 3, 2}, c = {1, 1000000000};
    assert(solution.maxDistance(a, 3) == 3);
    assert(solution.maxDistance(b, 3) == 3);          // unsorted input
    assert(solution.maxDistance(c, 2) == 999999999);
    assert(solution.maxDistance(a, 5) == 1);          // every basket is used
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n + n log R) time: sorting, then log R checks, where R is the distance from first to last. Extra space is the O(log n) stack of the sort.

**Edge cases:** unsorted input; m = 2, where the answer is last minus first.

### P10. Median of a Row Wise Sorted Matrix ([LeetCode 2387](https://leetcode.com/problems/median-of-a-row-wise-sorted-matrix/), Medium, Premium)

**Problem:** A grid has sorted rows and an odd number of cells. Return the median, which is the middle value when all cells are sorted. You must beat O(m * n) time.

**Example:** `grid = [[1,1,2],[2,3,3],[1,3,4]]` gives `2`: sorted, it is 1 1 1 2 **2** 3 3 3 4.

**Pattern:** Binary search on answer, K-th by counting

**How to recognize it:** The median is the k-th smallest with `k = (m * n + 1) / 2`. Sorted rows make "how many cells are `<= x`" fast.

**Brute force:** Copy all cells and sort them. O(m * n log(m * n)) time, which breaks the required bound.

**Key idea:** Find the smallest x with `count(x) >= k`. In each row, `upper_bound` returns the first cell greater than x, so its index is the count.

**Dry run:** k = 5. `lo = 1` (smallest first cell), `hi = 4` (largest last cell).

| lo | hi | mid | Count in each row | Total | At least 5? |
|---|---|---|---|---|---|
| 1 | 4 | 2 | 3, 1, 1 | 5 | yes, hi = 2 |
| 1 | 2 | 1 | 2, 0, 1 | 3 | no, lo = 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int matrixMedian(vector<vector<int>>& grid) {
        int lo = INT_MAX, hi = INT_MIN;
        for (const auto& row : grid) {
            lo = min(lo, row.front());
            hi = max(hi, row.back());
        }
        int k = ((int)grid.size() * (int)grid[0].size() + 1) / 2;
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            int count = 0;
            for (const auto& row : grid)
                count += upper_bound(row.begin(), row.end(), mid) - row.begin();
            if (count >= k) hi = mid;
            else lo = mid + 1;
        }
        return lo;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> a = {{1, 1, 2}, {2, 3, 3}, {1, 3, 4}}, b = {{1, 1, 3, 3, 4}};
    vector<vector<int>> c = {{5}}, d = {{1, 2, 3}, {100, 200, 300}, {400, 500, 600}};
    assert(solution.matrixMedian(a) == 2);
    assert(solution.matrixMedian(b) == 3);    // one row
    assert(solution.matrixMedian(c) == 5);    // one cell
    assert(solution.matrixMedian(d) == 200);  // big jumps between values
    cout << "All tests passed\n";
}
```

**Complexity:** O(m log n log V) time for m rows, n columns and value range V: log V rounds, each with m binary searches. Finding `lo` and `hi` adds O(m). O(1) extra space.

**Follow-up:** "Why is the result a cell of the grid?" See the two points in [section 7](#7-the-k-th-smallest-with-a-count-function).

### P11. Split Array Largest Sum ([LeetCode 410](https://leetcode.com/problems/split-array-largest-sum/), Hard)

**Problem:** Cut an array of non-negative numbers into k non-empty contiguous parts, with k at most the length. Minimize the largest part sum.

**Example:** `nums = [7, 2, 5, 10, 8]`, `k = 2` gives `18`: `[7, 2, 5]` and `[10, 8]`.

**Pattern:** Binary search on answer, Greedy

**How to recognize it:** "Split into k subarrays" and "minimize the largest sum". It is P8 in math words: days become k and capacity becomes the cap.

**Brute force:** Try all C(n - 1, k - 1) ways to place the cuts. C(a, b) is the number of ways to choose b items out of a.

**Key idea:** Count the **fewest** parts needed for a cap. If that is at most k, the cap works. You may have fewer than k parts, because cutting a part further never raises any sum (no negative numbers), until you have exactly k.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int splitArray(vector<int>& nums, int k) {
        long long lo = 0, hi = 0;
        for (int x : nums) {
            lo = max(lo, (long long)x);  // the largest element must fit
            hi += x;                     // one single part
        }
        while (lo < hi) {
            long long cap = lo + (hi - lo) / 2;
            long long sum = 0;
            int parts = 1;
            for (int x : nums) {
                if (sum + x > cap) {
                    parts++;
                    sum = 0;
                }
                sum += x;
            }
            if (parts <= k) hi = cap;
            else lo = cap + 1;
        }
        return (int)lo;
    }
};

int main() {
    Solution solution;
    vector<int> a = {7, 2, 5, 10, 8}, b = {1, 4, 4}, c = {0, 0, 0}, d = {2, 3, 1};
    assert(solution.splitArray(a, 2) == 18);  // cap 17 would need 3 parts
    assert(solution.splitArray(b, 3) == 4);
    assert(solution.splitArray(c, 2) == 0);   // all zeros
    assert(solution.splitArray(d, 1) == 6);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log S) time, where S is the total sum. O(1) extra space.

**Follow-up:** "What if numbers can be negative?" The greedy fails, because a sum that is over the cap can come back under it. Use DP over (position, number of parts), which is O(n^2 * k).

### P12. Divide Chocolate ([LeetCode 1231](https://leetcode.com/problems/divide-chocolate/), Hard, Premium)

**Problem:** Cut a bar of positive sweetness values k times into k + 1 contiguous pieces, with k less than the length. You get the least sweet piece. Make it as sweet as possible.

**Example:** `sweetness = [3, 1, 4, 2, 2, 5]`, `k = 2` gives `4`: `[3, 1]`, `[4]`, `[2, 2, 5]`.

**Pattern:** Binary search on answer, Greedy

**How to recognize it:** You get the **minimum** piece and want to **maximize** it. Contiguous pieces and a fixed number of cuts complete the picture.

**Brute force:** Try all C(n - 1, k) sets of cut positions.

**Key idea:** For a floor x, close a piece as soon as its sum reaches x. This gives the **most** pieces possible. The floor works if you get at least k + 1 pieces. Extra pieces and the unfinished tail can be merged into a neighbor, which only makes it sweeter.

**Dry run:** `lo = 1`. All k + 1 pieces are at least as sweet as yours, so yours cannot exceed `hi = total / (k + 1) = 17 / 3 = 5`.

| lo | hi | Floor (rounds up) | Greedy pieces | At least 3? |
|---|---|---|---|---|
| 1 | 5 | 3 | [3] [1,4] [2,2] [5] | yes, lo = 3 |
| 3 | 5 | 4 | [3,1] [4] [2,2] [5] | yes, lo = 4 |
| 4 | 5 | 5 | [3,1,4] [2,2,5] | no, hi = 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maximizeSweetness(vector<int>& sweetness, int k) {
        int total = accumulate(sweetness.begin(), sweetness.end(), 0);  // at most 10^9
        int lo = 1, hi = total / (k + 1);
        while (lo < hi) {
            int floorValue = lo + (hi - lo + 1) / 2;
            int pieces = 0, sum = 0;
            for (int s : sweetness) {
                sum += s;
                if (sum >= floorValue) {  // cut now, to save chunks for later pieces
                    pieces++;
                    sum = 0;
                }
            }
            if (pieces >= k + 1) lo = floorValue;
            else hi = floorValue - 1;
        }
        return lo;
    }
};

int main() {
    Solution solution;
    vector<int> a = {3, 1, 4, 2, 2, 5}, b = {1, 2, 3, 4, 5, 6, 7, 8, 9}, c = {5, 6, 7};
    assert(solution.maximizeSweetness(a, 2) == 4);
    assert(solution.maximizeSweetness(b, 5) == 6);
    assert(solution.maximizeSweetness(c, 0) == 18);  // no cuts: you eat the whole bar
    assert(solution.maximizeSweetness(c, 2) == 5);   // every chunk is a piece
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log(S / (k + 1))) time, where S is the total sweetness. O(1) extra space.

**Edge cases:** k = 0 returns the total. `k + 1` equal to the length returns the smallest chunk.

### P13. Kth Smallest Number in Multiplication Table ([LeetCode 668](https://leetcode.com/problems/kth-smallest-number-in-multiplication-table/), Hard)

**Problem:** In an m by n multiplication table, cell (i, j) holds `i * j`, counting from 1. Return the k-th smallest value, counting repeats.

**Example:** `m = 3`, `n = 3`, `k = 5` gives `3`. The sorted values are 1 2 2 3 **3** 4 6 6 9.

**Pattern:** Binary search on answer, K-th by counting

**How to recognize it:** "k-th smallest" in a table with up to 9 * 10^8 cells. Too big to build, but very regular.

**Brute force:** Build all values and sort: O(mn log(mn)) time and O(mn) memory.

**Key idea:** Row i holds `i, 2i, 3i, ..., ni`. So it has `min(x / i, n)` values that are `<= x`. Adding this over all rows gives `count(x)` in O(m).

**Dry run:** k = 5.

| lo | hi | mid | Count in rows 1, 2, 3 | Total | At least 5? |
|---|---|---|---|---|---|
| 1 | 9 | 5 | 3, 2, 1 | 6 | yes, hi = 5 |
| 1 | 5 | 3 | 3, 1, 1 | 5 | yes, hi = 3 |
| 1 | 3 | 2 | 2, 1, 0 | 3 | no, lo = 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int findKthNumber(int m, int n, int k) {
        if (m > n) swap(m, n);  // the table is symmetric, so loop over the shorter side
        int lo = 1, hi = m * n;
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            long long count = 0;
            for (int i = 1; i <= m; i++) count += min(mid / i, n);
            if (count >= k) hi = mid;
            else lo = mid + 1;
        }
        return lo;
    }
};

int main() {
    Solution solution;
    assert(solution.findKthNumber(3, 3, 5) == 3);
    assert(solution.findKthNumber(2, 3, 6) == 6);   // the largest cell
    assert(solution.findKthNumber(1, 1, 1) == 1);
    assert(solution.findKthNumber(3, 3, 7) == 6);   // 5 is not in the table
    assert(solution.findKthNumber(30000, 30000, 900000000) == 900000000);
    cout << "All tests passed\n";
}
```

**Complexity:** O(min(m, n) * log(mn)) time. O(1) space.

**Edge cases:** k = 1 and k = mn. Values such as 5 that are not in a 3 by 3 table are never returned.

### P14. Find K-th Smallest Pair Distance ([LeetCode 719](https://leetcode.com/problems/find-k-th-smallest-pair-distance/), Hard)

**Problem:** The distance of a pair is the absolute difference of its two numbers. Over all pairs of different indexes, return the k-th smallest distance.

**Example:** `nums = [1, 3, 4, 8]`, `k = 3` gives `3`. The six distances sorted are 1, 2, **3**, 4, 5, 7.

**Pattern:** Binary search on answer, K-th by counting, Two pointers: same direction

**How to recognize it:** "k-th smallest" over all pairs. With n = 10^4 there are about 5 * 10^7 pairs, but only the count up to x matters.

**Brute force:** List all distances and sort: O(n^2 log n) time and O(n^2) memory.

**Key idea:** Sort the numbers. For each `right`, move `left` forward until `nums[right] - nums[left] <= x`. Then the `right - left` indexes from `left` to `right - 1` all pair with `right`. `left` never moves back, so one count costs O(n).

**Dry run:** `count(3)` on the sorted array `[1, 3, 4, 8]`.

| right | Value | left after moving | New pairs | count |
|---|---|---|---|---|
| 0 | 1 | 0 | 0 | 0 |
| 1 | 3 | 0 | 1: (1,3) | 1 |
| 2 | 4 | 0 | 2: (1,4), (3,4) | 3 |
| 3 | 8 | 3 | 0 | 3 |

`count(3) = 3` reaches k. The same walk gives `count(2) = 2`, so the answer is 3.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int smallestDistancePair(vector<int>& nums, int k) {
        sort(nums.begin(), nums.end());
        int lo = 0, hi = nums.back() - nums.front();
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            long long count = 0;
            int left = 0;
            for (int right = 0; right < (int)nums.size(); right++) {
                while (nums[right] - nums[left] > mid) left++;
                count += right - left;
            }
            if (count >= k) hi = mid;
            else lo = mid + 1;
        }
        return lo;
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 3, 4, 8}, b = {1, 3, 1}, c = {1, 1, 1}, d = {1, 6, 1};
    assert(solution.smallestDistancePair(a, 3) == 3);
    assert(solution.smallestDistancePair(a, 6) == 7);  // the largest distance
    assert(solution.smallestDistancePair(b, 1) == 0);  // equal numbers
    assert(solution.smallestDistancePair(c, 2) == 0);
    assert(solution.smallestDistancePair(d, 3) == 5);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n + n log D) time: one sort, then log D counts, where D is largest minus smallest. O(log n) space for the sort.

**Follow-up:** "k-th **largest** distance?" There are `p = n(n-1)/2` pairs, so ask for the (p - k + 1)-th smallest.

### P15. Nth Magical Number ([LeetCode 878](https://leetcode.com/problems/nth-magical-number/), Hard)

**Problem:** A positive integer is magical if a or b divides it. Return the n-th magical number modulo 10^9 + 7. Here a and b are at least 2.

**Example:** `n = 4`, `a = 2`, `b = 3` gives `6`. The magical numbers are 2, 3, 4, 6.

**Pattern:** Binary search on answer, K-th by counting, Inclusion-exclusion

**How to recognize it:** "The n-th number with a property", with n up to 10^9. Counting such numbers up to x is a formula.

**Brute force:** Walk through the integers until you have seen n magical ones. The answer can be about 4 * 10^13.

**Key idea:** `count(x) = x / a + x / b - x / L`, where L is the least common multiple of a and b. Multiples of L were counted twice, so subtract them once. This is **inclusion-exclusion**. `hi = n * min(a, b)` is safe, because the smaller of a and b alone has n multiples up to there.

For the example, L = 6. `count(5) = 2 + 1 - 0 = 3` and `count(6) = 3 + 2 - 1 = 4`, so 6 is the first x with a count of 4.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int nthMagicalNumber(int n, int a, int b) {
        long long common = lcm((long long)a, (long long)b);
        long long lo = 1, hi = (long long)n * min(a, b);
        while (lo < hi) {
            long long mid = lo + (hi - lo) / 2;
            if (mid / a + mid / b - mid / common >= n) hi = mid;
            else lo = mid + 1;
        }
        return lo % 1000000007;  // take the remainder only after the search
    }
};

int main() {
    Solution solution;
    assert(solution.nthMagicalNumber(4, 2, 3) == 6);
    assert(solution.nthMagicalNumber(1, 2, 3) == 2);
    assert(solution.nthMagicalNumber(3, 6, 4) == 8);  // 4, 6, 8
    assert(solution.nthMagicalNumber(5, 2, 4) == 10); // b adds nothing new
    // equal numbers: 40000 * 10^9 = 4 * 10^13, and 4 * 10^13 % (10^9 + 7) = 999720007
    assert(solution.nthMagicalNumber(1000000000, 40000, 40000) == 999720007);
    cout << "All tests passed\n";
}
```

**Complexity:** O(log(n * min(a, b))) rounds of O(1) work, after O(log min(a, b)) for the lcm. O(1) space.

**Edge cases:** one number divides the other. Never reduce `mid` modulo anything inside the loop, because that destroys the order. See [number basics](../11-math-geometry-games/01-number-basics.md) for gcd and lcm.

### P16. Minimize Max Distance to Gas Station ([LeetCode 774](https://leetcode.com/problems/minimize-max-distance-to-gas-station/), Hard, Premium)

**Problem:** Stations stand at increasing positions on a line. Add k more stations at any real positions. Minimize the largest distance between neighbors. Answers within 10^-6 are accepted.

**Example:** `stations = [0, 10, 14]`, `k = 3` gives `3.333333`: two new stations cut the gap of 10 into three parts, and one cuts the gap of 4 into two. (LeetCode inputs have at least 10 stations. The small one is for tracing.)

**Pattern:** Binary search on answer

**How to recognize it:** "Minimize the maximum distance", real positions, and a tolerance of 10^-6.

**Brute force:** Try every way to share k stations among the gaps. The number of ways is huge.

**Key idea:** For a limit d, a gap of length g needs `ceil(g / d) - 1` new stations. The limit works if the total is at most k. Search d as a real number.

**Dry run:** the first rounds, with gaps 10 and 4.

| lo | hi | d | Stations needed | At most 3? |
|---|---|---|---|---|
| 0 | 10 | 5 | 1 + 0 = 1 | yes, hi = 5 |
| 0 | 5 | 2.5 | 3 + 1 = 4 | no, lo = 2.5 |
| 2.5 | 5 | 3.75 | 2 + 1 = 3 | yes, hi = 3.75 |
| 2.5 | 3.75 | 3.125 | 3 + 1 = 4 | no, lo = 3.125 |

The range keeps closing around 3.333333.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    double minmaxGasDist(vector<int>& stations, int k) {
        double lo = 0, hi = 0;
        for (int i = 1; i < (int)stations.size(); i++)
            hi = max(hi, (double)(stations[i] - stations[i - 1]));
        for (int round = 0; round < 100; round++) {
            double d = (lo + hi) / 2;                // stays above 0, because hi > 0
            long long needed = 0;                    // at most about 2k + n, as d >= hi / 2
            for (int i = 1; i < (int)stations.size(); i++)
                needed += (long long)ceil((stations[i] - stations[i - 1]) / d) - 1;
            if (needed <= k) hi = d;
            else lo = d;
        }
        return hi;
    }
};

int main() {
    Solution solution;
    vector<int> a = {0, 10, 14}, b = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
    vector<int> c = {23, 24, 36, 39, 46, 56, 57, 65, 84, 98}, d = {0, 100000000};
    assert(fabs(solution.minmaxGasDist(a, 3) - 10.0 / 3) < 1e-6);
    assert(fabs(solution.minmaxGasDist(b, 9) - 0.5) < 1e-6);
    assert(fabs(solution.minmaxGasDist(c, 1) - 14.0) < 1e-6);  // 19 becomes 9.5, 14 stays
    assert(fabs(solution.minmaxGasDist(d, 1000000) - 100000000.0 / 1000001) < 1e-6);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * R) time for R rounds, here 100. R grows like log(G / precision), where G is the largest gap. O(1) extra space.

**Follow-up:** "Why not always cut the largest part in half?" Take gaps 10 and 4 with k = 2. Halving makes 5 and 5, then cuts one 5 into 2.5 and 2.5. The largest part is still 5. Putting both stations in the gap of 10 gives parts of 3.33, so the largest is 4. A heap greedy does work if you cut the **whole gap** again into equal parts: give each new station to the gap whose parts are longest now. That is O(n + k log n).

## Common pitfalls

1. **Rounding `mid` down in a last-yes loop.** With `lo = mid` and `mid = lo + (hi - lo) / 2`, the range `[3, 4]` never shrinks. Use `lo + (hi - lo + 1) / 2`.
2. **`lo` too low for the greedy.** In P8, take weights `[10, 1, 1]` and capacity 5. The code opens a "new day" and loads 10 anyway, so it reports 3 days. With 3 days allowed, it accepts a capacity below 10. Set `lo` to the heaviest weight.
3. **`hi` too tight.** In Koko, `hi = total / h` looks smart. For `[3, 6, 7, 11]` and `h = 8` it is 3, and the true answer is 4. The loop returns `hi` without any warning.
4. **Overflow inside `can(x)`.** A sum of hours, trips or splits can pass 2 billion although every input fits in `int`. Use `long long`, or stop adding once you pass the limit. Prefer `(a - 1) / x + 1` to `(a + x - 1) / x`, whose sum can overflow.
5. **A check that is not monotonic.** "Can I finish in **exactly** h hours?" gives answers that you cannot halve. Rephrase with "at most" or "at least", then argue why a larger x cannot hurt (or cannot help).
6. **Testing `count(x) == k`.** With repeated values, the count can jump from 1 to 3 and skip 2. Find the first x with `count(x) >= k`.
7. **A floating point loop that waits for a tiny width.** For large values, `hi - lo` may never drop below your epsilon. Run a fixed number of rounds.

## Practice list

- [ ] [H-Index II](https://leetcode.com/problems/h-index-ii/) (LeetCode 275, Medium): h works if `citations[n - h] >= h`.
- [ ] [Heaters](https://leetcode.com/problems/heaters/) (LeetCode 475, Medium): search the radius, then check every house with two pointers.
- [ ] [Minimum Speed to Arrive on Time](https://leetcode.com/problems/minimum-speed-to-arrive-on-time/) (LeetCode 1870, Medium): round up every ride except the last one.
- [ ] [Minimum Time to Repair Cars](https://leetcode.com/problems/minimum-time-to-repair-cars/) (LeetCode 2594, Medium): in t minutes a mechanic of rank r repairs `sqrt(t / r)` cars, rounded down.
- [ ] [Maximum Number of Removable Characters](https://leetcode.com/problems/maximum-number-of-removable-characters/) (LeetCode 1898, Medium): for k removals, check that p is still a subsequence.
- [ ] [Maximum Tastiness of Candy Basket](https://leetcode.com/problems/maximum-tastiness-of-candy-basket/) (LeetCode 2517, Medium): Magnetic Force with prices as positions.
- [ ] [Minimize the Maximum Difference of Pairs](https://leetcode.com/problems/minimize-the-maximum-difference-of-pairs/) (LeetCode 2616, Medium): sort, then greedily pair neighbors that differ by at most x.
- [ ] [House Robber IV](https://leetcode.com/problems/house-robber-iv/) (LeetCode 2560, Medium): for a limit x, greedily take every allowed house that is not next to the last one taken.
- [ ] [Maximum Value at a Given Index in a Bounded Array](https://leetcode.com/problems/maximum-value-at-a-given-index-in-a-bounded-array/) (LeetCode 1802, Medium): the cheapest array falls by 1 on each side of the peak, but never below 1.
- [ ] [Separate Squares I](https://leetcode.com/problems/separate-squares-i/) (LeetCode 3453, Medium): search the line height as a real number.
- [ ] [Ugly Number III](https://leetcode.com/problems/ugly-number-iii/) (LeetCode 1201, Medium): P15 with inclusion-exclusion over three numbers.
- [ ] [Maximum Running Time of N Computers](https://leetcode.com/problems/maximum-running-time-of-n-computers/) (LeetCode 2141, Hard): t minutes work if the sum of `min(battery, t)` is at least `n * t`.
- [ ] [Maximize the Minimum Powered City](https://leetcode.com/problems/maximize-the-minimum-powered-city/) (LeetCode 2528, Hard): add missing power as far right as it still helps, and track it with a [difference array](../05-core-patterns/07-difference-array-and-sweep-line.md).
- [ ] [Kth Smallest Product of Two Sorted Arrays](https://leetcode.com/problems/kth-smallest-product-of-two-sorted-arrays/) (LeetCode 2040, Hard): count products up to x, with care for negative numbers.

## Interview questions

<details>
<summary><strong>Q1. When can you binary search on the answer?</strong></summary>

I need a range that contains the answer and a yes or no check for any candidate. The check must be monotonic: it flips at most once as the candidate grows. I usually prove that by saying that a plan for x is also a plan for x + 1. Then I search for the border between no and yes.

</details>

<details>
<summary><strong>Q2. In the shipping problem, why is it right to load each day as full as possible?</strong></summary>

Compare my greedy with any valid plan, day by day. After day 1, the greedy has shipped at least as many packages, because it took all that fit. Now suppose it is not behind after some day. The packages that the other plan ships next, minus those I already shipped, form a block that fits in one day. So I am not behind after the next day either, and I never need more days.

</details>

<details>
<summary><strong>Q3. When finding the k-th smallest, you test numbers that are not in the set. Why is the result in the set?</strong></summary>

I return the smallest x with `count(x) >= k`. So `count(x - 1)` is smaller than k, which means the count went up at x. The count only goes up at values that exist in the set. Therefore x is one of them.

</details>

<details>
<summary><strong>Q4. What is the time complexity, and does a very large range matter?</strong></summary>

It is the cost of one check times log2 of the range size. A range of 10^9 needs about 30 checks and 10^18 about 60, so a wide range is cheap. The real risks are overflow with a huge candidate and a bound that is too tight. The follow-up is often "can you drop the log factor?", and that needs a problem-specific idea.

</details>

<details>
<summary><strong>Q5. Split Array Largest Sum also has a DP solution. Which do you choose?</strong></summary>

With non-negative numbers I choose binary search, which is O(n log S) time and O(1) space. The straightforward DP is O(n^2 * k) time. I would switch to DP if numbers could be negative, or if the goal were the sum of a cost over all parts, because the greedy check no longer works then.

</details>

<details>
<summary><strong>Q6. How do you binary search when the answer is a real number?</strong></summary>

I keep two real bounds and set `lo = mid` or `hi = mid`. I run a fixed number of rounds, for example 100, because every round halves the width. I do not wait for the width to fall below a tiny epsilon, since large doubles are too far apart for that. In tests I compare with a tolerance.

</details>
