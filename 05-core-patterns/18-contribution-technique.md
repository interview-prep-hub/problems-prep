# Contribution Technique

> **Level:** Advanced · **Priority:** T2 · **Time:** 180 min · **Read first:** [Prefix sums](06-prefix-sums.md), [Monotonic stack](12-monotonic-stack.md) · **Next:** [Ordered set patterns](19-ordered-set-patterns.md)

Some problems ask for one total over a huge number of groups, such as all subarrays. This chapter teaches you to stop looping over the groups, and to ask instead how much each single element adds to the total.

## Quick revision

- **The swap:** "for each group, add up its parts" becomes "for each part, count the groups that use it". The total is the same.
- A **subarray** (or **substring**) is a piece with no gaps. A **subsequence** may skip elements but keeps the order.
- Index `i` (from 0) is inside `(i + 1) * (n - i)` subarrays: `i + 1` possible starts times `n - i` possible ends.
- Indexes `i < j` are both inside `(i + 1) * (n - j)` subarrays.
- Index `i` is inside `2^(n-1)` subsequences. In all pairs of two arrays, each element of one array appears once for every element of the other.
- **Distinct letters:** give the credit to the first copy inside the substring: `(i - prev) * (n - i)`.
- **Letters that appear exactly once:** `(i - prev) * (next - i)`. Use `prev = -1` and `next = n` when there is no such copy.
- **Max or min over subsequences:** sort first. At sorted index `i`, an element is the max of `2^i` subsequences and the min of `2^(n-1-i)`.
- **Max or min over subarrays:** a [monotonic stack](12-monotonic-stack.md) finds how far each element stays the winner.
- **Ties need one owner:** strict comparison on one side, non-strict on the other.
- **XOR totals:** only whether the count is odd or even matters.
- **Bits:** solve each bit alone, then add the results, each multiplied by `2^b`.
- Use `long long` before you multiply. With a modulus, add the modulus after a subtraction.

## How to recognize it

Ask these four questions. If all four answers are yes, use the contribution technique.

1. Does the problem ask for **one total** (a sum, a XOR or a count) over **many groups**, such as all subarrays, substrings, subsequences or pairs?
2. Are there too many groups to visit one by one? With `n = 100,000` there are about 5 billion subarrays.
3. Can you split the value of one group into small parts, where each part belongs to **one owner**: an element, a pair of positions or a bit?
4. For one owner, can you **count** its groups with a formula or a fast scan, without listing them?

Question 3 is where the thinking happens. These are the usual owners:

| Value of one group | Owner of each part | How you count its groups |
|---|---|---|
| Sum of the elements | Every element | Positions: `(i + 1) * (n - i)` |
| Number of vowels, or of any marked item | Every marked item | Positions, the same formula |
| Number of distinct letters | The first copy of each letter | Previous copy of the same letter |
| Number of letters that appear once | A copy with no twin in the group | Previous and next copy |
| Minimum or maximum of a subarray | One chosen smallest (or largest) element | Monotonic stack |
| Maximum minus minimum of a subsequence | The largest adds, the smallest subtracts | Sort, then powers of 2 |
| XOR, or a sum of XOR, AND or OR values | Each bit position | Count the ones and zeros in that bit |

