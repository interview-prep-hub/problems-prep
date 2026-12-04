# LCS and Edit Distance

> **Level:** Intermediate · **Priority:** T1 · **Time:** 270 min · **Read first:** [Dynamic programming from zero](01-dp-from-zero.md), [Grid DP](03-grid-dp.md) · **Next:** [Palindrome DP](08-palindrome-dp.md)

Many problems give you two strings and ask how alike they are, how to turn one into the other, or whether one matches the other. Almost all of them use one table, `dp[i][j]`, with one index for each string. This chapter teaches that table, then every common problem built on it.

## Quick revision

- A **subsequence** keeps the order but may skip characters. A **substring** (or **subarray**) has no gaps. `"ace"` is a subsequence of `"abcde"`, but not a substring.
- **LCS** (longest common subsequence) is the longest string that is a subsequence of both inputs.
- **State:** `dp[i][j]` answers the question for the **first i** characters of `a` and the **first j** of `b`. The table has size `(n+1) x (m+1)`.
- **LCS:** if `a[i-1] == b[j-1]`, then `dp[i-1][j-1] + 1`. If not, `max(dp[i-1][j], dp[i][j-1])`.
- **Longest common substring:** the cell means "common piece that **ends exactly here**". A mismatch gives 0. The answer is the largest cell.
- **Print the LCS:** walk back from `dp[n][m]`, then reverse what you collected.
- **Minimum deletions** to make two strings equal: `n + m - 2 * LCS`.
- **Shortest common supersequence** (shortest string that holds both): length `n + m - LCS`.
- **Edit distance:** equal characters cost nothing: `dp[i-1][j-1]`. Otherwise 1 + min of replace `dp[i-1][j-1]`, delete `dp[i-1][j]`, insert `dp[i][j-1]`. Row 0 and column 0 are `0, 1, 2, ...`.
- **Counting** how often `t` appears in `s` as a subsequence: skip `s[i-1]`, plus use it if it equals `t[j-1]`. Add the two.
- **Wildcard `*`** works alone: `dp[i][j-1]` (empty) or `dp[i-1][j]` (take one more character).
- **Regex `x*`** works as a pair: `dp[i][j-2]` (no copy) or, if `s[i-1]` matches `x`, `dp[i-1][j]`.
- **Longest repeating subsequence:** LCS of `s` with itself, and a match needs `i != j`.
- Time is O(n * m). One row is enough for the value. You need the full table to walk back.

## How to recognize it

Ask these four questions. If all four answers are yes, use a two-index DP.

1. Do you have **two sequences**? They can be two strings, two arrays, a string and a pattern, or one string compared with itself.
2. Does the **order** of the items matter, so that you may skip or change items but never reorder them?
3. If you decide what happens to the **last item** of each side, is the rest the same question on shorter prefixes? (A **prefix** is the first few items.)
4. Is `n * m` small enough to compute, roughly 25 million or less?

| Words in the problem | What they tell you |
|---|---|
| "longest common subsequence" | The LCS table |
| "lines that do not cross", "matched pairs in the same order" | LCS in a story |
| "appears in both arrays" with "subarray" or "substring" | Common substring table: reset to 0 on a mismatch |
| "minimum deletions to make them the same" | LCS, then count what is left over |
| "minimum **sum** or cost of deleted characters" | Same table, but each cell holds a cost |
| "convert word1 into word2", "insert, delete, replace" | Edit distance |
| "shortest string that contains both as subsequences" | LCS table, then walk back and keep everything |
| "number of ways `t` appears in `s` as a subsequence" | Counting table: add, do not take max |
| "formed by interleaving", "merge and keep each order" | Boolean table over two prefixes |
| "`?` matches one character, `*` matches any sequence" | Wildcard matching |
| "`.` and `*`, zero or more of the preceding element" | Regular expression matching |
| "a subsequence that appears twice" | LCS of the string with itself, with `i != j` |
| Both lengths up to about 5,000 | O(n * m) is probably the intended cost |

```mermaid
flowchart TD
    A["Two strings or two arrays"] --> B{"Is one side a pattern with special symbols?"}
    B -- Yes --> C["Boolean match table: wildcard or regex"]
    B -- No --> D{"Must the common piece have no gaps?"}
    D -- Yes --> E["Substring table: cell means ends here"]
    D -- No --> F{"What is asked?"}
    F -- "longest shared, fewest deletions, shortest merge" --> G["LCS table"]
    F -- "fewest edits including replace" --> H["Edit distance table"]
    F -- "how many ways" --> I["Counting table"]
    F -- "can a third string be built" --> J["Interleaving table"]
```

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "is `s` a subsequence of `t`", one yes or no | [Two pointers: same direction](../05-core-patterns/02-two-pointers-same-direction.md) | Taking the first possible match is always safe, so O(n + m) is enough. |
| "longest substring" of **one** string "without repeats" or "with at most k" | [Variable sliding window](../05-core-patterns/05-sliding-window-variable.md) | One moving window is enough. |
| Find an exact, fixed pattern inside a long text | [KMP](../10-string-algorithms/02-kmp.md) | It runs in O(n + m). |
| Longest common substring of strings of length 100,000 | [Rolling hash](../10-string-algorithms/04-rabin-karp-and-rolling-hash.md) or [suffix arrays](../10-string-algorithms/06-suffix-arrays-and-lcp.md) | An n * m table has 10 billion cells. |
| "longest **increasing** subsequence" of one array | [Longest increasing subsequence](06-longest-increasing-subsequence.md) | The rule compares items inside one array. |
| "palindrome" in one string | [Palindrome DP](08-palindrome-dp.md) | Its state is a range of one string. The longest palindromic subsequence equals the LCS with the reverse, but this trick **fails** for substrings. |
| Order does not matter ("anagram", "same letters") | [Hashing patterns](../02-arrays-strings-hashing/04-hashing-patterns.md) | Counting letters is enough. |
| Split a string into words from a dictionary | [1D DP](02-one-dimensional-dp.md) | One index into the string is enough. |
| A full regex engine with groups and `\|` | [Finite automata and regex](../10-string-algorithms/08-finite-automata-and-regex.md) | The pattern is no longer a simple line of units. Build a state machine from it. |

## 1. The idea in plain English

Two friends each keep a list of the cities they visited, in order. You want the longest trip they both made: cities that appear in both lists, in the same order. Other cities may sit between them. That longest shared trip is the **longest common subsequence**.

```text
a = a b c b d
b =   b d c b

common subsequences:  "b", "bd", "cb", "bcb", ...
longest:              "bcb", length 3
```

The slow way checks every subsequence of `a` against `b`. A string of length n has 2^n ways to keep or skip its characters. For n = 40 that is about a trillion.

The fast way looks only at the **last characters** of the two strings.

