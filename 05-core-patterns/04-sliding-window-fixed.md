# Sliding Window: Fixed Size

> **Level:** Beginner · **Priority:** T1 · **Time:** 180 min · **Read first:** [Arrays from zero](../02-arrays-strings-hashing/01-arrays-from-zero.md), [Hash tables from zero](../02-arrays-strings-hashing/03-hash-tables-from-zero.md) · **Next:** [Sliding window: variable size](05-sliding-window-variable.md)

A fixed sliding window checks every contiguous piece of one given length in a single pass. (Contiguous means next to each other, with no gaps.) You learn to update the answer for one piece from the answer for the piece before it.

## Quick revision

- A **window** is a contiguous part of an array (a **subarray**) or of a string (a **substring**). Here its length is always k.
- Each slide does two things: one item **enters** on the right and one item **leaves** on the left.
- The loop: add `nums[right]`. If `right >= k`, remove `nums[right - k]`. If `right >= k - 1`, the window is full, so use it.
- The window that ends at `right` starts at `right - k + 1`. An array of n items has `n - k + 1` windows.
- With O(1) updates, it costs O(n) time for any k. Recomputing every window costs O((n - k + 1) * k).
- You must be able to **undo** the item that leaves. A sum, a count and a frequency table can. A maximum cannot.
- For a maximum or minimum of each window, use a [monotonic queue](13-monotonic-queue.md).
- An **anagram** of `p` has the same letters the same number of times. So it has the length of `p`, and the window is fixed.
- A **matches counter** counts how many of the 26 letters have the right count. The window is an anagram when it reaches 26.
- Taking k items from the two ends leaves one middle window of length `n - k`.
- The size is often hidden: `|p|` (the length of `p`), `2 * radius + 1`, `n - k`, or the number of words times the word length.
- If only a few lengths are possible, such as `m * k` for m from 1 to 26, run one fixed window for each length.
- A `k` in the problem is not always a size. "At most k distinct" is a limit, so the window varies.
- Start a "best sum" from the first full window or a very small number. 0 is wrong if sums can be negative.

## How to recognize it

Ask these four questions. If all four answers are yes, use a fixed sliding window.

1. Is the input a line of items, such as an array, a string or a circle of values?
2. Is the answer about **contiguous** pieces?
3. Do you know the **length** of the piece before you start the scan? A short list of possible lengths also counts.
4. When one item enters and one item leaves, can you update what you need quickly?

```mermaid
flowchart TD
    A{"Is the piece contiguous?"} -->|No| B["Not a window. Think of sorting, a heap or DP"]
    A -->|Yes| C{"Is its length known before the scan?"}
    C -->|No| D["Variable window, prefix sums or Kadane"]
    C -->|Yes| E{"Can you remove the leaving item from your state?"}
    E -->|"Yes: sum, count, table"| F["Fixed sliding window"]
    E -->|"No: max, min, median"| G["Monotonic queue, two heaps or ordered set"]
```

| Words in the problem | Window length | What to keep |
|---|---|---|
| "subarray of size k", "substring of length k", "k consecutive" | k | Whatever the question asks about |
| "average of a subarray of length k" | k | The sum |
| "for every window of size k, report ..." | k | A state that gives one output per window |
| "all elements in the subarray are distinct", with a length | k | A frequency table (how many times each value is inside) |
| "permutation of p appears in s", "anagram" | the length of p | Letter counts |
| "the average within radius k" | 2k + 1 | The sum, centered on an index |
| "the next k elements" of a circular array | the size of k, ignoring its sign | The sum, with indexes taken modulo n |
| "take exactly k items from the start or the end" | n - k, for the items you **leave** | The sum of the middle |
| "you may use the power once, for m minutes in a row" | m | The extra gain inside the window |
| "concatenation of all words", all words of one length | words times word length | Word counts |
| "each letter occurs exactly k times", lowercase letters | m * k, for each m from 1 to 26 | Letter counts, and how many equal k |
| "swap any two items to group all 1s" | the number of 1s | The count of 1s inside |
| "two equal values at most k positions apart" | the last k items | A set of the values inside |

### A k is not always a window size

Many problems have a number called k. Read what k **measures** before you pick a tool.

| Phrase | What k is | Tool |
|---|---|---|
| "subarray of size k" | The length | Fixed window |
| "at most k distinct values" | A limit on the content | [Variable window](05-sliding-window-variable.md) |
| "subarray with sum equal to k" | A target value | [Prefix sums and a hash map](06-prefix-sums.md) |
| "length at least k" | A lower limit on the length | [Prefix sums](06-prefix-sums.md), [Kadane](08-kadane-and-subarray-dp.md), or [binary search on the answer](../04-sorting-searching/07-binary-search-on-answer.md) |
| "split into k subarrays" | A number of pieces | Usually [DP](../09-dynamic-programming/01-dp-from-zero.md), greedy or binary search on the answer |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "longest" or "shortest" piece that obeys a rule | [Variable window](05-sliding-window-variable.md) | The length is the answer, so you cannot fix it in advance. |
| The maximum or minimum of every window | [Monotonic queue](13-monotonic-queue.md) | When the maximum leaves, one number cannot tell you the next largest. |
| The median of every window | [Two heaps](15-two-heaps.md) or an [ordered set](19-ordered-set-patterns.md) | You need the middle of a sorted view after each removal. |
| Many sum questions about ranges of different lengths | [Prefix sums](06-prefix-sums.md) | The ranges do not move one step at a time. |
| "subsequence of size k" (you may skip items) | Sorting, a heap or DP | A window cannot skip items. |
| Take from both ends **until** a condition holds | [Variable window](05-sliding-window-variable.md) on the middle part | The number of items you take is not given, so the middle has no fixed length. |
| Two players take turns at the two ends | [Game theory](../11-math-geometry-games/08-game-theory.md) or [interval DP](../09-dynamic-programming/09-interval-dp.md) | The opponent also chooses, so your cards are not just "some from each end". |
| A pattern must appear with its letters **in order** | [KMP](../10-string-algorithms/02-kmp.md) or [rolling hash](../10-string-algorithms/04-rabin-karp-and-rolling-hash.md) | Letter counts ignore order. |

## 1. The idea in plain English

A fitness app shows your steps for the last 3 days. When a new day ends, the app does not add three numbers again. It adds the new day and subtracts the day that is now too old.

Here is a tiny problem: **find the largest sum of 3 numbers in a row.**

```text
nums = [2, 1, 5, 1, 3, 2]     k = 3

[2  1  5] 1  3  2     sum 8
 2 [1  5  1] 3  2     sum 8 - 2 + 1 = 7
 2  1 [5  1  3] 2     sum 7 - 1 + 3 = 9
 2  1  5 [1  3  2]    sum 9 - 5 + 2 = 6
```

The same run, one row for each index. `right` is the last index of the window.

| right | Enters | Leaves | Window | Sum | Best |
|---|---|---|---|---|---|
| 0 | 2 | none | `[2]` | 2 | not full yet |
| 1 | 1 | none | `[2, 1]` | 3 | not full yet |
| 2 | 5 | none | `[2, 1, 5]` | 8 | 8 |
| 3 | 1 | 2 | `[1, 5, 1]` | 7 | 8 |
| 4 | 3 | 1 | `[5, 1, 3]` | 9 | 9 |
| 5 | 2 | 5 | `[1, 3, 2]` | 6 | 9 |

The answer is 9.

## 2. Why it beats recomputing

