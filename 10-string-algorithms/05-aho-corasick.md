# Aho-Corasick

> **Level:** Expert · **Priority:** T3 · **Time:** 210 min · **Read first:** [Trie](../07-trees/13-trie.md), [KMP](02-kmp.md) · **Next:** [Suffix arrays and LCP](06-suffix-arrays-and-lcp.md)

Aho-Corasick searches for many words at the same time, and it reads the text only once. It is a trie (a tree of characters) with extra links that tell you where to continue when the next character does not fit. The whole structure is also called the **automaton**.

## Quick revision

- **Use it** to find many patterns in a text, when all patterns are known first.
- Parts: a **trie** of all patterns, **failure links** and **output links**.
- A **node** stands for the string on the path from the root, which is a prefix (starting part) of some pattern. The root is the empty string.
- The **state** is the longest suffix (ending part) of the text read so far that is a node.
- **Failure link:** the longest **proper** (shorter) suffix of a node's string that is also a node.
- Build the links with a **BFS** (level by level), because a link points to a shallower node.
- Link of child `v + c` (node `v`, then letter `c`): try `fail(v)`, `fail(fail(v))` and so on until a node has child `c`. Else use the root. Children of the root always link to the root.
- **Failure chain** of `v`: `fail(v)`, `fail(fail(v))` and so on, down to the root. **Output link:** the nearest node on that chain where a word ends.
- Full transition table: `state = go[state][c]`, one lookup per character.
- **Time:** `O(L * A + n + z)`: total pattern length `L`, alphabet size `A`, text length `n`, `z` reported matches. Space `O(L * A)`.
- To **only count**, store at each node how many words end at the node or on its failure chain.
- To count **strings that avoid** all words, run a DP (dynamic programming) over `(length, state)` and skip bad states.
- For a **cheapest-build DP** over a text, keep only the lowest cost per word node. Then each position visits fewer than `sqrt(2L)` words.

## How to recognize it

If all four answers are yes, think of Aho-Corasick.

1. Are there **many patterns** (a dictionary, a list of banned words)?
2. Do you know **all patterns before** you read the text?
3. Must each match be **exact and contiguous** (a substring, with no gaps and no wildcards)?
4. Is searching one pattern at a time **too slow**, because (number of patterns) times (text length) is too big?

Counting strings that avoid a word list has no text, but uses the same automaton (section 7).

| Words in the problem | What they tell you |
|---|---|
| "find all occurrences of any word from the list" | The basic search |
| "stream", "does some word end here" | Keep one state between calls |
| "highlight" or "censor" listed words | Find the longest word ending at each position |
| "how many times does each word appear" | Count visits to states, then add them up along failure links |
| "build target from these words with minimum cost" | DP over text positions. The automaton lists the words that end at each position |
| "pieces that are prefixes of some word" | The depth of the state is the longest such piece ending here |
| "strings of length n that contain none of these words" | DP over automaton states |
| "longest substring with no forbidden word" | Find the shortest forbidden word ending at each position |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Only one pattern | [KMP](02-kmp.md) or the [Z-algorithm](03-z-algorithm.md) | Linear time with less code. |
| All patterns have the same length | [Rolling hash](04-rabin-karp-and-rolling-hash.md) and a hash set | One window is enough, O(1) per position on average. |
| Only questions about the **start** of words ("starts with", autocomplete) | A plain [trie](../07-trees/13-trie.md) | Every walk starts at the root. |
| The text is fixed and patterns arrive later, one by one | [Suffix array](06-suffix-arrays-and-lcp.md) or [suffix automaton](07-suffix-automaton-and-suffix-tree.md) | Index the text once instead of reading it again for each pattern. |
| Wildcards or regular expressions | [Finite automata and regex](08-finite-automata-and-regex.md) | Here each pattern letter is one fixed character. |
| Words hidden along paths in a grid | A [trie](../07-trees/13-trie.md) with [backtracking](../06-recursion-backtracking-greedy/04-backtracking-constraint-search.md) | There is no single text, and a path may not reuse cells. |
| The letters may be skipped (a subsequence) | [Two pointers](../05-core-patterns/02-two-pointers-same-direction.md) | The automaton only follows contiguous text. |
| Few short patterns and a short text | Check each pattern directly | Easier to get right. |

Costs of the usual choices, for `k` patterns of total length `L`, the longest of length `M`, and a text of length `n`:

| Method | Search time | Good when |
|---|---|---|
| KMP once per pattern | O(k * n + L), including setup | `k` is small |
| Walk a trie from every start position | O(n * M) | Words are short |
| Rolling hash, one pass per distinct length | O(n * d) on average for `d` lengths, plus setup, if you trust equal hashes | Few distinct lengths |
| Aho-Corasick | O(n + z) after the build | Many patterns, long text |

## 1. The idea in plain English

Imagine someone reads you letters, one by one. You are waiting for any of these words: `he`, `she`, `his`, `hers`.

You hear `s`, `h`, `e`. That is `she`, and it also ends with `he`. Then you hear `r`. No word starts with `sher`, but the last letters `her` start `hers`. So you continue from there.

