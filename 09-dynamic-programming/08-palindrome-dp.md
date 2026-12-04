# Palindrome DP

> **Level:** Intermediate · **Priority:** T1 · **Time:** 240 min · **Read first:** [Dynamic programming from zero](01-dp-from-zero.md), [LCS and edit distance](07-lcs-and-edit-distance.md) · **Next:** [Interval DP](09-interval-dp.md)

A **palindrome** is a string that reads the same forwards and backwards, such as `"level"` or `"abba"`. This chapter teaches how to solve palindrome questions with a table `dp[i][j]` over pieces of a string: the longest palindrome you can keep, the fewest edits, the fewest cuts and the number of different palindromes.

## Quick revision

- A **substring** is a piece with no gaps. A **subsequence** keeps the order but may skip characters.
- **State:** `dp[i][j]` is the answer for the piece `s[i..j]`, both ends included.
- A cell needs only **shorter** pieces. So fill by length, or loop `i` from `n - 1` down and `j` from `i` up.
- **Palindrome table:** `pal[i][j]` is true when `s[i] == s[j]` and the inside is a palindrome (or `j - i < 2`).
- **Longest palindromic subsequence (LPS):** if `s[i] == s[j]`, then `dp[i+1][j-1] + 2`. Else `max(dp[i+1][j], dp[i][j-1])`.
- Base cases: one character gives 1. An empty piece (`i > j`) gives 0.
- LPS length of `s` equals the LCS length of `s` and `reverse(s)`. An LCS string itself may not be a palindrome.
- **Fewest insertions** anywhere = **fewest deletions** = `n - LPS`.
- **Fewest cuts** into palindromes is a 1D DP on prefixes: try every palindrome that can be the **last piece**.
- **Exactly k pieces:** add the number of pieces to the state.
- **Cost to turn a piece into a palindrome** by changing characters: the number of mirrored pairs that differ.
- **Count different palindromic subsequences:** for each letter, use its first and last place inside `[i, j]`.
- Counting by **positions** and counting **different strings** are two different questions.
- Typical cost: O(n^2) time and O(n^2) space.

## How to recognize it

Ask these questions. If all four answers are yes, use palindrome DP.

1. Does the problem ask for pieces that **read the same both ways**?
2. Must the original order stay, so you **cannot** rearrange the characters?
3. Does it ask for a best value or a count that needs **choices**: skip, insert, change or cut?
4. Is n small enough for n^2 steps? A limit of a few thousand or less fits.

Then ask one more question: **which kind of piece is it?** This decides the table.

```mermaid
flowchart TD
    A["The problem talks about palindromes"] --> B{"May you rearrange the characters?"}
    B -->|"yes"| C["Count how often each character appears. No interval DP"]
    B -->|"no"| D{"What do you keep or build?"}
    D -->|"one unbroken substring"| E["Expand around center, or Manacher"]
    D -->|"skip, delete or insert characters"| F["dp over i and j: longest palindromic subsequence"]
    D -->|"cut the whole string into palindromes"| G["Palindrome table, then dp over prefixes"]
    D -->|"count different subsequences"| H["dp over i and j, split by the outer letter"]
```

| Words in the problem | What they tell you |
|---|---|
| "longest palindromic **subsequence**" | `dp[i][j]` with the two-case rule (section 4) |
| "minimum **insertions** to make it a palindrome" | `n - LPS` (section 6) |
| "minimum **deletions**", "remove at most k characters to get a palindrome" | `n - LPS`, then compare with k |
| "**partition** the string so that every part is a palindrome", "minimum cuts" | Palindrome table plus a prefix DP (section 7) |
| "divide into **exactly k** palindromes", "change characters" | A change-cost table plus a DP over (prefix, pieces) |
| "can it be split into **three** palindromes" | Palindrome table, then try both cut places |
| "number of **different** palindromic subsequences" | `dp[i][j]` split by the outer letter (P5) |
| "number of palindromic subsequences", where different positions count separately | The add and subtract rule (section 8) |
| "maximum number of **non-overlapping** palindrome substrings" | Palindrome table or center expansion, then a prefix DP or a greedy choice |
| "you remove or take characters from **both ends** or anywhere inside, to match them" | The state is the piece that is left, `[i, j]` |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "**is** this string a palindrome?" | [Two pointers from both ends](../05-core-patterns/01-two-pointers-opposite-ends.md) | There is no choice to make. One pass checks it. |
| "longest palindromic **substring**", "count palindromic substrings" | [Palindromes and Manacher](../10-string-algorithms/01-palindromes-and-manacher.md) | Expanding around each center needs O(1) extra space. The table also works, but uses O(n^2) memory. |
| "delete **at most one** character" | [Palindromes and Manacher](../10-string-algorithms/01-palindromes-and-manacher.md) | Only the first mismatch matters. Try both deletions there. This is O(n). |
| "add characters **only in front**" | [Palindromes and Manacher](../10-string-algorithms/01-palindromes-and-manacher.md) or [KMP](../10-string-algorithms/02-kmp.md) | You need the longest palindromic **prefix**. `n - LPS` is wrong here. |
| "you may **rearrange** the letters" | [Hashing patterns](../02-arrays-strings-hashing/04-hashing-patterns.md) | A palindrome can be built when at most one letter appears an odd number of times. |
| "**change** characters to make the whole string one palindrome" | [Two pointers from both ends](../05-core-patterns/01-two-pointers-opposite-ends.md) | Count the mirrored pairs that differ. Nothing to optimize. |
| "**list all** ways to cut into palindromes" | [Backtracking: constraint search](../06-recursion-backtracking-greedy/04-backtracking-constraint-search.md) | The output itself can be exponential. DP only helps to test pieces quickly. |
| Two different strings to compare | [LCS and edit distance](07-lcs-and-edit-distance.md) | The state is two prefixes, not one inner piece. |
| `dp[l][r]` where you try **every split point** and the cost depends on the split | [Interval DP](09-interval-dp.md) | Most palindrome rules look only at the two ends, so each cell is O(1). |
| n is 100,000 or more | [Rolling hash](../10-string-algorithms/04-rabin-karp-and-rolling-hash.md) or [Manacher](../10-string-algorithms/01-palindromes-and-manacher.md), when the question is about substrings | n^2 cells do not fit in time or memory. |

## 1. The idea in plain English

