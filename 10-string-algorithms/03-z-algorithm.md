# Z-Algorithm

> **Level:** Advanced · **Priority:** T2 · **Time:** 150 min · **Read first:** [Strings from zero](../02-arrays-strings-hashing/02-strings-from-zero.md), [KMP](02-kmp.md) · **Next:** [Rabin-Karp and rolling hash](04-rabin-karp-and-rolling-hash.md)

The Z-algorithm answers one question for every position of a string: "how far does the text starting here repeat the beginning of the string?" It answers all positions together in O(n) time, and it is short enough to write from memory.

## Quick revision

- A **prefix** is a starting part of a string. A **suffix** is an ending part.
- `z[i]` is the length of the longest common prefix of `s` and the suffix that starts at `i`. In other words: how many characters from `i` match the start of `s`.
- Convention in this chapter: `z[0] = n`, because the whole string matches itself.
- The **Z-box** `[l, r)` is a matched piece found earlier, with the largest right end so far: `s[l..r-1]` equals `s[0..r-l-1]`.
- If `i < r`, position `i` copies from its **mirror** `i - l`: start with `z[i] = min(r - i, z[i - l])`.
- Then extend character by character. If the match ends past `r`, the new box is `[i, i + z[i])`.
- The loop starts at `i = 1`. The time is O(n), because every successful comparison in the extension pushes `r` to the right.
- **Pattern matching:** build `pattern + '#' + text`. A text position with `z[i] == m` is a match, where `m` is the pattern length. Its index in the text is `i - m - 1`.
- **Border** (a proper prefix that is also a suffix): the suffix at `i > 0` is a border exactly when `i + z[i] == n`.
- **Period** `p` with `0 < p < n` (`s[j] == s[j + p]` whenever both exist): true exactly when `p + z[p] == n`. `p = n` is always a period.
- The prefix of length `k` occurs at position `i` exactly when `z[i] >= k`.
- For common **suffixes**, run the same algorithm on the reversed string.
- Z looks **forward** from `i`. The KMP prefix function looks **back** from `i`.

## How to recognize it

Ask these four questions. If all four answers are yes, think of the Z array.

1. Do you compare pieces that start at **many different positions** with something?
2. Is that something always the **start** of one fixed string (the string itself, or one pattern)?
3. Is the match **exact and contiguous** (no skipped characters)?
4. Is comparing from every position one character at a time **too slow**, for example because `n` is 100,000 or more?

Question 2 is the key. Z never compares two pieces from the middle of a string. One side is always a prefix.

| Words in the problem | What they tell you |
|---|---|
| "longest common prefix of the string and each of its suffixes" | This is the Z array itself |
| "find all occurrences of the pattern in the text" | Z on `pattern + '#' + text` |
| "a prefix that is also a suffix" | Find positions with `i + z[i] == n` |
| "remove the first k characters, and the rest must match the start" | The same test, but only at positions `k, 2k, 3k, ...` |
| "made of repeated copies of a block", "smallest period" | The first `p` with `p + z[p] == n` |
| "how many times does each prefix appear" | Count the `z` values, then add them from long to short |
| "longest prefix of a that appears somewhere in b" | Z on `a + '#' + b`, then take the largest value in the part of `b` |
| "rotation", "cyclic shift" (move characters from the front to the end) | Search in `s + s` |
| "equal to the pattern after changing at most one character" | Z from the front and Z from the back |
| "subarrays with the same up and down shape" | Replace each pair of neighbors by 1 (up), 0 (same) or -1 (down), then run Z on those numbers |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| The text arrives one character at a time, and you must report a match at once | [KMP](02-kmp.md) | `z[i]` depends on characters after `i`. The KMP matcher only needs the characters already read. |
| Many patterns, one text | [Aho-Corasick](05-aho-corasick.md) | Z once per pattern reads the whole text again for every pattern. |
| Compare **any two** substrings, many times | [Rolling hash](04-rabin-karp-and-rolling-hash.md) or [suffix arrays](06-suffix-arrays-and-lcp.md) | Neither side has to be a prefix, so one Z array cannot answer it. |
| Longest substring that repeats **anywhere** | [Rolling hash](04-rabin-karp-and-rolling-hash.md) with binary search, or [suffix arrays](06-suffix-arrays-and-lcp.md) | The repeated piece may not touch the start. |
| Palindromes (pieces that read the same both ways) around every center | [Manacher](01-palindromes-and-manacher.md) | Manacher also uses a mirror and a box, but it compares two sides of a center. |
| Many separate words, with "starts with" questions | [Trie](../07-trees/13-trie.md) | You have a set of words, not the positions of one string. |
| Characters may be skipped (a subsequence) | [Two pointers](../05-core-patterns/02-two-pointers-same-direction.md) or [LCS](../09-dynamic-programming/07-lcs-and-edit-distance.md) | Z only matches contiguous characters. |

## 1. The idea in plain English

Think of a string of colored beads. At every bead you ask: "If I start reading here, how long does it look exactly like the start of the string?"