- **They are equal**, as in `"abcb"` and `"bdcb"`. Pair them. Then solve `"abc"` against `"bdc"` and add 1.
- **They differ**, as in `"abcbd"` and `"bdcb"`. They cannot be paired with each other. So at least one of them is not used. Try dropping `d` from the first, try dropping `b` from the second, and keep the better result.

Every smaller question is again "one prefix of `a` against one prefix of `b`". There are only `(n+1) * (m+1)` such questions, so you solve each one once and store it.

## 2. Two strings, two indexes

### The state and the rule

`dp[i][j]` is the LCS length of the first `i` characters of `a` and the first `j` characters of `b`. So `i = 0` means "nothing from `a`". The last character of that prefix is `a[i-1]`, not `a[i]`.

```text
dp[0][j] = 0 and dp[i][0] = 0              (an empty string shares nothing)
if a[i-1] == b[j-1]:  dp[i][j] = dp[i-1][j-1] + 1
else:                 dp[i][j] = max(dp[i-1][j], dp[i][j-1])
```

**Why is it safe to pair two equal last characters?** Call that character `c`, and take any best common subsequence. If it uses neither last `c`, you could add the pair and make it longer, so it was not best. If it uses only one of them, its final pair joins that `c` to an earlier `c` in the other string. Move that end to the last `c`. The length stays the same. So some best answer always pairs the two last characters.

### Filling the table by hand

Take `a = "abcbd"` and `b = "bdcb"`. Fill row by row, from left to right. Each cell needs only three neighbors: above, left, and diagonal (up and left).

```text
            j=0  j=1  j=2  j=3  j=4
             ""   b    d    c    b
i=0  ""       0    0    0    0    0
i=1  a        0    0    0    0    0
i=2  b        0    1    1    1    1
i=3  c        0    1    1    2    2
i=4  b        0    1    1    2    3
i=5  d        0    1    2    2    3
```

- `dp[3][3]`: `c` equals `c`. Diagonal `dp[2][2] = 1`, so the cell is 2.
- `dp[3][4]`: `c` and `b` differ. Above is `dp[2][4] = 1`, left is `dp[3][3] = 2`. The cell is 2.
- The answer is the bottom right cell, `dp[5][4] = 3`.

## 3. Printing the LCS

The table gives the length. To get the string, start at the bottom right cell and ask how each value was made.

| At cell | Characters | Action | Collected |
|---|---|---|---|
| (5,4) | `d`, `b` differ | above 3 >= left 2: go up | |
| (4,4) | `b` = `b` | take `b`, go diagonal | `b` |
| (3,3) | `c` = `c` | take `c`, go diagonal | `bc` |
| (2,2) | `b`, `d` differ | above 0 < left 1: go left | `bc` |
| (2,1) | `b` = `b` | take `b`, go diagonal | `bcb` |
| (1,0) | string `b` is used up | stop | `bcb` |

You collect the characters from the end to the start, so reverse them. Here `"bcb"` reads the same both ways.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

string longestCommonSubsequenceText(const string& a, const string& b) {
    int n = a.size(), m = b.size();
    vector<vector<int>> dp(n + 1, vector<int>(m + 1, 0));
    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= m; j++)
            dp[i][j] = a[i - 1] == b[j - 1] ? dp[i - 1][j - 1] + 1
                                            : max(dp[i - 1][j], dp[i][j - 1]);
    string result;
    int i = n, j = m;
    while (i > 0 && j > 0) {
        if (a[i - 1] == b[j - 1]) {
            result += a[i - 1];
            i--;
            j--;
        } else if (dp[i - 1][j] >= dp[i][j - 1]) {
            i--;  // the value came from above, so a[i-1] is not needed
        } else {
            j--;
        }
    }
    reverse(result.begin(), result.end());
    return result;
}

int main() {
    assert(longestCommonSubsequenceText("abcbd", "bdcb") == "bcb");
    assert(longestCommonSubsequenceText("abc", "") == "");
    assert(longestCommonSubsequenceText("abc", "def") == "");
    string tie = longestCommonSubsequenceText("ab", "ba");  // "a" and "b" are both best
    assert(tie == "a" || tie == "b");
    cout << "All tests passed\n";
}
```

The walk takes at most n + m steps. When two choices are equally good, either one leads to a longest answer.

## 4. Four questions for any two-string DP

Answer these in order, and most problems in this chapter solve themselves.

1. **What does `dp[i][j]` mean?** Say it in one full sentence about two prefixes.
2. **What can happen to the last characters?** Each possibility is one branch.
3. **What if one prefix is empty?** This fills row 0 and column 0.
4. **Where is the answer?** Usually `dp[n][m]`, sometimes the best cell anywhere.

| Problem | `dp[i][j]` holds | Last characters equal | Last characters differ | Row 0 and column 0 |
|---|---|---|---|---|
| LCS | longest length | diagonal + 1 | max(above, left) | 0 |
| Common substring | length ending at both | diagonal + 1 | 0 | 0 |
| Minimum deletions | fewest deletions | diagonal | 1 + min(above, left) | `0, 1, 2, ...` |
| Edit distance | fewest edits | diagonal | 1 + min(diagonal, above, left) | `0, 1, 2, ...` |
| Count `t` inside `s` | number of ways | above + diagonal | above | column 0 is 1, rest of row 0 is 0 |

"Above" is `dp[i-1][j]`, "left" is `dp[i][j-1]`, and "diagonal" is `dp[i-1][j-1]`.

## 5. Longest common substring

Now the common piece may not have gaps. For `a = "abcbd"` and `b = "bdcb"`, the LCS is `"bcb"`, but `"bcb"` is not a substring of `b`. The longest common **substring** has length 2: `"cb"` or `"bd"`.

The LCS state does not work here. It does not say whether the best piece reaches the end of the prefixes, so you cannot know if one more character may be glued to it. Use a stricter state:

> `dp[i][j]` is the length of the longest common piece that **ends exactly** at `a[i-1]` and at `b[j-1]`.

If the two characters differ, no common piece ends there, so the cell is 0. If they are equal, extend the piece that ended one step earlier.

```text
            ""   b    d    c    b
      ""    0    0    0    0    0
      a     0    0    0    0    0
      b     0    1    0    0    1
      c     0    0    0    1    0
      b     0    1    0    0    2     <- "cb"
      d     0    0    2    0    0     <- "bd"
```

The answer is the **largest cell anywhere**, not the bottom right cell. [P2](#p2-maximum-length-of-repeated-subarray-leetcode-718-medium) has the code.

## 6. Edit distance and its three operations

**Edit distance** is the fewest single-character edits that turn word `a` into word `b`.

| Operation | Example | In the table |
|---|---|---|
| **Replace** one character | `cat` to `cut` | Uses up one character of `a` and one of `b`: `dp[i-1][j-1] + 1` |
| **Delete** one character of `a` | `cart` to `cat` | Uses up one character of `a` only: `dp[i-1][j] + 1` |
| **Insert** one character into `a` | `cat` to `cart` | Creates one character of `b` only: `dp[i][j-1] + 1` |

There is also the free move. If `a[i-1] == b[j-1]`, **keep** it: `dp[i-1][j-1]`.

```text
   dp[i-1][j-1]                    dp[i-1][j]
   keep (+0) or replace (+1)       delete a[i-1] (+1)
                          \        |
                           \       v
   dp[i][j-1]  ------->  dp[i][j]
   insert b[j-1] (+1)
