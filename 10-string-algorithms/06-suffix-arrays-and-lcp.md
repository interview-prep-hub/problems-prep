# Suffix Arrays and LCP

> **Level:** Expert · **Priority:** T3 · **Time:** 180 min · **Read first:** [Strings from zero](../02-arrays-strings-hashing/02-strings-from-zero.md), [Binary search basics](../04-sorting-searching/06-binary-search-basics.md) · **Next:** [Suffix automaton and suffix tree](07-suffix-automaton-and-suffix-tree.md)

A suffix array sorts all the endings of a string. With a helper array called LCP, it answers hard substring questions, such as "what is the longest piece that appears twice?".

## Quick revision

- A **suffix** is a piece of a string that runs to its end. A **prefix** is a piece that starts at its beginning. A **substring** is any piece with no gaps.
- The **suffix array** `sa` lists the start indexes of all suffixes in dictionary order.
- **Every substring is a prefix of some suffix.** Suffixes with the same prefix sit **next to each other** in `sa`.
- **Doubling:** sort by the first 1, 2, 4, 8 characters by comparing pairs of ranks. O(n log^2 n) with `sort`, O(n log n) with a counting sort.
- **LCP** means longest common prefix. `lcp[p]` is its length for the suffixes at `sa[p-1]` and `sa[p]`, and `lcp[0] = 0`.
- **Kasai** builds `lcp` in O(n): visit suffixes by start index, and the match length drops by at most 1 each step.
- **Pattern search:** two binary searches over `sa`, O(m log n) for a pattern of length m.
- **Distinct substrings:** `n(n+1)/2 - sum(lcp)`. Use `long long`.
- **Longest repeated substring:** the largest value in `lcp`.
- **Longest common substring of a and b:** build on `a + '#' + b`, take the largest `lcp` between neighbours from different strings.
- **Smallest rotation:** build on `s + s`, take the first entry that is less than n.
- **Largest substring** is a suffix: `sa[n-1]`. Two pointers find it in O(n) time and O(1) space.

## How to recognize it

Ask these questions. If the answers are all yes, think of a suffix array.

1. Is the whole text known before you answer?
2. Is the question about **many substrings**: all of them, the repeated ones, the shared ones, or their dictionary order?
3. Can you restate it as a question about **prefixes of suffixes**?
4. Is the length around 10^5, so that listing all O(n^2) substrings is too slow?

| Words in the problem | What to do with the suffix array |
|---|---|
| "longest repeated substring", "longest duplicate substring" | Take the largest `lcp` value |
| "number of distinct substrings" | `n(n+1)/2 - sum(lcp)` |
| "k-th smallest substring", repeats counted once | Walk `sa`. Entry p adds `n - sa[p] - lcp[p]` new substrings |
| "longest substring that appears at least k times", k >= 2 | Take the minimum of every k-1 neighbouring `lcp` values, then the largest of those minimums |
| "longest substring common to both strings" | Join with a separator, compare neighbours from different sides |
| "many patterns, one fixed text", patterns arrive later | Binary search each pattern in `sa` |
| "smallest rotation", "last substring in dictionary order" | The answer is a position in suffix order |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| One pattern and one text | [KMP](02-kmp.md) or the [Z-algorithm](03-z-algorithm.md) | O(n + m) time, with much less code |
| Many patterns known first, the text arrives later | [Aho-Corasick](05-aho-corasick.md) | You preprocess the patterns, not the text |
| You only ask whether two substrings are equal | [Rolling hash](04-rabin-karp-and-rolling-hash.md) | O(1) per check on prefix hashes. A tiny collision risk remains |
| Letters may be skipped ("subsequence") | [LCS DP](../09-dynamic-programming/07-lcs-and-edit-distance.md) | A suffix array only handles pieces with no gaps |
| "palindromic substring" | [Palindromes and Manacher](01-palindromes-and-manacher.md) | There are direct methods for mirrored text |
| Characters are added one at a time, with an answer after each | [Suffix automaton](07-suffix-automaton-and-suffix-tree.md) | A new character can reorder the suffix array |
| Both strings have length at most about 2000, and you need their common substring | [Dynamic programming](../09-dynamic-programming/07-lcs-and-edit-distance.md) | An O(n * m) table is short and fast enough |

## 1. The idea in plain English

Think of the index at the back of a book. It is in alphabetical order, so you find a topic quickly. A suffix array is such an index for **every position** of a string.

Take `s = "banana"`. It has 6 suffixes, one for each start index.

```text
start  suffix            sorted    start  suffix   lcp with the line above
  0    banana              p=0       5    a        0 (no line above)
  1    anana               p=1       3    ana      1  "a"
  2    nana      sort      p=2       1    anana    3  "ana"
  3    ana       ---->     p=3       0    banana   0
  4    na                  p=4       4    na       0
  5    a                   p=5       2    nana     2  "na"
```

