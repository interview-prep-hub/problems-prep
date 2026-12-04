# Suffix Automaton and Suffix Tree

> **Level:** Expert · **Priority:** T3 · **Time:** 180 min · **Read first:** [Trie](../07-trees/13-trie.md), [Suffix arrays and LCP](06-suffix-arrays-and-lcp.md) · **Next:** [Finite automata and regex](08-finite-automata-and-regex.md)

Both structures hold **all substrings** (parts with no gaps) of a text in linear space. You learn the suffix tree in outline and the suffix automaton in full.

## Quick revision

- **Suffix trie:** a trie of all suffixes, with O(n^2) nodes in the worst case.
- **Suffix tree:** that trie with one-child chains squeezed into single edges. O(n) nodes. **Ukkonen's algorithm** builds it letter by letter.
- **Suffix automaton:** a small graph. The paths from state 0 spell exactly the substrings, one path each.
- One **state** holds the substrings that end at the same set of positions.
- The strings of state v are endings of its longest one, with lengths `len(link(v)) + 1` to `len(v)`.
- At most 2n - 1 states (n >= 2) and 3n - 4 arrows (n >= 3).
- To add a letter: make a state, walk back on suffix links, handle one of three cases. The third makes a **clone**.
- Distinct substrings: sum `len(v) - len(link(v))` over all states except 0. Use `long long`.
- Occurrences: give 1 to each state that is not 0 or a clone, then add up the suffix links.
- k-th substring: count the paths leaving each state, then walk in alphabet order.
- Longest common substring: read the second string. On a missing arrow, follow suffix links and set the length to `len`.

## How to recognize it

If all four answers are yes, think of a suffix structure.

1. Is the question about **substrings**, not subsequences?
2. Is it about **one text**, which is fixed or only grows at its end?
3. Does it ask about **all substrings** together, or send many words against that text?
4. Is the text too long to list every substring? With n = 100,000 there are about 5 billion.

| Words in the problem | What to do with the automaton |
|---|---|
| "number of distinct substrings" | Add `len(v) - len(link(v))` over the states |
| "after each new character, report ..." | The construction is **online**: it takes one letter at a time |
| "for each query word, is it inside s?" | Walk the word from the start state |
| "how many times does each word occur?" | Walk, then read the end position count of the state |
| "k-th smallest substring" | Count paths from each state, then walk in order |
| "longest substring shared by two strings" | Build on one, read the other |
| "longest substring that appears at least k times" | The largest `len` among states with count >= k |
| "shortest string that is not a substring" | BFS to the first state that lacks a letter: its path plus that letter |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| One pattern and one text | [KMP](02-kmp.md) or the [Z-algorithm](03-z-algorithm.md) | Much less code. |
| Many patterns, all known first, and one long text | [Aho-Corasick](05-aho-corasick.md) | One pass over the text reports every pattern. |
| Prefixes of many words | [Trie](../07-trees/13-trie.md) | A match always starts at the first letter. |
| Suffixes in sorted order, or the common prefix of two suffixes | [Suffix array and LCP](06-suffix-arrays-and-lcp.md) | It stores exactly that order. |
| Only the length of the longest repeated or common piece | [Rolling hash](04-rabin-karp-and-rolling-hash.md) plus binary search | Often shorter to code, but hashes can collide. |
| Palindromic substrings | [Manacher or the palindrome tree](01-palindromes-and-manacher.md) | They use mirror symmetry. |
| "subsequence" (letters may be skipped) | [LCS and edit distance](../09-dynamic-programming/07-lcs-and-edit-distance.md) | These structures only know unbroken pieces. |
| Two strings of length about 1000 | A DP table | A million cells is fast and easy to get right. |

## 1. The idea in plain English

Think of a town map with one entrance and one-way roads, each with a letter. You want the walks from the entrance to spell exactly the substrings of a text. A tree-shaped map is huge. A smart map **joins places that have the same future**.

The running example is `s = "abcbc"`, with positions 1 to 5. It has 15 substrings by position, and 12 different ones, because `b`, `c` and `bc` appear twice.

## 2. The suffix trie, and why it is too big

A **suffix** is a substring that runs to the end. Put all of them into a [trie](../07-trees/13-trie.md). Here `$` marks the end of a suffix.

```text
root
 +- a - b  - c  - b - c$
 +- b - c$ - b  - c$
 +- c$ - b - c$
```