That is the whole algorithm. You always remember **the longest ending of what you heard that is the start of some word** (a whole word counts too). You never go back in the text.

## 2. The trie of all patterns

First put every pattern into one [trie](../07-trees/13-trie.md). Words with the same start share nodes. A `*` marks a node where a word ends. Numbers show creation order.

```text
patterns: he, she, his, hers

(0) root
 +-h- 1 "h"
 |     +-e- 2 "he" *
 |     |     +-r- 8 "her"
 |     |           +-s- 9 "hers" *
 |     +-i- 6 "hi"
 |           +-s- 7 "his" *
 +-s- 3 "s"
       +-h- 4 "sh"
             +-e- 5 "she" *
```

With a trie alone, you must restart at every text position. Failure links remove the restarts.

## 3. Failure links, built by hand with a BFS

The failure link of a node answers one question: **"If I cannot continue from here, what is the longest shorter ending that I can still use?"**

For node 5, `she`, the proper suffixes are `"he"`, `"e"` and `""`. The longest one that is a node is `"he"`, node 2. So `fail(5) = 2`.

### How to compute it

Take a node `v`, its link `fail(v)` and a child `u = v + c`. We want the longest proper suffix of `v + c` that is a node.

- Such a suffix, if not empty, is `s + c`, where `s` is a proper suffix of `v`.
- If `s + c` is a node, then `s` is a node too, because a trie contains every start of its words.
- The proper suffixes of `v` that are nodes are exactly `fail(v)`, `fail(fail(v))` and so on, from long to short. (Any one shorter than `fail(v)` is also a proper suffix of `fail(v)`.)

So stop at the **first** node on that chain with a child `c`. That child is `fail(u)`. If even the root has none, `fail(u)` is the root. Children of the root always get the root.

We visit nodes in **BFS order** (breadth-first search: shorter strings first). Every link we need belongs to a shorter string, so it is already finished.

| Step | Node | Parent's link | What we try | fail | output |
|---|---|---|---|---|---|
| 1 | 1 `h` | | child of the root | 0 | none |
| 2 | 3 `s` | | child of the root | 0 | none |
| 3 | 2 `he` | fail(1) = 0 | root has no `e` | 0 | none |
| 4 | 6 `hi` | fail(1) = 0 | root has no `i` | 0 | none |
| 5 | 4 `sh` | fail(3) = 0 | root has `h` | 1 `h` | none |
| 6 | 8 `her` | fail(2) = 0 | root has no `r` | 0 | none |
| 7 | 7 `his` | fail(6) = 0 | root has `s` | 3 `s` | none |
| 8 | 5 `she` | fail(4) = 1 | node 1 has `e` | 2 `he` | 2 |
| 9 | 9 `hers` | fail(8) = 0 | root has `s` | 3 `s` | none |

Section 5 explains the last column.

A walk of **two** steps, with patterns `aac` and `c`: for node `aac`, the parent `aa` links to `a`, which has no child `c`. So we go on to `fail(a)`, the root. It has child `c`, so `fail(aac) = c`.

With a single pattern, the trie is a straight path, and the link of the node of length `i` has length `pi[i - 1]`, where `pi` is the [KMP](02-kmp.md) prefix function. So Aho-Corasick is "KMP on a trie".

## 4. Searching the text

Read the text one character at a time and keep one **state** (a node number).

1. While the state is not the root and has no child for the character, follow the failure link.
2. Move to the child if there is one. If not, stay at the root.
3. Report the words that end here.

**Dry run** on the text `ushers`, with indexes starting at 0.

| i | Char | From | What happens | To | Words that end here (start index) |
|---|---|---|---|---|---|
| 0 | u | 0 | root has no `u`, stay | 0 | none |
| 1 | s | 0 | child | 3 `s` | none |
| 2 | h | 3 | child | 4 `sh` | none |
| 3 | e | 4 | child | 5 `she` | `she` (1), `he` (2) |
| 4 | r | 5 | no `r`, fail to 2, then child `r` | 8 `her` | none |
| 5 | s | 8 | child | 9 `hers` | `hers` (2) |

### Why the search is fast

The **depth** of a node is the length of its string. One character raises the depth of the state by at most 1. Every failure step lowers it by at least 1. The depth is never negative. So over a text of length `n` there are at most `n` failure steps in total, even though one character may cause many.

### The full transition table

You can also do all failure walking during the build. For every node `v` and letter `c`:

- If `v` has a child `c`, then `go[v][c]` is that child.
- If not, and `v` is the root, then `go[v][c]` is the root.
- If not, then `go[v][c] = go[fail(v)][c]`. The failure node is shallower, so its row is already full.

For example, `she` has no child `r`, so `go[5]['r'] = go[2]['r'] = 8`. Each character is now one lookup. The price is `A` numbers per node, for an alphabet of size `A`.

Without the table, keep a `map` of real children and walk the links while searching (P1): only O(L) memory, good for a large alphabet.

## 5. Output links

At state `she`, the word `he` also ends, because `he` is a suffix of `she`. The state alone does not tell you this.

Every node string that ends here is the state itself or is on its failure chain. You could check them all, but most may be no word at all. With the single pattern `aaaaaaab` and a text of many `a`, almost every character would walk 7 useless nodes. In general that is O(n * M).

