# KMP String Matching

> **Level:** Intermediate · **Priority:** T1 · **Time:** 210 min · **Read first:** [Strings from zero](../02-arrays-strings-hashing/02-strings-from-zero.md) · **Next:** [Z-algorithm](03-z-algorithm.md)

KMP (named after Knuth, Morris and Pratt) finds a short string inside a long string without ever moving backwards in the long string. Its helper table, the prefix function, also answers questions about repetition inside one string.

## Quick revision

- The **text** (length `n`) is where you search. The **pattern** (length `m`) is what you search for. A match must be a **substring**, a part with no gaps.
- A **prefix** is a starting part of a string. A **suffix** is an ending part. **Proper** means shorter than the whole string.
- A **border** is a proper prefix that is also a suffix. `"aba"` is a border of `"ababa"`.
- **Prefix function:** `pi[i]` is the length of the longest border of `pattern[0..i]`. It is also called the failure table, or LPS (longest prefix suffix).
- **Build:** start with `k = pi[i-1]`. While `k > 0` and `p[i] != p[k]`, set `k = pi[k-1]`. If `p[i] == p[k]`, do `k++`. Store `pi[i] = k`.
- **Match:** the same loop over the text, where `j` is the number of pattern characters matched. When `j == m`, report start `i - m + 1`, then set `j = pi[m-1]`.
- **Time O(n + m), extra space O(m).** `j` rises at most once per text character, and every fallback lowers it.
- **Shortcut:** compute `pi` of `pattern + '#' + text`. A value equal to `m` marks the **end** of a match.
- **Longest proper prefix that is also a suffix** of `s`: its length is `pi[n-1]`.
- **All borders**, longest first: `pi[n-1]`, then `pi[k-1]` for each length `k` you found, until 0.
- **Smallest period:** `p = n - pi[n-1]`.
- `s` is one block repeated two or more times exactly when `p < n` and `n % p == 0`.
- **Boyer-Moore, bad character rule:** compare from the right end. On a mismatch at pattern index `j` with text character `c`, shift by `max(1, j - last[c])`, where `last[c]` is the last index of `c` in the pattern, or -1.
- Boyer-Moore can skip most of the text when the pattern is long and the **alphabet** (the set of possible characters) is large. With only the bad character rule, its worst case is O(n * m).

## How to recognize it

Ask these four questions. If all four answers are yes, use KMP matching.

1. Do you look for **one** fixed string (or list of values) inside another?
2. Must the match be **exact** and **contiguous**?
3. Can the strings be so long that `n * m` steps are too slow (about 100 million or more)?
4. Is the question about **where** the pattern matches, or how much of it is matched after each character?

A second family of problems has no text at all. If the question compares the **start** of a string with its **end**, or asks whether a string **repeats itself**, compute `pi` of that one string.

| Words in the problem | What they tell you |
|---|---|
| "first occurrence of needle in haystack", "find all occurrences" | Plain KMP matching |
| "is b a substring of a repeated several times" | Match against the repeated string, without building a huge one |
| "prefix that is also a suffix", "happy prefix", "border" | `pi[n-1]` |
| "made of copies of one substring", "smallest repeating unit", "period" | `p = n - pi[n-1]`, then check `n % p` |
| "is goal a rotation of s" (move characters from the front to the end) | Check equal lengths, then search `goal` in `s + s` |
| "longest suffix of a that is a prefix of b" (to glue two strings) | Run the matcher of `b` over `a`. The `j` after the last character gives the overlap (section 7) |
| "the characters arrive one at a time", "report as soon as the word appears" | The KMP matcher keeps one number between characters |
| "subarray with the same shape" (rises and falls) | Turn the array into a list of changes, then run KMP on those numbers |
| "count strings of length n that do not contain the word" | The state of a DP is `j`. See [finite automata](08-finite-automata-and-regex.md) |
| "remove every occurrence of the word, again and again" | KMP plus a [stack](../03-linked-lists-stacks-queues/05-stack-from-zero.md) that remembers `j` after each kept character |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Many patterns to find in one text | [Aho-Corasick](05-aho-corasick.md) | KMP once per pattern reads the whole text again each time. |
| "common prefix of the string and the suffix **starting** at each index" | [Z-algorithm](03-z-algorithm.md) | The Z array answers "what starts here". `pi` answers "what ends here". |
| Compare **any two** substrings, many times | [Rolling hash](04-rabin-karp-and-rolling-hash.md) or [suffix arrays](06-suffix-arrays-and-lcp.md) | KMP only compares things with a prefix of one fixed string. |
| One fixed text, many later queries | [Suffix arrays](06-suffix-arrays-and-lcp.md) or [suffix automaton](07-suffix-automaton-and-suffix-tree.md) | You prepare the text once, instead of reading it for every query. |
| Characters may be skipped (a **subsequence**) | [Two pointers](../05-core-patterns/02-two-pointers-same-direction.md) or [LCS](../09-dynamic-programming/07-lcs-and-edit-distance.md) | A KMP match has no gaps. |
| Any **order** of the letters ("find all anagrams") | [Fixed sliding window](../05-core-patterns/04-sliding-window-fixed.md) | Only the letter counts matter, not the positions. |
| Wildcards such as `.` or `*` | [Finite automata and regex](08-finite-automata-and-regex.md) | KMP needs exact equality. With wildcards, its fallback table is no longer correct. |
| "at most one changed character" | [Z-algorithm](03-z-algorithm.md), from the front and from the back | The KMP matcher only follows exact matches, so one wrong character makes it fall back. |
| "minimum number of edits" (insert, delete, replace) | [LCS and edit distance](../09-dynamic-programming/07-lcs-and-edit-distance.md) | The two strings need not line up position by position. |
| "longest palindromic substring" | [Palindromes and Manacher](01-palindromes-and-manacher.md) | A palindrome mirrors around a center. It is not a search for a fixed pattern. |
| "which words start with this prefix" | [Trie](../07-trees/13-trie.md) | You have a set of words, not one long text. |

## 1. The idea in plain English

Think of a paper tape that passes in front of you, one letter at a time. You are waiting for the code word `ababac`. You cannot rewind the tape.

```text
tape so far   a b a b a b
code word     a b a b a c
                        ^ the sixth letter is wrong
```

You do not have to forget everything. You know the last five good letters: they were `ababa`, the start of your code word. The last three of them, `aba`, are also how the code word **begins**. So you can say: "I still have 3 letters matched." The new `b` is exactly the 4th letter of the code word. Now you have 4 matched, and you never looked back.

KMP does this with a small table. The table is built from the pattern alone, before the search starts. For every possible number of matched letters, it says how many you can keep.

## 2. Why naive search is slow

The naive (most direct) search tries every start position. At each start it compares characters until one differs.