```

Why do these cases cover everything? Look at the two last characters in any way of editing. Either `a[i-1]` is deleted, or `b[j-1]` is inserted, or neither. In the last case, `a[i-1]` must become `b[j-1]`, so it is kept or replaced. The order of the edits does not change the count, so you may think of them from right to left.

The base cases are forced. Turning `i` characters into an empty word takes `i` deletions. Building `j` characters from an empty word takes `j` insertions.

An **alignment** shows the same answer as two rows. A dash means "no character here".

```text
a:   h  o  r  s  e
b:   r  o  -  s  -
     ^     ^     ^
  replace delete delete        3 edits
```

## 7. Matching a string against a pattern

Here the second string is a **pattern**: some symbols can stand for many characters. The state is still about two prefixes, but be exact about it:

> `dp[i][j]` is true if the first `i` characters of `s` can be matched, **completely**, by the first `j` characters of the pattern `p`.

The two classic pattern languages look alike but treat `*` very differently.

| | Wildcard (LeetCode 44) | Regular expression (LeetCode 10) |
|---|---|---|
| Any one character | `?` | `.` |
| Meaning of `*` | Any sequence, by itself | Zero or more copies of the element **before** it |
| `"a*"` matches | `"a"` followed by anything | `""`, `"a"`, `"aa"`, `"aaa"`, ... |
| Match anything | `*` | `.*` |
| `*` matches nothing | `dp[i][j-1]`: drop the `*` | `dp[i][j-2]`: drop `x*` together |
| `*` takes one more character | `dp[i-1][j]` | `dp[i-1][j]`, only if `s[i-1]` matches `x` |

Why is `dp[i-1][j]` enough for "many characters"? It keeps `j` the same, so the `*` is still there. It can take another character, and another. You never need a loop over the length.

Row 0 needs care. An empty string can still match a pattern: `"**"` as a wildcard, or `"a*b*"` as a regex.

## 8. Two more variations

### LCS of three strings

Add a third index. `dp[i][j][k]` is the LCS length of three prefixes. If all three last characters are equal, take `dp[i-1][j-1][k-1] + 1`. Otherwise drop the last character of one string, and take the best of those three results.

Do not take the LCS of two strings first and then compare it with the third. For `"xyzab"`, `"abxyz"` and `"ab"`, the LCS of the first two is `"xyz"`, which shares nothing with `"ab"`. The true answer is `"ab"`, length 2.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int longestCommonSubsequenceOfThree(const string& a, const string& b, const string& c) {
    int n = a.size(), m = b.size(), p = c.size();
    vector dp(n + 1, vector(m + 1, vector<int>(p + 1, 0)));
    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= m; j++)
            for (int k = 1; k <= p; k++) {
                if (a[i - 1] == b[j - 1] && b[j - 1] == c[k - 1])
                    dp[i][j][k] = dp[i - 1][j - 1][k - 1] + 1;
                else
                    dp[i][j][k] = max({dp[i - 1][j][k], dp[i][j - 1][k], dp[i][j][k - 1]});
            }
    return dp[n][m][p];
}

int main() {
    assert(longestCommonSubsequenceOfThree("abcde", "aecd", "acxd") == 3);  // "acd"
    assert(longestCommonSubsequenceOfThree("xyzab", "abxyz", "ab") == 2);   // not through "xyz"
    assert(longestCommonSubsequenceOfThree("abc", "abc", "") == 0);
    cout << "All tests passed\n";
}
```

Time and space are O(n * m * p), one cell for each triple of prefixes. This is practical for lengths of a few hundred. For `k` strings the table has `k` dimensions, so it grows too fast when `k` is large.

### Longest repeating subsequence

This asks for the longest subsequence that you can pick **twice** from one string, where the two picks never use the same position for the same letter of the result. In `"axbab"`, the answer is `"ab"`: once from positions 0 and 2, and once from positions 3 and 4. It is the LCS table with one string on both sides. [P5](#p5-longest-repeating-subsequence-classic-medium) solves it.

## 9. Solved problems

### P1. Longest Common Subsequence ([LeetCode 1143](https://leetcode.com/problems/longest-common-subsequence/), Medium)

**Problem:** Given two strings, return the length of their longest common subsequence.

**Example:** `text1 = "abcde"`, `text2 = "ace"` gives `3`, because all of `"ace"` appears in order inside `"abcde"`.

**Pattern:** LCS DP

**How to recognize it:** Two strings. Characters may be skipped, but their order is kept. You want the longest shared result.

**Brute force:** Try all 2^n subsequences of `text1` and check each one against `text2`. That is O(2^n * (n + m)) time.

**Key idea:** Compare the last characters. Equal: pair them and add 1. Different: drop one side or the other and keep the better value.

**Dry run:** each cell is `dp[i][j]`.

| Row (character of `text1`) | `""` | `a` | `c` | `e` | What happened |
|---|---|---|---|---|---|
| `""` | 0 | 0 | 0 | 0 | empty prefix |
| `a` | 0 | 1 | 1 | 1 | `a` matches `a` |
| `b` | 0 | 1 | 1 | 1 | no match, values come from above |
| `c` | 0 | 1 | 2 | 2 | `c` matches `c`: 1 + 1 |
| `d` | 0 | 1 | 2 | 2 | no match |
| `e` | 0 | 1 | 2 | 3 | `e` matches `e`: 2 + 1 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int longestCommonSubsequence(string text1, string text2) {
        int n = text1.size(), m = text2.size();
        vector<vector<int>> dp(n + 1, vector<int>(m + 1, 0));  // row 0, column 0: empty prefix
        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= m; j++) {
                if (text1[i - 1] == text2[j - 1])
                    dp[i][j] = dp[i - 1][j - 1] + 1;
                else  // the two last characters cannot both be used
                    dp[i][j] = max(dp[i - 1][j], dp[i][j - 1]);
            }
        }
        return dp[n][m];
    }
};