Think of an onion. You look at the outer layer, decide what to do with it, and then you have a smaller onion.

A palindrome works the same way. Its first and last characters are the outer layer. They must be equal. What is inside them must again be a palindrome.

```text
r a c e c a r
^           ^     outer layer: r and r match
  ^       ^       next layer:  a and a match
    ^   ^         next layer:  c and c match
      ^           center:      e alone is a palindrome
```

Here is a tiny problem: **you may delete characters from `"abca"`. What is the longest palindrome that can remain?**

Look only at the two ends.

1. The ends are `a` and `a`. They match, so keep both as the outer layer.
2. The inside is `"bc"`. Its ends are `b` and `c`. They differ, so they cannot both be the outer layer.
3. So drop one of them. `"b"` and `"c"` each give a palindrome of length 1.
4. The answer is 2 (the two `a`s) plus 1, which is **3**. For example `"aba"`.

Every question you asked was about a **shorter piece** of the same string. And the same shorter piece can appear again and again along different paths. Those two facts are the reason to use [dynamic programming](01-dp-from-zero.md) (DP): solve each piece once and store the answer.

## 2. The state, and why you fill by length

In palindrome DP, the **state** (what one table cell means) is almost always a piece of the string:

```text
dp[i][j] = the answer for the piece s[i..j], with both i and j included
```

Only cells with `i <= j` are real pieces. So you use the upper right half of an n by n grid. There are n(n + 1) / 2 such pieces.

To fill a cell, you look at what is left after removing one or both outer characters:

| Cell you read | Piece | Meaning |
|---|---|---|
| `dp[i+1][j-1]` | `s[i+1..j-1]` | remove both ends |
| `dp[i+1][j]` | `s[i+1..j]` | remove the left end |
| `dp[i][j-1]` | `s[i..j-1]` | remove the right end |

In the grid, with `i` as the row and `j` as the column, these are the three neighbors to the lower left:

```text
              column j-1     column j
  row i       [ left     ]   [ THIS CELL ]
  row i+1     [ diagonal ]   [ below     ]
```

All three pieces are **shorter** than `s[i..j]`. So they must be filled first. This is why the usual loop "row 0 first, left to right" fails here. When it computes `dp[0][3]`, row 1 is still empty.

Three orders are safe:

| Order | Loops | Why it is safe |
|---|---|---|
| By length | `len` from 1 to n, then every start `i`; `j = i + len - 1` | All shorter pieces are done before longer ones. |
| Rows bottom up | `i` from `n - 1` down to 0, then `j` from `i` up | Row `i + 1` is done. In row `i`, the cell to the left is done. |
| Memoized recursion | `solve(i, j)` calls shorter pieces and saves each result | The recursion finds the order by itself. |

All three compute each piece at most once. Memoized recursion may skip pieces that it never needs, but its call stack can grow about n deep. "By length" is the easiest to explain. "Rows bottom up" is the shortest to type.

## 3. The palindrome table

Many problems need to ask "is `s[i..j]` a palindrome?" again and again. Checking one piece with two pointers costs O(n). A table answers all pieces in O(n^2) total, and then each question costs O(1).

The rule has two directions. `s[i..j]` is a palindrome **exactly when**:

1. `s[i] == s[j]`, and
2. the inside `s[i+1..j-1]` is a palindrome, or the inside has fewer than 2 characters (`j - i < 2`).

If both hold, reading from either side gives the same characters, so it is a palindrome. If the piece is a palindrome, its ends are equal, and removing them leaves a palindrome.

Here is the filled table for `s = "abaa"`. `T` means palindrome.

```text
         j=0  j=1  j=2  j=3
          a    b    a    a
  i=0 a   T    F    T    F
  i=1 b        T    F    F
  i=2 a             T    T
  i=3 a                  T
```

| Cell | Piece | Ends equal? | Inside | Result |
|---|---|---|---|---|
| `[0][1]` | `ab` | no | not needed | F |
| `[2][3]` | `aa` | yes | empty | T |
| `[0][2]` | `aba` | yes | `[1][1]` = T | T |
| `[1][3]` | `baa` | no | not needed | F |
| `[0][3]` | `abaa` | yes | `[1][2]` = F (`ba`) | F |

The last row shows why equal ends alone are not enough.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// pal[i][j] is 1 when s[i..j] is a palindrome (only i <= j is used).
vector<vector<char>> palindromeTable(const string& s) {
    int n = s.size();
    vector<vector<char>> pal(n, vector<char>(n, 0));
    for (int len = 1; len <= n; len++) {  // shorter pieces first
        for (int i = 0; i + len <= n; i++) {
            int j = i + len - 1;
            // len <= 2: the inside is empty or one character, so only the ends matter
            pal[i][j] = s[i] == s[j] && (len <= 2 || pal[i + 1][j - 1]);
        }
    }
    return pal;
}

int main() {
    auto pal = palindromeTable("abaa");
    assert(pal[0][2] && pal[2][3]);     // "aba", "aa"
    assert(!pal[0][3] && !pal[1][2]);   // "abaa" has equal ends but a bad inside
    assert(palindromeTable("").empty());
    assert(palindromeTable("abba")[0][3]);  // even length: the inside "bb" has length 2
    cout << "All tests passed\n";
}
```

If you only need to count or find palindromic **substrings**, you can skip the table and expand around each center: start at one letter, or at the gap between two letters, and step outward while both sides match. [Palindromes and Manacher](../10-string-algorithms/01-palindromes-and-manacher.md) teaches that. The table is the better tool when another DP must ask about many different pieces.

## 4. Longest palindromic subsequence

This is the core recurrence of the chapter. **Find the length of the longest subsequence of `s` that is a palindrome.**

### The rule

`dp[i][j]` is that length for the piece `s[i..j]`.

| Case | Formula |
|---|---|
| Empty piece, `i > j` | 0 |
| One character, `i == j` | 1 |
| `s[i] == s[j]` | `dp[i+1][j-1] + 2` |
| `s[i] != s[j]` | `max(dp[i+1][j], dp[i][j-1])` |

### Why it is correct

**When the ends are equal.** First, you can reach `dp[i+1][j-1] + 2`: take the best palindrome inside and wrap it with the two ends. Second, you cannot do better. Take any palindrome subsequence of `s[i..j]` with length at least 2. Remove its first and last characters. What remains is still a palindrome. It sits strictly between positions `i` and `j`. So it is at most `dp[i+1][j-1]` long, and the original is at most 2 longer.

**When the ends are different.** A palindrome of length at least 2 that uses **both** positions `i` and `j` would start with `s[i]` and end with `s[j]`. Those differ, so it cannot exist. A palindrome of length 1 uses only one position. So every palindrome avoids `i` or avoids `j`, and the `max` covers both.

### The table, filled by hand

For `s = "abca"`:

```text
         j=0  j=1  j=2  j=3
          a    b    c    a
  i=0 a   1    1    1    3
  i=1 b        1    1    1
  i=2 c             1    1
  i=3 a                  1
