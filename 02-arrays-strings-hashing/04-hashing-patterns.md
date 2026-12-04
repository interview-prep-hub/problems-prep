# Hashing Patterns

> **Level:** Beginner · **Priority:** T1 · **Time:** 360 min · **Read first:** [Hash Tables From Zero](03-hash-tables-from-zero.md) · **Next:** [Matrix Problems](05-matrix-problems.md)

This chapter teaches how to use a hash set or a hash map to remove a slow search. It is one of the first tools to try in an interview, and many solutions that go from O(n^2) to O(n) use it.

## Quick revision

- A **hash set** answers "is x here?". A **hash map** answers "what did I store for key x?". Each operation is O(1) on average and O(n) in the worst case.
- Use hashing when the slow part of your solution is a **search for an exact match**.
- Four core uses: **seen before**, **complement lookup**, **frequency counting** and **grouping by a canonical key**.
- The one-pass loop: first **ask** about the earlier items, then **add** the current item.
- **Complement lookup:** compute the partner that the current item needs, then look it up.
- A **canonical key** is a value that two items share exactly when the problem treats them as equal.
- Anagrams: sorted word, or 26 counts. Shifted strings: gaps between letters, mod 26. Pairs without order: (smaller, larger).
- A **one-to-one mapping** needs two maps, one for each direction.
- **Index map:** keep the last index to find the closest pair. Keep the first index to find the farthest pair.
- **Count pairs i < j:** `answer += seen[partner]`, then `seen[current]++`. Store the answer in `long long`.
- **Frequency of frequencies:** a second map from a count to the number of keys that have it.
- Keys that are small integers, such as 26 letters or 10 digits, need only an array.
- **Longest consecutive run:** start counting only at a value x where `x - 1` is missing.
- `m[key]` inserts a missing key. Use `count` or `find` when you only want to check.
- A hash table keeps no order. For "the nearest value", use `set` or `map`.

## How to recognize it

Ask these four questions. If all four answers are yes, use hashing.

1. Does the slow solution **search again and again**, for example with an inner loop that only looks for something?
2. Is it a search for an **exact match**? "Equal to 7" is exact. "Closest to 7" and "at most 7" are not.
3. Can you build a **key** from the current item that says what to search for?
4. May you use **extra memory**, usually O(n)?

| Words in the problem | What they tell you | Section |
|---|---|---|
| "duplicate", "appears twice", "seen before", "visited" | Keep a set of earlier values | 2 |
| "in both arrays", "common", "missing from" | Put one side in a set or a count map | 2 |
| "two values that sum to", "differ by k", "pair that matches" | Complement lookup | 2 |
| "how many times", "most frequent", "can be built from", "anagram of" | Frequency counting | 2 |
| "group", "same letters", "equivalent", "same shape" | Group by a canonical key | 3 |
| "follows the pattern", "isomorphic", "one-to-one" | Two maps, one for each direction | P6, P7 |
| "indexes at distance at most k", "first occurrence", "farthest equal pair" | Index map | 4 |
| "number of pairs (i, j) with i < j such that..." | Count pairs in one pass | 5 |
| "number of tuples" from four lists | Split into two halves and count the sums of one half | P12 |
| "change at most one element", then count the equal-sum splits | Count balances in a map for each side of the change | P18 |
| "occurrences must be unique", "all appear equally often" | Frequency of frequencies | 6, P17 |
| "O(n) time" on unsorted data about equal or neighboring values | A set, because sorting costs O(n log n) | P10 |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| The array is already sorted and you need a pair | [Two pointers: opposite ends](../05-core-patterns/01-two-pointers-opposite-ends.md) | The order replaces the map, so you need O(1) extra space. |
| "closest value", "smallest value at least x" | [Ordered set patterns](../05-core-patterns/19-ordered-set-patterns.md) | A hash table has no order, so it cannot find a neighbor. |
| "subarray with sum k" | [Prefix sums](../05-core-patterns/06-prefix-sums.md) | You still use a hash map, but its keys are prefix sums (sums from the start of the array). |
| "longest substring" with a rule such as "no repeats" | [Sliding window: variable size](../05-core-patterns/05-sliding-window-variable.md) | The answer is one unbroken piece. A map is only the memory of the window. |
| Values are 1 to n, and you must use O(1) extra space | [Cyclic sort and index as hash](../05-core-patterns/10-cyclic-sort.md) | The input array itself can be the table. |
| "all unique triplets that sum to zero" | [Two pointers: opposite ends](../05-core-patterns/01-two-pointers-opposite-ends.md) | After sorting, skipping repeated triplets is much easier. |
| "words that start with this prefix" | [Trie](../07-trees/13-trie.md) | A hash map finds whole keys only. |
| Compare many substrings of one long string | [Rabin-Karp and rolling hash](../10-string-algorithms/04-rabin-karp-and-rolling-hash.md) | Hashing each substring from scratch costs its length every time. |

## 1. The idea in plain English

Think of a guard who must spot anyone who tries to enter twice. Comparing each newcomer's face with everyone inside gets slower with every guest. A guest list that the guard can look up by name answers in one look.

A hash table is that guest list. It uses a formula to turn a key into a position, so it usually finds the key without a long search. [Hash Tables From Zero](03-hash-tables-from-zero.md) shows how it works inside.

Here is a tiny problem: **find the first value that appears for the second time.**

```text
nums = [4, 7, 2, 7, 4]
```

| i | nums[i] | Seen before? | Set after this step |
|---|---|---|---|
| 0 | 4 | no | {4} |
| 1 | 7 | no | {4, 7} |
| 2 | 2 | no | {4, 7, 2} |
| 3 | 7 | yes, so the answer is 7 | stop |

The slow way compares each value with all earlier values. For 100,000 different values, that is about 5 billion comparisons. The set asks one question for each value, so it does about 100,000 lookups.

Almost every hashing solution has this shape:

```text
for each item:
    1. ASK:  what do I know about the earlier items?
    2. ADD:  record the current item for the later ones
```

The order matters. If you add first, the current item can find itself.

## 2. The four core uses

| Use | You store | You ask | Usual container |
|---|---|---|---|
| Seen before | values | "Is x here?" | `unordered_set` |
| Complement lookup | earlier values | "Is the partner of x here?" | `unordered_set` or `unordered_map` |
| Frequency counting | key to count | "How many x are there?" | `unordered_map`, or an array |
| Grouping | key to list | "Which items share my key?" | `unordered_map` to a `vector` |

**Seen before** is the example above.

**Complement lookup.** The **complement** is the partner that the current item needs. Do two values in `[8, 3, 11, 5]` differ by exactly 3? The partner of x is `x - 3` or `x + 3`.

```text
x = 8    need 5 or 11    set is {}         no     add 8
x = 3    need 0 or 6     set is {8}        no     add 3
x = 11   need 8 or 14    set is {8, 3}     yes    8 and 11 differ by 3
```

The most famous case is "two values that sum to a target", where the partner is `target - x`. [How to Solve Any Problem](../00-start-here/05-how-to-solve-any-problem.md) solves Two Sum in full.

| You want, for an earlier value a and the current value x | Look up |
|---|---|
| `a + x == target` | `target - x` |
| `x - a == k` | `x - k` |
| the difference between a and x is k, in either order | `x - k` and `x + k` |
| `a ^ x == target` (`^` is bitwise XOR) | `x ^ target` |
| `a + x` divisible by k (store `a % k`, values at least 0) | `(k - x % k) % k` |

**Frequency counting.** The **frequency** of a value is the number of times it appears. In `"banana"` the frequencies are `b: 1, a: 3, n: 2`. Once you have them, many questions need no more scanning.

**Grouping.** Put each item in a list that is chosen by its key. Group `[4, 7, 2, 9, 5]` by the remainder mod 3, which is the amount left after dividing by 3:

```text
4 -> key 1    {1: [4]}
7 -> key 1    {1: [4, 7]}
2 -> key 2    {1: [4, 7], 2: [2]}
9 -> key 0    {1: [4, 7], 2: [2], 0: [9]}
5 -> key 2    {1: [4, 7], 2: [2, 5], 0: [9]}
```