Take `s = "abxab"`. Start reading at index 3. You see `a`, `b`, and then the string ends. The start of the string is `a`, `b`, `x`. So 2 characters match, and `z[3] = 2`.

The trick that makes it fast: when you find that a long piece is a copy of the start, you have **already studied** that piece. You studied it when you were at the start. So you reuse those answers and do not read the characters again.

## 2. The Z array by hand

The **longest common prefix** of two strings is the longest start that both share. For `"abaa"` and `"abc"` it is `"ab"`, with length 2.

The **Z array** of a string `s` of length `n` has `n` numbers. `z[i]` is the length of the longest common prefix of `s` and the suffix of `s` that starts at index `i`.

```text
index   0  1  2  3  4  5  6
s       a  a  b  a  a  a  b
```

| i | Suffix at i | Compared with `aabaaab` | The match stops because | z[i] |
|---|---|---|---|---|
| 0 | `aabaaab` | the same string | (convention) | 7 |
| 1 | `abaaab` | `a` matches | `b` is not `a` | 1 |
| 2 | `baaab` | nothing matches | `b` is not `a` | 0 |
| 3 | `aaab` | `aa` matches | `a` is not `b` | 2 |
| 4 | `aab` | `aab` matches | the suffix ends | 3 |
| 5 | `ab` | `a` matches | `b` is not `a` | 1 |
| 6 | `b` | nothing matches | `b` is not `a` | 0 |

So `z = [7, 1, 0, 2, 3, 1, 0]`.

About `z[0]`: some books and some code set it to 0. We set it to `n`. Always check which convention a piece of code uses.

**The slow way** does exactly what the table did: for each `i`, compare from the beginning until a mismatch. On a string such as `"aaaa...a"`, every comparison runs to the end. That is about `n * n / 2` comparisons, so O(n^2). For `n = 100,000` it is about 5 billion.

## 3. The Z-box

Look at the table again. At `i = 4` we found that `s[4..6]` is `aab`, the same as `s[0..2]`.

```text
index   0  1  2  3  4  5  6
s       a  a  b  a  a  a  b
        [-----]     [-----]
        prefix      box: l = 4, r = 7
           ^           ^
        mirror 1     i = 5
```

Now we stand at `i = 5`. It is inside that copy. Because the two pieces are equal, the characters from index 5 up to the end of the box are the same as the characters from index 1 up to the end of the prefix. We already know `z[1] = 1`. So `z[5] = 1`, with no comparison at all.

**Definitions.** A **Z-box** `[l, r)` is a non-empty piece with `l >= 1` such that `s[l..r-1]` equals `s[0..r-l-1]`. The notation `[l, r)` means that `l` is inside and `r` is not. We always keep the box with the largest `r` found so far. At the start the box is empty: `l = r = 0`.

For a position `i`, the **mirror** is `i - l`: the place in the prefix that corresponds to `i`. There are three cases.

| Case | Condition | What you know | What you do |
|---|---|---|---|
| A. Outside | `i >= r` | Nothing | Compare from length 0 |
| B. Copy fits inside | `i < r` and `z[i - l] < r - i` | `z[i]` is exactly `z[i - l]` | Copy it. The first extra comparison fails |
| C. Copy reaches the edge | `i < r` and `z[i - l] >= r - i` | `z[i]` is at least `r - i` | Start at `r - i`, then compare past `r` |

**Why case B is exact.** Let `k = z[i - l]`. The match at the mirror stops because `s[i - l + k]` differs from `s[k]`. In case B, index `i - l + k` is less than `r - l`, so the box has a copy of that character at `s[i + k]`. So `s[i + k]` also differs from `s[k]`, and the match at `i` stops after exactly `k` characters.

**Why case C must stop copying at the edge.** The box tells you nothing about the characters at `r` and after. The mirror may match much further, but you cannot trust that here. So you take only `r - i` and check the rest yourself.

All three cases fit in two lines of code: start with `min(r - i, z[i - l])` if you are inside the box (otherwise 0), then extend while characters match.

## 4. The algorithm

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<int> zFunction(const string& s) {
    int n = (int)s.size();
    vector<int> z(n, 0);
    if (n == 0) return z;
    z[0] = n;
    int l = 0, r = 0;  // the box [l, r), empty at the start
    for (int i = 1; i < n; i++) {                   // never start at 0, see the pitfalls
        if (i < r) z[i] = min(r - i, z[i - l]);     // reuse, but never trust past r
        while (i + z[i] < n && s[z[i]] == s[i + z[i]]) z[i]++;
        if (i + z[i] > r) {                         // this match reaches furthest
            l = i;
            r = i + z[i];
        }
    }
    return z;
}

// The slow definition, used only to test the fast one.
vector<int> slowZ(const string& s) {
    int n = (int)s.size();
    vector<int> z(n, 0);
    for (int i = 0; i < n; i++)
        while (i + z[i] < n && s[z[i]] == s[i + z[i]]) z[i]++;
    return z;
}

