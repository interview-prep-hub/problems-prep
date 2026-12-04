# Palindromes and Manacher's Algorithm

> **Level:** Intermediate · **Priority:** T1 · **Time:** 220 min · **Read first:** [Strings From Zero](../02-arrays-strings-hashing/02-strings-from-zero.md), [Two Pointers: Opposite Ends](../05-core-patterns/01-two-pointers-opposite-ends.md) · **Next:** [KMP String Matching](02-kmp.md)

A **palindrome** is a string that reads the same forward and backward, such as `level` or `abba`. This chapter teaches how to find and count palindromes inside a string: first the O(n^2) way that you must know by heart, then Manacher's algorithm, which does the same work in O(n) time.

## Quick revision

- A **substring** is a part with no gaps. A **subsequence** may skip letters. This chapter is about substrings. A **prefix** is a substring at the start, a **suffix** one at the end.
- Every palindrome has a **center**. A string of length n has `2n - 1` centers: n on a letter (odd length) and n - 1 between two letters (even length).
- **Expand around center:** at each center, move two pointers outward while the letters match. O(n^2) time, O(1) extra space.
- Center number `c` from 0 to `2n - 2` starts at `left = c / 2`, `right = (c + 1) / 2`. One loop covers odd and even.
- **Counting:** every successful expansion step is exactly one palindromic substring.
- **Manacher:** insert `#` around every letter, so that every palindrome has odd length. `p[i]` is the radius at position i.
- `p[i]` equals the **length** of that palindrome in the original string. It starts at `(i - p[i]) / 2`.
- **Mirror idea:** inside the palindrome that reaches furthest right (center C, right edge R), start with `p[i] = min(p[2C - i], R - i)`, then expand.
- Manacher is O(n), because each successful new comparison pushes R to the right.
- `s[l..r]` is a palindrome exactly when `p[l + r + 1] >= r - l + 1`.
- The number of palindromic substrings is the sum of `(p[i] + 1) / 2`.
- **Build a palindrome from letters:** at most one letter may have an odd count.
- **Delete at most one character:** compare from both ends. At the first mismatch, try both deletions.
- **Add characters in front:** find the longest palindromic prefix.
- **Palindrome tree (eertree):** one node for each distinct palindrome. A string of length n has at most n of them.

## How to recognize it

Ask these questions. If the first three answers are yes, use the tools of this chapter.

1. Does the problem talk about reading the same both ways?
2. Must the palindrome be a **substring**: no skipped letters and no reordering?
3. Do you have to find the longest one, count them, or test many pieces?
4. Is the string long, 100,000 letters or more? If yes, use Manacher, because `aaaa...a` makes expanding do billions of steps. If not, expand around centers.

```mermaid
flowchart TD
    A["Palindrome problem"] --> B{"May you reorder the letters?"}
    B -->|"yes"| C["Count the letters"]
    B -->|"no"| D{"May it skip any number of letters?"}
    D -->|"yes"| E["Palindrome DP"]
    D -->|"no"| F{"Is only the whole string tested?"}
    F -->|"yes"| G["Two pointers from both ends"]
    F -->|"no"| H{"Is n large, such as 100000?"}
    H -->|"no"| I["Expand around center"]
    H -->|"yes"| J["Manacher"]
```

| Words in the problem | What they tell you |
|---|---|
| "longest palindromic substring" | Expand around center, or Manacher for large n |
| "how many substrings are palindromes" | Count expansion steps, or add up Manacher radii |
| "can be built with these letters", "rearrange" | Only the letter counts matter |
| "after deleting at most one character" | Two pointers inward, with one branch at the first mismatch |
| "add characters in front to make a palindrome" | Longest palindromic **prefix** |
| "append characters at the end to make a palindrome" | Longest palindromic **suffix** |
| "two non-overlapping palindromic substrings" | Manacher, then the best palindrome on each side of every cut |
| "for each query (l, r), is the substring a palindrome" | One Manacher run, then O(1) per query |
| "distinct palindromic substrings", "letters arrive one by one" | Palindrome tree |
| `n <= 1000` or `n <= 2000` | O(n^2) is enough: expand, or a DP table |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "palindromic **subsequence**", "delete or insert any number of letters" | [Palindrome DP](../09-dynamic-programming/08-palindrome-dp.md) | Letters may be skipped, so there is no single block around a center. |
| "split into palindromes with the fewest cuts" | [Palindrome DP](../09-dynamic-programming/08-palindrome-dp.md) | Finding the palindromes is only half. You also choose cuts. |
| "list **all** ways to split into palindromes" | [Backtracking](../06-recursion-backtracking-greedy/04-backtracking-constraint-search.md) | The output itself can be exponential. |
| "is this whole string a palindrome" | [Two pointers from both ends](../05-core-patterns/01-two-pointers-opposite-ends.md) | One pass from the ends is enough. |
| "is this **linked list** a palindrome" | [Fast and slow pointers](../05-core-patterns/03-fast-and-slow-pointers.md) | You cannot jump to an index. Find the middle and reverse one half. |
| "can this substring be **rearranged** into a palindrome" | [Prefix sums](../05-core-patterns/06-prefix-sums.md) with parity bits (odd or even counts) | Order does not matter, only which letters appear an odd number of times. |
| Palindrome tests while letters of the string **change** | [Rolling hash](04-rabin-karp-and-rolling-hash.md) kept in a [segment tree](../12-advanced-data-structures/01-segment-tree.md) | Manacher radii must be rebuilt after a change. |
| "find pattern t inside text s" | [KMP](02-kmp.md) | There is no mirror, only matching. |
| "longest substring with at most k distinct letters" | [Sliding window](../05-core-patterns/05-sliding-window-variable.md) | That rule survives shrinking. "Is a palindrome" does not, so a window fails. |

## 1. The idea in plain English

Take a strip of paper with one letter in each box. Fold it in the middle. The strip is a palindrome if every two boxes that touch hold the same letter.

The fold line is the **center**. It can go through a box or between two boxes:

```text
odd length:    r a c e c a r           even length:    a b b a
                     ^                                    ^
               center is a letter                center is between two letters
```

**If you remove the first and last letter of a palindrome, a palindrome remains, with the same center.** `racecar` contains `aceca`, which contains `cec`, which contains `e`.

Read it the other way. You can **grow** palindromes from a center, one pair of letters at a time. As soon as one pair does not match, stop. No longer palindrome with this center exists, because it would have to contain that bad pair.