You will see each use as a full program: seen before in [P1](#p1-contains-duplicate-leetcode-217-easy), complement lookup in section 5, counting in [P3](#p3-ransom-note-leetcode-383-easy) and grouping in [P9](#p9-group-anagrams-leetcode-49-medium).

## 3. How to choose the key

Choosing the key is the real work. A **canonical key** is a standard form of an item. Two items must get the same key **exactly when** the problem treats them as the same.

Test your key with two questions:

1. Do two items that belong together **always** get the same key? If not, one group gets split.
2. Do two items that do not belong together **never** get the same key? If not, two groups get mixed.

| Two items are "the same" when | Key | Example |
|---|---|---|
| they hold the same letters in any order | the word with its letters sorted | `"tea"` gives `"aet"` |
| the same, for long lowercase words | the 26 letter counts, with separators | `"aab"` gives `"2#1#0#..."` |
| they are pairs and the order does not matter | (smaller, larger) | `[5, 2]` gives `(2, 5)` |
| their letters repeat in the same shape | for each letter, the index where it first appeared | `"egg"` gives `0,1,1` |
| one is the other with every letter moved the same number of steps | gaps between neighbor letters, mod 26 | `"abd"` gives `1,2` |
| numbers have the same remainder | the remainder, from 0 to k - 1 | `-2` with k = 5 gives `3` |
| two arrows `(dx, dy)` lie on parallel lines | divided by their gcd, signs set so `dx > 0`, or `dx = 0 < dy` | `(4, -2)` and `(-2, 1)` give `(2, -1)` |
| two Sudoku cells share a 3 x 3 box | `(row / 3, column / 3)` | cell `(4, 7)` gives `(1, 2)` |

The **gcd** is the greatest common divisor, the largest number that divides both. Use it for slopes, because a `double` slope can have rounding errors.

When you join numbers of different lengths into one string, **add a separator**. Without one, the lists `[1, 11]` and `[11, 1]` both become `"111"`.

Then pick the container:

| Your keys | Container |
|---|---|
| small integers: letters, digits, values up to a small limit | `array` or `vector`, indexed by the key |
| any integer or string, and you only test equality | `unordered_set` or `unordered_map` |
| you also need sorted order or the nearest key | `set` or `map`, at O(log n) for each operation |
| a pair or a tuple | `set` or `map`, or pack it into one number or string |

`unordered_set<pair<int, int>>` does not compile, because the standard library has no hash for `pair`. [C++ and the STL](../00-start-here/04-cpp-stl-for-problem-solving.md) shows how to write one.

Here are the two keys that take a few lines to build.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Anagram key for lowercase words: the 26 counts. '#' keeps neighbor counts apart.
string countKey(const string& word) {
    array<int, 26> count{};
    for (char c : word) count[c - 'a']++;
    string key;
    for (int n : count) key += to_string(n) + '#';
    return key;
}

// Shape key: each character is replaced by the index where it first appeared.
string shapeKey(const string& word) {
    array<int, 256> firstAt;
    firstAt.fill(-1);
    string key;
    for (int i = 0; i < (int)word.size(); i++) {
        unsigned char c = word[i];
        if (firstAt[c] == -1) firstAt[c] = i;
        key += to_string(firstAt[c]) + ',';
    }
    return key;
}

int main() {
    assert(countKey("tea") == countKey("eat"));
    assert(countKey("a") != countKey("aa"));
    assert(countKey("") == countKey(""));
    assert(shapeKey("egg") == "0,1,1,");
    assert(shapeKey("paper") == shapeKey("title"));
    assert(shapeKey("badc") != shapeKey("baba"));
    cout << "All tests passed\n";
}
```

## 4. Index maps

An **index map** stores where a value is, not only that it exists.

```text
index   0  1  2  3  4
nums   [5, 3, 5, 7, 3]
```

| What you keep | Map for this array | Use it for |
|---|---|---|
| the first index | `{5: 0, 3: 1, 7: 3}` | the farthest pair of equal values |
| the last index | `{5: 2, 3: 4, 7: 3}` | the closest pair of equal values |
| every index | `{5: [0, 2], 3: [1, 4], 7: [3]}` | questions about all positions |

Why does the last index find the closest pair? You stand at position j. Of all earlier copies, the newest one is the nearest to j. So you may forget the older ones.

Why does the first index find the farthest pair? The oldest copy is the farthest from j. So you never overwrite it.

In code, `lastIndex[x] = i` overwrites. `firstIndex.emplace(x, i)` does nothing when x is already stored. [P2](#p2-contains-duplicate-ii-leetcode-219-easy) is a full program with a last-index map.

The same idea answers "where is x in this other list?" in O(1) on average. For `order = "cab"`, store `{c: 0, a: 1, b: 2}`. Now you can tell that `c` comes before `a` without scanning. [Tree construction](../07-trees/05-tree-construction-and-serialization.md) uses such a position map.

## 5. Counting pairs in one pass

Many problems ask: **how many pairs (i, j) with i < j have some property?** Checking all pairs is O(n^2). Instead, stand at each j and ask how many earlier items match it.

Count the pairs of equal values in `[1, 2, 1, 1, 3]`:

| j | nums[j] | Earlier copies | pairs after | `seen` after |
|---|---|---|---|---|
| 0 | 1 | 0 | 0 | {1: 1} |
| 1 | 2 | 0 | 0 | {1: 1, 2: 1} |
| 2 | 1 | 1 | 1 | {1: 2, 2: 1} |
| 3 | 1 | 2 | 3 | {1: 3, 2: 1} |
| 4 | 3 | 0 | 3 | {1: 3, 2: 1, 3: 1} |

The answer is 3. Each pair is counted **exactly once**: at step j, item i is already stored, and at step i, item j is not stored yet.

The loop never changes. Only the two keys change:

| Count pairs i < j with | Store | Look up at j |
|---|---|---|
| `a[i] == a[j]` | `a[i]` | `a[j]` |
| `a[i] + a[j] == target` | `a[i]` | `target - a[j]` |
| `abs(a[i] - a[j]) == k`, with k > 0 | `a[i]` | `a[j] - k` and also `a[j] + k` |
| `(a[i] + a[j])` divisible by k | remainder of `a[i]` | `(k - remainder of a[j]) % k` |
| `a[j] - a[i] == j - i` | `a[i] - i` | `a[j] - j` |
| items equal after some change | canonical key of item i | canonical key of item j |

The fifth row needs a small step. Move everything about i to one side and everything about j to the other. This is called **separating the variables**, and [Transform the input](../05-core-patterns/21-transform-the-input.md) uses it.

To count the pairs that do **not** have the property, subtract from the total number of pairs, `n * (n - 1) / 2`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long countEqualPairs(const vector<int>& nums) {
    unordered_map<int, int> seen;  // value -> number of earlier copies
    long long pairs = 0;           // up to n * (n - 1) / 2, which overflows int
    for (int x : nums) {
        pairs += seen[x];  // ask (inserting a 0 here is harmless: we add x next)
        seen[x]++;         // add
    }
    return pairs;
}

long long countPairsDivisible(const vector<int>& nums, int k) {  // k >= 1
    vector<int> seen(k, 0);  // remainder -> count
    long long pairs = 0;
    for (int x : nums) {
        int remainder = (x % k + k) % k;  // plain x % k can be negative
        pairs += seen[(k - remainder) % k];
        seen[remainder]++;
    }
    return pairs;
}

int main() {
    assert(countEqualPairs({1, 2, 1, 1, 3}) == 3);
    assert(countEqualPairs({}) == 0);
    assert(countEqualPairs(vector<int>(100000, 7)) == 4999950000LL);
    assert(countPairsDivisible({2, 3, 4, 1}, 5) == 2);  // 2+3 and 4+1
    assert(countPairsDivisible({-2, 7, 2}, 5) == 2);    // -2+7 and -2+2
    assert(countPairsDivisible({4}, 2) == 0);           // no pair with itself
    cout << "All tests passed\n";
}
```

O(n) time on average for equal pairs, with O(n) space. The divisible version takes O(n + k) time and O(k) space.

## 6. Frequency of frequencies

Sometimes the question is about the counts themselves: "do two letters appear the same number of times?" or "is there a value with exactly 3 copies?". Add a **second map that counts the counts**.

```text
items:                  a b a c a b
first map  (value):     a: 3, b: 2, c: 1
second map (count):     3: 1, 2: 1, 1: 1      one value appears 3 times, and so on
```

With both maps, "is there a value with exactly f copies?" is one lookup. When a count changes from c to c + 1, move that value from group c to group c + 1.

| Operation | value to count | count to number of values | All counts different? | All counts equal? |
|---|---|---|---|---|
| `add(7)` | {7: 1} | {1: 1} | yes | yes |
| `add(7)` | {7: 2} | {2: 1} | yes | yes |
| `add(4)` | {7: 2, 4: 1} | {2: 1, 1: 1} | yes | no |
| `add(4)` | {7: 2, 4: 2} | {2: 2} | no | yes |
| `remove(7)` | {7: 1, 4: 2} | {1: 1, 2: 1} | yes | no |
| `remove(7)` | {4: 2} | {2: 1} | yes | yes |
| `remove(9)` returns false | {4: 2} | {2: 1} | yes | yes |

**All counts are different** exactly when both maps have the same size. The first has one entry for each value, and the second has one for each different count. So the second is smaller when two values share a count, and equal in size when none do. This works only if you **erase entries that drop to zero**.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class FrequencyTable {
    unordered_map<int, int> copiesOf;    // value -> its count (never stores 0)
    unordered_map<int, int> valuesWith;  // count -> how many values have it (never stores 0)

    void moveGroup(int from, int to) {  // one value changes its count from 'from' to 'to'
        if (from > 0 && --valuesWith[from] == 0) valuesWith.erase(from);
        if (to > 0) valuesWith[to]++;
    }

public:
    void add(int value) {
        int old = copies(value);
        moveGroup(old, old + 1);
        copiesOf[value] = old + 1;
    }
    bool remove(int value) {  // removes one copy, false if there is none
        auto found = copiesOf.find(value);
        if (found == copiesOf.end()) return false;
        moveGroup(found->second, found->second - 1);
        if (--found->second == 0) copiesOf.erase(found);
        return true;
    }
    int copies(int value) const {
        auto found = copiesOf.find(value);
        return found == copiesOf.end() ? 0 : found->second;
    }
    int numberOfValuesWith(int count) const {  // count >= 1
        auto found = valuesWith.find(count);
        return found == valuesWith.end() ? 0 : found->second;
    }
    bool allCountsDifferent() const { return valuesWith.size() == copiesOf.size(); }
    bool allCountsEqual() const { return valuesWith.size() <= 1; }
};

int main() {
    FrequencyTable table;
    assert(!table.remove(7) && table.allCountsEqual());  // empty table
    table.add(7);
    table.add(7);
    table.add(4);
    assert(table.allCountsDifferent() && !table.allCountsEqual());
    table.add(4);
    assert(!table.allCountsDifferent() && table.allCountsEqual());
    assert(table.numberOfValuesWith(2) == 2);
    assert(table.remove(7) && table.remove(7) && !table.remove(9));
    assert(table.copies(7) == 0 && table.copies(4) == 2);
    cout << "All tests passed\n";
}
```

Each operation is O(1) on average. Space is O(d), where d is the number of different values.

## 7. Solved problems

### P1. Contains Duplicate ([LeetCode 217](https://leetcode.com/problems/contains-duplicate/), Easy)

**Problem:** Given an integer array, return `true` if any value appears at least twice.

**Example:** `nums = [1, 2, 3, 1]` gives `true`, because 1 appears twice. `[1, 2, 3, 4]` gives `false`.

**Pattern:** Hash map lookup

**How to recognize it:** "Appears twice" means you must remember the earlier values. You need no count and no position, so a set is enough.

**Brute force:** Compare every pair. O(n^2) time and O(1) space. With up to 100,000 elements, that is about 5 billion pairs.

**Key idea:** Walk once. For each value, ask the set whether it came before. If it did not, add it.

**Dry run:** on `nums = [1, 2, 3, 1]`.

| i | nums[i] | In the set? | Set after |
|---|---|---|---|
| 0 | 1 | no | {1} |
| 1 | 2 | no | {1, 2} |
| 2 | 3 | no | {1, 2, 3} |
| 3 | 1 | yes | return `true` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool containsDuplicate(vector<int>& nums) {
        unordered_set<int> seen;
        for (int x : nums) {
            // insert() does both steps: .second is false when x was already there
            if (!seen.insert(x).second) return true;
        }
        return false;
    }
};

int main() {
    Solution solution;
    vector<int> example = {1, 2, 3, 1}, distinct = {1, 2, 3, 4}, single = {5};
    vector<int> extremes = {-1000000000, 1000000000, -1000000000};
    assert(solution.containsDuplicate(example));
    assert(!solution.containsDuplicate(distinct));
    assert(!solution.containsDuplicate(single));
    assert(solution.containsDuplicate(extremes));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time on average, with one set operation for each element. O(n) space.

**Follow-up:** "Use no extra memory." Sort, then compare neighbors. That is O(n log n) time and O(log n) stack space, and it changes the input.

### P2. Contains Duplicate II ([LeetCode 219](https://leetcode.com/problems/contains-duplicate-ii/), Easy)

**Problem:** Return `true` if two different indexes i and j hold the same value and `abs(i - j) <= k`. Here k is at least 0.

**Example:** `nums = [1, 0, 1, 1]`, `k = 1` gives `true`, because indexes 2 and 3 both hold 1. `[1, 2, 3, 1, 2, 3]` with `k = 2` gives `false`, because equal values are 3 apart.

**Pattern:** Hash map lookup

**How to recognize it:** "Same value" is an exact match. "Indexes close together" means you must remember **where** you saw it, so use an index map.

**Brute force:** For each i, check the next k positions. O(n * min(n, k)) time, which is O(n^2) when k is large.

**Key idea:** At index i, only the **nearest** earlier copy matters. So store the last index of each value, and overwrite it each time.

**Dry run:** on `nums = [1, 0, 1, 1]`, `k = 1`.

| i | nums[i] | Last index | Distance | Map after |
|---|---|---|---|---|
| 0 | 1 | none | - | {1: 0} |
| 1 | 0 | none | - | {1: 0, 0: 1} |
| 2 | 1 | 0 | 2, too far | {1: 2, 0: 1} |
| 3 | 1 | 2 | 1 | return `true` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool containsNearbyDuplicate(vector<int>& nums, int k) {
        unordered_map<int, int> lastIndex;
        for (int i = 0; i < (int)nums.size(); i++) {
            auto found = lastIndex.find(nums[i]);
            if (found != lastIndex.end() && i - found->second <= k) return true;
            lastIndex[nums[i]] = i;  // the newest copy is the nearest one for later indexes
        }
        return false;
    }
};

int main() {
    Solution solution;
    vector<int> example = {1, 0, 1, 1}, apart = {1, 2, 3, 1, 2, 3};
    assert(solution.containsNearbyDuplicate(example, 1));
    assert(!solution.containsNearbyDuplicate(apart, 2));
    assert(solution.containsNearbyDuplicate(apart, 3));
    vector<int> twins = {4, 4};
    assert(!solution.containsNearbyDuplicate(twins, 0));  // two indexes are at least 1 apart
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time on average. O(n) space, for up to n different values.

**Follow-up:** "Use less memory when k is small." Keep a set of only the previous k values, and remove the one that falls behind. That is a [fixed sliding window](../05-core-patterns/04-sliding-window-fixed.md) with O(min(n, k)) space.

### P3. Ransom Note ([LeetCode 383](https://leetcode.com/problems/ransom-note/), Easy)

**Problem:** Can you build the string `ransomNote` from the letters of `magazine`, using each magazine letter at most once? Both hold lowercase English letters.

**Example:** `ransomNote = "aa"`, `magazine = "ab"` gives `false`, because there is only one `a`. With `magazine = "aab"` it gives `true`.

**Pattern:** Frequency counting

**How to recognize it:** Order does not matter. Only **how many** of each letter you have matters. "Used at most once" means each use lowers a count.

**Brute force:** For each note letter, search the magazine for an unused copy and cross it off. O(m * n) time for lengths m and n.

**Key idea:** Count the magazine letters. Then spend them one by one. If a count drops below zero, you ran out.

**Dry run:** on `ransomNote = "aa"`, `magazine = "ab"`. The counts start as `a: 1, b: 1`. The first `a` leaves `a: 0`. The second `a` leaves `a: -1`, so the answer is `false`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool canConstruct(string ransomNote, string magazine) {
        array<int, 26> unused{};  // 26 fixed keys, so an array replaces a hash map
        for (char c : magazine) unused[c - 'a']++;
        for (char c : ransomNote) {
            if (--unused[c - 'a'] < 0) return false;  // no copy of this letter is left
        }
        return true;
    }
};

int main() {
    Solution solution;
    assert(!solution.canConstruct("aa", "ab"));
    assert(solution.canConstruct("aa", "aab"));
    assert(!solution.canConstruct("a", "b"));
    assert(solution.canConstruct("abc", "cba"));   // every letter is used
    assert(!solution.canConstruct("abc", "ab"));   // note longer than the magazine
    cout << "All tests passed\n";
}
```

**Complexity:** O(m + n) time, one pass over each string. O(1) space, because the array always has 26 entries.

### P4. Intersection of Two Arrays ([LeetCode 349](https://leetcode.com/problems/intersection-of-two-arrays/), Easy)

**Problem:** Return the values that appear in both arrays. Each value appears once in the result, in any order.

**Example:** `[4, 9, 5]` and `[9, 4, 9, 8, 4]` give `[9, 4]`.

**Pattern:** Hash map lookup

**How to recognize it:** "In both" is a membership question: for each value of one array, is it in the other? "Each value once" points to a set.

**Brute force:** Scan one array for each value of the other, and skip repeats. O(m * n) time.

**Key idea:** Put the first array in a set. Walk the second array. When you find a match, report it and **erase it from the set**, so that it cannot be reported again.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> intersection(vector<int>& nums1, vector<int>& nums2) {
        unordered_set<int> wanted(nums1.begin(), nums1.end());
        vector<int> common;
        for (int x : nums2) {
            // erase() returns 1 only if x was there. Erasing it blocks a second report.
            if (wanted.erase(x)) common.push_back(x);
        }
        return common;
    }
};

