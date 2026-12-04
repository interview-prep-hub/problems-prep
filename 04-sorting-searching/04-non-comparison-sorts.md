# Counting, Radix and Bucket Sort

> **Level:** Intermediate · **Priority:** T2 · **Time:** 150 min · **Read first:** [Elementary sorts](01-elementary-sorts.md), [Merge sort](02-merge-sort.md) · **Next:** [Sorting with a custom order](05-custom-sorting.md)

Some data can be sorted faster than O(n log n), because a value itself can say where it goes. This chapter shows why comparing has a speed limit, three sorts that avoid it, and when they apply.

## Quick revision

- A **comparison sort** learns about the data only by asking "is a smaller than b?". It needs at least about n log n comparisons in the worst case.
- Why: n distinct items have n! possible orders, and h yes or no questions can separate at most 2^h of them.
- **Counting sort:** count each value, then write the values out in order. O(n + k) time, where k is the size of the value range.
- **Stable** means that items with equal keys keep their original order. A **key** is the part of an item that you sort by.
- **Stable counting sort:** turn the counts into start positions (prefix sums), then place the items from left to right.
- **LSD radix sort** (least significant digit first): one stable counting sort per digit, from the last digit to the first. O(d(n + b)) for d digits in base b.
- **MSD radix sort** (most significant digit first): group by the first digit, then sort each group by the next digit. It suits strings of different lengths.
- **Bucket sort:** cut the value range into buckets, sort each bucket, join them. O(n) on average only if the input is spread evenly.
- **Frequency as an index:** a count is between 1 and n, so n + 1 buckets sort items by frequency in O(n).
- **Cap the value:** if every value above n means the same thing, store it as n.
- **Pigeonhole trick (Maximum Gap):** with a suitable bucket width, the largest gap is never inside one bucket. Keep only each bucket's minimum and maximum.
- If the range is huge and the items are few, use `std::sort`.

## How to recognize it

Ask these four questions. If all four answers are yes, think of a non-comparison sort.

1. Do you need items **sorted, grouped or ranked** by some key?
2. Is the key a **number**, or something built from a few integers or characters?
3. Is the key **limited** in one of these ways: a small range, a fixed number of digits, or a spread that fills buckets evenly?
4. Does the limit **help you**? Either the problem demands linear time, or counting makes the code simpler than sorting.

Then look at the constraints. The signal is usually there and not in the story. `0 <= nums[i] <= 1000` is an invitation to count.

| Words or limits in the problem | What they tell you |
|---|---|
| `0 <= nums[i] <= 100` or `1000`, such as ages or scores | The value range is tiny: counting sort |
| "lowercase English letters", "digits" | At most 26 or 10 keys: one counter for each |
| "each value is 0, 1 or 2" | Count the three values |
| "sort by frequency", "most frequent" | A count is between 1 and n: bucket by frequency |
| "in the order given by another array", small values | Count, then write the values in that order |
| "h items with at least h ...", answer between 0 and n | Cap the values at n, count, then walk from the top |
| "linear time and linear extra space", values up to 10^9 | Radix sort or bucket sort |
| "maximum difference between successive elements in sorted form" | Pigeonhole buckets |
| "strings of equal length", "numbers with d digits" | LSD radix sort |
| "n integers in the range 0 to n^2 - 1" | Radix sort in base n, two passes |
| "values spread uniformly over [0, 1)" | Bucket sort |
| "two values that differ by at most t" | Buckets of width t + 1: close values share a bucket or sit in neighbouring ones |

Which of the three sorts?

```mermaid
flowchart TD
    A{"Is the key an integer with a small range k?"} -->|yes| B["Counting sort"]
    A -->|no| C{"Is the key a few digits or characters?"}
    C -->|"yes, all the same length"| D["LSD radix sort"]
    C -->|"yes, different lengths"| E["MSD radix sort"]
    C -->|no| F{"Are values spread evenly, or do you only need close pairs or gaps?"}
    F -->|yes| G["Bucket sort"]
    F -->|no| H["Comparison sort: std::sort"]
```

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Values up to 10^9, and O(n log n) is fast enough | `std::sort` | Counting needs one counter for each possible value. Sorting is shorter and safer. |
| The order comes from a rule between two items, such as "which joined string is larger" | [Sorting with a custom order](05-custom-sorting.md) | There is no number to use as an index. You only have a comparison. |
| You need only the k-th smallest value, and the range is large | [Quickselect](03-quick-sort-and-quickselect.md) | A full sort does more work than you need. |
| You need the top k while new items keep arriving | [Top K with heaps](../05-core-patterns/14-top-k-and-heaps.md) | A heap updates after each item. Buckets must be walked again for each question. |
| Values 1 to n, find the missing or repeated one with O(1) extra space | [Cyclic sort](../05-core-patterns/10-cyclic-sort.md) | It uses the input array itself as the table, so it needs no count array. |
| Count the pairs that are out of order | [Merge sort](02-merge-sort.md) | The merge step sees those pairs. Value counts alone forget the positions. |
| The data is already sorted and you search for a boundary | [Binary search](06-binary-search-basics.md) | There is nothing to sort, and O(log n) is possible. |
| "How many values are in [a, b]", small values, no updates | [Prefix sums](../05-core-patterns/06-prefix-sums.md) over a count array | You still count, but you answer from running totals. You never build a sorted list. |