How many centers are there? For n letters there are n letter centers and n - 1 gap centers, so `2n - 1` in total.

## 2. Expand around center

Trace `s = "abaab"`. It has 5 letters, so it has 9 centers. At each center, start with two indexes and move them apart while `s[left] == s[right]`.

| c | left, right at start | Center | Palindromes found, smallest first | Count |
|---|---|---|---|---|
| 0 | 0, 0 | letter `a` | `a` | 1 |
| 1 | 0, 1 | gap | none (`a` and `b` differ) | 0 |
| 2 | 1, 1 | letter `b` | `b`, `aba` | 2 |
| 3 | 1, 2 | gap | none | 0 |
| 4 | 2, 2 | letter `a` | `a` | 1 |
| 5 | 2, 3 | gap | `aa`, `baab` | 2 |
| 6 | 3, 3 | letter `a` | `a` | 1 |
| 7 | 3, 4 | gap | none | 0 |
| 8 | 4, 4 | letter `b` | `b` | 1 |

The longest palindrome is `baab`. It has even length, so code that only tries letter centers would miss it. There are 8 palindromic substrings in total.

The columns "left, right at start" follow a formula: `left = c / 2` and `right = (c + 1) / 2`, with whole-number division. So one loop handles both kinds of center:

```cpp snippet
for (int c = 0; c < 2 * n - 1; c++) {
    int left = c / 2, right = (c + 1) / 2;  // equal for a letter, neighbours for a gap
    while (left >= 0 && right < n && s[left] == s[right]) {
        // s[left..right] is a palindrome
        left--;
        right++;
    }
    int length = right - left - 1;  // longest palindrome with this center
}
```

After the loop, `left` and `right` are one step **outside** the palindrome. That is why the length is `right - left - 1`.

**Cost.** There are `2n - 1` centers, and each can grow about n / 2 steps. That is O(n^2) time in the worst case and O(1) extra space. A [DP table](../09-dynamic-programming/08-palindrome-dp.md) has the same time but needs O(n^2) memory, so expanding is usually the better answer for substrings.

## 3. Manacher's algorithm: reuse the mirror

Expanding forgets everything after each center. But inside a big palindrome, the right half mirrors the left half, so much of what you learned on the left is true on the right. **Manacher's algorithm** uses this.

### Step 1: make every palindrome odd

Put a `#` before, between and after the letters. Call the new string `t`. It has `2n + 1` characters.

```text
s = abba          t = # a # b # b # a #
                              ^
                      center of "abba" is now a real position (index 4)
```

Now every center is a position of `t`, and there is no special even case. The **radius** `p[i]` is the number of steps you can take from `i` to both sides while the characters still match.

```text
index    0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16
t        #  a  #  a  #  b  #  a  #  a  #  a  #  b  #  x  #
p        0  1  2  1  0  5  0  1  2  5  2  1  0  1  0  1  0
```

Here `s = "aabaaabx"`. Three facts connect `t` back to `s`:

- **`p[i]` is the length of the palindrome in `s`.** A longest palindrome in `t` always ends with `#` on both sides: if it ended on two equal letters, the next `#` on each side would also match. A piece of `t` with radius r that starts and ends with `#` holds exactly r letters.
- **It starts at index `(i - p[i]) / 2` in `s`.** At `i = 9`: `p = 5` and `(9 - 5) / 2 = 2`, which gives `s.substr(2, 5) = "baaab"`.
- **`#` may even appear inside `s`.** Positions `i - k` and `i + k` are both even or both odd. So an added `#` is only compared with an added `#`, and a letter of `s` only with a letter of `s`.

### Step 2: the mirror idea

Go through `i` from left to right. Remember one palindrome: the one whose right edge reaches furthest. Call its center `C`, its right edge `R = C + p[C]` and its left edge `L = C - p[C]`.

If `i < R`, then `i` lies inside that box. It has a **mirror** `j = 2C - i` on the other side of `C`, and `p[j]` is already known. Inside the box, the surroundings of `i` are the surroundings of `j` read backward. There are three cases.

**Case 1, copy: the mirror palindrome stays strictly inside the box.** Here `i = 7`:

```text
index    0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16
t        #  a  #  a  #  b  #  a  #  a  #  a  #  b  #  x  #
         L        j     C     i        R
C box    <  =  =  =  =  =  =  =  =  =  >
at j           <  -  >
at i                       <  -  >
```

`p[3] = 1`, and the room left is `R - i = 3`. The match and the **mismatch** that stopped it are both inside the box. The mirror shows the same two things at `i`. So `p[7] = 1` exactly.

**Case 2, cut: the mirror palindrome sticks out past L.** Here `i = 13`, with a newer box around `C = 9`:

```text
index    0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16
t        #  a  #  a  #  b  #  a  #  a  #  a  #  b  #  x  #
                     L  j           C           i  R
C box                <  =  =  =  =  =  =  =  =  =  >
at j     <  -  -  -  -  -  -  -  -  -  >
at i                                         <  -  >
```

`p[5] = 5`, but the room is only `R - i = 1`. So `p[13] = 1` exactly. Why not larger? Radius 2 would need `t[11] == t[15]`. Follow `t[11]` through two mirrors:

- The box around `C` says `t[11] == t[7]`.
- The palindrome around `j` says `t[7] == t[3]`.
- `t[3]` is just left of `L`, and `t[15]` is just right of `R`.

If `t[15]` were equal to these, the box around `C` would have grown one more step. It did not grow, so `t[15] != t[11]`. Here `t[11]` is `a` and `t[15]` is `x`.

**Case 3, grow: the mirror palindrome ends exactly on L.** Here `i = 9`, with the box around `C = 5`:

```text
index    0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16
t        #  a  #  a  #  b  #  a  #  a  #  a  #  b  #  x  #
         L  j           C           i  R
C box    <  =  =  =  =  =  =  =  =  =  >
at j     <  -  >
at i                 <  -  -  -  -  -  -  -  -  -  >
```

`p[1] = 1` and `R - i = 1`. You get radius 1 for free. But nothing is known beyond `R`, because those characters have never been compared. So expand by hand. It grows to `p[9] = 5`, and this palindrome becomes the new box: `C = 9`, `R = 14`.

If `i >= R`, there is no mirror to use. Start from radius 0.