```text
text      a a a a a a a a
pattern   a a a b            start 0: 3 matches, then b against a
            a a a b          start 1: the same 4 comparisons again
              a a a b        and so on up to start 4
```

There are 5 starts and each costs 4 comparisons, so there are 20 comparisons. In general there are `n - m + 1` starts, and each can cost `m` comparisons. That is O((n - m + 1) * m). With `n` = 100,000 and `m` = 50,000, it is about 2.5 billion comparisons.

Look at the waste. After start 0, you already **know** that `text[1]` and `text[2]` are `a`, because they matched the pattern. Start 1 reads them again.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// First match of pattern in text, or -1. Counts character comparisons.
int naiveSearch(const string& text, const string& pattern, long long& comparisons) {
    int n = text.size(), m = pattern.size();
    comparisons = 0;
    for (int start = 0; start + m <= n; start++) {
        int j = 0;
        while (j < m) {
            comparisons++;
            if (text[start + j] != pattern[j]) break;
            j++;
        }
        if (j == m) return start;
    }
    return -1;
}

int main() {
    long long comparisons = 0;
    assert(naiveSearch("aaaaaaaa", "aaab", comparisons) == -1);
    assert(comparisons == 20);  // 5 starts, 4 comparisons each
    assert(naiveSearch("abacabab", "abab", comparisons) == 4);
    assert(naiveSearch("ab", "abc", comparisons) == -1 && comparisons == 0);  // pattern too long
    cout << "All tests passed\n";
}
```

The naive search is fine for short strings, or when mismatches come early. In C++ you can call `text.find(pattern)`, but the C++ standard does not promise O(n + m) for it.

## 3. Prefix, suffix and border: the safe jump

Take `s = "ababa"`.

```text
proper prefixes:  ""  a   ab   aba    abab
proper suffixes:  ""  a   ba   aba    baba
borders:          ""  a        aba              the longest border has length 3
```

Now see why borders decide the jump. You matched 5 characters, `ababa`, and the next one differs.

```text
index     0 1 2 3 4 5
text      a b a b a b
pattern   a b a b a c             mismatch at index 5
shift 2       a b a b a c         border "aba" is already in place; next, text[5] against pattern[3]
```

**The rule.** Say you matched `j` characters, and you want to move the pattern right by `d`, where `0 < d < j`. The new position can only work if the first `j - d` pattern characters equal the last `j - d` matched characters. That means `j - d` must be the length of a border of the matched part. The reverse is also true: for every border, that shift agrees with everything you have read.

So the smallest shift that can still work comes from the **longest** border. Shift 1 would need a border of length 4, but `abab` and `baba` differ. Skipping it loses nothing.

## 4. The prefix function, built by hand

The **prefix function** of a pattern `p` is an array `pi`. `pi[i]` is the length of the longest border of the piece `p[0..i]`.

First fill it by looking, for `p = "aabaaab"`.

```text
index   0  1  2  3  4  5  6
p       a  a  b  a  a  a  b
pi      0  1  0  1  2  2  3
```

| i | Piece `p[0..i]` | Longest border | pi[i] |
|---|---|---|---|
| 0 | `a` | none (it must be proper) | 0 |
| 1 | `aa` | `a` | 1 |
| 2 | `aab` | none | 0 |
| 3 | `aaba` | `a` | 1 |
| 4 | `aabaa` | `aa` | 2 |
| 5 | `aabaaa` | `aa` | 2 |
| 6 | `aabaaab` | `aab` | 3 |

### Building it fast

Checking every length at every index is O(m^3). Two facts remove almost all of that work.

**Fact 1: a border grows from an older border.** Remove the last character from a non-empty border of `p[0..i]`. What is left is a border of `p[0..i-1]`. So a border of length `k + 1` exists now exactly when `p[0..i-1]` has a border of length `k` and `p[k] == p[i]`. As a result, `pi[i]` is at most `pi[i-1] + 1`.

**Fact 2: the borders form a chain.** Let `k` be the length of the longest border. A shorter string is a border of the whole piece exactly when it is a border of that longest border. This is because the longest border appears at both ends of the piece, so its start and its end are also the start and end of the piece. So the next shorter border has length `pi[k-1]`.

So you try the old borders from longest to shortest, and stop at the first one that can grow.

| i | p[i] | Start with k = pi[i-1] | Tries | pi[i] |
|---|---|---|---|---|
| 1 | a | 0 | `p[0]` = a, equal | 1 |
| 2 | b | 1 | `p[1]` = a, differs, k = `pi[0]` = 0; `p[0]` = a, differs | 0 |
| 3 | a | 0 | `p[0]` = a, equal | 1 |
| 4 | a | 1 | `p[1]` = a, equal | 2 |
| 5 | a | 2 | `p[2]` = b, differs, k = `pi[1]` = 1; `p[1]` = a, equal | 2 |
| 6 | b | 2 | `p[2]` = b, equal | 3 |

Step 5 is the one to understand:

```text
index   0 1 2 3 4 5
p       a a b a a a
k = 2   "aa" at 0..1 equals "aa" at 3..4.   Can it grow?  p[2] = b, p[5] = a.  No.
k = 1   "a"  at 0    equals "a"  at 4.      Can it grow?  p[1] = a, p[5] = a.  Yes: pi[5] = 2.
```

Here is the code, with a test against the definition on many random strings.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<int> prefixFunction(const string& p) {
    int m = p.size();
    vector<int> pi(m, 0);  // pi[0] stays 0: one character has no proper border except the empty one
    for (int i = 1; i < m; i++) {
        int k = pi[i - 1];
        while (k > 0 && p[i] != p[k]) k = pi[k - 1];  // try the next shorter border
        if (p[i] == p[k]) k++;                        // this border can grow
        pi[i] = k;
    }
    return pi;
}

// The definition, written directly. Slow, but easy to trust.
vector<int> slowPrefixFunction(const string& p) {
    vector<int> pi(p.size(), 0);
    for (int i = 0; i < (int)p.size(); i++)
        for (int len = 1; len <= i; len++)
            if (p.substr(0, len) == p.substr(i - len + 1, len)) pi[i] = len;
    return pi;
}

int main() {
    assert(prefixFunction("aabaaab") == vector<int>({0, 1, 0, 1, 2, 2, 3}));
    assert(prefixFunction("abcabb") == vector<int>({0, 0, 0, 1, 2, 0}));
    assert(prefixFunction("aaaa") == vector<int>({0, 1, 2, 3}));
    assert(prefixFunction("").empty());
    mt19937 random(7);
    for (int round = 0; round < 2000; round++) {
        string p(random() % 12, 'a');
        for (char& c : p) c += random() % 3;
        assert(prefixFunction(p) == slowPrefixFunction(p));
    }
    cout << "All tests passed\n";
}
```

## 5. The matcher