int main() {
    Solution solution;
    assert(solution.longestCommonSubsequence("abcde", "ace") == 3);
    assert(solution.longestCommonSubsequence("abc", "def") == 0);   // nothing shared
    assert(solution.longestCommonSubsequence("a", "a") == 1);
    assert(solution.longestCommonSubsequence("abab", "baba") == 3);  // "aba" or "bab"
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * m) time, one constant step for each cell. O(n * m) space for the table. [P3](#p3-uncrossed-lines-leetcode-1035-medium) cuts it to one row.

**Follow-up:** "Print the subsequence." Walk back through the table, as in [section 3](#3-printing-the-lcs).

### P2. Maximum Length of Repeated Subarray ([LeetCode 718](https://leetcode.com/problems/maximum-length-of-repeated-subarray/), Medium)

**Problem:** Given two integer arrays, return the length of the longest subarray that appears in both.

**Example:** `nums1 = [1,2,3,2,1]`, `nums2 = [3,2,1,4,7]` gives `3`, from `[3,2,1]`.

**Pattern:** LCS DP

**How to recognize it:** Two arrays and a shared piece, but the word is **subarray**. No gaps are allowed, so a mismatch ends the piece.

**Brute force:** For every pair of start positions, extend while the values are equal. O(n * m * min(n, m)) time.

**Key idea:** Let a cell be the length of the common piece that ends exactly at `nums1[i-1]` and `nums2[j-1]`. It is diagonal + 1 on a match, and 0 otherwise.

**Dry run:** the answer is the largest cell.

| Row (value of `nums1`) | `3` | `2` | `1` | `4` | `7` | Best so far |
|---|---|---|---|---|---|---|
| 1 | 0 | 0 | 1 | 0 | 0 | 1 |
| 2 | 0 | 1 | 0 | 0 | 0 | 1 |
| 3 | 1 | 0 | 0 | 0 | 0 | 1 |
| 2 | 0 | 2 | 0 | 0 | 0 | 2 |
| 1 | 0 | 0 | 3 | 0 | 0 | 3 |

A cell needs only the diagonal, so one row is enough. Fill it from **right to left**, so that `row[j - 1]` still holds the previous row's value.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int findLength(vector<int>& nums1, vector<int>& nums2) {
        int m = nums2.size(), best = 0;
        vector<int> row(m + 1, 0);
        for (int x : nums1) {
            for (int j = m; j >= 1; j--) {  // right to left keeps row[j - 1] old
                row[j] = x == nums2[j - 1] ? row[j - 1] + 1 : 0;  // a mismatch must reset
                best = max(best, row[j]);
            }
        }
        return best;
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 2, 3, 2, 1}, b = {3, 2, 1, 4, 7};
    assert(solution.findLength(a, b) == 3);
    vector<int> zeros = {0, 0, 0, 0, 0};
    assert(solution.findLength(zeros, zeros) == 5);
    vector<int> c = {1, 2}, d = {3, 4};
    assert(solution.findLength(c, d) == 0);  // nothing shared
    vector<int> e = {1, 9, 2, 3}, f = {1, 2, 3};
    assert(solution.findLength(e, f) == 2);  // [2,3]; the LCS would be 3
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * m) time, because each pair of positions is compared once. O(m) space for the row.

**Edge cases:** all values equal; no shared value; the best piece in the middle of both arrays.

**Follow-up:** "Can you beat O(n * m)?" Binary search on the length L, and use a [rolling hash](../10-string-algorithms/04-rabin-karp-and-rolling-hash.md) to test whether some piece of length L is shared. A shared length L implies a shared length L - 1, so the search is valid. It takes O((n + m) log min(n, m)) expected time.

### P3. Uncrossed Lines ([LeetCode 1035](https://leetcode.com/problems/uncrossed-lines/), Medium)

**Problem:** Two arrays are written on two parallel lines. You may join equal numbers, one from each array. Each number takes at most one line, and lines may not cross or touch. Return the most lines you can draw.

**Example:** `nums1 = [1,4,2]`, `nums2 = [1,2,4]` gives `2`. You can join 1 with 1 and 4 with 4. Adding 2 with 2 would cross the 4 line.

**Pattern:** LCS DP

**How to recognize it:** Lines that do not cross mean that a later position on top joins a later position below. So the joined numbers keep their order in both arrays, and they form a common subsequence. The other direction holds too: any common subsequence can be drawn as such lines.

**Brute force:** Try every set of lines. The number of sets grows exponentially.

**Key idea:** The answer is exactly the LCS length. Use one row, and save the diagonal value before you overwrite it.

**Dry run:** the row after each value of `nums1`, with columns `""`, 1, 2, 4.

| Value of `nums1` | Row | Note |
|---|---|---|
| start | `[0, 0, 0, 0]` | |
| 1 | `[0, 1, 1, 1]` | matches the 1 |
| 4 | `[0, 1, 1, 2]` | matches the 4: old diagonal 1, plus 1 |
| 2 | `[0, 1, 2, 2]` | matches the 2: old diagonal 1, plus 1 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxUncrossedLines(vector<int>& nums1, vector<int>& nums2) {
        int m = nums2.size();
        vector<int> row(m + 1, 0);
        for (int x : nums1) {
            int diagonal = 0;  // dp[i-1][0]
            for (int j = 1; j <= m; j++) {
                int above = row[j];  // dp[i-1][j], the diagonal of the next column
                if (x == nums2[j - 1])
                    row[j] = diagonal + 1;
                else
                    row[j] = max(above, row[j - 1]);
                diagonal = above;
            }
        }
        return row[m];
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 4, 2}, b = {1, 2, 4};
    assert(solution.maxUncrossedLines(a, b) == 2);
    vector<int> c = {2, 5, 1, 2, 5}, d = {10, 5, 2, 1, 5, 2};
    assert(solution.maxUncrossedLines(c, d) == 3);  // 5, 2, 5
    vector<int> one = {7}, many = {7, 7, 7};
    assert(solution.maxUncrossedLines(one, many) == 1);  // one number, one line
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * m) time, one step for each pair. O(m) space.

**Follow-up:** "Why can you not print the lines from one row?" The older rows are gone, and the walk back needs them. Keep the full table to print.

### P4. Delete Operation for Two Strings ([LeetCode 583](https://leetcode.com/problems/delete-operation-for-two-strings/), Medium)

**Problem:** In one step you delete one character from either string. Return the fewest steps that make the two strings equal.

**Example:** `word1 = "sea"`, `word2 = "eat"` gives `2`. Delete `s` from the first and `t` from the second. Both become `"ea"`.

**Pattern:** LCS DP

**How to recognize it:** Only deletions are allowed, on both sides, and the results must be equal. What survives is a common subsequence.

**Brute force:** Try deleting or keeping every character of both strings, then compare. O(2^(n+m) * (n + m)) time.

**Key idea:** The kept text is a common subsequence of length `L`. You delete `n - L` characters from one string and `m - L` from the other. To delete the fewest, keep the longest: `n + m - 2 * LCS`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minDistance(string word1, string word2) {
        int n = word1.size(), m = word2.size();
        vector<int> previous(m + 1, 0), current(m + 1, 0);
        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= m; j++) {
                if (word1[i - 1] == word2[j - 1])
                    current[j] = previous[j - 1] + 1;
                else
                    current[j] = max(previous[j], current[j - 1]);
            }
            swap(previous, current);  // the finished row becomes the previous row
        }
        return n + m - 2 * previous[m];  // previous[m] is the LCS length
    }
};