The **output link** skips the useless nodes. It points to the nearest node on the failure chain (not counting the node itself) where a word ends.

If a word ends at `fail(v)`, then `output(v) = fail(v)`. Otherwise `output(v) = output(fail(v))`.

To report matches at a state: take the state itself if a word ends there, then follow output links until there is none. Every hop reports a real word, so the total search cost is O(n + z).

How large can `z` be? Different words ending at one position have different lengths. So `k` of them need `1 + 2 + ... + k <= L`, which gives `k <= sqrt(2L)` per position. If all words are different, `z <= n * sqrt(2L)`. Repeated words are reported once per copy, so they can raise `z`.

## 6. Full implementation

The class below uses the full table (`step` reads one character). Words must be non-empty, and words and text must be lowercase. There is no delete, and no `add` after `build`.

The state after each operation:

```text
operation       nodes    new nodes                    word ids
add("he")       3        1 h, 2 he*                   2: [0]
add("she")      6        3 s, 4 sh, 5 she*            5: [1]
add("his")      8        6 hi, 7 his*   (reuses 1)    7: [2]
add("hers")     10       8 her, 9 hers* (reuses 1,2)  9: [3]
build()         10       fail: 4->1  5->2  7->3  9->3, all others 0
                         output: 5->2, all others none
matchesAt(5) = [1, 0]   (she, then he)
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct AhoCorasick {
    struct Node {
        array<int, 26> go;  // before build(): children only. After: every transition
        int fail = 0;       // longest proper suffix that is also a node
        int output = 0;     // nearest word node on the failure chain, 0 means none
        int depth = 0;      // length of this node's string
        vector<int> ids;    // words that end exactly here (equal words share a node)
        Node() { go.fill(-1); }
    };
    vector<Node> nodes = vector<Node>(1);
    vector<int> lengths;  // length of each word, by id
    bool built = false;

    int add(const string& word) {
        assert(!built && !word.empty());
        int v = 0;
        for (char c : word) {
            if (nodes[v].go[c - 'a'] == -1) {
                nodes[v].go[c - 'a'] = (int)nodes.size();
                int depth = nodes[v].depth + 1;
                nodes.emplace_back();  // may move all nodes, so keep indexes, not references
                nodes.back().depth = depth;
            }
            v = nodes[v].go[c - 'a'];
        }
        int id = (int)lengths.size();
        nodes[v].ids.push_back(id);
        lengths.push_back((int)word.size());
        return id;
    }

    void build() {
        assert(!built);
        built = true;
        vector<int> order = {0};  // used as the BFS queue
        for (int head = 0; head < (int)order.size(); head++) {
            int v = order[head];
            int f = nodes[v].fail;
            if (v != 0) nodes[v].output = nodes[f].ids.empty() ? nodes[f].output : f;
            for (int x = 0; x < 26; x++) {
                int child = nodes[v].go[x];
                // For the root this must be 0: a child must never fail to itself.
                int viaFail = (v == 0) ? 0 : nodes[f].go[x];
                if (child == -1) {
                    nodes[v].go[x] = viaFail;
                } else {
                    nodes[child].fail = viaFail;
                    order.push_back(child);
                }
            }
        }
    }

    int step(int state, char c) const {
        assert(built);
        return nodes[state].go[c - 'a'];
    }

    vector<int> matchesAt(int state) const {  // word ids, longest word first
        vector<int> found;
        int v = nodes[state].ids.empty() ? nodes[state].output : state;
        for (; v != 0; v = nodes[v].output)
            found.insert(found.end(), nodes[v].ids.begin(), nodes[v].ids.end());
        return found;
    }

    vector<pair<int, int>> findAll(const string& text) const {  // {start, id}
        vector<pair<int, int>> result;
        int state = 0;
        for (int i = 0; i < (int)text.size(); i++) {
            state = step(state, text[i]);
            for (int id : matchesAt(state)) result.push_back({i - lengths[id] + 1, id});
        }
        return result;
    }
};

void checkLinks(const AhoCorasick& ac) {
    vector<string> label(ac.nodes.size());
    map<string, int> nodeOf = {{"", 0}};
    // Only trie edges go one level down. A parent has a smaller index than its child.
    for (int v = 0; v < (int)ac.nodes.size(); v++)
        for (int x = 0; x < 26; x++) {
            int u = ac.nodes[v].go[x];
            if (ac.nodes[u].depth != ac.nodes[v].depth + 1) continue;
            label[u] = label[v] + char('a' + x);
            nodeOf[label[u]] = u;
        }
    for (int v = 1; v < (int)ac.nodes.size(); v++) {
        int fail = -1, output = 0;
        for (int cut = 1; cut <= (int)label[v].size(); cut++) {  // longer suffixes first
            auto it = nodeOf.find(label[v].substr(cut));
            if (it == nodeOf.end()) continue;
            if (fail == -1) fail = it->second;
            if (output == 0 && !ac.nodes[it->second].ids.empty()) output = it->second;
        }
        assert(ac.nodes[v].fail == fail && ac.nodes[v].output == output);
    }
}

int main() {
    AhoCorasick ac;
    for (string word : {"he", "she", "his", "hers"}) ac.add(word);
    assert(ac.nodes.size() == 10);
    ac.build();
    assert(ac.nodes[4].fail == 1 && ac.nodes[5].fail == 2);
    assert(ac.nodes[7].fail == 3 && ac.nodes[9].fail == 3);
    assert(ac.nodes[5].output == 2 && ac.nodes[9].output == 0);
    assert(ac.step(5, 'r') == 8 && ac.step(8, 's') == 9);
    assert((ac.matchesAt(5) == vector<int>{1, 0}));
    assert((ac.findAll("ushers") == vector<pair<int, int>>{{1, 1}, {2, 0}, {2, 3}}));
    assert(ac.findAll("").empty());

    mt19937 random(7);
    auto randomWord = [&](int length) {
        string s;
        for (int i = 0; i < length; i++) s += char('a' + random() % 3);
        return s;
    };
    for (int round = 0; round < 400; round++) {
        AhoCorasick other;
        vector<string> words(1 + random() % 8);
        for (string& w : words) other.add(w = randomWord(1 + random() % 5));
        other.build();
        checkLinks(other);
        string text = randomWord(random() % 40);
        vector<pair<int, int>> expected;
        for (int start = 0; start < (int)text.size(); start++)
            for (int id = 0; id < (int)words.size(); id++)
                if (text.compare(start, words[id].size(), words[id]) == 0)
                    expected.push_back({start, id});
        vector<pair<int, int>> actual = other.findAll(text);
        sort(actual.begin(), actual.end());
        assert(actual == expected);
    }
    cout << "All tests passed\n";
}
```