Every substring is a path from the root. But there is one node per distinct substring, plus the root. That is 13 nodes here, and n(n+1)/2 + 1 when all letters differ. Two letters are enough for O(n^2), as in `aaa...abbb...b`.

## 3. The suffix tree and Ukkonen in outline

### The suffix tree

Squeeze each chain of one-child nodes into **one edge with a long label**. Add an end letter `$`, so that every suffix ends at its own leaf.

```text
text = abcbc$
root
 +- "abcbc$"         suffix at 1
 +- "bc" +- "bc$"    suffix at 2
 |       +- "$"      suffix at 4
 +- "c"  +- "bc$"    suffix at 3
 |       +- "$"      suffix at 5
 +- "$"              suffix at 6
```

- Inner nodes, except perhaps the root, have two or more children. So they are fewer than the leaves: O(n) nodes.
- An edge stores two indexes into the text, so memory is O(n).
- Node `bc` has two leaves below it, so `bc` occurs twice.

### Ukkonen's algorithm in outline

Ukkonen reads the text left to right, keeping a tree of the part read. A suffix with no leaf yet is **waiting**. Here is `abab$`:

| Read | What happens | Waiting |
|---|---|---|
| `a`, `b` | New at the root: add a leaf each time | none |
| `a` | `a` is already a path: stop | `a` |
| `b` | `ab` is already a path: stop | `ab`, `b` |
| `$` | Split after `ab` and add leaf `$`. Split after `b` and add leaf `$`. Add leaf `$` at the root | none |

Four ideas make it O(n) for a fixed alphabet.

1. **A leaf stays a leaf.** A leaf edge ends at "the current end of the text", so all leaves grow for free.
2. **Stop early.** If a suffix is already a path, all shorter ones are too.
3. **Active point.** Remember where the next insert happens. Walk down by whole edges, using their lengths.
4. **Suffix links.** The inner node for `xw` points to the node for `w` (x is one letter).

## 4. The suffix automaton: states, end positions, suffix links

An **automaton** here is a graph of **states** joined by one-way arrows with letters, also called **transitions**. You start at state 0. Each state has at most one arrow per letter.

### End positions

The **end positions** of a substring (written `endpos`) are the positions where its copies end. The empty string also ends at position 0, before the first letter.

In `abcbc`, `c` ends at {3, 5}, `bc` also at {3, 5}, and `abc` only at {3}. `c` and `bc` end at the same places, so any letters that can follow one can follow the other. They share **one state**.

- Two substrings that end at one position: the shorter is an ending of the longer. So two endpos sets are **nested** or disjoint.
- So a state holds endings of its longest string, with **no length missing**: a length between two members has a set squeezed between two equal sets.
- `len(v)` is the length of the longest string in v.
- Cut letters from the front of that string. At some point it occurs in more places, so it leaves v. The state it enters is the **suffix link** `link(v)`. So the shortest string in v has length `len(link(v)) + 1`.

Here are all 8 states for `abcbc`. A **clone** is a state made by splitting another one (section 5).

| State | Strings it holds | endpos | len | link | Arrows |
|---|---|---|---|---|---|
| 0 | empty | {0..5} | 0 | none | a>1 b>5 c>7 |
| 1 | `a` | {1} | 1 | 0 | b>2 |
| 2 | `ab` | {2} | 2 | 5 | c>3 |
| 3 | `abc` | {3} | 3 | 7 | b>4 |
| 4 | `abcb`, `bcb`, `cb` | {4} | 4 | 5 | c>6 |
| 5 (clone) | `b` | {2, 4} | 1 | 0 | c>7 |
| 6 | `abcbc`, `bcbc`, `cbc` | {5} | 5 | 7 | none |
| 7 (clone) | `bc`, `c` | {3, 5} | 2 | 0 | b>4 |

## 5. Building it online, one letter at a time

**Online** means the automaton is complete after every letter. Let `last` be the state of the whole old text. Its endings live in `last`, `link(last)`, and so on down to state 0. To add letter `c`:

1. Make a state `cur` with `len(cur) = len(last) + 1`.
2. Walk from `last` along suffix links. While a state has no `c` arrow, add one to `cur`, because those endings plus `c` are new.
3. Handle how the walk ended.

| Case | The walk ends | Action |
|---|---|---|
| A | It passes state 0 | `link(cur) = 0` |
| B | At p with arrow `c` to q, and `len(q) = len(p) + 1` | `link(cur) = q` |
| C | At p with arrow `c` to q, and `len(q) > len(p) + 1` | **Clone** q |