vector<int> inOrder(vector<int> values) {  // any order is accepted, so sort before comparing
    sort(values.begin(), values.end());
    return values;
}

int main() {
    Solution solution;
    vector<int> a = {4, 9, 5}, b = {9, 4, 9, 8, 4};
    assert(inOrder(solution.intersection(a, b)) == vector<int>({4, 9}));
    vector<int> c = {1, 2, 2, 1}, d = {2, 2}, e = {7};
    assert(solution.intersection(c, d) == vector<int>({2}));
    assert(solution.intersection(c, e).empty());
    cout << "All tests passed\n";
}
```

**Complexity:** O(m + n) time on average. O(m) space for the set, plus the result.

**Follow-up:** "Both arrays are already sorted." Walk them with one pointer each and move the smaller value forward. That needs O(1) extra space.

### P5. Intersection of Two Arrays II ([LeetCode 350](https://leetcode.com/problems/intersection-of-two-arrays-ii/), Easy)

**Problem:** Return the common values of two arrays. Each value appears as many times as it shows in **both** arrays, in any order.

**Example:** `[1, 2, 2, 1]` and `[2, 2, 2]` give `[2, 2]`. The first array has only two copies of 2.

**Pattern:** Frequency counting

**How to recognize it:** It looks like P4, but copies now count. A set cannot say "two copies", so you need a count map.

**Brute force:** Search the other array for an unused equal value and mark it. O(m * n) time.

**Key idea:** Count the values of one array. For each value of the other, take it only if a copy is still unused, and use that copy up. So each value is taken `min(countA, countB)` times.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> intersect(vector<int>& nums1, vector<int>& nums2) {
        if (nums1.size() > nums2.size()) return intersect(nums2, nums1);  // count the shorter
        unordered_map<int, int> unused;
        for (int x : nums1) unused[x]++;
        vector<int> common;
        for (int x : nums2) {
            auto found = unused.find(x);
            if (found != unused.end() && found->second > 0) {
                common.push_back(x);
                found->second--;
            }
        }
        return common;
    }
};

vector<int> inOrder(vector<int> values) {
    sort(values.begin(), values.end());
    return values;
}

int main() {
    Solution solution;
    vector<int> a = {1, 2, 2, 1}, b = {2, 2, 2};
    assert(solution.intersect(a, b) == vector<int>({2, 2}));
    vector<int> c = {4, 9, 5}, d = {9, 4, 9, 8, 4};
    assert(inOrder(solution.intersect(d, c)) == vector<int>({4, 9}));  // longer one first
    assert(solution.intersect(a, c).empty());
    cout << "All tests passed\n";
}
```