**Cost.** `add` is O(word length * A) time. `build` is O(S * A), where `S <= L + 1` is the number of nodes. `step` is O(1) and `findAll` is O(n + z). Space is O(S * A + k) for `k` words.

## 7. DP over the states: count strings that avoid a dictionary

**Question:** how many strings of length `n`, using the first few letters of the alphabet, contain **none** of the forbidden words?

**Tiny example:** letters `a` and `b`, forbidden `aa` and `bab`, length 3. The good strings are `aba`, `abb`, `bba` and `bbb`. The answer is 4.

**Idea.** To know whether the next letter creates a forbidden word, the state is enough: it remembers every ending that can still grow into a word. A state is **bad** if a word ends at it, or at any node on its failure chain. Let `ways[state]` be the number of good strings of the current length that end in that state. Add one letter at a time, and never enter a bad state.

The nodes are `""`, `a`, `aa` (bad), `b`, `ba` and `bab` (bad). The table has the four states that are not bad:

| Length | `""` | `a` | `b` | `ba` | Total |
|---|---|---|---|---|---|
| 0 | 1 | 0 | 0 | 0 | 1 |
| 1 | 0 | 1 | 1 | 0 | 2 |
| 2 | 0 | 0 | 2 | 1 | 3 |
| 3 | 0 | 0 | 2 | 2 | 4 |

The answer is usually asked modulo 1,000,000,007. For a very large `n`, use [matrix exponentiation](../11-math-geometry-games/05-matrix-exponentiation.md) on the transitions, at O(S^3 log n).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Words must be non-empty and use only the first `letters` lowercase letters.
long long countAvoiding(int length, const vector<string>& words, int letters) {
    const long long MOD = 1000000007;
    vector<array<int, 26>> go{array<int, 26>{}};  // 0 means "no child" while inserting
    vector<bool> bad(1, false);
    for (const string& word : words) {
        int v = 0;
        for (char c : word) {
            if (go[v][c - 'a'] == 0) {
                go[v][c - 'a'] = (int)go.size();
                go.push_back(array<int, 26>{});
                bad.push_back(false);
            }
            v = go[v][c - 'a'];
        }
        bad[v] = true;
    }
    vector<int> fail(go.size(), 0), order = {0};
    for (int head = 0; head < (int)order.size(); head++) {
        int v = order[head];
        for (int x = 0; x < 26; x++) {
            int child = go[v][x];
            int viaFail = v == 0 ? 0 : go[fail[v]][x];
            if (child == 0) {
                go[v][x] = viaFail;
            } else {
                fail[child] = viaFail;
                if (bad[viaFail]) bad[child] = true;  // a forbidden word is hidden inside
                order.push_back(child);
            }
        }
    }
    vector<long long> ways(go.size(), 0);
    ways[0] = 1;
    for (int len = 0; len < length; len++) {
        vector<long long> after(go.size(), 0);
        for (int v = 0; v < (int)go.size(); v++)
            for (int x = 0; x < letters; x++) {
                int u = go[v][x];
                if (!bad[u]) after[u] = (after[u] + ways[v]) % MOD;
            }
        ways.swap(after);
    }
    long long total = 0;
    for (long long w : ways) total = (total + w) % MOD;
    return total;
}