int main() {
    assert(zFunction("aabaaab") == (vector<int>{7, 1, 0, 2, 3, 1, 0}));
    assert(zFunction("aaaa") == (vector<int>{4, 3, 2, 1}));
    assert(zFunction("abcd") == (vector<int>{4, 0, 0, 0}));
    assert(zFunction("a") == (vector<int>{1}));
    assert(zFunction("").empty());

    mt19937 rng(12345);
    for (int test = 0; test < 3000; test++) {
        string s(rng() % 30, 'a');
        for (char& c : s) c = (char)('a' + rng() % 2);  // two letters give many repeats
        assert(zFunction(s) == slowZ(s));
    }
    cout << "All tests passed\n";
}
```

### Dry run

On `s = "aabaaab"`. "Start" is the value taken from the box. "Added" counts the successful comparisons in the `while` loop.

| i | Box before | Case | Start | Added | z[i] | Box after |
|---|---|---|---|---|---|---|
| 1 | `[0, 0)` | A, outside | 0 | 1 | 1 | `[1, 2)` |
| 2 | `[1, 2)` | A, outside | 0 | 0 | 0 | `[1, 2)` |
| 3 | `[1, 2)` | A, outside | 0 | 2 | 2 | `[3, 5)` |
| 4 | `[3, 5)` | C: `z[1] = 1`, room `r - i = 1` | 1 | 2 | 3 | `[4, 7)` |
| 5 | `[4, 7)` | B: `z[1] = 1`, room 2 | 1 | 0 | 1 | `[4, 7)` |
| 6 | `[4, 7)` | B: `z[2] = 0`, room 1 | 0 | 0 | 0 | `[4, 7)` |

Row 4 is the interesting one. The box only promises 1 character. The loop then finds 2 more beyond the edge, and the box moves forward.

## 5. Why it is O(n)

There is a loop inside a loop, so count the comparisons in the `while` loop.

- **Failed comparisons:** each `i` has at most one, because a failure ends the loop. That is at most `n` in total.
- **Successful comparisons:** each one reads a character `s[i + z[i]]` at index `r` or further right. In case A this is true because `i >= r`. In case B there are no successes. In case C the loop starts exactly at index `r`. After the loop, `r` moves to the end of the new match. So every success pushes `r` at least one step right.

`r` never moves left and never passes `n`. So there are at most `n` successes. The total is at most about `2n` comparisons: **O(n) time**. The array uses **O(n) space**.

This is the same kind of argument as in a [sliding window](../05-core-patterns/05-sliding-window-variable.md): one pointer only moves forward, so its total movement is small.

## 6. Pattern matching: pattern + separator + text

The Z array only compares with the start of a string. So to find a pattern in a text, **put the pattern at the start**.

```text
pattern = "ab"   text = "abxab"   m = 2

combined index   0  1  2  3  4  5  6  7
combined         a  b  #  a  b  x  a  b
z                8  0  0  2  0  0  2  0
                          ^        ^
                       z == 2    z == 2
text index                0  1  2  3  4
```

At combined index `i` in the text part, `z[i]` is how many characters of the pattern match there. If it equals `m`, the whole pattern is there. The index in the text is `i - m - 1`, because the pattern and the separator take `m + 1` places. Here the matches are at text indexes 0 and 3.

**What the separator does.** It is a character that appears in neither string. It stops every match at length `m`: to go further, the text would need to contain `#`.

Leave it out and the values can grow past `m`. For `pattern = "aa"` and `text = "aaa"`, the string `"aaaaa"` has `z = [5, 4, 3, 2, 1]`. Text index 0 is at combined index 2, where `z = 3`. A test `z[i] == 2` misses this match. The test `z[i] >= 2` still works, but now the value no longer means "this much of the pattern matches here".

If no character is free, for example with arbitrary bytes, use a `vector<int>` and put a value such as `-1` between the two parts. Or skip the separator, look only at `i >= m`, and test `z[i] >= m`. The index in the text is then `i - m`.