## 1. The idea in plain English

A teacher has a pile of tests, each with a score from 0 to 5. She does not compare one test with another. She puts six trays on the desk, one for each score. Each test goes straight into its tray. Then she picks up the trays from 0 to 5. The pile is now sorted.

```text
scores = [3, 1, 5, 1, 0, 3, 1]

value:   0  1  2  3  4  5
count:   1  3  0  2  0  1

read the counts in order:  0  1 1 1  3 3  5
```

She handled each test once and each tray once. For n tests and k trays that is O(n + k).

The catch is the number of trays. If scores could be any number up to 1,000,000,000, she would need a billion trays. Every sort in this chapter is a way to keep the number of trays small.

## 2. Why comparison sorts need n log n

### The decision tree

Take three distinct values `a`, `b` and `c`. A comparison sort can only ask questions such as "is a < b?". Draw every question it may ask as a tree. This is called a **decision tree**. Each leaf (an end of the tree) is a final sorted order.

```mermaid
flowchart TD
    A["a < b ?"] -->|yes| B["b < c ?"]
    A -->|no| C["a < c ?"]
    B -->|yes| D["order: a b c"]
    B -->|no| E["a < c ?"]
    E -->|yes| F["order: a c b"]
    E -->|no| G["order: c a b"]
    C -->|yes| H["order: b a c"]
    C -->|no| I["b < c ?"]
    I -->|yes| J["order: b c a"]
    I -->|no| K["order: c b a"]
```

One run of the sort is one walk from the top to a leaf. The number of comparisons is the length of that walk.

### The argument

1. n distinct items can arrive in n! different orders. (`n!` means 1 * 2 * ... * n. For three items it is 6.)
2. Two different arrival orders need different rearrangements. So they cannot end at the same leaf, and the tree needs at least n! leaves.
3. Each question has only two answers. A tree where the longest walk has h questions has at most 2^h leaves.
4. So 2^h >= n!, which means h >= log2(n!). (`log2(x)` is the power of 2 that gives x: log2(8) = 3.)

For three items, h is at least 3, because 2^2 = 4 is less than 6. For eight items, 8! = 40,320 and 2^15 = 32,768, so some input needs at least 16 comparisons.

How big is log2(n!)? Look only at the larger half of the factors of n!. There are at least n/2 of them, and each is at least n/2. So n! >= (n/2)^(n/2), and log2(n!) >= (n/2) * log2(n/2). That grows like n log n.

So **every comparison sort needs on the order of n log n comparisons in the worst case**. Merge sort and heap sort reach this limit, so no comparison sort can beat them by more than a constant factor.

### How counting escapes

The limit comes from step 3: one question has two possible answers. Counting sort does something else. It runs `count[value]++`. That one step chooses among k trays at once. It is not a comparison, so the argument does not apply.

The price is that you must know something about the values.

## 3. Counting sort

### The simple version

If each item is only a number, counting is enough. Count every value, then write each value as many times as you saw it. That is the teacher's method.

### The stable version with prefix sums

Often each item carries more than its key, such as a score and a name. A count cannot rebuild the names. You must **move the items themselves**.

The idea is to work out, for each key, the position where its group starts in the output. That position equals the number of items with a smaller key. A running total of the counts gives it. (A running total like this is called a [prefix sum](../05-core-patterns/06-prefix-sums.md).)

```text
items (score, name):  (2,A)  (0,B)  (2,C)  (1,D)  (0,E)

score:              0  1  2
count:              2  1  2
start position:     0  2  3      score 1 starts after the two 0s
```

Now read the items **from left to right**. Put each one at the start position of its score, then add 1 to that position.

| Item read | start before [0, 1, 2] | Written to | start after | Output |
|---|---|---|---|---|
| (2,A) | [0, 2, 3] | 3 | [0, 2, 4] | `_ _ _ A _` |
| (0,B) | [0, 2, 4] | 0 | [1, 2, 4] | `B _ _ A _` |
| (2,C) | [1, 2, 4] | 4 | [1, 2, 5] | `B _ _ A C` |
| (1,D) | [1, 2, 5] | 2 | [1, 3, 5] | `B _ D A C` |
| (0,E) | [1, 3, 5] | 1 | [2, 3, 5] | `B E D A C` |

`B` is still before `E`, and `A` is still before `C`. The sort is **stable**: you read in the original order, and each group fills from its start.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Simple version: plain numbers. The range (largest - smallest) must be small.
void countingSort(vector<int>& nums) {
    if (nums.empty()) return;
    auto [minIt, maxIt] = minmax_element(nums.begin(), nums.end());
    int lo = *minIt, hi = *maxIt;
    vector<int> count(hi - lo + 1, 0);
    for (int x : nums) count[x - lo]++;  // subtract lo, so negative values work too
    int write = 0;
    for (int offset = 0; offset < (int)count.size(); offset++)  // v <= hi would overflow at INT_MAX
        for (int c = 0; c < count[offset]; c++) nums[write++] = lo + offset;
}