int main() {
    Solution solution;
    assert(solution.minDistance("sea", "eat") == 2);
    assert(solution.minDistance("leetcode", "etco") == 4);  // "etco" is kept whole
    assert(solution.minDistance("abc", "abc") == 0);
    assert(solution.minDistance("a", "b") == 2);            // nothing shared
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * m) time for the LCS table. O(m) space for two rows.

### P5. Longest repeating subsequence (Classic, Medium)

**Problem:** Given a string `s`, find the length of the longest subsequence that can be picked twice, so that for every k the two picks use **different positions** for their k-th character.

**Example:** `s = "aabebcdd"` gives `3`, from `"abd"`. One pick uses positions 0, 2, 6 and the other uses 1, 4, 7.

**Pattern:** LCS DP

**How to recognize it:** One string, "subsequence", and "appears twice". Two copies of a thing that you compare means two indexes into the same string.

**Brute force:** List all 2^n subsequences and find the longest one that is produced in two valid ways. This is exponential.

**Key idea:** Compute the LCS of `s` with `s`. Plain LCS would return all of `s`, by pairing each character with itself. So forbid that: a match needs `i != j`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int longestRepeatingSubsequence(const string& s) {
    int n = s.size();
    vector<vector<int>> dp(n + 1, vector<int>(n + 1, 0));
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= n; j++) {
            if (s[i - 1] == s[j - 1] && i != j)  // a position may not pair with itself
                dp[i][j] = dp[i - 1][j - 1] + 1;
            else
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1]);
        }
    }
    return dp[n][n];
}

int main() {
    assert(longestRepeatingSubsequence("aabebcdd") == 3);  // "abd"
    assert(longestRepeatingSubsequence("abc") == 0);       // no letter appears twice
    assert(longestRepeatingSubsequence("") == 0);
    assert(longestRepeatingSubsequence("aaa") == 2);       // positions (0,1) and (1,2) may overlap
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time and space, for an `(n+1) x (n+1)` table.

**Edge cases:** all letters different; one repeated letter, where the answer is n - 1.

**Follow-up:** "What if the repeated piece must have no gaps?" Use the table of P2 on `s` against `s` with `i != j`. The two copies may then overlap.

### P6. Minimum ASCII Delete Sum for Two Strings ([LeetCode 712](https://leetcode.com/problems/minimum-ascii-delete-sum-for-two-strings/), Medium)

**Problem:** Delete characters from two strings until they are equal. Each deletion costs the ASCII code of that character. Return the smallest total cost.

**Example:** `s1 = "sea"`, `s2 = "eat"` gives `231`: delete `s` (115) and `t` (116).

**Pattern:** LCS DP

**How to recognize it:** The same shape as P4, but the deletions now have different prices. So the longest common subsequence may not be the best one to keep.

**Brute force:** Try every keep or delete choice. O(2^(n+m) * (n + m)) time.

**Key idea:** `dp[i][j]` is the cheapest cost to make the two prefixes equal. Equal last characters are kept for free. Otherwise pay for deleting one of them. An empty prefix forces you to delete everything on the other side.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minimumDeleteSum(string s1, string s2) {
        int n = s1.size(), m = s2.size();
        // At most 2000 characters of code at most 122, so int is large enough.
        vector<vector<int>> dp(n + 1, vector<int>(m + 1, 0));
        for (int i = 1; i <= n; i++) dp[i][0] = dp[i - 1][0] + s1[i - 1];
        for (int j = 1; j <= m; j++) dp[0][j] = dp[0][j - 1] + s2[j - 1];
        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= m; j++) {
                if (s1[i - 1] == s2[j - 1])
                    dp[i][j] = dp[i - 1][j - 1];
                else
                    dp[i][j] = min(dp[i - 1][j] + s1[i - 1], dp[i][j - 1] + s2[j - 1]);
            }
        }
        return dp[n][m];
    }
};

int main() {
    Solution solution;
    assert(solution.minimumDeleteSum("sea", "eat") == 231);
    assert(solution.minimumDeleteSum("delete", "leet") == 403);  // keep "let"
    assert(solution.minimumDeleteSum("abc", "abc") == 0);
    assert(solution.minimumDeleteSum("ab", "ba") == 194);        // keep 'b', delete 'a' twice
    // The shorter "zzzz" (488) is worth more than the longer "aaaaa" (485).
    assert(solution.minimumDeleteSum("aaaaazzzz", "zzzzaaaaa") == 970);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * m) time and space, for one constant step per cell.

**Edge cases:** the last test, where "longest" and "most valuable" differ.

### P7. Edit Distance ([LeetCode 72](https://leetcode.com/problems/edit-distance/), Medium)

**Problem:** Return the fewest operations that turn `word1` into `word2`. An operation inserts, deletes or replaces one character.

**Example:** `word1 = "horse"`, `word2 = "ros"` gives `3`: replace `h` with `r`, delete the `r`, delete the `e`.

**Pattern:** LCS DP

**How to recognize it:** "Convert one string into another" with the **fewest** single-character changes. Replace is allowed, so counting from the LCS is not enough.

**Brute force:** At each mismatch, try all three operations recursively. That is exponential, up to O(3^(n+m)).

**Key idea:** Decide what happens to the two last characters. If they are equal, keep them for free. This is never worse, because a neighbor cell can be at most 1 smaller than the diagonal. If they differ, pay 1 and take the cheapest of the three neighbors.

**Dry run:** rows are `horse`, columns are `ros`.

| | `""` | `r` | `o` | `s` |
|---|---|---|---|---|
| `""` | 0 | 1 | 2 | 3 |
| `h` | 1 | 1 | 2 | 3 |
| `o` | 2 | 2 | 1 | 2 |
| `r` | 3 | 2 | 2 | 2 |
| `s` | 4 | 3 | 3 | 2 |
| `e` | 5 | 4 | 4 | 3 |

- Cell (`o`, `o`) is a match: copy the diagonal, which is 1.
- Cell (`e`, `s`) differs: 1 + min(diagonal 3, above 2, left 4) = 3. "Above" wins, so delete the `e`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minDistance(string word1, string word2) {
        int n = word1.size(), m = word2.size();
        vector<vector<int>> dp(n + 1, vector<int>(m + 1, 0));
        for (int i = 0; i <= n; i++) dp[i][0] = i;  // delete i characters
        for (int j = 0; j <= m; j++) dp[0][j] = j;  // insert j characters
        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= m; j++) {
                if (word1[i - 1] == word2[j - 1]) {
                    dp[i][j] = dp[i - 1][j - 1];
                } else {
                    int replaceCost = dp[i - 1][j - 1];
                    int deleteCost = dp[i - 1][j];
                    int insertCost = dp[i][j - 1];
                    dp[i][j] = 1 + min({replaceCost, deleteCost, insertCost});
                }
            }
        }
        return dp[n][m];
    }
};