**Why case C needs a clone.** State q holds the longest string of p plus `c`, which now also ends at the new position. The longer strings of q do not. Suppose a longer one, `uc`, did. Then u ends the old text and is longer than the strings of p, so the walk met its state first. But `uc` is in q, so it occurred before. So that state had a `c` arrow, and the walk would have stopped there.

So q must split. Make a **clone** with `len = len(p) + 1` and a copy of q's arrows and link. From p down the links, move every `c` arrow that points to q over to the clone. Then set `link(q) = link(cur) = clone`.

**Dry run:** add `a b c b c` to an empty automaton, then one more `a`.

| Add | cur (len) | Arrows to cur added at | p, q: len(q) vs len(p) + 1 | Case | Changes | States | Distinct substrings |
|---|---|---|---|---|---|---|---|
| a | 1 (1) | 0 | none | A | link(1) = 0 | 2 | 1 |
| b | 2 (2) | 1, 0 | none | A | link(2) = 0 | 3 | 3 |
| c | 3 (3) | 2, 0 | none | A | link(3) = 0 | 4 | 6 |
| b | 4 (4) | 3 | 0, 2: 2 > 1 | C | clone 5 (len 1), 0 `b`>5, link(2) = link(4) = 5 | 6 | 9 |
| c | 6 (5) | 4 | 5, 3: 3 > 2 | C | clone 7 (len 2), 5 and 0 `c`>7, link(3) = link(6) = 7 | 8 | 12 |
| a | 8 (6) | 6, 7 | 0, 1: 1 = 1 | B | link(8) = 1 | 9 | 17 |

States after each of the first four letters (`*` is a clone). For five, see section 4.

```text
"a"      1: a
"ab"     1: a   2: ab b
"abc"    1: a   2: ab b   3: abc bc c
"abcb"   1: a   2: ab     3: abc bc c   4: abcb bcb cb   5*: b
```

At the fifth letter, `bc` and `c` gain end position 5, but `abc` does not, so state 3 splits.

**Size.** Each letter adds at most two states, and the first two add one each: at most 2n - 1 states for n >= 2. There are at most 3n - 4 arrows for n >= 3. With a fixed alphabet, the [amortized](../00-start-here/07-amortized-analysis.md) build time is O(n) in total, although one letter can cause a long walk.

## 6. Counting occurrences with the suffix link tree

The suffix links form a tree with root 0. Each state that is not 0 or a clone was made for one position, and **owns** it. For v other than 0, the endpos set is its own position, if any, plus the sets of its children.

```text
0
 +- 1  "a"      owns 1      count 1
 +- 5* "b"                  count 2
 |   +- 2 "ab"     owns 2   count 1
 |   +- 4 "abcb"   owns 4   count 1
 +- 7* "bc"                 count 2
     +- 3 "abc"    owns 3   count 1
     +- 6 "abcbc"  owns 5   count 1
```

So `bc` occurs 2 times. The longest repeated substring is the largest `len` among states with count 2 or more: `bc`. A parent is shorter than its child, so add counts **longest state first**. This tree is also the suffix tree of the **reversed** text, if you keep a node wherever a suffix ends.

## 7. Solved problems

### P1. Build a suffix automaton (Classic, Hard)

**Problem:** Build a structure that receives a text letter by letter. It tells whether a non-empty word is a substring, and how often it occurs, overlaps included.

**Example:** after `abcbc`, `cb` is inside, `ca` is not, and `bc` occurs 2 times. After one more `a`, `ca` is inside and `a` occurs 2 times.

**Pattern:** Suffix automaton

**How to recognize it:** the text keeps growing, and many words are asked about it: "is it there?" and "how often?".

**Brute force:** scan the text for each word. Even with [KMP](02-kmp.md) that is O(n + m) per word of length m.

**Key idea:** keep one state per endpos set, using the three cases. A word is a substring exactly when you can walk it from state 0.

**Dry run:** on the automaton of `abcbc`.