// Stable version: items carry data. Every key must be in [0, keyCount).
vector<pair<int, string>> stableCountingSort(const vector<pair<int, string>>& items, int keyCount) {
    vector<int> start(keyCount, 0);
    for (const auto& item : items) start[item.first]++;
    int total = 0;
    for (int key = 0; key < keyCount; key++) {  // turn counts into start positions
        int amount = start[key];
        start[key] = total;
        total += amount;
    }
    vector<pair<int, string>> output(items.size());
    for (const auto& item : items) output[start[item.first]++] = item;  // left to right keeps ties in order
    return output;
}

int main() {
    vector<int> scores = {3, 1, 5, 1, 0, 3, 1};
    countingSort(scores);
    assert((scores == vector<int>{0, 1, 1, 1, 3, 3, 5}));

    vector<int> negative = {2, -3, 0, -3};
    countingSort(negative);
    assert((negative == vector<int>{-3, -3, 0, 2}));

    vector<int> empty;
    countingSort(empty);
    assert(empty.empty());

    vector<int> top = {INT_MAX, INT_MAX - 2, INT_MAX};  // large values, small range
    countingSort(top);
    assert((top == vector<int>{INT_MAX - 2, INT_MAX, INT_MAX}));

    vector<pair<int, string>> items = {{2, "A"}, {0, "B"}, {2, "C"}, {1, "D"}, {0, "E"}};
    vector<pair<int, string>> expected = {{0, "B"}, {0, "E"}, {1, "D"}, {2, "A"}, {2, "C"}};
    assert(stableCountingSort(items, 3) == expected);
    assert(stableCountingSort({}, 3).empty());
    cout << "All tests passed\n";
}
```

**Cost.** O(n + k) time and O(k) space for the counts, with n items and k possible keys. The stable version adds O(n) for the output.

**When it applies.** The keys are integers, or map to integers, and k is not much larger than n. If k is 10^9 and n is 1,000, you would spend almost all the time on empty counters.

## 4. Radix sort

Counting sort fails when values are large, such as up to 10^9. **Radix sort** cuts each key into small digits and uses counting on one digit at a time. The **base** (or radix) is the number of different digits: 10 for decimal, 256 for bytes.

### LSD: last digit first

Sort by the ones digit, then by the tens digit, then by the hundreds digit. Each pass must be a **stable** sort.

```text
start            53   89  150   36  633  233
by ones         150   53  633  233   36   89      digits 0 3 3 3 6 9
by tens         633  233   36  150   53   89      digits 3 3 3 5 5 8
by hundreds      36   53   89  150  233  633      digits 0 0 0 1 2 6
```

In the last pass, 36, 53 and 89 all have hundreds digit 0. Stability keeps them in the order of the tens pass, which is correct.

**Why it works.** After pass t, the numbers are in order by their last t digits. Take two numbers. If their digit number t (counted from the right) differs, pass t puts them in the right order. If it is the same, stability keeps the order from the earlier passes, which was already right for the last t - 1 digits. After the last pass, t covers every digit.

This program prints the three passes above.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Teaching version in base 10, for values that are 0 or more.
void radixSortBase10(vector<int>& nums) {
    if (nums.empty()) return;
    int largest = *max_element(nums.begin(), nums.end());
    vector<int> output(nums.size());
    // place is long long: after 1000000000, the next place does not fit in int.
    for (long long place = 1; largest / place > 0; place *= 10) {
        int start[10] = {};
        for (int x : nums) start[x / place % 10]++;
        int total = 0;
        for (int d = 0; d < 10; d++) {
            int amount = start[d];
            start[d] = total;
            total += amount;
        }
        for (int x : nums) output[start[x / place % 10]++] = x;
        nums = output;
        cout << "after place " << place << ":";
        for (int x : nums) cout << ' ' << x;
        cout << '\n';
    }
}

int main() {
    vector<int> nums = {53, 89, 150, 36, 633, 233};
    radixSortBase10(nums);
    assert((nums == vector<int>{36, 53, 89, 150, 233, 633}));
    cout << "All tests passed\n";
}
```

```text output
after place 1: 150 53 633 233 36 89
after place 10: 633 233 36 150 53 89
after place 100: 36 53 89 150 233 633
All tests passed
```

### The version to remember: base 256, negative values allowed

A 32-bit `int` has 4 bytes, so base 256 needs 4 passes.

Negative numbers need one more step. In the usual 32-bit form, the top bit of a negative number is 1. Read as unsigned (all 32 bits count as a value of 0 or more), negative numbers would look larger than positive ones. **Flip the top bit** and the unsigned order matches the signed order: the smallest `int` becomes 0, and the largest becomes the largest unsigned value.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