All the cases fit in one rule: **start with `p[i] = min(p[j], R - i)` if `i < R`, else 0. Then expand while the characters match.** In cases 1 and 2 the expansion stops at its first test.

```cpp snippet
for (int i = 0; i < m; i++) {                   // m is the length of t
    if (i < edge) p[i] = min(p[2 * center - i], edge - i);
    while (i - p[i] - 1 >= 0 && i + p[i] + 1 < m && t[i - p[i] - 1] == t[i + p[i] + 1]) p[i]++;
    if (i + p[i] > edge) {                      // this palindrome reaches furthest
        center = i;
        edge = i + p[i];
    }
}
```

### Why it is O(n)

Count the comparisons inside the `while` loop.

- **A failed comparison** ends the loop. That happens at most once for each `i`.
- **A successful comparison** happens only when `i >= R`, or in case 3, where the start value already reaches `R`. In both, the new match lies to the right of the old `R`, so the right edge moves forward.

`R` never moves backward and never passes the end of `t`. So there are at most `m` successful and `m` failed comparisons, where `m = 2n + 1`. The total is O(n).

## 4. What the radius array can answer

Run Manacher once. Then many questions become short formulas. Here `n` is the length of `s` and `m = 2n + 1`.

| Question about `s` | Answer from `p` | Why |
|---|---|---|
| Longest palindrome centered on letter `c` | length `p[2c + 1]` (odd) | letter `c` sits at index `2c + 1` of `t` |
| Longest palindrome centered between letters `c - 1` and `c` | length `p[2c]` (even, can be 0) | that gap is the `#` at index `2c` |
| Is `s[l..r]` a palindrome? | `p[l + r + 1] >= r - l + 1` | center `l + r + 1` in `t`; shorter palindromes sit inside the longest |
| Longest palindromic substring | the largest `p[i]`, starting at `(i - p[i]) / 2` | every palindrome has some center |
| Number of palindromic substrings | sum of `(p[i] + 1) / 2` | center `i` holds lengths `p[i]`, `p[i] - 2`, and so on down to 1 or 2 |
| Longest palindromic **prefix** | the largest `p[i]` with `p[i] == i` | its left edge is index 0 of `t` |
| Longest palindromic **suffix** | the largest `p[i]` with `i + p[i] == m - 1` | its right edge is the end of `t` |

### Other tools for the same questions

| Tool | Time | Extra space | Choose it when |
|---|---|---|---|
| Expand around center | O(n^2) | O(1) | n is a few thousand. Easiest to write correctly. |
| Table `dp[i][j]`: is `s[i..j]` a palindrome? | O(n^2) | O(n^2) | n is small and you need many O(1) tests inside another DP. |
| [Rolling hash](04-rabin-karp-and-rolling-hash.md) of `s` and of reversed `s`, plus [binary search](../04-sorting-searching/06-binary-search-basics.md) on each radius | O(n log n) | O(n) | You know hashing well and forgot Manacher. A small chance of a false match remains. |
| Manacher | O(n) | O(n) | n is large and the string does not change. |
| Palindrome tree (next section) | O(n) for a fixed alphabet | O(n * alphabet size) | You need **distinct** palindromes or their counts, or letters arrive one by one. |

## 5. The palindrome tree (eertree)

Manacher tells you about centers. It does not easily answer "how many **different** palindromes are there?". The **palindrome tree**, also called **eertree**, stores each distinct palindromic substring exactly once. It is rare in interviews.

### The parts

- **Node:** one distinct palindrome. The node stores its length, not a copy of the text.
- **Child edge `c`:** goes from palindrome `P` to the palindrome `cPc`.
- **Two roots:** the empty string (length 0), and an imaginary root of length -1. A child `c` of the imaginary root is the single letter `c`, because -1 + 2 = 1.
- **Suffix link:** from a palindrome to its longest palindromic suffix that is shorter than itself. For `abba` that is `a`.

The tree for `s = "abbab"`:

```mermaid
flowchart TD
    I["imaginary root, length -1"] -->|"a"| A["a"]
    I -->|"b"| B["b"]
    E["empty, length 0"] -->|"b"| BB["bb"]
    BB -->|"a"| ABBA["abba"]
    A -->|"b"| BAB["bab"]
```

The suffix links are not drawn: `a` and `b` point to empty, `bb` to `b`, `abba` to `a`, `bab` to `b`, and empty points to the imaginary root.

### Adding one letter

You always remember the longest palindromic suffix of the text so far. A new letter `c` arrives at index `i`. The new longest palindromic suffix has the form `cPc`, where `P` is an old palindromic suffix with `c` just before it.

1. Start at the remembered node. While the letter before it is not `c`, follow the suffix link to the next shorter one. The imaginary root always fits.
2. If that node already has a child `c`, the palindrome was seen before. Otherwise create it.
3. A new single letter links to the empty string. For a longer new node, continue the walk from the next shorter candidate until `c` fits again. The link is the child `c` of that node.

| Add | i | Walk: node tried, and why it fails or fits | Node reached | Suffix link | Distinct | Palindromic substrings so far |
|---|---|---|---|---|---|---|
| a | 0 | empty: nothing before. imaginary: fits | `a` (new) | empty | 1 | 1 |
| b | 1 | `a`: nothing before. empty: `a` before. imaginary: fits | `b` (new) | empty | 2 | 2 |
| b | 2 | `b`: `a` before. empty: `b` before, fits | `bb` (new) | `b` | 3 | 4 |
| a | 3 | `bb`: `a` before, fits | `abba` (new) | `a` | 4 | 6 |
| b | 4 | `abba`: nothing before. `a`: `b` before, fits | `bab` (new) | `b` | 5 | 8 |

The last column grows by the number of palindromes that **end** at the new letter. That is the reached node, its suffix link, the link of that one, and so on. Each node stores this chain length as `depth`.

**Why at most one new palindrome per letter?** Let `Q` be the longest palindromic suffix after adding. A shorter palindromic suffix is the end of `Q`. By the mirror, the same text, read backward, is at the start of `Q`, and reading a palindrome backward changes nothing. So it already appeared earlier. Only `Q` can be new. Therefore a string of length n has **at most n** distinct non-empty palindromic substrings.