In the picture above, the first two windows both hold `1` and `5`. Only one item left and one entered. The slow way adds the shared items again for every window. There are `n - k + 1` windows with k items each. With n = 100,000 and k = 50,000, that is 50,001 * 50,000, about 2.5 billion additions. The sliding window does at most 2n additions and subtractions, about 200,000.

The saving works only if you can **remove** the leaving item from what you remember. This memory is called the **window state**.

| State you need | When an item enters | When an item leaves | Easy to slide? |
|---|---|---|---|
| Sum | add it | subtract it | Yes |
| Count of items with a property (vowels, zeros) | add 1 if it has the property | subtract 1 if it has it | Yes |
| Frequency table | `count[x]++` | `count[x]--` | Yes |
| Number of distinct values | add 1 when `count[x]` becomes 1 | subtract 1 when `count[x]` becomes 0 | Yes, with the table |
| XOR of all items | `state ^= x` | `state ^= x` again | Yes |
| Bitwise OR or AND | combine it | no reverse operation | Only with one counter for each bit |
| Maximum or minimum | take the larger or smaller | no reverse operation | No: use a [monotonic queue](13-monotonic-queue.md) |

## 3. The templates

The standard fixed window loop has three steps in this order:

1. **Add** the item at `right`.
2. **Remove** the item at `right - k`, if that index exists.
3. **Use** the window, if it is full (`right >= k - 1`).

After step 2 the window holds exactly the indexes from `max(0, right - k + 1)` to `right`.

### Template 1: a number as the state

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// The largest sum of k items in a row. Needs 1 <= k <= nums.size().
long long maxWindowSum(const vector<int>& nums, int k) {
    long long sum = 0;                  // k ints can add up to more than an int holds
    long long best = LLONG_MIN;         // not 0: every window sum may be negative
    for (int right = 0; right < (int)nums.size(); right++) {
        sum += nums[right];                          // 1. add
        if (right >= k) sum -= nums[right - k];      // 2. remove
        if (right >= k - 1) best = max(best, sum);   // 3. use the full window
    }
    return best;
}

int main() {
    assert(maxWindowSum({2, 1, 5, 1, 3, 2}, 3) == 9);
    assert(maxWindowSum({-4, -2, -7}, 2) == -6);   // all negative: -4 + -2
    assert(maxWindowSum({5}, 1) == 5);
    assert(maxWindowSum({2000000000, 2000000000}, 2) == 4000000000LL);
    cout << "All tests passed\n";
}
```

### Template 2: a frequency table as the state

Question: **how many distinct values does each window hold?**

```text
nums = [1, 2, 1, 3, 3], k = 3

add 1                table {1:1}              not full
add 2                table {1:1, 2:1}         not full
add 1                table {1:2, 2:1}         distinct 2
add 3, remove 1      table {1:1, 2:1, 3:1}    distinct 3
add 3, remove 2      table {1:1, 3:2}         distinct 2
```

The number of distinct values is the number of keys in the table. So a key must be **erased** when its count reaches 0.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// The number of distinct values in every window of size k. Needs k >= 1.
// If k is larger than the array, there is no window and the result is empty.
vector<int> distinctInEveryWindow(const vector<int>& nums, int k) {
    unordered_map<int, int> count;   // value -> copies inside the window
    vector<int> result;
    for (int right = 0; right < (int)nums.size(); right++) {
        count[nums[right]]++;
        if (right >= k) {
            int old = nums[right - k];
            if (--count[old] == 0) count.erase(old);  // size() must see only values inside
        }
        if (right >= k - 1) result.push_back((int)count.size());
    }
    return result;
}

int main() {
    assert(distinctInEveryWindow({1, 2, 1, 3, 3}, 3) == vector<int>({2, 3, 2}));
    assert(distinctInEveryWindow({7, 7, 7}, 2) == vector<int>({1, 1}));
    assert(distinctInEveryWindow({4, 5}, 3).empty());   // no full window
    cout << "All tests passed\n";
}
```

This is O(n) time on average, because each hash table operation is O(1) on average. The space is O(k), not counting the result. When the values are lowercase letters, use `array<int, 26>` instead of a hash map.

## 4. Anagram windows and the matches counter

An **anagram** of a string uses exactly the same letters, each the same number of times, in any order. `"ab"` and `"ba"` are anagrams. `"ab"` and `"abb"` are not.

So to find an anagram of `p` inside `s`, check every window of `s` with length `|p|`. The window is an anagram when its letter counts equal the counts of `p`.

| Way to compare each window | Cost for each window | Comment |
|---|---|---|
| Sort the window and compare with sorted `p` | O(m log m), where m is the length of `p` | Recomputes everything |
| Compare two arrays of 26 counts | O(26) | Short and fine for lowercase letters |
| Keep a matches counter | O(1) | Better when the alphabet is large |

**The matches counter.** Keep one array, `diff`:

```text
diff[c] = copies of c in the window  -  copies of c in p
matches = number of letters c with diff[c] == 0
```

All 26 letters have `diff[c] == 0` exactly when the window and `p` have the same count of every letter. That is the definition of an anagram. So the window is an anagram exactly when `matches == 26`.

One slide changes only two letters, so you never need to look at the other letters. For the changed letter: take it out of `matches` if it was counted, change it, and count it again if it is now 0.

```cpp snippet
auto change = [&](char c, int delta) {   // delta is +1 to enter, -1 to leave
    int i = c - 'a';
    if (diff[i] == 0) matches--;         // it may stop matching
    diff[i] += delta;
    if (diff[i] == 0) matches++;         // it may start matching
};
```