The full program is [P1](#p1-pattern-search-with-the-z-array-classic-easy).

## 7. Compare with KMP

[KMP](02-kmp.md) is built on the **prefix function** `pi`. `pi[i]` is the length of the longest proper prefix of `s[0..i]` that is also a suffix of `s[0..i]`. (**Proper** means shorter than the whole piece.)

Here are both arrays for the same string.

```text
index   0  1  2  3  4  5  6
s       a  a  b  a  a  a  b
z       7  1  0  2  3  1  0
pi      0  1  0  1  2  2  3
```

- `z[4] = 3`: three characters **starting** at index 4 (`aab`) equal the start of the string.
- `pi[6] = 3`: three characters **ending** at index 6 (`aab`) equal the start of the string.

It is the same piece, seen from its two ends.

| Question | Z array | Prefix function (KMP) |
|---|---|---|
| The value at `i` talks about | a piece that starts at `i` | a piece that ends at `i` |
| First entry | `n` by our convention | 0 |
| Pattern test in `pattern#text` | `z[i] == m`, the match starts at `i` | `pi[i] == m`, the match ends at `i` |
| Text that arrives live | Poor fit: needs later characters | Good fit: one character at a time |
| Extra memory for matching | `O(n + m)` with the combined string | `O(m)` with the usual matcher |
| Total time | O(n + m) | O(n + m) |
| Natural questions | "What starts here?" | "What has just ended here?", automatons |

**Which should you use?** If both fit, use the one you can write without bugs. Choose Z when the question talks about positions where something **starts**. Choose KMP when the text is a stream, or when you need to know the longest partial match after each character, as in a [string automaton](08-finite-automata-and-regex.md).

**You can build `pi` from `z`.** If `z[i] = k`, then for every `j < k`, a prefix of length `j + 1` ends at index `i + j`. The longest piece ending at a position comes from the earliest start. So go through `i` from left to right and fill only the empty places. This takes O(n) time: each place is filled at most once, and each `i` stops at the first filled place.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<int> zFunction(const string& s) {
    int n = (int)s.size();
    vector<int> z(n, 0);
    if (n == 0) return z;
    z[0] = n;
    int l = 0, r = 0;
    for (int i = 1; i < n; i++) {
        if (i < r) z[i] = min(r - i, z[i - l]);
        while (i + z[i] < n && s[z[i]] == s[i + z[i]]) z[i]++;
        if (i + z[i] > r) { l = i; r = i + z[i]; }
    }
    return z;
}

vector<int> prefixFunction(const string& s) {
    vector<int> pi(s.size(), 0);
    for (int i = 1; i < (int)s.size(); i++) {
        int k = pi[i - 1];
        while (k > 0 && s[i] != s[k]) k = pi[k - 1];
        if (s[i] == s[k]) k++;
        pi[i] = k;
    }
    return pi;
}

vector<int> prefixFromZ(const vector<int>& z) {
    int n = (int)z.size();
    vector<int> pi(n, 0);
    for (int i = 1; i < n; i++) {
        for (int j = z[i] - 1; j >= 0; j--) {
            // An earlier start already filled this place, and all places from i up to it.
            if (pi[i + j] != 0) break;
            pi[i + j] = j + 1;
        }
    }
    return pi;
}

int main() {
    string s = "aabaaab";
    assert(prefixFunction(s) == (vector<int>{0, 1, 0, 1, 2, 2, 3}));
    assert(prefixFromZ(zFunction(s)) == prefixFunction(s));
    assert(prefixFromZ(zFunction("")).empty());

    mt19937 rng(7);
    for (int test = 0; test < 3000; test++) {
        string t(rng() % 25, 'a');
        for (char& c : t) c = (char)('a' + rng() % 2);
        assert(prefixFromZ(zFunction(t)) == prefixFunction(t));
    }
    cout << "All tests passed\n";
}
```

## 8. Prefix comparisons: what one Z array answers

Take `s = "abcabcab"`, with `n = 8`.

```text
index   0  1  2  3  4  5  6  7
s       a  b  c  a  b  c  a  b
z       8  0  0  5  0  0  2  0
```

After the O(n) build, each question below costs O(1) for one position or one length.

| Question | Test | In the example |
|---|---|---|
| How long is the common prefix of `s` and the suffix at `i`? | `z[i]` | at 3: length 5 |
| Does the prefix of length `k` occur at `i`? | `z[i] >= k` | `abc` is at 3, not at 6 |
| Is the suffix at `i > 0` a **border**? | `i + z[i] == n` | at 3 (`abcab`) and at 6 (`ab`) |
| Is `p` (with `0 < p < n`) a **period**? | `p + z[p] == n` | `p = 3` and `p = 6` |
| Is `s` made of copies of its first `p < n` characters? | `n % p == 0` and `z[p] == n - p` | no for `p = 3`: 8 is not divisible by 3 |
| Which is smaller in dictionary order, `s` or the suffix at `i > 0`? | see below | |

**Border and period.** A **border** is a proper prefix that is also a suffix. A number `p` is a **period** if `s[j] == s[j + p]` for every `j` with `j + p < n`. Written side by side, that condition says: the suffix starting at `p` equals the prefix of length `n - p`. So `p` is a period exactly when `z[p] == n - p`. The smallest period is the first such `p`. If there is none, it is `n`.

**Dictionary order.** Let `i > 0` and `c = z[i]`. If `i + c == n`, the suffix ran out first, so it is a prefix of `s` and it is smaller. Otherwise the first difference is between `s[i + c]` and `s[c]`. Compare those two characters. In the example, the suffix at 3 is smaller than `s`. The suffix at 1 starts with `b`, so it is larger.

**Two different strings.** For `a` and `b`, build `a + '#' + b`. The value at the place of `b[j]` is the length of the common prefix of `a` and the suffix of `b` that starts at `j`.

**Common suffixes.** Reverse the string. Prefixes become suffixes. `z` of the reversed string tells you, for each end position, how far you can walk backwards while matching the end of the original.

**Both directions: one wrong character.** Take a piece `w` of the text with the same length `m` as the pattern `p`. Let `f` be the length of their common prefix and `b` the length of their common suffix. Then `w` differs from `p` in **at most one** position exactly when `f + b >= m - 1`.

```text
p = a b c d     w = a b x d     f = 2, b = 1, f + b = 3 >= 3    yes
p = a b c d     w = a x y d     f = 1, b = 1, f + b = 2 <  3    no
```

If there is at most one wrong position, everything before it counts in `f` and everything after it counts in `b`. So the sum is at least `m - 1`. In the other direction, `f` matching characters at the front and `b` at the back cover at least `m - 1` positions when `f + b >= m - 1`. So at most one position can be wrong. You get `f` from Z on `p#text`, and `b` from Z on the two reversed strings.

## 9. Solved problems

### P1. Pattern search with the Z array (Classic, Easy)

**Problem:** Return every index of `text` where `pattern` starts, including overlapping matches. The pattern is not empty, and neither string contains `#`.

**Example:** `text = "ababab"`, `pattern = "abab"` gives `[0, 2]`. The two matches share the characters at indexes 2 and 3.

**Pattern:** Z-algorithm

**How to recognize it:** "Every occurrence" of one exact pattern. Each possible start in the text must be compared with the **start** of the pattern, and that is the question Z answers.

**Brute force:** Try every start and compare up to `m` characters. O(n * m) time for a text of length `n`, which is too slow when both are long and repeat a lot.

**Key idea:** Build `pattern + '#' + text`. Every position of the text part with `z[i] == m` is a match.

**Dry run:** the combined string is `abab#ababab`, and `m = 4`. Inside the pattern part, only `z[2] = 2` is not zero, apart from `z[0]`. So the box is `[2, 4)` when the text part begins.

| i | Text index | Rest of the string | Box before | Start + added | z[i] | Match? |
|---|---|---|---|---|---|---|
| 5 | 0 | `ababab` | `[2, 4)` | 0 + 4 | 4 | yes |
| 6 | 1 | `babab` | `[5, 9)` | 0 + 0 | 0 | no |
| 7 | 2 | `abab` | `[5, 9)` | 2 + 2 | 4 | yes |
| 8 | 3 | `bab` | `[7, 11)` | 0 + 0 | 0 | no |
| 9 | 4 | `ab` | `[7, 11)` | 2 + 0 | 2 | no |
| 10 | 5 | `b` | `[7, 11)` | 0 + 0 | 0 | no |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<int> zFunction(const string& s) {
    int n = (int)s.size();
    vector<int> z(n, 0);
    if (n == 0) return z;
    z[0] = n;
    int l = 0, r = 0;
    for (int i = 1; i < n; i++) {
        if (i < r) z[i] = min(r - i, z[i - l]);
        while (i + z[i] < n && s[z[i]] == s[i + z[i]]) z[i]++;
        if (i + z[i] > r) { l = i; r = i + z[i]; }
    }
    return z;
}

// pattern must not be empty, and '#' must appear in neither string.
vector<int> findAll(const string& text, const string& pattern) {
    int m = (int)pattern.size();
    string combined = pattern + '#' + text;
    vector<int> z = zFunction(combined);
    vector<int> starts;
    for (int i = m + 1; i < (int)combined.size(); i++) {
        if (z[i] == m) starts.push_back(i - m - 1);  // remove the pattern and the separator
    }
    return starts;
}

int main() {
    assert(findAll("ababab", "abab") == (vector<int>{0, 2}));
    assert(findAll("aaaa", "aa") == (vector<int>{0, 1, 2}));  // overlapping matches
    assert(findAll("abc", "abc") == (vector<int>{0}));
    assert(findAll("ab", "abc").empty());                     // pattern longer than text
    assert(findAll("", "a").empty());
    assert(findAll("abababc", "ababc") == (vector<int>{2}));  // a near match comes first
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + m) time, because the Z array of a string of length `n + m + 1` takes linear time. O(n + m) space for the combined string and the array.

**Edge cases:** a pattern longer than the text; a pattern equal to the text; overlapping matches; an empty text.

**Follow-up:** "Can you use only O(m) extra memory?" Yes. No value in the text part is larger than `m`, so the mirror of a text position always falls inside the pattern part. Store `z` for the pattern only, keep the current box, and read the text without building the combined string.

### P2. Count how often each prefix occurs (Classic, Medium)

**Problem:** For a string `s` of length `n`, and for every `k` from 1 to `n`, count the positions where the prefix of length `k` appears in `s`. Overlapping appearances count.

**Example:** `s = "ababa"` gives `[3, 2, 2, 1, 1]`. For instance `"a"` appears at 0, 2 and 4, and `"aba"` appears at 0 and 2.

**Pattern:** Z-algorithm, Prefix and suffix scan

**How to recognize it:** "How many times does each **prefix** appear." Each appearance is a position whose suffix begins like `s` itself.

**Brute force:** For each length, try each start and compare. There are about `n` lengths, `n` starts and `n` characters, so O(n^3) time.

**Key idea:** Position `i` holds the prefixes of lengths `1` to `z[i]`, and no longer ones. So the answer for `k` is the number of positions with `z[i] >= k`. Count how many positions have each exact value, then add from the largest `k` down.

**Dry run:** `s = "ababa"` has `z = [5, 0, 3, 0, 1]`.

| k | Positions with `z[i] == k` | Running total = answer for k |
|---|---|---|
| 5 | 0 | 1 |
| 4 | none | 1 |
| 3 | 2 | 2 |
| 2 | none | 2 |
| 1 | 4 | 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<int> zFunction(const string& s) {
    int n = (int)s.size();
    vector<int> z(n, 0);
    if (n == 0) return z;
    z[0] = n;  // position 0 holds every prefix, so this convention is needed here
    int l = 0, r = 0;
    for (int i = 1; i < n; i++) {
        if (i < r) z[i] = min(r - i, z[i - l]);
        while (i + z[i] < n && s[z[i]] == s[i + z[i]]) z[i]++;
        if (i + z[i] > r) { l = i; r = i + z[i]; }
    }
    return z;
}

// result[k - 1] is the number of occurrences of the prefix of length k.
vector<int> prefixCounts(const string& s) {
    int n = (int)s.size();
    vector<int> z = zFunction(s);
    vector<int> exact(n + 1, 0);  // exact[v] = number of positions with z == v
    for (int value : z) exact[value]++;
    vector<int> result(n);
    int atLeast = 0;
    for (int k = n; k >= 1; k--) {
        atLeast += exact[k];      // a position with z >= k holds the prefix of length k
        result[k - 1] = atLeast;
    }
    return result;
}

int main() {
    assert(prefixCounts("ababa") == (vector<int>{3, 2, 2, 1, 1}));
    assert(prefixCounts("aaaa") == (vector<int>{4, 3, 2, 1}));
    assert(prefixCounts("abcd") == (vector<int>{1, 1, 1, 1}));
    assert(prefixCounts("abacaba") == (vector<int>{4, 2, 2, 1, 1, 1, 1}));
    assert(prefixCounts("").empty());
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time: one Z array, one pass to count and one pass to add up. O(n) space.

**Edge cases:** every character the same; no repeated first character (all answers are 1); an empty string.

**Follow-up:** "Count each prefix of `p` inside another text `t`." Build `p + '#' + t` and count only the values in the text part.

### P3. Sum of Scores of Built Strings ([LeetCode 2223](https://leetcode.com/problems/sum-of-scores-of-built-strings/), Hard)

**Problem:** A string `s` is built by adding one character at a time to the front, so the string after `i` steps is the suffix of `s` of length `i`. The score of such a string is the length of its longest common prefix with `s`. Return the sum of all `n` scores, where `n` is at most 100,000.

**Example:** `s = "babab"` gives `9`. The suffixes `babab`, `abab`, `bab`, `ab` and `b` score 5, 0, 3, 0 and 1.

**Pattern:** Z-algorithm

**How to recognize it:** Remove the story about building. The strings are just all suffixes of `s`. "Longest common prefix of a suffix and the whole string" is the definition of `z[i]`.

**Brute force:** Compare every suffix with `s` character by character. O(n^2) time in the worst case. For 100,000 equal letters that is about 5 billion comparisons.

**Key idea:** The answer is the sum of the Z array, with `z[0] = n` included. The sum can be `n * (n + 1) / 2`, about 5 billion, so it needs `long long`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    long long sumScores(string s) {
        int n = (int)s.size();
        vector<int> z(n, 0);
        long long total = n;  // the whole string scores n against itself
        int l = 0, r = 0;
        for (int i = 1; i < n; i++) {
            if (i < r) z[i] = min(r - i, z[i - l]);
            while (i + z[i] < n && s[z[i]] == s[i + z[i]]) z[i]++;
            if (i + z[i] > r) { l = i; r = i + z[i]; }
            total += z[i];
        }
        return total;
    }
};

int main() {
    Solution solution;
    assert(solution.sumScores("babab") == 9);       // 5 + 0 + 3 + 0 + 1
    assert(solution.sumScores("azbazbzaz") == 14);  // 9 + 3 + 2
    assert(solution.sumScores("a") == 1);
    assert(solution.sumScores("abc") == 3);         // only the whole string scores
    assert(solution.sumScores(string(100000, 'a')) == 5000050000LL);  // too big for int
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time for the Z array. O(n) space for the array.

**Edge cases:** one character; no character equal to the first one except the first; all characters equal.

**Follow-up:** "Can you solve it with hashing?" Yes. For each suffix, binary search the length of the common prefix, and compare prefix hashes ([rolling hash](04-rabin-karp-and-rolling-hash.md)). That is O(n log n), and a hash collision (two different pieces with the same hash) can make it wrong, so Z is better here.

### P4. Minimum Time to Revert Word to Initial State II ([LeetCode 3031](https://leetcode.com/problems/minimum-time-to-revert-word-to-initial-state-ii/), Hard)

**Problem:** Every second you remove the first `k` characters of `word` and add any `k` characters to its end. Return the smallest time greater than zero at which the word can equal the original again. The length `n` is at most 1,000,000, and `1 <= k <= n`.

**Example:** `word = "abacaba"`, `k = 3` gives `2`. After one second the word is `caba` plus 3 new characters, so it starts with `c`. After two seconds only the last `a` of the original is left, and `word` starts with `a`.

**Pattern:** Z-algorithm

**How to recognize it:** The new characters are free, so only the **surviving** part of the original matters. It now stands at the front, so it must equal a prefix of `word`. "Is the suffix at this position also a prefix" is a Z question.

**Brute force:** For each time, compare the surviving suffix with the prefix. There are up to `n / k` times and each comparison costs up to O(n), so O(n^2 / k). With `k = 1` that is O(n^2).

**Key idea:** After `t` seconds, let `cut = t * k`.

- If `cut < n`, the word is `word[cut..n-1]` followed by `cut` new characters. You may choose the new ones to be whatever is needed. So it works exactly when the suffix at `cut` is a prefix: `cut + z[cut] == n`.
- If `cut >= n`, no original character is left. You can choose all of them. So the first such time, `ceil(n / k)`, always works.

**Dry run:** `word = "abcbabcd"`, `k = 2`, so `z = [8, 0, 0, 0, 3, 0, 0, 0]`.

| t | cut | Surviving part | z[cut] | Needed: `n - cut` | Works? |
|---|---|---|---|---|---|
| 1 | 2 | `cbabcd` | 0 | 6 | no |
| 2 | 4 | `abcd` | 3 | 4 | no, the last `d` differs |
| 3 | 6 | `cd` | 0 | 2 | no |
| 4 | 8 | nothing | | | yes, every character is new |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minimumTimeToInitialState(string word, int k) {
        int n = (int)word.size();
        vector<int> z(n, 0);
        int l = 0, r = 0;
        for (int i = 1; i < n; i++) {
            if (i < r) z[i] = min(r - i, z[i - l]);
            while (i + z[i] < n && word[z[i]] == word[i + z[i]]) z[i]++;
            if (i + z[i] > r) { l = i; r = i + z[i]; }
        }
        for (int cut = k; cut < n; cut += k) {
            if (cut + z[cut] == n) return cut / k;  // the surviving part is a prefix
        }
        return (n + k - 1) / k;                     // all original characters are gone
    }
};

// Compares substrings directly. Used only to test the fast version.
int slowTime(const string& word, int k) {
    int n = (int)word.size();
    int t = 1;
    while (t * k < n && word.substr(t * k) != word.substr(0, n - t * k)) t++;
    return t;
}

int main() {
    Solution solution;
    assert(solution.minimumTimeToInitialState("abacaba", 3) == 2);
    assert(solution.minimumTimeToInitialState("abacaba", 4) == 1);
    assert(solution.minimumTimeToInitialState("abcbabcd", 2) == 4);  // z[4] = 3 is one short
    assert(solution.minimumTimeToInitialState("a", 1) == 1);
    assert(solution.minimumTimeToInitialState("abcab", 2) == 3);     // border at 3 is not a multiple of 2

    mt19937 rng(2024);
    for (int test = 0; test < 3000; test++) {
        string word(1 + rng() % 20, 'a');
        for (char& c : word) c = (char)('a' + rng() % 2);
        int k = 1 + (int)(rng() % word.size());
        assert(solution.minimumTimeToInitialState(word, k) == slowTime(word, k));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time: the Z array is linear and the loop over `cut` has at most `n / k` steps. O(n) space.

**Edge cases:** `k = n` (the answer is 1); no suffix is a prefix (the answer is `ceil(n / k)`); a suitable suffix that starts at a position which is not a multiple of `k`.

**Follow-up:** "What if you must add back exactly the characters you removed?" Then each second rotates the word. Let `d` be the shortest block length such that the word is copies of that block: the first `p < n` with `n % p == 0` and `z[p] == n - p`, or `n` if there is none. The word returns when `t * k` is a multiple of `d`, so `t = d / gcd(d, k)`.

## Common pitfalls

1. **Copying past the box.** `z[i] = z[i - l]` is wrong when the mirror value is larger than `r - i`. On `"aaaa"` the box `[1, 4)` is built at `i = 1`. At `i = 2` the mirror value is 3, but only 2 characters are left. Fix: `min(r - i, z[i - l])`.
2. **Starting the loop at `i = 0`.** The first step then makes the box `[0, n)`. Every later position is its own mirror, copies 0, and the box never changes again. The answers stay correct, but the time becomes O(n^2). Fix: set `z[0]` separately and start at 1.
3. **Mixing two box styles.** Here `r` is one past the box, so the test is `i < r` and the room is `r - i`. Other code stores the last index inside the box, and uses `r - i + 1`. Both work. A mix of them trusts a character that was never compared.
4. **Not checking `z[0]`.** If the code you remember leaves `z[0] = 0`, a sum such as P3 is short by `n`, and the prefix counts of P2 miss position 0.
5. **No separator, but testing `z[i] == m`.** Matches are missed when `z[i]` grows past `m`. Fix: add a separator that appears in neither string, or test `z[i] >= m`.
6. **Wrong index in the text.** With a separator the text index is `i - m - 1`, not `i - m`.
7. **Wrong border test.** `z[i] > 0` or `z[i] >= k` does not mean that the suffix is a prefix. It must reach the end: `i + z[i] == n`.
8. **Adding Z values in an `int`.** The sum can be about `n * n / 2`. Use `long long`.

## Practice list

- [ ] [Rotate String](https://leetcode.com/problems/rotate-string/) (LeetCode 796, Easy): check the lengths, then search `goal` in `s + s`.
- [ ] [Repeated Substring Pattern](https://leetcode.com/problems/repeated-substring-pattern/) (LeetCode 459, Easy): look for `p < n` that divides `n` with `z[p] == n - p`.
- [ ] [Minimum Time to Revert Word to Initial State I](https://leetcode.com/problems/minimum-time-to-revert-word-to-initial-state-i/) (LeetCode 3029, Medium): P4 with tiny limits. Write the direct version, then the Z version.
- [ ] [Find Beautiful Indices in the Given Array I](https://leetcode.com/problems/find-beautiful-indices-in-the-given-array-i/) (LeetCode 3006, Medium): find all starts of both patterns, then walk the two sorted lists.
- [ ] [Longest Happy Prefix](https://leetcode.com/problems/longest-happy-prefix/) (LeetCode 1392, Hard): the first `i >= 1` with `i + z[i] == n` gives the longest border.
- [ ] [Shortest Palindrome](https://leetcode.com/problems/shortest-palindrome/) (LeetCode 214, Hard): build `s + '#' + reversed s` and find the longest suffix that is also a prefix.
- [ ] [Maximum Deletions on a String](https://leetcode.com/problems/maximum-deletions-on-a-string/) (LeetCode 2430, Hard): a DP from right to left, with one Z array for each suffix.
- [ ] [Count Prefix and Suffix Pairs II](https://leetcode.com/problems/count-prefix-and-suffix-pairs-ii/) (LeetCode 3045, Hard): Z finds the borders of each word, and a trie remembers the earlier words.
- [ ] [Number of Subarrays That Match a Pattern II](https://leetcode.com/problems/number-of-subarrays-that-match-a-pattern-ii/) (LeetCode 3036, Hard): turn `nums` into -1, 0 and 1, then search with a `vector<int>` and a separator such as 2.
- [ ] [Find the Occurrence of First Almost Equal Substring](https://leetcode.com/problems/find-the-occurrence-of-first-almost-equal-substring/) (LeetCode 3303, Hard): one Z array from the front and one from the back.
- [ ] [Find Beautiful Indices in the Given Array II](https://leetcode.com/problems/find-beautiful-indices-in-the-given-array-ii/) (LeetCode 3008, Hard): like 3006, but now the search must be linear.

## Interview questions

<details>
<summary><strong>Q1. There is a loop inside a loop. Why is the Z algorithm O(n)?</strong></summary>

Each position has at most one failed comparison. Every successful comparison reads a character at or beyond the right edge `r` of the box, and then `r` moves past it. `r` never moves back and cannot pass `n`. So there are at most `n` comparisons of each kind, about `2n` in total.

</details>

<details>
<summary><strong>Q2. Why do you take the minimum of <code>z[i - l]</code> and <code>r - i</code>?</strong></summary>

The box only proves that the characters before `r` are a copy of part of the prefix. So the mirror's answer can be trusted for at most `r - i` characters. If the mirror value is smaller, it is exact, because its mismatch is copied too. If it reaches the edge, I keep `r - i` and compare the next characters myself.

</details>

<details>
<summary><strong>Q3. When would you choose Z over KMP?</strong></summary>

Both match a pattern in O(n + m). I choose Z when the question is about what starts at each position, such as common prefixes with suffixes. I choose KMP when the text arrives one character at a time, or when I need the longest partial match that ends at each character.

</details>

<details>
<summary><strong>Q4. Do you really need the separator?</strong></summary>

Not for correctness, if I look only at positions `i >= m` of `pattern + text`, test `z[i] >= m`, and report `i - m`. With a separator no value in the text part can exceed `m`, so `z[i]` means exactly how much of the pattern matches at that place. It also means I only have to store the values of the pattern part. A likely follow-up is how to choose it: any value that cannot appear in the input.

</details>

<details>
<summary><strong>Q5. How do you test whether a string is made of one repeated block?</strong></summary>

I try every block length `p < n` that divides `n`. The string is made of copies of its first `p` characters exactly when the suffix at `p` equals the prefix of length `n - p`, that is `z[p] == n - p`. One Z array answers all lengths, so the total time is O(n).

</details>

<details>
<summary><strong>Q6. Rolling hash can also compare prefixes. Why use Z?</strong></summary>

Z gives all prefix lengths in O(n) and is always correct. With hashing I would binary search each length, which is O(n log n), and a collision can give a wrong answer. Hashing is the better tool when I must compare two substrings that both start in the middle.

</details>