### Full implementation

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class PalindromeTree {
    struct Node {
        array<int, 26> child{};  // 0 means "no child": node 0 is never anyone's child
        int length = 0;
        int link = 0;            // longest palindromic suffix that is shorter than this node
        int depth = 0;           // number of non-empty palindromes on the suffix link chain
        int end = -1;            // index where this palindrome first ended
        long long hits = 0;      // times it was the longest palindromic suffix
    };
    vector<Node> nodes;
    string text;
    int last = 1;                // node of the longest palindromic suffix of text
    long long total = 0;

    // Follow suffix links until the newest letter can be added on both sides.
    int findFit(int v) const {
        int i = (int)text.size() - 1;
        while (i - nodes[v].length - 1 < 0 || text[i - nodes[v].length - 1] != text[i])
            v = nodes[v].link;
        return v;                // node 0 has length -1, so it always fits
    }

public:
    PalindromeTree() : nodes(2) {
        nodes[0].length = -1;    // imaginary root. Node 1 is the empty string. Both link to 0
    }
    // Adds a lowercase letter. Returns true if a new distinct palindrome appeared.
    bool add(char c) {
        text += c;
        int letter = c - 'a';
        int parent = findFit(last);
        bool isNew = nodes[parent].child[letter] == 0;
        if (isNew) {
            Node node;
            node.length = nodes[parent].length + 2;
            // A single letter links to the empty string. A longer one searches shorter fits.
            node.link = node.length == 1 ? 1 : nodes[findFit(nodes[parent].link)].child[letter];
            node.depth = nodes[node.link].depth + 1;
            node.end = (int)text.size() - 1;
            nodes.push_back(node);  // the vector may move, so keep indexes, not references
            nodes[parent].child[letter] = (int)nodes.size() - 1;
        }
        last = nodes[parent].child[letter];
        nodes[last].hits++;
        total += nodes[last].depth;
        return isNew;
    }
    int distinct() const { return (int)nodes.size() - 2; }
    long long totalPalindromes() const { return total; }
    string longestSuffix() const { return text.substr(text.size() - nodes[last].length); }

    // How often each distinct palindrome occurs. Building the strings is only for display.
    map<string, long long> occurrences() const {
        vector<long long> count(nodes.size());
        for (int v = 0; v < (int)nodes.size(); v++) count[v] = nodes[v].hits;
        // A link always points to an older node, so go from newest to oldest.
        for (int v = (int)nodes.size() - 1; v >= 2; v--) count[nodes[v].link] += count[v];
        map<string, long long> result;
        for (int v = 2; v < (int)nodes.size(); v++)
            result[text.substr(nodes[v].end - nodes[v].length + 1, nodes[v].length)] = count[v];
        return result;
    }
};

