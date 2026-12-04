# Finite Automata and Regex

> **Level:** Advanced · **Priority:** T3 · **Time:** 240 min · **Read first:** [KMP string matching](02-kmp.md), [DP from zero](../09-dynamic-programming/01-dp-from-zero.md) · **Next:** [Data compression](09-data-compression.md)

A finite automaton is a tiny machine that reads a string one character at a time and remembers only which "situation" it is in. This idea turns messy validation rules into a table, powers pattern matching and regular expressions, and lets you count strings that follow a rule.

## Quick revision

- A **finite automaton** has a fixed set of **states**, **transitions** between them, one **start state** and some **accepting states**.
- The state is everything you remember about the text read so far.
- **DFA:** exactly one next state for each state and character. Running it is `state = table[state][c]`: O(n) time.
- **NFA:** zero, one or many next states, plus **free moves** that read nothing. It accepts if at least one path ends in an accepting state.
- **Matching automaton:** the state is the length of the longest prefix of the pattern that ends the text read so far. State `m` means a match.
- **KMP automaton:** row `s` is a copy of row `pi[s-1]`, and then the letter `pattern[s]` goes to `s + 1`. Row 0 starts as all zeros.
- **Count strings that avoid a word:** keep one count per state, and never enter state `m`.
- **Strings between two bounds:** add the "still equal to the bound" idea from digit DP.
- **Validation** (such as Valid Number): draw the states, fill a table, and accept only if you stop in an accepting state. A missing entry means reject.
- **Regex engine:** compile the pattern into an NFA (**Thompson construction**), then move a **set** of states across the text. O(n * p) time for text length n and pattern length p.
- After every step, follow all free moves. Mark visited states, or a loop of free moves never ends.
- **Shift-Or (Bitap):** keep that set in the bits of one machine word. It works for patterns up to 64 characters.
- **Horspool** and the **good suffix rule** jump over text positions after a failed attempt.

## How to recognize it

Ask these four questions. If all four answers are yes, think of an automaton.

1. Can you read (or build) the string left to right, one character at a time?
2. Can you describe everything that matters about the past with a small, fixed list of situations?
3. Does the next situation depend only on the current one and the next character?
4. Is the question about **accepting**, **finding** or **counting** strings that obey a rule?

| Words in the problem | What they tell you |
|---|---|
| "is this a valid number / identifier / format", with rules about order | Validation DFA, written as a table |
| "does not contain `evil` as a substring", plus "how many strings" | KMP automaton plus DP over its states |
| "between `s1` and `s2`", plus a forbidden word | The same DP with a tight bound, as in [digit DP](../09-dynamic-programming/13-digit-dp.md) |
| "count strings of length n where x may not follow y" | DP over a few states |
| The same count, but n is up to 10^9 or more | Put the transitions in a matrix: [matrix exponentiation](../11-math-geometry-games/05-matrix-exponentiation.md) |
| "regular expression" with `*`, `\|` and brackets | Compile to an NFA and simulate it |
| Only `.` and `*`, or only `?` and `*` | [Two-string DP](../09-dynamic-programming/07-lcs-and-edit-distance.md), or a set of states |
| "pattern length at most 64", very simple matcher wanted | Shift-Or |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Nested brackets or tags to any depth | [Stacks and recursive descent](../03-linked-lists-stacks-queues/06-stack-expressions-and-parentheses.md) | A fixed number of states cannot count an unlimited depth. |
| Find one pattern in one text, nothing more | [KMP](02-kmp.md), or `string::find` if speed is not the point | The full table costs memory that you do not need. |
| Many patterns at once | [Aho-Corasick](05-aho-corasick.md) | It is one automaton for the whole word list. |
| "Is this a palindrome?" for any length | [Two pointers](../05-core-patterns/01-two-pointers-opposite-ends.md). For many substrings, [Manacher](01-palindromes-and-manacher.md) | A finite automaton cannot recognize all palindromes. It would have to remember an unlimited first half. |
| Minimum edits to turn one string into another | [Edit distance](../09-dynamic-programming/07-lcs-and-edit-distance.md) | You minimize a cost over two strings. There is no fixed rule to run. |

## 1. The idea in plain English

Think of a vending machine that opens after 3 coins. It does not remember who you are or when you put in each coin. It remembers only one thing: "0 coins", "1 coin", "2 coins" or "open". Each new coin moves it to the next situation.

Those situations are **states**. A move from one state to another is a **transition**. The machine starts in the **start state**. Some states are **accepting**: if the input ends there, the answer is yes.

A tiny example: **does a string of 0s and 1s contain an even number of 1s?** You do not need the count. You only need to know if it is even or odd. So there are two states.

```mermaid
flowchart LR
    S["start"] --> E(("even"))
    E -- "1" --> O(("odd"))
    O -- "1" --> E
    E -- "0" --> E
    O -- "0" --> O
```

The start state and the only accepting state is `even`. Trace the input `1101`:

| Read | State before | State after |
|---|---|---|
| `1` | even | odd |
| `1` | odd | even |
| `0` | even | even |
| `1` | even | odd |

The input ends in `odd`, so the answer is no. It has three 1s.

This machine is a **DFA** (deterministic finite automaton): for each state and each character there is exactly one next state. "Finite" means that the number of states is fixed before you see the input. So the memory does not grow with the input.

## 2. Validation DFAs: a DFA as a table

A **validation DFA** checks if a string has an allowed shape. It fits when the rules talk about order, such as "a sign may come only first". In code, it is a table: `table[state][kind of character]`. A missing move goes to a **dead state**, which no input can leave.

Design it in this order:

1. Decide what you must remember. Each different memory is one state.
2. Group the characters into kinds, such as "digit" and "sign".
3. For every state and kind, write the next state, or "dead".
4. Mark the accepting states.

**Example 1: is a binary number divisible by 3?** Remember only the remainder. Adding a bit `b` on the right turns the value `v` into `2v + b`. So the remainder `r` turns into `(2r + b) % 3`. State 0 is the start and the only accepting state. For `1001` (which is 9), the states are 0, 1, 2, 1, 0. So the answer is yes.

**Example 2: an integer with an optional sign.**

| State | digit | sign | Accepting? |
|---|---|---|---|
| 0, start | 2 | 1 | no |
| 1, after the sign | 2 | dead | no |
| 2, in the digits | 2 | dead | yes |

[P2](#p2-valid-number-leetcode-65-hard) turns such a table into code, with more states.

## 3. String matching with a finite automaton

Now the task is to find the pattern `abac` inside a text, using the alphabet (set of allowed letters) `a`, `b`, `c`.

A **prefix** is a start of a string. A **suffix** is an end of a string. Define the state like this:

> **State s** = the length of the longest prefix of the pattern that is also a suffix of the text read so far.

In plain words: "how much of the pattern have I matched right now?" There are 5 states, 0 to 4. State 4 means that a full match ends here.

To fill one cell, take the matched prefix, add the new character, and ask for the longest pattern prefix that ends this new string. For example, in state 3 (`aba`) you read `b`. The string is `abab`. Its longest end that is also a start of `abac` is `ab`. So the next state is 2.

| State | Matched | `a` | `b` | `c` |
|---|---|---|---|---|
| 0 | (nothing) | 1 | 0 | 0 |
| 1 | `a` | 1 | 2 | 0 |
| 2 | `ab` | 3 | 0 | 0 |
| 3 | `aba` | 1 | 2 | 4 |
| 4 | `abac` | 1 | 0 | 0 |

Run it on the text `ababacab`:

| Index | Read | State before | State after | Note |
|---|---|---|---|---|
| 0 | a | 0 | 1 | |
| 1 | b | 1 | 2 | |
| 2 | a | 2 | 3 | |
| 3 | b | 3 | 2 | The match breaks, but `ab` survives |
| 4 | a | 2 | 3 | |
| 5 | c | 3 | 4 | Match ends at 5, so it starts at 5 - 4 + 1 = 2 |
| 6 | a | 4 | 1 | |
| 7 | b | 1 | 2 | |

The text pointer never moves back.

**Why the state is enough.** Let T be the text so far, and s its state. Read one more character `c`. Say the new longest match has length k > 0. Remove `c` from it. What remains is a pattern prefix of length k - 1 that ends T. The longest such prefix has length s, so the shorter one is also an end of `pattern[0..s)`. (Here `pattern[0..s)` means the first s characters.) Also, every end of `pattern[0..s)` plus `c` is an end of T plus `c`. So `pattern[0..s)` and `c` alone decide the new state.

## 4. The KMP automaton: building the table fast

Filling each cell from the definition is slow: you try many lengths and compare strings. The **prefix function** from [KMP](02-kmp.md) gives a fast way. `pi[i]` is the length of the longest proper prefix of `pattern[0..i]` that is also its suffix. ("Proper" means not the whole string.) For `abac`, `pi = [0, 0, 1, 0]`.

In state `s`, with the next character `c`:

- If `s < m` and `c == pattern[s]`, the match grows: go to `s + 1`.
- Otherwise, if `s == 0`, there is nothing to keep: stay at 0.
- Otherwise, do exactly what state `pi[s-1]` does with `c`.

**Why the third rule is right.** The match of length `s` cannot grow with `c`. So any new match must extend a shorter prefix that also ends `pattern[0..s)`. The longest one has length `pi[s-1]`, and all the others are ends of it. So state `pi[s-1]` sees the same candidates. Its row is already built, because `pi[s-1] < s`.

So each row after row 0 is **a copy of an earlier row with one cell changed** (row m has no change). [P1](#p1-build-a-kmp-automaton-classic-medium) does this.

You can even skip the `pi` array. Keep a variable `restart`, starting at 0. After you finish row `s >= 1`, set `restart = table[restart][pattern[s]]`. Before row `s`, it equals `pi[s-1]`.

| | KMP with `pi` only | KMP automaton |
|---|---|---|
| Memory for a pattern of length m, alphabet size A | O(m) | O(m * A) |
| Build time | O(m) | O(m * A) |
| Work for one text character | O(1) amortized (on average over the whole text), but one character can cause many fallbacks | Always one lookup |
| Choose it when | You only search | You run a DP over the states, or the alphabet is small and the text is long |

## 5. DP over an automaton: count strings that avoid a word

**How many strings of length 4 over the letters `a` and `b` do not contain `aba` as a substring (a part with no gaps)?**

Listing them all fails for length 500. Instead, build the matching automaton for `aba` and count **how many strings end in each state**. State 3 means "the word appeared", so a string that enters it is thrown away.

| From state | `a` goes to | `b` goes to |
|---|---|---|
| 0 | 1 | 0 |
| 1 (`a`) | 1 | 2 |
| 2 (`ab`) | 3, thrown away | 0 |

Each row of the next table says how many allowed strings of that length are in each state.

| Length | State 0 | State 1 | State 2 | Total allowed |
|---|---|---|---|---|
| 0 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 0 | 2 |
| 2 | 1 | 2 | 1 | 4 |
| 3 | 2 | 3 | 2 | 7 |
| 4 | 4 | 5 | 3 | 12 |

The answer is 12. Check it: there are 16 strings, and 4 of them contain `aba` (`abaa`, `abab`, `aaba`, `baba`).

This works because the automaton is deterministic. Each string follows exactly one path, so it is counted exactly once.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Strings of this length over the first `letters` lowercase letters that avoid `word`,
// mod 1e9+7. The word is not empty and uses only those letters.
long long countAvoiding(int length, const string& word, int letters) {
    const long long MOD = 1000000007;
    int m = word.size();
    vector<vector<int>> table(m, vector<int>(letters, 0));  // rows for states 0..m-1
    for (int s = 0, restart = 0; s < m; s++) {
        if (s > 0) table[s] = table[restart];
        table[s][word[s] - 'a'] = s + 1;
        if (s > 0) restart = table[restart][word[s] - 'a'];
    }
    vector<long long> ways(m, 0);
    ways[0] = 1;  // the empty string
    for (int step = 0; step < length; step++) {
        vector<long long> following(m, 0);
        for (int s = 0; s < m; s++)
            for (int target : table[s])
                if (target < m) following[target] = (following[target] + ways[s]) % MOD;
        ways = following;
    }
    return accumulate(ways.begin(), ways.end(), 0LL) % MOD;
}

int main() {
    assert(countAvoiding(4, "aba", 2) == 12);
    assert(countAvoiding(0, "aba", 2) == 1);    // only the empty string
    assert(countAvoiding(5, "a", 1) == 0);      // the only string is "aaaaa"
    assert(countAvoiding(6, "aabaa", 2) == 60); // 64 minus aabaaa, aabaab, aaabaa, baabaa
    cout << "All tests passed\n";
}
```

The cost is O(length * m * letters) time. To count the strings that **do** contain the word, take `letters^length` mod 1e9+7, subtract this result, and add the modulus if the difference is negative. For several forbidden words, run the same DP over [Aho-Corasick](05-aho-corasick.md) states.

## 6. Regular expressions and NFAs

A **regular expression** (regex) is a short description of a set of strings. This chapter uses these parts:

| Write | Meaning | Example | Matches |
|---|---|---|---|
| a letter or digit | itself | `a` | `a` |
| `.` | any one character | `a.` | `ab`, `az` |
| `AB` | A, then B | `ab` | `ab` |
| `A\|B` | A or B | `ab\|c` | `ab`, `c` |
| `A*` | A zero or more times | `a*` | empty, `a`, `aaa` |
| `A+` | A one or more times | `a+` | `a`, `aaa` |
| `A?` | A zero or one time | `a?` | empty, `a` |
| `( )` | grouping | `(ab)*` | empty, `abab` |

An **NFA** (nondeterministic finite automaton) is allowed to have several next states for one character. It may also have **free moves** (often written epsilon moves), which change the state without reading anything. It accepts a string if **at least one** path reads the whole string and ends in an accepting state.

### Thompson construction

**Thompson construction** builds an NFA from a regex piece by piece. Every piece, called a **fragment**, has one start state `s` and one end state `t`.

```text
one character x    s --x--> t

AB                 end of A --free--> start of B

A|B                s --free--> A --free--> t
                   s --free--> B --free--> t

A*                 s --free--> A --free--> t
                   s --free--> t                       (skip A)
                   end of A --free--> start of A       (repeat A)

A+                 like A*, without the "skip" move
A?                 like A*, without the "repeat" move
```

Each rule adds at most two states. So a pattern of length p gives O(p) states. Each state has either one character move, or at most two free moves.

### How to run an NFA

Do not try one path and come back when it fails. Instead, keep the **set of all states you could be in**:

1. Start with the start state, plus everything reachable from it by free moves. This is called the **closure**.
2. For each character, follow that character from every state in the set. Take the closure of the results. This is the new set.
3. At the end, accept if the set contains the accepting state.

The set never holds more than all the states, so each character costs O(p). A naive **backtracking** matcher tries the paths one by one. On `(a|a)*b` with a text of n letters `a`, it has two choices at every letter, so it tries about 2^n paths before it fails. The set method does not care how many paths lead to a state.

You can also turn an NFA into a DFA first. Each DFA state stands for one set of NFA states. This is **subset construction**. It gives one lookup per character, but k NFA states can need up to 2^k DFA states.

## 7. Compare with the DP in Regular Expression Matching

[Regular Expression Matching](https://leetcode.com/problems/regular-expression-matching/) (LeetCode 10) allows only letters, `.` and `*`, where `*` repeats the single character before it. The usual answer is a [two-string DP](../09-dynamic-programming/07-lcs-and-edit-distance.md). It is an NFA simulation in disguise.

Let state `j` mean "the first `j` characters of the pattern are used up".

- If `pattern[j+1]` is `*`: there is a free move from `j` to `j + 2` (zero copies). In state `j + 2`, a character that fits `pattern[j]` may keep you there (one more copy). Position `j + 1` is not a state.
- Otherwise: a character that fits `pattern[j]` moves you from `j` to `j + 1`.

In that DP, `dp[i][j]` says whether the first `i` text characters match the first `j` pattern characters. For every state `j`, it is true exactly when `j` is in the set after `i` characters. For pattern `a*ab` and text `aaab`:

| Characters read | 0 | `a` | `aa` | `aaa` | `aaab` |
|---|---|---|---|---|---|
| Set of states | {0, 2} | {2, 3} | {2, 3} | {2, 3} | {4} |

State 4 is the end of the pattern, so the text matches.

| | DP for LeetCode 10 | NFA simulation |
|---|---|---|
| Syntax | `.`, and `*` on one character | Also `\|`, `+`, `?` and groups |
| A state is | A position in the pattern | A state made by the construction |
| Time | O(n * p) | O(n * p) |

## 8. Other fast matchers: good suffix, Horspool, Shift-Or

### The Boyer-Moore good suffix rule

**Boyer-Moore** places the pattern under the text and compares **from right to left**. After a mismatch it may shift the pattern by more than 1. [The KMP chapter](02-kmp.md) shows its bad character rule. The **good suffix rule** uses the part that already matched.

```text
text      x x x a b c a b
shift 0   a b c a b              "ab" matches, then 'c' fails against 'x'
shift 3         a b c a b        the earlier "ab" now sits under the matched "ab"
```

Take the smallest shift that agrees with every matched character that the pattern still covers. If it still covers the place of the mismatch, it must put there a letter **different** from the one that failed. In the picture, the smallest such shift is 3. After a full match, only the first condition applies. Full Boyer-Moore takes the larger of this shift and the bad character shift.

### Horspool

**Horspool** is a simpler relative. After each attempt, look at the text character `x` under the **last** pattern position. Shift so that the last `x` in the pattern (not counting its final position) comes under it. If there is none, shift by the whole length m.

For pattern `cab`, the shifts are: `c` gives 2, `a` gives 1, every other character gives 3. In the text `abxabcab` it tries only the starts 0 (shift 3 because of `x`), 3 (shift 2 because of `c`) and 5 (a match). It is easy to code and fits large alphabets, where long jumps are common. The worst case is O(n * m).

### Shift-Or (Bitap)

For a pattern of at most 64 characters, keep one bit for each prefix. In the easy form, called **Shift-And**, bit `i` is 1 when `pattern[0..i]` ends at the current text position:

```text
state = ((state << 1) | 1) & mask[c]      mask[c] has bit i set when pattern[i] == c
```

For pattern `aba` and text `ababa` (bit 0 is on the right), the states are `001`, `010`, `101`, `010`, `101`. The left bit is 1 after indexes 2 and 4, so matches end there.

**Shift-Or** is the same with all bits flipped: 0 means "matches". The shift brings in a 0 by itself, so the `| 1` disappears. These bits are the state set of the pattern's NFA, updated all at once, so the text costs O(n) time. A position that accepts any digit costs nothing extra: mark it in all ten digit masks.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Both functions return the start indices of the matches. The pattern must not be empty.
vector<int> horspool(const string& pattern, const string& text) {
    int m = pattern.size(), n = text.size();
    vector<int> shift(256, m), found;
    for (int i = 0; i + 1 < m; i++) shift[(unsigned char)pattern[i]] = m - 1 - i;
    for (int start = 0; start + m <= n; start += shift[(unsigned char)text[start + m - 1]])
        if (text.compare(start, m, pattern) == 0) found.push_back(start);
    return found;
}

vector<int> shiftOr(const string& pattern, const string& text) {  // at most 64 characters
    int m = pattern.size();
    vector<uint64_t> mask(256, ~0ULL);
    for (int i = 0; i < m; i++) mask[(unsigned char)pattern[i]] &= ~(1ULL << i);
    uint64_t state = ~0ULL;  // all ones: nothing is matched yet
    vector<int> found;
    for (int i = 0; i < (int)text.size(); i++) {
        state = (state << 1) | mask[(unsigned char)text[i]];
        if ((state >> (m - 1) & 1) == 0) found.push_back(i - m + 1);
    }
    return found;
}

int main() {
    assert(horspool("cab", "abxabcab") == vector<int>({5}));
    assert(shiftOr("aba", "ababa") == vector<int>({0, 2}));
    assert(shiftOr("abc", "ab").empty());  // pattern longer than the text
    assert(shiftOr(string(64, 'a'), string(65, 'a')) == vector<int>({0, 1}));
    assert(horspool("aa", "aaaa") == vector<int>({0, 1, 2}));  // overlapping matches
    assert(horspool("ab", "").empty() && shiftOr("a", "").empty());
    cout << "All tests passed\n";
}
```

## 9. Solved problems

### P1. Build a KMP automaton (Classic, Medium)

**Problem:** Given a non-empty pattern and a text of lowercase letters, build the transition table of the pattern, and return every index where the pattern starts in the text. Matches may overlap.

**Example:** `pattern = "aba"`, `text = "ababa"` gives `[0, 2]`. The two matches share the middle `a`.

**Pattern:** Finite automaton, KMP

**How to recognize it:** The question asks for the table itself, or you need "the next state for any character" in one step. That happens when a DP tries all letters from every state, or when each character of a stream must cost O(1) even in the worst case.

**Brute force:** Fill each cell from the definition by trying every length. With m + 1 states, A letters, up to m + 1 lengths and O(m) per comparison, this is O(m^3 * A).

**Key idea:** A mismatch in state `s` behaves like state `pi[s-1]`. So copy that row, then set the one letter that makes the match grow.

**Dry run:** for `aba`, `pi = [0, 0, 1]`. Only the columns `a` and `b` are shown. Every other letter goes to 0.

| State | Copy of row | Changed cell | `a` | `b` |
|---|---|---|---|---|
| 0 | none, all zeros | `a` to 1 | 1 | 0 |
| 1 | `pi[0]` = 0 | `b` to 2 | 1 | 2 |
| 2 | `pi[1]` = 0 | `a` to 3 | 3 | 0 |
| 3 | `pi[2]` = 1 | none, the pattern is finished | 1 | 2 |

On the text `ababa` the states are 1, 2, 3, 2, 3. State 3 appears after indexes 2 and 4, so the matches start at 0 and 2.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// table[s][c] is the next state. The pattern is non-empty, all input is 'a' to 'z'.
vector<array<int, 26>> buildAutomaton(const string& pattern) {
    int m = pattern.size();
    vector<int> pi(m, 0);
    for (int i = 1; i < m; i++) {
        int k = pi[i - 1];
        while (k > 0 && pattern[i] != pattern[k]) k = pi[k - 1];
        if (pattern[i] == pattern[k]) k++;
        pi[i] = k;
    }
    vector<array<int, 26>> table(m + 1);
    table[0].fill(0);
    for (int s = 0; s <= m; s++) {
        if (s > 0) table[s] = table[pi[s - 1]];  // on a mismatch, act like the shorter match
        if (s < m) table[s][pattern[s] - 'a'] = s + 1;
    }
    return table;
}

vector<int> findAll(const string& pattern, const string& text) {
    auto table = buildAutomaton(pattern);
    int m = pattern.size(), state = 0;
    vector<int> starts;
    for (int i = 0; i < (int)text.size(); i++) {
        state = table[state][text[i] - 'a'];
        if (state == m) starts.push_back(i - m + 1);  // no reset: row m handles overlaps
    }
    return starts;
}

int main() {
    assert(findAll("aba", "ababa") == vector<int>({0, 2}));
    assert(findAll("abac", "ababacab") == vector<int>({2}));
    assert(findAll("a", "").empty());
    assert(findAll("aaa", "aaaaa") == vector<int>({0, 1, 2}));
    mt19937 random(11);
    for (int round = 0; round < 500; round++) {
        string pattern(1 + random() % 6, 'a');
        for (char& c : pattern) c += random() % 3;
        auto table = buildAutomaton(pattern);
        // compare every cell with the definition of a state
        for (int s = 0; s <= (int)pattern.size(); s++)
            for (char c = 'a'; c <= 'c'; c++) {
                string seen = pattern.substr(0, s) + c;
                int k = min(seen.size(), pattern.size());
                while (seen.compare(seen.size() - k, k, pattern, 0, k) != 0) k--;
                assert(table[s][c - 'a'] == k);
            }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(26m + n) time: O(m) for `pi`, 26 cells for each of m + 1 rows, and one lookup per text character. O(26m) space for the table, not counting the output.

**Follow-up:** "What if the characters are any bytes?" Use 256 columns, or keep only `pi` and run the ordinary KMP loop.

### P2. Valid Number ([LeetCode 65](https://leetcode.com/problems/valid-number/), Hard)

**Problem:** Decide whether a string is a number. First comes an optional sign. Then come one or more digits, with at most one dot before, between or after them. Last comes an optional exponent: `e` or `E`, an optional sign, and at least one digit.

**Example:** `"-1.5e+3"` is valid. `"1e"` is not, because the exponent has no digits.

**Pattern:** Finite automaton, State machine parsing

**How to recognize it:** The input is read once, and what a character may mean depends only on what came before: a sign is fine at the start or right after `e`, and nowhere else. That is a small, fixed list of situations.

**Key idea:** Give each situation a state and write the moves as a table. Every rule lives in one table cell.

| State | Meaning (text so far, example) | digit | sign | `.` | `e`/`E` | Accepting? |
|---|---|---|---|---|---|---|
| 0 | nothing yet | 2 | 1 | 3 | - | no |
| 1 | sign (`-`) | 2 | - | 3 | - | no |
| 2 | integer digits (`-1`) | 2 | - | 4 | 5 | **yes** |
| 3 | dot with no digit (`-.`) | 4 | - | - | - | no |
| 4 | dot and some digit (`1.`, `.5`) | 4 | - | - | 5 | **yes** |
| 5 | just read `e` (`1e`) | 7 | 6 | - | - | no |
| 6 | exponent sign (`1e+`) | 7 | - | - | - | no |
| 7 | exponent digits (`1e+3`) | 7 | - | - | - | **yes** |

`.` and `1.` need different states, because only `1.` is a number. `1.` and `1.5` can share a state, because the same endings are valid after both.

**Dry run:** on `-1.5e+3`.

| Read | `-` | `1` | `.` | `5` | `e` | `+` | `3` |
|---|---|---|---|---|---|---|---|
| State after | 1 | 2 | 4 | 4 | 5 | 6 | 7 |

It ends in state 7, which is accepting.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool isNumber(string s) {
        // columns: digit, sign, dot, exponent letter. -1 is the dead state.
        static const int table[8][4] = {
            {2, 1, 3, -1},    // 0: nothing yet
            {2, -1, 3, -1},   // 1: sign
            {2, -1, 4, 5},    // 2: integer digits
            {4, -1, -1, -1},  // 3: dot with no digit
            {4, -1, -1, 5},   // 4: dot and some digit
            {7, 6, -1, -1},   // 5: exponent letter
            {7, -1, -1, -1},  // 6: exponent sign
            {7, -1, -1, -1},  // 7: exponent digits
        };
        int state = 0;
        for (char c : s) {
            int column;
            if (c >= '0' && c <= '9') column = 0;
            else if (c == '+' || c == '-') column = 1;
            else if (c == '.') column = 2;
            else if (c == 'e' || c == 'E') column = 3;
            else return false;
            state = table[state][column];
            if (state == -1) return false;
        }
        return state == 2 || state == 4 || state == 7;
    }
};

int main() {
    Solution solution;
    assert(solution.isNumber("-1.5e+3"));
    assert(!solution.isNumber("1e"));
    assert(solution.isNumber("4."));
    assert(solution.isNumber("-.9"));
    assert(solution.isNumber("4.E2"));
    assert(!solution.isNumber("."));
    assert(!solution.isNumber(".e1"));
    assert(!solution.isNumber("99e2.5"));  // the exponent must be an integer
    assert(!solution.isNumber("--6"));
    // The same rules as a regular expression, compared on every string up to length 5.
    regex rule(R"([+-]?([0-9]+(\.[0-9]*)?|\.[0-9]+)([eE][+-]?[0-9]+)?)");
    vector<string> all = {""};
    for (size_t i = 0; i < all.size(); i++) {
        assert(solution.isNumber(all[i]) == regex_match(all[i], rule));
        if (all[i].size() < 5)
            for (char c : string("1-.ex")) all.push_back(all[i] + c);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, with one table lookup per character. O(1) space, because the table has a fixed size.

**Edge cases:** `"."`, `"+"`, `"e3"`, `"4."`, `".5"`, `"6+1"`, and letters other than `e` and `E` (so `"inf"` is not a number here).

### P3. Regex matching by NFA simulation (Classic, Hard)

**Problem:** Given a well-formed regular expression with letters, digits, `.`, `|`, `*`, `+`, `?` and brackets, decide whether it matches the **whole** text. Brackets are balanced, and each of `*`, `+`, `?` follows a letter, digit, `.` or group.

**Example:** pattern `a*ab` matches `"aaab"`: `a*` takes two letters, then come `a` and `b`. It does not match `"aaa"`, because the final `b` is missing.

**Pattern:** Finite automaton, Recursion

**How to recognize it:** The pattern language has repeats and choices, possibly nested in groups. At one text position you cannot know which choice is right. So you must keep all of them.

**Brute force:** Backtrack over every choice. The time can be exponential, as section 6 shows.

**Key idea:** Do two separate jobs. First **compile**: a [recursive descent parser](../03-linked-lists-stacks-queues/06-stack-expressions-and-parentheses.md) (one function for each grammar rule) builds Thompson fragments. In its comments, `sequence ('|' sequence)*` means: one sequence, then any number of times a `|` and a sequence. Then **simulate**: move the set of possible states across the text.

**Dry run:** on pattern `a*ab` and text `aaab`. The picture is a smaller, hand-merged version of what the code builds.

```text
0 --free--> 1        1 --a--> 2        2 --free--> 1   (repeat)
0 --free--> 3        (skip a*)         2 --free--> 3
3 --a--> 4           4 --b--> 5        5 is accepting
```

| Read | Character moves used | Set after the closure |
|---|---|---|
| (start) | none | {0, 1, 3} |
| `a` | 1 to 2, 3 to 4 | {1, 2, 3, 4} |
| `a` | 1 to 2, 3 to 4 | {1, 2, 3, 4} |
| `a` | 1 to 2, 3 to 4 | {1, 2, 3, 4} |
| `b` | 4 to 5 | {5} |

The final set holds state 5, so the answer is yes. After `aaa` the set does not hold 5, so `"aaa"` fails.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Regex {
public:
    explicit Regex(const string& source) : pattern(source) {
        Fragment whole = parseChoice();
        startState = whole.start;
        acceptState = whole.end;
    }

    bool matches(const string& text) const {
        StateSet current(states.size());
        add(startState, current);
        for (char c : text) {
            StateSet following(states.size());
            for (int s : current.members) {
                char symbol = states[s].symbol;
                if (symbol != 0 && (symbol == '.' || symbol == c)) add(states[s].target, following);
            }
            current = following;
        }
        return current.inside[acceptState];
    }

private:
    struct State {
        char symbol = 0;   // 0 means no character move. '.' fits any character.
        int target = -1;   // where the character move goes
        vector<int> free;  // moves that read nothing
    };
    struct Fragment { int start, end; };  // a returned end has no outgoing moves yet
    struct StateSet {
        vector<int> members;
        vector<bool> inside;
        explicit StateSet(size_t size) : inside(size, false) {}
    };

    string pattern;
    size_t position = 0;
    vector<State> states;
    int startState = 0, acceptState = 0;

    int newState() {
        states.push_back(State());
        return states.size() - 1;
    }
    void link(int from, int to) { states[from].free.push_back(to); }
    bool next(char c) const { return position < pattern.size() && pattern[position] == c; }

    // choice := sequence ('|' sequence)*
    Fragment parseChoice() {
        Fragment left = parseSequence();
        while (next('|')) {
            position++;
            Fragment right = parseSequence();
            Fragment both{newState(), newState()};
            link(both.start, left.start);
            link(both.start, right.start);
            link(left.end, both.end);
            link(right.end, both.end);
            left = both;
        }
        return left;
    }

    // sequence := repeat*
    Fragment parseSequence() {
        int first = newState();
        Fragment whole{first, first};  // matches the empty string so far
        while (position < pattern.size() && !next('|') && !next(')')) {
            Fragment part = parseRepeat();
            link(whole.end, part.start);
            whole.end = part.end;
        }
        return whole;
    }

    // repeat := atom ('*' | '+' | '?')*
    Fragment parseRepeat() {
        Fragment inner = parseAtom();
        while (next('*') || next('+') || next('?')) {
            char op = pattern[position++];
            Fragment outer{newState(), newState()};
            link(outer.start, inner.start);
            link(inner.end, outer.end);
            if (op != '+') link(outer.start, outer.end);  // may skip
            if (op != '?') link(inner.end, inner.start);  // may repeat
            inner = outer;
        }
        return inner;
    }

    // atom := '(' choice ')' | one character
    Fragment parseAtom() {
        if (next('(')) {
            position++;
            Fragment inside = parseChoice();
            position++;  // the closing bracket
            return inside;
        }
        Fragment single{newState(), newState()};
        states[single.start].symbol = pattern[position++];
        states[single.start].target = single.end;
        return single;
    }

    // Adds a state and everything reachable from it by free moves.
    void add(int s, StateSet& set) const {
        if (set.inside[s]) return;  // this also stops cycles of free moves, as in (a*)*
        set.inside[s] = true;
        set.members.push_back(s);
        for (int target : states[s].free) add(target, set);
    }
};

string randomPattern(mt19937& random, int depth) {
    int kind = depth == 0 ? 0 : random() % 4;
    if (kind == 0) return string(1, "ab."[random() % 3]);
    string first = randomPattern(random, depth - 1);
    if (kind == 1) return first + randomPattern(random, depth - 1);
    if (kind == 2) return "(" + first + "|" + randomPattern(random, depth - 1) + ")";
    return "(" + first + ")" + "*+?"[random() % 3];
}

int main() {
    assert(Regex("a*ab").matches("aaab"));
    assert(!Regex("a*ab").matches("aaa"));
    assert(Regex("a(b|c)*d").matches("abcbd"));
    assert(!Regex("a(b|c)*d").matches("abxd"));
    assert(Regex("").matches("") && !Regex("").matches("a"));
    assert(!Regex("(ab)+").matches(""));
    assert(Regex("(a*)*b").matches("aaab"));                 // free moves form a cycle
    assert(!Regex("(a|a)*b").matches(string(10000, 'a')));  // no exponential blow-up
    mt19937 random(5);
    for (int round = 0; round < 300; round++) {
        string pattern = randomPattern(random, 3);
        Regex mine(pattern);
        regex library(pattern);  // the standard library is the simple model
        for (int trial = 0; trial < 20; trial++) {
            string text(random() % 6, 'a');
            for (char& c : text) c += random() % 2;
            assert(mine.matches(text) == regex_match(text, library));
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** Compiling takes O(p) time and creates O(p) states. Matching takes O(n * p) time, because each character visits each state and free move at most once. Space is O(p), including the recursion of the parser and of `add`.

**Follow-up:** "Find a match anywhere in the text, not only the whole text." Add the closure of the start state to the set after every character, and report success as soon as the set holds the accepting state (check this before the first character too).

### P4. Find All Good Strings ([LeetCode 1397](https://leetcode.com/problems/find-all-good-strings/), Hard)

**Problem:** Count the strings of n lowercase letters that are alphabetically between `s1` and `s2` (both included) and do not contain `evil` as a substring. Here `s1 <= s2`, both have length n, `1 <= n <= 500` and `evil` has 1 to 50 letters. Return the count modulo 1,000,000,007.

**Example:** `n = 3`, `s1 = "aaa"`, `s2 = "abc"`, `evil = "ab"` gives `25`. The 26 strings `aa?` are in range and one of them, `aab`, is bad. The strings `aba`, `abb` and `abc` are all bad.

**Pattern:** Automaton DP, Digit DP, KMP

**How to recognize it:** "Count strings" with far too many to list, a range between two bounds, and one forbidden substring. The range asks for [digit DP](../09-dynamic-programming/13-digit-dp.md). The forbidden word asks for the state of a KMP automaton.

**Brute force:** Generate each string in the range and search it for `evil`. There can be 26^500 strings.

**Key idea:** Count the good strings up to `s2`, then subtract the good strings **strictly below** `s1`. To count up to a bound, build strings from left to right and split the prefixes into two groups:

- **Below:** already smaller than the bound's prefix. Any letter may follow. Keep one count for each automaton state.
- **Tight:** equal to the bound's prefix. There is only one such string, so keep only its state. A smaller letter moves it to "below". The bound's own letter keeps it tight. A larger letter is not allowed.

If a prefix reaches state m, it contains `evil` and is thrown away. A dead tight prefix stays dead.

**Dry run:** count the good strings up to `"abc"` with `evil = "ab"`. The live states are 0 and 1.

| After position | Bound letter | Below: [state 0, state 1] | Why | Tight state |
|---|---|---|---|---|
| (start) | | [0, 0] | | 0 |
| 0 | `a` | [0, 0] | no letter is below `a` | 1 |
| 1 | `b` | [0, 1] | the tight string takes `a`, giving `aa` | 2, dead |
| 2 | `c` | [24, 1] | from `aa`: `a` stays in 1, `b` dies, 24 letters go to 0 | dead |

So 24 + 1 = 25 strings are good up to `abc`. Nothing good is strictly below `aaa`. The answer is 25.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int findGoodStrings(int /* n == s1.size() */, string s1, string s2, string evil) {
        int m = evil.size();
        vector<array<int, 26>> table(m);  // rows for the live states 0..m-1
        table[0].fill(0);
        int restart = 0;
        for (int s = 0; s < m; s++) {
            if (s > 0) table[s] = table[restart];
            table[s][evil[s] - 'a'] = s + 1;
            if (s > 0) restart = table[restart][evil[s] - 'a'];
        }
        long long answer = countUpTo(s2, table, true) - countUpTo(s1, table, false);
        return (int)((answer + MOD) % MOD);  // the difference of two remainders can be negative
    }

private:
    static constexpr long long MOD = 1000000007;

    // Good strings of the bound's length that are below it, or equal to it if `inclusive`.
    long long countUpTo(const string& bound, const vector<array<int, 26>>& table, bool inclusive) {
        int m = table.size();
        vector<long long> below(m, 0);
        int tight = 0;  // state of the bound's own prefix, m means it contains evil
        for (char limit : bound) {
            vector<long long> following(m, 0);
            for (int s = 0; s < m; s++)
                for (int c = 0; c < 26; c++) {
                    int t = table[s][c];
                    if (t < m) following[t] = (following[t] + below[s]) % MOD;
                }
            if (tight < m) {
                for (int c = 0; c < limit - 'a'; c++) {
                    int t = table[tight][c];
                    if (t < m) following[t] = (following[t] + 1) % MOD;
                }
                tight = table[tight][limit - 'a'];
            }
            below = following;
        }
        long long total = (inclusive && tight < m) ? 1 : 0;
        for (long long ways : below) total = (total + ways) % MOD;
        return total;
    }
};

int main() {
    Solution solution;
    assert(solution.findGoodStrings(3, "aaa", "abc", "ab") == 25);
    assert(solution.findGoodStrings(2, "aa", "da", "b") == 51);
    assert(solution.findGoodStrings(8, "leetcode", "leetgoes", "leet") == 0);  // all contain it
    assert(solution.findGoodStrings(1, "c", "c", "c") == 0);
    assert(solution.findGoodStrings(2, "aa", "zz", "abc") == 676);  // evil is longer than n
    // compare with a direct check of every string of length 3
    mt19937 random(3);
    for (int round = 0; round < 20; round++) {
        string low(3, 'a'), high(3, 'a'), evil(1 + random() % 3, 'a');
        for (char& c : low) c += random() % 3;
        for (char& c : high) c += random() % 26;
        for (char& c : evil) c += random() % 2;
        if (high < low) swap(low, high);
        int expected = 0;
        for (int value = 0; value < 26 * 26 * 26; value++) {
            string s = {char('a' + value / 676), char('a' + value / 26 % 26), char('a' + value % 26)};
            if (s >= low && s <= high && s.find(evil) == string::npos) expected++;
        }
        assert(solution.findGoodStrings(3, low, high, evil) == expected);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(26 * n * m) time: two bounds, n positions, m states and 26 letters. O(26 * m) space for the table and the counts.

**Edge cases:** `s1` itself is good; every string in the range contains `evil`; `evil` longer than n; a word that overlaps itself, such as `aa`.

**Follow-up:** "There are several forbidden words." Replace the table with an [Aho-Corasick](05-aho-corasick.md) automaton, and throw away every state in which some word ends. The DP does not change.

## Common pitfalls

1. **Going back to state 0 on a mismatch.** Search `aab` in `aaab`. After `aa`, the third `a` does not fit `b`. Resetting loses the match. The right move is to stay in state 2, because `aa` still ends the text.
2. **Going to state 0 after a full match.** Overlapping matches get lost: `aa` occurs twice in `aaa`. Use row m of the table, or fall back to `pi[m-1]`.
3. **Returning true because the input ended without a dead state.** `"1e"` never dies. Check that the final state is accepting.
4. **Forgetting free moves.** Take the closure at the start and after every character. Mark visited states, or `(a*)*` recurses forever.
5. **Counting paths of an NFA.** One string can follow several paths, so it is counted several times. Run counting DP on a DFA.
6. **Subtracting "up to `s1`" in a range count.** That removes `s1` itself. Subtract the count strictly below `s1`, and add the modulus before the last `%`.

## Practice list

- [ ] [Maximum Repeating Substring](https://leetcode.com/problems/maximum-repeating-substring/) (LeetCode 1668, Easy): repeat the word as often as it fits; divide the highest automaton state reached by the word length.
- [ ] [String to Integer (atoi)](https://leetcode.com/problems/string-to-integer-atoi/) (LeetCode 8, Medium): states for spaces, sign, digits and stop.
- [ ] [Knight Dialer](https://leetcode.com/problems/knight-dialer/) (LeetCode 935, Medium): the keys are states and the knight jumps are transitions.
- [ ] [Wildcard Matching](https://leetcode.com/problems/wildcard-matching/) (LeetCode 44, Hard): keep the set of pattern positions.
- [ ] [Student Attendance Record II](https://leetcode.com/problems/student-attendance-record-ii/) (LeetCode 552, Hard): six states cover the two rules.
- [ ] [Count Vowels Permutation](https://leetcode.com/problems/count-vowels-permutation/) (LeetCode 1220, Hard): one count for each last vowel.

## Interview questions

<details>
<summary><strong>Q1. When do you build the full KMP automaton instead of using the prefix function?</strong></summary>

When I need the next state for any letter in constant time, mostly in a DP that tries every letter from every state. For a plain search, the prefix function with O(m) memory is enough.

</details>

<details>
<summary><strong>Q2. Why can a finite automaton not check balanced brackets of any depth?</strong></summary>

Suppose it has k states. Look at the strings with 1 to k + 1 opening brackets. Two of them, with i and j brackets, must end in the same state. Adding i closing brackets to both then ends in the same state, but only the first result is balanced. So the machine is wrong on one of them, and you need a counter or a stack.

</details>

<details>
<summary><strong>Q3. Why do you simulate sets of states instead of backtracking in a regex engine?</strong></summary>

The set simulation costs O(n * p) on every input, while backtracking can be exponential. Backtracking engines still have a use: features such as backreferences, which repeat an earlier captured text, go beyond what a finite automaton can express.

</details>

<details>
<summary><strong>Q4. How do you count strings of length 10^18 that avoid a word of length m?</strong></summary>

The DP step is the same linear map every time, so I write it as an m by m matrix. Entry (s, t) is the number of letters that move state s to state t. I raise the matrix to the power n by repeated squaring, in O(m^3 log n), and add up the row of state 0. This works while m is small.

</details>