void radixSort(vector<int>& nums) {
    vector<int> output(nums.size());
    for (int shift = 0; shift < 32; shift += 8) {
        auto digit = [shift](int x) {
            uint32_t key = static_cast<uint32_t>(x) ^ 0x80000000u;  // flip the top bit
            return (key >> shift) & 255u;  // move the wanted byte to the bottom, keep 8 bits
        };
        array<int, 256> start{};
        for (int x : nums) start[digit(x)]++;
        int total = 0;
        for (int& slot : start) {
            int amount = slot;
            slot = total;
            total += amount;
        }
        for (int x : nums) output[start[digit(x)]++] = x;  // stable
        nums.swap(output);
    }
}

int main() {
    vector<int> nums = {170, -45, 75, -90, 0, 2};
    radixSort(nums);
    assert((nums == vector<int>{-90, -45, 0, 2, 75, 170}));

    vector<int> extremes = {INT_MAX, -1, INT_MIN, 1};
    radixSort(extremes);
    assert((extremes == vector<int>{INT_MIN, -1, 1, INT_MAX}));

    vector<int> empty;
    radixSort(empty);
    assert(empty.empty());

    vector<int> repeated = {256, -256, 256, -1, -257};  // ties, two bytes
    radixSort(repeated);
    assert((repeated == vector<int>{-257, -256, -1, 256, 256}));
    cout << "All tests passed\n";
}
```

**Cost.** O(d(n + b)) time and O(n + b) space, for d digits in base b. Here d = 4 and b = 256 are fixed, so this is O(n).

**Choosing the base.** A larger base means fewer passes but a larger count array. If the largest value is U, then d is about log_b(U). Radix sort is linear when d stays a small constant. For values up to n^c, use base n: that takes about c passes.

### MSD: first digit first

MSD radix sort groups the items by their **first** digit. Then it sorts each group by the second digit, and so on. Groups never mix again. This is how you sort words in a dictionary.

```text
words = ["bat", "ant", "ba", "cab", "an"]
```

| Group | Position looked at | Sub-groups | Whole array after |
|---|---|---|---|
| all words | 0 | a: ant, an. b: bat, ba. c: cab | ant, an, bat, ba, cab |
| the "a" group | 1 | n: ant, an | no change |
| the "an" group | 2 | ended: an. t: ant | an, ant, bat, ba, cab |
| the "b" group | 1 | a: bat, ba | no change |
| the "ba" group | 2 | ended: ba. t: bat | an, ant, ba, bat, cab |

A group with one word, such as "cab", needs no more work. The "ended" bucket comes **first**, because a shorter word comes before a longer word that starts with it.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Sorts words[lo, hi). All of them share their first `pos` characters.
void msdSort(vector<string>& words, vector<string>& temp, int lo, int hi, int pos) {
    if (hi - lo <= 1) return;
    // Bucket 0 means "the word has ended". Byte value c goes to bucket c + 1.
    auto bucketOf = [pos](const string& word) {
        return pos < (int)word.size() ? static_cast<unsigned char>(word[pos]) + 1 : 0;
    };
    array<int, 258> start{};  // start[b] becomes the number of words in buckets below b
    for (int i = lo; i < hi; i++) start[bucketOf(words[i]) + 1]++;
    for (int b = 1; b < 258; b++) start[b] += start[b - 1];
    array<int, 258> next = start;
    for (int i = lo; i < hi; i++) {
        int b = bucketOf(words[i]);  // read the bucket before the word is moved away
        temp[lo + next[b]++] = move(words[i]);
    }
    for (int i = lo; i < hi; i++) words[i] = move(temp[i]);
    // Skip bucket 0: its words are all equal.
    for (int b = 1; b <= 256; b++) msdSort(words, temp, lo + start[b], lo + start[b + 1], pos + 1);
}

void msdRadixSort(vector<string>& words) {
    vector<string> temp(words.size());
    msdSort(words, temp, 0, (int)words.size(), 0);
}

int main() {
    vector<string> words = {"bat", "ant", "ba", "cab", "an"};
    msdRadixSort(words);
    assert((words == vector<string>{"an", "ant", "ba", "bat", "cab"}));

    vector<string> small = {"", "b", "", "ab", "ab"};  // empty and repeated words
    msdRadixSort(small);
    assert((small == vector<string>{"", "", "ab", "ab", "b"}));

    mt19937 random(11);  // many short words over "abc", with a fixed seed
    vector<string> values(500);
    for (string& word : values)
        for (int left = random() % 5; left > 0; left--) word += static_cast<char>('a' + random() % 3);
    vector<string> expected = values;
    sort(expected.begin(), expected.end());
    msdRadixSort(values);
    assert(values == expected);
    cout << "All tests passed\n";
}
```

**Cost.** Let C be the total number of characters and b = 256. A call with at least two words costs O(group size + b). The total is O(C + n + b * s), where s, the number of such calls, is at most C + 1. Real versions use insertion sort for small groups, to avoid paying b for two words. Space is O(n) for `temp`, plus O(b) in each recursion frame. The depth grows with the longest word, so very long words can overflow the stack.

| | LSD | MSD |
|---|---|---|
| Direction | last digit to first | first digit to last |
| Structure | a loop of d passes | recursion, one call per group |
| Best for | integers, equal-length strings | strings of different lengths |
| Can stop early | no, it reads every digit | yes, a group of one is finished |