int main() {
    PalindromeTree tree;
    assert(tree.distinct() == 0 && tree.longestSuffix() == "");  // empty tree
    for (char c : string("abbab")) {
        bool isNew = tree.add(c);
        cout << "add " << c << ": suffix " << tree.longestSuffix() << (isNew ? " (new)" : " (seen)")
             << ", distinct " << tree.distinct() << ", total " << tree.totalPalindromes() << "\n";
    }
    for (auto& [word, times] : tree.occurrences()) cout << "[" << word << " x" << times << "]";
    cout << "\n";

    PalindromeTree other;
    for (char c : string("abc")) other.add(c);
    assert(!other.add('a') && other.distinct() == 3);            // "a" was seen before

    mt19937 random(7);
    for (int trial = 0; trial < 200; trial++) {
        PalindromeTree fast;
        map<string, long long> model;
        long long modelTotal = 0;
        string text;
        int size = random() % 20 + 1;
        for (int i = 0; i < size; i++) {
            text += char('a' + random() % 3);
            size_t before = model.size();
            string longest;
            for (int left = 0; left <= i; left++) {
                string part = text.substr(left);
                if (!equal(part.begin(), part.end(), part.rbegin())) continue;
                if (longest.empty()) longest = part;
                model[part]++;
                modelTotal++;
            }
            assert(fast.add(text.back()) == (model.size() > before));
            assert(model.size() - before <= 1);
            assert(fast.distinct() == (int)model.size() && fast.longestSuffix() == longest);
            assert(fast.totalPalindromes() == modelTotal);
        }
        assert(fast.occurrences() == model);
    }
    cout << "All tests passed\n";
}
```

```text output
add a: suffix a (new), distinct 1, total 1
add b: suffix b (new), distinct 2, total 2
add b: suffix bb (new), distinct 3, total 4
add a: suffix abba (new), distinct 4, total 6
add b: suffix bab (new), distinct 5, total 8
[a x2][abba x1][b x3][bab x1][bb x1]
All tests passed
```

**Cost.** For a fixed alphabet (such as 26 letters), n additions take O(n) time in total. Each step of the first walk shortens the remembered palindrome, and each letter lengthens it by at most 2. The second walk works the same way on that palindrome's suffix link. Memory is O(n * 26) here. A `map` for the children saves memory and adds a log factor.

## 6. Solved problems

### P1. Longest Palindrome ([LeetCode 409](https://leetcode.com/problems/longest-palindrome/), Easy)

**Problem:** You get a string of lowercase and uppercase letters. Return the length of the longest palindrome you can **build** from these letters. `A` and `a` are different letters.

**Example:** `s = "abccccdd"` gives `7`. One answer is `dccaccd`.

**Pattern:** Frequency counting

**How to recognize it:** The words "can be built with" mean that you may reorder the letters. The positions in `s` do not matter, only how many times each letter appears.

**Brute force:** Try every selection and order of letters. The work grows exponentially.

**Key idea:** A palindrome uses letters in mirrored pairs: one on the left, one on the right. Only the middle position may hold a single letter. So take every full pair. If any letter is still unused, put one of them in the middle. No palindrome can do better, because it has at most one letter without a partner.

**Dry run:**

| Letter | Count | Used in pairs | Total so far | Letter left over? |
|---|---|---|---|---|
| a | 1 | 0 | 0 | yes |
| b | 1 | 0 | 0 | yes |
| c | 4 | 4 | 4 | no |
| d | 2 | 2 | 6 | no |

The pairs give 6. The string has 8 letters, so something is left over. Add 1 for the middle: 7.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int longestPalindrome(string s) {
        vector<int> count(128, 0);
        for (char c : s) count[(unsigned char)c]++;
        int length = 0;
        for (int times : count) length += times / 2 * 2;  // half goes left, half goes right
        if (length < (int)s.size()) length++;             // one unused letter fills the middle
        return length;
    }
};

int main() {
    Solution solution;
    assert(solution.longestPalindrome("abccccdd") == 7);
    assert(solution.longestPalindrome("a") == 1);
    assert(solution.longestPalindrome("Aa") == 1);   // case matters
    assert(solution.longestPalindrome("ccc") == 3);  // an odd count is used completely
    assert(solution.longestPalindrome("bbbb") == 4); // nothing left for the middle
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time to count. O(1) space, because the table always has 128 entries.

**Edge cases:** one letter; all counts even (do not add 1); several odd counts (add 1 only once).

**Follow-up:** "Can **all** the letters form a palindrome?" Yes exactly when at most one letter has an odd count: then the method above uses every letter. With two odd counts, both letters need the one middle position.

### P2. Valid Palindrome II ([LeetCode 680](https://leetcode.com/problems/valid-palindrome-ii/), Easy)

**Problem:** Return true if the string can become a palindrome after deleting at most one character. `n <= 100,000`.

**Example:** `s = "cbbcc"` gives `true`. Delete the `c` at index 3 and you get `cbbc`.

**Pattern:** Two pointers: opposite ends

**How to recognize it:** It is the plain palindrome check with a small budget: "at most one" deletion. A budget of one means one branch.

**Brute force:** Delete each character in turn and check the rest. O(n^2) time, which is too slow for this n.

**Key idea:** Compare from both ends while the characters match. At the first mismatch, at `left` and `right`, you must use the deletion now. Delete `s[left]` or `s[right]`, and check that the part between is a palindrome.

Why are these two choices enough? Suppose deleting some index `k` works.

- If `left < k < right`, then `s[left]` and `s[right]` still face each other after the deletion. They differ, so this cannot work.
- If `k < left`, the matched outer letters force `s[k] = s[k+1] = ... = s[left]`. So deleting `k` gives the same string as deleting `left`.
- If `k > right`, the same holds on the right side.

**Dry run:**

| left | right | Characters | Action |
|---|---|---|---|
| 0 | 4 | `c`, `c` | match, move inward |
| 1 | 3 | `b`, `c` | mismatch, branch |
| 2 | 3 | check `s[2..3] = "bc"` | skip left: not a palindrome |
| 1 | 2 | check `s[1..2] = "bb"` | skip right: palindrome, return true |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    // Passes indexes, so no copy of the string is made.
    bool isPalindrome(const string& s, int left, int right) {
        while (left < right)
            if (s[left++] != s[right--]) return false;
        return true;
    }

public:
    bool validPalindrome(string s) {
        int left = 0, right = (int)s.size() - 1;
        while (left < right) {
            if (s[left] != s[right])  // the one deletion must be used on one of these two
                return isPalindrome(s, left + 1, right) || isPalindrome(s, left, right - 1);
            left++;
            right--;
        }
        return true;                  // already a palindrome
    }
};

int main() {
    Solution solution;
    assert(solution.validPalindrome("cbbcc"));   // only "skip right" works
    assert(solution.validPalindrome("ccbbc"));   // only "skip left" works
    assert(solution.validPalindrome("abca"));
    assert(solution.validPalindrome("a"));
    assert(solution.validPalindrome("ab"));
    assert(!solution.validPalindrome("abc"));
    assert(!solution.validPalindrome("abcda"));  // both branches fail
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time: the outer loop and at most two inner checks each walk the string once. O(1) extra space.

**Edge cases:** length 1 or 2 is always true; a string that is already a palindrome.

**Follow-up:** "At most k deletions?" Branching at every mismatch costs about O(2^k * n), fine for a tiny k. For a large k, check that `n - (longest palindromic subsequence) <= k` with [palindrome DP](../09-dynamic-programming/08-palindrome-dp.md). That is [Valid Palindrome III](https://leetcode.com/problems/valid-palindrome-iii/) (LeetCode 1216, Hard, Premium).

### P3. Longest Palindromic Substring ([LeetCode 5](https://leetcode.com/problems/longest-palindromic-substring/), Medium)

**Problem:** Return the longest substring of `s` that is a palindrome.

**Example:** `s = "babad"` gives `"bab"`. `"aba"` has the same length and is also accepted.

**Pattern:** Expand around center

**How to recognize it:** "Longest" plus "palindromic" plus "substring". The limit n <= 1000 allows O(n^2).

**Brute force:** There are O(n^2) substrings, and each test costs O(n). Total O(n^3).

**Key idea:** Grow palindromes from each of the `2n - 1` centers, and keep the longest.

**Dry run:**

| c | Start (left, right) | Longest here | Length | Best so far |
|---|---|---|---|---|
| 0 | 0, 0 | `b` | 1 | `b` |
| 1 | 0, 1 | none | 0 | `b` |
| 2 | 1, 1 | `bab` | 3 | `bab` |
| 3 | 1, 2 | none | 0 | `bab` |
| 4 | 2, 2 | `aba` | 3 | `bab` (not longer) |
| 5 | 2, 3 | none | 0 | `bab` |
| 6 | 3, 3 | `a` | 1 | `bab` |
| 7 | 3, 4 | none | 0 | `bab` |
| 8 | 4, 4 | `d` | 1 | `bab` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    string longestPalindrome(string s) {
        int n = s.size(), bestStart = 0, bestLength = 0;
        for (int c = 0; c < 2 * n - 1; c++) {
            int left = c / 2, right = (c + 1) / 2;
            while (left >= 0 && right < n && s[left] == s[right]) {
                left--;
                right++;
            }
            int length = right - left - 1;  // both pointers are one step too far
            if (length > bestLength) {
                bestLength = length;
                bestStart = left + 1;       // store positions, build the string only once
            }
        }
        return s.substr(bestStart, bestLength);
    }
};

int main() {
    Solution solution;
    assert(solution.longestPalindrome("babad") == "bab");
    assert(solution.longestPalindrome("cbbd") == "bb");          // even length
    assert(solution.longestPalindrome("a") == "a");
    assert(solution.longestPalindrome("aaaa") == "aaaa");
    assert(solution.longestPalindrome("aacabdkacaa") == "aca");  // see pitfall 3
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time: `2n - 1` centers, each growing at most about n / 2 steps. O(1) extra space, not counting the returned string.

**Edge cases:** one character; no palindrome longer than 1; the whole string.

**Follow-up:** "Can you do it in O(n)?" Yes, with Manacher (P5).

### P4. Palindromic Substrings ([LeetCode 647](https://leetcode.com/problems/palindromic-substrings/), Medium)

**Problem:** Count the substrings of `s` that are palindromes, with `1 <= n <= 1000`. Equal text at different positions counts separately.

**Example:** `s = "aaa"` gives `6`: three `a`, two `aa` and one `aaa`.

**Pattern:** Expand around center

**How to recognize it:** "How many substrings are palindromes". It is the loop of P3 with a counter in place of a maximum.

**Brute force:** Test all O(n^2) substrings in O(n) each: O(n^3).

**Key idea:** Every palindrome has exactly one center, and expanding from that center reaches it exactly once. So each successful step adds 1. Nothing is missed and nothing is counted twice. For `aaa` the five centers add 1, 1, 2, 1 and 1.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int countSubstrings(string s) {
        int n = s.size(), count = 0;
        for (int c = 0; c < 2 * n - 1; c++) {
            for (int left = c / 2, right = (c + 1) / 2;
                 left >= 0 && right < n && s[left] == s[right]; left--, right++)
                count++;  // s[left..right] is one more palindrome
        }
        return count;     // at most n(n+1)/2, which fits in int for n <= 1000
    }
};

int main() {
    Solution solution;
    assert(solution.countSubstrings("aaa") == 6);
    assert(solution.countSubstrings("abc") == 3);    // only single letters
    assert(solution.countSubstrings("a") == 1);
    assert(solution.countSubstrings("abaab") == 8);  // the table in section 2
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time and O(1) space.

**Edge cases:** equal letters give the maximum, n(n+1)/2.

**Follow-up:** "n is 100,000?" Add up `(p[i] + 1) / 2` from Manacher, in a `long long`. "Count only **distinct** palindromes?" Use the palindrome tree of section 5.

### P5. Manacher's algorithm (Classic, Hard)

**Problem:** In O(n) time, find the longest palindrome at every center of `s`. Then answer: what is the longest palindromic substring, how many palindromic substrings exist, and is `s[l..r]` a palindrome?

**Example:** `s = "aabaaabx"`: the longest is `"aabaa"` (`"baaab"` ties), there are `15` palindromic substrings, and `s[2..6]` is a palindrome.

**Pattern:** Manacher

**How to recognize it:** You need information about **all** centers or many `(l, r)` tests, and n is too large for O(n^2).

**Brute force:** Expand around every center. O(n^2) time: about 5 billion steps for 100,000 equal letters.

**Key idea:** Section 3: start each radius from its mirror, capped at the right edge, and only then expand.

**Dry run:** `t = "#a#a#b#a#a#a#b#x#"`. "Box" is `C, R` before the step. "New" means `i >= R`.

| i | t[i] | Box | Case | Start | p[i] | New box |
|---|---|---|---|---|---|---|
| 0 | # | 0, 0 | new | 0 | 0 | |
| 1 | a | 0, 0 | new | 0 | 1 | 1, 2 |
| 2 | # | 1, 2 | new | 0 | 2 | 2, 4 |
| 3 | a | 2, 4 | grow (j=1) | 1 | 1 | |
| 4 | # | 2, 4 | new | 0 | 0 | |
| 5 | b | 2, 4 | new | 0 | 5 | 5, 10 |
| 6 | # | 5, 10 | copy (j=4) | 0 | 0 | |
| 7 | a | 5, 10 | copy (j=3) | 1 | 1 | |
| 8 | # | 5, 10 | grow (j=2) | 2 | 2 | |
| 9 | a | 5, 10 | grow (j=1) | 1 | 5 | 9, 14 |
| 10 | # | 9, 14 | copy (j=8) | 2 | 2 | |
| 11 | a | 9, 14 | copy (j=7) | 1 | 1 | |
| 12 | # | 9, 14 | copy (j=6) | 0 | 0 | |
| 13 | b | 9, 14 | cut (j=5) | 1 | 1 | |
| 14 | # | 9, 14 | new | 0 | 0 | |
| 15 | x | 9, 14 | new | 0 | 1 | 15, 16 |
| 16 | # | 15, 16 | new | 0 | 0 | |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Manacher {
    string source;
    vector<int> p;  // p[i] = radius in t = length of that palindrome in source
public:
    explicit Manacher(const string& s) : source(s) {
        string t = "#";
        for (char c : s) { t += c; t += '#'; }
        int m = t.size(), center = 0, edge = 0;
        p.assign(m, 0);
        for (int i = 0; i < m; i++) {
            // The mirror's answer is only trusted up to the edge of the box.
            if (i < edge) p[i] = min(p[2 * center - i], edge - i);
            while (i - p[i] - 1 >= 0 && i + p[i] + 1 < m && t[i - p[i] - 1] == t[i + p[i] + 1])
                p[i]++;
            if (i + p[i] > edge) {
                center = i;
                edge = i + p[i];
            }
        }
    }
    const vector<int>& radii() const { return p; }
    // Needs 0 <= left <= right < length of the string.
    bool isPalindrome(int left, int right) const { return p[left + right + 1] >= right - left + 1; }
    string longest() const {
        int i = max_element(p.begin(), p.end()) - p.begin();
        return source.substr((i - p[i]) / 2, p[i]);
    }
    long long countAll() const {
        long long total = 0;
        for (int radius : p) total += (radius + 1) / 2;
        return total;
    }
};

int main() {
    Manacher example("aabaaabx");
    assert((example.radii() == vector<int>{0, 1, 2, 1, 0, 5, 0, 1, 2, 5, 2, 1, 0, 1, 0, 1, 0}));
    assert(example.longest() == "aabaa" && example.countAll() == 15);
    assert(example.isPalindrome(2, 6) && !example.isPalindrome(0, 6));

    Manacher empty("");
    assert(empty.longest() == "" && empty.countAll() == 0);
    Manacher hashes("a#a");  // the separator may appear in the input
    assert(hashes.longest() == "a#a" && hashes.countAll() == 4);

    mt19937 random(1);
    for (int trial = 0; trial < 500; trial++) {
        string s;
        int n = random() % 12 + 1;
        for (int i = 0; i < n; i++) s += char('a' + random() % 2);
        Manacher fast(s);
        long long count = 0;
        int longest = 0;
        for (int left = 0; left < n; left++)
            for (int right = left; right < n; right++) {
                string part = s.substr(left, right - left + 1);
                bool real = equal(part.begin(), part.end(), part.rbegin());
                assert(fast.isPalindrome(left, right) == real);
                if (real) count++, longest = max(longest, right - left + 1);
            }
        assert(fast.countAll() == count && (int)fast.longest().size() == longest);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because the right edge only moves forward (section 3). O(n) space for `t` and `p`. Each `isPalindrome` call is O(1).

**Edge cases:** the empty string; all letters equal; even-length answers.

### P6. Shortest Palindrome ([LeetCode 214](https://leetcode.com/problems/shortest-palindrome/), Hard)

**Problem:** You may add characters only **in front of** `s`. Return the shortest palindrome you can make. `0 <= n <= 50,000`, lowercase letters.

**Example:** `s = "aacecaaa"` gives `"aaacecaaa"`: one `a` was added.

**Pattern:** Manacher

**How to recognize it:** Adding only in front means the end of `s` stays the end of the answer. The real question is how much of the **start** of `s` is already a palindrome.

**Brute force:** For each prefix, longest first, test if it is a palindrome. O(n^2) time.

**Key idea:** Suppose you add k < n characters. In the new palindrome, the first `n - k` letters of `s` are mirrored onto themselves. So they form a palindrome. To make k small, take the **longest palindromic prefix**, of length `keep`. Then copy the rest of `s`, reversed, to the front. This always works, so it is the shortest. In Manacher terms, a palindrome is a prefix when `p[i] == i`.

**Dry run:** for `"aacecaaa"`, the positions of `t` with `p[i] == i` are:

| i | p[i] | Palindromic prefix |
|---|---|---|
| 0 | 0 | empty |
| 1 | 1 | `a` |
| 2 | 2 | `aa` |
| 7 | 7 | `aacecaa` |

So `keep = 7`. The rest is `"a"`, and the answer is `"a" + "aacecaaa"`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    vector<int> manacher(const string& s) {
        string t = "#";
        for (char c : s) { t += c; t += '#'; }
        int m = t.size(), center = 0, edge = 0;
        vector<int> p(m, 0);
        for (int i = 0; i < m; i++) {
            if (i < edge) p[i] = min(p[2 * center - i], edge - i);
            while (i - p[i] - 1 >= 0 && i + p[i] + 1 < m && t[i - p[i] - 1] == t[i + p[i] + 1]) p[i]++;
            if (i + p[i] > edge) center = i, edge = i + p[i];
        }
        return p;
    }

public:
    string shortestPalindrome(string s) {
        vector<int> p = manacher(s);
        int keep = 0;
        for (int i = 0; i < (int)p.size(); i++)
            if (p[i] == i) keep = i;  // reaches index 0 of t. Later i means a longer prefix
        string front = s.substr(keep);
        reverse(front.begin(), front.end());
        return front + s;
    }
};

int main() {
    Solution solution;
    assert(solution.shortestPalindrome("aacecaaa") == "aaacecaaa");
    assert(solution.shortestPalindrome("abcd") == "dcbabcd");
    assert(solution.shortestPalindrome("") == "");
    assert(solution.shortestPalindrome("aaaa") == "aaaa");        // nothing to add
    assert(solution.shortestPalindrome("xaaaa") == "aaaaxaaaa");  // the long "aaaa" is no prefix
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time and O(n) space.

**Edge cases:** the empty string; `s` already a palindrome; only the first letter is a palindromic prefix.

**Follow-up:** "Solve it with [KMP](02-kmp.md)." Build `s + '#' + reverse(s)` and its prefix function: for each position `i`, the length of the longest prefix that also ends at `i`, but is shorter than the whole piece `0..i`. The last value equals `keep`. The `#`, which is not in `s`, stops a match longer than `s`.