```text
contains("ca")      0 -c-> 7, no arrow a          false
occurrences("bc")   0 -b-> 5 -c-> 7, count 2      2
extend('a')         new state 8, case B
contains("ca")      0 -c-> 7 -a-> 8               true
occurrences("a")    0 -a-> 1, count now 1 + 1     2
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct State {
    int len, link;        // longest length, suffix link (-1 only for state 0)
    map<char, int> next;  // arrows
    int own;              // 1 if made for a new letter, 0 for state 0 and clones
};

class SuffixAutomaton {
public:
    vector<State> states{State{0, -1, {}, 0}};  // state 0: the empty string

    void extend(char c) {
        int cur = (int)states.size();
        states.push_back({states[last].len + 1, 0, {}, 1});
        int p = last;
        while (p != -1 && !states[p].next.count(c)) {  // this ending plus c is new
            states[p].next[c] = cur;
            p = states[p].link;
        }
        if (p != -1) {  // case A (p == -1) keeps link = 0
            int q = states[p].next[c];
            if (states[q].len == states[p].len + 1) {
                states[cur].link = q;  // case B: every string of q also ends here
            } else {
                int clone = (int)states.size();  // case C: split q
                State copy = states[q];          // same arrows and same link
                copy.len = states[p].len + 1;
                copy.own = 0;                    // a clone owns no position
                states.push_back(copy);
                while (p != -1 && states[p].next[c] == q) {
                    states[p].next[c] = clone;
                    p = states[p].link;
                }
                states[q].link = states[cur].link = clone;
            }
        }
        last = cur;
        counts.clear();  // outdated
    }

    // The state reached by word, or -1 if it is not a substring.
    int walk(const string& word) const {
        int v = 0;
        for (char c : word) {
            auto it = states[v].next.find(c);
            if (it == states[v].next.end()) return -1;
            v = it->second;
        }
        return v;
    }

    bool contains(const string& word) const { return walk(word) != -1; }

    long long occurrences(const string& word) {  // word must not be empty
        if (counts.empty()) computeCounts();
        int v = walk(word);
        return v == -1 ? 0 : counts[v];
    }

private:
    int last = 0;  // state of the whole text
    vector<long long> counts;

    void computeCounts() {
        vector<int> order(states.size());
        iota(order.begin(), order.end(), 0);
        sort(order.begin(), order.end(), [&](int a, int b) { return states[a].len > states[b].len; });
        counts.assign(states.size(), 0);
        for (int v : order) {  // longest first, so all children of v are already done
            counts[v] += states[v].own;
            if (v != 0) counts[states[v].link] += counts[v];
        }
    }
};

// Brute force check after every letter.
void randomTest() {
    mt19937 rng(7);
    for (int round = 0; round < 150; round++) {
        SuffixAutomaton automaton;
        string text;
        for (int step = rng() % 10; step >= 0; step--) {
            text += (char)('a' + rng() % 3);
            automaton.extend(text.back());
            int n = text.size(), size = automaton.states.size(), arrows = 0;
            map<string, set<int>> ends;  // every substring with its end positions
            for (int l = 0; l < n; l++)
                for (int r = l; r < n; r++) ends[text.substr(l, r - l + 1)].insert(r);
            map<set<int>, int> stateOf;
            set<int> used;
            for (auto& [word, positions] : ends) {
                int v = automaton.walk(word), length = word.size();
                assert(v > 0 && automaton.occurrences(word) == (long long)positions.size());
                assert(stateOf.insert({positions, v}).first->second == v);  // same set, same state
                used.insert(v);
                assert(length <= automaton.states[v].len);
                assert(length > automaton.states[automaton.states[v].link].len);
            }
            assert((int)used.size() == size - 1 && stateOf.size() == used.size());
            for (const State& state : automaton.states) arrows += state.next.size();
            assert(size <= max(2, 2 * n - 1) && (n < 3 || arrows <= 3 * n - 4));
        }
    }
}

int main() {
    SuffixAutomaton automaton;
    assert(!automaton.contains("a"));  // empty text
    for (char c : string("abcbc")) automaton.extend(c);
    assert(automaton.states.size() == 8);
    assert(automaton.contains("cb") && !automaton.contains("ca"));
    assert(automaton.occurrences("bc") == 2 && automaton.occurrences("abc") == 1);
    automaton.extend('a');
    assert(automaton.contains("ca") && automaton.occurrences("a") == 2);

    SuffixAutomaton same, worst;
    for (char c : string("aaaa")) same.extend(c);
    assert(same.states.size() == 5 && same.occurrences("aa") == 3);  // overlaps count
    for (char c : string("abbb")) worst.extend(c);
    assert(worst.states.size() == 7);  // reaches 2n - 1
    randomTest();
    cout << "All tests passed\n";
}
```