**Complexity:** O(m + n) time on average. O(min(m, n)) space for the map, plus the result.

**Follow-up:**
- **Sorted input?** Use two pointers, with O(1) extra space.
- **One array much shorter?** Count the short one, as the code does.
- **Second array on disk?** Keep the first array's counts in memory, and read the second in blocks. If even the counts do not fit, split both files by a hash of the value, so that equal values land in matching small files.

### P6. Isomorphic Strings ([LeetCode 205](https://leetcode.com/problems/isomorphic-strings/), Easy)

**Problem:** Can you get `t` from `s` by replacing characters? Every copy of a character gets the same replacement, and two different characters never get the same one. The strings have equal length and hold ASCII characters.

**Example:** `"egg"` and `"add"` give `true` (e to a, g to d). `"badc"` and `"baba"` give `false`, because both `b` and `d` would become `b`.

**Pattern:** Hash map lookup

**How to recognize it:** "Replace consistently" and "no two map to the same" describe a **one-to-one mapping**. You check it in both directions.

**Brute force:** For every pair of positions, check that `s[i] == s[j]` exactly when `t[i] == t[j]`. O(n^2) time.

**Key idea:** Keep two maps: from `s` to `t`, and from `t` to `s`. A new pair is allowed only if both sides are still free. An old character must keep its partner.

**Dry run:** on `s = "badc"`, `t = "baba"`.

| i | s[i], t[i] | s to t before | Is `t[i]` taken? | Result |
|---|---|---|---|---|
| 0 | b, b | b is free | no | map b and b |
| 1 | a, a | a is free | no | map a and a |
| 2 | d, b | d is free | yes, by b | return `false` |

With only the first map, the step at i = 2 would pass, and the answer would be wrong.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool isIsomorphic(string s, string t) {
        if (s.size() != t.size()) return false;
        array<int, 256> toT, toS;  // -1 means "no partner yet"
        toT.fill(-1);
        toS.fill(-1);
        for (int i = 0; i < (int)s.size(); i++) {
            unsigned char a = s[i], b = t[i];
            if (toT[a] == -1 && toS[b] == -1) {
                toT[a] = b;
                toS[b] = a;
            } else if (toT[a] != b) {
                return false;  // a has another partner, or b is already taken
            }
        }
        return true;
    }
};

int main() {
    Solution solution;
    assert(solution.isIsomorphic("egg", "add"));
    assert(solution.isIsomorphic("paper", "title"));
    assert(!solution.isIsomorphic("f11", "b23"));    // '1' needs two partners
    assert(!solution.isIsomorphic("badc", "baba"));  // two characters need one partner
    assert(solution.isIsomorphic("a", "a"));         // a character may map to itself
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one pass. O(1) space, for two tables of 256 entries.

**Follow-up:** "Use a key." The strings are isomorphic exactly when their shape keys (section 3) are equal.

### P7. Word Pattern ([LeetCode 290](https://leetcode.com/problems/word-pattern/), Easy)

**Problem:** `s` holds words separated by single spaces. Does it follow `pattern`, so that letters and words match one to one, position by position? Both use lowercase letters.

**Example:** `pattern = "abba"`, `s = "dog cat cat dog"` gives `true`. With `s = "dog dog dog dog"` it gives `false`, because `a` and `b` cannot both mean `dog`.

**Pattern:** Hash map lookup, String parsing

**How to recognize it:** This is P6 again, with a word in the place of a character. "Follows the pattern" means one to one.

**Brute force:** Split into words, then check every pair of positions: equal letters exactly when equal words. O(n^2) pairs, and each word comparison costs its length.

**Key idea:** A second way to test one to one: for each position, the letter and the word must have appeared **last at the same earlier position** (or both never). Store `position + 1`, so that 0 means "never".

Why is that enough? If the matching is one to one, a letter and its word always appear together, so their last positions agree. In the other direction, say the last positions agree everywhere. When a letter repeats, its previous position is also the previous position of the current word. So the same word is there again. The same argument works from a repeated word to its letter.

**Dry run:** on `pattern = "abba"`, `s = "dog dog dog dog"`.

| i | Letter, word | Last for letter | Last for word | Result |
|---|---|---|---|---|
| 0 | a, dog | 0 | 0 | both become 1 |
| 1 | b, dog | 0 | 1 | differ, return `false` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool wordPattern(string pattern, string s) {
        array<int, 26> letterLast{};          // position + 1, or 0 for never
        unordered_map<string, int> wordLast;  // the same for words
        stringstream words(s);
        string word;
        int i = 0;
        while (words >> word) {
            if (i == (int)pattern.size()) return false;  // more words than letters
            int& fromLetter = letterLast[pattern[i] - 'a'];
            int& fromWord = wordLast[word];  // a new word starts at 0, which we want
            if (fromLetter != fromWord) return false;
            fromLetter = fromWord = i + 1;
            i++;
        }
        return i == (int)pattern.size();  // false if there are fewer words than letters
    }
};