### P7. Maximum Product of the Length of Two Palindromic Substrings ([LeetCode 1960](https://leetcode.com/problems/maximum-product-of-the-length-of-two-palindromic-substrings/), Hard)

**Problem:** Choose two palindromic substrings of **odd** length that do not overlap. Return the largest product of their lengths. `2 <= n <= 100,000`.

**Example:** `s = "ababbb"` gives `9`, from `"aba"` and `"bbb"`.

**Pattern:** Manacher, Prefix and suffix scan

**How to recognize it:** Two pieces that do not overlap can always be separated by a **cut**. So you need, for every cut, the best palindrome on the left and on the right. n = 100,000 rules out O(n^2).

**Brute force:** List all odd palindromes and try all pairs. There can be O(n^2) palindromes, so O(n^4) pairs.

**Key idea:** Let `half[c] = p[2c + 1] / 2` be the number of letters on each side of center `c`. A palindrome ending exactly at `r` with center `c` exists when `c + half[c] >= r`, and its length is `2(r - c) + 1`. The **leftmost** such center gives the longest one. Keep a pointer `c`: if center `c` cannot reach `r`, it cannot reach any later end either, so `c` only moves forward. A running maximum then gives `leftBest[r]`, the best inside `s[0..r]`. Run the same function on the reversed string for the right side.