**Complexity:** with A different letters and `map`, building is O(n log A) time and O(n) space, and a walk is O(m log A). The counts cost O(n log n) for the sort, after each change of the text.

**Edge cases:** an empty text; `aaaa` (no clones); `abbb`, which reaches 2n - 1 states.

**Follow-up:** "Where is the first copy?" Give a new state `firstEnd = len - 1` (0-based), and let a clone copy it from q. The copy starts at `firstEnd - m + 1`.

### P2. Count distinct substrings with an automaton (Classic, Hard)

**Problem:** Letters arrive one at a time. After each, report how many different non-empty substrings the text has.

**Example:** `abcbc` gives `[1, 3, 6, 9, 12]`. The last letter adds `cbc`, `bcbc` and `abcbc`.

**Pattern:** Suffix automaton

**How to recognize it:** "distinct substrings" plus "after each letter".

**Brute force:** add all new endings to a set after each letter. That is O(n^2) strings with O(n^3) characters.

**Key idea:** the new substrings are exactly the strings of `cur`, so add `len(cur) - len(link(cur))`. A clone only moves strings out of q. For the fourth letter of `abcbc`, that is 4 - 1 = 3.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct State { int len, link; map<char, int> next; };

// As in P1. Returns the new last state.
int extend(vector<State>& st, int last, char c) {
    int cur = st.size(), p = last;
    st.push_back({st[last].len + 1, 0, {}});
    for (; p != -1 && !st[p].next.count(c); p = st[p].link) st[p].next[c] = cur;
    if (p == -1) return cur;
    int q = st[p].next[c], clone = st.size();
    if (st[q].len == st[p].len + 1) { st[cur].link = q; return cur; }
    State copy = st[q];
    copy.len = st[p].len + 1;
    st.push_back(copy);
    for (; p != -1 && st[p].next[c] == q; p = st[p].link) st[p].next[c] = clone;
    st[q].link = st[cur].link = clone;
    return cur;
}

class Solution {
public:
    vector<long long> distinctAfterEachLetter(const string& s) {
        vector<State> st{{0, -1, {}}};
        vector<long long> answer;
        long long total = 0;  // can reach about n * n / 2
        int last = 0;
        for (char c : s) {
            last = extend(st, last, c);
            total += st[last].len - st[st[last].link].len;
            answer.push_back(total);
        }
        return answer;
    }
};

int main() {
    Solution solution;
    assert((solution.distinctAfterEachLetter("abcbc") == vector<long long>{1, 3, 6, 9, 12}));
    assert(solution.distinctAfterEachLetter("").empty());
    assert((solution.distinctAfterEachLetter("aaa") == vector<long long>{1, 2, 3}));
    assert(solution.distinctAfterEachLetter("abcbca").back() == 17);  // 12 + 5 new endings
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log A) time for the whole text, because each letter costs one amortized extension and one subtraction. O(n) space.

### P3. Longest common substring with an automaton (Classic, Hard)

**Problem:** Given strings s and t of up to 100,000 letters, return the longest substring of both. On a tie, return the one that ends first in t.

**Example:** `s = "abcbc"`, `t = "cbcba"` gives `cbc`. `bcb` is as long, but ends later in t.

**Pattern:** Suffix automaton

**How to recognize it:** "common substring" of two long strings. Prepare one, and read the other once.

**Brute force:** search each of the O(m^2) substrings of t in s, at O(n + m) or more each. A DP table takes O(n * m), too slow when both are 100,000 long.

**Key idea:** read t, and keep the longest ending of the part read that occurs in s, as (state, length). On a missing arrow, follow the suffix link and take its `len`. No longer ending is lost: all strings of a state have the same arrows.

**Dry run:**

| t letter | Before (state, length) | Moves | After | Best |
|---|---|---|---|---|
| c | 0, 0 | 0 -c-> 7 | 7, 1 (`c`) | 1 |
| b | 7, 1 | 7 -b-> 4 | 4, 2 (`cb`) | 2 |
| c | 4, 2 | 4 -c-> 6 | 6, 3 (`cbc`) | 3 |
| b | 6, 3 | no `b`: link to 7, length 2. Then 7 -b-> 4 | 4, 3 (`bcb`) | 3 |
| a | 4, 3 | no `a`: link to 5, length 1, then to 0, length 0. Then 0 -a-> 1 | 1, 1 (`a`) | 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct State { int len, link; map<char, int> next; };