| Words in the problem | What they tell you |
|---|---|
| "sum of ... of all subarrays", "of every substring" | Count the subarrays that use each element |
| "total number of vowels in all substrings" | Count the substrings around each vowel |
| "distinct characters, summed over all substrings" | First copy inside the substring: look at the previous copy |
| "characters that occur exactly once, over all substrings" | Look at the previous and the next copy |
| "sum of the minimum (or maximum) of every subarray" | Monotonic stack spans |
| "all non-empty subsequences", with max, min or width | Sort, then powers of 2 |
| "XOR of all pairs" | Count how many times each value appears, then keep the odd ones |
| "sum over all pairs" of differing bits or digits | Handle one bit or digit position at a time |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "number of subarrays with sum equal to k" | [Prefix sums and a hash map](06-prefix-sums.md) | Whether a subarray counts depends on all its elements together. No single element owns it. |
| "longest" or "number of" subarrays with "at most k" of something | [Variable sliding window](05-sliding-window-variable.md) | A rule decides which subarrays are allowed. A window follows that rule. |
| "maximum sum subarray" | [Kadane's algorithm](08-kadane-and-subarray-dp.md) | You need the best single group, not a total over all groups. |
| Max of every window of size k | [Monotonic queue](13-monotonic-queue.md) | Each window needs its own answer, in order. |
| Sums of many given ranges | [Prefix sums](06-prefix-sums.md) | The groups are listed as queries. You answer each one. |
| "GCD of every subarray" | [Bit manipulation](17-bit-manipulation.md), the idea of few distinct values per end | The value does not split into parts owned by single elements. |
| "number of subsequences with sum equal to target" | [0/1 knapsack](../09-dynamic-programming/04-zero-one-knapsack.md) | You must track the sum while you choose elements. |

## 1. The idea in plain English

A company wants the total number of seats used in all meetings of a week. You can visit every meeting and count the people in it. You can also ask every person how many meetings they joined, and add those numbers. Both ways give the same total. The second way is faster when there are few people and many meetings.

The meetings are the groups, and the people are the elements.

Take `nums = [3, 1, 2]`. What is the sum of the sums of all subarrays? Write one row for each subarray, and one column for each element.

| Subarray | uses the 3 | uses the 1 | uses the 2 | Row sum |
|---|---|---|---|---|
| `[3]` | 3 | | | 3 |
| `[3, 1]` | 3 | 1 | | 4 |
| `[3, 1, 2]` | 3 | 1 | 2 | 6 |
| `[1]` | | 1 | | 1 |
| `[1, 2]` | | 1 | 2 | 3 |
| `[2]` | | | 2 | 2 |
| **Column sum** | **9** | **4** | **6** | **19** |

Adding the rows gives 19. Adding the columns also gives 19, because both add the same cells.

- Row by row means: loop over the subarrays. There are about `n * n / 2` of them.
- Column by column means: loop over the elements. There are only `n`.

Each column sum is the element times the number of subarrays that use it: `3 * 3 + 1 * 4 + 2 * 3 = 19`.

```text
total = sum over all elements of ( value of the element * number of groups that use it )
```

The amount an element adds to the total is its **contribution**.

### The four-step recipe

1. **Name the groups.** Subarrays, subsequences or pairs?
2. **Split one group's value into parts.** Give each part one owner.
3. **Count the groups for one owner.** This is the only hard step.
4. **Add** (size of the part) times (number of groups), over all owners.

Check step 2 with this sentence: "every part of every group is counted exactly once". Most wrong solutions count some part twice, or never.

## 2. How many groups use element i

### Subarrays that contain index i

A subarray is fixed by its start and its end. To contain index `i`, it must start at or before `i`, and end at or after `i`.

```text
index:      0    1    2    3    4        n = 5
                      i
start:     [0    1    2]                 i + 1 = 3 choices
end:                 [2    3    4]       n - i = 3 choices
```

Every start works with every end, so you multiply: `3 * 3 = 9` subarrays contain index 2.

| i | Starts `i + 1` | Ends `n - i` | Subarrays that contain i |
|---|---|---|---|
| 0 | 1 | 5 | 5 |
| 1 | 2 | 4 | 8 |
| 2 | 3 | 3 | 9 |
| 3 | 4 | 2 | 8 |
| 4 | 5 | 1 | 5 |

The last column adds to 35, which is the total length of all 15 subarrays.

### The other counts

| Groups | Number that use the owner | Reason |
|---|---|---|
| Subarrays with both `i` and `j`, where `i < j` | `(i + 1) * (n - j)` | Start at or before `i`, end at or after `j` |
| Subsequences that contain index `i` | `2^(n-1)` | Each of the other `n - 1` elements is in or out |
| Unordered pairs inside one array, with index `i` | `n - 1` | One pair with every other element |
| Pairs of one element from `a` and one from `b`, with `a[i]` | length of `b` | `a[i]` meets every element of `b` once |

## 3. Counting distinct things: choose one owner

Now the value of a substring is the number of **distinct** letters in it. In `"aba"`, the substring `"aba"` has two copies of `a`, but `a` counts only once. So not every copy may take credit.

The fix is a rule that picks exactly one copy: **the first copy inside the substring owns the credit.**

For the copy at index `i`, let `prev` be the index of the previous copy of the same letter, or -1 if there is none. This copy is the first one inside the substring when:

- the start is after `prev` and not after `i`: `i - prev` choices;
- the end is at or after `i`: `n - i` choices. Later copies do not matter.

```text
index:   0  1  2  3  4  5  6
s:       b  a  c  a  d  e  a
            prev  i           prev = 1, i = 3
start:        [2  3]          i - prev = 2 choices
end:             [3  4  5  6]    n - i = 4 choices
```

So the `a` at index 3 is the first `a` in `2 * 4 = 8` substrings.

A different question changes only the rule. If a letter counts only when it appears **exactly once**, then the end must also stop before the next copy, at index `next` (or `n` if there is none).

| The letter counts when | Substrings credited to index `i` | Solved in |
|---|---|---|
| it is present at all (distinct) | `(i - prev) * (n - i)` | [P4](#p4-total-appeal-of-a-string-leetcode-2262-hard) |
| it appears exactly once (unique) | `(i - prev) * (next - i)` | [P5](#p5-count-unique-characters-of-all-substrings-of-a-given-string-leetcode-828-hard) |

## 4. Subsequences: sort first

A subsequence may take any set of elements. Its maximum and minimum depend only on **which** elements you take, not on their order. So for questions about max and min over all subsequences, you may sort the array.

After sorting, count how often `sorted[i]` is the maximum. The subsequence must contain it. Every other element in it must come from the `i` elements before it, and each of those is free to be in or out. That gives `2^i`.

In the same way, `sorted[i]` is the minimum of `2^(n-1-i)` subsequences.

```text
sorted = [1, 4, 6, 9]
                ^ i = 2

6 is the max of:  {6}  {1,6}  {4,6}  {1,4,6}     2^2 = 4
6 is the min of:  {6}  {6,9}                     2^1 = 2
```

| i | Value | Times max `2^i` | Times min `2^(n-1-i)` |
|---|---|---|---|
| 0 | 1 | 1 | 8 |
| 1 | 4 | 2 | 4 |
| 2 | 6 | 4 | 2 |
| 3 | 9 | 8 | 1 |

Sum of all maximums: `1*1 + 4*2 + 6*4 + 9*8 = 105`. Sum of all minimums: `1*8 + 4*4 + 6*2 + 9*1 = 45`. Each count column adds to 15, the number of non-empty subsequences, so every subsequence got exactly one max and one min.

**Equal values:** treat the one placed later in sorted order as the larger one. Then every subsequence still has exactly one owner for its maximum.

You may **not** sort for subarray questions. Sorting changes which elements are next to each other. It is safe only for subsequences and subsets, when the value ignores order.

## 5. Per-bit contribution

AND, OR and XOR never carry from one bit position to the next. So you can solve bit 0 for all numbers, then bit 1, and so on. A result of `count` ones at bit `b` adds `count * 2^b` to the total. ([Bit manipulation](17-bit-manipulation.md) explains bits from zero.)

**Task:** add up `x ^ y` over all unordered pairs of `[5, 3, 2]`. Directly: `5^3 = 6`, `5^2 = 7`, `3^2 = 1`, total 14.

XOR gives a 1 exactly when the two bits differ. So at each position, the number of pairs with a 1 is `ones * zeros`.

| Bit b | Bits of 5, 3, 2 | ones | zeros | Pairs that differ | Adds `pairs * 2^b` |
|---|---|---|---|---|---|
| 0 | 1, 1, 0 | 2 | 1 | 2 | 2 |
| 1 | 0, 1, 1 | 2 | 1 | 2 | 4 |
| 2 | 1, 0, 0 | 1 | 2 | 2 | 8 |

The total is `2 + 4 + 8 = 14`.

Other operations only change the count for one bit:

| Total over | Count for one bit |
|---|---|
| XOR of all unordered pairs | `ones * zeros` |
| AND of all unordered pairs | `ones * (ones - 1) / 2` (both bits must be 1) |
| OR of all unordered pairs | all pairs minus `zeros * (zeros - 1) / 2` |
| XOR of all subarrays | subarrays that hold an **odd** number of ones |
| XOR of all subsets | `2^(n-1)` if any element has the bit, else 0 |

**Why the subarray row works with prefixes.** Let `p` be the number of ones seen so far, taken as odd or even. The subarray between two prefixes has an odd number of ones exactly when the two prefixes differ in `p`. So the count is (prefixes with even `p`) times (prefixes with odd `p`). The empty prefix is even.

**Why the subset row works.** Pick one element `x` that has the bit. Pair each subset with the subset you get by adding or removing `x`. One of the two has an odd number of ones and the other has an even number. So exactly half of the `2^n` subsets have the bit in their XOR.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Both functions need non-negative values. For n up to 100,000 the totals fit in long long.
long long sumOfPairXor(const vector<int>& nums) {
    long long n = nums.size(), total = 0;
    for (int b = 0; b < 31; b++) {
        long long ones = 0;
        for (int x : nums) ones += (x >> b) & 1;
        total += ones * (n - ones) * (1LL << b);
    }
    return total;
}

long long sumOfSubarrayXor(const vector<int>& nums) {
    long long total = 0;
    for (int b = 0; b < 31; b++) {
        long long seen[2] = {1, 0};  // prefixes with even and odd count; the empty one is even
        int parity = 0;
        for (int x : nums) {
            parity ^= (x >> b) & 1;
            seen[parity]++;
        }
        total += seen[0] * seen[1] * (1LL << b);
    }
    return total;
}

int main() {
    assert(sumOfPairXor({5, 3, 2}) == 14);
    assert(sumOfPairXor({7}) == 0);        // no pairs
    assert(sumOfPairXor({4, 4, 4}) == 0);  // equal values never differ
    assert(sumOfSubarrayXor({5, 3, 2}) == 21);  // 5 + 3 + 2 + 6 + 1 + 4
    assert(sumOfSubarrayXor({}) == 0);
    assert(sumOfSubarrayXor({6, 6}) == 12);     // 6 + 6 + 0
    cout << "All tests passed\n";
}
```

Both run in O(31 * n) time, which is O(n), with O(1) extra space.

## 6. Min and max over subarrays: add a monotonic stack

**Task:** add up the minimum of every subarray of `[3, 1, 2]`. The minimums are 3, 1, 2 (single elements), 1, 1 (length two) and 1 (length three). The total is 9.

The owner of a subarray's value is its minimum. Element `i` can stretch left and right until it meets a value that beats it.

| i | Value | `left` | `right` | Subarrays `(i - left) * (right - i)` | Contribution |
|---|---|---|---|---|---|
| 0 | 3 | -1 | 1 | 1 * 1 = 1 | 3 |
| 1 | 1 | -1 | 3 | 2 * 2 = 4 | 4 |
| 2 | 2 | 1 | 3 | 1 * 1 = 1 | 2 |

Here `left` is the index of the nearest **strictly smaller** value on the left, or -1. `right` is the index of the nearest **smaller or equal** value on the right, or `n`.

**Why one side is strict and the other is not.** Look at `[2, 2]`, which has 3 subarrays.

| Rule | Index 0 gets | Index 1 gets | Total | Result |
|---|---|---|---|---|
| both sides stop only at strictly smaller | 2 | 2 | 4 | `[2, 2]` counted twice |
| both sides stop at smaller or equal | 1 | 1 | 2 | `[2, 2]` never counted |
| left strict, right smaller or equal | 1 | 2 | 3 | correct |

With the third rule, the **last** copy of the minimum owns each subarray.

A [monotonic stack](12-monotonic-stack.md) finds both arrays in one pass. It holds indexes whose values rise strictly from bottom to top. That chapter explains the stack and covers [Sum of Subarray Minimums](https://leetcode.com/problems/sum-of-subarray-minimums/). This is the loop, as used in [P7](#p7-sum-of-total-strength-of-wizards-leetcode-2281-hard):

```cpp snippet
vector<int> left(n, -1), right(n, n), st;
for (int i = 0; i < n; i++) {
    while (!st.empty() && strength[st.back()] >= strength[i]) {
        right[st.back()] = i;  // first value on the right that is smaller or equal
        st.pop_back();
    }
    if (!st.empty()) left[i] = st.back();  // nearest strictly smaller value on the left
    st.push_back(i);
}
```

For maximums, change `>=` to `<=`.

## 7. Solved problems

### P1. Sum of All Odd Length Subarrays ([LeetCode 1588](https://leetcode.com/problems/sum-of-all-odd-length-subarrays/), Easy)

**Problem:** Given an array of positive integers, add up the sums of all subarrays whose length is odd. The array has 1 to 100 elements, each at most 1000.

**Example:** `arr = [1, 4, 2, 5, 3]` gives `58`: the five single elements add to 15, the three subarrays of length 3 add to 28, and the whole array adds 15.

**Pattern:** Contribution technique

**How to recognize it:** One total over many subarrays, and the value of each subarray is a plain sum. So every element owns itself.

**Brute force:** Loop over every odd-length subarray and add its elements. O(n^3) time. It passes at `n = 100`, but not at `n = 100,000`.

**Key idea:** Element `i` is in `(i + 1) * (n - i)` subarrays. The number of **odd-length** ones is half of that, rounded up.

Why half: let `a` be the number of elements taken to the left of `i` (`L = i + 1` choices, from 0), and `b` the number to the right (`R = n - i` choices). The length `a + b + 1` is odd when `a` and `b` are both even or both odd.

- If `L` is even, half of the values of `a` are even. So for every `b`, exactly half of them match. The same holds if `R` is even.
- If both are odd, set `a = 0` aside. The other `L - 1` values give `(L - 1) * R / 2` matches. With `a = 0`, `b` must be even: `(R + 1) / 2` matches. The sum is `(L * R + 1) / 2`.

**Dry run:** `n = 5`.

| i | Value | Subarrays with i | Odd-length ones | Contribution | Total |
|---|---|---|---|---|---|
| 0 | 1 | 5 | 3 | 3 | 3 |
| 1 | 4 | 8 | 4 | 16 | 19 |
| 2 | 2 | 9 | 5 | 10 | 29 |
| 3 | 5 | 8 | 4 | 20 | 49 |
| 4 | 3 | 5 | 3 | 9 | 58 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int sumOddLengthSubarrays(vector<int>& arr) {
        int n = arr.size();
        int total = 0;  // within these limits the answer is below 200 million
        for (int i = 0; i < n; i++) {
            int containing = (i + 1) * (n - i);
            int oddOnes = (containing + 1) / 2;  // half, rounded up
            total += arr[i] * oddOnes;
        }
        return total;
    }
};

int main() {
    Solution solution;
    vector<int> a{1, 4, 2, 5, 3}, one{7}, pairArr{1, 2}, same{1, 1, 1};
    assert(solution.sumOddLengthSubarrays(a) == 58);
    assert(solution.sumOddLengthSubarrays(one) == 7);
    assert(solution.sumOddLengthSubarrays(pairArr) == 3);  // [1,2] has even length
    assert(solution.sumOddLengthSubarrays(same) == 6);     // three singles and one triple
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one formula per element. O(1) space.

**Follow-up:** "Even lengths only?" Use `containing / 2`.

### P2. Vowels of All Substrings ([LeetCode 2063](https://leetcode.com/problems/vowels-of-all-substrings/), Medium)

**Problem:** For a lowercase string of up to 100,000 letters, count the vowels (`a e i o u`) in every substring and return the total.

**Example:** `word = "aba"` gives `6`: the substrings `a`, `ab`, `ba`, `a` have one vowel each, `aba` has two, and `b` has none.

**Pattern:** Contribution technique

**How to recognize it:** "Sum over every substring" of a count of marked letters. Whether a letter is a vowel does not depend on the substring around it.

**Brute force:** Extend from every start and keep a running vowel count. O(n^2) time, which is about 5 billion substrings at the limit.

**Key idea:** The vowel at index `i` adds 1 to each of the `(i + 1) * (n - i)` substrings that contain it. Consonants add nothing.

**Dry run:** on `"aba"`, `n = 3`.

| i | Letter | Vowel? | Adds | Total |
|---|---|---|---|---|
| 0 | a | yes | 1 * 3 = 3 | 3 |
| 1 | b | no | 0 | 3 |
| 2 | a | yes | 3 * 1 = 3 | 6 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    long long countVowels(string word) {
        long long n = word.size(), total = 0;  // long long: i * n can pass 2 billion
        for (long long i = 0; i < n; i++) {
            if (string("aeiou").find(word[i]) != string::npos) total += (i + 1) * (n - i);
        }
        return total;
    }
};

int main() {
    Solution solution;
    assert(solution.countVowels("aba") == 6);
    assert(solution.countVowels("abc") == 3);
    assert(solution.countVowels("ltcd") == 0);  // no vowels
    long long n = 100000;                       // all vowels: the total length of all substrings
    assert(solution.countVowels(string(n, 'a')) == n * (n + 1) * (n + 2) / 6);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each letter costs a constant amount. O(1) extra space (the by-value parameter is LeetCode's signature).

### P3. Bitwise XOR of All Pairings ([LeetCode 2425](https://leetcode.com/problems/bitwise-xor-of-all-pairings/), Medium)

**Problem:** Take every pair of one number from `nums1` and one from `nums2`, and compute their XOR. Return the XOR of all those results. Each array has up to 100,000 non-negative numbers.

**Example:** `nums1 = [2, 1, 3]`, `nums2 = [10, 2, 5, 0]` gives `13`, the XOR of all 12 pair results.

**Pattern:** Contribution technique, Bit manipulation

**How to recognize it:** "XOR of all pairings" is one total over all pairs. XOR can be done in any order, so you only need to know how often each number appears.

**Brute force:** Two nested loops. O(m * k) time for lengths `m` and `k`, up to 10 billion pairs.

**Key idea:** Each number of `nums1` appears `k = nums2.size()` times in the big XOR. Since `x ^ x = 0`, copies cancel in pairs. The number survives only if `k` is odd. The same holds for `nums2` and `m`.

**Dry run:** `m = 3`, `k = 4`.

| Numbers | Each appears | Survives? | XOR so far |
|---|---|---|---|
| 2, 1, 3 | 4 times | no | 0 |
| 10, 2, 5, 0 | 3 times | yes | 10 ^ 2 = 8, then 8 ^ 5 = 13, then 13 ^ 0 = 13 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int xorAllNums(vector<int>& nums1, vector<int>& nums2) {
        int result = 0;
        if (nums2.size() % 2 == 1) {  // each x of nums1 appears an odd number of times
            for (int x : nums1) result ^= x;
        }
        if (nums1.size() % 2 == 1) {
            for (int y : nums2) result ^= y;
        }
        return result;
    }
};

int main() {
    Solution solution;
    vector<int> a{2, 1, 3}, b{10, 2, 5, 0}, c{1, 2}, d{3, 4}, e{1, 2, 3}, f{4};
    assert(solution.xorAllNums(a, b) == 13);
    assert(solution.xorAllNums(c, d) == 0);  // both lengths even: everything cancels
    assert(solution.xorAllNums(f, f) == 0);  // one pair: 4 ^ 4
    assert(solution.xorAllNums(e, f) == 4);  // 5 ^ 6 ^ 7
    cout << "All tests passed\n";
}
```

**Complexity:** O(m + k) time, at most one pass per array. O(1) space.

**Follow-up:** "What if it were the **sum** of all pair XORs?" Parity is no longer enough. Count per bit: ones in one array times zeros in the other, both ways round.

### P4. Total Appeal of A String ([LeetCode 2262](https://leetcode.com/problems/total-appeal-of-a-string/), Hard)

**Problem:** The appeal of a string is its number of distinct characters. Return the total appeal of all substrings of a lowercase string with up to 100,000 letters.

**Example:** `s = "abbca"` gives `28`. For instance, `"abb"` adds 2 and `"abbca"` adds 3.

**Pattern:** Contribution technique

**How to recognize it:** "Total over all substrings" of a **distinct** count. A repeated letter counts once, so only one copy per substring may take credit.

**Brute force:** For every start, extend to the right and keep a table of seen letters. O(n^2) time.

**Key idea:** Give the credit to the first copy inside the substring. The copy at `i` owns `(i - prev) * (n - i)` substrings, where `prev` is the previous index of the same letter, or -1.

**Dry run:** `n = 5`.

| i | Letter | prev | Starts `i - prev` | Ends `n - i` | Adds | Total |
|---|---|---|---|---|---|---|
| 0 | a | -1 | 1 | 5 | 5 | 5 |
| 1 | b | -1 | 2 | 4 | 8 | 13 |
| 2 | b | 1 | 1 | 3 | 3 | 16 |
| 3 | c | -1 | 4 | 2 | 8 | 24 |
| 4 | a | 0 | 4 | 1 | 4 | 28 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    long long appealSum(string s) {
        int n = s.size();
        vector<int> last(26, -1);  // previous index of each letter
        long long total = 0;
        for (int i = 0; i < n; i++) {
            int letter = s[i] - 'a';
            // a start at or before last[letter] would include an earlier copy, which owns it
            total += (long long)(i - last[letter]) * (n - i);
            last[letter] = i;
        }
        return total;
    }
};

int main() {
    Solution solution;
    assert(solution.appealSum("abbca") == 28);
    assert(solution.appealSum("code") == 20);
    assert(solution.appealSum("a") == 1);
    assert(solution.appealSum("aaaa") == 10);  // 10 substrings, appeal 1 each
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one pass. O(1) extra space, because the table has 26 entries.

**Follow-up:** "The letters arrive one at a time." Keep `endingHere`, the total appeal of the substrings that end at the newest letter. Add `i - last[letter]` to it (only those starts gain a new letter), then add `endingHere` to the answer.

### P5. Count Unique Characters of All Substrings of a Given String ([LeetCode 828](https://leetcode.com/problems/count-unique-characters-of-all-substrings-of-a-given-string/), Hard)

**Problem:** In each substring, count the characters that appear exactly once. Return the total over all substrings of an uppercase string with up to 100,000 letters. The answer fits in a 32-bit integer.

**Example:** `s = "ABA"` gives `8`. The substring `"ABA"` adds only 1 (the `B`), because `A` appears twice.

**Pattern:** Contribution technique

**How to recognize it:** Again a total over all substrings, but now a second copy **removes** the letter's value. So both neighbors of a copy matter.

**Brute force:** For every start, extend to the right, keep letter counts and the number of letters whose count is 1. O(n^2) time.

**Key idea:** The copy at `i` counts in a substring exactly when the substring contains `i` but not the previous copy or the next copy. That is `(i - prev) * (next - i)` substrings.

**Dry run:** on `"ABA"`, `n = 3`.

| Letter | i | prev | next | Adds `(i - prev) * (next - i)` | Total |
|---|---|---|---|---|---|
| A | 0 | -1 | 2 | 1 * 2 = 2 | 2 |
| A | 2 | 0 | 3 | 2 * 1 = 2 | 4 |
| B | 1 | -1 | 3 | 2 * 2 = 4 | 8 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int uniqueLetterString(string s) {
        int n = s.size();
        vector<vector<int>> positions(26, vector<int>{-1});  // -1 means "no previous copy"
        for (int i = 0; i < n; i++) positions[s[i] - 'A'].push_back(i);
        long long total = 0;
        for (vector<int>& at : positions) {
            at.push_back(n);  // n means "no next copy"
            // the first and last entries are the two fake positions
            for (int k = 1; k + 1 < (int)at.size(); k++) {
                total += (long long)(at[k] - at[k - 1]) * (at[k + 1] - at[k]);
            }
        }
        return (int)total;
    }
};

int main() {
    Solution solution;
    assert(solution.uniqueLetterString("ABA") == 8);
    assert(solution.uniqueLetterString("ABC") == 10);
    assert(solution.uniqueLetterString("A") == 1);
    assert(solution.uniqueLetterString("AAAA") == 4);  // only the 4 single letters count
    assert(solution.uniqueLetterString("LEETCODE") == 92);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each index is stored and read a constant number of times. O(n) space for the position lists.

**Follow-up:** "Use O(1) extra space." Keep only the last two positions of each letter. When a new copy arrives, the previous one now knows its `next`, so add it. At the end, close the last copy of each letter with `next = n`.

### P6. Sum of Subsequence Widths ([LeetCode 891](https://leetcode.com/problems/sum-of-subsequence-widths/), Hard)

**Problem:** The width of a sequence is its maximum minus its minimum. Return the sum of widths over all non-empty subsequences, modulo 10^9 + 7. The array has up to 100,000 elements.

**Example:** `nums = [2, 1, 3]` gives `6`. The widths of the 7 subsequences are 0, 0, 0 (single elements), 1, 1, 2 (pairs) and 2 (all three).

**Pattern:** Contribution technique, Sorting

**How to recognize it:** "All subsequences" with "max" and "min". Order does not change a max or a min, so sorting is allowed.

**Brute force:** Build all `2^n` subsequences and scan each. O(2^n * n) time.

**Key idea:** The sum of widths is (sum of all maximums) minus (sum of all minimums). After sorting, `nums[i]` is the max `2^i` times and the min `2^(n-1-i)` times. So it contributes `nums[i] * (2^i - 2^(n-1-i))`.

**Dry run:** sorted `[1, 2, 3]`, `n = 3`.

| i | Value | `2^i` | `2^(n-1-i)` | Contribution | Total |
|---|---|---|---|---|---|
| 0 | 1 | 1 | 4 | 1 * (1 - 4) = -3 | -3 |
| 1 | 2 | 2 | 2 | 0 | -3 |
| 2 | 3 | 4 | 1 | 3 * (4 - 1) = 9 | 6 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int sumSubseqWidths(vector<int>& nums) {
        const long long MOD = 1000000007;
        sort(nums.begin(), nums.end());
        int n = nums.size();
        vector<long long> power(n, 1);  // power[i] = 2^i mod MOD
        for (int i = 1; i < n; i++) power[i] = power[i - 1] * 2 % MOD;
        long long total = 0;
        for (int i = 0; i < n; i++) {
            // + MOD, because the difference of two remainders can be negative
            long long times = (power[i] - power[n - 1 - i] + MOD) % MOD;
            total = (total + times * nums[i]) % MOD;
        }
        return (int)total;
    }
};

int main() {
    Solution solution;
    vector<int> a{2, 1, 3}, one{2}, same{5, 5, 5};
    assert(solution.sumSubseqWidths(a) == 6);
    assert(solution.sumSubseqWidths(one) == 0);
    assert(solution.sumSubseqWidths(same) == 0);  // equal values: width 0 everywhere
    // 34 ones and one 2: width is 1 when the 2 and some 1 are taken, so 2^34 - 1 in total.
    vector<int> big(34, 1);
    big.push_back(2);
    assert(solution.sumSubseqWidths(big) == ((1LL << 34) - 1) % 1000000007);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for sorting, then O(n). O(n) space for the powers.

**Follow-up:** "Only subsequences of size exactly `k`?" Replace `2^i` with "choose `k - 1` of the `i` smaller elements", written `C(i, k - 1)`, and do the same for the minimum with `n - 1 - i`. See [combinatorics](../11-math-geometry-games/04-combinatorics.md).

### P7. Sum of Total Strength of Wizards ([LeetCode 2281](https://leetcode.com/problems/sum-of-total-strength-of-wizards/), Hard)

**Problem:** The strength of a subarray is its minimum times its sum. Return the total strength of all subarrays, modulo 10^9 + 7. There are up to 100,000 positive values, each at most 10^9.

**Example:** `strength = [1, 3, 1, 2]` gives `44`. For instance, `[3, 1]` adds `1 * 4 = 4`.

**Pattern:** Contribution technique, Monotonic stack, Prefix sum

**How to recognize it:** A total over all subarrays that uses the **minimum**, so the minimum is the owner and a stack finds its span. The value also uses the **sum**, so you need the total of many subarray sums at once.

**Brute force:** For every start, extend to the right, keeping the minimum and the sum. O(n^2) time.

**Key idea:** Let `i` own the subarrays where it is the minimum, with `left` and `right` as in [section 6](#6-min-and-max-over-subarrays-add-a-monotonic-stack). There are `A = i - left` starts and `B = right - i` ends. You need the total of their sums.

1. Let `P[k]` be the sum of the first `k` values. Then `sum(l..r) = P[r+1] - P[l]`.
2. Each `P[r+1]` is used `A` times, once with every start. Each `P[l]` is used `B` times.
3. So the total is `A * (P[i+1] + ... + P[right]) - B * (P[left+1] + ... + P[i])`.
4. Both brackets are sums of a range of `P`. So build prefix sums of `P`: `Q[k] = P[0] + ... + P[k-1]`.

Then `endSide = Q[right+1] - Q[i+1]` and `startSide = Q[i+1] - Q[left+1]`. The contribution is `strength[i] * (A * endSide - B * startSide)`.

**Dry run:** `P = [0, 1, 4, 5, 7]` and `Q = [0, 0, 1, 5, 10, 17]`.

| i | Value | left | right | A | B | endSide | startSide | Sum of sums | Contribution |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 1 | -1 | 2 | 1 | 2 | 5 | 0 | 5 | 5 |
| 1 | 3 | 0 | 2 | 1 | 1 | 4 | 1 | 3 | 9 |
| 2 | 1 | -1 | 4 | 3 | 2 | 12 | 5 | 26 | 26 |
| 3 | 2 | 2 | 4 | 1 | 1 | 7 | 5 | 2 | 4 |

The contributions add to 44.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int totalStrength(vector<int>& strength) {
        const long long MOD = 1000000007;
        int n = strength.size();
        vector<int> left(n, -1), right(n, n), st;
        for (int i = 0; i < n; i++) {
            while (!st.empty() && strength[st.back()] >= strength[i]) {
                right[st.back()] = i;  // first value on the right that is smaller or equal
                st.pop_back();
            }
            if (!st.empty()) left[i] = st.back();  // nearest strictly smaller value on the left
            st.push_back(i);
        }
        vector<long long> p(n + 1, 0), q(n + 2, 0);
        for (int k = 0; k < n; k++) p[k + 1] = (p[k] + strength[k]) % MOD;
        for (int k = 0; k <= n; k++) q[k + 1] = (q[k] + p[k]) % MOD;
        long long total = 0;
        for (int i = 0; i < n; i++) {
            long long starts = i - left[i], ends = right[i] - i;
            long long endSide = (q[right[i] + 1] - q[i + 1] + MOD) % MOD;
            long long startSide = (q[i + 1] - q[left[i] + 1] + MOD) % MOD;
            long long sums = (starts * endSide - ends * startSide) % MOD;
            sums = (sums + MOD) % MOD;  // % keeps the sign in C++
            total = (total + sums * strength[i]) % MOD;
        }
        return (int)total;
    }
};

long long slowTotal(const vector<int>& a) {  // only for small values
    long long total = 0;
    for (int l = 0; l < (int)a.size(); l++) {
        long long smallest = a[l], sum = 0;
        for (int r = l; r < (int)a.size(); r++) {
            smallest = min(smallest, (long long)a[r]);
            sum += a[r];
            total += smallest * sum;
        }
    }
    return total % 1000000007;
}

int main() {
    Solution solution;
    vector<int> a{1, 3, 1, 2}, b{5, 4, 6}, ties{2, 2}, big{1000000000, 1000000000};
    assert(solution.totalStrength(a) == 44);
    assert(solution.totalStrength(b) == 213);
    assert(solution.totalStrength(ties) == 16);  // 4 + 4 + 8
    // 10^9 is MOD - 7, so it acts like -7. The total is 4 * 10^9 * 10^9, so it acts like 4 * 49.
    assert(solution.totalStrength(big) == 196);
    mt19937 rng(7);
    for (int round = 0; round < 500; round++) {
        vector<int> v(1 + rng() % 8);
        for (int& x : v) x = 1 + rng() % 4;  // small range, so ties are common
        assert(solution.totalStrength(v) == slowTotal(v));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each index is pushed and popped at most once, and the other loops are single passes. O(n) space for the stack and the arrays.

**Edge cases:** equal values; very large values; a rising array, where the stack grows to size `n`.

## Common pitfalls

1. **Multiplying in `int`.** `(i + 1) * (n - i)` reaches about 2.5 billion when `n = 100,000`. Fix: make one factor `long long` before you multiply.
2. **The same comparison on both sides.** Equal minimums are then counted twice or never. Fix: one side strict, the other non-strict. Test with `[2, 2]`.
3. **Wrong fake positions.** Using 0 and `n - 1` when there is no previous or next copy loses subarrays at the borders. Fix: use -1 and `n`.
4. **Negative remainders.** In C++, `(a - b) % MOD` can be negative. Fix: `(a - b + MOD) % MOD`, when `a` and `b` are already between 0 and `MOD - 1`.
5. **Building powers of 2 with `1 << i`.** It overflows once `i` reaches 31. Fix: build a table, doubling and taking the remainder each time.
6. **Adding values in a XOR total.** `x` taken `count` times in a XOR is not `x * count`. It is `x` if `count` is odd, and 0 if it is even.
7. **Splitting a value that does not split.** "The square of the number of distinct letters" is not a sum of single-letter credits. You need another idea, such as pairs of owners or a data structure.

## Practice list

- [ ] [Sum of All Subset XOR Totals](https://leetcode.com/problems/sum-of-all-subset-xor-totals/) (LeetCode 1863, Easy): each bit that appears is on in half of the subsets.
- [ ] [Number of Substrings With Only 1s](https://leetcode.com/problems/number-of-substrings-with-only-1s/) (LeetCode 1513, Medium): each `1` ends as many good substrings as the current run length.
- [ ] [Total Hamming Distance](https://leetcode.com/problems/total-hamming-distance/) (LeetCode 477, Medium): ones times zeros at each bit.
- [ ] [Sum of Digit Differences of All Pairs](https://leetcode.com/problems/sum-of-digit-differences-of-all-pairs/) (LeetCode 3153, Medium): handle one digit position at a time.
- [ ] [Sum of Absolute Differences in a Sorted Array](https://leetcode.com/problems/sum-of-absolute-differences-in-a-sorted-array/) (LeetCode 1685, Medium): handle the elements before and after each index separately, with prefix sums.
- [ ] [Sum of Subarray Ranges](https://leetcode.com/problems/sum-of-subarray-ranges/) (LeetCode 2104, Medium): total of maximums minus total of minimums.
- [ ] [Maximum Subarray Min-Product](https://leetcode.com/problems/maximum-subarray-min-product/) (LeetCode 1856, Medium): the same spans, but take the best instead of the total.
- [ ] [Maximum and Minimum Sums of at Most Size K Subsequences](https://leetcode.com/problems/maximum-and-minimum-sums-of-at-most-size-k-subsequences/) (LeetCode 3428, Medium): sort, then count with combinations.
- [ ] [Find XOR Sum of All Pairs Bitwise AND](https://leetcode.com/problems/find-xor-sum-of-all-pairs-bitwise-and/) (LeetCode 1835, Hard): look at the parity of each bit.
- [ ] [Power of Heroes](https://leetcode.com/problems/power-of-heroes/) (LeetCode 2681, Hard): sort, and keep a running weighted sum of the possible minimums.

## Interview questions

<details>
<summary><strong>Q1. What is the contribution technique, in two sentences?</strong></summary>

Instead of adding the value of every group, I count the groups that use each element, multiply, and add over the elements. The total is the same, because I only changed the order of addition.

</details>

<details>
<summary><strong>Q2. In a sum of subarray minimums, why is one comparison strict and the other not?</strong></summary>

A subarray can hold several equal minimums, and exactly one of them must own it. If the left side stops only at a strictly smaller value and the right side stops at a smaller or equal value, the owner is the last copy. The mirrored rule also works and picks the first copy.

</details>

<details>
<summary><strong>Q3. Why may you sort for subsequence widths, but not for subarray minimums?</strong></summary>

The width of a subsequence depends only on which elements are chosen. A subarray depends on which elements are neighbors, and sorting changes the neighbors.

</details>

<details>
<summary><strong>Q4. How do you check a counting formula during an interview?</strong></summary>

I list the groups of a tiny input with a repeated value by hand. I also add up the counts of all owners. If every element of a group is an owner, the sum must equal the total length of all groups. If each group has exactly one owner, such as its minimum, the sum must equal the number of groups. If time allows, I compare with a brute force.

</details>