**Dry run:** `s = "ababbb"`, `half = [0, 1, 1, 0, 1, 0]`.

| r | c after moving | Length ending at r | leftBest[r] |
|---|---|---|---|
| 0 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 |
| 2 | 1 | 3 | 3 |
| 3 | 2 | 3 | 3 |
| 4 | 4 | 1 | 3 |
| 5 | 4 | 3 | 3 |

The right side is `rightBest = [3, 3, 3, 3, 1, 1]`. The cut after index 2 gives `leftBest[2] * rightBest[3] = 9`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    vector<int> manacher(const string& s) {
        string t = "#";
        for (char c : s) { t += c; t += '#'; }
        int m = t.size(), center = 0, edge = 0;
        vector<int> p(m, 0);
        for (int i = 0; i < m; i++) {
            if (i < edge) p[i] = min(p[2 * center - i], edge - i);
            while (i - p[i] - 1 >= 0 && i + p[i] + 1 < m && t[i - p[i] - 1] == t[i + p[i] + 1]) p[i]++;
            if (i + p[i] > edge) center = i, edge = i + p[i];
        }
        return p;
    }
    // best[r] = length of the longest odd palindrome inside s[0..r]
    vector<int> bestPrefix(const string& s) {
        int n = s.size(), c = 0, longest = 0;
        vector<int> p = manacher(s), best(n);
        for (int r = 0; r < n; r++) {
            while (c + p[2 * c + 1] / 2 < r) c++;  // stops at c = r at the latest
            longest = max(longest, 2 * (r - c) + 1);
            best[r] = longest;
        }
        return best;
    }