```

| Length | Cell | Ends | Computation | Value |
|---|---|---|---|---|
| 2 | `[0][1]` | a, b differ | max(`[1][1]`=1, `[0][0]`=1) | 1 |
| 2 | `[1][2]` | b, c differ | max(1, 1) | 1 |
| 2 | `[2][3]` | c, a differ | max(1, 1) | 1 |
| 3 | `[0][2]` | a, c differ | max(`[1][2]`=1, `[0][1]`=1) | 1 |
| 3 | `[1][3]` | b, a differ | max(`[2][3]`=1, `[1][2]`=1) | 1 |
| 4 | `[0][3]` | a, a match | `[1][2]` + 2 | 3 |

The answer is in the top right cell, `dp[0][n-1]`.

### Printing one longest palindrome

Interviewers often ask for the string, not only its length. Walk from the top right cell and repeat the choices:

- Ends match: they belong to the palindrome. Move to `[i+1][j-1]`.
- Ends differ: move to the neighbor with the larger value. On a tie, either one works.
- If one character is left in the middle, add it.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

string longestPalindromicSubsequence(const string& s) {
    int n = s.size();
    if (n == 0) return "";
    vector<vector<int>> dp(n, vector<int>(n, 0));  // cells with i > j stay 0: empty piece
    for (int i = n - 1; i >= 0; i--) {             // row i + 1 must be ready
        dp[i][i] = 1;
        for (int j = i + 1; j < n; j++) {
            if (s[i] == s[j]) dp[i][j] = dp[i + 1][j - 1] + 2;
            else dp[i][j] = max(dp[i + 1][j], dp[i][j - 1]);
        }
    }
    string half;  // the left half of the answer
    int i = 0, j = n - 1;
    while (i < j) {
        if (s[i] == s[j]) {
            half += s[i];
            i++;
            j--;
        } else if (dp[i + 1][j] >= dp[i][j - 1]) {
            i++;
        } else {
            j--;
        }
    }
    string result = half;
    if (i == j) result += s[i];  // the single middle character of an odd length answer
    result.append(half.rbegin(), half.rend());
    return result;
}

int main() {
    assert(longestPalindromicSubsequence("abca") == "aca");  // a tie moves i, so 'b' is dropped
    assert(longestPalindromicSubsequence("bbbab") == "bbbb");
    assert(longestPalindromicSubsequence("") == "");
    assert(longestPalindromicSubsequence("z") == "z");
    assert(longestPalindromicSubsequence("abcd").size() == 1);  // all different
    cout << "All tests passed\n";
}
```

## 5. The link with LCS of the reverse

The [longest common subsequence](07-lcs-and-edit-distance.md) (LCS) of two strings is the longest string that is a subsequence of both. There is a neat fact:

```text
LPS length of s = LCS length of s and reverse(s)

s          = a b c a
reverse(s) = a c b a      LCS length is 3, and so is the LPS length
```

Both directions need a reason.

**LPS is at most LCS.** A palindrome subsequence of `s` reads the same backwards. So it is also a subsequence of `reverse(s)`. It is a common subsequence.

**LCS is at most LPS.** Take a common subsequence of length L. Each of its characters matches a position `x` of `s` with a position `y` of `s` (found in the reversed copy). The two hold the same letter. Along the common subsequence, `x` goes up and `y` goes down. So at first `x < y`, then maybe once `x == y`, then `x > y`. Say these groups have sizes `a`, `e` (0 or 1) and `b`.

- The first group gives a palindrome inside `s`: its `x` positions, the middle one if `e = 1`, then its `y` positions. Its length is `2a + e`.
- The last group gives another one in the same way, of length `2b + e`.

The order is right: in the first group every `x` is smaller than every `y`, because even its last pair has `x < y`. The last group is the mirror case. The average of the two lengths is `a + b + e = L`. So at least one of them is L or longer.

**A warning.** The lengths are equal, but an LCS **string** does not have to be a palindrome:

```text
s = "abcab", reverse(s) = "bacba"
"bca" is a common subsequence of length 3, and it is not a palindrome
"aca" is also length 3, and it is a palindrome
```

So if you must print the palindrome, use the interval walk from section 4.

When is each form useful?

| Form | Good for |
|---|---|
| `dp[i][j]` on one string | The natural choice. Easy to extend with new rules, and safe for printing. |
| LCS with the reverse | You already have LCS code and need only the length. Two rows of memory are easy. |

## 6. From the longest subsequence to fewest edits

Once you know the LPS length, two editing questions are free:

```text
fewest insertions to make s a palindrome = n - LPS
fewest deletions  to make s a palindrome = n - LPS
```

Take `s = "abca"`. Here n = 4 and LPS = 3 (`"aca"`). So one edit is enough.

```text
delete the b      a c a
insert a b        a b c b a
```

**Deletions.** What remains after deleting must be a palindrome subsequence of `s`. Keeping the longest one deletes the fewest characters.

**Insertions, at most n - LPS are needed.** Fix a longest palindrome inside `s`. Every character outside it has no partner. Insert one copy of it at the mirrored place. That is `n - LPS` insertions.

**Insertions, you cannot use fewer.** Look at any final palindrome made from `s` by inserting. Some original characters are mirrored with other original characters (or sit exactly in the center). Together they form a palindrome subsequence of `s`, so there are at most LPS of them. Every other original character is mirrored with an inserted character. Each inserted character mirrors only one. So you inserted at least `n - LPS` characters.

This formula depends on which edits are allowed:

| Allowed edit | Fewest edits |
|---|---|
| Insert anywhere | `n - LPS` |
| Delete anywhere | `n - LPS` |
| Only replace a character | The number of mirrored pairs `s[t]`, `s[n-1-t]` that differ. No DP needed. |
| Insert only in front | `n` minus the length of the longest palindromic **prefix** |