Now search. Keep one number, `j`: how many pattern characters are matched by the text that ends here. It is the length of the longest prefix of the pattern that is a suffix of the text read so far. One exception: after a full match you reduce `j` (step 3), so between two characters `j < m`.

For each new text character `c`:

1. While `j > 0` and `pattern[j] != c`, fall back: `j = pi[j-1]`.
2. If `pattern[j] == c`, do `j++`.
3. If `j == m`, a match ends here. Set `j = pi[m-1]`, because the next match may overlap this one.

Trace `pattern = "abab"` (so `pi = [0, 0, 1, 2]`) over `text = "abacabab"`.

| i | text[i] | j before | What happens | j after |
|---|---|---|---|---|
| 0 | a | 0 | equal | 1 |
| 1 | b | 1 | equal | 2 |
| 2 | a | 2 | equal | 3 |
| 3 | c | 3 | `p[3]` = b differs, j = 1; `p[1]` = b differs, j = 0; `p[0]` = a differs | 0 |
| 4 | a | 0 | equal | 1 |
| 5 | b | 1 | equal | 2 |
| 6 | a | 2 | equal | 3 |
| 7 | b | 3 | equal, j = 4: **match at 7 - 4 + 1 = 4**, then j = `pi[3]` | 2 |

The index `i` never goes back. This is why KMP works on a stream, which is text that arrives one piece at a time.

### The same thing with one array

You can skip the second loop. Build `pattern + '#' + text` and compute its prefix function. The `#` must be a character that occurs in neither string. It stops every border from becoming longer than `m`. A value `pi[i] == m` means a match **ends** at index `i`. In the original text it starts at `i - 2m`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<int> prefixFunction(const string& p) {
    vector<int> pi(p.size(), 0);
    for (int i = 1; i < (int)p.size(); i++) {
        int k = pi[i - 1];
        while (k > 0 && p[i] != p[k]) k = pi[k - 1];
        if (p[i] == p[k]) k++;
        pi[i] = k;
    }
    return pi;
}

// For a text that arrives one character at a time. The pattern must not be empty.
class KmpMatcher {
    string pattern;
    vector<int> pi;
    int j = 0;  // pattern characters matched right now

public:
    explicit KmpMatcher(const string& p) : pattern(p), pi(prefixFunction(p)) {}

    // Returns true when a match ends at this character.
    bool feed(char c) {
        while (j > 0 && pattern[j] != c) j = pi[j - 1];
        if (pattern[j] == c) j++;
        if (j < (int)pattern.size()) return false;
        j = pi[j - 1];  // keep the longest border, so that matches may overlap
        return true;
    }
};

vector<int> findAll(const string& text, const string& pattern) {
    KmpMatcher matcher(pattern);
    vector<int> starts;
    for (int i = 0; i < (int)text.size(); i++)
        if (matcher.feed(text[i])) starts.push_back(i - (int)pattern.size() + 1);
    return starts;
}

// Same answer with one array. '#' must not occur in either string.
vector<int> findAllJoined(const string& text, const string& pattern) {
    int m = pattern.size();
    vector<int> pi = prefixFunction(pattern + '#' + text), starts;
    for (int i = m + 1; i < (int)pi.size(); i++)
        if (pi[i] == m) starts.push_back(i - 2 * m);
    return starts;
}

int main() {
    assert(findAll("abacabab", "abab") == vector<int>({4}));
    assert(findAll("ababab", "abab") == vector<int>({0, 2}));  // overlap
    assert(findAll("aaaa", "aa") == vector<int>({0, 1, 2}));
    assert(findAll("ab", "abc").empty());
    mt19937 random(3);
    for (int round = 0; round < 2000; round++) {
        string text(random() % 15, 'a'), pattern(1 + random() % 4, 'a');
        for (char& c : text) c += random() % 2;
        for (char& c : pattern) c += random() % 2;
        vector<int> expected;
        for (size_t at = text.find(pattern); at != string::npos; at = text.find(pattern, at + 1))
            expected.push_back(at);
        assert(findAll(text, pattern) == expected);
        assert(findAllJoined(text, pattern) == expected);
    }
    cout << "All tests passed\n";
}
```

## 6. Why it is O(n + m)

There is a `while` inside a `for`, so it looks like O(n * m). Count what happens to `j` instead.

- `j` starts at 0 and never goes below 0.
- Each text character raises `j` by **at most 1**.
- Each turn of the `while` loop **lowers** `j` by at least 1, because `pi[j-1] < j`.

You cannot lower a number more than you raised it. `j` is raised at most `n` times in total, so the `while` body runs at most `n` times over the whole text. Everything else is constant work per character. So matching is O(n).

The same argument on `k` shows that building `pi` is O(m). The total is **O(n + m)** time, with **O(m)** extra space for the table.

This is an [amortized](../00-start-here/07-amortized-analysis.md) bound: it limits the total, not each step. With the pattern `aaaa`, reading `aaa` and then `b` causes three fallbacks on the `b`. In general one character can cost O(m).

## 7. What pi tells you about one string

Here `s` is a string of length `n >= 1`, and `pi` is its own prefix function.

### Borders

The longest prefix that is also a suffix has length `pi[n-1]`. By Fact 2, all borders come from the chain. For `s = "ababa"`, `pi = [0, 0, 1, 2, 3]`. The lengths are `pi[4] = 3` (`aba`), then `pi[2] = 1` (`a`), then `pi[0] = 0`.

### Smallest period

A number `p` from 1 to `n` is a **period** of `s` if `s[i] == s[i+p]` whenever both indexes exist. In other words, `s` agrees with itself shifted by `p`.

```text
s            a b c a b c a b             n = 8, longest border "abcab" (length 5)
s shifted          a b c a b c a b       shifted by p = 3 = 8 - 5
                   ^^^^^^^^^             the overlap matches
