# Transform the Input

> **Level:** Intermediate · **Priority:** T2 · **Time:** 210 min · **Read first:** [Prefix sums](06-prefix-sums.md), [Hash tables from zero](../02-arrays-strings-hashing/03-hash-tables-from-zero.md) · **Next:** [Left and right scans](22-left-and-right-scans.md)

Some problems look new and hard, but one small rewrite turns them into a problem you already know. This chapter teaches six kinds of rewrite and the clues that tell you which one to try.

## Quick revision

- **A transformation** changes the form of a problem and keeps the answer. After it, you use a known tool.
- **Reverse the process:** work from the end to the start. Use it when backward moves are **forced** (only one makes sense).
- **Reverse deletions:** read removals backwards and they become insertions. Blocks only merge and the maximum only grows.
- **Count the complement:** `wanted = total - unwanted`. Try it for "not", "at least one" and "different".
- **Remove from both ends** is the same as **keep one middle piece**.
- **Separate the variables:** rewrite `condition(i, j)` as `f(i) == g(j)`. Then scan once with a hash map.
- `j - i == a[j] - a[i]` becomes `a[i] - i == a[j] - j`.
- **+1 and -1:** "as many X as Y" means "the sum is 0". "More X than Y" means "the sum is positive".
- **Absolute values in a maximum:** `|p| = max(p, -p)`. Try every sign, then each sign choice needs only a max and a min.
- This sign trick does **not** work for a minimum.
- **Coordinate compression:** sort the distinct values and replace each value with its position (its rank).
- Ranks keep `<`, `==` and `>`. They **lose distances**. If lengths matter, weigh each gap by `xs[i+1] - xs[i]`.
- **Gathering 1s by adjacent swaps:** number the 1s from 0. With `q[j]` = (position of 1 number `j`) - `j`, each group of k neighbors in `q` must meet at one point: its median.
- Count pairs in `long long`. With n = 100,000 there are about 5 billion pairs.

## How to recognize it

Ask these four questions. If all four answers are yes, transform first and solve second.

1. Is the direct solution too slow, or does it have too many choices?
2. Can you rewrite the condition, the order of events or the set you count, **without changing the answer**?
3. Does the new form match a tool you know, such as a hash map, prefix sums, a max and min, or sorting?
4. Can you turn the new result back into the answer that was asked?

| Words or shapes in the problem | What to try |
|---|---|
| "turn start into target", and going forward each state has several moves | Reverse: walk from the target back to the start |
| "elements are removed one by one, report after each removal" | Reverse: add them back in the opposite order |
| "count pairs that are **not** ...", "bad pairs", "**at least one**" | Complement: total minus the easy count |
| "remove from the left end or the right end" | Complement: choose the middle piece that stays |
| A condition that mixes `i` and `j`, such as `j - i != nums[j] - nums[i]` | Separate the variables |
| `nums[i] + rev(nums[j]) == nums[j] + rev(nums[i])`, where `rev` reverses the digits | Separate the variables |
| "equal number of 0s and 1s", "more vowels than consonants", "majority" | Map to +1 and -1, then use prefix sums |
| "average at least t" | Subtract t from every element, then ask for "sum at least 0" |
| "median equals k", all values distinct | Bigger than k is +1, smaller is -1 |
| "**maximize** `\|a[i] - a[j]\| + \|b[i] - b[j]\| + ...`" | Try every sign |
| "largest Manhattan distance" | Use `x + y` and `x - y` |
| "values up to 10^9" but only 10^5 of them, and you need an array indexed by value | Coordinate compression |
| "only the relative order matters", "replace each element by its rank" | Ranks |
| "minimum **adjacent swaps** until k ones are consecutive" | Separate: position minus order number, then the median |
| "increase all elements except one" | Look at it relatively: it is the same as decreasing that one element |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Several useful moves both forward and backward, and you need the fewest | [BFS shortest path patterns](../08-graphs/04-bfs-shortest-path-patterns.md) | Reversing does not remove the choice. You must search. |
| **Minimize** the sum of `\|a[i] - x\|` over a free value x | The median, in [quick sort and quickselect](../04-sorting-searching/03-quick-sort-and-quickselect.md) | The sign trick only turns a maximum into easier maxima. |
| **Minimum** of `\|a[i] - a[j]\|` over all pairs | Sort and compare neighbors, or an [ordered set](19-ordered-set-patterns.md) | The closest pair is not found from the global max and min. |
| "count pairs with `gcd(a[i], a[j]) > 1`" | Number theory, as in [GCD counting](../11-math-geometry-games/11-gcd-counting-and-mobius.md) | One key per element is not enough. A pair can share several divisors, so simple key counting counts it more than once. |
| "maximize `a[i] XOR a[j]`" | A [bitwise trie](../07-trees/13-trie.md) | XOR combines the numbers bit by bit. You cannot split it into one score for `i` plus one score for `j`. |
| Values are already small, such as at most 10^5 | A plain array indexed by value | Compression adds work and gains nothing. |
| Each query must be answered before you may see the next one | A structure that works online, such as an [ordered set](19-ordered-set-patterns.md) | You cannot reorder the queries or collect all values first. |
| The **sum** of some value over all subarrays or subsequences | [Contribution technique](18-contribution-technique.md) | There is no condition to rewrite. You ask how much each element adds to the total. |

## 1. The idea in plain English

A hall has 100 seats and almost all of them are taken. You want the number of people. You do not count people. You count the 3 empty seats and answer 97. The question stayed the same. Only the thing you counted changed.

Here is a tiny problem: **in `[1, 1, 2, 3]`, how many pairs hold two different values?**

```text
before:  count different pairs     (1,2) (1,3) (1,2) (1,3) (2,3)     = 5
after:   all pairs - equal pairs   4 * 3 / 2  -  1                   = 5
```

Equal pairs are easy to count with a frequency table (how many times each value appears). Different pairs then come for free.