int main() {
    Solution solution;
    assert(solution.wordPattern("abba", "dog cat cat dog"));
    assert(!solution.wordPattern("abba", "dog cat cat fish"));
    assert(!solution.wordPattern("abba", "dog dog dog dog"));
    assert(!solution.wordPattern("aaaa", "dog cat cat dog"));
    assert(!solution.wordPattern("ab", "dog"));
    assert(!solution.wordPattern("a", "dog cat"));
    cout << "All tests passed\n";
}
```

**Complexity:** For a pattern of length n and a string of length m: O(n + m) time on average, because splitting and hashing read each character a constant number of times. O(m) space for the stream and the words.

### P8. Bulls and Cows ([LeetCode 299](https://leetcode.com/problems/bulls-and-cows/), Medium)

**Problem:** `secret` and `guess` are digit strings of equal length. A **bull** is a guess digit that is correct in its position. A **cow** is another guess digit that could be matched with an unused secret digit in a different position. Return the text `"xAyB"` for x bulls and y cows.

**Example:** `secret = "1123"`, `guess = "0111"` gives `"1A1B"`. Position 1 is a bull. Of the two other `1`s in the guess, only one can be a cow, because the secret has only one `1` left.

**Pattern:** Frequency counting

**How to recognize it:** Bulls depend on position. Cows ignore position, so only **how many of each digit remain** matters.

**Brute force:** After the bulls, search an unused secret digit for each other guess digit, and mark it. O(n^2) time.

**Key idea:** Count the leftover digits of each side separately. For digit d, you can form `min(secretLeft[d], guessLeft[d])` cows, because each cow uses one copy from each side.

**Dry run:** on `secret = "1123"`, `guess = "0111"`. Position 1 is a bull. The secret leftovers are `1, 2, 3` and the guess leftovers are `0, 1, 1`. Only digit 1 is on both sides, so cows = min(1, 2) = 1.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    string getHint(string secret, string guess) {
        int bulls = 0, cows = 0;
        array<int, 10> secretLeft{}, guessLeft{};
        for (int i = 0; i < (int)secret.size(); i++) {
            if (secret[i] == guess[i]) {
                bulls++;  // a bull is used up, so it must not enter the counts
            } else {
                secretLeft[secret[i] - '0']++;
                guessLeft[guess[i] - '0']++;
            }
        }
        for (int digit = 0; digit < 10; digit++) cows += min(secretLeft[digit], guessLeft[digit]);
        return to_string(bulls) + "A" + to_string(cows) + "B";
    }
};

int main() {
    Solution solution;
    assert(solution.getHint("1123", "0111") == "1A1B");
    assert(solution.getHint("1807", "7810") == "1A3B");
    assert(solution.getHint("1", "0") == "0A0B");
    assert(solution.getHint("11", "11") == "2A0B");
    assert(solution.getHint("1122", "2211") == "0A4B");  // all present, all misplaced
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one pass plus 10 digits. O(1) space.

**Follow-up:** "Use one count array." Outside the bulls, add 1 for a secret digit and subtract 1 for a guess digit. You find a cow when a secret digit meets a negative count, or a guess digit meets a positive one.

### P9. Group Anagrams ([LeetCode 49](https://leetcode.com/problems/group-anagrams/), Medium)

**Problem:** Group the words that are anagrams of each other. **Anagrams** hold the same letters the same number of times, in any order. The words use lowercase letters and may be empty.

**Example:** `["eat", "tea", "tan", "ate", "nat", "bat"]` gives `["eat", "tea", "ate"]`, `["tan", "nat"]` and `["bat"]`, in any order.

**Pattern:** Group by key

**How to recognize it:** "Group the ones that are the same after some change." Here the change is reordering, so find a key that reordering cannot affect.

**Brute force:** Compare each word with one member of every group so far. With n words, that can be about n^2 / 2 anagram tests, and each reads both words.

**Key idea:** The sorted word is a canonical key. Two words are anagrams exactly when their sorted forms are equal.

**Dry run:** on the example.

| Word | Key | Group after adding |
|---|---|---|
| eat | aet | aet: eat |
| tea | aet | aet: eat, tea |
| tan | ant | ant: tan |
| ate | aet | aet: eat, tea, ate |
| nat | ant | ant: tan, nat |
| bat | abt | abt: bat |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<vector<string>> groupAnagrams(vector<string>& strs) {
        unordered_map<string, vector<string>> groups;
        for (const string& word : strs) {
            string key = word;
            sort(key.begin(), key.end());
            groups[key].push_back(word);
        }
        vector<vector<string>> result;
        for (auto& entry : groups) result.push_back(move(entry.second));
        return result;
    }
};

// Groups may come in any order, so sort them before comparing.
vector<vector<string>> inOrder(vector<vector<string>> groups) {
    for (auto& group : groups) sort(group.begin(), group.end());
    sort(groups.begin(), groups.end());
    return groups;
}

int main() {
    Solution solution;
    vector<string> example = {"eat", "tea", "tan", "ate", "nat", "bat"};
    vector<vector<string>> expected = {{"ate", "eat", "tea"}, {"bat"}, {"nat", "tan"}};
    assert(inOrder(solution.groupAnagrams(example)) == expected);
    vector<string> empty = {""};
    assert(solution.groupAnagrams(empty) == vector<vector<string>>({{""}}));
    vector<string> repeats = {"a", "aa", "a"};  // same letter, different counts
    assert(inOrder(solution.groupAnagrams(repeats)) == vector<vector<string>>({{"a", "a"}, {"aa"}}));
    cout << "All tests passed\n";
}
```

**Complexity:** For n words of length at most L: O(n * L log L) time on average, for sorting and hashing each key. O(n * L) space.

**Follow-up:** "Avoid sorting each word." Use the 26 counts as the key (`countKey` in section 3). That is O(n * (L + 26)) time.

### P10. Longest Consecutive Sequence ([LeetCode 128](https://leetcode.com/problems/longest-consecutive-sequence/), Medium)

**Problem:** In an unsorted integer array, find the length of the longest run of values x, x + 1, x + 2 and so on. Their positions do not matter. The required time is O(n), and the array may be empty.

**Example:** `[100, 4, 200, 1, 3, 2]` gives `4`, for the values 1, 2, 3, 4.

**Pattern:** Hash map lookup

**How to recognize it:** The question is about values, not positions. "Is x + 1 present?" is an exact lookup. The O(n) demand rules out sorting.

**Brute force:** From each value, search the array for the next value again and again. That is up to n starts, n steps and n per search: O(n^3). Sorting first gives O(n log n).

**Key idea:** Put all values in a set. Start counting **only at the first value of a run**, which is an x where `x - 1` is missing. Then each run is walked once.

**Dry run:** on `[100, 4, 200, 1, 3, 2]`. The set has its own order, so this table follows the array.

| x | Is x - 1 present? | Walk | best |
|---|---|---|---|
| 100 | no | 100 | 1 |
| 4 | yes, skip | - | 1 |
| 200 | no | 200 | 1 |
| 1 | no | 1, 2, 3, 4 | 4 |
| 3 | yes, skip | - | 4 |
| 2 | yes, skip | - | 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int longestConsecutive(vector<int>& nums) {
        unordered_set<int> values(nums.begin(), nums.end());
        int best = 0;
        for (int start : values) {  // loop over the set: copies in nums would repeat walks
            if (values.count(start - 1)) continue;  // not the first value of its run
            int length = 1;
            while (values.count(start + length)) length++;
            best = max(best, length);
        }
        return best;
    }
};

int main() {
    Solution solution;
    vector<int> example = {100, 4, 200, 1, 3, 2}, empty;
    assert(solution.longestConsecutive(example) == 4);
    assert(solution.longestConsecutive(empty) == 0);
    vector<int> copies = {1, 0, 1, 2};
    assert(solution.longestConsecutive(copies) == 3);
    vector<int> negatives = {-1, 1, 0, 5};
    assert(solution.longestConsecutive(negatives) == 3);
    vector<int> limits = {1000000000, 999999999, -1000000000};
    assert(solution.longestConsecutive(limits) == 2);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time on average. The `while` is inside a `for`, but only run starts enter it, so all walks together visit each value at most once. O(n) space.

**Follow-up:** "Values arrive one at a time, and you need the answer after each." [Union-Find](../08-graphs/07-union-find.md) can join each new value with its two neighbors.

### P11. Valid Sudoku ([LeetCode 36](https://leetcode.com/problems/valid-sudoku/), Medium)

**Problem:** Given a partly filled 9 x 9 Sudoku board, check that no digit repeats in any row, column or 3 x 3 box. Empty cells hold `'.'`. You do not need to check that the puzzle can be solved.

**Example:** an `8` at cell (0, 0) and another at cell (2, 2) give `false`. Their rows and columns differ, but they share the top left box.

**Pattern:** Hash map lookup, Matrix traversal

**How to recognize it:** "No repeats" is "seen before". There are 27 groups (9 rows, 9 columns, 9 boxes), and each needs its own memory.

**Key idea:** Visit each cell once and ask three questions. The box of cell (row, column) is `(row / 3) * 3 + column / 3`.

```text
              columns 0-2   columns 3-5   columns 6-8
rows 0-2           0             1             2
rows 3-5           3             4             5
rows 6-8           6             7             8
```

For cell (4, 7): `(4 / 3) * 3 + 7 / 3 = 3 + 2 = 5`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool isValidSudoku(vector<vector<char>>& board) {
        bool inRow[9][9] = {}, inColumn[9][9] = {}, inBox[9][9] = {};  // [group][digit]
        for (int row = 0; row < 9; row++) {
            for (int column = 0; column < 9; column++) {
                if (board[row][column] == '.') continue;
                int digit = board[row][column] - '1';  // '1'..'9' become 0..8
                int box = (row / 3) * 3 + column / 3;
                if (inRow[row][digit] || inColumn[column][digit] || inBox[box][digit]) return false;
                inRow[row][digit] = inColumn[column][digit] = inBox[box][digit] = true;
            }
        }
        return true;
    }
};

bool check(const vector<tuple<int, int, char>>& filled) {  // an empty board plus some cells
    vector<vector<char>> board(9, vector<char>(9, '.'));
    for (auto [row, column, digit] : filled) board[row][column] = digit;
    return Solution().isValidSudoku(board);
}