## 7. Cutting a string into palindromes

Now the whole string must be used. You cut it into substrings, and every part must be a palindrome. **What is the fewest number of cuts?**

```text
s = "aaba"      a | aba       1 cut
```

**Greedy fails.** (A greedy method takes what looks best now and never goes back.) "Always take the longest palindrome at the front" gives `aa | b | a`, which is 2 cuts. So you must try the choices.

**Think about the last part.** A **prefix** is the first few characters of a string. The best way to cut the prefix of length `len` ends with some palindrome. Say that last part starts at index `start`. Before it, there are `start` characters, and they must be cut in the best way too. That is the same question for a shorter prefix.

```text
cuts[len] = min over every start where s[start..len-1] is a palindrome:
            cuts[start] + 1
cuts[0]   = -1
```

`cuts[0] = -1` looks strange. It cancels the `+1` when the last part is the whole prefix, because that needs no cut.

The state has **one** index, not two. The left end is always 0, so only the right end changes. The palindrome table from section 3 answers "is the last part a palindrome?" in O(1).

If the number of parts is fixed at k, the prefix alone does not know enough. Add the number of parts to the state:

```text
best[p][len] = best way to cut the first len characters into exactly p parts
             = best over start of ( best[p-1][start] combined with the part s[start..len-1] )
```

Zero parts can cover only the empty prefix. So `best[0][0]` is a valid start, and `best[0][len]` is impossible for `len > 0`.

This one shape covers many questions:

| Question | What "combined" means |
|---|---|
| Can it be cut into exactly p palindromes? | OR of `best[p-1][start] && pal[start][len-1]` |
| Fewest changed characters for p palindromes (P4) | minimum of `best[p-1][start] + cost[start][len-1]` |
| How many ways to cut into palindromes? | sum of `ways[start]` over palindrome last parts, with `ways[0] = 1` (no `p` needed) |

## 8. Counting palindromic subsequences

"How many palindromic subsequences are there?" can mean two things. Read the problem carefully.

For `s = "bccb"`:

| Question | What counts as different | List | Answer |
|---|---|---|---|
| By **positions** | different chosen indexes | `b`, `c`, `c`, `b`, `bb`, `cc`, `bcb` (two ways), `bccb` | 9 |
| **Distinct** strings | different resulting text | `b`, `c`, `bb`, `cc`, `bcb`, `bccb` | 6 |

Distinct counting is problem P5. For positions, let `count[i][j]` be the number of non-empty palindromic subsequences of `s[i..j]`. One character gives 1 and an empty piece gives 0. For `i < j`, add and subtract:

1. Palindromes that do not use position `i`: `count[i+1][j]`.
2. Palindromes that do not use position `j`: `count[i][j-1]`.
3. Those that use neither were counted twice, so subtract `count[i+1][j-1]`.
4. If `s[i] == s[j]`, add the ones that use **both**: any palindrome inside, wrapped by the two ends, plus the two ends alone. That is `count[i+1][j-1] + 1`.

This takes O(n^2) time and space. The count can reach 2^n - 1, so problems usually ask for it modulo a number. A subtraction can then go negative. Add the modulus before taking the remainder.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Number of non-empty palindromic subsequences, counted by chosen positions.
long long countByPositions(const string& s) {
    const long long MOD = 1000000007;
    int n = s.size();
    if (n == 0) return 0;
    vector<vector<long long>> count(n, vector<long long>(n, 0));  // i > j: empty piece, 0
    for (int i = n - 1; i >= 0; i--) {
        count[i][i] = 1;
        for (int j = i + 1; j < n; j++) {
            long long inside = (i + 1 <= j - 1) ? count[i + 1][j - 1] : 0;
            long long total = count[i + 1][j] + count[i][j - 1] - inside;
            if (s[i] == s[j]) total += inside + 1;
            count[i][j] = (total % MOD + MOD) % MOD;  // the subtraction may go below 0
        }
    }
    return count[0][n - 1];
}