// As in P1. Returns the new last state.
int extend(vector<State>& st, int last, char c) {
    int cur = st.size(), p = last;
    st.push_back({st[last].len + 1, 0, {}});
    for (; p != -1 && !st[p].next.count(c); p = st[p].link) st[p].next[c] = cur;
    if (p == -1) return cur;
    int q = st[p].next[c], clone = st.size();
    if (st[q].len == st[p].len + 1) { st[cur].link = q; return cur; }
    State copy = st[q];
    copy.len = st[p].len + 1;
    st.push_back(copy);
    for (; p != -1 && st[p].next[c] == q; p = st[p].link) st[p].next[c] = clone;
    st[q].link = st[cur].link = clone;
    return cur;
}

class Solution {
public:
    string longestCommonSubstring(const string& s, const string& t) {
        vector<State> st{{0, -1, {}}};
        int last = 0;
        for (char c : s) last = extend(st, last, c);
        int v = 0, length = 0, best = 0, bestEnd = 0;
        for (int i = 0; i < (int)t.size(); i++) {
            char c = t[i];
            while (v != 0 && !st[v].next.count(c)) {  // while, not if
                v = st[v].link;
                length = st[v].len;  // the longest string of the shorter state
            }
            if (st[v].next.count(c)) {
                v = st[v].next[c];
                length++;
            }
            if (length > best) {  // strictly longer, so the first one wins
                best = length;
                bestEnd = i + 1;
            }
        }
        return t.substr(bestEnd - best, best);
    }
};