int main() {
    assert(!check({{0, 0, '8'}, {2, 2, '8'}}));  // same box
    assert(check({}));
    assert(!check({{4, 1, '7'}, {4, 7, '7'}}));  // same row
    assert(!check({{1, 3, '2'}, {8, 3, '2'}}));  // same column
    assert(check({{0, 0, '5'}, {3, 3, '5'}}));   // no shared group
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time and space, because the board always has 81 cells. For an n x n board it is O(n^2).

**Follow-up:** "Now solve the puzzle." That needs [constraint search with backtracking](../06-recursion-backtracking-greedy/04-backtracking-constraint-search.md), and these three tables tell you which digits are still allowed.

### P12. 4Sum II ([LeetCode 454](https://leetcode.com/problems/4sum-ii/), Medium)

**Problem:** Given four integer arrays of the same length n, count the index tuples (i, j, k, l) with `nums1[i] + nums2[j] + nums3[k] + nums4[l] == 0`. Here n is at most 200, and no value is larger than 2^28 in size.

**Example:** `[1, 2]`, `[-2, -1]`, `[-1, 2]`, `[0, 2]` give `2`: `1 - 2 - 1 + 2` and `2 - 1 - 1 + 0`.

**Pattern:** Frequency counting, Meet in the middle

**How to recognize it:** Four separate lists, one pick from each, an exact sum, and only a **count**. Split the equation into two halves.

**Brute force:** Four nested loops, O(n^4). For n = 200 that is 1.6 billion tuples.

**Key idea:** Rewrite it as `a + b = -(c + d)`. Count every sum `a + b` in a map. Then, for each pair (c, d), add the count of `-(c + d)`. This idea of solving two halves and joining them is [meet in the middle](../06-recursion-backtracking-greedy/08-meet-in-the-middle.md).

**Dry run:** on the example. The sums `a + b` are -1, 0, 0, 1, so the map is `{-1: 1, 0: 2, 1: 1}`.

| c, d | Need -(c + d) | Count in map | Total |
|---|---|---|---|
| -1, 0 | 1 | 1 | 1 |
| -1, 2 | -1 | 1 | 2 |
| 2, 0 | -2 | 0 | 2 |
| 2, 2 | -4 | 0 | 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int fourSumCount(vector<int>& nums1, vector<int>& nums2, vector<int>& nums3, vector<int>& nums4) {
        unordered_map<int, int> pairSums;  // a + b -> number of (i, j) pairs
        for (int a : nums1)
            for (int b : nums2) pairSums[a + b]++;  // values are within 2^28, so no overflow
        int tuples = 0;  // at most 200^4 = 1.6 billion, which still fits in int
        for (int c : nums3) {
            for (int d : nums4) {
                auto found = pairSums.find(-(c + d));  // find() does not insert misses
                if (found != pairSums.end()) tuples += found->second;
            }
        }
        return tuples;
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 2}, b = {-2, -1}, c = {-1, 2}, d = {0, 2};
    assert(solution.fourSumCount(a, b, c, d) == 2);
    vector<int> zero = {0}, one = {1}, zeros = {0, 0, 0};
    assert(solution.fourSumCount(zero, zero, zero, zero) == 1);
    assert(solution.fourSumCount(one, one, one, one) == 0);
    assert(solution.fourSumCount(zeros, zeros, zeros, zeros) == 81);  // 3^4 index tuples
    vector<int> high = {268435456}, low = {-268435456};               // 2^28
    assert(solution.fourSumCount(high, high, low, low) == 1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time on average, for two double loops. O(n^2) space for the pair sums.

**Follow-up:** "Why not split three and one?" Then the map holds n^3 sums, which costs more.

### P13. Brick Wall ([LeetCode 554](https://leetcode.com/problems/brick-wall/), Medium)

**Problem:** Each row of a wall is a list of brick widths, and all rows have the same total width. A vertical line goes from top to bottom, not along either outer side. Find the fewest bricks it must cross. A line through a gap between two bricks crosses nothing in that row.

**Example:** `[[1, 2, 1], [3, 1], [1, 3]]` gives `1`.

```text
position  0   1   2   3   4
row 0     |---|-------|---|     bricks 1, 2, 1
row 1     |-----------|---|     bricks 3, 1
row 2     |---|-----------|     bricks 1, 3
```

A line at position 1 or 3 passes through two gaps, so it crosses one brick.

**Pattern:** Frequency counting, Prefix sum

**How to recognize it:** Crossing the fewest bricks means passing the **most gaps**. A gap is a position, and you want the most frequent one.

**Brute force:** Try every position from 1 to width - 1 and walk every row. The width can be in the billions, so this is far too slow.

**Key idea:** A gap's position is the sum of the widths to its left. Count how many rows have a gap at each position. The answer is `rows - highest count`.

**Dry run:** on the example.

| Row | Gap positions | Counts after the row |
|---|---|---|
| 0 | 1, 3 | {1: 1, 3: 1} |
| 1 | 3 | {1: 1, 3: 2} |
| 2 | 1 | {1: 2, 3: 2} |

The highest count is 2, so the answer is 3 - 2 = 1.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int leastBricks(vector<vector<int>>& wall) {
        unordered_map<long long, int> rowsWithGap;  // gap position -> number of rows
        int mostGaps = 0;
        for (const vector<int>& row : wall) {
            long long position = 0;  // widths are large, so the sum needs long long
            // Stop before the last brick: its right end is the outer side of the wall.
            for (int i = 0; i + 1 < (int)row.size(); i++) {
                position += row[i];
                mostGaps = max(mostGaps, ++rowsWithGap[position]);
            }
        }
        return (int)wall.size() - mostGaps;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> example = {{1, 2, 1}, {3, 1}, {1, 3}};
    assert(solution.leastBricks(example) == 1);
    vector<vector<int>> solid = {{1}, {1}, {1}};  // no gaps at all
    assert(solution.leastBricks(solid) == 3);
    vector<vector<int>> wide = {{2147483647, 2147483647, 1}, {2147483647, 2147483647, 1}};
    assert(solution.leastBricks(wide) == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** For B bricks in total and n rows: O(n + B) time on average, with one map update for each gap. O(B) space.

### P14. Group Shifted Strings ([LeetCode 249](https://leetcode.com/problems/group-shifted-strings/), Medium, Premium)

**Problem:** Shifting a string moves every letter the same number of steps in the alphabet, and `z` wraps to `a`. Group the strings that can be shifted into each other. They use lowercase letters and are not empty.

**Example:** `["abc", "bcd", "acef", "xyz", "az", "ba", "a", "z"]` gives `["abc", "bcd", "xyz"]`, `["acef"]`, `["az", "ba"]` and `["a", "z"]`.

**Pattern:** Group by key

**How to recognize it:** P9 with a different "same". You need a key that shifting cannot change.

**Brute force:** For each pair of strings, try all 26 shifts. O(26 * n^2 * L) time for n strings of length at most L.

**Key idea:** Shifting moves two neighbor letters equally, so the **gap** between them, mod 26, stays the same. The list of gaps is the key. In the other direction, if two strings have equal gaps, shift one until the first letters match. Then every next letter matches too.

For `"az"` the gap is 25. For `"ba"` it is `a - b = -1`, and `(-1 + 26) % 26 = 25`. So they share a group. In C++, `-1 % 26` is `-1`, which is why you add 26 first.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<vector<string>> groupStrings(vector<string>& strings) {
        unordered_map<string, vector<string>> groups;
        for (const string& word : strings) {
            string key;  // one character for each gap, so no separator is needed
            for (int i = 1; i < (int)word.size(); i++) {
                int gap = (word[i] - word[i - 1] + 26) % 26;
                key += (char)('a' + gap);
            }
            groups[key].push_back(word);
        }
        vector<vector<string>> result;
        for (auto& entry : groups) result.push_back(move(entry.second));
        return result;
    }
};

vector<vector<string>> inOrder(vector<vector<string>> groups) {
    for (auto& group : groups) sort(group.begin(), group.end());
    sort(groups.begin(), groups.end());
    return groups;
}

int main() {
    Solution solution;
    vector<string> example = {"abc", "bcd", "acef", "xyz", "az", "ba", "a", "z"};
    vector<vector<string>> expected = {{"a", "z"}, {"abc", "bcd", "xyz"}, {"acef"}, {"az", "ba"}};
    assert(inOrder(solution.groupStrings(example)) == expected);
    vector<string> single = {"q"};
    assert(solution.groupStrings(single).size() == 1);
    vector<string> wrap = {"za", "ab", "ac"};  // "za" shifts to "ab" across the end
    assert(inOrder(solution.groupStrings(wrap)) == vector<vector<string>>({{"ab", "za"}, {"ac"}}));
    cout << "All tests passed\n";
}
```

**Complexity:** For S characters in all strings together: O(S) time on average and O(S) space.

### P15. Encode and Decode Strings ([LeetCode 271](https://leetcode.com/problems/encode-and-decode-strings/), Medium, Premium)

**Problem:** Turn a list of strings into one string, and turn it back. The strings may be empty and may hold any of the 256 character values.

**Example:** `["ab", "", "3#x"]` can be encoded as `"2#ab0#3#3#x"`. Decoding it gives the three strings again.

**Pattern:** String parsing

**How to recognize it:** "Any character" means **no separator is safe**. This is the same trap as an ambiguous hash key.

**Brute force:** Join with a comma. It is fast but wrong: `["a,b"]` and `["a", "b"]` give the same text.

**Key idea:** Write each string as **its length, then `#`, then its characters**. The decoder reads the digits up to `#`. Then it takes exactly that many characters without looking at them. So a `#` or a digit inside the data cannot confuse it.

**Dry run:** decoding `"2#ab0#3#3#x"`, which has 11 characters.

| Start | First `#` from there | Length read | String taken | Next start |
|---|---|---|---|---|
| 0 | 1 | 2 | `"ab"` | 4 |
| 4 | 5 | 0 | `""` | 6 |
| 6 | 7 | 3 | `"3#x"` | 11, the end |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Codec {
public:
    string encode(vector<string>& strs) {
        string message;
        for (const string& text : strs) {
            message += to_string(text.size());
            message += '#';
            message += text;
        }
        return message;
    }

    vector<string> decode(string s) {  // s must come from encode()
        vector<string> strs;
        size_t start = 0;
        while (start < s.size()) {
            size_t mark = s.find('#', start);  // before it there are only digits
            size_t length = stoul(s.substr(start, mark - start));
            strs.push_back(s.substr(mark + 1, length));  // taken without reading it
            start = mark + 1 + length;
        }
        return strs;
    }
};

int main() {
    Codec codec;
    vector<string> example = {"ab", "", "3#x"};
    assert(codec.encode(example) == "2#ab0#3#3#x");
    assert(codec.decode("2#ab0#3#3#x") == example);
    vector<string> none, oneEmpty = {""};  // these two must stay different
    assert(codec.decode(codec.encode(none)) == none);
    assert(codec.decode(codec.encode(oneEmpty)) == oneEmpty);
    vector<string> tricky = {"###", "12#", string("a\0b", 3), "a,b", string(200, 'z')};
    assert(codec.decode(codec.encode(tricky)) == tricky);
    cout << "All tests passed\n";
}
```

**Complexity:** For a message of N characters: O(N) time for each direction and O(N) space.

### P16. Minimum Deletions to Make Character Frequencies Unique ([LeetCode 1647](https://leetcode.com/problems/minimum-deletions-to-make-character-frequencies-unique/), Medium)

**Problem:** Delete the fewest characters from a lowercase string so that no two different letters have the same frequency. Letters with frequency 0 do not count.

**Example:** `"aaabbbcc"` gives `2`. The counts are a: 3, b: 3, c: 2. One way is to reach 3, 2, 1.

**Pattern:** Frequency counting, Greedy

**How to recognize it:** The rule is about the **frequencies**, not the letters. "No two share a frequency" asks how many keys sit at each count: frequency of frequencies.

**Brute force:** Try every new count, from 0 up to the old one, for each of the 26 letters. The choices multiply across letters, so there are far too many.

**Key idea:** Handle the counts from high to low. If k letters sit at count f, only one may stay. Each of the other k - 1 needs at least one deletion, because counts can only go down. They are equal, so it does not matter which one stays. Move the k - 1 down to f - 1 and pay k - 1. You never pay more than you are forced to.

**Dry run:** on `"aaabbbcc"`. At the start, two letters have count 3 and one has count 2.

| f | Letters at f | Move down | Total deletions | Letters at f - 1 after |
|---|---|---|---|---|
| 8 to 4 | 0 | 0 | 0 | - |
| 3 | 2 | 1 | 1 | 2 |
| 2 | 2 | 1 | 2 | 1 |
| 1 | 1 | 0 | 2 | - |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minDeletions(string s) {
        array<int, 26> copies{};
        for (char c : s) copies[c - 'a']++;
        vector<int> lettersWith(s.size() + 1, 0);  // frequency -> how many letters have it
        for (int count : copies)
            if (count > 0) lettersWith[count]++;
        int deletions = 0;
        for (int f = (int)s.size(); f > 0; f--) {  // count 0 may be shared, so stop at 1
            if (lettersWith[f] > 1) {
                int extra = lettersWith[f] - 1;  // one letter may stay at f
                deletions += extra;
                lettersWith[f - 1] += extra;
            }
        }
        return deletions;
    }
};

int main() {
    Solution solution;
    assert(solution.minDeletions("aaabbbcc") == 2);
    assert(solution.minDeletions("aab") == 0);
    assert(solution.minDeletions("a") == 0);
    assert(solution.minDeletions("ceabaacb") == 2);
    assert(solution.minDeletions("abc") == 2);     // two letters are removed completely
    assert(solution.minDeletions("aabbcc") == 3);  // 2, 2, 2 becomes 2, 1, 0
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time: one pass to count, then one step for each possible frequency. O(n) space for `lettersWith`.

### P17. Maximum Equal Frequency ([LeetCode 1224](https://leetcode.com/problems/maximum-equal-frequency/), Hard)

**Problem:** A **prefix** is the first L elements of an array. Find the largest L for which you can delete **exactly one** element of the prefix, so that all values still left appear the same number of times. The array has 2 to 100,000 elements, and each value is from 1 to 100,000.

**Example:** `[2, 2, 1, 1, 5, 3, 3, 5]` gives `7`. In the first 7 elements, delete the 5. Then 2, 1 and 3 each appear twice.

**Pattern:** Frequency counting

**How to recognize it:** "Appear the same number of times" talks only about the counts, not about which value has which count. "Longest prefix" means that you must test again after each new element. So keep the two maps of section 6 and update them one element at a time.

**Brute force:** For each prefix, try deleting each of its elements, and count the rest again. That is O(n^3) time on average with a count map, and O(n) space. With n = 100,000 it is far too slow.

**Key idea:** Let `d` be the number of different values in the prefix, and `mx` the highest count. Let `valuesWith[c]` be the number of values that appear exactly c times. This is the second map of section 6. A prefix works exactly when its counts have one of three shapes:

| Shape | Example counts | Delete one copy of | Test |
|---|---|---|---|
| 1. every value appears once | 1, 1, 1 | any value | `mx == 1` |
| 2. one value appears `mx` times, all others `mx - 1` times | 3, 2, 2 | the top value | `valuesWith[mx] == 1` and `valuesWith[mx - 1] == d - 1` |
| 3. one value appears once, all others `mx` times | 3, 3, 1 | that single value | `valuesWith[1] == 1` and `valuesWith[mx] == d - 1` |

Each shape works, because the deletion leaves equal counts. Why is there no other shape? Suppose deleting one copy of v works, and call the common count afterwards t. If v is still there, it had t + 1 copies and the others have t: shape 2. If v is gone, it had 1 copy and the others have t: shape 3, or shape 1 when t is 1. If nothing at all is left, the prefix was one element: shape 1.

**Dry run:** on the example.

| L | Added | `valuesWith` after | d | mx | Shape that fits | best |
|---|---|---|---|---|---|---|
| 1 | 2 | {1: 1} | 1 | 1 | 1 and 2 | 1 |
| 2 | 2 | {2: 1} | 1 | 2 | 2 | 2 |
| 3 | 1 | {1: 1, 2: 1} | 2 | 2 | 2 and 3 | 3 |
| 4 | 1 | {2: 2} | 2 | 2 | none | 3 |
| 5 | 5 | {1: 1, 2: 2} | 3 | 2 | 3 | 5 |
| 6 | 3 | {1: 2, 2: 2} | 4 | 2 | none | 5 |
| 7 | 3 | {1: 1, 2: 3} | 4 | 2 | 3 | 7 |
| 8 | 5 | {2: 4} | 4 | 2 | none | 7 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxEqualFreq(vector<int>& nums) {
        int n = nums.size();
        vector<int> copiesOf(100001, 0);   // value -> its count
        vector<int> valuesWith(n + 1, 0);  // count -> how many values have it
        int distinct = 0, mx = 0, best = 0;
        for (int length = 1; length <= n; length++) {
            int& copies = copiesOf[nums[length - 1]];
            if (copies == 0) distinct++;
            else valuesWith[copies]--;  // the value leaves its old group
            valuesWith[++copies]++;
            mx = max(mx, copies);  // counts only grow here, so mx never goes down
            bool allOnce = mx == 1;
            bool oneOnTop = valuesWith[mx] == 1 && valuesWith[mx - 1] == distinct - 1;
            bool oneSingle = valuesWith[1] == 1 && valuesWith[mx] == distinct - 1;
            // No break on failure: a longer prefix can work again.
            if (allOnce || oneOnTop || oneSingle) best = length;
        }
        return best;
    }
};

int main() {
    Solution solution;
    vector<int> example = {2, 2, 1, 1, 5, 3, 3, 5};
    assert(solution.maxEqualFreq(example) == 7);
    vector<int> pair = {1, 1}, distinct = {4, 7, 9, 2};
    assert(solution.maxEqualFreq(pair) == 2);
    assert(solution.maxEqualFreq(distinct) == 4);
    vector<int> gone = {3, 3, 3, 7};  // deleting the 7 removes a whole value
    assert(solution.maxEqualFreq(gone) == 4);
    vector<int> shorter = {1, 1, 1, 2, 2, 2};  // counts 3, 3 fail, but 3, 2 works
    assert(solution.maxEqualFreq(shorter) == 5);
    vector<int> large(100000, 100000);
    assert(solution.maxEqualFreq(large) == 100000);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + V) time, where V = 100,000 is the largest value: O(V) to create the array, then constant work for each prefix. O(n + V) space.

**Follow-up:** "Elements can also leave, as in a sliding window. How do you keep `mx`?" A removal lowers one count by 1. If that empties group `mx`, the value that left it is now in group `mx - 1`, so `mx` drops by exactly 1.

### P18. Maximum Number of Ways to Partition an Array ([LeetCode 2025](https://leetcode.com/problems/maximum-number-of-ways-to-partition-an-array/), Hard)

**Problem:** A **pivot** p, with 1 <= p < n, splits an array into its first p elements and the rest. It is valid when both parts have the same sum. You may change at most one element to the value k. Return the largest possible number of valid pivots. Here n is from 2 to 100,000, and k and all elements are from -100,000 to 100,000.

**Example:** `nums = [0, -1, 2, 0, 0]`, `k = 1` gives `3`. Without a change, no pivot is valid. Change the 2 to 1: in `[0, -1, 1, 0, 0]`, the pivots 1, 3 and 4 are valid.

**Pattern:** Prefix sum with hash map

**How to recognize it:** "Both parts have the same sum" is about prefix sums (sums from the start of the array). "Change at most one element to k" gives only n + 1 choices, but testing all pivots again for each choice is too slow. One change shifts the sum of one side by the same amount for many pivots. So you can ask a map how many pivots become valid after that shift. As in section 5, separate what depends on the pivot from what depends on the changed index.

**Brute force:** Try no change and each of the n changes. For each, walk the array and count the valid pivots. O(n^2) time and O(1) extra space, which is about 10 billion steps for n = 100,000.

**Key idea:** The **balance** of a pivot is its left sum minus its right sum. It equals `2 * prefix - total`, where `prefix` is the left sum and `total` is the sum of the whole array. A pivot is valid when its balance is 0. Now change `nums[i]` and let `d = k - nums[i]`:

| Pivot | Element i is in the | New balance | So it is valid when the old balance is |
|---|---|---|---|
| p <= i | right part | old - d | d |
| p > i | left part | old + d | -d |

So keep two maps from a balance to a number of pivots: `before` for p <= i and `after` for p > i. The change at i gives `before[d] + after[-d]` valid pivots. At i = 0 every pivot is in `after`. Each later step moves one pivot, p = i, into `before`.

**Dry run:** on the example. The total is 1, and pivots 1 to 4 have balances -1, -3, 1, 1. No balance is 0, so `best` starts at 0.

| i | nums[i] | d | `before` | `after` | before[d] + after[-d] | best |
|---|---|---|---|---|---|---|
| 0 | 0 | 1 | {} | {-3: 1, -1: 1, 1: 2} | 0 + 1 = 1 | 1 |
| 1 | -1 | 2 | {-1: 1} | {-3: 1, 1: 2} | 0 + 0 = 0 | 1 |
| 2 | 2 | -1 | {-3: 1, -1: 1} | {1: 2} | 1 + 2 = 3 | 3 |
| 3 | 0 | 1 | {-3: 1, -1: 1, 1: 1} | {1: 1} | 1 + 0 = 1 | 3 |
| 4 | 0 | 1 | {-3: 1, -1: 1, 1: 2} | {} | 2 + 0 = 2 | 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct SeededHash {  // splitmix64 mixing with a seed chosen at run time
    size_t operator()(long long key) const {
        static const uint64_t seed = chrono::steady_clock::now().time_since_epoch().count();
        uint64_t x = (uint64_t)key + seed + 0x9e3779b97f4a7c15ULL;
        x = (x ^ (x >> 30)) * 0xbf58476d1ce4e5b9ULL;
        x = (x ^ (x >> 27)) * 0x94d049bb133111ebULL;
        return x ^ (x >> 31);
    }
};

class Solution {
public:
    int waysToPartition(vector<int>& nums, int k) {
        int n = nums.size();
        long long total = accumulate(nums.begin(), nums.end(), 0LL);  // up to 10^10
        vector<long long> balance(n);  // balance[p] for the pivots p = 1..n-1
        unordered_map<long long, int, SeededHash> before, after;  // balance -> number of pivots
        long long prefix = 0;
        for (int p = 1; p < n; p++) {
            prefix += nums[p - 1];
            balance[p] = 2 * prefix - total;  // no division, so odd totals need no special case
            after[balance[p]]++;
        }
        auto countIn = [](const auto& pivots, long long key) {
            auto found = pivots.find(key);
            return found == pivots.end() ? 0 : found->second;
        };
        int best = countIn(after, 0);  // change nothing
        for (int i = 0; i < n; i++) {
            if (i > 0) {  // element i is now to the right of pivot i
                before[balance[i]]++;
                after[balance[i]]--;
            }
            long long d = k - nums[i];
            best = max(best, countIn(before, d) + countIn(after, -d));
        }
        return best;
    }
};

int main() {
    Solution solution;
    vector<int> example = {0, -1, 2, 0, 0}, odd = {2, -1, 2};
    assert(solution.waysToPartition(example, 1) == 3);
    assert(solution.waysToPartition(odd, 3) == 1);
    vector<int> zeros = {0, 0, 0};  // keeping the array is best
    assert(solution.waysToPartition(zeros, 1) == 2);
    vector<int> two = {1, 2};
    assert(solution.waysToPartition(two, 1) == 1);
    assert(solution.waysToPartition(two, 5) == 0);
    // Changing index 49999 or 50000 makes both pivot 49999 and pivot 50001 valid.
    vector<int> large(100000, 100000);
    assert(solution.waysToPartition(large, -100000) == 2);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time on average: one pass builds the balances, and one pass does a few map operations for each index. O(n) space. The seeded hash matters: with the default integer hash, an input within the limits can put most balances in one bucket and make this O(n^2) ([anti-hash attacks](03-hash-tables-from-zero.md)).

**Edge cases:** a total that does not fit in `int`; keeping the array unchanged; many pivots with the same balance, so you need counts and not a set.

**Follow-up:** "What if all elements and k are positive?" After any change the prefix sums still strictly increase, so at most one pivot is valid. The answer is 0 or 1, and binary search on the old prefix sums can replace the maps, in O(n log n) time.

## Common pitfalls

1. **Checking with `[]`.** `if (m[key] > 0)` inserts `key` when it is missing, so the map grows and its size is wrong. Use `m.count(key)` or `m.find(key)`.
2. **Adding before asking.** In Two Sum or any pair count, the current item can then match itself. Ask first, then add.
3. **One map for a one-to-one rule.** It accepts `"badc"` and `"baba"`. Check both directions.
4. **An ambiguous key.** Joining numbers without a separator makes `[1, 11]` equal to `[11, 1]`. Add a separator, or a length.
5. **A pair count in `int`.** 100,000 equal values form about 5 billion pairs. Use `long long`.
6. **A negative remainder.** In C++, `-2 % 5` is `-2`. Use `(x % k + k) % k` so that, for k = 5, `-2` and `3` get the same key.
7. **Relying on the order of an unordered container.** The order is not insertion order and not sorted order. If the output needs an order, sort it, or keep a separate `vector`.

## Practice list

- [ ] [First Unique Character in a String](https://leetcode.com/problems/first-unique-character-in-a-string/) (LeetCode 387, Easy): count first, then scan again.
- [ ] [Number of Good Pairs](https://leetcode.com/problems/number-of-good-pairs/) (LeetCode 1512, Easy): the one-pass pair count.
- [ ] [Unique Number of Occurrences](https://leetcode.com/problems/unique-number-of-occurrences/) (LeetCode 1207, Easy): frequency of frequencies.
- [ ] [Number of Equivalent Domino Pairs](https://leetcode.com/problems/number-of-equivalent-domino-pairs/) (LeetCode 1128, Easy): the key is (smaller, larger).
- [ ] [Find and Replace Pattern](https://leetcode.com/problems/find-and-replace-pattern/) (LeetCode 890, Medium): compare shape keys.
- [ ] [Equal Row and Column Pairs](https://leetcode.com/problems/equal-row-and-column-pairs/) (LeetCode 2352, Medium): use a whole row as a key.
- [ ] [Pairs of Songs With Total Durations Divisible by 60](https://leetcode.com/problems/pairs-of-songs-with-total-durations-divisible-by-60/) (LeetCode 1010, Medium): count remainders.
- [ ] [Count Number of Bad Pairs](https://leetcode.com/problems/count-number-of-bad-pairs/) (LeetCode 2364, Medium): count the good pairs by `nums[i] - i`, then subtract.
- [ ] [Detect Squares](https://leetcode.com/problems/detect-squares/) (LeetCode 2013, Medium): count points, then try each diagonal corner.
- [ ] [Contains Duplicate III](https://leetcode.com/problems/contains-duplicate-iii/) (LeetCode 220, Hard): "close in value" needs an ordered set or buckets.
- [ ] [Substring with Concatenation of All Words](https://leetcode.com/problems/substring-with-concatenation-of-all-words/) (LeetCode 30, Hard): a window that moves one word at a time, with word counts.
- [ ] [Max Points on a Line](https://leetcode.com/problems/max-points-on-a-line/) (LeetCode 149, Hard): fix one point and group the others by direction key.

## Interview questions

<details>
<summary><strong>Q1. Why do you say a hash map lookup is O(1) "on average"?</strong></summary>

Different keys can land in the same bucket, which is one slot of the table. A good hash function spreads the keys, so each bucket stays short on average. In the worst case all n keys share a bucket, and one lookup is O(n). If that is a risk, I can use a `map`, which guarantees O(log n) comparisons.

</details>

<details>
<summary><strong>Q2. When would you sort instead of using a hash map?</strong></summary>

When memory matters and I may reorder the input, or when the input is already sorted. Sorting also helps when the question needs neighbors, such as the closest value. It costs O(n log n) time, against O(n) on average for hashing.

</details>

<details>
<summary><strong>Q3. In a one-pass pair count, why do you look up before you insert?</strong></summary>

So that the current item is compared only with earlier items. That counts every pair i < j exactly once, at step j. If I insert first, an item can pair with itself, for example when the target is twice its value.

</details>

<details>
<summary><strong>Q4. How do you choose the key when you group items?</strong></summary>

I ask what changes are allowed between two items of one group, and I look for a form that those changes cannot affect. Then I check both directions: items of one group always get equal keys, and items of different groups never do. For anagrams the sorted word passes both checks.

</details>