int main() {
    assert(countByPositions("bccb") == 9);
    assert(countByPositions("") == 0);
    assert(countByPositions("ab") == 2);     // "a", "b"
    assert(countByPositions("aaaa") == 15);  // every non-empty choice of positions
    assert(countByPositions(string(40, 'a')) == (((1LL << 40) - 1) % 1000000007));
    cout << "All tests passed\n";
}
```

## 9. Solved problems

### P1. Longest Palindromic Subsequence ([LeetCode 516](https://leetcode.com/problems/longest-palindromic-subsequence/), Medium)

**Problem:** Given a string `s`, return the length of its longest subsequence that is a palindrome. The length of `s` is from 1 to 1000.

**Example:** `s = "bbbab"` gives `4`, from `"bbbb"` (skip the `a`).

**Pattern:** Palindrome DP

**How to recognize it:** "Palindromic" and "subsequence" together. You may skip characters but not reorder them. The limit of 1000 allows about a million cells.

**Brute force:** Try all 2^n subsequences and check each one in O(n). That is O(2^n * n) time, impossible for n = 1000.

**Key idea:** Look at the two ends of the piece. If they match, use both. If not, at least one of them is useless, so drop one and take the better result. Section 4 proves this.

**Dry run:** on `s = "bbbab"`, indexes 0 to 4, filled by length. All pieces of length 1 are 1.

| Length | Cell (piece) | Ends | Computation | Value |
|---|---|---|---|---|
| 2 | `[0][1]` `bb`, `[1][2]` `bb` | match | 0 + 2 | 2, 2 |
| 2 | `[2][3]` `ba`, `[3][4]` `ab` | differ | max(1, 1) | 1, 1 |
| 3 | `[0][2]` `bbb` | match | `[1][1]` + 2 | 3 |
| 3 | `[1][3]` `bba` | differ | max(`[2][3]`=1, `[1][2]`=2) | 2 |
| 3 | `[2][4]` `bab` | match | `[3][3]` + 2 | 3 |
| 4 | `[0][3]` `bbba` | differ | max(`[1][3]`=2, `[0][2]`=3) | 3 |
| 4 | `[1][4]` `bbab` | match | `[2][3]` + 2 | 3 |
| 5 | `[0][4]` `bbbab` | match | `[1][3]` + 2 | 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int longestPalindromeSubseq(string s) {
        int n = s.size();
        vector<vector<int>> dp(n, vector<int>(n, 0));
        for (int i = n - 1; i >= 0; i--) {
            dp[i][i] = 1;
            for (int j = i + 1; j < n; j++) {
                // when j == i + 1, dp[i+1][j-1] is an empty piece and holds 0
                if (s[i] == s[j]) dp[i][j] = dp[i + 1][j - 1] + 2;
                else dp[i][j] = max(dp[i + 1][j], dp[i][j - 1]);
            }
        }
        return dp[0][n - 1];  // the problem guarantees n >= 1
    }
};

int main() {
    Solution solution;
    assert(solution.longestPalindromeSubseq("bbbab") == 4);
    assert(solution.longestPalindromeSubseq("cbbd") == 2);    // "bb", an even length answer
    assert(solution.longestPalindromeSubseq("a") == 1);
    assert(solution.longestPalindromeSubseq("abcd") == 1);    // all different
    assert(solution.longestPalindromeSubseq("agbdba") == 5);  // "abdba"
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time, because each of the about n^2 / 2 cells takes O(1). O(n^2) space for the table.

**Edge cases:** one character; all characters different (answer 1); a string that is already a palindrome (answer n).

**Follow-up:** "Can you use less memory?" Yes. Row `i` reads only row `i + 1` and itself, so one array is enough. P2 shows the technique. "Valid Palindrome III: can you delete at most k characters to get a palindrome?" Return `n - LPS <= k`.

### P2. Minimum Insertion Steps to Make a String Palindrome ([LeetCode 1312](https://leetcode.com/problems/minimum-insertion-steps-to-make-a-string-palindrome/), Hard)

**Problem:** In one step you may insert any character at any place in `s`. Return the fewest steps that make `s` a palindrome. The length of `s` is from 1 to 500.

**Example:** `s = "mbadm"` gives `2`. One result is `"mbadabm"`.

**Pattern:** Palindrome DP

**How to recognize it:** "Make it a palindrome" with "insert anywhere". The original characters stay in order, and some of them can mirror each other for free. You want as many free pairs as possible.

**Brute force:** Try every way to insert 0, then 1, then 2 characters, and so on. The number of strings grows exponentially.

**Key idea:** The answer is `n - LPS` (section 6). You can also build the same idea directly. Let `dp[i][j]` be the fewest insertions for `s[i..j]`:

- Ends match: they mirror each other for free, so `dp[i+1][j-1]`.
- Ends differ: insert a copy of one end at the other side. So `1 + min(dp[i+1][j], dp[i][j-1])`.

The code keeps one array. When it works on row `i`, `dp[j]` still holds row `i + 1` until you overwrite it. The diagonal value `dp[i+1][j-1]` was just overwritten, so save it in a variable first.

**Dry run:** on `s = "mbadm"`. Each line is the array after one row is finished.

| i | Char | dp[0..4] after the row | Note |
|---|---|---|---|
| 4 | m | `[0, 0, 0, 0, 0]` | one character needs nothing |
| 3 | d | `[0, 0, 0, 0, 1]` | `dm` needs 1 |
| 2 | a | `[0, 0, 0, 1, 2]` | `ad` needs 1, `adm` needs 2 |
| 1 | b | `[0, 0, 1, 2, 3]` | `ba`, `bad`, `badm` |
| 0 | m | `[0, 1, 2, 3, 2]` | at `j = 4` the ends match, so copy the value of the inside `bad`, which is 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minInsertions(string s) {
        int n = s.size();
        vector<int> dp(n, 0);  // dp[j] is the value for the current i and this j
        for (int i = n - 1; i >= 0; i--) {
            int diagonal = 0;  // dp[i+1][i] is an empty piece
            for (int j = i + 1; j < n; j++) {
                int below = dp[j];  // dp[i+1][j], not yet overwritten
                if (s[i] == s[j]) dp[j] = diagonal;
                else dp[j] = 1 + min(below, dp[j - 1]);  // dp[j-1] is already dp[i][j-1]
                diagonal = below;  // it becomes dp[i+1][j-1] for the next j
            }
        }
        return dp[n - 1];
    }
};

int main() {
    Solution solution;
    assert(solution.minInsertions("mbadm") == 2);
    assert(solution.minInsertions("zzazz") == 0);     // already a palindrome
    assert(solution.minInsertions("leetcode") == 5);  // LPS is "eee", and 8 - 3 = 5
    assert(solution.minInsertions("a") == 0);
    assert(solution.minInsertions("abcd") == 3);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time for all pieces. O(n) space, because only one row is kept.

**Edge cases:** one character; a palindrome (answer 0); all characters different (answer n - 1).

**Follow-up:** "Print one resulting palindrome." Keep the full table, then walk from the two ends and write both sides as you go.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

string shortestByInsertion(const string& s) {
    int n = s.size();
    if (n == 0) return "";
    vector<vector<int>> dp(n, vector<int>(n, 0));
    for (int i = n - 1; i >= 0; i--) {
        for (int j = i + 1; j < n; j++) {
            if (s[i] == s[j]) dp[i][j] = dp[i + 1][j - 1];
            else dp[i][j] = 1 + min(dp[i + 1][j], dp[i][j - 1]);
        }
    }
    string left, right;  // right is collected from the outside in
    int i = 0, j = n - 1;
    while (i < j) {
        if (s[i] == s[j]) {  // both are original characters
            left += s[i++];
            right += s[j--];
        } else if (dp[i + 1][j] <= dp[i][j - 1]) {  // insert a copy of s[i] on the right
            left += s[i];
            right += s[i++];
        } else {  // insert a copy of s[j] on the left
            left += s[j];
            right += s[j--];
        }
    }
    if (i == j) left += s[i];
    reverse(right.begin(), right.end());
    return left + right;
}

int main() {
    assert(shortestByInsertion("mbadm") == "mbadabm");  // 5 characters + 2 insertions
    assert(shortestByInsertion("ab") == "aba");
    assert(shortestByInsertion("zzazz") == "zzazz");
    assert(shortestByInsertion("") == "");
    cout << "All tests passed\n";
}
```

### P3. Palindrome Partitioning II ([LeetCode 132](https://leetcode.com/problems/palindrome-partitioning-ii/), Hard)

**Problem:** Cut `s` into substrings so that every part is a palindrome. Return the fewest cuts. The length of `s` is from 1 to 2000.