int main() {
    assert(countAvoiding(3, {"aa", "bab"}, 2) == 4);
    assert(countAvoiding(0, {"a"}, 2) == 1);  // only the empty string
    assert(countAvoiding(10, {"aa"}, 2) == 144);  // Fibonacci: 2, 3, 5, 8, ..., 144
    assert(countAvoiding(4, {"abca", "bc"}, 3) == 55);  // "abc" is bad through "bc"
    cout << "All tests passed\n";
}
```

**Complexity:** O(S * 26) to build and O(n * S * A) for the DP. Space is O(S * 26).

## 8. Solved problems

### P1. Find all occurrences of a dictionary in a text (Classic, Medium)

**Problem:** Given non-empty words and a text, return every pair (start index, word index) where that word appears in the text, in sorted order. Any characters are allowed, and matches may overlap.

**Example:** `words = ["ab", "b", "bc"]`, `text = "abcb"` gives `(0,0), (1,1), (1,2), (3,1)`. At index 1 both `b` and `bc` start.

**Pattern:** Aho-Corasick

**How to recognize it:** Many words known in advance, one text, and **every** occurrence of **every** word.

**Brute force:** Compare every word at every start position. O(n * L) time, too slow when both are large.

**Key idea:** Any character is possible, so store only real children in a `map`. One function, `advance`, builds the links and reads the text.

**Dry run:** the nodes are 1 `a`, 2 `ab` (word 0), 3 `b` (word 1), 4 `bc` (word 2). Only `ab` has a link away from the root: `fail(ab) = b`, so `output(ab) = b`.

| i | Char | State before | State after | Found (start, word) |
|---|---|---|---|---|
| 0 | a | root | `a` | none |
| 1 | b | `a` | `ab` | (0,0), then by output link (1,1) |
| 2 | c | `ab` | no `c`, fail to `b`, child `bc` | (1,2) |
| 3 | b | `bc` | no `b`, fail to root, child `b` | (3,1) |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Node {
    map<char, int> child;
    int fail = 0, output = 0;
    vector<int> ids;  // words that end here
};

// Falls back until some node has an edge for c. This is the KMP loop.
int advance(const vector<Node>& trie, int state, char c) {
    while (true) {
        auto it = trie[state].child.find(c);
        if (it != trie[state].child.end()) return it->second;
        if (state == 0) return 0;
        state = trie[state].fail;
    }
}

vector<pair<int, int>> findOccurrences(const vector<string>& words, const string& text) {
    vector<Node> trie(1);
    for (int id = 0; id < (int)words.size(); id++) {
        int v = 0;
        for (char c : words[id]) {
            if (!trie[v].child.count(c)) {
                trie[v].child[c] = (int)trie.size();
                trie.emplace_back();
            }
            v = trie[v].child[c];
        }
        trie[v].ids.push_back(id);
    }
    queue<int> pending;  // depth 1 nodes keep fail = 0, so they start the queue
    for (auto& edge : trie[0].child) pending.push(edge.second);
    while (!pending.empty()) {
        int v = pending.front();
        pending.pop();
        for (auto& [c, u] : trie[v].child) {
            int f = advance(trie, trie[v].fail, c);
            trie[u].fail = f;
            trie[u].output = trie[f].ids.empty() ? trie[f].output : f;
            pending.push(u);
        }
    }
    vector<pair<int, int>> found;
    int state = 0;
    for (int i = 0; i < (int)text.size(); i++) {
        state = advance(trie, state, text[i]);
        int v = trie[state].ids.empty() ? trie[state].output : state;
        for (; v != 0; v = trie[v].output)
            for (int id : trie[v].ids) found.push_back({i - (int)words[id].size() + 1, id});
    }
    sort(found.begin(), found.end());  // we found them in order of END position
    return found;
}

int main() {
    using Pairs = vector<pair<int, int>>;
    assert((findOccurrences({"ab", "b", "bc"}, "abcb") == Pairs{{0, 0}, {1, 1}, {1, 2}, {3, 1}}));
    assert(findOccurrences({"abc"}, "").empty());
    assert((findOccurrences({"aa", "aa"}, "aaa") == Pairs{{0, 0}, {0, 1}, {1, 0}, {1, 1}}));
    assert((findOccurrences({"a b", "B"}, "a B a b") == Pairs{{2, 1}, {4, 0}}));
    assert((findOccurrences({"abcd", "bc"}, "abce") == Pairs{{1, 1}}));  // word inside a failed one
    cout << "All tests passed\n";
}
```

**Complexity:** O((L + n) log A + z log z) time, including the sort. Failure walking is linear by the depth argument of section 4, also along each word in the build. Space is O(L + z).

### P2. Count words from a dictionary in a stream (Classic, Medium)

**Problem:** A dictionary of lowercase words is given first. Then lowercase text arrives in chunks. At any time, report the total number of occurrences so far, and the count for each word. Overlaps count, and so does a word split across two chunks.

**Example:** words `a`, `ab`, `bab`, chunks `"ab"` and `"ab"`. The stream is `abab`: `a` appears 2 times, `ab` 2 times, `bab` once. The total is 5.

**Pattern:** Aho-Corasick

**How to recognize it:** A dictionary comes **first**, then a **stream** of chunks, with overlaps and words across borders. You need **counts**, not positions.

**Key idea:** The state carries everything across chunks.