## 5. Bucket sort

**Bucket sort** cuts the range of values into buckets of equal width. Each item goes into its bucket. You sort each bucket on its own, then join the buckets in order. Unlike counting sort, one bucket covers many values, so it works for real numbers too.

Take values in [0, 1), which means from 0 up to but not including 1. With 5 buckets, the value x goes to bucket `floor(5 * x)`. (`floor` rounds down.)

```text
values:   0.45  0.32  0.77  0.12  0.42  0.81

bucket 0  [0.0, 0.2):  0.12
bucket 1  [0.2, 0.4):  0.32
bucket 2  [0.4, 0.6):  0.45 0.42   ->  sorted: 0.42 0.45
bucket 3  [0.6, 0.8):  0.77
bucket 4  [0.8, 1.0):  0.81

joined:   0.12  0.32  0.42  0.45  0.77  0.81
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Every value must be from 0.0 to 1.0. Uses n buckets for n values.
void bucketSort(vector<double>& values) {
    int n = values.size();
    vector<vector<double>> buckets(n);
    for (double x : values) {
        // min(): the value 1.0 would give index n, so it joins the last bucket.
        int index = min(n - 1, static_cast<int>(x * n));
        buckets[index].push_back(x);
    }
    int write = 0;
    for (auto& bucket : buckets) {
        sort(bucket.begin(), bucket.end());
        for (double x : bucket) values[write++] = x;
    }
}

int main() {
    vector<double> values = {0.45, 0.32, 0.77, 0.12, 0.42, 0.81};
    bucketSort(values);
    assert((values == vector<double>{0.12, 0.32, 0.42, 0.45, 0.77, 0.81}));

    vector<double> edges = {1.0, 0.0, 0.5, 0.5, 0.501};  // both ends, equal and crowded values
    bucketSort(edges);
    assert((edges == vector<double>{0.0, 0.5, 0.5, 0.501, 1.0}));
    cout << "All tests passed\n";
}
```

**Cost.** Say there are n buckets and the n values are independent and uniformly spread (every part of the range is equally likely). Then the expected value (the average) of the sum of (bucket size)^2 is 2n - 1. So even a quadratic sort inside each bucket costs O(n) on average in total. In the worst case, every value lands in one bucket. The cost is then that of the inner sort: O(n log n) with `std::sort`. Space is O(n).

**When it applies.** You know the input is spread evenly. Or you do not need the buckets sorted at all, only a fact about them, such as each bucket's minimum and maximum (see [P4](#p4-maximum-gap-leetcode-164-medium)).

## 6. When each one applies

n is the number of items. k is the size of the key range. d is the number of digits and b is the base.

| Sort | Needs | Time | Extra space | Stable |
|---|---|---|---|---|
| Counting | integer keys in a small range | O(n + k) | O(n + k), or O(k) for plain numbers | yes, with start positions |
| LSD radix | keys with a fixed number of digits | O(d(n + b)) | O(n + b) | yes |
| MSD radix | strings or digit sequences | see section 4 | O(n + b * depth) | yes, with a temporary array |
| Bucket | evenly spread values | O(n) on average, with n buckets | O(n) | yes, if the sort inside is stable |
| `std::sort` | any items you can compare | O(n log n) | O(log n) stack | no |

For a stable comparison sort, C++ has `std::stable_sort`. **Heap sort** also compares, so the n log n limit applies to it. It is taught in [Heaps from zero](../07-trees/11-heap-from-zero.md).

## 7. Solved problems

### P1. Relative Sort Array ([LeetCode 1122](https://leetcode.com/problems/relative-sort-array/), Easy)

**Problem:** Sort `arr1` so that its values follow the order of `arr2`. The values of `arr2` are distinct and all appear in `arr1`. Values of `arr1` that are not in `arr2` go at the end, in ascending order. Every value is from 0 to 1000.

**Example:** `arr1 = [2,3,1,3,2,4,6,5]`, `arr2 = [2,1,4,3]` gives `[2,2,1,4,3,3,5,6]`. First all the 2s, then 1, 4 and the 3s. The values 5 and 6 are left over.

**Pattern:** Counting or bucket sort

**How to recognize it:** Values are limited to 0..1000, and you only need to put equal numbers in a chosen order. That is a count array read in two different orders.

**Brute force:** For each value of `arr2`, scan all of `arr1` for matches, then sort the leftovers. That is O(n * m + n log n), where n and m are the two lengths. It scans the same array again and again.

**Key idea:** Count the values once. Walk `arr2` and write each value as many times as it was counted, then set its count to 0. Walk the counts from 0 to 1000 to write what is left.

**Dry run:** the counts are 1:1, 2:2, 3:2, 4:1, 5:1, 6:1.