So `sa = [5, 3, 1, 0, 4, 2]`. You store only these numbers, not the suffix texts, so the array takes O(n) space.

**Dictionary order** (also called lexicographic order) compares character by character. If one word is a prefix of the other, the shorter word comes first. So `"ana"` comes before `"anana"`.

The **rank** of a suffix is its position in the sorted list. It is the inverse of `sa`: if `sa[p] = i`, then `rank[i] = p`. Here `rank = [3, 2, 5, 1, 4, 0]`.

### The block fact

Every substring is a prefix of some suffix. For example, `"nan"` is a prefix of `"nana"`. So substring questions become prefix questions on a **sorted** list.

In a sorted list, all words with the same prefix form one unbroken block. Here is why. Say `x < y < z` in dictionary order, and `x` and `z` both start with `P`. If `y` differed from `P` at some position, or ended before the end of `P`, then `y` would be smaller than both `x` and `z`, or larger than both. That cannot happen when `y` is between them. So `y` starts with `P` too.

## 2. Building the array by doubling

The slow way is to call `sort` and compare the suffixes as strings. One comparison can read n characters. On `"aaaa...a"` that gives O(n^2 log n) time.

**Doubling** avoids long comparisons. Sort the suffixes by their first 1 character, then 2, 4, 8.

The trick: the first `2 * len` characters of suffix `i` are two blocks of `len` characters. The first block starts at `i`. The second starts at `i + len`, and it is the first block of **another suffix**. The last round already gave both blocks a rank. So to compare two suffixes, you compare two pairs of numbers:

```text
key of suffix i = ( rank[i], rank[i + len] )      use -1 if i + len >= n
```

The -1 stands for "nothing here", and nothing sorts before any character. Equal pairs get the same new rank. A larger pair gets the next rank.

On `"banana"`, the first ranks are a = 0, b = 1, n = 2.

| i | Suffix | Rank by 1 char | Pair for 2 chars | Rank by 2 chars | Pair for 4 chars | Rank by 4 chars |
|---|---|---|---|---|---|---|
| 0 | banana | 1 | (1, 0) | 2 | (2, 3) | 3 |
| 1 | anana | 0 | (0, 2) | 1 | (1, 1) | 2 |
| 2 | nana | 2 | (2, 0) | 3 | (3, 3) | 5 |
| 3 | ana | 0 | (0, 2) | 1 | (1, 0) | 1 |
| 4 | na | 2 | (2, 0) | 3 | (3, -1) | 4 |
| 5 | a | 0 | (0, -1) | 0 | (0, -1) | 0 |

After the last column all 6 ranks are different, so the order is final. There are at most about log2(n) rounds, because the compared length doubles each time.

### The short version