Every transformation has the same three steps:

```mermaid
flowchart LR
    A["Hard question"] -->|"rewrite"| B["Known question"]
    B -->|"solve"| C["Result"]
    C -->|"map back"| D["Answer"]
```

| Trick | Hard form | Easy form |
|---|---|---|
| Reverse the process | Many choices, or things disappear | One forced path, or things appear |
| Count the complement | Count the good ones | Count the bad ones and subtract |
| Separate the variables | Check every pair | Look up a key |
| +1 and -1 | Compare two counts | Look at one sum |
| Try each sign | Absolute values | Max and min |
| Ranks and compression | Huge values | Indexes from 0 to n - 1 |

## 2. Reverse the process

### 2.1 Backward moves are forced

Say one move turns a number `x` into `2x` or `2x + 1`, and you start at 1. Can you reach 13?

```text
before (forward):  1 -> 2 or 3 -> 4, 5, 6 or 7 -> 8 values -> ...    the choices double
after (backward):  13 -> 6 -> 3 -> 1                                 divide by 2, round down
```

Backward there is nothing to choose, because each number above 1 came from exactly one number. Problems [P3](#p3-broken-calculator-leetcode-991-medium) and [P5](#p5-reaching-points-leetcode-780-hard) work this way.

### 2.2 Deletions become insertions

Cells 0 to 4 are all filled. You empty them in the order `1, 3, 2, 0, 4`. After each removal, report the length of the longest block of filled cells.

Forward is awkward: a removal splits a block, so the longest length can fall, and you must then find the next longest among all blocks. Backward, you start with an empty row and **fill** cells. Blocks only grow and merge, so one variable `best` is enough.

`answer[k]` is the answer after removal number k, counting from 0. Going backward, record it **before** you put cell `order[k]` back.

| k | Record `answer[k]` | Then fill cell | Row after filling (`#` is filled) | best |
|---|---|---|---|---|
| 4 | 0 | 4 | `. . . . #` | 1 |
| 3 | 1 | 0 | `# . . . #` | 1 |
| 2 | 1 | 2 | `# . # . #` | 1 |
| 1 | 1 | 3 | `# . # # #` | 3 |
| 0 | 3 | 1 | `# # # # #` | 5 |

The answers in forward order are `[3, 1, 1, 1, 0]`.

To merge blocks, store each block's length at its **two end cells**. A newly filled cell reads the length ending on its left and the length starting on its right. It only touches ends, so old numbers inside a block do no harm.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// order must contain every position 0..n-1 exactly once.
vector<int> longestBlockAfterEachRemoval(const vector<int>& order) {
    int n = order.size();
    vector<int> len(n + 2, 0);  // one empty cell of padding on each side
    vector<int> answer(n, 0);
    int best = 0;
    for (int k = n - 1; k >= 0; k--) {
        answer[k] = best;  // right now exactly order[0..k] are missing
        int p = order[k] + 1;
        int left = len[p - 1], right = len[p + 1];
        int total = left + 1 + right;
        len[p - left] = total;   // new left end of the merged block
        len[p + right] = total;  // new right end
        best = max(best, total);
    }
    return answer;
}

int main() {
    assert(longestBlockAfterEachRemoval({1, 3, 2, 0, 4}) == vector<int>({3, 1, 1, 1, 0}));
    assert(longestBlockAfterEachRemoval({0}) == vector<int>({0}));
    // Removing from the left end: the block shrinks by one each time.
    assert(longestBlockAfterEachRemoval({0, 1, 2, 3}) == vector<int>({3, 2, 1, 0}));
    cout << "All tests passed\n";
}
```

It runs in O(n) time and O(n) space. In a grid or a graph, blocks have no two ends, so you merge them with [Union-Find](../08-graphs/07-union-find.md). Reversal needs **all removals in advance**.

## 3. Count the complement

The **complement** of a group is everything outside it. Use it when the outside is easier to count or to describe.

```text
before:  count the items WITH the property      (many different cases)
after:   total - count of items WITHOUT it      (one simple case)
```

**"At least one".** In `"bacd"`, how many substrings contain at least one vowel? (A **substring** is a part with no gaps.)

```text
all substrings of 4 characters:  4 * 5 / 2 = 10
substrings with no vowel:        "b", "c", "d", "cd"  = 4
with at least one vowel:         10 - 4 = 6
```

Substrings with no vowel live inside runs of consonants. If the run ending at the current character has length `run`, exactly `run` of them end here.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long substringsWithAVowel(const string& s) {
    long long n = s.size();
    long long without = 0, run = 0;
    for (char c : s) {
        bool vowel = string("aeiou").find(c) != string::npos;
        run = vowel ? 0 : run + 1;
        without += run;  // vowel-free substrings that end at this character
    }
    return n * (n + 1) / 2 - without;
}

int main() {
    assert(substringsWithAVowel("bacd") == 6);
    assert(substringsWithAVowel("") == 0);
    assert(substringsWithAVowel("xyz") == 0);   // everything is in the complement
    assert(substringsWithAVowel("aei") == 6);   // nothing is in the complement
    cout << "All tests passed\n";
}
```

**Remove from the ends, or keep the middle.** All values in `[1, 1, 4, 2, 3]` are positive. Remove elements from the two ends so that the removed values add up to exactly 5, using as few removals as possible.

```text
before:  [1  1  4] [2  3]       choose what to take from each end, remove sum = 5
after:   [1  1  4]  2  3        keep the longest middle piece with sum 11 - 5 = 6
```

The kept piece `[1, 1, 4]` has length 3, so you remove 5 - 3 = 2 elements. Because the values are positive, a [variable sliding window](05-sliding-window-variable.md) finds that piece. If no piece has the needed sum, there is no answer.

Two more complements you will meet:

- **Grid cells that cannot reach the border:** start a search **from the border**, mark what it reaches, and take the rest. See [grid graphs](../08-graphs/03-grid-graphs.md).
- **Exactly k:** `exactly(k) = atMost(k) - atMost(k - 1)`, where `atMost(k)` counts the cases with k or fewer.

## 4. Separate the variables

A condition on a pair is hard when `i` and `j` are mixed. Move everything about `i` to one side and everything about `j` to the other.

```text
before:  j - i == a[j] - a[i]      each side needs both i and j: test every pair, O(n^2)
after:   a[i] - i == a[j] - j      each side needs one index: compute a key per element
```

Now the question is "how many pairs have equal keys?", and a [hash map](../02-arrays-strings-hashing/04-hashing-patterns.md) answers it in one pass.

| Mixed condition (i < j) | Separated form |
|---|---|
| `a[i] + a[j] == k` | `a[i] == k - a[j]` |
| `j - i == a[j] - a[i]` | `a[i] - i == a[j] - j` |
| `a[i] + rev(a[j]) == a[j] + rev(a[i])`, where `rev` reverses the digits | `a[i] - rev(a[i]) == a[j] - rev(a[j])` |
| `(a[i] + a[j]) % k == 0`, with `a` not negative | `a[i] % k == (k - a[j] % k) % k` |
| `a[i] - a[j] <= b[i] - b[j] + d` | `a[i] - b[i] <= (a[j] - b[j]) + d` |
| maximize `a[i] + a[j] + i - j` | maximize `(a[i] + i) + (a[j] - j)` |

The separated form tells you what to store while you scan:

| Shape after separating | What to keep for the earlier indexes |
|---|---|
| `f(i) == g(j)` | A hash map from key to count (or to an index) |
| `f(i) <= g(j)` | A sorted structure that counts keys up to a limit, such as a [Fenwick tree](../12-advanced-data-structures/03-fenwick-tree.md) |
| maximize `f(i) + g(j)` | One variable: the best `f(i)` so far, as in [left and right scans](22-left-and-right-scans.md) |

```cpp snippet
long long pairs = 0;
unordered_map<int, long long> seen;  // key -> number of earlier indexes with that key
for (int j = 0; j < n; j++) {
    pairs += seen[rightKey(j)];      // ask first, so that only i < j is counted
    seen[leftKey(j)]++;              // then store j as a future i
}
```

The same idea works for subarray sums. A **subarray** is a part of an array with no gaps. A **prefix sum** `prefix[i]` is the total from the start up to index i. The elements after `start` up to `end` sum to k when `prefix[end] - prefix[start] == k`, which becomes `prefix[start] == prefix[end] - k`. See [prefix sums](06-prefix-sums.md).

## 5. Turn a condition into +1 and -1

Comparing two counts means tracking two numbers. Give one kind +1 and the other -1, and you track one sum.

**Longest subarray with as many 0s as 1s** in `[0, 1, 1, 0, 1, 1]`:

```text
before:  nums    =       0   1   1   0   1   1     need: count of 0s == count of 1s
after:   mapped  =      -1  +1  +1  -1  +1  +1     need: sum == 0
         index      -1   0   1   2   3   4   5
         prefix      0  -1   0   1   0   1   2
```

A piece sums to 0 exactly when the prefix sum before it equals the prefix sum at its end. (Index -1 means "nothing taken yet".) The value 0 appears at indexes -1, 1 and 3. The two farthest apart give length 3 - (-1) = 4, which is `[0, 1, 1, 0]`. The full solution is in [prefix sums](06-prefix-sums.md).

| Condition on a subarray | Give each element | Then ask |
|---|---|---|
| As many X as Y | X: +1, Y: -1, others: 0 | sum == 0 |
| More X than Y | X: +1, Y: -1, others: 0 | sum > 0 |
| X is more than half of the elements | X: +1, others: -1 | sum > 0 |
| X appears exactly twice as often as Y | X: +1, Y: -2, others: 0 | sum == 0 |
| Average at least t | value - t | sum >= 0 |
| Median is k (distinct values, the subarray contains k) | bigger than k: +1, smaller: -1, k itself: 0 | sum is 0 or 1 |

In the last row, "median" means the middle value after sorting, and the **left** middle one when the length is even. Odd length needs as many bigger as smaller values (sum 0). Even length needs one more bigger value (sum 1).

To count subarrays with `sum == target`, look up earlier prefix sums in a hash map. To count those with `sum > 0`, you need the number of earlier prefix sums that are **smaller**. That needs a sorted structure or extra bookkeeping.

## 6. Remove absolute values by trying each sign

The **absolute value** `|p|` is p without its sign, so `|p| = max(p, -p)`. With two of them:

```text
p = 3, q = -4
  +p +q = -1
  +p -q =  7     <- the largest, and equal to |p| + |q| = 7
  -p +q = -7
  -p -q =  1
```

**Why the largest choice is exactly right.** No choice can be more than `|p| + |q|`, because `+p` and `-p` are both at most `|p|`. And one choice reaches it: the signs that make both terms non-negative. So the maximum over all sign choices equals the true value.

This helps when you want a **maximum over pairs**. You may take "max over pairs" and "max over signs" in either order. With the signs fixed, there are no absolute values left, and the variables separate:

```text
before:  max over all pairs of |a[i] - a[j]| + |b[i] - b[j]|              O(n^2)
after:   try f(k) = a[k] + b[k], then f(k) = a[k] - b[k]
         answer = the bigger of the two results (largest f - smallest f)   O(n)
```

Two choices are enough here. The signs (-,-) give the same differences as (+,+) with `i` and `j` swapped.

**Manhattan distance** between two points is `|x1 - x2| + |y1 - y2|`. By the rule above it equals the larger of `|(x1 + y1) - (x2 + y2)|` and `|(x1 - y1) - (x2 - y2)|`.

| Point | x + y | x - y |
|---|---|---|
| (0, 0) | 0 | 0 |
| (2, 3) | 5 | -1 |
| (5, 1) | 6 | 4 |
| range (max - min) | **6** | 5 |

The farthest two points are at distance 6: (0, 0) and (5, 1). Using `x + y` and `x - y` is often called **rotating** the plane by 45 degrees (it also stretches lengths).

The trick fails for a **minimum**: the smallest of `p` and `-p` is `-|p|`, which is not the distance.

## 7. Map values to ranks

The **rank** of a value is its position in the sorted list of distinct values. Replacing values by ranks is called **coordinate compression**.

```text
before:  [100, -3, 1000000000, 100]        an array indexed by value would be huge
sorted distinct:  [-3, 100, 1000000000]
after:   [  1,  0,          2,   1]        indexes 0..2
```

```cpp snippet
vector<int> xs = values;
sort(xs.begin(), xs.end());
xs.erase(unique(xs.begin(), xs.end()), xs.end());              // keep one copy of each
int rank = lower_bound(xs.begin(), xs.end(), v) - xs.begin();  // v must be in xs
// lower_bound is a binary search for the first value that is >= v
int original = xs[rank];                                       // the way back
```

Use it when you need an array, a Fenwick tree or a segment tree **indexed by value**, and the values are large or negative. Put **every** value you will look up into `xs` first, including the numbers inside the queries.

### When distances matter: weigh the gaps

Ranks throw away distances. In the picture above, ranks 1 and 2 are neighbors, but their values are far apart. If the answer is a length or an area, keep `xs` and give each gap its true size.

**Total length covered** by the half-open intervals `[1, 4)`, `[3, 6)` and `[1000000, 1000002)`. (`[1, 4)` includes 1 and stops just before 4.)

```text
xs:        1     3     4     6             1000000     1000002
gap size:     2     1     2       999994           2
covered:     yes   yes   yes        no            yes          total = 2+1+2+2 = 7
```

There are only 5 gaps to check, whatever the size of the numbers. A [difference array](07-difference-array-and-sweep-line.md) counts the intervals over each gap: add 1 where an interval starts, subtract 1 where it ends, and keep a running total.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Each interval is [first, second) with first <= second.
long long coveredLength(const vector<pair<long long, long long>>& intervals) {
    vector<long long> xs;
    for (auto [l, r] : intervals) {
        xs.push_back(l);
        xs.push_back(r);
    }
    sort(xs.begin(), xs.end());
    xs.erase(unique(xs.begin(), xs.end()), xs.end());

    auto rankOf = [&](long long v) { return lower_bound(xs.begin(), xs.end(), v) - xs.begin(); };
    vector<int> diff(xs.size(), 0);
    for (auto [l, r] : intervals) {
        diff[rankOf(l)]++;
        diff[rankOf(r)]--;
    }

    long long total = 0;
    int active = 0;  // intervals that cover the current gap
    for (int i = 0; i + 1 < (int)xs.size(); i++) {
        active += diff[i];
        if (active > 0) total += xs[i + 1] - xs[i];  // true length, not 1
    }
    return total;
}

int main() {
    assert(coveredLength({{1, 4}, {3, 6}, {1000000, 1000002}}) == 7);
    assert(coveredLength({}) == 0);
    assert(coveredLength({{1, 2}, {2, 3}}) == 2);    // touching intervals
    assert(coveredLength({{0, 10}, {2, 3}}) == 10);  // nested intervals
    assert(coveredLength({{-2000000000LL, 2000000000LL}}) == 4000000000LL);
    cout << "All tests passed\n";
}
```

It runs in O(n log n) time for the sort and the searches, and uses O(n) space. For closed intervals of whole numbers `[l, r]`, use `[l, r + 1)`.

## 8. Solved problems

### P1. Coordinate Compression (Classic, Easy)

**Problem:** Replace every number in an array with its rank among the distinct values. The smallest value gets 0, equal values get equal ranks, and no rank is skipped.

**Example:** `[40, -5, 1000000000, 40]` gives `[1, 0, 2, 1]`, because the sorted distinct values are `-5, 40, 1000000000`.

**Pattern:** Coordinate compression

**How to recognize it:** The values are huge or negative, but only their order matters. You often meet this as the first step before a Fenwick tree.

**Brute force:** For each element, scan the array and collect the distinct smaller values in a set. That is n scans with up to n set insertions each, O(n^2 log n).

**Key idea:** Sort a copy and remove repeats. Now the position of a value in that list **is** its rank, and binary search finds it.

**Dry run:** first, `sorted copy = [-5, 40, 40, 1000000000]`, and after removing repeats `xs = [-5, 40, 1000000000]`.

| i | nums[i] | Position in xs | Result so far |
|---|---|---|---|
| 0 | 40 | 1 | `[1]` |
| 1 | -5 | 0 | `[1, 0]` |
| 2 | 1000000000 | 2 | `[1, 0, 2]` |
| 3 | 40 | 1 | `[1, 0, 2, 1]` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<int> compress(const vector<int>& nums) {
    vector<int> xs = nums;
    sort(xs.begin(), xs.end());
    xs.erase(unique(xs.begin(), xs.end()), xs.end());  // unique() needs sorted input
    vector<int> ranks;
    for (int v : nums) {
        ranks.push_back(lower_bound(xs.begin(), xs.end(), v) - xs.begin());
    }
    return ranks;
}

int main() {
    assert(compress({40, -5, 1000000000, 40}) == vector<int>({1, 0, 2, 1}));
    assert(compress({}) == vector<int>());
    assert(compress({7, 7, 7}) == vector<int>({0, 0, 0}));
    assert(compress({INT_MAX, INT_MIN, 0}) == vector<int>({2, 0, 1}));  // no subtraction, no overflow
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time, for the sort and n binary searches. O(n) space for the copy and the result.

**Follow-up:** "What if values arrive one at a time?" Ranks of old values would change when a smaller value arrives. If you cannot read all values first, use an [ordered set](19-ordered-set-patterns.md) that can also count the smaller values (a plain `std::set` cannot do that quickly), or a segment tree that creates its nodes only when needed.

### P2. Count Number of Bad Pairs ([LeetCode 2364](https://leetcode.com/problems/count-number-of-bad-pairs/), Medium)

**Problem:** A pair `i < j` is bad if `j - i != nums[j] - nums[i]`. Count the bad pairs. The array has 1 to 100,000 values, each from 1 to 10^9.

**Example:** `nums = [4, 1, 3, 3]` gives `5`. Of the 6 pairs, only indexes (1, 3) are good: `3 - 1 = 2` and `3 - 1 = 2`.

**Pattern:** Separate the variables, Pair counting

**How to recognize it:** A count of pairs, a condition with `!=` (so the complement is `==`), and `i` and `j` mixed with `nums[i]` and `nums[j]`.

**Brute force:** Test every pair. O(n^2), which is about 5 billion tests for 100,000 elements.

**Key idea:** Use two tricks. **Complement:** count good pairs and subtract from all pairs. **Separate:** `j - i == nums[j] - nums[i]` is the same as `nums[i] - i == nums[j] - j`. So a pair is good exactly when both indexes have the same key `nums[k] - k`.

At index `j` there are `j` earlier indexes. Those with the same key form good pairs, and the rest form bad pairs.

**Dry run:** on `[4, 1, 3, 3]`.

| j | nums[j] | key | Earlier with same key | New bad pairs | Total bad |
|---|---|---|---|---|---|
| 0 | 4 | 4 | 0 | 0 - 0 = 0 | 0 |
| 1 | 1 | 0 | 0 | 1 - 0 = 1 | 1 |
| 2 | 3 | 1 | 0 | 2 - 0 = 2 | 3 |
| 3 | 3 | 0 | 1 | 3 - 1 = 2 | 5 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    long long countBadPairs(vector<int>& nums) {
        unordered_map<int, int> seen;  // key -> number of earlier indexes with it
        long long bad = 0;
        for (int j = 0; j < (int)nums.size(); j++) {
            int key = nums[j] - j;
            bad += j - seen[key];  // all earlier indexes, minus the good partners
            seen[key]++;
        }
        return bad;
    }
};

int main() {
    Solution solution;
    vector<int> example = {4, 1, 3, 3}, allGood = {1, 2, 3, 4, 5}, one = {7};
    assert(solution.countBadPairs(example) == 5);
    assert(solution.countBadPairs(allGood) == 0);
    assert(solution.countBadPairs(one) == 0);
    vector<int> flat(100000, 1);  // every key differs, so every pair is bad
    assert(solution.countBadPairs(flat) == 4999950000LL);  // too big for int
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time on average, because each index does a constant number of hash map operations. The worst case is O(n^2) if many keys collide. O(n) space for the map.

**Edge cases:** one element; every pair good; an answer above the range of `int`.

### P3. Broken Calculator ([LeetCode 991](https://leetcode.com/problems/broken-calculator/), Medium)

**Problem:** A display shows `startValue`. One operation doubles the number or subtracts 1. Find the fewest operations to show `target`. Both numbers are from 1 to 10^9.

**Example:** `startValue = 3, target = 10` gives `3`: `3 -> 6 -> 5 -> 10`.

**Pattern:** Reverse the process, Greedy

**How to recognize it:** A start, a target, two operations and "minimum steps", with numbers far too big for a search. Forward, it is not clear when to subtract. Backward, an odd number leaves no choice.

**Brute force:** BFS (breadth-first search: try all values reachable in 1 step, then in 2, and so on). It can visit on the order of 10^9 values, which needs too much time and memory.

**Key idea:** Go from `target` back to `startValue`. The reversed operations are "halve (only if even)" and "add 1". While `target > startValue`:

- **Odd:** you cannot halve, so add 1. This is forced.
- **Even:** halve. Suppose you add 1 first instead. You must still halve at some point, since adding only moves you further above the start. The number must be even then, so before that first halving you added `2m` times, with `m >= 1`. That costs `2m + 1` steps and gives `(t + 2m) / 2 = t / 2 + m`. Halving first and then adding `m` times reaches the same value in only `m + 1` steps.

Once `target <= startValue`, only additions are needed: `startValue - target` of them. No reverse operation raises the value by more than 1, so you cannot do better.

**Dry run:** `startValue = 3`, `target = 10`.

| target | Compared with 3 | Reverse step | New target | Steps |
|---|---|---|---|---|
| 10 | bigger, even | halve | 5 | 1 |
| 5 | bigger, odd | add 1 | 6 | 2 |
| 6 | bigger, even | halve | 3 | 3 |
| 3 | not bigger | add 3 - 3 = 0 | 3 | 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int brokenCalc(int startValue, int target) {
        int steps = 0;
        while (target > startValue) {
            if (target % 2 == 0) target /= 2;
            else target++;  // forced: an odd number cannot come from doubling
            steps++;
        }
        return steps + (startValue - target);  // only "add 1" is useful now
    }
};

int main() {
    Solution solution;
    assert(solution.brokenCalc(3, 10) == 3);
    assert(solution.brokenCalc(5, 8) == 2);  // doubling first from 5 would cost 3
    assert(solution.brokenCalc(7, 7) == 0);
    assert(solution.brokenCalc(1024, 1) == 1023);
    assert(solution.brokenCalc(1, 1 << 29) == 29);  // 29 halvings
    cout << "All tests passed\n";
}
```

**Complexity:** O(log target) time, because at least every second step of the loop halves the number. If `startValue >= target`, the loop does not run. O(1) space.

**Edge cases:** `startValue >= target`, where the answer is just the difference.

### P4. Maximum of Absolute Value Expression ([LeetCode 1131](https://leetcode.com/problems/maximum-of-absolute-value-expression/), Medium)

**Problem:** Given two integer arrays of the same length n (2 to 40,000, values from -10^6 to 10^6), find the largest `|arr1[i] - arr1[j]| + |arr2[i] - arr2[j]| + |i - j|` over all i and j.

**Example:** `arr1 = [1, 2, 3, 4]`, `arr2 = [-1, 4, 5, 6]` gives `13`, from i = 3 and j = 0: `3 + 7 + 3`.

**Pattern:** Removing absolute values

**How to recognize it:** A **maximum** over pairs of a sum of absolute differences, where each difference compares the same thing at `i` and at `j`.

**Brute force:** Try all pairs. O(n^2), about 800 million different pairs at the largest size.

**Key idea:** Give the three differences signs `s1`, `s2`, `s3`. The expression is the maximum over all 8 choices, and each choice separates into `f(i) - f(j)` with `f(k) = s1 * arr1[k] + s2 * arr2[k] + s3 * k`. Flipping all three signs is the same as swapping `i` and `j`. So fix `s3 = +1` and try 4 choices. For each, the answer is `max f - min f`.

**Dry run:** `arr1 = [1, 2, 3, 4]`, `arr2 = [-1, 4, 5, 6]`.

| s1, s2 | f(0), f(1), f(2), f(3) | max - min | Best |
|---|---|---|---|
| +, + | 0, 7, 10, 13 | 13 - 0 = 13 | 13 |
| +, - | 2, -1, 0, 1 | 2 - (-1) = 3 | 13 |
| -, + | -2, 3, 4, 5 | 5 - (-2) = 7 | 13 |
| -, - | 0, -5, -6, -7 | 0 - (-7) = 7 | 13 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxAbsValExpr(vector<int>& arr1, vector<int>& arr2) {
        int best = 0;
        for (int s1 : {1, -1}) {
            for (int s2 : {1, -1}) {
                int high = INT_MIN, low = INT_MAX;  // fresh for every sign choice
                for (int k = 0; k < (int)arr1.size(); k++) {
                    int f = s1 * arr1[k] + s2 * arr2[k] + k;
                    high = max(high, f);
                    low = min(low, f);
                }
                best = max(best, high - low);
            }
        }
        return best;
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 2, 3, 4}, b = {-1, 4, 5, 6};
    assert(solution.maxAbsValExpr(a, b) == 13);
    vector<int> same = {7, 7, 7};  // only |i - j| is left
    assert(solution.maxAbsValExpr(same, same) == 2);
    vector<int> up = {-1000000, 1000000}, down = {1000000, -1000000};
    assert(solution.maxAbsValExpr(up, down) == 4000001);  // opposite directions
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because there are 4 passes. O(1) space.

**Edge cases:** negative values; all values equal; `i = j` gives 0, so the answer is never negative.

**Follow-up:** "What with d arrays plus the index?" There are `2^d` sign choices after fixing one sign, and each costs O(n * d). That is fine for small d.

### P5. Reaching Points ([LeetCode 780](https://leetcode.com/problems/reaching-points/), Hard)

**Problem:** From a point `(x, y)` you may move to `(x + y, y)` or to `(x, x + y)`. Can you get from `(sx, sy)` to `(tx, ty)`? All four numbers are from 1 to 10^9.

**Example:** from `(2, 3)` to `(12, 5)` is `true`: `(2, 3) -> (2, 5) -> (7, 5) -> (12, 5)`.

**Pattern:** Reverse the process

**How to recognize it:** A start, a target and a yes or no question. Forward, every point has two next points. The numbers only grow, so backward you can tell which move was last.

**Brute force:** Search forward from the start and stop when a coordinate passes the target. The search tree doubles at each level, and one path alone can be about 10^9 moves long, as from `(1, 1)` to `(1, 10^9)`.

**Key idea:** All coordinates are positive, so the **larger** one is the one that was just increased. If `tx > ty`, the previous point was `(tx - ty, ty)`. If `tx == ty`, the previous point would contain a 0, so there is none. The backward path is a single line.

Subtracting one at a time is too slow for `(10^9, 1)`. Many equal subtractions in a row are one remainder: `tx %= ty`. Is it safe to jump? Do it only while **both** coordinates are above the start. If `tx > ty`, every skipped point has the same `y = ty > sy`, so none of them is the start.

When one coordinate reaches or passes its start value, stop jumping:

- If `tx == sx`, only `y` may still shrink, in steps of `sx`. The answer is yes when `ty >= sy` and `sx` divides `ty - sy`.
- If `ty == sy`, the same holds for `x`.
- Otherwise the answer is no. Either a coordinate is already below its start (backward, numbers never grow), or `tx == ty` and there is no previous point.

**Dry run:** from `(2, 3)` to `(12, 5)`.

| (tx, ty) | Both above (2, 3) and different? | Action |
|---|---|---|
| (12, 5) | yes | `tx = 12 % 5 = 2`, which jumps over (7, 5) |
| (2, 5) | no, tx equals sx | stop: `(5 - 3) % 2 == 0`, so `true` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool reachingPoints(int sx, int sy, int tx, int ty) {
        while (tx > sx && ty > sy && tx != ty) {
            if (tx > ty) tx %= ty;
            else ty %= tx;
        }
        if (tx == sx && ty >= sy) return (ty - sy) % sx == 0;
        if (ty == sy && tx >= sx) return (tx - sx) % sy == 0;
        return false;
    }
};