int main() {
    Solution solution;
    assert(solution.minDistance("horse", "ros") == 3);
    assert(solution.minDistance("intention", "execution") == 5);
    assert(solution.minDistance("", "abc") == 3);       // three insertions
    assert(solution.minDistance("", "") == 0);
    assert(solution.minDistance("abcd", "bcda") == 2);  // delete 'a', insert 'a'
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * m) time and space. With two rows the space is O(m).

**Edge cases:** one or both words empty; equal words; a shifted word such as `"abcd"` and `"bcda"`, where replacing position by position costs 4.

**Follow-up:** "What if the operations have different costs?" Add the cost of each operation instead of 1, also in row 0 and column 0. A match is still free.

### P8. Interleaving String ([LeetCode 97](https://leetcode.com/problems/interleaving-string/), Medium)

**Problem:** Decide whether `s3` can be built by merging all of `s1` and all of `s2`, keeping the order inside each.

**Example:** `s1 = "ab"`, `s2 = "ac"`, `s3 = "acab"` gives `true`: take `ac` from `s2`, then `ab` from `s1`.

**Pattern:** LCS DP, Grid DP

**How to recognize it:** Two strings feed a third one, each in its own order. How much of each you have used describes the whole situation. The position in `s3` is `i + j`, so it needs no third index.

**Brute force:** At each character of `s3`, try taking it from either string. O(2^(n+m)) time.

**Key idea:** `dp[i][j]` is true if the first `i` of `s1` and the first `j` of `s2` can build the first `i + j` of `s3`. The last character of that part came from `s1` or from `s2`.

Taking from `s1` whenever possible fails here. It takes the first `a` from `s1`, and then neither string offers the `c`.

**Dry run:** T is true, F is false.

| | `""` | `a` | `c` |
|---|---|---|---|
| `""` | T | T (`a` from `s2`) | T (`c` from `s2`) |
| `a` | T (`a` from `s1`) | F | T (`a` from `s1`) |
| `b` | F | F | T (`b` from `s1`) |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool isInterleave(string s1, string s2, string s3) {
        int n = s1.size(), m = s2.size();
        if (n + m != (int)s3.size()) return false;  // every character is used exactly once
        vector<bool> row(m + 1, false);
        for (int i = 0; i <= n; i++) {
            for (int j = 0; j <= m; j++) {
                if (i == 0 && j == 0) { row[j] = true; continue; }
                bool fromFirst = i > 0 && row[j] && s1[i - 1] == s3[i + j - 1];       // from above
                bool fromSecond = j > 0 && row[j - 1] && s2[j - 1] == s3[i + j - 1];  // from left
                row[j] = fromFirst || fromSecond;
            }
        }
        return row[m];
    }
};

int main() {
    Solution solution;
    assert(solution.isInterleave("ab", "ac", "acab"));
    assert(solution.isInterleave("aabcc", "dbbca", "aadbbcbcac"));
    assert(!solution.isInterleave("aabcc", "dbbca", "aadbbbaccc"));
    assert(solution.isInterleave("", "", ""));
    assert(!solution.isInterleave("a", "b", "a"));  // wrong length
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * m) time, and O(m) space for one row.

**Edge cases:** empty strings; a wrong total length; both strings offering the same next character.

### P9. Shortest Common Supersequence ([LeetCode 1092](https://leetcode.com/problems/shortest-common-supersequence/), Hard)

**Problem:** Return a shortest string that has both `str1` and `str2` as subsequences. Any shortest one is accepted.

**Example:** `str1 = "abac"`, `str2 = "cab"` gives `"cabac"`.

**Pattern:** LCS DP

**How to recognize it:** "Shortest string containing both" means share as many characters as you can. Characters that serve both strings must form a common subsequence.

**Brute force:** Try every way to merge the two strings, sharing equal characters. The number of ways is exponential.

**Key idea:** Only a common subsequence can serve both strings at once. So no answer is shorter than `n + m - LCS`, and the walk below reaches that length. To build the string, walk back as for printing the LCS, but write **every** character you pass. A shared character is written once.

**Dry run:** the LCS table, then the walk.

```text
        ""   c    a    b
  ""    0    0    0    0
  a     0    0    1    1
  b     0    0    1    2
  a     0    0    1    2
  c     0    1    1    2
```

| At | Action | Written (backwards) |
|---|---|---|
| (4,3) | `c`, `b` differ, above 2 >= left 1: write `c`, go up | `c` |
| (3,3) | `a`, `b` differ, above 2 >= left 1: write `a`, go up | `ca` |
| (2,3) | `b` = `b`: write once, go diagonal | `cab` |
| (1,2) | `a` = `a`: write once, go diagonal | `caba` |
| (0,1) | `str1` is used up: write the `c` left in `str2` | `cabac` |

Reverse what you wrote. Here it happens to read the same: `cabac`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    string shortestCommonSupersequence(string str1, string str2) {
        int n = str1.size(), m = str2.size();
        vector<vector<int>> dp(n + 1, vector<int>(m + 1, 0));
        for (int i = 1; i <= n; i++)
            for (int j = 1; j <= m; j++)
                dp[i][j] = str1[i - 1] == str2[j - 1] ? dp[i - 1][j - 1] + 1
                                                      : max(dp[i - 1][j], dp[i][j - 1]);
        string result;
        int i = n, j = m;
        while (i > 0 && j > 0) {
            if (str1[i - 1] == str2[j - 1]) {
                result += str1[i - 1];  // one copy serves both strings
                i--;
                j--;
            } else if (dp[i - 1][j] >= dp[i][j - 1]) {
                result += str1[--i];  // not part of the LCS, but str1 still needs it
            } else {
                result += str2[--j];
            }
        }
        while (i > 0) result += str1[--i];  // leftovers of the longer prefix
        while (j > 0) result += str2[--j];
        reverse(result.begin(), result.end());
        return result;
    }
};

bool isSubsequence(const string& small, const string& big) {
    size_t matched = 0;
    for (char c : big)
        if (matched < small.size() && c == small[matched]) matched++;
    return matched == small.size();
}

int main() {
    Solution solution;
    string r = solution.shortestCommonSupersequence("abac", "cab");
    assert(r.size() == 5 && isSubsequence("abac", r) && isSubsequence("cab", r));
    assert(solution.shortestCommonSupersequence("aaaa", "aaaa") == "aaaa");
    string apart = solution.shortestCommonSupersequence("ab", "cd");  // nothing to share
    assert(apart.size() == 4 && isSubsequence("ab", apart) && isSubsequence("cd", apart));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * m) time and space for the table. The walk adds O(n + m).

**Edge cases:** one string already inside the other; no shared character.