```

"`p` is a period" says `s[0..n-p-1]` equals `s[p..n-1]`. That is exactly "`s` has a border of length `n - p`". So the longest border gives the **smallest period: `p = n - pi[n-1]`**.

### Is s one block repeated?

**Claim:** `s` is a block written two or more times exactly when `p = n - pi[n-1]` satisfies `p < n` and `n % p == 0`.

| s | pi[n-1] | p | n % p | Repeated block? |
|---|---|---|---|---|
| `aaaa` | 3 | 1 | 0 | yes, `a` four times |
| `abcabc` | 3 | 3 | 0 | yes, `abc` twice |
| `abcabcab` | 5 | 3 | 2 | no, the last block is cut |
| `abac` | 0 | 4 | 0 | no, because `p = n` |
| `ababaa` | 1 | 5 | 1 | no |

**If the test passes:** `s` has period `p`, so all pieces of length `p` are equal, and there are `n / p >= 2` of them.

**If `s` is a repeated block** of length `q`: then `q` is a period and `q <= n / 2`. The smallest period `p` is at most `q`, so `p + q <= n`. For two periods `p < q` with `p + q <= n`, the difference `q - p` is also a period:

- If `i >= p`: `s[i] = s[i-p] = s[i-p+q]`.
- If `i < p`: `s[i] = s[i+q] = s[i+q-p]`, and `i + q` is inside the string because `p + q <= n`.

Subtract again and again, as in [Euclid's GCD algorithm](../11-math-geometry-games/01-number-basics.md). So `gcd(p, q)` is a period. It cannot be smaller than `p`, so it equals `p`. Then `p` divides `q`, and `q` divides `n`. So the test passes.

### Two more uses

- **Overlap of two strings:** run the matcher of `b` over `a`. The `j` after the last character, before any reset, is the longest suffix of `a` that is a prefix of `b`.
- **Longest palindrome at the start of `s`:** take the last `pi` value of `s + '#' + reverse(s)`. A border there is a prefix of `s` that equals its own reverse.

## 8. Boyer-Moore: jump from the right end

Boyer-Moore also tries start positions from left to right. At each start it compares the pattern **from its last character backwards**. A mismatch near the end can then rule out many starts at once.

```text
text      . . x . . . .
pattern   c a b                first compare b with x
shift 3         c a b          x is nowhere in the pattern, so no start may cover it
```

**The bad character rule.** The "bad character" is the text character `c` that caused the mismatch, at pattern index `j`. Let `last[c]` be the last index of `c` in the pattern, or -1. Shift the pattern by `max(1, j - last[c])`.

| Where is `c` in the pattern? | Shift | Reason |
|---|---|---|
| Nowhere | `j + 1` | The whole pattern jumps past `c`. |
| Its last copy is left of `j` | `j - last[c]` | That copy lines up with `c`. |
| Its last copy is right of `j` | 1 | Lining it up would move backwards, so take the smallest step. |

**Why no match is skipped.** Take a shift `d` with `0 < d < j - last[c]`. After it, pattern index `j - d` sits on that `c`. But `j - d > last[c]`, so the pattern has no `c` there. That start cannot match.

### When it beats KMP

| | KMP | Boyer-Moore with bad character only |
|---|---|---|
| Compares | left to right, never moving back | right to left inside each start |
| Good case | still reads all `n` characters | about `n / m` comparisons |
| Worst case | O(n + m) | O(n * m), for example `baaa` in `aaaaaaaa` |
| Extra memory | O(m) | one entry per possible character |
| Live stream | natural | must wait for and keep the last `m` characters |

Boyer-Moore wins when the **alphabet is large** and the **pattern is fairly long**, as with a phrase in ordinary text. A mismatching character is then often absent from the pattern, or only far from its end, so the shift is large. It loses its advantage on a tiny alphabet such as DNA (4 letters), where almost every letter appears close to the end of the pattern. Use KMP when you need a guaranteed linear time or when the text is a stream.

The full Boyer-Moore algorithm adds a second rule, the good suffix rule, and takes the larger shift. [Finite automata and regex](08-finite-automata-and-regex.md) covers that rule and the Horspool variant briefly. C++17 also has `std::boyer_moore_searcher` in `<functional>`, for use with `std::search`.

## 9. Solved problems

### P1. Find the Index of the First Occurrence in a String ([LeetCode 28](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/), Easy)

**Problem:** Return the first index at which `needle` appears inside `haystack`, or -1 if it never appears.

**Example:** `haystack = "aaacaaab"`, `needle = "aaab"` gives `4`.

**Pattern:** KMP

**How to recognize it:** It is the plain question: one fixed string, found exactly and without gaps inside another.

**Brute force:** Compare `needle` at every start: O((n - m + 1) * m). LeetCode limits both lengths to 10,000, so that is at most about 25 million comparisons, and it passes. An interviewer who asks for linear time wants KMP.

**Key idea:** Build `pi` for the needle. Scan the haystack once and stop at the first time `j` reaches `m`.

**Dry run:** `pi` of `aaab` is `[0, 1, 2, 0]`.

| i | haystack[i] | j before | Fallbacks | j after |
|---|---|---|---|---|
| 0 | a | 0 | none | 1 |
| 1 | a | 1 | none | 2 |
| 2 | a | 2 | none | 3 |
| 3 | c | 3 | j = 2, then 1, then 0, and `a` still differs from `c` | 0 |
| 4 | a | 0 | none | 1 |
| 5 | a | 1 | none | 2 |
| 6 | a | 2 | none | 3 |
| 7 | b | 3 | none | 4: return 7 - 4 + 1 = 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int strStr(string haystack, string needle) {
        int m = needle.size();
        if (m == 0) return 0;  // not allowed by LeetCode, but needle[0] must exist below
        vector<int> pi(m, 0);
        for (int i = 1; i < m; i++) {
            int k = pi[i - 1];
            while (k > 0 && needle[i] != needle[k]) k = pi[k - 1];
            if (needle[i] == needle[k]) k++;
            pi[i] = k;
        }
        int j = 0;
        for (int i = 0; i < (int)haystack.size(); i++) {
            while (j > 0 && haystack[i] != needle[j]) j = pi[j - 1];
            if (haystack[i] == needle[j]) j++;
            if (j == m) return i - m + 1;  // the first match to end is also the first to start
        }
        return -1;
    }
};

int main() {
    Solution solution;
    assert(solution.strStr("aaacaaab", "aaab") == 4);
    assert(solution.strStr("sadbutsad", "sad") == 0);
    assert(solution.strStr("leetcode", "leeto") == -1);
    assert(solution.strStr("mississippi", "issip") == 4);  // a partial match starts at 1
    assert(solution.strStr("a", "aa") == -1);              // needle longer than haystack
    assert(solution.strStr("aaacab", "aaab") == -1);       // needs repeated fallback
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + m) time, by the argument of section 6. O(m) space for `pi`.

**Edge cases:** the needle is longer than the haystack; the match is at the very end; the two strings are equal.

**Follow-up:** "Return every occurrence." Do not return at the first match. Record it, set `j = pi[m-1]` and continue, as in section 5.

### P2. Maximum Repeating Substring ([LeetCode 1668](https://leetcode.com/problems/maximum-repeating-substring/), Easy)

**Problem:** Find the largest `k` such that `word` written `k` times in a row is a substring of `sequence`. The answer is 0 if `word` never appears.

**Example:** `sequence = "ababaaba"`, `word = "aba"` gives `2`, from `"abaaba"` starting at index 2.

**Pattern:** KMP, 1D DP

**How to recognize it:** The question is about copies of one fixed word standing side by side. So first find **every** position where the word ends, then chain positions that are exactly `m` apart.

**Brute force:** Build `word`, then `word + word`, and so on, while `find` succeeds. There are up to n / m rounds, and each search can cost O(n * n) with a naive `find`. It passes, because both lengths are at most 100.

**Key idea:** Let `run[i]` be the number of back-to-back copies that end exactly at index `i`. When a match ends at `i`, then `run[i] = 1 + run[i - m]`.

**Dry run:** matches of `aba` end at indexes 2, 4 and 7.

| Match ends at i | It starts at | run[i - 3] | run[i] | Best |
|---|---|---|---|---|
| 2 | 0 | outside the string | 1 | 1 |
| 4 | 2 | `run[1]` = 0 | 1 | 1 |
| 7 | 5 | `run[4]` = 1 | 2 | 2 |

A greedy scan fails here. If it takes the match at 0 and then the next one that does not overlap (at 5), it never sees the pair at 2 and 5.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxRepeating(string sequence, string word) {
        int n = sequence.size(), m = word.size();
        vector<int> pi(m, 0);
        for (int i = 1; i < m; i++) {
            int k = pi[i - 1];
            while (k > 0 && word[i] != word[k]) k = pi[k - 1];
            if (word[i] == word[k]) k++;
            pi[i] = k;
        }
        vector<int> run(n, 0);  // copies in a row that end exactly at this index
        int j = 0, best = 0;
        for (int i = 0; i < n; i++) {
            while (j > 0 && sequence[i] != word[j]) j = pi[j - 1];
            if (sequence[i] == word[j]) j++;
            if (j == m) {
                run[i] = 1 + (i >= m ? run[i - m] : 0);
                best = max(best, run[i]);
                j = pi[j - 1];  // overlapping matches must be found too
            }
        }
        return best;
    }
};

int bruteForce(const string& sequence, const string& word) {
    int k = 0;
    for (string block = word; sequence.find(block) != string::npos; block += word) k++;
    return k;
}

int main() {
    Solution solution;
    assert(solution.maxRepeating("ababaaba", "aba") == 2);  // greedy from the left says 1
    assert(solution.maxRepeating("ababc", "ab") == 2);
    assert(solution.maxRepeating("ababc", "ac") == 0);
    assert(solution.maxRepeating("a", "aa") == 0);          // word longer than sequence
    assert(solution.maxRepeating("aaaaa", "aa") == 2);
    mt19937 random(5);
    for (int round = 0; round < 2000; round++) {
        string sequence(1 + random() % 14, 'a'), word(1 + random() % 4, 'a');
        for (char& c : sequence) c += random() % 2;
        for (char& c : word) c += random() % 2;
        assert(solution.maxRepeating(sequence, word) == bruteForce(sequence, word));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + m) time: one pass to build `pi` and one over the sequence. O(n + m) space for `run` and `pi`.

**Follow-up:** "Can you save memory?" At index `i` you only read `run[i - m]`, so a circular array of size `m`, indexed by `i % m`, is enough. Write 0 into the slot when no match ends at `i`, or an old value stays there.

### P3. Repeated Substring Pattern ([LeetCode 459](https://leetcode.com/problems/repeated-substring-pattern/), Easy)

**Problem:** Decide whether the string `s` is some shorter block written two or more times.

**Example:** `s = "abaaba"` gives `true` (`"aba"` twice). `s = "aba"` gives `false`.

**Pattern:** KMP

**How to recognize it:** There is no text and no pattern. The string is compared with a **shifted copy of itself**. "Repeats a block" means "has a small period".

**Brute force:** Try every block length `d` up to n / 2 that divides `n`, and check `s[i] == s[i-d]` for all `i >= d`. The cost is O(n) per divisor. This is already a good answer.

**Key idea:** Only the smallest period matters: `p = n - pi[n-1]`. Answer `true` when `p < n` and `n % p == 0`. Section 7 proves it.

**Dry run:** on `s = "abaaba"`.

| i | s[i] | k = pi[i-1] | Tries | pi[i] |
|---|---|---|---|---|
| 1 | b | 0 | `s[0]` differs | 0 |
| 2 | a | 0 | `s[0]` equal | 1 |
| 3 | a | 1 | `s[1]` differs, k = 0; `s[0]` equal | 1 |
| 4 | b | 1 | `s[1]` equal | 2 |
| 5 | a | 2 | `s[2]` equal | 3 |

So `p = 6 - 3 = 3`, and `6 % 3 == 0`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool repeatedSubstringPattern(string s) {
        int n = s.size();
        vector<int> pi(n, 0);
        for (int i = 1; i < n; i++) {
            int k = pi[i - 1];
            while (k > 0 && s[i] != s[k]) k = pi[k - 1];
            if (s[i] == s[k]) k++;
            pi[i] = k;
        }
        int period = n - pi[n - 1];  // n >= 1 by the problem limits
        return period < n && n % period == 0;
    }
};

// The one-line alternative: s occurs inside s + s before the second copy begins.
bool withDoubling(const string& s) {
    return (s + s).find(s, 1) < s.size();
}

int main() {
    Solution solution;
    assert(solution.repeatedSubstringPattern("abaaba"));
    assert(!solution.repeatedSubstringPattern("aba"));       // period 2 does not divide 3
    assert(!solution.repeatedSubstringPattern("a"));         // one copy is not enough
    assert(!solution.repeatedSubstringPattern("abcabcab"));  // the last block is cut
    assert(solution.repeatedSubstringPattern("abababab"));
    mt19937 random(9);
    for (int round = 0; round < 3000; round++) {
        string s(1 + random() % 10, 'a');
        for (char& c : s) c += random() % 2;
        assert(solution.repeatedSubstringPattern(s) == withDoubling(s));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time to build `pi`, and O(n) space for it.

**Edge cases:** length 1; all characters equal; a period that does not divide `n`.

**Follow-up:** "Why does the `s + s` trick work?" A match at `d`, with `0 < d < n`, means that rotating `s` by `d` gives `s` again. Rotating by any multiple of `d` does too, and some multiple equals `gcd(d, n)` modulo `n`. So `s` repeats every `gcd(d, n) < n` characters. In the other direction, a block of length `p` gives a match at `p`. Its speed depends on `find`, so use KMP if you must promise O(n).

### P4. Repeated String Match ([LeetCode 686](https://leetcode.com/problems/repeated-string-match/), Medium)

**Problem:** Find the smallest number of copies of `a`, written side by side, that contains `b` as a substring. Return -1 if no number of copies works.

**Example:** `a = "abcd"`, `b = "cdabcdab"` gives `3`, because `b` sits inside `abcdabcdabcd`.

**Pattern:** KMP

**How to recognize it:** You search for `b` in a text that repeats forever. The text is described by `a`, so you do not have to build it.

**Brute force:** Repeat `a` until it is at least as long as `b`, then test with `find`. If that fails, add one more copy and test again. If it fails again, the answer is -1. With n = length of `a` and m = length of `b`, a naive `find` tries at most about `2n` starts here, so it costs O(n * m). LeetCode allows 10,000 for both, so that can reach about 100 million comparisons or more.

**Key idea:** If `b` occurs at all, it occurs starting inside the **first** copy of `a`, because you can slide a match left by whole copies. Such a match ends before index `n + m - 1`. So run the KMP matcher over exactly `n + m - 1` characters, reading `a[i % n]`.

**Dry run:** on the example, `n = 4` and `m = 8`.

```text
i           0 1 2 3 4 5 6 7 8 9
a[i % 4]    a b c d a b c d a b
j after     0 0 1 2 3 4 5 6 7 8      j = 8 = m at i = 9: answer is 9 / 4 + 1 = 3
```

The first match to end needs the fewest copies. Its last character lies in copy number `i / n + 1`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int repeatedStringMatch(string a, string b) {
        int n = a.size(), m = b.size();
        vector<int> pi(m, 0);
        for (int i = 1; i < m; i++) {
            int k = pi[i - 1];
            while (k > 0 && b[i] != b[k]) k = pi[k - 1];
            if (b[i] == b[k]) k++;
            pi[i] = k;
        }
        int j = 0;
        for (int i = 0; i < n + m - 1; i++) {
            char c = a[i % n];  // character i of the endless text a a a ...
            while (j > 0 && c != b[j]) j = pi[j - 1];
            if (c == b[j]) j++;
            if (j == m) return i / n + 1;
        }
        return -1;  // every possible start inside the first copy has been ruled out
    }
};

int bruteForce(const string& a, const string& b) {
    string text;
    for (int copies = 1; copies <= 15; copies++) {  // enough for the small random tests
        text += a;
        if (text.find(b) != string::npos) return copies;
    }
    return -1;
}

int main() {
    Solution solution;
    assert(solution.repeatedStringMatch("abcd", "cdabcdab") == 3);
    assert(solution.repeatedStringMatch("abc", "cabcabca") == 4);  // one more than 8 / 3 rounded up
    assert(solution.repeatedStringMatch("abc", "ca") == 2);        // short b that wraps around
    assert(solution.repeatedStringMatch("abc", "acb") == -1);
    assert(solution.repeatedStringMatch("a", "a") == 1);
    mt19937 random(13);
    for (int round = 0; round < 3000; round++) {
        string a(1 + random() % 4, 'a'), b(1 + random() % 10, 'a');
        for (char& c : a) c += random() % 2;
        for (char& c : b) c += random() % 2;
        assert(solution.repeatedStringMatch(a, b) == bruteForce(a, b));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + m) time: O(m) for `pi` and `n + m - 1` matcher steps. O(m) space.

**Edge cases:** `b` shorter than `a` but crossing from one copy into the next; a letter of `b` that `a` does not have.

### P5. Boyer-Moore bad character search (Classic, Medium)

**Problem:** Return every start index of a non-empty pattern inside a text, using the bad character rule of section 8.

**Example:** `text = "abxabbcab"`, `pattern = "cab"` gives `[6]`.

**Pattern:** String manipulation

**How to recognize it:** The whole text is in memory, the pattern is long and the alphabet is large. Or the interviewer asks how a search can **skip** characters without reading them.

**Brute force:** The naive search of section 2, which always moves the start by 1.

**Key idea:** Record `last[c]` for every character. Compare from the right. After a mismatch, move the start by `max(1, j - last[c])`.

**Dry run:** here `last['c'] = 0`, `last['a'] = 1`, `last['b'] = 2`, and every other character has -1.

| Start | Window | Comparisons from the right | Mismatch (j, c) | Shift |
|---|---|---|---|---|
| 0 | `abx` | `x` against `b` | 2, `x` | 2 - (-1) = 3 |
| 3 | `abb` | `b` equal, then `b` against `a` | 1, `b` | max(1, 1 - 2) = 1 |
| 4 | `bbc` | `c` against `b` | 2, `c` | 2 - 0 = 2 |
| 6 | `cab` | `b`, `a`, `c` all equal | none: match at 6 | 1 |

That is 7 comparisons. The text characters at indexes 0, 1 and 3 were never read.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<int> boyerMooreSearch(const string& text, const string& pattern, long long& comparisons) {
    int n = text.size(), m = pattern.size();
    comparisons = 0;
    vector<int> last(256, -1), found;
    for (int j = 0; j < m; j++) last[(unsigned char)pattern[j]] = j;  // later copies overwrite
    int start = 0;
    while (m > 0 && start + m <= n) {
        int j = m - 1;
        while (j >= 0) {
            comparisons++;
            if (pattern[j] != text[start + j]) break;
            j--;
        }
        if (j < 0) {
            found.push_back(start);
            start++;  // the bad character rule says nothing after a full match
        } else {
            start += max(1, j - last[(unsigned char)text[start + j]]);  // never move backwards
        }
    }
    return found;
}

int main() {
    long long comparisons = 0;
    assert(boyerMooreSearch("abxabbcab", "cab", comparisons) == vector<int>({6}));
    assert(comparisons == 7);
    assert(boyerMooreSearch("xxxxxxxxxxxx", "abc", comparisons).empty());
    assert(comparisons == 4);   // good case: one comparison for every 3 characters
    assert(boyerMooreSearch("aaaaaaaa", "baaa", comparisons).empty());
    assert(comparisons == 20);  // worst case: 4 comparisons at each of 5 starts
    assert(boyerMooreSearch("aaaa", "aa", comparisons) == vector<int>({0, 1, 2}));
    assert(boyerMooreSearch("ab", "abc", comparisons).empty());
    mt19937 random(17);
    for (int round = 0; round < 2000; round++) {
        string text(random() % 15, 'a'), pattern(1 + random() % 4, 'a');
        for (char& c : text) c += random() % 3;
        for (char& c : pattern) c += random() % 3;
        vector<int> expected;
        for (size_t at = text.find(pattern); at != string::npos; at = text.find(pattern, at + 1))
            expected.push_back(at);
        assert(boyerMooreSearch(text, pattern, comparisons) == expected);
        // the library version (C++17) agrees on the first match
        auto first = search(text.begin(), text.end(),
                            boyer_moore_searcher(pattern.begin(), pattern.end()));
        assert((first == text.end()) == expected.empty());
        assert(expected.empty() || first - text.begin() == expected[0]);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** Let A be the number of possible characters (256 here). Building `last` is O(m + A) time and O(A) space. The search is O(n * m) in the worst case, and about `n / m` comparisons in the best case. The list of answers is extra.

**Edge cases:** pattern longer than the text; overlapping matches; characters above 127, which need the `unsigned char` cast.

**Follow-up:** "Can the shift after a match be larger than 1?" Yes. No shift smaller than the smallest period `m - pi[m-1]` can give another match, so you may shift by that period.

### P6. Longest Happy Prefix ([LeetCode 1392](https://leetcode.com/problems/longest-happy-prefix/), Hard)

**Problem:** A happy prefix is a non-empty prefix that is also a suffix, but is not the whole string. Return the longest one, or an empty string.

**Example:** `s = "ababab"` gives `"abab"`. The prefix copy and the suffix copy overlap, and that is allowed.

**Pattern:** KMP

**How to recognize it:** "Prefix which is also a suffix" is the definition of a border. This is the last entry of the prefix function and nothing more. The label says Hard, but with this tool the solution is very short.

**Brute force:** Try each length from `n - 1` down and compare the two pieces. That is O(n^2). With n = 100,000 and a string such as `aaa...ab`, it is about 5 billion character comparisons.

**Key idea:** The answer is the first `pi[n-1]` characters of `s`.

**Dry run:** on `s = "ababab"`. No step here needs a fallback.

```text
i     0 1 2 3 4 5
s     a b a b a b
pi    0 0 1 2 3 4       pi[5] = 4: the answer is "abab"
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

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