int main() {
    Solution solution;
    assert(solution.reachingPoints(2, 3, 12, 5));
    assert(!solution.reachingPoints(1, 1, 2, 2));  // equal coordinates have no predecessor
    assert(solution.reachingPoints(1, 1, 1, 1));
    assert(solution.reachingPoints(4, 2, 12, 2));  // a blind 12 % 2 would overshoot
    assert(!solution.reachingPoints(5, 2, 12, 2));
    assert(solution.reachingPoints(1, 1, 1000000000, 1));  // needs the jump
    cout << "All tests passed\n";
}
```

**Complexity:** O(log(max(tx, ty))) time. This is the pace of Euclid's algorithm for the greatest common divisor: a remainder is less than half of the number it replaces. O(1) space.

**Edge cases:** start equals target; target smaller than the start; one coordinate equal to 1.

**Follow-up:** "How many moves does it take?" The path is unique. Add up the quotients (`tx / ty` or `ty / tx`) of the jumps, plus the final `(ty - sy) / sx` or `(tx - sx) / sy`. This count is valid only when the answer is yes.

### P6. Minimum Adjacent Swaps for K Consecutive Ones ([LeetCode 1703](https://leetcode.com/problems/minimum-adjacent-swaps-for-k-consecutive-ones/), Hard)

**Problem:** An array of 0s and 1s has length 1 to 100,000. One move swaps two neighboring elements. Find the fewest moves until some `k` ones stand next to each other, where `1 <= k <=` the number of ones.

**Example:** `nums = [1, 0, 0, 1, 0, 1, 0, 1]`, `k = 3` gives `2`. Move the 1 at index 3 right and the 1 at index 7 left, one step each. Indexes 4, 5 and 6 then hold ones.

**Pattern:** Separate the variables, Median minimizes distance, Prefix sum

**How to recognize it:** "Minimum **adjacent** swaps" on 0s and 1s means that each move shifts one 1 by one step. "k **consecutive** ones" means that the targets are `s, s + 1, ..., s + k - 1`. So each distance mixes a position, an order number (0 for the leftmost 1, then 1, 2, ...) and the unknown `s`. This builds on [separating the variables](#4-separate-the-variables): subtract the order number from the position.

**Brute force:** Let `m` be the number of ones. For every group of `k` ones that follow each other (zeros may lie between them), add the `k` distances to its best target block (found below). That is O(n + (m - k + 1) * k) time, about 2.5 billion steps for m = 100,000 and k = 50,000.

**Key idea:** Swapping equal values does nothing, so ones never need to pass each other. Number them 0, 1, 2 and so on from the left. So the final block holds numbers `first` to `first + k - 1`. Let `p[j]` be the position of number `j`. If the block starts at `s`, the target of number `j` is `s + j - first`. Call it `x + j`: `x = s - first` is the same for the whole group. One move shifts one 1, so number `j` needs its own `|p[j] - (x + j)| = |q[j] - x|` moves or more, where `q[j] = p[j] - j`. This is the number of zeros to its left, because `j` of the `p[j]` earlier cells hold ones.

```text
nums:    1 0 0 1 0 1 0 1
before:  p = 0, 3, 5, 7    move 3 neighbors in this list onto x + j (a block)
after:   q = 0, 2, 3, 4    move 3 neighbors in this list onto x     (one point)
```

- **Best x:** in the group's `q` values, take a smallest `a` and a largest `b`. Together they cost at least `b - a`, and exactly that when `a <= x <= b`. Pair up the rest in the same way. The median (middle value) `q[mid]`, with `mid = first + k / 2` rounded down, lies between the two values of every pair, and a value left without a pair is the median itself and costs 0.
- **Reachable:** with `x = q[mid]`, the middle one stays. Ones before it only move right, because `q[j] <= x`. Move the nearest one first, so that it crosses only zeros. Do the same on the other side. The lower bound is reached.
- **Fast:** `q` never decreases. Left of `mid` the cost is `count * q[mid] - sum`, and right of it `sum - count * q[mid]`. Prefix sums give each sum in O(1).

**Dry run:** `q = [0, 2, 3, 4]`, `prefix = [0, 0, 2, 5, 9]`, `k = 3`.

| first | Window of q | q[mid] | Left cost | Right cost | Total | Best |
|---|---|---|---|---|---|---|
| 0 | 0, 2, 3 | 2 | 1 * 2 - 0 = 2 | 3 - 1 * 2 = 1 | 3 | 3 |
| 1 | 2, 3, 4 | 3 | 1 * 3 - 2 = 1 | 4 - 1 * 3 = 1 | 2 | 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minMoves(vector<int>& nums, int k) {
        vector<long long> q;  // q[j] = zeros to the left of the 1 with number j
        long long zeros = 0;
        for (int value : nums) {
            if (value == 1) q.push_back(zeros);
            else zeros++;
        }
        int m = q.size();
        vector<long long> prefix(m + 1, 0);  // can pass the int range
        for (int j = 0; j < m; j++) prefix[j + 1] = prefix[j] + q[j];

        long long best = LLONG_MAX;
        for (int first = 0; first + k <= m; first++) {
            int mid = first + k / 2, end = first + k;  // the window is q[first..end-1]
            long long left = (mid - first) * q[mid] - (prefix[mid] - prefix[first]);
            long long right = (prefix[end] - prefix[mid + 1]) - (end - mid - 1) * q[mid];
            best = min(best, left + right);
        }
        return best;  // fits in int: at most (k / 2) * zeros, and k + zeros <= 100,000
    }
};

int main() {
    Solution solution;
    vector<int> example = {1, 0, 0, 1, 0, 1, 0, 1};
    assert(solution.minMoves(example, 3) == 2);
    assert(solution.minMoves(example, 4) == 5);  // even k: q = 0,2,3,4 around x = 3
    assert(solution.minMoves(example, 1) == 0);
    vector<int> one = {1};
    assert(solution.minMoves(one, 1) == 0);
    vector<int> apart(100000, 0);  // 25,000 ones at each end
    fill(apart.begin(), apart.begin() + 25000, 1);
    fill(apart.end() - 25000, apart.end(), 1);
    assert(solution.minMoves(apart, 50000) == 1250000000);  // 25,000 pairs * 50,000 zeros
    vector<int> late(100000, 0);
    fill(late.begin() + 50000, late.end(), 1);  // the sum of all q is 2.5 billion
    assert(solution.minMoves(late, 50000) == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because building `q` and `prefix` takes one pass each and every window costs O(1). O(m) space for the two lists.

**Edge cases:** `k = 1` or a block that already exists gives 0; for even `k`, either middle value works.

**Follow-up:** "What if a move may swap **any** two elements?" Slide a [fixed window](04-sliding-window-fixed.md) of length `k` and take the fewest zeros in it. One swap fills at most one zero of the final block, and there are always enough ones outside the window to fill them all.

## Common pitfalls

1. **Counting pairs in `int`.** `int total = n * (n - 1) / 2;` overflows for n = 100,000. Write `long long total = (long long)n * (n - 1) / 2;`.
2. **Storing before asking.** If you add the key of `j` to the map and then look it up, `j` can pair with itself. Ask first, then store.
3. **Negative remainders.** In C++, `-7 % 3` is `-1`, so equal remainders can look different. Use `((x % k) + k) % k` as the key.
4. **Forgetting the empty prefix.** With +1 and -1, a good piece may start at index 0. Put prefix 0 in the map before the loop: count 1, or first index -1.
5. **Using ranks as distances.** `rank[b] - rank[a]` is not `b - a`. For lengths and areas, use the real values in `xs`.
6. **Looking up a value you never collected.** `lower_bound` does not fail. It silently returns the position of the next larger value, or the end. Collect query values too, or handle a missing value on purpose.
7. **Recording reversed answers at the wrong time.** Before you add item `k` back, the state is the one **after** removal `k`. So record first, then add.
8. **Using the sign trick for a minimum.** `min(p, -p)` is `-|p|`. The trick is only for maximums. Also keep a separate max and min for each sign choice.

## Practice list

- [ ] [Number of Good Pairs](https://leetcode.com/problems/number-of-good-pairs/) (LeetCode 1512, Easy): count equal keys, asking before storing.
- [ ] [Rank Transform of an Array](https://leetcode.com/problems/rank-transform-of-an-array/) (LeetCode 1331, Easy): compression with ranks that start at 1.
- [ ] [Minimum Moves to Equal Array Elements](https://leetcode.com/problems/minimum-moves-to-equal-array-elements/) (LeetCode 453, Medium): raising all but one is like lowering one.
- [ ] [Pairs of Songs With Total Durations Divisible by 60](https://leetcode.com/problems/pairs-of-songs-with-total-durations-divisible-by-60/) (LeetCode 1010, Medium): the key is a remainder.
- [ ] [Count Nice Pairs in an Array](https://leetcode.com/problems/count-nice-pairs-in-an-array/) (LeetCode 1814, Medium): separate with the reversed number.
- [ ] [Minimum Operations to Reduce X to Zero](https://leetcode.com/problems/minimum-operations-to-reduce-x-to-zero/) (LeetCode 1658, Medium): keep the longest middle piece.
- [ ] [Number of Enclaves](https://leetcode.com/problems/number-of-enclaves/) (LeetCode 1020, Medium): search from the border and count the rest.
- [ ] [Contiguous Array](https://leetcode.com/problems/contiguous-array/) (LeetCode 525, Medium): turn each 0 into -1.
- [ ] [Count Subarrays With Median K](https://leetcode.com/problems/count-subarrays-with-median-k/) (LeetCode 2488, Hard): bigger is +1, smaller is -1.
- [ ] [Maximum Segment Sum After Removals](https://leetcode.com/problems/maximum-segment-sum-after-removals/) (LeetCode 2382, Hard): add elements back in reverse.
- [ ] [Bricks Falling When Hit](https://leetcode.com/problems/bricks-falling-when-hit/) (LeetCode 803, Hard): restore the hits backwards with Union-Find.
- [ ] [Count of Smaller Numbers After Self](https://leetcode.com/problems/count-of-smaller-numbers-after-self/) (LeetCode 315, Hard): ranks, then count while scanning from the right.
- [ ] [Number of Pairs Satisfying Inequality](https://leetcode.com/problems/number-of-pairs-satisfying-inequality/) (LeetCode 2426, Hard): separate, then count smaller or equal keys.
- [ ] [Reverse Subarray To Maximize Array Value](https://leetcode.com/problems/reverse-subarray-to-maximize-array-value/) (LeetCode 1330, Hard): study how the absolute values open up.

## Interview questions

<details>
<summary><strong>Q1. When do you try working backwards?</strong></summary>

I try it in two cases. First, when each forward step has several choices but each state has only one sensible predecessor. Second, when items are removed over time and the structure I know can only add or merge. For the second case I need all the removals in advance.

</details>

<details>
<summary><strong>Q2. Why can you drop the absolute value signs and try every sign instead?</strong></summary>

`|p|` equals `max(p, -p)`. No sign choice gives more than the true value, and one choice gives exactly it. Since I am already taking a maximum over pairs, I can swap the two maximums and solve each sign choice on its own. For a minimum this fails, because the wrong sign gives a smaller value than the real one.

</details>

<details>
<summary><strong>Q3. What does coordinate compression keep, and what does it lose?</strong></summary>

It keeps order and equality, so any logic based on comparisons still works. It loses differences between values, so for lengths I read the original values from the sorted list. It also needs all values in advance. A likely follow-up is the online case, where I would use a balanced tree that stores subtree sizes, or a segment tree that creates nodes on demand.

</details>

<details>
<summary><strong>Q4. How do you decide whether to count the complement?</strong></summary>

I look at which side has the simpler description. "At least one" splits into many cases, while "none" is a single case. I check two things: that the total is easy to compute, and that it counts exactly the same kind of objects as the part I subtract.

</details>

<details>
<summary><strong>Q5. How would you count subarrays with median k in an array of distinct values?</strong></summary>

I map bigger values to +1, smaller to -1 and k to 0, so a subarray containing k qualifies when its sum is 0 or 1. Each such subarray is a left part that ends at k plus a right part that starts at k. I walk left from k and count each running sum in a hash map. Then I walk right, and for a right sum `r` I add the counts of `-r` and `1 - r`. That is O(n) time on average and O(n) space.

</details>