- **Total:** let `here[v]` be the number of words that end at `v` or on its failure chain: its own words plus `here[fail(v)]`. Each character adds `here[state]`.
- **Per word:** only count `visits[state]`. The word of node `w` ends here exactly when `w` is the state itself or is on its failure chain. So in reverse BFS order, every node adds its sum to its failure node.

**Dry run:** the nodes are 1 `a`, 2 `ab`, 3 `b`, 4 `ba`, 5 `bab`.

| Char | New state | here | Total |
|---|---|---|---|
| a | `a` | 1 | 1 |
| b | `ab` | 1 | 2 |
| a | `ba` (from `ab`, through `b`) | 1 | 3 |
| b | `bab` | 2 (`bab` and `ab`) | 5 |

Visits are 1 each for `a`, `ab`, `ba` and `bab`. Backwards: `bab` gives 1 to `ab` (now 2). `ba` gives 1 to `a` (now 2). `ab` gives 2 to `b`. The counts are `a` = 2, `ab` = 2, `bab` = 1.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class StreamCounter {
public:
    explicit StreamCounter(const vector<string>& words) {
        for (const string& word : words) {
            int v = 0;
            for (char c : word) {
                if (go[v][c - 'a'] == 0) {
                    go[v][c - 'a'] = (int)go.size();
                    go.push_back(array<int, 26>{});
                    here.push_back(0);
                }
                v = go[v][c - 'a'];
            }
            here[v]++;
            endNode.push_back(v);
        }
        fail.assign(go.size(), 0);
        visits.assign(go.size(), 0);
        order = {0};
        for (int head = 0; head < (int)order.size(); head++) {
            int v = order[head];
            for (int x = 0; x < 26; x++) {
                int child = go[v][x];
                int viaFail = v == 0 ? 0 : go[fail[v]][x];
                if (child == 0) {
                    go[v][x] = viaFail;
                } else {
                    fail[child] = viaFail;
                    here[child] += here[viaFail];  // viaFail is shallower, so it is final
                    order.push_back(child);
                }
            }
        }
    }

    void feed(const string& chunk) {
        for (char c : chunk) {
            state = go[state][c - 'a'];
            visits[state]++;
            matches += here[state];
        }
    }

    long long total() const { return matches; }

    vector<long long> perWord() const {
        vector<long long> sum = visits;  // a copy, so that feeding can continue
        for (int k = (int)order.size() - 1; k > 0; k--) sum[fail[order[k]]] += sum[order[k]];
        vector<long long> result;
        for (int v : endNode) result.push_back(sum[v]);
        return result;
    }

private:
    vector<array<int, 26>> go{array<int, 26>{}};  // the root
    vector<int> here = {0};
    vector<int> fail, order, endNode;
    vector<long long> visits;
    long long matches = 0;  // many words per character: int can overflow
    int state = 0;
};

int main() {
    StreamCounter counter({"a", "ab", "bab"});
    counter.feed("ab");
    counter.feed("ab");  // "bab" crosses the border between the chunks
    assert(counter.total() == 5);
    assert((counter.perWord() == vector<long long>{2, 2, 1}));
    counter.feed("");  // an empty chunk changes nothing
    StreamCounter repeats({"aa", "aaa", "aa", "z"});
    repeats.feed("aaaa");  // "aa" 3 times (listed twice), "aaa" 2 times
    assert(repeats.total() == 8);
    assert((repeats.perWord() == vector<long long>{3, 2, 3, 0}));
    cout << "All tests passed\n";
}
```

**Complexity:** the build is O(L * 26) time and space. `feed` is O(1) per character, however many words match. `perWord` is O(S + k) for `S` nodes and `k` words.

### P3. Stream of Characters ([LeetCode 1032](https://leetcode.com/problems/stream-of-characters/), Hard)

**Problem:** Build an object from a list of words. Each call `query(letter)` adds one letter to a stream. It returns true if some word is a suffix of the stream so far. There are at most 2,000 words of length at most 200, all lowercase, and at most 40,000 queries.

**Example:** words `abc` and `b`, queries `x`, `a`, `b`, `c` give `false, false, true, true`.

**Pattern:** Aho-Corasick

**How to recognize it:** A fixed word list, a stream, and "is some suffix a word?" after each letter.

**Brute force:** Keep the stream and compare each word with its end. One query can cost 2,000 * 200 = 400,000 comparisons, and 40,000 queries give 16 billion.

**Key idea:** Keep one state. Mark a node as a **hit** if a word ends there **or if its failure node is a hit**. The BFS has already marked that shallower node, so one mark covers the whole chain. You need no output links, because the answer is only yes or no.

**Dry run:** the nodes are `a`, `ab`, `abc` and `b`. `fail(ab) = b`, so `ab` becomes a hit although it is not a word.

| Query | New state | Word ends exactly here? | Hit (answer) |
|---|---|---|---|
| x | root | no | false |
| a | `a` | no | false |
| b | `ab` | no | **true**, from `b` |
| c | `abc` | yes | true |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class StreamChecker {
public:
    StreamChecker(vector<string>& words) {
        for (const string& word : words) {
            int v = 0;
            for (char c : word) {
                if (go[v][c - 'a'] == 0) {
                    go[v][c - 'a'] = (int)go.size();
                    go.push_back(array<int, 26>{});
                    hit.push_back(false);
                }
                v = go[v][c - 'a'];
            }
            hit[v] = true;
        }
        vector<int> fail(go.size(), 0), order = {0};
        for (int head = 0; head < (int)order.size(); head++) {
            int v = order[head];
            for (int x = 0; x < 26; x++) {
                int child = go[v][x];
                int viaFail = v == 0 ? 0 : go[fail[v]][x];
                if (child == 0) {
                    go[v][x] = viaFail;
                } else {
                    fail[child] = viaFail;
                    if (hit[viaFail]) hit[child] = true;
                    order.push_back(child);
                }
            }
        }
    }

    bool query(char letter) {
        state = go[state][letter - 'a'];
        return hit[state];
    }

private:
    vector<array<int, 26>> go{array<int, 26>{}};  // the root
    vector<bool> hit = {false};
    int state = 0;
};

string answers(vector<string> words, const string& stream) {  // '1' for true
    StreamChecker checker(words);
    string result;
    for (char c : stream) result += checker.query(c) ? '1' : '0';
    return result;
}

int main() {
    assert(answers({"abc", "b"}, "xabc") == "0011");
    assert(answers({"cd", "f", "kl"}, "abcdefghijkl") == "000101000001");
    assert(answers({"aab", "x"}, "aaab") == "0001");  // the third 'a' must not reset the state
    cout << "All tests passed\n";
}
```