If you call `sort` on the pairs in every round, you get O(log n) rounds of O(n log n) each, so O(n log^2 n) time. It is the easiest to write. See `suffixArray` in [P3](#p3-longest-repeated-substring-classic-medium), which P3 to P6 use. [P1](#p1-suffix-array-by-doubling-classic-medium) is the faster version.

## 3. The LCP array

The **longest common prefix** of two strings is the longest text that both start with. `lcp[p]` is that length for the sorted neighbours `sa[p-1]` and `sa[p]`. For `"banana"`, the last column of the picture in section 1 gives `lcp = [0, 1, 3, 0, 0, 2]`.

Neighbours are enough. For positions `p < q`, the common prefix length of the suffixes at `sa[p]` and `sa[q]` is the **minimum** of `lcp[p+1..q]`:

- All suffixes in between share what the two ends share (the block fact), so no value in that range is smaller than the answer.
- If every value in the range is at least L, then the first L characters stay the same from `p` to `q`. So the answer is at least the minimum.

For example, `ana` (p = 1) and `banana` (p = 3) share `min(lcp[2], lcp[3]) = min(3, 0) = 0` characters. [P2](#p2-kasai-lcp-classic-medium) builds the array in O(n).

## 4. Searching for a pattern

To find a pattern `q` in text `s`, look for the block of suffixes that start with `q`. Use two [binary searches](../04-sorting-searching/06-binary-search-basics.md):

1. Find the first position whose suffix, cut to the length of `q`, is **not smaller** than `q`.
2. Find the first position where that cut suffix is **larger** than `q`.

The block lies between the two. Here is the first search for `"ana"` in `"banana"`:

| low | high | mid | Cut suffix at mid | Decision |
|---|---|---|---|---|
| 0 | 6 | 3 | `ban` | not smaller, high = 3 |
| 0 | 3 | 1 | `ana` | not smaller, high = 1 |
| 0 | 1 | 0 | `a` | smaller, low = 1 |

The second search ends at 3. So the block is positions 1 and 2: `"ana"` appears at `sa[1] = 3` and `sa[2] = 1`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// All start indexes of a non-empty pattern in s, in increasing order. sa is the suffix array of s.
vector<int> findAll(const string& s, const vector<int>& sa, const string& pattern) {
    int m = (int)pattern.size();
    auto first = lower_bound(sa.begin(), sa.end(), pattern,
        [&](int start, const string& p) { return s.compare(start, m, p) < 0; });
    auto last = upper_bound(sa.begin(), sa.end(), pattern,
        [&](const string& p, int start) { return s.compare(start, m, p) > 0; });
    vector<int> starts(first, last);
    sort(starts.begin(), starts.end());
    return starts;
}

int main() {
    string s = "banana";
    vector<int> sa = {5, 3, 1, 0, 4, 2};
    assert((findAll(s, sa, "ana") == vector<int>{1, 3}));
    assert((findAll(s, sa, "banana") == vector<int>{0}));
    assert(findAll(s, sa, "nab").empty());
    assert(findAll(s, sa, "bananas").empty());             // longer than the text
    cout << "All tests passed\n";
}
```

For a pattern of length m, the searches cost O(m log n): each of the O(log n) steps compares up to m characters. Listing k matches in increasing order adds O(k log k) for the final sort. If you only need the count, return `last - first`.

## 5. Solved problems

### P1. Suffix array by doubling (Classic, Medium)

**Problem:** Return the suffix array of a string in O(n log n) time. The string may be empty.

**Example:** `"banana"` gives `[5, 3, 1, 0, 4, 2]`: "a", "ana", "anana", "banana", "na", "nana".

**Pattern:** Suffix array

**How to recognize it:** The task needs all suffixes in order, and the length is 10^5 or more.

**Brute force:** The slow way of section 2, O(n^2 log n).

**Key idea:** Keep the doubling rounds of section 2, but replace `sort` with two cheap steps.

- **Order by the second block for free.** Suffixes with an empty second block go first. The others follow the previous `sa`: if `j` comes next there and `j >= len`, then suffix `j - len` comes next here.
- **Then do a stable counting sort by the first block.** A [counting sort](../04-sorting-searching/04-non-comparison-sorts.md) counts each rank to find where its group begins. **Stable** means that equal items keep their order, so the second-block order survives inside each group.

**Dry run:** on `"banana"`. Sorted by the first character, `sa = [1, 3, 5, 0, 2, 4]`.

| len | Order by second block | `sa` after the counting sort | New rank of i = 0..5 |
|---|---|---|---|
| 1 | [5, 0, 2, 4, 1, 3] | [5, 1, 3, 0, 2, 4] | [2, 1, 3, 1, 3, 0] |
| 2 | [4, 5, 3, 1, 0, 2] | [5, 3, 1, 0, 4, 2] | [3, 2, 5, 1, 4, 0] |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<int> buildSuffixArray(const string& s) {
    int n = (int)s.size();
    if (n == 0) return {};
    vector<int> sa(n), rk(n), order(n);
    int classes = 256;  // every rank is in [0, classes)
    for (int i = 0; i < n; i++) rk[i] = (unsigned char)s[i];
    auto countingSort = [&]() {  // stable sort of `order` by rk, written into sa
        vector<int> slot(classes + 1, 0);
        for (int i : order) slot[rk[i] + 1]++;
        partial_sum(slot.begin(), slot.end(), slot.begin());  // slot[r]: where rank r begins
        for (int i : order) sa[slot[rk[i]]++] = i;
    };
    iota(order.begin(), order.end(), 0);
    countingSort();  // by the first character
    for (int len = 1;; len *= 2) {
        order.clear();
        for (int i = max(0, n - len); i < n; i++) order.push_back(i);  // empty second block
        for (int j : sa)
            if (j >= len) order.push_back(j - len);
        countingSort();
        auto second = [&](int i) { return i + len < n ? rk[i + len] : -1; };
        vector<int> nextRk(n, 0);
        for (int p = 1; p < n; p++) {
            int a = sa[p - 1], b = sa[p];
            nextRk[b] = nextRk[a] + (rk[a] != rk[b] || second(a) != second(b));
        }
        rk = nextRk;
        classes = rk[sa[n - 1]] + 1;
        if (classes == n) return sa;
    }
}

int main() {
    assert((buildSuffixArray("banana") == vector<int>{5, 3, 1, 0, 4, 2}));
    assert((buildSuffixArray("aaaa") == vector<int>{3, 2, 1, 0}));
    assert(buildSuffixArray("").empty());
    mt19937 rng(7);
    for (int test = 0; test < 3000; test++) {
        string s(rng() % 20, 'a');
        for (char& c : s) c += rng() % 3;
        vector<int> expected(s.size());
        iota(expected.begin(), expected.end(), 0);
        sort(expected.begin(), expected.end(),
             [&](int a, int b) { return s.substr(a) < s.substr(b); });
        assert(buildSuffixArray(s) == expected);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for a fixed alphabet: O(log n) rounds, and each counting sort and rank pass is O(n + 256). O(n) space.

### P2. Kasai LCP (Classic, Medium)

**Problem:** Given a string and its suffix array, return `lcp`, where `lcp[p]` is the common prefix length of the suffixes at `sa[p-1]` and `sa[p]`, and `lcp[0] = 0`.

**Example:** `"banana"` with `sa = [5, 3, 1, 0, 4, 2]` gives `[0, 1, 3, 0, 0, 2]`.

**Pattern:** Suffix array

**How to recognize it:** You have the suffix order, and you need how much text sorted neighbours share.

**Brute force:** Compare each pair of neighbours from the first character. On `"aaaa...a"` that is O(n^2) time.

**Key idea:** Handle the suffixes by **start index** (0, 1, 2 and so on), not in sorted order. Say suffix `i` shares `h > 0` characters with `j`, the suffix just before it in `sa`. Remove the first character from both. Suffix `j+1` still comes before suffix `i+1`, and they share `h-1` characters. By the minimum rule of section 3, the **direct** neighbour before `i+1` shares at least that much. So you start counting at `h-1`, not at 0.

**Dry run:** on `"banana"`.

| i | p = rank[i] | j = sa[p-1] | h at the start | h after matching | Written | h carried on |
|---|---|---|---|---|---|---|
| 0 | 3 | 1 | 0 | 0 | lcp[3] = 0 | 0 |
| 1 | 2 | 3 | 0 | 3 | lcp[2] = 3 | 2 |
| 2 | 5 | 4 | 2 | 2 | lcp[5] = 2 | 1 |
| 3 | 1 | 5 | 1 | 1 | lcp[1] = 1 | 0 |
| 4 | 4 | 0 | 0 | 0 | lcp[4] = 0 | 0 |
| 5 | 0 | none | 0 | 0 | lcp[0] stays 0 | 0 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<int> buildLcp(const string& s, const vector<int>& sa) {
    int n = (int)s.size();
    vector<int> rk(n), lcp(n, 0);
    for (int p = 0; p < n; p++) rk[sa[p]] = p;
    for (int i = 0, h = 0; i < n; i++) {
        if (rk[i] == 0) { h = 0; continue; }  // nothing stands before this suffix
        int j = sa[rk[i] - 1];
        while (i + h < n && j + h < n && s[i + h] == s[j + h]) h++;
        lcp[rk[i]] = h;
        if (h > 0) h--;  // the next suffix keeps at least this much
    }
    return lcp;
}

int main() {
    assert((buildLcp("banana", {5, 3, 1, 0, 4, 2}) == vector<int>{0, 1, 3, 0, 0, 2}));
    assert((buildLcp("aaaa", {3, 2, 1, 0}) == vector<int>{0, 1, 2, 3}));
    assert(buildLcp("", {}).empty());
    mt19937 rng(11);
    for (int test = 0; test < 3000; test++) {
        string s(rng() % 20, 'a');
        for (char& c : s) c += rng() % 3;
        int n = (int)s.size();
        vector<int> sa(n);
        iota(sa.begin(), sa.end(), 0);
        sort(sa.begin(), sa.end(), [&](int a, int b) { return s.substr(a) < s.substr(b); });
        vector<int> lcp = buildLcp(s, sa);
        for (int p = 1; p < n; p++) {
            string a = s.substr(sa[p - 1]), b = s.substr(sa[p]);
            assert(lcp[p] == mismatch(a.begin(), a.end(), b.begin(), b.end()).first - a.begin());
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time. `h` drops by at most 1 per index, so it drops at most n times in total. It never exceeds n, so it also rises at most 2n times. O(n) space.

### P3. Longest repeated substring (Classic, Medium)

**Problem:** Return a longest substring of an ASCII string that starts at two or more positions. The copies may overlap. Return `""` if nothing repeats.

**Example:** `"banana"` gives `"ana"`, which starts at 1 and at 3.

**Pattern:** Suffix array

**How to recognize it:** "Longest" plus "repeated" or "duplicate", inside **one** string.

**Brute force:** Take every pair of start positions and extend the match. O(n^3) time in the worst case.

**Key idea:** The answer is the largest value in `lcp`. Each `lcp` value is the length of a text that starts at two positions, so that text is repeated. In the other direction, a repeated substring is a prefix of two suffixes. The block between them in `sa` shares it, so some neighbour pair has an `lcp` at least that long.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<int> suffixArray(const string& s) {  // O(n log^2 n) build, plain ASCII only
    int n = (int)s.size();
    vector<int> sa(n), rk(s.begin(), s.end()), nx(n);  // first ranks: character codes
    iota(sa.begin(), sa.end(), 0);
    for (int len = 1; n > 1; len *= 2) {
        auto key = [&](int i) { return make_pair(rk[i], i + len < n ? rk[i + len] : -1); };
        sort(sa.begin(), sa.end(), [&](int a, int b) { return key(a) < key(b); });
        nx[sa[0]] = 0;  // a new array, because key() still reads the old ranks
        for (int p = 1; p < n; p++) nx[sa[p]] = nx[sa[p - 1]] + (key(sa[p - 1]) < key(sa[p]));
        rk = nx;
        if (rk[sa[n - 1]] == n - 1) break;
    }
    return sa;
}

vector<int> buildLcp(const string& s, const vector<int>& sa) {  // Kasai, P2
    int n = (int)s.size();
    vector<int> rk(n), lcp(n, 0);
    for (int p = 0; p < n; p++) rk[sa[p]] = p;
    for (int i = 0, h = 0; i < n; i++) {
        if (rk[i] == 0) { h = 0; continue; }
        int j = sa[rk[i] - 1];
        while (i + h < n && j + h < n && s[i + h] == s[j + h]) h++;
        lcp[rk[i]] = h;
        if (h > 0) h--;
    }
    return lcp;
}

string longestRepeated(const string& s) {
    vector<int> sa = suffixArray(s), lcp = buildLcp(s, sa);
    int start = 0, length = 0;
    for (int p = 1; p < (int)s.size(); p++)
        if (lcp[p] > length) { length = lcp[p]; start = sa[p]; }
    return s.substr(start, length);
}

int main() {
    assert(longestRepeated("banana") == "ana");
    assert(longestRepeated("abcd") == "");    // nothing repeats
    assert(longestRepeated("") == "");
    assert(longestRepeated("aaaa") == "aaa");  // overlapping copies count
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log^2 n) time for the build, then O(n) for Kasai and the scan. O(n) space. With the builder of P1 the total is O(n log n).

**Follow-up:** "The copies must not overlap." Binary search on the length L. Cut `sa` into blocks wherever `lcp < L`. L works if some block has `largest start - smallest start >= L`. With overlaps allowed, this is [LeetCode 1044](https://leetcode.com/problems/longest-duplicate-substring/), solved with hashing in [Rabin-Karp](04-rabin-karp-and-rolling-hash.md).

### P4. Count distinct substrings (Classic, Medium)

**Problem:** Count the different non-empty substrings of an ASCII string.

**Example:** `"aab"` has 5: "a", "b", "aa", "ab", "aab". The second "a" is not counted again.

**Pattern:** Suffix array

**How to recognize it:** "Number of **distinct** (or different) substrings". It is a count over all lengths at once.

**Brute force:** Put every substring into a hash set. There are O(n^2) of them, and hashing one costs up to O(n), so O(n^3) time on average, and O(n^3) space.

**Key idea:** The suffix at `sa[p]` has `n - sa[p]` prefixes. Exactly the first `lcp[p]` of them were seen earlier. They are prefixes of the previous suffix. A longer prefix that appeared anywhere earlier would also be in the previous suffix, by the block fact, and then `lcp[p]` would be larger. So the answer is `n(n+1)/2 - sum(lcp)`.

**Dry run:** on `"banana"`. For p = 0 to 5, the new prefixes `n - sa[p] - lcp[p]` are 1, 2, 2, 6, 2, 2. The total is 15.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<int> suffixArray(const string& s) {  // as in P3
    int n = (int)s.size();
    vector<int> sa(n), rk(s.begin(), s.end()), nx(n);
    iota(sa.begin(), sa.end(), 0);
    for (int len = 1; n > 1; len *= 2) {
        auto key = [&](int i) { return make_pair(rk[i], i + len < n ? rk[i + len] : -1); };
        sort(sa.begin(), sa.end(), [&](int a, int b) { return key(a) < key(b); });
        nx[sa[0]] = 0;
        for (int p = 1; p < n; p++) nx[sa[p]] = nx[sa[p - 1]] + (key(sa[p - 1]) < key(sa[p]));
        rk = nx;
        if (rk[sa[n - 1]] == n - 1) break;
    }
    return sa;
}

vector<int> buildLcp(const string& s, const vector<int>& sa) {  // Kasai, P2
    int n = (int)s.size();
    vector<int> rk(n), lcp(n, 0);
    for (int p = 0; p < n; p++) rk[sa[p]] = p;
    for (int i = 0, h = 0; i < n; i++) {
        if (rk[i] == 0) { h = 0; continue; }
        int j = sa[rk[i] - 1];
        while (i + h < n && j + h < n && s[i + h] == s[j + h]) h++;
        lcp[rk[i]] = h;
        if (h > 0) h--;
    }
    return lcp;
}

long long countDistinct(const string& s) {
    long long n = (long long)s.size();
    long long total = n * (n + 1) / 2;
    for (int common : buildLcp(s, suffixArray(s))) total -= common;
    return total;
}

int main() {
    assert(countDistinct("aab") == 5);
    assert(countDistinct("banana") == 15);
    assert(countDistinct("") == 0);
    assert(countDistinct("aaaa") == 4);
    assert(countDistinct(string(70000, 'a')) == 70000);  // the total before subtracting passes int
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log^2 n) time and O(n) space.

**Follow-up:** "Find the k-th smallest distinct substring." Walk `sa` in order. If `k` is at most the number of new substrings at `p`, return the first `lcp[p] + k` characters of that suffix. Otherwise subtract that number from `k`.

### P5. Longest common substring of two strings (Classic, Hard)

**Problem:** Given two strings of lowercase letters, return a longest substring that appears in both. Return `""` if they share no letter.

**Example:** `a = "abcd"`, `b = "zbc"` gives `"bc"`.

**Pattern:** Suffix array

**How to recognize it:** "Longest **common substring**" of two long strings, with no gaps.

**Brute force:** [DP](../09-dynamic-programming/07-lcs-and-edit-distance.md) over all pairs of end positions: O(n * m) time. For two strings of length 10^5 that is 10^10 cells.

**Key idea:** Build one array for `a + '#' + b`. The `#` is in neither string and appears once, so no common prefix can run across it. Take the largest `lcp` between neighbours that start in **different** strings.

Why are neighbours enough? Take the best pair, from `a` and from `b`, sharing L > 0 characters. Every suffix between them in `sa` shares them, so `#...` is not among them. Somewhere on that walk the source string changes, and the `lcp` there is at least L.

**Dry run:** `s = "abcd#zbc"`. Position 0 holds `#zbc`. A row counts if it and the row above start in different strings.

| p | Suffix | From | lcp[p] | Counts? | Best |
|---|---|---|---|---|---|
| 1 | abcd#zbc | a | 0 | no, lcp is 0 | 0 |
| 2 | bc | b | 0 | yes | 0 |
| 3 | bcd#zbc | a | 2 | yes | 2 |
| 4 | c | b | 0 | yes | 2 |
| 5 | cd#zbc | a | 1 | yes | 2 |
| 6 | d#zbc | a | 0 | no, both from a | 2 |
| 7 | zbc | b | 0 | yes | 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<int> suffixArray(const string& s) {  // as in P3
    int n = (int)s.size();
    vector<int> sa(n), rk(s.begin(), s.end()), nx(n);
    iota(sa.begin(), sa.end(), 0);
    for (int len = 1; n > 1; len *= 2) {
        auto key = [&](int i) { return make_pair(rk[i], i + len < n ? rk[i + len] : -1); };
        sort(sa.begin(), sa.end(), [&](int a, int b) { return key(a) < key(b); });
        nx[sa[0]] = 0;
        for (int p = 1; p < n; p++) nx[sa[p]] = nx[sa[p - 1]] + (key(sa[p - 1]) < key(sa[p]));
        rk = nx;
        if (rk[sa[n - 1]] == n - 1) break;
    }
    return sa;
}

vector<int> buildLcp(const string& s, const vector<int>& sa) {  // Kasai, P2
    int n = (int)s.size();
    vector<int> rk(n), lcp(n, 0);
    for (int p = 0; p < n; p++) rk[sa[p]] = p;
    for (int i = 0, h = 0; i < n; i++) {
        if (rk[i] == 0) { h = 0; continue; }
        int j = sa[rk[i] - 1];
        while (i + h < n && j + h < n && s[i + h] == s[j + h]) h++;
        lcp[rk[i]] = h;
        if (h > 0) h--;
    }
    return lcp;
}

string longestCommon(const string& a, const string& b) {
    string s = a + '#' + b;
    vector<int> sa = suffixArray(s), lcp = buildLcp(s, sa);
    int na = (int)a.size(), start = 0, length = 0;
    for (int p = 1; p < (int)s.size(); p++) {
        bool differentSides = (sa[p - 1] < na) != (sa[p] < na);
        if (differentSides && lcp[p] > length) { length = lcp[p]; start = sa[p]; }
    }
    return s.substr(start, length);
}

int main() {
    assert(longestCommon("abcd", "zbc") == "bc");
    assert(longestCommon("", "abc") == "");
    assert(longestCommon("abab", "x") == "");    // "ab" repeats, but only inside a
    assert(longestCommon("aaaa", "aa") == "aa");
    assert(longestCommon("zz", "zz") == "zz");
    cout << "All tests passed\n";
}
```

**Complexity:** with N = n + m + 1, O(N log^2 N) time and O(N) space.

If every character is possible in the input, use an integer array and a separator value outside the alphabet.

### P6. Lexicographically smallest rotation (Classic, Hard)

**Problem:** A rotation moves some characters from the front of an ASCII string to its end. Return the rotation that comes first in dictionary order.

**Example:** `"baca"` gives `"abac"`. The rotations are "baca", "acab", "caba" and "abac".

**Pattern:** Suffix array

**How to recognize it:** "Smallest rotation", or "start anywhere on a circle".

**Brute force:** Build all n rotations and keep the smallest. O(n^2) time.

**Key idea:** In `s + s`, the rotation that starts at `i < n` is the first n characters of suffix `i`. So walk the suffix array of `s + s` and take the first start below n. If two rotations differ, they differ within those n characters, so the suffix order agrees with the rotation order. For `"bacabaca"`, `sa` begins with 7, 3. Start 7 is too large (that suffix is only "a"). Start 3 gives `"abac"`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<int> suffixArray(const string& s) {  // as in P3
    int n = (int)s.size();
    vector<int> sa(n), rk(s.begin(), s.end()), nx(n);
    iota(sa.begin(), sa.end(), 0);
    for (int len = 1; n > 1; len *= 2) {
        auto key = [&](int i) { return make_pair(rk[i], i + len < n ? rk[i + len] : -1); };
        sort(sa.begin(), sa.end(), [&](int a, int b) { return key(a) < key(b); });
        nx[sa[0]] = 0;
        for (int p = 1; p < n; p++) nx[sa[p]] = nx[sa[p - 1]] + (key(sa[p - 1]) < key(sa[p]));
        rk = nx;
        if (rk[sa[n - 1]] == n - 1) break;
    }
    return sa;
}

string smallestRotation(const string& s) {
    int n = (int)s.size();
    string twice = s + s;
    for (int start : suffixArray(twice))
        if (start < n) return twice.substr(start, n);
    return "";  // only for an empty input
}

int main() {
    assert(smallestRotation("baca") == "abac");
    assert(smallestRotation("") == "");
    assert(smallestRotation("abab") == "abab");  // two equal smallest rotations
    assert(smallestRotation("aba") == "aab");    // wraps around the end
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log^2 n) time and O(n) space, because `s + s` has length only 2n.

**Follow-up:** "Can you do it in O(n)?" Yes. Compare two candidate starts, reading indexes modulo n. The loser skips past the matched characters, as in P7. Keep the two starts different. Stop when a start or the match length reaches n. The smaller start wins.

### P7. Last Substring in Lexicographical Order ([LeetCode 1163](https://leetcode.com/problems/last-substring-in-lexicographical-order/), Hard)

**Problem:** Given a non-empty string of lowercase letters (up to 4 * 10^5), return the substring that comes last in dictionary order.

**Example:** `s = "zbzc"` gives `"zc"`. It beats `"zbzc"`, because `c > b` at the second character.

**Pattern:** Two pointers: same direction, Suffix array

**How to recognize it:** "Last (or largest) substring". A longer string beats its own prefix, so the answer always runs to the end. It is a **suffix**.

**Brute force:** Compare every suffix with the best so far. On `"aaaa...a"` each comparison is long, so O(n^2) time.

**Key idea:** The answer is `s.substr(sa[n-1])`, but you do not need the whole order. Keep the best start `i`, a challenger `j > i`, and `k`, the number of characters they have matched.

- **Equal characters:** increase `k`.
- **The challenger is smaller:** every start `j+t`, for `t` from 0 to `k`, loses to `i+t`. The two share the next `k-t` characters and then `i+t` has the larger one. So jump to `j = j+k+1`.
- **The best is smaller:** in the same way, every start from `i` to `i+k` loses. All other starts below `j` lost earlier. So move `i` to `max(j, i+k+1)`, set `j = i+1`.

When `j+k` reaches n, suffix `j` is a prefix of suffix `i`, so it is smaller. Each later suffix `j+t` is likewise a prefix of suffix `i+t`, so it loses too. So `i` wins.

**Dry run:** on `"zbzc"`.

| i | j | k | s[i+k], s[j+k] | Action |
|---|---|---|---|---|
| 0 | 1 | 0 | z, b | challenger loses, j = 2 |
| 0 | 2 | 0 | z, z | equal, k = 1 |
| 0 | 2 | 1 | b, c | best loses, i = max(2, 2) = 2, j = 3 |
| 2 | 3 | 0 | z, c | challenger loses, j = 4 |

Now `j + k = 4 = n`, so the answer starts at 2.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    string lastSubstring(string s) {
        int n = (int)s.size();
        int i = 0, j = 1, k = 0;
        while (j + k < n) {
            if (s[i + k] == s[j + k]) {
                k++;
            } else if (s[i + k] > s[j + k]) {
                j += k + 1;  // starts j..j+k can never win
                k = 0;
            } else {
                i = max(j, i + k + 1);  // starts i..i+k can never win
                j = i + 1;
                k = 0;
            }
        }
        return s.substr(i);
    }
};

int main() {
    Solution solution;
    assert(solution.lastSubstring("zbzc") == "zc");
    assert(solution.lastSubstring("abab") == "bab");
    assert(solution.lastSubstring("leetcode") == "tcode");
    assert(solution.lastSubstring("a") == "a");
    assert(solution.lastSubstring("aaaa") == "aaaa");
    mt19937 rng(5);
    for (int test = 0; test < 3000; test++) {
        string s(1 + rng() % 20, 'a');
        for (char& c : s) c += rng() % 3;
        string expected;
        for (int start = 0; start < (int)s.size(); start++) expected = max(expected, s.substr(start));
        assert(solution.lastSubstring(s) == expected);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time. Every step raises `i + j + k`, and that sum stays below 2n. O(1) extra space, apart from the returned copy.

## Common pitfalls

1. **Sorting suffixes with `substr`.** Each comparison copies and reads up to n characters. Compare pairs of ranks.
2. **Updating ranks in place.** Later comparisons still need the old values. Fill a new array.
3. **Using 0 for an empty second block.** 0 can be a real rank, so `"a"` and `"aa"` could tie. Use -1.
4. **Mixing up the `lcp` index.** Here `lcp[p]` belongs to `sa[p-1]` and `sa[p]`. Some code uses `p` and `p+1`.
5. **A bad separator.** If `#` can appear in the input, a match can run across the join and look too long.
6. **`int` for substring counts.** `n(n+1)/2` is about 5 * 10^9 for n = 10^5. Use `long long`.
7. **Small steps in P7.** Moving a loser by only 1 costs O(n^2) on `"aaaa...ab"`. Jump by `k+1`.

## Practice list

- [ ] [Number of Distinct Substrings in a String](https://leetcode.com/problems/number-of-distinct-substrings-in-a-string/) (LeetCode 1698, Medium, Premium): P4.
- [ ] [Longest Repeating Substring](https://leetcode.com/problems/longest-repeating-substring/) (LeetCode 1062, Medium, Premium): the largest `lcp`.
- [ ] [Maximum Length of Repeated Subarray](https://leetcode.com/problems/maximum-length-of-repeated-subarray/) (LeetCode 718, Medium): P5 on integer arrays, or a simple DP.
- [ ] [Largest Merge Of Two Strings](https://leetcode.com/problems/largest-merge-of-two-strings/) (LeetCode 1754, Medium): take from the word whose remaining suffix is larger.
- [ ] [Orderly Queue](https://leetcode.com/problems/orderly-queue/) (LeetCode 899, Hard): for k = 1 it is P6.
- [ ] [Sum of Scores of Built Strings](https://leetcode.com/problems/sum-of-scores-of-built-strings/) (LeetCode 2223, Hard): only prefix matches are needed, so the [Z-algorithm](03-z-algorithm.md) is simpler.
- [ ] [Longest Common Subpath](https://leetcode.com/problems/longest-common-subpath/) (LeetCode 1923, Hard): join all paths with different separators, or binary search with hashing.

## Interview questions

<details>
<summary><strong>Q1. Why is Kasai's algorithm O(n), with a loop inside a loop?</strong></summary>

The inner loop only raises `h`. Between start indexes `h` drops by at most 1, and it never exceeds n. So it rises at most 2n times in total.

</details>

<details>
<summary><strong>Q2. How do you get the common prefix length of any two suffixes quickly?</strong></summary>

Find their positions with the rank array, say `p < q`. The answer is the minimum of `lcp[p+1..q]`. A [sparse table](../12-advanced-data-structures/04-sparse-table-and-rmq.md) answers that in O(1) after O(n log n) preparation.

</details>

<details>
<summary><strong>Q3. How would you find the longest substring that appears at least k times, for k of 2 or more?</strong></summary>

Its occurrences form a block in `sa`, so some k neighbouring entries share it. Their shared length is the minimum of the k-1 `lcp` values between them. Slide that window with a [monotonic queue](../05-core-patterns/13-monotonic-queue.md) and keep the largest minimum, in O(n) after the build.

</details>

<details>
<summary><strong>Q4. Suffix array or rolling hash for the longest repeated substring?</strong></summary>

Hashing with [binary search on the length](../04-sorting-searching/07-binary-search-on-answer.md) is O(n log n) on average and short to write, but you must verify equal hashes or accept a small error risk. The suffix array is exact and also answers order and counting questions, with more code.

</details>