class Solution {
public:
    string longestPrefix(string s) {
        return s.substr(0, prefixFunction(s).back());  // s is never empty here
    }
};

// Follow-up: the lengths of all happy prefixes, longest first. s must not be empty.
vector<int> allBorderLengths(const string& s) {
    vector<int> pi = prefixFunction(s), lengths;
    for (int k = pi.back(); k > 0; k = pi[k - 1]) lengths.push_back(k);
    return lengths;
}

int main() {
    Solution solution;
    assert(solution.longestPrefix("ababab") == "abab");
    assert(solution.longestPrefix("level") == "l");
    assert(solution.longestPrefix("a") == "");
    assert(solution.longestPrefix("abcd") == "");
    assert(solution.longestPrefix("aabaaab") == "aab");
    assert(solution.longestPrefix(string(100000, 'a')).size() == 99999);
    assert(solution.longestPrefix(string(99999, 'a') + "b") == "");
    assert(allBorderLengths("ababab") == vector<int>({4, 2}));
    assert(allBorderLengths("aaaa") == vector<int>({3, 2, 1}));
    assert(allBorderLengths("abc").empty());
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time for `pi`. O(n) space for `pi` and for the returned string.

**Follow-up:** "Can you do it with hashing?" Yes. Compare the hash of each prefix with the hash of the suffix of the same length, as in [rolling hash](04-rabin-karp-and-rolling-hash.md). It is also O(n), but a hash collision (two different strings with the same hash) can give a wrong answer. KMP is exact.

### P7. Number of Subarrays That Match a Pattern II ([LeetCode 3036](https://leetcode.com/problems/number-of-subarrays-that-match-a-pattern-ii/), Hard)

**Problem:** You get an array `nums` of `n` numbers and an array `pattern` of `m` values, each -1, 0 or 1. A **subarray** is a part of an array with no gaps. A subarray of `m + 1` numbers matches if, for every `k` from 0 to `m - 1`, the step from its element `k` to element `k + 1` goes down (-1), stays equal (0) or goes up (1), as `pattern[k]` says. Count the matching subarrays. Limits: `2 <= n <= 10^6`, `1 <= m < n`, `1 <= nums[i] <= 10^9`.

**Example:** `nums = [2,5,3,6,4,7,7,9]`, `pattern = [1,-1,1]` gives `2`. The subarrays `[2,5,3,6]` and `[3,6,4,7]` both go up, down, up. They overlap, and both count.

**Pattern:** KMP

**How to recognize it:** Each condition looks only at **two neighbors**, and only asks whether the step goes down, stays equal or goes up. So the actual values do not matter, and every neighbor pair shrinks to one symbol: -1, 0 or 1. The pattern is already written in these symbols and must match **consecutive** pairs. That is one fixed list inside another. `n` up to 10^6 with `m < n` rules out `n * m`. It builds on the matcher of section 5, counting every match.

**Brute force:** Try all `n - m` starts and check up to `m` pairs at each: O((n - m) * m). With `n` = 10^6 and `m` = 500,000, that can be 250 billion checks.

**Key idea:** Let `change[i]` be -1, 0 or 1 for the step from `nums[i-1]` to `nums[i]`, for `i >= 1`. A subarray matches exactly when its `m` changes equal `pattern`. So count the occurrences of `pattern` in the list of changes. KMP only tests whether two items are equal, so it works on integers as it does on letters. Compute each change when you need it. Then you never store the list, and the extra memory stays small.

**Dry run:** on the example, `pi` of `[1,-1,1]` is `[0,0,1]`.

| i | Step | change | j before | What happens | j after | count |
|---|---|---|---|---|---|---|
| 1 | 2 to 5 | 1 | 0 | equal | 1 | 0 |
| 2 | 5 to 3 | -1 | 1 | equal | 2 | 0 |
| 3 | 3 to 6 | 1 | 2 | equal, j = 3: match, then j = `pi[2]` | 1 | 1 |
| 4 | 6 to 4 | -1 | 1 | equal | 2 | 1 |
| 5 | 4 to 7 | 1 | 2 | equal, j = 3: match, then j = `pi[2]` | 1 | 2 |
| 6 | 7 to 7 | 0 | 1 | differs from `pattern[1]`, j = 0; differs from `pattern[0]` | 0 | 2 |
| 7 | 7 to 9 | 1 | 0 | equal | 1 | 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int countMatchingSubarrays(vector<int>& nums, vector<int>& pattern) {
        int n = nums.size(), m = pattern.size();  // m >= 1 by the problem limits
        vector<int> pi(m, 0);
        for (int i = 1; i < m; i++) {
            int k = pi[i - 1];
            while (k > 0 && pattern[i] != pattern[k]) k = pi[k - 1];
            if (pattern[i] == pattern[k]) k++;
            pi[i] = k;
        }
        int j = 0, count = 0;
        for (int i = 1; i < n; i++) {
            int change = (nums[i] > nums[i - 1]) - (nums[i] < nums[i - 1]);  // 1, 0 or -1
            while (j > 0 && change != pattern[j]) j = pi[j - 1];
            if (change == pattern[j]) j++;
            if (j == m) {
                count++;
                j = pi[j - 1];  // matching subarrays may overlap
            }
        }
        return count;
    }
};