**Complexity:** the build is O(L * 26) time and space. With `L` up to 400,000, that is about 10 million 4-byte integers (40 MB). Each query is O(1).

**Follow-up:** "Is there a simpler solution?" Yes. Put the **reversed** words in a trie, keep the last 200 letters, and walk from the newest one backwards. A query costs at most 200 steps. Aho-Corasick wins when words are long.

### P4. Construct String with Minimum Cost ([LeetCode 3213](https://leetcode.com/problems/construct-string-with-minimum-cost/), Hard)

**Problem:** Build `target` by joining words from `words`, in any order, each as often as you like. Using `words[i]` costs `costs[i]`. Return the minimum total cost, or -1 if it is impossible. `target` has at most 50,000 letters, and so do all words together. Letters are lowercase, and costs are 1 to 10,000.

**Example:** `target = "abcdef"`, `words = ["abdef","abc","d","def","ef"]`, `costs = [100,1,1,10,5]` gives 7: `abc` + `d` + `ef` costs 1 + 1 + 5.

**Pattern:** Aho-Corasick, 1D DP

**How to recognize it:** A **list of many words**, one `target` **built by appending** them, and a **minimum cost**. The last word of a built prefix is a suffix of that prefix, so a DP over prefixes keeps asking "which words end here?". Output links (section 5) answer that.

**Brute force:** Let `dp[i]` be the cheapest cost of the first `i` characters. For each `i`, compare every word with the text ending there. That is O(n * L) time for text length `n` and total word length `L`: up to 2.5 billion character checks.

**Key idea:** If a word of length `len` and cost `c` ends at position `i`, try `dp[i - len] + c`. Read `target` through the automaton and follow output links to visit exactly those words. Equal words share a node, so keep **only the cheapest cost** there. Then the words visited at one position have different lengths: at most 315 of them, because 1 + 2 + ... + 316 is more than 50,000. Taking the longest or cheapest word greedily can fail, so the DP tries them all.

**Dry run:** `inf` means "cannot be built", and `dp[0] = 0`.

| i | Char | State | Words ending here: candidate | dp[i] |
|---|---|---|---|---|
| 1 | a | `a` | none | inf |
| 2 | b | `ab` | none | inf |
| 3 | c | `abc` | `abc`: dp[0] + 1 = 1 | 1 |
| 4 | d | `d` (fail to root) | `d`: dp[3] + 1 = 2 | 2 |
| 5 | e | `de` | none | inf |
| 6 | f | `def` | `def`: dp[3] + 10 = 11, then `ef`: dp[4] + 5 = 7 | 7 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minimumCost(string target, vector<string>& words, vector<int>& costs) {
        const int NONE = INT_MAX / 2;  // above any real answer (at most 5 * 10^8)
        vector<array<int, 26>> go{array<int, 26>{}};  // 0 means "no child" while inserting
        vector<int> depth = {0}, price = {NONE};  // price: cheapest word ending exactly here
        for (int id = 0; id < (int)words.size(); id++) {
            int v = 0;
            for (char c : words[id]) {
                if (go[v][c - 'a'] == 0) {
                    go[v][c - 'a'] = (int)go.size();
                    go.push_back(array<int, 26>{});
                    depth.push_back(depth[v] + 1);
                    price.push_back(NONE);
                }
                v = go[v][c - 'a'];
            }
            price[v] = min(price[v], costs[id]);
        }
        vector<int> fail(go.size(), 0), output(go.size(), 0), order = {0};
        for (int head = 0; head < (int)order.size(); head++) {
            int v = order[head], f = fail[v];
            if (v != 0) output[v] = price[f] < NONE ? f : output[f];
            for (int x = 0; x < 26; x++) {
                int child = go[v][x];
                int viaFail = v == 0 ? 0 : go[f][x];
                if (child == 0) {
                    go[v][x] = viaFail;
                } else {
                    fail[child] = viaFail;
                    order.push_back(child);
                }
            }
        }
        int n = (int)target.size(), state = 0;
        vector<int> dp(n + 1, NONE);
        dp[0] = 0;
        for (int i = 1; i <= n; i++) {
            state = go[state][target[i - 1] - 'a'];
            // only nodes where a word ends, longest first
            for (int v = price[state] < NONE ? state : output[state]; v != 0; v = output[v])
                dp[i] = min(dp[i], dp[i - depth[v]] + price[v]);
        }
        return dp[n] < NONE ? dp[n] : -1;
    }
};

