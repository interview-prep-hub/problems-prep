# Prefix Sums

> **Level:** Beginner · **Priority:** T1 · **Time:** 270 min · **Read first:** [Arrays from zero](../02-arrays-strings-hashing/01-arrays-from-zero.md), [Hash tables from zero](../02-arrays-strings-hashing/03-hash-tables-from-zero.md) · **Next:** [Difference arrays and sweep line](07-difference-array-and-sweep-line.md)

A prefix sum is a running total that you save, so that you can get the sum of any range with one subtraction. The same idea, joined with a hash map, counts and measures subarrays even when the values are negative.

## Quick revision

- A **prefix** is a start part of an array. `prefix[i]` is the sum of the **first i elements**, so `prefix[0] = 0` and the array has size `n + 1`.
- Sum of indexes `l` to `r`, both included: `prefix[r + 1] - prefix[l]`.
- Build in O(n). Each range query then takes O(1). The data must not change between queries.
- A **subarray** (a part with no gaps) is the difference of two prefixes. "Subarray with sum k" means "an earlier prefix equals `current - k`".
- **Count** subarrays: the map holds how many times each prefix appeared. Start with `{0: 1}`.
- **Longest** subarray: the map holds the **first** position of each prefix. Start with `{0: 0}`.
- **Shortest** subarray: the map holds the **latest** position of each prefix.
- **Divisible by k:** two prefixes with the same remainder. In C++, fix negative remainders with `((x % k) + k) % k`.
- **Equal numbers of two things:** give them +1 and -1, then look for sum 0.
- **XOR:** the XOR of `l..r` is `px[r + 1] ^ px[l]`.
- **Even or odd counts of letters:** keep one bit per letter in a prefix mask. Equal masks mean that every count between them is even.
- **2D:** `sum = P[r2+1][c2+1] - P[r1][c2+1] - P[r2+1][c1] + P[r1][c1]`.
- **Rectangle searches:** fix a top row and a bottom row. The problem becomes a 1D array of column sums.
- Max and min **cannot be subtracted**. A prefix max only answers questions about a prefix.
- Use `long long` for sums.

## How to recognize it

Ask these questions.

1. Is the question about a **contiguous range** (one with no gaps): a subarray, a substring or a rectangle?
2. Can you get the range answer by **removing the start part** from a longer part? Sums, counts, XOR and parity allow this.
3. Does the data **stay the same** while you ask?
4. Do you need **many ranges**: many queries, or a search over all subarrays?

Four yes answers mean prefix sums. For a search over all subarrays, ask one more: **what exact earlier prefix would make a good subarray end here?** If you can name it, add a hash map.