public:
    long long maxProduct(string s) {
        vector<int> leftBest = bestPrefix(s);
        reverse(s.begin(), s.end());
        vector<int> rightBest = bestPrefix(s);
        reverse(rightBest.begin(), rightBest.end());  // back to the original indexes
        long long answer = 0;
        for (int i = 0; i + 1 < (int)s.size(); i++)   // cut between i and i + 1
            answer = max(answer, (long long)leftBest[i] * rightBest[i + 1]);
        return answer;
    }
};

int main() {
    Solution solution;
    assert(solution.maxProduct("ababbb") == 9);
    assert(solution.maxProduct("zaaaxbbby") == 9);
    assert(solution.maxProduct("ab") == 1);     // smallest input
    assert(solution.maxProduct("aaaaa") == 3);  // 3 * 1: lengths 3 and 3 need 6 letters

    mt19937 random(3);
    for (int trial = 0; trial < 300; trial++) {
        string s;
        int n = random() % 9 + 2;
        for (int i = 0; i < n; i++) s += char('a' + random() % 2);
        vector<pair<int, int>> found;  // (start, length) of every odd palindrome
        for (int start = 0; start < n; start++)
            for (int length = 1; start + length <= n; length += 2) {
                string part = s.substr(start, length);
                if (equal(part.begin(), part.end(), part.rbegin())) found.push_back({start, length});
            }
        long long best = 0;
        for (auto [a, x] : found)
            for (auto [b, y] : found)
                if (a + x <= b) best = max(best, (long long)x * y);
        assert(solution.maxProduct(s) == best);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time: two Manacher runs, and the pointer `c` only moves forward. O(n) space.

**Edge cases:** n = 2; all letters equal; the product can reach about 2.5 billion, so use `long long`.

**Follow-up:** "Even lengths too?" Take the leftmost position `i` of `t` with `i + p[i] >= 2r + 2`. The length is `2r + 2 - i`.

## Common pitfalls

1. **Only odd-length centers.** Starting every expansion with `left = right = i` never finds `"bb"` in `"cbbd"`, so the answer has only one letter. Loop over all `2n - 1` centers.
2. **Wrong `substr` arguments.** `s.substr(a, b)` means start `a` and **length** `b`. For `s[l..r]` write `s.substr(l, r - l + 1)`.
3. **"Longest common substring of `s` and reversed `s`".** It is wrong. For `"aacabdkacaa"` that finds `"aaca"`, which is not a palindrome. A common piece must also sit at mirrored positions.
4. **Copying the mirror without the cap.** `p[i] = p[2 * center - i]` gives `p[13] = 5` instead of 1 in section 3, and expanding never lowers it. Use `min(..., edge - i)`.
5. **Converting a radius wrongly.** In the `#` version the length is `p[i]`, not `2 * p[i] + 1`. The start is `(i - p[i]) / 2`.
6. **Longest substring where a prefix is needed.** In `"xaaaa"` the longest palindrome is `"aaaa"`, but the longest palindromic prefix is `"x"`. Adding in front can only use the prefix.
7. **`int` for counts.** 100,000 equal letters have about 5 billion palindromic substrings. Use `long long`.

## Practice list

- [ ] [Valid Palindrome](https://leetcode.com/problems/valid-palindrome/) (LeetCode 125, Easy): two pointers that skip characters which are not letters or digits.
- [ ] [Palindrome Linked List](https://leetcode.com/problems/palindrome-linked-list/) (LeetCode 234, Easy): find the middle and reverse the second half.
- [ ] [Break a Palindrome](https://leetcode.com/problems/break-a-palindrome/) (LeetCode 1328, Medium): change the first letter in the left half that is not `a`.
- [ ] [Construct K Palindrome Strings](https://leetcode.com/problems/construct-k-palindrome-strings/) (LeetCode 1400, Medium): compare k with the number of odd counts and with n.
- [ ] [Longest Palindrome by Concatenating Two Letter Words](https://leetcode.com/problems/longest-palindrome-by-concatenating-two-letter-words/) (LeetCode 2131, Medium): pair each word with its reverse.
- [ ] [Split Two Strings to Make Palindrome](https://leetcode.com/problems/split-two-strings-to-make-palindrome/) (LeetCode 1616, Medium): match the two outer ends, then test what is left.
- [ ] [Can Make Palindrome from Substring](https://leetcode.com/problems/can-make-palindrome-from-substring/) (LeetCode 1177, Medium): prefix bit masks of odd letter counts.
- [ ] [Palindrome Partitioning](https://leetcode.com/problems/palindrome-partitioning/) (LeetCode 131, Medium): backtracking with an O(1) palindrome test.
- [ ] [Maximum Number of Non-overlapping Palindrome Substrings](https://leetcode.com/problems/maximum-number-of-non-overlapping-palindrome-substrings/) (LeetCode 2472, Hard): greedily take the palindrome of length k or k + 1 that ends first.
- [ ] [Palindrome Pairs](https://leetcode.com/problems/palindrome-pairs/) (LeetCode 336, Hard): split each word into a palindrome and a part whose reverse is another word.

## Interview questions

<details>
<summary><strong>Q1. Why may you stop expanding at the first mismatch?</strong></summary>

A palindrome stays a palindrome when you remove its two outer letters. So every longer palindrome with this center contains all the shorter pairs. If one pair differs, no longer palindrome with this center can exist.

</details>

<details>
<summary><strong>Q2. Why is Manacher O(n) although it has a loop inside a loop?</strong></summary>

Each position has at most one failed comparison. A successful comparison only happens beyond the current right edge, so it pushes that edge forward. The edge never moves back and the transformed string has 2n + 1 characters, so the total is linear.

</details>

<details>
<summary><strong>Q3. How many distinct palindromic substrings can a string of length n have?</strong></summary>

At most n, not counting the empty string. Adding one letter can create only one new palindrome, the longest palindromic suffix, because every shorter one already appeared at the start of it.

</details>

<details>
<summary><strong>Q4. You get many queries "is s[l..r] a palindrome?". What do you build?</strong></summary>

For a fixed string, run Manacher once and answer each query in O(1) with `p[l + r + 1] >= r - l + 1`. A full table also gives O(1) queries but needs O(n^2) memory. If letters can change, I would keep forward and backward hashes in a segment tree, at O(log n) per operation.

</details>