int solve(const string& target, vector<string> words, vector<int> costs) {
    return Solution().minimumCost(target, words, costs);
}

int main() {
    assert(solve("abcdef", {"abdef", "abc", "d", "def", "ef"}, {100, 1, 1, 10, 5}) == 7);
    assert(solve("aaaa", {"z", "zz", "zzz"}, {1, 10, 100}) == -1);
    assert(solve("a", {"a"}, {7}) == 7);
    assert(solve("abcd", {"abc", "ab", "cd"}, {1, 5, 5}) == 10);  // "abc" first is a dead end
    assert(solve("aaaa", {"a", "aaa", "a"}, {5, 1, 2}) == 3);     // "aaa" (1) + cheaper "a" (2)
    vector<string> many;  // "a", "aa", ... up to 315 letters: the most hops per position
    for (int len = 1; len <= 315; len++) many.push_back(string(len, 'a'));
    // every word costs the same, and 50,000 letters need 159 words
    assert(solve(string(50000, 'a'), many, vector<int>(315, 10000)) == 1590000);
    // 50,000 equal words must become one node with one price
    assert(solve(string(50000, 'a'), vector<string>(50000, "a"), vector<int>(50000, 3)) == 150000);
    cout << "All tests passed\n";
}
```

**Complexity:** O(L * 26) to build. The DP is O(n * sqrt(L)), at most about 16 million hops, because of the 315 limit. Space is O(L * 26 + n).

**Follow-up:** "Can you do it with hashing?" Yes. There are also at most 315 different word lengths. Keep the cheapest cost per word hash, and at each position test every length with prefix [rolling hashes](04-rabin-karp-and-rolling-hash.md). That is O(n * sqrt(L)) on average after setup, if you trust equal hashes.

## Common pitfalls

1. **Building links with DFS or word by word.** The failure node may not exist or have its link yet. Fix: insert all words, then use BFS.
2. **A child of the root that fails to itself.** Looking up `c` from the root finds that child again, and the search loops forever. Fix: give it `fail = 0`.
3. **Checking only words that end exactly at the state.** With `abc` and `b`, you miss `b` inside `ab`. Fix: follow output links, or inherit a flag from `fail`.
4. **Going back to the root after a match.** You lose overlaps, such as `aa` twice in `aaa`. Fix: keep the state.
5. **One word id per node.** A repeated word overwrites the first. Fix: store a list or a count.
6. **Adding a word after the build.** Borrowed transitions look like children, and old links become wrong. Fix: collect all words first, or rebuild.

## Practice list

- [ ] [Index Pairs of a String](https://leetcode.com/problems/index-pairs-of-a-string/) (LeetCode 1065, Easy, Premium): P1, but return sorted `[start, end]` pairs.
- [ ] [Word Break](https://leetcode.com/problems/word-break/) (LeetCode 139, Medium): DP over positions, with output links listing the words that end there.
- [ ] [Minimum Number of Valid Strings to Form Target I](https://leetcode.com/problems/minimum-number-of-valid-strings-to-form-target-i/) (LeetCode 3291, Medium): the state depth is the longest valid piece ending here.
- [ ] [Length of the Longest Valid Substring](https://leetcode.com/problems/length-of-the-longest-valid-substring/) (LeetCode 2781, Hard): move the left edge past the start of the shortest forbidden word ending here.

## Interview questions

<details>
<summary><strong>Q1. Why must the failure links be built with a BFS?</strong></summary>

The link of a node depends on the links of shorter strings, and BFS finishes those first. A DFS could reach a node before the nodes it depends on have their links.

</details>

<details>
<summary><strong>Q2. When would you use something simpler?</strong></summary>

For patterns of one length, a rolling hash and a hash set. For short words, a trie walk from every start, O(n * M) for longest word M.

</details>

<details>
<summary><strong>Q3. How do you count the occurrences of every word without listing the matches?</strong></summary>

I count the visits to each state, then add each count to the failure node in reverse BFS order. The sum at a word node is the count of that word.

</details>

<details>
<summary><strong>Q4. New words are added while the program runs. What do you do?</strong></summary>

If additions are rare, I rebuild. If frequent and each query brings its whole text, I keep automata with 1, 2, 4, 8 and so on words, and merge equal sizes by rebuilding. Each word is rebuilt O(log k) times, and a query reads the text with O(log k) automata.

</details>