**Example:** `s = "aabcbc"` gives `2`: `aa | bcb | c`. No single cut works.

**Pattern:** Palindrome DP

**How to recognize it:** "Partition", "every part is a palindrome" and "minimum cuts". The whole string must be used and the parts are substrings. You want one number, not the list of all partitions.

**Brute force:** Each of the n - 1 gaps is cut or not cut. That is 2^(n-1) ways, and checking one costs O(n).

**Key idea:** Two tables. First, `pal[i][j]` says which pieces are palindromes. Second, `cuts[len]` is the fewest cuts for the first `len` characters. Try every palindrome that can be the last part (section 7). With n = 2000, checking each last part by a loop would make it O(n^3). The first table avoids that.

**Dry run:** on `s = "aabcbc"`. `cuts[0] = -1`.

| len | Prefix | Palindromes ending the prefix, as `part: cuts[start] + 1` | cuts[len] |
|---|---|---|---|
| 1 | `a` | `a`: -1 + 1 = 0 | 0 |
| 2 | `aa` | `aa`: 0. `a`: 0 + 1 = 1 | 0 |
| 3 | `aab` | `b`: 0 + 1 = 1 | 1 |
| 4 | `aabc` | `c`: 1 + 1 = 2 | 2 |
| 5 | `aabcb` | `bcb`: 0 + 1 = 1. `b`: 2 + 1 = 3 | 1 |
| 6 | `aabcbc` | `cbc`: 1 + 1 = 2. `c`: 1 + 1 = 2 | 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minCut(string s) {
        int n = s.size();
        vector<vector<char>> pal(n, vector<char>(n, 0));
        for (int i = n - 1; i >= 0; i--) {
            for (int j = i; j < n; j++) {
                pal[i][j] = s[i] == s[j] && (j - i < 2 || pal[i + 1][j - 1]);
            }
        }
        vector<int> cuts(n + 1, n);  // n is more than any real answer
        cuts[0] = -1;                // so that a palindrome prefix gets 0 cuts
        for (int len = 1; len <= n; len++) {
            for (int start = 0; start < len; start++) {
                if (pal[start][len - 1]) cuts[len] = min(cuts[len], cuts[start] + 1);
            }
        }
        return cuts[n];
    }
};

int main() {
    Solution solution;
    assert(solution.minCut("aabcbc") == 2);
    assert(solution.minCut("aab") == 1);   // "aa", "b"
    assert(solution.minCut("a") == 0);
    assert(solution.minCut("abba") == 0);  // the whole string is a palindrome
    assert(solution.minCut("aaba") == 1);  // greedy "aa" first would use 2 cuts
    assert(solution.minCut("abcab") == 4); // no palindrome longer than 1
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time: both tables try about n^2 / 2 pairs. O(n^2) space for `pal`.

**Edge cases:** the whole string is a palindrome (0); no palindrome is longer than one character (n - 1); all characters equal (0).

**Follow-up:** "Can you remove the n by n table?" Yes. Grow palindromes outward from every center. When you find the palindrome `s[l..r]`, use it as the last part of the prefix of length `r + 1`. The value `cuts[l]` is already final: every palindrome that ends at `l - 1` has an earlier center.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minCut(string s) {
        int n = s.size();
        vector<int> cuts(n + 1, n);
        cuts[0] = -1;
        auto expand = [&](int l, int r) {
            while (l >= 0 && r < n && s[l] == s[r]) {
                cuts[r + 1] = min(cuts[r + 1], cuts[l] + 1);
                l--;
                r++;
            }
        };
        for (int center = 0; center < n; center++) {
            expand(center, center);      // odd length
            expand(center, center + 1);  // even length
        }
        return cuts[n];
    }
};