| Words in the problem | What they tell you |
|---|---|
| "sum between index left and right", many queries | A prefix array |
| "how many items in the range satisfy ..." | Prefix **count**: add 1 for each good item |
| "sum of the elements inside the rectangle" | 2D prefix sums |
| "number of subarrays with sum equal to k", negative values | Prefix sum + map of counts |
| "longest subarray" with an exact sum or balance | Prefix sum + map of first positions |
| "smallest subarray to remove so that the rest ..." | Work out what the removed part must sum to. Map of latest positions |
| "divisible by k", "multiple of k" | Prefix remainders |
| "equal number of 0 and 1", "as many x as y" | Change to +1 and -1, look for sum 0 |
| "XOR of the subarray" | Prefix XOR |
| "each letter an even number of times", "can be rearranged into a palindrome" | Prefix parity mask (parity means even or odd) |
| "sum on the left equals sum on the right" | One total and one running sum |
| "max on the left", "everything except index i" | Prefix and suffix arrays |
| "submatrices with sum equal to target" | Fix two rows, then use the 1D method |
| "largest sum no larger than k", negative values | Prefix sums + an ordered set (a set that keeps its values sorted) |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Values change between range queries | [Fenwick tree](../12-advanced-data-structures/03-fenwick-tree.md) or [segment tree](../12-advanced-data-structures/01-segment-tree.md) | One change would force you to rebuild many prefix values, O(n) for each change. |
| Many "add v to every item in a range", values read at the end | [Difference array](07-difference-array-and-sweep-line.md) | It is the reverse tool: cheap range changes instead of cheap range reads. |
| Minimum or maximum of any range | [Sparse table](../12-advanced-data-structures/04-sparse-table-and-rmq.md) | You cannot subtract a prefix minimum. |
| Longest or shortest subarray, all values non-negative, a limit on the sum | [Variable sliding window](05-sliding-window-variable.md) | The sum never falls as the window grows, so two pointers work with O(1) space. |
| Every window has the same size k | [Fixed sliding window](04-sliding-window-fixed.md) | One running sum is enough. |
| **Count** subarrays with a sum **between** two limits, negative values | [Merge sort](../04-sorting-searching/02-merge-sort.md) on the prefix sums | Many different earlier prefixes are good, so one hash lookup cannot count them. |
| Largest subarray sum, no other rule | [Kadane's algorithm](08-kadane-and-subarray-dp.md) | One pass with two numbers. |
| **Shortest** subarray with sum **at least** k, negative values | [Monotonic queue](13-monotonic-queue.md) on the prefix sums | "At least" is not one exact value, so a hash map cannot look it up. |
| A **subsequence** (gaps allowed) with sum k | [0/1 knapsack](../09-dynamic-programming/04-zero-one-knapsack.md) | The chosen items are not one range, so no difference of two prefixes describes them. |
| Two single elements that add to a target | [Hashing patterns](../02-arrays-strings-hashing/04-hashing-patterns.md) | You look up a value, not a prefix. |

## 1. The idea in plain English

A car has a meter that shows the total distance it has ever driven. To find the length of one trip, you do not add up every metre. You subtract the reading at the start from the reading at the end.

A prefix sum is that meter for an array.

```text
index     :       0    1    2    3    4
nums      :       3    1   -2    5    4
prefix    :  0    3    4    2    7   11
             ^ nothing added yet
```

You want the sum of indexes 1 to 3, which is `1 + (-2) + 5 = 4`.

- The total up to and including index 3 is 7.
- That total also contains the part before index 1, which is 3.
- Remove it: `7 - 3 = 4`.

The work is one subtraction, however long the range is. With `n` numbers and `q` queries, adding each range by hand costs O(n * q). Prefix sums cost O(n) to build plus O(q) for all queries.

## 2. The off-by-one: use size n + 1

Define it exactly: **`prefix[i]` is the sum of the first `i` elements**, so of indexes `0` to `i - 1`.

| You want | Formula |
|---|---|
| Sum of indexes `l` to `r`, both included | `prefix[r + 1] - prefix[l]` |
| Sum of indexes `l` to `r - 1` | `prefix[r] - prefix[l]` |
| Sum strictly left of index `i` | `prefix[i]` |
| Sum strictly right of index `i` | `prefix[n] - prefix[i + 1]` |

Check with the picture above: indexes 0 to 2 give `prefix[3] - prefix[0] = 2 - 0 = 2`.

Why the extra 0 at the front? With an array of size `n`, a range that starts at index 0 has no earlier value to subtract. You would need an `if`. The leading 0 is the sum of the **empty prefix**, and it removes that special case.

```cpp compile
vector<long long> buildPrefix(const vector<int>& nums) {
    vector<long long> prefix(nums.size() + 1, 0);
    for (int i = 0; i < (int)nums.size(); i++) prefix[i + 1] = prefix[i] + nums[i];
    return prefix;
}

// Sum of nums[left..right], both included. Needs 0 <= left <= right < n.
long long rangeSum(const vector<long long>& prefix, int left, int right) {
    return prefix[right + 1] - prefix[left];
}
```

The type is `long long` because 100,000 values of 1,000,000,000 add up to far more than an `int` can hold.

## 3. Prefix sum plus hash map

Now there are no queries. You must search all subarrays for the sum `k`. The subarray `l..r` has sum `k` when:

```text
prefix[r + 1] - prefix[l] = k      which is the same as      prefix[l] = prefix[r + 1] - k
```

So walk from left to right. At each position, ask: **how many earlier prefixes equal `current - k`?** A [hash map](../02-arrays-strings-hashing/03-hash-tables-from-zero.md) answers that in O(1) on average. Negative values do no harm, because nothing here assumes that the sum only grows.

Trace `nums = [1, -1, 1, 1]`, `k = 1`. The map is `prefix value: how many times seen`.

| Value | Prefix | Look up prefix - k | Found | Count | Map after storing |
|---|---|---|---|---|---|
| start | 0 | | | 0 | `{0:1}` |
| 1 | 1 | 0 | 1 | 1 | `{0:1, 1:1}` |
| -1 | 0 | -1 | 0 | 1 | `{0:2, 1:1}` |
| 1 | 1 | 0 | 2 | 3 | `{0:2, 1:2}` |
| 1 | 2 | 1 | 2 | 5 | `{0:2, 1:2, 2:1}` |

The answer is 5. The full code is in [How to solve any problem](../00-start-here/05-how-to-solve-any-problem.md), as [Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) (LeetCode 560).

**What you store depends on the question.**

| Question | Map value | Starts as | Why | Solved in |
|---|---|---|---|---|
| How many subarrays? | Number of times seen | `{0: 1}` | Every earlier match is a different subarray | P7, P9, P14 |
| Longest subarray? | First position | `{0: 0}` | The earliest start gives the longest piece | P8, P12 |
| Shortest subarray? | Latest position | `{0: 0}` | The latest start gives the shortest piece | P11 |
| Is there one of length at least 2? | First position | `{0: 0}` | The earliest start has the best chance to be long enough | P10 |

Here a **position** is the number of elements in the prefix. The entry for `0` is the empty prefix. Without it, you miss every subarray that starts at index 0.

## 4. Remainders and modulo tricks

**Rule:** the difference `a - b` is divisible by `k` **exactly when** `a` and `b` leave the same remainder (from `0` to `k - 1`) after division by `k`.

- Same remainder `t`: `a = x*k + t` and `b = y*k + t`, so `a - b = (x - y)*k`.
- Difference `m*k`: `a = b + m*k`, and adding a multiple of `k` does not change a remainder.

So "subarray sum divisible by k" becomes "two prefixes with the same remainder".

**The C++ trap.** In C++, `-1 % 5` is `-1`, not `4`. Take `nums = [-1, 5]` with `k = 5`:

```text
prefix                    :  0   -1    4
prefix % 5 in C++         :  0   -1    4     no two are equal, so [5] is missed
((prefix % 5) + 5) % 5    :  0    4    4     the two 4s find [5]
```

The `%` operator is called **modulo**. You may apply it while you add, `rem = (rem + value % k + k) % k`, so the running number stays below `k`. The middle step can reach almost `3k`, so make `rem` a `long long` when `k` is near 10^9.

If the piece must leave the remainder `need` (from `0` to `k - 1`), the earlier prefix must have the remainder `(rem - need + k) % k`.

## 5. Turn 0 and 1 into -1 and +1

"As many 0s as 1s" is a rule about two counts. Replace each 0 by -1. Now the sum of a piece is `(number of ones) - (number of zeros)`, and the rule is just **sum = 0**.

```text
original :  0   1   1   0   1
changed  : -1  +1  +1  -1  +1
balance  : -1   0   1   0   1
```

The same trick works for any two groups: +1 for one, -1 for the other, 0 for the rest. "More x than y" means a sum above 0. The **median** is the middle value after sorting (for an even count, take here the left one of the two middle values). For a question about the median `m`, give +1 to values above `m`, -1 to values below `m`, and 0 to `m` itself. If all values are different, a subarray has median `m` exactly when it contains `m` and its new sum is 0 or 1.

## 6. Prefix XOR

**XOR** (`^` in C++) compares two numbers bit by bit and gives 1 where the bits differ. Two facts matter: `a ^ a = 0` and `a ^ 0 = a`. So XOR with the same value a second time removes it.

Let `px[i]` be the XOR of the first `i` elements. Then the XOR of `l..r` is `px[r + 1] ^ px[l]`, because the shared start part appears twice and disappears.

```text
nums :      5    6    3
px   :  0   5    3    0
XOR of indexes 1..2 = 6 ^ 3 = 5,  and  px[3] ^ px[1] = 0 ^ 5 = 5
```

More about bits is in [Bit manipulation](17-bit-manipulation.md).

## 7. Prefix bitmask: one parity bit per letter

**Parity** means "even or odd". A **bitmask** is an integer whose bits are used as separate yes or no flags. Give each letter one bit. The bit is 1 if the letter has appeared an odd number of times so far. Letters are numbered `a = 0`, `b = 1` and so on. The expression `1 << letter` is a number with only that one bit set. So reading a letter flips its bit with `mask ^= 1 << letter`.

```text
text       :        a    b    a    b
bits (b a) :  00   01   11   10   00
```

A **substring** is a part of a string with no gaps. The parity of the counts inside a substring is the XOR of the masks at its two ends. So:

- **Every letter even** in the substring: the two masks are **equal**.
- **At most one letter odd** (so the letters can be rearranged into a palindrome, a text that reads the same both ways): the masks are equal or **differ in exactly one bit**. With `L` letters, look up `L + 1` masks at each position.

## 8. Prefix and suffix arrays

A **suffix** is an end part of an array. Many problems ask about everything to the left of `i` and everything to the right of `i`. Build one array from each side.

```text
nums       :  2   5   1   4
prefix max :  2   5   5   5
suffix max :  5   5   4   4
```

For [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/), the answer at `i` is the product on the left times the product on the right, with no division. More problems of this family are in [Left and right scans](22-left-and-right-scans.md).

Which running values can answer a range **in the middle** of the array?

| Running value | Range from two prefixes? | Reason |
|---|---|---|
| Sum, count, count of each letter | Yes, subtract | Subtraction undoes addition |
| XOR | Yes, XOR | XOR undoes itself |
| Product | Only with care | A zero cannot be divided away, and the product overflows quickly |
| Max, min, gcd (greatest common divisor), AND, OR | Not from two values | They cannot be undone. For AND and OR, you can keep a prefix count for each bit |

## 9. 2D prefix sums and inclusion-exclusion

Let `P[r][c]` be the sum of the first `r` rows and first `c` columns: the rectangle from the top left corner. Like in 1D, `P` has one extra row and one extra column of zeros.

```text
grid              P
2  1  3           0   0   0   0
4  0  5           0   2   3   6
1  6  2           0   6   7  15
                  0   7  14  24
```

You want the rectangle D below.

```text
             c1 .. c2
          +-----+----------+
          |  A  |    B     |      rows above r1
          +-----+----------+
r1 .. r2  |  C  |    D     |      the wanted rows
          +-----+----------+
```

Start with the big rectangle `A + B + C + D`. Remove the top part `A + B`. Remove the left part `A + C`. Now `A` is removed twice, so add it back once. This "add, subtract, add back what you subtracted twice" is called **inclusion-exclusion**.

```text
D = P[r2+1][c2+1] - P[r1][c2+1] - P[r2+1][c1] + P[r1][c1]
```

For rows 1..2 and columns 1..2: `24 - 6 - 7 + 2 = 13`. By hand, `0 + 5 + 6 + 2 = 13`.

Building `P` uses the same picture. Two smaller rectangles overlap, so remove the overlap once:

```text
P[r+1][c+1] = grid[r][c] + P[r][c+1] + P[r+1][c] - P[r][c]
```

## 10. Search all rectangles: fix two rows

To search every rectangle, choose a top row and a bottom row. Squash the rows between them into one array: `colSum[c]` is the sum of column `c` in those rows.

```text
rows 0..1 of    1   0   1
                0  -2   3
colSum          1  -2   4
```

A rectangle between these two rows is now a **subarray** of `colSum`, so every 1D method works on it. When you move the bottom row down by one, add only the new row to `colSum`. With `R` rows and `C` columns, there are about `R * R / 2` row pairs, each with a 1D problem of length `C`.

## 11. Solved problems

### P1. Range Sum Query - Immutable ([LeetCode 303](https://leetcode.com/problems/range-sum-query-immutable/), Easy)

**Problem:** Build an object from an integer array. It must then answer many calls `sumRange(left, right)`: the sum of that range, both ends included. There are at most 10,000 values, each at most 100,000 in size.

**Example:** `nums = [-2, 0, 3, -5, 2, -1]`: `sumRange(0, 2)` is `1`, and `sumRange(2, 5)` is `-1`.

**Pattern:** Prefix sum

**How to recognize it:** "Immutable" means the array never changes. "Many calls" asks for work done once, before the first query.

**Brute force:** Add up the range in each call: O(n) for each query, O(n * q) for q queries.

**Key idea:** Build the prefix array in the constructor. Each query is then one subtraction.

**Dry run:** `prefix = [0, -2, -2, 1, -4, -2, -3]`.

| Query | Formula | Result |
|---|---|---|
| (0, 2) | `prefix[3] - prefix[0] = 1 - 0` | 1 |
| (2, 5) | `prefix[6] - prefix[2] = -3 - (-2)` | -1 |
| (0, 5) | `prefix[6] - prefix[0] = -3 - 0` | -3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class NumArray {
public:
    NumArray(vector<int>& nums) : prefix(nums.size() + 1, 0) {
        for (int i = 0; i < (int)nums.size(); i++) prefix[i + 1] = prefix[i] + nums[i];
    }
    int sumRange(int left, int right) {
        return (int)(prefix[right + 1] - prefix[left]);  // the limits keep the answer in int
    }
private:
    vector<long long> prefix;  // prefix[i] = sum of the first i elements
};

int main() {
    vector<int> nums = {-2, 0, 3, -5, 2, -1};
    NumArray numArray(nums);
    assert(numArray.sumRange(0, 2) == 1);
    assert(numArray.sumRange(2, 5) == -1);
    assert(numArray.sumRange(0, 5) == -3);
    assert(numArray.sumRange(3, 3) == -5);  // a range of one element
    vector<int> one = {7};
    assert(NumArray(one).sumRange(0, 0) == 7);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time to build and O(1) for each query. O(n) space for the prefix array.

**Follow-up:** "What if values can change?" Then use a [Fenwick tree](../12-advanced-data-structures/03-fenwick-tree.md): O(log n) for an update and for a query.

### P2. Find the Highest Altitude ([LeetCode 1732](https://leetcode.com/problems/find-the-highest-altitude/), Easy)

**Problem:** A rider starts at altitude 0. `gain[i]` is the change in altitude from point `i` to point `i + 1`. Return the highest altitude of any point.

**Example:** `gain = [3, -1, 4, -8, 2]` gives the altitudes `0, 3, 2, 6, -2, 0`, so the answer is `6`.

**Pattern:** Prefix sum

**How to recognize it:** You get the **changes** and need the **values**. A value is the running total of the changes.

**Key idea:** Keep one running total and the largest total seen. You never need an old prefix again, so no array is needed.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int largestAltitude(vector<int>& gain) {
        int altitude = 0, highest = 0;  // the start point counts too
        for (int change : gain) {       // at most 100 changes of size 100, so int is enough
            altitude += change;
            highest = max(highest, altitude);
        }
        return highest;
    }
};

int main() {
    Solution solution;
    vector<int> a = {3, -1, 4, -8, 2}, falling = {-4, -3, -2}, one = {100};
    assert(solution.largestAltitude(a) == 6);
    assert(solution.largestAltitude(falling) == 0);  // the start is the highest point
    assert(solution.largestAltitude(one) == 100);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time for one pass. O(1) space.

**Edge cases:** a road that only goes down. Starting `highest` at the first gain would be wrong.

### P3. Find Pivot Index ([LeetCode 724](https://leetcode.com/problems/find-pivot-index/), Easy)

**Problem:** Return the leftmost index where the sum of all elements to its left equals the sum of all elements to its right. The element itself belongs to neither side. Return -1 if there is none.

**Example:** `nums = [2, 3, -1, 8, 4]` gives `3`: left of the 8 is `2 + 3 - 1 = 4`, and right of it is `4`.

**Pattern:** Prefix sum

**How to recognize it:** Every index compares "everything before me" with "everything after me". Both are range sums.

**Brute force:** Add both sides again for every index: O(n^2).

**Key idea:** `right = total - left - nums[i]`. So you need the total once and one running `left`.

**Dry run:** the total is 16.

| i | nums[i] | left | right = 16 - left - nums[i] | Equal? |
|---|---|---|---|---|
| 0 | 2 | 0 | 14 | no |
| 1 | 3 | 2 | 11 | no |
| 2 | -1 | 5 | 12 | no |
| 3 | 8 | 4 | 4 | yes, return 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int pivotIndex(vector<int>& nums) {
        long long total = accumulate(nums.begin(), nums.end(), 0LL);
        long long left = 0;
        for (int i = 0; i < (int)nums.size(); i++) {
            if (left == total - left - nums[i]) return i;
            left += nums[i];  // add after the check: nums[i] is not part of its own left side
        }
        return -1;
    }
};

int main() {
    Solution solution;
    vector<int> a = {2, 3, -1, 8, 4}, none = {1, 2, 3}, edge = {2, 1, -1}, zeros = {0, 0, 0};
    assert(solution.pivotIndex(a) == 3);
    assert(solution.pivotIndex(none) == -1);
    assert(solution.pivotIndex(edge) == 0);   // the empty left side has sum 0
    assert(solution.pivotIndex(zeros) == 0);  // many pivots: return the leftmost
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, with one pass for the total and one for the search. O(1) space.

**Edge cases:** the pivot at either end, and negative values. Negative values rule out any early stop.

### P4. Count Vowel Strings in Ranges ([LeetCode 2559](https://leetcode.com/problems/count-vowel-strings-in-ranges/), Medium)

**Problem:** You get a list of non-empty lowercase words and queries `[l, r]`. For each query, count the words at indexes `l..r` that start **and** end with a vowel (a, e, i, o, u).

**Example:** `words = ["area", "book", "ink", "ohio", "e"]`, queries `[[0,2], [1,4], [4,4]]` gives `[1, 2, 1]`. The good words are "area", "ohio" and "e".

**Pattern:** Prefix sum

**How to recognize it:** Many range queries on a fixed list, and each asks "how many in this range are good". A count is a sum of ones and zeros.

**Brute force:** Check every word of every range: O(n * q).

**Key idea:** Turn each word into 1 (good) or 0. Take prefix sums of these numbers.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> vowelStrings(vector<string>& words, vector<vector<int>>& queries) {
        const string vowels = "aeiou";
        vector<int> prefix(words.size() + 1, 0);  // a count is at most n, so int is enough
        for (int i = 0; i < (int)words.size(); i++) {
            bool good = vowels.find(words[i].front()) != string::npos &&
                        vowels.find(words[i].back()) != string::npos;
            prefix[i + 1] = prefix[i] + (good ? 1 : 0);
        }
        vector<int> answer;
        for (const vector<int>& query : queries) {
            answer.push_back(prefix[query[1] + 1] - prefix[query[0]]);
        }
        return answer;
    }
};

int main() {
    Solution solution;
    vector<string> words = {"area", "book", "ink", "ohio", "e"};
    vector<vector<int>> queries = {{0, 2}, {1, 4}, {4, 4}};
    assert(solution.vowelStrings(words, queries) == vector<int>({1, 2, 1}));
    vector<string> bad = {"bab"};
    vector<vector<int>> only = {{0, 0}};
    assert(solution.vowelStrings(bad, only) == vector<int>({0}));  // a vowel inside does not count
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + q) time, because each word needs only its two end letters and each query is one subtraction. O(n) extra space, not counting the answer.

**Edge cases:** a word of one letter, where the start and the end are the same letter.

### P5. Range Sum Query 2D - Immutable ([LeetCode 304](https://leetcode.com/problems/range-sum-query-2d-immutable/), Medium)

**Problem:** Build an object from a matrix. It must answer many calls `sumRegion(row1, col1, row2, col2)`: the sum of the rectangle with those two corners. Each call must take O(1). The matrix is at most 200 by 200, with values at most 10,000 in size.

**Example:** For the grid in section 9, `sumRegion(1, 1, 2, 2)` is `13`.

**Pattern:** Prefix sum

**How to recognize it:** A fixed matrix, many rectangle sums, and a demand for O(1) per query.

**Brute force:** Add all cells of the rectangle in each call: O(m * n) for each query.

**Key idea:** The 2D prefix table with one extra row and column, and inclusion-exclusion.

**Dry run:** with `P` from section 9.

| Query | Big - top - left + corner | Result |
|---|---|---|
| (1,1,2,2) | `24 - 6 - 7 + 2` | 13 |
| (0,0,2,2) | `24 - 0 - 0 + 0` | 24 |
| (0,1,1,2) | `15 - 0 - 6 + 0` | 9 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class NumMatrix {
public:
    NumMatrix(vector<vector<int>>& matrix) {
        int rows = matrix.size(), cols = matrix[0].size();
        P.assign(rows + 1, vector<long long>(cols + 1, 0));
        for (int r = 0; r < rows; r++)
            for (int c = 0; c < cols; c++)
                P[r + 1][c + 1] = matrix[r][c] + P[r][c + 1] + P[r + 1][c] - P[r][c];
    }
    int sumRegion(int row1, int col1, int row2, int col2) {
        return (int)(P[row2 + 1][col2 + 1] - P[row1][col2 + 1]
                     - P[row2 + 1][col1] + P[row1][col1]);  // corner was removed twice
    }
private:
    vector<vector<long long>> P;  // P[r][c] = sum of the first r rows and c columns
};

int main() {
    vector<vector<int>> grid = {{2, 1, 3}, {4, 0, 5}, {1, 6, 2}};
    NumMatrix numMatrix(grid);
    assert(numMatrix.sumRegion(1, 1, 2, 2) == 13);
    assert(numMatrix.sumRegion(0, 0, 2, 2) == 24);  // the whole grid
    assert(numMatrix.sumRegion(0, 1, 1, 2) == 9);   // touches the top edge
    assert(numMatrix.sumRegion(2, 0, 2, 0) == 1);   // one cell
    vector<vector<int>> single = {{-5}};
    assert(NumMatrix(single).sumRegion(0, 0, 0, 0) == -5);
    cout << "All tests passed\n";
}
```

**Complexity:** O(m * n) time to build and O(1) for each query. O(m * n) space.

**Edge cases:** rectangles on the top or left edge. The extra zeros handle them with no `if`.

### P6. Matrix Block Sum ([LeetCode 1314](https://leetcode.com/problems/matrix-block-sum/), Medium)

**Problem:** For each cell `(i, j)` of a matrix, return the sum of all cells at most `k` rows and at most `k` columns away from it, staying inside the matrix. Both sides are at most 100, and values are 1 to 100.

**Example:** `mat = [[1,2,3],[4,5,6],[7,8,9]]`, `k = 1` gives `[[12,21,16],[27,45,33],[24,39,28]]`. The corner cell gets `1 + 2 + 4 + 5 = 12`.

**Pattern:** Prefix sum

**How to recognize it:** Every cell asks for the sum of a rectangle around it. That is one 2D range query per cell.

**Brute force:** Add each block cell by cell: O(m * n * min(m, 2k+1) * min(n, 2k+1)).

**Key idea:** Build the 2D prefix table. For each cell, **clamp** the block to the matrix (push each edge back inside) and run one query.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<vector<int>> matrixBlockSum(vector<vector<int>>& mat, int k) {
        int m = mat.size(), n = mat[0].size();
        vector<vector<int>> P(m + 1, vector<int>(n + 1, 0));  // total is at most 10^6
        for (int r = 0; r < m; r++)
            for (int c = 0; c < n; c++)
                P[r + 1][c + 1] = mat[r][c] + P[r][c + 1] + P[r + 1][c] - P[r][c];
        vector<vector<int>> answer(m, vector<int>(n, 0));
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                int top = max(0, i - k), left = max(0, j - k);
                int bottom = min(m, i + k + 1), right = min(n, j + k + 1);  // one past the block
                answer[i][j] = P[bottom][right] - P[top][right] - P[bottom][left] + P[top][left];
            }
        }
        return answer;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> mat = {{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};
    assert(solution.matrixBlockSum(mat, 1) ==
           (vector<vector<int>>{{12, 21, 16}, {27, 45, 33}, {24, 39, 28}}));
    assert(solution.matrixBlockSum(mat, 2) == (vector<vector<int>>(3, vector<int>(3, 45))));
    vector<vector<int>> row = {{1, 2, 3}};  // not square
    assert(solution.matrixBlockSum(row, 1) == (vector<vector<int>>{{3, 6, 5}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(m * n) time, for the table and one O(1) query per cell. O(m * n) space.

**Edge cases:** `k` larger than the matrix, and one single row.

### P7. Count Subarrays With XOR Equal to K (Classic, Medium)

**Problem:** Given non-negative integers and a non-negative `k`, count the subarrays whose XOR is exactly `k`.

**Example:** `nums = [3, 0, 5, 6]`, `k = 3` gives `4`: `[3]`, `[3, 0]`, `[5, 6]` and `[0, 5, 6]`.

**Pattern:** Prefix sum with hash map

**How to recognize it:** "Count subarrays" with an exact target. XOR can be undone, so a subarray is the XOR of two prefixes. A window fails, because a new element can move the XOR up or down.

**Brute force:** Try every start and extend the end with a running XOR: O(n^2).

**Key idea:** You need `px_now ^ px_earlier = k`. XOR both sides with `px_now`: `px_earlier = px_now ^ k`. Count how often that value has appeared.

**Dry run:** `k = 3`.

| Value | px | Look up px ^ 3 | Found | Count | Map after |
|---|---|---|---|---|---|
| start | 0 | | | 0 | `{0:1}` |
| 3 | 3 | 0 | 1 | 1 | `{0:1, 3:1}` |
| 0 | 3 | 0 | 1 | 2 | `{0:1, 3:2}` |
| 5 | 6 | 5 | 0 | 2 | `{0:1, 3:2, 6:1}` |
| 6 | 0 | 3 | 2 | 4 | `{0:2, 3:2, 6:1}` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long countSubarraysWithXor(const vector<int>& nums, int k) {
    unordered_map<int, long long> seen;  // prefix XOR -> how many earlier prefixes have it
    seen[0] = 1;                         // the empty prefix
    int px = 0;
    long long count = 0;                 // the number of subarrays can pass the int range
    for (int value : nums) {
        px ^= value;
        auto found = seen.find(px ^ k);
        if (found != seen.end()) count += found->second;
        seen[px]++;  // after the lookup, so k = 0 cannot count an empty subarray
    }
    return count;
}

int main() {
    assert(countSubarraysWithXor({3, 0, 5, 6}, 3) == 4);
    assert(countSubarraysWithXor({4, 2, 2, 6, 4}, 6) == 4);
    assert(countSubarraysWithXor({}, 0) == 0);
    assert(countSubarraysWithXor({0, 0}, 0) == 3);  // each zero, and both together
    assert(countSubarraysWithXor({7, 7}, 0) == 1);  // only the pair cancels
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time on average, because each hash map step is O(1) on average. The worst case is O(n^2). O(n) space.

**Follow-up:** "Only answer XOR of given ranges." No map is needed: use the `px` array, as in [XOR Queries of a Subarray](https://leetcode.com/problems/xor-queries-of-a-subarray/).

### P8. Contiguous Array ([LeetCode 525](https://leetcode.com/problems/contiguous-array/), Medium)

**Problem:** In an array of 0s and 1s, find the length of the longest subarray with as many 0s as 1s.

**Example:** `nums = [0, 0, 1, 0, 1, 1, 1]` gives `6`: the first six elements hold three of each.

**Pattern:** Prefix sum with hash map

**How to recognize it:** "Equal number of 0 and 1" becomes "sum 0" after you change 0 to -1. "Longest" means: remember first positions.

**Brute force:** Try every start, extend the end and keep both counts: O(n^2).

**Key idea:** Keep a running balance. If the same balance appears at two positions, the piece between them added 0 in total.

**Dry run:** length is the number of elements read.

| Length | Step | Balance | First seen at | Piece length | Best |
|---|---|---|---|---|---|
| 1 | -1 | -1 | new, store 1 | | 0 |
| 2 | -1 | -2 | new, store 2 | | 0 |
| 3 | +1 | -1 | 1 | 2 | 2 |
| 4 | -1 | -2 | 2 | 2 | 2 |
| 5 | +1 | -1 | 1 | 4 | 4 |
| 6 | +1 | 0 | 0 (the start) | 6 | 6 |
| 7 | +1 | 1 | new, store 7 | | 6 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int findMaxLength(vector<int>& nums) {
        unordered_map<int, int> first;  // balance -> shortest prefix length that has it
        first[0] = 0;
        int balance = 0, best = 0;
        for (int i = 0; i < (int)nums.size(); i++) {
            balance += nums[i] == 1 ? 1 : -1;
            auto found = first.find(balance);
            if (found == first.end()) first[balance] = i + 1;
            else best = max(best, i + 1 - found->second);  // never overwrite the first position
        }
        return best;
    }
};

int main() {
    Solution solution;
    vector<int> a = {0, 0, 1, 0, 1, 1, 1}, pair01 = {0, 1}, ones = {1, 1, 1};
    vector<int> middle = {0, 1, 1, 1, 1, 1, 0, 0, 0};
    assert(solution.findMaxLength(a) == 6);
    assert(solution.findMaxLength(pair01) == 2);
    assert(solution.findMaxLength(ones) == 0);    // no balance repeats
    assert(solution.findMaxLength(middle) == 6);  // the best piece does not start at index 0
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time on average (O(n^2) in the worst case of the hash map). O(n) space.

**Follow-up:** "Remove the hash map." The balance stays between `-n` and `n`, so an array of size `2n + 1`, indexed by `balance + n`, gives O(n) time in the worst case.

### P9. Subarray Sums Divisible by K ([LeetCode 974](https://leetcode.com/problems/subarray-sums-divisible-by-k/), Medium)

**Problem:** Count the non-empty subarrays whose sum is divisible by `k`, where `k >= 2`. Values may be negative.

**Example:** `nums = [4, 5, 0, -2, -3, 1]`, `k = 5` gives `7`. Two of them are `[5]` and `[-2, -3]`.

**Pattern:** Prefix sum with hash map

**How to recognize it:** "Count subarrays" and "divisible by k". Divisibility of a difference means equal remainders.

**Brute force:** Check the running sum from every start: O(n^2).

**Key idea:** Count earlier prefixes with the **same remainder**. Remainders are `0` to `k - 1`, so a plain array replaces the hash map.

**Dry run:** `count[r]` is the number of earlier prefixes with remainder `r`.

| Value | Prefix | Remainder | Earlier with it | Total |
|---|---|---|---|---|
| start | 0 | 0 | | 0 |
| 4 | 4 | 4 | 0 | 0 |
| 5 | 9 | 4 | 1 | 1 |
| 0 | 9 | 4 | 2 | 3 |
| -2 | 7 | 2 | 0 | 3 |
| -3 | 4 | 4 | 3 | 6 |
| 1 | 5 | 0 | 1 (the empty prefix) | 7 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int subarraysDivByK(vector<int>& nums, int k) {
        vector<int> count(k, 0);
        count[0] = 1;  // the empty prefix
        int rem = 0, total = 0;  // n <= 30000, so total <= about 4.5 * 10^8
        for (int value : nums) {
            rem = ((rem + value % k) % k + k) % k;  // C++ % can be negative
            total += count[rem];
            count[rem]++;
        }
        return total;
    }
};

int main() {
    Solution solution;
    vector<int> a = {4, 5, 0, -2, -3, 1}, single = {5}, negative = {-1, 5}, zeros = {0, 0};
    assert(solution.subarraysDivByK(a, 5) == 7);
    assert(solution.subarraysDivByK(single, 9) == 0);
    assert(solution.subarraysDivByK(negative, 5) == 1);  // needs the remainder fix
    assert(solution.subarraysDivByK(zeros, 2) == 3);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + k) time: one pass, plus creating the array. O(k) space.

**Follow-up:** "Length of the longest such subarray?" Store the first position of each remainder instead of a count.

### P10. Continuous Subarray Sum ([LeetCode 523](https://leetcode.com/problems/continuous-subarray-sum/), Medium)

**Problem:** Given non-negative integers and `k >= 1`, is there a subarray of length **at least 2** whose sum is a multiple of `k`? Zero counts as a multiple.

**Example:** `nums = [23, 2, 4, 6, 7]`, `k = 6` gives `true`, because `2 + 4 = 6`.

**Pattern:** Prefix sum with hash map

**How to recognize it:** "Multiple of k" means equal remainders. "At least 2" is a rule about the distance between the two prefixes.

**Brute force:** Check every subarray of length 2 or more with a running sum: O(n^2).

**Key idea:** Store the **first** position of each remainder. When a remainder returns, check that the two positions are at least 2 apart.

**Dry run:** `k = 6`.

| Length | Prefix | Remainder | First seen at | Distance | Action |
|---|---|---|---|---|---|
| 0 | 0 | 0 | | | store 0 |
| 1 | 23 | 5 | new | | store 1 |
| 2 | 25 | 1 | new | | store 2 |
| 3 | 29 | 5 | 1 | 2 | return true |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool checkSubarraySum(vector<int>& nums, int k) {
        unordered_map<int, int> first;  // remainder -> shortest prefix length that has it
        first[0] = 0;
        long long prefix = 0;
        for (int i = 0; i < (int)nums.size(); i++) {
            prefix += nums[i];
            int rem = (int)(prefix % k);  // values are not negative, so rem is not either
            auto found = first.find(rem);
            if (found == first.end()) first[rem] = i + 1;
            else if (i + 1 - found->second >= 2) return true;
            // A repeat at distance 1 keeps the old position: later repeats are farther from it.
        }
        return false;
    }
};

int main() {
    Solution solution;
    vector<int> a = {23, 2, 4, 6, 7}, b = {23, 2, 6, 4, 7};
    vector<int> single = {6}, zeros = {5, 0, 0}, near = {1, 0};
    assert(solution.checkSubarraySum(a, 6));
    assert(!solution.checkSubarraySum(b, 13));
    assert(!solution.checkSubarraySum(single, 6));  // length 1 is too short
    assert(solution.checkSubarraySum(zeros, 3));    // [0, 0] has sum 0
    assert(!solution.checkSubarraySum(near, 2));    // only [0] works, and it is too short
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time on average (O(n^2) in the worst case of the hash map). O(min(n, k)) space, one entry per different remainder.

**Follow-up:** "When is the answer surely true?" If `n >= 2k`. There are `n + 1 >= 2k + 1` prefixes and only `k` remainders, so some remainder appears at least 3 times (the **pigeonhole principle**: more items than boxes force a shared box). The first and the third are at least 2 apart.

### P11. Make Sum Divisible by P ([LeetCode 1590](https://leetcode.com/problems/make-sum-divisible-by-p/), Medium)

**Problem:** From an array of positive integers, remove the shortest subarray (possibly empty) so that the remaining sum is divisible by `p`. You may not remove the whole array. Return the length, or -1.

**Example:** `nums = [6, 3, 5, 2]`, `p = 9` gives `2`: remove `[5, 2]`, and `6 + 3 = 9` remains.

**Pattern:** Prefix sum with hash map

**How to recognize it:** You remove one contiguous piece, and the condition on the rest turns into a condition on the piece. "Shortest" means: remember latest positions.

**Brute force:** Try every subarray and test the rest: O(n^2) with a running sum.

**Key idea:** Let `need = total % p`. The removed piece must have the remainder `need`. So for the current remainder `rem`, find the latest earlier prefix with remainder `(rem - need + p) % p`.

**Dry run:** the total is 16, so `need = 7`.

| Length | Prefix | rem | Want | Latest position of want | Best |
|---|---|---|---|---|---|
| 1 | 6 | 6 | 8 | none | 4 (nothing yet) |
| 2 | 9 | 0 | 2 | none | 4 |
| 3 | 14 | 5 | 7 | none | 4 |
| 4 | 16 | 7 | 0 | 2 (it replaced position 0) | 2 |

If you kept the first position of remainder 0, you would get length 4, the whole array.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minSubarray(vector<int>& nums, int p) {
        long long total = accumulate(nums.begin(), nums.end(), 0LL);
        long long need = total % p;
        if (need == 0) return 0;  // remove nothing
        int n = nums.size(), best = n;
        unordered_map<long long, int> latest;  // remainder -> longest prefix length so far
        latest[0] = 0;
        long long rem = 0;
        for (int i = 0; i < n; i++) {
            rem = (rem + nums[i]) % p;
            latest[rem] = i + 1;  // overwrite: a later start gives a shorter piece
            auto found = latest.find((rem - need + p) % p);
            if (found != latest.end()) best = min(best, i + 1 - found->second);
        }
        return best == n ? -1 : best;  // length n would remove everything
    }
};

int main() {
    Solution solution;
    vector<int> a = {3, 1, 4, 2}, b = {6, 3, 5, 2}, c = {1, 2, 3};
    vector<int> big = {1000000000, 1000000000, 1000000000};
    assert(solution.minSubarray(a, 6) == 1);
    assert(solution.minSubarray(b, 9) == 2);
    assert(solution.minSubarray(c, 3) == 0);
    assert(solution.minSubarray(c, 7) == -1);    // only the whole array would work
    assert(solution.minSubarray(big, 7) == -1);  // the total does not fit in int
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time on average (O(n^2) in the worst case of the hash map). O(min(n, p)) space.

**Edge cases:** a sum that is already divisible, and a total larger than the `int` range. Storing before the lookup is safe here: `need` is not 0, so the wanted remainder differs from `rem`.

### P12. Find the Longest Substring Containing Vowels in Even Counts ([LeetCode 1371](https://leetcode.com/problems/find-the-longest-substring-containing-vowels-in-even-counts/), Medium)

**Problem:** In a lowercase string, find the longest substring where each of `a, e, i, o, u` appears an even number of times. Zero is even.

**Example:** `s = "eabaeou"` gives `5`, from `"eabae"` (two `e`, two `a`).

**Pattern:** Prefix sum with hash map

**How to recognize it:** "Longest substring" and "even number of times". Only parity matters, and there are only 5 letters to track. A sliding window fails, because one more letter can repair a broken substring.

**Brute force:** Try every start and extend with a running mask: O(n^2).

**Key idea:** A substring is good exactly when the 5-bit masks at its two ends are equal. There are only 32 masks, so store the first position of each in an array.

**Dry run:** bits are `a=1, e=2, i=4, o=8, u=16`.

| Length | Letter | Mask | First seen at | Piece length | Best |
|---|---|---|---|---|---|
| 1 | e | 2 | new | | 0 |
| 2 | a | 3 | new | | 0 |
| 3 | b | 3 | 2 | 1 | 1 |
| 4 | a | 2 | 1 | 3 | 3 |
| 5 | e | 0 | 0 | 5 | 5 |
| 6 | o | 8 | new | | 5 |
| 7 | u | 24 | new | | 5 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int findTheLongestSubstring(string s) {
        const string vowels = "aeiou";
        vector<int> first(32, -1);  // mask -> shortest prefix length with it, -1 = never
        first[0] = 0;
        int mask = 0, best = 0;
        for (int i = 0; i < (int)s.size(); i++) {
            size_t bit = vowels.find(s[i]);
            if (bit != string::npos) mask ^= 1 << bit;  // consonants change nothing
            if (first[mask] == -1) first[mask] = i + 1;
            else best = max(best, i + 1 - first[mask]);
        }
        return best;
    }
};

int main() {
    Solution solution;
    assert(solution.findTheLongestSubstring("eabaeou") == 5);
    assert(solution.findTheLongestSubstring("eleetminicoworoep") == 13);
    assert(solution.findTheLongestSubstring("bcbcbc") == 6);  // no vowels at all
    assert(solution.findTheLongestSubstring("a") == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each letter costs a search in 5 vowels. O(1) space for 32 entries.

**Follow-up:** "At most one letter may be odd." At each position, also look up the masks with one bit flipped. See [Number of Wonderful Substrings](https://leetcode.com/problems/number-of-wonderful-substrings/), which counts such substrings.

### P13. Min Avg Two Slice (Classic, Medium)

**Problem:** In an array of at least 2 integers, find the start index of the slice (a subarray of length at least 2) with the smallest average. On a tie, return the smallest start index.

**Example:** `nums = [5, 3, 3, 6, 2]` gives `1`: the slice `[3, 3]` has average 3.

**Pattern:** Prefix sum

**How to recognize it:** "Smallest average of a subarray with length at least 2." Prefix sums give any average in O(1). The hard part is that there are too many slices.

**Brute force:** Take the average of every slice with prefix sums: O(n^2).

**Key idea:** Only lengths **2 and 3** matter. A longer slice can be cut into pieces of length 2 and 3. Its average is a weighted average of the piece averages (longer pieces count more). So at least one piece is **not larger** than the whole. On a tie: if the whole has the smallest possible average, no piece is below it, so every piece equals it. That includes the first piece, which has the same start.

**Dry run:**

| Start | Average of length 2 | Average of length 3 | Best start so far (average) |
|---|---|---|---|
| 0 | 8 / 2 = 4 | 11 / 3 = 3.67 | 0 (3.67) |
| 1 | 6 / 2 = 3 | 12 / 3 = 4 | 1 (3) |
| 2 | 9 / 2 = 4.5 | 11 / 3 = 3.67 | 1 (3) |
| 3 | 8 / 2 = 4 | does not fit | 1 (3) |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int minAvgTwoSlice(const vector<int>& nums) {
    int n = nums.size();  // needs n >= 2
    vector<long long> prefix(n + 1, 0);
    for (int i = 0; i < n; i++) prefix[i + 1] = prefix[i] + nums[i];
    long long bestSum = prefix[2], bestLen = 2;
    int bestStart = 0;
    for (int start = 0; start + 2 <= n; start++) {
        for (int len = 2; len <= 3 && start + len <= n; len++) {
            long long sum = prefix[start + len] - prefix[start];
            // sum / len < bestSum / bestLen, without fractions. Strict: keep the earlier start.
            if (sum * bestLen < bestSum * len) {
                bestSum = sum;
                bestLen = len;
                bestStart = start;
            }
        }
    }
    return bestStart;
}

int main() {
    assert(minAvgTwoSlice({5, 3, 3, 6, 2}) == 1);
    assert(minAvgTwoSlice({1, 1}) == 0);
    assert(minAvgTwoSlice({2, 2, 2, 2}) == 0);    // all tie: smallest start
    assert(minAvgTwoSlice({-8, 2, -8, 9}) == 0);  // length 3 beats every pair
    assert(minAvgTwoSlice({9, -8, 2, -8}) == 1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each start checks two lengths. O(n) space (O(1) if you add the 2 or 3 elements directly).

**Follow-up:** "The length must be at least `L`." The same cut shows that lengths `L` to `2L - 1` are enough, which gives O(n * L).

### P14. Number of Submatrices That Sum to Target ([LeetCode 1074](https://leetcode.com/problems/number-of-submatrices-that-sum-to-target/), Hard)

**Problem:** Count the non-empty submatrices (rectangles of cells) whose sum equals `target`. Both sides are at most 100, and values are from -1000 to 1000.

**Example:** `matrix = [[1, -1], [-1, 1]]`, `target = 0` gives `5`: two flat pairs, two upright pairs and the whole matrix.

**Pattern:** Prefix sum with hash map

**How to recognize it:** A count of **rectangles** with an **exact** sum. It is [Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) in two dimensions.

**Brute force:** With a 2D prefix table, test all pairs of rows and all pairs of columns: O(R^2 * C^2) for `R` rows and `C` columns.

**Key idea:** Fix the two rows (section 10). Count subarrays of `colSum` with sum `target`, using a fresh map for each row pair.

**Dry run:** `target = 0`.

| Rows | colSum | Subarrays with sum 0 | Total |
|---|---|---|---|
| 0..0 | `[1, -1]` | `[1, -1]` | 1 |
| 0..1 | `[0, 0]` | `[0]`, `[0]`, `[0, 0]` | 4 |
| 1..1 | `[-1, 1]` | `[-1, 1]` | 5 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int numSubmatrixSumTarget(vector<vector<int>>& matrix, int target) {
        int rows = matrix.size(), cols = matrix[0].size();
        int total = 0;  // at most 5050 * 5050, about 2.6 * 10^7
        for (int top = 0; top < rows; top++) {
            vector<int> colSum(cols, 0);  // at most 100 values of size 1000 per column
            for (int bottom = top; bottom < rows; bottom++) {
                unordered_map<int, int> seen;  // new for every pair of rows
                seen[0] = 1;
                int prefix = 0;  // at most 10^7 in size
                for (int c = 0; c < cols; c++) {
                    colSum[c] += matrix[bottom][c];
                    prefix += colSum[c];
                    auto found = seen.find(prefix - target);
                    if (found != seen.end()) total += found->second;
                    seen[prefix]++;
                }
            }
        }
        return total;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> a = {{1, -1}, {-1, 1}}, cross = {{0, 1, 0}, {1, 1, 1}, {0, 1, 0}};
    vector<vector<int>> one = {{904}};
    assert(solution.numSubmatrixSumTarget(a, 0) == 5);
    assert(solution.numSubmatrixSumTarget(cross, 0) == 4);
    assert(solution.numSubmatrixSumTarget(one, 0) == 0);
    assert(solution.numSubmatrixSumTarget(one, 904) == 1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(R^2 * C) time on average (O(R^2 * C^2) in the worst case of the hash map). O(C) space.

**Follow-up:** "There are many more rows than columns." Fix two **columns** instead, so that the smaller side is the squared one: O(min(R, C)^2 * max(R, C)) on average.

### P15. Max Sum of Rectangle No Larger Than K ([LeetCode 363](https://leetcode.com/problems/max-sum-of-rectangle-no-larger-than-k/), Hard)

**Problem:** Find the largest rectangle sum in a matrix that is at most `k`. At least one such rectangle exists. Both sides are at most 100, and values are from -100 to 100.

**Example:** `matrix = [[1, 0, 1], [0, -2, 3]]`, `k = 2` gives `2`: columns 1 and 2 of both rows add up to `0 + 1 - 2 + 3 = 2`.

**Pattern:** Ordered set

**How to recognize it:** Rectangles again, so fix two rows. But the target is not exact: "the largest sum that is at most k". A hash map cannot find a **nearest** value. An ordered set can.

**Brute force:** Check all rectangles with a 2D prefix table: O(R^2 * C^2).

**Key idea:** In 1D, you want `prefix - earlier <= k` with the largest left side. So `earlier >= prefix - k`, and `earlier` should be as **small** as possible. For a `std::set` named `seen`, the call `seen.lower_bound(prefix - k)` returns exactly that value in O(log C). Do not write `std::lower_bound(seen.begin(), seen.end(), x)`: on a set it can take O(C) time.

**Dry run:** rows 0..1, so `colSum = [1, -2, 4]`, `k = 2`.

| colSum | Prefix | Need earlier >= | Set before | Found | Sum | Best |
|---|---|---|---|---|---|---|
| 1 | 1 | -1 | {0} | 0 | 1 | 1 |
| -2 | -1 | -3 | {0, 1} | 0 | -1 | 1 |
| 4 | 3 | 1 | {-1, 0, 1} | 1 | 2 | 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxSumSubmatrix(vector<vector<int>>& matrix, int k) {
        int rows = matrix.size(), cols = matrix[0].size();
        int best = INT_MIN;
        for (int top = 0; top < rows; top++) {
            vector<int> colSum(cols, 0);
            for (int bottom = top; bottom < rows; bottom++) {
                set<int> seen = {0};  // earlier prefixes, with the empty one
                int prefix = 0;       // at most 10^6 in size
                for (int c = 0; c < cols; c++) {
                    colSum[c] += matrix[bottom][c];
                    prefix += colSum[c];
                    auto it = seen.lower_bound(prefix - k);  // smallest value >= prefix - k
                    if (it != seen.end()) best = max(best, prefix - *it);
                    seen.insert(prefix);  // after the search: no empty rectangle
                }
            }
        }
        return best;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> a = {{1, 0, 1}, {0, -2, 3}}, row = {{2, 2, -1}};
    vector<vector<int>> negative = {{-5}}, over = {{5, -4, 5}};
    assert(solution.maxSumSubmatrix(a, 2) == 2);
    assert(solution.maxSumSubmatrix(row, 3) == 3);        // the whole row
    assert(solution.maxSumSubmatrix(negative, 0) == -5);  // the answer can be negative
    assert(solution.maxSumSubmatrix(over, 5) == 5);       // the maximum 6 is over k
    assert(solution.maxSumSubmatrix(over, 4) == 1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(R^2 * C * log C) time, with one set search and insert per column of each row pair. O(C) space.

**Follow-up:** "What if the rows far outnumber the columns?" Fix two columns instead and build row sums. The time becomes O(C^2 * R * log R). A useful speed-up: first run [Kadane](08-kadane-and-subarray-dp.md) on `colSum`. If its maximum is at most `k`, it is the answer for this row pair, and you can skip the set.

## Common pitfalls

1. **Mixing the two index systems.** `prefix[r] - prefix[l]` leaves out element `r`. With `prefix` of size `n + 1`, the closed range `l..r` is `prefix[r + 1] - prefix[l]`.
2. **Forgetting the empty prefix.** Without `seen[0] = 1` (or `first[0] = 0`), you miss every subarray that starts at index 0. `[3]` with `k = 3` would give 0.
3. **Storing before the lookup in a count.** With `k = 0`, the current prefix matches itself and you count an empty subarray. Look up first, then store.
4. **Overwriting the first position.** `first[balance] = i + 1` on every step gives short pieces when you want the longest. Store only when the key is new. For the shortest piece, do the opposite.
5. **Negative remainders.** `prefix % k` can be negative in C++. As an array index it is out of bounds. Use `((x % k) + k) % k`.
6. **`int` overflow.** `int prefix` fails when the total passes about 2 billion. Use `long long` unless the limits prove that `int` is safe.
7. **Wrong signs in 2D.** The corner `P[r1][c1]` is **added** back. Test one rectangle by hand that does not touch the top or left edge.
8. **Using a window with negative values.** For "sum equals k", a window cannot know which way to move. Use the prefix map.

## Practice list

- [ ] [Running Sum of 1d Array](https://leetcode.com/problems/running-sum-of-1d-array/) (LeetCode 1480, Easy): write the running total back.
- [ ] [Maximum Score After Splitting a String](https://leetcode.com/problems/maximum-score-after-splitting-a-string/) (LeetCode 1422, Easy): zeros on the left plus ones on the right.
- [ ] [XOR Queries of a Subarray](https://leetcode.com/problems/xor-queries-of-a-subarray/) (LeetCode 1310, Medium): a prefix XOR array.
- [ ] [Binary Subarrays With Sum](https://leetcode.com/problems/binary-subarrays-with-sum/) (LeetCode 930, Medium): count earlier prefixes equal to `current - goal`.
- [ ] [Count Number of Nice Subarrays](https://leetcode.com/problems/count-number-of-nice-subarrays/) (LeetCode 1248, Medium): odd is 1, even is 0.
- [ ] [Minimum Operations to Reduce X to Zero](https://leetcode.com/problems/minimum-operations-to-reduce-x-to-zero/) (LeetCode 1658, Medium): keep the longest middle part with sum `total - x`.
- [ ] [Maximum Good Subarray Sum](https://leetcode.com/problems/maximum-good-subarray-sum/) (LeetCode 3026, Medium): store the smallest prefix before each value.
- [ ] [Path Sum III](https://leetcode.com/problems/path-sum-iii/) (LeetCode 437, Medium): the prefix map along a tree path; undo it when you leave a node.
- [ ] [Can Make Palindrome from Substring](https://leetcode.com/problems/can-make-palindrome-from-substring/) (LeetCode 1177, Medium): a prefix parity mask of 26 bits.
- [ ] [Random Pick with Weight](https://leetcode.com/problems/random-pick-with-weight/) (LeetCode 528, Medium): binary search on positive prefix sums.
- [ ] [Sum of Distances](https://leetcode.com/problems/sum-of-distances/) (LeetCode 2615, Medium): group equal values, then use sums on both sides.
- [ ] [Find Longest Awesome Substring](https://leetcode.com/problems/find-longest-awesome-substring/) (LeetCode 1542, Hard): a 10-bit mask, equal or one bit apart.
- [ ] [Count Subarrays With Median K](https://leetcode.com/problems/count-subarrays-with-median-k/) (LeetCode 2488, Hard): change values to -1, 0 and +1.

## Interview questions

<details>
<summary><strong>Q1. When do you use prefix sums and when a sliding window?</strong></summary>

A sliding window needs a rule that flips only one way as the window grows, such as a sum limit with non-negative values. Then it uses O(1) extra space. With negative values, or a rule such as "divisible by k", there is no safe move. A prefix sum with a hash map still works, at the cost of O(n) space.

</details>

<details>
<summary><strong>Q2. Why does the map start with the entry for 0?</strong></summary>

It stands for the empty prefix, which is the prefix before index 0. A subarray that starts at index 0 is the current prefix minus nothing. For counting, the value is 1 (seen once). For lengths, the value is position 0.

</details>

<details>
<summary><strong>Q3. Why can prefix sums not answer range maximum queries?</strong></summary>

A sum can be undone: you subtract the start part. A maximum cannot, because knowing the maximum of a long prefix and of a short prefix does not tell you the maximum of what lies between them. If the large value sits in the short part, both maxima are equal to it. Use a sparse table for fixed data, or a segment tree if values change.

</details>

<details>
<summary><strong>Q4. The array changes between queries. What now?</strong></summary>

One changed value affects every later prefix, so an update costs O(n). A Fenwick tree makes both updates and prefix sums O(log n). If all updates come first and all reads come after, a difference array is simpler.

</details>

<details>
<summary><strong>Q5. How do you search all rectangles faster than O(R^2 * C^2)?</strong></summary>

Fix the top and bottom rows and keep a sum for each column between them. Every rectangle with those rows is a subarray of that array, so a 1D method finishes the job. For an exact sum I use a hash map, for "at most k" an ordered set. I square the smaller side.

</details>