int main() {
    Solution solution;
    auto solve = [&](vector<int> nums, vector<int> pattern) {
        return solution.countMatchingSubarrays(nums, pattern);
    };
    assert(solve({2, 5, 3, 6, 4, 7, 7, 9}, {1, -1, 1}) == 2);
    assert(solve({5, 5}, {0}) == 1);  // smallest input
    assert(solve({5, 5}, {1}) == 0);
    assert(solve({1, 1000000000, 1}, {1, -1}) == 1);
    assert(solve({1, 2, 3, 4, 5, 6}, {1, 1}) == 4);  // every start overlaps the next
    // largest n, all equal: each of the n - m starts matches
    assert(solve(vector<int>(1000000, 7), vector<int>(500000, 0)) == 500000);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + m) time: O(m) for `pi` and `n - 1` matcher steps, linear by section 6. O(m) extra space for `pi`.

**Edge cases:** equal neighbors need the symbol 0; matches may overlap; `m = n - 1` leaves only one possible subarray. A match that ends at `nums[i]` starts at index `i - m`, because `m` changes join `m + 1` numbers.

**Follow-up:** "Now the pattern is an array of numbers, and a subarray matches if it equals that array after adding one constant to all its elements." Replace both arrays by their neighbor **differences**, keeping the exact value and not only the sign. This works because two arrays of equal length differ by one added constant exactly when their differences are equal: the constant cancels in each difference, and equal differences keep the gap between the arrays the same at every position. Then run the same matcher. Use `long long` if a difference may not fit in `int`. A pattern of one number has no differences. Every element matches it, so answer that case before the matcher.