[P11](#p11-permutation-in-string-leetcode-567-medium) traces this counter. [P12](#p12-find-all-anagrams-in-a-string-leetcode-438-medium) shows a second form that counts the letters still **missing**.

## 5. Windows in disguise

### Picking from both ends is a middle window

You have a row of cards and must take exactly k of them. Each take is from the left end or the right end.

```text
cards = [1, 2, 3, 4, 5, 6, 1], k = 3

take 1 left, 2 right:    1 | 2  3  4  5 | 6  1
                       taken  left alone   taken
```

If you take i cards from the left and `k - i` from the right, the cards that stay form one block. It starts at index i and has length `n - k`. It also works the other way: a block of length `n - k` that starts at index i, for i from 0 to k, leaves i cards before it and `k - i` after it. So the choices and the middle blocks match one to one.

The total of all cards never changes. So **largest taken sum = total - smallest sum of a block of length n - k**.

### Where does the window sit?

| Shape | Indexes in the window | Notes |
|---|---|---|
| Ends at `right` | `right - k + 1` to `right` | The standard loop |
| Starts at `start` | `start` to `start + k - 1` | Useful for reporting start positions |
| Centered at `i` with radius r | `i - r` to `i + r` | Length `2r + 1`. It is full when `right = i + r` |
| Circular, starts at `start` | `(start + j) % n` for j from 0 to `k - 1` | The index wraps to 0 after `n - 1` |

In C++, `-1 % n` is `-1` (when n is larger than 1). To step backwards in a circle, write `(i - 1 + n) % n`.

## 6. Solved problems

### P1. Maximum Average Subarray I ([LeetCode 643](https://leetcode.com/problems/maximum-average-subarray-i/), Easy)

**Problem:** Find the largest average of any subarray with exactly k elements, where `1 <= k <= n`. An error below 0.00001 is accepted.

**Example:** `nums = [1, 12, -5, -6, 50, 3]`, `k = 4` gives `12.75`, from `[12, -5, -6, 50]` with sum 51.

**Pattern:** Fixed sliding window

**How to recognize it:** "Subarray" means contiguous, and its length is given as k.

**Brute force:** Add up each window from scratch. O((n - k + 1) * k) time.

**Key idea:** Every window is divided by the same k. So the largest average belongs to the largest sum. Compare sums, and divide once at the end.

**Dry run:**

| right | Enters | Leaves | Sum | Best sum |
|---|---|---|---|---|
| 0 | 1 | none | 1 | not full |
| 1 | 12 | none | 13 | not full |
| 2 | -5 | none | 8 | not full |
| 3 | -6 | none | 2 | 2 |
| 4 | 50 | 1 | 51 | 51 |
| 5 | 3 | 12 | 42 | 51 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    double findMaxAverage(vector<int>& nums, int k) {
        long long sum = 0, best = LLONG_MIN;
        for (int right = 0; right < (int)nums.size(); right++) {
            sum += nums[right];
            if (right >= k) sum -= nums[right - k];
            if (right >= k - 1) best = max(best, sum);
        }
        return (double)best / k;   // convert first, or the division drops the fraction
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 12, -5, -6, 50, 3}, b = {5}, c = {-3, -1};
    assert(fabs(solution.findMaxAverage(a, 4) - 12.75) < 1e-5);
    assert(fabs(solution.findMaxAverage(b, 1) - 5.0) < 1e-5);      // one element
    assert(fabs(solution.findMaxAverage(c, 2) - (-2.0)) < 1e-5);   // negative, with k = n
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each element enters once and leaves at most once. O(1) space.

**Follow-up:** "What if the length must be **at least** k?" The window size is no longer fixed. One method is [binary search on the answer](../04-sorting-searching/07-binary-search-on-answer.md): guess an average, then check whether some long enough subarray reaches it.

### P2. Minimum Recolors to Get K Consecutive Black Blocks ([LeetCode 2379](https://leetcode.com/problems/minimum-recolors-to-get-k-consecutive-black-blocks/), Easy)

**Problem:** A string holds `'B'` (black) and `'W'` (white) blocks. One operation paints a white block black. Find the fewest operations that give k black blocks in a row, where `1 <= k <= n`.

**Example:** `blocks = "WBBWWBBWBW"`, `k = 7` gives `3`. The first 7 blocks, `"WBBWWBB"`, hold three whites.

**Pattern:** Fixed sliding window

**How to recognize it:** "K consecutive" is a window of length k. "Fewest operations" sounds hard, but each operation fixes exactly one block.

**Brute force:** Count the whites in every window from scratch. O((n - k + 1) * k) time.

**Key idea:** Decide which window will become all black. Its cost is the number of whites inside it. Find the window with the fewest whites.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minimumRecolors(string blocks, int k) {
        int whites = 0, best = k;   // painting all k blocks is the worst case
        for (int right = 0; right < (int)blocks.size(); right++) {
            if (blocks[right] == 'W') whites++;
            if (right >= k && blocks[right - k] == 'W') whites--;
            if (right >= k - 1) best = min(best, whites);
        }
        return best;
    }
};