int main() {
    Solution solution;
    assert(solution.longestCommonSubstring("abcbc", "cbcba") == "cbc");
    assert(solution.longestCommonSubstring("abc", "xyz") == "");
    assert(solution.longestCommonSubstring("abc", "") == "");
    assert(solution.longestCommonSubstring("abcbc", "abcbb") == "abcb");
    cout << "All tests passed\n";
}
```

**Complexity:** O((n + m) log A) time. `length` grows by at most 1 per letter of t, and each link step lowers it, so there are at most m link steps. O(n) space, plus the answer.

**Follow-up:** "k strings?" Build on the shortest, because each other string costs a pass over all states. For each other string, record the best length per state and pass it up the suffix links, capped at `len`. Keep the minimum over strings. The answer is the largest minimum.

### P4. k-th lexicographic substring (Classic, Advanced)

**Problem:** Sort the distinct non-empty substrings of s (up to 100,000 letters) in dictionary order. Return the k-th (from 1), or an empty string if there are fewer.

**Example:** for `abcbc` the list is `a, ab, abc, abcb, abcbc, b, bc, bcb, bcbc, c, cb, cbc`. With k = 8 the answer is `bcb`.

**Pattern:** Suffix automaton, K-th by counting

**How to recognize it:** "k-th smallest substring", with n too large to build the list.

**Brute force:** put every substring into a `set`: O(n^2) strings with O(n^3) characters.

**Key idea:** each distinct substring is one path from state 0. If text w leads to v, `total[v]` counts the list entries that start with w. Try letters in order, and skip a branch when k exceeds its total. Arrows go to longer states, so fill totals longest first.

For `abcbc`, states 1 to 7 have totals 5, 4, 3, 2, 4, 1, 3. State 0 has 5 + 4 + 3 = 12.

**Dry run:** k = 8.

| At state | Text so far | k | Action |
|---|---|---|---|
| 0 | empty | 8 | Branch `a` holds 5: skip it, k = 3. Branch `b` holds 4: enter |
| 5 | `b` | 3 | `b` itself is one entry: k = 2. Branch `c` holds 3: enter |
| 7 | `bc` | 2 | `bc` itself: k = 1. Branch `b` holds 2: enter |
| 4 | `bcb` | 1 | `bcb` itself: k = 0, stop. The answer is `bcb` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct State { int len, link; map<char, int> next; };

// As in P1. Returns the new last state.
int extend(vector<State>& st, int last, char c) {
    int cur = st.size(), p = last;
    st.push_back({st[last].len + 1, 0, {}});
    for (; p != -1 && !st[p].next.count(c); p = st[p].link) st[p].next[c] = cur;
    if (p == -1) return cur;
    int q = st[p].next[c], clone = st.size();
    if (st[q].len == st[p].len + 1) { st[cur].link = q; return cur; }
    State copy = st[q];
    copy.len = st[p].len + 1;
    st.push_back(copy);
    for (; p != -1 && st[p].next[c] == q; p = st[p].link) st[p].next[c] = clone;
    st[q].link = st[cur].link = clone;
    return cur;
}

class Solution {
public:
    string kthSubstring(const string& s, long long k) {  // k >= 1
        vector<State> st{{0, -1, {}}};
        int last = 0;
        for (char c : s) last = extend(st, last, c);
        vector<int> order(st.size());
        iota(order.begin(), order.end(), 0);
        sort(order.begin(), order.end(), [&](int a, int b) { return st[a].len > st[b].len; });
        vector<long long> total(st.size(), 1);  // 1 for the string that ends here
        total[0] = 0;                           // the empty string is not in the list
        for (int v : order)
            for (auto& [c, u] : st[v].next) total[v] += total[u];
        if (k > total[0]) return "";

        string answer;
        int v = 0;
        while (k > 0) {
            for (auto& [c, u] : st[v].next) {
                if (k <= total[u]) {
                    answer += c;
                    v = u;
                    k--;  // the entry equal to answer itself
                    break;
                }
                k -= total[u];  // skip this whole branch
            }
        }
        return answer;
    }
};

int main() {
    Solution solution;
    assert(solution.kthSubstring("abcbc", 8) == "bcb");
    assert(solution.kthSubstring("abcbc", 12) == "cbc");  // the last entry
    assert(solution.kthSubstring("abcbc", 13) == "");
    assert(solution.kthSubstring("aaaa", 3) == "aaa");
    assert(solution.kthSubstring("", 1) == "");
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n + n log A) time to build, sort and fill the totals. The walk costs O(L * A) for an answer of length L. O(n) space.

**Follow-up:** "Give every copy its own entry." Use the end position count in place of the 1 in `total`, and subtract it from k on entering a state. For k = 8 the answer becomes `bc`.

## Common pitfalls

1. **Keeping a reference across `push_back`.** `State& old = st[q];` can then point to freed memory. Copy the state, or use indexes.
2. **Moving only one arrow in case C.** Shorter strings would still lead to q. Move every such arrow.
3. **Letting a clone own a position.** Counts become too large. Give it 0.
4. **Processing states by number.** A clone has a high number but a short `len`. Sort by `len`.
5. **Keeping the old length after a suffix link.** Set `length = len(v)`, inside a `while`, not an `if`.
6. **Using `int` for totals.** With n = 100,000 there can be about 5 billion substrings.

## Practice list

- [ ] [Find the Index of the First Occurrence in a String](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/) (LeetCode 28, Easy): the `firstEnd` idea from P1.
- [ ] [Maximum Length of Repeated Subarray](https://leetcode.com/problems/maximum-length-of-repeated-subarray/) (LeetCode 718, Medium): P3 on numbers. A DP also passes.
- [ ] [Longest Duplicate Substring](https://leetcode.com/problems/longest-duplicate-substring/) (LeetCode 1044, Hard): the largest `len` among states with count at least 2.
- [ ] [Last Substring in Lexicographical Order](https://leetcode.com/problems/last-substring-in-lexicographical-order/) (LeetCode 1163, Hard): from state 0, keep taking the largest letter.
- [ ] [Longest Common Subpath](https://leetcode.com/problems/longest-common-subpath/) (LeetCode 1923, Hard): the k strings follow-up of P3, with numbers as letters.

## Interview questions

<details>
<summary><strong>Q1. How can O(n) states hold O(n^2) substrings?</strong></summary>

A state's substrings are endings of one longest string, with consecutive lengths. So `len` and the suffix link describe them all, and no string is stored.

</details>

<details>
<summary><strong>Q2. Why do we sometimes clone a state?</strong></summary>

The shorter strings of q gain a new end position and the longer ones do not. The clone takes the shorter ones, with q's arrows, because their older copies continue the same way.

</details>

<details>
<summary><strong>Q3. Suffix tree, suffix array or suffix automaton?</strong></summary>

A suffix array is compact and gives sorted order. An automaton is short to code, takes new letters at the end, and suits counting and matching. A tree is harder to build.

</details>

<details>
<summary><strong>Q4. How do you find the smallest rotation of a string?</strong></summary>

Build the automaton of `s + s`, start at state 0, and take the smallest letter n times. You cannot get stuck early, because every substring of `s + s` shorter than n has a copy with a letter after it.

</details>