## Common pitfalls

1. **Falling back with `k--`.** Wrong: after a mismatch, `k = k - 1`. A shorter length is not automatically a border. For `abcabb` this gives `pi[5] = 2`, but `"ab"` is not equal to `"bb"`. Fix: `k = pi[k - 1]`.
2. **`if` instead of `while` for the fallback.** One fallback may not be enough, and `j` then claims characters that do not match. With pattern `aaab` and text `aaacab`, it reports a false match at index 2. Fix: keep falling back while `j > 0` and the characters differ.
3. **Wrong value of `j` after a match.** Leaving `j = m` makes the next step read past the pattern. Setting `j = 0` misses overlaps: in `aaaa` with `aa`, you find 0 and 2 but not 1. Fix: `j = pi[m - 1]`.
4. **Joining without a separator.** In `pattern + text`, borders can grow longer than `m` and mix the two parts, so the test `pi[i] == m` misses matches. Fix: put a character between them that occurs in neither.
5. **Half of the repetition test.** `n % p == 0` alone accepts `abc`, where `p = 3`. `pi[n-1] > 0` alone accepts `aba`. Fix: require both `p < n` and `n % p == 0`.
6. **Unsigned subtraction.** `i <= text.size() - pattern.size()` wraps to a huge number when the pattern is longer. Fix: convert to `int` and write `i + m <= n`.
7. **A negative Boyer-Moore shift.** `start += j - last[c]` moves backwards when the last `c` is right of `j`, and the loop may never end. Fix: `max(1, j - last[c])`.