| Walk | Value | Copies written | Output so far |
|---|---|---|---|
| arr2 | 2 | 2 | `2 2` |
| arr2 | 1 | 1 | `2 2 1` |
| arr2 | 4 | 1 | `2 2 1 4` |
| arr2 | 3 | 2 | `2 2 1 4 3 3` |
| counts | 5 | 1 | `2 2 1 4 3 3 5` |
| counts | 6 | 1 | `2 2 1 4 3 3 5 6` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> relativeSortArray(vector<int>& arr1, vector<int>& arr2) {
        vector<int> count(1001, 0);  // values are from 0 to 1000
        for (int value : arr1) count[value]++;
        vector<int> result;
        for (int value : arr2) {
            result.insert(result.end(), count[value], value);
            count[value] = 0;  // so the second walk does not write it again
        }
        for (int value = 0; value <= 1000; value++)
            result.insert(result.end(), count[value], value);
        return result;
    }
};

int main() {
    Solution solution;
    vector<int> a = {2, 3, 1, 3, 2, 4, 6, 5}, b = {2, 1, 4, 3};
    assert((solution.relativeSortArray(a, b) == vector<int>{2, 2, 1, 4, 3, 3, 5, 6}));

    vector<int> one = {7}, order = {7};
    assert((solution.relativeSortArray(one, order) == vector<int>{7}));

    vector<int> wide = {1000, 0, 5, 0, 1000}, five = {5};  // leftovers at both ends of the range
    assert((solution.relativeSortArray(wide, five) == vector<int>{5, 0, 0, 1000, 1000}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + m + k) time, where k = 1001 is the number of possible values. O(k) extra space for the counts, not counting the result.

**Follow-up:** "What if values can be up to 10^9?" Count with a `std::map`, which keeps its keys sorted. The total is then O((n + m) log n).

### P2. Sort Characters By Frequency ([LeetCode 451](https://leetcode.com/problems/sort-characters-by-frequency/), Medium)

**Problem:** Rearrange a string of letters and digits so that characters that appear more often come first. Equal characters must stay together. Any valid answer is accepted.

**Example:** `s = "tree"` gives `"eert"`. `e` appears twice. `r` and `t` appear once, so `"eetr"` is also valid.

**Pattern:** Counting or bucket sort, Frequency counting

**How to recognize it:** "Sort by frequency". A frequency is a whole number from 1 to n, so it can be an array index. You do not need to compare frequencies.

**Brute force:** Count the characters, then sort the whole string so that higher counts come first, with ties broken by the character. O(n log n) time.

**Key idea:** Make buckets where `bucket[f]` holds the characters that appear exactly f times. Read the buckets from f = n down to 1, and write each character f times.

**Dry run:** on `s = "tree"`. The counts are e:2, r:1, t:1, so `bucket[1] = "rt"` and `bucket[2] = "e"`.

| f | bucket[f] | Written | Result |
|---|---|---|---|
| 4 | empty | nothing | `""` |
| 3 | empty | nothing | `""` |
| 2 | e | `ee` | `"ee"` |
| 1 | r, t | `r`, `t` | `"eert"` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    string frequencySort(string s) {
        array<int, 128> count{};  // letters and digits are all below 128
        for (char c : s) count[static_cast<unsigned char>(c)]++;
        int n = s.size();
        vector<string> bucket(n + 1);  // a character can appear at most n times
        for (int c = 0; c < 128; c++)
            if (count[c] > 0) bucket[count[c]] += static_cast<char>(c);
        string result;
        for (int f = n; f >= 1; f--)
            for (char c : bucket[f]) result.append(f, c);
        return result;
    }
};

int main() {
    Solution solution;
    // Ties come out in character code order: digits, then upper case, then lower case.
    assert(solution.frequencySort("tree") == "eert");
    assert(solution.frequencySort("z") == "z");
    assert(solution.frequencySort("Aabb") == "bbAa");  // 'A' and 'a' are different
    assert(solution.frequencySort("cccaaa") == "aaaccc");
    assert(solution.frequencySort("2a2a2") == "222aa");
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + A) time, where A = 128 is the alphabet size: counting, filling and reading the buckets, and writing n characters. O(n + A) space.

**Follow-up:** "Can you do it without n + 1 buckets?" Yes. There are only 62 possible characters, so you can sort them by their counts with `std::sort`. That is also O(n), because 62 is a constant. Buckets matter when the number of distinct items can be as large as n, as in [Top K Frequent Elements](../05-core-patterns/14-top-k-and-heaps.md).

### P3. H-Index ([LeetCode 274](https://leetcode.com/problems/h-index/), Medium)

**Problem:** `citations[i]` is the number of citations of paper i. Return the largest h such that at least h papers have at least h citations each.

**Example:** `citations = [3,0,6,1,5]` gives `3`. Three papers (3, 6 and 5) have at least 3 citations. There are not four papers with at least 4.

**Pattern:** Counting or bucket sort

**How to recognize it:** The answer is between 0 and n, the number of papers. You only ask "how many values are at least h?". A count array answers that with a running total from the top.

**Brute force:** Try every h from n down to 0 and count the papers with at least h citations. O(n^2). Sorting first gives O(n log n).

**Key idea:** h can never exceed n. So a paper with more than n citations counts the same as a paper with n. **Cap** each value at n and count. Then add the counts from n downwards. The first h where the running total reaches h is the answer, because you try larger h first.

**Dry run:** on `[3,0,6,1,5]`, so n = 5. The capped values are 3, 0, 5, 1, 5.

```text
value:  0  1  2  3  4  5
count:  1  1  0  1  0  2
```

| h | count[h] | Papers with at least h | papers >= h? |
|---|---|---|---|
| 5 | 2 | 2 | no |
| 4 | 0 | 2 | no |
| 3 | 1 | 3 | yes, answer 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int hIndex(vector<int>& citations) {
        int n = citations.size();
        vector<int> count(n + 1, 0);
        for (int c : citations) count[min(c, n)]++;  // more than n is as good as n
        int papers = 0;
        for (int h = n; h > 0; h--) {
            papers += count[h];  // papers with at least h citations
            if (papers >= h) return h;
        }
        return 0;
    }
};