### P10. Distinct Subsequences ([LeetCode 115](https://leetcode.com/problems/distinct-subsequences/), Hard)

**Problem:** Count the ways to delete characters from `s` so that exactly `t` remains. Two ways differ if they keep different positions. The final answer fits in a 32-bit integer.

**Example:** `s = "babab"`, `t = "ab"` gives `3`. The kept positions are (1,2), (1,4) and (3,4).

**Pattern:** LCS DP

**How to recognize it:** "Number of ways" plus two strings, where one must appear inside the other as a subsequence.

**Brute force:** Generate every subsequence of `s` with length `m` and compare it with `t`. There are C(n, m) of them, which is exponential in the worst case.

**Key idea:** `dp[i][j]` counts the ways to get the first `j` characters of `t` from the first `i` of `s`. Every way either skips `s[i-1]`, which gives `dp[i-1][j]`, or uses it as `t[j-1]`, which gives `dp[i-1][j-1]` if the two are equal. No way is in both groups, so add them. The empty `t` has exactly one way: delete everything.

**Dry run:** one row, updated for each character of `s`. Columns are `""`, `a`, `ab`.

| Character of `s` | Row | What changed |
|---|---|---|
| start | `[1, 0, 0]` | |
| `b` | `[1, 0, 0]` | `ab` can end here, but there is no earlier `a` |
| `a` | `[1, 1, 0]` | one way to get `a` |
| `b` | `[1, 1, 1]` | `ab` gains the 1 way of `a` |
| `a` | `[1, 2, 1]` | a second `a` |
| `b` | `[1, 2, 3]` | `ab` gains 2 more ways |

The row is updated from **right to left**, so that `row[j-1]` is still the old value. Otherwise one character of `s` could be used twice.

**Overflow:** only the final answer is promised to be small. Middle cells, which count shorter prefixes of `t`, can be too big even for 64 bits. Signed overflow is undefined behaviour, so use an **unsigned** type. Unsigned addition wraps around modulo 2^64. The final true value is below 2^64, so it comes out exact.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int numDistinct(string s, string t) {
        int m = t.size();
        vector<unsigned long long> row(m + 1, 0);
        row[0] = 1;  // one way to build the empty string
        for (char c : s) {
            for (int j = m; j >= 1; j--) {  // right to left: use c at most once
                if (c == t[j - 1]) row[j] += row[j - 1];
            }
        }
        return (int)row[m];
    }
};

int main() {
    Solution solution;
    assert(solution.numDistinct("babab", "ab") == 3);
    assert(solution.numDistinct("rabbbit", "rabbit") == 3);
    assert(solution.numDistinct("babgbag", "bag") == 5);
    assert(solution.numDistinct("abc", "abcd") == 0);  // t is longer than s
    // A middle cell is C(1000, 500), far beyond 64 bits, and the answer is 0.
    assert(solution.numDistinct(string(1000, 'a'), string(500, 'a') + "b") == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * m) time, and O(m) space for the row.

**Edge cases:** `t` longer than `s`; many equal letters, which make huge middle counts.

### P11. Wildcard Matching ([LeetCode 44](https://leetcode.com/problems/wildcard-matching/), Hard)

**Problem:** Decide whether pattern `p` matches the **whole** string `s`. In `p`, `?` matches any one character and `*` matches any sequence, also an empty one.

**Example:** `s = "adceb"`, `p = "*a*b"` gives `true`: the first `*` is empty, and the second takes `"dce"`.

**Pattern:** LCS DP

**How to recognize it:** A string, a pattern with `?` and `*`, and a full match. `*` stands alone and does not care what came before it.

**Brute force:** At each `*`, try every length it could take. With many stars this is exponential.

**Key idea:** Use the match state of [section 7](#7-matching-a-string-against-a-pattern). For a `*`, either it is empty (`dp[i][j-1]`) or it takes `s[i-1]` and stays (`dp[i-1][j]`). Any other pattern character must match `s[i-1]`, and then you look at `dp[i-1][j-1]`.

**Dry run:** columns are the pattern.

| | `""` | `*` | `a` | `*` | `b` |
|---|---|---|---|---|---|
| `""` | T | T | F | F | F |
| `a` | F | T | T | T | F |
| `d` | F | T | F | T | F |
| `c` | F | T | F | T | F |
| `e` | F | T | F | T | F |
| `b` | F | T | F | T | T |

The bottom right cell is T. It comes from the diagonal, where `dp` for `"adce"` and `"*a*"` is true.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool isMatch(string s, string p) {
        int n = s.size(), m = p.size();
        vector<vector<bool>> dp(n + 1, vector<bool>(m + 1, false));
        dp[0][0] = true;
        for (int i = 0; i <= n; i++) {  // starts at 0: "" can match stars
            for (int j = 1; j <= m; j++) {
                if (p[j - 1] == '*')
                    dp[i][j] = dp[i][j - 1] || (i > 0 && dp[i - 1][j]);
                else if (i > 0 && (p[j - 1] == '?' || p[j - 1] == s[i - 1]))
                    dp[i][j] = dp[i - 1][j - 1];
            }
        }
        return dp[n][m];
    }
};

int main() {
    Solution solution;
    assert(solution.isMatch("adceb", "*a*b"));
    assert(!solution.isMatch("aa", "a"));      // the whole string must match
    assert(!solution.isMatch("cb", "?a"));
    assert(solution.isMatch("", "**"));        // stars may all be empty
    assert(!solution.isMatch("", "?"));
    assert(!solution.isMatch("acdcb", "a*c?b"));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * m) time and space. Two rows reduce the space to O(m).

**Edge cases:** empty `s` or empty `p`; several stars in a row.

**Follow-up:** "Can you use O(1) space?" Yes, with a greedy method. Scan with two indexes. Remember the last `*` and how far into `s` it has reached. Start by giving it nothing. On a mismatch, give that star one more character and retry from just after it. With no star to return to, the answer is false. When `s` ends, only stars may remain in `p`. Only the last star ever needs to grow, because it can absorb any text that an earlier star could have taken. The worst case time is still O(n * m).

### P12. Regular Expression Matching ([LeetCode 10](https://leetcode.com/problems/regular-expression-matching/), Hard)

**Problem:** Decide whether pattern `p` matches the **whole** string `s`. `.` matches any one character. `*` means zero or more copies of the element just before it. Every `*` has such an element.

**Example:** `s = "aab"`, `p = "c*a*b"` gives `true`: zero `c`, two `a`, one `b`.

**Pattern:** LCS DP

**How to recognize it:** "Regular expression" with `.` and `*`. The `*` has no meaning alone. Read `x*` as one unit.

**Brute force:** Recursion that tries every number of copies for each `x*`. This is exponential on patterns such as `a*a*a*a*b`.

**Key idea:** When `p[j-1]` is `*`, the unit is `p[j-2]` plus `*`. Either use **zero copies** (`dp[i][j-2]`), or let it take `s[i-1]`, if `p[j-2]` matches it, and keep the unit (`dp[i-1][j]`).

**Dry run:** columns are the pattern.

| | `""` | `c` | `*` | `a` | `*` | `b` |
|---|---|---|---|---|---|---|
| `""` | T | F | T | F | T | F |
| `a` | F | F | F | T | T | F |
| `a` | F | F | F | F | T | F |
| `b` | F | F | F | F | F | T |

- Row `""`, second `*`: zero copies of `a`, so copy the cell two columns left, which is T.
- Second `a` row, second `*`: `a` matches, and the cell above is T. The star takes a second `a`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool isMatch(string s, string p) {
        int n = s.size(), m = p.size();
        vector<vector<bool>> dp(n + 1, vector<bool>(m + 1, false));
        dp[0][0] = true;
        auto same = [&](int i, int j) { return p[j - 1] == '.' || p[j - 1] == s[i - 1]; };
        for (int i = 0; i <= n; i++) {
            for (int j = 1; j <= m; j++) {
                if (p[j - 1] == '*') {
                    bool zeroCopies = dp[i][j - 2];  // j >= 2, since '*' is never first
                    bool oneMore = i > 0 && same(i, j - 1) && dp[i - 1][j];
                    dp[i][j] = zeroCopies || oneMore;
                } else if (i > 0 && same(i, j)) {
                    dp[i][j] = dp[i - 1][j - 1];
                }
            }
        }
        return dp[n][m];
    }
};