## Practice list

- [ ] [Rotate String](https://leetcode.com/problems/rotate-string/) (LeetCode 796, Easy): check the lengths, then search in `s + s`.
- [ ] [String Matching in an Array](https://leetcode.com/problems/string-matching-in-an-array/) (LeetCode 1408, Easy): search each word inside every other word.
- [ ] [Subtree of Another Tree](https://leetcode.com/problems/subtree-of-another-tree/) (LeetCode 572, Easy): write both trees as strings with markers for empty children and before each value, then search.
- [ ] [Count Prefix and Suffix Pairs I](https://leetcode.com/problems/count-prefix-and-suffix-pairs-i/) (LeetCode 3042, Easy): for each pair `i < j`, the word at `i` must be a prefix and a suffix of the word at `j`.
- [ ] [Minimum Time to Revert Word to Initial State I](https://leetcode.com/problems/minimum-time-to-revert-word-to-initial-state-i/) (LeetCode 3029, Medium): walk the border chain until `n - border` is a multiple of `k`. If none is, the answer is `n / k` rounded up.
- [ ] [Form Array by Concatenating Subarrays of Another Array](https://leetcode.com/problems/form-array-by-concatenating-subarrays-of-another-array/) (LeetCode 1764, Medium): find each group at the earliest place after the previous one.
- [ ] [Find Beautiful Indices in the Given Array I](https://leetcode.com/problems/find-beautiful-indices-in-the-given-array-i/) (LeetCode 3006, Medium): list the match starts of both patterns, then search for a close pair.
- [ ] [Shortest Palindrome](https://leetcode.com/problems/shortest-palindrome/) (LeetCode 214, Hard): find the longest palindromic prefix. Solved in [palindromes](01-palindromes-and-manacher.md).
- [ ] [String Transformation](https://leetcode.com/problems/string-transformation/) (LeetCode 2851, Hard): count the good rotations with KMP, then use [matrix exponentiation](../11-math-geometry-games/05-matrix-exponentiation.md).

## Interview questions

<details>
<summary><strong>Q1. There is a loop inside a loop. Why is KMP O(n + m)?</strong></summary>

Look at `j`, the number of matched characters. Each text character raises it by at most 1, and every turn of the inner loop lowers it. It never goes below 0, so the inner loop runs at most `n` times in total. The same argument gives O(m) for building the table.

</details>

<details>
<summary><strong>Q2. What does the prefix function store, and why is it safe to skip positions?</strong></summary>

`pi[i]` is the length of the longest proper prefix of the pattern that is also a suffix of `pattern[0..i]`. After a mismatch, a shift can only work if the part that still overlaps is both a prefix and a suffix of the matched characters. The longest such border gives the smallest shift that can still work. So no match is lost, and the text index never moves back.

</details>

<details>
<summary><strong>Q3. KMP, Z-algorithm or Rabin-Karp: how do you choose?</strong></summary>

KMP and [Z](03-z-algorithm.md) are both exact and O(n + m). I use KMP when the text is a stream or I need what has just ended at each position, and Z when I need what starts at each position. [Rabin-Karp](04-rabin-karp-and-rolling-hash.md) compares hashes, so it is good for many patterns of one length or for comparing arbitrary substrings. It is O(n + m) on average, but collisions can make it slow or, without a check, wrong.

</details>

<details>
<summary><strong>Q4. When is Boyer-Moore better than KMP?</strong></summary>

When the pattern is long and the alphabet is large, because many mismatches let it jump almost the whole pattern length without reading those characters. KMP always reads every character. The bad character version can degrade to O(n * m), for example on repeated letters, so for a guaranteed bound or a live stream I would use KMP.

</details>

<details>
<summary><strong>Q5. The text arrives in packets. How do you find a word that is split across two of them?</strong></summary>

I keep the KMP table of the word and the single number `j` between packets. I feed the characters one by one, so a packet border makes no difference. The memory is O(m), and I never store old packets. A likely follow-up is a list of many words, which calls for [Aho-Corasick](05-aho-corasick.md).

</details>