int main() {
    Solution solution;
    assert(solution.minimumRecolors("WBBWWBBWBW", 7) == 3);
    assert(solution.minimumRecolors("WBWBBBW", 2) == 0);   // "BB" already exists
    assert(solution.minimumRecolors("WWW", 3) == 3);       // paint everything
    assert(solution.minimumRecolors("B", 1) == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time with one pass. O(1) space.

### P3. Defuse the Bomb ([LeetCode 1652](https://leetcode.com/problems/defuse-the-bomb/), Easy)

**Problem:** `code` is a circular array of n numbers. Replace every number at once: with the sum of the next k numbers if `k > 0`, the sum of the previous `-k` numbers if `k < 0`, and 0 if `k = 0`. Here `-(n - 1) <= k <= n - 1`.

**Example:** `code = [5, 7, 1, 4]`, `k = 3` gives `[12, 10, 16, 13]`. Position 0 gets `7 + 1 + 4`.

**Pattern:** Fixed sliding window

**How to recognize it:** Each answer is the sum of `|k|` neighbors in a row. (`|k|` is k without its sign.) The next answer uses the same block, moved by one place around the circle.

**Brute force:** Add `|k|` numbers for each position. O(n * |k|) time.

**Key idea:** Only the **first** window depends on the sign of k. For position 0 it starts at index 1 when `k > 0`, and at index `n + k` when `k < 0`. After that, both cases slide one step to the right. Take indexes modulo n.

**Dry run:** `code = [5, 7, 1, 4]`, `k = 3`.

| i | Window indexes | Values | result[i] | Then add, remove |
|---|---|---|---|---|
| 0 | 1, 2, 3 | 7, 1, 4 | 12 | add 5, remove 7 |
| 1 | 2, 3, 0 | 1, 4, 5 | 10 | add 7, remove 1 |
| 2 | 3, 0, 1 | 4, 5, 7 | 16 | add 1, remove 4 |
| 3 | 0, 1, 2 | 5, 7, 1 | 13 | not needed |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> decrypt(vector<int>& code, int k) {
        int n = code.size();
        vector<int> result(n, 0);
        if (k == 0) return result;

        int size = abs(k);
        int start = k > 0 ? 1 : n + k;   // first window index for position 0
        int sum = 0;                     // at most 99 values of at most 100
        for (int j = start; j < start + size; j++) sum += code[j % n];

        for (int i = 0; i < n; i++) {
            result[i] = sum;
            sum += code[(start + size) % n] - code[start % n];
            start++;
        }
        return result;
    }
};

int main() {
    Solution solution;
    vector<int> a = {5, 7, 1, 4}, b = {2, 4, 9, 3}, c = {8};
    assert(solution.decrypt(a, 3) == vector<int>({12, 10, 16, 13}));
    assert(solution.decrypt(b, -2) == vector<int>({12, 5, 6, 13}));   // previous two
    assert(solution.decrypt(b, 0) == vector<int>({0, 0, 0, 0}));
    assert(solution.decrypt(c, 0) == vector<int>({0}));               // n = 1 forces k = 0
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time: at most n additions for the first window, then one update for each position. O(1) extra space, not counting the result.

**Edge cases:** `k = 0`; negative k; `|k| = n - 1`, where the window is everything except the item itself.

**Follow-up:** "Can you overwrite `code` itself?" Not directly, because later windows still need the old values. Write to a second array.

### P4. First negative integer in every window of size k (Classic, Easy)

**Problem:** For each window of size k, from left to right, report its first negative number. Report 0 if it has none. Here `1 <= k <= n`.

**Example:** `nums = [12, -1, -7, 8, -15, 30, 16, 28]`, `k = 3` gives `[-1, -1, -7, -15, -15, 0]`. The window `[8, -15, 30]` has first negative `-15`.

**Pattern:** Fixed sliding window, Queue simulation

**How to recognize it:** "Every window of size k" gives a fixed window. But "first negative" is not a number you can add and subtract. When it leaves, you need the **next** one.

**Brute force:** Scan every window for its first negative. O((n - k + 1) * k) time.

**Key idea:** Keep the indexes of the negative numbers inside the window in a queue. They enter in index order, so they also leave in that order. The front is the answer.

**Dry run:** the queue shows indexes. A window is reported from `right = 2`.

| right | nums[right] | Queue after add and remove | Reported |
|---|---|---|---|
| 0 | 12 | empty | not full |
| 1 | -1 | 1 | not full |
| 2 | -7 | 1, 2 | -1 |
| 3 | 8 | 1, 2 | -1 |
| 4 | -15 | 2, 4 (index 1 left) | -7 |
| 5 | 30 | 4 (index 2 left) | -15 |
| 6 | 16 | 4 | -15 |
| 7 | 28 | empty (index 4 left) | 0 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<int> firstNegativeInWindows(const vector<int>& nums, int k) {
    queue<int> negatives;   // indexes of negative values in the window, oldest first
    vector<int> result;
    for (int right = 0; right < (int)nums.size(); right++) {
        if (nums[right] < 0) negatives.push(right);
        // Only one index leaves per step, and if it is here, it is at the front.
        if (!negatives.empty() && negatives.front() <= right - k) negatives.pop();
        if (right >= k - 1) {
            result.push_back(negatives.empty() ? 0 : nums[negatives.front()]);
        }
    }
    return result;
}

int main() {
    assert(firstNegativeInWindows({12, -1, -7, 8, -15, 30, 16, 28}, 3)
           == vector<int>({-1, -1, -7, -15, -15, 0}));
    assert(firstNegativeInWindows({1, 2, 3}, 2) == vector<int>({0, 0}));   // no negatives
    assert(firstNegativeInWindows({-5, 4, -6}, 1) == vector<int>({-5, 0, -6}));
    assert(firstNegativeInWindows({-2, -2, 3}, 3) == vector<int>({-2}));   // k = n
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each index is pushed at most once and popped at most once. O(k) space for the queue.

**Follow-up:** "Can you use O(1) extra space?" Yes. Keep one index `first`. Before each report, move it forward while it is left of the window, or while it is before `right` and `nums[first]` is not negative. It never moves back. Report `nums[first]` if it is negative, else 0. A [monotonic queue](13-monotonic-queue.md) is the next step: it keeps candidates for the maximum.

### P5. Maximum Number of Vowels in a Substring of Given Length ([LeetCode 1456](https://leetcode.com/problems/maximum-number-of-vowels-in-a-substring-of-given-length/), Medium)

**Problem:** Find the largest number of vowels (`a, e, i, o, u`) in any substring of length k. The string has lowercase letters, and `1 <= k <= s.size()`.

**Example:** `s = "abciiidef"`, `k = 3` gives `3`, from `"iii"`.

**Pattern:** Fixed sliding window

**How to recognize it:** "Substring of given length" fixes the size. The question counts items with a property, and a count is easy to undo.

**Brute force:** Count the vowels of every substring from scratch. O((n - k + 1) * k) time.

**Key idea:** Add 1 when a vowel enters. Subtract 1 when a vowel leaves.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxVowels(string s, int k) {
        auto isVowel = [](char c) { return string("aeiou").find(c) != string::npos; };
        int vowels = 0, best = 0;
        for (int right = 0; right < (int)s.size(); right++) {
            vowels += isVowel(s[right]);              // true counts as 1
            if (right >= k) vowels -= isVowel(s[right - k]);
            best = max(best, vowels);   // a part window never beats the full one around it
        }
        return best;
    }
};

int main() {
    Solution solution;
    assert(solution.maxVowels("abciiidef", 3) == 3);
    assert(solution.maxVowels("rhythm", 4) == 0);     // no vowels
    assert(solution.maxVowels("leetcode", 3) == 2);   // "lee"
    assert(solution.maxVowels("a", 1) == 1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each character enters once and leaves at most once. O(1) space.

**Follow-up:** "Why is there no `right >= k - 1` check?" Counts cannot be negative. So the first k - 1 part windows have no more vowels than the first full window. This shortcut is safe only for a maximum of such a count. For a minimum it is wrong.

### P6. Number of Sub-arrays of Size K and Average Greater than or Equal to Threshold ([LeetCode 1343](https://leetcode.com/problems/number-of-sub-arrays-of-size-k-and-average-greater-than-or-equal-to-threshold/), Medium)

**Problem:** Count the subarrays of size k whose average is at least `threshold`, where `1 <= k <= n`.

**Example:** `arr = [2, 2, 2, 2, 5, 5, 5, 8]`, `k = 3`, `threshold = 4` gives `3`: `[2, 5, 5]`, `[5, 5, 5]` and `[5, 5, 8]`.

**Pattern:** Fixed sliding window

**How to recognize it:** "Sub-arrays of size k" is the window. "Average" is the sum divided by a constant. "Number of" means you count windows instead of keeping the best one.

**Brute force:** Sum every window again. O((n - k + 1) * k) time.

**Key idea:** `sum / k >= threshold` is the same as `sum >= threshold * k`. The right side never changes, and you need no fractions.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int numOfSubarrays(vector<int>& arr, int k, int threshold) {
        long long need = (long long)threshold * k;   // the smallest sum that passes
        long long sum = 0;
        int count = 0;                               // at most n windows
        for (int right = 0; right < (int)arr.size(); right++) {
            sum += arr[right];
            if (right >= k) sum -= arr[right - k];
            if (right >= k - 1 && sum >= need) count++;
        }
        return count;
    }
};

int main() {
    Solution solution;
    vector<int> a = {2, 2, 2, 2, 5, 5, 5, 8}, b = {11, 13, 17, 23, 29, 31, 7, 5, 2, 3}, c = {1};
    assert(solution.numOfSubarrays(a, 3, 4) == 3);
    assert(solution.numOfSubarrays(b, 3, 5) == 6);   // averages are not whole numbers
    assert(solution.numOfSubarrays(c, 1, 2) == 0);
    assert(solution.numOfSubarrays(c, 1, 0) == 1);   // threshold 0 accepts everything
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time with one pass. O(1) space.

**Edge cases:** the average equals the threshold exactly (it counts); `k = n`.

**Follow-up:** "What if the average must be **greater** than the threshold?" Use `sum > need`. Integer division would be wrong here: with sum 13, k = 3 and threshold 4, `13 / 3 > 4` is false, but the average is above 4.

### P7. Grumpy Bookstore Owner ([LeetCode 1052](https://leetcode.com/problems/grumpy-bookstore-owner/), Medium)

**Problem:** In minute i, `customers[i]` people visit a shop. They are unhappy if `grumpy[i] = 1`. Once, the owner can stay calm for `minutes` minutes in a row. Find the most happy customers possible, where `1 <= minutes <= n`.

**Example:** `customers = [1, 0, 1, 2, 1, 1, 7, 5]`, `grumpy = [0, 1, 0, 1, 0, 1, 0, 1]`, `minutes = 3` gives `16`. The best choice is the last 3 minutes.

**Pattern:** Fixed sliding window

**How to recognize it:** A power used "once" for a given number of minutes **in a row** is a fixed window that you place somewhere.

**Brute force:** Try every start and recount the whole day. O(n^2) time.

**Key idea:** Split the total into two parts. The **base** is the customers in calm minutes. They are happy wherever you put the window. The **gain** is the customers in grumpy minutes inside the window. So add the base to the largest gain of any window.

**Dry run:** the gain of one minute is `customers[i] * grumpy[i]`, so the gains are `[0, 0, 0, 2, 0, 1, 0, 5]`. The base is `1 + 1 + 1 + 7 = 10`.

| right | Gain enters | Gain leaves | Window gain | Best gain |
|---|---|---|---|---|
| 0 to 2 | 0, 0, 0 | none | 0 | 0 |
| 3 | 2 | 0 | 2 | 2 |
| 4 | 0 | 0 | 2 | 2 |
| 5 | 1 | 0 | 3 | 3 |
| 6 | 0 | 2 | 1 | 3 |
| 7 | 5 | 0 | 6 | 6 |

The answer is `10 + 6 = 16`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxSatisfied(vector<int>& customers, vector<int>& grumpy, int minutes) {
        int base = 0, gain = 0, bestGain = 0;   // at most 20,000 * 1000 customers
        for (int right = 0; right < (int)customers.size(); right++) {
            if (grumpy[right] == 0) base += customers[right];
            else gain += customers[right];
            int old = right - minutes;
            if (old >= 0 && grumpy[old] == 1) gain -= customers[old];
            bestGain = max(bestGain, gain);     // gains are never negative
        }
        return base + bestGain;
    }
};

int main() {
    Solution solution;
    vector<int> c = {1, 0, 1, 2, 1, 1, 7, 5}, g = {0, 1, 0, 1, 0, 1, 0, 1};
    assert(solution.maxSatisfied(c, g, 3) == 16);
    vector<int> one = {1}, calm = {0};
    assert(solution.maxSatisfied(one, calm, 1) == 1);   // nothing to gain
    vector<int> d = {4, 6}, bad = {1, 1};
    assert(solution.maxSatisfied(d, bad, 1) == 6);      // can save only one minute
    assert(solution.maxSatisfied(d, bad, 2) == 10);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time with one pass. O(1) space.

**Edge cases:** never grumpy; always grumpy; `minutes = n`.

**Follow-up:** "What if the power can be used twice, without overlap?" Slide the second window, and remember the best first window that ends before it. See [Maximum Sum of Two Non-Overlapping Subarrays](https://leetcode.com/problems/maximum-sum-of-two-non-overlapping-subarrays/) (LeetCode 1031). There the two lengths can differ, so try both orders.

### P8. K Radius Subarray Averages ([LeetCode 2090](https://leetcode.com/problems/k-radius-subarray-averages/), Medium)

**Problem:** For each index i, report the average of the elements from `i - k` to `i + k`, rounded down (values are not negative). Report -1 if either side has fewer than k elements.

**Example:** `nums = [7, 4, 3, 9, 1, 8, 5, 2, 6]`, `k = 3` gives `[-1, -1, -1, 5, 4, 4, -1, -1, -1]`. At index 3 the sum is 37, and `37 / 7 = 5`.

**Pattern:** Fixed sliding window

**How to recognize it:** "Radius k" means k neighbors on each side. So every window has length `2k + 1`, and its answer belongs to the **center**.

**Brute force:** Add `2k + 1` values around each center. O(n * k) time when the windows fit, which is up to O(n^2).

**Key idea:** Run the normal loop with size `2k + 1`. When the window ends at `right`, its center is `right - k`. Start with all answers at -1, so the borders need no extra code.

**Dry run:** the first full window ends at `right = 6`.

| right | Window sum | Center | Average |
|---|---|---|---|
| 6 | 37 | 3 | 5 |
| 7 | 37 - 7 + 2 = 32 | 4 | 4 |
| 8 | 32 - 4 + 6 = 34 | 5 | 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> getAverages(vector<int>& nums, int k) {
        int n = nums.size(), size = 2 * k + 1;   // k is at most 100,000, so no overflow
        vector<int> result(n, -1);
        long long sum = 0;                       // up to 100,000 values of 100,000
        for (int right = 0; right < n; right++) {
            sum += nums[right];
            if (right >= size) sum -= nums[right - size];
            if (right >= size - 1) result[right - k] = (int)(sum / size);
        }
        return result;
    }
};

int main() {
    Solution solution;
    vector<int> a = {7, 4, 3, 9, 1, 8, 5, 2, 6}, b = {100000}, c = {8};
    assert(solution.getAverages(a, 3) == vector<int>({-1, -1, -1, 5, 4, 4, -1, -1, -1}));
    assert(solution.getAverages(b, 0) == vector<int>({100000}));      // window is the item
    assert(solution.getAverages(c, 100000) == vector<int>({-1}));     // window never fits
    vector<int> big(100000, 100000);                                  // int sum would overflow
    assert(solution.getAverages(big, 40000)[50000] == 100000);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time with one pass. O(1) extra space, not counting the result.

**Follow-up:** "What if the numbers arrive as a stream?" Keep the last `2k + 1` values in a queue. Each answer comes k values late, because you must wait for the right side.

### P9. Maximum Points You Can Obtain from Cards ([LeetCode 1423](https://leetcode.com/problems/maximum-points-you-can-obtain-from-cards/), Medium)

**Problem:** Take exactly k cards, one at a time, each from the left or right end of the row. Find the largest total of the taken cards, where `1 <= k <= n`.

**Example:** `cardPoints = [1, 2, 3, 4, 5, 6, 1]`, `k = 3` gives `12`: take `5, 6, 1` from the right.

**Pattern:** Fixed sliding window

**How to recognize it:** "From the beginning or the end" with an **exact** count k. What you leave is one block of length `n - k`.

**Brute force:** Try each split, i cards from the left and `k - i` from the right, and add them up. O(k^2) time. Trying all orders of left and right takes about 2^k paths.

**Key idea:** Find the smallest sum of a block of length `n - k`, and subtract it from the total.

A greedy rule, "always take the larger end", fails. In `[1, 100, 2, 3]` with `k = 2`, it gives `3 + 2 = 5`. Taking `1 + 100` gives 101.

**Dry run:** the total is 22 and the block length is 4.

| Block start | Block left alone | Block sum | Score = 22 - sum |
|---|---|---|---|
| 0 | `[1, 2, 3, 4]` | 10 | 12 |
| 1 | `[2, 3, 4, 5]` | 14 | 8 |
| 2 | `[3, 4, 5, 6]` | 18 | 4 |
| 3 | `[4, 5, 6, 1]` | 16 | 6 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxScore(vector<int>& cardPoints, int k) {
        int n = cardPoints.size(), keep = n - k;   // length of the block you leave
        int total = accumulate(cardPoints.begin(), cardPoints.end(), 0);   // at most 10^9
        int sum = 0;
        for (int i = 0; i < keep; i++) sum += cardPoints[i];
        int smallest = sum;                        // 0 when keep is 0
        for (int right = keep; right < n; right++) {
            sum += cardPoints[right] - cardPoints[right - keep];
            smallest = min(smallest, sum);
        }
        return total - smallest;
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 2, 3, 4, 5, 6, 1}, b = {9, 7, 7, 9, 7, 7, 9}, c = {1, 100, 2, 3};
    assert(solution.maxScore(a, 3) == 12);
    assert(solution.maxScore(b, 7) == 55);    // k = n: take everything
    assert(solution.maxScore(c, 2) == 101);   // greedy on the ends fails here
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time: one pass for the total and one for the blocks. O(1) space.

**Follow-up:** "Can you do it in O(k)?" Yes. Start with the first k cards. Then k times, drop the last taken left card and take one more card from the right. Keep the best sum.

### P10. Maximum Sum of Distinct Subarrays With Length K ([LeetCode 2461](https://leetcode.com/problems/maximum-sum-of-distinct-subarrays-with-length-k/), Medium)

**Problem:** Find the largest sum of a subarray of length k whose elements are all different. Return 0 if there is none. Here `1 <= k <= n`.

**Example:** `nums = [1, 5, 4, 2, 9, 9, 9]`, `k = 3` gives `15`, from `[4, 2, 9]`.

**Pattern:** Fixed sliding window, Frequency counting

**How to recognize it:** "Length k" fixes the window. "Distinct" is a test on its content. You need two states: a sum and a frequency table.

**Brute force:** For each window, put its items into a new set and add them. O((n - k + 1) * k) time on average.

**Key idea:** A window of k items is all distinct exactly when its table has k keys. With a repeat, there are fewer than k keys. Without one, there are exactly k.

**Dry run:**

| right | Window | Sum | Keys | Valid? | Best |
|---|---|---|---|---|---|
| 2 | `[1, 5, 4]` | 10 | 3 | yes | 10 |
| 3 | `[5, 4, 2]` | 11 | 3 | yes | 11 |
| 4 | `[4, 2, 9]` | 15 | 3 | yes | 15 |
| 5 | `[2, 9, 9]` | 20 | 2 | no | 15 |
| 6 | `[9, 9, 9]` | 27 | 1 | no | 15 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    long long maximumSubarraySum(vector<int>& nums, int k) {
        unordered_map<int, int> count;
        long long sum = 0, best = 0;
        for (int right = 0; right < (int)nums.size(); right++) {
            sum += nums[right];
            count[nums[right]]++;
            if (right >= k) {
                int old = nums[right - k];
                sum -= old;
                if (--count[old] == 0) count.erase(old);
            }
            // k keys can only come from k items, so the window is also full here.
            if ((int)count.size() == k) best = max(best, sum);
        }
        return best;
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 5, 4, 2, 9, 9, 9}, b = {4, 4, 4}, c = {3, 1, 3};
    assert(solution.maximumSubarraySum(a, 3) == 15);
    assert(solution.maximumSubarraySum(b, 3) == 0);   // no valid window
    assert(solution.maximumSubarraySum(c, 2) == 4);   // the two 3s are never together
    vector<int> big;                                  // 70001, 70002, ..., 100000
    for (int x = 70001; x <= 100000; x++) big.push_back(x);
    assert(solution.maximumSubarraySum(big, 30000) == 2550015000LL);   // past the int limit
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time on average, because each step does a fixed number of hash operations. O(k) space.

**Edge cases:** no valid window; `k = 1`; a sum larger than an int.

**Follow-up:** "What if at least m distinct values are enough?" Test `right >= k - 1 && count.size() >= m`. You now need the first part, because a part window can have m distinct values. This is [Maximum Sum of Almost Unique Subarray](https://leetcode.com/problems/maximum-sum-of-almost-unique-subarray/) (LeetCode 2841).

### P11. Permutation in String ([LeetCode 567](https://leetcode.com/problems/permutation-in-string/), Medium)

**Problem:** Return true if some substring of `s2` is a permutation (a reordering) of `s1`. Both have lowercase letters only.

**Example:** `s1 = "ab"`, `s2 = "eidbaooo"` gives `true`, because `"ba"` is inside `s2`.

**Pattern:** Fixed sliding window, Frequency counting

**How to recognize it:** A permutation of `s1` has exactly its length, and "substring" is contiguous. Order is free, so only letter counts matter.

**Brute force:** Sort `s1`. Sort each substring of the same length and compare. With `m = |s1|` and `n = |s2|`, this is O((n - m + 1) * m log m) time.

**Key idea:** Use the matches counter from [section 4](#4-anagram-windows-and-the-matches-counter). At the start the window is empty. So `diff[c]` is minus the count of c in `s1`, and the letters missing from `s1` already match.

**Dry run:** `diff['a'] = diff['b'] = -1`, so `matches` starts at 24.

| right | Enters | Leaves | Window | Changed diff values | matches |
|---|---|---|---|---|---|
| 0 | e | none | `e` | e: 1 | 23 |
| 1 | i | none | `ei` | i: 1 | 22 |
| 2 | d | e | `id` | d: 1, e: 0 | 22 |
| 3 | b | i | `db` | b: 0, i: 0 | 24 |
| 4 | a | d | `ba` | a: 0, d: 0 | 26, return true |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool checkInclusion(string s1, string s2) {
        int m = s1.size(), n = s2.size();
        array<int, 26> diff{};                 // window count minus s1 count
        for (char c : s1) diff[c - 'a']--;
        int matches = count(diff.begin(), diff.end(), 0);

        auto change = [&](char c, int delta) {
            int i = c - 'a';
            if (diff[i] == 0) matches--;
            diff[i] += delta;
            if (diff[i] == 0) matches++;
        };

        for (int right = 0; right < n; right++) {
            change(s2[right], 1);
            if (right >= m) change(s2[right - m], -1);
            if (matches == 26) return true;    // only a window of length m can reach 26
        }
        return false;                          // this also covers m > n
    }
};

int main() {
    Solution solution;
    assert(solution.checkInclusion("ab", "eidbaooo"));
    assert(!solution.checkInclusion("ab", "eidboaoo"));   // a and b are never neighbors
    assert(!solution.checkInclusion("abc", "ab"));        // s1 is longer than s2
    assert(!solution.checkInclusion("aab", "abbab"));     // right letters, wrong counts
    assert(solution.checkInclusion("a", "a"));
    cout << "All tests passed\n";
}
```

**Complexity:** O(m + n) time: O(m) to count `s1`, then O(1) for each step. O(1) space, because the array has 26 entries.

**Edge cases:** `s1` longer than `s2`; repeated letters; equal strings.

### P12. Find All Anagrams in a String ([LeetCode 438](https://leetcode.com/problems/find-all-anagrams-in-a-string/), Medium)

**Problem:** Return every start index in `s` where a substring is an anagram of `p`. Both have lowercase letters only.

**Example:** `s = "cbaebac"`, `p = "abc"` gives `[0, 4]`, for `"cba"` and `"bac"`.

**Pattern:** Fixed sliding window, Frequency counting

**How to recognize it:** "All anagrams" in a string means every window of length `|p|` with the same letter counts.

**Brute force:** Sort and compare every window. O((n - m + 1) * m log m) time, where `m = |p|` and `n = |s|`.

**Key idea:** Count what is still **missing**. `owed[c]` is the count of c in `p` minus its count in the window. `missing` is the sum of the positive `owed` values.

- A letter enters: if `owed[c] > 0`, it was needed, so `missing` goes down. Then lower `owed[c]`.
- A letter leaves: raise `owed[c]`. If it is now above 0, you need that letter again, so `missing` goes up.

For a window of length m, `missing == 0` means that it holds at least as many of each letter as `p`. Both have m letters in total, so no letter can have extra copies. The window is an anagram. An anagram, in turn, misses nothing.

**Dry run:** `missing` starts at 3.

| right | Enters | Leaves | Window | missing | Start found |
|---|---|---|---|---|---|
| 0 | c | none | `c` | 2 | |
| 1 | b | none | `cb` | 1 | |
| 2 | a | none | `cba` | 0 | 0 |
| 3 | e | c | `bae` | 1 | |
| 4 | b (not needed) | b | `aeb` | 1 | |
| 5 | a (not needed) | a | `eba` | 1 | |
| 6 | c | e | `bac` | 0 | 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> findAnagrams(string s, string p) {
        int n = s.size(), m = p.size();
        array<int, 26> owed{};
        for (char c : p) owed[c - 'a']++;
        int missing = m;
        vector<int> result;
        for (int right = 0; right < n; right++) {
            if (owed[s[right] - 'a']-- > 0) missing--;               // test, then lower
            if (right >= m && ++owed[s[right - m] - 'a'] > 0) missing++;  // raise, then test
            if (missing == 0) result.push_back(right - m + 1);
        }
        return result;
    }
};

int main() {
    Solution solution;
    assert(solution.findAnagrams("cbaebac", "abc") == vector<int>({0, 4}));
    assert(solution.findAnagrams("abab", "ab") == vector<int>({0, 1, 2}));   // overlapping
    assert(solution.findAnagrams("a", "ab").empty());                        // p is longer
    assert(solution.findAnagrams("aaab", "aab") == vector<int>({1}));        // counts matter
    cout << "All tests passed\n";
}
```

**Complexity:** O(m + n) time. O(1) extra space for 26 counts, not counting the result.

**Follow-up:** "Which counter is better, matches or missing?" Both are O(1) for each step. `missing` starts at m and does not depend on the alphabet size. So it also works well with a hash map for any kind of item.

### P13. Substring with Concatenation of All Words ([LeetCode 30](https://leetcode.com/problems/substring-with-concatenation-of-all-words/), Hard)

**Problem:** All words have the same length. Find every start index in `s` of a substring made of all the words joined in any order. Each copy of a word in the list is used exactly once.

**Example:** `s = "barfoothefoobarman"`, `words = ["foo", "bar"]` gives `[0, 9]`, for `"barfoo"` and `"foobar"`.

**Pattern:** Fixed sliding window, Hash map lookup

**How to recognize it:** This is "find all anagrams" where each **letter is a word**. With w words of length L, the window always has length `w * L`.

**Brute force:** At each start, cut w pieces of length L and count them against a copy of the word counts. O((n - w * L + 1) * w * L) time on average, where n is the length of `s`.

**Key idea:** Pieces that start at 0, L, 2L and so on form one line of tokens. (A **token** here is one piece of length L.) A second line starts at 1, and so on up to `L - 1`. Every possible match lies fully on one of these L lines. On each line, slide a window of w tokens and keep `owed` and `missing`, as in P12.

```text
s = b a r f o o t h e f o o ...      L = 3
offset 0:  [bar][foo][the][foo]...
offset 1:     [arf][oot][hef]...
offset 2:        [rfo][oth][efo]...
```

**Dry run:** offset 0, with w = 2. `missing` starts at 2.

| Token start | Enters | Leaves | missing | Start found |
|---|---|---|---|---|
| 0 | bar | none | 1 | |
| 3 | foo | none | 0 | 0 |
| 6 | the | bar | 1 | |
| 9 | foo (not needed) | foo | 1 | |
| 12 | bar | the | 0 | 9 |
| 15 | man | foo | 1 | |

Offsets 1 and 2 never meet a listed word.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> findSubstring(string s, vector<string>& words) {
        int n = s.size(), w = words.size(), len = words[0].size();
        vector<int> result;
        if ((long long)w * len > n) return result;
        unordered_map<string, int> need;
        for (const string& word : words) need[word]++;

        for (int offset = 0; offset < len; offset++) {
            unordered_map<string, int> owed = need;
            int missing = w;
            for (int pos = offset; pos + len <= n; pos += len) {
                auto in = owed.find(s.substr(pos, len));   // find() never adds a key
                if (in != owed.end() && in->second-- > 0) missing--;
                int old = pos - w * len;                   // start of the leaving token
                if (old >= offset) {
                    auto out = owed.find(s.substr(old, len));
                    if (out != owed.end() && ++out->second > 0) missing++;
                }
                if (missing == 0) result.push_back(pos - (w - 1) * len);
            }
        }
        return result;   // grouped by offset, and any order is accepted
    }
};

vector<int> solve(string s, vector<string> words) {
    vector<int> result = Solution().findSubstring(s, words);
    sort(result.begin(), result.end());
    return result;
}

int main() {
    assert(solve("barfoothefoobarman", {"foo", "bar"}) == vector<int>({0, 9}));
    assert(solve("wordgoodgoodgoodbestword", {"word", "good", "best", "word"}).empty());
    assert(solve("barfoofoobarthefoobarman", {"bar", "foo", "the"}) == vector<int>({6, 9, 12}));
    assert(solve("xfoobar", {"bar", "foo"}) == vector<int>({1}));   // found on offset 1
    assert(solve("aaaa", {"aa", "aa"}) == vector<int>({0}));        // repeated word
    assert(solve("ab", {"abc"}).empty());                           // words do not fit
    cout << "All tests passed\n";
}
```

A token that is not in the list never lowers `missing`. It fills one of the w places, so no window that holds it can reach 0.

**Complexity:** After the early return, `w * L <= n`. The L offsets handle about n tokens in total, and each token costs O(L) to cut and hash. Copying `need` costs O(w * L) per offset. The total is O(n * L) time on average. Extra space is O(w * L) for the two maps, not counting the result.

**Edge cases:** repeated words; a match that starts at an offset other than 0; a total length larger than `s`.

**Follow-up:** "Can you avoid cutting new strings?" Give each distinct word a number, and compare pieces by a [rolling hash](../10-string-algorithms/04-rabin-karp-and-rolling-hash.md) or a [trie](../07-trees/13-trie.md). With hashes you must think about collisions.

### P14. Count Complete Substrings ([LeetCode 2953](https://leetcode.com/problems/count-complete-substrings/), Hard)

**Problem:** A substring is **complete** if each letter in it occurs exactly k times, and every two neighbor letters in it are at most 2 apart in the alphabet. Count the complete substrings of `word`. It has 1 to 100,000 lowercase letters, and `1 <= k <= word.length()`.

**Example:** `word = "aabbzz"`, `k = 2` gives `4`: `"aa"`, `"bb"`, `"zz"` and `"aabb"`. The substrings `"bbzz"` and `"aabbzz"` do not count, because `b` and `z` are neighbors there and are 24 apart.

**Pattern:** Fixed sliding window, Frequency counting

**How to recognize it:**
- "Each letter occurs exactly k times" ties the length to the number of different letters. With m different letters, the length is `m * k`.
- "Lowercase letters" means m is from 1 to 26. You can try every m, and each one is a fixed window with letter counts, as in [section 4](#4-anagram-windows-and-the-matches-counter).
- "Neighbors at most 2 apart" is a rule about adjacent pairs. No answer can cross a pair that breaks it, so you can cut the string there.
- One variable window does not fit. With k = 2, `"aa"` is complete, `"aab"` is not, and `"aabb"` is again.

**Brute force:** From each start, extend to the right until a neighbor pair breaks the rule. Keep 26 counts, and check all of them after each step. This is O(26 * n^2) time. With n = 100,000 there can be about 5 billion substrings, so it is too slow.

**Key idea:**
1. Cut `word` between every two neighbors that are more than 2 apart. Inside one **block** (a piece between two cuts), only the rule about counts is left.
2. In each block, run one fixed window of length `m * k` for each m. Keep `exact`, the number of letters that occur exactly k times in the window.

A window of length at most `m * k` is complete with m different letters exactly when `exact == m`. If `exact == m`, those m letters fill `m * k` places. So the window is full and holds no other letter. In the other direction, a complete window with m letters has all m of them counted in `exact`. Each complete substring has only one such m, so it is counted once.

**Dry run:** `word = "aabbzz"`, `k = 2`. The blocks are `"aabb"` and `"zz"`. The table shows the full windows only.

| Block | m | Window | Counts | exact | Complete? | Total |
|---|---|---|---|---|---|---|
| `aabb` | 1 | `aa` | a:2 | 1 | yes | 1 |
| `aabb` | 1 | `ab` | a:1, b:1 | 0 | no | 1 |
| `aabb` | 1 | `bb` | b:2 | 1 | yes | 2 |
| `aabb` | 2 | `aabb` | a:2, b:2 | 2 | yes | 3 |
| `zz` | 1 | `zz` | z:2 | 1 | yes | 4 |

A window with m = 3 needs 6 letters, and one with m = 2 does not fit in `"zz"`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int countCompleteSubstrings(string word, int k) {
        int n = word.size(), begin = 0, total = 0;
        for (int end = 1; end <= n; end++) {
            if (end < n && abs(word[end] - word[end - 1]) <= 2) continue;   // same block
            total += countBlock(word, begin, end, k);   // the block is [begin, end)
            begin = end;
        }
        return total;
    }

private:
    int countBlock(const string& word, int begin, int end, int k) {
        int found = 0;
        // A window longer than the block cannot exist, so short blocks try few values of m.
        for (int m = 1; m <= 26 && m <= (end - begin) / k; m++) {
            array<int, 26> count{};
            int exact = 0;                   // letters that occur exactly k times
            auto change = [&](char c, int delta) {
                int i = c - 'a';
                if (count[i] == k) exact--;
                count[i] += delta;
                if (count[i] == k) exact++;
            };
            for (int right = begin; right < end; right++) {
                change(word[right], 1);
                if (right - begin >= m * k) change(word[right - m * k], -1);
                if (exact == m) found++;     // true only for a full, complete window
            }
        }
        return found;
    }
};

int main() {
    Solution solution;
    assert(solution.countCompleteSubstrings("aabbzz", 2) == 4);
    assert(solution.countCompleteSubstrings("igigee", 2) == 3);      // "igig", "ee", all of it
    assert(solution.countCompleteSubstrings("aaabbbccc", 3) == 6);   // 3 runs, 2 pairs of runs, all of it
    assert(solution.countCompleteSubstrings("a", 1) == 1);
    assert(solution.countCompleteSubstrings("ab", 2) == 0);          // no letter occurs twice
    assert(solution.countCompleteSubstrings("abab", 1) == 7);        // 4 single letters, 3 pairs
    assert(solution.countCompleteSubstrings("ad", 1) == 2);          // "ad" is cut: 3 apart
    assert(solution.countCompleteSubstrings(string(100000, 'a'), 1) == 100000);
    cout << "All tests passed\n";
}
```

**Complexity:** O(26 * n) time. Cutting is O(n). A block of length L gets at most 26 passes, and never more than L, because a pass needs `m * k <= L`. Each pass takes L window steps and 26 steps to clear the counts. So one block costs O(26 * L), and the block lengths add up to n. O(1) extra space for 26 counts. The answer fits in an `int`: for each end index there is at most one complete substring for each m, so there are at most `26 * n`.

**Edge cases:** k larger than every block; cuts after every letter; k = 1, where all letters of a substring must be different.

**Follow-up:** "What if each letter may occur **at most** k times?" Then every part of a valid substring is also valid. So use a [variable window](05-sliding-window-variable.md) in each block, and add its length at each right end.

## Common pitfalls

1. **Removing the wrong item.** When `nums[right]` has just entered, the item to remove is `nums[right - k]`. If you remove `nums[right - k + 1]` before using the window, you drop an item that still belongs to it.

2. **Using a window that is not full.** A part window can have a larger sum than every full one, for example when all later values are negative. Check `right >= k - 1` first.

3. **Starting the best sum at 0.** If every window sum is negative, the answer stays 0, which no window has. Start from `LLONG_MIN` or from the first full window.

4. **`int` sums and integer division.** A sum of many values can pass the int limit, so use `long long`. In `sum / k` with two integers, the fraction is lost. Convert to `double` first when you need it.

5. **Keeping zero counts in the map.** `count[old]--` leaves a key with count 0, so `count.size()` is too large. Erase the key when it reaches 0.

6. **Building the first window without a size check.** `for (i = 0; i < k; i++)` reads past the end when k is larger than the array. This happens when `p` is longer than `s`. The single loop avoids it.

7. **A negative index in a circle.** `(i - 1) % n` is -1 when `i = 0` and n is larger than 1. Write `(i - 1 + n) % n`.

8. **Keeping the maximum in one variable.** `best = max(best, nums[right])` cannot forget a value that left. Use a [monotonic queue](13-monotonic-queue.md).

## Practice list

- [ ] [Substrings of Size Three with Distinct Characters](https://leetcode.com/problems/substrings-of-size-three-with-distinct-characters/) (LeetCode 1876, Easy): a window of three letters.
- [ ] [Contains Duplicate II](https://leetcode.com/problems/contains-duplicate-ii/) (LeetCode 219, Easy): keep a set of the last k values, and test each new one.
- [ ] [Minimum Difference Between Highest and Lowest of K Scores](https://leetcode.com/problems/minimum-difference-between-highest-and-lowest-of-k-scores/) (LeetCode 1984, Easy): sort first, then the chosen group is a window.
- [ ] [Repeated DNA Sequences](https://leetcode.com/problems/repeated-dna-sequences/) (LeetCode 187, Medium): every window of length 10, counted in a hash map.
- [ ] [Minimum Swaps to Group All 1's Together II](https://leetcode.com/problems/minimum-swaps-to-group-all-1s-together-ii/) (LeetCode 2134, Medium): the window length is the number of ones, and the array is circular.
- [ ] [Sliding Subarray Beauty](https://leetcode.com/problems/sliding-subarray-beauty/) (LeetCode 2653, Medium): the values are small, so walk a count array to find the x-th smallest.
- [ ] [Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/) (LeetCode 239, Hard): a monotonic queue, because a maximum cannot be undone.
- [ ] [Sliding Window Median](https://leetcode.com/problems/sliding-window-median/) (LeetCode 480, Hard): two heaps with delayed removal, or two multisets.
- [ ] [Minimum Number of K Consecutive Bit Flips](https://leetcode.com/problems/minimum-number-of-k-consecutive-bit-flips/) (LeetCode 995, Hard): flip greedily from the left, and count the flips that still cover the current index.
- [ ] [Maximum Sum of 3 Non-Overlapping Subarrays](https://leetcode.com/problems/maximum-sum-of-3-non-overlapping-subarrays/) (LeetCode 689, Hard): compute all window sums, then keep the best choice for one and two windows.

## Interview questions

<details>
<summary><strong>Q1. Why is a sliding window O(n) for any k?</strong></summary>

Each item enters the window once and leaves at most once. With a state such as a sum, both steps cost O(1). So the total does not depend on k. Recomputing costs O((n - k + 1) * k).

</details>

<details>
<summary><strong>Q2. How do you know whether the window should be fixed or variable?</strong></summary>

I ask whether the length is known before the scan. It may be given as k, or follow from the input, such as the length of a pattern. If the length is what I am searching for, as in "longest" or "shortest", the window is variable.

</details>

<details>
<summary><strong>Q3. Which window states are easy to slide, and which are not?</strong></summary>

Sums, counts, frequency tables and XOR are easy, because removal reverses addition. A maximum or minimum is not, because after it leaves I do not know the next one. For that I keep candidates in a monotonic queue, which is still O(n) in total.

</details>

<details>
<summary><strong>Q4. What does the matches counter buy you in anagram search?</strong></summary>

Without it I compare all letter counts at every step, which is O(26) for lowercase letters. With it I update only the two letters that changed, so each step is O(1). For a small alphabet the simple comparison is also acceptable, and it is easier to write.

</details>

<details>
<summary><strong>Q5. The values arrive one by one as a stream. How do you report the sum of the last k?</strong></summary>

I keep the last k values in a queue or a ring buffer, plus their sum. For a new value I add it, and if I now hold more than k values I remove the oldest. Each update is O(1) and the memory is O(k). The queue is needed because I cannot read old items from the stream again.

</details>