int main() {
    Solution solution;
    assert(solution.isMatch("aab", "c*a*b"));
    assert(!solution.isMatch("aa", "a"));
    assert(solution.isMatch("ab", ".*"));            // each '.' copy may be a different letter
    assert(solution.isMatch("", "a*b*"));            // zero copies of both
    assert(!solution.isMatch("ab", ".*c"));
    assert(solution.isMatch("aaa", "a*a"));          // the star must leave one 'a'
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * m) time and space, because each cell does a constant amount of work.

**Edge cases:** a pattern that matches the empty string; `a*a`, where taking everything greedily fails; `.*`.

**Follow-up:** "How does a real regex engine do it?" Some build a state machine from the pattern, and others use backtracking. [Finite automata and regex](../10-string-algorithms/08-finite-automata-and-regex.md) shows the state machine.

## Common pitfalls

1. **Reading `a[i]` for `dp[i][j]`.** The prefix of length `i` ends at `a[i-1]`. Using `a[i]` compares the wrong characters and reads past the end when `i = n`.
2. **Mixing subsequence and substring.** In the substring table a mismatch must write 0, and the answer is the largest cell. With `max(above, left)` you get the LCS instead.
3. **Leaving row 0 and column 0 as zero everywhere.** Zero is right for LCS. Edit distance needs `0, 1, 2, ...`, delete costs need running sums, and counting needs 1 in column 0.
4. **Losing the diagonal in one row.** Going left to right, `row[j-1]` is already new. Save the old `row[j]` in a variable before you overwrite it, as in P3.
5. **Forgetting the leftovers after a walk back.** In the shortest common supersequence, the loop stops when one prefix is empty. The other prefix must still be written.
6. **Signed overflow in counting.** In P10 even `long long` is not enough for middle cells. Use `unsigned long long`.
7. **Treating the regex `*` like the wildcard `*`.** In regex, `*` belongs to the element before it. Its "empty" case jumps **two** columns.

## Practice list

- [ ] [Is Subsequence](https://leetcode.com/problems/is-subsequence/) (LeetCode 392, Easy): two pointers are enough; think about many queries on one long string.
- [ ] [One Edit Distance](https://leetcode.com/problems/one-edit-distance/) (LeetCode 161, Medium, Premium): no table; skip the common start and compare the rest.
- [ ] [Longest Repeating Substring](https://leetcode.com/problems/longest-repeating-substring/) (LeetCode 1062, Medium, Premium): the substring table of one string with itself, with `i != j`.
- [ ] [Longest Palindromic Subsequence](https://leetcode.com/problems/longest-palindromic-subsequence/) (LeetCode 516, Medium): LCS of the string and its reverse.
- [ ] [Max Dot Product of Two Subsequences](https://leetcode.com/problems/max-dot-product-of-two-subsequences/) (LeetCode 1458, Hard): LCS shape; the pick must not be empty.
- [ ] [Minimum Insertion Steps to Make a String Palindrome](https://leetcode.com/problems/minimum-insertion-steps-to-make-a-string-palindrome/) (LeetCode 1312, Hard): length minus the longest palindromic subsequence.
- [ ] [Number of Ways to Form a Target String Given a Dictionary](https://leetcode.com/problems/number-of-ways-to-form-a-target-string-given-a-dictionary/) (LeetCode 1639, Hard): counting table over columns and target, with letter counts.
- [ ] [Minimum Window Subsequence](https://leetcode.com/problems/minimum-window-subsequence/) (LeetCode 727, Hard, Premium): store the latest start for each pair of prefixes.
- [ ] [Minimum Operations to Make a Subsequence](https://leetcode.com/problems/minimum-operations-to-make-a-subsequence/) (LeetCode 1713, Hard): LCS is too slow; distinct target values turn it into [LIS](06-longest-increasing-subsequence.md).

## Interview questions

<details>
<summary><strong>Q1. How is the longest common substring different from the LCS in the table?</strong></summary>

For the LCS, a cell is the best answer anywhere inside the two prefixes, so a mismatch carries the better neighbor forward. For the substring, a cell is the length of a piece that ends exactly at both characters. A mismatch therefore gives 0, and the answer is the maximum over all cells.

</details>

<details>
<summary><strong>Q2. How do you reduce the memory, and what do you lose?</strong></summary>

Each cell needs only the previous row and the current row, so O(m) space is enough. For LCS, I can also make the shorter string the columns. I lose the walk back, because the older rows are gone. Hirschberg's algorithm recovers the LCS itself in linear space and O(n * m) time, using divide and conquer.

</details>

<details>
<summary><strong>Q3. In edit distance, which neighbor is which operation?</strong></summary>

I convert the first word, which labels the rows, into the second. Coming from above uses a character of the first word only, so it is a delete. Coming from the left produces a character of the second word only, so it is an insert. Coming from the diagonal uses both, so it is a replace, or free if they are equal.

</details>

<details>
<summary><strong>Q4. Both strings have 100,000 characters. Can you still find the LCS?</strong></summary>

The plain table has 10^10 cells, usually too slow. A bit-parallel version handles 64 cells in one word operation and may be fast enough for the length, but every known general method is close to quadratic. So I ask what is special. If the values in one sequence are all different, I replace each value of the other by its position there, drop missing values, and find the longest strictly increasing subsequence in O(n log n). If the strings differ by at most k edits, I fill only a band of about k cells on each side of the diagonal, in O(n * k).

</details>