int main() {
    Solution solution;
    vector<int> example = {3, 0, 6, 1, 5};
    assert(solution.hIndex(example) == 3);
    vector<int> none = {0};
    assert(solution.hIndex(none) == 0);
    vector<int> huge = {100};  // one paper: h cannot pass 1
    assert(solution.hIndex(huge) == 1);
    vector<int> equal = {4, 4, 4, 4};
    assert(solution.hIndex(equal) == 4);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, with one pass to count and one walk down. O(n) space for the counts.

**Follow-up:** "The array is already sorted." That is [H-Index II](https://leetcode.com/problems/h-index-ii/) (LeetCode 275). Use [binary search](06-binary-search-basics.md) for O(log n) time.

### P4. Maximum Gap ([LeetCode 164](https://leetcode.com/problems/maximum-gap/), Medium)

**Problem:** Return the largest difference between neighbours in the sorted form of `nums`, or 0 if there are fewer than two numbers. Values are from 0 to 10^9. Linear time and linear extra space are required.

**Example:** `nums = [1,12,5,21,7]` gives `9`. Sorted it is `1 5 7 12 21`, with gaps 4, 2, 5 and 9.

**Pattern:** Counting or bucket sort, Pigeonhole principle

**How to recognize it:** You need a fact about **sorted neighbours**, but O(n log n) is not allowed. The values are far too large for counting. And you need only the largest gap, not the full order.

**Brute force:** Sort and scan the neighbours. O(n log n), which breaks the time requirement.

**Key idea:** Let `lo` and `hi` be the smallest and largest values. The n - 1 gaps add up to `hi - lo`. So at least one gap is at least the average, `(hi - lo) / (n - 1)` (the **pigeonhole principle**). Make the bucket width that average, **rounded up**, and call it w.

- The largest gap is at least w, because gaps are whole numbers.
- Two values in the same bucket differ by at most w - 1.

So the largest gap is **never inside one bucket**. It always goes from the maximum of one bucket to the minimum of the next non-empty bucket. Keep only those two numbers for each bucket. If `hi == lo`, the answer is 0.

**Dry run:** on `[1,12,5,21,7]`: lo = 1, hi = 21, w = 20 / 4 = 5. A value x goes to bucket `(x - 1) / 5`.

| Bucket | Range | Values | min, max | min - previous max | Best |
|---|---|---|---|---|---|
| 0 | 1 to 5 | 1, 5 | 1, 5 | 1 - 1 = 0 | 0 |
| 1 | 6 to 10 | 7 | 7, 7 | 7 - 5 = 2 | 2 |
| 2 | 11 to 15 | 12 | 12, 12 | 12 - 7 = 5 | 5 |
| 3 | 16 to 20 | none | skipped | | 5 |
| 4 | 21 to 25 | 21 | 21, 21 | 21 - 12 = 9 | 9 |

The gap of 4 between 1 and 5 is inside bucket 0. The code never looks at it, and it does not need to.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maximumGap(vector<int>& nums) {
        int n = nums.size();
        if (n < 2) return 0;
        auto [minIt, maxIt] = minmax_element(nums.begin(), nums.end());
        int lo = *minIt, hi = *maxIt;
        if (lo == hi) return 0;
        int width = (hi - lo + n - 2) / (n - 1);  // (hi - lo) / (n - 1), rounded up
        int bucketCount = (hi - lo) / width + 1;  // never more than n
        vector<int> bucketMin(bucketCount, INT_MAX), bucketMax(bucketCount, INT_MIN);
        for (int x : nums) {
            int b = (x - lo) / width;
            bucketMin[b] = min(bucketMin[b], x);
            bucketMax[b] = max(bucketMax[b], x);
        }
        int best = 0, previousMax = lo;
        for (int b = 0; b < bucketCount; b++) {
            if (bucketMin[b] == INT_MAX) continue;  // empty bucket
            best = max(best, bucketMin[b] - previousMax);
            previousMax = bucketMax[b];
        }
        return best;
    }
};

int main() {
    Solution solution;
    vector<int> example = {1, 12, 5, 21, 7};
    assert(solution.maximumGap(example) == 9);
    vector<int> single = {10};
    assert(solution.maximumGap(single) == 0);
    vector<int> equal = {5, 5, 5};
    assert(solution.maximumGap(equal) == 0);
    vector<int> wide = {1000000000, 0};
    assert(solution.maximumGap(wide) == 1000000000);
    vector<int> tight = {1, 1, 1, 2};  // the width rounds up to 1
    assert(solution.maximumGap(tight) == 1);

    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time: one pass for the range, one to fill the buckets and one over at most n buckets. O(n) space.

**Follow-up:** "Is there another linear solution?" Radix sort the values in base 256 (4 passes), then scan the neighbours.

## Common pitfalls

1. **Counting over a huge range.** `vector<int> count(largest + 1)` with a value near 10^9 asks for gigabytes of memory. Check the limits first. Use radix sort or `std::sort`.
2. **Using a negative value as an index.** `count[x]++` with x = -3 writes outside the array. Subtract the smallest value: `count[x - lo]++`.
3. **Rebuilding items from counts.** If each item carries data, writing the key `count` times loses that data. Use start positions and copy the items.
4. **An unstable digit pass in LSD radix sort.** Using start positions while reading right to left reverses ties and loses the work of earlier passes. Read left to right. (Many books use end positions and read right to left, which is also stable.)
5. **Digits of negative numbers.** `-45 % 10` is `-5` in C++, which is not a valid bucket. Flip the top bit and use base 256, or handle negative and positive values separately.
6. **Overflow of the digit place.** With `int place`, the step `place *= 10` overflows after 1,000,000,000. Use `long long place`.
7. **The last bucket index.** With n buckets over `[lo, hi]` and width `(hi - lo) / n`, the value `hi` can land in bucket n or beyond, and a width of 0 divides by zero. Compute the bucket count from the width, or clamp the index.

## Practice list

- [ ] [Height Checker](https://leetcode.com/problems/height-checker/) (LeetCode 1051, Easy): counting sort a copy and compare position by position.
- [ ] [How Many Numbers Are Smaller Than the Current Number](https://leetcode.com/problems/how-many-numbers-are-smaller-than-the-current-number/) (LeetCode 1365, Easy): the start positions of a counting sort are the answers.
- [ ] [Minimum Number of Moves to Seat Everyone](https://leetcode.com/problems/minimum-number-of-moves-to-seat-everyone/) (LeetCode 2037, Easy): counting sort both arrays and match them in order.
- [ ] [Array Partition](https://leetcode.com/problems/array-partition/) (LeetCode 561, Easy): sort with an offset count array, then add every other value, starting with the smallest.
- [ ] [Maximum Ice Cream Bars](https://leetcode.com/problems/maximum-ice-cream-bars/) (LeetCode 1833, Medium): count the prices and buy from the cheapest up.
- [ ] [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) (LeetCode 347, Medium): bucket the values by frequency.
- [ ] [Sort an Array](https://leetcode.com/problems/sort-an-array/) (LeetCode 912, Medium): write radix sort with negative numbers from memory.
- [ ] [Query Kth Smallest Trimmed Number](https://leetcode.com/problems/query-kth-smallest-trimmed-number/) (LeetCode 2343, Medium): after LSD pass t, you have the order for trim length t.
- [ ] [Top K Frequent Words](https://leetcode.com/problems/top-k-frequent-words/) (LeetCode 692, Medium): sort the words inside each frequency bucket.
- [ ] [Contains Duplicate III](https://leetcode.com/problems/contains-duplicate-iii/) (LeetCode 220, Hard): buckets of width valueDiff + 1 over a sliding window of indices.

## Interview questions

<details>
<summary><strong>Q1. Why can no comparison sort beat O(n log n) in the worst case?</strong></summary>

There are n! possible orders of n distinct items, and the sort must tell all of them apart. Each comparison has two outcomes, so h comparisons separate at most 2^h cases. That forces h >= log2(n!), which grows like n log n.

</details>

<details>
<summary><strong>Q2. Counting sort is O(n + k). Does that break the lower bound?</strong></summary>

No. The bound covers only comparison sorts. A value used as an array index picks one of k places in one step. The price: integer keys in a limited range.

</details>

<details>
<summary><strong>Q3. Why must each pass of LSD radix sort be stable?</strong></summary>

A later pass looks at a more important digit. When two numbers tie on that digit, their order must come from the less important digits, which earlier passes already arranged. An unstable pass may swap them and lose that work.

</details>

<details>
<summary><strong>Q4. How do you sort n integers from 0 to n^2 - 1 in O(n) time?</strong></summary>

Counting sort alone needs n^2 counters. Instead, write each number in base n, so it has two digits: `x % n` and `x / n`. Do two stable counting passes, low digit first. Each pass is O(n + n), so the total is O(n).

</details>

<details>
<summary><strong>Q5. You must sort millions of 32-bit integers. Counting, radix or std::sort?</strong></summary>

Counting sort over the whole 32-bit range needs about 4 billion counters, so it is out unless the real range is small. Radix sort in base 256 does 4 linear passes, but needs a second array of size n. `std::sort` is O(n log n), sorts in place and is the simplest to get right. I would start with it, and switch to radix sort only if measurement shows a need. If the data does not fit in memory, you need [external sorting](09-external-sorting-and-sorting-networks.md).

</details>