int main() {
    Solution solution;
    assert(solution.minCut("aabcbc") == 2);
    assert(solution.minCut("a") == 0);
    assert(solution.minCut("abba") == 0);  // found by the even center
    assert(solution.minCut("aaba") == 1);
    cout << "All tests passed\n";
}
```

This version is still O(n^2) time in the worst case, but it needs only O(n) space.

### P4. Palindrome Partitioning III ([LeetCode 1278](https://leetcode.com/problems/palindrome-partitioning-iii/), Hard)

**Problem:** First change some characters of `s` to other lowercase letters. Then cut it into exactly `k` non-empty substrings that are all palindromes. Return the fewest changes. Here `1 <= k <= n <= 100`.

**Example:** `s = "abcac"`, `k = 2` gives `1`: cut into `ab | cac` and change one character of `ab`.

**Pattern:** Palindrome DP

**How to recognize it:** "Exactly k substrings" and "each is a palindrome" is a partition with a fixed number of parts. "Change characters" gives every possible part a price.

**Brute force:** Try all ways to choose k - 1 cut places among n - 1 gaps, which is C(n-1, k-1) ways. Each costs O(n). For n = 100 and k = 50 that is far too many.

**Key idea:** Split the work in two.

1. The price of one part. In `s[i..j]`, look at the mirrored pairs. Each pair that differs needs exactly one change. So `cost[i][j] = cost[i+1][j-1] + (s[i] != s[j])`.
2. The cuts. `best[p][len]` is the fewest changes to turn the first `len` characters into p palindromes. Try every start of the last part.

**Dry run:** on `s = "abcac"`, `k = 2`. With one part, `best[1][len]` is the price of the whole prefix:

| len | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| prefix | `a` | `ab` | `abc` | `abca` | `abcac` |
| best[1][len] | 0 | 1 | 1 | 1 | 2 |

Now `best[2][5]`. The first part has `start` characters and the second part is the rest:

| start | First part: best[1][start] | Last part | Its price | Total |
|---|---|---|---|---|
| 1 | 0 | `bcac` | 2 | 2 |
| 2 | 1 | `cac` | 0 | 1 |
| 3 | 1 | `ac` | 1 | 2 |
| 4 | 1 | `c` | 0 | 1 |

The minimum is 1.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int palindromePartition(string s, int k) {
        int n = s.size();
        vector<vector<int>> cost(n, vector<int>(n, 0));
        for (int i = n - 1; i >= 0; i--) {
            for (int j = i + 1; j < n; j++) {
                cost[i][j] = cost[i + 1][j - 1] + (s[i] != s[j]);
            }
        }
        const int INF = 1000000;  // means "impossible", far above any real cost
        vector<vector<int>> best(k + 1, vector<int>(n + 1, INF));
        best[0][0] = 0;  // zero parts can only cover zero characters
        for (int p = 1; p <= k; p++) {
            for (int len = p; len <= n; len++) {  // p parts need at least p characters
                for (int start = p - 1; start < len; start++) {
                    best[p][len] = min(best[p][len], best[p - 1][start] + cost[start][len - 1]);
                }
            }
        }
        return best[k][n];
    }
};

int main() {
    Solution solution;
    assert(solution.palindromePartition("abcac", 2) == 1);
    assert(solution.palindromePartition("abc", 2) == 1);
    assert(solution.palindromePartition("aabbc", 3) == 0);  // "aa", "bb", "c"
    assert(solution.palindromePartition("a", 1) == 0);
    assert(solution.palindromePartition("abcdef", 1) == 3);  // three pairs, all differ
    assert(solution.palindromePartition("abba", 1) == 0);
    assert(solution.palindromePartition("abba", 2) == 1);    // more parts can cost more
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2 * k) time: k layers, each trying about n^2 / 2 pairs of start and end. O(n^2 + n * k) space for the two tables.

**Edge cases:** `k = n` (every character alone, answer 0); `k = 1` (just the price of the whole string).

**Follow-up:** "What if you may use **at most** k parts?" Take the minimum of `best[p][n]` for p from 1 to k. Do not assume that k parts is the best choice: `"abba"` costs 0 as one part and 1 as two.

### P5. Count Different Palindromic Subsequences ([LeetCode 730](https://leetcode.com/problems/count-different-palindromic-subsequences/), Hard)

**Problem:** Count the different non-empty palindromes that are subsequences of `s`, modulo 1,000,000,007. The length is at most 1000, and the only letters are `a`, `b`, `c` and `d`.

**Example:** `s = "bccb"` gives `6`: `b`, `c`, `bb`, `cc`, `bcb`, `bccb`.

**Pattern:** Palindrome DP

**How to recognize it:** "Different" palindromic subsequences means equal strings count once. "Modulo" says the count is huge. The alphabet of only 4 letters invites you to try each letter as the outer one.

**Brute force:** Generate all 2^n subsequences and put the palindromes in a set. Impossible for n = 1000.

**Key idea:** Group the palindromes in `s[i..j]` by their **outer letter** `c`. Different letters never give the same string. Let `first` be the first place of `c` at or after `i`, and `last` the last place at or before `j`.

| Situation | Palindromes that start and end with c | Count |
|---|---|---|
| `c` is not in the piece (`first > last`) | none | 0 |
| `c` appears once (`first == last`) | `c` | 1 |
| `c` appears twice or more | `c`, `cc`, and `c + P + c` | 2 + total of `s[first+1..last-1]` |

Here P is any non-empty palindrome subsequence strictly between `first` and `last`. Why is this exact? Any palindrome `c + P + c` in the piece can take its outer letters from `first` and `last`, because moving them outward leaves P in between. So nothing is missed. And two different P give two different strings, so nothing is counted twice. The inside may contain more copies of `c`, and that is fine.

**Dry run:** on `s = "bccb"`. Only the pieces that the answer reads are shown.

| Piece | Letter | first, last | Count | New strings |
|---|---|---|---|---|
| `[1..2]` `cc` | b | none | 0 | |
| `[1..2]` `cc` | c | 1, 2 | 2 + 0 (empty inside) | `c`, `cc` |
| `[0..3]` `bccb` | b | 0, 3 | 2 + total of `[1..2]` = 4 | `b`, `bb`, `bcb`, `bccb` |
| `[0..3]` `bccb` | c | 1, 2 | 2 + 0 | `c`, `cc` |

The total for `[0..3]` is 4 + 2 = 6. Letters `a` and `d` add nothing.

To find `first` and `last` in O(1), store for every position the next and the previous place of each letter.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int countPalindromicSubsequences(string s) {
        const long long MOD = 1000000007;
        int n = s.size();
        vector<array<int, 4>> nextAt(n), prevAt(n);
        array<int, 4> seen;
        seen.fill(n);  // n means "no such letter to the right"
        for (int i = n - 1; i >= 0; i--) {
            seen[s[i] - 'a'] = i;
            nextAt[i] = seen;
        }
        seen.fill(-1);  // -1 means "no such letter to the left"
        for (int j = 0; j < n; j++) {
            seen[s[j] - 'a'] = j;
            prevAt[j] = seen;
        }
        vector<vector<int>> dp(n, vector<int>(n, 0));
        for (int i = n - 1; i >= 0; i--) {  // the inside always starts after i
            for (int j = i; j < n; j++) {
                long long total = 0;
                for (int c = 0; c < 4; c++) {
                    int first = nextAt[i][c], last = prevAt[j][c];
                    if (first > last) continue;  // c is not in s[i..j]
                    if (first == last) {
                        total += 1;
                    } else {
                        total += 2;  // "c" and "cc"
                        if (first + 1 <= last - 1) total += dp[first + 1][last - 1];
                    }
                }
                dp[i][j] = total % MOD;
            }
        }
        return dp[0][n - 1];
    }
};

// Correct but exponential: collect every palindromic subsequence in a set.
int slowCount(const string& s) {
    set<string> found;
    for (int mask = 1; mask < (1 << s.size()); mask++) {
        string t;
        for (int i = 0; i < (int)s.size(); i++) {
            if (mask >> i & 1) t += s[i];
        }
        if (equal(t.begin(), t.end(), t.rbegin())) found.insert(t);
    }
    return found.size();
}

int main() {
    Solution solution;
    assert(solution.countPalindromicSubsequences("bccb") == 6);
    assert(solution.countPalindromicSubsequences("a") == 1);
    assert(solution.countPalindromicSubsequences("aaaa") == 4);  // a, aa, aaa, aaaa
    assert(solution.countPalindromicSubsequences("abcd") == 4);

    string big;  // the large example from the problem page: the true count passes the modulus
    for (int t = 0; t < 8; t++) big += "abcd";
    for (int t = 0; t < 8; t++) big += "dcba";
    assert(solution.countPalindromicSubsequences(big) == 104860361);

    mt19937 random(7);  // fixed seed, so every run is the same
    for (int round = 0; round < 200; round++) {
        string s(1 + random() % 9, 'a');
        for (char& c : s) c = 'a' + random() % 4;
        assert(solution.countPalindromicSubsequences(s) == slowCount(s));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(4 * n^2) time, because each piece tries 4 letters in O(1) each. O(n^2) space for `dp`, plus O(4 * n) for the position tables.

**Edge cases:** one character; all characters equal (the answer is n); a letter that appears exactly once inside a piece.

**Follow-up:** "What if the alphabet has 26 letters?" The same code works with 26 in place of 4. The time becomes O(26 * n^2).

## Common pitfalls

1. **Wrong fill order.** `for i from 0 up` reads `dp[i+1][...]` before it exists. Loop `i` from `n - 1` down, or loop by length.
2. **Treating the empty inside as "not a palindrome".** In `pal[i][j] = s[i] == s[j] && pal[i+1][j-1]`, the piece `"bb"` reads a cell below the diagonal. Write `s[i] == s[j] && (j - i < 2 || pal[i+1][j-1])`.
3. **Mixing up substring and subsequence.** A palindromic substring needs matching ends **and** a palindrome inside. It has no `max(drop left, drop right)` branch.
4. **Checking each piece with a loop inside the cut DP.** That makes minimum cuts O(n^3). Build the palindrome table first, or expand around centers.
5. **Being greedy about cuts.** Taking the longest palindrome first fails on `"aaba"`: it uses 2 cuts instead of 1.
6. **Using `n - LPS` for other edit rules.** It is for inserting anywhere or deleting anywhere. In `"abab"` it gives 1, but with replacements only you need 2. In `"aaba"` it gives 1, but with insertions only in front you need 2.
7. **Counting positions when the question says distinct.** The add and subtract rule gives 9 for `"bccb"`. The number of different strings is 6.
8. **Modulo mistakes.** Add large counts in `long long`. After a subtraction, add the modulus before the final `%`.

## Practice list

- [ ] [Remove Palindromic Subsequences](https://leetcode.com/problems/remove-palindromic-subsequences/) (LeetCode 1332, Easy): a trick question; with only two letters, how many removals can you ever need?
- [ ] [Palindromic Substrings](https://leetcode.com/problems/palindromic-substrings/) (LeetCode 647, Medium): count the true cells of the palindrome table, or expand around centers.
- [ ] [Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring/) (LeetCode 5, Medium): the longest true cell of the table.
- [ ] [Unique Length-3 Palindromic Subsequences](https://leetcode.com/problems/unique-length-3-palindromic-subsequences/) (LeetCode 1930, Medium): for each outer letter, count the different letters between its first and last place.
- [ ] [Longest Palindromic Subsequence After at Most K Operations](https://leetcode.com/problems/longest-palindromic-subsequence-after-at-most-k-operations/) (LeetCode 3472, Medium): add the operations used as a third index; the price of a pair is the circular letter distance.
- [ ] [Maximum Product of the Length of Two Palindromic Subsequences](https://leetcode.com/problems/maximum-product-of-the-length-of-two-palindromic-subsequences/) (LeetCode 2002, Medium): the length is at most 12, so try [bitmasks](12-bitmask-dp.md).
- [ ] [Valid Palindrome III](https://leetcode.com/problems/valid-palindrome-iii/) (LeetCode 1216, Hard, Premium): compare `n - LPS` with k.
- [ ] [Palindrome Partitioning IV](https://leetcode.com/problems/palindrome-partitioning-iv/) (LeetCode 1745, Hard): build the palindrome table, then try both cut places.
- [ ] [Maximize Palindrome Length From Subsequences](https://leetcode.com/problems/maximize-palindrome-length-from-subsequences/) (LeetCode 1771, Hard): LPS of the joined string, but the outer pair must use one character from each word.
- [ ] [Maximum Number of Non-overlapping Palindrome Substrings](https://leetcode.com/problems/maximum-number-of-non-overlapping-palindrome-substrings/) (LeetCode 2472, Hard): a prefix DP; only parts of length k or k + 1 are needed.
- [ ] [Palindrome Removal](https://leetcode.com/problems/palindrome-removal/) (LeetCode 1246, Hard, Premium): interval DP where equal ends can be removed together.
- [ ] [Count Palindromic Subsequences](https://leetcode.com/problems/count-palindromic-subsequences/) (LeetCode 2484, Hard): fix the middle of a length 5 palindrome and count digit pairs on both sides.

## Interview questions

<details>
<summary><strong>Q1. Why do you fill the table by length, or with i going down?</strong></summary>

A cell `dp[i][j]` reads `dp[i+1][j-1]`, `dp[i+1][j]` and `dp[i][j-1]`. All three are shorter pieces. Filling by length finishes them first. Looping `i` downward and `j` upward does the same, and memoized recursion finds a safe order by itself.

</details>

<details>
<summary><strong>Q2. Why is the minimum number of insertions equal to n minus the LPS length?</strong></summary>

You can reach it by keeping a longest palindromic subsequence and giving every other character one inserted partner. You cannot do better: in the final palindrome, the original characters that mirror each other form a palindromic subsequence, so there are at most LPS of them. Every other original character needs its own inserted partner. A likely follow-up is deletions, and the answer is the same number.

</details>

<details>
<summary><strong>Q3. Can you solve LPS with your LCS code?</strong></summary>

Yes, the LPS length equals the LCS length of the string and its reverse. One warning: a particular LCS string does not have to be a palindrome, for example `"bca"` for `"abcab"`. So to print the answer I would walk the interval table instead.

</details>

<details>
<summary><strong>Q4. In minimum cuts, why is a one-dimensional state enough?</strong></summary>

I decide the last part first. What remains is always a prefix of the string, so its right end describes it completely. If the problem fixes the number of parts, the prefix is no longer enough, and I add the number of parts to the state.

</details>

<details>
<summary><strong>Q5. In counting different palindromic subsequences, why is nothing counted twice?</strong></summary>

I split the strings by their outer letter, and two strings with different outer letters are different. For one letter I count `c`, `cc` and `c + P + c`, where P runs over the different palindromes between the first and the last `c`. Different P give different strings. Using the first and last occurrence gives the largest inside, so no P is missed.

</details>

<details>
<summary><strong>Q6. How much memory does LPS need if you only want the length?</strong></summary>

O(n). Row `i` depends only on row `i + 1` and on its own earlier cells, so one array and one saved diagonal value are enough. The time stays O(n^2). If the interviewer also wants the string, the simple answer is to keep the full table.

</details>
